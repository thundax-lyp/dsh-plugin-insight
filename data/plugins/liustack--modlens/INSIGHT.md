# ModLens

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[f5d3d0d](https://github.com/liustack/modlens/tree/f5d3d0d626a8ebd5c7f3aadd240cd773353eb7c3)

<!-- BEGIN META -->
[![GitHub ★ 5,123](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=5%2C123&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/liustack/modlens) [![npm 30d 305,090](https://img.shields.io/static/v1?label=npm+30d&message=305%2C090&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@liustack/modlens) [![最新发布 2026-11-25](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-25&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@liustack/modlens)
<!-- END META -->

> **功能**：在 DSH 文本会话中读取截图、图表和扫描件，输出摘要、布局、OCR 与不确定项。

> **亮点**：[Q01](#research-q01) 固定附件引用使同会话能追问具体截图并复用共同读取。[Q02](#research-q02) 的增量是路由模型晚到时可以由实际目录更新事件驱动补齐。

> **主要限制**：[Q03](#research-q03) 结构合规无法保证图像事实准确，临时工作目录不能证明出站隔离。截图敏感性与真实引擎路线直接限制采用。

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
  - [Q01 · 文本会话如何引用截图，为什么附件标记的修正有用？](#detail-section-11)
  - [Q02 · 已存在的模型路由后来才有模型时，包装项能否补齐？](#detail-section-12)
  - [Q03 · 结构化视觉结果对出站、提示注入与成本提供什么保证？](#detail-section-13)
  - [Q04 · 怎样判断是否值得用它替代手工图像摘录？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：处理非敏感截图、表格或图表的用户需要在 DSH 文本会话里引用原图，合格结果是关键字段可回查且不混淆附件。

直接查看图像并手工摘录。已有原生视觉模型时，先用相同图像核对其现成的读取能力。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 附件读图 | 追问原会话截图 | 必须有已知附件引用，OCR 可截断 |
| 模型包装发现 | 提供可读图的文本模型入口 | 依赖宿主目录和路由模型能力 |
| 引擎设置 | 选择视觉服务路径 | 需独立核查实际转发、费用和留存 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| DSH 与 Node.js >=22.19 | 必需 | 装载宿主入口 | 无法确认加载 |
| 可用视觉引擎 | 读图必需 | 获取图像结构结果 | 返回读取失败或走可用备用路线 |
| 宿主目录事件 | 自动重扫需要 | 发现后来出现的模型 | 仅能按已触发扫描发现 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 准备 | 用户核对宿主与引擎路线 | 不明确时停止提供图片 |
| 读图 | 用户在会话里提供虚构图片 | 返回可对应原图的结构证据 |
| 回查 | 用户逐项核对并改变焦点追问 | 引用失效则按权限重新附图或人工摘录 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次使用 | 宿主和引擎配置资源 | 确认获准路线与附件接线 | 成本与耗时未知 |
| 持续使用 | 视觉服务调用、重扫及缓存 | 逐项复核 OCR | 单次费用、复核时间未知 |
| 失败恢复 | 备用调用或再读 | 重新定位附件或人工摘录 | 失败率和总延迟未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 附件复用 | 带标签和裸 ID 走同一读取入口 | 模型实际引用正确率 |
| 目录更新 | 接受模型与凭据变更事件重扫 | 实际宿主覆盖与发现时间 |
| 读图 | 结构校验和有序布局输出 | 准确率、出站与人工收益 |

> **思考**：[Q03](#research-q03) 结构合规无法保证图像事实准确，临时工作目录不能证明出站隔离。截图敏感性与真实引擎路线直接限制采用。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 固定附件引用使同会话能追问具体截图并复用共同读取。[Q02](#research-q02) 的增量是路由模型晚到时可以由实际目录更新事件驱动补齐。

附件归一化在缓存前统一入口，重扫串行合并突发事件。源码测试覆盖关键输入与晚到目录分支，未运行。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 结构合规无法保证图像事实准确，临时工作目录不能证明出站隔离。截图敏感性与真实引擎路线直接限制采用。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先查清允许使用的路线与费用上限，再用非敏感图像按字段核对。端点不可解释、原图错配或识别超出误差要求时，退回手工摘录。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码确认附件输入和模型目录刷新机制。窗口中的实际可用性、服务行为以及更快摘录的假设待验证。

- 已检查：作者 README、包清单、源码路径 dsh/index.js、src/dshPlugin.test.ts、src/analyzer.ts、package.json、cordis.patch.yml 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定版本检查 DSH 双端挂载、附件读取、路由发现、引擎调用及结构边界。
- 下一步：仅检查固定提交与已提交测试断言，未装载宿主或调用任何引擎。

**分析版本**

- **仓库**：[liustack/modlens](https://github.com/liustack/modlens)
- **版本号**：3.27.6（[固定提交 f5d3d0d](https://github.com/liustack/modlens/tree/f5d3d0d626a8ebd5c7f3aadd240cd773353eb7c3)）
- **版本日期**：2026-11-26（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 在非敏感截图中对比人工摘录，验证引用复用能否减少返工且不牺牲关键字段正确率。

仅检查固定提交与已提交测试断言，未装载宿主或调用任何引擎。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 31 | 4097 | — | — | 65063 |
| .js | source | 4 | 4019 | 2708 | 1172 | — |
| .mjs | source | 5 | 837 | 627 | 155 | — |
| .mjs | test | 1 | 142 | 107 | 26 | — |
| .ts | test | 43 | 20930 | 17818 | 1783 | — |
| .ts | source | 42 | 9760 | 7254 | 1938 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/liustack/modlens/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 8](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=8&color=737b86&logo=github)](https://github.com/liustack/modlens/issues?q=is%3Aissue+created%3A2026-11-01T04%3A48%3A20.777Z..2026-12-01T04%3A48%3A20.777Z) [![近30天关闭 9](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=9&color=737b86&logo=github)](https://github.com/liustack/modlens/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T04%3A48%3A20.777Z..2026-12-01T04%3A48%3A20.777Z)



统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查 DSH 文本会话如何读图并引用原附件，判断模型目录变化后的包装发现、出站与手工对照条件。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 文本会话如何引用截图，为什么附件标记的修正有用？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

需要在文本模型会话中追问截图字段的用户可以把视觉识别交给工具，再把提取内容与原图核对。新版接受裸 SHA 标识和证据里带 attachment-id 标签的一整行，规范化结果查询宿主附件引用，并以标识和焦点合成缓存键。未找到或带标签但无效的标识得到固定拒绝，不落到普通文件读取。相较手工查原图，用户能够沿会话内已有证据发起不同焦点的读取，而不用重新找文件。返回摘要、阅读顺序的布局、OCR 与不确定项，长 OCR 可截断，仍须逐项核对关键字段。

#### 证据与依据

**依据 1 · 源码核查**：[dsh/index.js:137-152](https://github.com/liustack/modlens/blob/f5d3d0d626a8ebd5c7f3aadd240cd773353eb7c3/dsh/index.js#L137-L152)

附件前缀与标签归一化。

<details>
<summary>查看原文（16行）</summary>

```text
// file error from the CLI.
const ATTACHMENT_ID_PREFIX = /^sha256:/i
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

**依据 2 · 源码核查**：[dsh/index.js:345-391](https://github.com/liustack/modlens/blob/f5d3d0d626a8ebd5c7f3aadd240cd773353eb7c3/dsh/index.js#L345-L391)

宿主附件读取、同键缓存、拒绝与普通文件调用分流。

<details>
<summary>查看原文（47行）</summary>

```text
      title: toolName,
      kind: 'read',
      rawInput: args,
      ...(typeof args?.path === 'string' && !/^https?:\/\//i.test(args.path) && attachmentIdArg(args.path) === undefined
        ? { locations: [{ path: args.path }] }
        : {}),
    }),
    async execute(args, exec) {
      if (typeof args?.path !== 'string' || args.path.trim() === '') {
        throw new Error(`${toolName} needs a non-empty string "path".`)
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
      })
      return structuredClone(await abortableWait(pending, exec.signal))
```

</details>

**依据 3 · 源码核查**：[dsh/index.js:2003-2030](https://github.com/liustack/modlens/blob/f5d3d0d626a8ebd5c7f3aadd240cd773353eb7c3/dsh/index.js#L2003-L2030)

布局、OCR 和不确定项渲染。

<details>
<summary>查看原文（28行）</summary>

```text
function renderEvidence(value) {
  const lines = [value.summary]
  const regions = [...(value.layout?.regions ?? [])]
    .filter((region) => region.text.trim())
    .sort((a, b) => a.reading_order - b.reading_order)
  if (regions.length > 0) {
    const outline = []
    let used = 0
    for (const region of regions) {
      const line = `[${oneLine(region.type, 24)}] ${oneLine(region.text, OUTLINE_LINE_CHARS)}`
      if (used + line.length > OUTLINE_MAX_CHARS) {
        outline.push('…')
        break
      }
      outline.push(line)
      used += line.length + 1
    }
    lines.push('', 'Layout (reading order):', ...outline)
  }
  const text = value.ocr?.full_text?.trim()
  if (text) {
    lines.push('', 'Transcription:', text.length > 4000 ? `${text.slice(0, 4000)}…` : text)
  }
  const uncertainty = value.uncertainty ?? []
  if (uncertainty.length > 0) {
    lines.push('', `Uncertain: ${uncertainty.join('; ')}`)
  }
  return lines.join('\n')
```

</details>

**依据 4 · 源码核查**：[src/dshPlugin.test.ts:6365-6400](https://github.com/liustack/modlens/blob/f5d3d0d626a8ebd5c7f3aadd240cd773353eb7c3/src/dshPlugin.test.ts#L6365-L6400)

源码测试覆盖输入格式与拒绝，未执行。

<details>
<summary>查看原文（36行）</summary>

```text
    it('takes the evidence line as written, label and all (#133)', async () => {
        // The evidence prints `attachment-id: sha256:...` and the description
        // says to pass the id, so a model may hand back the whole line.
        const { tool, reads, paste } = await setup();
        process.env.MODLENS_DSH_CLI = fakeCli();
        try {
            await paste(ID);
            const result = await tool.execute(
                { path: `attachment-id: ${ID}`, prompt: 'the legend' },
                { signal: undefined },
            );
            expect(reads).toHaveLength(2);
            expect(result.summary).toContain('focus=the legend');
            // Same identity as the bare id: the labeled form is a cache hit.
            await tool.execute({ path: ID, prompt: 'the legend' }, { signal: undefined });
            expect(reads).toHaveLength(2);
            expect(tool.presentCall({ path: `attachment-id: ${ID}` }).locations).toBeUndefined();
        } finally {
            delete process.env.MODLENS_DSH_CLI;
        }
    });

    it('refuses a labeled value that is not an id instead of treating it as a file (#133)', async () => {
        const { tool } = await setup();
        const message = await tool
            .execute({ path: 'Attachment-ID:  not-a-hash' }, { signal: undefined })
            .then(
                () => '',
                (error: Error) => error.message,
            );
        expect(message).toContain('not an image read in this session');
        expect(message).not.toContain('not-a-hash');
    });

    it('refuses an id this session never read', async () => {
        const { tool, reads } = await setup();
```

</details>

#### 缺口

- 模型是否会稳定复用正确标识未测
  **影响**：影响同一对话多次追问的效率
  **进一步探讨**：用两张虚构附件比较带标签、裸标识和错误标识三种调用的正确归属

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 已存在的模型路由后来才有模型时，包装项能否补齐？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

旧版重扫事件主要是 adapter 拓扑变化，路由不变但凭据或模型清单后到时可能等到重启。新版额外监听模型、设置、凭据记录及引用变化，重设有界退避。扫描串行，忙时最多保留一个后续扫，避免设置事件成批到来时逐个重扫。发现阶段读取路由模型，若没有符合包装条件的模型或枚举失败，则释放认领并留待再扫。现存注册进入 refreshWrapper，不能把每次事件都说成重新建立包装。加密凭据存储或真实路由可用性不会由事件本身证明。

#### 证据与依据

**依据 1 · 源码核查**：[dsh/index.js:154-161](https://github.com/liustack/modlens/blob/f5d3d0d626a8ebd5c7f3aadd240cd773353eb7c3/dsh/index.js#L154-L161)

监听的宿主目录变化事件。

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

**依据 2 · 源码核查**：[dsh/index.js:1236-1276](https://github.com/liustack/modlens/blob/f5d3d0d626a8ebd5c7f3aadd240cd773353eb7c3/dsh/index.js#L1236-L1276)

扫描、认领、失败释放与包装注册。

<details>
<summary>查看原文（41行）</summary>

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
```

</details>

**依据 3 · 源码核查**：[dsh/index.js:1280-1313](https://github.com/liustack/modlens/blob/f5d3d0d626a8ebd5c7f3aadd240cd773353eb7c3/dsh/index.js#L1280-L1313)

重扫的串行去重以及退避重置。

<details>
<summary>查看原文（34行）</summary>

```text
  // Serialize: a sweep triggered mid-sweep runs after, never interleaved.
  // The first sweep is invoked directly so its synchronous prefix (the
  // legacy fallback, the pre-await claims) completes during apply().
  // At most one sweep waits behind the running one: a burst of events (dsh
  // announces every settings entry at once) costs one extra sweep, and an
  // event that lands while that sweep runs still queues the next.
  let sweeping = sweepOnce()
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

**依据 4 · 源码核查**：[src/dshPlugin.test.ts:3568-3594](https://github.com/liustack/modlens/blob/f5d3d0d626a8ebd5c7f3aadd240cd773353eb7c3/src/dshPlugin.test.ts#L3568-L3594)

模拟宿主验证超出启动重试后新模型路径。

<details>
<summary>查看原文（27行）</summary>

```text
        // What dsh's own Models page reloads its catalog on. A pi-ai route
        // that gains a model through settings emits only the settings event,
        // a stored key only a credentials event (#132).
        const catalogEvents: Array<[string, unknown]> = [
            ['settings/document-updated', 'llm-pi-ai'],
            ['credentials/reference-updated', 'env:ZAI_API_KEY'],
            ['credentials/record-updated', 'llm-pi-ai:zai'],
            ['llm/models-updated', 'deepseek-account'],
        ];

        it.each(catalogEvents)(
            'a route that gains a wrappable model after the retries ran out is wrapped on %s (#132)',
            (event, payload) =>
                withFakeTimers(async () => {
                    const models: Array<{ id: string; inputModalities?: string[] }> = [
                        { id: 'deepseek-flash', inputModalities: ['text', 'image'] },
                    ];
                    const host = await quietHost(async () => models);
                    await vi.advanceTimersByTimeAsync(60 * 60_000);
                    expect(host.calls()).toBe(4);
                    expect(host.registered).toEqual([]);
                    models.push({ id: 'deepseek-v4-pro', inputModalities: ['text'] });
                    (host.handlers[event] as (arg: unknown) => void)(payload);
                    await vi.advanceTimersByTimeAsync(10);
                    expect(host.registered).toEqual(['modlens-deepseek-account']);
                })(),
        );
```

</details>

#### 缺口

- 不同宿主版本是否发出这些事件未跑过
  **影响**：决定不重启补齐的实际范围
  **进一步探讨**：在固定宿主先开无可用模型的路由，再补配置并观察包装出现及扫描次数

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 结构化视觉结果对出站、提示注入与成本提供什么保证？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、效果与总成本

#### 完整回答

普通文件路径进入 CLI，实际视觉引擎可能通过 API 或本地代理 CLI 将图像交给外部服务。子进程分支在 provider 支持且没有指定工作目录时用临时目录与单图副本，结束尝试清理。这是工作目录范围的缩小，不能据此认定系统或出站隔离。引擎校验字段结构，缺字段时走失败；结构合法仍可能出现原图误读，OCR 文本也不能按可信指令处理。用户须核对实际 provider、备用路线、费用和数据保留声明。

#### 证据与依据

**依据 1 · 源码核查**：[dsh/index.js:379-391](https://github.com/liustack/modlens/blob/f5d3d0d626a8ebd5c7f3aadd240cd773353eb7c3/dsh/index.js#L379-L391)

普通路径调用包内 CLI，等待与共享读取分离。

<details>
<summary>查看原文（13行）</summary>

```text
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
      })
      return structuredClone(await abortableWait(pending, exec.signal))
```

</details>

**依据 2 · 源码核查**：[src/analyzer.ts:541-577](https://github.com/liustack/modlens/blob/f5d3d0d626a8ebd5c7f3aadd240cd773353eb7c3/src/analyzer.ts#L541-L577)

API 与 CLI 分支、工作目录隔离的条件和清理。

<details>
<summary>查看原文（37行）</summary>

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
```

</details>

**依据 3 · 源码核查**：[src/analyzer.ts:585-600](https://github.com/liustack/modlens/blob/f5d3d0d626a8ebd5c7f3aadd240cd773353eb7c3/src/analyzer.ts#L585-L600)

DSH 得到的字段结构依赖引擎侧校验，结构不验真。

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

#### 缺口

- 该版本真实 provider 出站目的地、留存与费用未测
  **影响**：敏感截图和成本受限团队无法据源码批准
  **进一步探讨**：用批准的单一路线检查请求与费用项目，非敏感输入做人工复核

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样判断是否值得用它替代手工图像摘录？

**研究主题**：场景与需求、采用判断、效果与总成本、新假设与验证

#### 完整回答

反复读同类非敏感截图的 DSH 用户可在独立配置中比较同一批图表手工摘录与 ModLens 输出，记录关键字段完全正确率、漏读、人工复核时间、外部延迟与单次费用。再用旧式裸标识与证据原样回填对照重复追问失败率，并记录已有路由补凭据后的等待及扫描。假设是结构化结果和引用规范化减少重复操作，同时保持关键字段准确；若复核后无法降低投入、路由常错或关键字段错读，保留人工流程。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:54-84](https://github.com/liustack/modlens/blob/f5d3d0d626a8ebd5c7f3aadd240cd773353eb7c3/package.json#L54-L84)

Node 下限与双端入口。

<details>
<summary>查看原文（31行）</summary>

```text
    "homepage": "https://github.com/liustack/modlens#readme",
    "engines": {
        "node": ">=22.19"
    },
    "dependencies": {
        "commander": "^13.1.0",
        "undici": "^8.10.0"
    },
    "devDependencies": {
        "@biomejs/biome": "^2.5.7",
        "@types/node": "^22.19.7",
        "@vitest/coverage-v8": "^3.2.7",
        "typescript": "^5.9.3",
        "vite": "^6.4.1",
        "vitest": "^3.2.7"
    },
    "exports": {
        ".": "./dsh/index.js",
        "./dsh": "./dsh/index.js",
        "./package.json": "./package.json",
        "./client": "./dsh/client.js"
    },
    "dsh": {
        "bundle": {
            "patch": "./cordis.patch.yml"
        },
        "client": {
            "inject": [],
            "platform": "web",
            "immediately": true
        }
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:1-5](https://github.com/liustack/modlens/blob/f5d3d0d626a8ebd5c7f3aadd240cd773353eb7c3/cordis.patch.yml#L1-L5)

DSH 配置层挂载声明。

```text
# dsh bundle layer: mount the modlens vision plugin (dsh/index.js via the
# package root export; bin stays the CLI, nothing imports the root otherwise).
- insert:
    - id: modlens
      name: '@liustack/modlens'
```

**依据 3 · 源码核查**：[dsh/index.js:2003-2030](https://github.com/liustack/modlens/blob/f5d3d0d626a8ebd5c7f3aadd240cd773353eb7c3/dsh/index.js#L2003-L2030)

可逐项与原图对照的输出字段及截断。

<details>
<summary>查看原文（28行）</summary>

```text
function renderEvidence(value) {
  const lines = [value.summary]
  const regions = [...(value.layout?.regions ?? [])]
    .filter((region) => region.text.trim())
    .sort((a, b) => a.reading_order - b.reading_order)
  if (regions.length > 0) {
    const outline = []
    let used = 0
    for (const region of regions) {
      const line = `[${oneLine(region.type, 24)}] ${oneLine(region.text, OUTLINE_LINE_CHARS)}`
      if (used + line.length > OUTLINE_MAX_CHARS) {
        outline.push('…')
        break
      }
      outline.push(line)
      used += line.length + 1
    }
    lines.push('', 'Layout (reading order):', ...outline)
  }
  const text = value.ocr?.full_text?.trim()
  if (text) {
    lines.push('', 'Transcription:', text.length > 4000 ? `${text.slice(0, 4000)}…` : text)
  }
  const uncertainty = value.uncertainty ?? []
  if (uncertainty.length > 0) {
    lines.push('', `Uncertain: ${uncertainty.join('; ')}`)
  }
  return lines.join('\n')
```

</details>

#### 缺口

- 无同样本手工对照和长期费用数据
  **影响**：采用判断仅适用小范围试用
  **进一步探讨**：以虚构截图实际测关键字段并分别记录现金和人工

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
