# DSH Multi-Tenant Projects

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[77dfd9e](https://github.com/king-bcolor/dsh-multi-tenant-projects/tree/77dfd9e67240d48e159d1886dd9a29d9cebf5425)

<!-- BEGIN META -->
[![GitHub ★ 29](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=29&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/king-bcolor/dsh-multi-tenant-projects)
<!-- END META -->

> **功能**：为 DSH 增加项目、用户、工作区关联及会话视图，并提供管理入口。

> **亮点**：[Q01](#research-q01) 把用户目录与项目记录组合。[Q02](#research-q02) 由用户目录投影会话和标题。

> **主要限制**：[Q03](#research-q03) 受限 UI 和可选预设不提供租户硬隔离，也不能据此承诺所有宿主路径权限一致。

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
  - [Q01 · 可信团队在同一个 DSH 环境能如何区分项目和用户？](#detail-section-11)
  - [Q02 · 插件自己的管理接口和会话投影分别执行什么检查？](#detail-section-12)
  - [Q03 · 会话权限预设和显示限制能否直接保证租户隔离？](#detail-section-13)
  - [Q04 · 在什么情况下值得用它替代手工工作区安排？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：可信团队希望在同一 DSH 实例按项目整理用户和会话，并说明实际目录归属。

原生工作区与管理员手工安排，要求严格隔离时由独立执行环境承担。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 项目与用户 | 组织可信队友的目录 | 项目内容对应同一主机目录 |
| 会话视图 | 默认展示对应工作区 | 仅负责当前视图，宿主权限另行控制 |
| 权限预设 | 统一默认工作模式 | 依赖宿主服务且不构成租户隔离 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| DSH Web Server | 必需 | 加载项目管理 | 无插件入口 |
| SessionQuery | 会话投影需要 | 收集工作区会话 | 部分视图不可用 |
| 外部强隔离 | 非可信环境必需 | 控制真实进程与数据 | 不提供该用法 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 绑定 | 管理员核对合成项目和目录 | 实际位置明确 |
| 回查 | 用户核对会话、目录和有效权限 | 不符时回原生工作区 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次 | Host 与项目目录 | 核对用户范围 | 工时未知 |
| 持续 | 宿主资源 | 更新用户、查看路由和权限 | 维护时间未知 |
| 恢复 | 独立环境或原目录 | 清点可见数据和权限 | 成本未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 工作区组织 | 有项目和用户映射 | 多人持续效果 |
| 访问控制 | 本插件的身份及角色检查 | 宿主、工具与进程隔离 |

> **思考**：[Q03](#research-q03) 受限 UI 和可选预设不提供租户硬隔离，也不能据此承诺所有宿主路径权限一致。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 把用户目录与项目记录组合。[Q02](#research-q02) 由用户目录投影会话和标题。

管理路由和浏览器展示分开，SessionQuery 缺失有退化。权限预设依赖 Host 服务。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 受限 UI 和可选预设不提供租户硬隔离，也不能据此承诺所有宿主路径权限一致。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先观察可信团队的合成项目。严格权限由宿主和执行环境承担，范围不清时退回原生安排。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持项目、用户和查询视图。实际隔离、故障回收和运维代价未验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、src/service.ts、src/client/index.tsx、src/http.ts、src/index.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包、Workspace、HTTP 身份及权限预设，聚焦防护与正常使用。
- 下一步：未执行、部署、发起请求或演示绕过。

**分析版本**

- **仓库**：[king-bcolor/dsh-multi-tenant-projects](https://github.com/king-bcolor/dsh-multi-tenant-projects)
- **版本号**：0.1.0（[固定提交 77dfd9e](https://github.com/king-bcolor/dsh-multi-tenant-projects/tree/77dfd9e67240d48e159d1886dd9a29d9cebf5425)）
- **版本日期**：2026-08-16（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 对照同任务，验证组织视图是否减少可信队友的目录和会话核对。

未执行、部署、发起请求或演示绕过。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 2 | 2470 | 2085 | 471 | — |
| .md | source | 2 | 230 | — | — | 2521 |
| .ts | source | 20 | 2200 | 1598 | 439 | — |
| .tsx | source | 4 | 1036 | 735 | 227 | — |
| .ts | test | 14 | 1451 | 1240 | 72 | — |
| .tsx | test | 3 | 629 | 546 | 31 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-01），可前往 [GitHub Issues](https://github.com/king-bcolor/dsh-multi-tenant-projects/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查可信团队的项目和用户组织能力、会话投影、Host 权限覆盖与正式隔离的差距。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 可信团队在同一个 DSH 环境能如何区分项目和用户？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

管理员可把项目绑定到实际工作目录，为项目下的用户创建独立工作区条目。实现为主机上的实体目录及指向项目内容的链接，创建后记录用户和工作区关系。Web 客户端有登录、管理页及普通用户工作区视图。相较人工配置目录，可快速把会话和可见工作区整理到同一入口。链接意味着项目内容共享，不能把各用户目录称为独立文件副本。合格结果是身份、可见会话和实际目录一致。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:3-5](https://github.com/king-bcolor/dsh-multi-tenant-projects/blob/77dfd9e67240d48e159d1886dd9a29d9cebf5425/cordis.patch.yml#L3-L5)

真实挂载入口。

```text
- insert:
    - id: projects
      name: 'dsh-multi-tenant-projects'
```

**依据 2 · 源码核查**：[src/service.ts:101-120](https://github.com/king-bcolor/dsh-multi-tenant-projects/blob/77dfd9e67240d48e159d1886dd9a29d9cebf5425/src/service.ts#L101-L120)

项目可创建或绑定目录。

<details>
<summary>查看原文（20行）</summary>

```text
  async createProject(name: string, workspacePath?: string): Promise<ProjectRecord> {
    const s = slug(name)
    if (await this.deps.repo.get('projects', s)) throw new Error(`项目 ${s} 已存在`)
    let wsPath: string
    if (workspacePath !== undefined && workspacePath !== '') {
      if (!isAbsolute(workspacePath)) throw new Error('绑定的工作区路径必须是绝对路径')
      wsPath = resolve(workspacePath)
      if (!(await this.deps.fs.exists(wsPath))) throw new Error(`绑定的工作区目录不存在: ${wsPath}`)
    } else {
      wsPath = projectWorkspacePath(this.deps.root, name)
      await this.deps.fs.mkdir(wsPath)
    }
    const record: ProjectRecord = {
      slug: s,
      name,
      workspacePath: wsPath,
      createdAt: this.deps.now(),
    }
    await this.deps.repo.put('projects', s, record)
    return record
```

</details>

**依据 3 · 源码核查**：[src/service.ts:123-164](https://github.com/king-bcolor/dsh-multi-tenant-projects/blob/77dfd9e67240d48e159d1886dd9a29d9cebf5425/src/service.ts#L123-L164)

用户工作区、项目链接和记录。

<details>
<summary>查看原文（42行）</summary>

```text
  /** Create a one-shot user with a symlinked workspace + AGENTS.md. */
  async createUser(projectName: string, userName: string, password: string): Promise<UserRecord> {
    const projectSlug = slug(projectName)
    const project = (await this.deps.repo.get('projects', projectSlug)) as
      | ProjectRecord
      | undefined
    if (!project) throw new Error(`项目 ${projectSlug} 不存在`)
    const userSlug = slug(userName)
    const key = userKey(projectSlug, userSlug)
    if (await this.deps.repo.get('users', key)) {
      throw new Error(`用户 ${userSlug} 已存在于项目 ${projectSlug}`)
    }
    const entries = await this.deps.fs.readdir(project.workspacePath).catch(() => [] as string[])
    const plan = planUserWorkspace({
      root: this.deps.root,
      projectName,
      userName,
      projectWorkspacePath: project.workspacePath,
      projectEntries: entries,
      reserved: ['AGENTS.md'],
    })
    await this.deps.fs.mkdir(plan.userWorkspacePath)
    for (const link of plan.symlinks) await this.deps.fs.symlink(link.targetPath, link.linkPath)
    await this.deps.fs.writeFile(
      `${plan.userWorkspacePath}/AGENTS.md`,
      renderAgentsMd({
        userName,
        projectName,
        customRules: this.deps.agentsRules,
      }),
    )
    const record: UserRecord = {
      slug: key,
      name: userName,
      projectSlug,
      role: 'user',
      passwordHash: hashPassword(password),
      status: 'active',
      workspacePath: plan.userWorkspacePath,
      createdAt: this.deps.now(),
    }
    await this.deps.repo.put('users', key, record)
```

</details>

**依据 4 · 源码核查**：[src/client/index.tsx:160-176](https://github.com/king-bcolor/dsh-multi-tenant-projects/blob/77dfd9e67240d48e159d1886dd9a29d9cebf5425/src/client/index.tsx#L160-L176)

宿主登录和管理界面。

<details>
<summary>查看原文（17行）</summary>

```text
  // Login gate on the frame-wide floating layer (list kind, additive id).
  ctx.slots.inject('shell.overlay', () => ctx.slots.register(
    { name: 'shell.overlay', id: 'projects-auth-gate', order: 0, locale: 'projects' },
    AuthGateEntry,
  ))

  // Admin console as a settings page (nav label follows the active locale).
  ctx.slots.inject('settings.section', () => ctx.slots.register(
    {
      name: 'settings.section',
      id: 'projects-admin',
      order: 200,
      locale: 'projects',
      label: () => ctx.locale.bind('projects')('section.title'),
    },
    AdminSectionEntry,
  ))
```

</details>

#### 缺口

- 未核验多人配置中的目录可见性和最终写入行为
  **影响**：影响试用的便利性，不能作隔离承诺
  **进一步探讨**：只在受信合成环境对照原生工作区与用户显示

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 插件自己的管理接口和会话投影分别执行什么检查？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

插件接口根据身份要求查 Host 记录，对管理员路由进一步检验角色。用户会话入口从已认证用户的工作目录筛选，并尝试用持久标题观察补全列表。该查询限制的是本组件所处理的数据视图，不能证明 DSH 所有读写、工具和其他入口遵从同一检查。用户记录禁用会使该插件在重新核验时拒绝，活跃其他通道仍要宿主独立处理。

#### 证据与依据

**依据 1 · 源码核查**：[src/http.ts:193-210](https://github.com/king-bcolor/dsh-multi-tenant-projects/blob/77dfd9e67240d48e159d1886dd9a29d9cebf5425/src/http.ts#L193-L210)

按入口验证身份及管理角色。

<details>
<summary>查看原文（18行）</summary>

```text
export function createProjectsApi(deps: ApiDeps): (req: ApiRequest) => Promise<ApiResponse> {
  return async (req) => {
    const route = routes.find((r) => r.pattern.test(req.path))
    if (!route) return fail(404, 'not found')
    if (route.method !== req.method) return fail(405, 'method not allowed')
    let auth: { role: string; slug: string; cwd: string | null; projectSlug: string | null } | undefined
    if (route.user || route.admin) {
      if (!req.token) return fail(401, 'missing token')
      try {
        const user = await deps.service.authenticate(req.token)
        auth = { role: user.role, slug: user.slug, cwd: user.workspacePath, projectSlug: user.projectSlug ?? null }
      } catch (e) {
        return fail(401, (e as Error).message)
      }
      if (route.admin && auth.role !== 'admin') return fail(403, '需要管理员')
    }
    const m = req.path.match(route.pattern)!
    return route.handler(m, req, deps, auth ?? { role: 'anonymous', slug: '', cwd: null, projectSlug: null })
```

</details>

**依据 2 · 源码核查**：[src/http.ts:91-100](https://github.com/king-bcolor/dsh-multi-tenant-projects/blob/77dfd9e67240d48e159d1886dd9a29d9cebf5425/src/http.ts#L91-L100)

只用该用户的工作目录查询。

<details>
<summary>查看原文（10行）</summary>

```text
  {
    method: 'GET',
    pattern: /^\/my\/sessions$/,
    user: true,
    async handler(_m, _req, deps, auth) {
      if (!auth.cwd) return fail(400, '管理员没有用户工作区')
      if (!deps.sessionLister) return fail(501, 'sessionQuery 不可用')
      const sessions = await deps.sessionLister(auth.cwd)
      return json(200, { sessions })
    },
```

</details>

**依据 3 · 源码核查**：[src/index.ts:158-184](https://github.com/king-bcolor/dsh-multi-tenant-projects/blob/77dfd9e67240d48e159d1886dd9a29d9cebf5425/src/index.ts#L158-L184)

按 cwd 筛选并尽力补全标题。

<details>
<summary>查看原文（27行）</summary>

```text
  ctx.plugin({
    name: 'projects.sessions',
    inject: ['sessionQuery'],
    apply(sctx) {
      sessionLister = async (cwd) => {
        const rows = await sctx.sessionQuery.filterSessions([{ kind: 'cwd', values: [cwd] }])
        const base = rows.map((r) => ({
          id: r.header.id,
          live: r.live,
          persisted: r.persisted,
          title: (r.header as { title?: string } | undefined)?.title,
        }))
        // The stock client list RPC only carries titles of sessions whose
        // object layer is hot (opened once during this host lifetime); cold
        // sessions would fall back to the cwd directory name in the sidebar.
        // Fold the durable log-backed titles so every row is self-sufficient.
        try {
          const fold = (sctx as unknown as {
            sessionQuery: { readTitleSnapshots?(ids: readonly string[]): Promise<readonly TitleFoldObservation[]> }
          }).sessionQuery.readTitleSnapshots
          if (fold === undefined || base.length === 0) return base
          const observations = await fold.call(sctx.sessionQuery, base.map((r) => r.id))
          return applyTitleFold(base, observations)
        } catch (error) {
          ctx.logger.warn('projects: title fold 失败，列表保持原样（%s）', String(error))
          return base
        }
```

</details>

**依据 4 · 源码核查**：[src/service.ts:221-239](https://github.com/king-bcolor/dsh-multi-tenant-projects/blob/77dfd9e67240d48e159d1886dd9a29d9cebf5425/src/service.ts#L221-L239)

检查凭据有效期和用户禁用。

<details>
<summary>查看原文（19行）</summary>

```text
  /** Resolve a bearer token to its active user. Throws on any failure. */
  async authenticate(token: string): Promise<UserRecord> {
    const record = (await this.deps.repo.get('tokens', tokenFingerprint(token))) as
      | TokenRecord
      | undefined
    if (!record || record.revoked) throw new Error('token 无效')
    if (record.expiresAt <= this.deps.now()) throw new Error('token 已过期')
    const user = (await this.deps.repo.get('users', record.userSlug)) as UserRecord | undefined
    if (!user) throw new Error('token 指向的用户不存在')
    if (user.status === 'disabled') throw new Error('用户已被禁用')
    return user
  }

  /** Disable a user; their tokens die with them. */
  async disableUser(username: string): Promise<void> {
    const user = await this.resolveUser(username)
    user.status = 'disabled'
    await this.deps.repo.put('users', user.slug, user)
  }
```

</details>

#### 缺口

- 跨插件和宿主默认路由的一致权限未核查
  **影响**：不能作为租户安全边界
  **进一步探讨**：在隔离环境对照管理接口、普通用户视图和宿主权威权限状态

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 会话权限预设和显示限制能否直接保证租户隔离？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、工程质量与复用

#### 完整回答

Host 在用户会话创建时尝试钉住现有宿主许可预设，但依赖可用服务、当前工作目录和宿主提供同名预设。不具备预设时记录警告并不应用。客户端的受限显示和提示词有助于默认引导，不能限制实际操作系统身份。结合项目链接，实际可写范围应由 DSH 宿主和外部平台做硬性约束。此插件仅适合可信合作下的组织，不适合用来承诺对不可信用户隔离。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:232-245](https://github.com/king-bcolor/dsh-multi-tenant-projects/blob/77dfd9e67240d48e159d1886dd9a29d9cebf5425/src/index.ts#L232-L245)

明确是依赖宿主权限服务的可选模块。

<details>
<summary>查看原文（14行）</summary>

```text
  // Two host-side guards, both keyed on "this session's cwd bucket is a
  // project-user workspace":
  //  1. `session/created` → pin the session to workspace-write (the official
  //     permissionPresets service's own set() — idempotent, no-op when the
  //     deployment default already matches);
  //  2. `agent/created` → register a per-agent shadow of the `permission`
  //     command under that agent's scoped context (the official per-agent
  //     variant mechanism): queries report the locked preset, switches are
  //     refused. Admin/global sessions keep the stock command untouched.
  // Optional-inject: absent services simply leave the lock unarmed.
  ctx.plugin({
    name: 'projects.permissions',
    inject: ['commands', 'permissionPresets'],
    apply(sctx) {
```

</details>

**依据 2 · 源码核查**：[src/index.ts:280-310](https://github.com/king-bcolor/dsh-multi-tenant-projects/blob/77dfd9e67240d48e159d1886dd9a29d9cebf5425/src/index.ts#L280-L310)

判定目录、预设可用性和失败行为。

<details>
<summary>查看原文（31行）</summary>

```text
      const locked = (cwd: string | undefined): boolean => isProjectUserWorkspace(cwd, userPaths)

      /** Pin one freshly created session to the locked preset. */
      const pinSession = (session: unknown): void => {
        const cwd = (session as { header?: { cwd?: string } } | undefined)?.header?.cwd
        if (!locked(cwd)) return
        if (lockSupported === undefined) {
          lockSupported = presets.names?.includes(LOCKED_PRESET) ?? false
          if (!lockSupported) {
            sctx.logger.warn('projects: 部署未配置 %s 权限预设，普通用户权限锁定未生效', LOCKED_PRESET)
          }
        }
        if (!lockSupported) return
        try {
          presets.set(session, LOCKED_PRESET)
        } catch (error) {
          sctx.logger.warn('projects: 权限锁定失败（%s）', String(error))
        }
      }

      // Warm the cache, then keep it fresh (users get created at runtime).
      void refreshPaths()
      const refreshTimer = setInterval(() => { void refreshPaths() }, 5_000)
      sctx.effect(() => () => clearInterval(refreshTimer))

      const onSession = 'session/created'
      ;(sctx as unknown as {
        on(event: typeof onSession, listener: (session: unknown) => void): void
      }).on(onSession, (session) => {
        void refreshPaths().then(() => pinSession(session))
      })
```

</details>

**依据 3 · 源码核查**：[src/client/index.tsx:341-352](https://github.com/king-bcolor/dsh-multi-tenant-projects/blob/77dfd9e67240d48e159d1886dd9a29d9cebf5425/src/client/index.tsx#L341-L352)

仅覆盖用户视图中的部分槽位。

<details>
<summary>查看原文（12行）</summary>

```text
  shadowWhenUser('sidebar.workspaces', () => ctx.slots.register(
    { name: 'sidebar.workspaces', priority: -10, locale: 'projects' },
    RestrictedWorkspacesEntry,
  ))
  shadowWhenUser('sidebar.settings', () => ctx.slots.register(
    { name: 'sidebar.settings', priority: -10, locale: 'projects' },
    RestrictedSettingsEntry,
  ))
  shadowWhenUser('conversation.hero.workspace', () => ctx.slots.register(
    { name: 'conversation.hero.workspace', priority: -10, locale: 'projects' },
    RestrictedPickerEntry,
  ))
```

</details>

#### 缺口

- 无真实文件、进程和网络隔离验收
  **影响**：不可用于不可信租户或敏感数据场景
  **进一步探讨**：如需容纳不可信主体，先由维护者独立验证宿主租户隔离与最小权限

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 在什么情况下值得用它替代手工工作区安排？

**研究主题**：新假设与验证、采用判断、效果与总成本

#### 完整回答

在可信队友使用的低权限隔离环境中，用两个合成项目对照人工目录和插件映射。记录建项目、添加用户、回查会话标题和撤销后的人工步骤、错误归属发生率和修复耗时。待验证假设是视图组织减少手工交接，前提是独立宿主限制已经生效。若路径、角色或会话显示对不上，退回原生目录和独立宿主。资源费用与人工工时分别记录，不把一个实例共享推成可安全合并的部署收益。

#### 证据与依据

**依据 1 · 源码核查**：[src/service.ts:123-164](https://github.com/king-bcolor/dsh-multi-tenant-projects/blob/77dfd9e67240d48e159d1886dd9a29d9cebf5425/src/service.ts#L123-L164)

可对照的项目与用户创建过程。

<details>
<summary>查看原文（42行）</summary>

```text
  /** Create a one-shot user with a symlinked workspace + AGENTS.md. */
  async createUser(projectName: string, userName: string, password: string): Promise<UserRecord> {
    const projectSlug = slug(projectName)
    const project = (await this.deps.repo.get('projects', projectSlug)) as
      | ProjectRecord
      | undefined
    if (!project) throw new Error(`项目 ${projectSlug} 不存在`)
    const userSlug = slug(userName)
    const key = userKey(projectSlug, userSlug)
    if (await this.deps.repo.get('users', key)) {
      throw new Error(`用户 ${userSlug} 已存在于项目 ${projectSlug}`)
    }
    const entries = await this.deps.fs.readdir(project.workspacePath).catch(() => [] as string[])
    const plan = planUserWorkspace({
      root: this.deps.root,
      projectName,
      userName,
      projectWorkspacePath: project.workspacePath,
      projectEntries: entries,
      reserved: ['AGENTS.md'],
    })
    await this.deps.fs.mkdir(plan.userWorkspacePath)
    for (const link of plan.symlinks) await this.deps.fs.symlink(link.targetPath, link.linkPath)
    await this.deps.fs.writeFile(
      `${plan.userWorkspacePath}/AGENTS.md`,
      renderAgentsMd({
        userName,
        projectName,
        customRules: this.deps.agentsRules,
      }),
    )
    const record: UserRecord = {
      slug: key,
      name: userName,
      projectSlug,
      role: 'user',
      passwordHash: hashPassword(password),
      status: 'active',
      workspacePath: plan.userWorkspacePath,
      createdAt: this.deps.now(),
    }
    await this.deps.repo.put('users', key, record)
```

</details>

**依据 2 · 源码核查**：[src/index.ts:158-184](https://github.com/king-bcolor/dsh-multi-tenant-projects/blob/77dfd9e67240d48e159d1886dd9a29d9cebf5425/src/index.ts#L158-L184)

列表口径与标题降级。

<details>
<summary>查看原文（27行）</summary>

```text
  ctx.plugin({
    name: 'projects.sessions',
    inject: ['sessionQuery'],
    apply(sctx) {
      sessionLister = async (cwd) => {
        const rows = await sctx.sessionQuery.filterSessions([{ kind: 'cwd', values: [cwd] }])
        const base = rows.map((r) => ({
          id: r.header.id,
          live: r.live,
          persisted: r.persisted,
          title: (r.header as { title?: string } | undefined)?.title,
        }))
        // The stock client list RPC only carries titles of sessions whose
        // object layer is hot (opened once during this host lifetime); cold
        // sessions would fall back to the cwd directory name in the sidebar.
        // Fold the durable log-backed titles so every row is self-sufficient.
        try {
          const fold = (sctx as unknown as {
            sessionQuery: { readTitleSnapshots?(ids: readonly string[]): Promise<readonly TitleFoldObservation[]> }
          }).sessionQuery.readTitleSnapshots
          if (fold === undefined || base.length === 0) return base
          const observations = await fold.call(sctx.sessionQuery, base.map((r) => r.id))
          return applyTitleFold(base, observations)
        } catch (error) {
          ctx.logger.warn('projects: title fold 失败，列表保持原样（%s）', String(error))
          return base
        }
```

</details>

**依据 3 · 源码核查**：[src/index.ts:283-297](https://github.com/king-bcolor/dsh-multi-tenant-projects/blob/77dfd9e67240d48e159d1886dd9a29d9cebf5425/src/index.ts#L283-L297)

缺预设或锁定失败时的边界。

<details>
<summary>查看原文（15行）</summary>

```text
      const pinSession = (session: unknown): void => {
        const cwd = (session as { header?: { cwd?: string } } | undefined)?.header?.cwd
        if (!locked(cwd)) return
        if (lockSupported === undefined) {
          lockSupported = presets.names?.includes(LOCKED_PRESET) ?? false
          if (!lockSupported) {
            sctx.logger.warn('projects: 部署未配置 %s 权限预设，普通用户权限锁定未生效', LOCKED_PRESET)
          }
        }
        if (!lockSupported) return
        try {
          presets.set(session, LOCKED_PRESET)
        } catch (error) {
          sctx.logger.warn('projects: 权限锁定失败（%s）', String(error))
        }
```

</details>

#### 缺口

- 无团队耗时、运维成本和隔离结果
  **影响**：只能观察组织能力
  **进一步探讨**：先对照项目引导与宿主权限报告，再决定是否试用

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
