# Omnimux Workflow

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[291573a](https://github.com/omnimux-ai/omnimux-client/tree/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-workflow)

<!-- BEGIN META -->
[![GitHub ★ 177](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=177&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/omnimux-ai/omnimux-client) [![npm 30d 441](https://img.shields.io/static/v1?label=npm+30d&message=441&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/omnimux-workflow) [![最新发布 2026-11-16](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-16&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/omnimux-workflow)
<!-- END META -->

> **功能**：在 DeepSeek Harness 中编辑媒体工作流画布、执行节点并回写生成及剪辑结果。

> **亮点**：[Q01](#research-q01) 图、素材及执行入口可以从浏览器与 Agent 共用。[Q03](#research-q03) 剪辑成片可以作为独立回执和下游节点共同进入画布。

> **主要限制**：[Q02](#research-q02) 模拟执行、外部任务受理和成片交付不同。[Q03](#research-q03) 导出文件可以在画布回写失败时已存在，不能把同一张图的保存视为整个外部流程事务。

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
  - [Q01 · 会话 Agent 和浏览器怎样编辑同一张工作区画布？](#detail-section-11)
  - [Q02 · 执行如何从提交到上游结果？](#detail-section-12)
  - [Q03 · 剪辑和成片能否作为同一次画布变更回写？](#detail-section-13)
  - [Q04 · 哪些任务适合先试用，何时退出？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：经常重复制作媒体素材的 DSH 用户需要保留一张可编辑的工作流，跟踪外部生成任务并得到可用于后续节点的成片。

手工在文档列步骤、分别提交生成请求并在剪辑软件导出。插件在项目内复用节点、执行及成片引用，实际渲染依赖外部能力。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 图编辑 | 组织素材和执行顺序 | 工作区版本冲突需复核 |
| 工作流执行 | 按选定子图发起任务并追踪 | 区分模拟与可计费真实能力 |
| 成片回写 | 登记素材并连到图和后续节点 | 导出和画布提交分别核对 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH 及插件 Web 席位 | 画布必需 | 项目、图编辑与工具 | 相关入口不可见 |
| 工作区存储权限 | 保存必需 | 写入版本和素材引用 | 拒绝或冲突 |
| 确认的执行网关 | 实际生成必需 | 提交和取回模型输出 | 模拟或失败 |
| 剪辑工程与已生成文件 | 成片回写必需 | 添加素材与后续图 | 只能核对原始文件和回执 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 编辑 | 用合成素材在一次性画布创建少量节点 | 浏览器和工具可核同一工作区版本 |
| 跟踪 | 对照执行 ID 及网关实际状态 | 等待超时先查原任务 |
| 核回写 | 检查成片、图版本、导出回执 | 找不到回执或冲突时保留原始素材 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 宿主、素材与图存储 | 核对插件和能力目录 | 安装与学习耗时未知 |
| 持续 | 真实生成可能计费，视频占本地空间 | 维护版本、图与任务归属 | 模型费用和项目规模未知 |
| 恢复 | 保留项目及成片备份 | 对比实际执行、已保存图及导出 | 真实恢复耗时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 项目编辑 | UI 和工具复用工作区和版本 | 实际并行编辑体验 |
| 节点生成 | 执行网关和模拟分流、上游状态可追 | 真实成片质量和成本 |
| 成片引用 | 版本校验与独立回写回执 | 真实恢复及残留清理 |

> **思考**：[Q02](#research-q02) 模拟执行、外部任务受理和成片交付不同。[Q03](#research-q03) 导出文件可以在画布回写失败时已存在，不能把同一张图的保存视为整个外部流程事务。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 图、素材及执行入口可以从浏览器与 Agent 共用。[Q03](#research-q03) 剪辑成片可以作为独立回执和下游节点共同进入画布。

共享工作区版本和网关任务归属，API 声明宿主鉴权，回放和图提交的独立状态可追。图保存与外部生成、剪辑文件不是全链路事务。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 模拟执行、外部任务受理和成片交付不同。[Q03](#research-q03) 导出文件可以在画布回写失败时已存在，不能把同一张图的保存视为整个外部流程事务。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 仅在合成媒体及一次性项目中先核图保存、网关模式与成片回写，不能确认退出条件时回手工流程。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查固定源码。未验证目标宿主、模型、剪辑产物、权限与实际效果。

- 已检查：作者 README、包清单、源码路径 plugins/plugins/omnimux-workflow/package.json、plugins/plugins/omnimux-workflow/README.md、plugins/plugins/omnimux-workflow/cordis.patch.yml、plugins/plugins/omnimux-workflow/src/index.ts、plugins/plugins/omnimux-workflow/src/client/index.js、plugins/plugins/omnimux-workflow/src/workflow/index.ts、plugins/plugins/omnimux-workflow/src/workflow/routes/canvasRoutes.ts、plugins/plugins/omnimux-workflow/src/workflow/workspace/WorkspaceStore.ts、plugins/plugins/omnimux-workflow/src/canvas/bridge/useWorkspacePersistence.ts、plugins/plugins/omnimux-workflow/src/workflow/agent/agentReadTools.ts、plugins/plugins/omnimux-workflow/src/workflow/seam/gatewaySelection.ts、plugins/plugins/omnimux-workflow/src/workflow/execution/materialGatewayExecutor.ts、plugins/plugins/omnimux-workflow/src/workflow/clip/workflowClip.ts 及固定范围 inventory；组件：plugins/plugins/omnimux-workflow。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：首次独立源码研究，固定工作流子包中媒体图编辑、执行、资产与导出路径。没有逐一验收所有模型、编辑器或非媒体节点。
- 下一步：静态核查。未安装、启动、运行测试、外部生成或导出。实际宿主认证和素材隐私仍需独立确认。

**分析版本**

- **仓库**：[omnimux-ai/omnimux-client](https://github.com/omnimux-ai/omnimux-client)
- **版本号**：1.0.0-rc.3（[固定提交 291573a](https://github.com/omnimux-ai/omnimux-client/tree/291573a172873940e699ef81eb0438446f51d154)）
- **版本日期**：2026-12-09（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 同屏并列画布版本、上游任务与成片回执可能降低误认为已完成和重复提交，需用故障和冲突样本对照。

静态核查。未安装、启动、运行测试、外部生成或导出。实际宿主认证和素材隐私仍需独立确认。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 7 | 875 | — | — | 10416 |
| .mjs | source | 16 | 2148 | 1752 | 255 | — |
| .tsx | source | 121 | 30793 | 27046 | 1786 | — |
| .ts | source | 418 | 84758 | 70099 | 8534 | — |
| .mjs | test | 535 | 114588 | 100704 | 6001 | — |
| .mjs | example | 1 | 58 | 53 | 4 | — |
| .js | source | 25 | 9306 | 7785 | 1094 | — |
| .jsx | source | 13 | 6044 | 5422 | 369 | — |
| .js | test | 3 | 204 | 185 | 2 | — |

</details>

**活跃度**

[![Issue 未关闭 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=3&color=737b86&logo=github)](https://github.com/omnimux-ai/omnimux-client/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 292](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=292&color=737b86&logo=github)](https://github.com/omnimux-ai/omnimux-client/issues?q=is%3Aissue+created%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z) [![近30天关闭 289](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=289&color=737b86&logo=github)](https://github.com/omnimux-ai/omnimux-client/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z)



统计日期：2026-12-09。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：媒体工作流从图编辑、上游任务到画布成片各自需要哪些实际可核对的条件？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 会话 Agent 和浏览器怎样编辑同一张工作区画布？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、工程质量与复用

#### 完整回答

适合在 DSH 中反复管理图像、文本和视频素材的项目维护者。浏览器把画布、项目库与项目标签装到宿主，Agent 工具在同一进程访问共享工作区存储、资产和执行管理器。HTTP 入口声明使用宿主认证，工具入口由宿主工具权限控制。与手工在文档里列生成步骤再向各工具提交相比，节点结构和执行入口能留在同一个项目中。

浏览器保存携带上次版本，宿主比较快照后创建下一版并以临时文件改名写入。冲突时客户端只进行有界的重读与重试，可能采用新版本或要求用户重新确认变化。即使局部回写能重放，也不能当作不同客户端同时编辑的无损合并，更不能证明跨进程事务。入口默认可从宿主会话视图解析工作区，若要确认没有改错项目，应独立核对实际画布 ID 及回读内容。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/plugins/omnimux-workflow/src/client/index.js:183-199](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-workflow/src/client/index.js#L183-L199)

项目与画布页面实际接入宿主侧栏服务。

<details>
<summary>查看原文（17行）</summary>

```text
      const sidebar = inner.betterSidebar ?? inner.get?.('betterSidebar')
      canvasPresence = createCanvasPresence({
        sessions: ctx.sessions,
        workspaces: ctx.workspaces,
        getSidebarRight,
        getSessionNavigation,
        betterSidebar: sidebar,
        layout: ctx.layout,
        t,
      })
      inner.effect(() => () => canvasPresence?.dispose(), 'omnimux-workflow: canvas presence')
      bindWorkbench({ betterSidebar: sidebar, layout: ctx.layout, sessions: ctx.sessions })
      inner.effect(() => bindBetterSidebar(sidebar), 'omnimux-workflow: sidebar binding')
      inner.effect(() => registerWorkflowLibraryTab(sidebar), 'omnimux-workflow: library tab')
      inner.effect(() => registerCanvas(sidebar), 'omnimux-workflow: canvas tab')
      inner.effect(() => registerAppTab(sidebar), 'omnimux-workflow: app tab')
    })
```

</details>

**依据 2 · 源码核查**：[plugins/plugins/omnimux-workflow/src/workflow/index.ts:128-165](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-workflow/src/workflow/index.ts#L128-L165)

工作区、资产与执行管理器的合流。

<details>
<summary>查看原文（38行）</summary>

```text
  const store = createWorkspaceStore({
    workspacesDir: paths.workspacesDir,
    resolveProjectRoot,
  });
  const generationPreferences = createGenerationPreferencesStore(join(paths.root, 'generation-preferences.json'));
  const templates = new TemplateStore({ templatesDir });
  const gateway =
    opts.gateway
    ?? assembleGateway({
      getSeam: (name: string) => ctx.get?.(name),
      ...(opts.gatewayMode !== undefined ? { mode: opts.gatewayMode } : {}),
      ...(opts.seamConcurrency !== undefined ? { seamConcurrency: opts.seamConcurrency } : {}),
      env: opts.env ?? process.env,
    }).gateway;
  const libraryHttp = createLibraryServiceClient(() => ctx.get?.('assetLibrary'));
  const assetsStore = createProjectAssetsStore({
    workspacesDir: paths.workspacesDir,
    resolveProjectRoot: resolveAssetsRoot,
    fetchLibraryDetail: libraryHttp.fetchLibraryDetail,
    promoteToLibrary: libraryHttp.promoteToLibrary,
  });
  const directorSessionFactory = createDirectorSessionFactory({ stateDir: join(paths.root, 'director-auth') });
  const directorHost = createDirectorHost({ store });
  const directorOperations = createDirectorOperations({ host: directorHost, store, assetsStore });
  const executionManager = createExecutionManager({
    executionsDir: paths.executionsDir,
    resolveProjectFile: (workspaceId, relativePath) => assetsStore.resolveProjectFile(workspaceId, relativePath),
    gateway,
    workspaceStore: store,
    getSeam: (name) => ctx.get?.(name),
    getTool: (name) => (ctx as any).tools?.get?.(name) ?? (typeof ctx.get === 'function' ? (ctx.get('tools') as any)?.get?.(name) : undefined),
    mediaDir: paths.mediaDir,
    persistGenerated: (input) => persistGeneratedArtifact({
      ...input,
      resolveProjectRoot: resolveAssetsRoot,
      registerGenerated: (workspaceId, payload) => assetsStore.registerGenerated(workspaceId, payload),
    }),
  });
```

</details>

**依据 3 · 源码核查**：[plugins/plugins/omnimux-workflow/src/workflow/index.ts:321-342](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-workflow/src/workflow/index.ts#L321-L342)

同一存储与执行管理器供 Agent 调用。

<details>
<summary>查看原文（22行）</summary>

```text
      disposers.push(
        registerWorkflowAgentSeats(ctx, {
          store,
          directorHost,
          directorOperations,
          projectStore,
          assetsStore,
          fetchLibraryDetail: libraryHttp.fetchLibraryDetail,
          resolveSessionWorkspaceDir: readSessionWorkspaceDir,
          resolveProjectFile: (workspaceId, relativePath) => assetsStore.resolveProjectFile(workspaceId, relativePath),
          executionManager,
          mediaDir: paths.mediaDir,
          resolveAssetsRoot,
          // Issue #2104：会话所属工作区目录里的画布必须能被项目页看到。
          // 目录从宿主 `agents` 服务反查（会话 header.cwd）；服务不可用时降级为 null。
          bindWorkspaceProject: createWorkspaceProjectBinder({
            projectStore,
            libraryRoot,
            resolveWorkspaceDir: readSessionWorkspaceDir,
          }),
          getCatalog,
          getExecutionCatalog: () => gateway.capabilities(),
```

</details>

**依据 4 · 源码核查**：[plugins/plugins/omnimux-workflow/src/workflow/routes/canvasRoutes.ts:535-538](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-workflow/src/workflow/routes/canvasRoutes.ts#L535-L538)

工作区 HTTP 入口声明宿主认证。

```text
  const disposers = [
    webServer.register({ kind: 'prefix', path: WORKFLOW_ROUTE_PREFIX, auth: 'required', handler: makeHandler() }),
    webServer.register({ kind: 'prefix', path: LEGACY_WORKFLOW_ROUTE_PREFIX, auth: 'required', handler: makeHandler() }),
  ];
```

**依据 5 · 源码核查**：[plugins/plugins/omnimux-workflow/src/workflow/workspace/WorkspaceStore.ts:71-76](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-workflow/src/workflow/workspace/WorkspaceStore.ts#L71-L76)

临时文件写完整后再替换 JSON。

```text
function atomicWriteJson(filePath: string, value: unknown): void {
  mkdirSync(join(filePath, '..'), { recursive: true });
  const tmp = `${filePath}.tmp-${randomUUID()}`;
  writeFileSync(tmp, `${JSON.stringify(value, null, 2)}\n`, { encoding: 'utf8', flag: 'wx' });
  renameSync(tmp, filePath);
}
```

**依据 6 · 源码核查**：[plugins/plugins/omnimux-workflow/src/workflow/workspace/WorkspaceStore.ts:237-259](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-workflow/src/workflow/workspace/WorkspaceStore.ts#L237-L259)

保存校验基准版本、序列递增。

<details>
<summary>查看原文（23行）</summary>

```text
    save(id: string, payload: SaveCanvasWorkspacePayload): WorkspaceSaveResult {
      const current = requireSnapshot(id);
      if (
        typeof payload.expectedVersion === 'number' &&
        payload.expectedVersion !== current.version
      ) {
        throw new WorkflowStoreError(
          'version_conflict',
          `workspace ${id} moved on: expected ${String(payload.expectedVersion)}, current ${String(current.version)}`,
          { current: current.version },
        );
      }

      const now = new Date().toISOString();
      const next: CanvasWorkspaceSnapshot = {
        schemaVersion: SNAPSHOT_SCHEMA_VERSION,
        id: current.id,
        name: payload.name !== undefined && payload.name.trim() ? payload.name : current.name,
        version: current.version + 1,
        nodes: payload.nodes ?? current.nodes,
        edges: payload.edges ?? current.edges,
        settings: {
          maxParallel: payload.settings?.maxParallel ?? current.settings.maxParallel,
```

</details>

**依据 7 · 源码核查**：[plugins/plugins/omnimux-workflow/src/canvas/bridge/useWorkspacePersistence.ts:431-468](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-workflow/src/canvas/bridge/useWorkspacePersistence.ts#L431-L468)

有界冲突恢复和需用户确认的退路。

<details>
<summary>查看原文（38行）</summary>

```text
        if (result.status === 409) {
          // One automatic retry. Further contention leaves the conflict
          // controls available, and Keep local starts from a fresh GET.
          const observedVersion = result.body.current;
          if (keepLocal) return conflict(observedVersion);
          const remote = await readLatest();
          if (!remote || remote.version <= saved.version || remote.version < (observedVersion ?? 0)) {
            return conflict(observedVersion);
          }
          if (isCurrentScope(scope)) {
            const latest = resolveRemoteAdvance(remote);
            if (latest === 'adopt') return { error: '画布版本冲突，请确认最新内容后重新生成' };
            if (latest === 'reload') return { error: '画布已被其它会话更新，已载入最新内容，请重新发起生成' };
            if (typeof latest !== 'object') return conflict();
            reconcile(latest);
            cause = inferPersistCause(graph.nodes.length);
          } else {
            const base = saved.graph;
            const plan = planClipWriteRebase(base, remote, ws.id);
            if (!plan) return conflict();
            if (mode !== 'flush') {
              // The failed autosave no longer owns a live graph. Pass the Host
              // advance to the separately captured close flush in this queue.
              reconcile({ graph, saved: confirmedSnapshot(remote), clipWrite: { base, remote } });
              return switched();
            }
            const rebased = plan.apply(decision.snapshot);
            if (!rebased) return conflict();
            reconcile({ graph: rebased, saved: confirmedSnapshot(remote), clipWrite: { base, remote } });
          }
          const retry = decide(graph, cause);
          if (!retry.snapshot) {
            return retry.reason === 'unchanged'
              ? skipped('画布已同步剪辑更新，请确认后重新生成') : conflict();
          }
          if (isCurrentScope(scope)) setStatus('saving');
          result = await put(retry.snapshot);
          if (result.status === 409) return conflict(result.body.current);
```

</details>

#### 缺口

- 无真实 DSH 中浏览器和工具同步改图的实验
  **影响**：无法保证并发时不需要用户取舍
  **进一步探讨**：在一次性工作区交替由 UI 和 Agent 写入并回读版本及节点

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 执行如何从提交到上游结果？

**研究主题**：功能与机制、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

Agent 入口在全图、指定节点及上游闭包、只执行指定节点并复用已有输入之间选择。它先解析目标工作区和子图，拒绝非法或空图。用已有执行 ID 查询时走独立分支，执行范围参数不能再同时指定，等待超时后应查原 ID。执行器不直接内置模型 API，而由宿主网关解析实际运行服务；自动模式可能从模拟升级到真实服务，已有任务的归属仍需按创建时记录区分。模拟输出不能证明真实模型、权限、费用、队列或交付均可用。

生成提交后先记录上游任务 ID 和后端归属，即使随后取消也保留可对账线索。等待结果后还需保存成品并生成画布可见引用。临时网络故障或认证中断与上游明确终止相区别，前者可留引用供恢复。版本冲突、真实服务接纳却未完成、以及结果尚未归档是不同状态，不能以工具返回执行 ID 认定拿到成品，也不能从本地取消认定费用已取消。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/plugins/omnimux-workflow/src/workflow/agent/agentReadTools.ts:176-195](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-workflow/src/workflow/agent/agentReadTools.ts#L176-L195)

查询已存在执行与创建新执行完全分流。

<details>
<summary>查看原文（20行）</summary>

```text
    async execute(args) {
      const workspaceId = readString(args, 'workspace_id');
      const workspaceName = readString(args, 'workspace_name');
      const existingId = readString(args, 'execution_id');
      if (args.execution_id !== undefined && (!existingId || !/^[A-Za-z0-9_-]{1,128}$/.test(existingId))) {
        return errorBody('invalid-args', 'execution_id must be a valid execution identifier');
      }
      if (existingId) {
        if (args.mode !== undefined || args.node_ids !== undefined || args.max_parallel !== undefined) {
          return errorBody('invalid-args', 'execution_id cannot be combined with mode, node_ids, or max_parallel');
        }
        const snapshot = executionManager.getSnapshot(existingId);
        if (!snapshot || (workspaceId && snapshot.workspaceId !== workspaceId)) {
          return errorBody('execution-not-found', `execution ${existingId} not found in this workspace`);
        }
        return withWorkspace(store, snapshot.workspaceId, async (workspace) =>
          workspaceName && workspace.name !== workspaceName
            ? errorBody('execution-not-found', `execution ${existingId} not found in this workspace`)
            : report(existingId, workspace, args));
      }
```

</details>

**依据 2 · 源码核查**：[plugins/plugins/omnimux-workflow/src/workflow/agent/agentReadTools.ts:203-233](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-workflow/src/workflow/agent/agentReadTools.ts#L203-L233)

解析工作区和不同运行范围，拒绝无效子图。

<details>
<summary>查看原文（31行）</summary>

```text
      const resolved = resolveWorkspace(store, workspaceId, workspaceName, { getActiveView });
      if ('error' in resolved) return resolved;
      const workspace = resolved.snapshot;

      let mode: 'full' | 'subset' | 'single';
      try {
        mode = toExecutionMode(args.mode);
      } catch (error) {
        return errorBody(
          'invalid-args',
          error instanceof Error ? error.message : String(error),
        );
      }

      const nodeIds = normalizeNodeIds(args.node_ids);
      let selected;
      try {
        selected = resolveExecutionSubgraph({
          nodes: workspace.nodes,
          edges: workspace.edges,
          executionMode: mode,
          nodeIds,
        });
      } catch (error) {
        return errorBody(
          'invalid-subgraph',
          error instanceof Error ? error.message : String(error),
        );
      }
      if (selected.nodes.length === 0) {
        return errorBody('empty-graph', `workspace ${workspace.id} has no nodes to execute`);
```

</details>

**依据 3 · 源码核查**：[plugins/plugins/omnimux-workflow/src/workflow/seam/gatewaySelection.ts:122-155](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-workflow/src/workflow/seam/gatewaySelection.ts#L122-L155)

自动模式根据宿主能力从模拟切换。

<details>
<summary>查看原文（34行）</summary>

```text
 * Auto mode backend: delegates to the omnimux seam client once the hub is
 * reachable, with per-task routing so a task submitted through the mock is
 * still awaited through the mock.
 */
export function createAutoSwitchGateway(opts: AutoSwitchGatewayOptions): AutoSwitchGateway {
  const mock = opts.mockGateway ?? createMockGateway();
  const omnimux =
    opts.omnimuxGateway
    ?? createOmnimuxSeamClient({ getSeam: opts.getSeam, env: opts.env });

  let mode: 'mock' | 'omnimux' = (() => {
    const seams = probeSeams(opts.getSeam);
    return seams.video || seams.image || seams.audio || seams.text ? 'omnimux' : 'mock';
  })();

  /** task/submit ownership: a submitted task is awaited by its own backend. */
  const taskOwners = new Map<string, 'mock' | 'omnimux'>();

  /** One-way upgrade (mock → omnimux) when the hub seam appears late. */
  const pick = (): 'mock' | 'omnimux' => {
    if (mode === 'mock') {
      const seams = probeSeams(opts.getSeam);
      if (seams.video || seams.image || seams.audio || seams.text) {
        mode = 'omnimux';
        logger.info('execution hub seams detected after mount; upgrading gateway', {
          seams,
        });
      }
    }
    return mode;
  };

  /** Resolve the active backend gateway object from the current mode. */
  const backendOf = (): GenerationGateway => (pick() === 'mock' ? mock : omnimux);
```

</details>

**依据 4 · 源码核查**：[plugins/plugins/omnimux-workflow/src/workflow/seam/gatewaySelection.ts:251-284](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-workflow/src/workflow/seam/gatewaySelection.ts#L251-L284)

明确 real、mock 与自动选择。

<details>
<summary>查看原文（34行）</summary>

```text
  if (mode === 'mock') {
    logger.info('gateway mode: mock (explicit override; local catalog when available)');
    return { gateway: createCatalogAwareMockGateway(opts.getSeam, opts.env), mode, backend: 'mock' };
  }

  const omnimux = createOmnimuxSeamClient({
    getSeam: opts.getSeam,
    env: opts.env,
    ...(opts.seamConcurrency !== undefined ? { maxConcurrency: opts.seamConcurrency } : {}),
  });

  if (mode === 'omnimux') {
    logger.info('gateway mode: omnimux (explicit override; missing seams will fail visibly)');
    return { gateway: omnimux, mode, backend: 'omnimux' };
  }

  const seams = probeSeams(opts.getSeam);
  const backend: 'mock' | 'omnimux' = seams.video || seams.image || seams.audio || seams.text
    ? 'omnimux'
    : 'mock';
  logger.info('gateway mode: auto', { seams, backend });
  if (backend === 'mock') {
    // Auto wrapper keeps the upgrade path (hub mounted later in the session).
    return {
      gateway: createAutoSwitchGateway({
        getSeam: opts.getSeam,
        omnimuxGateway: omnimux,
        env: opts.env,
      }),
      mode,
      backend,
    };
  }
  return { gateway: omnimux, mode, backend };
```

</details>

**依据 5 · 源码核查**：[plugins/plugins/omnimux-workflow/src/workflow/execution/materialGatewayExecutor.ts:481-518](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-workflow/src/workflow/execution/materialGatewayExecutor.ts#L481-L518)

保存上游任务标识，等待后才生成可返回的产物。

<details>
<summary>查看原文（38行）</summary>

```text
      let submitted: Awaited<ReturnType<typeof submission.submit>>['task'];
      let submittedModel: string | undefined;
      let omittedNodePrompt: boolean | undefined;
      try {
        ({ task: submitted, model: submittedModel, omittedNodePrompt } = await submission.submit(request));
      } catch (error) {
        enrichAndRethrow(error, {
          catalog,
          modelId: request.model ?? modelId,
          groupId: request.allowedGroups?.[0],
          routing: params?.routing,
          operationId: request.operation,
        });
        throw error;
      }
      // Record the receipt immediately, even if local abort raced submission.
      // Recovery or a manual retry can still use the accepted upstream task.
      if (submitted.mode === 'submitted') {
        ctx.recordUpstreamTask?.({
          taskId: submitted.taskId,
          capability,
          submittedAt: Date.now(),
          ...(submitted.taskRef ? { taskRef: submitted.taskRef } : {}),
          ...(omittedNodePrompt ? { omittedNodePrompt } : {}),
          // #1386: persist which backend owns the task alongside its id, so the
          // recovery in a later process routes the reconcile back to that same
          // backend instead of assuming the hub.
          ...(submitted.owner ? { owner: submitted.owner } : {}),
        });
      }
      try {
        ctx.signal?.throwIfAborted();
        ctx.reportProgress?.(10, '已提交生成任务');
        ctx.reportProgress?.(40, '生成中…');
        const settled = await gateway.awaitTask(submitted.taskId, dest, ctx.signal);
        const output = await finalizeMedia(settled, { prompt, modelId: submittedModel });
        ctx.clearUpstreamTask?.('completed');
        return output;
```

</details>

**依据 6 · 源码核查**：[plugins/plugins/omnimux-workflow/src/workflow/execution/materialGatewayExecutor.ts:519-526](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-workflow/src/workflow/execution/materialGatewayExecutor.ts#L519-L526)

终态与临时故障对任务引用的区别。

```text
      } catch (error) {
        // 区分终态失败与瞬态/可恢复受阻：
        // 仅在上游明确终态失败、超时或不可恢复响应时清除引用；
        // 瞬态网络错误、401/403 鉴权中断保留 upstreamTask，供用户点击恢复继续收取！
        if (!ctx.signal?.aborted && isUpstreamTerminalError(error)) {
          ctx.clearUpstreamTask?.();
        }
        enrichAndRethrow(error, {
```

#### 缺口

- 未执行模型或中断真实服务
  **影响**：不能量化排队、费用或恢复成功比例
  **进一步探讨**：先用非付费的合成素材对照模拟，然后再由获授权环境核实真实回执

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 剪辑和成片能否作为同一次画布变更回写？

**研究主题**：工程质量与复用、贡献与相对优势、缺陷与关键质疑

#### 完整回答

剪辑成片生成和画布提交有独立回执。提交先校验工作区、来源节点和工程绑定，再按导出任务 ID 搜历史。相同 ID 和同一内容沿用旧回执，同 ID 内容不同拒绝，晚到的旧世代或旧工程版本可返回已被取代。项目可正确解析且视频文件存在时先登记本地成片，再规划向画布加下游节点、连线、成片引用和新回执。

节点、连线及回执使用当次工作区版本一次写入；冲突重新读取再尝试。成片文件可能早于画布保存就已生成，工作区被重命名或图计划拒绝可留下有文件但未回写的状态。应核对画布回执、最新图、实际成片路径和所有权，不能只看剪辑窗口的导出进度。分层回执使剪辑可以继续供后续节点使用，也意味着要单独关注导出后的孤立产物和素材整理。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/plugins/omnimux-workflow/src/workflow/clip/workflowClip.ts:499-526](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-workflow/src/workflow/clip/workflowClip.ts#L499-L526)

绑定检查、任务去重、版本判断与旧结果拒绝。

<details>
<summary>查看原文（28行）</summary>

```text
    commitExport(input: CommitExportInput) {
      assertBinding(input);
      const { workspaceId, output, projectRevision, revisionEpoch, exportGeneration } = input;
      const { jobId, generation, fingerprint } = exportIdentity(input);
      return retryWorkspaceVersionConflict(() => {
        const snapshot = store.get(workspaceId);
        const source = boundNode(snapshot, input);
        const receipts = Array.isArray(source.data.clipExportReceipts)
          ? source.data.clipExportReceipts as StoredExportReceipt[] : [];
        const prior = receipts.find((receipt) => receipt.exportJobId === jobId);
        if (prior) {
          if (prior.fingerprint !== fingerprint) {
            throw new WorkflowStoreError('clip-export-job-mismatch', 'The export job already identifies a different result.');
          }
          if (prior.artifact && resolveProjectRoot) {
            const bound = resolveProjectRoot(workspaceId);
            const artifactPath = bound ? join(resolveProjectPaths(bound.path).projectRoot, prior.artifact.relativePath) : undefined;
            return committed(prior.workspaceVersion, { ...prior.artifact, ...(artifactPath ? { artifactPath } : {}) });
          }
          return committed(prior.workspaceVersion, prior.artifact);
        }
        if (receipts.some((receipt) => {
          const savedGeneration = exportGenerationOf(receipt);
          return savedGeneration > generation || (savedGeneration === generation
            && (receipt.exportJobId > jobId || receipt.projectRevision > projectRevision));
        })) {
          return { status: 'superseded' as const, canvasCommitted: false as const };
        }
```

</details>

**依据 2 · 源码核查**：[plugins/plugins/omnimux-workflow/src/workflow/clip/workflowClip.ts:527-537](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-workflow/src/workflow/clip/workflowClip.ts#L527-L537)

项目上先物化实际成品。

<details>
<summary>查看原文（11行）</summary>

```text
        let materialized: (ClipExportArtifactMeta & { artifactPath: string; sha256: string }) | undefined;
        if (assetsStore && resolveProjectRoot && existsSync(output.videoPath)) {
          const bound = resolveProjectRoot(workspaceId);
          if (bound) {
            materialized = materializeClipExportArtifact({
              workspaceId,
              projectRoot: bound.path,
              sourceNodeId: source.id,
              sourceLabel: titleOf(source),
              projectId: input.projectId,
              exportJobId: jobId,
```

</details>

**依据 3 · 源码核查**：[plugins/plugins/omnimux-workflow/src/workflow/clip/workflowClip.ts:576-607](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-workflow/src/workflow/clip/workflowClip.ts#L576-L607)

同一画布提交保存成片引用、节点、连线及回执，图拒绝与保存冲突区分。

<details>
<summary>查看原文（32行）</summary>

```text
        const receipt: StoredExportReceipt = {
          exportJobId: jobId, fingerprint, projectRevision, workspaceVersion: snapshot.version + 1,
          ...(revisionEpoch !== undefined ? { revisionEpoch } : {}),
          ...(exportGeneration !== undefined ? { exportGeneration } : {}),
          ...(artifactMeta ? { artifact: artifactMeta } : {}),
        };
        const graph = planCanvasInputMutation(snapshot, {
          addNodes: downstream?.addNodes.map(({ data: { realPath: _realPath, ...data }, ...node }) => ({
            ...node, selected: false, data: { ...data, nodeKind: 'import' },
          })),
          addEdges: downstream?.addEdges,
          removeEdgeIds: downstream?.removeEdgeIds,
          nodePatches: [{ nodeId: source.id, data: {
            status: 'completed',
            renderProgress: undefined,
            errorMessage: undefined,
            outputVideoUrl: materialized ? materialized.mediaUrl : clipExportMediaUrl(output.videoPath, fallbackRevision),
            ...(materialized ? { outputMediaHandle: materialized.mediaHandle } : {}),
            outputRevision: fallbackRevision,
            outputDurationMs: output.durationMs,
            outputWidth: output.width,
            outputHeight: output.height,
            thumbnailUrl: undefined,
            outputThumbnailUrl: undefined,
            clipExportReceipts: [...receipts, receipt],
          } }, ...(downstream?.nodePatches ?? [])],
        });
        if (graph.status !== 'allowed') {
          throw new WorkflowStoreError('mutation-rejected', `Clip export cannot be linked: ${graph.reasonCode}.`);
        }
        const saved = store.save(workspaceId, { expectedVersion: snapshot.version, nodes: graph.nodes, edges: graph.edges });
        return committed(saved.snapshot.version, materialized);
```

</details>

#### 缺口

- 未用两个编辑源并行导出和实际清理孤立产物
  **影响**：不能证明重复导出或恢复无磁盘残留
  **进一步探讨**：在一次性项目复查同 ID 重放、晚到导出和版本冲突的文件与画布状态

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 哪些任务适合先试用，何时退出？

**研究主题**：场景与需求、效果与总成本、新假设与验证、采用判断

#### 完整回答

适合已有相容 OmniMux 和 DSH、需要把固定媒体准备工作反复执行的创作者。先在一次性项目用两三个合成节点做图编辑，确认浏览器与 DSH 工具看到同一工作区和版本。模拟验证只用来核对编辑和执行回执，不能代替真实模型效果；明确接入后再核对网关账号、素材范围、上游任务及最终成片。出现图版本冲突、执行 ID 无法对账或导出没有画布回执时，停止新提交，通过原执行与项目副本核实。退出可以保留原始文件和独立剪辑工程，恢复到人工提交和导出。

可以比较显式并列的已保存版本、上游任务状态和画布成片回执是否帮助用户识别部分完成。用同一合成任务在模拟、临时断开和编辑冲突下对照原展示与状态并列版本，记录误判、重复提交及人工确认时间。如果识别并不更准或检查成本抵消收益，则不支持增加状态界面。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/plugins/omnimux-workflow/src/workflow/index.ts:134-164](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-workflow/src/workflow/index.ts#L134-L164)

实际网关、工作区和产物存储分属不同职责。

<details>
<summary>查看原文（31行）</summary>

```text
  const gateway =
    opts.gateway
    ?? assembleGateway({
      getSeam: (name: string) => ctx.get?.(name),
      ...(opts.gatewayMode !== undefined ? { mode: opts.gatewayMode } : {}),
      ...(opts.seamConcurrency !== undefined ? { seamConcurrency: opts.seamConcurrency } : {}),
      env: opts.env ?? process.env,
    }).gateway;
  const libraryHttp = createLibraryServiceClient(() => ctx.get?.('assetLibrary'));
  const assetsStore = createProjectAssetsStore({
    workspacesDir: paths.workspacesDir,
    resolveProjectRoot: resolveAssetsRoot,
    fetchLibraryDetail: libraryHttp.fetchLibraryDetail,
    promoteToLibrary: libraryHttp.promoteToLibrary,
  });
  const directorSessionFactory = createDirectorSessionFactory({ stateDir: join(paths.root, 'director-auth') });
  const directorHost = createDirectorHost({ store });
  const directorOperations = createDirectorOperations({ host: directorHost, store, assetsStore });
  const executionManager = createExecutionManager({
    executionsDir: paths.executionsDir,
    resolveProjectFile: (workspaceId, relativePath) => assetsStore.resolveProjectFile(workspaceId, relativePath),
    gateway,
    workspaceStore: store,
    getSeam: (name) => ctx.get?.(name),
    getTool: (name) => (ctx as any).tools?.get?.(name) ?? (typeof ctx.get === 'function' ? (ctx.get('tools') as any)?.get?.(name) : undefined),
    mediaDir: paths.mediaDir,
    persistGenerated: (input) => persistGeneratedArtifact({
      ...input,
      resolveProjectRoot: resolveAssetsRoot,
      registerGenerated: (workspaceId, payload) => assetsStore.registerGenerated(workspaceId, payload),
    }),
```

</details>

**依据 2 · 源码核查**：[plugins/plugins/omnimux-workflow/src/workflow/agent/agentReadTools.ts:176-195](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-workflow/src/workflow/agent/agentReadTools.ts#L176-L195)

可以按已有执行 ID 检查而不重新提交。

<details>
<summary>查看原文（20行）</summary>

```text
    async execute(args) {
      const workspaceId = readString(args, 'workspace_id');
      const workspaceName = readString(args, 'workspace_name');
      const existingId = readString(args, 'execution_id');
      if (args.execution_id !== undefined && (!existingId || !/^[A-Za-z0-9_-]{1,128}$/.test(existingId))) {
        return errorBody('invalid-args', 'execution_id must be a valid execution identifier');
      }
      if (existingId) {
        if (args.mode !== undefined || args.node_ids !== undefined || args.max_parallel !== undefined) {
          return errorBody('invalid-args', 'execution_id cannot be combined with mode, node_ids, or max_parallel');
        }
        const snapshot = executionManager.getSnapshot(existingId);
        if (!snapshot || (workspaceId && snapshot.workspaceId !== workspaceId)) {
          return errorBody('execution-not-found', `execution ${existingId} not found in this workspace`);
        }
        return withWorkspace(store, snapshot.workspaceId, async (workspace) =>
          workspaceName && workspace.name !== workspaceName
            ? errorBody('execution-not-found', `execution ${existingId} not found in this workspace`)
            : report(existingId, workspace, args));
      }
```

</details>

**依据 3 · 源码核查**：[plugins/plugins/omnimux-workflow/src/workflow/clip/workflowClip.ts:576-607](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-workflow/src/workflow/clip/workflowClip.ts#L576-L607)

成片交付需要画布提交的独立记录。

<details>
<summary>查看原文（32行）</summary>

```text
        const receipt: StoredExportReceipt = {
          exportJobId: jobId, fingerprint, projectRevision, workspaceVersion: snapshot.version + 1,
          ...(revisionEpoch !== undefined ? { revisionEpoch } : {}),
          ...(exportGeneration !== undefined ? { exportGeneration } : {}),
          ...(artifactMeta ? { artifact: artifactMeta } : {}),
        };
        const graph = planCanvasInputMutation(snapshot, {
          addNodes: downstream?.addNodes.map(({ data: { realPath: _realPath, ...data }, ...node }) => ({
            ...node, selected: false, data: { ...data, nodeKind: 'import' },
          })),
          addEdges: downstream?.addEdges,
          removeEdgeIds: downstream?.removeEdgeIds,
          nodePatches: [{ nodeId: source.id, data: {
            status: 'completed',
            renderProgress: undefined,
            errorMessage: undefined,
            outputVideoUrl: materialized ? materialized.mediaUrl : clipExportMediaUrl(output.videoPath, fallbackRevision),
            ...(materialized ? { outputMediaHandle: materialized.mediaHandle } : {}),
            outputRevision: fallbackRevision,
            outputDurationMs: output.durationMs,
            outputWidth: output.width,
            outputHeight: output.height,
            thumbnailUrl: undefined,
            outputThumbnailUrl: undefined,
            clipExportReceipts: [...receipts, receipt],
          } }, ...(downstream?.nodePatches ?? [])],
        });
        if (graph.status !== 'allowed') {
          throw new WorkflowStoreError('mutation-rejected', `Clip export cannot be linked: ${graph.reasonCode}.`);
        }
        const saved = store.save(workspaceId, { expectedVersion: snapshot.version, nodes: graph.nodes, edges: graph.edges });
        return committed(saved.snapshot.version, materialized);
```

</details>

**依据 4 · 作者声明**：[plugins/plugins/omnimux-workflow/README.md:9-19](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-workflow/README.md#L9-L19)

作者定位及能力范围。

<details>
<summary>查看原文（11行）</summary>

```text
DeepSeek Harness（dsh）的工作流无限画布插件：拖拽节点、连线成 DAG、编排多模态生成任务，并允许 dsh 会话里的 **Agent 通过工具查询与执行画布**。画布自身零模型 API 调用——所有生成经 OmniMux 执行中枢的 seam 提交（M4 已接通）；数据 100% 本地文件（`$DSH_HOME/omnimux/workflow/`）。

## 产品能力总览（M1–M5）

| 里程碑 | 能力 |
|---|---|
| M1 脚手架 | 四区目录（client/canvas/host/shared）+ 三 bundle 构建；React 19 island 桥（宿主 React 18 与 island 双 React 共存）；侧边栏「工作流」入口 + product-stage 全屏页；`--wb-*` 主题变量层 + 暗色跟随 |
| M2 编辑器 | React Flow 画布 + MaterialNode（prompt/模型/参数配置面板）；连接校验链（类型矩阵/环检测/mutation gateway）；撤销重做/剪贴板/右键菜单；1s 防抖自动保存 + 乐观锁（409 冲突保护） |
| M3 执行引擎 | Kahn 拓扑分层调度 + maxParallel 节流并行；暂停/恢复/取消/单步/断点；11 事件 SSE 协议（带回放缓冲）；执行记录持久化 + 重启断点恢复；节点执行徽标 + 下游边流动动画 |
| M4 真实生成 | OmniMuxSeamClient 经 cordis seam 消费执行中枢（不 import hub、零三方依赖、不落 key）；三模式装配（omnimux/mock/auto）+ 晚绑定单向升级；按模态隔离的 seam 并发池（提交 6 / 生图 6 / 视频 4 / 音频 4 / 文本 6）与 429 有界退避；能力目录真数据；组/子集执行（上游闭包） |
| M5 产品化 | **Agent 工具**（含 workflow_create / workflow_list / workflow_run / workflow_snapshot 等）+ workflow:ops 系统提示词；性能基线（200 节点 DAG 实测，见下）；渲染优化（节点 memo 修复 + 视口裁剪） |
```

</details>

#### 缺口

- 未做同任务的真实生成及素材整理对照
  **影响**：不能给出耗时、成本或真实成片质量结论
  **进一步探讨**：以非敏感素材对照手工流程，分别量化图保存、有效执行与成片交付

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
