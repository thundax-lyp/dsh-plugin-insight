# dsh-imagegen

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[6981d2c](https://github.com/dickpy/dsh-imagegen/tree/6981d2cff7945cd44cbc4abe5442a657b2a179dd)

<!-- BEGIN META -->
[![GitHub ★ 220](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=220&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/dickpy/dsh-imagegen) [![npm 30d 15,095](https://img.shields.io/static/v1?label=npm+30d&message=15%2C095&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@dickpy/dsh-imagegen) [![最新发布 2026-12-02](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-02&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@dickpy/dsh-imagegen)
<!-- END META -->

> **功能**：把图片生成和素材整理接入 DSH Web 与会话工具。

> **亮点**：读索引失败会保留可人工恢复的副本，接口支持目录列表；业务验收还要检查旧版无目录条目在升级后的显示。见 [Q02](#research-q02)。

> **主要限制**：不能将删除图库等同远端删除。见 [Q03](#research-q03)。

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
  - [Q01 · 单人反复试图时 Web 能缩短哪些步骤？](#detail-section-11)
  - [Q02 · 标签、目录与旧图库状态如何写入？](#detail-section-12)
  - [Q03 · 能否把生成历史和图库当成同一份可清理数据？](#detail-section-13)
  - [Q04 · 整理后能减少重复生成吗？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要多轮制图并挑图留存的使用者可以在 DSH 内把生成与收藏连起来。见 [Q01](#research-q01)。

用原图像服务生成并以本地目录手工整理。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 界面 | 生成流程及素材图库 | DSH WebServer、工具与附件服务 |
| 模型工具 | 把图片任务接入宿主工具 | DSH WebServer、工具与附件服务 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH WebServer、工具与附件服务 | 是 | 提供固定版本的宿主环境 | 保留原流程 |
| 无版权负担的虚构图与专用存储 | 实验必需 | 核对端到端验收 | 仅查静态证据 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 核对宿主和隔离域 | 只用获准公开样例 |
| 核对 | 比较标签替换、目录应用、非法条目 | 用虚构无目录旧索引对照迁移前后条目数 |
| 退出 | 用原图像服务生成并以本地目录手工整理。 | 撤下测试配置并分别清点历史和图库文件 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | DSH WebServer、工具与附件服务 | 确认模型、数据与图库去向 | 工时无测量 |
| 持续 | 无版权负担的虚构图与专用存储 | 未测插件停用后缓存清理与外部保留 | 费用和失败率未知 |
| 退出 | 保留原流程 | 撤下测试配置并分别清点历史和图库文件 | 恢复耗时无测量 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 界面 | 生成流程及素材图库 | 未测插件停用后缓存清理与外部保留 |
| 模型工具 | 把图片任务接入宿主工具 | 未测插件停用后缓存清理与外部保留 |

> **思考**：不能将删除图库等同远端删除。见 [Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：读索引失败会保留可人工恢复的副本，接口支持目录列表；业务验收还要检查旧版无目录条目在升级后的显示。见 [Q02](#research-q02)。

图库写路径分别管理用户标签和目录动作。不能将删除图库等同远端删除。见 [Q02](#research-q02) 与 [Q03](#research-q03)。

<a id="detail-section-5"></a>

### 1.4 主要限制

不能将删除图库等同远端删除。见 [Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

经常在 DSH Web 多轮制图并挑选最终素材的创作者，可在独立配置使用虚构图试做标签和目录整理。相对把生成图片另存到文件管理器再手工命名，图库能保存条目并在同一界面查看目录和标签，历史与图库仍各自留存。若旧条目遗漏、图库读回与文件不符或无法确认外部服务接收内容，就停止试验，使用原图像服务和独立文件夹整理。 见 [Q03](#research-q03) 与 [Q04](#research-q04)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持接线与所列边界。未执行插件、真实宿主、外部账号或设备。

- 已检查：作者 README、包清单、源码路径 package.json、src/index.ts、src/routes.ts、src/gallery-store.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定提交及其组件路径。核对注册、主要调用和退路；发布可用性、实际业务效果未验证。
- 下一步：用相同样图在原目录和图库中查找。

**分析版本**

- **仓库**：[dickpy/dsh-imagegen](https://github.com/dickpy/dsh-imagegen)
- **版本号**：1.25.1（[固定提交 6981d2c](https://github.com/dickpy/dsh-imagegen/tree/6981d2cff7945cd44cbc4abe5442a657b2a179dd)）
- **版本日期**：2026-12-02（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

用相同样图在原目录和图库中查找。见 [Q04](#research-q04)。

用相同样图在原目录和图库中查找。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 59 | 2551 | — | — | 47238 |
| .mjs | test | 29 | 2865 | 2506 | 148 | — |
| .mjs | source | 32 | 10595 | 9464 | 892 | — |
| .ts | source | 94 | 29554 | 23409 | 4580 | — |
| .tsx | source | 46 | 19012 | 16908 | 1375 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-04），可前往 [GitHub Issues](https://github.com/dickpy/dsh-imagegen/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：统一生成流程新增素材库组织后，如何核对历史和保存边界？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 单人反复试图时 Web 能缩短哪些步骤？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

需要多轮制图并挑图留存的使用者可以在 DSH 内把生成与收藏连起来。旧轮关注统一工作流和缺少的渠道入口；本轮固定 v1.25.1 重点是目录与标签，不能由 Web 接线推断所有渠道支持。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:1258-1287](https://github.com/dickpy/dsh-imagegen/blob/6981d2cff7945cd44cbc4abe5442a657b2a179dd/src/index.ts#L1258-L1287)

Web 和附件、工具依赖进入插件。

<details>
<summary>查看原文（30行）</summary>

```text
        const disposers = routes.map(route => ctx.webServer.register(route))
        // Background template sync: the upstream sources update on their own
        // schedule, so pull every one of them shortly after start and then
        // twice a day while the plugin stays enabled. Best-effort: failures
        // keep the last good snapshot (bundled or previously refreshed).
        const TEMPLATE_SYNC_INITIAL_DELAY_MS = 30_000
        const TEMPLATE_SYNC_INTERVAL_MS = 12 * 60 * 60 * 1000
        let syncTimer: NodeJS.Timeout | undefined
        const runSync = (): void => {
          if (!resolve().enabled) return
          void syncAllTemplates().catch(() => { /* keep the last good snapshot */ })
        }
        const startTimer = setTimeout(runSync, TEMPLATE_SYNC_INITIAL_DELAY_MS)
        syncTimer = setInterval(runSync, TEMPLATE_SYNC_INTERVAL_MS)
        syncTimer.unref?.()
        return () => {
          clearTimeout(startTimer)
          clearInterval(syncTimer)
          for (const dispose of disposers) dispose()
        }
      },
      'dsh-imagegen: routes',
    )
  })

  ctx.inject(['tools', 'attachments', 'commands'], (tctx) => {
    tctx.effect(() => {
      const resolveAgentConfig = () => {
        const value = resolve()
        return {
```

</details>

**依据 2 · 源码核查**：[src/routes.ts:1268-1280](https://github.com/dickpy/dsh-imagegen/blob/6981d2cff7945cd44cbc4abe5442a657b2a179dd/src/routes.ts#L1268-L1280)

图库加载返回条目与目录。

<details>
<summary>查看原文（13行）</summary>

```text
    // ----------------------------------------------------- gallery list
    {
      kind: 'exact',
      path: GALLERY_API.list,
      handler: async (req, res) => {
        if (!guard(req, res, 'POST')) return
        try {
          const contents = gallery.listContents !== undefined
            ? await gallery.listContents()
            : { entries: await gallery.list(), folders: [] }
          writeJson(res, 200, { ok: true, ...contents })
        } catch (error) {
          writeJson(res, 200, { ok: false, code: 'gallery-failed', message: messageOf(error) })
```

</details>

#### 缺口

- 未测真实内容生产耗时
  **影响**：无法估计常规收益
  **进一步探讨**：以 5 张本地样图对照人工整理耗时

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 标签、目录与旧图库状态如何写入？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

图库写路径分别管理用户标签和目录动作。读索引失败会保留可人工恢复的副本，接口支持目录列表；业务验收还要检查旧版无目录条目在升级后的显示。

#### 证据与依据

**依据 1 · 源码核查**：[src/gallery-store.ts:155-178](https://github.com/dickpy/dsh-imagegen/blob/6981d2cff7945cd44cbc4abe5442a657b2a179dd/src/gallery-store.ts#L155-L178)

索引损坏隔离和手工恢复说明。

<details>
<summary>查看原文（24行）</summary>

```text
let quarantineSignature = ''

async function quarantineIndex(): Promise<void> {
  try {
    const stat = await fs.stat(indexPath())
    const signature = `${indexPath()}:${stat.size}:${stat.mtimeMs}`
    if (signature === quarantineSignature) return
    const stamp = new Date().toISOString().replace(/[:.]/g, '-')
    const prefix = 'index.json.bad-'
    await fs.copyFile(indexPath(), path.join(galleryDir(), `${prefix}${stamp}`))
    quarantineSignature = signature
    await trimQuarantine(galleryDir(), prefix, 3)
  } catch {
    // Best effort: a failing backup must not block the read path.
  }
}

/** Read the index, tolerating a missing/corrupt file. A corrupt file is backed
 *  up (see quarantineIndex) instead of being silently overwritten by the next
 *  write, so the previous gallery stays recoverable by hand. A failed read
 *  (EACCES, EBUSY, ...) is not "empty": reporting it as empty would let the
 *  next append replace the index without a backup. */
async function readIndex(): Promise<IndexFile> {
  let raw: string
```

</details>

**依据 2 · 源码核查**：[src/gallery-store.ts:410-445](https://github.com/dickpy/dsh-imagegen/blob/6981d2cff7945cd44cbc4abe5442a657b2a179dd/src/gallery-store.ts#L410-L445)

标签与目录写，并校验选择条目。

<details>
<summary>查看原文（36行）</summary>

```text
/** Replace the user-managed labels for one gallery entry. */
export async function updateGalleryTags(id: string, tags: string[]): Promise<HistoryEntry[]> {
  return mutateGallery(async () => {
    const index = await readIndex()
    const target = index.entries.find(entry => entry.id === id)
    if (target !== undefined) target.tags = normalizedTags(tags)
    await writeIndex(index)
    return index.entries.map(toWire)
  })
}

/** Keep folder membership and folder definitions in one atomic index write. */
export async function updateGalleryFolders(request: GalleryFolderAction): Promise<GalleryContents> {
  return mutateGallery(async () => {
    const index = await readIndex()
    switch (request.action) {
      case 'create':
        index.folders.push({ id: randomUUID(), name: folderName(index.folders, request.name) })
        break
      case 'rename':
        requireFolder(index.folders, request.folderId).name = folderName(index.folders, request.name, request.folderId)
        break
      case 'remove':
        requireFolder(index.folders, request.folderId)
        index.folders = index.folders.filter(folder => folder.id !== request.folderId)
        for (const entry of index.entries) {
          if (entry.folderId === request.folderId) placeEntry(entry, null)
        }
        break
      case 'move': {
        if (request.folderId !== null) requireFolder(index.folders, request.folderId)
        const ids = new Set(request.entryIds)
        const entries = index.entries.filter(entry => ids.has(entry.id))
        if (entries.length !== ids.size) throw new GalleryFolderError('gallery-entry-missing', 'A selected gallery image no longer exists')
        for (const entry of entries) placeEntry(entry, request.folderId)
        break
```

</details>

#### 缺口

- 无独立迁移恢复测试
  **影响**：无法确认真实图库升级完成率
  **进一步探讨**：用虚构无目录旧索引对照迁移前后条目数

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 能否把生成历史和图库当成同一份可清理数据？

**研究主题**：缺陷与关键质疑、采用判断、依赖、兼容与流程

#### 完整回答

图库有独立的图像和索引目录。Web 列表具备独立失败输出，应分别核对已生成历史和用户保存的图库。试验只用独立存储、授权服务和无敏感内容的样件。

#### 证据与依据

**依据 1 · 源码核查**：[src/gallery-store.ts:1-21](https://github.com/dickpy/dsh-imagegen/blob/6981d2cff7945cd44cbc4abe5442a657b2a179dd/src/gallery-store.ts#L1-L21)

独立图库目录与索引。

<details>
<summary>查看原文（21行）</summary>

```text
/**
 * Host-persisted gallery (user-curated favorites): mirrors the history store
 * (image files + an index.json under ~/.dsh/dsh-imagegen/gallery/) but with no
 * size cap — every entry is an explicit user choice. Appends are deduplicated
 * by image content so re-adding the same image can organize the existing entry.
 *
 * Framework-free (node:fs + node:crypto only) so the route layer can drive it
 * directly.
 */

import { promises as fs } from 'node:fs'
import { pickImageMetadata } from './image-metadata.ts'
import { createHash, randomUUID } from 'node:crypto'
import path from 'node:path'
import { GALLERY_FOLDER_NAME_LIMIT, type GalleryContents, type GalleryFolder, type GalleryFolderAction, type GalleryPlacement, type GenerateMode, type HistoryEntry, type HistoryEntryInput } from './protocol.ts'
import { notifyImageSaved } from './storage-sync.ts'
import { imageDataRoot } from './image-storage-path.ts'

function galleryDir(): string { return path.join(imageDataRoot(), 'gallery') }
function indexPath(): string { return path.join(galleryDir(), 'index.json') }
function imagesDir(): string { return path.join(galleryDir(), 'images') }
```

</details>

**依据 2 · 源码核查**：[src/routes.ts:1268-1280](https://github.com/dickpy/dsh-imagegen/blob/6981d2cff7945cd44cbc4abe5442a657b2a179dd/src/routes.ts#L1268-L1280)

图库列表及明确失败。

<details>
<summary>查看原文（13行）</summary>

```text
    // ----------------------------------------------------- gallery list
    {
      kind: 'exact',
      path: GALLERY_API.list,
      handler: async (req, res) => {
        if (!guard(req, res, 'POST')) return
        try {
          const contents = gallery.listContents !== undefined
            ? await gallery.listContents()
            : { entries: await gallery.list(), folders: [] }
          writeJson(res, 200, { ok: true, ...contents })
        } catch (error) {
          writeJson(res, 200, { ok: false, code: 'gallery-failed', message: messageOf(error) })
```

</details>

#### 缺口

- 未测插件停用后缓存清理与外部保留
  **影响**：不能将删除图库等同远端删除
  **进一步探讨**：撤下测试配置并分别清点历史和图库文件

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 整理后能减少重复生成吗？

**研究主题**：新假设与验证、效果与总成本

#### 完整回答

假设目录和标签能提高找回正确版本的成功率。让同一组用户以盲任务找回多个模板和版本，记录时间和误选；没有真实结果前只能认定存在组织入口。

#### 证据与依据

**依据 1 · 源码核查**：[src/routes.ts:1268-1279](https://github.com/dickpy/dsh-imagegen/blob/6981d2cff7945cd44cbc4abe5442a657b2a179dd/src/routes.ts#L1268-L1279)

界面读到目录与条目。

<details>
<summary>查看原文（12行）</summary>

```text
    // ----------------------------------------------------- gallery list
    {
      kind: 'exact',
      path: GALLERY_API.list,
      handler: async (req, res) => {
        if (!guard(req, res, 'POST')) return
        try {
          const contents = gallery.listContents !== undefined
            ? await gallery.listContents()
            : { entries: await gallery.list(), folders: [] }
          writeJson(res, 200, { ok: true, ...contents })
        } catch (error) {
```

</details>

**依据 2 · 源码核查**：[src/gallery-store.ts:410-425](https://github.com/dickpy/dsh-imagegen/blob/6981d2cff7945cd44cbc4abe5442a657b2a179dd/src/gallery-store.ts#L410-L425)

删除或写入逻辑入口可按职责检验。

<details>
<summary>查看原文（16行）</summary>

```text
/** Replace the user-managed labels for one gallery entry. */
export async function updateGalleryTags(id: string, tags: string[]): Promise<HistoryEntry[]> {
  return mutateGallery(async () => {
    const index = await readIndex()
    const target = index.entries.find(entry => entry.id === id)
    if (target !== undefined) target.tags = normalizedTags(tags)
    await writeIndex(index)
    return index.entries.map(toWire)
  })
}

/** Keep folder membership and folder definitions in one atomic index write. */
export async function updateGalleryFolders(request: GalleryFolderAction): Promise<GalleryContents> {
  return mutateGallery(async () => {
    const index = await readIndex()
    switch (request.action) {
```

</details>

#### 缺口

- 未做内容回找任务
  **影响**：无法量化减少重复生成
  **进一步探讨**：用相同样图在原目录和图库中查找

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
