# DSH Computer Use Win

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[a89fbed](https://github.com/Yu-tao-Li/dsh-computer-use-win/tree/a89fbed7be60b92a6ee596be89bdacaf99fb7bc1)

<!-- BEGIN META -->
[![GitHub ★ 1,078](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C078&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Yu-tao-Li/dsh-computer-use-win) [![npm 30d 45,460](https://img.shields.io/static/v1?label=npm+30d&message=45%2C460&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-computer-use-win) [![最新发布 2026-12-02](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-02&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-computer-use-win)
<!-- END META -->

> **功能**：为 DeepSeek Harness 提供 Windows 桌面和浏览器的观察、输入、截图与 OCR 支持。

> **亮点**：统一观察和有限操作的接线，能在同一会话管理不同本机测试目标。懒启动和局部视觉比对降低重复等待或观察的潜在负担。[Q01](#research-q01) [Q03](#research-q03)

> **主要限制**：无具体去向时可能使用已连接个人浏览器。发出动作、接管取消和实际业务交付不能合并判断，尤其在后台窗口及批量操作中。[Q01](#research-q01) [Q02](#research-q02) [Q04](#research-q04)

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
  - [Q01 · 设置场景如何真正进入目标桌面或浏览器？](#detail-section-11)
  - [Q02 · 停止与后台输入回执何时能用于验收？](#detail-section-12)
  - [Q03 · 视觉目标与 OCR 哪些动静态情况下可复用？](#detail-section-13)
  - [Q04 · 批量状态能否说明实际任务成功？](#detail-section-14)
  - [Q05 · 什么受控任务值得试，如何验证增量？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要在 Windows 做重复界面验证的 DSH 用户，想从对话观察测试窗、操作可明确定位的控件，再回读实际结果。

人工查看 Windows 应用或浏览器并输入，对关键控件与保存结果分别确认。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 桌面与浏览器观察 | 读取窗口、快照和控件 | 必须核对目标环境与访问范围 |
| 输入和动作 | 在授权目标处理合成任务 | 独立回读实际结果 |
| 批量和停止 | 标记步骤、取消轮次 | 不会替外部程序回滚相关动作 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH 与 Windows 工具进程 | 必需 | 挂载观察和操作工具 | 入口或审批不完整 |
| 可单独控制的浏览器或 VM | 隔离试用所需 | 避免涉及个人登录及桌面数据 | 暂停试用，退回手动 |
| 授权目标及可回读结果 | 输入操作所需 | 限制行为并验收实际影响 | 不继续发操作 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 确认目标 | 确认专用测试环境和活动窗 | 工具列出对应目标 |
| 观察及写入 | 读取一处可核对控件并输入合成值 | 查看实际回读，出现异常即停 |
| 收尾 | 确认终态、文件和取消状态 | 不用计划完成代替业务完成 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 平台、浏览器、可选 VM 资源 | 配目标、版本、权限 | 初次时间未知 |
| 持续 | 模型和 OCR、截图、浏览器运行 | 复查打开的目标、状态、审批 | 金额和使用频次未测 |
| 失败 | 额外观察、退出和恢复资源 | 检查未确认请求及真实状态 | 退出不回滚已执行动作 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 统一会话观察 | 工具分流和窗口状态 | 实际完整任务节时 |
| 视觉续用 | 受限局部像素比对 | 误识别与误操作率 |
| 退出 | 轮次停止请求与批量终态 | 目标应用内实际停止 |

> **思考**：无具体去向时可能使用已连接个人浏览器。发出动作、接管取消和实际业务交付不能合并判断，尤其在后台窗口及批量操作中。[Q01](#research-q01) [Q02](#research-q02) [Q04](#research-q04)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：统一观察和有限操作的接线，能在同一会话管理不同本机测试目标。懒启动和局部视觉比对降低重复等待或观察的潜在负担。[Q01](#research-q01) [Q03](#research-q03)

运行请求、工具回执和实际外部结果各需具备证据。视觉区域检查、停止归属及闲时回收给出可独立验证的边界。

<a id="detail-section-5"></a>

### 1.4 主要限制

无具体去向时可能使用已连接个人浏览器。发出动作、接管取消和实际业务交付不能合并判断，尤其在后台窗口及批量操作中。[Q01](#research-q01) [Q02](#research-q02) [Q04](#research-q04)

<a id="detail-section-6"></a>

### 1.5 使用建议

在专用合成目标里验证一次观察、输入和回读。若尝试取消，分别查宿主轮次、应用状态和文件结果，再决定退出或继续。[Q05](#research-q05)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码确认桌面与浏览器分流、局部视觉守卫、批处理及停止边界。实际端到端效果、资源节省和待验证设计未实测。

- 已检查：作者 README、包清单、源码路径 mcp/activity.mjs、mcp/browser.mjs、mcp/dsh-plugin.mjs、mcp/hyperv-relay.mjs、mcp/server.mjs、mcp/visual-controls.mjs、scripts/windows-uia.ps1 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码检查宿主桥、浏览器默认目标、独立进程、状态和视觉识别。未执行 Windows、浏览器、VM 或应用。
- 下一步：在隔离目标验证首次连接、实际输入和读回、取消、OCR 小字与局部图像变化，不触达真实账户与文档。

**分析版本**

- **仓库**：[Yu-tao-Li/dsh-computer-use-win](https://github.com/Yu-tao-Li/dsh-computer-use-win)
- **版本号**：0.6.8（[固定提交 a89fbed](https://github.com/Yu-tao-Li/dsh-computer-use-win/tree/a89fbed7be60b92a6ee596be89bdacaf99fb7bc1)）
- **版本日期**：2026-12-08（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

若将本机目标标识、观察证据、回读和停止确认一起呈现，可降低错目标与盲重试。合成任务应对照人工流程验证。[Q05](#research-q05)

在隔离目标验证首次连接、实际输入和读回、取消、OCR 小字与局部图像变化，不触达真实账户与文档。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 14 | 9024 | 8079 | 870 | — |
| .mjs | source | 43 | 15266 | 13420 | 1367 | — |
| .md | source | 19 | 4152 | — | — | 149566 |
| .mjs | test | 133 | 20115 | 18366 | 1281 | — |
| .cjs | test | 4 | 2480 | 2228 | 252 | — |

</details>

**活跃度**

[![Issue 未关闭 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=3&color=737b86&logo=github)](https://github.com/Yu-tao-Li/dsh-computer-use-win/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 32](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=32&color=737b86&logo=github)](https://github.com/Yu-tao-Li/dsh-computer-use-win/issues?q=is%3Aissue+created%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z) [![近30天关闭 31](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=31&color=737b86&logo=github)](https://github.com/Yu-tao-Li/dsh-computer-use-win/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z)



统计日期：2026-12-08。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在隔离的 Windows 任务中，插件能否交付可回查的观察、输入与收尾？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 设置场景如何真正进入目标桌面或浏览器？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

在 Windows 上重复执行受控桌面验证或测试网页的人，可以在同一 DSH 会话中观察、发出局部操作并读回。宿主挂载 MCP 客户端，按设置选择本机服务或独立桌面 relay。隔离路径的初始化和工具清单可由本地 relay 返回，实际工具调用到达时才开启对应工作进程并转发。当前桌面 worker 无待处理任务时可定时回收，MCP 本身仍可用。因此工具能列出不证明 VM 已打开或完成连接。

浏览器有个人浏览器与 DSH 专用浏览器两条路径。未指定去向时优先当前可用且已连接的个人浏览器，无法选中时采用专用环境；已经安装扩展不等于连通。首次试用不应把已有登录态一起纳入范围，明确选独立测试浏览器或 VM。相比人工分别开多个窗口，增量是统一观察和有限输入，但目标隔离需依赖实际配置。

#### 证据与依据

**依据 1 · 源码核查**：[mcp/dsh-plugin.mjs:159-165](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/a89fbed7be60b92a6ee596be89bdacaf99fb7bc1/mcp/dsh-plugin.mjs#L159-L165)

宿主按本机或隔离设置选择 MCP 入口。

```text
export function bridgeConfig(config = {}, runtime = {}) {
  const settings = normalizeSettings(config);
  const isolated = settings.computerUseEnabled && settings.desktopTarget === 'hyperv';
  const entry = fileURLToPath(new URL(isolated ? './hyperv-relay.mjs' : './server.mjs', import.meta.url));
  const toolMode = settings.toolPreset === 'lazy' ? 'lazy' : settings.mode === 'lite' ? 'lite' : 'full';
  return {
    serverName: 'wincu', transport: 'stdio', command: process.execPath, args: [entry],
```

**依据 2 · 源码核查**：[mcp/dsh-plugin.mjs:875-884](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/a89fbed7be60b92a6ee596be89bdacaf99fb7bc1/mcp/dsh-plugin.mjs#L875-L884)

真实卸载、重载宿主连接。

<details>
<summary>查看原文（10行）</summary>

```text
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
```

</details>

**依据 3 · 源码核查**：[mcp/hyperv-relay.mjs:201-215](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/a89fbed7be60b92a6ee596be89bdacaf99fb7bc1/mcp/hyperv-relay.mjs#L201-L215)

relay 处理工具查询以及待处理请求的独立路径。

<details>
<summary>查看原文（15行）</summary>

```text
      if (method === 'server/discover') {
        errorReply(id, -32601, 'Method not found: server/discover'); continue;
      }
      if (method !== 'tools/call' || params?.name === 'windows_computer_use_tools') {
        try {
          catalog ??= import('./server.mjs?relay-catalog');
          const result = await (await catalog).handleRequest(message, send);
          if (method === 'initialize' && result?.result) initializeParams = params;
          send(result);
        } catch (error) { errorReply(id, -32603, String(error.message)); }
        continue;
      }
      if (worker?.pending.has(id)) {
        errorReply(id, -32600, 'Duplicate in-flight request id'); continue;
      }
```

</details>

**依据 4 · 源码核查**：[mcp/hyperv-relay.mjs:232-240](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/a89fbed7be60b92a6ee596be89bdacaf99fb7bc1/mcp/hyperv-relay.mjs#L232-L240)

实际调用启动并写入远程工作进程。

```text
      }
      try {
        worker ??= startWorker();
        worker.pending.add(id);
        worker.child.stdin.write(JSON.stringify(message) + '\n');
      } catch (error) {
        worker?.pending.delete(id);
        failResult(id, String(error.message));
      }
```

**依据 5 · 源码核查**：[mcp/server.mjs:1102-1113](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/a89fbed7be60b92a6ee596be89bdacaf99fb7bc1/mcp/server.mjs#L1102-L1113)

浏览器以外的桌面 worker 可闲时清理，MCP 留存。

<details>
<summary>查看原文（12行）</summary>

```text
function dispatchNextBackend(proc) {
  clearTimeout(proc.wcuIdleTimer);
  if (retiringBackends.has(proc)||!proc.wcuReady) return;
  const pending = [...backendWaiters.entries()].filter(([, w]) => w.proc === proc);
  if (pending.some(([, w]) => w.sent)) return;
  const entry = pending[0];
  if (!entry) {
    // The MCP connection stays available. Only the now-idle desktop worker
    // is reclaimed; the next call starts another one on the same desktop.
    proc.wcuIdleTimer = setTimeout(() => killBackend(undefined, proc), backendIdleMs);
    proc.wcuIdleTimer.unref?.();
    return;
```

</details>

**依据 6 · 源码核查**：[mcp/browser.mjs:985-1009](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/a89fbed7be60b92a6ee596be89bdacaf99fb7bc1/mcp/browser.mjs#L985-L1009)

未指定浏览器时按当前连接择优，并提供回退说明。

<details>
<summary>查看原文（25行）</summary>

```text
  // otherwise the user's own connected browser, and the DSH browser only when
  // none is connected.
  async newTabBrowser(browserKey, request) {
    if (browserKey === DSH_BROWSER) return this.ensureAgent(request);
    if (browserKey) {
      const browser = [...this.browsers.values()].find(item => item.key === browserKey && item.status === 'connected' && !item.cdp.closed);
      if (!browser) fail('BROWSER_TAB_NOT_FOUND', `no connected browser ${browserKey}; call list_windows for current browser ids`);
      return browser;
    }
    return this.connectedPersonal(await this.userDefaultApp())[0] ?? this.ensureAgent(request);
  }

  // A plain new-tab fell back to the separate browser. Check the connection
  // record first, then browser preferences for a newly installed extension.
  async localFallbackNote() {
    if (!this.env.WCU_BROWSER_EXTENSION_PIPE) return {};
    const seenFile = this.env.WCU_BROWSER_EXTENSION_SEEN_FILE;
    if (seenFile) {
      try {
        if (Object.keys(JSON.parse(readFileSync(seenFile, 'utf8'))).length) return { note: LOCAL_FALLBACK_NOTE };
      } catch { }
    }
    const profiles = await Promise.all(Object.keys(REGISTRY_ROOTS).map(app =>
      extensionInProfiles(app, { localAppData: this.env.LOCALAPPDATA || localAppData })));
    return profiles.some(profile => profile.installed) ? { note: LOCAL_FALLBACK_NOTE } : {};
```

</details>

#### 缺口

- 未运行不同 Windows、VM 平台与浏览器配置
  **影响**：无法证明实际连接、启动及回退时长
  **进一步探讨**：在受控本机测试 Profile 记录启动目标、首次结果和断开状态

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 停止与后台输入回执何时能用于验收？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

后台低干扰输入可能只是系统队列或控件写入尝试，当前实现把部分无法回读或后台控件写入标作 unconfirmed。实际文件保存需要从目标应用或临时测试文件回读。宿主桥提供版本与审批能力提示，本版缺失有要求的授权时在实际操作边界拒绝，不能因为看到一个页面按钮就推断批准已经发生。

接管停止会查当前活动所属会话、运行轮和停止序列，条件一致才向该 Agent 发取消。已经发送给外部应用的副作用不随取消还原，仍需检查应用和文件而非只看插件停止指示。取消作用到哪一轮及目标恢复情况要用合成操作确认。

#### 证据与依据

**依据 1 · 源码核查**：[mcp/server.mjs:1454-1459](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/a89fbed7be60b92a6ee596be89bdacaf99fb7bc1/mcp/server.mjs#L1454-L1459)

后台输入无法可靠回读时明确打未确认标志。

```text
    try {
      const result = await runBackendOnce(action, { ...backgroundArgs, _wcuQuiet: true }, timeoutMs, request, true, desk);
      if (!backgroundDesktop && args.nativeWindowHandle != null) rememberWindow('background', args.nativeWindowHandle);
      if ((action === 'type_text' && result.verified === false) ||
          (action === 'set_value' && result.method === 'ValuePattern')) {
        return { ...result, verified: false, verification: 'unconfirmed', note: HIDDEN_TEXT_UNCONFIRMED };
```

**依据 2 · 源码核查**：[mcp/dsh-plugin.mjs:784-787](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/a89fbed7be60b92a6ee596be89bdacaf99fb7bc1/mcp/dsh-plugin.mjs#L784-L787)

宿主兼容风险和审批缺失边界。

```text
  ctx.effect(() => () => clearTimeout(sweepTimer));
  if(!support.tested){runtime.notices={hostBridgeUnverified:support.version};ctx.logger.warn('dsh-computer-use-win: bridge %s is unverified for this release; actions requiring approval fail closed if approval is unavailable.',support.version);}
  if(support.peerMismatches.length)ctx.logger.warn('dsh-computer-use-win: bridge %s resolved DSH peer versions outside its declared requirements: %s. Use the bridge supplied with this DSH Host.',support.version,support.peerMismatches.map(({name,expected,actual})=>name+' '+actual+' (expected '+expected+')').join(', '));
  if(support.legacyApprovalUiUnverified){runtime.notices={...runtime.notices,legacyApprovalUiUnverified:support.version};ctx.logger.warn('dsh-computer-use-win: legacy bridge %s does not support interactive web approval prompts; actions requiring approval will be blocked.',support.version);}
```

**依据 3 · 源码核查**：[mcp/server.mjs:1695-1705](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/a89fbed7be60b92a6ee596be89bdacaf99fb7bc1/mcp/server.mjs#L1695-L1705)

操作前检查设置、需要的批准和参数。

<details>
<summary>查看原文（11行）</summary>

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
```

</details>

**依据 4 · 源码核查**：[mcp/activity.mjs:113-138](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/a89fbed7be60b92a6ee596be89bdacaf99fb7bc1/mcp/activity.mjs#L113-L138)

停止事件限定到对应活动与当前 Agent 轮次，再发取消。

<details>
<summary>查看原文（26行）</summary>

```text
export function installActivity(ctx,file,{idleMs=ACTIVITY_IDLE_MS,lingerMs=PROGRESS_LINGER_MS,getSettings=()=>({}),getLocale=systemLocale,summaryOptions={},requirePlan=false,stateFile,stateIntervalMs=150}={}){
  let owner,lingering,closed=false,needsPublish=true;
  const stopTurn=(target,agent)=>{
    const phase=agent?.phase;
    if(closed||!target||owner!==target||target.stopped||agent?.session?.id!==target.id||
      phase?.kind!=='running'||phase.turn!==target.turn||typeof agent.cancel!=='function')return;
    target.stopped=true;
    const warn=error=>{
      try{ctx.logger?.warn?.('dsh-computer-use-win: could not stop the turn: %s',error?.message??error);}catch{}
    };
    try{Promise.resolve(agent.cancel({kind:'user'},{keepInbox:true})).catch(warn);}catch(error){warn(error);}
  };
  const readStop=()=>{
    if(!stateFile)return null;
    try{
      const {stoppedAt,stopEventSeriesKey}=JSON.parse(readFileSync(stateFile,'utf8'));
      return Number.isFinite(stoppedAt)?{at:stoppedAt,key:stopEventSeriesKey}:null;
    }catch{return null;}
  };
  let seenStoppedAt=readStop()?.at??0;
  const consumeStop=target=>{
    const stop=readStop();
    if(!stop||stop.at<=seenStoppedAt)return;
    seenStoppedAt=stop.at;
    if(target&&target.key===stop.key&&stop.at>=target.startedAt)stopTurn(target,target.agent);
  };
```

</details>

#### 缺口

- 无真实应用的中止、焦点恢复和已保存文件记录
  **影响**：不能确认停用后无外部副作用
  **进一步探讨**：用合成临时窗口注入一次明确停止，分别看 DSH 轮次、目标界面与磁盘

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 视觉目标与 OCR 哪些动静态情况下可复用？

**研究主题**：功能与机制、贡献与相对优势、缺陷与关键质疑、工程质量与复用

#### 完整回答

视觉控件缓存不再要求整个窗口图像摘要始终保持完全一致。实际调用仍重抓窗口并检验进程与目标身份、当前图像尺寸和缩放方式、缓存时效。全图变化时再比局部内容；该区域不再一样则要求重新观察。这对其他区域会滚动或刷新的界面有价值，但局部外观一致也不能证明应用业务状态没变，读回仍必要。

OCR 本身保留对小字的缩放策略，结合图像和像素预算选择重读比例，不适合替代可访问控件提供的结构和名称。快速变化的界面或不同语言包会影响观察，文本识别有额外的处理开销。

#### 证据与依据

**依据 1 · 源码核查**：[mcp/visual-controls.mjs:285-288](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/a89fbed7be60b92a6ee596be89bdacaf99fb7bc1/mcp/visual-controls.mjs#L285-L288)

缓存记录各视觉控件的局部摘要与有效时间。

```text
          const controlsForFrame = [...text, ...icons];
          const pixels = windowPixels(frame.bytes);
          const regions = pixels ? controlsForFrame.map(control => controlRegion(pixels, b, control.boundingBox)) : [];
          const value={controls:controlsForFrame,regions,device,target:frame.target,bounds:b,digest:frame.digest,imageScale:frame.imageScale,method:frame.method,layout,expires:Date.now()+120000};
```

**依据 2 · 源码核查**：[mcp/visual-controls.mjs:321-338](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/a89fbed7be60b92a6ee596be89bdacaf99fb7bc1/mcp/visual-controls.mjs#L321-L338)

实际重读后比较身份、整体和局部像素，失效时拒绝续用。

<details>
<summary>查看原文（18行）</summary>

```text
      if (index < 0 || Date.now() > entry.expires) continue;
      const control = entry.controls[index], region = entry.regions[index];
      for (const key of ['nativeWindowHandle','processId']) if (args[key]!==undefined && Number(args[key])!==entry.target[key]) throw stale();
      let frame;
      try { frame = await this.frame(entry.target,request); }
      catch (error) { if (request?.cancelled) throw error; else throw stale(); }
      if (frame.bounds.width!==entry.bounds.width || frame.bounds.height!==entry.bounds.height ||
          frame.imageScale!==entry.imageScale || frame.method!==entry.method || request?.cancelled || Date.now()>entry.expires) throw stale();
      if (frame.digest !== entry.digest) {
        const pixels = region && windowPixels(frame.bytes);
        if (!pixels || pixels.width !== region.imageWidth || pixels.height !== region.imageHeight || regionDigest(pixels, region) !== region.digest) throw stale();
      }
      const box={...control.boundingBox,x:control.boundingBox.x+frame.bounds.x-entry.bounds.x,y:control.boundingBox.y+frame.bounds.y-entry.bounds.y};
      const x=box.x+Math.floor(box.width/2), y=box.y+Math.floor(box.height/2);
      const {elementId,...rest}=args;
      return {control:{...control,boundingBox:box},args:{...rest,...entry.target,x,y,
        ...(frame.token && {observationToken:frame.token}),dispatch:args.dispatch==='foreground'?'foreground':'background',
        _visualGuard:{digest:frame.digest,region,imageScale:frame.imageScale,width:frame.bounds.width,height:frame.bounds.height,dx:x-frame.bounds.x,dy:y-frame.bounds.y,expires:entry.expires,pid:entry.target.processId}}};
```

</details>

**依据 3 · 源码核查**：[scripts/windows-uia.ps1:2586-2601](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/a89fbed7be60b92a6ee596be89bdacaf99fb7bc1/scripts/windows-uia.ps1#L2586-L2601)

OCR 放大受目标高度及图像预算约束。

<details>
<summary>查看原文（16行）</summary>

```text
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

  // Chinese and Japanese lines come back with a space between characters.
```

</details>

#### 缺口

- 无实测点击、误识别和重观察成本
  **影响**：无法验证像素放宽能提高合格任务成功率
  **进一步探讨**：用受控动态窗口比对目标外观改变、背景改变和人工真实结果

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 批量状态能否说明实际任务成功？

**研究主题**：工程质量与复用、缺陷与关键质疑、效果与总成本

#### 完整回答

批处理把逐步执行绑定到最初解析的目标。每步前有取消和期限条件，执行错误或不确认结果时中断。导航、打开窗口、文件选择器等会改变后续目标，发生在末步也可以在显示上完成了计划。这说明计划边界得到检查，不代表下载、内容保存或其他业务条件都达标。工具回执还把发出和观察到的结果区分。管理员或试用者应给最后的任务单设独立可核对条件，例如文本字段值与临时文件一致。

#### 证据与依据

**依据 1 · 源码核查**：[mcp/server.mjs:2203-2227](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/a89fbed7be60b92a6ee596be89bdacaf99fb7bc1/mcp/server.mjs#L2203-L2227)

逐步边界、停止、未确认和最后一步窗口变化。

<details>
<summary>查看原文（25行）</summary>

```text
    }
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
```

</details>

**依据 2 · 源码核查**：[mcp/server.mjs:2294-2298](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/a89fbed7be60b92a6ee596be89bdacaf99fb7bc1/mcp/server.mjs#L2294-L2298)

发出与观察不同，提示再次看结果。

```text
    result.verification = guessed || result.moved === false || result.posted === false || result.activated === false ? "unconfirmed" :
      result.verification ?? (action === 'type_text' && result.verified === false ? 'unconfirmed' : 'sent');
    result.verificationNote = guessed ? "No window target was given and DSH had not worked in a window this turn, so this went to the window in front (deliveredTo). If another window was meant, pass its nativeWindowHandle and check that window."
      : result.verification === "observed" ? result.note ?? "The focused edit contained the expected text after input."
      : result.verification === "sent" ? "The action was dispatched. Use wait_for or a fresh observation to verify the expected effect."
```

#### 缺口

- 无对照任务错误处理与最终状态统计
  **影响**：不能估计批处理节省次数或返工
  **进一步探讨**：比较人工方式与工具流程的最终达标、错误和重试次数

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 什么受控任务值得试，如何验证增量？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

有可单独断开和恢复的 Windows 测试环境时，可以尝试在合成页面或本地临时窗口执行：观察一个确定控件，输入测试值，检查回读并确认仍在正确目标，再结束。先检查实际使用的浏览器、模式及审批链路，保持生产标签页和已登录业务应用退出。出现目标不符、未确认输入、取消后仍有操作或业务状态无法验证，就停手检查并退回手动。

可比较单独目标的专用环境与人工操作，额外记录首次 VM 唤醒、窗口状态异常、错误重复操作、停用后收尾，以及实际完成任务总时间。若自动化步骤虽少但前后核查多、或错目标频率不降，先不扩大使用。本轮不声称资源节省或收益已验证。

#### 证据与依据

**依据 1 · 源码核查**：[mcp/browser.mjs:985-1009](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/a89fbed7be60b92a6ee596be89bdacaf99fb7bc1/mcp/browser.mjs#L985-L1009)

目标可能随实际连接和显式选择变化。

<details>
<summary>查看原文（25行）</summary>

```text
  // otherwise the user's own connected browser, and the DSH browser only when
  // none is connected.
  async newTabBrowser(browserKey, request) {
    if (browserKey === DSH_BROWSER) return this.ensureAgent(request);
    if (browserKey) {
      const browser = [...this.browsers.values()].find(item => item.key === browserKey && item.status === 'connected' && !item.cdp.closed);
      if (!browser) fail('BROWSER_TAB_NOT_FOUND', `no connected browser ${browserKey}; call list_windows for current browser ids`);
      return browser;
    }
    return this.connectedPersonal(await this.userDefaultApp())[0] ?? this.ensureAgent(request);
  }

  // A plain new-tab fell back to the separate browser. Check the connection
  // record first, then browser preferences for a newly installed extension.
  async localFallbackNote() {
    if (!this.env.WCU_BROWSER_EXTENSION_PIPE) return {};
    const seenFile = this.env.WCU_BROWSER_EXTENSION_SEEN_FILE;
    if (seenFile) {
      try {
        if (Object.keys(JSON.parse(readFileSync(seenFile, 'utf8'))).length) return { note: LOCAL_FALLBACK_NOTE };
      } catch { }
    }
    const profiles = await Promise.all(Object.keys(REGISTRY_ROOTS).map(app =>
      extensionInProfiles(app, { localAppData: this.env.LOCALAPPDATA || localAppData })));
    return profiles.some(profile => profile.installed) ? { note: LOCAL_FALLBACK_NOTE } : {};
```

</details>

**依据 2 · 源码核查**：[mcp/activity.mjs:115-138](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/a89fbed7be60b92a6ee596be89bdacaf99fb7bc1/mcp/activity.mjs#L115-L138)

可分别测试轮次取消的识别与实际停止。

<details>
<summary>查看原文（24行）</summary>

```text
  const stopTurn=(target,agent)=>{
    const phase=agent?.phase;
    if(closed||!target||owner!==target||target.stopped||agent?.session?.id!==target.id||
      phase?.kind!=='running'||phase.turn!==target.turn||typeof agent.cancel!=='function')return;
    target.stopped=true;
    const warn=error=>{
      try{ctx.logger?.warn?.('dsh-computer-use-win: could not stop the turn: %s',error?.message??error);}catch{}
    };
    try{Promise.resolve(agent.cancel({kind:'user'},{keepInbox:true})).catch(warn);}catch(error){warn(error);}
  };
  const readStop=()=>{
    if(!stateFile)return null;
    try{
      const {stoppedAt,stopEventSeriesKey}=JSON.parse(readFileSync(stateFile,'utf8'));
      return Number.isFinite(stoppedAt)?{at:stoppedAt,key:stopEventSeriesKey}:null;
    }catch{return null;}
  };
  let seenStoppedAt=readStop()?.at??0;
  const consumeStop=target=>{
    const stop=readStop();
    if(!stop||stop.at<=seenStoppedAt)return;
    seenStoppedAt=stop.at;
    if(target&&target.key===stop.key&&stop.at>=target.startedAt)stopTurn(target,target.agent);
  };
```

</details>

**依据 3 · 源码核查**：[mcp/server.mjs:2214-2227](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/a89fbed7be60b92a6ee596be89bdacaf99fb7bc1/mcp/server.mjs#L2214-L2227)

独立验收最终结果有现实必要。

<details>
<summary>查看原文（14行）</summary>

```text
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
```

</details>

#### 缺口

- 无真实宿主使用数据和等条件对照
  **影响**：无法证明预期提效与训练投入合理
  **进一步探讨**：用临时窗口与合成页面比较成功率、用时及取消结果

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
