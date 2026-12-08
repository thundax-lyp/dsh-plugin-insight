# 自媒体工作台

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[d514643](https://github.com/woniuniuniu/dsh-media-desk/tree/d51464345705489b942bdcec242375ee3930c2b6)

<!-- BEGIN META -->
[![GitHub ★ 1,888](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C888&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/woniuniuniu/dsh-media-desk) [![npm 30d 21,409](https://img.shields.io/static/v1?label=npm+30d&message=21%2C409&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-media-desk) [![最新发布 2026-11-16](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-16&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-media-desk)
<!-- END META -->

> **功能**：在 DSH 侧栏记录灵感，生成口播脚本、封面配图和分镜，查看排期与复盘。

> **亮点**：[Q01](#research-q01) 以同一策划案并行组织文字与图片，[Q02](#research-q02) 给出每项资产状态。

> **主要限制**：[Q02](#research-q02) 的整份 done 可以包含模板或失败资产。[Q03](#research-q03) 的导出也不能省掉逐文件验收。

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
  - [Q01 · 一条灵感如何成为可复核的分镜成稿？](#detail-section-11)
  - [Q02 · 完成、生成失败与关停时怎样读回真实状态？](#detail-section-12)
  - [Q03 · 导出可否作为交接证据，怎样和人工流程比较？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：做短视频的作者要把脚本、标题和分镜作为一份可以人工核对再交接的稿件。

手工分文本、图片和分镜三份输出，再自行归档并备份。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 异步成稿 | 按灵感生成脚本与分镜 | 正文依赖模型，否则有结构草稿 |
| 图像素材 | 按计划生成或重画 | 需要授权的图片服务 |
| 文件交接 | 输出脚本与分镜工件 | 检查每个文件，备份替代人工修改 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH Host 与 Web Client | 必需 | 卡片和工作台状态 | 使用原编辑流程 |
| 可用文字模型 | 完整稿件必需 | 生成正文和策划 | 可能只得结构草稿 |
| 已授权图片服务 | 图像可选 | 生成封面与分镜图 | 先使用无图草案 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 作者建立一个合成卡片并关图片 | 留手工参考稿 |
| 生成 | 从卡片发起文字稿 | 检查是否回退结构稿 |
| 交付 | 写到独立输出并回读 | 文件不齐时人工补齐 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 宿主与模型 | 配置模型和验证目录 | 实际准备耗时未知 |
| 持续 | 文字、图片资源和文件空间 | 事实、格式及外设复核 | 按稿件实测费用未知 |
| 失败 | 备份和重试 | 核对作业、素材及部分文件 | 恢复成本未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 制作交接 | 用统一策划与资产状态组织分镜 | 最终稿发布质量 |
| 保存 | 脚本、分镜文件及手改文本备份 | 中断后的完整性 |

> **思考**：[Q02](#research-q02) 的整份 done 可以包含模板或失败资产。[Q03](#research-q03) 的导出也不能省掉逐文件验收。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 以同一策划案并行组织文字与图片，[Q02](#research-q02) 给出每项资产状态。

本地状态在单进程队列中写入临时文件再改名。[Q03](#research-q03) 的导出在状态写入之外，仍要检查部分产物。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的整份 done 可以包含模板或失败资产。[Q03](#research-q03) 的导出也不能省掉逐文件验收。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 从无图合成内容开始，把每个文件打开验收，再决定是否增加付费图片。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

静态核查成稿和导出。模型质量、外部花费和宿主行为尚未测试。

- 已检查：作者 README、包清单、源码路径 README.md、client/index.jsx、src/host.js、src/produce.js、src/export.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根的插件装配、成稿与本地保存；排期、第三方账号导入和实际平台发布不在本次机制覆盖。
- 下一步：未执行目标插件。用合成短脚本对照手工流程与文字模型失败场景。

**分析版本**

- **仓库**：[woniuniuniu/dsh-media-desk](https://github.com/woniuniuniu/dsh-media-desk)
- **版本号**：2.7.2（[固定提交 d514643](https://github.com/woniuniuniu/dsh-media-desk/tree/d51464345705489b942bdcec242375ee3930c2b6)）
- **版本日期**：2026-11-18（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 提出冻结同版素材清单并在保存后统一读回，待核其是否减少部分导出的误判。

未执行目标插件。用合成短脚本对照手工流程与文字模型失败场景。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .jsx | source | 14 | 3049 | 2824 | 95 | — |
| .js | source | 30 | 6127 | 5263 | 472 | — |
| .md | source | 2 | 708 | — | — | 8539 |
| .mjs | source | 5 | 238 | 198 | 23 | — |
| .js | test | 11 | 2289 | 2060 | 130 | — |

</details>

**活跃度**

[![Issue 未关闭 9](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=9&color=737b86&logo=github)](https://github.com/woniuniuniu/dsh-media-desk/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 14](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=14&color=737b86&logo=github)](https://github.com/woniuniuniu/dsh-media-desk/issues?q=is%3Aissue+created%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z) [![近30天关闭 6](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=6&color=737b86&logo=github)](https://github.com/woniuniuniu/dsh-media-desk/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z)



统计日期：2026-12-08。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：从一句内容灵感到可交接的口播脚本，工作台怎样说明文字、图片与导出各自完成到哪一步？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 一条灵感如何成为可复核的分镜成稿？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

反复做短视频的内容作者可在同一卡片保留灵感、标题、脚本与分镜状态。Client 进入面板，Host 根据当前卡片查找输入，记录 running 和控制器，马上返回是否已启动；浏览器轮询取得进度。策划模型与模板补全标题、图片或分镜的建议，之后文字与每张图并行。未配置图像服务或关闭图片时，用 skipped 表达该部分，仍能制作文字稿。相对手工拆成多轮提示，多个素材围绕同一策划对象和卡片集中，但结果匹配平台或事实正确仍需编辑复核。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:47-53](https://github.com/woniuniuniu/dsh-media-desk/blob/d51464345705489b942bdcec242375ee3930c2b6/README.md#L47-L53)

项目描述灵感到脚本、排期和复盘。

```text
## 它是什么

装在 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 侧栏里的一个页面。打开是一面灵感墙，一句话记一个灵感；点开任何一条，一键生成口播脚本、标题、视频封面、配图和黑白线稿分镜；左边聊一句，右边就改。做好的稿子拖到日历上排期，发布之后回来看数据。

五个页面：**灵感 · 内容 · 排期 · 复盘 · 风格**。界面有中文和英文，默认跟随 DeepSeek Harness 的语言，也可以在插件设置里固定；切到英文后，脚本、标题和分镜也用英文写。网页版在手机浏览器里也能打开。

除了小红书、抖音、B 站、公众号，也支持 TikTok、Instagram、YouTube 和 X，发海外也能用。
```

**依据 2 · 源码核查**：[client/index.jsx:207-217](https://github.com/woniuniuniu/dsh-media-desk/blob/d51464345705489b942bdcec242375ee3930c2b6/client/index.jsx#L207-L217)

侧栏实际挂载。

<details>
<summary>查看原文（11行）</summary>

```text
export function apply(ctx) {
  ctx.slots.inject('main', () => ctx.slots.register({ name: 'main', key: PANEL_ID }, Desk))
  // 侧栏的名字只在注册时读一次，换语言时重新注册
  ctx.effect(() => {
    let release = null
    const mount = () => {
      release?.()
      release = ctx.slots.inject('sidebar.panellist', () => ctx.slots.register({
        name: 'sidebar.panellist',
        id: PANEL_ID,
        order: 5,
```

</details>

**依据 3 · 源码核查**：[src/host.js:360-369](https://github.com/woniuniuniu/dsh-media-desk/blob/d51464345705489b942bdcec242375ee3930c2b6/src/host.js#L360-L369)

Host 把卡片操作交到 Producer。

<details>
<summary>查看原文（10行）</summary>

```text
    case 'produce': {
      const started = await desk.producer.start(String(body.id), { withImages: body.withImages })
      return json(res, 200, { started, state: await store.read() })
    }
    case 'produce/cancel':
      await desk.producer.cancel(String(body.id))
      return json(res, 200, { ok: true })
    case 'produce/regen':
      await desk.producer.regenerate(String(body.id), body.target)
      return json(res, 200, { state: await store.read() })
```

</details>

**依据 4 · 源码核查**：[src/produce.js:178-197](https://github.com/woniuniuniu/dsh-media-desk/blob/d51464345705489b942bdcec242375ee3930c2b6/src/produce.js#L178-L197)

启动记录、避免重复和异步读取入口。

<details>
<summary>查看原文（20行）</summary>

```text
  async start(id, { withImages } = {}) {
    if (this.jobs.has(id)) return false
    const state = await this.store.read()
    const item = state.items.find(row => row.id === id)
    if (!item) throw Object.assign(new Error(tr('找不到这条灵感')), { status: 404 })
    // 单次选择优先；没传就按设置里的默认值
    const settings = await this.settings.read()
    const draw = typeof withImages === 'boolean' ? withImages : settings.generateImages !== false
    const job = { stage: 'brief', text: '', planText: '', controller: new AbortController(), withImages: draw }
    this.jobs.set(id, job)
    await this.store.mutate('开始成稿', (draft) => {
      const target = draft.items.find(row => row.id === id)
      // 重新成稿后还存回原来的文件夹，不会每做一次多出一个
      const { savedPath, savedHashes } = target.production ?? {}
      target.production = { status: 'running', stage: 'brief', withImages: draw, startedAt: new Date().toISOString(), format: draftFormat(draft.draftFormat), title: target.title, article: '', cover: null, images: [], shots: [], ...(savedPath ? { savedPath, savedHashes } : {}) }
      return draft
    }, { undoable: false })
    // 不等待：浏览器靠轮询拿进度
    this.run(id, job).catch(() => {}).finally(() => this.jobs.delete(id))
    return true
```

</details>

**依据 5 · 源码核查**：[src/produce.js:213-245](https://github.com/woniuniuniu/dsh-media-desk/blob/d51464345705489b942bdcec242375ee3930c2b6/src/produce.js#L213-L245)

先策划，再区分图片配置和计划缺项。

<details>
<summary>查看原文（33行）</summary>

```text
      const backup = normalizePlan(fallbackPlan(item, '', settings), settings, item.title)

      let plan
      try {
        const prompts = planPrompts(snapshot, item, settings)
        const { text } = await this.callText({ ...prompts, maxTokens: 3000, light: true, signal: AbortSignal.any([signal, AbortSignal.timeout(TEXT_TIMEOUT_MS)]), onText: (delta) => { job.planText += delta } })
        plan = normalizePlan(extractJson(text), settings, item.title)
      } catch (err) {
        if (signal.aborted) throw err
        plan = backup
      }
      // 模型漏掉配图或分镜时用模板补上，流水线不能因此少一块
      if (plan.images.length < settings.imageCount) plan.images = [...plan.images, ...backup.images.slice(plan.images.length)]
      if (plan.shots.length < settings.shotCount) plan.shots = [...plan.shots, ...backup.shots.slice(plan.shots.length).map((row, i) => ({ ...row, no: plan.shots.length + i + 1 }))]

      const configured = this.ready(settings)
      const draw = job.withImages !== false
      const ready = configured && draw
      const initial = ready ? 'pending' : 'skipped'
      job.stage = 'making'
      await this.patch(id, (production) => {
        production.stage = 'making'
        production.withImages = draw
        production.title = plan.title
        production.coverText = plan.coverText
        production.facts = plan.facts
        production.outline = plan.outline
        production.characters = plan.characters
        production.cover = { prompt: plan.cover, status: initial }
        production.images = plan.images.map(row => ({ ...row, status: initial }))
        production.shots = plan.shots.map(row => ({ ...row, status: initial }))
        if (!configured && draw) production.needsProvider = true
      })
```

</details>

**依据 6 · 源码核查**：[src/produce.js:273-296](https://github.com/woniuniuniu/dsh-media-desk/blob/d51464345705489b942bdcec242375ee3930c2b6/src/produce.js#L273-L296)

并发素材及最终卡片状态。

<details>
<summary>查看原文（24行）</summary>

```text
      const tasks = [writeArticle()]
      if (ready) {
        const targets = ['cover', ...plan.images.map((_, i) => `image:${i}`), ...plan.shots.map((_, i) => `shot:${i}`)]
        let next = 0
        const worker = async () => {
          while (next < targets.length && !signal.aborted) {
            const target = targets[next]
            next += 1
            await this.renderAsset(id, target, settings, signal)
          }
        }
        for (let i = 0; i < CONCURRENCY; i += 1) tasks.push(worker())
      }
      await Promise.all(tasks)
      if (signal.aborted) throw new Error('cancelled')

      await this.store.mutate('完成成稿', (draft) => {
        const target = draft.items.find(row => row.id === id)
        if (!target?.production) return draft
        target.production.status = 'done'
        target.production.stage = 'done'
        target.production.finishedAt = new Date().toISOString()
        if (['idea', 'outline'].includes(target.status)) target.status = target.scheduledAt ? 'ready' : 'draft'
        return draft
```

</details>

#### 缺口

- 未观察已发布插件的 Host 和模型兼容。
  **影响**：不能保证当前账号能实际调用所有提供方。
  **进一步探讨**：先使用无图合成卡片核对文字化结果。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 完成、生成失败与关停时怎样读回真实状态？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

作业完成仅说明编排收敛。策划错可回模板，文字错误会产生结构草稿并提示未连模型，单个图片的失败被记录在该资产，不阻断其他图片或整套任务的 done。取消使用控制器，并把未完成资产重置。重启遗留 running 记录会转失败或重置，用户需要重新发起，未看到按模型进度恢复。确认交接时应逐项读脚本和图片状态，连不上模型先明确使用结构稿还是继续等待。

#### 证据与依据

**依据 1 · 源码核查**：[src/produce.js:247-270](https://github.com/woniuniuniu/dsh-media-desk/blob/d51464345705489b942bdcec242375ee3930c2b6/src/produce.js#L247-L270)

文字服务失败使用结构草稿并提示。

<details>
<summary>查看原文（24行）</summary>

```text
      // 策划案定了之后，文章和所有画面同时开工
      const writeArticle = async () => {
        let engine = 'local'
        let notice = null
        let markdown = ''
        try {
          const prompts = articlePrompts(snapshot, item, settings.voice, plan)
          const result = await this.callText({ ...prompts, maxTokens: 6000, signal: AbortSignal.any([signal, AbortSignal.timeout(TEXT_TIMEOUT_MS)]), onText: (delta) => { job.text += delta } })
          markdown = result.text
          engine = result.model
          if (!markdown.trim()) throw new Error(tr('模型返回了空内容'))
        } catch (err) {
          if (signal.aborted) throw err
          markdown = fallbackArticle(snapshot, item)
          job.text = markdown
          notice = tr('没有连上文字模型，先给你一份结构草稿。可以到 DeepSeek Harness 设置里检查模型。')
        }
        const { article } = splitTitle(markdown, plan.title)
        await this.patch(id, (production) => {
          production.article = article
          production.aiArticle = article
          production.engine = engine
          production.notice = notice
        })
```

</details>

**依据 2 · 源码核查**：[src/produce.js:289-307](https://github.com/woniuniuniu/dsh-media-desk/blob/d51464345705489b942bdcec242375ee3930c2b6/src/produce.js#L289-L307)

主任务终态、取消及未完成资产回写。

<details>
<summary>查看原文（19行）</summary>

```text
      await this.store.mutate('完成成稿', (draft) => {
        const target = draft.items.find(row => row.id === id)
        if (!target?.production) return draft
        target.production.status = 'done'
        target.production.stage = 'done'
        target.production.finishedAt = new Date().toISOString()
        if (['idea', 'outline'].includes(target.status)) target.status = target.scheduledAt ? 'ready' : 'draft'
        return draft
      }, { undoable: false })
    } catch (err) {
      const cancelled = signal.aborted
      await this.patch(id, (production) => {
        production.status = cancelled ? 'cancelled' : 'failed'
        production.stage = 'done'
        production.error = cancelled ? null : err.message
        for (const asset of [production.cover, ...production.images ?? [], ...production.shots ?? []]) {
          if (asset && ['pending', 'running'].includes(asset.status)) asset.status = 'idle'
        }
      })
```

</details>

**依据 3 · 源码核查**：[src/produce.js:330-354](https://github.com/woniuniuniu/dsh-media-desk/blob/d51464345705489b942bdcec242375ee3930c2b6/src/produce.js#L330-L354)

图像实际落盘或单项失败。

<details>
<summary>查看原文（25行）</summary>

```text
      const asset = assetAt(production, target)
      if (!asset) return
      asset.status = 'running'
      asset.error = null
      prompt = fullPrompt(production, target, asset)
    })
    if (!prompt) return
    try {
      const { buffer, ext } = await this.generateWithRetry(settings.image, prompt, signal)
      const name = `${newId('g')}${ext}`
      await writeFile(join(this.store.filesDir, name), buffer)
      await this.patch(id, (production) => {
        const asset = assetAt(production, target)
        if (!asset) return
        asset.status = 'done'
        asset.src = `media-desk/files/${name}`
      })
    } catch (err) {
      if (signal?.aborted) return
      await this.patch(id, (production) => {
        const asset = assetAt(production, target)
        if (!asset) return
        asset.status = 'failed'
        asset.error = err.message
      })
```

</details>

**依据 4 · 源码核查**：[src/produce.js:374-395](https://github.com/woniuniuniu/dsh-media-desk/blob/d51464345705489b942bdcec242375ee3930c2b6/src/produce.js#L374-L395)

Host 恢复遗留的工作台状态，未重放作业。

<details>
<summary>查看原文（22行）</summary>

```text
  /** Host 重启后，把上次没做完的成稿都标成中断，卡片不会一直显示「正在成稿」。 */
  async settleAll() {
    const state = await this.store.read()
    for (const item of state.items) if (item.production?.status === 'running') await this.settle(item.id)
  }

  async settle(id) {
    const state = await this.store.read()
    const production = state.items.find(row => row.id === id)?.production
    if (!production || this.jobs.has(id)) return
    const stuck = !this.anyAssetActive(id) && [production.cover, ...production.images ?? [], ...production.shots ?? []].some(asset => asset?.status === 'running')
    if (production.status !== 'running' && !stuck) return
    await this.patch(id, (next) => {
      if (next.status === 'running') {
        next.status = 'failed'
        next.stage = 'done'
        next.error = tr('上次成稿被中断了，可以重新开始')
      }
      for (const asset of [next.cover, ...next.images ?? [], ...next.shots ?? []]) {
        if (asset && ['pending', 'running'].includes(asset.status)) asset.status = 'idle'
      }
    })
```

</details>

#### 缺口

- 未验证取消信号之外的远端模型或生图任务是否停止及费用是否继续。
  **影响**：关闭 UI 不能确认后台无外部支出。
  **进一步探讨**：仅在许可的测试服务中比对本地终态与实际请求。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 导出可否作为交接证据，怎样和人工流程比较？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

手工流程由作者自己按台词、分镜和图片目录交接，工作台提供一组明确文件。保存会先复制图与写文本；以前的 Markdown 手改内容可通过哈希比对后另存。图像复制与文本写入没有共同事务，Host 在导出结束才更新工作台路径和 hashes。遇写盘失败先检查文件夹，不能把没有回执视为没有部分产物。以单份合成脚本测手工与无图工作流的人工验收用时，逐项核事实、分镜、状态与最终文件。改进假设是在导出前冻结同版素材清单，写入后完整读回再确认，若误交付未降或恢复更慢，则沿用独立备份和手工清点。

#### 证据与依据

**依据 1 · 源码核查**：[src/export.js:54-77](https://github.com/woniuniuniu/dsh-media-desk/blob/d51464345705489b942bdcec242375ee3930c2b6/src/export.js#L54-L77)

分别写出各文件，手改文本以原哈希判断备份。

<details>
<summary>查看原文（24行）</summary>

```text
export async function saveProduction(production, { filesDir, exportDir, videoCover }) {
  // 英文界面用纯 ASCII 文件名，方便在别的系统和工具里打开
  const en = currentLang() === 'en'
  const names = en
    ? { cover: 'cover-original', videoCover: 'video-cover.jpg', figure: i => `figure-${i}`, shot: n => `shot-${n}`, script: 'script.md', board: 'storyboard.md' }
    : { cover: '封面原图', videoCover: '视频封面.jpg', figure: i => `配图${i}`, shot: n => `分镜${n}`, script: '脚本.md', board: '分镜脚本.md' }
  const target = production.savedPath || freeFolder(exportDir, production.title)
  await mkdir(target, { recursive: true })
  const files = []
  const hashes = {}
  const backups = []

  // 文件夹里的稿子和上次保存的不一样，说明在外面改过：先另存一份，再写新的
  const writeText = async (file, text) => {
    const path = join(target, file)
    const old = await readFile(path, 'utf8').catch(() => null)
    if (old !== null && old !== text && digest(old) !== production.savedHashes?.[file]) {
      const backup = `${file.slice(0, -extname(file).length)}.${en ? 'edited' : '手改备份'}-${stamp(new Date())}${extname(file)}`
      await rename(path, join(target, backup))
      backups.push(backup)
    }
    await writeFile(path, text)
    hashes[file] = digest(text)
    files.push(file)
```

</details>

**依据 2 · 源码核查**：[src/export.js:80-92](https://github.com/woniuniuniu/dsh-media-desk/blob/d51464345705489b942bdcec242375ee3930c2b6/src/export.js#L80-L92)

图片复制是独立步骤。

<details>
<summary>查看原文（13行）</summary>

```text
  const copy = async (asset, name) => {
    const match = /^media-desk\/files\/([\w.-]+)$/.exec(asset?.src ?? '')
    if (!match) return null
    const file = `${name}${extname(match[1])}`
    await copyFile(join(filesDir, match[1]), join(target, file))
    files.push(file)
    return file
  }

  const cover = await copy(production.cover, names.cover)
  if (videoCover) {
    await writeFile(join(target, names.videoCover), videoCover)
    files.push(names.videoCover)
```

</details>

**依据 3 · 源码核查**：[src/export.js:113-122](https://github.com/woniuniuniu/dsh-media-desk/blob/d51464345705489b942bdcec242375ee3930c2b6/src/export.js#L113-L122)

实际写稿和分镜脚本并返回文件清单。

<details>
<summary>查看原文（10行）</summary>

```text
  const article = `# ${production.title}\n\n${sections.join('\n')}${unplaced.join('')}\n`
  await writeText(names.script, article)

  if (shots.length) {
    const seconds = value => (value === undefined || value === null ? '' : en ? `${value}s` : `${value} 秒`)
    const rows = shots.map(({ shot, file }, i) => `| ${i + 1} | ${cell(shot.shot)} | ${seconds(shot.seconds)} | ${cell(shot.visual)} | ${cell(shot.voice)} | ${file ? `![](${file})` : ''} |`)
    const heading = en ? `# ${production.title}: storyboard\n\n| Shot | Size | Length | Visual | Voice-over | Frame |` : `# ${production.title}：分镜头脚本\n\n| 镜号 | 景别 | 时长 | 画面 | 口播 | 分镜图 |`
    await writeText(names.board, `${heading}\n| --- | --- | --- | --- | --- | --- |\n${rows.join('\n')}\n`)
  }
  return { path: target, files, hashes, backups }
```

</details>

**依据 4 · 源码核查**：[src/host.js:370-390](https://github.com/woniuniuniu/dsh-media-desk/blob/d51464345705489b942bdcec242375ee3930c2b6/src/host.js#L370-L390)

导出后才记录工作台的保存信息。

<details>
<summary>查看原文（21行）</summary>

```text
    case 'produce/save': {
      const settings = await desk.settings.read()
      const state = await store.read()
      const item = state.items.find(row => row.id === body.id)
      if (!item?.production?.article) return json(res, 400, { error: tr('还没有可以保存的成稿') })
      await store.read()
      // 视频封面由浏览器合成（画面叠大字），这里只接受 JPEG
      const match = /^data:image\/jpeg;base64,([A-Za-z0-9+/=]+)$/.exec(body.videoCover ?? '')
      const videoCover = match ? Buffer.from(match[1], 'base64') : null
      if (videoCover && !(videoCover[0] === 0xff && videoCover[1] === 0xd8)) return json(res, 400, { error: tr('封面不是有效的图片') })
      const saved = await saveProduction(item.production, { filesDir: store.filesDir, exportDir: resolveExportDir(settings.exportDir), videoCover })
      const next = await store.mutate('保存成稿', (draft) => {
        const target = draft.items.find(row => row.id === body.id)
        if (target?.production) {
          target.production.savedPath = saved.path
          target.production.savedHashes = saved.hashes
          target.production.savedAt = new Date().toISOString()
        }
        return draft
      }, { undoable: false })
      return json(res, 200, { ...saved, state: next })
```

</details>

#### 缺口

- 没有稿件质量、总人工成本或模型费用的对照。
  **影响**：应控制试用用途和外部请求。
  **进一步探讨**：在同一文本输入和交接清单下比较两条手工验收路径。

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
