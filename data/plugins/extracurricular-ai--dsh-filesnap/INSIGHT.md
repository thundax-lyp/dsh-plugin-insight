# FileSnap

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[bb21d96](https://github.com/extracurricular-ai/dsh-filesnap/tree/bb21d9666c3ccc6e7c1921ffe74393372b25783b)

<!-- BEGIN META -->
[![GitHub ★ 48](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=48&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/extracurricular-ai/dsh-filesnap) [![npm 30d 1,173](https://img.shields.io/static/v1?label=npm+30d&message=1%2C173&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-filesnap) [![最新发布 2026-10-20](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-20&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-filesnap)
<!-- END META -->

> **功能**：在 DSH 按对话轮次回退已跟踪文件，保留原会话并支持撤销回退。

> **亮点**：把对话轮次和文件预览放在一起，用户可以核对将要写回或删除的文件再决定是否恢复。[Q01](#research-q01)

> **主要限制**：分支仍共享工作区，出现新分支不能证明文件恢复完整。撤销后还需分别核对失败项和归档条件。[Q02](#research-q02)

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
  - [Q01 · 什么被记录，和手工回退有何差别？](#detail-section-11)
  - [Q02 · 新分支等于文件副本吗？](#detail-section-12)
  - [Q03 · 试验和退出代价怎样？](#detail-section-13)
  - [Q04 · 如何识别不完整恢复？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：开发者想回到错误修改之前，同时找回当时的对话位置与文件内容。[Q01](#research-q01)

手工切分支只改变对话，版本管理仍需另找对应文件状态。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 回退预览 | 确认文件范围 | 只含已捕获内容 |
| 撤销回退 | 恢复前一状态 | 依赖可用的撤销记录 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| Node ^22.19 或 ≥24 与 DSH 子进程服务 | 必需 | 调用引擎 | 无法完成恢复 |
| FileSnap 0.5.1+ | 作者要求 | 预览和还原 | 缺预览能力会受阻 |
| 祖先会话及快照 | 继承恢复点所需 | 定位原状态 | 覆盖不完整 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户保留独立备份和配置副本 | 检查默认迁移 |
| 捕获 | 在副本做两轮无关紧要的修改 | 确认预览覆盖 |
| 恢复 | 对照回退和撤销后的内容 | 出错即停并从独立备份恢复 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 引擎和副本空间 | 备份与核对迁移 | 时间未知 |
| 持续使用 | 快照存储和读取 | 查看差异 | 增长率未知 |
| 失败恢复 | 额外恢复空间 | 逐文件核对 | 返工未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 回退 | 复核预览指纹 | 实际文件完整度 |
| 撤销 | 按剩余记录决定归档 | 中断后可恢复性 |

> **思考**：分支仍共享工作区，出现新分支不能证明文件恢复完整。撤销后还需分别核对失败项和归档条件。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把对话轮次和文件预览放在一起，用户可以核对将要写回或删除的文件再决定是否恢复。[Q01](#research-q01)

先检查指纹再恢复，仍无法替代外部写入协调。

<a id="detail-section-5"></a>

### 1.4 主要限制

分支仍共享工作区，出现新分支不能证明文件恢复完整。撤销后还需分别核对失败项和归档条件。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

只在独立副本试用。预览漏项、并发变更或部分失败时停止并以独立备份为准。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已检查宿主接线，真实恢复与迁移结果未验收。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、src/index.ts、src/service.ts、src/commands.ts、README.md、src/config.ts、src/migrations.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：未启动引擎、执行迁移或实际写回文件。
- 下一步：对照三阶段文件摘要和会话归属，记录误判与恢复成本。

**分析版本**

- **仓库**：[extracurricular-ai/dsh-filesnap](https://github.com/extracurricular-ai/dsh-filesnap)
- **版本号**：0.4.2（[固定提交 bb21d96](https://github.com/extracurricular-ai/dsh-filesnap/tree/bb21d9666c3ccc6e7c1921ffe74393372b25783b)）
- **版本日期**：2026-12-14（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可把对话位置、文件差异和撤销状态分列，检查能否减少误判。[Q04](#research-q04)

对照三阶段文件摘要和会话归属，记录误判与恢复成本。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 40 | 2620 | — | — | 35021 |
| .mjs | source | 13 | 719 | 589 | 110 | — |
| .js | source | 1 | 22 | 22 | 0 | — |
| .ts | source | 31 | 5242 | 3358 | 1579 | — |
| .tsx | source | 8 | 604 | 543 | 36 | — |
| .ts | test | 22 | 4269 | 3584 | 351 | — |
| .mjs | test | 2 | 56 | 45 | 10 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/extracurricular-ai/dsh-filesnap/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=1&color=737b86&logo=github)](https://github.com/extracurricular-ai/dsh-filesnap/issues?q=is%3Aissue+created%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z) [![近30天关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/extracurricular-ai/dsh-filesnap/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断一次错误修改能否同时恢复到指定会话位置和对应文件状态。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 什么被记录，和手工回退有何差别？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

在同一会话连续修改几个文件的开发者，发现方向错误时往往既要找回文件，又要恢复到错误指令之前的对话。只切聊天分支不会还原共享工作区，单独从版本库取文件也不能定位对应会话。插件在宿主决定进入步骤后尝试按轮捕获，默认还观察写入和编辑意图。捕获异常会撤销该轮标记并警告，使后续调用有机会重试，不能补回已经错过的旧内容。命令提供变更预览，验收仍需把预计文件与独立备份比对。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:137-145](https://github.com/extracurricular-ai/dsh-filesnap/blob/bb21d9666c3ccc6e7c1921ffe74393372b25783b/package.json#L137-L145)

声明客户端和补丁。

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-api-session-controller",
        "@deepseek-ai/dsh-client-locale",
        "@deepseek-ai/dsh-client-ui-conversation",
```

**依据 2 · 源码核查**：[cordis.patch.yml:9-10](https://github.com/extracurricular-ai/dsh-filesnap/blob/bb21d9666c3ccc6e7c1921ffe74393372b25783b/cordis.patch.yml#L9-L10)

挂载入口。

```text
    - id: filesnap
      name: dsh-filesnap
```

**依据 3 · 源码核查**：[src/index.ts:68-82](https://github.com/extracurricular-ai/dsh-filesnap/blob/bb21d9666c3ccc6e7c1921ffe74393372b25783b/src/index.ts#L68-L82)

服务和迁移。

<details>
<summary>查看原文（15行）</summary>

```text
export function apply(ctx: Context, config: unknown): void {
  const resolved = resolveConfig(config)

  // The service registers its own loop listeners and commands, on its own
  // fiber. Nothing is attached here: a listener registered beside the service
  // rather than by it can outlive it, or — as an earlier version found the hard
  // way — be unwound by a short-lived helper fiber while the service stays up.
  ctx.plugin(FilesnapRewind, resolved)

  // The browser's view of the rewind points. Registered through `ctx.inject`,
  // so a headless assembly with no projection registry is unaffected. Safe as a
  // child fiber because `register` is an effect that rides it either way.
  registerProjection(ctx)
  registerMigrations(ctx, resolved.autoMigrate)
  registerRpc(ctx)
```

</details>

**依据 4 · 源码核查**：[src/service.ts:206-213](https://github.com/extracurricular-ai/dsh-filesnap/blob/bb21d9666c3ccc6e7c1921ffe74393372b25783b/src/service.ts#L206-L213)

进入步骤时触发。

```text
    ctx.on('agent/pre-step', async ({ agent, turn, signal }, next): Promise<PreStepDecision> => {
      const decision = await next()
      if (decision.kind === 'enter') await this.capture(agent, turn, signal)
      return decision
    })

    if (config.declareEdits) {
      // **`prepend`, and the whole feature depends on it.** Both of these are
```

**依据 5 · 源码核查**：[src/service.ts:225-239](https://github.com/extracurricular-ai/dsh-filesnap/blob/bb21d9666c3ccc6e7c1921ffe74393372b25783b/src/service.ts#L225-L239)

观察写入并注册命令。

<details>
<summary>查看原文（15行）</summary>

```text
      const observe = { prepend: true } as const
      ctx.on('fs/write-intent', async (target, _actor, next): Promise<FsWriteIntent | undefined> => {
        await this.declareTarget(target)
        return next()
      }, observe)
      ctx.on('fs/edit-intent', async (target, _actor, next): Promise<{ version: FsVersion } | undefined> => {
        await this.declareTarget(target)
        return next()
      }, observe)
    }

    // Command availability follows plugin composition, and a headless run has
    // no registry at all. The service stays reachable either way.
    const commands = ctx.get('commands')
    if (commands !== undefined) registerCommands(commands, this)
```

</details>

**依据 6 · 源码核查**：[src/service.ts:475-485](https://github.com/extracurricular-ai/dsh-filesnap/blob/bb21d9666c3ccc6e7c1921ffe74393372b25783b/src/service.ts#L475-L485)

失败时清理标记。

<details>
<summary>查看原文（11行）</summary>

```text
  async capture(agent: Agent, turn: number, signal?: AbortSignal): Promise<void> {
    if (agent.session.header.cwd !== undefined) await this.recovery.assertReady(agent.session.header.cwd)
    const state = this.stateFor(agent.session)
    const pending = state.capturing.get(turn)
    if (pending !== undefined) return pending
    const work = this.captureOnce(agent, turn, signal).catch(error => {
      state.captured.delete(turn)
      this.warn(`filesnap: snapshot capture failed: ${String(error)}`)
    }).finally(() => { state.capturing.delete(turn) })
    state.capturing.set(turn, work)
    return work
```

</details>

**依据 7 · 源码核查**：[src/commands.ts:277-281](https://github.com/extracurricular-ai/dsh-filesnap/blob/bb21d9666c3ccc6e7c1921ffe74393372b25783b/src/commands.ts#L277-L281)

命令预览。

```text
    if (command.confirm === undefined) {
      if (command.into !== undefined) return { kind: 'error', text: 'Preview first with /rewind <turn>, then use its --confirm token.' }
      const preview = await service.preview(invocation.agent, command.selector, invocation.signal)
      if (!preview.ok) return refusalResult(preview.refusal)
      const { value } = preview
```

**依据 8 · 作者声明**：[README.md:101-105](https://github.com/extracurricular-ai/dsh-filesnap/blob/bb21d9666c3ccc6e7c1921ffe74393372b25783b/README.md#L101-L105)

作者明确覆盖限制。

```text
- 恢复依赖事先捕获；支持二进制、Git 忽略文件，以及经 `ctx.fs` 观察到的项目外编辑。忽略规则、大小限制和捕获时机仍影响覆盖。
- 快照先于工具执行保存；写入/编辑前观察旧内容。它不是整台电脑的备份。
- 分支共享同一工作区；切换对话本身不切换文件副本。继承快照通过原生分支来源定位，需要保留祖先会话及对应快照数据。
- 第一个轮次前没有可保留的完整轮次，因此不提供该处的浏览器回退按钮。
- 预览不是工作区锁；外部编辑器与最终写入仍可能并发。文件恢复被拒后，已创建的空分支可能留在会话列表中。
```

#### 缺口

- 实际项目中哪些文件未获捕获未知。
  **影响**：不能作为唯一备份。
  **进一步探讨**：在临时工作区预留已知初始内容，核对预览与各文件差异。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 新分支等于文件副本吗？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

分支隔离对话，文件仍共用。带确认信息的请求会重新准备预览并比较指纹，过期或不一致需重新查看；运行中的代理也会被拒绝。默认创建分支后才调用恢复引擎，因此恢复被拒仍可能留下分支。引擎部分完成也会被解析，必须检查终止事件和失败项。撤销后只有无失败、有父会话、没有剩余托管目标且引擎证实无待撤销记录时才尝试归档。缺少归档接口时不能靠分支可见性判定文件结果。重新校验缩短变动窗口，但不能阻止外部编辑器随后写入。

#### 证据与依据

**依据 1 · 源码核查**：[src/commands.ts:292-296](https://github.com/extracurricular-ai/dsh-filesnap/blob/bb21d9666c3ccc6e7c1921ffe74393372b25783b/src/commands.ts#L292-L296)

转交确认。

```text
    const destination: RewindDestination = command.into === undefined
      ? { kind: 'fork' }
      : { kind: 'into', session: SessionId(command.into) }
    const outcome = await service.rewind(invocation.agent, command.selector, destination, invocation.signal, command.confirm)
    return outcome.ok ? rewindResult(outcome.value) : refusalResult(outcome.refusal)
```

**依据 2 · 源码核查**：[src/service.ts:811-823](https://github.com/extracurricular-ai/dsh-filesnap/blob/bb21d9666c3ccc6e7c1921ffe74393372b25783b/src/service.ts#L811-L823)

预览一致性。

<details>
<summary>查看原文（13行）</summary>

```text
    if (confirmation !== undefined) {
      const saved = this.previews.get(agent.session)
      this.previews.delete(agent.session)
      if (saved === undefined || saved.preview.token !== confirmation || saved.expires < Date.now()
        || (selector !== saved.preview.point && selector !== String(saved.preview.turn))) {
        return refuse({ kind: 'engine', message: 'The confirmation expired or belongs to another point. Preview the rewind again.' })
      }
      const fresh = await this.preparePreview(agent, selector, signal)
      if (!fresh.ok) return fresh
      expected = JSON.stringify((JSON.parse(fresh.value.fingerprint) as unknown[]).slice(1))
      if (fresh.value.fingerprint !== saved.fingerprint) {
        return refuse({ kind: 'engine', message: 'The workspace or ignore rules changed after preview. Preview the rewind again before confirming.' })
      }
```

</details>

**依据 3 · 源码核查**：[src/service.ts:825-831](https://github.com/extracurricular-ai/dsh-filesnap/blob/bb21d9666c3ccc6e7c1921ffe74393372b25783b/src/service.ts#L825-L831)

绑定与忙碌。

```text
    const state = this.stateFor(agent.session)
    if (!state.binding.ok) return refuse({ kind: 'untracked', why: state.binding.why })
    // A rewind while the agent is mid-turn would write over files the turn's
    // own tools are still using, and would fork a conversation whose last turn
    // has no end. Both halves need the agent standing still.
    if (agent.status === 'running') return refuse({ kind: 'agent-busy' })

```

**依据 4 · 源码核查**：[src/service.ts:849-852](https://github.com/extracurricular-ai/dsh-filesnap/blob/bb21d9666c3ccc6e7c1921ffe74393372b25783b/src/service.ts#L849-L852)

先取得目标分支。

```text
    const child = destination.kind === 'into'
      ? { ok: true as const, value: destination.session }
      : await this.forkConversation(agent, point, signal)
    if (!child.ok) return child
```

**依据 5 · 源码核查**：[src/service.ts:865-880](https://github.com/extracurricular-ai/dsh-filesnap/blob/bb21d9666c3ccc6e7c1921ffe74393372b25783b/src/service.ts#L865-L880)

引擎和失败清单。

<details>
<summary>查看原文（16行）</summary>

```text
    const run = await this.recovery.begin(cli, realpathSync(state.binding.cwd), {
      kind: 'rewind', source: state.binding.id, destination: childBinding.id, target: point.point,
    }, signal, expected)
    // `partial` is a completed restore that could not write every file, and its
    // terminal event still carries the counts and the point it can be reversed
    // to. Treating it as a failure would discard the only record of what landed.
    if (run.exit !== 'ok' && run.exit !== 'partial') {
      return engineRefusal(run, `filesnap could not restore turn ${String(point.turn)}`)
    }
    const done = lastEvent(run, 'restore.done')
    if (done === undefined) return engineRefusal(run, 'the restore reported no terminal event')

    const written = numberField(done, 'written', 0)
    const deleted = numberField(done, 'deleted', 0)
    const failed = failures(run)
    const safety = stringField(done, 'safety', '')
```

</details>

**依据 6 · 源码核查**：[src/service.ts:1039-1050](https://github.com/extracurricular-ai/dsh-filesnap/blob/bb21d9666c3ccc6e7c1921ffe74393372b25783b/src/service.ts#L1039-L1050)

撤销也可能部分成功。

<details>
<summary>查看原文（12行）</summary>

```text
    if (run.exit !== 'ok' && run.exit !== 'partial') {
      if (hasNoRestore(run, state.binding.id)) return refuse({ kind: 'no-restore' })
      return engineRefusal(run, 'filesnap could not reverse the rewind')
    }
    const done = lastEvent(run, 'restore.done')
    if (done === undefined) return engineRefusal(run, 'the undo reported no terminal event')

    const conflicts = eventsOfType(run, 'undo.conflict').map(event => stringField(event, 'path', '<unnamed>'))
    const written = numberField(done, 'written', 0)
    const deleted = numberField(done, 'deleted', 0)
    const failed = failures(run)
    const safety = stringField(done, 'safety', '')
```

</details>

**依据 7 · 源码核查**：[src/service.ts:1063-1075](https://github.com/extracurricular-ai/dsh-filesnap/blob/bb21d9666c3ccc6e7c1921ffe74393372b25783b/src/service.ts#L1063-L1075)

归档前置条件。

<details>
<summary>查看原文（13行）</summary>

```text
    if (failed.length === 0 && parentId !== undefined) {
      // Undo records form a stack. Only hide a completed branch after the last
      // record has been consumed; never infer this from its title or ancestry.
      try {
        const remaining = await cli.run(['undo', '--preview', '--session', state.binding.id, '--cwd', state.binding.cwd], state.binding.cwd, signal)
        const managed = await this.recovery.redoTarget(state.binding.cwd, state.binding.id)
        if ((managed === null || managed === undefined) && hasNoRestore(remaining, state.binding.id)) {
          const registry = this.ctx.get('workspaceRegistry') as { archiveSession(id: SessionId): Promise<void> } | undefined
          if (typeof registry?.archiveSession === 'function') {
            await registry.archiveSession(agent.session.id)
            archived = true
          } else archiveError = 'This host does not provide session archiving.'
        } else if ((managed === null || managed === undefined) && remaining.exit !== 'ok') archiveError = 'Could not verify that the branch has no remaining undo records; it was kept visible.'
```

</details>

#### 缺口

- 中途失败后真实文件与分支是否匹配未验证。
  **影响**：不能宣布完整往返。
  **进一步探讨**：用副本分别核对回退前、回退后与撤销后的内容摘要和会话位置。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 试验和退出代价怎样？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断

#### 完整回答

只建议已有独立备份的开发者在隔离配置及工作区副本试验。管理员先确认 Node、子进程和作者要求的 FileSnap 引擎。配置默认启用自动迁移，在会话与持久化服务可用时会调度升级，不能把仅安装当成完全只读。暂停其他写入，先核对预览中的删除项，发生任何不一致就停下并以备份恢复。保留祖先会话和快照直到验收结束，停用不等于清除或回滚迁移。按一次对话位置和文件内容均正确的往返分别记录存储、引擎耗时与人工核对时间。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:58-60](https://github.com/extracurricular-ai/dsh-filesnap/blob/bb21d9666c3ccc6e7c1921ffe74393372b25783b/package.json#L58-L60)

Node 要求。

```text
  "engines": {
    "node": "^22.19 || >=24"
  },
```

**依据 2 · 源码核查**：[src/index.ts:60-60](https://github.com/extracurricular-ai/dsh-filesnap/blob/bb21d9666c3ccc6e7c1921ffe74393372b25783b/src/index.ts#L60-L60)

宿主依赖。

```text
export const inject = ['subprocess', 'agents']
```

**依据 3 · 作者声明**：[README.md:23-23](https://github.com/extracurricular-ai/dsh-filesnap/blob/bb21d9666c3ccc6e7c1921ffe74393372b25783b/README.md#L23-L23)

作者要求引擎版本。

```text
0.4.2 需要 FileSnap 引擎 **0.5.1+**。本次无需发布新引擎；预览接口不可用时会拒绝还原。
```

**依据 4 · 源码核查**：[src/config.ts:76-82](https://github.com/extracurricular-ai/dsh-filesnap/blob/bb21d9666c3ccc6e7c1921ffe74393372b25783b/src/config.ts#L76-L82)

默认启用观察与迁移。

```text
export const DEFAULTS = {
  timeoutMs: 120_000,
  graceMs: 2_000,
  maxOutputBytes: 1 << 20,
  declareEdits: true,
  autoMigrate: true,
} as const satisfies Omit<FilesnapConfig, 'dataDir' | 'command'>
```

**依据 5 · 源码核查**：[src/migrations.ts:201-210](https://github.com/extracurricular-ai/dsh-filesnap/blob/bb21d9666c3ccc6e7c1921ffe74393372b25783b/src/migrations.ts#L201-L210)

具备持久化时调度。

<details>
<summary>查看原文（10行）</summary>

```text
export function registerMigrations(ctx: Context, automatic = true): void {
  ctx.inject(['sessions', 'sessionPersistence'], scope => {
    const manager = new MigrationManager(scope)
    scope.provide('filesnapMigrations', manager)
    if (automatic) scope.effect(() => {
      const abort = new AbortController()
      const timer = setTimeout(() => { void manager.runAutomatic(abort.signal) }, 0)
      return () => { clearTimeout(timer); abort.abort() }
    })
  })
```

</details>

#### 缺口

- 快照增长和迁移恢复成本未测。
  **影响**：不宜直接用于唯一工作目录。
  **进一步探讨**：以代表性项目副本记录磁盘变化和恢复时长。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何识别不完整恢复？

**研究主题**：新假设与验证

#### 完整回答

可以把对话分支位置、文件内容对照和撤销记录分开显示。相比只看分支是否切换，这可能减少把部分成功看作完全恢复的情况。若项目已有完整的独立差异检查，额外对照可能只增加等待。

#### 证据与依据

**依据 1 · 源码核查**：[src/service.ts:874-880](https://github.com/extracurricular-ai/dsh-filesnap/blob/bb21d9666c3ccc6e7c1921ffe74393372b25783b/src/service.ts#L874-L880)

终止事件和失败分开。

```text
    const done = lastEvent(run, 'restore.done')
    if (done === undefined) return engineRefusal(run, 'the restore reported no terminal event')

    const written = numberField(done, 'written', 0)
    const deleted = numberField(done, 'deleted', 0)
    const failed = failures(run)
    const safety = stringField(done, 'safety', '')
```

**依据 2 · 源码核查**：[src/service.ts:1067-1075](https://github.com/extracurricular-ai/dsh-filesnap/blob/bb21d9666c3ccc6e7c1921ffe74393372b25783b/src/service.ts#L1067-L1075)

归档依赖另一组状态。

```text
        const remaining = await cli.run(['undo', '--preview', '--session', state.binding.id, '--cwd', state.binding.cwd], state.binding.cwd, signal)
        const managed = await this.recovery.redoTarget(state.binding.cwd, state.binding.id)
        if ((managed === null || managed === undefined) && hasNoRestore(remaining, state.binding.id)) {
          const registry = this.ctx.get('workspaceRegistry') as { archiveSession(id: SessionId): Promise<void> } | undefined
          if (typeof registry?.archiveSession === 'function') {
            await registry.archiveSession(agent.session.id)
            archived = true
          } else archiveError = 'This host does not provide session archiving.'
        } else if ((managed === null || managed === undefined) && remaining.exit !== 'ok') archiveError = 'Could not verify that the branch has no remaining undo records; it was kept visible.'
```

#### 缺口

- 三项并列是否改善判断未知。
  **影响**：不能算作已有保证。
  **进一步探讨**：给审阅者混排部分恢复、无归档和完整往返，比较误判率及耗时，若误判不降则放弃。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
