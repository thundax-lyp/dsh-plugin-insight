# AIGC Canvas

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[09b1f90](https://github.com/HuanLinOTO/dsh-plugin-aigc-canvas/tree/09b1f900dd2540e1ec9dff7ec46e0d106bcd083e)

<!-- BEGIN META -->
[![GitHub ★ 19](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=19&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/HuanLinOTO/dsh-plugin-aigc-canvas) [![npm 30d 954](https://img.shields.io/static/v1?label=npm+30d&message=954&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@huanlin/dsh-plugin-aigc-canvas) [![最新发布 2026-10-18](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-18&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@huanlin/dsh-plugin-aigc-canvas)
<!-- END META -->

> **功能**：DSH Host 通过模型工具得到媒体文件，再把文件和参考节点编排为独立会话的画布。

> **亮点**：当前源码的代表路径先返回供应方响应并保存在会话，再由独立的放置工具读文件、定位现有参考并保存节点，边另外登记。[Q01](#research-q01)

> **主要限制**：README 后段称仅 stub，但当前实现另有对已配置供应方的真实调用。[Q02](#research-q02)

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
  - [Q01 · 从得到图片到看到参考关系，实际分几步？](#detail-section-11)
  - [Q02 · stub 与真实数据的边界在哪里？](#detail-section-12)
  - [Q03 · 哪些情况下画布比文件夹加笔记省时？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：反复使用素材进行设计小样的人员，需要隔离临时文件、提示和多个版本以便交接。

手工给媒体命名并用本地文件夹或设计文件记提示与引用。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 模型工具 | 管理已授权媒体与引用 | 有独立请求和放置条件 |
| Host 路由 | 会话画布更新 | 兼容宿主 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| 目标版本 DSH 与插件入口 | 是 | DSH Host 通过模型工具得到媒体文件，再把文件和参考节点编排为独立会话的画布。 | 用原路径 |
| 隔离测试资料 | 验证需要 | 约束观察与变更范围 | 保持观察结论为待证 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 确定基准 | 手工给媒体命名并用本地文件夹或设计文件记提示与引用。 | 确认原状态 |
| 检查代表路径 | 有重复素材小样的人员可先用内置替身核一张图。 | 放置和边是后续调用。 |
| 对照和恢复 | 以两份合成小样分别走文件夹和画布对照。 | 不能推断专业内容生产或费用收益。 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 兼容 DSH 和合成媒体 | 准备替身 | 耗时未知 |
| 持续 | 会话文件和引用 | 核素材与权限 | 成本未知 |
| 恢复 | 本地列表和记录 | 复查已保存媒体 | 恢复时间未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 现有能力 | 当前源码的代表路径先返回供应方响应并保存在会话，再由独立的放置工具读文件、定位现有参考并保存节点，边另外登记。 | 不能推断专业内容生产或费用收益。 |
| 假设目标 | 未验证假设：相邻图示和引用可减少版本寻回。 | 没有操作次数、文件生成耗时和恢复时间记录。 |

> **思考**：README 后段称仅 stub，但当前实现另有对已配置供应方的真实调用。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：当前源码的代表路径先返回供应方响应并保存在会话，再由独立的放置工具读文件、定位现有参考并保存节点，边另外登记。[Q01](#research-q01)

内置替身分支。 README 后段称仅 stub，但当前实现另有对已配置供应方的真实调用。

<a id="detail-section-5"></a>

### 1.4 主要限制

README 后段称仅 stub，但当前实现另有对已配置供应方的真实调用。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

有重复素材小样的人员可先用内置替身核一张图。相比文件夹单独记条件，画布可以保存明确的参考节点。若路径或关系无法核对，回原文件夹与笔记。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已确认固定源码中的接线、处理条件和范围，实际运行及采用效果未验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、src/index.ts、src/client/index.tsx、src/tools.ts、src/provider-http.ts、src/canvas-registry.ts、README.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码，仅分析内置替身场景；无账户、出站、生成请求或媒体操作。
- 下一步：以两份合成小样分别走文件夹和画布对照。

**分析版本**

- **仓库**：[HuanLinOTO/dsh-plugin-aigc-canvas](https://github.com/HuanLinOTO/dsh-plugin-aigc-canvas)
- **版本号**：0.2.2（[固定提交 09b1f90](https://github.com/HuanLinOTO/dsh-plugin-aigc-canvas/tree/09b1f900dd2540e1ec9dff7ec46e0d106bcd083e)）
- **版本日期**：2026-10-16（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

未验证假设：相邻图示和引用可减少版本寻回。[Q03](#research-q03)

以两份合成小样分别走文件夹和画布对照。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 14 | 3893 | — | — | 29203 |
| .js | source | 2 | 6503 | 5826 | 829 | — |
| .ts | source | 20 | 6153 | 4922 | 1011 | — |
| .tsx | source | 4 | 1660 | 1259 | 322 | — |
| .ts | test | 7 | 1875 | 1577 | 154 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/HuanLinOTO/dsh-plugin-aigc-canvas/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/HuanLinOTO/dsh-plugin-aigc-canvas/issues?q=is%3Aissue+created%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/HuanLinOTO/dsh-plugin-aigc-canvas/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：制作多轮素材的用户能否区分供应方输出与已放入画布的节点，并检查它的参考来源？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 从得到图片到看到参考关系，实际分几步？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

当前源码的代表路径先返回供应方响应并保存在会话，再由独立的放置工具读文件、定位现有参考并保存节点，边另外登记。并非注册五种固定生成命令后自动有画布。合格条件是用 stub 合成图，在同一会话能看到它及经选择的参考边，重开后确认两者。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:7-13](https://github.com/HuanLinOTO/dsh-plugin-aigc-canvas/blob/09b1f900dd2540e1ec9dff7ec46e0d106bcd083e/cordis.patch.yml#L7-L13)

挂载 AIGC 包；默认配有 stub。

```text
- insert:
    - id: dsh-aigc-canvas
      name: '@huanlin/dsh-plugin-aigc-canvas'
      config:
        providers:
          - id: stub
            name: ''
```

**依据 2 · 源码核查**：[src/index.ts:342-369](https://github.com/HuanLinOTO/dsh-plugin-aigc-canvas/blob/09b1f900dd2540e1ec9dff7ec46e0d106bcd083e/src/index.ts#L342-L369)

Host 登记画布推送和模型工具。

<details>
<summary>查看原文（28行）</summary>

```text
  ctx.effect(() => ctx.webServer.registerUpgrade({
    path: '/aigc-canvas/ws/canvas',
    handler: (req, socket, head) => {
      if (!fence(req)) {
        socket.destroy()
        return
      }
      wss.handleUpgrade(req, socket, head, (ws) => {
        void attachCanvasPush(canvas, ws, req)
      })
    },
  }), 'dsh-aigc-canvas: canvas push WebSocket')

  // ── Register the seven model-facing tools ───────────────────────────────
  ctx.effect(() => registerTools(
    ctx,
    getProvider,
    (id, instructions) => store.setInstructions(id, instructions),
    listProviders,
    canvas,
    (sessionId) => sessionCwdOf(ctx, sessionId),
    () => resolved.requestTimeoutMs,
    () => resolved.mediaSizeLimit,
  ))

  ctx.effect(() => () => {
    wss.close()
  }, 'dsh-aigc-canvas: teardown')
```

</details>

**依据 3 · 源码核查**：[src/client/index.tsx:133-145](https://github.com/HuanLinOTO/dsh-plugin-aigc-canvas/blob/09b1f900dd2540e1ec9dff7ec46e0d106bcd083e/src/client/index.tsx#L133-L145)

实际配置页插槽。

<details>
<summary>查看原文（13行）</summary>

```text
  ctx.effect(
    () => ctx.configForms.whileServed([ENTRY_ID], () =>
      ctx.slots.inject('plugins.row.config', function* () {
        yield ctx.slots.register({
          name: 'plugins.row.config',
          key: ROW_CONFIG_KEY,
          locale: NS,
          inject: settingsInjected,
        }, SettingsPage)
      }),
    ),
    'dsh-aigc-canvas: plugin row config page',
  )
```

</details>

**依据 4 · 源码核查**：[src/tools.ts:595-609](https://github.com/HuanLinOTO/dsh-plugin-aigc-canvas/blob/09b1f900dd2540e1ec9dff7ec46e0d106bcd083e/src/tools.ts#L595-L609)

请求结果独立保存并返回路径。

<details>
<summary>查看原文（15行）</summary>

```text
        default: {
          // Binary (image / video / audio / other): persist and return the path.
          const ext = extensionForBinaryKind(result.kind, result.contentType)
          if (result.size > getMediaLimit()) {
            throw new AigcError('backend-error', `provider response too large to save (${result.size} bytes > ${getMediaLimit()} limit)`, 413)
          }
          const filePath = await saveResponseToSession(result.bytes, ext, sessionId, cwd)
          return {
            ok: true,
            status: result.status,
            kind: result.kind,
            content_type: result.contentType,
            file_path: filePath,
            file_size: result.size,
          }
```

</details>

**依据 5 · 源码核查**：[src/tools.ts:745-774](https://github.com/HuanLinOTO/dsh-plugin-aigc-canvas/blob/09b1f900dd2540e1ec9dff7ec46e0d106bcd083e/src/tools.ts#L745-L774)

放置和边是后续调用。

<details>
<summary>查看原文（30行）</summary>

```text
      let refUuids: string[] | undefined
      if (args.references !== undefined && args.references.length > 0) {
        refUuids = []
        for (const refPath of args.references) {
          const refEl = canvas.getElementByPath(sessionId, refPath)
          refUuids.push(refEl.uuid)
        }
      }
      const el = await canvas.placeFile(sessionId, {
        kind,
        filePath: args.file_path,
        title: args.title ?? args.file_path.split(/[\\/]/).pop() ?? args.file_path,
        producedBy: 'aigc_canvas_place',
        x: args.x,
        y: args.y,
        description,
        ...(args.prompt !== undefined ? { promptText: args.prompt } : {}),
        ...(meta !== undefined ? { meta } : {}),
        ...(refUuids !== undefined ? { referenceUuids: refUuids } : {}),
      }, cwd)
      let linked = 0
      if (refUuids !== undefined && refUuids.length > 0) {
        // Filter out self-references (can't happen after placeFile, but
        // be safe) and wire edges from each reference to the new element.
        const filtered = refUuids.filter(u => u !== el.uuid)
        if (filtered.length > 0) {
          await canvas.wireEdges(sessionId, filtered, el.uuid)
          linked = filtered.length
        }
      }
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · stub 与真实数据的边界在哪里？

**研究主题**：缺陷与关键质疑、工程质量与复用、依赖、兼容与流程

#### 完整回答

README 后段称仅 stub，但当前实现另有对已配置供应方的真实调用。它只代表接线，实际权限、发送内容和返回格式需上游验证；错误可能回显提交内容的短片段。画布路由有宿主信任判断，供方路径和文件又有自己的条件。快照 JSON 原子覆写并不表示请求、文件、节点与边是一个事务。

#### 证据与依据

**依据 1 · 源码核查**：[src/provider-http.ts:231-254](https://github.com/HuanLinOTO/dsh-plugin-aigc-canvas/blob/09b1f900dd2540e1ec9dff7ec46e0d106bcd083e/src/provider-http.ts#L231-L254)

内置替身分支。

<details>
<summary>查看原文（24行）</summary>

```text
/** Execute one request against the provider (or the built-in stub). */
export async function executeProviderRequest(
  provider: ResolvedAigcProvider,
  request: ProviderHttpRequest,
  opts: { timeoutMs: number; signal?: AbortSignal },
): Promise<ProviderHttpResult> {
  const path = request.path.trim()
  if (path === '') {
    throw new AigcError('bad-request', 'path is required (relative to the provider endpoint, starting with "/")')
  }
  const isAbsolute = /^[a-z][a-z0-9+.-]*:\/\//i.test(path)

  // ── Stub mode: no network, synthetic response. ─────────────────────────
  if (isStubEndpoint(provider.endpoint)) {
    if (isAbsolute) {
      throw new AigcError('bad-request', `absolute URLs are not allowed in stub mode: ${path}`)
    }
    if (!path.startsWith('/')) {
      throw new AigcError('bad-request', `path must start with "/": ${path}`)
    }
    // Default to POST when a body is present (HTTP convention); GET otherwise.
    const method = (request.method ?? (request.body !== undefined ? 'POST' : 'GET')).toUpperCase()
    if (method === 'GET' || method === 'HEAD') {
      // GET on the stub returns a JSON document describing the simulated API.
```

</details>

**依据 2 · 源码核查**：[src/provider-http.ts:414-427](https://github.com/HuanLinOTO/dsh-plugin-aigc-canvas/blob/09b1f900dd2540e1ec9dff7ec46e0d106bcd083e/src/provider-http.ts#L414-L427)

固定源码确有真实 provider 请求。

<details>
<summary>查看原文（14行）</summary>

```text

  let response: Response
  try {
    const abortSignals: AbortSignal[] = [AbortSignal.timeout(opts.timeoutMs)]
    if (opts.signal !== undefined) abortSignals.push(opts.signal)
    const signal = abortSignals.length > 1 ? AbortSignal.any(abortSignals) : abortSignals[0]!
    response = await fetch(url, { method, headers, body: request.body, signal, redirect: 'follow' })
  } catch (error) {
    if (error instanceof AigcError) throw error
    if (error instanceof Error && (error.name === 'AbortError' || error.name === 'TimeoutError')) {
      throw new AigcError('backend-error', `provider request aborted (timeout ${opts.timeoutMs}ms or caller abort)`, 504)
    }
    throw new AigcError('backend-error', `provider request failed: ${error instanceof Error ? error.message : String(error)}`, 502)
  }
```

</details>

**依据 3 · 源码核查**：[src/tools.ts:526-545](https://github.com/HuanLinOTO/dsh-plugin-aigc-canvas/blob/09b1f900dd2540e1ec9dff7ec46e0d106bcd083e/src/tools.ts#L526-L545)

失败结果及预览字段。

<details>
<summary>查看原文（20行）</summary>

```text
      const result = await executeProviderRequest(provider, {
        method: args.method,
        path: args.path,
        headers: args.headers,
        query: args.query,
        body,
      }, { timeoutMs: getTimeoutMs(), signal: exec.signal })

      if (!result.ok) {
        return {
          ok: false,
          status: result.status,
          kind: 'text' as const,
          content_type: result.contentType,
          error: result.text,
          // Echo the actually-sent body (first 500 bytes) so the model can
          // self-diagnose field-loss / encoding bugs without control-variable
          // debugging.
          sent_body_preview: body !== undefined ? body.slice(0, 500) : undefined,
        }
```

</details>

**依据 4 · 源码核查**：[src/canvas-registry.ts:334-343](https://github.com/HuanLinOTO/dsh-plugin-aigc-canvas/blob/09b1f900dd2540e1ec9dff7ec46e0d106bcd083e/src/canvas-registry.ts#L334-L343)

原子持久化单个状态文件。

<details>
<summary>查看原文（10行）</summary>

```text
/** Atomically write a JSON file (temp file + rename). */
async function writeJsonAtomic(path: string, value: unknown): Promise<void> {
  const tmp = `${path}.tmp-${process.pid}`
  try {
    await writeFile(tmp, JSON.stringify(value), 'utf8')
    await rename(tmp, path)
  } catch (error) {
    await import('node:fs/promises').then(({ rm }) => rm(tmp, { force: true }).catch(() => {}))
    throw new AigcError('fs-error', `cannot persist canvas state: ${error instanceof Error ? error.message : String(error)}`, 500)
  }
```

</details>

**依据 5 · 作者声明**：[README.md:159-168](https://github.com/HuanLinOTO/dsh-plugin-aigc-canvas/blob/09b1f900dd2540e1ec9dff7ec46e0d106bcd083e/README.md#L159-L168)

README 仍给 stub-only 叙述。

<details>
<summary>查看原文（10行）</summary>

```text
## 后端实现路线(stub → 真实)

当前 `aigc-backend.ts` 的 stub 在 `baseURL === 'stub://aigc-backend'`(或为空)时返回合成字节;其他 `baseURL` 立即抛 `backend-error`(HTTP 501)。

要接入真实后端:

1. 在 `aigc-backend.ts` 的每个 `generate*` 方法的 `!this.isStub` 分支里替换为真实 `fetch` 调用(参考 dsh-mineru 的 `MinerUClient`)。
2. 后端 API 形状建议保持 `{ prompt, ..., signal } → { mediaBytes, meta }` 的统一契约,这样 `tools.ts` 不需要改动。
3. 工具的参数 schema 已包含 `width / height / duration_seconds / seed` 等通用字段,后端可以选择性消费。
4. 媒体格式: stub 用最小合法 PNG / ftyp-only MP4;真实后端返回的字节由 host 直接落盘 + 浏览器渲染,不需要转码。
```

</details>

#### 缺口

- 权限、媒体格式、实际刷新和写边故障均未实测。
  **影响**：不能假定供方调用哪怕失败也未接收数据，不能以文件存在确认画布连边。
  **进一步探讨**：只用内置替身和合成图检查结果、放置和删除测试会话。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 哪些情况下画布比文件夹加笔记省时？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

未验证假设：相邻图示和引用可减少版本寻回。首次需要兼容 Host 和合成媒体；持续核会话存储、引用来源和已获准的供应方配置；失败回本地目录并对照原始记录。未执行实际调用、费用与性能未知。

#### 证据与依据

**依据 1 · 源码核查**：[src/tools.ts:745-781](https://github.com/HuanLinOTO/dsh-plugin-aigc-canvas/blob/09b1f900dd2540e1ec9dff7ec46e0d106bcd083e/src/tools.ts#L745-L781)

明确引用及结果字段。

<details>
<summary>查看原文（37行）</summary>

```text
      let refUuids: string[] | undefined
      if (args.references !== undefined && args.references.length > 0) {
        refUuids = []
        for (const refPath of args.references) {
          const refEl = canvas.getElementByPath(sessionId, refPath)
          refUuids.push(refEl.uuid)
        }
      }
      const el = await canvas.placeFile(sessionId, {
        kind,
        filePath: args.file_path,
        title: args.title ?? args.file_path.split(/[\\/]/).pop() ?? args.file_path,
        producedBy: 'aigc_canvas_place',
        x: args.x,
        y: args.y,
        description,
        ...(args.prompt !== undefined ? { promptText: args.prompt } : {}),
        ...(meta !== undefined ? { meta } : {}),
        ...(refUuids !== undefined ? { referenceUuids: refUuids } : {}),
      }, cwd)
      let linked = 0
      if (refUuids !== undefined && refUuids.length > 0) {
        // Filter out self-references (can't happen after placeFile, but
        // be safe) and wire edges from each reference to the new element.
        const filtered = refUuids.filter(u => u !== el.uuid)
        if (filtered.length > 0) {
          await canvas.wireEdges(sessionId, filtered, el.uuid)
          linked = filtered.length
        }
      }
      return {
        element_path: el.filePath,
        kind: el.kind,
        title: el.title,
        x: el.x,
        y: el.y,
        linked_references: linked,
```

</details>

**依据 2 · 源码核查**：[src/index.ts:342-369](https://github.com/HuanLinOTO/dsh-plugin-aigc-canvas/blob/09b1f900dd2540e1ec9dff7ec46e0d106bcd083e/src/index.ts#L342-L369)

更新推送和释放。

<details>
<summary>查看原文（28行）</summary>

```text
  ctx.effect(() => ctx.webServer.registerUpgrade({
    path: '/aigc-canvas/ws/canvas',
    handler: (req, socket, head) => {
      if (!fence(req)) {
        socket.destroy()
        return
      }
      wss.handleUpgrade(req, socket, head, (ws) => {
        void attachCanvasPush(canvas, ws, req)
      })
    },
  }), 'dsh-aigc-canvas: canvas push WebSocket')

  // ── Register the seven model-facing tools ───────────────────────────────
  ctx.effect(() => registerTools(
    ctx,
    getProvider,
    (id, instructions) => store.setInstructions(id, instructions),
    listProviders,
    canvas,
    (sessionId) => sessionCwdOf(ctx, sessionId),
    () => resolved.requestTimeoutMs,
    () => resolved.mediaSizeLimit,
  ))

  ctx.effect(() => () => {
    wss.close()
  }, 'dsh-aigc-canvas: teardown')
```

</details>

#### 缺口

- 没有操作次数、文件生成耗时和恢复时间记录。
  **影响**：不能推断专业内容生产或费用收益。
  **进一步探讨**：以两份合成小样分别走文件夹和画布对照。

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
