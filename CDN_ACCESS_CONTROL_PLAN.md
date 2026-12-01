# SpeedRunnersLab CDN 静态资源防盗刷与访问控制方案

- 状态：待审核（未改任何代码）
- 适用域名：`https://www.speedrunners.cn`
- 源站：`http://cdn.speedrunners.cn`（同一台 ECS 上的 nginx，`cdn.speedrunners.cn` server 块监听 80）
- 日期：2026-11-30
- 评审记录：已做一轮 dsh 只读对抗评审，结论“需修改后审核”。本版针对 QPS/单点可用性、回调头可被污染、源站直连、限流逻辑、前置条件未验证等问题做了修订；**本版仍不是施工单，§4.2 的验证完成前不应上线回源鉴权。**

---

## 0. 结论（先看这一页）

### 0.1 两者之间选谁

**两者之间，回源鉴权是唯一适合当前架构的方案；时间戳防盗链不适合纯静态 SPA。**

但“选回源鉴权”不等于“今天直接开”。当前最稳的顺序是：

1. **先做零代码基线 + 观察 1～2 周**（见 §0.4）。
2. 用 CDN 日志和账单确认盗刷是否仍在、量级多大。
3. 如果仍需要服务端限流，再按 §4.2 逐条验证回源鉴权的前置条件；验证不过就不上。
4. 只有“资源 URL 必须 5～15 分钟失效”是硬指标时，才另立时间戳/SSR 项目。

### 0.2 一句话说清三种选择

| 选择 | 适合的目标 | 不适合的目标 | 成本 |
| --- | --- | --- | --- |
| **零代码基线**（Referer + 空 Referer + UA/IP + 强制 HTTPS + 用量封顶） | 先止血、先量化；攻击者不伪造请求头时有效 | 需要“服务端按请求特征限流/封禁” | 控制台操作，最低 |
| **回源鉴权**（边缘逐请求回调业务鉴权） | 需要路径/UA/IP/限流等自定义规则；可接受新增回调链路 | 要求 URL 到期失效；要求单实例严格高可用 | 中：一个裸端点 + nginx + 控制台 + 容量验证 |
| **时间戳防盗链** | URL 不可伪造、可过期；愿意改 SSR/边缘渲染 | 纯静态 SPA、不想改前端/交付链路 | 高：改交付架构 |

### 0.3 必须说清楚的边界

- 回源鉴权解决的是“**这次边缘请求放不放行**”，**不提供 URL 级过期**；旧资源链接只要策略仍放行就一直可用。
- 它依赖 Referer / UA / IP / Sec-Fetch 等请求特征，**这些都能伪造**；价值是把“无差别盗刷”变成“需要伪造请求头 + 持续换 IP 的成本”，再叠加限流和用量封顶。
- 七牛文档明确：“终端用户每次请求 CDN 边缘节点都会触发回源鉴权请求。”**CDN 缓存命中也回调鉴权**，鉴权服务的 QPS/延迟/可用性会成为新瓶颈。
- 七牛 API 文档明确：**时间戳防盗链和回源鉴权不能同时启用**（错误码 400520）。不要计划“两个都开、互为补充”。
- 静态资源本身是公开内容，任何方案都挡不住“下载一次再自行分发”；目标应限定为“阻止持续盗刷带宽”，不是 DRM。

### 0.4 今天就该做的零代码基线（与选型无关）

1. CDN Referer 防盗链：**允许空 Referer**，解决浏览器直接打开首页 403。
2. CDN **强制 HTTPS**，避免同一资源 HTTP/HTTPS 双协议重复消耗。
3. **用量封顶 + 80% 告警**，作为账单最后一道保险（官方说明约 10 分钟采集/下发时延，触发下线前的用量正常计费）。
4. 保留现有 Referer 白名单和 IP/UA 黑名单，但不要当长期主方案。
5. **源站加固**：`cdn.speedrunners.cn:80` 目前公网可直连，能绕过 CDN 和鉴权；至少把它列为上线回源鉴权的前置条件，或明确接受“只控七牛 CDN 账单”的残余风险。

> 补充事实：MOD 下载已经在用七牛私有 bucket 的 10 分钟签名 URL（`AssetBLL.CreateDownloadUrl` → `DownloadManager.CreatePrivateUrl(..., 10 * 60)`）；`cdn-img.speedrunners.cn` 用于 MOD 封面图，`cdn-mod.speedrunners.cn` 用于私有下载。本方案默认只处理 `www` 静态资源，`cdn-img` 是否纳入见 §4.8。

---

## 1. 现状与关键约束

| 项目 | 现状 | 对本方案的影响 |
| --- | --- | --- |
| CDN 域名 | `https://www.speedrunners.cn`，全球覆盖 | 边缘鉴权回调要能从全球边缘访问到国内 API，需实测延迟 |
| 源站 | `http://cdn.speedrunners.cn`，回源 Host `cdn.speedrunners.cn` | `cdn` server 块只监听 80；同一台 nginx 另有 `api` 443 和 apex 跳转块 |
| 源站可达性 | `cdn.speedrunners.cn:80` 公网可直接访问 | 可绕过 CDN 和所有边缘鉴权，是完整绕过而不是普通残余风险 |
| 前端形态 | Vue 2 纯静态 SPA，`publicPath: "/"`，生产 contenthash | 资源 URL 由构建产物和 webpack runtime 生成，无法逐 URL 做短时签名 |
| 预渲染 | `PrerenderSPAPlugin` 在构建期生成静态 HTML | 签名不能“构建期烤死”，否则过期后整站失效 |
| CSS 内引用 | 字体/背景图由 CSS 的 `url(...)` 相对路径加载 | 即使给 CSS 签名，CSS 内的字体/图片请求也不会自动带签名 |
| API 鉴权 | `SRLabTokenAuthMidd` 只处理 `[User]`/`[Persona]` | 新的鉴权端点不标特性即可匿名访问 |
| API 响应包装 | `ResponseFilter` 会把 MVC 的返回值重新包成 `ObjectResult(MResponse)` | **鉴权端点不能走 MVC**，否则 `StatusCode(403)` 会变成 HTTP 200，CDN 误判放行 |
| API nginx | `api.speedrunners.cn:443` 有服务级 `if ($http_origin != ...) return 403` | 七牛回调通常没有 `Origin`，必须给鉴权路径单独 location 并移走服务级判断 |
| 配置生效 | 七牛域名配置 API 明确“所有配置修改需要 5-10 分钟生效” | 回滚不是秒级；灰度节奏要按分钟级估算 |
| 部署方式 | 生产用 GHCR 镜像；nginx 配置和证书只在服务器本地挂载 | 改 nginx 需要改仓库文件 + 同步服务器并 reload，CI 只发镜像不会自动改 |
| 日志风险 | 服务器曾因日志写满 40G 盘导致 MySQL 退出；`log4net.config` 是 root all + 文件 appender | 鉴权服务绝不能逐请求落盘；异常也要 try/catch，避免框架逐请求写错误栈 |
| 其他 CDN 域名 | `cdn-img.speedrunners.cn`（MOD 封面图）、`cdn-mod.speedrunners.cn`（私有 10 分钟签名） | 本方案默认只保护 `www`；`cdn-img` 需单独决定是否纳入 |

关键代码位置：

- `SpeedRunners.UI/vue.config.js:91`：`publicPath: "/"`。
- `SpeedRunners.UI/vue.config.js:37-59`：生产预渲染。
- `SpeedRunners.UI/nginx/default.conf:43-57`：API 443 服务块与 Origin 判断。
- `SpeedRunners.API/SpeedRunners/Filter/ResponseFilter.cs:31-47`：非 `MResponse` 返回值会被重新包成 `ObjectResult`，状态码会丢。
- `SpeedRunners.API/SpeedRunners/Startup.cs:88-91`：`UseEndpoints` 位置。
- `SpeedRunners.API/SpeedRunners.BLL/AssetBLL.cs:38-46`：MOD 下载 10 分钟私有签名。
- `SpeedRunners.API/SpeedRunners.BLL/AssetBLL.cs:58,77`：MOD 封面图走 `cdn-img.speedrunners.cn`。
- `SpeedRunners.API/SpeedRunners/log4net.config:46-51`：root `all` + 文件 appender。

