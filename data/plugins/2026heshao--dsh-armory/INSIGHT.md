# DSH Armory

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[a0055b2](https://github.com/2026heshao/dsh-armory/tree/a0055b28bc77e0242102ea69a7442e07a772348c)

<!-- BEGIN META -->
[![GitHub ★ 149](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=149&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/2026heshao/dsh-armory) [![npm 30d 9,452](https://img.shields.io/static/v1?label=npm+30d&message=9%2C452&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-armory) [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-armory)
<!-- END META -->

> **功能**：管理 DSH 项目与共享 MCP、技能和工具使用状态。

> **亮点**：[Q01](#research-q01) 在同一面板核配置和作用域连接。

> **主要限制**：[Q02](#research-q02) 配置成功、真实工具出现及账目能否分别核对？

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
  - [Q01 · 配置管理面板的新版改变是什么？](#detail-section-11)
  - [Q02 · 项目挂载和约略用量如何解释？](#detail-section-12)
  - [Q03 · 什么任务值得观察，何时恢复？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 多个项目复用已授权工具而不混用作用域。

手工维护各项目和全局配置。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 配置 | 查看及修改工具 | 受信来源 |
| 账本 | 估算上下文 | 账单另核 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 工具及 MCP 客户端 | 是 | 宿主登记 | 手工维护 |
| 经审核的服务 | 是 | 真实工具接入 | 暂不配置 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 对照 | 同一授权服务验证工具出现 | 核实际请求 |
| 退出 | 恢复原配置 | 复查连接和工具删除 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 接入 | 本机与 MCP 服务 | 对照配置与工具 | 费用未知 |
| 退出 | 工作区配置 | 恢复并核权限 | 无实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 工具挂载 | 按工作区登记 | 真实可用率 |
| 估算 | 可核 JSON 长度计算 | 模型账单 |

> **思考**：[Q02](#research-q02) 配置成功、真实工具出现及账目能否分别核对？

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 在同一面板核配置和作用域连接。

配置、宿主作用域和计量各有证据。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 配置成功、真实工具出现及账目能否分别核对？

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 单项目、单受控服务观察。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查，宿主、模型与费用未验。

- 已检查：作者 README、包清单、源码路径 lib/app-root.js、lib/client.js、lib/config-value.js、lib/index.js、lib/tool-ledger.js、lib/workspace-runtime.js、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根插件及普通授权工具。
- 下一步：仅固定源码静读。

**分析版本**

- **仓库**：[2026heshao/dsh-armory](https://github.com/2026heshao/dsh-armory)
- **版本号**：2.5.17（[固定提交 a0055b2](https://github.com/2026heshao/dsh-armory/tree/a0055b28bc77e0242102ea69a7442e07a772348c)）
- **版本日期**：2026-12-02（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 关闭闲置工具可降低实际开销，但需保持任务成功。

仅固定源码静读。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 4 | 320 | 264 | 37 | — |
| .md | source | 49 | 3581 | — | — | 78223 |
| .js | source | 41 | 35562 | 27481 | 7264 | — |
| .mjs | test | 105 | 26189 | 20264 | 4398 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-02），可前往 [GitHub Issues](https://github.com/2026heshao/dsh-armory/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：以正式旧 0fcf744cb4a67913c6af5cd1d32c38094a9c2f28 对照 a0055b28bc77e0242102ea69a7442e07a772348c，逐项映射旧 Q01–Q04 管理、作用域、计量和回退。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 配置管理面板的新版改变是什么？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

宿主面板把导入预览、项目作用域和工具控制放在同处。新版配置表达式在 UI 面可转为文本，无法还原时保留表达式显示，兼容路径遇根上下文读取失败可回当前作用域。显示正常不证明输入可信或远端已连接。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:1535-1557](https://github.com/2026heshao/dsh-armory/blob/a0055b28bc77e0242102ea69a7442e07a772348c/lib/index.js#L1535-L1557)

宿主管理 Remote 接口

<details>
<summary>查看原文（23行）</summary>

```text
			_list_decorators = [Remote("list")];
			__esDecorate(this, null, _list_decorators, { kind: "method", name: "list", static: false, private: false, access: { has: (obj) => "list" in obj, get: (obj) => obj.list }, metadata: _metadata }, null, _instanceExtraInitializers);
			_status_decorators = [Remote("status")];
			__esDecorate(this, null, _status_decorators, { kind: "method", name: "status", static: false, private: false, access: { has: (obj) => "status" in obj, get: (obj) => obj.status }, metadata: _metadata }, null, _instanceExtraInitializers);
			_enable_decorators = [Remote("enable")];
			__esDecorate(this, null, _enable_decorators, { kind: "method", name: "enable", static: false, private: false, access: { has: (obj) => "enable" in obj, get: (obj) => obj.enable }, metadata: _metadata }, null, _instanceExtraInitializers);
			_disable_decorators = [Remote("disable")];
			__esDecorate(this, null, _disable_decorators, { kind: "method", name: "disable", static: false, private: false, access: { has: (obj) => "disable" in obj, get: (obj) => obj.disable }, metadata: _metadata }, null, _instanceExtraInitializers);
			_reconnect_decorators = [Remote("reconnect")];
			__esDecorate(this, null, _reconnect_decorators, { kind: "method", name: "reconnect", static: false, private: false, access: { has: (obj) => "reconnect" in obj, get: (obj) => obj.reconnect }, metadata: _metadata }, null, _instanceExtraInitializers);
			_tools_decorators = [Remote("tools")];
			__esDecorate(this, null, _tools_decorators, { kind: "method", name: "tools", static: false, private: false, access: { has: (obj) => "tools" in obj, get: (obj) => obj.tools }, metadata: _metadata }, null, _instanceExtraInitializers);
			_add_decorators = [Remote("add")];
			__esDecorate(this, null, _add_decorators, { kind: "method", name: "add", static: false, private: false, access: { has: (obj) => "add" in obj, get: (obj) => obj.add }, metadata: _metadata }, null, _instanceExtraInitializers);
			_update_decorators = [Remote("update")];
			__esDecorate(this, null, _update_decorators, { kind: "method", name: "update", static: false, private: false, access: { has: (obj) => "update" in obj, get: (obj) => obj.update }, metadata: _metadata }, null, _instanceExtraInitializers);
			_remove_decorators = [Remote("removeServer")];
			__esDecorate(this, null, _remove_decorators, { kind: "method", name: "removeServer", static: false, private: false, access: { has: (obj) => "removeServer" in obj, get: (obj) => obj.removeServer }, metadata: _metadata }, null, _instanceExtraInitializers);
			_reveal_decorators = [Remote("reveal")];
			__esDecorate(this, null, _reveal_decorators, { kind: "method", name: "reveal", static: false, private: false, access: { has: (obj) => "reveal" in obj, get: (obj) => obj.reveal }, metadata: _metadata }, null, _instanceExtraInitializers);
			_previewImport_decorators = [Remote("previewImport")];
			__esDecorate(this, null, _previewImport_decorators, { kind: "method", name: "previewImport", static: false, private: false, access: { has: (obj) => "previewImport" in obj, get: (obj) => obj.previewImport }, metadata: _metadata }, null, _instanceExtraInitializers);
			_importJson_decorators = [Remote("importJson")];
```

</details>

**依据 2 · 源码核查**：[lib/client.js:16919-16932](https://github.com/2026heshao/dsh-armory/blob/a0055b28bc77e0242102ea69a7442e07a772348c/lib/client.js#L16919-L16932)

管理面板和输入入口

<details>
<summary>查看原文（14行）</summary>

```text
    // 晚于布局）。
    ctx.slots.inject('main', () =>
      ctx.slots.register({ name: 'main', key: PANEL_ID, label: panelLabel(), inject: () => ({ call, timer, pluginManager }) }, McpBoardPage),
    );
    // 输入框召唤菜单（conversation.input.right，list 型 slot）：权限/模型座位右侧的小图标，
    // 点开 = 技能/MCP/专家/本项目四分类 + 悬停子菜单。声明感知注入（会话 slot 由 conversation
    // 包声明，加载顺序不保证）；菜单组件自管开关与外部点击关闭。
    // sessionId 由 slot 渲染作为 prop 显式传入（session 座位约定：id 只走 props，不走 summary 投影），
    // 「挂专家」的人设通道 RPC 用它寻址当前会话。
    ctx.slots.inject('conversation.input.right', () =>
      ctx.slots.register({ name: 'conversation.input.right', id: PANEL_ID + '-quick', order: 40, label: panelLabel(), inject: (sessionId) => ({ call, sessionId }) }, SummonQuickMenu),
    );
    // 会话头「当前生效专家」徽章（conversation.session.header.actions，list 型 slot）：
    // 与宿主 AgentPresetLabel 同列——但显示的是人设通道真正生效的专家（expertActive），
```

</details>

**依据 3 · 源码核查**：[lib/config-value.js:34-55](https://github.com/2026heshao/dsh-armory/blob/a0055b28bc77e0242102ea69a7442e07a772348c/lib/config-value.js#L34-L55)

配置表达式按可显示形式保留

<details>
<summary>查看原文（22行）</summary>

```text
export function printableConfigValue(value) {
  if (!value || typeof value !== 'object' || Array.isArray(value)) return value;
  const expr = value[JS_EXPR_KEY];
  return typeof expr === 'string' ? `!!js ${expr}` : value;
}

/**
 * 配置字段的展示归一：对象表达式 → `!!js …` → 文件模板 `${VAR}`。
 *
 * @param {unknown} value 配置字段的 raw 值
 * @returns {unknown} 展示值；字符串一定不以内部 `!!js` 前缀出现（除还原失败时）
 */
export function presentConfigValue(value) {
  const text = printableConfigValue(value);
  if (typeof text !== 'string' || !text.startsWith('!!js ')) return text;
  try {
    return toTemplate(text);
  } catch {
    // 还原失败（含复杂的 `!!js` 表达式）：保留 `!!js …` 原文比空串可读，
    // 但序列化到界面上的永远是字符串，不会再出现 React #31。
    return text;
  }
```

</details>

**依据 4 · 源码核查**：[lib/app-root.js:22-33](https://github.com/2026heshao/dsh-armory/blob/a0055b28bc77e0242102ea69a7442e07a772348c/lib/app-root.js#L22-L33)

新版上下文和旧版兼容选择

<details>
<summary>查看原文（12行）</summary>

```text
export function rootOf(ctx) {
  if (!ctx || typeof ctx !== 'object') return ctx;
  try {
    // 新版：symbol 属性由子上下文原型继承，任意层级读到的都是同一个 app root。
    const root = ctx[APP_ROOT];
    if (root) return root;
    return ctx.root || ctx;
  } catch {
    // 新版读未注入的 ctx.root 会抛错。此时宁可按本层作用域归并（统计口径粗一点），
    // 也不能让一次读取失败把插件的 apply 带走。
    return ctx;
  }
```

</details>

#### 缺口

- 无新版宿主和旧配置迁移验收
  **影响**：实际兼容及用户收益未知
  **进一步探讨**：用独立项目试无敏配置与同名条目

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 项目挂载和约略用量如何解释？

**研究主题**：工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

连接作用域的 schema 可按会话再登记，查不到或失败有诊断，连接准备和模型能看见工具仍须证实。工具账本用 JSON 字符数估计上下文，能帮助选较少工具，但非模型账单；当前发送记录、工具可见性和费用各自验收。

#### 证据与依据

**依据 1 · 源码核查**：[lib/app-root.js:22-33](https://github.com/2026heshao/dsh-armory/blob/a0055b28bc77e0242102ea69a7442e07a772348c/lib/app-root.js#L22-L33)

新版上下文和旧版兼容选择

<details>
<summary>查看原文（12行）</summary>

```text
export function rootOf(ctx) {
  if (!ctx || typeof ctx !== 'object') return ctx;
  try {
    // 新版：symbol 属性由子上下文原型继承，任意层级读到的都是同一个 app root。
    const root = ctx[APP_ROOT];
    if (root) return root;
    return ctx.root || ctx;
  } catch {
    // 新版读未注入的 ctx.root 会抛错。此时宁可按本层作用域归并（统计口径粗一点），
    // 也不能让一次读取失败把插件的 apply 带走。
    return ctx;
  }
```

</details>

**依据 2 · 源码核查**：[lib/workspace-runtime.js:671-699](https://github.com/2026heshao/dsh-armory/blob/a0055b28bc77e0242102ea69a7442e07a772348c/lib/workspace-runtime.js#L671-L699)

从当前项目作用域登记工具

<details>
<summary>查看原文（29行）</summary>

```text
function syncSessionProjectTools(ctx, slot) {
	if (slot.disposed) return;
	const { entry, agentCtx } = slot;
	const tools = toolsServiceOf(ctx);
	const agentTools = agentCtx.tools;
	if (!tools || !agentTools || typeof agentTools.register !== "function") return;
	const prefix = `mcp__${entry.serverName}__`;
	const present = new Set();
	let failed = false;
	let schemas = [];
	// 与面板读同一份判定（含作用域故障记账），不另写一套「读空就当没有工具」的启发式。
	if (tools) schemas = readScopedToolSchemas(ctx, entry).schemas;
	for (const schema of schemas) {
		if (!schema.name.startsWith(prefix)) continue;
		present.add(schema.name);
		if (slot.toolDisposers.has(schema.name)) continue;
		let def;
		try {
			def = tools.get(schema.name, entry.scopeKey);
		} catch (error) {
			// 同一个「宿主工具视图不可用」类的问题，归到同一条诊断通道（否则会被上层的
			// reconcile catch 吞掉，变成「会话默默少工具」）。
			failed = true;
			recordWorkspaceMountError(entry.wsPath, entry.serverName, error);
			continue;
		}
		if (!def) continue;
		try {
			slot.toolDisposers.set(schema.name, agentTools.register(def));
```

</details>

**依据 3 · 源码核查**：[lib/tool-ledger.js:181-207](https://github.com/2026heshao/dsh-armory/blob/a0055b28bc77e0242102ea69a7442e07a772348c/lib/tool-ledger.js#L181-L207)

估算依据为 JSON 长度

<details>
<summary>查看原文（27行）</summary>

```text
/**
 * 上下文 token 估算。Schema 以 ASCII 为主，4 字符 ≈ 1 token 是公开常用的粗估；
 * 只用于相对比较与量级感知，不承诺精确计费。
 * @param {string} text
 * @returns {number}
 */
function estimateTokens(text) {
	return Math.ceil(text.length / 4);
}

/**
 * 单个工具 Schema 投影成「要下发的那段 JSON」后的上下文税。
 *
 * 注册表侧与日志真实下发侧**必须共用这一个投影**：两处各写一遍 `{name, description,
 * parameters}` 时，任何一侧改了键集合或兜底写法，「注册表快照 vs 真实下发」的偏差里就会
 * 混进口径差而不是真差异，那个偏差卡就成了长期误报的假告警。
 * @param {{name: string, description?: string, parameters?: unknown}} tool
 * @returns {number} 估算 token 数。
 */
function schemaTokensOf(tool) {
	return estimateTokens(JSON.stringify({ name: tool.name, description: tool.description || "", parameters: tool.parameters ?? null }));
}

/**
 * 一次请求真实下发的整份工具清单的税（§6.1，口径与 {@link schemaTokensOf} 逐工具一致）。
 * @param {Array<{name?: unknown, description?: unknown, parameters?: unknown}>} tools
 * @returns {{ tokens: number, toolCount: number }}
```

</details>

**依据 4 · 源码核查**：[lib/workspace-runtime.js:698-720](https://github.com/2026heshao/dsh-armory/blob/a0055b28bc77e0242102ea69a7442e07a772348c/lib/workspace-runtime.js#L698-L720)

挂载和解除会话工具

<details>
<summary>查看原文（23行）</summary>

```text
		try {
			slot.toolDisposers.set(schema.name, agentTools.register(def));
		} catch (error) {
			failed = true;
			recordWorkspaceMountError(entry.wsPath, entry.serverName, error);
			ctx.logger?.warn?.(`mcp-manager: 项目 MCP ${entry.serverName} 工具 ${schema.name} 注册失败: ${error?.message ?? error}`);
		}
	}
	// 只在本轮全部成功、且确实拿到了工具时才清除失败记录。放在循环里清会让前一个工具刚记下的
	// 失败被后一个工具的成功抹掉，于是面板看起来一切正常而会话实际缺工具。
	if (!failed && slot.toolDisposers.size) clearWorkspaceMountError(entry.wsPath, entry.serverName);
	// 撤掉已从共享连接消失的工具（服务器 tools/list_changed 或断连）。
	for (const [name, dispose] of slot.toolDisposers) {
		if (present.has(name)) continue;
		try { dispose(); } catch { /* noop */ }
		slot.toolDisposers.delete(name);
	}
}
// 撤回某 app root 下所有存活会话的项目工具投射并释放引用（插件 HMR/卸载时调用）。
// 不撤的话，运行中会话的工具定义仍指向已被销毁的共享连接（僵尸工具）。
// 走每个 slot 自己的 cordis disposer（官方幂等），于是会话之后正常销毁时不会重复释放。
function disposeAllProjectSlots(ctx) {
	const slotsByAgent = agentProjectSlotsByRoot.get(appRoot(ctx));
```

</details>

#### 缺口

- 未验远端连接、工具调用和账单
  **影响**：不能将估算换算真实费用
  **进一步探讨**：用已授权固定测试任务核实际调用和费用

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 什么任务值得观察，何时恢复？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

维护多项目 MCP 的操作者可用一个已有授权服务观察。相比手工编辑多个配置，面板可复核导入与会话工具登记。错作用域、失联、必需工具消失或估算偏离实际时恢复原项目配置并清状态。

#### 证据与依据

**依据 1 · 源码核查**：[lib/client.js:16919-16932](https://github.com/2026heshao/dsh-armory/blob/a0055b28bc77e0242102ea69a7442e07a772348c/lib/client.js#L16919-L16932)

管理面板和输入入口

<details>
<summary>查看原文（14行）</summary>

```text
    // 晚于布局）。
    ctx.slots.inject('main', () =>
      ctx.slots.register({ name: 'main', key: PANEL_ID, label: panelLabel(), inject: () => ({ call, timer, pluginManager }) }, McpBoardPage),
    );
    // 输入框召唤菜单（conversation.input.right，list 型 slot）：权限/模型座位右侧的小图标，
    // 点开 = 技能/MCP/专家/本项目四分类 + 悬停子菜单。声明感知注入（会话 slot 由 conversation
    // 包声明，加载顺序不保证）；菜单组件自管开关与外部点击关闭。
    // sessionId 由 slot 渲染作为 prop 显式传入（session 座位约定：id 只走 props，不走 summary 投影），
    // 「挂专家」的人设通道 RPC 用它寻址当前会话。
    ctx.slots.inject('conversation.input.right', () =>
      ctx.slots.register({ name: 'conversation.input.right', id: PANEL_ID + '-quick', order: 40, label: panelLabel(), inject: (sessionId) => ({ call, sessionId }) }, SummonQuickMenu),
    );
    // 会话头「当前生效专家」徽章（conversation.session.header.actions，list 型 slot）：
    // 与宿主 AgentPresetLabel 同列——但显示的是人设通道真正生效的专家（expertActive），
```

</details>

**依据 2 · 源码核查**：[lib/workspace-runtime.js:671-699](https://github.com/2026heshao/dsh-armory/blob/a0055b28bc77e0242102ea69a7442e07a772348c/lib/workspace-runtime.js#L671-L699)

从当前项目作用域登记工具

<details>
<summary>查看原文（29行）</summary>

```text
function syncSessionProjectTools(ctx, slot) {
	if (slot.disposed) return;
	const { entry, agentCtx } = slot;
	const tools = toolsServiceOf(ctx);
	const agentTools = agentCtx.tools;
	if (!tools || !agentTools || typeof agentTools.register !== "function") return;
	const prefix = `mcp__${entry.serverName}__`;
	const present = new Set();
	let failed = false;
	let schemas = [];
	// 与面板读同一份判定（含作用域故障记账），不另写一套「读空就当没有工具」的启发式。
	if (tools) schemas = readScopedToolSchemas(ctx, entry).schemas;
	for (const schema of schemas) {
		if (!schema.name.startsWith(prefix)) continue;
		present.add(schema.name);
		if (slot.toolDisposers.has(schema.name)) continue;
		let def;
		try {
			def = tools.get(schema.name, entry.scopeKey);
		} catch (error) {
			// 同一个「宿主工具视图不可用」类的问题，归到同一条诊断通道（否则会被上层的
			// reconcile catch 吞掉，变成「会话默默少工具」）。
			failed = true;
			recordWorkspaceMountError(entry.wsPath, entry.serverName, error);
			continue;
		}
		if (!def) continue;
		try {
			slot.toolDisposers.set(schema.name, agentTools.register(def));
```

</details>

**依据 3 · 源码核查**：[lib/tool-ledger.js:181-207](https://github.com/2026heshao/dsh-armory/blob/a0055b28bc77e0242102ea69a7442e07a772348c/lib/tool-ledger.js#L181-L207)

估算依据为 JSON 长度

<details>
<summary>查看原文（27行）</summary>

```text
/**
 * 上下文 token 估算。Schema 以 ASCII 为主，4 字符 ≈ 1 token 是公开常用的粗估；
 * 只用于相对比较与量级感知，不承诺精确计费。
 * @param {string} text
 * @returns {number}
 */
function estimateTokens(text) {
	return Math.ceil(text.length / 4);
}

/**
 * 单个工具 Schema 投影成「要下发的那段 JSON」后的上下文税。
 *
 * 注册表侧与日志真实下发侧**必须共用这一个投影**：两处各写一遍 `{name, description,
 * parameters}` 时，任何一侧改了键集合或兜底写法，「注册表快照 vs 真实下发」的偏差里就会
 * 混进口径差而不是真差异，那个偏差卡就成了长期误报的假告警。
 * @param {{name: string, description?: string, parameters?: unknown}} tool
 * @returns {number} 估算 token 数。
 */
function schemaTokensOf(tool) {
	return estimateTokens(JSON.stringify({ name: tool.name, description: tool.description || "", parameters: tool.parameters ?? null }));
}

/**
 * 一次请求真实下发的整份工具清单的税（§6.1，口径与 {@link schemaTokensOf} 逐工具一致）。
 * @param {Array<{name?: unknown, description?: unknown, parameters?: unknown}>} tools
 * @returns {{ tokens: number, toolCount: number }}
```

</details>

**依据 4 · 源码核查**：[lib/workspace-runtime.js:698-720](https://github.com/2026heshao/dsh-armory/blob/a0055b28bc77e0242102ea69a7442e07a772348c/lib/workspace-runtime.js#L698-L720)

挂载和解除会话工具

<details>
<summary>查看原文（23行）</summary>

```text
		try {
			slot.toolDisposers.set(schema.name, agentTools.register(def));
		} catch (error) {
			failed = true;
			recordWorkspaceMountError(entry.wsPath, entry.serverName, error);
			ctx.logger?.warn?.(`mcp-manager: 项目 MCP ${entry.serverName} 工具 ${schema.name} 注册失败: ${error?.message ?? error}`);
		}
	}
	// 只在本轮全部成功、且确实拿到了工具时才清除失败记录。放在循环里清会让前一个工具刚记下的
	// 失败被后一个工具的成功抹掉，于是面板看起来一切正常而会话实际缺工具。
	if (!failed && slot.toolDisposers.size) clearWorkspaceMountError(entry.wsPath, entry.serverName);
	// 撤掉已从共享连接消失的工具（服务器 tools/list_changed 或断连）。
	for (const [name, dispose] of slot.toolDisposers) {
		if (present.has(name)) continue;
		try { dispose(); } catch { /* noop */ }
		slot.toolDisposers.delete(name);
	}
}
// 撤回某 app root 下所有存活会话的项目工具投射并释放引用（插件 HMR/卸载时调用）。
// 不撤的话，运行中会话的工具定义仍指向已被销毁的共享连接（僵尸工具）。
// 走每个 slot 自己的 cordis disposer（官方幂等），于是会话之后正常销毁时不会重复释放。
function disposeAllProjectSlots(ctx) {
	const slotsByAgent = agentProjectSlotsByRoot.get(appRoot(ctx));
```

</details>

#### 缺口

- 任务耗时、费用及退出未验
  **影响**：难估计团队推广效益
  **进一步探讨**：试同一任务、恢复和实际工具可用率

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
