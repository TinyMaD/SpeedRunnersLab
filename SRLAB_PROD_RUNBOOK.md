# srlab-prod 生产发布 Runbook

本文是 Agent/维护者从本地触发 `srlab-prod` 生产发布的执行手册。架构说明见 [DEPLOY_RUNNER.md](DEPLOY_RUNNER.md)，实际启动逻辑以 [scripts/deploy-prod.sh](scripts/deploy-prod.sh) 为准。

## 0. 先看结论

一次正常发布由四段组成：

1. 本地代码已经提交并推到 GitHub `master`。
2. 用本机 Git Credential Manager 里的 GitHub 凭证调用 REST API，手动触发 `deploy.yml`。
3. GitHub-hosted runner 构建并推送镜像；ECS 上的 self-hosted runner 拉取镜像并启动容器。
4. 工作流显示成功后，仍然要检查 `deploy` job、容器状态、`.deploy-state` 和公网入口。

关键事实：

- 工作流名称：`Build & Deploy to Production`
- 工作流文件：`.github/workflows/deploy.yml`
- 工作流 ID：`278335044`；触发时也可以直接使用文件名 `deploy.yml`
- 只允许从 `master` 发布，且**推送到 GitHub 不会自动发版**，必须触发 `workflow_dispatch`
- 正常发布不需要登录服务器，也不需要服务器开放入站 SSH 端口
- 工作流成功不等于服务已经可用；`deploy` job 也可能因没有变更而被跳过

## 1. 系统怎么跑起来的

```text
本地 Agent / 维护者
  ├─ git push origin master
  └─ GitHub REST API: workflow_dispatch
          │
          ▼
GitHub-hosted runner（ubuntu-latest）
  ├─ build-api / build-ui / build-scheduler
  └─ push ghcr.io/tinymad/srlab-{api,ui,scheduler}:{latest,<sha>}
          │
          ▼
ECS 上的 self-hosted runner（label: speedrunners-prod）
  ├─ 通过出站 HTTPS 主动向 GitHub 取任务
  ├─ 下载 workflow 产物
  └─ 执行 scripts/deploy-prod.sh
          │
          ▼
ECS 本机 Docker
  ├─ 从 ghcr.io 拉取镜像
  ├─ docker compose up -d --no-deps <service>
  └─ 写入 /root/home/srlab/.deploy-state/*.sha
```

### 为什么不需要开放入站端口

GitHub 不向 ECS 建立连接。部署链路是反向的：

1. ECS 上的 runner 容器主动连接 GitHub 的 443 端口并领取任务。
2. 构建任务在 GitHub-hosted runner 上完成。
3. ECS 主动从 ghcr.io 拉取镜像。
4. `deploy` job 在 ECS 本机执行，不需要 GitHub 通过 SSH 进入服务器。

因此正常发版只需要 ECS 的出站网络。`ssh srlab-prod` 只用于人工排查、验收和回滚，不属于发布主链路。

## 2. 凭证边界

不要把不同用途的凭证混在一起：

| 用途 | 凭证 | 存放位置 | 谁使用 |
| --- | --- | --- | --- |
| 触发/查询/重跑 GitHub Actions | 本机 Git Credential Manager 的 GitHub OAuth token | 本机凭据管理器，按需读入 shell 变量 | 本地 Agent/维护者 |
| 注册/重建 self-hosted runner | fine-grained GitHub PAT，仓库 `Administration: Read and write` | ECS `/root/srlab-runner.env`，权限 `600` | `scripts/setup-runner.sh` 和 runner 容器 |
| 推送/拉取 GHCR 镜像 | GitHub Actions 运行时自动生成的 `GITHUB_TOKEN` | 只在 workflow 运行期间存在 | build/deploy jobs |
| 人工登录 ECS | `~/.ssh/config` 中 `Host srlab-prod` 指向的 SSH key | 本机 `~/.ssh/` | SSH 客户端 |
| 生产应用配置 | `appsettings.Production.json`、`App.config`、`.env`、Nginx 证书 | 只在 ECS 本地 | 应用容器 |

