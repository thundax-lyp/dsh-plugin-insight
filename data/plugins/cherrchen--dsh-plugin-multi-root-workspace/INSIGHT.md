# Multi-root Workspace

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[4ac82da](https://github.com/cherrchen/dsh-plugin-multi-root-workspace/tree/4ac82da12248122a3176e1c04378e24c370a48ce)

<!-- BEGIN META -->
[![GitHub ★ 41](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=41&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/cherrchen/dsh-plugin-multi-root-workspace) [![npm 30d 6,538](https://img.shields.io/static/v1?label=npm+30d&message=6%2C538&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@dsh-electron/dsh-plugin-multi-root-workspace) [![最新发布 2026-12-14](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-14&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@dsh-electron/dsh-plugin-multi-root-workspace)
<!-- END META -->

> **功能**：在一个 DSH 会话登记多个项目目录，按目录配置只读、读写或继承权限。

> **亮点**：把目录清单接入文件操作和沙箱范围，在同一会话维护不同目录的访问级别。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：固定读写根可在只读会话中保持可写，其他插件自启进程也需另行确认。[Q02](#research-q02)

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
  - [Q01 · 在前端会话里参考同级接口仓库，需要复制目录吗？](#detail-section-11)
  - [Q02 · 会话设为只读时，额外目录一定不可写吗？](#detail-section-12)
  - [Q03 · 什么时候值得替换基础服务？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：前端开发者要参考同级接口仓库，同时把修改限定在已授权项目。

分别打开仓库更容易维持原有隔离，需要手工传递上下文。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 用户命令 | 管理附加根 | 需要登记服务 |
| 界面 | 显示并调整目录 | 依赖宿主客户端 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH | 必需 | 替换基础服务 | 可能加载失败 |
| 本地目录和登记服务 | 必需 | 解析额外范围 | 额外写入受限 |
| 网页面板 | 可选 | 查看清单 | 改用命令 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 部署 | 核对版本并重启 | 确认提供方可用 |
| 登记 | 添加只读参考目录 | 核对实际级别 |
| 收尾 | 移除登记 | 复查范围 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 安装 | 本地资源费用未知 | 安排重启 | 适配耗时未测 |
| 维护 | 目录检查开销未知 | 逐根复核权限 | 随项目数量变化 |
| 恢复 | 停机成本未知 | 恢复原配置 | 重启耗时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 范围 | 固定和继承分开计算 | 各系统实际效果 |
| 撤回 | 能移除登记 | 在途任务影响 |

> **思考**：固定读写根可在只读会话中保持可写，其他插件自启进程也需另行确认。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把目录清单接入文件操作和沙箱范围，在同一会话维护不同目录的访问级别。[Q01](#research-q01) [Q02](#research-q02)

授权状态不可用时缩减额外写入范围，文件操作还会复查路径。替换基础服务需要版本核对。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

固定读写根可在只读会话中保持可写，其他插件自启进程也需另行确认。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

先在兼容环境添加只读样例目录，不能确认有效范围时恢复原配置和分会话操作。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核对本地根的授权计算和提供方实现，未实测系统沙箱。

- 已检查：作者 README、包清单、源码路径 README.md、src/index.ts、cordis.patch.yml、src/command.ts、src/contract.ts、src/scope.ts、src/fs.ts、src/sandbox.ts、src/compat.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：只研究本地多根和正常授权流程，未验证远端或各平台效果。
- 下一步：核对主根、附加路径、实际权限、变更记录及移除后的列表。

**分析版本**

- **仓库**：[cherrchen/dsh-plugin-multi-root-workspace](https://github.com/cherrchen/dsh-plugin-multi-root-workspace)
- **版本号**：0.1.28（[固定提交 4ac82da](https://github.com/cherrchen/dsh-plugin-multi-root-workspace/tree/4ac82da12248122a3176e1c04378e24c370a48ce)）
- **版本日期**：2026-12-14（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

同时展示登记与当前有效权限，观察跨仓操作前的权限误判是否减少。[Q03](#research-q03)

核对主根、附加路径、实际权限、变更记录及移除后的列表。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 222 | 36997 | — | — | 1087271 |
| .mjs | source | 65 | 13000 | 10252 | 2155 | — |
| .cjs | source | 1 | 318 | 314 | 4 | — |
| .ts | source | 268 | 71890 | 53030 | 14847 | — |
| .tsx | source | 37 | 13166 | 10005 | 2641 | — |
| .ts | test | 237 | 68452 | 59305 | 4312 | — |
| .tsx | test | 22 | 12972 | 10778 | 1204 | — |
| .mjs | test | 5 | 936 | 856 | 38 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/cherrchen/dsh-plugin-multi-root-workspace/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=2&color=737b86&logo=github)](https://github.com/cherrchen/dsh-plugin-multi-root-workspace/issues?q=is%3Aissue+created%3A2026-11-17T12%3A21%3A53.800Z..2026-12-17T12%3A21%3A53.800Z) [![近30天关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/cherrchen/dsh-plugin-multi-root-workspace/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T12%3A21%3A53.800Z..2026-12-17T12%3A21%3A53.800Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：前端项目需要参考同级接口仓库时，如何在一个会话中控制额外目录的写入范围？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 在前端会话里参考同级接口仓库，需要复制目录吗？

**研究主题**：场景与需求、依赖、兼容与流程、功能与机制

#### 完整回答

插件把额外目录登记到主根下。裸包入口为空，实际由补丁停用宿主原有文件和沙箱提供方，插入对应子模块。用户可从命令或工作区目录面板添加路径、别名和访问级别，变更后重新取得根列表。只需参考接口时先显式选择只读，完成后移除登记并核对列表，两个仓库仍各自管理。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:20-23](https://github.com/cherrchen/dsh-plugin-multi-root-workspace/blob/4ac82da12248122a3176e1c04378e24c370a48ce/README.md#L20-L23)

作者描述跨仓项目

```text
并非所有项目都是 monorepo。一个开发项目往往由多个独立 Git 仓库组成，跨仓库干活原本得反复换会话。同类工具早已支持在一个工作区添加多个文件夹，本插件把同样的能力带给 DSH：把其他仓库登记为附加根，并按需设为只读、读写或跟随会话当前的权限，Agent 即可在授权范围内读写。

- **沿用原生工具**：在本地工作区，Agent 照旧使用原生 `read` / `write` / `edit` / `bash`，只是多了几个可访问的目录。
- **权限真正生效**：每个附加根可以设为只读、读写，或跟随当前会话的权限；限制由系统沙箱实际执行，而不是靠提示词提醒模型。Agent 的文件操作和 bash 命令适用同一套授权；由其他插件自行启动的进程不在这一保证内。
```

**依据 2 · 源码核查**：[src/index.ts:113-113](https://github.com/cherrchen/dsh-plugin-multi-root-workspace/blob/4ac82da12248122a3176e1c04378e24c370a48ce/src/index.ts#L113-L113)

空入口

```text
export function apply(): void {}
```

**依据 3 · 源码核查**：[cordis.patch.yml:30-52](https://github.com/cherrchen/dsh-plugin-multi-root-workspace/blob/4ac82da12248122a3176e1c04378e24c370a48ce/cordis.patch.yml#L30-L52)

实际替换位置

<details>
<summary>查看原文（23行）</summary>

```text
- id: fs-sandbox
  disabled: true
- id: sandbox
  disabled: true
- insert:
    # The compatibility gate comes first, and every widened-authority row
    # below injects `multiRootCompat`. If the installed DSH release is not on
    # this plugin's allowlist, this row throws and none of them start, rather
    # than widening a sandbox profile whose shape was never verified (ADR-0009).
    - id: multi-root-compat
      name: '@dsh-electron/dsh-plugin-multi-root-workspace/compat'
    # The two PROVIDER rows deliberately do NOT inject the gate: their widening
    # is scope-driven, and the gated registry can never populate the scope on a
    # refused installation, so they degenerate to the upstream providers. They
    # MUST keep serving: upstream `fs-sandbox`/`sandbox` are already disabled
    # above, so holding `ctx.fs`/`ctx.sandbox` back would take `ctx.shell`,
    # `permissionPresets` and every confining tool down with them — a refused
    # gate would brick the profile instead of degrading to "plugin not
    # installed" (ADR-0009).
    - id: multi-root-fs
      name: '@dsh-electron/dsh-plugin-multi-root-workspace/fs'
    - id: multi-root-sandbox
      name: '@dsh-electron/dsh-plugin-multi-root-workspace/sandbox'
```

</details>

**依据 4 · 源码核查**：[src/command.ts:237-247](https://github.com/cherrchen/dsh-plugin-multi-root-workspace/blob/4ac82da12248122a3176e1c04378e24c370a48ce/src/command.ts#L237-L247)

用户命令

<details>
<summary>查看原文（11行）</summary>

```text
  ctx.commands.register({
    name: COMMAND_NAME,
    description: 'List, add, remove, alias, or reveal the additional workspace roots of this session, or isolate DSH profile imports',
    input: { hint: '[list|add [path] [--inherit|--read-only|--read-write]|remove <n|path>|alias <n|path> [name]|alias-id <n|path> <id>|skills <n|path> on|off|access <n|path> <level>|reveal <n|path>|isolate-profiles [--apply]|help]' },
    handler: async invocation => await runCommand(ctx, invocation, config),
  })
  ctx.commands.register({
    name: ADD_COMMAND_NAME,
    description: `Add an additional workspace root (alias for /${COMMAND_NAME} add)`,
    input: { hint: '[absolute path] [--inherit|--read-only|--read-write]' },
    handler: async invocation => await runCommand(ctx, {
```

</details>

**依据 5 · 源码核查**：[src/command.ts:1242-1272](https://github.com/cherrchen/dsh-plugin-multi-root-workspace/blob/4ac82da12248122a3176e1c04378e24c370a48ce/src/command.ts#L1242-L1272)

增改与移除

<details>
<summary>查看原文（31行）</summary>

```text
      case 'list':
        return { ok: true, value: await rootsViewOf(ctx, registry, primaryRoot, request) }
      case 'add': {
        if (request.path === undefined || request.path === '') {
          throw new RootValidationError('missing', 'a directory path is required')
        }
        await registry.add(primaryRoot, {
          path: request.path,
          ...(request.alias === undefined ? {} : { alias: request.alias }),
          ...(request.access === undefined ? {} : { access: request.access }),
        })
        return { ok: true, value: await rootsViewOf(ctx, registry, primaryRoot, request) }
      }
      case 'setSkillsEnabled':
        if (request.skillsEnabled === undefined) throw new RootValidationError('invalid-ref', 'skillsEnabled is required')
        await registry.setSkillsEnabled(primaryRoot, requireEntry(request), request.skillsEnabled)
        return { ok: true, value: await rootsViewOf(ctx, registry, primaryRoot, request) }
      case 'setAliasId':
        if (request.aliasId === undefined) throw new RootValidationError('invalid-alias-id', 'aliasId is required')
        await registry.setAliasId(primaryRoot, requireEntry(request), request.aliasId)
        return { ok: true, value: await rootsViewOf(ctx, registry, primaryRoot, request) }
      case 'setAccess': {
        if (request.access === undefined) {
          throw new RootValidationError('invalid-ref', 'an access level is required')
        }
        await registry.setAccess(primaryRoot, requireEntry(request), request.access)
        return { ok: true, value: await rootsViewOf(ctx, registry, primaryRoot, request) }
      }
      case 'remove':
        await registry.removeAt(primaryRoot, requireEntry(request))
        return { ok: true, value: await rootsViewOf(ctx, registry, primaryRoot, request) }
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 会话设为只读时，额外目录一定不可写吗？

**研究主题**：工程质量与复用、缺陷与关键质疑、功能与机制

#### 完整回答

只有继承模式跟随会话转换，固定读写根仍可保留写权限。范围服务再结合工具限制和明确获批的单次完整访问判断。登记权限不可用时不给额外写入范围，文件层还会核对路径与目录是否仍有效。沙箱层按平台处理允许和拒绝集合。不要把某个会话标签当成全部根的最终权限，也不能假定其他插件自行启动的进程受同样约束。

#### 证据与依据

**依据 1 · 源码核查**：[src/contract.ts:124-127](https://github.com/cherrchen/dsh-plugin-multi-root-workspace/blob/4ac82da12248122a3176e1c04378e24c370a48ce/src/contract.ts#L124-L127)

固定与继承的差异

```text
export function effectiveRootAccess(access: RootAccess, mode: WorkspaceMode): EffectiveRootAccess {
  if (access !== 'inherit') return access
  return mode === 'danger-full-access' ? 'full-access' : mode === 'workspace-write' ? 'read-write' : 'read-only'
}
```

**依据 2 · 源码核查**：[src/scope.ts:892-908](https://github.com/cherrchen/dsh-plugin-multi-root-workspace/blob/4ac82da12248122a3176e1c04378e24c370a48ce/src/scope.ts#L892-L908)

计算实际范围

<details>
<summary>查看原文（17行）</summary>

```text
    const override = authority !== 'unavailable'
      && mode === 'danger-full-access'
      && toolCapStore.getStore()?.approvedFullAccess === true
    const writable = capped && !override || authority === 'unavailable'
      ? []
      : roots.filter(root => override || effectivelyWritable(mode, root.access)).map(root => root.path)
    // Use the recorded spelling, never re-resolve it into a replacement grant.
    // A disappeared directory must not become writable merely because it left
    // membership; explicit removal is what withdraws the negative boundary.
    // Deny wins over the primary root too: a record whose recorded grant now
    // coincides with the current primary target keeps its restriction.
    // `baseDenied` is computed from the standing rules — the override empties
    // the published deny set but the pre-override set is what the protected
    // home boundary keys on below.
    const baseDenied = registered.filter(root => typeof root.recordedPath === 'string'
      && root.recordedPath !== ''
      && (capped || !effectivelyWritable(mode, root.access)))
```

</details>

**依据 3 · 源码核查**：[src/fs.ts:169-179](https://github.com/cherrchen/dsh-plugin-multi-root-workspace/blob/4ac82da12248122a3176e1c04378e24c370a48ce/src/fs.ts#L169-L179)

失权降级和目录复查

<details>
<summary>查看原文（11行）</summary>

```text
  private rootsFor(policy: SandboxExecutionPolicy, scope: FilesystemScope): string[] {
    // Unknown registrations may deny any shared temp subtree. Only the primary
    // root is provably disjoint from this primary's additional registrations.
    if (scope.authority === 'unavailable') return policy.mode === 'read-only' ? [] : [scope.primaryRoot]
    const roots = writableRoots(policy)
    for (const root of scope.writableRoots) {
      // Admission permits in-flight effects, never following a replaced path.
      try { if (canonicalPath(root) !== root || !statSync(root).isDirectory()) continue } catch { continue }
      if (!roots.includes(root)) roots.push(root)
    }
    return roots
```

</details>

**依据 4 · 源码核查**：[src/sandbox.ts:141-162](https://github.com/cherrchen/dsh-plugin-multi-root-workspace/blob/4ac82da12248122a3176e1c04378e24c370a48ce/src/sandbox.ts#L141-L162)

按平台调整约束

<details>
<summary>查看原文（22行）</summary>

```text
    const writable = scope.writableRoots
    const denied = scope.deniedRoots
    if (writable.length === 0 && (denied.length === 0 || policy.mode === 'read-only')) return confined

    try {
      const shape = splitConfined(confined.argv, argv)
      if (shape.dialect === 'windows-acl') {
        // The cross-check parameter is the workspace the UPSTREAM profile was
        // built for: the effective policy root. The Registry identity stays on
        // `scope.primaryRoot`; only the profile expects the moved spelling.
        return { ...confined, argv: [...widenWindowsProfile(shape.profileArgs, writable, denied, canonicalPath(policy.workspaceRoot)), '--', ...argv] }
      }
      const widened = policy.mode === 'workspace-write'
        ? widenProfileArgs(shape.dialect, shape.profileArgs, policy, writable)
        : graftProfileArgs(shape.dialect, shape.profileArgs, writable)
      const profileArgs = denyProfileArgs(shape.dialect, widened, denied)
      return { ...confined, argv: [...profileArgs, '--', ...argv] }
    } catch (error: unknown) {
      if (!(error instanceof DialectUnrecognizedError)) throw error
      throw new SandboxUnavailableError(
        policy.mode,
        `multi-root workspace: cannot apply the additional workspace roots (writable: [${writable.join(', ')}], `
```

</details>

**依据 5 · 作者声明**：[README.md:23-23](https://github.com/cherrchen/dsh-plugin-multi-root-workspace/blob/4ac82da12248122a3176e1c04378e24c370a48ce/README.md#L23-L23)

作者限定外部进程范围

```text
- **权限真正生效**：每个附加根可以设为只读、读写，或跟随当前会话的权限；限制由系统沙箱实际执行，而不是靠提示词提醒模型。Agent 的文件操作和 bash 命令适用同一套授权；由其他插件自行启动的进程不在这一保证内。
```

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 什么时候值得替换基础服务？

**研究主题**：采用判断、效果与总成本、贡献与相对优势、新假设与验证

#### 完整回答

需要反复对照接口和实现时，同一会话可减少复制资料和切换上下文。代价是检查宿主版本、重启及逐根维护授权。若兼容检查报错，应恢复原配置并重启，改用独立会话。可在每个目录旁并列标明登记级别和当前有效权限，让用户预测样例目录可否修改，比较误判次数和核对时间。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:235-235](https://github.com/cherrchen/dsh-plugin-multi-root-workspace/blob/4ac82da12248122a3176e1c04378e24c370a48ce/README.md#L235-L235)

作者要求重启

```text
安装或启用后需要重启 DeepSeek Harness 应用：Desktop 完全退出（含托盘图标）后重新打开，Web 重启 `dsh web` 进程。在运行中的应用里热启用本插件，可能报 `fs` / `sandbox` 重复注册；重启后即可正常加载。
```

**依据 2 · 源码核查**：[src/compat.ts:117-131](https://github.com/cherrchen/dsh-plugin-multi-root-workspace/blob/4ac82da12248122a3176e1c04378e24c370a48ce/src/compat.ts#L117-L131)

兼容性报错条件

<details>
<summary>查看原文（15行）</summary>

```text
 * @throws {DshCompatUnsupportedError} when refusing to run.
 */
export function assertSupportedInstallation(
  report: CompatReport,
  enforcement: CompatEnforcement,
): string | undefined {
  if (report.verdict === 'supported') return undefined
  // `warn` relaxes exactly one verdict: a coherent installation on a release
  // the allowlist does not name yet — the only thing the upgrade lane probes.
  // `mixed` and `incomplete` describe an installation the contract cannot judge
  // at all (one half of the sandbox may have been verified against a shape the
  // other half no longer produces, or a required package is absent), so they
  // are refused in either mode.
  if (enforcement === 'enforce' || report.verdict !== 'unsupported') throw new DshCompatUnsupportedError(report)
  return `${report.message}\n\nProceeding anyway because ${COMPAT_ENFORCEMENT_ENV}=warn. `
```

</details>

**依据 3 · 源码核查**：[src/scope.ts:299-303](https://github.com/cherrchen/dsh-plugin-multi-root-workspace/blob/4ac82da12248122a3176e1c04378e24c370a48ce/src/scope.ts#L299-L303)

只读模式下的额外说明

```text
    const overrideNote = readable.length > 0 || cappedTools.length > 0 || options.toolAccessInvalid === true
      ? ESCALATION_OVERRIDE_NOTE : ''
    let text = `Current DSH workspace roots: ${JSON.stringify(writable)} are additional roots that stay writable even in read-only mode`
    if (readable.length > 0) text += `, and ${JSON.stringify(readable)} are readable additional roots`
    return prefix + text + ' of this session\'s workspace; everything else is read-only.' + capNote + overrideNote
```

#### 缺口

- 未在不同系统上实测约束
  **影响**：不能承诺平台一致性
  **进一步探讨**：用隔离样本比对根列表与宿主许可记录

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