---

## 2. 方案对比

| 维度 | 时间戳防盗链 | 七牛回源鉴权（边缘回调鉴权） | 零代码基线 |
| --- | --- | --- | --- |
| 核心机制 | 每个 URL 带 `sign` + `t`，边缘验 MD5 | CDN 每个边缘请求回调业务鉴权服务，按状态码放行/拒绝 | Referer 白名单 + 允许空 Referer + UA/IP 黑名单 + 强制 HTTPS + 用量封顶 |
| 对纯静态 SPA 的适配 | **不适配**：HTML/CSS/动态 chunk 无法统一做短时签名 | 适配：URL 不变，前端零改动 | 适配 |
| 前端改动 | 需要（SSR/边缘改写或运行时签名 + Service Worker） | 无 | 无 |
| 密钥暴露风险 | 密钥必须只在服务端；前端不能签，需额外签名服务 | 只有一个 CDN→鉴权服务的共享密钥，存服务端 | 无密钥 |
| 缓存影响 | 需处理 `sign/t` 与缓存键，容易碎片化或误放行 | URL 不变，缓存键不变 | 无 |
| 能否按路径/后缀保护 | 文档未提供按路径排除；全域名生效 | 控制台支持“指定文件后缀”；更细的路径规则写在鉴权服务里 | 只能粗粒度 |
| URL 到期失效 | 支持 | **不支持** | 不支持 |
| 新增 QPS/瓶颈 | 无（边缘本地校验） | **有**：缓存命中也回调；单实例 API 是风险 | 无 |
| 可用性风险 | 低 | 鉴权服务挂/超时按 `strict` 策略影响全站静态资源 | 低 |
| 与另一方案互斥 | 与回源鉴权互斥（400520） | 与时间戳互斥（400520） | 不互斥 |
| 实现成本 | 高（改交付链路） | 中（裸端点 + nginx + 控制台 + 容量验证） | 低（控制台） |
| 安全强度 | 高（URL 不可伪造） | 中（请求头可伪造，靠限流/策略抬高成本） | 低 |

### 2.1 结论

- **要“简单可落地”**：两者之间选回源鉴权；但先做零代码基线并观察，别直接上。
- **要“URL 不可伪造、可过期”**：时间戳；当前架构要先改 SSR/边缘渲染，成本高一个量级。
- **马上要止血**：零代码基线今天就能做，和最终选型无关。

---

## 3. 为什么时间戳防盗链在现在这套 SPA 上不简单

### 3.1 七牛时间戳防盗链的实际规则（官方文档）

- `T` = 过期时间的 Unix 时间戳，**16 进制小写**。
- `path` = URL 的路径部分，不含 query；路径要做 URL encode，斜线不编码。
- `S = key + url_encode(path) + T`
- `SIGN = md5(S)` 小写。
- 最终 URL 追加 `&sign=<SIGN>&t=<T>`。
- 同时配置 Referer、IP 黑白名单、时间戳时，**任一项不满足就 403**。
- 七牛 API 文档明确：**时间戳与回源鉴权互斥**（400520）。

### 3.2 套到本站会发生什么

一次普通首页加载：

1. 浏览器请求 `https://www.speedrunners.cn/`（HTML）。时间戳开启后，这个 URL 也要 `sign/t`；直接地址栏访问没有签名 → 403。
2. HTML 里的 `<script src="/static/js/chunk-libs.[hash].js">`、`app.[hash].js`、CSS 都是构建期写死的绝对路径，没有签名 → 403。
3. CSS 里的 `materialdesignicons-webfont.[hash].woff2`、`bg.[hash].jpg` 是 CSS 内部的相对 URL，浏览器请求时不会继承 CSS 的查询参数 → 403。
4. webpack 运行时按 chunk 名动态加载 `chunk-*.js`，URL 在浏览器里拼出来 → 没有签名 → 403。
5. 首页/路由页是构建期预渲染的静态 HTML，签名不能提前烤死（会过期），只能在请求时动态改写。

要补齐 1～5，需要 SSR 或边缘 HTML 改写 + CSS 改写 + webpack runtime 签名 + Service Worker 拦截字体/图片请求；而“谁给前端签”又会引入一个公开的签名接口或前端密钥——正好违反“密钥不能进前端”。

### 3.3 一个中间选项：构建期长 TTL 签名

技术上可以在构建后处理 HTML/CSS，把带长 TTL（例如 30～365 天）的签名 URL 写进去，并把 chunk 的签名映射注入已内联的 runtime。它比完整 SSR 轻，但：

- 签名是公开的，任何人从 HTML/CSS/JS 里都能抄走，防护价值有限；
- 长 TTL 不满足“5～15 分钟失效”；
- 轮换 key 会让已缓存的旧 HTML/JS 里的签名失效，发布和缓存策略会变复杂；
- CSS 内字体/图片仍要额外改写。

所以它只能作为“长 TTL、弱防护”的中间选项，不能当成本次目标。**短时 URL 失效仍然需要 SSR/边缘渲染 + 运行时签名，是另一个项目。** 另外，时间戳与回源鉴权互斥，选了它就不能同时开回源鉴权。

---

## 4. 回源鉴权（条件性推荐）

### 4.1 请求链路（文字流程）

```
【正常资源请求】
浏览器
  │  GET https://www.speedrunners.cn/static/fonts/xxx.woff2
  │  Referer: https://www.speedrunners.cn/...
  ▼
七牛 CDN 边缘节点
  │  1) 先过 Referer 白名单（空 Referer 已允许）
  │  2) 命中“指定文件后缀”→ 发起回源鉴权
  │     GET https://api.speedrunners.cn/api/cdn/auth
  │     携带：全部用户请求头 + 配置的回调参数
  │       X-QN-CIP-xxxx: 用户真实 IP
  │       X-QN-PATH-xxxx: /static/fonts/xxx.woff2
  │       X-QN-HOST-xxxx: www.speedrunners.cn
  │       X-QN-Edge-Auth-xxxx: 共享密钥
  ▼
业务鉴权服务（独立小服务或 SpeedRunners.API 裸端点）
  │  校验密钥 → Host/路径/后缀 → 限流 → Referer / Sec-Fetch / UA
  │  放行：200；拒绝：403（不返回 JSON）
  ▼
七牛边缘
  │  403 → 直接返回 403，不读缓存、不回源
  │  200 → 命中缓存则返回；未命中则回源
  ▼
源站 nginx（cdn.speedrunners.cn:80）
  │  返回静态文件（contenthash 长缓存）
  ▼
七牛边缘缓存并返回给浏览器


【HTML / sitemap / robots 等】
浏览器 → 七牛边缘 → 不在鉴权后缀列表 → 不走回源鉴权 → 正常回源/缓存
（首页 HTML 保持公开，保证地址栏直接访问、爬虫和分享预览不受影响）


【攻击者绕过 CDN 直连源站】
攻击者 → http://cdn.speedrunners.cn:80 → nginx 直接返回静态文件
（这条链路不受回源鉴权保护，见 §4.8）
```

### 4.2 上鉴权前必须逐条验证的 7 个前提（Gate）

**这 7 条不完成，不要写代码、不要开 CDN 配置。** 它们不是“上线后观察项”，而是选型前提。