### 2.1 本地 GitHub 凭证：触发 CI/CD 用这个

本机使用 Git Credential Manager（GCM）。不要打印 token，不要写进 `.env`，不要保存到仓库文件。执行下面的命令时也不要开启 `set -x`：

```bash
LOCAL_GH_TOKEN="$(
  printf 'protocol=https\nhost=github.com\nusername=TinyMaD\n\n' \
    | GIT_TERMINAL_PROMPT=0 git credential fill 2>/dev/null \
    | tr -d '\r' \
    | sed -n 's/^password=//p'
)"

test -n "$LOCAL_GH_TOKEN" || {
  echo "没有可用的 GitHub 凭证" >&2
  exit 1
}
```

这段命令只把 token 放进当前 shell 变量，不输出、不落盘。不要执行 `echo "$LOCAL_GH_TOKEN"`，也不要把变量传给会打印环境变量的脚本。

先确认拿到的是正确账号：

```bash
REPO="TinyMaD/SpeedRunnersLab"
API="https://api.github.com"

gh_api() {
  local method="$1"
  local path="$2"
  local body="${3:-}"

  local config
  config="$(printf \
    'header = "Authorization: Bearer %s"\nheader = "Accept: application/vnd.github+json"\nheader = "X-GitHub-Api-Version: 2022-11-28"\nheader = "Content-Type: application/json"\n' \
    "$LOCAL_GH_TOKEN")"

  if [ -n "$body" ]; then
    printf '%s\n' "$config" \
      | curl -sS --fail-with-body --connect-timeout 15 --max-time 90 --config - \
          -X "$method" --data-binary "$body" "$API$path"
  else
    printf '%s\n' "$config" \
      | curl -sS --fail-with-body --connect-timeout 15 --max-time 90 --config - \
          -X "$method" "$API$path"
  fi
}

gh_api GET /user \
  | node -e 'let s="";process.stdin.on("data",d=>s+=d).on("end",()=>{const j=JSON.parse(s);if(j.login!=="TinyMaD"){console.error("wrong GitHub account: "+j.login);process.exit(1)}console.log("github_login="+j.login)})'
```

`/user` 返回的不是 `TinyMaD` 时停止发布。用户切换过 GitHub 账号时，GCM 可能选中另一个账号；先执行 `git credential-manager github list` 查看，再执行 `git credential-manager github login` 让用户本人完成浏览器登录。Agent 不代填密码、不代点登录。

当前 GCM token 已具备 `repo` 和 `workflow` 权限，足以访问本仓库的 Actions API。如果 API 返回 `401` 或 `403`，优先重新登录 GCM 后重取 token；仍然失败时，说明账号没有该仓库的 Actions 权限，或组织策略限制了 OAuth token，需要用户处理，不能靠重试解决。

### 2.2 Runner PAT：只用于 runner 注册

`/root/srlab-runner.env` 里的 `GITHUB_RUNNER_PAT` 是 ECS runner 的注册凭证，特征是 fine-grained PAT、只授权本仓库、`Administration: Read and write`。它不是触发 workflow 的凭证，也不要从 ECS 复制到本地或仓库。

如果 runner 需要重新初始化，按 [DEPLOY_RUNNER.md](DEPLOY_RUNNER.md) 在 ECS 上执行：

```bash
cd /root/home/srlab
bash scripts/setup-runner.sh
```

脚本会提示输入 PAT，并把它写入权限为 `600` 的 `/root/srlab-runner.env`。不要把该值贴到命令行参数、GitHub issue、日志或本文档中。

### 2.3 SSH：只用于验收和排障

本机已经有：

```text
Host srlab-prod
    HostName speedrunners.cn
    User root
    IdentityFile ~/.ssh/srlab_deploy
```

不需要读取私钥内容。使用别名即可：

```bash
ssh -o BatchMode=yes srlab-prod 'hostname'
```

