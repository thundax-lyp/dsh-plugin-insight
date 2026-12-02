# dsh-m

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[06cf712](https://github.com/iasiv5/dsh-m/tree/06cf712fbfa1dd2e40d6a7ccc8345e2a5fb51805)

<!-- BEGIN META -->
[![GitHub ★ 36](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=36&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/iasiv5/dsh-m) [![npm 30d 45,909](https://img.shields.io/static/v1?label=npm+30d&message=45%2C909&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-m) [![最新发布 2026-11-30](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-30&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-m)
<!-- END META -->

> **功能**：在 DeepSeek Harness 浏览社区和精选插件目录，管理安装和升级，并提供 Agent 工具与独立命令。

> **亮点**：将目录、版本解析、变更和反馈放入同一 profile 路径，Web 安装保留精确完整性与构建批准边界，见 [Q01](#research-q01)、[Q02](#research-q02)、[Q03](#research-q03)。

> **主要限制**：构建许可、兼容性不明、装后守卫不可用、第三方副作用各有独立恢复范围，需要在目标环境核对，见 [Q02](#research-q02)、[Q03](#research-q03)、[Q04](#research-q04)。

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
  - [Q01 · 哪些用户会从同一市场管理目录与 profile 受益？](#detail-section-11)
  - [Q02 · 宿主信任路径及 Web 安装来源如何从请求传到事务？](#detail-section-12)
  - [Q03 · 脚本获批、安装终态和装后守卫怎样区分？](#detail-section-13)
  - [Q04 · 事务失败后能恢复什么，何时还要人工修复？](#detail-section-14)
  - [Q05 · 什么试用能决定是否引入市场？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：维护多个插件及来源的用户可以从同一入口查候选和已装版本，并对照实际 profile 状态。

直接使用 DSH 插件命令及官方界面，可减少目录和路由层，但需要自己整理来源、命令输出及版本信息。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 目录市场 | 查看社区和精选候选 | 目录信息仍需核对来源 |
| 插件变更 | 安装、更新或卸载 | 依赖 profile 及宿主实际执行能力 |
| 守卫和恢复 | 复核变更或回收失败 | 不覆盖外部脚本副作用 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH profile、可用宿主服务 | 是 | 安装目标及权限 | 拒绝或不能挂载界面 |
| 可信 registry、网络和明确版本 | 安装需要 | 判断身份、下载及核对 | 版本或完整性不可用就停止 |
| 官方 pluginManager | 某些分支需要 | 桌面委派 | 不可执行时明确拒绝 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 核对 | 用户选择来源和版本 | 用目标 profile 验证身份 |
| 事务 | 服务商检查、解析并执行 | 记录批准、锁定和提交状态 |
| 回查 | 检查实际加载及持久文件 | 恢复或人工修复仍需分别核对 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 兼容宿主与隔离 profile | 验证目录及目标 | 时间与费用未知 |
| 持续使用 | 拉取目录与安装包 | 核对批准、版本和重启 | 单位任务成本未知 |
| 失败恢复 | 快照及 frozen 检查 | 排查询问、残留及状态 | 外部副作用需要单独处理 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 市场与操作者入口 | 已接好目录和宿主 | 同任务节时 |
| 故障恢复 | 字节快照和依赖收敛条件 | 宿主重载或外部影响还原 |

> **思考**：构建许可、兼容性不明、装后守卫不可用、第三方副作用各有独立恢复范围，需要在目标环境核对，见 [Q02](#research-q02)、[Q03](#research-q03)、[Q04](#research-q04)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：将目录、版本解析、变更和反馈放入同一 profile 路径，Web 安装保留精确完整性与构建批准边界，见 [Q01](#research-q01)、[Q02](#research-q02)、[Q03](#research-q03)。

兼容宿主和真实安装动作分开处理，文件重读与依赖收敛是不同验收点。跨进程写入和安装副作用需要独立证据。

<a id="detail-section-5"></a>

### 1.4 主要限制

构建许可、兼容性不明、装后守卫不可用、第三方副作用各有独立恢复范围，需要在目标环境核对，见 [Q02](#research-q02)、[Q03](#research-q03)、[Q04](#research-q04)。

<a id="detail-section-6"></a>

### 1.5 使用建议

先使用临时 Web profile 安装一个已核实的包。若目标路径、持久许可或装后状态不能解释，停下来用官方界面或原生命令处理，见 [Q05](#research-q05)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持目录及管理入口、认证代际兼容和有条件的事务恢复。真实宿主、同任务成本及并发未验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、host.js、package.json、src/core/dsh-cli.ts、src/core/host-api.ts、src/core/market-mutation.ts、src/core/profile-transaction.ts、src/host.ts、src/tools.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核查固定根组件、Web 认证、Agent 安装路由、npm 主事务及兼容条件，未运行目标代码。
- 下一步：隔离测试 profile，比对允许和拒绝构建、取消、恢复与实际宿主版本。

**分析版本**

- **仓库**：[iasiv5/dsh-m](https://github.com/iasiv5/dsh-m)
- **版本号**：0.12.29（[固定提交 06cf712](https://github.com/iasiv5/dsh-m/tree/06cf712fbfa1dd2e40d6a7ccc8345e2a5fb51805)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

将锁定目标、构建许可、提交、守卫和实际宿主加载分别展示，并对照当前状态页的错误归因，见 [Q05](#research-q05)。

隔离测试 profile，比对允许和拒绝构建、取消、恢复与实际宿主版本。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 139 | 27098 | — | — | 663905 |
| .mjs | source | 27 | 3611 | 2732 | 716 | — |
| .js | source | 32 | 4412 | 2945 | 1282 | — |
| .ts | source | 56 | 20459 | 15722 | 3482 | — |
| .jsx | source | 12 | 4123 | 3326 | 701 | — |
| .mjs | test | 138 | 37478 | 32533 | 2451 | — |
| .mjs | example | 5 | 306 | 207 | 70 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/iasiv5/dsh-m/issues?q=is%3Aissue+is%3Aopen)

暂未获取：近30天新建、近30天关闭。

统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：什么条件下可用双目录及同一 profile 事务完成一个可查的安装，失败如何退出？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 哪些用户会从同一市场管理目录与 profile 受益？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

维护多个 DSH 插件来源的人可以使用社区和精选目录看候选，并从宿主设置、Agent 工具或独立 CLI 安装和管理插件。安装入口将 profile 名和目录传给事务或官方管理服务，避免把其他 profile 的文件当成本次目标。相比直接调用 DSH CLI，市场多提供目录和状态，但额外来源可能不可达，且 CLI 的存在不证明宿主扩展已启动。Web 工具分支还先通过执行能力门，无法直接执行时可委派 desktop 或拒绝；Agent 入口受会话工具开关。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:7-24](https://github.com/iasiv5/dsh-m/blob/06cf712fbfa1dd2e40d6a7ccc8345e2a5fb51805/package.json#L7-L24)

根入口、CLI 与打包边界。

<details>
<summary>查看原文（18行）</summary>

```text
  "type": "module",
  "main": "./host.js",
  "bin": {
    "dshm": "lib/cli.js"
  },
  "exports": {
    ".": "./host.js",
    "./client": "./lib/client.js",
    "./cordis.patch.yml": "./cordis.patch.yml",
    "./locale/*.json": "./locale/*.json",
    "./package.json": "./package.json"
  },
  "files": [
    "host.js",
    "lib",
    "cordis.patch.yml",
    "locale",
    "registry.json",
```

</details>

**依据 2 · 源码核查**：[src/host.ts:157-177](https://github.com/iasiv5/dsh-m/blob/06cf712fbfa1dd2e40d6a7ccc8345e2a5fb51805/src/host.ts#L157-L177)

同一 dispatcher 接上 profile 与 controller。

<details>
<summary>查看原文（21行）</summary>

```text
    serviceCtx = c // 0.9.8：webServer 注入回调的 hostCtx 是 pluginManager 的可见上下文（dsh-market 同款）
    const rejectRequest = createDelegatedTrustCheck(ctx)
    const handleApi = createApiDispatcher({
      controller,
      pkg,
      profile,
      deps: {
        scheduleRestart: restart,
        getService,
        ensureService,
        rejectRequest,
      },
    })
    server.register({
      kind: 'exact',
      path: '/dshm',
      auth: 'required',
      handler: (req, res, peer) => {
        void handleApi(req, res, peer)
      },
    })
```

</details>

**依据 3 · 源码核查**：[src/tools.ts:352-381](https://github.com/iasiv5/dsh-m/blob/06cf712fbfa1dd2e40d6a7ccc8345e2a5fb51805/src/tools.ts#L352-L381)

实际工具查目标、按 profile 路由并绑定写入对象。

<details>
<summary>查看原文（30行）</summary>

```text
    async execute(args) {
      const id = String(args.id || '').trim()
      if (!id) throw new Error('缺少收录 id')
      const version = typeof args.version === 'string' && args.version.trim() ? args.version.trim() : undefined
      const force = args.force === true
      // 0.9.0：desktop → 官方 pluginManager 委派（新包）；未知 profile → 结构化拒绝
      const desktopInstallArm = async () => {
        assertWriteAllowed(profile, 'install')
        // 0.9.8：补传服务解析 deps（此前漏传 → desktop 安装恒 no-manager，实机 2026-10-01）
        // issue #41：approvedBuilds 条件展开（空数组视为缺省，与 core :515 同构）——不传时 opts 形态零漂移
        return cloneJson(await m.desktopInstall(id, cfg, { version, forceIncompatible: force, namespace: 'host', profile: profile.name, profileDir: profile.dir, channel: 'host-tool', ...(Array.isArray(args.approvedBuilds) && args.approvedBuilds.length > 0 ? { approvedBuilds: args.approvedBuilds.map(String) } : {}) }, { getService: getService as never, ensureService: ensureService as never }))
      }
      if (profile.kind !== 'web') return desktopInstallArm()
      // ADR-0034（issue #65）：web 执行能力门——spawn 残局委派 desktop ops / 结构化拒绝（进事务前）
      const route = await routeGate({ getService: getService as never, ensureService: ensureService as never, op: 'install' })
      if (route.route === 'refuse') throw route.error
      if (route.route === 'delegate') return desktopInstallArm()
      try {
        // ADR-0030：web 分支补 profileDir/profileName（此前缺省落 webProfileDir()——issue #39 写路径错配）
        // 安全修订 sfind-5dbc…：web 路径同样消费 approvedBuilds 回显（needsBuildApproval 未遂后的重试通道）
        return cloneJson(await m.installFromRegistry(id, cfg, { version, forceIncompatible: force, namespace: 'host', channel: 'host-tool', ...(Array.isArray(args.approvedBuilds) && args.approvedBuilds.length > 0 ? { approvedBuilds: args.approvedBuilds.map(String) } : {}) }, { profileDir: profile.dir, profileName: profile.name }))
      } catch (err) {
        if (err instanceof InstallGuardError) {
          // 结构化 error result（M2 Task 3 ㉑-㉜）：不渲染「已安装」，无 force 通道；restartSafe 随结果携带
          return { ok: false, guard: true, message: err.message, ...err.toWire() }
        }
        throw err
      }
    },
  }), () => sessionToolsEnabled(cfg))
```

</details>

#### 缺口

- 不同主机上的切换与目录频率未实测
  **影响**：未能得出所有 DSH 用户都有价值
  **进一步探讨**：在目标 Web 与桌面分别核对目录和目标 profile

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 宿主信任路径及 Web 安装来源如何从请求传到事务？

**研究主题**：功能与机制、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

HTTP 路由以 required 认证注册。可获得旧代际宿主 connection.requestRejection 时原样委派；该方法不存在时，新代际走框架传入的已准入 peer 对象，peer 缺失或委派异常拒绝。Web npm 安装先捕获旧状态和是否可回退，歧义或不可恢复直接拒绝。解析明确版本和 dist integrity，缺失拒绝变更。兼容性预检发现不匹配需显式确认，查询失败为未知仍可进入事务。目录看到条目不能替代来源核验；真实信任边界取决于宿主框架生成 peer 的方式。

#### 证据与依据

**依据 1 · 源码核查**：[src/host.ts:157-177](https://github.com/iasiv5/dsh-m/blob/06cf712fbfa1dd2e40d6a7ccc8345e2a5fb51805/src/host.ts#L157-L177)

认证路由的 peer 随请求传到 dispatcher。

<details>
<summary>查看原文（21行）</summary>

```text
    serviceCtx = c // 0.9.8：webServer 注入回调的 hostCtx 是 pluginManager 的可见上下文（dsh-market 同款）
    const rejectRequest = createDelegatedTrustCheck(ctx)
    const handleApi = createApiDispatcher({
      controller,
      pkg,
      profile,
      deps: {
        scheduleRestart: restart,
        getService,
        ensureService,
        rejectRequest,
      },
    })
    server.register({
      kind: 'exact',
      path: '/dshm',
      auth: 'required',
      handler: (req, res, peer) => {
        void handleApi(req, res, peer)
      },
    })
```

</details>

**依据 2 · 源码核查**：[src/core/host-api.ts:70-99](https://github.com/iasiv5/dsh-m/blob/06cf712fbfa1dd2e40d6a7ccc8345e2a5fb51805/src/core/host-api.ts#L70-L99)

现行和兼容宿主信任分支。

<details>
<summary>查看原文（30行）</summary>

```text
export function createDelegatedTrustCheck(ctx: {
  get?: (name: string) => unknown
  logger?: { warn?: (message: unknown, err?: unknown) => void }
}): RequestTrustCheck {
  let warned = false
  const warnOnce = (err: unknown) => {
    if (warned) return
    warned = true
    ctx.logger?.warn?.('dsh-m: 官方 connection.requestRejection 不可用，/dshm 全入口 fail-closed 403（ADR-0005）')
    if (err) ctx.logger?.warn?.(err)
  }
  return (req, peer) => {
    try {
      const connection = ctx.get?.('connection') as
        | { requestRejection?: (r: { headers: IncomingMessage['headers'] }) => 401 | 403 | undefined }
        | undefined
      const reject = connection?.requestRejection
      if (typeof reject === 'function') {
        return reject.call(connection, { headers: req.headers }) ?? undefined
      }
      // 准入 peer 必须是对象（框架只会交付对象形态的已准入 peer）；null/false/0/''/NaN 等假值一律 fail-closed（ADR-0005 0.12.28）
      if (peer !== null && typeof peer === 'object') return undefined
      warnOnce(undefined)
      throw new TrustDelegationUnavailableError()
    } catch (err) {
      if (err instanceof TrustDelegationUnavailableError) throw err
      warnOnce(err)
      throw new TrustDelegationUnavailableError()
    }
  }
```

</details>

**依据 3 · 源码核查**：[src/core/market-mutation.ts:597-640](https://github.com/iasiv5/dsh-m/blob/06cf712fbfa1dd2e40d6a7ccc8345e2a5fb51805/src/core/market-mutation.ts#L597-L640)

原状态、来源与明确版本完整性检查及 peer 预检。

<details>
<summary>查看原文（44行）</summary>

```text
  if (entry.source === 'npm' && entry.npm) {
    const pkg = entry.npm
    // 变更前全量快照（unavailable → fail-closed，零写入）
    const pre = await capturePreMutationState(profileDir)
    if (pre.kind === 'unavailable') {
      throw new Error(`变更前状态捕获失败：${pre.reason}；拒绝安装（fail-closed）`)
    }
    // npm key 事务前已知：prior 派生与 restorable 检查在事务前完成
    // （issue #6 修法 B：投影形态包不受 lock integrity 判据约束，见 derivePrior 注）
    const prior = derivePrior(pre.snapshot, pkg, { generationProjected: isGenerationProjectionPkg(profileDir, pkg) })
    if (prior.kind === 'unavailable') {
      throw new Error(`prior 关联歧义：${prior.reason}；拒绝安装（fail-closed）`)
    }
    if (prior.kind === 'dependency' && !prior.state.restorable) {
      throw guardManualRequired(
        `「${pkg}」的原安装形态（${prior.state.sourceKind === 'other' ? 'link/file 等非 registry 来源' : 'pnpm-lock.yaml 未解析出该依赖的 integrity（键缺失或为别名/URL 等非 registry 写法）'}）无法自动回退，请先手动处理（卸载或修复后重试）；也可在官方宿主插件管理界面（Settings → Plugins）操作该插件`,
        [{ pkg, code: 'NO_DSH_MARKER', detail: `prior restorable:false（sourceKind=${prior.state.sourceKind}）` }],
      )
    }
    // npm：无论 latest 还是用户指定 exact，都先读取该精确版本的 dist metadata（事务外解析）
    let version: string
    let expectedIntegrity: string | undefined
    if (opts.version) {
      const meta = await d.npmVersion(pkg, opts.version, timeoutMs, opts.signal)
      version = meta.version
      expectedIntegrity = meta.integrity
    } else {
      const latest = await d.npmLatest(pkg, timeoutMs, opts.signal)
      version = latest.version
      expectedIntegrity = latest.integrity
    }
    if (!expectedIntegrity) throw new Error(`npm metadata 缺少 dist integrity：${pkg}@${version}，拒绝安装`)
    // peer 兼容预检（Task 11，事务外 metadata 阶段；force = 用户已确认风险）。
    // 预检自身的元数据读取失败（网络错/404）不拦安装——视为未检，安装事务自有失败语义。
    let compat: CompatIssue | null = null
    try {
      compat = await (deps?.precheck ?? precheckNpmCompat)(pkg, version, {
        timeoutMs,
        signal: opts.signal,
      })
    } catch {
      compat = null
    }
    if (compat !== null && opts.forceIncompatible !== true) throw new IncompatibleError(compat)
```

</details>

#### 缺口

- 不同宿主版本准入和缺服务拒绝未执行
  **影响**：不能从同一配置宣称覆盖桌面和 Web
  **进一步探讨**：分别在授权宿主检查接受、权限缺失和依赖不受支持的情况

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 脚本获批、安装终态和装后守卫怎样区分？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

Web 安装事务接收本次明确版本、integrity 和批准名称；读取 pnpm 暂挂构建名单，只有待决与显式批准的交集写入许可，无交集返回待批准。写入许可和模型工具传参需要宿主层持续约束，确认文本本身不是授权证明。安装的 post-commit 守卫若不可定会保留已提交状态并给出提醒；确认违反时才进入补偿。内置事务先验证写后依赖和锁档，不能把安装成功、装后守卫通过和插件真实加载混为一个结果。

#### 证据与依据

**依据 1 · 源码核查**：[src/tools.ts:352-379](https://github.com/iasiv5/dsh-m/blob/06cf712fbfa1dd2e40d6a7ccc8345e2a5fb51805/src/tools.ts#L352-L379)

Agent 写入工具实际转发批准的名单。

<details>
<summary>查看原文（28行）</summary>

```text
    async execute(args) {
      const id = String(args.id || '').trim()
      if (!id) throw new Error('缺少收录 id')
      const version = typeof args.version === 'string' && args.version.trim() ? args.version.trim() : undefined
      const force = args.force === true
      // 0.9.0：desktop → 官方 pluginManager 委派（新包）；未知 profile → 结构化拒绝
      const desktopInstallArm = async () => {
        assertWriteAllowed(profile, 'install')
        // 0.9.8：补传服务解析 deps（此前漏传 → desktop 安装恒 no-manager，实机 2026-10-01）
        // issue #41：approvedBuilds 条件展开（空数组视为缺省，与 core :515 同构）——不传时 opts 形态零漂移
        return cloneJson(await m.desktopInstall(id, cfg, { version, forceIncompatible: force, namespace: 'host', profile: profile.name, profileDir: profile.dir, channel: 'host-tool', ...(Array.isArray(args.approvedBuilds) && args.approvedBuilds.length > 0 ? { approvedBuilds: args.approvedBuilds.map(String) } : {}) }, { getService: getService as never, ensureService: ensureService as never }))
      }
      if (profile.kind !== 'web') return desktopInstallArm()
      // ADR-0034（issue #65）：web 执行能力门——spawn 残局委派 desktop ops / 结构化拒绝（进事务前）
      const route = await routeGate({ getService: getService as never, ensureService: ensureService as never, op: 'install' })
      if (route.route === 'refuse') throw route.error
      if (route.route === 'delegate') return desktopInstallArm()
      try {
        // ADR-0030：web 分支补 profileDir/profileName（此前缺省落 webProfileDir()——issue #39 写路径错配）
        // 安全修订 sfind-5dbc…：web 路径同样消费 approvedBuilds 回显（needsBuildApproval 未遂后的重试通道）
        return cloneJson(await m.installFromRegistry(id, cfg, { version, forceIncompatible: force, namespace: 'host', channel: 'host-tool', ...(Array.isArray(args.approvedBuilds) && args.approvedBuilds.length > 0 ? { approvedBuilds: args.approvedBuilds.map(String) } : {}) }, { profileDir: profile.dir, profileName: profile.name }))
      } catch (err) {
        if (err instanceof InstallGuardError) {
          // 结构化 error result（M2 Task 3 ㉑-㉜）：不渲染「已安装」，无 force 通道；restartSafe 随结果携带
          return { ok: false, guard: true, message: err.message, ...err.toWire() }
        }
        throw err
      }
```

</details>

**依据 2 · 源码核查**：[src/core/dsh-cli.ts:495-515](https://github.com/iasiv5/dsh-m/blob/06cf712fbfa1dd2e40d6a7ccc8345e2a5fb51805/src/core/dsh-cli.ts#L495-L515)

待决与批准取交集、持久写入；构建文件可能与外部操作并发。

<details>
<summary>查看原文（21行）</summary>

```text
 * 写入失败 throw（ladder 的 Y2 契约转换为 hard-fail 结果）。
 * 已知风险（不加锁）：官方 approveBuilds 前提是 caller 持 manifest 锁；dsh-m 只有
 * 进程内 FIFO，与官方 UI 并发安装时有低概率写竞态，相关整单失败走既有回滚语义。
 */
function writePreciseBuilds(profileDirectory: string, approvedBuilds?: readonly string[]): BuildApprovalDecision {
  const file = join(profileDirectory, 'pnpm-workspace.yaml')
  let yaml = ''
  try {
    yaml = readFileSync(file, 'utf8')
  } catch {
    /* 文件缺失 → pending 名单为空 → 走请示 */
  }
  const pending = readPendingBuilds(yaml)
  const approved = Array.isArray(approvedBuilds) ? approvedBuilds.filter((n): n is string => typeof n === 'string') : []
  const toWrite = pending.filter((name) => approved.includes(name))
  if (toWrite.length > 0) {
    mkdirSync(profileDirectory, { recursive: true })
    writeFileSync(file, applyPreciseBuilds(yaml, toWrite))
    return { approvals: toWrite, needsApproval: false, pendingBuilds: [] }
  }
  return { approvals: [], needsApproval: true, pendingBuilds: pending }
```

</details>

**依据 3 · 源码核查**：[src/core/profile-transaction.ts:842-875](https://github.com/iasiv5/dsh-m/blob/06cf712fbfa1dd2e40d6a7ccc8345e2a5fb51805/src/core/profile-transaction.ts#L842-L875)

核查安装后状态、回滚及提交时点。

<details>
<summary>查看原文（34行）</summary>

```text
  try {
    const addOut = await addWithLagRetry(req, spec, d, heal)
    if (req.signal?.aborted) {
      return await rollbackAndConverge(d, req.kind, abortedFailure('安装过程中已取消'), heal, snapshots, req.pkg)
    }
    if (addOut.class !== 'ok') {
      const failure = addFailureOf(addOut, { withRetryableLag: true, signal: req.signal })
      return await rollbackAndConverge(d, req.kind, failure, heal, snapshots, req.pkg)
    }

    // verify 相（严格读取；首次）
    await verifyNpmCommitState(req, d, heal, true)

    // B1（成功路径）：安装链丢 manifest 顶层键 → 快照找回 + frozen 复验（复验失败 fail-closed 进回滚）
    const restoredKeys = await restoreManifestKeys(d.profileDir, snapshots[0])
    if (restoredKeys) {
      heal.push({ code: 'B1_MANIFEST_KEYS_RESTORED', note: `安装链丢失了 manifest 顶层键（${restoredKeys.join(', ')}），已从安装前快照找回` })
      const conv = await frozenConvergeLadder(d, heal)
      if (conv.class !== 'ok') {
        heal.push({ code: 'B1_FROZEN_REVERIFY_FAILED', note: `frozen 复验未通过：${conv.output}` })
        throw new DomainFailure({ code: 'POST_MUTATION_CONVERGENCE_FAILED', note: `B1 找回 manifest 键后 frozen 复验失败：${conv.output}` })
      }
      // R3：B1/B2 可能受控改写了 manifest/lockfile——提交前对最终状态重新执行完整验证
      await verifyNpmCommitState(req, d, heal, false)
    }

    if (req.signal?.aborted) {
      return await rollbackAndConverge(d, req.kind, abortedFailure('提交前已取消'), heal, snapshots, req.pkg)
    }
    return committed(req.kind, heal, addOut.output, {
      pkg: req.pkg,
      spec,
      version: req.version,
      buildApprovals: addOut.buildApprovals ?? [],
```

</details>

**依据 4 · 源码核查**：[src/core/market-mutation.ts:660-697](https://github.com/iasiv5/dsh-m/blob/06cf712fbfa1dd2e40d6a7ccc8345e2a5fb51805/src/core/market-mutation.ts#L660-L697)

装后守卫不可用或违规两条不同结果。

<details>
<summary>查看原文（38行）</summary>

```text
    // 装后守卫（session 区间内；fail-open 仅限结论不可定）
    const guard = await verifyInstalledAdditions({
      profileDir,
      addedPkgs: [result.pkg ?? pkg],
      ...(prior.kind === 'dependency' ? { priorPkgs: [pkg] } : {}),
    })
    if (guard.unavailable.length > 0) {
      // 0.9.20 ①：事务已 committed（守卫不可定 fail-open 亦是成功态）→ 定向作废该条目 latest 缓存
      invalidateLatestForEntry(opts.namespace, entry)
      return {
        id: entry.id,
        pkg: result.pkg ?? pkg,
        spec: result.spec ?? `${pkg}@${version}`,
        version: result.version ?? version,
        buildApprovals: result.buildApprovals ?? [],
        fallbackAllBuilds: result.fallbackAllBuilds === true,
        ...(result.bundleWarning ? { bundleWarning: result.bundleWarning } : {}),
        compat: compat ?? null,
        needsRestart: true,
        output: result.output,
        healActions: result.healActions,
        guardWarning: `装后守卫不可用（${guard.unavailable.map((u) => u.reason).slice(0, 2).join('；')}），未执行三项检查——如异常请人工核查`,
      }
    }
    if (!guard.ok) {
      await throwCompensated({
        pkg: result.pkg ?? pkg,
        guard,
        deps: deps?.transaction,
        evidence: {
          source: 'npm',
          // manifestSpec = 安装后 manifest deps 值（pnpm add 写入裸 version）；validate 对当前 manifest 实读比对
          manifestSpec: result.version ?? version,
          resolvedVersion: result.version ?? version,
          integrity: expectedIntegrity ?? '',
        },
        prior,
      })
```

</details>

#### 缺口

- 实际宿主对 Agent 传参的审批及独立进程并发仍需核对
  **影响**：不能用构建许可交集代替实际授权机制或主机验收
  **进一步探讨**：在临时 profile 审查审批界面和批准列表并核对最终写入

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 事务失败后能恢复什么，何时还要人工修复？

**研究主题**：工程质量与复用、效果与总成本、缺陷与关键质疑

#### 完整回答

npm 安装在提交前被取消、命令失败或验证异常时进入回滚。先还原三份快照并重读比对，再 frozen 校验依赖；两步通过才标回滚收敛。只在原来不存在的目标上可尝试补移除，仍要确认已移除并重新收敛；无法完成返回人工修复。该范围不能恢复脚本写到外部的文件或联网副作用，市场自己的进程内调度也不能独占官方界面等其他写入者。首次接好兼容宿主和可信目录、常态复核来源和版本、失败核对状态以及恢复都需人工时间，费用未知。

#### 证据与依据

**依据 1 · 源码核查**：[src/core/profile-transaction.ts:545-574](https://github.com/iasiv5/dsh-m/blob/06cf712fbfa1dd2e40d6a7ccc8345e2a5fb51805/src/core/profile-transaction.ts#L545-L574)

快照重读/frozen 有独立判据。

<details>
<summary>查看原文（30行）</summary>

```text
  // 阶段一：字节还原 + 重读比对验证
  let restoreVerified = false
  let restoreErr: unknown = null
  let restoreMismatch = false
  try {
    await restoreSnapshots(snapshots)
    await assertRestoredBytes(snapshots)
    restoreVerified = true
    heal.push({ code: 'ROLLBACK_BYTES_RESTORED', note: '三文件已按快照逐字节还原并重读复验' })
  } catch (err) {
    restoreErr = err
    restoreMismatch = err instanceof RestoreVerifyMismatch
    if (restoreMismatch) {
      heal.push({ code: 'ROLLBACK_VERIFY_FAILED', note: `还原后重读比对不一致：${errText(err)}` })
    }
  }

  // 阶段二：frozen 收敛阶梯（仅在字节还原验证通过后才有意义；R2：异常→manual-repair）
  if (restoreVerified) {
    let conv: RunnerOutcome
    try {
      conv = await frozenConvergeLadder(d, heal)
    } catch (err) {
      return manualRepair(kind, healSuffixNote(`回滚收敛异常：${errText(err)}`), heal, errText(err), true)
    }
    if (conv.class === 'ok') {
      heal.push({ code: 'ROLLBACK_CONVERGED_FROZEN', note: '回滚后 frozen 校验一致' })
      return rolledBack(kind, failure, heal, conv.output)
    }
    // 收敛失败 → originallyAbsent 补移除兜底（移除成功 ≠ 收敛已证，需复验）
```

</details>

**依据 2 · 源码核查**：[src/core/profile-transaction.ts:575-593](https://github.com/iasiv5/dsh-m/blob/06cf712fbfa1dd2e40d6a7ccc8345e2a5fb51805/src/core/profile-transaction.ts#L575-L593)

补移除只针对原本不存在的对象且需再验证。

<details>
<summary>查看原文（19行）</summary>

```text
    if (fallbackRemovePkg !== undefined && originallyAbsent(fallbackRemovePkg, snapshots)) {
      let rm: RunnerOutcome
      try {
        rm = await d.runner.remove(fallbackRemovePkg)
      } catch (rmErr) {
        return manualRepair(kind, healSuffixNote(`${conv.output}；移除 ${fallbackRemovePkg} 也失败（${errText(rmErr)}）`), heal, conv.output, true)
      }
      if (rm.class !== 'ok') {
        return manualRepair(kind, healSuffixNote(`${conv.output}；移除 ${fallbackRemovePkg} 也失败（${rm.output}）`), heal, conv.output, true)
      }
      heal.push({ code: 'ROLLBACK_FALLBACK_REMOVED', note: `恢复安装失败，已补移除原不存在的依赖 ${fallbackRemovePkg}` })
      // R1：严格 verify gone + 再跑一次 frozen 收敛，通过才允许 rolled-back
      try {
        const depsNow = await strictReadDeps(d)
        if (fallbackRemovePkg in depsNow) {
          return manualRepair(kind, healSuffixNote(`${conv.output}；补移除 ${fallbackRemovePkg} 后依赖仍存在`), heal, conv.output, true)
        }
        const reconverge = await frozenConvergeLadder(d, heal)
        if (reconverge.class === 'ok') {
```

</details>

**依据 3 · 源码核查**：[src/core/profile-transaction.ts:842-870](https://github.com/iasiv5/dsh-m/blob/06cf712fbfa1dd2e40d6a7ccc8345e2a5fb51805/src/core/profile-transaction.ts#L842-L870)

取消和安装失败的实际回滚调用。

<details>
<summary>查看原文（29行）</summary>

```text
  try {
    const addOut = await addWithLagRetry(req, spec, d, heal)
    if (req.signal?.aborted) {
      return await rollbackAndConverge(d, req.kind, abortedFailure('安装过程中已取消'), heal, snapshots, req.pkg)
    }
    if (addOut.class !== 'ok') {
      const failure = addFailureOf(addOut, { withRetryableLag: true, signal: req.signal })
      return await rollbackAndConverge(d, req.kind, failure, heal, snapshots, req.pkg)
    }

    // verify 相（严格读取；首次）
    await verifyNpmCommitState(req, d, heal, true)

    // B1（成功路径）：安装链丢 manifest 顶层键 → 快照找回 + frozen 复验（复验失败 fail-closed 进回滚）
    const restoredKeys = await restoreManifestKeys(d.profileDir, snapshots[0])
    if (restoredKeys) {
      heal.push({ code: 'B1_MANIFEST_KEYS_RESTORED', note: `安装链丢失了 manifest 顶层键（${restoredKeys.join(', ')}），已从安装前快照找回` })
      const conv = await frozenConvergeLadder(d, heal)
      if (conv.class !== 'ok') {
        heal.push({ code: 'B1_FROZEN_REVERIFY_FAILED', note: `frozen 复验未通过：${conv.output}` })
        throw new DomainFailure({ code: 'POST_MUTATION_CONVERGENCE_FAILED', note: `B1 找回 manifest 键后 frozen 复验失败：${conv.output}` })
      }
      // R3：B1/B2 可能受控改写了 manifest/lockfile——提交前对最终状态重新执行完整验证
      await verifyNpmCommitState(req, d, heal, false)
    }

    if (req.signal?.aborted) {
      return await rollbackAndConverge(d, req.kind, abortedFailure('提交前已取消'), heal, snapshots, req.pkg)
    }
```

</details>

**依据 4 · 源码核查**：[src/core/dsh-cli.ts:495-498](https://github.com/iasiv5/dsh-m/blob/06cf712fbfa1dd2e40d6a7ccc8345e2a5fb51805/src/core/dsh-cli.ts#L495-L498)

作者注明许可写入和其他客户端之间的竞态边界。

```text
 * 写入失败 throw（ladder 的 Y2 契约转换为 hard-fail 结果）。
 * 已知风险（不加锁）：官方 approveBuilds 前提是 caller 持 manifest 锁；dsh-m 只有
 * 进程内 FIFO，与官方 UI 并发安装时有低概率写竞态，相关整单失败走既有回滚语义。
 */
```

#### 缺口

- 跨进程写入及真实脚本副作用未测
  **影响**：无法把 rolled-back 视为全系统恢复
  **进一步探讨**：用无副作用的测试包在单独 profile 核对取消、文件及实际加载

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 什么试用能决定是否引入市场？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

有多个来源且常需要复查变更的人，可在临时 Web profile 操作一个已核实包，对照直用 DSH CLI 并记录来源确认、批准名单、待重启提示与重启后版本。遇到目录身份不明、守卫不可用或无法解释的许可写入时，不扩大使用。假设在动作前展示已锁版本和待决许可、在动作后单列写入、守卫及实际加载，可减少把单一成功徽标当验收的错误。若对照中误判未减少且耗时增加，应维持原流程。

#### 证据与依据

**依据 1 · 源码核查**：[src/core/market-mutation.ts:616-658](https://github.com/iasiv5/dsh-m/blob/06cf712fbfa1dd2e40d6a7ccc8345e2a5fb51805/src/core/market-mutation.ts#L616-L658)

锁定版本、提交及待构建确认的可观测步骤。

<details>
<summary>查看原文（43行）</summary>

```text
    // npm：无论 latest 还是用户指定 exact，都先读取该精确版本的 dist metadata（事务外解析）
    let version: string
    let expectedIntegrity: string | undefined
    if (opts.version) {
      const meta = await d.npmVersion(pkg, opts.version, timeoutMs, opts.signal)
      version = meta.version
      expectedIntegrity = meta.integrity
    } else {
      const latest = await d.npmLatest(pkg, timeoutMs, opts.signal)
      version = latest.version
      expectedIntegrity = latest.integrity
    }
    if (!expectedIntegrity) throw new Error(`npm metadata 缺少 dist integrity：${pkg}@${version}，拒绝安装`)
    // peer 兼容预检（Task 11，事务外 metadata 阶段；force = 用户已确认风险）。
    // 预检自身的元数据读取失败（网络错/404）不拦安装——视为未检，安装事务自有失败语义。
    let compat: CompatIssue | null = null
    try {
      compat = await (deps?.precheck ?? precheckNpmCompat)(pkg, version, {
        timeoutMs,
        signal: opts.signal,
      })
    } catch {
      compat = null
    }
    if (compat !== null && opts.forceIncompatible !== true) throw new IncompatibleError(compat)
    // 生产预热绑定：未注入时 B3 用 makeNpmWarmPackument（保留 timeout/signal、失败吞错）
    const result = await runProfileTransaction(
      { kind: 'install-npm', pkg, version, integrity: expectedIntegrity, signal: opts.signal },
      {
        ...deps?.transaction,
        // ADR-0030 / 评审 F1：profileDir 必须与 profileName 一并并入——只并名字会让事务
        // 快照/回滚落 webProfileDir() 而 dsh 子进程按 --profile 写目标目录（跨目录原子性破碎）。
        profileDir,
        profileName,
        warmPackument: deps?.transaction?.warmPackument ?? makeNpmWarmPackument(timeoutMs),
        // 安全修订 sfind-5dbc…：已获用户确认的构建包名回显（ladder 只对回显项写 allowBuilds）
        ...(opts.approvedBuilds !== undefined ? { approvedBuilds: opts.approvedBuilds } : {}),
      },
    )
    if (!result.ok) {
      const pending = buildApprovalPendingOf(result, entry.id, pkg, `${pkg}@${version}`)
      if (pending !== null) return pending
      throw new TransactionError(result)
```

</details>

**依据 2 · 源码核查**：[src/core/market-mutation.ts:666-682](https://github.com/iasiv5/dsh-m/blob/06cf712fbfa1dd2e40d6a7ccc8345e2a5fb51805/src/core/market-mutation.ts#L666-L682)

成功态仍可带守卫不可用提醒。

<details>
<summary>查看原文（17行）</summary>

```text
    if (guard.unavailable.length > 0) {
      // 0.9.20 ①：事务已 committed（守卫不可定 fail-open 亦是成功态）→ 定向作废该条目 latest 缓存
      invalidateLatestForEntry(opts.namespace, entry)
      return {
        id: entry.id,
        pkg: result.pkg ?? pkg,
        spec: result.spec ?? `${pkg}@${version}`,
        version: result.version ?? version,
        buildApprovals: result.buildApprovals ?? [],
        fallbackAllBuilds: result.fallbackAllBuilds === true,
        ...(result.bundleWarning ? { bundleWarning: result.bundleWarning } : {}),
        compat: compat ?? null,
        needsRestart: true,
        output: result.output,
        healActions: result.healActions,
        guardWarning: `装后守卫不可用（${guard.unavailable.map((u) => u.reason).slice(0, 2).join('；')}），未执行三项检查——如异常请人工核查`,
      }
```

</details>

**依据 3 · 源码核查**：[src/core/profile-transaction.ts:545-572](https://github.com/iasiv5/dsh-m/blob/06cf712fbfa1dd2e40d6a7ccc8345e2a5fb51805/src/core/profile-transaction.ts#L545-L572)

失败结果需要两类独立检查。

<details>
<summary>查看原文（28行）</summary>

```text
  // 阶段一：字节还原 + 重读比对验证
  let restoreVerified = false
  let restoreErr: unknown = null
  let restoreMismatch = false
  try {
    await restoreSnapshots(snapshots)
    await assertRestoredBytes(snapshots)
    restoreVerified = true
    heal.push({ code: 'ROLLBACK_BYTES_RESTORED', note: '三文件已按快照逐字节还原并重读复验' })
  } catch (err) {
    restoreErr = err
    restoreMismatch = err instanceof RestoreVerifyMismatch
    if (restoreMismatch) {
      heal.push({ code: 'ROLLBACK_VERIFY_FAILED', note: `还原后重读比对不一致：${errText(err)}` })
    }
  }

  // 阶段二：frozen 收敛阶梯（仅在字节还原验证通过后才有意义；R2：异常→manual-repair）
  if (restoreVerified) {
    let conv: RunnerOutcome
    try {
      conv = await frozenConvergeLadder(d, heal)
    } catch (err) {
      return manualRepair(kind, healSuffixNote(`回滚收敛异常：${errText(err)}`), heal, errText(err), true)
    }
    if (conv.class === 'ok') {
      heal.push({ code: 'ROLLBACK_CONVERGED_FROZEN', note: '回滚后 frozen 校验一致' })
      return rolledBack(kind, failure, heal, conv.output)
```

</details>

#### 缺口

- 真实节时、管理员采用成本、workspace 恢复效果未知
  **影响**：无法给持续采用或替换判断
  **进一步探讨**：同目标同版本对照官方操作与市场，记录实装、失败和退出成本

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