| # | 前提 | 怎么验证 | 不成立时怎么办 |
| --- | --- | --- | --- |
| G1 | 当前七牛账号/套餐支持回源鉴权，且有可用的 QPS/配置限制说明 | 控制台看是否有入口；工单确认套餐和限制 | 放弃回源鉴权，只做基线 |
| G2 | 回调原样转发 `Referer`、`User-Agent`、`Sec-Fetch-*` | 部署临时测试端点，采样打印回调头；用真实浏览器请求测试资源 | 若只缺 Sec-Fetch，可退化为 Referer + bot；若 Referer 也丢，方案失效 |
| G3 | 用户伪造同名回调头时，七牛是覆盖还是追加 | 请求资源时主动带 `X-QN-CIP-xxxx` / `X-QN-PATH-xxxx` 等同名头，观察测试端点收到几个值 | 追加则服务端必须只认七牛的值（按位置/格式校验）；无法区分则不采用固定头名 |
| G4 | 鉴权结果缓存的 key 是否包含 URL 之外的客户端特征（IP/Referer/UA） | 询问七牛支持；用两个不同 Referer/IP 的客户端测试缓存命中 | 只按 URL 缓存则**不要开缓存**，并重新做容量评估 |
| G5 | 403 是否会被 CDN 缓存 | 对同一被拒资源连续请求，查 CDN 日志/响应头 | 若会缓存，需要调整缓存规则或放弃该方案 |
| G6 | 回调 Host 是用户原 Host（文档示例如此）且 nginx 路由稳定 | 测试端点打印 Host；用 `curl -H 'Host: www.speedrunners.cn'` 测 nginx | 给 api 443 加 `default_server`，或改用独立端口/独立 server |
| G7 | 全球边缘 → 国内鉴权 API 的延迟与容量可接受 | 美西/欧洲/新加坡真机或第三方探测；对鉴权端点做压测，记录 p95 和最大可持续 QPS | 缩范围（只保护字体/图片）、独立鉴权服务/副本，或放弃 |

补充：

- G3 是安全项：七牛会把用户请求头全部转发；如果回调头名是固定的 `X-QN-Path`、`X-QN-Client-IP`，用户可以在资源请求里塞同名头，污染路径白名单或限流键。**服务端应使用随机头名，并严格拒绝多值头；具体按 G3 的实测行为实现。**
- G4 是容量项：如果只能按 URL 缓存，缓存成功结果等于给盗刷者发 TTL 通行证；缓存失败结果又可能误伤正常用户。此时应保持关闭。
- G7 是体验项：`strict=false` 时，鉴权超时会先等 `timeLimit` 再放行；1 秒超时意味着用户最多多等 1 秒。

### 4.3 容量模型与 Go/No-Go

回源鉴权的 QPS 不等于业务 API 的 QPS，必须单独算：

```
鉴权 QPS = 全站静态资源边缘请求峰值 QPS × (1 - 可安全使用的鉴权缓存命中率)
```

- 没有安全缓存（G4 不成立）：`鉴权 QPS = 全站静态资源边缘请求峰值 QPS`，包含 CDN 缓存命中。
- 有安全缓存：按缓存 TTL 和内容 hash 的复用率估算，但必须用实测验证，不能假设。
- 需要从七牛 CDN 日志/统计取：近 30 天静态请求数、峰值 QPS、缓存命中率、TOP 后缀/URL。
- 需要压测鉴权端点：单实例在目标 p95（建议国内 ≤100ms、海外 ≤300ms）下的最大可持续 QPS、线程池队列、GC、连接数。
- **Go 条件**：`所需 QPS ≤ 实测单实例容量的 50%`，且海外 p95 可接受；否则先缩范围（只保护字体/图片）或增加独立鉴权服务/副本，不能硬上。
- 当前生产只有**一个 `srlab-api` 容器**（`docker-compose.prod.yml:27-41`），没有副本、没有独立鉴权服务。把鉴权放在主 API 上，会同时放大主 API/MySQL 的风险；如果实测不满足，优先考虑独立的小鉴权服务，而不是继续压主 API。

### 4.4 鉴权规则 v2（按顺序）

| 顺序 | 条件 | 结果 | 说明 |
| --- | --- | --- | --- |
| 1 | 密钥头不等于服务端配置的共享密钥 | 403 | 防公网直接伪造调用；密钥只存服务端和七牛控制台 |
| 2 | 回调的 path / IP / host 头缺失、多值或格式非法 | 403 | 防止用户同名头污染；path 必须以 `/` 开头且不含 `..` |
| 3 | Host 不是 `www.speedrunners.cn` | 403 | 限定只接受本站回调；如果以后有别的加速域名，再加白名单 |
| 4 | 同一 IP 超过限流阈值 | 403 | **先于业务判断**，所有带正确密钥的请求都计数，包括最终会被拒的请求 |
| 5 | 路径在显式白名单（`/img/og-default.png`、`/favicon.ico`） | 200 | 分享预览和 favicon；仍受第 4 步限流 |
| 6 | 后缀不在保护集合 | 200 | 防御性放行；CDN 正常情况下不会回调未保护类型 |
| 7 | `Referer` 的 host 是 `speedrunners.cn` / `*.speedrunners.cn` / `*.qiniu.com` | 200 | 与 CDN 白名单保持一致；解析 host，不做字符串 contains |
| 8 | `Sec-Fetch-Site: same-origin` 且 `Sec-Fetch-Dest` 是 `script/style/image/font` | 200 | 兼容隐私设置导致 Referer 为空的真实浏览器 |
| 9 | `User-Agent` 命中搜索引擎/分享预览 bot 列表 | 200 | 见 §9；UA 可伪造，靠限流兜底 |
| 10 | 其他 | 403 | 默认拒绝 |

补充规则：

- **首页 HTML 不纳入鉴权**。它是入口，必须允许直接访问；HTML 流量远小于字体/图片/JS。
- **直接打开资源 URL 会被 403**（例如把字体 URL 粘到地址栏）。这是有意取舍；如果业务不能接受，见 §11。
- **图片直链**要单独决策：微信/QQ/Discord 分享、用户复制图片到新标签页，都可能没有 Referer；`og-default.png` 已白名单，但 MOD 封面图走 `cdn-img`，不在本方案默认范围。
- `*.qiniu.com` 是沿用现有 CDN Referer 白名单；如果实际白名单没有这一条，不要新增。上线前核对控制台。
- bot UA 只作为兼容手段，不作为安全边界；攻击者改 UA 就能过，限流才是兜底。

### 4.5 鉴权接口设计（关键：不要走 MVC）

**必须做裸端点**，原因：

- `ResponseFilter` 会把 MVC 的返回值重新包成 `MResponse`；即使返回 `StatusCode(403)`，最终也会变成 HTTP 200 + JSON，七牛会当成鉴权成功。
- 鉴权接口只需要 HTTP 状态码，不需要统一响应体、不需要 token 刷新、不需要本地化。

实现位置建议：

- 新增 `SpeedRunners.API/SpeedRunners/Middleware/CdnAuthEndpoint.cs`（静态处理类）。
- 在 `Startup.Configure` 的 `UseEndpoints` 中加一行：
  ```csharp
  endpoints.MapGet("/api/cdn/auth", CdnAuthEndpoint.HandleAsync);
  endpoints.MapControllers();
  ```
- 不标 `[User]` / `[Persona]`；`SRLabTokenAuthMidd` 会走 `DontNeed`。
- 不查数据库、不调 BLL、不做本地化；只读配置 + 内存计数。
- 如果容量评估要求独立服务，优先把这个端点拆成独立小容器/小服务，不要和主 API/MySQL 绑在一起。

#### 4.5.1 C# 示例（.NET Core 3.1 / C# 8 语法）

