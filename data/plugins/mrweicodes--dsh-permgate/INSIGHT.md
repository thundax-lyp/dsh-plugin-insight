# DSH PermGate

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[ce7421e](https://github.com/MrWeiCodes/dsh-permgate/tree/ce7421e0cd30f4c90ae863d8cec0dd0188c1c346)

<!-- BEGIN META -->
[![GitHub ★ 28](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=28&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/MrWeiCodes/dsh-permgate) [![npm 30d 3,166](https://img.shields.io/static/v1?label=npm+30d&message=3%2C166&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@mrweicodes/dsh-permgate) [![最新发布 2026-11-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@mrweicodes/dsh-permgate)
<!-- END META -->

> **功能**：为 DeepSeek Harness 提供按会话和工具类别配置的自定义权限审查。

> **亮点**：[Q01](#research-q01) 将按工具类别的提前审查接到宿主会话，[Q03](#research-q03) 可追踪规则、人工和模型的决定来源。

> **主要限制**：[Q02](#research-q02) 的审批回执不代表实际沙箱状态，[Q03](#research-q03) 的自动判定可靠性与退出情况仍未知。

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
  - [Q01 · 管理一个可执行工具的 DSH 会话，分类审查相较原生模板改变什么？](#detail-section-11)
  - [Q02 · 规则放行、用户审批和宿主沙箱的职责如何分开？](#detail-section-12)
  - [Q03 · 配置模型审批后，超时和审计记录能说明什么？](#detail-section-13)
  - [Q04 · 何种使用者适合观察，怎样验证审查真正改善可控性？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 的管理员在多个测试项目需要可追溯的工具权限决定。

使用宿主原生权限与人工逐项确认。插件增量是进一步分类、会话范围与决策记录。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 分类审查 | 识别工具动作并决定 | 需在对应会话启用 |
| 审批与轨迹 | 查看人工及模型结果 | 模型结果非执行证明 |
| 沙箱协作 | 结合原生限制 | 临时状态回收需核验 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Tools、Sandbox、Sessions | 必需 | 注册与执行会话审查 | 不能设为已验证防护 |
| 浏览器设置槽 | 界面所需 | 配置规则及审批 | 需检查宿主版本 |
| 审批模型 | 仅自动路径 | 生成辅助判断 | 进入配置的失败处理 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 管理员选隔离会话和人工规则 | 记录原生预设 |
| 验证 | 检查合成操作的允许或拒绝 | 确认实际宿主结果与轨迹一致 |
| 退出 | 撤下配置并查看会话权限 | 恢复原审批状态 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 宿主和测试环境 | 整理规则与权限 | 耗时未知 |
| 持续 | 可能产生模型查询 | 审批和审阅决策 | 未取得实际成本 |
| 失败恢复 | 修改或恢复测试环境 | 核对会话与轨迹 | 恢复效果待验 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 分类审查 | 工具前置判断和记录 | 覆盖所有宿主工具 |
| 决策追踪 | 可区分多个判定来源 | 真实错误或漏审率 |
| 状态恢复 | 后置尝试恢复临时状态 | 真实中断的回收 |

> **思考**：[Q02](#research-q02) 的审批回执不代表实际沙箱状态，[Q03](#research-q03) 的自动判定可靠性与退出情况仍未知。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 将按工具类别的提前审查接到宿主会话，[Q03](#research-q03) 可追踪规则、人工和模型的决定来源。

[Q02](#research-q02) 使用运行上下文区分边界与当前目录，[Q03](#research-q03) 的记录阶段能解释批准来源。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的审批回执不代表实际沙箱状态，[Q03](#research-q03) 的自动判定可靠性与退出情况仍未知。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 限定在可逆的本机测试，先保持人工判断和原生回退。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已源码核查预设、钩子、审计和后置恢复。目标宿主、模型及实际权限未验证。

- 已检查：作者 README、包清单、源码路径 README.md、client.js、cordis.patch.yml、index.js、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定宿主与浏览器接线及代表性防护分支。没有执行任何目标软件或命令。
- 下一步：在自有隔离数据核对审查、真实宿主结果、取消和退出状态。

**分析版本**

- **仓库**：[MrWeiCodes/dsh-permgate](https://github.com/MrWeiCodes/dsh-permgate)
- **版本号**：2.3.1（[固定提交 ce7421e](https://github.com/MrWeiCodes/dsh-permgate/tree/ce7421e0cd30f4c90ae863d8cec0dd0188c1c346)）
- **版本日期**：2026-11-27（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 比较原生与人工分类审查，若授权和回收仍难追踪或干扰任务便回原流程。

在自有隔离数据核对审查、真实宿主结果、取消和退出状态。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 3 | 31985 | 15096 | 16378 | — |
| .mjs | source | 1 | 81 | 69 | 12 | — |
| .md | source | 2 | 446 | — | — | 6902 |
| .mjs | test | 4 | 38603 | 19664 | 18358 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-02），可前往 [GitHub Issues](https://github.com/MrWeiCodes/dsh-permgate/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：DSH 管理者能否在保留底层宿主沙箱的情况下按会话审查工具，并取得可解释、可恢复的结果？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 管理一个可执行工具的 DSH 会话，分类审查相较原生模板改变什么？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

需要按项目区分读取、编辑、执行等活动的本地管理员，可以把某个会话选为自定义审查，在工具运行前按类别、规则及例外判断。原生预设划分的是宿主的权限模式；这里增加细粒度决策和浏览器设置，禁用该会话预设后不应期待同等审查。用户可管理已知工具行为；插件对宿主未经过该钩子的活动没有给出防护保证，因此合格结果是可看见和解释授权过程。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:1049-1056](https://github.com/MrWeiCodes/dsh-permgate/blob/ce7421e0cd30f4c90ae863d8cec0dd0188c1c346/index.js#L1049-L1056)

宿主依赖工具、沙箱、审批与会话等服务。

```text
export default {
  inject: ['fs', 'sandboxPolicy', 'tools', 'webServer', 'timer', 'approval', 'permissionPresets', 'sessions'],
  apply(ctx) {
    const fs = ctx.fs
    const sp = ctx.sandboxPolicy
    const disposers = []
    const onDispose = (fn) => disposers.push(fn)
    ctx.effect(() => () => { for (let i = disposers.length - 1; i >= 0; i--) { try { disposers[i]() } catch (e) {} } })
```

**依据 2 · 源码核查**：[cordis.patch.yml:13-27](https://github.com/MrWeiCodes/dsh-permgate/blob/ce7421e0cd30f4c90ae863d8cec0dd0188c1c346/cordis.patch.yml#L13-L27)

宿主预设组合明确区分前置审批与底层沙箱。

<details>
<summary>查看原文（15行）</summary>

```text
# 权限预设表：新增「自定义审查」表项（会话级可选，每个对话独立记忆）。
# - custom-review 的 approval 为 ask：权限网关的前置审查（分类/例外/规则）使用
#   自己的弹窗（不经 DSH approval 服务）；放行后被底层沙箱拒绝（如工作区外写入）
#   时，DSH 会弹出原生的沙箱升级审批。底层文件沙箱默认 workspace-write，
#   可在权限网关设置页的「底层沙箱」中切换为 Full access（即时写入会话）。
# - 整行 config 覆盖（patch 语义），因此重述全部表项；可按需调整。
- id: permission
  config:
    presets:
      read-only:
        sandbox: read-only
        approval: ask
      workspace-write:
        sandbox: workspace-write
        approval: ask
```

</details>

**依据 3 · 源码核查**：[index.js:11780-11793](https://github.com/MrWeiCodes/dsh-permgate/blob/ce7421e0cd30f4c90ae863d8cec0dd0188c1c346/index.js#L11780-L11793)

工具前置事件计算实际会话预设和决策。

<details>
<summary>查看原文（14行）</summary>

```text
    ctx.on('tools/pre-execute', async (exec, next) => {
      try {
        await init(exec)
        // 注意：聊天/工具调用绝不改写会话 sandbox knob（否则权限选择器显示会漂移）；
        // 底层沙箱只在设置页显式切换（/permgate/set-sandbox）或用户切换
        // 「自定义审查」预设时（session/event → permission/preset 自动同步）写入。
        // 会话键在这里算一次：decide() 内部读计数、下面写计数都用它，避免两处各自从
        // exec 派生（派生逻辑一旦分叉，就会变成「读的是 A 会话、写的是 B 会话」）。
        const sk = loopSessionKey(exec)
        // 审查是否生效：与 decide() 内那一处**同一个函数、同一个 exec**（不是第二份判据），
        // 故不会漂移。这里需要它是因为计数点在 decide() 之外，而计数必须受同一个闸门约束。
        const customReview = sessionPresetName(exec) === 'custom-review'
        const d = decide(exec)
        // ── 决策记录**不在这里**写 ─────────────────────────────────────────────
```

</details>

**依据 4 · 源码核查**：[client.js:9945-9952](https://github.com/MrWeiCodes/dsh-permgate/blob/ce7421e0cd30f4c90ae863d8cec0dd0188c1c346/client.js#L9945-L9952)

在设置槽显示权限网关面板。

```text
			// 注意：槽注册必须直接传组件（不能包一层 () => createElement(X, null) 工厂 —
			// 那样会丢弃槽系统注入的 props，组件就拿不到 sessionId，状态无法按会话区分）
			slots.inject('settings.section', () => slots.register(
				// label 用 thunk：每次投影时重新求值，跟随当前语言（locale.bind 读取活动语言）
				{ name: 'settings.section', id: 'permgate', order: 30, label: () => T('settings.title') },
				Panel,
			));
			// 导航图标：DSH 0.2.2 起平台开了 `settings.section.icon` 槽（list 型，按 id 匹配
```

#### 缺口

- 真实宿主会话的工具覆盖未验证
  **影响**：不能据源码承诺所有工具活动都有前置审查
  **进一步探讨**：在隔离会话以少量本机合成只读与修改动作核对覆盖

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 规则放行、用户审批和宿主沙箱的职责如何分开？

**研究主题**：功能与机制、工程质量与复用、依赖、兼容与流程

#### 完整回答

决策从每次调用取得会话工作区与当前执行目录，两者各用于不同判断，以免并发会话误用另一项目。自定义审查先于底层操作，判断通过仍受宿主沙箱约束，必要时由宿主另走本身的临时授权。插件内部错误在钩子末尾显式拒绝；后置事件尝试恢复已记录的临时沙箱状态，异常处理是尽力而为。浏览器看到同意不能用于确认系统限制已恢复，也不能代替检查有效设置。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:5445-5454](https://github.com/MrWeiCodes/dsh-permgate/blob/ce7421e0cd30f4c90ae863d8cec0dd0188c1c346/index.js#L5445-L5454)

同一执行上下文分别取得边界根与相对路径解析基准。

<details>
<summary>查看原文（10行）</summary>

```text
    function decide(exec) {
      const name = exec.name
      const args = exec.arguments
      // 本会话的工作区根：全部判定（例外匹配、工作区内外、写盘归属）都必须基于它。
      // 从 exec 派生而非读全局变量：否则并发会话会互相改写，导致 isOutside 用错根
      // 把工作区外路径判成区内、直接跳过目录闸（fail-open）。
      const root = rootOf(exec)
      // 相对路径的解析基准：**不是** root（边界）。两者自 DSH 0.2.1 起可不同，
      // 详见 cwdOf 上方注释 —— 用 root 解析相对路径会让 cd 之后的区外写判成区内。
      const cwd = cwdOf(exec)
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:13-27](https://github.com/MrWeiCodes/dsh-permgate/blob/ce7421e0cd30f4c90ae863d8cec0dd0188c1c346/cordis.patch.yml#L13-L27)

宿主预设组合明确区分前置审批与底层沙箱。

<details>
<summary>查看原文（15行）</summary>

```text
# 权限预设表：新增「自定义审查」表项（会话级可选，每个对话独立记忆）。
# - custom-review 的 approval 为 ask：权限网关的前置审查（分类/例外/规则）使用
#   自己的弹窗（不经 DSH approval 服务）；放行后被底层沙箱拒绝（如工作区外写入）
#   时，DSH 会弹出原生的沙箱升级审批。底层文件沙箱默认 workspace-write，
#   可在权限网关设置页的「底层沙箱」中切换为 Full access（即时写入会话）。
# - 整行 config 覆盖（patch 语义），因此重述全部表项；可按需调整。
- id: permission
  config:
    presets:
      read-only:
        sandbox: read-only
        approval: ask
      workspace-write:
        sandbox: workspace-write
        approval: ask
```

</details>

**依据 3 · 源码核查**：[index.js:11780-11793](https://github.com/MrWeiCodes/dsh-permgate/blob/ce7421e0cd30f4c90ae863d8cec0dd0188c1c346/index.js#L11780-L11793)

工具前置事件计算实际会话预设和决策。

<details>
<summary>查看原文（14行）</summary>

```text
    ctx.on('tools/pre-execute', async (exec, next) => {
      try {
        await init(exec)
        // 注意：聊天/工具调用绝不改写会话 sandbox knob（否则权限选择器显示会漂移）；
        // 底层沙箱只在设置页显式切换（/permgate/set-sandbox）或用户切换
        // 「自定义审查」预设时（session/event → permission/preset 自动同步）写入。
        // 会话键在这里算一次：decide() 内部读计数、下面写计数都用它，避免两处各自从
        // exec 派生（派生逻辑一旦分叉，就会变成「读的是 A 会话、写的是 B 会话」）。
        const sk = loopSessionKey(exec)
        // 审查是否生效：与 decide() 内那一处**同一个函数、同一个 exec**（不是第二份判据），
        // 故不会漂移。这里需要它是因为计数点在 decide() 之外，而计数必须受同一个闸门约束。
        const customReview = sessionPresetName(exec) === 'custom-review'
        const d = decide(exec)
        // ── 决策记录**不在这里**写 ─────────────────────────────────────────────
```

</details>

**依据 4 · 源码核查**：[index.js:12248-12263](https://github.com/MrWeiCodes/dsh-permgate/blob/ce7421e0cd30f4c90ae863d8cec0dd0188c1c346/index.js#L12248-L12263)

前置内部错误拒绝，工具后置尝试恢复临时沙箱状态。

<details>
<summary>查看原文（16行）</summary>

```text
        // 故此处显式返回 deny：拿不准就拒绝，AI 收到这条理由、用户可重新发起。
        return { kind: 'deny', reason: uiLang === 'en' ? 'permgate internal error; call denied' : 'permgate 内部错误，已拒绝本次调用' }
      }
    })

    // 一次性沙箱升级：该调用执行完成后写回原沙箱
    ctx.on('tools/post-execute', async (exec, result, next) => {
      try {
        const rec = upgradedCalls.get(exec.token)
        if (rec) {
          upgradedCalls.delete(exec.token)
          try { if (rec.session) setSandboxMode(rec.session, rec.prev || 'workspace-write') } catch (e) {}
        }
      } catch (e) {}
      return next()
    })
```

</details>

#### 缺口

- 取消、主机退出和重复会话的状态回收未验证
  **影响**：插件轨迹不保证宿主有效限制一致
  **进一步探讨**：在私有临时会话核对授权前后实际预设和宿主状态

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 配置模型审批后，超时和审计记录能说明什么？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

模型审批可提供理由和风险信号，模型未判断和基础设施故障被区分记录，并依用户配置进入降级处理。缺省回落是询问；实际选择如何处理超时和高风险会改变最终动作。部分要等待用户或定时器结案的类型延后记结果，真正人工结果以明确的用户标记识别。轨迹支持事后确认来源，不能当成模型审批准确或实际沙箱执行通过的证明；保留人工确认便于先复核分类和阶段。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:11973-12005](https://github.com/MrWeiCodes/dsh-permgate/blob/ce7421e0cd30f4c90ae863d8cec0dd0188c1c346/index.js#L11973-L12005)

模型异常和不确定进入降级策略，并区别审计原因。

<details>
<summary>查看原文（33行）</summary>

```text
          } else {
            // 【统一异常路径】§3.4：所有失败走同一套机制，不为每种失败单独设计。
            // 回落值缺省 ask（normalizeAutoFallback 已保证存下来的值合法，这里是防御）。
            const fb = d.autoFallback === 'allow' || d.autoFallback === 'deny' ? d.autoFallback : 'ask'
            // 异常原因写进 note（弹窗上给人看「为什么模型没用上」），**不进 reason** ——
            // reason 会经 recordDecision 落进决策记录并随 perm_status 下发给 AI。
            const why = (rv.code || 'infra-error') + (rv.detail ? ': ' + rv.detail : '')
            // ── `modelReason` 在异常路径上同样必须带上 ─────────────────────────────
            // 这是**弹窗的主要来源**（escalate / 超时 / 协议非法 / 熔断都落这里），而模型
            // 恰恰在这条路径上说了一句「我拿不准，因为 X」。此前只带 `why`（机械码），
            // 用户看到的是「原因：escalate: model escalated」—— 模型原本那句话被丢掉，
            // 而那正是他判断的依据。
            //
            // `rv.reason` 在 `verdict === 'escalate'` 时是模型自述的理由（reviewWithModel
            // 里以 `reason: r.reason || ''` 单独带出，`detail` 只是固定机械串）；在失败
            // 路径上它可能是空串（协议非法时没有可信的理由），`normalizeText` 会把空串折成 undefined，
            // 于是 entry.modelReason 为 null、弹窗不显示空行 —— 不需要额外判空。
            const mr = rv.reason || ''
            // ── 「模型弃权」与「模型挂了」必须分开（via 五值）────────────────────────
            // 两者都走同一条异常路径（同一套回落处置），但在**审计与会话流**上是两件事：
            //   · `auto-escalate` —— 模型没出错，它诚实地表示「判不了」。这个比例反映的是
            //     模型对任务的把握程度，是评估「要不要换个模型」的直接依据；
            //   · `auto-fallback` —— 线路/协议/超时/熔断。这是故障率，该修的是环境。
            // 混成一个值就再也回答不了「模型多久弃权一次」—— 而那正是计划 §4.5 拆分的理由。
            //
            // 判据是 `rv.code === 'escalate'`：reviewWithModel 只在「模型自述不确定」时
            // 产出该 code（其它失败分别是 infra-error / protocol-error / breaker），
            // 故不必再看 detail 的文案。
            const viaKind = rv.code === 'escalate' ? 'auto-escalate' : 'auto-fallback'
            // 超时时长只在这条异常路径上有意义，故在此算一次（下面两个分支共用）。
            const tmo = autoReviewTimeoutMs()
            if (fb === 'ask') {
              // 用户选了 ask 回落 = 就是要被问。此时**永不超时**，与 timeoutMs 的取值无关：
```

</details>

**依据 2 · 源码核查**：[index.js:12044-12063](https://github.com/MrWeiCodes/dsh-permgate/blob/ce7421e0cd30f4c90ae863d8cec0dd0188c1c346/index.js#L12044-L12063)

需等待的审批延迟记录最终结果，以区分人工和超时。

<details>
<summary>查看原文（20行）</summary>

```text
          //
          // ⚠️ 带 `timeoutFallback` 的 ask 例外：此刻最终动作**还没确定**（要么用户点，
          // 要么超时按回落值执行，要么被取消），写在这里只能写 `action: 'ask'` ——
          // 一次无人在环的自动放行会与「用户在倒计时内点了允许」完全同形。
          // 故这类 ask 推迟到 askUser 结案之后写（见下面 ask 分支的 deferredAutoLog）。
          //
          // `highRiskAsk` 同理推迟：它是「高风险放行选询问」，最终动作同样要等结案
          // （用户点 / 第二维超时落点 / 取消）。推迟后记录里的 `action` 是实际执行的
          // 那个，`timedOut` 区分「倒计时结束、无人应答」与「用户在倒计时内点了」。
          if (customReview && !d2.timeoutFallback && !d2.highRiskAsk) appendDecisionLog(d2, exec)
          if (customReview && (d2.timeoutFallback || d2.highRiskAsk)) deferredAutoLog = d2
          if (customReview) {
            console.log('[permgate] auto ->', d2.action, exec.name, 'via', d2.via || '?', d2.fallbackReason ? ('(' + d2.fallbackReason + ')') : '')
          }
        } else if (customReview) {
          // 非 auto 的判定：这里就是它唯一的记录点（曾经在 decide() 之后无条件记）。
          // 判据仍是同一个 customReview —— 非「自定义审查」会话下 decide() 恒返回
          // 一个无理由的 allow（它自己第一行就早退），记下来只会把「最近决策」刷成
          // 噪音、把真正被审查过的记录挤出窗口。
          recordDecision(d, exec)
```

</details>

**依据 3 · 源码核查**：[index.js:12141-12159](https://github.com/MrWeiCodes/dsh-permgate/blob/ce7421e0cd30f4c90ae863d8cec0dd0188c1c346/index.js#L12141-L12159)

使用实际用户决定标记，而非把未超时等同于人工。

<details>
<summary>查看原文（19行）</summary>

```text
          const out = await askUser(exec, d2, askOpts)
          // 人工决定 = 用户已在环里 → 熔断计数清零（§3.5：人决定 → 清零）。
          // 这条必须在**任何 return 之前**执行：用户无论是允许还是拒绝，都已经亲自看过
          // 这次调用，模型此前那串拒绝不再说明「模型现在有问题」。
          //
          // ⚠️ 判据是**正向的 `out.byUser`**（只有 /permgate/decide 的人工结案会带），
          // 不是「排除超时」。三类结案里只有一类是人工：
          //   · 超时（带 timedOut）—— 用户根本没看过；
          //   · abort（审批取消 / 注册前已取消）—— 用户同样没看过。这一条尤其隐蔽：
          //     条目刚 set 进 pendingApprovals、broadcast 刚发出就被结案，用户不可能看过弹窗；
          //   · decide —— 人工，唯一该清零的一类。
          // 曾写成 `!out.timedOut`，把 abort 也算成人工决定：无人值守时熔断退化成
          // 「每 N+1 次只跳过 1 次」—— 模型连续拒绝 N 次达到阈值 → 第 N+1 次走
          // escalate(code:'breaker')（本次没调模型）→ 带 timeoutFallback 的 ask 被 abort
          // 结案 → 清零 → 第 N+2 次又从 0 开始真实调用模型。§3.5 的表格写的是
          // 「失败 / 超时 / escalate → 不变」，abort 属同一格。
          // 正向判据的另一个好处：日后新增一种自动结案（不带 byUser）默认就不清零，
          // 失败方向安全；反向判据则要每加一种就记得补一条排除。
          if (out.byUser) resetAutoBreaker(exec)
```

</details>

#### 缺口

- 模型校准、错误率及真实审核延迟未知
  **影响**：无运行证据支持将模型批准作为唯一边界
  **进一步探讨**：用合成允许、拒绝和不确定样本观察决策来源及稳定性

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 何种使用者适合观察，怎样验证审查真正改善可控性？

**研究主题**：效果与总成本、新假设与验证、采用判断

#### 完整回答

已有受控 DSH 工作区且要在多个项目维护不同审查策略的人可先观察。首次要核对宿主版本、角色权限和少量规则；持续要维护规则、用户干预和决策日志，模型审批还会引入查询成本；退出需逐会话核对宿主原生权限，部分设置可能以宿主会话事件续存。用一组本地可逆的合成操作比较原生模式与人工审查模式，若对越界请求、失败或退出后的有效限制没有更清楚的记录，或日常工作被持续打断，就保留原模式。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:11780-11793](https://github.com/MrWeiCodes/dsh-permgate/blob/ce7421e0cd30f4c90ae863d8cec0dd0188c1c346/index.js#L11780-L11793)

工具前置事件计算实际会话预设和决策。

<details>
<summary>查看原文（14行）</summary>

```text
    ctx.on('tools/pre-execute', async (exec, next) => {
      try {
        await init(exec)
        // 注意：聊天/工具调用绝不改写会话 sandbox knob（否则权限选择器显示会漂移）；
        // 底层沙箱只在设置页显式切换（/permgate/set-sandbox）或用户切换
        // 「自定义审查」预设时（session/event → permission/preset 自动同步）写入。
        // 会话键在这里算一次：decide() 内部读计数、下面写计数都用它，避免两处各自从
        // exec 派生（派生逻辑一旦分叉，就会变成「读的是 A 会话、写的是 B 会话」）。
        const sk = loopSessionKey(exec)
        // 审查是否生效：与 decide() 内那一处**同一个函数、同一个 exec**（不是第二份判据），
        // 故不会漂移。这里需要它是因为计数点在 decide() 之外，而计数必须受同一个闸门约束。
        const customReview = sessionPresetName(exec) === 'custom-review'
        const d = decide(exec)
        // ── 决策记录**不在这里**写 ─────────────────────────────────────────────
```

</details>

**依据 2 · 源码核查**：[index.js:12248-12263](https://github.com/MrWeiCodes/dsh-permgate/blob/ce7421e0cd30f4c90ae863d8cec0dd0188c1c346/index.js#L12248-L12263)

前置内部错误拒绝，工具后置尝试恢复临时沙箱状态。

<details>
<summary>查看原文（16行）</summary>

```text
        // 故此处显式返回 deny：拿不准就拒绝，AI 收到这条理由、用户可重新发起。
        return { kind: 'deny', reason: uiLang === 'en' ? 'permgate internal error; call denied' : 'permgate 内部错误，已拒绝本次调用' }
      }
    })

    // 一次性沙箱升级：该调用执行完成后写回原沙箱
    ctx.on('tools/post-execute', async (exec, result, next) => {
      try {
        const rec = upgradedCalls.get(exec.token)
        if (rec) {
          upgradedCalls.delete(exec.token)
          try { if (rec.session) setSandboxMode(rec.session, rec.prev || 'workspace-write') } catch (e) {}
        }
      } catch (e) {}
      return next()
    })
```

</details>

**依据 3 · 源码核查**：[client.js:9945-9952](https://github.com/MrWeiCodes/dsh-permgate/blob/ce7421e0cd30f4c90ae863d8cec0dd0188c1c346/client.js#L9945-L9952)

在设置槽显示权限网关面板。

```text
			// 注意：槽注册必须直接传组件（不能包一层 () => createElement(X, null) 工厂 —
			// 那样会丢弃槽系统注入的 props，组件就拿不到 sessionId，状态无法按会话区分）
			slots.inject('settings.section', () => slots.register(
				// label 用 thunk：每次投影时重新求值，跟随当前语言（locale.bind 读取活动语言）
				{ name: 'settings.section', id: 'permgate', order: 30, label: () => T('settings.title') },
				Panel,
			));
			// 导航图标：DSH 0.2.2 起平台开了 `settings.section.icon` 槽（list 型，按 id 匹配
```

**依据 4 · 作者声明**：[README.md:181-185](https://github.com/MrWeiCodes/dsh-permgate/blob/ce7421e0cd30f4c90ae863d8cec0dd0188c1c346/README.md#L181-L185)

作者说明卸载后原生会话事件仍会保留。

```text
### 卸载残留

- **配置文件**：`$DSH_HOME/dsh-permgate/config.json` 不会被自动删除（这是插件唯一的持久化文件），卸载后手工删除即可。
- **会话历史**：已选「自定义审查」的会话日志保留 `permission/preset` 事件——这是 DSH 自身的会话记录，非本插件写入的数据，不属于插件残留；卸载后该预设不存在，权限选择器会自动回退到匹配当前沙箱/审批设置的内置预设（如 Workspace Write），不会报错。
- **会话级设置**：曾通过设置页把底层沙箱切到 Full access 的会话，其 `sandbox/mode` 会话事件保留，卸载后仍生效（属 DSH 会话状态，非插件残留）。
```

#### 缺口

- 规则维护、人工审核和模型开销未实测
  **影响**：未确认稳定依从性或恢复结果
  **进一步探讨**：只使用专门测试 profile 记录拒绝、执行和退出后三个状态

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
