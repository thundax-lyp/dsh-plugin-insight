# Thinking Guard

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[c27d125](https://github.com/walksls/dsh-degeneration-kit/tree/c27d1254a81058bc2a70ed76bfc501f7bf50f0f4/thinking-guard)

<!-- BEGIN META -->
[![GitHub ★ 28](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=28&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/walksls/dsh-degeneration-kit) [![npm 30d 5,151](https://img.shields.io/static/v1?label=npm+30d&message=5%2C151&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-thinking-guard) [![最新发布 2026-11-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-thinking-guard)
<!-- END META -->

> **功能**：DSH pre-step 钩子扫会话尾部，对重复片段启发式分级，支持诊断与有限的折叠动作。

> **亮点**：使用者从人工盯长任务，改为在合成会话用 dryRun 查看明确重复片段和正常列表的差异。[Q01](#research-q01)

> **主要限制**：它有 dryRun、含工具步骤策略、每轮折叠上限和允许继续执行的异常回退。[Q02](#research-q02)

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
  - [Q01 · 能否在正常任务之外复核对重复片段的判定？](#detail-section-11)
  - [Q02 · 哪些情况下 guard 不应写入下一步上下文？](#detail-section-12)
  - [Q03 · 如何判断诊断值得长期启用？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：重复看护长上下文任务的 DSH 使用者试图发现相似思考片段带来的额外时延。

原先人工暂停并核对公开输出和任务进度，必要时退出并开启新会话。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 事件监听 | 识别可疑重复与干跑 | 依赖 agents、可用会话及受控日志 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| 目标版本 DSH 与插件入口 | 是 | DSH pre-step 钩子扫会话尾部，对重复片段启发式分级，支持诊断与有限的折叠动作。 | 用原路径 |
| 隔离测试资料 | 验证需要 | 约束观察与变更范围 | 保持观察结论为待证 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 确定基准 | 原先人工暂停并核对公开输出和任务进度，必要时退出并开启新会话。 | 确认原状态 |
| 检查代表路径 | 长任务维护者可先用合成样本做干跑。 | 干跑分支只诊断并继续扫描。 |
| 对照和恢复 | 用中性样本对照诊断和普通 Host 事件，量化时间与误报。 | 无法证明诊断可降低费用，生产写入需要更多依据。 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 隔离 Host 和三类样本 | 确认诊断日志设置 | 无计时 |
| 持续 | 日志容量与每步扫描 | 定期核误报 | 成本未测 |
| 恢复 | 禁用诊断及人工复核 | 处理已有会话 | 耗时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 现有能力 | 使用者从人工盯长任务，改为在合成会话用 dryRun 查看明确重复片段和正常列表的差异。 | 无法证明诊断可降低费用，生产写入需要更多依据。 |
| 假设目标 | 未验证假设：能用少量诊断日志更快发现重复空转。 | 缺误判数、日志增长和每步耗时测量。 |

> **思考**：它有 dryRun、含工具步骤策略、每轮折叠上限和允许继续执行的异常回退。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：使用者从人工盯长任务，改为在合成会话用 dryRun 查看明确重复片段和正常列表的差异。[Q01](#research-q01)

工具调用相关的可选跳过机制。 它有 dryRun、含工具步骤策略、每轮折叠上限和允许继续执行的异常回退。

<a id="detail-section-5"></a>

### 1.4 主要限制

它有 dryRun、含工具步骤策略、每轮折叠上限和允许继续执行的异常回退。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

长任务维护者可先用合成样本做干跑。相比人工看重复，它能给出按步诊断。出现误判或无日志时关闭插件并用原界面复核。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已确认固定源码中的接线、处理条件和范围，实际运行及采用效果未验证。

- 已检查：作者 README、包清单、源码路径 thinking-guard/cordis.patch.yml、thinking-guard/lib/thinking-guard.mjs 及固定范围 inventory；组件：thinking-guard。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 thinking-guard 子目录，未执行模型与会话，采用仅限干跑样本。
- 下一步：用中性样本对照诊断和普通 Host 事件，量化时间与误报。

**分析版本**

- **仓库**：[walksls/dsh-degeneration-kit](https://github.com/walksls/dsh-degeneration-kit)
- **版本号**：0.1.0（[固定提交 c27d125](https://github.com/walksls/dsh-degeneration-kit/tree/c27d1254a81058bc2a70ed76bfc501f7bf50f0f4)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

未验证假设：能用少量诊断日志更快发现重复空转。[Q03](#research-q03)

用中性样本对照诊断和普通 Host 事件，量化时间与误报。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 3 | 1079 | 578 | 459 | — |
| .md | source | 2 | 263 | — | — | 3842 |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-07），可前往 [GitHub Issues](https://github.com/walksls/dsh-degeneration-kit/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：长任务出现重复推理时，能否用可控诊断分辨退化和正常文本片段？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 能否在正常任务之外复核对重复片段的判定？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

使用者从人工盯长任务，改为在合成会话用 dryRun 查看明确重复片段和正常列表的差异。钩子在宿主 pre-step 扫尾部，再进入原 handler 链。合格结果是重复样本诊断命中、正常样本无折叠、任务内容保持不变；这组结论尚未实跑。

#### 证据与依据

**依据 1 · 源码核查**：[thinking-guard/cordis.patch.yml:1-7](https://github.com/walksls/dsh-degeneration-kit/blob/c27d1254a81058bc2a70ed76bfc501f7bf50f0f4/thinking-guard/cordis.patch.yml#L1-L7)

组件插入 DSH 并声明 agents。

```text
- insert:
    - id: thinking-guard
      name: dsh-thinking-guard
      # 需要 agents 服务就绪（钩子里要读 agent.session）
      inject: [ agents ]
      config:
        enabled: true
```

**依据 2 · 源码核查**：[thinking-guard/lib/thinking-guard.mjs:560-582](https://github.com/walksls/dsh-degeneration-kit/blob/c27d1254a81058bc2a70ed76bfc501f7bf50f0f4/thinking-guard/lib/thinking-guard.mjs#L560-L582)

pre-step 中介捕捉失败并继续 Host 链。

<details>
<summary>查看原文（23行）</summary>

```text
  /** session -> { seen:Set<seq>, folds:number, chars:number } */
  const state = new WeakMap()
  /** session -> 本"轮"已折次数（issue #2(d) 的限流计数） */
  const turnFoldCount = new WeakMap()
  /** 本轮已跳过/被限流的统计，供一条汇总 warn 用 */
  const skipTally = { skipped: 0, throttled: 0, lastDetail: '' }

  // ⚠️ 必须走中间件形状：每条 return 路径都要 next()（漏调会让全机会话哑火）。
  // ⚠️ 不能挂 `session/event`：Session.append 拒绝在别的 append 正在发布时重入。
  ctx.on('agent/pre-step', async ({ agent, turn, step, signal }, next) => {
    try {
      const session = agent?.session
      if (session !== undefined && !signal?.aborted && (cfg.includeSubagents || !isSubagent(agent))) {
        // 热覆盖层每个 pre-step 看一眼 mtime（issue #2(b)：改了配置不用重启）。
        applyOverride()
        sweep(ctx, session, cfg, state, skipTally, turnFoldCount)
      }
    } catch (error) {
      dbg(`sweep 失败：${String(error)}`)
      ctx.logger?.warn?.(`[${name}] 扫描失败（已忽略，不影响本步）：${String(error)}`)
    }
    return next()
  })
```

</details>

**依据 3 · 源码核查**：[thinking-guard/lib/thinking-guard.mjs:366-379](https://github.com/walksls/dsh-degeneration-kit/blob/c27d1254a81058bc2a70ed76bfc501f7bf50f0f4/thinking-guard/lib/thinking-guard.mjs#L366-L379)

干跑分支只诊断并继续扫描。

<details>
<summary>查看原文（14行）</summary>

```text
    if (cfg.dryRun) {
      s.seen.add(seq)
      dbg(`DRY-RUN 命中 seq ${seq}：${chars} 字符 span=${plan.span.length} 节点 ${detail}`)
      continue
    }
    // 🆕 issue #2(d)：**折叠通知限流**。
    //
    // 用户实测：一秒内注入 53 条，全是 `role: "user"` + 同构文本。
    // 这不是"多了几条提示"，而是**往上下文里灌了 53 个复读样本** —— 插件本来是治复读的，
    // 结果自己造了一座复读训练场（用户质疑的闭环很可能就有这一环）。
    //
    // 为什么是"限流"而不是"合并成一条"：
    //   合并需要一次 `replace` 覆盖"上一条说明 + 本条 span"，而两者之间**夹着正常消息**，
    //   区间替换会把正常内容一起折掉；拆成两次替换则每条仍各留一条说明，等于没合并。
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 哪些情况下 guard 不应写入下一步上下文？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

它有 dryRun、含工具步骤策略、每轮折叠上限和允许继续执行的异常回退。启发式存在把正常列举误当重复的可能；实际折叠进入会话前后必须驻留在隔离样本，并确保诊断日志只含可保留数据。默认 dryRun 未指定路径会选默认日志。

#### 证据与依据

**依据 1 · 源码核查**：[thinking-guard/lib/thinking-guard.mjs:343-353](https://github.com/walksls/dsh-degeneration-kit/blob/c27d1254a81058bc2a70ed76bfc501f7bf50f0f4/thinking-guard/lib/thinking-guard.mjs#L343-L353)

工具调用相关的可选跳过机制。

<details>
<summary>查看原文（11行）</summary>

```text
    const chars = folding.reduce((sum, hit) => sum + hit.chars, 0)
    const detail = folding.map((hit) => `#${hit.index}${hit.via === 'rotation' ? '[轮换]' : hit.via === 'run' ? '[连续]' : ''}「${hit.unit.slice(0, 12)}」×${hit.count}/${Math.round(hit.share * 100)}%`).join(' ')

    const step = describeStep(session, message)
    if (step.calls.length > 0 && !cfg.foldToolSteps) {
      s.seen.add(seq)
      const why = `命中但跳过 seq ${seq}（含工具调用，foldToolSteps=false）：${detail}`
      dbg(why)
      // 🆕 issue #2(b)：**必须让用户看见**。原来这条只走 dbg()，而 dbg 没配 debugFile 就
      //    一个字都不写 —— 用户改了配置后既没生效、日志里又毫无痕迹，只能猜。
      skipTally.skipped += 1
```

</details>

**依据 2 · 源码核查**：[thinking-guard/lib/thinking-guard.mjs:366-390](https://github.com/walksls/dsh-degeneration-kit/blob/c27d1254a81058bc2a70ed76bfc501f7bf50f0f4/thinking-guard/lib/thinking-guard.mjs#L366-L390)

干跑和本轮折叠限制。

<details>
<summary>查看原文（25行）</summary>

```text
    if (cfg.dryRun) {
      s.seen.add(seq)
      dbg(`DRY-RUN 命中 seq ${seq}：${chars} 字符 span=${plan.span.length} 节点 ${detail}`)
      continue
    }
    // 🆕 issue #2(d)：**折叠通知限流**。
    //
    // 用户实测：一秒内注入 53 条，全是 `role: "user"` + 同构文本。
    // 这不是"多了几条提示"，而是**往上下文里灌了 53 个复读样本** —— 插件本来是治复读的，
    // 结果自己造了一座复读训练场（用户质疑的闭环很可能就有这一环）。
    //
    // 为什么是"限流"而不是"合并成一条"：
    //   合并需要一次 `replace` 覆盖"上一条说明 + 本条 span"，而两者之间**夹着正常消息**，
    //   区间替换会把正常内容一起折掉；拆成两次替换则每条仍各留一条说明，等于没合并。
    //   测试过 `sourceEventSeqs` 跨节点组合也不被 `assertSourceEventReferences` 接受。
    //   ⇒ 采任务单给的另一个选项：**每轮最多折 N 次**（`maxFoldsPerTurn`，默认 3）。
    //   超出后**保留原文不折**（不是偷偷丢掉）—— 宁可在这一轮里留着，也不灌 50 条同构提示。
    const folded = turnFoldCount.get(session) ?? 0
    if (cfg.maxFoldsPerTurn > 0 && folded >= cfg.maxFoldsPerTurn) {
      s.seen.add(seq)
      skipTally.throttled = (skipTally.throttled ?? 0) + 1
      dbg(`命中但本轮已达折叠上限 seq ${seq}（${folded}/${cfg.maxFoldsPerTurn}）：${detail}`)
      continue
    }
    const note = step.calls.length === 0
```

</details>

**依据 3 · 源码核查**：[thinking-guard/lib/thinking-guard.mjs:462-476](https://github.com/walksls/dsh-degeneration-kit/blob/c27d1254a81058bc2a70ed76bfc501f7bf50f0f4/thinking-guard/lib/thinking-guard.mjs#L462-L476)

未指定 dryRun 日志的路径回退。

<details>
<summary>查看原文（15行）</summary>

```text
export function apply(ctx, config = {}) {
  // 🆕 issue #1：`dryRun` 与 `debugFile` 解耦。
  //
  // 老坑（任务单原话）：`if (DEBUG_FILE === undefined) return` ⇒ 只开 `dryRun` 不配
  // `debugFile`，诊断**一个字都不写**，用户看到的就是"开了 dryRun 什么反应都没有"。
  // 处置：dryRun 打开而没指定 debugFile 时，**自动落到默认位置**并明说在哪。
  const DEFAULT_DEBUG_FILE = join(homedir(), '.dsh', 'thinking-guard.log')
  if (typeof config.debugFile === 'string' && config.debugFile.length > 0) {
    DEBUG_FILE = config.debugFile
  } else if (config.dryRun === true) {
    DEBUG_FILE = DEFAULT_DEBUG_FILE
    // 用 warn 而不是 info：这是"你要找的东西在哪"的信息，不该被日志级别吞掉。
    ctx.logger?.warn?.(`[thinking-guard] dryRun 已开但没配 debugFile，诊断自动写到 ${DEFAULT_DEBUG_FILE}`)
  }
  if (DEBUG_FILE !== undefined) setDebugFile(DEBUG_FILE)
```

</details>

**依据 4 · 源码核查**：[thinking-guard/lib/thinking-guard.mjs:569-582](https://github.com/walksls/dsh-degeneration-kit/blob/c27d1254a81058bc2a70ed76bfc501f7bf50f0f4/thinking-guard/lib/thinking-guard.mjs#L569-L582)

异常捕获仍交给原流程。

<details>
<summary>查看原文（14行）</summary>

```text
  ctx.on('agent/pre-step', async ({ agent, turn, step, signal }, next) => {
    try {
      const session = agent?.session
      if (session !== undefined && !signal?.aborted && (cfg.includeSubagents || !isSubagent(agent))) {
        // 热覆盖层每个 pre-step 看一眼 mtime（issue #2(b)：改了配置不用重启）。
        applyOverride()
        sweep(ctx, session, cfg, state, skipTally, turnFoldCount)
      }
    } catch (error) {
      dbg(`sweep 失败：${String(error)}`)
      ctx.logger?.warn?.(`[${name}] 扫描失败（已忽略，不影响本步）：${String(error)}`)
    }
    return next()
  })
```

</details>

#### 缺口

- 正常任务被误判的比例和文本写入影响未实测。
  **影响**：正式任务可能因错误折叠损失相关推理上下文，诊断也会增本地日志。
  **进一步探讨**：在隔离 profile 用短重复、正常列表与含工具步骤三组对照。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 如何判断诊断值得长期启用？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

未验证假设：能用少量诊断日志更快发现重复空转。首次隔离宿主并准备合成样本；持续维护阈值和日志，设备与会话规模增加后单步开销待测；失败先关闭诊断、回人工停看，再考虑启用写入前恢复策略。记录误报、漏报、单步时延，均未执行。

#### 证据与依据

**依据 1 · 源码核查**：[thinking-guard/lib/thinking-guard.mjs:560-582](https://github.com/walksls/dsh-degeneration-kit/blob/c27d1254a81058bc2a70ed76bfc501f7bf50f0f4/thinking-guard/lib/thinking-guard.mjs#L560-L582)

pre-step 中介捕捉失败并继续 Host 链。

<details>
<summary>查看原文（23行）</summary>

```text
  /** session -> { seen:Set<seq>, folds:number, chars:number } */
  const state = new WeakMap()
  /** session -> 本"轮"已折次数（issue #2(d) 的限流计数） */
  const turnFoldCount = new WeakMap()
  /** 本轮已跳过/被限流的统计，供一条汇总 warn 用 */
  const skipTally = { skipped: 0, throttled: 0, lastDetail: '' }

  // ⚠️ 必须走中间件形状：每条 return 路径都要 next()（漏调会让全机会话哑火）。
  // ⚠️ 不能挂 `session/event`：Session.append 拒绝在别的 append 正在发布时重入。
  ctx.on('agent/pre-step', async ({ agent, turn, step, signal }, next) => {
    try {
      const session = agent?.session
      if (session !== undefined && !signal?.aborted && (cfg.includeSubagents || !isSubagent(agent))) {
        // 热覆盖层每个 pre-step 看一眼 mtime（issue #2(b)：改了配置不用重启）。
        applyOverride()
        sweep(ctx, session, cfg, state, skipTally, turnFoldCount)
      }
    } catch (error) {
      dbg(`sweep 失败：${String(error)}`)
      ctx.logger?.warn?.(`[${name}] 扫描失败（已忽略，不影响本步）：${String(error)}`)
    }
    return next()
  })
```

</details>

**依据 2 · 源码核查**：[thinking-guard/lib/thinking-guard.mjs:366-379](https://github.com/walksls/dsh-degeneration-kit/blob/c27d1254a81058bc2a70ed76bfc501f7bf50f0f4/thinking-guard/lib/thinking-guard.mjs#L366-L379)

干跑分支只诊断并继续扫描。

<details>
<summary>查看原文（14行）</summary>

```text
    if (cfg.dryRun) {
      s.seen.add(seq)
      dbg(`DRY-RUN 命中 seq ${seq}：${chars} 字符 span=${plan.span.length} 节点 ${detail}`)
      continue
    }
    // 🆕 issue #2(d)：**折叠通知限流**。
    //
    // 用户实测：一秒内注入 53 条，全是 `role: "user"` + 同构文本。
    // 这不是"多了几条提示"，而是**往上下文里灌了 53 个复读样本** —— 插件本来是治复读的，
    // 结果自己造了一座复读训练场（用户质疑的闭环很可能就有这一环）。
    //
    // 为什么是"限流"而不是"合并成一条"：
    //   合并需要一次 `replace` 覆盖"上一条说明 + 本条 span"，而两者之间**夹着正常消息**，
    //   区间替换会把正常内容一起折掉；拆成两次替换则每条仍各留一条说明，等于没合并。
```

</details>

#### 缺口

- 缺误判数、日志增长和每步耗时测量。
  **影响**：无法证明诊断可降低费用，生产写入需要更多依据。
  **进一步探讨**：用中性样本对照诊断和普通 Host 事件，量化时间与误报。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
