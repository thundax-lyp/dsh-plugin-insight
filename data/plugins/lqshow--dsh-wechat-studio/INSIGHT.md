# 公众号成稿台

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[f010a6d](https://github.com/lqshow/dsh-wechat-studio/tree/f010a6d903b56c1094918ba17cacf9de0fa14b42)

<!-- BEGIN META -->
[![GitHub ★ 52](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=52&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/lqshow/dsh-wechat-studio) [![npm 30d 4,749](https://img.shields.io/static/v1?label=npm+30d&message=4%2C749&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-wechat-studio) [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-wechat-studio)
<!-- END META -->

> **功能**：在 DSH 中起草公众号文章、按段修改、核对检测报告并预览和复制排版。

> **亮点**：检测结果映射到段落，稿件发生变化时可以拒绝旧结果，未匹配范围单列。[Q02](#research-q02)

> **主要限制**：改写状态仍可带旧分数，复制还可能使用上一次保存的正文。交接前需要同时核对版本和实际内容。[Q03](#research-q03)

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
  - [Q01 · 新建稿件后何时能看到正文？](#detail-section-11)
  - [Q02 · 检测和段落改写如何处理变更？](#detail-section-12)
  - [Q03 · 排版复制是否等于成功交付？](#detail-section-13)
  - [Q04 · 编辑团队如何控制成本和错误版本风险？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：公众号编辑可在同一工作区核对改稿段落与准备交接的版本。[Q04](#research-q04)

直接在公众号编辑器排版可以减少一次粘贴，但需要自行管理模型改稿和检测报告的对应关系。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 文章导入 | 建立工作稿 | 仍可能生成标题 |
| 按段核查 | 定位报告与改写 | 旧分数不表示重新检测 |
| 富文本复制 | 送到剪贴板 | 目标端需复核 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 网页与宿主服务 | 必需 | 装载侧栏及路由 | 版本范围见清单 |
| 模型和检测服务 | 对应功能需要 | 写稿或检测 | 费用与可用性未验证 |
| 浏览器剪贴板 | 自动复制需要 | 传递富文本 | 拒绝时人工复制 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 编辑保留独立原稿 | 只用非敏感样本 |
| 导入 | 确认已有标题正文 | 关注后台任务 |
| 排版 | 保存并复制 | 检查未保存提示 |
| 验收 | 目标编辑器逐项核对 | 不直接发布 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 本地稿件资源 | 检查环境和样稿 | 工时未知 |
| 持续使用 | 可选模型和检测调用 | 按段复核 | 单价未核实 |
| 失败恢复 | 重检或重排资源 | 对照快照及原稿 | 时间未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 检测 | 检查段落对应和时间 | 事实是否正确 |
| 复制 | 输出富文本与纯文本 | 粘贴保真度 |

> **思考**：改写状态仍可带旧分数，复制还可能使用上一次保存的正文。交接前需要同时核对版本和实际内容。[Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：检测结果映射到段落，稿件发生变化时可以拒绝旧结果，未匹配范围单列。[Q02](#research-q02)

任务清理和版本校验各有作用。迁移段落改写时也应保留原文与版本标识。

<a id="detail-section-5"></a>

### 1.4 主要限制

改写状态仍可带旧分数，复制还可能使用上一次保存的正文。交接前需要同时核对版本和实际内容。[Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先在样稿上比较保存前后的预览，确认最终正文与粘贴内容一致。涉及全文的模型操作另行核对范围。[Q02](#research-q02)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

确认写稿、检测及复制分支。真实粘贴效果与节时未测。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、src/host.js、client/index.jsx、src/pipeline.js、client/app.jsx、client/layout-panel.jsx、client/state.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核查新建、单段改写、检测和网页复制。未运行公众号推送、云同步或外部模型。
- 下一步：按相同样稿对比版本提示、粘贴结果与人工复核工时。

**分析版本**

- **仓库**：[lqshow/dsh-wechat-studio](https://github.com/lqshow/dsh-wechat-studio)
- **版本号**：0.4.17（[固定提交 f010a6d](https://github.com/lqshow/dsh-wechat-studio/tree/f010a6d903b56c1094918ba17cacf9de0fa14b42)）
- **版本日期**：2026-12-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可把保存、检测和复制时间放在一起，检验能否减少交错版本。[Q04](#research-q04)

按相同样稿对比版本提示、粘贴结果与人工复核工时。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 122 | 34578 | — | — | 477953 |
| .mjs | source | 18 | 6288 | 5833 | 148 | — |
| .jsx | source | 76 | 46216 | 43696 | 454 | — |
| .js | source | 253 | 82051 | 74309 | 2529 | — |
| .cjs | source | 2 | 26 | 19 | 6 | — |
| .md | example | 2 | 125 | — | — | 641 |
| .js | test | 236 | 64770 | 57735 | 2405 | — |
| .mjs | test | 1 | 39 | 29 | 5 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/lqshow/dsh-wechat-studio/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=3&color=737b86&logo=github)](https://github.com/lqshow/dsh-wechat-studio/issues?q=is%3Aissue+created%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z) [![近30天关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/lqshow/dsh-wechat-studio/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：从段落修改到公众号编辑器，怎样确认交接的是已核对版本？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 新建稿件后何时能看到正文？

**研究主题**：功能与机制、依赖、兼容与流程、工程质量与复用

#### 完整回答

插件通过补丁同时挂接宿主路由和网页面板。新建文章时可以导入已有正文，或仅给选题与素材。没有任何输入会拒绝。宿主先保存文章对象，再视内容启动正文生成或标题任务。因此看到新记录不代表正文已准备好。

自动写稿会把选题、素材和写作要求交给模型，返回后查找文章并设置内容。同一文章已有任务时拒绝再次启动，另有工作目录租约。后台异常会记入文章通知并释放任务。导入已有文章可避开正文生成，但没有标题且未关闭生成时仍可能触发标题任务。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:10-26](https://github.com/lqshow/dsh-wechat-studio/blob/f010a6d903b56c1094918ba17cacf9de0fa14b42/package.json#L10-L26)

导出网页与宿主。

<details>
<summary>查看原文（17行）</summary>

```text
  "exports": {
    ".": "./src/host.js",
    "./client": "./dist/client.js",
    "./icon": "./icon.svg",
    "./cordis.patch.yml": "./cordis.patch.yml",
    "./package.json": "./package.json"
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "inject": [
        "@deepseek-ai/dsh-client-ui-renderer",
        "@deepseek-ai/dsh-client-ui-layout",
        "@deepseek-ai/dsh-client-ui-sidebar"
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:2-4](https://github.com/lqshow/dsh-wechat-studio/blob/f010a6d903b56c1094918ba17cacf9de0fa14b42/cordis.patch.yml#L2-L4)

插入组件。

```text
- insert:
    - id: wechat-studio
      name: 'dsh-wechat-studio'
```

**依据 3 · 源码核查**：[src/host.js:5443-5446](https://github.com/lqshow/dsh-wechat-studio/blob/f010a6d903b56c1094918ba17cacf9de0fa14b42/src/host.js#L5443-L5446)

宿主服务。

```text
export default {
  inject: ['webServer', 'connection'],
  apply(ctx) {
    // DSH 0.2.3+ 的 `connection.admit` 会经由调用方 ctx 读取 `connection.authentication`。
```

**依据 4 · 源码核查**：[src/host.js:5463-5465](https://github.com/lqshow/dsh-wechat-studio/blob/f010a6d903b56c1094918ba17cacf9de0fa14b42/src/host.js#L5463-L5465)

网页路由。

```text
    const handler = createHandler(ctx, { getAuthCtx: () => authCtx ?? ctx })
    ctx.effect(() => ctx.webServer.register({ kind: 'prefix', path: '/wechat-studio', handler }), 'dsh-wechat-studio: /wechat-studio routes')
  },
```

**依据 5 · 源码核查**：[client/index.jsx:50-51](https://github.com/lqshow/dsh-wechat-studio/blob/f010a6d903b56c1094918ba17cacf9de0fa14b42/client/index.jsx#L50-L51)

侧栏和主面板。

```text
  ctx.slots.inject('main', () => ctx.slots.register({ name: 'main', key: PANEL_ID }, props => <Panel {...props} onOpenPlugin={onOpenPlugin} />))
  ctx.slots.inject('sidebar.panellist', () => ctx.slots.register({ name: 'sidebar.panellist', id: PANEL_ID, order: 6, label: () => LABEL }, PanelIcon))
```

**依据 6 · 源码核查**：[src/host.js:3561-3569](https://github.com/lqshow/dsh-wechat-studio/blob/f010a6d903b56c1094918ba17cacf9de0fa14b42/src/host.js#L3561-L3569)

输入校验。

```text
    case 'articles/new': {
      const hasBody = typeof body.markdown === 'string' && body.markdown.trim()
      if (!hasBody && !String(body.topic ?? '').trim() && !String(body.material ?? '').trim()) throw Object.assign(new Error('写一句选题，或者贴入已有的文章。'), { status: 400 })
      const markdown = hasBody ? cleanImportedMarkdown(body.markdown) : body.markdown
      const reviewTopic = normalizeReviewTopic(body.reviewTopic)
      const attemptNote = String(body.attemptNote ?? '').trim().slice(0, 400)
      const attemptId = typeof body.attemptId === 'string' && body.attemptId.trim() ? body.attemptId.trim() : ''
      const article = createArticle({ topic: body.topic, reviewTopic, material: body.material, markdown })
      const urls = hasBody ? feishuImageUrls(article.blocks) : []
```

**依据 7 · 源码核查**：[src/host.js:3610-3617](https://github.com/lqshow/dsh-wechat-studio/blob/f010a6d903b56c1094918ba17cacf9de0fa14b42/src/host.js#L3610-L3617)

文章加入状态。

```text
          state.articles.push(article)
          if (selection) {
            selection.set(article.id)
            if (!state.currentId) state.currentId = article.id
          } else {
            state.currentId = article.id
          }
        })
```

**依据 8 · 源码核查**：[src/host.js:3635-3638](https://github.com/lqshow/dsh-wechat-studio/blob/f010a6d903b56c1094918ba17cacf9de0fa14b42/src/host.js#L3635-L3638)

按内容启动后续任务。

```text
      startImageImport(deps, article, urls)
      if (!hasBody) pipeline.draft(article.id, { attemptNote })
      else if (!article.titles.length && body.titles !== false) pipeline.titles(article.id, { attemptNote })
      return ok()
```

**依据 9 · 源码核查**：[src/pipeline.js:110-131](https://github.com/lqshow/dsh-wechat-studio/blob/f010a6d903b56c1094918ba17cacf9de0fa14b42/src/pipeline.js#L110-L131)

同稿任务限制与错误。

<details>
<summary>查看原文（22行）</summary>

```text
  start(articleId, kind, label, work, extra = {}) {
    if (this.jobs.has(articleId)) throw Object.assign(new Error('这篇文章还有任务在跑，等它结束再试。'), { status: 409 })
    const leaseHandle = this.store?.root
      ? acquireJobLeaseSync(this.store.root, articleId, 'pipeline', {
        ownerId: this.ownerId,
        host: this.hostLabel,
        label,
        kind,
      })
      : null
    const job = { kind, label, text: '', ...extra }
    this.jobs.set(articleId, job)
    const done = work(job)
      .catch(err => this.store.update(state => {
        const article = state.articles.find(a => a.id === articleId)
        if (article) article.notice = { error: true, text: `${label}失败：${err.message}`, at: new Date().toISOString() }
      }))
      .finally(() => {
        this.jobs.delete(articleId)
        leaseHandle?.release()
      })
    job.done = done
```

</details>

**依据 10 · 源码核查**：[src/pipeline.js:143-165](https://github.com/lqshow/dsh-wechat-studio/blob/f010a6d903b56c1094918ba17cacf9de0fa14b42/src/pipeline.js#L143-L165)

模型起草和正文更新。

<details>
<summary>查看原文（23行）</summary>

```text
  draft(articleId, { attemptNote = '' } = {}) {
    return this.start(articleId, 'draft', '写正文', async job => {
      const article = await this.article(articleId)
      const system = `${await loadSkill('writer', this.skillsDir)}\n\n${DRAFT_RULES}`
      const cleanAttempt = String(attemptNote ?? '').trim().slice(0, 400)
      const user = [
        `选题：${article.topic || '（作者没有写选题，请从素材里提炼）'}`,
        cleanAttempt ? `本次写作要试的改法（作者主动勾选）：\n${cleanAttempt}` : '',
        `素材：\n${article.material || '（没有额外素材）'}`,
      ].filter(Boolean).join('\n\n')
      const text = await callModel(this.ctx, { system, user, task: 'draft', maxTokens: 12000, onText: delta => { job.text += delta } })
      const discarded = await this.store.update(state => {
        const target = state.articles.find(a => a.id === articleId)
        if (!target) return []
        const previous = target.inlineDiagrams ?? []
        setBody(target, cleanMarkdown(text))
        target.notice = null
        touch(target)
        return previous
      })
      await removeInlineImages(this.store.root, discarded).catch(() => {})
      job.kind = 'titles'
      job.label = '出标题'
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 检测和段落改写如何处理变更？

**研究主题**：功能与机制、缺陷与关键质疑、贡献与相对优势

#### 完整回答

检测路径读取文章副本并记录修改时间，外部返回的片段要映射回原段。完全对不上时拒绝采用，提交时还比较更新时间与段落数。部分无法匹配的段落另行提示。相比直接把检测结论粘到全文，这能保留待核查范围，但分数不能代替事实核验。

单段改写会把编号全文和目标段交给模型，故选择一段并不意味着模型只收到这一段。回写时按段落 ID 再找目标，缺失就返回，存在则保存快照和前文并更新状态。这里没有展示检测路径那样的时间比较，不能凭 ID 保证等待期间正文未变化。修改状态还会保留旧分数，不能读成重新检测通过。

#### 证据与依据

**依据 1 · 源码核查**：[src/host.js:4565-4571](https://github.com/lqshow/dsh-wechat-studio/blob/f010a6d903b56c1094918ba17cacf9de0fa14b42/src/host.js#L4565-L4571)

外部检测需正文及配置。

```text
    case 'zhuque/detect': {
      const article = mustFind(await store.read(), body.id)
      if (!article.blocks.length) throw Object.assign(new Error('这篇文章还没有正文'), { status: 400 })
      const settings = await readSettings(store.root)
      if (!settings.zhuqueKey) throw Object.assign(new Error('还没有设置朱雀 API Key，点右上角的齿轮去设置'), { status: 400 })
      pipeline.detect(article.id, { key: settings.zhuqueKey, endpoint: settings.zhuqueEndpoint, fixedLines: settings.fixedLines })
      return ok()
```

**依据 2 · 源码核查**：[src/pipeline.js:433-443](https://github.com/lqshow/dsh-wechat-studio/blob/f010a6d903b56c1094918ba17cacf9de0fa14b42/src/pipeline.js#L433-L443)

检测、匹配与提交。

<details>
<summary>查看原文（11行）</summary>

```text
  detect(articleId, { key, endpoint, fixedLines }) {
    return this.start(articleId, 'report', '朱雀检测', async () => {
      const original = await this.article(articleId)
      const stamp = original.updatedAt
      const article = structuredClone(original)
      const text = await detectionText(toMarkdown(article), fixedLines)
      const found = await detect(text, { key, endpoint, fetchImpl: this.fetchImpl })
      const mapped = mapSegments(article, found.segments)
      if (!mapped.covered.size) throw new Error('朱雀返回的片段和文章段落一段都没对上，这次结果没有采用')
      const result = markBlocks(article, { ...mapped, overall: found.overall }, 'api')
      await this.commitCheck(articleId, stamp, article, result, found.tokens !== null ? `本次用了 ${found.tokens} token。` : '')
```

</details>

**依据 3 · 源码核查**：[src/pipeline.js:406-419](https://github.com/lqshow/dsh-wechat-studio/blob/f010a6d903b56c1094918ba17cacf9de0fa14b42/src/pipeline.js#L406-L419)

版本检查和未匹配提示。

<details>
<summary>查看原文（14行）</summary>

```text
  commitCheck(articleId, stamp, checked, result, extra = '') {
    return this.store.update(state => {
      const target = state.articles.find(a => a.id === articleId)
      if (!target) return
      if (target.updatedAt !== stamp || target.blocks.length !== checked.blocks.length) throw new Error('检测期间稿子被改过，请重新检测一次')
      target.blocks.forEach((block, i) => { block.check = checked.blocks[i].check })
      target.zhuque = checked.zhuque
      const head = `朱雀第 ${checked.zhuque.round} 轮：`
      const body = result.flagged ? `${result.flagged} 段要处理，${result.passed} 段通过。` : `${result.passed} 段全部通过。`
      const loose = result.unmatched ? `另有 ${result.unmatched} 段没对上检测结果，没有下结论。` : ''
      target.notice = { text: head + body + loose + extra, at: checked.zhuque.lastAt }
      touch(target)
    })
  }
```

</details>

**依据 4 · 源码核查**：[src/host.js:4380-4384](https://github.com/lqshow/dsh-wechat-studio/blob/f010a6d903b56c1094918ba17cacf9de0fa14b42/src/host.js#L4380-L4384)

单段入口。

```text
    case 'block/fix': {
      const article = mustFind(await store.read(), body.id)
      mustBlock(article, body.blockId)
      pipeline.fix(article.id, body.blockId)
      return ok()
```

**依据 5 · 源码核查**：[src/pipeline.js:262-282](https://github.com/lqshow/dsh-wechat-studio/blob/f010a6d903b56c1094918ba17cacf9de0fa14b42/src/pipeline.js#L262-L282)

全文上下文与按 ID 保存。

<details>
<summary>查看原文（21行）</summary>

```text
  fix(articleId, blockId) {
    return this.start(articleId, 'fix', '改标红段', async () => {
      const article = await this.article(articleId)
      const index = article.blocks.findIndex(b => b.id === blockId)
      if (index === -1) throw new Error('这一段已经不在了')
      const block = article.blocks[index]
      const system = `${await loadSkill('humanizer', this.skillsDir)}\n\n---\n\n${await loadSkill('zhuque', this.skillsDir)}\n\n${FIX_RULES}`
      const score = typeof block.check?.score === 'number' ? `朱雀给它的 AIGC 值是 ${block.check.score}。` : ''
      const user = `# 全文（供你了解上下文，不要改别的段）\n${numbered(article)}\n\n# 要改写的是第 ${index + 1} 段\n${score}\n${block.text}`
      const text = cleanMarkdown(await callModel(this.ctx, { system, user, task: 'fix', maxTokens: 4000 })).replace(/^【\d+】/, '').trim()
      if (!text) throw new Error('模型没有给出改写结果')
      await this.store.update(state => {
        const target = state.articles.find(a => a.id === articleId)
        const current = target?.blocks.find(b => b.id === blockId)
        if (!current) return
        snapshot(target, `改写第 ${index + 1} 段`)
        current.prev = current.text
        current.text = text
        current.check = { status: 'fixed', score: current.check?.score ?? null, level: current.check?.level, source: current.check?.source, round: current.check?.round ?? target.zhuque?.round ?? 0, fixes: (current.check?.fixes ?? 0) + 1 }
        touch(target)
      })
```

</details>

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 排版复制是否等于成功交付？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

编辑区存在未保存内容时，界面提示排版预览、复制和推送使用已保存版本。排版页先生成目标内容，失败时提示处理素材。草稿分支单独发起任务；复制分支则尝试通过复制事件写入富文本和纯文本，失败再尝试浏览器剪贴板接口。两者都失败时可转人工复制。

成功反馈最多代表浏览器侧操作成功，无法证明目标编辑器保留了图片、段落间距和最后修改。交接时应保存原稿，在目标编辑器人工检查标题、关键段和图片。没有目标端确认时不能记成已发稿。

#### 证据与依据

**依据 1 · 源码核查**：[client/app.jsx:5209-5213](https://github.com/lqshow/dsh-wechat-studio/blob/f010a6d903b56c1094918ba17cacf9de0fa14b42/client/app.jsx#L5209-L5213)

保存版本提示。

```text
      {storageFailed && unsaved.length ? <div className="ws-banner is-error" role="alert">本地暂存失败，离开工作区前请保存修改。</div> : null}
      {view !== 'paper' && unsaved.length ? (
        <div className="ws-banner" role="status">
          <span>{unsaved.join('、')}尚未保存。{view === 'layout' ? '预览、复制和推送' : view === 'newspic' ? '贴图' : '派生内容'}使用已保存的版本。</span>
          <button type="button" className="ws-btn" onClick={() => {
```

**依据 2 · 源码核查**：[client/layout-panel.jsx:725-746](https://github.com/lqshow/dsh-wechat-studio/blob/f010a6d903b56c1094918ba17cacf9de0fa14b42/client/layout-panel.jsx#L725-L746)

草稿操作与复制分开。

<details>
<summary>查看原文（22行）</summary>

```text
    const made = studio.content(PART[kind], { fallback })
    if (made.error) {
      setAvatarBad({ kind })
      document.getElementById('ws-lp-avatar')?.focus()
      return
    }
    setAvatarBad(null)
    if (kind === 'draft') {
      primeCraftAudio()
      void act('wechat/draft/start', {
        id: article.id,
        html: made.html,
        ...(existingMediaId ? { existingMediaId } : {}),
      })
      return
    }
    void copyRichText(made.html, `已复制${WHAT[kind]}（${names()}），去公众号编辑器正文里粘贴`, { onFail: () => setState({ manualCopy: made.html }) }).then(ok => {
      if (!ok || kind !== 'copy') return
      setFlash(true)
      clearTimeout(flashTimer.current)
      flashTimer.current = setTimeout(() => setFlash(false), 1800)
    })
```

</details>

**依据 3 · 源码核查**：[client/state.js:844-867](https://github.com/lqshow/dsh-wechat-studio/blob/f010a6d903b56c1094918ba17cacf9de0fa14b42/client/state.js#L844-L867)

双格式写入和失败处理。

<details>
<summary>查看原文（24行）</summary>

```text
export async function copyRichText(html, done = '已复制动画卡片', { onFail } = {}) {
  const plain = html.replace(/<[^>]+>/g, '')
  let ok = false
  const legacy = event => {
    event.clipboardData.setData('text/html', html)
    event.clipboardData.setData('text/plain', plain)
    event.preventDefault()
    ok = true
  }
  document.addEventListener('copy', legacy)
  try { ok = document.execCommand('copy') && ok } catch { ok = false }
  document.removeEventListener('copy', legacy)
  if (!ok && navigator.clipboard && window.ClipboardItem) {
    try {
      await navigator.clipboard.write([new ClipboardItem({
        'text/html': new Blob([html], { type: 'text/html' }),
        'text/plain': new Blob([plain], { type: 'text/plain' }),
      })])
      ok = true
    } catch {}
  }
  if (!ok && onFail) onFail()
  else toast(ok ? done : '浏览器没让写剪贴板，请在排版预览中复制', !ok)
  return ok
```

</details>

**依据 4 · 源码核查**：[client/app.jsx:4647-4651](https://github.com/lqshow/dsh-wechat-studio/blob/f010a6d903b56c1094918ba17cacf9de0fa14b42/client/app.jsx#L4647-L4651)

人工复制入口。

```text
      <div className="ws-dialog" ref={box} role="dialog" aria-modal="true" aria-labelledby="ws-manual-copy-title" style={{ maxWidth: 520 }}>
        <h2 className="ws-dialog-title" id="ws-manual-copy-title">浏览器没让我写剪贴板，请手动复制</h2>
        <p className="ws-lp-note">已全选，按 ⌘C / Ctrl+C。</p>
        <textarea ref={area} className="ws-lp-manual" readOnly value={text} aria-label="待复制的内容" onFocus={e => e.target.select()} />
        <div className="ws-dialog-foot">
```

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 编辑团队如何控制成本和错误版本风险？

**研究主题**：场景与需求、采用判断、效果与总成本、新假设与验证

#### 完整回答

公众号编辑反复在模型对话、报告和编辑器之间搬运稿件时，最需要确认改的是哪一段、交的是哪一版。只排一篇短稿时，直接使用公众号编辑器可能更省事。可先导入有标题的非敏感样稿，保留外部原文，只测排版和复制。需要模型改写前再确认全文处理范围和费用。

可试验把已保存版本、上次检测时间和复制时间并列。用未保存修改、检测后改稿、剪贴板拒绝三种场景，对比当前提示与分列提示的错版交接率、复核分钟数和重复调用费。若错版不降或流程更慢，继续采用人工对稿单。

#### 证据与依据

**依据 1 · 源码核查**：[client/app.jsx:5210-5213](https://github.com/lqshow/dsh-wechat-studio/blob/f010a6d903b56c1094918ba17cacf9de0fa14b42/client/app.jsx#L5210-L5213)

不同视图的版本提示。

```text
      {view !== 'paper' && unsaved.length ? (
        <div className="ws-banner" role="status">
          <span>{unsaved.join('、')}尚未保存。{view === 'layout' ? '预览、复制和推送' : view === 'newspic' ? '贴图' : '派生内容'}使用已保存的版本。</span>
          <button type="button" className="ws-btn" onClick={() => {
```

**依据 2 · 源码核查**：[src/pipeline.js:277-281](https://github.com/lqshow/dsh-wechat-studio/blob/f010a6d903b56c1094918ba17cacf9de0fa14b42/src/pipeline.js#L277-L281)

改写记录仍保留原评分。

```text
        snapshot(target, `改写第 ${index + 1} 段`)
        current.prev = current.text
        current.text = text
        current.check = { status: 'fixed', score: current.check?.score ?? null, level: current.check?.level, source: current.check?.source, round: current.check?.round ?? target.zhuque?.round ?? 0, fixes: (current.check?.fixes ?? 0) + 1 }
        touch(target)
```

**依据 3 · 源码核查**：[client/layout-panel.jsx:741-746](https://github.com/lqshow/dsh-wechat-studio/blob/f010a6d903b56c1094918ba17cacf9de0fa14b42/client/layout-panel.jsx#L741-L746)

复制反馈持续时间有限。

```text
    void copyRichText(made.html, `已复制${WHAT[kind]}（${names()}），去公众号编辑器正文里粘贴`, { onFail: () => setState({ manualCopy: made.html }) }).then(ok => {
      if (!ok || kind !== 'copy') return
      setFlash(true)
      clearTimeout(flashTimer.current)
      flashTimer.current = setTimeout(() => setFlash(false), 1800)
    })
```

#### 缺口

- 未在真实公众号编辑器测量粘贴保真度和工时。
  **影响**：不能宣称减少返工。
  **进一步探讨**：同一份样稿逐项比对目标端版式和内容，记录纠错时间。

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
