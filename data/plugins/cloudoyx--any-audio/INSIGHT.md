# AnyAudio

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[7467262](https://github.com/cloudoyx/any-audio/tree/7467262c8d2b2dc5fe4f1442d7261f3a676d13f9)

<!-- BEGIN META -->
[![GitHub ★ 90](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=90&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/cloudoyx/any-audio) [![npm 30d 6,831](https://img.shields.io/static/v1?label=npm+30d&message=6%2C831&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-any-audio) [![最新发布 2026-12-08](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-08&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-any-audio)
<!-- END META -->

> **功能**：在 DSH 会话中生成旁白、音乐和音效，用可编辑时间轴审听与改稿，再导出音频或带声视频。

> **亮点**：[Q01](#research-q01) 与 [Q02](#research-q02) 支持的贡献是把音频素材生成后的 Agent 工程操作、人工剪辑和渲染连到同一时间轴。

> **主要限制**：[Q02](#research-q02) 的浏览器草稿和正式项目可导出不同状态，[Q03](#research-q03) 显示 TTS、视频及 MP3 存在环境前提。验收依赖导出后试听及版本确认。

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
  - [Q01 · 如何把模型生成的短音频交给人逐段修订？](#detail-section-11)
  - [Q02 · 草稿、保存和渲染走哪条数据路径？](#detail-section-12)
  - [Q03 · 首次使用有哪些外部前提和成品质量边界？](#detail-section-13)
  - [Q04 · 怎样小规模试用并保留换工具的途径？](#detail-section-14)
  - [Q05 · 保存前发现 Agent 与人工修改冲突能否减少返工？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在 DSH 制作短播客、解说或视频配音，需要保留可调整的素材、剪辑位置和导出结果。

让模型产素材后手动导入独立 DAW，用时间码沟通变更，必要时再向外部工具交接工程。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

#### 可用能力

| 能力 | 用途 | 条件 |
| --- | --- | --- |
| 时间轴 | 逐轨修订片段 | DSH Web |
| 工程工具 | 批量调整并导出 | 确认使用草稿或正式版本 |
| 旁白 | 生成语音 | 按提供方准备凭据或外部环境 |
| 媒体文件和交接 | 交付 WAV、MP3、MP4 或迁移结构 | 重建目标 DAW 的效果和音色 |

**流程与依赖**

#### 启动与依赖

| 依赖或条件 | 适用范围 | 缺失时 |
| --- | --- | --- |
| DSH Web 和清单指定的 Node | 插件启动及时间轴 | 无法按该宿主路径加载 |
| 外部服务、模型凭据、FFmpeg | 按 TTS 和编码分支 | 对应语音或编码无法完成 |
| 采样、音效包或歌声音库 | 相应素材生成 | 仅使用已就绪来源或自有素材 |

#### 启动步骤

| 步骤 | 动作 | 验收 |
| --- | --- | --- |
| 开工程 | 模型工具建工程或定位片段 | 能重新读取稳定 ID |
| 修订 | 人工试听切点与增益后正式保存 | 重开仍为验收版本 |
| 导出 | 先选 WAV 并试听 | 声音和位置可核对 |

**效果与成本**

#### 成本

| 阶段 | 资源 | 人工与未知 |
| --- | --- | --- |
| 首次 | 本地宿主、可选资源下载 | 配置并试听，时长未测 |
| 持续 | 工作区存储、CPU、可选 TTS | 听检剪辑，服务费用未核验 |
| 退出 | 归档源文件和导出物 | 目标 DAW 重建音色与效果 |

#### 效果

| 结果 | 证据 | 未知 |
| --- | --- | --- |
| 可编辑时间轴 | 模型和 UI 都有读写入口 | 实际互改与保存竞态 |
| 可输出和交接 | WAV、MP3、MP4 分支及 RPP 写文件 | 音质与其他工作站互读 |

> **思考**：[Q02](#research-q02) 的浏览器草稿和正式项目可导出不同状态，[Q03](#research-q03) 显示 TTS、视频及 MP3 存在环境前提。验收依赖导出后试听及版本确认。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 与 [Q02](#research-q02) 支持的贡献是把音频素材生成后的 Agent 工程操作、人工剪辑和渲染连到同一时间轴。

[Q02](#research-q02) 的正式项目与草稿分开写入并让 Web 导出选择草稿，便于试听和恢复。两条导出入口可能消费不同版本。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的浏览器草稿和正式项目可导出不同状态，[Q03](#research-q03) 显示 TTS、视频及 MP3 存在环境前提。验收依赖导出后试听及版本确认。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 边界内优先小样试用，验收保存工程、导出 WAV 与复改位置，必要时用保留的原始文件迁回已有 DAW。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已定位实际 DSH 插件入口、导出和交接路径。尚无安装、试听、宿主运行和应用互操作实测。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、src/index.js、src/client/index.js、src/tools/project.js、README.md、src/client/clipbay/saving.js、src/project/store.js、src/host/clipbay-routes.js、src/project/render.js、package.json、src/audio/tts-providers.js、src/project/rpp-export.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定提交的 DSH 根插件静态核查。未安装、运行插件或使用外部服务，未验证其他宿主、线上音色、字幕功能、资源供应、音质或性能。
- 下一步：以两轨局部互改和草稿、正式版本分别导出作为验收样例，并在目标 DAW 复核导入。

**分析版本**

- **仓库**：[cloudoyx/any-audio](https://github.com/cloudoyx/any-audio)
- **版本号**：0.6.1（[固定提交 7467262](https://github.com/cloudoyx/any-audio/tree/7467262c8d2b2dc5fe4f1442d7261f3a676d13f9)）
- **版本日期**：2026-12-08（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 提出基于起始正式版本在保存时提示冲突，再通过交叉修改测量丢失与误报。

以两轨局部互改和草稿、正式版本分别导出作为验收样例，并在目标 DAW 复核导入。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 45 | 4403 | 3608 | 397 | — |
| .js | source | 96 | 33378 | 27223 | 4686 | — |
| .md | source | 15 | 1491 | — | — | 23189 |
| .mjs | test | 58 | 17181 | 14007 | 1645 | — |
| .mjs | example | 2 | 96 | 70 | 20 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/cloudoyx/any-audio/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=2&color=737b86&logo=github)](https://github.com/cloudoyx/any-audio/issues?q=is%3Aissue+created%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z) [![近30天关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/cloudoyx/any-audio/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查 DSH 中的短音频制作能否让模型初稿和人工修订共用工程，以及复现和交接的边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 如何把模型生成的短音频交给人逐段修订？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

短音频作者可以把旁白、音乐和音效落到同一个工程，再在会话视图审听与修订。传统做法需要把模型产出的素材单独导入 DAW，再通过时间码告诉模型要改哪里。这里的增量来自模型工具的工程读写与时间轴引用。DSH 根入口启用工具、Skill、提示词、引用和 Web 路由，前端挂载 conversation.view。工程工具按稳定 ID 增改轨道和片段并可渲染，作者描述的范围引用可作为后续指令的定位依据。合格的短音频交付需含可重开的工程、人工认可的语音位置与实际输出文件。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:1-3](https://github.com/cloudoyx/any-audio/blob/7467262c8d2b2dc5fe4f1442d7261f3a676d13f9/cordis.patch.yml#L1-L3)

宿主补丁装载根模块。

```text
- insert:
    - id: any-audio
      name: dsh-any-audio
```

**依据 2 · 源码核查**：[src/index.js:176-194](https://github.com/cloudoyx/any-audio/blob/7467262c8d2b2dc5fe4f1442d7261f3a676d13f9/src/index.js#L176-L194)

工具、提示和时间轴引用连同 Web 路由注册。

<details>
<summary>查看原文（19行）</summary>

```text
    if (options.tools) log(`registered tools: ${registerAllTools(ctx, log)}`)
    if (options.skill) void installSkill(ctx, log)
    if (options.prompt) installPromptSection(ctx, log)
    if (options.timeline) {
      try {
        registerTimelineExpansion(ctx, log)
      } catch (error) {
        log(`timeline reference hook failed: ${error instanceof Error ? error.message : String(error)}`)
      }
    }
    if (options.routes) {
      try {
        if (typeof ctx.inject === 'function') {
          try {
            ctx.inject(['webServer'], (sctx) => registerAnyAudioRoutes(sctx, { log }))
            log('settings bridge waits for the web server')
          } catch {
            const { dispose } = registerAnyAudioRoutes(ctx, { log })
            if (typeof ctx.effect === 'function' && typeof dispose === 'function') ctx.effect(() => dispose, 'any-audio: settings routes')
```

</details>

**依据 3 · 源码核查**：[src/client/index.js:84-94](https://github.com/cloudoyx/any-audio/blob/7467262c8d2b2dc5fe4f1442d7261f3a676d13f9/src/client/index.js#L84-L94)

注册会话视图。

<details>
<summary>查看原文（11行）</summary>

```text
    ctx.slots.inject('conversation.view', () => ctx.slots.register({
      name: 'conversation.view',
      id: CLIP_BAY_ID,
      order: 40,
      label: () => translate(resolveLanguage(locale), '剪辑台'),
    }, (props) => h(ClipBayPanel, { ...props, locale })))
  } catch (error) {
    console.error('[any-audio] clip bay view failed', error)
  }
}

```

</details>

**依据 4 · 源码核查**：[src/tools/project.js:490-500](https://github.com/cloudoyx/any-audio/blob/7467262c8d2b2dc5fe4f1442d7261f3a676d13f9/src/tools/project.js#L490-L500)

模型工具提供工程、素材、稳定 ID 与渲染模式。

<details>
<summary>查看原文（11行）</summary>

```text
export const projectToolDefinition = finalizeTool({
  name: 'anyaudio_project',
  description:
    'Read and write a clip bay project (multi-track timeline). Use it to build a project from material you generated: ' +
    'mode "create" makes one in this workspace, mode "add_material" moves a generated file into the project, registers it ' +
    'and places a clip on a track (creating the track if it does not exist). mode "read" returns the whole arrangement so ' +
    'you can see what is where before changing it; mode "update" edits tracks and clips by their stable ids; mode "render" ' +
    'mixes the project down to a WAV, MP3 or MP4. ' +
    `Every write is validated against the hard limits (${LIMITS.tracks} tracks, ${LIMITS.durationSec / 60} minutes) and appends a history entry ` +
    'so the person can see what changed. When the person asks you to redo a range, change only the clips inside that range and ' +
    'leave the other tracks untouched.',
```

</details>

**依据 5 · 源码核查**：[README.md:73-81](https://github.com/cloudoyx/any-audio/blob/7467262c8d2b2dc5fe4f1442d7261f3a676d13f9/README.md#L73-L81)

作者说明范围引用与 DAW 操作。

```text
## The DAW

A visual workbench. Once the agent's music, voices and effects land here you can see a waveform for every track, drag clips around, change clip gain, add fades, and listen to any part of it.

A traditional DAW is built for a person, with AI as an assistant. This one is the other way round: **the agent generates and makes bulk changes, while you direct the agent and can also audition and fine-tune by hand.** A line that lands half a second late, an effect that buries the voice — fixing it by hand is far quicker than regenerating.

Person and agent share one timeline. Select a range, press "Add to conversation", and that range becomes a reference; write what you want changed after it and the agent knows exactly where you mean. The reverse works too: adjust one clip yourself until it sounds right, then have the agent apply that to the rest.

Every instrument track can also be exported as a MIDI file, one per track, ready to open in Cubase, Reaper or another workstation to be re-voiced or refined there. The whole arrangement can also be written out as a REAPER project (`.rpp`): tracks, clip positions, volume, pan and fades come along; instruments and effects do not, so you load your own once you are in REAPER.
```

#### 缺口

- 未在 DSH 中实际选区交给 Agent。
  **影响**：范围识别与代理是否严格局部修改需验证。
  **进一步探讨**：在三段旁白中选中第二段，确认工具操作与其他片段位置。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 草稿、保存和渲染走哪条数据路径？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

时间轴将浏览器工程序列化后发送到不同的正式项目及草稿入口；草稿单独原子写入，正式工程写入前会加时间及历史信息并校验。Agent 导出读取正式项目，Web 导出可显式选择草稿，回退至正式项目。渲染用工程索引定位素材，按采样率和片段位置累加；片段可应用增益、淡入淡出、效果链及旁链包络。Agent 导出复用首次冻结的归一化，后续调高素材增益可能报峰值过载，应重新试听量测。草稿导出和 Agent 导出的源状态需由使用者明确。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/clipbay/saving.js:42-55](https://github.com/cloudoyx/any-audio/blob/7467262c8d2b2dc5fe4f1442d7261f3a676d13f9/src/client/clipbay/saving.js#L42-L55)

不同请求保存序列化的正式工程与草稿。

<details>
<summary>查看原文（14行）</summary>

```text
export async function saveProject(root, project) {
  await api(saveUrl(root, project.id), {
    method: 'POST',
    body: { project: serializeProject(project) },
  })
}

/** Write the unsaved arrangement. Never touches project.json. */
export async function saveDraft(root, project) {
  await api(draftUrl(root, project.id), {
    method: 'POST',
    body: { project: serializeProject(project) },
  })
}
```

</details>

**依据 2 · 源码核查**：[src/project/store.js:120-141](https://github.com/cloudoyx/any-audio/blob/7467262c8d2b2dc5fe4f1442d7261f3a676d13f9/src/project/store.js#L120-L141)

正式工程校验并原子写入；草稿路径独立。

<details>
<summary>查看原文（22行）</summary>

```text
export async function saveProject(workspaceRoot, project, { by = 'user', note = '' } = {}) {
  const stamped = stampForSave(project, { by, note })
  validateProject(stamped)
  await atomicWriteJson(projectFile(workspaceRoot, stamped.id), withoutEmptyChains(stamped))
  return stamped
}

/**
 * The clip bay's unsaved work (improvement plan 05).
 *
 * A person editing the timeline is auditioning: they try a gain, a reverb, a
 * split, and only some of it is meant to stay. Writing every attempt straight
 * into project.json made "试听" and "提交" the same act, and the only way back was
 * an undo trail that died with the panel. The draft is that separation: edits go
 * here, `保存` promotes it, `放弃` deletes it, and the Agent keeps reading the
 * committed project.json.
 *
 * It is a file rather than memory so a crash does not lose the work; a normal
 * discard deletes it, so the next open is the last saved arrangement.
 */
export function draftFile(workspaceRoot, projectId) {
  return join(projectDirOf(workspaceRoot, projectId), 'project.draft.json')
```

</details>

**依据 3 · 源码核查**：[src/host/clipbay-routes.js:308-317](https://github.com/cloudoyx/any-audio/blob/7467262c8d2b2dc5fe4f1442d7261f3a676d13f9/src/host/clipbay-routes.js#L308-L317)

Web 导出可选择草稿。

<details>
<summary>查看原文（10行）</summary>

```text
    if (method !== 'POST') throw new RouteError(405, 'method not allowed')
    const body = await readJsonBody(req)
    const projectId = projectIdOf(url, 'project')
    // An export renders what the person hears, and what they hear is the draft
    // (improvement plan 05). Falling back to project.json keeps the old behaviour
    // for a project with no unsaved work.
    const project = (body?.draft === true ? await readDraft(root, projectId) : null) ?? await requireProject(root, projectId)
    const format = String(body?.format ?? (project.video ? 'mp4' : 'wav')).toLowerCase()
    if (!['wav', 'mp3', 'mp4'].includes(format)) {
      throw new RouteError(400, `unknown export format "${format}"; use wav, mp3 or mp4`)
```

</details>

**依据 4 · 源码核查**：[src/project/render.js:106-136](https://github.com/cloudoyx/any-audio/blob/7467262c8d2b2dc5fe4f1442d7261f3a676d13f9/src/project/render.js#L106-L136)

由工程长度和素材索引建立渲染缓存。

<details>
<summary>查看原文（31行）</summary>

```text
export async function renderProject({ project, workspaceRoot, signal, onProgress } = {}) {
  validateProject(project)
  const sampleRate = project.sampleRate
  const projectId = project.id
  const dir = projectDir(workspaceRoot, projectId)
  const index = await readMaterialIndex(workspaceRoot, projectId)
  const durationSec = contentEndSec(project)
  if (!(durationSec > 0)) throw new RenderError('this project is empty: add at least one clip before rendering')
  const frames = Math.round(durationSec * sampleRate)

  const acc = [new Float32Array(frames), new Float32Array(frames)]
  const tracks = audibleTracks(project)
  const anySolo = project.tracks.some((track) => track.solo === true)
  const reports = []
  const materialCache = new Map()
  let clipCount = 0

  // Ducking detectors read *another* track's signal, so the envelope has to be
  // measured from that track's clips rather than from the mix. Built lazily and
  // cached: a project with no duck effect never allocates one.
  const duckEnvelopes = new Map()

  const material = async (item) => {    const entry = findMaterial(index, item.material)
    if (!entry) {
      throw new RenderError(`clip "${item.label || item.id}" refers to material "${item.material}", which is not in the project index`)
    }
    if (!materialCache.has(item.material)) {
      const path = resolveInside(dir, entry.file, `material "${item.material}"`)
      materialCache.set(item.material, await loadMaterial(sampleRate, path))
    }
    return materialCache.get(item.material)
```

</details>

**依据 5 · 源码核查**：[src/project/render.js:146-188](https://github.com/cloudoyx/any-audio/blob/7467262c8d2b2dc5fe4f1442d7261f3a676d13f9/src/project/render.js#L146-L188)

片段效果、衰减尾与侧链输入。

<details>
<summary>查看原文（43行）</summary>

```text
  const renderClip = async (track, item, { withEffects = true } = {}) => {
    const params = itemParams(item, track)
    let piece = sliceItem(await material(item), sampleRate, item)
    if (params.gainDb) piece = applyGainDb(piece, params.gainDb)
    if (params.fadeInSec > 0 || params.fadeOutSec > 0) {
      piece = applyFades(piece, sampleRate, params.fadeInSec, params.fadeOutSec)
    }
    if (!withEffects || !item.fx?.length) return piece
    // Clip effects sit after the gain and the fades: an EQ on a clip shapes the
    // material, it is not shaped by the clip's own fade.
    for (const fx of item.fx) {
      if (fx?.type === 'duck' && fx.sourceTrackId) await duckEnvelopeFor(fx.sourceTrackId)
    }
    // A reverb or delay needs somewhere to decay. The buffer is exactly as long
    // as the clip, so the tail was cut off at the boundary and a clip-mounted
    // reverb sounded like a switch being thrown rather than a room (improvement
    // plan 03, I-50 — measured −240 dB where a bus still read −11 dB).
    //
    // This has to happen BEFORE the chain: `preserveLength` trims to the length
    // it was handed, so padding first keeps the tail and padding after would
    // delete it. The order is pinned by a test, because getting it wrong is
    // invisible — every other assertion still passes.
    const padded = needsTail(item.fx) ? padTail(piece, Math.round(TAIL_SEC * sampleRate)) : piece
    return applyFxChain(padded, sampleRate, item.fx, { duckEnvelopes, preserveLength: true })
  }

  /** The sidechain signal: that track's clips summed, with no fader of its own. */
  const duckEnvelopeFor = async (trackId) => {
    if (duckEnvelopes.has(trackId)) return duckEnvelopes.get(trackId)
    const source = project.tracks.find((track) => track.id === trackId)
    if (!source) return null
    // Registered before the walk so a chain that ducks its own track terminates
    // instead of recursing.
    duckEnvelopes.set(trackId, null)
    const buffer = [new Float32Array(frames), new Float32Array(frames)]
    for (const item of source.items ?? []) {
      if (item.muted) continue
      const piece = await renderClip(source, item, { withEffects: false })
      accumulateInto(buffer, piece, Math.round(item.startSec * sampleRate), 1, 1)
    }
    const envelope = monoEnvelope(buffer)
    duckEnvelopes.set(trackId, envelope)
    return envelope
```

</details>

**依据 6 · 源码核查**：[src/tools/project.js:446-483](https://github.com/cloudoyx/any-audio/blob/7467262c8d2b2dc5fe4f1442d7261f3a676d13f9/src/tools/project.js#L446-L483)

读取正式工程、冻结归一化与过载提示。

<details>
<summary>查看原文（38行）</summary>

```text
async function runRender(workspaceRoot, args, exec) {
  const project = await readProject(workspaceRoot, args.projectId)
  const format = args.format || 'wav'
  const config = await readConfig()
  const defaultName = `${project.id}-${nowStamp()}.${format === 'mp4' ? 'mp4' : format}`
  const outputPath = resolveOutputPath({
    workspaceRoot,
    outputDir: config.output?.dir || outputDir(workspaceRoot),
    requested: args.output,
    defaultName,
  })

  const result = await exportProject({
    project,
    workspaceRoot,
    outputPath,
    format,
    signal: exec?.signal,
    // The first export of a draft measures the mix once and writes the number
    // into project.json; later exports reuse it (spec §10.2).
    freezeNormalize: true,
  })
  // The frozen gain is measured on the first export. Changing clip gains after
  // that makes it stale, and the mix can then clip — say so instead of leaving
  // the caller to notice a peak above 0 on its own.
  const clipping = Number(result.peakDb) > 0
  return {
    ok: true,
    mode: 'render',
    file: outputPath,
    relative: relativeToWorkspace(workspaceRoot, outputPath),
    format,
    durationSec: result.durationSec,
    peakDb: result.peakDb,
    rmsDb: result.rmsDb,
    clipping,
    warning: clipping
      ? `peak ${Number(result.peakDb).toFixed(1)} dBFS is above 0 — the mix clips. The normalization gain was measured on an earlier mix and is stale after the clip gains changed; lower the master fader (target:"project", field:"masterFaderDb") or the clip gains, then render again.`
```

</details>

#### 缺口

- 未对同一项目比对浏览器试听和最终文件。
  **影响**：自动化的预览、导出一致性仍待检验。
  **进一步探讨**：用单一 WAV 和可计算的峰值与起点比较草稿和正式导出。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 首次使用有哪些外部前提和成品质量边界？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

清单声明 Node 22.19+ 的 22.x 或 24+，DSH 范围 ^0.2.2-rc.3。包不附带声音资源，示例通用采样、音效包与歌声音库分别约 32、161、401 MB，按功能选装。Edge TTS 使用非官方网络接口，MP3 转 WAV 需要 ffmpeg；MiMo 与 DeepSeek 路径需要相应凭据。工程 MP3 转码同样要求 ffmpeg，MP4 要有项目视频并另行复用音视频。源码能定位接入与错误条件，作者的样例对比不能证明新素材的发音、声场、响度和切点符合要求。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:35-56](https://github.com/cloudoyx/any-audio/blob/7467262c8d2b2dc5fe4f1442d7261f3a676d13f9/package.json#L35-L56)

DSH 客户端声明及引擎版本。

<details>
<summary>查看原文（22行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "immediately": true,
      "inject": []
    }
  },
  "repository": {
    "type": "git",
    "url": "git+https://github.com/cloudoyx/any-audio.git"
  },
  "homepage": "https://github.com/cloudoyx/any-audio#readme",
  "bugs": {
    "url": "https://github.com/cloudoyx/any-audio/issues"
  },
  "engines": {
    "node": "^22.19.0 || >=24.0.0",
    "dsh": "^0.2.2-rc.3"
  },
```

</details>

**依据 2 · 源码核查**：[README.md:87-104](https://github.com/cloudoyx/any-audio/blob/7467262c8d2b2dc5fe4f1442d7261f3a676d13f9/README.md#L87-L104)

安装说明与资源下载大小。

<details>
<summary>查看原文（18行）</summary>

````text
### DSH

Node.js 22.19+ (22.x) or 24+ (bundled with DSH); ffmpeg is only needed for speech and for muxing video.

```bash
dsh plugin --profile desktop add dsh-any-audio
```

If DSH boots a different profile, replace `desktop` with that profile name. Restart DSH once after installing so it picks up the plugin.

On a fresh install, opening a new conversation shows a six-step guide: welcome, install a sound source, install a sound pack, pick the narration engine, install the singing engine, meet the clip bay. Every step can be skipped, and **Settings → AnyAudio → Advanced → Replay the guide** brings it back.

The package bundles no audio resources; they are downloaded and installed on first use. Default suggestions:

- Sound source: GeneralUser GS (general-purpose instruments, about 32 MB)
- Sound pack: BaseSFX (237 real recordings, about 161 MB)
- TTS engine: Edge (MiMo-TTS is also available, currently free)
- Singing voicebank: Qixuan (sweet female voice, about 401 MB)
````

</details>

**依据 3 · 源码核查**：[src/audio/tts-providers.js:57-87](https://github.com/cloudoyx/any-audio/blob/7467262c8d2b2dc5fe4f1442d7261f3a676d13f9/src/audio/tts-providers.js#L57-L87)

三种旁白提供方的接入、凭据和控制边界。

<details>
<summary>查看原文（31行）</summary>

```text
export const TTS_PROVIDERS = {
  edge: {
    id: 'edge',
    label: 'Edge TTS',
    requiresKey: false,
    default: true,
    voiceLabel: 'Edge 语音',
    note: '非官方接口，需要网络；中文旁白推荐。MP3 需 ffmpeg 转 WAV。',
    voices: EDGE_VOICES,
  },
  mimo: {
    id: 'mimo',
    label: 'MiMo-V2.5-TTS',
    requiresKey: true,
    credentialRef: 'MIMO_API_KEY',
    voiceLabel: 'MiMo 音色',
    note: '小米开放平台普通 API Key（Open Platform Key），不是 Token Plan。默认音色 mimo_default 由服务端集群决定，不同集群可能不同。限时免费，随时可能调整。',
    voices: MIMO_VOICES,
  },
  deepseek: {
    id: 'deepseek',
    label: 'DeepSeek TTS',
    requiresKey: true,
    credentialRef: 'DEEPSEEK_API_KEY',
    // The key is the one DSH itself signs in with, so the settings page shows a
    // readiness line instead of an input: a person who is logged in already has
    // it, and deleting it would break DSH's own model access.
    keyIsAmbient: true,
    voiceLabel: 'DeepSeek 音色',
    note: '用本机 DSH 登录的 DeepSeek 账号，无需另配 Key。只有两个音色，不能调语速、音高、音量；按字数计费。',
    voices: DEEPSEEK_VOICES,
```

</details>

**依据 4 · 源码核查**：[src/project/render.js:295-301](https://github.com/cloudoyx/any-audio/blob/7467262c8d2b2dc5fe4f1442d7261f3a676d13f9/src/project/render.js#L295-L301)

编码 MP3 的 ffmpeg 检查。

```text
export async function transcodeMp3(wavPath, mp3Path, { signal } = {}) {
  const ffmpeg = findFfmpeg()
  if (!ffmpeg) throw new RenderError('ffmpeg not found; cannot write MP3 (set ANYAUDIO_FFMPEG or add ffmpeg to PATH)')
  const args = ['-y', '-hide_banner', '-loglevel', 'error', '-i', wavPath, '-c:a', 'libmp3lame', '-b:a', '192k', mp3Path]
  try {
    await runFfmpeg(ffmpeg.command, args, { signal })
  } catch (error) {
```

**依据 5 · 源码核查**：[src/project/render.js:375-389](https://github.com/cloudoyx/any-audio/blob/7467262c8d2b2dc5fe4f1442d7261f3a676d13f9/src/project/render.js#L375-L389)

MP4 需要视频项。

<details>
<summary>查看原文（15行）</summary>

```text
  const target = String(format).toLowerCase()
  if (!['wav', 'mp3', 'mp4'].includes(target)) {
    throw new RenderError(`unknown export format "${format}"; use wav, mp3 or mp4`)
  }
  if (target === 'mp4' && !project.video?.path) {
    // A refusal that only says "no" is what made an agent give up on the project
    // and mux the picture itself with ffmpeg, leaving the project and the finished
    // file describing two different things. Say what the next step is instead.
    throw new RenderError(
      'this project has no video; export MP4 only for projects with a picture. '
      + 'Import the picture first with anyaudio_project mode:"add_material" — that sets the project\'s video and pulls its soundtrack onto a track, '
      + 'and after that mode:"render" format:"mp4" produces the finished file. Do not assemble the picture with ffmpeg yourself: the project would no longer match the file people watch.',
    )
  }
  const rendered = await renderProject({ project, workspaceRoot, signal, onProgress })
```

</details>

**依据 6 · 源码核查**：[src/project/render.js:411-426](https://github.com/cloudoyx/any-audio/blob/7467262c8d2b2dc5fe4f1442d7261f3a676d13f9/src/project/render.js#L411-L426)

输出 WAV、中间编码和视频复用分支。

<details>
<summary>查看原文（16行）</summary>

```text
  const wavPath = target === 'wav' ? outputPath : `${outputPath}.render.wav`
  try {
    await writeRenderWav(rendered, wavPath, { signal })
    onProgress?.({ phase: 'encode', format: target })
    if (target === 'mp3') {
      await transcodeMp3(wavPath, outputPath, { signal })
    } else if (target === 'mp4') {
      const videoPath = resolveInside(projectDir(workspaceRoot, project.id), project.video.path, 'project.video.path')
      const videoDurationSec = Number(project.video.durationSec) || (await probeDuration(findFfmpeg()?.command ?? 'ffmpeg', videoPath, { signal }))
      const muxed = await muxVideo(videoPath, wavPath, outputPath, {
        audioDurationSec: rendered.durationSec,
        videoDurationSec,
        signal,
      })
      throwIfAborted(signal)
      if (!muxed.ok) throw new RenderError(muxed.error ?? 'muxing the video failed')
```

</details>

#### 缺口

- 未核验服务费率、语言效果和大工程性能。
  **影响**：运行费用、时延、可用区和音质可能影响采用。
  **进一步探讨**：在目标环境做本地 WAV 和一段自愿提供的测试 TTS，记录实际依赖与试听结果。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样小规模试用并保留换工具的途径？

**研究主题**：效果与总成本、采用判断

#### 完整回答

先用两轨短 WAV，避开联网与声音资源的变量，从 Agent 摆放片段、人工修半秒切点、保存、导出四步查同一工程；再按需要加语音、音色和视频。源素材要单独留存，成品 WAV 用于审阅。在已有 DAW 接手时，MIDI 提供分轨音符，REAPER 工程按作者说明携带轨道、片段位置、音量、声像和淡变，乐器及效果需要重搭；源码确认能写出 RPP 文本。人工听辨与迁移是尚未测量的成本，工具提供的可编辑时间轴应以复改次数及交接工作量评估。

#### 证据与依据

**依据 1 · 源码核查**：[README.md:73-81](https://github.com/cloudoyx/any-audio/blob/7467262c8d2b2dc5fe4f1442d7261f3a676d13f9/README.md#L73-L81)

时间轴和 MIDI、RPP 交接的声明范围。

```text
## The DAW

A visual workbench. Once the agent's music, voices and effects land here you can see a waveform for every track, drag clips around, change clip gain, add fades, and listen to any part of it.

A traditional DAW is built for a person, with AI as an assistant. This one is the other way round: **the agent generates and makes bulk changes, while you direct the agent and can also audition and fine-tune by hand.** A line that lands half a second late, an effect that buries the voice — fixing it by hand is far quicker than regenerating.

Person and agent share one timeline. Select a range, press "Add to conversation", and that range becomes a reference; write what you want changed after it and the agent knows exactly where you mean. The reverse works too: adjust one clip yourself until it sounds right, then have the agent apply that to the rest.

Every instrument track can also be exported as a MIDI file, one per track, ready to open in Cubase, Reaper or another workstation to be re-voiced or refined there. The whole arrangement can also be written out as a REAPER project (`.rpp`): tracks, clip positions, volume, pan and fades come along; instruments and effects do not, so you load your own once you are in REAPER.
```

**依据 2 · 源码核查**：[src/project/rpp-export.js:250-264](https://github.com/cloudoyx/any-audio/blob/7467262c8d2b2dc5fe4f1442d7261f3a676d13f9/src/project/rpp-export.js#L250-L264)

实际构造并写出 RPP 脚本。

<details>
<summary>查看原文（15行）</summary>

```text
export async function exportProjectRpp({ workspaceRoot, projectId, project, lookup }) {
  const dir = join(projectDir(workspaceRoot, projectId), RPP_DIR)
  const title = safeName(String(project?.name ?? '').trim(), 'project')
  const text = buildRpp(project, { lookup, sampleRate: project?.sampleRate })
  await mkdir(dir, { recursive: true })
  const file = join(dir, `${title}.rpp`)
  await writeFile(file, text, 'utf8')
  // `dir` is the absolute folder, so the panel can say where the file went —
  // the MIDI export reports its folder the same way, and "rpp/" alone does not
  // tell anyone where to look.
  return {
    file: `${RPP_DIR}/${title}.rpp`.replace(/\\/g, '/'),
    dir,
    bytes: Buffer.byteLength(text),
  }
```

</details>

**依据 3 · 源码核查**：[src/tools/project.js:490-500](https://github.com/cloudoyx/any-audio/blob/7467262c8d2b2dc5fe4f1442d7261f3a676d13f9/src/tools/project.js#L490-L500)

可用工程工具链。

<details>
<summary>查看原文（11行）</summary>

```text
export const projectToolDefinition = finalizeTool({
  name: 'anyaudio_project',
  description:
    'Read and write a clip bay project (multi-track timeline). Use it to build a project from material you generated: ' +
    'mode "create" makes one in this workspace, mode "add_material" moves a generated file into the project, registers it ' +
    'and places a clip on a track (creating the track if it does not exist). mode "read" returns the whole arrangement so ' +
    'you can see what is where before changing it; mode "update" edits tracks and clips by their stable ids; mode "render" ' +
    'mixes the project down to a WAV, MP3 or MP4. ' +
    `Every write is validated against the hard limits (${LIMITS.tracks} tracks, ${LIMITS.durationSec / 60} minutes) and appends a history entry ` +
    'so the person can see what changed. When the person asks you to redo a range, change only the clips inside that range and ' +
    'leave the other tracks untouched.',
```

</details>

**依据 4 · 源码核查**：[README.md:97-104](https://github.com/cloudoyx/any-audio/blob/7467262c8d2b2dc5fe4f1442d7261f3a676d13f9/README.md#L97-L104)

可跳过的引导和素材容量。

```text
On a fresh install, opening a new conversation shows a six-step guide: welcome, install a sound source, install a sound pack, pick the narration engine, install the singing engine, meet the clip bay. Every step can be skipped, and **Settings → AnyAudio → Advanced → Replay the guide** brings it back.

The package bundles no audio resources; they are downloaded and installed on first use. Default suggestions:

- Sound source: GeneralUser GS (general-purpose instruments, about 32 MB)
- Sound pack: BaseSFX (237 real recordings, about 161 MB)
- TTS engine: Edge (MiMo-TTS is also available, currently free)
- Singing voicebank: Qixuan (sweet female voice, about 401 MB)
```

#### 缺口

- 未把实际文件交给另一 DAW 打开或计算复改用时。
  **影响**：结构可迁移范围与工时节约仍须测量。
  **进一步探讨**：用一段真实工作材料导出项目，同时核对两轨位置、增益、淡变和残缺效果。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 保存前发现 Agent 与人工修改冲突能否减少返工？

**研究主题**：新假设与验证

#### 完整回答

正式项目的 Web 保存路由校验传入对象和工程 ID 后保存整个工程；正式写入是原子替换，草稿另存。此处未见按基线版本拒绝过时写入的比对。可验证假设是在草稿保存请求中携带草稿起始正式版本，发生碰撞时提示差异并保留两份修改，可减少无意覆盖。对照组只顺序复用现有工程，实验组加入冲突提示，分别让 Agent 与浏览器改同一片段和不同片段，记录丢失修改数、拦截误报数和完成时间；若既有流程能保留两方修改，或提示增加耗时却没有减少覆盖，则不支持假设。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/clipbay-routes.js:205-217](https://github.com/cloudoyx/any-audio/blob/7467262c8d2b2dc5fe4f1442d7261f3a676d13f9/src/host/clipbay-routes.js#L205-L217)

当前正式保存请求的对象与 ID 检查。

<details>
<summary>查看原文（13行）</summary>

```text
    if (method === 'POST') {
      const body = await readJsonBody(req)
      const project = body?.project ?? body
      if (!project || typeof project !== 'object' || Array.isArray(project)) {
        throw new RouteError(400, 'request body must be a project object')
      }
      if (project.id !== projectId) {
        throw new RouteError(400, `project id in the body (${String(project.id)}) does not match the request (${projectId})`)
      }
      // The browser appends its own history entries on semantic operations, so
      // the route must not add a second one for every autosave.
      const saved = await saveProject(root, project, { by: 'user', note: '' })
      return json(res, 200, { ok: true, project: saved })
```

</details>

**依据 2 · 源码核查**：[src/project/store.js:120-141](https://github.com/cloudoyx/any-audio/blob/7467262c8d2b2dc5fe4f1442d7261f3a676d13f9/src/project/store.js#L120-L141)

独立草稿文件和正式项目替换。

<details>
<summary>查看原文（22行）</summary>

```text
export async function saveProject(workspaceRoot, project, { by = 'user', note = '' } = {}) {
  const stamped = stampForSave(project, { by, note })
  validateProject(stamped)
  await atomicWriteJson(projectFile(workspaceRoot, stamped.id), withoutEmptyChains(stamped))
  return stamped
}

/**
 * The clip bay's unsaved work (improvement plan 05).
 *
 * A person editing the timeline is auditioning: they try a gain, a reverb, a
 * split, and only some of it is meant to stay. Writing every attempt straight
 * into project.json made "试听" and "提交" the same act, and the only way back was
 * an undo trail that died with the panel. The draft is that separation: edits go
 * here, `保存` promotes it, `放弃` deletes it, and the Agent keeps reading the
 * committed project.json.
 *
 * It is a file rather than memory so a crash does not lose the work; a normal
 * discard deletes it, so the next open is the last saved arrangement.
 */
export function draftFile(workspaceRoot, projectId) {
  return join(projectDirOf(workspaceRoot, projectId), 'project.draft.json')
```

</details>

**依据 3 · 源码核查**：[src/tools/project.js:490-500](https://github.com/cloudoyx/any-audio/blob/7467262c8d2b2dc5fe4f1442d7261f3a676d13f9/src/tools/project.js#L490-L500)

Agent 可按稳定 ID 改同一时间轴。

<details>
<summary>查看原文（11行）</summary>

```text
export const projectToolDefinition = finalizeTool({
  name: 'anyaudio_project',
  description:
    'Read and write a clip bay project (multi-track timeline). Use it to build a project from material you generated: ' +
    'mode "create" makes one in this workspace, mode "add_material" moves a generated file into the project, registers it ' +
    'and places a clip on a track (creating the track if it does not exist). mode "read" returns the whole arrangement so ' +
    'you can see what is where before changing it; mode "update" edits tracks and clips by their stable ids; mode "render" ' +
    'mixes the project down to a WAV, MP3 or MP4. ' +
    `Every write is validated against the hard limits (${LIMITS.tracks} tracks, ${LIMITS.durationSec / 60} minutes) and appends a history entry ` +
    'so the person can see what changed. When the person asks you to redo a range, change only the clips inside that range and ' +
    'leave the other tracks untouched.',
```

</details>

#### 缺口

- 未执行有意重叠的浏览器与 Agent 保存。
  **影响**：源码风险尚无丢失复现，假设收益未知。
  **进一步探讨**：在隔离工程重复交叉保存，检查最终工程与历史。

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