```csharp
using Microsoft.AspNetCore.Http;
using System;
using System.Collections.Concurrent;
using System.Collections.Generic;
using System.Security.Cryptography;
using System.Text;
using System.Threading;
using System.Threading.Tasks;

namespace SpeedRunners.Middleware
{
    // 映射在 Startup.UseEndpoints，绕过 MVC/ResponseFilter，保证 403 原样返回
    public static class CdnAuthEndpoint
    {
        private static readonly HashSet<string> ProtectedExtensions =
            new HashSet<string>(StringComparer.OrdinalIgnoreCase)
            {
                ".eot", ".ttf", ".woff", ".woff2", ".otf",
                ".jpg", ".jpeg", ".png", ".gif", ".svg", ".webp", ".avif", ".ico",
                ".js", ".css", ".wasm"
            };

        private static readonly HashSet<string> PathAllowList =
            new HashSet<string>(StringComparer.OrdinalIgnoreCase)
            {
                "/img/og-default.png",
                "/favicon.ico"
            };

        private static readonly string[] BotUAs =
        {
            "googlebot", "bingbot", "baiduspider", "sogou", "360spider", "yisouspider",
            "bytespider", "yandexbot", "duckduckbot", "applebot",
            "twitterbot", "facebookexternalhit", "slackbot", "discordbot", "telegrambot",
            "linkedinbot", "pinterestbot", "micromessenger", "qq/"
        };

        private static readonly ConcurrentDictionary<string, Window> Windows =
            new ConcurrentDictionary<string, Window>();

        private static readonly Timer CleanupTimer = new Timer(
            _ => Cleanup(), null, TimeSpan.FromMinutes(1), TimeSpan.FromMinutes(1));

        private const int MaxTrackedIPs = 50000;

        private sealed class Window
        {
            public long StartTicks;
            public int Count;
        }

        public static Task HandleAsync(HttpContext context)
        {
            try
            {
                if (!IsValidEdgeSecret(context.Request))
                {
                    return Deny(context);
                }

                if (!TryGetSingleHeader(context.Request, "X-QN-PATH-7f3c", out string path) ||
                    !TryGetSingleHeader(context.Request, "X-QN-CIP-7f3c", out string ip) ||
                    !TryGetSingleHeader(context.Request, "X-QN-HOST-7f3c", out string host))
                {
                    return Deny(context);
                }

                if (!path.StartsWith("/") || path.Contains("..") ||
                    !string.Equals(host, "www.speedrunners.cn", StringComparison.OrdinalIgnoreCase))
                {
                    return Deny(context);
                }

                path = path.Split('?')[0];

                // 限流先于业务判断：被拒的请求也要计数，防止用拒绝流量打爆鉴权服务
                if (!IsValidIP(ip) || IsRateLimited(ip, 600))
                {
                    return Deny(context);
                }

                if (PathAllowList.Contains(path))
                {
                    return Allow(context);
                }

                string ext = GetExtension(path);
                if (!ProtectedExtensions.Contains(ext))
                {
                    return Allow(context); // 防御性放行：CDN 不应回调未保护类型
                }

                bool allowed =
                    HasAllowedReferer(context.Request) ||
                    IsSameOriginSubresource(context.Request) ||
                    HasBotUA(context.Request);

                return allowed ? Allow(context) : Deny(context);
            }
            catch
            {
                // 端点内异常不允许逃逸：避免 log4net root all 逐请求写错误栈
                return Deny(context);
            }
        }

        private static Task Allow(HttpContext context)
        {
            context.Response.StatusCode = StatusCodes.Status200OK;
            return Task.CompletedTask;
        }

        private static Task Deny(HttpContext context)
        {
            context.Response.StatusCode = StatusCodes.Status403Forbidden;
            return Task.CompletedTask;
        }

        private static bool TryGetSingleHeader(HttpRequest request, string name, out string value)
        {
            value = null;
            if (!request.Headers.TryGetValue(name, out var values) || values.Count != 1)
            {
                return false;
            }
            value = values[0];
            return !string.IsNullOrWhiteSpace(value);
        }

        private static bool IsValidEdgeSecret(HttpRequest request)
        {
            string expected = AppSettings.GetConfig("CdnAuth", "EdgeSecret");
            if (string.IsNullOrEmpty(expected)) return false;

            // 头名字带随机后缀，降低被用户同名头覆盖/猜测的概率
            if (!request.Headers.TryGetValue("X-QN-Edge-Auth-7f3c", out var values)) return false;

            foreach (var value in values)
            {
                if (FixedTimeEquals(value, expected)) return true;
            }
            return false;
        }

        private static bool FixedTimeEquals(string a, string b)
        {
            if (a == null || b == null) return false;
            var aa = Encoding.UTF8.GetBytes(a);
            var bb = Encoding.UTF8.GetBytes(b);
            return aa.Length == bb.Length && CryptographicOperations.FixedTimeEquals(aa, bb);
        }

        private static bool IsValidIP(string ip)
        {
            return System.Net.IPAddress.TryParse(ip, out _);
        }

        private static bool HasAllowedReferer(HttpRequest request)
        {
            string referer = request.Headers["Referer"].ToString();
            if (!Uri.TryCreate(referer, UriKind.Absolute, out var uri)) return false;

            string host = uri.Host.ToLowerInvariant().TrimEnd('.');
            return host == "speedrunners.cn"
                || host.EndsWith(".speedrunners.cn", StringComparison.Ordinal)
                || host.EndsWith(".qiniu.com", StringComparison.Ordinal);
        }

        private static bool IsSameOriginSubresource(HttpRequest request)
        {
            string site = request.Headers["Sec-Fetch-Site"].ToString();
            string dest = request.Headers["Sec-Fetch-Dest"].ToString();

            if (!string.Equals(site, "same-origin", StringComparison.OrdinalIgnoreCase)) return false;

            return dest == "script"
                || dest == "style"
                || dest == "image"
                || dest == "font";
        }

        private static bool HasBotUA(HttpRequest request)
        {
            string ua = request.Headers["User-Agent"].ToString().ToLowerInvariant();
            foreach (var bot in BotUAs)
            {
                if (ua.Contains(bot)) return true;
            }
            return false;
        }

        private static bool IsRateLimited(string ip, int limitPerMinute)
        {
            long now = DateTime.UtcNow.Ticks;
            if (Windows.Count > MaxTrackedIPs)
            {
                Cleanup();
            }

            var w = Windows.GetOrAdd(ip, _ => new Window { StartTicks = now });

            lock (w)
            {
                if (now - w.StartTicks > TimeSpan.FromMinutes(1).Ticks)
                {
                    w.StartTicks = now;
                    w.Count = 0;
                }
                return ++w.Count > limitPerMinute;
            }
        }

        private static void Cleanup()
        {
            long cutoff = DateTime.UtcNow.AddMinutes(-2).Ticks;
            foreach (var pair in Windows)
            {
                if (pair.Value.StartTicks < cutoff)
                {
                    Windows.TryRemove(pair.Key, out _);
                }
            }
        }

        private static string GetExtension(string path)
        {
            int slash = path.LastIndexOf('/');
            int dot = path.LastIndexOf('.');
            return dot > slash ? path.Substring(dot).ToLowerInvariant() : "";
        }
    }
}
```

配置示例（**只放服务器本地**的 `appsettings.Production.json`，该文件已在 `.gitignore`）：

```json
{
  "CdnAuth": {
    "EdgeSecret": "<64位随机值>"
  }
}
```

> 读取方式沿用项目现有 `AppSettings.GetConfig("CdnAuth", "EdgeSecret")`（`SpeedRunners.Utils/AppSettings.cs:26-38`）。也可以在部署时用环境变量 `CdnAuth__EdgeSecret` 注入；不要把真实值写进 `appsettings.json`、`docker-compose.prod.yml` 或仓库。
>
> 示例中的头名 `X-QN-PATH-7f3c` 等是占位；实际头名按 §4.2 G3 的验证结果配置，越随机越好。**不要直接使用 `X-QN-Path` / `X-QN-Client-IP` 这类固定名。**
>
> `IsRateLimited` 的 600/分钟只是占位，必须按 §8 的观测数据配置；`MaxTrackedIPs` 和无界 IP 攻击的取舍要在压测里验证。

#### 4.5.2 限流语义

- 单实例内存计数：扩容后每个实例各算一份，实际阈值会放大；如果要多实例，改用共享存储或接受近似。
- 先于业务判断计数，包含被拒请求；否则攻击者可以用“无 Referer/伪造 UA”的请求绕过计数。
- 阈值可配置；上线前先只记录不拦截 7 天，取正常用户单 IP 每分钟峰值的 3～5 倍作为初始值。
- 共享 NAT（学校/公司）容易同 IP 多人，阈值要留余量；IPv6 隐私地址会削弱单 IP 限流效果。
- 需要清理/容量上限，防止大量 IP 撑爆内存；示例只是骨架，生产实现要有指标和告警。

