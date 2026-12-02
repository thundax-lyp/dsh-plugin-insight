# DSH Better Markdown

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[2241fac](https://github.com/zerob13/dsh-better-markdown/tree/2241facb67ad88632e256ca6341b831c56b9dd30)

<!-- BEGIN META -->
[![GitHub ★ 25](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=25&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zerob13/dsh-better-markdown) [![npm 30d 791](https://img.shields.io/static/v1?label=npm+30d&message=791&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-better-markdown) [![最新发布 2026-08-17](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-17&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-better-markdown)
<!-- END META -->

> **功能**：在 DSH Web 中为助手消息替换 Markdown 展示，保留部分宿主链接和文件交互。

> **亮点**：对同一批助手内容使用流式和最终态渲染，并在合适的最后节点保留宿主文件交互，见 [Q01](#research-q01)、[Q02](#research-q02)。

> **主要限制**：插件使用协议限制并转义 HTML，实际依赖的渲染器和外部图片仍要按真实 Web 环境验收，见 [Q03](#research-q03)。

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
  - [Q01 · 哪些助手内容会改显示？](#detail-section-11)
  - [Q02 · 生成中与结束的文件交互怎样变化？](#detail-section-12)
  - [Q03 · 模型输出怎样受限，哪些行为需实测？](#detail-section-13)
  - [Q04 · 怎样验收实际阅读增量和退路？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在 DSH Web 追看生成的 Markdown、代码块和文件位置，再核对最终结果。

继续使用 DSH 默认 assistant-step 渲染，等消息结束后阅读。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | 流式 Markdown | 随输出阅读代码和文本 | 只作用助手消息槽 | 
 | 链接与文件 | 打开受限制的链接及宿主已识别文件 | 文件交互限制到结束态 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | 兼容 DSH Web、会话槽和附件服务 | 基础 | 替换助手消息及使用宿主元素 | 回原生展示或需调整宿主 | 
 | Markstream、Shiki、Mermaid 和 KaTeX | 运行依赖 | 显示 Markdown 与扩展块 | 表现和体积待验 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 准备 | 选含代码和文件引用的非敏感回答 | 可同时保存默认输出作为参照 | 
 | 检查 | 观察生成中和结束时 | 最终文本不丢、文件只在适用状态点开 | 
 | 恢复 | 禁用测试插件并重新加载 | 回原宿主槽 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | 相容 Web 和独立试用 profile | 核查是否命中槽 | 实际包加载未知 | 
 | 持续 | 额外渲染依赖 | 检查代码、公式、链接 | 加载与性能未测 | 
 | 退出 | 恢复宿主默认 | 确认多插件优先级 | 实际卸载未验 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 流式版式 | 通过状态渲染和结束 | 与原生版式的差异 | 
 | 文件引用 | 会话最终节点具备引用解析 | 实际触发和冲突 | 
 | 输入策略 | 转义 HTML，协议白名单 | 第三方渲染处理及全部交互 |

> **思考**：插件使用协议限制并转义 HTML，实际依赖的渲染器和外部图片仍要按真实 Web 环境验收，见 [Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：对同一批助手内容使用流式和最终态渲染，并在合适的最后节点保留宿主文件交互，见 [Q01](#research-q01)、[Q02](#research-q02)。

按宿主槽替换特定的助手消息类型，并由宿主提供可打开的文件引用。

<a id="detail-section-5"></a>

### 1.4 主要限制

插件使用协议限制并转义 HTML，实际依赖的渲染器和外部图片仍要按真实 Web 环境验收，见 [Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

在独立 Web profile 用一段代码与附件样本。[Q04](#research-q04) 若样式回退、链接行为或结束状态不合预期则回默认渲染。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

静态核对 Web 注册、最终态及输入防御，未测宿主加载、实际速度和兼容性。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、package.json、src/client/index.ts、src/client/renderer.tsx、src/index.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：查源码组件和处理状态，未运行各依赖。
- 下一步：对比一个相同分块的合成答案在默认和替代 Web 渲染器的状态与输出。

**分析版本**

- **仓库**：[zerob13/dsh-better-markdown](https://github.com/zerob13/dsh-better-markdown)
- **版本号**：0.1.2（[固定提交 2241fac](https://github.com/zerob13/dsh-better-markdown/tree/2241facb67ad88632e256ca6341b831c56b9dd30)）
- **版本日期**：2026-08-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

让同一答案按相同块序流入默认和插件渲染器，比较中间态错跳与最终信息一致性，见 [Q04](#research-q04)。

对比一个相同分块的合成答案在默认和替代 Web 渲染器的状态与输出。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 2 | 412 | — | — | 2636 |
| .ts | source | 5 | 211 | 186 | 11 | — |
| .tsx | source | 1 | 334 | 301 | 17 | — |
| .tsx | test | 1 | 132 | 122 | 3 | — |

</details>

**活跃度**

[![Issue 未关闭 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=3&color=737b86&logo=github)](https://github.com/zerob13/dsh-better-markdown/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/zerob13/dsh-better-markdown/issues?q=is%3Aissue+created%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/zerob13/dsh-better-markdown/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：经常检查逐步生成的代码说明时，能否在改进显示的同时保留链接与文件交互？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 哪些助手内容会改显示？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

插件只把 BetterAssistantNodeView 投到 conversation.chat.node 的 assistant-step 槽，另外按作用域注册代码块、图片、行内代码和链接节点。它针对读助手输出的任务，用户输入、执行结果与其他槽没有同样登记。源实现提供槽优先级，真实多个客户端同时覆写时应核对。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.ts:24-40](https://github.com/zerob13/dsh-better-markdown/blob/2241facb67ad88632e256ca6341b831c56b9dd30/src/client/index.ts#L24-L40)

注册作用域组件和指定槽。

<details>
<summary>查看原文（17行）</summary>

```text
export function apply(ctx: Context): void {
  ctx.effect(() => {
    setCustomComponents(CUSTOM_COMPONENT_SCOPE, {
      code_block: DshCodeBlockNode,
      image: DshImageNode,
      inline_code: DshInlineCodeNode,
      link: DshLinkNode,
    })
    return () => { removeCustomComponents(CUSTOM_COMPONENT_SCOPE) }
  }, 'dsh-better-markdown: markstream component policy')

  ctx.slots.inject('conversation.chat.node', () => ctx.slots.register({
    name: 'conversation.chat.node',
    key: 'assistant-step',
    priority: -100,
    locale: 'conversation',
  }, BetterAssistantNodeView))
```

</details>

**依据 2 · 源码核查**：[package.json:44-55](https://github.com/zerob13/dsh-better-markdown/blob/2241facb67ad88632e256ca6341b831c56b9dd30/package.json#L44-L55)

Web 客户端注入。

<details>
<summary>查看原文（12行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "inject": [
        "@deepseek-ai/dsh-client-runtime",
        "@deepseek-ai/dsh-client-ui-conversation",
        "@deepseek-ai/dsh-client-ui-primitives",
        "@deepseek-ai/dsh-client-ui-attachment"
      ]
```

</details>

#### 缺口

- 实际宿主槽优先级未测
  **影响**：宿主可能仍用原渲染
  **进一步探讨**：在独立 profile 查看一条固定助手回复

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 生成中与结束的文件交互怎样变化？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

宿主给出 running 和 interrupted，流中启用代码流，最终态标为 final。流式时不传文件引用服务。仅当 turn 已关闭且最终节点序号匹配关停时的末尾节点，才构建文件引用上下文，因此历史片段和途中代码不会随意承接某文件。图片附件与工具块另由各自的分支处理。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/renderer.tsx:148-171](https://github.com/zerob13/dsh-better-markdown/blob/2241facb67ad88632e256ca6341b831c56b9dd30/src/client/renderer.tsx#L148-L171)

流中和结束的 Markstream 配置。

<details>
<summary>查看原文（24行）</summary>

```text
/** Markstream wrapper configured for untrusted assistant output. */
export const MarkstreamMarkdown = memo(function MarkstreamMarkdown({ text, streaming, fileMentions }: {
  text: string
  streaming: boolean
  fileMentions?: MarkdownFileMentions | undefined
}) {
  const isDark = useDshIsDark()
  const codeBlockProps = useMemo(() => ({
    fileMentions: streaming ? undefined : fileMentions,
  }), [fileMentions, streaming])
  return (
    <div className="dsh-better-markdown__markdown" data-markdown-renderer="markstream-react">
      <MarkdownRender
        content={text}
        final={!streaming}
        isDark={isDark}
        customId={CUSTOM_COMPONENT_SCOPE}
        htmlPolicy="escape"
        fade={false}
        smoothStreaming={false}
        viewportPriority={false}
        codeBlockStream={streaming}
        codeBlockProps={codeBlockProps}
      />
```

</details>

**依据 2 · 源码核查**：[src/client/renderer.tsx:250-293](https://github.com/zerob13/dsh-better-markdown/blob/2241facb67ad88632e256ca6341b831c56b9dd30/src/client/renderer.tsx#L250-L293)

图像和宿主工具块语义。

<details>
<summary>查看原文（44行）</summary>

```text
      case 'reasoning':
        rendered.push(<ReasoningRow key={index} text={block.text} running={streaming && index === last} t={t} />)
        break
      case 'image': {
        const start = index
        const group = [block]
        while (index + 1 < blocks.length) {
          const next = blocks[index + 1]
          if (next === undefined || next.kind !== 'image') break
          group.push(next)
          index += 1
        }
        rendered.push(
          <ImageGallery
            key={start}
            images={group}
            load={imageLoader}
            align="start"
            labels={{
              image: t('image.label'),
              open: t('image.openOriginal'),
              openNamed: label => t('image.openOriginalLabel', { label }),
              loading: t('image.loading'),
              loadFailed: t('image.loadFailed'),
              lightbox: {
                dialog: t('image.preview'),
                close: t('image.closePreview'),
              },
            }}
          />,
        )
        break
      }
      case 'tool-call':
        break
      default:
        rendered.push(
          <JsonBlock
            key={index}
            label={t('message.unknownBlock')}
            payload={block.block}
            truncatedLabel={total => t('json.truncated', { total })}
          />,
        )
```

</details>

**依据 3 · 源码核查**：[src/client/renderer.tsx:307-331](https://github.com/zerob13/dsh-better-markdown/blob/2241facb67ad88632e256ca6341b831c56b9dd30/src/client/renderer.tsx#L307-L331)

宿主消息状态和文件引用归属。

<details>
<summary>查看原文（25行）</summary>

```text
export const BetterAssistantNodeView = memo(function BetterAssistantNodeView({
  node, useTurnData, openFile, loadImage, fileMentions, t,
}: ChatNodeViewProps<'assistant-step'>) {
  const data = node.data
  const turn = node.location.kind === 'turn' || node.location.kind === 'step'
    ? node.location.turn
    : undefined
  const tail = useTurnData('turn-tail')
  const owner = useMemo<TurnTailOwnerProps | undefined>(() => {
    if (turn?.status !== 'closed' || data.finalNode === undefined) return undefined
    if (tail?.closing?.finalNode.seq !== data.finalNode.seq) return undefined
    return { turn, seq: data.finalNode.seq, openFile }
  }, [data.finalNode, openFile, tail, turn])
  const mentions = useMemo(
    () => owner === undefined ? undefined : fileMentions(owner),
    [fileMentions, owner],
  )
  return (
    <BetterAssistantMarkdown
      blocks={data.blocks}
      streaming={data.status === 'running'}
      interrupted={data.status === 'interrupted'}
      loadImage={loadImage}
      mentions={mentions}
      t={t}
```

</details>

#### 缺口

- 流中卡顿、版本与光标选择未测
  **影响**：仅确认渲染路径
  **进一步探讨**：比较同一块序的生成、停止和最终显示

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 模型输出怎样受限，哪些行为需实测？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

传给 MarkdownRender 的 HTML 策略为 escape。插件外链按协议限制，图片仅接受 HTTP 和 HTTPS，否则展示替代文字；图片元素要求不发送 referrer，仍可能对外发起请求。链接、图片策略和宿主文件解析是不同入口。第三方渲染依赖处理能力、宿主权限及远程内容效果须独立核查。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/renderer.tsx:28-54](https://github.com/zerob13/dsh-better-markdown/blob/2241facb67ad88632e256ca6341b831c56b9dd30/src/client/renderer.tsx#L28-L54)

链接和图片处理。

<details>
<summary>查看原文（27行）</summary>

```text
function safeLink(url: string): string | undefined {
  try {
    const protocol = new URL(url).protocol
    return protocol === 'http:' || protocol === 'https:' || protocol === 'mailto:' ? url : undefined
  } catch {
    return undefined
  }
}

function remoteImage(url: string): string | undefined {
  const safe = safeLink(url)
  return safe?.startsWith('http:') || safe?.startsWith('https:') ? safe : undefined
}

/** Preserve DSH's external-only Markdown image policy. */
export function DshImageNode({ node }: NodeComponentProps<ImageNode>) {
  const src = remoteImage(node.src)
  if (src === undefined) return <span className="dsh-better-markdown__image-alt">{node.alt}</span>
  return <img className="dsh-better-markdown__image" src={src} alt={node.alt} title={node.title ?? undefined} referrerPolicy="no-referrer" />
}

/** Preserve safe external links while leaving relative and unsafe targets inert. */
export function DshLinkNode({ node, children }: NodeComponentProps<LinkNode>) {
  const href = safeLink(node.href)
  if (href === undefined) return <>{children ?? node.text}</>
  return <a href={href} target="_blank" rel="noopener noreferrer">{children ?? node.text}</a>
}
```

</details>

**依据 2 · 源码核查**：[src/client/renderer.tsx:149-171](https://github.com/zerob13/dsh-better-markdown/blob/2241facb67ad88632e256ca6341b831c56b9dd30/src/client/renderer.tsx#L149-L171)

转义策略和渲染入口。

<details>
<summary>查看原文（23行）</summary>

```text
export const MarkstreamMarkdown = memo(function MarkstreamMarkdown({ text, streaming, fileMentions }: {
  text: string
  streaming: boolean
  fileMentions?: MarkdownFileMentions | undefined
}) {
  const isDark = useDshIsDark()
  const codeBlockProps = useMemo(() => ({
    fileMentions: streaming ? undefined : fileMentions,
  }), [fileMentions, streaming])
  return (
    <div className="dsh-better-markdown__markdown" data-markdown-renderer="markstream-react">
      <MarkdownRender
        content={text}
        final={!streaming}
        isDark={isDark}
        customId={CUSTOM_COMPONENT_SCOPE}
        htmlPolicy="escape"
        fade={false}
        smoothStreaming={false}
        viewportPriority={false}
        codeBlockStream={streaming}
        codeBlockProps={codeBlockProps}
      />
```

</details>

**依据 3 · 源码核查**：[package.json:75-83](https://github.com/zerob13/dsh-better-markdown/blob/2241facb67ad88632e256ca6341b831c56b9dd30/package.json#L75-L83)

固定依赖游标。

```text
  "license": "MIT",
  "dependencies": {
    "@shikijs/langs": "4.4.3",
    "@shikijs/themes": "4.4.3",
    "katex": "^0.18.4",
    "markstream-react": "0.0.55",
    "mermaid": "11.16.1",
    "shiki": "4.4.3",
    "stream-markdown": "0.0.16"
```

#### 缺口

- 依赖整体安全与网络行为未运行
  **影响**：不能作为宿主安全保证
  **进一步探讨**：只用本地合成无害样例核对展示策略

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样验收实际阅读增量和退路？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

用隔离 profile 回放同一无敏感代码、普通图片和文件引用，比较生成中版式跳动、最终信息和宿主点击。渲染依赖进包，源码未提供下载或计算成本实测。若没有明显可读性增益或原功能不兼容，解除测试插件并加载默认槽。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.ts:24-40](https://github.com/zerob13/dsh-better-markdown/blob/2241facb67ad88632e256ca6341b831c56b9dd30/src/client/index.ts#L24-L40)

作用域清理和槽注册。

<details>
<summary>查看原文（17行）</summary>

```text
export function apply(ctx: Context): void {
  ctx.effect(() => {
    setCustomComponents(CUSTOM_COMPONENT_SCOPE, {
      code_block: DshCodeBlockNode,
      image: DshImageNode,
      inline_code: DshInlineCodeNode,
      link: DshLinkNode,
    })
    return () => { removeCustomComponents(CUSTOM_COMPONENT_SCOPE) }
  }, 'dsh-better-markdown: markstream component policy')

  ctx.slots.inject('conversation.chat.node', () => ctx.slots.register({
    name: 'conversation.chat.node',
    key: 'assistant-step',
    priority: -100,
    locale: 'conversation',
  }, BetterAssistantNodeView))
```

</details>

**依据 2 · 源码核查**：[src/client/renderer.tsx:155-171](https://github.com/zerob13/dsh-better-markdown/blob/2241facb67ad88632e256ca6341b831c56b9dd30/src/client/renderer.tsx#L155-L171)

重点比较代码和流状态。

<details>
<summary>查看原文（17行）</summary>

```text
  const codeBlockProps = useMemo(() => ({
    fileMentions: streaming ? undefined : fileMentions,
  }), [fileMentions, streaming])
  return (
    <div className="dsh-better-markdown__markdown" data-markdown-renderer="markstream-react">
      <MarkdownRender
        content={text}
        final={!streaming}
        isDark={isDark}
        customId={CUSTOM_COMPONENT_SCOPE}
        htmlPolicy="escape"
        fade={false}
        smoothStreaming={false}
        viewportPriority={false}
        codeBlockStream={streaming}
        codeBlockProps={codeBlockProps}
      />
```

</details>

**依据 3 · 源码核查**：[package.json:44-55](https://github.com/zerob13/dsh-better-markdown/blob/2241facb67ad88632e256ca6341b831c56b9dd30/package.json#L44-L55)

宿主依赖。

<details>
<summary>查看原文（12行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "inject": [
        "@deepseek-ai/dsh-client-runtime",
        "@deepseek-ai/dsh-client-ui-conversation",
        "@deepseek-ai/dsh-client-ui-primitives",
        "@deepseek-ai/dsh-client-ui-attachment"
      ]
```

</details>

**依据 4 · 源码核查**：[package.json:75-83](https://github.com/zerob13/dsh-better-markdown/blob/2241facb67ad88632e256ca6341b831c56b9dd30/package.json#L75-L83)

渲染依赖。

```text
  "license": "MIT",
  "dependencies": {
    "@shikijs/langs": "4.4.3",
    "@shikijs/themes": "4.4.3",
    "katex": "^0.18.4",
    "markstream-react": "0.0.55",
    "mermaid": "11.16.1",
    "shiki": "4.4.3",
    "stream-markdown": "0.0.16"
```

#### 缺口

- 实际体积及运行成本未知
  **影响**：试用要有人复核原生功能
  **进一步探讨**：比较两套显示至最终状态

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
