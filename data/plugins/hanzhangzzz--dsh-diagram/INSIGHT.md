# DSH Diagram

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[2311a14](https://github.com/hanzhangzzz/dsh-diagram/tree/2311a14141e35c451372d5ef4803063abf26602e)

<!-- BEGIN META -->
[![GitHub ★ 23](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=23&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/hanzhangzzz/dsh-diagram) [![npm 30d 1,927](https://img.shields.io/static/v1?label=npm+30d&message=1%2C927&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-diagram) [![最新发布 2026-09-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-diagram)
<!-- END META -->

> **功能**：在会话内从 Agent 生成结构图、交给人编辑，再读回当前画布。

> **亮点**：[Q01](#research-q01) 同一张可改图在对话和浏览器画布之间流转

> **主要限制**：[Q02](#research-q02) 复杂图可读性及冲突恢复待验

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
  - [Q01 · 聊天产出的图能否继续编辑并让 Agent 重读？](#detail-section-11)
  - [Q02 · 多标签页编辑与会话数据怎么协调？](#detail-section-12)
  - [Q03 · 谁值得试用，已有图如何带走？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 反复修订架构和流程图

在聊天里交换文本图或用外置编辑器协作

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 模型工具 | 按会话创建并读取图 | 该工具会话及其图；浏览器真实兼容待验 |
| 界面 | 画布与聊天预览 | 该工具会话及其图；浏览器真实兼容待验 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Host 和会话网页 | 是 | 挂载工具、会话画布和存储 | 继续在已有编辑器画图 |
| Excalidraw 编辑资产 | 是 | 编辑与图形导出 | 保留已导出的可复用文件 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 观察 | 以一份公开小型架构图比较文本和可编辑场景 | 与旧路径结果一致 |
| 退出 | 比较导出图在目标编辑器中的复用，然后以原有编辑器继续 | 原流程可继续 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 一份公开图和两个标签页 | 环境核对和对照 | 实际投入未测 |
| 退出 | 导出图，停用插件，回到已有编辑器 | 恢复及核对 | 实际耗时未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 实际增量 | 同一张可改图在对话和浏览器画布之间流转 | 任务收益及频率 |
| 退出 | 源码路径可查 | 实测恢复成本 |

> **思考**：[Q02](#research-q02) 复杂图可读性及冲突恢复待验

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 同一张可改图在对话和浏览器画布之间流转

模型工具创建会话图，浏览器编辑，存储按版本写回

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 复杂图可读性及冲突恢复待验

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 比较导出图在目标编辑器中的复用，然后以原有编辑器继续

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查，真实宿主及用户任务未验。

- 已检查：作者 README、包清单、源码路径 package.json、src/client/index.ts、src/editor/export.ts、src/host/repository.ts、src/host/tools.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根插件的正常授权使用。
- 下一步：仅固定源码静读。

**分析版本**

- **仓库**：[hanzhangzzz/dsh-diagram](https://github.com/hanzhangzzz/dsh-diagram)
- **版本号**：0.7.0-visual.10（[固定提交 2311a14](https://github.com/hanzhangzzz/dsh-diagram/tree/2311a14141e35c451372d5ef4803063abf26602e)）
- **版本日期**：2026-09-28（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 一轮生成、编辑和读回可减少在外部编辑器重贴内容

仅固定源码静读。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 17 | 13467 | — | — | 110889 |
| .ts | source | 36 | 8913 | 7670 | 761 | — |
| .tsx | source | 4 | 1020 | 965 | 8 | — |
| .ts | test | 22 | 4857 | 4476 | 25 | — |
| .tsx | test | 10 | 2432 | 2234 | 10 | — |
| .mjs | source | 1 | 32 | 24 | 0 | — |

</details>

**活跃度**

[![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/hanzhangzzz/dsh-diagram/issues?q=is%3Aissue+created%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/hanzhangzzz/dsh-diagram/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z)

暂未获取：Issue 未关闭。

统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：初次研究固定 2311a14141e35c451372d5ef4803063abf26602e，核对任务增量、采用边界和回退。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 聊天产出的图能否继续编辑并让 Agent 重读？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

创建工具把结构图写入发起 Agent 的 DSH 会话并返回内联预览元数据。网页在会话画布显示可编辑场景，重读工具按图读取当前内容，包含人工更改后的版本。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/tools.ts:204-225](https://github.com/hanzhangzzz/dsh-diagram/blob/2311a14141e35c451372d5ef4803063abf26602e/src/host/tools.ts#L204-L225)

创建登记到发起 Agent 会话并返回预览

<details>
<summary>查看原文（22行）</summary>

```text
        text: `Created editable ${value.kind} diagram "${value.title}" in the current session. Open the 画布 tab to edit it. Diagram id: ${value.diagramId}; revision: ${value.revision}.`,
      }],
      presentationMeta: (_args, value) =>
        createDiagramPreviewMeta({
          diagramId: value.diagramId,
          revision: value.revision,
          title: value.title,
          kind: value.kind,
        }),
    },
    async execute(args, exec) {
      exec.signal.throwIfAborted();
      if (exec.agent === undefined) {
        throw new Error("diagram_create requires an owning agent session");
      }
      const sourceSpec = specSchema.parse(args);
      const diagram = await host.createDiagram(
        exec.agent.session.header,
        sourceSpec,
        exec.signal,
      );
      return {
```

</details>

**依据 2 · 源码核查**：[src/host/tools.ts:244-269](https://github.com/hanzhangzzz/dsh-diagram/blob/2311a14141e35c451372d5ef4803063abf26602e/src/host/tools.ts#L244-L269)

读当前场景并依赖拥有会话

<details>
<summary>查看原文（26行）</summary>

```text
      "Read the current editable content of one diagram in this agent's session. Use the id returned by diagram_create. If the user edited the canvas, this reads the current scene rather than the original generated specification.",
    parameters: {
      id: {
        type: "string",
        required: true,
        description: "Exact diagram id returned by diagram_create or a prior diagram_read.",
      },
    },
    output: {
      schema: READ_OUTPUT,
      render: (_args, value) => [{ type: "text", text: value.summary }],
    },
    async execute(args, exec) {
      exec.signal.throwIfAborted();
      if (exec.agent === undefined) {
        throw new Error("diagram_read requires an owning agent session");
      }
      const id = diagramIdSchema.parse(args.id);
      const result = await host.readDiagram(
        exec.agent.session.header,
        id,
        exec.signal,
      );
      if (!result.ok) throw readFailure(id, result.error);

      const diagram = result.value.diagram;
```

</details>

**依据 3 · 源码核查**：[src/client/index.ts:15-34](https://github.com/hanzhangzzz/dsh-diagram/blob/2311a14141e35c451372d5ef4803063abf26602e/src/client/index.ts#L15-L34)

网页的会话画布与内联预览注册

<details>
<summary>查看原文（20行）</summary>

```text
export const inject = ["slots", "uiConversation"];

/**
 * Registers the session-scoped canvas view and the inline chat preview node.
 *
 * @param ctx DSH browser plugin context.
 */
export function apply(ctx: Context): void {
  ctx.slots.inject("conversation.view", () =>
    ctx.slots.register(
      {
        name: "conversation.view",
        id: "diagram",
        order: 20,
        label: "画布",
      },
      DiagramView,
    ),
  );
  ctx.uiConversation.events.register(diagramPreviewDefinition);
```

</details>

#### 缺口

- 真实布局复杂度与首次图形可读性
  **影响**：决定人工返工量
  **进一步探讨**：以一份公开小型架构图比较文本和可编辑场景

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 多标签页编辑与会话数据怎么协调？

**研究主题**：工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

模型工具从 Agent 获取会话。仓库在每图队列中核对所有权和期望版本，过期版本返回失败，相同内容短路，变更通过持久化表保存后推进版本。固定源码有编辑与冲突分支，目标宿主的存储和页面接线仍待验。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/tools.ts:244-269](https://github.com/hanzhangzzz/dsh-diagram/blob/2311a14141e35c451372d5ef4803063abf26602e/src/host/tools.ts#L244-L269)

读当前场景并依赖拥有会话

<details>
<summary>查看原文（26行）</summary>

```text
      "Read the current editable content of one diagram in this agent's session. Use the id returned by diagram_create. If the user edited the canvas, this reads the current scene rather than the original generated specification.",
    parameters: {
      id: {
        type: "string",
        required: true,
        description: "Exact diagram id returned by diagram_create or a prior diagram_read.",
      },
    },
    output: {
      schema: READ_OUTPUT,
      render: (_args, value) => [{ type: "text", text: value.summary }],
    },
    async execute(args, exec) {
      exec.signal.throwIfAborted();
      if (exec.agent === undefined) {
        throw new Error("diagram_read requires an owning agent session");
      }
      const id = diagramIdSchema.parse(args.id);
      const result = await host.readDiagram(
        exec.agent.session.header,
        id,
        exec.signal,
      );
      if (!result.ok) throw readFailure(id, result.error);

      const diagram = result.value.diagram;
```

</details>

**依据 2 · 源码核查**：[src/client/index.ts:15-34](https://github.com/hanzhangzzz/dsh-diagram/blob/2311a14141e35c451372d5ef4803063abf26602e/src/client/index.ts#L15-L34)

网页的会话画布与内联预览注册

<details>
<summary>查看原文（20行）</summary>

```text
export const inject = ["slots", "uiConversation"];

/**
 * Registers the session-scoped canvas view and the inline chat preview node.
 *
 * @param ctx DSH browser plugin context.
 */
export function apply(ctx: Context): void {
  ctx.slots.inject("conversation.view", () =>
    ctx.slots.register(
      {
        name: "conversation.view",
        id: "diagram",
        order: 20,
        label: "画布",
      },
      DiagramView,
    ),
  );
  ctx.uiConversation.events.register(diagramPreviewDefinition);
```

</details>

**依据 3 · 源码核查**：[src/host/repository.ts:212-258](https://github.com/hanzhangzzz/dsh-diagram/blob/2311a14141e35c451372d5ef4803063abf26602e/src/host/repository.ts#L212-L258)

同图串行保存和版本冲突控制

<details>
<summary>查看原文（47行）</summary>

```text
    request: Omit<DiagramSaveRequest, "sessionId">,
    signal?: AbortSignal,
  ): Promise<DiagramBusinessResult<DiagramSaveValue, DiagramRpcError>> {
    return this.enqueue(request.id, async () => {
      signal?.throwIfAborted();
      const current = this.table.get(request.id);
      if (current === undefined || !ownedBy(current, session)) {
        return { ok: false, error: { code: "diagram-not-found", id: request.id } };
      }
      if (current.revision !== request.expectedRevision) {
        return {
          ok: false,
          error: { code: "version-conflict", current: snapshotRecord(current) },
        };
      }
      if (current.scene !== undefined && sameJson(current.scene, request.scene)) {
        return {
          ok: true,
          value: { diagram: snapshotRecord(current), unchanged: true },
        };
      }

      const next: DiagramRecord = {
        ...current,
        scene: structuredClone(request.scene),
        revision: this.dependencies.nextRevision(),
        updatedAt: Math.max(this.dependencies.now(), current.updatedAt),
      };
      return this.enqueueCapacity(async () => {
        signal?.throwIfAborted();
        const currentBytes = serializedRecordBytes(current);
        const nextBytes = serializedRecordBytes(next);
        const byteIncrease = nextBytes - currentBytes;
        if (byteIncrease > 0
          && this.storedBytes + byteIncrease > this.policy.maxStoredBytesTotal) {
          return {
            ok: false,
            error: {
              code: "storage-capacity",
              scope: "global-bytes",
              limitBytes: this.policy.maxStoredBytesTotal,
            },
          };
        }
        await this.table.put(request.id, next);
        this.storedBytes += byteIncrease;
        return {
```

</details>

#### 缺口

- 同一图两标签页的可见提示与恢复
  **影响**：决定是否能放心启用自动保存
  **进一步探讨**：在普通测试会话用两份公开小样核对冲突后的恢复

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 谁值得试用，已有图如何带走？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

建议经常把 DSH 讨论转成可编辑架构图的人先观察。相对文本或静态图，插件在同一会话保留可编辑场景和读回入口，并提供原始场景、SVG、PNG 导出。若更新后的图无法读回或导出无法续编，导出仍可用的成果并回到现用编辑器。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/tools.ts:204-225](https://github.com/hanzhangzzz/dsh-diagram/blob/2311a14141e35c451372d5ef4803063abf26602e/src/host/tools.ts#L204-L225)

创建登记到发起 Agent 会话并返回预览

<details>
<summary>查看原文（22行）</summary>

```text
        text: `Created editable ${value.kind} diagram "${value.title}" in the current session. Open the 画布 tab to edit it. Diagram id: ${value.diagramId}; revision: ${value.revision}.`,
      }],
      presentationMeta: (_args, value) =>
        createDiagramPreviewMeta({
          diagramId: value.diagramId,
          revision: value.revision,
          title: value.title,
          kind: value.kind,
        }),
    },
    async execute(args, exec) {
      exec.signal.throwIfAborted();
      if (exec.agent === undefined) {
        throw new Error("diagram_create requires an owning agent session");
      }
      const sourceSpec = specSchema.parse(args);
      const diagram = await host.createDiagram(
        exec.agent.session.header,
        sourceSpec,
        exec.signal,
      );
      return {
```

</details>

**依据 2 · 源码核查**：[src/host/tools.ts:244-269](https://github.com/hanzhangzzz/dsh-diagram/blob/2311a14141e35c451372d5ef4803063abf26602e/src/host/tools.ts#L244-L269)

读当前场景并依赖拥有会话

<details>
<summary>查看原文（26行）</summary>

```text
      "Read the current editable content of one diagram in this agent's session. Use the id returned by diagram_create. If the user edited the canvas, this reads the current scene rather than the original generated specification.",
    parameters: {
      id: {
        type: "string",
        required: true,
        description: "Exact diagram id returned by diagram_create or a prior diagram_read.",
      },
    },
    output: {
      schema: READ_OUTPUT,
      render: (_args, value) => [{ type: "text", text: value.summary }],
    },
    async execute(args, exec) {
      exec.signal.throwIfAborted();
      if (exec.agent === undefined) {
        throw new Error("diagram_read requires an owning agent session");
      }
      const id = diagramIdSchema.parse(args.id);
      const result = await host.readDiagram(
        exec.agent.session.header,
        id,
        exec.signal,
      );
      if (!result.ok) throw readFailure(id, result.error);

      const diagram = result.value.diagram;
```

</details>

**依据 3 · 源码核查**：[src/editor/export.ts:31-79](https://github.com/hanzhangzzz/dsh-diagram/blob/2311a14141e35c451372d5ef4803063abf26602e/src/editor/export.ts#L31-L79)

浏览器生成场景、SVG 和 PNG

<details>
<summary>查看原文（49行）</summary>

```text
export async function createDiagramExport(
  format: DiagramExportFormat,
  title: string,
  scene: PersistedScene,
): Promise<DiagramExport> {
  const baseName = safeExportBaseName(title);
  const elements =
    scene.elements as unknown as readonly NonDeletedExcalidrawElement[];
  const appState = scene.appState as unknown as Partial<AppState>;
  const files = scene.files as BinaryFiles;

  switch (format) {
    case "excalidraw":
      return {
        filename: `${baseName}.excalidraw`,
        blob: new Blob(
          [serializeAsJSON(elements, appState, files, "local")],
          { type: "application/json" },
        ),
      };
    case "svg": {
      const svg = await exportToSvg({
        elements,
        appState: { ...appState, exportBackground: true },
        files,
        exportPadding: 32,
        renderEmbeddables: false,
      });
      return {
        filename: `${baseName}.svg`,
        blob: new Blob([svg.outerHTML], { type: "image/svg+xml" }),
      };
    }
    case "png":
      return {
        filename: `${baseName}.png`,
        blob: await exportToBlob({
          elements,
          appState: { ...appState, exportBackground: true },
          files,
          exportPadding: 32,
          mimeType: "image/png",
        }),
      };
    default:
      return assertNever(format);
  }
}

```

</details>

#### 缺口

- 替代编辑器可还原的字体和布局
  **影响**：影响退出时是否需要重绘
  **进一步探讨**：比较导出图在目标编辑器中的复用，然后以原有编辑器继续

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
