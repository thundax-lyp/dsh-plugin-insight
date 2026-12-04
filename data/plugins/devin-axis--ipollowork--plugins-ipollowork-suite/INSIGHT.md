# @ipollo/dsh-suite

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)

源码版本：[707ddcf](https://github.com/Devin-AXIS/iPolloWork/tree/707ddcf3cbf84ff1da00148bb2edc4d19ffd37fb/plugins/ipollowork-suite)

<!-- BEGIN META -->
[![GitHub ★ 7,563](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=7%2C563&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Devin-AXIS/iPolloWork) [![npm 30d 762](https://img.shields.io/static/v1?label=npm+30d&message=762&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@ipollo/dsh-suite) [![最新发布 2026-11-16](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-16&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@ipollo/dsh-suite)
<!-- END META -->

> **功能**：为 DeepSeek Harness 提供 iPolloWork 主题、精选插件目录、账户连接和组织功能，并挂载多项项目模块。

> **亮点**：用一个可挂载 bundle 把精选市场、主题和可选账户入口接入 DSH，复用原生库存、凭据与服务。见 [Q01](#research-q01) 和 [Q03](#research-q03)。

> **主要限制**：本地目录可展示而安装库存尚未准备，账号登录也不代表其模型、组织或云运行可用。见 [Q02](#research-q02) 和 [Q03](#research-q03)。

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
  - [Q01 · 谁需要在原生 DSH 里使用套件而不是整个工作台？](#detail-section-11)
  - [Q02 · 市场发现和实际安装之间有哪些动作与版本检查？](#detail-section-12)
  - [Q03 · 账户、组织连接与可选云能力怎么分开？](#detail-section-13)
  - [Q04 · 怎样把试用限制在可退出的范围？](#detail-section-14)
  - [Q05 · 展示候选、归档校验和原生启用的独立回执是否有效？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已有匹配 DSH 的成员可在独立 profile 看套件外观和本地精选目录，保留原生执行。见 [Q01](#research-q01)。

原生 DSH 可独立浏览和安装插件；整套 iPolloWork 桌面则属于不同运行产品。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 精选插件目录 | 看候选并与宿主库存对照 | 归档可用不等于启用 |
| 主题 | 替换 DSH 的部分品牌和设置入口 | 依赖相应宿主 UI 服务 |
| 账户入口 | 授权并刷新部分组织能力 | 真实账号和服务需另验 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 匹配 DSH 及 Node | 是 | 原生宿主与 UI 服务 | 不能依赖兼容声明外的运行 |
| 本地精选目录 | 试用 | 不登录访问候选 | 读取失败时使用原生入口 |
| 实际组织账户 | 按功能 | 线上账号和服务 | 本次试用不使用 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 隔离 | 保留原 profile，单独核对构建及版本 | 仅离线或无真实账号 |
| 查看 | 比较本地市场与原生库存 | 明确候选、归档及启用 |
| 结束 | 退出套件回原生环境 | 状态有分歧则核对原生管理器 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 匹配运行时和固定制品 | 复核安装路径及默认功能 | 时长未知 |
| 持续使用 | 可选账户、网络和模型资源 | 维护组织权限与宿主依赖 | 实际费用未测 |
| 恢复退出 | 本地配置副本 | 重启并核对原生状态 | 恢复工时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 目录与库存对照 | 读取固定目录与宿主库存 | 真实采用与安装成功 |
| 账户授权分层 | 凭据与服务刷新分开 | 单位业务效果 |
| 安全退出 | 有本地断开和原生管理器路径 | 真实组织侧撤销 |

> **思考**：本地目录可展示而安装库存尚未准备，账号登录也不代表其模型、组织或云运行可用。见 [Q02](#research-q02) 和 [Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：用一个可挂载 bundle 把精选市场、主题和可选账户入口接入 DSH，复用原生库存、凭据与服务。见 [Q01](#research-q01) 和 [Q03](#research-q03)。

用实际市场状态和摘要约束归档，再使用宿主库存读回版本。账户相关服务按依赖与开关分别挂接。

<a id="detail-section-5"></a>

### 1.4 主要限制

本地目录可展示而安装库存尚未准备，账号登录也不代表其模型、组织或云运行可用。见 [Q02](#research-q02) 和 [Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

独立配置内仅查看本地市场和主题，不登录实际组织账号，不安装或升级目录中的插件。出现设置或状态变化需求时返回原生管理器。见 [Q04](#research-q04)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

确认固定子包与实际宿主、市场和账户主链路，未逐项核对附带模块或进行运行验收。

- 已检查：作者 README、包清单、源码路径 plugins/ipollowork-suite/package.json、plugins/ipollowork-suite/cordis.patch.yml、plugins/ipollowork-suite/src/client/index.tsx、plugins/ipollowork-suite/README.md、plugins/ipollowork-suite/src/host/index.ts、plugins/ipollowork-suite/src/host/market-releases.ts、plugins/ipollowork-suite/src/host/account.ts 及固定范围 inventory；组件：plugins/ipollowork-suite。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：纠正到具体 DSH Suite 子包。关注本地目录、主题接入及账户范围，不将真实企业服务、协作项目、IM、其他子模块和云端执行视为已验收。
- 下一步：有授权时用固定公开包和隔离 profile 对照本地目录、原生库存和只读退回。

**分析版本**

- **仓库**：[Devin-AXIS/iPolloWork](https://github.com/Devin-AXIS/iPolloWork)
- **版本号**：0.1.55（[固定提交 707ddcf](https://github.com/Devin-AXIS/iPolloWork/tree/707ddcf3cbf84ff1da00148bb2edc4d19ffd37fb)）
- **版本日期**：2026-12-03（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可比较有无绑定候选版本的回执时用户能否准确辨别缓存、安装与启用。见 [Q05](#research-q05)。

有授权时用固定公开包和隔离 profile 对照本地目录、原生库存和只读退回。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 23 | 900 | — | — | 27243 |
| .mjs | source | 8 | 329 | 313 | 13 | — |
| .ts | source | 131 | 18200 | 16267 | 1466 | — |
| .tsx | source | 57 | 11795 | 10887 | 645 | — |
| .ts | test | 61 | 5984 | 5727 | 199 | — |
| .mjs | test | 30 | 2398 | 2294 | 35 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-04），可前往 [GitHub Issues](https://github.com/Devin-AXIS/iPolloWork/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：iPolloWork DSH Suite 如何在原生宿主呈现精选目录、主题和可选账户，实际运行和授权边界如何复核？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 谁需要在原生 DSH 里使用套件而不是整个工作台？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

已有 DSH 的团队成员，想保留原生会话执行和插件管理，同时使用套件主题、精选目录与受许可的账户入口，可以评估这个独立子包。原办法是在宿主自有插件页浏览单独索引，或改用 iPolloWork 整套桌面。固定 bundle 禁用两个原账户入口并挂自己的套件、原生共享及项目相关模块，客户端在插件页面注册自己的一栏。旧研究根身份对照的是工作台如何代理 DSH 会话和投影文件；目前这个子包直接由 DSH 装载，执行仍是宿主职责，根工作台的结果投影和远控结论不能自动转入。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/ipollowork-suite/cordis.patch.yml:1-26](https://github.com/Devin-AXIS/iPolloWork/blob/707ddcf3cbf84ff1da00148bb2edc4d19ffd37fb/plugins/ipollowork-suite/cordis.patch.yml#L1-L26)

实际替换两条账户设置行并加载套件相关模块。

<details>
<summary>查看原文（26行）</summary>

```text
- id: ui-settings-account
  disabled: true
- id: ui-account-notifications
  disabled: true
- insert:
    - id: ipollowork-onboarding
      name: '@ipollo/dsh-suite/onboarding'
    - id: liveshare-share-host
      name: '@deepseek-ai/dsh-experimental-liveshare'
      config: {}
    - id: ipollowork-suite
      name: '@ipollo/dsh-suite'
    - id: ipollowork-agents
      name: '@ipollo/dsh-suite/agents'
    - id: ipollo-notification-center
      name: './lib/subplugins/notification-center/host.js'
    - id: ipollo-collaboration-board
      name: './lib/subplugins/collaboration-board/host.js'
    - id: ipollo-project-files
      name: './lib/subplugins/project-files/host.js'
    - id: ipollo-custom-appearance
      name: './lib/subplugins/custom-appearance/host.js'
    - id: ipollowork-im
      name: '@ipollo/dsh-suite/im'
    - id: ipollowork-app-data
      name: '@ipollo/dsh-suite/app-data'
```

</details>

**依据 2 · 源码核查**：[plugins/ipollowork-suite/src/client/index.tsx:65-77](https://github.com/Devin-AXIS/iPolloWork/blob/707ddcf3cbf84ff1da00148bb2edc4d19ffd37fb/plugins/ipollowork-suite/src/client/index.tsx#L65-L77)

市场页通过原生插件槽注册。

<details>
<summary>查看原文（13行）</summary>

```text
    mountAddPlugin(scope, installation.openManual)
    scope.effect(() => scope.remote.$on('plugin-manager/changed', installation.invalidate), 'ipollowork-market: bundle changes')
    scope.effect(() => scope.remote.$on('plugin-manager/install-state', installation.progress), 'ipollowork-market: install progress')
    scope.effect(() => scope.remote.$on('credentials/record-updated', installation.invalidate), 'ipollowork-market: account changes')
    scope.effect(() => scope.on('connection/reset', installation.invalidate), 'ipollowork-market: reconnect')
    scope.slots.inject('shell.overlay', () => scope.slots.register({
      name: 'shell.overlay', id: 'ipollowork-market-install', inject: () => ({ installation, hooks: { labels } }),
    }, MarketInstallDialog))
    if (info.market) scope.slots.inject('plugins.tab', () => scope.slots.register({ name: 'plugins.tab', id: 'ipollowork-market', order: -10, label: () => copy(ctx).market,
      inject: () => ({
        load, installation, hooks: { labels }, language: () => language(ctx), organizationCall: info.account ? request : undefined,
        discover: async (source: string) => (await request<{ entries: MarketEntry[] }>('/catalog/discover', { method: 'POST', body: JSON.stringify({ source, language: language(ctx) }) })).entries,
        add: (entry: MarketEntry) => request<void>('/catalog/plugins', { method: 'POST', body: JSON.stringify(entry) }),
```

</details>

**依据 3 · 源码核查**：[plugins/ipollowork-suite/README.md:1-7](https://github.com/Devin-AXIS/iPolloWork/blob/707ddcf3cbf84ff1da00148bb2edc4d19ffd37fb/plugins/ipollowork-suite/README.md#L1-L7)

组件自述为可安装 Bundle，宿主保有执行及管理。

```text
# iPolloWork DSH suite

English | [中文](README.zh.md)

One installable DSH Bundle supplies the iPolloWork skin, a curated native-plugin market, optional iPollo Account sign-in, reusable project agents, and integrated IM channels. DSH owns execution, installed bundles, configuration layers, credentials, and the application launcher. No alternate agent runtime or installer is included.

Suite 0.1.46 carries independent native bundles for the former multi-engine collection. All 24 identities have a migration target; the curated market has 25 entries including the existing session-title plugin. Installable archives use SHA-256 verification and the native manager. See the [migration inventory and capability limits](../../docs/multi-engine-plugin-migration.zh.md).
```

#### 缺口

- 没有采用团队的同任务数据
  **影响**：无法量化目录或统一入口带来的长期收益
  **进一步探讨**：对照同版本原生 profile 和隔离套件 profile 的真实可见入口与实际工作

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 市场发现和实际安装之间有哪些动作与版本检查？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

本地视图先读打包目录，可在没有完整安装库存时返回待校对标记。一般目录视图再合并企业目录样本、管理权限、外部发布清单及宿主原生安装库存。归档请求必须符合相容身份、目标版本和更新起点，选中后由缓存层下载或读取并校验预期摘要，再次读取宿主库存，避免温和的并发变更被当作此前状态。宿主端此接口最后提供本地归档路径，安装仍交给 DSH 自身的操作，不能把目录可见、归档已缓存和安装已启用合成一个结果。固定散列可确保取回的字节与预期相符，无法证明插件功能受测试或来源被用户信任。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/ipollowork-suite/src/host/index.ts:548-568](https://github.com/Devin-AXIS/iPolloWork/blob/707ddcf3cbf84ff1da00148bb2edc4d19ffd37fb/plugins/ipollowork-suite/src/host/index.ts#L548-L568)

本地展示与融合发布/权限/宿主库存的全视图不同。

<details>
<summary>查看原文（21行）</summary>

```text
            if (
              request.method === "GET" &&
              path === "/catalog" &&
              config.market
            ) {
              const language = url.searchParams.get("language") === "zh" ? "zh" : "en";
              if (url.searchParams.get("view") === "local") {
                json(response, 200, { ...await marketState(language, { inventory: [] }), inventoryPending: true });
                return;
              }
              const [catalog, permission, published, inventory] = await Promise.all([
                account.marketCatalog().catch(() => ({ plugins: [] })),
                account.request('/api/v1/market/manage', undefined, undefined, AbortSignal.timeout(3000)).catch(() => ({ canManage: false })),
                marketReleases(),
                ctx.pluginManager.listBundles(),
              ]);
              const curated = cloudSchema.object({ plugins: cloudSchema.array(cloudSchema.unknown()).max(200) }).parse(catalog);
              const canManage = cloudSchema.object({ canManage: cloudSchema.boolean() }).parse(permission).canManage;
              const state = await marketState(language, { curated: curated.plugins, published, inventory });
              json(response, 200, { ...state, canManage });
              return;
```

</details>

**依据 2 · 源码核查**：[plugins/ipollowork-suite/src/host/index.ts:570-589](https://github.com/Devin-AXIS/iPolloWork/blob/707ddcf3cbf84ff1da00148bb2edc4d19ffd37fb/plugins/ipollowork-suite/src/host/index.ts#L570-L589)

相容版本、更新起点、下载缓存后再核对领用状态。

<details>
<summary>查看原文（20行）</summary>

```text
            if (request.method === "POST" && path === "/catalog/archive" && config.market) {
              const target = cloudSchema.object({
                name: cloudSchema.string().min(1).max(214),
                version: cloudSchema.string().min(1).max(100),
                fromVersion: cloudSchema.string().max(100).optional(),
              }).strict().parse(await body(request));
              const { items } = await marketState("en", { published: await marketReleases() });
              const item = items.find(item => item.name === target.name && item.version === target.version && item.compatible);
              const eligible = item && (target.fromVersion === undefined
                ? !item.installed && !item.providedByDsh
                : item.update === 'archive' && item.installedVersion === target.fromVersion);
              if (!item?.archiveSha256 || !eligible) throw new SuiteError("IPW_MARKET_VERSION_CHANGED", 409);
              const cache = item.spec.startsWith("file:") ? cacheBundledArchive : cacheGithubArchive;
              const spec = await cache({ spec: item.spec, archiveSha256: item.archiveSha256 }, marketCache, lifetime.signal);
              const current = (await ctx.pluginManager.listBundles()).find(bundle => bundle.name === item.name);
              if (target.fromVersion === undefined ? current?.installed || current?.availability === "installation"
                : current?.version !== target.fromVersion || updateKind(current, item, item.version, true) !== "archive")
                throw new SuiteError("IPW_MARKET_VERSION_CHANGED", 409);
              json(response, 200, { spec });
              return;
```

</details>

**依据 3 · 源码核查**：[plugins/ipollowork-suite/src/host/market-releases.ts:66-71](https://github.com/Devin-AXIS/iPolloWork/blob/707ddcf3cbf84ff1da00148bb2edc4d19ffd37fb/plugins/ipollowork-suite/src/host/market-releases.ts#L66-L71)

真实 SHA-256 比对。

```text
export function verifyArchive(bytes: Uint8Array, sha256: string) {
  if (!hasDigest(bytes, sha256)) throw new Error('Archive checksum mismatch')
}

function hasDigest(bytes: Uint8Array, sha256: string): boolean {
  return createHash('sha256').update(bytes).digest('hex') === sha256
```

**依据 4 · 源码核查**：[plugins/ipollowork-suite/README.md:59-63](https://github.com/Devin-AXIS/iPolloWork/blob/707ddcf3cbf84ff1da00148bb2edc4d19ffd37fb/plugins/ipollowork-suite/README.md#L59-L63)

作者区分缓存、宿主安装和后续启用。

```text
The same product bundles can be offered in DSH's native Discover tab. Build and preview the [native market snapshot](../../docs/native-plugin-market.md) before publishing it. Both catalogs display the feature requirements maintained in `catalog/plugin-requirements.json`.

The default market also reads `ipollowork-plugin-releases.json` from the `plugin-market` release in the iPolloWork GitHub repository. It offers the newest compatible release of each bundled plugin. When the feed is unavailable, the bundled catalog stays usable. Installing or updating a remote release downloads its exact archive on demand. The Host verifies its SHA-256 and stores it in the retained DSH home cache before passing a local `file:` target to DSH.

The market compares versions against DSH's installed inventory. For an older archive installation, **Update** confirms both versions and invokes DSH's installer with the expected name and version. The existing enable selection carries over. Git installs pinned to the same repository directory use DSH's native Git update dialog. Registry installs are managed in the installed plugin's native details. The Enterprise tab reports whether an enterprise catalog is connected.
```

#### 缺口

- 没有真实安装或并行更新试验
  **影响**：能够确认意图、代码分支与预期核对，不能保证安装后兼容
  **进一步探讨**：在隔离 profile 对照本地索引、过期请求与宿主库存

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 账户、组织连接与可选云能力怎么分开？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、功能与机制

#### 完整回答

宿主业务路由经 DSH connection 准入，有独立的 owner 判断保护部分会修改连接的操作。账户授权写入 DSH 凭据服务，来源变化时不会把旧来源的记录继续作为同源授权，退出只删该套件本地记录。刷新时模型、组织技能和 MCP 连接由各自可用的宿主服务挂接，某接缝不可用就不能由账户登录推断其激活。云项目与沙箱两行固定默认禁用，研究范围不能由默认账户入口外推到云执行。另有企业活动报告开关和队列配置，不能假定仅凭公开目录的只读试用就可使用真实企业账户；实际企业服务授权、数据流和保留应另验。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/ipollowork-suite/src/host/index.ts:291-311](https://github.com/Devin-AXIS/iPolloWork/blob/707ddcf3cbf84ff1da00148bb2edc4d19ffd37fb/plugins/ipollowork-suite/src/host/index.ts#L291-L311)

账户刷新三类服务，企业上报有独立启用和队列。

<details>
<summary>查看原文（21行）</summary>

```text
  let refreshModels = async () => {};
  let refreshSkills = async () => {};
  let refreshMcp = async () => {};
  let enterpriseMcp: EnterpriseMcpRefresh | undefined;
  let mcpConnections: ReturnType<typeof createMcpConnections> | undefined;
  // Account changes and enterprise grant edits change both the official model list and the granted enterprise skills.
  const refreshAccount = async () => {
    await Promise.all([refreshModels(), refreshSkills(), refreshMcp()]);
  };
  const services = new Services(
    account,
    ctx.credentials,
    lifetime.signal,
    config.account,
  );
  ctx.provide?.("ipolloServices", services);
  if (config.account && config.enterpriseUsageReporting)
    ctx.inject?.(["tools", "agents"], scope => mountEnterpriseActivity(scope, account, {
      origin: config.accountOrigin, queueLimit: config.enterpriseUsageQueueLimit, signal: lifetime.signal,
      cloudProjectId: config.cloudRuntimeTokenEnv ? config.cloudRuntimeProjectId : "",
    }));
```

</details>

**依据 2 · 源码核查**：[plugins/ipollowork-suite/src/host/index.ts:340-371](https://github.com/Devin-AXIS/iPolloWork/blob/707ddcf3cbf84ff1da00148bb2edc4d19ffd37fb/plugins/ipollowork-suite/src/host/index.ts#L340-L371)

模型、技能、MCP 依赖不同宿主注入。

<details>
<summary>查看原文（32行）</summary>

```text
  ctx.inject?.(["llm", "agentDefaultModel", "sessionController", "settings", "credentials"], (scope) => {
    if (!ctx.webServer.getOrigin) {
      services.modelStatus = "unsupported";
      return;
    }
    refreshModels = mountServiceModels(
      scope,
      {
        register: (route) => ctx.webServer.register(route),
        getOrigin: () => ctx.webServer.getOrigin!(),
      },
      services,
      account,
      providers => initializeAccountModel(scope, providers, account.cloudOnly),
    );
    void refreshModels().catch(() => { /* The refresh records the failure in Services. */ });
    scope.effect(() => () => {
      refreshModels = async () => {};
    });
  });
  ctx.inject?.(["skills"], (scope) => {
    refreshSkills = mountEnterpriseSkills(scope, account);
    void refreshSkills().catch(() => {});
  });
  if (config.account) ctx.inject?.(["mcpManager"], (scope) => {
    const web = ctx.webServer;
    if (!web.getOrigin) return;
    const bridge = mountEnterpriseMcp(scope, {
      register: route => web.register(route),
      getOrigin: () => web.getOrigin!(),
    }, account, new McpPreferences(ctx.credentials, account, config.accountOrigin));
    refreshMcp = bridge;
```

</details>

**依据 3 · 源码核查**：[plugins/ipollowork-suite/src/host/index.ts:423-454](https://github.com/Devin-AXIS/iPolloWork/blob/707ddcf3cbf84ff1da00148bb2edc4d19ffd37fb/plugins/ipollowork-suite/src/host/index.ts#L423-L454)

业务路由由连接服务处理，部分连接操作另查所有者。

<details>
<summary>查看原文（32行）</summary>

```text
    () =>
      ctx.webServer.register({
        kind: "prefix",
        path: API,
        handler: async (request, response) => {
          try {
            const admission = ctx.connection.admit(request);
            if ("rejection" in admission) {
              json(response, admission.rejection, { error: "IPW_UNAUTHORIZED" });
              return;
            }
            const url = new URL(request.url ?? "/", "http://localhost");
            const path = url.pathname.slice(API.length);
            if (path === "/wechat-channels" || path.startsWith("/wechat-channels/")) {
              if (admission.peer.principal?.kind !== "owner") throw new SuiteError("IPW_WECHAT_CHANNELS_FORBIDDEN", 403);
              json(response, 200, await wechatChannelsRequest(account, config.accountOrigin, path, request.method, lifetime.signal));
              return;
            }
            if (path === '/mcp-connections' || path.startsWith('/mcp-connections/')) {
              const peer = admission.peer;
              if (!('principal' in peer) || !peer.principal || typeof peer.principal !== 'object'
                || !('kind' in peer.principal) || peer.principal.kind !== 'owner') throw new SuiteError('IPW_MCP_FORBIDDEN', 403);
              if (!mcpConnections) throw new SuiteError('IPW_MCP_MANAGER_UNAVAILABLE', 503);
              if (path === '/mcp-connections' && request.method === 'GET') {
                json(response, 200, await mcpConnections.list()); return;
              }
              const action = /^\/mcp-connections\/([A-Za-z0-9_-]{1,100})\/(disconnect|restart|delete)$/.exec(path);
              if (action && request.method === 'POST') {
                const input = cloudSchema.object({ revision: cloudSchema.number().int().nonnegative().optional() }).strict().parse(await body(request, 1024));
                await mcpConnections.action(action[1]!, action[2] as 'disconnect' | 'restart' | 'delete', input.revision);
                json(response, 200, { ok: true }); return;
              }
```

</details>

**依据 4 · 源码核查**：[plugins/ipollowork-suite/src/host/account.ts:461-481](https://github.com/Devin-AXIS/iPolloWork/blob/707ddcf3cbf84ff1da00148bb2edc4d19ffd37fb/plugins/ipollowork-suite/src/host/account.ts#L461-L481)

本地凭据读取与可选桌面保护绑定来源。

<details>
<summary>查看原文（21行）</summary>

```text
    const record = await this.credentials.readRecord(KEY);
    if (!record) return undefined;
    let value: unknown = record.payload;
    if (hasEnterpriseDesktop()) {
      if (record.kind === "grant" && object(value) && value.version === 1 && value.origin === this.config.accountOrigin) {
        const replacement = await this.credentials.modifyRecord(KEY, async current => {
          const payload = object(current) ? current.payload : undefined;
          if (!object(current) || current.kind !== "grant" || !object(payload) || payload.origin !== this.config.accountOrigin)
            throw new SuiteError("IPW_ACCOUNT_CHANGED", 409);
          if (payload.version === 2 && typeof payload.sealed === "string") return { kind: "grant", payload };
          if (payload.version !== 1 || typeof payload.token !== "string")
            throw new SuiteError("IPW_INVALID_SAVED_ACCOUNT", 500);
          return { kind: "grant", payload: await this.protectGrant({ version: 1, origin: payload.origin, token: payload.token }) };
        });
        if (!object(replacement) || replacement.kind !== "grant") return undefined;
        value = replacement.payload;
      }
      if (object(value) && value.version === 2 && typeof value.sealed === "string") {
        if (value.origin !== this.config.accountOrigin) return undefined;
        const decrypted = await desktopEnterprise("unseal", { origin: value.origin, payload: value.sealed });
        if (typeof decrypted !== "string") throw new SuiteError("IPW_INVALID_SAVED_ACCOUNT", 500);
```

</details>

**依据 5 · 源码核查**：[plugins/ipollowork-suite/src/host/account.ts:604-623](https://github.com/Devin-AXIS/iPolloWork/blob/707ddcf3cbf84ff1da00148bb2edc4d19ffd37fb/plugins/ipollowork-suite/src/host/account.ts#L604-L623)

持久化授权需当前状态，退出仅删除套件本地记录。

<details>
<summary>查看原文（20行）</summary>

```text
    const grant: Grant = {
      version: 1,
      origin: this.config.accountOrigin,
      token: result.token,
    };
    const payload = await this.protectGrant(grant);
    if (hasEnterpriseDesktop()) await desktopEnterprise("close");
    await this.credentials.modifyRecord(KEY, async () => {
      if (revision !== this.revision || this.signal.aborted)
        throw new SuiteError("IPW_LOGIN_CANCELLED", 409);
      return { kind: "grant", payload };
    });
    return this.state();
  }
  /** Disconnect only this suite's local account. DSH provider credentials are untouched. */
  async signOut(): Promise<HostAccountState> {
    ++this.revision;
    await this.credentials.deleteRecord(KEY);
    if (hasEnterpriseDesktop()) await desktopEnterprise("clear");
    return { status: "anonymous", origin: this.config.accountOrigin };
```

</details>

**依据 6 · 源码核查**：[plugins/ipollowork-suite/cordis.patch.yml:27-32](https://github.com/Devin-AXIS/iPolloWork/blob/707ddcf3cbf84ff1da00148bb2edc4d19ffd37fb/plugins/ipollowork-suite/cordis.patch.yml#L27-L32)

可选沙箱与云项目默认禁用。

```text
    - id: ipollowork-aliyun-sandbox
      name: '@ipollo/dsh-suite/aliyun-sandbox'
      disabled: true
    - id: ipollowork-cloud-projects
      name: '@ipollo/dsh-suite/cloud'
      disabled: true
```

#### 缺口

- 未检查真实服务账户、组织授权或云运行
  **影响**：不能把配置存在视为可用、更不能代表操作许可
  **进一步探讨**：分别核对离线、无账户、机构测试账户三种状态，试用先局限第一、第二项

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样把试用限制在可退出的范围？

**研究主题**：效果与总成本、采用判断

#### 完整回答

适合已有匹配 DSH 的使用者在独立测试 profile 查看本地精选目录和实际已安装清单，无需绑定真实组织账户，亦不启动云项目、安装或更新目录插件。构建来源、宿主版本和缓存语义决定安装准备，应核对固定子包编译入口以及 profile 是否正确加载。源码安装改变运行时组装，临时使用需保留原 profile 并核对回退状态；若市场显示与原生管理器不符、出现登录或更新要求，退出并从原生入口复核。账户、通知、IM、代理生命周期、项目数据与云服务有独立持续维护成本，全部未知。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/ipollowork-suite/package.json:8-27](https://github.com/Devin-AXIS/iPolloWork/blob/707ddcf3cbf84ff1da00148bb2edc4d19ffd37fb/plugins/ipollowork-suite/package.json#L8-L27)

精确 Node/DSH 要求与宿主、客户端导出。

<details>
<summary>查看原文（20行）</summary>

```text
  "engines": {
    "node": "^24.22.3 || >=26.13.1",
    "dsh": "0.2.3-alpha.2"
  },
  "exports": {
    "./stage": {
      "types": "./lib/stage.d.ts"
    },
    "./connections": {
      "types": "./lib/connections.d.ts"
    },
    "./organizations": {
      "types": "./lib/organizations.d.ts"
    },
    "./notifications": {
      "types": "./lib/notification-center.d.ts"
    },
    ".": "./lib/host/index.js",
    "./client": "./lib/client.js",
    "./package.json": "./package.json",
```

</details>

**依据 2 · 源码核查**：[plugins/ipollowork-suite/README.md:19-25](https://github.com/Devin-AXIS/iPolloWork/blob/707ddcf3cbf84ff1da00148bb2edc4d19ffd37fb/plugins/ipollowork-suite/README.md#L19-L25)

编译缓存、版本兼容与重启边界。

```text
Organization templates and Skills accept custom version labels up to 64 characters. MCP publications label this as the shared configuration version, separate from protocol/server versions. Labels exclude control characters and `/ \\ ? # %`; duplicate versions are rejected. Plugins require the exact published package version. Skill sharing uploads a UTF-8 `.md`/`.markdown` file up to 32 KB through the existing review and grant flow. Update both Suite and the account service before using custom labels.

Node 24.15 or newer is required. In this repository, run `npm run setup:build` from the product root first, then run `npm ci --ignore-scripts --workspaces=false`, `npm run link:workspace`, `npm run check`, and `npm pack` from this directory. The linking command selects matching DSH packages from the ignored official dependency cache; the registry release with the same version may not include this checkout’s native extensions. The package contains its compiled Host and Client entries, styles, brand asset, and the curated catalog. No build script runs during installation.

`dependencies` lists DSH packages, the shared native pi-ai provider library, and `@matrix-org/olm`, whose WASM file is loaded from disk; the build bundles the remaining third-party libraries into `lib`. DSH maps each package name in an enabled bundle's dependency closure to one directory per process. A library name shared with another bundle, such as `yargs` from `qrcode`, would move to that bundle's copy when the suite is disabled, and DSH would then require a restart instead of disabling the suite immediately.

Install a built local checkout using `dsh plugin --profile <profile> add link:/absolute/path/to/ipollowork-dsh-suite`. Start it with the same `dsh --profile <profile>` launcher. Test in a separate profile before enabling in a working profile. Runtime compatibility is deliberately limited to the tested DSH release family. After rebuilding or moving a linked checkout, or replacing it with a packaged release, restart its DSH profile so the Host implementation and bundled catalog use the installed files; refreshing the browser alone does not clear Host module paths. The account-independent `/info` route reports the installed package version. Normal component and bundle switches apply live without a restart.
```

**依据 3 · 源码核查**：[plugins/ipollowork-suite/src/host/index.ts:548-568](https://github.com/Devin-AXIS/iPolloWork/blob/707ddcf3cbf84ff1da00148bb2edc4d19ffd37fb/plugins/ipollowork-suite/src/host/index.ts#L548-L568)

只读本地视图可将库存等待状态显式展示。

<details>
<summary>查看原文（21行）</summary>

```text
            if (
              request.method === "GET" &&
              path === "/catalog" &&
              config.market
            ) {
              const language = url.searchParams.get("language") === "zh" ? "zh" : "en";
              if (url.searchParams.get("view") === "local") {
                json(response, 200, { ...await marketState(language, { inventory: [] }), inventoryPending: true });
                return;
              }
              const [catalog, permission, published, inventory] = await Promise.all([
                account.marketCatalog().catch(() => ({ plugins: [] })),
                account.request('/api/v1/market/manage', undefined, undefined, AbortSignal.timeout(3000)).catch(() => ({ canManage: false })),
                marketReleases(),
                ctx.pluginManager.listBundles(),
              ]);
              const curated = cloudSchema.object({ plugins: cloudSchema.array(cloudSchema.unknown()).max(200) }).parse(catalog);
              const canManage = cloudSchema.object({ canManage: cloudSchema.boolean() }).parse(permission).canManage;
              const state = await marketState(language, { curated: curated.plugins, published, inventory });
              json(response, 200, { ...state, canManage });
              return;
```

</details>

**依据 4 · 源码核查**：[plugins/ipollowork-suite/README.md:81-85](https://github.com/Devin-AXIS/iPolloWork/blob/707ddcf3cbf84ff1da00148bb2edc4d19ffd37fb/plugins/ipollowork-suite/README.md#L81-L85)

作者区分本地、账号登录与实际服务状态。

```text
## Account behavior

Account-channel defaults use the official model catalog, credential metadata and `agentDefaultModel.saveSelection()` services. A configured personal API key or an existing account-channel selection is retained. The suite does not extend `SessionController.initializeDefaultModel()`.

Local work and browsing the public catalog require no iPollo login. The account page registers with an email and a password of at least 10 characters; the initial display name comes from the email’s local part. Account connection status does not imply that official services are configured; service availability is shown in Service connections. An empty service catalog is not a sign-in failure. Registration uses `/api/auth/sign-up/email` and signs in with the returned session. Email/password login uses the existing Better Auth `/api/auth/sign-in/email` and `/api/auth/get-session` endpoints. Tokens persist only in DSH's credential provider. Passwords are discarded after each request. `/api/v1/me/summary` supplies optional points; an unavailable balance is displayed as unavailable, never zero. Disconnect removes this suite's local token; it neither deletes the account nor changes DSH's other model-provider credentials.
```

#### 缺口

- 没有此提交匹配的真实宿主安装与退出时间
  **影响**：不能判为开箱可用或生产安全
  **进一步探讨**：使用隔离 profile 与无真实账户的本地目录，观察卸载和原配置读回

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 展示候选、归档校验和原生启用的独立回执是否有效？

**研究主题**：新假设与验证

#### 完整回答

市场可读状态、归档缓存和宿主安装库存分别可观测，可尝试把它们与同一次操作的本地版本标识合在一条回执。目标是减少用户把已显示或已缓存错认成已安装且启用。用相同版本的公开候选比较当前表述与新增回执，加入版本被并发替换、归档预检过期和仍禁用的对照，计量状态判断错误和排查时间。若不能自动关联同一操作，或新状态来源容易漂移且不能减少误读，就否定。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/ipollowork-suite/src/host/index.ts:554-568](https://github.com/Devin-AXIS/iPolloWork/blob/707ddcf3cbf84ff1da00148bb2edc4d19ffd37fb/plugins/ipollowork-suite/src/host/index.ts#L554-L568)

本地目录可先呈现而安装库存未完成。

<details>
<summary>查看原文（15行）</summary>

```text
              if (url.searchParams.get("view") === "local") {
                json(response, 200, { ...await marketState(language, { inventory: [] }), inventoryPending: true });
                return;
              }
              const [catalog, permission, published, inventory] = await Promise.all([
                account.marketCatalog().catch(() => ({ plugins: [] })),
                account.request('/api/v1/market/manage', undefined, undefined, AbortSignal.timeout(3000)).catch(() => ({ canManage: false })),
                marketReleases(),
                ctx.pluginManager.listBundles(),
              ]);
              const curated = cloudSchema.object({ plugins: cloudSchema.array(cloudSchema.unknown()).max(200) }).parse(catalog);
              const canManage = cloudSchema.object({ canManage: cloudSchema.boolean() }).parse(permission).canManage;
              const state = await marketState(language, { curated: curated.plugins, published, inventory });
              json(response, 200, { ...state, canManage });
              return;
```

</details>

**依据 2 · 源码核查**：[plugins/ipollowork-suite/src/host/index.ts:576-589](https://github.com/Devin-AXIS/iPolloWork/blob/707ddcf3cbf84ff1da00148bb2edc4d19ffd37fb/plugins/ipollowork-suite/src/host/index.ts#L576-L589)

下载后另核宿主库存，接口结果只是归档位置。

<details>
<summary>查看原文（14行）</summary>

```text
              const { items } = await marketState("en", { published: await marketReleases() });
              const item = items.find(item => item.name === target.name && item.version === target.version && item.compatible);
              const eligible = item && (target.fromVersion === undefined
                ? !item.installed && !item.providedByDsh
                : item.update === 'archive' && item.installedVersion === target.fromVersion);
              if (!item?.archiveSha256 || !eligible) throw new SuiteError("IPW_MARKET_VERSION_CHANGED", 409);
              const cache = item.spec.startsWith("file:") ? cacheBundledArchive : cacheGithubArchive;
              const spec = await cache({ spec: item.spec, archiveSha256: item.archiveSha256 }, marketCache, lifetime.signal);
              const current = (await ctx.pluginManager.listBundles()).find(bundle => bundle.name === item.name);
              if (target.fromVersion === undefined ? current?.installed || current?.availability === "installation"
                : current?.version !== target.fromVersion || updateKind(current, item, item.version, true) !== "archive")
                throw new SuiteError("IPW_MARKET_VERSION_CHANGED", 409);
              json(response, 200, { spec });
              return;
```

</details>

#### 缺口

- 关联回执未实现或实测
  **影响**：不计入已有能力或创新得分
  **进一步探讨**：观察隔离 profile 在几个受控中间状态时能否被准确识别

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)
