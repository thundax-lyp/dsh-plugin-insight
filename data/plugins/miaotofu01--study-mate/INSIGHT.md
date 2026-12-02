# StudyMate

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[1e4436c](https://github.com/Miaotofu01/Study-Mate/tree/1e4436c769f565297b0214e48d51d6b3b38a979f)

<!-- BEGIN META -->
[![GitHub ★ 1,588](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C588&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Miaotofu01/Study-Mate) [![npm 30d 7,451](https://img.shields.io/static/v1?label=npm+30d&message=7%2C451&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@yunmiao/studymate) [![最新发布 2026-11-25](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-25&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@yunmiao/studymate)
<!-- END META -->

> **功能**：结合课程生成、答疑和 DSH 网页学习笔记，支持保留草稿。

> **亮点**：[Q01](#research-q01) 在同一学习入口整理资源、笔记及课程

> **主要限制**：[Q02](#research-q02) 笔记冲突和课件掌握均需验收，实验另有运行边界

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
  - [Q01 · 课程与笔记如何在 DSH 会话连起来？](#detail-section-11)
  - [Q02 · 笔记保存、学习域和实验执行各自保护什么？](#detail-section-12)
  - [Q03 · 怎样验收学习而且能带走成果？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 自学一课并保留笔记和答疑过程

手工生成笔记并在独立会话答疑

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 界面 | 课程笔记和保存状态 | 固定源码，跨宿主可用和学习成效均未知 |
| 模型工具 | 课程与答疑 | 固定源码，跨宿主可用和学习成效均未知 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH Host 与网页 | 是 | 学习预设及宿主持久 | 手工整理课程和笔记 |
| 受控课程工作区 | 实验时 | 运行自选课程程序 | 只学习与记录，不运行实验 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 观察 | 选一节公开课程比较人工整理和笔记整理 | 与旧路径结果一致 |
| 退出 | 比较同样课程的人工作业与未见题结果 | 原流程可继续 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 一课和一次延迟复测 | 环境核对和对照 | 实际投入未测 |
| 退出 | 导出并核对笔记草稿，回人工计划 | 恢复及核对 | 实际耗时未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 实际增量 | 在同一学习入口整理资源、笔记及课程 | 任务收益及频率 |
| 退出 | 源码路径可查 | 实测恢复成本 |

> **思考**：[Q02](#research-q02) 笔记冲突和课件掌握均需验收，实验另有运行边界

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 在同一学习入口整理资源、笔记及课程

Host 注册学习入口，网页笔记借版本化持久适配保存

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 笔记冲突和课件掌握均需验收，实验另有运行边界

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 比较同样课程的人工作业与未见题结果

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查，真实宿主及用户任务未验。

- 已检查：作者 README、包清单、源码路径 bin/dsh-plugin.ts、client/notes/App.jsx、client/notes/host/bridge.jsx、lib/host/access.ts、lib/lab/runner.ts、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根插件的正常授权使用。
- 下一步：仅固定源码静读。

**分析版本**

- **仓库**：[Miaotofu01/Study-Mate](https://github.com/Miaotofu01/Study-Mate)
- **版本号**：2.1.0（[固定提交 1e4436c](https://github.com/Miaotofu01/Study-Mate/tree/1e4436c769f565297b0214e48d51d6b3b38a979f)）
- **版本日期**：2026-11-30（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 同等时长下，原位整理降低切换，有益于未见题成绩

仅固定源码静读。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 80 | 17081 | — | — | 344624 |
| .mjs | source | 24 | 4098 | 2981 | 886 | — |
| .ts | source | 88 | 26832 | 18560 | 6276 | — |
| .jsx | source | 20 | 4992 | 4394 | 355 | — |
| .js | source | 20 | 13705 | 10343 | 2579 | — |
| .mjs | test | 145 | 57543 | 46529 | 6871 | — |
| .js | example | 2 | 586 | 414 | 135 | — |
| .mjs | example | 16 | 2479 | 1816 | 511 | — |
| .md | test | 1 | 279 | — | — | 13391 |

</details>

**活跃度**

[![近30天新建 47](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=47&color=737b86&logo=github)](https://github.com/Miaotofu01/Study-Mate/issues?q=is%3Aissue+created%3A2026-11-02T06%3A20%3A43.774Z..2026-12-02T06%3A20%3A43.774Z) [![近30天关闭 61](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=61&color=737b86&logo=github)](https://github.com/Miaotofu01/Study-Mate/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T06%3A20%3A43.774Z..2026-12-02T06%3A20%3A43.774Z)

暂未获取：Issue 未关闭。

统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：对照上一成功稿 e268d37db2aba0b0c49f040907df3fcf6edf9a74 及当前 1e4436c769f565297b0214e48d51d6b3b38a979f。旧三题分别覆盖课程/答疑预设、域守卫与运行器、学习者掌握验证。Git 新增网页笔记及其持久客户端，修改 Host 入口和发布清单。Q01 接回原学习流程和新笔记，Q02 查彼此不同边界，Q03 延续未见题复测及退出。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 课程与笔记如何在 DSH 会话连起来？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

插件继续提供学习与答疑入口，新版增加宿主网页笔记面板。面板可读取笔记库，资源和布局由宿主持久适配接收，写入随版本。相对把课件和会话手工抄进独立笔记，它缩短引用和整理路径；真实复杂会话是否更快仍待比较。

#### 证据与依据

**依据 1 · 源码核查**：[bin/dsh-plugin.ts:1-32](https://github.com/Miaotofu01/Study-Mate/blob/1e4436c769f565297b0214e48d51d6b3b38a979f/bin/dsh-plugin.ts#L1-L32)

正式 Host 入口引入学习预设与网页路由

<details>
<summary>查看原文（32行）</summary>

```text
// StudyMate 的 DSH 插件入口（Host 半）。
//
// 四件事：
//   1. 注册两条预设：「学习模式」（原有行为，一字不变）与「答疑模式」（#104，阅读端的就地
//      答疑，只带一个只读的取课件工具）；
//   2. 挂**宿主层**（#138）：导出的任务类型、任务域那条阅读端路由、实验域的任务类型与台账、
//      文件监听（`registerStudyMateHost`，见 lib/tools/index.ts）；
//   3. 给阅读端（Client 半 lib/client.js）供学习工作区数据：
//      GET  /api/studymate/library   —— 整份快照，走宿主的 /api 认证通道，与其他插件取业务数据同一条路；
//      GET  /api/studymate/asset     —— 课件配图（二进制）；
//      GET/POST /api/studymate/reference —— 学生自加的参考资料：读取与写入（ADR-0010）。
//
// **原生工具不在这里**（#138）：九个学习工具 + 五个 `studymate_task_*` + 一个 `studymate_lab_run`
// 由「学习模式」预设那条插件行（`@yunmiao/studymate/learning-preset`）注册进**预设作用域**，
// 别的预设（含宿主内置的 standard）看不见它们。
//
// 三处刻意的写法，别顺手改回去：
//   · `lib/` 下的模块用**动态 import**，且在注入回调里才加载。这个文件会被
//     scripts/tests/test_bundle.mjs 单独拷进一个临时目录跑（那里没有 lib/），
//     顶层静态 import 会让「安装器边界失败」那条用例在解析期就崩掉。
//   · 路由与工具都不写成顶层 `inject: ['connection'|'tools']`。那样在没装那个服务的组合
//     （headless / tui，或更老的宿主）里整个插件都不会 apply，连预设都注册不上；
//     用 ctx.inject 只在服务就绪时挂上，缺了就不挂。ctx.inject 不存在时也不该炸。
//   · 注册**只**走 lib/tools/index.ts 那两个入口（宿主层 `registerStudyMateHost`、
//     agent 层 `registerStudyMateTools`）。#69/#70/#73/#74 往那个清单里各加一行，
//     不在这个文件里写具体工具。
import z from '@deepseek-ai/schemastery';

import { installPayload } from './studymate.mjs';

/* ── 原生配置（插件页「配置」那一页）────────────────────────────────────
   `workspace` 走**原生 config**：安装器写进 `studymate-config.yaml` 的那份仍是默认值，
```

</details>

**依据 2 · 源码核查**：[client/notes/host/bridge.jsx:346-355](https://github.com/Miaotofu01/Study-Mate/blob/1e4436c769f565297b0214e48d51d6b3b38a979f/client/notes/host/bridge.jsx#L346-L355)

资源和布局写入各带版本

<details>
<summary>查看原文（10行）</summary>

```text
    async loadStore(options = {}) { return request(null, options) },
    async upgradeStore() { return request({ operation: 'upgrade' }) },
    async saveResource(resource, expectedVersion) {
      const result = await request({ operation: 'resource', resource, expectedVersion: expectedVersion ?? null })
      return { resource: result.resource, version: result.version }
    },
    async saveLayout(layout, expectedVersion) {
      const result = await request({ operation: 'layout', layout, expectedVersion: expectedVersion ?? null })
      return { layout: result.layout, version: result.version }
    },
```

</details>

**依据 3 · 源码核查**：[client/notes/App.jsx:750-766](https://github.com/Miaotofu01/Study-Mate/blob/1e4436c769f565297b0214e48d51d6b3b38a979f/client/notes/App.jsx#L750-L766)

持久加载与冲突状态

<details>
<summary>查看原文（17行）</summary>

```text
  const openAssociation = () => manageAssociation(current.id);
  const ctx = { resources, openDocument, editingNode, setEditingNode, editingEdge, setEditingEdge, checkpoint, updateNodeText, commitEdgeLabel, toggleCardCollapsed, navigateCourse: onNavigateCourse, courseLibrary };
  const documentBody = current?.courseRef ? <CourseReference key={current.id} resource={current} library={courseLibrary} renderCourse={renderCourse} onNavigate={onNavigateCourse} canEdit={notesPersistence.canEdit} onChange={patch => updateResource(current.id, patch)} /> : currentMarkdown ? <NoteEditor key={current.id} resource={current} theme={theme} mode={documentMode} exportTarget={documentActions} onChange={markdown => updateResource(current.id, { markdown })} readOnly={referenceReadOnly || !notesPersistence.canEdit || !active} /> : isUnsupportedNote(current) ? <p className="unsupported-note" role="status">{nt('unsupported_note')}</p> : <div className="document-preview-pane">{current && ['image', 'svg', 'html'].includes(current.type) ? <div className="document-content"><MediaRenderer resource={current} className="media-preview document-media" /></div>
    : <div className="document-content"><h1>{current?.title}</h1><p>{current?.summary}</p>{current?.type === 'link' && <a href={current.url} target="_blank" rel="noopener noreferrer">{nt('open_web')}</a>}</div>}</div>;

  return <BoardContext.Provider value={ctx}><div ref={root} className={"app-shell v2 v3 v4 v5" + (hostTheme ? " is-hosted" : "")} data-theme={theme} data-resizing={resizing} style={{ '--v2-left-width': leftWidth + 'px', '--v2-right-width': rightWidth + 'px', '--v5-keep-left': leftWidth + 'px', '--v5-keep-right': rightWidth + 'px' }}>
    {notesPersistence.isNative && notesPersistence.loadState === 'loading' && <div className="persistence-gate" role="status"><p>{nt('loading_data')}</p></div>}
    {notesPersistence.isNative && notesPersistence.loadState === 'error' && <div className="persistence-gate persistence-gate--error" role="alert"><p>{nt('load_data_error')}</p><p>{notesPersistence.loadError?.message}</p><button className="button ghost" onClick={() => notesPersistence.reloadStore({ confirmDiscard: true })}>{nt('reload')}</button><button className="button ghost" onClick={() => notesPersistence.reloadStore({ confirmDiscard: true, skipCorrupt: true })}>{nt('load_rest')}</button></div>}
    {notesPersistence.isNative && notesPersistence.loadState === 'upgrade' && <div className="persistence-gate"><NotesStatus state={notesPersistence} dispatch={(name, ...args) => commands[name]?.(...args)} /></div>}
    {notesPersistence.isNative && notesPersistence.corrupt.length > 0 && <div className="persistence-corrupt-list" role="status">{notesPersistence.corrupt.map(entry => <div className="persistence-corrupt" key={entry.id}>{corruptMessage(entry, courseLibrary, folders, scene)}</div>)}</div>}
    {notesPersistence.isNative && notesPersistence.conflictKeys.length > 0 && <div className="persistence-conflict" role="alert"><p>{nt('conflict_data')}</p><button className="button ghost" onClick={() => { if (window.confirm(nt('retry_confirm'))) notesPersistence.conflictKeys.forEach(key => notesPersistence.resolveConflict(key, { discard: false })); }}>{nt('keep_retry')}</button></div>}
    <header className="topbar">
      <button className="icon-button topbar-panel-toggle topbar-panel-toggle--left" type="button" aria-label={nt(leftOpen ? 'close_files' : 'open_files')} title={nt(leftOpen ? 'close_files' : 'open_files')} aria-expanded={leftOpen} aria-controls="left-panel" onClick={() => setLeftOpen((value) => !value)}>{leftOpen ? <PanelLeftClose size={17} /> : <PanelLeftOpen size={17} />}</button>
      <div className="view-switch" aria-label={nt('main_view')}><button className={view === 'canvas' ? 'is-active' : ''} aria-pressed={view === 'canvas'} onClick={() => { setView('canvas'); setEditingNode(null); }}><LayoutDashboard size={13} />{nt('canvas')}</button><button className={view === 'document' ? 'is-active' : ''} aria-pressed={view === 'document'} onClick={() => openDocument(current?.id)}><FileText size={13} />{nt('document')}</button></div>
      <span className="topbar-spacer" />{notesPersistence.isNative && <div className="persistence-actions">
        {Object.values(notesPersistence.saveStatus).some(state => state.state === SaveState.ERROR) && <button className="button ghost" onClick={notesPersistence.retryAll}>{nt('retry_save')}</button>}
        {/* 草稿恢复按钮只在真实失败态出现（ERROR/CONFLICT 稳定存在直到解决）；
```

</details>

#### 缺口

- 目标宿主版本中的加载、预设与笔记协作
  **影响**：决定能否作为日常学习入口
  **进一步探讨**：选一节公开课程比较人工整理和笔记整理

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 笔记保存、学习域和实验执行各自保护什么？

**研究主题**：工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

应用对持久加载失败和冲突给独立状态。学习工具域守卫在回调前检查允许域及字段；这只约束经过该接线的操作。实验由运行器以无 shell 子进程执行，具有时限，程序的系统文件访问仍需要外部环境约束。

#### 证据与依据

**依据 1 · 源码核查**：[client/notes/host/bridge.jsx:346-355](https://github.com/Miaotofu01/Study-Mate/blob/1e4436c769f565297b0214e48d51d6b3b38a979f/client/notes/host/bridge.jsx#L346-L355)

资源和布局写入各带版本

<details>
<summary>查看原文（10行）</summary>

```text
    async loadStore(options = {}) { return request(null, options) },
    async upgradeStore() { return request({ operation: 'upgrade' }) },
    async saveResource(resource, expectedVersion) {
      const result = await request({ operation: 'resource', resource, expectedVersion: expectedVersion ?? null })
      return { resource: result.resource, version: result.version }
    },
    async saveLayout(layout, expectedVersion) {
      const result = await request({ operation: 'layout', layout, expectedVersion: expectedVersion ?? null })
      return { layout: result.layout, version: result.version }
    },
```

</details>

**依据 2 · 源码核查**：[client/notes/App.jsx:750-766](https://github.com/Miaotofu01/Study-Mate/blob/1e4436c769f565297b0214e48d51d6b3b38a979f/client/notes/App.jsx#L750-L766)

持久加载与冲突状态

<details>
<summary>查看原文（17行）</summary>

```text
  const openAssociation = () => manageAssociation(current.id);
  const ctx = { resources, openDocument, editingNode, setEditingNode, editingEdge, setEditingEdge, checkpoint, updateNodeText, commitEdgeLabel, toggleCardCollapsed, navigateCourse: onNavigateCourse, courseLibrary };
  const documentBody = current?.courseRef ? <CourseReference key={current.id} resource={current} library={courseLibrary} renderCourse={renderCourse} onNavigate={onNavigateCourse} canEdit={notesPersistence.canEdit} onChange={patch => updateResource(current.id, patch)} /> : currentMarkdown ? <NoteEditor key={current.id} resource={current} theme={theme} mode={documentMode} exportTarget={documentActions} onChange={markdown => updateResource(current.id, { markdown })} readOnly={referenceReadOnly || !notesPersistence.canEdit || !active} /> : isUnsupportedNote(current) ? <p className="unsupported-note" role="status">{nt('unsupported_note')}</p> : <div className="document-preview-pane">{current && ['image', 'svg', 'html'].includes(current.type) ? <div className="document-content"><MediaRenderer resource={current} className="media-preview document-media" /></div>
    : <div className="document-content"><h1>{current?.title}</h1><p>{current?.summary}</p>{current?.type === 'link' && <a href={current.url} target="_blank" rel="noopener noreferrer">{nt('open_web')}</a>}</div>}</div>;

  return <BoardContext.Provider value={ctx}><div ref={root} className={"app-shell v2 v3 v4 v5" + (hostTheme ? " is-hosted" : "")} data-theme={theme} data-resizing={resizing} style={{ '--v2-left-width': leftWidth + 'px', '--v2-right-width': rightWidth + 'px', '--v5-keep-left': leftWidth + 'px', '--v5-keep-right': rightWidth + 'px' }}>
    {notesPersistence.isNative && notesPersistence.loadState === 'loading' && <div className="persistence-gate" role="status"><p>{nt('loading_data')}</p></div>}
    {notesPersistence.isNative && notesPersistence.loadState === 'error' && <div className="persistence-gate persistence-gate--error" role="alert"><p>{nt('load_data_error')}</p><p>{notesPersistence.loadError?.message}</p><button className="button ghost" onClick={() => notesPersistence.reloadStore({ confirmDiscard: true })}>{nt('reload')}</button><button className="button ghost" onClick={() => notesPersistence.reloadStore({ confirmDiscard: true, skipCorrupt: true })}>{nt('load_rest')}</button></div>}
    {notesPersistence.isNative && notesPersistence.loadState === 'upgrade' && <div className="persistence-gate"><NotesStatus state={notesPersistence} dispatch={(name, ...args) => commands[name]?.(...args)} /></div>}
    {notesPersistence.isNative && notesPersistence.corrupt.length > 0 && <div className="persistence-corrupt-list" role="status">{notesPersistence.corrupt.map(entry => <div className="persistence-corrupt" key={entry.id}>{corruptMessage(entry, courseLibrary, folders, scene)}</div>)}</div>}
    {notesPersistence.isNative && notesPersistence.conflictKeys.length > 0 && <div className="persistence-conflict" role="alert"><p>{nt('conflict_data')}</p><button className="button ghost" onClick={() => { if (window.confirm(nt('retry_confirm'))) notesPersistence.conflictKeys.forEach(key => notesPersistence.resolveConflict(key, { discard: false })); }}>{nt('keep_retry')}</button></div>}
    <header className="topbar">
      <button className="icon-button topbar-panel-toggle topbar-panel-toggle--left" type="button" aria-label={nt(leftOpen ? 'close_files' : 'open_files')} title={nt(leftOpen ? 'close_files' : 'open_files')} aria-expanded={leftOpen} aria-controls="left-panel" onClick={() => setLeftOpen((value) => !value)}>{leftOpen ? <PanelLeftClose size={17} /> : <PanelLeftOpen size={17} />}</button>
      <div className="view-switch" aria-label={nt('main_view')}><button className={view === 'canvas' ? 'is-active' : ''} aria-pressed={view === 'canvas'} onClick={() => { setView('canvas'); setEditingNode(null); }}><LayoutDashboard size={13} />{nt('canvas')}</button><button className={view === 'document' ? 'is-active' : ''} aria-pressed={view === 'document'} onClick={() => openDocument(current?.id)}><FileText size={13} />{nt('document')}</button></div>
      <span className="topbar-spacer" />{notesPersistence.isNative && <div className="persistence-actions">
        {Object.values(notesPersistence.saveStatus).some(state => state.state === SaveState.ERROR) && <button className="button ghost" onClick={notesPersistence.retryAll}>{nt('retry_save')}</button>}
        {/* 草稿恢复按钮只在真实失败态出现（ERROR/CONFLICT 稳定存在直到解决）；
```

</details>

**依据 3 · 源码核查**：[lib/host/access.ts:160-194](https://github.com/Miaotofu01/Study-Mate/blob/1e4436c769f565297b0214e48d51d6b3b38a979f/lib/host/access.ts#L160-L194)

读写域与字段边界

<details>
<summary>查看原文（35行）</summary>

```text
    writes,
    read<T>(domain: Domain, target?: string, options?: unknown): T {
      if (!reads.includes(domain)) {
        throw new DomainViolationError({
          tool, action: 'read', domain, declared: reads,
          ...target === undefined ? {} : { target },
          why: '这个域不在工具声明的读域里',
        });
      }
      if (isWriteOnly(domain)) {
        throw new DomainViolationError({
          tool, action: 'read', domain, declared: reads,
          ...target === undefined ? {} : { target },
          why: '这个域是只写的（导出落点没有读法）',
        });
      }
      return load(domain, target, options) as T;
    },
    write<T>(domain: Domain, path: string, mutate: () => T): T {
      const patterns = writes[domain];
      if (!patterns || patterns.length === 0) {
        throw new DomainViolationError({
          tool, action: 'write', domain, target: path, declared: Object.keys(writes),
          why: '这个域不在工具声明的写域里',
        });
      }
      if (!patterns.some((pattern) => matchesPattern(pattern, path))) {
        throw new DomainViolationError({
          tool, action: 'write', domain, target: path, declared: patterns,
          why: '这个字段不在工具声明允许写的字段模式里',
        });
      }
      return mutate();
    },
  };
```

</details>

**依据 4 · 源码核查**：[lib/lab/runner.ts:254-270](https://github.com/Miaotofu01/Study-Mate/blob/1e4436c769f565297b0214e48d51d6b3b38a979f/lib/lab/runner.ts#L254-L270)

直接启动实验子进程

<details>
<summary>查看原文（17行）</summary>

```text
  let done = false;

  try {
    const finished = await new Promise<{ code: number | null; signal: NodeJS.Signals | null; error: string }>((resolve) => {
      let child;
      try {
        child = spawn(options.argv[0] as string, options.argv.slice(1), {
          cwd: options.cwd,
          env,
          shell: false,
          // POSIX 上自成进程组：杀的时候连孩子一起杀（见文件头第 4 条）
          detached: process.platform !== 'win32',
          stdio: ['ignore', 'pipe', 'pipe'],
        });
      } catch (error) {
        resolve({ code: null, signal: null, error: error instanceof Error ? error.message : String(error) });
        return;
```

</details>

**依据 5 · 源码核查**：[lib/lab/runner.ts:288-301](https://github.com/Miaotofu01/Study-Mate/blob/1e4436c769f565297b0214e48d51d6b3b38a979f/lib/lab/runner.ts#L288-L301)

对子进程超时取消

<details>
<summary>查看原文（14行）</summary>

```text
      const terminate = (why: '超时' | '取消'): void => {
        if (outcome === '跑完') outcome = why;
        killGroup('SIGTERM');
        const timer = setTimeout(() => killGroup('SIGKILL'), KILL_GRACE_MS);
        timer.unref?.();
        timers.push(timer);
      };

      const onAbort = (): void => terminate('取消');
      options.signal?.addEventListener('abort', onAbort, { once: true });
      const timeoutTimer = setTimeout(() => terminate('超时'), timeoutMs);
      timeoutTimer.unref?.();
      timers.push(timeoutTimer);

```

</details>

#### 缺口

- 两个标签页的实际冲突恢复以及实验隔离
  **影响**：决定能否保存重要笔记与运行课程代码
  **进一步探讨**：在临时工作区先只验证无执行的笔记流转

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样验收学习而且能带走成果？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

建议自学时频繁在课程、笔记与答疑间切换的人先观察。相较手工复制，它通过宿主持久适配保存面板中的资源和布局，提供草稿导出。用未见题和延迟复测确认是否真正掌握；若学习效果没有提升、账号环境不合或笔记恢复失败，导出草稿并回到手工学习计划。

#### 证据与依据

**依据 1 · 源码核查**：[client/notes/host/bridge.jsx:346-355](https://github.com/Miaotofu01/Study-Mate/blob/1e4436c769f565297b0214e48d51d6b3b38a979f/client/notes/host/bridge.jsx#L346-L355)

资源和布局写入各带版本

<details>
<summary>查看原文（10行）</summary>

```text
    async loadStore(options = {}) { return request(null, options) },
    async upgradeStore() { return request({ operation: 'upgrade' }) },
    async saveResource(resource, expectedVersion) {
      const result = await request({ operation: 'resource', resource, expectedVersion: expectedVersion ?? null })
      return { resource: result.resource, version: result.version }
    },
    async saveLayout(layout, expectedVersion) {
      const result = await request({ operation: 'layout', layout, expectedVersion: expectedVersion ?? null })
      return { layout: result.layout, version: result.version }
    },
```

</details>

**依据 2 · 源码核查**：[client/notes/App.jsx:750-766](https://github.com/Miaotofu01/Study-Mate/blob/1e4436c769f565297b0214e48d51d6b3b38a979f/client/notes/App.jsx#L750-L766)

持久加载与冲突状态

<details>
<summary>查看原文（17行）</summary>

```text
  const openAssociation = () => manageAssociation(current.id);
  const ctx = { resources, openDocument, editingNode, setEditingNode, editingEdge, setEditingEdge, checkpoint, updateNodeText, commitEdgeLabel, toggleCardCollapsed, navigateCourse: onNavigateCourse, courseLibrary };
  const documentBody = current?.courseRef ? <CourseReference key={current.id} resource={current} library={courseLibrary} renderCourse={renderCourse} onNavigate={onNavigateCourse} canEdit={notesPersistence.canEdit} onChange={patch => updateResource(current.id, patch)} /> : currentMarkdown ? <NoteEditor key={current.id} resource={current} theme={theme} mode={documentMode} exportTarget={documentActions} onChange={markdown => updateResource(current.id, { markdown })} readOnly={referenceReadOnly || !notesPersistence.canEdit || !active} /> : isUnsupportedNote(current) ? <p className="unsupported-note" role="status">{nt('unsupported_note')}</p> : <div className="document-preview-pane">{current && ['image', 'svg', 'html'].includes(current.type) ? <div className="document-content"><MediaRenderer resource={current} className="media-preview document-media" /></div>
    : <div className="document-content"><h1>{current?.title}</h1><p>{current?.summary}</p>{current?.type === 'link' && <a href={current.url} target="_blank" rel="noopener noreferrer">{nt('open_web')}</a>}</div>}</div>;

  return <BoardContext.Provider value={ctx}><div ref={root} className={"app-shell v2 v3 v4 v5" + (hostTheme ? " is-hosted" : "")} data-theme={theme} data-resizing={resizing} style={{ '--v2-left-width': leftWidth + 'px', '--v2-right-width': rightWidth + 'px', '--v5-keep-left': leftWidth + 'px', '--v5-keep-right': rightWidth + 'px' }}>
    {notesPersistence.isNative && notesPersistence.loadState === 'loading' && <div className="persistence-gate" role="status"><p>{nt('loading_data')}</p></div>}
    {notesPersistence.isNative && notesPersistence.loadState === 'error' && <div className="persistence-gate persistence-gate--error" role="alert"><p>{nt('load_data_error')}</p><p>{notesPersistence.loadError?.message}</p><button className="button ghost" onClick={() => notesPersistence.reloadStore({ confirmDiscard: true })}>{nt('reload')}</button><button className="button ghost" onClick={() => notesPersistence.reloadStore({ confirmDiscard: true, skipCorrupt: true })}>{nt('load_rest')}</button></div>}
    {notesPersistence.isNative && notesPersistence.loadState === 'upgrade' && <div className="persistence-gate"><NotesStatus state={notesPersistence} dispatch={(name, ...args) => commands[name]?.(...args)} /></div>}
    {notesPersistence.isNative && notesPersistence.corrupt.length > 0 && <div className="persistence-corrupt-list" role="status">{notesPersistence.corrupt.map(entry => <div className="persistence-corrupt" key={entry.id}>{corruptMessage(entry, courseLibrary, folders, scene)}</div>)}</div>}
    {notesPersistence.isNative && notesPersistence.conflictKeys.length > 0 && <div className="persistence-conflict" role="alert"><p>{nt('conflict_data')}</p><button className="button ghost" onClick={() => { if (window.confirm(nt('retry_confirm'))) notesPersistence.conflictKeys.forEach(key => notesPersistence.resolveConflict(key, { discard: false })); }}>{nt('keep_retry')}</button></div>}
    <header className="topbar">
      <button className="icon-button topbar-panel-toggle topbar-panel-toggle--left" type="button" aria-label={nt(leftOpen ? 'close_files' : 'open_files')} title={nt(leftOpen ? 'close_files' : 'open_files')} aria-expanded={leftOpen} aria-controls="left-panel" onClick={() => setLeftOpen((value) => !value)}>{leftOpen ? <PanelLeftClose size={17} /> : <PanelLeftOpen size={17} />}</button>
      <div className="view-switch" aria-label={nt('main_view')}><button className={view === 'canvas' ? 'is-active' : ''} aria-pressed={view === 'canvas'} onClick={() => { setView('canvas'); setEditingNode(null); }}><LayoutDashboard size={13} />{nt('canvas')}</button><button className={view === 'document' ? 'is-active' : ''} aria-pressed={view === 'document'} onClick={() => openDocument(current?.id)}><FileText size={13} />{nt('document')}</button></div>
      <span className="topbar-spacer" />{notesPersistence.isNative && <div className="persistence-actions">
        {Object.values(notesPersistence.saveStatus).some(state => state.state === SaveState.ERROR) && <button className="button ghost" onClick={notesPersistence.retryAll}>{nt('retry_save')}</button>}
        {/* 草稿恢复按钮只在真实失败态出现（ERROR/CONFLICT 稳定存在直到解决）；
```

</details>

**依据 3 · 源码核查**：[client/notes/App.jsx:452-457](https://github.com/Miaotofu01/Study-Mate/blob/1e4436c769f565297b0214e48d51d6b3b38a979f/client/notes/App.jsx#L452-L457)

笔记草稿导出

```text
    retry: notesPersistence.retryAll,
    reload: () => notesPersistence.reloadStore({ confirmDiscard: true }),
    retryConflicts() { if (window.confirm('保留本地最新草稿，并针对刚看到的文件版本重试保存？文件再次变化仍会停止。')) notesPersistence.conflictKeys.forEach(key => notesPersistence.resolveConflict(key, { discard: false })); },
    export() { const blob = new Blob([JSON.stringify(notesPersistence.exportDrafts(), null, 2)], { type: 'application/json' }); const url = URL.createObjectURL(blob); const a = document.createElement('a'); a.href = url; a.download = 'studymate-notes-draft.json'; a.click(); setTimeout(() => URL.revokeObjectURL(url), 1000); },
  };
  useEffect(() => {
```

#### 缺口

- 训练保持率、导出可读性与真实节省时间
  **影响**：决定是否长期采用
  **进一步探讨**：比较同样课程的人工作业与未见题结果

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
