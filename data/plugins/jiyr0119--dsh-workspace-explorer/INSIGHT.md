# 文件检索

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[a41eda0](https://github.com/Jiyr0119/dsh-workspace-explorer/tree/a41eda0ab08db175e36fd417b97fdcbcd1144547)

<!-- BEGIN META -->
[![GitHub ★ 56](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=56&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Jiyr0119/dsh-workspace-explorer) [![npm 30d 1,880](https://img.shields.io/static/v1?label=npm+30d&message=1%2C880&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@jiyr0119/dsh-workspace-explorer) [![最新发布 2026-11-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@jiyr0119/dsh-workspace-explorer)
<!-- END META -->

> **功能**：在 DeepSeek Harness 会话侧栏浏览工作区，按名称或内容检索文件，并预览、引用或编辑文本。

> **亮点**：[Q01](#research-q01) 和 [Q02](#research-q02) 把内容命中与会话里的原生预览接起来。[Q03](#research-q03) 另有版本核对与保存后差异回看。

> **主要限制**：[Q02](#research-q02) 的有界搜索可能漏项，[Q03](#research-q03) 的版本检查与原子替换也需要验证实际外部编辑竞争。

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
  - [Q01 · 相对内置文件入口，谁需要单独的文件检索页？](#detail-section-11)
  - [Q02 · 内容命中是怎样得到的，什么时候会截断？](#detail-section-12)
  - [Q03 · 编辑如何减少覆盖外部修改，何时仍需回到编辑器？](#detail-section-13)
  - [Q04 · 哪些任务值得试，一项可验证改进是什么？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要在 DSH 对话中反复定位源码的开发者，可从侧栏把命中的文件带回当前会话。

内置文件入口足够处理偶发打开。外部编辑器适合复杂修改，命令行可直接搜索。插件减少反复跳转并把命中行交给会话。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

| 能力 | 用途 | 条件与边界 |
|---|---|---|
| 内容搜索 | 定位文本命中 | 宿主能力与结果上限 |
| 打开预览 | 查看命中行 | 继承平台格式范围 |
| 文本编辑 | 写回小修改并核对差异 | 冲突需切回编辑器 |

**流程与依赖**

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
|---|---|---|---|
| 匹配的 DSH 与侧栏资源服务 | 预览必需 | 挂载和预览 | 不能打开对应界面 |
| 许可工作区与子进程 service | 内容检索必需 | 扫描文本 | 返回范围或能力错误 |

#### 启动步骤

| 步骤 | 执行者与动作 | 判据 |
|---|---|---|
| 找文件 | 开发者在当前会话查名称或内容 | 资源行匹配预期 |
| 验收 | 在有版本控制的副本核对写回 | 差异可审阅，冲突时保留原工具 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 未知项 |
|---|---|---|---|
| 首次 | 宿主与包安装资源 | 核对版本与入口 | 时间未知 |
| 持续 | 本地检索与存储开销 | 检查截断和写回 | 性能未知 |
| 失败恢复 | 重新扫描或读文件 | 回原编辑器比对并恢复 | 频率未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 命中转预览 | 可带行号打开资源 | 格式覆盖和实际节时 |
| 文件写回 | 有状态检查与差异 | 并发结果 |

> **思考**：[Q02](#research-q02) 的有界搜索可能漏项，[Q03](#research-q03) 的版本检查与原子替换也需要验证实际外部编辑竞争。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 和 [Q02](#research-q02) 把内容命中与会话里的原生预览接起来。[Q03](#research-q03) 另有版本核对与保存后差异回看。

[Q02](#research-q02) 的取消和限额避免把无界扫描交给宿主。[Q03](#research-q03) 先检查目标，再原子替换并回报版本。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的有界搜索可能漏项，[Q03](#research-q03) 的版本检查与原子替换也需要验证实际外部编辑竞争。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 建议在可回滚的非关键项目用相同文件验证查找、行号和写回。冲突或截断反复发生时回原编辑器。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码确认了挂载、预览委托、有界搜索和写回机制。实际节时、并发结果及状态提示设想均未验证。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、src/index.ts、src/client/index.tsx、README.zh.md、src/host/remote.ts、src/host/search.ts、src/client/editor.tsx 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：只核固定插件入口、搜索、预览和编辑关键路径，未运行插件、宿主或测试。
- 下一步：在版本匹配的隔离工作区核对命中、实际行号和外部编辑冲突，区分可复现结果与作者截图。

**分析版本**

- **仓库**：[Jiyr0119/dsh-workspace-explorer](https://github.com/Jiyr0119/dsh-workspace-explorer)
- **版本号**：0.18.0（[固定提交 a41eda0](https://github.com/Jiyr0119/dsh-workspace-explorer/tree/a41eda0ab08db175e36fd417b97fdcbcd1144547)）
- **版本日期**：2026-11-30（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 提出提交时并列提示搜索根、会话根及读取版本，可检验它会不会减少误插与误保存。

在版本匹配的隔离工作区核对命中、实际行号和外部编辑冲突，区分可复现结果与作者截图。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 12 | 2022 | — | — | 32917 |
| .js | source | 7 | 8949 | 7992 | 1083 | — |
| .ts | source | 12 | 3970 | 2912 | 836 | — |
| .tsx | source | 2 | 3264 | 2630 | 503 | — |
| .ts | test | 14 | 2852 | 2418 | 152 | — |
| .tsx | test | 9 | 1194 | 900 | 169 | — |
| .mjs | source | 2 | 253 | 195 | 43 | — |

</details>

**活跃度**

[![近30天新建 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=2&color=737b86&logo=github)](https://github.com/Jiyr0119/dsh-workspace-explorer/issues?q=is%3Aissue+created%3A2026-10-31T07%3A40%3A10.738Z..2026-11-30T07%3A40%3A10.738Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Jiyr0119/dsh-workspace-explorer/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-10-31T07%3A40%3A10.738Z..2026-11-30T07%3A40%3A10.738Z)

暂未获取：Issue 未关闭。

统计日期：2026-11-30。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在 DSH 同一个会话中，工作区文件查找、引用与小改动能否减少来回切换，并保留可验证的写入边界？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 相对内置文件入口，谁需要单独的文件检索页？

**研究主题**：场景与需求、功能与机制、依赖、兼容与流程

#### 完整回答

反复向同一 DSH 会话引用源码的开发者可在侧栏选择目标文件和命中行，并回到会话继续操作。内置文件入口仍能打开文件，插件加的是面板内更贴当前会话的内容命中与编辑。固定包的补丁挂载远程服务，另有浏览器入口。设置里的会话头部按钮默认关闭。预览调用平台资源服务并带上行号，平台服务缺失时打开请求返回失败。平台既有查看器承担格式支持，不能从插件抽读推断任意格式可看。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:7-19](https://github.com/Jiyr0119/dsh-workspace-explorer/blob/a41eda0ab08db175e36fd417b97fdcbcd1144547/package.json#L7-L19)

宿主与客户端入口及兼容声明

<details>
<summary>查看原文（13行）</summary>

```text
  "main": "lib/index.js",
  "engines": {
    "dsh": ">=0.2.2-rc.5 <0.3.0-0"
  },
  "exports": {
    ".": {
      "types": "./lib/types/index.d.ts",
      "default": "./lib/index.js"
    },
    "./client": {
      "types": "./lib/types/client/index.d.ts",
      "default": "./lib/client.js"
    },
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:9-11](https://github.com/Jiyr0119/dsh-workspace-explorer/blob/a41eda0ab08db175e36fd417b97fdcbcd1144547/cordis.patch.yml#L9-L11)

根包挂载

```text
- insert:
    - id: workspace-explorer
      name: '@jiyr0119/dsh-workspace-explorer'
```

**依据 3 · 源码核查**：[src/index.ts:31-48](https://github.com/Jiyr0119/dsh-workspace-explorer/blob/a41eda0ab08db175e36fd417b97fdcbcd1144547/src/index.ts#L31-L48)

默认设置与远程服务

<details>
<summary>查看原文（18行）</summary>

```text
export const Config = z.object({
  hideNoise: z.boolean().default(true).volatile(),
  showSize: z.boolean().default(true).volatile(),
  refStyle: z.union(['relative', 'absolute']).default('relative').volatile(),
  width: z.union([320, 384, 480]).default(384).volatile(),
  headerEntry: z.boolean().default(false).volatile(),
})

export default {
  Config,
  /**
   * 挂载 `workspaceExplorer` Remote 服务。
   * @param ctx - 插件入口的 Cordis Context。
   */
  apply(ctx: Context): void {
    // Service 构造由 Cordis fiber 持有:插件卸载(HMR / 补丁热更)时服务随之注销,
    // 不会留下重复的 endpoint 声明。
    new WorkspaceExplorerService(ctx)
```

</details>

**依据 4 · 源码核查**：[src/client/index.tsx:571-581](https://github.com/Jiyr0119/dsh-workspace-explorer/blob/a41eda0ab08db175e36fd417b97fdcbcd1144547/src/client/index.tsx#L571-L581)

按资源地址和行号委托平台预览

<details>
<summary>查看原文（11行）</summary>

```text
function openInPlatformPreview(sessionId: string, path: string, line?: number): boolean {
  if (sidebarRightSvc === null) return false
  try {
    sidebarRightSvc.openResource(
      fileAddressFor(sessionId, path),
      line === undefined ? undefined : { params: { line } },
    )
    return true
  } catch {
    return false
  }
```

</details>

**依据 5 · 作者声明**：[README.zh.md:78-83](https://github.com/Jiyr0119/dsh-workspace-explorer/blob/a41eda0ab08db175e36fd417b97fdcbcd1144547/README.zh.md#L78-L83)

作者说明查找、引用与编辑

```text
- 🖱 **多选批量插入** — Shift / ⌘ 点击多选,一键把所选行批量插入为 `@` 引用
- 🌓 **跟随主题** — 全部使用 DSH 的 `--dsw-alias-*` 设计 token,浅色/深色自动适配;原生弹窗外观(16px 圆角、lv3 阴影)
- 🔍 **文件名 + 内容搜索** — 文件名走平台搜索,内容命中来自内置 ripgrep,带 `:line` 行号与高亮片段
- 👁 **平台原生预览** — 点击行打开 DSH 自带的文档预览(markdown / HTML / 图片 / PDF / Office / Excel、增量分页、`:line` 跳行);插件不再自绘查看器
- ✏️ **带冲突检测的编辑** — 可访问的模态(从行右键或预览头部打开)以 `expectedVersion` + `expectedSize` 保存,文件被外部修改时拒绝覆盖,保存后显示 `+N −M` 与 unified diff
- 🌐 **国际化** — 通过 DSH locale 服务注册中/英词典,面板跟随 DSH 界面语言切换
```

#### 缺口

- 目标宿主的格式与侧栏实际组合未知
  **影响**：无法承诺全部文档或平台版本可预览
  **进一步探讨**：对同一示例文件比较内置入口与检索面板

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 内容命中是怎样得到的，什么时候会截断？

**研究主题**：功能与机制、贡献与相对优势、工程质量与复用、效果与总成本

#### 完整回答

源实现将内容搜索送给宿主远程服务。服务以登记工作区、沙箱根和会话目录形成允许目标，并在子进程服务缺失时显式拒绝内容搜索。搜索启动受管道与取消信号约束，设置命中、文件、单文件字节及每文件结果限制。只要达到上限或遇到超时，结果就可能不足以证明整个仓库没命中。与切到终端手工 grep 相比，集成的价值是从部分搜索结果直接跳到资源行，而成本仍含扫描时间和用户漏查风险。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/remote.ts:607-629](https://github.com/Jiyr0119/dsh-workspace-explorer/blob/a41eda0ab08db175e36fd417b97fdcbcd1144547/src/host/remote.ts#L607-L629)

允许范围采集

<details>
<summary>查看原文（23行）</summary>

```text
  private explorerRoots(sessionId?: string): readonly string[] | null {
    const roots = new Set<string>()
    const registry = this.services.registry
    if (registry !== undefined) {
      try {
        for (const workspace of registry.list()) {
          if (typeof workspace.path === 'string' && workspace.path !== '') roots.add(workspace.path)
        }
      } catch {
        // 注册表就绪前的瞬时错误:不让它把已确认的其它根一起丢掉。
      }
    }
    const sandboxRoot = this.services.sandbox?.workspaceRoot
    if (typeof sandboxRoot === 'string' && sandboxRoot !== '') roots.add(sandboxRoot)
    if (sessionId !== undefined && sessionId !== '') {
      try {
        const cwd = this.services.sessions?.get(sessionId)?.header?.cwd
        if (typeof cwd === 'string' && cwd !== '') roots.add(cwd)
      } catch {
        // Session 未就绪/已结束:忽略它,由其它根决定是否允许。
      }
    }
    return roots.size === 0 ? null : [...roots]
```

</details>

**依据 2 · 源码核查**：[src/host/remote.ts:651-673](https://github.com/Jiyr0119/dsh-workspace-explorer/blob/a41eda0ab08db175e36fd417b97fdcbcd1144547/src/host/remote.ts#L651-L673)

搜索依赖和上限

<details>
<summary>查看原文（23行）</summary>

```text
  @Remote
  async contentSearch(request: ContentSearchRequest, signal: AbortSignal): Promise<ContentSearchResult> {
    const parsed = parseContentSearchRequest(request)
    const roots = this.explorerRoots(parsed.sessionId)
    if (!isRootAllowed(roots, parsed.root)) {
      throw new RemoteError('workspace-explorer/root-not-allowed', `search root is not an allowed workspace: ${parsed.root}`, { root: parsed.root })
    }
    const subprocess = this.services.subprocess
    if (subprocess === undefined) {
      throw new RemoteError('workspace-explorer/search-unavailable', 'the host has no subprocess service; content search is unavailable', {})
    }
    // 请求里的上限只能收紧:parse 阶段已钳到服务端上限,这里原样下传。
    const options: SearchOptions = {
      maxHits: parsed.maxHits,
      maxFiles: parsed.maxFiles,
      maxFileBytes: parsed.maxFileBytes,
      maxPerFile: parsed.maxPerFile,
    }
    const result = await searchContent(subprocess, parsed.root, { root: parsed.root, query: parsed.query, ...(parsed.ignore === undefined ? {} : { ignore: parsed.ignore }) }, options, signal)
    if (!result.ok) {
      throw new RemoteError('workspace-explorer/search-failed', result.error ?? 'content search failed', { reason: result.error })
    }
    return result
```

</details>

**依据 3 · 源码核查**：[src/host/search.ts:344-372](https://github.com/Jiyr0119/dsh-workspace-explorer/blob/a41eda0ab08db175e36fd417b97fdcbcd1144547/src/host/search.ts#L344-L372)

启动、取消与超时

<details>
<summary>查看原文（29行）</summary>

```text
  const needle = request.query.trim().toLowerCase()
  if (needle === '') return { ok: true, hits: [], scanned: 0, truncated: false }
  const limits = resolveSearchLimits(options)
  const timeout = new AbortController()
  const timer = setTimeout(() => { timeout.abort(new Error('search-timeout')) }, limits.timeoutMs)
  const combined = signal === undefined ? timeout.signal : AbortSignal.any([signal, timeout.signal])
  try {
    combined.throwIfAborted()
    let handle: SubprocessHandle
    try {
      handle = await launcher(subprocess, {
        argv: buildSearchArgv(request.query.trim(), { ...options, ignore: request.ignore }),
        cwd: root,
        stdio: { stdin: 'ignore', stdout: 'pipe', stderr: { maxBytes: SEARCH_STDERR_MAX_BYTES } },
        graceMs: SEARCH_GRACE_MS,
        signal: combined,
      })
    } catch (error) {
      if (signal?.aborted === true) throw signal.reason ?? error
      if (timeout.signal.aborted) return { ok: false, error: 'search-timeout', hits: [], scanned: 0, truncated: true }
      return { ok: false, error: error instanceof Error ? error.message : String(error), hits: [], scanned: 0, truncated: false }
    }
    let collected = { hits: [] as SearchHit[], scanned: 0, truncated: false, stopped: false }
    try {
      collected = await collectMatches(handle, needle, limits)
    } catch (error) {
      if (signal?.aborted === true) throw signal.reason ?? error
      if (timeout.signal.aborted) return { ok: false, error: 'search-timeout', hits: [], scanned: collected.scanned, truncated: true }
      return { ok: false, error: error instanceof Error ? error.message : String(error), hits: collected.hits, scanned: collected.scanned, truncated: collected.truncated }
```

</details>

#### 缺口

- 真实仓库的搜索耗时和截断频率未知
  **影响**：未测任务有可能漏查长尾匹配
  **进一步探讨**：比较同仓库的可见行数、耗时与截断提示

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 编辑如何减少覆盖外部修改，何时仍需回到编辑器？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

客户端将编辑时读到的版本和大小随写入发送，冲突后保留错误提示；成功后基线和文件版本更新，界面生成差异。服务核对工作区允许根、规范化路径、符号链接和写入大小，然后在替换前读取文件状态。既有文件的版本或大小与请求不符时拒写，同目录原子替换避免可见半文件。前置校验和替换并非同一个文件系统比较并交换事务，因此跨进程并发与文件消失情形仍需用受控样例验证。只用于有独立回滚的非关键文件；需要多人并发或精确审计时沿用编辑器和版本控制。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/editor.tsx:369-391](https://github.com/Jiyr0119/dsh-workspace-explorer/blob/a41eda0ab08db175e36fd417b97fdcbcd1144547/src/client/editor.tsx#L369-L391)

发送版本、识别冲突及更新差异

<details>
<summary>查看原文（23行）</summary>

```text
    try {
      const result = await remoteWrite(buildSaveRequest({
        root: target.root,
        rel: target.rel,
        content,
        version,
        size,
        sessionId,
      }))
      if (!result.ok) {
        setSaveError(result.code === 'workspace-explorer/file-changed'
          ? `${t('edit.save.fail')}${t('edit.save.changed')}`
          : `${t('edit.save.fail')}${result.error}`)
        return
      }
      const before = base ?? ''
      const nextReview = unifiedDiff(before, content)
      const stat = formatChangeStat(nextReview)
      setBase(content)
      setVersion(result.version)
      setSize(result.size)
      setReview(nextReview)
      setDiffSource({ before, after: content })
```

</details>

**依据 2 · 源码核查**：[src/host/remote.ts:502-520](https://github.com/Jiyr0119/dsh-workspace-explorer/blob/a41eda0ab08db175e36fd417b97fdcbcd1144547/src/host/remote.ts#L502-L520)

工作区、符号链接及大小检查

<details>
<summary>查看原文（19行）</summary>

```text
export async function writeWorkspaceFile(request: WriteRequest, hooks: WriteHooks): Promise<WriteResult> {
  if (!isRootAllowed(hooks.roots, request.root)) {
    throw new RemoteError('workspace-explorer/root-not-allowed', `write root is not an allowed workspace: ${request.root}`, { root: request.root })
  }
  const resolved = resolveRel(request.root, request.rel)
  if ('error' in resolved) {
    throw new RemoteError('workspace-explorer/path-escapes-root', `invalid relative path: ${request.rel}`, { path: request.rel })
  }
  const abs = resolved.abs
  if (!await staysInsideRoot(request.root, abs)) {
    throw new RemoteError('workspace-explorer/path-escapes-root', `path escapes its workspace: ${request.rel}`, { path: abs })
  }
  if (await isSymlinkTarget(abs)) {
    throw new RemoteError('workspace-explorer/symlink-target', `refusing to write through a symlink: ${request.rel}`, { path: abs })
  }
  const size = Buffer.byteLength(request.content, 'utf-8')
  if (size > WRITE_MAX_BYTES) {
    throw new RemoteError('workspace-explorer/too-large', `content is ${String(size)} bytes; the cap is ${String(WRITE_MAX_BYTES)}`, { size, limit: WRITE_MAX_BYTES })
  }
```

</details>

**依据 3 · 源码核查**：[src/host/remote.ts:521-551](https://github.com/Jiyr0119/dsh-workspace-explorer/blob/a41eda0ab08db175e36fd417b97fdcbcd1144547/src/host/remote.ts#L521-L551)

状态匹配后写入并返回新版本

<details>
<summary>查看原文（31行）</summary>

```text
  let previous: { size: number; mtimeMs: number; mode: number } | null = null
  try {
    const info = await stat(abs)
    previous = { size: info.size, mtimeMs: info.mtimeMs, mode: info.mode & 0o777 }
  } catch {
    // 文件不存在 → 新建,允许写入。
    previous = null
  }
  if (previous !== null && request.expectedVersion !== undefined && versionOf(previous) !== request.expectedVersion) {
    throw new RemoteError('workspace-explorer/file-changed', 'file changed on disk since it was opened', {
      currentSize: previous.size,
      currentVersion: versionOf(previous),
    })
  }
  if (previous !== null && request.expectedSize !== undefined && previous.size !== request.expectedSize) {
    throw new RemoteError('workspace-explorer/file-changed', 'file changed on disk since it was opened', {
      currentSize: previous.size,
      currentVersion: versionOf(previous),
    })
  }
  try {
    // 原子替换:同目录临时文件 + rename,读者只会看到旧内容或完整新内容;符号链接
    // 目标本身已被 rename 替换(且上面已拒绝 symlink 目标)。保留原文件权限位。
    await writeFileAtomic(abs, request.content, { mode: previous?.mode ?? 0o644 })
  } catch (error) {
    throw new RemoteError('workspace-explorer/write-failed', error instanceof Error ? error.message : String(error), {
      reason: error instanceof Error ? error.message : String(error),
    })
  }
  const info = await stat(abs)
  return { size: info.size, version: versionOf(info), path: abs }
```

</details>

#### 缺口

- 实际外部编辑竞争的可复现结果未知
  **影响**：原子替换不能据此证明无覆盖竞争
  **进一步探讨**：用临时工作区检查打开、外部修改、保存拒绝和留存内容

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 哪些任务值得试，一项可验证改进是什么？

**研究主题**：采用判断、新假设与验证

#### 完整回答

需要频繁把内容命中交给当前会话的人可先在非关键项目试用。先比对查找、预览、插入引用是否命中同一文件和行，随后才尝试编辑有版本控制的副本。宿主缺服务、搜索总截断或写回发生不明冲突时，退回内置文件入口、终端和原编辑器。一个待验证的改进是让面板在回话切换或保存前并列展示搜索源根、当前会话根和文本版本，跨根或版本变化时先给重新确认。用同任务比较误插引用、冲突拒绝与重新定位时间，若误操作不降或多出长期确认负担，应撤回。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/remote.ts:607-629](https://github.com/Jiyr0119/dsh-workspace-explorer/blob/a41eda0ab08db175e36fd417b97fdcbcd1144547/src/host/remote.ts#L607-L629)

会话与登记范围能分别作为验证输入

<details>
<summary>查看原文（23行）</summary>

```text
  private explorerRoots(sessionId?: string): readonly string[] | null {
    const roots = new Set<string>()
    const registry = this.services.registry
    if (registry !== undefined) {
      try {
        for (const workspace of registry.list()) {
          if (typeof workspace.path === 'string' && workspace.path !== '') roots.add(workspace.path)
        }
      } catch {
        // 注册表就绪前的瞬时错误:不让它把已确认的其它根一起丢掉。
      }
    }
    const sandboxRoot = this.services.sandbox?.workspaceRoot
    if (typeof sandboxRoot === 'string' && sandboxRoot !== '') roots.add(sandboxRoot)
    if (sessionId !== undefined && sessionId !== '') {
      try {
        const cwd = this.services.sessions?.get(sessionId)?.header?.cwd
        if (typeof cwd === 'string' && cwd !== '') roots.add(cwd)
      } catch {
        // Session 未就绪/已结束:忽略它,由其它根决定是否允许。
      }
    }
    return roots.size === 0 ? null : [...roots]
```

</details>

**依据 2 · 源码核查**：[src/client/editor.tsx:369-389](https://github.com/Jiyr0119/dsh-workspace-explorer/blob/a41eda0ab08db175e36fd417b97fdcbcd1144547/src/client/editor.tsx#L369-L389)

版本与冲突可作为受控实验观察点

<details>
<summary>查看原文（21行）</summary>

```text
    try {
      const result = await remoteWrite(buildSaveRequest({
        root: target.root,
        rel: target.rel,
        content,
        version,
        size,
        sessionId,
      }))
      if (!result.ok) {
        setSaveError(result.code === 'workspace-explorer/file-changed'
          ? `${t('edit.save.fail')}${t('edit.save.changed')}`
          : `${t('edit.save.fail')}${result.error}`)
        return
      }
      const before = base ?? ''
      const nextReview = unifiedDiff(before, content)
      const stat = formatChangeStat(nextReview)
      setBase(content)
      setVersion(result.version)
      setSize(result.size)
```

</details>

**依据 3 · 源码核查**：[src/client/index.tsx:571-581](https://github.com/Jiyr0119/dsh-workspace-explorer/blob/a41eda0ab08db175e36fd417b97fdcbcd1144547/src/client/index.tsx#L571-L581)

同一文件与行作为任务验收对象

<details>
<summary>查看原文（11行）</summary>

```text
function openInPlatformPreview(sessionId: string, path: string, line?: number): boolean {
  if (sidebarRightSvc === null) return false
  try {
    sidebarRightSvc.openResource(
      fileAddressFor(sessionId, path),
      line === undefined ? undefined : { params: { line } },
    )
    return true
  } catch {
    return false
  }
```

</details>

#### 缺口

- 缺同任务对照与长尾行为
  **影响**：无法量化节时或误插下降
  **进一步探讨**：用同仓库的固定任务比较三种入口并核对文件与行

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
