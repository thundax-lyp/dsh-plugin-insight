# Next AI Draw.io for DSH

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[f89e9c6](https://github.com/DayuanJiang/next-ai-draw-io/tree/f89e9c60a9c092281767e7c0db05baec7ac3927c/packages/dsh-plugin)

<!-- BEGIN META -->
[![GitHub ★ 37,267](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=37%2C267&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/DayuanJiang/next-ai-draw-io) [![npm 30d 6,072](https://img.shields.io/static/v1?label=npm+30d&message=6%2C072&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@next-ai-drawio/dsh) [![最新发布 2026-11-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@next-ai-drawio/dsh)
<!-- END META -->

> **功能**：在 DeepSeek Harness 接入 Draw.io MCP，并把本地图形预览同步到会话右侧画布。

> **亮点**：新增会话内投影和自动揭示，绑定成功的 MCP 回执与当下工作台，见 [Q01](#research-q01)。

> **主要限制**：嵌入与实时保存均有独立边界，MCP 动态下载和 XML 导出不能从固定子包或预览成功推出，见 [Q02](#research-q02)、[Q03](#research-q03)、[Q04](#research-q04)。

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
  - [Q01 · 从对话到右侧画布有哪些是新版子包提供的？](#detail-section-11)
  - [Q02 · 模型与人工编辑的冲突门在当前 MCP 快照如何工作？](#detail-section-12)
  - [Q03 · 工具、历史自动保存和显式导出各能确认什么？](#detail-section-13)
  - [Q04 · 远程预览和反馈的边界如何影响试用？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在 DSH 讨论架构和流程、需要人工接手图稿的人。

手工配置同一 MCP 或独立 draw.io 编辑，需要另外开画布，并可直接核对用户发出的修改。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | 会话内画布 | 将对话的已确认图会话显示在本地 | 宿主侧栏与浏览器需在本机 | 
 | 图形编辑 | 创建和更改 draw.io 图 | 复用独立 MCP，版本需另核 | 
 | 结果交付 | 保存或导出后验证 | 不能用预览当落盘回执 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | DSH 会话投影及右侧栏 | 画布需要 | 读宿主事件并打开界面 | 手工查已核实链接 | 
 | MCP stdio 与 npx | 主操作需要 | 启动实际编辑服务器 | 版本未固定或不可用 | 
 | 本机浏览器、可写目录 | 交付需要 | 查看并独立导出 | 无法确认画布或文件 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 启动 | 使用非敏感小图和本机 | 核对实际 MCP 版本和标签 | 
 | 修订 | 模型写、用户审阅 | 若冲突，重读再编辑 | 
 | 交付 | 独立导出并重开 | 检查页面、边和最后修改 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | 本机浏览器、MCP、宿主 | 检查版本及来源 | 时间未知 | 
 | 持续 | 模型回合、XML 历史和文件 | 人工核图 | 单位成本未知 | 
 | 异常 | 保留预览与本地历史 | 重读当前态并导出 | 写入损失需验证 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 侧栏接入 | 实际投影和揭示 | 跨设备使用 | 
 | 编辑冲突 | 固定源码 XML 比对 | 同任务误改率 | 
 | 独立交付 | 文件与历史分别存留 | 磁盘回执和语义都正确 |

> **思考**：嵌入与实时保存均有独立边界，MCP 动态下载和 XML 导出不能从固定子包或预览成功推出，见 [Q02](#research-q02)、[Q03](#research-q03)、[Q04](#research-q04)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：新增会话内投影和自动揭示，绑定成功的 MCP 回执与当下工作台，见 [Q01](#research-q01)。

小型宿主适配层把画布事件与图形处理分开。XML 冲突机制、文件持久化和最终语义由不同证据确认。

<a id="detail-section-5"></a>

### 1.4 主要限制

嵌入与实时保存均有独立边界，MCP 动态下载和 XML 导出不能从固定子包或预览成功推出，见 [Q02](#research-q02)、[Q03](#research-q03)、[Q04](#research-q04)。

<a id="detail-section-6"></a>

### 1.5 使用建议

在隔离本机会话试一份非敏感图，核对服务版本，再导出重开。来源、冲突或输出对不上时改用普通 draw.io，见 [Q04](#research-q04)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持子包投影、本机画布，以及同提交独立 MCP 的冲突门和存储。未运行版本实际解析、真实宿主或浏览器。

- 已检查：作者 README、包清单、源码路径 packages/dsh-plugin/client.js、packages/dsh-plugin/cordis.patch.yml、packages/dsh-plugin/index.js、packages/dsh-plugin/package.json、packages/mcp-server/package.json、packages/mcp-server/shell/feedback.ts、packages/mcp-server/src/http-server.ts、packages/mcp-server/src/index.ts、packages/mcp-server/src/persistence.ts、packages/mcp-server/src/preview/preview.js 及固定范围 inventory；组件：packages/dsh-plugin。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：接入分析针对固定子包。MCP 机制来自同提交的独立包静态源码，实际 @latest 下载与运行未确认。
- 下一步：对比一次手工与会话内小图任务，验证同页竞争、超时与导出后重开。

**分析版本**

- **仓库**：[DayuanJiang/next-ai-draw-io](https://github.com/DayuanJiang/next-ai-draw-io)
- **版本号**：0.1.1（[固定提交 f89e9c6](https://github.com/DayuanJiang/next-ai-draw-io/tree/f89e9c60a9c092281767e7c0db05baec7ac3927c)）
- **版本日期**：2026-11-28（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

给画布确认、自动保存和导出分别建立验收回执，与现有手工重开路径比较误交付，见 [Q04](#research-q04)。

对比一次手工与会话内小图任务，验证同页竞争、超时与导出后重开。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 2 | 361 | 333 | 15 | — |
| .md | source | 1 | 49 | — | — | 451 |
| .mjs | test | 1 | 304 | 295 | 11 | — |

</details>

**活跃度**

[![Issue 未关闭 14](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=14&color=737b86&logo=github)](https://github.com/DayuanJiang/next-ai-draw-io/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 5](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=5&color=737b86&logo=github)](https://github.com/DayuanJiang/next-ai-draw-io/issues?q=is%3Aissue+created%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z)

暂未获取：近30天关闭。

统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：小型架构图怎么由 DSH 模型与用户共同编辑，并分别确认预览、保存和导出的实际结果？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 从对话到右侧画布有哪些是新版子包提供的？

**研究主题**：场景与需求、贡献与相对优势、功能与机制、依赖、兼容与流程

#### 完整回答

采用 DSH 讨论架构图、希望人工与模型接力的开发者可从对话创建图形会话再到侧栏编辑。原版主要靠 MCP stdio 与手工打开链接；新版子包增加自己的会话投影，成功 start_session 工具消息会被解析，普通工具结果要求匹配 pending callId，还支持明确 PTC 分派。分叉历史事件不纳入本会话，回合终止使旧画布不再自动揭示。浏览器若本身从非 loopback 打开，不自动嵌另一个本机的预览。画布和写图逻辑仍从 MCP 服务获得，补丁用 @latest，固定 0.1.1 不能固定线上服务。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-plugin/cordis.patch.yml:10-31](https://github.com/DayuanJiang/next-ai-draw-io/blob/f89e9c60a9c092281767e7c0db05baec7ac3927c/packages/dsh-plugin/cordis.patch.yml#L10-L31)

模块、宿主 stdio、@latest 和嵌入设置。

<details>
<summary>查看原文（22行）</summary>

```text
- insert:
    - id: drawio-live-canvas
      name: '@next-ai-drawio/dsh'
      config: {}
    - id: mcp-drawio
      name: '@deepseek-ai/dsh-mcp-client'
      config:
        serverName: drawio
        transport: stdio
        command: npx
        args: ['-y', '@next-ai-drawio/mcp-server@latest']
        # Screenshots and exports can take longer than the 60 s default.
        toolCallTimeoutMs: 120000
        env:
          # Let DSH's sidebar browser frame the preview page
          DRAWIO_ALLOW_EMBED: 'true'
          # Give the link in the chat instead of opening a browser tab
          BROWSER: none

# The sidebar browser is off by default in the web profile
- id: ui-sidebar-browser
  disabled: false
```

</details>

**依据 2 · 源码核查**：[packages/dsh-plugin/index.js:63-85](https://github.com/DayuanJiang/next-ai-draw-io/blob/f89e9c60a9c092281767e7c0db05baec7ac3927c/packages/dsh-plugin/index.js#L63-L85)

只接受约束格式的本机画布响应。

<details>
<summary>查看原文（23行）</summary>

```text
function previewUrl(content) {
    for (const block of content) {
        if (block.type !== "text") continue
        const header = block.text.slice(0, 16_384)
        const match = activeHeader.exec(header) ?? newHeader.exec(header)
        if (match) {
            const [, id, url] = match
            if (isLocalPreview(url) && localPreview.exec(url)?.[1] === id)
                return url
            continue
        }
        const resumedId = resumedHeader.exec(header)?.[1]
        if (!resumedId) continue
        // Older resume responses list diagram names before the real URL. A
        // diagram name can contain a fake header, so reject ambiguous responses.
        // Count over the whole result so a large diagram cannot hide the real URL.
        const urls = /^Browser URL: /gm
        if (!urls.test(block.text) || urls.test(block.text)) continue
        const resumed = resumedDetails.exec(block.text)
        if (resumed?.[1] !== resumedId) continue
        const url = resumed[2]
        if (isLocalPreview(url) && localPreview.exec(url)?.[1] === resumedId)
            return url
```

</details>

**依据 3 · 源码核查**：[packages/dsh-plugin/index.js:97-129](https://github.com/DayuanJiang/next-ai-draw-io/blob/f89e9c60a9c092281767e7c0db05baec7ac3927c/packages/dsh-plugin/index.js#L97-L129)

投影消费、分叉过滤和揭示状态。

<details>
<summary>查看原文（33行）</summary>

```text
function fold(state, event) {
    // The inherited transcript of a fork may refer to the original canvas.
    if (event.seq < state.firstOwnSeq) return state
    const { data } = event
    switch (event.type) {
        case "tool/call":
            return data.name === startTool
                ? { ...state, pending: [...state.pending, data.callId] }
                : state
        case "tool/result": {
            const { message } = data
            if (!state.pending.includes(message.toolCallId)) return state
            const next = {
                ...state,
                pending: state.pending.filter(
                    (id) => id !== message.toolCallId,
                ),
            }
            return message.isError || data.error
                ? next
                : acceptPreview(next, event, message.content)
        }
        case "tool/ptc-dispatch":
            return data.name === startTool && !data.isError && !data.error
                ? acceptPreview(state, event, data.content)
                : state
        case "turn/end":
            if (!state.pending.length && !state.canvas?.reveal) return state
            return {
                ...state,
                pending: [],
                canvas: state.canvas && { ...state.canvas, reveal: false },
            }
```

</details>

**依据 4 · 源码核查**：[packages/dsh-plugin/client.js:67-91](https://github.com/DayuanJiang/next-ai-draw-io/blob/f89e9c60a9c092281767e7c0db05baec7ac3927c/packages/dsh-plugin/client.js#L67-L91)

客户端嵌入受浏览器本机和不同 origin 约束。

<details>
<summary>查看原文（25行）</summary>

```text
        function canEmbed(url) {
            // A loopback URL in a remote browser would reach a different computer.
            return (
                loopback.has(window.location.hostname) &&
                url.origin !== window.location.origin
            )
        }

        function Canvas({ t, useProjection }) {
            const canvas = useProjection?.(projectionKey)
            if (!canvas) return h("div", { style: emptyStyle }, t("empty"))
            const url = new URL(canvas.url)
            if (!canEmbed(url))
                return h("div", { style: emptyStyle }, t("localOnly"))
            return h("iframe", {
                // Each start_session result has a new seq: load the frame
                // again. A tab restored while the MCP server was down then
                // shows the canvas once the agent resumes the session.
                key: canvas.seq,
                src: url.href,
                title: t("title"),
                sandbox:
                    "allow-scripts allow-same-origin allow-forms allow-downloads allow-popups allow-popups-to-escape-sandbox",
                referrerPolicy: "no-referrer",
                style: { ...panelStyle, display: "block", border: 0 },
```

</details>

**依据 5 · 源码核查**：[packages/dsh-plugin/client.js:107-141](https://github.com/DayuanJiang/next-ai-draw-io/blob/f89e9c60a9c092281767e7c0db05baec7ac3927c/packages/dsh-plugin/client.js#L107-L141)

以实际显示会话和 seq 去重揭示。

<details>
<summary>查看原文（35行）</summary>

```text
            // Effects run after the sidebar has adopted this session's store.
            useEffect(() => {
                if (mounted.getSnapshot() === sessionId)
                    observeCanvas(sessionId, canvas)
            }, [sessionId, shownSession, canvas, mounted, observeCanvas])
            return null
        }

        function observeInSidebar(sidebar) {
            const seen = new Map()
            return (sessionId, canvas) => {
                if (canvas === undefined || seen.get(sessionId) === canvas?.seq)
                    return
                // A completed turn replayed on first visit is available through
                // the guide without reopening a tab the user previously closed.
                const firstVisit = !seen.has(sessionId)
                if (
                    !canvas ||
                    (firstVisit && !canvas.reveal) ||
                    !canEmbed(new URL(canvas.url))
                ) {
                    seen.set(sessionId, canvas?.seq ?? null)
                    return
                }
                const findTab = () =>
                    sidebar.tabsIn(sessionId).find((tab) => tab.kind === kind)
                const tab = findTab()
                // A page already open in the replacement pane is revealed in
                // place. This also preserves an existing floating canvas.
                sidebar.openTabIn(
                    sessionId,
                    kind,
                    tab ? { replaceTab: tab.id } : undefined,
                )
                if (findTab()) seen.set(sessionId, canvas.seq)
```

</details>

#### 缺口

- 生产组合的宿主 API 与下载版本未验证
  **影响**：失效时仅保留人工打开已核实预览的路径
  **进一步探讨**：隔离 profile 检查实际被解析的 npm 服务和会话投影

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 模型与人工编辑的冲突门在当前 MCP 快照如何工作？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

固定仓库的 MCP 0.4.15 会在局部编辑先请求浏览器同步并比较模型 lastSeenXml，有已变化或尚未读图的判断即拒绝这次写；拒绝返回对应最新页或全图及可算出的改动摘要，并更新模型可用的已见状态。浏览器上报又有版本比较，滞后可返回 409。相比上版，这条冲突结论仍成立，并不是两个编辑真的自动合并。宿主侧栏只负责打开画布，不能解决实际业务语义、布局错误或跨写入端的审阅；实际线上 @latest 仍须验收。

#### 证据与依据

**依据 1 · 源码核查**：[packages/mcp-server/src/index.ts:1003-1049](https://github.com/DayuanJiang/next-ai-draw-io/blob/f89e9c60a9c092281767e7c0db05baec7ac3927c/packages/mcp-server/src/index.ts#L1003-L1049)

实际编辑前同步、新旧 XML 门和拒绝内容。

<details>
<summary>查看原文（47行）</summary>

```text
        const browserState = syncFromBrowser(session)
        if (browserState?.xml) {
            log.info("Fetched latest diagram state from browser")
        }

        if (!session.xml) {
            return fail(
                "No diagram to edit. Please create a diagram first with create_new_diagram.",
            )
        }
        // A rejected edit shows the page with picture references, too
        rememberImages(session.xml)

        const pageSelector: PageSelector = { page_id, page_name, page_index }

        // Enforce workflow: the model must have seen the current diagram
        // state. Content comparison instead of a wall-clock timeout —
        // slow reasoning between get_diagram and edit_diagram is fine as
        // long as nothing changed in the browser meanwhile (#885).
        const gate = checkEditGate(session.lastSeenXml, browserState?.xml ?? "")
        if (!gate.ok) {
            log.warn(
                gate.reason === "stale"
                    ? "edit_diagram rejected: the browser has changes the model has not seen"
                    : "edit_diagram rejected: the model has not seen the diagram yet",
            )
            // The error carries the current XML, so the model has now seen
            // it and can retry without a get_diagram round-trip: the page
            // it edits, or every page when the others are not as it saw
            // them either. With only the one page, a model retries on it
            // (and is refused again) before it reads the rest
            const liveXml = browserState?.xml || session.xml
            const before = session.lastSeenXml
            const onePage =
                markPageSeen(before, liveXml, pageSelector) === liveXml
            session.lastSeenXml = liveXml
            const reason =
                gate.reason === "stale"
                    ? "The diagram changed in the browser since you last saw it (e.g. manual user edits). No changes were made."
                    : "You have not seen this diagram yet, so no changes were made."
            // Per-cell summary of the user's changes, when they can be compared
            const summary = describeChanges(before, liveXml)
            const current = onePage
                ? `Current XML of ${describeSelector(pageSelector)}:\n\n${foldCells(targetPageXml(session.xml, pageSelector))}`
                : `Current XML of the whole document, as its other pages are new to you too:\n\n${foldCells(session.xml)}\n\n${describePages(session.xml)}`
            return fail(
                `${reason}\n\n${summary ? `${summary}\n\n` : ""}${current}\n\nBuild your operations on this XML and retry.`,
```

</details>

**依据 2 · 源码核查**：[packages/mcp-server/src/http-server.ts:1042-1058](https://github.com/DayuanJiang/next-ai-draw-io/blob/f89e9c60a9c092281767e7c0db05baec7ac3927c/packages/mcp-server/src/http-server.ts#L1042-L1058)

滞后的同步回报分别处理。

<details>
<summary>查看原文（17行）</summary>

```text
                // stale after a newer write of the browser's own (a user
                // edit saved while the export ran).
                if (
                    typeof data.baseVersion === "number" &&
                    (data.baseVersion < (current?.serverVersion ?? 0) ||
                        (data.source === "sync" &&
                            data.baseVersion < (current?.version ?? 0)))
                ) {
                    let savedToHistory = false
                    if (data.source === "sync") {
                        // A stale sync reply: the store already holds the
                        // newer AI write, so the sync is done.
                        if (current) current.syncRequested = undefined
                    } else if (typeof data.xml === "string" && data.xml) {
                        // A user edit lost the race with an AI write. Keep
                        // it in history so the user can restore it, with
                        // the entry it was made on: the one before the
```

</details>

**依据 3 · 源码核查**：[packages/mcp-server/package.json:1-8](https://github.com/DayuanJiang/next-ai-draw-io/blob/f89e9c60a9c092281767e7c0db05baec7ac3927c/packages/mcp-server/package.json#L1-L8)

本次同提交 MCP 版本。

```text
{
    "name": "@next-ai-drawio/mcp-server",
    "version": "0.4.15",
    "description": "draw.io MCP server for Claude Code, Cursor, Codex and VS Code: the AI draws on a live browser canvas you can also edit by hand, with versions and undo",
    "mcpName": "io.github.DayuanJiang/next-ai-drawio",
    "type": "module",
    "main": "dist/index.js",
    "bin": {
```

#### 缺口

- 真实对话中同时修改同页与多页未验证
  **影响**：不能保证两方意图和结果正确
  **进一步探讨**：非敏感多页小图注入竞争，对照拒绝和重读

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 工具、历史自动保存和显式导出各能确认什么？

**研究主题**：缺陷与关键质疑、工程质量与复用、效果与总成本

#### 完整回答

同提交 MCP 写图后调度自动保存；保留近期会话，图与历史各写文件，历史也用临时文件再换名，异常留日志。显式导出仍另做，先尝试从预览同步再写已知 XML，页面选择可能限制输出范围；若同步没完成，警告不等于磁盘失败，也不能说导出的图已包括最后人工操作。旧版保存、快照和导出分离的采用条件继续有效。重要图需要在独立文件上重开检查页面和边关系。

#### 证据与依据

**依据 1 · 源码核查**：[packages/mcp-server/src/index.ts:138-151](https://github.com/DayuanJiang/next-ai-draw-io/blob/f89e9c60a9c092281767e7c0db05baec7ac3927c/packages/mcp-server/src/index.ts#L138-L151)

会话更新触发持久模块。

<details>
<summary>查看原文（14行）</summary>

```text
const autosaver = new Autosaver(defaultDataDir(), undefined, undefined, (id) =>
    getHistory(id),
)
onStateChange((sessionId, xml) => autosaver.schedule(sessionId, xml))
onSessionRecreate((sessionId) => {
    const saved = autosaver.load(sessionId)
    if (!saved) return null
    // A file draw.io saved (compressed pages) comes back as plain XML, as
    // with load_diagram
    const loaded = parseDrawioFileContent(saved)
    // History comes back with the diagram (addHistory drops consecutive
    // duplicates)
    for (const e of autosaver.loadHistory(sessionId)) {
        addHistory(sessionId, e.xml, "", e.source)
```

</details>

**依据 2 · 源码核查**：[packages/mcp-server/src/persistence.ts:230-242](https://github.com/DayuanJiang/next-ai-draw-io/blob/f89e9c60a9c092281767e7c0db05baec7ac3927c/packages/mcp-server/src/persistence.ts#L230-L242)

图文件单独写入和错误日志。

<details>
<summary>查看原文（13行）</summary>

```text
                isBlank(entry.xml) &&
                this.history(sessionId).every((e) => isBlank(e.xml))
            )
                return
            mkdirSync(this.dir, { recursive: true })
            // Write to a temporary file first so a crash never leaves half a file
            writeFileSync(`${path}.tmp`, entry.xml, "utf-8")
            renameSync(`${path}.tmp`, path)
            this.writeHistory(sessionId)
            if (isNew) this.removeOldest()
        } catch (error) {
            log.warn(`Auto-save failed for ${path}: ${error}`)
        }
```

</details>

**依据 3 · 源码核查**：[packages/mcp-server/src/persistence.ts:250-285](https://github.com/DayuanJiang/next-ai-draw-io/blob/f89e9c60a9c092281767e7c0db05baec7ac3927c/packages/mcp-server/src/persistence.ts#L250-L285)

历史另写且有限保留自己生成的会话。

<details>
<summary>查看原文（36行）</summary>

```text
    // Saved with the diagram, after the same delay, so the History entry
    // that follows every tool write is included. The thumbnails are left
    // out (large); the History grid shows the entry's number instead. Who
    // made an entry goes with it: the shell's cards tell a clear of the
    // canvas from a restore of one by it.
    private writeHistory(sessionId: string): void {
        const path = this.historyPathFor(sessionId)
        const entries = this.history(sessionId)
        if (!path || entries.length === 0) return
        const key = `${entries.length}:${entries[entries.length - 1].id}`
        if (this.historyKeys.get(sessionId) === key) return
        try {
            const saved: SavedHistoryEntry[] = entries.map((e) => ({
                xml: e.xml,
                ...(e.source && { source: e.source }),
            }))
            const json = JSON.stringify(saved)
            writeFileSync(`${path}.tmp`, json, "utf-8")
            renameSync(`${path}.tmp`, path)
            this.historyKeys.set(sessionId, key)
        } catch (error) {
            log.warn(`Saving the History failed for ${path}: ${error}`)
        }
    }

    private removeOldest(): void {
        // Only our own session files (mcp-<time in base 36>-<random>, made
        // by start_session): DRAWIO_DATA_DIR may be a folder that also holds
        // the user's diagrams
        const own = this.files(/^mcp-[0-9a-z]{8}-[0-9a-z]{1,6}\.drawio$/)
        for (const { name, path } of own.slice(this.maxFiles)) {
            unlinkSync(path)
            // Its History goes with it (there may be none), and is written
            // again if the session saves once more
            rmSync(path.replace(/\.drawio$/, ".history.json"), { force: true })
            this.historyKeys.delete(name.slice(0, -".drawio".length))
```

</details>

**依据 4 · 源码核查**：[packages/mcp-server/src/index.ts:1601-1636](https://github.com/DayuanJiang/next-ai-draw-io/blob/f89e9c60a9c092281767e7c0db05baec7ac3927c/packages/mcp-server/src/index.ts#L1601-L1636)

显式导出尝试同步，使用已知 XML。

<details>
<summary>查看原文（36行）</summary>

```text
        // images are made by the browser from its canvas)
        let syncNote = ""
        if (detectedFormat === "drawio") {
            restoreSavedSession(session.id)
            if (
                previewAway(session.id) ||
                !requestSync(session.id) ||
                !(await waitForSync(session.id))
            ) {
                syncNote =
                    "\n\nNote: the browser did not respond, so the file may not include the user's latest manual edits (is the preview tab open?)."
            }
        }

        // Fetch latest state, so a page selector works on a bare
        // <mxGraphModel> pushed by the browser
        const browserState = syncFromBrowser(session)
        // A change while the file is written leaves it behind the preview
        const changesBefore = changeCount(session.id)

        if (!session.xml) {
            return fail("No diagram to export. Please create a diagram first.")
        }

        const pageSelector: PageSelector = { page_id, page_name, page_index }

        // .drawio path - write XML directly (no browser round-trip).
        if (detectedFormat === "drawio") {
            let filePath = path
            if (!filePath.toLowerCase().endsWith(".drawio")) {
                filePath = `${filePath}.drawio`
            }
            const absolutePath = resolve(filePath)

            let outXml = session.xml
            let onePageNote = ""
```

</details>

**依据 5 · 源码核查**：[packages/mcp-server/src/index.ts:1646-1668](https://github.com/DayuanJiang/next-ai-draw-io/blob/f89e9c60a9c092281767e7c0db05baec7ac3927c/packages/mcp-server/src/index.ts#L1646-L1668)

投影模式与明确输出。

<details>
<summary>查看原文（23行）</summary>

```text
                outXml = projection.xml
                // Saving back to the file the diagram was opened from, with
                // the selector of the page just edited, leaves the file
                // without its other pages
                const total = pageCount(session.xml)
                if (total > 1) {
                    onePageNote = `\n\nNote: this file holds only this page; the diagram has ${total} pages. Export without a page selector to save all of them.`
                }
            }

            await mkdir(dirname(absolutePath), { recursive: true })
            await writeFile(absolutePath, outXml, "utf-8")
            log.info(`Diagram exported to ${absolutePath}`)
            // The whole diagram is in this file now: the preview names it
            if (!hasPageSelector(pageSelector)) {
                setSessionFile(
                    session.id,
                    absolutePath,
                    changeCount(session.id) !== changesBefore,
                )
            }
            return ok(
                `Diagram exported successfully!\n\nFile: ${absolutePath}${renamedNote(path, absolutePath)}\nSize: ${outXml.length} characters\n${describePages(outXml)}${onePageNote}${syncNote}`,
```

</details>

#### 缺口

- 浏览器断开、强退及目录故障未运行
  **影响**：无法保证历史与图同时提交
  **进一步探讨**：检查重开、并发和导出的磁盘结果

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 远程预览和反馈的边界如何影响试用？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、采用判断、效果与总成本、新假设与验证

#### 完整回答

宿主投影只挑受限本地预览链接，并在本机浏览器打开不同 origin 的 iframe；这不是测试过的远程转发授权。MCP 服务本机监听并检查 Host 与 Origin；外部编辑器仍有接收图数据的可能，不能以 loopback 等同于内容本地化。反馈链接在用户点击时带上 MCP 版本、编辑器地址标识和 User-Agent，本次构造未见附图或 token。试用先在本机用无敏感图核对服务版本、编辑器来源、投影和导出，再停止或恢复手工 draw.io。可加入分阶段画布确认、磁盘保存和最终独立导出回执，与现有路径对照误交付；若没有减少或误读语义增加，不增加流程。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-plugin/client.js:67-91](https://github.com/DayuanJiang/next-ai-draw-io/blob/f89e9c60a9c092281767e7c0db05baec7ac3927c/packages/dsh-plugin/client.js#L67-L91)

本机检查及嵌入边界。

<details>
<summary>查看原文（25行）</summary>

```text
        function canEmbed(url) {
            // A loopback URL in a remote browser would reach a different computer.
            return (
                loopback.has(window.location.hostname) &&
                url.origin !== window.location.origin
            )
        }

        function Canvas({ t, useProjection }) {
            const canvas = useProjection?.(projectionKey)
            if (!canvas) return h("div", { style: emptyStyle }, t("empty"))
            const url = new URL(canvas.url)
            if (!canEmbed(url))
                return h("div", { style: emptyStyle }, t("localOnly"))
            return h("iframe", {
                // Each start_session result has a new seq: load the frame
                // again. A tab restored while the MCP server was down then
                // shows the canvas once the agent resumes the session.
                key: canvas.seq,
                src: url.href,
                title: t("title"),
                sandbox:
                    "allow-scripts allow-same-origin allow-forms allow-downloads allow-popups allow-popups-to-escape-sandbox",
                referrerPolicy: "no-referrer",
                style: { ...panelStyle, display: "block", border: 0 },
```

</details>

**依据 2 · 源码核查**：[packages/mcp-server/src/http-server.ts:650-666](https://github.com/DayuanJiang/next-ai-draw-io/blob/f89e9c60a9c092281767e7c0db05baec7ac3927c/packages/mcp-server/src/http-server.ts#L650-L666)

MCP 默认 loopback 监听。

<details>
<summary>查看原文（17行）</summary>

```text
                    ),
                )
                return
            }
            log.info(`Port ${port} in use, trying ${port + 1}`)
            startHttpServer(port + 1, firstPort)
                .then(resolve)
                .catch(reject)
        })

        starting.listen(port, "127.0.0.1", () => {
            log.info(`HTTP server running on http://localhost:${port}`)
            if (!EXTERNAL_DRAWIO && drawioDir === null) {
                log.warn(
                    "No bundled draw.io (dist/drawio missing); the preview loads it from embed.diagrams.net",
                )
            }
```

</details>

**依据 3 · 源码核查**：[packages/mcp-server/src/http-server.ts:730-745](https://github.com/DayuanJiang/next-ai-draw-io/blob/f89e9c60a9c092281767e7c0db05baec7ac3927c/packages/mcp-server/src/http-server.ts#L730-L745)

预览服务接受明确 origin 或本机请求。

<details>
<summary>查看原文（16行）</summary>

```text
// Serve only requests addressed to localhost or the explicit preview origin,
// sent by the preview page
// itself (Origin is the address it was opened at, the Host) or by a
// non-browser client (no Origin header). This blocks DNS rebinding, other
// websites, and pages on other localhost ports, whose plain text POSTs need
// no CORS preflight.
function isLocalRequest(req: http.IncomingMessage): boolean {
    const host = req.headers.host ?? ""
    const origin = req.headers.origin
    if (PREVIEW_ORIGIN && host === new URL(PREVIEW_ORIGIN).host) {
        return origin === undefined || origin === PREVIEW_ORIGIN
    }
    return (
        /^(localhost|127\.0\.0\.1)(:\d+)?$/.test(host) &&
        (origin === undefined || origin === `http://${host}`)
    )
```

</details>

**依据 4 · 源码核查**：[packages/mcp-server/src/preview/preview.js:157-170](https://github.com/DayuanJiang/next-ai-draw-io/blob/f89e9c60a9c092281767e7c0db05baec7ac3927c/packages/mcp-server/src/preview/preview.js#L157-L170)

实际画布加载发送 XML。

<details>
<summary>查看原文（14行）</summary>

```text
                pendingSvgExport = null;
                pushState(xml, svg, pendingSvgBase, 'edit', pendingSvgStateId);
            }
        }
    } catch {}
});

function loadDiagram(xml, capturePreview = false) {
    if (!isReady) { pendingXml = xml; return; }
    lastXml = xml;
    latestXml = xml;
    iframe.contentWindow.postMessage(JSON.stringify({ action: 'load', xml, autosave: 1 }), '*');
    if (capturePreview) {
        // A server write: currentVersion is its version
```

</details>

**依据 5 · 源码核查**：[packages/mcp-server/shell/feedback.ts:9-29](https://github.com/DayuanJiang/next-ai-draw-io/blob/f89e9c60a9c092281767e7c0db05baec7ac3927c/packages/mcp-server/shell/feedback.ts#L9-L29)

点击前构造反馈来源，不含图或 token。

<details>
<summary>查看原文（21行）</summary>

```text
export function feedbackIssueUrl(
    config: ShellConfig,
    userAgent: string,
): string {
    const drawio = config.drawioBaseUrl.startsWith("/")
        ? "bundled copy"
        : config.drawioBaseUrl
    const body = [
        "## What happened",
        "",
        "",
        "## What you expected",
        "",
        "",
        "## Environment",
        `- MCP server: ${config.version || "unknown"}`,
        "- MCP client (Claude Code, Cursor, Codex, VS Code...): ",
        `- draw.io: ${drawio}`,
        `- Browser: ${userAgent}`,
    ].join("\n")
    return `${ISSUES_URL}?${new URLSearchParams({ title: "[MCP] ", body })}`
```

</details>

#### 缺口

- 目标浏览器兼容与供应方边界未执行
  **影响**：不能断言远程应用只接触许可用户
  **进一步探讨**：隔离本机平面图验证来源、视图、关闭和导出重开

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
