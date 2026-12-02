# DSH Plugin Hub

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[66e0e9b](https://github.com/dshplugin/dsh-plugin-hub/tree/66e0e9b5a5530d192f1106f578a65b872952c3a7)

<!-- BEGIN META -->
[![GitHub ★ 576](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=576&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/dshplugin/dsh-plugin-hub) [![npm 30d 50,786](https://img.shields.io/static/v1?label=npm+30d&message=50%2C786&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin) [![最新发布 2026-11-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin)
<!-- END META -->

> **功能**：在 DeepSeek Harness 设置中浏览社区插件，并管理本地安装、更新、卸载和任务日志。

> **亮点**：把设置里的目录查询、安装排队和失败回查串在一起。新版本把无效 registry 配置和部分中文输出问题暴露在更合适的步骤，见 [Q01](#research-q01)、[Q03](#research-q03)。

> **主要限制**：目录映射失败仍可继续，后台归一可能将未识别来源降为包名并改写持久许可。取消任务后也要核对状态变化，见 [Q02](#research-q02)、[Q03](#research-q03)。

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
  - [Q01 · 设置市场怎样完成目录查询及有回执的本地操作？](#detail-section-11)
  - [Q02 · 来源、版本与持久许可在哪些阶段受到约束？](#detail-section-12)
  - [Q03 · 新增解码和失败反馈在何处改善诊断？](#detail-section-13)
  - [Q04 · 哪一类试用值得承担配置、许可与恢复成本？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在同一 Web profile 中经常查找和维护扩展的用户，可从设置定位目标并回查变更结果。

直接用宿主 CLI 执行变更时，要另外查找候选、核对 npm 包名和版本，并保存操作输出。已有可信清单时，这条路径少依赖市场目录。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 设置市场 | 查找社区条目 | 依赖 Web host slots、locale 与服务端路由 |
| 目录代理与缓存 | 查询陈列并在网络异常时显示旧目录 | 缓存可能陈旧 |
| npm 变更任务 | 管理安装、更新和卸载 | 有 profile 与 CLI，需核对具体对象 |
| 失败诊断 | 区分配置、命令和声明入口问题 | 受输出编码和日志可读性限制 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| Web UI slots、locale 与宿主 webServer | 是 | 接入设置页和同源 API | 无此界面或 API |
| DSH CLI、有效 profile | 本地变更需要 | 启动 npm 对应 profile 变更 | 可能在任务启动前直接失败 |
| 可信 registry 与可达网络 | 新安装需要 | 查询版本和下载 | 首装预检或实际命令失败 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 搜索 | 用户查询目标并核实包身份 | 旧缓存只提供候选 |
| 预检与入队 | 目录目标可先查询映射，随后首装连通性校验与入队 | HTTP 错误或生成可轮询任务 |
| 核对 | 用户检查已装版本、声明入口及真实宿主加载 | 检查持久构建许可，必要时退出测试 profile |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 下载和临时 profile 存储 | 准备 CLI 与选可信源 | 流量、时间和现金额未知 |
| 持续使用 | 目录缓存与包存储 | 核对目录新鲜度及安装对象 | 更新发生频率未知 |
| 失败恢复 | 诊断日志与可能的重装 | 检查实际状态、许可和残留 | 未见完整状态回滚保证 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 设置内从目录到任务 | 宿主设置与后台任务相接 | 同任务节时与目标错误率 |
| 首装配置诊断 | 识别非法地址并前置返回 | 私有源、代理和不同宿主兼容性 |
| 调试输出 | 按条件 GBK 流式解码与补读 operation 日志 | Windows 真实成功率与长尾编码表现 |

> **思考**：目录映射失败仍可继续，后台归一可能将未识别来源降为包名并改写持久许可。取消任务后也要核对状态变化，见 [Q02](#research-q02)、[Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把设置里的目录查询、安装排队和失败回查串在一起。新版本把无效 registry 配置和部分中文输出问题暴露在更合适的步骤，见 [Q01](#research-q01)、[Q03](#research-q03)。

把设置槽位、宿主 routes、命令队列和按次流式解码分开便于故障归因。解码回退只在 UTF-8 出现替换字符时启动，记录实际输出对区分编码与真正安装故障很重要。

<a id="detail-section-5"></a>

### 1.4 主要限制

目录映射失败仍可继续，后台归一可能将未识别来源降为包名并改写持久许可。取消任务后也要核对状态变化，见 [Q02](#research-q02)、[Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

先在可丢弃的 Web profile 中动一个已确认的包，保存操作结果并核对加载后的版本。构建许可意外扩大、目标版本无法确认或依赖残留不明时停止并回到原生 CLI，见 [Q04](#research-q04)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持设置接入、市场缓存、队列、首装协议校验和部分失败诊断；真实宿主兼容性、镜像效果及同任务成本仍未知。

- 已检查：作者 README、包清单、源码路径 lib/http/catalog.js、lib/http/install.js、lib/index.js、lib/services/install/decode-output.js、lib/services/install/npm-resolve.js、lib/services/install/registry-fallback.js、lib/services/install/task-queue.js、lib/services/profile/profile.js、package.json、src/client/index.tsx 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核查根组件固定源码、分发入口、目录、registry 与任务处理。目录服务现状、目标市场包与真实宿主组合均未验证。
- 下一步：获准后以同一已核包、一次合法首装和一次非法源配置对照手工 CLI，核对结果、实装版本、构建许可差异以及退出成本。

**分析版本**

- **仓库**：[dshplugin/dsh-plugin-hub](https://github.com/dshplugin/dsh-plugin-hub)
- **版本号**：2.4.4（[固定提交 66e0e9b](https://github.com/dshplugin/dsh-plugin-hub/tree/66e0e9b5a5530d192f1106f578a65b872952c3a7)）
- **版本日期**：2026-11-26（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可试验一个事先列出目标准确身份、锁定版本和拟新增构建许可的确认计划。若同任务对照中风险漏报无改善或恢复成本上升，就放弃新增门槛，见 [Q04](#research-q04)。

获准后以同一已核包、一次合法首装和一次非法源配置对照手工 CLI，核对结果、实装版本、构建许可差异以及退出成本。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 86 | 3034 | — | — | 29743 |
| .js | source | 36 | 12832 | 10579 | 2339 | — |
| .mjs | source | 5 | 401 | 273 | 93 | — |
| .tsx | source | 26 | 5719 | 4536 | 1018 | — |
| .ts | source | 57 | 9568 | 6574 | 2602 | — |
| .ts | test | 32 | 3682 | 2760 | 768 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/dshplugin/dsh-plugin-hub/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 423](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=423&color=737b86&logo=github)](https://github.com/dshplugin/dsh-plugin-hub/issues?q=is%3Aissue+created%3A2026-11-02T02%3A09%3A25.610Z..2026-12-02T02%3A09%3A25.610Z) [![近30天关闭 430](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=430&color=737b86&logo=github)](https://github.com/dshplugin/dsh-plugin-hub/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T02%3A09%3A25.610Z..2026-12-02T02%3A09%3A25.610Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：Web profile 维护者怎样用设置内市场完成可追溯的单包变更，哪些风险需独立确认？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 设置市场怎样完成目录查询及有回执的本地操作？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

维护 Web profile 的用户可在设置找一个候选，再把已知 npm 对象提交给绑定 profile 的后台。普通 CLI 仍能完成变更，市场的增量在于把发现和回查放到一起。浏览器注册 locale 字典和 settings.section，再挂载市场组件。目录按界面语言取中英文索引，优先读本地 TTL 缓存，回源失败时可读任意年龄的旧缓存，无可读缓存才报 502。用户在网络故障下仍可能看见目录，但条目的版本及可安装性需另核。任务入队前后重查同一目标，避免本进程内并发重复，随后客户端轮询；可见条目、任务回执和实际宿主加载对应不同阶段。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.tsx:17-30](https://github.com/dshplugin/dsh-plugin-hub/blob/66e0e9b5a5530d192f1106f578a65b872952c3a7/src/client/index.tsx#L17-L30)

接入宿主 locale 服务与设置槽位。

<details>
<summary>查看原文（14行）</summary>

```text
export const name = NS
export const inject = ['slots', 'locale']

export function apply(ctx: HubClientContext): void {
  ctx.effect(() => ctx.locale.register(NS, { zh, en }), `${NS}: dictionaries`)
  const t = ctx.locale.bind(NS)
  ctx.slots.inject('settings.section', () => ctx.slots.register({
    name: 'settings.section',
    id: NS,
    order: 60,
    label: () => t('nav'),
    locale: NS,
    inject: () => ({ t, locale: ctx.locale }),
  }, () => h(PluginHubSection, { t, locale: ctx.locale })))
```

</details>

**依据 2 · 源码核查**：[lib/http/catalog.js:105-141](https://github.com/dshplugin/dsh-plugin-hub/blob/66e0e9b5a5530d192f1106f578a65b872952c3a7/lib/http/catalog.js#L105-L141)

从语言化源刷新，网络错误仍可能返回旧缓存。

<details>
<summary>查看原文（37行）</summary>

```text
                // 都取英文目录，避免非中文用户拿到中文插件描述。
                const lang = url.searchParams.get('lang') === 'zh' ? 'zh' : 'en';
                const target = isStats
                    ? 'https://api.dsh-plugin.org/stats.json'
                    : `https://api.dsh-plugin.org/plugins.${lang}.json`;
                // 1 小时本地缓存：命中直接返回（跨重启生效，插件市场秒开），未命中才走 curl 拉远程。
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
                    catch {
                        // 缓存正文损坏：忽略，走重新拉取并覆盖写盘
                    }
                }
                const r = await fetchCatalogOnce(target, proxy);
                if (!r.ok || r.body === '') {
                    // 实时拉取失败：退回任意年龄的本地缓存（上次成功数据），
                    // 避免证书吊销受阻 / 网络抖动时整个插件市场打不开 —— 数据可能过期，但好过空白。
                    const stale = readCatalogCache(cacheFile, Number.POSITIVE_INFINITY);
                    if (stale !== null) {
                        try {
                            sendJson(response, 200, JSON.parse(stale));
                            return;
                        }
                        catch {
                            // 备用缓存也损坏：落到下面的 502
                        }
                    }
                    // 带上 curl 退出码与 stderr 末行：只回 error 字段时，用户贴出来的响应里
                    // 没有任何可诊断信息
                    sendJson(response, 502, { error: 'catalog fetch failed', detail: r.detail });
```

</details>

**依据 3 · 源码核查**：[lib/http/install.js:203-225](https://github.com/dshplugin/dsh-plugin-hub/blob/66e0e9b5a5530d192f1106f578a65b872952c3a7/lib/http/install.js#L203-L225)

再次检查同一目标后创建带 profile 和 loader 接线的后台任务。

<details>
<summary>查看原文（23行）</summary>

```text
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
```

</details>

#### 缺口

- 目录服务的现时可用性与旧索引平均年龄未知
  **影响**：不能估算查找节时或安装命中率
  **进一步探讨**：用同版本真实宿主记录目录时间戳，并比较断网重开时的搜索与包身份核对结果

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 来源、版本与持久许可在哪些阶段受到约束？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、工程质量与复用

#### 完整回答

新增 npm 安装的连通性预检先校验候选 registry URL 的 http/https 协议，非法配置在该预检探测和入队前返回可读错误；已装对象的更新跳过这段首装预检。目录安装的仓库和包名映射查询更早执行，协议有效时可能已发出元数据请求，协议无效时该查询直接返回失败。源在根探测可达后才前置；首选源发布年龄查询成功时可锁具体版本，显式版本优先，查询失败仍可继续未锁定的安装。目录包与仓库的匹配成功时记映射，匹配失败在所引代码中没有阻断，因此栏内显示不能充当完整身份保证。后台执行会尝试整理原有构建许可，指定失败分支会写入持久许可并重试。保守策略应在隔离 profile 中手工核对包、版本和构建写入，错误变得好读并不降低长期许可负担。

新版归一保留精确版本，并为可识别的 Git 来源保留仓库级键；不识别的 spec 仍会降为裸包名。预清理用 Map 顺序写入，归一冲突时后处理值覆盖同键旧值；失败恢复的增补也会给归一后的键写 true。应另核对 profile 的持久许可差异。

#### 证据与依据

**依据 1 · 源码核查**：[lib/http/install.js:124-145](https://github.com/dshplugin/dsh-plugin-hub/blob/66e0e9b5a5530d192f1106f578a65b872952c3a7/lib/http/install.js#L124-L145)

验证显式版本并写入成功解析的目录映射；未命中没有进入拒绝分支。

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

**依据 2 · 源码核查**：[lib/http/install.js:157-202](https://github.com/dshplugin/dsh-plugin-hub/blob/66e0e9b5a5530d192f1106f578a65b872952c3a7/lib/http/install.js#L157-L202)

首装执行协议和连通性检查，查询到可安装版本才锁定。

<details>
<summary>查看原文（46行）</summary>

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
                            }
                        }
                        if (chosen === null) {
                            // 错误消息按界面语言输出，让用户看清是网络问题而非插件问题
                            const hosts = tried.map(registryHost).join(' → ');
                            const error = lang === 'zh'
                                ? `[network] 安装已中止：安装前无法连接到 npm 源（${hosts}）—— 您的网络似乎不通或被拦截（断网 / DNS 解析失败 / 防火墙 / 代理配置问题）。这不是插件本身的问题，请检查网络连接或代理设置，运行「系统诊断」检测各通道连通性后重试。`
                                : `[network] install aborted: cannot reach the npm registry (${hosts}) before install — your network connection appears to be down or blocked (DNS / proxy / firewall). This is not a problem with the plugin itself. Check your connection or proxy settings, run the connectivity diagnostic, then retry.`;
                            sendJson(response, 400, { error, attempts });
                            return;
                        }
                        ordered = [chosen, ...registries.filter((r) => r !== chosen)];
                    }
                    // 新安装锁定「已过发布冷却期」的最高稳定版：pnpm 对发布还不满 24 小时的版本会不提示地回退，
                    // 锁定后装到的就是预期版本。更新已有目标时客户端已按冷却期筛选，继续走 @latest。
                    let installSpec = pinVersion !== '' ? `${target}@${pinVersion}` : undefined;
                    if (installSpec === undefined && already === null) {
                        // 解析源与安装首选源一致，锁定的版本一定存在于真正会用的那个源；解析失败则不锁定，不阻断安装。
                        // 超时 5s：网络刚探测通过，卡住时也不能把安装请求拖到默认的 8s
                        const release = await lookupReleaseAge(target, ordered[0] ?? '', effectiveProxy, 5000);
                        if (release !== null && release.installable !== null)
                            installSpec = `${target}@${release.installable.version}`;
                    }
```

</details>

**依据 3 · 源码核查**：[lib/services/install/registry-fallback.js:23-39](https://github.com/dshplugin/dsh-plugin-hub/blob/66e0e9b5a5530d192f1106f578a65b872952c3a7/lib/services/install/registry-fallback.js#L23-L39)

协议检测接收 HTTP 和 HTTPS。

<details>
<summary>查看原文（17行）</summary>

```text
/**
 * registry 地址的协议：只接受 http / https。
 * 缺协议（`registry.npmjs.org`）或其它协议（ftp: 等）返回 null —— 调用方据此给出
 * 可读错误，而不是让 node:https 抛 `Protocol "http:" not supported`（见 #930）。
 */
export function registryProtocol(value) {
    try {
        const protocol = new URL(normalizeRegistry(value)).protocol;
        if (protocol === 'https:')
            return 'https';
        if (protocol === 'http:')
            return 'http';
        return null;
    }
    catch {
        return null;
    }
```

</details>

**依据 4 · 源码核查**：[lib/services/install/task-queue.js:911-942](https://github.com/dshplugin/dsh-plugin-hub/blob/66e0e9b5a5530d192f1106f578a65b872952c3a7/lib/services/install/task-queue.js#L911-L942)

命令前清理许可，特定构建错误后持久写入并重试。

<details>
<summary>查看原文（32行）</summary>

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
        const output = `${result.stderr}\n${result.stdout}`;
        // git 源：pnpm 打印的 key@url 提示
        if (output.includes('ERR_PNPM_GIT_DEP_PREPARE_NOT_ALLOWED')) {
            const key = parseAllowBuildsKey(output);
            if (key !== null) {
                if (options.task) {
                    // 首次尝试已把任务标为失败；重置它，让重试重新以 running 任务形式流式输出进度。
                    options.task.status = 'running';
                    options.task.exitCode = null;
                    pushLine(options.task, `[allow build] ${key}`);
                }
                addAllowBuildsKey(options.profile, key);
                result = await spawnMutation(options);
            }
```

</details>

**依据 5 · 源码核查**：[lib/services/install/npm-resolve.js:48-60](https://github.com/dshplugin/dsh-plugin-hub/blob/66e0e9b5a5530d192f1106f578a65b872952c3a7/lib/services/install/npm-resolve.js#L48-L60)

目录映射查询独立校验构造后的 URL，协议有效即发请求，非法直接返回 false。

<details>
<summary>查看原文（13行）</summary>

```text
export function isDshNpmPackageForRepo(packageName, repo, registry = '', proxy = '', version = '') {
    if (packageName === '' || repo === '')
        return Promise.resolve(false);
    const base = registry === '' ? 'https://registry.npmjs.org' : registry.replace(/\/+$/, '');
    const url = `${base}/${npmMetadataPath(packageName, version)}`;
    // registry 允许 http（自建 / 内网源常见），按协议选 http / https 模块；
    // 协议非法时不发请求，避免 node:https 抛 `Protocol "http:" not supported`（#930）。
    const protocol = registryProtocol(url);
    if (protocol === null)
        return Promise.resolve(false);
    const get = protocol === 'http' ? httpGet : httpsGet;
    return new Promise((resolve) => {
        const req = get(url, { timeout: REQUEST_TIMEOUT_MS }, (res) => {
```

</details>

**依据 6 · 源码核查**：[lib/services/profile/profile.js:207-238](https://github.com/dshplugin/dsh-plugin-hub/blob/66e0e9b5a5530d192f1106f578a65b872952c3a7/lib/services/profile/profile.js#L207-L238)

精确版本原样保留，可识别 Git 规范到仓库键，无法识别时退回包名。

<details>
<summary>查看原文（32行）</summary>

```text
export function safeAllowBuildsKey(key) {
    const at = key.startsWith('@') ? key.indexOf('@', 1) : key.indexOf('@');
    if (at <= 0)
        return key;
    const name = key.slice(0, at);
    const spec = key.slice(at + 1);
    if (EXACT_VERSION_RE.test(spec))
        return key;
    const repo = gitRepoKeyOf(spec);
    return repo === null ? name : `${name}@${repo}`;
}
/**
 * git-hosted spec → pnpm 认的 repo key。pnpm 报错里打印的是实际 fetch 的 tarball 地址
 * （codeload / bitbucket get / GitLab `-/archive`），直接写回会被当版本解析；
 * 归一成 `git+<repo>.git` 后 pnpm 走 gitRepos 规则匹配。认不出则返回 null。
 */
function gitRepoKeyOf(spec) {
    if (spec.startsWith('git+'))
        return spec;
    const github = /^https:\/\/codeload\.github\.com\/([^/]+)\/([^/]+)\/tar\.gz\//.exec(spec);
    if (github !== null)
        return `git+https://github.com/${github[1]}/${github[2]}.git`;
    const bitbucket = /^https:\/\/bitbucket\.org\/([^/]+)\/([^/]+)\/get\//.exec(spec);
    if (bitbucket !== null)
        return `git+https://bitbucket.org/${bitbucket[1]}/${bitbucket[2]}.git`;
    // GitLab / Gitea 等：https://host/owner/repo/-/archive/<ref>/...
    const generic = /^https:\/\/([^/]+)\/(.+?)\/-\/archive\/[^/]+\//.exec(spec);
    if (generic !== null)
        return `git+https://${generic[1]}/${generic[2]}.git`;
    if (/^https?:\/\/.+\.git(?:#.*)?$/.test(spec))
        return `git+${spec}`;
    return null;
```

</details>

**依据 7 · 源码核查**：[lib/services/profile/profile.js:244-262](https://github.com/dshplugin/dsh-plugin-hub/blob/66e0e9b5a5530d192f1106f578a65b872952c3a7/lib/services/profile/profile.js#L244-L262)

Map 顺序重建，后值覆盖归一到同键的先值，最终写回。

<details>
<summary>查看原文（19行）</summary>

```text
export function sanitizeAllowBuilds(profile) {
    const file = join(profileDirectory(profile), 'pnpm-workspace.yaml');
    let yaml = '';
    try {
        yaml = readFileSync(file, 'utf8');
    }
    catch {
        return false;
    }
    if (Array.from(yaml.matchAll(ALLOW_BLOCK_RE)).length === 0)
        return false;
    const before = readAllowBuilds(yaml);
    const after = new Map();
    for (const [k, v] of before)
        after.set(safeAllowBuildsKey(k), v);
    if (after.size === before.size && Array.from(after).every(([k, v]) => before.get(k) === v))
        return false;
    writeFileSync(file, writeAllowBuilds(yaml, after));
    return true;
```

</details>

**依据 8 · 源码核查**：[lib/services/profile/profile.js:274-283](https://github.com/dshplugin/dsh-plugin-hub/blob/66e0e9b5a5530d192f1106f578a65b872952c3a7/lib/services/profile/profile.js#L274-L283)

失败恢复所用增补会以 true 覆盖归一后的键。

<details>
<summary>查看原文（10行）</summary>

```text
export function addAllowBuildsKey(profile, key) {
    const file = join(profileDirectory(profile), 'pnpm-workspace.yaml');
    let yaml = '';
    try {
        yaml = readFileSync(file, 'utf8');
    }
    catch { /* 文件不存在，下方创建 */ }
    const map = readAllowBuilds(yaml);
    map.set(safeAllowBuildsKey(key), 'true');
    writeFileSync(file, writeAllowBuilds(yaml, map));
```

</details>

#### 缺口

- 私有 HTTP 镜像、代理和宿主组合的版本解析结果未实测
  **影响**：只支持条件式试用且不能把 URL 通过、镜像可信与安装验证混为一项
  **进一步探讨**：在控制范围内比较合法 HTTPS 源、可信内网 HTTP 源与非法地址的拒绝点及实际版本

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 新增解码和失败反馈在何处改善诊断？

**研究主题**：功能与机制、工程质量与复用、效果与总成本

#### 完整回答

后台每次启动独立维护 stdout 和 stderr 两个解码器，先用有跨块缓冲的 UTF-8，出现替换字符时在该分支以 GBK 流式尝试，接受无替换且含中文或者暂时为空的结果。GBK 处理由 UTF-8 异常触发，不能推断任意编码、混合流或流末都能无损还原。命令退出成功后还有分发入口存在性检查，失败会撤销待重启提示并将任务改为失败；这条路径未显示将已安装文件回滚。失败或超时且输出还没有错误码时，可回读 operation 日志补充诊断。对运维来说这给出了排错材料，可靠证据仍需同时包含实际安装版本和重新加载后界面或能力。

排队阶段取消只移除未启动项目，运行中取消则设置 cancelled 并尝试终止当前子进程。固定取消分支没有快照还原；部分其他重试路径对 cancelled 有守卫，因此仍应复查磁盘和构建许可，不能把状态标签当成没有过写入。

#### 证据与依据

**依据 1 · 源码核查**：[lib/services/install/decode-output.js:6-28](https://github.com/dshplugin/dsh-plugin-hub/blob/66e0e9b5a5530d192f1106f578a65b872952c3a7/lib/services/install/decode-output.js#L6-L28)

UTF-8 缓冲和按异常触发的 GBK 回退具有不同接受条件。

<details>
<summary>查看原文（23行）</summary>

```text
import { StringDecoder } from 'node:string_decoder';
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
```

</details>

**依据 2 · 源码核查**：[lib/services/install/task-queue.js:413-429](https://github.com/dshplugin/dsh-plugin-hub/blob/66e0e9b5a5530d192f1106f578a65b872952c3a7/lib/services/install/task-queue.js#L413-L429)

每次子进程为两个通道分别建解码器，并前置检查 CLI。

<details>
<summary>查看原文（17行）</summary>

```text
    const spawnOnce = (attemptArgs, registry) => new Promise((resolveOnce) => {
        let stdout = '';
        let stderr = '';
        // 每次 spawn 独立解码器：中文 Windows 下 dsh/pnpm 可能输出 GBK，需按流判定编码
        const stdoutDecoder = new OutputDecoder();
        const stderrDecoder = new OutputDecoder();
        let timedOut = false;
        let settled = false;
        let child;
        try {
            // 独立 CLI 场景（file: 'dsh'，宿主加载器走 node bin 不经过这里）：先探测 dsh 是否在 PATH。
            // 命令缺失时各平台报错形态不同（GBK 乱码 / spawn ENOENT），统一前置拦截并打 ASCII 标记
            // [dsh-missing]，前端据此精准提示「dsh 未加入 PATH」而不是笼统的插件失败。
            if (invocation.file === 'dsh' && !commandOnPath('dsh', env)) {
                const detail = '[dsh-missing] the dsh CLI was not found on this machine (DeepSeek Harness not installed, or dsh not on the PATH)';
                if (task) {
                    task.status = 'failed';
```

</details>

**依据 3 · 源码核查**：[lib/services/install/task-queue.js:966-1002](https://github.com/dshplugin/dsh-plugin-hub/blob/66e0e9b5a5530d192f1106f578a65b872952c3a7/lib/services/install/task-queue.js#L966-L1002)

安装后验证声明文件，按条件从日志补证。

<details>
<summary>查看原文（37行）</summary>

```text
    // pnpm 安装本身成功，但目标包声明分发的文件缺失（分发物缺构建产物 / 缺声明的补丁）→ 判为失败：
    // 撤销刚登记的待重启，避免用户重启时宿主加载残缺包直接崩溃。
    // 全局 npm 安装不进 profile（profile deps 里没有这些包），跳过入口校验
    if (options.action !== 'remove' && result.exitCode === 0 && !result.timedOut && (options.globalNpm ?? []).length === 0) {
        const verified = verifyInstalledEntry(options.profile, options.target);
        if (verified.name !== null && verified.missing !== null) {
            clearPendingRestart(options.displayTarget ?? options.target);
            const detail = `[packaging] ${verified.name}: declared file missing: ${verified.missing} (the published package is missing this file — report it to the author)`;
            if (options.task && options.task.status !== 'cancelled') {
                options.task.status = 'failed';
                options.task.exitCode = null;
                options.task.progress = 0;
                pushLine(options.task, detail);
            }
            return { exitCode: 1, timedOut: false, error: `declared file missing: ${verified.missing}`, stdout: result.stdout, stderr: `${result.stderr}\n${detail}` };
        }
    }
    // 宿主只把一行摘要（`dsh: plugin command failed; diagnostics: <path>`）回显到控制台、真正的报错
    // 写进该日志文件时，前端拿不到任何错误特征、只能归为「未知」。按该路径回捞日志尾部补进失败信息。
    // 只在输出本就不含错误码时回捞 —— pnpm 已回显报错时无需多读一次文件。
    // 超时同样回捞：被强杀前 pnpm 往往已经把真实原因写进 operation 日志。
    if ((result.exitCode !== 0 || result.timedOut) && !/\bERR_[A-Z0-9_]+\b/.test(`${result.stderr}\n${result.stdout}`)) {
        const output = `${result.stderr}\n${result.stdout}`;
        const backfilled = tappedLog !== '' ? tappedLog : backfillOperationLog(output, profileDir);
        if (backfilled !== null) {
            if (options.task && options.task.status !== 'cancelled') {
                pushLine(options.task, '[pnpm log] DSH did not echo pnpm output — recovered the operation log from disk');
                for (const line of backfilled.split(/\r?\n/))
                    if (line.trim() !== '')
                        pushLine(options.task, line.trimEnd());
            }
            result = { ...result, stderr: `${result.stderr}\n${backfilled}` };
        }
        else if (options.task && options.task.status !== 'cancelled') {
            if (operationLogPathOf(output) !== null) {
                // 诊断路径在、日志却取不到：留一行证据，否则下一次同类上报又只剩宿主那句摘要、看不出根因
                pushLine(options.task, '[pnpm log] the host-reported diagnostics log could not be read from disk (missing, empty, or unreadable)');
```

</details>

**依据 4 · 源码核查**：[lib/services/install/task-queue.js:92-119](https://github.com/dshplugin/dsh-plugin-hub/blob/66e0e9b5a5530d192f1106f578a65b872952c3a7/lib/services/install/task-queue.js#L92-L119)

区分排队移除和运行中标记并终止当前子进程。

<details>
<summary>查看原文（28行）</summary>

```text
/**
 * 取消排队中或运行中的任务。
 * - pending：立即移出队列（从未 spawn）。
 * - running：杀掉子进程；队列 worker 随后取下一个。
 * 任务不存在或已结束时返回 false。
 */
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
    }
    return false;
}
```

</details>

**依据 5 · 源码核查**：[lib/services/install/task-queue.js:588-612](https://github.com/dshplugin/dsh-plugin-hub/blob/66e0e9b5a5530d192f1106f578a65b872952c3a7/lib/services/install/task-queue.js#L588-L612)

镜像切换和全局 npm 的特定重试判断 cancelled。

<details>
<summary>查看原文（25行）</summary>

```text
        let result = await spawnOnce(args, activeRegistry);
        // 传输层失败（超时 / 连接重置 / DNS / 5xx）才换下一个公共镜像；404、版本不存在、鉴权错误
        // 保持原样，否则会掩盖作者侧问题或装到滞后版本。整段超时也不再换源，避免耗时翻倍。
        for (const candidate of candidates.slice(1)) {
            if (task?.status === 'cancelled' || result.exitCode === 0 || result.timedOut)
                break;
            if (!isTransportFailure(`${result.stderr}\n${result.stdout}`))
                break;
            if (task) {
                pushLine(task, `[registry-fallback] ${registryHost(activeRegistry ?? '')} unreachable — retrying with ${registryHost(candidate)}`);
            }
            activeRegistry = candidate;
            result = await spawnOnce(args, candidate);
        }
        // npm 11 的 arborist peer-set bug（`Cannot read properties of null (reading 'children')`）
        // 会让 `npm install -g` 在解析阶段直接崩溃。首次失败后自动带 `--legacy-peer-deps` 重试一次：
        // 跳过 peer 自动解析即可绕过该 bug；二次尝试仍失败则保留其错误信息，不掩盖真正的原因。
        if (isGlobalNpm && result.exitCode !== 0 && !result.timedOut && task?.status !== 'cancelled') {
            const retryArgs = ['install', '-g', '--legacy-peer-deps', ...(globalNpm ?? [])];
            const retryExecuted = `npm install -g --legacy-peer-deps ${(globalNpm ?? []).join(' ')}`;
            if (task && !task.attempts.includes(retryExecuted))
                task.attempts.push(retryExecuted);
            if (task)
                pushLine(task, '[npm] peer-set resolution crashed npm (known npm bug) — retrying with --legacy-peer-deps');
            result = await spawnOnce(retryArgs, activeRegistry);
```

</details>

**依据 6 · 源码核查**：[lib/services/install/task-queue.js:614-638](https://github.com/dshplugin/dsh-plugin-hub/blob/66e0e9b5a5530d192f1106f578a65b872952c3a7/lib/services/install/task-queue.js#L614-L638)

特定磁盘复查和结果改判明确跳过 cancelled，保留取消终态。

<details>
<summary>查看原文（25行）</summary>

```text
        // 超时被强杀 ≠ 没装上：命中的安装可能已经写入磁盘（日志里 pnpm 已打印 Done，只是 dsh 进程迟迟不退出
        // 而被我们超时掐掉）。判失败之前先复核 profile —— 目标已在依赖里、且声明分发的入口文件都在，
        // 就按成功收尾，避免「其实装好了却报安装失败」并被自动归档成未知失败。
        if (result.timedOut && !wasInstalled && action !== 'remove' && !isGlobalNpm && task?.status !== 'cancelled') {
            const verified = verifyInstalledEntry(profile, target);
            if (verified.name !== null && verified.missing === null) {
                result = { ...result, timedOut: false, exitCode: 0, error: null };
                if (task)
                    pushLine(task, '[timeout] the install had already completed — treating it as a success');
            }
        }
        // 重复卸载：依赖已经不在 profile 里，pnpm 拒绝移除并报「没有这个依赖」。
        // 与卸载成功同义（用户要的结果已达成），按成功收尾，避免误报失败、误提 Issue。
        if (!result.timedOut && task?.status !== 'cancelled'
            && isAlreadyRemoved(action, `${result.stderr}\n${result.stdout}`)) {
            result = { ...result, exitCode: 0, error: null };
            if (task)
                pushLine(task, '[already removed] the package is no longer in the profile — treating it as uninstalled');
        }
        // 统一终态后处理：exitCode/status/needsRestart 以最后一次尝试为准
        if (task) {
            task.exitCode = result.exitCode;
            task.timedOut = result.timedOut;
            if (task.status !== 'cancelled') {
                task.status = result.timedOut || result.exitCode !== 0 ? 'failed' : 'done';
```

</details>

#### 缺口

- 中文 Windows 的真实子进程编码和流尾表现未知
  **影响**：不能断言诊断从此完整或定位耗时降低
  **进一步探讨**：以固定合成中英文日志覆盖拆分、截尾及异常输出，并在获准时对照同版本 Windows CLI

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 哪一类试用值得承担配置、许可与恢复成本？

**研究主题**：采用判断、效果与总成本、新假设与验证、缺陷与关键质疑

#### 完整回答

经常在同一 Web profile 寻找和管理 DSH 插件、愿意核对一个明确 npm 包的维护者适合有限试用。首次成本是配置 Web 宿主、CLI、可信 registry 和可丢弃测试 profile，持续成本包括独立核对安装目标、目录陈旧和版本，异常时检查实际残留与恢复构建策略，时间和现金支出未知。对于已有固定可信清单、只偶尔装一个包的用户，原生 CLI 少用一层目录代理。可测试的设计是先显示不可变安装计划，列明已核身份、解析版本和拟新增的构建许可，确认后提交。对照同一任务的当前流程，记录对象错误数、额外动作与恢复负担；如果风险漏报未下降而操作成本明显增加，就不采用新门槛。当前实现的预检与日志为这一假设提供参照，尚未显示完整确认流程。

#### 证据与依据

**依据 1 · 源码核查**：[lib/http/install.js:193-223](https://github.com/dshplugin/dsh-plugin-hub/blob/66e0e9b5a5530d192f1106f578a65b872952c3a7/lib/http/install.js#L193-L223)

队列可绑定候选锁定版本及 profile，但首装版本解析失败存在回退。

<details>
<summary>查看原文（31行）</summary>

```text
                    // 新安装锁定「已过发布冷却期」的最高稳定版：pnpm 对发布还不满 24 小时的版本会不提示地回退，
                    // 锁定后装到的就是预期版本。更新已有目标时客户端已按冷却期筛选，继续走 @latest。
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
```

</details>

**依据 2 · 源码核查**：[lib/services/install/task-queue.js:911-942](https://github.com/dshplugin/dsh-plugin-hub/blob/66e0e9b5a5530d192f1106f578a65b872952c3a7/lib/services/install/task-queue.js#L911-L942)

已实现的持久许可和重试会产生额外退出成本。

<details>
<summary>查看原文（32行）</summary>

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
        const output = `${result.stderr}\n${result.stdout}`;
        // git 源：pnpm 打印的 key@url 提示
        if (output.includes('ERR_PNPM_GIT_DEP_PREPARE_NOT_ALLOWED')) {
            const key = parseAllowBuildsKey(output);
            if (key !== null) {
                if (options.task) {
                    // 首次尝试已把任务标为失败；重置它，让重试重新以 running 任务形式流式输出进度。
                    options.task.status = 'running';
                    options.task.exitCode = null;
                    pushLine(options.task, `[allow build] ${key}`);
                }
                addAllowBuildsKey(options.profile, key);
                result = await spawnMutation(options);
            }
```

</details>

**依据 3 · 源码核查**：[lib/services/install/task-queue.js:966-993](https://github.com/dshplugin/dsh-plugin-hub/blob/66e0e9b5a5530d192f1106f578a65b872952c3a7/lib/services/install/task-queue.js#L966-L993)

实现能区分安装命令与声明入口缺失并保留诊断。

<details>
<summary>查看原文（28行）</summary>

```text
    // pnpm 安装本身成功，但目标包声明分发的文件缺失（分发物缺构建产物 / 缺声明的补丁）→ 判为失败：
    // 撤销刚登记的待重启，避免用户重启时宿主加载残缺包直接崩溃。
    // 全局 npm 安装不进 profile（profile deps 里没有这些包），跳过入口校验
    if (options.action !== 'remove' && result.exitCode === 0 && !result.timedOut && (options.globalNpm ?? []).length === 0) {
        const verified = verifyInstalledEntry(options.profile, options.target);
        if (verified.name !== null && verified.missing !== null) {
            clearPendingRestart(options.displayTarget ?? options.target);
            const detail = `[packaging] ${verified.name}: declared file missing: ${verified.missing} (the published package is missing this file — report it to the author)`;
            if (options.task && options.task.status !== 'cancelled') {
                options.task.status = 'failed';
                options.task.exitCode = null;
                options.task.progress = 0;
                pushLine(options.task, detail);
            }
            return { exitCode: 1, timedOut: false, error: `declared file missing: ${verified.missing}`, stdout: result.stdout, stderr: `${result.stderr}\n${detail}` };
        }
    }
    // 宿主只把一行摘要（`dsh: plugin command failed; diagnostics: <path>`）回显到控制台、真正的报错
    // 写进该日志文件时，前端拿不到任何错误特征、只能归为「未知」。按该路径回捞日志尾部补进失败信息。
    // 只在输出本就不含错误码时回捞 —— pnpm 已回显报错时无需多读一次文件。
    // 超时同样回捞：被强杀前 pnpm 往往已经把真实原因写进 operation 日志。
    if ((result.exitCode !== 0 || result.timedOut) && !/\bERR_[A-Z0-9_]+\b/.test(`${result.stderr}\n${result.stdout}`)) {
        const output = `${result.stderr}\n${result.stdout}`;
        const backfilled = tappedLog !== '' ? tappedLog : backfillOperationLog(output, profileDir);
        if (backfilled !== null) {
            if (options.task && options.task.status !== 'cancelled') {
                pushLine(options.task, '[pnpm log] DSH did not echo pnpm output — recovered the operation log from disk');
                for (const line of backfilled.split(/\r?\n/))
```

</details>

#### 缺口

- 未见相同合格任务的 CLI 对照与恢复实测
  **影响**：无法确定 GUI 能省时或降低误操作
  **进一步探讨**：在临时 profile 上记录每次结果和前后状态，对照直接 CLI 后再决定是否扩到常用环境

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
