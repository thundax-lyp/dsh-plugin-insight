# DSH Net Proxy

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[5def01f](https://github.com/mafeis/dsh-net-proxy/tree/5def01fdb72423506ac8ff250bc26fa5deb357a4)

<!-- BEGIN META -->
[![GitHub ★ 22](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=22&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/mafeis/dsh-net-proxy) [![npm 30d 2,531](https://img.shields.io/static/v1?label=npm+30d&message=2%2C531&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-net-proxy) [![最新发布 2026-11-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-net-proxy)
<!-- END META -->

> **功能**：在 DSH 内管理受管代理并观察部分宿主、桌面网络状态与流量。

> **亮点**：[Q01](#research-q01) 从同一入口看到宿主政策和流量反馈

> **主要限制**：[Q02](#research-q02) 日志正文和卸载后的网络恢复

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
  - [Q01 · 已有受管代理的 DSH 管理员能看到什么？](#detail-section-11)
  - [Q02 · 流量日志会保留哪些用户数据？](#detail-section-12)
  - [Q03 · 什么时候该退回现有网络管理？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 对已有正式代理的 DSH 网络做日常诊断

在宿主维护外的系统工具查询代理状态

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| Host 路由 | 设置和状态读取 | 仅授权网络诊断；敏感正文和真实恢复未运行 |
| 后台 | 受管网络代理策略 | 仅授权网络诊断；敏感正文和真实恢复未运行 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH Host | 是 | 网络装配和状态 | 使用现有系统代理 |
| 受管代理及获授权测试目标 | 诊断需要 | 验证普通流量 | 维持现有网络监控 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 观察 | 只对内部获授权测试站点比对宿主与标准工具 | 与旧路径结果一致 |
| 退出 | 在测试配置用自有站点核对停用后宿主网络状态 | 原流程可继续 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 隔离宿主与测试站点 | 环境核对和对照 | 实际投入未测 |
| 退出 | 恢复现有配置并核清理和在途流量 | 恢复及核对 | 实际耗时未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 实际增量 | 从同一入口看到宿主政策和流量反馈 | 任务收益及频率 |
| 退出 | 源码路径可查 | 实测恢复成本 |

> **思考**：[Q02](#research-q02) 日志正文和卸载后的网络恢复

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 从同一入口看到宿主政策和流量反馈

宿主策略装配、可选网络层同步和限额流量记录

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 日志正文和卸载后的网络恢复

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 在测试配置用自有站点核对停用后宿主网络状态

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查，真实宿主及用户任务未验。

- 已检查：作者 README、包清单、源码路径 lib/harness-proxy.js、lib/index.js、lib/traffic-log.js、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根插件的正常授权使用。
- 下一步：仅固定源码静读。

**分析版本**

- **仓库**：[mafeis/dsh-net-proxy](https://github.com/mafeis/dsh-net-proxy)
- **版本号**：0.8.3（[固定提交 5def01f](https://github.com/mafeis/dsh-net-proxy/tree/5def01fdb72423506ac8ff250bc26fa5deb357a4)）
- **版本日期**：2026-11-26（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 故障诊断时间有可能缩短，前提是范围和权限可以核对

仅固定源码静读。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 21 | 4630 | 3787 | 717 | — |
| .md | source | 1 | 99 | — | — | 1696 |
| .mjs | test | 32 | 3448 | 3002 | 358 | — |
| .mjs | source | 3 | 176 | 133 | 30 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/mafeis/dsh-net-proxy/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=3&color=737b86&logo=github)](https://github.com/mafeis/dsh-net-proxy/issues?q=is%3Aissue+created%3A2026-11-02T06%3A20%3A43.774Z..2026-12-02T06%3A20%3A43.774Z) [![近30天关闭 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=3&color=737b86&logo=github)](https://github.com/mafeis/dsh-net-proxy/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T06%3A20%3A43.774Z..2026-12-02T06%3A20%3A43.774Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：初次研究固定 5def01fdb72423506ac8ff250bc26fa5deb357a4，核对任务增量、采用边界和回退。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 已有受管代理的 DSH 管理员能看到什么？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

插件将受管代理策略装配到支持的宿主网络层，并提供设置、流量状态和若干层诊断。相对在各工具间排查，可以在宿主看当前状态；源码对不适配的宿主保留失效分支，不能把看到设置页视为全部流量已受管。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:187-211](https://github.com/mafeis/dsh-net-proxy/blob/5def01fdb72423506ac8ff250bc26fa5deb357a4/lib/index.js#L187-L211)

宿主设置与流量状态路由

<details>
<summary>查看原文（25行）</summary>

```text
  ctx.inject(["webServer"], function (webCtx) {
    webCtx.effect(function () {
      const disposers = [];
      disposers.push(webCtx.webServer.register({
        kind: "exact",
        path: "/_dsh/net-proxy/log",
        handler: function (req, res) {
          logHandler(req, res, log, () => relay.status(), localHostAllowlist());
        },
      }));
      disposers.push(webCtx.webServer.register({
        kind: "exact",
        path: "/_dsh/net-proxy",
        handler: function (req, res) {
          settingsHandler(req, res, file, function () { reloadFrom(file); }, runProbe, {
            allowedHosts: localHostAllowlist(),
            sysInfo: function () { return describeSystemState(sysState); },
            harnessInfo: function () { return harness.status(); },
            relayInfo: function () { return relay.status(); },
            desktopInfo: function () { return desktop.status(); },
          });
        },
      }));
      info("[net-proxy] 同源设置路由: /_dsh/net-proxy（+ /log 请求日志）");
      return () => { for (const d of disposers) { try { d && d(); } catch {} } };
```

</details>

**依据 2 · 源码核查**：[lib/harness-proxy.js:204-215](https://github.com/mafeis/dsh-net-proxy/blob/5def01fdb72423506ac8ff250bc26fa5deb357a4/lib/harness-proxy.js#L204-L215)

宿主代理装配及失效状态

<details>
<summary>查看原文（12行）</summary>

```text
    // disposer 会把状态回滚到「自己安装前」的快照，因此必须先还原旧策略再装新的，顺序不可反。
    // stopRelay=false：中继刚为本次安装启动，还原旧策略时不得停掉它。
    await teardown(false);
    try {
      disposeFn = await loaded.mod.installProxyFromEnvironment(env, (msg) => report(`dsh-http-proxy: ${msg}`));
      activeKey = key;
      let verified = false;
      try {
        // 纯策略自检（不发网络请求）：装好后一个公网 https URL 应被判为走代理。
        verified = loaded.mod.proxyRouteFor(new URL("https://dsh-net-proxy-selfcheck.invalid/")).proxied === true;
      } catch {}
      st = makeStatus("installed", { via: loaded.via, proxy: masked, verified, relayPort: viaRelay ? relay.status().port : null });
```

</details>

#### 缺口

- 实际宿主网络覆盖和不同桌面环境
  **影响**：影响企业出站策略验收
  **进一步探讨**：只对内部获授权测试站点比对宿主与标准工具

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 流量日志会保留哪些用户数据？

**研究主题**：工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

插件的日志文档和默认参数含请求与响应预览，也可在内存保存一定量的正文。预览读取限制和正文池是不同控制点。清除会释放已入表记录，仍在运行的请求可能随后完成并形成记录。内部敏感流量的可见性和具体宿主权限仍需由管理员确认。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:187-211](https://github.com/mafeis/dsh-net-proxy/blob/5def01fdb72423506ac8ff250bc26fa5deb357a4/lib/index.js#L187-L211)

宿主设置与流量状态路由

<details>
<summary>查看原文（25行）</summary>

```text
  ctx.inject(["webServer"], function (webCtx) {
    webCtx.effect(function () {
      const disposers = [];
      disposers.push(webCtx.webServer.register({
        kind: "exact",
        path: "/_dsh/net-proxy/log",
        handler: function (req, res) {
          logHandler(req, res, log, () => relay.status(), localHostAllowlist());
        },
      }));
      disposers.push(webCtx.webServer.register({
        kind: "exact",
        path: "/_dsh/net-proxy",
        handler: function (req, res) {
          settingsHandler(req, res, file, function () { reloadFrom(file); }, runProbe, {
            allowedHosts: localHostAllowlist(),
            sysInfo: function () { return describeSystemState(sysState); },
            harnessInfo: function () { return harness.status(); },
            relayInfo: function () { return relay.status(); },
            desktopInfo: function () { return desktop.status(); },
          });
        },
      }));
      info("[net-proxy] 同源设置路由: /_dsh/net-proxy（+ /log 请求日志）");
      return () => { for (const d of disposers) { try { d && d(); } catch {} } };
```

</details>

**依据 2 · 源码核查**：[lib/traffic-log.js:69-95](https://github.com/mafeis/dsh-net-proxy/blob/5def01fdb72423506ac8ff250bc26fa5deb357a4/lib/traffic-log.js#L69-L95)

预览和内存全文各有预算

<details>
<summary>查看原文（27行）</summary>

```text
 * 创建流量日志器。
 * @param opts.maxEntries   环形缓冲条数上限（默认 500）
 * @param opts.previewBytes 请求/响应体预览的最大字节数（默认 512，0 = 不记预览）
 * @param opts.maxLive      进行中记录数上限（默认 2000）：挂死/长连接的记录在
 *                          finalize 前不进环形缓冲，为防半开连接无限积累设此保险丝，
 *                          超限后新请求不再记录（转发不受影响），旧记录回收后自动恢复。
 * @param opts.maxFullBytes 单条「完整体」上限（默认 256KB）：供设置页「查看全部内容」；
 *                          超限不存（如实标注），二进制内容不存。
 * @param opts.maxFullPool  完整体总池预算（默认 4MB）：超出时从最旧记录开始挤出，
 *                          挤出的条目退回「仅预览」状态；保证完整体总内存有硬上限。
 */
export function createTrafficLog({
  maxEntries = 500,
  previewBytes = 512,
  maxLive = 2000,
  maxFullBytes = 256 * 1024,
  maxFullPool = 4 * 1024 * 1024,
} = {}) {
  let entries = []; // 新的在前
  let nextId = 1;
  let cfg = { previewBytes };
  let liveN = 0;
  let fullPoolBytes = 0; // 完整体池当前总字节（仅计入 state==="ok" 的 body）
  const sum = { total: 0, upBytes: 0, downBytes: 0, errors: 0, live: 0, since: Date.now() };

  function configure({ previewBytes: pb } = {}) {
    if (pb != null && Number.isInteger(pb) && pb >= 0 && pb <= 8192) cfg = { previewBytes: pb };
```

</details>

**依据 3 · 源码核查**：[lib/traffic-log.js:259-264](https://github.com/mafeis/dsh-net-proxy/blob/5def01fdb72423506ac8ff250bc26fa5deb357a4/lib/traffic-log.js#L259-L264)

清理保留了在途记录的完成处理

```text
  function clear() {
    for (const e of entries) fullRelease(e);
    entries = [];
    // liveN 不清零：进行中的记录仍会 finalize（届时正常累加统计），清零会导致计数变负
    sum.total = 0; sum.upBytes = 0; sum.downBytes = 0; sum.errors = 0; sum.since = Date.now();
  }
```

#### 缺口

- 真实宿主授权范围及在途记录行为
  **影响**：决定应否用于有敏感数据的工作环境
  **进一步探讨**：只对合成负载核日志清理与授权范围

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 什么时候该退回现有网络管理？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

建议已有正式代理、需要诊断 DSH 请求的管理员先观察。相较单独查系统代理，它把部分宿主和桌面流量状态放在同一入口，但数据留存需要独立评估。若日志范围无法核实或网络策略无法恢复，停用并回到现有受管配置，必要时重启宿主并核正常网络访问。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:187-211](https://github.com/mafeis/dsh-net-proxy/blob/5def01fdb72423506ac8ff250bc26fa5deb357a4/lib/index.js#L187-L211)

宿主设置与流量状态路由

<details>
<summary>查看原文（25行）</summary>

```text
  ctx.inject(["webServer"], function (webCtx) {
    webCtx.effect(function () {
      const disposers = [];
      disposers.push(webCtx.webServer.register({
        kind: "exact",
        path: "/_dsh/net-proxy/log",
        handler: function (req, res) {
          logHandler(req, res, log, () => relay.status(), localHostAllowlist());
        },
      }));
      disposers.push(webCtx.webServer.register({
        kind: "exact",
        path: "/_dsh/net-proxy",
        handler: function (req, res) {
          settingsHandler(req, res, file, function () { reloadFrom(file); }, runProbe, {
            allowedHosts: localHostAllowlist(),
            sysInfo: function () { return describeSystemState(sysState); },
            harnessInfo: function () { return harness.status(); },
            relayInfo: function () { return relay.status(); },
            desktopInfo: function () { return desktop.status(); },
          });
        },
      }));
      info("[net-proxy] 同源设置路由: /_dsh/net-proxy（+ /log 请求日志）");
      return () => { for (const d of disposers) { try { d && d(); } catch {} } };
```

</details>

**依据 2 · 源码核查**：[lib/traffic-log.js:69-95](https://github.com/mafeis/dsh-net-proxy/blob/5def01fdb72423506ac8ff250bc26fa5deb357a4/lib/traffic-log.js#L69-L95)

预览和内存全文各有预算

<details>
<summary>查看原文（27行）</summary>

```text
 * 创建流量日志器。
 * @param opts.maxEntries   环形缓冲条数上限（默认 500）
 * @param opts.previewBytes 请求/响应体预览的最大字节数（默认 512，0 = 不记预览）
 * @param opts.maxLive      进行中记录数上限（默认 2000）：挂死/长连接的记录在
 *                          finalize 前不进环形缓冲，为防半开连接无限积累设此保险丝，
 *                          超限后新请求不再记录（转发不受影响），旧记录回收后自动恢复。
 * @param opts.maxFullBytes 单条「完整体」上限（默认 256KB）：供设置页「查看全部内容」；
 *                          超限不存（如实标注），二进制内容不存。
 * @param opts.maxFullPool  完整体总池预算（默认 4MB）：超出时从最旧记录开始挤出，
 *                          挤出的条目退回「仅预览」状态；保证完整体总内存有硬上限。
 */
export function createTrafficLog({
  maxEntries = 500,
  previewBytes = 512,
  maxLive = 2000,
  maxFullBytes = 256 * 1024,
  maxFullPool = 4 * 1024 * 1024,
} = {}) {
  let entries = []; // 新的在前
  let nextId = 1;
  let cfg = { previewBytes };
  let liveN = 0;
  let fullPoolBytes = 0; // 完整体池当前总字节（仅计入 state==="ok" 的 body）
  const sum = { total: 0, upBytes: 0, downBytes: 0, errors: 0, live: 0, since: Date.now() };

  function configure({ previewBytes: pb } = {}) {
    if (pb != null && Number.isInteger(pb) && pb >= 0 && pb <= 8192) cfg = { previewBytes: pb };
```

</details>

**依据 3 · 源码核查**：[lib/index.js:305-323](https://github.com/mafeis/dsh-net-proxy/blob/5def01fdb72423506ac8ff250bc26fa5deb357a4/lib/index.js#L305-L323)

多层清理及包装恢复失败提示

<details>
<summary>查看原文（19行）</summary>

```text
  return () => {
    disposed = true;
    for (const w of watchers) {
      try { if (typeof w.close === "function") w.close(); else clearInterval(w); } catch {}
    }
    watchers = [];
    if (wrapped) {
      if (globalThis.fetch === wrapper) globalThis.fetch = originalFetch;
      else error("[net-proxy] 卸载时 fetch 链上叠有后装的包装器，本插件包装器无法摘除，将残留至进程结束");
    }
    wrapper = null;
    wrapped = false;
    // 还原 harness 层（issue #5 注意事项 5）：把 dispatcher/策略/环境变量恢复到安装前；
    // 同时关闭本地中继（其 teardown 内含 relay.stop()，这里显式再停一次兜底）
    relay.stop();
    harnessQueue = harnessQueue.then(() => harness.dispose()).catch(() => {});
    // 还原 desktop 会话层（issue #6）：全部 guest session setProxy 还原 Chromium 默认（跟随系统），
    // 并拆除 fromPartition 包装
    desktopQueue = desktopQueue.then(() => desktop.dispose()).catch(() => {});
```

</details>

#### 缺口

- 真实卸载后残留和多包装器顺序
  **影响**：关系到是否适用多人共用宿主
  **进一步探讨**：在测试配置用自有站点核对停用后宿主网络状态

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
