# DSH Agnes Studio

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[188174d](https://github.com/zmm863-commits/dsh-agnes-studio/tree/188174de7a4f40778106dc2b90a597bbae0e4652)

<!-- BEGIN META -->
[![GitHub ★ 46](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=46&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zmm863-commits/dsh-agnes-studio) [![npm 30d 5,950](https://img.shields.io/static/v1?label=npm+30d&message=5%2C950&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-agnes-studio) [![最新发布 2026-12-14](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-14&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-agnes-studio)
<!-- END META -->

> **功能**：为 DSH 提供影视创作面板，可将一份片源裁成多个规格。

> **亮点**：同一片源可一次指定多种画幅，每项单独返回地址。[Q01](#research-q01)

> **主要限制**：一份成功就可能显示整批成功，归一化也可能跳过缺失滤镜。[Q02](#research-q02)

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
  - [Q01 · 主片怎样变成多份输出？](#detail-section-11)
  - [Q02 · 怎样辨别部分失败与规格跳过？](#detail-section-12)
  - [Q03 · 怎样验收一批视频？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：短剧作者为不同画幅准备投稿文件。[Q01](#research-q01)

逐个配置编码和输出路径容易漏项。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 裁剪 | 多规格输出 | 限制来源目录 |
| 归一化 | 调整规格 | 取决于滤镜 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 网页宿主 | 必需 | 挂载面板 | 无入口 |
| FFmpeg 和 ffprobe | 裁剪必需 | 探测和编码 | 无法产出 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 作者备份原片 | 确认目录 |
| 转换 | 选择规格 | 检查逐项结果 |
| 验收 | 逐份回放 | 缺项单做 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 本机安装 | 检查滤镜 | 设备未知 |
| 持续使用 | 编码与磁盘 | 复看 | 随片长变化 |
| 失败恢复 | 重编码 | 补做缺项 | 重试次数未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 多裁 | 按目标报告 | 主体完整度 |
| 规格 | 可报跳过 | 平台接受率 |

> **思考**：一份成功就可能显示整批成功，归一化也可能跳过缺失滤镜。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：同一片源可一次指定多种画幅，每项单独返回地址。[Q01](#research-q01)

音频直通失败后尝试转码。

<a id="detail-section-5"></a>

### 1.4 主要限制

一份成功就可能显示整批成功，归一化也可能跳过缺失滤镜。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

先测两种比例并检查所有跳过项。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持上述流程，实际效果和投入尚待验证。

- 已检查：作者 README、包清单、源码路径 src/client/index.ts、src/index.ts、src/crop-engine.ts、src/spec-engine.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅对当前版本作静态分析。
- 下一步：按合格片数量分摊重试和校验时间。

**分析版本**

- **仓库**：[zmm863-commits/dsh-agnes-studio](https://github.com/zmm863-commits/dsh-agnes-studio)
- **版本号**：1.3.1（[固定提交 188174d](https://github.com/zmm863-commits/dsh-agnes-studio/tree/188174de7a4f40778106dc2b90a597bbae0e4652)）
- **版本日期**：2026-12-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

按目标逐项确认或能减少漏交。[Q03](#research-q03)

按合格片数量分摊重试和校验时间。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 13 | 5086 | 4065 | 694 | — |
| .md | source | 19 | 3817 | — | — | 52186 |
| .ts | source | 66 | 36351 | 27595 | 5999 | — |
| .tsx | source | 27 | 15765 | 12572 | 2242 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/zmm863-commits/dsh-agnes-studio/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=3&color=737b86&logo=github)](https://github.com/zmm863-commits/dsh-agnes-studio/issues?q=is%3Aissue+created%3A2026-11-17T12%3A21%3A53.800Z..2026-12-17T12%3A21%3A53.800Z) [![近30天关闭 8](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=8&color=737b86&logo=github)](https://github.com/zmm863-commits/dsh-agnes-studio/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T12%3A21%3A53.800Z..2026-12-17T12%3A21%3A53.800Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：同一段短剧批量转为多个尺寸时，哪些输出能交付？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 主片怎样变成多份输出？

**研究主题**：场景与需求、贡献与相对优势、依赖、兼容与流程、功能与机制

#### 完整回答

短剧作者向不同平台交片时，可从 DSH 面板选择已有片源。宿主裁剪接口限定短剧和生成产物，口播目录会被拒绝。服务把目标规格和焦点交给渲染器，在原片旁的 crops 目录生成多份结果，只为成功项返回媒体地址。依赖网页宿主、本机探测器和编码器。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.ts:179-194](https://github.com/zmm863-commits/dsh-agnes-studio/blob/188174de7a4f40778106dc2b90a597bbae0e4652/src/client/index.ts#L179-L194)

面板和会话入口。

<details>
<summary>查看原文（16行）</summary>

```text
    () => slots.inject(SHELL_OVERLAY, () => slots.register({
      name: SHELL_OVERLAY,
      id: 'agnes-studio',
      order: 100,
    }, AgnesSeat)),
    'dsh-agnes-studio: panel seat',
  )

  // ② 发送通道：挂在会话头部的 actions list 槽上，渲染 null。
  //    slots.inject 会等这个槽被别的插件声明出来；没有会话界面时它就静静等着，
  //    面板照常可用，只是"发送到会话"按钮是禁用态。
  ctx.effect(
    () => slots.inject(SESSION_ACTIONS_SLOT, () => slots.register({
      name: SESSION_ACTIONS_SLOT,
      id: 'agnes-studio-session-bridge',
      order: 900,
```

</details>

**依据 2 · 源码核查**：[src/index.ts:1921-1938](https://github.com/zmm863-commits/dsh-agnes-studio/blob/188174de7a4f40778106dc2b90a597bbae0e4652/src/index.ts#L1921-L1938)

片源范围。

<details>
<summary>查看原文（18行）</summary>

```text
        if (path === '/agnes-studio/api/crop') {
          if (method !== 'POST') {
            jsonResponse(res, 405, { ok: false, error: 'method not allowed' })
            return
          }
          try {
            const parsed = parseJsonBody(await readBody(req))
            if (!parsed.ok) { jsonResponse(res, 400, { ok: false, error: parsed.error }); return }
            const resolved = resolveMediaRef(parsed.body.ref)
            if (!resolved.ok) { jsonResponse(res, resolved.status, { ok: false, error: resolved.error }); return }
            const source = resolved.ref
            // 口播目录的媒体路由只放行单层文件（resolveAnchorMedia 用 basename），
            // crops/ 子目录打不开，所以不如直接明确说明不支持，而不是产出 404 链接。
            if (source.kind === 'anchor') {
              jsonResponse(res, 400, { ok: false, error: '一版多裁目前只支持短剧（dramas/）与生成产物（agent/）里的视频；口播目录的媒体路由不放行 crops/ 子目录' })
              return
            }
            const ext = extname(source.abs).toLowerCase()
```

</details>

**依据 3 · 源码核查**：[src/index.ts:1971-1987](https://github.com/zmm863-commits/dsh-agnes-studio/blob/188174de7a4f40778106dc2b90a597bbae0e4652/src/index.ts#L1971-L1987)

目标、焦点与地址。

<details>
<summary>查看原文（17行）</summary>

```text
            const outDir = join(dirname(source.abs), 'crops')
            const report = await renderCrops(source.abs, {
              outDir,
              ...(profiles !== undefined && profiles.length > 0 ? { profiles } : {}),
              ...(focus !== undefined ? { focus } : {}),
            })
            const outputs = report.outputs.map(o => ({
              ...o,
              url: o.ok && o.file !== '' ? mediaUrlOfPath(join(outDir, o.file)) : '',
            }))
            const reportWithUrls = { ...report, outputs }
            jsonResponse(res, 200, {
              ok: report.ok,
              report: reportWithUrls,
              outputs,
              ...(report.ok ? {} : { error: report.errors.join('；') || '一版多裁失败' }),
            })
```

</details>

**依据 4 · 源码核查**：[src/crop-engine.ts:293-298](https://github.com/zmm863-commits/dsh-agnes-studio/blob/188174de7a4f40778106dc2b90a597bbae0e4652/src/crop-engine.ts#L293-L298)

尺寸探测。

```text

  const probe = await probeMedia(input)
  if (!probe.ok || !(probe.width > 0) || !(probe.height > 0)) {
    report.errors.push(`无法读取源视频尺寸：${probe.error || 'ffprobe 探测失败'}`)
    return report
  }
```

**依据 5 · 源码核查**：[src/crop-engine.ts:354-361](https://github.com/zmm863-commits/dsh-agnes-studio/blob/188174de7a4f40778106dc2b90a597bbae0e4652/src/crop-engine.ts#L354-L361)

编码器。

```text
  const renderOne = async (plan: CropPlan): Promise<CropOutput> => {
    const file = `crop-${plan.id}.mp4`
    const abs = join(outDir, file)
    const baseArgs = ['-i', input, '-vf', plan.filter, '-c:v', 'libx264', '-preset', 'medium', '-crf', '18', '-pix_fmt', 'yuv420p']
    const tail = ['-movflags', '+faststart', abs]
    const run = async (audioArgs: string[]) => ffmpeg([...baseArgs, ...audioArgs, ...tail], timeoutMs)

    let res = await run(probe.hasAudio ? ['-c:a', 'copy'] : [])
```

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 怎样辨别部分失败与规格跳过？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

音频直通失败可改用 AAC 重试，甚至编码器正常退出也要确认文件存在。汇总成功只要求一个目标成功，须逐个查看错误。独立的规格归一流程还可能因缺滤镜而只写色彩标记，或跳过响度处理，不能把导出成功当作满足全部规格。

#### 证据与依据

**依据 1 · 源码核查**：[src/crop-engine.ts:361-381](https://github.com/zmm863-commits/dsh-agnes-studio/blob/188174de7a4f40778106dc2b90a597bbae0e4652/src/crop-engine.ts#L361-L381)

重试和文件核对。

<details>
<summary>查看原文（21行）</summary>

```text
    let res = await run(probe.hasAudio ? ['-c:a', 'copy'] : [])
    if (!res.ok && probe.hasAudio) {
      // `-c:a copy` 可能因源音频编码不被 mp4 接受（如 pcm/vorbis）而失败：
      // 画面没问题就别丢，音频改 AAC 再跑一次，失败原因留 warning。
      report.warnings.push(`${plan.id}：音频直通失败，改为 AAC 128k 重试（${res.error || '未知原因'}）`)
      try { rmSync(abs, { force: true }) } catch { /* ignore */ }
      res = await run(['-c:a', 'aac', '-b:a', '128k'])
    }
    if (!res.ok) {
      try { rmSync(abs, { force: true }) } catch { /* ignore */ }
      return {
        id: plan.id, name: plan.name, file: '', width: 0, height: 0, durationSec: 0, ok: false,
        mode: plan.mode, error: res.error || 'ffmpeg 裁剪失败',
      }
    }
    if (!existsSync(abs) || statSync(abs).size === 0) {
      try { rmSync(abs, { force: true }) } catch { /* ignore */ }
      return {
        id: plan.id, name: plan.name, file: '', width: 0, height: 0, durationSec: 0, ok: false,
        mode: plan.mode, error: 'ffmpeg 正常退出但没有产出文件',
      }
```

</details>

**依据 2 · 源码核查**：[src/crop-engine.ts:421-426](https://github.com/zmm863-commits/dsh-agnes-studio/blob/188174de7a4f40778106dc2b90a597bbae0e4652/src/crop-engine.ts#L421-L426)

任一成功。

```text
  const finalOutputs = outputs.filter(Boolean).concat(unknownOutputs)
  for (const o of finalOutputs) if (!o.ok && o.error) report.errors.push(`${o.id}：${o.error}`)
  report.outputs = finalOutputs
  report.ok = finalOutputs.some(o => o.ok)
  if (!report.ok && report.errors.length === 0) report.errors.push('所有目标 profile 都裁剪失败')
  return report
```

**依据 3 · 源码核查**：[src/spec-engine.ts:471-476](https://github.com/zmm863-commits/dsh-agnes-studio/blob/188174de7a4f40778106dc2b90a597bbae0e4652/src/spec-engine.ts#L471-L476)

色彩降级。

```text
  const colorChain = hasColorspace
    ? `colorspace=iall=${spaceForFilter(probe.colorSpace)}:irange=${probe.colorRange === 'jpeg' ? 'jpeg' : 'tv'}` +
      `:space=${profile.matrix}:primaries=${profile.primaries}:trc=${profile.transfer}:range=${profile.range}`
    : ''
  if (hasColorspace) applied.push('色彩转换（colorspace）')
  else skipped.push({ item: '色彩转换', reason: '本机 ffmpeg 没有 colorspace 滤镜：仅写入输出色彩标记，未做像素级色彩转换' })
```

**依据 4 · 源码核查**：[src/spec-engine.ts:519-524](https://github.com/zmm863-commits/dsh-agnes-studio/blob/188174de7a4f40778106dc2b90a597bbae0e4652/src/spec-engine.ts#L519-L524)

响度跳过。

```text
  applied.push(`编码 libx264 / yuv420p / ${profile.range === 'tv' ? 'limited' : 'full'}`)
  if (probe.hasAudio) {
    applied.push(`音频 ${profile.audioCodec} ${profile.audioKbps}k`)
    if (hasLoudnorm) applied.push(`响度归一（loudnorm → ${profile.targetLufs} LUFS）`)
    else skipped.push({ item: '响度归一', reason: '本机 ffmpeg 没有 loudnorm 滤镜，未做响度归一（响度以出厂预检实测为准）' })
  } else {
```

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样验收一批视频？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

用自有短片备份试两种比例，逐个核对地址、主体位置、声音和跳过项。比对手动逐份导出和按目标清单验收，记录每份合格片的渲染分钟、磁盘占用和漏交次数。若重试与复核更费时，保留原片并单独重做缺项。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:1971-1987](https://github.com/zmm863-commits/dsh-agnes-studio/blob/188174de7a4f40778106dc2b90a597bbae0e4652/src/index.ts#L1971-L1987)

逐目标地址。

<details>
<summary>查看原文（17行）</summary>

```text
            const outDir = join(dirname(source.abs), 'crops')
            const report = await renderCrops(source.abs, {
              outDir,
              ...(profiles !== undefined && profiles.length > 0 ? { profiles } : {}),
              ...(focus !== undefined ? { focus } : {}),
            })
            const outputs = report.outputs.map(o => ({
              ...o,
              url: o.ok && o.file !== '' ? mediaUrlOfPath(join(outDir, o.file)) : '',
            }))
            const reportWithUrls = { ...report, outputs }
            jsonResponse(res, 200, {
              ok: report.ok,
              report: reportWithUrls,
              outputs,
              ...(report.ok ? {} : { error: report.errors.join('；') || '一版多裁失败' }),
            })
```

</details>

**依据 2 · 源码核查**：[src/crop-engine.ts:421-426](https://github.com/zmm863-commits/dsh-agnes-studio/blob/188174de7a4f40778106dc2b90a597bbae0e4652/src/crop-engine.ts#L421-L426)

汇总与错误。

```text
  const finalOutputs = outputs.filter(Boolean).concat(unknownOutputs)
  for (const o of finalOutputs) if (!o.ok && o.error) report.errors.push(`${o.id}：${o.error}`)
  report.outputs = finalOutputs
  report.ok = finalOutputs.some(o => o.ok)
  if (!report.ok && report.errors.length === 0) report.errors.push('所有目标 profile 都裁剪失败')
  return report
```

#### 缺口

- 缺少机器实测和平台验收。
  **影响**：不能计算单位成本。
  **进一步探讨**：按合格片数量分摊重试和校验时间。

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