`BatchMode=yes` 会禁止交互式密码提示；连接失败时应该报告给用户，不要让 Agent 猜测或索要服务器密码。正常发布流程不依赖这条 SSH 连接。

## 3. 发布前检查

在工作区根目录执行：

```bash
git status --short --branch
git fetch origin
git rev-parse HEAD
git rev-parse origin/master
```

必须满足：

- 当前分支是 `master`
- `git status` 没有未提交改动；如果用户明确要求把工作区改动一起发布，必须先提交并推送
- 本地 `HEAD` 等于 `origin/master`
- 推送到远程的是预期的提交，而不是旧提交或别人的提交

注意：workflow 从 GitHub 的 `master` 构建，**不会**读取本地工作区。未提交的改动不会进入生产。

确认工作流仍然存在且处于 active：

```bash
gh_api GET "/repos/$REPO/actions/workflows/deploy.yml" \
  | node -e 'let s="";process.stdin.on("data",d=>s+=d).on("end",()=>{const j=JSON.parse(s);console.log(JSON.stringify({id:j.id,path:j.path,state:j.state},null,2))})'
```

预期 `state` 为 `active`，`path` 为 `.github/workflows/deploy.yml`。

## 4. 触发发布

### 4.1 选择服务

| `services` 输入 | 行为 |
| --- | --- |
| `ui` | 强制构建并发布前端，部署服务 `srlab.ui` |
| `api` | 强制构建并发布 API，部署服务 `srlab.api` |
| `scheduler` | 强制构建并发布 Scheduler，部署服务 `srlab.scheduler` |
| `all` | 构建并发布三个服务 |
| `auto` | 按 `.deploy-state` 与当前提交的差异自动选择；没有差异时 `deploy` job 会跳过 |

只改前端时使用 `ui`，不要使用 `auto` 来猜测。显式服务选择会让 `build-*` 和 `deploy` 必定执行，适合“这次只发 UI”的场景。

### 4.2 调用 dispatch API

`tag` 留空时，workflow 使用当前提交的短 SHA 作为镜像标签：

```bash
SERVICES="ui"
DEPLOY_SHA="$(git rev-parse origin/master)"

BODY="$(node -e '
  const services = process.argv[1];
  process.stdout.write(JSON.stringify({
    ref: "master",
    inputs: {
      tag: "",
      services,
      prerender_top_n: "100",
      prerender_mod_tags: "0,1,2,3,4,5,6",
      prerender_concurrency: "2"
    }
  }));
' "$SERVICES")"

gh_api POST "/repos/$REPO/actions/workflows/deploy.yml/dispatches" "$BODY"
```

返回 `204 No Content` 表示 GitHub 已接受触发请求，不代表构建或部署成功。dispatch 接口不会返回 run id，需要按提交 SHA 查询新 run。

**不要把 `tag` 当作回滚开关。** 当前 workflow 的 `tag` 是“本次从当前 master 构建出来的镜像要写成哪个标签”，填旧 SHA 会用当前代码覆盖旧标签，不是拉取旧镜像。回滚见第 8 节。

### 4.3 找到本次 run

等待几秒后查询最近的手动触发记录：

```bash
RUN_ID="$(
  gh_api GET "/repos/$REPO/actions/workflows/deploy.yml/runs?event=workflow_dispatch&per_page=20" \
    | node -e '
        let s="";
        process.stdin.on("data",d=>s+=d).on("end",()=>{
          const sha = process.argv[1];
          const runs = (JSON.parse(s).workflow_runs || [])
            .filter(r => r.head_sha === sha);
          if (!runs.length) process.exit(2);
          process.stdout.write(String(runs[0].id));
        });
      ' "$DEPLOY_SHA"
)" || {
  echo "还没有找到 $DEPLOY_SHA 对应的 run，等待 5 到 10 秒后重试" >&2
  exit 1
}
```

列出最近几条记录，确认 run 的 SHA、时间和状态：

