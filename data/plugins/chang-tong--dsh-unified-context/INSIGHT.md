# DSH Unified Context

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[108a5f0](https://github.com/Chang-Tong/dsh-unified-context/tree/108a5f09a151754220f66e5e9a0214f98551d802)

<!-- BEGIN META -->
[![GitHub ★ 22](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=22&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Chang-Tong/dsh-unified-context) [![npm 30d 693](https://img.shields.io/static/v1?label=npm+30d&message=693&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-unified-context) [![最新发布 2026-11-09](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-09&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-unified-context)
<!-- END META -->

> **功能**：将其他 Agent 环境中的会话和共享资料接入 DSH，提供操作预览。

> **亮点**：默认有新会话提示，也能用显式命令按来源调用持久化服务。启动事件处理和导入调用是两段，看到提示不代表已有内容被写入。 见 [Q01](#research-q01)。

> **主要限制**：会话材料共享命令先构造上下文与记忆规划，预览只返回文本。应用分两次执行和逐项报告失败，不能据整体成功文案判断每一项已完成。 见 [Q02](#research-q02)。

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
  - [Q01 · 维护者如何启动一次迁移？](#detail-section-11)
  - [Q02 · 链接预览和应用如何区分？](#detail-section-12)
  - [Q03 · 计划任务是否一导入就执行？](#detail-section-13)
  - [Q04 · 怎样衡量降低搬迁成本的范围？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：使用多个 Agent 环境的维护者迁移一项有权处理的项目

人工挑选会话与上下文文件再在 DSH 建立关联

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | 用户命令 | 导入会话、资料和计划任务。 | 现场调度可用性未知 | 
 | 事件监听 | 新会话可提示。 | 现场调度可用性未知 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | 宿主与相关资源 | 必需 | 宿主会话、用户询问及特定源格式，可写目标和独立备份 | 回人工挑选会话与上下文文件再在 DSH 建立关联 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 选择任务 | 使用多个 Agent 环境的维护者迁移一项有权处理的项目 | 固定插件载入 | 
 | 对照 | 先核对一个样本的可读性、重复导入和分支失败 | 保留人工路径 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | 宿主会话、用户询问及特定源格式，可写目标和独立备份 | 验收入口 | 实际时间未知 | 
 | 持续 | 会话材料共享命令先构造上下文与记忆规划，预览只返回文本。应用分两次执行和逐项报告失败，不能据整体成功文案判断每一项已完成。 | 观察实际收益 | 耗时待测 | 
 | 退出 | 人工挑选会话与上下文文件再在 DSH 建立关联 | 核对现场状态 | 可独立走人工 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 主要任务 | 用户命令处理会话导入、上下文链接和调度迁移 | 整体迁移和退出成本未知 |

> **思考**：会话材料共享命令先构造上下文与记忆规划，预览只返回文本。应用分两次执行和逐项报告失败，不能据整体成功文案判断每一项已完成。 见 [Q02](#research-q02)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：默认有新会话提示，也能用显式命令按来源调用持久化服务。启动事件处理和导入调用是两段，看到提示不代表已有内容被写入。 见 [Q01](#research-q01)。

命令和规划表达默认希望暂停。写入时先调用宿主创建，创建请求没有 active 字段。规划未选激活且返回任务 ID 时，再调用编辑请求暂停。编辑失败会记为失败，但任务可能已创建；没有 ID 时可能仍输出由规划意图生成的「paused」。初始状态、两步之间是否触发、实际暂停是否生效都须在宿主核对。状态无法核对就停用任务迁移，保留经人工确认的源端安排。 见 [Q03](#research-q03)。

<a id="detail-section-5"></a>

### 1.4 主要限制

会话材料共享命令先构造上下文与记忆规划，预览只返回文本。应用分两次执行和逐项报告失败，不能据整体成功文案判断每一项已完成。 见 [Q02](#research-q02)。

<a id="detail-section-6"></a>

### 1.5 使用建议

需要迁移获准项目历史的维护者可观察一次小范围导入。比人工搬运多会话来源适配、共享链接预览和任务迁移预览。写入状态、源数据权限或退回方式未确认时沿用人工迁移。 见 [Q04](#research-q04)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核对固定源码中的入口、行为与限制，实际运行待验证。

- 已检查：作者 README、包清单、源码路径 plugin/automations-import.mjs、plugin/import-service.mjs、plugin/index.mjs 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定选中根包；限报告列出的能力。
- 下一步：先核对一个样本的可读性、重复导入和分支失败

**分析版本**

- **仓库**：[Chang-Tong/dsh-unified-context](https://github.com/Chang-Tong/dsh-unified-context)
- **版本号**：0.5.0（[固定提交 108a5f0](https://github.com/Chang-Tong/dsh-unified-context/tree/108a5f09a151754220f66e5e9a0214f98551d802)）
- **版本日期**：2026-11-09（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

先核对一个样本的可读性、重复导入和分支失败 见 [Q04](#research-q04)。

先核对一个样本的可读性、重复导入和分支失败

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 8 | 1095 | — | — | 13648 |
| .mjs | source | 26 | 5726 | 4580 | 817 | — |
| .js | source | 1 | 150 | 141 | 9 | — |
| .mts | source | 4 | 324 | 240 | 61 | — |
| .ts | source | 1 | 57 | 34 | 19 | — |
| .tsx | source | 1 | 111 | 87 | 15 | — |
| .ts | test | 12 | 1419 | 1185 | 82 | — |
| .tsx | test | 2 | 141 | 112 | 13 | — |

</details>

**活跃度**

[![Issue 未关闭 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=3&color=737b86&logo=github)](https://github.com/Chang-Tong/dsh-unified-context/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/Chang-Tong/dsh-unified-context/issues?q=is%3Aissue+created%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Chang-Tong/dsh-unified-context/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：使用多个 Agent 环境的维护者迁移一项有权处理的项目能否通过固定入口完成该任务？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 维护者如何启动一次迁移？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

默认有新会话提示，也能用显式命令按来源调用持久化服务。启动事件处理和导入调用是两段，看到提示不代表已有内容被写入。

#### 证据与依据

**依据 1 · 源码核查**：[plugin/index.mjs:155-179](https://github.com/Chang-Tong/dsh-unified-context/blob/108a5f09a151754220f66e5e9a0214f98551d802/plugin/index.mjs#L155-L179)

提示条件及命令路径。

<details>
<summary>查看原文（25行）</summary>

```text
export function apply(ctx, config = {}) {
  const defaults = { ...defaultOptions(), ...(config ?? {}) }

  // 会话开始时主动询问：仅全新顶层会话（startup）、带 cwd、有未导入数据时才问；
  // 用户拒绝或导入完成后该项目不再询问（状态记录在 $DSH_HOME 状态文件）。
  if (defaults.offerOnStart !== false) {
    ctx.effect(function* () {
      ctx.on('agent/session-start', ({ agent, source }) => {
        if (source !== 'startup') return
        void maybeOfferMigration(ctx, agent, defaults)
      })
    }, 'dsh-unified-context session-start migration offer')
  }

  const run = async (source, input) => {
    const options = resolveOptions(input, defaults)
    const lines = await importSessions(ctx.sessionPersistence, source, options)
    return { kind: 'success', text: lines.join('\n') }
  }

  ctx.commands.register({
    name: 'import-pi',
    description: 'Import pi sessions (chat history) into dsh (re-runs skip existing)',
    input: { hint: '[--limit N] [--project 子串] [--since ISO|ms] [--no-tools] [--tool-truncate N]' },
    handler: invocation => run('pi', parseInput(invocation.rawInput)),
```

</details>

**依据 2 · 源码核查**：[plugin/import-service.mjs:178-190](https://github.com/Chang-Tong/dsh-unified-context/blob/108a5f09a151754220f66e5e9a0214f98551d802/plugin/import-service.mjs#L178-L190)

会话跳过分支。

<details>
<summary>查看原文（13行）</summary>

```text
  let skipped = 0
  let empty = 0
  for (const candidate of selected) {
    if (existing.has(candidate.id)) {
      skipped += 1
      continue
    }
    let messages
    let sourceTitle
    if (source === 'pi') {
      const parsed = parsePiSession(candidate.file)
      if (parsed.header.createdAt !== undefined) candidate.createdAt = parsed.header.createdAt
      messages = parsed.messages
```

</details>

#### 缺口

- 旧格式兼容未知
  **影响**：人工选一项获准材料
  **进一步探讨**：比较来源筛选和结果回执

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 链接预览和应用如何区分？

**研究主题**：功能与机制、缺陷与关键质疑

#### 完整回答

会话材料共享命令先构造上下文与记忆规划，预览只返回文本。应用分两次执行和逐项报告失败，不能据整体成功文案判断每一项已完成。

#### 证据与依据

**依据 1 · 源码核查**：[plugin/index.mjs:210-233](https://github.com/Chang-Tong/dsh-unified-context/blob/108a5f09a151754220f66e5e9a0214f98551d802/plugin/index.mjs#L210-L233)

先预览及两段写入。

<details>
<summary>查看原文（24行）</summary>

```text
  ctx.commands.register({
    name: 'link-context',
    description: 'Share ONE context (AGENTS.md/CODEBUDDY.md, skills) across dsh/codex/claude/pi/opencode/WorkBuddy with symlinks — never copies',
    input: { hint: '[--project DIR] [--dry-run] [--push] [--memory=authority|merge|off] [--authority=<harness>]' },
    handler: async (invocation) => {
      const flags = parseFlags(invocation.rawInput)
      const projectDir = typeof flags.project === 'string' ? flags.project : await sessionCwd(ctx, invocation.agent)
      const plan = planContext(resolveContextLayout({ projectDir, pushSkills: flags.push === true }))
      const memoryPlan = planMemory(resolveMemoryLayout({ projectDir }), {
        mode: typeof flags.memory === 'string' ? flags.memory : defaults.memoryMode,
        authority: typeof flags.authority === 'string' ? flags.authority : undefined,
      })
      const lines = [...renderContextPlan(plan), ...renderMemoryPlan(memoryPlan)]
      if (flags['dry-run'] === true) {
        lines.push('[context] dry run: nothing was written')
        return { kind: 'success', text: lines.join('\n') }
      }
      const result = applyContextPlan(plan)
      lines.push(`[context] applied ${result.applied.length} of ${plan.actions.length} change(s); ${result.failed.length} failed`)
      for (const failure of result.failed) lines.push(`  [failed] ${failure.path}: ${failure.error}`)
      const memoryResult = applyMemoryPlan(memoryPlan)
      lines.push(`[memory] applied ${memoryResult.applied.length} of ${memoryPlan.actions.length} change(s); ${memoryResult.failed.length} failed`)
      for (const failure of memoryResult.failed) lines.push(`  [failed] ${failure.path}: ${failure.error}`)
      return { kind: 'success', text: lines.join('\n') }
```

</details>

#### 缺口

- 部分完成的实操恢复未知
  **影响**：独立备份和手工复核
  **进一步探讨**：用无敏样本查计划与应用清单是否一致

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 计划任务是否一导入就执行？

**研究主题**：依赖、兼容与流程、工程质量与复用

#### 完整回答

命令和规划表达默认希望暂停。写入时先调用宿主创建，创建请求没有 active 字段。规划未选激活且返回任务 ID 时，再调用编辑请求暂停。编辑失败会记为失败，但任务可能已创建；没有 ID 时可能仍输出由规划意图生成的「paused」。初始状态、两步之间是否触发、实际暂停是否生效都须在宿主核对。状态无法核对就停用任务迁移，保留经人工确认的源端安排。

#### 证据与依据

**依据 1 · 源码核查**：[plugin/index.mjs:237-245](https://github.com/Chang-Tong/dsh-unified-context/blob/108a5f09a151754220f66e5e9a0214f98551d802/plugin/index.mjs#L237-L245)

命令及启用选项。

```text
  ctx.commands.register({
    name: 'import-automations',
    description: 'Migrate Codex + WorkBuddy automations into dsh scheduled tasks (imported paused by default)',
    input: { hint: '[--only id] [--exclude id] [--activate] [--timezone Asia/Shanghai] [--dry-run]' },
    handler: async (invocation) => {
      const flags = parseFlags(invocation.rawInput)
      const result = await importAutomations(ctx, automationOptions(defaults, flags), invocation.agent.session.id)
      return { kind: 'success', text: result.lines.join('\n') }
    },
```

**依据 2 · 源码核查**：[plugin/automations-import.mjs:48-60](https://github.com/Chang-Tong/dsh-unified-context/blob/108a5f09a151754220f66e5e9a0214f98551d802/plugin/automations-import.mjs#L48-L60)

计划及预览分支。

<details>
<summary>查看原文（13行）</summary>

```text
  const plan = planAutomations({ ...options, dryRun: options.dryRun === true }, importedSessions)
  if (schedule === undefined) {
    lines.push('[automations] schedule service is not loaded; nothing was created')
    lines.push(...renderAutomationPlan(plan))
    return { lines, created: 0, skipped: 0, failed: 0, plan }
  }
  if (options.dryRun === true) {
    lines.push(...renderAutomationPlan(plan))
    lines.push('[automations] dry run: nothing was created')
    return { lines, created: 0, skipped: 0, failed: 0, plan }
  }

  const existing = new Map()
```

</details>

**依据 3 · 源码核查**：[plugin/automations-import.mjs:88-103](https://github.com/Chang-Tong/dsh-unified-context/blob/108a5f09a151754220f66e5e9a0214f98551d802/plugin/automations-import.mjs#L88-L103)

先创建且没有 active 字段，有 ID 时才另请求暂停，回执与失败边界。

<details>
<summary>查看原文（16行）</summary>

```text
      const task = await schedule.create({
        title: item.title,
        prompt: item.prompt,
        timing: item.timing,
        target: item.target,
      }, actorSessionId)
      const id = task?.id ?? task?.record?.id
      if (item.active !== true && id !== undefined) {
        await schedule.edit({ id, action: 'update', patch: { active: false } }, actorSessionId)
      }
      created += 1
      lines.push(`  [created] ${item.sourceId}: "${item.title}" (${item.active ? 'active' : 'paused'})`)
      for (const warning of item.warnings) lines.push(`      ! ${warning}`)
    } catch (error) {
      failed += 1
      lines.push(`  [failed] ${item.sourceId}: ${error?.message ?? error}`)
```

</details>

#### 缺口

- 宿主任务初始 active、创建后到暂停之间是否触发、缺 ID 或编辑失败后任务状态
  **影响**：若无法核对目的端实际状态，停用任务迁移并回人工确认源端安排
  **进一步探讨**：只做无写入预览，获准验收时另行核对目的端的任务状态及是否已有触发记录

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样衡量降低搬迁成本的范围？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

在隔离测试目录一次验证会话导入和可重入，比较人工登记、实际文件变化、链接及新旧计划的状态。保存独立副本，出现部分写入或任务状态不明时回人工。

#### 证据与依据

**依据 1 · 源码核查**：[plugin/import-service.mjs:219-245](https://github.com/Chang-Tong/dsh-unified-context/blob/108a5f09a151754220f66e5e9a0214f98551d802/plugin/import-service.mjs#L219-L245)

写入和跳过统计。

<details>
<summary>查看原文（27行）</summary>

```text
        ...(candidate.cwd !== undefined ? { cwd: candidate.cwd } : {}),
      })
    } catch (error) {
      // 会话已存在于后端（内存态或磁盘产物）时 create 抛 SessionAlreadyExistsError
      // （"session \"…\" already exists"）；旧版后端消息也含 "already exists"。
      // 按跳过处理，不重复写入。
      const message = String(error?.message ?? error)
      if (message.includes('already exists')) {
        skipped += 1
        existing.add(candidate.id)
        continue
      }
      throw error
    }
    // 当前持久化服务是 handle 制：create 返回独占写句柄，事件经 handle.append 写入；
    // flush 让会话落盘（列表可见），close 释放写所有权。服务本身没有 append(id, events)。
    // 大事件列表分批写，避免后端单批序列化越过 V8 字符串上限。
    try {
      await appendInBatches(handle, events)
      await handle.flush()
    } finally {
      await handle.close()
    }
    imported += 1
    lines.push(`  [imported] ${candidate.id}  ${candidate.cwd ?? '(no cwd)'}  ${messages.length} messages -> ${events.length} events`)
  }
  lines.push(`[${source}] result: imported ${imported}, skipped ${skipped}, empty ${empty}`)
```

</details>

**依据 2 · 源码核查**：[plugin/index.mjs:223-233](https://github.com/Chang-Tong/dsh-unified-context/blob/108a5f09a151754220f66e5e9a0214f98551d802/plugin/index.mjs#L223-L233)

预览与逐项失败回执。

<details>
<summary>查看原文（11行）</summary>

```text
      if (flags['dry-run'] === true) {
        lines.push('[context] dry run: nothing was written')
        return { kind: 'success', text: lines.join('\n') }
      }
      const result = applyContextPlan(plan)
      lines.push(`[context] applied ${result.applied.length} of ${plan.actions.length} change(s); ${result.failed.length} failed`)
      for (const failure of result.failed) lines.push(`  [failed] ${failure.path}: ${failure.error}`)
      const memoryResult = applyMemoryPlan(memoryPlan)
      lines.push(`[memory] applied ${memoryResult.applied.length} of ${memoryPlan.actions.length} change(s); ${memoryResult.failed.length} failed`)
      for (const failure of memoryResult.failed) lines.push(`  [failed] ${failure.path}: ${failure.error}`)
      return { kind: 'success', text: lines.join('\n') }
```

</details>

#### 缺口

- 整体迁移和退出成本未知
  **影响**：保留源项目资料
  **进一步探讨**：先核对一个样本的可读性、重复导入和分支失败

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
