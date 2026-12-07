# DSH Workflow Lite

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)

源码版本：[8de66e7](https://github.com/xiaoso456/dsh-workflow-lite/tree/8de66e703756b7adf50cbe6767ed02eeea807602)

<!-- BEGIN META -->
[![GitHub ★ 317](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=317&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/xiaoso456/dsh-workflow-lite) [![npm 30d 4,204](https://img.shields.io/static/v1?label=npm+30d&message=4%2C204&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@xiaoso/dsh-workflow-lite) [![最新发布 2026-11-30](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-30&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@xiaoso/dsh-workflow-lite)
<!-- END META -->

> **功能**：在 DSH 会话中绘制流程图、编译步骤与提示，并查看工作流实例的运行记录。

> **亮点**：[Q01](#research-q01) 将可编辑图、按步提示及实例边界放在同一会话。

> **主要限制**：[Q02](#research-q02) 状态记录不等于独立执行证据。[Q03](#research-q03) 的触发实验需要另查宿主环境。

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
  - [Q01 · 多步骤文档任务怎样从可编辑图变成会话可用的计划？](#detail-section-11)
  - [Q02 · 状态记录和下一步建议分别能证明什么？](#detail-section-12)
  - [Q03 · 可选触发器会把哪些责任留给宿主与用户？](#detail-section-13)
  - [Q04 · 什么对照可以证明工作流比手工步骤更值得维护？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：适合重复撰写需要多步校对的文档、希望检查执行进展的 DSH 用户。

手写步骤和文件记录也能检查结果，但需要维护者同步任务顺序和进度。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 图与计划 | 把多步提示整理为可查计划 | 编译失败应先修图 |
| 实例记录 | 管理进度和人工暂停 | 核对实际输出 |
| 画布 | 编辑并观察会话任务 | 依赖客户端插槽 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| 兼容 DSH 和工具服务 | 必需 | 编译及运行阶段接线 | 无法使用计划入口 |
| 已知输入且可验证文件 | 文档任务需要 | 验收产出 | 回到人工清单 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 编译 | 用户准备输入并校对提示 | 计划无阻断项 |
| 回读 | 逐项确认文件及状态 | 冲突时暂停并查产物 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次 | 测试 profile | 编写图、输入和判据 | 用时未知 |
| 持续与恢复 | 模型使用及实例记录 | 验收、暂停和复核 | 复跑成本未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 步骤复用 | 独立计划与实例 | 实际遵循能力和节时 |
| 阶段回读 | 模型状态和用户操作 | 操作实际完成率 |

> **思考**：[Q02](#research-q02) 状态记录不等于独立执行证据。[Q03](#research-q03) 的触发实验需要另查宿主环境。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 将可编辑图、按步提示及实例边界放在同一会话。

[Q01](#research-q01) 明确区分编译错误、只读整卷和建立实例，便于判断下一步。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 状态记录不等于独立执行证据。[Q03](#research-q03) 的触发实验需要另查宿主环境。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先用一个两至三步文档样例比较手工结果，保留人工确认和关停。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持计划编译和状态记录。模型执行、宿主互操作与结果质量未实测。

- 已检查：作者 README、包清单、源码路径 README.md、cordis.patch.yml、package.json、src/client/index.ts、src/host/runs/skill.ts、src/host/tool/tool.ts、src/shared/compile.ts、tsdown.config.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包的主工具、图编译、状态与实验触发声明。未运行工作流或触发器。
- 下一步：同一公开任务比较手工与图计划的产出、状态和恢复结果。

**分析版本**

- **仓库**：[xiaoso456/dsh-workflow-lite](https://github.com/xiaoso456/dsh-workflow-lite)
- **版本号**：0.13.1（[固定提交 8de66e7](https://github.com/xiaoso456/dsh-workflow-lite/tree/8de66e703756b7adf50cbe6767ed02eeea807602)）
- **版本日期**：2026-12-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 提出并列展示状态与实际确认输出，验证能否减少误恢复。

同一公开任务比较手工与图计划的产出、状态和恢复结果。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 85 | 6404 | — | — | 95410 |
| .mjs | source | 6 | 854 | 595 | 199 | — |
| .ts | source | 457 | 84508 | 66022 | 12780 | — |
| .md | example | 14 | 390 | — | — | 3583 |
| .tsx | source | 308 | 62863 | 53837 | 6770 | — |
| .ts | test | 139 | 26558 | 23867 | 549 | — |
| .mjs | test | 27 | 15044 | 13181 | 1310 | — |
| .mts | test | 1 | 358 | 318 | 24 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/xiaoso456/dsh-workflow-lite/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=4&color=737b86&logo=github)](https://github.com/xiaoso456/dsh-workflow-lite/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/xiaoso456/dsh-workflow-lite/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：怎样用可编辑工作流约束 DSH 会话的文档任务，同时区分计划、运行状态和实际交付？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 多步骤文档任务怎样从可编辑图变成会话可用的计划？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

重复做先搜集、再起草、最后校对的 DSH 用户可以先在会话画布表达步骤和依赖，再使模型按编译计划做任务。流程图绑定当前会话，宿主工具加载记录中的工作流和输入，保存级问题阻断加载，编译问题拒绝生成残缺计划。供人阅读的整卷版不建立实例，派发版本才会建立实例，并为各步骤生成原提示及输入产出约定。相比一次长提示，使用者可以核对步骤依赖及每步材料，但合格结果仍是独立完成并核过的文档。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.ts:75-94](https://github.com/xiaoso456/dsh-workflow-lite/blob/8de66e703756b7adf50cbe6767ed02eeea807602/src/client/index.ts#L75-L94)

会话视图挂载并绑定当前会话。

<details>
<summary>查看原文（20行）</summary>

```text
  ctx.slots.inject('conversation.view', () =>
    ctx.slots.register(
      {
        name: 'conversation.view',
        id: 'workflow-lite',
        order: 20,
        label: () =>
          ctx.locale.getLocale().active.startsWith('zh') ? zh['tab.label'] : en['tab.label'],
        locale: NS,
        // 会话页的 tab 拿得到当前会话：工作流实例按会话归属（打开 tab 时默认显示本会话的当前实例）。
        inject: (sessionId): WorkflowViewInjected => ({
          rpc,
          sessionId: String(sessionId),
          sessions,
          desktop,
        }),
      },
      WorkflowView,
    ),
  )
```

</details>

**依据 2 · 源码核查**：[src/host/tool/tool.ts:355-415](https://github.com/xiaoso456/dsh-workflow-lite/blob/8de66e703756b7adf50cbe6767ed02eeea807602/src/host/tool/tool.ts#L355-L415)

区分加载失败、整卷阅读与创建实例。

<details>
<summary>查看原文（61行）</summary>

```text
      case 'compile': {
        const workflowId = args.workflow_id
        const identity = workflowId === undefined ? undefined : repository.workflowById(workflowId)
        if (workflowId !== undefined && identity === undefined) {
          return errorValue({ error: { code: 'not_found', message: '该 ID 的工作流不存在' } })
        }
        const requested = requireWorkflow(args.workflow)
        const name = identity?.name ?? requested
        if (name === null) return missingWorkflow()
        const runs = deps.runs
        const answers = answersOf(args)
        if (typeof answers === 'string') {
          return errorValue({ error: { code: 'invalid_args', message: answers } })
        }
        const load = await repository.load(name)
        if (!load.exists) {
          return errorValue({ error: { code: 'not_found', message: `图 ${name} 不存在` } })
        }
        if (!load.loadable || load.document === null) {
          return errorValue({
            error: {
              code: 'blocked',
              message: `图 ${name} 有保存级问题，无法加载：${load.problems.map((p) => p.message).join('；')}`,
              detail: { problems: load.problems },
            },
          })
        }
        if (workflowId !== undefined && load.document.workflowId !== workflowId) {
          return errorValue({
            error: { code: 'not_found', message: '该 ID 的工作流已改变，请重试' },
          })
        }
        // 整卷版是给人看的：不建实例，路径里留着 {instance}。
        if (args.full === true || runs === undefined) {
          const outcome = await compileDocument(
            deps.dataDir(),
            name,
            load.document,
            load.problems,
            {
              ...(args.full === true ? { full: true } : {}),
              ...(args.goal === undefined ? {} : { goal: args.goal }),
              ...(answers === undefined ? {} : { answers }),
            },
            cwdOf(exec),
          )
          if (!outcome.ok) return errorValue(outcome)
          return finish(outcome.result)
        }
        // 派发版：建一个工作流实例，按它出计划（和画布上点「执行」之后 resume 拿到的一样）。
        const outcome = await runs.compile({
          workflow: name,
          document: load.document,
          problems: load.problems,
          session,
          ...(args.goal === undefined ? {} : { goal: args.goal }),
          answers: answers ?? {},
          ...(typeof args.fire === 'string' && args.fire !== '' ? { fire: args.fire } : {}),
        })
        if (!outcome.ok) return errorValue(outcome)
        return finish(outcome.result)
```

</details>

**依据 3 · 源码核查**：[src/shared/compile.ts:54-98](https://github.com/xiaoso456/dsh-workflow-lite/blob/8de66e703756b7adf50cbe6767ed02eeea807602/src/shared/compile.ts#L54-L98)

拒绝不完整图，派发计划及独立步骤包含实际提示。

<details>
<summary>查看原文（45行）</summary>

```text
export function buildPlan(
  facts: PlanFacts,
  analysis: GraphAnalysis,
  options?: PlanOptions,
): PlanResult {
  const problems = compileProblemsOf(facts, options)
  if (problems.length > 0) return { plan: '', problems }
  return { plan: renderPlan(facts, analysis, options, false), problems: [] }
}

/**
 * 整卷版：**同一份段结构**，但把"路径引用"换成"内联正文"（给人和存档）。
 *
 * 「流程」表不再有「任务描述」列（路径是本机私有的、带不走），资源逐项带上说明，
 * 末尾追加「步骤正文」，按执行顺序逐步骤内联 `data.prompt` 原文。
 * 有编译级问题时返回空串（与派发版的失败姿态一致——不替它编内容、也不给空正文放行）。
 */
export function buildFullText(
  facts: PlanFacts,
  analysis: GraphAnalysis,
  options?: PlanOptions,
): string {
  if (compileProblemsOf(facts, options).length > 0) return ''
  return renderPlan(facts, analysis, options, true)
}

/**
 * 各步骤的任务描述（`id` → 正文）：标题与它在图里的位置、提示词原文，末尾附上通用约定、
 * 这一步读写的资源（写文件的定义在前，路径已拼好、说明原样）和回复要求。执行者只读这一份就知道
 * 写哪、怎么写，不靠编排者转述——转述几轮之后，同一份文件每轮的写法都不一样。
 */
export function buildTaskTexts(
  facts: PlanFacts,
  analysis: GraphAnalysis,
  options?: Pick<PlanOptions, 'skill'>,
): Map<string, string> {
  const ctx = buildContext(facts, analysis, options?.skill)
  const texts = new Map<string, string>()
  for (const id of analysis.nodeIds) {
    const prompt = ctx.nodes.get(id)?.data.prompt
    if (typeof prompt !== 'string') continue
    texts.set(id, taskText(facts, ctx, id, prompt))
  }
  return texts
}
```

</details>

#### 缺口

- 未执行固定工作流以比较生成质量。
  **影响**：源码证实编译，不能保证模型遵循每个步骤。
  **进一步探讨**：用独立公开样例和手工长提示比对交付结果。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 状态记录和下一步建议分别能证明什么？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

工作流工具允许模型记录步骤和运行状态，按所存进度回读或观察下一步；用户也能在界面调整，收到变动通知后再核对。人工等待和取消在规则中分别要求停下来检查。状态表示插件保存的报告及计划进展，不能证明每个动作被执行，运行者仍需回查输出文件、实验结果和相应实例。纯编译路径不会独立运行节点。若模型已写文件而未记状态，从业务结果重新判断，不按状态图盲重跑。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/tool/tool.ts:404-442](https://github.com/xiaoso456/dsh-workflow-lite/blob/8de66e703756b7adf50cbe6767ed02eeea807602/src/host/tool/tool.ts#L404-L442)

运行实例、列表和状态入口独立。

<details>
<summary>查看原文（39行）</summary>

```text
        // 派发版：建一个工作流实例，按它出计划（和画布上点「执行」之后 resume 拿到的一样）。
        const outcome = await runs.compile({
          workflow: name,
          document: load.document,
          problems: load.problems,
          session,
          ...(args.goal === undefined ? {} : { goal: args.goal }),
          answers: answers ?? {},
          ...(typeof args.fire === 'string' && args.fire !== '' ? { fire: args.fire } : {}),
        })
        if (!outcome.ok) return errorValue(outcome)
        return finish(outcome.result)
      }

      case 'runs': {
        if (deps.runs === undefined) return noRuns()
        const list = await deps.runs.list(session.id, args.all === true || session.id === undefined)
        return finish({ instances: list })
      }

      case 'resume': {
        if (deps.runs === undefined) return noRuns()
        const outcome = await deps.runs.resume(
          args.instance === undefined || args.instance === '' ? undefined : args.instance,
          session,
        )
        if (!outcome.ok) return errorValue(outcome)
        return finish(outcome.result)
      }

      case 'state': {
        if (deps.runs === undefined) return noRuns()
        const patch = statePatchOf(args)
        if (typeof patch === 'string') {
          return errorValue({ error: { code: 'invalid_args', message: patch } })
        }
        const outcome = await deps.runs.state(
          args.instance === undefined || args.instance === '' ? undefined : args.instance,
          session,
```

</details>

**依据 2 · 源码核查**：[src/host/runs/skill.ts:27-42](https://github.com/xiaoso456/dsh-workflow-lite/blob/8de66e703756b7adf50cbe6767ed02eeea807602/src/host/runs/skill.ts#L27-L42)

插件提供状态回读和记录规则。

<details>
<summary>查看原文（16行）</summary>

```text
## 怎么记：\`state\` 动作

**只用 \`workflow_lite\` 的 \`state\` 动作，不要直接编辑状态文件。** 插件替你做三件事：

- 改步骤状态时补上 \`round\`（重新 running 算新的一轮）、\`startedAt\` / \`finishedAt\`；
- 每处状态变化往流水 \`log\` 追加一条，更新 \`updatedAt\`；
- 改完整份校验：不合法就整次拒绝（什么都不写），返回 \`路径: 问题（可选值…）\` 的清单，照着改了再调一次。

不带任何改动调用 \`state\` 就是查看当前状态（各步骤状态、进度、最近几条流水）。

参数：

| 参数 | 含义 |
|---|---|
| instance | 实例 id；缺省 = 本会话当前的实例 |
| status | 整体状态：pending / running / waiting / done / failed / cancelled |
```

</details>

**依据 3 · 源码核查**：[src/host/runs/skill.ts:140-151](https://github.com/xiaoso456/dsh-workflow-lite/blob/8de66e703756b7adf50cbe6767ed02eeea807602/src/host/runs/skill.ts#L140-L151)

用户指派下一步、等待和取消改变后续模型选择。

<details>
<summary>查看原文（12行）</summary>

```text
3. 被打断的步骤重做这一轮（状态已经是 running，不用再改）；循环回到的步骤照常改成 running，插件算新的一轮。

平时每次调用 \`state\` 也会回 \`last\` 和 \`next\`：你打算做的和 \`next\` 对不上时（比如判定是 fail，\`next\` 却不是修复那一步），先停下核对状态再继续。

## 用户改了状态

用户在画布上改完点「保存并通知模型」，你会收到一条通知，列出改了哪些字段和改完后的执行位置，可能带用户的说明。用户可以**指定下一步**（状态里的 \`next\`，\`next\` 返回里 reason 是 \`pinned\`）：先做指定的步骤，你把它改成 running 时插件自动取消指定；指定之前没接上的交接不用再补。其余按最新状态调整：改回 pending 的步骤要重新执行；skipped 的不再执行；整体 waiting 就停下来问用户；cancelled 就结束并汇报。拿不准当前状态时，不带改动调用一次 state 看看。

## 用户改了图

用户也能在画布上改这次执行的图：改提示词、加删步骤、改连线与条件、改资源。保存后你会收到「用户修改了 … 的图」的通知，列出改了什么。收到后先调用 \`workflow_lite\` 的 \`resume\`（instance 同一个）拿最新的计划，按新计划接着做：做完的步骤不用重做（除非状态被改回 pending），新加的步骤（状态是 pending）按计划的顺序补上，删掉的不再做。各步骤的任务描述文件已经换成新的。执行过的步骤用户删不掉，只能改成 skipped。

```

</details>

#### 缺口

- 没有中途停止、模型遗漏记录或重复执行的现场对照。
  **影响**：不能先验保证恢复正确或完全幂等。
  **进一步探讨**：用可恢复文档样例人为停一次，独立回读文件及实例。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 可选触发器会把哪些责任留给宿主与用户？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、效果与总成本

#### 完整回答

常规编译只需要兼容的 DSH 服务、工具和会话客户端。实验触发器可在宿主运行期间发起流程，界面提供管理与暂停入口；按作者说明，部分本机检查与监视在宿主身份环境执行，故不将外部命令当普通画布说明。导出时不仅要核对图和资源，还要确认是否携带触发状态与敏感设置。在个人试用中先保持触发器关闭，用手工启动检查输出和恢复。首次绘图、写提示、验证条件和持续复核都耗费人时，调用次数和运行资源取决于模型与任务。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:67-89](https://github.com/xiaoso456/dsh-workflow-lite/blob/8de66e703756b7adf50cbe6767ed02eeea807602/package.json#L67-L89)

客户端与 DSH 宿主注入和依赖声明。

<details>
<summary>查看原文（23行）</summary>

```text
  "dsh": {
    "manifestVersion": 1,
    "client": {
      "platform": "web",
      "inject": [
        "@deepseek-ai/dsh-client-connection",
        "@deepseek-ai/dsh-client-locale",
        "@deepseek-ai/dsh-client-ui-primitives",
        "@deepseek-ai/dsh-client-ui-slots"
      ]
    },
    "bundle": {
      "patch": "./cordis.patch.yml"
    }
  },
  "peerDependencies": {
    "@deepseek-ai/cordis": "^4.0.4",
    "@deepseek-ai/dsh-agent": ">=0.2.0-0 <0.2.1-0 || >=0.2.1-0 <0.3.0-0",
    "@deepseek-ai/dsh-home-paths": ">=0.2.0-0 <0.2.1-0 || >=0.2.1-0 <0.3.0-0",
    "@deepseek-ai/dsh-llm": ">=0.2.0-0 <0.2.1-0 || >=0.2.1-0 <0.3.0-0",
    "@deepseek-ai/dsh-settings": ">=0.2.0-0 <0.2.1-0 || >=0.2.1-0 <0.3.0-0",
    "@deepseek-ai/dsh-tools": ">=0.2.0-0 <0.2.1-0 || >=0.2.1-0 <0.3.0-0"
  },
```

</details>

**依据 2 · 作者声明**：[README.md:119-132](https://github.com/xiaoso456/dsh-workflow-lite/blob/8de66e703756b7adf50cbe6767ed02eeea807602/README.md#L119-L132)

作者声明实验触发器、宿主运行和导出条件。

<details>
<summary>查看原文（14行）</summary>

```text
## 实验性功能

下面的功能还在试验，行为和数据格式后续可能调整。上面功能表里的「画布展示」是 Beta：基本稳定，细节还会打磨。

### 触发器

让工作流在某件事发生时自动执行，不用每次手动点「执行」。

> **后续版本很可能不兼容。** 触发卡片的格式和设置还会改，升级插件后可能要重新设置或重建触发器；别拿它承担离不开的自动化。

- **使用**：从步骤库「基础」把「触发」拖到画布上，选触发方式：定时（可以先跑一条检查命令）、监视、HTTP、接续；也可以在对话里让模型建，模型会写好脚本、试跑确认之后再打开。
- **管理**：在工作流中心的「触发」页查看所有触发器的状态、触发记录和最近的输出，可以全部暂停。
- **导出**：导出时默认不带触发器，打开后逐张选择；开关状态随包带走，导入时按导出时的状态预选、可以逐张调整；脚本用的密钥默认不带，勾上才以明文打进包里。
- **限制**：只在 DSH 运行期间触发；检查命令和监视程序以 DSH 的身份在本机运行、不进沙箱，打开开关就开始运行，只启用信得过的命令。
```

</details>

**依据 3 · 源码核查**：[src/shared/compile.ts:54-77](https://github.com/xiaoso456/dsh-workflow-lite/blob/8de66e703756b7adf50cbe6767ed02eeea807602/src/shared/compile.ts#L54-L77)

常规计划编译不运行流程节点。

<details>
<summary>查看原文（24行）</summary>

```text
export function buildPlan(
  facts: PlanFacts,
  analysis: GraphAnalysis,
  options?: PlanOptions,
): PlanResult {
  const problems = compileProblemsOf(facts, options)
  if (problems.length > 0) return { plan: '', problems }
  return { plan: renderPlan(facts, analysis, options, false), problems: [] }
}

/**
 * 整卷版：**同一份段结构**，但把"路径引用"换成"内联正文"（给人和存档）。
 *
 * 「流程」表不再有「任务描述」列（路径是本机私有的、带不走），资源逐项带上说明，
 * 末尾追加「步骤正文」，按执行顺序逐步骤内联 `data.prompt` 原文。
 * 有编译级问题时返回空串（与派发版的失败姿态一致——不替它编内容、也不给空正文放行）。
 */
export function buildFullText(
  facts: PlanFacts,
  analysis: GraphAnalysis,
  options?: PlanOptions,
): string {
  if (compileProblemsOf(facts, options).length > 0) return ''
  return renderPlan(facts, analysis, options, true)
```

</details>

#### 缺口

- 没有跨宿主触发、暂停及导入后状态验证。
  **影响**：无法据源码确认实验入口适合无人值守关键任务。
  **进一步探讨**：仅在隔离项目和无害样例回读启停及导出范围。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么对照可以证明工作流比手工步骤更值得维护？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

用同一公开资料写一份可验收文档，比较手工提示与图计划的实际成品、重复沟通和恢复时间。保留人工确认，先验证固定图、编译、输出、暂停并恢复；如果状态不能与输出对应，采用手工复核。待验证的是将缺乏完成证明的步骤与确认过的产出并排显示能否减少误恢复。若对照任务未减少错误恢复，或新增编排成本超过重复任务节省，就不扩大使用。

#### 证据与依据

**依据 1 · 源码核查**：[src/shared/compile.ts:80-98](https://github.com/xiaoso456/dsh-workflow-lite/blob/8de66e703756b7adf50cbe6767ed02eeea807602/src/shared/compile.ts#L80-L98)

按步骤生成可供审查的任务约定。

<details>
<summary>查看原文（19行）</summary>

```text
/**
 * 各步骤的任务描述（`id` → 正文）：标题与它在图里的位置、提示词原文，末尾附上通用约定、
 * 这一步读写的资源（写文件的定义在前，路径已拼好、说明原样）和回复要求。执行者只读这一份就知道
 * 写哪、怎么写，不靠编排者转述——转述几轮之后，同一份文件每轮的写法都不一样。
 */
export function buildTaskTexts(
  facts: PlanFacts,
  analysis: GraphAnalysis,
  options?: Pick<PlanOptions, 'skill'>,
): Map<string, string> {
  const ctx = buildContext(facts, analysis, options?.skill)
  const texts = new Map<string, string>()
  for (const id of analysis.nodeIds) {
    const prompt = ctx.nodes.get(id)?.data.prompt
    if (typeof prompt !== 'string') continue
    texts.set(id, taskText(facts, ctx, id, prompt))
  }
  return texts
}
```

</details>

**依据 2 · 源码核查**：[src/host/runs/skill.ts:140-151](https://github.com/xiaoso456/dsh-workflow-lite/blob/8de66e703756b7adf50cbe6767ed02eeea807602/src/host/runs/skill.ts#L140-L151)

存在人工更改和继续路径可供测试。

<details>
<summary>查看原文（12行）</summary>

```text
3. 被打断的步骤重做这一轮（状态已经是 running，不用再改）；循环回到的步骤照常改成 running，插件算新的一轮。

平时每次调用 \`state\` 也会回 \`last\` 和 \`next\`：你打算做的和 \`next\` 对不上时（比如判定是 fail，\`next\` 却不是修复那一步），先停下核对状态再继续。

## 用户改了状态

用户在画布上改完点「保存并通知模型」，你会收到一条通知，列出改了哪些字段和改完后的执行位置，可能带用户的说明。用户可以**指定下一步**（状态里的 \`next\`，\`next\` 返回里 reason 是 \`pinned\`）：先做指定的步骤，你把它改成 running 时插件自动取消指定；指定之前没接上的交接不用再补。其余按最新状态调整：改回 pending 的步骤要重新执行；skipped 的不再执行；整体 waiting 就停下来问用户；cancelled 就结束并汇报。拿不准当前状态时，不带改动调用一次 state 看看。

## 用户改了图

用户也能在画布上改这次执行的图：改提示词、加删步骤、改连线与条件、改资源。保存后你会收到「用户修改了 … 的图」的通知，列出改了什么。收到后先调用 \`workflow_lite\` 的 \`resume\`（instance 同一个）拿最新的计划，按新计划接着做：做完的步骤不用重做（除非状态被改回 pending），新加的步骤（状态是 pending）按计划的顺序补上，删掉的不再做。各步骤的任务描述文件已经换成新的。执行过的步骤用户删不掉，只能改成 skipped。

```

</details>

#### 缺口

- 没有重复任务的质量与用时数据。
  **影响**：有条件试用不等于已验证收益。
  **进一步探讨**：同素材、同评审标准比较成品与恢复。

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)
