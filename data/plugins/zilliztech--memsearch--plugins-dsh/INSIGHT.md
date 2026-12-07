# MemSearch for DSH

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[8ec6d1a](https://github.com/zilliztech/memsearch/tree/8ec6d1a4d5b8788953fcc681510e8390f6fed961/plugins/dsh)

<!-- BEGIN META -->
[![GitHub ★ 3,006](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3%2C006&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zilliztech/memsearch) [![npm 30d 47,000](https://img.shields.io/static/v1?label=npm+30d&message=47%2C000&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@zilliz/memsearch-dsh) [![最新发布 2026-11-30](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-30&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@zilliz/memsearch-dsh)
<!-- END META -->

> **功能**：在 DSH 捕获回合记忆、按需检索 Markdown 日志，并在网页提交技能候选供审查。

> **亮点**：[Q01](#research-q01) 把回合记录、索引和候选审查接在现有会话上。

> **主要限制**：[Q02](#research-q02) 多宿主复用遵循不同执行路径，触发不能证明维护完成。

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
  - [Q01 · 跨会话检索怎样找到本项目线索？](#detail-section-11)
  - [Q02 · 维护与多宿主文档如何影响当前 DSH？](#detail-section-12)
  - [Q03 · 摘要、索引与网页回执分别能证明什么？](#detail-section-13)
  - [Q04 · 何时比手动项目日志更值得试用？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：重复跨会话回查同项目资料的 DSH 用户。

手工保存并通读项目日志和原始会话。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 回忆 | 跨会话对照证据 | 用户查原文 |
| 候选审查 | 在下一回合查看 | 入队不等于完成 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| DSH 和 Python 依赖 | 必要 | 捕获与回忆 | 使用原日志 |
| 索引和模型 | 按配置 | 检索与摘要 | 手查原文 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 测试 | 用户核对两个项目的预期隔离 | 查回原文 |
| 采用 | 人复查摘要及失败记录 | 失败退回人工 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次 | 测试 profile 和索引 | 准备合成日志 | 无耗时 |
| 持续 | 模型请求及磁盘 | 摘录核实 | 费用未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 回顾 | 项目日志与索引 | 召回率 |

> **思考**：[Q02](#research-q02) 多宿主复用遵循不同执行路径，触发不能证明维护完成。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 把回合记录、索引和候选审查接在现有会话上。

[Q02](#research-q02) 日志、索引及维护任务分开回读。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 多宿主复用遵循不同执行路径，触发不能证明维护完成。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先用两个合成项目回查原文及失败占位，再考虑正式资料。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

证据支持捕获、回忆和独立维护选择。未实测跨宿主运行。

- 已检查：作者 README、包清单、源码路径 plugins/dsh/README.md、plugins/dsh/cordis.patch.yml、plugins/dsh/index.js、plugins/dsh/package.json、plugins/dsh/scripts/maintenance-runner.py、plugins/dsh/skills/memory-config/SKILL.md 及固定范围 inventory；组件：plugins/dsh。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 plugins/dsh 子包，追踪会话笔记、索引和维护；未执行 DSH、Pi、模型或索引。
- 下一步：核对每条原文、摘要与任务回执。

**分析版本**

- **仓库**：[zilliztech/memsearch](https://github.com/zilliztech/memsearch)
- **版本号**：0.1.12（[固定提交 8ec6d1a](https://github.com/zilliztech/memsearch/tree/8ec6d1a4d5b8788953fcc681510e8390f6fed961)）
- **版本日期**：2026-12-03（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 验证标记摘要状态和原文版本能否缩短纠错。

核对每条原文、摘要与任务回执。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 3 | 2314 | 1733 | 464 | — |
| .md | source | 19 | 1530 | — | — | 9800 |
| .js | test | 10 | 2502 | 2299 | 92 | — |
| .mjs | example | 1 | 38 | 35 | 2 | — |

</details>

**活跃度**

[![Issue 未关闭 43](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=43&color=737b86&logo=github)](https://github.com/zilliztech/memsearch/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 23](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=23&color=737b86&logo=github)](https://github.com/zilliztech/memsearch/issues?q=is%3Aissue+created%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z) [![近30天关闭 23](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=23&color=737b86&logo=github)](https://github.com/zilliztech/memsearch/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：跨会话回到一份反复修订的资料时，怎样确认所召回的是实际发生的事，而不是旧摘要或占位？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 跨会话检索怎样找到本项目线索？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

插件注册回忆技能，在首步且该项目已有记忆时才附回忆提醒。模型是否使用搜索由会话决定。捕获按处理后的回合写本地日志，再以项目集合安排索引。和直接复制完整对话相比，检索、摘要、原回合分开，用户应从命中继续核对原文。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/dsh/index.js:1278-1301](https://github.com/zilliztech/memsearch/blob/8ec6d1a4d5b8788953fcc681510e8390f6fed961/plugins/dsh/index.js#L1278-L1301)

按当前项目与首步条件注入。

<details>
<summary>查看原文（24行）</summary>

```text
  // --- Recall skill (always available) ---
  registerMemoryRecallSkill(ctx, opts, memsearchCmd, bootProjectDir)

  // --- Config + distillation skills (always available) ---
  registerMemoryConfigSkill(ctx)
  registerMemoryToSkillSkill(ctx)

  // --- Pre-step recall hint: the agent decides when to search ---
  ctx.on(
    'agent/pre-step',
    async ({ agent, step, signal }, next) => {
      const decision = await next()
      if (!opts.injectEnabled) return decision
      if (decision.kind === 'reject' || signal.aborted) return decision
      if (step !== 1) return decision

      const memoryDir = memoryDirFor(projectDirFor(agent.session))
      if (!hasMemoryFiles(memoryDir)) return decision

      const memoryMessage = await createMemoryMessage(ctx, RECALL_HINT)
      return {
        ...decision,
        messages: [...decision.messages, memoryMessage],
      }
```

</details>

**依据 2 · 源码核查**：[plugins/dsh/index.js:1356-1369](https://github.com/zilliztech/memsearch/blob/8ec6d1a4d5b8788953fcc681510e8390f6fed961/plugins/dsh/index.js#L1356-L1369)

先日志后索引，用集合匹配。

<details>
<summary>查看原文（14行）</summary>

```text
    writeCapture(memoryDir, body, sessionId, turn, dbPath)
    // Index right after the write so the memory is searchable by the next
    // session (or by this one's later turns) instead of waiting for a future
    // boot-time index. The index is idempotent via chunk_hash dedup.
    const collection = resolveCollection(projectDir)
    if (collection && hasMemoryFiles(memoryDir)) {
      indexMemory(ctx, memsearchCmd, memoryDir, collection, projectDir, opts.milvusUri)
    }
  }

  if (opts.captureEnabled) {
    ctx.on('session/event', (session, event) => {
      if (event.type !== 'turn/end') return
      try {
```

</details>

#### 缺口

- 未运行双会话。
  **影响**：不能确认召回和真实跨项目隔离。
  **进一步探讨**：相邻测试项目用不同合成信息对照。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 维护与多宿主文档如何影响当前 DSH？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

固定子包所发布的通用维护 runner 包含 Pi 执行选择，Skill 根据宿主查不同文档。DSH 仍从会话处置与定时器安排自身项目维护；新增 Pi 能力不能解释为 DSH 使用 Pi 摘要，或证明两端目录已经同步。后台被中断或依赖不全时检查实际日志、due state 和独立宿主记录。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/dsh/scripts/maintenance-runner.py:364-377](https://github.com/zilliztech/memsearch/blob/8ec6d1a4d5b8788953fcc681510e8390f6fed961/plugins/dsh/scripts/maintenance-runner.py#L364-L377)

Pi 是单独的平台分支。

<details>
<summary>查看原文（14行）</summary>

```text
    if ctx.platform == "pi":
        # One-shot Pi agent. The extension passes the absolute invocation it
        # resolved (process.execPath + argv[1]) via MEMSEARCH_PI_BIN so a
        # version-manager shim on PATH cannot refuse to run; bare `pi` is the
        # fallback. -p/--no-session keeps the run out of `pi -r`, --no-tools
        # --no-skills --no-context-files keeps the task runner isolated, and
        # extensions stay enabled so custom/virtual providers still resolve.
        cli = os.environ.get("MEMSEARCH_PI_BIN", "").strip() or "pi"
        cmd = split_command_line(cli)
        if not cmd:
            raise ValueError("MEMSEARCH_PI_BIN must name an executable")
        cmd += ["-p", "--no-session", "--no-tools", "--no-skills", "--no-context-files"]
        if model:
            cmd += ["--model", model]
```

</details>

**依据 2 · 源码核查**：[plugins/dsh/skills/memory-config/SKILL.md:26-38](https://github.com/zilliztech/memsearch/blob/8ec6d1a4d5b8788953fcc681510e8390f6fed961/plugins/dsh/skills/memory-config/SKILL.md#L26-L38)

配置文档按宿主区分。

<details>
<summary>查看原文（13行）</summary>

```text
- Claude Code → `references/claude-code.md`
- Codex → `references/codex.md`
- OpenClaw → `references/openclaw.md`
- OpenCode → `references/opencode.md`
- DeepSeek Harness → `references/dsh.md`
- Antigravity → `references/antigravity.md`
- Pi → `references/pi.md`

If you are unsure which agent you are, check these environment markers:
`DSH_HOME`/`~/.dsh` → DeepSeek Harness; `CODEX_HOME`/`~/.codex` → Codex;
`~/.openclaw` → OpenClaw; `~/.config/opencode` → OpenCode;
`CODEBUDDY_PLUGIN_ROOT` in WorkBuddy → WorkBuddy; `CLAUDE_PLUGIN_ROOT` in Claude Code → Claude Code;
`~/.pi/agent` → Pi.
```

</details>

**依据 3 · 源码核查**：[plugins/dsh/index.js:1380-1404](https://github.com/zilliztech/memsearch/blob/8ec6d1a4d5b8788953fcc681510e8390f6fed961/plugins/dsh/index.js#L1380-L1404)

DSH 项目维护触发。

<details>
<summary>查看原文（25行）</summary>

```text
  // so this fires at most once per task per `min_interval_hours` and only for
  // tasks the user enabled in memsearch config. An explicit interval fallback
  // keeps upkeep going on long-lived web sessions that rarely dispose.
  const maintenanceTimer = setInterval(() => {
    try {
      const projectDir = bootProjectDir
      const memoryDir = memoryDirFor(projectDir)
      if (!existsSync(memoryDir)) return
      runMaintenance(ctx, projectDir, memsearchDirFor(projectDir))
    } catch (error) {
      ctx.logger.warn(`[memsearch] maintenance timer failed: ${error.message}`)
    }
  }, MAINTENANCE_INTERVAL_MS)
  maintenanceTimer.unref?.()

  ctx.on('session/disposed', (session) => {
    try {
      const projectDir = projectDirFor(session)
      const memoryDir = memoryDirFor(projectDir)
      if (!existsSync(memoryDir)) return
      runMaintenance(ctx, projectDir, memsearchDirFor(projectDir))
    } catch (error) {
      ctx.logger.warn(`[memsearch] maintenance listener failed: ${error.message}`)
    }
  })
```

</details>

#### 缺口

- 未运行 Pi 或 DSH，未观察维护锁争用。
  **影响**：无法确认跨宿主适配、运行回收或维护完成。
  **进一步探讨**：分别用独立项目观察单次维护与复用。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 摘要、索引与网页回执分别能证明什么？

**研究主题**：依赖、兼容与流程、效果与总成本

#### 完整回答

摘要异常时写不可用说明和转录锚点，而后仍可能调用索引。因此查询命中不能证明获得有用摘要。候选审核动作把消息放入活跃 Agent 下一回合才返回，网页成功代表已入队。对于审稿，需要核对候选、召回原文，完成后才能采纳。模型、索引和原会话权限需要单独确认。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/dsh/index.js:1330-1363](https://github.com/zilliztech/memsearch/blob/8ec6d1a4d5b8788953fcc681510e8390f6fed961/plugins/dsh/index.js#L1330-L1363)

摘要异常、写入与随后索引。

<details>
<summary>查看原文（34行）</summary>

```text
    let body = render
    if (opts.summarizeEnabled) {
      try {
        const summary = await summarizeTurn(ctx, opts, render, projectDir)
        if (summary) {
          body = summary
        } else {
          ctx.logger.warn('[memsearch] summarizer returned empty output; wrote unavailable note')
          body = '- Memory summary unavailable: summarizer returned empty output. Use the transcript anchor for progressive disclosure.'
        }
      } catch (error) {
        // Collapse newlines so the reason stays a single `- ` bullet in the
        // daily file (summarize.py stderr can span lines).
        const reason = String(error.message).replace(/\s+/g, ' ').trim()
        const missingCredential = opts.summarizeMode === 'dsh-headless' && /\bMISSING_CREDENTIAL\b/.test(reason)
        const warning = missingCredential
          ? 'DSH headless reported MISSING_CREDENTIAL. Use memory-config to check summary credentials.'
          : `summarization failed (${reason}); wrote unavailable note`
        const warnOnce = missingCredential || error.code === 'MEMSEARCH_DEPENDENCY_MISSING'
        if (!warnOnce || !captureWarnings.has(warning)) {
          ctx.logger.warn(`[memsearch] ${warning}`)
          if (warnOnce) captureWarnings.add(warning)
        }
        body = `- Memory summary unavailable: ${reason}; transcript content was omitted. Use the transcript anchor for progressive disclosure.`
      }
    }
    writeCapture(memoryDir, body, sessionId, turn, dbPath)
    // Index right after the write so the memory is searchable by the next
    // session (or by this one's later turns) instead of waiting for a future
    // boot-time index. The index is idempotent via chunk_hash dedup.
    const collection = resolveCollection(projectDir)
    if (collection && hasMemoryFiles(memoryDir)) {
      indexMemory(ctx, memsearchCmd, memoryDir, collection, projectDir, opts.milvusUri)
    }
```

</details>

**依据 2 · 源码核查**：[plugins/dsh/index.js:595-618](https://github.com/zilliztech/memsearch/blob/8ec6d1a4d5b8788953fcc681510e8390f6fed961/plugins/dsh/index.js#L595-L618)

网页请求入队，不代替审核。

<details>
<summary>查看原文（24行）</summary>

```text
    handler: async (req, res) => {
      if (req.method !== 'POST') return sendJson(res, 405, { error: 'method not allowed' })
      const body = await readJsonBody(req)
      const { sessionId, name, action } = body
      if (!name || (action !== 'review' && action !== 'install')) {
        return sendJson(res, 400, { error: 'name and action (review|install) are required' })
      }
      if (action === 'review') {
        // Non-blocking: queue a user message into the live agent's inbox.
        // The agent picks it up on the next turn (never interrupts a running
        // turn, never asks the human via a blocking dialog).
        const agent = ctx.agents?.get?.(sessionId)
        if (!agent) {
          return sendJson(res, 404, { error: `no live agent for session ${sessionId}` })
        }
        const text =
          `[memsearch] Skill candidate "${name}" is ready for review.\n\n` +
          `Read the candidate at .memsearch/skill-candidates/${name}/ (SKILL.md plus meta.json), ` +
          `verify it against the cited memory journals, decide whether it is worth installing, ` +
          `and report your recommendation to the user. Installation stays a manual step: ` +
          `memsearch skills install ${name} --path <dir>.`
        const message = await createMemoryMessage(ctx, text)
        agent.inbox.append('next-turn', message)
        return sendJson(res, 200, { ok: true, action, name, injected: true })
```

</details>

#### 缺口

- 未实测依赖失败和浏览器状态。
  **影响**：不能核实后台恢复、候选质量或费用。
  **进一步探讨**：对合成资料模拟总结失败并核对日志和实际回答。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 何时比手动项目日志更值得试用？

**研究主题**：采用判断、新假设与验证

#### 完整回答

在两个独立项目各保存相似但不同的资料事实，用人工项目日志与插件分别恢复。评审引用原文、错误混入和更新时间，同时记录二次调用和合并时间。结果不能溯源时保留人工日志。可验证把索引条目上标出摘要可用与原文版本是否减少误认。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/dsh/index.js:1292-1301](https://github.com/zilliztech/memsearch/blob/8ec6d1a4d5b8788953fcc681510e8390f6fed961/plugins/dsh/index.js#L1292-L1301)

回忆入口适合单独对照。

<details>
<summary>查看原文（10行）</summary>

```text
      if (step !== 1) return decision

      const memoryDir = memoryDirFor(projectDirFor(agent.session))
      if (!hasMemoryFiles(memoryDir)) return decision

      const memoryMessage = await createMemoryMessage(ctx, RECALL_HINT)
      return {
        ...decision,
        messages: [...decision.messages, memoryMessage],
      }
```

</details>

**依据 2 · 源码核查**：[plugins/dsh/index.js:1333-1363](https://github.com/zilliztech/memsearch/blob/8ec6d1a4d5b8788953fcc681510e8390f6fed961/plugins/dsh/index.js#L1333-L1363)

失败说明和索引顺序可用于排查。

<details>
<summary>查看原文（31行）</summary>

```text
        const summary = await summarizeTurn(ctx, opts, render, projectDir)
        if (summary) {
          body = summary
        } else {
          ctx.logger.warn('[memsearch] summarizer returned empty output; wrote unavailable note')
          body = '- Memory summary unavailable: summarizer returned empty output. Use the transcript anchor for progressive disclosure.'
        }
      } catch (error) {
        // Collapse newlines so the reason stays a single `- ` bullet in the
        // daily file (summarize.py stderr can span lines).
        const reason = String(error.message).replace(/\s+/g, ' ').trim()
        const missingCredential = opts.summarizeMode === 'dsh-headless' && /\bMISSING_CREDENTIAL\b/.test(reason)
        const warning = missingCredential
          ? 'DSH headless reported MISSING_CREDENTIAL. Use memory-config to check summary credentials.'
          : `summarization failed (${reason}); wrote unavailable note`
        const warnOnce = missingCredential || error.code === 'MEMSEARCH_DEPENDENCY_MISSING'
        if (!warnOnce || !captureWarnings.has(warning)) {
          ctx.logger.warn(`[memsearch] ${warning}`)
          if (warnOnce) captureWarnings.add(warning)
        }
        body = `- Memory summary unavailable: ${reason}; transcript content was omitted. Use the transcript anchor for progressive disclosure.`
      }
    }
    writeCapture(memoryDir, body, sessionId, turn, dbPath)
    // Index right after the write so the memory is searchable by the next
    // session (or by this one's later turns) instead of waiting for a future
    // boot-time index. The index is idempotent via chunk_hash dedup.
    const collection = resolveCollection(projectDir)
    if (collection && hasMemoryFiles(memoryDir)) {
      indexMemory(ctx, memsearchCmd, memoryDir, collection, projectDir, opts.milvusUri)
    }
```

</details>

#### 缺口

- 无个体使用或真实文档复盘。
  **影响**：试用前仍需受控比对。
  **进一步探讨**：对照三条正确事实和一条中断产生的未知记录。

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
