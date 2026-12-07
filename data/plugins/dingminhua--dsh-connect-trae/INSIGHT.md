# DSH Connect Trae

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[17e2ccf](https://github.com/dingminhua/dsh-connect-trae/tree/17e2ccf5435d2db59135d7417cb58a410fe6b8ad)

<!-- BEGIN META -->
[![GitHub ★ 317](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=317&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/dingminhua/dsh-connect-trae) [![npm 30d 27,803](https://img.shields.io/static/v1?label=npm+30d&message=27%2C803&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-connect-trae) [![最新发布 2026-12-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-connect-trae)
<!-- END META -->

> **功能**：把本机已授权的 Trae 模型接入 DSH，并显示模型目录与用量信息。

> **亮点**：统一模型选择，并为无目标等拒绝给出可解释的状态。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：目录说明、账号权限和实际账单需要独立核实。[Q03](#research-q03)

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
  - [Q01 · 当前 DSH 在何处见到模型？](#detail-section-11)
  - [Q02 · HTTP 拒绝如何显示？](#detail-section-12)
  - [Q03 · 目录图像和用量分别是什么证据？](#detail-section-13)
  - [Q04 · 怎样试用且可及时停止？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已获 Trae 权限的开发者可在 DSH 选择自己可用的模型。[Q01](#research-q01)

在原官方客户端使用同一个已授权模型并手工整理结果。[Q04](#research-q04)

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

| 能力 | 用途 | 边界 |
| --- | --- | --- |
| 模型入口 | 在 DSH 选定模型 | 真实账号授权 |
| 失败提示 | 区分目标缺失或拒绝 | 后续调用另验 |

**流程与依赖**

| 条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| DSH 与包 | 是 | 宿主适配 | 不可注册 |
| 已授权 Trae 模型 | 是 | 运行所选模型 | 无法提供结果 |

| 阶段 | 动作 | 判据 |
| --- | --- | --- |
| 选择 | 核对一个合法模型 | 目录和授权一致 |
| 验证 | 运行短文本和拒绝样例 | 提示可以解释 |
| 回退 | 使用原入口 | 账单和状态可查 |

**效果与成本**

| 阶段 | 资源 | 人工 | 未知 |
| --- | --- | --- | --- |
| 接入 | 已有账号 | 核对模型和版本 | 未测 |
| 持续 | 账号费用 | 理解拒绝 | 未实测 |
| 退出 | 原客户端 | 确认停用 | 未验 |

| 效果 | 已有 | 待验 |
| --- | --- | --- |
| 选择 | 可配置目录 | 目标模型授权 |
| 失败 | 读取拒绝 | 实机场景 |
| 费用 | 可作对照 | 真实记录 |

> **思考**：目录说明、账号权限和实际账单需要独立核实。[Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：统一模型选择，并为无目标等拒绝给出可解释的状态。[Q01](#research-q01) [Q02](#research-q02)

独立看注册、目录、拒绝与结束状态。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

目录说明、账号权限和实际账单需要独立核实。[Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

仅用一个已有授权的账号验证并保留原入口。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码证明接线与错误路径，未运行任何账号。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、src/catalog.ts、src/client/AccountPool.tsx、src/client/pool-failure.ts、src/index.ts、src/web-status.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包的模型适配及单账号界面状态。
- 下一步：固定树静态核验，未验证真实账号或费用。

**分析版本**

- **仓库**：[dingminhua/dsh-connect-trae](https://github.com/dingminhua/dsh-connect-trae)
- **版本号**：4.19.10（[固定提交 17e2ccf](https://github.com/dingminhua/dsh-connect-trae/tree/17e2ccf5435d2db59135d7417cb58a410fe6b8ad)）
- **版本日期**：2026-12-05（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

如果状态准确且所选模型明确，宿主接入应降低操作切换；反之保留原客户端。[Q04](#research-q04)

固定树静态核验，未验证真实账号或费用。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 122 | 21355 | — | — | 345057 |
| .js | source | 1 | 21 | 17 | 2 | — |
| .mjs | source | 26 | 3609 | 2601 | 859 | — |
| .ts | source | 81 | 24676 | 12286 | 11413 | — |
| .tsx | source | 16 | 9534 | 5646 | 3744 | — |
| .ts | test | 83 | 19633 | 14300 | 4000 | — |
| .tsx | test | 39 | 11677 | 7540 | 3012 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-07），可前往 [GitHub Issues](https://github.com/dingminhua/dsh-connect-trae/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：已获授权的单账号使用者能否从 DSH 使用模型，并区分当前模型、拒绝和实际花费？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 当前 DSH 在何处见到模型？

**研究主题**：场景与需求、贡献与相对优势、依赖、兼容与流程

#### 完整回答

已获 Trae 权限且正在用 DSH 的人，可在宿主模型选择器试用自己的模型，省去常见的手工切换。Cordis 挂载根模块，Host 依模型面板登记 adapter 与模型发现，配置目录再展示已知模型。加入目录不能证明账号可访问任何特定模型，仍看实际授权。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:1-4](https://github.com/dingminhua/dsh-connect-trae/blob/17e2ccf5435d2db59135d7417cb58a410fe6b8ad/cordis.patch.yml#L1-L4)

实际挂载

```text
# Register the Trae provider without changing the profile's default model.
- insert:
    - id: dsh-connect-trae
      name: dsh-connect-trae
```

**依据 2 · 源码核查**：[src/index.ts:2566-2579](https://github.com/dingminhua/dsh-connect-trae/blob/17e2ccf5435d2db59135d7417cb58a410fe6b8ad/src/index.ts#L2566-L2579)

注册 adapter 与模型发现

<details>
<summary>查看原文（14行）</summary>

```text
        }
        // Always register the route first: an empty INITIAL registration is
        // invalid (`INVALID_ADAPTER`), while `replace([])` on a live one is
        // explicitly legal. `syncRegionRegistration` below then withdraws the
        // route for a panel the user has switched off, in the same synchronous
        // section, so nothing observes the transient route.
        registration[panel].adapters.push({ provider, handle: ctx.llm.registerAdapter([provider], trae.adapter) })
      }
      ctx.llm.registerModelDiscovery(settingsNs, async (request, signal) => {
        const panel = panelOfProvider(request.provider ?? '')
        if (panel === undefined) return []
        // A switched-off panel advertises nothing: its route is withdrawn, so
        // this is defence in depth against a stale model-picker refresh.
        if (!regionEnabled(current(), panel)) return []
```

</details>

**依据 3 · 源码核查**：[src/index.ts:2612-2623](https://github.com/dingminhua/dsh-connect-trae/blob/17e2ccf5435d2db59135d7417cb58a410fe6b8ad/src/index.ts#L2612-L2623)

可配置模型目录

<details>
<summary>查看原文（12行）</summary>

```text
        }))
      })
      registration.cn.directory = ctx.llm.registerConfigurableProviders(TRAE_PANELS.map(panel => ({
        provider: providerOfPanel(panel),
        displayName: displayNameOfTraeProvider(providerOfPanel(panel)),
        settingsNs,
        settingsPath: [],
        declared: false,
      })))
      // Converge both regions on the saved state: a region switched off while
      // the harness was down is withdrawn here, before the startup seed below.
      syncRegionRegistration(current())
```

</details>

#### 缺口

- 目标 DSH 和单账号的实际模型列表与连通性。
  **影响**：不能用编译或目录声明代替模型验证。
  **进一步探讨**：仅用本人已授权模型验证文本调用。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · HTTP 拒绝如何显示？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

Host 按已保存设置和目录解析单一目标，区别目录里找不到、目标已过时和可出结果。设置页在读取流前先检查 HTTP 成功，再有选择地从 JSON 错误取 reason。此前可能把拒绝体误读作未返回任何行；当前早检查能解释缺目标。它保证的是特定客户端错误分支可以表达原因，目标后续流式失败和付费仍需看各自回执。

#### 证据与依据

**依据 1 · 源码核查**：[src/web-status.ts:1717-1753](https://github.com/dingminhua/dsh-connect-trae/blob/17e2ccf5435d2db59135d7417cb58a410fe6b8ad/src/web-status.ts#L1717-L1753)

目录目标丢失和拒绝响应

<details>
<summary>查看原文（37行）</summary>

```text
        if (single !== undefined && accountId !== undefined) {
          // The row's own test button names ONE account; it uses the same target
          // model the batch would, so the two answers stay comparable.
          const catalog = pool.catalog?.(panel) ?? []
          const resolved = resolveTargetModel(catalog, targetModelId)
          if (resolved.modelId === undefined) {
            return json(res, 409, {
              action,
              reason: resolved.source === 'stale' ? 'stale-target' : 'no-target-model',
              error: resolved.source === 'stale'
                ? 'the saved test model is no longer offered by this panel'
                : 'no free model is available to test against',
            })
          }
          modelId = resolved.modelId
        }
        if (single !== undefined && accountId !== undefined) {
          try {
            const row = await single(panel, accountId)
            // `testOne` answers `undefined` for a MISSING TARGET MODEL — the
            // Host re-resolves the model against its own catalog (which a
            // discovery may have replaced since this route's check above) and
            // returns early when it finds nothing to probe with. It does NOT
            // mean "unknown account": that case throws, and reaches `failJson`
            // below. Reading both as 404 told the user their own account did
            // not exist, and the card then flattened the body into "the pool
            // answered nothing usable" — three wrong statements for one
            // missing model.
            if (row === undefined) {
              return json(res, 409, {
                action,
                reason: 'no-target-model',
                error: 'no free model is available to test against',
              })
            }
            return json(res, 200, { rows: [poolTestRowViewOf(row)] })
          } catch (error: unknown) {
```

</details>

**依据 2 · 源码核查**：[src/client/AccountPool.tsx:434-447](https://github.com/dingminhua/dsh-connect-trae/blob/17e2ccf5435d2db59135d7417cb58a410fe6b8ad/src/client/AccountPool.tsx#L434-L447)

非 2xx 先解析为拒绝

<details>
<summary>查看原文（14行）</summary>

```text
    const controller = new AbortController()
    const timer = setTimeout(() => { controller.abort() }, POOL_TEST_TIMEOUT_MS)
    try {
      const response = await fetch(resolveRequestUrl(withTraePoolAction(panel, 'test')), { method: 'POST', signal: controller.signal })
      // Checked BEFORE the stream is read. A refusal (409 no-target-model, 403,
      // 503) carries a plain JSON body, and feeding that to the NDJSON reader
      // yielded zero lines — which the caller then reported as "the pool
      // answered nothing usable", discarding the reason the route had just
      // given. Every sibling request in this file already does this.
      if (!response.ok) throw new Error(await poolFailureOf(t, response))
      const seen = new Set<string>()
      let sawAny = false
      // Streamed, so each finished account lands while the rest still run.
      for await (const line of testLinesOf(response)) {
```

</details>

**依据 3 · 源码核查**：[src/client/pool-failure.ts:116-126](https://github.com/dingminhua/dsh-connect-trae/blob/17e2ccf5435d2db59135d7417cb58a410fe6b8ad/src/client/pool-failure.ts#L116-L126)

读取理由而非作为数据流

<details>
<summary>查看原文（11行）</summary>

```text
export async function poolFailureOf(t: T, response: Response): Promise<string> {
  const body = await response.json().catch(() => undefined) as
    | { reason?: unknown, error?: unknown }
    | undefined
  return poolFailureText(t, {
    status: response.status,
    ...typeof body?.reason === 'string' ? { reason: body.reason } : {},
    ...typeof body?.error === 'string' ? { error: body.error } : {},
    bodyUnreadable: body === undefined,
  })
}
```

</details>

#### 缺口

- 真实账号和 Host 并发更新时的显示未回放。
  **影响**：精确归因有源码支持，真实错误组合仍未知。
  **进一步探讨**：用已获授权测试实例检查缺目标和正常连接。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 目录图像和用量分别是什么证据？

**研究主题**：缺陷与关键质疑、工程质量与复用、效果与总成本

#### 完整回答

选模型时能看到目录的输入模态和推理强度，来源可能是适配层转换或配置，不等于本账号的运行结果。实现对非成功状态的提示不构成计费信息。采用者要在选定身份内按授权范围验证一个模型的简单文本及必要附件，并将用量跟官方记录对齐。模型目录变更时先判断是否仍提供目标，然后再谈费用比较。

#### 证据与依据

**依据 1 · 源码核查**：[src/catalog.ts:600-619](https://github.com/dingminhua/dsh-connect-trae/blob/17e2ccf5435d2db59135d7417cb58a410fe6b8ad/src/catalog.ts#L600-L619)

把上游模态和推理信息投影到目录

<details>
<summary>查看原文（20行）</summary>

```text
      ...activityDiscount === undefined ? {} : { activityDiscount },
      input: ['text'],
      // The wire's `model_detail_list[].max_tokens` — the ONLY place upstream
      // publishes the max OUTPUT cap. The Remote directory has no such field, so
      // a row keeps `maxTokens` absent when it maps to no wire config. Dropped
      // here until issue #42: every CN model card read as blank "最大输出" even
      // though all 80 wire configs carry the value.
      ...wireModel?.maxTokens === undefined ? {} : { maxTokens: wireModel.maxTokens },
      // Trae's own answer to "does this model read images". Carried through so
      // `applyImageSelection` can union it with the user's opt-ins (issue #16);
      // `input` stays text here and is decided by that single later pass.
      ...model.multimodal === undefined ? {} : { multimodal: model.multimodal },
      reasoningSupported: model.reasoningSupported,
      ...model.reasoning === undefined ? {} : {
        reasoning: model.reasoning,
        reasoningEfforts: wireEffortsOf(model.reasoning.supported),
      },
      ...wireModel !== undefined && wireModel.id !== '' && wireModel.id !== model.id ? { wireConfigName: wireModel.id } : {},
      ...wireFunction === undefined ? {} : { wireFunction },
      // No wire match at all: the bridge has no `config_name` upstream will
```

</details>

**依据 2 · 源码核查**：[src/catalog.ts:900-914](https://github.com/dingminhua/dsh-connect-trae/blob/17e2ccf5435d2db59135d7417cb58a410fe6b8ad/src/catalog.ts#L900-L914)

目录合并后的模型元数据

<details>
<summary>查看原文（15行）</summary>

```text
      // judge it at paint time; it is display data only and never affects what
      // DSH is told about the model.
      ...model.activityDiscount === undefined ? {} : { activityDiscount: model.activityDiscount },
      // See mergeTraeModelSources: the upstream flag travels with the row so the
      // one later image pass can union it with the user's explicit opt-ins.
      ...model.multimodal === undefined ? {} : { multimodal: model.multimodal },
      // The directory group the model was discovered under (see
      // TraeDiscoveredModel.function) — carried as `wireFunction` so the bridge
      // replays the model's own function even without a wire roster.
      ...model.function === undefined ? {} : { wireFunction: model.function },
      reasoningSupported: model.reasoningSupported,
      ...model.reasoning === undefined ? {} : {
        reasoning: model.reasoning,
        reasoningEfforts: wireEffortsOf(model.reasoning.supported),
      },
```

</details>

**依据 3 · 源码核查**：[src/web-status.ts:1720-1731](https://github.com/dingminhua/dsh-connect-trae/blob/17e2ccf5435d2db59135d7417cb58a410fe6b8ad/src/web-status.ts#L1720-L1731)

失效模型报价前的明确拒绝

<details>
<summary>查看原文（12行）</summary>

```text
          const catalog = pool.catalog?.(panel) ?? []
          const resolved = resolveTargetModel(catalog, targetModelId)
          if (resolved.modelId === undefined) {
            return json(res, 409, {
              action,
              reason: resolved.source === 'stale' ? 'stale-target' : 'no-target-model',
              error: resolved.source === 'stale'
                ? 'the saved test model is no longer offered by this panel'
                : 'no free model is available to test against',
            })
          }
          modelId = resolved.modelId
```

</details>

#### 缺口

- 目标模型多模态的实际支持与账号计费未知。
  **影响**：不能按目录或 UI 估成本和兼容性。
  **进一步探讨**：只做已获授权的少量请求，查看账号侧记录。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样试用且可及时停止？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

在同一正常账号内，用官方客户端与 DSH 的适配器运行相同无敏感文本，记录选择的模型、最新授权、返回和退出。假设少做软件切换且错误更可定位；如实际模型不可确认、拒绝提示不明或维护负担增加，就回到官方客户端。独立试点避免把账户管理与模型有效性混成一个指标。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:2566-2579](https://github.com/dingminhua/dsh-connect-trae/blob/17e2ccf5435d2db59135d7417cb58a410fe6b8ad/src/index.ts#L2566-L2579)

实际适配器入口

<details>
<summary>查看原文（14行）</summary>

```text
        }
        // Always register the route first: an empty INITIAL registration is
        // invalid (`INVALID_ADAPTER`), while `replace([])` on a live one is
        // explicitly legal. `syncRegionRegistration` below then withdraws the
        // route for a panel the user has switched off, in the same synchronous
        // section, so nothing observes the transient route.
        registration[panel].adapters.push({ provider, handle: ctx.llm.registerAdapter([provider], trae.adapter) })
      }
      ctx.llm.registerModelDiscovery(settingsNs, async (request, signal) => {
        const panel = panelOfProvider(request.provider ?? '')
        if (panel === undefined) return []
        // A switched-off panel advertises nothing: its route is withdrawn, so
        // this is defence in depth against a stale model-picker refresh.
        if (!regionEnabled(current(), panel)) return []
```

</details>

**依据 2 · 源码核查**：[src/web-status.ts:1717-1753](https://github.com/dingminhua/dsh-connect-trae/blob/17e2ccf5435d2db59135d7417cb58a410fe6b8ad/src/web-status.ts#L1717-L1753)

可检验错误状态

<details>
<summary>查看原文（37行）</summary>

```text
        if (single !== undefined && accountId !== undefined) {
          // The row's own test button names ONE account; it uses the same target
          // model the batch would, so the two answers stay comparable.
          const catalog = pool.catalog?.(panel) ?? []
          const resolved = resolveTargetModel(catalog, targetModelId)
          if (resolved.modelId === undefined) {
            return json(res, 409, {
              action,
              reason: resolved.source === 'stale' ? 'stale-target' : 'no-target-model',
              error: resolved.source === 'stale'
                ? 'the saved test model is no longer offered by this panel'
                : 'no free model is available to test against',
            })
          }
          modelId = resolved.modelId
        }
        if (single !== undefined && accountId !== undefined) {
          try {
            const row = await single(panel, accountId)
            // `testOne` answers `undefined` for a MISSING TARGET MODEL — the
            // Host re-resolves the model against its own catalog (which a
            // discovery may have replaced since this route's check above) and
            // returns early when it finds nothing to probe with. It does NOT
            // mean "unknown account": that case throws, and reaches `failJson`
            // below. Reading both as 404 told the user their own account did
            // not exist, and the card then flattened the body into "the pool
            // answered nothing usable" — three wrong statements for one
            // missing model.
            if (row === undefined) {
              return json(res, 409, {
                action,
                reason: 'no-target-model',
                error: 'no free model is available to test against',
              })
            }
            return json(res, 200, { rows: [poolTestRowViewOf(row)] })
          } catch (error: unknown) {
```

</details>

**依据 3 · 源码核查**：[src/client/AccountPool.tsx:434-447](https://github.com/dingminhua/dsh-connect-trae/blob/17e2ccf5435d2db59135d7417cb58a410fe6b8ad/src/client/AccountPool.tsx#L434-L447)

用户能看到非成功分支

<details>
<summary>查看原文（14行）</summary>

```text
    const controller = new AbortController()
    const timer = setTimeout(() => { controller.abort() }, POOL_TEST_TIMEOUT_MS)
    try {
      const response = await fetch(resolveRequestUrl(withTraePoolAction(panel, 'test')), { method: 'POST', signal: controller.signal })
      // Checked BEFORE the stream is read. A refusal (409 no-target-model, 403,
      // 503) carries a plain JSON body, and feeding that to the NDJSON reader
      // yielded zero lines — which the caller then reported as "the pool
      // answered nothing usable", discarding the reason the route had just
      // given. Every sibling request in this file already does this.
      if (!response.ok) throw new Error(await poolFailureOf(t, response))
      const seen = new Set<string>()
      let sawAny = false
      // Streamed, so each finished account lands while the rest still run.
      for await (const line of testLinesOf(response)) {
```

</details>

#### 缺口

- 效率与费用没有同版实测。
  **影响**：只限明确授权的单账号试用。
  **进一步探讨**：用同一个短问题，比对正常与失败路径。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
