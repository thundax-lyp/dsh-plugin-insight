# dsh-mask

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[285edf8](https://github.com/PerryLink/dsh-mask/tree/285edf8eda88f439bf70b686d1187517606cdfaf)

<!-- BEGIN META -->
[![GitHub ★ 21](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=21&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/PerryLink/dsh-mask) [![npm 30d 4,428](https://img.shields.io/static/v1?label=npm+30d&message=4%2C428&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mask) [![最新发布 2026-11-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mask)
<!-- END META -->

> **功能**：按匹配规则在 DSH 消息和工具回传文本中替换敏感字段，并允许将会话占位符还原到本地文件。

> **亮点**：将规则替换加入宿主的模型消息与工具结果接线，角色分开保留映射和可审计计数。[Q01](#research-q01)

> **主要限制**：恢复冷载与首次重新遮罩不同，旧映射可能被替换；工具开始前和非文本数据不受结果钩子覆盖。[Q01](#research-q01) [Q02](#research-q02)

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
  - [Q01 · 文本在什么位置被替换，哪些数据路径独立？](#detail-section-11)
  - [Q02 · 重启或淘汰后能否用旧占位符回到原值？](#detail-section-12)
  - [Q03 · 显式恢复写到哪里，挂载或落盘故障如何表现？](#detail-section-13)
  - [Q04 · 何种条件下应先试用，何时保留人工预处理？](#detail-section-14)
  - [Q05 · 如何验证映射冷载及冲突识别能提高恢复可信度？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要让 DSH 整理含格式化个人字段的低敏文本、且手部预处理反复出现的用户。[Q01](#research-q01)

在应用外预处理后只粘贴已脱敏文本，或使用既有规则网关。前者交互更费人工，但敏感字段不会先到宿主进程。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 消息前遮罩 | 对配置规则匹配的文本替换 | 仅已接入的宿主事件 |
| 工具返回遮罩 | 替换回传的文本 | 工具入参及执行阶段另行核对 |
| 显式恢复 | 将已知占位符写入本地文件 | 仅当前会话映射，旧值恢复待验 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| DSH commands 与生命周期钩子 | 必需 | 加载命令及模型消息重写 | 无法挂载对应能力 |
| storageDomain | 持久恢复需要 | 保留会话映射 | 退为内存状态或持久化告警 |
| 宿主可控的本地文件目录 | 恢复必需 | 明文写入受限文件 | 拒绝交付并通过命令报错 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 1 | 在独立 profile 配置覆盖范围和恢复位置 | 合成文本替换预期类别 |
| 2 | 用合成数据核对模型与宿主日志 | 既有处理路径满足要求才考虑采用 |
| 3 | 必要时检查明文恢复文件 | 核对会话、映射和权限，不确定时用原安全副本 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 未量化 | 配置规则、宿主与存储 | 复杂文本需额外查 |
| 持续 | 本机映射/文件空间未测 | 检查漏检和保留策略 | 工具执行不由钩子约束 |
| 失败恢复 | 未量化 | 保留原安全副本并分清旧映射 | 重启还原根因需验证 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 自动替换 | 有两条具体钩子 | 真实漏检和宿主全日志影响 |
| 可逆恢复 | 明确文件交付命令 | 跨重启、淘汰和高并发连续性 |
| 可观察性 | 发送脱敏计数与类型 | 所有宿主版本支持事件写入 |

> **思考**：恢复冷载与首次重新遮罩不同，旧映射可能被替换；工具开始前和非文本数据不受结果钩子覆盖。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：将规则替换加入宿主的模型消息与工具结果接线，角色分开保留映射和可审计计数。[Q01](#research-q01)

两条宿主钩子与恢复服务各自维护作用域。持久化异步使遮罩可继续，但映射冷载分支不共享。恢复文件采用显式检查且失败不改用日志回显。

<a id="detail-section-5"></a>

### 1.4 主要限制

恢复冷载与首次重新遮罩不同，旧映射可能被替换；工具开始前和非文本数据不受结果钩子覆盖。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

先用合成值核对模型、日志和文件；保留受控原始资料，不以映射恢复代替备份。发现多处未覆盖或旧映射不可信时，继续在宿主外预处理。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码确认两个作用点和显式本地文件恢复。没有验证宿主日志写入顺序、可靠脱敏率与旧映射安全恢复。

- 已检查：作者 README、包清单、源码路径 README.md、package.json、cordis.patch.yml、index.mjs、lib/store.mjs、lib/mask.mjs、lib/strip.mjs、lib/deliver.mjs 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码，未执行插件。对会话全日志、生效范围及平台权限不作实测确认。
- 下一步：用合成文本验证模型、工具、日志、重启、逐出和权限文件，测出会话身份及错误返回。

**分析版本**

- **仓库**：[PerryLink/dsh-mask](https://github.com/PerryLink/dsh-mask)
- **版本号**：0.2.29（[固定提交 285edf8](https://github.com/PerryLink/dsh-mask/tree/285edf8eda88f439bf70b686d1187517606cdfaf)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可检验在重新遮罩前加载并验证映射代际是否减少旧占位符误还原，尚未实现。[Q05](#research-q05)

用合成文本验证模型、工具、日志、重启、逐出和权限文件，测出会话身份及错误返回。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 16 | 2922 | — | — | 32453 |
| .mjs | source | 19 | 2065 | 1293 | 615 | — |
| .mjs | test | 11 | 1695 | 1208 | 349 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-03），可前往 [GitHub Issues](https://github.com/PerryLink/dsh-mask/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：处理带可识别格式个人信息的 DSH 使用者能否少一次人工替换，同时避免把模型文本、工具执行与可逆恢复混为一谈？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 文本在什么位置被替换，哪些数据路径独立？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

面向需把工单或文档片段中的电话号码、邮箱等格式化字段交给模型的用户。比粘贴前手工替换，插件对配置范围内的消息自动替换并保留会话映射。在 agent/pre-step 先取下游 enter 决策，才替换决定传给后续模型步骤的文本；未挂作用域、无会话或其他决策则按原返回。工具范围在 post-execute 后处理结果文本，其工具入参和工具执行期间对外通信不由这个处理器保护。会话记录由宿主写入顺序及其他插件决定，源码只能支持这两个注册位置的重写，不能据此推广到所有日志、附件和传输。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:41-47](https://github.com/PerryLink/dsh-mask/blob/285edf8eda88f439bf70b686d1187517606cdfaf/README.md#L41-L47)

作者描述用途与输出；全日志声明需另区分。

```text
## 它是什么

![dsh-mask 真实终端运行](https://raw.githubusercontent.com/PerryLink/dsh-mask/main/docs/assets/dsh-mask-demo.gif)

*本仓库一次真实运行的动图回放。*

发消息给模型之前，`dsh-mask` 先把里面的电话、邮箱、身份证、银行卡、密钥换成 `<PHONE_1>` 这样的占位符——模型看到的、会话日志记下的，都只有占位符。真正的原文只存在主机侧的恢复表里（内存 + 受控的 `dsh_mask` 存储域），随时可以调用 `/mask restore` 显式取回：原文以 `0600` 权限的文件交付，路径才进日志。纯正则、零依赖、无网络请求。
```

**依据 2 · 源码核查**：[index.mjs:361-386](https://github.com/PerryLink/dsh-mask/blob/285edf8eda88f439bf70b686d1187517606cdfaf/index.mjs#L361-L386)

模型前的消息 hook。

<details>
<summary>查看原文（26行）</summary>

```text
  // --- agent/pre-step 遮罩（waterfall：先 next() 取下游决策，再遮罩其消息）。
  if (resolved.scope.includes(SCOPES.MESSAGES)) {
    ctx.on('agent/pre-step', async ({ agent, messages }, next) => {
      if (!runtimeEnabled) return next()
      const decision = await next()
      if (decision.kind !== 'enter') return decision
      const sessionId = agent?.session?.id
      if (sessionId === undefined || sessionId === null || sessionId === '') return decision
      const stripper = store.stripperFor(sessionId)
      const before = stripper.stats()
      const { messages: maskedMessages, replaced } = maskMessages(decision.messages, stripper)
      if (replaced === 0) return decision
      const after = stripper.stats()
      const distribution = {}
      for (const [label, count] of Object.entries(after.distribution)) {
        const delta = count - (before.distribution[label] ?? 0)
        if (delta > 0) distribution[label] = delta
      }
      void store.persist(sessionId)
      maybeAppendSessionEvent(agent.session, SESSION_EVENTS.APPLIED, {
        sessionId,
        replaced,
        distribution,
      }, eventGate, warn)
      return { kind: 'enter', messages: maskedMessages }
    })
```

</details>

**依据 3 · 源码核查**：[index.mjs:389-416](https://github.com/PerryLink/dsh-mask/blob/285edf8eda88f439bf70b686d1187517606cdfaf/index.mjs#L389-L416)

可选的工具结果 hook，入参与执行范围独立。

<details>
<summary>查看原文（28行）</summary>

```text
  // --- tools/post-execute 遮罩（scope: tools）：工具结果 text 块里的 PII 在回喂模型
  // 与落盘前脱敏为占位符。工具入参本身无法在 pre-execute 改写（上游契约），故 tools
  // 作用域落在结果这一可改写的模型可见面（见 ARCHITECTURE.md）。
  if (resolved.scope.includes(SCOPES.TOOLS)) {
    ctx.on('tools/post-execute', async (exec, result, next) => {
      if (!runtimeEnabled) return next()
      const decision = await next()
      if (decision.kind !== 'accept') return decision
      const sessionId = exec?.agent?.session?.id
      if (sessionId === undefined || sessionId === null || sessionId === '') return decision
      const stripper = store.stripperFor(sessionId)
      const before = stripper.stats()
      const { blocks: maskedBlocks, replaced } = maskContentBlocks(result.content, stripper)
      if (replaced === 0) return decision
      const after = stripper.stats()
      const distribution = {}
      for (const [label, count] of Object.entries(after.distribution)) {
        const delta = count - (before.distribution[label] ?? 0)
        if (delta > 0) distribution[label] = delta
      }
      void store.persist(sessionId)
      maybeAppendSessionEvent(exec.agent?.session, SESSION_EVENTS.APPLIED, {
        sessionId,
        replaced,
        distribution,
      }, eventGate, warn)
      return { kind: 'accept', content: maskedBlocks }
    })
```

</details>

**依据 4 · 源码核查**：[lib/mask.mjs:19-41](https://github.com/PerryLink/dsh-mask/blob/285edf8eda88f439bf70b686d1187517606cdfaf/lib/mask.mjs#L19-L41)

重写处理消息文本所在的字段。

<details>
<summary>查看原文（23行）</summary>

```text
export function maskMessage(message, stripper) {
  if (message === null || typeof message !== 'object' || !Array.isArray(message.content)) {
    return { message, replaced: 0 }
  }
  let replaced = 0
  let changed = false
  const content = message.content.map((block) => {
    if (block === null || typeof block !== 'object' || !TEXT_BLOCK_TYPES.has(block.type) || typeof block.text !== 'string') {
      return block
    }
    const result = stripper.stripInto(block.text)
    if (result.replaced > 0) {
      replaced += result.replaced
      changed = true
    }
    return { ...block, text: result.text }
  })
  if (!changed) return { message, replaced: 0 }
  return { message: { ...message, content }, replaced }
}

/**
 * 遮罩消息数组，返回遮罩后数组与总替换数。
```

</details>

**依据 5 · 源码核查**：[lib/mask.mjs:62-78](https://github.com/PerryLink/dsh-mask/blob/285edf8eda88f439bf70b686d1187517606cdfaf/lib/mask.mjs#L62-L78)

内容块只处理相应文本形状。

<details>
<summary>查看原文（17行）</summary>

```text
export function maskContentBlocks(blocks, stripper) {
  if (!Array.isArray(blocks)) return { blocks, replaced: 0 }
  let replaced = 0
  let changed = false
  const masked = blocks.map((block) => {
    if (block === null || typeof block !== 'object' || !TEXT_BLOCK_TYPES.has(block.type) || typeof block.text !== 'string') {
      return block
    }
    const result = stripper.stripInto(block.text)
    if (result.replaced > 0) {
      replaced += result.replaced
      changed = true
    }
    return { ...block, text: result.text }
  })
  if (!changed) return { blocks, replaced: 0 }
  return { blocks: masked, replaced }
```

</details>

#### 缺口

- 缺宿主真实消息及日志写入顺序
  **影响**：排除不了插件作用点前已有原文记录
  **进一步探讨**：用合成数据追客户端、日志和模型请求位置，分别记录各边界。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 重启或淘汰后能否用旧占位符回到原值？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

正常同一内存实例会共享占位符重写状态。持久化是尽力而为，遮罩路径异步写回且不等待成功。恢复时只有内存脱敏器缺失才从 storageDomain 读；普通遮罩取得脱敏器时，内存缺失会先新建而不加载已持久映射。若重开旧会话后先发生新的遮罩，代码可能重用早期占位符编号、写回新映射，导致既有文档或历史引用无法正确恢复。这个推论来自读写分支与计数初始状态，未在宿主重现。因此只把恢复视为当前会话短期辅助，不能作为唯一资料备份或身份确认凭据。

#### 证据与依据

**依据 1 · 源码核查**：[index.mjs:367-385](https://github.com/PerryLink/dsh-mask/blob/285edf8eda88f439bf70b686d1187517606cdfaf/index.mjs#L367-L385)

遮罩直接拿 stripper 并从主流程异步持久化。

<details>
<summary>查看原文（19行）</summary>

```text
      const sessionId = agent?.session?.id
      if (sessionId === undefined || sessionId === null || sessionId === '') return decision
      const stripper = store.stripperFor(sessionId)
      const before = stripper.stats()
      const { messages: maskedMessages, replaced } = maskMessages(decision.messages, stripper)
      if (replaced === 0) return decision
      const after = stripper.stats()
      const distribution = {}
      for (const [label, count] of Object.entries(after.distribution)) {
        const delta = count - (before.distribution[label] ?? 0)
        if (delta > 0) distribution[label] = delta
      }
      void store.persist(sessionId)
      maybeAppendSessionEvent(agent.session, SESSION_EVENTS.APPLIED, {
        sessionId,
        replaced,
        distribution,
      }, eventGate, warn)
      return { kind: 'enter', messages: maskedMessages }
```

</details>

**依据 2 · 源码核查**：[lib/store.mjs:35-42](https://github.com/PerryLink/dsh-mask/blob/285edf8eda88f439bf70b686d1187517606cdfaf/lib/store.mjs#L35-L42)

内存未命中直接初始化。

```text
  stripperFor(sessionId) {
    let stripper = this.strippers.get(sessionId)
    if (stripper === undefined) {
      stripper = createStripper({ entities: this.entities, maxEntries: this.maxEntries })
      this.strippers.set(sessionId, stripper)
      this._pruneSessions()
    }
    return stripper
```

**依据 3 · 源码核查**：[lib/store.mjs:95-118](https://github.com/PerryLink/dsh-mask/blob/285edf8eda88f439bf70b686d1187517606cdfaf/lib/store.mjs#L95-L118)

恢复路径才冷加载；持久层以当前映射整表写入。

<details>
<summary>查看原文（24行）</summary>

```text
  async _stripperForRestore(sessionId) {
    let stripper = this.strippers.get(sessionId)
    if (stripper === undefined && this.persistEnabled && this.domainPromise !== null) {
      stripper = await this._load(sessionId)
    }
    return stripper
  }

  /**
   * 持久化会话映射到 storageDomain（尽力而为；失败仅上报，绝不阻断遮罩）。
   * @param {string} sessionId - 会话 id。
   * @returns {Promise<void>}
   */
  async persist(sessionId) {
    if (!this.persistEnabled || this.domainPromise === null) return
    const stripper = this.strippers.get(sessionId)
    if (stripper === undefined) return
    try {
      const domain = await this.domainPromise
      const table = domain.table(RESTORE_TABLE)
      await table.put(sessionId, { sessionId, entries: stripper.mapping(), updatedAt: Date.now() })
    } catch (error) {
      this.onError(registryUnavailable(error instanceof Error ? error.message : String(error)))
    }
```

</details>

**依据 4 · 源码核查**：[lib/store.mjs:126-147](https://github.com/PerryLink/dsh-mask/blob/285edf8eda88f439bf70b686d1187517606cdfaf/lib/store.mjs#L126-L147)

读取与按容量淘汰。

<details>
<summary>查看原文（22行）</summary>

```text
  async _load(sessionId) {
    try {
      const domain = await this.domainPromise
      const record = await domain.table(RESTORE_TABLE).get(sessionId)
      if (record === undefined || record.entries === undefined) return undefined
      const stripper = createStripper({ entities: this.entities, maxEntries: this.maxEntries })
      stripper.loadMapping(record.entries)
      this.strippers.set(sessionId, stripper)
      this._pruneSessions()
      return stripper
    } catch (error) {
      this.onError(registryUnavailable(error instanceof Error ? error.message : String(error)))
      return undefined
    }
  }

  /** 会话数超限时逐出最久未用（映射仍在领域，restore 按需回载）。 */
  _pruneSessions() {
    while (this.strippers.size > this.maxSessions) {
      const oldest = this.strippers.keys().next().value
      this.strippers.delete(oldest)
    }
```

</details>

**依据 5 · 源码核查**：[lib/strip.mjs:79-89](https://github.com/PerryLink/dsh-mask/blob/285edf8eda88f439bf70b686d1187517606cdfaf/lib/strip.mjs#L79-L89)

新实例占位符计数从空开始。

<details>
<summary>查看原文（11行）</summary>

```text
  /** 清空占位符计数、映射与统计（每次单次 strip 前调用）。 */
  reset() {
    /** @type {Map<string, number>} 标签 -> 已生成占位符数（单调递增，保证跨请求唯一）。 */
    this.counter = new Map()
    /** @type {Map<string, string>} 占位符 -> 原文（还原用）。 */
    this.placeholderMap = new Map()
    /** @type {Map<string, string>} 原文 -> 占位符（相同原文复用）。 */
    this.valueMap = new Map()
    this.totalReplaced = 0
    /** @type {Map<string, number>} 标签 -> 累计替换次数（审计分布）。 */
    this.distribution = new Map()
```

</details>

#### 缺口

- 重启后首次操作的宿主复现实证缺失
  **影响**：错误恢复推论需要用合成状态复查
  **进一步探讨**：用两个虚构不同值保留同会话，在重启、容量淘汰及不同首个动作下对照恢复。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 显式恢复写到哪里，挂载或落盘故障如何表现？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

挂载依赖宿主 commands 服务；可选 storageDomain 缺失时仍能替换，但重启无法靠内存还原。恢复只读当前会话映射，未命中不写盘；匹配时写入按会话固定的文件，并在结果中给路径与占位符。目录采用拒绝符号链接和约束属主的检查，文件用受限 mode 写入，已有目录和文件另收紧权限。文件可能继续留存并被后续恢复覆盖；不能把文件路径没有原值等同于这份明文被自动清理。遇到文件交付失败时命令报告错误，不将原文改走结果文案。平台访问控制、宿主隔离和本地备份范围仍需验证。

#### 证据与依据

**依据 1 · 源码核查**：[index.mjs:316-347](https://github.com/PerryLink/dsh-mask/blob/285edf8eda88f439bf70b686d1187517606cdfaf/index.mjs#L316-L347)

域打开失败可见，缺服务降级为内存。

<details>
<summary>查看原文（32行）</summary>

```text
export function apply(ctx, config = {}) {
  const resolved = resolveConfig(config)
  if (resolved.enabled === false) return

  const logger = ctx.logger(PLUGIN_NAME)
  const warn = (message) => logger.warn(message)
  const eventGate = makeEventGate(KNOWN_SESSION_EVENT_TYPES, probeIgnorableAppend(), warn)

  // --- 恢复表：可选 storageDomain 的 'dsh_mask' 领域（异步打开，操作路径 await）。
  // storageDomain 缺失（bare profile 未组合存储栈）时降级为纯内存恢复表，
  // persistRestoreTable 视为 no-op 并一次性告警（可选 seam 失败关闭，绝不卡 pending）。
  const storageDomain = ctx.get('storageDomain')
  /** @type {Promise<any>|null} 打开的领域（含 table/close），RestoreStore 按需消费。 */
  let domainPromise = null
  if (storageDomain !== undefined) {
    // V2 形态（A02 T1，与 dsh-score/src/index.ts 同构）：effect 先注册，disposer
    // 通过闭包读取 domainPromise，因此卸载竞态（apply 期间卸载）不再把 close 挂在
    // 一个 INACTIVE_EFFECT 的 ctx.effect 上——句柄要么被消费方持有、要么由本
    // disposer 关闭，绝不泄漏，也不再有浮空 promise 被静默吞掉。
    domainPromise = (async () => storageDomain.open(dshMaskDomainSpec))()
    // 拒绝必须可见：打开失败在此响亮告警一次（绝不空 catch 吞掉）；消费方
    // （RestoreStore）按操作继续走各自 onError 路径。
    domainPromise.catch((error) => {
      warn(`storage domain unavailable: ${messageOf(error)}`)
    })
    ctx.effect(() => () => {
      // 打开失败时没有句柄可关，故这里只忽略「无句柄可关」这一种情况。
      void domainPromise.then((domain) => domain.close()).catch(() => {})
    }, `${PLUGIN_NAME}.domain.close`)
  } else if (resolved.persistRestoreTable) {
    warn('storageDomain not composed: the restore table is memory-only (lost on restart). Compose the storage stack (storage / storage-json / storage-domain) in the profile, or set persistRestoreTable: false.')
  }
```

</details>

**依据 2 · 源码核查**：[index.mjs:472-506](https://github.com/PerryLink/dsh-mask/blob/285edf8eda88f439bf70b686d1187517606cdfaf/index.mjs#L472-L506)

会话约束、未命中处理、文件回执和失败关闭。

<details>
<summary>查看原文（35行）</summary>

```text
      if (actionKey === 'restore') {
        const snippet = rest.join(' ')
        if (sessionId === undefined || sessionId === null || sessionId === '') {
          return { kind: 'error', text: 'mask: restore requires an active session' }
        }
        if (snippet === '') {
          return { kind: 'error', text: `mask: restore needs text, e.g. /mask restore <PHONE_1>\n${RESTORE_NO_ARG_NOTE}` }
        }
        const { text: restored, placeholders } = await store.restoreDetailed(sessionId, snippet)
        if (placeholders.length === 0) {
          return {
            kind: 'success',
            text: [
              'mask: restore found no placeholder this session knows — nothing was revealed or written.',
              '  Pass a placeholder exactly as the model saw it, e.g. /mask restore <PHONE_1>',
            ].join('\n'),
          }
        }
        // 安全缺陷修复点：宿主把 result.text 原样写进持久会话日志（command/done），
        // 客户端又从同一条事件渲染用户可见输出 ⇒ 结果文本既是转录也是日志。
        // 因此明文绝不进结果文本，只进受控文件，结果里只回路径 + 占位符名。
        const delivery = await deliverPlaintext({
          dir: resolveRestoreDir(resolved.restoreDir),
          sessionId,
          text: restored,
        })
        return { kind: 'success', text: renderRestore({ placeholders, path: delivery.path }) }
      }
      return { kind: 'success', text: HELP_TEXT }
    } catch (error) {
      // 失败关闭：交付失败也绝不回退到「把明文放进结果文本」。错误消息同样过
      // redactText（ARCHITECTURE「Sanitize before display/log」），因为它同样会进日志。
      const message = redactText(`mask: ${actionKey} failed: ${messageOf(error)}`)
      logger.error(message)
      return { kind: 'error', text: message }
```

</details>

**依据 3 · 源码核查**：[lib/deliver.mjs:89-110](https://github.com/PerryLink/dsh-mask/blob/285edf8eda88f439bf70b686d1187517606cdfaf/lib/deliver.mjs#L89-L110)

目录与目标检查、写文件、收紧权限。

<details>
<summary>查看原文（22行）</summary>

```text
export async function deliverPlaintext({ dir, sessionId, text }) {
  const target = restoreFilePath(dir, sessionId)
  // Check the existing entry before mkdir: a dangling symlink makes mkdir throw
  // ENOENT, which would mask the real refusal reason and fail the wrong way.
  await assertNotSymlink(dir, 'restoreDir')
  await mkdir(dir, { recursive: true, mode: DIR_MODE })
  const dirStats = await assertNotSymlink(dir, 'restoreDir')
  if (dirStats === undefined || !dirStats.isDirectory()) {
    throw new Error('restoreDir is not a directory')
  }
  const uid = typeof process.getuid === 'function' ? process.getuid() : undefined
  if (uid !== undefined && dirStats.uid !== uid) {
    throw new Error('restoreDir is owned by another user: refusing to write plaintext there')
  }
  // 目录可能早已存在（预置或上次运行），mkdir 的 mode 不会收紧既有权限。
  await chmod(dir, DIR_MODE)
  await assertNotSymlink(target, 'restore file')
  const body = typeof text === 'string' ? text : String(text)
  await writeFile(target, body, { encoding: 'utf8', mode: FILE_MODE, flag: 'w' })
  // 覆盖写不会改既有文件的 mode，显式收紧一次。
  await chmod(target, FILE_MODE)
  return { path: target, bytes: Buffer.byteLength(body, 'utf8') }
```

</details>

#### 缺口

- 宿主运行用户及磁盘权限未实核
  **影响**：不能保证组织所需的明文存储等级
  **进一步探讨**：在目标平台用合成数据检查 ACL、临时目录生命周期和备份策略。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 何种条件下应先试用，何时保留人工预处理？

**研究主题**：效果与总成本、采用判断

#### 完整回答

先从合成邮箱和号码、低敏任务及单个独立 profile 开始；目标是只观察必要的上下文经模型和日志，且普通工作不会因误替换打断。正则只覆盖指定形态，维护者仍需查实组织中的业务字段、附件和工具网络边界。未识别明文或重启返错时，保留人工脱敏的源文稿，且无需为尝试恢复而使用真实敏感信息。关闭运行时开关影响后续覆盖，文件残留与持久化映射需要另外清理和核对，现金收益和人工时间均未知。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:18-34](https://github.com/PerryLink/dsh-mask/blob/285edf8eda88f439bf70b686d1187517606cdfaf/cordis.patch.yml#L18-L34)

默认检测模式与范围。

<details>
<summary>查看原文（17行）</summary>

```text
        # Master switch; false unregisters the pre-step listener, the /mask
        # command, and the mask_test tool.
        enabled: true
        # Detection mode. Only 'regex' is implemented (zero-dependency pure
        # regex). 'regex+ner' is reserved for an external name/address
        # recognizer and fails loud at load until one is wired in.
        mode: regex
        # Which entity types to mask. 'phone', 'email', 'id-card',
        # 'bank-card', and 'key' are regex-capable; 'ip' is regex-capable but
        # opt-in (frequent false positives in technical context); 'person' and
        # 'address' require NER (mode: regex+ner) and fail loud here.
        entities:
          - phone
          - email
          - id-card
          - bank-card
          - key
```

</details>

**依据 2 · 作者声明**：[README.md:119-128](https://github.com/PerryLink/dsh-mask/blob/285edf8eda88f439bf70b686d1187517606cdfaf/README.md#L119-L128)

作者说明命令、工具边界。

<details>
<summary>查看原文（10行）</summary>

```text
### 命令与工具面

| 表面 | 是否回显原文 | 说明 |
|---|---|---|
| `agent/pre-step` 遮罩 | 永不 | 把消息重写为占位符后再落盘/送模型 |
| `tools/post-execute` 遮罩 | 永不 | 把工具结果文本重写为占位符后再落盘/回喂模型（`scope: tools`） |
| `/mask status` | 永不 | 启用状态、替换总数、类型分布 |
| `/mask on` / `/mask off` | 永不 | 运行时开关（重启回到 `config.enabled`） |
| `/mask restore <text>` | 是（显式） | 把占位符还原为本会话存储的值并写进受控文件（每会话一个，mode `0600`）；结果文本与会话日志只带该路径与占位符名 |
| `mask_test` | 永不 | 遮罩一段文本并报告占位符结果 + 计数 |
```

</details>

**依据 3 · 源码核查**：[index.mjs:358-371](https://github.com/PerryLink/dsh-mask/blob/285edf8eda88f439bf70b686d1187517606cdfaf/index.mjs#L358-L371)

开关更改后续请求路径。

<details>
<summary>查看原文（14行）</summary>

```text
  // --- 运行时开关（/mask on|off；重启回到 config.enabled）。
  let runtimeEnabled = true

  // --- agent/pre-step 遮罩（waterfall：先 next() 取下游决策，再遮罩其消息）。
  if (resolved.scope.includes(SCOPES.MESSAGES)) {
    ctx.on('agent/pre-step', async ({ agent, messages }, next) => {
      if (!runtimeEnabled) return next()
      const decision = await next()
      if (decision.kind !== 'enter') return decision
      const sessionId = agent?.session?.id
      if (sessionId === undefined || sessionId === null || sessionId === '') return decision
      const stripper = store.stripperFor(sessionId)
      const before = stripper.stats()
      const { messages: maskedMessages, replaced } = maskMessages(decision.messages, stripper)
```

</details>

**依据 4 · 源码核查**：[index.mjs:480-498](https://github.com/PerryLink/dsh-mask/blob/285edf8eda88f439bf70b686d1187517606cdfaf/index.mjs#L480-L498)

恢复不会为所有文本凭空建立映射。

<details>
<summary>查看原文（19行）</summary>

```text
        const { text: restored, placeholders } = await store.restoreDetailed(sessionId, snippet)
        if (placeholders.length === 0) {
          return {
            kind: 'success',
            text: [
              'mask: restore found no placeholder this session knows — nothing was revealed or written.',
              '  Pass a placeholder exactly as the model saw it, e.g. /mask restore <PHONE_1>',
            ].join('\n'),
          }
        }
        // 安全缺陷修复点：宿主把 result.text 原样写进持久会话日志（command/done），
        // 客户端又从同一条事件渲染用户可见输出 ⇒ 结果文本既是转录也是日志。
        // 因此明文绝不进结果文本，只进受控文件，结果里只回路径 + 占位符名。
        const delivery = await deliverPlaintext({
          dir: resolveRestoreDir(resolved.restoreDir),
          sessionId,
          text: restored,
        })
        return { kind: 'success', text: renderRestore({ placeholders, path: delivery.path }) }
```

</details>

#### 缺口

- 无真实误警、漏检与操作成本对照
  **影响**：不能作为可靠数据失窃防护或安全控制认证
  **进一步探讨**：先在虚构代表样本核对漏检、误检、附件及恢复均可控。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 如何验证映射冷载及冲突识别能提高恢复可信度？

**研究主题**：新假设与验证

#### 完整回答

可以比较首次重新遮罩前加载映射，与当前仅恢复按需加载的顺序差异，同时标明占位符出现时的映射代际。试验以虚构输入模拟同会话重启、跨请求并发、缓存逐出和持久化错误。衡量旧占位符误指新值、延迟及错误告警可见性。若映射一致性无改善或加载开销影响普通消息，可保留警告并把恢复限制在清楚的内存生命周期。当前未实现或验证此方案。

#### 证据与依据

**依据 1 · 源码核查**：[lib/store.mjs:35-42](https://github.com/PerryLink/dsh-mask/blob/285edf8eda88f439bf70b686d1187517606cdfaf/lib/store.mjs#L35-L42)

当前遮罩取得独立内存实例。

```text
  stripperFor(sessionId) {
    let stripper = this.strippers.get(sessionId)
    if (stripper === undefined) {
      stripper = createStripper({ entities: this.entities, maxEntries: this.maxEntries })
      this.strippers.set(sessionId, stripper)
      this._pruneSessions()
    }
    return stripper
```

**依据 2 · 源码核查**：[lib/store.mjs:95-118](https://github.com/PerryLink/dsh-mask/blob/285edf8eda88f439bf70b686d1187517606cdfaf/lib/store.mjs#L95-L118)

恢复冷载和持久化独立。

<details>
<summary>查看原文（24行）</summary>

```text
  async _stripperForRestore(sessionId) {
    let stripper = this.strippers.get(sessionId)
    if (stripper === undefined && this.persistEnabled && this.domainPromise !== null) {
      stripper = await this._load(sessionId)
    }
    return stripper
  }

  /**
   * 持久化会话映射到 storageDomain（尽力而为；失败仅上报，绝不阻断遮罩）。
   * @param {string} sessionId - 会话 id。
   * @returns {Promise<void>}
   */
  async persist(sessionId) {
    if (!this.persistEnabled || this.domainPromise === null) return
    const stripper = this.strippers.get(sessionId)
    if (stripper === undefined) return
    try {
      const domain = await this.domainPromise
      const table = domain.table(RESTORE_TABLE)
      await table.put(sessionId, { sessionId, entries: stripper.mapping(), updatedAt: Date.now() })
    } catch (error) {
      this.onError(registryUnavailable(error instanceof Error ? error.message : String(error)))
    }
```

</details>

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
