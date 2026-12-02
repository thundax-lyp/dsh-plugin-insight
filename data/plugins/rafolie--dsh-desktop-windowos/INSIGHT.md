# DSH Desktop WindowOS 启动插件

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[5419e67](https://github.com/RAFOLIE/dsh-desktop-windowos/tree/5419e676622fccdf1983d1cfdf61625a3460a0ee)

<!-- BEGIN META -->
[![GitHub ★ 24](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=24&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/RAFOLIE/dsh-desktop-windowos) [![npm 30d 1,104](https://img.shields.io/static/v1?label=npm+30d&message=1%2C104&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-desktop-plugin) [![最新发布 2026-09-11](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-11&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-desktop-plugin)
<!-- END META -->

> **功能**：Windows 宿主上的桌面外壳安装、更新、快捷方式与启动入口。

> **亮点**：将安装、作业状态、快捷方式与启动接到宿主工具，见 [Q01](#research-q01)、[Q02](#research-q02)。

> **主要限制**：下载校验只在元数据存在并支持时核摘要，更新替换也缺写失败时的自动恢复证明，见 [Q03](#research-q03)。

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
  - [Q01 · 根组件是宿主插件还是独立 Windows 应用？](#detail-section-11)
  - [Q02 · 什么时候发生下载、更新或启动？](#detail-section-12)
  - [Q03 · 发布资产和更新恢复的防护是什么？](#detail-section-13)
  - [Q04 · 退出与手工安装的成本如何比较？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：管理 Windows 上的 DSH Web 和已获批准的桌面外壳，反复需要启动或兼容更新。

由操作者独立验收和安装批准的桌面资产，或继续浏览器 Web。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | 启动 | 启动已有批准外壳 | 独立进程 | 
 | 安装与更新 | 获取 Windows 发布资产 | 要验证签名和恢复 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | Windows 和匹配 DSH Tools | 主要路径 | 管理桌面文件与启动 | 非 Windows 保持不执行 | 
 | 发布元数据、下载通道 | 首次及更新 | 选择 Windows 应用资产 | 缺下载无法安装 | 
 | 作业服务 | 可选 | 后台显示安装 | 改用内联 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 准备 | 核对实际包名及组织审批 | 已知批准版本和工作环境 | 
 | 观察 | 核对启动后各状态与发布来源 | 用 Web 保留原流程 | 
 | 退出 | 确认进程、资产和快捷方式 | 分别核对插件与桌面文件 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | Windows 客户端与发布资产 | 核对来源、策略和文件目录 | 耗时未知 | 
 | 持续 | 自动更新可改本地文件 | 审计资产和保留独立恢复点 | 存储与更新成本未量化 | 
 | 退出 | Web 入口和原软件版本 | 结束进程与管理残留 | 没有插件级清理证明 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 启动 | 调用宿主工具定位或安装现有窗口 | 实际运行体验 | 
 | 更新 | 判断版本并改写文件 | 操作系统验证与恢复 | 
 | 退场 | 人工可回 Web | 已装文件与进程独立 |

> **思考**：下载校验只在元数据存在并支持时核摘要，更新替换也缺写失败时的自动恢复证明，见 [Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：将安装、作业状态、快捷方式与启动接到宿主工具，见 [Q01](#research-q01)、[Q02](#research-q02)。

分离宿主启动、可选作业与平台安装逻辑。

<a id="detail-section-5"></a>

### 1.4 主要限制

下载校验只在元数据存在并支持时核摘要，更新替换也缺写失败时的自动恢复证明，见 [Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

先观察安装、文件来源和退出的具体成本。[Q04](#research-q04) 未确认发布资产和系统策略之前继续用浏览器 Web。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查实际根入口、默认更新和校验范围。Windows 安装、签名与卸载未验证。

- 已检查：作者 README、包清单、源码路径 package.json、plugin/cordis.patch.yml、plugin/lib/config.js、plugin/lib/installer.js、plugin/lib/launcher.js、plugin/lib/runtime.js、plugin/package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：根 DSH 包与共同 plugin 源码；本轮不审计独立桌面产品。
- 下一步：获授权的隔离 Windows 环境核对发布签名、切换和退场。

**分析版本**

- **仓库**：[RAFOLIE/dsh-desktop-windowos](https://github.com/RAFOLIE/dsh-desktop-windowos)
- **版本号**：1.5.13（[固定提交 5419e67](https://github.com/RAFOLIE/dsh-desktop-windowos/tree/5419e676622fccdf1983d1cfdf61625a3460a0ee)）
- **版本日期**：2026-10-15（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

用经批准的 Windows 测试环境，对照人工更新与宿主工具在来源核验、状态可见和退出步骤上的耗时，见 [Q04](#research-q04)。

获授权的隔离 Windows 环境核对发布签名、切换和退场。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 24 | 1857 | — | — | 40449 |
| .js | source | 6 | 702 | 551 | 162 | — |
| .ts | source | 15 | 2866 | 2494 | 253 | — |
| .ts | test | 2 | 431 | 376 | 30 | — |
| .cjs | source | 1 | 34 | 29 | 5 | — |
| .tsx | source | 5 | 2235 | 1987 | 139 | — |
| .mjs | test | 2 | 113 | 108 | 1 | — |
| .cjs | test | 12 | 1155 | 1081 | 85 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/RAFOLIE/dsh-desktop-windowos/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/RAFOLIE/dsh-desktop-windowos/issues?q=is%3Aissue+created%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/RAFOLIE/dsh-desktop-windowos/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：Windows 操作者能否通过宿主少做发布资产维护，同时确保文件来源和退出可核对？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 根组件是宿主插件还是独立 Windows 应用？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

固定根清单声明 dsh-desktop-plugin，导出 plugin/lib，补丁也来自 plugin/；该子包清单同名同版本，宿主实际调用的是同份安装实现。独立 Tauri 桌面应用是启动目标，试用评估以插件安装入口为准。日常使用可继续浏览器，已有 Windows 上可通过宿主启动桌面窗口。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:12-38](https://github.com/RAFOLIE/dsh-desktop-windowos/blob/5419e676622fccdf1983d1cfdf61625a3460a0ee/package.json#L12-L38)

根包导出、文件和 bundle。

<details>
<summary>查看原文（27行）</summary>

```text
  "main": "plugin/lib/index.js",
  "types": "plugin/lib/types/index.d.ts",
  "exports": {
    ".": {
      "types": "./plugin/lib/types/index.d.ts",
      "default": "./plugin/lib/index.js"
    },
    "./package.json": "./package.json"
  },
  "files": [
    "plugin/lib",
    "plugin/src",
    "plugin/cordis.patch.yml",
    "plugin/README.md"
  ],
  "engines": {
    "node": "^22.19 || >=24"
  },
  "peerDependencies": {
    "@deepseek-ai/cordis": "^4.0.1-rc.1",
    "@deepseek-ai/dsh-tools": "*",
    "@deepseek-ai/schemastery": "^3.18.1"
  },
  "dsh": {
    "bundle": {
      "patch": "./plugin/cordis.patch.yml"
    }
```

</details>

**依据 2 · 源码核查**：[plugin/package.json:2-20](https://github.com/RAFOLIE/dsh-desktop-windowos/blob/5419e676622fccdf1983d1cfdf61625a3460a0ee/plugin/package.json#L2-L20)

子清单同一公开名及版本。

<details>
<summary>查看原文（19行）</summary>

```text
  "name": "dsh-desktop-plugin",
  "description": "Install and launch the dsh-desktop-windowos desktop shell: auto-downloads and auto-updates the exe from GitHub Releases, creates desktop shortcuts (app + web UI), and exposes a desktop_launch tool. First run of the unsigned exe shows Windows SmartScreen - click More info > Run anyway.",
  "version": "1.5.13",
  "license": "MIT",
  "repository": {
    "type": "git",
    "url": "https://github.com/RAFOLIE/dsh-desktop-windowos.git",
    "directory": "plugin"
  },
  "type": "module",
  "main": "lib/index.js",
  "types": "lib/types/index.d.ts",
  "exports": {
    ".": {
      "types": "./lib/types/index.d.ts",
      "default": "./lib/index.js"
    },
    "./src/*": "./src/*",
    "./package.json": "./package.json"
```

</details>

**依据 3 · 源码核查**：[plugin/lib/runtime.js:120-150](https://github.com/RAFOLIE/dsh-desktop-windowos/blob/5419e676622fccdf1983d1cfdf61625a3460a0ee/plugin/lib/runtime.js#L120-L150)

Windows 工具、已有文件和作业。

<details>
<summary>查看原文（31行）</summary>

```text
        async execute(_args, exec) {
            if (process.platform !== 'win32') {
                return { status: 'windows-only' };
            }
            const exePath = exePathOf(config);
            if (deps.exists(exePath)) {
                // Self-heal the web shortcut too, but never block the launch on it.
                await ensureWebShortcut(config, deps)
                    .catch(error => { logger.warn(`dsh-desktop-plugin: web shortcut failed: ${String(error)}`); });
                deps.launch(exePath);
                return { status: 'launched', exePath };
            }
            // The jobs service is optional in minimal compositions; ctx.jobs is
            // undefined there and the install falls back to the inline path below.
            if (config.backgroundInstall && ctx.jobs !== undefined) {
                try {
                    const jobId = ctx.jobs.start({
                        kind: 'desktop',
                        label: 'install + launch dsh-desktop-windowos',
                        ...(exec.agent !== undefined ? { owner: exec.agent } : {}),
                        run: () => startInstallJob(config, deps, logger),
                    });
                    return { status: 'installing', jobId };
                }
                catch (error) {
                    // E.g. no job controller serves this composition (dsh-tool-jobs not
                    // loaded) — the registry refuses the start, so install inline.
                    logger.warn(`dsh-desktop-plugin: background install unavailable (${String(error)}); installing inline`);
                }
            }
            // Foreground fallback: couple the cooperative install to the caller's
```

</details>

#### 缺口

- 根包实际 registry 交付未验证
  **影响**：只能确认固定源码身份
  **进一步探讨**：核对所选包装的实际入口和 Windows 环境

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 什么时候发生下载、更新或启动？

**研究主题**：功能与机制、工程质量与复用、依赖、兼容与流程

#### 完整回答

Windows 宿主应用插件时，默认自动安装、快捷方式和自动更新为真。启动初始化异步等待来源，安装和更新检查都有失败日志；已有文件能直接尝试使用。显式工具可走可选后台 job，缺服务或不能开 job 时走内联。非 Windows 返回平台状态。

#### 证据与依据

**依据 1 · 源码核查**：[plugin/lib/config.js:15-26](https://github.com/RAFOLIE/dsh-desktop-windowos/blob/5419e676622fccdf1983d1cfdf61625a3460a0ee/plugin/lib/config.js#L15-L26)

默认策略。

<details>
<summary>查看原文（12行）</summary>

```text
export const Config = z.object({
    autoInstall: z.boolean().default(true),
    createShortcut: z.boolean().default(true),
    createWebShortcut: z.boolean().default(true),
    installDir: z.string().default(defaultInstallDir()),
    shortcutName: z.string().default('DeepSeek Harness'),
    webShortcutName: z.string().default('DeepSeek Harness Web'),
    webUrl: z.string().default('http://127.0.0.1:3080'),
    repoSlug: z.string().default('RAFOLIE/dsh-desktop-windowos'),
    autoUpdate: z.boolean().default(true),
    assetProxy: z.string().default(''),
    backgroundInstall: z.boolean().default(true),
```

</details>

**依据 2 · 源码核查**：[plugin/lib/runtime.js:120-164](https://github.com/RAFOLIE/dsh-desktop-windowos/blob/5419e676622fccdf1983d1cfdf61625a3460a0ee/plugin/lib/runtime.js#L120-L164)

作业和内联。

<details>
<summary>查看原文（45行）</summary>

```text
        async execute(_args, exec) {
            if (process.platform !== 'win32') {
                return { status: 'windows-only' };
            }
            const exePath = exePathOf(config);
            if (deps.exists(exePath)) {
                // Self-heal the web shortcut too, but never block the launch on it.
                await ensureWebShortcut(config, deps)
                    .catch(error => { logger.warn(`dsh-desktop-plugin: web shortcut failed: ${String(error)}`); });
                deps.launch(exePath);
                return { status: 'launched', exePath };
            }
            // The jobs service is optional in minimal compositions; ctx.jobs is
            // undefined there and the install falls back to the inline path below.
            if (config.backgroundInstall && ctx.jobs !== undefined) {
                try {
                    const jobId = ctx.jobs.start({
                        kind: 'desktop',
                        label: 'install + launch dsh-desktop-windowos',
                        ...(exec.agent !== undefined ? { owner: exec.agent } : {}),
                        run: () => startInstallJob(config, deps, logger),
                    });
                    return { status: 'installing', jobId };
                }
                catch (error) {
                    // E.g. no job controller serves this composition (dsh-tool-jobs not
                    // loaded) — the registry refuses the start, so install inline.
                    logger.warn(`dsh-desktop-plugin: background install unavailable (${String(error)}); installing inline`);
                }
            }
            // Foreground fallback: couple the cooperative install to the caller's
            // cancellation signal so an aborted call stops the download.
            const abort = new AbortController();
            const onAbort = () => { abort.abort(exec.signal.reason); };
            exec.signal.addEventListener('abort', onAbort, { once: true });
            try {
                const result = await ensureInstalled(config, deps, abort.signal);
                await ensureWebShortcut(config, deps)
                    .catch(error => { logger.warn(`dsh-desktop-plugin: web shortcut failed: ${String(error)}`); });
                deps.launch(result.exePath);
                return { status: 'launched', exePath: result.exePath };
            }
            finally {
                exec.signal.removeEventListener('abort', onAbort);
            }
```

</details>

**依据 3 · 源码核查**：[plugin/lib/runtime.js:174-208](https://github.com/RAFOLIE/dsh-desktop-windowos/blob/5419e676622fccdf1983d1cfdf61625a3460a0ee/plugin/lib/runtime.js#L174-L208)

实际初始化与平台判断。

<details>
<summary>查看原文（35行）</summary>

```text
export function apply(ctx, config, deps = runtimeDeps()) {
    const resolved = resolveConfig(config);
    const logger = ctx.logger;
    if (process.platform !== 'win32') {
        logger.info('dsh-desktop-plugin: non-Windows host, staying idle');
    }
    else if (resolved.autoInstall) {
        // Install runs detached from activation so a slow or failing download
        // never blocks DSH startup; the tool re-runs it on demand.
        void ensureInstalled(resolved, deps)
            .then(result => {
            logger.info(`dsh-desktop-plugin: exe ready at ${result.exePath}`
                + `${result.downloaded ? ' (downloaded)' : ''}${result.shortcut ? ', shortcut refreshed' : ''}`);
        })
            .catch(error => { logger.warn(`dsh-desktop-plugin: install failed: ${String(error)}`); })
            // Upgrade check after install settles; the rename-aside swap is safe
            // even while the app is running.
            .then(() => (resolved.autoUpdate
            ? ensureUpdated(resolved, deps)
                .then(update => {
                if (update.updated)
                    logger.info(`dsh-desktop-plugin: exe upgraded ${update.fromVersion} -> ${update.toVersion}`);
            })
                .catch(error => { logger.warn(`dsh-desktop-plugin: update check failed: ${String(error)}`); })
            : undefined))
            // The web .url shortcut is independent of the exe download; run it
            // after install settles so the exe icon is available whenever possible.
            .finally(() => ensureWebShortcut(resolved, deps)
            .then(web => {
            if (web.created)
                logger.info(`dsh-desktop-plugin: web shortcut ready at ${web.path}`);
        })
            .catch(error => { logger.warn(`dsh-desktop-plugin: web shortcut failed: ${String(error)}`); }));
    }
    ctx.tools.register(buildDesktopTool(ctx, resolved, deps));
```

</details>

#### 缺口

- 真实 job 取消和启动并发未测
  **影响**：需观察真实安装状态
  **进一步探讨**：只在隔离宿主核对计划与回执

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 发布资产和更新恢复的防护是什么？

**研究主题**：缺陷与关键质疑

#### 完整回答

只从已配置的发布元数据取资产，校验大小，识别到 SHA-256 才核摘要；未给摘要或算法不同会退回支持的检查，从源码不能推断发行资产已完成系统签名验证。更新前比较版本，用旧文件改名后写新文件，当前函数没有新文件写入失败时自动恢复的代码。已有文件启动路径也不能以下载检查代替运行前独立验收。

#### 证据与依据

**依据 1 · 源码核查**：[plugin/lib/installer.js:73-84](https://github.com/RAFOLIE/dsh-desktop-windowos/blob/5419e676622fccdf1983d1cfdf61625a3460a0ee/plugin/lib/installer.js#L73-L84)

实际检查规则。

<details>
<summary>查看原文（12行）</summary>

```text
/** Size (+optional sha256 digest) verification for downloaded assets —
 *  what makes mirror transfers trustworthy. */
export function verifyBytes(bytes, size, digest) {
    if (Number.isFinite(size) && bytes.length !== size)
        return false;
    if (digest === undefined)
        return true;
    const hex = digest.replace(/^sha256:/, '');
    if (hex === digest)
        return true; // unknown algorithm: size-only contract
    const got = createHash('sha256').update(bytes).digest('hex');
    return got.toLowerCase() === hex.toLowerCase();
```

</details>

**依据 2 · 源码核查**：[plugin/lib/installer.js:313-329](https://github.com/RAFOLIE/dsh-desktop-windowos/blob/5419e676622fccdf1983d1cfdf61625a3460a0ee/plugin/lib/installer.js#L313-L329)

安装与已有文件。

<details>
<summary>查看原文（17行）</summary>

```text
export async function ensureInstalled(config, deps, signal) {
    const exePath = ensureWithin(config.installDir, exePathOf(config));
    let downloaded = false;
    if (!deps.exists(exePath)) {
        const body = await deps.fetchText(`https://api.github.com/repos/${config.repoSlug}/releases/latest`);
        const asset = pickExeAssetMeta(body);
        const assetUrl = resolveAssetUrl(config, asset.url);
        const bytes = await deps.fetchBytes(assetUrl, signal, got => verifyBytes(got, asset.size, asset.digest));
        deps.mkdir(config.installDir);
        deps.writeFile(exePath, bytes);
        downloaded = true;
    }
    let shortcut = false;
    if (config.createShortcut) {
        await deps.createShortcut(exePath, config.installDir, safeFileName(config.shortcutName));
        shortcut = true;
    }
```

</details>

**依据 3 · 源码核查**：[plugin/lib/installer.js:372-389](https://github.com/RAFOLIE/dsh-desktop-windowos/blob/5419e676622fccdf1983d1cfdf61625a3460a0ee/plugin/lib/installer.js#L372-L389)

更新版本和覆盖次序。

<details>
<summary>查看原文（18行）</summary>

```text
export async function ensureUpdated(config, deps) {
    const exePath = ensureWithin(config.installDir, exePathOf(config));
    const none = { exePath, updated: false, fromVersion: '', toVersion: '' };
    if (!deps.exists(exePath))
        return none;
    const body = await deps.fetchText(`https://api.github.com/repos/${config.repoSlug}/releases/latest`);
    const asset = pickExeAssetMeta(body);
    if (asset.version === '')
        return none;
    const current = await deps.readExeVersion(exePath);
    if (current === '' || compareVersions(asset.version, current) <= 0)
        return none;
    const bytes = await deps.fetchBytes(resolveAssetUrl(config, asset.url), undefined, got => verifyBytes(got, asset.size, asset.digest));
    const oldPath = `${exePath}.old`;
    deps.removeFile(oldPath);
    deps.rename(exePath, oldPath);
    deps.writeFile(exePath, bytes);
    return { exePath, updated: true, fromVersion: current, toVersion: asset.version };
```

</details>

#### 缺口

- 真实发布资产签名和写失败恢复未验
  **影响**：不支持无监督更新
  **进一步探讨**：使用官方批准资产做隔离宿主验收

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 退出与手工安装的成本如何比较？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

已有批准的 Windows 环境才考虑观察。比较独立人工安装与宿主入口的来源核查、启动、快捷方式和重启所需时间。启动器产生独立进程，退出宿主并不等价于退出桌面外壳，资产与快捷方式需另核。若来源、运行策略或更新清理不清，回 Web。

#### 证据与依据

**依据 1 · 源码核查**：[plugin/lib/launcher.js:11-18](https://github.com/RAFOLIE/dsh-desktop-windowos/blob/5419e676622fccdf1983d1cfdf61625a3460a0ee/plugin/lib/launcher.js#L11-L18)

独立进程。

```text
export function launchDesktop(exePath) {
    const child = spawn(exePath, [], {
        cwd: undefined,
        detached: true,
        stdio: 'ignore',
        windowsHide: false,
    });
    child.unref();
```

**依据 2 · 源码核查**：[plugin/lib/runtime.js:174-208](https://github.com/RAFOLIE/dsh-desktop-windowos/blob/5419e676622fccdf1983d1cfdf61625a3460a0ee/plugin/lib/runtime.js#L174-L208)

插件加载期变更。

<details>
<summary>查看原文（35行）</summary>

```text
export function apply(ctx, config, deps = runtimeDeps()) {
    const resolved = resolveConfig(config);
    const logger = ctx.logger;
    if (process.platform !== 'win32') {
        logger.info('dsh-desktop-plugin: non-Windows host, staying idle');
    }
    else if (resolved.autoInstall) {
        // Install runs detached from activation so a slow or failing download
        // never blocks DSH startup; the tool re-runs it on demand.
        void ensureInstalled(resolved, deps)
            .then(result => {
            logger.info(`dsh-desktop-plugin: exe ready at ${result.exePath}`
                + `${result.downloaded ? ' (downloaded)' : ''}${result.shortcut ? ', shortcut refreshed' : ''}`);
        })
            .catch(error => { logger.warn(`dsh-desktop-plugin: install failed: ${String(error)}`); })
            // Upgrade check after install settles; the rename-aside swap is safe
            // even while the app is running.
            .then(() => (resolved.autoUpdate
            ? ensureUpdated(resolved, deps)
                .then(update => {
                if (update.updated)
                    logger.info(`dsh-desktop-plugin: exe upgraded ${update.fromVersion} -> ${update.toVersion}`);
            })
                .catch(error => { logger.warn(`dsh-desktop-plugin: update check failed: ${String(error)}`); })
            : undefined))
            // The web .url shortcut is independent of the exe download; run it
            // after install settles so the exe icon is available whenever possible.
            .finally(() => ensureWebShortcut(resolved, deps)
            .then(web => {
            if (web.created)
                logger.info(`dsh-desktop-plugin: web shortcut ready at ${web.path}`);
        })
            .catch(error => { logger.warn(`dsh-desktop-plugin: web shortcut failed: ${String(error)}`); }));
    }
    ctx.tools.register(buildDesktopTool(ctx, resolved, deps));
```

</details>

**依据 3 · 源码核查**：[plugin/lib/installer.js:372-389](https://github.com/RAFOLIE/dsh-desktop-windowos/blob/5419e676622fccdf1983d1cfdf61625a3460a0ee/plugin/lib/installer.js#L372-L389)

历史文件与更新。

<details>
<summary>查看原文（18行）</summary>

```text
export async function ensureUpdated(config, deps) {
    const exePath = ensureWithin(config.installDir, exePathOf(config));
    const none = { exePath, updated: false, fromVersion: '', toVersion: '' };
    if (!deps.exists(exePath))
        return none;
    const body = await deps.fetchText(`https://api.github.com/repos/${config.repoSlug}/releases/latest`);
    const asset = pickExeAssetMeta(body);
    if (asset.version === '')
        return none;
    const current = await deps.readExeVersion(exePath);
    if (current === '' || compareVersions(asset.version, current) <= 0)
        return none;
    const bytes = await deps.fetchBytes(resolveAssetUrl(config, asset.url), undefined, got => verifyBytes(got, asset.size, asset.digest));
    const oldPath = `${exePath}.old`;
    deps.removeFile(oldPath);
    deps.rename(exePath, oldPath);
    deps.writeFile(exePath, bytes);
    return { exePath, updated: true, fromVersion: current, toVersion: asset.version };
```

</details>

#### 缺口

- 全周期退出未运行
  **影响**：保留浏览器路径
  **进一步探讨**：检查实际安装目录、运行状态和回 Web

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
