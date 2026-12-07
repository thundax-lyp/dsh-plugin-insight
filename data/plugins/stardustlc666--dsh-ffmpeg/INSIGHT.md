# DSH FFmpeg

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[7444655](https://github.com/STARDUSTLC666/dsh-ffmpeg/tree/744465534f618e9171062e13bc9d84633265b1e9)

<!-- BEGIN META -->
[![GitHub ★ 20](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=20&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/STARDUSTLC666/dsh-ffmpeg) [![npm 30d 18,436](https://img.shields.io/static/v1?label=npm+30d&message=18%2C436&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ffmpeg) [![最新发布 2026-12-04](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-04&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ffmpeg)
<!-- END META -->

> **功能**：DSH Host 把 FFprobe、裁切等子进程封装为结构化工具，核对入参、结果与实际产物。

> **亮点**：用户从手工探测和输时间改用工具。[Q01](#research-q01)

> **主要限制**：输出路径总在写前检查源和目标，默认找新文件名；这只解决同名等明确情况，仍要选择临时目录管理并发。[Q02](#research-q02)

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
  - [Q01 · 裁切前后能看到哪些可靠证据？](#detail-section-11)
  - [Q02 · 是否能将输出指向原件，取消体现出什么？](#detail-section-12)
  - [Q03 · 何时封装比命令行有价值？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：重复剪辑软件验收短片的开发人员要保持原件并得到具有所需时段的输出。

用原生 FFmpeg 和 FFprobe 或播放器手动剪和复核。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 模型工具 | 探测、编辑、输出 | 兼容 FFmpeg 与获准文件 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| 目标版本 DSH 与插件入口 | 是 | DSH Host 把 FFprobe、裁切等子进程封装为结构化工具，核对入参、结果与实际产物。 | 用原路径 |
| 隔离测试资料 | 验证需要 | 约束观察与变更范围 | 保持观察结论为待证 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 确定基准 | 用原生 FFmpeg 和 FFprobe 或播放器手动剪和复核。 | 确认原状态 |
| 检查代表路径 | 反复剪短片的工程人员可试验合成素材。 | 时间校验、执行及输出探测。 |
| 对照和恢复 | 用带时间刻度的自制源对照输出和原始摘要。 | 未证明替代人审或节约全部操作。 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 运行依赖及合成视频 | 核参数和输出 | 时间未知 |
| 持续 | 编码资源与格式变化 | 人工复核区间 | 消耗未知 |
| 恢复 | 原件与本机播放器 | 确认中止并重试 | 时间未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 现有能力 | 用户从手工探测和输时间改用工具。 | 未证明替代人审或节约全部操作。 |
| 假设目标 | 未验证假设：常规短片裁切可自动给出更多输出核对线索。 | 没有软硬件成本及视频质量对照。 |

> **思考**：输出路径总在写前检查源和目标，默认找新文件名；这只解决同名等明确情况，仍要选择临时目录管理并发。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：用户从手工探测和输时间改用工具。[Q01](#research-q01)

旧文件和源文件边界。 输出路径总在写前检查源和目标，默认找新文件名；这只解决同名等明确情况，仍要选择临时目录管理并发。

<a id="detail-section-5"></a>

### 1.4 主要限制

输出路径总在写前检查源和目标，默认找新文件名；这只解决同名等明确情况，仍要选择临时目录管理并发。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

反复剪短片的工程人员可试验合成素材。相比手写命令，能同时看真实时长和偏差提示。遇到解码、路径或取消问题回原素材和本机播放器。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已确认固定源码中的接线、处理条件和范围，实际运行及采用效果未验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、src/index.ts、src/tools.ts、src/paths.ts、src/exec.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码，未运行媒体程序、读取真实用户文件或输出视频。
- 下一步：用带时间刻度的自制源对照输出和原始摘要。

**分析版本**

- **仓库**：[STARDUSTLC666/dsh-ffmpeg](https://github.com/STARDUSTLC666/dsh-ffmpeg)
- **版本号**：0.7.23（[固定提交 7444655](https://github.com/STARDUSTLC666/dsh-ffmpeg/tree/744465534f618e9171062e13bc9d84633265b1e9)）
- **版本日期**：2026-12-04（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

未验证假设：常规短片裁切可自动给出更多输出核对线索。[Q03](#research-q03)

用带时间刻度的自制源对照输出和原始摘要。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 4 | 204 | 195 | 8 | — |
| .mjs | test | 19 | 1970 | 1751 | 34 | — |
| .md | source | 11 | 736 | — | — | 9341 |
| .js | source | 9 | 2249 | 2077 | 175 | — |
| .ts | source | 8 | 1706 | 1426 | 169 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/STARDUSTLC666/dsh-ffmpeg/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=1&color=737b86&logo=github)](https://github.com/STARDUSTLC666/dsh-ffmpeg/issues?q=is%3Aissue+created%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z)

暂未获取：近30天关闭。

统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：同一个短片切两次时，能否保证原素材保留并核对真实时长偏差？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 裁切前后能看到哪些可靠证据？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

用户从手工探测和输时间改用工具。工具从会话目录检查输入和时长，完成后再次探测实际时长。验收以自制短片的时间标记和原素材摘要为准，要求找到输出、实测时长符合区间，流拷贝偏差显式说明。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:15-17](https://github.com/STARDUSTLC666/dsh-ffmpeg/blob/744465534f618e9171062e13bc9d84633265b1e9/cordis.patch.yml#L15-L17)

实际 Host 挂载。

```text
- insert:
    - id: ffmpeg
      name: 'dsh-ffmpeg'
```

**依据 2 · 源码核查**：[src/index.ts:36-53](https://github.com/STARDUSTLC666/dsh-ffmpeg/blob/744465534f618e9171062e13bc9d84633265b1e9/src/index.ts#L36-L53)

用宿主 subprocess 运行 FFmpeg、注册和清理工具。

<details>
<summary>查看原文（18行）</summary>

```text
export function apply(ctx: FfmpegPluginContext, config?: FfmpegConfig | null): void {
  registerUpdates(ctx, { name: "dsh-ffmpeg" })

  const cfg = resolveConfig(config)
  const runner = createSubprocessRunner((spec) => ctx.subprocess.spawn(spec), cfg.graceMs, cfg.timeoutMs)

  const disposers: Array<() => void> = []
  for (const definition of buildFfmpegTools(cfg, runner)) {
    disposers.push(ctx.tools.register(definition))
  }
  const teardown = () => {
    for (const dispose of disposers) dispose()
  }
  if (typeof ctx.effect === 'function') {
    ctx.effect(() => teardown, 'ffmpeg.tools()')
  } else if (typeof ctx.on === 'function') {
    ctx.on('dispose', teardown)
  }
```

</details>

**依据 3 · 源码核查**：[src/tools.ts:304-311](https://github.com/STARDUSTLC666/dsh-ffmpeg/blob/744465534f618e9171062e13bc9d84633265b1e9/src/tools.ts#L304-L311)

真实媒体探测。

```text
    async execute(rawArgs: unknown, exec) {
      const args = asRecord(rawArgs)
      const input = assertInputFile(requiredString(args, 'input', '输入文件'), executionCwd(exec))
      const result = await runChecked(runner, probeArgs(cfg.ffprobePath, input), Math.min(timeout, 60000), 'ffprobe', exec?.signal)
      const media: MediaInfo = parseProbeJson(result.stdout)
      return { ok: true, input, summary: buildProbeSummary(media), ...media }
    },
    timeoutMs: Math.min(timeout, 60000),
```

**依据 4 · 源码核查**：[src/tools.ts:361-385](https://github.com/STARDUSTLC666/dsh-ffmpeg/blob/744465534f618e9171062e13bc9d84633265b1e9/src/tools.ts#L361-L385)

时间校验、执行及输出探测。

<details>
<summary>查看原文（25行）</summary>

```text
    async execute(rawArgs: unknown, exec) {
      const args = asRecord(rawArgs)
      const input = assertInputFile(requiredString(args, 'input', '输入文件'), executionCwd(exec))
      const start = optionalTime(args, 'start') ?? 0
      const end = optionalTime(args, 'end')
      let duration: number
      if (end !== undefined) {
        duration = end - start
        if (duration <= 0) throw new Error('end 必须晚于 start。')
      } else {
        duration = requiredTime(args, 'duration', '片段时长')
        if (duration <= 0) throw new Error('duration 必须大于 0。')
      }
      const reencode = args.reencode === true
      const output = resolveOutputPath(input, optionalString(args, 'output'), '.cut', extname(input) || '.mp4', cfg.overwrite, executionCwd(exec))
      await runChecked(runner, cutArgs(cfg.ffmpegPath, { input, start, duration, output, overwrite: cfg.overwrite, reencode }), timeout, 'ffmpeg 剪辑', exec?.signal)
      // 流拷贝按关键帧对齐：-ss 落到 start 之前最近的关键帧，片段可能提前开始、比请求的长。探测真实时长，偏差大时明确提示
      const actualDuration = await probeDurationSeconds(output, exec?.signal)
      let note: string | null = null
      if (actualDuration !== null && Math.abs(actualDuration - duration) > CUT_DURATION_TOLERANCE_SECONDS) {
        if (actualDuration < duration) note = '实际片段短于请求区间，请核对源文件的结尾和剪辑范围。'
        else if (reencode) note = '实际片段长于请求区间，请核对输出流的时间戳。'
        else note = '流拷贝按关键帧对齐，片段可能提前开始。需要精确起点时可用 reencode=true。'
      }
      return { output, start, duration, reencode, actualDuration, note }
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 是否能将输出指向原件，取消体现出什么？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

输出路径总在写前检查源和目标，默认找新文件名；这只解决同名等明确情况，仍要选择临时目录管理并发。统一 runner 同时使用外部取消和超时，拒绝截止后到达的结果；FFprobe 文本超上限提示截断，不进入解析。兼容编解码与真实播放器须独立核。

#### 证据与依据

**依据 1 · 源码核查**：[src/paths.ts:89-109](https://github.com/STARDUSTLC666/dsh-ffmpeg/blob/744465534f618e9171062e13bc9d84633265b1e9/src/paths.ts#L89-L109)

旧文件和源文件边界。

<details>
<summary>查看原文（21行）</summary>

```text
export function resolveOutputPath(input: string | readonly string[], explicit: string | undefined, suffix: string, ext: string, overwrite: boolean, cwd: string = process.cwd()): string {
  const inputs = typeof input === 'string' ? [input] : input
  if (!inputs.length) throw new Error('至少需要一个输入源文件。')
  const primary = resolve(cwd, inputs[0])
  let target: string
  if (explicit !== undefined && explicit.trim() !== '') {
    target = resolve(cwd, explicit.trim())
  } else {
    const base = basename(primary, extname(primary))
    target = join(dirname(primary), sanitizeName(base) + suffix + ext)
  }
  assertOutputNotSource(inputs, target, cwd)
  if (overwrite || !existsSync(target)) return target
  const directory = dirname(target)
  const base = basename(target, extname(target))
  const extension = extname(target)
  for (let index = 1; index < 1000; index++) {
    const candidate = join(directory, base + '_' + index + extension)
    if (!existsSync(candidate)) return candidate
  }
  throw new Error('找不到可用的输出文件名（同名文件超过 999 个），请显式指定 output。')
```

</details>

**依据 2 · 源码核查**：[src/exec.ts:51-81](https://github.com/STARDUSTLC666/dsh-ffmpeg/blob/744465534f618e9171062e13bc9d84633265b1e9/src/exec.ts#L51-L81)

取消与输出上限。

<details>
<summary>查看原文（31行）</summary>

```text
    async run(argv, options) {
      const timeoutMs = options?.timeoutMs ?? defaultTimeoutMs
      const controller = new AbortController()
      const timer = setTimeout(() => controller.abort(new Error('ffmpeg operation timed out')), timeoutMs)
      const signal = options?.signal === undefined
        ? controller.signal
        : AbortSignal.any([options.signal, controller.signal])
      let handle: SubprocessHandleLike
      try {
        handle = spawn({
          argv,
          cwd: options?.cwd ?? process.cwd(),
          stdio: {
            stdin: 'ignore',
            stdout: { maxBytes: COLLECT_BYTES },
            stderr: { maxBytes: COLLECT_BYTES },
          },
          graceMs,
          signal,
        })
        const outcome = await handle.done
        // done 可能因竞态在取消之后才 resolve：以 signal 状态为准，不能当成功返回
        if (signal.aborted) throw signal.reason
        const stdoutRead = handle.collected.stdout?.readFrom(0)
        const stderrRead = handle.collected.stderr?.readFrom(0)
        // collect 上限 4MB，超出时宿主保尾丢头；ffprobe JSON 丢头必然残缺，必须在解析前点名截断
        if (stdoutRead?.lossy === true || stdoutRead?.truncated === true) {
          const program = basename(String(argv[0] ?? '')).replace(/\.exe$/i, '')
          throw new Error(program + ' 输出超过 4MB 已截断（宿主仅保留尾部、丢弃头部），无法解析完整 JSON；请缩小探测范围或改用更小的输入后重试。')
        }
        return { exitCode: outcome.exitCode, signal: outcome.signal, stdout: stdoutRead?.text ?? '', stderr: stderrRead?.text ?? '' }
```

</details>

#### 缺口

- 本地程序版本、实际裁切精度和并发行为未跑。
  **影响**：不能保证每次作业都有正确文件或原子式输出。
  **进一步探讨**：先在临时复制素材测试取消、同名和流拷贝差。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 何时封装比命令行有价值？

**研究主题**：效果与总成本、新假设与验证、采用判断

#### 完整回答

未验证假设：常规短片裁切可自动给出更多输出核对线索。首次装兼容程序及合成短片；持续核编解码、文件和编码时间；故障回播放器、原命令及原件。测首次准备、重复处理和重试耗时，费用与资源均未知。

#### 证据与依据

**依据 1 · 源码核查**：[src/tools.ts:374-385](https://github.com/STARDUSTLC666/dsh-ffmpeg/blob/744465534f618e9171062e13bc9d84633265b1e9/src/tools.ts#L374-L385)

命令和结果反馈有实际路径。

<details>
<summary>查看原文（12行）</summary>

```text
      const reencode = args.reencode === true
      const output = resolveOutputPath(input, optionalString(args, 'output'), '.cut', extname(input) || '.mp4', cfg.overwrite, executionCwd(exec))
      await runChecked(runner, cutArgs(cfg.ffmpegPath, { input, start, duration, output, overwrite: cfg.overwrite, reencode }), timeout, 'ffmpeg 剪辑', exec?.signal)
      // 流拷贝按关键帧对齐：-ss 落到 start 之前最近的关键帧，片段可能提前开始、比请求的长。探测真实时长，偏差大时明确提示
      const actualDuration = await probeDurationSeconds(output, exec?.signal)
      let note: string | null = null
      if (actualDuration !== null && Math.abs(actualDuration - duration) > CUT_DURATION_TOLERANCE_SECONDS) {
        if (actualDuration < duration) note = '实际片段短于请求区间，请核对源文件的结尾和剪辑范围。'
        else if (reencode) note = '实际片段长于请求区间，请核对输出流的时间戳。'
        else note = '流拷贝按关键帧对齐，片段可能提前开始。需要精确起点时可用 reencode=true。'
      }
      return { output, start, duration, reencode, actualDuration, note }
```

</details>

**依据 2 · 源码核查**：[src/exec.ts:71-81](https://github.com/STARDUSTLC666/dsh-ffmpeg/blob/744465534f618e9171062e13bc9d84633265b1e9/src/exec.ts#L71-L81)

回执上限和中止。

<details>
<summary>查看原文（11行）</summary>

```text
        const outcome = await handle.done
        // done 可能因竞态在取消之后才 resolve：以 signal 状态为准，不能当成功返回
        if (signal.aborted) throw signal.reason
        const stdoutRead = handle.collected.stdout?.readFrom(0)
        const stderrRead = handle.collected.stderr?.readFrom(0)
        // collect 上限 4MB，超出时宿主保尾丢头；ffprobe JSON 丢头必然残缺，必须在解析前点名截断
        if (stdoutRead?.lossy === true || stdoutRead?.truncated === true) {
          const program = basename(String(argv[0] ?? '')).replace(/\.exe$/i, '')
          throw new Error(program + ' 输出超过 4MB 已截断（宿主仅保留尾部、丢弃头部），无法解析完整 JSON；请缩小探测范围或改用更小的输入后重试。')
        }
        return { exitCode: outcome.exitCode, signal: outcome.signal, stdout: stdoutRead?.text ?? '', stderr: stderrRead?.text ?? '' }
```

</details>

#### 缺口

- 没有软硬件成本及视频质量对照。
  **影响**：未证明替代人审或节约全部操作。
  **进一步探讨**：用带时间刻度的自制源对照输出和原始摘要。

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
