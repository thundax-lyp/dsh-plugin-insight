# DSH Stickers

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[1703f09](https://github.com/william-jin-cmu/dsh-stickers/tree/1703f09915db1058b6031b31e52fd404560e0a78)

<!-- BEGIN META -->
[![GitHub ★ 25](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=25&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/william-jin-cmu/dsh-stickers)
<!-- END META -->

> **功能**：在 DSH 会话给用户和模型添加表情工具与卡片。

> **亮点**：[Q01](#research-q01) 会话内加入适配模型和用户的表情。

> **主要限制**：[Q02](#research-q02) 如何避免把表情误认为真实任务状态？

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
  - [Q01 · 会话内表情可以做什么？](#detail-section-11)
  - [Q02 · 表情、提示词和资产有哪些边界？](#detail-section-12)
  - [Q03 · 适合哪些用户，如何退出？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 私人聊天中表达语气。

纯文字反应或手动附件。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 会话反应 | 表达语气 | 不能证明任务状态 |
| 贴纸资产 | 卡片展示 | 依赖宿主和素材 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 命令、工具、Web 槽位 | 是 | 送出并渲染表情 | 回文字 |
| 本包素材 | 是 | 显示贴纸 | 界面状态待核对 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 观察 | 测试者在会话发一条反应 | 正文仍完整 |
| 退出 | 停用检查旧消息 | 回文本 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 采用 | 本机静态素材 | 试发送及宿主兼容 | 运行未验 |
| 退出 | 旧会话仍可能留卡片 | 核回放 | 素材持续可用未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 表达 | 原生卡片 | 实际喜好 |
| 兼容 | 用户和模型入口 | 长期回放 |

> **思考**：[Q02](#research-q02) 如何避免把表情误认为真实任务状态？

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 会话内加入适配模型和用户的表情。

工具、命令、资产及客户端独立装配。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 如何避免把表情误认为真实任务状态？

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 私人对话可观察。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码核查，实际使用与回放未验。

- 已检查：作者 README、包清单、源码路径 README.md、package.json、src/client/StickerPicker.tsx、src/client/index.ts、src/index.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根插件的会话反应。
- 下一步：仅固定源码。

**分析版本**

- **仓库**：[william-jin-cmu/dsh-stickers](https://github.com/william-jin-cmu/dsh-stickers)
- **版本号**：0.1.0（[固定提交 1703f09](https://github.com/william-jin-cmu/dsh-stickers/tree/1703f09915db1058b6031b31e52fd404560e0a78)）
- **版本日期**：2026-08-13（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 个人聊天的轻量表达更方便。

仅固定源码。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 3 | 834 | 814 | 38 | — |
| .md | source | 3 | 159 | — | — | 2354 |
| .mjs | source | 4 | 244 | 211 | 2 | — |
| .ts | source | 7 | 360 | 303 | 29 | — |
| .tsx | source | 2 | 67 | 58 | 2 | — |
| .ts | test | 1 | 39 | 33 | 0 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/william-jin-cmu/dsh-stickers/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/william-jin-cmu/dsh-stickers/issues?q=is%3Aissue+created%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z) [![近30天关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/william-jin-cmu/dsh-stickers/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：首次研究固定 1703f09915db1058b6031b31e52fd404560e0a78，核人和模型反应、素材、引导与退出。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 会话内表情可以做什么？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

用户在当前会话从公开目录挑图，提交宿主命令。模型可主动通过专用工具发反应；两条路径覆盖的目录不同，客户端提供相关卡片和输入槽。相较手工贴通用图片，它能保留会话卡片及角色视觉，但只适合表达语气。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:49-78](https://github.com/william-jin-cmu/dsh-stickers/blob/1703f09915db1058b6031b31e52fd404560e0a78/src/index.ts#L49-L78)

模型工具、人类命令与模型指导分别登记

<details>
<summary>查看原文（30行）</summary>

```text
    execute: async ({ id, variant }, exec) => {
      const requested = variant === undefined ? 'blue' : String(variant)
      if (!isStickerVariant(requested)) throw new Error(`未知的表情角色：${requested}`)
      return send(String(id), exec.agent, true, requested)
    },
  })), 'dsh-stickers: agent tool')

  ctx.effect(() => ctx.commands.register({
    name: 'sticker',
    description: '发送一个 DSH 表情（/sticker <id> [black]）',
    input: { hint: `<${PUBLIC_STICKERS.map(sticker => sticker.id).join('|')}> [black]` },
    handler: async ({ rawInput }) => {
      const [id = '', requested = 'blue'] = rawInput.trim().split(/\s+/u)
      if (!isStickerVariant(requested)) {
        return { kind: 'error' as const, text: `未知的表情角色：${requested}` }
      }
      try {
        const result = await send(id, undefined, false, requested)
        return { kind: 'success' as const, text: `🐋 ${result.text}` }
      } catch (error) {
        return { kind: 'error' as const, text: error instanceof Error ? error.message : String(error) }
      }
    },
  }), 'dsh-stickers: slash command')

  ctx.effect(() => ctx.systemPrompt.section({
    name: 'dsh-stickers:guidance',
    order: 175,
    text: `You can send reaction stickers with send_sticker. Use at most one per turn, only when it naturally adds tone, and never instead of a substantive answer. Every sticker has two character variants: blue (default) and black; pass variant: 'black' to match the user's current choice if they switched. Available stickers:\n${STICKERS.map(sticker => `- ${sticker.id}: ${sticker.text}`).join('\n')}`,
  }), 'dsh-stickers: guidance')
```

</details>

**依据 2 · 源码核查**：[src/client/index.ts:16-27](https://github.com/william-jin-cmu/dsh-stickers/blob/1703f09915db1058b6031b31e52fd404560e0a78/src/client/index.ts#L16-L27)

注册工具卡、命令卡与选择器

<details>
<summary>查看原文（12行）</summary>

```text
export function apply(ctx: ClientContext): void {
  ctx.effect(() => ctx.locale.register('stickers', { zh, en }), 'dsh-stickers: dictionaries')
  ctx.slots.inject('tool.call.toolview', () => ctx.slots.register(
    { name: 'tool.call.toolview', key: 'send_sticker', locale: 'stickers' }, StickerToolCard,
  ))
  ctx.slots.inject('conversation.chat.commandview', () => ctx.slots.register(
    { name: 'conversation.chat.commandview', key: 'sticker', locale: 'stickers' }, StickerCommandCard,
  ))
  ctx.slots.inject('conversation.input.right', () => ctx.slots.register(
    { name: 'conversation.input.right', id: 'stickers', order: 30, locale: 'stickers' }, StickerPicker,
  ))
}
```

</details>

**依据 3 · 源码核查**：[src/client/StickerPicker.tsx:8-27](https://github.com/william-jin-cmu/dsh-stickers/blob/1703f09915db1058b6031b31e52fd404560e0a78/src/client/StickerPicker.tsx#L8-L27)

选择器提交宿主输入，展示公开目录

<details>
<summary>查看原文（20行）</summary>

```text
export function StickerPicker({ inputActions, t }: Props) {
  const [open, setOpen] = useState(false)
  const [variant, setVariant] = useState<StickerVariant>('blue')
  const send = (id: string): void => {
    inputActions.setDraft(variant === 'blue' ? `/sticker ${id}` : `/sticker ${id} ${variant}`)
    inputActions.submit()
    setOpen(false)
  }
  return <div className={css.root}>
    <button type="button" className={css.trigger} aria-label={t('picker.open')} onClick={() => setOpen(value => !value)}>{variant === 'blue' ? '🐋' : '🐳'}</button>
    {open && <div className={css.popover} role="dialog" aria-label={t('picker.title')}>
      <header>
        <strong>{t('picker.title')}</strong>
        <div className={css.variants} role="radiogroup" aria-label={t('picker.variant')}>
          <button type="button" role="radio" aria-checked={variant === 'blue'} className={variant === 'blue' ? css.active : ''} onClick={() => setVariant('blue')}>{t('picker.variant.blue')}</button>
          <button type="button" role="radio" aria-checked={variant === 'black'} className={variant === 'black' ? css.active : ''} onClick={() => setVariant('black')}>{t('picker.variant.black')}</button>
        </div>
        <button type="button" onClick={() => setOpen(false)} aria-label={t('picker.close')}>×</button>
      </header>
      <div className={css.grid}>{PUBLIC_STICKERS.map(sticker => <button key={sticker.id} type="button" onClick={() => send(sticker.id)} aria-label={sticker.text}><img src={stickerAssetUrl(sticker.file, variant)} alt="" /><span>{sticker.text}</span></button>)}</div>
```

</details>

**依据 4 · 源码核查**：[src/index.ts:16-21](https://github.com/william-jin-cmu/dsh-stickers/blob/1703f09915db1058b6031b31e52fd404560e0a78/src/index.ts#L16-L21)

人类和模型使用的目录范围

```text
async function send(id: string, agent: Agent | undefined, allowHidden: boolean, variant: StickerVariant = 'blue') {
  const sticker = allowHidden ? stickerById(id) : publicStickerById(id)
  if (sticker === undefined) {
    throw new Error(`表情不存在或不可由用户发送：${id}`)
  }
  return { ok: true, id: sticker.id, text: sticker.text, variant, image: `${API_ROOT}/${stickerVariantFile(sticker.file, variant)}`, sender: agent === undefined ? 'user' : 'agent' }
```

#### 缺口

- 无用户任务效果
  **影响**：不能以娱乐体验推断沟通提效
  **进一步探讨**：与纯文本反应对照少量会话

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 表情、提示词和资产有哪些边界？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

模型提示设每轮最多一张并要求不替代回答，这属于提示性指导。表情内容可能使用状态措辞，但发送只核素材目录，不能据图判断测试通过或会话恢复。仅供模型发送的素材属于产品可见范围，资产依宿主提供并可由浏览器缓存。作者披露多来源设计，外部再发布需独立核实素材授权。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:49-78](https://github.com/william-jin-cmu/dsh-stickers/blob/1703f09915db1058b6031b31e52fd404560e0a78/src/index.ts#L49-L78)

模型工具、人类命令与模型指导分别登记

<details>
<summary>查看原文（30行）</summary>

```text
    execute: async ({ id, variant }, exec) => {
      const requested = variant === undefined ? 'blue' : String(variant)
      if (!isStickerVariant(requested)) throw new Error(`未知的表情角色：${requested}`)
      return send(String(id), exec.agent, true, requested)
    },
  })), 'dsh-stickers: agent tool')

  ctx.effect(() => ctx.commands.register({
    name: 'sticker',
    description: '发送一个 DSH 表情（/sticker <id> [black]）',
    input: { hint: `<${PUBLIC_STICKERS.map(sticker => sticker.id).join('|')}> [black]` },
    handler: async ({ rawInput }) => {
      const [id = '', requested = 'blue'] = rawInput.trim().split(/\s+/u)
      if (!isStickerVariant(requested)) {
        return { kind: 'error' as const, text: `未知的表情角色：${requested}` }
      }
      try {
        const result = await send(id, undefined, false, requested)
        return { kind: 'success' as const, text: `🐋 ${result.text}` }
      } catch (error) {
        return { kind: 'error' as const, text: error instanceof Error ? error.message : String(error) }
      }
    },
  }), 'dsh-stickers: slash command')

  ctx.effect(() => ctx.systemPrompt.section({
    name: 'dsh-stickers:guidance',
    order: 175,
    text: `You can send reaction stickers with send_sticker. Use at most one per turn, only when it naturally adds tone, and never instead of a substantive answer. Every sticker has two character variants: blue (default) and black; pass variant: 'black' to match the user's current choice if they switched. Available stickers:\n${STICKERS.map(sticker => `- ${sticker.id}: ${sticker.text}`).join('\n')}`,
  }), 'dsh-stickers: guidance')
```

</details>

**依据 2 · 源码核查**：[src/client/StickerPicker.tsx:8-27](https://github.com/william-jin-cmu/dsh-stickers/blob/1703f09915db1058b6031b31e52fd404560e0a78/src/client/StickerPicker.tsx#L8-L27)

选择器提交宿主输入，展示公开目录

<details>
<summary>查看原文（20行）</summary>

```text
export function StickerPicker({ inputActions, t }: Props) {
  const [open, setOpen] = useState(false)
  const [variant, setVariant] = useState<StickerVariant>('blue')
  const send = (id: string): void => {
    inputActions.setDraft(variant === 'blue' ? `/sticker ${id}` : `/sticker ${id} ${variant}`)
    inputActions.submit()
    setOpen(false)
  }
  return <div className={css.root}>
    <button type="button" className={css.trigger} aria-label={t('picker.open')} onClick={() => setOpen(value => !value)}>{variant === 'blue' ? '🐋' : '🐳'}</button>
    {open && <div className={css.popover} role="dialog" aria-label={t('picker.title')}>
      <header>
        <strong>{t('picker.title')}</strong>
        <div className={css.variants} role="radiogroup" aria-label={t('picker.variant')}>
          <button type="button" role="radio" aria-checked={variant === 'blue'} className={variant === 'blue' ? css.active : ''} onClick={() => setVariant('blue')}>{t('picker.variant.blue')}</button>
          <button type="button" role="radio" aria-checked={variant === 'black'} className={variant === 'black' ? css.active : ''} onClick={() => setVariant('black')}>{t('picker.variant.black')}</button>
        </div>
        <button type="button" onClick={() => setOpen(false)} aria-label={t('picker.close')}>×</button>
      </header>
      <div className={css.grid}>{PUBLIC_STICKERS.map(sticker => <button key={sticker.id} type="button" onClick={() => send(sticker.id)} aria-label={sticker.text}><img src={stickerAssetUrl(sticker.file, variant)} alt="" /><span>{sticker.text}</span></button>)}</div>
```

</details>

**依据 3 · 源码核查**：[src/index.ts:16-21](https://github.com/william-jin-cmu/dsh-stickers/blob/1703f09915db1058b6031b31e52fd404560e0a78/src/index.ts#L16-L21)

人类和模型使用的目录范围

```text
async function send(id: string, agent: Agent | undefined, allowHidden: boolean, variant: StickerVariant = 'blue') {
  const sticker = allowHidden ? stickerById(id) : publicStickerById(id)
  if (sticker === undefined) {
    throw new Error(`表情不存在或不可由用户发送：${id}`)
  }
  return { ok: true, id: sticker.id, text: sticker.text, variant, image: `${API_ROOT}/${stickerVariantFile(sticker.file, variant)}`, sender: agent === undefined ? 'user' : 'agent' }
```

**依据 4 · 源码核查**：[src/index.ts:80-97](https://github.com/william-jin-cmu/dsh-stickers/blob/1703f09915db1058b6031b31e52fd404560e0a78/src/index.ts#L80-L97)

宿主资产服务与浏览器缓存

<details>
<summary>查看原文（18行）</summary>

```text
  ctx.inject(['webServer'], (scope: Context) => {
    scope.effect(() => scope.webServer.register({
      kind: 'prefix',
      path: API_ROOT,
      handler: (request, response) => {
        const pathname = new URL(request.url ?? '/', 'http://localhost').pathname
        const relative = decodeURIComponent(pathname.slice(API_ROOT.length + 1))
        const variantDirectory = relative.startsWith('black/') ? 'black' : undefined
        const file = basename(variantDirectory === undefined ? relative : relative.slice('black/'.length))
        const path = variantDirectory === undefined ? join(stickerRoot, file) : join(stickerRoot, variantDirectory, file)
        if (extname(file) !== '.png' || stickerById(file.replace(/^\d+-|\.png$/gu, '')) === undefined) {
          response.writeHead(404); response.end('not found'); return
        }
        response.writeHead(200, { 'content-type': 'image/png', 'cache-control': 'public, max-age=86400' })
        createReadStream(path).pipe(response)
      },
    }), 'dsh-stickers: image route')
  })
```

</details>

**依据 5 · 源码核查**：[README.md:92-97](https://github.com/william-jin-cmu/dsh-stickers/blob/1703f09915db1058b6031b31e52fd404560e0a78/README.md#L92-L97)

作者说明图源与社区文案背景

```text
## 表情包来源

这套表情包一部分沿用 DeepSeek Harness 官方贴纸；另一部分创意和文案来自「【官方】DSH 内测群」里群友反馈的真实 DSH 使用问题，例如热更新后进程退出、Session 无法打开、浏览器在长会话中掉队，以及 Subagent 集体中断等。群聊中的相关问题与社区反馈由私有仓库 [`dsh-external/group-chat-diary`](https://github.com/dsh-external/group-chat-diary) 归档；为保护群成员信息，该仓库仅限获得授权的 `dsh-external` 组织成员查看。

`assets/stickers/` 存放用于 WebUI 的透明 PNG，`assets/stickers/black/` 是黑鲸娘角色的同名变体。新增表情时同时更新 `src/shared/catalog.ts` 即可，WebUI 用户选择器、用户命令和 Agent tool 会共享同一条定义。

```

#### 缺口

- 无真实素材兼容与授权验收
  **影响**：会话分享后显示或可再用范围未知
  **进一步探讨**：用测试会话核纯文字、表情可见和许可

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 适合哪些用户，如何退出？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断、新假设与验证

#### 完整回答

想给个人 DSH Web 日常聊天加反应的人可观察小样。相较手工图片，原生输入选择器及卡片给双方统一的轻量表达。出现表情挤占内容、误认为真实状态或旧会话图片失效时停用并回纯文本；私有包声明和素材发布边界需另查。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:2-15](https://github.com/william-jin-cmu/dsh-stickers/blob/1703f09915db1058b6031b31e52fd404560e0a78/package.json#L2-L15)

私有根包和真实双端出口

<details>
<summary>查看原文（14行）</summary>

```text
  "name": "@dsh-external/dsh-stickers",
  "version": "0.1.0",
  "private": true,
  "type": "module",
  "description": "人类 cannot live without 表情包：让 DSH 和用户在 WebUI 里发表情",
  "main": "lib/index.js",
  "exports": {
    ".": "./lib/index.js",
    "./invariant": "./lib/invariant.js",
    "./client": "./lib/client.js",
    "./package.json": "./package.json"
  },
  "files": ["assets/stickers", "docs/screenshots/webui-real-conversation-v2.png", "docs/sticker-thumbnails-v2", "lib", "cordis.patch.yml", "README.md"],
  "engines": { "node": "^22.19.0 || >=24.0.0" },
```

</details>

**依据 2 · 源码核查**：[src/client/index.ts:16-27](https://github.com/william-jin-cmu/dsh-stickers/blob/1703f09915db1058b6031b31e52fd404560e0a78/src/client/index.ts#L16-L27)

注册工具卡、命令卡与选择器

<details>
<summary>查看原文（12行）</summary>

```text
export function apply(ctx: ClientContext): void {
  ctx.effect(() => ctx.locale.register('stickers', { zh, en }), 'dsh-stickers: dictionaries')
  ctx.slots.inject('tool.call.toolview', () => ctx.slots.register(
    { name: 'tool.call.toolview', key: 'send_sticker', locale: 'stickers' }, StickerToolCard,
  ))
  ctx.slots.inject('conversation.chat.commandview', () => ctx.slots.register(
    { name: 'conversation.chat.commandview', key: 'sticker', locale: 'stickers' }, StickerCommandCard,
  ))
  ctx.slots.inject('conversation.input.right', () => ctx.slots.register(
    { name: 'conversation.input.right', id: 'stickers', order: 30, locale: 'stickers' }, StickerPicker,
  ))
}
```

</details>

**依据 3 · 源码核查**：[src/client/StickerPicker.tsx:8-27](https://github.com/william-jin-cmu/dsh-stickers/blob/1703f09915db1058b6031b31e52fd404560e0a78/src/client/StickerPicker.tsx#L8-L27)

选择器提交宿主输入，展示公开目录

<details>
<summary>查看原文（20行）</summary>

```text
export function StickerPicker({ inputActions, t }: Props) {
  const [open, setOpen] = useState(false)
  const [variant, setVariant] = useState<StickerVariant>('blue')
  const send = (id: string): void => {
    inputActions.setDraft(variant === 'blue' ? `/sticker ${id}` : `/sticker ${id} ${variant}`)
    inputActions.submit()
    setOpen(false)
  }
  return <div className={css.root}>
    <button type="button" className={css.trigger} aria-label={t('picker.open')} onClick={() => setOpen(value => !value)}>{variant === 'blue' ? '🐋' : '🐳'}</button>
    {open && <div className={css.popover} role="dialog" aria-label={t('picker.title')}>
      <header>
        <strong>{t('picker.title')}</strong>
        <div className={css.variants} role="radiogroup" aria-label={t('picker.variant')}>
          <button type="button" role="radio" aria-checked={variant === 'blue'} className={variant === 'blue' ? css.active : ''} onClick={() => setVariant('blue')}>{t('picker.variant.blue')}</button>
          <button type="button" role="radio" aria-checked={variant === 'black'} className={variant === 'black' ? css.active : ''} onClick={() => setVariant('black')}>{t('picker.variant.black')}</button>
        </div>
        <button type="button" onClick={() => setOpen(false)} aria-label={t('picker.close')}>×</button>
      </header>
      <div className={css.grid}>{PUBLIC_STICKERS.map(sticker => <button key={sticker.id} type="button" onClick={() => send(sticker.id)} aria-label={sticker.text}><img src={stickerAssetUrl(sticker.file, variant)} alt="" /><span>{sticker.text}</span></button>)}</div>
```

</details>

**依据 4 · 源码核查**：[src/index.ts:80-97](https://github.com/william-jin-cmu/dsh-stickers/blob/1703f09915db1058b6031b31e52fd404560e0a78/src/index.ts#L80-L97)

宿主资产服务与浏览器缓存

<details>
<summary>查看原文（18行）</summary>

```text
  ctx.inject(['webServer'], (scope: Context) => {
    scope.effect(() => scope.webServer.register({
      kind: 'prefix',
      path: API_ROOT,
      handler: (request, response) => {
        const pathname = new URL(request.url ?? '/', 'http://localhost').pathname
        const relative = decodeURIComponent(pathname.slice(API_ROOT.length + 1))
        const variantDirectory = relative.startsWith('black/') ? 'black' : undefined
        const file = basename(variantDirectory === undefined ? relative : relative.slice('black/'.length))
        const path = variantDirectory === undefined ? join(stickerRoot, file) : join(stickerRoot, variantDirectory, file)
        if (extname(file) !== '.png' || stickerById(file.replace(/^\d+-|\.png$/gu, '')) === undefined) {
          response.writeHead(404); response.end('not found'); return
        }
        response.writeHead(200, { 'content-type': 'image/png', 'cache-control': 'public, max-age=86400' })
        createReadStream(path).pipe(response)
      },
    }), 'dsh-stickers: image route')
  })
```

</details>

#### 缺口

- 无宿主启停和旧会话回放记录
  **影响**：长期资产依赖与退出待确认
  **进一步探讨**：短会话中比较发送、禁用与旧卡片

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