```bash
gh_api GET "/repos/$REPO/actions/workflows/deploy.yml/runs?event=workflow_dispatch&per_page=10" \
  | node -e 'let s="";process.stdin.on("data",d=>s+=d).on("end",()=>{for(const r of JSON.parse(s).workflow_runs||[]){console.log([r.id,r.run_number,r.status,r.conclusion,r.head_sha.slice(0,7),r.created_at,r.html_url].join(" | "))}})'
```

如果同一个 SHA 有多次 run，API 默认按创建时间倒序，`RUN_ID` 取最新一条。不要把别的 SHA 或别的分支的 run 当成这次发布。

## 5. 监视 run 和 job

先看 run 总体状态：

```bash
gh_api GET "/repos/$REPO/actions/runs/$RUN_ID" \
  | node -e 'let s="";process.stdin.on("data",d=>s+=d).on("end",()=>{const j=JSON.parse(s);console.log(JSON.stringify({id:j.id,status:j.status,conclusion:j.conclusion,head_sha:j.head_sha,html_url:j.html_url},null,2))})'
```

再看每个 job：

```bash
gh_api GET "/repos/$REPO/actions/runs/$RUN_ID/jobs?per_page=20" \
  | node -e 'let s="";process.stdin.on("data",d=>s+=d).on("end",()=>{for(const j of JSON.parse(s).jobs||[]){console.log([j.id,j.name,j.status,j.conclusion,j.started_at,j.completed_at].join(" | "))}})'
```

典型 job 顺序：

1. `prepare`
2. `read-deploy-state`
3. `detect-changes`
4. `build-api` / `build-ui` / `build-scheduler`（未选中的会是 `skipped`）
5. `deploy`

必须单独确认 `deploy` job：

- `success`：部署脚本执行完成
- `skipped`：没有选择任何服务，**这次没有部署**
- `failure`：看日志并修复，必要时重跑

整体 run 为 `success` 但 `deploy` 为 `skipped` 是正常的工作流状态，不是一次成功发布。`services=ui` 时不应该出现这种情况；出现时先看 `detect-changes` 的日志和它的 `deploy_services` 输出。

轮询时每 20 到 30 秒查一次即可，不要高频请求。首次构建前端可能耗时数分钟，deploy job 最长允许 30 分钟。

### 5.1 读取 job 日志

API 的 job 日志端点通常返回 302 到临时签名 URL。两步读取可以避免把 GitHub token 发给第三方存储：

```bash
find_job_id() {
  local name="$1"
  gh_api GET "/repos/$REPO/actions/runs/$RUN_ID/jobs?per_page=20" \
    | node -e '
        let s="";
        process.stdin.on("data",d=>s+=d).on("end",()=>{
          const name = process.argv[1];
          const job = (JSON.parse(s).jobs || []).find(j => j.name === name);
          if (!job) process.exit(2);
          process.stdout.write(String(job.id));
        });
      ' "$name"
}

gh_redirect() {
  local url="$1"
  printf 'header = "Authorization: Bearer %s"\nheader = "Accept: application/vnd.github+json"\nheader = "X-GitHub-Api-Version: 2022-11-28"\n' "$LOCAL_GH_TOKEN" \
    | curl -sS --config - -o /dev/null -D - "$url" \
    | tr -d '\r' \
    | sed -n 's/^[Ll]ocation: //p'
}

JOB_ID="$(find_job_id deploy)"
LOG_URL="$(gh_redirect "https://api.github.com/repos/$REPO/actions/jobs/$JOB_ID/logs")"

if [ -z "$LOG_URL" ]; then
  echo "deploy 日志还不可读：job 可能尚未结束" >&2
  exit 1
fi

curl -sS --max-time 90 "$LOG_URL" | tail -n 200
```

用 `tail` 读取最后一段即可；不要把完整日志写入仓库或长期保存。运行中的 job 日志可能返回 `404`，这通常只表示日志还没准备好，不要立刻判定失败。job 结束后再读一次。

## 6. 生产验收

`deploy` job 成功只说明脚本退出码为 0。继续检查服务器状态：

