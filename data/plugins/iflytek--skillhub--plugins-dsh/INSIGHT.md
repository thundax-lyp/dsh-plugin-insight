# SkillHub DSH

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[1a78464](https://github.com/iflytek/skillhub/tree/1a78464cf3686a2e8f063ea4ae29fe42bcd4b9bd/plugins/dsh)

<!-- BEGIN META -->
[![GitHub ★ 5,514](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=5%2C514&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/iflytek/skillhub) [![npm 30d 3,117](https://img.shields.io/static/v1?label=npm+30d&message=3%2C117&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@astron-team/skillhub-dsh) [![最新发布 2026-11-25](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-25&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@astron-team/skillhub-dsh)
<!-- END META -->

> **功能**：在 DSH 中查看技能版本，管理本地安装并核对当前会话的发现结果。

> **亮点**：[Q01](#research-q01) 同一会话可确认候选并查看实际发现的胜者

> **主要限制**：[Q02](#research-q02) 本地运行兼容和远端账号权限需分别核实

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
  - [Q01 · 在 DSH 整理技能候选，比网页搜索和手装多做什么？](#detail-section-11)
  - [Q02 · 新增账号空间与原有本地操作分别受什么条件控制？](#detail-section-12)
  - [Q03 · 什么时候值得在当前会话试用，怎样退回？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 反复评审和使用项目技能

网页找包，手工核对和复制

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 界面 | 版本预览与账号空间 | 注册表权限与本地写入兼容分别判定 |
| 模型工具 | 宿主技能搜索和管理 | 注册表权限与本地写入兼容分别判定 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 目标 DSH Host、Client 与 Node | 是 | 宿主注册、诊断及本地写入 | 保留人工审阅 |
| 授权 SkillHub 账号与注册表 | 账号空间需要 | 核对本人的空间与技能 | 仅使用已选公开来源 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 观察 | 只用一个审阅过的测试候选比较预览与最终文件 | 与旧路径结果一致 |
| 退出 | 使用低权限测试会话确认预览版本和实际发现内容 | 原流程可继续 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 授权测试候选和单一项目测试位置 | 环境核对和对照 | 实际投入未测 |
| 退出 | 核发现及实际版本后，按项目备份回退 | 恢复及核对 | 实际耗时未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 实际增量 | 同一会话可确认候选并查看实际发现的胜者 | 任务收益及频率 |
| 退出 | 源码路径可查 | 实测恢复成本 |

> **思考**：[Q02](#research-q02) 本地运行兼容和远端账号权限需分别核实

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 同一会话可确认候选并查看实际发现的胜者

注册表版本预览、宿主管理确认及实际发现诊断

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 本地运行兼容和远端账号权限需分别核实

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 使用低权限测试会话确认预览版本和实际发现内容

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查，真实宿主及用户任务未验。

- 已检查：作者 README、包清单、源码路径 plugins/dsh/package.json、plugins/dsh/src/client/account-space.tsx、plugins/dsh/src/host/account-registry.ts、plugins/dsh/src/host/index.ts、plugins/dsh/src/host/runtime-compatibility.ts、plugins/dsh/src/host/skill-availability.ts 及固定范围 inventory；组件：plugins/dsh。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根插件的正常授权使用。
- 下一步：仅固定源码静读。

**分析版本**

- **仓库**：[iflytek/skillhub](https://github.com/iflytek/skillhub)
- **版本号**：0.7.0（[固定提交 1a78464](https://github.com/iflytek/skillhub/tree/1a78464cf3686a2e8f063ea4ae29fe42bcd4b9bd)）
- **版本日期**：2026-12-02（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 在受管来源内可减少同名或版本误认

仅固定源码静读。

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
| .ts | source | 67 | 6486 | 5899 | 210 | — |
| .tsx | source | 47 | 5621 | 5430 | 74 | — |
| .ts | test | 97 | 9833 | 9220 | 236 | — |
| .tsx | test | 22 | 1628 | 1530 | 32 | — |
| .mjs | test | 82 | 7987 | 7847 | 107 | — |
| .md | test | 1 | 556 | — | — | 19154 |

</details>

**活跃度**

[![Issue 未关闭 33](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=33&color=737b86&logo=github)](https://github.com/iflytek/skillhub/issues?q=is%3Aissue+is%3Aopen)

暂未获取：近30天新建、近30天关闭。

统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：对照成功稿 b8e9668733e6a139ce4770f2f8ee7d8fe66fd946 Q01–Q03 与本版 1a78464cf3686a2e8f063ea4ae29fe42bcd4b9bd。新版增账号空间和注册表交互（account-space、account-registry），兼容约束换代（runtime-compatibility）。Q01 保留版本预览；Q02 区分新增远端账号操作和原本地确认；Q03 保留同名胜者及试用判断。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 在 DSH 整理技能候选，比网页搜索和手装多做什么？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

宿主登记技能查找和管理。用户打开候选后，固定详情引用定位清单及预览内容，文件必须来自该清单。这样可在原会话核对候选，但无法据此认定注册表预览和最终安装文件逐字节相同，仍要检查来源与版本。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/dsh/src/host/index.ts:506-530](https://github.com/iflytek/skillhub/blob/1a78464cf3686a2e8f063ea4ae29fe42bcd4b9bd/plugins/dsh/src/host/index.ts#L506-L530)

版本级文件清单及可预览项

<details>
<summary>查看原文（25行）</summary>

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

  @Remote
  async listReviews(detailToken: string, page: number, signal: AbortSignal): Promise<ReviewPage> {
    const detail = this.readDetail(detailToken, 'reviews');
    return this.readSource(detail.sourceRevision, signal,
      (registry, signal) => registry.reviews(detail.skillId, page, 20, signal));
```

</details>

**依据 2 · 源码核查**：[plugins/dsh/src/host/index.ts:136-146](https://github.com/iflytek/skillhub/blob/1a78464cf3686a2e8f063ea4ae29fe42bcd4b9bd/plugins/dsh/src/host/index.ts#L136-L146)

宿主注册搜索和管理工具

<details>
<summary>查看原文（11行）</summary>

```text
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
    ctx.effect(() => () => { this.lifetime.abort(); for (const scan of this.installedUpdateScans.values()) scan.close(); this.pendingConversationInstalls.clear(); this.pendingConversationChoices.clear(); this.managementRequests.clear(); this.managementConfirmations.clear(); this.details.clear(); this.capabilities.clear(); this.selections.clear(); this.installationTargets.clear(); this.packageImports.clear(); this.packagePreviewBytes = 0; this.upgradePlans.clear(); this.changes.clear(); this.resets.clear(); this.changeBackups.clear(); this.removalPlans.clear(); this.togglePlans.clear(); });
```

</details>

#### 缺口

- 最终安装内容与同标识预览的逐字节匹配
  **影响**：影响审阅能否约束最终执行
  **进一步探讨**：只用一个审阅过的测试候选比较预览与最终文件

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 新增账号空间与原有本地操作分别受什么条件控制？

**研究主题**：工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

新版账号空间可用已授权帐号查名下技能和团队，也提供需用户处理的远端变更界面。远端权限受注册表和当前账号作用域限制，不能用本地安装权限推断。对已生成的本地会话管理计划，确认后回读会话和运行条件，重复操作可回已有受理结果；受理仍不等于写入成功。Node 版本按候选宿主基线分段，否则禁止本地写入。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/dsh/src/host/index.ts:2075-2094](https://github.com/iflytek/skillhub/blob/1a78464cf3686a2e8f063ea4ae29fe42bcd4b9bd/plugins/dsh/src/host/index.ts#L2075-L2094)

确认后检查会话和当前运行条件

<details>
<summary>查看原文（20行）</summary>

```text
  private async confirmManagementForAgent(agentId: string, confirmationRef: string, confirmed: boolean, signal: AbortSignal): Promise<ConversationManagementResult> {
    const entry = this.managementConfirmations.get(confirmationRef);
    const agent = this.ctx.get('agents')?.get(SessionId(agentId));
    if (!entry || !agent || entry.agent !== agent || entry.runtime !== this.localRuntime
      || entry.context.sessionId !== agentId || agent.session.header.cwd !== entry.context.cwd) {
      throw new RemoteError('skillhub/context-stale', 'Confirmation expired.', { retryable: false });
    }
    // Once submitted, retries return the same durable operation, even when the old itemKey has changed.
    if (entry.execution) return entry.execution;
    if (entry.view.status === 'cancelled') return entry.view;
    if (entry.attempted) {
      const previous = await entry.runtime.findPlanOperation({ hostInstanceId: entry.runtime.getStatus().hostInstanceId!,
        ownerId: agentId, requestKey: entry.requestKey, mode: 'retry', parameters: { planId: entry.planId } });
      if (previous) { entry.view = { ...entry.view, status: 'accepted', operation: previous, reason: 'accepted' }; return entry.view; }
    }
    this.assertSource(entry.sourceRevision);
    signal.throwIfAborted();
    if (!confirmed) { entry.view = { ...entry.view, status: 'cancelled', reason: 'cancelled' }; return entry.view; }
    entry.execution = (async () => {
      await this.readInstalledItem(entry.sourceRevision, entry.view.item.itemKey, signal, agentId);
```

</details>

**依据 2 · 源码核查**：[plugins/dsh/src/host/runtime-compatibility.ts:7-13](https://github.com/iflytek/skillhub/blob/1a78464cf3686a2e8f063ea4ae29fe42bcd4b9bd/plugins/dsh/src/host/runtime-compatibility.ts#L7-L13)

Node 版本约束及拒绝本地写入

```text
export const nodeRuntimeRange = '>=24.2.0';

export function assertNodeRuntime(version = process.versions.node, release?: string): void {
  const minimum = release && admitsDshVersion(release) && gte(release, '0.2.2-0') ? '24.9.0' : '24.2.0';
  if (!isSemanticVersion(version) || prerelease(version) !== null || !gte(version, minimum)) {
    throw new Error('Node runtime baseline does not match; local writes are disabled.');
  }
```

**依据 3 · 源码核查**：[plugins/dsh/src/client/account-space.tsx:46-56](https://github.com/iflytek/skillhub/blob/1a78464cf3686a2e8f063ea4ae29fe42bcd4b9bd/plugins/dsh/src/client/account-space.tsx#L46-L56)

有意操作到远端账号管理

<details>
<summary>查看原文（11行）</summary>

```text
    if (!action) throw new Error('请先选择操作。');
    const signal = new AbortController().signal;
    if (action.type === 'delete') return valueOf(await remote.deleteAccountSkill(revision, ns, action.skill.id, action.skill.slug, signal));
    if (!canManage) throw new Error('当前角色不能管理成员。');
    let command: MemberMutation;
    if (action.type === 'add' && selected) command = { action: 'add', userId: selected.userId, role };
    else if (action.type === 'role') command = { action: 'role', userId: action.member.userId, role };
    else if (action.type === 'remove') command = { action: 'remove', userId: action.member.userId };
    else throw new Error('请先选择成员。');
    return valueOf(await remote.changeAccountMember(revision, ns, command, signal));
  }, onSuccess: () => {
```

</details>

**依据 4 · 源码核查**：[plugins/dsh/src/host/account-registry.ts:60-76](https://github.com/iflytek/skillhub/blob/1a78464cf3686a2e8f063ea4ae29fe42bcd4b9bd/plugins/dsh/src/host/account-registry.ts#L60-L76)

用户账号的空间与团队接口

<details>
<summary>查看原文（17行）</summary>

```text
export class AccountRegistry {
  constructor(private readonly registry: RegistryAdapter) {}
  whoami(signal: AbortSignal) { return this.registry.accountJson('/api/cli/v1/auth/whoami', identity, signal); }
  namespaces(signal: AbortSignal) { return this.registry.accountJson('/api/v1/me/namespaces', z.array(namespace), signal); }
  owned(ns: string, number: number, search: string, signal: AbortSignal) {
    const params = new URLSearchParams({ namespace: ns, filter: 'all', q: search, page: String(number), size: '20' });
    return this.registry.accountJson('/api/v1/me/skills?' + params, page(owned, number), signal);
  }
  team(ns: string, cursor: string, signal: AbortSignal) {
    const params = new URLSearchParams({ limit: '20', ...(cursor ? { cursor } : {}) });
    return this.registry.accountJson('/api/cli/v1/namespaces/' + segment(ns) + '/skills?' + params, z.object({
      items: z.array(z.object({ namespace: text, slug: text, version: text, versionId: id })).max(20), nextCursor: z.string().nullish().transform(v => v ?? null),
    }), signal);
  }
  members(ns: string, number: number, signal: AbortSignal) {
    return this.registry.accountJson('/api/v1/namespaces/' + segment(ns) + '/members?page=' + number + '&size=20', page(member, number), signal);
  }
```

</details>

#### 缺口

- 远端服务的具体角色权限及真实宿主兼容
  **影响**：决定在共享项目或远端空间可做哪些管理
  **进一步探讨**：用专有测试账号核只读详情，并在项目测试位置检查一次本地诊断

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 什么时候值得在当前会话试用，怎样退回？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

建议频繁评审同一批技能的 DSH 用户先观察。相较浏览器选包和手动复制，它可在会话内按候选版本预览，再通过发现诊断核实际同名胜者；本地管理的结果仍要读终态。若来源、版本或当前发现结果不一致，保留备份并回到人工审阅的单一项目位置。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/dsh/src/host/index.ts:506-530](https://github.com/iflytek/skillhub/blob/1a78464cf3686a2e8f063ea4ae29fe42bcd4b9bd/plugins/dsh/src/host/index.ts#L506-L530)

版本级文件清单及可预览项

<details>
<summary>查看原文（25行）</summary>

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

  @Remote
  async listReviews(detailToken: string, page: number, signal: AbortSignal): Promise<ReviewPage> {
    const detail = this.readDetail(detailToken, 'reviews');
    return this.readSource(detail.sourceRevision, signal,
      (registry, signal) => registry.reviews(detail.skillId, page, 20, signal));
```

</details>

**依据 2 · 源码核查**：[plugins/dsh/src/host/index.ts:2075-2094](https://github.com/iflytek/skillhub/blob/1a78464cf3686a2e8f063ea4ae29fe42bcd4b9bd/plugins/dsh/src/host/index.ts#L2075-L2094)

确认后检查会话和当前运行条件

<details>
<summary>查看原文（20行）</summary>

```text
  private async confirmManagementForAgent(agentId: string, confirmationRef: string, confirmed: boolean, signal: AbortSignal): Promise<ConversationManagementResult> {
    const entry = this.managementConfirmations.get(confirmationRef);
    const agent = this.ctx.get('agents')?.get(SessionId(agentId));
    if (!entry || !agent || entry.agent !== agent || entry.runtime !== this.localRuntime
      || entry.context.sessionId !== agentId || agent.session.header.cwd !== entry.context.cwd) {
      throw new RemoteError('skillhub/context-stale', 'Confirmation expired.', { retryable: false });
    }
    // Once submitted, retries return the same durable operation, even when the old itemKey has changed.
    if (entry.execution) return entry.execution;
    if (entry.view.status === 'cancelled') return entry.view;
    if (entry.attempted) {
      const previous = await entry.runtime.findPlanOperation({ hostInstanceId: entry.runtime.getStatus().hostInstanceId!,
        ownerId: agentId, requestKey: entry.requestKey, mode: 'retry', parameters: { planId: entry.planId } });
      if (previous) { entry.view = { ...entry.view, status: 'accepted', operation: previous, reason: 'accepted' }; return entry.view; }
    }
    this.assertSource(entry.sourceRevision);
    signal.throwIfAborted();
    if (!confirmed) { entry.view = { ...entry.view, status: 'cancelled', reason: 'cancelled' }; return entry.view; }
    entry.execution = (async () => {
      await this.readInstalledItem(entry.sourceRevision, entry.view.item.itemKey, signal, agentId);
```

</details>

**依据 3 · 源码核查**：[plugins/dsh/src/host/skill-availability.ts:68-96](https://github.com/iflytek/skillhub/blob/1a78464cf3686a2e8f063ea4ae29fe42bcd4b9bd/plugins/dsh/src/host/skill-availability.ts#L68-L96)

诊断实际同名胜者和能力

<details>
<summary>查看原文（29行）</summary>

```text
    if (!name || name.length > 128 || !skillNamePattern.test(name)) { result.reason = 'definition-unverified'; return result; }
    result.name = name;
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
    return result;
```

</details>

#### 缺口

- 真实工作区中权限、生效和回退
  **影响**：影响出现同名覆盖时的误用成本
  **进一步探讨**：使用低权限测试会话确认预览版本和实际发现内容

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
