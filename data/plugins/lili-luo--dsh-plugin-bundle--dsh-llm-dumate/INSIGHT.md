# 百度搭子模型接入

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[c1dbc68](https://github.com/lili-luo/dsh-plugin-bundle/tree/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-dumate)

<!-- BEGIN META -->
[![GitHub ★ 375](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=375&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/lili-luo/dsh-plugin-bundle) [![npm 30d 89](https://img.shields.io/static/v1?label=npm+30d&message=89&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-llm-dumate) [![最新发布 2026-08-20](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-20&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-llm-dumate)
<!-- END META -->

> **功能**：在 DSH 内接入百度搭子模型，提供设置面板并使用账号网关额度。

> **亮点**：[Q01](#research-q01) 将工具与消息映射接入宿主模型服务，并把空响应转为可见错误。

> **主要限制**：[Q02](#research-q02) 签到和成长计划默认开启，后者可能消耗抽奖次数。只授权模型调用的场景需要额外核查。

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
  - [Q01 · 会话如何抵达模型？](#detail-section-11)
  - [Q02 · 哪些操作不依赖发起聊天？](#detail-section-12)
  - [Q03 · 什么前提下可以考虑接入？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已有搭子额度的人可从 DSH 任务直接选用模型。[Q01](#research-q01)

继续使用原客户端需要自行复制内容，但不引入这套插件的后台计时器。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 模型适配 | 把 DSH 请求交给搭子 | 依赖服务登录与额度 |
| 账号活动 | 触发签到和成长计划 | 独立于聊天，默认开启 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 宿主 llm | 必需 | 注册模型 | 适配器不能就绪 |
| 有效账号与积分 | 实际请求需要 | 获得网关结果 | 认证或请求失败 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 审查 | 维护者核对有效开关 | 不能确认时不接入 |
| 模拟 | 维护者记录无聊天调用 | 出现意外活动即退出 |
| 卸载 | 维护者观察延迟任务 | 确认无新调用 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 隔离环境资源 | 核查授权与开关 | 搭建耗时未知 |
| 持续使用 | 账号积分及后台网络 | 核对用量 | 价格未知 |
| 失败恢复 | 已消耗权益可能无法恢复 | 核查残留活动 | 恢复时间未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 会话接入 | 存在流式适配与错误反馈 | 实际模型质量 |
| 活动控制 | 有开关和清理逻辑 | 在途操作能否终止 |

> **思考**：[Q02](#research-q02) 签到和成长计划默认开启，后者可能消耗抽奖次数。只授权模型调用的场景需要额外核查。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 将工具与消息映射接入宿主模型服务，并把空响应转为可见错误。

[Q02](#research-q02) 复用进行中的任务可减少重叠，计时器释放与撤销已提交操作属于不同问题。移植需重新核对网关语义和宿主卸载时机。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 签到和成长计划默认开启，后者可能消耗抽奖次数。只授权模型调用的场景需要额外核查。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 暂不连接真实账号。先在模拟环境证明非聊天活动可关闭且卸载后不再触发。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码确认模型适配与后台活动，未验证账号行为、计费或卸载效果。

- 已检查：作者 README、包清单、源码路径 dsh-llm-dumate/README.md、dsh-llm-dumate/cordis.patch.yml、dsh-llm-dumate/lib/client.js、dsh-llm-dumate/lib/config.js、dsh-llm-dumate/lib/index.js、dsh-llm-dumate/package.json、dsh-llm-dumate/scripts/build.mjs、dsh-llm-dumate/src/adapter.ts、dsh-llm-dumate/src/growth-plan.ts、dsh-llm-dumate/src/index.ts、dsh-llm-dumate/src/runtime.ts 及固定范围 inventory；组件：dsh-llm-dumate。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：源码确认模型适配与后台活动，未验证账号行为、计费或卸载效果。
- 下一步：用模拟网关对照启动和重载前后活动调用，若未减少或影响主模型则放弃拆分方案。

**分析版本**

- **仓库**：[lili-luo/dsh-plugin-bundle](https://github.com/lili-luo/dsh-plugin-bundle)
- **版本号**：0.2.2（[固定提交 c1dbc68](https://github.com/lili-luo/dsh-plugin-bundle/tree/c1dbc682119c197376c06dfa3d08a822e7de94ad)）
- **版本日期**：2026-12-21（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 若把活动授权从模型接入中拆出，或可减少无意的账号操作。

用模拟网关对照启动和重载前后活动调用，若未减少或影响主模型则放弃拆分方案。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 14 | 8561 | 7705 | 660 | — |
| .md | source | 1 | 42 | — | — | 1194 |
| .mjs | source | 1 | 102 | 90 | 3 | — |
| .ts | source | 12 | 5314 | 4346 | 630 | — |
| .mjs | test | 2 | 1087 | 990 | 26 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/lili-luo/dsh-plugin-bundle/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 10](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=10&color=737b86&logo=github)](https://github.com/lili-luo/dsh-plugin-bundle/issues?q=is%3Aissue+created%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z) [![近30天关闭 10](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=10&color=737b86&logo=github)](https://github.com/lili-luo/dsh-plugin-bundle/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z)



统计日期：2026-12-22。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：只想在 DSH 使用搭子模型的账号持有人能否限制额外操作？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 会话如何抵达模型？

**研究主题**：场景与需求、功能与机制、依赖、兼容与流程、贡献与相对优势

#### 完整回答

已有搭子账号、想让 DSH 任务直接调用模型的人可以少一次跨应用转贴。服务端要求 llm 并注册提供器和适配器，设置页另需 Web 插槽。流式请求将消息、工具和图像能力映射后送往网关，认证失败会抛错，结束却没有内容也有单独错误。部分模型有备用映射，主映射冷却或满足特定限流条件时可能切换。因此可选名称不能单独证明实际使用的网关目标。模型服务和积分来自搭子，插件只提供宿主适配。

#### 证据与依据

**依据 1 · 作者声明**：[dsh-llm-dumate/README.md:1-3](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-dumate/README.md#L1-L3)

作者声明使用账号积分

```text
# dsh-llm-dumate

把本机已登录的百度搭子（DuMate）接入 DeepSeek Harness，作为一级模型 provider。聊天请求走桌面端同款网关 `https://dumate-svc.baidu.com/gateway/apis/v1/chat/completions`，花的是这个百度账号自己的积分。
```

**依据 2 · 源码核查**：[dsh-llm-dumate/package.json:21-51](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-dumate/package.json#L21-L51)

发布清单

<details>
<summary>查看原文（31行）</summary>

```text
  "main": "lib/index.js",
  "exports": {
    ".": "./lib/index.js",
    "./client": "./lib/client.js",
    "./locale/*.json": "./locale/*.json",
    "./icon": "./icon.svg",
    "./package.json": "./package.json"
  },
  "engines": {
    "node": ">=22.19",
    "dsh": ">=0.2.0-rc.1 <0.3.0-0 || >=0.3.0-rc.3 <0.4.0-0"
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "inject": [
        "@deepseek-ai/dsh-client-ui-slots",
        "@deepseek-ai/dsh-client-ui-settings",
        "@deepseek-ai/dsh-client-ui-model-selection",
        "@deepseek-ai/dsh-api-remotes"
      ]
    }
  },
  "files": [
    "lib",
    "locale",
    "cordis.patch.yml",
    "icon.svg",
```

</details>

**依据 3 · 源码核查**：[dsh-llm-dumate/cordis.patch.yml:1-4](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-dumate/cordis.patch.yml#L1-L4)

组合挂载

```text
# Required host service: llm (named inject export in lib/index.js).
- insert:
    - id: llm-dumate
      name: dsh-llm-dumate
```

**依据 4 · 源码核查**：[dsh-llm-dumate/scripts/build.mjs:87-95](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-dumate/scripts/build.mjs#L87-L95)

客户端构建检查

```text
  const clientSrc = readFileSync(join(root, 'src', 'client.js'), 'utf8')
  return `;(() => {\n${clientSrc}\n})();\n`
}

const clientTarget = join(root, 'lib', 'client.js')
writeFileSync(clientTarget, composeClientBundle())
console.log('dsh-llm-dumate: built lib/')
if (readFileSync(clientTarget, 'utf8') !== composeClientBundle()) {
  console.error(`gate: ${relative(root, clientTarget)} does not match the build composition rule`)
```

**依据 5 · 源码核查**：[dsh-llm-dumate/lib/client.js:1924-1939](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-dumate/lib/client.js#L1924-L1939)

设置卡片注册

<details>
<summary>查看原文（16行）</summary>

```text
        ctx.effect(() => ctx.slots.inject('settings.section', () => ctx.slots.register({
          name: 'settings.section',
          id: SECTION_ID,
          order: 46,
          label: () => t('DuMate', '百度搭子'),
          inject: () => ({ client, getLocale }),
        }, SettingsCard)), 'dsh-llm-dumate: settings section')

        ctx.effect(() => ctx.slots.inject('settings.section.icon', () => ctx.slots.register({
          name: 'settings.section.icon',
          id: SECTION_ID,
          inject: () => ({}),
        }, (iconProps) => h(DuMateNavIcon, { size: iconProps && iconProps.size ? iconProps.size : 16 }))), 'dsh-llm-dumate: settings section icon')

        ctx.effect(() => ctx.slots.inject('settings.models.provider-card', () => ctx.slots.register({
          name: 'settings.models.provider-card',
```

</details>

**依据 6 · 源码核查**：[dsh-llm-dumate/src/index.ts:21-21](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-dumate/src/index.ts#L21-L21)

依赖宿主 llm

```text
export const inject = ['llm']
```

**依据 7 · 源码核查**：[dsh-llm-dumate/lib/index.js:56-69](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-dumate/lib/index.js#L56-L69)

发布入口实际注册

<details>
<summary>查看原文（14行）</summary>

```text
        const offConfigurable = ctx.llm.registerConfigurableProviders([
            {
                provider: config.provider,
                displayName: config.displayName,
                settingsNs,
                settingsPath: [],
                nativeAuth: { env: [], oauth: true },
            },
        ]);
        if (typeof offConfigurable === 'function')
            yield offConfigurable;
        const offAdapter = ctx.llm.registerAdapter([config.provider], adapter);
        if (typeof offAdapter === 'function')
            yield offAdapter;
```

</details>

**依据 8 · 源码核查**：[dsh-llm-dumate/src/adapter.ts:84-86](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-dumate/src/adapter.ts#L84-L86)

适配器流委托运行时

```text
  override stream(options: GenerateOptions): AsyncIterable<StreamChunk> {
    return this.runtime.stream(options)
  }
```

**依据 9 · 源码核查**：[dsh-llm-dumate/src/runtime.ts:997-1027](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-dumate/src/runtime.ts#L997-L1027)

选择模型及映射请求

<details>
<summary>查看原文（31行）</summary>

```text
  async *stream(options: GenerateOptions): AsyncIterable<StreamChunk> {
    const model = this.find(options.model)
    const creds = this.credentialOptions()
    const primaryWire = resolveWireModelId(options.model)
    const backupWire = fallbackWireModelId(primaryWire)

    let activeWire = primaryWire
    let usedBackup = false
    if (backupWire !== undefined && this.wireCooldownRemainingMs(primaryWire) > 0 && this.wireCooldownRemainingMs(backupWire) === 0) {
      activeWire = backupWire
      usedBackup = true
    }

    const sendForWire = async (wireModelId: string): Promise<Response> => {
      const body = await projectChatRequest({
        model: wireModelId,
        modelCap: model.maxTokens,
        messages: options.messages,
        ...(options.system === undefined ? {} : { system: options.system }),
        ...(options.tools === undefined ? {} : { tools: options.tools }),
        ...(options.reasoningEffort === undefined ? {} : { reasoningEffort: options.reasoningEffort }),
        ...(model.reasoningSpec === undefined ? {} : { reasoningSpec: model.reasoningSpec }),
        supportsImage: model.supportsImage,
        supportsToolImage: wireSupportsToolImage(wireModelId, model.supportsToolImage),
        ...(options.maxTokens === undefined ? {} : { maxTokens: options.maxTokens }),
        ...(options.temperature === undefined ? {} : { temperature: options.temperature }),
        ...(options.stop === undefined ? {} : { stop: options.stop }),
        resolveImage: block => this.readImage(block),
      })
      return await this.post(creds, body, options.signal, true)
    }
```

</details>

**依据 10 · 源码核查**：[dsh-llm-dumate/src/runtime.ts:1030-1056](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-dumate/src/runtime.ts#L1030-L1056)

条件切换及异常转发

<details>
<summary>查看原文（27行）</summary>

```text
    try {
      response = await sendForWire(activeWire)
    } catch (error) {
      this.recordWireCooldown(activeWire, error)
      const status = (error as { status?: unknown } | null)?.status
      const retryMs = (error as { providerRetryAfterMs?: unknown } | null)?.providerRetryAfterMs
      if (
        !usedBackup
        && backupWire !== undefined
        && status === 429
        && typeof retryMs === 'number'
        && retryMs >= 60_000
        && options.signal?.aborted !== true
      ) {
        activeWire = backupWire
        usedBackup = true
        try {
          response = await sendForWire(activeWire)
        } catch (backupError) {
          this.recordWireCooldown(activeWire, backupError)
          throw backupError
        }
      } else {
        throw error
      }
    }
    yield* this.readResponse(response, options.signal)
```

</details>

**依据 11 · 源码核查**：[dsh-llm-dumate/src/runtime.ts:1071-1080](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-dumate/src/runtime.ts#L1071-L1080)

身份异常

<details>
<summary>查看原文（10行）</summary>

```text
    } catch (error) {
      const message = error instanceof Error ? error.message : '百度搭子登录态不可用'
      const status = typeof (error as { status?: unknown }).status === 'number'
        ? (error as { status: number }).status
        : 401
      if (status === 401) {
        this.expired = true
        this.lastError = message
      }
      throw new LlmError(message, 'AUTH', status >= 100 && status <= 599 ? { status } : {})
```

</details>

**依据 12 · 源码核查**：[dsh-llm-dumate/src/runtime.ts:1157-1164](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-dumate/src/runtime.ts#L1157-L1164)

空回复处理

```text
      if (signal?.aborted) throw new LlmError('百度搭子请求已取消', 'ABORTED')
      if (item.type === 'finish') state.finished = true
      if (item.type === 'finish' && item.reason === 'stop' && !state.sawContent) {
        throw new LlmError('百度搭子返回了空回复', EMPTY_RESPONSE_CODE)
      }
      if (item.type === 'finish' && item.reason === 'error' && !state.sawContent) {
        throw LlmError.fromFailure({ message: item.message ?? '百度搭子请求失败', code: failureCode(0, item.message ?? '') })
      }
```

#### 缺口

- 网关和实际收费记录未核对。
  **影响**：不能确认模型可用或价格相同。
  **进一步探讨**：在授权测试服务核对模型、结束原因和计费记录。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 哪些操作不依赖发起聊天？

**研究主题**：工程质量与复用、缺陷与关键质疑、效果与总成本

#### 完整回答

签到及成长计划在配置中均默认开启，运行时覆盖值优先。启动计时器可触发签到，成长计划还会在已登录且开关有效时定期运行。成长周期可能消耗可用抽奖次数。单个运行时复用尚未结束的任务以减少重叠，释放时清理定时器，但这些措施不能撤销已经提交的账号动作。即使没有聊天，仍需独立判断这些行为是否允许。只想调用模型的团队不能将其视为单纯的消息转发。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-llm-dumate/lib/config.js:35-38](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-dumate/lib/config.js#L35-L38)

交付配置默认值

```text
    gatewayUrl: z.string().default('').volatile(),
    autoCheckin: z.boolean().default(true).volatile(),
    autoGrowthPlan: z.boolean().default(true).volatile(),
    showRateInModelName: z.boolean().default(true).volatile(),
```

**依据 2 · 源码核查**：[dsh-llm-dumate/src/runtime.ts:348-354](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-dumate/src/runtime.ts#L348-L354)

覆盖值优先

```text
  effectiveAutoCheckin(): boolean {
    return this.overrides.autoCheckin ?? current(this.config.autoCheckin)
  }

  effectiveAutoGrowthPlan(): boolean {
    return this.overrides.autoGrowthPlan ?? current(this.config.autoGrowthPlan)
  }
```

**依据 3 · 源码核查**：[dsh-llm-dumate/src/index.ts:115-150](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-dumate/src/index.ts#L115-L150)

签到和周期调度、清理条件

<details>
<summary>查看原文（36行）</summary>

```text
  ctx.effect(() => {
    const timer = setTimeout(() => {
      if (!runtime.effectiveAutoCheckin()) return
      void claimDailyBonus(runtime.credentialOptions()).then(result => {
        runtime.recordCheckinResult(result)
        const line = `dsh-llm-dumate: ${result.message}`
        if (result.ok) ctx.logger.info(line)
        else ctx.logger.warn(line)
      }, (error: unknown) => {
        ctx.logger.warn(`dsh-llm-dumate: check-in failed: ${error instanceof Error ? error.message : String(error)}`)
      })
    }, CHECKIN_DELAY_MS)
    timer.unref?.()
    return () => { clearTimeout(timer) }
  }, 'dsh-llm-dumate: check-in')

  ctx.effect(() => {
    const triggerAutoGrowth = () => {
      if (!runtime.effectiveAutoGrowthPlan() || !runtime.status().signedIn) return
      void runtime.runGrowthAuto().then(result => {
        const line = `dsh-llm-dumate: auto growth-plan: ${result.message}`
        if (result.ok) ctx.logger.info(line)
        else ctx.logger.warn(line)
      }, (error: unknown) => {
        ctx.logger.warn(`dsh-llm-dumate: auto growth-plan failed: ${error instanceof Error ? error.message : String(error)}`)
      })
    }
    const startupTimer = setTimeout(triggerAutoGrowth, GROWTH_AUTO_DELAY_MS)
    startupTimer.unref?.()
    const periodicTimer = setInterval(triggerAutoGrowth, GROWTH_AUTO_INTERVAL_MS)
    periodicTimer.unref?.()
    return () => {
      clearTimeout(startupTimer)
      clearInterval(periodicTimer)
    }
  }, 'dsh-llm-dumate: auto growth-plan')
```

</details>

**依据 4 · 源码核查**：[dsh-llm-dumate/src/runtime.ts:784-806](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-dumate/src/runtime.ts#L784-L806)

共用进行中的任务并刷新积分

<details>
<summary>查看原文（23行）</summary>

```text
  async runGrowthAuto(): Promise<GrowthAutoRunResult & { status: DumateStatus }> {
    if (this.growthAutoTask !== undefined) return await this.growthAutoTask
    const task = (async () => {
      const queryOpts = this.growthQueryOptions()
      const fn = this.options.runGrowthAutoCycle ?? runGrowthAutoCycle
      const result = await fn(queryOpts)
      this.lastGrowthAuto = {
        ok: result.ok,
        message: result.message,
        at: result.at || new Date().toISOString(),
      }
      const getPoints = this.options.fetchPointsOverview ?? fetchPointsOverview
      const nextPoints = await getPoints(queryOpts).catch(() => undefined)
      if (nextPoints !== undefined) this.points = nextPoints
      return {
        ...result,
        status: this.status(),
      }
    })().finally(() => {
      if (this.growthAutoTask === task) this.growthAutoTask = undefined
    })
    this.growthAutoTask = task
    return await task
```

</details>

**依据 5 · 源码核查**：[dsh-llm-dumate/src/growth-plan.ts:712-719](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-dumate/src/growth-plan.ts#L712-L719)

按剩余次数进入抽奖调用

```text

  let drawsCount = 0
  const prizesWon: { prizeName: string; prizeType?: string; needContact?: boolean }[] = []
  while (drawsCount < MAX_AUTO_DRAWS_PER_RUN && snap.remainingDraws > 0) {
    const drawRes = await drawGrowthLottery(options)
    snap = drawRes.snapshot
    if (!drawRes.ok) {
      lastError = drawRes.message || '抽奖失败'
```

#### 缺口

- 重启后开关与已有覆盖值如何共同生效未实测。
  **影响**：无法保证无聊天时没有其他账号操作。
  **进一步探讨**：只用模拟服务观察启动、定时与卸载调用，不接真实权益。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 什么前提下可以考虑接入？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

暂保留原客户端。接入需要维护账号授权、检查开关并核对实际用量，持续还有后台请求，积分折价、核对工时和退出后状态均未知。若将模型接入与账号活动拆为两次明确授权，可能降低误触发。可在隔离模拟宿主比较现有配置和活动默认关闭的版本，记录启动、重载和卸载后的非聊天请求，并验证主模型仍能返回。若额外调用未下降或正常会话不可用就否定方案。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-llm-dumate/src/index.ts:104-114](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-dumate/src/index.ts#L104-L114)

登录后的目录同步与单次计时器

<details>
<summary>查看原文（11行）</summary>

```text
  ctx.effect(() => {
    const timer = setTimeout(() => {
      if (!runtime.status().signedIn) return
      void runtime.warmup().catch((error: unknown) => {
        ctx.logger.warn(`dsh-llm-dumate: startup catalog sync failed: ${error instanceof Error ? error.message : String(error)}`)
      })
    }, WARMUP_DELAY_MS)
    timer.unref?.()
    return () => { clearTimeout(timer) }
  }, 'dsh-llm-dumate: startup catalog sync')

```

</details>

**依据 2 · 源码核查**：[dsh-llm-dumate/src/index.ts:131-150](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-dumate/src/index.ts#L131-L150)

独立于聊天的周期入口

<details>
<summary>查看原文（20行）</summary>

```text
  ctx.effect(() => {
    const triggerAutoGrowth = () => {
      if (!runtime.effectiveAutoGrowthPlan() || !runtime.status().signedIn) return
      void runtime.runGrowthAuto().then(result => {
        const line = `dsh-llm-dumate: auto growth-plan: ${result.message}`
        if (result.ok) ctx.logger.info(line)
        else ctx.logger.warn(line)
      }, (error: unknown) => {
        ctx.logger.warn(`dsh-llm-dumate: auto growth-plan failed: ${error instanceof Error ? error.message : String(error)}`)
      })
    }
    const startupTimer = setTimeout(triggerAutoGrowth, GROWTH_AUTO_DELAY_MS)
    startupTimer.unref?.()
    const periodicTimer = setInterval(triggerAutoGrowth, GROWTH_AUTO_INTERVAL_MS)
    periodicTimer.unref?.()
    return () => {
      clearTimeout(startupTimer)
      clearInterval(periodicTimer)
    }
  }, 'dsh-llm-dumate: auto growth-plan')
```

</details>

**依据 3 · 源码核查**：[dsh-llm-dumate/src/runtime.ts:784-806](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-dumate/src/runtime.ts#L784-L806)

进行中的操作有独立生命周期

<details>
<summary>查看原文（23行）</summary>

```text
  async runGrowthAuto(): Promise<GrowthAutoRunResult & { status: DumateStatus }> {
    if (this.growthAutoTask !== undefined) return await this.growthAutoTask
    const task = (async () => {
      const queryOpts = this.growthQueryOptions()
      const fn = this.options.runGrowthAutoCycle ?? runGrowthAutoCycle
      const result = await fn(queryOpts)
      this.lastGrowthAuto = {
        ok: result.ok,
        message: result.message,
        at: result.at || new Date().toISOString(),
      }
      const getPoints = this.options.fetchPointsOverview ?? fetchPointsOverview
      const nextPoints = await getPoints(queryOpts).catch(() => undefined)
      if (nextPoints !== undefined) this.points = nextPoints
      return {
        ...result,
        status: this.status(),
      }
    })().finally(() => {
      if (this.growthAutoTask === task) this.growthAutoTask = undefined
    })
    this.growthAutoTask = task
    return await task
```

</details>

#### 缺口

- 未验证卸载后残余活动。
  **影响**：缺少可接受的退出证明。
  **进一步探讨**：使用可延迟响应的模拟服务回读卸载前后请求记录。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
