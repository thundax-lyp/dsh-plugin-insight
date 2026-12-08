# DSH MarkText

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[328ae10](https://github.com/Roland0511/dsh-marktext/tree/328ae10a1fd8c0a5001d2f05e5456328ed7bdf74)

<!-- BEGIN META -->
[![GitHub ★ 590](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=590&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Roland0511/dsh-marktext) [![npm 30d 4,131](https://img.shields.io/static/v1?label=npm+30d&message=4%2C131&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-marktext) [![最新发布 2026-12-04](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-04&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-marktext)
<!-- END META -->

> **功能**：在 DSH 侧栏用 MarkText 内核编辑 Markdown，可查看图表、引用选区并导出 PDF。

> **亮点**：[Q01](#research-q01) 将已有 Muya 渲染编辑接到 DSH 文件与侧栏，减少外部工具切换，同时保留 Markdown 作数据源。

> **主要限制**：[Q02](#research-q02) 的主保存有版本条件，但替代写入与主路径的授权和版本事务有差异。正式文档需先完成这两项验收。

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
  - [Q01 · 侧栏编辑如何接上本地 Markdown 与对话？](#detail-section-11)
  - [Q02 · 当 Markdown 被其他编辑器改变，版本检查和恢复有何边界？](#detail-section-12)
  - [Q03 · 合成副本可怎样检验浏览、编辑和导出的净收益？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：持续修订 DSH 会话里的说明文档，用户希望边看渲染边修改并回到同一对话。

在本地 Markdown 编辑器修改后，用宿主原生预览并把引用复制回对话。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| Markdown 侧栏 | 直接编辑渲染后的 Markdown | 依赖兼容的 Host 标签与编辑资源 |
| 自动保存和异动提示 | 显示保存结果或外部改动 | 降级路径权限和版本边界待完善 |
| PDF 输出 | 把当前渲染内容保存为单独工件 | 格式和文件路径需要核对 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH Host、Web Client 与右侧栏 | 必需 | 提供文件与标签 | 回原 Markdown 编辑器 |
| 经授权的可写项目与独立副本 | 进入验证需要 | 限定文件副作用 | 保留原件，不打开正式文件 |
| 编辑渲染资源 | 显示及 PDF 需要 | 构建富文本与导出 | 交回原应用导出 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 选样 | 作者准备含表格和链接的合成文档 | 保留独立原件 |
| 核查 | 使用授权工作区对照文件回读和 PDF | 版本不明或错误时保留文本，暂停重载 |
| 退出 | 回原编辑器 | 确认未覆盖原件 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 宿主与前端资源 | 核对版本和权限 | 安装耗时未知 |
| 持续 | 本地渲染与 PDF 空间 | 复核实际改动、排版 | 省下的切换时间未测 |
| 失败 | 外部副本 | 保留缓冲区、回读并处理冲突 | 自动恢复未验证 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 侧栏编辑 | 注册编辑视图，Markdown 带版本回写 | 格式往返损失及宿主兼容 |
| PDF | 另存工件并反馈路径 | 复合排版的保真度 |

> **思考**：[Q02](#research-q02) 的主保存有版本条件，但替代写入与主路径的授权和版本事务有差异。正式文档需先完成这两项验收。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 将已有 Muya 渲染编辑接到 DSH 文件与侧栏，减少外部工具切换，同时保留 Markdown 作数据源。

Host 与侧栏通过消息交接，保留版本及失败粒度。维护应先统一授权失败处理和条件写语义，再验证文件冲突恢复。[Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的主保存有版本条件，但替代写入与主路径的授权和版本事务有差异。正式文档需先完成这两项验收。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 先观察版本和写入策略的修复，在经授权的合成文档上检查往返。涉及正式文件仍用原编辑器。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持标签、保存、冲突和 PDF 路径。真实文件权限、格式和恢复尚未验收。

- 已检查：作者 README、包清单、源码路径 README.md、lib/client.js、src/renderer/main.js、lib/index.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包 Host、Web Client、渲染保存与 PDF 链路。未执行目标代码或验证实包。
- 下一步：保留源码推断。需要维护者用授权工作区合成样本验收版本、权限、原件保护和缓冲区恢复。

**分析版本**

- **仓库**：[Roland0511/dsh-marktext](https://github.com/Roland0511/dsh-marktext)
- **版本号**：0.1.17（[固定提交 328ae10](https://github.com/Roland0511/dsh-marktext/tree/328ae10a1fd8c0a5001d2f05e5456328ed7bdf74)）
- **版本日期**：2026-12-04（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 提出冲突时显式导出当前缓冲区为可追溯的副本，以减少重载时丢编辑。需比较可恢复比例和误发布率。

保留源码推断。需要维护者用授权工作区合成样本验收版本、权限、原件保护和缓冲区恢复。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 4 | 588 | — | — | 6548 |
| .js | source | 620 | 5420 | 4666 | 593 | — |
| .mjs | source | 5 | 1116 | 977 | 76 | — |
| .mjs | test | 3 | 690 | 586 | 74 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Roland0511/dsh-marktext/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=1&color=737b86&logo=github)](https://github.com/Roland0511/dsh-marktext/issues?q=is%3Aissue+created%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z) [![近30天关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/Roland0511/dsh-marktext/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z)



统计日期：2026-12-08。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在 DSH 对话里边读边改 Markdown，侧栏编辑能否兼顾原始文件的一致性与会话交接？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 侧栏编辑如何接上本地 Markdown 与对话？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

对一边与助手讨论说明、一边修正文档表格和标题的作者，插件把所见即所得编辑器放在 DSH 右侧，减少在对话和外部编辑器间切换。包的 Web Client 在侧栏标签服务存在时注册标签，缺失只报告不可用。渲染器与 Host 通过 Client 路由接口交换文档和版本，用户改动先从 Muya 生成 Markdown，再带版本提交给 Host，保存后界面更新该版本。Muya 已有的富文本能力属于上游；这里的增量是 DSH 文件和编辑器之间的接线。只读预览或习惯源码编辑的人通常不需要这个步骤。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:31-40](https://github.com/Roland0511/dsh-marktext/blob/328ae10a1fd8c0a5001d2f05e5456328ed7bdf74/README.md#L31-L40)

作者说明渲染式编辑和对话用途。

<details>
<summary>查看原文（10行）</summary>

```text
## Why it feels different

- **✍️ You edit the document, not the source.** Markdown markers stay hidden; headings, lists, tables and quotes are real elements. Put the caret in a table cell and fix the cell, not a row of pipes.
- **💬 Quote straight into the chat.** Select any text, hit **Quote** in the toolbar, and a Markdown blockquote — with the file path on top — is appended to the composer draft. No retyping, no "the third bullet under section 2".
- **📄 Export a real PDF, with real text.** **PDF** in the toolbar (or `⌘P`) writes an A4 `.pdf` **next to the document** and opens it in the sidebar — no print dialog, no download prompt. Headings, paragraphs, lists, tables and code stay **selectable, searchable text** with embedded fonts; formulas, diagrams and photos are embedded as crisp images. Text is laid out at page width first, so it's a normal size instead of a sidebar-width strip.
- **📊 Diagrams and math just render.** KaTeX, Mermaid, Vega and PlantUML ship with the plugin and load on demand — offline, no CDN, no account.
- **🖼️ Images land where you expect.** `![](assets/diagram.png)` resolves against the document's own folder, so docs written in your editor look right here.
- **💾 Saving is boring, in the best way.** Autosave 2.5 s after you stop typing; `⌘S` saves immediately. A file changed on disk **reloads itself in the sidebar** — unless you have unsaved edits, in which case you get a conflict banner instead of a silent overwrite.
- **🌗 It looks like DSH.** Light and dark follow the host, and the editor never adopts a foreign theme.
- **⌨️ Your fingers already know it.** `⌘Z` / `⇧⌘Z` undo and redo, `⌘S` saves, `⌘P` exports a PDF, `⌘F` finds — nothing to relearn.
```

</details>

**依据 2 · 源码核查**：[lib/client.js:611-624](https://github.com/Roland0511/dsh-marktext/blob/328ae10a1fd8c0a5001d2f05e5456328ed7bdf74/lib/client.js#L611-L624)

侧栏标签依赖及实际注册。

<details>
<summary>查看原文（14行）</summary>

```text
      const register = () => guard('tab type registration', () => {
        const tabs = get('sidebarRightTabs')
        if (!tabs || typeof tabs.register !== 'function') {
          services.log.warn?.('dsh-marktext: sidebarRightTabs 不可用，未注册标签类型')
          return
        }
        ctx.effect(() => tabs.register(buildTabDefinition()), 'dsh-marktext: tab type')
        diag.typeRegistered = true
        diag.sidebarRightTabs = true
        services.reportDiag?.()
      })

      if (get('sidebarRightTabs')) register()
      else if (typeof ctx.inject === 'function') guard('service injection', () => ctx.inject(['sidebarRightTabs'], register))
```

</details>

**依据 3 · 源码核查**：[src/renderer/main.js:451-464](https://github.com/Roland0511/dsh-marktext/blob/328ae10a1fd8c0a5001d2f05e5456328ed7bdf74/src/renderer/main.js#L451-L464)

将 Muya 内容序列化成 Markdown 带版本发送。

<details>
<summary>查看原文（14行）</summary>

```text
function requestSave() {
  if (!state.muya || state.saving) return
  let markdown
  try {
    state.muya.flush?.()
    markdown = state.muya.getMarkdown()
  } catch {
    markdown = undefined
  }
  if (typeof markdown !== 'string') return
  state.saving = true
  setStatus('保存中…')
  post('save', { text: markdown, baseVersion: state.version })
}
```

</details>

**依据 4 · 源码核查**：[lib/client.js:432-449](https://github.com/Roland0511/dsh-marktext/blob/328ae10a1fd8c0a5001d2f05e5456328ed7bdf74/lib/client.js#L432-L449)

客户端转交文件、内容和版本，分开处理成功和错误。

<details>
<summary>查看原文（18行）</summary>

```text
            case 'save': {
              const doc = docRef.current
              if (!doc) break
              try {
                const result = await api('save', {
                  path: doc.path,
                  ...(doc.cwd ? { cwd: doc.cwd } : {}),
                  text: String(content.text ?? ''),
                  baseVersion: String(content.baseVersion ?? doc.version ?? ''),
                })
                if (result?.ok === true) {
                  docRef.current = { ...doc, version: result.value.version }
                  postDown('saved', { version: result.value.version })
                } else {
                  postDown('save-error', result?.error ?? { code: 'UNKNOWN', message: 'save failed' })
                }
              } catch (cause) {
                postDown('save-error', { code: 'NETWORK', message: String(cause?.message ?? cause) })
```

</details>

**依据 5 · 源码核查**：[lib/index.js:526-535](https://github.com/Roland0511/dsh-marktext/blob/328ae10a1fd8c0a5001d2f05e5456328ed7bdf74/lib/index.js#L526-L535)

宿主登记实际路由。

<details>
<summary>查看原文（10行）</summary>

```text
export function apply(ctx) {
  const log = ctx.logger ?? console
  ctx.effect(() => {
    const host = createHost({ fs: ctx.fs, log, rootDir: PLUGIN_ROOT })
    const dispose = ctx.webServer.register({ kind: 'prefix', path: ROUTE_PREFIX, handler: host.handle })
    log.info?.('dsh-marktext: routes mounted on %s', ROUTE_PREFIX)
    return () => {
      host.close()
      try {
        dispose?.()
```

</details>

#### 缺口

- 发布包渲染资源与固定渲染源码的运行对应关系未实测。
  **影响**：不能确认面板兼容或常用 Markdown 写回保真。
  **进一步探讨**：在隔离工作区用表格、代码块、链接回读 Markdown。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 当 Markdown 被其他编辑器改变，版本检查和恢复有何边界？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

正常保存要求初读版本，并向 Host 文件服务提交带版本的替换。外部改动检测是页面轮询，页面隐藏或保存中会跳过；本地有未保存内容时显示冲突，旧版本错误则提供重新读取。用户先复制未保存文本再重载，重载不是合并。静态防御性核查表明，另一路径的文件授权与写入事务无法由主路径的版本检查保证。对此固定版本建议先观察；应统一保存走宿主授权与条件写接口，并为未同步内容提供副本出口。这里未尝试触发拒绝或建立复现。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:365-383](https://github.com/Roland0511/dsh-marktext/blob/328ae10a1fd8c0a5001d2f05e5456328ed7bdf74/lib/index.js#L365-L383)

主保存路径要求基线版本并使用受控条件写。

<details>
<summary>查看原文（19行）</summary>

```text
  async function apiSave(payload) {
    const { target, error } = await resolveTarget(payload)
    if (error) return { ok: false, error }
    const text = typeof payload?.text === 'string' ? payload.text : null
    const baseVersion = typeof payload?.baseVersion === 'string' ? payload.baseVersion : ''
    if (text === null) return { ok: false, error: { code: 'BAD_REQUEST', message: 'text is required' } }
    if (!baseVersion) {
      return {
        ok: false,
        error: { code: 'BAD_REQUEST', message: 'baseVersion is required — refusing to overwrite without a version guard' },
      }
    }
    try {
      const result = await fs.writeText(target, text, { kind: 'replaceIfVersion', version: baseVersion })
      return {
        ok: true,
        value: {
          version: String(result?.version ?? ''),
          displayPath: target.displayPath,
```

</details>

**依据 2 · 源码核查**：[lib/index.js:395-398](https://github.com/Roland0511/dsh-marktext/blob/328ae10a1fd8c0a5001d2f05e5456328ed7bdf74/lib/index.js#L395-L398)

保存结果单独标记替代写入，需维护者统一授权和条件写。

```text
              version: String(result.version ?? ''),
              displayPath: result.displayPath ?? target.displayPath,
              size: Buffer.byteLength(text, 'utf8'),
              nativeFallback: true,
```

**依据 3 · 源码核查**：[src/renderer/main.js:250-265](https://github.com/Roland0511/dsh-marktext/blob/328ae10a1fd8c0a5001d2f05e5456328ed7bdf74/src/renderer/main.js#L250-L265)

轮询有状态和可见性前提。

<details>
<summary>查看原文（16行）</summary>

```text
  if (!state.booted || !state.path || state.saving || state.reloading || state.watching) return
  if (typeof document.visibilityState === 'string' && document.visibilityState === 'hidden') return
  state.watching = true
  const labels = STATUS_TEXT[state.locale]
  try {
    const result = await api('stat', watchPayload())
    if (!result || result.ok !== true) return
    // 请求在飞的时候可能刚触发了保存/另一轮重载：这一轮结果已经过时，丢掉。
    if (state.saving || state.reloading) return
    const value = result.value || {}
    const action = classifyExternalChange({
      version: value.version,
      currentVersion: state.version,
      dirty: state.dirty,
      missing: value.missing === true,
    })
```

</details>

**依据 4 · 源码核查**：[src/renderer/main.js:282-284](https://github.com/Roland0511/dsh-marktext/blob/328ae10a1fd8c0a5001d2f05e5456328ed7bdf74/src/renderer/main.js#L282-L284)

冲突分支保留提示。

```text
    if (action === 'conflict') {
      if (!state.externalPending) markExternalConflict()
      return
```

**依据 5 · 源码核查**：[src/renderer/main.js:504-520](https://github.com/Roland0511/dsh-marktext/blob/328ae10a1fd8c0a5001d2f05e5456328ed7bdf74/src/renderer/main.js#L504-L520)

成功清除未保存提示，拒绝时提示重新加载。

<details>
<summary>查看原文（17行）</summary>

```text
    case 'saved':
      state.version = content.version || state.version
      state.saving = false
      state.externalPending = false
      state.missingShown = false
      hideBanner()
      markDirty(false)
      setStatus('已保存', 'ok')
      break
    case 'save-error':
      state.saving = false
      if (content.code === 'FS_STALE_VERSION') {
        setStatus(STATUS_TEXT[state.locale].saveFailed, 'error')
        showBanner(STATUS_TEXT[state.locale].externalUnloadable, () => void reloadFromDisk())
      } else {
        setStatus(content.message || '保存失败', 'error')
      }
```

</details>

#### 缺口

- 未经同版本授权策略与编辑竞态验收。
  **影响**：不能把自动保存当作正式文件的可靠恢复措施。
  **进一步探讨**：维护者先审阅并移除替代写入或统一接入同一授权与版本事务，之后验收提示及原始文件不变。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 合成副本可怎样检验浏览、编辑和导出的净收益？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

该编辑器还把 PDF 输出作为独立操作：渲染器根据当前内容生成 PDF，交给 Host 保存，Host 返回产物路径。因此成功导出只证明生成了一个工件，不代表已保存 Markdown 或校验过数学图表。正式采用应待保存权限与恢复明确后，再以合成文档对照外部编辑器。衡量从打开、修改表格及检查链接到源码回读的人工时间、差异与 PDF 审阅成本。可验证在冲突出现在界面时增加显式保存当前编辑缓冲区副本，较重新读取单按钮减少未保存内容丢失；如果恢复率不改善或产生误发布的草稿副本，假设不成立。

#### 证据与依据

**依据 1 · 源码核查**：[src/renderer/main.js:348-369](https://github.com/Roland0511/dsh-marktext/blob/328ae10a1fd8c0a5001d2f05e5456328ed7bdf74/src/renderer/main.js#L348-L369)

PDF 根据当前渲染内容单独生成并传递。

<details>
<summary>查看原文（22行）</summary>

```text
async function exportDocument() {
  if (exporting) return
  const label = STATUS_TEXT[state.locale]
  exporting = true
  el.pdf.disabled = true
  setStatus(label.exporting)
  try {
    const { exportPdf } = await import('./pdf.js')
    const base = (state.displayPath.split('/').pop() || 'document').replace(/\.[^.]+$/, '')
    // 把 markdown 一起交给导出器：它用这份长度判断编辑器是否已经渲染完。
    let markdown
    try {
      markdown = state.muya?.getMarkdown?.()
    } catch {
      markdown = undefined
    }
    const result = await exportPdf({ name: base, markdown })
    // 不能走浏览器下载：Electron 会把 blob: 当成「打开」。交给宿主写到文档旁边。
    post('save-pdf', { data: await blobToBase64(result.blob) })
  } catch (error) {
    console.error('[dsh-marktext] PDF export failed', error)
    setStatus(label.exportFailed, 'error')
```

</details>

**依据 2 · 源码核查**：[lib/index.js:431-450](https://github.com/Roland0511/dsh-marktext/blob/328ae10a1fd8c0a5001d2f05e5456328ed7bdf74/lib/index.js#L431-L450)

宿主寻找目标路径并单独写入 PDF 文件。

<details>
<summary>查看原文（20行）</summary>

```text
    const source = target.displayPath
    const folder = dirname(source)
    const stem = source.slice(folder.length + 1).replace(/\.[^.]+$/, '') || 'document'

    let saved = join(folder, `${stem}.pdf`)
    for (let attempt = 1; attempt < 100; attempt += 1) {
      try {
        await fsStat(saved)
      } catch {
        break
      }
      saved = join(folder, `${stem}-${attempt}.pdf`)
    }

    try {
      await fsWriteFile(saved, buffer)
    } catch (cause) {
      return { ok: false, error: { code: cause?.code ?? 'FS_WRITE_FAILED', message: String(cause?.message ?? cause) } }
    }
    return { ok: true, value: { path: saved, size: buffer.length } }
```

</details>

**依据 3 · 源码核查**：[src/renderer/main.js:513-520](https://github.com/Roland0511/dsh-marktext/blob/328ae10a1fd8c0a5001d2f05e5456328ed7bdf74/src/renderer/main.js#L513-L520)

保存失败提供重载提示，未在该操作自动生成草稿备份。

```text
    case 'save-error':
      state.saving = false
      if (content.code === 'FS_STALE_VERSION') {
        setStatus(STATUS_TEXT[state.locale].saveFailed, 'error')
        showBanner(STATUS_TEXT[state.locale].externalUnloadable, () => void reloadFromDisk())
      } else {
        setStatus(content.message || '保存失败', 'error')
      }
```

#### 缺口

- 未量化两种编辑方式的人工复核时间和样式往返质量。
  **影响**：无法把减少界面切换视为节约总时间。
  **进一步探讨**：使用重复的合成文档并按相同验收清单计时。

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
