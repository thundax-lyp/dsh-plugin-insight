# DSH Leader Agent

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[8bdd7dd](https://github.com/fengshenx/dsh-leader-agent/tree/8bdd7ddfe5d3eb1fdd9cd3d9f91a3b7c9b3a11e4)

<!-- BEGIN META -->
[![GitHub ★ 40](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=40&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/fengshenx/dsh-leader-agent) [![npm 30d 3,275](https://img.shields.io/static/v1?label=npm+30d&message=3%2C275&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-leader-agent) [![最新发布 2026-12-04](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-04&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-leader-agent)
<!-- END META -->

> **功能**：在 DSH 项目中使用 Leader、Worker 会话和任务卡片进行派工、查看进度与接收回报。

> **亮点**：将项目和任务身份同持久 worker 及回报绑定，减少人工辨认这次对话究竟在处理哪件事。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：冷恢复会话、恢复角色和未结算任务是三个不同概念。权限继承只发生一次，现场卡死要用户进 worker 会话处理。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 派工怎样绑定项目、卡片和会话，为什么不是普通多开对话？](#detail-section-11)
  - [Q02 · 回报何时结算，失败怎样保留？](#detail-section-12)
  - [Q03 · 怎样限定权限、采用成本和人工退出？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要并行核对多份文档且想按项目保存归属与证据的 DSH 维护者。[Q01](#research-q01)

分别打开会话、人工复制任务与结果并维护清单。[Q01](#research-q01)

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 派工与卡片 | 绑定工作项和 worker 会话 | 需确认 Leader 身份及存储、查询能力 |
| 轮次回报 | 关联当前任务并持久化通知 | 未结束的崩溃轮次无法依此结算 |
| 项目看板 | 查看任务及对应会话 | 需要兼容 Web 界面；不等同文件权限隔离 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 长驻的兼容 DSH 宿主 | 后台编排是 | 接收回报并展示项目视图 | 使用手工会话 |
| 会话持久化和查询服务 | 派工是 | 登记、历史与冷恢复 | 拒绝创建 worker |
| 合适的会话权限及模型 | 执行时是 | 限制工具并运行任务 | 人工核对失败，收回不适用任务 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 维护者在测试范围设明确权限、任务与接受条件 | 明确项目与工作目录 |
| 派工 | Leader 在同一项目分配两件独立任务 | 对应的 worker 和卡片可见 |
| 回读 | 用户按记录核对回报、引用和实际文件 | 未结算进入 worker 人工处理 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 宿主长驻和模型配置 | 建项目并核对权限 | 初始化工作量未量化 |
| 持续 | 多会话模型请求 | 分派、复核和冲突协调 | 实际用量未知 |
| 失败恢复 | 复用会话日志和仓库版本 | 人工接回任务并验证结果 | 崩溃未结算须单独核对 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 任务追溯 | 身份、卡片与回合有固定对应 | 真实宿主交付完整性 |
| 恢复与退出 | 通知有持久化和补投分支 | 崩溃及权限变化后的实际操作成本 |

> **思考**：冷恢复会话、恢复角色和未结算任务是三个不同概念。权限继承只发生一次，现场卡死要用户进 worker 会话处理。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：将项目和任务身份同持久 worker 及回报绑定，减少人工辨认这次对话究竟在处理哪件事。[Q01](#research-q01) [Q02](#research-q02)

在发起派工之前做项目身份和卡片检查，结算用消息归属和冻结的摘要来避免错配。对执行过程崩溃仍留有不确定性。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

冷恢复会话、恢复角色和未结算任务是三个不同概念。权限继承只发生一次，现场卡死要用户进 worker 会话处理。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

从两个独立的只读文档任务练习。迁移前核对真实权限和回报，出现挂起就进对应会话接回，避免两人同时改同一文件。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码可追到派工、权限继承及结算；未在真实 DSH 宿主运行。

- 已检查：作者 README、包清单、源码路径 src/host/index.js、src/host/dispatch.js、src/host/permission-inherit.js、src/host/tools/gate.js、src/client/index.js、README.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定版本宿主创建、权限、消息结算与前端右栏。未安装、未执行任何真实任务。
- 下一步：在真实兼容宿主验证两个只读任务、权限变更、一个等待和人工退出，对照手工双会话。[Q03](#research-q03)

**分析版本**

- **仓库**：[fengshenx/dsh-leader-agent](https://github.com/fengshenx/dsh-leader-agent)
- **版本号**：0.11.0（[固定提交 8bdd7dd](https://github.com/fengshenx/dsh-leader-agent/tree/8bdd7ddfe5d3eb1fdd9cd3d9f91a3b7c9b3a11e4)）
- **版本日期**：2026-12-08（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

待验证：让任务卡显示最后一次已持久化回报和人工接回入口，可能减少误判；同任务对照不减少漏报或人工负担就不采用。[Q03](#research-q03)

在真实兼容宿主验证两个只读任务、权限变更、一个等待和人工退出，对照手工双会话。[Q03](#research-q03)

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 205 | 10901 | — | — | 272559 |
| .mjs | source | 33 | 7129 | 4213 | 2437 | — |
| .js | source | 113 | 31801 | 19827 | 10458 | — |
| .js | test | 131 | 38720 | 32375 | 3254 | — |
| .mjs | test | 5 | 1028 | 556 | 412 | — |

</details>

**活跃度**

[![近30天新建 40](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=40&color=737b86&logo=github)](https://github.com/fengshenx/dsh-leader-agent/issues?q=is%3Aissue+created%3A2026-11-11T01%3A54%3A28.794Z..2026-12-11T01%3A54%3A28.794Z) [![近30天关闭 37](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=37&color=737b86&logo=github)](https://github.com/fengshenx/dsh-leader-agent/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-11T01%3A54%3A28.794Z..2026-12-11T01%3A54%3A28.794Z)

暂未获取：Issue 未关闭。

统计日期：2026-12-11。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：维护者能否分派独立的文档核查并判断任务归属、回报与人工退出时机？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 派工怎样绑定项目、卡片和会话，为什么不是普通多开对话？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

日常工作的例子是让一个会话检查使用文档、另一个会话核对代码示例，再由维护者收集支持或反证。插件按本机 DSH HOME 区分项目、worker 登记表和任务卡片，项目决定编排归属，工作目录只决定代码视野；卡片写入归属按宿主调用方会话判断，模型不自选项目。派工函数拒绝卡片和槽位只给一半、身份未确认、持久化缺失或不能查询会话历史的请求。绑定前验卡片状态和归属，所以跨项目或已关闭卡片不会先留下新 worker。

预检之后宿主从项目取工作目录、选择模型及权限，再创建可回到的普通根会话，先写本进程登记并准备落盘，再处理卡片和对外名称。worker 的身份是由项目关系及稳定会话标识形成，板上可见不等于另有文件系统隔离。比手工多开独立会话的增量是持久归属和待回合，而不是并发数量本身。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/index.js:175-209](https://github.com/fengshenx/dsh-leader-agent/blob/8bdd7ddfe5d3eb1fdd9cd3d9f91a3b7c9b3a11e4/src/host/index.js#L175-L209)

项目、worker 登记和会话职责。

<details>
<summary>查看原文（35行）</summary>

```text
  // 项目注册表：编排语境的容器。目录是代码语境，项目是编排语境，二者不合并。
  const projects = createProjectStore({ home: resolveDshHome() })
  // 登记表先建：项目树按它的 `lastUsedAt` 给 worker 排序；冷恢复时 worker 会话
  // 管理器还要按它读回派工时的模型选择。文件读写都在调用时发生，这里只准备路径。
  const workers = createWorkerRegistry({ home: resolveDshHome(), logger })
  // worker 会话管理器要用登记表的同步判定（会话头没有 subagent 标记了，只有登记
  // 知道谁是 worker）。模型选择也随登记表落盘：rc.2 的 `agents.resume` 只从
  // agentOptions 取 route，冷恢复不传回它，自定义模型的 worker 首轮会失败。
  // 派工器要等项目和卡片服务装配完才建；workerSessions 先拿一个可替换的探针，
  // 建好后指向真正的在飞表。归档、卸载、回滚三条路径都经过同一处 dispose。
  let inflightProbe = () => false
  let disposedReporter = async () => {}
  const workerSessions = createWorkerSessions({
    ctx,
    logger,
    resolveSessionSelection: async (sessionId) => {
      const record = await workers.get(sessionId)
      return normalizeModelSelection(record?.agentOptions)
    },
    isInFlight: (sessionId) => inflightProbe(sessionId),
    onDispose: (sessionId, source) => disposedReporter(sessionId, source),
  })
  // 换 leader 后的接管要同时改登记表、通知队列与派工器内存态，而派工器依赖项目
  // 服务（身份判定、worker 目录），只能晚绑定：先占位，装配完再换成真动作。
  /** @type {(change: { projectId: string }) => Promise<void>} */
  let handover = async () => {}
  const projectService = createProjectService({
    store: projects,
    ctx,
    isWorkerSession: workerSessions.isWorkerSession,
    // 最近被投递或刚回报的 worker 排在项目树最前面。
    workerLastUsedAt: async () => new Map(
      (await workers.list()).map((record) => [record.childId, record.lastUsedAt]),
    ),
    onLeaderReplaced: (change) => handover(change),
```

</details>

**依据 2 · 源码核查**：[src/host/index.js:213-234](https://github.com/fengshenx/dsh-leader-agent/blob/8bdd7ddfe5d3eb1fdd9cd3d9f91a3b7c9b3a11e4/src/host/index.js#L213-L234)

按会话角色及项目决定写入、工具与设置。

<details>
<summary>查看原文（22行）</summary>

```text
  // 工具面按角色分配：leader 拿到编排与全库查询，worker 与普通会话都没有。
  // 裁剪在 `agent/created` 时对 agent 作用域做（见 `applyToolGate`）。
  const isLeaderSession = (sessionId) => projectService.isLeaderSession(sessionId)
  // 卡片写入只给 leader 与 worker。工具面已经按角色裁过，这里再判一次是因为换协调
  // 者不重建旧会话：退役者手里的写入工具要到下次会话重建才收走。
  const canWriteCards = (sessionId) => canWriteCardsFor({
    sessionId,
    isLeaderSession,
    isWorkerSession: workerSessions.isWorkerSession,
    awaitIndex: () => projectService.awaitIndex(),
  })

  const cards = createCardStore({ home: resolveDshHome() })
  // 卡片按项目归属：归属由宿主按调用方会话判定，模型不传项目参数。
  const resolveProject = (sessionId) => projectService.resolveProjectOfSession(sessionId)

  // 浏览器侧要读项目、也要建项目，走 dsh 官方的 Typert 远程调用（`/api`
  // 共享通道），与工作区控制器同构。
  const store = createNotificationStore({ logger })
  // 设置是实例级的：同一数据根下的所有项目共用一份，派工器在每次投递时现取，
  // 设置页保存后不需要重启。
  const settings = createSettingsStore({ home: resolveDshHome(), logger })
```

</details>

**依据 3 · 源码核查**：[src/host/dispatch.js:1368-1402](https://github.com/fengshenx/dsh-leader-agent/blob/8bdd7ddfe5d3eb1fdd9cd3d9f91a3b7c9b3a11e4/src/host/dispatch.js#L1368-L1402)

在派工前核验 leader、持久化/查询、卡片及工作目录。

<details>
<summary>查看原文（35行）</summary>

```text
  async function dispatch({ parent, name, cardId, slot, tags, model, effort, signal }) {
    const normalizedName = normalizeWorkerName(name)
    // 绑定参数成对出现：只给一半会让调用方以为绑上了，实际什么都没发生。
    if ((cardId === undefined) !== (slot === undefined)) {
      throw new Error('spawn_worker: cardId 与 slot 必须成对传入（要绑卡就两者都给，不绑就都不给）')
    }
    if (tags !== undefined && !Array.isArray(tags)) {
      throw new Error('spawn_worker: tags 必须是字符串数组')
    }
    // 派工是唯一会真的拉起一个会话的操作，身份判定必须比工具面严一档。
    await assertLeader(parent, {
      pending: 'spawn_worker: 项目注册表尚未读出，无法确认 leader 身份，暂不能派工',
      refused: 'spawn_worker: 只有项目 leader 能派工，请在左栏项目区块建项目并进入 leader 会话',
    })
    // 续聊是 worker 的既定能力：缺持久化后端（日志不落盘）或查询后端（冷恢复
    // 读不了日志）时 worker 只能跑一轮，拒绝派工而不是静默降级成一次性 worker。
    if (ctx.get('sessionPersistence') === undefined) {
      throw new Error('dsh-leader-agent: 当前组合缺少会话持久化后端，worker 无法续聊，拒绝派工')
    }
    if (ctx.get('sessionQuery') === undefined) {
      throw new Error('dsh-leader-agent: 当前组合缺少会话查询后端，worker 无法冷恢复续聊，拒绝派工')
    }
    // 绑卡前先校验归属与状态：跨项目写会污染对方的看板与上下文，已关闭的卡绑上去
    // 会绕过投递门禁。校验放在建会话之前，被拒时磁盘上连会话都不会留下。
    if (cardId !== undefined) await assertCardAssignable(cardId, parent)
    // 出生标签在建会话前校验：坏标签不能先建一个会话再回滚。
    const birthTags = tags === undefined || tags.length === 0
      ? []
      : applyManualTags([], { add: tags }).tags
    // worker 的工作目录由项目决定：leader 不能指定 worker 跑在哪，也不该让
    // worker 跑到项目外面去。项目目录是绝对路径，worker 会话直接采用。
    const cwd = resolveWorkerCwd?.(parent.id)
    // 槽位默认模型从项目目录的 SLOTS.md 读；模型/effort 的选择与预检放在建会话
    // 之前——非法 route 不该先留下一个等消息的 worker。
    const slotEntry = cwd === undefined || slot === undefined ? undefined : loadSlotTemplates(cwd).get(slot)
```

</details>

**依据 4 · 源码核查**：[src/host/dispatch.js:1421-1461](https://github.com/fengshenx/dsh-leader-agent/blob/8bdd7ddfe5d3eb1fdd9cd3d9f91a3b7c9b3a11e4/src/host/dispatch.js#L1421-L1461)

创建普通根会话并登记其关系与权限。

<details>
<summary>查看原文（41行）</summary>

```text
    const { sessionId: childId, permission } = await workerSessions.spawn({
      cwd,
      name: normalizedName,
      signal,
      permissionFrom: parent.session,
      deferPresentation: true,
      ...modelChoice === undefined ? {} : { selection: modelChoice.selection },
    })
    const agentOptions = modelChoice?.selection
    const record = {
      childId,
      parentSessionId: parent.id,
      parent,
      name: normalizedName,
      tags: birthTags,
      startedAt: Date.now(),
      // worker 以什么权限跑要跟着派工结果回去：继承到完全权限时，用户在派工
      // 那一刻就该知道，而不是事后翻 worker 的会话日志。
      permission,
      ...agentOptions === undefined ? {} : {
        model: `${agentOptions.provider}/${agentOptions.model}`,
        ...agentOptions.reasoningEffort === undefined ? {} : { effort: agentOptions.reasoningEffort },
        modelSource: modelChoice.source,
      },
    }
    // 先记本进程归属，再落登记表：落盘失败时同轮投递仍然可用（见 `owners`）。
    owners.set(childId, {
      parentSessionId: parent.id,
      name: normalizedName,
      assignment: { cardId: cardId ?? null, slot: slot ?? null },
      ...agentOptions === undefined ? {} : {
        model: `${agentOptions.provider}/${agentOptions.model}`,
        ...agentOptions.reasoningEffort === undefined ? {} : { effort: agentOptions.reasoningEffort },
        modelSource: modelChoice.source,
      },
    })
    // 登记先于绑卡/呈现：登记失败时还没有卡槽与半成品会话要回滚。
    // 保护集合不可读时 skipTrim，不能把空集合当成「无保护」。
    const protectedForRegister = protectedIds === null
      ? null
      : new Set(protectedIds).add(childId)
```

</details>

#### 缺口

- 未实测多个 worker 访问同一项目目录
  **影响**：会话隔离不会自动解决并行修改冲突
  **进一步探讨**：先从独立的只读检查任务验证身份和目录

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 回报何时结算，失败怎样保留？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

每条在飞记录与实际领走的消息标识绑定。收到 turn/end 后检查该轮由 Leader 开启且消费了指定消息，只有这样助手文本才算该次任务结果。用户自己打开的回合如果抢先消耗那条派工消息，当前记录被删除而不把用户对话当派工回报；宿主已领走消息后在执行开始前阻止时则会形成失败状态。

第一次结算就冻结摘要和终态，写入通知后尝试投递；读面更新时间写失败不撤销已经持久化的通知。写通知失败时可保存当前内存记录待后续结算重试；成功后只移除属于该轮的在飞对象，避免覆盖刚发出的下一轮。区分出轮、入队和送达能减少把用户产生的答案错认 worker 成果，但进程中断前还没产生终态时没有相应结算收据。重开 worker 会话不表示前一轮完成。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/dispatch.js:1744-1778](https://github.com/fengshenx/dsh-leader-agent/blob/8bdd7ddfe5d3eb1fdd9cd3d9f91a3b7c9b3a11e4/src/host/dispatch.js#L1744-L1778)

以消费与开轮归属判断，用户轮次、blocked 和错误有独立处理。

<details>
<summary>查看原文（35行）</summary>

```text
  async function settleTurn(sessionId, reason, turn) {
    const record = inflight.get(sessionId)
    if (record === undefined) return false
    // 销毁回报已经占住这一轮：并发的 turn/end 不能再发一条重复通知。
    if (record.disposed !== undefined) return false
    // 摘要与终态在第一次结算时冻结进记录：落盘失败后下一轮结束时重试的必须是
    // **这一轮**的产物，不能被下一轮的 assistant 文本覆盖。
    if (record.summary === undefined) {
      const consumed = turn?.leaderMessageIds.has(record.messageId) === true
      const claimed = turn?.leaderClaimedMessageIds?.has(record.messageId) === true
      const attributed = turn?.openedBy === 'leader' && consumed
      if (!attributed) {
        if (consumed) {
          inflight.delete(sessionId)
          return false
        }
        // 模型 route 在 `preStep`/`prepareRequest` 就失败时，这一轮还没走到
        // `user/message`，但宿主已经在 `agent/inbox/claimed` 里报过取走了谁的输入。
        // 用户 claim 的轮次失败不能算派工失败，记录要留着等任务消息真正进入下一轮。
        // 未归属的轮次只接 error 终态；`blocked` 是例外——宿主在 pre-step 就 reject，
        // 消息已被取走且不会落成 user/message，不结算就是「投递成功、随后静默」。
        if (turn?.openedBy !== undefined) return false
        const blockedAndClaimed = reason?.kind === 'blocked' && claimed
        if (!blockedAndClaimed && reason?.kind !== 'error') return false
        record.outcome = 'failed'
        record.summary = blockedAndClaimed
          ? describeBlockedTurn(sessionId, reason)
          : describeTurnFailure(reason)
        record.unattributed = true
        if (claimed) record.claimed = true
      } else {
        record.outcome = reason?.kind === 'completed' ? 'completed' : 'failed'
        record.summary = record.outcome === 'completed'
          ? turn.text
          : describeTurnFailure(reason)
```

</details>

**依据 2 · 源码核查**：[src/host/dispatch.js:1781-1807](https://github.com/fengshenx/dsh-leader-agent/blob/8bdd7ddfe5d3eb1fdd9cd3d9f91a3b7c9b3a11e4/src/host/dispatch.js#L1781-L1807)

冻结摘要、通知持久化、保护新轮状态并保留补投。

<details>
<summary>查看原文（27行）</summary>

```text
    const judged = record.outcome === 'completed'
      ? { ok: true, result: { stopReason: 'completed', output: [{ type: 'text', text: record.summary }] } }
      : { ok: false, error: new Error(record.summary) }
    // 落盘即结算成功：通知进了队列就不会丢。落盘失败时记录（连同冻结的摘要）
    // 还在，这个 worker 下一轮结束时再结算同一份内容；`enqueue` 按 id 幂等，
    // 重试不会多出一条通知。
    const notification = await emitNotification(record, judged)
    // 回报时间是执行者的活性事实（巡查与 `list_cards` 都读它）：落盘成功之后再记，
    // 写不进去只少了这一个读面，不能让已经送到的结算回头变成失败。
    try {
      await workers.markReported(sessionId, Date.now())
    } catch (error) {
      logger(`dsh-leader-agent: worker ${sessionId} 的回报时间落盘失败：${error instanceof Error ? error.message : String(error)}`)
    }
    // 落盘期间 leader 可能已经投出下一轮并登记了新记录：只清自己那一条，否则
    // 会把新记录一起删掉，那一轮结束时就漏结算。
    if (inflight.get(sessionId) === record) inflight.delete(sessionId)
    // 这一轮已经结束，下一次提醒从下一轮重新起算。
    alertAt.delete(sessionId)
    try {
      await deliver(notification, record.parent)
    } catch (error) {
      // 已经落盘：投递失败留给空闲检测与补投通道，一次 IO 抖动不能让这一轮
      // 重结算一遍（那会再唤醒父会话一次，且第二条正文是新一轮的产物）。
      logger(`dsh-leader-agent: 投递 worker ${sessionId} 的完成通知失败：${error instanceof Error ? error.message : String(error)}`)
    }
    return true
```

</details>

**依据 3 · 作者声明**：[README.md:144-152](https://github.com/fengshenx/dsh-leader-agent/blob/8bdd7ddfe5d3eb1fdd9cd3d9f91a3b7c9b3a11e4/README.md#L144-L152)

作者声明宿主长驻、强制停止与中断结算边界。

```text
## 当前限制

- **后台编排需要长驻宿主**（web / desktop / sdk）：headless 是一次性 CLI，没有载体接收回报。
- **Leader 能纠偏、不能中止 worker**：宿主的 subagent 工具对 worker 无效；真卡死只能请人进它的会话处理。
- **回报依赖轮次正常结束**：进程在 worker 跑完前被杀，那一轮不结算。
- **看板与项目树只对项目会话展示**；标签栏是 DOM 注入，状态按项目存在浏览器 localStorage。
- **卡片详情只能改链接或删卡**；其它卡片修改仍归 Leader 的工具。
- **项目注册表只经左栏操作**，项目会话与官方工作区树并存。
- **客户端与宿主版本耦合。**
```

#### 缺口

- 未在实际宿主验证通知进程中断与 UI 映射
  **影响**：不能承诺历史运行的全部任务自动闭环
  **进一步探讨**：比较正常结算、未落盘强停与通知已落盘但未展示的结果

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样限定权限、采用成本和人工退出？

**研究主题**：依赖、兼容与流程、效果与总成本、新假设与验证、采用判断

#### 完整回答

需要长驻 DSH 宿主，已有会话持久化、查询和合适的模型资源。有两个以上独立文档核查时，可用兼容 Profile 指定只读可见范围，人工定义接受材料，先为两个短任务记录 worker 会话、任务标识与预期回报。权限只在派工前继承 Leader 当时的沙箱和审批设定，随后 Leader 改策略不会改变已派 worker；按角色限制工具也只是 Host 工具权限，不能视为项目之间的操作系统隔离。受后台进程承载方式限制，Leader 无法通过自己的工具强制停止持续 worker，用户需要在 worker 会话里人工干预。

首次需要核对宿主接口、权限及卡片范围，执行会有并行会话模型消耗，最终仍要人工检查文件与引用；实际费用与工时未知。待验证：对无法确定挂起原因的卡片显示最后一条已持久化回执和人工接回入口，可减少误认已经结束的任务。为两个只读审查任务对比手工多会话与插件编排，分别测试一个回报正常、一个故障；若恢复工作量或漏结算没有减少，或者权限比人工拆分更难核对，就保持简单会话。此方案不是已有功能。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/dispatch.js:1377-1389](https://github.com/fengshenx/dsh-leader-agent/blob/8bdd7ddfe5d3eb1fdd9cd3d9f91a3b7c9b3a11e4/src/host/dispatch.js#L1377-L1389)

宿主身份与会话持久化/查询前提。

<details>
<summary>查看原文（13行）</summary>

```text
    // 派工是唯一会真的拉起一个会话的操作，身份判定必须比工具面严一档。
    await assertLeader(parent, {
      pending: 'spawn_worker: 项目注册表尚未读出，无法确认 leader 身份，暂不能派工',
      refused: 'spawn_worker: 只有项目 leader 能派工，请在左栏项目区块建项目并进入 leader 会话',
    })
    // 续聊是 worker 的既定能力：缺持久化后端（日志不落盘）或查询后端（冷恢复
    // 读不了日志）时 worker 只能跑一轮，拒绝派工而不是静默降级成一次性 worker。
    if (ctx.get('sessionPersistence') === undefined) {
      throw new Error('dsh-leader-agent: 当前组合缺少会话持久化后端，worker 无法续聊，拒绝派工')
    }
    if (ctx.get('sessionQuery') === undefined) {
      throw new Error('dsh-leader-agent: 当前组合缺少会话查询后端，worker 无法冷恢复续聊，拒绝派工')
    }
```

</details>

**依据 2 · 源码核查**：[src/host/permission-inherit.js:11-23](https://github.com/fengshenx/dsh-leader-agent/blob/8bdd7ddfe5d3eb1fdd9cd3d9f91a3b7c9b3a11e4/src/host/permission-inherit.js#L11-L23)

父权限只在创建时继承，随后各会话独立。

<details>
<summary>查看原文（13行）</summary>

```text
 * 继承在会话建好之后、首轮之前：追加 knob 覆盖事件。`source: 'delegation'` 是宿主
 * 给派生子会话的既有标记（宿主 subagent 也用它写 `approval/policy`），表示这不是
 * 用户在这条会话里的选择。
 *
 * `permission/preset` 只在 leader 是 `auto` 时补写：auto 的身份不在 knob 值里——它的
 * bundle（`danger-full-access` + `ask`）不匹配任何配置 preset，`derive()` 从 knobs
 * 反推会落到 `custom`，而 auto-review 的审查门判据正是
 * `permissionPresets.current(session) === 'auto'`。只继承裸 knobs 等于「沙箱放开、
 * 审查门关掉」，比不继承更宽。普通 preset 不写名字：knobs 一致时 `derive()` 反推
 * 出的就是同一个档。
 *
 * 边界：只继承一次，即派工那一刻。leader 之后切换 preset 不影响已派出的 worker——
 * 权限在宿主里本来就是逐会话的，worker 是独立会话。
```

</details>

**依据 3 · 源码核查**：[src/host/tools/gate.js:184-193](https://github.com/fengshenx/dsh-leader-agent/blob/8bdd7ddfe5d3eb1fdd9cd3d9f91a3b7c9b3a11e4/src/host/tools/gate.js#L184-L193)

工具角色限制入口。

<details>
<summary>查看原文（10行）</summary>

```text
export function applyToolGate({ agent, isLeaderSession, isWorkerSession }) {
  const denied = deniedToolsFor({ agent, isLeaderSession, isWorkerSession })
  if (denied.length === 0) return denied
  try {
    agent.ctx.tools.restrict({ deny: denied })
    return denied
  } catch (error) {
    if (!isUnknownToolError(error)) throw error
    return denyAvailable(agent, denied)
  }
```

</details>

**依据 4 · 源码核查**：[src/host/index.js:234-243](https://github.com/fengshenx/dsh-leader-agent/blob/8bdd7ddfe5d3eb1fdd9cd3d9f91a3b7c9b3a11e4/src/host/index.js#L234-L243)

老 worker 重启时重新登记，失败时记录范围提示。

<details>
<summary>查看原文（10行）</summary>

```text
  const settings = createSettingsStore({ home: resolveDshHome(), logger })
  // 启动时按登记表收编既有 worker 会话 id：工具面裁剪是同步判定，登记表是异步的，
  // 需要一份内存集合；不灌入的话重启后老 worker 会被当成普通会话，拿到 leader 工具。
  const adoptedWorkers = workers.list().then((records) => {
    for (const record of records) workerSessions.adopt(record.childId)
    return records.map((record) => record.childId)
  }).catch((error) => {
    logger(`dsh-leader-agent: 读取 worker 登记表失败，重启后的老 worker 工具面可能偏宽：${error instanceof Error ? error.message : String(error)}`)
    return []
  })
```

</details>

**依据 5 · 作者声明**：[README.md:144-152](https://github.com/fengshenx/dsh-leader-agent/blob/8bdd7ddfe5d3eb1fdd9cd3d9f91a3b7c9b3a11e4/README.md#L144-L152)

长驻及不能由 Leader 直接中止的声明。

```text
## 当前限制

- **后台编排需要长驻宿主**（web / desktop / sdk）：headless 是一次性 CLI，没有载体接收回报。
- **Leader 能纠偏、不能中止 worker**：宿主的 subagent 工具对 worker 无效；真卡死只能请人进它的会话处理。
- **回报依赖轮次正常结束**：进程在 worker 跑完前被杀，那一轮不结算。
- **看板与项目树只对项目会话展示**；标签栏是 DOM 注入，状态按项目存在浏览器 localStorage。
- **卡片详情只能改链接或删卡**；其它卡片修改仍归 Leader 的工具。
- **项目注册表只经左栏操作**，项目会话与官方工作区树并存。
- **客户端与宿主版本耦合。**
```

#### 缺口

- 未运行并行文档核查、挂起与权限变更试验
  **影响**：不知道对实际模型用量、恢复工时和多会话误写的净影响
  **进一步探讨**：同一批文档任务保留原对照及人工退出记录

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
