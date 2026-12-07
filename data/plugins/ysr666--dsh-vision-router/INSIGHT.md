# Vision Router

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[8ec1127](https://github.com/ysr666/dsh-vision-router/tree/8ec1127048607bd8218d85be98cb84c2e1490cf3)

<!-- BEGIN META -->
[![GitHub ★ 1,316](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C316&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ysr666/dsh-vision-router) [![npm 30d 70,692](https://img.shields.io/static/v1?label=npm+30d&message=70%2C692&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-vision-router) [![最新发布 2026-11-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-vision-router)
<!-- END META -->

> **功能**：DSH Host 装配图像路由和工具，以会话投影保存文字线索，同时可选择在受支持平台装本地 OCR。

> **亮点**：对同一张自制合成截图，明确原附件、OCR 文本和模型答案各自的来源。[Q01](#research-q01)

> **主要限制**：投影在真正新会话按设置和可验证身份选择，已记录的格式覆盖后续设置。[Q02](#research-q02)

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
  - [Q01 · 会话读图的最小合格行为是什么？](#detail-section-11)
  - [Q02 · 新会话、已有会话和缺持久身份分别走哪条路？](#detail-section-12)
  - [Q03 · 本机 OCR 启用后是否可推断整条链都本机？](#detail-section-13)
  - [Q04 · 采用是否能减少复核同一图片的时间？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：负责反复验收 UI 截图的开发人员，需在首次、继续和重开会话时保持同一可读素材。

使用宿主原生图片能力和本机查看器，人工比对原器件与 OCR 文本。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 界面 | 视觉设置 | 兼容客户端 |
| 模型工具 | 图片工具和证据 | 宿主附件可读 |
| 事件监听 | 处理会话图片投影 | 持久身份可验证 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| 目标版本 DSH 与插件入口 | 是 | DSH Host 装配图像路由和工具，以会话投影保存文字线索，同时可选择在受支持平台装本地 OCR。 | 用原路径 |
| 隔离测试资料 | 验证需要 | 约束观察与变更范围 | 保持观察结论为待证 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 确定基准 | 使用宿主原生图片能力和本机查看器，人工比对原器件与 OCR 文本。 | 确认原状态 |
| 检查代表路径 | 常做截图验收的开发者可以用一张合成图核对显示与证据。 | Host 持有规范化像素和原件边界。 |
| 对照和恢复 | 用同一自制截图对照两份会话及本机查看器。 | 不能保证整段验收更快、无外发或兼容全部历史。 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 隔离 Host 和合成图 | 核附件身份 | 工时未知 |
| 持续 | 存储与兼容升级 | 核对引擎状态与策略 | 用量未知 |
| 恢复 | 原图及原生能力 | 核输入是否保留 | 恢复未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 现有能力 | 对同一张自制合成截图，明确原附件、OCR 文本和模型答案各自的来源。 | 不能保证整段验收更快、无外发或兼容全部历史。 |
| 假设目标 | 未验证假设：输出明确原附件、投影方式和字段缺失，可减少重开后人工定位。 | 识别准确率、复核耗时和退出恢复没有实际测量。 |

> **思考**：投影在真正新会话按设置和可验证身份选择，已记录的格式覆盖后续设置。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：对同一张自制合成截图，明确原附件、OCR 文本和模型答案各自的来源。[Q01](#research-q01)

稳定格式和原附件身份约束。 投影在真正新会话按设置和可验证身份选择，已记录的格式覆盖后续设置。

<a id="detail-section-5"></a>

### 1.4 主要限制

投影在真正新会话按设置和可验证身份选择，已记录的格式覆盖后续设置。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

常做截图验收的开发者可以用一张合成图核对显示与证据。对比跨应用寻找，插件保留会话中的图像引用。投影未知或额度及出站条件不清时退回原图。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已确认固定源码中的接线、处理条件和范围，实际运行及采用效果未验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、src/lib/public-entry.js、src/index.js、src/lib/session-image-projection-admission.js、src/lib/optional-ocr-routes.js、src/lib/optional-ocr-engines.js、CHANGELOG.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码，不运行视觉模型、OCR 安装、网络或目标 Host。
- 下一步：用同一自制截图对照两份会话及本机查看器。

**分析版本**

- **仓库**：[ysr666/dsh-vision-router](https://github.com/ysr666/dsh-vision-router)
- **版本号**：3.5.0（[固定提交 8ec1127](https://github.com/ysr666/dsh-vision-router/tree/8ec1127048607bd8218d85be98cb84c2e1490cf3)）
- **版本日期**：2026-12-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

未验证假设：输出明确原附件、投影方式和字段缺失，可减少重开后人工定位。[Q04](#research-q04)

用同一自制截图对照两份会话及本机查看器。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 125 | 26115 | — | — | 277409 |
| .js | source | 192 | 62529 | 52597 | 6768 | — |
| .mjs | source | 81 | 16441 | 14755 | 942 | — |
| .ts | source | 41 | 7032 | 5720 | 650 | — |
| .js | test | 272 | 75966 | 69419 | 2040 | — |
| .mjs | example | 5 | 93 | 68 | 22 | — |
| .mjs | test | 4 | 962 | 860 | 27 | — |
| .ts | test | 31 | 975 | 776 | 59 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/ysr666/dsh-vision-router/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 25](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=25&color=737b86&logo=github)](https://github.com/ysr666/dsh-vision-router/issues?q=is%3Aissue+created%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z) [![近30天关闭 25](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=25&color=737b86&logo=github)](https://github.com/ysr666/dsh-vision-router/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：开发者复核同一截图时，如何验证视觉路径及重开会话的原附件和历史呈现？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 会话读图的最小合格行为是什么？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

对同一张自制合成截图，明确原附件、OCR 文本和模型答案各自的来源。Host 有真实工具注册，附件的可验范围依赖宿主保存的规范化对象。相比跨应用查看，插件把图、证据和会话检视放到一起。合格条件为读到预知标识且继续会话不篡改旧图引用；推理消耗和正确率未知。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:33-41](https://github.com/ysr666/dsh-vision-router/blob/8ec1127048607bd8218d85be98cb84c2e1490cf3/cordis.patch.yml#L33-L41)

挂载真实 Vision Router。

```text
# 挂载插件行。默认保持完整视觉工具表常驻（issue #81）：虽然渐进挂载可以
# 少发一小段工具 schema，但图片轮首次扩展工具列表会改变请求前缀，可能让
# 长会话的 provider KV/prefix cache 整体失效。高级用户仍可在 profile /
# composition 补丁中显式把 progressiveTools 改回 true（启动期配置）。
- insert:
    - id: vision-router
      name: dsh-vision-router
      config:
        progressiveTools: false
```

**依据 2 · 源码核查**：[src/lib/public-entry.js:74-87](https://github.com/ysr666/dsh-vision-router/blob/8ec1127048607bd8218d85be98cb84c2e1490cf3/src/lib/public-entry.js#L74-L87)

调用 Host 核心 apply。

<details>
<summary>查看原文（14行）</summary>

```text
    transportReleased = true
    transportReleasePromise = Promise.resolve().then(() => transport.dispose())
    return transportReleasePromise
  }
  try {
    runtimeCtx.effect(
      () => releaseTransport,
      'vision-router: provider transport',
    )
    const result = base.apply(runtimeCtx, hardening.config, { providerTransport: transport })
    installLegacyGlobalProxyBoundary(runtimeCtx, hardening.config)
    hardening.installClientBoundary()
    return result
  } catch (error) {
```

</details>

**依据 3 · 源码核查**：[src/index.js:5158-5175](https://github.com/ysr666/dsh-vision-router/blob/8ec1127048607bd8218d85be98cb84c2e1490cf3/src/index.js#L5158-L5175)

实际 Host 工具注册。

<details>
<summary>查看原文（18行）</summary>

```text
                        code: state.failed ? 'STRUCTURED_BOOTSTRAP_FAILED' : 'STRUCTURED_BOOTSTRAP_REQUIRED',
                        retryable: !state.failed,
                        reason: state.failed
                          ? 'the required structured bootstrap visual pass failed; do not make more visual calls this turn'
                          : 'call vision_bootstrap and wait for its universal structured visual result before any other vision tool',
                      })
                    }
                    // 识图档位不在这里做调用次数拦截；显式 visionDepthMaxCalls 由
                    // structured-flow hardening 统一执行，避免与 evidence 完成状态重复计数。
                    // Tool-specific execution policy belongs to the tool itself; this wrapper owns
                    // only bootstrap ordering and never rewrites model/user arguments.
                    const result = await def.execute(args, exec)
                    return result
                  },
                }
          deepDisposers.push(ctx.tools.register(registeredDef))
        }
      } catch (error) {
```

</details>

**依据 4 · 源码核查**：[cordis.patch.yml:54-67](https://github.com/ysr666/dsh-vision-router/blob/8ec1127048607bd8218d85be98cb84c2e1490cf3/cordis.patch.yml#L54-L67)

Host 持有规范化像素和原件边界。

<details>
<summary>查看原文（14行）</summary>

```text
# Vision Router 的附件产品契约：Host attachment store 是 durable 图片的唯一
# owner，视觉工具只读取 Host 已持久化、校验后的 canonical pixels。DSH rc.8
# 以前 Host 会把已准入的源编码直接持久化；0.1.2-alpha.1 开始又增加独立的
# provider-independent normalization stage。若沿用 alpha.1 的 4.2MP / 4MiB
# 默认值，DVR 的 crop / grounding / OCR / pixel-diff 会在用户毫不知情时换到
# 一个更小的像素坐标系。因此这里把 normalization policy 同步到 DVR 既有的
# 20MiB / 1 亿像素 / 10000px 准入边界：普通 8-bit sRGB 图片继续 pass-through，
# 不扩大 DVR 在 rc.8 时已经允许的 durable 存储上限，同时仍让 Host 独占
# normalization、完整性校验和对象身份。
#
# 注意：alpha.1 对 EXIF/色彩空间/GIF/超限编码等输入仍可能规范化或重编码。
# DVR 不另存第二份 raw attachment，也不声称能从 canonical object 恢复源字节；
# 像素工具的合同因此以 Host canonical pixels 为准。ImageAttachmentRef 的
# originalDimensions 仅用于说明 Host 曾缩放，不能被当作可读取的原图。
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 新会话、已有会话和缺持久身份分别走哪条路？

**研究主题**：工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

投影在真正新会话按设置和可验证身份选择，已记录的格式覆盖后续设置。缺图片身份的新会话不提交 v2；已有 v2 或未知历史不强行替换，从可识别的失败路径保留待处理输入。保留前缀的机制不能当作缓存命中、费用或视觉推理同等的证明。原生能力继续属于宿主自己的提供方。

#### 证据与依据

**依据 1 · 源码核查**：[src/lib/session-image-projection-admission.js:25-61](https://github.com/ysr666/dsh-vision-router/blob/8ec1127048607bd8218d85be98cb84c2e1490cf3/src/lib/session-image-projection-admission.js#L25-L61)

稳定格式和原附件身份约束。

<details>
<summary>查看原文（37行）</summary>

```text
    }
    // Do not admit a request when this Session's existing image projection
    // cannot be verified. In DSH the pre-step waterfall runs BEFORE the first
    // request/header commit, so this is the last safe format selection gate.
    // Returning { kind: 'reject' } would discard claimed inbox messages;
    // rejecting with an error instead avoids silently continuing with a
    // different format and surfaces the storage repair requirement.
    // Keep explicitly opted-in historical v1 Sessions byte-identical.
    // New-Session opt-in chooses canonical v2; a persisted v1/v2 witness
    // always overrides later Settings changes and fork configuration.
    const newStableRequested = settings.stableImageHistoryNewSessions === true
      ? 'stable-v2' : settings.stableImageHistory === true
    // Do not commit a v2 witness on a genuinely new Session whose image lacks
    // BOTH a durable attachment ID and its source message ID. For an existing
    // witnessed v2 Session, resolution still pins v2 and the guard below
    // refuses the unsafe request rather than rewriting an old cache prefix.
    const unstableV2Identity =
      hasUnstableStableV2ImageIdentity(decision?.messages ?? payload.messages ?? [])
    const requestedProjection = newStableRequested === 'stable-v2' && unstableV2Identity
      ? false : newStableRequested
    const modeStoreNeeded = modeStore?.resolve &&
      (newStableRequested ||
        modeStore.hasStorageFacility?.() === true ||
        modeStore.get?.(session.id) !== undefined ||
        modeStore.hasCommittedWitness?.(session) === true)
    if (modeStoreNeeded) {
      const projection = await modeStore.resolve(
        session, requestedProjection,
      )
      if (projection === 'stable-v2' && unstableV2Identity) {
        if (!payload.signal?.aborted) {
          preserveClaimedMessagesOnBlockedStep(payload.agent, payload.messages ?? [])
        }
        throw new Error(
          'Vision Router stable-v2 cannot prove an image identity. ' +
          'Original pending input was requeued; obtain a durable attachment or ' +
          'message ID instead of changing the committed image-history prefix.',
```

</details>

**依据 2 · 源码核查**：[src/lib/session-image-projection-admission.js:64-87](https://github.com/ysr666/dsh-vision-router/blob/8ec1127048607bd8218d85be98cb84c2e1490cf3/src/lib/session-image-projection-admission.js#L64-L87)

历史不清楚时拦截并有条件保留输入。

<details>
<summary>查看原文（24行）</summary>

```text
      if (projection === 'unknown') {
        // A missing optional sidecar cannot justify rewriting *any* image
        // from a previous stable Session. Pure text turns, however, share
        // identical projection bytes in both formats and may continue safely.
        // Inspect committed raw events as well as the claimed pre-step batch;
        // a current-step-only check would miss a historical image.
        const unverifiedImageHistory = requiresVerifiedImageProjection(
          session, decision?.messages ?? payload.messages ?? [],
          (content) => hasRetainedImage(content),
        )
        if (unverifiedImageHistory) {
          // DSH AgentLoop already claimed the inbox BEFORE this waterfall.
          // Requeue the exact original messages using its public durable Inbox
          // seam before throwing. A bare throw or {kind:'reject'} would consume
          // the human input permanently while stopping the unsafe request.
          // Skip requeue if this turn was explicitly cancelled.
          if (!payload.signal?.aborted) {
            preserveClaimedMessagesOnBlockedStep(payload.agent, payload.messages ?? [])
          }
          throw new Error(
            'Vision Router cannot verify this Session image-history format; ' +
            'restore its DSH storageDomain before continuing an image-bearing request. ' +
            'Original pending input has been retained for retry after recovery.',
          )
```

</details>

**依据 3 · 源码核查**：[cordis.patch.yml:7-9](https://github.com/ysr666/dsh-vision-router/blob/8ec1127048607bd8218d85be98cb84c2e1490cf3/cordis.patch.yml#L7-L9)

官方提供方不由本插件替换。

```text
# 纯增量补丁（issue #34）：不替换/禁用核心行。最低支持 Host 仍保留旧兼容路径；
# batch-attachment 合同的 Host 始终拥有 deepseek-official，插件只提供
# 「+ 自动识图」包装路由，因此这里永远不默认禁用官方 llm-deepseek 行。
```

#### 缺口

- 跨 Host 代际、旧会话和恢复实际未测试。
  **影响**：不能承诺兼容所有会话或已计入缓存节省。
  **进一步探讨**：用合成新旧会话对照附件、失败提示及恢复后再次读取。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 本机 OCR 启用后是否可推断整条链都本机？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

可选引擎安装是独立操作，设置端要有同源条件和已授权操作，下载接受批准公开归档并走校验。作者明确本地 OCR 只影响有选择的文字识别，模型和其它视觉路由仍按其配置执行。本轮保留离线自制图作为最小边界，不安装或调用。

#### 证据与依据

**依据 1 · 源码核查**：[src/lib/optional-ocr-routes.js:53-76](https://github.com/ysr666/dsh-vision-router/blob/8ec1127048607bd8218d85be98cb84c2e1490cf3/src/lib/optional-ocr-routes.js#L53-L76)

操作条件与安装并发错误。

<details>
<summary>查看原文（24行）</summary>

```text
        if (req.method !== 'POST') {
          res.setHeader('Allow', 'GET, POST')
          return respond(res, 405, { ok: false, error: 'method not allowed' })
        }
        const fetchSite = String(req.headers?.['sec-fetch-site'] ?? '')
        if (fetchSite && fetchSite !== 'same-origin' && fetchSite !== 'none')
          return respond(res, 403, { ok: false, error: 'cross-origin OCR operation rejected' })
        if (String(req.headers?.['x-dsh-vision-router-ocr-token'] ?? '') !== token || !token)
          return respond(res, 403, { ok: false, error: 'invalid OCR operation token' })
        let url
        try { url = new URL(req.url, 'http://localhost') }
        catch { return respond(res, 400, { ok: false, error: 'invalid request' }) }
        const engine = url.searchParams.get('engine')
        const action = url.searchParams.get('action')
        if (!['tesseract', 'ppocrv6'].includes(engine) || !['install', 'uninstall', 'download'].includes(action) || (action === 'download' && engine !== 'ppocrv6'))
          return respond(res, 400, { ok: false, error: 'unsupported OCR operation' })
        if (inFlight) return respond(res, 409, { ok: false, error: 'OCR installation already running' })
        inFlight = true
        try {
          const archive = engine === 'ppocrv6' && action === 'install'
            ? await archiveFromRequest(req) : undefined
          const result = await mutate({ engine, action, archive })
          token = tokenFactory()
          return respond(res, 200, result)
```

</details>

**依据 2 · 源码核查**：[src/lib/optional-ocr-engines.js:276-293](https://github.com/ysr666/dsh-vision-router/blob/8ec1127048607bd8218d85be98cb84c2e1490cf3/src/lib/optional-ocr-engines.js#L276-L293)

只允许批准归档和已定义操作。

<details>
<summary>查看原文（18行）</summary>

```text
export async function downloadAndInstallNative({
  entry = approvedNativeArchive(), fetchImpl, install = installNativeBundle,
} = {}) {
  if (!entry) throw Error('native OCR download unavailable: no approved public archive')
  const archive = await downloadVerifiedNativeArchive(entry, { fetchImpl })
  return install(archive)
}
export async function mutateOptionalOcr({ engine, action, archive, adapters = {} }) {
  if (mutating) throw Error('another OCR installation operation is already running')
  if (!['tesseract', 'ppocrv6'].includes(engine) || !['install', 'uninstall', 'download'].includes(action) || (action === 'download' && engine !== 'ppocrv6')) throw Error('invalid OCR operation')
  if (engine === 'ppocrv6' && action === 'install' && !Buffer.isBuffer(archive)) throw Error('a local PP-OCRv6 bundle is required')
  mutating = true
  try {
    if (engine === 'tesseract') {
      return action === 'install' ? await (adapters.installTesseract ?? installTesseract)()
        : await (adapters.uninstallTesseract ?? uninstallTesseract)()
    }
    if (action === 'download') return await (adapters.downloadAndInstallNative ?? downloadAndInstallNative)()
```

</details>

**依据 3 · 作者声明**：[CHANGELOG.md:10-30](https://github.com/ysr666/dsh-vision-router/blob/8ec1127048607bd8218d85be98cb84c2e1490cf3/CHANGELOG.md#L10-L30)

作者列平台和出站边界。

<details>
<summary>查看原文（21行）</summary>

```text
### Optional local OCR / 按需本地 OCR

- **#858 / #862:** PP-OCRv6/ncnn can now be downloaded and installed on demand from the Settings page on macOS ARM64 and Windows x64. The pinned platform-specific npm resources (1.0.0) are independently verified; offline import and safe uninstall remain available. No automatic download, no Python, and no modification to system OCR installations. / 两平台设置页可主动一键下载、安装、识别与卸载；固定资源包校验，保留离线导入，不强制安装，不修改系统组件。
- Harden native archive parsing, provenance, reproducibility, file ownership and damaged-install recovery. / 加强原生归档解析、来源校验、可复现构建及损坏安装清理。

### Session continuity and routing / 会话连续性与路由

- **#888 (#865):** Stable-v2 image projection by default only for verified fresh Sessions; retain historical/fork formats, original attachments and append-only evidence. Preserve Session reasoning/Vision authority, exact replay identity and avoid duplicate DVR dispatch. / 符合条件的新会话采用 stable-v2，保留旧会话与分叉格式、原图和追加式证据，修复会话权限、推理强度及重复调用问题。
- Preserve serialized prefixes on the qualified stock PTC path without weakening Vision OFF; no automatic conversion of Native Sessions and no universal cache-hit or billing claim. / 已验收的原生 PTC 路径保持历史前缀，不降低 OFF 权限、不自动转换 Native 会话、不保证实际计费节省。
- **#882 / #883 / #887 / #889 / #899:** Preserve official DeepSeek native image capability, authenticated Alpha Settings, safe reactive teardown, Vision click intent and unified model-directory presentation for stock and third-party consumers. / 修复官方 DeepSeek 原生图片、Alpha 设置鉴权、热重载、识图开关及第三方模型目录展示（含 Claude Style）。

### Startup and recovery / 启动与修复

- **#894 / #896 / #897:** Batch configuration reads, coalesce invalidation and defer unrelated provider discovery until Settings demand. / 批处理配置读取、合并失效事件、按需发现供应商。
- **#879:** Retire the general-purpose Doctor CLI and network health probes/reports. Keep explicit offline `repair`, `repair-sessions`, read-only `--check`, `upgrade-preflight`, and `downgrade-preflight`; retired Doctor invocations fail without mutation. / 退役旧综合 Doctor，保留独立修复、只读检查与升级/降级预检，旧命令不改动用户数据。
- **#887 (#877):** DVR activation repair is independent of the dshmarket post-update HTTP 500 defect. A market error may be a false failure after successful installation; check the actual version and restart. / DVR 激活故障已修复，市场更新后的误报仍需市场修复；核对实际安装版本并重启。

### Boundaries / 边界

- DSH >=0.2.1-rc.5 <0.3.0-0 and Node >=24.9.0 remain unchanged. Back up before upgrading; downgrade requires a compatible Session reader. Real provider-cache hits/billing, minimum-OS native execution and reporter-specific environments are not established. / 兼容下限不变；升级前备份，降级须核对会话读取能力。真实供应商缓存命中/计费、最低系统实机及原报告者环境不作保证。
- Cloud vision egress policy unchanged. Local OCR is opt-in, not a guarantee that an entire conversation is offline. / 云端传图规则不变，按需本地 OCR 不代表全链路离线。
```

</details>

#### 缺口

- 没有本机引擎与实际网络请求观测。
  **影响**：不能由 OCR 来源判断模型有没有受许可的出站。
  **进一步探讨**：使用离线路由替身区分本地结果和未调用模型。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 采用是否能减少复核同一图片的时间？

**研究主题**：效果与总成本、新假设与验证、采用判断

#### 完整回答

未验证假设：输出明确原附件、投影方式和字段缺失，可减少重开后人工定位。首次需合成图和目标宿主；持续需核 Host 升级、引擎和存储；失败回原图与原生能力。比较定位时间、误读和失败恢复，不使用外部供应商，成本均待测。

#### 证据与依据

**依据 1 · 源码核查**：[src/lib/session-image-projection-admission.js:43-61](https://github.com/ysr666/dsh-vision-router/blob/8ec1127048607bd8218d85be98cb84c2e1490cf3/src/lib/session-image-projection-admission.js#L43-L61)

选图格式后检查身份和保留输入。

<details>
<summary>查看原文（19行）</summary>

```text
    const requestedProjection = newStableRequested === 'stable-v2' && unstableV2Identity
      ? false : newStableRequested
    const modeStoreNeeded = modeStore?.resolve &&
      (newStableRequested ||
        modeStore.hasStorageFacility?.() === true ||
        modeStore.get?.(session.id) !== undefined ||
        modeStore.hasCommittedWitness?.(session) === true)
    if (modeStoreNeeded) {
      const projection = await modeStore.resolve(
        session, requestedProjection,
      )
      if (projection === 'stable-v2' && unstableV2Identity) {
        if (!payload.signal?.aborted) {
          preserveClaimedMessagesOnBlockedStep(payload.agent, payload.messages ?? [])
        }
        throw new Error(
          'Vision Router stable-v2 cannot prove an image identity. ' +
          'Original pending input was requeued; obtain a durable attachment or ' +
          'message ID instead of changing the committed image-history prefix.',
```

</details>

**依据 2 · 源码核查**：[src/lib/optional-ocr-routes.js:53-76](https://github.com/ysr666/dsh-vision-router/blob/8ec1127048607bd8218d85be98cb84c2e1490cf3/src/lib/optional-ocr-routes.js#L53-L76)

引擎准备与失败范围。

<details>
<summary>查看原文（24行）</summary>

```text
        if (req.method !== 'POST') {
          res.setHeader('Allow', 'GET, POST')
          return respond(res, 405, { ok: false, error: 'method not allowed' })
        }
        const fetchSite = String(req.headers?.['sec-fetch-site'] ?? '')
        if (fetchSite && fetchSite !== 'same-origin' && fetchSite !== 'none')
          return respond(res, 403, { ok: false, error: 'cross-origin OCR operation rejected' })
        if (String(req.headers?.['x-dsh-vision-router-ocr-token'] ?? '') !== token || !token)
          return respond(res, 403, { ok: false, error: 'invalid OCR operation token' })
        let url
        try { url = new URL(req.url, 'http://localhost') }
        catch { return respond(res, 400, { ok: false, error: 'invalid request' }) }
        const engine = url.searchParams.get('engine')
        const action = url.searchParams.get('action')
        if (!['tesseract', 'ppocrv6'].includes(engine) || !['install', 'uninstall', 'download'].includes(action) || (action === 'download' && engine !== 'ppocrv6'))
          return respond(res, 400, { ok: false, error: 'unsupported OCR operation' })
        if (inFlight) return respond(res, 409, { ok: false, error: 'OCR installation already running' })
        inFlight = true
        try {
          const archive = engine === 'ppocrv6' && action === 'install'
            ? await archiveFromRequest(req) : undefined
          const result = await mutate({ engine, action, archive })
          token = tokenFactory()
          return respond(res, 200, result)
```

</details>

#### 缺口

- 识别准确率、复核耗时和退出恢复没有实际测量。
  **影响**：不能保证整段验收更快、无外发或兼容全部历史。
  **进一步探讨**：用同一自制截图对照两份会话及本机查看器。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
