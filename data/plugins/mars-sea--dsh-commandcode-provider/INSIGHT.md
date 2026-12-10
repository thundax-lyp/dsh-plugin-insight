# Command Code Provider

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[0190501](https://github.com/Mars-Sea/dsh-commandcode-provider/tree/01905013037ae181befe6cfe080e601d2ca7fc5b)

<!-- BEGIN META -->
[![GitHub ★ 504](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=504&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Mars-Sea/dsh-commandcode-provider) [![npm 30d 14,069](https://img.shields.io/static/v1?label=npm+30d&message=14%2C069&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@mars-sea/dsh-commandcode-provider) [![最新发布 2026-12-04](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-04&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@mars-sea/dsh-commandcode-provider)
<!-- END META -->

> **功能**：在 DSH 中提供已授权的 Command Code 模型入口，显示模型目录并处理流式异常。

> **亮点**：[Q01](#research-q01) 的稳定 ID 和新版显示消歧以及 [Q02](#research-q02) 的推理块异常检测提供具体入口收益。

> **主要限制**：[Q02](#research-q02) 和 [Q03](#research-q03) 的前置拒绝及协议兼容不能证明服务授权、实际地址、收费及重试上限。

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
  - [Q01 · 同名模型和路由调整对已授权用户改变什么？](#detail-section-11)
  - [Q02 · 流中原始工具标记怎样影响错误判定？](#detail-section-12)
  - [Q03 · 协议和宿主兼容声明需要如何验证？](#detail-section-13)
  - [Q04 · 能否以失败回执减少目录和流错误误判？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：有合法使用权且想从 DSH 选择 Command Code 模型的人。

手工配置通用 provider，按上游目录和日志核对。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

#### 可用能力

| 能力 | 用途 | 边界 |
| --- | --- | --- |
| 模型入口 | 选择模型 | 需已授权服务 |
| 流处理 | 反馈流异常 | 费用与重试独立核对 |

**流程与依赖**

#### 启动与依赖

| 依赖 | 用途 | 缺失时 |
| --- | --- | --- |
| DSH 模型服务 | 注册提供方 | 模型入口无法加载 |
| 合法上游配置 | 访问模型 | 不能发送真实请求 |

#### 启动步骤

| 步骤 | 动作 | 验收 |
| --- | --- | --- |
| 确认 | 用授权配置对照模型 ID | 显示争议已消除 |
| 核对 | 用合成流验终态 | 用量和错误可区分 |

**效果与成本**

#### 成本

| 阶段 | 资源 | 人工与未知 |
| --- | --- | --- |
| 首次 | 配置与样本 | 授权范围需确认 |
| 持续 | 模型及排查开销 | 费用和重试未知 |

#### 效果

| 结果 | 证据 | 未知 |
| --- | --- | --- |
| 模型选择 | 同名目录消歧 | 实际权益 |
| 错误显示 | 停止含未解析工具标记流 | 费用与兼容性 |

> **思考**：[Q02](#research-q02) 和 [Q03](#research-q03) 的前置拒绝及协议兼容不能证明服务授权、实际地址、收费及重试上限。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 的稳定 ID 和新版显示消歧以及 [Q02](#research-q02) 的推理块异常检测提供具体入口收益。

[Q01](#research-q01) 将 ID 与显示层分离，[Q02](#research-q02) 处理流式和终态两处异常。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 和 [Q03](#research-q03) 的前置拒绝及协议兼容不能证明服务授权、实际地址、收费及重试上限。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 与 [Q04](#research-q04) 支持在授权范围内小样核查。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

0.19.6 至 0.19.10 的目录、错误和兼容机制已复核。服务可用及价格实况未验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、package.json、src/index.ts、src/adapter.ts、src/capabilities.ts、CHANGELOG.md、src/stream-response.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：与最后成功源码 81d0fdb2d130a189a1468b44fab62d2f45d64b71 对照。未安装、登录、使用账号或调用外部模型。
- 下一步：在隔离宿主用合成模型条目、流事件和错误回执对照。

**分析版本**

- **仓库**：[Mars-Sea/dsh-commandcode-provider](https://github.com/Mars-Sea/dsh-commandcode-provider)
- **版本号**：0.19.10（[固定提交 0190501](https://github.com/Mars-Sea/dsh-commandcode-provider/tree/01905013037ae181befe6cfe080e601d2ca7fc5b)）
- **版本日期**：2026-12-09（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 假设用并列失败回执减少目录和输出错误归因。

在隔离宿主用合成模型条目、流事件和错误回执对照。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 8 | 2349 | — | — | 99584 |
| .js | source | 2 | 26475 | 21281 | 5962 | — |
| .mjs | source | 20 | 5543 | 4111 | 1194 | — |
| .mjs | test | 3 | 393 | 305 | 56 | — |
| .ts | source | 81 | 26760 | 15871 | 9592 | — |
| .tsx | source | 8 | 4244 | 3608 | 470 | — |
| .ts | test | 63 | 28734 | 23146 | 3775 | — |

</details>

**活跃度**

[![Issue 未关闭 10](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=10&color=737b86&logo=github)](https://github.com/Mars-Sea/dsh-commandcode-provider/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 20](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=20&color=737b86&logo=github)](https://github.com/Mars-Sea/dsh-commandcode-provider/issues?q=is%3Aissue+created%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z) [![近30天关闭 18](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=18&color=737b86&logo=github)](https://github.com/Mars-Sea/dsh-commandcode-provider/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核对新版模型选择、流错误和宿主变化。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 同名模型和路由调整对已授权用户改变什么？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

0.19.6 的目录、价格与上限仍是静态元数据。0.19.10 在全目录先消歧，再由模型 ID 应用选择器显示名称，所以隐藏同名免费项不应改变剩余项的名称；下发请求仍使用 ID。同期目录从付费行移除了应属于有日期促销的 :free 项徽标，不能把免费标记当成账号当前享有权益。根入口实际注册宿主模型卡和适配器。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:710-715](https://github.com/Mars-Sea/dsh-commandcode-provider/blob/01905013037ae181befe6cfe080e601d2ca7fc5b/src/index.ts#L710-L715)

模型卡及适配器。

```text
  // The Models page card. An empty `settingsPath` means the whole
  // `llm-commandcode` section configures this provider.
  ctx.llm.registerConfigurableProviders([
    { provider: PROVIDER, displayName: 'Command Code', settingsNs: NS, settingsPath: [] },
  ])
  ctx.llm.registerAdapter([PROVIDER], adapter)
```

**依据 2 · 源码核查**：[src/adapter.ts:3059-3083](https://github.com/Mars-Sea/dsh-commandcode-provider/blob/01905013037ae181befe6cfe080e601d2ca7fc5b/src/adapter.ts#L3059-L3083)

全目录消歧与 ID、显示标签分工。

<details>
<summary>查看原文（25行）</summary>

```text
    // Upstream publishes a few pairs of ids under ONE display name (a `:free`
    // twin of a paid row, issue #149). Disambiguate on the whole catalog,
    // before any filter, so hiding a twin never renames the other.
    const names = disambiguatedModelNames(catalog)
    const toInfo = (model: (typeof catalog)[number]) => {
      const vision = KNOWN_IMAGE_MODELS.has(model.id)
      const badge = modelBadge(model.id)
      return {
        provider,
        id: model.id,
        // 显示名只覆盖模型选择器：id、请求体与所有按 id 的快照都不动
        //（issue #121）。设置页目录与模型分析要目录原名（catalogNames），
        // 排序已在 map 之前按目录原名完成。
        name: opts?.catalogNames === true
          ? names.get(model.id) ?? model.name
          : effectiveModelName(names.get(model.id) ?? model.name, model.id, connection),
        // The picker renders `description` under the model name: plan tier,
        // active deal, Image marker for Vision models, and context window —
        // the CUSTOM one when a context-length override applies (issue #86).
        description: capabilityDescription(model.id, effectiveContextWindow(model.contextWindow, model.id, connection)),
        inputModalities: vision ? (['text', 'image'] as const) : (['text'] as const),
        // The composer model selector renders `LlmModelInfo.badge` as a Tag
        // beside the name (before it in the trigger, after it in menu rows);
        // engines from 0.2.1-rc.4 read it, older ones simply ignore the field.
        // Only promo markers go here — plan/peak/Image/context stay in the
```

</details>

**依据 3 · 源码核查**：[src/capabilities.ts:2035-2049](https://github.com/Mars-Sea/dsh-commandcode-provider/blob/01905013037ae181befe6cfe080e601d2ca7fc5b/src/capabilities.ts#L2035-L2049)

日期范围中的免费模型标记。

<details>
<summary>查看原文（15行）</summary>

```text
  'stealth/crux-alpha:free': { label: 'FREE', free: true },
  // 2026-12-09 (catalog sync): Muse Ember 1.1 launches with a dated `:free`
  // twin (`muse-ember-1-1-free`, 100% off, `expires: "2026-12-15T00:00:00Z"`,
  // up to 1,000 requests/day). The paid `meta/muse-ember-1.1` row carries no
  // deal (`$0.07/$0.35/$0.002`).
  'meta/muse-ember-1.1:free': { label: 'FREE', expiresAt: '2026-12-15T00:00:00Z', free: true },
  // 2026-12-09 (catalog sync): `subquadratic/subq-savant-1.4` reverted from its
  // 1.96.0 100%-off deal back to regular paid rates (`$0.10/$0.50/$0.01`, no
  // deal), and the free promo moved onto this new dated `:free` twin
  // (`subq-savant-1-4-free`, 100% off, `expires: "2026-12-13T00:00:00Z"`, up to
  // 2,000 requests/day).
  'subquadratic/subq-savant-1.4:free': { label: 'FREE', expiresAt: '2026-12-13T00:00:00Z', free: true },
}

/**
```

</details>

**依据 4 · 作者声明**：[CHANGELOG.md:7-16](https://github.com/Mars-Sea/dsh-commandcode-provider/blob/01905013037ae181befe6cfe080e601d2ca7fc5b/CHANGELOG.md#L7-L16)

作者说明 0.19.10 目录变更。

<details>
<summary>查看原文（10行）</summary>

```text
## [0.19.10] - 2026-12-09

### Fixed

- **Disambiguate catalog models that share one display name** ([#149](https://github.com/Mars-Sea/dsh-commandcode-provider/issues/149), building on [#150](https://github.com/Mars-Sea/dsh-commandcode-provider/pull/150)). Upstream publishes both `meta/muse-ember-1.1` / `meta/muse-ember-1.1:free` under `"Muse Ember 1.1"` and `subquadratic/subq-savant-1.4` / `subquadratic/subq-savant-1.4:free` under `"SubQ Savant 1.4"`, which previously rendered two identical rows in the model picker. `disambiguatedModelNames()` now trims shared token prefixes and suffixes across each same-name group (with a raw-id fallback on exact token collisions) so paid rows keep their base names while `:free` twins show `(Free)` — e.g. `Muse Ember 1.1 (Free) (CC)`. Disambiguation runs against the whole catalog before plan/visibility filters and applies consistently across `listModels()` (both picker and `catalogNames: true` editor/analytics views) and `resolveModel()`, while custom `modelNames` overrides stay verbatim ([#121](https://github.com/Mars-Sea/dsh-commandcode-provider/issues/121)).
- **Move the `FREE` promos from paid rows onto their dated `:free` twins** ([#149](https://github.com/Mars-Sea/dsh-commandcode-provider/issues/149), [#151](https://github.com/Mars-Sea/dsh-commandcode-provider/pull/151)). `subquadratic/subq-savant-1.4` reverted to regular paid rates (`$0.10 / $0.50 / $0.01`, no deal), while `subquadratic/subq-savant-1.4:free` (free until `2026-12-13T00:00:00Z`) and `meta/muse-ember-1.1:free` (free until `2026-12-15T00:00:00Z`) now carry the `FREE` badge and expiry bounds in `KNOWN_DEALS`.

### Changed

- **Sync with `command-code@1.96.1` and the 2026-12-09 live catalog.** No route, header or chat-body change. Add `["off", "high"]` selectable reasoning efforts to `xiaomi/mimo-v2.6-flash`, `xiaomi/mimo-v2.6-pro` and `xiaomi/mimo-v2.6-pro-ultraspeed`; add `stealth/crux-alpha:free` (Go, 1M context, text + image, `["off", "high"]`, non-ZDR, undated `FREE` preview); and register `meta/muse-ember-1.1`, `meta/muse-ember-1.1:free` and `subquadratic/subq-savant-1.4:free` across plans, efforts, vision, ZDR, output-token ceilings and vendored model prices.
```

</details>

#### 缺口

- 未核查当前账号可用目录和报价
  **影响**：实际模型与标价由上游决定
  **进一步探讨**：用固定模型 ID 对照供应商授权范围。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 流中原始工具标记怎样影响错误判定？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

旧稿的上游 HTTP、重试提示与流终态仍须分别处理。0.19.9 在 reasoning-delta 聚合中一旦发现原始 DSML 标记便拒绝，结构化工具调用已经出现也不能挡住这一拒绝；末尾还按文本与推理分开检查，答案文本分支在已有结构化工具时不触发相同判据。取消先于继续交付，已解析的用量先记录。是否上游已收取费用或宿主重试后的调用有没有重复，只能由运行回执证明。

#### 证据与依据

**依据 1 · 源码核查**：[src/stream-response.ts:180-212](https://github.com/Mars-Sea/dsh-commandcode-provider/blob/01905013037ae181befe6cfe080e601d2ca7fc5b/src/stream-response.ts#L180-L212)

取消、已解析用量及推理块的早停。

<details>
<summary>查看原文（33行）</summary>

```text
    // 任意块片段处取消；取消只停止交付，不能丢掉此时已经解析到的用量。
    for (const chunk of chunks) {
      if (chunk.type === 'finish') finish = chunk
      else if (chunk.type === 'usage') usage = chunk.usage
    }
    for (const chunk of chunks) {
      if (chunk.type === 'finish' || chunk.type === 'usage') continue
      signal?.throwIfAborted()
      if (chunk.type === 'tool-call-delta' || (chunk.type === 'block-end' && chunk.block.type === 'tool-call')) sawToolCall = true
      else if (chunk.type === 'text-delta') assistantText += chunk.text
      // Raw DSML in the reasoning stream is rejected here rather than only at
      // the end of the turn (issue #145). Two reasons the end-of-stream check
      // cannot cover it: the model finishes its fake tool loop INSIDE the
      // thinking block and then emits clean Markdown, so the answer text never
      // contains the markup (`assistantText` stays clean while `reasoning`
      // holds hundreds of fake calls); and one observed turn burned 258 KB of
      // reasoning across 866 fabricated invocations, so waiting until finish
      // means paying for all of it before the retry.
      //
      // Deliberately NOT gated on `!sawToolCall`: a partial leak (some real
      // calls parsed, more fabricated ones left in the prose) still means the
      // model believes it executed commands that never ran, which is exactly
      // the hallucination this check exists to stop.
      if (chunk.type === 'reasoning-delta') {
        reasoningText += chunk.text
        if (containsLeakedDsmlToolCall(reasoningText)) {
          trace.record('dsml-in-reasoning', {
            reasoningChars: reasoningText.length,
            chunks: chunkCount,
            bytes: totalBytes,
            totalMs: Date.now() - streamStartedAt,
          })
          throw dsmlToolLeakError('reasoning')
```

</details>

**依据 2 · 源码核查**：[src/stream-response.ts:333-358](https://github.com/Mars-Sea/dsh-commandcode-provider/blob/01905013037ae181befe6cfe080e601d2ca7fc5b/src/stream-response.ts#L333-L358)

流结束的两类检测。

<details>
<summary>查看原文（26行）</summary>

```text
    signal?.throwIfAborted()
    if (finish !== undefined) {
      // Two leak shapes, and they are not symmetric (issue #145):
      //
      // - Text: the model meant to call a tool but the markup came through
      //   as prose, so a turn that DID parse a structured call alongside a
      //   leftover leak is still suspect — hence the `!sawToolCall` gate, kept
      //   from #139/#142 only for this stream.
      // - Reasoning: the model narrated a whole tool loop inside its thinking
      //   and then wrote a clean answer, so `sawToolCall` says nothing about
      //   whether the commands in the reasoning actually ran, and the answer
      //   text is clean by construction. No gate applies.
      //
      // The reasoning branch is mostly a backstop: a leaked invocation there
      // usually trips the streaming check above long before finish.
      const leakedInText = hasTools && !sawToolCall && containsLeakedDsmlToolCall(assistantText)
      const leakedInReasoning = hasTools && containsLeakedDsmlToolCall(reasoningText)
      const leakedDsml = asm.sawContent && (leakedInText || leakedInReasoning)
      const failure = asm.sawContent
        ? leakedDsml
          ? dsmlToolLeakError(leakedInText ? 'text' : 'reasoning')
          : undefined
        : emptyCompletionError(asm.finishReason, maxTokens, usage)
      trace.record('end', {
        outcome: failure === undefined
          ? 'finished'
```

</details>

**依据 3 · 源码核查**：[src/index.ts:717-726](https://github.com/Mars-Sea/dsh-commandcode-provider/blob/01905013037ae181befe6cfe080e601d2ca7fc5b/src/index.ts#L717-L726)

宿主重试与适配器判别分工。

<details>
<summary>查看原文（10行）</summary>

```text
  // Bounded retry for TRANSPORT failures (issue #39). The route policy allows
  // long recovery for a confirmed usage window; ordinary 520s now have their
  // own three-retry cap. A connection that cannot be established needs its
  // separate budget, or the shared cadence
  // turned a 10-second connect timeout into an ~8-minute stall, so the first
  // few transport failures are absorbed here and the rest surface with a
  // diagnosis. `dsh-llm-retry` still owns the wait between allowed attempts.
  //
  // The failure is surfaced by THROWING out of the waterfall: the agent loop
  // wraps the rejection into the turn's error, so the retry chain stops here.
```

</details>

#### 缺口

- 未用模拟流执行截断和结算对照
  **影响**：拒绝后的实际重试、费用和已执行调用未知
  **进一步探讨**：用本地合成事件校验各通道及终态。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 协议和宿主兼容声明需要如何验证？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、采用判断

#### 完整回答

版本线从 0.19.7 开始调整提供方 API 路径，作者记录了旧地址兼容。0.19.9 加入连接协议选项，未知值与 auto 一样在规范化中省略；保留旧稿的服务授权、数据保留能力和缺数据不等于零的限制。0.19.8 的 DSH 兼容范围是作者声明，当前未运行宿主冒烟。试用只用明确获授权的正常服务，另核上游政策和账单。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:487-501](https://github.com/Mars-Sea/dsh-commandcode-provider/blob/01905013037ae181befe6cfe080e601d2ca7fc5b/src/index.ts#L487-L501)

配置规范化、输出预算、保留开关和协议值。

<details>
<summary>查看原文（15行）</summary>

```text
    // 输出预算（issue #74）：程序化构造可能绕过 schemastery，这里重新判定一次，
    // 越界或非整数回落到「未设置」，而不是让请求带上一个网关会拒绝的预算。
    maxOutputTokens: isValidMaxOutputTokens(config.maxOutputTokens) ? config.maxOutputTokens : undefined,
    // 标题档位（issue #88 的补充）：枚举由 schema 收口，程序化构造可能绕过它，
    // 未知值回落到 off，而不是把一个未经校验的字符串交给连接。
    titleEffort: isSessionTitleEffort(config.titleEffort) ? config.titleEffort : 'off',
    // The connection carries the switch; the adapter enforces it on every
    // chat request rather than depending on a client-side coverage snapshot.
    zdr: config.zdr === true,
    // 协议覆盖（issue #145）：schema 收口了枚举，程序化构造可能绕过它，
    // 未知值回落到 auto（= 未设置），而不是把一个未经校验的字符串交给连接。
    // auto 与未设置同义，两者都不写出该字段（exactOptionalPropertyTypes）。
    ...(isProtocolOverride(config.protocol) && config.protocol !== 'auto'
      ? { protocol: config.protocol }
      : {}),
```

</details>

**依据 2 · 作者声明**：[CHANGELOG.md:20-28](https://github.com/Mars-Sea/dsh-commandcode-provider/blob/01905013037ae181befe6cfe080e601d2ca7fc5b/CHANGELOG.md#L20-L28)

协议与界面变动。

```text
### Added

- **Reject raw DSML tool-call markup that leaks into the reasoning block** ([#145](https://github.com/Mars-Sea/dsh-commandcode-provider/issues/145)). The shipped detector only read `assistantText` and carried a `!sawToolCall` gate, so the observed failure mode passed straight through: the model narrated a complete fake tool loop inside its thinking block and then emitted a clean Markdown report, leaving no markup in the answer text for the check to find. A `reasoning-delta` now trips the same detector as soon as the first tag arrives and aborts the stream with retryable `EMPTY_RESPONSE` — one reported turn had burned 258 KB of reasoning across 866 fabricated invocations, so waiting for `finish` meant paying for all of it. The reasoning path is deliberately NOT gated on `sawToolCall`: a partial leak still means the model believes it ran commands that never ran, which is the hallucination the check exists to stop. The end-of-stream check also reads the reasoning text now, and the error names the leaking channel.
- **Expose `protocol` in the plugin config.** `'auto'` (the default, and what an absent value resolves to) keeps the shipped routing; `'openai'`, `'cli'` and `'messages'` force a transport. This is the escape hatch out of the Anthropic Messages translation layer when it misbehaves for reasons the plugin cannot fix. It relaxes routing, not safety: the leak detectors fire on every transport, so switching changes the failure mode, never whether a fabricated turn is rejected.

### Fixed

- **The sidebar quota card no longer disappears a couple of minutes after it appears.** `CommandCodeFooterEntry` returned `null` while the quota surface was hidden, and five hooks (three `useState`, a `useCallback`, a `useId`) sat BELOW that return. Hiding the card therefore dropped the hook count and showing it again raised it, so React threw #310 (`Rendered more hooks than during the previous render`); the slot shell contains that crash by dropping the entry, which is why the card vanished for good instead of blinking. The shared auto refresh re-rendered it every `PANEL_AUTO_REFRESH_MS` (2 min) until one render crossed the boundary. Every hook now runs before any early return. A new static guard in `tests/panel-render.test.ts` reads the component source and fails when a hook appears below an early return — `react-test-renderer` did not reproduce the crash (its `update()` stayed green on the buggy source), so a render-based regression test would have been a false green.
- **Correct the record on Messages thinking signatures** ([#144](https://github.com/Mars-Sea/dsh-commandcode-provider/issues/144), [#145](https://github.com/Mars-Sea/dsh-commandcode-provider/issues/145)). The previous note claimed the endpoint answers `thinking.signature: Field required` for an unsigned `thinking` block. Re-measured 2026-12-08: all four spellings return HTTP 200 — unsigned, omitted, forged signature, and empty thinking with a blank signature. A codeword placed only inside an unsigned block never reaches the model (it could not repeat `BANANA77`; the identical marker in a `text` block was repeated back), so the block is silently discarded at the gateway. Dropping it client-side remains correct — sending it would only pretend the request carried reasoning the model will never see — but every comment now states the measured reason instead of the assumed 400.
```

**依据 3 · 作者声明**：[CHANGELOG.md:34-49](https://github.com/Mars-Sea/dsh-commandcode-provider/blob/01905013037ae181befe6cfe080e601d2ca7fc5b/CHANGELOG.md#L34-L49)

宿主和上游路径的作者记录。

<details>
<summary>查看原文（16行）</summary>

```text
## [0.19.8] - 2026-12-06

### Added

- **Support DSH `0.2.3-alpha.4`.** Recorded as a verified engine in `dsh.compatibility.dshReleases` and in every `@deepseek-ai/dsh-*` peer disjunction, so `dsh plugin add` admits the plugin on that engine; the peer list also accepts the `@deepseek-ai/cordis@4.2.0-alpha.3` and `@deepseek-ai/schemastery@3.20.0-alpha.3` that ship with it. No plugin source changed: the release's breaking work is the Session-layer split (`dsh-session-store` / `dsh-session-data`), Cordis listener error isolation, the `models` Remote namespace, chat and session-panel slot changes, the pi-ai 1.8.0 catalog, and the client React row — the plugin touches none of those surfaces, and the full engine-load suite passes against the real alpha.4 host.

### Changed

- **Run the engine-load smoke on both sides of the Session-layer split.** `@deepseek-ai/dsh-session` stopped being a plugin in `0.2.3-alpha.4`, so the probes now mount `@deepseek-ai/dsh-session-store` and build Sessions through the data layer (`ArraySessionData` over `checkSessionLog`, then `sessions.prepare(data, { mode: 'create' })`); the reasoning-retry probe mounts an array-backed `ctx.sessionData` provider. Engines before the split keep the id/seed construction path, so the same script still covers every declared engine.
- **Accept modules a Client row provides in the client require audit.** Since `0.2.3-alpha.4` the Web shell no longer seeds React: the `immediately` row `@deepseek-ai/dsh-client-ui-react` answers `react`, `react/jsx-runtime`, `react-dom` and `@tanstack/react-virtual` through the module table, and `PLATFORM_MODULES` still lists them. The audit reads each installed row's `provides:` registration instead of treating a missing shell seed as a missing module.

## [0.19.7] - 2026-12-05

### Added

- **Move to the Command Code API's `/v1` routes.** `command-code@1.95.0` renamed every route the CLI calls from `/alpha/*` to `/v1/*` ("The CLI now calls the API at /v1") with the base URL unchanged, so chat, billing, usage, web search, login validation and the service probe now use `/v1/*`. A base URL that still serves only the older spelling is detected once — a 404 on the generate route — and the process falls back to `/alpha` for every later request. The pinned CLI constant is now `1.95.0`; the release's other feature (Agent Plugins) never reaches this adapter.
```

</details>

#### 缺口

- 未验证真实宿主版本、当前服务合同或收费
  **影响**：实际可用性和授权边界尚未知
  **进一步探讨**：用自有无敏感资料的受控测试和上游回执核对。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 能否以失败回执减少目录和流错误误判？

**研究主题**：新假设与验证、效果与总成本

#### 完整回答

沿用旧稿的三路对照，增加同名 ID、无用量、终态缺失、原始标记渗漏几类合成样本。若单独展示本地目录、上游拒绝、流异常及是否有结构化调用，使用者应更快判断重选模型还是查端点；对照以错误归因比例和查证耗时为判据。现有选择器解决的是名称消歧，流层解决的是若干异常形态，二者没有证明同条件降低支出。

#### 证据与依据

**依据 1 · 源码核查**：[src/adapter.ts:3059-3078](https://github.com/Mars-Sea/dsh-commandcode-provider/blob/01905013037ae181befe6cfe080e601d2ca7fc5b/src/adapter.ts#L3059-L3078)

目录名称与调用身份区分。

<details>
<summary>查看原文（20行）</summary>

```text
    // Upstream publishes a few pairs of ids under ONE display name (a `:free`
    // twin of a paid row, issue #149). Disambiguate on the whole catalog,
    // before any filter, so hiding a twin never renames the other.
    const names = disambiguatedModelNames(catalog)
    const toInfo = (model: (typeof catalog)[number]) => {
      const vision = KNOWN_IMAGE_MODELS.has(model.id)
      const badge = modelBadge(model.id)
      return {
        provider,
        id: model.id,
        // 显示名只覆盖模型选择器：id、请求体与所有按 id 的快照都不动
        //（issue #121）。设置页目录与模型分析要目录原名（catalogNames），
        // 排序已在 map 之前按目录原名完成。
        name: opts?.catalogNames === true
          ? names.get(model.id) ?? model.name
          : effectiveModelName(names.get(model.id) ?? model.name, model.id, connection),
        // The picker renders `description` under the model name: plan tier,
        // active deal, Image marker for Vision models, and context window —
        // the CUSTOM one when a context-length override applies (issue #86).
        description: capabilityDescription(model.id, effectiveContextWindow(model.contextWindow, model.id, connection)),
```

</details>

**依据 2 · 源码核查**：[src/stream-response.ts:333-355](https://github.com/Mars-Sea/dsh-commandcode-provider/blob/01905013037ae181befe6cfe080e601d2ca7fc5b/src/stream-response.ts#L333-L355)

可核查的失败类型。

<details>
<summary>查看原文（23行）</summary>

```text
    signal?.throwIfAborted()
    if (finish !== undefined) {
      // Two leak shapes, and they are not symmetric (issue #145):
      //
      // - Text: the model meant to call a tool but the markup came through
      //   as prose, so a turn that DID parse a structured call alongside a
      //   leftover leak is still suspect — hence the `!sawToolCall` gate, kept
      //   from #139/#142 only for this stream.
      // - Reasoning: the model narrated a whole tool loop inside its thinking
      //   and then wrote a clean answer, so `sawToolCall` says nothing about
      //   whether the commands in the reasoning actually ran, and the answer
      //   text is clean by construction. No gate applies.
      //
      // The reasoning branch is mostly a backstop: a leaked invocation there
      // usually trips the streaming check above long before finish.
      const leakedInText = hasTools && !sawToolCall && containsLeakedDsmlToolCall(assistantText)
      const leakedInReasoning = hasTools && containsLeakedDsmlToolCall(reasoningText)
      const leakedDsml = asm.sawContent && (leakedInText || leakedInReasoning)
      const failure = asm.sawContent
        ? leakedDsml
          ? dsmlToolLeakError(leakedInText ? 'text' : 'reasoning')
          : undefined
        : emptyCompletionError(asm.finishReason, maxTokens, usage)
```

</details>

#### 缺口

- 没有前后操作者样本或费用明细
  **影响**：不能判断合并回执是否节省排障
  **进一步探讨**：让同一测试员盲看两组伪造本地回执。

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