```bash
ssh -o BatchMode=yes srlab-prod 'bash -s' <<'EOF'
set -euo pipefail
cd /root/home/srlab

printf 'ui_state='; cat .deploy-state/ui.sha
printf 'api_state='; cat .deploy-state/api.sha
printf 'scheduler_state='; cat .deploy-state/scheduler.sha

docker inspect --format 'ui status={{.State.Status}} restarts={{.RestartCount}} image={{.Config.Image}}' srlab-ui
for name in srlab-api srlab-scheduler; do
  docker inspect --format '{{.Name}} status={{.State.Status}} restarts={{.RestartCount}} image={{.Config.Image}}' "$name"
done

docker exec srlab-ui nginx -t
docker logs --tail 80 srlab-ui 2>&1 | tail -n 40
EOF
```

本次只发布 UI 时，`ui_state` 应等于本次 `DEPLOY_SHA`；`api_state` 和 `scheduler_state` 不变是正常的。不要只看 `docker ps` 的 `Up`，还要看 `RestartCount`，尤其是 UI 容器。

公网入口检查：

```bash
# UI 版本探测文件应返回 JSON
curl -fsS --max-time 20 https://www.speedrunners.cn/verify.json

# API 需要生产 Origin；缺少 Origin 返回 403 是访问控制，不是部署失败
curl -fsS --max-time 20 \
  -H 'Origin: https://www.speedrunners.cn' \
  https://api.speedrunners.cn/api/rank/getRankList \
  | node -e 'let s="";process.stdin.on("data",d=>s+=d).on("end",()=>{const j=JSON.parse(s);if(!Array.isArray(j.data)){console.error("unexpected API response");process.exit(1)}console.log("rank_rows="+j.data.length)})'
```

验收边界：

- 自动检查只能证明进程、端口和接口基本存活，不能证明页面功能正确。
- 前端功能必须用浏览器硬刷新验收：打开 `https://www.speedrunners.cn/`，检查本次改动的功能、控制台错误和网络请求。
- 如果使用了 CDN 或访问控制，`curl` 的 403 可能来自防护策略；先用浏览器确认，不要把 403 直接归因为发布失败。
- 当前生产 UI 固定运行 Nginx `1.30.3`。若容器反复重启，先看 `docker logs srlab-ui` 和 `docker exec srlab-ui nginx -t`；不要用 `1.30.8` 作为替代版本。

## 7. 常见失败与恢复

### 7.1 GitHub API 返回 401/403

- 重新执行 `git credential-manager github login`，由用户本人完成浏览器登录。
- 再执行 `git credential-manager github list` 和 `/user` 校验，确认是 `TinyMaD`。
- 不要通过关闭 2FA、降低组织策略或把 token 写入文件来绕过。

### 7.2 run 一直 queued，没有 job 开始

检查 runner：

```bash
ssh -o BatchMode=yes srlab-prod \
  'docker ps --filter name=srlab-github-runner; docker logs --tail 100 srlab-github-runner'
```

确认容器运行、label 包含 `speedrunners-prod`。如果 runner 显示在线但从不接单，优先排查 runner 版本是否被 GitHub 停用；本项目已知 `2.335.1` 会出现“在线但不接单”，应使用 `2.338.2` 或更新版本。具体升级记录见项目记忆中的 `project_speedrunners_runner_ops.md`。

### 7.3 deploy 失败：容器名或端口冲突

先只读检查，不要直接删除容器：

```bash
ssh -o BatchMode=yes srlab-prod 'bash -s' <<'EOF'
set -euo pipefail
cd /root/home/srlab
docker ps -a --filter name=srlab-ui --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
docker ps -a --filter label=com.docker.compose.project=srlab --format 'table {{.Names}}\t{{.Status}}\t{{.Labels}}'
docker compose -p srlab -f docker-compose.prod.yml ps
EOF
```

典型原因是人工回退容器占用了 80/443，或旧的 Compose 容器保留了相同的项目标签。确认某个容器只是本次临时回退容器后，才删除它，再重新启动目标服务：

```bash
docker compose -p srlab -f docker-compose.prod.yml up -d --no-deps --wait srlab.ui
```

