# fnOS DSH 桌面适配

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[024d318](https://github.com/FNOSP/fnos-dsh/tree/024d318405be23ee6cd5ab1ba4c2295b82c0546b/plugins/dsh-fnos-plugin)

<!-- BEGIN META -->
[![GitHub ★ 127](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=127&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/FNOSP/fnos-dsh) [![npm 30d 17,457](https://img.shields.io/static/v1?label=npm+30d&message=17%2C457&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@tnnevol/dsh-fnos) [![最新发布 2026-12-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@tnnevol/dsh-fnos)
<!-- END META -->

> **功能**：把 DSH 产物打开、NAS 目录和主题操作接入 fnOS 宿主界面。

> **亮点**：把会话产物和原生打开接起来，固定版增加语言并调整主题宿主分支。[Q01](#research-q01) [Q03](#research-q03)

> **主要限制**：共享 NAS 的实际用户隔离取决于网关和用户 ACL，应用目录兜底不足以证明隔离。[Q03](#research-q03)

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
  - [Q01 · fnOS 上反复审阅 DSH 产物可省哪些切换？](#detail-section-11)
  - [Q02 · 会话产物怎样被解析为可打开的路径？](#detail-section-12)
  - [Q03 · 目录授权和主题恢复依赖哪些服务？](#detail-section-13)
  - [Q04 · 怎样检验采用条件并退回原 fnOS？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：fnOS 单用户空间内反复审阅 DSH 产物并切换文件视图。

用原生文件管理器人工找会话产物。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 产物打开 | 从会话交给系统 | 路径与权限均要通过 |
| 主题 | 跟随受支持的宿主 | 独立浏览器路径不同 |
| 目录列表 | 显示可用 NAS 空间 | 需核网关用户授权 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 与 Node | 必需 | 加载组件 | 回原 Web 与文件管理器 |
| fnOS SDK | 打开必需 | 显示和定位 | 改用原系统 |
| 可信网关及 ACL | 权限必需 | 过滤 NAS 路径 | 共享场景暂停 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 隔离单用户和非敏感文件 | 先确认系统权限 |
| 试用 | 分别核允许和拒绝 | 有授权回执 |
| 退出 | 撤插件并确认主题 | 回原管理器 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 现有 NAS 资源 | 核隔离和版本 | 未实测 |
| 持续 | 原宿主维护 | 升级后复核权限 | 不能仅看主题正常 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 打开 | 已有会话坐标可接 SDK | 时效未测 |
| 权限 | 代码包含独立检查和退回 | 共享隔离未验证 |

> **思考**：共享 NAS 的实际用户隔离取决于网关和用户 ACL，应用目录兜底不足以证明隔离。[Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把会话产物和原生打开接起来，固定版增加语言并调整主题宿主分支。[Q01](#research-q01) [Q03](#research-q03)

工作区路径映射验证和 SDK 打开分开，主题使用独立监听。

<a id="detail-section-5"></a>

### 1.4 主要限制

共享 NAS 的实际用户隔离取决于网关和用户 ACL，应用目录兜底不足以证明隔离。[Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

以隔离单用户场景观察，真实隔离确认前避免用于共享环境。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

仅固定源码，fnOS、DSH 和网关未运行。

- 已检查：作者 README、包清单、源码路径 plugins/dsh-fnos-plugin/src/client/index.ts、plugins/dsh-fnos-plugin/src/client/services/present-open.ts、plugins/dsh-fnos-plugin/src/host/presented-open.ts、plugins/dsh-fnos-plugin/src/host/authorized-directories.ts、plugins/dsh-fnos-plugin/src/client/services/theme-bridge.ts、plugins/dsh-fnos-plugin/package.json 及固定范围 inventory；组件：plugins/dsh-fnos-plugin。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：只研究固定子包和实际浏览器入口。
- 下一步：单用户隔离目录内核开启、拒绝与恢复。

**分析版本**

- **仓库**：[FNOSP/fnos-dsh](https://github.com/FNOSP/fnos-dsh)
- **版本号**：8.3.32（[固定提交 024d318](https://github.com/FNOSP/fnos-dsh/tree/024d318405be23ee6cd5ab1ba4c2295b82c0546b)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

对照入口、允许/拒绝与卸载主题，检验能否减少打开时间而保住边界。[Q04](#research-q04)

单用户隔离目录内核开启、拒绝与恢复。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 1 | 22 | — | — | 216 |
| .ts | source | 100 | 18698 | 11953 | 5645 | — |
| .tsx | source | 28 | 8346 | 4863 | 3209 | — |
| .ts | test | 63 | 13290 | 8614 | 3327 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-02），可前往 [GitHub Issues](https://github.com/FNOSP/fnos-dsh/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：复核 fnOS DSH 产物打开、目录权限以及新增语言和主题兼容。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · fnOS 上反复审阅 DSH 产物可省哪些切换？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

在 fnOS DSH 工作区，经常需要查看代理生成文件的维护者可用会话内入口交给 fnOS 文件 SDK，减少复制路径和另开文件界面。新固定源码还注册更多界面语言，并补工具入口与会话操作。脱离宿主桥的浏览器不具备同样 SDK 条件，原生文件管理器继续作为对照。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/dsh-fnos-plugin/src/client/index.ts:117-123](https://github.com/FNOSP/fnos-dsh/blob/024d318405be23ee6cd5ab1ba4c2295b82c0546b/plugins/dsh-fnos-plugin/src/client/index.ts#L117-L123)

新增多语言字典注册。

```text
  ctx.effect(() => ctx.locale.register(namespace, { zh, en }), 'dsh-fnos: locale')
  // FNOS-045：先补齐可选语言（已存在则跳过，六个插件可能都想注册同一批 id），
  // 再登记本插件命名空间的各语言字典。
  ctx.effect(() => ensurePluginLanguages(ctx), 'dsh-fnos: language pack')
  ctx.effect(
    () => registerPluginDictionaries(ctx, namespace, { ja, ko, de, fr, es, it, ru }),
    'dsh-fnos: locale dictionaries',
```

**依据 2 · 源码核查**：[plugins/dsh-fnos-plugin/src/client/index.ts:184-188](https://github.com/FNOSP/fnos-dsh/blob/024d318405be23ee6cd5ab1ba4c2295b82c0546b/plugins/dsh-fnos-plugin/src/client/index.ts#L184-L188)

在适配环境启用产物打开。

```text
   *
   * 能力差异留在各组件内部处理（standalone 没有宿主桥，授权类改走 openAppAuth）。
   */
  if (isFnosHosted()) {
    ctx.effect(() => installFnosPresentedOpen(createTrimApp), 'dsh-fnos: presented-file opener')
```

**依据 3 · 源码核查**：[plugins/dsh-fnos-plugin/src/client/services/present-open.ts:78-87](https://github.com/FNOSP/fnos-dsh/blob/024d318405be23ee6cd5ab1ba4c2295b82c0546b/plugins/dsh-fnos-plugin/src/client/services/present-open.ts#L78-L87)

解析完成后转给 fnOS SDK。

<details>
<summary>查看原文（10行）</summary>

```text
  const value = await resolved.json().catch(() => undefined) as FnosPresentedPathResolveResponse | undefined
  if (value === undefined || typeof value.path !== 'string' || value.path.length === 0) return unavailableResponse()

  // 无宿主桥时明确失败（503），而不是让 SDK 抛一个对用户无意义的桥接错误。
  if (!fnosHostBridgeAvailable()) return unavailableResponse(503)

  const sdk = createSdk()
  await sdk.ready()
  if (action === 'reveal') await sdk.openFileManager(value.path)
  else await sdk.openFile(value.path)
```

</details>

#### 缺口

- 不同宿主界面未打开
  **影响**：入口出现和 SDK 成功不同
  **进一步探讨**：以自己的无敏感文件核打开及回原界面

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 会话产物怎样被解析为可打开的路径？

**研究主题**：功能与机制、工程质量与复用、依赖、兼容与流程

#### 完整回答

客户端提交已有会话的产物坐标，宿主从原事件找对应产物，走该会话工作区服务读取元数据，检查宿主路径映射往返一致。浏览器随后使用 SDK 打开或定位。任一宿主服务缺席、事件无产物、映射不可验证时不能当作成功。路径可解析和当前用户能打开应分别核对。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/dsh-fnos-plugin/src/host/presented-open.ts:91-117](https://github.com/FNOSP/fnos-dsh/blob/024d318405be23ee6cd5ab1ba4c2295b82c0546b/plugins/dsh-fnos-plugin/src/host/presented-open.ts#L91-L117)

会话事件来源、工作区边界和可验证映射。

<details>
<summary>查看原文（27行）</summary>

```text
export async function resolvePresentedPath(ctx: Context, request: FnosPresentedPathResolveRequest, signal: AbortSignal): Promise<string> {
  const sessionQuery = ctx.get('sessionQuery') as SessionQueryLike | undefined
  const workspaceFiles = ctx.get('workspaceFiles') as WorkspaceFilesLike | undefined
  const fs = ctx.get('fs') as FsLike | undefined
  const sandboxPolicy = ctx.get('sandboxPolicy') as SandboxPolicyLike | undefined
  if (sessionQuery === undefined || workspaceFiles === undefined || fs === undefined || sandboxPolicy === undefined) {
    throw new Error('fnOS presented-path resolver services are unavailable')
  }

  const window = await sessionQuery.readEvent({
    sessionId: request.sessionId,
    seq: request.seq,
    before: 0,
    after: 0,
  }, signal)
  const relativePath = presentedPathOf(window.target, request.index)
  if (relativePath === undefined) throw Object.assign(new Error('Presented file not found in this Session result.'), { code: 'not-found' })

  const workspaceRoot = typeof window.session.cwd === 'string' && window.session.cwd.length > 0
    ? window.session.cwd
    : sandboxPolicy.workspaceRoot
  const { absolutePath } = await workspaceFiles.stat({ sessionId: request.sessionId, workspaceRoot }, relativePath, signal)
  const mapped = fs.processPathFromHostPath(absolutePath)
  if (mapped === undefined || fs.processPath(await fs.resolve(mapped, { signal })) !== absolutePath) {
    throw Object.assign(new Error('Presented file has no verified Host path.'), { code: 'unverified' })
  }
  return absolutePath
```

</details>

**依据 2 · 源码核查**：[plugins/dsh-fnos-plugin/src/client/services/present-open.ts:78-87](https://github.com/FNOSP/fnos-dsh/blob/024d318405be23ee6cd5ab1ba4c2295b82c0546b/plugins/dsh-fnos-plugin/src/client/services/present-open.ts#L78-L87)

客户端交给系统 SDK。

<details>
<summary>查看原文（10行）</summary>

```text
  const value = await resolved.json().catch(() => undefined) as FnosPresentedPathResolveResponse | undefined
  if (value === undefined || typeof value.path !== 'string' || value.path.length === 0) return unavailableResponse()

  // 无宿主桥时明确失败（503），而不是让 SDK 抛一个对用户无意义的桥接错误。
  if (!fnosHostBridgeAvailable()) return unavailableResponse(503)

  const sdk = createSdk()
  await sdk.ready()
  if (action === 'reveal') await sdk.openFileManager(value.path)
  else await sdk.openFile(value.path)
```

</details>

#### 缺口

- NAS 挂载及非容器路径未测
  **影响**：可见产物可能打不开
  **进一步探讨**：独立核环境映射、系统可见性与允许权限

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 目录授权和主题恢复依赖哪些服务？

**研究主题**：缺陷与关键质疑、工程质量与复用、功能与机制

#### 完整回答

目录权限依赖 fnOS 网关提供可信用户上下文和 NAS ACL。固定代码区分当前用户检查和应用目录范围，ACL 查询异常时存在应用范围退回，因此不足以凭插件源码确认共享 NAS 的用户隔离。主题是独立生命周期。新代码只跳过独立浏览器桥接，原生移动宿主可取系统主题，使用代际约束和清理移除监听。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/dsh-fnos-plugin/src/host/authorized-directories.ts:315-322](https://github.com/FNOSP/fnos-dsh/blob/024d318405be23ee6cd5ab1ba4c2295b82c0546b/plugins/dsh-fnos-plugin/src/host/authorized-directories.ts#L315-L322)

注释说明用户 ACL 与应用目录区分。

```text
 * Check the current gateway user instead of treating an application ACL root
 * as proof that every user can read every child path.
 *
 * Direct localhost development requests do not carry a NAS user header. In
 * that case the real process-level fs check remains the only meaningful check
 * and the fnOS `openFile()` bridge is still the final host-side operation.
 */
export const checkCurrentUserAcl: UserAclChecker = async (req, paths, fallbackRoots = []) => {
```

**依据 2 · 源码核查**：[plugins/dsh-fnos-plugin/src/host/authorized-directories.ts:335-351](https://github.com/FNOSP/fnos-dsh/blob/024d318405be23ee6cd5ab1ba4c2295b82c0546b/plugins/dsh-fnos-plugin/src/host/authorized-directories.ts#L335-L351)

查询错误可回到应用侧范围。

<details>
<summary>查看原文（17行）</summary>

```text
    console.warn('[dsh-fnos] unable to check current fnOS user ACL', error)
    // The fnOS runtime already supplies the paths visible to the application
    // through its environment. This is also the source used by the workspace
    // card when the shared-access API is unavailable. Keep the picker usable
    // during that same degraded state, but retain the application root and
    // filesystem checks instead of treating every path as readable.
    const declaredRoots = mergeAuthorizedPaths(
      fallbackRoots,
      accessiblePathsFromEnvironment(),
      dataSharePathsFromEnvironment(),
      defaultApplicationPathsFromEnvironment(),
    )
    if (declaredRoots.length > 0) {
      const readable = normalizedPaths.filter(path => isPathWithinAuthorizedDirectory(path, declaredRoots))
      console.warn('[dsh-fnos] using fnOS declared paths because the current-user ACL query failed')
      return { available: true, readable: new Set(readable) }
    }
```

</details>

**依据 3 · 源码核查**：[plugins/dsh-fnos-plugin/src/client/services/theme-bridge.ts:73-97](https://github.com/FNOSP/fnos-dsh/blob/024d318405be23ee6cd5ab1ba4c2295b82c0546b/plugins/dsh-fnos-plugin/src/client/services/theme-bridge.ts#L73-L97)

主题桥启停与代际控制。

<details>
<summary>查看原文（25行）</summary>

```text
      if (sdk.isWeb && sdk.isStandaloneWeb) {
        if (generation === connectionGeneration) connectionStarted = false
        return () => {}
      }

      const config = await sdk.getPlatformConfig()
      if (generation !== connectionGeneration) return () => {}
      setTheme(themeFromConfig(config))

      const handleThemeEvent = (...values: unknown[]): void => {
        if (generation === connectionGeneration) setTheme(...values)
      }
      await sdk.$on('os/theme', handleThemeEvent)
      if (generation !== connectionGeneration) {
        await sdk.$off('os/theme', handleThemeEvent)
        return () => {}
      }

      connectionStop = async () => {
        if (connectionStop === null) return
        connectionStop = null
        connectionStarted = false
        connectionGeneration += 1
        await sdk.$off('os/theme', handleThemeEvent)
      }
```

</details>

#### 缺口

- 网关身份、ACL 和主题实际恢复未测
  **影响**：隔离和视觉状态要现场验证
  **进一步探讨**：只用经授权测试身份和隔离素材核预期结果

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样检验采用条件并退回原 fnOS？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

选一个非生产单用户目录，以已允许文件和一条明确不允许的样本验收。分别核入口、原生打开、权限拒绝和主题复原。版本固定最低 Node 并指定 DSH 预发布版，需计入升级及网关复核时间。路径或隔离失败时停用插件，撤回临时 fnOS 目录许可，回原生文件管理器。若出现越权可见或卸载后状态异常，就推翻此次采用条件。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/dsh-fnos-plugin/package.json:42-55](https://github.com/FNOSP/fnos-dsh/blob/024d318405be23ee6cd5ab1ba4c2295b82c0546b/plugins/dsh-fnos-plugin/package.json#L42-L55)

声明宿主版本和分发范围。

<details>
<summary>查看原文（14行）</summary>

```text
  "main": "lib/index.js",
  "types": "lib/index.d.ts",
  "icon": "icon.png",
  "files": [
    "README.md",
    "compatibility.json",
    "cordis.patch.yml",
    "icon.png",
    "lib",
    "locale"
  ],
  "engines": {
    "node": ">=24.9.0",
    "dsh": "0.2.2-rc.5"
```

</details>

**依据 2 · 源码核查**：[plugins/dsh-fnos-plugin/src/client/services/theme-bridge.ts:91-97](https://github.com/FNOSP/fnos-dsh/blob/024d318405be23ee6cd5ab1ba4c2295b82c0546b/plugins/dsh-fnos-plugin/src/client/services/theme-bridge.ts#L91-L97)

主题桥可停止。

```text
      connectionStop = async () => {
        if (connectionStop === null) return
        connectionStop = null
        connectionStarted = false
        connectionGeneration += 1
        await sdk.$off('os/theme', handleThemeEvent)
      }
```

**依据 3 · 源码核查**：[plugins/dsh-fnos-plugin/src/host/presented-open.ts:106-117](https://github.com/FNOSP/fnos-dsh/blob/024d318405be23ee6cd5ab1ba4c2295b82c0546b/plugins/dsh-fnos-plugin/src/host/presented-open.ts#L106-L117)

临时试验可核成功与不可验证分支。

<details>
<summary>查看原文（12行）</summary>

```text
  const relativePath = presentedPathOf(window.target, request.index)
  if (relativePath === undefined) throw Object.assign(new Error('Presented file not found in this Session result.'), { code: 'not-found' })

  const workspaceRoot = typeof window.session.cwd === 'string' && window.session.cwd.length > 0
    ? window.session.cwd
    : sandboxPolicy.workspaceRoot
  const { absolutePath } = await workspaceFiles.stat({ sessionId: request.sessionId, workspaceRoot }, relativePath, signal)
  const mapped = fs.processPathFromHostPath(absolutePath)
  if (mapped === undefined || fs.processPath(await fs.resolve(mapped, { signal })) !== absolutePath) {
    throw Object.assign(new Error('Presented file has no verified Host path.'), { code: 'unverified' })
  }
  return absolutePath
```

</details>

#### 缺口

- 单机及共享环境均无独立验收
  **影响**：只建议隔离观察
  **进一步探讨**：保留原配置和验收结果供对照

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
