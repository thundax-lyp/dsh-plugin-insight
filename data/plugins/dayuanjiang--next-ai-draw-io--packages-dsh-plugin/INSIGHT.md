# Next AI Draw.io for DSH

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[0fcab5c](https://github.com/DayuanJiang/next-ai-draw-io/tree/0fcab5ced87a1f2cf702a287146ab5a7385313ea/packages/dsh-plugin)

<!-- BEGIN META -->
[![GitHub ★ 37,384](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=37%2C384&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/DayuanJiang/next-ai-draw-io) [![npm 30d 6,485](https://img.shields.io/static/v1?label=npm+30d&message=6%2C485&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@next-ai-drawio/dsh) [![最新发布 2026-11-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@next-ai-drawio/dsh)
<!-- END META -->

> **功能**：在 DeepSeek Harness 接入 Draw.io MCP，并把本地图形预览同步到会话右侧画布。

> **亮点**：[Q01](#research-q01) 将成功工具回执与正确会话的预览链接结合。

> **主要限制**：[Q02](#research-q02) MCP 版本独立解析，指南的保真实际需检验；[Q03](#research-q03) 浏览器同步与导出各自验收。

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
  - [Q01 · 模型生成图后怎样把正确的图交给原会话？](#detail-section-11)
  - [Q02 · Mermaid 交给模型后怎样对照连接和人工更新？](#detail-section-12)
  - [Q03 · 哪些成功回执表示可以交付文件？](#detail-section-13)
  - [Q04 · 怎样决定不用当前手工导图方式？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在 DSH 会话绘制流程图并交给人编辑的团队。

在 Draw.io 打开独立图稿，人工对照文字与流程。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 会话投影 | 查看当前画布 | 独立 MCP 运行 |
| 预览嵌入 | 同机继续编辑 | 浏览器限本机 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| DSH 与独立 MCP | 必要 | 挂载投影及生成 | 人工打开 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 检图 | 用户核对当前会话 | 节点和边匹配 |
| 导出 | 用户重开实际文件 | 包含最后人工编辑 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 部署与运行 | 本机服务和模型 | 边与版本检验 | 实际用量未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 编辑接续 | 回执投影 | 速度与准确性 |

> **思考**：[Q02](#research-q02) MCP 版本独立解析，指南的保真实际需检验；[Q03](#research-q03) 浏览器同步与导出各自验收。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 将成功工具回执与正确会话的预览链接结合。

[Q02](#research-q02) 修改时按当前 XML 比较，图稿回执和导出各自检查。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) MCP 版本独立解析，指南的保真实际需检验；[Q03](#research-q03) 浏览器同步与导出各自验收。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 比对普通 Draw.io 操作并复开文件。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持会话投影及独立 MCP 的图形处理。未安装或运行任何组件。

- 已检查：作者 README、包清单、源码路径 packages/dsh-plugin/README.md、packages/dsh-plugin/client.js、packages/dsh-plugin/cordis.patch.yml、packages/dsh-plugin/index.js、packages/dsh-plugin/package.json、packages/mcp-server/src/diagram-types/index.ts、packages/mcp-server/src/diagram-types/mermaid.ts、packages/mcp-server/src/index.ts、packages/mcp-server/src/persistence.ts 及固定范围 inventory；组件：packages/dsh-plugin。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定子包及它引用的同仓独立 MCP 快照；无宿主实测。
- 下一步：检查独立 MCP 版本、画布身份、人工修改和重开。

**分析版本**

- **仓库**：[DayuanJiang/next-ai-draw-io](https://github.com/DayuanJiang/next-ai-draw-io)
- **版本号**：0.1.1（[固定提交 0fcab5c](https://github.com/DayuanJiang/next-ai-draw-io/tree/0fcab5ced87a1f2cf702a287146ab5a7385313ea)）
- **版本日期**：2026-12-05（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 将画布、会话和产物版本回执并列，测试是否降低误交付。

检查独立 MCP 版本、画布身份、人工修改和重开。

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

[![Issue 未关闭 17](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=17&color=737b86&logo=github)](https://github.com/DayuanJiang/next-ai-draw-io/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 7](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=7&color=737b86&logo=github)](https://github.com/DayuanJiang/next-ai-draw-io/issues?q=is%3Aissue+created%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z) [![近30天关闭 22](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=22&color=737b86&logo=github)](https://github.com/DayuanJiang/next-ai-draw-io/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在 DSH 把已有 Mermaid 流程图交给模型形成 Draw.io 草图，又保留人工接手后能确认的结果，应如何验收？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 模型生成图后怎样把正确的图交给原会话？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

会话投影记录本会话开始工具的调用 ID，只接纳匹配且成功的结果。继承自父会话的旧事件被跳过，回合结束只清待办和主动揭示标志。这样用户不必每次从聊天复制画布链接，但必须检查打开的是当前图。客户端只在本机浏览器情形嵌入，远端客户端需要另行安排工作。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-plugin/index.js:90-129](https://github.com/DayuanJiang/next-ai-draw-io/blob/0fcab5ced87a1f2cf702a287146ab5a7385313ea/packages/dsh-plugin/index.js#L90-L129)

匹配回执、项目内顺序及回合收尾。

<details>
<summary>查看原文（40行）</summary>

```text
function acceptPreview(state, event, content) {
    const url = previewUrl(content)
    return url === null
        ? state
        : { ...state, canvas: { url, seq: event.seq, reveal: true } }
}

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

**依据 2 · 源码核查**：[packages/dsh-plugin/client.js:67-91](https://github.com/DayuanJiang/next-ai-draw-io/blob/0fcab5ced87a1f2cf702a287146ab5a7385313ea/packages/dsh-plugin/client.js#L67-L91)

本机条件和新 seq 重建画布。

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

#### 缺口

- 未运行 DSH。
  **影响**：不确定真实版本的投影与揭示。
  **进一步探讨**：用两条会话和一次分叉比对。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · Mermaid 交给模型后怎样对照连接和人工更新？

**研究主题**：依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

MCP 同仓固定快照在图类型表启用 Mermaid 流程图指南，逐条要求模型保留节点、边和子图。它将规范和例子交给模型，不能保证无损解析。画布接手后的模型修改由 MCP 比对已见 XML 与浏览器 XML；用户修改使旧模型操作被拒，回执提供最新内容以便重做。DSH 补丁取运行时 MCP 版本，采用时核对实际下载版本、要求逐条对照边并记录失败。

#### 证据与依据

**依据 1 · 源码核查**：[packages/mcp-server/src/diagram-types/index.ts:11-25](https://github.com/DayuanJiang/next-ai-draw-io/blob/0fcab5ced87a1f2cf702a287146ab5a7385313ea/packages/mcp-server/src/diagram-types/index.ts#L11-L25)

指南进入 MCP 类型表。

<details>
<summary>查看原文（15行）</summary>

```text
 * out on top of each other, so there is none.
 */
import { mermaid } from "./mermaid.ts"
import { sequence } from "./sequence.ts"
import { swimlane, swimlaneHorizontal } from "./swimlane.ts"
import type { DiagramType } from "./types.ts"
import { usecase } from "./usecase.ts"

export const DIAGRAM_TYPES: DiagramType[] = [
    sequence,
    swimlane,
    swimlaneHorizontal,
    usecase,
    mermaid,
]
```

</details>

**依据 2 · 源码核查**：[packages/mcp-server/src/diagram-types/mermaid.ts:32-57](https://github.com/DayuanJiang/next-ai-draw-io/blob/0fcab5ced87a1f2cf702a287146ab5a7385313ea/packages/mcp-server/src/diagram-types/mermaid.ts#L32-L57)

模型指南明确节点、边、子图约束。

<details>
<summary>查看原文（26行）</summary>

```text
export const mermaid: DiagramType = {
    name: "mermaid",
    when: "a flowchart the user wrote as Mermaid code (it starts with flowchart or graph)",
    example: EXAMPLE,
    guide: (draw, edit) => `# A flowchart written as Mermaid code

The source is the diagram: every node and every connection in it has to be on the canvas.

Example. This source

${SOURCE}

is drawn as

${EXAMPLE}

- One shape for every node of the source, with its text as written (a <br/> in it is a line break). Never put several nodes into one shape, and never leave nodes out because there are many.
- One edge for every connection of the source, from its start node to its end node, with the text the source gives it. A chain A --> B --> C is two connections, and A & B --> C is two as well. A dotted connection (-.->) is a dashed edge, one without a head (---) has no arrow, and <--> has an arrow at both ends.
- A subgraph is a container with the subgraph's title, and its nodes are its children.
- The ids are yours, numbered as always: the names in the source (A, B) are not ids.
- Shapes, colours and positions follow the general rules. What the user asks for in words comes first.
- Before the call, go through the source line by line: is every node a shape, and is every connection an edge with both ends on its shapes?

This guide is for drawing the source. A later request changes the canvas as it is then, with ${edit} or a new drawing, and what the user changed by hand stays.

Now call ${draw}. Write no text before the call.`,
```

</details>

**依据 3 · 源码核查**：[packages/mcp-server/src/index.ts:1018-1049](https://github.com/DayuanJiang/next-ai-draw-io/blob/0fcab5ced87a1f2cf702a287146ab5a7385313ea/packages/mcp-server/src/index.ts#L1018-L1049)

MCP 拒绝过时写入并提示重读。

<details>
<summary>查看原文（32行）</summary>

```text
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

**依据 4 · 源码核查**：[packages/dsh-plugin/cordis.patch.yml:14-25](https://github.com/DayuanJiang/next-ai-draw-io/blob/0fcab5ced87a1f2cf702a287146ab5a7385313ea/packages/dsh-plugin/cordis.patch.yml#L14-L25)

实际独立 MCP 解析和嵌入配置。

<details>
<summary>查看原文（12行）</summary>

```text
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
```

</details>

#### 缺口

- 未核对线上 MCP 制品或 Mermaid 保真对照。
  **影响**：指南不能作为无损转换或防覆盖的现场证据。
  **进一步探讨**：短 Mermaid 样本逐条核对并添加一次人工编辑。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 哪些成功回执表示可以交付文件？

**研究主题**：工程质量与复用、缺陷与关键质疑、效果与总成本

#### 完整回答

画布打开只证明投影获得预览 URL。独立服务尝试自动保存时用临时文件和改名，并写历史，错误会记录日志。显式导出 Draw.io 前会尝试向浏览器同步；浏览器未响应时文件可能不含最新人工编辑。验收须单独重开导出图，对照节点、最后人工改动和历史，手工确认所需时间尚未测。

#### 证据与依据

**依据 1 · 源码核查**：[packages/mcp-server/src/persistence.ts:234-242](https://github.com/DayuanJiang/next-ai-draw-io/blob/0fcab5ced87a1f2cf702a287146ab5a7385313ea/packages/mcp-server/src/persistence.ts#L234-L242)

自动保存路径和失败。

```text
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

**依据 2 · 源码核查**：[packages/mcp-server/src/index.ts:1602-1622](https://github.com/DayuanJiang/next-ai-draw-io/blob/0fcab5ced87a1f2cf702a287146ab5a7385313ea/packages/mcp-server/src/index.ts#L1602-L1622)

显式导出前同步及脱节说明。

<details>
<summary>查看原文（21行）</summary>

```text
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
```

</details>

#### 缺口

- 未验证真实磁盘回读和浏览器断开。
  **影响**：不能用图形预览证明最终导出。
  **进一步探讨**：断开浏览器后重复导出并重开对照。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样决定不用当前手工导图方式？

**研究主题**：新假设与验证、采用判断、效果与总成本

#### 完整回答

用本人维护的流程图，比较普通 Draw.io 逐项核对与会话生成后人工校正。记录漏节点、错边、当前人工改动和导出重开；本机前端不能嵌入或文件漏改时回到普通 Draw.io。在会话、服务和产物分别显示一个可复核版本，可用对照验证是否降低误交付。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-plugin/client.js:67-91](https://github.com/DayuanJiang/next-ai-draw-io/blob/0fcab5ced87a1f2cf702a287146ab5a7385313ea/packages/dsh-plugin/client.js#L67-L91)

本机嵌入的约束。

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

**依据 2 · 源码核查**：[packages/mcp-server/src/index.ts:1602-1619](https://github.com/DayuanJiang/next-ai-draw-io/blob/0fcab5ced87a1f2cf702a287146ab5a7385313ea/packages/mcp-server/src/index.ts#L1602-L1619)

同步警告和实时状态。

<details>
<summary>查看原文（18行）</summary>

```text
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
```

</details>

#### 缺口

- 无耗时、对照质量和真实恢复结果。
  **影响**：只支持小范围试用。
  **进一步探讨**：同图比对编辑和导出样本。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