### 4.6 Nginx 接入（完整改动）

当前 `SpeedRunners.UI/nginx/default.conf` 有三个 server 块：

1. `cdn.speedrunners.cn:80` 静态源站（1-42 行）：**保持不变**。
2. `api.speedrunners.cn:443`（43-57 行）：需要改。
3. `speedrunners.cn:80` → `https://www`（58-61 行）：**保持不变**。

API 块当前在 **server 级**有：

```nginx
if ($http_origin != "https://www.speedrunners.cn") {
  return 403;
}
```

七牛回调通常不带 `Origin`，会被直接 403。改成：

```nginx
upstream srlab_api_auth {
    server srlab-api:80;
    keepalive 64;
}

server {
  listen 443 ssl default_server;
  server_name api.speedrunners.cn;
  ssl_certificate /etc/nginx/conf.d/api.speedrunners.cn.crt;
  ssl_certificate_key /etc/nginx/conf.d/api.speedrunners.cn.key;

  # 七牛回源鉴权专用：不走 Origin 白名单，不写访问日志
  location = /api/cdn/auth {
    access_log off;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_set_header Host api.speedrunners.cn;
    proxy_connect_timeout 500ms;
    proxy_send_timeout 800ms;
    proxy_read_timeout 800ms;
    proxy_next_upstream off;
    proxy_pass http://srlab_api_auth/api/cdn/auth;
  }

  location / {
    if ($http_origin != "https://www.speedrunners.cn") {
      return 403;
    }
    proxy_pass http://srlab-api/;
  }
}
```

说明：

- `listen 443 ssl default_server;` 是为了应对七牛回调 Host 是用户原 Host（可能是 `www.speedrunners.cn`）的情况；当前 443 只有 api 一个 server 块，加上显式 `default_server` 后，未来新增 443 站点也不会把回调路由走。上线前用 G6 实测确认。
- `proxy_read_timeout 800ms` 要比七牛 `timeLimit`（建议 1000ms）短，避免七牛已超时、nginx worker 还在等上游，造成堆积。
- `access_log off` 防止高频回调把访问日志打爆；流量分析看七牛 CDN 日志。
- `keepalive` 降低高频小请求的建连开销；Docker 重建 API 容器后如出现上游解析问题，reload nginx（现有部署也需要同样处理）。
- `default_server`/`proxy_read_timeout` 都要在 `nginx -t` 和 G6 回归里验证；不要只改片段就上线。
- 生产 nginx 配置是服务器本地挂载 `./SpeedRunners.UI/nginx`；仓库改完必须同步服务器并 reload，CI 只发镜像不会自动改。

### 4.7 七牛控制台/API 配置清单

| 配置项 | 建议值 | 说明 |
| --- | --- | --- |
| 访问控制 → 回源鉴权 | 先不要开；完成 §4.2 后再开 | 与时间戳互斥（400520） |
| 鉴权地址 | `https://api.speedrunners.cn/api/cdn/auth` | 必须公网可达、证书有效 |
| 鉴权请求方法 | GET | 支持 GET/POST/HEAD |
| 鉴权对象 | 指定文件后缀：`eot,ttf,woff,woff2,otf,jpg,jpeg,png,gif,svg,webp,avif,ico,js,css,wasm` | 控制台若要求不带点就按控制台；`path` 参数官方“暂不支持” |
| 鉴权参数 | 留空 | 不需要把用户 query 传给鉴权服务 |
| 回调参数（更多参数） | `X-QN-CIP-xxxx`=请求 IP；`X-QN-PATH-xxxx`=请求 path；`X-QN-HOST-xxxx`=请求 host；`X-QN-Edge-Auth-xxxx`=固定密钥 | 头名随机化；具体字段以控制台/API 的 `userAuthReqConf` 为准 |
| 成功状态码 | 200 | 鉴权服务只返回 200/403 |
| 失败状态码 | 403 | 不要返回 JSON 包着的 200 |
| 鉴权超时 `timeLimit` | 1000ms（范围 100–10000ms） | 按 G7 实测调；`strict=false` 下用户最多多等这么久 |
| 超时后 `strict` | 灰度期 `false`；没有独立 HA 鉴权服务前不要改 `true` | 单实例 + strict=true = API 重启全站静态 403 |
| `isQiniuPrivate` | false | 不是七牛私有 bucket |
| 鉴权结果缓存 | **先关闭** | G4 未确认缓存键前不要开 |
| Referer 防盗链 | 保留白名单；`nullReferer=true` | 解决首页直接访问 403 |
| 强制 HTTPS | 开启 | 统一协议，减少双协议重复流量 |
| 用量封顶 | 开启（阈值待定） | 账单保险；有约 10 分钟时延，触发前用量照常计费 |
| IP/UA 黑名单 | 保留 | 辅助止血，不作为长期主方案 |

配置修改需要 **5-10 分钟生效**；回滚同样按 5-10 分钟估算，不要把 Referer 的 1 小时窗口套到所有配置。

### 4.8 源站暴露与域名清单（上线前置）

- 七牛「回源鉴权」不校验 CDN → 源站；`http://cdn.speedrunners.cn/static/...` 目前公网可直接下载，完全绕过 CDN 和鉴权。
- 七牛回源配置文档没有“自定义回源请求头（固定 header）”的能力；API 文档的高级回源支持 `addr` 带端口（示例 `1.1.1.1:8080`），所以可选：
  1. 向七牛确认**回源 IP 段**；在源站 nginx 的 `cdn.speedrunners.cn` server 块 `allow` 这些段、`deny all`，并定期更新。
  2. 把源站换到独立端口（如 8080），高级回源配 `addr:8080`，安全组只对七牛回源 IP 开；没有 IP 段时至少降低暴露面，但不能算强安全。
  3. 源站 nginx 对非 CDN 来源做访问日志监控/限速/封禁（缓解，不根治）。
- **上线回源鉴权前必须二选一**：完成源站 allowlist/独立端口，或明确接受“源站仍可直连，本方案只控七牛 `www` 账单”的残余风险。
- 域名清单：
  | 域名 | 用途 | 本方案 |
  | --- | --- | --- |
  | `www.speedrunners.cn` | 站点静态资源 | 纳入 |
  | `cdn-img.speedrunners.cn` | MOD 封面图 | 默认不纳入；若封面图也是账单大头，需单独评估（同样受 Referer/空 Referer/UA 影响） |
  | `cdn-mod.speedrunners.cn` | MOD 私有下载 | 已有 10 分钟私有签名，不纳入 |

---

## 5. 密钥存放与轮换

### 5.1 回源鉴权（推荐方案）

- 只有一个共享密钥：七牛回调时放在随机命名的 `X-QN-Edge-Auth-xxxx` 头里；服务端从 `appsettings.Production.json` 的 `CdnAuth:EdgeSecret` 读取（或环境变量 `CdnAuth__EdgeSecret`）。
- 存放位置：
  - 服务器本地 `/root/home/srlab/SpeedRunners.API/SpeedRunners/appsettings.Production.json`（已 gitignore、已只读挂载进容器）；
  - 七牛控制台的“回调参数”配置里；
  - 不写前端、不写仓库、不写 `docker-compose.prod.yml`、不写日志。
- 轮换步骤：
  1. 生成新的 64 位随机值。
  2. 服务端同时接受新旧两个值（配置里加 `EdgeSecretNext`，代码两个都比对）。
  3. 部署/重启 API。
  4. 七牛控制台把回调参数改成新值。
  5. 观察鉴权成功率无异常（建议 24 小时），再删除旧值并重启。
