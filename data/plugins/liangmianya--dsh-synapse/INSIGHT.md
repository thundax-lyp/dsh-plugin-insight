# DSH Synapse

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[2c84823](https://github.com/liangmianya/dsh-synapse/tree/2c84823483ffbc869761a9a8ad1504e10b1421d7)

<!-- BEGIN META -->
[![GitHub ★ 964](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=964&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/liangmianya/dsh-synapse) [![npm 30d 24,679](https://img.shields.io/static/v1?label=npm+30d&message=24%2C679&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-synapse) [![最新发布 2026-11-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-synapse)
<!-- END META -->

> **功能**：把同一 DSH 工作区内的会话、追问和分支组织成可交互地图。

> **亮点**：[Q01](#research-q01) 的地图连接原生 fork 与追问，[Q02](#research-q02) 的按需读取避免让正文随完整布局复制。

> **主要限制**：[Q02](#research-q02) 的预算与预览不意味着正文完整；[Q03](#research-q03) 的部署访问控制与多进程覆盖仍要核对。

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
  - [Q01 · 已有分支的研究者使用地图，相较原生列表有何增量？](#detail-section-11)
  - [Q02 · 新版怎样减少正文在工作区和浏览器常驻，缺失时呈现什么？](#detail-section-12)
  - [Q03 · 地图存储、访问控制与原生会话状态各由哪里负责？](#detail-section-13)
  - [Q04 · 怎样测试地图确实帮助比较分支而没有新负担？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 的用户需要在多个历史分支间定位原文并继续。

原生会话列表及日志。可视关系提供另一种导航，对答复和证明力仍要看来源。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 地图 | 定位已有会话或分支 | 原生是事实源 |
| 按需正文 | 取出现有记录 | 缺失时只能显示预览 |
| 原生继续 | 在原宿主 fork 或追问 | 接受请求不等于工作完成 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH Web 与会话服务 | 必需 | 挂载地图与原生会话 | 改用原生列表 |
| 受控的原生日志目录 | 读取历史时所需 | 重建正文 | 只能预览或不可用 |
| 独立布局状态 | 地图所需 | 保存布局和预览 | 核对写入与回退 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户选已有合成分支 | 标注原生来源 |
| 查看 | 地图聚焦并查询正文 | 核对源序和完整性 |
| 退出 | 正文不可用时回原生 | 单独核对留存状态 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 浏览器与宿主资源 | 选隔离配置 | 未测耗时 |
| 持续 | 正文缓存和投影 | 核查布局与来源 | 大库未知 |
| 失败恢复 | 可能重读原生日志 | 检查锁和分支 | 恢复成本未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 分支导航 | 有联系和实际原生入口 | 查源准确率 |
| 正文读取 | 按需分页与缺失预览 | 大日志与多会话质量 |
| 退出 | 原生数据独立 | 实际状态清理 |

> **思考**：[Q02](#research-q02) 的预算与预览不意味着正文完整；[Q03](#research-q03) 的部署访问控制与多进程覆盖仍要核对。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 的地图连接原生 fork 与追问，[Q02](#research-q02) 的按需读取避免让正文随完整布局复制。

[Q02](#research-q02) 按版本限定缓存数据，[Q03](#research-q03) 的锁只限制竞争写入。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的预算与预览不意味着正文完整；[Q03](#research-q03) 的部署访问控制与多进程覆盖仍要核对。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 用隔离多分支和有答案的旧轮次核对来源；对不完整正文回原生查看。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已检查固定会话投影、正文分页、浏览器缓存及 API，未运行真实宿主。

- 已检查：作者 README、包清单、源码路径 README.md、browser-cache.js、client.js、index.js、package.json、session-bodies.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包、原生客户端、投影、日志读取及缓存源码；未操作实际会话。
- 下一步：以合成分支核对原生位置、预览兜底、并发失败及退出。

**分析版本**

- **仓库**：[liangmianya/dsh-synapse](https://github.com/liangmianya/dsh-synapse)
- **版本号**：0.5.13（[固定提交 2c84823](https://github.com/liangmianya/dsh-synapse/tree/2c84823483ffbc869761a9a8ad1504e10b1421d7)）
- **版本日期**：2026-11-30（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 的按分支证据比较，包含明确缺失与可追溯性验证。

以合成分支核对原生位置、预览兜底、并发失败及退出。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 5 | 6766 | 5943 | 534 | — |
| .md | source | 5 | 1120 | — | — | 13403 |
| .js | test | 25 | 6090 | 5503 | 180 | — |

</details>

**活跃度**

[![Issue 未关闭 30](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=30&color=737b86&logo=github)](https://github.com/liangmianya/dsh-synapse/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 10](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=10&color=737b86&logo=github)](https://github.com/liangmianya/dsh-synapse/issues?q=is%3Aissue+created%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z) [![近30天关闭 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=3&color=737b86&logo=github)](https://github.com/liangmianya/dsh-synapse/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：以 fa62deb836203a3196ef61c6404b4fdb66e56d0a 为最后成功基线，核对新源码的分支导航、按需正文与退出成本。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 已有分支的研究者使用地图，相较原生列表有何增量？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

同一个工作区多次追问后，用户要找回分支点、引用与下一轮上下文。地图把线性会话列表组织成关系图，可在宿主开分支或提交追问。插件接收只是回执，原生 Agent 执行和持久日志仍是依据。追问前保留会话引用并等就绪，调用后释放；创建分支也委托原生 sessions.fork，失败返回错误。因此增量主要是查看和导航，正确引用或模型交付不能从地图状态推断。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:1303-1309](https://github.com/liangmianya/dsh-synapse/blob/2c84823483ffbc869761a9a8ad1504e10b1421d7/index.js#L1303-L1309)

宿主 Web 注册画布静态资源及投影 API。

```text
  ctx.effect(() => ctx.webServer.register({ kind: 'exact', path: '/synapse', handler: (_req, res) => { res.writeHead(302, { location: './synapse/' }); res.end() } }), 'synapse: redirect')
  ctx.effect(() => ctx.webServer.register({ kind: 'exact', path: '/synapse/', handler: (_req, res) => { sendFile(res, 'text/html; charset=utf-8', page()) } }), 'synapse: page')
  ctx.effect(() => ctx.webServer.register({ kind: 'exact', path: '/synapse/app.js', handler: async (_req, res) => { sendFile(res, 'text/javascript; charset=utf-8', await readFile(new URL('./app.js', import.meta.url), 'utf8')) } }), 'synapse: app')
  ctx.effect(() => ctx.webServer.register({ kind: 'exact', path: '/synapse/browser-cache.js', handler: async (_req, res) => { sendFile(res, 'text/javascript; charset=utf-8', await readFile(new URL('./browser-cache.js', import.meta.url), 'utf8')) } }), 'synapse: browser cache')
  ctx.effect(() => ctx.webServer.register({ kind: 'exact', path: '/synapse/styles.css', handler: async (_req, res) => { sendFile(res, 'text/css; charset=utf-8', await readFile(new URL('./styles.css', import.meta.url), 'utf8')) } }), 'synapse: styles')
  ctx.effect(() => ctx.webServer.register({ kind: 'exact', path: '/synapse/deepseek-mark.svg', handler: async (_req, res) => { sendFile(res, 'image/svg+xml', await readFile(new URL('./deepseek-mark.svg', import.meta.url), 'utf8')) } }), 'synapse: DeepSeek mark')
  ctx.effect(() => ctx.webServer.register({ kind: 'prefix', path: '/synapse/api', handler: api }), 'synapse: api')
```

**依据 2 · 源码核查**：[client.js:78-96](https://github.com/liangmianya/dsh-synapse/blob/2c84823483ffbc869761a9a8ad1504e10b1421d7/client.js#L78-L96)

浏览器保留宿主会话引用、排入提示并释放。

<details>
<summary>查看原文（19行）</summary>

```text
    module.exports.inject = ['sessions', 'workspaces', 'uiWorkspace', 'uiConversation', 'layout']
    module.exports.apply = ctx => {
      const prompt = async (sessionId, text) => {
        // 0.1.7 owns Session lifetime explicitly: `scope()` only borrows an
        // already-retained generation, so sending needs a reference of our own.
        let reference
        try {
          reference = ctx.sessions.retain(sessionId, { source: SESSION_SOURCE })
          await reference.ready
        } catch {
          reference?.release()
          throw new Error(NO_SESSION)
        }
        try {
          const result = await reference.binding.session.prompt([{ type: 'text', text }], 'queue')
          if (!result.ok) throw new Error(result.error?.message ?? 'DSH 未接受这条消息')
        } finally {
          reference.release()
        }
```

</details>

**依据 3 · 源码核查**：[client.js:770-785](https://github.com/liangmianya/dsh-synapse/blob/2c84823483ffbc869761a9a8ad1504e10b1421d7/client.js#L770-L785)

调用宿主 fork 或 prompt 后回写结果。

<details>
<summary>查看原文（16行）</summary>

```text
        if (event.data.type === 'synapse:fork-session') {
          const atSeq = Number.isInteger(event.data.atSeq) ? event.data.atSeq : undefined
          ctx.sessions.fork({ sessionId: event.data.sessionId, atSeq, increaseTitle: true }).then(id => {
            const snapshot = ctx.sessions.list.getSnapshot()
            send('synapse:forked-session', { requestId: event.data.requestId, session: { id, title: snapshot.byId[id]?.displayTitle ?? 'DSH 分支' } })
          }).catch(() => { send('synapse:bridge-error', { message: 'DSH 分支创建失败，请确认源会话已经完成当前轮次' }) })
          return
        }
        if (event.data.type === 'synapse:send-message') {
          const text = typeof event.data.text === 'string' ? event.data.text.trim() : ''
          if (text === '') return send('synapse:bridge-error', { requestId: event.data.requestId, message: '消息不能为空' })
          prompt(event.data.sessionId, text).then(() => {
            send('synapse:message-sent', { requestId: event.data.requestId, sessionId: event.data.sessionId })
          }).catch(error => {
            send('synapse:bridge-error', { requestId: event.data.requestId, message: error instanceof Error ? error.message : 'DSH 消息发送失败' })
          })
```

</details>

**依据 4 · 作者声明**：[README.md:53-69](https://github.com/liangmianya/dsh-synapse/blob/2c84823483ffbc869761a9a8ad1504e10b1421d7/README.md#L53-L69)

作者说明聚焦、分支工作流及原生会话边界。

<details>
<summary>查看原文（17行）</summary>

```text
| 🗺️ 对话地图 | 把连续追问、分支和不同会话放到同一张画布上，顺着连线回顾思路。 |
| 🎯 聚焦与折叠 | 专注选中会话及其派生分支，收起暂时不看的内容；切换范围时保持镜头、缩放和卡片位置。 |
| 🌿 原生分支 | 从历史回答尝试另一条路线，卡片按 DSH 原生 fork 关系连接。 |
| 💬 快捷追问 | 选中回答中的文字直接带入新追问，常用补充词也可以自己编辑。 |
| 🔄 双向同步 | 在地图或 DSH 原生对话中切换会话，当前上下文保持一致。 |
| 🧰 折叠工具过程 | 工具调用与结果收进对应回答；卡片保留「工具 N」入口，需要时再查看。 |
| 📖 整轮详情 | 点卡片在右侧阅读完整回答、工具过程，并继续追问、开分支或打开 DSH。 |
| ✋ 自由布局 | 拖拽卡片、平移和缩放画布；顶部视图开关也能拖动、记忆位置、双击复位。 |
| 🗂️ 一致归档 | 地图与 DSH 侧栏共用同一份归档集合。 |

**适合这些时刻**

- **对比方案**：从同一个问题开出不同分支，保留各自的探索路径。
- **回顾研究**：沿着会话链条找到关键回答，聚焦当前主题、折叠无关内容。
- **继续追问**：点开一轮回答、带上选中的文字，在原有会话里继续推进。

DSH 原生会话始终是唯一事实来源。Synapse 保存地图布局和短预览，完整正文按需读取；拖动卡片不会改变会话上下文。更多说明见[架构与边界](docs/architecture.md)。
```

</details>

#### 缺口

- 真实复杂分支任务、用户需求和来源查找耗时未验证
  **影响**：不能承诺比原生列表更准确或更快
  **进一步探讨**：以已有答案的多分支合成任务比较来源定位和正确继续率

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 新版怎样减少正文在工作区和浏览器常驻，缺失时呈现什么？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

本地布局状态更新到 v5，将旧正文变成预览并保留键与长度。画布按线程的源序请求一页正文；优先在活跃会话读快照，否则读原生日志。在日志超过限制或不可读时回带原因的短预览。实际响应按序列化字节分页，客户端给缓存和并发定义上限、只接收仍符合当前修订的结果。这样减少默认常驻数据，但字节限制、缺失和分页都不能被解释成该内容不存在。投影对分支的继承历史按原生切点避免重复，仍需要和原生会话逐项核对。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:844-868](https://github.com/liangmianya/dsh-synapse/blob/2c84823483ffbc869761a9a8ad1504e10b1421d7/index.js#L844-L868)

v5 把明确受限的文本预览写入布局。

<details>
<summary>查看原文（25行）</summary>

```text
  // re-read from the DSH session log on demand. Existing bodies become previews.
  if (state.version < 5) {
    for (const workspace of state.workspaces) {
      for (const thread of workspace.threads ?? []) {
        if (Array.isArray(thread.messages)) thread.messages = thread.messages.map(toStoredMessage)
        if (Array.isArray(thread.pendingProcess)) thread.pendingProcess = thread.pendingProcess.map(toStoredProcess)
      }
    }
    state.version = 5
    migrated = true
  }
  return { state, migrated }
}

/** v4 message → v5 message: keep identity and a preview, drop the body. */
function toStoredMessage(message) {
  const normalized = typeof message?.text === 'string' ? message.text.trim() : ''
  const text = normalized === '' ? '' : excerptOf(normalized)
  const process = Array.isArray(message?.process) ? message.process.map(toStoredProcess) : message?.process
  return {
    ...message,
    text,
    length: normalized.length,
    truncated: text.length < normalized.length,
    ...(process === undefined ? {} : { process }),
```

</details>

**依据 2 · 源码核查**：[index.js:1165-1174](https://github.com/liangmianya/dsh-synapse/blob/2c84823483ffbc869761a9a8ad1504e10b1421d7/index.js#L1165-L1174)

父历史已投影，分支仅回放自己的事件。

<details>
<summary>查看原文（10行）</summary>

```text
  const replaySession = session => {
    // Forks inherit their parent's log. The canvas already represents that
    // history through the parent node, so only project the child's live tail:
    // `inheritedEventCount` is 0 without a fork and the durable cut with one.
    const replayFrom = session.inheritedEventCount ?? 0
    void store.projectSession(session, replayFrom, projectionWorkspaceTitle, { returnThread: false }).catch(reportProjectionFailure)
  }
  // Buffer live events per session and flush them in one write per microtask,
  // so a burst of turn events coalesces into a single save instead of N.
  const projectionQueue = []
```

</details>

**依据 3 · 源码核查**：[index.js:1204-1231](https://github.com/liangmianya/dsh-synapse/blob/2c84823483ffbc869761a9a8ad1504e10b1421d7/index.js#L1204-L1231)

分批选择源序，读取 live 快照或日志，无法读取时保留显式预览。

<details>
<summary>查看原文（28行）</summary>

```text
    const located = await store.readThread(threadId)
    if (located === null) throw new NotFoundError('会话不存在')
    const { thread } = located
    const wanted = seqs === null ? null : new Set(seqs)
    const candidates = (thread.messages ?? []).filter(message => Number.isSafeInteger(message.sourceSeq) && (wanted === null || wanted.has(message.sourceSeq)))
    const selected = candidates.slice(cursor, cursor + limit)
    let payloads = {}
    let unavailable = false
    let warning
    if (thread.dshSessionId === null) {
      for (const message of selected) payloads[String(message.sourceSeq)] = { ...previewBody(message, 'local'), previewOnly: false, local: true }
    } else if (selected.length > 0) {
      const session = ctx.sessions.list().find(candidate => candidate.id === thread.dshSessionId)
      let events
      try {
        events = session !== undefined ? session.snapshotEvents() : await sessionLog.events(thread.dshSessionId, bodySelection(selected))
      } catch (error) {
        if (!(error instanceof LogLimitError)) throw error
        warning = error.message
        for (const message of selected) payloads[String(message.sourceSeq)] = previewBody(message, 'limit')
      }
      if (events) payloads = bodiesFromEvents({ messages: selected }, events, null)
      else if (!warning) {
        unavailable = true
        for (const message of selected) payloads[String(message.sourceSeq)] = previewBody(message, 'unavailable')
      }
    }
    return { ...bodyPage(selected, payloads, cursor, candidates.length), ...(unavailable ? { unavailable: true } : {}), ...(warning ? { warning } : {}) }
```

</details>

**依据 4 · 源码核查**：[session-bodies.js:192-212](https://github.com/liangmianya/dsh-synapse/blob/2c84823483ffbc869761a9a8ad1504e10b1421d7/session-bodies.js#L192-L212)

正文预算、预览和后续分页。

<details>
<summary>查看原文（21行）</summary>

```text
export function previewBody(message, reason) {
  return { ...boundedMessage(message, boundedString(message.text ?? '', BODY_LIMITS.textBytes, message.truncated === true)),
    previewOnly: true, reason }
}

/** Reserve envelope space and count the actual escaped UTF-8 response. */
export function bodyPage(messages, payloads, cursor, total) {
  const response = { messages: {}, cursor, nextCursor: null, total }
  let size = jsonBytes(response) + 1024
  let consumed = 0
  for (const message of messages) {
    const key = String(message.sourceSeq)
    const payload = payloads[key] ?? previewBody(message, 'missing')
    const bytes = jsonBytes(key) + jsonBytes(payload) + 2
    if (size + bytes > BODY_LIMITS.responseBytes) break
    response.messages[key] = payload
    size += bytes
    consumed += 1
  }
  if (cursor + consumed < total) response.nextCursor = cursor + consumed
  return response
```

</details>

**依据 5 · 源码核查**：[browser-cache.js:1-8](https://github.com/liangmianya/dsh-synapse/blob/2c84823483ffbc869761a9a8ad1504e10b1421d7/browser-cache.js#L1-L8)

缓存大小及调度边界。

```text
// Browser-only helpers, with no dependency on DSH or a DOM. Byte accounting
// uses UTF-16 string storage plus object/key allowances, not exact heap size.
const SynapseCache = (() => {
  const LIMITS = Object.freeze({
    bodyBytes: 16 * 1024 * 1024, bodyEntries: 512,
    markdownBytes: 4 * 1024 * 1024, markdownEntries: 256,
    markdownEntryBytes: 512 * 1024, requests: 2, batch: 20, wanted: 256,
  })
```

**依据 6 · 源码核查**：[browser-cache.js:242-262](https://github.com/liangmianya/dsh-synapse/blob/2c84823483ffbc869761a9a8ad1504e10b1421d7/browser-cache.js#L242-L262)

使用分页结果并检查当前 revision。

<details>
<summary>查看原文（21行）</summary>

```text
    async run(job) {
      let changed = false
      try {
        let cursor = 0
        while (this.jobs.has(job) && !job.controller.signal.aborted) {
          const threadId = job.entries[0].threadId
          const seqs = job.entries.map(entry => entry.seq)
          const response = await this.request(`/synapse/api/threads/${threadId}/full?seqs=${seqs.join(',')}&cursor=${cursor}&limit=${this.batch}`, job.controller.signal)
          if (!this.jobs.has(job) || job.controller.signal.aborted) return
          for (const [seq, payload] of Object.entries(response.messages ?? {})) {
            const entry = job.entries.find(item => item.seq === Number(seq))
            if (!entry || !this.current(entry) || payload === null || typeof payload !== 'object') continue
            this.cache.set(threadId, entry.seq, entry.revision, payload)
            changed = true
          }
          if (response.nextCursor === null || response.nextCursor === undefined) break
          if (!Number.isSafeInteger(response.nextCursor) || response.nextCursor <= cursor || response.nextCursor >= seqs.length) throw new Error('正文分页游标无效')
          cursor = response.nextCursor
        }
        for (const entry of job.entries) {
          if (this.current(entry) && this.cache.get(entry.threadId, entry.seq, entry.revision) === undefined) { this.failures.add(entry.key); changed = true }
```

</details>

#### 缺口

- 大体量日志、切换过程中缓存失效与真实性能未测
  **影响**：无法以源码预算值代替内存或延迟实测
  **进一步探讨**：使用合成的大对话对照页完整性、超限、缺失与渲染等待

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 地图存储、访问控制与原生会话状态各由哪里负责？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

地图保存布局和短预览，原生会话为正文依据。状态写入有外部修改告警、排他锁、临时文件替换，锁冲突可能暂不保存并排重试；未合并多个实例内存状态，不能将锁当成协同编辑。地图 API 自己检查 Host，正文是需要额外关注的读取面，部署者应以实际访问策略判断。删除或停用地图不能据此认为原生记录已删除，浏览器缓存和历史也需要按各自作用范围查验。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:485-506](https://github.com/liangmianya/dsh-synapse/blob/2c84823483ffbc869761a9a8ad1504e10b1421d7/index.js#L485-L506)

检测外部写入，锁和原子替换仍不进行状态合并。

<details>
<summary>查看原文（22行）</summary>

```text
    const before = await this.fileMtime()
    if (this.lastKnownMtime !== null && before !== null && before !== this.lastKnownMtime) {
      this.lastKnownMtime = before
      if (!this.externalModWarned) {
        this.externalModWarned = true
        process.stderr.write('synapse: workspaces.json 已被另一个 dsh web 实例修改，本实例的写入可能覆盖其更改——请只运行一个实例\n')
      }
    }
    if (!(await this.acquireLock())) {
      this.dirty = true
      this.scheduleRetry()
      const error = new Error('synapse: 另一个 dsh web 实例正在写入 workspaces.json，本次修改暂未保存')
      error.code = 'SYNAPSE_STORE_LOCKED'
      throw error
    }
    try {
      const temporaryFile = `${this.dataFile}.${process.pid}.tmp`
      await writeFile(temporaryFile, `${JSON.stringify(this.state)}\n`, 'utf8')
      await rename(temporaryFile, this.dataFile)
      this.lastKnownMtime = (await stat(this.dataFile)).mtimeMs
    } finally {
      await this.releaseLock()
```

</details>

**依据 2 · 源码核查**：[index.js:1233-1243](https://github.com/liangmianya/dsh-synapse/blob/2c84823483ffbc869761a9a8ad1504e10b1421d7/index.js#L1233-L1243)

独立 API 采用自有 Host 限制，需要结合部署检查身份。

<details>
<summary>查看原文（11行）</summary>

```text
  // The DSH /api browser-trust fence does not cover /synapse routes, so this
  // handler checks the Host header itself: localhost is allowed by default and
  // additional authorities opt in through config.trustedHosts (mirrors the
  // fence's DNS-rebinding defense).
  const trustedHosts = new Set(['localhost', '127.0.0.1', ...[...(config?.trustedHosts ?? [])].map(host => String(host).trim().toLowerCase()).filter(Boolean)])
  const api = async (req, res) => {
    try {
      const hostname = (typeof req.headers.host === 'string' ? req.headers.host : '').replace(/:\d+$/, '').toLowerCase()
      if (!trustedHosts.has(hostname)) return sendJson(res, 403, { error: '不被信任的 Host' })
      const path = new URL(req.url ?? '/', 'http://dsh.local').pathname
      if (path === '/synapse/api/info' && req.method === 'GET') return sendJson(res, 200, PLUGIN_INFO)
```

</details>

**依据 3 · 源码核查**：[index.js:1204-1231](https://github.com/liangmianya/dsh-synapse/blob/2c84823483ffbc869761a9a8ad1504e10b1421d7/index.js#L1204-L1231)

分批选择源序，读取 live 快照或日志，无法读取时保留显式预览。

<details>
<summary>查看原文（28行）</summary>

```text
    const located = await store.readThread(threadId)
    if (located === null) throw new NotFoundError('会话不存在')
    const { thread } = located
    const wanted = seqs === null ? null : new Set(seqs)
    const candidates = (thread.messages ?? []).filter(message => Number.isSafeInteger(message.sourceSeq) && (wanted === null || wanted.has(message.sourceSeq)))
    const selected = candidates.slice(cursor, cursor + limit)
    let payloads = {}
    let unavailable = false
    let warning
    if (thread.dshSessionId === null) {
      for (const message of selected) payloads[String(message.sourceSeq)] = { ...previewBody(message, 'local'), previewOnly: false, local: true }
    } else if (selected.length > 0) {
      const session = ctx.sessions.list().find(candidate => candidate.id === thread.dshSessionId)
      let events
      try {
        events = session !== undefined ? session.snapshotEvents() : await sessionLog.events(thread.dshSessionId, bodySelection(selected))
      } catch (error) {
        if (!(error instanceof LogLimitError)) throw error
        warning = error.message
        for (const message of selected) payloads[String(message.sourceSeq)] = previewBody(message, 'limit')
      }
      if (events) payloads = bodiesFromEvents({ messages: selected }, events, null)
      else if (!warning) {
        unavailable = true
        for (const message of selected) payloads[String(message.sourceSeq)] = previewBody(message, 'unavailable')
      }
    }
    return { ...bodyPage(selected, payloads, cursor, candidates.length), ...(unavailable ? { unavailable: true } : {}), ...(warning ? { warning } : {}) }
```

</details>

**依据 4 · 源码核查**：[index.js:844-868](https://github.com/liangmianya/dsh-synapse/blob/2c84823483ffbc869761a9a8ad1504e10b1421d7/index.js#L844-L868)

布局只保留预览，但仍可能含敏感信息。

<details>
<summary>查看原文（25行）</summary>

```text
  // re-read from the DSH session log on demand. Existing bodies become previews.
  if (state.version < 5) {
    for (const workspace of state.workspaces) {
      for (const thread of workspace.threads ?? []) {
        if (Array.isArray(thread.messages)) thread.messages = thread.messages.map(toStoredMessage)
        if (Array.isArray(thread.pendingProcess)) thread.pendingProcess = thread.pendingProcess.map(toStoredProcess)
      }
    }
    state.version = 5
    migrated = true
  }
  return { state, migrated }
}

/** v4 message → v5 message: keep identity and a preview, drop the body. */
function toStoredMessage(message) {
  const normalized = typeof message?.text === 'string' ? message.text.trim() : ''
  const text = normalized === '' ? '' : excerptOf(normalized)
  const process = Array.isArray(message?.process) ? message.process.map(toStoredProcess) : message?.process
  return {
    ...message,
    text,
    length: normalized.length,
    truncated: text.length < normalized.length,
    ...(process === undefined ? {} : { process }),
```

</details>

#### 缺口

- 宿主组合实际认证和双实例状态未验
  **影响**：不支持声明外网安全或强数据删除
  **进一步探讨**：在自有隔离 profile 查看访问边界和原生记录，避免并发写同一状态

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样测试地图确实帮助比较分支而没有新负担？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

已有大量分支且只用自有工作区的人适合用隔离数据试验。首次确认宿主、空间数据和导航，持续审查布局与缓存信息，失败退回原生会话。可验证旧设想是在画布筛选同一问题分支后，为每个结论加来源、证据状态和差异确认。用含可核实、矛盾、预览和删除来源的样本，与仅使用原生列表对照找源、误引用和人时。若仅改善图的外观，或缺失预览被误读为证据继续可信，保留原生入口。

#### 证据与依据

**依据 1 · 源码核查**：[client.js:770-785](https://github.com/liangmianya/dsh-synapse/blob/2c84823483ffbc869761a9a8ad1504e10b1421d7/client.js#L770-L785)

调用宿主 fork 或 prompt 后回写结果。

<details>
<summary>查看原文（16行）</summary>

```text
        if (event.data.type === 'synapse:fork-session') {
          const atSeq = Number.isInteger(event.data.atSeq) ? event.data.atSeq : undefined
          ctx.sessions.fork({ sessionId: event.data.sessionId, atSeq, increaseTitle: true }).then(id => {
            const snapshot = ctx.sessions.list.getSnapshot()
            send('synapse:forked-session', { requestId: event.data.requestId, session: { id, title: snapshot.byId[id]?.displayTitle ?? 'DSH 分支' } })
          }).catch(() => { send('synapse:bridge-error', { message: 'DSH 分支创建失败，请确认源会话已经完成当前轮次' }) })
          return
        }
        if (event.data.type === 'synapse:send-message') {
          const text = typeof event.data.text === 'string' ? event.data.text.trim() : ''
          if (text === '') return send('synapse:bridge-error', { requestId: event.data.requestId, message: '消息不能为空' })
          prompt(event.data.sessionId, text).then(() => {
            send('synapse:message-sent', { requestId: event.data.requestId, sessionId: event.data.sessionId })
          }).catch(error => {
            send('synapse:bridge-error', { requestId: event.data.requestId, message: error instanceof Error ? error.message : 'DSH 消息发送失败' })
          })
```

</details>

**依据 2 · 源码核查**：[index.js:1204-1231](https://github.com/liangmianya/dsh-synapse/blob/2c84823483ffbc869761a9a8ad1504e10b1421d7/index.js#L1204-L1231)

分批选择源序，读取 live 快照或日志，无法读取时保留显式预览。

<details>
<summary>查看原文（28行）</summary>

```text
    const located = await store.readThread(threadId)
    if (located === null) throw new NotFoundError('会话不存在')
    const { thread } = located
    const wanted = seqs === null ? null : new Set(seqs)
    const candidates = (thread.messages ?? []).filter(message => Number.isSafeInteger(message.sourceSeq) && (wanted === null || wanted.has(message.sourceSeq)))
    const selected = candidates.slice(cursor, cursor + limit)
    let payloads = {}
    let unavailable = false
    let warning
    if (thread.dshSessionId === null) {
      for (const message of selected) payloads[String(message.sourceSeq)] = { ...previewBody(message, 'local'), previewOnly: false, local: true }
    } else if (selected.length > 0) {
      const session = ctx.sessions.list().find(candidate => candidate.id === thread.dshSessionId)
      let events
      try {
        events = session !== undefined ? session.snapshotEvents() : await sessionLog.events(thread.dshSessionId, bodySelection(selected))
      } catch (error) {
        if (!(error instanceof LogLimitError)) throw error
        warning = error.message
        for (const message of selected) payloads[String(message.sourceSeq)] = previewBody(message, 'limit')
      }
      if (events) payloads = bodiesFromEvents({ messages: selected }, events, null)
      else if (!warning) {
        unavailable = true
        for (const message of selected) payloads[String(message.sourceSeq)] = previewBody(message, 'unavailable')
      }
    }
    return { ...bodyPage(selected, payloads, cursor, candidates.length), ...(unavailable ? { unavailable: true } : {}), ...(warning ? { warning } : {}) }
```

</details>

**依据 3 · 源码核查**：[index.js:485-506](https://github.com/liangmianya/dsh-synapse/blob/2c84823483ffbc869761a9a8ad1504e10b1421d7/index.js#L485-L506)

检测外部写入，锁和原子替换仍不进行状态合并。

<details>
<summary>查看原文（22行）</summary>

```text
    const before = await this.fileMtime()
    if (this.lastKnownMtime !== null && before !== null && before !== this.lastKnownMtime) {
      this.lastKnownMtime = before
      if (!this.externalModWarned) {
        this.externalModWarned = true
        process.stderr.write('synapse: workspaces.json 已被另一个 dsh web 实例修改，本实例的写入可能覆盖其更改——请只运行一个实例\n')
      }
    }
    if (!(await this.acquireLock())) {
      this.dirty = true
      this.scheduleRetry()
      const error = new Error('synapse: 另一个 dsh web 实例正在写入 workspaces.json，本次修改暂未保存')
      error.code = 'SYNAPSE_STORE_LOCKED'
      throw error
    }
    try {
      const temporaryFile = `${this.dataFile}.${process.pid}.tmp`
      await writeFile(temporaryFile, `${JSON.stringify(this.state)}\n`, 'utf8')
      await rename(temporaryFile, this.dataFile)
      this.lastKnownMtime = (await stat(this.dataFile)).mtimeMs
    } finally {
      await this.releaseLock()
```

</details>

**依据 4 · 作者声明**：[README.md:117-127](https://github.com/liangmianya/dsh-synapse/blob/2c84823483ffbc869761a9a8ad1504e10b1421d7/README.md#L117-L127)

作者说明聚焦及滚动缩放等地图操作。

<details>
<summary>查看原文（11行）</summary>

```text
## 聚焦会话与折叠

地图默认显示**全工作区**。在左侧选中会话后，点击右上角**聚焦会话**，只显示该会话的全部轮次及其派生分支。侧栏仍保留所有会话；在聚焦模式中点击侧栏另一会话，会切换聚焦对象。点击地图中的分支卡片会同步 DSH 当前会话并打开详情，保留当前聚焦范围。

**全工作区 / 聚焦会话**只切换卡片和连线的显隐，保持当前镜头、缩放和卡片坐标。聚焦期间拖动画布或缩放后，返回全工作区也沿用当前视角；需要居中时可以单独点击**定位**。

点击卡片右侧的 **−**，隐藏它的全部子卡片及后代，当前卡片保留；已折叠的子卡片也会一起隐藏。点击 **+** 再展开，子卡片原有的折叠状态和手动位置保留。

## 操作与快捷键

顶部保留**全工作区 / 聚焦会话**；旁边的 **···** 菜单提供自动整理卡片和快捷键帮助。左下角通过箭头 / 手掌切换选择阅读与平移；右下角提供定位、缩小、百分比菜单和放大。点击百分比可恢复 100%、适配当前范围或适配选中卡片；未选中卡片时对应项不可用。菜单支持方向键、Enter / Space、Tab 和 Esc。
```

</details>

#### 缺口

- 持久存储维护、响应预算下的体验及真实节时未知
  **影响**：不能判装配价值或业务采用已成立
  **进一步探讨**：用自有小样本记录安装、来源核对与恢复原流程的操作

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
