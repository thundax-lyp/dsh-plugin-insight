# DeepSeek Plugin Store

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[b1d0b4d](https://github.com/Ericwong5021/deepseek-plugin-store/tree/b1d0b4d0bc230a3726483aa6ae6e0566cee2ff36)

<!-- BEGIN META -->
[![GitHub ★ 22](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=22&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Ericwong5021/deepseek-plugin-store)
<!-- END META -->

> **功能**：从侧栏打开插件目录，并衔接当前宿主的选择及安装。

> **亮点**：侧栏插入商店入口，采用当前会话绑定并以 web 为安装目标 profile。连接断开、会话未就绪和命令缺失都各有错误返回。 见 [Q01](#research-q01)。

> **主要限制**：内嵌页消息须同时符合预期 origin 和当前 frame 窗口才处理；安装请求还按消息和列表形状检查。该交接只证明消息来源与形状的检查，不能证明每个插件已经审查。 见 [Q02](#research-q02)。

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
  - [Q01 · 从侧栏到安装需什么会话条件？](#detail-section-11)
  - [Q02 · 浏览内容与宿主请求在哪一层交接？](#detail-section-12)
  - [Q03 · 工具将哪些动作交给宿主？](#detail-section-13)
  - [Q04 · 怎样检查集成少做了多少人工步骤？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：DSH 操作者查阅目录并给获准的 Web profile 安装插件

人工独立核查固定包来源后通过宿主安装

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | 界面 | 侧栏和商店页面。 | 实际安装和回滚未知 | 
 | 用户命令 | 安装选中的插件。 | 实际安装和回滚未知 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | 宿主与相关资源 | 必需 | 兼容 DSH Web 会话、商店页面和宿主命令 | 回人工独立核查固定包来源后通过宿主安装 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 选择任务 | DSH 操作者查阅目录并给获准的 Web profile 安装插件 | 固定插件载入 | 
 | 对照 | 先用不含业务数据的隔离 profile 看结果是否对应 | 保留人工路径 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | 兼容 DSH Web 会话、商店页面和宿主命令 | 验收入口 | 实际时间未知 | 
 | 持续 | 内嵌页消息须同时符合预期 origin 和当前 frame 窗口才处理；安装请求还按消息和列表形状检查。该交接只证明消息来源与形状的检查，不能证明每个插件已经审查。 | 观察实际收益 | 耗时待测 | 
 | 退出 | 人工独立核查固定包来源后通过宿主安装 | 核对现场状态 | 可独立走人工 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 主要任务 | 目录 Web 页面与 DSH 用户安装命令衔接 | 缺少真实对照 |

> **思考**：内嵌页消息须同时符合预期 origin 和当前 frame 窗口才处理；安装请求还按消息和列表形状检查。该交接只证明消息来源与形状的检查，不能证明每个插件已经审查。 见 [Q02](#research-q02)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：侧栏插入商店入口，采用当前会话绑定并以 web 为安装目标 profile。连接断开、会话未就绪和命令缺失都各有错误返回。 见 [Q01](#research-q01)。

宿主用户命令调用 DSH 原有安装入口，错误按子进程结果显示。用户仍依赖兼容宿主及包审查；目录展示无法保证任意仓库的安全或安装兼容。 见 [Q03](#research-q03)。

<a id="detail-section-5"></a>

### 1.4 主要限制

内嵌页消息须同时符合预期 origin 和当前 frame 窗口才处理；安装请求还按消息和列表形状检查。该交接只证明消息来源与形状的检查，不能证明每个插件已经审查。 见 [Q02](#research-q02)。

<a id="detail-section-6"></a>

### 1.5 使用建议

需要在 DSH Web 查阅候选插件的操作者可以观察目录。比手工切到目录及宿主多一次会话内选择到安装的衔接。来源审查、目标 profile 和可撤销性无法确认时，回独立人工流程。 见 [Q04](#research-q04)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核对固定源码中的入口、行为与限制，实际运行待验证。

- 已检查：作者 README、包清单、源码路径 lib/index.js、lib/types/client/Store.js、lib/types/client/index.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定选中根包；限报告列出的能力。
- 下一步：先用不含业务数据的隔离 profile 看结果是否对应

**分析版本**

- **仓库**：[Ericwong5021/deepseek-plugin-store](https://github.com/Ericwong5021/deepseek-plugin-store)
- **版本号**：0.3.2（[固定提交 b1d0b4d](https://github.com/Ericwong5021/deepseek-plugin-store/tree/b1d0b4d0bc230a3726483aa6ae6e0566cee2ff36)）
- **版本日期**：2026-09-03（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

先用不含业务数据的隔离 profile 看结果是否对应 见 [Q04](#research-q04)。

先用不含业务数据的隔离 profile 看结果是否对应

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 10 | 5870 | — | — | 156415 |
| .js | source | 6 | 558 | 548 | 12 | — |
| .mjs | source | 24 | 3842 | 3583 | 81 | — |
| .mjs | test | 1 | 138 | 130 | 5 | — |

</details>

**活跃度**

[![Issue 未关闭 56](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=56&color=737b86&logo=github)](https://github.com/Ericwong5021/deepseek-plugin-store/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=3&color=737b86&logo=github)](https://github.com/Ericwong5021/deepseek-plugin-store/issues?q=is%3Aissue+created%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z) [![近30天关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/Ericwong5021/deepseek-plugin-store/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：DSH 操作者查阅目录并给获准的 Web profile 安装插件能否通过固定入口完成该任务？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 从侧栏到安装需什么会话条件？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

侧栏插入商店入口，采用当前会话绑定并以 web 为安装目标 profile。连接断开、会话未就绪和命令缺失都各有错误返回。

#### 证据与依据

**依据 1 · 源码核查**：[lib/types/client/index.js:2-25](https://github.com/Ericwong5021/deepseek-plugin-store/blob/b1d0b4d0bc230a3726483aa6ae6e0566cee2ff36/lib/types/client/index.js#L2-L25)

入口与会话检查。

<details>
<summary>查看原文（24行）</summary>

```text
export const inject = ['slots', 'sessions', 'connection'];
export function apply(ctx) {
    const connection = ctx.get('connection');
    const connectionStatus = {
        getSnapshot: () => connection?.hostDescription.getSnapshot() !== undefined,
        subscribe: (listener) => connection?.hostDescription.subscribe(listener) ?? (() => { }),
    };
    const disconnected = () => new Error('DSH 连接已断开，请重新启动 DSH 后重试');
    ctx.slots.inject('sidebar.footer.action', () => ctx.slots.register({
        name: 'sidebar.footer.action',
        id: 'plugin-store',
        order: 70,
        inject: () => ({
            connectionStatus,
            openSession: (sessionId) => { ctx.sessions.open(sessionId); },
            installPlugins: async (specs) => {
                if (!connectionStatus.getSnapshot())
                    throw disconnected();
                const sessionId = ctx.sessions.list.getSnapshot().current;
                if (sessionId === undefined)
                    throw new Error('请先打开一个 DSH 会话，再安装插件');
                const binding = ctx.sessions.binding(sessionId);
                if (binding === undefined)
                    throw new Error('当前 DSH 会话尚未就绪');
```

</details>

**依据 2 · 源码核查**：[lib/types/client/index.js:26-38](https://github.com/Ericwong5021/deepseek-plugin-store/blob/b1d0b4d0bc230a3726483aa6ae6e0566cee2ff36/lib/types/client/index.js#L26-L38)

目标 profile 和结果处理。

<details>
<summary>查看原文（13行）</summary>

```text
                const payload = JSON.stringify({ profile: 'web', specs });
                const encoded = btoa(payload).replaceAll('+', '-').replaceAll('/', '_').replace(/=+$/u, '');
                const result = await binding.session.command(`/plugin-store-install ${encoded}`);
                if (!result.ok) {
                    if (!connectionStatus.getSnapshot() || /failed to fetch|networkerror|load failed|transport failure/iu.test(result.error.message))
                        throw disconnected();
                    throw new Error(result.error.message);
                }
                if (!result.value.matched)
                    throw new Error('当前 DSH 未提供插件安装命令');
            },
        }),
    }, StoreTrigger));
```

</details>

#### 缺口

- 实际目标实例未验
  **影响**：独立核对后手工安装
  **进一步探讨**：确认安装目标和结果

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 浏览内容与宿主请求在哪一层交接？

**研究主题**：功能与机制、缺陷与关键质疑

#### 完整回答

内嵌页消息须同时符合预期 origin 和当前 frame 窗口才处理；安装请求还按消息和列表形状检查。该交接只证明消息来源与形状的检查，不能证明每个插件已经审查。

#### 证据与依据

**依据 1 · 源码核查**：[lib/types/client/Store.js:84-109](https://github.com/Ericwong5021/deepseek-plugin-store/blob/b1d0b4d0bc230a3726483aa6ae6e0566cee2ff36/lib/types/client/Store.js#L84-L109)

窗口、来源与结构校验。

<details>
<summary>查看原文（26行）</summary>

```text
    useEffect(() => {
        const frame = frameRef.current;
        if (frame === null)
            return;
        const sendReady = () => frame.contentWindow?.postMessage({ source: 'deepseek-dsh', type: 'dsh-store-capabilities', install: connected, catalogSchema: 2, pluginVersion }, storeOrigin);
        const onMessage = (event) => {
            if (event.origin !== storeOrigin || event.source !== frame.contentWindow)
                return;
            const data = event.data;
            if (typeof data !== 'object' || data === null || data.source !== 'deepseek-plugin-store')
                return;
            if (data.type === 'dsh-store-ready') {
                sendReady();
                return;
            }
            if (data.type !== 'dsh-install-request' || !Array.isArray(data.specs) || data.specs.some((spec) => typeof spec !== 'string'))
                return;
            setInstalling(true);
            const source = event.source;
            const reply = (message) => {
                if (source !== null && typeof source.postMessage === 'function') {
                    ;
                    source.postMessage(message, { targetOrigin: event.origin });
                }
            };
            void installPlugins(data.specs).then(() => reply({ source: 'deepseek-dsh', type: 'dsh-install-result', ok: true }), (error) => reply({ source: 'deepseek-dsh', type: 'dsh-install-result', ok: false, error: error instanceof Error ? error.message : '安装失败' })).finally(() => setInstalling(false));
```

</details>

**依据 2 · 源码核查**：[lib/index.js:21-30](https://github.com/Ericwong5021/deepseek-plugin-store/blob/b1d0b4d0bc230a3726483aa6ae6e0566cee2ff36/lib/index.js#L21-L30)

宿主侧批量和来源形状校验。

<details>
<summary>查看原文（10行）</summary>

```text
	if (typeof payload !== "object" || payload === null || Array.isArray(payload)) throw new Error("安装请求内容无效");
	const record = payload;
	const profile = record.profile;
	const specs = record.specs;
	if (typeof profile !== "string" || !profilePattern.test(profile)) throw new Error("profile 名称无效");
	if (!Array.isArray(specs) || specs.length < 1 || specs.length > 20 || !specs.every((spec) => typeof spec === "string" && installSpecPattern.test(spec))) throw new Error("购物车中包含不受支持的插件来源");
	return {
		profile,
		specs: [...new Set(specs)]
	};
```

</details>

#### 缺口

- 服务端目录治理及实时信任未知
  **影响**：人工固定来源审查
  **进一步探讨**：核对内嵌目录和宿主边界

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 工具将哪些动作交给宿主？

**研究主题**：依赖、兼容与流程、工程质量与复用

#### 完整回答

宿主用户命令调用 DSH 原有安装入口，错误按子进程结果显示。用户仍依赖兼容宿主及包审查；目录展示无法保证任意仓库的安全或安装兼容。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:32-62](https://github.com/Ericwong5021/deepseek-plugin-store/blob/b1d0b4d0bc230a3726483aa6ae6e0566cee2ff36/lib/index.js#L32-L62)

交给宿主安装及回执。

<details>
<summary>查看原文（31行）</summary>

```text
async function installPlugins(ctx, rawInput) {
	const { profile, specs } = decodeRequest(rawInput);
	const entry = process.argv[1];
	if (entry === void 0 || entry === "") throw new Error("无法定位当前 DSH 命令入口");
	const handle = ctx.subprocess.spawn({
		argv: [
			process.execPath,
			entry,
			"plugin",
			"--profile",
			profile,
			"add",
			...specs
		],
		cwd: process.cwd(),
		stdio: {
			stdin: "ignore",
			stdout: { maxBytes: 16384 },
			stderr: { maxBytes: 16384 }
		},
		graceMs: 5e3,
		env: { DSH_HOME: dshHome() }
	});
	const outcome = await handle.done;
	const stdout = handle.collected.stdout?.readFrom(0).text.trim() ?? "";
	const stderr = handle.collected.stderr?.readFrom(0).text.trim() ?? "";
	if (outcome.exitCode !== 0) throw new Error(stderr || stdout || `dsh plugin 安装失败（退出码 ${String(outcome.exitCode)}）`);
	return {
		kind: "success",
		text: `已将 ${String(specs.length)} 个插件安装到 ${profile} profile`
	};
```

</details>

**依据 2 · 源码核查**：[lib/index.js:64-74](https://github.com/Ericwong5021/deepseek-plugin-store/blob/b1d0b4d0bc230a3726483aa6ae6e0566cee2ff36/lib/index.js#L64-L74)

用户命令。

<details>
<summary>查看原文（11行）</summary>

```text
function apply(ctx) {
	const host = ctx;
	host.commands.register({
		name: "plugin-store-install",
		description: "Install selected Plugin Store plugins into the active DSH profile",
		recordInput: false,
		handler: (invocation) => installPlugins(host, invocation.rawInput)
	});
}
//#endregion
export { apply, inject };
```

</details>

#### 缺口

- 实际安装和回滚未知
  **影响**：回宿主独立安装
  **进一步探讨**：只审查获准可信包和隔离 profile

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样检查集成少做了多少人工步骤？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

对照手工选择和安装获准的测试包，记录来源核对、连接错误、实际 profile 变化及撤销步骤。通过标准是选中项和宿主实际结果可对齐。

#### 证据与依据

**依据 1 · 源码核查**：[lib/types/client/index.js:17-35](https://github.com/Ericwong5021/deepseek-plugin-store/blob/b1d0b4d0bc230a3726483aa6ae6e0566cee2ff36/lib/types/client/index.js#L17-L35)

连接和会话前提。

<details>
<summary>查看原文（19行）</summary>

```text
            installPlugins: async (specs) => {
                if (!connectionStatus.getSnapshot())
                    throw disconnected();
                const sessionId = ctx.sessions.list.getSnapshot().current;
                if (sessionId === undefined)
                    throw new Error('请先打开一个 DSH 会话，再安装插件');
                const binding = ctx.sessions.binding(sessionId);
                if (binding === undefined)
                    throw new Error('当前 DSH 会话尚未就绪');
                const payload = JSON.stringify({ profile: 'web', specs });
                const encoded = btoa(payload).replaceAll('+', '-').replaceAll('/', '_').replace(/=+$/u, '');
                const result = await binding.session.command(`/plugin-store-install ${encoded}`);
                if (!result.ok) {
                    if (!connectionStatus.getSnapshot() || /failed to fetch|networkerror|load failed|transport failure/iu.test(result.error.message))
                        throw disconnected();
                    throw new Error(result.error.message);
                }
                if (!result.value.matched)
                    throw new Error('当前 DSH 未提供插件安装命令');
```

</details>

**依据 2 · 源码核查**：[lib/index.js:55-71](https://github.com/Ericwong5021/deepseek-plugin-store/blob/b1d0b4d0bc230a3726483aa6ae6e0566cee2ff36/lib/index.js#L55-L71)

安装结果和宿主回执。

<details>
<summary>查看原文（17行）</summary>

```text
	const outcome = await handle.done;
	const stdout = handle.collected.stdout?.readFrom(0).text.trim() ?? "";
	const stderr = handle.collected.stderr?.readFrom(0).text.trim() ?? "";
	if (outcome.exitCode !== 0) throw new Error(stderr || stdout || `dsh plugin 安装失败（退出码 ${String(outcome.exitCode)}）`);
	return {
		kind: "success",
		text: `已将 ${String(specs.length)} 个插件安装到 ${profile} profile`
	};
}
function apply(ctx) {
	const host = ctx;
	host.commands.register({
		name: "plugin-store-install",
		description: "Install selected Plugin Store plugins into the active DSH profile",
		recordInput: false,
		handler: (invocation) => installPlugins(host, invocation.rawInput)
	});
```

</details>

#### 缺口

- 缺少真实对照
  **影响**：回原有宿主路径
  **进一步探讨**：先用不含业务数据的隔离 profile 看结果是否对应

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