- 影响面：密钥只用于 CDN → 鉴权服务，不与用户 URL 耦合；轮换不会让用户链接失效。
- 局限：七牛没有文档化的“对回调请求做 HMAC 签名”能力；共享密钥只能证明“调用方知道密钥”，不能防重放。若密钥泄露，攻击者可以刷鉴权接口，但拿不到 CDN 放行（CDN 只信自己的回调结果）；仍应限流 + 轮换。

### 5.2 时间戳方案（不推荐，仅说明）

- 主/备 key 配在七牛控制台，业务服务端保存同一份；前端永远拿不到。
- 轮换：服务端先用新 key 签，七牛主/备 key 同时接受新旧；等超过最大有效期后再下线旧 key。
- 旧链接失效：超过 `t` 自动 403；这是回源鉴权做不到的。
- 再次强调：当前 SPA 没有服务端签名注入点，落地成本不在密钥管理，而在交付链路改造；且时间戳与回源鉴权互斥。

---

## 6. 前端如何生成和加载“带签名的静态资源 URL”

### 6.1 推荐方案（回源鉴权）：不需要改前端

- 资源 URL 保持现状：`/static/js/...`、`/static/fonts/...`、`/static/img/...`，不带任何 `sign/t`。
- 浏览器正常加载；CDN 边缘回调鉴权服务；通过后照常返回。
- 前端代码里不出现任何密钥；`index.html`、CSS、webpack runtime 都不需要改。
- 鉴权失败时 CDN 返回 403；当前前端没有“刷新签名”的概念，也**不建议**为此加逻辑。真正浏览器正常加载不会触发；如果用户隐私设置极端到 Referer 和 Sec-Fetch 都没有，属于已知边界。
- MOD 封面图（`cdn-img`）如果纳入保护，前端也无需改 URL；但分享预览/直链场景要单独决策。
- 如果以后要“登录用户才能看高清图/下载”等更强控制，再单独设计短期签名 URL 或签名 Cookie；不要和本次防盗刷混在一起。

### 6.2 时间戳方案（如果未来改 SSR/边缘渲染）

那时才需要：

- 服务端渲染/边缘改写 HTML，给初始 JS/CSS 加 `sign/t`；
- 改写 CSS 内的字体/图片 URL，或改用可拦截的加载方式；
- 给 webpack runtime 注入签名逻辑（签名在服务端完成，前端只拿结果，不能拿 key）；
- 处理 chunk 加载失败/签名过期的重试。
- 这套改造的工作量和回归面远大于本次方案，不建议现在做。

---

## 7. 缓存策略与鉴权参数处理

### 7.1 推荐方案（回源鉴权）的缓存策略

| 资源 | 现状 | 建议 |
| --- | --- | --- |
| `index.html` | 源站 `no-cache, no-store, must-revalidate` | 保持；不要被 CDN 缓存规则覆盖 |
| `verify.json` | 源站 no-cache | 保持；版本探测依赖它 |
| `/static/**` contenthash 资源 | 源站 `max-age=31536000, immutable` | 保持；URL 不带鉴权参数，缓存键不变 |
| `/sitemap.xml` | 源站 1 小时 | 保持；不在鉴权后缀列表 |
| 403 响应 | — | 用 G5 验证 CDN 不缓存；鉴权失败不应被缓存成“永久 403” |
| 鉴权结果缓存 | 七牛可选 | **先关闭**，原因见 §7.3 |

关键点：**回源鉴权不改 URL，所以不会出现“不同 sign 导致缓存碎片”或“缓存键忽略鉴权参数导致未鉴权访问”的问题。** 这是它相对时间戳的最大工程优势。

### 7.2 如果未来用时间戳

必须额外确认/配置：

- CDN 缓存键要忽略 `sign`、`t`，否则每个签名都是新缓存对象，命中率崩掉；
- 回源时要“去参数回源”（七牛支持去除指定参数），避免源站收到无用参数；
- 但要小心：缓存键忽略鉴权参数后，未签名请求不能命中已缓存的签名内容——需要确认七牛的鉴权是在缓存查找之前执行，还是之后。这个顺序必须在测试环境验证，不能想当然。
- 这也是不建议现在上时间戳的原因之一。

### 7.3 为什么“鉴权结果缓存”先关闭

七牛支持缓存鉴权结果（全部/成功/失败 + TTL），但文档没有说明缓存键是否包含客户端 IP、Referer、UA：

- 如果只按 URL 缓存“成功”，第一个正常用户通过后，盗刷者在 TTL 内都能蹭过——限流也绕过了。
- 如果只按 URL 缓存“失败”，一个坏请求可能让其他正常用户也被 403。
- 在 G4 确认之前，保持关闭；如果确认是按“URL + 客户端特征”缓存，再考虑成功结果 30～60 秒短缓存，降低鉴权 QPS。

---

## 8. 灰度、回滚、监控告警

### 8.1 推荐顺序（先基线，后鉴权）

**阶段 0：零代码基线 + 观测（1～2 周，先做）**

1. CDN 允许空 Referer。
2. 强制 HTTPS。
3. 用量封顶 + 80% 告警（阈值按最近 30 天峰值定）。
4. 保留 Referer 白名单、IP/UA 黑名单。
5. 记录 CDN 日志的 TOP Referer/UA/IP、静态请求峰值、缓存命中率、账单趋势。
6. 验证：地址栏直接打开首页 200；`http://` 自动跳 `https://`；sitemap/分享图正常。
7. **决策点 A**：如果基线后盗刷明显下降或可接受，停止，不上回源鉴权。

**阶段 1：前置验证（不改变线上）**

1. 完成 §4.2 的 G1～G7，留下记录/截图/压测数据。
2. 决策点 B：任何一条不成立，停止或缩范围。
3. 决策点 C：按 §4.3 判断容量；不满足就缩范围/独立服务，不能硬上。

**阶段 2：部署鉴权服务，但不接 CDN**

1. 新增裸端点；如果容量评估要求，拆独立小服务/副本。
2. 直接 curl 测试：带正确密钥 + path/IP/host → 200；不带密钥/多值头/错误 host → 403。
3. 正常 API 回归：带 `Origin: https://www.speedrunners.cn` 的接口仍正常；不带 Origin 仍按现状 403。
4. 此时 CDN 还没有回调，线上行为不变。

**阶段 3：只保护字体后缀（最低风险）**

1. 鉴权对象只填 `eot,ttf,woff,woff2,otf`。
2. `strict=false`；鉴权缓存关闭。
3. 验证：首页图标、Material Design Icons、各页面字体正常；直接 curl 字体（无 Referer/无 Sec-Fetch）→ 403；带站点 Referer → 200。
4. 观察 24～48 小时：鉴权 QPS、p95、403 比例、API/服务 CPU、CDN 字体流量。

**阶段 4：扩展到图片**

1. 加 `jpg,jpeg,png,gif,svg,webp,avif,ico`。
2. 重点验证：`/img/og-default.png` 分享预览、favicon、各页面图片、MOD 封面图（如果纳入）。
3. 观察 24～48 小时。

**阶段 5：扩展到 JS/CSS（体验影响最大）**

1. 加 `js,css,wasm`。
2. 重点验证：首页首屏、SPA 路由直接打开、动态 chunk、预渲染页面。
3. 观察 48 小时。

**阶段 6：是否收紧 `strict`**

1. 只有独立鉴权服务、至少双副本/可自动回退、并有熔断时，才考虑 `strict=true`。
2. 否则长期保持 `strict=false`，明确它会削弱防护价值（鉴权挂了就放行）。
3. 限流从“只记录”切到“拦截”（阈值按观测值）。

### 8.2 回滚

- 七牛配置 5-10 分钟生效；关闭回源鉴权或改回 `strict=false` 也需要这个窗口，不是秒级。
- 因为不改 URL/前端，回滚不需要清缓存、不需要发版。
- 如果鉴权代码有问题：回滚 `srlab-api` 镜像到上一版；鉴权关闭后旧版本不影响线上。
- 如果 nginx 改动导致 API 异常：回滚 `default.conf` 并 reload；保留改动前备份。
- 每次控制台变更记录截图/变更单；避免在 5-10 分钟窗口内连续改。

