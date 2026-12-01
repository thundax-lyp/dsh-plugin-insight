# DSH Codex UI

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[428e3b9](https://github.com/MichengAI/dsh-codex-ui/tree/428e3b9e30ab937943e1e1bc8ed7d7d6c84dfbc0)

<!-- BEGIN META -->
[![npm 30d 83,113](https://img.shields.io/static/v1?label=npm+30d&message=83%2C113&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@michengai/dsh-codex-ui) [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@michengai/dsh-codex-ui)
<!-- END META -->

> **功能**：为 DSH 增加输入召回、预测、侧栏、移动布局和外观设置。

> **亮点**：[Q01](#research-q01) 给同一会话提供更直接的输入召回。[Q03](#research-q03) 布局和主题与原宿主界面协作。

> **主要限制**：[Q02](#research-q02) 开启预测会用尚未提交的草稿。[Q03](#research-q03) 主题依赖宿主结构，版本变化需复查。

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
  - [Q01 · 如何在同一会话快速找回之前输入？](#detail-section-11)
  - [Q02 · 预测是否会把未发送输入交给模型？](#detail-section-12)
  - [Q03 · 新版布局的兼容修补能否保证宿主控件继续工作？](#detail-section-13)
  - [Q04 · 怎样隔离试用并核对辅助能力和退回机制？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：个人 DSH 用户重复输入复杂提示或在窄屏查看任务，并需保留原数据范围。

原生输入、手工翻历史、宿主默认布局与设置。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 历史 | 恢复先前输入 | 文本保存在浏览器 |
| 预测 | 生成草稿候选 | 启用时可能外发 |
| 布局 | 调整宿主界面 | 需实测宿主结构 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Host 与 Web | 必要 | 挂载操作 | 使用原生 |
| 模型路由 | 预测所需 | 生成候选 | 关闭预测 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 选择隔离配置 | 先保留默认辅助功能 |
| 回查 | 检查同会话和布局 | 异常关闭相应功能 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 宿主和配置 | 核对范围 | 时间未知 |
| 持续 | 可选模型调用 | 核对资料 | 费用未知 |
| 恢复 | 原配置 | 停止和验证回退 | 耗时未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 历史 | 有scope和保存 | 真实回读质量 |
| 预测和主题 | 有码路 | 节时未知 |

> **思考**：[Q02](#research-q02) 开启预测会用尚未提交的草稿。[Q03](#research-q03) 主题依赖宿主结构，版本变化需复查。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 给同一会话提供更直接的输入召回。[Q03](#research-q03) 布局和主题与原宿主界面协作。

按功能拆分依赖，布局观察依赖宿主槽与 DOM。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 开启预测会用尚未提交的草稿。[Q03](#research-q03) 主题依赖宿主结构，版本变化需复查。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 在临时配置先选历史和布局，核对实际写入和关闭状态。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码确认入口、存储和预测请求，目标宿主体验未验证。

- 已检查：作者 README、包清单、源码路径 src/client/composer/history-scope.ts、src/client/composer/input-history.ts、src/composer-prediction.ts、src/client/index.ts、src/client/theme/glass-seams.ts、CHANGELOG.md、src/index.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 Host、输入、主题和版本代表改动，保留运行边界。
- 下一步：未执行插件、发出预测或安装任何依赖。

**分析版本**

- **仓库**：[MichengAI/dsh-codex-ui](https://github.com/MichengAI/dsh-codex-ui)
- **版本号**：2.4.13（[固定提交 428e3b9](https://github.com/MichengAI/dsh-codex-ui/tree/428e3b9e30ab937943e1e1bc8ed7d7d6c84dfbc0)）
- **版本日期**：2026-11-30（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 对照仅内存历史与现有浏览器存储，检验留存范围和找回成本。

未执行插件、发出预测或安装任何依赖。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 15 | 4092 | — | — | 61079 |
| .js | source | 1 | 17632 | 16275 | 1463 | — |
| .mjs | source | 25 | 7801 | 7220 | 442 | — |
| .js | example | 1 | 22 | 21 | 1 | — |
| .mjs | example | 1 | 13 | 12 | 1 | — |
| .ts | source | 72 | 18850 | 16054 | 1605 | — |
| .tsx | source | 13 | 4462 | 3825 | 368 | — |
| .ts | test | 62 | 15264 | 12672 | 932 | — |
| .mjs | test | 3 | 250 | 238 | 8 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-01），可前往 [GitHub Issues](https://github.com/MichengAI/dsh-codex-ui/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查 DSH 的输入历史、预测草稿和新版布局接线，判断多主题与数据边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 如何在同一会话快速找回之前输入？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

经常重用长提示的 DSH 用户可从输入历史获取早先草稿。会话是缺省范围，用户可选工作区范围；实际浏览器存储仍含输入文本。保存时限制项目和文本体积，迁移旧键并写当前存储。较手工翻聊天可以更快定位，但同一浏览器环境的数据留存和跨工作区状态要单独核对。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/composer/history-scope.ts:13-34](https://github.com/MichengAI/dsh-codex-ui/blob/428e3b9e30ab937943e1e1bc8ed7d7d6c84dfbc0/src/client/composer/history-scope.ts#L13-L34)

缺省会话分组和工作区选项。

<details>
<summary>查看原文（22行）</summary>

```text
export type HistoryScope = 'session' | 'workspace'

export const HISTORY_SCOPE_STORAGE_KEY = 'codex-ui.composer.history-scope'
/** 同一窗口内跨标签页同步（storage 事件在写入方自身不触发）。 */
export const HISTORY_SCOPE_STORAGE_EVENT = 'codex-ui:history-scope-change'

const listeners = new Set<() => void>()

function safeStorage(): Storage | undefined {
  try {
    if (typeof localStorage !== 'undefined') return localStorage
  } catch {
    // 浏览器存储被禁用时按默认值处理，不影响输入本身
  }
  return undefined
}

export function parseStoredHistoryScope(raw: string | null | undefined): HistoryScope {
  // 只有显式 'workspace' 才共享；其余（未存储、损坏、旧值）一律回落到会话级。
  return raw === 'workspace' ? 'workspace' : 'session'
}

```

</details>

**依据 2 · 源码核查**：[src/client/composer/input-history.ts:10-37](https://github.com/MichengAI/dsh-codex-ui/blob/428e3b9e30ab937943e1e1bc8ed7d7d6c84dfbc0/src/client/composer/input-history.ts#L10-L37)

读取、迁移、边界和保存。

<details>
<summary>查看原文（28行）</summary>

```text
  private readonly scopes = new Map<string, string[]>()
  constructor(private readonly storage?: StorageFace, private readonly limit = 200, private readonly warn: (message: string) => void = console.warn) {
    try {
      const current = storage?.getItem(HISTORY_KEY)
      const raw = current ?? storage?.getItem(LEGACY_HISTORY_KEY)
      if (!raw) return
      if (raw.length > MAX_STORAGE_LENGTH) throw new Error('历史数据过大')
      const data: unknown = JSON.parse(raw)
      if (typeof data !== 'object' || data === null || Array.isArray(data)) throw new Error('历史格式无效')
      for (const [key, value] of Object.entries(data).slice(-MAX_SCOPES)) {
        if (Array.isArray(value)) this.scopes.set(key, value.filter((item): item is string => typeof item === 'string' && item.length <= 8_000).slice(-limit))
      }
      // 迁移后只写新键，保留旧数据供回退；已有新键时不重复导入。
      if (current === null || current === undefined) storage?.setItem(HISTORY_KEY, JSON.stringify(Object.fromEntries(this.scopes)))
    } catch { warn('输入历史读取失败，本次使用内存历史。') }
  }
  list(scope: string): readonly string[] { return this.scopes.get(scope) ?? [] }
  add(scope: string, text: string): void {
    if (!text.trim() || text.length > 8_000) return
    const previous = this.scopes.get(scope) ?? []
    if (previous.at(-1) === text) return
    this.scopes.delete(scope)
    this.scopes.set(scope, [...previous, text].slice(-this.limit))
    while (this.scopes.size > MAX_SCOPES) this.scopes.delete(this.scopes.keys().next().value!)
    let serialized = JSON.stringify(Object.fromEntries(this.scopes))
    while (serialized.length > MAX_STORAGE_LENGTH && this.scopes.size) {
      const oldest = this.scopes.keys().next().value!
      const entries = this.scopes.get(oldest)!
```

</details>

#### 缺口

- 本次未测切换窗口和退出残留
  **影响**：影响共用浏览器采用
  **进一步探讨**：用合成提示复核浏览器存储与跨会话回读

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 预测是否会把未发送输入交给模型？

**研究主题**：功能与机制、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

延续模式有长度限制；开启时草稿被纳入预测 prompt，并通过宿主 LLM 流调用。宿主入口提供预测状态，模型实际归属、是否超出用户对数据的预期须用部署配置核对。截断控制体积，不决定哪些内容敏感。旧判断依然成立，预测应与本地历史分开评估。

#### 证据与依据

**依据 1 · 源码核查**：[src/composer-prediction.ts:293-300](https://github.com/MichengAI/dsh-codex-ui/blob/428e3b9e30ab937943e1e1bc8ed7d7d6c84dfbc0/src/composer-prediction.ts#L293-L300)

处理延续草稿及空值。

```text

  const mode = body?.mode === 'continue' ? 'continue' : 'next'
  const draft = mode === 'continue' && typeof body?.draft === 'string' ? body.draft.slice(-MAX_DRAFT_CHARS) : ''
  if (mode === 'continue' && draft.trim() === '') return { status: 200, error: 'no-draft' }

  const seq = Number(session.seq)
  let clientRoute: { provider: string; model: string; reasoningEffort?: string } | undefined
  if (body?.route && typeof body.route === 'object') {
```

**依据 2 · 源码核查**：[src/composer-prediction.ts:418-431](https://github.com/MichengAI/dsh-codex-ui/blob/428e3b9e30ab937943e1e1bc8ed7d7d6c84dfbc0/src/composer-prediction.ts#L418-L431)

模型流调用和目的标签。

<details>
<summary>查看原文（14行）</summary>

```text
        call = await llm.prepareCall(baseConfig, deadline.signal)
      } else {
        throw error
      }
    }
    const messages = [{ role: 'user', content: [{ type: 'text', text: prompt }] }]
    // `sessionId` 必须随请求下发：OpenCode 兼容网关按 `x-opencode-session` 头路由，
    // 缺失该头的辅助请求会被 400 拒绝（MissingSessionID），预测永远不会出现。
    for await (const chunk of call.stream({ ...call.config, messages, system, sessionId, purpose: 'composer-prediction', signal: deadline.signal })) {
      deadline.signal.throwIfAborted()
      if (chunk.type === 'text-delta') {
        text += chunk.text
        onDelta?.(chunk.text)
      } else if (chunk.type === 'finish') {
```

</details>

**依据 3 · 源码核查**：[src/composer-prediction.ts:630-640](https://github.com/MichengAI/dsh-codex-ui/blob/428e3b9e30ab937943e1e1bc8ed7d7d6c84dfbc0/src/composer-prediction.ts#L630-L640)

草稿被加入提示。

<details>
<summary>查看原文（11行）</summary>

```text
      const result = note.result === '' ? '' : ` result=${JSON.stringify(clip(note.result, 320))}`
      lines.push(`- ${note.name}(${clip(note.input, 320)}) -> ${status}${result}`)
    }
  }

  if (mode === 'continue') {
    lines.push('', PREDICTION_LABELS.draft, JSON.stringify(draft), '', PREDICTION_CUES.continue)
  } else {
    lines.push('', PREDICTION_CUES.next)
  }
  return lines.join('\n')
```

</details>

#### 缺口

- 外部 provider 留存和切换行为未验证
  **影响**：可能扩大输入的处理范围
  **进一步探讨**：先关预测，用本地模拟服务核对请求范围

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 新版布局的兼容修补能否保证宿主控件继续工作？

**研究主题**：工程质量与复用、功能与机制、贡献与相对优势

#### 完整回答

根 Web 插件实际装配移动、主题及侧栏观察。主题玻璃样式通过宿主 DOM 片段定位表面。作者将工作区菜单遮挡、长会话选区样式与设置重新打开列为本版修复，仍需要真实矩阵验收。DOM 接口变化可能影响局部交互；侧栏状态等待也会在未启用时放弃注入。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.ts:29-65](https://github.com/MichengAI/dsh-codex-ui/blob/428e3b9e30ab937943e1e1bc8ed7d7d6c84dfbc0/src/client/index.ts#L29-L65)

真实客户端效果与侧栏启用判断。

<details>
<summary>查看原文（37行）</summary>

```text
export function apply(ctx: ClientContext): void {
  clientContext = ctx
  ctx.effect(() => ctx.locale.register(NS, { zh, en, ja, es, fr, de, ru, pt }), 'michengai-codex-ui: dictionaries')
  const t = ctx.locale.bind(NS)
  // 侧栏增强共用一次探活：分区标题与会话未读都随 sidebar 子插件启停，但不需要各发一次请求。
  const sidebarReady = checkSidebarEnabled()

  ctx.effect(() => observeMobileWeb(), 'michengai-codex-ui: mobile web layout')
  ctx.effect(() => observeTheme(ctx), 'michengai-codex-ui: theme & appearance')
  ctx.effect(() => observeSidebarNav(ctx), 'michengai-codex-ui: sidebar navigation')
  ctx.effect(() => {
    let stop: (() => void) | undefined
    let cancelled = false
    void checkDesktopMenuEnabled().then(enabled => {
      if (cancelled || !enabled) return
      const translate = (key: string, fallback?: string): string => {
        try {
          const value = (t as unknown as (name: string) => string)(key)
          return typeof value === 'string' && value !== '' && value !== key ? value : (fallback ?? key)
        } catch {
          return fallback ?? key
        }
      }
      stop = observeDesktopTitlebarMenus(translate)
    })
    return () => {
      cancelled = true
      stop?.()
    }
  }, 'michengai-codex-ui: desktop titlebar menus')
  // 工作区分区随侧栏子插件一起启停：探活失败（子插件被停用或 Host 路由缺失）时不注入任何标题。
  ctx.effect(() => {
    let stop: (() => void) | undefined
    let cancelled = false
    void sidebarReady.then(enabled => {
      if (cancelled || !enabled) return
      const translate = (key: string, fallback?: string): string => {
```

</details>

**依据 2 · 源码核查**：[src/client/theme/glass-seams.ts:26-45](https://github.com/MichengAI/dsh-codex-ui/blob/428e3b9e30ab937943e1e1bc8ed7d7d6c84dfbc0/src/client/theme/glass-seams.ts#L26-L45)

宿主结构选择器。

<details>
<summary>查看原文（20行）</summary>

```text
const SEAMS: readonly Seam[] = [
  // The layout frame: the sidebar column's direct parent.
  { attribute: 'data-dsh-glass-frame', selector: ':has(> [class*="sidebarCol"])' },
  // The sidebar content root (topmost `root` under the column — settings
  // internals also carry a `root` class but sit deeper, so first match wins).
  { attribute: 'data-dsh-glass-sidebar-root', selector: '[class*="sidebarCol"] [class*="root"]', first: true },
  // New-session button (a raised-surface seam).
  { attribute: 'data-dsh-glass-surface', selector: 'button[class*="newSession"]' },
  // Trajectory view (the composer-overlay view).
  { attribute: 'data-dsh-glass-trajectory', selector: '[data-conversation-composer-overlay]' },
  // Right panel (会话右侧栏 / 详情栏). The panel carries the stable `data-sidebar-right-panel`
  // attribute (SidebarRight.tsx), which makes the panel background transparent so the ground shows through.
  { attribute: 'data-dsh-glass-details', selector: '[class*="rightbarCol"] [data-sidebar-right-panel]', first: true },
  // Composer bar root: the composer card's direct parent.
  { attribute: 'data-dsh-glass-inputbar', selector: ':has(> [data-composer-card])' },
  // Composer attach "+" button (ui-conversation InputBar.tsx -> css.add).
  { attribute: 'data-dsh-glass-add', selector: '[data-composer-card] [class*="add"]' },
  // Session stats line under the composer (composer.dock slot). The slot renders
  // the entry with no wrapper of its own, so StatsPills' own root is both the
  // slot's direct child and a `root`-classed div (`<div className={css.root}
```

</details>

**依据 3 · 作者声明**：[CHANGELOG.md:3-12](https://github.com/MichengAI/dsh-codex-ui/blob/428e3b9e30ab937943e1e1bc8ed7d7d6c84dfbc0/CHANGELOG.md#L3-L12)

作者列出本版兼容和性能调整。

<details>
<summary>查看原文（10行）</summary>

```text
## [2.4.13] - 2026-11-30

- **Fix Workspace Picker Popover Being Covered on the New Conversation Screen (Issue #122)**:
  - Fixed an issue where opening the workspace switcher menu on a new conversation screen—especially with welcome recommendation cards visible or third-party skins installed—could leave the menu behind the cards so items could not be scrolled or clicked;
  - The workspace picker menu now stays above welcome cards and composer controls while keeping the same menu appearance, and confirmed that all other floating plugin menus already stack properly.
- **Reduce Glass Theme Typing and Long-Session Styling Overhead (Issue #121)**:
  - Narrowed how the glass theme applies text selection styling so typing and editing in long conversations with thousands of messages no longer triggers unnecessary style recalculation across every conversation element;
  - Keeps text selection highlight colors consistent across light, dark, and custom themes while noticeably reducing per-keystroke styling cost when glass mode is active.
- **Prevent Settings Window From Remaining Collapsed When Reopened (PR #120, thanks @ACGNnsj)**:
  - Fixed an issue where residual closing transition state from the host could cause the full-screen Settings workbench to stay hidden or collapsed upon reopening.
```

</details>

#### 缺口

- 无浏览器真实矩阵和长会话测量
  **影响**：不能保证宿主版本全面可用
  **进一步探讨**：对照原生与插件在两个窗口宽度的相同工作区操作

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样隔离试用并核对辅助能力和退回机制？

**研究主题**：新假设与验证、采用判断、效果与总成本、缺陷与关键质疑

#### 完整回答

先隔离 profile，仅开启历史和所需的布局，保留现有标题、预测和依赖状态。根业务接口对依赖安装有独立认证和实际写入，不能与样式切换一起默认执行。待验证假设是仅内存历史能减少残留，同时不明显扩大短期找回提示的成本；用合成提示比较回读和退出。模型或安装范围不明确、退出后原生界面不恢复时停止。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:185-209](https://github.com/MichengAI/dsh-codex-ui/blob/428e3b9e30ab937943e1e1bc8ed7d7d6c84dfbc0/src/index.ts#L185-L209)

依赖操作的查阅、认证与写入区分。

<details>
<summary>查看原文（25行）</summary>

```text
  ctx.effect(() => {
    const disposeDependencies = host.webServer.register({
      kind: 'exact',
      path: dependenciesEndpoint,
      auth: 'anonymous',
      handler: async (request, response, peer?: unknown) => {
        if (!authenticateBusinessRequest(ctx, request, response, undefined, peer, scopedConnection())) return
        const url = new URL(request.url ?? '/', 'http://localhost')
        try {
          if (request.method === 'GET') {
            if (url.searchParams.get('action') === 'progress') {
              response.writeHead(200, { 'content-type': 'application/json; charset=utf-8', 'cache-control': 'no-store' })
              response.end(JSON.stringify({ progress: installProgressSnapshot() }))
              return
            }
            const dependencies = await dependencyStatuses(resolveDependencyRuntime(ctx))
            response.writeHead(200, { 'content-type': 'application/json; charset=utf-8', 'cache-control': 'no-store' })
            response.end(JSON.stringify({ dependencies }))
            return
          }
          if (request.method === 'POST') {
            const runtime = resolveDependencyRuntime(ctx)
            const result = url.searchParams.get('action') === 'update-all'
              ? await updateAllDependencies(runtime)
              : await installDependency(url.searchParams.get('dependency'), runtime)
```

</details>

**依据 2 · 源码核查**：[src/client/composer/input-history.ts:10-37](https://github.com/MichengAI/dsh-codex-ui/blob/428e3b9e30ab937943e1e1bc8ed7d7d6c84dfbc0/src/client/composer/input-history.ts#L10-L37)

当前历史持久机制提供对照。

<details>
<summary>查看原文（28行）</summary>

```text
  private readonly scopes = new Map<string, string[]>()
  constructor(private readonly storage?: StorageFace, private readonly limit = 200, private readonly warn: (message: string) => void = console.warn) {
    try {
      const current = storage?.getItem(HISTORY_KEY)
      const raw = current ?? storage?.getItem(LEGACY_HISTORY_KEY)
      if (!raw) return
      if (raw.length > MAX_STORAGE_LENGTH) throw new Error('历史数据过大')
      const data: unknown = JSON.parse(raw)
      if (typeof data !== 'object' || data === null || Array.isArray(data)) throw new Error('历史格式无效')
      for (const [key, value] of Object.entries(data).slice(-MAX_SCOPES)) {
        if (Array.isArray(value)) this.scopes.set(key, value.filter((item): item is string => typeof item === 'string' && item.length <= 8_000).slice(-limit))
      }
      // 迁移后只写新键，保留旧数据供回退；已有新键时不重复导入。
      if (current === null || current === undefined) storage?.setItem(HISTORY_KEY, JSON.stringify(Object.fromEntries(this.scopes)))
    } catch { warn('输入历史读取失败，本次使用内存历史。') }
  }
  list(scope: string): readonly string[] { return this.scopes.get(scope) ?? [] }
  add(scope: string, text: string): void {
    if (!text.trim() || text.length > 8_000) return
    const previous = this.scopes.get(scope) ?? []
    if (previous.at(-1) === text) return
    this.scopes.delete(scope)
    this.scopes.set(scope, [...previous, text].slice(-this.limit))
    while (this.scopes.size > MAX_SCOPES) this.scopes.delete(this.scopes.keys().next().value!)
    let serialized = JSON.stringify(Object.fromEntries(this.scopes))
    while (serialized.length > MAX_STORAGE_LENGTH && this.scopes.size) {
      const oldest = this.scopes.keys().next().value!
      const entries = this.scopes.get(oldest)!
```

</details>

#### 缺口

- 缺同任务时间、费用与真实退出数据
  **影响**：不能估算跨项目收益
  **进一步探讨**：用同批合成输入测重复步骤和实际清退

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
