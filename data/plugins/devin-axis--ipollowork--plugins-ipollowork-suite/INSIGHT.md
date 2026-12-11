# iPolloWork DSH Suite

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)

源码版本：[707ddcf](https://github.com/Devin-AXIS/iPolloWork/tree/707ddcf3cbf84ff1da00148bb2edc4d19ffd37fb/plugins/ipollowork-suite)

<!-- BEGIN META -->
[![GitHub ★ 7,600](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=7%2C600&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Devin-AXIS/iPolloWork) [![npm 30d 803](https://img.shields.io/static/v1?label=npm+30d&message=803&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@ipollo/dsh-suite) [![最新发布 2026-11-16](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-16&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@ipollo/dsh-suite)
<!-- END META -->

> **功能**：为 DeepSeek Harness 提供 iPolloWork 主题、精选市场、账户及组织入口，并挂载项目组件。

> **亮点**：把精选目录、主题与可选账户入口带进宿主，将候选准备与原生安装的职责分开。[Q01](#research-q01)[Q02](#research-q02)

> **主要限制**：目录可读、缓存存在、安装成功、启用和组织授权是不同状态，登录也不能代替服务逐项核对。[Q02](#research-q02)[Q03](#research-q03)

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
  - [Q01 · 原生 DSH 使用者实际拿到怎样的套件入口？](#detail-section-11)
  - [Q02 · 候选、缓存、安装和启用各由谁确认？](#detail-section-12)
  - [Q03 · 账户状态与组织权限、云服务能分开验证吗？](#detail-section-13)
  - [Q04 · 何种试用范围能保持退出路径清楚？](#detail-section-14)
  - [Q05 · 能否用同一目标版本的回执减少把候选错认成已启用？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：原生 DSH 使用者想在原工作区浏览套件主题和组织整理的插件候选，同时查看真实宿主库存。

使用原生管理器核对已装条目，以现有目录另行查找和筛选；这仍是无需套件即可完成的路径。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 本地精选目录 | 浏览型号与候选包 | 库存待查时不能判断启用 |
| 安装接口 | 为原生管理器准备匹配归档 | 后续启用与重启仍需核对 |
| 账户授权 | 承接组织授权及服务挂接 | 账户状态与每项服务状态需独立确认 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 匹配 DSH、Node 与 Web 宿主服务 | 必需 | 装载 Host 和客户端 | 不能依据宽于清单的说法决定兼容 |
| 可读的打包目录 | 试用必需 | 展示精选候选 | 回到原生管理器 |
| 真实组织授权 | 仅相应功能 | 登录、发布授权和在线服务 | 作为本轮试用的范围外条件 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 使用者保留原 profile，核对固定版 | 确认 Host/Client 来源一致 |
| 浏览 | 查看本地目录并对照原生库存 | 候选、库存、启用可区分 |
| 退出 | 退出试用配置，复查原生库存 | 状态不符时用原生管理器复核 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 匹配本机运行时与发布制品 | 核对版本及开关 | 构建与核对工时未知 |
| 持续 | 可选组织请求与模型资源 | 管理缓存、权限、服务版本 | 实际组织费用未查 |
| 失败/退出 | 独立配置和保留原配置 | 核对退出与原生状态 | 宿主重启及恢复工时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 查看精选候选 | 本地目录可单独查询 | 是否降低查找时间 |
| 安装和启用核对 | 归档预检、原生操作、缺回包回查 | 真实成功率 |
| 账户退出 | 本地凭据清除 | 组织端撤销与持续数据 |

> **思考**：目录可读、缓存存在、安装成功、启用和组织授权是不同状态，登录也不能代替服务逐项核对。[Q02](#research-q02)[Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把精选目录、主题与可选账户入口带进宿主，将候选准备与原生安装的职责分开。[Q01](#research-q01)[Q02](#research-q02)

归档校验范围和原生请求生命周期可独立追踪；按请求 ID 恢复未知安装结果比收到超时就重开更可核查。

<a id="detail-section-5"></a>

### 1.4 主要限制

目录可读、缓存存在、安装成功、启用和组织授权是不同状态，登录也不能代替服务逐项核对。[Q02](#research-q02)[Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

只在独立 profile 核对主题、本地目录与原生库存，避免登录真实组织与修改安装状态。精确版号或初始化状态不符时沿原生配置继续。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定子包的市场和账户接线可静态追溯。实际装载、使用效果和组织系统授权待核验。

- 已检查：作者 README、包清单、源码路径 plugins/ipollowork-suite/cordis.patch.yml、plugins/ipollowork-suite/src/client/index.tsx、plugins/ipollowork-suite/README.md、plugins/ipollowork-suite/src/host/index.ts、plugins/ipollowork-suite/src/host/market-releases.ts、plugins/ipollowork-suite/src/client/market-installation.ts、plugins/ipollowork-suite/src/host/account.ts、plugins/ipollowork-suite/src/host/enterprise-activity.ts、plugins/ipollowork-suite/src/host/config.ts、plugins/ipollowork-suite/package.json、plugins/ipollowork-suite/scripts/build.mjs 及固定范围 inventory；组件：plugins/ipollowork-suite。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定子包的挂载、市场、账户及活动队列。仅确认其他附带模块的装载开关，未逐项研究，也未执行源码、构建或宿主任务。
- 下一步：将只读候选、归档、未确认安装以及已启用状态与原生库存逐项比对，记录隔离配置回退结果。

**分析版本**

- **仓库**：[Devin-AXIS/iPolloWork](https://github.com/Devin-AXIS/iPolloWork)
- **版本号**：0.1.55（[固定提交 707ddcf](https://github.com/Devin-AXIS/iPolloWork/tree/707ddcf3cbf84ff1da00148bb2edc4d19ffd37fb)）
- **版本日期**：2026-12-03（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

一条与同一安装请求关联的回执或可减少用户混淆候选、缓存与启用。[Q05](#research-q05)

将只读候选、归档、未确认安装以及已启用状态与原生库存逐项比对，记录隔离配置回退结果。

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

[![Issue 未关闭 60](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=60&color=737b86&logo=github)](https://github.com/Devin-AXIS/iPolloWork/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/Devin-AXIS/iPolloWork/issues?q=is%3Aissue+created%3A2026-11-11T01%3A54%3A28.794Z..2026-12-11T01%3A54%3A28.794Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Devin-AXIS/iPolloWork/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-11T01%3A54%3A28.794Z..2026-12-11T01%3A54%3A28.794Z)



统计日期：2026-12-11。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在匹配的原生 DSH 中，固定 iPolloWork 套件能为只读查看精选候选增加什么，又如何辨别安装与组织能力是否生效？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 原生 DSH 使用者实际拿到怎样的套件入口？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

匹配 DSH 的团队成员可以在原有宿主中查看统一主题、选定的插件目录和可选的账户入口。手工办法是在原生管理器查已安装条目，再四处查专用候选清单。固定 Bundle 给宿主挂入套件、上游共享组件、代理及项目模块，同时禁用两个原账户入口。客户端读取 /info，主题按开关挂载，市场与安装界面通过原生插件管理器和插槽进入同一工作区。共享页面明确在 apply 开头退出，因此同一功能不应该外推给被分享会话的访客。

出站代理任务的执行和本地插件安装权限仍由 DSH 处理。项目板、IM 与通知可从补丁确定存在装载，但本次聚焦精选目录与账户，对这些项目模块仅认定接线与边界。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/ipollowork-suite/cordis.patch.yml:1-26](https://github.com/Devin-AXIS/iPolloWork/blob/707ddcf3cbf84ff1da00148bb2edc4d19ffd37fb/plugins/ipollowork-suite/cordis.patch.yml#L1-L26)

组合确实在宿主替换和插入相应模块。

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

**依据 2 · 源码核查**：[plugins/ipollowork-suite/src/client/index.tsx:31-54](https://github.com/Devin-AXIS/iPolloWork/blob/707ddcf3cbf84ff1da00148bb2edc4d19ffd37fb/plugins/ipollowork-suite/src/client/index.tsx#L31-L54)

共享页面分流，宿主状态和原生管理器是装载条件。

<details>
<summary>查看原文（24行）</summary>

```text
export async function apply(ctx: ClientContext): Promise<void> {
  // Shared pages use their scoped native services; the owner's account UI must not be mounted there.
  if ('__DSH_LIVESHARE_VIEWER__' in globalThis) return
  mountCurrentVersion(ctx)
  mountNativeBrandCopy(ctx)
  mountLocalizedPluginDocuments(ctx)
  const lifetime = new AbortController()
  ctx.effect(() => () => lifetime.abort(), 'ipollowork-suite: client requests')
  const link = document.createElement('link'); link.rel = 'stylesheet'; link.href = '/ipollowork-suite/assets/client.css'
  ctx.effect(() => { document.head.append(link); return () => link.remove() }, 'ipollowork-suite: stylesheet')
  const info = await request<SuiteInfo & { theme: boolean; market: boolean; account: boolean; appData?: boolean; dedicatedDesktop?: boolean }>('/info', { signal: lifetime.signal })
  if (lifetime.signal.aborted) return
  const labels = labelSource(ctx)
  mountOutputContinuationPresentation(ctx)
  mountChatErrors(ctx)
  mountConnections(ctx)
  mountAgents(ctx)
  mountIm(ctx)
  ctx.inject(['pluginChanges'], scope => mountPluginToggleLimit(scope, scope.pluginChanges))
  if (info.theme) mountTheme(ctx)
  let enterpriseInstaller: MarketInstallation | undefined
  ctx.inject(['remote.pluginManager'], scope => {
    const load = (signal: AbortSignal, local = false) => request<MarketState>(
      `/catalog?language=${language(ctx)}${local ? '&view=local' : ''}`, { signal })
```

</details>

**依据 3 · 源码核查**：[plugins/ipollowork-suite/src/client/index.tsx:65-79](https://github.com/Devin-AXIS/iPolloWork/blob/707ddcf3cbf84ff1da00148bb2edc4d19ffd37fb/plugins/ipollowork-suite/src/client/index.tsx#L65-L79)

原生事件维护状态，精选市场进入宿主插槽。

<details>
<summary>查看原文（15行）</summary>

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
      }),
    }, MarketPanel))
```

</details>

**依据 4 · 作者声明**：[plugins/ipollowork-suite/README.md:1-7](https://github.com/Devin-AXIS/iPolloWork/blob/707ddcf3cbf84ff1da00148bb2edc4d19ffd37fb/plugins/ipollowork-suite/README.md#L1-L7)

作者给出原生运行和目录整理的定位。

```text
# iPolloWork DSH suite

English | [中文](README.zh.md)

One installable DSH Bundle supplies the iPolloWork skin, a curated native-plugin market, optional iPollo Account sign-in, reusable project agents, and integrated IM channels. DSH owns execution, installed bundles, configuration layers, credentials, and the application launcher. No alternate agent runtime or installer is included.

Suite 0.1.46 carries independent native bundles for the former multi-engine collection. All 24 identities have a migration target; the curated market has 25 entries including the existing session-title plugin. Installable archives use SHA-256 verification and the native manager. See the [migration inventory and capability limits](../../docs/multi-engine-plugin-migration.zh.md).
```

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 候选、缓存、安装和启用各由谁确认？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

本地目录先以空库存返回 inventoryPending。完整路径并行合并组织目录和管理权限、发布清单及 DSH 库存。本地候选仍可用于浏览，库存未就绪时不能判断是否启用。归档申请要带包名、精确版本以及更新来源版本，Host 重算目录与兼容性，核对 SHA-256，准备缓存后再查原生库存，对已经安装、版本变化或变更方式变化返回冲突。哈希保障所用缓存与目录声明一致，插件行为和目录授权仍是独立判断。

客户端拿到缓存 spec 后才调用原生 installBundle，传递请求 ID、预期包名和版本。缺首个回包则按同一个 ID waitForInstall，没有再次提交；还没回包会为 unconfirmed。单独启用走 setBundleEnabled，其结果可为 restart-required，界面未能以 done 一项声称已生效。用户需用原生库存、启用和重启状态共同核对。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/ipollowork-suite/src/host/index.ts:548-568](https://github.com/Devin-AXIS/iPolloWork/blob/707ddcf3cbf84ff1da00148bb2edc4d19ffd37fb/plugins/ipollowork-suite/src/host/index.ts#L548-L568)

区分本地候选及后续库存。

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

归档路径检查目标身份、摘要与变动后的宿主库存。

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

**依据 3 · 源码核查**：[plugins/ipollowork-suite/src/host/market-releases.ts:66-85](https://github.com/Devin-AXIS/iPolloWork/blob/707ddcf3cbf84ff1da00148bb2edc4d19ffd37fb/plugins/ipollowork-suite/src/host/market-releases.ts#L66-L85)

缓存按哈希校验，命中也重新检查。

<details>
<summary>查看原文（20行）</summary>

```text
export function verifyArchive(bytes: Uint8Array, sha256: string) {
  if (!hasDigest(bytes, sha256)) throw new Error('Archive checksum mismatch')
}

function hasDigest(bytes: Uint8Array, sha256: string): boolean {
  return createHash('sha256').update(bytes).digest('hex') === sha256
}

/** Prepare only the local archive selected by the Host. DSH receives a verified cache file. */
export async function cacheBundledArchive(target: { spec: string; archiveSha256: string }, directory: string, signal: AbortSignal) {
  const destination = join(directory, `${target.archiveSha256}.tgz`)
  const temporary = `${destination}.${randomUUID()}.tmp`
  try {
    const cached = await readFile(destination, { signal }).catch((error: NodeJS.ErrnoException) => {
      if (error.code === 'ENOENT') return undefined
      throw error
    })
    if (cached && hasDigest(cached, target.archiveSha256)) return `file:${destination}`
    const bytes = await readFile(target.spec.slice('file:'.length), { signal })
    verifyArchive(bytes, target.archiveSha256)
```

</details>

**依据 4 · 源码核查**：[plugins/ipollowork-suite/src/client/market-installation.ts:189-228](https://github.com/Devin-AXIS/iPolloWork/blob/707ddcf3cbf84ff1da00148bb2edc4d19ffd37fb/plugins/ipollowork-suite/src/client/market-installation.ts#L189-L228)

调用原生安装且只重读同一请求。

<details>
<summary>查看原文（40行）</summary>

```text
  private async run(task: Task, approvedBuilds?: string[]) {
    if (this.signal.aborted) return
    const { target, requestId } = task
    let spec = target.spec
    if (target.archive) {
      const prepared = await this.prepareArchive?.(target.archive).catch(() => undefined)
      if (this.signal.aborted || this.snapshot.task?.requestId !== requestId) return
      if (!prepared) {
        this.publish({ task: { ...task, archiveFailed: true } })
        this.finish(requestId, 'failed')
        return
      }
      spec = prepared
      this.publish({ task: { ...task, phase: 'starting' } })
    }
    // Archive updates retain the existing DSH bundle selection.
    const answer = await this.manager.installBundle(spec, {
      requestId,
      enabled: !target.archive?.fromVersion && target.enableOnInstall === true,
      ...(target.name && target.version ? { expected: { name: target.name, version: target.version } } : {}),
      ...(target.registry === undefined ? {} : { registry: target.registry }),
      ...(approvedBuilds?.length ? { approvedBuilds } : {}),
    }).catch(() => null)
    if (this.signal.aborted || this.snapshot.task?.requestId !== requestId) return
    // A missing reply does not mean that the Host stopped. Ask for the same run, never submit another one here.
    if (answer?.ok) this.settle(task, answer.value)
    else await this.recover(task)
  }

  private async recover(task: Task) {
    const answer = await this.manager.waitForInstall(task.requestId).catch(() => null)
    if (answer?.ok) this.settle(task, answer.value)
    else this.finish(task.requestId, 'unconfirmed')
  }

  private settle({ target, requestId }: Task, result: ChangeResult | null) {
    if (!result) this.finish(requestId, 'unknown')
    else if (result.application === 'cancelled') this.finish(requestId, 'cancelled', result)
    else if (result.application === 'failed' || !result.bundle || (target.name && result.bundle !== target.name)) this.finish(requestId, 'failed', result)
    else this.finish(requestId, 'done', result)
```

</details>

**依据 5 · 源码核查**：[plugins/ipollowork-suite/src/client/market-installation.ts:155-178](https://github.com/Devin-AXIS/iPolloWork/blob/707ddcf3cbf84ff1da00148bb2edc4d19ffd37fb/plugins/ipollowork-suite/src/client/market-installation.ts#L155-L178)

启用是独立动作，有重启分支。

<details>
<summary>查看原文（24行）</summary>

```text
  activate = async (target: MarketTarget) => {
    if (this.hasActiveTask()) { this.show(); return }
    if (this.signal.aborted) return
    this.publish({
      task: { target, requestId: crypto.randomUUID() as PluginInstallRequestId, phase: 'done', activationOnly: true },
      open: true, manual: false, notice: false,
    })
    await this.enable()
  }

  enable = async () => {
    const task = this.snapshot.task
    if (task?.phase !== 'done' || task.target.archive?.fromVersion || task.enabling || task.result?.enabled) return
    const name = task.activationOnly ? task.target.name : task.result?.bundle
    if (!name) return
    this.publish({ task: { ...task, enabling: true, enableFailed: false } })
    const answer = await this.manager.setBundleEnabled(name, true).catch(() => null)
    if (this.snapshot.task?.requestId !== task.requestId) return
    const applied = answer?.ok && (answer.value.application === 'applied' || answer.value.application === 'restart-required')
    this.publish({
      task: { ...task, enabling: false, enableFailed: !applied,
        ...(applied ? { result: answer.value, completedRevision: this.snapshot.revision + 1 } : {}) },
      notice: !this.snapshot.open,
      revision: this.snapshot.revision + 1,
```

</details>

#### 缺口

- 未测宿主断连、重启和本地归档同时变动的界面结果。
  **影响**：不能评估误判或重复处置的频率。
  **进一步探讨**：在隔离 profile 观察同一安装请求的返回和库存状态。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 账户状态与组织权限、云服务能分开验证吗？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、功能与机制

#### 完整回答

可以分开检查。套件 API 首先调用 DSH connection.admit，修改部分 MCP 连接时要求 owner 且管理器可用。登录状态成功之后独立刷新模型、技能和 MCP；模型连接缺少 webServer.getOrigin 时标记 unsupported。凭据由宿主保存，来源变化不会加载原来源授权，退出只删除套件本地凭据；固定路径也可能清除该桌面端的企业状态，源码没有远端组织撤销结果。

普通 profile 的 account 默认开启；企业活动开关也默认开启，启用账户且有工具代理服务时可进入采集。活动事件记会话和调用标识、工具或 Skill 名与结果成功布尔值，在项目绑定与登录世代核对后才发送。异常和队列容量会使计数不全，当前机制不应当作账单或合规日志。云项目、沙箱在固定补丁默认禁用，真正的远端权限、运行及保留策略仍须另查。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/ipollowork-suite/src/host/index.ts:423-453](https://github.com/Devin-AXIS/iPolloWork/blob/707ddcf3cbf84ff1da00148bb2edc4d19ffd37fb/plugins/ipollowork-suite/src/host/index.ts#L423-L453)

准入和部分所有者权限检查。

<details>
<summary>查看原文（31行）</summary>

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
```

</details>

**依据 2 · 源码核查**：[plugins/ipollowork-suite/src/host/index.ts:291-311](https://github.com/Devin-AXIS/iPolloWork/blob/707ddcf3cbf84ff1da00148bb2edc4d19ffd37fb/plugins/ipollowork-suite/src/host/index.ts#L291-L311)

账户刷新及企业活动挂载条件。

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

**依据 3 · 源码核查**：[plugins/ipollowork-suite/src/host/index.ts:340-370](https://github.com/Devin-AXIS/iPolloWork/blob/707ddcf3cbf84ff1da00148bb2edc4d19ffd37fb/plugins/ipollowork-suite/src/host/index.ts#L340-L370)

服务独立挂载，缺少来源能力有明确分支。

<details>
<summary>查看原文（31行）</summary>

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
```

</details>

**依据 4 · 源码核查**：[plugins/ipollowork-suite/src/host/account.ts:478-494](https://github.com/Devin-AXIS/iPolloWork/blob/707ddcf3cbf84ff1da00148bb2edc4d19ffd37fb/plugins/ipollowork-suite/src/host/account.ts#L478-L494)

凭据重新加载按来源核对。

<details>
<summary>查看原文（17行）</summary>

```text
      if (object(value) && value.version === 2 && typeof value.sealed === "string") {
        if (value.origin !== this.config.accountOrigin) return undefined;
        const decrypted = await desktopEnterprise("unseal", { origin: value.origin, payload: value.sealed });
        if (typeof decrypted !== "string") throw new SuiteError("IPW_INVALID_SAVED_ACCOUNT", 500);
        value = JSON.parse(decrypted) as unknown;
      }
    }
    if (
      record.kind !== "grant" ||
      !object(value) ||
      value.version !== 1 ||
      typeof value.origin !== "string" ||
      typeof value.token !== "string"
    )
      throw new SuiteError("IPW_INVALID_SAVED_ACCOUNT", 500);
    if (value.origin !== this.config.accountOrigin) return undefined;
    return { version: 1, origin: value.origin, token: value.token };
```

</details>

**依据 5 · 源码核查**：[plugins/ipollowork-suite/src/host/account.ts:618-624](https://github.com/Devin-AXIS/iPolloWork/blob/707ddcf3cbf84ff1da00148bb2edc4d19ffd37fb/plugins/ipollowork-suite/src/host/account.ts#L618-L624)

退出仅能确认这里的本地清理。

```text
  /** Disconnect only this suite's local account. DSH provider credentials are untouched. */
  async signOut(): Promise<HostAccountState> {
    ++this.revision;
    await this.credentials.deleteRecord(KEY);
    if (hasEnterpriseDesktop()) await desktopEnterprise("clear");
    return { status: "anonymous", origin: this.config.accountOrigin };
  }
```

**依据 6 · 源码核查**：[plugins/ipollowork-suite/src/host/enterprise-activity.ts:23-47](https://github.com/Devin-AXIS/iPolloWork/blob/707ddcf3cbf84ff1da00148bb2edc4d19ffd37fb/plugins/ipollowork-suite/src/host/enterprise-activity.ts#L23-L47)

项目绑定、事件字段和丢弃条件。

<details>
<summary>查看原文（25行）</summary>

```text
/** A bounded queue submits metadata without blocking the agent or sharing message content. */
export function mountEnterpriseActivity(scope: ActivityScope, account: AccountService, options: {
  origin: string; queueLimit: number; signal: AbortSignal; cloudProjectId?: string;
}): void {
  const { origin, queueLimit, signal, cloudProjectId } = options;
  let active = true;
  let pending = 0;
  let tail = Promise.resolve();
  function report(session: ActivitySession, callId: string, kind: "skill" | "tool", name: string, succeeded: boolean) {
    const cwd = session.header.cwd;
    if ((!cloudProjectId && !cwd) || !active || pending >= queueLimit || !name || name.length > 200) return;
    const generation = account.generation;
    const event = { sessionId: String(session.id), callId, kind, name, succeeded };
    pending++;
    tail = tail.then(async () => {
      if (!active || generation !== account.generation) return;
      const link = !cloudProjectId && cwd ? await readProjectLink(cwd, signal) : null;
      const projectId = cloudProjectId || (link && matchesProjectAccount(link.origin, origin) ? link.projectId : null);
      if (!projectId || !active || generation !== account.generation) return;
      await account.request("/api/v1/projects/" + encodeURIComponent(projectId) + "/activity", event);
    }).catch((error: unknown) => {
      if (active && !signal.aborted && !(error instanceof SuiteError && [401, 403, 404].includes(error.status)))
        scope.logger.warn("Enterprise usage report failed; aggregate counts may be incomplete");
    }).finally(() => { pending--; });
  }
```

</details>

**依据 7 · 源码核查**：[plugins/ipollowork-suite/src/host/config.ts:45-62](https://github.com/Devin-AXIS/iPolloWork/blob/707ddcf3cbf84ff1da00148bb2edc4d19ffd37fb/plugins/ipollowork-suite/src/host/config.ts#L45-L62)

普通配置默认值及专属桌面的强制选项。

<details>
<summary>查看原文（18行）</summary>

```text
  archiveHistoryLimit: z.number().min(10).max(10000).default(500),
  automaticOutputArchive: z.boolean().default(false),
  enterpriseUsageReporting: z.boolean().default(true),
  enterpriseUsageQueueLimit: z.number().min(1).max(10000).default(200),
  theme: z.boolean().default(true),
  market: z.boolean().default(true),
  account: z.boolean().default(true),
  dedicatedDesktop: z.boolean().default(false),
});
export type ResolvedConfig = Required<Config>;
/** Resolve defaults and reject remote unencrypted login destinations before registering routes. */
export function resolveConfig(input: Config, applicationOwned = false, installationOrigin?: unknown): ResolvedConfig {
  if (applicationOwned && installationOrigin !== undefined && typeof installationOrigin !== 'string')
    throw new SuiteError('IPW_INVALID_ACCOUNT_ORIGIN');
  const result = Config(applicationOwned ? {
    ...input, accountOrigin: typeof installationOrigin === 'string' ? installationOrigin : ACCOUNT_ORIGIN,
    dedicatedDesktop: true, theme: true, account: true,
  } : input) as ResolvedConfig;
```

</details>

**依据 8 · 源码核查**：[plugins/ipollowork-suite/cordis.patch.yml:27-32](https://github.com/Devin-AXIS/iPolloWork/blob/707ddcf3cbf84ff1da00148bb2edc4d19ffd37fb/plugins/ipollowork-suite/cordis.patch.yml#L27-L32)

云项目与沙箱默认关闭。

```text
    - id: ipollowork-aliyun-sandbox
      name: '@ipollo/dsh-suite/aliyun-sandbox'
      disabled: true
    - id: ipollowork-cloud-projects
      name: '@ipollo/dsh-suite/cloud'
      disabled: true
```

#### 缺口

- 未取得真实组织方的授权策略、数据保留和撤销回执。
  **影响**：无法以本地账户成功说明远端能力或治理成立。
  **进一步探讨**：用明确授权的隔离组织检查启用、撤销与数据事件。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 何种试用范围能保持退出路径清楚？

**研究主题**：效果与总成本、采用判断

#### 完整回答

已有匹配宿主的用户可用独立 profile 查看主题和本地精选目录，留存既有配置，设置时避开真实组织登录及目录安装。固定清单精确声明 DSH 0.2.3-alpha.2 和 Node ^24.22.3 或 >=26.13.1；作者 README 给出的 Node 较宽，试用应以清单及实际宿主服务为准。脚本将 Host 和 Browser 分别构建到导出路径；作者还指出同名宿主依赖和链接包路径会使只刷新浏览器不足以恢复原样。

适合的成功判据是本地目录可辨认、原生库存与启用状态仍清楚，退出后能直接使用原 DSH。出现登录要求、命名版本不符、插件状态分歧或需要修订真实 profile 时，回到原生管理器并复核实际装载。初次准备涉及同版制品及隔离配置，在线组织功能另外需要权限、服务和维护工时；真实的成本及退出耗时未测。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/ipollowork-suite/package.json:8-27](https://github.com/Devin-AXIS/iPolloWork/blob/707ddcf3cbf84ff1da00148bb2edc4d19ffd37fb/plugins/ipollowork-suite/package.json#L8-L27)

固定 Node/DSH 版本及导出。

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

**依据 2 · 源码核查**：[plugins/ipollowork-suite/scripts/build.mjs:33-47](https://github.com/Devin-AXIS/iPolloWork/blob/707ddcf3cbf84ff1da00148bb2edc4d19ffd37fb/plugins/ipollowork-suite/scripts/build.mjs#L33-L47)

浏览产物由实际源入口封装并写入。

<details>
<summary>查看原文（15行）</summary>

```text
const browser = await build({
  nodePaths: ['node_modules'], entryPoints: ['src/client/index.tsx'], outfile: 'lib/browser.cjs', bundle: true, platform: 'browser', format: 'cjs', target: 'es2022', loader: { '.webp': 'dataurl', '.svg': 'dataurl' }, external: ['react', 'react-dom', 'react/jsx-runtime', '@deepseek-ai/dsh-client-ui-primitives', '@deepseek-ai/dsh-client-store'], write: false })
const js = browser.outputFiles.find(file => file.path.endsWith('.cjs'))
const css = browser.outputFiles.find(file => file.path.endsWith('.css'))
if (!js || !css) throw new Error('The client build must produce JavaScript and CSS')
// The official client HMR watcher treats replacement of client.js as the completed build.
async function publishClientFile(filename, contents) {
  const temporary = `${filename}.build-${process.pid}`
  try { await writeFile(temporary, contents); await rename(temporary, filename) }
  finally { await rm(temporary, { force: true }) }
}
await import('./bundle-subplugins.mjs')
await publishClientFile('lib/client.css', css.text + '\n' + pluginArtworkStyles() + '\n')
await publishClientFile('lib/client.js', `window.__ModuleLoader__.load({id:'@ipollo/dsh-suite',factory(require){const module={exports:{}};const exports=module.exports;\n${js.text}\nreturn module.exports;}});\n`)
JSON.parse(await readFile('catalog/index.json', 'utf8'))
```

</details>

**依据 3 · 作者声明**：[plugins/ipollowork-suite/README.md:19-25](https://github.com/Devin-AXIS/iPolloWork/blob/707ddcf3cbf84ff1da00148bb2edc4d19ffd37fb/plugins/ipollowork-suite/README.md#L19-L25)

作者说明依赖准备、重启和独立 profile，声明比清单宽。

```text
Organization templates and Skills accept custom version labels up to 64 characters. MCP publications label this as the shared configuration version, separate from protocol/server versions. Labels exclude control characters and `/ \\ ? # %`; duplicate versions are rejected. Plugins require the exact published package version. Skill sharing uploads a UTF-8 `.md`/`.markdown` file up to 32 KB through the existing review and grant flow. Update both Suite and the account service before using custom labels.

Node 24.15 or newer is required. In this repository, run `npm run setup:build` from the product root first, then run `npm ci --ignore-scripts --workspaces=false`, `npm run link:workspace`, `npm run check`, and `npm pack` from this directory. The linking command selects matching DSH packages from the ignored official dependency cache; the registry release with the same version may not include this checkout’s native extensions. The package contains its compiled Host and Client entries, styles, brand asset, and the curated catalog. No build script runs during installation.

`dependencies` lists DSH packages, the shared native pi-ai provider library, and `@matrix-org/olm`, whose WASM file is loaded from disk; the build bundles the remaining third-party libraries into `lib`. DSH maps each package name in an enabled bundle's dependency closure to one directory per process. A library name shared with another bundle, such as `yargs` from `qrcode`, would move to that bundle's copy when the suite is disabled, and DSH would then require a restart instead of disabling the suite immediately.

Install a built local checkout using `dsh plugin --profile <profile> add link:/absolute/path/to/ipollowork-dsh-suite`. Start it with the same `dsh --profile <profile>` launcher. Test in a separate profile before enabling in a working profile. Runtime compatibility is deliberately limited to the tested DSH release family. After rebuilding or moving a linked checkout, or replacing it with a packaged release, restart its DSH profile so the Host implementation and bundled catalog use the installed files; refreshing the browser alone does not clear Host module paths. The account-independent `/info` route reports the installed package version. Normal component and bundle switches apply live without a restart.
```

**依据 4 · 源码核查**：[plugins/ipollowork-suite/src/host/index.ts:498-508](https://github.com/Devin-AXIS/iPolloWork/blob/707ddcf3cbf84ff1da00148bb2edc4d19ffd37fb/plugins/ipollowork-suite/src/host/index.ts#L498-L508)

无需账户才能展示已载入版号和开关。

<details>
<summary>查看原文（11行）</summary>

```text
            if (request.method === "GET" && path === "/info") {
              json(response, 200, {
                name: "iPolloWork",
                version: packageInfo.version,
                theme: config.theme,
                market: config.market,
                account: config.account,
                appData: config.account && appDataEnabled,
                dedicatedDesktop: config.dedicatedDesktop,
              });
              return;
```

</details>

#### 缺口

- 无真实宿主配对的装载和退出实测。
  **影响**：不能把可识别的退路当成已证实可逆。
  **进一步探讨**：在具备匹配依赖与授权的本机 profile 实际检查开关及退出状态。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 能否用同一目标版本的回执减少把候选错认成已启用？

**研究主题**：新假设与验证

#### 完整回答

目录、预检归档、安装回包和激活目前已有独立状态，原生操作还有可重读的 requestId。由此可检验一个更窄的改进：将候选版本、缓存校验和原生应用结果用一条可对照的回执解释给用户，并把待重启和未确认保留为单独结果。它不改变安装、启用或鉴权，只改变用户理解状态的依据。

让两组用户检查同一个公开候选，混入归档预检期间版本变化、断连后未确认和已安装待启用三种状况。对照核查用时、将候选错判为启用的比例，以及实际宿主库存；若回执无法和同一次请求关联，或错误率与用时均无改善，就保留当前表达。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/ipollowork-suite/src/host/index.ts:554-568](https://github.com/Devin-AXIS/iPolloWork/blob/707ddcf3cbf84ff1da00148bb2edc4d19ffd37fb/plugins/ipollowork-suite/src/host/index.ts#L554-L568)

目录视图暴露库存尚未更新。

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

归档预检有版本与哈希，仍未执行安装。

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

**依据 3 · 源码核查**：[plugins/ipollowork-suite/src/client/market-installation.ts:205-228](https://github.com/Devin-AXIS/iPolloWork/blob/707ddcf3cbf84ff1da00148bb2edc4d19ffd37fb/plugins/ipollowork-suite/src/client/market-installation.ts#L205-L228)

原生请求提供可关联且可能不确定的结果。

<details>
<summary>查看原文（24行）</summary>

```text
    const answer = await this.manager.installBundle(spec, {
      requestId,
      enabled: !target.archive?.fromVersion && target.enableOnInstall === true,
      ...(target.name && target.version ? { expected: { name: target.name, version: target.version } } : {}),
      ...(target.registry === undefined ? {} : { registry: target.registry }),
      ...(approvedBuilds?.length ? { approvedBuilds } : {}),
    }).catch(() => null)
    if (this.signal.aborted || this.snapshot.task?.requestId !== requestId) return
    // A missing reply does not mean that the Host stopped. Ask for the same run, never submit another one here.
    if (answer?.ok) this.settle(task, answer.value)
    else await this.recover(task)
  }

  private async recover(task: Task) {
    const answer = await this.manager.waitForInstall(task.requestId).catch(() => null)
    if (answer?.ok) this.settle(task, answer.value)
    else this.finish(task.requestId, 'unconfirmed')
  }

  private settle({ target, requestId }: Task, result: ChangeResult | null) {
    if (!result) this.finish(requestId, 'unknown')
    else if (result.application === 'cancelled') this.finish(requestId, 'cancelled', result)
    else if (result.application === 'failed' || !result.bundle || (target.name && result.bundle !== target.name)) this.finish(requestId, 'failed', result)
    else this.finish(requestId, 'done', result)
```

</details>

#### 缺口

- 缺少使用者对现有状态误读的对照证据。
  **影响**：只有可检验的交互假设，没有收益事实。
  **进一步探讨**：以同候选和相同失败分支做界面比较。

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)
