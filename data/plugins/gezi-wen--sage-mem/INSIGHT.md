# sage-mem

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[a068c41](https://github.com/gezi-wen/sage-mem/tree/a068c41152af1f0b189577b891fdf22a5e52e746)

<!-- BEGIN META -->
[![GitHub ★ 35](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=35&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/gezi-wen/sage-mem) [![npm 30d 18,213](https://img.shields.io/static/v1?label=npm+30d&message=18%2C213&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/sage-mem) [![最新发布 2026-11-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/sage-mem)
<!-- END META -->

> **功能**：为 DeepSeek Harness 提供本地 Markdown 记忆、按问题召回和记忆管理，并提供可选外部访问与增量拉取。

> **亮点**：以本地可读记录接入宿主提示组装，拉取另有预演及版本校验。见 [Q01](#research-q01) 至 [Q03](#research-q03)。

> **主要限制**：提示会交给选定模型，工具写入守卫不包所有写入，镜像与拉取各有状态和外部影响。见 [Q03](#research-q03) 和 [Q04](#research-q04)。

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
  - [Q01 · 什么工作里值得自动召回而不是每次手工贴笔记？](#detail-section-11)
  - [Q02 · 同题、变更与异常怎样改变注入？](#detail-section-12)
  - [Q03 · 写入守卫、可选外部访问与拉取分别保护什么？](#detail-section-13)
  - [Q04 · 什么范围的试用还能保持资料控制？](#detail-section-14)
  - [Q05 · 将来源与本次代次绑定的短回执能否减少过期规则误用？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：反复需要引用同一项目约定的 DSH 用户，可用虚构记录先核对召回范围。见 [Q01](#research-q01)。

手工挑项目笔记更容易确定传入内容，代价是每次重新找资料。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 召回注入 | 把候选内容纳入组装 | 模型和有效性需要用户审核 |
| 外部读侧 | 提供由当前开关控制的可选窗口 | 试用时关闭 |
| 增量拉取 | 预演及条件落地候选文件 | 显式启用、版本与冲突处理 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 提示组装与会话 API | 是 | 获取召回输入与安装段落 | 保留未经注入的原提示 |
| 虚构 Markdown 和获许可模型 | 试用必需 | 核对数据与接收方 | 无法确认去向时只观察源码 |
| 外部镜像或拉取配置 | 仅可选 | 跨机数据 | 初次试用不启用 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 隔离 | 关闭自动整理、镜像，不设远端 | 只用虚构记录 |
| 试用 | 比较同题、无关题与旧规则 | 核对结果和实际提示范围 |
| 退出 | 停用并保留原项目笔记 | 记录错误召回和可能出站 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 测试配置与可用模型 | 准备对照小样 | 工时未知 |
| 持续 | 模型输入与磁盘 | 处理旧规则和冲突 | 额外成本未测 |
| 恢复 | 源文件副本 | 停止出站功能并回到笔记 | 恢复耗时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 召回 | 只在对应提示生命周期中择材 | 正确性和节约估计 |
| 写入恢复 | 支持版本拒绝与冲突保留 | 实际竞争条件 |
| 外部独立控制 | 默认无远端不会应用 | 真实共享和安全效果 |

> **思考**：提示会交给选定模型，工具写入守卫不包所有写入，镜像与拉取各有状态和外部影响。见 [Q03](#research-q03) 和 [Q04](#research-q04)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：以本地可读记录接入宿主提示组装，拉取另有预演及版本校验。见 [Q01](#research-q01) 至 [Q03](#research-q03)。

提示召回过滤与文件写入分开，个别失败有不同状态，参见 [Q02](#research-q02) 与 [Q03](#research-q03)。

<a id="detail-section-5"></a>

### 1.4 主要限制

提示会交给选定模型，工具写入守卫不包所有写入，镜像与拉取各有状态和外部影响。见 [Q03](#research-q03) 和 [Q04](#research-q04)。

<a id="detail-section-6"></a>

### 1.5 使用建议

隔离配置只用虚构记录，关闭自动整理和外部镜像，不配置远端；确认许可模型后试验。遇到旧规则误引或去向不明时退出。见 [Q04](#research-q04)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

核对固定版实际召回、写入守卫与新增拉取边界。未执行插件或访问真实资料。

- 已检查：作者 README、包清单、源码路径 package.json、lib/index.js、lib/recall/injector.js、CHANGELOG.md、lib/assembly/write-gate-mount.js、lib/assembly/mirror-mount.js、lib/sync/pull.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：覆盖固定根包的主要召回、写入、镜像与新增拉取路径。未执行自动整理、远端复制、模型或宿主代码。
- 下一步：虚构记忆对照当前任务、修订及过期三个场景，再核对外部功能关闭和原笔记的退出。

**分析版本**

- **仓库**：[gezi-wen/sage-mem](https://github.com/gezi-wen/sage-mem)
- **版本号**：2.28.0（[固定提交 a068c41](https://github.com/gezi-wen/sage-mem/tree/a068c41152af1f0b189577b891fdf22a5e52e746)）
- **版本日期**：2026-12-03（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

通过小型回执核对文件修订、有效性和真实注入，检验能否降低过期引用。见 [Q05](#research-q05)。

虚构记忆对照当前任务、修订及过期三个场景，再核对外部功能关闭和原笔记的退出。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 13 | 4073 | 3076 | 774 | — |
| .md | source | 30 | 14212 | — | — | 285752 |
| .js | source | 125 | 49135 | 32320 | 14536 | — |
| .cjs | source | 2 | 309 | 217 | 69 | — |
| .mjs | test | 120 | 35362 | 27838 | 4857 | — |
| .md | test | 39 | 1507 | — | — | 21895 |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/gezi-wen/sage-mem/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=1&color=737b86&logo=github)](https://github.com/gezi-wen/sage-mem/issues?q=is%3Aissue+created%3A2026-11-04T03%3A19%3A25.364Z..2026-12-04T03%3A19%3A25.364Z) [![近30天关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/gezi-wen/sage-mem/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-04T03%3A19%3A25.364Z..2026-12-04T03%3A19%3A25.364Z)



统计日期：2026-12-04。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：固定版本的本地记忆如何进入新会话，新增外部访问和拉取会如何改变数据边界？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 什么工作里值得自动召回而不是每次手工贴笔记？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

反复打开 DSH 会话且需复用相同项目约定的人，原办法是手工挑相关 Markdown 或在每轮全量粘贴。插件保存本地可核对的记录，接入 prompt 组装而不是替代模型的回答。合格结果是只把相关、未失效的约定带入新任务，并能对冲突保留待人工核对。旧稿 2.10.2 提到基于问题召回、写入版本和独立自动整理。新版继续这一方向，同时用独立镜像与远端拉取增加了数据移动面，不能借旧报告推断均为本地。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:78-98](https://github.com/gezi-wen/sage-mem/blob/a068c41152af1f0b189577b891fdf22a5e52e746/lib/index.js#L78-L98)

真实注册写入门、外部镜像与提示召回。

<details>
<summary>查看原文（21行）</summary>

```text
    const tools = mountMemoryTools(ctx, { memory: this })
    mountObserve(ctx, MEMORY_DIR)
    // ⚠️ 写入门必须在 apply 里**同步**注册（见 lib/assembly/write-gate-mount.js 头注的「注册窗口」）。
    mountWriteGate(ctx, MEMORY_DIR)

    // 2.17.0：压缩前提醒（实验性，默认关；关着时每步只是一次开关读取）。
    mountPreCompact(ctx, { memoryDir: MEMORY_DIR })

    // 2.25.0：外部访问读侧（白名单导出 + 只读 MCP）。默认关，关着时一行都不跑。
    // `readExternal` 给的是**现读**设置（不进 restartRequired）：开关改完立刻起停。
    this.mirror = mountMirror(ctx, { memoryDir: MEMORY_DIR, stateRoot: STATE_ROOT, readExternal: readExternalSettings })
    this.mirror.refresh().catch(() => {})
    if (typeof ctx.effect === 'function') ctx.effect(() => () => this.mirror.dispose())

    // 会话级注入状态：一处持有、一处提交（见 lib/recall/state.js 的头注）。
    const injectState = createSessionInjectState()

    // 按问题检索注入：system-prompt/assemble 是异步 waterfall，监听器可 await。
    // 编排骨架在 lib/recall/injector.js，选材 / 渲染 / 预算三段是纯函数；行为由
    // test/recall-golden-test.mjs 的 11 个场景逐字节守着。
    ctx.on('system-prompt/assemble', createRecallInjector({ ctx, state: injectState, tools }))
```

</details>

**依据 2 · 源码核查**：[lib/recall/injector.js:118-145](https://github.com/gezi-wen/sage-mem/blob/a068c41152af1f0b189577b891fdf22a5e52e746/lib/recall/injector.js#L118-L145)

从实际会话及真实用户消息产生检索输入。

<details>
<summary>查看原文（28行）</summary>

```text
  // 按问题检索注入：system-prompt/assemble 是异步 waterfall，监听器可 await。
  // 从 agent.session 拿当前 user message，扫 memory 目录按摘要匹配选相关
  // 文件，读全文作为动态 context 段注入——让 agent 第一轮就「想起」。
  return async function recallInjection(assembly, context, next) {
    const assembled = await next()
    // session id 在 try 外先取好：catch 里也要能带上它（拿到什么带什么）。
    const sessionId = context?.agent?.session?.id ?? ''
    try {
      const agent = context?.agent
      const session = agent?.session
      if (!session) return assembled
      // DSH 0.1.7 起 Session 的历史读取接口在陆续调整（snapshotEvents / eventAt /
      // ownEvents 已弃用）。deriveMessages 在 0.1.7-rc.1 实测仍在且仍同步，但这三行
      // 不是白写的：方法一旦被改名或改成异步，老写法要么静默不注入、要么把 Promise
      // 当数组展开成空。宁可日志里响一声，也不要"记忆不注入但日志一字没有"。
      if (typeof session.deriveMessages !== 'function') {
        warnLog(ctx, 'session.deriveMessages() 不可用 —— 记忆召回已跳过（DSH session API 变了？）', sessionId)
        return assembled
      }
      const derived = session.deriveMessages()
      const messages = [...(derived && typeof derived.then === 'function' ? await derived : derived)]

      // 关键：DSH 0.1.5 把工具结果（source.kind === 'tool'）和注入内容
      // （source.kind === 'plugin'）也存成 role: 'user' 的消息。只按 role 取
      // 「最后一条」会取到 tool-result，extractText 得到空串，下面的长度检查
      // 直接返回——表现就是全程静默不注入。只有 source.kind === 'user' 是真人输入。
      const userMessages = messages.filter(m => m?.role === 'user' && m?.source?.kind === 'user')
      const text = extractText(userMessages[userMessages.length - 1]?.content)
```

</details>

**依据 3 · 源码核查**：[CHANGELOG.md:10-27](https://github.com/gezi-wen/sage-mem/blob/a068c41152af1f0b189577b891fdf22a5e52e746/CHANGELOG.md#L10-L27)

最新发布变化集中在跨设备增量拉取。

<details>
<summary>查看原文（18行）</summary>

```text
## 2.28.0

**主题：跨设备第 2 步 —— 搬得动。远端「一侧动过」的文件可以拉进来了；两侧都动过的，两份都留下，谁也不覆盖。**

版本判定：2.28.0（MINOR）｜理由：新增一个对外工具 `memory_sync_pull` 与一条会写主库的路径，**默认休眠**（没配远端就明确拒绝，`apply` 默认 false）｜不改记忆格式、不改注入链、不改既有工具行为｜一版一件事：`3.0.0` 跨设备大版本的第 2 步（4.0.0 的「搬得动」）。

### 行为变更

- **新工具 `memory_sync_pull`**（默认**预演**）：把远端记忆目录里「一侧动过、另一侧没动」的文件搬进本机主库。
  - 远端新增 → 新建，并补一行索引；
  - 仅远端改 → **先备份本地原件**再覆盖，写入带 `expectedRevision`；
  - 两侧都动过 → **主库一个字节都不改**，两份正文进一条冲突记录（`kind: external_change`），远端原件另存 `<状态根>/sync/incoming/<时间戳>/`；
  - 其余（本地新增 / 远端删除 / 本地删除 / 数据不一致）只报告 —— **永不删除任何文件**；
  - 不传 `apply: true` 时**不拉正文、不写盘、不动基线**。
- **`memory_sync_check` 的 ssh 默认超时 20 → 30 秒**（`DEFAULT_TIMEOUT_MS`，两个工具共用）：经 Tailscale 到自建主机实测单次握手 5–20 秒，20 秒的上限在连续调用时会真的撞上，而它撞上时报的是「连不上远端」，读起来像主机挂了。
- **`~` 开头的远端目录现在真的能用**：2.27.0 生成的命令是 `cd '~/mem'`，而 `~` **不会**在单引号里被 shell 展开 —— 真机上直接「没有那个文件或目录」。现在开头的 `~` 换成留在引号外的 `$HOME`；`~user/...` 形式明确拒绝（展开规则依赖远端账户表，猜错就是默默读错目录）。
- **拉取会刷新被搬文件的 mtime**：落盘后 mtime = 现在。这会短暂影响「陈旧记忆」类判据（这些文件刚从另一台机器过来，算新鲜是合理的）。
- **单次最多搬 50 个文件**：本地库基本为空时远端全量都会被判「远端新增」，一次搬上百个等同于整库首次搬迁 —— 那种事该用 `scp -r` 明确做一次。撞上限报 `too_many`，一个都不搬。
```

</details>

#### 缺口

- 没有团队复用时的错误和节时数据
  **影响**：不能以机制估计命中率和实际回报
  **进一步探讨**：用人工笔记和插件各处理相同有无相关记忆的任务

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 同题、变更与异常怎样改变注入？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

召回事件先让下游组装，再从 deriveMessages 取最新用户本人消息。没会话或宿主方法不匹配会降级为原提示。记录会话轮数；压缩导致代次变化后不能使用上一步门禁。只有扫描缓存命中、代次相同、输入及文件集合和冲突指纹一致时才跳过重复打分。调试账可区分未选、候选超预算和按有效性被阻止。最后把召回结果按字面追加到提示，禁用模板插值不等于模型不会采信过期文字。旧稿的命中与预算边界仍适用，而当前状态可分辨更多早退原因。

#### 证据与依据

**依据 1 · 源码核查**：[lib/recall/injector.js:121-156](https://github.com/gezi-wen/sage-mem/blob/a068c41152af1f0b189577b891fdf22a5e52e746/lib/recall/injector.js#L121-L156)

宿主不兼容及只接受真人输入。

<details>
<summary>查看原文（36行）</summary>

```text
  return async function recallInjection(assembly, context, next) {
    const assembled = await next()
    // session id 在 try 外先取好：catch 里也要能带上它（拿到什么带什么）。
    const sessionId = context?.agent?.session?.id ?? ''
    try {
      const agent = context?.agent
      const session = agent?.session
      if (!session) return assembled
      // DSH 0.1.7 起 Session 的历史读取接口在陆续调整（snapshotEvents / eventAt /
      // ownEvents 已弃用）。deriveMessages 在 0.1.7-rc.1 实测仍在且仍同步，但这三行
      // 不是白写的：方法一旦被改名或改成异步，老写法要么静默不注入、要么把 Promise
      // 当数组展开成空。宁可日志里响一声，也不要"记忆不注入但日志一字没有"。
      if (typeof session.deriveMessages !== 'function') {
        warnLog(ctx, 'session.deriveMessages() 不可用 —— 记忆召回已跳过（DSH session API 变了？）', sessionId)
        return assembled
      }
      const derived = session.deriveMessages()
      const messages = [...(derived && typeof derived.then === 'function' ? await derived : derived)]

      // 关键：DSH 0.1.5 把工具结果（source.kind === 'tool'）和注入内容
      // （source.kind === 'plugin'）也存成 role: 'user' 的消息。只按 role 取
      // 「最后一条」会取到 tool-result，extractText 得到空串，下面的长度检查
      // 直接返回——表现就是全程静默不注入。只有 source.kind === 'user' 是真人输入。
      const userMessages = messages.filter(m => m?.role === 'user' && m?.source?.kind === 'user')
      const text = extractText(userMessages[userMessages.length - 1]?.content)

      // ── 代次：**先处理状态转换，再算正文与控制提示** ──
      // `begin()` 会把「这一次观测到的消息条数」立刻落进状态（Q08）——去重 / 零命中 /
      // 预算拒绝的轮次不会走到 commit，若不在这里落账，下一次 begin 就还拿旧基数比，
      // 压缩就永远判不出来。条数下降时它同时把签名、两本账、卡签名、baseline 标记归零。
      const ledgerKey = session.id || 'no-session-id'
      const st = state.begin(ledgerKey, messages.length)

      // 扫描本身很便宜（命中缓存时只做一次 readdir 比文件名集合，1000 份实测 0.7 ms），
      // 贵的是它后面的打分：逐份切段 + BM25。闸门因此放在扫描之后、检索之前。
      const scanned = await scanMemoryFilesDetailed(ctx, sessionId)
```

</details>

**依据 2 · 源码核查**：[lib/recall/injector.js:159-175](https://github.com/gezi-wen/sage-mem/blob/a068c41152af1f0b189577b891fdf22a5e52e746/lib/recall/injector.js#L159-L175)

缓存和代次与冲突门禁。

<details>
<summary>查看原文（17行）</summary>

```text
      // ── 短路闸门（2.4.3）──
      // 「问题没变、目录没变、baseline 该发的发了、冲突队列没动」同时成立时，这一步算出来的
      // 候选必然与上一步逐条相同，`selectRecall` 的签名比对也必然判去重 —— 判据已经齐了，
      // 就先判，把打分整段跳过。一个带 10 次工具调用的回合里，有 9 步走这条路。
      //
      // 三条不许短路的硬条件，缺一不可：
      //   1. `scanned.cached === true` —— 这次是**缓存命中**，说明目录名集合没变、watcher 代次也没动
      //      （代次是「只改内容、不改名」的唯一失效信号），正文与上一步逐字相同，指纹才可信。
      //      `cached !== true` 说明这次是真扫了盘 —— 内容刚被改过，而指纹里只有文件名，判不出来；
      //   2. `!st.generationChanged` —— 刚判出上下文被压缩，账本刚归零，必须重算；
      //   3. `gate !== null` —— 冲突队列读不到（`conflictsFingerprint` 返回 null）时放弃，
      //      宁可多算一遍，也不要把「看不见」当成「没变」。
      const conflicts = await conflictsFingerprint({ stateRoot: STATE_ROOT })
      const gate = conflicts === null
        ? null
        : gateFingerprint({ text, namesKey: scanned.namesKey, baselineDone: st.baselineDone, conflicts })
      if (gate !== null && scanned.cached === true && !st.generationChanged && st.gate === gate) {
```

</details>

**依据 3 · 源码核查**：[lib/recall/injector.js:269-305](https://github.com/gezi-wen/sage-mem/blob/a068c41152af1f0b189577b891fdf22a5e52e746/lib/recall/injector.js#L269-L305)

实际调试区分预算和有效性。

<details>
<summary>查看原文（37行）</summary>

```text
      // ── 调试账（1.7.0）────────────────────────────────────────────────
      // 控制台一行 JSON 与面板「工具 → 注入调试」共用这一份 payload。
      // **只在开关打开时才构造 payload**：关着的时候 makeDebug 返回 null，payload
      // 与缓冲记录都不会被建出来（零开销）；debugEnabled() 每次现读，与 debug.js 同一条。
      //
      // 口径（面板上照此措辞，别让人误读）：
      //   - `chars` = **这一步**真进正文的字节（不含状态卡、不含历史累计）；
      //   - `sessionChars` = 本代累计正文字节（预算账）；
      //   - `cardChars` = 这一步发出去的状态卡字节（没发就是 0）；
      //   - `deduped` = 同题同命中集刚注过，这一步没重复追加 —— 面板上要解释成
      //     「不是坏了，是去重生效」，否则每轮多步里大部分账看着都是空的；
      //   - `validitySuppressed`（2.0.1）= 被 2.0.0 的有效性规则挡在正文外的条目，
      //     带 `reason`（expired_source / conflict_pending）与 `label`；矛盾还带
      //     `conflictId`，便于去「冲突」页签定位。**这不是检索失败**，是规则生效。
      const debugOn = debugEnabled()
      const makeDebug = debugOn
        ? (outcome) => ({
            at: nowMs,
            sessionId,
            query: typeof text === 'string' ? text.slice(0, 160) : '',
            outcome,
            deduped,
            baseline: baselineTaken,
            scanned: files.length,
            hits: relevant.length,
            scores: relevant.map(f => ({ file: f.file, score: Number(f.score.toFixed(4)) })),
            body: dedupeByFile(bodyRanked).slice(0, 5).map(h => ({ file: h.file, score: Number((h.score ?? 0).toFixed(4)) })),
            picked: picked.map(f => f.file),
            injected: injectedFiles,
            chars: Math.max(0, contentBytes - st.contentBytes),
            sessionChars: contentBytes,
            cardChars: cardPart ? Buffer.byteLength(cardPart, 'utf8') : 0,
            skippedByBudget: skippedForBudget,
            validitySuppressed: validitySuppressedItems(delivered.delivery.items, conflictIdByFile),
            card: cardPart ? 'sent' : (status.cardText ? 'deduped-or-over-budget' : 'none'),
          })
        : () => null
```

</details>

**依据 4 · 源码核查**：[lib/recall/injector.js:353-374](https://github.com/gezi-wen/sage-mem/blob/a068c41152af1f0b189577b891fdf22a5e52e746/lib/recall/injector.js#L353-L374)

禁插值和失败回原组装。

<details>
<summary>查看原文（22行）</summary>

```text
      // ⚠️ `interpolate: false` 不是可选项，是**安全边界**（2026-11-07 真实事故）。
      // 记忆正文是用户写的 Markdown，不是提示词模板。宿主默认会对每个 context 做
      // `{{变量}}` 解析：正文里只要出现过一双大括号（`{{ }}`、`{{foo_bar}}`、`{{#if x}}`
      // 都算），解析就在**模型还没开跑**时抛错，整轮对话直接失败，报错还是
      // `malformed prompt variable reference … in context "sage-mem:recall"` ——
      // 用户既不知道自己写了什么触发它，也改不动插件。关掉解析是这个问题的唯一解，
      // 而正文本来就该逐字呈现（段落命中、行号、引用纪律全靠字面文本）。
      return {
        ...assembled,
        contexts: [...(assembled.contexts ?? []), {
          name: 'sage-mem:recall',
          order: 1000,
          text: recallText,
          interpolate: false,
        }],
      }
    } catch (err) {
      // 这是整条注入链的外壳。裸吞的代价就是 :174-193 记的那个坑：权限错、编码坏、
      // frontmatter 正则哪天不匹配，表现都是「插件在、但记忆不再注入」，日志一字没有。
      // 现在只降级（返回未注入的 assembly），但一定留痕。
      warnLog(ctx, `recall injection failed: ${err?.message ?? err}`, sessionId)
      return assembled
```

</details>

#### 缺口

- 真实模型如何采信以及时延未测
  **影响**：无法保证正确知识自动写入任务
  **进一步探讨**：用虚构材料比较相关、无关和历史规则冲突下的结果

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 写入守卫、可选外部访问与拉取分别保护什么？

**研究主题**：功能与机制、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

写入守卫由宿主支持的工具事件触发；外部编辑和插件自己写入需要另查 expected 版本。独立镜像按当前开关起停，可启动读侧服务，阅读设置失败按关闭，所以只有保留明确配置和输出范围才可视为本地试用。新版拉取默认预演不会写主库；应用时先按清单取得正文，核其摘要。有覆盖时先写备份并用原版本条件拒绝并发改写，拒绝后可转成冲突而非覆盖；两个方向都变动的文件可保留两份，只有真正入主库的条目更新基线。同批按文件处理，不能用某个成功项推断整批效果；源文件更新、备份、冲突和基线都是不同状态。

#### 证据与依据

**依据 1 · 源码核查**：[lib/assembly/write-gate-mount.js:2-16](https://github.com/gezi-wen/sage-mem/blob/a068c41152af1f0b189577b891fdf22a5e52e746/lib/assembly/write-gate-mount.js#L2-L16)

作者说明工具事件范围，不含插件直写。

<details>
<summary>查看原文（15行）</summary>

```text
 * 写入门（版本守卫）的挂载（1.2.0 从构造函数原样搬出）。
 *
 * 实测（`scripts/events-probe.mjs`，本机 headless，2026-10-15）：这两个事件**只对
 * 「工具发起」的写入**触发 —— 模型调内置 `write` / `edit` 打到记忆文件时会走这里；
 * 而**插件自己**调 `ctx.fs.writeText` 时一次都不发（实测 0 次），那条路由调用方自己传
 * `expected`（见 `lib/autodream/tools.js` 的 `writeMemoryText`）。
 * 监听器**不需要声明 inject** 也能收到，所以这里不挂子 fiber。
 *
 * 它买到的东西：**模型的 `write` 没法在一个记忆文件被改过之后静默覆盖它** ——
 * 守卫过不了，宿主会以 `FS_STALE_VERSION` 明确拒绝（实测确实会被拒）。
 * 这属于「把静默的坏结果变成显式的失败」，不是「阻止写入」：这个事件**没有拒绝动作**，
 * 我们也不发明一个（见 write-gate.js 的头注释）。
 *
 * 单槽纪律：返回 `undefined` 才是「不管」。目录外**必须**返回 undefined，否则会占掉槽位、
 * 影响整块盘的写入（write-gate.js 的 `outside_memory` 判在 `caller_wins` 之前正是为此）。
```

</details>

**依据 2 · 源码核查**：[lib/assembly/write-gate-mount.js:69-83](https://github.com/gezi-wen/sage-mem/blob/a068c41152af1f0b189577b891fdf22a5e52e746/lib/assembly/write-gate-mount.js#L69-L83)

实际版本不可知时不替调用方判断。

<details>
<summary>查看原文（15行）</summary>

```text
      const gateEvent = (decide) => async (target, actor, next) => {
        try {
          const memoryPath = memoryPathOf(target?.displayPath, memoryDir)
          if (!memoryPath.ok) return typeof next === 'function' ? next() : undefined
          const caller = typeof next === 'function' ? await next() : undefined
          const probed = await probeTarget(target)
          if (!probed.known) return caller
          const chosen = decide({
            memoryPath,
            exists: probed.exists,
            version: probed.version,
            caller,
          })
          // 我们给出决定就用我们的；决定不了（undefined）就把 `caller` 原样交回去，不吞。
          return chosen === undefined ? caller : chosen
```

</details>

**依据 3 · 源码核查**：[lib/assembly/mirror-mount.js:136-159](https://github.com/gezi-wen/sage-mem/blob/a068c41152af1f0b189577b891fdf22a5e52e746/lib/assembly/mirror-mount.js#L136-L159)

外部访问运行时起停且可导出。

<details>
<summary>查看原文（24行）</summary>

```text
  async function refresh() {
    if (disposed) return status()
    let next
    try {
      next = (await readExternal()).external
    } catch (err) {
      warnLog(ctx, `外部访问：读设置失败，按「关闭」处理（${err?.message ?? err}）`)
      next = null
    }
    external = next ?? { ...(external ?? {}), enabled: 0 }
    if (!external.enabled) {
      stopTimers()
      if (mcp.status().listening) await mcp.stop()
      mcpPort = -1
      return status()
    }
    startWatcher()
    startPoll()
    if (mcpPort !== external.port || !mcp.status().listening) {
      await mcp.stop()
      const started = await mcp.start(external.port)
      mcpPort = started.listening ? started.port : -1
    }
    await runOnce()
```

</details>

**依据 4 · 源码核查**：[lib/sync/pull.js:130-145](https://github.com/gezi-wen/sage-mem/blob/a068c41152af1f0b189577b891fdf22a5e52e746/lib/sync/pull.js#L130-L145)

默认预演不是主库写入。

<details>
<summary>查看原文（16行）</summary>

```text
  // ── ③ 预演：到此为止，一个字节都不读也不写 ──
  if (!apply) {
    return { ...base, report: renderPullReport({
      plan, host, remotePath, at, apply: false, hasBase: check.hasBase,
      skippedRemote: check.skippedRemote, skippedLocal: check.skippedLocal,
    }) }
  }

  if (typeof writeMemory !== 'function') {
    return { ...base, ok: false, code: 'unsupported', error: '错误：unsupported — 拉取需要写入通道，但这次装配没给（内部错误）' }
  }
  if (todo.length === 0) {
    return { ...base, report: renderPullReport({
      plan, host, remotePath, at, apply: true, hasBase: check.hasBase,
      skippedRemote: check.skippedRemote, skippedLocal: check.skippedLocal,
    }) }
```

</details>

**依据 5 · 源码核查**：[lib/sync/pull.js:209-245](https://github.com/gezi-wen/sage-mem/blob/a068c41152af1f0b189577b891fdf22a5e52e746/lib/sync/pull.js#L209-L245)

摘要不一致拒绝，索引失败不代表主文件没写入。

<details>
<summary>查看原文（37行）</summary>

```text
  for (const item of todo) {
    const got = contents?.get?.(item.name)
    if (!got || !got.ok) {
      results.push({
        name: item.name,
        status: 'failed',
        code: got?.code ?? 'io_error',
        error: got?.error ?? '没有拿到远端正文',
      })
      continue
    }
    // 清单里的 sha 是「拉之前」的事实；正文是「拉之后」的事实。两者不等说明远端在动，
    // 或者传输改了字节 —— 宁可不写，也不把一份没验过的内容放进主库。
    if (got.sha256 !== item.remote) {
      results.push({
        name: item.name,
        status: 'failed',
        code: 'stale_remote',
        error: `远端正文与清单不符（清单 ${String(item.remote).slice(0, 12)}…，实得 ${got.sha256.slice(0, 12)}…），未写入`,
      })
      continue
    }

    if (item.action === 'import') {
      const res = await writeMemory(item.name, got.text, { create: true })
      if (!res?.ok) {
        results.push({ name: item.name, status: 'failed', code: res?.code ?? 'io_error', error: res?.error ?? '写入被拒绝' })
        continue
      }
      results.push({ name: item.name, status: 'imported' })
      done.push({ name: item.name, sha: item.remote })
      // 索引失败不影响主文件已经落盘这件事（与 intake/merge 同口径）。
      try {
        await ensureIndex(memoryDir, item.name)
      } catch {
        // 索引是可选件：写不进去只意味着这一条暂时不在清单里，正文已经在了。
      }
```

</details>

**依据 6 · 源码核查**：[lib/sync/pull.js:249-276](https://github.com/gezi-wen/sage-mem/blob/a068c41152af1f0b189577b891fdf22a5e52e746/lib/sync/pull.js#L249-L276)

备份和 expectedRevision。

<details>
<summary>查看原文（28行）</summary>

```text
    if (item.action === 'overwrite') {
      let oldText
      try {
        oldText = await readLocal(item.name)
      } catch (err) {
        results.push({ name: item.name, status: 'failed', code: 'io_error', error: `读不到本地原件（${err?.code ?? err?.message ?? err}），未覆盖` })
        continue
      }
      try {
        await mkdir(backupDir, { recursive: true })
        await writeAtomic(join(backupDir, item.name), oldText)
      } catch (err) {
        results.push({ name: item.name, status: 'failed', code: 'io_error', error: `备份失败（${err?.code ?? err?.message ?? err}），未覆盖` })
        continue
      }
      // `expectedRevision` 用的是**检查那一刻**的本地 sha；盘上已经变了就拒绝覆盖。
      const res = await writeMemory(item.name, got.text, { expectedRevision: item.local })
      if (res?.ok) {
        results.push({ name: item.name, status: 'overwritten' })
        done.push({ name: item.name, sha: item.remote })
        continue
      }
      if (res?.code === 'stale_revision' || res?.code === 'already_exists') {
        // 报告之后、写入之前本地被改过（或文件被删/被建）：这正是「两侧都动过」，
        // 于是把它降级成冲突处理 —— 两份都留，谁赢由人定。
        let currentText = ''
        try {
          currentText = await readLocal(item.name)
```

</details>

**依据 7 · 源码核查**：[lib/sync/pull.js:306-328](https://github.com/gezi-wen/sage-mem/blob/a068c41152af1f0b189577b891fdf22a5e52e746/lib/sync/pull.js#L306-L328)

冲突保留及基线只推进已落项。

<details>
<summary>查看原文（23行）</summary>

```text
      const kept = await keepBoth({
        name: item.name,
        className: item.class,
        remoteText: got.text,
        localText,
        expectSha: item.local,
        actualSha: item.remote,
      })
      results.push(kept.ok
        ? { name: item.name, status: 'conflict', conflictId: kept.id }
        : { name: item.name, status: 'failed', code: kept.code, error: kept.error })
    }
  }

  // ── ⑤ 基线：只推进真正落进主库的那些 ──
  let baseUpdated = false
  if (done.length > 0) {
    const stored = await readBaseFn(stateRoot)
    const reusable = stored && (!stored.host || stored.host === host) && (!stored.remotePath || stored.remotePath === remotePath)
    const files = new Map(reusable ? stored.files : [])
    for (const d of done) files.set(d.name, d.sha)
    await writeBaseFn(stateRoot, { files, host, remotePath, at })
    baseUpdated = true
```

</details>

#### 缺口

- 未复验跨机拉取或并行编辑的数据保持情况
  **影响**：不能将预演、主库和索引状态合称同步成功
  **进一步探讨**：在两个隔离假资料目录逐态核对预演、冲突和主库哈希

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么范围的试用还能保持资料控制？

**研究主题**：效果与总成本、采用判断

#### 完整回答

采用限定一个专门测试的本地 DSH 配置，只写虚构且不含内部信息的记录。启用前明确关闭自动整理与外部镜像，不设置远端拉取。即使只用本地文件，一旦拼入提示仍可能进入所选模型服务，所以会话的模型端点也要符合数据目的地授权。先核对新旧规则、无关问题和提示预算；错误召回、出站服务状态不明确时停用插件，使用可读项目笔记恢复。首次要准备隔离配置和模拟记录，持续需要查过期、冲突及预算，失败恢复要保留源文件，当前没有价格或工时的实测。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:78-98](https://github.com/gezi-wen/sage-mem/blob/a068c41152af1f0b189577b891fdf22a5e52e746/lib/index.js#L78-L98)

召回与镜像是独立路径。

<details>
<summary>查看原文（21行）</summary>

```text
    const tools = mountMemoryTools(ctx, { memory: this })
    mountObserve(ctx, MEMORY_DIR)
    // ⚠️ 写入门必须在 apply 里**同步**注册（见 lib/assembly/write-gate-mount.js 头注的「注册窗口」）。
    mountWriteGate(ctx, MEMORY_DIR)

    // 2.17.0：压缩前提醒（实验性，默认关；关着时每步只是一次开关读取）。
    mountPreCompact(ctx, { memoryDir: MEMORY_DIR })

    // 2.25.0：外部访问读侧（白名单导出 + 只读 MCP）。默认关，关着时一行都不跑。
    // `readExternal` 给的是**现读**设置（不进 restartRequired）：开关改完立刻起停。
    this.mirror = mountMirror(ctx, { memoryDir: MEMORY_DIR, stateRoot: STATE_ROOT, readExternal: readExternalSettings })
    this.mirror.refresh().catch(() => {})
    if (typeof ctx.effect === 'function') ctx.effect(() => () => this.mirror.dispose())

    // 会话级注入状态：一处持有、一处提交（见 lib/recall/state.js 的头注）。
    const injectState = createSessionInjectState()

    // 按问题检索注入：system-prompt/assemble 是异步 waterfall，监听器可 await。
    // 编排骨架在 lib/recall/injector.js，选材 / 渲染 / 预算三段是纯函数；行为由
    // test/recall-golden-test.mjs 的 11 个场景逐字节守着。
    ctx.on('system-prompt/assemble', createRecallInjector({ ctx, state: injectState, tools }))
```

</details>

**依据 2 · 源码核查**：[lib/assembly/mirror-mount.js:136-159](https://github.com/gezi-wen/sage-mem/blob/a068c41152af1f0b189577b891fdf22a5e52e746/lib/assembly/mirror-mount.js#L136-L159)

外部访问设置控制服务生命周期。

<details>
<summary>查看原文（24行）</summary>

```text
  async function refresh() {
    if (disposed) return status()
    let next
    try {
      next = (await readExternal()).external
    } catch (err) {
      warnLog(ctx, `外部访问：读设置失败，按「关闭」处理（${err?.message ?? err}）`)
      next = null
    }
    external = next ?? { ...(external ?? {}), enabled: 0 }
    if (!external.enabled) {
      stopTimers()
      if (mcp.status().listening) await mcp.stop()
      mcpPort = -1
      return status()
    }
    startWatcher()
    startPoll()
    if (mcpPort !== external.port || !mcp.status().listening) {
      await mcp.stop()
      const started = await mcp.start(external.port)
      mcpPort = started.listening ? started.port : -1
    }
    await runOnce()
```

</details>

**依据 3 · 源码核查**：[lib/recall/injector.js:360-374](https://github.com/gezi-wen/sage-mem/blob/a068c41152af1f0b189577b891fdf22a5e52e746/lib/recall/injector.js#L360-L374)

注入进入实际提示。

<details>
<summary>查看原文（15行）</summary>

```text
      return {
        ...assembled,
        contexts: [...(assembled.contexts ?? []), {
          name: 'sage-mem:recall',
          order: 1000,
          text: recallText,
          interpolate: false,
        }],
      }
    } catch (err) {
      // 这是整条注入链的外壳。裸吞的代价就是 :174-193 记的那个坑：权限错、编码坏、
      // frontmatter 正则哪天不匹配，表现都是「插件在、但记忆不再注入」，日志一字没有。
      // 现在只降级（返回未注入的 assembly），但一定留痕。
      warnLog(ctx, `recall injection failed: ${err?.message ?? err}`, sessionId)
      return assembled
```

</details>

**依据 4 · 源码核查**：[CHANGELOG.md:18-34](https://github.com/gezi-wen/sage-mem/blob/a068c41152af1f0b189577b891fdf22a5e52e746/CHANGELOG.md#L18-L34)

作者说明有远端配置后才用预演和主动写入。

<details>
<summary>查看原文（17行）</summary>

```text
- **新工具 `memory_sync_pull`**（默认**预演**）：把远端记忆目录里「一侧动过、另一侧没动」的文件搬进本机主库。
  - 远端新增 → 新建，并补一行索引；
  - 仅远端改 → **先备份本地原件**再覆盖，写入带 `expectedRevision`；
  - 两侧都动过 → **主库一个字节都不改**，两份正文进一条冲突记录（`kind: external_change`），远端原件另存 `<状态根>/sync/incoming/<时间戳>/`；
  - 其余（本地新增 / 远端删除 / 本地删除 / 数据不一致）只报告 —— **永不删除任何文件**；
  - 不传 `apply: true` 时**不拉正文、不写盘、不动基线**。
- **`memory_sync_check` 的 ssh 默认超时 20 → 30 秒**（`DEFAULT_TIMEOUT_MS`，两个工具共用）：经 Tailscale 到自建主机实测单次握手 5–20 秒，20 秒的上限在连续调用时会真的撞上，而它撞上时报的是「连不上远端」，读起来像主机挂了。
- **`~` 开头的远端目录现在真的能用**：2.27.0 生成的命令是 `cd '~/mem'`，而 `~` **不会**在单引号里被 shell 展开 —— 真机上直接「没有那个文件或目录」。现在开头的 `~` 换成留在引号外的 `$HOME`；`~user/...` 形式明确拒绝（展开规则依赖远端账户表，猜错就是默默读错目录）。
- **拉取会刷新被搬文件的 mtime**：落盘后 mtime = 现在。这会短暂影响「陈旧记忆」类判据（这些文件刚从另一台机器过来，算新鲜是合理的）。
- **单次最多搬 50 个文件**：本地库基本为空时远端全量都会被判「远端新增」，一次搬上百个等同于整库首次搬迁 —— 那种事该用 `scp -r` 明确做一次。撞上限报 `too_many`，一个都不搬。

### 不变

- 记忆文件格式、frontmatter、索引格式、归档布局、注入链、检索与嵌入预算全部不变。
- `memory_search` / `read_memory` / `trim_memory` / `memory_submit` / `memory_sync_check` 的行为不变（只有超时数值变了）。
- 面板与客户端产物**一个字节都没改**（本版不做 UI）。
- 默认全休眠：没配 `sync.host` / `sync.remotePath` 时两个 sync 工具都只回明确的 `no_host` / `no_remote_path`。
```

</details>

#### 缺口

- 本版回退出站和实际 token 未核对
  **影响**：不能认为没有自动整理就没有出站或成本
  **进一步探讨**：在允许的模型与虚构数据下统计注入量并核对关闭

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 将来源与本次代次绑定的短回执能否减少过期规则误用？

**研究主题**：新假设与验证

#### 完整回答

可把当前有效性、文件修订号、被冲突挡下与实际注入标记关联展示。现有调试能解释部分过滤，尚不能让模型使用者从回答直接确认依据。用相同组相关、无关与过期虚构资料比较当前调试和小型回执的误认及复核时间。若回执让完整查询或记忆流到额外系统、错误绑定当前修订，或徒增核对负担，就应否定。

#### 证据与依据

**依据 1 · 源码核查**：[lib/recall/injector.js:274-303](https://github.com/gezi-wen/sage-mem/blob/a068c41152af1f0b189577b891fdf22a5e52e746/lib/recall/injector.js#L274-L303)

现有调试项所含预算、相似条目和有效性限制。

<details>
<summary>查看原文（30行）</summary>

```text
      // 口径（面板上照此措辞，别让人误读）：
      //   - `chars` = **这一步**真进正文的字节（不含状态卡、不含历史累计）；
      //   - `sessionChars` = 本代累计正文字节（预算账）；
      //   - `cardChars` = 这一步发出去的状态卡字节（没发就是 0）；
      //   - `deduped` = 同题同命中集刚注过，这一步没重复追加 —— 面板上要解释成
      //     「不是坏了，是去重生效」，否则每轮多步里大部分账看着都是空的；
      //   - `validitySuppressed`（2.0.1）= 被 2.0.0 的有效性规则挡在正文外的条目，
      //     带 `reason`（expired_source / conflict_pending）与 `label`；矛盾还带
      //     `conflictId`，便于去「冲突」页签定位。**这不是检索失败**，是规则生效。
      const debugOn = debugEnabled()
      const makeDebug = debugOn
        ? (outcome) => ({
            at: nowMs,
            sessionId,
            query: typeof text === 'string' ? text.slice(0, 160) : '',
            outcome,
            deduped,
            baseline: baselineTaken,
            scanned: files.length,
            hits: relevant.length,
            scores: relevant.map(f => ({ file: f.file, score: Number(f.score.toFixed(4)) })),
            body: dedupeByFile(bodyRanked).slice(0, 5).map(h => ({ file: h.file, score: Number((h.score ?? 0).toFixed(4)) })),
            picked: picked.map(f => f.file),
            injected: injectedFiles,
            chars: Math.max(0, contentBytes - st.contentBytes),
            sessionChars: contentBytes,
            cardChars: cardPart ? Buffer.byteLength(cardPart, 'utf8') : 0,
            skippedByBudget: skippedForBudget,
            validitySuppressed: validitySuppressedItems(delivered.delivery.items, conflictIdByFile),
            card: cardPart ? 'sent' : (status.cardText ? 'deduped-or-over-budget' : 'none'),
```

</details>

**依据 2 · 源码核查**：[lib/sync/pull.js:320-328](https://github.com/gezi-wen/sage-mem/blob/a068c41152af1f0b189577b891fdf22a5e52e746/lib/sync/pull.js#L320-L328)

拉取基线只推进已落盘记录，提供可独立比较的状态。

```text
  // ── ⑤ 基线：只推进真正落进主库的那些 ──
  let baseUpdated = false
  if (done.length > 0) {
    const stored = await readBaseFn(stateRoot)
    const reusable = stored && (!stored.host || stored.host === host) && (!stored.remotePath || stored.remotePath === remotePath)
    const files = new Map(reusable ? stored.files : [])
    for (const d of done) files.set(d.name, d.sha)
    await writeBaseFn(stateRoot, { files, host, remotePath, at })
    baseUpdated = true
```

#### 缺口

- 谁会使用回执及效果未知
  **影响**：现版不能计入该设计价值
  **进一步探讨**：以修订变化前后的一组会话判断准确性

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
