# dsh-opencode-zen

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[62e9051](https://github.com/xiaozhe7772222/dsh-opencode-zen/tree/62e90514d64aaf3920a27e7fab6678e13ccf810a)

<!-- BEGIN META -->
[![GitHub ★ 31](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=31&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/xiaozhe7772222/dsh-opencode-zen) [![npm 30d 194](https://img.shields.io/static/v1?label=npm+30d&message=194&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-opencode-zen) [![最新发布 2026-09-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-opencode-zen)
<!-- END META -->

> **功能**：为 DeepSeek Harness 接入 OpenCode Zen 文本模型，在宿主内提供流式文本、推理和工具调用。

> **亮点**：[Q01](#research-q01) 为文本模型提供宿主内入口。[Q02](#research-q02) 分别还原正文、推理和工具调用。

> **主要限制**：[Q03](#research-q03) 外部服务条件未知，请求阶段的取消不能覆盖整个响应流。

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
  - [Q01 · 开发者怎样在原 DSH 会话接入 OpenCode Zen 文本模型？](#detail-section-11)
  - [Q02 · 文本和工具结果如何经过适配器？](#detail-section-12)
  - [Q03 · 外部请求和中断有什么边界？](#detail-section-13)
  - [Q04 · 用什么条件判断值得采用？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：开发者想在同一 DSH 会话测试一个允许使用的文本模型。合格结果是来源、权限及回执明确。

原有 DSH 模型 provider，或在受支持的 OpenCode 客户端执行同一任务。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 模型适配 | 进入 DSH 会话 | 依赖宿主和服务授权 |
| 流式转换 | 传回正文或工具调用 | 模型能力待核 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| DSH LLM 服务 | 必需 | 注册适配器 | 保留原 provider |
| 获准服务路径 | 必需 | 执行请求 | 不发送资料 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 确认 | 用户核对规则及版本 | 范围明确才验证 |
| 回查 | 用户检查模拟回执 | 终止不明时停用 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次使用 | 宿主环境 | 核查 peer 和许可 | 工时未知 |
| 持续使用 | 外部请求 | 核查限额与回执 | 费率未知 |
| 恢复 | 原有服务资源 | 处理未完成回合 | 未实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 宿主入口 | 有协议适配 | 实际稳定性 |
| 减少切换 | 在同会话选择 | 真正节时和费用 |

> **思考**：[Q03](#research-q03) 外部服务条件未知，请求阶段的取消不能覆盖整个响应流。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 为文本模型提供宿主内入口。[Q02](#research-q02) 分别还原正文、推理和工具调用。

流式分块和工具事件分别映射，跨层重试与长流取消待测试。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 外部服务条件未知，请求阶段的取消不能覆盖整个响应流。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先观察接线和发布范围，未确认服务许可或终止行为时留在原渠道。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持 DSH 挂载和流转换。服务、费用和效果待核。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、lib/index.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码的正常模型适配和服务边界。
- 下一步：未运行、安装或发送外部调用。

**分析版本**

- **仓库**：[xiaozhe7772222/dsh-opencode-zen](https://github.com/xiaozhe7772222/dsh-opencode-zen)
- **版本号**：0.1.0（[固定提交 62e9051](https://github.com/xiaozhe7772222/dsh-opencode-zen/tree/62e90514d64aaf3920a27e7fab6678e13ccf810a)）
- **版本日期**：2026-08-21（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 比较工具成功率、退出和人工切换开销，检验宿主内入口的增量。

未运行、安装或发送外部调用。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 1 | 371 | 316 | 28 | — |
| .md | source | 2 | 150 | — | — | 1149 |

</details>

**活跃度**

[![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/xiaozhe7772222/dsh-opencode-zen/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T04%3A48%3A20.777Z..2026-12-01T04%3A48%3A20.777Z)

暂未获取：Issue 未关闭、近30天新建。

统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查 OpenCode Zen 模型适配器的 DSH 挂载、流式转换、外部服务条件和试用边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 开发者怎样在原 DSH 会话接入 OpenCode Zen 文本模型？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

根包声明 bundle 与 CommonJS 入口，apply 通过宿主 LLM 注册 provider。模型选择条目来自静态列表，并声明输入为文本。相对单独打开 OpenCode 再搬运结果，增量是宿主内模型入口。合格结果还需要正确归属、服务方明确允许、真实模型可用且能回退到原服务。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:5-25](https://github.com/xiaozhe7772222/dsh-opencode-zen/blob/62e90514d64aaf3920a27e7fab6678e13ccf810a/package.json#L5-L25)

根导出、补丁和 peer 要求。

<details>
<summary>查看原文（21行）</summary>

```text
  "type": "commonjs",
  "main": "lib/index.js",
  "exports": {
    ".": {
      "default": "./lib/index.js"
    },
    "./package.json": "./package.json"
  },
  "files": [
    "lib"
  ],
  "license": "MIT",
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    }
  },
  "peerDependencies": {
    "@deepseek-ai/cordis": "^4.0.1",
    "@deepseek-ai/dsh-llm": "^0.1.0-rc.6",
    "@deepseek-ai/schemastery": "^3.18.1"
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:1-4](https://github.com/xiaozhe7772222/dsh-opencode-zen/blob/62e90514d64aaf3920a27e7fab6678e13ccf810a/cordis.patch.yml#L1-L4)

注入 DSH 模型服务。

```text
- insert:
    - id: dsh-opencode-zen
      name: dsh-opencode-zen
      inject: [llm]
```

**依据 3 · 源码核查**：[lib/index.js:270-288](https://github.com/xiaozhe7772222/dsh-opencode-zen/blob/62e90514d64aaf3920a27e7fab6678e13ccf810a/lib/index.js#L270-L288)

静态列表和文本模态。

<details>
<summary>查看原文（19行）</summary>

```text
  listModels() {
    return Promise.resolve(MODELS.map((m) => ({ provider: PROVIDER, id: m.id, name: m.name, description: m.description, inputModalities: ['text'] })))
  }
  resolveModel(provider, model) {
    const found = MODELS.find((m) => m.id === model)
    const reasoning = {
      efforts: REASONING_LEVELS,
      defaultEffort: DEFAULT_REASONING,
    }
    return Promise.resolve({
      provider,
      id: model,
      name: found?.name || model,
      ...(found?.description ? { description: found.description } : {}),
      inputModalities: ['text'],
      context: { contextWindow: found?.contextWindow || DEFAULT_CONTEXT_WINDOW },
      defaultMaxTokens: DEFAULT_MAX_TOKENS,
      reasoning,
    })
```

</details>

**依据 4 · 源码核查**：[lib/index.js:365-366](https://github.com/xiaozhe7772222/dsh-opencode-zen/blob/62e90514d64aaf3920a27e7fab6678e13ccf810a/lib/index.js#L365-L366)

实际注册模型路由。

```text
function apply(ctx) {
  ctx.llm.registerAdapter([PROVIDER], new OpenCodeZenAdapter(ctx))
```

#### 缺口

- 真实宿主接口、服务计划和模型可用性未知
  **影响**：影响能否试用该入口
  **进一步探讨**：先确认官方当前服务规则，再用模拟端点校验挂载

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 文本和工具结果如何经过适配器？

**研究主题**：功能与机制、工程质量与复用、贡献与相对优势

#### 完整回答

适配器把会话消息转换为文本及工具调用结果，文本提取只保留文本块。模型可接收工具定义，回流的推理、正文和工具调用被拆成不同宿主事件。能够映射结构不能推断各模型均支持全部能力。非文本输入和工具输出的非文本块没有同等表示。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:110-135](https://github.com/xiaozhe7772222/dsh-opencode-zen/blob/62e90514d64aaf3920a27e7fab6678e13ccf810a/lib/index.js#L110-L135)

提取文本与映射工具。

<details>
<summary>查看原文（26行）</summary>

```text
    const text = flattenText(m.content)
    if (text || toolResults.length === 0) wire.push({ role: 'user', content: text })
    for (const r of toolResults) {
      wire.push({ role: 'tool', tool_call_id: r.toolCallId, content: flattenText(r.content) || '(no output)' })
    }
  }
  return wire
}

function flattenText(content) {
  if (Array.isArray(content)) {
    return content.filter((b) => b.type === 'text').map((b) => b.text).join('')
  }
  return typeof content === 'string' ? content : ''
}

function blocksOf(content, type) {
  return Array.isArray(content) ? content.filter((b) => b.type === type) : []
}

function serializeTools(tools) {
  if (!tools || tools.length === 0) return undefined
  return tools.map((t) => ({
    type: 'function',
    function: { name: t.name, description: t.description, parameters: t.parameters },
  }))
```

</details>

**依据 2 · 源码核查**：[lib/index.js:165-210](https://github.com/xiaozhe7772222/dsh-opencode-zen/blob/62e90514d64aaf3920a27e7fab6678e13ccf810a/lib/index.js#L165-L210)

推理、正文及工具调用分别转换。

<details>
<summary>查看原文（46行）</summary>

```text
async function* translateStream(rawChunks, estimateInput) {
  let nextIndex = 0
  let textBlock = null
  let reasoningBlock = null
  const toolBlocks = new Map()
  const order = []
  let finish = null
  let usage = null

  const open = (kind) => {
    const block = { index: nextIndex++, kind, text: '' }
    order.push(block)
    return block
  }

  for await (const chunk of rawChunks) {
    const choices = chunk.choices || []
    for (const choice of choices) {
      const delta = choice.delta || {}
      const rc = delta.reasoning_content
      if (typeof rc === 'string' && rc.length > 0) {
        if (!reasoningBlock) {
          reasoningBlock = open('reasoning')
          yield { type: 'block-start', index: reasoningBlock.index, blockType: 'reasoning' }
        }
        reasoningBlock.text += rc
        yield { type: 'reasoning-delta', index: reasoningBlock.index, text: rc }
      }
      const content = delta.content
      if (typeof content === 'string' && content.length > 0) {
        if (!textBlock) {
          textBlock = open('text')
          yield { type: 'block-start', index: textBlock.index, blockType: 'text' }
        }
        textBlock.text += content
        yield { type: 'text-delta', index: textBlock.index, text: content }
      }
      for (const call of delta.tool_calls || []) {
        const idx = call.index || 0
        let block = toolBlocks.get(idx)
        if (!block) {
          block = open('tool-call')
          toolBlocks.set(idx, block)
          yield { type: 'block-start', index: block.index, blockType: 'tool-call' }
        }
        const fn = call.function || {}
```

</details>

#### 缺口

- 缺真实文本、工具回合和中途中断对照
  **影响**：不能确认完整往返和流式显示
  **进一步探讨**：用无副作用工具模拟一轮文本与工具结果

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 外部请求和中断有什么边界？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、效果与总成本

#### 完整回答

Host 消息与工具定义会进入外部请求，固定源码无法证明条款、留存和可用性。请求阶段的计时器和取消监听在取得响应后移除，因此该阶段结束不保证流可立刻取消。宿主重试策略与适配器自身处理均存在，可能叠加时间，实际次数取决于宿主是否采用该策略。作者的零成本表述不证明当前限额、定价或任务完成成本。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:262-268](https://github.com/xiaozhe7772222/dsh-opencode-zen/blob/62e90514d64aaf3920a27e7fab6678e13ccf810a/lib/index.js#L262-L268)

适配器提供宿主重试契约。

```text
  providerRetryPolicy() {
    return {
      mode: 'normal',
      maxRetries: 2,
      retryableCodes: ['RATE_LIMITED', 'TIMEOUT', 'TRANSPORT'],
      backoff: { initialDelayMs: 800, maxDelayMs: 5000, jitterRatio: 0.1 },
    }
```

**依据 2 · 源码核查**：[lib/index.js:291-308](https://github.com/xiaozhe7772222/dsh-opencode-zen/blob/62e90514d64aaf3920a27e7fab6678e13ccf810a/lib/index.js#L291-L308)

组装外发的会话与工具内容。

<details>
<summary>查看原文（18行）</summary>

```text
  async *stream(options) {
    const { model, messages, system, tools, maxTokens, reasoningEffort, temperature, signal } = options

    const effort = reasoningEffort && reasoningEffort !== 'off' ? reasoningEffort : undefined
    const wireMessages = serializeMessages(messages, system)
    const wireTools = serializeTools(tools)

    const body = {
      model,
      messages: wireMessages,
      stream: true,
      stream_options: { include_usage: true },
      max_tokens: maxTokens || DEFAULT_MAX_TOKENS,
      top_p: 0.95,
      ...(temperature !== undefined ? { temperature } : {}),
      ...(wireTools ? { tools: wireTools, tool_choice: 'auto' } : {}),
      ...(effort ? { reasoning_effort: effort } : {}),
    }
```

</details>

**依据 3 · 源码核查**：[lib/index.js:331-338](https://github.com/xiaozhe7772222/dsh-opencode-zen/blob/62e90514d64aaf3920a27e7fab6678e13ccf810a/lib/index.js#L331-L338)

请求计时清理与错误分类。

```text
        } finally {
          clearTimeout(timer)
          if (signal) signal.removeEventListener('abort', onAbort)
        }

        if (!response.ok) {
          const raw = await response.text().catch(() => '')
          const code = response.status === 429 ? 'RATE_LIMITED' : response.status >= 500 ? 'TRANSPORT' : 'PROVIDER_ERROR'
```

#### 缺口

- 预算、限额和数据政策未独立确认
  **影响**：不宜据声明采用真实资料
  **进一步探讨**：在模拟端点核对错误和断流行为

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 用什么条件判断值得采用？

**研究主题**：新假设与验证、采用判断、效果与总成本、工程质量与复用

#### 完整回答

发布文件清单未显式列出 bundle 补丁，检出包含该文件，实际包内容要比对。假设宿主内模型入口能减少人工切换且保持工具协议和退出行为。对照原生 provider 与适配器，分别用合成文本记录成功、延迟、取消回执、人工操作和费用。若服务许可、回执或数据边界未明确，应保留原渠道。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:13-25](https://github.com/xiaozhe7772222/dsh-opencode-zen/blob/62e90514d64aaf3920a27e7fab6678e13ccf810a/package.json#L13-L25)

发布文件声明及运行条件。

<details>
<summary>查看原文（13行）</summary>

```text
  "files": [
    "lib"
  ],
  "license": "MIT",
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    }
  },
  "peerDependencies": {
    "@deepseek-ai/cordis": "^4.0.1",
    "@deepseek-ai/dsh-llm": "^0.1.0-rc.6",
    "@deepseek-ai/schemastery": "^3.18.1"
```

</details>

**依据 2 · 源码核查**：[lib/index.js:270-288](https://github.com/xiaozhe7772222/dsh-opencode-zen/blob/62e90514d64aaf3920a27e7fab6678e13ccf810a/lib/index.js#L270-L288)

固定模型列表可与真实服务核对。

<details>
<summary>查看原文（19行）</summary>

```text
  listModels() {
    return Promise.resolve(MODELS.map((m) => ({ provider: PROVIDER, id: m.id, name: m.name, description: m.description, inputModalities: ['text'] })))
  }
  resolveModel(provider, model) {
    const found = MODELS.find((m) => m.id === model)
    const reasoning = {
      efforts: REASONING_LEVELS,
      defaultEffort: DEFAULT_REASONING,
    }
    return Promise.resolve({
      provider,
      id: model,
      name: found?.name || model,
      ...(found?.description ? { description: found.description } : {}),
      inputModalities: ['text'],
      context: { contextWindow: found?.contextWindow || DEFAULT_CONTEXT_WINDOW },
      defaultMaxTokens: DEFAULT_MAX_TOKENS,
      reasoning,
    })
```

</details>

#### 缺口

- 缺分发包与真实宿主测试
  **影响**：无法确认零配置或依赖兼容
  **进一步探讨**：先比对分发文件再模拟验证注册

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
