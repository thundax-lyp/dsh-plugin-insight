# DSH Plugin Hub

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[bfb2148](https://github.com/dshplugin/dsh-plugin-hub/tree/bfb21486df8daa7a5c984b4bfc7a03f33c781713)

<!-- BEGIN META -->
[![GitHub ★ 589](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=589&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/dshplugin/dsh-plugin-hub) [![npm 30d 39,673](https://img.shields.io/static/v1?label=npm+30d&message=39%2C673&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin) [![最新发布 2026-11-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin)
<!-- END META -->

> **功能**：在 DeepSeek Harness 设置中浏览社区插件并管理本地安装、更新、卸载及任务日志。

> **亮点**：设置界面组合目录、安装和失败追踪，可让维护者对已核实组件减少与命令行之间的切换。实际安装及加载能力来自宿主 CLI 和 loader。[Q01](#research-q01)

> **主要限制**：目录映射和显式版本选择都可能落空后仍继续。后台还可能更改构建许可并重试。操作者应将来源核对、授权管理、取消请求和实际状态复核视作独立责任。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 列表操作怎样到达可核对的变更回执？](#detail-section-11)
  - [Q02 · 目录候选来源与持久构建授权在哪些步骤有剩余风险？](#detail-section-12)
  - [Q03 · 日志与恢复能力能否分辨安装故障及取消状态？](#detail-section-13)
  - [Q04 · 哪类管理员适合受控试用，新回执假设怎样验证？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：使用 DSH Web 设置的 Profile 维护者需要在同一处浏览候选、管理单个组件，并核对实际变更和宿主加载。

从社区目录选包，独立核对来源和版本，再使用宿主 CLI 管理并读回 Profile。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 目录面板 | 查看候选条目 | 缓存与来源身份需分开判断 |
| 安装更新 | 发起目标版本的宿主变更 | 核对来源、版本与持久授权 |
| 任务诊断 | 查询进度和故障 | 实际版本、许可及加载需回读 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 宿主 Web 与设置槽位 | 设定场景必需 | 显示面板和挂载路由 | 无法从设置操作 |
| 可信目录与 registry | 浏览或安装所需 | 寻找候选及解析发布物 | 列表或安装失败，目录可能显示缓存 |
| 独立可审阅 Profile | 试用所需 | 回查依赖版本和持久授权 | 停止试用或只浏览 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 浏览 | 管理员确认独立 Profile 与候选来源 | 确认请求指向预期组件 |
| 变更 | 批准核实过的单项变更 | 核对实际安装版本、授权变更和必要重载 |
| 退出 | 处理取消或不一致后的回读 | 保存实际状态，再退回批准的 CLI 流程 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 目录与安装网络访问 | 审查版本、来源和权限设置 | 用时和费用未测 |
| 持续 | 缓存、插件下载和任务日志 | 维护 Profile 并复核权限漂移 | 重启频次未知 |
| 失败恢复 | 重试可能重复下载 | 查看日志、读取依赖和许可 | 取消不保证回滚 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 设置集中管理 | 面板注册与真实同源路由 | 综合节时及用户量 |
| 追查任务 | 记录队列进度和实际版本 | 各种宿主发布的显示及热加载 |
| 恢复 | 部分网络及输出错误具独立反馈 | 取消后系统状态需读回 |

> **思考**：目录映射和显式版本选择都可能落空后仍继续。后台还可能更改构建许可并重试。操作者应将来源核对、授权管理、取消请求和实际状态复核视作独立责任。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：设置界面组合目录、安装和失败追踪，可让维护者对已核实组件减少与命令行之间的切换。实际安装及加载能力来自宿主 CLI 和 loader。[Q01](#research-q01)

入队前无异步间隔的重复任务复查与最终依赖版本回读提供明确检查点；当前生产实现还需针对权限变化和取消结果引入明确的操作者责任。

<a id="detail-section-5"></a>

### 1.4 主要限制

目录映射和显式版本选择都可能落空后仍继续。后台还可能更改构建许可并重试。操作者应将来源核对、授权管理、取消请求和实际状态复核视作独立责任。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

用可丢弃 Profile 和已获批准的一个固定版本做试用，留存依赖与授权基线。出现未料到的许可或来源差异时停止，并按宿主实际状态处理。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码确认设置面板挂载、安装队列、来源软检查、持久许可修改与取消状态。提出的决策回执和节省工时仍待验证。

- 已检查：作者 README、包清单、源码路径 client/client.js、lib/http/catalog.js、lib/http/install.js、lib/http/routes.js、lib/index.js、lib/services/install/decode-output.js、lib/services/install/task-queue.js、tests/npm-resolve.test.ts、tests/registry-fallback.test.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 Git 版本的设置注册、实际服务端与任务路径，另对照本轮调整的专项测试文件。未执行目标包、CLI 安装或宿主测试。
- 下一步：创建独立 Profile，对同一已核实组件比较读取目录、成功任务、取消任务后的依赖和权限，并记录是否需要重启。

**分析版本**

- **仓库**：[dshplugin/dsh-plugin-hub](https://github.com/dshplugin/dsh-plugin-hub)
- **版本号**：2.4.4（[固定提交 bfb2148](https://github.com/dshplugin/dsh-plugin-hub/tree/bfb21486df8daa7a5c984b4bfc7a03f33c781713)）
- **版本日期**：2026-12-02（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

在变更前展示来源与许可差异，结束后保留实际版本和授权回执，可能减少事后手工排查。应从同一组受控变更的误判率与工时验证。[Q04](#research-q04)

创建独立 Profile，对同一已核实组件比较读取目录、成功任务、取消任务后的依赖和权限，并记录是否需要重启。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 87 | 3324 | — | — | 32024 |
| .js | source | 36 | 12832 | 10579 | 2339 | — |
| .mjs | source | 6 | 643 | 462 | 128 | — |
| .tsx | source | 26 | 5719 | 4536 | 1018 | — |
| .ts | source | 57 | 9568 | 6574 | 2602 | — |
| .ts | test | 32 | 3643 | 2725 | 760 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/dshplugin/dsh-plugin-hub/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 372](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=372&color=737b86&logo=github)](https://github.com/dshplugin/dsh-plugin-hub/issues?q=is%3Aissue+created%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z) [![近30天关闭 382](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=382&color=737b86&logo=github)](https://github.com/dshplugin/dsh-plugin-hub/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z)



统计日期：2026-12-08。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：DSH Plugin Hub 能否把插件变更集中到可管理的设置入口，同时让操作者保有来源、许可与退出控制？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 列表操作怎样到达可核对的变更回执？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

使用 Web 设置管理多个插件的 Profile 维护者，在浏览候选后需要确认同一个已核实版本被登记在正确的 Profile，并知道要不要重载。浏览器 bundle 用设置槽位渲染面板；服务端注入 webServer 后分别挂载目录、安装、日志、诊断与任务的路由。目录响应可来自磁盘缓存，安装由独立路由根据目标和版本入队。入队前再次检查相同目标，以阻止同一目标重复排队。之后后台 CLI 执行，页面轮询任务状态，成功时会尝试回读实际安装版本，并处理是否待重启。

相对直接运行宿主 CLI，此包新增的是目录搜索、变更与失败追踪统一入口。可信结果仍需从安装后依赖、运行状态和必要的重启反查。在目录的卡片或任务刚入队时观察到目标名称，不能替代这些回查。

#### 证据与依据

**依据 1 · 源码核查**：[client/client.js:8110-8130](https://github.com/dshplugin/dsh-plugin-hub/blob/bfb21486df8daa7a5c984b4bfc7a03f33c781713/client/client.js#L8110-L8130)

发布浏览器 bundle 挂载真实设置面板。

<details>
<summary>查看原文（21行）</summary>

```text
		const inject = ["slots", "locale"];
		function apply(ctx) {
			ctx.effect(() => ctx.locale.register(NS, {
				zh,
				en
			}), `${NS}: dictionaries`);
			const t = ctx.locale.bind(NS);
			ctx.slots.inject("settings.section", () => ctx.slots.register({
				name: "settings.section",
				id: NS,
				order: 60,
				label: () => t("nav"),
				locale: NS,
				inject: () => ({
					t,
					locale: ctx.locale
				})
			}, () => (0, react.createElement)(PluginHubSection, {
				t,
				locale: ctx.locale
			})));
```

</details>

**依据 2 · 源码核查**：[lib/index.js:17-22](https://github.com/dshplugin/dsh-plugin-hub/blob/bfb21486df8daa7a5c984b4bfc7a03f33c781713/lib/index.js#L17-L22)

宿主应用路由通过注入 webServer 启动。

```text
export function apply(ctx, config = {}) {
    const profile = config.profile ?? readProfileArg('web');
    ctx.inject(['webServer'], (host) => {
        host.effect(() => mountPluginHubRoutes(host.webServer, profile, host.loader), 'dsh-plugin: http routes');
    });
}
```

**依据 3 · 源码核查**：[lib/http/routes.js:29-37](https://github.com/dshplugin/dsh-plugin-hub/blob/bfb21486df8daa7a5c984b4bfc7a03f33c781713/lib/http/routes.js#L29-L37)

宿主服务同时挂载目录、安装、诊断和任务。

```text
        ...registerCatalogRoutes(webServer, profile),
        ...registerInstallRoutes(webServer, profile, loader),
        ...registerSettingsRoutes(webServer, profile),
        ...registerLogsRoutes(webServer, profile),
        ...registerDiagnosticsRoutes(webServer, profile),
        ...registerTaskRoutes(webServer, profile, loader),
        ...registerNpmReleaseAgeRoutes(webServer, profile),
    ];
    const disposers = routes.map((route) => webServer.register(route));
```

**依据 4 · 源码核查**：[lib/http/catalog.js:111-120](https://github.com/dshplugin/dsh-plugin-hub/blob/bfb21486df8daa7a5c984b4bfc7a03f33c781713/lib/http/catalog.js#L111-L120)

缓存命中可以直接返回。

<details>
<summary>查看原文（10行）</summary>

```text
                // refresh=1 跳过 TTL 缓存直接回源（「强制刷新」用）；成功后照样覆盖缓存，
                // 失败仍回退旧缓存，所以强制刷新不会把可用的旧数据弄丢。
                const cacheFile = catalogCacheFile(profile, isStats ? 'stats' : `plugins-${lang}`);
                const forceRefresh = url.searchParams.get('refresh') === '1';
                const cached = forceRefresh ? null : readCatalogCache(cacheFile, CATALOG_CACHE_TTL_MS);
                if (cached !== null) {
                    try {
                        sendJson(response, 200, JSON.parse(cached));
                        return;
                    }
```

</details>

**依据 5 · 源码核查**：[lib/http/install.js:195-226](https://github.com/dshplugin/dsh-plugin-hub/blob/bfb21486df8daa7a5c984b4bfc7a03f33c781713/lib/http/install.js#L195-L226)

并发复检、版本选择与实际后台任务接线。

<details>
<summary>查看原文（32行）</summary>

```text
                    let installSpec = pinVersion !== '' ? `${target}@${pinVersion}` : undefined;
                    if (installSpec === undefined && already === null) {
                        // 解析源与安装首选源一致，锁定的版本一定存在于真正会用的那个源；解析失败则不锁定，不阻断安装。
                        // 超时 5s：网络刚探测通过，卡住时也不能把安装请求拖到默认的 8s
                        const release = await lookupReleaseAge(target, ordered[0] ?? '', effectiveProxy, 5000);
                        if (release !== null && release.installable !== null)
                            installSpec = `${target}@${release.installable.version}`;
                    }
                    // 入队前复检：网络探测的 await 期间并发请求可能已通过上方检查，而此处到 startPluginMutation
                    // 之间无 await，JS 单线程保证同一目标至多一个任务，杜绝双击/并发双任务。
                    if (hasQueuedTarget(target)) {
                        sendJson(response, 409, { error: `already queued: ${target}` });
                        return;
                    }
                    // 后台启动 CLI；客户端轮询 /status 获取进度
                    const task = startPluginMutation({
                        // mode=update（已安装目标的覆盖更新）以 update 动作入队：
                        // 日志按 update 类别写入磁盘（update.start/done/fail），实际 CLI 执行仍是 add <target>@latest
                        action: mode === 'update' ? 'update' : 'add',
                        profile,
                        target,
                        // npm 安装时 target 是包名：displayTarget 固定展示仓库名，待重启行/前端恢复不因安装目标形态而变
                        displayTarget: githubRepoOf(displayRepo) ?? undefined,
                        // 覆盖更新：npm 命令显式 @latest（pnpm add 无版本对已存在依赖是幂等的，不加版本不会真更新）
                        updateNpm: mode === 'update',
                        // 运行中 loader：安装成功后把新插件热加载进 loader，非桌面端 + 纯服务端插件无需重启即生效
                        loader,
                        timeoutMs: COMMAND_TIMEOUT_MS,
                        env: mutationEnv(settings),
                        // 候选源（首选在前）：任务内遇到传输层失败时按顺序换源重试
                        registries: ordered,
                        installSpec,
```

</details>

**依据 6 · 源码核查**：[lib/services/install/task-queue.js:635-650](https://github.com/dshplugin/dsh-plugin-hub/blob/bfb21486df8daa7a5c984b4bfc7a03f33c781713/lib/services/install/task-queue.js#L635-L650)

成功时读回已装版本及检查 bundle 选择状态。

<details>
<summary>查看原文（16行）</summary>

```text
            task.exitCode = result.exitCode;
            task.timedOut = result.timedOut;
            if (task.status !== 'cancelled') {
                task.status = result.timedOut || result.exitCode !== 0 ? 'failed' : 'done';
                if (task.status === 'done') {
                    task.progress = 100;
                    // 实际装上的版本：目录版本可能滞后，客户端账本必须记这个值，否则「有更新」永久失真
                    if (!isGlobalNpm && action !== 'remove') {
                        const installed = installedVersionOf(profile, target);
                        if (installed !== null)
                            task.installedVersion = installed;
                    }
                    // 市场自更新：若 bundle 已被取消勾选，重启后市场不会出现，结果页要明确提示
                    if ((action === 'add' || action === 'update') && (target === 'dsh-plugin' || target.startsWith('dsh-plugin@'))
                        && !bundleIncludes(profile, 'dsh-plugin')) {
                        task.bundleDeselected = true;
```

</details>

#### 缺口

- 未运行任何主机设置界面
  **影响**：交互、热加载或重启是否按具体宿主构建呈现未知
  **进一步探讨**：在隔离 Profile 以已核实组件检查依赖与加载回执

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 目录候选来源与持久构建授权在哪些步骤有剩余风险？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

目录查询元数据校验用于确认条目与 npm 包的一致性，只有成功时记录映射，失败没有阻止后续处理。版本文本格式通过检查，也无法独立证明发布内容匹配预期来源。在没有显式版本且本项为新安装时，版本查询成功才设置精确候选；查询落空仍会进入安装。目录说明、映射完整与版本锁定是不同信号，管理员必须事先独立核对三者。

Profile 安装可能整理已有的构建授权，并在部分被拒构建的失败中写入持久授权后再次尝试。这个恢复过程减少处理旧配置的步骤，也提高了管理责任。共享 Profile 的操作者应先核对授权基线、限制可安装对象与记录结果，不能把一次界面同意理解为只产生当前任务的临时授权。取消装入任务仍应复核配置与已加载组件。

#### 证据与依据

**依据 1 · 源码核查**：[lib/http/install.js:124-145](https://github.com/dshplugin/dsh-plugin-hub/blob/bfb21486df8daa7a5c984b4bfc7a03f33c781713/lib/http/install.js#L124-L145)

版本校验与目录映射成功是不同检查，映射查询落空继续。

<details>
<summary>查看原文（22行）</summary>

```text
                    const pinVersion = typeof body.version === 'string'
                        ? body.version.trim()
                        : '';
                    if (pinVersion !== '' && !/^\d+\.\d+\.\d+(?:-[0-9A-Za-z.]+)?$/.test(pinVersion)) {
                        sendJson(response, 400, { error: 'invalid version' });
                        return;
                    }
                    // 已尝试的安装方式（供失败提 Issue 预填）：保持为空
                    const attempts = [];
                    // 目录插件安装：目录数据可能滞后于打包拆分，确认目录下发的 npm 目标确为该仓库的 DSH 包，
                    // 命中则记录 repo → 包名映射，客户端据此把依赖 key 匹配回仓库、列表立即显示「已安装」。
                    const catalogRepo = source === 'catalog' ? githubRepoOf(displayRepo) : null;
                    if (catalogRepo !== null) {
                        const catalogTargetIsDsh = await isDshNpmPackageForRepo(rawRepo, catalogRepo, settings.npmRegistry, effectiveProxy, pinVersion);
                        if (catalogTargetIsDsh)
                            recordResolvedNpmPackage(profile, catalogRepo, rawRepo);
                    }
                    // 命令行安装（目录外）受「启用 NPM 安装」开关控制；目录插件安装走目录白名单，不受开关影响。
                    if (source !== 'catalog' && !settings.enableNpmInstall) {
                        sendJson(response, 403, { error: 'npm installs are disabled by the security settings' });
                        return;
                    }
```

</details>

**依据 2 · 源码核查**：[lib/http/install.js:195-212](https://github.com/dshplugin/dsh-plugin-hub/blob/bfb21486df8daa7a5c984b4bfc7a03f33c781713/lib/http/install.js#L195-L212)

仅版本可解析时补固定 spec。

<details>
<summary>查看原文（18行）</summary>

```text
                    let installSpec = pinVersion !== '' ? `${target}@${pinVersion}` : undefined;
                    if (installSpec === undefined && already === null) {
                        // 解析源与安装首选源一致，锁定的版本一定存在于真正会用的那个源；解析失败则不锁定，不阻断安装。
                        // 超时 5s：网络刚探测通过，卡住时也不能把安装请求拖到默认的 8s
                        const release = await lookupReleaseAge(target, ordered[0] ?? '', effectiveProxy, 5000);
                        if (release !== null && release.installable !== null)
                            installSpec = `${target}@${release.installable.version}`;
                    }
                    // 入队前复检：网络探测的 await 期间并发请求可能已通过上方检查，而此处到 startPluginMutation
                    // 之间无 await，JS 单线程保证同一目标至多一个任务，杜绝双击/并发双任务。
                    if (hasQueuedTarget(target)) {
                        sendJson(response, 409, { error: `already queued: ${target}` });
                        return;
                    }
                    // 后台启动 CLI；客户端轮询 /status 获取进度
                    const task = startPluginMutation({
                        // mode=update（已安装目标的覆盖更新）以 update 动作入队：
                        // 日志按 update 类别写入磁盘（update.start/done/fail），实际 CLI 执行仍是 add <target>@latest
```

</details>

**依据 3 · 源码核查**：[lib/services/install/task-queue.js:911-928](https://github.com/dshplugin/dsh-plugin-hub/blob/bfb21486df8daa7a5c984b4bfc7a03f33c781713/lib/services/install/task-queue.js#L911-L928)

Profile 权限整理与操作主线的关系。

<details>
<summary>查看原文（18行）</summary>

```text
export async function runPluginMutation(options) {
    // operation 日志只在运行期存在（宿主结束后可能清掉），先开抓取，退出后按路径读取作为后备
    const profileDir = profileDirectory(options.profile);
    const logTap = createOperationLogTap(profileDir);
    // 装前修掉 allowBuilds 里的非版本 spec（`pkg@https://…` / `pkg@file:…`）：pnpm v11 在依赖
    // 解析前就会抛 ERR_PNPM_INVALID_VERSION_UNION，该 profile 里之后任何安装都会失败（#730）。
    // 这一步失败不影响主流程 —— 真有问题仍由 pnpm 的报错决定怎么提示。
    if (options.action !== 'remove' && (options.globalNpm ?? []).length === 0) {
        try {
            sanitizeAllowBuilds(options.profile);
        }
        catch { /* 读不到/写不进就按原样继续 */ }
    }
    let result = await spawnMutation(options);
    // allowBuilds 放行 / 装后入口校验都是 profile 专属（pnpm 装进 profile 的场景）；
    // 全局 npm 安装直接走 npm，无 pnpm allowBuilds 拦截、也不进 profile，跳过这两类恢复
    // 安装与更新（同为 add 通道执行）共享同一套恢复路径；卸载不适用
    if (options.action !== 'remove' && result.exitCode !== 0 && !result.timedOut && (options.globalNpm ?? []).length === 0) {
```

</details>

**依据 4 · 源码核查**：[lib/services/install/task-queue.js:953-961](https://github.com/dshplugin/dsh-plugin-hub/blob/bfb21486df8daa7a5c984b4bfc7a03f33c781713/lib/services/install/task-queue.js#L953-L961)

恢复步骤写入持久构建授权后重试，不承诺在任务失败时自动撤回。

```text
                if (options.task) {
                    options.task.status = 'running';
                    options.task.exitCode = null;
                    pushLine(options.task, `[allow build] ${keys.join(', ')}`);
                }
                for (const key of keys)
                    addAllowBuildsKey(options.profile, key);
                result = await spawnMutation(options);
            }
```

#### 缺口

- 没有实际 Profile 的许可和锁文件前后对照
  **影响**：不能证明受影响版本与授权增量符合用户预期
  **进一步探讨**：只在一次性 Profile 比较已备份状态及回读后的授权、依赖与回执

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 日志与恢复能力能否分辨安装故障及取消状态？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

新装路径先检查 registry 形式与网络，访问不到时返回可读错误并退出。已有安装的更新路径不走这段预检。生产解码采用跨分片 UTF-8 解码，有替换字符时尝试 GBK；这种回退依赖输入形态，不能作为读到任意中文输出的保证。在本次对照中，固定服务分支保留了检查逻辑，但两个测试文件不再含独立的 registry 协议断言或调用本地 HTTP 服务器的 npm mapping 专项测试。本次未运行其余测试，也不能从这两个文件证明全仓回归覆盖消失。

排队时取消会从队列移除。运行中取消会立即设置 cancelled 并尝试停止子进程。安装程序可能已经修改过 Profile，取消消息无权撤回全部副作用。将日志与当前 Profile 包版本、构建授权和加载状态同时对照，比只看进度面板更能说明实际结果。

#### 证据与依据

**依据 1 · 源码核查**：[lib/http/install.js:157-179](https://github.com/dshplugin/dsh-plugin-hub/blob/bfb21486df8daa7a5c984b4bfc7a03f33c781713/lib/http/install.js#L157-L179)

仅新装执行地址与预探测，失败返回可读原因。

<details>
<summary>查看原文（23行）</summary>

```text
                    // 安装前网络探测：探 registry 根而非具体包（404 是「包不存在」而非网络不通）；仅新安装执行，更新跳过。
                    // 首选源不通时按候选顺序继续探下一个，能通的那个提到首位供实际安装使用。
                    // 全部不通则 400 拦下并打 [network] 标记，客户端据此提示网络问题，而非插件问题。
                    let ordered = registries;
                    if (already === null) {
                        // 源地址必须带 http(s) 协议：缺协议或其它协议时直接给出可读错误，
                        // 而不是让后续请求抛出 `Protocol "http:" not supported` 这类底层报错。
                        const invalidRegistry = registries.find((r) => registryProtocol(r) === null);
                        if (invalidRegistry !== undefined) {
                            const error = lang === 'zh'
                                ? `[registry] 安装已中止：npm 源地址无效（${invalidRegistry}）。请在「设置 → NPM 源」中填写以 http:// 或 https:// 开头的完整地址，例如 https://registry.npmjs.org。`
                                : `[registry] install aborted: invalid npm registry URL (${invalidRegistry}). Set a full URL starting with http:// or https:// in Settings → npm registry, for example https://registry.npmjs.org.`;
                            sendJson(response, 400, { error, attempts });
                            return;
                        }
                        const tried = [];
                        let chosen = null;
                        for (const candidate of registries) {
                            tried.push(candidate);
                            const net = await probeUrl(`${candidate}/`, effectiveProxy, 6000);
                            if (net.ok) {
                                chosen = candidate;
                                break;
```

</details>

**依据 2 · 源码核查**：[lib/services/install/decode-output.js:7-29](https://github.com/dshplugin/dsh-plugin-hub/blob/bfb21486df8daa7a5c984b4bfc7a03f33c781713/lib/services/install/decode-output.js#L7-L29)

字节流解码与有条件的回退。

<details>
<summary>查看原文（23行）</summary>

```text
export class OutputDecoder {
    utf8 = new StringDecoder('utf8');
    gbk = null;
    push(chunk) {
        const text = this.utf8.write(chunk);
        if (!text.includes('\uFFFD'))
            return text;
        try {
            if (this.gbk === null)
                this.gbk = new TextDecoder('gbk');
            // 流式解码：跨 chunk 共享同一个 decoder，上一 chunk 尾的 GBK 首字节
            // 与本 chunk 的后续字节才能拼回整字（逐 chunk 新建会各自留下替换字符）。
            const gbk = this.gbk.decode(chunk, { stream: true });
            // GBK 能完整解出且（含中文，或本 chunk 全部字节都在等后续字节）才采用：
            // 纯 ASCII 或仍有替换字符时保持 UTF-8 结果
            if (!gbk.includes('\uFFFD') && (gbk === '' || /[\u4e00-\u9fff]/.test(gbk)))
                return gbk;
        }
        catch {
            // 无完整 ICU（TextDecoder 不支持 gbk）时退回 UTF-8 结果
        }
        return text;
    }
```

</details>

**依据 3 · 源码核查**：[lib/services/install/task-queue.js:98-116](https://github.com/dshplugin/dsh-plugin-hub/blob/bfb21486df8daa7a5c984b4bfc7a03f33c781713/lib/services/install/task-queue.js#L98-L116)

排队与运行中取消的不同效果。

<details>
<summary>查看原文（19行）</summary>

```text
export function cancelTask(id) {
    const task = tasks.get(id);
    if (!task)
        return false;
    if (task.status === 'pending') {
        const index = queue.findIndex((it) => it.task === task);
        if (index >= 0)
            queue.splice(index, 1);
        task.status = 'cancelled';
        pushLine(task, '[cancelled]');
        return true;
    }
    if (task.status === 'running') {
        task.status = 'cancelled';
        pushLine(task, '[cancelled]');
        const child = runningChildren.get(id);
        if (child)
            stopChild(child);
        return true;
```

</details>

**依据 4 · 源码核查**：[tests/npm-resolve.test.ts:35-40](https://github.com/dshplugin/dsh-plugin-hub/blob/bfb21486df8daa7a5c984b4bfc7a03f33c781713/tests/npm-resolve.test.ts#L35-L40)

剩下的尾部测试只断言元数据路径版本拼接。

```text
test('npmMetadataPath: latest by default, exact version when provided, scoped names encoded', () => {
  assert.equal(npmMetadataPath('dsh-whale-widget'), 'dsh-whale-widget/latest')
  assert.equal(npmMetadataPath('dsh-whale-widget', '0.4.2'), 'dsh-whale-widget/0.4.2')
  assert.equal(npmMetadataPath('dsh-whale-widget', 'v0.4.2'), 'dsh-whale-widget/0.4.2')
  assert.equal(npmMetadataPath('@scope/name', '1.2.3'), '%40scope%2Fname/1.2.3')
})
```

**依据 5 · 源码核查**：[tests/registry-fallback.test.ts:88-91](https://github.com/dshplugin/dsh-plugin-hub/blob/bfb21486df8daa7a5c984b4bfc7a03f33c781713/tests/registry-fallback.test.ts#L88-L91)

剩余末尾测试关注日志显示域名。

```text
test('registryHost: 只取主机名用于日志', () => {
  assert.equal(registryHost('https://registry.npmmirror.com/'), 'registry.npmmirror.com')
  assert.equal(registryHost('not a url'), 'not a url')
})
```

#### 缺口

- 没有固定发布组的实际日志编码、停止结果和安装副作用
  **影响**：目前只能判断代码的流程覆盖
  **进一步探讨**：用受控无业务数据的 Profile，验证中止后回读依赖、许可与真实加载状态

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 哪类管理员适合受控试用，新回执假设怎样验证？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

已经使用 Web 设置并能管理单次 Profile 状态的维护者，可先在一次性 Profile 浏览候选，随后用经过独立核实且来源、版本和授权范围明确的单个组件，观察 UI 与后台报告能否一致。从首次配置、复核目录与版本到查询日志都要占管理员时间。持续要维护目录可用性、权限基线和重启安排，失败需要回查依赖和许可。源码未给出可比工时或现金消耗。若环境禁止自动修改构建授权，停留在目录查询并从经批准的 CLI 流程执行实际变更。

一个待验证的改善是把目录映射检查、安装前的授权差异与真正执行后的配置账本放在同一个决策回执。管理员可在确认变更前知道是否触发额外许可，随后看到实际结果。可用同一组已核实包和无业务数据的 Profile 对照普通任务日志与该回执，比较正确识别来源、版本、授权变化的比例和审阅时间。如果回执增加误判或无法和磁盘回读匹配，应维持显式安装与独立审阅。

#### 证据与依据

**依据 1 · 源码核查**：[lib/http/install.js:133-145](https://github.com/dshplugin/dsh-plugin-hub/blob/bfb21486df8daa7a5c984b4bfc7a03f33c781713/lib/http/install.js#L133-L145)

当前映射是软检查，为对照设计提供问题来源。

<details>
<summary>查看原文（13行）</summary>

```text
                    // 目录插件安装：目录数据可能滞后于打包拆分，确认目录下发的 npm 目标确为该仓库的 DSH 包，
                    // 命中则记录 repo → 包名映射，客户端据此把依赖 key 匹配回仓库、列表立即显示「已安装」。
                    const catalogRepo = source === 'catalog' ? githubRepoOf(displayRepo) : null;
                    if (catalogRepo !== null) {
                        const catalogTargetIsDsh = await isDshNpmPackageForRepo(rawRepo, catalogRepo, settings.npmRegistry, effectiveProxy, pinVersion);
                        if (catalogTargetIsDsh)
                            recordResolvedNpmPackage(profile, catalogRepo, rawRepo);
                    }
                    // 命令行安装（目录外）受「启用 NPM 安装」开关控制；目录插件安装走目录白名单，不受开关影响。
                    if (source !== 'catalog' && !settings.enableNpmInstall) {
                        sendJson(response, 403, { error: 'npm installs are disabled by the security settings' });
                        return;
                    }
```

</details>

**依据 2 · 源码核查**：[lib/services/install/task-queue.js:635-645](https://github.com/dshplugin/dsh-plugin-hub/blob/bfb21486df8daa7a5c984b4bfc7a03f33c781713/lib/services/install/task-queue.js#L635-L645)

任务有实际版本回读，可做回执的一部分。

<details>
<summary>查看原文（11行）</summary>

```text
            task.exitCode = result.exitCode;
            task.timedOut = result.timedOut;
            if (task.status !== 'cancelled') {
                task.status = result.timedOut || result.exitCode !== 0 ? 'failed' : 'done';
                if (task.status === 'done') {
                    task.progress = 100;
                    // 实际装上的版本：目录版本可能滞后，客户端账本必须记这个值，否则「有更新」永久失真
                    if (!isGlobalNpm && action !== 'remove') {
                        const installed = installedVersionOf(profile, target);
                        if (installed !== null)
                            task.installedVersion = installed;
```

</details>

**依据 3 · 源码核查**：[lib/services/install/task-queue.js:953-961](https://github.com/dshplugin/dsh-plugin-hub/blob/bfb21486df8daa7a5c984b4bfc7a03f33c781713/lib/services/install/task-queue.js#L953-L961)

持久许可重试，是操作者必须单独核对的差异。

```text
                if (options.task) {
                    options.task.status = 'running';
                    options.task.exitCode = null;
                    pushLine(options.task, `[allow build] ${keys.join(', ')}`);
                }
                for (const key of keys)
                    addAllowBuildsKey(options.profile, key);
                result = await spawnMutation(options);
            }
```

#### 缺口

- 未实施和比较所提回执
  **影响**：不能据设计推断减少时间或返工
  **进一步探讨**：同一批受控变更逐项比较正确归因和实际耗时

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
