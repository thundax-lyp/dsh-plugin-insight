# DSH Reference Anything

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[8e37dcd](https://github.com/Chael-Chael/dsh-reference-anything/tree/8e37dcde13aa31909fbd1239c468cfdbb3844f2b)

<!-- BEGIN META -->
[![GitHub ★ 29](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=29&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Chael-Chael/dsh-reference-anything) [![npm 30d 2,395](https://img.shields.io/static/v1?label=npm+30d&message=2%2C395&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-reference-anything) [![最新发布 2026-10-30](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-30&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-reference-anything)
<!-- END META -->

> **功能**：在 DeepSeek Harness 输入框引用文件、会话、命令、技能、外部历史对话和其他已连接资料。

> **亮点**：[Q01](#research-q01) 为多个来源提供可追溯对象并按容量构造预览。[Q02](#research-q02) 把来源权限与会话级读操作相连。

> **主要限制**：[Q02](#research-q02) 历史引用、父任务和附件生命周期扩大需核范围。[Q03](#research-q03) 仅元数据仍可能在按需读时联系来源。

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
  - [Q01 · 反复跨会话查项目决策时，用户能否在输入框加入有范围的历史引用？](#detail-section-11)
  - [Q02 · 一次用户选择能授权到哪里，附件和内容留存有哪些边界？](#detail-section-12)
  - [Q03 · 普通本地引用和外部对话的实际连接、持久化与成本差在哪？](#detail-section-13)
  - [Q04 · 如果显示引用实际范围及远端读取动作，能减少误对齐和越界提交吗？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：反复从其他会话或项目文件核对既有决策、希望将对象引用带回当前 DSH 任务的用户。

原生文件与会话、手工搜索和摘录可选范围清楚；新增来源简化找资料，但需核对其网络、账户和留存。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 引用菜单 | 搜索文件与历史对象 | 实际源需装载 |
| 预览与后续阅读 | 有范围地引用原文 | 预算和授权受具体源控制 |
| 外部对话同步 | 按需维护本地引用线索 | 依账号与网络，需复核留存 |

**流程与依赖**

| 依赖或条件 | 是否必需 | 用途 | 失败时 |
| --- | --- | --- | --- |
| 兼容 DSH Web 与输入、会话服务 | 是 | 来源菜单及挂载 | 保留原生能力 |
| 已注册来源和合法内容权限 | 各来源需要 | 选择及检查对象 | 返回未加载或授权缺失 |
| 已授权的外部账号及连接 | 外部读取按需 | 查询或同步对话 | 返回本地已知元数据或缺失 |

| 步骤 | 用户动作 | 成功判据 |
| --- | --- | --- |
| 准备 | 用公开资料和已知本地源 | 名称和源可确认 |
| 验收 | 选对象并查看真实原件 | 引用、预览和读取得到一致内容 |
| 退出 | 停掉相关源并核留存 | 外部镜像和会话分别回查 |

| 阶段 | 现金与资源成本 | 人工投入 | 已知与未知 |
| --- | --- | --- | --- |
| 首次 | 本机与连接资源未知 | 核对来源及账号 | 先试本地 |
| 持续 | 镜像与附件存储未知 | 管理内容和来源状态 | 检索效率未测 |
| 退出 | 备份及数据清理 | 对照外部、本地及会话 | 无删除对照 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 多来源查找 | 共用入口与有界预览 | 搜索正确率与节时 |
| 授权和留存 | 来源对象检查和本地移除 | 所有外围条件与实际回收 |

> **思考**：[Q02](#research-q02) 历史引用、父任务和附件生命周期扩大需核范围。[Q03](#research-q03) 仅元数据仍可能在按需读时联系来源。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 为多个来源提供可追溯对象并按容量构造预览。[Q02](#research-q02) 把来源权限与会话级读操作相连。

会话授权、提供者读取和附件处理分开；预览设置独立时限与体量，外部镜像按当前选项管理。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 历史引用、父任务和附件生命周期扩大需核范围。[Q03](#research-q03) 仅元数据仍可能在按需读时联系来源。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 先在隔离会话试两个已知对象，核数据范围。见 [Q02](#research-q02)，账号或留存不明确时保留原生文件和人工摘录。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持同一菜单、有限预览、按来源读取和外部镜像。真实授权、交付与时间成本尚未验证。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、src/client/index.ts、src/reference-prestep.ts、src/tool.ts、src/index.ts、src/store/store.ts、src/sources/web-chat/index.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核查固定根的代表输入、来源和数据路径，未执行目标、外部账号、网络或真实宿主。
- 下一步：在隔离的授权环境对照两个已知对象的候选、实际正文和退出状态，记录引入上下文和临时附件的范围。

**分析版本**

- **仓库**：[Chael-Chael/dsh-reference-anything](https://github.com/Chael-Chael/dsh-reference-anything)
- **版本号**：0.5.2（[固定提交 8e37dcd](https://github.com/Chael-Chael/dsh-reference-anything/tree/8e37dcde13aa31909fbd1239c468cfdbb3844f2b)）
- **版本日期**：2026-11-14（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 将读取来源、留存及接收范围呈现给用户，验证是否提高同名对象选择准确率。

在隔离的授权环境对照两个已知对象的候选、实际正文和退出状态，记录引入上下文和临时附件的范围。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 81 | 7782 | — | — | 170328 |
| .mjs | source | 14 | 1024 | 948 | 37 | — |
| .ts | example | 3 | 162 | 122 | 24 | — |
| .js | source | 10 | 1357 | 1256 | 59 | — |
| .jsx | source | 1 | 141 | 134 | 1 | — |
| .mjs | test | 5 | 294 | 276 | 11 | — |
| .ts | source | 104 | 22153 | 16809 | 4082 | — |
| .tsx | source | 4 | 1647 | 1471 | 114 | — |
| .ts | test | 67 | 13393 | 12028 | 381 | — |
| .tsx | test | 5 | 1373 | 1247 | 23 | — |
| .md | example | 1 | 8 | — | — | 71 |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/Chael-Chael/dsh-reference-anything/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=1&color=737b86&logo=github)](https://github.com/Chael-Chael/dsh-reference-anything/issues?q=is%3Aissue+created%3A2026-11-01T04%3A48%3A20.777Z..2026-12-01T04%3A48%3A20.777Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Chael-Chael/dsh-reference-anything/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T04%3A48%3A20.777Z..2026-12-01T04%3A48%3A20.777Z)



统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断 DSH 用户是否能在单一引用菜单有范围地采用历史资料，并核对授权、预览、镜像和退出边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 反复跨会话查项目决策时，用户能否在输入框加入有范围的历史引用？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

开发者希望复用某份会话或文件结论，可在宿主输入触发器中选来源。补丁把原生文件和会话能力继续留给宿主，为其他来源注册统一引用服务。会话预处理只读用户消息，解析去重后授予当前任务所选对象，预算不足或服务缺失会用提示替代大段内容。工具按来源检查支持操作，读取正文和附件用该作用域。相比人工跨应用找、复制并粘贴整段，可以在同一个任务里保留标识和有界预览；合格结果要能对照选中的原件，尤其不能把标题匹配当正文可证。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:6-34](https://github.com/Chael-Chael/dsh-reference-anything/blob/8e37dcde13aa31909fbd1239c468cfdbb3844f2b/cordis.patch.yml#L6-L34)

宿主官方数据层与统一引用插件接线。

<details>
<summary>查看原文（29行）</summary>

```text
- id: ui-reference
  # Reference Anything re-registers Files and DSH sessions as two independent
  # sources over the same official Remotes.  Disabling only this Client source
  # keeps the official file/session services. RA also owns the native
  # "reference" codec and the newer Host's file/folder message renderers.
  # If a profile explicitly enables ui-reference, RA defers those registrations
  # and hides its duplicate file/session candidates (saved RA chips still work).
  disabled: true

- insert:
    # The registry every source registers into.
    - id: references
      name: 'dsh-reference-anything'
      config:
        listLimit: 20

    # Runs at agent/pre-step, before each model step: grants this task the
    # references the user picked, adds a deferred-reading note for external
    # sources and bounded body previews for local Agent ones. Native file and
    # `dsh-session:` references stay with DSH's official services.
    - id: reference-prestep
      name: 'dsh-reference-anything/prestep'
      config:
        maxReferences: 3

    # Lets the model go looking on its own through the shared reference_*
    # tools (list, read, search, attachment) for every registered source.
    - id: reference-tool
      name: 'dsh-reference-anything/tool'
```

</details>

**依据 2 · 源码核查**：[src/client/index.ts:469-491](https://github.com/Chael-Chael/dsh-reference-anything/blob/8e37dcde13aa31909fbd1239c468cfdbb3844f2b/src/client/index.ts#L469-L491)

输入源由宿主输入触发器注册。

<details>
<summary>查看原文（23行）</summary>

```text
    if (live('conversations')) disposers.push(inputTriggers.registerSource(source))
    if (picker.commands.enabled) disposers.push(inputTriggers.registerSource(createCommandSource(async (sessionId, signal) => { signal.throwIfAborted(); return unwrap(await ctx.remote.commands.list(sessionId)) }, t, optionsFor('commands'))))
    if (picker.skills.enabled) disposers.push(inputTriggers.registerSource(createSkillSource(async (sessionId, signal) => {
        const result = await ctx.remote.skills.list({ sessionId }, signal)
        if (!result.ok) throw new Error(`${result.error.code}: ${result.error.message}`)
        return result.value.skills
      }, t, optionsFor('skills'))))
    if (picker.files.enabled || officialReferences) {
      const files = createFileSource(async (sessionId, query, signal) => {
        // Disabled sources still register codecs for saved RA chips.
        if (!picker.files.enabled) return []
        const result = await referenceCandidates(sessionId, signal, () => ctx.remote.fileReferences.list(sessionId, query, signal))
        return result.ok ? result.value : []
      }, t, { ...optionsFor('files'), prefixOnly: officialReferences }, filePreview)
      if (officialReferences) delete files.header
      disposers.push(inputTriggers.registerSource(files))
    }
    if (picker.sessions.enabled || officialReferences) disposers.push(inputTriggers.registerSource(createSessionSource(async (sessionId, query, signal) => {
      if (!picker.sessions.enabled) return []
      const result = await referenceCandidates(sessionId, signal, () => ctx.remote.sessionReferenceResolver.candidates(sessionId, query, signal))
      return result.ok ? result.value : []
    }, t, { ...optionsFor('sessions'), prefixOnly: officialReferences }, sessions)))
    if (live('agents')) disposers.push(inputTriggers.registerSource(createLocalAgentSource((sessionId, query, signal, limit, kind) =>
```

</details>

**依据 3 · 源码核查**：[src/reference-prestep.ts:115-148](https://github.com/Chael-Chael/dsh-reference-anything/blob/8e37dcde13aa31909fbd1239c468cfdbb3844f2b/src/reference-prestep.ts#L115-L148)

去重、用户选择和预览错误。

<details>
<summary>查看原文（34行）</summary>

```text
  const maxReferences = Math.min(config.maxReferences ?? MAX_REFERENCES, MAX_REFERENCES)

  ctx.on('agent/pre-step', async ({ agent, signal }, next): Promise<PreStepDecision> => {
    const decision = await next()
    if (decision.kind === 'reject') return decision
    signal.throwIfAborted()
    const deadline = AbortSignal.any([signal, AbortSignal.timeout(30_000)])
    const cwd = agent.session.header?.cwd ?? process.cwd()
    type Guide = { source: string; id: string; title: string; notice?: string }
    type Failure = { source: string; id: string; title: string; error: { code: string; message: string } }
    type Entry = ReferencePreview | Guide | Failure
    const plans: Array<{ index: number; parsed: ParsedMessage; inputs: ReferenceInput[]; plugins: Array<ReferenceSourcePlugin | undefined>; entries: Entry[]; error?: string }> = []
    for (const [index, original] of decision.messages.entries()) {
      if (original.source.kind !== 'user' || !messageText(original).some(mayContainReference)) continue
      try {
        const parsed = parseMessage(original), inputs = dedupe(parsed.references)
        if (!inputs.length) continue
        if (inputs.length > maxReferences) throw localError('INVALID_ARGUMENT', `at most ${maxReferences} references are allowed per message.`)
        const claimed = inputs.map(input => ({ input, claim: ctx.references.resolveMention(input.ref) }))
        // Only the user's @ grants: the object and, through parentOf, its children.
        for (const { input, claim } of claimed) {
          if (claim) ctx.references.grantPlugin(String(agent.session.id), claim.plugin.source, claim.id)
          else ctx.references.grant(String(agent.session.id), input.ref)
        }
        const entries: Entry[] = claimed.map(({ input, claim }) => claim
          ? { source: claim.plugin.source, id: claim.id, title: shortLabel(input.label ?? claim.id),
            notice: 'Preview not loaded: insufficient or unknown context budget. Read this id from the beginning (omit next).' }
          : { source: input.ref.source, id: input.ref.id, title: shortLabel(input.label ?? input.ref.id),
            error: { code: 'SOURCE_UNAVAILABLE', message: 'The plugin providing this reference source is not loaded. Ask the user to enable it and resend the reference.' } })
        plans.push({ index, parsed, inputs, plugins: claimed.map(row => row.claim?.plugin), entries })
      } catch (error) {
        plans.push({ index, parsed: { message: original, references: [] }, inputs: [], plugins: [], entries: [], error: describe(error).slice(0, 256) })
      }
    }
```

</details>

**依据 4 · 源码核查**：[src/reference-prestep.ts:169-195](https://github.com/Chael-Chael/dsh-reference-anything/blob/8e37dcde13aa31909fbd1239c468cfdbb3844f2b/src/reference-prestep.ts#L169-L195)

预览按容量与来源时限。

<details>
<summary>查看原文（27行）</summary>

```text
    const pending = decision.messages.map((message, index) => plans.find(plan => plan.index === index)?.parsed.message ?? message)
    const capacity = await budget(agent, signal, pending, plans.map(contextFor))
    let remaining = Math.max(0, capacity - size())
    let left = plans.reduce((sum, plan) => sum + plan.entries.length, 0)
    const failed = (entry: Entry, error: unknown, limit: AbortSignal, message?: string): Failure => ({ source: entry.source, id: entry.id, title: entry.title, error: {
      code: limit.aborted ? 'SOURCE_UNAVAILABLE' : error instanceof ReferenceAnythingError ? error.code : 'SOURCE_UNAVAILABLE',
      message: message ?? (limit.aborted ? 'Reference preparation timed out.' : error instanceof ReferenceAnythingError ? error.message : 'Reference source is unavailable.') } })
    for (const plan of plans) for (let i = 0; i < plan.entries.length; i++) {
      const entry = plan.entries[i]!, share = Math.floor(remaining / left--), before = size()
      const plugin = plan.plugins[i]
      if (!plugin) continue
      // A slow remote source must not hold the whole batch; its own cap still respects the batch deadline.
      const limit = plugin.previewTimeoutMs ? AbortSignal.any([deadline, AbortSignal.timeout(plugin.previewTimeoutMs)]) : deadline
      try {
        await plugin.check?.(entry.id, limit)
        if (share > 0 && plugin.preview) {
          const preview = await plugin.preview(entry.id, before + share, { budget: share, signal: limit, cwd }, value => {
            plan.entries[i] = { ...value, title: entry.title }; const bytes = size(); plan.entries[i] = entry; return bytes
          })
          plan.entries[i] = { ...preview, title: entry.title }
        }
      } catch (error) {
        signal.throwIfAborted()
        const code = error instanceof ReferenceAnythingError ? error.code : undefined
        plan.entries[i] = code === 'BUDGET_TOO_SMALL' || code === 'BUDGET_EXCEEDED' ? entry : failed(entry, error, limit)
      }
      remaining = Math.max(0, remaining - (size() - before))
```

</details>

**依据 5 · 源码核查**：[src/tool.ts:439-460](https://github.com/Chael-Chael/dsh-reference-anything/blob/8e37dcde13aa31909fbd1239c468cfdbb3844f2b/src/tool.ts#L439-L460)

工具按操作和已注册来源读取。

<details>
<summary>查看原文（22行）</summary>

```text
        const plugin = ctx.references.plugin(source)
        if (!plugin) {
          const known = ctx.references.pluginList().map(row => row.source).join(', ') || 'none'
          throw referenceError('NOT_FOUND', `Unknown source ${JSON.stringify(source)}; loaded sources: ${known}. The plugin may be switched off.`)
        }
        const description = plugin.describe()
        const handler = op === 'read' ? plugin.read : plugin[op]
        if (!description.ops.includes(op) || typeof handler !== 'function') throw referenceError('UNSUPPORTED_OP', `${plugin.source} does not support ${op}.`)
        if (op === 'read' && id === undefined) throw referenceError('INVALID_ARGS', 'read requires id.')
        checkArgs(args, op, description)
        const call: ReferenceCall = { budget, signal: exec.signal, cwd: exec.agent?.session.header?.cwd ?? process.cwd() }
        // Anything that reveals an object's content needs the user's @; source-wide list/search return metadata only.
        if (id !== undefined) await ctx.references.assertPluginGranted(exec.agent?.session, plugin, id, call)
        exec.signal.throwIfAborted()
        if (op === 'read') {
          const base = args.as === 'image' || args.as === 'file' ? await prepareBase(plugin) : undefined
          const result = await plugin.read(id!, args, call)
          if (result.as === 'image' || result.as === 'file') return await materialize(plugin, { ...result, source: plugin.source, id: id! }, exec.signal, base ?? await prepareBase(plugin)) as never
          return gate(plugin, { ...result, source: plugin.source, id: id! }, budget) as never
        }
        const result = op === 'list' ? await plugin.list!(id, args, call) : await plugin.search!(id, args, call)
        return gate(plugin, result, budget) as never
```

</details>

#### 缺口

- 未实测不同宿主和来源下的选择、预览与正文准确率。
  **影响**：不能保证全部历史可重用。
  **进一步探讨**：在隔离会话引用两条已知对象，与原文对照。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 一次用户选择能授权到哪里，附件和内容留存有哪些边界？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

当前任务的选择可授权指定来源对象及由该来源定义的有限父链。同一任务历史中的用户引用可以恢复授权，子任务还会查父任务。少数来源可单独定义允许无预先授权的对象，因而不能说所有来源只由当前点击决定。来源列表设计上可以提供元数据，不能把模型搜到对象误认为已授权正文。附件写到临时空间并受大小检查，收到字节后再次核对来源；部分图像进入宿主附件存储。撤销来源、本地镜像和已进入会话的内容是不同操作。对不可信历史应核对哪些文本进入模型上下文。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:228-255](https://github.com/Chael-Chael/dsh-reference-anything/blob/8e37dcde13aa31909fbd1239c468cfdbb3844f2b/src/index.ts#L228-L255)

来源限定、历史和父任务授权及例外。

<details>
<summary>查看原文（28行）</summary>

```text
   * Grants come only from user messages; tool results never grant.
   */
  async assertPluginGranted(session: Session | undefined, plugin: ReferenceSourcePlugin, id: string, call: ReferenceCall): Promise<void> {
    const chain: string[] = []
    for (let current: string | undefined = id; current && chain.length < 8; current = plugin.parentOf?.(current)) chain.push(current)
    const keys = chain.map(value => ReferenceRuntime.grantKey({ source: plugin.source, id: value }))
    const has = (sessionId: string | undefined) => !!sessionId && keys.some(key => this.grants.get(sessionId)?.has(key))
    if (session) {
      if (has(String(session.id))) return
      // A subagent inherits what its parent task was granted.
      const parent = session.header?.parentSession
      if (parent && has(String(parent))) return
      for (const event of session.snapshotEvents()) {
        if (event.type !== 'user/message') continue
        for (const block of event.data.content) {
          if (block.type !== 'text' || !mayContainReference(block.text)) continue
          let parsed
          try { parsed = parseReferenceText(block.text) } catch { continue }
          for (const input of parsed.references) {
            const resolved = this.resolveMention(input.ref)
            if (resolved) this.grantPlugin(String(session.id), resolved.plugin.source, resolved.id)
          }
        }
      }
      if (has(String(session.id))) return
    }
    if (plugin.ungated && await plugin.ungated(id, call).catch(() => false)) return
    throw referenceError('UNAUTHORIZED', 'This object was not @-mentioned by the user in this task. Ask the user to @ it; listing or searching does not grant access.')
```

</details>

**依据 2 · 源码核查**：[src/tool.ts:445-459](https://github.com/Chael-Chael/dsh-reference-anything/blob/8e37dcde13aa31909fbd1239c468cfdbb3844f2b/src/tool.ts#L445-L459)

通过来源工具边界调用。

<details>
<summary>查看原文（15行）</summary>

```text
        const handler = op === 'read' ? plugin.read : plugin[op]
        if (!description.ops.includes(op) || typeof handler !== 'function') throw referenceError('UNSUPPORTED_OP', `${plugin.source} does not support ${op}.`)
        if (op === 'read' && id === undefined) throw referenceError('INVALID_ARGS', 'read requires id.')
        checkArgs(args, op, description)
        const call: ReferenceCall = { budget, signal: exec.signal, cwd: exec.agent?.session.header?.cwd ?? process.cwd() }
        // Anything that reveals an object's content needs the user's @; source-wide list/search return metadata only.
        if (id !== undefined) await ctx.references.assertPluginGranted(exec.agent?.session, plugin, id, call)
        exec.signal.throwIfAborted()
        if (op === 'read') {
          const base = args.as === 'image' || args.as === 'file' ? await prepareBase(plugin) : undefined
          const result = await plugin.read(id!, args, call)
          if (result.as === 'image' || result.as === 'file') return await materialize(plugin, { ...result, source: plugin.source, id: id! }, exec.signal, base ?? await prepareBase(plugin)) as never
          return gate(plugin, { ...result, source: plugin.source, id: id! }, budget) as never
        }
        const result = op === 'list' ? await plugin.list!(id, args, call) : await plugin.search!(id, args, call)
```

</details>

**依据 3 · 源码核查**：[src/tool.ts:350-376](https://github.com/Chael-Chael/dsh-reference-anything/blob/8e37dcde13aa31909fbd1239c468cfdbb3844f2b/src/tool.ts#L350-L376)

附件、大小、来源复核与临时目录清理。

<details>
<summary>查看原文（27行）</summary>

```text
          await handle.writeFile(payload.bytes)
        } finally {
          await handle.close()
        }
        bytes = Buffer.from(payload.bytes)
      } else {
        await payload.writeTo(localPath, maxBytes, signal)
        bytes = await readFile(localPath)
        if (bytes.byteLength > maxBytes) throw tooLarge(plugin.source)
      }
      const mimeType = sniffMime(bytes, payload.mimeType)
      const renderable = isRenderableImage(mimeType)
      if (result.as === 'image' && !renderable) throw referenceError('INVALID_ARGS', 'This child is not a PNG, JPEG, WebP or GIF image; read it with as="file".')
      const image = result.as === 'image' && renderable && bytes.byteLength <= MAX_IMAGE_PIXELS_BYTES ? await saveImage(ctx, bytes, mimeType, payload.name) : undefined
      // Recheck switches, scope and account after the bytes arrived.
      await plugin.check?.(result.id, signal)
      await retainTempRoot(root)
      return {
        as: result.as, source: result.source, id: result.id, name: payload.name, mimeType, size: bytes.byteLength, localPath,
        ...(image ? { image: { attachmentId: image.attachmentId, mediaType: image.mediaType, width: image.width, height: image.height } } : {}),
        ...(result.as === 'image' && renderable && !image ? { notice: 'Image exceeds 10 MiB; pixels omitted, use localPath.' } : {}),
      }
    } catch (error) {
      await removeTempRoot(root)
      throw attachmentFailure(error, signal, plugin.source)
    } finally {
      endTempRootOperation(root)
```

</details>

**依据 4 · 源码核查**：[src/store/store.ts:256-275](https://github.com/Chael-Chael/dsh-reference-anything/blob/8e37dcde13aa31909fbd1239c468cfdbb3844f2b/src/store/store.ts#L256-L275)

镜像删除针对该对话的本地对象。

<details>
<summary>查看原文（20行）</summary>

```text
   * Permanently purge one conversation and everything derived from it.
   *
   * A sync job racing this call can resurrect a broken row (see
   * {@link WebChatHistoryService.remove}, which guards against that at the
   * service layer) — this method itself makes no atomicity promise beyond
   * "delete whatever currently references this key."
   * @returns whether a conversation with this key existed.
   */
  async remove(conversationKey: string): Promise<boolean> {
    if (!this.conversations.get(conversationKey)) return false
    for (const [key, revision] of this.revisions.entries()) {
      if (revision.conversationKey !== conversationKey) continue
      for (const chunkKey of revision.chunkKeys) await this.chunks.delete(chunkKey)
      await this.revisions.delete(key)
    }
    for (const [key, row] of this.attachments.entries()) {
      if (row.conversationKey === conversationKey) await this.attachments.delete(key)
    }
    await this.conversations.delete(conversationKey)
    return true
```

</details>

#### 缺口

- 不同来源的部署权限、会话记录和附件保留未全面验证。
  **影响**：不能直接把授权逻辑当所有资料的生命周期保证。
  **进一步探讨**：用受控文件、临时会话和两种来源分别核对回读与清除。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 普通本地引用和外部对话的实际连接、持久化与成本差在哪？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断

#### 完整回答

先在有兼容 DSH Web、所需来源服务的隔离配置测试可公开资料。外部聊天提供元数据或资料镜像两类路径，元数据模式在正文读取时仍联系配置的来源，来源切换与账号状态会影响可读性。后台同步由设置决定，并跳过已有任务或不符合资格的服务。删除本地镜像涉及条目、版本、分块和附件，不能据此声称外部对话或已附到本机会话的内容消失。首次要选择源、授权与本地保存模式，持续维护账户、缓存和失败记录；耗时、数据占用与额外调用费用均未知。可优先用原生文件或会话和人工复制作为退路，外部账户按需求另验。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:106-124](https://github.com/Chael-Chael/dsh-reference-anything/blob/8e37dcde13aa31909fbd1239c468cfdbb3844f2b/package.json#L106-L124)

宿主 Web 与 UI 注入声明。

<details>
<summary>查看原文（19行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "inject": [
        "@deepseek-ai/dsh-api-session-controller",
        "@deepseek-ai/dsh-client-store",
        "@deepseek-ai/dsh-api-remotes",
        "@deepseek-ai/dsh-client-ui-input-trigger",
        "@deepseek-ai/dsh-client-ui-conversation",
        "@deepseek-ai/dsh-client-ui-renderer",
        "@deepseek-ai/dsh-client-ui-settings",
        "@deepseek-ai/dsh-client-ui-workspace",
        "@deepseek-ai/dsh-client-locale"
      ]
    }
  },
```

</details>

**依据 2 · 源码核查**：[src/client/index.ts:55-61](https://github.com/Chael-Chael/dsh-reference-anything/blob/8e37dcde13aa31909fbd1239c468cfdbb3844f2b/src/client/index.ts#L55-L61)

客户端默认仅元数据与关闭后台同步。

```text
  let remote: ReferenceAnythingRemoteFace | undefined
  const scope = createSnapshotStore<SettingsSnapshot>({
    settings: { opencliPath: 'opencli', profile: '', detailConcurrency: 8, autoSync: false, syncOnStartup: false, autoSyncMinutes: 60, historyMode: 'metadata-only', syncHistoryDays: null, enabledProviders: [...ALL_PROVIDERS], enabledAgents: [...ALL_LOCAL_AGENTS], includeThinking: false, inputRenderMode: 'pill', cloudDriveDownloadDirectory: '' }, loading: true,
  })
  /** Groups other plugins add to the `@` menu; see `source-registry.ts`. */
  const groups = createReferenceGroupRegistry(pickerSourceSchema.options)
  ;(ctx.reflect as unknown as { provide?(name: string, value: unknown): void }).provide?.('referenceSources', groups)
```

**依据 3 · 源码核查**：[src/sources/web-chat/index.ts:146-178](https://github.com/Chael-Chael/dsh-reference-anything/blob/8e37dcde13aa31909fbd1239c468cfdbb3844f2b/src/sources/web-chat/index.ts#L146-L178)

标题列表、正文按模式走远端或存储。

<details>
<summary>查看原文（33行）</summary>

```text
  async list(query: string, limit: number): Promise<ReferenceSummary[]> {
    const parsed = parseProviderQuery(query)
    // No excerpt here: this surface feeds the model, and mirrored conversation
    // text may only reach it inside `reference_read`'s untrusted-data envelope.
    return this.listEnabled(parsed.query, parsed.provider, limit).map(({ key, row }) => ({
      ref: { source: this.id, id: key }, label: row.title, origin: row.url,
      updatedAt: timestamp(row.updatedAt), provider: row.provider,
      messageCount: row.messageCount, partial: row.partial, syncedAt: timestamp(row.syncedAt),
    }))
  }

  async read(ref: { source: string; id: string }, window: ReferenceWindow, signal?: AbortSignal): Promise<ReferenceSnapshot> {
    if (ref.source !== this.id) throw new Error(`web-chat cannot read source ${ref.source}`)
    const provider = this.store.conversations.get(ref.id)?.provider
    if (provider !== undefined && !this.providerEnabled(provider)) {
      throw new ReferenceAnythingError(`${provider} conversations are switched off in Reference Anything settings`, 'SOURCE_DISABLED')
    }
    if (this.store.settings.historyMode === 'metadata-only') return this.readRemote(ref.id, window, signal)
    return this.store.read(ref.id, window)
  }

  private async readRemote(conversationKey: string, window: ReferenceWindow, signal?: AbortSignal): Promise<ReferenceSnapshot> {
    const conversation = this.store.conversations.get(conversationKey)
    if (!conversation || conversation.remoteMissing) {
      throw new ReferenceAnythingError(
        'conversation is missing from the local active-account index; ask the user to sync its provider and reselect it from the refreshed @ list, then retry',
        'REFERENCE_NOT_FOUND',
      )
    }
    let end: number | undefined = window.before
    if (window.cursor !== undefined) end = decodeLiveCursor(window.cursor, conversationKey)
    const rows = await this.liveDetail(conversation, signal)
    return this.liveSnapshot(conversationKey, conversation, projectRemoteTurns(rows, this.store.settings.includeThinking), end, window, rows)
```

</details>

**依据 4 · 源码核查**：[src/sources/web-chat/index.ts:513-546](https://github.com/Chael-Chael/dsh-reference-anything/blob/8e37dcde13aa31909fbd1239c468cfdbb3844f2b/src/sources/web-chat/index.ts#L513-L546)

后台同步受显式设定、现有任务与资格限制。

<details>
<summary>查看原文（34行）</summary>

```text
  private armAutoSync(): void {
    this.clearAutoSync()
    const settings = this.store.settings
    if (!settings.autoSync && !settings.syncOnStartup) return
    const period = settings.autoSyncMinutes * 60_000

    const tick = (): void => {
      if (this.sync.isRunning()) {
        this.ctx.logger.info('reference sync: skipping the auto-sync tick, a sync is still running')
        return
      }
      const providers = this.sync.eligibleProviders(settings.enabledProviders)
      if (providers.length === 0) {
        this.ctx.logger.info('reference sync: no provider is eligible for auto-sync right now')
        return
      }
      this.ctx.logger.info(`reference sync: auto-syncing ${providers.join(', ')}`)
      this.sync.start(providers, 'incremental', {
        // The tick's own gate is `isRunning`, so a job that never finishes
        // would silently cancel every later tick.
        deadlineMs: period * 2,
      })
    }

    // Jitter keeps every provider — and every dsh instance sharing a default
    // interval — off the same instant.
    if (settings.autoSync) {
      this.autoSyncInterval = setInterval(tick, jitter(period))
      this.autoSyncInterval.unref?.()
    }
    const delay = this.catchUpDelay(period)
    if (delay !== undefined) {
      this.autoSyncCatchUp = setTimeout(tick, delay)
      this.autoSyncCatchUp.unref?.()
```

</details>

**依据 5 · 源码核查**：[src/store/store.ts:264-275](https://github.com/Chael-Chael/dsh-reference-anything/blob/8e37dcde13aa31909fbd1239c468cfdbb3844f2b/src/store/store.ts#L264-L275)

本地镜像逐类删除。

<details>
<summary>查看原文（12行）</summary>

```text
  async remove(conversationKey: string): Promise<boolean> {
    if (!this.conversations.get(conversationKey)) return false
    for (const [key, revision] of this.revisions.entries()) {
      if (revision.conversationKey !== conversationKey) continue
      for (const chunkKey of revision.chunkKeys) await this.chunks.delete(chunkKey)
      await this.revisions.delete(key)
    }
    for (const [key, row] of this.attachments.entries()) {
      if (row.conversationKey === conversationKey) await this.attachments.delete(key)
    }
    await this.conversations.delete(conversationKey)
    return true
```

</details>

#### 缺口

- 没有外部服务实际可用、账单、第三方留存与版本矩阵。
  **影响**：无法判断长期节约或全部来源交付。
  **进一步探讨**：仅对授权来源用公开样本测首次、增量、断连和停用。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如果显示引用实际范围及远端读取动作，能减少误对齐和越界提交吗？

**研究主题**：新假设与验证

#### 完整回答

可提出把来源、对象、数据读取阶段和模型接收范围写进同一拟发送确认。比较现有静态标题、实际有限预览和带范围提示三种路径。用局部元数据、缺来源和同名对话作为负对照，考察选对对象、重新查证和误附正文的次数。若加确认仍不能区分本地与远端，或额外停顿明显超过手工复制，就只保留手动确认和原生路径。

#### 证据与依据

**依据 1 · 源码核查**：[src/reference-prestep.ts:127-144](https://github.com/Chael-Chael/dsh-reference-anything/blob/8e37dcde13aa31909fbd1239c468cfdbb3844f2b/src/reference-prestep.ts#L127-L144)

当前先确定用户选择和提示。

<details>
<summary>查看原文（18行）</summary>

```text
    for (const [index, original] of decision.messages.entries()) {
      if (original.source.kind !== 'user' || !messageText(original).some(mayContainReference)) continue
      try {
        const parsed = parseMessage(original), inputs = dedupe(parsed.references)
        if (!inputs.length) continue
        if (inputs.length > maxReferences) throw localError('INVALID_ARGUMENT', `at most ${maxReferences} references are allowed per message.`)
        const claimed = inputs.map(input => ({ input, claim: ctx.references.resolveMention(input.ref) }))
        // Only the user's @ grants: the object and, through parentOf, its children.
        for (const { input, claim } of claimed) {
          if (claim) ctx.references.grantPlugin(String(agent.session.id), claim.plugin.source, claim.id)
          else ctx.references.grant(String(agent.session.id), input.ref)
        }
        const entries: Entry[] = claimed.map(({ input, claim }) => claim
          ? { source: claim.plugin.source, id: claim.id, title: shortLabel(input.label ?? claim.id),
            notice: 'Preview not loaded: insufficient or unknown context budget. Read this id from the beginning (omit next).' }
          : { source: input.ref.source, id: input.ref.id, title: shortLabel(input.label ?? input.ref.id),
            error: { code: 'SOURCE_UNAVAILABLE', message: 'The plugin providing this reference source is not loaded. Ask the user to enable it and resend the reference.' } })
        plans.push({ index, parsed, inputs, plugins: claimed.map(row => row.claim?.plugin), entries })
```

</details>

**依据 2 · 源码核查**：[src/sources/web-chat/index.ts:146-178](https://github.com/Chael-Chael/dsh-reference-anything/blob/8e37dcde13aa31909fbd1239c468cfdbb3844f2b/src/sources/web-chat/index.ts#L146-L178)

元数据及读取阶段不同。

<details>
<summary>查看原文（33行）</summary>

```text
  async list(query: string, limit: number): Promise<ReferenceSummary[]> {
    const parsed = parseProviderQuery(query)
    // No excerpt here: this surface feeds the model, and mirrored conversation
    // text may only reach it inside `reference_read`'s untrusted-data envelope.
    return this.listEnabled(parsed.query, parsed.provider, limit).map(({ key, row }) => ({
      ref: { source: this.id, id: key }, label: row.title, origin: row.url,
      updatedAt: timestamp(row.updatedAt), provider: row.provider,
      messageCount: row.messageCount, partial: row.partial, syncedAt: timestamp(row.syncedAt),
    }))
  }

  async read(ref: { source: string; id: string }, window: ReferenceWindow, signal?: AbortSignal): Promise<ReferenceSnapshot> {
    if (ref.source !== this.id) throw new Error(`web-chat cannot read source ${ref.source}`)
    const provider = this.store.conversations.get(ref.id)?.provider
    if (provider !== undefined && !this.providerEnabled(provider)) {
      throw new ReferenceAnythingError(`${provider} conversations are switched off in Reference Anything settings`, 'SOURCE_DISABLED')
    }
    if (this.store.settings.historyMode === 'metadata-only') return this.readRemote(ref.id, window, signal)
    return this.store.read(ref.id, window)
  }

  private async readRemote(conversationKey: string, window: ReferenceWindow, signal?: AbortSignal): Promise<ReferenceSnapshot> {
    const conversation = this.store.conversations.get(conversationKey)
    if (!conversation || conversation.remoteMissing) {
      throw new ReferenceAnythingError(
        'conversation is missing from the local active-account index; ask the user to sync its provider and reselect it from the refreshed @ list, then retry',
        'REFERENCE_NOT_FOUND',
      )
    }
    let end: number | undefined = window.before
    if (window.cursor !== undefined) end = decodeLiveCursor(window.cursor, conversationKey)
    const rows = await this.liveDetail(conversation, signal)
    return this.liveSnapshot(conversationKey, conversation, projectRemoteTurns(rows, this.store.settings.includeThinking), end, window, rows)
```

</details>

**依据 3 · 源码核查**：[src/tool.ts:449-460](https://github.com/Chael-Chael/dsh-reference-anything/blob/8e37dcde13aa31909fbd1239c468cfdbb3844f2b/src/tool.ts#L449-L460)

可用作实际正文与附件回读基线。

<details>
<summary>查看原文（12行）</summary>

```text
        const call: ReferenceCall = { budget, signal: exec.signal, cwd: exec.agent?.session.header?.cwd ?? process.cwd() }
        // Anything that reveals an object's content needs the user's @; source-wide list/search return metadata only.
        if (id !== undefined) await ctx.references.assertPluginGranted(exec.agent?.session, plugin, id, call)
        exec.signal.throwIfAborted()
        if (op === 'read') {
          const base = args.as === 'image' || args.as === 'file' ? await prepareBase(plugin) : undefined
          const result = await plugin.read(id!, args, call)
          if (result.as === 'image' || result.as === 'file') return await materialize(plugin, { ...result, source: plugin.source, id: id! }, exec.signal, base ?? await prepareBase(plugin)) as never
          return gate(plugin, { ...result, source: plugin.source, id: id! }, budget) as never
        }
        const result = op === 'list' ? await plugin.list!(id, args, call) : await plugin.search!(id, args, call)
        return gate(plugin, result, budget) as never
```

</details>

#### 缺口

- 确认原型及效果没有实证。
  **影响**：不能判断增加的步骤是否值得。
  **进一步探讨**：在受控同名样本中分别记录选对对象与人工核查耗时。

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
