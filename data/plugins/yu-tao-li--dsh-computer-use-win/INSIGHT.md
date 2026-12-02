# DSH Computer Use Win

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[9ceca5d](https://github.com/Yu-tao-Li/dsh-computer-use-win/tree/9ceca5d5414bfaa24b989930dc775aa5d28cb635)

<!-- BEGIN META -->
[![GitHub ★ 985](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=985&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Yu-tao-Li/dsh-computer-use-win) [![npm 30d 44,829](https://img.shields.io/static/v1?label=npm+30d&message=44%2C829&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-computer-use-win) [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-computer-use-win)
<!-- END META -->

> **功能**：将 Windows 桌面与浏览器的观察、输入、截图和 OCR 能力接到 DeepSeek Harness。

> **亮点**：从同一会话组合观察与操作，并提供低干扰目标、隔离连接和批量边界，见 [Q01](#research-q01)、[Q02](#research-q02)、[Q03](#research-q03)。

> **主要限制**：停止、审批、后台输入和批量完成各有边界。真实字段与业务状态需要独立回查，见 [Q02](#research-q02)、[Q03](#research-q03)、[Q05](#research-q05)。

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
  - [Q01 · 同一宿主会话怎样观察和操作专用测试桌面或网页？](#detail-section-11)
  - [Q02 · 后台输入、真实输入和接管停止怎么区分？](#detail-section-12)
  - [Q03 · 为什么批量完成数不代表任务达到目标？](#detail-section-13)
  - [Q04 · OCR 小字放大改变了什么？](#detail-section-14)
  - [Q05 · 怎样安全试用并判断引入接管和审批的成本？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：面向需要在没有业务接口的 Windows 程序读取字段、在网页或桌面录入少量草稿的 DSH 使用者。

人工逐步操作适合高影响动作，固定脚本适合控件稳定的重复任务。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | Windows 观察和输入 | 读应用字段、填测试草稿 | 需要实际目标及控件支持 | 
 | 浏览器操作 | 读取和操作授权网页 | 依赖独立浏览器或可控已授权会话 | 
 | 图像与 OCR | 补充不可访问文字 | 依赖截图、语言和尺寸 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | DSH MCP bridge 与 Windows 能力 | 是 | 启动工具及本机后端 | 挂载或操作不可用 | 
 | 隔离目标或受控浏览器 | 按模式 | 避免在惯用账号和窗口操作 | 未验证模式不能混用 | 
 | OCR 语言运行时 | 按观察任务 | 图像转文字 | 缺失时依赖 UIA 或人工 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 准备 | 用户打开无副作用应用 | 实际窗口与名称一致 | 
 | 观察与草稿 | Agent 读取字段并写非敏感值 | 按目标回读，不用入队替代 | 
 | 退出 | 停止并检查原应用状态 | 保留异常并退回手工 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | Windows 和宿主环境 | 验证账号、后端与目标 | 时间和费用未知 | 
 | 持续 | 模型、连接及截图资源 | 复核结果、授权与日志 | 单位任务未测 | 
 | 失败恢复 | 可能保留测试窗口或浏览器 | 核对残留与目标变化 | 已发生动作需要单独处理 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 本机或隔离目标 | 按设置选择桥与目标 | 实际启动兼容性 | 
 | 批量草稿 | 有中断和最终观察状态 | 同任务节时及提交准确率 | 
 | OCR | 受限的多档识别 | 常用字体准确率 |

> **思考**：停止、审批、后台输入和批量完成各有边界。真实字段与业务状态需要独立回查，见 [Q02](#research-q02)、[Q03](#research-q03)、[Q05](#research-q05)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：从同一会话组合观察与操作，并提供低干扰目标、隔离连接和批量边界，见 [Q01](#research-q01)、[Q02](#research-q02)、[Q03](#research-q03)。

将权限宽度、输入确认和最终状态分别暴露，便于在失败时定位到后端、应用控件或观察链路。

<a id="detail-section-5"></a>

### 1.4 主要限制

停止、审批、后台输入和批量完成各有边界。真实字段与业务状态需要独立回查，见 [Q02](#research-q02)、[Q03](#research-q03)、[Q05](#research-q05)。

<a id="detail-section-6"></a>

### 1.5 使用建议

先用专用 Windows 测试目标读取和填写一条非敏感草稿。回读、接管或授权状态不符时停用，并在真实应用手工确认，见 [Q05](#research-q05)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持宿主桥、目标分流、批处理、OCR 与接管检查。未验证任何目标组合的端到端成功率。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、mcp/dsh-plugin.mjs、mcp/policy.mjs、mcp/server.mjs、mcp/takeover.mjs、package.json、scripts/windows-uia.ps1 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核查固定包、桥重启、模式、许可、批量和 OCR 代码，未运行平台、VM 或浏览器扩展。
- 下一步：在隔离目标上核对模式选择、文字回读、停止、末步导航与 OCR 的确定输入。

**分析版本**

- **仓库**：[Yu-tao-Li/dsh-computer-use-win](https://github.com/Yu-tao-Li/dsh-computer-use-win)
- **版本号**：0.6.7（[固定提交 9ceca5d](https://github.com/Yu-tao-Li/dsh-computer-use-win/tree/9ceca5d5414bfaa24b989930dc775aa5d28cb635)）
- **版本日期**：2026-12-02（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

先向用户显示明确目标及可验证结果，再进行低风险操作，与现有路径比较误窗口和失败后的恢复成本，见 [Q05](#research-q05)。

在隔离目标上核对模式选择、文字回读、停止、末步导航与 OCR 的确定输入。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 14 | 8324 | 7433 | 814 | — |
| .mjs | source | 42 | 14744 | 12988 | 1287 | — |
| .md | source | 19 | 4109 | — | — | 148372 |
| .mjs | test | 131 | 19131 | 17482 | 1192 | — |
| .cjs | test | 4 | 2221 | 1976 | 243 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Yu-tao-Li/dsh-computer-use-win/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 34](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=34&color=737b86&logo=github)](https://github.com/Yu-tao-Li/dsh-computer-use-win/issues?q=is%3Aissue+created%3A2026-11-02T02%3A09%3A25.610Z..2026-12-02T02%3A09%3A25.610Z) [![近30天关闭 38](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=38&color=737b86&logo=github)](https://github.com/Yu-tao-Li/dsh-computer-use-win/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T02%3A09%3A25.610Z..2026-12-02T02%3A09%3A25.610Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：何时能可靠地在专用 Windows 测试目标观察和操作，如何正确读取验证、停止和授权状态？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 同一宿主会话怎样观察和操作专用测试桌面或网页？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

宿主加载根包并导入官方 DSH MCP 桥，根据设置启动本机打包 server 或隔离目标转接。设置改变走清退和替换连接，等待旧桥退出以免名称重叠。MCP 服务先检查启用工具、许可与目标，再把浏览器参数导向网页路径，其他目标进桌面路径。相对手工点开多个工具窗口，这使同一 DSH 会话可记录观察与少量操作；长期重复的稳定控件仍可用固定脚本，资金和时间优势没有实测。

#### 证据与依据

**依据 1 · 源码核查**：[mcp/dsh-plugin.mjs:159-191](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/9ceca5d5414bfaa24b989930dc775aa5d28cb635/mcp/dsh-plugin.mjs#L159-L191)

绑定工具模式、本地/隔离转接与 stdio。

<details>
<summary>查看原文（33行）</summary>

```text
export function bridgeConfig(config = {}, runtime = {}) {
  const settings = normalizeSettings(config);
  const isolated = settings.computerUseEnabled && settings.desktopTarget === 'hyperv';
  const entry = fileURLToPath(new URL(isolated ? './hyperv-relay.mjs' : './server.mjs', import.meta.url));
  const toolMode = settings.toolPreset === 'lazy' ? 'lazy' : settings.mode === 'lite' ? 'lite' : 'full';
  return {
    serverName: 'wincu', transport: 'stdio', command: process.execPath, args: [entry],
    env: { ELECTRON_RUN_AS_NODE: '1', WCU_IMAGE_MODE: 'file', WCU_COMPUTER_USE_ENABLED: settings.computerUseEnabled?'1':'0', WCU_BROWSER_ENABLED: settings.browserEnabled?'1':'0', WCU_BROWSER_ATTACH_USER: settings.browserAttachUser?'1':'0', WCU_BROWSER_HEADLESS: settings.browserVisible?'0':'1', WCU_BROWSER_APP: settings.browserApp, ...(settings.browserApp === 'custom' && settings.browserPath ? { WCU_BROWSER_EXE: settings.browserPath } : {}), WCU_BROWSER_SIGNIN: settings.browserSignIn?'1':'0', WCU_TOOL_MODE: toolMode, WCU_ENABLED_TOOLS: JSON.stringify(enabledToolsForSettings(settings)), WCU_SETTINGS_JSON: JSON.stringify(settings),
      ...(runtime.backgroundFile && !isolated ? {WCU_BACKGROUND_FILE:runtime.backgroundFile} : {}),
      ...(process.env.DSH_HOME ? { DSH_HOME: process.env.DSH_HOME } : {}),
      ...(runtime.approvalSecret ? {WCU_APPROVAL_SECRET: runtime.approvalSecret,WCU_APPROVAL_LEDGER:runtime.approvalLedger, WCU_HOST_PID: String(process.pid),WCU_HOST_EXECUTABLE:process.execPath, WCU_HOST_PORTS: (runtime.hostPorts ?? []).join('|'), WCU_HOST_PORT_FILE:runtime.hostPortFile, WCU_USER_TABS_FILE:runtime.userTabsFile} : {}),
      ...(runtime.configFile ? { WCU_CONFIG_FILE: runtime.configFile, WCU_STATE_FILE: runtime.stateFile } : {}),
      ...(!isolated && settings.visualControlsEnabled ? Object.fromEntries(
        ['WCU_VISION_PYTHON','WCU_VISION_MODELS','WCU_VISION_DEVICE'].filter(key=>process.env[key]).map(key=>[key,process.env[key]])
      ) : {}),
      ...(runtime.activityFile ? {WCU_ACTIVITY_FILE:runtime.activityFile}: {}),
      ...(runtime.layoutFile ? {WCU_LAYOUT_FILE:runtime.layoutFile}: {}),
      ...(isolated ? { WCU_VM_BACKEND: settings.vmBackend, ...(settings.vmBackend === 'winrm' ? { WCU_REMOTE_HOST: settings.remoteHost } : settings.vmBackend === 'virtualbox' ? { WCU_VBOX_VM: settings.virtualboxVm } : settings.vmBackend === 'hyperv' ? { WCU_HYPERV_VM: settings.hypervVm } : {}) } : {}),
      ...(runtime.notices ? {WCU_ADAPTER_NOTICES:JSON.stringify(runtime.notices)}: {}),
      // #112: the server accepts the DSH browser extension on this user's pipe.
      // Not in a VM work mode, whose browser runs in the VM, nor beside the
      // Firefox-family lane.
      ...(runtime.browserExtension && settings.browserEnabled && settings.browserExtension && !isolated && settings.browserApp !== 'firefox'
        ? { WCU_BROWSER_EXTENSION_PIPE: runtime.browserExtension.pipe, WCU_BROWSER_EXTENSION_SECRET_FILE: runtime.browserExtension.secretFile,
          ...(runtime.browserExtension.stateFile ? { WCU_BROWSER_EXTENSION_STATE_FILE: runtime.browserExtension.stateFile } : {}),
          ...(runtime.browserExtension.seenFile ? { WCU_BROWSER_EXTENSION_SEEN_FILE: runtime.browserExtension.seenFile } : {}) } : {}) },
    toolCallTimeoutMs: config.toolCallTimeoutMs ?? 90000,
    failOnStartupError: config.failOnStartupError ?? false
  };
}
export async function apply(ctx, config) {
  const bridge = await import('@deepseek-ai/dsh-mcp-client');
  const support = bridgeSupport();
```

</details>

**依据 2 · 源码核查**：[mcp/dsh-plugin.mjs:843-855](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/9ceca5d5414bfaa24b989930dc775aa5d28cb635/mcp/dsh-plugin.mjs#L843-L855)

设置变动重新挂桥并等待卸载。

<details>
<summary>查看原文（13行）</summary>

```text
  async function replaceBridge(options) {
    const previous = connection;
    connection = undefined;
    if (previous) {
      try { await previous.dispose(); } catch (error) { logError(error); }
      // Unloading finishes after dispose() returns, and the bridge's server
      // name is free only then.
      try { await previous.await(); } catch {}
    }
    if (stopped) return;
    connection = ctx.plugin(bridge, options);
    await connection;
  }
```

</details>

**依据 3 · 源码核查**：[mcp/server.mjs:1646-1667](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/9ceca5d5414bfaa24b989930dc775aa5d28cb635/mcp/server.mjs#L1646-L1667)

服务端启用门、参数与浏览器分流。

<details>
<summary>查看原文（22行）</summary>

```text
  if (!allowedTools.has(name) && TOOL_NAMES.includes(shortName)) throw new Error('TOOL_DISABLED_IN_SETTINGS: This tool is disabled by the user in Settings > Computer Use (设置 > 电脑操控 in the Chinese interface).');
  const suppliedApproval = args._wcuApproval;
  if (suppliedApproval !== undefined) {
    const {_wcuApproval, ...plain} = args;
    args = plain;
    if(process.env.WCU_APPROVAL_SECRET&&!process.env.WCU_APPROVAL_LEDGER)throw Error('WCU_APPROVAL_STATE_UNAVAILABLE: host approval registry is missing; no action was executed.');
    if (!consumeGrant(suppliedApproval, name, args, process.env.WCU_APPROVAL_SECRET, usedApprovalGrants,Date.now(),process.env.WCU_APPROVAL_LEDGER)) throw Error('WCU_POLICY_DENIED: invalid, expired or already used approval grant.');
    if (request) request.approvalGrants = collectApprovalRequirements(name, args, process.env);
  }
  assertOperation(name, args, { env: process.env, grants: request?.approvalGrants });
  if (!batchPrevalidated.has(args)) args = validateArguments(scopedInputSchema(definition, shortName, sessionScope), args);
  args = validateTargetArgs(args);
  if (name === 'windows_computer_use_batch') return runBatch(args, request);
  const actionName = name.replace("windows_computer_use_", "");
  const browser = isBrowserCall(args);
  if (args.visualRegion && (browser || args.scope==='desktop' || args.visualRegion[0]>=args.visualRegion[2] || args.visualRegion[1]>=args.visualRegion[3])) {
    throw new Error('INVALID_ARGUMENTS: visualRegion needs a nonempty rectangle in one native window.');
  }
  validateActionArguments(actionName, args);
  if (browser) return runBrowser(actionName === "accessibility_tree" ? "tree" : actionName, args, request);
  if (typeof args.elementId === 'string' && args.elementId.startsWith('visual-')) {
    if (!visualControls) throw new Error('WCU_VISUAL_STALE: local visual controls are disabled.');
```

</details>

#### 缺口

- 目标宿主与设备上的实际挂载未验收
  **影响**：不能写成支持每种桌面和浏览器组合
  **进一步探讨**：用可丢弃工作区检查服务实际工具表和一次无副作用观察

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 后台输入、真实输入和接管停止怎么区分？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

当前版本区分用户桌面低干扰、前台以及隔离目标。用户桌面上某些操作先尝试后台，只有声明需要真实输入且请求未取消才改走前台，低干扰时可在特定真实输入前等待合适时机。隐藏桌面仅接收窗口消息和 UI Automation 等动作，对需要真实输入的动作报边界，不直接退回用户前台。后台文字入队不证明接收；只能读回的控件才有复核，其他给未验证。WSL 下还有 Windows 路径、环境和互操作前提。停止影响后续动作，已送达应用的改变仍需检查。

#### 证据与依据

**依据 1 · 源码核查**：[mcp/server.mjs:1394-1428](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/9ceca5d5414bfaa24b989930dc775aa5d28cb635/mcp/server.mjs#L1394-L1428)

背景目标拒绝实际前台输入，用户桌面可选择前台回退。

<details>
<summary>查看原文（35行）</summary>

```text
// One that needs the real pointer or keyboard says so before sending any
// (WCU_NEEDS_INPUT) and runs again with both.
// A window on a hidden desktop takes UI Automation and window messages only:
// Windows delivers real pointer and keyboard input to the desktop on screen.
const HIDDEN_LIMIT = backgroundDesktop
  ? 'WCU_BACKGROUND_DESKTOP_LIMIT: This desktop takes UI Automation and window-message actions only. Real pointer and keyboard input and full-screen capture need the user\'s desktop.'
  : 'WCU_BACKGROUND_DESKTOP_LIMIT: This window is on DSH\'s hidden desktop, which takes UI Automation and window-message actions only (element ids, set_value, invoke, type_text, dispatch:"background", window screenshots). Real pointer and keyboard input and full-screen capture cannot reach it; for those, close the app and launch it again with desktop:"current".';
async function runBackend(action, args = {}, timeoutMs = 30000, request) { return runBackendOn(undefined, action, args, timeoutMs, request); }
// runBackend with the desktop chosen by the caller (else by deskFor).
async function runBackendOn(desk, action, args = {}, timeoutMs = 30000, request) {
  desk ??= await deskFor(action, args);
  if (desk === 'background' && !hasWindowTarget(args) && !HIDDEN_FREE.has(action) && action !== 'launch_app' && followsHidden()) args = { ...args, nativeWindowHandle: lastWindow.handle };
  if (desk === 'current' && !backgroundDesktop) args = modeArgs(action, args, workMode());
  const quiet = action === 'test_case_application' || isQuietCall(action, args);
  if (backgroundDesktop || desk === 'background') {
    if (args.activate || args.scope === 'desktop' || (!quiet && !['launch_app','close_window','move_window'].includes(action))) throw new Error(HIDDEN_LIMIT);
    if (['tree','find','snapshot','screenshot','ocr','element_info','wait_for','close_window','move_window'].includes(action) && !hasWindowTarget(args)) {
      throw new Error('WCU_BACKGROUND_DESKTOP_TARGET_REQUIRED: list_windows can find a window on this desktop. Pass its nativeWindowHandle.');
    }
    const backgroundArgs = action==='ocr' ? { ...args, resolveControl:false } : args;
    try {
      const result = await runBackendOnce(action, { ...backgroundArgs, _wcuQuiet: true }, timeoutMs, request, true, desk);
      if (!backgroundDesktop && args.nativeWindowHandle != null) rememberWindow('background', args.nativeWindowHandle);
      return result;
    } catch (error) {
      if (!/^WCU_NEEDS_INPUT\b/.test(error.message)) throw error;
      throw new Error(HIDDEN_LIMIT);
    }
  }
  if (hasWindowTarget(args) && !HIDDEN_FREE.has(action)) rememberWindow('current', args.nativeWindowHandle);
  const mayUpgrade = BACKGROUND_FIRST.has(action) || (action === 'click' && (args.dispatch ?? 'auto') === 'auto' && args.elementId != null);
  if (quiet && mayUpgrade) {
    try { return await runBackendOnce(action, { ...args, _wcuQuiet: true }, timeoutMs, request, true); }
    catch (error) { if (!/^WCU_NEEDS_INPUT\b/.test(error.message) || request?.cancelled) throw error; }
    return runBackendOnce(action, args, timeoutMs, request, false);
```

</details>

**依据 2 · 源码核查**：[mcp/server.mjs:1433-1449](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/9ceca5d5414bfaa24b989930dc775aa5d28cb635/mcp/server.mjs#L1433-L1449)

低干扰真实输入等待、接管和捕捉状态。

<details>
<summary>查看原文（17行）</summary>

```text
async function runBackendOnce(action, args, timeoutMs, request, quiet, desk = 'current') {
  const changesDesktop = action!=='health';
  const lowDisruption = desk === 'current' && !backgroundDesktop && workMode() === 'quiet';
  if (request) request.requiresInput = !quiet;
  let acquired = false, capturing = false, waitedForUser = 0;
  // Reserve preparation in arrival order. Otherwise awaiting the native
  // indicator can let a later observation reach the backend before its input.
  const prepared = takeoverSetup.then(async () => {
    if (request?.cancelled) throw new Error(request.stoppedByUser ? STOPPED : 'COMPUTER_USE_CANCELLED');
    if (!quiet && lowDisruption && BORROW_ACTIONS.has(action)) waitedForUser = await waitForSafeMoment(request, args);
    if (changesDesktop) { await takeover.begin({ quiet }); acquired = true; }
    if(takeover.child && (['screenshot','ocr'].includes(action) || (action==='snapshot' && args.includeScreenshot!==false) || (action==='wait_for' && args.condition==='text'))) {
      try { await takeover.command('capture_begin');capturing=true; }
      catch (error) { takeover.presentationError(error); }
    }
  });
  takeoverSetup = prepared.catch(() => {});
```

</details>

**依据 3 · 源码核查**：[scripts/windows-uia.ps1:4728-4744](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/9ceca5d5414bfaa24b989930dc775aa5d28cb635/scripts/windows-uia.ps1#L4728-L4744)

选中控件后台送字，确认或未知各自回报。

<details>
<summary>查看原文（17行）</summary>

```text
      # Background path: post WM_CHAR to the control with the keyboard focus
      # in the target window — no clipboard, no foreground, no system input
      # queue.
      if ($method -eq "background") {
        if (-not (Has-WindowTarget $inputObject)) {
          throw "method:'background' requires a window target (windowTitle / processId / nativeWindowHandle)."
        }
        $hwnd = Resolve-TargetHwnd $inputObject
        if (-not ($hwnd -and $hwnd -ne 0)) { throw "No window handle found for the target." }
        $focus = Get-BackgroundKeyTarget $hwnd
        $before = Get-EditTextLength $focus
        $ok = Post-BackgroundText -Hwnd $focus -Text $text
        if (-not $ok) { throw "background_unavailable: some WM_CHAR messages were refused. Retry with method:'clipboard'." }
        $typed = Test-BackgroundTyped $focus $before $text
        $result = [ordered]@{ ok = $true; action = "type_text"; length = $text.Length; method = "postmessage-wmchar"; verified = ($typed -eq $true) }
        if ($null -eq $typed) { $result["note"] = "Background text queued to the focused control, delivery unverified; controls that reject WM_CHAR (some custom UIs) need method:'clipboard'." }
        elseif (-not $typed) { $result["note"] = "The focused field did not take the text within a second: it may reject WM_CHAR or limit its length. Check the field, or use method:'clipboard'." }
```

</details>

**依据 4 · 源码核查**：[mcp/takeover.mjs:43-64](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/9ceca5d5414bfaa24b989930dc775aa5d28cb635/mcp/takeover.mjs#L43-L64)

WSL 环境和路径桥接。

<details>
<summary>查看原文（22行）</summary>

```text
export const IN_WSL = process.platform === 'linux' && (!!process.env.WSL_DISTRO_NAME || !!process.env.WSL_INTEROP || /microsoft/i.test(readText('/proc/sys/kernel/osrelease')));
const wslpath = (flag, file) => execFileSync('wslpath', [flag, file], { encoding: 'utf8', timeout: 5000, stdio: ['ignore', 'pipe', 'ignore'], windowsHide: true }).trim();
export function windowsPath(file, { wsl = IN_WSL, distro = process.env.WSL_DISTRO_NAME, convert = wslpath } = {}) {
  if (!wsl || typeof file !== 'string' || !file.startsWith('/')) return file;
  try { const converted = convert('-w', file); if (converted) return converted; } catch { }
  const drive = /^\/mnt\/([a-z])(?=\/|$)(.*)$/i.exec(file);
  if (drive) return `${drive[1].toUpperCase()}:${(drive[2] || '/').replaceAll('/', '\\')}`;
  return distro ? `\\\\wsl.localhost\\${distro}${file.replaceAll('/', '\\')}` : file;
}
export function linuxPath(file, { wsl = IN_WSL, convert = wslpath } = {}) {
  if (!wsl || typeof file !== 'string' || !/^[A-Za-z]:[\\/]/.test(file)) return file;
  try { const converted = convert('-u', file); if (converted) return converted; } catch { }
  return `/mnt/${file[0].toLowerCase()}${file.slice(2).replaceAll('\\', '/')}`;
}
// The variables named here reach Windows processes as they are (/w: only
// when WSL starts a Windows process; /u would mean the other way round).
export function windowsEnv(env, names, { wsl = IN_WSL } = {}) {
  if (!wsl) return env;
  const shared = String(env.WSLENV ?? '').split(':').filter(Boolean);
  const listed = new Set(shared.map(item => item.split('/')[0]));
  for (const name of names) if (!listed.has(name)) shared.push(name + '/w');
  return { ...env, WSLENV: shared.join(':') };
```

</details>

#### 缺口

- 真实前台、后台控件和 WSL 的行为没有对照
  **影响**：可能因控件或环境回读失败
  **进一步探讨**：用空测试字段核对文本、实际聚焦和停止后的状态

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 为什么批量完成数不代表任务达到目标？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

批量在唯一目标匹配后固定窗口句柄和进程，检查一组调用的许可与可用工具。每步重新调用统一工具路径并检查停止、截止和未确认。中途出现导航、弹窗、新窗口或关闭就停止，若是最后一步则作为结果补充，控制流可以算完成。目标关闭、时间预算不足、请求取消或无可用观察工具时，最后的观察可能未做。批量推进适合可计划的短步骤，报告完成数及 ok 只说明批量执行状态。

#### 证据与依据

**依据 1 · 源码核查**：[mcp/server.mjs:2120-2143](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/9ceca5d5414bfaa24b989930dc775aa5d28cb635/mcp/server.mjs#L2120-L2143)

唯一窗口和进程绑定、逐步重走 scope。

<details>
<summary>查看原文（24行）</summary>

```text
    }
    // Once resolved the target is pinned to its HWND, so no match means it closed.
    if (nativeHandle && matches.length === 0) return { closed: true };
    if (matches.length !== 1) throw new Error('BATCH_TARGET_UNAVAILABLE: target is missing or ambiguous; specify its nativeWindowHandle.');
    const found = matches[0]; nativeHandle ??= String(found.nativeWindowHandle); nativePid ??= found.processId;
    if (found.processId !== nativePid) throw new Error('BATCH_TARGET_CHANGED: target process changed.');
    // The target may itself be a dialog; only another dialog of its process blocks it.
    return { className:found.className, title: withoutUnsavedMark(found.name ?? found.title), windows: windows.map(window => String(window.nativeWindowHandle)).sort(), dialog: windows.some(window => window.className === '#32770' && window.processId === nativePid && String(window.nativeWindowHandle) !== nativeHandle) };
  };
  try {
    await takeover.begin({ quiet: true }); lease = true;
    before = await state();
    if (before.dialog) stopReason = 'dialog';
    if (testCase && !before.dialog && !before.closed) {
      if (!target.browserTab) {
        const identity = await runBackendOn(targetDesk,'test_case_application',{nativeWindowHandle:Number(nativeHandle),processId:nativePid},10000,request);
        before.application = identity.application;
      }
      const call=async (action,params)=>{
        if(request.cancelled || userStopped()) throw Error('COMPUTER_USE_CANCELLED');
        const schema=scopedInputSchema(toolByName.get(prefix+action),action,request.sessionScope);
        const pinned=target.browserTab?{browserTab:target.browserTab}:{nativeWindowHandle:Number(nativeHandle)};
        const input={...pinned,...params};
        for (const key of Object.keys(input)) if(!Object.hasOwn(schema.properties,key)) delete input[key];
```

</details>

**依据 2 · 源码核查**：[mcp/server.mjs:2154-2187](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/9ceca5d5414bfaa24b989930dc775aa5d28cb635/mcp/server.mjs#L2154-L2187)

每步取消、验证与导航终态分流。

<details>
<summary>查看原文（34行）</summary>

```text
    for (const [index,step] of plan.entries()) {
      if (stopReason !== 'completed') break;
      if (request.cancelled || userStopped()) { stopReason = 'cancelled'; break; }
      if (Date.now() >= Math.min(deadline, batchDeadline)) { stopReason = 'deadline'; break; }
      // Native actions stay pinned to the originally resolved HWND.
      if (!target.browserTab && step.action !== 'wait') step.args.nativeWindowHandle = Number(nativeHandle);
      let result;
      try { result = await callTool(step.name, step.args, request); }
      catch (error) { steps.push({ index: index + 1, action: step.action, ok: false, error: error.message }); stopReason = request.cancelled ? 'cancelled' : 'error'; break; }
      const data = textData(result);
      const summary = { index: index + 1, action: step.action, ok: result.isError !== true, verification: data?.verification ?? 'sent' };
      for (const key of ['dialog','openedTabs','fileChooser','stillLoading','tabClosed','warning']) if (data?.[key] !== undefined) summary[key] = data[key];
      if (result.isError) { summary.error = result.content?.[0]?.text; stopReason = 'error'; }
      steps.push(summary);
      if (result.isError) break;
      if (request.cancelled || userStopped()) { stopReason = 'cancelled'; break; }
      if (data?.verification === 'unconfirmed' || data?.verified === false) { stopReason = 'unconfirmed'; break; }
      // What the action changed. Before another action this stops the plan; a
      // change caused by the last action (a submit that navigates, a confirm
      // dialog, a closed window) completes the plan and is reported with it.
      let change;
      if (data?.dialog || data?.fileChooser) change = 'dialog';
      else if (data?.openedTabs?.length) change = 'newWindow';
      else if (data?.tabClosed) change = 'targetClosed';
      else {
        const after = await state();
        if (after.closed) change = 'targetClosed';
        else if (after.dialog) change = 'dialog';
        else if (after.windows.some(id => !before.windows.includes(id))) change = 'newWindow';
        else if (after.url !== before.url || after.document !== before.document || after.load !== before.load || after.title !== before.title || data?.stillLoading) change = 'navigation';
        if (!after.closed) before = after;
      }
      if (change) { if (index === plan.length - 1) afterLastStep = change; else stopReason = change; break; }
    }
```

</details>

**依据 3 · 源码核查**：[mcp/server.mjs:2191-2208](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/9ceca5d5414bfaa24b989930dc775aa5d28cb635/mcp/server.mjs#L2191-L2208)

最终观察预算、缺结果与报告形态。

<details>
<summary>查看原文（18行）</summary>

```text
    if(testCase) return caseResponse(caseResult??{ok:false,reason:message??(before?.closed?'targetClosed':stopReason)});
    const closed = stopReason === 'targetClosed' || afterLastStep === 'targetClosed';
    if (closed) content.push({ type: 'text', text: 'Final observation skipped: the target closed.' });
    else if (batchDeadline - Date.now() < 8000) content.push({ type: 'text', text: 'Final observation skipped: batch wall-clock budget reached.' });
    else if (before && !request.cancelled && !userStopped()) {
      const observer = allowedTools.has(prefix + 'accessibility_tree') ? 'accessibility_tree' : allowedTools.has(prefix + 'screenshot') ? 'screenshot' : null;
      if (observer) {
        const previousDeadline = request.deadlineMs;
        request.deadlineMs = batchDeadline;
        try {
          const final = await callTool(prefix + observer, target.browserTab ? { browserTab: target.browserTab } : { ...target, nativeWindowHandle: Number(nativeHandle), activate: false }, request);
          content.push({ type: 'text', text: 'Final observation:' }, ...final.content);
        } catch (error) { content.push({ type: 'text', text: 'Final observation unavailable: ' + error.message }); }
        finally { request.deadlineMs = previousDeadline; }
      }
    }
    const result = { content: [{ type: 'text', text: safeJson({ ok: stopReason === 'completed', action: 'batch', planned: plan.length, completed: steps.filter(step => step.ok).length, stopReason, ...(afterLastStep ? { afterLastStep } : {}), steps, ...(message ? { message } : {}) }) }, ...content], ...(stopReason !== 'completed' ? { isError: true } : {}) };
    request.batchResult = true;
```

</details>

#### 缺口

- 真实应用对话框、导航和不可逆状态未运行
  **影响**：不能用批量 ok 作为业务完成回执
  **进一步探讨**：用无敏感测试页面确认中途及末步变化并读回应用状态

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · OCR 小字放大改变了什么？

**研究主题**：功能与机制、效果与总成本、工程质量与复用

#### 完整回答

Windows 内置 OCR 在获得小字后尝试把中值高度推向 36 像素，最高三倍并服从引擎尺寸和像素预算；读取坐标和工具回报仍说明比例。中文和日文文本采用基于符号及拉丁词边界的拼接；韩文仍走通用空格规则。作者对特定小字样本的误差改进不能外推，复杂背景和语言包影响结果，额外一次解码有资源负担。应用可提供可访问树时优先读取原节点，OCR 更适合辅助观察。

#### 证据与依据

**依据 1 · 源码核查**：[scripts/windows-uia.ps1:2495-2513](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/9ceca5d5414bfaa24b989930dc775aa5d28cb635/scripts/windows-uia.ps1#L2495-L2513)

缩放比例、像素和尺寸限制。

<details>
<summary>查看原文（19行）</summary>

```text
  // Windows OCR misreads small text (#75). As in Text-Grab, a first pass
  // measures the words; when the median word is under 30 px tall the image is
  // read again enlarged toward 36 px, at most 3x and within the engine's
  // maximum image size and a 36-megapixel budget. On rendered 9-20 px UI text
  // this halved the character error rate; enlarging 4x did worse than 3x.
  public const double TargetWordHeight = 36, MaxUpscale = 3, PixelBudget = 36e6;
  public static double Fit(int width, int height, double maxDimension) {
    return Math.Min(maxDimension / Math.Max(width, height), Math.Sqrt(PixelBudget / ((double)width * height)));
  }
  public static double ReadScale(double[] wordHeights, int width, int height, double maxDimension) {
    double scale = MaxUpscale;
    if (wordHeights.Length > 0) {
      var sorted = (double[])wordHeights.Clone();
      Array.Sort(sorted);
      double median = sorted[sorted.Length / 2];
      if (median > 0) scale = Math.Min(MaxUpscale, TargetWordHeight / median);
    }
    return Math.Min(scale, Fit(width, height, maxDimension));
  }
```

</details>

**依据 2 · 源码核查**：[scripts/windows-uia.ps1:2515-2531](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/9ceca5d5414bfaa24b989930dc775aa5d28cb635/scripts/windows-uia.ps1#L2515-L2531)

部分语言的文本拼接规则。

<details>
<summary>查看原文（17行）</summary>

```text
  // Chinese and Japanese lines come back with a space between characters.
  // Their words are joined the way PowerToys Text Extractor does it
  // (OcrTextFormatter): a space only next to a word holding Latin letters or
  // digits, never after opening or before closing punctuation.
  public static bool UsesSpaces(string languageTag) {
    return !(languageTag.StartsWith("zh", StringComparison.OrdinalIgnoreCase) || languageTag.StartsWith("ja", StringComparison.OrdinalIgnoreCase));
  }
  private static bool Punctuation(UnicodeCategory c) {
    return c == UnicodeCategory.ConnectorPunctuation || c == UnicodeCategory.DashPunctuation || c == UnicodeCategory.OpenPunctuation || c == UnicodeCategory.ClosePunctuation
      || c == UnicodeCategory.InitialQuotePunctuation || c == UnicodeCategory.FinalQuotePunctuation || c == UnicodeCategory.OtherPunctuation;
  }
  private static bool TightPunctuation(int point) {
    switch (point) {
      case 0x3001: case 0x3002: case 0x30FB: case 0xFF01: case 0xFF05: case 0xFF0C: case 0xFF0E:
      case 0xFF1A: case 0xFF1B: case 0xFF1F: case 0xFF61: case 0xFF64: case 0xFF65: return true;
    }
    return false;
```

</details>

**依据 3 · 源码核查**：[scripts/windows-uia.ps1:2597-2615](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/9ceca5d5414bfaa24b989930dc775aa5d28cb635/scripts/windows-uia.ps1#L2597-L2615)

低高度时再识别的调用点。

<details>
<summary>查看原文（19行）</summary>

```text
        BitmapDecoder decoder = WaitOp(BitmapDecoder.CreateAsync(stream));
        int width = (int)decoder.PixelWidth, height = (int)decoder.PixelHeight;
        double maxDimension = OcrEngine.MaxImageDimension;
        double scale = Math.Min(1, Fit(width, height, maxDimension));
        OcrResult result;
        using (var bitmap = Decode(decoder, width, height, scale)) result = WaitOp(engine.RecognizeAsync(bitmap));
        var heights = new List<double>();
        foreach (OcrLine line in result.Lines)
          foreach (OcrWord word in line.Words)
            if (word.BoundingRect.Height > 0) heights.Add(word.BoundingRect.Height / scale);
        double larger = ReadScale(heights.ToArray(), width, height, maxDimension);
        if (larger > scale * 1.2) {
          scale = larger;
          using (var bitmap = Decode(decoder, width, height, scale)) result = WaitOp(engine.RecognizeAsync(bitmap));
        }
        string tag = engine.RecognizerLanguage.LanguageTag;
        bool spaced = UsesSpaces(tag);
        var sb = new StringBuilder();
        sb.Append("LANG\t").AppendLine(tag);
```

</details>

**依据 4 · 源码核查**：[scripts/windows-uia.ps1:5198-5207](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/9ceca5d5414bfaa24b989930dc775aa5d28cb635/scripts/windows-uia.ps1#L5198-L5207)

结果含语言和缩放供复核。

<details>
<summary>查看原文（10行）</summary>

```text
        source = if ($winEl -ne $null) { "window" } else { "desktop" }
      }
      $result['coordinateSpace'] = 'screen'
      $result['imageScale'] = $scale
      # The recognizer that read the text, and how much the capture was
      # enlarged for it (1 = read at capture size).
      $result['language'] = $ocr.language
      $result['ocrScale'] = $ocr.readScale
      if ($region) { $result['windowObservation'] = $script:WindowCache[[string]$winEl.nativeWindowHandle] }
      $result['captureMethod'] = $shot.method
```

</details>

#### 缺口

- 不同字体、语言与截图流的准确率及延迟未知
  **影响**：不能把作者个案视为运行性能
  **进一步探讨**：用固定阅读资料比较 UIA、原尺寸和两遍结果

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 怎样安全试用并判断引入接管和审批的成本？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、效果与总成本、采用判断、新假设与验证

#### 完整回答

首轮只在无敏感数据的专用账号、一次性目标或隔离桌面做读取和写草稿。服务器检查选用工具和操作许可，部分敏感动作涉及短时且绑定动作参数的授权；不用从审批成功推导所有工具都受同一外层权限覆盖。浏览器、真前台动作和本地文件的风险不同，拒绝或回读不确定时先停。可比较有明确目标确认再执行与默认路径，分别验收窗口身份、草稿内容、停止后残留及时间，若仍错窗或成本未改善就继续手工。依赖 Windows、宿主桥、可控浏览器或目标 VM，实际资源、用量和恢复时间未知。

#### 证据与依据

**依据 1 · 源码核查**：[mcp/server.mjs:1646-1658](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/9ceca5d5414bfaa24b989930dc775aa5d28cb635/mcp/server.mjs#L1646-L1658)

启用工具和服务端实际审批检查。

<details>
<summary>查看原文（13行）</summary>

```text
  if (!allowedTools.has(name) && TOOL_NAMES.includes(shortName)) throw new Error('TOOL_DISABLED_IN_SETTINGS: This tool is disabled by the user in Settings > Computer Use (设置 > 电脑操控 in the Chinese interface).');
  const suppliedApproval = args._wcuApproval;
  if (suppliedApproval !== undefined) {
    const {_wcuApproval, ...plain} = args;
    args = plain;
    if(process.env.WCU_APPROVAL_SECRET&&!process.env.WCU_APPROVAL_LEDGER)throw Error('WCU_APPROVAL_STATE_UNAVAILABLE: host approval registry is missing; no action was executed.');
    if (!consumeGrant(suppliedApproval, name, args, process.env.WCU_APPROVAL_SECRET, usedApprovalGrants,Date.now(),process.env.WCU_APPROVAL_LEDGER)) throw Error('WCU_POLICY_DENIED: invalid, expired or already used approval grant.');
    if (request) request.approvalGrants = collectApprovalRequirements(name, args, process.env);
  }
  assertOperation(name, args, { env: process.env, grants: request?.approvalGrants });
  if (!batchPrevalidated.has(args)) args = validateArguments(scopedInputSchema(definition, shortName, sessionScope), args);
  args = validateTargetArgs(args);
  if (name === 'windows_computer_use_batch') return runBatch(args, request);
```

</details>

**依据 2 · 源码核查**：[mcp/policy.mjs:495-510](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/9ceca5d5414bfaa24b989930dc775aa5d28cb635/mcp/policy.mjs#L495-L510)

时效、参数完整性和重复使用守卫。

<details>
<summary>查看原文（16行）</summary>

```text
export function consumeGrant(token, name, args, secret, used, now = Date.now(), registryFile) {
  if (!secret || typeof token !== 'string') return false;
  try {
    const [payload, signature, extra] = token.split('.');
    if (extra !== undefined || !payload || !signature) return false;
    const want = createHmac('sha256', secret).update(payload).digest();
    const got = Buffer.from(signature, 'base64url');
    if (got.length !== want.length || !timingSafeEqual(want, got)) return false;
    const body = JSON.parse(Buffer.from(payload, 'base64url'));
    if (!Number.isFinite(body.expires) || typeof body.nonce !== 'string' || !body.nonce || body.expires < now || body.expires > now + 125000 || body.name !== short(name)) return false;
    for (const [nonce, expires] of used) if (expires < now) used.delete(nonce);
    if (used.has(body.nonce) || stable(body.args) !== stable(args)) return false;
    if (registryFile && !reserveNonce(registryFile, body.nonce, body.expires, now)) return false;
    used.set(body.nonce, body.expires);
    return true;
  } catch (error) { if (error.code === 'WCU_APPROVAL_STATE_UNAVAILABLE') throw error; return false; }
```

</details>

**依据 3 · 源码核查**：[mcp/server.mjs:2191-2208](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/9ceca5d5414bfaa24b989930dc775aa5d28cb635/mcp/server.mjs#L2191-L2208)

最终观察会被预算或目标状态限制。

<details>
<summary>查看原文（18行）</summary>

```text
    if(testCase) return caseResponse(caseResult??{ok:false,reason:message??(before?.closed?'targetClosed':stopReason)});
    const closed = stopReason === 'targetClosed' || afterLastStep === 'targetClosed';
    if (closed) content.push({ type: 'text', text: 'Final observation skipped: the target closed.' });
    else if (batchDeadline - Date.now() < 8000) content.push({ type: 'text', text: 'Final observation skipped: batch wall-clock budget reached.' });
    else if (before && !request.cancelled && !userStopped()) {
      const observer = allowedTools.has(prefix + 'accessibility_tree') ? 'accessibility_tree' : allowedTools.has(prefix + 'screenshot') ? 'screenshot' : null;
      if (observer) {
        const previousDeadline = request.deadlineMs;
        request.deadlineMs = batchDeadline;
        try {
          const final = await callTool(prefix + observer, target.browserTab ? { browserTab: target.browserTab } : { ...target, nativeWindowHandle: Number(nativeHandle), activate: false }, request);
          content.push({ type: 'text', text: 'Final observation:' }, ...final.content);
        } catch (error) { content.push({ type: 'text', text: 'Final observation unavailable: ' + error.message }); }
        finally { request.deadlineMs = previousDeadline; }
      }
    }
    const result = { content: [{ type: 'text', text: safeJson({ ok: stopReason === 'completed', action: 'batch', planned: plan.length, completed: steps.filter(step => step.ok).length, stopReason, ...(afterLastStep ? { afterLastStep } : {}), steps, ...(message ? { message } : {}) }) }, ...content], ...(stopReason !== 'completed' ? { isError: true } : {}) };
    request.batchResult = true;
```

</details>

#### 缺口

- 真实 Windows 设备、VM 和宿主权限联动未实测
  **影响**：不宜扩大到敏感窗口、真实提交或已登录资料
  **进一步探讨**：手工和插件对照空白内置应用读写草稿，逐次保存验证证据

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
