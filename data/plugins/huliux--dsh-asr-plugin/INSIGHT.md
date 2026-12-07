# DSH ASR

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)

源码版本：[547669c](https://github.com/huliux/dsh-asr-plugin/tree/547669c03fd98469e94c69ea181ec8ada9291605)

<!-- BEGIN META -->
[![GitHub ★ 21](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=21&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/huliux/dsh-asr-plugin)
<!-- END META -->

> **功能**：在 Apple Silicon macOS 本机导入或录制会议音频，提供可引用的带时间戳转写稿。

> **亮点**：本机转写、受控导出与 DSH 里后续引用接通。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：录音、写文件、引用稿件到外部模型与实际删除各有边界。[Q02](#research-q02)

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
  - [Q01 · 本机会议从录音到稿件怎么组织？](#detail-section-11)
  - [Q02 · 何时审批，数据和停止范围怎么核实？](#detail-section-12)
  - [Q03 · 与现有录音转写相比如何验收？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：Mac 上需要转写自己已获同意音频的用户可以保留稿件并在 DSH 内显式引用。[Q01](#research-q01)

用已有音频转写工具并人工复制校验过的原稿。[Q03](#research-q03)

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

| 能力 | 用途 | 边界 |
| --- | --- | --- |
| 本机处理 | 生成会议稿 | Apple Silicon 和模型制品 |
| 导出 | 写出明确版本 | 宿主审批 |
| 恢复 | 整理孤儿任务和录音 | 可能失败 |

**流程与依赖**

| 条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| 兼容 macOS 和 DSH | 是 | 录音、状态与入口 | 无法装配 |
| 音频许可与本地模型 | 录音和识别需要 | 提供资源 | 无法采集或转写 |

| 阶段 | 动作 | 判据 |
| --- | --- | --- |
| 准备 | 用户核对许可和合成音频 | 范围明确 |
| 转写 | 回读提交版本和标签 | 原稿可查 |
| 退出 | 检查取消、导出或恢复 | 范围可解释 |

**效果与成本**

| 阶段 | 资源 | 人工 | 未知 |
| --- | --- | --- | --- |
| 首次 | 本机模型与存储 | 检查权限 | 大小和时间未重测 |
| 持续 | 本机算力与可能外部总结 | 纠正错误 | 实测未知 |
| 退出 | 保留音频与导出 | 确认版本和残留 | 恢复未验证 |

| 效果 | 已有 | 待验 |
| --- | --- | --- |
| 稿件 | 实际管线与状态 | 准确率 |
| 保护 | 模型工具审批分支 | 实机范围 |
| 恢复 | 启动协调与卸载 | 实际可恢复数据 |

> **思考**：录音、写文件、引用稿件到外部模型与实际删除各有边界。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：本机转写、受控导出与 DSH 里后续引用接通。[Q01](#research-q01) [Q02](#research-q02)

分开录音许可、版本化识别、工具写盘与下游模型。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

录音、写文件、引用稿件到外部模型与实际删除各有边界。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

试验合成样例，检查真实稿件权限、准确度和导出再决定继续。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源核查了会议装配、运行终态及工具审批，未录音、下载权重或使用外部模型。

- 已检查：作者 README、包清单、源码路径 README.md、src/application/meeting-application.ts、src/application/meeting-transcription-run.ts、src/application/recording-application.ts、src/index.ts、src/tools/meeting-tools.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包的 Host、主要录音转写和审批事件。
- 下一步：固定源码与作者说明，无运行证据。

**分析版本**

- **仓库**：[huliux/dsh-asr-plugin](https://github.com/huliux/dsh-asr-plugin)
- **版本号**：0.1.6（[固定提交 547669c](https://github.com/huliux/dsh-asr-plugin/tree/547669c03fd98469e94c69ea181ec8ada9291605)）
- **版本日期**：2026-11-11（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

在准确率、同意和数据范围不退化时，显式引用可省整理步骤；否则退回原办法。[Q03](#research-q03)

固定源码与作者说明，无运行证据。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 22 | 1226 | — | — | 9653 |
| .mjs | source | 52 | 6706 | 6260 | 29 | — |
| .js | source | 1 | 12 | 12 | 0 | — |
| .ts | source | 166 | 25833 | 23737 | 27 | — |
| .tsx | source | 8 | 845 | 795 | 1 | — |
| .ts | test | 130 | 21007 | 19114 | 48 | — |
| .mjs | example | 3 | 164 | 155 | 0 | — |
| .md | example | 1 | 21 | — | — | 114 |
| .ts | example | 1 | 22 | 17 | 0 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/huliux/dsh-asr-plugin/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/huliux/dsh-asr-plugin/issues?q=is%3Aissue+created%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/huliux/dsh-asr-plugin/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：已征得同意的本机会议音频，能否得到可回读并受控导出的版本化原稿？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 本机会议从录音到稿件怎么组织？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

拥有 Apple Silicon macOS、需要将已获同意的录音转成会议纪要的人，可在 DSH 里处理自己的音频。宿主读取数据根和资源清单，取得本机工作目录租约，打开音频库与会议库，再把录音、ASR、分说话人和 job 服务装配到应用，实际登记会议工具。转写作业按会议及基准版本判定结束，允许区分已经提交、失败或取消。相比独立导出音频后手工复制文字，增加可从 DSH 继续引用的原稿入口。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:204-232](https://github.com/huliux/dsh-asr-plugin/blob/547669c03fd98469e94c69ea181ec8ada9291605/src/index.ts#L204-L232)

数据根租约、音频及工作进程准备

<details>
<summary>查看原文（29行）</summary>

```text
export async function apply(context: Context, config: ParsedConfig): Promise<void> {
  refreshSettingsOnActivation(context);
  const paths = resolveRuntimePaths(config);
  const lifetime: HostLifetime = {
    downloads: undefined,
    models: undefined,
    application: undefined,
    lease: await acquireDataRootLease(paths.dataRoot),
    repository: undefined,
  };
  try {
    await prepareDatabaseDirectory(paths.dataRoot);
    const fingerprint = await fingerprintAssetManifest(MANIFEST_PATH);
    const runtimeAssets = runtimeAssetsResolver(paths.dataRoot);
    const audioStore = await openManagedAudioStore({
      dataRoot: paths.dataRoot,
      subprocess: context.subprocess,
    });
    const repository = openMeetingRepository(paths.databasePath);
    lifetime.repository = repository;
    const recording = createProductRecordingFactories({
      expectedFingerprint: fingerprint,
      inspectHelperSignature: createDshRecordingHelperSignatureInspector(context.subprocess),
      packageRoot: PACKAGE_ROOT,
      runtimeAssets,
      subprocess: context.subprocess,
    });
    const models = new RecordingModelWorker({ spawner: createDshWorkerSpawner(context.subprocess),
      meetingsRoot: paths.managedAudioDirectory, workRoot: join(paths.dataRoot, "work") });
```

</details>

**依据 2 · 源码核查**：[src/index.ts:234-250](https://github.com/huliux/dsh-asr-plugin/blob/547669c03fd98469e94c69ea181ec8ada9291605/src/index.ts#L234-L250)

实际会议应用、恢复和宿主工具装配

<details>
<summary>查看原文（17行）</summary>

```text
    const application = new MeetingApplication({
      prepareRuntime: createRuntimePreparer(context, paths, models),
      asr: createWorkerRunner(context, "asr", fingerprint, paths, runtimeAssets),
      audioStore,
      dataRoot: paths.dataRoot,
      diarization: createWorkerRunner(context, "diarization", fingerprint, paths, runtimeAssets),
      engineFingerprint: fingerprint,
      jobs: context.jobs,
      recording,
      repository,
    });
    lifetime.application = application;
    registerConfigUpdates<ParsedConfig>(context, next => resolveRuntimePaths(next).dataRoot !== paths.dataRoot);
    context.effect(() => () => disposeHost(lifetime), "dsh-asr: application lifecycle");
    const reconciliation = await application.reconcileStartup();
    logReconciliation(context, reconciliation);
    registerMeetingTools(context, application);
```

</details>

**依据 3 · 源码核查**：[src/application/meeting-transcription-run.ts:330-361](https://github.com/huliux/dsh-asr-plugin/blob/547669c03fd98469e94c69ea181ec8ada9291605/src/application/meeting-transcription-run.ts#L330-L361)

版本与不同终态

<details>
<summary>查看原文（32行）</summary>

```text
    this.decision = committed.outcome === "committed"
      ? completedDecision(committed.meeting)
      : this.decisionFrom(committed.meeting);
    if (this.decision.outcome.status === "completed") this.progress.update("cleaning", 99);
  }

  private decisionFrom(meeting: MeetingRecord): RunDecision {
    if (meeting.committedStatus !== null
      && meeting.transcriptVersion > this.identity.baseVersion) {
      return completedDecision(meeting);
    }
    if (meeting.status === "cancelled") return killedDecision();
    return failedDecision(meeting.errorCode ?? "ENGINE_FAILURE");
  }

  private linearizeFailure(error: unknown): void {
    if (this.decision !== null) return;
    const cancelled = this.controller.signal.aborted || error instanceof TranscriptionRunCancelled;
    const code = failureCode(error, cancelled);
    try {
      const result = this.dependencies.repository.finishRun({
        meetingId: this.identity.meetingId,
        runId: this.identity.runId,
        baseVersion: this.identity.baseVersion,
        outcome: cancelled ? "cancelled" : "failed",
        errorCode: code,
        errorStage: this.progress.stage,
        nowMs: this.timestamp(),
      });
      this.decision = result.outcome === "already_committed"
        ? completedDecision(result.meeting)
        : cancelled ? killedDecision() : failedDecision(code);
```

</details>

#### 缺口

- 实际设备识别质量、说话人分段和资产兼容。
  **影响**：标签只能标语音组，不能证明说话人身份。
  **进一步探讨**：用合成双人音频检查已提交原稿。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 何时审批，数据和停止范围怎么核实？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

录音准备会并行等运行时和权限；模型工具开采集、导出及破坏性操作会在已有下游判定允许后交给宿主审批。独立界面具体操作需按相应宿主验证。启动会协调孤儿任务、恢复录音片段和重试删除，卸载会等待当前工作取消完成。作者特别标明本机处理音频，后续将稿件交给 DSH 的外部模型可能发送内容，所以录音许可、本机保存、托管模型和文件导出分别核对。

#### 证据与依据

**依据 1 · 源码核查**：[src/application/recording-application.ts:169-180](https://github.com/huliux/dsh-asr-plugin/blob/547669c03fd98469e94c69ea181ec8ada9291605/src/application/recording-application.ts#L169-L180)

启动录音前单独检查权限

<details>
<summary>查看原文（12行）</summary>

```text
  }

  private async admitStart(signal?: AbortSignal) {
    const controller = new AbortController();
    const admissionSignal = signal === undefined ? controller.signal
      : AbortSignal.any([signal, controller.signal]);
    const preparation = Promise.resolve().then(() => this.dependencies.prepareRuntime?.(admissionSignal, "recording"));
    const permission = Promise.resolve().then(() => this.dependencies.checkPermissions?.(admissionSignal));
    try {
      const [runtime] = await Promise.all([preparation, permission]);
      return runtime;
    } catch (error) {
```

</details>

**依据 2 · 源码核查**：[src/tools/meeting-tools.ts:872-901](https://github.com/huliux/dsh-asr-plugin/blob/547669c03fd98469e94c69ea181ec8ada9291605/src/tools/meeting-tools.ts#L872-L901)

实际模型工具拦截与审批

<details>
<summary>查看原文（30行）</summary>

```text
async function approvalDecision(
  execution: ToolExecution,
  next: () => Promise<PreToolDecision>,
): Promise<PreToolDecision> {
  const downstream = await next();
  if (downstream.kind !== "allow") return downstream;
  const exportReason = transcriptExportApprovalReason(execution);
  if (exportReason !== null) return { kind: "ask", reason: exportReason };
  const action = recordingAction(execution);
  const opensCapture = action === "start" || action === "mic_on" || action === "system_on";
  if (!DESTRUCTIVE_TOOLS.has(execution.name) && !opensCapture) {
    return downstream;
  }
  return {
    kind: "ask",
    reason: execution.name === "meeting_delete"
      ? "删除会永久移除该会议的受管音频和转写"
      : execution.name === "meeting_retranscribe"
        ? "重跑会消耗本地算力，并在成功后替换当前转写版本"
        : "打开采集会新增敏感音频来源",
  };
}

export function registerMeetingTools(
  context: Context,
  application: MeetingToolApplication,
): void {
  for (const tool of createMeetingTools(application)) context.tools.register(tool);
  context.on("tools/pre-execute", approvalDecision);
}
```

</details>

**依据 3 · 源码核查**：[src/application/meeting-application.ts:380-401](https://github.com/huliux/dsh-asr-plugin/blob/547669c03fd98469e94c69ea181ec8ada9291605/src/application/meeting-application.ts#L380-L401)

启动协调与异常整理

<details>
<summary>查看原文（22行）</summary>

```text
  async reconcileStartup(): Promise<StartupReconciliationResult> {
    this.assertAccepting();
    this.assertIdle();
    const orphanedRuns = this.dependencies.repository.reconcileOrphanedRuns(this.now());
    const recordingRecovery = await this.recoverRecordingSources();
    let completedDeletions = 0;
    const failedDeletionIds: string[] = [];
    for (const meeting of this.dependencies.repository.listDeletingMeetings()) {
      try {
        await this.completeFencedDeletion(meeting.meetingId, meeting.transcriptVersion);
        completedDeletions += 1;
      } catch {
        failedDeletionIds.push(meeting.meetingId);
      }
    }
    await this.dependencies.audioStore.cleanupAllWork();
    return {
      orphanedRuns,
      completedDeletions,
      failedDeletionIds,
      ...recordingRecovery,
    };
```

</details>

**依据 4 · 源码核查**：[src/application/meeting-application.ts:667-675](https://github.com/huliux/dsh-asr-plugin/blob/547669c03fd98469e94c69ea181ec8ada9291605/src/application/meeting-application.ts#L667-L675)

卸载取消及等待

```text
  private async performShutdown(): Promise<void> {
    this.accepting = false;
    const active = this.active;
    if (active !== null) {
      active.hooks.cancel("plugin unloading");
      await active.hooks.done;
    }
    this.recordingDraft = null;
    this.recording?.clear();
```

**依据 5 · 作者声明**：[README.md:114-124](https://github.com/huliux/dsh-asr-plugin/blob/547669c03fd98469e94c69ea181ec8ada9291605/README.md#L114-L124)

作者给出本地与外部模型边界

<details>
<summary>查看原文（11行）</summary>

```text
Audio inference runs locally after model preparation. Reading a transcript with
an LLM can send its content to the provider configured in DSH; host configuration
and provider terms govern that operation.

## Limitations

- Speaker labels distinguish voices within a meeting; they do not establish
  personal identity. Recognition and speaker accuracy depend on input conditions;
  no general accuracy benchmark is reported.
- Three fixed model weights currently have one verified provider. A provider
  outage can prevent installation; same-named weights cannot be substituted.
```

</details>

#### 缺口

- 录音设备或系统权限撤销、真实退出及部分记录恢复没验证。
  **影响**：不能宣称所有输入与存储都不出本机或总能恢复。
  **进一步探讨**：先用公开合成音频对照权限和取消，保留原始制品。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 与现有录音转写相比如何验收？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

将同一个合成会议分别交给现用工具和本机 ASR，记录首次准备时间、实时性、实际错误词、说话分组、保存导出和取消。假设 DSH 的显式引用减少人工搬运时间，不增加错误、外部发送或退出难度；若权重取不到、权限不明、转写不准或原稿版本难判断，保留既有流程。费用应区分本机算力和用户明确调用的外部总结；无本轮测量。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:25-37](https://github.com/huliux/dsh-asr-plugin/blob/547669c03fd98469e94c69ea181ec8ada9291605/README.md#L25-L37)

作者的宿主、CPU 架构和 OS API 条件

<details>
<summary>查看原文（13行）</summary>

```text
## Compatibility

| Component | Requirement |
| --- | --- |
| Host | DSH 0.2.0-rc.2, 0.2.1-rc.2, 0.2.1-rc.3, 0.2.1-rc.5, or the 0.2.2 series from rc.1 |
| Runtime | Node.js 24 |
| Platform | macOS, Apple Silicon (`darwin` / `arm64`) |
| Microphone API | macOS 13.5 or later |
| System audio and dual-track APIs | macOS 14.2 or later |

These macOS versions specify API availability; they are not a tested OS matrix.
DSH desktop and Web modes both process audio on the Mac running DSH.
Windows, Linux and Intel Macs are unsupported.
```

</details>

**依据 2 · 作者声明**：[README.md:118-124](https://github.com/huliux/dsh-asr-plugin/blob/547669c03fd98469e94c69ea181ec8ada9291605/README.md#L118-L124)

作者的准确率与模型资产覆盖限制

```text
## Limitations

- Speaker labels distinguish voices within a meeting; they do not establish
  personal identity. Recognition and speaker accuracy depend on input conditions;
  no general accuracy benchmark is reported.
- Three fixed model weights currently have one verified provider. A provider
  outage can prevent installation; same-named weights cannot be substituted.
```

**依据 3 · 源码核查**：[src/application/meeting-transcription-run.ts:330-361](https://github.com/huliux/dsh-asr-plugin/blob/547669c03fd98469e94c69ea181ec8ada9291605/src/application/meeting-transcription-run.ts#L330-L361)

用最终版本状态辨认是否实际提交

<details>
<summary>查看原文（32行）</summary>

```text
    this.decision = committed.outcome === "committed"
      ? completedDecision(committed.meeting)
      : this.decisionFrom(committed.meeting);
    if (this.decision.outcome.status === "completed") this.progress.update("cleaning", 99);
  }

  private decisionFrom(meeting: MeetingRecord): RunDecision {
    if (meeting.committedStatus !== null
      && meeting.transcriptVersion > this.identity.baseVersion) {
      return completedDecision(meeting);
    }
    if (meeting.status === "cancelled") return killedDecision();
    return failedDecision(meeting.errorCode ?? "ENGINE_FAILURE");
  }

  private linearizeFailure(error: unknown): void {
    if (this.decision !== null) return;
    const cancelled = this.controller.signal.aborted || error instanceof TranscriptionRunCancelled;
    const code = failureCode(error, cancelled);
    try {
      const result = this.dependencies.repository.finishRun({
        meetingId: this.identity.meetingId,
        runId: this.identity.runId,
        baseVersion: this.identity.baseVersion,
        outcome: cancelled ? "cancelled" : "failed",
        errorCode: code,
        errorStage: this.progress.stage,
        nowMs: this.timestamp(),
      });
      this.decision = result.outcome === "already_committed"
        ? completedDecision(result.meeting)
        : cancelled ? killedDecision() : failedDecision(code);
```

</details>

#### 缺口

- 无同版本机器上时间、精度和退出对照。
  **影响**：只适合限定的试验。
  **进一步探讨**：从已获同意的合成短录音和一次正常导出开始。

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)
