# dsh-session-delete

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[9c5e47b](https://github.com/xohmai/dsh-session-delete/tree/9c5e47b1005970fdbb22ca99f0fab1dbac73959b)

<!-- BEGIN META -->
[![GitHub ★ 49](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=49&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/xohmai/dsh-session-delete) [![npm 30d 3,246](https://img.shields.io/static/v1?label=npm+30d&message=3%2C246&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-session-delete) [![最新发布 2026-08-19](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-19&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-session-delete)
<!-- END META -->

> **功能**：在 DSH 设置中管理会话归档、删除和回收站，支持按会话关系处理子会话。

> **亮点**：[Q01](#research-q01)、[Q02](#research-q02) 展示宿主归档之后的可追踪目录移动。[Q03](#research-q03) 将文件还原、目标冲突和侧栏恢复分开处理。

> **主要限制**：[Q02](#research-q02) 中归档、移动和元数据没有同一提交点，[Q03](#research-q03) 中恢复也允许子项失败。使用者尤其需要区分侧栏状态与实际资料。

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
  - [Q01 · 什么任务适用，对比归档多了什么？](#detail-section-11)
  - [Q02 · 批量范围、归档及移动如何在失败时变化？](#detail-section-12)
  - [Q03 · 恢复、清空和本地管控具有什么边界？](#detail-section-13)
  - [Q04 · 何种团队可继续观察，怎样验证误删控制？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：面向有较多已结束历史、希望核对归档与磁盘清理区别的本机 DSH 维护者。

侧栏只需整理时使用宿主归档。要移除会话原目录时，本插件增加回收站及可核查的恢复流程，但关键数据仍需独立备份。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 会话整理 | 按工作区和关系筛选 | 以宿主持久化状态为准 |
| 回收站 | 移入和恢复会话目录 | 元数据及无目标冲突才可恢复 |
| 归档管理 | 保持侧栏与实际状态可查 | 文件与显示可能分别完成 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| 宿主会话持久化与工作区服务 | 必需 | 枚举、归档与定位 | 无法确定目录则拒绝 |
| 兼容的 Web 设置区 | 界面需要 | 展示回收站和归档 | 无对应管理页 |
| 可写本机文件和独立备份 | 整理与恢复需要 | 搬移及核对 | 停止使用清理操作 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 准备 | 维护者在副本固定会话和关系 | 有可独立恢复备份 |
| 核对 | 用户分别检查目录、归档和回收站状态 | 任一不一致则停止 |
| 恢复验证 | 用户核对副本原文和侧栏 | 区分磁盘和 UI 状态 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次 | 副本与备份空间 | 匹配宿主和整理范围 | 金额未知 |
| 持续 | 回收站仍保存目录 | 复核父子关系和日志 | 实际释放量未知 |
| 恢复 | 另备空间与副本 | 检查部分状态和重名 | 失败恢复时间未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 会话搬移 | 先归档再移入回收站 | 中断后完整结果 |
| 恢复 | 检查冲突并把文件归位 | 所有宿主的侧栏恢复 |
| 级联 | 按父子关系逐项处理 | 实际范围和并行一致性 |

> **思考**：[Q02](#research-q02) 中归档、移动和元数据没有同一提交点，[Q03](#research-q03) 中恢复也允许子项失败。使用者尤其需要区分侧栏状态与实际资料。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01)、[Q02](#research-q02) 展示宿主归档之后的可追踪目录移动。[Q03](#research-q03) 将文件还原、目标冲突和侧栏恢复分开处理。

[Q03](#research-q03) 的冲突拒绝值得关注，[Q02](#research-q02) 的分步移动提示必须核对持久状态再算任务完成。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 中归档、移动和元数据没有同一提交点，[Q03](#research-q03) 中恢复也允许子项失败。使用者尤其需要区分侧栏状态与实际资料。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 建议观察。先验证备份、兼容和测试副本，遇到任何部分状态就暂停并继续使用宿主归档。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持归档、移动、按关系处理和恢复路径。实际部署版本、安全边界与恢复可靠性尚待验证。

- 已检查：作者 README、包清单、源码路径 README.md、src/index.js、src/client.js、SECURITY.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅核查固定根源码和作者说明。未运行插件、宿主、外部访问或任何删除动作。
- 下一步：仅在有授权的可丢弃本地副本固定父子关系及原文，分别核对归档、搬移、恢复和侧栏状态。

**分析版本**

- **仓库**：[xohmai/dsh-session-delete](https://github.com/xohmai/dsh-session-delete)
- **版本号**：0.6.0（[固定提交 9c5e47b](https://github.com/xohmai/dsh-session-delete/tree/9c5e47b1005970fdbb22ca99f0fab1dbac73959b)）
- **版本日期**：2026-11-20（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 推导逐项可核验的范围与恢复结果，并以误删、漏恢复和人工投入对照检验，尚未验证。

仅在有授权的可丢弃本地副本固定父子关系及原文，分别核对归档、搬移、恢复和侧栏状态。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 3 | 141 | — | — | 3260 |
| .js | source | 2 | 2593 | 2023 | 480 | — |
| .mjs | test | 2 | 1214 | 996 | 126 | — |
| .mjs | source | 1 | 56 | 34 | 15 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/xohmai/dsh-session-delete/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=1&color=737b86&logo=github)](https://github.com/xohmai/dsh-session-delete/issues?q=is%3Aissue+created%3A2026-10-31T07%3A40%3A10.738Z..2026-11-30T07%3A40%3A10.738Z) [![近30天关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/xohmai/dsh-session-delete/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-10-31T07%3A40%3A10.738Z..2026-11-30T07%3A40%3A10.738Z)



统计日期：2026-11-30。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：对需要整理积累会话的 DSH 维护者，回收站能否在控制误删和部分失败的前提下完成清理？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 什么任务适用，对比归档多了什么？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

适合本地 DSH 的维护者整理已结束的历史会话，尤需区分归档、移动到回收站以及清空。在上游的归档逻辑之外，宿主使用会话持久化服务定位文件，先归档，再移动目录并记录元数据，客户端在设置里提供工作区及回收站入口。仅需隐藏侧栏时使用宿主归档即可，频繁整理磁盘的用户才有理由加入另一本状态记录。

移动到回收站意味着暂时保留目录，不能用侧栏消失证明释放了磁盘空间。合格的清理应分别核对原位置、回收站及恢复后的会话原文。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:3-9](https://github.com/xohmai/dsh-session-delete/blob/9c5e47b1005970fdbb22ca99f0fab1dbac73959b/README.md#L3-L9)

作者区分归档、回收站、清空与操作范围。

```text
DSH（DeepSeek Harness）会话删除插件：官方「归档」只把会话移出侧栏，磁盘日志永久堆积——本插件补上真正的删除，先进回收站可还原。

- **归档会话**：已归档会话行内「还原」解除归档（侧栏原分组立即可见），或一键真删，支持勾选批量
- **全部会话**：按工作区分组，支持搜索、过滤、全选、批量删除，点击整行即可选中；父会话带「子会话 ×N」标记，孤儿会话可一键过滤清理
- **回收站**：按会话名称识别被删条目，多选批量还原（自动解除归档，一步回到侧栏）/ 彻底删除，或一键清空
- **级联删除**（v0.6.0）：删除任一会话时，以其 `parentSession` 链为据连带删除全部子代理子会话（运行中的跳过并提示）；还原主会话时它们一并归位
- 正在运行的会话拒绝删除；删除当前打开的会话时自动切到空白会话
```

**依据 2 · 源码核查**：[src/index.js:684-694](https://github.com/xohmai/dsh-session-delete/blob/9c5e47b1005970fdbb22ca99f0fab1dbac73959b/src/index.js#L684-L694)

调用宿主归档及会话目录定位。

<details>
<summary>查看原文（11行）</summary>

```text
    // 归档必须在文件移动之前：官方 sessionKnown 检查 live 或仍在持久化清单。
    // 已归档是幂等 no-op；调用方保证此刻会话一定 known（刚在清单里找到）。
    try {
      await ctx.workspaceRegistry.archiveSession(id)
    } catch (error) {
      throw httpError(500, 'ARCHIVE_FAILED', `归档失败：${error?.message ?? error}`)
    }

    const location = ctx.sessionPersistence.locate(header)
    if (!location || typeof location.path !== 'string') {
      throw httpError(500, 'UNSUPPORTED', '当前持久化后端无法定位会话目录')
```

</details>

**依据 3 · 源码核查**：[src/index.js:708-731](https://github.com/xohmai/dsh-session-delete/blob/9c5e47b1005970fdbb22ca99f0fab1dbac73959b/src/index.js#L708-L731)

搬移目录并写回收站元数据。

<details>
<summary>查看原文（24行）</summary>

```text
    const root = await trashRoot()
    const entryDir = join(root, entry)
    const dataDir = join(entryDir, 'data')
    await mkdir(entryDir, { recursive: true })
    try {
      await rename(dir, dataDir)
    } catch (error) {
      await rm(entryDir, { recursive: true, force: true }).catch(() => {})
      throw httpError(500, 'MOVE_FAILED', `移入回收站失败：${error?.message ?? error}`)
    }
    await writeFile(
      join(entryDir, 'meta.json'),
      JSON.stringify(
        {
          id,
          title,
          cwd: header.cwd ?? null,
          // 血缘随会话入站（issue #5）：cascadeOf 标记本条目由哪次级联删除带入，
          // restore 据此连带还原；parentSession/origin 供回收站 UI 标记子代理条目。
          ...(cascadeOf ? { cascadeOf } : {}),
          ...(header.parentSession === undefined ? {} : { parentSession: header.parentSession }),
          ...(header.origin === undefined ? {} : { origin: header.origin }),
          trashedAt: new Date().toISOString(),
          sizeBytes,
```

</details>

**依据 4 · 源码核查**：[src/client.js:1348-1352](https://github.com/xohmai/dsh-session-delete/blob/9c5e47b1005970fdbb22ca99f0fab1dbac73959b/src/client.js#L1348-L1352)

宿主设置页挂载。

```text
      })
      ctx.effect(() =>
        ctx.slots.inject('settings.section', () =>
          ctx.slots.register({ name: 'settings.section', id: 'session-delete', order: 20, label: () => NAV_LABEL }, ArchiveSettingsSection),
        ),
```

#### 缺口

- 宿主持久化和实际磁盘结果未验证
  **影响**：侧栏变化不证明磁盘清理
  **进一步探讨**：用可丢弃的会话副本核对目录和内容

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 批量范围、归档及移动如何在失败时变化？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

程序拒绝正在运行的主会话，按照父子索引选取后代，并在预先检查中跳过正在运行的子项。随后先移动主项，再逐一尝试剩余子项，失败的子项另记。选择主会话可能影响层级中的多个记录，因此开始前须验证范围，完成后看单项结果。运行检查发生在移动之前，不能由这段接线推出整个过程与宿主调度互斥。

归档先于目录移动，记录文件则写在移动之后。归档、文件与元数据是多个步骤。若移动后记录写失败，原目录已变动而回收站恢复需要元数据，不能以一次返回就判断一定能还原。侧栏事件也依赖实际宿主的会话广播。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.js:768-777](https://github.com/xohmai/dsh-session-delete/blob/9c5e47b1005970fdbb22ca99f0fab1dbac73959b/src/index.js#L768-L777)

主会话拒绝及子会话筛选。

<details>
<summary>查看原文（10行）</summary>

```text
    const agent = agentState(id)
    if (agent.running) throw httpError(409, 'RUNNING', '会话正在运行（模型或子代理未结束），请稍后再试')

    const descendants = cascade ? descendantsFrom(childrenIndex(byId), id) : []
    const skippedRunning = []
    const doomed = []
    for (const h of descendants) {
      if (agentState(h.id).running) skippedRunning.push(h.id)
      else doomed.push(h)
    }
```

</details>

**依据 2 · 源码核查**：[src/index.js:793-806](https://github.com/xohmai/dsh-session-delete/blob/9c5e47b1005970fdbb22ca99f0fab1dbac73959b/src/index.js#L793-L806)

逐项处理子会话并报告部分失败。

<details>
<summary>查看原文（14行）</summary>

```text
    const result = await trashOne(id, header, { title: titleOf(id) })
    const deleted = []
    const failed = []
    for (const h of doomed) {
      try {
        const r = await trashOne(h.id, h, { cascadeOf: id, title: titleOf(h.id) })
        deleted.push({ id: h.id, entry: r.entry ?? null })
      } catch (error) {
        failed.push({ id: h.id, message: String(error?.message ?? error) })
      }
    }
    if (deleted.length > 0 || skippedRunning.length > 0) {
      // 级联汇总行（每个子会话仍有各自的 delete 审计行，带 cascadeOf 可查）
      await audit('delete-cascade', { root: id, deleted: deleted.map((d) => d.id), skippedRunning })
```

</details>

**依据 3 · 源码核查**：[src/index.js:684-694](https://github.com/xohmai/dsh-session-delete/blob/9c5e47b1005970fdbb22ca99f0fab1dbac73959b/src/index.js#L684-L694)

先归档再定位文件。

<details>
<summary>查看原文（11行）</summary>

```text
    // 归档必须在文件移动之前：官方 sessionKnown 检查 live 或仍在持久化清单。
    // 已归档是幂等 no-op；调用方保证此刻会话一定 known（刚在清单里找到）。
    try {
      await ctx.workspaceRegistry.archiveSession(id)
    } catch (error) {
      throw httpError(500, 'ARCHIVE_FAILED', `归档失败：${error?.message ?? error}`)
    }

    const location = ctx.sessionPersistence.locate(header)
    if (!location || typeof location.path !== 'string') {
      throw httpError(500, 'UNSUPPORTED', '当前持久化后端无法定位会话目录')
```

</details>

**依据 4 · 源码核查**：[src/index.js:708-731](https://github.com/xohmai/dsh-session-delete/blob/9c5e47b1005970fdbb22ca99f0fab1dbac73959b/src/index.js#L708-L731)

移动后写元数据。

<details>
<summary>查看原文（24行）</summary>

```text
    const root = await trashRoot()
    const entryDir = join(root, entry)
    const dataDir = join(entryDir, 'data')
    await mkdir(entryDir, { recursive: true })
    try {
      await rename(dir, dataDir)
    } catch (error) {
      await rm(entryDir, { recursive: true, force: true }).catch(() => {})
      throw httpError(500, 'MOVE_FAILED', `移入回收站失败：${error?.message ?? error}`)
    }
    await writeFile(
      join(entryDir, 'meta.json'),
      JSON.stringify(
        {
          id,
          title,
          cwd: header.cwd ?? null,
          // 血缘随会话入站（issue #5）：cascadeOf 标记本条目由哪次级联删除带入，
          // restore 据此连带还原；parentSession/origin 供回收站 UI 标记子代理条目。
          ...(cascadeOf ? { cascadeOf } : {}),
          ...(header.parentSession === undefined ? {} : { parentSession: header.parentSession }),
          ...(header.origin === undefined ? {} : { origin: header.origin }),
          trashedAt: new Date().toISOString(),
          sizeBytes,
```

</details>

**依据 5 · 源码核查**：[src/index.js:743-751](https://github.com/xohmai/dsh-session-delete/blob/9c5e47b1005970fdbb22ca99f0fab1dbac73959b/src/index.js#L743-L751)

通过宿主事件通知侧栏。

```text
    const keptHidden = archivedSet().has(id)
    await audit('delete', { id, entry, keptHidden, ...(cascadeOf ? { cascadeOf } : {}) })
    // 关键修复：显式广播 api-session/removed，让 typert 协议把「会话已删除」
    // 推给所有客户端，客户端据此把残留行从 list store 里剪掉——没有这一步，
    // 冷会话被删后宿主不发任何帧，行会一直留在侧栏（点开即 session/not-found）。
    // mock/旧版 ctx 无 emit 时静默跳过（?. 防御）。
    ctx.emit?.('api-session/removed', id)
    recordCache.delete(id)
    return { id, ok: true, entry, keptHidden }
```

#### 缺口

- 并发状态变化、跨设备移动与写入中断未经验证
  **影响**：无法承诺批量原子完成及所有可恢复
  **进一步探讨**：首先在备份和独立副本里核对会话、文件和回执

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 恢复、清空和本地管控具有什么边界？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

还原需要回收站数据和有效元数据，宿主定位到同名现有目录时拒绝覆盖。恢复先把文件放回，解除归档随后尽力执行，所以有文件已归位但侧栏仍归档的分支。子项逐一恢复，个别失败不回滚已恢复项，汇总成功列表也不能代替全量核对。清空是删除回收站目录，不由本插件再提供恢复路径。

此包写入口有本地请求约束，但还需实际部署验证宿主访问控制。不要依据设置页出现判断远程访问受保护。持久化后端无法给出目录时，插件走明确拒绝。可把“文件已恢复”和“已解除归档”视为不同的人工验收标准。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.js:871-898](https://github.com/xohmai/dsh-session-delete/blob/9c5e47b1005970fdbb22ca99f0fab1dbac73959b/src/index.js#L871-L898)

恢复验证元数据、定位及目标冲突。

<details>
<summary>查看原文（28行）</summary>

```text
  async function restoreOne(entry) {
    const entryDir = await resolveTrashEntryDir(entry)
    const dataDir = join(entryDir, 'data')
    if ((await stat(dataDir).catch(() => undefined)) === undefined) {
      throw httpError(404, 'NOT_FOUND', '回收站条目不存在')
    }
    let meta
    try {
      meta = JSON.parse(await readFile(join(entryDir, 'meta.json'), 'utf8'))
    } catch {
      throw httpError(500, 'NO_META', '回收站条目缺少 meta.json，无法还原')
    }
    // meta.json 是磁盘文件，可能被篡改；id 过白名单后再交给 locate（纵深防御）。
    // 会话 id 一律取自 meta.json，绝不从条目名反解——条目名是 encodeEntrySegment
    // 的转义产物（`~XXXX`），仅作寻址（issue #3 修复约定，勿改成反解条目名）。
    if (typeof meta?.id !== 'string' || !ID_RE.test(meta.id)) {
      throw httpError(500, 'BAD_META', '回收站条目 meta.json 中的会话 id 非法')
    }
    const location = ctx.sessionPersistence.locate({ id: meta.id, cwd: typeof meta.cwd === 'string' ? meta.cwd : undefined })
    if (!location || typeof location.path !== 'string') {
      throw httpError(500, 'UNSUPPORTED', '当前持久化后端无法定位还原目标')
    }
    const targetDir = dirname(location.path)
    if ((await stat(targetDir).catch(() => undefined)) !== undefined) {
      throw httpError(409, 'EXISTS', '目标位置已存在同名会话目录，未还原')
    }
    await mkdir(dirname(targetDir), { recursive: true })
    await rename(dataDir, targetDir)
```

</details>

**依据 2 · 源码核查**：[src/index.js:899-912](https://github.com/xohmai/dsh-session-delete/blob/9c5e47b1005970fdbb22ca99f0fab1dbac73959b/src/index.js#L899-L912)

文件归位后才尝试解除归档。

<details>
<summary>查看原文（14行）</summary>

```text
    await rm(entryDir, { recursive: true, force: true }).catch(() => {})
    // 文件已归位，紧接着在线解除归档：会话直接回到侧栏原分组，一步到位。
    // 旧版 DSH（无内部状态机）保持旧行为：文件还原、归档态保留，由客户端
    // 提示离线 unhide 步骤——文件操作永远不因解档失败而回滚。
    let stillArchived = archivedSet().has(meta.id)
    if (stillArchived) {
      try {
        await unarchiveSession(meta.id)
      } catch {
        /* UNSUPPORTED（旧版）或内部失败：归档态保留，走提示路径 */
      }
      stillArchived = archivedSet().has(meta.id)
    }
    await audit('restore', { id: meta.id, entry, unarchived: !stillArchived })
```

</details>

**依据 3 · 源码核查**：[src/index.js:944-959](https://github.com/xohmai/dsh-session-delete/blob/9c5e47b1005970fdbb22ca99f0fab1dbac73959b/src/index.js#L944-L959)

级联恢复逐项进行，允许部分失败。

<details>
<summary>查看原文（16行）</summary>

```text
  async function restoreSession(entry) {
    const result = await restoreOne(entry)
    const cascadeRestored = []
    const kids = (await listTrash()).filter((i) => i.cascadeOf === result.id)
    for (const kid of kids) {
      try {
        const r = await restoreOne(kid.entry)
        cascadeRestored.push(r.id)
      } catch {
        /* 单条失败不回滚整批 */
      }
    }
    if (cascadeRestored.length > 0) {
      await audit('restore-cascade', { root: result.id, restored: cascadeRestored })
    }
    return { ...result, cascadeRestored }
```

</details>

**依据 4 · 源码核查**：[src/index.js:962-971](https://github.com/xohmai/dsh-session-delete/blob/9c5e47b1005970fdbb22ca99f0fab1dbac73959b/src/index.js#L962-L971)

清空直接处理现有回收站条目。

<details>
<summary>查看原文（10行）</summary>

```text
  async function purge(entry, all) {
    const root = await trashRoot()
    if (all) {
      const items = await listTrash()
      for (const item of items) await rm(join(root, item.entry), { recursive: true, force: true })
      // 归档 id 保留不摘（同 delete，见文件头第 5 步）：运行期间摘除会复活
      // 客户端残留行 / 宿主活会话；ghost 由宿主重启时的 reconcile 统一清理。
      // 审计带上全部被清条目的 id（issue #5 第 3 点：被删对象必须可追溯）。
      await audit('purge-all', { count: items.length, ids: items.map((i) => i.id) })
      return { ok: true, count: items.length }
```

</details>

**依据 5 · 源码核查**：[SECURITY.md:1-5](https://github.com/xohmai/dsh-session-delete/blob/9c5e47b1005970fdbb22ca99f0fab1dbac73959b/SECURITY.md#L1-L5)

项目公开描述本地边界与运行中拒绝。

```text
# Security notes

- All mutating HTTP routes require the custom header `x-dsh-plugin: session-delete` and bind to the local DSH web server (no CORS preflight answers).
- Session ids and trash entry names are validated against strict allowlists before any filesystem operation.
- Running sessions are refused (`409 RUNNING`); delete archives first, then moves data under `~/.dsh/trash/sessions/`.
```

#### 缺口

- 真实宿主部署权限、版本能力及完整恢复未知
  **影响**：目前不能承担关键会话的唯一备份
  **进一步探讨**：核对隔离副本的文件和侧栏，再确认权限配置

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 何种团队可继续观察，怎样验证误删控制？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

建议积累大量可替代历史、能够独立备份及维护本机 profile 的人观察。首次要匹配宿主持久化能力，准备可以考证的会话副本。持续的开销主要是回收站占用、检查关系和日志，恢复还要核实文件、归档状态及处理冲突。保留时间、空间和实际恢复时间未量化。

可测试假设是把影响范围、文件归位和显示变化拆成持久可核对的结果，并在清空前做独立确认。固定若干无业务数据的父子会话，比较现有回执与逐项结果的误删率、漏恢复率和人工时间。若用户没有更容易判定哪个对象可恢复，或结果与原文不一致，应只使用宿主归档加独立备份。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.js:793-806](https://github.com/xohmai/dsh-session-delete/blob/9c5e47b1005970fdbb22ca99f0fab1dbac73959b/src/index.js#L793-L806)

历史层级有逐项移动和失败分支。

<details>
<summary>查看原文（14行）</summary>

```text
    const result = await trashOne(id, header, { title: titleOf(id) })
    const deleted = []
    const failed = []
    for (const h of doomed) {
      try {
        const r = await trashOne(h.id, h, { cascadeOf: id, title: titleOf(h.id) })
        deleted.push({ id: h.id, entry: r.entry ?? null })
      } catch (error) {
        failed.push({ id: h.id, message: String(error?.message ?? error) })
      }
    }
    if (deleted.length > 0 || skippedRunning.length > 0) {
      // 级联汇总行（每个子会话仍有各自的 delete 审计行，带 cascadeOf 可查）
      await audit('delete-cascade', { root: id, deleted: deleted.map((d) => d.id), skippedRunning })
```

</details>

**依据 2 · 源码核查**：[src/index.js:899-912](https://github.com/xohmai/dsh-session-delete/blob/9c5e47b1005970fdbb22ca99f0fab1dbac73959b/src/index.js#L899-L912)

恢复动作和显示状态分开。

<details>
<summary>查看原文（14行）</summary>

```text
    await rm(entryDir, { recursive: true, force: true }).catch(() => {})
    // 文件已归位，紧接着在线解除归档：会话直接回到侧栏原分组，一步到位。
    // 旧版 DSH（无内部状态机）保持旧行为：文件还原、归档态保留，由客户端
    // 提示离线 unhide 步骤——文件操作永远不因解档失败而回滚。
    let stillArchived = archivedSet().has(meta.id)
    if (stillArchived) {
      try {
        await unarchiveSession(meta.id)
      } catch {
        /* UNSUPPORTED（旧版）或内部失败：归档态保留，走提示路径 */
      }
      stillArchived = archivedSet().has(meta.id)
    }
    await audit('restore', { id: meta.id, entry, unarchived: !stillArchived })
```

</details>

**依据 3 · 源码核查**：[src/index.js:944-959](https://github.com/xohmai/dsh-session-delete/blob/9c5e47b1005970fdbb22ca99f0fab1dbac73959b/src/index.js#L944-L959)

还原汇总只列成功的子项。

<details>
<summary>查看原文（16行）</summary>

```text
  async function restoreSession(entry) {
    const result = await restoreOne(entry)
    const cascadeRestored = []
    const kids = (await listTrash()).filter((i) => i.cascadeOf === result.id)
    for (const kid of kids) {
      try {
        const r = await restoreOne(kid.entry)
        cascadeRestored.push(r.id)
      } catch {
        /* 单条失败不回滚整批 */
      }
    }
    if (cascadeRestored.length > 0) {
      await audit('restore-cascade', { root: result.id, restored: cascadeRestored })
    }
    return { ...result, cascadeRestored }
```

</details>

#### 缺口

- 误删、恢复成功和总人工时间未测试
  **影响**：只能从源码形成有条件观察结论
  **进一步探讨**：在无真实数据测试环境比对原材料和全部影响对象

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
