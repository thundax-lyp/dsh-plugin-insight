# dsh-routing-suite

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[1952733](https://github.com/yjh051108/dsh-routing-suite/tree/195273352f23bff7f9023ebe2ec0cdbdf9c98f10)

<!-- BEGIN META -->
[![GitHub ★ 6,995](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=6%2C995&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/yjh051108/dsh-routing-suite)
<!-- END META -->

> **功能**：组合运行时注入器、思维模式路由预设与分级任务协议。

> **亮点**：[Q03](#research-q03) 与 [Q07](#research-q07) 支持热装配和阶段任务约束。两个入口分别提供工具生命周期与结构化状态，不能用作者路线的单项结果代表套装整体。

> **主要限制**：[Q04](#research-q04) 的两个限制仍在。根 README 的宿主目标小于 0.2.0，热装配使用宿主内部缓存；graded 的保存错误不会在部分工具回执中体现。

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
  - [Q01 · 谁在什么场景需要它，合格结果是什么？](#detail-section-11)
  - [Q02 · 入口、处理链及状态如何实现？](#detail-section-12)
  - [Q03 · 相对简单替代的实质增量是什么？](#detail-section-13)
  - [Q04 · 什么限制最可能使贡献不成立？](#detail-section-14)
  - [Q05 · 启动、持续与恢复依赖哪些条件？](#detail-section-15)
  - [Q06 · 全周期成本和实际效果支持到哪里？](#detail-section-16)
  - [Q07 · 实现有哪些可借鉴处和维护边界？](#detail-section-17)
  - [Q08 · 什么新假设值得验证，怎样推翻它？](#detail-section-18)
  - [Q09 · 对谁值得采用，何时停止？](#detail-section-19)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：DSH 插件开发者需要反复调试运行时插件、按任务选择提示词，并在较长清单保留阶段状态。

使用原生预设、在组件变更时重启宿主、手工维护任务清单。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

#### 可用能力

| 能力 | 作用 | 边界 |
| --- | --- | --- |
| 注入器 | 会话里管理本地插件 | 依赖 Cordis loader 和兼容宿主 |
| Router Standard | 会话主代理的路由与阶段提示 | 依赖独立预设和宿主工具视图 |
| graded | 分级计划的锁定与验收状态 | 保存错误可能未反映到回执 |

**流程与依赖**

#### 启动与依赖

| 条件 | 用途 | 缺失时 |
| --- | --- | --- |
| 匹配的 DSH 版本与 Node | 装配注入器并挂接事件 | 现行宿主能否使用待核验 |
| 预构建输出或 tsdown | 准备宿主和客户端入口 | 构建失败停止安装 |
| 预设目录与 graded 独立装载 | 使两个组件生效 | 取得根包仍不具备全部功能 |
| 可写状态目录 | 保存任务清单 | 部分回执可能误报 |

#### 启动步骤

| 步骤 | 动作 | 验收 |
| --- | --- | --- |
| 启用根包 | 核对范围并留存测试 profile | 实际工具出现在宿主 |
| 启用预设 | 选择 Router Standard 后检查首轮 | 路由上下文可解释 |
| 确认分级 | 单独装 graded 验收任务锁和重开 | 磁盘与用户回执一致 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次使用 | 构建资源未知 | 安装与复制耗时未知 | 三个装配面 |
| 持续使用 | 模型调用未知 | 协议维护与兼容排查 | 无端到端成本 |
| 失败恢复 | 可能重复调用 | 核对profile和状态文件 | 读写失败可能隐藏 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 状态约束 | 结构化工具字段与锁定 | 真正业务验收 |
| 路由效果 | 作者实验声明 | 当前宿主同条件收益 |

> **思考**：[Q04](#research-q04) 的两个限制仍在。根 README 的宿主目标小于 0.2.0，热装配使用宿主内部缓存；graded 的保存错误不会在部分工具回执中体现。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q03](#research-q03) 与 [Q07](#research-q07) 支持热装配和阶段任务约束。两个入口分别提供工具生命周期与结构化状态，不能用作者路线的单项结果代表套装整体。

[Q07](#research-q07) 的根打包测试验证了夹具入口和文件清单；[Q02](#research-q02) 的实际预设事件及 [Q04](#research-q04) 的错误链仍需宿主验收。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q04](#research-q04) 的两个限制仍在。根 README 的宿主目标小于 0.2.0，热装配使用宿主内部缓存；graded 的保存错误不会在部分工具回执中体现。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q09](#research-q09) 保持观察。需要采用时先分别核查根工具、预设首轮和 graded 状态重开，宿主范围和持久错误未解决时回到原生预设。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

与上次成功评审使用同一提交和代码指纹，没有可报告的新版本代码变化。本轮补查根分发、路由实现及打包测试范围。此前的兼容和保存结论仍适用，缺真实宿主实测。

- 已检查：作者 README、包清单、源码路径 README.md、cordis.patch.yml、injector/src/index.ts、graded/src/mode-state.js、preset/router-standard/router-bootstrap-v34.mjs、graded/src/tools.js、graded/src/index.js、injector/scripts/prepare.mjs、test/root-package-prepare.test.mjs 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：本次与上次为同一固定源码。扩大了对根包、首轮预设、pre-step 及打包测试的抽查，未执行安装、测试、目标插件和模型，没有新代码变化。
- 下一步：先复核装配与事件实际到达，然后以隔离测试覆盖正常锁定、状态写失败和重载。

**分析版本**

- **仓库**：[yjh051108/dsh-routing-suite](https://github.com/yjh051108/dsh-routing-suite)
- **版本号**：0.3.3（[固定提交 1952733](https://github.com/yjh051108/dsh-routing-suite/tree/195273352f23bff7f9023ebe2ec0cdbdf9c98f10)）
- **版本日期**：2026-09-19（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q08](#research-q08) 假设把工具成功与持久写入绑定可消除误报，用写失败、正常完成及重载对照检查。

先复核装配与事件实际到达，然后以隔离测试覆盖正常锁定、状态写失败和重载。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 33 | 4308 | — | — | 58663 |
| .js | source | 14 | 5523 | 4589 | 743 | — |
| .mjs | test | 8 | 1952 | 1690 | 161 | — |
| .mjs | source | 31 | 8174 | 6088 | 1693 | — |
| .ts | source | 3 | 3562 | 2631 | 818 | — |
| .cjs | source | 1 | 129 | 82 | 32 | — |

</details>

**活跃度**

[![近30天关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/yjh051108/dsh-routing-suite/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z)

暂未获取：Issue 未关闭、近30天新建。

统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：面向反复调试DSH插件、调节任务persona并维护较长开发清单的高级用户，采用价值是否由固定机制与边界支持？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 谁在什么场景需要它，合格结果是什么？

**研究主题**：场景与需求

#### 完整回答

面向反复调试DSH插件、调节任务persona并维护较长开发清单的高级用户。原办法是重启宿主、手工复制预设及聊天中打卡；合格结果是插件正确加载、当前路由可解释、任务按明确验收完成。它是三个组件的套装，不能把根包的收录理解为三个组件已经兼容当前宿主。

上次成功评审为同一固定提交。保留开发调试与任务管理两个场景。根 Cordis 补丁只装注入器，预设由预设目录单独发现，graded 另配。验收时分别核对根宿主工具、预设行为和任务持久状态。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:3-14](https://github.com/yjh051108/dsh-routing-suite/blob/195273352f23bff7f9023ebe2ec0cdbdf9c98f10/README.md#L3-L14)

作者介绍三个组件的任务。

<details>
<summary>查看原文（12行）</summary>

```text
一个仓库装齐三件套：**运行时注入器**（免重启运行时管理层）+
**思维模式路由预设**（任务感知推理模式，P1-P23 实测）+
**分级任务协议**（脑暴出题 → 规格化计划 → 打卡制 → 组收官 → 终验，含红队门与审计端点）。

[中文](README.md) | [English](README.en.md)

## 组件入口（快速跳转）

| 组件 | 说明 | 入口 |
|---|---|---|
| **injector** | 运行时注入器：`dev_*` 工具全家桶（注入/热重载/卸载/侧挂转正/路由自愈） | [injector/README.md](injector/README.md) · [文档](injector/docs/SPEC.md) |
| **preset** | 思维模式路由预设（router-standard / router-spec，按模型 persona 路由） | [preset/README.md](preset/README.md) · [实验报告](preset/docs/experiments.md) |
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:3-12](https://github.com/yjh051108/dsh-routing-suite/blob/195273352f23bff7f9023ebe2ec0cdbdf9c98f10/cordis.patch.yml#L3-L12)

根包唯一宿主入口。

<details>
<summary>查看原文（10行）</summary>

```text
# 分发入口：插入 dsh-super-injector 引导器插件行。
# 引导器是唯一需要官方装配的入口；它注入的超级模组全部走运行时注入（免重启）。
#
# 注：router-standard 是 **agent preset**，不是插件 ——
# 它由 dsh-agent-presets 从 .agent-presets/ 目录加载，不走 bundle 机制。
# 预设安装见 README / install.ps1。
- insert:
    - id: dsh-super-injector
      name: '@dsh-external/dsh-super-injector'
      config: {}
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 入口、处理链及状态如何实现？

**研究主题**：功能与机制

#### 完整回答

注入器通过Cordis loader/registry加载本地模块，涉及junction、import缓存与整包重建；graded模块用结构化plan.groups维护大类、小类、锁定和审核状态。状态写入DSH_HOME/graded-state，不写官方todo。锁定靠工具层迁移校验，而任务是否真正达标仍依赖验收方。预设再以persona改变模型行为，这与工具强制约束有不同强度。

上次成功评审为同一固定提交。保留热注入和 graded 状态两条链。补证确认 Router Standard 在 inbox/claimed 捕获首条用户文本，提示词组装跳过子会话，所以根插件可被加载、预设会话也能生效、子会话仍使用原提示词这三者可以同时成立。

#### 证据与依据

**依据 1 · 源码核查**：[injector/src/index.ts:1158-1188](https://github.com/yjh051108/dsh-routing-suite/blob/195273352f23bff7f9023ebe2ec0cdbdf9c98f10/injector/src/index.ts#L1158-L1188)

坏缓存分支清理、import并通过registry重建fiber；失败恢复缓存但无旧代回滚保证。

<details>
<summary>查看原文（31行）</summary>

```text
      const backup = new Map<string, any>()
      for (const u of urls) {
        backup.set(u, loadCache.get(u))
        Map.prototype.delete.call(loadCache, u)
      }
      try {
        const fresh = ctx.loader.unwrapExports(await ctx.loader.import(entryUrlFinal, () => []))
        for (const entry of ctx.loader.entries()) {
          const opts = entry.options as { name?: string; id?: string }
          if (opts?.name && String(opts.name).includes(match)) {
            const fiber = entry.fiber
            if (fiber && typeof fiber === 'object') {
              // 尝试用新插件导出重建 fiber（entry 的 plugin 引用替换）
              // ⚠️ 先 await 旧 fiber dispose（异步清理防注册竞态）
              if (typeof fiber.dispose === 'function') {
                try { await fiber.dispose() } catch { /* 忽略 */ }
              }
              const registry = (ctx as any).registry
              if (registry && typeof registry.delete === 'function' && typeof registry.plugin === 'function') {
                registry.delete(fiber)
                const nf = registry.plugin(fresh, entry.options.config ?? {}, () => [])
                nf.entry = entry
                entry.fiber = nf
              }
            }
          }
        }
        return `OK: ${match} 坏缓存兜底重载完成（无旧代回滚）`
      } catch (e) {
        for (const [u, job] of backup) loadCache.set(u, job)
        return 'ERROR: 兜底 import 失败，已恢复原缓存: ' + (e instanceof Error ? e.stack : String(e))
```

</details>

**依据 2 · 源码核查**：[graded/src/mode-state.js:202-218](https://github.com/yjh051108/dsh-routing-suite/blob/195273352f23bff7f9023ebe2ec0cdbdf9c98f10/graded/src/mode-state.js#L202-L218)

实际锁定迁移到l2-edit与review。

<details>
<summary>查看原文（17行）</summary>

```text
/** 锁定 L1 → 进入 L2 编辑。 */
export function onLockL1(prev) {
  return {
    ...(prev || initMode()),
    l1Locked: true,
    stage: 'l2-edit',
  }
}

/** 锁定 L2 → 所有门关闭 → 审核。 */
export function onLockL2(prev) {
  return {
    ...(prev || initMode()),
    l2Locked: true,
    stage: 'review',
  }
}
```

</details>

**依据 3 · 源码核查**：[preset/router-standard/router-bootstrap-v34.mjs:621-643](https://github.com/yjh051108/dsh-routing-suite/blob/195273352f23bff7f9023ebe2ec0cdbdf9c98f10/preset/router-standard/router-bootstrap-v34.mjs#L621-L643)

首条用户文本缓存和对父会话的提示组装。

<details>
<summary>查看原文（23行）</summary>

```text
  ctx.on('agent/inbox/claimed', ({ agent, message }) => {
    if (message?.source?.kind !== 'user') return
    const text = extractText(message)
    if (!text.trim()) return
    const session = agent?.session
    if (session !== undefined && !firstUserText.has(session.id)) firstUserText.set(session.id, text.trim())
  })

  ctx.on('system-prompt/assemble', async (_assembly, context, next) => {
    const assembled = await next()
    const agent = context.agent
    if (agent === undefined) return assembled
    if (agent.session?.header?.parentSession !== undefined) return assembled
    const session = agent.session
    agents.set(session.id, agent)

    const selectedModel = assembled.variables?.model
      ? { provider: assembled.variables?.provider, model: assembled.variables.model }
      : undefined
    if (selectedModel?.model) sessionModels.set(session.id, selectedModel)

    const promoted = sessionEvents(session).some((event) => event.type === 'tool/call')
    const planSection = (assembled.sections || []).find((s) => /plan/i.test(s.name))
```

</details>

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 相对简单替代的实质增量是什么？

**研究主题**：贡献与相对优势

#### 完整回答

相对单纯提示词，分级模块为任务编辑与锁定提供结构约束；相对每次重启开发，注入器试图缩短调试链。组合也增加了装配和状态责任，不能把三个部分的声明相加成整体收益。核心增量是开发时热装配与规格化交接，路由优于原生行为仍主要来自作者实验。

上次成功评审为同一固定提交。保留阶段锁定与免重启开发的机制增量。补证说明路由在 pre-step 依据实际事件水位和可见工具推进，工具视图不可取得时回退旧过滤语义。流程效果仍仅有作者报告，不能据代码推出正确分类与节约。

#### 证据与依据

**依据 1 · 源码核查**：[graded/src/tools.js:47-67](https://github.com/yjh051108/dsh-routing-suite/blob/195273352f23bff7f9023ebe2ec0cdbdf9c98f10/graded/src/tools.js#L47-L67)

结构化规格与验收字段。

<details>
<summary>查看原文（21行）</summary>

```text
/* 标准 raw JSON Schema 子节点（无属性级 required 键）；3.1 小类规格化：spec/accept/do/verify 必填 */
const groupItemSchema = {
  type: 'object', additionalProperties: false, required: ['title', 'spec', 'accept', 'do', 'verify'],
  properties: {
    title: { type: 'string', description: '小类名（纯名词短语,不要重复大类词）' },
    concepts: { type: 'array', items: { type: 'string' }, description: `核心概念（≤${loadConceptLimit(null)} 个——面板设置实时值；超限仅提示非错误）` },
    spec: { type: 'string', description: '小类任务说明（多行；可提及参考文档/文件，注入时自然引用）' },
    accept: { type: 'array', items: { type: 'string' }, description: '验收标准（按模式文法：correct=可测量断言/experience=感受断言+可复现动作/research=可复核断言;探索型须带退路占位）' },
    mode: { type: 'string', enum: ['correct', 'experience', 'research'], description: '本小类验收模式（可缺省=继承会话模式——全栈任务可按小类粒度换重心）' },
    do: { type: 'string', enum: ['self', 'subagent', 'workflow', 'daemon', 'mixed'], description: '开发增量执行形态（选项内自主抉择,注入给摘要）' },
    verify: { type: 'string', enum: ['self', 'subagent', 'redteam', 'dual', 'workflow'], description: '验证执行形态（开发期只读；redteam 走裁决门）' },
  },
}
const groupSchema = {
  type: 'object', additionalProperties: false, required: ['title', 'items'],
  properties: {
    title: { type: 'string', description: '大类名（须与已锁定的大类一致）' },
    spec: { type: 'string', description: '组任务描述（可选；缺省保留 L1 已定值）' },
    accept: { type: 'array', items: { type: 'string' }, description: '组级验收标准（可选；缺省保留 L1 已定值）' },
    verify: { type: 'string', enum: ['self', 'subagent', 'redteam', 'user'], description: '组收官验证方（可选；缺省保留 L1 已定值）' },
    items: { type: 'array', items: groupItemSchema },
```

</details>

**依据 2 · 源码核查**：[preset/router-standard/router-bootstrap-v34.mjs:679-710](https://github.com/yjh051108/dsh-routing-suite/blob/195273352f23bff7f9023ebe2ec0cdbdf9c98f10/preset/router-standard/router-bootstrap-v34.mjs#L679-L710)

阶段信号和宿主接口回退。

<details>
<summary>查看原文（32行）</summary>

```text
  ctx.on('agent/pre-step', async ({ agent, messages }, next) => {
    const decision = await next()
    if (agent === undefined || agent.session === undefined) return decision
    const userMsg = (messages || []).find((m) => m.role === 'user' && m.source?.kind === 'user')
    const text = userMsg ? extractText(userMsg) : ''
    const sid = agent.session.id
    const st = (ensureStage()[sid] ??= { stage: 0, guided: false })
    const events = sessionEvents(agent.session)
    const stageAt = st.stageAtTime ?? 0
    // consumed = 已推进过的事件下标（身份水位）；旧状态无此字段时回退到时间过滤。
    const fresh = Number.isInteger(st.consumed)
      ? events.slice(st.consumed)
      : events.filter((e) => e.time === undefined || e.time >= stageAt)
    const toolCalls = fresh.filter((e) => e.type === 'tool/call' || e.type === 'tool/code-dispatch').map((e) => ({ name: e.data?.name || e.data?.toolName || '', args: toolArgs(e.data) }))
    // v1.17.2：被拒的锁定工具调用（如阶段 0 调 bash → unknown tool）不算行为信号——
    // 只有当前阶段真实可调（view.visible）的工具调用才触发直达推进。
    let advanceCalls = toolCalls
    try {
      const ts = agent?.ctx?.get?.('tools')
      const vis = ts?.view?.(agent)?.visible
      if (vis && typeof vis.has === 'function') advanceCalls = toolCalls.filter((c) => !c.name || vis.has(c.name))
    } catch { /* 无法判定时回退旧语义：全部调用参与推进 */ }
    const nextStage = autoAdvance(st.stage, advanceCalls, text)
    if (nextStage > st.stage) {
      st.stage = nextStage
      markStageConsumed(st, agent.session)
      st.lastAdvance = { at: Date.now(), reason: 'auto:' + advanceCalls.map((c) => c.name).filter(Boolean).join(',') }
      saveStageState()
      applyStageRestrict(agent, nextStage)
      try { installMetaShim(agent, { installStage: true }) } catch { /* ignore */ }
      // 阶段变化由 system prompt stageText 与 dev_router_status 呈现（不插用户消息打断）
    }
```

</details>

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么限制最可能使贡献不成立？

**研究主题**：缺陷与关键质疑

#### 完整回答

核心限制有两项。README声明目标宿主<0.2.0，注入器实际访问loader.internal.loadCache并用registry.delete/plugin重建fiber，所以不能从目录收录推断当前0.2.x兼容。持久化调用链现已核清：mode-state.saveState捕获写错返回false，而index的setState不传播返回值；tools的revise_do调用saveState后直接返回ok:true，lock_stage也不检查保存结果。因此写失败时至少部分工具可能给出成功文本而磁盘仍旧，属于源码可见的错误传播缺口，尚未进行权限故障注入确认表现。不能把内存迁移和回执称为持久成功。

上次成功评审为同一固定提交。保留两个关键限制。版本上，根 README 的目标为 0.1.x；graded 保存失败仍可能被工具回执吞掉。补证表明某些宿主要求对应事件钩子和工具视图，引导器与 Router Standard 的可移植性需要分别验收。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:34-41](https://github.com/yjh051108/dsh-routing-suite/blob/195273352f23bff7f9023ebe2ec0cdbdf9c98f10/README.md#L34-L41)

目标宿主范围。

````text
**DSH Target**：`>=0.1.0-rc.6 <0.2.0`（已跟进 rc.8 / 0.1.1-rc.2 / 0.1.2-alpha.1）

> DSH 目前处于 developer preview，官方明示会有破坏性变更（breaking changes）。
> 本仓库的版本跟进记录见 `preset/CHANGELOG.md`。

## 安装链（三步）

```powershell
````

**依据 2 · 源码核查**：[graded/src/mode-state.js:27-45](https://github.com/yjh051108/dsh-routing-suite/blob/195273352f23bff7f9023ebe2ec0cdbdf9c98f10/graded/src/mode-state.js#L27-L45)

保存及读取失败行为。

<details>
<summary>查看原文（19行）</summary>

```text
export function saveState(sid, s) {
  try {
    mkdirSync(stateDirFor(), { recursive: true })
    writeFileSync(stateFileFor(sid), JSON.stringify(serializeState(s)), 'utf-8')
    return true
  } catch (e) {
    console.warn('[graded] saveState failed:', sid, e?.message || e)
    return false
  }
}
export function loadState(sid) {
  try {
    const f = stateFileFor(sid)
    if (!existsSync(f)) return null
    const s = deserializeState(JSON.parse(readFileSync(f, 'utf-8')))
    return s.stage === 'off' ? null : s
  } catch {
    return null
  }
```

</details>

**依据 3 · 源码核查**：[graded/src/index.js:147-149](https://github.com/yjh051108/dsh-routing-suite/blob/195273352f23bff7f9023ebe2ec0cdbdf9c98f10/graded/src/index.js#L147-L149)

setState忽略saveState返回值。

```text
  function state(sid) { return loadState(sid) || initMode() }
  function setState(sid, s) { saveState(sid, s) }
  function getState(sid) { return loadState(sid) }
```

**依据 4 · 源码核查**：[graded/src/tools.js:210-213](https://github.com/yjh051108/dsh-routing-suite/blob/195273352f23bff7f9023ebe2ec0cdbdf9c98f10/graded/src/tools.js#L210-L213)

保存后不检查布尔结果直接返回ok:true。

```text
      const res = onReviseDo(s, title, doNext)
      if (!res.ok) throw new Error(res.error)
      saveState(sid, res.state)
      return { ok: true, text: `已修订「${title}」执行形态 → do=${doNext}（轨迹登记在案）。\n⚠️ 温和提醒：verify 不变——验收承诺不因形态变化而打折；形态不符时先自纠再干。` }
```

**依据 5 · 源码核查**：[graded/src/tools.js:313-316](https://github.com/yjh051108/dsh-routing-suite/blob/195273352f23bff7f9023ebe2ec0cdbdf9c98f10/graded/src/tools.js#L313-L316)

lock_stage保存后读回或回退s，不检查false。

```text
        const gBad = (s.plan.groups || []).find((g) => !String(g.spec || '').trim() || (g.accept || []).length === 0)
        if (gBad) throw new Error(`大类「${gBad.title}」规格不全（组任务描述 spec / 组验收标准 accept 缺失）——补全后再锁定。`)
        saveState(sid, onLockL1(s))
        const cur = loadState(sid) || s
```

**依据 6 · 源码核查**：[preset/router-standard/router-bootstrap-v34.mjs:689-709](https://github.com/yjh051108/dsh-routing-suite/blob/195273352f23bff7f9023ebe2ec0cdbdf9c98f10/preset/router-standard/router-bootstrap-v34.mjs#L689-L709)

接口差异与阶段推进的条件。

<details>
<summary>查看原文（21行）</summary>

```text
    const fresh = Number.isInteger(st.consumed)
      ? events.slice(st.consumed)
      : events.filter((e) => e.time === undefined || e.time >= stageAt)
    const toolCalls = fresh.filter((e) => e.type === 'tool/call' || e.type === 'tool/code-dispatch').map((e) => ({ name: e.data?.name || e.data?.toolName || '', args: toolArgs(e.data) }))
    // v1.17.2：被拒的锁定工具调用（如阶段 0 调 bash → unknown tool）不算行为信号——
    // 只有当前阶段真实可调（view.visible）的工具调用才触发直达推进。
    let advanceCalls = toolCalls
    try {
      const ts = agent?.ctx?.get?.('tools')
      const vis = ts?.view?.(agent)?.visible
      if (vis && typeof vis.has === 'function') advanceCalls = toolCalls.filter((c) => !c.name || vis.has(c.name))
    } catch { /* 无法判定时回退旧语义：全部调用参与推进 */ }
    const nextStage = autoAdvance(st.stage, advanceCalls, text)
    if (nextStage > st.stage) {
      st.stage = nextStage
      markStageConsumed(st, agent.session)
      st.lastAdvance = { at: Date.now(), reason: 'auto:' + advanceCalls.map((c) => c.name).filter(Boolean).join(',') }
      saveStageState()
      applyStageRestrict(agent, nextStage)
      try { installMetaShim(agent, { installStage: true }) } catch { /* ignore */ }
      // 阶段变化由 system prompt stageText 与 dev_router_status 呈现（不插用户消息打断）
```

</details>

#### 缺口

- 错误传播静态缺口在权限失败、磁盘满时的用户表现未复现。
  **影响**：不能视阶段成功回执为已持久化；与宿主范围一起支持观察。
  **进一步探讨**：在隔离profile注入写失败，核对回执和磁盘状态，再验证修复后的失败闭合。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 启动、持续与恢复依赖哪些条件？

**研究主题**：依赖、兼容与流程

#### 完整回答

需要三组件各自安装或复制到正确一级预设目录，PowerShell安装链、匹配DSH版本和可写profile/graded-state。涉及本地链接和包管理，用户需了解源码与安装副本区别。卸载要移除所选组件和预设，不直接删除任务状态当作成功退出；试验前保存profile和清单原件。

上次成功评审为同一固定提交。将启动依赖细化为构建和装配两层。预构建入口存在时 prepare 直接跳过；否则使用本地 tsdown 或 npx 获取构建器，构建失败或缺输出会报错。根包安装也不能代替预设目录与 graded 的独立装配。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:58-76](https://github.com/yjh051108/dsh-routing-suite/blob/195273352f23bff7f9023ebe2ec0cdbdf9c98f10/README.md#L58-L76)

组件安装和一级预设复制。

<details>
<summary>查看原文（19行）</summary>

````text
$target = Join-Path $env:USERPROFILE '.dsh\.agent-presets\router-standard'
Copy-Item -Recurse .\preset\router-standard $target

$target = Join-Path $env:USERPROFILE '.dsh\.agent-presets\router-spec'
Copy-Item -Recurse .\preset\router-spec $target

# 步骤 3：重启 DSH → 新会话选择 Router Standard / Router Spec (experimental)
```

> 注意：不要复制 `preset` 整目录（会多套一层，DSH 发现不了预设）。

## 组件

| 路径 | 仓库 | 版本 | 作用 |
|---|---|---|---|
| `injector/` | [dsh-super-injector](https://github.com/yjh051108/dsh-super-injector) | [v0.3.3](https://github.com/yjh051108/dsh-super-injector/releases/tag/v0.3.3) | 运行时注入器：dev_* 工具全家桶（注入/热重载/侧挂转正/卸载/路由自愈）；`github:` 装配由 prepare 钩子自动构建 |
| `preset/` | [dsh-router-standard](https://github.com/yjh051108/dsh-router-standard) | [v0.3.0 … 主线 v1.19.1/v34](https://github.com/yjh051108/dsh-router-standard/releases/tag/v0.3.0) | 思维模式路由预设：router-standard（分类 persona + 完整 sections）/ router-spec（深度思考优先）。router-pro 为规划中（planned），未随 v0.3.0 发布 |
| `graded/` | [dsh-graded-mode](https://github.com/yjh051108/dsh-routing-suite/tree/main/graded) | [v0.0.1-rc1](https://github.com/yjh051108/dsh-routing-suite/releases/tag/v0.0.1-rc1) | graded 模式：会话级两级任务协议（脑暴选择题对齐 → 北极星定稿 → 规格化计划 → 按规格注入 → 打卡制 → 组收官 → 终验）；6 工具 + 三模式 + 小类模式粒度 + 红队门 + 审计端点；`graded/dsh-graded-mode-3.2.0.tgz` 可直接 `dsh plugin --profile web add` |

````

</details>

**依据 2 · 源码核查**：[injector/scripts/prepare.mjs:41-77](https://github.com/yjh051108/dsh-routing-suite/blob/195273352f23bff7f9023ebe2ec0cdbdf9c98f10/injector/scripts/prepare.mjs#L41-L77)

预构建检查、联网回退与失败返回。

<details>
<summary>查看原文（37行）</summary>

```text
function verifyOutputs() {
  for (const file of REQUIRED) {
    if (!existsSync(join(ROOT, file))) {
      return false
    }
  }
  return true
}

function main() {
  if (verifyOutputs()) {
    console.log('[prepare] lib/ already built — skipping tsdown run')
    return 0
  }

  const bin = localTsdownBin()
  let status
  if (bin !== undefined) {
    console.log('[prepare] building with local tsdown')
    status = run(bin, ['--config', 'tsdown.config.ts'])
  } else {
    console.log(`[prepare] local tsdown not found — fetching ${TSDOWN_RANGE} via npx (first install only)`)
    status = run('npx', ['--yes', TSDOWN_RANGE, '--config', 'tsdown.config.ts'])
  }

  if (status !== 0) {
    console.error('[prepare] tsdown build failed — the plugin cannot load without lib/')
    console.error('[prepare] alternatives: (a) install from the Release tgz (prebuilt), or')
    console.error('[prepare] (b) run "bash scripts/build.sh" with DSH_CHECKOUT set to a dsh source checkout, then reinstall.')
    return status ?? 1
  }
  if (!verifyOutputs()) {
    console.error(`[prepare] build finished but ${REQUIRED.join(', ')} missing`)
    return 1
  }
  return 0
}
```

</details>

<a id="research-q06"></a>

<a id="detail-section-16"></a>

### Q06 · 全周期成本和实际效果支持到哪里？

**研究主题**：效果与总成本

#### 完整回答

首次是源码构建、组件安装和重载排查；持续是persona协议token、任务细粒度维护和热注入兼容适配；失败恢复要核对profile、链接和磁盘清单。没有同条件全流程账单与人工耗时，作者协议对比不能证明所有任务节约。旧版本边界与持久化异常使当前采用负担显著。

上次成功评审为同一固定提交。保留初始配置、持续调试和失败退出成本未知。补证构建失败的退出不走宿主验收，第一次安装若需回退下载会增加环境前提。保留 profile 与任务文件后再恢复原生预设。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:81-88](https://github.com/yjh051108/dsh-routing-suite/blob/195273352f23bff7f9023ebe2ec0cdbdf9c98f10/README.md#L81-L88)

作者路由效果主张。

```text
## router-standard 预设能力（P1-P23 实测摘要）

- **三行为带 + weak 内路由**：spec（计划-集体）/ react（执行者）/ mixed（陷阱，回避）/ weak（模型自分类）
- **按模型选 persona**：Pro=spec 句+few-shot（区分度 +5.0）；Flash=neutral+classify（+5.7）
- **近距离引导**：每轮用户消息后注入固定引导（缓存 92-94% 命中），路由 96% + 收敛 100% + 反稀释
- **单任务三锚**（persona 静态）：回顾 + 收敛 + 反跑题 —— 开放任务完成率 0% → 100%
- **plan-mode 保留**：只替换 persona section，plan 边界不失忆
- **AI 自优化工具**：`dev_router_status` / `dev_router_mode` / `dev_mode_subagent`
```

**依据 2 · 源码核查**：[injector/scripts/prepare.mjs:56-75](https://github.com/yjh051108/dsh-routing-suite/blob/195273352f23bff7f9023ebe2ec0cdbdf9c98f10/injector/scripts/prepare.mjs#L56-L75)

首次构建可能联网并导致安装失败。

<details>
<summary>查看原文（20行）</summary>

```text
  const bin = localTsdownBin()
  let status
  if (bin !== undefined) {
    console.log('[prepare] building with local tsdown')
    status = run(bin, ['--config', 'tsdown.config.ts'])
  } else {
    console.log(`[prepare] local tsdown not found — fetching ${TSDOWN_RANGE} via npx (first install only)`)
    status = run('npx', ['--yes', TSDOWN_RANGE, '--config', 'tsdown.config.ts'])
  }

  if (status !== 0) {
    console.error('[prepare] tsdown build failed — the plugin cannot load without lib/')
    console.error('[prepare] alternatives: (a) install from the Release tgz (prebuilt), or')
    console.error('[prepare] (b) run "bash scripts/build.sh" with DSH_CHECKOUT set to a dsh source checkout, then reinstall.')
    return status ?? 1
  }
  if (!verifyOutputs()) {
    console.error(`[prepare] build finished but ${REQUIRED.join(', ')} missing`)
    return 1
  }
```

</details>

#### 缺口

- 完整任务的协议开销和合格率缺少同条件结果。
  **影响**：不引用作者局部效果为整体节约。
  **进一步探讨**：比较同模型同任务的费用及人工维护清单时间。

<a id="research-q07"></a>

<a id="detail-section-17"></a>

### Q07 · 实现有哪些可借鉴处和维护边界？

**研究主题**：工程质量与复用

#### 完整回答

可借鉴的是graded把纯状态迁移与工具定义分离，锁阶段不依赖字符串解析；这比让模型承诺不改任务更可审查。移植要补足持久化错误传播和版本兼容检查。注入器的大模块同时承担scaffold、安装和loader重建，依赖宿主细节较多，不能仅复制热重载逻辑就获得跨版本可靠性。

上次成功评审为同一固定提交。扩充工程证据。仓库根的 prepare 测试用空的宿主和客户端输出做夹具，另测 npm 包文件清单，因此支持测试覆盖分发契约，但不能验证真实编译或 Cordis 注册成功。

#### 证据与依据

**依据 1 · 源码核查**：[graded/src/mode-state.js:2-10](https://github.com/yjh051108/dsh-routing-suite/blob/195273352f23bff7f9023ebe2ec0cdbdf9c98f10/graded/src/mode-state.js#L2-L10)

纯状态迁移模块边界。

```text
 * mode-state — 分级模式 v4 状态机（工具驱动,顺序强制,零字符串解析）。
 *
 * v4 心智模型（用户拍板）：
 *   - 顺序强制：大类编辑 → 大类锁定 → 小类编辑 → 小类锁定 → 审核。
 *   - 阶段推进 = 工具调用事件（lock_stage 成功即切阶段），不做任何内容识别。
 *   - 锁了就是锁了：已锁层 edit 被拒（工具层校验）；解锁唯一入口 = 审核拒绝（全解锁回 L1 编辑）。
 *   - 数据面独立：清单只存在于结构化 tree 对象（graded/plan 事件快照），不写官方 todo_write。
 *
 * 本模块只做状态迁移 + 树规范化（纯函数，可单测）。
```

**依据 2 · 源码核查**：[test/root-package-prepare.test.mjs:39-65](https://github.com/yjh051108/dsh-routing-suite/blob/195273352f23bff7f9023ebe2ec0cdbdf9c98f10/test/root-package-prepare.test.mjs#L39-L65)

打包测试的夹具与断言深度。

<details>
<summary>查看原文（27行）</summary>

```text
test('the prepared injector entry points are included in the package', () => {
  const fixture = mkdtempSync(join(tmpdir(), 'dsh-routing-suite-pack-'))

  try {
    mkdirSync(join(fixture, 'injector', 'lib'), { recursive: true })
    copyFileSync(join(repoRoot, 'package.json'), join(fixture, 'package.json'))
    copyFileSync(join(repoRoot, 'injector', '.gitignore'), join(fixture, 'injector', '.gitignore'))

    const npmIgnore = join(repoRoot, 'injector', '.npmignore')
    if (existsSync(npmIgnore)) {
      copyFileSync(npmIgnore, join(fixture, 'injector', '.npmignore'))
    }

    writeFileSync(join(fixture, 'injector', 'lib', 'index.js'), '')
    writeFileSync(join(fixture, 'injector', 'lib', 'client.js'), '')

    const npm = process.platform === 'win32' ? 'npm.cmd' : 'npm'
    const result = spawnSync(npm, ['pack', '--dry-run', '--json', '--ignore-scripts'], {
      cwd: fixture,
      encoding: 'utf8',
      shell: process.platform === 'win32',
    })

    assert.equal(result.status, 0, `${result.stdout}\n${result.stderr}`)
    const paths = JSON.parse(result.stdout)[0].files.map(({ path }) => path)
    assert.ok(paths.includes('injector/lib/index.js'), 'package omits injector/lib/index.js')
    assert.ok(paths.includes('injector/lib/client.js'), 'package omits injector/lib/client.js')
```

</details>

<a id="research-q08"></a>

<a id="detail-section-18"></a>

### Q08 · 什么新假设值得验证，怎样推翻它？

**研究主题**：新假设与验证

#### 完整回答

未验证假设是将分级状态提交与工具成功结果绑定，磁盘失败时拒绝宣告阶段锁定，可以避免内存状态与重启后清单分歧。用同一清单分别注入写权限拒绝、截断JSON和热重载，检查用户看到的阶段及重载后的状态；若只能靠人工重建或工具仍报告成功，则假设未实现。

上次成功评审为同一固定提交。保留未验证假设。增加双轨对照，按相同计划测试锁定与 revise 的工作目录写失败、成功以及重载，分别比对工具回执、内存和磁盘。若回执与重载磁盘一致性未改善，即否定设计。

#### 证据与依据

**依据 1 · 源码核查**：[graded/src/mode-state.js:27-45](https://github.com/yjh051108/dsh-routing-suite/blob/195273352f23bff7f9023ebe2ec0cdbdf9c98f10/graded/src/mode-state.js#L27-L45)

持久错误为改进假设的来源。

<details>
<summary>查看原文（19行）</summary>

```text
export function saveState(sid, s) {
  try {
    mkdirSync(stateDirFor(), { recursive: true })
    writeFileSync(stateFileFor(sid), JSON.stringify(serializeState(s)), 'utf-8')
    return true
  } catch (e) {
    console.warn('[graded] saveState failed:', sid, e?.message || e)
    return false
  }
}
export function loadState(sid) {
  try {
    const f = stateFileFor(sid)
    if (!existsSync(f)) return null
    const s = deserializeState(JSON.parse(readFileSync(f, 'utf-8')))
    return s.stage === 'off' ? null : s
  } catch {
    return null
  }
```

</details>

**依据 2 · 源码核查**：[graded/src/tools.js:313-316](https://github.com/yjh051108/dsh-routing-suite/blob/195273352f23bff7f9023ebe2ec0cdbdf9c98f10/graded/src/tools.js#L313-L316)

工具回执与保存边界的已知证据。

```text
        const gBad = (s.plan.groups || []).find((g) => !String(g.spec || '').trim() || (g.accept || []).length === 0)
        if (gBad) throw new Error(`大类「${gBad.title}」规格不全（组任务描述 spec / 组验收标准 accept 缺失）——补全后再锁定。`)
        saveState(sid, onLockL1(s))
        const cur = loadState(sid) || s
```

<a id="research-q09"></a>

<a id="detail-section-19"></a>

### Q09 · 对谁值得采用，何时停止？

**研究主题**：采用判断

#### 完整回答

当前建议观察套装整体；先核对目标宿主版本与组件独立装配结果，再决定是否在隔离profile做开发实验。相对手动预设，它有结构化任务锁定及热装配增量，但版本与状态失败链尚未形成可控整体。若宿主超出声明范围或保存失败，不继续注入和推进任务，保留profile与清单并回到原生预设。

上次成功评审为同一固定提交。保持观察。将最小验收拆为根包启用、装预设后发送首次消息、graded 锁定和重开三个检查；缺任何一项都不建议迁移整个 profile。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:34-41](https://github.com/yjh051108/dsh-routing-suite/blob/195273352f23bff7f9023ebe2ec0cdbdf9c98f10/README.md#L34-L41)

声明版本限制影响采用。

````text
**DSH Target**：`>=0.1.0-rc.6 <0.2.0`（已跟进 rc.8 / 0.1.1-rc.2 / 0.1.2-alpha.1）

> DSH 目前处于 developer preview，官方明示会有破坏性变更（breaking changes）。
> 本仓库的版本跟进记录见 `preset/CHANGELOG.md`。

## 安装链（三步）

```powershell
````

**依据 2 · 源码核查**：[cordis.patch.yml:3-12](https://github.com/yjh051108/dsh-routing-suite/blob/195273352f23bff7f9023ebe2ec0cdbdf9c98f10/cordis.patch.yml#L3-L12)

根包的实际装配边界。

<details>
<summary>查看原文（10行）</summary>

```text
# 分发入口：插入 dsh-super-injector 引导器插件行。
# 引导器是唯一需要官方装配的入口；它注入的超级模组全部走运行时注入（免重启）。
#
# 注：router-standard 是 **agent preset**，不是插件 ——
# 它由 dsh-agent-presets 从 .agent-presets/ 目录加载，不走 bundle 机制。
# 预设安装见 README / install.ps1。
- insert:
    - id: dsh-super-injector
      name: '@dsh-external/dsh-super-injector'
      config: {}
```

</details>

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
