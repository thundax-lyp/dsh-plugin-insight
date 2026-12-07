# DSH Zotero

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[4f82d4d](https://github.com/peijiping/dsh-plugin-zotero/tree/4f82d4dfa0b530cea15589ccded47db6af2477f6)

<!-- BEGIN META -->
[![GitHub ★ 25](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=25&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/peijiping/dsh-plugin-zotero) [![npm 30d 12,916](https://img.shields.io/static/v1?label=npm+30d&message=12%2C916&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-zotero) [![最新发布 2026-12-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-zotero)
<!-- END META -->

> **功能**：在 DSH 浏览 Zotero 文献与 PDF，检索并引用摘录、笔记、标注和出处到会话。

> **亮点**：[Q01](#research-q01) 保留回答链接与文献条目、原位置之间的关系。

> **主要限制**：[Q02](#research-q02) 读库、进入提示和写库授权是独立检查。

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
  - [Q01 · 论文证据怎样从对话回到原文？](#detail-section-11)
  - [Q02 · 只读研究和写库权限怎样划分？](#detail-section-12)
  - [Q03 · 实际阅读和模型整理各要什么运行条件？](#detail-section-13)
  - [Q04 · 什么试验能证明证据引用有用？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：用 Zotero 做并行文献阅读、需要复核对照表证据的研究者。

手工从 Zotero 取题录、复制引句和页码。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 引用回查 | 打开原文定位 | PDF 无文本时手查 |
| 只读与写库 | 组织文献 | 保留权限和审批 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| Zotero 与当地 API | 必要 | 读取文献 | 手工查看原文 |
| 集成 MCP | 模型工具所需 | 按权限调用 | 仅用户端阅读 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 寻找 | 用户对照两篇公开论文 | 保存具体出处 |
| 回读 | 打开答案证据 | 错误则保留页码 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 初次 | 桌面应用与宿主 | 核对网络、授权及依赖 | 未测 |
| 持续 | 模型和附件 | 审阅候选及查引用 | 实际用量未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 引用 | 按资源定位回查 | 实际精度 |

> **思考**：[Q02](#research-q02) 读库、进入提示和写库授权是独立检查。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 保留回答链接与文献条目、原位置之间的关系。

[Q02](#research-q02) 写入配置使模型工具按权限注册。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 读库、进入提示和写库授权是独立检查。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 用两篇公开论文检查每项出处，保存手工页码退路。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持资料参考和权限边界，未验证定位精度和真实运行。

- 已检查：作者 README、包清单、源码路径 README.md、cordis.patch.yml、package.json、src/client/index.ts、src/host/mcp-bridge.ts、src/host/write-tools.ts、src/index.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根 v1.8.9，核对文献证据链接、只读与写入路径；不修改文献库或运行插件。
- 下一步：验证原出处、只读模式及模型桥。

**分析版本**

- **仓库**：[peijiping/dsh-plugin-zotero](https://github.com/peijiping/dsh-plugin-zotero)
- **版本号**：1.8.9（[固定提交 4f82d4d](https://github.com/peijiping/dsh-plugin-zotero/tree/4f82d4dfa0b530cea15589ccded47db6af2477f6)）
- **版本日期**：2026-12-05（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 验证显式展示证据回读状态是否减少模型引文问题。

验证原出处、只读模式及模型桥。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 33 | 5994 | — | — | 74114 |
| .mjs | source | 2 | 51 | 20 | 25 | — |
| .tsx | source | 48 | 17550 | 14288 | 2093 | — |
| .ts | source | 100 | 23645 | 17048 | 4849 | — |
| .js | source | 1 | 1216 | 946 | 185 | — |
| .mjs | test | 17 | 1263 | 1186 | 41 | — |
| .ts | test | 1 | 59 | 56 | 1 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/peijiping/dsh-plugin-zotero/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/peijiping/dsh-plugin-zotero/issues?q=is%3Aissue+created%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/peijiping/dsh-plugin-zotero/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：做一份论文对照表时，怎样从 Zotero 文献把可定位证据送入 DSH 并查证模型引用？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 论文证据怎样从对话回到原文？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

作者说明条目、摘录和截图送入对话时保留来源。客户端对证据链接解析并按条目 key 打开侧栏阅读，保留证据参数并抛弃已过时的解析请求。相比手动复制引句，用户可以检查文献和出现场景是否对应；无法解析时应手工回到原 PDF。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:32-35](https://github.com/peijiping/dsh-plugin-zotero/blob/4f82d4dfa0b530cea15589ccded47db6af2477f6/README.md#L32-L35)

作者声明摘录和附件载入。

```text
- **综述对比**：多选右键进入，逐篇选全文 / 章节 / 字符区间 / 仅书目，预览用量后一次进草稿。
- **笔记与标注汇总**：右键或「加入对话」下拉进入，弹层里逐条看到并勾选笔记与标注（默认全选，可按篇全选/全不选、只留带评论的），按篇分批插入；单篇放不下时按条续批并标「续」，勾了什么就一定全到。
- **带进对话**：条目、多选、标签、整目录、摘录、标注、笔记、翻译、全文片段都写成胶囊；发送时才展开，历史可回溯原文。详情工具条是「加入对话｜▾」分裂按钮：左半一键插文献信息，右半下拉可整篇直插全文、按章节 / 字符 / 标题区间选范围、汇总笔记与标注、截图；每项悬停有说明，字数与 token 粗估一并给出，超出上限会明确标「已截断」。
- **截图**：框选 PDF / 网页正文，图片 + 出处说明（文献、页码、章节、区域文字）同条发出。
```

**依据 2 · 源码核查**：[src/client/index.ts:201-219](https://github.com/peijiping/dsh-plugin-zotero/blob/4f82d4dfa0b530cea15589ccded47db6af2477f6/src/client/index.ts#L201-L219)

用证据定位结果打开相应资源。

<details>
<summary>查看原文（19行）</summary>

```text
  let evidenceRequest = 0
  function openEvidence(target: EvidenceTarget): void {
    evidenceRequest += 1
    if (target.library !== undefined) {
      rememberItemLibrary(target.key, target.library)
      if (target.attachmentKey) rememberItemLibrary(target.attachmentKey, target.library)
    }
    ctx.sidebarRight.openResource(`${ITEM_ADDRESS_PREFIX}${target.key}`, { params: { evidence: { ...target } } })
  }

  function openReviewEvidence(ref: ReviewEvidenceRef): void {
    const request = ++evidenceRequest
    void loadReviewEvidence(ref).catch(() => null).then((target) => {
      if (request !== evidenceRequest) return
      if (target === null) showToast(t('review.evidenceUnavailable'))
      else openEvidence(target)
    })
  }

```

</details>

**依据 3 · 源码核查**：[src/client/index.ts:231-256](https://github.com/peijiping/dsh-plugin-zotero/blob/4f82d4dfa0b530cea15589ccded47db6af2477f6/src/client/index.ts#L231-L256)

处理可点击的答案证据。

<details>
<summary>查看原文（26行）</summary>

```text
      if (review !== null) {
        openReviewEvidence(review)
        return
      }
      const target = evidenceFromHref(href)
      if (target === null) showToast(t('review.evidenceUnavailable'))
      else openEvidence(target)
    }
    function onNoteEvidence(event: Event): void {
      const encoded = (event as CustomEvent<unknown>).detail
      if (typeof encoded !== 'string') return
      const target = noteAnnotationTarget(encoded)
      if (target) openEvidence({...target, id:`N-${target.key}`})
    }
    document.addEventListener(NOTE_EVIDENCE_EVENT, onNoteEvidence)
    document.addEventListener('click', onEvidenceClick, true)
    document.addEventListener('auxclick', onEvidenceClick, true)
    return () => {
      disposeNoteLinks()
      document.removeEventListener(NOTE_EVIDENCE_EVENT, onNoteEvidence)
      document.removeEventListener('click', onEvidenceClick, true)
      document.removeEventListener('auxclick', onEvidenceClick, true)
    }
  }, 'dsh-plugin-zotero: open evidence')

  ctx.effect(linkEvidenceAnswers, 'dsh-plugin-zotero: link evidence in answers')
```

</details>

#### 缺口

- 未使用扫描版与跨页全文。
  **影响**：不能保证定位与模型引用都正确。
  **进一步探讨**：两篇开放论文人工核对引文。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 只读研究和写库权限怎样划分？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

读文献和对话引用可以只取本地资料。写入总开关默认关闭，原生写工具随配置出现，标注和笔记等涉及删除的工具在执行前请求批准。桥还可按配置过滤模型工具。任何引用成功都不能看作写库、删除或重新分类的授权。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:65-74](https://github.com/peijiping/dsh-plugin-zotero/blob/4f82d4dfa0b530cea15589ccded47db6af2477f6/src/index.ts#L65-L74)

默认写入关闭。

<details>
<summary>查看原文（10行）</summary>

```text
  /** 被关掉的集成 MCP 工具原始名；模型侧据此过滤注册。 */
  disabledMcpTools: Schema.array(Schema.string()).default([]).volatile(),
  /**
   * 写入总开关（默认关）。
   *
   * 只影响写路径（面板的标注/笔记编辑 + 模型侧写工具），读能力不受影响。
   * 关掉即彻底回滚到「严格只读」，这也是出问题时的止血手段。
   */
  writeEnabled: Schema.boolean().default(false).volatile(),
  /** 划词翻译引擎：bing = 免密钥直连，deepseek = 当前账号模型。 */
```

</details>

**依据 2 · 源码核查**：[src/host/write-tools.ts:244-264](https://github.com/peijiping/dsh-plugin-zotero/blob/4f82d4dfa0b530cea15589ccded47db6af2477f6/src/host/write-tools.ts#L244-L264)

根据配置注册模型写工具。

<details>
<summary>查看原文（21行）</summary>

```text
 * 只在 `writeEnabled` 为真时注册：关掉开关，模型侧就完全看不到这些名字，比让它
 * 调用后吃一句「未开启」更省事。开关是 volatile 配置，改完不重启 dsh，因此靠
 * {@link sync} 在配置卡读状态时对齐一次。
 */
export class ZoteroWriteToolBridge {
  private disposers: (() => void)[] = []
  private enabled: boolean | null = null

  constructor(private readonly ctx: Context) {}

  /** 按当前开关对齐注册；开关没变时什么都不做，配置卡每次展开都会调它。 */
  sync(): void {
    const enabled = getSettings().writeEnabled
    if (enabled === this.enabled) return

    for (const dispose of this.disposers) dispose()
    this.disposers = []
    this.enabled = enabled
    if (!enabled) return

    const ctx = this.ctx
```

</details>

**依据 3 · 源码核查**：[src/host/write-tools.ts:278-292](https://github.com/peijiping/dsh-plugin-zotero/blob/4f82d4dfa0b530cea15589ccded47db6af2477f6/src/host/write-tools.ts#L278-L292)

执行前检查相应审批。

<details>
<summary>查看原文（15行）</summary>

```text
                required: ['content'],
                additionalProperties: false,
              },
              render: (_args: unknown, value: { content: unknown }) => [
                { type: 'text', text: blocksToText(value.content) },
              ],
            },
            async execute(args: unknown, exec: ApprovalExec): Promise<unknown> {
              if (tool.approval) {
                await requireApproval(ctx, exec, tool.name, tool.approval(args))
              }
              const session = (exec?.agent as {session?: {deriveMessages?: () => unknown[]}} | undefined)?.session
              const messages = tool.name === 'zotero_create_note' || tool.name === 'zotero_update_note' ? session?.deriveMessages?.() ?? [] : []
              return resultFor(await tool.execute(args, messages))
            },
```

</details>

#### 缺口

- 未验证拒绝与中途错误。
  **影响**：不能确认每个外部 MCP 工具都有等价限制。
  **进一步探讨**：在仅含合成文献的独立库核对最小权限。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 实际阅读和模型整理各要什么运行条件？

**研究主题**：依赖、兼容与流程、效果与总成本

#### 完整回答

人侧模块由宿主注册资源路线，并提供快照阅读路径；模型桥连接独立集成 MCP 并按禁用工具表过滤。安装依赖 Zotero 桌面端启用本地 API，模型工具另查集成版和权限。文献全文进入模型前要考虑自己对文件的使用范围与上下文成本。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:166-185](https://github.com/peijiping/dsh-plugin-zotero/blob/4f82d4dfa0b530cea15589ccded47db6af2477f6/src/index.ts#L166-L185)

人侧文献与快照入口。

<details>
<summary>查看原文（20行）</summary>

```text
    hostCtx.effect(
      () => webServer.register({ kind: 'prefix', path: ROUTE_MATCH, handler }),
      'dsh-plugin-zotero: http routes',
    )
    hostCtx.effect(
      () => webServer.register({
        kind: 'prefix',
        path: STATIC_ROUTE_MATCH,
        handler: createStaticHandler(),
      }),
      'dsh-plugin-zotero: static assets',
    )
    // 网页快照：目录形 URL，iframe 直接指过来；HTML 在这里注入桥接脚本。
    hostCtx.effect(
      () => webServer.register({
        kind: 'prefix',
        path: SNAPSHOT_ROUTE_MATCH,
        handler: createSnapshotHandler(),
      }),
      'dsh-plugin-zotero: web snapshots',
```

</details>

**依据 2 · 源码核查**：[src/host/mcp-bridge.ts:187-205](https://github.com/peijiping/dsh-plugin-zotero/blob/4f82d4dfa0b530cea15589ccded47db6af2477f6/src/host/mcp-bridge.ts#L187-L205)

模型工具按当前设置过滤。

<details>
<summary>查看原文（19行）</summary>

```text
   */
  async sync(): Promise<McpToolInfo[]> {
    const tools = await listMcpTools()
    const disabled = new Set(getSettings().disabledMcpTools)
    const toolsService = (this.ctx as unknown as { tools: ToolsService }).tools

    for (const dispose of this.disposers) dispose()
    this.disposers = []

    const next: (() => void)[] = []
    try {
      for (const tool of tools) {
        if (disabled.has(tool.name)) continue
        next.push(toolsService.register(definitionFor(tool, this.ctx)))
      }
    } catch (error) {
      for (const dispose of next) dispose()
      throw error
    }
```

</details>

**依据 3 · 作者声明**：[README.md:333-339](https://github.com/peijiping/dsh-plugin-zotero/blob/4f82d4dfa0b530cea15589ccded47db6af2477f6/README.md#L333-L339)

作者说明宿主、API 和 MCP。

```text
## 环境要求

- Node + **pnpm**（统一用 pnpm，勿与 npm / yarn 混用）。
- **TypeScript ^5.9**：`tsdown@0.22.0` 的 peer 依赖不支持 TypeScript 7.x。
- Zotero 桌面版已运行，且已开启本地 API（见[第 3 步](#第-3-步打开-zotero-的本机通信开关)）。
- **模型侧必需**：Zotero 已安装集成 MCP 插件（插件市场中的 **Zotero MCP Plugin** / `zotero-integrated-mcp`），监听 23120——若用其他 MCP 插件或端口不同，需在设置页改「集成 MCP 地址」（`mcpUrl`）；并在 MCP 插件设置中**开启「允许写操作」**。只装插件不开写操作时，模型侧读类工具照常，但让模型新建 / 修改分类会直接报错（插件返回「写操作已禁用」）。详见[模型侧 MCP 与权限边界](#模型侧-mcp-与权限边界)。
- `dsh` CLI 可用。
```

#### 缺口

- 无真实 Zotero 与 DSH 互操作。
  **影响**：不能估算不同论文长度和失败恢复。
  **进一步探讨**：检查用户端和模型端分别可读。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么试验能证明证据引用有用？

**研究主题**：采用判断、新假设与验证

#### 完整回答

对两篇有明确段落和相反结论的开放论文做对照，分别用手工引用和 Zotero 证据链接，核查每条摘要确实对应原文。定位错、PDF 没文本或模型引错时保留手工页码。待验证界面标注证据是否按出处完成回读，能否节约审查时间。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.ts:201-219](https://github.com/peijiping/dsh-plugin-zotero/blob/4f82d4dfa0b530cea15589ccded47db6af2477f6/src/client/index.ts#L201-L219)

证据链接可回原文。

<details>
<summary>查看原文（19行）</summary>

```text
  let evidenceRequest = 0
  function openEvidence(target: EvidenceTarget): void {
    evidenceRequest += 1
    if (target.library !== undefined) {
      rememberItemLibrary(target.key, target.library)
      if (target.attachmentKey) rememberItemLibrary(target.attachmentKey, target.library)
    }
    ctx.sidebarRight.openResource(`${ITEM_ADDRESS_PREFIX}${target.key}`, { params: { evidence: { ...target } } })
  }

  function openReviewEvidence(ref: ReviewEvidenceRef): void {
    const request = ++evidenceRequest
    void loadReviewEvidence(ref).catch(() => null).then((target) => {
      if (request !== evidenceRequest) return
      if (target === null) showToast(t('review.evidenceUnavailable'))
      else openEvidence(target)
    })
  }

```

</details>

**依据 2 · 作者声明**：[README.md:32-35](https://github.com/peijiping/dsh-plugin-zotero/blob/4f82d4dfa0b530cea15589ccded47db6af2477f6/README.md#L32-L35)

待验的文献对照和出处格式。

```text
- **综述对比**：多选右键进入，逐篇选全文 / 章节 / 字符区间 / 仅书目，预览用量后一次进草稿。
- **笔记与标注汇总**：右键或「加入对话」下拉进入，弹层里逐条看到并勾选笔记与标注（默认全选，可按篇全选/全不选、只留带评论的），按篇分批插入；单篇放不下时按条续批并标「续」，勾了什么就一定全到。
- **带进对话**：条目、多选、标签、整目录、摘录、标注、笔记、翻译、全文片段都写成胶囊；发送时才展开，历史可回溯原文。详情工具条是「加入对话｜▾」分裂按钮：左半一键插文献信息，右半下拉可整篇直插全文、按章节 / 字符 / 标题区间选范围、汇总笔记与标注、截图；每项悬停有说明，字数与 token 粗估一并给出，超出上限会明确标「已截断」。
- **截图**：框选 PDF / 网页正文，图片 + 出处说明（文献、页码、章节、区域文字）同条发出。
```

#### 缺口

- 没有模型准确率和实际复核用时。
  **影响**：建议仅限辅助审稿。
  **进一步探讨**：记录精确页码回查的成功率和用时。

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
