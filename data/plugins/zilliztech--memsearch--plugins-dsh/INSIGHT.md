# MemSearch DSH 跨会话记忆

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[b20fc10](https://github.com/zilliztech/memsearch/tree/b20fc107556f7ebe92ab8aa8bc8cad8c45a729bf/plugins/dsh)

<!-- BEGIN META -->
[![GitHub ★ 2,971](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2%2C971&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zilliztech/memsearch) [![npm 30d 39,943](https://img.shields.io/static/v1?label=npm+30d&message=39%2C943&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@zilliz/memsearch-dsh) [![最新发布 2026-11-30](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-30&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@zilliz/memsearch-dsh)
<!-- END META -->

> **功能**：从 DSH 会话捕获项目记忆，按需读回摘要和原会话，附候选技能审阅。

> **亮点**：保留从摘要返回原对话的路径，增加可调摘要超时和维护锁。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：已写日记、召回可见与失败可恢复是不同状态。[Q02](#research-q02)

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
  - [Q01 · 跨会话回忆怎样回到当前项目？](#detail-section-11)
  - [Q02 · 摘要、日记和索引在新版如何失败？](#detail-section-12)
  - [Q03 · 维护锁和网页响应各证明什么？](#detail-section-13)
  - [Q04 · 怎样验证失败占位和升级成本？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在同项目多个会话中反复回顾已记录决策。

手写项目笔记和人工搜索旧会话。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 捕获 | 把会话写入项目日记 | 配置可关闭 |
| 召回 | 搜索与原文回读 | 依赖索引、会话锚点 |
| 候选审阅 | 在 Web 提交审阅 | 需要宿主连接和活会话 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH | 必需 | 加载插件 | 退回原会话 |
| MemSearch 与索引 | 召回必需 | 索引及查询 | 日记可查但召回失败 |
| 摘要后端 | 摘要必需 | 概括对话 | 可关闭，保留渲染文本 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 建档 | 在独立项目写入一条决策 | 可找到日记 |
| 读回 | 新会话查找同一决策 | 核索引并回原文 |
| 复核 | 检查失败状态 | 保留人工路径 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 启动 | 索引与工具链 | 确定项目目录和权限 | 配置未实测 |
| 持续 | 模型、索引、文本保留 | 人工核对来源 | 费用按实际记录 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 召回 | 摘要与原文锚点相连 | 真实命中和串项目边界 |
| 诊断 | 有超时与失败占位 | 自动补修未建立 |

> **思考**：已写日记、召回可见与失败可恢复是不同状态。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：保留从摘要返回原对话的路径，增加可调摘要超时和维护锁。[Q01](#research-q01) [Q02](#research-q02)

新超时与维护锁缩小部分故障影响。项目集合、摘要、索引与网页回执各有边界。

<a id="detail-section-5"></a>

### 1.4 主要限制

已写日记、召回可见与失败可恢复是不同状态。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

用无敏感内容试运行，首次决策仍回原文核查。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码确认执行路径，未运行宿主、CLI、模型或索引后端。

- 已检查：作者 README、包清单、源码路径 plugins/dsh/index.js、plugins/dsh/scripts/parse-transcript.py、src/memsearch/maintenance.py、plugins/dsh/cordis.patch.yml 及固定范围 inventory；组件：plugins/dsh。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅固定子组件及维护依赖的静态研究。
- 下一步：两项目不同决策样本，分析摘要失败和索引失败。

**分析版本**

- **仓库**：[zilliztech/memsearch](https://github.com/zilliztech/memsearch)
- **版本号**：0.1.12（[固定提交 b20fc10](https://github.com/zilliztech/memsearch/tree/b20fc107556f7ebe92ab8aa8bc8cad8c45a729bf)）
- **版本日期**：2026-11-30（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

以同一锚点修复失败占位并回读，比较产生重复及丢失的频次。[Q04](#research-q04)

两项目不同决策样本，分析摘要失败和索引失败。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 3 | 2314 | 1733 | 464 | — |
| .md | source | 17 | 1387 | — | — | 8949 |
| .js | test | 10 | 2502 | 2299 | 92 | — |
| .mjs | example | 1 | 38 | 35 | 2 | — |

</details>

**活跃度**

[![近30天关闭 24](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=24&color=737b86&logo=github)](https://github.com/zilliztech/memsearch/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z)

暂未获取：Issue 未关闭、近30天新建。

统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：复查新旧 DSH 子包的捕获、搜索、审阅与恢复，限定实际采用条件。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 跨会话回忆怎样回到当前项目？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

先按会话项目解析范围和集合，首步存在记忆文件时只注入调用提示，模型再主动选择使用 recall 技能。团队反复核对过往决策时值得试用，原日志锚点仍是确认摘要的依据。新版回忆技能及解析脚本有修改，注册、首步提示和检索链保留。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/dsh/index.js:1089-1121](https://github.com/zilliztech/memsearch/blob/b20fc107556f7ebe92ab8aa8bc8cad8c45a729bf/plugins/dsh/index.js#L1089-L1121)

技能渲染使用当前项目路径和集合。

<details>
<summary>查看原文（33行）</summary>

```text
function registerMemoryRecallSkill(ctx, opts, memsearchCmd, bootProjectDir) {
  const skillPath = join(PLUGIN_DIR, 'skills', 'memory-recall', 'SKILL.md')
  let content
  try {
    content = readFileSync(skillPath, 'utf-8')
  } catch (error) {
    ctx.logger.warn(`[memsearch] could not read memory-recall skill: ${error.message}`)
    return
  }
  const agentName = opts.agentName
  const render = (projectDir) => content
    .replace(/^﻿?---[\s\S]*?---\s*/u, '') // strip optional YAML frontmatter
    .replace(/^<!--[\s\S]*?-->\s*/u, '') // strip the human-facing metadata comment
    .replaceAll('{{AGENT_NAME}}', agentName)
    .replaceAll('{{MEMSEARCH_CMD}}', commandForSkill(memsearchCmd))
    .replaceAll('{{PYTHON_CMD}}', commandForSkill(detectPythonCmd() || ['python3']))
    .replaceAll('{{PLUGIN_DIR}}', PLUGIN_DIR)
    .replaceAll('{{PROJECT_DIR}}', projectDir)
    .replaceAll('{{COLLECTION}}', deriveCollection(projectDir))
    .replaceAll('{{MILVUS_FLAG}}', opts.milvusUri ? `--milvus-uri "${opts.milvusUri}" ` : '')
  const metadata = {
    name: 'memory-recall',
    description:
      'Search memsearch persistent memory for context relevant to the user\'s question. ' +
      'Use when the question could benefit from past sessions, decisions, or work in this project.',
    whenToUse:
      'The user references past work, asks what was done before, or the task could reuse ' +
      'earlier context. Cheap to check; costs one index search.',
    source: 'runtime',
    provider: 'memsearch',
    invocation: { modelInvocable: true, userInvocable: true },
  }
  ctx.skills.registerProvider(() => ({
```

</details>

**依据 2 · 源码核查**：[plugins/dsh/index.js:1278-1301](https://github.com/zilliztech/memsearch/blob/b20fc107556f7ebe92ab8aa8bc8cad8c45a729bf/plugins/dsh/index.js#L1278-L1301)

首步、项目记忆存在、注入启用时才添加提示。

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

**依据 3 · 源码核查**：[plugins/dsh/scripts/parse-transcript.py:207-222](https://github.com/zilliztech/memsearch/blob/b20fc107556f7ebe92ab8aa8bc8cad8c45a729bf/plugins/dsh/scripts/parse-transcript.py#L207-L222)

可按目标 turn 与邻近范围读回。

<details>
<summary>查看原文（16行）</summary>

```text

    if args.turn is not None:
        index = next((i for i, t in enumerate(turns) if t["turn"] == args.turn), None)
        if index is None:
            print(f"Error: turn {args.turn} not found (turns: {[t['turn'] for t in turns]})", file=sys.stderr)
            return 1
        lo = max(0, index - args.context)
        hi = min(len(turns), index + args.context + 1)
        selected = turns[lo:hi]
    else:
        selected = turns[-max(1, args.limit) :]

    header = f"Session {session_id or '(unknown)'}"
    blocks = [_render_turn(turn) for turn in selected]
    print(f"# {header}\n")
    print("\n\n".join(blocks))
```

</details>

#### 缺口

- 真实多项目隔离与召回准确率未测
  **影响**：相似项目的决策容易混淆
  **进一步探讨**：用相互冲突的无敏感项目样本观察结果与锚点

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 摘要、日记和索引在新版如何失败？

**研究主题**：功能与机制、缺陷与关键质疑、效果与总成本、依赖、兼容与流程

#### 完整回答

捕获队列在同进程串行，写前按会话与 turn 去重。摘要超时可配置并受正整数范围约束，两个摘要路径都应用同一数值，失败分支会把失败说明连同原会话锚点写盘，之后才启动异步索引。摘要失败后的正常重放因锚点存在而提前返回。禁摘要时写入渲染文本，费用来源由原来的摘要与检索变成原文存储、索引和人工核对。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/dsh/index.js:1220-1229](https://github.com/zilliztech/memsearch/blob/b20fc107556f7ebe92ab8aa8bc8cad8c45a729bf/plugins/dsh/index.js#L1220-L1229)

新增合法超时配置检查。

<details>
<summary>查看原文（10行）</summary>

```text
    captureEnabled: config.captureEnabled !== false,
    injectEnabled: config.injectEnabled !== false,
    summarizeEnabled: config.summarizeEnabled !== false,
    summarizeMode: config.summarizeMode,
  }
  const summarizeTimeoutMs = config.summarizeTimeoutMs
  // Node timers accept integer milliseconds through the signed 32-bit limit.
  if (Number.isInteger(summarizeTimeoutMs) && summarizeTimeoutMs > 0 && summarizeTimeoutMs <= 2147483647) {
    opts.summarizeTimeoutMs = summarizeTimeoutMs
  }
```

</details>

**依据 2 · 源码核查**：[plugins/dsh/index.js:973-982](https://github.com/zilliztech/memsearch/blob/b20fc107556f7ebe92ab8aa8bc8cad8c45a729bf/plugins/dsh/index.js#L973-L982)

自定义模型应用超时。

<details>
<summary>查看原文（10行）</summary>

```text
  const child = spawnCommand(python, args, {
    cwd: projectDir,
    detached: process.platform !== 'win32',
  })
  return collectSummarizerChild(child, {
    input: sanitizeSurrogates(render),
    timeoutMs: opts.summarizeTimeoutMs ?? SUMMARIZE_TIMEOUT_MS,
    timeoutMessage: 'summarization timed out',
    exitMessage: 'summarize.py exited with status',
  })
```

</details>

**依据 3 · 源码核查**：[plugins/dsh/index.js:1040-1052](https://github.com/zilliztech/memsearch/blob/b20fc107556f7ebe92ab8aa8bc8cad8c45a729bf/plugins/dsh/index.js#L1040-L1052)

headless 摘要应用同一上限。

<details>
<summary>查看原文（13行）</summary>

```text
    const child = spawnCommand(dshCmd, args, {
      cwd: projectDir,
      env: { ...process.env, MEMSEARCH_DSH_SUMMARIZE: '1' },
      detached: process.platform !== 'win32',
      // collectSummarizerChild writes and closes piped input immediately.
      stdio: [useStdin ? 'pipe' : 'ignore', 'pipe', 'pipe'],
    })
    return collectSummarizerChild(child, {
      input: useStdin ? task : undefined,
      timeoutMs: opts.summarizeTimeoutMs ?? SUMMARIZE_TIMEOUT_MS,
      timeoutMessage: 'dsh headless summarization timed out',
      exitMessage: 'dsh headless summarize exited with status',
    })
```

</details>

**依据 4 · 源码核查**：[plugins/dsh/index.js:1320-1355](https://github.com/zilliztech/memsearch/blob/b20fc107556f7ebe92ab8aa8bc8cad8c45a729bf/plugins/dsh/index.js#L1320-L1355)

以锚点去重并写摘要失败信息。

<details>
<summary>查看原文（36行）</summary>

```text
  const processTurn = async (session, turnEndEvent) => {
    const projectDir = projectDirFor(session)
    const render = renderTurn(session, turnEndEvent)
    if (!render) return
    const sessionId = session.id
    const turn = turnEndEvent.data.turn
    const dbPath = sessionLogPath(ctx, session)
    const memoryDir = memoryDirFor(projectDir)
    if (captureExists(memoryDir, sessionId, turn)) return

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
```

</details>

**依据 5 · 源码核查**：[plugins/dsh/index.js:1356-1371](https://github.com/zilliztech/memsearch/blob/b20fc107556f7ebe92ab8aa8bc8cad8c45a729bf/plugins/dsh/index.js#L1356-L1371)

写盘后独立启动索引。

<details>
<summary>查看原文（16行）</summary>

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
        enqueueCapture(() => processTurn(session, event))
      } catch (error) {
```

</details>

#### 缺口

- 后台索引完成与摘要失败补修未实测
  **影响**：日记存在时索引仍可能旧或缺
  **进一步探讨**：单独观察索引回执和原锚点

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 维护锁和网页响应各证明什么？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

新版维护按项目根、平台与任务尝试取文件锁，已锁时跳过。此锁覆盖维护任务，捕获仍走进程队列和既有锚点。Web 委托宿主连接进行拒绝判定，缺连接返回 503。审阅追加到活代理下一轮，没代理时返回 404。安装响应 started 确认后台启动意图，仍要核对目标技能文件及其宿主可见性。

#### 证据与依据

**依据 1 · 源码核查**：[src/memsearch/maintenance.py:94-106](https://github.com/zilliztech/memsearch/blob/b20fc107556f7ebe92ab8aa8bc8cad8c45a729bf/src/memsearch/maintenance.py#L94-L106)

维护前进行到期判断与分任务抢锁。

<details>
<summary>查看原文（13行）</summary>

```text
        digest = _input_digest(input_dir)
        state_key = f"{platform}.{task_name}"
        task_state = state.get(state_key, {})
        due, reason = _is_due(task_cfg, task_state, digest, force)
        if not due:
            results.append(MaintenanceResult(task=task_name, action="skip", reason=reason, skipped=True))
            continue

        lock_path = mem_root / f".maintenance-{platform}-{task_name}.lock"
        with _file_lock(lock_path) as locked:
            if not locked:
                results.append(MaintenanceResult(task=task_name, action="locked", skipped=True))
                continue
```

</details>

**依据 2 · 源码核查**：[plugins/dsh/index.js:530-543](https://github.com/zilliztech/memsearch/blob/b20fc107556f7ebe92ab8aa8bc8cad8c45a729bf/plugins/dsh/index.js#L530-L543)

委托宿主连接执行鉴权。

<details>
<summary>查看原文（14行）</summary>

```text
  const registerAuthenticatedRoute = (route) => webServer.register({
    ...route,
    handler: (req, res) => {
      let rejection
      try {
        // The connection service mounts after this plugin. Resolve it for each
        // request and reuse DSH's authentication and Host/Origin policy.
        const connection = ctx.get('connection')
        rejection = typeof connection?.requestRejection === 'function'
          ? connection.requestRejection({ headers: req.headers })
          : 503
      } catch {
        rejection = 503
      }
```

</details>

**依据 3 · 源码核查**：[plugins/dsh/index.js:602-636](https://github.com/zilliztech/memsearch/blob/b20fc107556f7ebe92ab8aa8bc8cad8c45a729bf/plugins/dsh/index.js#L602-L636)

审阅排队和后台安装采用不同回执。

<details>
<summary>查看原文（35行）</summary>

```text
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
      }
      // install: background `memsearch skills install` to the resolved target.
      // Detached + unref so the install survives the DSH process; the
      // skill-filesystem watcher picks up the new SKILL.md automatically.
      const projectDir = await projectDirForSession(sessionId)
      const target = resolveSkillInstallTarget(memsearchCmd, projectDir)
      const child = execCommand(memsearchCmd, ['skills', 'install', name, '--path', target], {
        cwd: projectDir,
        timeout: 60000,
        maxBuffer: 4 * 1024 * 1024,
        detached: true,
        stdio: 'ignore',
        env: { ...process.env, MEMSEARCH_NO_WATCH: '1' },
      }, (error) => {
        if (error) ctx.logger.warn(`[memsearch] skill install failed: ${error.message}`)
      })
      child.unref()
      return sendJson(res, 200, { ok: true, action, name, started: true, target })
```

</details>

**依据 4 · 源码核查**：[plugins/dsh/index.js:1377-1403](https://github.com/zilliztech/memsearch/blob/b20fc107556f7ebe92ab8aa8bc8cad8c45a729bf/plugins/dsh/index.js#L1377-L1403)

定时及会话释放触发维护。

<details>
<summary>查看原文（27行）</summary>

```text
  // Maintenance (PROJECT.md / USER.md upkeep, memory-to-skill distillation)
  // runs when a session is disposed (`session/disposed`), mirroring the other
  // platform plugins' session-end triggers. The runner is a due-state machine,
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
```

</details>

#### 缺口

- 跨进程维护和真实宿主隔离未测试
  **影响**：锁冲突与账户权限需现场确认
  **进一步探讨**：记录不同活动会话及并发维护的结果

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样验证失败占位和升级成本？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

选一个非敏感项目决策，查捕获正文、索引命中和原锚点，再用模拟短超时与索引失败观察是否可分别恢复。升级增加超时控制和维护锁，现有相同锚点仍阻止正常重放改写失败占位。待验证设计可以以该锚点关联补修需求，避免覆盖已有正确日记，然后核对索引命中。若对话外发、存放路径或读回与预期不符，就停自动捕获，经原日志复核。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/dsh/cordis.patch.yml:19-26](https://github.com/zilliztech/memsearch/blob/b20fc107556f7ebe92ab8aa8bc8cad8c45a729bf/plugins/dsh/cordis.patch.yml#L19-L26)

捕获、提示、摘要和超时可单独配置。

```text
        # Optional overrides — see README.md for the full set. Everything else
        # (summarize provider/model, Milvus, collection, memory dir) comes from
        # memsearch config / environment, mirroring the other platform plugins.
        #   captureEnabled (bool, default true)   — capture completed turns
        #   injectEnabled (bool, default true)    — remind the agent to use memory-recall
        #   summarizeEnabled (bool, default true) — summarize turns before writing
        #   summarizeTimeoutMs (integer, default 30000) — per-turn timeout in ms
        #       1–2147483647; e.g. 120000 for slower models. Invalid values use the default.
```

**依据 2 · 源码核查**：[plugins/dsh/index.js:1320-1355](https://github.com/zilliztech/memsearch/blob/b20fc107556f7ebe92ab8aa8bc8cad8c45a729bf/plugins/dsh/index.js#L1320-L1355)

失败占位与正常文稿共用锚点去重。

<details>
<summary>查看原文（36行）</summary>

```text
  const processTurn = async (session, turnEndEvent) => {
    const projectDir = projectDirFor(session)
    const render = renderTurn(session, turnEndEvent)
    if (!render) return
    const sessionId = session.id
    const turn = turnEndEvent.data.turn
    const dbPath = sessionLogPath(ctx, session)
    const memoryDir = memoryDirFor(projectDir)
    if (captureExists(memoryDir, sessionId, turn)) return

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
```

</details>

**依据 3 · 源码核查**：[plugins/dsh/index.js:1356-1363](https://github.com/zilliztech/memsearch/blob/b20fc107556f7ebe92ab8aa8bc8cad8c45a729bf/plugins/dsh/index.js#L1356-L1363)

日记与索引分阶段。

```text
    writeCapture(memoryDir, body, sessionId, turn, dbPath)
    // Index right after the write so the memory is searchable by the next
    // session (or by this one's later turns) instead of waiting for a future
    // boot-time index. The index is idempotent via chunk_hash dedup.
    const collection = resolveCollection(projectDir)
    if (collection && hasMemoryFiles(memoryDir)) {
      indexMemory(ctx, memsearchCmd, memoryDir, collection, projectDir, opts.milvusUri)
    }
```

#### 缺口

- 独立试验没有完成
  **影响**：稳定性、模型费用与人工纠错时间未知
  **进一步探讨**：核账单、记录耗时并比较直接翻原会话

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