不要删除 `srlab-mysql`、MySQL 数据目录或生产配置文件来“解决”应用容器冲突。

### 7.4 部署锁未释放

`deploy-prod.sh` 使用 `/tmp/srlab-deploy.lock` 防止并发发布。看到锁时先确认没有部署正在进行：

```bash
ssh -o BatchMode=yes srlab-prod 'ls -ld /tmp/srlab-deploy.lock; ps -ef | grep -E "deploy-prod|docker compose" | grep -v grep || true'
```

只有在确认没有部署进程后，才清理这个锁并重新运行；不要用删除锁的方式绕过正在执行的发布。

### 7.5 镜像拉取失败或日志 404

- GHCR 登录是瞬时网络问题时可重跑失败的 deploy job。
- job 日志端点返回 404 时先等 job 完成。
- 不要把 `GITHUB_TOKEN`、runner PAT 或 Docker 登录凭证贴到聊天、issue 或日志中。

## 8. 回滚

当前 workflow 没有“只部署旧镜像、不重建”的输入。**不要**在 `tag` 输入框填旧 SHA 后直接运行 `services=ui`，否则 build job 会用当前 `master` 代码重新构建并覆盖那个旧标签。

安全的回滚需要用户确认目标版本后，在 ECS 上显式切换到已有的旧镜像。先确认镜像还在本地：

```bash
ROLLBACK_SHA="<old-short-sha>"
ssh -o BatchMode=yes srlab-prod "docker image inspect ghcr.io/tinymad/srlab-ui:$ROLLBACK_SHA >/dev/null"
```

镜像存在时，更新 `.env` 并启动指定版本：

```bash
ssh -o BatchMode=yes srlab-prod "bash -s -- $ROLLBACK_SHA" <<'EOF'
set -euo pipefail
cd /root/home/srlab
sha="$1"

if grep -q '^UI_IMAGE_TAG=' .env; then
  sed -i "s|^UI_IMAGE_TAG=.*|UI_IMAGE_TAG=$sha|" .env
else
  printf 'UI_IMAGE_TAG=%s\n' "$sha" >> .env
fi

docker compose -p srlab -f docker-compose.prod.yml up -d --no-deps --wait srlab.ui
printf '%s\n' "$sha" > .deploy-state/ui.sha
docker inspect --format 'status={{.State.Status}} restarts={{.RestartCount}} image={{.Config.Image}}' srlab-ui
EOF
```

镜像不在本地时，需要具备 GHCR 读取权限的凭证才能拉取；该凭证由用户提供，不能写进仓库或本文档。回滚后 `.deploy-state/ui.sha` 应指向实际运行的旧版本，这样下一次 `auto` 发布能重新检测并部署最新提交。

回滚是生产写操作，执行前必须让用户确认目标 SHA 和影响范围；不要用 `docker rm`、`docker compose down -v` 或删除 MySQL 数据来“清理”回滚环境。

## 9. 发布完成后的报告格式

Agent 应至少报告：

- 本次提交的完整 SHA 和 workflow run URL
- 触发的 `services` 输入
- `deploy` job 的最终结论，而不是只报 run 结论
- 实际部署的镜像 tag
- `.deploy-state` 中对应服务的 SHA
- 容器状态、`RestartCount`、Nginx 健康检查结果
- 公网 `verify.json` 和 API smoke 结果
- 浏览器功能验收结果；没有执行时明确说“未执行”，不要用接口 200 代替功能验收

## 10. 最短执行清单

```text
[ ] HEAD == origin/master，工作区没有未提交改动
[ ] GCM token 存在，/user 是 TinyMaD
[ ] dispatch 的 services 正确
[ ] 按提交 SHA 找到正确的 run
[ ] deploy job 不是 skipped
[ ] .deploy-state 的对应 SHA 正确
[ ] 容器 running，RestartCount 稳定，nginx -t 通过
[ ] 公网 UI/API smoke 通过
[ ] 浏览器功能验收完成
```
