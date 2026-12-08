# Agent Crop

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[57330c3](https://github.com/oriliz/agent-crop/tree/57330c355cfc3a8054d4ec7d84469e47ae8a5408)

<!-- BEGIN META -->
[![GitHub ★ 342](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=342&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/oriliz/agent-crop) [![npm 30d 2,603](https://img.shields.io/static/v1?label=npm+30d&message=2%2C603&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/agent-crop-dsh) [![最新发布 2026-11-18](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-18&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/agent-crop-dsh)
<!-- END META -->

> **功能**：在本地记录 DSH 会话的任务、用时和工具事件，提供提醒、复盘和改进台账。

> **亮点**：把 Agent 报告的变更证据与事件派生的前后值分开，并用样本、完整周与护栏表达判定范围。[Q01](#research-q01) [Q03](#research-q03)

> **主要限制**：插件会同步运行记录逻辑并在会话中注入提醒。本地日志也保存用户片段和工作区，缺失记录不代表没有发生。[Q02](#research-q02)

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
  - [Q01 · 怎样把一次工作、工具使用、等人确认和改进证据接到一个台账？](#detail-section-11)
  - [Q02 · 记录与提醒是否会改变会话、留下敏感内容，Python 失败时能知道什么？](#detail-section-12)
  - [Q03 · 如何理解台账里的改进与护栏，何时值得用它推进一次复盘？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：适合反复交付同类编码任务、希望检视 DSH 工具等待和流程变化的操作者。

从聊天时间戳和工具结果人工复盘，另行记录变更、指标和护栏。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 任务与等待测量 | 分辨工作的部分时间来源 | 依赖工作绑定和会话事件完整性 |
| 步骤提醒 | 在模型步骤提示回报或复盘 | 改变提示输入，需检查干扰 |
| 改进台账 | 保留证据、周样本和护栏 | 时间比较不能自动证明因果 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 宿主事件、工具与步骤钩子 | 是 | 采集与注入 | 端到端记录不完整 |
| Python 核心与本地目录 | 是 | 生成日志和统计 | 事件可能缺失 |
| 可复诊的非敏感任务 | 试用前提 | 控制泄露和口径 | 继续人工复盘 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户设立隔离项目 | 确认日志可检查 |
| 比较 | 核对已验收任务与改动记录 | 关注样本与护栏 |
| 退出 | 停止提示并检查目录 | 静默缺失或资料涉敏时回退 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 宿主和 Python 资源 | 检查落盘、提醒和样本 | 耗时未知 |
| 持续 | 同步子进程、日志及可能的模型上下文 | 维护工作归属和评审指标 | 额外延迟未测 |
| 失败恢复 | 人工查阅本地事件 | 核对漏报并恢复手工记录 | 异常覆盖未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 用时与事件线索 | 绑定工作和部分等待 | 真实数据完整率 |
| 变更复盘 | 按基线样本和护栏分档 | 真实交付效果与因果 |

> **思考**：插件会同步运行记录逻辑并在会话中注入提醒。本地日志也保存用户片段和工作区，缺失记录不代表没有发生。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把 Agent 报告的变更证据与事件派生的前后值分开，并用样本、完整周与护栏表达判定范围。[Q01](#research-q01) [Q03](#research-q03)

核查分开记录和分析。同步跨语言执行与吞掉部分落盘错误是测量本身的成本和可信性边界。

<a id="detail-section-5"></a>

### 1.4 主要限制

插件会同步运行记录逻辑并在会话中注入提醒。本地日志也保存用户片段和工作区，缺失记录不代表没有发生。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

只在隔离的无敏感工作试用，先确认记录的短文本、触发提醒和时间口径，不能用显示的时间替代成果验收。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持事件采集、入模提示与前后比较，未验证测量完整性、性能或改进因果。

- 已检查：作者 README、包清单、源码路径 package.json、dsh/cordis.patch.yml、dsh/lib/index.js、dsh/lib/client.js、core/probe_core.py、core/probe_core_cli.py 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：只看 DSH Host/核心日志、提醒和台账，不运行插件，也未验证其他宿主、费用或具体案例。
- 下一步：用一组低敏已验收任务对照启用前后，检查落盘片段、事件数量、延迟与真实合格交付。

**分析版本**

- **仓库**：[oriliz/agent-crop](https://github.com/oriliz/agent-crop)
- **版本号**：0.8.4（[固定提交 57330c3](https://github.com/oriliz/agent-crop/tree/57330c355cfc3a8054d4ec7d84469e47ae8a5408)）
- **版本日期**：2026-11-19（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

按任务难度和模型版本重算改进，可能比直接比较时间窗口更能识别混杂因素。[Q03](#research-q03)

用一组低敏已验收任务对照启用前后，检查落盘片段、事件数量、延迟与真实合格交付。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 28 | 4204 | — | — | 44573 |
| .js | source | 2 | 3374 | 3014 | 165 | — |
| .mjs | test | 2 | 678 | 573 | 15 | — |
| .md | test | 8 | 576 | — | — | 6251 |

</details>

**活跃度**

[![Issue 未关闭 9](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=9&color=737b86&logo=github)](https://github.com/oriliz/agent-crop/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 19](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=19&color=737b86&logo=github)](https://github.com/oriliz/agent-crop/issues?q=is%3Aissue+created%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z) [![近30天关闭 10](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=10&color=737b86&logo=github)](https://github.com/oriliz/agent-crop/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z)



统计日期：2026-12-08。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：对重复使用 DSH 编程助手的人，Agent Crop 的记录和台账能否区分耗时线索与已经验证的流程改进？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 怎样把一次工作、工具使用、等人确认和改进证据接到一个台账？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

面向反复用编码助手并发现任务中的等待、失败和工具切换难以回溯的人。手工看聊天时间戳和工具输出能定位个案，却难以将多个回合绑定为同一工作。插件按会话捕获用户消息、调用、结果及轮末，在可识别的等待工具上记录等待边界；工作归属还依赖 Agent 按约定报告。记录改进时提供指标、证据与主观解释，核心先校验字段，再追加改进事件，后续从事件推导数字。固定声称的台账只是数据与主张绑定，不能保证证据中提到的改进已发生，更不能把未记录的工作判为无耗时。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:41-57](https://github.com/oriliz/agent-crop/blob/57330c355cfc3a8054d4ec7d84469e47ae8a5408/README.md#L41-L57)

作者提出测量、归因与复盘流程。

<details>
<summary>查看原文（17行）</summary>

```text
## 从传统性能优化到 Agent 工作范式优化

后端做性能优化靠 Trace：一次请求一条，找到最贵的那一段，改完再用同一个指标测一遍。
这套东西在大厂跑了二十年，撑过双十一，也撑过每一次线上事故复盘。

职场里也有同一套结构，叫**复盘**：做了什么、时间花在哪、下次怎么改。

Agent Crop 只是把对象换成了「人和 AI 一起干活」：

![传统性能优化 vs Agent 工作范式优化：上半是一次请求的 span 瀑布，DB 查询最长；下半是一次工作的时间去向，等你回答最长](docs/assets/paradigm.jpg)

上图是一次请求的 span，下图是一次工作的时间去向。四步不变：测量、归因、优化、验证。

这里的「自进化」是一条**有数据与事实支撑的闭环**：
**测量 → 归因 → 改指令 / 技能 / 工具 → 再测量**。
每次复盘都落成一条可验证的小改动——改了什么、凭什么改、有没有用，`crop ledger` 用事件日志说话；
落点、依据和效果都摆在你面前，随时看得见、改得动、回得去。
```

</details>

**依据 2 · 源码核查**：[dsh/lib/index.js:953-1009](https://github.com/oriliz/agent-crop/blob/57330c355cfc3a8054d4ec7d84469e47ae8a5408/dsh/lib/index.js#L953-L1009)

按会话取用户消息和调用结果，条件化记录人等候事件。

<details>
<summary>查看原文（57行）</summary>

```text
  ctx.on('session/event', (session, event) => {
    try {
      const sid = String(session.id);
      const workspace = session.header?.cwd || process.cwd();
      const state = stateFor(sid);

      if (event.type === 'user/message') {
        const source = event.data?.source;
        if (source?.kind !== 'user') return;
        const text = textOf(event.data);
        state.blockStart = Date.now();
        state.reported = false;
        state.toolsUsed = false;
        state.bindNudged = false;
        state.lastEndAt = 0; // 用户又派活了，冷静期到此为止
        state.pending = [];
        callCore({ op: 'record_prompt', context: { sid, workspace }, text });
        return;
      }

      if (event.type === 'tool/call') {
        const callId = event.data?.callId;
        const name = event.data?.name;
        if (callId && name) {
          state.calls.set(String(callId), {
            name: String(name),
            target: toolTarget(name, event.data?.arguments),
          });
        }
        const askTools = String(setting(config.askHumanTools, '')).split(',').map((s) => s.trim()).filter(Boolean);
        if (name && askTools.includes(String(name))) {
          state.askStarted = Date.now();
          state.askTool = String(name);
        }
        return;
      }

      if (event.type === 'tool/result') {
        const callId = event.data?.message?.toolCallId;
        const call = callId ? state.calls.get(String(callId)) : null;
        const toolName = (call && call.name) || 'tool';
        const target = (call && call.target) || null;
        if (callId) state.calls.delete(String(callId));
        if (!LEDGER_TOOLS.has(toolName)) state.toolsUsed = true;
        if (state.askStarted) {
          callCore({
            op: 'record_human_wait',
            context: { sid, workspace },
            reason: state.askTool,
            started_at: state.askStarted,
            ended_at: Date.now(),
          });
          state.askStarted = null;
          state.askTool = null;
        }
        const isError = Boolean(event.data?.error || event.data?.message?.isError);
        callCore({ op: 'record_tool', context: { sid, workspace }, name: toolName, is_error: isError, target });
```

</details>

**依据 3 · 源码核查**：[dsh/lib/index.js:765-789](https://github.com/oriliz/agent-crop/blob/57330c355cfc3a8054d4ec7d84469e47ae8a5408/dsh/lib/index.js#L765-L789)

改进输入是指标、证据和主观理由，不由 Agent 决定分数。

<details>
<summary>查看原文（25行）</summary>

```text
  const adjustTool = {
    name: 'crop_adjust',
    description:
      '改进台账。action="record"：只交三样东西——选哪个指标、改动证据、以及你判断它会改善的**主观理由**；'
      + '数值（基线/当前/样本量）由台账从事件日志派生，不要自己填数字。'
      + 'action="ledger"：读每条改动的前后值、样本量、护栏与达成状态；判定是规则算的。',
    parameters: {
      type: 'object',
      additionalProperties: false,
      properties: {
        action: { type: 'string', enum: ['record', 'ledger'] },
        metric: {
          type: 'string',
          enum: ['work_minutes', 'reminder_per_turn', 'report_latency_min', 'unowned_tool_share'],
          description: 'record 必填：指标由系统派生；要加新指标先在 core 写口径',
        },
        evidence: { type: 'string', description: 'record 必填：commit / PR / 文件 / 命令，说明改了什么' },
        note: { type: 'string', description: 'record 必填：一句话主观判断——为什么认为这条改动会改善指标' },
        work_id: { type: 'string', description: '可选：这条改进挂在哪个工作上' },
        window: { type: 'string', description: '可选：采样窗口，如 2026-10-20~11-03' },
        artifact: {
          type: 'object',
          description: 'record 可选：产物落点。台账据此验「文件是否存在 + 哪些会话读到」；不填就标「未登记产物」',
          properties: {
            kind: { type: 'string', enum: ['file', 'skill', 'hook'] },
```

</details>

**依据 4 · 源码核查**：[core/probe_core.py:4260-4294](https://github.com/oriliz/agent-crop/blob/57330c355cfc3a8054d4ec7d84469e47ae8a5408/core/probe_core.py#L4260-L4294)

核心生成功能改进事件并追加保存。

<details>
<summary>查看原文（35行）</summary>

```text
    """
    context = context or {}
    sid = str(context.get("sid") or "unknown")
    workspace = str(context.get("workspace") or context.get("cwd") or "").strip()
    metric = str(args.get("metric") or "").strip().lower()
    if metric not in ADJUSTMENT_METRICS:
        raise ValueError(
            "metric must be one of: " + ", ".join(sorted(ADJUSTMENT_METRICS))
            + "（指标值由事件派生；新指标需要先在 core 加派生口径）"
        )
    evidence = str(args.get("evidence") or "").strip()
    if not evidence:
        raise ValueError("evidence is required: commit / PR / file / command，说明改了什么")
    note = str(args.get("note") or "").strip()
    if not note:
        raise ValueError("note is required: 一句话说明你为什么认为这条改动会改善指标（这就是 AI 该提供的主观判断）")
    artifact = _parse_artifact(args.get("artifact"))
    adopted_at = int(args.get("adopted_at") or now_ms())
    event = {
        "ev": "adjustment",
        "t": now_ms(),
        "host": host(),
        "sid": sid,
        "workspace": workspace,
        "work_id": normalize_task_id(str(args.get("work_id") or "")) or "",
        "adjustment_id": _adjustment_id(adopted_at, metric, evidence, note),
        "metric": metric,
        "direction": "lower",  # 四个内置指标都是越低越好
        "artifact": artifact,
        "evidence": evidence,
        "window": str(args.get("window") or "").strip(),
        "adopted_at": adopted_at,
        "note": note,
    }
    append_event(event)
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 记录与提醒是否会改变会话、留下敏感内容，Python 失败时能知道什么？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、工程质量与复用

#### 完整回答

宿主在事件路径同步启动 Python 子进程处理记录，单次有限时；前置钩子也可能增加核心查询。调用与提醒都不是纯事后统计：只有进入下一模型步骤的结果才有机会加通知，状态按会话维护并对同一步重复通知去重。前置钩子异常会保留原执行决定。用户消息会把前 160 字符和工作区、会话 ID 放进本地事件，文件日志写异常会被吞掉。因此不能认为本地日志没有敏感内容，也不能把台账空白当作没有任务或耗时。先在不包含私密材料的隔离项目验证存储边界和额外延迟。

#### 证据与依据

**依据 1 · 源码核查**：[dsh/lib/index.js:210-229](https://github.com/oriliz/agent-crop/blob/57330c355cfc3a8054d4ec7d84469e47ae8a5408/dsh/lib/index.js#L210-L229)

同步 Python 调用有限时并传进宿主配置。

<details>
<summary>查看原文（20行）</summary>

```text
  let lastCoreError = null;
  const callCore = (payload) => {
    try {
      const result = spawnSync(python, [CORE_CLI], {
        input: JSON.stringify(payload),
        encoding: 'utf8',
        timeout: 5000,
        env: {
          ...process.env,
          KIT_HOST: 'dsh',
          // 设置页写 settings.json，优先于 profile config
          KIT_TASK_YELLOW_MIN: String(readSettings().yellowMin ?? setting(config.yellowMin, 10)),
          KIT_TASK_RED_MIN: String(readSettings().redMin ?? setting(config.redMin, 30)),
          KIT_TASK_REMIND_MIN: String(readSettings().remindMin ?? setting(config.remindMin, 15)),
          KIT_TASK_PERSONA: String(readSettings().persona || setting(config.persona, 'owner')),
          KIT_EMOTION_HINT1: String(setting(config.emotionHint1, '')),
          KIT_EMOTION_HINT2: String(setting(config.emotionHint2, '')),
          KIT_EMOTION_HINT3: String(setting(config.emotionHint3, '')),
        },
      });
```

</details>

**依据 2 · 源码核查**：[dsh/lib/index.js:1061-1088](https://github.com/oriliz/agent-crop/blob/57330c355cfc3a8054d4ec7d84469e47ae8a5408/dsh/lib/index.js#L1061-L1088)

钩子根据工作绑定、轮次和提醒设置改变提示消息。

<details>
<summary>查看原文（28行）</summary>

```text
      const boundWork = state.toolsUsed ? (callCore({ op: 'binding', context: { sid, workspace } }) || '') : '';
      const cooling = state.lastEndAt > 0 && Date.now() - state.lastEndAt < 120000;
      if (state.toolsUsed && !boundWork && !state.bindNudged && !cooling) {
        state.bindNudged = true;
        const hint = callCore({ op: 'binding_hint', context: { sid, workspace } });
        notes.push(hint || '[crop] 你已经在调用工具，但还没有绑定任何工作。先调 crop_update(phase="start", task_id="<2-3 个词的短名>", summary="<一句话>", expect_min=预估分钟) 再继续。');
      }

      if (state.missed > 0) {
        const streak = state.missed;
        state.missed = 0;
        const nudge = callCore({ op: 'miss_nudge', context: { sid, workspace }, streak });
        notes.push(nudge || (streak === 1
          ? '[crop] 上一轮跑了挺久但没有登记。如果这个工作有进展或卡点，调 crop_update 写一行。'
          : `[crop] 已经连续 ${streak} 轮没有登记工作状态。请现在调 crop_update 写一行：在做什么 / 卡在哪 / 下一步。`));
      }

      // Turn-start (step 1) or post-compaction: one line of current work state.
      if (startedAlready && (payload.step === 1 || state.forceInject)) {
        state.forceInject = false;
        const status = callCore({ op: 'work_status', context: { sid, workspace } });
        if (status) notes.push(status);
      }

      if (readSettings().emotionFeedback !== false) {
        const emotionHint = callCore({ op: 'emotion_hint', context: { sid, workspace } });
        if (emotionHint) notes.push(emotionHint);
      }
```

</details>

**依据 3 · 源码核查**：[dsh/lib/index.js:1099-1113](https://github.com/oriliz/agent-crop/blob/57330c355cfc3a8054d4ec7d84469e47ae8a5408/dsh/lib/index.js#L1099-L1113)

按会话和轮步去重，异常返回原决定。

<details>
<summary>查看原文（15行）</summary>

```text
      const reminder = callCore({ op: 'maybe_reminder', context: { sid, workspace } });
      if (reminder) notes.push(reminder);

      if (!notes.length) return decision;
      const key = `${sid}:${payload.turn ?? 0}:${payload.step ?? 0}:${notes.join('\0').slice(0, 160)}`;
      if (state.injected.has(key)) return decision;
      state.injected.add(key);
      return {
        ...decision,
        messages: [...(decision.messages ?? []), ...notes.map(createNotice)],
      };
    } catch (error) {
      ctx.logger?.warn?.('[crop] pre-step injection failed: %o', error);
      return decision;
    }
```

</details>

**依据 4 · 源码核查**：[core/probe_core.py:177-184](https://github.com/oriliz/agent-crop/blob/57330c355cfc3a8054d4ec7d84469e47ae8a5408/core/probe_core.py#L177-L184)

本地行追加失败可能静默。

```text
def append_jsonl(path: str, record: dict) -> None:
    try:
        os.makedirs(os.path.dirname(path), mode=0o700, exist_ok=True)
        with locked(path):
            with open(path, "a", encoding="utf-8") as handle:
                handle.write(json.dumps(record, ensure_ascii=False) + "\n")
    except Exception:
        pass
```

**依据 5 · 源码核查**：[core/probe_core.py:1110-1121](https://github.com/oriliz/agent-crop/blob/57330c355cfc3a8054d4ec7d84469e47ae8a5408/core/probe_core.py#L1110-L1121)

持久记录会话、路径和短文本片段。

<details>
<summary>查看原文（12行）</summary>

```text
        if gap_ms > IDLE_MIN * 60000 or not within:
            append_event({
                "ev": "idle_gap", "sid": sid, "gap_ms": gap_ms,
                "reason": "off-hours" if not within else "idle", **ownership,
            })
        else:
            append_event({
                "ev": "user_wait", "sid": sid,
                "waiting_ms": gap_ms, "within_work_hours": within, **ownership,
            })
    append_event({"ev": "prompt", "sid": sid, "workspace": workspace, "snippet": prompt[:160]})
    write_runtime(sid, workspace, now_ms())
```

</details>

#### 缺口

- 真实宿主上的核心启动耗时、错误率及数据保留周期没有独立验证。
  **影响**：不能作为审计完备性证明或性能无损的监控。
  **进一步探讨**：在隔离运行比较有无插件的延迟和事件数量，逐类检查日志。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 如何理解台账里的改进与护栏，何时值得用它推进一次复盘？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

台账比较改动前的周基线和改动后完整周，并报告样本下限和其他指标是否退步。只有最近三个完整周均过阈值才进入达成状态。它仍是按时间窗口比较，模型版本、任务组合和团队熟练度可能同时变化，因而不能判断因果。适合可重复、验收标准明确的低敏工程流程，以先后交叉或对照项目试一次改进。在相同主任务质量下再比较时延与提示扰动。新假设是按任务难度和模型版本分组后，台账显著改进被证明不是任务组成变化；若分组后样本不足或问题质量下降，撤回改动并人工审阅。

#### 证据与依据

**依据 1 · 源码核查**：[core/probe_core.py:4400-4419](https://github.com/oriliz/agent-crop/blob/57330c355cfc3a8054d4ec7d84469e47ae8a5408/core/probe_core.py#L4400-L4419)

按完整周和波动计算变化阈值。

<details>
<summary>查看原文（20行）</summary>

```text
    baseline_samples = sum(week["samples"] for week in baseline_weeks)
    baseline_median = _median(baseline_values) if baseline_values else None
    sigma = _stdev(baseline_values) if len(baseline_values) >= 2 else 0.0

    after_weeks = _weekly_values(metric, adopted, end, work_type)
    after_samples = sum(week["samples"] for week in after_weeks)
    complete_after = [week for week in after_weeks
                      if week["complete"] and week["value"] is not None]
    # 判定只用完整周：不满一周的桶样本少，容易被一两件事带偏。
    judged_after = complete_after[-1]["value"] if complete_after else None
    age_days = (end - adopted) / 86400000

    # 改善阈值：基线 10% 与 4 周周间波动 1σ 取大者（卡片 0edeaa8c 的口径）
    threshold = 0.0
    if baseline_median:
        threshold = max(abs(baseline_median) * abs(LEDGER_GOOD_DELTA), sigma)

    def good(value: float | None) -> bool:
        return (baseline_median is not None and value is not None
                and value <= baseline_median - threshold)
```

</details>

**依据 2 · 源码核查**：[core/probe_core.py:4421-4448](https://github.com/oriliz/agent-crop/blob/57330c355cfc3a8054d4ec7d84469e47ae8a5408/core/probe_core.py#L4421-L4448)

覆盖护栏、缺失基线、样本不足及连续完整周。

<details>
<summary>查看原文（28行）</summary>

```text
    guardrails = {}
    for name in ("reminder_per_turn", "report_latency_min", "unowned_tool_share"):
        if name == metric:
            continue
        before_g, before_gn = _metric_value(name, baseline_start, adopted)
        after_g, after_gn = _metric_value(name, adopted, end)
        worse = None
        if (before_g is not None and after_g is not None and before_g > 0 and after_gn):
            worse = after_g > before_g * (1 + LEDGER_GUARDRAIL_SLACK)
        guardrails[name] = {
            "before": before_g, "after": after_g,
            "samples": [before_gn, after_gn], "worse": worse,
        }

    if baseline_median is None:
        status = "no-baseline"
    elif not complete_after:
        status = "observing"
    elif min(baseline_samples, after_samples) < LEDGER_MIN_SAMPLE:
        status = "insufficient"
    elif any(item.get("worse") for item in guardrails.values()):
        status = "guardrail"
    elif len(complete_after) >= 3 and all(good(week["value"]) for week in complete_after[-3:]):
        status = "met"
    elif good(judged_after):
        status = "improving"
    else:
        status = "not-improved"
```

</details>

**依据 3 · 源码核查**：[core/probe_core.py:4454-4478](https://github.com/oriliz/agent-crop/blob/57330c355cfc3a8054d4ec7d84469e47ae8a5408/core/probe_core.py#L4454-L4478)

输出比较口径、样本和证据。

<details>
<summary>查看原文（25行）</summary>

```text
    return {
        "work_id": work_id,
        "metric": metric,
        "metric_label": ADJUSTMENT_METRICS.get(metric, metric),
        "direction": str(event.get("direction") or "lower"),
        "adopted_at": adopted,
        # 兼容旧字段名：before/after 现在是派生值，不是调用方塞的
        "before": baseline_median,
        "after": judged_after,
        "samples": {"before": baseline_samples, "after": after_samples},
        "weeks": {
            "baseline": len(baseline_weeks),
            "after": len(after_weeks),
            "complete_after": len(complete_after),
        },
        "sigma": round(sigma, 3),
        "threshold": round(threshold, 3),
        "delta": None if delta is None else round(delta, 3),
        "status": status,
        "status_label": LEDGER_STATUS_LABEL.get(status, status),
        "guardrails": guardrails,
        "evidence": str(event.get("evidence") or ""),
        "window": str(event.get("window") or ""),
        "note": str(event.get("note") or ""),
        "artifact": _artifact_report(event.get("artifact"), event, events or []),
```

</details>

#### 缺口

- 尚无同任务已验收对照证明减少总用时。
  **影响**：不能把提醒下降写成合格交付提高。
  **进一步探讨**：用低敏任务同模型对照提示变化、任务通过和人工介入。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
