# DSH Language Bridge

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[05870be](https://github.com/tonyzdev/dsh-language-bridge/tree/05870be361c87d865d311f4e1bcf4a492dadeef7)

<!-- BEGIN META -->
[![GitHub ★ 60](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=60&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/tonyzdev/dsh-language-bridge)
<!-- END META -->

> **功能**：给 DSH 模型指定工作语言，借助 DeepSeek 翻译用户输入和模型回答并保留原文查看。

> **亮点**：[Q01](#research-q01) 在请求之前和回复渲染中接入同一规则，同时保留原文视图。

> **主要限制**：[Q02](#research-q02) 保护段不保证整条语义，[Q03](#research-q03) 译文服务和主模型分别产生请求。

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
  - [Q01 · 模型工作语言不同，DSH 实际发出去的是什么？](#detail-section-11)
  - [Q02 · 混排代码、传输失败或者输出尚未翻完时，用户看到什么？](#detail-section-12)
  - [Q03 · 翻译请求由谁承担，启动失败如何处理？](#detail-section-13)
  - [Q04 · 哪类任务值得试，如何区分语言收益和额外负担？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：跨语言开发者用熟悉语言和配置的工作语言连续完成 DSH 任务。

手工翻译再发，或直接用已有会话语言。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 输入翻译 | 将用户文本送到工作语言 | 命中规则及账户 |
| 译文视图 | 保留原文可比较 | 需要 Web 接线 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 与实验 translator | 是 | 翻译桥 | 读原文 |
| 可用 DeepSeek 路由 | 需要翻译时 | 传送文本 | 输入保留原文 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 选语言和模型 | 核对规则 |
| 发送 | 测试混排文本 | 对照实际发出文本和译文 |
| 退出 | 停用方向开关 | 回到原语言 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 账户配置 | 核对规则 | 安装未测 |
| 持续 | 额外翻译请求 | 审查保真 | 时延和费用未知 |
| 恢复 | 重试消耗 | 看原文或停用 | 效果未实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 降低手工翻译 | 实际双向转换 | 用时与保真 |
| 失败可见 | 显示告警及原文 | 不同宿主表现 |

> **思考**：[Q02](#research-q02) 保护段不保证整条语义，[Q03](#research-q03) 译文服务和主模型分别产生请求。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 在请求之前和回复渲染中接入同一规则，同时保留原文视图。

[Q02](#research-q02) 保护片段和失败回退分开。[Q03](#research-q03) 路由按宿主解析。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 保护段不保证整条语义，[Q03](#research-q03) 译文服务和主模型分别产生请求。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先用公开合成任务核对约束，再开启自动模式。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码确认双向翻译、失败保留原文和界面切换。未验证真实模型质量。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、index.js、client.js、protect.js、README.md、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包 Host、Web、保护与翻译边界。未运行。
- 下一步：[Q04](#research-q04) 对照同模型文本、调用和任务结果。

**分析版本**

- **仓库**：[tonyzdev/dsh-language-bridge](https://github.com/tonyzdev/dsh-language-bridge)
- **版本号**：2.0.0（[固定提交 05870be](https://github.com/tonyzdev/dsh-language-bridge/tree/05870be361c87d865d311f4e1bcf4a492dadeef7)）
- **版本日期**：2026-11-05（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 同一模型对照自动和手工译文，核对语义、时间与额外用量。

[Q04](#research-q04) 对照同模型文本、调用和任务结果。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 5 | 1388 | 1184 | 123 | — |
| .md | source | 8 | 1672 | — | — | 19138 |
| .js | test | 4 | 378 | 326 | 9 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/tonyzdev/dsh-language-bridge/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/tonyzdev/dsh-language-bridge/issues?q=is%3Aissue+created%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/tonyzdev/dsh-language-bridge/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：跨语言 DSH 用户怎样核实双向译文、实际发送内容与额外模型成本？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 模型工作语言不同，DSH 实际发出去的是什么？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

跨语言使用者可以继续输入熟悉的语言，让指定模型按规则收到工作语言。原流程手动翻译，再分别回看原文和模型输出。合格结果包括实际发送文本与任务约束保留，回复能够对照原文。Host 通过 Cordis 挂载自身和宿主实验 translator。根据匹配模型和有效用户语言决定翻译，同语言配对跳过。会话按请求记录路由；在宿主允许的 pre-step 中只替换已认领的人类用户文本，非文本与别的来源沿用。用户原话随 source 存，前台可切换。模型还可能收到一条希望维持工作语言的系统规则，模型遵从未由规则强制。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:1-11](https://github.com/tonyzdev/dsh-language-bridge/blob/05870be361c87d865d311f4e1bcf4a492dadeef7/cordis.patch.yml#L1-L11)

同时挂载实验翻译器与根插件。

<details>
<summary>查看原文（11行）</summary>

```text
- insert:
    # DeepSeek Flash translation service shipped with dsh (experimental, opt-in).
    - id: language-bridge-translator
      name: '@deepseek-ai/dsh-experimental-translator'
    - id: language-bridge
      name: 'dsh-language-bridge'
      config:
        # auto picks deepseek-official (API key), then deepseek-account; or name one explicitly.
        provider: auto
        translateInput: true
        translateOutput: true
```

</details>

**依据 2 · 源码核查**：[index.js:68-101](https://github.com/tonyzdev/dsh-language-bridge/blob/05870be361c87d865d311f4e1bcf4a492dadeef7/index.js#L68-L101)

同语言略过和模型工作语言提示。

<details>
<summary>查看原文（34行）</summary>

```text
  const userLanguage = () => effectiveUserLanguage(settings.userLanguage, settings.uiLocale)
  /** Working language when this model is bridged; a no-op pair is not bridged and costs nothing. */
  function bridgeLanguage(model) {
    const language = modelLanguage(compiled, model)
    if (language === undefined) return undefined
    const user = userLanguage()
    return user !== undefined && sameLanguage(user, language) ? undefined : language
  }

  // Latest provider/model per Session from durable selection and request events.
  const routes = new Map()
  ctx.on('session/event', (session, event) => {
    if (event.type !== 'model/selection' && event.type !== 'request/context') return
    const model = event.data?.model
    if (typeof model === 'string') routes.set(session.id, { provider: event.data.provider, model })
  })
  ctx.on('session/disposed', (session) => {
    routes.delete(session.id)
  })

  function routeOfAgent(agent) {
    return routes.get(agent.id) ?? agent.session?.requestContext?.() ?? agent.options
  }

  // Newer Harness builds pass the step's model selection; 0.2.1 passes only the agent.
  ctx.systemPrompt.section({
    name: 'language-bridge:working-language',
    order: PROMPT_ORDER,
    interpolate: false,
    text: (context) => {
      const model = context.modelSelection?.model ?? (context.agent === undefined ? undefined : routeOfAgent(context.agent)?.model)
      const language = bridgeLanguage(model)
      return language === undefined ? '' : workingLanguageRule(language)
    },
```

</details>

**依据 3 · 源码核查**：[index.js:144-192](https://github.com/tonyzdev/dsh-language-bridge/blob/05870be361c87d865d311f4e1bcf4a492dadeef7/index.js#L144-L192)

输入替换、原文保存与来源筛选。

<details>
<summary>查看原文（49行）</summary>

```text
  async function translateUserMessage(sessionId, message, target, source, signal) {
    const content = []
    // Originals ride on the model-invisible message source so the GUI can show them.
    const originals = []
    const warnings = []
    for (const [index, block] of message.content.entries()) {
      if (block?.type !== 'text' || !needsTranslation(block.text, { target, source })) {
        content.push(block)
        continue
      }
      let translated
      try {
        translated = await translateText(sessionId, block.text, target, source, signal)
        if (translated === undefined || translated.trim() === '') warnings.push({ index, code: 'protected-spans-changed' })
      } catch (error) {
        if (signal.aborted) throw error
        warnings.push({ index, code: error?.code ?? 'translation-failed' })
        logger.warn?.(`language-bridge: prompt translation failed, sending the original: ${error?.message ?? error}`)
      }
      // A false positive from detection comes back unchanged: nothing to show or toggle.
      if (translated === undefined || translated.trim() === '' || translated.trim() === block.text.trim()) {
        content.push(block)
        continue
      }
      originals.push({ index, text: block.text })
      content.push({ ...block, text: translated })
    }
    if (originals.length === 0 && warnings.length === 0) return message
    return { ...message, content, source: { ...message.source, languageBridge: { version: 2, targetLanguage: target, originals, warnings } } }
  }

  ctx.on('agent/pre-step', async (payload, next) => {
    const decision = await next()
    if (!options.translateInput || decision.kind !== 'enter') return decision
    const { agent, signal } = payload
    const target = bridgeLanguage(payload.modelSelection?.model ?? routeOfAgent(agent)?.model)
    if (target === undefined) return decision
    const source = userLanguage()
    let changed = false
    const messages = []
    for (const message of decision.messages) {
      const replacement = message.role === 'user' && message.source?.kind === 'user' && Array.isArray(message.content)
        ? await translateUserMessage(agent.id, message, target, source, signal)
        : message
      if (replacement !== message) changed = true
      messages.push(replacement)
    }
    return changed ? { ...decision, messages } : decision
  })
```

</details>

**依据 4 · 源码核查**：[client.js:644-655](https://github.com/tonyzdev/dsh-language-bridge/blob/05870be361c87d865d311f4e1bcf4a492dadeef7/client.js#L644-L655)

挂载设置和原生会话渲染入口。

<details>
<summary>查看原文（12行）</summary>

```text
        ctx.slots.inject(CONFIG_SLOT, () => ctx.slots.register({
          name: CONFIG_SLOT,
          key: BUNDLE_NAME,
          locale: NS,
        }, SettingsView));
        const UserNodeView = createUserNodeView(ctx.locale.bind(NS));
        for (const key of ['user', 'steering']) {
          ctx.slots.inject(NODE_SLOT, () => ctx.slots.register({
            name: NODE_SLOT,
            key,
            locale: 'chat',
            // Lower wins; shipped renderers use 0.
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 混排代码、传输失败或者输出尚未翻完时，用户看到什么？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

翻译先将指定语法片段换成占位符。常规响应破坏占位符时按片段重试，最后恢复原始保护内容。如果输出为空、失败或内容不变，输入保留原文，失败带警告。保护规则覆盖有标记的代码块、行内代码、链接和路径。正文内未明确标记的命令、引文和混合语言可能被改写，模型是否正确理解翻译受到实际质量影响。输出由 Web 的译文视图按文本块请求，原生渲染依次替换就绪块，失败可重试或看原文；翻译后的网页内容和底层原回复不能视作同一数据。节点渲染和译文切换依赖宿主客户端。

#### 证据与依据

**依据 1 · 源码核查**：[protect.js:7-25](https://github.com/tonyzdev/dsh-language-bridge/blob/05870be361c87d865d311f4e1bcf4a492dadeef7/protect.js#L7-L25)

保护语法与占位符还原。

<details>
<summary>查看原文（19行）</summary>

````text
export const PROTECTED = /```[\s\S]*?```|`[^`\n]+`|https?:\/\/[^\s)>\]]+|@"[^"\n]+"|@[^\s,，。；;)）、！？]+/g

const CHUNK_CONCURRENCY = 3

export function mask(text) {
  const tokens = []
  const masked = text.replace(PROTECTED, (match) => {
    tokens.push(match)
    return `⟦${tokens.length - 1}⟧`
  })
  return { masked, tokens }
}

/** @returns the restored text, or undefined when a placeholder did not survive translation. */
export function unmask(translated, tokens) {
  const restored = translated.replace(/⟦\s*(\d+)\s*⟧/g, (match, index) => tokens[Number(index)] ?? match)
  for (const token of tokens) if (!restored.includes(token)) return undefined
  return restored
}
````

</details>

**依据 2 · 源码核查**：[protect.js:61-99](https://github.com/tonyzdev/dsh-language-bridge/blob/05870be361c87d865d311f4e1bcf4a492dadeef7/protect.js#L61-L99)

保护片段的回退。

<details>
<summary>查看原文（39行）</summary>

```text
async function translateAround(body, translate) {
  const parts = body.split(/(⟦\d+⟧)/)
  const translated = await Promise.all(parts.map(async (part) => {
    if (!/\p{L}/u.test(part) || /^⟦\d+⟧$/.test(part)) return part
    const [, lead, core, trail] = /^(\s*)([\s\S]*?)(\s*)$/.exec(part)
    return lead + (await translate(core)).trim() + trail
  }))
  return translated.join('')
}

/**
 * Translate one text, keeping protected spans verbatim.
 * @param options.max translator request limit in UTF-16 code units.
 * @param options.wanted whether one masked chunk needs translating.
 * @param options.translate translator call for one trimmed chunk.
 * @returns the translation, or undefined when placeholders still did not survive.
 */
export async function translateProtected(text, { max, wanted, translate }) {
  const { masked, tokens } = mask(text)
  const pieces = chunk(masked, max)
  const results = new Array(pieces.length)
  let next = 0
  const worker = async () => {
    while (next < pieces.length) {
      const index = next++
      const piece = pieces[index]
      // Leading/trailing whitespace is restored locally so Markdown structure survives.
      const [, lead, body, trail] = /^(\s*)([\s\S]*?)(\s*)$/.exec(piece)
      if (!wanted(body)) {
        results[index] = piece
        continue
      }
      const translated = (await translate(body)).trim()
      results[index] = lead + (keepsPlaceholders(body, translated) ? translated : await translateAround(body, translate)) + trail
    }
  }
  await Promise.all(Array.from({ length: Math.min(CHUNK_CONCURRENCY, pieces.length) }, worker))
  return unmask(results.join(''), tokens)
}
```

</details>

**依据 3 · 源码核查**：[index.js:149-172](https://github.com/tonyzdev/dsh-language-bridge/blob/05870be361c87d865d311f4e1bcf4a492dadeef7/index.js#L149-L172)

失败原文和警告。

<details>
<summary>查看原文（24行）</summary>

```text
    for (const [index, block] of message.content.entries()) {
      if (block?.type !== 'text' || !needsTranslation(block.text, { target, source })) {
        content.push(block)
        continue
      }
      let translated
      try {
        translated = await translateText(sessionId, block.text, target, source, signal)
        if (translated === undefined || translated.trim() === '') warnings.push({ index, code: 'protected-spans-changed' })
      } catch (error) {
        if (signal.aborted) throw error
        warnings.push({ index, code: error?.code ?? 'translation-failed' })
        logger.warn?.(`language-bridge: prompt translation failed, sending the original: ${error?.message ?? error}`)
      }
      // A false positive from detection comes back unchanged: nothing to show or toggle.
      if (translated === undefined || translated.trim() === '' || translated.trim() === block.text.trim()) {
        content.push(block)
        continue
      }
      originals.push({ index, text: block.text })
      content.push({ ...block, text: translated })
    }
    if (originals.length === 0 && warnings.length === 0) return message
    return { ...message, content, source: { ...message.source, languageBridge: { version: 2, targetLanguage: target, originals, warnings } } }
```

</details>

**依据 4 · 源码核查**：[client.js:231-246](https://github.com/tonyzdev/dsh-language-bridge/blob/05870be361c87d865d311f4e1bcf4a492dadeef7/client.js#L231-L246)

客户端按块使用已就绪译文。

<details>
<summary>查看原文（16行）</summary>

```text
          if (!active || view !== 'translated') return;
          for (const block of data.blocks) if (isText(block)) ensure(sessionId, block.text, models);
        }, [active, view, sessionId, data.blocks, modelsKey, language]);

        const shown = React.useMemo(() => {
          if (view !== 'translated') return node;
          let changed = false;
          const replaced = data.blocks.map((block) => {
            if (!isText(block)) return block;
            const cached = blocks.get(blockKey(sessionId, block.text));
            if (cached === undefined || cached.status !== 'ready') return block;
            changed = true;
            return { ...block, text: cached.text };
          });
          return changed ? { ...node, data: { ...data, blocks: replaced } } : node;
        }, [node, view, sessionId, tick]);
```

</details>

**依据 5 · 源码核查**：[client.js:285-312](https://github.com/tonyzdev/dsh-language-bridge/blob/05870be361c87d865d311f4e1bcf4a492dadeef7/client.js#L285-L312)

译文状态、切换和重试。

<details>
<summary>查看原文（28行）</summary>

```text
    function ReplyLanguageToggle(props) {
      const { messageId, sessionId, useChat, t } = props;
      const source = useChat((snapshot) => turnOfMessage(snapshot, messageId));
      const info = React.useMemo(() => JSON.parse(source), [source]);
      useVersion();
      if (info === null || typeof sessionId !== 'string' || info.texts.length === 0 || !maybeBridged(info.models)) return null;
      const states = info.texts.map((text) => blocks.get(blockKey(sessionId, text))?.status);
      // Every block skipped (already translated, or the Host says this model is not bridged): nothing to switch.
      if (states.every((status) => status === 'skipped')) return null;
      const view = viewOf(sessionId, info.turn);
      const pending = view === 'translated' && states.some((status) => status === 'pending' || status === undefined);
      const failed = view === 'translated' && !pending && states.some((status) => status === 'failed');
      let label = view === 'translated' ? t('showOriginal') : t('showTranslation');
      if (pending) label = t('translating');
      if (failed) label = t('failed');
      return h('button', {
        type: 'button',
        className: CHAT_CLASS.action,
        style: { ...textButton, opacity: pending ? 0.6 : undefined, color: failed ? WARNING_COLOR : undefined },
        disabled: pending,
        title: view === 'translated' ? t('showOriginalHint') : t('showTranslationHint'),
        'aria-pressed': view === 'translated',
        'data-language-bridge-reply': failed ? 'failed' : pending ? 'pending' : view,
        onClick: () => {
          if (failed) retryFailed(sessionId, info.texts, info.models);
          else setView(sessionId, info.turn, view === 'translated' ? 'original' : 'translated');
        },
      }, label);
```

</details>

**依据 6 · 作者声明**：[README.md:195-208](https://github.com/tonyzdev/dsh-language-bridge/blob/05870be361c87d865d311f4e1bcf4a492dadeef7/README.md#L195-L208)

作者指出模型遵从与混排限制。

<details>
<summary>查看原文（14行）</summary>

```text

## 已知限制

> [!CAUTION]
> **系统提示规则只能提高概率，不能强制。** 测试中见过模型不遵守：翻译失败、Claude 直接收到日文时，它用日文回答；会话中途才加规则时，已有西班牙语历史的 Gemini Flash Lite 继续用西班牙语回答。回答已经是你的语言时不会再翻译。

- 能看到的思考内容取决于模型路由，可能只是摘要；看不到时无法确认模型用什么语言思考。
- 只有代码块、行内代码、链接和 `@路径` 受保护。没加反引号的命令和引文也会被翻译，比如 `printf "..."` 里的字符串。不想被翻译的内容请放进反引号。英文句子里夹的一段中文也会被翻译。
- 会话日志和模型输入里是译文（插件只能在消息写入前改写）；原文只用于界面显示。
- 回答在一轮结束后才换成译文，生成过程中显示的是模型原文。
- `auto` 在浏览器上报界面语言之前无法判断是否同语言，这期间只靠语言检测。
- 每段未缓存的文本是一次付费 DeepSeek Flash 请求。
- 按钮和警告文字支持中、英、日、西、法、德、俄、葡八种语言；设置页只有中英文，其他语言显示英文。
- 与官方「推理翻译」bundle 同时启用时，两者各挂一份 translator 服务，可能冲突。
```

</details>

#### 缺口

- 未用混排输入和原生渲染验证同版本的语义完整。
  **影响**：保护字面值不等于所有技术含义保留。
  **进一步探讨**：固定样例逐块核对否定、路径、引号与最终答复。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 翻译请求由谁承担，启动失败如何处理？

**研究主题**：依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

需要可用的 DSH translator 和其 DeepSeek 路由。自动模式先选可用官方、再选账号路由，暂存选择；没有路由时返回可读错误。对非活跃会话可通过宿主尝试取得代理再重试，取消可触发信号。输入和输出按设置分别控制，翻译服务拿到待译文本，保护片段在宿主做占位但正文仍会发到该服务。因翻译要在主模型调用前先完成，输入会增加等待。输出请求走 DSH connection，未桥接、同语言或当前内容检测为目标语言都会略过；费用取决于提供方与实际请求。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:104-141](https://github.com/tonyzdev/dsh-language-bridge/blob/05870be361c87d865d311f4e1bcf4a492dadeef7/index.js#L104-L141)

提供方、会话失活和重试。

<details>
<summary>查看原文（38行）</summary>

```text
  let providerChoice
  async function pickProvider(signal) {
    if (options.provider !== 'auto') return options.provider
    if (providerChoice && Date.now() - providerChoice.at < PROVIDER_TTL_MS) return providerChoice.task
    const task = ctx.translator.availableProviders(signal).then((available) => {
      const picked = PROVIDER_PREFERENCE.find((provider) => available.includes(provider))
      if (picked === undefined) {
        throw new Error('No DeepSeek translation route: configure a DeepSeek API key or account with deepseek-flash')
      }
      return picked
    })
    providerChoice = { at: Date.now(), task }
    task.catch(() => {
      if (providerChoice?.task === task) providerChoice = undefined
    })
    return task
  }

  async function translateChunk(sessionId, text, targetLanguage, signal) {
    const provider = await pickProvider(signal)
    const request = { text, targetLanguage, provider, sessionId }
    try {
      return await ctx.translator.translate(ctx.translator.resolve(request), signal)
    } catch (error) {
      if (error?.code !== 'TRANSLATION_SESSION_INACTIVE') throw error
      const sessionController = ctx.get('sessionController')
      if (sessionController === undefined) throw error
      const resolved = await sessionController.resolveAgent(sessionId)
      if ('error' in resolved) throw resolved.error
      signal?.throwIfAborted()
      return await ctx.translator.translate(ctx.translator.resolve(request), signal)
    }
  }

  const translateText = (sessionId, text, target, source, signal) => translateProtected(text, {
    max: Math.max(200, (ctx.translator.maxTextChars ?? 4000) - 100),
    wanted: (body) => needsTranslation(body, { target, source }),
    translate: (body) => translateChunk(sessionId, body, target, signal),
```

</details>

**依据 2 · 源码核查**：[index.js:218-241](https://github.com/tonyzdev/dsh-language-bridge/blob/05870be361c87d865d311f4e1bcf4a492dadeef7/index.js#L218-L241)

设置校验和保存。

<details>
<summary>查看原文（24行）</summary>

```text
  ctx.connection.fetch.register({
    path: `${API}/settings`,
    methods: ['GET', 'POST'],
    requestBody: 'buffered',
    fetch: async (request) => {
      if (request.method === 'GET') return reply(200, settingsView())
      let body
      try {
        body = await request.json()
      } catch {
        return reply(400, { error: 'invalid JSON body' })
      }
      const { rules, errors } = validateRules(body?.rules)
      const language = validateUserLanguage(body?.userLanguage)
      if (language === undefined) errors.push({ index: -1, field: 'userLanguage', code: 'invalid-language' })
      if (errors.length > 0) return reply(422, { errors })
      try {
        persist({ rules, userLanguage: language })
      } catch (error) {
        logger.warn?.(`language-bridge: could not save settings: ${error?.message ?? error}`)
        return reply(500, { error: 'could not save settings' })
      }
      return reply(200, settingsView())
    },
```

</details>

**依据 3 · 源码核查**：[index.js:264-293](https://github.com/tonyzdev/dsh-language-bridge/blob/05870be361c87d865d311f4e1bcf4a492dadeef7/index.js#L264-L293)

输出翻译端点和降级。

<details>
<summary>查看原文（30行）</summary>

```text
  ctx.connection.fetch.register({
    path: `${API}/translate`,
    methods: ['POST'],
    requestBody: 'buffered',
    fetch: async (request) => {
      let body
      try {
        body = await request.json()
      } catch {
        return reply(400, { error: 'invalid JSON body' })
      }
      const { sessionId, text, models } = body ?? {}
      if (typeof sessionId !== 'string' || typeof text !== 'string') return reply(400, { error: 'sessionId and text are required' })
      if (!options.translateOutput) return reply(200, { skipped: 'disabled' })
      const target = userLanguage()
      if (target === undefined) return reply(200, { skipped: 'no-user-language' })
      try {
        const candidates = Array.isArray(models) && models.length > 0 ? models : [await modelOfSession(sessionId)]
        const source = candidates.map(bridgeLanguage).find((language) => language !== undefined)
        if (source === undefined) return reply(200, { skipped: 'not-bridged' })
        if (!needsTranslation(text, { target, source })) return reply(200, { skipped: 'already-translated' })
        const translated = await translateText(sessionId, text, target, source, request.signal)
        if (translated === undefined) return reply(502, { error: 'translation changed code or links' })
        if (translated.trim() === text.trim()) return reply(200, { skipped: 'already-translated' })
        return reply(200, { text: translated })
      } catch (error) {
        logger.warn?.(`language-bridge: reply translation failed: ${error?.message ?? error}`)
        return reply(502, { error: error?.code ?? error?.message ?? 'translation failed' })
      }
    },
```

</details>

**依据 4 · 作者声明**：[README.md:143-149](https://github.com/tonyzdev/dsh-language-bridge/blob/05870be361c87d865d311f4e1bcf4a492dadeef7/README.md#L143-L149)

作者描述译文服务与保存策略。

```text
<br>

- 翻译走 dsh 自带的 `@deepseek-ai/dsh-experimental-translator`，优先 `deepseek-official`（API key），其次 `deepseek-account`。付费结果存在会话里，重新打开不重复收费。
- 原文存在消息的 `source.languageBridge`，模型看不到，只用于界面显示。
- 只翻译你写的消息；系统注入的上下文、子代理消息不翻译。
- 翻译模型丢掉占位符时，改为只翻译占位符之间的文字，保证代码和链接不丢。
- 设置页用的是插件详情页的 `plugins.bundle.config` 槽位，没有用 Harness 自带的配置表单：后者需要 `schemastery`，而 `link:` 安装的本地插件解析不到这个包。
```

#### 缺口

- 未使用账户、查看翻译事件账单或验证重开费用。
  **影响**：研究不能担保费用与保存范围。
  **进一步探讨**：用可公开测试文本核对实际请求数量和译文来源。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 哪类任务值得试，如何区分语言收益和额外负担？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

适合反复用一种界面语言和另一个工作语言处理普通任务的开发者。首次确认模型规则与宿主版本，日常承担双向延迟、译文校阅和翻译用量。原文仍可查看，若任务包含精确引文或命令，应先逐处校验；规则不适用时禁用两方向或回原生会话。用同一模型对照手工翻译、原语言和自动桥接，固定测试一组混排说明及否定句，比较约束执行、实际转写内容、请求次数和用时。若只改善阅读但经常损坏任务约束，则沿用手工翻译。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:44-65](https://github.com/tonyzdev/dsh-language-bridge/blob/05870be361c87d865d311f4e1bcf4a492dadeef7/package.json#L44-L65)

兼容及测试入口。

<details>
<summary>查看原文（22行）</summary>

```text
  "engines": {
    "dsh": ">=0.2.0-rc.1 <0.3.0-0"
  },
  "publishConfig": {
    "access": "public"
  },
  "scripts": {
    "test": "node --test test/*.test.js"
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "immediately": true,
      "inject": [
        "@deepseek-ai/dsh-client-locale",
        "@deepseek-ai/dsh-client-ui-chat",
        "@deepseek-ai/dsh-client-ui-plugin-manager"
      ]
    }
```

</details>

**依据 2 · 作者声明**：[README.md:155-169](https://github.com/tonyzdev/dsh-language-bridge/blob/05870be361c87d865d311f4e1bcf4a492dadeef7/README.md#L155-L169)

作者对检测取舍和短文本限制。

<details>
<summary>查看原文（15行）</summary>

```text
`needsTranslation(text, { target, source })` 判断一段文本是否还需要翻译成 `target`，依次看：

1. **去掉非正文** — 受保护片段，以及像代码的词（`parseConfig`、`foo_bar`、`src/app.ts`、`v2`、`--flag`、缩写）。没有剩余字母就不翻译。
2. **比较文字** — 用 `Intl.Locale` 推算目标语言用的文字，不需要语言表。其他非拉丁文字占比够高就翻译。目标不是拉丁文字时，拉丁字母要占到 60% 以上才算外文，因为中日韩俄文里夹英文名词很常见。
3. **比较虚词** — 同一种文字内的语言（如西班牙语和英语）靠内置的 17 种语言虚词表区分。其他语言明显占优就翻译，目标语言明显占优就不翻译。
4. **仍无法判断** — 只有你的语言和目标用不同文字时才不翻译（日语用户输入 `run tests`），其他情况都翻译。

> [!IMPORTANT]
> 取舍是**宁可多翻译，不漏翻译**。多翻译一次只是一小笔 DeepSeek Flash 费用，而且译文和原文相同时不会替换，也不显示切换按钮；漏翻译则是模型收到错误语言的文本，而且没人发现。

代价：

- 西班牙语用户输入 `run tests` 这类没有虚词的短句，会多一次调用；
- 没有虚词表的同文字语言对（如印尼语用户、斯瓦希里语模型），每段都会调用一次；
- 只有汉字时分不清中文、日文以及简繁体，这时按需要翻译处理。
```

</details>

**依据 3 · 作者声明**：[README.md:191-208](https://github.com/tonyzdev/dsh-language-bridge/blob/05870be361c87d865d311f4e1bcf4a492dadeef7/README.md#L191-L208)

作者测试范围和已知限制。

<details>
<summary>查看原文（18行）</summary>

```text
测试覆盖规则顺序和匹配、语言检测（拉丁↔拉丁、中日韩/西里尔/阿拉伯/天城文双向、标识符混排）、受保护片段、占位符回退，以及旧字段的读取和失败警告的显示。

> [!NOTE]
> 修改 `index.js` 或 `cordis.patch.yml` 后需要重启 DeepSeek Harness；修改 `client.js` 后若界面没变化，重新安装并刷新页面。

## 已知限制

> [!CAUTION]
> **系统提示规则只能提高概率，不能强制。** 测试中见过模型不遵守：翻译失败、Claude 直接收到日文时，它用日文回答；会话中途才加规则时，已有西班牙语历史的 Gemini Flash Lite 继续用西班牙语回答。回答已经是你的语言时不会再翻译。

- 能看到的思考内容取决于模型路由，可能只是摘要；看不到时无法确认模型用什么语言思考。
- 只有代码块、行内代码、链接和 `@路径` 受保护。没加反引号的命令和引文也会被翻译，比如 `printf "..."` 里的字符串。不想被翻译的内容请放进反引号。英文句子里夹的一段中文也会被翻译。
- 会话日志和模型输入里是译文（插件只能在消息写入前改写）；原文只用于界面显示。
- 回答在一轮结束后才换成译文，生成过程中显示的是模型原文。
- `auto` 在浏览器上报界面语言之前无法判断是否同语言，这期间只靠语言检测。
- 每段未缓存的文本是一次付费 DeepSeek Flash 请求。
- 按钮和警告文字支持中、英、日、西、法、德、俄、葡八种语言；设置页只有中英文，其他语言显示英文。
- 与官方「推理翻译」bundle 同时启用时，两者各挂一份 translator 服务，可能冲突。
```

</details>

#### 缺口

- 本轮未运行同条件任务。
  **影响**：不能确认工作语言提高回答质量。
  **进一步探讨**：用成组选例分别判断保真与任务效果。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
