# DSH Cloud Sync

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[50d2cfb](https://github.com/dickpy/dsh-cloud-sync/tree/50d2cfb2a0207f0ff0a34ba3959952a7326f8c6b)

<!-- BEGIN META -->
[![GitHub ★ 28](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=28&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/dickpy/dsh-cloud-sync) [![npm 30d 460](https://img.shields.io/static/v1?label=npm+30d&message=460&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@dickpy/dsh-cloud-sync) [![最新发布 2026-10-30](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-30&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@dickpy/dsh-cloud-sync)
<!-- END META -->

> **功能**：通过 WebDAV、对象存储或 GitHub Gist 同步和恢复 DSH 插件配置。

> **亮点**：[Q01](#research-q01) 把跨设备配置搬迁与复核纳入同一设置页，[Q02](#research-q02) 可在冲突时请求选择。

> **主要限制**：[Q02](#research-q02) 的拉取预览会先恢复源码对象，[Q03](#research-q03) 的加密只覆盖指定对象，不能凭界面标题假定全程无写或完整保密。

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
  - [Q01 · 已有两个 DSH profile 的维护者能恢复哪些内容？](#detail-section-11)
  - [Q02 · 冲突提示、历史和恢复预览各有什么副作用？](#detail-section-12)
  - [Q03 · 后端选择、加密及管理界面分别保护哪些内容？](#detail-section-13)
  - [Q04 · 怎样验证它值得替换手工搬迁？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 的用户重复在多台设备准备同一组插件配置。

手工备份、复制配置和安装。集成增加快照及历史入口，但实际依赖及运行结果仍由目标宿主处理。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 配置快照 | 迁移插件设置 | 配置不代表完整运行环境 |
| 差异与历史 | 选择同步和恢复 | 冲突与预览副作用需核对 |
| 客户端加密 | 保护指定快照和源码对象 | 建立私有存储并保留恢复口令 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Web 与设置槽 | 必需 | 同步控制面 | 无法挂载或打开管理界面 |
| 私有远端存储 | 必需 | 保存快照历史 | 同步失败 |
| 同步口令 | 加密时所需 | 解锁加密对象 | 不能读写指定快照 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 维护者备份并选合成 profile | 核对预期文件及后端 |
| 比较 | 查看差异、历史和冲突 | 遇到意外变化先停 |
| 恢复 | 在第二台测试设备应用并重启 | 看到预期真实入口才算完成 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 后端空间和配置 | 配置权限、口令与备份 | 费率未知 |
| 持续 | 云对象历史、网络和本机缓存 | 复查冲突和锁定 | 吞吐未知 |
| 失败恢复 | 可能重复传输和占用备份 | 检查两边内容再重启 | 恢复时间未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 配置搬迁 | 配置文件和可选源码恢复 | 重启是否完整运行 |
| 同步协作 | 策略、冲突和历史 | 并发与中断实测 |
| 隐私边界 | 对象和本机凭据分工 | 真实后端权限与元信息覆盖 |

> **思考**：[Q02](#research-q02) 的拉取预览会先恢复源码对象，[Q03](#research-q03) 的加密只覆盖指定对象，不能凭界面标题假定全程无写或完整保密。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 把跨设备配置搬迁与复核纳入同一设置页，[Q02](#research-q02) 可在冲突时请求选择。

[Q02](#research-q02) 区分差异、合并、拉取与依赖安装的阶段；任何完成回执都要配合其阶段解释。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的拉取预览会先恢复源码对象，[Q03](#research-q03) 的加密只覆盖指定对象，不能凭界面标题假定全程无写或完整保密。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 建议先对合成配置逐项核对副作用，后端敏感信息未知时保留手工备份。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已静态核对挂载、差异、恢复、加密和凭据边界。跨设备与实存储未验证。

- 已检查：作者 README、包清单、源码路径 README.md、lib/client.js、lib/core.js、lib/index.js、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定包及核心同步与路由源码，未访问云服务、安装插件或读取实际凭据。
- 下一步：用自有合成 profile 和私有开发存储核对快照、后台与可恢复性。

**分析版本**

- **仓库**：[dickpy/dsh-cloud-sync](https://github.com/dickpy/dsh-cloud-sync)
- **版本号**：0.20.10（[固定提交 50d2cfb](https://github.com/dickpy/dsh-cloud-sync/tree/50d2cfb2a0207f0ff0a34ba3959952a7326f8c6b)）
- **版本日期**：2026-10-30（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 对照手工搬迁，若对象清单与恢复对照无助于降低漏配和退出成本，就保留原流程。

用自有合成 profile 和私有开发存储核对快照、后台与可恢复性。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 3 | 578 | — | — | 6046 |
| .js | source | 3 | 2770 | 2594 | 52 | — |
| .mjs | test | 2 | 392 | 383 | 22 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/dickpy/dsh-cloud-sync/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/dickpy/dsh-cloud-sync/issues?q=is%3Aissue+created%3A2026-11-02T02%3A09%3A25.610Z..2026-12-02T02%3A09%3A25.610Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/dickpy/dsh-cloud-sync/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T02%3A09%3A25.610Z..2026-12-02T02%3A09%3A25.610Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：多个 DSH profile 能否通过一份小型云快照重建配置，如何区分差异预览、恢复和可用？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 已有两个 DSH profile 的维护者能恢复哪些内容？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

适合重复在两个设备维护一组插件配置的人。快照围绕 profile 文件及可选的本地插件源码归档，不是完整 DSH 会话、运行中的进程或可立即运行的安装目录。相比手工复制包清单和再次逐项安装，插件把远端对象、历史和结果反馈放进设置页。应用恢复先备份当前配置并写入文件，依赖安装推后到完全重启。因此验收要确认解析出的实际依赖和真实插件入口，不能只看文件已写入或日期变更。

#### 证据与依据

**依据 1 · 源码核查**：[lib/client.js:932-935](https://github.com/dickpy/dsh-cloud-sync/blob/50d2cfb2a0207f0ff0a34ba3959952a7326f8c6b/lib/client.js#L932-L935)

浏览器在设置槽真实注册云同步界面。

```text
  const inject = ['slots', 'locale']
  function apply(ctx) { ctx.locale.register(NS, { zh, en }); locale = ctx.locale.bind(NS); ctx.slots.inject('settings.section', () => ctx.slots.register({ name: 'settings.section', id: 'cloud-sync', order: 25, locale: NS, label: () => t('ui.173') }, CloudSyncSection)) }
  return { inject, apply }
} })
```

**依据 2 · 源码核查**：[lib/index.js:46-61](https://github.com/dickpy/dsh-cloud-sync/blob/50d2cfb2a0207f0ff0a34ba3959952a7326f8c6b/lib/index.js#L46-L61)

宿主提供差异、历史、推拉等路由，并在 effect 中管理定时器及释放。

<details>
<summary>查看原文（16行）</summary>

```text
    route('/api/dsh-cloud-sync/snapshot/diff', () => previewSyncChanges()),
    route('/api/dsh-cloud-sync/snapshot/history', () => listSnapshotHistory()),
    route('/api/dsh-cloud-sync/snapshot/push', input => synchronizeSnapshots({ strategy: input.strategy, resolveConflicts: input.resolveConflicts, selectedItems: input.selectedItems })),
    route('/api/dsh-cloud-sync/snapshot/pull', input => pullSnapshot({ apply: input.apply === true, snapshotKey: input.snapshotKey })),
    route('/api/dsh-cloud-sync/source/backup', input => backupLocalPlugin(input.directory)),
    route('/api/dsh-cloud-sync/inventory', input => getSyncInventory(input)),
    route('/api/dsh-cloud-sync/plugin/adopt-configured', input => adoptConfiguredPlugin(input)),
    route('/api/dsh-cloud-sync/plugin/install-configured', input => installConfiguredPlugin(input)),
    route('/api/dsh-cloud-sync/plugin/uninstall', input => uninstallPlugin(input)),
  ]
  ctx.effect(() => {
    const disposers = routes.map(item => ctx.webServer.register(item))
    let active = false
    const interval = setInterval(async () => { if (active) return; active = true; try { await runAutomaticSync() } catch {} finally { active = false } }, 60 * 1000)
    return () => { clearInterval(interval); disposers.forEach(dispose => dispose()) }
  }, 'dsh-cloud-sync: routes')
```

</details>

**依据 3 · 作者声明**：[README.md:48-56](https://github.com/dickpy/dsh-cloud-sync/blob/50d2cfb2a0207f0ff0a34ba3959952a7326f8c6b/README.md#L48-L56)

作者说明轻量配置、历史和三种策略。

```text
| **多云同步渠道** | WebDAV、Amazon S3、阿里云 OSS、腾讯云 COS、MinIO、七牛云 Kodo、GitHub Gist；同一时间只启用一个渠道，切换服务不需要改代码 |
| **GitHub 授权连接** | 复制设备授权码并打开 GitHub 确认，无需手动创建 Gist；也可绑定已有的空 Gist |
| **轻量可重建快照** | 同步 `package.json`、lockfile、workspace、patch 和市场热更新 YAML，而不是打包整个运行环境 |
| **本地源码归档** | 自动发现可达的 `file:` / `link:` 插件源码，归档后换盘符、换电脑也能恢复 |
| **三种同步策略** | 智能合并、云端优先、本地优先；两端同时修改同一项时先展示差异再执行 |
| **历史与恢复** | 每次成功同步留下快照，支持预览、恢复远端版本和回滚到指定历史版本；历史备份数量上限可配置（默认 30），超出自动删除最旧备份 |
| **插件安装状态** | 对比远端快照与本机 Web Profile，直接安装或卸载缺失插件 |
| **GitHub 自更新** | 从 GitHub Releases 检查更新，下载 `.tgz` 后校验 SHA-256，再由用户确认安装 |
| **兼容加密和自动同步** | 保留已有 AES-256-GCM、设备名和定时同步配置；界面只保留更容易理解的核心操作 |
```

**依据 4 · 源码核查**：[lib/core.js:1414-1435](https://github.com/dickpy/dsh-cloud-sync/blob/50d2cfb2a0207f0ff0a34ba3959952a7326f8c6b/lib/core.js#L1414-L1435)

读取快照后先恢复源码归档，再返回预览或写入 profile。

<details>
<summary>查看原文（22行）</summary>

```text
export async function pullSnapshot({ home = dshHome(), apply = false, snapshotKey } = {}) {
  const settings = await loadSettings(home)
  const provider = providerFrom(settings, home)
  const snapshot = snapshotKey === undefined ? (await loadRemoteSnapshotData(provider)).snapshot : (await loadRemoteSnapshotData(provider, snapshotKey)).snapshot
  const restoredSources = {}
  for (const source of snapshot.sources) restoredSources[source.name] = await restoreSource(provider, source, home)
  const plan = snapshot.profiles.map(profile => ({ name: profile.name, files: Object.keys(profile.files ?? {}), localDependencies: profile.localDependencies ?? [] }))
  if (!apply) return { createdAt: snapshot.createdAt, plan, restoredSources, applied: false }
  const backup = join(syncRoot(home), 'backups', new Date().toISOString().replaceAll(':', '-'))
  const installations = []
  for (const profile of snapshot.profiles) {
    const target = profileDir(profile.name, home)
    const existingManifest = await readJson(join(target, 'package.json'), {})
    const before = existsSync(target) ? await profileFiles(profile.name, home) : {}
    await writeJson(join(backup, profile.name, 'files.json'), before)
    for (const [name, content] of Object.entries(profile.files ?? {})) {
      if (name.includes('..') || name.startsWith('/')) throw new Error(`Unsafe profile file: ${name}`)
      const output = join(target, ...name.split('/'))
      await mkdir(dirname(output), { recursive: true })
      const data = name === 'pnpm-workspace.yaml' ? Buffer.from(sanitizePnpmWorkspace(decode(content).toString('utf8'))) : name === '.npmrc' ? Buffer.from(sanitizeNpmrc(decode(content).toString('utf8'))) : name === 'pnpm-lock.yaml' ? Buffer.from(sanitizePnpmLock(decode(content).toString('utf8'))) : name === 'cordis.patch.yml' ? Buffer.from(sanitizeCordisPatch(decode(content).toString('utf8'))) : decode(content)
      await writeFile(output, data)
    }
```

</details>

**依据 5 · 源码核查**：[lib/core.js:1447-1454](https://github.com/dickpy/dsh-cloud-sync/blob/50d2cfb2a0207f0ff0a34ba3959952a7326f8c6b/lib/core.js#L1447-L1454)

依赖安装延期到宿主重启，结果不能说明环境即刻可用。

```text
    await writeJson(manifestPath, manifest)
    await repairProfilePnpmConfig(target)
    // DSH may currently be loading this profile. Dependency installation is
    // deliberately deferred until the user restarts DSH.
    installations.push({ profile: profile.name, deferred: true })
  }
  await trimLocalBackups(home)
  return { createdAt: snapshot.createdAt, plan, restoredSources, installations, applied: true, backup, installDeferred: true, restartRequired: true }
```

#### 缺口

- 跨系统恢复的解析结果未验证
  **影响**：无法从配置复现推断完整环境复现
  **进一步探讨**：在两个隔离 profile 用无敏感配置比较重启前后插件挂载

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 冲突提示、历史和恢复预览各有什么副作用？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

云端优先进入应用拉取，本地优先向远端写入，智能分支在未解决冲突时返回需要选择并暂缓提交合并结果。写前仍执行本地 profile 配置修复，且旧快照的拉取在判断 apply 前已经尝试恢复其中的源码。差异预览使用另一条对比路径。云端最新对象和历史为分开的操作，不能由某次错误推断所有早先写入已撤销。恢复应用逐项写 profile 并先保留原配置，不应描述成跨全部设备和文件的原子回滚。

#### 证据与依据

**依据 1 · 源码核查**：[lib/core.js:1125-1160](https://github.com/dickpy/dsh-cloud-sync/blob/50d2cfb2a0207f0ff0a34ba3959952a7326f8c6b/lib/core.js#L1125-L1160)

三种策略分岔，智能合并将冲突返回给上层，包含普通推送和历史分开写入。

<details>
<summary>查看原文（36行）</summary>

```text
  if (policy === 'cloud') {
    const restored = await pullSnapshot({ home, apply: true })
    return { strategy: policy, direction: 'downloaded', pnpmShims, ...restored }
  }
  const sourcesEnabled = settings.provider?.type !== 'gist' && settings.syncScope?.sources !== false
  const missingLocalSources = sourcesEnabled ? await backupReachableLocalSources({ home }) : []
  let local = await createSnapshot({ home })
  if (!sourcesEnabled) {
    local = { ...local, snapshot: { ...local.snapshot, sources: [] } }
    local.encoded = gzipSync(Buffer.from(JSON.stringify(local.snapshot)))
  }
  const provider = providerFrom(settings, home)
  let cloud; let cloudEtag
  try {
    const remote = await loadRemoteSnapshotData(provider)
    cloud = remote.snapshot
    cloudEtag = remote.etag
  } catch (error) {
    const message = error instanceof Error ? error.message : String(error)
    if (!message.includes('HTTP 404')) throw error
  }
  if (cloud === undefined || policy === 'local') {
    for (const source of local.snapshot.sources) await provider.put(source.objectKey, await readFile(join(syncRoot(home), 'archives', source.archive)))
    await provider.put('snapshots/latest.json.gz', local.encoded, { ifMatch: cloudEtag, ifNoneMatch: cloud === undefined })
    const history = await archiveHistory(provider, local.snapshot, local.encoded, { deviceId: settings.deviceId, deviceName: settings.deviceName, limit: settings.historyLimit, changes: cloud === undefined ? diffSnapshots({ profiles: [], sources: [] }, local.snapshot) : diffSnapshots(cloud, local.snapshot) })
    return { strategy: policy, direction: 'uploaded', pnpmShims, missingLocalSources, history, createdAt: local.snapshot.createdAt, profiles: local.snapshot.profiles.map(profile => profile.name), sources: local.snapshot.sources.map(source => source.name), sha256: local.sha256, byteLength: local.byteLength }
  }
  local = { ...local, snapshot: applySelectedItems(cloud, local.snapshot, selectedItems), encoded: undefined }
  if (!sourcesEnabled) local.snapshot.sources = []
  local.encoded = gzipSync(Buffer.from(JSON.stringify(local.snapshot)))
  const merged = mergeSnapshots(cloud, local.snapshot, resolveConflicts)
  if (merged.conflicts.length > 0) return { strategy: policy, direction: 'needs-choice', pnpmShims, missingLocalSources, conflicts: merged.conflicts }
  if (!sourcesEnabled) merged.snapshot.sources = []
  const result = await putMergedSnapshot(provider, merged.snapshot, home, cloudEtag)
  const history = await archiveHistory(provider, merged.snapshot, gzipSync(Buffer.from(JSON.stringify(merged.snapshot))), { deviceId: settings.deviceId, deviceName: settings.deviceName, limit: settings.historyLimit, changes: diffSnapshots(cloud, merged.snapshot) })
  return { strategy: policy, direction: 'merged', pnpmShims, missingLocalSources, history, ...result }
```

</details>

**依据 2 · 源码核查**：[lib/core.js:1414-1435](https://github.com/dickpy/dsh-cloud-sync/blob/50d2cfb2a0207f0ff0a34ba3959952a7326f8c6b/lib/core.js#L1414-L1435)

读取快照后先恢复源码归档，再返回预览或写入 profile。

<details>
<summary>查看原文（22行）</summary>

```text
export async function pullSnapshot({ home = dshHome(), apply = false, snapshotKey } = {}) {
  const settings = await loadSettings(home)
  const provider = providerFrom(settings, home)
  const snapshot = snapshotKey === undefined ? (await loadRemoteSnapshotData(provider)).snapshot : (await loadRemoteSnapshotData(provider, snapshotKey)).snapshot
  const restoredSources = {}
  for (const source of snapshot.sources) restoredSources[source.name] = await restoreSource(provider, source, home)
  const plan = snapshot.profiles.map(profile => ({ name: profile.name, files: Object.keys(profile.files ?? {}), localDependencies: profile.localDependencies ?? [] }))
  if (!apply) return { createdAt: snapshot.createdAt, plan, restoredSources, applied: false }
  const backup = join(syncRoot(home), 'backups', new Date().toISOString().replaceAll(':', '-'))
  const installations = []
  for (const profile of snapshot.profiles) {
    const target = profileDir(profile.name, home)
    const existingManifest = await readJson(join(target, 'package.json'), {})
    const before = existsSync(target) ? await profileFiles(profile.name, home) : {}
    await writeJson(join(backup, profile.name, 'files.json'), before)
    for (const [name, content] of Object.entries(profile.files ?? {})) {
      if (name.includes('..') || name.startsWith('/')) throw new Error(`Unsafe profile file: ${name}`)
      const output = join(target, ...name.split('/'))
      await mkdir(dirname(output), { recursive: true })
      const data = name === 'pnpm-workspace.yaml' ? Buffer.from(sanitizePnpmWorkspace(decode(content).toString('utf8'))) : name === '.npmrc' ? Buffer.from(sanitizeNpmrc(decode(content).toString('utf8'))) : name === 'pnpm-lock.yaml' ? Buffer.from(sanitizePnpmLock(decode(content).toString('utf8'))) : name === 'cordis.patch.yml' ? Buffer.from(sanitizeCordisPatch(decode(content).toString('utf8'))) : decode(content)
      await writeFile(output, data)
    }
```

</details>

**依据 3 · 源码核查**：[lib/core.js:1350-1359](https://github.com/dickpy/dsh-cloud-sync/blob/50d2cfb2a0207f0ff0a34ba3959952a7326f8c6b/lib/core.js#L1350-L1359)

差异预览由创建快照及读取远端构成，和拉取恢复独立。

<details>
<summary>查看原文（10行）</summary>

```text
export async function previewSyncChanges({ home = dshHome() } = {}) {
  const settings = await loadSettings(home)
  const local = await createSnapshot({ home })
  try {
    const remote = await loadRemoteSnapshotData(providerFrom(settings, home))
    return { localCreatedAt: local.snapshot.createdAt, remoteCreatedAt: remote.snapshot.createdAt, items: diffSnapshots(remote.snapshot, local.snapshot), available: true }
  } catch (error) {
    if ((error instanceof Error ? error.message : String(error)).includes('HTTP 404')) return { localCreatedAt: local.snapshot.createdAt, items: [...snapshotDependencies(local.snapshot).values()].map(item => ({ id: `dependency:${item.profile}:${item.name}`, kind: 'plugin', ...item, local: item.version, remote: undefined, selected: true })), available: false }
    throw error
  }
```

</details>

#### 缺口

- 并发远端写和中断时两边留下的实际状态未知
  **影响**：不能将冲突发现、历史成功或应用回执当成事务保证
  **进一步探讨**：在私有合成后端模拟双设备更新和中断，逐项检查对象、历史及本地配置

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 后端选择、加密及管理界面分别保护哪些内容？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

后端可选 WebDAV、对象存储或 Gist，源代码归档在 Gist 分支被排除。启用客户端加密后快照和源码对象前缀经过 AES-GCM，远端路径和未匹配对象不由这一包装加密，已锁定设备无法构造加密 provider。与之独立的是后端凭据保存在本机，Windows 调用 DPAPI，其他平台在本地受保护文件中保存值。管理路由还检查本机请求和 POST；这不等同证明用户目录没有额外读取权限，是否采用应从私有存储的访问控制和实际快照内容着手。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:6-12](https://github.com/dickpy/dsh-cloud-sync/blob/50d2cfb2a0207f0ff0a34ba3959952a7326f8c6b/lib/index.js#L6-L12)

管理面约束本机接入及跨站条件。

```text
function isLoopback(request) {
  const address = request.socket.remoteAddress
  if (!['127.0.0.1', '::1', '::ffff:127.0.0.1'].includes(address)) return false
  const host = request.headers.host
  if (typeof host !== 'string') return false
  try { if (!['127.0.0.1', 'localhost', '[::1]'].includes(new URL(`http://${host}`).hostname)) return false } catch { return false }
  return request.headers['sec-fetch-site'] !== 'cross-site'
```

**依据 2 · 源码核查**：[lib/core.js:255-272](https://github.com/dickpy/dsh-cloud-sync/blob/50d2cfb2a0207f0ff0a34ba3959952a7326f8c6b/lib/core.js#L255-L272)

凭据按平台保存和读取，区别于快照口令。

<details>
<summary>查看原文（18行）</summary>

```text
async function saveSecret(type, secret, home) {
  const existing = await readJson(credentialsPath(home), undefined)
  const secrets = existing?.version === 2 && existing.secrets && typeof existing.secrets === 'object' ? { ...existing.secrets } : {}
  if (existing?.version !== 2 && typeof existing?.secret === 'string' && type !== undefined) secrets[type] = { scheme: existing.scheme, secret: existing.secret }
  if (secret === '') {
    delete secrets[type]
  } else {
    secrets[type] = process.platform === 'win32' ? { scheme: 'dpapi', secret: await dpapi(secret, 'protect') } : { scheme: 'file-0600', secret }
  }
  if (Object.keys(secrets).length === 0) { await rm(credentialsPath(home), { force: true }); return }
  await writeJson(credentialsPath(home), { version: 2, secrets })
}

async function readSecret(type, home) {
  const payload = await readJson(credentialsPath(home), undefined)
  const entry = payload?.version === 2 ? payload.secrets?.[type] : payload
  if (typeof entry?.secret !== 'string') return ''
  return entry.scheme === 'dpapi' ? dpapi(entry.secret, 'unprotect') : entry.scheme === 'file-0600' ? entry.secret : ''
```

</details>

**依据 3 · 源码核查**：[lib/core.js:821-859](https://github.com/dickpy/dsh-cloud-sync/blob/50d2cfb2a0207f0ff0a34ba3959952a7326f8c6b/lib/core.js#L821-L859)

对指定对象前缀启用加密，按配置开启，需要先解锁。

<details>
<summary>查看原文（39行）</summary>

```text
function encryptedKey(key) { return key.startsWith('snapshots/') || key.startsWith('sources/') }
function encryptedEnvelope(body, passphrase) {
  const salt = randomBytes(16)
  const key = scryptSync(passphrase, salt, 32)
  const iv = randomBytes(12)
  const cipher = createCipheriv('aes-256-gcm', key, iv)
  const data = Buffer.concat([cipher.update(body), cipher.final()])
  return Buffer.from(JSON.stringify({ format: ENCRYPTED_FORMAT, salt: salt.toString('base64'), iv: iv.toString('base64'), tag: cipher.getAuthTag().toString('base64'), data: data.toString('base64') }))
}
function decryptEnvelope(body, passphrase) {
  let value
  try { value = JSON.parse(body.toString('utf8')) } catch { return body }
  if (value?.format !== ENCRYPTED_FORMAT) return body
  if (typeof value.salt !== 'string' || typeof value.iv !== 'string' || typeof value.tag !== 'string' || typeof value.data !== 'string') throw new Error('Encrypted Cloud Sync object is invalid')
  try {
    const key = scryptSync(passphrase, Buffer.from(value.salt, 'base64'), 32)
    const decipher = createDecipheriv('aes-256-gcm', key, Buffer.from(value.iv, 'base64'))
    decipher.setAuthTag(Buffer.from(value.tag, 'base64'))
    return Buffer.concat([decipher.update(Buffer.from(value.data, 'base64')), decipher.final()])
  } catch { throw new Error('Cloud Sync passphrase is incorrect or the encrypted data was modified') }
}
class EncryptedProvider {
  constructor(provider, passphrase) { this.provider = provider; this.passphrase = passphrase }
  async put(key, body, options) { return this.provider.put(key, encryptedKey(key) ? encryptedEnvelope(body, this.passphrase) : body, options) }
  async getWithMeta(key) { const remote = await this.provider.getWithMeta(key); return { ...remote, body: encryptedKey(key) ? decryptEnvelope(remote.body, this.passphrase) : remote.body } }
  async get(key) { return (await this.getWithMeta(key)).body }
  async probe() { return this.provider.probe() }
}

export function providerFrom(settings, home = dshHome()) {
  let provider
  if (settings.provider.type === 'webdav') provider = new WebDavProvider(settings.provider)
  else if (isObjectStorageType(settings.provider.type)) provider = new S3Provider(settings.provider)
  else if (settings.provider.type === 'gist') provider = new GistProvider(settings.provider)
  else throw new Error(`Unsupported provider: ${settings.provider.type}`)
  if (settings.encryption?.enabled !== true) return provider
  const passphrase = encryptionKeys.get(resolve(home))
  if (passphrase === undefined) throw new Error('云同步已启用客户端加密，请先输入同步口令。')
  return new EncryptedProvider(provider, passphrase)
```

</details>

**依据 4 · 源码核查**：[lib/core.js:1129-1136](https://github.com/dickpy/dsh-cloud-sync/blob/50d2cfb2a0207f0ff0a34ba3959952a7326f8c6b/lib/core.js#L1129-L1136)

Gist 和关闭的源范围剔除源码归档。

```text
  const sourcesEnabled = settings.provider?.type !== 'gist' && settings.syncScope?.sources !== false
  const missingLocalSources = sourcesEnabled ? await backupReachableLocalSources({ home }) : []
  let local = await createSnapshot({ home })
  if (!sourcesEnabled) {
    local = { ...local, snapshot: { ...local.snapshot, sources: [] } }
    local.encoded = gzipSync(Buffer.from(JSON.stringify(local.snapshot)))
  }
  const provider = providerFrom(settings, home)
```

#### 缺口

- 真实权限、敏感字段筛选、未知配置字段与后端加密未运行核对
  **影响**：不能承诺所有本机资料或远端元信息都保密
  **进一步探讨**：先核对合成设置产物和专用存储访问范围

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样验证它值得替换手工搬迁？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

在已有私有存储且能备份原配置的两台测试设备上，可先观察一个合成 profile 的上传、差异、冲突选择和重启恢复。首次准备凭据、口令和范围，持续要维护后端、历史、权限及依赖，失败后按原备份恢复并核对云端对象与本机版本，现金、网络和人时均未知。自动同步受频率、锁定及冲突状态约束，先保持人工复核更便于追踪。可验证方案是把应用前的对象清单和实际恢复结果并列检查。以手工复制为基线，若它没有减少漏配和排查工时，或出现未选择的文件变化，就保留原流程。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:46-61](https://github.com/dickpy/dsh-cloud-sync/blob/50d2cfb2a0207f0ff0a34ba3959952a7326f8c6b/lib/index.js#L46-L61)

宿主提供差异、历史、推拉等路由，并在 effect 中管理定时器及释放。

<details>
<summary>查看原文（16行）</summary>

```text
    route('/api/dsh-cloud-sync/snapshot/diff', () => previewSyncChanges()),
    route('/api/dsh-cloud-sync/snapshot/history', () => listSnapshotHistory()),
    route('/api/dsh-cloud-sync/snapshot/push', input => synchronizeSnapshots({ strategy: input.strategy, resolveConflicts: input.resolveConflicts, selectedItems: input.selectedItems })),
    route('/api/dsh-cloud-sync/snapshot/pull', input => pullSnapshot({ apply: input.apply === true, snapshotKey: input.snapshotKey })),
    route('/api/dsh-cloud-sync/source/backup', input => backupLocalPlugin(input.directory)),
    route('/api/dsh-cloud-sync/inventory', input => getSyncInventory(input)),
    route('/api/dsh-cloud-sync/plugin/adopt-configured', input => adoptConfiguredPlugin(input)),
    route('/api/dsh-cloud-sync/plugin/install-configured', input => installConfiguredPlugin(input)),
    route('/api/dsh-cloud-sync/plugin/uninstall', input => uninstallPlugin(input)),
  ]
  ctx.effect(() => {
    const disposers = routes.map(item => ctx.webServer.register(item))
    let active = false
    const interval = setInterval(async () => { if (active) return; active = true; try { await runAutomaticSync() } catch {} finally { active = false } }, 60 * 1000)
    return () => { clearInterval(interval); disposers.forEach(dispose => dispose()) }
  }, 'dsh-cloud-sync: routes')
```

</details>

**依据 2 · 源码核查**：[lib/core.js:1125-1160](https://github.com/dickpy/dsh-cloud-sync/blob/50d2cfb2a0207f0ff0a34ba3959952a7326f8c6b/lib/core.js#L1125-L1160)

三种策略分岔，智能合并将冲突返回给上层，包含普通推送和历史分开写入。

<details>
<summary>查看原文（36行）</summary>

```text
  if (policy === 'cloud') {
    const restored = await pullSnapshot({ home, apply: true })
    return { strategy: policy, direction: 'downloaded', pnpmShims, ...restored }
  }
  const sourcesEnabled = settings.provider?.type !== 'gist' && settings.syncScope?.sources !== false
  const missingLocalSources = sourcesEnabled ? await backupReachableLocalSources({ home }) : []
  let local = await createSnapshot({ home })
  if (!sourcesEnabled) {
    local = { ...local, snapshot: { ...local.snapshot, sources: [] } }
    local.encoded = gzipSync(Buffer.from(JSON.stringify(local.snapshot)))
  }
  const provider = providerFrom(settings, home)
  let cloud; let cloudEtag
  try {
    const remote = await loadRemoteSnapshotData(provider)
    cloud = remote.snapshot
    cloudEtag = remote.etag
  } catch (error) {
    const message = error instanceof Error ? error.message : String(error)
    if (!message.includes('HTTP 404')) throw error
  }
  if (cloud === undefined || policy === 'local') {
    for (const source of local.snapshot.sources) await provider.put(source.objectKey, await readFile(join(syncRoot(home), 'archives', source.archive)))
    await provider.put('snapshots/latest.json.gz', local.encoded, { ifMatch: cloudEtag, ifNoneMatch: cloud === undefined })
    const history = await archiveHistory(provider, local.snapshot, local.encoded, { deviceId: settings.deviceId, deviceName: settings.deviceName, limit: settings.historyLimit, changes: cloud === undefined ? diffSnapshots({ profiles: [], sources: [] }, local.snapshot) : diffSnapshots(cloud, local.snapshot) })
    return { strategy: policy, direction: 'uploaded', pnpmShims, missingLocalSources, history, createdAt: local.snapshot.createdAt, profiles: local.snapshot.profiles.map(profile => profile.name), sources: local.snapshot.sources.map(source => source.name), sha256: local.sha256, byteLength: local.byteLength }
  }
  local = { ...local, snapshot: applySelectedItems(cloud, local.snapshot, selectedItems), encoded: undefined }
  if (!sourcesEnabled) local.snapshot.sources = []
  local.encoded = gzipSync(Buffer.from(JSON.stringify(local.snapshot)))
  const merged = mergeSnapshots(cloud, local.snapshot, resolveConflicts)
  if (merged.conflicts.length > 0) return { strategy: policy, direction: 'needs-choice', pnpmShims, missingLocalSources, conflicts: merged.conflicts }
  if (!sourcesEnabled) merged.snapshot.sources = []
  const result = await putMergedSnapshot(provider, merged.snapshot, home, cloudEtag)
  const history = await archiveHistory(provider, merged.snapshot, gzipSync(Buffer.from(JSON.stringify(merged.snapshot))), { deviceId: settings.deviceId, deviceName: settings.deviceName, limit: settings.historyLimit, changes: diffSnapshots(cloud, merged.snapshot) })
  return { strategy: policy, direction: 'merged', pnpmShims, missingLocalSources, history, ...result }
```

</details>

**依据 3 · 源码核查**：[lib/core.js:1447-1454](https://github.com/dickpy/dsh-cloud-sync/blob/50d2cfb2a0207f0ff0a34ba3959952a7326f8c6b/lib/core.js#L1447-L1454)

依赖安装延期到宿主重启，结果不能说明环境即刻可用。

```text
    await writeJson(manifestPath, manifest)
    await repairProfilePnpmConfig(target)
    // DSH may currently be loading this profile. Dependency installation is
    // deliberately deferred until the user restarts DSH.
    installations.push({ profile: profile.name, deferred: true })
  }
  await trimLocalBackups(home)
  return { createdAt: snapshot.createdAt, plan, restoredSources, installations, applied: true, backup, installDeferred: true, restartRequired: true }
```

**依据 4 · 源码核查**：[lib/core.js:1395-1406](https://github.com/dickpy/dsh-cloud-sync/blob/50d2cfb2a0207f0ff0a34ba3959952a7326f8c6b/lib/core.js#L1395-L1406)

自动策略受已配置、锁定、间隔、差异和冲突约束。

<details>
<summary>查看原文（12行）</summary>

```text
export async function runAutomaticSync({ home = dshHome() } = {}) {
  const settings = await loadSettings(home)
  if (settings.autoSync?.enabled !== true || !isProviderConfigured(settings.provider)) return { attempted: false, reason: 'disabled' }
  if (settings.encryption?.enabled === true && !encryptionKeys.has(resolve(home))) return { attempted: false, reason: 'locked' }
  const interval = settings.autoSync.intervalMinutes * 60_000
  const previous = automaticSyncRuns.get(resolve(home)) ?? 0
  if (Date.now() - previous < interval) return { attempted: false, reason: 'not-due' }
  automaticSyncRuns.set(resolve(home), Date.now())
  const preview = await previewSyncChanges({ home })
  if (preview.items.length === 0) return { attempted: false, reason: 'unchanged' }
  const result = await synchronizeSnapshots({ home, strategy: 'smart' })
  return result.direction === 'needs-choice' ? { attempted: true, synchronized: false, reason: 'conflicts', conflicts: result.conflicts } : { attempted: true, synchronized: true, result }
```

</details>

#### 缺口

- 重启恢复时间和上传代价未测
  **影响**：只支持私有、隔离、低风险的验证
  **进一步探讨**：记录合成配置的完整性、冲突可解释性和退出时长

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
