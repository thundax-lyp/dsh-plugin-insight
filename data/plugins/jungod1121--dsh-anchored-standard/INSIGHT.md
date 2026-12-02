# Anchored Standard

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[560530f](https://github.com/Jungod1121/dsh-anchored-standard/tree/560530f0e1af6dba3528ac8962f5e5e63951b1bb)

<!-- BEGIN META -->
[![GitHub ★ 27](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=27&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Jungod1121/dsh-anchored-standard)
<!-- END META -->

> **功能**：安装一种 DSH Agent/Preset，按第一条消息缩小首阶段工具目录，然后恢复标准工具。

> **亮点**：首阶段按修复、构建或模糊意图提供不同的小工具集，首次持久调用后扩大到原有集合，见 [Q01](#research-q01)、[Q02](#research-q02)。

> **主要限制**：实际替换提示时，首阶段只保留 persona，扩大后仍清上下文；模型可见工具集合不表示宿主执行授权，见 [Q03](#research-q03)。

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
  - [Q01 · 开发者的重复开局如何被改变？](#detail-section-11)
  - [Q02 · 什么事件会让目录恢复标准集合？](#detail-section-12)
  - [Q03 · 提示上下文和权限会变成什么？](#detail-section-13)
  - [Q04 · 怎样小范围比较，失败后如何恢复？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：用 DSH 启动重复修复或创建类开发任务，想让模型优先观察关键文件。

使用宿主原 Standard 或 Minimal，手工在第一条任务写清约束。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | 预设安装 | 复制声明文件 | 已有内容保留 | 
 | 首阶段 | 呈现小工具目录 | 依赖会话首条消息与组装 | 
 | 扩大 | 首次持久调用后扩大目录 | 仍会清部分上下文 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | 兼容 DSH Agent preset、systemPrompt 与工具 | 启动 | 安装预设并挂提示回调 | 无法呈现所述策略 | 
 | 用户预设目录可写 | 安装 | 复制三个打包文件 | 记录失败但 bundle 不一定失败 | 
 | 已知模型和同任务基线 | 试用 | 比较轨迹 | 无法区分模型差异 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 准备 | 在隔离 profile 核对预设来源 | 可恢复原默认及用户文件 | 
 | 观察 | 读首次与后续请求的工具和上下文 | 确认真实计划约束 | 
 | 退出 | 恢复原预设并查残留 | 已复制文件需单独处理 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | 本地预设文件 | 区分本地资料与包原件 | 兼容版本未验证 | 
 | 持续 | 普通模型请求 | 观察分类错误和重跑 | 节时与上下文影响无测量 | 
 | 退出 | 备份目录及恢复宿主默认 | 复核独立文件状态 | 停 bundle 不自动清预设 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 起始工具 | 任务匹配及第一次工具事件之后扩大 | 模型效果与稳定性 | 
 | 上下文 | 源码能追踪哪些分支置空 | 实际权限仍需宿主核对 |

> **思考**：实际替换提示时，首阶段只保留 persona，扩大后仍清上下文；模型可见工具集合不表示宿主执行授权，见 [Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：首阶段按修复、构建或模糊意图提供不同的小工具集，首次持久调用后扩大到原有集合，见 [Q01](#research-q01)、[Q02](#research-q02)。

把预设复制与实际请求组装分成两层，便于分别检查。

<a id="detail-section-5"></a>

### 1.4 主要限制

实际替换提示时，首阶段只保留 persona，扩大后仍清上下文；模型可见工具集合不表示宿主执行授权，见 [Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

先观察计划与上下文在真实宿主的行为。[Q04](#research-q04) 未确认时使用原 Standard 并在任务里写关键约束。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查根安装、提示分支和本地文件边界。效果、计划模式及实际安全策略均未运行。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、index.js、package.json、preset/agent.cordis.yml、preset/tool-bootstrap.mjs 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 npm 入口、预设复制、实际提示回调、两期分支和失败退路。
- 下一步：在授权隔离 profile 对比同模型普通任务，检查原约束和粗粒度退场。

**分析版本**

- **仓库**：[Jungod1121/dsh-anchored-standard](https://github.com/Jungod1121/dsh-anchored-standard)
- **版本号**：1.2.1（[固定提交 560530f](https://github.com/Jungod1121/dsh-anchored-standard/tree/560530f0e1af6dba3528ac8962f5e5e63951b1bb)）
- **版本日期**：2026-08-16（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

用相同模型和任务分别跑原 Standard 及该预设，对比首次动作与最终正确性，见 [Q04](#research-q04)。

在授权隔离 profile 对比同模型普通任务，检查原约束和粗粒度退场。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 1 | 87 | 57 | 22 | — |
| .mjs | source | 1 | 258 | 158 | 72 | — |
| .md | source | 2 | 287 | — | — | 2015 |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-02），可前往 [GitHub Issues](https://github.com/Jungod1121/dsh-anchored-standard/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：开发者能否用任务感知首阶段缩小工具噪声，同时保留规划、上下文和原预设退路？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 开发者的重复开局如何被改变？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

修复或维护时给首阶段 shell、读、改；构建给 shell、读、写；模糊则仅保留基本集合。团队不用每次重新指定预设工具顺序，但原 Standard 允许手工写约束并保留信息，实际选路质量待对照。根插件会从包复制三个预设文件，需由宿主选择该预设才走其逻辑。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:50-85](https://github.com/Jungod1121/dsh-anchored-standard/blob/560530f0e1af6dba3528ac8962f5e5e63951b1bb/index.js#L50-L85)

用户预设目录及复制条件。

<details>
<summary>查看原文（36行）</summary>

```text
  try {
    const packageDir = dirname(fileURLToPath(import.meta.url))
    const sourceDir = join(packageDir, 'preset')
    const dshHome = process.env.DSH_HOME || join(homedir(), '.dsh')
    const targetDir = join(dshHome, '.agent-presets', PRESET_ID)

    await mkdir(targetDir, { recursive: true })

    let installed = 0
    let kept = 0
    for (const file of PRESET_FILES) {
      const source = join(sourceDir, file)
      const target = join(targetDir, file)
      const content = await readFile(source)
      if (existsSync(target)) {
        const existing = await readFile(target)
        if (existing.equals(content)) continue
        log.warn(`${name}: ${target} exists with different content; leaving it untouched`)
        kept += 1
        continue
      }
      await writeFile(target, content)
      installed += 1
    }

    log.info(
      installed > 0
        ? `${name}: installed preset '${PRESET_ID}' (${installed} file(s)) at ${targetDir}`
        : kept > 0
          ? `${name}: preset '${PRESET_ID}' already present at ${targetDir} (${kept} locally edited file(s) kept untouched)`
          : `${name}: preset '${PRESET_ID}' already present and up to date at ${targetDir}`,
    )
    log.info(`${name}: the '${PRESET_ID}' preset is now selectable for new sessions; set settings 'agent-presets.default' to make it the default.`)
  } catch (error) {
    // An installer failure must never take the bundle down with it.
    log.warn(`${name}: preset install failed (plugin continues without it): ${String((error && error.message) || error)}`)
```

</details>

**依据 2 · 源码核查**：[preset/agent.cordis.yml:204-205](https://github.com/Jungod1121/dsh-anchored-standard/blob/560530f0e1af6dba3528ac8962f5e5e63951b1bb/preset/agent.cordis.yml#L204-L205)

实际预设加载本地组装插件。

```text
- id: tool-bootstrap
  name: ./tool-bootstrap.mjs
```

**依据 3 · 源码核查**：[preset/tool-bootstrap.mjs:113-120](https://github.com/Jungod1121/dsh-anchored-standard/blob/560530f0e1af6dba3528ac8962f5e5e63951b1bb/preset/tool-bootstrap.mjs#L113-L120)

三类工具集合。

```text
/** Bootstrap catalogs per mode. `glob`/`grep` are deliberately absent
 *  (xiaobright boundary probes); edit/write are anchor-safe. */
export function coreFor(mode, shell) {
  const common = [shell, 'read']
  if (mode === 'spec') return [...common, 'edit']
  if (mode === 'react') return [...common, 'write']
  return common // weak: conservative minimal anchor
}
```

#### 缺口

- 真实初始动作是否更好未知
  **影响**：分类有误可能少看关键工具
  **进一步探讨**：同一模型比较简单修复和构建

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 什么事件会让目录恢复标准集合？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

组装时为会话挑选模式并保存。同会话事件出现持久的 tool/call 就被标成扩大阶段；已有扩大记录直接复用。开始阶段只在找到平台 shell 时过滤当前目录，普通组装失败返回原内容。工具事件出现与执行是否成功要分别看。

#### 证据与依据

**依据 1 · 源码核查**：[preset/tool-bootstrap.mjs:195-210](https://github.com/Jungod1121/dsh-anchored-standard/blob/560530f0e1af6dba3528ac8962f5e5e63951b1bb/preset/tool-bootstrap.mjs#L195-L210)

模式及持久事件。

<details>
<summary>查看原文（16行）</summary>

```text
  const resolveMode = (session) => {
    if (modes.has(session.id)) return modes.get(session.id)
    const cached = firstTexts.get(session.id)
    const mode = cached !== undefined && cached.trim() !== ''
      ? classifyTask(cached)
      : sessionMode(session)
    modes.set(session.id, mode)
    return mode
  }

  const isPromoted = (session) => {
    if (promoted.has(session.id)) return true
    if (!Array.isArray(session.events)) return true
    const hit = session.events.some((event) => event && event.type === 'tool/call')
    if (hit) promoted.add(session.id)
    return hit
```

</details>

**依据 2 · 源码核查**：[preset/tool-bootstrap.mjs:213-255](https://github.com/Jungod1121/dsh-anchored-standard/blob/560530f0e1af6dba3528ac8962f5e5e63951b1bb/preset/tool-bootstrap.mjs#L213-L255)

组装、扩容、工具过滤及失败退出。

<details>
<summary>查看原文（43行）</summary>

```text
  ctx.on('system-prompt/assemble', async (assembly, context, next) => {
    // Downstream errors propagate untouched; only this filter's own logic is guarded.
    const assembled = await next()
    try {
      const agent = context && context.agent
      const session = agent ? agent.session : undefined
      if (session === undefined) return assembled
      const mode = resolveMode(session)
      const modelId = (agent.options && agent.options.model) || ''
      const persona = personaFor(mode, modelId)

      if (isPromoted(session)) {
        // Promoted: full catalog; persona stays; contexts cleared; the other
        // sections (plan-mode etc.) come back for the rest of the session.
        return {
          ...assembled,
          sections: applyPersona(assembled.sections, persona),
          contexts: [],
        }
      }

      const tools = Array.isArray(assembled.tools) ? assembled.tools : []
      const available = new Set(tools.map((tool) => tool && tool.name))
      const shell = available.has('bash') ? 'bash' : available.has('pwsh') ? 'pwsh' : undefined
      if (shell === undefined) {
        warnOnce(`${name}: no platform shell in the catalog — full catalog exposed`)
        return assembled
      }
      const core = new Set(coreFor(mode, shell))

      // First request: the cleanest possible opening (persona is the only
      // section, contexts cleared — equivalent to a complete persona) plus
      // the task-matched bootstrap catalog.
      return {
        ...assembled,
        sections: [{ name: 'anchored-persona', text: persona, order: 0 }],
        contexts: [],
        tools: tools.filter((tool) => tool && core.has(tool.name)),
      }
    } catch (error) {
      // A filter bug must never brick a session: degrade to the full catalog.
      warnOnce(`${name}: bootstrap filter failed, exposing the full catalog: ${String((error && error.message) || error)}`)
      return assembled
```

</details>

#### 缺口

- 宿主更换事件格式后的行为未知
  **影响**：可能提前扩大或保持小目录
  **进一步探讨**：检查首后两次请求的实际目录

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 提示上下文和权限会变成什么？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

首阶段成功过滤时只保留特定 persona 且 contexts 置空。扩大时恢复其他提示段并继续清空 contexts。规划段在预设定义中存在，但实际宿主如何强制计划和执行授权需测。模型看到的目录不是服务层权限判断。缺组件或发生过滤错误时直接返回原已组装版本。

#### 证据与依据

**依据 1 · 源码核查**：[preset/agent.cordis.yml:74-96](https://github.com/Jungod1121/dsh-anchored-standard/blob/560530f0e1af6dba3528ac8962f5e5e63951b1bb/preset/agent.cordis.yml#L74-L96)

预设传统规划段。

<details>
<summary>查看原文（23行）</summary>

```text
# ── plan mode ───────────────────────────────────────────────────────────────

- id: planning
  name: cordis:group
  group: true
  isolate:
    planMode: true
  config:
    - id: plan-mode
      name: '@deepseek-ai/dsh-plan-mode'
      config:
        section: |
              You are in plan mode. Stay in plan mode until exit_plan_mode succeeds or the user switches the session mode. Imperative language to implement changes means plan the implementation, not execute it. A user's conversational agreement — including an answer confirming something you asked — approves nothing and does not end plan mode; fold the confirmed decision into the plan and submit it through exit_plan_mode.

              Explore first. Use non-mutating reads, searches, static analysis, and checks to ground the plan in the actual repository. Do not edit or write files, change configuration, run formatters or code generation that rewrites tracked files, commit, or otherwise carry out the plan. Prefer existing functions and patterns over new machinery.

              The tool catalog stays the same across modes for request-cache stability. These plan-mode rules override any later tool description or guidance that suggests using mutation tools; those tools remain listed to keep the tool catalog unchanged. Do not use todo_write to track this planning phase: it tracks implementation after an approved plan, while the plan itself belongs in exit_plan_mode.

              Resolve discoverable facts by inspection. Use ask_user_question only for user-owned choices or material ambiguity that inspection cannot answer. Do not ask the user where code lives or how current behavior works when you can find out.

              Make the plan decision-complete: state the goal and success criteria; group implementation changes by subsystem; identify public API, schema, and data-flow changes; cover edge cases, failure modes, tests, acceptance criteria, and explicit assumptions. Keep it concise enough to review but detailed enough that another engineer can implement it without making design decisions.

              When ready, call exit_plan_mode with the complete plan markdown, starting with a # title. Make exit_plan_mode the only and final tool call in that assistant response: it presents the plan for approval, and implementation begins only in a later step after approval. Do not paste the final plan as a plain reply or ask "should I proceed?" through prose or ask_user_question. If review rejects it, incorporate the feedback and present again. If the review channel is unavailable or aborted, stay in plan mode and ask the user to switch modes manually; do not proceed with implementation.
```

</details>

**依据 2 · 源码核查**：[preset/tool-bootstrap.mjs:224-255](https://github.com/Jungod1121/dsh-anchored-standard/blob/560530f0e1af6dba3528ac8962f5e5e63951b1bb/preset/tool-bootstrap.mjs#L224-L255)

真实两阶段处理与失败返回。

<details>
<summary>查看原文（32行）</summary>

```text
      if (isPromoted(session)) {
        // Promoted: full catalog; persona stays; contexts cleared; the other
        // sections (plan-mode etc.) come back for the rest of the session.
        return {
          ...assembled,
          sections: applyPersona(assembled.sections, persona),
          contexts: [],
        }
      }

      const tools = Array.isArray(assembled.tools) ? assembled.tools : []
      const available = new Set(tools.map((tool) => tool && tool.name))
      const shell = available.has('bash') ? 'bash' : available.has('pwsh') ? 'pwsh' : undefined
      if (shell === undefined) {
        warnOnce(`${name}: no platform shell in the catalog — full catalog exposed`)
        return assembled
      }
      const core = new Set(coreFor(mode, shell))

      // First request: the cleanest possible opening (persona is the only
      // section, contexts cleared — equivalent to a complete persona) plus
      // the task-matched bootstrap catalog.
      return {
        ...assembled,
        sections: [{ name: 'anchored-persona', text: persona, order: 0 }],
        contexts: [],
        tools: tools.filter((tool) => tool && core.has(tool.name)),
      }
    } catch (error) {
      // A filter bug must never brick a session: degrade to the full catalog.
      warnOnce(`${name}: bootstrap filter failed, exposing the full catalog: ${String((error && error.message) || error)}`)
      return assembled
```

</details>

#### 缺口

- 实际规划批准是否仍强制未知
  **影响**：不应依赖此目录作为安全边界
  **进一步探讨**：在真实受控宿主核对计划与权限分层

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样小范围比较，失败后如何恢复？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

在隔离 profile 记录原预设，用同一模型、同一自有样本比较工具第一步、完成正确性和纠错人时。安装只补缺文件、保留不同内容，复制非整体更新；移除 bundle 后已复制预设需要独立检查。若缺计划与必要上下文，切回原 Standard。

#### 证据与依据

**依据 1 · 作者声明**：[index.js:10-17](https://github.com/Jungod1121/dsh-anchored-standard/blob/560530f0e1af6dba3528ac8962f5e5e63951b1bb/index.js#L10-L17)

作者说明已有文件和卸载的边界。

```text
 * Idempotent and non-destructive:
 *  - a missing target file is written;
 *  - an identical target file is left untouched (no-op);
 *  - a DIFFERENT target file is left untouched with a one-time-ish warning,
 *    so a locally edited preset is never overwritten.
 * Uninstalling this bundle never deletes the installed preset — delete the
 * `anchored-standard` directory under the user preset root manually if you
 * want it gone.
```

**依据 2 · 源码核查**：[index.js:50-85](https://github.com/Jungod1121/dsh-anchored-standard/blob/560530f0e1af6dba3528ac8962f5e5e63951b1bb/index.js#L50-L85)

实际逐文件检查、复制和无完整事务。

<details>
<summary>查看原文（36行）</summary>

```text
  try {
    const packageDir = dirname(fileURLToPath(import.meta.url))
    const sourceDir = join(packageDir, 'preset')
    const dshHome = process.env.DSH_HOME || join(homedir(), '.dsh')
    const targetDir = join(dshHome, '.agent-presets', PRESET_ID)

    await mkdir(targetDir, { recursive: true })

    let installed = 0
    let kept = 0
    for (const file of PRESET_FILES) {
      const source = join(sourceDir, file)
      const target = join(targetDir, file)
      const content = await readFile(source)
      if (existsSync(target)) {
        const existing = await readFile(target)
        if (existing.equals(content)) continue
        log.warn(`${name}: ${target} exists with different content; leaving it untouched`)
        kept += 1
        continue
      }
      await writeFile(target, content)
      installed += 1
    }

    log.info(
      installed > 0
        ? `${name}: installed preset '${PRESET_ID}' (${installed} file(s)) at ${targetDir}`
        : kept > 0
          ? `${name}: preset '${PRESET_ID}' already present at ${targetDir} (${kept} locally edited file(s) kept untouched)`
          : `${name}: preset '${PRESET_ID}' already present and up to date at ${targetDir}`,
    )
    log.info(`${name}: the '${PRESET_ID}' preset is now selectable for new sessions; set settings 'agent-presets.default' to make it the default.`)
  } catch (error) {
    // An installer failure must never take the bundle down with it.
    log.warn(`${name}: preset install failed (plugin continues without it): ${String((error && error.message) || error)}`)
```

</details>

**依据 3 · 源码核查**：[preset/tool-bootstrap.mjs:224-255](https://github.com/Jungod1121/dsh-anchored-standard/blob/560530f0e1af6dba3528ac8962f5e5e63951b1bb/preset/tool-bootstrap.mjs#L224-L255)

对照的请求状态分支。

<details>
<summary>查看原文（32行）</summary>

```text
      if (isPromoted(session)) {
        // Promoted: full catalog; persona stays; contexts cleared; the other
        // sections (plan-mode etc.) come back for the rest of the session.
        return {
          ...assembled,
          sections: applyPersona(assembled.sections, persona),
          contexts: [],
        }
      }

      const tools = Array.isArray(assembled.tools) ? assembled.tools : []
      const available = new Set(tools.map((tool) => tool && tool.name))
      const shell = available.has('bash') ? 'bash' : available.has('pwsh') ? 'pwsh' : undefined
      if (shell === undefined) {
        warnOnce(`${name}: no platform shell in the catalog — full catalog exposed`)
        return assembled
      }
      const core = new Set(coreFor(mode, shell))

      // First request: the cleanest possible opening (persona is the only
      // section, contexts cleared — equivalent to a complete persona) plus
      // the task-matched bootstrap catalog.
      return {
        ...assembled,
        sections: [{ name: 'anchored-persona', text: persona, order: 0 }],
        contexts: [],
        tools: tools.filter((tool) => tool && core.has(tool.name)),
      }
    } catch (error) {
      // A filter bug must never brick a session: degrade to the full catalog.
      warnOnce(`${name}: bootstrap filter failed, exposing the full catalog: ${String((error && error.message) || error)}`)
      return assembled
```

</details>

#### 缺口

- 时间和真实回退未运行
  **影响**：仅观察先于部署
  **进一步探讨**：记录每次关键工具选择和最终结果

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
