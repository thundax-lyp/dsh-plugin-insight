# ModLens

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[1eb7a85](https://github.com/liustack/modlens/tree/1eb7a85cc7c38980a0619301e2519062baa8d4b9)

<!-- BEGIN META -->
[![GitHub ★ 5,159](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=5%2C159&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/liustack/modlens) [![npm 30d 228,993](https://img.shields.io/static/v1?label=npm+30d&message=228%2C993&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@liustack/modlens) [![最新发布 2026-11-25](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-25&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@liustack/modlens)
<!-- END META -->

> **功能**：为 DSH 文本模型补充贴图和图像读取能力，将截图转换成可追问的结构化文字证据。

> **亮点**：[Q01](#research-q01) 的附件标识保留了截图的追问入口，[Q02](#research-q02) 的目录扫描可在路由晚到时补出包装项。[Q03](#research-q03) 中三条 Web 路由与缓存监听有清楚的退出位置，避免把关闭配置仅视为界面隐藏。

> **主要限制**：[Q04](#research-q04) 中一次读图的实际服务、备用路线及留存决定截图能否交给引擎。结构化结果仍可能抄错字段，[Q03](#research-q03) 的测试替身也不能证明真实宿主关停已验收。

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
  - [Q01 · 两条贴图入口如何接到同一读图能力，附件焦点追问如何复用？](#detail-section-11)
  - [Q02 · 模型后来可用时包装入口何时出现，原生视觉与未知能力如何处理？](#detail-section-12)
  - [Q03 · 开关或重载 Web 组件后，三条 HTTP 路由和监听器如何收尾，赞助图怎么加载？](#detail-section-13)
  - [Q04 · 对截图出站、结构准确、配置与成本有什么足够依据？](#detail-section-14)
  - [Q05 · 何种配置适合试用，如何检验截图复用与重载修复的价值？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在 DSH 文本模型会话里反复查看非敏感截图或图表的人，需要把关键文字、数字和不确定项对应回原图，也要能继续追问同一张图。

用同一批截图比较直接看图手填、已有的原生视觉、以及本组件提供的可追问证据。若原生视觉已支持同样的工作流，额外引擎和包裹层引入了前置配置与复核负担。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 粘贴图像转路径 | 在已经确认仅接收文本的 Web 会话中传图片引用 | 需要 Web 服务、受信请求和受支持的图像类型 |
| 附件读图与焦点追问 | 对同一截图再次提取指定信息 | 需要可识别附件及可用视觉引擎 |
| 模型包装发现 | 将结构化图像证据交给符合条件的文本模型 | 依赖宿主目录、可用上游供应商和视觉引擎 |
| 引擎设置卡 | 查看或修改图像处理引擎 | 需要 Web 客户端与权限检查，影响共享 CLI 配置 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| DSH 与 Node.js >=22.19 | 必需 | 加载宿主服务与包入口 | 无本版兼容依据 |
| 获准的视觉引擎与配置 | 读图必需 | 执行结构识别 | 工具返回读取失败或尝试备用引擎 |
| DSH Web 服务与相应开关 | 贴图上传和设置页必需 | 装配浏览器入口与三条路由 | 非 Web 路径不调用这些入口 |
| 模型目录事件 | 延迟出现的路由即时重扫需要 | 发现凭据和模型变化 | 仅依赖已有触发及有界重试 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 准备 | 用户检查固定插件版本、引擎和数据政策 | 出站目的地不明则不用真实截图 |
| 读取 | 在隔离 Web profile 上贴合成图片并追问字段 | 字段和附件引用均对应原图 |
| 复核 | 人工核对关键字段，改换焦点再次读图 | 错配或超差时人工摘录 |
| 退出 | 禁用并确认 Web 路由随之撤回 | 仍能访问旧接口时停止使用该 profile 并核查宿主 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次使用 | 宿主、视觉引擎和测试 profile | 核对获准的服务路线、配置和试用图 | 工时与费用未知 |
| 持续使用 | 视觉请求、家目录配置与临时文件 | 逐字段核对，检查投递与备用路线 | 单图价格、实测时长及复用率未知 |
| 失败恢复 | 重读或备用调用可能产生额外资源消耗 | 重新附图、切换回人工及核对关停 | 失败率、重试放大及退出工时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 同图追问 | 附件身份与关注点共同决定读取缓存 | 用户工作量和读图错配率 |
| 路由晚到 | 按模型与凭据事件重扫目录 | 实际宿主事件覆盖与等待时间 |
| 禁用与重载 | 作用域拥有 HTTP 路由 disposer 与缓存监听 | 目标宿主关停行为和升级兼容 |
| 原图识别 | 提供方结果通过结构校验 | 字段正确率、费用和实际留存 |

> **思考**：[Q04](#research-q04) 中一次读图的实际服务、备用路线及留存决定截图能否交给引擎。结构化结果仍可能抄错字段，[Q03](#research-q03) 的测试替身也不能证明真实宿主关停已验收。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 的附件标识保留了截图的追问入口，[Q02](#research-q02) 的目录扫描可在路由晚到时补出包装项。[Q03](#research-q03) 中三条 Web 路由与缓存监听有清楚的退出位置，避免把关闭配置仅视为界面隐藏。

将图片读取的输入归一化放在缓存查找前。目录扫描通过 pending 状态合并事件，路由生命周期把需要成对注册与撤回的对象交由同一个作用域持有。配置接口与静态图片分别承担权限检查和静态响应。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q04](#research-q04) 中一次读图的实际服务、备用路线及留存决定截图能否交给引擎。结构化结果仍可能抄错字段，[Q03](#research-q03) 的测试替身也不能证明真实宿主关停已验收。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q05](#research-q05) 先查批准的引擎、数据去向和预算，再以两张可区别的合成图分别测试初读、重复追问和关停。若关停前已经开始粘贴，确认收到的路径后再主动补贴遗漏图片。原图错配、关键字段误读、端点不明或禁用后旧路由仍留存时，回到人工摘录或已验收的原生视觉。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

证据来自固定版本源码与已提交的测试定义。视觉识别效果、真实宿主生命周期和采用收益均待实测。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、README.md、dsh/index.js、dsh/client.js、src/analyzer.ts、src/dshRouteLifecycle.test.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码覆盖 DSH 双端发布、图片路径与附件读取、模型目录扫描、Web 作用域注销、设置图片及视觉引擎结构校验。
- 下一步：先用实际目标 profile 核查注入、启用与关停，再用非敏感同图题组比较人工与插件，记录关键字段准确、原图错配、复核时间、服务费用和请求去向。

**分析版本**

- **仓库**：[liustack/modlens](https://github.com/liustack/modlens)
- **版本号**：3.28.1（[固定提交 1eb7a85](https://github.com/liustack/modlens/tree/1eb7a85cc7c38980a0619301e2519062baa8d4b9)）
- **版本日期**：2026-12-08（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 提出一个待验证假设。用图像身份绑定后续焦点、并让 Web 作用域在禁用时注销路由，可能同时减少复核时重复找图和试用后的退出操作。

先用实际目标 profile 核查注入、启用与关停，再用非敏感同图题组比较人工与插件，记录关键字段准确、原图错配、复核时间、服务费用和请求去向。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 31 | 4105 | — | — | 65368 |
| .js | source | 4 | 4101 | 2775 | 1184 | — |
| .mjs | source | 5 | 837 | 627 | 155 | — |
| .mjs | test | 1 | 142 | 107 | 26 | — |
| .ts | test | 45 | 21196 | 18046 | 1802 | — |
| .ts | source | 42 | 9760 | 7254 | 1938 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/liustack/modlens/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 9](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=9&color=737b86&logo=github)](https://github.com/liustack/modlens/issues?q=is%3Aissue+created%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z) [![近30天关闭 9](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=9&color=737b86&logo=github)](https://github.com/liustack/modlens/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z)



统计日期：2026-12-09。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在 DSH 文本路由重复追问截图的场景中，本版的挂载、读图与热重载能改善哪些明确步骤，何时应保留手工摘录或原生视觉？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 两条贴图入口如何接到同一读图能力，附件焦点追问如何复用？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

在同一 DSH 文本会话里核对图表数字时，输入管线有两条。已确认的文本路由可经 Web 粘贴接口把图片保存为私有临时文件，输入框收到文件路径，读图工具再调用 CLI。文件需存续到真正读取，后续粘贴才异步触发过期清理，所以关停接口不会删除已有文件。改用“modlens vision”包装入口时，保留宿主图片附件，包装链从宿主附件存储读字节，调用视觉 CLI 后把文字证据交给底层文本模型。成功并得到规范的 SHA 引用才发出标签。追问时，工具将整行证据标签与裸 ID 归成相同附件身份，先查已登记引用，再用身份和关注点作为键共用相同读取，改变关注点可发起不同读取。无引用或畸形标识被拒绝，不会改作文件读。相比重新寻找原图再手填，插件把可追溯的追问保留在会话中。原图中的数字、单位及不确定项仍需逐项核对。

#### 证据与依据

**依据 1 · 源码核查**：[dsh/index.js:652-679](https://github.com/liustack/modlens/blob/1eb7a85cc7c38980a0619301e2519062baa8d4b9/dsh/index.js#L652-L679)

上传识别后写入私有文件，等待后续粘贴触发清理。

<details>
<summary>查看原文（28行）</summary>

```text
        }
        const buffer = Buffer.concat(chunks)
        const sniff = PASTE_SNIFFS.find((s) => s.test(buffer))
        if (!sniff) {
          res.writeHead(400, { 'content-type': 'application/json' })
          res.end(JSON.stringify({ error: 'not a recognized image (png/jpeg/gif/webp/heic)' }))
          return
        }
        const { mkdtemp, writeFile } = await import('node:fs/promises')
        const { join } = await import('node:path')
        const root = await openPasteRoot(config.pasteDir)
        const dir = await mkdtemp(join(root, 'p-'))
        const file = join(dir, `paste${sniff.ext}`)
        await writeFile(file, buffer, { mode: 0o600 })
        // This one cannot be deleted when the request ends: its path is what
        // goes into the composer, so the file has to outlive the response and
        // survive until the model reads it. Nothing was ever collecting them
        // afterwards though, so they accumulated for as long as dsh was
        // installed (issue #51). Sweeping the expired ones here keeps it to
        // the moment a paste already costs a disk write, with no timer to
        // own and nothing running when nobody is pasting.
        // Fire and forget: the response must not wait on housekeeping. The
        // promise is kept so a test can await the side effect instead of
        // racing it, which is otherwise a coin flip decided by the scheduler.
        lastPasteSweep = sweepExpiredPastes(Date.now(), root)
        void lastPasteSweep
        res.writeHead(200, { 'content-type': 'application/json' })
        res.end(JSON.stringify({ path: file }))
```

</details>

**依据 2 · 源码核查**：[dsh/index.js:139-152](https://github.com/liustack/modlens/blob/1eb7a85cc7c38980a0619301e2519062baa8d4b9/dsh/index.js#L139-L152)

整标签与裸标识的入口归一化。

<details>
<summary>查看原文（14行）</summary>

```text
// The evidence line reads `attachment-id: sha256:...`, and a model told to
// pass the id may hand back the whole line (#133).
const ATTACHMENT_ID_LABEL = /^attachment-id:\s*/i

/**
 * The attachment id a tool `path` names, or undefined when it names a file
 * or URL. A labeled value is an id whatever follows the label, so a mangled
 * one gets the clear refusal too.
 */
function attachmentIdArg(path) {
  const trimmed = path.trim()
  const value = trimmed.replace(ATTACHMENT_ID_LABEL, '')
  return value !== trimmed || ATTACHMENT_ID_PREFIX.test(value) ? value : undefined
}
```

</details>

**依据 3 · 源码核查**：[dsh/index.js:355-389](https://github.com/liustack/modlens/blob/1eb7a85cc7c38980a0619301e2519062baa8d4b9/dsh/index.js#L355-L389)

先定位附件，再按关注点读取或复用，未知标识明确拒绝。

<details>
<summary>查看原文（35行）</summary>

```text
      }
      const focus = typeof args.prompt === 'string' ? args.prompt : ''
      const source = attachmentIdArg(args.path)
      if (source !== undefined) {
        // A pasted image named by the id in its evidence (#121). Checked
        // before the cache, so an id that becomes known later is not stuck
        // behind a cached refusal.
        const ref = lookupAttachmentRef(attachmentRefs, source)
        if (ref === undefined) {
          // The path is model text and goes back on the wire: only a strict
          // id is echoed, anything else gets the fixed sentence alone.
          const named = ATTACHMENT_ID.test(source) ? ` ${source}` : ''
          throw new Error(
            `${toolName}: the attachment-id${named} is not an image read in this session. Do not search the filesystem for it, ask the user to attach the image again or give its file path.`,
          )
        }
        // The id is the sha256 of the stored bytes, so it is the identity.
        const cacheKey = JSON.stringify([`attachment:${source}`, focus])
        const pending = cachedToolRead(toolReadCache, cacheKey, false, async () => {
          const stored = await readStoredImage(ctx.attachments, ref, undefined)
          return readImageBytes(stored.data, storedImageExt(stored, ref), focus, undefined)
        })
        return structuredClone(await abortableWait(pending, exec.signal))
      }
      const sourceKey = toolReadSourceKey(args.path)
      const cacheKey = JSON.stringify([sourceKey, focus])
      const pending = cachedToolRead(toolReadCache, cacheKey, sourceKey.startsWith('remote:'), async () => {
        const cliArgs = [CLI_PATH, '-i', args.path, '--timeout', String(CLI_TIMEOUT_MS)]
        if (args.prompt) {
          cliArgs.push('--prompt', args.prompt)
        }
        // The shared read has the CLI's own deadline but not one caller's
        // signal. A caller may stop waiting without cancelling every other
        // concurrent caller that joined the same image read.
        return parseCliResult(await run(process.execPath, cliArgs, undefined))
```

</details>

**依据 4 · 源码核查**：[dsh/index.js:1650-1675](https://github.com/liustack/modlens/blob/1eb7a85cc7c38980a0619301e2519062baa8d4b9/dsh/index.js#L1650-L1675)

由宿主附件读图后生成带可回查 ID 的冻结文本证据。

<details>
<summary>查看原文（26行）</summary>

```text
  let stage = 'store'
  try {
    const stored = await readStoredImage(ctx.attachments, block.attachment, signal)
    stage = 'media'
    const ext = storedImageExt(stored, block.attachment)
    stage = 'engine'
    const result = await readImageBytes(stored.data, ext, undefined, signal)
    // Only a well-formed id is echoed (see ATTACHMENT_ID).
    const id = stored.ref?.attachmentId
    const named = typeof id === 'string' && ATTACHMENT_ID.test(id)
    // Frozen: the same object rides every later step from the cache, and a
    // downstream listener mutating it would silently rewrite history.
    const evidence = Object.freeze({
      type: 'text',
      text: [
        '[Pasted image, read by the modlens vision bridge]',
        ...(named ? [`attachment-id: ${id}`] : []),
        renderEvidence(result),
      ].join('\n'),
    })
    // Tied only once the success block exists, so an engine answer that
    // fails to render can never leave a re-readable id behind.
    if (named) {
      NAMED_EVIDENCE.set(evidence, stored.ref)
    }
    return { ok: true, block: evidence }
```

</details>

#### 缺口

- 实际宿主对两条链的兼容及错配率未知
  **影响**：无法断言截图可在目标 profile 上稳定复用
  **进一步探讨**：用两张可区分的合成图分别核对原图、焦点及拒绝提示

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 模型后来可用时包装入口何时出现，原生视觉与未知能力如何处理？

**研究主题**：功能与机制、依赖、兼容与流程、工程质量与复用

#### 完整回答

插件从宿主枚举供应商及每路模型，已经包装的路由走刷新。新路由在等待 listModels 前先认领，枚举失败或无符合条件模型则释放认领并留下未解决标识，之后可以重探。注册前再核对组件是否仍处于可提交状态。目录拓扑以外，模型、设置、凭据记录与引用变化也可清除定时重试并驱动扫描。并发事件用串行 promise 合流，至多挂一轮后续扫描。宿主不提供相应事件时，只能依赖初始化与有界重试捕获延后变化。包装项是供应商目录的一种合成入口，仍依赖对应上游路由和独立视觉引擎。对于贴图接管，插件自己的包装项维持原生粘贴路径，任何对应模型能力未知或明确可接收图片时会否决接管。显示名称只能做保守匹配，多路同名或目录不可读可导致继续保留宿主原路径。

#### 证据与依据

**依据 1 · 源码核查**：[dsh/index.js:154-161](https://github.com/liustack/modlens/blob/1eb7a85cc7c38980a0619301e2519062baa8d4b9/dsh/index.js#L154-L161)

列出模型、设置及凭据等触发信号。

```text
// Host events after which a route may list different models.
const CATALOG_EVENTS = [
  'llm/adapters-updated',
  'llm/models-updated',
  'settings/document-updated',
  'credentials/record-updated',
  'credentials/reference-updated',
]
```

**依据 2 · 源码核查**：[dsh/index.js:1237-1278](https://github.com/liustack/modlens/blob/1eb7a85cc7c38980a0619301e2519062baa8d4b9/dsh/index.js#L1237-L1278)

刷新已有包装，并在未就绪和失败分支释放认领。

<details>
<summary>查看原文（42行）</summary>

```text
    for (const info of providers) {
      if (!active) return
      const id = idOf(info)
      if (!id || String(id).startsWith('modlens-')) continue
      if (discover && !discover.has(id)) continue
      const base = (typeof info === 'string' ? undefined : info.name) ?? id
      if (registrations.has(id)) {
        refreshWrapper(id, `${base} (modlens vision)`)
        continue
      }
      if (wrapped.has(id)) continue
      // Claim before the await: the probe may suspend, and the sweep a
      // registration triggers must not probe the same id concurrently.
      wrapped.add(id)
      let models = []
      try {
        models = await llm.listModels(id)
      } catch {
        if (!activationCanCommit()) return
        // Unreachable route today, or one still initializing; release the
        // claim so a retry or a later topology change probes it again.
        wrapped.delete(id)
        unresolved = true
        continue
      }
      // The promise can settle just before Cordis marks this fiber UNLOADING,
      // while the activation disposer is still one microtask away. Re-enter
      // the atomic lifecycle boundary before either continuing to refresh a
      // later registration or committing this provider's wrapper.
      if (!activationCanCommit()) return
      if (!models.some(shouldWrap)) {
        // No eligible models yet: release, the route may gain some later.
        wrapped.delete(id)
        unresolved = true
        continue
      }
      const providerId = id === 'deepseek-official' ? 'deepseek-modlens' : `modlens-${id}`
      if (!registerWrapper(id, providerId, `${base} (modlens vision)`)) {
        wrapped.delete(id)
        unresolved = true
      }
    }
```

</details>

**依据 3 · 源码核查**：[dsh/index.js:1288-1314](https://github.com/liustack/modlens/blob/1eb7a85cc7c38980a0619301e2519062baa8d4b9/dsh/index.js#L1288-L1314)

串行扫描并对后续触发合并。

<details>
<summary>查看原文（27行）</summary>

```text
  let queued = false
  const queuedSweep = () => {
    queued = false
    return sweepOnce()
  }
  const sweep = () => {
    if (queued) return sweeping
    queued = true
    sweeping = sweeping.then(queuedSweep, queuedSweep)
    return sweeping
  }
  const resweep = () => {
    clearTimeout(retryTimer)
    retryTimer = undefined
    retryStep = 0
    void sweep()
  }
  if (typeof ctx.on === 'function') {
    // A route's catalog can change without the topology moving: a pi-ai route
    // gains a model through settings, a route whose key was missing lists
    // nothing until the key is stored, an account route's listing refreshes.
    // None of that emits adapters-updated (#132), and llm-pi-ai announces
    // nothing of its own, so this follows the set dsh's own Models page
    // reloads its catalog on. The sweep only probes routes not wrapped yet.
    for (const event of CATALOG_EVENTS) ctx.on(event, resweep)
  }
  return deactivate
```

</details>

**依据 4 · 源码核查**：[dsh/index.js:530-549](https://github.com/liustack/modlens/blob/1eb7a85cc7c38980a0619301e2519062baa8d4b9/dsh/index.js#L530-L549)

无法确认仅文本输入时谨慎保留宿主粘贴按法。

<details>
<summary>查看原文（20行）</summary>

```text
      for (const candidate of [model?.name, model?.id]) {
        if (typeof candidate !== 'string' || candidate.length === 0) continue
        if (!lowered.includes(candidate.toLowerCase())) continue
        // The veto has no length floor: a vision model named "AI" appears in
        // the label just as legitimately as a long name does, and skipping
        // short names let a longer text-only name confirm the takeover alone.
        const modalities = model?.inputModalities
        if (!Array.isArray(modalities) || modalities.includes('image')) {
          return false
        }
        // Positive confirmation does have a floor: one- and two-character
        // text-only names match label prose far too easily to identify the
        // selected model.
        if (candidate.length >= 3) {
          matchedAny = true
        }
      }
    }
  }
  return matchedAny
```

</details>

#### 缺口

- 目标宿主事件和同名模型组合未运行
  **影响**：不能预测迟到模型何时出现及是否触发接管
  **进一步探讨**：对照目标 profile 的包装项、原生视觉项及凭据到达后的目录变化

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 开关或重载 Web 组件后，三条 HTTP 路由和监听器如何收尾，赞助图怎么加载？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑、贡献与相对优势

#### 完整回答

paste 入口与设置入口各自受配置控制，由 webServer 服务可用时建立的作用域装配。粘贴、配置和新增的赞助图路由都把注册回调交给作用域 effect，其返回值交由宿主作为注销函数。模型路由更新的粘贴判定缓存监听也绑到 webServer 作用域，拓扑改变会提升代数并清空缓存，防止注册失效后的旧监听积累和在途判断回写。测试中的假宿主明确实现 effect 接收注销，断言关停后三条路径消失、再启用时可再次注册、作用域结束时监听数量归零。真实宿主的注销契约和升级行为仍需现场核对。路由与浏览器判断之间另有一段在途窗口。浏览器一旦接管当前粘贴便先阻止原事件，再分别上传。若路由已撤回而返回 404，或浏览器请求被拒而返回 403，本次已被拦截的图片可能无法进入会话。代码标记路由不可用并清掉判定缓存，下一次粘贴才回原生路径，不能恢复当前事件。多图上传里其余已成功的路径仍可插入。设置页首次取图走宿主同源地址。服务从发行包懒读静态 JPEG，缓存 bytes，GET 返回图像且 HEAD 仅返回头，缺资源给 404。设置页标明赞助，用户主动点击才会跟随带活动参数的外部链接。公开图片不依赖设置数据，图片由宿主读取也不意味着视觉引擎本地运行。赞助权益属于作者宣传。

#### 证据与依据

**依据 1 · 源码核查**：[dsh/index.js:253-276](https://github.com/liustack/modlens/blob/1eb7a85cc7c38980a0619301e2519062baa8d4b9/dsh/index.js#L253-L276)

Web 服务作用域以及粘贴与设置的独立启用条件。

<details>
<summary>查看原文（24行）</summary>

```text
  if (typeof ctx.inject === 'function') {
    ctx.inject(['webServer'], (scope) => {
      if (config.pasteToPath !== false) {
        try {
          // scope carries webServer; the plugin's own ctx carries llm for the
          // takeover verdicts.
          registerPasteRoute(scope, ctx, ownProviders, config)
        } catch (error) {
          console.error(`[modlens] paste-to-path route skipped: ${error}`)
        }
      }
      // Same web server, a separate switch: turning paste-to-path off is a
      // statement about how images enter, not about whether the engine can
      // be configured. The card the browser half contributes talks to this
      // route rather than to a settings schema, because modlens config lives
      // in ~/.modlens/config.json and is shared with the CLI and every other
      // harness (issue #39).
      if (config.settingsCard !== false) {
        try {
          registerConfigRoute(scope)
        } catch (error) {
          console.error(`[modlens] settings card route skipped: ${error}`)
        }
      }
```

</details>

**依据 2 · 源码核查**：[dsh/index.js:577-586](https://github.com/liustack/modlens/blob/1eb7a85cc7c38980a0619301e2519062baa8d4b9/dsh/index.js#L577-L586)

清缓存监听绑定到同一 Web 作用域。

<details>
<summary>查看原文（10行）</summary>

```text
  let topologyEpoch = 0
  // On the webServer scope, not the plugin root: this runs again each time
  // webServer comes back, and a root listener would outlive every round (#136).
  ctx.on('llm/adapters-updated', () => {
    topologyEpoch += 1
    verdicts.clear()
  })
  const route = {
    name: 'modlens-paste',
    kind: 'exact',
```

</details>

**依据 3 · 源码核查**：[dsh/index.js:604-625](https://github.com/liustack/modlens/blob/1eb7a85cc7c38980a0619301e2519062baa8d4b9/dsh/index.js#L604-L625)

在途计算前后比较代数，有限重试后保守拒绝接管。

<details>
<summary>查看原文（22行）</summary>

```text
          } else {
            // Recompute while the topology moves under the computation: an
            // answer read from a pre-event registry snapshot must be neither
            // cached nor served. Bounded, and the give-up answer is the
            // conservative one.
            let attempts = 0
            for (;;) {
              const startedEpoch = topologyEpoch
              takeover = await pasteTakeoverVerdict(host, label, ownProviders)
              if (topologyEpoch === startedEpoch) {
                verdicts.delete(label)
                verdicts.set(label, { takeover, at: Date.now() })
                if (verdicts.size > PASTE_VERDICT_CAP) {
                  verdicts.delete(verdicts.keys().next().value)
                }
                break
              }
              attempts += 1
              if (attempts >= 3) {
                takeover = false
                break
              }
```

</details>

**依据 4 · 源码核查**：[dsh/index.js:683-687](https://github.com/liustack/modlens/blob/1eb7a85cc7c38980a0619301e2519062baa8d4b9/dsh/index.js#L683-L687)

粘贴路由的注册采用作用域 effect。

```text
      }
    },
  }
  ctx.effect(() => ctx.webServer.register(route), 'modlens: paste route')
}
```

**依据 5 · 源码核查**：[dsh/index.js:2617-2655](https://github.com/liustack/modlens/blob/1eb7a85cc7c38980a0619301e2519062baa8d4b9/dsh/index.js#L2617-L2655)

本地赞助图静态响应及设置路由接线。

<details>
<summary>查看原文（39行）</summary>

```text
// The sponsor banner the settings card shows. Served from here rather than
// inlined into client.js, which every dsh page loads whether or not the card
// ever opens. A public image, so no origin fence: it discloses nothing.
const SPONSOR_IMAGE = join(dirname(fileURLToPath(import.meta.url)), 'sponsor-modelgo.jpg')

function registerSponsorRoute(ctx) {
  let bytes = null
  const route = {
    name: 'modlens-sponsor',
    kind: 'exact',
    path: '/modlens/sponsor.jpg',
    handler: async (req, res) => {
      if (req.method !== 'GET' && req.method !== 'HEAD') {
        res.writeHead(405).end()
        return
      }
      try {
        bytes ??= readFileSync(SPONSOR_IMAGE)
      } catch {
        res.writeHead(404).end()
        return
      }
      res.writeHead(200, {
        'content-type': 'image/jpeg',
        'content-length': bytes.length,
        'cache-control': 'public, max-age=86400',
      })
      res.end(req.method === 'HEAD' ? undefined : bytes)
    },
  }
  ctx.effect(() => ctx.webServer.register(route), 'modlens: sponsor banner route')
}

function registerConfigRoute(ctx) {
  registerSponsorRoute(ctx)
  const route = {
    name: 'modlens-config',
    kind: 'exact',
    path: '/modlens/config',
```

</details>

**依据 6 · 源码核查**：[dsh/index.js:2708-2711](https://github.com/liustack/modlens/blob/1eb7a85cc7c38980a0619301e2519062baa8d4b9/dsh/index.js#L2708-L2711)

配置路由的注册采用同一 effect 机制。

```text
    },
  }
  ctx.effect(() => ctx.webServer.register(route), 'modlens: settings card route')
}
```

**依据 7 · 源码核查**：[dsh/client.js:187-216](https://github.com/liustack/modlens/blob/1eb7a85cc7c38980a0619301e2519062baa8d4b9/dsh/client.js#L187-L216)

先阻止原粘贴；403 或 404 后仅对后续粘贴停止接管，同时保留其他已成功上传路径。

<details>
<summary>查看原文（30行）</summary>

```text
      // Take the paste before the composer's intake starts an attachment (and
      // with it the host-side image admission a text-only model fails).
      event.preventDefault()
      event.stopImmediatePropagation()
      // Settle each upload on its own: the paste is already taken, so one
      // failed image must not take the ones that landed down with it (#111).
      Promise.allSettled(files.map(uploadOne)).then((outcomes) => {
        var paths = []
        outcomes.forEach((outcome) => {
          if (outcome.status === 'fulfilled') {
            if (outcome.value.path) paths.push(outcome.value.path)
            return
          }
          var error = outcome.reason
          // A 404 here means the route vanished AFTER a verdict confirmed it
          // (plugin disposed mid-session), and a 403 that it refuses this
          // page's origin: either way that race can cost this one paste —
          // preventDefault already ran — but never another. Stand down and
          // forget every verdict, so the next paste goes native immediately.
          if (error && (error.status === 404 || error.status === 403)) {
            routeAvailable = false
            verdicts = {}
          }
          console.error(`[modlens] paste-to-path failed: ${error?.message ? error.message : error}`)
        })
        var text = paths.join(' ')
        if (!text) return
        if (!insertText(target, `${text} `)) {
          console.error(`[modlens] paste-to-path: could not insert into the composer (${text})`)
        }
```

</details>

**依据 8 · 源码核查**：[dsh/client.js:347-360](https://github.com/liustack/modlens/blob/1eb7a85cc7c38980a0619301e2519062baa8d4b9/dsh/client.js#L347-L360)

明确赞助链接，图片是同源相对地址。

<details>
<summary>查看原文（14行）</summary>

```text
          t.sponsoredBy,
        ),
        h(
          'a',
          {
            href: SPONSOR_URL,
            target: '_blank',
            rel: 'noopener noreferrer sponsored',
            style: { display: 'block', lineHeight: 0 },
          },
          h('img', {
            src: '/modlens/sponsor.jpg',
            alt: `ModelGo · ${t.sponsorLine}`,
            style: { display: 'block', width: '100%', height: 'auto', aspectRatio: '4 / 1', borderRadius: '10px' },
```

</details>

**依据 9 · 源码核查**：[src/dshRouteLifecycle.test.ts:105-128](https://github.com/liustack/modlens/blob/1eb7a85cc7c38980a0619301e2519062baa8d4b9/src/dshRouteLifecycle.test.ts#L105-L128)

模拟环境检查注销、再次挂载与监听数，源文件存在但未运行。

<details>
<summary>查看原文（24行）</summary>

```text
    const PATHS = ['/modlens/paste', '/modlens/config', '/modlens/sponsor.jpg'];

    it('removes every route when the plugin is turned off', async () => {
        const server = webServer();
        const first = await enable(server);
        expect([...server.exact.keys()].sort()).toEqual([...PATHS].sort());
        first.disable();
        expect(server.exact.size).toBe(0);
    });

    it('registers again on the way back on, with no duplicate-route error', async () => {
        const server = webServer();
        (await enable(server)).disable();
        const second = await enable(server);
        expect(second.errors.filter((e) => String(e).includes('duplicate'))).toEqual([]);
        expect([...server.exact.keys()].sort()).toEqual([...PATHS].sort());
    });

    it('keeps the topology listener on the webServer scope, not the plugin root', async () => {
        const server = webServer();
        const run = await enable(server);
        expect(run.web.listeners.get('llm/adapters-updated')?.size).toBe(1);
        run.web.dispose();
        expect(run.web.listeners.get('llm/adapters-updated')?.size).toBe(0);
```

</details>

#### 缺口

- 真实 DSH 生命周期与图片分发未验收
  **影响**：无法确认当前宿主里关停及重载均会按源码预期执行
  **进一步探讨**：观察测试 profile 上每次关停的路径可达性、再次启用及设置页图片状态，并分别检查关停前已拦截的一次粘贴和关停后的下一次粘贴

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 对截图出站、结构准确、配置与成本有什么足够依据？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、效果与总成本

#### 完整回答

本地附件在 CLI 调用前以私有临时文件写入，完成后尝试删除。CLI 可以直接调用提供方实现，也可以启动外部 CLI。外部 CLI 只有在提供方启用隔离工作目录且调用者未指定工作目录时，才在一次性目录中运行，本地输入复制成单图，最终尝试清理。工作目录隔离仅缩小默认可见上下文，没有替代权限或出站控制。配置的实际引擎和备用顺序决定图像会去哪里，不能从 DSH 地址同源或 sponsor 图片在本地推断视觉服务归属。设置卡背后的配置读写与赞助图分属不同处理逻辑。每个提供方的输出会被统一结构检查，结构错误报错并可让其他候选尝试，OCR 文本及解释本身仍需视为不可信材料。首次要查明允许的数据去向、授权与预算，持续有调用费、复核及候选切换成本，失败还可能需要重新附图或人工回填。无固定端点、保留政策或计费记录时，不能量化这些负担。

#### 证据与依据

**依据 1 · 源码核查**：[dsh/index.js:1942-1956](https://github.com/liustack/modlens/blob/1eb7a85cc7c38980a0619301e2519062baa8d4b9/dsh/index.js#L1942-L1956)

转交 CLI 的附件会写进固定权限临时文件，并在结束尝试清理。

<details>
<summary>查看原文（15行）</summary>

```text
async function readImageBytes(data, ext, prompt, signal) {
  const { mkdtemp, rm, writeFile } = await import('node:fs/promises')
  const dir = await mkdtemp(join(tmpdir(), 'modlens-dsh-'))
  try {
    const file = join(dir, `paste${ext}`)
    await writeFile(file, Buffer.from(data), { mode: 0o600 })
    const cli = process.env.MODLENS_DSH_CLI || CLI_PATH
    const cliArgs = [cli, '-i', file, '--timeout', String(CLI_TIMEOUT_MS)]
    if (prompt) {
      cliArgs.push('--prompt', prompt)
    }
    return parseCliResult(await run(process.execPath, cliArgs, signal))
  } finally {
    await rm(dir, { recursive: true, force: true }).catch(() => {})
  }
```

</details>

**依据 2 · 源码核查**：[src/analyzer.ts:541-578](https://github.com/liustack/modlens/blob/1eb7a85cc7c38980a0619301e2519062baa8d4b9/src/analyzer.ts#L541-L578)

执行分流及临时工作目录启用条件。

<details>
<summary>查看原文（38行）</summary>

```text
    let parsed: ProviderParsedOutput;
    if (provider.execute) {
        parsed = await provider.execute(providerOptions);
    } else if (provider.buildInvocation && provider.parseOutput) {
        const buildInvocation = provider.buildInvocation;
        const parseOutput = provider.parseOutput;
        // Run the agent in a throwaway directory holding only this one image, so
        // an injection in the image cannot steer it into siblings of the
        // original file. A remote image has no local file to copy, but the agent
        // still must not run in the caller's directory, so it gets an empty
        // throwaway cwd instead. An explicit --workdir opts out.
        const isolation =
            !options.workdir && provider.isolateWorkdir
                ? resolvedInput.kind === 'local'
                    ? await isolateImage(resolvedInput.source)
                    : emptyWorkdir()
                : null;
        try {
            const invocation = buildInvocation({
                ...providerOptions,
                imageSource: isolation?.imageSource ?? providerOptions.imageSource,
                workdir: isolation?.workdir ?? providerOptions.workdir,
            });
            // The grace exists for engines with their own internal deadline (agy
            // gets --print-timeout). Engines without one must honour the caller's
            // number as given.
            const backstop = provider.hasInternalTimeout ? timeoutMs + KILL_GRACE_MS : timeoutMs;
            const commandResult = await runCommand(
                provider.name,
                invocation,
                backstop,
                provider.describeFailure,
            );
            parsed = parseOutput(commandResult.stdout);
        } finally {
            // Output goes over stdout, so nothing here needs to outlive the run.
            await isolation?.cleanup();
        }
```

</details>

**依据 3 · 源码核查**：[src/analyzer.ts:585-600](https://github.com/liustack/modlens/blob/1eb7a85cc7c38980a0619301e2519062baa8d4b9/src/analyzer.ts#L585-L600)

统一结构校验和出错条件，与内容正确率不同。

<details>
<summary>查看原文（16行）</summary>

```text
    // Server-side schema enforcement is uneven across providers, and even the
    // routes that have it can return a shell that only looks right. Verify the
    // shape here so a structurally broken result fails loudly for every
    // provider, and a failover peer gets its turn at a compliant answer.
    // A model with nothing to say for an optional field writes null there,
    // which means the same as leaving it out; dropping it before the check
    // keeps the read alive and keeps null out of what callers receive.
    parsed.result = normalizeVisionResult(parsed.result);
    const missing = missingSchemaFields(parsed.result);
    if (missing.length > 0) {
        throw new Error(
            `${provider.name} returned a result that does not match the vision schema (wrong or missing: ${missing.join(', ')}).`,
        );
    }

    return parsed;
```

</details>

**依据 4 · 源码核查**：[dsh/index.js:2650-2677](https://github.com/liustack/modlens/blob/1eb7a85cc7c38980a0619301e2519062baa8d4b9/dsh/index.js#L2650-L2677)

设置范围有独立处理与访问检查，和公开静态图路由分开。

<details>
<summary>查看原文（28行）</summary>

```text
function registerConfigRoute(ctx) {
  registerSponsorRoute(ctx)
  const route = {
    name: 'modlens-config',
    kind: 'exact',
    path: '/modlens/config',
    handler: async (req, res) => {
      const send = (status, body) => {
        res.writeHead(status, { 'content-type': 'application/json' })
        res.end(JSON.stringify(body))
      }
      if (!isTrustedRequest(req)) {
        send(403, { error: ROUTE_REFUSAL })
        return
      }
      if (req.method === 'GET') {
        try {
          const summary = engineSummary()
          const wantsDiscovery = new URL(req.url, 'http://localhost').searchParams.has('discover')
          if (wantsDiscovery) {
            // null when the probe failed: the card then falls back to the
            // plain grant list rather than showing nothing.
            summary.discovery = await discoverReuse()
          }
          send(200, summary)
        } catch (error) {
          send(409, { error: String(error?.message ?? error) })
        }
```

</details>

#### 缺口

- 无实际服务隐私、出站与费率记录
  **影响**：无法推断留存、每图金额或多路失败增量
  **进一步探讨**：在批准的引擎和非敏感样例上核对实际目的地、失败回退和账单

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 何种配置适合试用，如何检验截图复用与重载修复的价值？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

适合已经有文本模型路由、平时反复追问非敏感截图的用户，在可拆卸的 DSH Web 测试配置上试用。预先用同一批合成截图与已知答案做人工摘录和插件读图对照，记录关键字段完全正确率、原图错配、人工复核时间、外部延迟与每次调用费用，再对一张图用两种焦点及旧证据原样回填测试追问。更新还值得做开关循环，在每次禁用后确认粘贴、配置与赞助路径不再匹配，启用后跟踪设置恢复与文本模型粘贴接管。若恰在上传期间禁用导致粘贴无回执，先核对已成功的附件或路径，再主动重贴遗漏图片，不能指望原事件回放。生命周期失配应独立于 OCR 不准登记，免得把引擎故障当成插件挂载故障。推演是以图像身份固定复核路径，并用作用域注销使临时试用更容易退出，可能在不牺牲正确率的条件下减少重复寻找截图和重启，这需要对照实测。如果无法确认实际引擎、原图反复错配、字段误差越界或关停后仍有旧路由，应停止并回到人工摘录或已验证的原生视觉。已配好可靠原生视觉且无需结构追问的用户，通常不值得额外加一层。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:55-60](https://github.com/liustack/modlens/blob/1eb7a85cc7c38980a0619301e2519062baa8d4b9/package.json#L55-L60)

固定 Node 运行条件与直接依赖。

```text
    "engines": {
        "node": ">=22.19"
    },
    "dependencies": {
        "commander": "^13.1.0",
        "undici": "^8.10.0"
```

**依据 2 · 源码核查**：[dsh/index.js:355-377](https://github.com/liustack/modlens/blob/1eb7a85cc7c38980a0619301e2519062baa8d4b9/dsh/index.js#L355-L377)

重复读取可以追溯到附件与关注点。

<details>
<summary>查看原文（23行）</summary>

```text
      }
      const focus = typeof args.prompt === 'string' ? args.prompt : ''
      const source = attachmentIdArg(args.path)
      if (source !== undefined) {
        // A pasted image named by the id in its evidence (#121). Checked
        // before the cache, so an id that becomes known later is not stuck
        // behind a cached refusal.
        const ref = lookupAttachmentRef(attachmentRefs, source)
        if (ref === undefined) {
          // The path is model text and goes back on the wire: only a strict
          // id is echoed, anything else gets the fixed sentence alone.
          const named = ATTACHMENT_ID.test(source) ? ` ${source}` : ''
          throw new Error(
            `${toolName}: the attachment-id${named} is not an image read in this session. Do not search the filesystem for it, ask the user to attach the image again or give its file path.`,
          )
        }
        // The id is the sha256 of the stored bytes, so it is the identity.
        const cacheKey = JSON.stringify([`attachment:${source}`, focus])
        const pending = cachedToolRead(toolReadCache, cacheKey, false, async () => {
          const stored = await readStoredImage(ctx.attachments, ref, undefined)
          return readImageBytes(stored.data, storedImageExt(stored, ref), focus, undefined)
        })
        return structuredClone(await abortableWait(pending, exec.signal))
```

</details>

**依据 3 · 源码核查**：[src/dshRouteLifecycle.test.ts:105-128](https://github.com/liustack/modlens/blob/1eb7a85cc7c38980a0619301e2519062baa8d4b9/src/dshRouteLifecycle.test.ts#L105-L128)

提供关停、再次启用与事件注销的可观测验收项目。

<details>
<summary>查看原文（24行）</summary>

```text
    const PATHS = ['/modlens/paste', '/modlens/config', '/modlens/sponsor.jpg'];

    it('removes every route when the plugin is turned off', async () => {
        const server = webServer();
        const first = await enable(server);
        expect([...server.exact.keys()].sort()).toEqual([...PATHS].sort());
        first.disable();
        expect(server.exact.size).toBe(0);
    });

    it('registers again on the way back on, with no duplicate-route error', async () => {
        const server = webServer();
        (await enable(server)).disable();
        const second = await enable(server);
        expect(second.errors.filter((e) => String(e).includes('duplicate'))).toEqual([]);
        expect([...server.exact.keys()].sort()).toEqual([...PATHS].sort());
    });

    it('keeps the topology listener on the webServer scope, not the plugin root', async () => {
        const server = webServer();
        const run = await enable(server);
        expect(run.web.listeners.get('llm/adapters-updated')?.size).toBe(1);
        run.web.dispose();
        expect(run.web.listeners.get('llm/adapters-updated')?.size).toBe(0);
```

</details>

**依据 4 · 源码核查**：[dsh/client.js:193-216](https://github.com/liustack/modlens/blob/1eb7a85cc7c38980a0619301e2519062baa8d4b9/dsh/client.js#L193-L216)

可分别观察失败当前事件、下次恢复原生以及成功路径插入。

<details>
<summary>查看原文（24行）</summary>

```text
      Promise.allSettled(files.map(uploadOne)).then((outcomes) => {
        var paths = []
        outcomes.forEach((outcome) => {
          if (outcome.status === 'fulfilled') {
            if (outcome.value.path) paths.push(outcome.value.path)
            return
          }
          var error = outcome.reason
          // A 404 here means the route vanished AFTER a verdict confirmed it
          // (plugin disposed mid-session), and a 403 that it refuses this
          // page's origin: either way that race can cost this one paste —
          // preventDefault already ran — but never another. Stand down and
          // forget every verdict, so the next paste goes native immediately.
          if (error && (error.status === 404 || error.status === 403)) {
            routeAvailable = false
            verdicts = {}
          }
          console.error(`[modlens] paste-to-path failed: ${error?.message ? error.message : error}`)
        })
        var text = paths.join(' ')
        if (!text) return
        if (!insertText(target, `${text} `)) {
          console.error(`[modlens] paste-to-path: could not insert into the composer (${text})`)
        }
```

</details>

#### 缺口

- 没有同图对照测量、宿主验收或独立反馈
  **影响**：只支持范围明确的试用判断，无法证明更快或足以持续采用
  **进一步探讨**：用同版插件、同批图片和同一预算完成复核与关停对照

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
