# SkillHub for DeepSeek Harness

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[d0ea4da](https://github.com/iflytek/skillhub/tree/d0ea4dadeed975f03770e470956bc3c340e9ba2d/plugins/dsh)

<!-- BEGIN META -->
[![GitHub ★ 5,543](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=5%2C543&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/iflytek/skillhub) [![npm 30d 3,224](https://img.shields.io/static/v1?label=npm+30d&message=3%2C224&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@astron-team/skillhub-dsh) [![最新发布 2026-11-25](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-25&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@astron-team/skillhub-dsh)
<!-- END META -->

> **功能**：在 DSH 中浏览、安装与管理 Skill，并通过账户功能查看命名空间、成员和上传。

> **亮点**：[Q01](#research-q01) 与 [Q02](#research-q02) 将候选版本、实际安装和发现胜者串成有检查点的界面。

> **主要限制**：[Q02](#research-q02) 受理不能代替安装终态和实际发现。[Q03](#research-q03) 本地界面里的账号上下文不能证明在线成员或发布操作获准。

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
  - [Q01 · 在会话评审 Skill 时，怎样确认当前详情是原来选定的来源和版本？](#detail-section-11)
  - [Q02 · 本地安装、接收操作、启停和发现胜者之间有哪些不同结果？](#detail-section-12)
  - [Q03 · 团队账号及上传与本地使用如何隔离？](#detail-section-13)
  - [Q04 · 怎样以一项受控 Skill 比较人工管理，确定功能是否值得用？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：反复筛选团队或公开 Skill 的 DSH 使用者希望能核当前版本、发现状态和本地位置。

在注册表网页核对包后手工复制到独立目录，并检查宿主当前加载的条目。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 版本和文件预览 | 核对固定来源材料 | 要求来源提供可读列表 |
| 管理安装 | 选择范围并查询操作回执 | 需当前会话及可信 Host |
| 发现诊断 | 验证当前会话同名胜者 | 实际快照不完整则保留未知 |
| 账户与命名空间 | 查看成员和上传状态 | 按来源、登录及服务端角色约束 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH Host、Web Client 与真实依赖图 | 写入必需 | 会话、工具和文件工作流 | 仅浏览或人工检索 |
| 可信 Registry 及所需版本列表 | 预览必需 | 固定来源的实际内容 | 放弃该候选 |
| 受限个人账号及服务端角色 | 团队在线功能所需 | 命名空间、成员和发布 | 维持匿名观察 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 确认公开来源和候选版本 | 先只读预览 |
| 核对 | 查看模拟项目里的同名胜者 | 来源或目录不同则停止 |
| 退出 | 回独立审阅目录 | 未知结果查原始回执，不重放写入 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 宿主、候选下载与 Registry | 核对来源、身份和配置 | 部署时间未知 |
| 持续 | 运行时、缓存及库存管理 | 查看真正的安装和发现 | 省时未测 |
| 恢复 | 独立备份 | 查原请求和正确位置 | 真实恢复成本未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 固定预览 | 版本与文件名单绑定 | 各 Registry 读能力 |
| 管理安装 | 受理与实际发现分别查询 | 未知状态恢复率 |
| 在线账户 | 来源绑定、凭证隔离及状态查询 | 真实团队权限与发布结果 |

> **思考**：[Q02](#research-q02) 受理不能代替安装终态和实际发现。[Q03](#research-q03) 本地界面里的账号上下文不能证明在线成员或发布操作获准。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 与 [Q02](#research-q02) 将候选版本、实际安装和发现胜者串成有检查点的界面。

安装上下文检查、后端作业与发现快照分别提供事实，兼容门检查实际解析图。数据仓库发布和 SDK 服务不在本组件的执行验证范围。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 受理不能代替安装终态和实际发现。[Q03](#research-q03) 本地界面里的账号上下文不能证明在线成员或发布操作获准。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先用公开测试候选，只审阅并观察合成同名样本。避免用真实组织账户验证未确认的本地写入。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定组件源码确认只读与本地/远端写入的分层。目标 Registry、真正宿主、平台兼容和持续采用收益尚未验证。

- 已检查：作者 README、包清单、源码路径 plugins/dsh/src/host/index.ts、plugins/dsh/src/client/index.tsx、plugins/dsh/src/host/runtime-compatibility.ts、plugins/dsh/src/host/local-runtime.ts、plugins/dsh/src/host/skill-availability.ts、plugins/dsh/src/host/account-credentials.ts、plugins/dsh/src/host/account-registry.ts、plugins/dsh/README.md 及固定范围 inventory；组件：plugins/dsh。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 plugins/dsh 的公开预览、会话安装、同名发现和账号管理。未完整审计根 CLI 和服务器。
- 下一步：未执行插件、安装、真实账户或服务端写入。合成样本可核版本、工作区与发现绑定。

**分析版本**

- **仓库**：[iflytek/skillhub](https://github.com/iflytek/skillhub)
- **版本号**：0.7.0（[固定提交 d0ea4da](https://github.com/iflytek/skillhub/tree/d0ea4dadeed975f03770e470956bc3c340e9ba2d)）
- **版本日期**：2026-12-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 把候选预览和当前会话胜者一起纳入条件确认，测试能否减少同名误用与重试。

未执行插件、安装、真实账户或服务端写入。合成样本可核版本、工作区与发现绑定。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .cjs | source | 1 | 6 | 6 | 0 | — |
| .md | source | 3 | 668 | — | — | 16340 |
| .mjs | source | 4 | 718 | 664 | 37 | — |
| .ts | source | 74 | 9374 | 8613 | 343 | — |
| .tsx | source | 47 | 5838 | 5644 | 75 | — |
| .ts | test | 97 | 9855 | 9239 | 237 | — |
| .tsx | test | 22 | 1628 | 1530 | 32 | — |
| .mjs | test | 82 | 7987 | 7847 | 107 | — |
| .md | test | 1 | 556 | — | — | 19154 |

</details>

**活跃度**

[![Issue 未关闭 20](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=20&color=737b86&logo=github)](https://github.com/iflytek/skillhub/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 39](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=39&color=737b86&logo=github)](https://github.com/iflytek/skillhub/issues?q=is%3Aissue+created%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z) [![近30天关闭 45](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=45&color=737b86&logo=github)](https://github.com/iflytek/skillhub/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z)



统计日期：2026-12-08。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：审阅团队 Skill 时，DSH 中如何保证预览、所选来源及实际发现的一份安装相对应，并把远端团队操作留在独立授权范围？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 在会话评审 Skill 时，怎样确认当前详情是原来选定的来源和版本？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

团队成员经常要复核待用 Skill 的版本、文件和实际所在位置。与在网页找包再手动复制相比，Host 为对话注册搜索和管理入口，Client 连接同一远端，固定详情承载来源修订、命名空间和版本。文件预览先读取被绑定的列表，只有从列表选中的文件才能查询；这提供只读材料而不自动触发安装。切换来源时撤销会话中的旧查询上下文并清空详情、选择和待用目标。此策略减少把同名结果误认为原来源的机会；是否有支持固定列表或下载的 Registry 仍须观察明确错误。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/dsh/src/host/index.ts:135-145](https://github.com/iflytek/skillhub/blob/d0ea4dadeed975f03770e470956bc3c340e9ba2d/plugins/dsh/src/host/index.ts#L135-L145)

真实注册对话搜索与管理。

<details>
<summary>查看原文（11行）</summary>

```text
    ctx.inject(['systemPrompt'], ctx => {
      ctx.effect(() => registerManagementContext(ctx, async (sessionId, cwd, signal) => {
        const source = this.getContext();
        return this.listInstalledForAgent(sessionId, source.sourceRevision, signal, cwd);
      }));
    });
    ctx.inject(['tools'], ctx => {
      ctx.effect(() => registerManagementTools(ctx.tools, (action, request, context, signal) => this.manageConversation(action, request, context, signal)));
      ctx.effect(() => registerSearchTool(ctx.tools, (query, context, signal) => this.searchConversation(query, context, signal)));
      ctx.effect(() => registerInstallTool(ctx.tools, (request, context, signal) => this.installConversationWithChoice(request, context, signal), reason => { this.installationContextDiagnostic = reason; }));
    });
```

</details>

**依据 2 · 源码核查**：[plugins/dsh/src/client/index.tsx:47-64](https://github.com/iflytek/skillhub/blob/d0ea4dadeed975f03770e470956bc3c340e9ba2d/plugins/dsh/src/client/index.tsx#L47-L64)

浏览器与 Host 远端接线。

<details>
<summary>查看原文（18行）</summary>

```text
export const inject = ['remote', 'slots', 'locale'];
const panelId = 'skillhub' as MainPanelId;

/** Register the native catalog and configuration surfaces. */
export async function apply(ctx: Context): Promise<() => Promise<void>> {
  const availability = new UiAvailability();
  const unmount = await ctx.remote.$mount(TYPERT_REMOTE);
  // Register the plugin UI dictionary and expose the translator seat.
  ctx.effect(() => ctx.locale.register('skillhub', 'zh', zh), 'skillhub-locale: zh');
  ctx.effect(() => ctx.locale.register('skillhub', 'en', en), 'skillhub-locale: en');
  const t = ctx.locale.bind('skillhub');
  initTranslator(t, cb => ctx.on('locale/change', cb));
  ctx.inject(['configForms', 'slots', 'remote.skillhub'], (ctx) => {
    const form = ctx.configForms.get<SkillHubConfig>('astron-skillhub');
    ctx.slots.inject('plugins.bundle.config', () => availability.enable('configuration'));
    ctx.slots.inject('plugins.bundle.config', () => ctx.slots.register({
      name: 'plugins.bundle.config', key: '@astron-team/skillhub-dsh',
    }, () => <ConfigPage form={form} testConnection={(url, signal) => ctx.remote.skillhub.testRegistryConnection(url, signal)} />));
```

</details>

**依据 3 · 源码核查**：[plugins/dsh/src/host/index.ts:506-524](https://github.com/iflytek/skillhub/blob/d0ea4dadeed975f03770e470956bc3c340e9ba2d/plugins/dsh/src/host/index.ts#L506-L524)

按当前固定详情的文件列表限制单文件预览。

<details>
<summary>查看原文（19行）</summary>

```text
  async listSkillFiles(detailToken: string, signal: AbortSignal): Promise<SkillFileList> {
    const detail = this.readFixedDetail(detailToken);
    return this.readSource(detail.sourceRevision, signal, async (registry, signal) => {
      const result = await registry.files(detail.namespace, detail.slug, detail.version, signal);
      this.assertSource(detail.sourceRevision);
      // File reads only accept names from this bounded, fixed-version list.
      detail.files = result.state === 'ready' ? result.items.map(file => ({ ...file })) : undefined;
      return result;
    });
  }

  @Remote
  async readSkillFile(detailToken: string, path: string, signal: AbortSignal): Promise<SkillFilePreview> {
    const detail = this.readFixedDetail(detailToken);
    const file = detail.files?.find(file => file.path === path);
    if (!file) throw new RemoteError('skillhub/registry-error', 'Select a listed skill file first.', { reason: 'INVALID_INPUT', retryable: false });
    return this.readSource(detail.sourceRevision, signal,
      (registry, signal) => registry.file(detail.namespace, detail.slug, detail.version, file, signal));
  }
```

</details>

**依据 4 · 源码核查**：[plugins/dsh/src/host/index.ts:183-197](https://github.com/iflytek/skillhub/blob/d0ea4dadeed975f03770e470956bc3c340e9ba2d/plugins/dsh/src/host/index.ts#L183-L197)

来源修订变化时重新设置账户代次、缓存和选择。

<details>
<summary>查看原文（15行）</summary>

```text
    this.account = account;
    this.accountRestoreFailed = restoreFailed;
    this.accountEpoch.abort();
    this.accountEpoch = new AbortController();
    for (const scan of this.installedUpdateScans.values()) scan.close();
    this.details.clear();
    this.selections.clear();
    this.installationTargets.clear();

    this.packageImports.clear(); this.packagePreviewBytes = 0; this.upgradePlans.clear(); this.changes.clear(); this.resets.clear(); this.changeBackups.clear();
    this.removalPlans.clear(); this.togglePlans.clear();
    this.capabilities.clear();
    this.registry = registry;
    this.sourceInput = source;
    this.sourceRevision = randomUUID();
```

</details>

#### 缺口

- 未实际读取某个发布 Registry、二进制限制与文件渲染。
  **影响**：外部服务可能不具备目录查看或存在授权差异。
  **进一步探讨**：用模拟公开样本验证列表、固定版本与源切换后的旧预览终止。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 本地安装、接收操作、启停和发现胜者之间有哪些不同结果？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

受控安装不能把找到包当作写入。显式目标和版本来自当前会话及来源，缺范围时可先停在选择，也有显式使用默认范围的入口。进入准备时从实际会话读取文件服务和沙箱策略，解析范围后重新核查当前 cwd、来源、服务与详情；本地写入还核宿主依赖真实解析图，包括最低版本与实际能力。运行时先返回持久受理，只有该次计划获产生并且处于 accepted 才执行，故“受理”与写入完成不同；不明结果优先查询既有流水。写入后需以当前会话重新读取发现快照和实际同名胜者。源项目内有同名 Skill 或旧缓存时，启停一份不会保证当前会话不再能使用另一个副本。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/dsh/src/host/index.ts:1734-1757](https://github.com/iflytek/skillhub/blob/d0ea4dadeed975f03770e470956bc3c340e9ba2d/plugins/dsh/src/host/index.ts#L1734-L1757)

安装选择绑定当前会话与操作身份，缺范围先等待选择。

<details>
<summary>查看原文（24行）</summary>

```text
  async installConversation(input: unknown, context: ConversationSearchContext, signal: AbortSignal): Promise<NativeOperation | PendingConversationInstall | undefined> {
    const request = conversationInstallRequest.parse(input);
    const runtime = this.localRuntime;
    const agent = this.ctx.get('agents')?.get(SessionId(context.sessionId));
    const hostInstanceId = runtime?.getStatus().hostInstanceId;
    if (!runtime || !hostInstanceId) throw installationContextError('RUNTIME', 'Installation context unavailable.');
    if (!agent) throw installationContextError('AGENT', 'Installation context unavailable.');
    if (agent.session.header.cwd !== context.cwd) throw installationContextError('CWD', 'Installation context unavailable.');
    const requestKey = conversationInstallKey({ hostInstanceId, sessionId: context.sessionId, callId: context.callId });
    const parameters = JSON.stringify({ ...request, cwd: context.cwd });
    const pending = this.pendingConversationInstalls.get(requestKey);
    if (pending) {
      if (pending.agent !== agent) throw installationContextError('AGENT', 'Conversation changed.');
      if (pending.runtime !== runtime) throw installationContextError('RUNTIME', 'Conversation changed.');
      if (pending.parameters !== parameters) throw new RemoteError('skillhub/request-conflict', 'Request parameters changed.', { retryable: false });
      const result = await pending.result;
      signal.throwIfAborted();
      this.selections.read(result.selectionRef, this.selectionScope(agent));
      if (this.localRuntime !== runtime) throw installationContextError('RUNTIME', 'Conversation changed.');
      if (this.ctx.get('agents')?.get(SessionId(context.sessionId)) !== agent) throw installationContextError('AGENT', 'Conversation changed.');
      return result;
    }
    if (!request.scope) {
      // No transaction, target token, download, or fingerprint is created before visible confirmation.
```

</details>

**依据 2 · 源码核查**：[plugins/dsh/src/host/index.ts:1809-1819](https://github.com/iflytek/skillhub/blob/d0ea4dadeed975f03770e470956bc3c340e9ba2d/plugins/dsh/src/host/index.ts#L1809-L1819)

安装前核对当前工作区、会话、来源和目标。

<details>
<summary>查看原文（11行）</summary>

```text
        detailToken = detail.detailToken;
      }
      signal.throwIfAborted();
      if (agent.session.header.cwd !== context.cwd) throw installationContextError('CWD', 'Conversation changed.');
      if (this.ctx.get('agents')?.get(SessionId(context.sessionId)) !== agent) throw installationContextError('AGENT', 'Conversation changed.');
      this.assertSource(scope.sourceRevision);
      const available = await this.installationTargetsFor(context.sessionId, detailToken, signal);
      const target = available.targets.find(target => target.scope === request.scope);
      if (!target) throw new RemoteError('skillhub/target-unavailable', 'Requested installation scope unavailable.', { retryable: false });
      return this.prepareInstallation(context.sessionId, detailToken, target.targetToken, 'conversation', signal);
    });
```

</details>

**依据 3 · 源码核查**：[plugins/dsh/src/host/index.ts:1887-1914](https://github.com/iflytek/skillhub/blob/d0ea4dadeed975f03770e470956bc3c340e9ba2d/plugins/dsh/src/host/index.ts#L1887-L1914)

重新核对权限及安装材料。

<details>
<summary>查看原文（28行）</summary>

```text
    const agent = this.ctx.get('agents')?.get(SessionId(agentId));
    if (!agent) throw installationContextError('AGENT', 'Conversation unavailable.');
    const context = { ...this.selectionScope(agent), detailToken };
    const detail = this.details.get(detailToken);
    const runtime = this.localRuntime;
    if (!detail || !detail.fingerprint) throw installationContextError('DETAIL');
    if (detail.sourceRevision !== context.sourceRevision) throw installationContextError('SOURCE');
    if (this.ctx.get('agents')?.get(SessionId(context.sessionId)) !== agent) throw installationContextError('AGENT');
    if (!runtime || runtime.getStatus().state !== 'ready') {
      throw new RemoteError('skillhub/installation-unavailable', 'Local installation service is unavailable.', { retryable: true });
    }
    const fs = agent.ctx.get('fs');
    if (!fs) throw new RemoteError('skillhub/installation-unavailable', 'Filesystem unavailable.', { retryable: true });
    const combined = AbortSignal.any([signal, this.lifetime.signal]);
    const policy = agent.ctx.get('sandboxPolicy')?.resolve({ session: agent.session });
    const target = await this.installationTargets.resolve(targetToken, context, scope =>
      resolveInstallationPath({ scope, cwd: context.cwd, fs, policy, signal: combined }));
    combined.throwIfAborted();
    const current = this.selectionScope(agent);
    const currentPolicy = agent.ctx.get('sandboxPolicy')?.resolve({ session: agent.session });
    if (current.cwd !== context.cwd) throw installationContextError('CWD');
    if (current.sourceRevision !== context.sourceRevision) throw installationContextError('SOURCE');
    if (this.ctx.get('agents')?.get(SessionId(context.sessionId)) !== agent) throw installationContextError('AGENT');
    if (serviceIdentity(agent.ctx.get('fs')) !== serviceIdentity(fs)) throw installationContextError('FS');
    if (currentPolicy?.mode !== policy?.mode || currentPolicy?.workspaceRoot !== policy?.workspaceRoot) throw installationContextError('POLICY');
    if (this.localRuntime !== runtime || runtime.getStatus().state !== 'ready') throw installationContextError('RUNTIME');
    if (this.details.get(detailToken) !== detail) throw installationContextError('DETAIL');
    return { target, snapshot: { ...detail } };
```

</details>

**依据 4 · 源码核查**：[plugins/dsh/src/host/runtime-compatibility.ts:75-99](https://github.com/iflytek/skillhub/blob/d0ea4dadeed975f03770e470956bc3c340e9ba2d/plugins/dsh/src/host/runtime-compatibility.ts#L75-L99)

实际解析依赖与宿主版本准入。

<details>
<summary>查看原文（25行）</summary>

```text
    assertNodeRuntime();
    if (!services.hasAgentLookup()) throw new Error('Agent lookup capability unavailable');
    const manifests = new Map<string, ReturnType<typeof readHostManifest>>();
    const readPackage = (name: string, parent: string) => {
      const actual = services.packageOf(name, parent);
      if (actual?.name !== name || !actual.manifestPath || typeof actual.version !== 'string') throw new Error('Runtime package mismatch');
      // packageOf may cache metadata until its resolution generation changes.
      const current = readHostManifest(actual.manifestPath);
      if (!manifestIdentity(current, name) || current.version !== actual.version) throw new Error('Runtime manifest mismatch');
      manifests.set(name, current);
      return actual as PackageRecord & { version: string; manifestPath: string };
    };
    const packages = new Map(Object.keys(runtimePackageBaseline).map(name => [name, readPackage(name, parentURL)]));
    const release = packages.get('@deepseek-ai/dsh')!.version;
    if (!admitsDshVersion(release)) throw new Error('Host is below minimum version');
    assertNodeRuntime(process.versions.node, release);
    assertHostDependencies(name => packages.get(name));

    // Compare against the Host's resolution, not a stale/nested plugin peer copy.
    const anchors = ['@deepseek-ai/dsh', '@deepseek-ai/dsh-app-boot'].map(name => pathToFileURL(packages.get(name)!.manifestPath).href);
    for (const anchor of anchors) {
      for (const [name, expected] of packages) {
        const actual = readPackage(name, anchor);
        if (actual.version !== expected.version || actual.manifestPath !== expected.manifestPath) throw new Error('Host dependency graph mismatch');
      }
```

</details>

**依据 5 · 源码核查**：[plugins/dsh/src/host/local-runtime.ts:190-210](https://github.com/iflytek/skillhub/blob/d0ea4dadeed975f03770e470956bc3c340e9ba2d/plugins/dsh/src/host/local-runtime.ts#L190-L210)

受理后独立执行，不将已持久重试解释为新写入。

<details>
<summary>查看原文（21行）</summary>

```text
  /** Acceptance is returned early; the complete admitted workflow remains tracked until execution settles. */
  submitInstall(request: NativeOperationRequest, prepare: () => Promise<PreparedNativeInstall>): Promise<NativeOperation | undefined> {
    const receipt = Promise.withResolvers<NativeOperation | undefined>();
    const input = { ...request, parameters: { ...request.parameters } };
    const workflow = this.call(async runtime => {
      let prepared: PreparedNativeInstall | undefined;
      const accepted = await runtime.acceptInstall(input, async () => {
        this.assertWritableHost();
        const result = await prepare();
        prepared = { acceptance: structuredClone(result.acceptance), execution: { ...result.execution } };
        return prepared.acceptance;
      });
      receipt.resolve(accepted);
      // A retry found in durable state does not replay work or reinterpret expired references.
      if (!accepted || !prepared || accepted.phase !== 'accepted') return;
      const execution = { ...prepared.execution, operationId: accepted.operationId, ownerId: input.ownerId };
      await this.executeAccepted(accepted, () => runtime.executeInstall(execution));
    });
    // Before acceptance this rejects the caller. After acceptance, the durable operation owns the outcome.
    void workflow.catch(error => receipt.reject(error));
    return receipt.promise;
```

</details>

**依据 6 · 源码核查**：[plugins/dsh/src/host/index.ts:2090-2111](https://github.com/iflytek/skillhub/blob/d0ea4dadeed975f03770e470956bc3c340e9ba2d/plugins/dsh/src/host/index.ts#L2090-L2111)

管理确认和原请求读回逻辑。

<details>
<summary>查看原文（22行）</summary>

```text
    this.assertSource(entry.sourceRevision);
    signal.throwIfAborted();
    if (!confirmed) { entry.view = { ...entry.view, status: 'cancelled', reason: 'cancelled' }; return entry.view; }
    entry.execution = (async () => {
      await this.readInstalledItem(entry.sourceRevision, entry.view.item.itemKey, signal, agentId);
      if (this.localRuntime !== entry.runtime || this.ctx.get('agents')?.get(SessionId(agentId)) !== agent || agent.session.header.cwd !== entry.context.cwd) {
        throw new RemoteError('skillhub/context-stale', 'Conversation changed.', { retryable: false });
      }
      entry.attempted = true;
      const operation = await this.executePlanForAgent(agentId, { planId: entry.planId, requestKey: entry.requestKey }, signal, 'conversation');
      if (!operation) throw new RemoteError('skillhub/installation-unavailable', 'Acceptance unknown. Query the original request.', { retryable: true });
      entry.view = { ...entry.view, status: 'accepted', operation, reason: 'accepted' };
      return entry.view;
    })();
    try { return await entry.execution; }
    catch (error) {
      // A retry uses the same request key and queries the journal before ephemeral plan validation.
      entry.execution = undefined;
      const operation = await entry.runtime.findPlanOperation({ hostInstanceId: entry.runtime.getStatus().hostInstanceId!,
        ownerId: agentId, requestKey: entry.requestKey, mode: 'retry', parameters: { planId: entry.planId } });
      if (operation) { entry.view = { ...entry.view, status: 'accepted', operation, reason: 'accepted' }; entry.execution = Promise.resolve(entry.view); return entry.view; }
      throw error;
```

</details>

**依据 7 · 源码核查**：[plugins/dsh/src/host/skill-availability.ts:70-95](https://github.com/iflytek/skillhub/blob/d0ea4dadeed975f03770e470956bc3c340e9ba2d/plugins/dsh/src/host/skill-availability.ts#L70-L95)

从当前会话实际读取发现及位置，识别同名覆盖。

<details>
<summary>查看原文（26行）</summary>

```text
    if (!reader?.snapshot) { result.reason = 'snapshot-unavailable'; return result; }
    const snapshot = await read(() => reader.snapshot!());
    if (!snapshot.complete) { result.reason = 'snapshot-incomplete'; return result; }
    const winner = await read(() => reader.get(name!));
    const finalSnapshot = await read(() => reader.snapshot!());
    const finalWinner = await read(() => reader.get(name!));
    if (!finalSnapshot.complete || !isDeepStrictEqual(snapshot, finalSnapshot) || !isDeepStrictEqual(winner, finalWinner)) {
      result.reason = 'observation-changed'; return result;
    }
    if (managed && !isDeepStrictEqual(baseline, await read(managed.baseline))) {
      result.integrity = 'unknown'; result.reason = 'observation-changed'; return result;
    }
    if (!winner) {
      if (snapshot.skills.some(skill => skill.name === name)) { result.reason = 'definition-unverified'; return result; }
      result.discovery = 'not-discovered'; result.reason = 'not-discovered'; return result;
    }
    if (winner.name !== name || !snapshot.skills.some(skill => skill.name === name)) { result.reason = 'observation-changed'; return result; }
    if (managed && expected) {
      if (winner.path !== expected.path || winner.resourceBase?.kind !== 'directory' || winner.resourceBase.path !== managed.directory) {
        result.discovery = 'shadowed'; result.reason = 'same-name-winner'; return result;
      }
      if (!sameDshSkill(winner, expected, managed.directory)) { result.reason = 'definition-changed'; return result; }
    }
    result.discovery = 'winner';
    result.invocation = { userInvocable: winner.invocation.userInvocable, modelInvocable: winner.invocation.modelInvocable };
    if (!managed || result.integrity === 'verified') result.reason = 'observed';
```

</details>

#### 缺口

- 未在固定宿主测同名影子、缓存刷新和不明受理的恢复。
  **影响**：管理员不能以旧清单或安装提示作当前会话的可用证据。
  **进一步探讨**：在隔离目录造两个同名无执行内容的合成 Skill，核对各次当前发现。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 团队账号及上传与本地使用如何隔离？

**研究主题**：功能与机制、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

团队在线账户是独立的远端路径。Host 连接时先向当前来源验证身份，再按 Profile 与来源保存，Windows 使用当前用户数据保护，POSIX 端依赖文件所有者及模式限制；清理失败有明确状态，进程不再持有，但磁盘可能仍待处理。写入成员或发布时会再次核账户身份与来源，权限最终由服务端判断。上传前预览当前目标，提交时重新读取目标及可见性，响应还比对命名空间、技能和可见性。即使拿到提交回执，仍要单独读具体版本状态确认服务处理，尤其不能据此声称外部可见。小样本研究只做公开读取和独立本地目录，不用真实组织的上传、成员管理或 Token。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/dsh/src/host/index.ts:265-301](https://github.com/iflytek/skillhub/blob/d0ea4dadeed975f03770e470956bc3c340e9ba2d/plugins/dsh/src/host/index.ts#L265-L301)

远端身份验证、断开、写前复核。

<details>
<summary>查看原文（37行）</summary>

```text
  @Remote
  async connectAccount(revision: string, token: string, signal: AbortSignal): Promise<AccountIdentity> {
    this.assertSource(revision);
    if (!this.registry || typeof token !== 'string' || !/^\S{1,4096}$/u.test(token)) throw new RemoteError('skillhub/registry-error', 'Invalid token.', { reason: 'INVALID_INPUT', retryable: false });
    const source = this.registry.source;
    const combined = AbortSignal.any([signal, this.accountEpoch.signal, this.lifetime.signal]);
    let identity: AccountIdentity;
    try { identity = await new AccountRegistry(new RegistryAdapter(source, fetch, 30_000, token)).whoami(combined); }
    catch (error) { throw new RemoteError('skillhub/registry-error', 'Account verification failed.', { reason: error instanceof RegistryError ? error.code : 'NETWORK_ERROR', retryable: false }); }
    combined.throwIfAborted();
    this.assertSource(revision);
    try { this.credentials.set(source, { token, identity }); }
    catch { throw this.accountStorageError('SAVE_FAILED'); }
    this.sourceInput = '\0';
    this.refreshSource();
    return identity;
  }

  @Remote
  disconnectAccount(revision: string): boolean {
    this.assertSource(revision);
    try { this.clearAccount(); }
    catch { throw this.accountStorageError('CLEAR_FAILED'); }
    return true;
  }

  private async withAccount<T>(revision: string, signal: AbortSignal, write: boolean,
    perform: (api: AccountRegistry, signal: AbortSignal) => Promise<T>): Promise<T> {
    return this.readSource(revision, signal, async (registry, combined) => {
      if (!this.account) throw new RegistryError('AUTH_REQUIRED', false);
      const api = new AccountRegistry(registry);
      if (write) {
        const identity = await api.whoami(combined);
        if (identity.handle !== this.account?.handle) throw new RegistryError('AUTH_REQUIRED', false);
        this.assertSource(revision);
      }
      return perform(api, combined);
```

</details>

**依据 2 · 源码核查**：[plugins/dsh/src/host/account-credentials.ts:30-36](https://github.com/iflytek/skillhub/blob/d0ea4dadeed975f03770e470956bc3c340e9ba2d/plugins/dsh/src/host/account-credentials.ts#L30-L36)

账户存储按 Profile 与来源派生。

```text
    if (!this.profileDirectory || (process.platform !== 'win32' && !process.getuid)) return;
    const dir = join(this.profileDirectory, 'skillhub-accounts');
    if (create) mkdirSync(dir, { recursive: true, mode: 0o700 });
    const stat = lstatSync(dir);
    if (!stat.isDirectory() || stat.isSymbolicLink()
      || (process.platform !== 'win32' && (stat.uid !== process.getuid!() || (stat.mode & 0o077)))) throw new Error('Invalid account directory.');
    return join(dir, createHash('sha256').update(source).digest('hex') + '.json');
```

**依据 3 · 源码核查**：[plugins/dsh/src/host/account-credentials.ts:89-106](https://github.com/iflytek/skillhub/blob/d0ea4dadeed975f03770e470956bc3c340e9ba2d/plugins/dsh/src/host/account-credentials.ts#L89-L106)

Windows 保护与写入、清理错误边界。

<details>
<summary>查看原文（18行）</summary>

```text
          const content = process.platform === 'win32'
            ? JSON.stringify({ version: 1, protection: 'dpapi-current-user', ciphertext: windowsAccountProtection('protect', plain, this.entropy(source)).toString('base64') })
            : plain.toString('utf8');
          if (Buffer.byteLength(content) > 16384) throw new Error('Account record is too large.');
          const next = file + '.' + randomUUID();
          try {
            writeFileSync(next, content, { mode: 0o600, flag: 'wx' });
            renameSync(next, file);
          } finally { unlinkIfPresent(next); }
        }
      }
    } catch (error) {
      if (credential || (error as NodeJS.ErrnoException).code !== 'ENOENT') {
        if (!credential) this.removalFailures.add(source);
        throw new AccountStorageError(credential ? 'SAVE_FAILED' : 'CLEAR_FAILED');
      }
    }
    if (credential) this.memory.set(source, credential);
```

</details>

**依据 4 · 源码核查**：[plugins/dsh/src/host/index.ts:353-374](https://github.com/iflytek/skillhub/blob/d0ea4dadeed975f03770e470956bc3c340e9ba2d/plugins/dsh/src/host/index.ts#L353-L374)

成员修改与上传确认是独立于本地管理的 Host 操作。

<details>
<summary>查看原文（22行）</summary>

```text
  async changeAccountMember(revision: string, ns: string, change: MemberMutation, signal: AbortSignal): Promise<boolean> {
    return this.withAccount(revision, signal, true, (api, s) => api.changeMember(ns, change, s));
  }

  @Remote
  async deleteAccountSkill(revision: string, ns: string, id: number, slug: string, signal: AbortSignal): Promise<boolean> {
    return this.withAccount(revision, signal, true, (api, s) => api.deleteOwned(ns, id, slug, s));
  }

  @Remote
  async inspectUpload(revision: string, ns: string, archive: string, signal: AbortSignal): Promise<UploadTarget> {
    return this.withAccount(revision, signal, false, (api, s) => api.target(ns, uploadPackage(archive).slug, s));
  }

  @Remote
  async publishUpload(revision: string, ns: string, archive: string, visibility: Visibility, expected: UploadTarget, signal: AbortSignal): Promise<UploadReceipt> {
    return this.withAccount(revision, signal, true, (api, s) => api.publish(ns, archive, visibility, expected, s));
  }

  @Remote
  async uploadStatus(revision: string, ns: string, slug: string, version: string, signal: AbortSignal): Promise<{ id: number; version: string; status: string }> {
    return this.withAccount(revision, signal, false, (api, s) => api.status(ns, slug, version, s));
```

</details>

**依据 5 · 源码核查**：[plugins/dsh/src/host/account-registry.ts:112-127](https://github.com/iflytek/skillhub/blob/d0ea4dadeed975f03770e470956bc3c340e9ba2d/plugins/dsh/src/host/account-registry.ts#L112-L127)

重新核对目标、验证提交回执和独立版本状态。

<details>
<summary>查看原文（16行）</summary>

```text
  async publish(ns: string, archive: string, visibility: Visibility, expected: UploadTarget, signal: AbortSignal) {
    const { bytes, slug } = uploadPackage(archive);
    const current = await this.target(ns, slug, signal);
    if (!vis.safeParse(visibility).success || expected.slug !== slug || current.existing?.id !== expected.existing?.id
      || current.existing?.visibility !== expected.existing?.visibility) throw new RegistryError('TARGET_CHANGED', false);
    const body = new FormData();
    body.append('file', new Blob([new Uint8Array(bytes)], { type: 'application/zip' }), 'skill.zip');
    body.append('visibility', visibility);
    const result = await this.registry.accountJson('/api/cli/v1/skills/' + segment(ns) + '/publish', receipt, signal, { method: 'POST', body });
    if (result.namespace !== ns || result.slug !== slug || result.visibility !== visibility) throw new RegistryError('INVALID_RESPONSE', false);
    return result;
  }
  status(ns: string, slug: string, versionId: string, signal: AbortSignal) {
    return this.registry.accountJson('/api/v1/skills/' + [ns,slug].map(segment).join('/') + '/versions/' + segment(versionId),
      z.object({ id, version: z.literal(versionId), status: text }), signal);
  }
```

</details>

**依据 6 · 作者声明**：[plugins/dsh/README.md:25-39](https://github.com/iflytek/skillhub/blob/d0ea4dadeed975f03770e470956bc3c340e9ba2d/plugins/dsh/README.md#L25-L39)

作者描述平台保存、账号和命名空间各自条件。

<details>
<summary>查看原文（15行）</summary>

```text
## 登录和管理命名空间

在技能中心右上角点击 **登录**，输入当前 SkillHub 网站签发的个人 API Token。使用个人独立的 DSH Host/Profile。登录成功后默认保存到当前 Host 的 Profile，重启应用或插件后自动读取并向原来源验证。Windows 使用 DPAPI 当前用户加密，仅密文写盘；POSIX 保留所有者独占的目录和文件权限。Profile、完整来源地址及部署前缀分别隔离，Token 不进入网页存储或普通配置。没有可信 Profile 的嵌入式 Host 仍仅保留进程内存；保存失败明确报错，不降级为 Windows 明文存储。此前仅内存或全局存储候选版的用户需重新登录一次。

来源连接或本机恢复暂时失败时可点击 **重新连接**；403、网络故障和服务暂时不可用不会删除保存凭据。401 或身份不匹配会清理连接。账户菜单的 **断开连接** 同时清除当前来源的本机记录；磁盘清理失败仍断开当前会话，保留提示和 **清除保存的登录** 重试入口。提示未消除前重启可能再次恢复原记录。Token 过期或在签发网站撤销后，需要重新登录；插件不自动续期。

登录框的 **更改来源**、账户菜单的 **技能来源**、个人设置的 **管理来源** 均进入现有 SkillHub 配置页。在“技能来源”中添加、编辑或选择网站，保存后生效；切换来源继续使用既有账号隔离与缓存失效机制，Token 不进入来源配置。

外观默认跟随 DSH 的实际主题。技能中心及个人设置用太阳/月亮图标切换插件外观，偏好在当前浏览器保存；技能列表、命名空间、配置、弹窗及通知保持一致，不改变 DSH 自身主题。侧栏入口使用宿主传入的图标尺寸，保持与其他 DSH 入口对齐。

命名空间详情使用单一空间标题、中文状态、类型及当前角色，顶层分为“技能／成员”。团队默认展示可安装技能，“我的上传”保留在技能页内并展示未发布记录。点击空间标题旁的 **成员管理** 进入成员页，查看人数、身份、角色和操作。普通成员或空间已冻结、归档时，添加、修改角色和移除按钮保留但禁用，并显示原因；所有者受保护。管理员使用受限 Token 时，操作仍可能被服务端拒绝。布局随 DSH 面板宽度调整，不依赖整个浏览器窗口宽度。

点击 **上传技能**，选择所属命名空间，将单个 ZIP 包拖入上传区或点击选择文件（不超过 8 MiB），再选择可见性。选中后显示文件名和大小，可更换或移除。拖入文件只会选择并核对，不会自动发布；修改文件、命名空间或可见性会清除旧确认。上传期间锁定文件选择。更新已有技能时会显示原有可见性，提交前可核对目标。完成后可刷新版本状态。上传使用所连接服务的 CLI 发布接口，版本何时对其他用户可见由服务端决定。

账户菜单的 **我的命名空间** 可查看个人上传、团队可安装技能和成员。作者可删除自己的上传，正常团队的管理员和所有者可搜索已注册用户并直接添加、调整角色或移除成员。当前插件不生成邀请链接。管理成员需要 Token 的 `namespace:manage` 权限，该权限包含成员读取能力；新建个人 Token 默认包含它，无需额外勾选，旧 Token 不自动扩权。操作仍受账号在空间内角色和服务端授权规则约束。
```

</details>

#### 缺口

- 未验证部署方实际权限策略、Windows 生效或账号清理报错恢复。
  **影响**：建议不在真实组织帐号试写，也不能认为 POSIX 文件模式等同加密。
  **进一步探讨**：在获授权的隔离模拟中分别检验来源切换与清理，检查服务端结果。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样以一项受控 Skill 比较人工管理，确定功能是否值得用？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

合成项目里放一份已知内容的 Skill 和一个同名候选，复核固定版本预览、本地确认范围、安装终态与实际发现。手工对照是在独立目录复制已审查文件并显式核入口。成本包含初始注册表选择、包审查、同名诊断、重试确认、备份退出，不只计算下载时间。可试把当前发现证据和旧预览绑定到一个可读确认卡并在来源或工作区变更时强制更新。若同名误用不下降，或者新增确认拖慢正确管理动作，该额外状态不划算。没有明确版本、授权和目录时，继续手工审阅且不登录团队来源。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/dsh/src/host/index.ts:183-197](https://github.com/iflytek/skillhub/blob/d0ea4dadeed975f03770e470956bc3c340e9ba2d/plugins/dsh/src/host/index.ts#L183-L197)

原有来源失效措施可作对照。

<details>
<summary>查看原文（15行）</summary>

```text
    this.account = account;
    this.accountRestoreFailed = restoreFailed;
    this.accountEpoch.abort();
    this.accountEpoch = new AbortController();
    for (const scan of this.installedUpdateScans.values()) scan.close();
    this.details.clear();
    this.selections.clear();
    this.installationTargets.clear();

    this.packageImports.clear(); this.packagePreviewBytes = 0; this.upgradePlans.clear(); this.changes.clear(); this.resets.clear(); this.changeBackups.clear();
    this.removalPlans.clear(); this.togglePlans.clear();
    this.capabilities.clear();
    this.registry = registry;
    this.sourceInput = source;
    this.sourceRevision = randomUUID();
```

</details>

**依据 2 · 源码核查**：[plugins/dsh/src/host/local-runtime.ts:190-210](https://github.com/iflytek/skillhub/blob/d0ea4dadeed975f03770e470956bc3c340e9ba2d/plugins/dsh/src/host/local-runtime.ts#L190-L210)

受理与执行区分。

<details>
<summary>查看原文（21行）</summary>

```text
  /** Acceptance is returned early; the complete admitted workflow remains tracked until execution settles. */
  submitInstall(request: NativeOperationRequest, prepare: () => Promise<PreparedNativeInstall>): Promise<NativeOperation | undefined> {
    const receipt = Promise.withResolvers<NativeOperation | undefined>();
    const input = { ...request, parameters: { ...request.parameters } };
    const workflow = this.call(async runtime => {
      let prepared: PreparedNativeInstall | undefined;
      const accepted = await runtime.acceptInstall(input, async () => {
        this.assertWritableHost();
        const result = await prepare();
        prepared = { acceptance: structuredClone(result.acceptance), execution: { ...result.execution } };
        return prepared.acceptance;
      });
      receipt.resolve(accepted);
      // A retry found in durable state does not replay work or reinterpret expired references.
      if (!accepted || !prepared || accepted.phase !== 'accepted') return;
      const execution = { ...prepared.execution, operationId: accepted.operationId, ownerId: input.ownerId };
      await this.executeAccepted(accepted, () => runtime.executeInstall(execution));
    });
    // Before acceptance this rejects the caller. After acceptance, the durable operation owns the outcome.
    void workflow.catch(error => receipt.reject(error));
    return receipt.promise;
```

</details>

**依据 3 · 源码核查**：[plugins/dsh/src/host/skill-availability.ts:70-95](https://github.com/iflytek/skillhub/blob/d0ea4dadeed975f03770e470956bc3c340e9ba2d/plugins/dsh/src/host/skill-availability.ts#L70-L95)

发现胜者和完整性独立于安装受理。

<details>
<summary>查看原文（26行）</summary>

```text
    if (!reader?.snapshot) { result.reason = 'snapshot-unavailable'; return result; }
    const snapshot = await read(() => reader.snapshot!());
    if (!snapshot.complete) { result.reason = 'snapshot-incomplete'; return result; }
    const winner = await read(() => reader.get(name!));
    const finalSnapshot = await read(() => reader.snapshot!());
    const finalWinner = await read(() => reader.get(name!));
    if (!finalSnapshot.complete || !isDeepStrictEqual(snapshot, finalSnapshot) || !isDeepStrictEqual(winner, finalWinner)) {
      result.reason = 'observation-changed'; return result;
    }
    if (managed && !isDeepStrictEqual(baseline, await read(managed.baseline))) {
      result.integrity = 'unknown'; result.reason = 'observation-changed'; return result;
    }
    if (!winner) {
      if (snapshot.skills.some(skill => skill.name === name)) { result.reason = 'definition-unverified'; return result; }
      result.discovery = 'not-discovered'; result.reason = 'not-discovered'; return result;
    }
    if (winner.name !== name || !snapshot.skills.some(skill => skill.name === name)) { result.reason = 'observation-changed'; return result; }
    if (managed && expected) {
      if (winner.path !== expected.path || winner.resourceBase?.kind !== 'directory' || winner.resourceBase.path !== managed.directory) {
        result.discovery = 'shadowed'; result.reason = 'same-name-winner'; return result;
      }
      if (!sameDshSkill(winner, expected, managed.directory)) { result.reason = 'definition-changed'; return result; }
    }
    result.discovery = 'winner';
    result.invocation = { userInvocable: winner.invocation.userInvocable, modelInvocable: winner.invocation.modelInvocable };
    if (!managed || result.integrity === 'verified') result.reason = 'observed';
```

</details>

#### 缺口

- 无真实工作区的最小完成时间及误用率对照。
  **影响**：未证明日常迁移更省人力。
  **进一步探讨**：用同一公开候选和合成同名样本，固定工作区按各阶段记录。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
