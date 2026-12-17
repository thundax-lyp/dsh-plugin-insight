# OmniMux

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[5bc82d5](https://github.com/omnimux-ai/omnimux-client/tree/5bc82d5f88099282a5786c8e4fa432382b4b5717/plugins/plugins/omnimux)

<!-- BEGIN META -->
[![GitHub ★ 183](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=183&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/omnimux-ai/omnimux-client) [![npm 30d 941](https://img.shields.io/static/v1?label=npm+30d&message=941&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/omnimux) [![最新发布 2026-12-16](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-16&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/omnimux)
<!-- END META -->

> **功能**：为跨境电商运营提供带商品事实约束的创作工作台。

> **亮点**：多张素材共用主图约束，方便逐项检查品牌偏差。[Q01](#research-q01)

> **主要限制**：原有工作区能否接受默认技能和预设变动？[Q02](#research-q02)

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
  - [Q01 · 如何统一同一商品的多张图？](#detail-section-11)
  - [Q02 · 已有预设是否保留？](#detail-section-12)
  - [Q03 · 接入需哪些资源？](#detail-section-13)
  - [Q04 · 如何判断返工减少？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：运营从一张确认过的商品主图扩展轮播图。[Q01](#research-q01)

逐张复制商品规格并重写提示词。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 创作预设 | 约束商品事实 | 需人工复核 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 独立配置 | 建议 | 隔离预设 | 原工作区受影响 |
| OmniMux 网关 | 是 | 图文请求 | 无法推理 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 管理员复制配置并确认额度 | 保留原配置 |
| 加载 | 检查默认代理与图文模型 | 缺失则停用 |
| 验收 | 运营核对样图规格 | 偏差则退回人工制作 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 网关额度 | 整理规格 | 价格待查 |
| 持续使用 | 请求与生成 | 逐图校验 | 重试用量待测 |
| 失败恢复 | 保留原配置 | 切回旧代理 | 会话兼容待测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 主图一致性 | 预设明确要求 | 模型遵循率 |
| 模型选择 | 补丁列一款 | 实际可用性 |

> **思考**：原有工作区能否接受默认技能和预设变动？[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：多张素材共用主图约束，方便逐项检查品牌偏差。[Q01](#research-q01)

兼容重定向与默认根变动并存。

<a id="detail-section-5"></a>

### 1.4 主要限制

原有工作区能否接受默认技能和预设变动？[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

先用独立配置制作样品并对账。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

仅静态确认预设与挂载。

- 已检查：作者 README、包清单、源码路径 plugins/plugins/omnimux/presets/omni-agent.patch.yml、plugins/plugins/omnimux/src/host/apply.js、plugins/plugins/omnimux/cordis.patch.yml 及固定范围 inventory；组件：plugins/plugins/omnimux。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：商品组图与模型路径
- 下一步：未验证云端生成和旧会话迁移

**分析版本**

- **仓库**：[omnimux-ai/omnimux-client](https://github.com/omnimux-ai/omnimux-client)
- **版本号**：0.1.11（[固定提交 5bc82d5](https://github.com/omnimux-ai/omnimux-client/tree/5bc82d5f88099282a5786c8e4fa432382b4b5717)）
- **版本日期**：2026-12-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

锁定主图或可减少轮播图返修。[Q04](#research-q04)

未验证云端生成和旧会话迁移

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 11 | 286 | — | — | 3757 |
| .js | source | 412 | 112679 | 89203 | 18134 | — |
| .mjs | source | 13 | 1614 | 1377 | 173 | — |
| .js | test | 521 | 115943 | 103281 | 5251 | — |
| .jsx | source | 45 | 8887 | 7841 | 598 | — |
| .ts | source | 33 | 6852 | 5732 | 553 | — |
| .mjs | test | 51 | 9830 | 8405 | 646 | — |
| .ts | test | 19 | 3523 | 3045 | 214 | — |
| .tsx | source | 9 | 2455 | 2196 | 74 | — |
| .mjs | example | 2 | 177 | 129 | 49 | — |

</details>

**活跃度**

[![Issue 未关闭 10](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=10&color=737b86&logo=github)](https://github.com/omnimux-ai/omnimux-client/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 348](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=348&color=737b86&logo=github)](https://github.com/omnimux-ai/omnimux-client/issues?q=is%3Aissue+created%3A2026-11-17T12%3A21%3A53.800Z..2026-12-17T12%3A21%3A53.800Z) [![近30天关闭 343](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=343&color=737b86&logo=github)](https://github.com/omnimux-ai/omnimux-client/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T12%3A21%3A53.800Z..2026-12-17T12%3A21%3A53.800Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断跨境商品组图团队能否独立试用工作台。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 如何统一同一商品的多张图？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

商品运营先确定主图和可证实的规格，再做轮播图。预设要求区分证据等级，宿主挂接画布事件与产品映射。相比逐图重新写提示，可以共享事实约束，仍要人工检查商标。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/plugins/omnimux/presets/omni-agent.patch.yml:38-45](https://github.com/omnimux-ai/omnimux-client/blob/5bc82d5f88099282a5786c8e4fa432382b4b5717/plugins/plugins/omnimux/presets/omni-agent.patch.yml#L38-L45)

限定品牌和主图锚点

```text
                # Product & Content Truth Boundary

                Classify all product, market, and performance facts strictly into four tiers: **directly observed / tool-verified facts**, **user-confirmed inputs**, **explicitly labeled assumptions**, and **unknowns**. Never present unknowns as facts in visuals, captions, listing graphics, ad copy, or reports. When required truth data is missing, ask the user; if unavailable, drop or redesign around the gap instead of inventing it.

                - **Immutable product identity**: Never fabricate or alter brand names, logos, product silhouette, materials, colors, item counts, ingredients, certifications, country of origin, pricing, promotional terms, customer reviews, or unverified efficacy and comparison claims.
                - **Cross-border four-column localization (lock global, adapt local)**: When adapting across countries or platforms, **globally lock** product appearance, packaging proportions, brand assets, and verified core claims; **locally adapt** language, persona casting, lifestyle environment, cultural context, aspect ratio, and platform-native phrasing; explicitly avoid cultural/religious sensitivities, unlicensed landmarks, and prohibited platform claims. Honor user-locked brand guidelines (typography, palette, terminology, voice) unless explicitly authorized to change them.
                - **Anchor-first production**: For listing and carousel image sets, lock the hero/main anchor image before deriving downstream slots. For multi-shot videos or multi-market batches, anchor product and character references and default to a single pilot sample for approval before scaling to full batch generation.

```

**依据 2 · 源码核查**：[plugins/plugins/omnimux/src/host/apply.js:205-214](https://github.com/omnimux-ai/omnimux-client/blob/5bc82d5f88099282a5786c8e4fa432382b4b5717/plugins/plugins/omnimux/src/host/apply.js#L205-L214)

建立生成产品映射

<details>
<summary>查看原文（10行）</summary>

```text
  const generationProducts = createGenerationProducts({ readMapping: createGenerationMapping(hub.media) })
  const nativeFilePicker = createNativeFilePicker()
  ffmpegResolver = createFfmpegResolver({
    getSettings: () => modelSync.readOmnimuxSettings() ?? null,
    getHomeDir: () => homeDir,
  })

  const httpDeps = {
    products: generationProducts,
    store,
```

</details>

**依据 3 · 源码核查**：[plugins/plugins/omnimux/src/host/apply.js:336-345](https://github.com/omnimux-ai/omnimux-client/blob/5bc82d5f88099282a5786c8e4fa432382b4b5717/plugins/plugins/omnimux/src/host/apply.js#L336-L345)

挂载预设工具与画布事件

<details>
<summary>查看原文（10行）</summary>

```text
  mountPresetsTools(ctx)
  mountTemplatesTools(ctx)
  mountRetiredPresetRedirect(ctx)
  void reclaimLegacyManagedPluginSkills(hubHomeDir(), { logger: ctx.logger }).catch((error) => {
    ctx.logger?.warn?.('omnimux: legacy managed skill reclaim failed', {
      message: error instanceof Error ? error.message : String(error),
    })
  })
  mountCanvasGenerationEvents(ctx, { hubEvents })
  mountSurfaceFollow(ctx, {
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 已有预设是否保留？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

补丁排除默认技能根并禁用四个预设，切换默认代理。旧预设有重定向挂载，但不能由此认定原工作流保持不变。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/plugins/omnimux/cordis.patch.yml:83-104](https://github.com/omnimux-ai/omnimux-client/blob/5bc82d5f88099282a5786c8e4fa432382b4b5717/plugins/plugins/omnimux/cordis.patch.yml#L83-L104)

替换默认环境

<details>
<summary>查看原文（22行）</summary>

```text
# 隔离机制：物理切断外部 ~/.agents 和 ~/.dsh 扫描，仅保留 OmniMux 自身受管环境与工作区
- id: skill-filesystem
  config:
    includeDefaultRoots: false

# 出厂预设收敛：仅保留默认内容电商 Agent (omni-agent) 与 DSH 原生创造模式 (cordis)。
# 停用上游通用预设，已有会话经中枢 retired-presets 运行时重定向兼容。
- id: preset-standard
  disabled: true

- id: preset-ptc
  disabled: true

- id: preset-minimal
  disabled: true

- id: preset-chat
  disabled: true

- id: agent-preset-registry
  config:
    default: omni-agent
```

</details>

**依据 2 · 源码核查**：[plugins/plugins/omnimux/src/host/apply.js:336-339](https://github.com/omnimux-ai/omnimux-client/blob/5bc82d5f88099282a5786c8e4fa432382b4b5717/plugins/plugins/omnimux/src/host/apply.js#L336-L339)

挂接旧预设兼容逻辑

```text
  mountPresetsTools(ctx)
  mountTemplatesTools(ctx)
  mountRetiredPresetRedirect(ctx)
  void reclaimLegacyManagedPluginSkills(hubHomeDir(), { logger: ctx.logger }).catch((error) => {
```

#### 缺口

- 已有会话的技能可见性未实测
  **影响**：原任务可能缺能力
  **进一步探讨**：复制配置后对比同一会话的工具清单

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 接入需哪些资源？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断

#### 完整回答

网关需要独立账户和联网。补丁注释提及多个模型，实际列表只有一款图文模型，最多重试两次。试点要单独核算请求及素材生成账单。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/plugins/omnimux/cordis.patch.yml:16-22](https://github.com/omnimux-ai/omnimux-client/blob/5bc82d5f88099282a5786c8e4fa432382b4b5717/plugins/plugins/omnimux/cordis.patch.yml#L16-L22)

多模型说明

```text
# SINGLE SOURCE OF TRUTH for the OmniMux model list in the app. Every model id
# below was verified live against api.omnimux.ai/v1/models (94 models) on
# 2026-08-16; contextWindow values come from api.omnimux.ai/api/pricing and are
# set only where that catalog documents the number. One OmniMux user token
# (OMNIMUX_API_KEY) serves every model; all eleven speak the OpenAI-compatible
# `/v1` endpoint. The composer effort pane is driven by per-model
# `reasoningEfforts` synced from the gateway contract
```

**依据 2 · 源码核查**：[plugins/plugins/omnimux/cordis.patch.yml:55-86](https://github.com/omnimux-ai/omnimux-client/blob/5bc82d5f88099282a5786c8e4fa432382b4b5717/plugins/plugins/omnimux/cordis.patch.yml#L55-L86)

静态路由和实际模型边界

<details>
<summary>查看原文（32行）</summary>

```text
- id: llm-pi-ai
  name: '@deepseek-ai/dsh-llm-pi-ai'
  config:
    providers:
      # Hand-declared route: pi-ai ships nothing under this key.
      omnimux:
        displayName: OmniMux
        apiKeyEnv: OMNIMUX_API_KEY
        api: openai-completions
        baseURL: https://api.omnimux.ai/v1
        retryPolicy:
          mode: normal
          maxRetries: 2
        compat:
          supportsDeveloperRole: false
          supportsReasoningEffort: true
          thinkingFormat: openai
        models:
          - id: gemini-3.8-flash
            name: Gemini 3.8 Flash
            contextWindow: 1000000
            maxTokens: 65536
            input: [text, image]
            reasoningEfforts:
              low: low
              medium: medium
              high: high

# 隔离机制：物理切断外部 ~/.agents 和 ~/.dsh 扫描，仅保留 OmniMux 自身受管环境与工作区
- id: skill-filesystem
  config:
    includeDefaultRoots: false
```

</details>

#### 缺口

- 当前模型权限与计价不明
  **影响**：预算难估
  **进一步探讨**：用获准样品核对模型响应及分项用量

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何判断返工减少？

**研究主题**：新假设与验证

#### 完整回答

在相同模型和商品素材上，对比逐图提示与固定主图后扩展两组。若品牌偏差率或人工返修分钟未下降，则主图策略没有带来预期收益。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/plugins/omnimux/presets/omni-agent.patch.yml:42-45](https://github.com/omnimux-ai/omnimux-client/blob/5bc82d5f88099282a5786c8e4fa432382b4b5717/plugins/plugins/omnimux/presets/omni-agent.patch.yml#L42-L45)

要求先锁主图

```text
                - **Immutable product identity**: Never fabricate or alter brand names, logos, product silhouette, materials, colors, item counts, ingredients, certifications, country of origin, pricing, promotional terms, customer reviews, or unverified efficacy and comparison claims.
                - **Cross-border four-column localization (lock global, adapt local)**: When adapting across countries or platforms, **globally lock** product appearance, packaging proportions, brand assets, and verified core claims; **locally adapt** language, persona casting, lifestyle environment, cultural context, aspect ratio, and platform-native phrasing; explicitly avoid cultural/religious sensitivities, unlicensed landmarks, and prohibited platform claims. Honor user-locked brand guidelines (typography, palette, terminology, voice) unless explicitly authorized to change them.
                - **Anchor-first production**: For listing and carousel image sets, lock the hero/main anchor image before deriving downstream slots. For multi-shot videos or multi-market batches, anchor product and character references and default to a single pilot sample for approval before scaling to full batch generation.

```

#### 缺口

- 缺少盲评
  **影响**：不能归因于预设
  **进一步探讨**：混排两组样片由运营独立标错

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
