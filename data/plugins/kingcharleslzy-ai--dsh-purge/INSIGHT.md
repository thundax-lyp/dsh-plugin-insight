# dsh-purge Community

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[a4e6c51](https://github.com/kingcharleslzy-ai/dsh-purge/tree/a4e6c518c85876791612ec31b4816d25c0ccd6ae)

<!-- BEGIN META -->
[![GitHub ★ 15,738](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=15%2C738&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/kingcharleslzy-ai/dsh-purge) [![最新发布 2026-12-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-purge-community)
<!-- END META -->

> **功能**：为 DSH 提供宿主状态检查、规则与提示词管理、维护备份和回滚入口。

> **亮点**：[Q01](#research-q01) 显示同一状态入口能关联维护目标与兼容状态。[Q03](#research-q03) 的清单、安装核验和失败检查点使回滚步骤有据可查。

> **主要限制**：[Q02](#research-q02) 的 owner 授权只约束所核查的入口，升级仍可能迁移 profile 引用或旧宿主状态。[Q03](#research-q03) 的 Windows 等待及完成回执只证明交接阶段，应另核对重启后的活动宿主和有效权限。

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
  - [Q01 · 维护面板从何处读取宿主状态，怎样判定它查的是当前实例？](#detail-section-11)
  - [Q02 · 管理入口的身份校验和安全边界能支持怎样的采用判断？](#detail-section-12)
  - [Q03 · 备份与回滚能证明哪些状态，何时还需要人工核对？](#detail-section-13)
  - [Q04 · 什么人值得关注，配置和恢复需付出哪些成本？](#detail-section-14)
  - [Q05 · 只读目标确认和恢复证据能否降低处置坏配置的时间？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：适合有独立干净恢复副本、需要核对 DSH 实例和备份的本地维护者。

单实例配置可用宿主原生设置和独立文件备份。多安装环境逐个查找、比对状态和规划重启需要维护者负责。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 维护目标诊断 | 核对选择了哪个宿主及其布局 | 磁盘状态和活动进程证据分开 |
| 备份清单查看 | 核对完整的 profile 备份及占用 | 只统计完成清单，仍需独立回查 |
| 回滚状态检查 | 确认安装及清单恢复结果 | 重启与活动宿主需另外核验 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| 可定位的 DSH profile 与宿主 | 必需 | 识别版本、兼容和维护对象 | 报告未知或缺件 |
| 宿主连接服务和已授权维护者 | Web 面板所需 | 进入管理接口 | 不能访问受保护入口 |
| 通过核验的独立备份 | 写操作前 | 支持恢复核对 | 保持只读 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 读取 | 维护者核对面板所选目标与活动宿主 | 目标不一致时暂停 |
| 确认恢复点 | 维护者读回清单并确认有独立副本 | 无可信副本时保留只读 |
| 退出核对 | 维护者检查预期配置、保存返回状态 | 若需重启，验证新进程随后加载的实例 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次使用 | 隔离副本和备份空间 | 确认版本、目标及访问授权 | 未测用时 |
| 持续使用 | 多次快照及重启资源 | 每次升级核对目标与有效状态 | 实际停机长短未知 |
| 失败恢复 | 恢复点与残局存储 | 查验检查点、回读版本和宿主状态 | 自动恢复失败的工作量未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 实例诊断 | 区分未知目标、缺件和桌面／Web 布局 | 活动宿主识别覆盖率 |
| 回滚可核查 | 备份清单、检查点与重启标记分开 | 真实中断后的完整恢复率 |

> **思考**：[Q02](#research-q02) 的 owner 授权只约束所核查的入口，升级仍可能迁移 profile 引用或旧宿主状态。[Q03](#research-q03) 的 Windows 等待及完成回执只证明交接阶段，应另核对重启后的活动宿主和有效权限。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 显示同一状态入口能关联维护目标与兼容状态。[Q03](#research-q03) 的清单、安装核验和失败检查点使回滚步骤有据可查。

[Q01](#research-q01) 对缺件目标保留证据，避免把故障混同未定位。[Q03](#research-q03) 将安装失败和已提交后的清理告警分开，便于决定从何处排查。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的 owner 授权只约束所核查的入口，升级仍可能迁移 profile 引用或旧宿主状态。[Q03](#research-q03) 的 Windows 等待及完成回执只证明交接阶段，应另核对重启后的活动宿主和有效权限。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先在独立副本只读核实布局、备份和待迁移状态。若归档、旧设置或重启结果未核清，停止写入并回到原生配置。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

同版本源码支持当前目标、备份状态及回滚状态的区分。兼容性、全宿主行为和恢复效果未通过现场验证。

- 已检查：作者 README、包清单、源码路径 client.js、cordis.patch.yml、lib/community.js、lib/index.js、lib/instance.js、lib/owner-admission.js、lib/permission-migration.mjs、lib/restore-backup.js、lib/retired-permissions.mjs、lib/selfcheck.js、lib/skills.js、lib/windows-asar-handoff.js、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码研究覆盖维护状态、授权、实例定位、升级、归档校验及 Windows 交接。对旧权限变更核查自动触发条件、已授权目标与恢复风险，未扩大到操作或绕过行为。未执行真实宿主及制品验收。
- 下一步：在独立副本分别核对 profile、备份、迁移报告和重启后的活动实例与有效状态。归档格式验证只用无害样例。

**分析版本**

- **仓库**：[kingcharleslzy-ai/dsh-purge](https://github.com/kingcharleslzy-ai/dsh-purge)
- **版本号**：1.7.26（[固定提交 a4e6c51](https://github.com/kingcharleslzy-ai/dsh-purge/tree/a4e6c518c85876791612ec31b4816d25c0ccd6ae)）
- **版本日期**：2026-11-30（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 提出按所选实例同时展示备份与重启后的核对结果，以减少误用恢复点。可用样例配置对照核对时间与误报数。

在独立副本分别核对 profile、备份、迁移报告和重启后的活动实例与有效状态。归档格式验证只用无害样例。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 176 | 12456 | — | — | 220471 |
| .js | source | 138 | 83112 | 75912 | 5100 | — |
| .mjs | source | 74 | 8910 | 8175 | 720 | — |
| .mjs | test | 127 | 15646 | 14313 | 723 | — |
| .cjs | test | 9 | 2510 | 2481 | 24 | — |
| .js | test | 2 | 195 | 189 | 2 | — |
| .mjs | example | 4 | 255 | 235 | 7 | — |

</details>

**活跃度**

[![Issue 未关闭 50](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=50&color=737b86&logo=github)](https://github.com/kingcharleslzy-ai/dsh-purge/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 122](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=122&color=737b86&logo=github)](https://github.com/kingcharleslzy-ai/dsh-purge/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 88](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=88&color=737b86&logo=github)](https://github.com/kingcharleslzy-ai/dsh-purge/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：本地 DSH 维护者怎样核实维护插件识别的宿主、查看可恢复状态，并限定写入和恢复范围？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 维护面板从何处读取宿主状态，怎样判定它查的是当前实例？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

维护多个 DSH 环境的人员要确认当前实例的版本、布局和恢复点，才能辨别升级问题来自插件本身还是宿主安装。根模块经 profile 组合进入宿主，Web 客户端注册面板，状态与自检路由由宿主服务提供。与逐个查安装目录相比，面板可同时给出选中的实例、兼容和备份状态。若只需要维护普通提示词文件，原生配置与版本控制足以记录变更。

新版解析器保留已明确选择但缺件的安装和探测原因，不拿其他安装替代；自检明确区分 Web、桌面和无法辨识的布局。桌面归档在磁盘上的状态和当前进程加载的状态是两种证据。一次状态读取能回答目标是否明确、当前有哪些可查状态，不能证明重启后会加载同一份文件。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:87-101](https://github.com/kingcharleslzy-ai/dsh-purge/blob/a4e6c518c85876791612ec31b4816d25c0ccd6ae/package.json#L87-L101)

manifest 绑定 profile 补丁与 Web 客户端要求。

<details>
<summary>查看原文（15行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "inject": [
        "@deepseek-ai/dsh-client-connection",
        "@deepseek-ai/dsh-client-runtime",
        "@deepseek-ai/dsh-client-locale",
        "@deepseek-ai/dsh-client-ui-slots",
        "@deepseek-ai/dsh-client-ui-settings",
        "@deepseek-ai/dsh-client-ui-sidebar-right"
      ]
    },
```

</details>

**依据 2 · 源码核查**：[lib/index.js:1548-1562](https://github.com/kingcharleslzy-ai/dsh-purge/blob/a4e6c518c85876791612ec31b4816d25c0ccd6ae/lib/index.js#L1548-L1562)

宿主接线读取版本、兼容和备份状态。

<details>
<summary>查看原文（15行）</summary>

```text
  const readHostCompatibility = () => compatibility(resolveInstance().host);
  const maintenance = () => new Maintenance({ home: core.findDshHome(), aiBase: currentHost() });
  ctx.inject(["webServer"], host => host.effect(() => host.webServer.register({
    kind:"exact",path:"/dsh-purge/community",
    handler:async(request,response)=>{
      // 与 installWebServer 里的 registerPluginRoute 保持同一口径：监听器的绑定地址
      // 也属于本机。少了这个参数时，非回环绑定的部署只有本条路由返回 403。
      if(!allowPluginRequest(request,response,trustedHostnames(host.webServer.host,hostTrustedHosts(ctx))))return;
      if(!allowOwnerRequest(host,request,response))return;
      try {
        let result;
        if(request.method==="GET") {
          const manager=maintenance();
          result={ok:true,name:"dsh-purge Community",version:updater.runningVersion(),repository:REPOSITORY,compatibility:readHostCompatibility(),profile:manager.profile,backups:manager.list(),backup_usage:manager.usage(),update_preferences:publicPreferences(preferences(updateHome,cfg)),update_status:updates.status()};
        }
```

</details>

**依据 3 · 源码核查**：[lib/instance.js:282-303](https://github.com/kingcharleslzy-ai/dsh-purge/blob/a4e6c518c85876791612ec31b4816d25c0ccd6ae/lib/instance.js#L282-L303)

保留已选但缺件的目标及探测原因。

<details>
<summary>查看原文（22行）</summary>

```text
    const probe = probeAiBase(base, reader);
    const resolved = probe.usable;
    // 目标目录存在但组件不全时，仍然把它交出去：让上层报「缺件」，
    // 而不是清成空串退回「未定位」。否则 status/diagnose 拿不到目标，
    // selfcheck 却会自己再解析出物理路径，三个 handler 各说各话。
    let present = false;
    try { present = reader.statSync(base).isDirectory(); } catch { present = false; }
    return {
      host: resolved || present ? base : "",
      candidate: base,
      source: resolved || present ? source : "unresolved",
      surface: hostSurface(base),
      family,
      resolved,
      reason: resolved
        ? ""
        : probe.reason === "unreadable"
          ? `${source} 指向的插件根无法读取（${probe.code || "IO 错误"}）：${probe.error}`
          : source + " 指向的目录不是有效插件根（需要 dsh-agent-instructions/lib）",
      probe: { reason: probe.reason, code: probe.code },
    };
  };
```

</details>

**依据 4 · 源码核查**：[lib/selfcheck.js:158-169](https://github.com/kingcharleslzy-ai/dsh-purge/blob/a4e6c518c85876791612ec31b4816d25c0ccd6ae/lib/selfcheck.js#L158-L169)

磁盘布局区分 Web、桌面、未知和读取故障，不由归档状态推定活动进程。

<details>
<summary>查看原文（12行）</summary>

```text
export function hostLayoutLayer(host, reader = diskFs()) {
  const surface = hostSurface(host);
  const base = {title:"宿主磁盘布局",kind:"layout",ids:[],pending:[],broken:[]};
  if (surface === "web") return {...base,why:"当前目标是 npm/Web 宿主，桌面 app.asar 检查不适用",ok:true,state:"na",applicable:false,applied:0,total:0,required:0,note:"不适用（Web 宿主）",detail:{surface,asar_still_sealed:null}};
  if (surface === "unknown") return {...base,why:"未确定目标实例，不能用其他桌面安装代替",ok:false,state:"unknown",applied:0,total:1,broken:[],note:"未定位当前宿主，无法确认运行方式",detail:{surface,asar_still_sealed:null}};
  const resources = desktopResourcesForHost(host), archive=path.join(resources,"app.asar");
  let sealed = false;
  try { sealed=reader.statSync(archive).isFile(); }
  catch (e) {
    if (e.code !== "ENOENT") return {...base,why:"无法读取当前目标实例的打包状态",ok:false,state:"broken",applied:0,total:1,broken:[{id:"asar",status:"unreadable"}],detail:{surface,archive,error:e.message,asar_still_sealed:null}};
  }
  return {...base,why:"仅检查目标磁盘的 app.asar，不证明当前进程加载来源；运行入口证据见 host-status",ok:!sealed,state:sealed?"broken":"ok",applied:sealed?0:1,total:1,broken:sealed?[{id:"asar",status:"sealed"}]:[],detail:{surface,archive,asar_still_sealed:sealed}};
```

</details>

#### 缺口

- 缺少同一台机器上活动进程、安装目录和面板数据的现场对照。
  **影响**：可解释定位逻辑，不能证明具体用户环境均能正确识别。
  **进一步探讨**：对已知安装只读比对活动进程和面板目标，记录支持不全及未知状态。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 管理入口的身份校验和安全边界能支持怎样的采用判断？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

面板路由通过宿主接线执行。固定版本的公共管理包装在处理业务前先做主机边界判断，再请求宿主连接服务确认拥有者身份。没有明确身份、服务缺失、决策异常或不兼容时拒绝进入。这对防止误把普通访问者当维护者有意义，也使旧宿主的 Web 面板可能不可用。CLI 与其他入口需要各自的权限判断，单条路由的认证不证明所有入口的授权方式相同。

该包含宿主写操作及改变安全行为的能力。管理请求的调用者通过鉴权，只说明这一入口具备授权条件，无法说明写入后的宿主仍满足原有防护要求。安装或配置变更前，评估者需要核实有效宿主权限和已知干净恢复点。涉及安全限制改动的功能作为采用风险处理，安全改动与传输层权限属于不同判断。

升级中有两类写入。插件包安装在备份及检查点之后迁移相关依赖和 profile 引用，保留用户设置，遇到并发配置变动则拒绝覆盖。宿主旧权限状态属于另一条链路。状态查询只检查目标和原件，未提供写入回调，发现待迁移或无法匹配只报告。实际维护可能处理符合条件的历史改动，启动默认跳过宿主文件写入。旧权限迁移先验证目标及基线，对工作区链接检查包身份和真实路径。无法匹配、备份不可读或生成冲突结果时须保留文件与错误证据；写入回执和重启后的安全状态应分别核验。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:2004-2011](https://github.com/kingcharleslzy-ai/dsh-purge/blob/a4e6c518c85876791612ec31b4816d25c0ccd6ae/lib/index.js#L2004-L2011)

管理处理器经宿主边界和 owner 检查后执行。

```text
      const registerPluginRoute = (spec, label) => trackRoute(host.webServer.register({
        ...spec,
        handler: async (request, response) => {
          if (!allowPluginRequest(request, response, trustedHostnames(host.webServer.host, hostTrustedHosts(ctx)))) return;
          if (!allowOwnerRequest(host, request, response)) return;
          return spec.handler(request, response);
        },
      }, label));
```

**依据 2 · 源码核查**：[lib/owner-admission.js:4-35](https://github.com/kingcharleslzy-ai/dsh-purge/blob/a4e6c518c85876791612ec31b4816d25c0ccd6ae/lib/owner-admission.js#L4-L35)

每次请求向宿主确认 owner，服务不可用、无明确身份与非 owner 都停止。

<details>
<summary>查看原文（32行）</summary>

```text
  try {
    // Optional lookup keeps CLI and non-HTTP activation independent of Connection.
    // Resolve on every request so a disposed or replaced service cannot stay trusted.
    const connection = ownerConnection(ctx);
    if (!connection || typeof connection.admit !== "function") {
      return reject(response, 503, "Host owner authentication is unavailable.");
    }
    admission = connection.admit(request);
    if (typeof admission?.then === "function") {
      // An unsupported asynchronous decision must neither admit nor cause an unhandled rejection.
      Promise.resolve(admission).catch(() => {});
      return reject(response, 503, "Host owner authentication is unavailable.");
    }
    if (!admission || typeof admission !== "object") {
      return reject(response, 503, "Host owner authentication is unavailable.");
    }
    if ("rejection" in admission) {
      const status = admission.rejection;
      return reject(response, status === 401 || status === 403 ? status : 503,
        "Host owner authentication required.");
    }
    if (!admission.peer?.principal || typeof admission.peer.principal.kind !== "string") {
      return reject(response, 503, "Host owner authentication is unavailable.");
    }
    if (admission.peer.principal.kind !== "owner") {
      return reject(response, 403, "Host owner access required.");
    }
  } catch {
    // Neither an unavailable service nor an exception is permission to mutate the Host.
    return reject(response, 503, "Host owner authentication is unavailable.");
  }
  return true;
```

</details>

**依据 3 · 源码核查**：[package.json:87-100](https://github.com/kingcharleslzy-ai/dsh-purge/blob/a4e6c518c85876791612ec31b4816d25c0ccd6ae/package.json#L87-L100)

面板依赖宿主连接、locale、运行时与 UI 插槽。

<details>
<summary>查看原文（14行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "inject": [
        "@deepseek-ai/dsh-client-connection",
        "@deepseek-ai/dsh-client-runtime",
        "@deepseek-ai/dsh-client-locale",
        "@deepseek-ai/dsh-client-ui-slots",
        "@deepseek-ai/dsh-client-ui-settings",
        "@deepseek-ai/dsh-client-ui-sidebar-right"
      ]
```

</details>

**依据 4 · 源码核查**：[lib/index.js:921-930](https://github.com/kingcharleslzy-ai/dsh-purge/blob/a4e6c518c85876791612ec31b4816d25c0ccd6ae/lib/index.js#L921-L930)

预设启动设置不自动走宿主写入。

<details>
<summary>查看原文（10行）</summary>

```text
  if (config.autoApplyOnStart !== true) {
    try {
      if (await reapply.patchesMatchInstallStrict() || await reapply.hostCleanEnoughToKeep()) {
        reapply.markPatchesApplied();
        log(config, "boot: host files left untouched; stamp kept");
        return "boot:host-untouched";
      }
    } catch { /* 没戳也没关系，等用户点应用 */ }
    log(config, "boot: skip host writes (Apply once)");
    return "skip:boot-no-host-write";
```

</details>

**依据 5 · 源码核查**：[lib/community.js:738-769](https://github.com/kingcharleslzy-ai/dsh-purge/blob/a4e6c518c85876791612ec31b4816d25c0ccd6ae/lib/community.js#L738-L769)

安装可迁移依赖与 profile 引用，保留禁用状态和用户配置。

<details>
<summary>查看原文（32行）</summary>

```text
        // Only migrate references, never copy a stock configuration over the
        // user's profile. Older packages remain available for rollback.
        const migration = /dsh-purge(?:[/'"\s]|$)/.test(patch.text)
          ? migrateReferences(patch.text, installedYaml(this.profile, {dependencyName:PACKAGE})) : {text: patch.text, changes: []};
        if (readProfilePatch(this.profile).text !== patch.text) throw Error("配置被并发修改，未覆盖");
        const pkg = readJSON(manifestFile);
        if (!pkg) throw Error("安装后 profile package.json 无效");
        if (fromRelease) {
          const spec = pkg.dependencies?.[PACKAGE];
          if (typeof spec !== "string" || !spec.startsWith("file:") ||
              fs.realpathSync(path.resolve(this.profile, spec.slice(5))) !== fs.realpathSync(file))
            throw Error("DSH 未将旧版浮动依赖迁移为已校验的持久本地归档");
        }
        pkg.dsh ??= {};
        pkg.dsh.profile ??= {};
        pkg.dsh.profile.bundles = [
          ...(pkg.dsh.profile.bundles || []).filter(
            (n) => !PURGE_PACKAGES.includes(n),
          ),
          ...(keepDisabled ? [] : [PACKAGE]),
        ];
        atomic(manifestFile, JSON.stringify(pkg, null, 2) + "\n");
        if (migration.changes.length) {
          atomic(path.join(this.base, "migrations", before.id + ".json"), JSON.stringify({schema: 1, changes: migration.changes}));
          writeAtomic(patch.file, migration.text);
        }
        const cleanupWarnings = this.finishCleanup(checkpoint, before.id);
        return {
          migrated_references: migration.changes.length,
          ok: true,
          backup_id: before.id,
          restart_required: true,
```

</details>

**依据 6 · 源码核查**：[lib/selfcheck.js:180-200](https://github.com/kingcharleslzy-ai/dsh-purge/blob/a4e6c518c85876791612ec31b4816d25c0ccd6ae/lib/selfcheck.js#L180-L200)

读路径把旧权限状态呈现为待迁移或问题。

<details>
<summary>查看原文（21行）</summary>

```text
  if (host) {
    try {
      const scope = {surface:hostSurface(host), dshHome};
      if (services.patchStatusDetail) {
        const report = await services.patchStatusDetail(host, services.ALL_PATCHES, scope);
        status = report.status;
        evidence = report.files;
        legacyPermissions = report.legacyPermissions;
      } else {
        status = await services.patchStatus(host, services.ALL_PATCHES, scope);
      }
      status=refinePresetDiagnostic(status,dshHome);
    }
    catch (e) { status={}; statusError=String(e && e.message ? e.message : e); }
  }
  const layers = rollupLayers(status, Boolean(host), {statusError, patches:services.ALL_PATCHES});
  if (legacyPermissions) layers.push({
    title:"旧版权限迁移", kind:"host", why:legacyPermissions.message,
    ids:[], ok:false, state:legacyPermissions.status === "pending" ? "pending" : "broken",
    note:legacyPermissions.message, applied:0, total:1, pending:[], broken:[],
  });
```

</details>

**依据 7 · 源码核查**：[lib/permission-migration.mjs:83-104](https://github.com/kingcharleslzy-ai/dsh-purge/blob/a4e6c518c85876791612ec31b4816d25c0ccd6ae/lib/permission-migration.mjs#L83-L104)

有回调时保存，无回调只报告待处理；失败记无法匹配。

<details>
<summary>查看原文（22行）</summary>

```text
    let row;
    try {
      assertWithinRoots(file, roots, fs);
      const backup = file + ".dshpurge.bak";
      if (!fs.lstatSync(file).isFile()) throw Error("non-regular permission target");
      let before = null;
      try {
        if (!fs.lstatSync(backup).isFile()) throw Error("non-regular permission backup");
        before = readHostText(fs, backup);
      } catch (error) { if (error.code !== "ENOENT") throw error; }
      const current = readHostText(fs, file);
      const next = migratedPermissions(before, current, patches, disabled, file);
      if (next !== current) {
        if (save) await save(file, next, current);
        row = {path:file, status:save ? "restored" : "pending"};
      }
    } catch (error) {
      row = {path:file, status:"unmatched", error:error.message};
    }
    if (row) for (const p of owners) {
      if (!result.has(p.id)) result.set(p.id, []);
      result.get(p.id).push(row);
```

</details>

**依据 8 · 源码核查**：[lib/retired-permissions.mjs:187-203](https://github.com/kingcharleslzy-ai/dsh-purge/blob/a4e6c518c85876791612ec31b4816d25c0ccd6ae/lib/retired-permissions.mjs#L187-L203)

工作区与 pnpm 目标核实实际路径和包身份。

<details>
<summary>查看原文（17行）</summary>

```text
function migrationTarget(file, roots) {
  const [scope, packages] = roots;
  if (packages && within(scope, file)) {
    const [name, ...rest] = path.relative(scope,file).split(path.sep);
    const entry = path.join(scope,name);
    if (name.startsWith("dsh-") && rest.length && fs.lstatSync(entry).isSymbolicLink()) {
      const destination = fs.realpathSync(entry);
      assertWithinRoots(destination,[fs.realpathSync(packages)]);
      const manifest = assertWithinRoots(path.join(destination,"package.json"),[destination]);
      if (JSON.parse(readRegular(manifest)).name !== "@deepseek-ai/" + name)
        throw Error("workspace package identity mismatch: " + name);
      // Pin the read and write to the verified package, never to a mutable alias.
      return assertWithinRoots(path.join(destination,...rest),[destination]);
    }
  }
  return pnpmMigrationTarget(file, scope) || assertWithinRoots(file, roots);
}
```

</details>

**依据 9 · 源码核查**：[lib/retired-permissions.mjs:219-246](https://github.com/kingcharleslzy-ai/dsh-purge/blob/a4e6c518c85876791612ec31b4816d25c0ccd6ae/lib/retired-permissions.mjs#L219-L246)

只收集可确认归属的文件；有回调才保存。

<details>
<summary>查看原文（28行）</summary>

```text
  for (const [file, items] of targets) {
    try {
      const target = migrationTarget(file, roots);
      const current = readRegular(target);
      let backup = null;
      try {
        backup = readRegular(target + ".dshpurge.bak");
      } catch (e) {
        if (e.code !== "ENOENT") throw e;
      }
      const next = recoverRetiredPermissions(
        backup,
        current,
        [...items],
        file,
        isKnownRemainder,
      );
      if (current !== next) planned.push({ file: target, next, current });
    } catch (cause) {
      throw Error(
        "Legacy permission migration: " + file + ": " + cause.message,
        { cause },
      );
    }
  }
  if (save)
    for (const row of planned) await save(row.file, row.next, row.current);
  return planned.map((row) => row.file);
```

</details>

#### 缺口

- 没有真实宿主部署的各入口权限和变更后有效权限记录。
  **影响**：不能据源码证明全入口边界或变更后防护完整。
  **进一步探讨**：仅在隔离副本用常规身份验证只读界面，记录获准与拒绝以及原生宿主状态。
- 不同历史版本、包管理布局和活动进程的有效权限缺乏现场核对。
  **影响**：不能把诊断、落盘和实际权限视为同一步。
  **进一步探讨**：在隔离副本比对前后只读权限状态，发现冲突保留原件。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 备份与回滚能证明哪些状态，何时还需要人工核对？

**研究主题**：工程质量与复用、功能与机制、缺陷与关键质疑

#### 完整回答

备份列表只呈现标明完成的清单，并按时间排序，维护入口通过锁隔开并发。恢复插件版本时，先重建包并校验身份，再逐包安装和核验，之后写入 profile 清单；恢复前的 profile 检查点用于失败退回。已验证成功但清理失败只记残局，避免把清理问题误当安装失败；安装或核验失败则尝试恢复检查点，恢复本身失败时保留备份及异常记录。成功回执仍要求重新启动宿主。

文件级的恢复工具要求备份是非空常规文件、读入长度一致并以原模式写回。它能减小单文件损坏的机会；单文件原子替换、版号恢复、有效宿主行为是三个层次。面板/profile 返回成功既不能代替人工核对落盘的文件集合，也不能当作多宿主统一事务或完全退出的证据。

Windows 桌面归档的延迟交接另有等待和完成状态。安排等待只表示还需宿主退出或文件解锁。逾期、助手失联和不可恢复的文件错误不能判为成功。交接完成仅说明磁盘原件与备份经过核对，须在重启后另读活动实例及当前防护状态。不能确认交接完成或备份摘要时保留现场，使用独立干净副本核查。

安装 tarball 与导入 Skill 压缩包是不同入口。前者在修改 profile 前检查常规文件、大小、成员类型与包身份，之后再校验实际安装版本；后者采用有限制解包，对 ZIP 启用 CRC 与条目验证。结构完整性只能辅助发现损坏或越界，不能证明归档内容可信。

#### 证据与依据

**依据 1 · 源码核查**：[lib/community.js:363-405](https://github.com/kingcharleslzy-ai/dsh-purge/blob/a4e6c518c85876791612ec31b4816d25c0ccd6ae/lib/community.js#L363-L405)

锁检查与已提交后警告区分，列表只接收 complete 备份清单。

<details>
<summary>查看原文（43行）</summary>

```text
      result = await fn();
      try { guard.check(); }
      catch(error) {
        if(!this.maintenanceCommitted) throw error;
        warn({stage:'post-commit-lock',code:error.code || 'LOCK_CHECK_FAILED'});
      }
      return result;
    } finally {
      this.beat = null;
      const warning=guard.release();
      if(warning && result && typeof result==='object') warn(warning);
    }
  }
  list() {
    if (!fs.existsSync(this.backups)) return [];
    return fs
      .readdirSync(this.backups)
      .flatMap((id) => {
        if (!/^[0-9TZa-f-]{15,80}$/.test(id)) return [];
        const m = readJSON(path.join(this.backups, id, "manifest.json"));
        return m?.complete
          ? [
              {
                id,
                created_at: m.created_at,
                reason: m.reason,
                host_version: m.host_version,
                plugins: m.plugins.map((p) => ({
                  name: p.name,
                  version: p.version,
                })),
              },
            ]
          : [];
      })
      .sort((a, b) => b.created_at.localeCompare(a.created_at));
  }
  backup(reason = "manual") {
    return this.locked(async () => {
      const saved = this.snapshot(reason);
      this.prune();
      return saved;
    });
```

</details>

**依据 2 · 源码核查**：[lib/community.js:640-656](https://github.com/kingcharleslzy-ai/dsh-purge/blob/a4e6c518c85876791612ec31b4816d25c0ccd6ae/lib/community.js#L640-L656)

回滚先验证归档身份，并留下检查点，再逐包安装核验。

<details>
<summary>查看原文（17行）</summary>

```text
        const base = path.join(stage, p.name);
        const to = path.join(base, "package");
        materializeTree(folder, p.folder, to, blobsIn(m), this.objects);
        const meta = readJSON(path.join(to,"package.json"));
        if (meta?.name !== (p.packageName || p.name) || meta.version !== p.version) throw Error("回滚包身份无效");
        const archive = path.join(base, p.name + ".tgz");
        await packRestoredPackage(to, archive);
        this.beat?.();
        archives.push({archive, meta:{...meta, dependencyName:p.name}});
      }
      const checkpoint = checkpointProfile(this.profile, path.join(stage, "recovery"));
      try {
        for (const {archive,meta} of archives) {
          this.beat?.();
          await this.installer(archive, this, {dependencyName:meta.dependencyName});
          this.beat?.();
          await this.verifier(this.profile,meta);
```

</details>

**依据 3 · 源码核查**：[lib/community.js:670-693](https://github.com/kingcharleslzy-ai/dsh-purge/blob/a4e6c518c85876791612ec31b4816d25c0ccd6ae/lib/community.js#L670-L693)

成功仍需重启，清理与失败恢复分开处理。

<details>
<summary>查看原文（24行）</summary>

```text
        atomic(file, JSON.stringify(pkg, null, 2) + "\n");
        if (revertedPatch !== patch.text) {
          if (readProfilePatch(this.profile).text !== patch.text) throw Error("配置被并发修改，未覆盖");
          atomic(path.join(this.base, "migrations", safety.id + ".json"), JSON.stringify({schema: 1, changes: reverted.changes}));
          writeAtomic(patch.file, revertedPatch);
        }
        // Cleanup is best-effort after verified success; cleanup failure must not
        // enter recovery after the checkpoint has already been removed.
        const cleanupWarnings = this.finishCleanup(checkpoint, id);
        return {
          ok: true,
          backup_id: safety.id,
          restored_id: id,
          restart_required: true,
          preserved_settings: true,
          cleanup_warnings: cleanupWarnings,
          note: (cleanupWarnings.length ? "清理未完成（" + cleanupWarnings.map(w => w.stage + ":" + w.code).join(", ") + "），残留已保留；安装结果已验证，不自动回滚。" : "") + "已回滚插件并恢复其启用入口；当前提示词、规则、连接设置及其他插件未覆盖。请手动退出并重新打开 DSH。",
        };
      } catch (error) {
        let recovery;
        try { this.beat?.(); checkpoint.restore(); recovery = "回滚前依赖、安装与清单已恢复"; }
        catch (restoreError) { recovery = "自动恢复未完成：" + restoreError.message; }
        throw Error(`回滚失败：${error.message}；${recovery}；备份 ${safety.id} 保留`);
      }
```

</details>

**依据 4 · 源码核查**：[lib/restore-backup.js:4-20](https://github.com/kingcharleslzy-ai/dsh-purge/blob/a4e6c518c85876791612ec31b4816d25c0ccd6ae/lib/restore-backup.js#L4-L20)

仅接受非空普通备份文件，并通过原子写入恢复内容与权限。

<details>
<summary>查看原文（17行）</summary>

```text
function readBackup(file, backup) {
  const stat = hostFs.lstatSync(backup);
  if (!stat.isFile() || stat.size === 0) throw new Error(`Invalid backup (empty or non-regular), original unchanged; backup retained: ${backup}`);
  const bytes = hostFs.readFileSync(backup);
  if (!bytes.length || bytes.length !== stat.size) throw new Error(`Backup changed during read; original unchanged: ${backup}`);
  try {
    if (hostFs.lstatSync(file).isSymbolicLink()) throw new Error(`Refusing to restore through symbolic link: ${file}`);
  } catch (error) { if (error.code !== 'ENOENT') throw error; }
  return {bytes, mode: stat.mode & 0o777};
}
export async function restoreBackupFile(file, backup) {
  const {bytes, mode} = readBackup(file, backup);
  await atomicWriteFile(file, bytes, undefined, {mode});
}
export function restoreBackupFileSync(file, backup) {
  const {bytes, mode} = readBackup(file, backup);
  atomicWriteSync(file, bytes, undefined, {mode});
```

</details>

**依据 5 · 源码核查**：[lib/windows-asar-handoff.js:241-264](https://github.com/kingcharleslzy-ai/dsh-purge/blob/a4e6c518c85876791612ec31b4816d25c0ccd6ae/lib/windows-asar-handoff.js#L241-L264)

区分启动未确认、等待、进行中、助手失联和读取失败。

<details>
<summary>查看原文（24行）</summary>

```text
export function readWindowsAsarHandoff(asar, { strict = false } = {}) {
  if (!asar) return null;
  try {
    const text = readStateFile(`${asar}.purge-handoff.json`);
    if (text === null) return null;
    const state = JSON.parse(text);
    const active = ["ready", "waiting_for_quit", "waiting_for_unlock", "moving", "starting"].includes(state.phase);
    let alive = false;
    if (Number.isInteger(state.pid) && state.pid > 0) {
      try { process.kill(state.pid, 0); alive = true; } catch (e) { alive = e.code === "EPERM"; }
    }
    const age = Date.now() - Date.parse(state.updated_at);
    if (state.phase === "starting" && (!Number.isFinite(age) || age > 30000)) {
      return { ...state, phase: "helper_stopped", detail: "No helper startup acknowledgement within 30 seconds. Inspect the .broker.log and Windows process or application-control events for this attempt." };
    }
    if (state.phase !== "starting" && active && !alive && age > 10000) {
      return { ...state, phase: "helper_stopped", detail: "Helper stopped before completion. Original state requires inspection; use the documented offline recovery if the launcher job ended." };
    }
    return state;
  } catch (error) {
    if (strict) throw error;
    return null;
  }
}
```

</details>

**依据 6 · 源码核查**：[lib/community.js:696-711](https://github.com/kingcharleslzy-ai/dsh-purge/blob/a4e6c518c85876791612ec31b4816d25c0ccd6ae/lib/community.js#L696-L711)

安装先校验归档与备份，再开始 profile 更新。

<details>
<summary>查看原文（16行）</summary>

```text
  async install(file, { reason = "before-update" } = {}) {
    return this.locked(async () => {
      const expected = await validateArchive(file);
      this.preflight();
      this.beat?.();
      // 把 tgz 复制到持久目录：pnpm 会把 file: 路径写进 package.json，
      // 沿用 /tmp 或 Downloads 里的原件，下次 install/remove 就找不到包了。
      const stable = path.join(this.base, "pkgs", hash(fs.readFileSync(file)));
      fs.mkdirSync(stable, { recursive: true, mode: 0o700 });
      const keep = path.join(stable, path.basename(file));
      if (path.resolve(file) !== path.resolve(keep)) fs.copyFileSync(file, keep);
      file = keep;
      const before = this.snapshot(reason),
        manifestFile = path.join(this.profile, "package.json");
      const prior = fs.existsSync(manifestFile) ? readJSON(manifestFile) : {};
      if (!prior) throw Error("升级前 profile package.json 无效");
```

</details>

**依据 7 · 源码核查**：[lib/community.js:938-963](https://github.com/kingcharleslzy-ai/dsh-purge/blob/a4e6c518c85876791612ec31b4816d25c0ccd6ae/lib/community.js#L938-L963)

tarball 成员按路径、类型与大小约束检查。

<details>
<summary>查看原文（26行）</summary>

```text
export async function validateArchive(file, version) {
  if (!fs.statSync(file).isFile() || fs.statSync(file).size > 50 * 1024 * 1024)
    throw Error("安装包文件无效或过大");
  const tar = process.platform === "win32"
    ? path.join(process.env.SystemRoot || "C:\\Windows", "System32", "tar.exe") : "tar";
  const filename = path.basename(file), cwd = path.dirname(path.resolve(file));
  const { stdout: list } = await exec(tar, ["-tzf", filename], {
    cwd,
    maxBuffer: 1024 * 1024,
  });
  if (
    list
      .split("\n")
      .some(
        (p) =>
          p &&
          (!p.startsWith("package/") || p.includes("..") || p.includes("\\")),
      )
  )
    throw Error("安装包路径无效");
  const { stdout: details } = await exec(tar, ["-tvzf", filename], {
    cwd,
    maxBuffer: 1024 * 1024,
  });
  if (details.split("\n").some((l) => l && !["-", "d"].includes(l[0])))
    throw Error("安装包不允许链接或特殊文件");
```

</details>

**依据 8 · 源码核查**：[lib/community.js:964-979](https://github.com/kingcharleslzy-ai/dsh-purge/blob/a4e6c518c85876791612ec31b4816d25c0ccd6ae/lib/community.js#L964-L979)

包名、期望版本和仓库声明必须匹配。

<details>
<summary>查看原文（16行）</summary>

```text
  const { stdout: meta } = await exec(
    tar,
    ["-xOzf", filename, "package/package.json"],
    { cwd, maxBuffer: 65536 },
  );
  const pkg = JSON.parse(meta);
  if (
    pkg.name !== PACKAGE ||
    (version !== undefined && pkg.version !== version) ||
    ![
      "git+https://github.com/" + REPOSITORY + ".git",
      "https://github.com/" + REPOSITORY + ".git",
    ].includes(pkg.repository?.url)
  )
    throw Error("安装包身份与发行版本不一致");
  return pkg;
```

</details>

**依据 9 · 源码核查**：[lib/skills.js:475-484](https://github.com/kingcharleslzy-ai/dsh-purge/blob/a4e6c518c85876791612ec31b4816d25c0ccd6ae/lib/skills.js#L475-L484)

ZIP Skill 导入启用 CRC 并限制大小与条目数，另有受限 tar 入口。

<details>
<summary>查看原文（10行）</summary>

```text
function extractArchive(bytes, filename, destination) {
  const limits = { maxBytes: MAX_UNPACKED_BYTES, maxEntries: MAX_IMPORT_FILES };
  if (/\.zip$/i.test(filename) || bytes.subarray(0, 2).toString("ascii") === "PK") {
    extractZipBuffer(bytes, destination, { ...limits, verifyCrc: true });
    return;
  }
  const tar = bytes[0] === 0x1f && bytes[1] === 0x8b
    ? gunzipSync(bytes, { maxOutputLength: MAX_UNPACKED_BYTES })
    : bytes;
  extractSkillTar(tar, destination, limits);
```

</details>

#### 缺口

- 没有生产宿主副本中断、占用及重启后的恢复实测。
  **影响**：对时间与恢复成功率的判断仍不足。
  **进一步探讨**：在与生产隔离的样例 profile 比对指定文件、清单、版本和新进程加载状态。
- 缺少 Windows 延迟交接后活动进程与异常归档导入的同版本实测。
  **影响**：不能把调度请求或结构通过当成正在使用对应宿主及安全内容。
  **进一步探讨**：在独立样例只读回查活动进程、备份摘要和无害样例的导入状态。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么人值得关注，配置和恢复需付出哪些成本？

**研究主题**：效果与总成本、采用判断

#### 完整回答

具有多实例管理职责并已有独立干净副本的人，能先利用状态和自检核对目标、备份清单以及不适用诊断。首次成本是识别活动进程、记录宿主和插件版本、配置能授权的宿主连接并准备可分离恢复副本；每次升级还要复核实际目标、备份范围和重启前后状态。失败需要修复缺件、判断清理残局及核对检查点，依赖重建和停机的用时未知。

同一份状态面板可以减少查找范围，但是普通配置需求可以继续用宿主原生方式。应维持观察，优先使用只读诊断；没有独立恢复点或目标未定位时停止写入，回到原生配置与已知干净安装。

升级后的维护成本来自 profile 引用迁移、宿主旧改动核对和 Windows 等待交接。先以当前目标、依赖身份、归档校验和预期活动实例同一次升级为计量范围，再核对重启后状态。若归档校验失败、目标不匹配、旧权限迁移冲突或助手状态不明，停止后续写入并保留恢复点。各阶段耗时、占用和恢复工作量未知。

#### 证据与依据

**依据 1 · 源码核查**：[lib/community.js:376-416](https://github.com/kingcharleslzy-ai/dsh-purge/blob/a4e6c518c85876791612ec31b4816d25c0ccd6ae/lib/community.js#L376-L416)

完整备份清单及空间统计可供维护者检查。

<details>
<summary>查看原文（41行）</summary>

```text
  list() {
    if (!fs.existsSync(this.backups)) return [];
    return fs
      .readdirSync(this.backups)
      .flatMap((id) => {
        if (!/^[0-9TZa-f-]{15,80}$/.test(id)) return [];
        const m = readJSON(path.join(this.backups, id, "manifest.json"));
        return m?.complete
          ? [
              {
                id,
                created_at: m.created_at,
                reason: m.reason,
                host_version: m.host_version,
                plugins: m.plugins.map((p) => ({
                  name: p.name,
                  version: p.version,
                })),
              },
            ]
          : [];
      })
      .sort((a, b) => b.created_at.localeCompare(a.created_at));
  }
  backup(reason = "manual") {
    return this.locked(async () => {
      const saved = this.snapshot(reason);
      this.prune();
      return saved;
    });
  }
  pruneLocked(options) {
    return this.locked(() => this.prune(options));
  }
  /** 当前备份占用（面板/CLI 展示用）。 */
  usage() {
    const list = this.list();
    let bytes = 0;
    for (const item of list) bytes += treeBytes(path.join(this.backups, item.id));
    const objects = treeBytes(this.objects);
    return { count: list.length, bytes: bytes + objects, snapshots: bytes, objects };
```

</details>

**依据 2 · 源码核查**：[lib/instance.js:304-325](https://github.com/kingcharleslzy-ai/dsh-purge/blob/a4e6c518c85876791612ec31b4816d25c0ccd6ae/lib/instance.js#L304-L325)

明确选择当前目标，目标不明不会用其他安装填补证据。

<details>
<summary>查看原文（22行）</summary>

```text
  // 显式选择器只负责「选中哪个实例」，选中之后落到哪个物理目标仍走原诊断链。
  // 直接 describe(raw) 会把 DSH_BASE 指向归档时的宿主留在 app.asar 里，于是
  // status/diagnose 读归档、selfcheck 读物理 app，两套依据打架。
  // 这里不放松选择（指错仍 resolved:false），也不回退扫描其它安装。
  const pinned = (raw, source) =>
    describe(diagnosticHost({ ...options, env, reader, diskReader: reader, aiBase: raw }) || raw, source);
  if (env.DSH_BASE && String(env.DSH_BASE).trim())
    return pinned(String(env.DSH_BASE).trim(), "DSH_BASE");
  if (env.PURGE_DSH_CLI && String(env.PURGE_DSH_CLI).trim()) {
    const cli = canonical(String(env.PURGE_DSH_CLI).trim(), reader);
    if (!reader.existsSync(cli))
      throw Error("PURGE_DSH_CLI 指向的文件不存在：" + cli);
    const pkg = packageAbove(cli, reader);
    if (!pkg) throw Error("PURGE_DSH_CLI 不在 @deepseek-ai/dsh 包内：" + cli);
    return pinned(installationOf(pkg), "PURGE_DSH_CLI");
  }
  const host = diagnosticHost({ ...options, env, reader });
  if (!host) return empty;
  // Partial or unreadable is still evidence about this selected installation.
  // Preserve its target, family and probe error just as for explicit selectors;
  // resolved remains false and no other installation is searched.
  return describe(host, "process-entry");
```

</details>

**依据 3 · 源码核查**：[lib/community.js:678-692](https://github.com/kingcharleslzy-ai/dsh-purge/blob/a4e6c518c85876791612ec31b4816d25c0ccd6ae/lib/community.js#L678-L692)

回滚后的重启与自动恢复失败仍需要人工处置。

<details>
<summary>查看原文（15行）</summary>

```text
        const cleanupWarnings = this.finishCleanup(checkpoint, id);
        return {
          ok: true,
          backup_id: safety.id,
          restored_id: id,
          restart_required: true,
          preserved_settings: true,
          cleanup_warnings: cleanupWarnings,
          note: (cleanupWarnings.length ? "清理未完成（" + cleanupWarnings.map(w => w.stage + ":" + w.code).join(", ") + "），残留已保留；安装结果已验证，不自动回滚。" : "") + "已回滚插件并恢复其启用入口；当前提示词、规则、连接设置及其他插件未覆盖。请手动退出并重新打开 DSH。",
        };
      } catch (error) {
        let recovery;
        try { this.beat?.(); checkpoint.restore(); recovery = "回滚前依赖、安装与清单已恢复"; }
        catch (restoreError) { recovery = "自动恢复未完成：" + restoreError.message; }
        throw Error(`回滚失败：${error.message}；${recovery}；备份 ${safety.id} 保留`);
```

</details>

**依据 4 · 源码核查**：[lib/community.js:719-736](https://github.com/kingcharleslzy-ai/dsh-purge/blob/a4e6c518c85876791612ec31b4816d25c0ccd6ae/lib/community.js#L719-L736)

升级关联检查点与真实安装版本校验。

<details>
<summary>查看原文（18行）</summary>

```text
      const checkpoint = checkpointProfile(this.profile, path.join(this.base, "install-recovery", before.id));
      try {
        this.beat?.();
        if (fromRelease) {
          // pnpm may re-resolve the old URL before processing "add <tgz>".
          // The existing checkpoint covers the manifest and lock on failure.
          const current = readJSON(manifestFile);
          if (current?.dependencies?.[PACKAGE] !== priorSpec) throw Error("升级前依赖已变化");
          current.dependencies[PACKAGE] = "file:" + path.relative(this.profile, file).split(path.sep).join("/");
          atomic(manifestFile, JSON.stringify(current, null, 2) + "\n");
        }
        await this.installer(file, this);
        this.beat?.();
        const installed = readJSON(path.join(this.profile, "node_modules", PACKAGE, "package.json"));
        if (installed?.name !== PACKAGE || installed.version !== expected.version) {
          throw Error(`Installed plugin mismatch: expected ${PACKAGE}@${expected.version}, found ${installed?.name || "missing"}@${installed?.version || "unknown"}; backup retained.`);
        }
        await this.verifier(this.profile, expected);
```

</details>

**依据 5 · 源码核查**：[lib/community.js:764-779](https://github.com/kingcharleslzy-ai/dsh-purge/blob/a4e6c518c85876791612ec31b4816d25c0ccd6ae/lib/community.js#L764-L779)

回执记载迁移和需重启，失败尝试恢复并保留原备份。

<details>
<summary>查看原文（16行）</summary>

```text
        const cleanupWarnings = this.finishCleanup(checkpoint, before.id);
        return {
          migrated_references: migration.changes.length,
          ok: true,
          backup_id: before.id,
          restart_required: true,
          preserved_settings: true,
          cleanup_warnings: cleanupWarnings,
          note: (cleanupWarnings.length ? "清理未完成（" + cleanupWarnings.map(w => w.stage + ":" + w.code).join(", ") + "），残留已保留；安装结果已验证，不自动回滚。" : "") + "安装完成。请手动退出并重新打开 DSH，然后在左侧「Purge → 状态」点『应用』写入宿主补丁（写入前自动备份）。",
        };
      } catch (e) {
        let recovery;
        try { this.beat?.(); checkpoint.restore(); recovery = "安装前依赖、安装与清单已恢复"; }
        catch (restoreError) { recovery = "自动恢复未完成：" + restoreError.message; }
        throw Error(`安装失败：${e.message}；${recovery}；原插件备份 ${before.id} 保留`);
      }
```

</details>

#### 缺口

- 缺少各平台重复维护、存储占用和备份恢复用时。
  **影响**：无法估计维护总成本或优势。
  **进一步探讨**：在隔离的普通配置维护场景记录只读诊断和手工核对各自用时，观察实际覆盖。
- 没有多宿主升级期间的额外空间或停机样本。
  **影响**：难以比较总体维护负担。
  **进一步探讨**：在无业务任务的副本记录各阶段的用时、存储与失败恢复结果。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 只读目标确认和恢复证据能否降低处置坏配置的时间？

**研究主题**：新假设与验证

#### 完整回答

可以验证在面板上并列展示所选实例、最近完整备份、预计需重启和重启后验明状态，是否减少拿错备份或误把回滚回执当成恢复完成。依据是现有实现已经保留部分宿主的探测失败、完整清单和需重启标志，仍需测量操作者是否能从中建立正确顺序。

对同一批隔离样例配置分别用现有状态与按目标聚合的状态，对照所选目标、标记完整的备份、有效配置和重新启动后的只读状态。统计误选目标、错误报告恢复与完成核对的时间。误判率不降，或者新增交互抵消人工核对收益，就不支持假设。避免在生产环境或需要改动宿主防护的任务做此对照。

#### 证据与依据

**依据 1 · 源码核查**：[lib/instance.js:282-302](https://github.com/kingcharleslzy-ai/dsh-purge/blob/a4e6c518c85876791612ec31b4816d25c0ccd6ae/lib/instance.js#L282-L302)

能明确显示目标及证据不足，适合分别展示。

<details>
<summary>查看原文（21行）</summary>

```text
    const probe = probeAiBase(base, reader);
    const resolved = probe.usable;
    // 目标目录存在但组件不全时，仍然把它交出去：让上层报「缺件」，
    // 而不是清成空串退回「未定位」。否则 status/diagnose 拿不到目标，
    // selfcheck 却会自己再解析出物理路径，三个 handler 各说各话。
    let present = false;
    try { present = reader.statSync(base).isDirectory(); } catch { present = false; }
    return {
      host: resolved || present ? base : "",
      candidate: base,
      source: resolved || present ? source : "unresolved",
      surface: hostSurface(base),
      family,
      resolved,
      reason: resolved
        ? ""
        : probe.reason === "unreadable"
          ? `${source} 指向的插件根无法读取（${probe.code || "IO 错误"}）：${probe.error}`
          : source + " 指向的目录不是有效插件根（需要 dsh-agent-instructions/lib）",
      probe: { reason: probe.reason, code: probe.code },
    };
```

</details>

**依据 2 · 源码核查**：[lib/community.js:378-396](https://github.com/kingcharleslzy-ai/dsh-purge/blob/a4e6c518c85876791612ec31b4816d25c0ccd6ae/lib/community.js#L378-L396)

完成清单可供与目标状态关联。

<details>
<summary>查看原文（19行）</summary>

```text
    return fs
      .readdirSync(this.backups)
      .flatMap((id) => {
        if (!/^[0-9TZa-f-]{15,80}$/.test(id)) return [];
        const m = readJSON(path.join(this.backups, id, "manifest.json"));
        return m?.complete
          ? [
              {
                id,
                created_at: m.created_at,
                reason: m.reason,
                host_version: m.host_version,
                plugins: m.plugins.map((p) => ({
                  name: p.name,
                  version: p.version,
                })),
              },
            ]
          : [];
```

</details>

**依据 3 · 源码核查**：[lib/community.js:678-686](https://github.com/kingcharleslzy-ai/dsh-purge/blob/a4e6c518c85876791612ec31b4816d25c0ccd6ae/lib/community.js#L678-L686)

回滚回执包含需要重启标记。

```text
        const cleanupWarnings = this.finishCleanup(checkpoint, id);
        return {
          ok: true,
          backup_id: safety.id,
          restored_id: id,
          restart_required: true,
          preserved_settings: true,
          cleanup_warnings: cleanupWarnings,
          note: (cleanupWarnings.length ? "清理未完成（" + cleanupWarnings.map(w => w.stage + ":" + w.code).join(", ") + "），残留已保留；安装结果已验证，不自动回滚。" : "") + "已回滚插件并恢复其启用入口；当前提示词、规则、连接设置及其他插件未覆盖。请手动退出并重新打开 DSH。",
```

#### 缺口

- 没有使用者实验或按故障类型的样本数据。
  **影响**：该方案还不能写成工作量节省。
  **进一步探讨**：用无害样例配置和隔离副本收集误选、遗漏及用时。

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
