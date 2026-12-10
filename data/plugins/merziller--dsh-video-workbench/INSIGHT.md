# 禾杨视频工坊

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[09524fa](https://github.com/Merziller/dsh-video-workbench/tree/09524fa05f976af3e1fd3a1fd3f48bf0d7a21c45)

<!-- BEGIN META -->
[![GitHub ★ 79](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=79&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Merziller/dsh-video-workbench)
<!-- END META -->

> **功能**：在 DSH 组织视频制作模式、工作台、流水线任务和质量检查，可交付成片及本地发布包。

> **亮点**：[Q01](#research-q01)、[Q02](#research-q02) 和 [Q04](#research-q04) 支持的贡献是用同一工程把 Agent 工具、任务状态、成片与本地交付包连在一起。

> **主要限制**：[Q02](#research-q02) 与 [Q03](#research-q03) 显示渲染完成和质检通过属于独立状态，交付时需读取质检并人工审片。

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
  - [Q01 · 在 DSH 中，短视频制作怎样从 Agent 进入可复核的工作台？](#detail-section-11)
  - [Q02 · 流水线如何把任务状态、渲染和重试接起来？](#detail-section-12)
  - [Q03 · 在什么条件下会产出可用成片，有哪些质检和计费边界？](#detail-section-13)
  - [Q04 · 怎样取出可交付文件并避免把包生成当成验收？](#detail-section-14)
  - [Q05 · 按镜头依赖缩减返工范围能否让短片改稿更便宜？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要把短视频脚本、镜头调整、出片和审片串联，并保留可重新打开的工程。

用单独 Agent 生成脚本，手工在视频剪辑器和命令行中处理素材、成片及验收。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

#### 可用能力

| 能力 | 用途 | 边界 |
| --- | --- | --- |
| 视频工作台 | 在 DSH 操作和预览项目 | 需要对应宿主服务 |
| 任务流水线 | 跟踪阶段和渲染进度 | 恢复与局部重渲染待验证 |
| 质量检查 | 将失败、跳过和警告落到结果 | 成片仍需人工评估 |
| 发布包 | 复制 MP4 并附有条件的文件 | 需检查封面和质检是否具备 |

**流程与依赖**

#### 启动与依赖

| 条件 | 适用范围 | 缺失时 |
| --- | --- | --- |
| DSH Web 和 Node | 根装载及界面 | 工作台或工具不能加载 |
| FFmpeg、FFprobe 与渲染栈 | 本地视频编码及质检 | 渲染或对应检查失败 |
| 模型和云媒体凭据 | 所选外部生成功能 | 相关阶段无法完成 |

#### 启动步骤

| 步骤 | 动作 | 验收 |
| --- | --- | --- |
| 建项目 | 用自有素材开三镜头样片 | 工程及素材引用可重开 |
| 出片 | 执行本地渲染并看任务面板 | 生成可播放 MP4 |
| 发布包检查 | 复核画面音轨与报告 | 所需文件齐全并符合样片目标 |

**效果与成本**

#### 成本

| 阶段 | 资源 | 人工与未知 |
| --- | --- | --- |
| 首次 | 渲染运行时和磁盘 | 环境准备时长未实测 |
| 持续 | CPU、内存、磁盘及可选模型支出 | 审片、修字幕和检查镜头 |
| 退出 | 保留工程和独立 MP4 | 继续逐镜编辑的迁移成本未知 |

#### 效果

| 结果 | 证据 | 未知 |
| --- | --- | --- |
| 项目到渲染 | 工作台、任务状态和工具路径 | 不同 DSH 版本实际兼容 |
| 成片复核 | 质检分级、可附报告与九宫格 | 质检覆盖和误判 |
| 交接 | 写出本地发布包 | 其他剪辑工具中的项目兼容 |

> **思考**：[Q02](#research-q02) 与 [Q03](#research-q03) 显示渲染完成和质检通过属于独立状态，交付时需读取质检并人工审片。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01)、[Q02](#research-q02) 和 [Q04](#research-q04) 支持的贡献是用同一工程把 Agent 工具、任务状态、成片与本地交付包连在一起。

[Q02](#research-q02) 的任务状态和中止信号进入渲染，[Q03](#research-q03) 的跳过与失败能与成片状态分开追踪。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 与 [Q03](#research-q03) 显示渲染完成和质检通过属于独立状态，交付时需读取质检并人工审片。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 建议在隔离 DSH profile 用自有三镜头的本地短片试用，读发布包前先核对产出、质检状态和实际视听。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已定位 DSH 根入口、后台流水线、质检状态和发布包。未实际生成视频或验证供应商。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、index.js、packages/dsh-preset-video/index.js、packages/dsh-web-video-workbench/lib/index.js、packages/dsh-web-video-workbench/lib/client.js、packages/dsh-tool-media/pipeline-orchestrator.js、package.json、README.md、packages/dsh-tool-video-suite/qa-checker.js、packages/dsh-tool-media/publish-pack.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码核查仅覆盖 DSH 根套件、流水线、质检、成片和本地发布包，未安装或渲染视频，未核验其他宿主、外部供应商、授权与费用。
- 下一步：在隔离环境核对本地低分辨率短片从建项目到播放及发布包完整，并执行一次取消和后续重试验证。

**分析版本**

- **仓库**：[Merziller/dsh-video-workbench](https://github.com/Merziller/dsh-video-workbench)
- **版本号**：2.0.0（[固定提交 09524fa](https://github.com/Merziller/dsh-video-workbench/tree/09524fa05f976af3e1fd3a1fd3f48bf0d7a21c45)）
- **版本日期**：2026-12-06（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 提出按镜头依赖记录失效范围，并用单镜、转场和母带改动对照完整重渲染。

在隔离环境核对本地低分辨率短片从建项目到播放及发布包完整，并执行一次取消和后续重试验证。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 22 | 2376 | — | — | 51102 |
| .mjs | source | 21 | 12224 | 10950 | 786 | — |
| .cjs | source | 3 | 487 | 429 | 37 | — |
| .js | source | 187 | 167588 | 148099 | 13765 | — |
| .md | example | 2 | 73 | — | — | 3040 |
| .ts | example | 4 | 40 | 34 | 0 | — |
| .tsx | example | 22 | 14762 | 13773 | 469 | — |
| .tsx | source | 2 | 3289 | 2978 | 161 | — |
| .mjs | test | 43 | 19074 | 16705 | 1762 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Merziller/dsh-video-workbench/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/Merziller/dsh-video-workbench/issues?q=is%3Aissue+created%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Merziller/dsh-video-workbench/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查短片制作在 DSH 内如何从工程到成片，并定位交接、恢复与质检边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 在 DSH 中，短视频制作怎样从 Agent 进入可复核的工作台？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

视频制作者可把构思、镜头整理、渲染和验收留在同一工程。相对把脚本、素材和 FFmpeg 命令分散交接，组合包的根入口挂载视频预设与 Web 插件，预设子插件装配配音、数字人、视频和媒体工具，并按宿主可用的注册方式提供视频制作模式。Web 路由通过已注入的 connection 注册，工作台进入主界面与侧栏。实际贡献是模型工具、任务状态及最终文件指向同一项目，使用者可复看镜头和质检结果。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:18-25](https://github.com/Merziller/dsh-video-workbench/blob/09524fa05f976af3e1fd3a1fd3f48bf0d7a21c45/index.js#L18-L25)

根组合加载预设与工作台。

```text
export function apply(ctx) {
  try {
    ctx.plugin(PresetVideoPlugin)
  } catch {}
  try {
    ctx.plugin(WebVideoWorkbenchPlugin)
  } catch {}
}
```

**依据 2 · 源码核查**：[packages/dsh-preset-video/index.js:247-279](https://github.com/Merziller/dsh-video-workbench/blob/09524fa05f976af3e1fd3a1fd3f48bf0d7a21c45/packages/dsh-preset-video/index.js#L247-L279)

子工具插件与两类预设登记方式。

<details>
<summary>查看原文（33行）</summary>

```text
  // 1. Register local TTS, Video Suite, and Media Production tools directly in current context
  for (const subPlugin of [LocalTtsPlugin, AvatarPlugin, VideoSuitePlugin, MediaPlugin]) {
    try {
      ctx.plugin(subPlugin)
    } catch {}
  }

  // 2. Register the `视频制作模式` (id: `video-maker`) preset safely if `agentPresets` service is available
  try {
    ctx.inject(['agentPresets'], (innerCtx) => {
      try {
        const reg = innerCtx?.agentPresets
        if (!reg) return
        if (typeof reg.register !== 'function') {
          // DSH NEXT reads presets from <dshHome>/.agent-presets/<id>/ at startup instead of taking register() calls:
          // write (or refresh) our own folder there; 「视频制作模式」 shows up in the mode list after DSH restarts
          try {
            const version = JSON.parse(readFileSync(join(PACKAGE_ROOT, 'package.json'), 'utf8')).version || ''
            const res = installVideoMakerPresetFolder({ personaText: VIDEO_MAKER_SYSTEM_PROMPT, version })
            if (res.action === 'created' || res.action === 'updated') console.log(`[dsh-video-workbench] 「视频制作模式」 preset ${res.action}: ${res.path}（重启 DSH 后可在模式列表里选择）`)
            else if (res.action === 'kept-user') console.log(`[dsh-video-workbench] ${res.reason}: ${res.path}`)
          } catch {}
          return
        }
        if (reg.definitions instanceof Map && reg.definitions.has('video-maker')) return
        if (typeof reg.get === 'function') {
          try {
            if (reg.get('video-maker')) return
          } catch {}
        }
        const res = reg.register({
          id: 'video-maker',
          name: '视频制作模式',
```

</details>

**依据 3 · 源码核查**：[packages/dsh-web-video-workbench/lib/index.js:2894-2925](https://github.com/Merziller/dsh-video-workbench/blob/09524fa05f976af3e1fd3a1fd3f48bf0d7a21c45/packages/dsh-web-video-workbench/lib/index.js#L2894-L2925)

宿主连接注册、Jobs 桥和 Web 模块。

<details>
<summary>查看原文（32行）</summary>

```text
    for (const r of routes) {
      try {
        innerCtx.connection.fetch.register({
          path: r.path,
          methods: r.methods,
          requestBody: 'buffered',
          fetch: handleWorkbenchApiRequest,
        })
      } catch {}
    }
  })

  // Optional native DSH Jobs bridge (never listed in mandatory `inject` so standalone/self-test works cleanly).
  // Always through `ctx.inject`: newer Cordis hosts throw on reading an un-injected service (`ctx.jobs`), which used to
  // abort this block before the inject fallback was reached.
  try {
    if (typeof ctx.inject === 'function') {
      ctx.inject(['jobs'], (innerCtx) => {
        if (innerCtx?.jobs) taskManager.attachDshJobs(innerCtx.jobs)
      })
    }
  } catch {}

  // 2. Inject Frontend Module (`lib/client.js`) into DSH Web UI when webui service is available
  try {
    ctx.inject(['webui'], (innerCtx) => {
      innerCtx?.webui?.addStaticModule?.({
        id: 'dsh-video-workbench',
        path: join(__dirname, 'client.js'),
      })
    })
  } catch {}
```

</details>

**依据 4 · 源码核查**：[packages/dsh-web-video-workbench/lib/client.js:4174-4185](https://github.com/Merziller/dsh-video-workbench/blob/09524fa05f976af3e1fd3a1fd3f48bf0d7a21c45/packages/dsh-web-video-workbench/lib/client.js#L4174-L4185)

主区和侧栏实际入口。

<details>
<summary>查看原文（12行）</summary>

```text
            ctx.slots.register(
              { name: 'main', key: 'video-workbench', label: BRAND_NAME },
              MainVideoWorkbenchPanel,
            ),
          )
          ctx.slots.inject('sidebar.panellist', () =>
            ctx.slots.register(
              { name: 'sidebar.panellist', id: 'video-workbench', label: BRAND_NAME, order: 65 },
              SidebarVideoIcon,
            ),
          )
          const videoToolKeys = [
```

</details>

#### 缺口

- 未在固定 DSH 中核查两类预设方式。
  **影响**：静态注册不能替代真机查看预设、面板和工具可见性。
  **进一步探讨**：用隔离 profile 观察预设、项目入口和一次本地工具调用。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 流水线如何把任务状态、渲染和重试接起来？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

口播剪辑与 AI 短片创建相应的运行记录，后台入口返回已启动的记录。默认执行工厂供已持久化运行重试。渲染阶段若未完成则等待暂停恢复后执行，转发进度和中止信号。完成函数返回成片路径、截图和质检状态；即使有自动质检失败，渲染任务仍能显示完成及警告。重试依据任务状态，源码不能证明在任意修改后可复用所有旧缓存或重启必定可恢复，需要核验实际项目及输出。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-tool-media/pipeline-orchestrator.js:1916-1957](https://github.com/Merziller/dsh-video-workbench/blob/09524fa05f976af3e1fd3a1fd3f48bf0d7a21c45/packages/dsh-tool-media/pipeline-orchestrator.js#L1916-L1957)

运行工厂、口播与 AI 模式及后台入口。

<details>
<summary>查看原文（42行）</summary>

```text
// Register default runner factory so historical persisted runs remain retryable across daemon restarts
taskManager.setDefaultRunnerFactory(() => executeMultiAgentRunnerGuarded)

/**
 * Start a 4-Agent pipeline in the background (returns immediately with runId + initial status).
 */
function createNormalizedPipelineRun(spec = {}) {
  if (!spec.projectDir) throw new Error('projectDir is required')
  spec.productionType = normalizeProductionType(spec.productionType)
  if (spec.productionType === 'talk-edit') {
    const title = String(spec.displayTitle || spec.title || '').trim()
    return taskManager.createRun({
      projectDir: spec.projectDir,
      title: `口播剪辑 · ${title || '真人出镜视频'}`,
      topic: title,
      mode: 'talk-edit',
      spec,
      subtasks: TALK_EDIT_SUBTASKS,
    })
  }
  const { modeLabel, mode } = resolvePipelineMode(spec.mode)
  const briefView = splitDirectorBrief(spec)
  return taskManager.createRun({
    projectDir: spec.projectDir,
    title: `${modeLabel} · ${briefView.displayTitle || '视觉作品'}`,
    topic: briefView.topic || '',
    mode,
    spec,
  })
}

export async function startPipelineBackground(spec = {}) {
  const run = createNormalizedPipelineRun(spec)
  const started = await taskManager.startRun(run.id, executeMultiAgentRunnerGuarded)
  started.promise.catch(() => {})
  return started.run
}

/**
 * Synchronous pipeline entrypoint for MCP/Cordis tool call `run_agent_pipeline`.
 */
export async function runMultiAgentPipeline(spec = {}) {
```

</details>

**依据 2 · 源码核查**：[packages/dsh-tool-media/pipeline-orchestrator.js:1764-1786](https://github.com/Merziller/dsh-video-workbench/blob/09524fa05f976af3e1fd3a1fd3f48bf0d7a21c45/packages/dsh-tool-media/pipeline-orchestrator.js#L1764-L1786)

渲染、暂停和任务进度。

<details>
<summary>查看原文（23行）</summary>

```text
  let finalRender = null
  if (!isDoneTask(run, 't-render')) {
    await waitIfPaused('t-render')
    updateTask('t-render', {
      status: 'running',
      progress: 8,
      message: `正在启动 ${engine.toUpperCase()} 全帧率高清渲染与自动音画质检...`,
    })

    finalRender = await executeVideoRender({
      projectDir: absDir,
      engine,
      signal,
      onProgress: (p) => {
        const rawPct = p && typeof p === 'object' ? (p.progress ?? p.pct) : undefined
        updateTask('t-render', {
          status: 'running',
          progress: Math.max(8, Math.min(97, Number(rawPct) || 50)),
          message: p?.message || '全帧率编码渲染中...',
          log: false,
        })
      },
    })
```

</details>

**依据 3 · 源码核查**：[packages/dsh-tool-media/pipeline-orchestrator.js:1809-1841](https://github.com/Merziller/dsh-video-workbench/blob/09524fa05f976af3e1fd3a1fd3f48bf0d7a21c45/packages/dsh-tool-media/pipeline-orchestrator.js#L1809-L1841)

完成状态与质检使用不同字段。

<details>
<summary>查看原文（33行）</summary>

```text
    // the automatic QA after the render: every failed check is a warning the user sees, never a silent "completed"
    const qaRep = finalRender?.qaReport || finalRender?.qa || null
    const qaFailed = qaRep && qaRep.passed === false ? (Array.isArray(qaRep.checks) ? qaRep.checks : []).filter((c) => c && c.passed === false) : []
    for (const c of qaFailed.slice(0, 4)) {
      warnUser('motion_qa', `⚠ 成片质检未通过：${c.name || c.id || '未命名检查'}${c.value ? ` — ${String(c.value).slice(0, 180)}` : ''}`)
      // where it happens (e.g. the held-picture check lists each long hold with its time range and scene ids)
      for (const d of (Array.isArray(c.details) ? c.details : []).slice(0, 6)) appendLog('motion_qa', `   · ${String(d).slice(0, 200)}`)
    }
    if (qaRep && qaRep.passed === false && qaFailed.length === 0) warnUser('motion_qa', '⚠ 成片质检未通过（详见 output/qa_report.json）')
    // checks that passed at the limit (severity "warning", e.g. flashes at exactly 3/s) are shown as hints, not failures
    const qaHints = qaRep ? (Array.isArray(qaRep.checks) ? qaRep.checks : []).filter((c) => c && c.passed !== false && c.severity === 'warning') : []
    for (const c of qaHints.slice(0, 4)) {
      appendLog('motion_qa', `ℹ 质检提示（未超标）：${c.name || c.id || '未命名检查'}${c.value ? ` — ${String(c.value).slice(0, 180)}` : ''}`)
    }
    updateTask('t-render', {
      status: 'completed',
      progress: 100,
      message: `成品导出成功：${finalRender.resolution} · ${finalRender.durationSec}s (${Math.round((finalRender.fileSizeBytes || 0) / 1024)} KB)${qaRep ? (qaRep.passed === false ? ` · ⚠ 质检 ${Math.max(1, qaFailed.length)} 项未通过` : qaHints.length ? ` · 质检通过（${qaHints.length} 项提示）` : ' · 质检通过') : ''}`,
    })
  }

  const qaFinal = finalRender?.qaReport || finalRender?.qa || null
  return {
    ok: true,
    projectDir: absDir,
    engine,
    mode,
    outputPath: finalRender?.outputPath || join(absDir, 'output', 'final.mp4'),
    snapshotPath: finalRender?.snapshotPath || join(absDir, 'output', 'snapshot-3x3.png'),
    qa: qaFinal,
    qaPassed: qaFinal ? qaFinal.passed !== false : null,
    warnings: runWarnings,
  }
```

</details>

#### 缺口

- 未做失败中止后重开再试的实测。
  **影响**：不能承诺各阶段恢复和产物一致性。
  **进一步探讨**：人为中止本地短片渲染，重启后核对阶段记录和实际 MP4。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 在什么条件下会产出可用成片，有哪些质检和计费边界？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

包要求 Node 20+，依赖包含 FFmpeg、FFprobe、Remotion 及渲染栈，本地出片仍要在目标系统上核对可运行性。外部生图、视频或音乐是可选路径，实际可用服务取决于个人凭据、网络和账户。流水线将已经识别的账单类错误记为不可重试并失败退出，但这不能证明所有外部费用已知或都能提前阻断。质检汇总明确区分通过、带提示、部分跳过与失败，跳过的项目不计通过。成片存在和动画音质人工验收需分别查。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:26-41](https://github.com/Merziller/dsh-video-workbench/blob/09524fa05f976af3e1fd3a1fd3f48bf0d7a21c45/package.json#L26-L41)

Node 和包入口。

<details>
<summary>查看原文（16行）</summary>

```text
  "type": "module",
  "engines": {
    "node": ">=20.0.0"
  },
  "main": "./index.js",
  "bin": {
    "dsh-video-workbench": "./bin/dsh-video-cli.mjs",
    "dsh-video-mcp": "./bin/dsh-video-mcp.mjs"
  },
  "exports": {
    ".": "./index.js",
    "./mcp": "./bin/dsh-video-mcp.mjs",
    "./cli": "./bin/dsh-video-cli.mjs",
    "./client": "./packages/dsh-web-video-workbench/lib/client.js",
    "./cordis.patch.yml": "./cordis.patch.yml",
    "./package.json": "./package.json"
```

</details>

**依据 2 · 源码核查**：[package.json:105-113](https://github.com/Merziller/dsh-video-workbench/blob/09524fa05f976af3e1fd3a1fd3f48bf0d7a21c45/package.json#L105-L113)

视频处理栈依赖。

```text
  "dependencies": {
    "@ffmpeg-installer/ffmpeg": "^1.1.0",
    "@ffprobe-installer/ffprobe": "^2.1.2",
    "@react-three/fiber": "^8.18.0",
    "@remotion/bundler": "4.0.542",
    "@remotion/cli": "4.0.542",
    "@remotion/motion-blur": "4.0.542",
    "@remotion/renderer": "4.0.542",
    "@remotion/three": "4.0.542",
```

**依据 3 · 源码核查**：[README.md:154-156](https://github.com/Merziller/dsh-video-workbench/blob/09524fa05f976af3e1fd3a1fd3f48bf0d7a21c45/README.md#L154-L156)

作者列明可选云媒体。

```text
>   3. **🥁 全品类自适应音画节拍与声学母带引擎**：不再局限于历史高燃！FFmpeg 节拍量化、48kHz 程序化音效调色盘（战斗/键鼠 UI/雷达科普/数据计数/轻喜剧弹簧/快门/人文风铃）、镜头律动强度与 EBU R128 响度混音全面按 10+ 体裁与 AI 导演 `audioProfile` 自动跟随匹配；
>   4. **⚖️ 参考视频 vs 复刻成品「左右分屏 / 拉帘同步对比播放器」** + **🎞️ 4 轨可视化时间轴微调台**（缩放、节拍吸附、调时长、换镜序、点切转场、48kHz 音效增删与 BGM 音量实时调节）；
>   5. **☁️ 可选 BYOK 云端生图 / 生视频 / 音乐与音频中心**：内置火山方舟 **即梦 Seedream / Seedance**、**可灵 Kling (JWT/Bearer)**、**Flux Pro / Fal**、**Suno Music**、**MiniMax Music-2.0 / Speech-02-HD / 海螺视频**、**ElevenLabs**，且**图片、视频、音频三大类全部开放自定义 HTTP JSON 协议**（支持同步与异步轮询）；
```

**依据 4 · 源码核查**：[packages/dsh-tool-media/pipeline-orchestrator.js:1850-1874](https://github.com/Merziller/dsh-video-workbench/blob/09524fa05f976af3e1fd3a1fd3f48bf0d7a21c45/packages/dsh-tool-media/pipeline-orchestrator.js#L1850-L1874)

识别出的账单失败停止重试。

<details>
<summary>查看原文（25行）</summary>

```text
export async function runWithBillingGuard(runner, run, helpers) {
  delete run.errorKind
  delete run.billingStop
  try {
    return await runner(run, helpers)
  } catch (err) {
    if (err?.name !== 'AbortError' && !helpers?.signal?.aborted && isBillingError(err)) {
      const billingErr = toBillingError(err, { scope: err?.scope || 'cloud', provider: err?.provider || '' })
      run.errorKind = 'billing'
      run.billingStop = {
        at: new Date().toISOString(),
        scope: billingErr.scope,
        provider: billingErr.provider,
        status: billingErr.status,
        providerCode: billingErr.providerCode,
        ledgerJobId: billingErr.ledgerJobId || '',
        retryable: false,
        message: billingErr.message,
      }
      const activeTask = (run.tasks || []).find((t) => t.status === 'running' || t.status === 'paused')
      if (activeTask) helpers.updateTask(activeTask.id, { status: 'failed', message: billingErr.message, error: billingErr.message })
      helpers.appendLog(activeTask?.stage || run.activeStage || 'director', `⛔ ${billingErr.message}`, 'error')
      throw billingErr
    }
    throw err
```

</details>

**依据 5 · 源码核查**：[packages/dsh-tool-video-suite/qa-checker.js:347-377](https://github.com/Merziller/dsh-video-workbench/blob/09524fa05f976af3e1fd3a1fd3f48bf0d7a21c45/packages/dsh-tool-video-suite/qa-checker.js#L347-L377)

质检状态与跳过条件。

<details>
<summary>查看原文（31行）</summary>

```text
export const QA_STATUS = Object.freeze({
  PASS: 'pass',
  PASS_WITH_WARNINGS: 'pass_with_warnings',
  PARTIAL_SKIPPED: 'partial_skipped',
  FAIL: 'fail',
})

/**
 * Summarize QA checks into strict 4-state semantics (`pass | pass_with_warnings | partial_skipped | fail`),
 * keeping `renderSucceeded` strictly decoupled from `qaPassed` and never treating skipped checks as passed.
 */
export function summarizeQaChecks(checks = [], { renderSucceeded = true } = {}) {
  const list = Array.isArray(checks) ? checks : []
  const isSkipped = (c) => Boolean(c && (c.skipped === true || c.severity === 'skipped' || c.status === 'skipped'))
  const isFailed = (c) => Boolean(c && !isSkipped(c) && (c.passed === false || c.severity === 'fail' || c.status === 'fail'))
  const isWarning = (c) => Boolean(c && !isSkipped(c) && !isFailed(c) && (c.severity === 'warning' || c.status === 'warning' || c.status === 'pass_with_warnings'))

  const failedChecks = list.filter(isFailed)
  const skippedChecks = list.filter(isSkipped)
  const warningChecks = list.filter(isWarning)

  let status = QA_STATUS.PASS
  if (!renderSucceeded || failedChecks.length > 0) {
    status = QA_STATUS.FAIL
  } else if (skippedChecks.length > 0) {
    status = QA_STATUS.PARTIAL_SKIPPED
  } else if (warningChecks.length > 0) {
    status = QA_STATUS.PASS_WITH_WARNINGS
  }

  const qaPassed = status === QA_STATUS.PASS || status === QA_STATUS.PASS_WITH_WARNINGS
```

</details>

#### 缺口

- 未验证本机编解码、浏览器依赖或当前供应商费用。
  **影响**：无法据此承诺出片速度、收费或跨机一致性。
  **进一步探讨**：用可用本地工具出低分辨率短片，并以获授权的账单测试结果校验外部路径。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样取出可交付文件并避免把包生成当成验收？

**研究主题**：效果与总成本、采用判断

#### 完整回答

发布包先检查成片，再将 MP4 复制到目标平台的工程子目录。封面按设置尝试获取，失败时可退到本地抽帧，九宫格和质检报告只在文件存在且相应读写成功时进入包；另有发布文案和素材说明。目标用户应先用授权素材做短片，核对包里的 MP4、封面、文案、所需质检结果和原项目能否重开，再衡量素材准备、模型消耗和人工审片。MP4 本身可独立交接，回到其他剪辑器进行逐镜编辑的成本未验证。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-tool-media/publish-pack.js:79-107](https://github.com/Merziller/dsh-video-workbench/blob/09524fa05f976af3e1fd3a1fd3f48bf0d7a21c45/packages/dsh-tool-media/publish-pack.js#L79-L107)

先有成片，复制成片并尝试准备封面。

<details>
<summary>查看原文（29行）</summary>

```text
  const absDir = resolve(projectDir)
  let script = {}
  try {
    script = readScriptJson(absDir).data
  } catch {}

  const targetPlatform = platform || script?.targetPlatform || 'douyin'
  const platformSpec = PLATFORM_SAFE_ZONES[targetPlatform] || PLATFORM_SAFE_ZONES.universal
  const finalMp4 = mp4Path ? resolve(absDir, mp4Path) : join(absDir, 'output', 'final.mp4')
  if (!existsSync(finalMp4)) {
    throw new Error(`找不到成品视频 ${finalMp4}，请先执行一次导出成片再生成发布包。`)
  }

  const packDir = join(absDir, 'publish', `${targetPlatform}-pack`)
  mkdirSync(packDir, { recursive: true })

  const slug = sanitizeSlug(script?.title || 'dsh-video')
  const packMp4 = join(packDir, `${slug}.mp4`)
  copyFileSync(finalMp4, packMp4)

  // Cover: the choice from 发布包导出 → 封面 (cover-studio.js; default = the best automatic frame). A custom mp4Path, or
  // a failure there, falls back to one frame at ~18 % of the film (the old behaviour).
  const coverPng = join(packDir, 'cover.png')
  const durSec = Math.max(1.5, Number(script?.totalDurationSec) || 6)
  let cover = null
  if (resolve(finalMp4) === resolve(join(absDir, 'output', 'final.mp4'))) {
    try {
      const chosen = await resolvePackCover(absDir)
      await writePackCoverPng(chosen.abs, coverPng)
```

</details>

**依据 2 · 源码核查**：[packages/dsh-tool-media/publish-pack.js:119-131](https://github.com/Merziller/dsh-video-workbench/blob/09524fa05f976af3e1fd3a1fd3f48bf0d7a21c45/packages/dsh-tool-media/publish-pack.js#L119-L131)

可回退抽帧，子进程失败允许继续。

<details>
<summary>查看原文（13行）</summary>

```text
    } catch (err) {
      cover = { mode: 'legacy', error: String(err?.message || err).slice(0, 300) }
    }
  }
  if (!cover || cover.mode === 'legacy') {
    const coverAt = Math.min(durSec * 0.4, Math.max(0.6, durSec * 0.18))
    const { ffmpeg } = resolveBinaries()
    await runCommandRedirected(
      ffmpeg,
      ['-y', '-ss', coverAt.toFixed(2), '-i', finalMp4, '-frames:v', '1', '-q:v', '2', coverPng],
      { timeoutMs: 20_000 },
    ).catch(() => {})
    cover = { ...(cover || {}), mode: 'legacy', timeSec: Number(coverAt.toFixed(2)) }
```

</details>

**依据 3 · 源码核查**：[packages/dsh-tool-media/publish-pack.js:149-164](https://github.com/Merziller/dsh-video-workbench/blob/09524fa05f976af3e1fd3a1fd3f48bf0d7a21c45/packages/dsh-tool-media/publish-pack.js#L149-L164)

可附分镜抽帧与质检报告。

<details>
<summary>查看原文（16行）</summary>

```text
  if (existsSync(snapSrc)) {
    packSnap = join(packDir, 'snapshot-3x3.png')
    copyFileSync(snapSrc, packSnap)
  }

  const qaSrc = join(absDir, 'output', 'qa_report.json')
  let qaData = null
  if (existsSync(qaSrc)) {
    try {
      qaData = JSON.parse(readFileSync(qaSrc, 'utf8'))
      copyFileSync(qaSrc, join(packDir, 'qa_report.json'))
    } catch {}
  }

  const notice = buildComplianceNoticeText(script)
  const copy = buildPublishCopy(script, { platform: targetPlatform, durationSec: durSec })
```

</details>

**依据 4 · 源码核查**：[packages/dsh-tool-media/publish-pack.js:177-211](https://github.com/Merziller/dsh-video-workbench/blob/09524fa05f976af3e1fd3a1fd3f48bf0d7a21c45/packages/dsh-tool-media/publish-pack.js#L177-L211)

发布说明、文件清单和写入。

<details>
<summary>查看原文（35行）</summary>

```text
  const metaMd = [
    `# ${titleBase} · ${platformSpec.label} 发布包`,
    ``,
    `> 生成时间：${new Date().toISOString()}  |  目标平台：**${platformSpec.label}**  |  画面规格：**${script?.width || 1920}×${script?.height || 1080} (${script?.aspectRatio || '16:9'}) @ ${script?.fps || 30}fps**`,
    ``,
    `## 1. 发布标题（可选其一，发布前请按你的实际内容修改）`,
    ...copy.titles.map((t) => `- ${t}`),
    ``,
    `## 2. 发布正文与话题标签`,
    copy.description,
    ``,
    summaryLines ? `**分段看点：**\n${summaryLines}\n` : '',
    hashtags.length ? `**话题标签（可直接复制）：**` : '',
    hashtags.length ? `${hashtags.join(' ')}` : '',
    ``,
    `## 3. 内容说明（平台审核时可能用到）`,
    `- **AI 内容说明**：${notice.endNoticeAiBody}。发布时请按平台要求勾选「含 AI 生成内容」类标识。`,
    `- **画面标识**：${markLine.length ? `已带${markLine.join('和')}` : '画面里没有 AI 角标和片尾声明（可在「画面规格」里打开）'}`,
    `- **字体授权**：画面文字使用随插件提供的 **SIL Open Font License 1.1** 开源字体（Noto Sans SC / Source Han Serif SC），可用于商业发布`,
    qaData?.loudness?.integratedLufs != null
      ? `- **音频响度与质检**：${qaData.loudness.integratedLufs} LUFS · 峰值 ${qaData.loudness.truePeakDbtp} dBTP · 安全区预检 ${qaData.safeZonePreflight?.passed ? '通过' : '已标记建议'}`
      : '',
    ``,
    `## 4. 包含文件清单`,
    `- \`${slug}.mp4\` (${(statSync(packMp4).size / 1048576).toFixed(2)} MB)`,
    existsSync(coverPng) ? `- \`cover.png\` (${coverWhat})` : '',
    packSnap ? `- \`snapshot-3x3.png\` (3×3 分镜抽帧验收墙)` : '',
    existsSync(qaSrc) ? `- \`qa_report.json\` (成片自动化质检报告)` : '',
    ``,
  ]
    .filter((line) => line !== '')
    .join('\n')

  const metaPath = join(packDir, 'meta.md')
  writeFileSync(metaPath, metaMd + '\n', 'utf8')
```

</details>

#### 缺口

- 未在目标系统生成并打开发布包。
  **影响**：无法确认字体、音画同步、商用素材和平台验收。
  **进一步探讨**：用自有三镜头样片检查成果可解码、可追溯、可重开。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 按镜头依赖缩减返工范围能否让短片改稿更便宜？

**研究主题**：新假设与验证

#### 完整回答

运行状态可以跳过完成任务，实际渲染入口仍按工程与引擎处理最终 MP4。可测试的改进是假设每镜记录素材、图层、字体和音轨的版本依赖，让单镜改字仅失效涉及片段，而跨镜头的转场、音频及母带仍按影响范围重做。对照完整重渲染与受影响片段重渲染，依次测试单镜字幕、跨镜转场、全局音乐三种改动，检查耗时、未编辑段帧像素、音画边界和质检。若局部方案无耗时收益或引入可见或可闻差异，假设不成立。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-tool-media/pipeline-orchestrator.js:1762-1786](https://github.com/Merziller/dsh-video-workbench/blob/09524fa05f976af3e1fd3a1fd3f48bf0d7a21c45/packages/dsh-tool-media/pipeline-orchestrator.js#L1762-L1786)

现有流程以任务和全片渲染入口推进。

<details>
<summary>查看原文（25行）</summary>

```text
  // AGENT 4b: 高清 MP4 渲染交付 (t-render)
  // =========================================================================
  let finalRender = null
  if (!isDoneTask(run, 't-render')) {
    await waitIfPaused('t-render')
    updateTask('t-render', {
      status: 'running',
      progress: 8,
      message: `正在启动 ${engine.toUpperCase()} 全帧率高清渲染与自动音画质检...`,
    })

    finalRender = await executeVideoRender({
      projectDir: absDir,
      engine,
      signal,
      onProgress: (p) => {
        const rawPct = p && typeof p === 'object' ? (p.progress ?? p.pct) : undefined
        updateTask('t-render', {
          status: 'running',
          progress: Math.max(8, Math.min(97, Number(rawPct) || 50)),
          message: p?.message || '全帧率编码渲染中...',
          log: false,
        })
      },
    })
```

</details>

**依据 2 · 源码核查**：[packages/dsh-tool-media/pipeline-orchestrator.js:1830-1841](https://github.com/Merziller/dsh-video-workbench/blob/09524fa05f976af3e1fd3a1fd3f48bf0d7a21c45/packages/dsh-tool-media/pipeline-orchestrator.js#L1830-L1841)

出片返回完整工程与成片、质检。

<details>
<summary>查看原文（12行）</summary>

```text
  const qaFinal = finalRender?.qaReport || finalRender?.qa || null
  return {
    ok: true,
    projectDir: absDir,
    engine,
    mode,
    outputPath: finalRender?.outputPath || join(absDir, 'output', 'final.mp4'),
    snapshotPath: finalRender?.snapshotPath || join(absDir, 'output', 'snapshot-3x3.png'),
    qa: qaFinal,
    qaPassed: qaFinal ? qaFinal.passed !== false : null,
    warnings: runWarnings,
  }
```

</details>

**依据 3 · 源码核查**：[README.md:220-221](https://github.com/Merziller/dsh-video-workbench/blob/09524fa05f976af3e1fd3a1fd3f48bf0d7a21c45/README.md#L220-L221)

作者描述的单镜调整和预览。

```text
   - **作战大屏一站式出片参数**：不用进入分步精修，直接在大屏上打开出片参数面板（棱镜实验室「参数控制单」/ 星舰「飞控面板」/ 墨韵「经折 · 出片参数」，快捷键 `P`），即可切换 **`⚛️ Remotion + Three.js 3D`** 与 **`🌐 HTML5 + Three.js`** 渲染引擎、**创作模式**（「大模型编码大片」/「本地极速草稿」）、**`📺 画幅、画质与帧率`**（`720P` ~ `4K` · `24` ~ `60fps`）、**`🎹 背景配乐方案`**（「AI 写代码作曲」/「使用已上传 BGM」/「TTS 氛围音景」）、**旁白模式**、**`🎙 主讲音色/克隆`** 与 **`数字人口播`**，所有参数实时同步落盘；**`🪐 视效偏好`**（默认「AI 按需自由创作」：8 个 Vibecoding 工具由 AI 按每一镜的需要自动调用，工具满足不了的效果直接写代码实现；也可以偏好 3D 科技感或纯 2D）、发布平台安全区等更多参数在「分步精修 → 02 导演参数 → 画面规格」。
   - **分镜精修与互动分镜预览 + 预设版式直切**：自动通过 FFmpeg 从 `final.mp4` 为全部分镜抽取实景关键帧缩略图 (`output/scene-thumbs/*.jpg`)；「分步精修 → 03 分镜精修」提供 **「成片 / 动态预演 / 九宫格」** 三种预览、多轨时间轴（缩放、节拍吸附、缩短 / 延长半拍、前移 / 后移一镜、转场切换）以及逐幕的文案、声音、画面、音效调整；在 AI 自由编码模式下，若某幕想快速切回内置版式（如 `split-stage`、`hud-telemetry-dashboard` 等），在该幕的「画面」里选择对应版式（自动标记 `useBuiltinLayout`）即可覆盖生效。
```

#### 缺口

- 没有测量已有缓存与单镜失效。
  **影响**：增量重渲染的正确性与性能收益未知。
  **进一步探讨**：保存三次编辑的对照样片、耗时和边界检查结果。

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
