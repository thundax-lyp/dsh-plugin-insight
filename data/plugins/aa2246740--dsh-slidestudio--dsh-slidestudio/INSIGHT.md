# DSH SlideStudio

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[2c04b69](https://github.com/aa2246740/dsh-slidestudio/tree/2c04b6916c898920bd32894e8c60352b255a6985/dsh-slidestudio)

<!-- BEGIN META -->
[![GitHub ★ 31](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=31&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/aa2246740/dsh-slidestudio)
<!-- END META -->

> **功能**：将演示文稿工作台接入 DeepSeek Harness，设计上支持资料生成、页面编辑和可修改的 PPTX 输出。

> **亮点**：把可恢复的工作界面和宿主入口组织在同一个插件载入周期。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：能否交付可编辑文稿依赖模型、渲染制品、项目数据和 PPTX 打开后的内容。[Q03](#research-q03) [Q04](#research-q04)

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
  - [Q01 · 文稿制作接到 DSH 的哪个用户入口？](#detail-section-11)
  - [Q02 · 宿主与本地编辑进程怎样协作？](#detail-section-12)
  - [Q03 · MCP 和生成质量依赖哪些能力？](#detail-section-13)
  - [Q04 · 资料、工程状态和最终文件的边界是什么？](#detail-section-14)
  - [Q05 · 如何证明比 Markdown 大纲加手动 PowerPoint 更省？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：反复将需求、调研或课件转成演示稿的 DSH 使用者，可在宿主直接进入项目。[Q01](#research-q01)

从聊天取 Markdown 大纲，在办公软件中手工排版和整理图表。[Q05](#research-q05)

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

| 能力 | 主要用途 | 边界 |
| --- | --- | --- |
| 工作台 | 建立和修改资料稿 | 需界面与运行时可用 |
| 生成和交付 | 草稿及 PPTX 验收 | 需要模型、渲染制品和目标办公软件 |
| MCP | 在支持宿主注册 slides-mcp | 默认关闭且依赖 mcpManager |

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| DSH、Node、本机 sidecar | 主体需要 | 运行工作台 | 无法打开编辑器 |
| 宿主长上下文模型与浏览器运行时 | 生成场景需要 | 草稿及渲染 | 对应生成或检查受限 |
| mcpManager 和功能开关 | 可选 | 登记外部工具 | 跳过可选注册 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 开项目 | 用户从 DSH 导入非敏感材料 | 确认工作区及首次打开 |
| 生成与修改 | 用户测试分页、恢复和调整 | 页面及状态可复查 |
| 导出 | 用户打开 PPTX 核对对象 | 编辑失败则回原流程 |

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知和未知 |
| --- | --- | --- | --- |
| 接入 | Node、模型和渲染运行时 | 检查版本与路径 | 冷启动耗时未测 |
| 持续 | 模型调用和磁盘 | 校稿与导出复核 | 实际资源未量化 |
| 退出 | 保留源材料与文件 | 迁移或恢复 | 旧项目恢复未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 编辑工作台 | 宿主接线与 Web 入口 | 实际安装和首开 |
| 模型与渲染 | 文档说明前置条件 | 实际画面质量 |
| PPTX 交付 | 作者描述可编辑导出 | 对象复编辑与字体兼容 |

> **思考**：能否交付可编辑文稿依赖模型、渲染制品、项目数据和 PPTX 打开后的内容。[Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把可恢复的工作界面和宿主入口组织在同一个插件载入周期。[Q01](#research-q01) [Q02](#research-q02)

独立检查 sidecar 就绪、MCP 可选登记以及项目数据路径。[Q02](#research-q02) [Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-5"></a>

### 1.4 主要限制

能否交付可编辑文稿依赖模型、渲染制品、项目数据和 PPTX 打开后的内容。[Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-6"></a>

### 1.5 使用建议

使用目标办公软件打开小样改文字与图表，记录耗时及无法恢复的步骤。[Q05](#research-q05)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持宿主与 Web 连接以及部分依赖状态，未生成或打开实际 PPTX。

- 已检查：作者 README、包清单、源码路径 dsh-slidestudio/README.md、dsh-slidestudio/cordis.patch.yml、dsh-slidestudio/package.json、dsh-slidestudio/src/client/index.tsx、dsh-slidestudio/src/dsh-slidestudio.ts、dsh-slidestudio/src/editor-sidecar.ts、dsh-slidestudio/src/mcp-register.ts 及固定范围 inventory；组件：dsh-slidestudio。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定子包的 Host、Web、sidecar 与依赖接线。其 sibling 服务由包依赖位置明确，成品未运行验收。
- 下一步：检查固定文件与源码分支，未安装或生成演示文稿。

**分析版本**

- **仓库**：[aa2246740/dsh-slidestudio](https://github.com/aa2246740/dsh-slidestudio)
- **版本号**：0.4.0（[固定提交 2c04b69](https://github.com/aa2246740/dsh-slidestudio/tree/2c04b6916c898920bd32894e8c60352b255a6985)）
- **版本日期**：2026-12-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

同一用户从资料到可修改文件耗时减少且不损失图表能力，否则保留人工基线。[Q05](#research-q05)

检查固定文件与源码分支，未安装或生成演示文稿。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 9 | 1998 | 1814 | 217 | — |
| .md | source | 1 | 53 | — | — | 666 |
| .mjs | source | 8 | 1207 | 1129 | 35 | — |
| .tsx | source | 1 | 483 | 402 | 55 | — |
| .ts | source | 7 | 653 | 563 | 59 | — |
| .ts | test | 4 | 525 | 494 | 7 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/aa2246740/dsh-slidestudio/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=3&color=737b86&logo=github)](https://github.com/aa2246740/dsh-slidestudio/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=3&color=737b86&logo=github)](https://github.com/aa2246740/dsh-slidestudio/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：检验办公室用户在 DSH 导入资料后，能否经编辑、恢复和导出交付可进一步修改的 PPTX。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 文稿制作接到 DSH 的哪个用户入口？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

用户可在 DSH 先选配模型后打开演示文稿工作台，利用已有资料做初稿。固定插件提供个人面板或单独导航，以及 DSH 会话内的入口。相对独立聊天后复制大纲，这条宿主接线可以保持生成会话与文稿入口关联。作者描述支持原生可编辑导出，应以同版本实际文件验证。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-slidestudio/package.json:16-35](https://github.com/aa2246740/dsh-slidestudio/blob/2c04b6916c898920bd32894e8c60352b255a6985/dsh-slidestudio/package.json#L16-L35)

宿主、客户端和 bundle 入口

<details>
<summary>查看原文（20行）</summary>

```text
  "exports": {
    ".": {
      "types": "./lib/types/dsh-slidestudio.d.ts",
      "default": "./lib/dsh-slidestudio.js"
    },
    "./client": {
      "types": "./lib/types/client/index.d.ts",
      "default": "./lib/client.js"
    },
    "./package.json": "./package.json",
    "./locale/*.json": "./locale/*.json"
  },
  "dsh": {
    "client": {
      "inject": [],
      "platform": "web"
    },
    "bundle": {
      "patch": "./cordis.patch.yml"
    }
```

</details>

**依据 2 · 源码核查**：[dsh-slidestudio/src/client/index.tsx:414-432](https://github.com/aa2246740/dsh-slidestudio/blob/2c04b6916c898920bd32894e8c60352b255a6985/dsh-slidestudio/src/client/index.tsx#L414-L432)

独立导航和会话项登记

<details>
<summary>查看原文（19行）</summary>

```text
function registerStandalone(ctx: ClientContext): () => void {
  const stops = [
    ctx.slots.inject('sidebar.panellist', () =>
      ctx.slots.register(
        { name: 'sidebar.panellist', id: PANEL, order: -9, label: () => slideTitle() },
        SlidesEntryIcon,
      ),
    ),
  ]
  return () => {
    for (const stop of stops) stop()
  }
}

export function apply(ctx: ClientContext) {
  currentLang = activeLang(ctx)
  // Keep a fallback main destination for older Personal versions without open().
  ctx.slots.inject('main', () => ctx.slots.register({ name: 'main', key: PANEL }, StandaloneSlidesPage))
  registerSessionEntry(ctx)
```

</details>

**依据 3 · 作者声明**：[dsh-slidestudio/README.md:37-45](https://github.com/aa2246740/dsh-slidestudio/blob/2c04b6916c898920bd32894e8c60352b255a6985/dsh-slidestudio/README.md#L37-L45)

作者列出的编辑与导出类型

```text
## Features

- Multi-format attachment parsing (PPTX, DOCX, XLSX, PDF, images, text) with multi-level OOXML chart extraction and provenance tracking
- Live AI generation with progress, stop, continue, disconnect guards, and recovery cards
- Direct canvas editing for text, images, shapes, tables, and charts, plus Master / Layout Mode
- Scoped element annotations for AI revisions with automatic pre-edit snapshots and one-click restore
- Hybrid native editable PPTX export with embedded Excel chart workbooks for PowerPoint / WPS
- Multi-model catalog inherited from DSH plus standalone `slides-mcp` server support
- Personal sidebar or standalone navigation
```

#### 缺口

- 打开指定项目、会话恢复和导出未独立运行。
  **影响**：入口可解析，成品结构仍待验。
  **进一步探讨**：用无敏感样例开一个项目并关联一次会话。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 宿主与本地编辑进程怎样协作？

**研究主题**：功能与机制、工程质量与复用、依赖、兼容与流程

#### 完整回答

Host 区分打包根和开发项目根，解析 DSH 数据目录，将工作区、数据根和编辑器地址交给配套 Host。界面路由请求经过宿主是否拒绝的判定，sidecar 未能就绪时返回不可用，成功后转发到编辑进程。编辑器进程本身要求存在 app server，缺失会记录告警。插件清理时要求 supervisor 停止。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-slidestudio/src/dsh-slidestudio.ts:258-293](https://github.com/aa2246740/dsh-slidestudio/blob/2c04b6916c898920bd32894e8c60352b255a6985/dsh-slidestudio/src/dsh-slidestudio.ts#L258-L293)

解析路径、装配运行时和销毁入口

<details>
<summary>查看原文（36行）</summary>

```text
export function apply(ctx: Context) {
  // Packaged install: <pkg>/lib/dsh-slidestudio.js ships apps/, packages/,
  // vendor/ inside the package root. Dev checkout: <plugin>/lib/… is one level
  // below the repo root, so fall back to the parent directory.
  const packageRoot = fileURLToPath(new URL("..", import.meta.url));
  const checkoutRoot = fileURLToPath(new URL("../..", import.meta.url));
  const repoRoot = resolve(
    existsSync(join(packageRoot, "apps/native-web/src/server.mjs"))
      ? packageRoot
      : checkoutRoot,
  );
  const editorOrigin = `http://127.0.0.1:${EDITOR_PORT}`;
  // Same rule as the Host's own resolveDshHome: DSH_HOME (non-blank, `~`
  // expanded), else ~/.dsh, so the Host profile service is not needed.
  const home = resolveUserDshHome();
  const dataRoot = resolveDataDirectory(repoRoot, home, process.env.SLIDESTUDIO_DATA_DIR);

  applySlidesHostAny(ctx, {
    workspaceRoot: repoRoot,
    dataRoot,
    editorBaseUrl: editorOrigin,
    personal: true,
    dshHome: home,
  });
  // Optional (flag `mcp_register`): contribute slides-mcp to the DSH 0.2.2-rc.5
  // MCP manager; rc.2 hosts without mcpManager skip it with a warning.
  registerSlidesMcp(ctx as unknown as McpRegisterContext, { repoRoot, dataRoot, editorOrigin });

  const supervisor = createEditorSupervisor({
    repoRoot,
    dataRoot,
    port: EDITOR_PORT,
  });
  ctx.effect(() => () => {
    supervisor.stop();
  });
```

</details>

**依据 2 · 源码核查**：[dsh-slidestudio/src/dsh-slidestudio.ts:295-325](https://github.com/aa2246740/dsh-slidestudio/blob/2c04b6916c898920bd32894e8c60352b255a6985/dsh-slidestudio/src/dsh-slidestudio.ts#L295-L325)

应用路由上的拒绝、等待、请求转发

<details>
<summary>查看原文（31行）</summary>

```text
  ctx.effect(() => {
    const connection = ctx.get("connection") as ConnectionLike | undefined;
    const stops: Array<() => void> = [];
    // The real create hub and editor live on the sidecar; expose them under the
    // same-origin /app, /media, /runtime prefixes the product shell uses, so the
    // Personal feature can frame hub.html without cross-origin CSP issues.
    for (const prefix of ["/app", "/media", "/runtime"]) {
      stops.push(
        ctx.webServer.register({
          kind: "prefix",
          path: prefix,
          handler: async (req: IncomingMessage, res: ServerResponse) => {
            logger.observe(req, res);
            const rejection = connection?.requestRejection?.(req);
            if (rejection !== undefined) {
              res.writeHead(rejection);
              res.end("Access denied");
              return;
            }
            if (!await supervisor.ensure()) {
              editorUnavailable(res);
              return;
            }
            if (req.destroyed || res.destroyed) return;
            const url = new URL(req.url ?? "/", "http://127.0.0.1");
            // /app is the product-shell prefix the sidecar does not know; strip
            // it. /media and /runtime are real sidecar routes — forward intact.
            const rest = prefix === "/app" ? url.pathname.slice(prefix.length) || "/" : url.pathname;
            req.url = `${rest}${url.search}`;
            proxyToSidecar(req, res, supervisor.origin());
          },
```

</details>

**依据 3 · 源码核查**：[dsh-slidestudio/src/editor-sidecar.ts:19-37](https://github.com/aa2246740/dsh-slidestudio/blob/2c04b6916c898920bd32894e8c60352b255a6985/dsh-slidestudio/src/editor-sidecar.ts#L19-L37)

检查实际入口并启动或记录异常

<details>
<summary>查看原文（19行）</summary>

```text
/** Lazily spawns the editor sidecar on its own loopback port. */
export function startEditorSidecar(repoRoot: string, dataRoot: string, port: number): ChildProcess | undefined {
  const server = join(repoRoot, 'apps/native-web/src/server.mjs')
  if (!existsSync(server)) {
    logger.log('warn', 'editor_sidecar_missing')
    return undefined
  }
  const child = spawn(process.execPath, [server], {
    cwd: repoRoot,
    env: { ...process.env, PORT: String(port), OPEN_SLIDESTUDIO_ROOT: repoRoot, SLIDESTUDIO_DATA_DIR: dataRoot },
    stdio: ['ignore', 'ignore', 'inherit'],
  })
  child.on('error', (error) => {
    logger.error(error, { operation: 'editor_sidecar_start' })
  })
  child.on('exit', (code, signal) => {
    logger.log('warn', 'editor_sidecar_exit', { code, signal })
  })
  return child
```

</details>

#### 缺口

- 打包 tarball 是否一并带上实际 sidecar，目标部署代理保护和恢复未运行。
  **影响**：入口存在无法推出实际安装可用。
  **进一步探讨**：固定目标宿主从冷安装验收到首次打开与重载。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · MCP 和生成质量依赖哪些能力？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

作品编辑器和模型生成场景独立于可选 MCP 注册。代码注册默认由 flag 关闭，宿主没有 manager 时会跳过。作者另外给出正式生成需较长上下文，渲染依赖 Playwright 和 Chromium，视觉评审取决于模型图像输入的条件。不同宿主／模型组合可能能编辑但不能做完整视觉校对，不能由编辑入口成功推出生成和导出全部通过。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-slidestudio/src/mcp-register.ts:99-125](https://github.com/aa2246740/dsh-slidestudio/blob/2c04b6916c898920bd32894e8c60352b255a6985/dsh-slidestudio/src/mcp-register.ts#L99-L125)

默认关闭、缺 manager 或子进程入口时返回

<details>
<summary>查看原文（27行）</summary>

```text
 * (`mcpManager.register`, DSH 0.2.2-rc.5+) for this plugin's lifetime. Off by
 * default behind the `mcp_register` flag. On hosts without the manager (rc.2)
 * it logs a warning and returns without side effects; a registration failure
 * (for example a user-configured server with the same name) never blocks the
 * plugin from loading.
 */
export function registerSlidesMcp(
  ctx: McpRegisterContext,
  options: McpRegisterOptions,
  deps: McpRegisterDeps = {},
): McpRegisterOutcome {
  const log = deps.log ?? ((level, event, fields) => logger.log(level, event, fields))
  if (!(deps.flagEnabled ?? defaultFlag)(options.repoRoot)) return 'disabled'
  const manager = ctx.get('mcpManager') as McpManagerLike | undefined
  if (!manager || typeof manager.register !== 'function') {
    log('warn', 'mcp_manager_unavailable', { server: SLIDES_MCP_SERVER_NAME })
    return 'mcp_manager_unavailable'
  }
  const cliPath = resolveSlidesMcpCli(options.repoRoot, deps.exists)
  if (!cliPath) {
    log('warn', 'slides_mcp_cli_missing', { server: SLIDES_MCP_SERVER_NAME })
    return 'slides_mcp_cli_missing'
  }
  const entry = slidesMcpRegistration(options, cliPath, deps.execPath)
  if (!entry) {
    log('warn', 'mcp_register_template_path_refused', { server: SLIDES_MCP_SERVER_NAME })
    return 'template_path_refused'
```

</details>

**依据 2 · 作者声明**：[dsh-slidestudio/README.md:21-35](https://github.com/aa2246740/dsh-slidestudio/blob/2c04b6916c898920bd32894e8c60352b255a6985/dsh-slidestudio/README.md#L21-L35)

作者给出的宿主、模型与渲染要求

<details>
<summary>查看原文（15行）</summary>

```text
## Compatibility & limits / 版本与限制

- **DeepSeek Harness:** `>=0.2.0-rc.2 <0.3.0-0` (**tested and recommended on `0.2.2-rc.5`**). Core features run on both `0.2.0-rc.2` and `0.2.2-rc.5`; optional `mcp_register` host MCP registration requires `0.2.2-rc.5+` and is skipped with a warning on older hosts.
- **Node.js:** `^22.19.0 || >=24.11.0` (package manifest minimum `^22.19.0 || >=24.9.0`).
- **dsh-personal (optional):** `>=0.2.8 <0.3.0` (`0.2.9+` recommended); otherwise Slides appears in the main navigation.
- **Model context window:** `>=64k` required for full-deck generation (`<60k` models fail pre-flight with a clear prompt to switch models).

## Before generating

Configure a `>=64k` model in **DSH Settings → Models**. Page rendering uses a pinned **Playwright 1.61.1 / Chromium Headless Shell 1228** runtime. The plugin finds one automatically — a `SLIDESTUDIO_PLAYWRIGHT_RUNTIME` override, a repo or managed copy under the DSH data dir, a healthy `~/.codex` seed, or a Playwright already installed on the machine — and downloads the pinned runtime in the background when the machine has none. See the [runtime and migration guide](https://github.com/aa2246740/dsh-slidestudio/blob/main/INSTALL-DSH.md).

Generation checks for this rendering runtime before starting. Model visual review additionally
requires image input in the Harness-resolved model capabilities. Text-only models can complete
deterministic page and deck checks, then compose and export; they do not perform model visual review.
If a model stops early, the conversation shows which checks remain and how to continue.
```

</details>

**依据 3 · 源码核查**：[dsh-slidestudio/src/dsh-slidestudio.ts:275-290](https://github.com/aa2246740/dsh-slidestudio/blob/2c04b6916c898920bd32894e8c60352b255a6985/dsh-slidestudio/src/dsh-slidestudio.ts#L275-L290)

主体装配与可选 MCP 分开

<details>
<summary>查看原文（16行）</summary>

```text
  applySlidesHostAny(ctx, {
    workspaceRoot: repoRoot,
    dataRoot,
    editorBaseUrl: editorOrigin,
    personal: true,
    dshHome: home,
  });
  // Optional (flag `mcp_register`): contribute slides-mcp to the DSH 0.2.2-rc.5
  // MCP manager; rc.2 hosts without mcpManager skip it with a warning.
  registerSlidesMcp(ctx as unknown as McpRegisterContext, { repoRoot, dataRoot, editorOrigin });

  const supervisor = createEditorSupervisor({
    repoRoot,
    dataRoot,
    port: EDITOR_PORT,
  });
```

</details>

#### 缺口

- 目标机器模型能力和渲染制品需独立验收。
  **影响**：可能只达到文本生成和局部检查。
  **进一步探讨**：验收模型、运行时与导出三道检查。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 资料、工程状态和最终文件的边界是什么？

**研究主题**：效果与总成本、工程质量与复用、缺陷与关键质疑

#### 完整回答

固定 Host 把项目数据根传给编辑器，起码须记录本机数据位置。作者称安装默认目录在 DSH_HOME 下，链接开发场景延续原有数据目录。上传、恢复和导出文件类型的描述是作者能力陈述。首次成本包括模型、浏览器制品和可能的迁移；持续成本受实际附件、渲染和模型调用影响。拿到 PPTX 后还要用目标办公室软件核对文本、表格和图表可独立修改。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-slidestudio/src/dsh-slidestudio.ts:269-281](https://github.com/aa2246740/dsh-slidestudio/blob/2c04b6916c898920bd32894e8c60352b255a6985/dsh-slidestudio/src/dsh-slidestudio.ts#L269-L281)

解析数据目录后交给 Host

<details>
<summary>查看原文（13行）</summary>

```text
  const editorOrigin = `http://127.0.0.1:${EDITOR_PORT}`;
  // Same rule as the Host's own resolveDshHome: DSH_HOME (non-blank, `~`
  // expanded), else ~/.dsh, so the Host profile service is not needed.
  const home = resolveUserDshHome();
  const dataRoot = resolveDataDirectory(repoRoot, home, process.env.SLIDESTUDIO_DATA_DIR);

  applySlidesHostAny(ctx, {
    workspaceRoot: repoRoot,
    dataRoot,
    editorBaseUrl: editorOrigin,
    personal: true,
    dshHome: home,
  });
```

</details>

**依据 2 · 源码核查**：[dsh-slidestudio/src/editor-sidecar.ts:20-29](https://github.com/aa2246740/dsh-slidestudio/blob/2c04b6916c898920bd32894e8c60352b255a6985/dsh-slidestudio/src/editor-sidecar.ts#L20-L29)

编辑器进程继承数据根

<details>
<summary>查看原文（10行）</summary>

```text
export function startEditorSidecar(repoRoot: string, dataRoot: string, port: number): ChildProcess | undefined {
  const server = join(repoRoot, 'apps/native-web/src/server.mjs')
  if (!existsSync(server)) {
    logger.log('warn', 'editor_sidecar_missing')
    return undefined
  }
  const child = spawn(process.execPath, [server], {
    cwd: repoRoot,
    env: { ...process.env, PORT: String(port), OPEN_SLIDESTUDIO_ROOT: repoRoot, SLIDESTUDIO_DATA_DIR: dataRoot },
    stdio: ['ignore', 'ignore', 'inherit'],
```

</details>

**依据 3 · 作者声明**：[dsh-slidestudio/README.md:37-47](https://github.com/aa2246740/dsh-slidestudio/blob/2c04b6916c898920bd32894e8c60352b255a6985/dsh-slidestudio/README.md#L37-L47)

作者的编辑、导出及迁移描述

<details>
<summary>查看原文（11行）</summary>

```text
## Features

- Multi-format attachment parsing (PPTX, DOCX, XLSX, PDF, images, text) with multi-level OOXML chart extraction and provenance tracking
- Live AI generation with progress, stop, continue, disconnect guards, and recovery cards
- Direct canvas editing for text, images, shapes, tables, and charts, plus Master / Layout Mode
- Scoped element annotations for AI revisions with automatic pre-edit snapshots and one-click restore
- Hybrid native editable PPTX export with embedded Excel chart workbooks for PowerPoint / WPS
- Multi-model catalog inherited from DSH plus standalone `slides-mcp` server support
- Personal sidebar or standalone navigation

New installations keep projects under `$DSH_HOME/data/dsh-slidestudio/workspace`, outside the package. Linked source workspaces keep their existing project location. Follow the migration guide before uninstalling a 0.2.0 or old-name installation.
```

</details>

#### 缺口

- 当前定版 PPTX 元素可编辑程度和旧数据恢复时长。
  **影响**：无法承诺复杂版式或升级的生产质量。
  **进一步探讨**：导出混合元素样例，回开并逐项试改。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 如何证明比 Markdown 大纲加手动 PowerPoint 更省？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

两组同做一份三页文稿，人工组用原有大纲和 PowerPoint，插件组导入同一份样例并依序生成、修改、停止再恢复及导出。计时到验收文件，检查页结构、图表数据、字体和能否修改。假设宿主联动能减少大纲搬运和重做，前提是无额外格式还原；耗时无改善或者重要图表转成不可改的图片时拒绝该假设。

#### 证据与依据

**依据 1 · 作者声明**：[dsh-slidestudio/README.md:28-43](https://github.com/aa2246740/dsh-slidestudio/blob/2c04b6916c898920bd32894e8c60352b255a6985/dsh-slidestudio/README.md#L28-L43)

作者说明生成和交付边界

<details>
<summary>查看原文（16行）</summary>

```text
## Before generating

Configure a `>=64k` model in **DSH Settings → Models**. Page rendering uses a pinned **Playwright 1.61.1 / Chromium Headless Shell 1228** runtime. The plugin finds one automatically — a `SLIDESTUDIO_PLAYWRIGHT_RUNTIME` override, a repo or managed copy under the DSH data dir, a healthy `~/.codex` seed, or a Playwright already installed on the machine — and downloads the pinned runtime in the background when the machine has none. See the [runtime and migration guide](https://github.com/aa2246740/dsh-slidestudio/blob/main/INSTALL-DSH.md).

Generation checks for this rendering runtime before starting. Model visual review additionally
requires image input in the Harness-resolved model capabilities. Text-only models can complete
deterministic page and deck checks, then compose and export; they do not perform model visual review.
If a model stops early, the conversation shows which checks remain and how to continue.

## Features

- Multi-format attachment parsing (PPTX, DOCX, XLSX, PDF, images, text) with multi-level OOXML chart extraction and provenance tracking
- Live AI generation with progress, stop, continue, disconnect guards, and recovery cards
- Direct canvas editing for text, images, shapes, tables, and charts, plus Master / Layout Mode
- Scoped element annotations for AI revisions with automatic pre-edit snapshots and one-click restore
- Hybrid native editable PPTX export with embedded Excel chart workbooks for PowerPoint / WPS
```

</details>

**依据 2 · 源码核查**：[dsh-slidestudio/src/dsh-slidestudio.ts:298-325](https://github.com/aa2246740/dsh-slidestudio/blob/2c04b6916c898920bd32894e8c60352b255a6985/dsh-slidestudio/src/dsh-slidestudio.ts#L298-L325)

编辑器存在就绪和失败分支

<details>
<summary>查看原文（28行）</summary>

```text
    // The real create hub and editor live on the sidecar; expose them under the
    // same-origin /app, /media, /runtime prefixes the product shell uses, so the
    // Personal feature can frame hub.html without cross-origin CSP issues.
    for (const prefix of ["/app", "/media", "/runtime"]) {
      stops.push(
        ctx.webServer.register({
          kind: "prefix",
          path: prefix,
          handler: async (req: IncomingMessage, res: ServerResponse) => {
            logger.observe(req, res);
            const rejection = connection?.requestRejection?.(req);
            if (rejection !== undefined) {
              res.writeHead(rejection);
              res.end("Access denied");
              return;
            }
            if (!await supervisor.ensure()) {
              editorUnavailable(res);
              return;
            }
            if (req.destroyed || res.destroyed) return;
            const url = new URL(req.url ?? "/", "http://127.0.0.1");
            // /app is the product-shell prefix the sidecar does not know; strip
            // it. /media and /runtime are real sidecar routes — forward intact.
            const rest = prefix === "/app" ? url.pathname.slice(prefix.length) || "/" : url.pathname;
            req.url = `${rest}${url.search}`;
            proxyToSidecar(req, res, supervisor.origin());
          },
```

</details>

**依据 3 · 源码核查**：[dsh-slidestudio/src/client/index.tsx:414-432](https://github.com/aa2246740/dsh-slidestudio/blob/2c04b6916c898920bd32894e8c60352b255a6985/dsh-slidestudio/src/client/index.tsx#L414-L432)

可从用户真实入口验收

<details>
<summary>查看原文（19行）</summary>

```text
function registerStandalone(ctx: ClientContext): () => void {
  const stops = [
    ctx.slots.inject('sidebar.panellist', () =>
      ctx.slots.register(
        { name: 'sidebar.panellist', id: PANEL, order: -9, label: () => slideTitle() },
        SlidesEntryIcon,
      ),
    ),
  ]
  return () => {
    for (const stop of stops) stop()
  }
}

export function apply(ctx: ClientContext) {
  currentLang = activeLang(ctx)
  // Keep a fallback main destination for older Personal versions without open().
  ctx.slots.inject('main', () => ctx.slots.register({ name: 'main', key: PANEL }, StandaloneSlidesPage))
  registerSessionEntry(ctx)
```

</details>

#### 缺口

- 没有同版端到端或标准 PPTX 兼容结果。
  **影响**：仅能建议有退出路径的小试。
  **进一步探讨**：先验一份可分享的非敏感办公资料。

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
