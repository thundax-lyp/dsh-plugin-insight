# DSH 用户体验走查

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[bba21e6](https://github.com/DietCokewithSugar/dsh-user-experience/tree/bba21e6a634844b448b34aae4e7c8af1d8bbd9d4)

<!-- BEGIN META -->
[![GitHub ★ 21](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=21&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/DietCokewithSugar/dsh-user-experience) [![npm 30d 1,041](https://img.shields.io/static/v1?label=npm+30d&message=1%2C041&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-user-experience) [![最新发布 2026-08-17](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-17&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-user-experience)
<!-- END META -->

> **功能**：在改动附近触发体验走查并保留人工复核。

> **亮点**：在改动附近触发体验走查并保留人工复核。 [Q01](#research-q01)

> **主要限制**：会额外占用模型步骤。[Q02](#research-q02)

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
  - [Q01 · 体验走查如何进入现有开发？](#detail-section-11)
  - [Q02 · 自动走查由哪个事件触发？](#detail-section-12)
  - [Q03 · 怎样核真实体验、成本和退出？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：维护前端、需要检查空态错误态的 DSH 开发者

使用人工 UX 清单并查看实际界面。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 体验走查 | 主动或自动收集易漏状态 | 需人工核实际用户路径 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 宿主和可读前端项目 | 必需 | 加载固定接线 | 回原工作流 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 隔离输入与宿主配置 | 对照目标与结果 |
| 退出 | 撤试用配置 | 核回原流程 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | DSH 宿主和可读前端项目 | 宿主、操作及恢复复核 | 未实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 增量 | 在改动附近触发体验走查并保留人工复核。 | 实际收益未测 |

> **思考**：会额外占用模型步骤。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：在改动附近触发体验走查并保留人工复核。 [Q01](#research-q01)

插件观察编辑类工具的结果收集路径，再在会话收尾应用配置、间隔和文件范围，并调用 steer 送一条提示。发送扫描提示不是运行浏览器、不是确认已修。

<a id="detail-section-5"></a>

### 1.4 主要限制

会额外占用模型步骤。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

维护前端的 DSH 开发者可在小样例试走查。相比手工逐项查看，插件会从编辑结果组织提示并在会话收尾启动。若误报或重复轮次过高，就关闭自动触发并回人工复核。 [Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定版本源码核查。现场运行、耗时、服务和成本未验证。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、src/index.ts、src/auto-scan.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅研究固定组件与已引证的直接依赖。
- 下一步：用固定简报和同一页面比较人工、命令扫描与自动走查。检查新增问题是否可在页面复现，统计人工确认和额外轮次。若噪声或开销抵消收益，停用自动走查并保留人工清单。

**分析版本**

- **仓库**：[DietCokewithSugar/dsh-user-experience](https://github.com/DietCokewithSugar/dsh-user-experience)
- **版本号**：0.4.2（[固定提交 bba21e6](https://github.com/DietCokewithSugar/dsh-user-experience/tree/bba21e6a634844b448b34aae4e7c8af1d8bbd9d4)）
- **版本日期**：2026-08-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

比较定位明确问题的时长与新增轮次。[Q03](#research-q03)

用固定简报和同一页面比较人工、命令扫描与自动走查。检查新增问题是否可在页面复现，统计人工确认和额外轮次。若噪声或开销抵消收益，停用自动走查并保留人工清单。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 7 | 1627 | — | — | 21304 |
| .mjs | source | 3 | 243 | 204 | 17 | — |
| .ts | source | 32 | 8504 | 6778 | 1191 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-02），可前往 [GitHub Issues](https://github.com/DietCokewithSugar/dsh-user-experience/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在改动附近触发体验走查并保留人工复核。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 体验走查如何进入现有开发？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

宿主注册命令、扫描和报告工具，引导对改过的界面做整组件复核。相对逐项回忆 UX 清单，可在会话关联缺失状态；代码走查结果仍要与实际交互核对。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:50-67](https://github.com/DietCokewithSugar/dsh-user-experience/blob/bba21e6a634844b448b34aae4e7c8af1d8bbd9d4/src/index.ts#L50-L67)

实际注册体验工具及自动走查。

<details>
<summary>查看原文（18行）</summary>

```text
export function apply(ctx: Context, config: UxConfig): void {
  ctx.commands.register(createUxCommand(config.outputLanguage))

  // R2：Persona 注入。文本是每次装配时求值的 provider，按 agent 的 cwd
  // 读取画像文件（mtime 缓存），所以多项目并存时各会话注入各自的画像。
  ctx.systemPrompt.section({
    name: 'ux:personas',
    order: 90,
    text: (context) => renderPersonaSection(context.agent),
  })

  ctx.tools.register(uxScanTool(config))
  ctx.tools.register(uxReportTool(config))
  ctx.tools.register(uxJudgeTool())
  ctx.tools.register(uxPersonasWriteTool(config))

  // R7：改动触发的自动走查。这一环是"流水线"与"命令行工具"的分界线。
  registerAutoScan(ctx, config)
```

</details>

#### 缺口

- 用户问题命中率未测
  **影响**：误把静态提示当真实交互会漏问题
  **进一步探讨**：用包含明显空态和错误态的样例对照浏览器

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 自动走查由哪个事件触发？

**研究主题**：功能与机制、工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

插件观察编辑类工具的结果收集路径，再在会话收尾应用配置、间隔和文件范围，并调用 steer 送一条提示。发送扫描提示不是运行浏览器、不是确认已修。

#### 证据与依据

**依据 1 · 源码核查**：[src/auto-scan.ts:158-178](https://github.com/DietCokewithSugar/dsh-user-experience/blob/bba21e6a634844b448b34aae4e7c8af1d8bbd9d4/src/auto-scan.ts#L158-L178)

观察工具结果。

<details>
<summary>查看原文（21行）</summary>

```text
export function registerAutoScan(ctx: Context, config: UxConfig): void {
  const editTools = new Set(config.autoScanEditTools)

  ctx.on('tools/result', (exec, result) => {
    if (!editTools.has(exec.name)) return
    if (result.isError) return
    const agent = exec.agent
    const cwd = agent?.session.header.cwd
    if (agent === undefined || cwd === undefined) return
    const args = exec.arguments
    if (typeof args !== 'object' || args === null) return
    const filePath = (args as Record<string, unknown>).file_path
    if (typeof filePath !== 'string' || filePath.length === 0) return
    const state = ensure(agent.id)
    // 走查回合内自己产生的改动不算数（防自激；走查本身也不写文件）。
    if (state.running) return
    const relativePath = relativizeChange(filePath, cwd)
    if (relativePath === undefined || !isReviewableChange(relativePath)) return
    if (state.files.size >= config.autoScanMaxFiles) return
    state.files.add(relativePath)
  })
```

</details>

**依据 2 · 源码核查**：[src/auto-scan.ts:180-213](https://github.com/DietCokewithSugar/dsh-user-experience/blob/bba21e6a634844b448b34aae4e7c8af1d8bbd9d4/src/auto-scan.ts#L180-L213)

收尾过滤并送扫描提示。

<details>
<summary>查看原文（34行）</summary>

```text
  ctx.on('agent/turn-stopping', (payload) => {
    const agent: Agent = payload.agent
    const cwd = agent.session.header.cwd
    if (cwd === undefined) return
    const state = pending.get(agent.id)
    if (state === undefined) return
    // 新回合开始即说明上一轮 R7 走查已经收尾，解除屏蔽。
    if (state.running && payload.turn !== state.lastTurn) state.running = false
    if (state.running || state.files.size === 0) return

    const files = [...state.files].sort()
    state.files.clear()

    if (!autoScanEnabled(cwd, config)) return
    if (!detectStack(cwd).supported) return
    const personas = loadPersonaFile(cwd)
    const personaState: AutoScanPersonaState = personas === undefined ? 'missing' : personas.status

    const signature = files.join('|')
    if (signature === state.lastSignature) return
    if (state.lastTurn >= 0 && payload.turn - state.lastTurn < debounceTurns(cwd, config)) return

    // steer 之后走查在**同一回合内**继续跑（这正是 /loop 的形态）：
    // 屏蔽标志一直挂到下一个回合，避免走查过程中的任何动作再次触发走查。
    state.running = true
    state.lastTurn = payload.turn
    state.lastSignature = signature
    agent.steer(createUserMessage({
      content: [{ type: 'text', text: buildAutoScanPrompt(scanUnitsOf(files), files, personaState) }],
      source: { kind: 'plugin', plugin: 'dsh-user-experience' },
    }))
  })

  ctx.on('agent/disposed', (payload) => {
```

</details>

#### 缺口

- 普通工作流的自动触发率和噪声未测
  **影响**：会额外占用模型步骤
  **进一步探讨**：对比一次纯后端改动与缺失错误态的前端改动

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样核真实体验、成本和退出？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

用固定简报和同一页面比较人工、命令扫描与自动走查。检查新增问题是否可在页面复现，统计人工确认和额外轮次。若噪声或开销抵消收益，停用自动走查并保留人工清单。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:16-23](https://github.com/DietCokewithSugar/dsh-user-experience/blob/bba21e6a634844b448b34aae4e7c8af1d8bbd9d4/cordis.patch.yml#L16-L23)

单独配置自动走查。

```text
#                          CI / 改动自动触发走 auto，用户主动发起走 review）
#   autoScan               改动触发的自动走查开关（默认 true）
#   autoScanEditTools      视为"文件编辑"的工具名（默认 ['write', 'edit']）
#   autoScanMaxFiles       单次自动走查最多纳入的改动文件数（默认 20）
#   autoScanDebounceTurns  两次自动走查之间的最小回合间隔（默认 1）
#   outputLanguage         输出语言 auto|zh-CN|en（默认 auto）
#
# 用户的个人偏好（`.ux/rules.local.yml` 的 mode / autoScan）优先级高于本层。
```

**依据 2 · 源码核查**：[src/auto-scan.ts:180-207](https://github.com/DietCokewithSugar/dsh-user-experience/blob/bba21e6a634844b448b34aae4e7c8af1d8bbd9d4/src/auto-scan.ts#L180-L207)

收尾过滤判据。

<details>
<summary>查看原文（28行）</summary>

```text
  ctx.on('agent/turn-stopping', (payload) => {
    const agent: Agent = payload.agent
    const cwd = agent.session.header.cwd
    if (cwd === undefined) return
    const state = pending.get(agent.id)
    if (state === undefined) return
    // 新回合开始即说明上一轮 R7 走查已经收尾，解除屏蔽。
    if (state.running && payload.turn !== state.lastTurn) state.running = false
    if (state.running || state.files.size === 0) return

    const files = [...state.files].sort()
    state.files.clear()

    if (!autoScanEnabled(cwd, config)) return
    if (!detectStack(cwd).supported) return
    const personas = loadPersonaFile(cwd)
    const personaState: AutoScanPersonaState = personas === undefined ? 'missing' : personas.status

    const signature = files.join('|')
    if (signature === state.lastSignature) return
    if (state.lastTurn >= 0 && payload.turn - state.lastTurn < debounceTurns(cwd, config)) return

    // steer 之后走查在**同一回合内**继续跑（这正是 /loop 的形态）：
    // 屏蔽标志一直挂到下一个回合，避免走查过程中的任何动作再次触发走查。
    state.running = true
    state.lastTurn = payload.turn
    state.lastSignature = signature
    agent.steer(createUserMessage({
```

</details>

#### 缺口

- 真实采用成本未知
  **影响**：模型给出提示仍需人工验收
  **进一步探讨**：比较定位明确问题的时长与新增轮次

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
