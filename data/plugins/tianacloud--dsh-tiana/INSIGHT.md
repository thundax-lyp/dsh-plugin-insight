# Tiana for DSH

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[f55c792](https://github.com/tianacloud/dsh-tiana/tree/f55c79243789d7fd85d02f0e2ecc55f698b2d5df)

<!-- BEGIN META -->
[![GitHub ★ 509](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=509&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/tianacloud/dsh-tiana) [![npm 30d 1,833](https://img.shields.io/static/v1?label=npm+30d&message=1%2C833&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@tianacloud/dsh-tiana) [![最新发布 2026-11-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@tianacloud/dsh-tiana)
<!-- END META -->

> **功能**：在 DeepSeek Harness 中浏览和克隆应用模板、预览本地项目，并管理 TianaCloud 站点与空间。

> **亮点**：从一个入口衔接克隆、工作区和会话，预览在后台准备。源码支持减少手工绑定步骤，每一步是否成功仍需独立判断。[Q01](#research-q01)

> **主要限制**：启用时会更新 CLI 与用户 Skill，依赖安装在预览状态出现前执行。静态构建或 Vite 子进程在缺少宿主限制时仍可能运行，先建立独立隔离环境并审核发布源。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 从模板到可编辑会话要跨过哪些可独立失败的关口？](#detail-section-11)
  - [Q02 · 本地预览如何决定就绪，构建失败时如何恢复，何时应停止？](#detail-section-12)
  - [Q03 · 账号和空间操作经谁转发，固定插件能否约束工具链与云环境版本？](#detail-section-13)
  - [Q04 · 哪类团队适合验证这条流程，怎样比较重试与交接成本？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：为用 DSH 开发网页模板的 Tiana 用户集中提供模板目录、可编辑项目会话、本地预览和站点管理。

开发者可用终端克隆模板，在 DSH 手动打开目录后启动项目脚本，另外登录 Tiana 控制台。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 模板克隆 | 获取应用到本地目录 | 需要相应模板与 CLI 可用 |
| 工作区与会话 | 打开和模板关联的开发上下文 | 依赖宿主工作区和会话服务 |
| 本地预览 | 准备、重试和停止网页预览 | 依赖项目可构建及实际隔离条件 |
| 站点与空间 | 查询站点和切换工作空间 | 受 Tiana 权限与服务状态约束 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 宿主连接和侧栏能力 | 是 | 路由和界面 | 路由不挂载或无法进面板 |
| 工作区与会话服务 | 会话交接时 | 登记项目和上下文 | 克隆可留下，会话失败独立报告 |
| npm、Tiana CLI 与网络 | 初始化及模板相关操作 | 拉取工具与项目 | 检查初始化日志和执行条件 |
| 沙箱与测试目录 | 执行模板时评估 | 限制预览的本机影响 | 不在日常环境执行来源未知的模板 |
| 独立隔离环境与已审工具、Skill 和模板源 | 本次建议试用前必需 | 覆盖启动和依赖安装，下游宿主沙箱只覆盖部分运行 | 不在日常机器试用 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户先备好独立隔离环境，审核下载源与模板 | 宿主侧栏可达 |
| 克隆 | 插件拉取并尝试登记会话 | 分别核对目录和会话 |
| 预览 | 插件准备依赖和进程 | 只有页面可访问才算达标 |
| 退出 | 用户停止预览，核对项目残留 | 服务停止且保留预期目录 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 工具、模板及依赖缓存 | 核对宿主与目录 | 用量和时间未知 |
| 持续使用 | 本机预览进程和可能的云端用量 | 检查账号空间与更新 | 未核验账单 |
| 失败恢复 | 重建可能产生本机资源消耗 | 关停、检查目录、恢复会话 | 人工净成本未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 模板交接 | 串起目录、工作区和会话 | 兼容率与节时 |
| 本地预览 | 有可追溯阶段和清理路径 | 各平台稳定性 |
| 云资源工作台 | 接通空间和站点路由 | 真实环境费用与权限范围 |

> **思考**：启用时会更新 CLI 与用户 Skill，依赖安装在预览状态出现前执行。静态构建或 Vite 子进程在缺少宿主限制时仍可能运行，先建立独立隔离环境并审核发布源。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：从一个入口衔接克隆、工作区和会话，预览在后台准备。源码支持减少手工绑定步骤，每一步是否成功仍需独立判断。[Q01](#research-q01)

预览失败关闭进程资源并记录状态，移除使用严格落盘并可回填内存登记。两种恢复作用不同，保留目录时仍应重验预览。 静态预览监听代码变动并复用构建入口，隔离条件同初次静态构建，依赖安装处置另计。

<a id="detail-section-5"></a>

### 1.4 主要限制

启用时会更新 CLI 与用户 Skill，依赖安装在预览状态出现前执行。静态构建或 Vite 子进程在缺少宿主限制时仍可能运行，先建立独立隔离环境并审核发布源。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

已有 Tiana 账号且经常改造模板的团队，应先建立独立隔离环境并审核工具、Skill 与模板的实际发布来源，再验证目录、会话和预览。若隔离状态与预期不符、指错目录或出现非预期云端改动，停止预览，核对本机状态后改用手动流程。[Q02](#research-q02) [Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持模板、工作区、会话和预览的独立结果。云权限、宿主隔离和采用收益仍待验证。分阶段可恢复提示是待验证设计。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、src/client/entry.js、host-main.js、tiana-api.js、install.js、confined-run.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核对模板到宿主项目与预览、账号空间接线和启动。未执行代码，未验收完整云端控制台或实际部署。
- 下一步：使用同一已审模板分别采取手动和插件路径。按目录正确、会话可开、页面可达、服务关闭的结果测量人工时间及误重试。

**分析版本**

- **仓库**：[tianacloud/dsh-tiana](https://github.com/tianacloud/dsh-tiana)
- **版本号**：0.12.0（[固定提交 f55c792](https://github.com/tianacloud/dsh-tiana/tree/f55c79243789d7fd85d02f0e2ecc55f698b2d5df)）
- **版本日期**：2026-12-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

为克隆、会话与预览提供可分别恢复的里程碑，可能减少把预览失败误当克隆失败造成的重复创建。[Q04](#research-q04)

使用同一已审模板分别采取手动和插件路径。按目录正确、会话可开、页面可达、服务关闭的结果测量人工时间及误重试。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 21 | 28774 | 27252 | 840 | — |
| .md | source | 3 | 262 | — | — | 2443 |
| .mjs | source | 4 | 145 | 132 | 9 | — |
| .mjs | test | 18 | 3051 | 2853 | 32 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/tianacloud/dsh-tiana/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/tianacloud/dsh-tiana/issues?q=is%3Aissue+created%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/tianacloud/dsh-tiana/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z)



统计日期：2026-12-08。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：对于用 DSH 改造网页模板的开发者，Tiana 能否把模板、项目会话与本地预览接成可复核的交接流程，现有证据又支持多大范围的采用？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 从模板到可编辑会话要跨过哪些可独立失败的关口？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

Tiana 针对反复把已有模板改成应用的 DSH 用户。人工流程要分别克隆、打开工作区并启动项目脚本。插件先检查重复模板，再克隆并尝试登记工作区，只有登记成功才尝试建立引导会话。项目记录先落盘，后台预览随后开始，因而成功响应不应被解读为预览已经就绪。合格交接须确认正确路径、可打开的会话和能加载的结果。克隆、会话、预览三处各能独立失败。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:15-19](https://github.com/tianacloud/dsh-tiana/blob/f55c79243789d7fd85d02f0e2ecc55f698b2d5df/README.md#L15-L19)

作者描述选模板、克隆和对话开发的场景。

```text
### 从模板开始，改成自己的应用

在插件中浏览和预览应用模板，挑一个喜欢的模板 **克隆到本地**，打开项目对话告诉 DSH 你想调整什么。开发过程中可以随时启动本地预览，满意后再发布到 TianaCloud。

发布后的应用统一在 **我的站点** 中访问和管理，也可以随时切换空间查看不同项目。
```

**依据 2 · 源码核查**：[tiana-api.js:1795-1836](https://github.com/tianacloud/dsh-tiana/blob/f55c79243789d7fd85d02f0e2ecc55f698b2d5df/tiana-api.js#L1795-L1836)

重复检查、克隆、登记与会话有独立返回。

<details>
<summary>查看原文（42行）</summary>

```text
    if (existing.length > 0) {
      return {
        ok: false,
        duplicate: true,
        existing,
        directory: null,
        workspace: null,
        dshWorkspace: null,
        dshSession: null,
        error: {
          code: 'LOCAL_ALREADY_INSTALLED',
          message: 'This template is already installed locally.',
        },
      };
    }
  }
  const cloned = await cloneTemplate(name, directory, { signal });
  if (!cloned.ok) {
    return { ...cloned, workspace: null, dshWorkspace: null };
  }
  const actualDirectory = cloned.directory;
  const metadata = await readTemplateMetadata(actualDirectory);
  const title = typeof metadata.display_name === 'string' && metadata.display_name.trim().length > 0
    ? metadata.display_name.trim()
    : name;
  const id = randomUUID();
  const dshWorkspace = await createDshWorkspace(resolveWorkspaceRegistry, actualDirectory, title);
  let dshSession = dshWorkspace.ok === true
    ? await createDshSession(resolveSessionController, dshWorkspace, locale)
    : {
        ok: false,
        sessionId: null,
        title: guidedSessionCopy(locale).title,
        locale: guidedLocale(locale),
        error: {
          code: 'DSH_SESSION_WORKSPACE_REQUIRED',
          message: 'A Harness workspace is required before a guided session can be created.',
        },
      };
  if (dshSession.ok === true) {
    dshSession = await markGuidedSessionReady(resolveSessionController, dshSession);
  }
```

</details>

**依据 3 · 源码核查**：[tiana-api.js:1860-1869](https://github.com/tianacloud/dsh-tiana/blob/f55c79243789d7fd85d02f0e2ecc55f698b2d5df/tiana-api.js#L1860-L1869)

项目先持久化，随后异步准备预览。

<details>
<summary>查看原文（10行）</summary>

```text
  WORKSPACES.set(id, workspace);
  await persistWorkspaces();
  void prepareWorkspace(workspace, locale, { sandboxOff, previewHost });
  return {
    ok: true,
    workspace: publicWorkspace(workspace),
    dshWorkspace,
    dshSession,
    directory: actualDirectory,
    error: null,
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 本地预览如何决定就绪，构建失败时如何恢复，何时应停止？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、工程质量与复用

#### 完整回答

本地依赖安装先直接调用 npm，禁止 npm 生命周期脚本，但没有经过插件构建沙箱。安装成功后才按项目路径启动独立开发进程或构建静态预览。Vite 子进程在宿主探测到可用沙箱时应用限制；没有该能力时仍会启动并记录未受限状态。静态构建和源变动触发的重建走同一构建函数，Vite 构建或项目构建脚本经统一包装尝试限制。宿主没有服务、封装出错或限制进程启动失败时，包装器可以直接运行，正常沙箱内的写入拒绝作为非零结果返回，不等同于基础设施启动错误。预览失败会保存错误并关闭预览和数据库，停止能释放资源，移除记录落盘失败时回填索引。

发现未受限标志时，依赖安装和部分构建可能已经发生。只在启用前建立独立隔离环境，并审核并信任模板和包来源，才适合小范围试用。运行中一旦看到隔离状态与预期不符，停止预览，核查进程、缓存和克隆的项目目录。

#### 证据与依据

**依据 1 · 源码核查**：[tiana-api.js:1691-1707](https://github.com/tianacloud/dsh-tiana/blob/f55c79243789d7fd85d02f0e2ecc55f698b2d5df/tiana-api.js#L1691-L1707)

宿主支持才为开发子进程建立执行限制。

<details>
<summary>查看原文（17行）</summary>

```text
  const env = {...commandEnvironment(), NODE_ENV: 'development'};
  let argv = [process.execPath, fileURLToPath(new URL('./dev-preview.js', import.meta.url)), settings];
  const capability = workspace.sandboxOff ? {supported: false, reason: 'disabled by user'} : await sandboxCapability();
  workspace.sandbox = {confined: false, enforcement: null, reason: capability.reason};
  if (capability.supported) {
    const wrapped = await resolveSandbox().confine(argv, {mode: 'workspace-write', workspaceRoot: workspace.directory, additionalWritableRoots: [previewRoot, dataRoot, temp]});
    argv = wrapped.argv;
    workspace.sandbox = {confined: true, enforcement: wrapped.enforcement ?? null, reason: null};
  }
  const child = spawn(argv[0], argv.slice(1), {cwd: workspace.directory, env, detached: process.platform !== 'win32', stdio: ['ignore', 'pipe', 'pipe']});
  workspace.devProcess = child;
  let diagnostics = '';
  child.stderr.on('data', chunk => {diagnostics = (diagnostics + chunk).slice(-4000);});
  await new Promise((resolveReady, reject) => {
    let line = '';
    let ready = false;
    const timer = setTimeout(() => reject(new Error('Development preview startup timed out.')), WORKSPACE_BUILD_TIMEOUT_MS);
```

</details>

**依据 2 · 源码核查**：[tiana-api.js:1748-1777](https://github.com/tianacloud/dsh-tiana/blob/f55c79243789d7fd85d02f0e2ecc55f698b2d5df/tiana-api.js#L1748-L1777)

准备、就绪、失败及资源清理。

<details>
<summary>查看原文（30行）</summary>

```text
  await closeWorkspaceServer(workspace);
  workspace.previewAbort = new AbortController();
  closeWorkspaceDatabase(workspace);
  await persistWorkspaces();
  try {
    await installWorkspaceDependencies(workspace);
    workspace.phase = 'building';
    await persistWorkspaces();
    if (existsSync(join(workspace.directory, 'node_modules/vite/dist/node/index.js'))) {
      await startDevelopmentPreview(workspace);
    } else {
      await buildWorkspace(workspace);
      workspace.phase = 'database';
      await initWorkspaceDatabase(workspace);
      workspace.phase = 'starting';
      await startWorkspacePreview(workspace);
      watchWorkspaceSources(workspace);
    }
    workspace.status = 'ready';
    workspace.phase = 'ready';
    workspace.readyAt = new Date().toISOString();
  } catch (error) {
    workspace.status = 'failed';
    workspace.phase = 'failed';
    workspace.error = error instanceof Error ? error.message : String(error);
    closeWorkspaceServer(workspace);
    closeWorkspaceDatabase(workspace);
  } finally {
    workspace.building = false;
    await persistWorkspaces();
```

</details>

**依据 3 · 源码核查**：[tiana-api.js:2011-2051](https://github.com/tianacloud/dsh-tiana/blob/f55c79243789d7fd85d02f0e2ecc55f698b2d5df/tiana-api.js#L2011-L2051)

停止和移除分别落盘，移除失败回填索引。

<details>
<summary>查看原文（41行）</summary>

```text
export async function removeLocalWorkspace(id) {
  await loadWorkspaces();
  if (WORKSPACE_REMOVALS.has(id)) return WORKSPACE_REMOVALS.get(id);
  const workspace = WORKSPACES.get(id);
  if (!workspace) return { ok: true, error: null };
  if (workspace.building || workspace.sessionOpening || workspace.removing) {
    return { ok: false, error: { code: 'WORKSPACE_BUSY', message: 'The project is busy. Wait for the current operation to finish and retry.' } };
  }
  workspace.removing = true;
  const pending = (async () => {
    try {
      await closeWorkspaceServer(workspace);
      closeWorkspaceDatabase(workspace);
      workspace.status = 'stopped';
      workspace.phase = 'stopped';
      workspace.readyAt = null;
      WORKSPACES.delete(id);
      try { await persistWorkspaces({ strict: true }); }
      catch (error) { WORKSPACES.set(id, workspace); throw error; }
      return { ok: true, error: null };
    } catch (error) {
      return { ok: false, error: { code: 'LOCAL_REMOVE_FAILED', message: error instanceof Error ? error.message : String(error) } };
    } finally { workspace.removing = false; }
  })();
  WORKSPACE_REMOVALS.set(id, pending);
  try { return await pending; }
  finally { WORKSPACE_REMOVALS.delete(id); }
}

export async function stopLocalPreview(id) {
  await loadWorkspaces();
  const workspace = WORKSPACES.get(id);
  if (!workspace) return { ok: false, error: { code: 'WORKSPACE_NOT_FOUND', message: 'Local workspace was not found.' } };
  if (workspace.building || workspace.removing) return { ok: false, error: { code: 'WORKSPACE_BUSY', message: 'Wait for the build to finish before stopping the preview.' } };
  await closeWorkspaceServer(workspace);
  closeWorkspaceDatabase(workspace);
  workspace.status = 'stopped';
  workspace.phase = 'stopped';
  workspace.readyAt = null;
  await persistWorkspaces();
  return { ok: true, workspace: publicWorkspace(workspace), error: null };
```

</details>

**依据 4 · 源码核查**：[tiana-api.js:1120-1138](https://github.com/tianacloud/dsh-tiana/blob/f55c79243789d7fd85d02f0e2ecc55f698b2d5df/tiana-api.js#L1120-L1138)

依赖安装直接运行 npm，停用生命周期脚本，不经过构建沙箱。

<details>
<summary>查看原文（19行）</summary>

```text
async function installWorkspaceDependencies(workspace) {
  const directory = workspace.directory;
  if (!existsSync(join(directory, 'package.json'))) {
    throw new Error('The cloned template has no package.json; local build preview is unsupported.');
  }
  const hasLock = existsSync(join(directory, 'package-lock.json'))
    || existsSync(join(directory, 'npm-shrinkwrap.json'));
  const command = process.platform === 'win32' ? 'npm.cmd' : 'npm';
  const args = hasLock
    ? ['ci', '--ignore-scripts', '--no-audit', '--no-fund']
    : ['install', '--ignore-scripts', '--no-audit', '--no-fund'];
  const result = await runCommand(command, args, {
    cwd: directory,
    env: commandEnvironment(),
    timeoutMs: WORKSPACE_BUILD_TIMEOUT_MS,
  });
  if (result.code !== 0) {
    throw new Error(`Dependency installation failed.\n${lastOutput(result)}`);
  }
```

</details>

**依据 5 · 源码核查**：[tiana-api.js:1202-1247](https://github.com/tianacloud/dsh-tiana/blob/f55c79243789d7fd85d02f0e2ecc55f698b2d5df/tiana-api.js#L1202-L1247)

静态构建的 Vite 与项目自有脚本都经统一包装执行。

<details>
<summary>查看原文（46行）</summary>

```text
async function buildWorkspaceWithVite(workspace, previewRoot) {
  const directory = workspace.directory;
  const outDir = join(workspaceDataDirectory(workspace.id), 'dist');
  await mkdir(outDir, { recursive: true });
  const configPath = await writeVitePreviewConfig(workspace, previewRoot, outDir);
  const outcome = await runSandboxedBuild(workspace, process.execPath, [
    join(directory, 'node_modules', 'vite', 'bin', 'vite.js'),
    'build',
    '--config',
    configPath,
    '--mode',
    'production',
  ], commandEnvironment(), [previewRoot, outDir]);
  if (outcome.result.code !== 0) throw buildFailure(outcome);
  workspace.outDir = outDir;
}

async function buildWorkspaceWithScript(workspace) {
  const directory = workspace.directory;
  let packageJson;
  try {
    packageJson = JSON.parse(await readFile(join(directory, 'package.json'), 'utf8'));
  } catch {
    throw new Error('The cloned template has no package.json; local build preview is unsupported.');
  }
  const buildScript = packageJson?.scripts?.build;
  if (typeof buildScript !== 'string' || buildScript.trim() === '') {
    throw new Error('No supported frontend build was found. The template has neither Vite nor a package.json build script.');
  }

  const sdkIndex = join(directory, 'node_modules', '@tianacloud', 'serverless', 'dist', 'index.js');
  let sdkBackup = null;
  if (existsSync(sdkIndex)) {
    sdkBackup = await readFile(sdkIndex, 'utf8');
    await writeFile(sdkIndex, sdkShimSource());
  }
  const command = process.platform === 'win32' ? 'npm.cmd' : 'npm';
  let outcome;
  try {
    outcome = await runSandboxedBuild(
      workspace,
      command,
      ['run', 'build', '--', '0'.repeat(40)],
      { ...commandEnvironment(), NODE_ENV: 'development', TIANA_TEMPLATE_BUILD: '1' },
      [],
    );
```

</details>

**依据 6 · 源码核查**：[tiana-api.js:1647-1666](https://github.com/tianacloud/dsh-tiana/blob/f55c79243789d7fd85d02f0e2ecc55f698b2d5df/tiana-api.js#L1647-L1666)

静态预览有文件监听和重建，复用相同构建函数。

<details>
<summary>查看原文（20行）</summary>

```text
function watchWorkspaceSources(workspace) {
  const controller = new AbortController();
  workspace.previewAbort = controller;
  let rebuilding = false;
  let dirty = false;
  const rebuild = async () => {
    if (controller.signal.aborted || rebuilding) return;
    rebuilding = true;
    dirty = false;
    try {
      await buildWorkspace(workspace);
      if (controller.signal.aborted) return;
      workspace.indexHtml = livePreviewHtml(await readFile(join(workspace.outDir, 'index.html'), 'utf8'), workspace.appId);
      workspace.error = null;
      for (const res of workspace.liveClients ?? []) res.write('event: reload\ndata: ready\n\n');
    } catch (error) {
      if (!controller.signal.aborted) workspace.error = error instanceof Error ? error.message : String(error);
    } finally {
      rebuilding = false;
      if (dirty && !controller.signal.aborted) workspace.rebuildTimer = setTimeout(() => {workspace.rebuildTask = rebuild();}, 200);
```

</details>

**依据 7 · 源码核查**：[confined-run.js:89-118](https://github.com/tianacloud/dsh-tiana/blob/f55c79243789d7fd85d02f0e2ecc55f698b2d5df/confined-run.js#L89-L118)

封装、启动或沙箱运行器故障可能回到直接执行；常规执行结果保留是否受限与拒绝状态。

<details>
<summary>查看原文（30行）</summary>

```text
  let wrapped;
  try {
    const extra = writableRoots.map((root) => {
      mkdirSync(root, { recursive: true });
      return realpathSync(root);
    });
    wrapped = await sandbox.confine([command, ...args], {
      mode: 'workspace-write',
      workspaceRoot: realpathSync(workspaceRoot),
      additionalWritableRoots: extra,
    }, options.signal);
  } catch (error) {
    return unconfined(message(error));
  }

  const runner = basename(wrapped.argv[0]);
  let result;
  try {
    result = await runCommand(wrapped.argv[0], wrapped.argv.slice(1), options);
  } catch (error) {
    if (error?.code === 'ENOENT' || error?.code === 'EACCES') return unconfined(`sandbox runner ${runner} could not start`);
    throw error;
  }
  if (runnerFailed(result, runner)) return unconfined(`sandbox runner ${runner} failed: ${result.stderr.split(/\r?\n/).find((line) => line.startsWith(`${runner}: `))}`);

  return {
    result,
    confined: true,
    enforcement: wrapped.enforcement,
    denied: result.code !== 0 && DENIAL.test(`${result.stderr}`),
```

</details>

#### 缺口

- 不同宿主和平台的预览隔离尚未独立确认。
  **影响**：需要独立隔离而不能事后依赖面板状态。
  **进一步探讨**：在受控宿主用已审模板核查隔离状态及退出后进程。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 账号和空间操作经谁转发，固定插件能否约束工具链与云环境版本？

**研究主题**：功能与机制、依赖、兼容与流程、效果与总成本

#### 完整回答

面板通过本机宿主转发请求，只有宿主连接能注册路由时才启用接口。切换空间和退出登录会清空插件内的凭据缓存，云资源最终状态仍受账号权限和服务约束。插件首次启用后的后台初始化会下载或更新 CLI 和官方 Skill 并检查最低版本。路由和初始化独立，出现面板不意味着 CLI 已就绪。固定 Git 代码只约束编排，不能固定当时解析到的 npm latest 或云环境行为。复现发布问题还须核对工具版本与云空间。

初始化会全局安装或更新 CLI，并把官方 Skill 写入 DSH 用户目录的 skills 子目录，安装诊断也会落在 DSH 用户目录中。两处都可能在侧栏首次操作前变化。应把独立用户环境、可审查且可信的发布源和实际解析版本纳入启用前的采用判断。包发版与工具链更新由不同输入决定，不宜把本轮固定提交当作工具链锁。

#### 证据与依据

**依据 1 · 源码核查**：[host-main.js:59-97](https://github.com/tianacloud/dsh-tiana/blob/f55c79243789d7fd85d02f0e2ecc55f698b2d5df/host-main.js#L59-L97)

宿主路由接线与后台工具初始化分开。

<details>
<summary>查看原文（39行）</summary>

```text
  const mountRoutes = (connectionCtx, connection) => {
    if (typeof connection?.fetch?.register !== 'function') {
      ctx.logger.info('[tiana] DSH connection.fetch.register is unavailable; panel API routes stay disabled');
      return;
    }
    connectionCtx.effect(() => {
      const dispose = registerTianaRoutes(connection, {
        resolveWorkspaceRegistry: () => connectionCtx.get('workspaceRegistry') ?? ctx.get('workspaceRegistry'),
        resolveSessionController: () => connectionCtx.get('sessionController') ?? ctx.get('sessionController'),
        resolveSandbox: () => connectionCtx.get('sandbox') ?? ctx.get('sandbox'),
      });
      writeHostDiagnostics(connectionCtx, { routesMounted: true });
      return dispose;
    }, 'tiana:http-routes');
  };

  if (typeof ctx.inject === 'function') {
    ctx.inject(['connection'], (connectionCtx) => {
      mountRoutes(connectionCtx, connectionCtx.connection);
    });
  } else {
    mountRoutes(ctx, ctx.get('connection'));
  }

  ctx.effect(() => {
    const log = (message) => ctx.logger.info(`[tiana] ${message}`);
    void bootstrap({ signal: controller.signal, log })
      .then((state) => {
        if (state.status === 'ok') {
          ctx.logger.info(
            `[tiana] bootstrap ready: CLI ${state.cli.version}; skills ${state.skills.installed ? 'installed' : 'present'}`,
          );
        }
      })
      .catch((error) => {
        if (controller.signal.aborted) return;
        ctx.logger.error(`[tiana] bootstrap failed: ${error instanceof Error ? error.message : String(error)}`);
      });
    return () => controller.abort();
```

</details>

**依据 2 · 源码核查**：[tiana-api.js:2253-2272](https://github.com/tianacloud/dsh-tiana/blob/f55c79243789d7fd85d02f0e2ecc55f698b2d5df/tiana-api.js#L2253-L2272)

账号空间切换和退出清理缓存，路由读取站点。

<details>
<summary>查看原文（20行）</summary>

```text
  add('GET', '/api/tiana/spaces', ({ signal }) => listSpaces({ signal }));

  add('POST', '/api/tiana/spaces/switch', async ({ query, signal }) => {
    const id = query.get('id') ?? '';
    const result = await switchSpace(id, { signal });
    clearDataPlaneTokenCache();
    return result;
  });

  add('POST', '/api/tiana/logout', async ({ signal }) => {
    clearDataPlaneTokenCache();
    const result = await logout({ signal });
    return { ok: result.ok, error: result.error };
  });

  add('GET', '/api/tiana/sites', async ({ query, signal }) => {
    const rawPage = query.get('page') ?? '1';
    const result = await listSites({ page: /^[1-9]\d{0,4}$/.test(rawPage) ? Number(rawPage) : NaN, q: query.get('q') ?? '', signal });
    return { ok: result.error === null, ...result };
  });
```

</details>

**依据 3 · 源码核查**：[install.js:210-238](https://github.com/tianacloud/dsh-tiana/blob/f55c79243789d7fd85d02f0e2ecc55f698b2d5df/install.js#L210-L238)

启动检查实际 CLI 版本和 Skill 完整性。

<details>
<summary>查看原文（29行）</summary>

```text
  try {
    throwIfAborted(signal);

    const before = await readCliVersion(env, run, signal);
    log('Installing or updating the Tiana CLI to npm latest');
    await installCli(env, run, log, signal);
    state.cli.installed = before === undefined;
    state.cli.upgraded = before !== undefined;
    const after = await readCliVersion(env, run, signal);

    if (after === undefined) {
      throw new Error('Tiana CLI is still unavailable after installation');
    }
    if (!versionAtLeast(after, MIN_CLI_VERSION)) {
      throw new Error(`Tiana CLI ${after.join('.')} is below the required ${MIN_CLI_VERSION.join('.')}`);
    }
    state.cli.version = after.join('.');

    throwIfAborted(signal);
    log(`Installing or updating Tiana skills to npm latest in ${skillsDir}`);
    await installSkills(env, skillsDir, run, log, signal);
    if (!(await skillsPresent(skillsDir))) {
      throw new Error(`Tiana skills are incomplete under ${skillsDir}`);
    }
    state.skills.installed = true;

    state.status = 'ok';
    state.finishedAt = new Date().toISOString();
    await writeState(env, state);
```

</details>

**依据 4 · 源码核查**：[install.js:44-65](https://github.com/tianacloud/dsh-tiana/blob/f55c79243789d7fd85d02f0e2ecc55f698b2d5df/install.js#L44-L65)

解析 DSH 用户目录和独立 Skill、安装诊断的位置。

<details>
<summary>查看原文（22行）</summary>

```text
export function dshHome(env = process.env) {
  const configured = env.DSH_HOME?.trim();
  return configured && configured.length > 0 ? configured : join(homedir(), '.dsh');
}

/**
 * The DSH-only user skill root. This is `user-dsh` in `dsh-skill-filesystem`,
 * not the shared `~/.agents/skills` (`user-agents`).
 * @param {NodeJS.ProcessEnv} env - environment to read.
 * @returns {string} absolute skill directory.
 */
export function skillsDirectory(env = process.env) {
  return join(dshHome(env), 'skills');
}

/**
 * Diagnostic state file for the last bootstrap attempt.
 * @param {NodeJS.ProcessEnv} env - environment to read.
 * @returns {string} absolute state file path.
 */
export function statePath(env = process.env) {
  return join(dshHome(env), 'tiana-plugin', 'install-state.json');
```

</details>

**依据 5 · 源码核查**：[install.js:265-289](https://github.com/tianacloud/dsh-tiana/blob/f55c79243789d7fd85d02f0e2ecc55f698b2d5df/install.js#L265-L289)

CLI 初始化可调用包管理器全局安装。

<details>
<summary>查看原文（25行）</summary>

```text
async function installCli(env, run, log, signal) {
  const attempts = [];
  const pnpmHome = findPnpmHome(env);
  if (pnpmHome !== undefined) {
    attempts.push({
      command: commandName('pnpm'),
      args: ['add', '-g', CLI_PACKAGE],
      env: { ...env, PNPM_HOME: pnpmHome },
    });
  }
  attempts.push({
    command: commandName('npm'),
    args: ['install', '-g', CLI_PACKAGE, `--registry=${CLI_REGISTRY}`],
    env,
  });

  let lastError;
  for (const attempt of attempts) {
    throwIfAborted(signal);
    try {
      log(`Running ${attempt.command} ${attempt.args.join(' ')}`);
      const result = await run(attempt.command, attempt.args, {
        env: attempt.env,
        signal,
      });
```

</details>

**依据 6 · 源码核查**：[install.js:305-317](https://github.com/tianacloud/dsh-tiana/blob/f55c79243789d7fd85d02f0e2ecc55f698b2d5df/install.js#L305-L317)

官方 Skill 安装器向 DSH 私有用户目录写入。

<details>
<summary>查看原文（13行）</summary>

```text
async function installSkills(env, skillsDir, run, log, signal) {
  const attempts = [
    [commandName('npx'), ['--yes', SKILLS_PACKAGE, 'install', '--dir', skillsDir]],
    [commandName('pnpm'), ['dlx', SKILLS_PACKAGE, 'install', '--dir', skillsDir]],
  ];
  let lastError;

  for (const [command, args] of attempts) {
    throwIfAborted(signal);
    try {
      log(`Running ${command} ${args.join(' ')}`);
      const result = await run(command, args, { env, signal });
      if (result.code === 0) return;
```

</details>

#### 缺口

- 云端角色权限、服务额度与收费未核实。
  **影响**：不能从源码估算生产使用边界。
  **进一步探讨**：在独立测试空间比对资源状态和真实账单。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 哪类团队适合验证这条流程，怎样比较重试与交接成本？

**研究主题**：效果与总成本、新假设与验证、采用判断

#### 完整回答

经常把 Tiana 模板交给 DSH 改造的小团队先准备独立隔离环境与经审核的包来源，再在测试目录比较同一已审模板的两条路径。使用同样的页面改动、目录和任务验收结果，只比较合格交付时间，同时记录依赖重装、重复克隆、重开会话与退出处理。出现预览未受限或指错目录时停止，退回人工操作。待验证假设是让克隆、会话和预览分别提供恢复入口能降低误重试次数。对相同构建失败分别记录操作者选择，如果现有状态足以准确找到恢复路径，或分阶段提示仍导致重复克隆，则假设欠缺价值。

#### 证据与依据

**依据 1 · 源码核查**：[tiana-api.js:1811-1836](https://github.com/tianacloud/dsh-tiana/blob/f55c79243789d7fd85d02f0e2ecc55f698b2d5df/tiana-api.js#L1811-L1836)

清楚区分克隆、工作区和引导会话。

<details>
<summary>查看原文（26行）</summary>

```text
  const cloned = await cloneTemplate(name, directory, { signal });
  if (!cloned.ok) {
    return { ...cloned, workspace: null, dshWorkspace: null };
  }
  const actualDirectory = cloned.directory;
  const metadata = await readTemplateMetadata(actualDirectory);
  const title = typeof metadata.display_name === 'string' && metadata.display_name.trim().length > 0
    ? metadata.display_name.trim()
    : name;
  const id = randomUUID();
  const dshWorkspace = await createDshWorkspace(resolveWorkspaceRegistry, actualDirectory, title);
  let dshSession = dshWorkspace.ok === true
    ? await createDshSession(resolveSessionController, dshWorkspace, locale)
    : {
        ok: false,
        sessionId: null,
        title: guidedSessionCopy(locale).title,
        locale: guidedLocale(locale),
        error: {
          code: 'DSH_SESSION_WORKSPACE_REQUIRED',
          message: 'A Harness workspace is required before a guided session can be created.',
        },
      };
  if (dshSession.ok === true) {
    dshSession = await markGuidedSessionReady(resolveSessionController, dshSession);
  }
```

</details>

**依据 2 · 源码核查**：[tiana-api.js:1990-2008](https://github.com/tianacloud/dsh-tiana/blob/f55c79243789d7fd85d02f0e2ecc55f698b2d5df/tiana-api.js#L1990-L2008)

可复用原项目重试，忙碌时返回当前状态。

<details>
<summary>查看原文（19行）</summary>

```text
async function restartWorkspace(id, locale, { sandboxOff = false, previewHost } = {}) {
  await loadWorkspaces();
  const workspace = WORKSPACES.get(id);
  if (workspace === undefined) {
    return {
      ok: false,
      workspace: null,
      error: { code: 'WORKSPACE_NOT_FOUND', message: 'Local workspace was not found.' },
    };
  }
  if (workspace.building || workspace.removing) {
    return {
      ok: false,
      workspace: publicWorkspace(workspace),
      error: { code: 'WORKSPACE_BUSY', message: 'The local preview is already being prepared.' },
    };
  }
  void prepareWorkspace(workspace, locale, { sandboxOff, previewHost });
  return { ok: true, workspace: publicWorkspace(workspace), error: null };
```

</details>

#### 缺口

- 没有相同模板上的两种流程成本与结果样本。
  **影响**：只能建议可控试用，无法承诺净节时。
  **进一步探讨**：计量合格交付率、误重试、人工时间和退出后状态。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
