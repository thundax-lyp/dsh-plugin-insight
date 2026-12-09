# Mebular

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[ea6b3aa](https://github.com/Windsander/Mebular/tree/ea6b3aa766deb7c8aaf63ddf673fa97229096397/packages/dsh-plugin)

<!-- BEGIN META -->
[![GitHub ★ 441](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=441&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Windsander/Mebular) [![npm 30d 39,899](https://img.shields.io/static/v1?label=npm+30d&message=39%2C899&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@mebular/dsh-plugin) [![最新发布 2026-12-03](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-03&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@mebular/dsh-plugin)
<!-- END META -->

> **功能**：在 DeepSeek Harness 接入 Mebular 的记忆、任务图与共享 Console。

> **亮点**：[Q01](#research-q01) 通过官方 MCP 桥和会话内 Console 将查记录与检查服务接入 DSH。[Q02](#research-q02) 新版后端让历史可见性、等价写入及回放结果更明确，前提是实际接入该版本。

> **主要限制**：[Q03](#research-q03) 面板登录、MCP daemon 身份、辅助服务凭据和宿主模型是不同边界。[Q02](#research-q02) 只更新插件不能保证用户运行的服务具有新版检索和回放行为。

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
  - [Q01 · MCP、Console 和服务进程由谁负责？](#detail-section-11)
  - [Q02 · 0.3.9 下相同查询和写入为何会给出新结果？](#detail-section-12)
  - [Q03 · 会话内容和管理权跨哪些边界？](#detail-section-13)
  - [Q04 · 哪个范围值得试用，何时停止？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已经运行 Mebular 的开发者希望在 DSH 内查找稳定项目事实与任务，并在同一界面核查原记录及服务状态。

使用独立 MCP 配置并手动打开 Console 可完成相同核心查询。旧研究已核对上述桥，而本次固定插件 JS 基本沿用，主要新增行为在同仓 0.3.9 记忆实现的检索、生命周期和回放。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 官方 MCP 桥 | 查询 Mebular 记忆与任务图 | 需相容的宿主、daemon 和正确命名空间 |
| DSH Console | 在宿主内查看同机服务和记录 | 依赖宿主认证、本机 URL 和 iframe 兼容 |
| 会话记忆适配 | 可选召回、采集、检查点与宿主计划 | 服务角色、模式及模型输入各自约束 |
| 运行时管理 | 从已认证界面显式提出动作 | 缺守卫拒绝注册，卸载不清除共享数据 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH、MCP 客户端和受控本机 daemon | 工具需要 | 注册和调用记忆工具 | 返回不可用，保留手工配置 |
| 宿主 Web 及认证守卫 | 面板需要 | 注册状态和管理面 | 不注册该路由 |
| 独立辅助服务及已知身份 | 自动记忆需要 | 召回、采集或检查点 | 按模式关闭无法使用的能力 |
| 合规的宿主模型配置 | 可选规划需要 | 生成受限计划 | 跳过规划 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 核定 | 用户以个人隔离配置附接可识别本机服务 | 版本、实例和命名空间能独立确认 |
| 查询 | 用合成事实对照工具和 Console | 结果及身份一致，历史记录可回查 |
| 退出 | 发现串连、命名空间疑问或后台不明时停用 | 回手工工具并分别检查共享服务与资料 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 本机服务及图索引资源 | 确认宿主、服务身份、版本和分域 | 安装与核对成本未知 |
| 持续 | 常驻进程、图存储、可选模型消耗 | 审核旧值、后端版本及采集 | 实际容量、费用与响应时间未测 |
| 恢复 | 数据仍可能保留在共享服务 | 停用后核对在线服务、回放状态和记录 | 暂无完整退出耗时 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 接线 | 官方 MCP、状态和本机 Console 组合 | 同机多个提供者和宿主兼容 |
| 记忆当前性 | 固定后端按生命周期过滤 | 部署版本及实际回答质量 |
| 用户操作 | 宿主守卫和显式安装动作 | 焦点、管理授权及完整恢复 |

> **思考**：[Q03](#research-q03) 面板登录、MCP daemon 身份、辅助服务凭据和宿主模型是不同边界。[Q02](#research-q02) 只更新插件不能保证用户运行的服务具有新版检索和回放行为。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 通过官方 MCP 桥和会话内 Console 将查记录与检查服务接入 DSH。[Q02](#research-q02) 新版后端让历史可见性、等价写入及回放结果更明确，前提是实际接入该版本。

分开宿主状态、MCP fiber 和辅助运行时，管理守卫缺失时主动拒绝注册。后端的事务邻界和回放状态可分别核查。部分历史仍需按实际版本和权限读取。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 面板登录、MCP daemon 身份、辅助服务凭据和宿主模型是不同边界。[Q02](#research-q02) 只更新插件不能保证用户运行的服务具有新版检索和回放行为。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 仅在已有受控运行时的隔离命名空间试查一条合成事实。工具与 Console 必须指向同一已知版本和实例。出现未知数据或权限时退回手动配置、原工具和独立 Console。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持插件与后端机制，本次未执行 Mebular、模型或宿主，不宣称版本兼容、恢复可靠或查询质量提升。

- 已检查：作者 README、包清单、源码路径 packages/dsh-plugin/package.json、packages/dsh-plugin/README.md、packages/dsh-plugin/cordis.patch.yml、packages/dsh-plugin/index.js、packages/dsh-plugin/client.js、src/memory/MemoryService.ts、packages/memory-runtime/src/sidecar/outbox-replayer.ts、CHANGELOG.md、packages/dsh-plugin/memory-runtime.js 及固定范围 inventory；组件：packages/dsh-plugin。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定子包源码和同仓内存查询、写入及回放关键段，旧版内嵌证据为最后成功研究 5907bb0177d7f0d44f7f68104357ffc0a5ee9f3b。
- 下一步：源码核查。没有执行插件、daemon、模型或对照，不宣称实际运行版本、宿主认证、真实采用质量及基准提升。

**分析版本**

- **仓库**：[Windsander/Mebular](https://github.com/Windsander/Mebular)
- **版本号**：0.3.9（[固定提交 ea6b3aa](https://github.com/Windsander/Mebular/tree/ea6b3aa766deb7c8aaf63ddf673fa97229096397)）
- **版本日期**：2026-12-09（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 把预期的服务身份和命名空间校验展示给用户，在两个本机实例条件下可能减少误连接。用合成记录和故障切换对照确认效果。

源码核查。没有执行插件、daemon、模型或对照，不宣称实际运行版本、宿主认证、真实采用质量及基准提升。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 3 | 12428 | 10521 | 1349 | — |
| .md | source | 2 | 375 | — | — | 4332 |

</details>

**活跃度**

[![Issue 未关闭 10](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=10&color=737b86&logo=github)](https://github.com/Windsander/Mebular/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 11](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=11&color=737b86&logo=github)](https://github.com/Windsander/Mebular/issues?q=is%3Aissue+created%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z) [![近30天关闭 6](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=6&color=737b86&logo=github)](https://github.com/Windsander/Mebular/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z)



统计日期：2026-12-09。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：受控 Mebular 服务接入 DSH 后，怎样确认查到的是预期记忆、控制面和实际运行版本？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · MCP、Console 和服务进程由谁负责？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

用户已有一套 Mebular 记忆或任务图，需要在 DSH 会话使用工具并查原记录。子包既装配正式 DSH MCP 客户端，也注册 Web 侧栏和主面板，免去单独配同一服务的工具桥和打开另一窗口查记录。宿主 MCP 客户端使用解析出的 daemon 地址；挂载要等待其 fiber 进入活动状态，缺 peer、启动失败或依赖未就绪会返回稳定错误且释放失败实例。MCP 连接成功和 Console 图已正确显示是分别成立的条件；页面只有在已就绪、协议相容且为本机地址时才展示 iframe，并提供载入失败的替代界面。

默认附接已有 daemon。配置可用明确的地址固定目标，也可通过环境和本机发现选取；按预期关闭插件会释放其桥、定时器及负责的生命周期实例，共享服务、数据与服务注册不会因关闭 DSH 插件而被清理。这样做有利于同机复用，但用户必须知道谁拥有后台常驻与数据目录。客户端状态请求与显式安装分开，轮询不发安装动作。本版选定子包的宿主、Web 和记忆适配器 JS 等同旧嵌入材料，固定版本主要发生包号变化。新增检索语义需要实际连接新版服务才成立。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-plugin/index.js:445-475](https://github.com/Windsander/Mebular/blob/ea6b3aa766deb7c8aaf63ddf673fa97229096397/packages/dsh-plugin/index.js#L445-L475)

默认 attach，受控生命周期与持久方式可分开。

<details>
<summary>查看原文（31行）</summary>

```text
  let lifecycle = 'attach';
  if (config.lifecycle !== undefined) {
    const value = typeof config.lifecycle === 'string'
      ? config.lifecycle.trim().toLowerCase()
      : config.lifecycle;
    if (value === 'attach' || value === 'managed' || value === 'auto') lifecycle = value;
    else notify(`invalid lifecycle ${describeValue(config.lifecycle)}; using "attach"`);
  }

  let panel = true;
  if (config.panel !== undefined) {
    if (typeof config.panel === 'boolean') panel = config.panel;
    else if (config.panel === 'on') panel = true;
    else if (config.panel === 'off') panel = false;
    else notify(`invalid panel ${describeValue(config.panel)}; using true`);
  }

  let runtime = 'auto';
  if (config.runtime !== undefined) {
    const value = typeof config.runtime === 'string' ? config.runtime.trim().toLowerCase() : config.runtime;
    if (value === 'auto' || value === 'external') runtime = value;
    else notify(`invalid runtime ${describeValue(config.runtime)}; using "auto"`);
  }

  let persistence = 'child';
  if (config.persistence !== undefined) {
    const value = typeof config.persistence === 'string'
      ? config.persistence.trim().toLowerCase()
      : config.persistence;
    if (value === 'child' || value === 'service') persistence = value;
    else notify(`invalid persistence ${describeValue(config.persistence)}; using "child"`);
```

</details>

**依据 2 · 源码核查**：[packages/dsh-plugin/index.js:496-525](https://github.com/Windsander/Mebular/blob/ea6b3aa766deb7c8aaf63ddf673fa97229096397/packages/dsh-plugin/index.js#L496-L525)

区分明确地址与环境／运行状态发现。

<details>
<summary>查看原文（30行）</summary>

```text
  let explicitDaemonUrl = null;
  if (config.daemonUrl !== undefined) {
    const href = httpUrl(config.daemonUrl);
    if (href === null) {
      notify('invalid daemonUrl; using the loopback default');
    } else {
      const parsed = new URL(href);
      if (parsed.username !== '' || parsed.password !== '') {
        notify('credentials in daemonUrl are not allowed; using the loopback default');
      } else {
        explicitDaemonUrl = normalizeDaemonUrl(config.daemonUrl, `http://127.0.0.1:${DEFAULT_PORT}`);
      }
    }
  }

  let daemonUrl;
  if (explicitDaemonUrl !== null) {
    daemonUrl = explicitDaemonUrl;
  } else {
    const port = envPort(env);
    if (port !== null) {
      daemonUrl = `http://127.0.0.1:${port}`;
    } else {
      const runtimeOptions = { env };
      if (opts.home !== undefined) runtimeOptions.home = opts.home;
      // An explicit `runtime` (even null) is a test seam that disables or
      // supplies the document instead of reading <home>/runtime.json.
      if (opts.runtime !== undefined) runtimeOptions.runtime = opts.runtime;
      const runtimeState = readRuntimeState(runtimeOptions);
      daemonUrl = runtimeDaemonUrl(runtimeState, { pidAlive: opts.pidAlive })
```

</details>

**依据 3 · 源码核查**：[packages/dsh-plugin/index.js:4995-5042](https://github.com/Windsander/Mebular/blob/ea6b3aa766deb7c8aaf63ddf673fa97229096397/packages/dsh-plugin/index.js#L4995-L5042)

加载宿主 peer、连接 daemon、等待活动状态并释放失败实例。

<details>
<summary>查看原文（48行）</summary>

```text
  let module;
  try {
    module = typeof opts.importModule === 'function'
      ? await opts.importModule(MCP_CLIENT_PACKAGE)
      : await import('@deepseek-ai/dsh-mcp-client');
  } catch (error) {
    // Outside a DSH host the peer is absent (ERR_MODULE_NOT_FOUND). Keep the
    // return code stable and never echo the resolver message (it contains
    // absolute paths).
    const code = error?.code === 'ERR_MODULE_NOT_FOUND' || error?.code === 'MODULE_NOT_FOUND'
      ? 'peer_missing'
      : 'peer_import_failed';
    log('warn', `mcp client mount failed (${code})`);
    return { ok: false, code };
  }

  let fiber;
  try {
    fiber = ctx.plugin(module, {
      serverName: 'mebular',
      transport: 'streamable-http',
      url: joinUrl(daemonUrl, '/mcp'),
      failOnStartupError: true,
    });
  } catch {
    log('warn', 'mcp client mount failed (mcp_client_mount_failed)');
    return { ok: false, code: 'mcp_client_mount_failed' };
  }

  // cordis `ctx.plugin()` returns a Fiber that is also PromiseLike; awaiting it
  // settles activation and rethrows a startup error. Only after that may the
  // bridge count as mounted. A plain plugin double has no `then`, so it is
  // already settled.
  try {
    if (fiber !== null && (typeof fiber === 'object' || typeof fiber === 'function') && typeof fiber.then === 'function') {
      await fiber;
    }
    // Pending dependencies keep a cordis fiber in state 0 without rejecting
    // `await`. Treat that (and any other non-active state) as a failed mount so
    // the supervisor retries instead of claiming tools exist.
    if (fiber !== null && typeof fiber === 'object' && typeof fiber.state === 'number' && fiber.state !== 2) {
      throw new Error('inactive fiber');
    }
  } catch {
    await disposeFiber(fiber);
    log('warn', 'mcp client mount failed (mcp_client_start_failed)');
    return { ok: false, code: 'mcp_client_start_failed' };
  }
```

</details>

**依据 4 · 源码核查**：[packages/dsh-plugin/index.js:5670-5682](https://github.com/Windsander/Mebular/blob/ea6b3aa766deb7c8aaf63ddf673fa97229096397/packages/dsh-plugin/index.js#L5670-L5682)

同一运行状态更新界面和记忆适配器，与 MCP 挂载协调。

<details>
<summary>查看原文（13行）</summary>

```text
    onSnapshot: (snapshot) => {
      agentStatus.update(snapshot);
      memoryRuntime.updateSnapshot(snapshot);
    },
    mount: (daemonUrl) => mountMcp(ctx, daemonUrl, {
      // Success is logged once by mountMcp; failures are logged by the
      // supervisor only when the stable code changes.
      log: (level, message) => {
        if (level === 'info') log(level, message);
      },
      ...(typeof opts.importModule === 'function' ? { importModule: opts.importModule } : {}),
    }),
  });
```

</details>

**依据 5 · 源码核查**：[packages/dsh-plugin/index.js:5684-5705](https://github.com/Windsander/Mebular/blob/ea6b3aa766deb7c8aaf63ddf673fa97229096397/packages/dsh-plugin/index.js#L5684-L5705)

插件负责自己的定时器、桥和进程释放，共享服务数据仍独立。

<details>
<summary>查看原文（22行）</summary>

```text
  if (typeof ctx.effect === 'function') {
    ctx.effect(
      () => () => {
        // Unloading the DSH entry only releases this plugin's own supervise and
        // timers. The shared runtime, provider/service records and Mebular data
        // stay untouched; `mebular runtime service uninstall` is the explicit
        // removal action.
        agentStatus.dispose();
        const memoryRuntimeDisposal = Promise.resolve()
          .then(() => memoryRuntime.dispose())
          .catch((error) => {
            log('warn', `memory runtime dispose failed (${safeErrorCode(error)})`);
          });
        const bridgeDisposal = Promise.resolve()
          .then(() => bridge.dispose())
          .catch(() => {});
        // Cordis/DSH unload awaits this effect disposal: the supervise process
        // needs its full stop window to release the child daemon it owns.
        const lifecycleDisposal = Promise.resolve()
          .then(() => lifecycle.dispose?.())
          .catch((error) => {
            log('warn', `lifecycle dispose failed (${safeErrorCode(error)})`);
```

</details>

**依据 6 · 源码核查**：[packages/dsh-plugin/client.js:561-570](https://github.com/Windsander/Mebular/blob/ea6b3aa766deb7c8aaf63ddf673fa97229096397/packages/dsh-plugin/client.js#L561-L570)

iframe 前检查本机服务状态及协议。

<details>
<summary>查看原文（10行）</summary>

```text
    function isReadyInfo(info) {
      const embedUrl = safeHttpUrl(info?.embedUrl);
      return Boolean(
        info?.ok === true &&
          info?.status === 'up' &&
          info?.loopback === true &&
          info?.embedProtocol === 1 &&
          embedUrl !== null &&
          isLoopbackHttpUrl(embedUrl),
      );
```

</details>

**依据 7 · 源码核查**：[packages/dsh-plugin/client.js:1369-1391](https://github.com/Windsander/Mebular/blob/ea6b3aa766deb7c8aaf63ddf673fa97229096397/packages/dsh-plugin/client.js#L1369-L1391)

Console iframe 和载入状态回退。

<details>
<summary>查看原文（23行）</summary>

```text
      const body = showFrame
        ? h(
            'div',
            { style: styles.frameWrap },
            h('iframe', {
              key: `${refreshToken}:${embedUrl}`,
              src: embedUrl,
              title: 'Mebular Console',
              sandbox: 'allow-scripts allow-same-origin allow-forms',
              referrerPolicy: 'origin',
              style: styles.frame,
              onLoad: (event) => {
                // A cross-origin Console throws on contentWindow.location, which
                // proves a real document loaded. A readable about:blank usually
                // means CSP blocked the frame; switch to the guidance page.
                try {
                  const href = event?.currentTarget?.contentWindow?.location?.href;
                  setFrameState(href === 'about:blank' ? 'failed' : 'ready');
                } catch {
                  setFrameState('ready');
                }
              },
              onError: () => setFrameState('failed'),
```

</details>

**依据 8 · 源码核查**：[packages/dsh-plugin/client.js:814-842](https://github.com/Windsander/Mebular/blob/ea6b3aa766deb7c8aaf63ddf673fa97229096397/packages/dsh-plugin/client.js#L814-L842)

安装由显式行为触发而非状态轮询。

<details>
<summary>查看原文（29行）</summary>

```text
       * a fixed host route and one action, never a version/tag/URL.
       */
      async function postAction(path, action, { timeoutScale = 4 } = {}) {
        const signal =
          typeof AbortSignal !== 'undefined' && typeof AbortSignal.timeout === 'function'
            ? AbortSignal.timeout(timeoutMs * timeoutScale)
            : undefined;
        const init = {
          method: 'POST',
          cache: 'no-store',
          headers: { accept: 'application/json', 'content-type': 'application/json' },
          body: JSON.stringify({ action }),
          ...(signal === undefined ? {} : { signal }),
        };
        const response = await fetchImpl(path, init);
        if (!response.ok) throw new Error(`HTTP ${response.status}`);
        return response.json().catch(() => null);
      }

      /**
       * One explicit user action -> one POST. Never called by polling. The
       * host owns install state; the next embed-info read reflects it.
       */
      function install(action = 'install') {
        if (installInFlight !== null) return installInFlight;
        const request = (async () => {
          publish({ installPending: true, installError: null });
          try {
            await postAction(RUNTIME_INSTALL_PATH, action);
```

</details>

#### 缺口

- 未在真实 DSH 验证同机多个 Mebular 服务之间的选择、防串连和卸载
  **影响**：无法确认实际宿主上服务与 UI 指向同一份数据
  **进一步探讨**：在一次性独立配置使用已知来源的服务与合成记录，互查工具和 Console 身份与查询结果

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 0.3.9 下相同查询和写入为何会给出新结果？

**研究主题**：功能与机制、贡献与相对优势、缺陷与关键质疑、工程质量与复用

#### 完整回答

变化来自同仓记忆实现和 sidecar 回放器。新版默认检索先融合词法与向量基础排序，只在其后加入未出现的纯图关系候选，后者有来源标记而不伪造相关性分。最终再次核对删除、内部标记、归档、类型、过滤与生命周期。这样避免图关系先占基础排序的前列，图关系单独能提升多少答案质量未知。被替代或退役的旧事实默认不作为当前事实返回。明确查历史能打开旧值，时间查询可在受限有效期内读取退役前事实，普通非事实对象不按时间反卷。

写入依命名空间在单个服务内串行，对已保存内容哈希且被确认为可用的等价记录返回既有 ID。无哈希旧记录不自动补建，多进程或跨设备仍不能按该锁当作全局去重。sidecar 在收到响应后仍用租约完成权威核对：明确的永久部分失败转终态，仍不确定时留下带可能已写入的重试项，只有完成需核的记录与细节才结算。调用者要区分失败、排队中与已落地。它们是固定同仓实现，不会随着安装 DSH 子包自动改变外部 daemon。发布日志给出的检索夹具是内部烟测，不能作为官方基准或采用收益。

#### 证据与依据

**依据 1 · 源码核查**：[src/memory/MemoryService.ts:1196-1218](https://github.com/Windsander/Mebular/blob/ea6b3aa766deb7c8aaf63ddf673fa97229096397/src/memory/MemoryService.ts#L1196-L1218)

默认过滤掉图排名维度，主词法及向量仍融合。

<details>
<summary>查看原文（23行）</summary>

```text
      const graphOnlyHits = graphHits.filter((hit) => !baseIds.has(hit.node.id));
      const unionTotal = new Set([
        ...lexicalIds,
        ...vectorIds,
        ...graphHits.map((hit) => hit.node.id),
      ]).size;
      totalMatchesHint = Math.max(unionTotal, lexicalTotal, vectorTotal);

      const lists: Array<{ name: string; items: Array<{ node: Node }> }> = [];
      if (lexicalHits.length > 0) lists.push({ name: 'lexical', items: lexicalHits });
      if (vectorHits.length > 0) lists.push({ name: 'vector', items: vectorHits });
      // A5a 回归：只有 rrf 模式复现历史 equal-RRF；默认 post-fusion 不把 graph 当 rank list。
      if (this.graphFusion === 'rrf' && graphHits.length > 0) {
        lists.push({ name: 'graph', items: graphHits });
      }

      let baseNodes: typeof nodes;
      if (lists.length > 1) {
        // 多路命中：RRF 只使用排名，避免 BM25 与 cosine 量纲不可比。
        const fused = rrfFuse(
          lists,
          (entry) => entry.node.id,
          { limit: Math.max(windowSize, 200) },
```

</details>

**依据 2 · 源码核查**：[src/memory/MemoryService.ts:1256-1265](https://github.com/Windsander/Mebular/blob/ea6b3aa766deb7c8aaf63ddf673fa97229096397/src/memory/MemoryService.ts#L1256-L1265)

将图独有结果追加在基础排序尾部。

<details>
<summary>查看原文（10行）</summary>

```text
      if (this.graphFusion === 'post-fusion') {
        // A5b：base RRF 完成后只追加真正 graph-only 的候选；不重排、不加权、
        // 不伪造 relevance，因此 graph 不挤占 base top-k，也不改变 base 分数。
        nodes = [
          ...baseNodes,
          ...graphOnlyHits.map((hit) => ({
            node: hit.node,
            ...(provenance.has(hit.node.id) ? { provenance: provenance.get(hit.node.id)! } : {}),
          })),
        ];
```

</details>

**依据 3 · 源码核查**：[src/memory/MemoryService.ts:1281-1299](https://github.com/Windsander/Mebular/blob/ea6b3aa766deb7c8aaf63ddf673fa97229096397/src/memory/MemoryService.ts#L1281-L1299)

最终过滤与分页之前的生命周期检查。

<details>
<summary>查看原文（19行）</summary>

```text
    const filtered = nodes.filter(({ node }) =>
      !node.deletedAt
      && this.passFilters(node, query, entityFilterKeys)
      && !isInternalNode(node)
      // 防御性收口：即使上游某个通道漏了 archived，最终 filtered 也不得放行。
      && (includeArchived || !isArchived(node))
      && matchesMemoryTypes(node, query.types)
      // 修正/retire 后旧记录保留为历史证据，但默认不再作为“当前事实”召回。
      && isReadableAtRecall(node, includeHistory, asOf));

    const totalMatches = query.query
      ? Math.max(filtered.length, totalMatchesHint ?? 0)
      : filtered.length;
    const offset = query.offset ?? 0;
    const limited = query.limit !== undefined
      ? filtered.slice(offset, offset + query.limit)
      : filtered.slice(offset);

    return {
```

</details>

**依据 4 · 源码核查**：[src/memory/MemoryService.ts:3297-3312](https://github.com/Windsander/Mebular/blob/ea6b3aa766deb7c8aaf63ddf673fa97229096397/src/memory/MemoryService.ts#L3297-L3312)

显式历史查询和有效时间的边界。

<details>
<summary>查看原文（16行）</summary>

```text
/**
 * 读路径统一 lifecycle 可见性（P1b-2-1）：
 * - active：沿用 fact valid-time 判断；
 * - lifecycle inactive：`includeHistory` 显式返回；fact/preference 还允许
 *   `asOf < retiredAt/supersededAt` 的 valid-time 历史；非 fact 的 asOf 不回卷。
 */
function isReadableAtRecall(node: Node | null | undefined, includeHistory: boolean, asOf: number): boolean {
  if (!node) return false;
  // 显式历史优先于 valid-time 过滤（既有 query/search includeHistory 语义）。
  if (includeHistory) return true;
  if (!isLifecycleInactive(node)) return isCurrentlyValidFact(node, asOf);
  if (node.type !== 'fact') return false;
  if (!isCurrentlyValidFact(node, asOf)) return false;
  const inactiveSince = lifecycleInactiveSince(node);
  return inactiveSince !== null && asOf < inactiveSince;
}
```

</details>

**依据 5 · 源码核查**：[src/memory/MemoryService.ts:634-661](https://github.com/Windsander/Mebular/blob/ea6b3aa766deb7c8aaf63ddf673fa97229096397/src/memory/MemoryService.ts#L634-L661)

按命名空间锁住当前服务的写入。

<details>
<summary>查看原文（28行）</summary>

```text
   * relatedTo 由服务统一跳过缺失/墓碑/内部对象，最后统一刷新向量索引。
   *
   * 写路径幂等下沉到 core：按 namespace 加写锁，锁内构建一次 active-only
   * contentHash 索引（旧记录无 contentHash 不回填），同内容直接 NOOP。
   */
  async writeRecords(
    records: StructuredMemoryRecord[],
    options: WriteRecordsOptions = {},
  ): Promise<StoredStructuredMemory[]> {
    if (!Array.isArray(records) || records.length === 0) return [];
    const namespaces = [...new Set(records.map((record) => normalizeNamespace(record.namespace)))].sort();
    return this.withWriteLocks(namespaces, async () => {
      // entity 是 capability/canonical 专属路径（公共 memory_write 没有 entity）：
      // 去重由 capability 的 exact/canonical 索引负责，core 不再为每条 entity 扫描全图；
      // 若该 namespace 已有缓存，仍复用并把新实体同步回缓存，避免后续 mixed 写漏 key。
      const hashIndex = records.every((record) => record.kind === 'entity')
        ? this.contentHashIndexView(namespaces)
        : await this.buildContentHashIndex(namespaces);
      const stored: StoredStructuredMemory[] = [];
      for (const record of records) {
        stored.push(await this.writeRecord(record, options, hashIndex));
      }
      return stored;
    });
  }

  /** namespace 级写锁尾（只串行同 namespace 的服务内写入，不跨进程/设备）。 */
  private readonly writeLockTails = new Map<string, Promise<void>>();
```

</details>

**依据 6 · 源码核查**：[src/memory/MemoryService.ts:2269-2288](https://github.com/Windsander/Mebular/blob/ea6b3aa766deb7c8aaf63ddf673fa97229096397/src/memory/MemoryService.ts#L2269-L2288)

内容哈希命中后返回现有对象身份。

<details>
<summary>查看原文（20行）</summary>

```text
    const providedHash = stringValue(metadata.contentHash);
    const contentHash = providedHash ?? structuredContentHash(record);
    const hashValidFrom = providedHash === undefined && record.contentHashIncludesValidFrom !== false
      ? record.validFrom
      : undefined;
    const key = contentHashIndexKey(namespace, contentHash);
    const existing = hashIndex
      ? await this.resolveContentHashHit(hashIndex, namespace, key, contentHash, Date.now())
      : null;
    if (existing) {
      return {
        id: existing.id,
        type: existing.type,
        kind: record.kind,
        createdAt: existing.createdAt,
        node: existing,
        skippedRelatedTo: [],
        vectorIndexed: true,
        status: 'duplicate',
      };
```

</details>

**依据 7 · 源码核查**：[packages/memory-runtime/src/sidecar/outbox-replayer.ts:375-404](https://github.com/Windsander/Mebular/blob/ea6b3aa766deb7c8aaf63ddf673fa97229096397/packages/memory-runtime/src/sidecar/outbox-replayer.ts#L375-L404)

权威对账报告确定失败时持久化终态。

<details>
<summary>查看原文（30行）</summary>

```text
      phase = 'settle';
      // 响应已确认：把 lease 续到覆盖本地回读/详情写入阶段；owner 不符/已过期则拒绝。
      await this.outbox.renewReplayLease(leased.id, {
        owner,
        now: this.now(),
        leaseMs,
      });
      // 权威回读/必需项确认失败不能吞掉；交由同一 retry/dead/deadline 路径处理。
      const settlement = await this.onSettled?.(leased, envelope.data);
      if (isObject(settlement) && settlement.outcome === 'dead') {
        const failure = settlement.failure as OutboxFailureView;
        const completion = await this.outbox.completeReplay(leased.id, {
          outcome: 'dead',
          owner,
          now: this.now(),
          error: failure.code,
          failure,
        });
        await this.notifyComplete(leased.id, completion);
        const error: ReplayErrorView = {
          ...failure,
          code: failure.code,
          message: failure.message ?? '逐项永久失败',
          at: failure.at,
        };
        return {
          outcome: completion === 'skipped' ? 'skipped' : completion,
          error,
        };
      }
```

</details>

**依据 8 · 源码核查**：[packages/memory-runtime/src/sidecar/outbox-replayer.ts:405-436](https://github.com/Windsander/Mebular/blob/ea6b3aa766deb7c8aaf63ddf673fa97229096397/packages/memory-runtime/src/sidecar/outbox-replayer.ts#L405-L436)

部分提交不明则重试，完成对账后结算。

<details>
<summary>查看原文（32行）</summary>

```text
      const keepForRetry = settlement === false;
      if (keepForRetry) {
        const delay = Math.min(RETRY_MAX_MS, RETRY_BASE_MS * 2 ** Math.min(6, leased.attempts));
        const partialFailure: ReplayErrorView = {
          code: 'partial_failure',
          message: '部分写入未完成；可能已有对象提交，需要权威回读对账',
          at: this.now(),
          disposition: 'ambiguous',
          stage: 'settle',
          possibleCommit: true,
        };
        const completion = await this.outbox.completeReplay(leased.id, {
          outcome: 'retry',
          owner,
          now: this.now(),
          error: 'partial_failure',
          retryDelayMs: delay,
          failure: failureOf(partialFailure),
        });
        await this.notifyComplete(leased.id, completion);
        return { outcome: completion === 'skipped' ? 'skipped' : completion, error: partialFailure };
      }
      // HTTP/capability 已确认且本地必需项对账完成；即使响应在 deadline 后到达，
      // 也只能按 committed 移除活动项，不能再由 cleanup 写成 dead。
      const completion = await this.outbox.completeReplay(leased.id, {
        outcome: 'settled',
        owner,
        now: this.now(),
      });
      await this.notifyComplete(leased.id, completion);
      if (completion === 'skipped') return { outcome: 'skipped' };
      return { outcome: 'settled', count: settledCount(envelope.data) };
```

</details>

**依据 9 · 作者声明**：[CHANGELOG.md:105-113](https://github.com/Windsander/Mebular/blob/ea6b3aa766deb7c8aaf63ddf673fa97229096397/CHANGELOG.md#L105-L113)

作者标明诊断夹具的范围和无质量提升声明。

```text
### Evidence

- Internal retrieval-quality fixture v2: 72 records / 30 queries, `scope: internal`,
  `official: false`; Hit@3 `0.50`, MRR@10 `0.4697`, SufficientEvidence@3 `0.50`,
  exact fidelity `1.0`, namespace-isolation violations `0`. This is a diagnostic smoke
  baseline, not a quality gate, net-benefit claim or leaderboard result.
- Targeted A4/A5a/A5b test on the same fixture asserts that A5b keeps the A4 base prefix
  and scores unchanged, appends graph-only candidates without relevance, and that the
  default constructor equals explicit `post-fusion`. It does not claim A5b beats A5a.
```

#### 缺口

- 没有用实际接入的运行时复查检索结果、等价记录与回放数据库终态
  **影响**：不能把同仓的 0.3.9 实现归给用户已经运行的任意 daemon
  **进一步探讨**：在固定服务版本与隔离命名空间用合成记录核对顺序、历史可见性、重复记录 ID 和回执

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 会话内容和管理权跨哪些边界？

**研究主题**：工程质量与复用、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

宿主注册面板、安装及升级路由前要求 Web 服务和 DSH Connection 守卫可用，缺失时整组不注册。安装处理先检查本机来源再应用宿主守卫，接收固定动作，不接受由浏览器指定下载版本或地址。界面打开、会话可查询和运行时可由用户管理应分别核验。宿主请求认证确认的是谁能操作这一面板，不能据此确认附接的本地服务就是预期身份。

记忆适配器另从自身发现文件核对就绪、时间、API 版本及模式；使用明确地址时，本地适配器允许发起能力请求，服务自身仍可拒绝。服务请求可附本机凭据与实例标识。预步骤只在第一步尝试召回，且要求当前会话有可维护的上下文投影，否则放弃，避免无法在后续移除的记忆残留。启用采集时，会话用户、助手及部分工具事件经文本提取、脱敏和截断送本机辅助服务，不能将脱敏实现视作所有隐私内容已删除。另有宿主规划，通过会话 provider/model 发送有长度约束的 transcript 以生成计划，模型可能并非本机服务；没有配置或宿主能力就跳过。接入时应先核三条路径分别处理哪些记录和权限。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-plugin/index.js:5727-5758](https://github.com/Windsander/Mebular/blob/ea6b3aa766deb7c8aaf63ddf673fa97229096397/packages/dsh-plugin/index.js#L5727-L5758)

宿主守卫缺失时不挂载管理及状态路由。

<details>
<summary>查看原文（32行）</summary>

```text
  if (typeof ctx.inject !== 'function') return;
  ctx.inject(['webServer', 'connection'], (webCtx) => {
    const webServer = webCtx?.webServer;
    if (webServer === undefined || webServer === null) return;
    // DSH's native guard covers the Host/Origin fence and the signed browser
    // cookie that the same-origin panel already carries. Loopback remains the
    // first gate inside each handler; this is the second. Without it, refuse to
    // register the routes rather than serving them without authentication.
    const guard = createConnectionGuard(webCtx?.connection);
    if (guard === null) {
      log('warn', 'connection guard unavailable; refusing to register Mebular web routes');
      return;
    }
    const handler = createEmbedInfoHandler({
      config: resolved,
      lifecycle,
      installManager,
      upgradeManager,
      guard,
    });
    const installHandler = createRuntimeInstallHandler({
      config: resolved,
      manager: installManager,
      env: opts.env,
      guard,
    });
    const upgradeHandler = createRuntimeUpgradeHandler({
      config: resolved,
      manager: upgradeManager,
      env: opts.env,
      guard,
    });
```

</details>

**依据 2 · 源码核查**：[packages/dsh-plugin/index.js:3611-3624](https://github.com/Windsander/Mebular/blob/ea6b3aa766deb7c8aaf63ddf673fa97229096397/packages/dsh-plugin/index.js#L3611-L3624)

安装服务检查本机连接和宿主授权，再解析请求。

<details>
<summary>查看原文（14行）</summary>

```text
  return async function handleRuntimeInstall(req, res) {
    if (!isLoopbackAddress(req?.socket?.remoteAddress)) {
      if (res !== null && typeof res === 'object' && typeof res.end === 'function') {
        res.statusCode = 404;
        res.end();
      }
      return;
    }
    if (rejectIfUnauthorized(guard, req, res)) return;
    if (req.method !== 'POST') {
      sendJson(res, 405, { ok: false, error: 'method_not_allowed' }, { allow: 'POST' });
      return;
    }
    const body = await readInstallBody(req);
```

</details>

**依据 3 · 源码核查**：[packages/dsh-plugin/index.js:3649-3656](https://github.com/Windsander/Mebular/blob/ea6b3aa766deb7c8aaf63ddf673fa97229096397/packages/dsh-plugin/index.js#L3649-L3656)

写入口仅允许指定动作。

```text
    const keys = Object.keys(input);
    if (keys.some((key) => key !== 'action')) {
      sendJson(res, 400, { ok: false, error: 'unsupported_parameters' });
      return;
    }
    const action = input.action === undefined ? 'install' : input.action;
    if (typeof action !== 'string' || !RUNTIME_INSTALL_ACTIONS.includes(action)) {
      sendJson(res, 400, { ok: false, error: 'invalid_action' });
```

**依据 4 · 源码核查**：[packages/dsh-plugin/memory-runtime.js:1208-1245](https://github.com/Windsander/Mebular/blob/ea6b3aa766deb7c8aaf63ddf673fa97229096397/packages/dsh-plugin/memory-runtime.js#L1208-L1245)

辅助服务发现检查时效、API、状态及身份字段投影。

<details>
<summary>查看原文（38行）</summary>

```text
function validateDiscovery(document, now) {
  if (!isObject(document)) return { value: null, reason: 'runtime_discovery_invalid' };
  if (document.kind !== 'mebular-memory-runtime' || document.schema !== 1) {
    return { value: null, reason: 'runtime_discovery_invalid' };
  }
  if (document.state !== 'ready' && document.state !== 'degraded') {
    return { value: null, reason: 'runtime_not_ready' };
  }
  const apiVersion = Number.isInteger(document.apiVersion) ? document.apiVersion : null;
  if (apiVersion !== null && apiVersion !== 1) {
    return { value: null, reason: 'runtime_api_unsupported' };
  }
  const updatedAt = Number(document.updatedAt);
  if (!Number.isFinite(updatedAt) || updatedAt <= 0 || now - updatedAt > 15_000 || updatedAt - now > 60_000) {
    return { value: null, reason: 'runtime_discovery_stale' };
  }
  const url = normalizeRuntimeBaseUrl(document.url);
  if (url.length === 0) return { value: null, reason: 'runtime_discovery_invalid' };
  const mode = typeof document.mode === 'string' ? document.mode.trim().toLowerCase() : null;
  if (mode !== null && !DISCOVERY_ACTIVE_MODES.has(mode)) {
    return { value: null, reason: 'runtime_mode_mcp' };
  }
  const capabilities = isObject(document.capabilities) ? document.capabilities : {};
  return {
    value: {
      url,
      apiVersion: apiVersion ?? 1,
      state: document.state,
      degraded: document.degraded === true || document.state === 'degraded',
      mode,
      capabilities,
      tokenFile: typeof document.tokenFile === 'string' && document.tokenFile.length > 0
        ? document.tokenFile
        : null,
      profileId: typeof document.profileId === 'string' ? document.profileId : null,
      cloudId: typeof document.cloudId === 'string' ? document.cloudId : null,
      runtimeVersion: typeof document.runtimeVersion === 'string' ? document.runtimeVersion : null,
    },
```

</details>

**依据 5 · 源码核查**：[packages/dsh-plugin/memory-runtime.js:2049-2060](https://github.com/Windsander/Mebular/blob/ea6b3aa766deb7c8aaf63ddf673fa97229096397/packages/dsh-plugin/memory-runtime.js#L2049-L2060)

自动发现按能力限制；明确地址跳过这里的发现判断。

<details>
<summary>查看原文（12行）</summary>

```text
  function runtimeAllows(feature) {
    if (staticUrl !== null) return true;
    const value = discoveryCache?.value ?? null;
    if (value === null) return false;
    if (value.mode !== null && !DISCOVERY_ACTIVE_MODES.has(value.mode)) return false;
    if (feature === 'recall') {
      return capabilityEnabled(value.capabilities, 'context')
        && capabilityEnabled(value.capabilities, 'recall');
    }
    if (feature === 'ingest') return capabilityEnabled(value.capabilities, 'ingest');
    if (feature === 'checkpoint') return capabilityEnabled(value.capabilities, 'checkpoint');
    return true;
```

</details>

**依据 6 · 源码核查**：[packages/dsh-plugin/memory-runtime.js:2433-2447](https://github.com/Windsander/Mebular/blob/ea6b3aa766deb7c8aaf63ddf673fa97229096397/packages/dsh-plugin/memory-runtime.js#L2433-L2447)

辅助服务单独送认证与实例字段。

<details>
<summary>查看原文（15行）</summary>

```text
    const run = (async () => {
      try {
        const headers = {
          accept: 'application/json',
          'content-type': 'application/json',
          'x-mebular-adapter': 'dsh/0.3.0',
          'x-mebular-adapter-api': '1',
          'x-mebular-host-app': HOST_APP,
          'x-mebular-host-instance': hostInstanceId,
        };
        if (tokenInfo.token.length > 0) headers.authorization = `Bearer ${tokenInfo.token}`;
        if (typeof requestOptions.idempotencyKey === 'string' && requestOptions.idempotencyKey.length > 0) {
          headers['idempotency-key'] = requestOptions.idempotencyKey;
        }
        const response = await fetchImpl(`${endpoint.url}${path}`, {
```

</details>

**依据 7 · 源码核查**：[packages/dsh-plugin/memory-runtime.js:3255-3283](https://github.com/Windsander/Mebular/blob/ea6b3aa766deb7c8aaf63ddf673fa97229096397/packages/dsh-plugin/memory-runtime.js#L3255-L3283)

第一步召回并要求可维护会话投影，缺失时拒绝注入。

<details>
<summary>查看原文（29行）</summary>

```text
  async function onPreStep(payload, next) {
    if (payload?.step === 1 && config.hideMemoryTools && isObject(payload.agent)) {
      // Cover agents created before this adapter attached, and make a mode
      // switch visible to the same session even when no tools/change lands.
      trackAgent(payload.agent);
      await refreshToolSurface(true);
    }
    const proposed = await next();
    if (!isObject(proposed) || proposed.kind !== 'enter' || !Array.isArray(proposed.messages)) {
      return proposed;
    }
    const messages = stripMemoryMessages(proposed.messages);
    const decision = messages === proposed.messages ? proposed : { ...proposed, messages };
    if (closing || disposed || !config.recall || payload?.step !== 1) return decision;
    const injection = await recallInjection(payload);
    const turn = Number.isInteger(payload?.turn) ? payload.turn : null;
    const stamped = injection === null ? null : stampMemoryMessage(injection, turn, payload?.step);
    try {
      if (applyMemorySurface(payload?.agent?.session, stamped, turn, payload?.step)) {
        return decision;
      }
    } catch {
      // A session that rejects surface ownership falls back below only when it
      // exposes no session history surface at all.
    }
    // No removable session surface: refuse the injection. A request-batch
    // memory block cannot be reliably removed on the next miss turn, so even a
    // legacy session without `snapshotEvents` must not receive one.
    return decision;
```

</details>

**依据 8 · 源码核查**：[packages/dsh-plugin/memory-runtime.js:1250-1281](https://github.com/Windsander/Mebular/blob/ea6b3aa766deb7c8aaf63ddf673fa97229096397/packages/dsh-plugin/memory-runtime.js#L1250-L1281)

候选采集类型、脱敏与按字节裁限。

<details>
<summary>查看原文（32行）</summary>

```text
function eventChunk(session, event, config, homeDir) {  let role = null;
  let text = '';
  if (event.type === 'user/message') {
    if (!isObject(event.data) || !isObject(event.data.source) || event.data.source.kind !== 'user') return null;
    role = 'user';
    text = contentText(event.data.content);
  } else if (event.type === 'assistant/message') {
    role = 'assistant';
    text = contentText(event.data?.message?.content);
  } else if (event.type === 'tool/call') {
    role = 'tool';
    const name = typeof event.data?.name === 'string' ? event.data.name : 'tool';
    const args = typeof event.data?.arguments === 'string' ? event.data.arguments : '';
    text = `tool call: ${name}\n${args}`;
  } else if (event.type === 'tool/result') {
    role = 'tool';
    text = contentText(event.data?.message?.content);
    const reason = typeof event.data?.error?.reason === 'string' ? event.data.error.reason : '';
    if (reason.length > 0) text = `${text}\n${reason}`;
  } else {
    return null;
  }
  const cleaned = truncateBytes(redactMemoryText(text, { homeDir }), config.maxChunkBytes).trim();
  if (role === null || cleaned.length === 0) return null;
  return {
    role,
    text: cleaned,
    at: Number.isFinite(event.time) ? event.time : Date.now(),
    messageId: `${typeof session?.id === 'string' ? session.id : 'session'}:${event.seq}`,
    contentHash: hashText(cleaned),
    chunkIndex: event.seq,
  };
```

</details>

**依据 9 · 源码核查**：[packages/dsh-plugin/memory-runtime.js:3043-3069](https://github.com/Windsander/Mebular/blob/ea6b3aa766deb7c8aaf63ddf673fa97229096397/packages/dsh-plugin/memory-runtime.js#L3043-L3069)

宿主维护及模型能力缺失时不运行计划调用。

<details>
<summary>查看原文（27行）</summary>

```text
    const run = typeof agent?.runMaintenance === 'function' ? agent.runMaintenance : null;
    if (run === null) {
      stats.hostPlan.skipped += 1;
      return;
    }
    let llm = null;
    try {
      llm = ctx.llm;
    } catch {
      llm = null;
    }
    if (!llm || typeof llm.prepareCall !== 'function') {
      stats.hostPlan.skipped += 1;
      return;
    }
    const session = agent?.session;
    let header = undefined;
    try {
      header = typeof session?.requestHeader === 'function' ? session.requestHeader() : undefined;
    } catch {
      header = undefined;
    }
    const callConfig = isObject(header?.config) ? header.config : null;
    if (callConfig === null || typeof callConfig.provider !== 'string' || typeof callConfig.model !== 'string') {
      stats.hostPlan.skipped += 1;
      return;
    }
```

</details>

**依据 10 · 源码核查**：[packages/dsh-plugin/memory-runtime.js:3070-3094](https://github.com/Windsander/Mebular/blob/ea6b3aa766deb7c8aaf63ddf673fa97229096397/packages/dsh-plugin/memory-runtime.js#L3070-L3094)

以有限 transcript 构造模型请求并设超时。

<details>
<summary>查看原文（25行）</summary>

```text
    const transcript = transcriptFor(session, config.hostPlanMaxTranscriptChars);
    if (transcript.length === 0) {
      stats.hostPlan.skipped += 1;
      return;
    }
    const plannerPrompt = `${HOST_PLAN_PROMPT}\n\n<<<TRANSCRIPT\n${transcript}\nTRANSCRIPT>>>`;
    const plannerSessionId = safeThreadId(session?.id);
    const plannerRecord = plannerSessionId ? {
      outputHashes: new Set(),
      promptHashes: new Set([plannerTextHash(plannerPrompt)]),
      messageIds: new Set(),
      pending: [],
      settled: false,
      flushing: false,
      expiresAt: now() + PLANNER_FINGERPRINT_TTL_MS,
    } : null;
    if (plannerSessionId && plannerRecord) plannerRecords.set(plannerSessionId, plannerRecord);
    try {
      await run.call(agent, async (agentSignal) => {
        const scope = createAbortScope(
          agentSignal,
          config.hostPlanTimeoutMs,
          setTimeoutFn,
          clearTimeoutFn,
        );
```

</details>

**依据 11 · 源码核查**：[packages/dsh-plugin/memory-runtime.js:3101-3120](https://github.com/Windsander/Mebular/blob/ea6b3aa766deb7c8aaf63ddf673fa97229096397/packages/dsh-plugin/memory-runtime.js#L3101-L3120)

实际使用会话配置发送模型调用。

<details>
<summary>查看原文（20行）</summary>

```text
          const prepared = await llm.prepareCall(
            { ...callConfig, maxTokens: Math.min(256, Number.isFinite(callConfig.maxTokens) ? callConfig.maxTokens : 256) },
            scope.signal,
          );
          if (!prepared || typeof prepared.stream !== 'function') {
            stats.hostPlan.skipped += 1;
            return;
          }
          const preparedConfig = isObject(prepared.config) ? prepared.config : callConfig;
          const stream = prepared.stream({
            provider: preparedConfig.provider,
            model: preparedConfig.model,
            ...(preparedConfig.reasoningEffort === undefined ? {} : { reasoningEffort: preparedConfig.reasoningEffort }),
            ...(preparedConfig.temperature === undefined ? {} : { temperature: preparedConfig.temperature }),
            maxTokens: Math.min(256, Number.isFinite(preparedConfig.maxTokens) ? preparedConfig.maxTokens : 256),
            messages: [{
              role: 'user',
              content: [{ type: 'text', text: plannerPrompt }],
            }],
            signal: scope.signal,
```

</details>

#### 缺口

- 未实测同机不匹配服务、浏览器登录、送模请求数据及采集下线
  **影响**：不能承诺误连、越权或隐私问题在部署环境被完整阻断
  **进一步探讨**：在独立环境用无敏感占位内容，核对浏览器账号、本机服务身份、实际调用日志和已采集记录

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 哪个范围值得试用，何时停止？

**研究主题**：效果与总成本、新假设与验证、采用判断

#### 完整回答

适合已有受控 Mebular 运行时、需要从 DSH 重复查一条团队记忆的开发者做分步骤试用。先在个人隔离配置确认 Console 和 MCP 工具都连接到相同的已知本机服务、版本和命名空间，查看合成事实能查到、失效旧值被排除和故障后可回来；只在明确了解额外采集、宿主模型和缓存行为后考虑扩展范围。无拥有权的数据、服务身份不明、记录跨命名空间或回放状态无法解释时，停止接入并改用原有记忆工具与独立 Console。卸载 DSH 插件只释放本插件占用，要单独核对共享服务和历史存储。

值得验证的设计是把当前 MCP 目标、Console 目标和辅助服务的预期 profile、版本及命名空间同时展示并在不匹配时阻止写入。可以用两个只含合成记忆的本机运行实例，构造一次服务变化与一次不匹配情形，对照现有流程及显式身份核对的误连识别和恢复步骤。若两者都能及时发现错误，或提示不能减少检视成本，则不支持新增设计。首次核对、常驻服务、模型消耗及恢复人工投入均未知。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-plugin/index.js:496-525](https://github.com/Windsander/Mebular/blob/ea6b3aa766deb7c8aaf63ddf673fa97229096397/packages/dsh-plugin/index.js#L496-L525)

固定或发现目标的现有路径，为双实例对照提供实际输入。

<details>
<summary>查看原文（30行）</summary>

```text
  let explicitDaemonUrl = null;
  if (config.daemonUrl !== undefined) {
    const href = httpUrl(config.daemonUrl);
    if (href === null) {
      notify('invalid daemonUrl; using the loopback default');
    } else {
      const parsed = new URL(href);
      if (parsed.username !== '' || parsed.password !== '') {
        notify('credentials in daemonUrl are not allowed; using the loopback default');
      } else {
        explicitDaemonUrl = normalizeDaemonUrl(config.daemonUrl, `http://127.0.0.1:${DEFAULT_PORT}`);
      }
    }
  }

  let daemonUrl;
  if (explicitDaemonUrl !== null) {
    daemonUrl = explicitDaemonUrl;
  } else {
    const port = envPort(env);
    if (port !== null) {
      daemonUrl = `http://127.0.0.1:${port}`;
    } else {
      const runtimeOptions = { env };
      if (opts.home !== undefined) runtimeOptions.home = opts.home;
      // An explicit `runtime` (even null) is a test seam that disables or
      // supplies the document instead of reading <home>/runtime.json.
      if (opts.runtime !== undefined) runtimeOptions.runtime = opts.runtime;
      const runtimeState = readRuntimeState(runtimeOptions);
      daemonUrl = runtimeDaemonUrl(runtimeState, { pidAlive: opts.pidAlive })
```

</details>

**依据 2 · 源码核查**：[packages/dsh-plugin/index.js:5684-5705](https://github.com/Windsander/Mebular/blob/ea6b3aa766deb7c8aaf63ddf673fa97229096397/packages/dsh-plugin/index.js#L5684-L5705)

停用插件与共享服务数据的生命周期边界。

<details>
<summary>查看原文（22行）</summary>

```text
  if (typeof ctx.effect === 'function') {
    ctx.effect(
      () => () => {
        // Unloading the DSH entry only releases this plugin's own supervise and
        // timers. The shared runtime, provider/service records and Mebular data
        // stay untouched; `mebular runtime service uninstall` is the explicit
        // removal action.
        agentStatus.dispose();
        const memoryRuntimeDisposal = Promise.resolve()
          .then(() => memoryRuntime.dispose())
          .catch((error) => {
            log('warn', `memory runtime dispose failed (${safeErrorCode(error)})`);
          });
        const bridgeDisposal = Promise.resolve()
          .then(() => bridge.dispose())
          .catch(() => {});
        // Cordis/DSH unload awaits this effect disposal: the supervise process
        // needs its full stop window to release the child daemon it owns.
        const lifecycleDisposal = Promise.resolve()
          .then(() => lifecycle.dispose?.())
          .catch((error) => {
            log('warn', `lifecycle dispose failed (${safeErrorCode(error)})`);
```

</details>

**依据 3 · 源码核查**：[packages/dsh-plugin/memory-runtime.js:1230-1245](https://github.com/Windsander/Mebular/blob/ea6b3aa766deb7c8aaf63ddf673fa97229096397/packages/dsh-plugin/memory-runtime.js#L1230-L1245)

辅助服务已有可用于对照的 profile、版本与能力字段。

<details>
<summary>查看原文（16行）</summary>

```text
  const capabilities = isObject(document.capabilities) ? document.capabilities : {};
  return {
    value: {
      url,
      apiVersion: apiVersion ?? 1,
      state: document.state,
      degraded: document.degraded === true || document.state === 'degraded',
      mode,
      capabilities,
      tokenFile: typeof document.tokenFile === 'string' && document.tokenFile.length > 0
        ? document.tokenFile
        : null,
      profileId: typeof document.profileId === 'string' ? document.profileId : null,
      cloudId: typeof document.cloudId === 'string' ? document.cloudId : null,
      runtimeVersion: typeof document.runtimeVersion === 'string' ? document.runtimeVersion : null,
    },
```

</details>

**依据 4 · 源码核查**：[src/memory/MemoryService.ts:1281-1299](https://github.com/Windsander/Mebular/blob/ea6b3aa766deb7c8aaf63ddf673fa97229096397/src/memory/MemoryService.ts#L1281-L1299)

检索能按实际当前和历史可见性核对合成记录。

<details>
<summary>查看原文（19行）</summary>

```text
    const filtered = nodes.filter(({ node }) =>
      !node.deletedAt
      && this.passFilters(node, query, entityFilterKeys)
      && !isInternalNode(node)
      // 防御性收口：即使上游某个通道漏了 archived，最终 filtered 也不得放行。
      && (includeArchived || !isArchived(node))
      && matchesMemoryTypes(node, query.types)
      // 修正/retire 后旧记录保留为历史证据，但默认不再作为“当前事实”召回。
      && isReadableAtRecall(node, includeHistory, asOf));

    const totalMatches = query.query
      ? Math.max(filtered.length, totalMatchesHint ?? 0)
      : filtered.length;
    const offset = query.offset ?? 0;
    const limited = query.limit !== undefined
      ? filtered.slice(offset, offset + query.limit)
      : filtered.slice(offset);

    return {
```

</details>

#### 缺口

- 未做真实用户同任务对照，也没有观察意外切换后的恢复成本
  **影响**：无法判断采用收益、运行资源和生产可靠性
  **进一步探讨**：与手工打开 Console 和原生工具对照，记录误连、结果一致、恢复动作和耗时

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
