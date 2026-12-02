# DSH 插件工具管理

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[bcb8d06](https://github.com/ouli-1242/dsh-plugin-tool-management/tree/bcb8d06722b074d9137fb1c576a63a210b563274)

<!-- BEGIN META -->
[![GitHub ★ 63](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=63&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ouli-1242/dsh-plugin-tool-management) [![npm 30d 8,153](https://img.shields.io/static/v1?label=npm+30d&message=8%2C153&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-tool-management) [![最新发布 2026-11-23](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-23&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-tool-management)
<!-- END META -->

> **功能**：观察并管理当前会话的工具表，区分手动条目、宿主限制及派发守卫。

> **亮点**：把已注册条目与自主记忆派生项分开展示，便于辨别计数和配置来源，见 [Q01](#research-q01)。

> **主要限制**：手工表只修改已注册可编辑项，作用域和宿主权限仍分别核对，见 [Q02](#research-q02)、[Q03](#research-q03)。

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
  - [Q01 · 当前条目和实际发送为什么要分别看？](#detail-section-11)
  - [Q02 · 开关和作用域受哪些规则约束？](#detail-section-12)
  - [Q03 · 管理视图能独立承担权限控制吗？](#detail-section-13)
  - [Q04 · 工具表异常时恢复是否可以直接回滚？](#detail-section-14)
  - [Q05 · 有哪些足够小的采用验收？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：授权维护者比较两个无业务负载会话中的工具配置。

手工检查宿主设置、各会话工具目录和诊断。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | 工具表 | 汇总已注册对象和派生对象 | 不等于权限 | 
 | 恢复 | 异常重建和状态反馈 | 备份保留但非原子 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | 支持的 DSH 配置和 tools | 必需 | 列表、审计与运行边界 | 人工核对 | 
 | 独立测试 profile | 核验 | 避免影响业务配置 | 仅观察 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 观察 | 对照两会话的来源、口径及权限 | 可解释差异 | 
 | 复核 | 检查宿主独立的保护与审计状态 | 结果可以互证 | 
 | 退出 | 移除测试启用并保持生产原配置 | 回原生诊断 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | 验证宿主与工具接口 | 由维护者核对 | 时间未知 | 
 | 持续 | 检查两端范围与误报 | 保留人工复核 | 无收益实测 | 
 | 退出 | 保留原设置与必要备份 | 核对状态与日志 | 无自动回滚证据 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 管理读数 | 目录行与依赖总开关项分别展示 | 真实可用性未验 |

> **思考**：手工表只修改已注册可编辑项，作用域和宿主权限仍分别核对，见 [Q02](#research-q02)、[Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把已注册条目与自主记忆派生项分开展示，便于辨别计数和配置来源，见 [Q01](#research-q01)。

异常修复保留原件但分步，见 [Q04](#research-q04)。

<a id="detail-section-5"></a>

### 1.4 主要限制

手工表只修改已注册可编辑项，作用域和宿主权限仍分别核对，见 [Q02](#research-q02)、[Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

先只观察无敏感测试 profile，状态异常回宿主原有配置和日志，见 [Q05](#research-q05)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

核对固定源码的报表、可编辑约束、失败恢复及宿主保护依赖。

- 已检查：作者 README、包清单、源码路径 package.json、src/index.ts、src/tool-table-switch.ts、src/tools/table.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定组件内工具表和防御边界。
- 下一步：对照获准会话中的状态视图及独立宿主诊断。

**分析版本**

- **仓库**：[ouli-1242/dsh-plugin-tool-management](https://github.com/ouli-1242/dsh-plugin-tool-management)
- **版本号**：0.23.0（[固定提交 bcb8d06](https://github.com/ouli-1242/dsh-plugin-tool-management/tree/bcb8d06722b074d9137fb1c576a63a210b563274)）
- **版本日期**：2026-11-25（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

若能分别证明视图、实际派发和恢复状态一致，才考虑替代现有人工检查，见 [Q05](#research-q05)。

对照获准会话中的状态视图及独立宿主诊断。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 8 | 2971 | — | — | 81870 |
| .mjs | source | 8 | 2207 | 1525 | 587 | — |
| .ts | source | 160 | 70166 | 44592 | 22999 | — |
| .js | source | 22 | 24920 | 17177 | 7536 | — |
| .mjs | test | 13 | 11466 | 8955 | 1683 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/ouli-1242/dsh-plugin-tool-management/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 9](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=9&color=737b86&logo=github)](https://github.com/ouli-1242/dsh-plugin-tool-management/issues?q=is%3Aissue+created%3A2026-11-02T06%3A20%3A43.774Z..2026-12-02T06%3A20%3A43.774Z) [![近30天关闭 7](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=7&color=737b86&logo=github)](https://github.com/ouli-1242/dsh-plugin-tool-management/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T06%3A20%3A43.774Z..2026-12-02T06%3A20%3A43.774Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：维护者能否理解当前配置的工具暴露，并识别限制及恢复的边界？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 当前条目和实际发送为什么要分别看？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

新版工具表把受记忆总开关控制的自动工具排除出手动行与保存名单，报表以派生项单列，并在活跃且已注册时计算实际发送口径。人工可从两份读数理解差异，不能以静态默认条数断言运行时有同样数量。

#### 证据与依据

**依据 1 · 源码核查**：[src/tool-table-switch.ts:232-254](https://github.com/ouli-1242/dsh-plugin-tool-management/blob/bcb8d06722b074d9137fb1c576a63a210b563274/src/tool-table-switch.ts#L232-L254)

配置行和派生项分开。

<details>
<summary>查看原文（23行）</summary>

```text
  // 行集是可勾选的那 22 条：自主笔记那条**故意不在里面**（它没有手动开关，开关在记忆页）。
  // 把它塞进来会让界面多画一行改不动的勾选，而"这条在不在表里"与"它发不发"是两件事。
  // 实际发送由 `withProactiveTool` 在总开关开着时补上，报告用 `derived` / `sentCount` 交代。
  const toolTableRows = (): ToolTableRow[] =>
    [...toolTableSizes].filter(([name]) => name !== PROACTIVE_MEMORY_TOOL).map(([name, bytes]) => ({ name, bytes }))
  /**
   * 当前生效的关停名单（只含用户手动关的）。
   *
   * 报表与真实发送必须同一口径：自主笔记那条不在这份名单里（用户改不了），报告通过
   * `derived` 单独说它开没开。顺手摘掉旧文件残留的名字 —— 读侧已经摘过一次，这里是第二道。
   */
  const effectiveHidden = (hidden: readonly string[] = [...toolTableHidden()]): string[] =>
    stripProactiveToolHidden(hidden)
  const toolTableReport = (hidden?: readonly string[]): ToolTableReport =>
    buildToolTableReport(
      toolTableRows(),
      effectiveHidden(hidden),
      deps.carrierHiddenTools ? deps.carrierHiddenTools() : [],
      {
        name: PROACTIVE_MEMORY_TOOL,
        active: proactiveOn() && toolTableSizes.has(PROACTIVE_MEMORY_TOOL),
        bytes: toolTableSizes.get(PROACTIVE_MEMORY_TOOL) ?? 0,
      },
```

</details>

**依据 2 · 源码核查**：[src/tools/table.ts:563-575](https://github.com/ouli-1242/dsh-plugin-tool-management/blob/bcb8d06722b074d9137fb1c576a63a210b563274/src/tools/table.ts#L563-L575)

计数使用的条件。

<details>
<summary>查看原文（13行）</summary>

```text
    ? undefined
    : {
        name: String(derived.name),
        active: derived.active === true,
        tok: estimateTok(derived.bytes),
      }
  return {
    groups, visibleTok, hiddenTok, totalTok: visibleTok + hiddenTok + carrierHiddenTok,
    visibleCount, hiddenCount: totalCount - visibleCount - carrierHiddenCount, totalCount,
    defaultHiddenCount, defaultHiddenTok, carrierHiddenCount, carrierHiddenTok,
    ...(derivedTool === undefined ? {} : { derived: derivedTool }),
    sentCount: visibleCount + (derivedTool !== undefined && derivedTool.active ? 1 : 0),
  }
```

</details>

#### 缺口

- 无法从源码证明现场目录
  **影响**：原生控制和诊断保留
  **进一步探讨**：用独立会话核对显示口径

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 开关和作用域受哪些规则约束？

**研究主题**：功能与机制、缺陷与关键质疑

#### 完整回答

逐项改动只接受插件已知且可编辑的名称，变更按当前数据计算；自主记忆派生项由其所属总开关决定。索引中的分作用域接线仍需结合实际宿主会话，工具表结果只表示管理状态。

#### 证据与依据

**依据 1 · 源码核查**：[src/tool-table-switch.ts:397-455](https://github.com/ouli-1242/dsh-plugin-tool-management/blob/bcb8d06722b074d9137fb1c576a63a210b563274/src/tool-table-switch.ts#L397-L455)

方案和逐项管理边界。

<details>
<summary>查看原文（59行）</summary>

```text
  async function toolTableOp(args: any): Promise<any> {
    // 两个方向都锁：开着的不能关、关着的不能开，这条工具没有独立于总开关的状态。
    const forced = new Set(forcedVisible())
    const forcedOff = new Set(forcedHidden())
    if (!args || args.set !== true) {
      // 存 / 删方案都不动 `hidden`，所以这两条路**不**重排可见性、也不刷目录（那是 `set`
      // 那一条才有的三处联动）。失败原因回 `code` 不回中文串 —— 英文界面会原样露出中文。
      if (args && args.presetSave !== undefined) {
        const name = presetNameOf(args.presetSave)
        if (name === '') return { ok: false, code: 'nameEmpty' }
        const outcome = await mutateToolTableSettings((current) => {
          const added = addPreset(current, name, current.hidden)
          // 同名不覆盖：撞名要用户换个名字，而不是悄悄改掉已有那份。
          if (added.exists) return { ok: false, code: 'nameTaken', name }
          if (current.presets.length >= PRESET_MAX_COUNT) {
            return { ok: false, code: 'limit', limit: PRESET_MAX_COUNT }
          }
          return added.settings
        })
        if (!outcome.ok) return outcome
        return toolTablePayload(outcome.settings)
      }
      if (args && args.presetDelete !== undefined) {
        const name = presetNameOf(args.presetDelete)
        const outcome = await mutateToolTableSettings((current) => {
          const dropped = dropPreset(current, name)
          return dropped.changed ? dropped.settings : { ok: false, code: 'notFound', name }
        })
        if (!outcome.ok) return outcome
        return toolTablePayload(outcome.settings)
      }
      return toolTablePayload(await readToolTableSettings())
    }
    // 逐条改（`toggle`）：改动落在**当前这份**名单上，在写锁里现读现改 ——
    // 整份替换要先把名单读出来再算差量，读与写之间有窗口，两个写者会互相覆盖。
    if (Array.isArray(args.toggle) && args.toggle.length > 0) {
      const toggles = (args.toggle as any[])
        .filter((t) => t && typeof t.name === 'string' && t.name !== '')
        .map((t) => ({ name: String(t.name), hidden: t.hidden === true }))
        // 只收**已注册**的名字：写进来的陌生名字在下一次 restrict 时会让官方抛错。
        // 锁定的两条方向都不收：模型侧 `tool_manager_switch` 也改不动自主记忆工具。
        .filter((t) => toolTableSizes.has(t.name) && !forced.has(t.name) && !forcedOff.has(t.name))
      if (toggles.length === 0) {
        const names = (args.toggle as any[]).map((t: any) => String(t && t.name))
        const blocked = names.filter((name) => forced.has(name) || forcedOff.has(name))
        return {
          ok: false,
          error: blocked.length
            ? 'this tool follows the autonomous memory switch and cannot be toggled here: ' + blocked.join(', ')
            : 'none of these are this plugin\'s tools: ' + names.join(', '),
        }
      }
      const outcome = await mutateToolTableSettings((current) => ({
        // 归一放在最后：不管盘上留的是上一版哪一边的值，这条工具都只跟总开关走。
        hidden: normalizeHidden(applyToolTableToggles(current.hidden, toggles)),
        presets: current.presets,
      }))
      if (!outcome.ok) return outcome
      deps.mcp.scheduleToolRestrictions()
```

</details>

**依据 2 · 源码核查**：[src/index.ts:4857-4882](https://github.com/ouli-1242/dsh-plugin-tool-management/blob/bcb8d06722b074d9137fb1c576a63a210b563274/src/index.ts#L4857-L4882)

管理作用域内部委托。

<details>
<summary>查看原文（26行）</summary>

```text
     *   · 方案存 / 删仍是全局库，会话层直接拒绝（界面把入口置灰）。
     *
     * 为什么整份写、不做逐工具覆盖：工具表本来就以"关停名单"为真源，整份替换与
     * `tool-table.json` / 方案同一个形状；基线那份在退出场景时负责还原。
     */
    async function toolTableOpWithScope(args: any): Promise<any> {
      const rawId = String((args && args.sessionId) || '').trim()
      if (rawId === '') return toolTableOp(args)
      // 全局粒度：没有会话层可写。`scope-sessions-list` 那一档返回空表，界面也不会传出这一层；
      // 走到这里说明是旧调用 / 斜杠菜单的存量参数 —— 与其静默写进一个读不到的格子，不如说清。
      if (scopeMode() === 'global') {
        return { ok: false, error: '隔离已关闭（全局模式）：没有会话层可写。要改就改全局设置，或先把隔离粒度调成「按对话」/「按工作区」。' }
      }
      // 面板给的是当前层的键；斜杠 / 旧调用可能给真实 sessionId → 统一折到当前模式。
      const sessionId = await scopeKeyForId(rawId)
      const settings = await readToolTableSettings()
      // 侧车 unknown：会话覆盖也拒绝写入 —— 基线 / 全局兜底都读不准，落一份基于空表的
      // 覆盖只会把问题搬到会话层。读取（上面那次）仍按"上次成功值 → 出厂默认"服务。
      if (args && (args.set === true || args.toggle !== undefined) && toolTableState().state === 'unknown') {
        return { ok: false, error: toolTableWriteError() }
      }
      let scope = scopeStore.scopeOfSync(sessionId)
      // 两条写路：`set` = 整份替换（面板用），`toggle` = 逐条改（模型用）。
      // 后者的改动落在**当前这份**名单上，在写锁里现读现改 —— 整份替换要先读出名单
      // 再算差量，读与写之间有窗口，两个写者（面板、模型）会互相覆盖（丢更新）。
      // 两个方向都不收：开着的不能关、关着的不能开，这条工具没有"工具表自己记的状态"。
```

</details>

#### 缺口

- 未实测并发及下次会话刷新
  **影响**：保留人工配置来源
  **进一步探讨**：对照两个获准测试会话的状态

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 管理视图能独立承担权限控制吗？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

宿主的执行侧 guard 与管理状态是不同边界。代码留有守卫缺失及注册失败的运行提示，权限和审计应由实际宿主验证。本轮只保留防御能力和依赖判断。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:6984-7004](https://github.com/ouli-1242/dsh-plugin-tool-management/blob/bcb8d06722b074d9137fb1c576a63a210b563274/src/index.ts#L6984-L7004)

执行守卫装载结果和缺失提示。

<details>
<summary>查看原文（21行）</summary>

```text
        }), 'dsh-plugin-tool-management: disabled mcp tool guard')
        clearRuntimeNote('mcp-tool-guard')
      } catch (e) {
        noteRuntime({
          id: 'mcp-tool-guard',
          label: 'MCP 工具执行守卫',
          kind: 'write',
          fallback: 'inform-only',
          detail: '执行守卫注册失败（' + message(e) + '）：停用的 MCP 工具可能仍可被调用；可见性摘除与停用表仍会尽力生效。',
          detailKey: 'mcp-tool-guard.register-failed',
          params: { reason: message(e) },
        })
      }
    } else {
      noteRuntime({
        id: 'mcp-tool-guard',
        label: 'MCP 工具执行守卫',
        kind: 'write',
        fallback: 'inform-only',
        detail: '宿主 tools 服务没有 guard（官方接口变了）：执行侧拦截不存在，停用的 MCP 工具可能仍可被调用。',
        detailKey: 'mcp-tool-guard.missing',
```

</details>

**依据 2 · 源码核查**：[package.json:32-45](https://github.com/ouli-1242/dsh-plugin-tool-management/blob/bcb8d06722b074d9137fb1c576a63a210b563274/package.json#L32-L45)

运行前提及构建映射。

<details>
<summary>查看原文（14行）</summary>

```text
  "engines": {
    "dsh": ">=0.2.3-alpha.2 <0.2.4",
    "node": ">=24.9"
  },
  "publishConfig": {
    "registry": "https://registry.npmjs.org",
    "access": "public"
  },
  "scripts": {
    "build": "tsc -p tsconfig.json && node scripts/sync-client.mjs && node scripts/sync-profile.mjs",
    "prepublishOnly": "npm run build && npm run lint && npm run check:i18n && npm run check:css && npm run typecheck:client && node --test test/client-exports.test.mjs",
    "lint": "node --check lib/client.js && node --check lib/index.js",
    "typecheck:client": "node scripts/sync-client.mjs && tsc -p tsconfig.client.json",
    "check:css": "node scripts/check-css-chain.mjs",
```

</details>

#### 缺口

- 真实授权、审计及降级状态未知
  **影响**：依赖既有宿主保护
  **进一步探讨**：只查获准测试环境的生效诊断

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 工具表异常时恢复是否可以直接回滚？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

异常恢复只在读取异常时进入。先留存原件再用默认表写入，改名失败即停止，默认表写回失败会报告原件留存。退出或恢复后须核查实际状态，不能由错误消息推定两步均撤销。

#### 证据与依据

**依据 1 · 源码核查**：[src/tool-table-switch.ts:304-332](https://github.com/ouli-1242/dsh-plugin-tool-management/blob/bcb8d06722b074d9137fb1c576a63a210b563274/src/tool-table-switch.ts#L304-L332)

分步恢复和错误回执。

<details>
<summary>查看原文（29行）</summary>

```text
  async function repairToolTable(): Promise<{ ok: true; quarantined: string | null } | { ok: false; error: string }> {
    await deps.ensurePaths()
    return deps.withWriteLock(async () => {
      const abs = hubPath(TOOL_TABLE_FILE)
      const checked = checkToolTableRead(await deps.readJsonFileStrict(abs))
      if (checked.status === 'ok' || checked.status === 'missing') {
        return { ok: false as const, error: '工具表侧车当前可读（未损坏 / 未不可读），修复入口只在状态异常时可用；未改动任何东西' }
      }
      let quarantined: string | null = null
      try {
        quarantined = abs + '.corrupt-' + new Date().toISOString().replace(/[:.]/g, '-')
        await renameWithRetry(abs, quarantined)
      } catch (e) {
        // 改名失败（权限 / 占用）就**不**写：写下去等于把读不出来的原文件覆盖掉。
        return { ok: false as const, error: '修复失败（未改动原文件）：' + deps.message(e) }
      }
      const clean = normalizeHidden([...DEFAULT_HIDDEN_TOOLS])
      try {
        await deps.writeJsonFile(abs, { hidden: clean, presets: [] })
      } catch (e) {
        return { ok: false as const, error: '原文件已留存为 ' + quarantined + '，但写回出厂名单失败：' + deps.message(e) }
      }
      toolTableCache = { at: Date.now(), value: { hidden: clean, presets: [] }, off: new Set(clean) }
      toolTableStateValue = 'ok'
      toolTableIssueValue = null
      clearRuntimeNote('tool-table-file')
      try { deps.mcp.scheduleToolRestrictions() } catch { /* 可见性会等下一次 tools/change */ }
      return { ok: true as const, quarantined }
    })
```

</details>

#### 缺口

- 未实测权限失败和侧车恢复
  **影响**：人工备份及既有部署配置
  **进一步探讨**：从日志核对两段状态

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 有哪些足够小的采用验收？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

先比较两个获准测试会话的只读工具视图与宿主日志，记录配置归属、派生项和已知保护状态，再算人工确认耗时。状态不一致或无确切退路时停用测试，继续原生流程。

#### 证据与依据

**依据 1 · 源码核查**：[src/tool-table-switch.ts:232-254](https://github.com/ouli-1242/dsh-plugin-tool-management/blob/bcb8d06722b074d9137fb1c576a63a210b563274/src/tool-table-switch.ts#L232-L254)

可比的分项读数。

<details>
<summary>查看原文（23行）</summary>

```text
  // 行集是可勾选的那 22 条：自主笔记那条**故意不在里面**（它没有手动开关，开关在记忆页）。
  // 把它塞进来会让界面多画一行改不动的勾选，而"这条在不在表里"与"它发不发"是两件事。
  // 实际发送由 `withProactiveTool` 在总开关开着时补上，报告用 `derived` / `sentCount` 交代。
  const toolTableRows = (): ToolTableRow[] =>
    [...toolTableSizes].filter(([name]) => name !== PROACTIVE_MEMORY_TOOL).map(([name, bytes]) => ({ name, bytes }))
  /**
   * 当前生效的关停名单（只含用户手动关的）。
   *
   * 报表与真实发送必须同一口径：自主笔记那条不在这份名单里（用户改不了），报告通过
   * `derived` 单独说它开没开。顺手摘掉旧文件残留的名字 —— 读侧已经摘过一次，这里是第二道。
   */
  const effectiveHidden = (hidden: readonly string[] = [...toolTableHidden()]): string[] =>
    stripProactiveToolHidden(hidden)
  const toolTableReport = (hidden?: readonly string[]): ToolTableReport =>
    buildToolTableReport(
      toolTableRows(),
      effectiveHidden(hidden),
      deps.carrierHiddenTools ? deps.carrierHiddenTools() : [],
      {
        name: PROACTIVE_MEMORY_TOOL,
        active: proactiveOn() && toolTableSizes.has(PROACTIVE_MEMORY_TOOL),
        bytes: toolTableSizes.get(PROACTIVE_MEMORY_TOOL) ?? 0,
      },
```

</details>

**依据 2 · 源码核查**：[src/index.ts:6984-7004](https://github.com/ouli-1242/dsh-plugin-tool-management/blob/bcb8d06722b074d9137fb1c576a63a210b563274/src/index.ts#L6984-L7004)

宿主保护诊断。

<details>
<summary>查看原文（21行）</summary>

```text
        }), 'dsh-plugin-tool-management: disabled mcp tool guard')
        clearRuntimeNote('mcp-tool-guard')
      } catch (e) {
        noteRuntime({
          id: 'mcp-tool-guard',
          label: 'MCP 工具执行守卫',
          kind: 'write',
          fallback: 'inform-only',
          detail: '执行守卫注册失败（' + message(e) + '）：停用的 MCP 工具可能仍可被调用；可见性摘除与停用表仍会尽力生效。',
          detailKey: 'mcp-tool-guard.register-failed',
          params: { reason: message(e) },
        })
      }
    } else {
      noteRuntime({
        id: 'mcp-tool-guard',
        label: 'MCP 工具执行守卫',
        kind: 'write',
        fallback: 'inform-only',
        detail: '宿主 tools 服务没有 guard（官方接口变了）：执行侧拦截不存在，停用的 MCP 工具可能仍可被调用。',
        detailKey: 'mcp-tool-guard.missing',
```

</details>

**依据 3 · 源码核查**：[src/tool-table-switch.ts:304-332](https://github.com/ouli-1242/dsh-plugin-tool-management/blob/bcb8d06722b074d9137fb1c576a63a210b563274/src/tool-table-switch.ts#L304-L332)

退出需要关注的持久状态。

<details>
<summary>查看原文（29行）</summary>

```text
  async function repairToolTable(): Promise<{ ok: true; quarantined: string | null } | { ok: false; error: string }> {
    await deps.ensurePaths()
    return deps.withWriteLock(async () => {
      const abs = hubPath(TOOL_TABLE_FILE)
      const checked = checkToolTableRead(await deps.readJsonFileStrict(abs))
      if (checked.status === 'ok' || checked.status === 'missing') {
        return { ok: false as const, error: '工具表侧车当前可读（未损坏 / 未不可读），修复入口只在状态异常时可用；未改动任何东西' }
      }
      let quarantined: string | null = null
      try {
        quarantined = abs + '.corrupt-' + new Date().toISOString().replace(/[:.]/g, '-')
        await renameWithRetry(abs, quarantined)
      } catch (e) {
        // 改名失败（权限 / 占用）就**不**写：写下去等于把读不出来的原文件覆盖掉。
        return { ok: false as const, error: '修复失败（未改动原文件）：' + deps.message(e) }
      }
      const clean = normalizeHidden([...DEFAULT_HIDDEN_TOOLS])
      try {
        await deps.writeJsonFile(abs, { hidden: clean, presets: [] })
      } catch (e) {
        return { ok: false as const, error: '原文件已留存为 ' + quarantined + '，但写回出厂名单失败：' + deps.message(e) }
      }
      toolTableCache = { at: Date.now(), value: { hidden: clean, presets: [] }, off: new Set(clean) }
      toolTableStateValue = 'ok'
      toolTableIssueValue = null
      clearRuntimeNote('tool-table-file')
      try { deps.mcp.scheduleToolRestrictions() } catch { /* 可见性会等下一次 tools/change */ }
      return { ok: true as const, quarantined }
    })
```

</details>

#### 缺口

- 没有运行业务证据
  **影响**：只观察
  **进一步探讨**：记录对照与退出

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
