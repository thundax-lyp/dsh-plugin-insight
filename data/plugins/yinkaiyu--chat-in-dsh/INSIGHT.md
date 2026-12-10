# Chat in DSH

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[645195f](https://github.com/YinkaiYu/chat-in-dsh/tree/645195f6ea486072b653c0f2f94e443ed7eb15db)

<!-- BEGIN META -->
[![GitHub ★ 53](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=53&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/YinkaiYu/chat-in-dsh) [![npm 30d 7,495](https://img.shields.io/static/v1?label=npm+30d&message=7%2C495&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/chat-in-dsh) [![最新发布 2026-12-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/chat-in-dsh)
<!-- END META -->

> **功能**：在 DSH 内挂载独立网页聊天面板，支持宿主消息代理及按需导入会话。

> **亮点**：减少跨窗口操作，并按需转换已有会话至独立面板。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：消息、暂存与同步依赖宿主访问限制，缺关键服务时需要重点验证；导入确认只清理本地暂存。[Q02](#research-q02) [Q03](#research-q03)

**本文目录**

- [1 插件分析](#detail-section-1)
  - [1.1 用途与适用场景](#detail-section-2)
  - [1.2 能力、流程与成本](#detail-section-3)
  - [1.3 工程亮点](#detail-section-4)
  - [1.4 主要限制](#detail-section-5)
  - [1.5 使用建议](#detail-section-6)
  - [1.6 核查说明与分析版本](#detail-section-7)
- [2 未来设计假设（未验证）](#detail-section-8)
- [3 辅助信息](#detail-section-9)
- [4 研究问题与完整回答](#detail-section-10)
  - [Q01 · 网页聊天怎样通过宿主发出请求？](#detail-section-11)
  - [Q02 · DSH 会话导入与网页同步各自做什么？](#detail-section-12)
  - [Q03 · 采用前怎样确认路由授权与留存？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：个人用户希望在 DSH 内做普通对话，并选择少量既有会话到网页面板继续。

单独打开普通网页或使用原生 DSH 会话，手工转录所需内容。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 聊天面板 | 在 DSH 切换普通聊天 | 依赖宿主与上游权限 |
| 一次性导入 | 转录指定已有会话 | 含暂存且确认后仅清理暂存 |
| 账户同步 | 读取网页历史 | 独立权限及留存 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 支持的 DSH Web 与宿主凭据 | 消息代理需要 | 创建面板并与上游连接 | 回原生 |
| 宿主信任机制 | 日常采用需要 | 边界控制 | 未验证则不用真实资料 |
| 独立网页账号 | 历史同步需要 | 获取网页原有资料 | 保持不启用 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户选择隔离配置及虚构对话 | 核查路由访问范围 |
| 试验 | 验证一条普通对话和可选导入 | 原会话、目标和暂存可核对 |
| 停止 | 停用并检查各存储状态 | 有疑问则回原生 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 兼容宿主及测试资料 | 检查凭据和来源 | 时长未知 |
| 运行 | 上游请求和本地资料 | 核对账单和导入 | 费用未知 |
| 退出 | 保存允许的源记录 | 清查插件与浏览器状态 | 未实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 窗口 | 在主宿主打开独立面板 | 实际节时 |
| 导入 | 请求及操作标识 | 原始附件和消息保真 |
| 同步 | 单独的读取与清除入口 | 实际留存 |

> **思考**：消息、暂存与同步依赖宿主访问限制，缺关键服务时需要重点验证；导入确认只清理本地暂存。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：减少跨窗口操作，并按需转换已有会话至独立面板。[Q01](#research-q01) [Q02](#research-q02)

消息代理、暂存与账户同步为各自路径，退出和权限需要按实际宿主判断。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

消息、暂存与同步依赖宿主访问限制，缺关键服务时需要重点验证；导入确认只清理本地暂存。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

用虚构资料对照普通会话。检查路由权限与存留后才评估扩大。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码确认接线和数据边界，宿主、上游账户和实际迁移未运行。

- 已检查：作者 README、包清单、源码路径 index.js、client.js、src/webview.js、src/dsh-import.js、src/web-sync-actions.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包入口、宿主代理、一次导入和同步代表路径。未运行及验证全部外部动作。
- 下一步：在独立 profile 中检查无凭据、是否允许访问、导入与退出各路径。

**分析版本**

- **仓库**：[YinkaiYu/chat-in-dsh](https://github.com/YinkaiYu/chat-in-dsh)
- **版本号**：1.5.2（[固定提交 645195f](https://github.com/YinkaiYu/chat-in-dsh/tree/645195f6ea486072b653c0f2f94e443ed7eb15db)）
- **版本日期**：2026-12-08（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

额外面板或缩短日常切换，需同时核对费用、授权及会话残留。[Q03](#research-q03)

在独立 profile 中检查无凭据、是否允许访问、导入与退出各路径。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 9 | 609 | — | — | 8963 |
| .js | source | 8 | 1883 | 1577 | 205 | — |
| .mjs | source | 1 | 115 | 92 | 12 | — |
| .js | test | 9 | 1190 | 1054 | 45 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/YinkaiYu/chat-in-dsh/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 14](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=14&color=737b86&logo=github)](https://github.com/YinkaiYu/chat-in-dsh/issues?q=is%3Aissue+created%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z) [![近30天关闭 12](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=12&color=737b86&logo=github)](https://github.com/YinkaiYu/chat-in-dsh/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核对网页聊天代理、导入及授权边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 网页聊天怎样通过宿主发出请求？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

希望在 DSH 内做普通对话的用户，可以在主工作区的独立面板里切换。宿主挂载静态页面和转发入口，将配置指定的上游地址与宿主账户能力或配置凭据组合，用于消息代理；没有凭据时报错。相较打开浏览器可减少切换，账户授权没有因此变成无成本，也不意味着继承宿主的代理工具。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:22-30](https://github.com/YinkaiYu/chat-in-dsh/blob/645195f6ea486072b653c0f2f94e443ed7eb15db/index.js#L22-L30)

宿主实际挂载网页聊天处理器。

```text
export function apply(ctx, config = {}) {
  const home = process.env.DSH_HOME || path.join(os.homedir(), '.dsh')
  const webview = createWebview(ctx, config, home)
  ctx.effect(() => ctx.webServer.register({
    kind: 'prefix',
    path: '/webchat',
    handler: (req, res) => webview(req, res),
  }), 'webchat.routes')
}
```

**依据 2 · 源码核查**：[client.js:470-480](https://github.com/YinkaiYu/chat-in-dsh/blob/645195f6ea486072b653c0f2f94e443ed7eb15db/client.js#L470-L480)

页面和侧栏注册。

<details>
<summary>查看原文（11行）</summary>

```text
        ctx.effect(() => ctx.slots.inject('main', () => ctx.slots.register({
          name: 'main',
          key: 'chat-in-dsh',
        }, Panel)), 'webchat.panel')

        ctx.effect(() => ctx.slots.inject('sidebar.panellist', () => ctx.slots.register({
          name: 'sidebar.panellist',
          id: 'chat-in-dsh',
          order: 20,
          label: '网页版',
        }, PanelIcon)), 'webchat.panellist')
```

</details>

**依据 3 · 源码核查**：[src/webview.js:123-150](https://github.com/YinkaiYu/chat-in-dsh/blob/645195f6ea486072b653c0f2f94e443ed7eb15db/src/webview.js#L123-L150)

宿主解析凭据，缺失返回失败。

<details>
<summary>查看原文（28行）</summary>

```text
export async function resolveUpstreamAuth(ctx, baseURL) {
  const token = await ctx.get('deepseekAccount')?.resolveToken(baseURL)
  if (token !== undefined) return { source: 'account', headers: { [TOKEN_HEADER]: token } }
  const ref = findApiKeyRef(ctx)
  let key
  try {
    const hit = await ctx.get('credentials')?.resolve(ref)
    key = hit?.value
  } catch {
    key = undefined
  }
  if (key === undefined || key.length === 0) {
    const ambient = process.env[ref]
    if (typeof ambient === 'string' && ambient.length > 0) key = ambient
  }
  if (key === undefined || key.length === 0) return undefined
  return { source: 'api-key', headers: { 'x-api-key': key } }
}

/** 上游请求原样转发，鉴权换成 DSH 的账户凭据或 API Key；SSE 直接透传。 */
async function proxyMessages(ctx, config, req, res) {
  const baseURL = config.baseURL || process.env.DEEPSEEK_BASE_URL || DEFAULT_BASE_URL
  const auth = await resolveUpstreamAuth(ctx, baseURL)
  if (auth === undefined) {
    sendJson(res, { error: { message: 'DSH 里没有可用的 DeepSeek 凭据：请登录 DeepSeek 账户，或在模型设置里配置 DeepSeek API Key' } }, 401)
    return
  }
  const body = await readBody(req)
```

</details>

**依据 4 · 源码核查**：[src/webview.js:165-176](https://github.com/YinkaiYu/chat-in-dsh/blob/645195f6ea486072b653c0f2f94e443ed7eb15db/src/webview.js#L165-L176)

上游错误或流式响应。

<details>
<summary>查看原文（12行）</summary>

```text
  if (!upstream.ok || upstream.body === null) {
    const text = await upstream.text().catch(() => '')
    res.writeHead(upstream.status, { 'content-type': 'application/json; charset=utf-8' })
    res.end(text || JSON.stringify({ error: { message: '上游请求失败' } }))
    return
  }
  res.writeHead(200, {
    'content-type': upstream.headers.get('content-type') ?? 'text/event-stream',
    'cache-control': 'no-cache',
    connection: 'keep-alive',
  })
  await pipeline(Readable.fromWeb(upstream.body), res)
```

</details>

#### 缺口

- 未核对实际宿主、不同配置和模型费用。
  **影响**：窗口里能打开不意味着能正常发出消息。
  **进一步探讨**：隔离环境对照原生网页和普通无敏对话。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · DSH 会话导入与网页同步各自做什么？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

明确选择导入时，宿主先读指定 DSH 会话转换成目标形态，再为它写入带操作标识的本地暂存。浏览器取出后确认，确认只清理对应的暂存，不删除原会话。过期确认不会删掉具有新操作标识的暂存。独立的网页账户同步可以读账号、会话列表和历史，连接及清除也有自己的状态。不能从暂存确认推断每条消息或附件在目标中保持原样，也不能推断清除凭据会同步清除资料。

#### 证据与依据

**依据 1 · 源码核查**：[src/webview.js:402-427](https://github.com/YinkaiYu/chat-in-dsh/blob/645195f6ea486072b653c0f2f94e443ed7eb15db/src/webview.js#L402-L427)

从宿主会话导入并处理暂存确认。

<details>
<summary>查看原文（26行）</summary>

```text
    // ---- 从 DSH 一次性导入 ----
    if (pathname === '/webchat/api/import/stage' && method === 'POST') {
      const body = await readJsonBody(req)
      const sessionId = String(body.sessionId ?? '')
      const session = readDshSession(home, sessionId)
      if (session === undefined) {
        sendJson(res, { ok: false, error: '找不到这条会话，或它没有可导入的内容' }, 404)
        return
      }
      const staged = stageImport(home, session)
      sendJson(res, { ok: true, id: session.id, title: session.title, messages: session.messages.length, importId: staged.importId })
      return
    }
    if (pathname === '/webchat/api/import/pending' && isGet) {
      sendJson(res, listPending(home))
      return
    }
    if (pathname === '/webchat/api/import/ack' && method === 'POST') {
      const body = await readJsonBody(req)
      const ids = Array.isArray(body.ids) ? body.ids.map(String) : []
      // 新前端带 imports（含 importId）；兼容旧版只有 ids 的确认请求。
      const imports = Array.isArray(body.imports)
        ? body.imports
        : ids.map(id => ({ id }))
      sendJson(res, { removed: ackPending(home, imports) })
      return
```

</details>

**依据 2 · 源码核查**：[src/dsh-import.js:177-208](https://github.com/YinkaiYu/chat-in-dsh/blob/645195f6ea486072b653c0f2f94e443ed7eb15db/src/dsh-import.js#L177-L208)

本地暂存写入及列表。

<details>
<summary>查看原文（32行）</summary>

```text
/** 暂存目录：宿主写，网页版取走。 */
const stagingRoot = home => path.join(home, 'webchat-imports')

/** 把一条会话放进暂存区。 */
export function stageImport(home, session) {
  const root = stagingRoot(home)
  fs.mkdirSync(root, { recursive: true })
  const file = path.join(root, `${session.id}.json`)
  // 每次用户主动导入生成新的操作标识；宿主重送沿用，面板用它区分重放和再次导入。
  const importId = randomUUID()
  fs.writeFileSync(file, JSON.stringify({ ...session, importId }))
  return { file, importId }
}

/** 取出全部暂存会话。 */
export function listPending(home) {
  const root = stagingRoot(home)
  let names = []
  try {
    names = fs.readdirSync(root).filter(name => name.endsWith('.json'))
  } catch {
    return []
  }
  const sessions = []
  for (const name of names) {
    try {
      sessions.push(JSON.parse(fs.readFileSync(path.join(root, name), 'utf8')))
    } catch {
      // 坏文件跳过。
    }
  }
  return sessions
```

</details>

**依据 3 · 源码核查**：[src/dsh-import.js:221-235](https://github.com/YinkaiYu/chat-in-dsh/blob/645195f6ea486072b653c0f2f94e443ed7eb15db/src/dsh-import.js#L221-L235)

操作标识与确认删除。

<details>
<summary>查看原文（15行）</summary>

```text
    // 旧面板或旧暂存没有 importId：只有文件本身也没有标识时才允许按 ID 删除；
    // 否则旧确认会把同一会话后来生成的新暂存一并删掉。
    let stored
    try {
      stored = JSON.parse(fs.readFileSync(file, 'utf8'))
    } catch {
      continue
    }
    if (importId !== undefined) {
      if (stored.importId !== importId) continue
    } else if (stored.importId !== undefined) {
      continue
    }
    fs.unlinkSync(file)
    removed.push(id)
```

</details>

**依据 4 · 源码核查**：[src/web-sync-actions.js:28-50](https://github.com/YinkaiYu/chat-in-dsh/blob/645195f6ea486072b653c0f2f94e443ed7eb15db/src/web-sync-actions.js#L28-L50)

账户、清除与读取为独立操作。

<details>
<summary>查看原文（23行）</summary>

```text
    if (action === 'saved') {
      return { ok: true, action, saved: await hasWebToken(home) }
    }
    if (action === 'account') {
      return { ok: true, action, result: await webAccount(home) }
    }
    if (action === 'clear') {
      await clearWebToken(home)
      return { ok: true, action, saved: false }
    }
    if (action === 'bootstrap') {
      return { ok: true, action, result: await webBootstrap(home) }
    }
    if (action === 'sessions') {
      return { ok: true, action, result: await webSessionList(home) }
    }
    if (action === 'history') {
      return { ok: true, action, result: await webSessionHistory(home, String(input.id ?? '')) }
    }
    return { ok: false, error: '未知 action' }
  } catch (error) {
    return { ok: false, error: String(error?.message ?? error) }
  }
```

</details>

#### 缺口

- 未测试导入重复、网页附件和清除后的浏览器留存。
  **影响**：用户可能误会它是双向同步或清理整条会话。
  **进一步探讨**：对一条虚构历史核对原与目标及关闭后的记录。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 采用前怎样确认路由授权与留存？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、效果与总成本、采用判断、新假设与验证

#### 完整回答

静态路由入口会主动调用来源及会话检查，但检查函数在宿主对应服务或 API 缺席时直接返回，含有放行分支。需要在真实宿主明确验证其自身保护，尤其同时存在消息代理和本地暂存读取。可先用独立配置的虚构对话比较打开浏览器的耗时、安全边界、费用和关闭后留存。授权或资料范围未能确认时保持原有 DSH 或独立网页，不启用同步和真实资料导入。

#### 证据与依据

**依据 1 · 源码核查**：[src/webview.js:317-331](https://github.com/YinkaiYu/chat-in-dsh/blob/645195f6ea486072b653c0f2f94e443ed7eb15db/src/webview.js#L317-L331)

依赖宿主连接服务，存在缺失即返回。

<details>
<summary>查看原文（15行）</summary>

```text
function untrustedRejection(ctx, req) {
  const origin = String(req.headers?.origin ?? '')
  if (origin.startsWith('dsh-app:')) return undefined
  let connection
  try {
    connection = ctx.get('connection')
  } catch {
    return undefined
  }
  if (connection === undefined || typeof connection.requestRejection !== 'function') return undefined
  try {
    return connection.requestRejection(req)
  } catch {
    return 401
  }
```

</details>

**依据 2 · 源码核查**：[src/webview.js:339-370](https://github.com/YinkaiYu/chat-in-dsh/blob/645195f6ea486072b653c0f2f94e443ed7eb15db/src/webview.js#L339-L370)

同一路由先查信任，再处理同步。

<details>
<summary>查看原文（32行）</summary>

```text
export function createWebview(ctx, config, home) {
  return async function handle(req, res) {
    const url = new URL(req.url ?? '/', 'http://127.0.0.1')
    const { pathname } = url
    const method = (req.method ?? 'GET').toUpperCase()
    const isGet = method === 'GET' || method === 'HEAD'

    // 与 DSH 自己的 /api 一样要求可信 Host/Origin 与已登录浏览器凭据。
    const rejection = untrustedRejection(ctx, req)
    if (rejection !== undefined) {
      sendJson(res, { error: { message: rejection === 403 ? '请求来源不受信任' : '需要 DSH 登录' } }, rejection)
      return
    }

    // ---- 官网同步 ----
    if (pathname === '/webchat/api/web-sync/action' && method === 'POST') {
      try {
        const body = await readJsonBody(req)
        sendJson(res, await runWebSyncAction(home, body))
      } catch (error) {
        sendJson(res, { ok: false, error: String(error?.message ?? error) }, 400)
      }
      return
    }
    if (pathname === '/webchat/api/web-sync/archive' && isGet) {
      try {
        const accountId = url.searchParams.get('account') ?? ''
        await sendFile(res, await webArchivePath(home, accountId))
      } catch (error) {
        sendJson(res, { error: String(error?.message ?? error) }, 404)
      }
      return
```

</details>

**依据 3 · 源码核查**：[src/dsh-import.js:177-188](https://github.com/YinkaiYu/chat-in-dsh/blob/645195f6ea486072b653c0f2f94e443ed7eb15db/src/dsh-import.js#L177-L188)

暂存落盘。

<details>
<summary>查看原文（12行）</summary>

```text
/** 暂存目录：宿主写，网页版取走。 */
const stagingRoot = home => path.join(home, 'webchat-imports')

/** 把一条会话放进暂存区。 */
export function stageImport(home, session) {
  const root = stagingRoot(home)
  fs.mkdirSync(root, { recursive: true })
  const file = path.join(root, `${session.id}.json`)
  // 每次用户主动导入生成新的操作标识；宿主重送沿用，面板用它区分重放和再次导入。
  const importId = randomUUID()
  fs.writeFileSync(file, JSON.stringify({ ...session, importId }))
  return { file, importId }
```

</details>

#### 缺口

- 未验证实际宿主如何限制路由，也未核查全部留存。
  **影响**：有非预期角色访问或残留的可能。
  **进一步探讨**：在不含真实凭据的测试宿主核查拒绝、授权和退出。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
