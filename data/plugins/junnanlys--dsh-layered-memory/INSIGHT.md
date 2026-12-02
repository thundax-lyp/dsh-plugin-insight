# DSH 分层记忆

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[69028fb](https://github.com/JunNanLYS/dsh-layered-memory/tree/69028fbee43e9950fffecc578430909fc827527e)

<!-- BEGIN META -->
[![GitHub ★ 22](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=22&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/JunNanLYS/dsh-layered-memory) [![npm 30d 1,453](https://img.shields.io/static/v1?label=npm+30d&message=1%2C453&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-layered-memory) [![最新发布 2026-09-07](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-07&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-layered-memory)
<!-- END META -->

> **功能**：从会话捕获可保留记录并向后续用户步骤召回。

> **亮点**：会话监听在总开关、捕获开关和会话档位均允许时收集事件，轮末再确认档位。合格消息写入 L0 队列并进入蒸馏处理，用户无逐条确认步骤。 见 [Q01](#research-q01)。

> **主要限制**：召回位于新用户输入的步骤，并尊重宿主拒绝、会话关闭和召回设置。会话内已注入记录按 ID 去重，预算后用实际注入的记录更新去重；超时跳过。不能据有参考记录判断当前任务状态。 见 [Q02](#research-q02)。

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
  - [Q01 · 捕获何时写入并排入后续处理？](#detail-section-11)
  - [Q02 · 单轮召回会反复塞同样内容吗？](#detail-section-12)
  - [Q03 · 有哪些默认和模型边界？](#detail-section-13)
  - [Q04 · 何时比手工项目背景更值得用？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：反复咨询同一项目的用户整理可复用的背景

维护并按需粘贴经人工确认的项目笔记

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | 模型工具 | 独立记忆访问。 | 模型提供方、销毁和驻留未知 | 
 | 事件监听 | 会话捕获与用户步骤召回。 | 模型提供方、销毁和驻留未知 | 
 | 后台 | 聚合和蒸馏。 | 模型提供方、销毁和驻留未知 | 
 | 界面 | 配置、召回和诊断。 | 模型提供方、销毁和驻留未知 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | 宿主与相关资源 | 必需 | DSH 宿主模型、可写数据库与已有会话服务 | 回维护并按需粘贴经人工确认的项目笔记 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 选择任务 | 反复咨询同一项目的用户整理可复用的背景 | 固定插件载入 | 
 | 对照 | 记录命中、误用、持久及关停状态 | 保留人工路径 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | DSH 宿主模型、可写数据库与已有会话服务 | 验收入口 | 实际时间未知 | 
 | 持续 | 召回位于新用户输入的步骤，并尊重宿主拒绝、会话关闭和召回设置。会话内已注入记录按 ID 去重，预算后用实际注入的记录更新去重；超时跳过。不能据有参考记录判断当前任务状态。 | 观察实际收益 | 耗时待测 | 
 | 退出 | 维护并按需粘贴经人工确认的项目笔记 | 核对现场状态 | 可独立走人工 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 主要任务 | 按会话档位捕获、异步蒸馏并按预算回填候选记录 | 人工维护、模型消耗和退场未实测 |

> **思考**：召回位于新用户输入的步骤，并尊重宿主拒绝、会话关闭和召回设置。会话内已注入记录按 ID 去重，预算后用实际注入的记录更新去重；超时跳过。不能据有参考记录判断当前任务状态。 见 [Q02](#research-q02)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：会话监听在总开关、捕获开关和会话档位均允许时收集事件，轮末再确认档位。合格消息写入 L0 队列并进入蒸馏处理，用户无逐条确认步骤。 见 [Q01](#research-q01)。

配置默认启用捕获、各层后台处理与召回。存储可用才注册捕获；蒸馏路径调用宿主模型，部署者须核对实际模型路由和留存。关闭某会话不能撤销既存记录或已发生的模型调用。 见 [Q03](#research-q03)。

<a id="detail-section-5"></a>

### 1.4 主要限制

召回位于新用户输入的步骤，并尊重宿主拒绝、会话关闭和召回设置。会话内已注入记录按 ID 去重，预算后用实际注入的记录更新去重；超时跳过。不能据有参考记录判断当前任务状态。 见 [Q02](#research-q02)。

<a id="detail-section-6"></a>

### 1.5 使用建议

经常复用同一无敏项目背景的 DSH 用户可先在独立配置观察一轮。比手工粘贴笔记多自动捕获和按预算召回。若模型去向、查错或关停后状态不能核对，继续使用经人工确认的项目笔记。 见 [Q04](#research-q04)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核对固定源码中的入口、行为与限制，实际运行待验证。

- 已检查：作者 README、包清单、源码路径 src/config.ts、src/hooks/capture.ts、src/hooks/recall.ts、src/index.ts、src/llm.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定选中根包；限报告列出的能力。
- 下一步：记录命中、误用、持久及关停状态

**分析版本**

- **仓库**：[JunNanLYS/dsh-layered-memory](https://github.com/JunNanLYS/dsh-layered-memory)
- **版本号**：0.11.0（[固定提交 69028fb](https://github.com/JunNanLYS/dsh-layered-memory/tree/69028fbee43e9950fffecc578430909fc827527e)）
- **版本日期**：2026-09-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

记录命中、误用、持久及关停状态 见 [Q04](#research-q04)。

记录命中、误用、持久及关停状态

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 22 | 3947 | — | — | 66635 |
| .mjs | source | 13 | 2435 | 2059 | 292 | — |
| .js | source | 2 | 1498 | 1222 | 206 | — |
| .tsx | source | 20 | 3985 | 3522 | 259 | — |
| .ts | source | 61 | 20057 | 15799 | 2731 | — |
| .cjs | source | 1 | 176 | 132 | 35 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-02），可前往 [GitHub Issues](https://github.com/JunNanLYS/dsh-layered-memory/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：反复咨询同一项目的用户整理可复用的背景能否通过固定入口完成该任务？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 捕获何时写入并排入后续处理？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

会话监听在总开关、捕获开关和会话档位均允许时收集事件，轮末再确认档位。合格消息写入 L0 队列并进入蒸馏处理，用户无逐条确认步骤。

#### 证据与依据

**依据 1 · 源码核查**：[src/hooks/capture.ts:88-110](https://github.com/JunNanLYS/dsh-layered-memory/blob/69028fbee43e9950fffecc578430909fc827527e/src/hooks/capture.ts#L88-L110)

捕获条件。

<details>
<summary>查看原文（23行）</summary>

```text
  ctx.on('session/event', (session: Session, event: SessionEvent) => {
    try {
      const s = live.get();
      if (!s.enabled || !s.capture) return;
      const sid = String(session.id ?? session);
      // off 档：本会话对记忆系统完全隐身（不缓冲、不写 L0、不蒸馏）
      if (modes.get(sid) === 'off') return;
      if (!isCaptureRelevant(event.type)) return;
      if (event.time < startFloor) {
        // 冷启动保护拦截的 user 消息记 info（罕见，但正是"整轮只剩 assistant"现象的线索）
        if (event.type === 'user/message') {
          logger.info(
            `[memory] L0 跳过早于插件启动的 user 消息（冷启动保护，早 ${startFloor - event.time}ms）`,
          );
        }
        return;
      }
      buffers.push(sid, event);

      if (event.type === 'turn/end') {
        const turn = event.data.turn;
        const turnEvents = buffers.takeTurn(sid, turn);
        const messages = turnEventsToMessages(turnEvents, cfg, logger);
```

</details>

**依据 2 · 源码核查**：[src/hooks/capture.ts:116-135](https://github.com/JunNanLYS/dsh-layered-memory/blob/69028fbee43e9950fffecc578430909fc827527e/src/hooks/capture.ts#L116-L135)

轮末落库与排队。

<details>
<summary>查看原文（20行）</summary>

```text
          // 轮末档位生效（中途切档：本轮按 turn/end 时的档位蒸馏）
          const mode = modes.get(sid);
          if (mode === 'off') {
            logger.info(`[memory] turn=${turn} 结束时档位为关闭，本轮不落盘不蒸馏（session=${sid}）`);
            return;
          }
          logger.info(
            `[memory] L0 捕获 turn=${turn} ${messages.length} 条（${Object.entries(roles)
              .map(([k, v]) => `${k}=${v}`)
              .join('/')}，session=${sid}，mode=${mode}）`,
          );
          // L0 立刻落盘（不等蒸馏）
          const n = messages.length;
          l0Queue = l0Queue
            .then(() => l0.append(sid, messages))
            .then(() => logger.info(`[memory] L0 落盘 ${n} 条`))
            .catch((err) =>
              logger.warn(`[memory] L0 落盘失败: ${err instanceof Error ? err.message : String(err)}`),
            );
          runner.enqueue(sid, messages, mode);
```

</details>

#### 缺口

- 具体历史与留存需现场核验
  **影响**：手工选择笔记
  **进一步探讨**：只能用无敏会话首先看捕获和后续召回

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 单轮召回会反复塞同样内容吗？

**研究主题**：功能与机制、缺陷与关键质疑

#### 完整回答

召回位于新用户输入的步骤，并尊重宿主拒绝、会话关闭和召回设置。会话内已注入记录按 ID 去重，预算后用实际注入的记录更新去重；超时跳过。不能据有参考记录判断当前任务状态。

#### 证据与依据

**依据 1 · 源码核查**：[src/hooks/recall.ts:235-251](https://github.com/JunNanLYS/dsh-layered-memory/blob/69028fbee43e9950fffecc578430909fc827527e/src/hooks/recall.ts#L235-L251)

用户事件和开关。

<details>
<summary>查看原文（17行）</summary>

```text
      async (payload, next) => {
        const decision = await next();
        if (decision.kind === 'reject' || payload.signal.aborted) return decision;
        try {
          const s = live.get();
          const mode = modes.get(payload.agent.id);
          // 三级读闸：主闸 → off 档（完全隐身）→ 注入开关（#38：会话覆盖 ?? 全局）
          if (!s.enabled || mode === 'off' || !modes.resolvedRecall(payload.agent.id, s.recall)) return decision;
          // 只在有新的用户来源消息的步骤注入（轮首 claim 或 steering 插话）；纯工具步透传
          const hasNewUserMessage = decision.messages.some(
            (m) => (m as { source?: { kind?: string } }).source?.kind === 'user',
          );
          if (!hasNewUserMessage) return decision;
          const query = buildRecallQuery(payload.messages as Array<{ content: unknown }>);
          // 空查询是退化轮（无用户文本），重置命中信号但不计入统计
          if (!query) {
            const degenerate = statFor(payload.agent.id);
```

</details>

**依据 2 · 源码核查**：[src/hooks/recall.ts:269-307](https://github.com/JunNanLYS/dsh-layered-memory/blob/69028fbee43e9950fffecc578430909fc827527e/src/hooks/recall.ts#L269-L307)

超时、去重和注入预算。

<details>
<summary>查看原文（39行）</summary>

```text
          st.updatedAt = Date.now();
          if (hits === undefined) {
            st.timeouts++;
            logger.warn('[memory] 召回超时，跳过本轮注入（不阻塞对话）');
            return decision;
          }
          st.lastDurationMs = Date.now() - searchStart;
          // 召回去重：同会话已注入过的记录不再重复注入（模型上下文已持有，省 token）。
          // 纯过滤——剩几条注几条，全量压制（0 条新鲜命中）是正确状态而非未命中。
          const seen = dedupe.seen(payload.agent.id);
          const fresh = hits.filter((h) => !seen.has(h.id));
          const suppressed = hits.length - fresh.length;
          st.suppressedRecalls += suppressed;
          if (suppressed > 0) {
            logger.debug?.(
              `[memory] 召回去重：压制 ${suppressed} 条已注入记忆（agent=${payload.agent.id}，余 ${fresh.length} 条新鲜命中）`,
            );
          }
          if (hits.length > 0) {
            // 全量压制轮也计入命中：相关记忆已在模型上下文里，本质是命中
            st.hitTurns++;
            st.totalHits += fresh.length;
          }
          if (fresh.length === 0) return decision;
          const lines = applyRecallBudget(
            fresh.map((h) => `- [${h.scene_name ? `${h.type}|${h.scene_name}` : h.type}] ${h.content}`),
            { maxCharsPerMemory: cfg.recall.maxCharsPerMemory, maxTotalRecallChars: cfg.recall.maxTotalRecallChars },
          );
          if (lines.length === 0) return decision;
          // 预算截断只丢尾部（前缀保留）：实际注入 = fresh 的前 lines.length 条——只标记模型真实看到的
          dedupe.mark(payload.agent.id, fresh.slice(0, lines.length).map((h) => h.id));
          st.lastHits = lines.length;
          const text = [
            '<relevant-memories>',
            '以下是当前对话召回的相关记忆，不代表当前任务进程，仅作为参考：',
            '',
            ...lines,
            '',
            '</relevant-memories>',
```

</details>

#### 缺口

- 相关性和错误记忆未测
  **影响**：维持人工确认及引用
  **进一步探讨**：对照两轮输出和已注入原句

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 有哪些默认和模型边界？

**研究主题**：依赖、兼容与流程、工程质量与复用

#### 完整回答

配置默认启用捕获、各层后台处理与召回。存储可用才注册捕获；蒸馏路径调用宿主模型，部署者须核对实际模型路由和留存。关闭某会话不能撤销既存记录或已发生的模型调用。

#### 证据与依据

**依据 1 · 源码核查**：[src/config.ts:149-182](https://github.com/JunNanLYS/dsh-layered-memory/blob/69028fbee43e9950fffecc578430909fc827527e/src/config.ts#L149-L182)

默认捕获、层处理和召回。

<details>
<summary>查看原文（34行）</summary>

```text
  dataDir: Schema.string().default(''),
  family: Schema.union(['auto', 'chat', 'work']).default('auto'),
  capture: Schema.object({
    enabled: Schema.boolean().default(true),
    stripCodeBlocks: Schema.boolean().default(true),
    maxMessageChars: Schema.number().min(200).max(200_000).default(4000),
  }),
  extract: Schema.object({
    enabled: Schema.boolean().default(true),
    minMessages: Schema.number().min(1).max(100).default(6),
    idleSeconds: Schema.number().min(0).max(86_400).default(300),
    backgroundMessages: Schema.number().min(0).max(50).default(10),
    candidatePool: Schema.number().min(1).max(20).default(5),
  }),
  l2: Schema.object({
    enabled: Schema.boolean().default(true),
    minNewMemories: Schema.number().min(1).max(100).default(5),
    maxScenes: Schema.number().min(1).max(100).default(12),
    sceneContextLimit: Schema.number().min(0).max(20).default(3),
  }),
  l3: Schema.object({
    enabled: Schema.boolean().default(true),
    interval: Schema.number().min(1).max(200).default(20),
  }),
  recall: Schema.object({
    enabled: Schema.boolean().default(true),
    maxResults: Schema.number().min(1).max(20).default(5),
    // 预算与超时（ADR-0001 / 规格 A 节）：截断是引流——工具路径返回全文
    maxCharsPerMemory: Schema.number().min(0).max(100_000).default(500),
    maxTotalRecallChars: Schema.number().min(0).max(100_000).default(2000),
    timeoutMs: Schema.number().min(0).max(60_000).default(5000),
    includePersona: Schema.boolean().default(true),
    includeSceneNav: Schema.boolean().default(true),
    strategy: Schema.union(['keyword', 'embedding', 'hybrid']).default('hybrid'),
```

</details>

**依据 2 · 源码核查**：[src/index.ts:326-350](https://github.com/JunNanLYS/dsh-layered-memory/blob/69028fbee43e9950fffecc578430909fc827527e/src/index.ts#L326-L350)

存储与注册边界。

<details>
<summary>查看原文（25行）</summary>

```text
  registerTuiSurface(ctx, { logger, live, modes });
  // 闲置兜底：静默达标会话的未蒸馏切片自动落袋（idleSeconds=0 关闭）
  runner.startIdleTimer();

  // 重建控制器（存储降级时不建——RPC 端点走 supported=false 分支）
  const rebuild =
    storageOk && !db.isDegraded()
      ? new RebuildController(ctx, config, stores, db, runner, logger, live)
      : undefined;

  let flushL0: (() => Promise<void>) | undefined;
  if (storageOk) {
    flushL0 = registerCapture(ctx, config, runner, stores.l0, logger, live, modes);
  }
  const recall = registerRecall(ctx, config, stores, logger, live, modes, dataDir);
  runner.setAfterRun(recall.invalidateProfile);
  registerMemoryTools(ctx, config, stores, logger, modes, live);
  registerMemoryRpc(
    ctx,
    config,
    stores,
    logger,
    {
      degraded: () => !storageOk || db.isDegraded(),
      pending: () => runner.pendingCount,
```

</details>

**依据 3 · 源码核查**：[src/llm.ts:416-435](https://github.com/JunNanLYS/dsh-layered-memory/blob/69028fbee43e9950fffecc578430909fc827527e/src/llm.ts#L416-L435)

模型流的实际调用。

<details>
<summary>查看原文（20行）</summary>

```text
  const maxTokens =
    highTiers.includes(effort.effort) && !highTiers.includes(triggerEffort)
      ? layerMaxTokens(baseMaxTokens, 'high')
      : baseMaxTokens;

  const stream = ctx.llm.stream({
    provider,
    model,
    system: opts.system,
    messages: [createUserMessage({ content: [{ type: 'text', text: user }], source: { kind: 'user' } })],
    temperature: opts.temperature ?? cfg.llm.temperature,
    maxTokens,
    // 档位只在能力决策给出非空值时传；空串不传（跟随模型默认）
    ...(effort.effort ? { reasoningEffort: ReasoningEffortId(effort.effort) } : {}),
    signal,
  });

  const startedAt = Date.now();
  let deltaText = '';
  let blockText = '';
```

</details>

#### 缺口

- 模型提供方、销毁和驻留未知
  **影响**：独立笔记及原生会话
  **进一步探讨**：用测试 profile 明确关停每个自动入口

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 何时比手工项目背景更值得用？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

同一无敏项目做人工笔记和插件两个测试，比较记录正确性、重复上下文和实际成本；核对关闭后是否仍有数据和后台工作。未确认权限或留存先保持手工。

#### 证据与依据

**依据 1 · 源码核查**：[src/hooks/capture.ts:116-135](https://github.com/JunNanLYS/dsh-layered-memory/blob/69028fbee43e9950fffecc578430909fc827527e/src/hooks/capture.ts#L116-L135)

数据和后台两份状态。

<details>
<summary>查看原文（20行）</summary>

```text
          // 轮末档位生效（中途切档：本轮按 turn/end 时的档位蒸馏）
          const mode = modes.get(sid);
          if (mode === 'off') {
            logger.info(`[memory] turn=${turn} 结束时档位为关闭，本轮不落盘不蒸馏（session=${sid}）`);
            return;
          }
          logger.info(
            `[memory] L0 捕获 turn=${turn} ${messages.length} 条（${Object.entries(roles)
              .map(([k, v]) => `${k}=${v}`)
              .join('/')}，session=${sid}，mode=${mode}）`,
          );
          // L0 立刻落盘（不等蒸馏）
          const n = messages.length;
          l0Queue = l0Queue
            .then(() => l0.append(sid, messages))
            .then(() => logger.info(`[memory] L0 落盘 ${n} 条`))
            .catch((err) =>
              logger.warn(`[memory] L0 落盘失败: ${err instanceof Error ? err.message : String(err)}`),
            );
          runner.enqueue(sid, messages, mode);
```

</details>

**依据 2 · 源码核查**：[src/hooks/recall.ts:269-307](https://github.com/JunNanLYS/dsh-layered-memory/blob/69028fbee43e9950fffecc578430909fc827527e/src/hooks/recall.ts#L269-L307)

可核对注入结果。

<details>
<summary>查看原文（39行）</summary>

```text
          st.updatedAt = Date.now();
          if (hits === undefined) {
            st.timeouts++;
            logger.warn('[memory] 召回超时，跳过本轮注入（不阻塞对话）');
            return decision;
          }
          st.lastDurationMs = Date.now() - searchStart;
          // 召回去重：同会话已注入过的记录不再重复注入（模型上下文已持有，省 token）。
          // 纯过滤——剩几条注几条，全量压制（0 条新鲜命中）是正确状态而非未命中。
          const seen = dedupe.seen(payload.agent.id);
          const fresh = hits.filter((h) => !seen.has(h.id));
          const suppressed = hits.length - fresh.length;
          st.suppressedRecalls += suppressed;
          if (suppressed > 0) {
            logger.debug?.(
              `[memory] 召回去重：压制 ${suppressed} 条已注入记忆（agent=${payload.agent.id}，余 ${fresh.length} 条新鲜命中）`,
            );
          }
          if (hits.length > 0) {
            // 全量压制轮也计入命中：相关记忆已在模型上下文里，本质是命中
            st.hitTurns++;
            st.totalHits += fresh.length;
          }
          if (fresh.length === 0) return decision;
          const lines = applyRecallBudget(
            fresh.map((h) => `- [${h.scene_name ? `${h.type}|${h.scene_name}` : h.type}] ${h.content}`),
            { maxCharsPerMemory: cfg.recall.maxCharsPerMemory, maxTotalRecallChars: cfg.recall.maxTotalRecallChars },
          );
          if (lines.length === 0) return decision;
          // 预算截断只丢尾部（前缀保留）：实际注入 = fresh 的前 lines.length 条——只标记模型真实看到的
          dedupe.mark(payload.agent.id, fresh.slice(0, lines.length).map((h) => h.id));
          st.lastHits = lines.length;
          const text = [
            '<relevant-memories>',
            '以下是当前对话召回的相关记忆，不代表当前任务进程，仅作为参考：',
            '',
            ...lines,
            '',
            '</relevant-memories>',
```

</details>

#### 缺口

- 人工维护、模型消耗和退场未实测
  **影响**：使用受控项目笔记
  **进一步探讨**：记录命中、误用、持久及关停状态

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