### 8.3 监控与告警

| 对象 | 指标 | 建议告警 |
| --- | --- | --- |
| CDN | 403 比例 | 5 分钟内 > 5%（可能是配置错或攻击） |
| CDN | 带宽/流量/请求数 | 小时同比 > 2～3 倍；用量封顶 50%/80%/90% |
| CDN | 按 URL/后缀 TOP | 字体/图片/JS 突增；TOP IP/UA 异常 |
| 鉴权服务 | **绝对容量**：最大可持续 QPS、p95、线程池队列、GC、连接数 | 达到压测容量的 50% 告警；队列持续增长 |
| 鉴权服务 | 超时率/5xx | > 1% 持续 5 分钟 |
| 端到端 | 首屏 p95、首字节时间 | 与基线相比明显恶化（不要只看服务内部 p95） |
| API/服务器 | CPU、内存、连接数、容器重启 | CPU > 70% 持续 10 分钟；重启次数 > 0 |
| 源站 | 非 CDN 来源访问量 | 突增时排查是否被绕过 |

日志注意：

- 鉴权服务不逐请求写盘；用内存聚合 + 每分钟摘要 + 采样拒绝日志。
- nginx 鉴权 location `access_log off`。
- `log4net.config` 是 root `all` + 文件 appender；裸端点必须 try/catch，避免未捕获异常被框架逐请求写错误栈。生产实现要确认日志级别和采样，不要新增无轮转的大日志。
- `docker-compose.prod.yml` 目前没有 `logging` 限额；建议另起一个运维任务给所有服务加 `json-file / max-size / max-file`，并确认现有 disk-guard 覆盖容器日志。
- 流量分析优先用七牛 CDN 日志/统计，不靠业务日志。

---

## 9. 兼容性处理

| 场景 | 行为 | 处理 |
| --- | --- | --- |
| 浏览器地址栏直接打开首页 | 首页 HTML 不鉴权；空 Referer 已允许 | 200，正常 |
| SPA 路由直接打开（`/rank`、`/profile/...`） | nginx fallback 到 `index.html`；HTML 不鉴权 | 200；子资源带 Referer 或 Sec-Fetch → 通过 |
| 页面图标/字体/图片 | 受保护后缀；浏览器带 Referer/Sec-Fetch | 正常；隐私设置极端导致两者都缺失时可能 403，属于已知边界 |
| 站点地图 `/sitemap.xml` | `.xml` 不在保护后缀；源站代理 API | 正常，爬虫可抓 |
| `robots.txt` | `.txt` 不在保护后缀 | 正常 |
| 分享预览 `og-default.png` | `.png` 受保护，但在显式白名单 | 200；微信/Twitter/Facebook 等无需依赖 UA |
| MOD 封面图分享预览 | `cdn-img.speedrunners.cn`，默认不纳入 | 若纳入，需单独验证微信/QQ/Discord 抓取；否则分享可能没有封面 |
| 搜索引擎渲染 | JS/CSS/字体受保护；bot UA 放行 | Googlebot/Bingbot/Baiduspider/Sogou/360/Yisou/Bytespider 等；UA 可伪造，靠限流 |
| 用户直接打开资源 URL | 无 Referer、无 Sec-Fetch | 403（有意）；如果业务要求允许，见 §11 |
| 用户复制图片到新标签页 | 通常带页面 Referer | 正常 |
| 微信/QQ/Discord 分享图片 | 可能无 Referer 或特殊 UA | `og-default.png` 白名单保底；其他图片需单独决策 |
| 隐私浏览器/老浏览器 | Referer 被剥、无 Sec-Fetch | 可能 403；这是公共站点的可用性回退，见 §11 |
| HTTP 访问 | 强制 HTTPS | 301/302（以实际验证为准），路径和 query 保留 |
| API 调用 | 鉴权 location 之外仍走原 Origin 白名单 | 不受影响 |
| MOD 下载 | 现有私有 bucket 10 分钟签名 | 不受影响 |

### 9.1 验收测试清单（上线前逐条打勾）

- [ ] `curl -I https://www.speedrunners.cn/` 无 Referer → 200。
- [ ] `curl -I http://www.speedrunners.cn/` → 跳转 `https://`。
- [ ] 浏览器直接打开首页，控制台无字体/图片/JS 403。
- [ ] 直接打开 `/rank`、`/profile/<id>`，刷新无 403。
- [ ] 无 Referer curl 字体 → 403；带 `Referer: https://www.speedrunners.cn/` → 200。
- [ ] 带 `Sec-Fetch-Site: same-origin` + `Sec-Fetch-Dest: font`、无 Referer → 200。
- [ ] `curl https://www.speedrunners.cn/img/og-default.png` 无 Referer → 200。
- [ ] `curl https://www.speedrunners.cn/sitemap.xml` → 200；`robots.txt` → 200。
- [ ] 鉴权接口带正确密钥 → 200；错误/缺失/多值头 → 403。
- [ ] 正常 API（带 Origin）→ 200；无 Origin → 仍 403（保持现状）。
- [ ] 海外节点访问首页，记录首屏资源和端到端延迟（至少美西/欧洲/新加坡各一次）。
- [ ] 403 响应不被 CDN 长缓存；关闭鉴权后按 5-10 分钟窗口恢复。

---

## 10. 残余风险与待确认项

| # | 事项 | 影响 | 处理 |
| --- | --- | --- | --- |
| 1 | 回源鉴权在账号套餐内、有无 QPS/配置限制 | 可能无法开启或有限制 | G1；控制台/工单确认 |
| 2 | 回调是否原样转发 Referer/UA/Sec-Fetch | 规则依赖这些头；丢失会误判 | G2；测试端点验证 |
| 3 | 用户同名头覆盖/追加行为 | 可污染路径白名单或限流键 | G3；随机头名 + 严格单值校验 |
| 4 | 鉴权结果缓存 key | 开缓存可能让盗刷者蹭放行 | G4；先关闭 |
| 5 | 403 是否被 CDN 缓存 | 可能误伤或绕过 | G5；实测 |
| 6 | 回调 Host 与 nginx 路由 | 未来新增 443 站点可能路由错 | G6；`default_server` + 回归 |
| 7 | 全球边缘 → 国内 API 延迟/容量 | 海外首屏变慢、超时；单实例被打满 | G7 + §4.3；不满足就缩范围/独立服务/放弃 |
| 8 | 源站 `cdn.speedrunners.cn:80` 公网可直连 | 绕过 CDN 和鉴权 | §4.8；上线前置或明确接受 |
| 9 | Referer/UA/Sec-Fetch 可伪造 | 无法做到 URL 不可伪造 | 限流 + IP/UA 黑名单 + 用量封顶；接受这是成本抬升 |
| 10 | 鉴权服务单实例，不满足严格 HA | API 重启/过载会影响全站静态资源 | 独立服务/副本/熔断；否则长期 `strict=false` |
| 11 | 日志/异常路径落盘 | 可能重演盘满事故 | 端点 try/catch；不逐请求日志；compose 日志限额 + disk-guard |
| 12 | 共享 NAT/IPv6 隐私地址 | 限流误伤或失效 | 观测后定阈值；接受近似 |
| 13 | `cdn-img` 未纳入 | MOD 封面图仍可能被盗刷 | 按账单决定是否单独纳入 |
| 14 | 直接打开图片/微信分享 403 | 用户体验回退 | §11 拍板；`og-default.png` 白名单保底 |

**最重要的三条：**

1. 没有 G4 的安全缓存键，就必须按全量边缘请求算鉴权 QPS；单实例扛不住就不要上。
2. 没有独立 HA 鉴权服务，就不要把 `strict` 改成 `true`。
3. 源站直连不解决，防盗刷只做了一半。

---

## 11. 需要你拍板的项

