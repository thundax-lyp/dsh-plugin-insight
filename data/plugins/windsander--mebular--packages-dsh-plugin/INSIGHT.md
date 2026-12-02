# Mebular for DSH

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[5907bb0](https://github.com/Windsander/Mebular/tree/5907bb0177d7f0d44f7f68104357ffc0a5ee9f3b/packages/dsh-plugin)

<!-- BEGIN META -->
[![GitHub ★ 381](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=381&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Windsander/Mebular) [![npm 30d 17,597](https://img.shields.io/static/v1?label=npm+30d&message=17%2C597&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@mebular/dsh-plugin) [![最新发布 2026-11-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@mebular/dsh-plugin)
<!-- END META -->

> **功能**：把独立 Mebular 接到 DSH 的记忆工具及侧栏，并在可用宿主下执行会话级后台规划。

> **亮点**：[Q01](#research-q01) 统一发现与侧栏入口，新增受限会话规划。

> **主要限制**：[Q02](#research-q02) 管理身份、外部模型与 daemon 数据分别如何受控？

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
  - [Q01 · 子包怎样把记忆工具与 Console 接进 DSH？](#detail-section-11)
  - [Q02 · 后台规划与运行时管理有哪些边界？](#detail-section-12)
  - [Q03 · 哪些人值得试，以何结果退出？](#detail-section-13)
  - [Q04 · 能否区分宿主请求身份与 daemon 身份？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 已有 Mebular runtime 的用户反复从会话打开工具和 Console。

手工配置 MCP 与单独打开 Console。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| MCP 桥 | 宿主访问 daemon | 连接及服务身份另核 |
| 后台规划 | 使用会话模型推导会话内计划 | 需维护接口、模型与有效配置 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 相容 MCP 客户端和 daemon | 是 | 记忆工具桥 | 维持已有手工链路 |
| 宿主 Web 与连接守卫 | 面板需要 | 注册管理入口 | 不装配路由 |
| 会话模型配置 | 规划需要 | 生成会话计划 | 跳过规划 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 观察 | 用无敏感数据检查 MCP 和 Console | 分别可用 |
| 退出 | 拆挂载并检查进程与数据 | 按所有权处置 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | daemon 与模型费用 | 验证认证和连接 | 实际开销未知 |
| 维护 | 独立服务及状态 | 审核数据和退出 | 部署方式有影响 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 连接 | 统一桥与侧栏 | 真实恢复耗时 |
| 计划 | 存在额外模型调用 | 规划和记忆质量 |

> **思考**：[Q02](#research-q02) 管理身份、外部模型与 daemon 数据分别如何受控？

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 统一发现与侧栏入口，新增受限会话规划。

MCP 生命周期、宿主管理守卫与模型请求独立核对。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 管理身份、外部模型与 daemon 数据分别如何受控？

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 仅观察已有受控 daemon 的正常授权接入。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查，重连、隐私及后台调用未验。

- 已检查：作者 README、包清单、源码路径 packages/dsh-plugin/client.js、packages/dsh-plugin/cordis.patch.yml、packages/dsh-plugin/index.js、packages/dsh-plugin/memory-runtime.js、packages/dsh-plugin/package.json 及固定范围 inventory；组件：packages/dsh-plugin。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：packages/dsh-plugin；独立 daemon 的能力与数据供给没有运行验收。
- 下一步：仅固定源码。

**分析版本**

- **仓库**：[Windsander/Mebular](https://github.com/Windsander/Mebular)
- **版本号**：0.3.7（[固定提交 5907bb0](https://github.com/Windsander/Mebular/tree/5907bb0177d7f0d44f7f68104357ffc0a5ee9f3b)）
- **版本日期**：2026-11-30（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 显式绑定预期 daemon 身份可能减少误连。

仅固定源码。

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

[![Issue 未关闭 9](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=9&color=737b86&logo=github)](https://github.com/Windsander/Mebular/issues?q=is%3Aissue+is%3Aopen)

暂未获取：近30天新建、近30天关闭。

统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：对照正式旧稿 898050e5774462a41789ece6c14eae3b6a4db3af 与固定 5907bb0177d7f0d44f7f68104357ffc0a5ee9f3b，逐题核对桥、守护进程、后台规划与管理入口。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 子包怎样把记忆工具与 Console 接进 DSH？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

已有 Mebular daemon 的用户可把其 MCP 工具接入 DSH，并在 Web 侧栏打开 daemon 的 Console。MCP 桥、侧栏能力和新加的会话内模型规划分别装配；旧稿所述的记忆图与任务图继续由独立 daemon 提供。新版本 Web 管理入口要有宿主 connection 守卫，健康 daemon 并不自动让管理页面可用。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-plugin/package.json:11-23](https://github.com/Windsander/Mebular/blob/5907bb0177d7f0d44f7f68104357ffc0a5ee9f3b/packages/dsh-plugin/package.json#L11-L23)

宿主与 Web 客户端实际导出

<details>
<summary>查看原文（13行）</summary>

```text
  "type": "module",
  "main": "index.js",
  "exports": {
    ".": "./index.js",
    "./client": "./client.js",
    "./package.json": "./package.json",
    "./locale/*": "./locale/*"
  },
  "files": [
    "index.js",
    "memory-runtime.js",
    "client.js",
    "cordis.patch.yml",
```

</details>

**依据 2 · 源码核查**：[packages/dsh-plugin/cordis.patch.yml:20-29](https://github.com/Windsander/Mebular/blob/5907bb0177d7f0d44f7f68104357ffc0a5ee9f3b/packages/dsh-plugin/cordis.patch.yml#L20-L29)

挂载子包、注入 llm，默认 attach

<details>
<summary>查看原文（10行）</summary>

```text
# An explicit daemonUrl is always attach-only.
# Set daemonUrl here only to pin one instance explicitly.
- insert:
    - id: mebular
      name: '@mebular/dsh-plugin'
      # host plan 需要 ctx.llm；Cordis 不会把未声明的服务注入 apply 上下文。
      inject: [llm]
      config:
        lifecycle: attach
        panel: true
```

</details>

**依据 3 · 源码核查**：[packages/dsh-plugin/index.js:5692-5725](https://github.com/Windsander/Mebular/blob/5907bb0177d7f0d44f7f68104357ffc0a5ee9f3b/packages/dsh-plugin/index.js#L5692-L5725)

MCP 桥及生命周期启动和清理

<details>
<summary>查看原文（34行）</summary>

```text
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
          });
        const installDisposal = Promise.resolve()
          .then(() => installManager.dispose?.())
          .catch((error) => {
            log('warn', `install dispose failed (${safeErrorCode(error)})`);
          });
        const upgradeDisposal = Promise.resolve()
          .then(() => upgradeManager.dispose?.())
          .catch((error) => {
            log('warn', `upgrade dispose failed (${safeErrorCode(error)})`);
          });
        return Promise.all([bridgeDisposal, memoryRuntimeDisposal, lifecycleDisposal, installDisposal, upgradeDisposal]);
      },
      '@mebular/dsh-plugin: daemon lifecycle, agent status, and MCP bridge',
    );
  }
  const lifecycleStart = Promise.resolve().then(() => lifecycle.start?.());
  lifecycleStart.catch((error) => log('warn', `lifecycle start failed (${safeErrorCode(error)})`));
  void lifecycleStart;
  void bridge.start();
```

</details>

**依据 4 · 源码核查**：[packages/dsh-plugin/index.js:5727-5765](https://github.com/Windsander/Mebular/blob/5907bb0177d7f0d44f7f68104357ffc0a5ee9f3b/packages/dsh-plugin/index.js#L5727-L5765)

注入 Web 与 connection，缺有效 guard 不注册

<details>
<summary>查看原文（39行）</summary>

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
    if (typeof webServer.register === 'function') {
      webCtx.effect(
        () => webServer.register({
          kind: 'exact',
          path: EMBED_INFO_PATH,
          handler,
        }),
```

</details>

**依据 5 · 源码核查**：[packages/dsh-plugin/client.js:4-22](https://github.com/Windsander/Mebular/blob/5907bb0177d7f0d44f7f68104357ffc0a5ee9f3b/packages/dsh-plugin/client.js#L4-L22)

侧栏嵌入独立 daemon Console

<details>
<summary>查看原文（19行）</summary>

```text
// This is a hand-written DSH client bundle: no JSX, no build step, and exactly
// one module request (`react`). It contributes a sidebar icon and a root-scoped
// `main` panel. The panel does not reimplement Console; it embeds the shared
// Mebular Console served by the daemon at /console/?embed=dsh.
//
// Nothing here imports @mebular/*. State comes only from the host plugin's
// loopback-only GET /mebular/embed-info route.

window.__ModuleLoader__.load({
  id: '@mebular/dsh-plugin',
  factory: (require) => {
    const React = require('react');
    const h = React.createElement;

    const EMBED_INFO_PATH = '/mebular/embed-info';
    const RUNTIME_INSTALL_PATH = '/mebular/runtime/install';
    const RUNTIME_UPGRADE_PATH = '/mebular/runtime/upgrade';
    const README_URL = 'https://github.com/Windsander/Mebular#readme';
    const DEFAULT_CONSOLE_URL = 'http://127.0.0.1:7331/console';
```

</details>

**依据 6 · 源码核查**：[packages/dsh-plugin/index.js:5009-5021](https://github.com/Windsander/Mebular/blob/5907bb0177d7f0d44f7f68104357ffc0a5ee9f3b/packages/dsh-plugin/index.js#L5009-L5021)

以 MCP 地址构建配置

<details>
<summary>查看原文（13行）</summary>

```text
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
```

</details>

#### 缺口

- 无目标 DSH 与 daemon 实际联机
  **影响**：依赖边界内的可用率未知
  **进一步探讨**：使用自有测试实例分别核对 MCP 发现、Console 与管理可达性

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 后台规划与运行时管理有哪些边界？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

运行时管理路径继续先判本机，再交宿主守卫；缺守卫不注册 Web 路由。进程归属保留旧结论，只停止自身持有的子守护进程。新增会话后台规划在具有维护接口、LLM 及会话模型配置时，把长度受限的转录片段交给该会话模型，生成短期计划；不能只靠 daemon 是否本地推断规划请求也留在主机。模型服务与 daemon 的认证及数据留存都应单独核查。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-plugin/cordis.patch.yml:20-29](https://github.com/Windsander/Mebular/blob/5907bb0177d7f0d44f7f68104357ffc0a5ee9f3b/packages/dsh-plugin/cordis.patch.yml#L20-L29)

挂载子包、注入 llm，默认 attach

<details>
<summary>查看原文（10行）</summary>

```text
# An explicit daemonUrl is always attach-only.
# Set daemonUrl here only to pin one instance explicitly.
- insert:
    - id: mebular
      name: '@mebular/dsh-plugin'
      # host plan 需要 ctx.llm；Cordis 不会把未声明的服务注入 apply 上下文。
      inject: [llm]
      config:
        lifecycle: attach
        panel: true
```

</details>

**依据 2 · 源码核查**：[packages/dsh-plugin/index.js:5727-5765](https://github.com/Windsander/Mebular/blob/5907bb0177d7f0d44f7f68104357ffc0a5ee9f3b/packages/dsh-plugin/index.js#L5727-L5765)

注入 Web 与 connection，缺有效 guard 不注册

<details>
<summary>查看原文（39行）</summary>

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
    if (typeof webServer.register === 'function') {
      webCtx.effect(
        () => webServer.register({
          kind: 'exact',
          path: EMBED_INFO_PATH,
          handler,
        }),
```

</details>

**依据 3 · 源码核查**：[packages/dsh-plugin/index.js:4358-4373](https://github.com/Windsander/Mebular/blob/5907bb0177d7f0d44f7f68104357ffc0a5ee9f3b/packages/dsh-plugin/index.js#L4358-L4373)

只停止拥有的子守护进程

<details>
<summary>查看原文（16行）</summary>

```text
  /**
   * Stop only the supervise process this plugin owns, and only when it owns a
   * child daemon. A reused/service daemon is external and is never signalled by
   * the plugin; the shared `runtime upgrade` path updates/restarts its service.
   */
  async function stopOwnedChild() {
    if (!superviseOwned || superviseHandle === null || runtimeMode !== 'child') {
      return { stopped: true, stoppedOwned: false, runtimeMode };
    }
    const result = await stopSupervise();
    return {
      stopped: result?.stopped === true,
      stoppedOwned: true,
      runtimeMode,
      reason: result?.reason ?? null,
    };
```

</details>

**依据 4 · 源码核查**：[packages/dsh-plugin/memory-runtime.js:3038-3075](https://github.com/Windsander/Mebular/blob/5907bb0177d7f0d44f7f68104357ffc0a5ee9f3b/packages/dsh-plugin/memory-runtime.js#L3038-L3075)

规划依赖、跳过条件与取会话片段

<details>
<summary>查看原文（38行）</summary>

```text
  async function runHostPlan(agent, meta) {
    if (closing || disposed || isMemoryAgent(agent, config)) {
      stats.hostPlan.skipped += 1;
      return;
    }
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
    const transcript = transcriptFor(session, config.hostPlanMaxTranscriptChars);
    if (transcript.length === 0) {
      stats.hostPlan.skipped += 1;
      return;
    }
    const plannerPrompt = `${HOST_PLAN_PROMPT}\n\n<<<TRANSCRIPT\n${transcript}\nTRANSCRIPT>>>`;
```

</details>

**依据 5 · 源码核查**：[packages/dsh-plugin/memory-runtime.js:3101-3121](https://github.com/Windsander/Mebular/blob/5907bb0177d7f0d44f7f68104357ffc0a5ee9f3b/packages/dsh-plugin/memory-runtime.js#L3101-L3121)

提交有上限的当前会话模型请求

<details>
<summary>查看原文（21行）</summary>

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
          });
```

</details>

**依据 6 · 源码核查**：[packages/dsh-plugin/memory-runtime.js:3148-3173](https://github.com/Windsander/Mebular/blob/5907bb0177d7f0d44f7f68104357ffc0a5ee9f3b/packages/dsh-plugin/memory-runtime.js#L3148-L3173)

短期限会话计划与有限容量

<details>
<summary>查看原文（26行）</summary>

```text
          const plan = {
            schema: 1,
            planId: `hp_${randomUUID().replace(/-/g, '')}`,
            host: HOST_APP,
            hostInstanceId,
            agentId: config.agentId,
            threadId: sessionId,
            scope: 'session',
            basedOnTurnId: meta.turnId,
            cueFingerprint: meta.cueFingerprint.slice(0, 32),
            basisCandidateFingerprint: meta.candidateFingerprint.slice(0, 3),
            createdAt,
            expiresAt: createdAt + HOST_PLAN_TTL_MS,
            action: parsed.action,
            depth: parsed.depth,
            confidence: parsed.confidence,
            reasonCode: parsed.reasonCode,
            plannerKind: 'host-model',
            plannerVersion: 'dsh-plugin:0.3.5',
            policyVersion: 'host-plan:v1',
          };
          hostPlans.set(sessionId, plan);
          while (hostPlans.size > MAX_HOST_PLANS) {
            hostPlans.delete(hostPlans.keys().next().value);
          }
          stats.hostPlan.generated += 1;
```

</details>

**依据 7 · 源码核查**：[packages/dsh-plugin/index.js:3532-3563](https://github.com/Windsander/Mebular/blob/5907bb0177d7f0d44f7f68104357ffc0a5ee9f3b/packages/dsh-plugin/index.js#L3532-L3563)

宿主 guard 拒绝与异常策略

<details>
<summary>查看原文（32行）</summary>

```text
/**
 * Normalize DSH's native connection service into a route guard.
 *
 * `ctx.connection.requestRejection({ headers })` applies the Host/Origin fence
 * and the signed browser/API credential check before a route dispatches. It
 * returns 401, 403, or undefined. A broken service fails closed so a malformed
 * connection object can never open the loopback routes.
 *
 * @param {unknown} connection
 * @returns {((req: import('node:http').IncomingMessage) => 401 | 403 | undefined) | null}
 */
function createConnectionGuard(connection) {
  if (!isObject(connection) || typeof connection.requestRejection !== 'function') return null;
  return (req) => {
    try {
      const rejection = connection.requestRejection({ headers: isObject(req?.headers) ? req.headers : {} });
      return rejection === 401 || rejection === 403 ? rejection : undefined;
    } catch {
      return 403;
    }
  };
}

/**
 * Apply an optional guard after the loopback gate. Returns true when the
 * request was already refused, so the handler must not read state or dispatch.
 *
 * @param {((req: import('node:http').IncomingMessage) => 401 | 403 | undefined) | null} guard
 * @param {import('node:http').IncomingMessage} req
 * @param {import('node:http').ServerResponse} res
 * @returns {boolean}
 */
```

</details>

#### 缺口

- 未核目标模型与 daemon 的留存、同步或删除
  **影响**：宿主认证不足以说明远端数据处理
  **进一步探讨**：核对正常授权测试中的模型出站和启用模式

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 哪些人值得试，以何结果退出？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断

#### 完整回答

已有兼容 DSH Web、MCP 客户端和自有 Mebular 的管理员可先用无敏感测试节点观察工具发现和侧栏重连。相比手工接 MCP 和浏览器打开 Console，子包统一会话内入口并管理连接，但后台模型调用和持续数据维护增加审核成本。拒绝异常、意外出站或持久行为不符合环境边界时拆下挂载，核对由插件启动的进程和测试数据；复用的 daemon 按独立服务管理。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-plugin/cordis.patch.yml:20-29](https://github.com/Windsander/Mebular/blob/5907bb0177d7f0d44f7f68104357ffc0a5ee9f3b/packages/dsh-plugin/cordis.patch.yml#L20-L29)

挂载子包、注入 llm，默认 attach

<details>
<summary>查看原文（10行）</summary>

```text
# An explicit daemonUrl is always attach-only.
# Set daemonUrl here only to pin one instance explicitly.
- insert:
    - id: mebular
      name: '@mebular/dsh-plugin'
      # host plan 需要 ctx.llm；Cordis 不会把未声明的服务注入 apply 上下文。
      inject: [llm]
      config:
        lifecycle: attach
        panel: true
```

</details>

**依据 2 · 源码核查**：[packages/dsh-plugin/index.js:5692-5725](https://github.com/Windsander/Mebular/blob/5907bb0177d7f0d44f7f68104357ffc0a5ee9f3b/packages/dsh-plugin/index.js#L5692-L5725)

MCP 桥及生命周期启动和清理

<details>
<summary>查看原文（34行）</summary>

```text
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
          });
        const installDisposal = Promise.resolve()
          .then(() => installManager.dispose?.())
          .catch((error) => {
            log('warn', `install dispose failed (${safeErrorCode(error)})`);
          });
        const upgradeDisposal = Promise.resolve()
          .then(() => upgradeManager.dispose?.())
          .catch((error) => {
            log('warn', `upgrade dispose failed (${safeErrorCode(error)})`);
          });
        return Promise.all([bridgeDisposal, memoryRuntimeDisposal, lifecycleDisposal, installDisposal, upgradeDisposal]);
      },
      '@mebular/dsh-plugin: daemon lifecycle, agent status, and MCP bridge',
    );
  }
  const lifecycleStart = Promise.resolve().then(() => lifecycle.start?.());
  lifecycleStart.catch((error) => log('warn', `lifecycle start failed (${safeErrorCode(error)})`));
  void lifecycleStart;
  void bridge.start();
```

</details>

**依据 3 · 源码核查**：[packages/dsh-plugin/index.js:5727-5765](https://github.com/Windsander/Mebular/blob/5907bb0177d7f0d44f7f68104357ffc0a5ee9f3b/packages/dsh-plugin/index.js#L5727-L5765)

注入 Web 与 connection，缺有效 guard 不注册

<details>
<summary>查看原文（39行）</summary>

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
    if (typeof webServer.register === 'function') {
      webCtx.effect(
        () => webServer.register({
          kind: 'exact',
          path: EMBED_INFO_PATH,
          handler,
        }),
```

</details>

**依据 4 · 源码核查**：[packages/dsh-plugin/index.js:4358-4373](https://github.com/Windsander/Mebular/blob/5907bb0177d7f0d44f7f68104357ffc0a5ee9f3b/packages/dsh-plugin/index.js#L4358-L4373)

只停止拥有的子守护进程

<details>
<summary>查看原文（16行）</summary>

```text
  /**
   * Stop only the supervise process this plugin owns, and only when it owns a
   * child daemon. A reused/service daemon is external and is never signalled by
   * the plugin; the shared `runtime upgrade` path updates/restarts its service.
   */
  async function stopOwnedChild() {
    if (!superviseOwned || superviseHandle === null || runtimeMode !== 'child') {
      return { stopped: true, stoppedOwned: false, runtimeMode };
    }
    const result = await stopSupervise();
    return {
      stopped: result?.stopped === true,
      stoppedOwned: true,
      runtimeMode,
      reason: result?.reason ?? null,
    };
```

</details>

**依据 5 · 源码核查**：[packages/dsh-plugin/memory-runtime.js:3101-3121](https://github.com/Windsander/Mebular/blob/5907bb0177d7f0d44f7f68104357ffc0a5ee9f3b/packages/dsh-plugin/memory-runtime.js#L3101-L3121)

提交有上限的当前会话模型请求

<details>
<summary>查看原文（21行）</summary>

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
          });
```

</details>

#### 缺口

- 无恢复时延、模型费用和真实退出记录
  **影响**：不能判断长期维护成本
  **进一步探讨**：隔离配置比对单任务和本地退出状态

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 能否区分宿主请求身份与 daemon 身份？

**研究主题**：新假设与验证、采用判断、缺陷与关键质疑

#### 完整回答

宿主 connection 守卫保护插件管理入口。MCP 地址仍由 daemon 解析与连接逻辑生成，旧稿提出对预期 daemon 身份另做关联的假设继续保留。可在自有测试环境比较固定服务身份检查能否降低错误重连，并同时测授权恢复耗时。没有发现固定子包已用宿主 guard 来证明 daemon 身份。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-plugin/index.js:5727-5765](https://github.com/Windsander/Mebular/blob/5907bb0177d7f0d44f7f68104357ffc0a5ee9f3b/packages/dsh-plugin/index.js#L5727-L5765)

注入 Web 与 connection，缺有效 guard 不注册

<details>
<summary>查看原文（39行）</summary>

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
    if (typeof webServer.register === 'function') {
      webCtx.effect(
        () => webServer.register({
          kind: 'exact',
          path: EMBED_INFO_PATH,
          handler,
        }),
```

</details>

**依据 2 · 源码核查**：[packages/dsh-plugin/index.js:3532-3563](https://github.com/Windsander/Mebular/blob/5907bb0177d7f0d44f7f68104357ffc0a5ee9f3b/packages/dsh-plugin/index.js#L3532-L3563)

宿主 guard 拒绝与异常策略

<details>
<summary>查看原文（32行）</summary>

```text
/**
 * Normalize DSH's native connection service into a route guard.
 *
 * `ctx.connection.requestRejection({ headers })` applies the Host/Origin fence
 * and the signed browser/API credential check before a route dispatches. It
 * returns 401, 403, or undefined. A broken service fails closed so a malformed
 * connection object can never open the loopback routes.
 *
 * @param {unknown} connection
 * @returns {((req: import('node:http').IncomingMessage) => 401 | 403 | undefined) | null}
 */
function createConnectionGuard(connection) {
  if (!isObject(connection) || typeof connection.requestRejection !== 'function') return null;
  return (req) => {
    try {
      const rejection = connection.requestRejection({ headers: isObject(req?.headers) ? req.headers : {} });
      return rejection === 401 || rejection === 403 ? rejection : undefined;
    } catch {
      return 403;
    }
  };
}

/**
 * Apply an optional guard after the loopback gate. Returns true when the
 * request was already refused, so the handler must not read state or dispatch.
 *
 * @param {((req: import('node:http').IncomingMessage) => 401 | 403 | undefined) | null} guard
 * @param {import('node:http').IncomingMessage} req
 * @param {import('node:http').ServerResponse} res
 * @returns {boolean}
 */
```

</details>

**依据 3 · 源码核查**：[packages/dsh-plugin/index.js:5009-5021](https://github.com/Windsander/Mebular/blob/5907bb0177d7f0d44f7f68104357ffc0a5ee9f3b/packages/dsh-plugin/index.js#L5009-L5021)

以 MCP 地址构建配置

<details>
<summary>查看原文（13行）</summary>

```text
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
```

</details>

#### 缺口

- 无部署服务身份与错误重连实测
  **影响**：不能外推出站身份绑定
  **进一步探讨**：独立复核自有 daemon 的配置及授权恢复

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
