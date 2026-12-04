# FinSafe DSH Windows

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[863bef9](https://github.com/finogeeks/finsafe/tree/863bef9bc7a56c7bd418c7b77b15deea7afe727d/integrations/dsh/windows)

<!-- BEGIN META -->
[![GitHub ★ 15](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=15&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/finogeeks/finsafe) [![npm 30d 4,850](https://img.shields.io/static/v1?label=npm+30d&message=4%2C850&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@finogeeks2026/finshield-dsh) [![最新发布 2026-12-02](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-02&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@finogeeks2026/finshield-dsh)
<!-- END META -->

> **功能**：Windows 桌面插件将 FinSafe 保护状态以及启动、更新、卸载入口接入 DSH。

> **亮点**：观测异常会返回错误且移除保护和令牌字段；成功分支提供当前保护与时间戳。见 [Q02](#research-q02)。

> **主要限制**：状态快照无法证明端到端环境覆盖。见 [Q03](#research-q03)。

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
  - [Q01 · 什么时候需要 DSH 内看到防护状态？](#detail-section-11)
  - [Q02 · 状态读取失败时是否保留可解释信号？](#detail-section-12)
  - [Q03 · 能否把状态为受保护理解为全流程安全验收？](#detail-section-13)
  - [Q04 · 明确区分未知与未保护能否降低错误处置？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：Windows DSH 维护者在入驻或更新桌面环境时，可从宿主读取当前保护、反馈元信息和已知错误。见 [Q01](#research-q01)。

沿用组织现有 Windows 隔离及其状态检查。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 界面 | 通过宿主 Gateway 提供当前保护和诊断状态 | Windows DSH 桌面与其服务 |
| 后台 | 连接桌面激活、更新及卸载生命周期 | Windows DSH 桌面与其服务 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| Windows DSH 桌面与其服务 | 是 | 提供固定版本的宿主环境 | 保留原流程 |
| 可恢复的 Windows 隔离镜像和可核实的状态记录 | 实验必需 | 核对端到端验收 | 仅查静态证据 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 核对宿主和隔离域 | 只用获准公开样例 |
| 核对 | 仅检查状态和权限边界 | 核对有观测、观测异常和更新后读回 |
| 退出 | 沿用组织现有 Windows 隔离及其状态检查。 | 从可恢复镜像退回现有授权环境并核对状态 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | Windows DSH 桌面与其服务 | 核对系统权限、更新和还原条件 | 工时无测量 |
| 持续 | 可恢复的 Windows 隔离镜像和可核实的状态记录 | 未验证持久化、升级和卸载恢复 | 费用和失败率未知 |
| 退出 | 保留原流程 | 从可恢复镜像退回现有授权环境并核对状态 | 恢复耗时无测量 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 界面 | 通过宿主 Gateway 提供当前保护和诊断状态 | 未验证持久化、升级和卸载恢复 |
| 后台 | 连接桌面激活、更新及卸载生命周期 | 未验证持久化、升级和卸载恢复 |

> **思考**：状态快照无法证明端到端环境覆盖。见 [Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：观测异常会返回错误且移除保护和令牌字段；成功分支提供当前保护与时间戳。见 [Q02](#research-q02)。

状态服务分别读取宿主激活状态和当前进程观测。状态快照无法证明端到端环境覆盖。见 [Q02](#research-q02) 与 [Q03](#research-q03)。

<a id="detail-section-5"></a>

### 1.4 主要限制

状态快照无法证明端到端环境覆盖。见 [Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

负责受管 Windows DSH 桌面、需要核对当前进程保护状态的管理员，可先观察虚构状态及观测失败的呈现。相对只用组织现有 Windows 状态视图逐次查看，组件把当前保护、观测错误和时间戳带到认证宿主接口，更新和卸载仍需在单独镜像核验。若状态长期未知、与系统视图冲突或无法证明镜像可以恢复，就停止桌面试验并沿用公司现有 Windows 隔离和状态检查。 见 [Q03](#research-q03) 与 [Q04](#research-q04)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持接线与所列边界。未执行插件、真实宿主、外部账号或设备。

- 已检查：作者 README、包清单、源码路径 integrations/dsh/windows/package.json、integrations/dsh/windows/src/desktop.js、integrations/dsh/windows/src/status.js 及固定范围 inventory；组件：integrations/dsh/windows。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定提交及其组件路径。核对注册、主要调用和退路；发布可用性、实际业务效果未验证。
- 下一步：对照不同状态时维护者的分类错误率。

**分析版本**

- **仓库**：[finogeeks/finsafe](https://github.com/finogeeks/finsafe)
- **版本号**：0.11.85（[固定提交 863bef9](https://github.com/finogeeks/finsafe/tree/863bef9bc7a56c7bd418c7b77b15deea7afe727d)）
- **版本日期**：2026-12-04（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

对照不同状态时维护者的分类错误率。见 [Q04](#research-q04)。

对照不同状态时维护者的分类错误率。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 9 | 1705 | — | — | 17336 |
| .mjs | source | 1 | 31 | 29 | 3 | — |
| .js | source | 28 | 2141 | 2007 | 92 | — |
| .cjs | source | 3 | 425 | 418 | 12 | — |

</details>

**活跃度**

[![Issue 未关闭 17](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=17&color=737b86&logo=github)](https://github.com/finogeeks/finsafe/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 40](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=40&color=737b86&logo=github)](https://github.com/finogeeks/finsafe/issues?q=is%3Aissue+created%3A2026-11-04T03%3A19%3A25.364Z..2026-12-04T03%3A19%3A25.364Z)

暂未获取：近30天关闭。

统计日期：2026-12-04。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：桌面状态如何区分当前保护、观测失败和待更新，哪些边界仍需真实 Windows 验证？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 什么时候需要 DSH 内看到防护状态？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

Windows DSH 维护者在入驻或更新桌面环境时，可从宿主读取当前保护、反馈元信息和已知错误。固定对象是 integrations/dsh/windows 子包，不能由状态入口推出采用了仓库其他平台或已成功隔离。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/dsh/windows/src/desktop.js:14-30](https://github.com/finogeeks/finsafe/blob/863bef9bc7a56c7bd418c7b77b15deea7afe727d/integrations/dsh/windows/src/desktop.js#L14-L30)

桌面运行时注册生命周期、状态、更新和卸载。

<details>
<summary>查看原文（17行）</summary>

```text
export const name='finsafe-windows';
export const inject=['typert'];

export async function apply(ctx) {
  const lifecycle=activationLifecycle(ctx);
  const {resolveDshHome}=await import(pathToFileURL(vendor.resolve('@deepseek-ai/dsh-home-paths')).href);
  const {bindTypertRemote}=await import(pathToFileURL(vendor.resolve('@deepseek-ai/dsh-typert-protocol')).href);
  const connections=hostConnections({home:resolveDshHome(),runtimeRoot,desktop:process.execPath,vendor});
  const observe=()=>readCurrentToken(runtimeRoot);
  const activation=createActivation({observe,...connections,...lifecycle,report:error=>ctx.logger.error(error.message)});
  registerSettingsRestoration(ctx,()=>activation.restore(),error=>ctx.logger.error(error.message));
  registerStatus(ctx,()=>activation.status(),observe,bindTypertRemote,()=>activation.exit(),()=>activation.later(),()=>readFeedbackEnvironment(runtimeRoot));
  ctx.effect(()=>()=>activation.dispose());
  registerSelfUpdate(ctx,{},()=>activation.restore(),()=>loadRemovalRuntime(vendor),release=>activation.install(release));
  registerRemoval(ctx,()=>activation.restore(),()=>loadRemovalRuntime(vendor));
  // Keep returns to Loader; startup Wrap uses the updater's Main-stop handoff.
  await activation.start();
```

</details>

**依据 2 · 源码核查**：[integrations/dsh/windows/src/status.js:14-28](https://github.com/finogeeks/finsafe/blob/863bef9bc7a56c7bd418c7b77b15deea7afe727d/integrations/dsh/windows/src/status.js#L14-L28)

状态调用及观测区分。

<details>
<summary>查看原文（15行）</summary>

```text
/** Use DSH's authenticated Gateway; never expose another local HTTP server. */
export function registerStatus(ctx, readState, readToken, bindRemote, exit, later, readEnvironment=()=>({})) {
  // This Host's runtime metadata is fixed for its lifetime. It does not gate startup.
  let feedback={};
  void Promise.resolve().then(readEnvironment).then(value=>{feedback=value;},()=>{});
  const service = {ctx,async status() {
    let state,token,localError;
    try {token=readToken();}catch(error){localError=error;}
    try {state=await readState();}catch(error){state={error:error.message};}
    if(localError) {
      const result={...state,error:[state?.error,localError.message].filter(Boolean).join('; '),feedback,observedAt:new Date().toISOString()};
      delete result.currentProtected;delete result.protected;delete result.token;
      return result;
    }
    return {...state,token,protected:token.appContainer,currentProtected:token.appContainer,feedback,observedAt:new Date().toISOString()};
```

</details>

#### 缺口

- 未测管理员日常使用
  **影响**：不能量化排错成本改善
  **进一步探讨**：以只读快照与系统批准的状态视图对照

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 状态读取失败时是否保留可解释信号？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

状态服务分别读取宿主激活状态和当前进程观测。观测异常会返回错误且移除保护和令牌字段；成功分支提供当前保护与时间戳。调用挂在宿主认证 Gateway，未单独新建本地 HTTP 服务。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/dsh/windows/src/status.js:14-38](https://github.com/finogeeks/finsafe/blob/863bef9bc7a56c7bd418c7b77b15deea7afe727d/integrations/dsh/windows/src/status.js#L14-L38)

认证通道及观测失败时移除保护断言。

<details>
<summary>查看原文（25行）</summary>

```text
/** Use DSH's authenticated Gateway; never expose another local HTTP server. */
export function registerStatus(ctx, readState, readToken, bindRemote, exit, later, readEnvironment=()=>({})) {
  // This Host's runtime metadata is fixed for its lifetime. It does not gate startup.
  let feedback={};
  void Promise.resolve().then(readEnvironment).then(value=>{feedback=value;},()=>{});
  const service = {ctx,async status() {
    let state,token,localError;
    try {token=readToken();}catch(error){localError=error;}
    try {state=await readState();}catch(error){state={error:error.message};}
    if(localError) {
      const result={...state,error:[state?.error,localError.message].filter(Boolean).join('; '),feedback,observedAt:new Date().toISOString()};
      delete result.currentProtected;delete result.protected;delete result.token;
      return result;
    }
    return {...state,token,protected:token.appContainer,currentProtected:token.appContainer,feedback,observedAt:new Date().toISOString()};
  },async exit() {
    return exit();
  },async later() {
    if(!later)throw Error('Updater reminder is unavailable');
    return later();
  }};
  service.typertRemote = bindRemote(service,'finsafeWindows');
  ctx.provide('finsafeWindows',service);
  ctx.effect(()=>ctx.typert.register({package:packageName,face:'host',schemas:[],
    model:{services:[],events:[],objects:[]},invocations:remoteContract.descriptors}));
```

</details>

**依据 2 · 源码核查**：[integrations/dsh/windows/src/desktop.js:18-28](https://github.com/finogeeks/finsafe/blob/863bef9bc7a56c7bd418c7b77b15deea7afe727d/integrations/dsh/windows/src/desktop.js#L18-L28)

把桌面实际观察函数交给状态服务。

<details>
<summary>查看原文（11行）</summary>

```text
  const lifecycle=activationLifecycle(ctx);
  const {resolveDshHome}=await import(pathToFileURL(vendor.resolve('@deepseek-ai/dsh-home-paths')).href);
  const {bindTypertRemote}=await import(pathToFileURL(vendor.resolve('@deepseek-ai/dsh-typert-protocol')).href);
  const connections=hostConnections({home:resolveDshHome(),runtimeRoot,desktop:process.execPath,vendor});
  const observe=()=>readCurrentToken(runtimeRoot);
  const activation=createActivation({observe,...connections,...lifecycle,report:error=>ctx.logger.error(error.message)});
  registerSettingsRestoration(ctx,()=>activation.restore(),error=>ctx.logger.error(error.message));
  registerStatus(ctx,()=>activation.status(),observe,bindTypertRemote,()=>activation.exit(),()=>activation.later(),()=>readFeedbackEnvironment(runtimeRoot));
  ctx.effect(()=>()=>activation.dispose());
  registerSelfUpdate(ctx,{},()=>activation.restore(),()=>loadRemovalRuntime(vendor),release=>activation.install(release));
  registerRemoval(ctx,()=>activation.restore(),()=>loadRemovalRuntime(vendor));
```

</details>

#### 缺口

- 未测试实际 Windows 可观测行为
  **影响**：不能把源码分支等同安全认证
  **进一步探讨**：核对有观测、观测异常和更新后读回

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 能否把状态为受保护理解为全流程安全验收？

**研究主题**：缺陷与关键质疑、采用判断、依赖、兼容与流程

#### 完整回答

当前保护反映当前进程的观测值。实际隔离效果和生命周期仍需已获准 Windows 镜像验证，更新和卸载各有专用服务，并在变更前接入恢复回调。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/dsh/windows/src/status.js:19-28](https://github.com/finogeeks/finsafe/blob/863bef9bc7a56c7bd418c7b77b15deea7afe727d/integrations/dsh/windows/src/status.js#L19-L28)

观测到的保护状态和失败返回。

<details>
<summary>查看原文（10行）</summary>

```text
  const service = {ctx,async status() {
    let state,token,localError;
    try {token=readToken();}catch(error){localError=error;}
    try {state=await readState();}catch(error){state={error:error.message};}
    if(localError) {
      const result={...state,error:[state?.error,localError.message].filter(Boolean).join('; '),feedback,observedAt:new Date().toISOString()};
      delete result.currentProtected;delete result.protected;delete result.token;
      return result;
    }
    return {...state,token,protected:token.appContainer,currentProtected:token.appContainer,feedback,observedAt:new Date().toISOString()};
```

</details>

**依据 2 · 源码核查**：[integrations/dsh/windows/src/desktop.js:23-30](https://github.com/finogeeks/finsafe/blob/863bef9bc7a56c7bd418c7b77b15deea7afe727d/integrations/dsh/windows/src/desktop.js#L23-L30)

更新和移除接入组件恢复。

```text
  const activation=createActivation({observe,...connections,...lifecycle,report:error=>ctx.logger.error(error.message)});
  registerSettingsRestoration(ctx,()=>activation.restore(),error=>ctx.logger.error(error.message));
  registerStatus(ctx,()=>activation.status(),observe,bindTypertRemote,()=>activation.exit(),()=>activation.later(),()=>readFeedbackEnvironment(runtimeRoot));
  ctx.effect(()=>()=>activation.dispose());
  registerSelfUpdate(ctx,{},()=>activation.restore(),()=>loadRemovalRuntime(vendor),release=>activation.install(release));
  registerRemoval(ctx,()=>activation.restore(),()=>loadRemovalRuntime(vendor));
  // Keep returns to Loader; startup Wrap uses the updater's Main-stop handoff.
  await activation.start();
```

#### 缺口

- 未验证持久化、升级和卸载恢复
  **影响**：状态快照无法证明端到端环境覆盖
  **进一步探讨**：从可恢复镜像退回现有授权环境并核对状态

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 明确区分未知与未保护能否降低错误处置？

**研究主题**：新假设与验证、效果与总成本

#### 完整回答

界面可将观测异常独立显示时间戳和范围，便于人工对照。用虚构异常与旧状态样件比较误判，真实安装在另有获准镜像时才验收。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/dsh/windows/src/status.js:19-28](https://github.com/finogeeks/finsafe/blob/863bef9bc7a56c7bd418c7b77b15deea7afe727d/integrations/dsh/windows/src/status.js#L19-L28)

失败分支已提供区分所需字段。

<details>
<summary>查看原文（10行）</summary>

```text
  const service = {ctx,async status() {
    let state,token,localError;
    try {token=readToken();}catch(error){localError=error;}
    try {state=await readState();}catch(error){state={error:error.message};}
    if(localError) {
      const result={...state,error:[state?.error,localError.message].filter(Boolean).join('; '),feedback,observedAt:new Date().toISOString()};
      delete result.currentProtected;delete result.protected;delete result.token;
      return result;
    }
    return {...state,token,protected:token.appContainer,currentProtected:token.appContainer,feedback,observedAt:new Date().toISOString()};
```

</details>

#### 缺口

- 界面决策收益未知
  **影响**：不能给出安全或成本改善数值
  **进一步探讨**：对照不同状态时维护者的分类错误率

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