1. **路线**：先零代码基线 + 观察 1～2 周（推荐），还是直接进入回源鉴权的 G1～G7 验证？
2. **“URL 5～15 分钟失效”是不是硬指标？**
   - 是：本方案不满足，应另立时间戳/SSR 项目。
   - 否：继续按“回源鉴权（条件性）”推进。
3. **如果上回源鉴权，超时策略**：
   - 长期 `strict=false`（推荐，除非做到 HA）：鉴权挂了放行，可用性优先；
   - 或投入独立鉴权服务/副本/熔断后改 `strict=true`：安全优先，但成本和运维上升。
4. **保护范围**：字体 → 图片 → JS/CSS 分阶段（推荐）；还是只保护字体/图片；还是一次全上？
5. **域名范围**：只保护 `www`（推荐先这样），还是把 `cdn-img` 的 MOD 封面图也纳入？
6. **源站**：上线前完成 allowlist/独立端口（推荐），还是明确接受源站可直连的残余风险？
7. **直接打开资源 URL**：接受 403（推荐，除白名单图），还是为了体验允许空 Referer 的图片请求（会明显削弱图片防盗）？
8. **用量封顶**：触发后自动下线域名（建议较高阈值 + 80% 告警），还是只告警不下线？

---

## 12. 实施清单（审核通过后）

### 12.1 先做（不依赖选型）

- [ ] CDN 允许空 Referer。
- [ ] CDN 强制 HTTPS。
- [ ] 用量封顶 + 80% 告警；确认通知渠道。
- [ ] 拉 30 天 CDN 日志/统计：静态请求峰值、缓存命中率、TOP Referer/UA/IP、账单。
- [ ] 观察 1～2 周，记录基线。

### 12.2 回源鉴权前置验证（不改变线上）

- [ ] G1 套餐/限制。
- [ ] G2 头转发。
- [ ] G3 同名头覆盖/追加行为。
- [ ] G4 鉴权缓存 key。
- [ ] G5 403 缓存。
- [ ] G6 Host/nginx 路由。
- [ ] G7 延迟/容量压测。
- [ ] 决策点 B/C；不通过则停止或缩范围。

### 12.3 代码（仅在前置验证通过后）

- [ ] 新增 `SpeedRunners.API/SpeedRunners/Middleware/CdnAuthEndpoint.cs`（裸端点、随机头名校验、Host/路径/后缀、Referer/Sec-Fetch/UA、限流、try/catch）。
- [ ] `Startup.cs` 的 `UseEndpoints` 加 `endpoints.MapGet("/api/cdn/auth", CdnAuthEndpoint.HandleAsync);`。
- [ ] 单元测试：密钥缺失/错误、多值头、Host、路径白名单、后缀过滤、Referer 解析、Sec-Fetch、bot UA、限流窗口/清理。
- [ ] 不新增 MVC Controller，避免 `ResponseFilter` 包装。
- [ ] 如果容量评估要求，拆独立小服务/副本。

### 12.4 配置

- [ ] 服务器本地 `appsettings.Production.json` 增加 `CdnAuth:EdgeSecret`（随机 64 位，不入库）；或环境变量 `CdnAuth__EdgeSecret`。
- [ ] 七牛控制台按 §4.7 配置；密钥与服务器一致。
- [ ] 用量封顶/告警通知渠道确认已开。

### 12.5 Nginx

- [ ] 修改 `SpeedRunners.UI/nginx/default.conf`：Origin 判断移入 `location /`；新增鉴权精确 location；`default_server`；短超时；`access_log off`；可选 keepalive upstream。
- [ ] 同步到服务器挂载目录；`nginx -t` + reload。
- [ ] 回归普通 API 的 Origin 白名单行为。

### 12.6 发布与验证

- [ ] 发布 `srlab-api` 镜像（GHCR）或独立鉴权服务。
- [ ] 按 §8.1 阶段 3→6 灰度；每阶段记录指标和回滚点。
- [ ] 按 §9.1 验收清单逐条验证。
- [ ] 在 `DEPLOY.md` 增加“CDN 回源鉴权”运维说明（鉴权地址、密钥位置、回滚开关、监控项、5-10 分钟生效窗口）。

### 12.7 运维加固

- [ ] 给 `docker-compose.prod.yml` 的所有服务加日志限额（`json-file / max-size / max-file`）。
- [ ] 确认 disk-guard 覆盖容器日志；鉴权服务不新增无轮转日志。
- [ ] 源站 allowlist/独立端口（如果拍板执行）。

### 12.8 前端

- [ ] 无改动。确认没有把任何密钥/鉴权逻辑写进 `SpeedRunners.UI`。

---

## 附录 A：时间戳防盗链的签名/验签示例（仅作对照，不用于本次）

算法（七牛文档）：

- `T = 过期 Unix 时间戳的 16 进制小写`
- `S = key + url_encode(path) + T`
- `SIGN = md5(S).to_lower()`
- URL 追加 `&sign=<SIGN>&t=<T>`

C# 签名示例：

```csharp
using System;
using System.Security.Cryptography;
using System.Text;

public static class QiniuTimestampSigner
{
    public static string SignUrl(string url, string key, DateTime expireUtc)
    {
        var uri = new Uri(url);
        string path = Uri.EscapeDataString(uri.AbsolutePath).Replace("%2F", "/");
        string t = ((long)(expireUtc - DateTime.UnixEpoch).TotalSeconds).ToString("x");

        using var md5 = MD5.Create();
        byte[] hash = md5.ComputeHash(Encoding.UTF8.GetBytes(key + path + t));
        var sb = new StringBuilder(hash.Length * 2);
        foreach (byte b in hash) sb.Append(b.ToString("x2"));

        string sign = sb.ToString();
        string separator = string.IsNullOrEmpty(uri.Query) ? "?" : "&";
        return $"{uri.Scheme}://{uri.Authority}{uri.AbsolutePath}{uri.Query}{separator}sign={sign}&t={t}";
    }
}
```

> 注意：`DateTime.UnixEpoch` 在 .NET Core 3.1 可用；如果项目实际目标框架不同，用 `new DateTime(1970,1,1,0,0,0,DateTimeKind.Utc)` 替代。此代码仅用于说明，不进入本次实施。

为什么本次不用：

- 需要所有资源 URL 带参数；当前 SPA 没有服务端注入点。
- CSS 内字体/图片、webpack 动态 chunk 无法自动带签名。
- 预渲染 HTML 不能烤死短期签名。
- 需要额外处理缓存键和回源去参数，且鉴权与缓存的执行顺序要实测。
- 与回源鉴权互斥，不能“两个都开”。

---

## 附录 B：官方文档依据

- 七牛 CDN 时间戳防盗链（常见问题）：https://developer.qiniu.com/fusion/1670/timestamp-hotlinking-prevention
- 七牛 CDN 时间戳防盗链（配置）：https://developer.qiniu.com/fusion/3841/timestamp-hotlinking-prevention-fusion
- 七牛 CDN 回源鉴权：https://developer.qiniu.com/fusion/3930/back-to-the-source-authentication
- 七牛 CDN Referer 防盗链：https://developer.qiniu.com/fusion/3839/domain-name-hotlinking-prevention
- 七牛 CDN 回源配置：https://developer.qiniu.com/fusion/4943/back-to-the-source-configuration
- 七牛 CDN HTTPS 配置：https://developer.qiniu.com/fusion/4952/https-configuration
- 七牛 CDN 用量封顶：https://developer.qiniu.com/fusion/13546/usage-capping
- 七牛 CDN 域名配置 API（timeLimit 100–10000ms、5-10 分钟生效、时间戳与回源鉴权互斥 400520）：https://developer.qiniu.com/fusion/13364/fusion-api-domain-config

---

## 附录 C：一句话给未来的自己

**回源鉴权是“门口保安按请求特征放行”，不是“每张门票都有有效期”。要门票过期，就得上时间戳；要时间戳，就得先改 SSR/边缘渲染。当前阶段先做零代码基线并观察，数据证明需要保安再请；请保安前先确认他扛得住人流、不会被假工牌骗、也不怕他请假。**
