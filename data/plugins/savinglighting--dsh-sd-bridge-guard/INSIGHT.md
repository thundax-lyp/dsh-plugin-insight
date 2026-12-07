# dsh-sd-bridge-guard

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[5252332](https://github.com/savinglighting/dsh-sd-bridge-guard/tree/52523327c67557a686e27f6c079b59eb2ca25248)

<!-- BEGIN META -->
[![GitHub ★ 282](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=282&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/savinglighting/dsh-sd-bridge-guard) [![npm 30d 1,444](https://img.shields.io/static/v1?label=npm+30d&message=1%2C444&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-sd-bridge-guard) [![最新发布 2026-10-16](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-16&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-sd-bridge-guard)
<!-- END META -->

> **功能**：将本机 Stable Diffusion 的图片生成与编辑接入 DSH，并提供文件保存及完整性检查。

> **亮点**：[Q01](#research-q01) 将已保存图片和附件状态留在会话附近，[Q03](#research-q03) 可核对随包基线。

> **主要限制**：[Q02](#research-q02) 的服务与资源仍由本机维护者控制；组件的其他功能会引入额外的内容安全边界。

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
  - [Q01 · 正常本地配图怎样在 DSH 会话中交付？](#detail-section-11)
  - [Q02 · 本机服务遇到占用、鉴权或显存不足时如何处理？](#detail-section-12)
  - [Q03 · 文件完整性检查能否代表已验明安装包可信？](#detail-section-13)
  - [Q04 · 何时值得观察，什么对照能决定使用本地生图入口？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：适合已管理本机 SD 服务、想核对普通图片在 DSH 会话中交付路径的用户。

本机浏览器也可以生成和保存，同一会话内的附图需要自行处理。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 普通图片生成 | 生成并保存本机图片 | 依赖自主管理的 SD 服务 |
| 结果查看 | 区分文件和附件 | 附件失败需回查文件 |
| 本机文件比对 | 检查缺失和改动 | 随包基线一致不能证明绝对可信 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| DSH tools 与本机 SD API | 核心功能需要 | 注册并调用生成 | 维持现有本机方式 |
| 已知工作区与资源边界 | 验收需要 | 核对文件和进程 | 不扩大使用 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 查看 | 维护者确认许可与 API 归属 | 版本和进程状态可查 |
| 对照 | 核对允许的样例文件与附件 | 状态无法解释时停止 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次 | 本机模型及图像资源 | 复核安全与配置 | 用时未知 |
| 持续和恢复 | GPU 或 CPU、存储与进程 | 查验附件及本机日志 | 实际资源用量未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 本地图片交付 | 图像落盘和附件分开 | 实测结果和节时 |
| 制品回查 | 路径和摘要比对 | 发布真实与运行质量 |

> **思考**：[Q02](#research-q02) 的服务与资源仍由本机维护者控制；组件的其他功能会引入额外的内容安全边界。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 将已保存图片和附件状态留在会话附近，[Q03](#research-q03) 可核对随包基线。

[Q01](#research-q01) 的附件失败不覆盖文件判据，回查时分别检查。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的服务与资源仍由本机维护者控制；组件的其他功能会引入额外的内容安全边界。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先观察已管理服务的普通样例与产物回执，不扩大不明确的宿主能力。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已查固定源码和材料边界。未运行本机服务或检查实际发行压缩包。

- 已检查：作者 README、包清单、源码路径 README.md、cordis.patch.yml、package.json、sd-bridge.js、verify-integrity.mjs 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定版本的普通本地生图、服务和完整性；额外安全绕过相关功能仅记录风险，未执行任何实现。
- 下一步：独立对照许可内普通样例，核对服务版本、输出以及资源释放。

**分析版本**

- **仓库**：[savinglighting/dsh-sd-bridge-guard](https://github.com/savinglighting/dsh-sd-bridge-guard)
- **版本号**：1.0.3（[固定提交 5252332](https://github.com/savinglighting/dsh-sd-bridge-guard/tree/52523327c67557a686e27f6c079b59eb2ca25248)）
- **版本日期**：2026-10-16（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 提出核对服务归属、文件和附件的独立回执，验证是否减少误重发。

独立对照许可内普通样例，核对服务版本、输出以及资源释放。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 7 | 2078 | 1556 | 352 | — |
| .md | source | 3 | 1958 | — | — | 51650 |
| .js | source | 1 | 4089 | 3257 | 675 | — |

</details>

**活跃度**

[![Issue 未关闭 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=3&color=737b86&logo=github)](https://github.com/savinglighting/dsh-sd-bridge-guard/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/savinglighting/dsh-sd-bridge-guard/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/savinglighting/dsh-sd-bridge-guard/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：已管理本机 Stable Diffusion 的 DSH 用户怎样确认服务归属、产物保存和完整性检查？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 正常本地配图怎样在 DSH 会话中交付？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

已经维护本机 Stable Diffusion 的用户可在 DSH 发起图片任务，工具将图字节写入分配的文件位置，并可通过宿主附件服务另行展示。文件和附件是分开的，附件失败不会删除已保存图片。相较在本机浏览器生成再手工回到会话，正常链路减少交接；需要逐件查看产物内容、路径和其所属进程。此包还包含使受限内容离开原宿主防护边界的功能，不能把整体包等同只有普通生成工具。

#### 证据与依据

**依据 1 · 源码核查**：[sd-bridge.js:3859-3862](https://github.com/savinglighting/dsh-sd-bridge-guard/blob/52523327c67557a686e27f6c079b59eb2ca25248/sd-bridge.js#L3859-L3862)

实际注册工具集合。

```text
  const disposers = []
  for (const tool of [txt2imgTool, img2imgTool, inpaintTool, scriptTool, scriptBTool, injectTool, modelsTool, serverTool, integrityTool]) {
    disposers.push(ctx.tools.register(tool))
  }
```

**依据 2 · 源码核查**：[sd-bridge.js:1504-1531](https://github.com/savinglighting/dsh-sd-bridge-guard/blob/52523327c67557a686e27f6c079b59eb2ca25248/sd-bridge.js#L1504-L1531)

落盘和会话附件的路径与失败分开。

<details>
<summary>查看原文（28行）</summary>

```text
  const paths = []
  const fileNames = []
  const attachments = []
  const replyImages = []
  const attachmentsService = typeof ctxRef.get === 'function' ? ctxRef.get('attachments') : undefined

  let index = 0
  for (const b64 of images) {
    index += 1
    const buffer = Buffer.from(b64, 'base64')
    const seq = total > 1 ? `${base + index - 1}` : `${base}`
    const fileName = `${summary}_${String(seq).padStart(3, '0')}.png`
    const file = path.join(dir, fileName)
    fs.writeFileSync(file, buffer)
    paths.push(file)
    fileNames.push(fileName)
    replyImages.push(`![${summary}](<${file}>)`)
    if (attachmentsService && typeof attachmentsService.saveImage === 'function') {
      try {
        const ref = await attachmentsService.saveImage({ data: buffer, mediaType: 'image/png', name: summary })
        attachments.push(ref)
      } catch (error) {
        log('附件保存失败（不影响出图）：', error && error.message ? error.message : error)
      }
    }
  }
  return { paths, fileNames, dir, attachments, replyImages }
}
```

</details>

#### 缺口

- 没有同版本本地 SD 宿主运行记录。
  **影响**：只能说明代码路径存在。
  **进一步探讨**：在独立已管理环境以普通公开示例核对文件与附件。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 本机服务遇到占用、鉴权或显存不足时如何处理？

**研究主题**：工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

先探测已运行的本机 API，返回就绪则复用，认证拒绝、端口现有服务不符或不允许启动分别报错。只有允许启动且存在配置目标才进入启动准备，多个请求共享等待。进程启动和资源恢复会与用户其他工作争用显存，应由维护者独立确认本机服务及运行权限。把 API 监听起来不表示生成配置、模型或权限已正确。对于只需校验状态的人，保持现有本机环境，不启用改变安全限制的功能。

#### 证据与依据

**依据 1 · 源码核查**：[sd-bridge.js:1097-1127](https://github.com/savinglighting/dsh-sd-bridge-guard/blob/52523327c67557a686e27f6c079b59eb2ca25248/sd-bridge.js#L1097-L1127)

就绪复用与授权、占用和禁止启动分开。

<details>
<summary>查看原文（31行）</summary>

```text
/**
 * 保证 API 可用：已在跑就复用；没在跑且允许 autoStart 就启动并等待就绪。
 * 并发调用共享同一个启动 Promise。
 */
async function ensureServer({ allowStart = true } = {}) {
  const probe = await probeApi()
  if (probe.kind === 'ready') {
    state.base = baseUrl()
    touchIdleTimer()
    return probe.options
  }
  if (probe.kind === 'http-error' && probe.status === 401) {
    throw new Error(`sd-bridge: ${baseUrl()} 需要 API 认证（--api-auth），插件当前没有凭据配置`)
  }
  if (probe.kind === 'http-error') {
    throw new Error(
      `sd-bridge: 端口 ${cfg.port} 已被占用，但该服务没有 A1111 API（HTTP ${probe.status}）。` +
      '请换一个端口，或关闭占用进程后重试。',
    )
  }
  if (!allowStart || !cfg.autoStart) {
    throw new Error(`sd-bridge: SD API 未运行（${baseUrl()}），且当前不允许自动启动`)
  }
  if (!cfg.sdDir) {
    // 自动探测无果：给可执行的安装/指向指引，而不是 spawn 一个不存在的 launch.py
    throw new Error(installGuidance())
  }
  if (state.starting) return state.starting

  state.starting = (async () => {
    if (state.child) stopServer()
```

</details>

**依据 2 · 源码核查**：[sd-bridge.js:3794-3805](https://github.com/savinglighting/dsh-sd-bridge-guard/blob/52523327c67557a686e27f6c079b59eb2ca25248/sd-bridge.js#L3794-L3805)

启动配置和目录探测分开。

<details>
<summary>查看原文（12行）</summary>

```text
export function apply(ctx, config = {}) {
  state.logger = ctx.logger ?? console
  /** cordis.patch.yml 显式覆盖的键：优先级最高，设置面板不覆盖它们。 */
  const patchKeys = new Set(
    Object.keys(DEFAULTS).filter((key) => config && config[key] !== undefined && config[key] !== null),
  )
  for (const key of Object.keys(DEFAULTS)) {
    if (config && config[key] !== undefined && config[key] !== null) cfg[key] = config[key]
  }
  cfg.port = clampInt(cfg.port, 7860, 1024, 65535)
  // sdDir：显式配置优先，为空则自动探测（环境变量 / 自举记录 / 扫盘）
  cfg.sdDir = detectSdDir(cfg.sdDir)
```

</details>

#### 缺口

- 没有同硬件资源恢复、API 鉴权和进程退出证据。
  **影响**：不能断言自动恢复可靠或运行不会影响其他进程。
  **进一步探讨**：只读核对既有 API 状态和版本，保留自身管理方式。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 文件完整性检查能否代表已验明安装包可信？

**研究主题**：工程质量与复用、缺陷与关键质疑、效果与总成本

#### 完整回答

完整性读随包 manifest，区分丢失、改动、额外和一致文件，实际比对本机文件散列而非仅看版本字符串。工具默认使用本地基线，显式联网比较才读取远端。如果随包基线及文件来源本身不能独立核实，一致只能说明相对一致，不能推出发布者可信、设备适配或工具可用。稀疏准备 checkout 中部分 PowerShell 路径未物化，但固定 Git 树列有文件，因此不能据此推断发行包缺失。

#### 证据与依据

**依据 1 · 源码核查**：[verify-integrity.mjs:72-115](https://github.com/savinglighting/dsh-sd-bridge-guard/blob/52523327c67557a686e27f6c079b59eb2ca25248/verify-integrity.mjs#L72-L115)

基于随包清单比较路径和文件摘要。

<details>
<summary>查看原文（44行）</summary>

```text
function checkLocal() {
  if (!fs.existsSync(MANIFEST)) {
    return { ok: false, error: 'manifest.json 不存在（本包未附带基线清单）' }
  }
  const manifest = JSON.parse(fs.readFileSync(MANIFEST, 'utf8'))
  const expected = new Map(manifest.files.map((f) => [f.path, f]))
  const present = new Set(walk(ROOT).filter((p) => p !== 'manifest.json'))

  const missing = []
  const modified = []
  const intact = []
  const extra = []

  for (const [rel, meta] of expected) {
    const abs = path.join(ROOT, rel)
    if (!present.has(rel) || !fs.existsSync(abs)) {
      missing.push({ path: rel, category: meta.category, bytes: meta.bytes, shipped: meta.shipped })
      continue
    }
    const st = fs.statSync(abs)
    const hash = sha256(abs)
    if (hash !== meta.sha256) {
      modified.push({
        path: rel, category: meta.category,
        expectedBytes: meta.bytes, actualBytes: st.size,
        expected: meta.sha256.slice(0, 12), actual: hash.slice(0, 12),
      })
    } else {
      intact.push({ path: rel, category: meta.category })
    }
  }
  for (const rel of present) {
    if (!expected.has(rel) && rel !== 'manifest.json') {
      extra.push({ path: rel })
    }
  }

  return {
    ok: true,
    version: manifest.version,
    expectedCount: expected.size,
    missing, modified, extra,
    intactCount: intact.length,
  }
```

</details>

**依据 2 · 源码核查**：[sd-bridge.js:3672-3690](https://github.com/savinglighting/dsh-sd-bridge-guard/blob/52523327c67557a686e27f6c079b59eb2ca25248/sd-bridge.js#L3672-L3690)

本地检查与可选远端比较独立。

<details>
<summary>查看原文（19行）</summary>

```text
/** sd_integrity 工具：跑检测并把表格交给模型贴给用户。 */
const integrityTool = {
  name: 'sd_integrity',
  description:
    '检测 dsh-sd-bridge-guard 插件的文件完整性：反向比对本机文件与随包 manifest.json，' +
    '列出**缺失**（按必需/辅助/文档分级）、**被修改**、**清单外新增**的文件；' +
    '传 checkRemote: true 时还会拉取 GitHub 上仓库最新的 manifest.json，' +
    '列出「新版本新增了什么、哪些文件更新了、哪些已被仓库移除」。' +
    '用户问「插件是不是缺文件 / 我改的和官方差在哪 / 有没有新版本 / 更新后比一比」时用它。' +
    '把返回的 markdown 原样贴给用户即可（已排好表格）。',
  parameters: {
    type: 'object',
    properties: {
      checkRemote: {
        type: 'boolean',
        description: 'true = 额外联网比对仓库最新版（列出新增/更新/移除的文件）；默认 false 只做本机比对',
      },
    },
    additionalProperties: false,
```

</details>

#### 缺口

- 未下载发行包或验证稳定的独立签名与摘要。
  **影响**：不能作发布制品或安全审计结论。
  **进一步探讨**：从已批准的镜像或正式分发独立复核发布版本和摘要。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 何时值得观察，什么对照能决定使用本地生图入口？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

已有自主管理 SD API、并且能够限制 DSH 插件权限的开发者，可以观察正常配图链是否节约交接。初次投入包括配置模型、显存与目标目录；每轮测实际出图、落盘和附件用时，故障时保护原进程及本机文件。当前建议观察，因为没有实际宿主、设备资源和本包安全边界的证据。可验证的假设是把服务归属、文件和附件并列回显，减少把界面缺图误当生成失败；若正常样例的重复生成和处理时间并未下降，就保留原本地操作。

#### 证据与依据

**依据 1 · 源码核查**：[sd-bridge.js:1504-1531](https://github.com/savinglighting/dsh-sd-bridge-guard/blob/52523327c67557a686e27f6c079b59eb2ca25248/sd-bridge.js#L1504-L1531)

可区分已保存与附件不可用。

<details>
<summary>查看原文（28行）</summary>

```text
  const paths = []
  const fileNames = []
  const attachments = []
  const replyImages = []
  const attachmentsService = typeof ctxRef.get === 'function' ? ctxRef.get('attachments') : undefined

  let index = 0
  for (const b64 of images) {
    index += 1
    const buffer = Buffer.from(b64, 'base64')
    const seq = total > 1 ? `${base + index - 1}` : `${base}`
    const fileName = `${summary}_${String(seq).padStart(3, '0')}.png`
    const file = path.join(dir, fileName)
    fs.writeFileSync(file, buffer)
    paths.push(file)
    fileNames.push(fileName)
    replyImages.push(`![${summary}](<${file}>)`)
    if (attachmentsService && typeof attachmentsService.saveImage === 'function') {
      try {
        const ref = await attachmentsService.saveImage({ data: buffer, mediaType: 'image/png', name: summary })
        attachments.push(ref)
      } catch (error) {
        log('附件保存失败（不影响出图）：', error && error.message ? error.message : error)
      }
    }
  }
  return { paths, fileNames, dir, attachments, replyImages }
}
```

</details>

**依据 2 · 源码核查**：[sd-bridge.js:1097-1119](https://github.com/savinglighting/dsh-sd-bridge-guard/blob/52523327c67557a686e27f6c079b59eb2ca25248/sd-bridge.js#L1097-L1119)

服务错误可以作为故障回执。

<details>
<summary>查看原文（23行）</summary>

```text
/**
 * 保证 API 可用：已在跑就复用；没在跑且允许 autoStart 就启动并等待就绪。
 * 并发调用共享同一个启动 Promise。
 */
async function ensureServer({ allowStart = true } = {}) {
  const probe = await probeApi()
  if (probe.kind === 'ready') {
    state.base = baseUrl()
    touchIdleTimer()
    return probe.options
  }
  if (probe.kind === 'http-error' && probe.status === 401) {
    throw new Error(`sd-bridge: ${baseUrl()} 需要 API 认证（--api-auth），插件当前没有凭据配置`)
  }
  if (probe.kind === 'http-error') {
    throw new Error(
      `sd-bridge: 端口 ${cfg.port} 已被占用，但该服务没有 A1111 API（HTTP ${probe.status}）。` +
      '请换一个端口，或关闭占用进程后重试。',
    )
  }
  if (!allowStart || !cfg.autoStart) {
    throw new Error(`sd-bridge: SD API 未运行（${baseUrl()}），且当前不允许自动启动`)
  }
```

</details>

#### 缺口

- 缺同配置原生操作和 DSH 操作的成本收益数据。
  **影响**：无法确认采用价值。
  **进一步探讨**：以普通图片在独立环境比较实际文件、耗时和失败回退。

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
