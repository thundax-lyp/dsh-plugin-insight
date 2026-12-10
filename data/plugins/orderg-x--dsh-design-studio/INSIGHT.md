# DSH Design Studio

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[21e01de](https://github.com/OrderG-X/dsh-design-studio/tree/21e01de94507e567fb7c4884bfea8a92d79f7322)

<!-- BEGIN META -->
[![GitHub ★ 295](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=295&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/OrderG-X/dsh-design-studio) [![npm 30d 22,677](https://img.shields.io/static/v1?label=npm+30d&message=22%2C677&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-design-studio) [![最新发布 2026-12-09](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-09&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-design-studio)
<!-- END META -->

> **功能**：DSH 右侧工作台提供页面预览、模板试用和设计编辑。

> **亮点**：更新新增会话级入口控制和连续模板试用返回，并保留实际源文件编辑入口。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

> **主要限制**：回去看原设计、关闭预览与撤销实际文件变更分别验证。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 设计台怎么在不同会话启停？](#detail-section-11)
  - [Q02 · 模板试用如何回到原设计并保留？](#detail-section-12)
  - [Q03 · 屏内预览、源文件和工作区各有什么边界？](#detail-section-13)
  - [Q04 · 怎样验证收益及撤回？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：开发者与模型协作修改自有页面时，希望更快核对当前屏幕和落盘变更。

以编辑器加浏览器实时看页面，在会话中手工标明对象。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 会话开关 | 控制设计工作台介入 | 需核对各宿主会话接口 |
| 模板试用 | 探索设计并可返回原目标 | 切视图不自动撤销文件 |
| 文件预览与编辑 | 核对页面和样式 | 路径权限及修改需核查 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH、Web 和槽位 | 工作台需要 | 显示和接线 | 回普通编辑器 |
| 自有工作区及本地项目 | 编辑需要 | 保存修改 | 只看预览 |
| 适用浏览器 | 演示和设备框需要 | 渲染反馈 | 手工比对 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 选择 | 开发者开随意可删项目 | 确认工作区和当前屏 |
| 修改 | 反馈一处明确变化 | 读回源文件和预览 |
| 撤回 | 退出或回原设计 | 检查会话、文件和服务 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 浏览器及隔离副本 | 核对入口与路径 | 未测 |
| 持续 | 渲染和模型 | 回查变更和资源 | 费用未知 |
| 退出 | 保留原代码 | 确认状态及残留 | 未演练 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 协作反馈 | 在会话内看目标 | 错页率 |
| 模板试用 | 保留原目标并可显式保留 | 临时文件退出 |
| 预览关闭 | 清理相关会话服务 | 实际环境兼容 |

> **思考**：回去看原设计、关闭预览与撤销实际文件变更分别验证。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：更新新增会话级入口控制和连续模板试用返回，并保留实际源文件编辑入口。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

模型工具、模板视图和写入各有条件。代表 CSS 约束不扩大到其他能力。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

回去看原设计、关闭预览与撤销实际文件变更分别验证。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先用一个自有隔离页面验证开关、当前目标和退出。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

对照旧正式研究和固定新版主路径；未跑宿主、页面及发布。

- 已检查：作者 README、包清单、源码路径 lib/index.js、lib/tool.js、lib/client.js、CHANGELOG.md、lib/tweaks.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包 2.7.0 的工作台主路径，参照最后成功旧报告；未运行，也未展开所有模板和交接模式。
- 下一步：隔离样例进行一次新建、试用返回、定向更改和停用，逐项核对结果。

**分析版本**

- **仓库**：[OrderG-X/dsh-design-studio](https://github.com/OrderG-X/dsh-design-studio)
- **版本号**：2.7.0（[固定提交 21e01de](https://github.com/OrderG-X/dsh-design-studio/tree/21e01de94507e567fb7c4884bfea8a92d79f7322)）
- **版本日期**：2026-12-09（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

屏幕选择和会话开关可能减少错页及无关交互，真实成本需要对照。[Q04](#research-q04)

隔离样例进行一次新建、试用返回、定向更改和停用，逐项核对结果。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 11 | 8947 | 8407 | 502 | — |
| .md | source | 35 | 4445 | — | — | 114712 |
| .js | source | 72 | 61002 | 53201 | 6941 | — |
| .mjs | example | 1 | 45 | 40 | 7 | — |
| .mjs | test | 46 | 21312 | 18786 | 2349 | — |

</details>

**活跃度**

[![Issue 未关闭 5](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=5&color=737b86&logo=github)](https://github.com/OrderG-X/dsh-design-studio/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 25](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=25&color=737b86&logo=github)](https://github.com/OrderG-X/dsh-design-studio/issues?q=is%3Aissue+created%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z) [![近30天关闭 23](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=23&color=737b86&logo=github)](https://github.com/OrderG-X/dsh-design-studio/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查新版会话开关、试用模板和真实编辑边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 设计台怎么在不同会话启停？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

开发者可以对用户自己提供的设计调整一个屏幕，并留在同一会话看到预览。固定新版根宿主安装会话状态提供器，模型工具注册时按会话判断，执行时再次验证。宿主预处理也检查状态再读设计内容。会话关闭可减少无关工作台行为；来源不明的调用上下文仍需按宿主实测，不能算普遍节省模型费用。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:297-309](https://github.com/OrderG-X/dsh-design-studio/blob/21e01de94507e567fb7c4884bfea8a92d79f7322/lib/index.js#L297-L309)

开关接到宿主状态。

<details>
<summary>查看原文（13行）</summary>

```text
export function apply(ctx) {
  const log = (e) => {
    try { ctx.logger.warn(`dsh-design-studio: ${e && e.message ? e.message : e}`) } catch { /* 没 logger 就算了 */ }
  }
  const disabledStore = createDisabledStore(DISABLED_DIR, log)
  ctx.effect(() => {
    studio.isEnabled = disabledStore.isEnabled
    studio.setEnabled = disabledStore.setEnabled
    return () => {
      if (studio.isEnabled === disabledStore.isEnabled) studio.isEnabled = () => true
      if (studio.setEnabled === disabledStore.setEnabled) studio.setEnabled = null
    }
  }, 'dsh-design-studio: session toggle')
```

</details>

**依据 2 · 源码核查**：[lib/tool.js:10-35](https://github.com/OrderG-X/dsh-design-studio/blob/21e01de94507e567fb7c4884bfea8a92d79f7322/lib/tool.js#L10-L35)

模型可见和执行均有条件。

<details>
<summary>查看原文（26行）</summary>

```text
export function apply(ctx) {
  const opts = { when: (c) => studio.isEnabled(c && c.agent && c.agent.session && c.agent.session.id) }
  const reg = (tool, withCtx = false) => ctx.tools.register({
    ...tool,
    execute: (args, exec) => {
      const sid = exec && exec.agent && exec.agent.session && exec.agent.session.id
      if (sid && !studio.isEnabled(sid)) {
        throw new Error('当前会话已关闭设计工作台，如需使用请先在输入框左下角重新打开「设计台」开关')
      }
      return withCtx ? tool.execute(args, exec, ctx) : tool.execute(args, exec)
    },
  }, opts)
  reg(previewTool)
  reg(readDesignChangesTool)
  // 截的图要存进 DSH 的附件库（ctx.get('attachments')），把这一行的 ctx 带进去
  reg(checkTool, true)
  reg(lookTool, true)
  reg(systemTool, true)
  reg(handoffTool, true)
  reg(compareTool, true)
  reg(photoTool)
  reg(findIconsTool)
  reg(useIconsTool)
  reg(fontTool)
  reg(styleTool)
  reg(frameTool, true)
```

</details>

**依据 3 · 源码核查**：[lib/index.js:2326-2341](https://github.com/OrderG-X/dsh-design-studio/blob/21e01de94507e567fb7c4884bfea8a92d79f7322/lib/index.js#L2326-L2341)

消息预处理检查当前会话。

<details>
<summary>查看原文（16行）</summary>

```text
    ctx.on('agent/pre-step', async (payload, next) => {
      const decision = typeof next === 'function' ? await next() : undefined
      try {
        if (!decision || decision.kind !== 'enter' || !Array.isArray(decision.messages) || (payload && payload.signal && payload.signal.aborted)) return decision
        const id = payload && payload.agent && payload.agent.session && payload.agent.session.id
        if (!id) return decision
        const sid = String(id)
        if (!disabledStore.isEnabled(sid)) return decision
        const user = latestUser(decision.messages)
        if (!user || startsNewDesign(user)) return decision
        const lang = langOf(decision.messages)
        const snap = await modelSnapshot(sid)
        const key = designKey(snap.target)
        if (!key || !relevantDesign(user, snap, decision.messages)) return decision
        promoteDesign(snap.target)
        const edits = tracker.unreadEdits(sid).slice(0, 20)
```

</details>

#### 缺口

- 未同时跑两个实际 DSH 会话。
  **影响**：无法验证用户关闭后的全链状态。
  **进一步探讨**：对照两个无敏会话分别开启关闭。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 模板试用如何回到原设计并保留？

**研究主题**：功能与机制、贡献与相对优势、缺陷与关键质疑

#### 完整回答

新版区分浏览、切到试用目标和保留。客户端在连续试用中延续之前保存的原目标，返回时重新打开该地址；保留触发独立 works 操作并清掉相应返回状态。试用可产生实际目录或文件，返回设计只是切视图，不能推断临时文件自动删除。实际编辑变更可触发 promoteDesign，将草稿变更进入正式状态。

#### 证据与依据

**依据 1 · 源码核查**：[lib/client.js:23237-23265](https://github.com/OrderG-X/dsh-design-studio/blob/21e01de94507e567fb7c4884bfea8a92d79f7322/lib/client.js#L23237-L23265)

连续试用保留原目标及显式保留。

<details>
<summary>查看原文（29行）</summary>

```text
        }
        setEditing(false)
        homeAway()
        if (pane === 'zip' || pane === 'pack' || pane === 'share') { setPane(''); setZipIssues(null) }
        if (poll && d.snap) { poll.set(d.snap); poll.kick() }
        const tt = d.title || {}
        // 试用：记住原设计（连着试好几套时一直记最早那个正式的，不等下一次轮询回写 st.trial），顶栏常驻「返回原设计」
        if (d.trial) setTrialPrev((p) => (p && p.previous ? { ...p, dir: d.dir, seen: false } : previous ? { previous, dir: d.dir, seen: false } : null))
        else setTrialPrev(null)
        const acts = [d.trial ? { label: t('trialKeep'), run: () => keepTrial(d.dir) } : null,
          previous ? { label: t('prevDesign'), run: () => openTarget(sid, previous).catch(er => sayErr(er.message)) } : null].filter(Boolean)
        say(t(d.trial ? 'tplTrying' : 'zipOpened', { name: (t('lang') === 'en' ? tt.en || tt.zh : tt.zh || tt.en) || baseName(d.dir) }), acts.length ? acts : null)
        return true
      }
      // 试用的模板转正（进「我的 › 设计」和首页最近设计）：dir 不给就是正在看的这套
      function trialKept() { hwStore.bump(); if (poll) poll.kick() }
      async function keepTrial(dir) {
        const where = dir || (fileTarget ? (st.target.directory ? st.target.root : st.target.file) : '')
        if (!where) return false
        try {
          await post('works', { op: 'keep', dir: where })
          trialKept()
          if (!dir || (trialPrev && trialPrev.dir === dir)) setTrialPrev(null)
          say(t('trialKept'))
          return true
        } catch (er) {
          sayErr(t('libFail', { msg: er.message }))
          return false
        }
```

</details>

**依据 2 · 源码核查**：[lib/client.js:22814-22821](https://github.com/OrderG-X/dsh-design-studio/blob/21e01de94507e567fb7c4884bfea8a92d79f7322/lib/client.js#L22814-L22821)

返回时重新打开原目标。

```text
              away: route !== 'canvas', onBack: () => goCanvas(), trial: !!st?.trial, onKeep: () => keepTrial(),
              recent: recentProj, onSwitch: w => openHomeWork(w, null, false), onNew: openNew, onZip: () => pickZip(),
            }) : null,
          // 试用模板：项目页签右边常驻「返回原设计」（试用前开着别的设计才有）和「保留」，不用去菜单里找
          !addr && url && onCanvasView && st?.trial ? h(TrialBar, { key: 'trial', t, prev: trialPrev && trialPrev.previous,
            onBack: () => { const p = trialPrev && trialPrev.previous; if (p) openTarget(sid, p).catch((er) => sayErr(er.message)) },
            onKeep: () => keepTrial() }) : null,
          !addr && url ? h('i', { key: 'div', className: 'dd-tdiv', 'aria-hidden': true }) : null,
```

**依据 3 · 源码核查**：[lib/index.js:1211-1224](https://github.com/OrderG-X/dsh-design-studio/blob/21e01de94507e567fb7c4884bfea8a92d79f7322/lib/index.js#L1211-L1224)

保存真实变化触发提升。

<details>
<summary>查看原文（14行）</summary>

```text
    try {
      const result = (!body.selection || Object.keys(patch).length)
        ? await tracker.setView(session, { ...patch, targetKey: body.targetKey, requestId: body.requestId }) : null
      const after = tracker.snapshot(session)
      if (patch.focus) designSelection.delete(session)
      if (body.selection || patch.settings?.page) selectDesignScreen(session, after,
        body.selection?.targetKey || body.selection?.target || body.targetKey || patch.settings?.target,
        body.selection?.screen ?? patch.settings?.page)
      if (result?.change) promoteDesign(after.target)
      const enabled = disabledStore.isEnabled(session)
      const afterWithToggle = { ...after, enabled }
      json(res, 200, { ...afterWithToggle, ok: true, ...(result?.change ? { change: result.change, state: afterWithToggle } : {}), ...annotsField(session), pub: pub.status(session, { brief: true }) })
    } catch (e) {
      json(res, 400, { ok: false, reason: e.code || 'changed', error: e.message })
```

</details>

**依据 4 · 作者声明**：[CHANGELOG.md:67-80](https://github.com/OrderG-X/dsh-design-studio/blob/21e01de94507e567fb7c4884bfea8a92d79f7322/CHANGELOG.md#L67-L80)

作者说明模板试用的三段行为。

<details>
<summary>查看原文（14行）</summary>

```text

**一条常驻顶栏平级导航、模板三步试用流与存放位置可控、排版级样式面板、微交互组件增至 157 / Unified Top Bar, 3-Step Template Trial Flow, Typography-Grade StylePanel & 157 Components**

- **一条常驻顶栏平级切换 + 卡片视觉统一**：
  - 去掉盖在画布上的全屏首页弹层与双顶栏跳动；`[当前项目]` 与 `[首页 / 素材库 / 我的]` 留在同一条 52px 顶栏平级切换（画布上毛玻璃浮顶、浏览页实底，点项目页签直接回画布），360 / 560 / 640 / 1000 宽窄屏全适配且图标清晰可见。
  - 首页、素材库与「我的 › 设计」统一圆角卡片外框，类型、页数、时间/行业拆为小圆角标签框，扫一眼更利落；多屏封面截图失败时服务端直接回退市场封面 Buffer，彻底杜绝裂图。
- **模板三步开始 + 试用态 + 存放位置可控**：
  - 浏览（去「精选」角标与卡片直接安装）→ 快速预览 / 详情 → 点「用这个开始」落地；支持动态两级筛选菜单（浅/深色、行业、风格）和窄侧栏自适应两行搜索栏。
  - 新建与模板预览均明确展示「存到：当前项目（xxx）/ 默认（DSH 设计）」，支持每套模板独立自定义目录（含桌面文件夹选择器、相对路径与 `~` 展开，路径非法留在预览不丢状态）。
  - 用模板开始后默认进入「试用」态：首屏即带沙盒、不污染首页「最近设计」、不往聊天输入框塞提示词；在「我的 › 设计 › 试过的模板」或顶栏/通知条一键「保留」，真正改文件或让 AI 修改当前设计时自动转正。
- **排版级 StylePanel（Wave 2）**：扩展至 27 项样式属性、5 大分组（文字 / 颜色 / 间距 / 边框与阴影 / 布局与尺寸），支持本页 `<style>` 规则改写、单行还原与选中操作条直接进入。
- **组件库扩充至 157 个（Wave 3）**：新增 25 个 MIT 旗舰微交互与动效背景组件（132 → 157），新增 `bg`（背景）分类并补齐深浅双主题预览。

---
```

</details>

#### 缺口

- 未核对视图返回与真实磁盘残留。
  **影响**：切回原设计仍需复核作品目录。
  **进一步探讨**：连续试两个模板并检查返回及留存。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 屏内预览、源文件和工作区各有什么边界？

**研究主题**：工程质量与复用、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

舞台和设备框为页面预览，并不验证真机。调整外观变量的代表路径只选条件匹配的 CSS 文件，文件必须是普通文件且解析路径在设计根下；同一检查不能直接外推到所有其他写入或子路径。关闭预览会移除跟踪和选择并停止相应手机服务与发布状态，已写文件要独立核对。已有工程可以直接编辑，按会话禁用设计台有助于控制额外行为。

#### 证据与依据

**依据 1 · 源码核查**：[lib/tweaks.js:280-299](https://github.com/OrderG-X/dsh-design-studio/blob/21e01de94507e567fb7c4884bfea8a92d79f7322/lib/tweaks.js#L280-L299)

代表 CSS 路径过滤。

<details>
<summary>查看原文（20行）</summary>

```text
/**
 * 试穿风格（2.0）只写进页面真正用的那几份公共样式表：相对路径（可以在子目录里），.css、设计目录里自己的普通文件（不跟软链接）。
 * 别的屏自己 <style> 里的同名变量、别的样式表都不动。不合格的丢掉
 */
export function onlyCss(root, realRoot, list, max = 8) {
  if (!Array.isArray(list)) return null
  const out = []
  for (const x of list.slice(0, max)) {
    const rel = String(x || '').replace(/\\/g, '/').replace(/^\/+/, '')
    if (!rel || !/\.css$/i.test(rel) || rel.split('/').some((p) => !p || p === '.' || p === '..' || p.startsWith('.'))) continue
    const abs = path.join(root, rel)
    try {
      if (!fs.lstatSync(abs).isFile()) continue
      const real = fs.realpathSync(abs)
      if (!real.startsWith(realRoot + path.sep)) continue
      // 路上的每一层也不能是软链接（realpath 已经在里面，再看一眼文件自己不是链接就够了）
    } catch { continue }
    if (!out.includes(rel)) out.push(rel)
  }
  return out
```

</details>

**依据 2 · 源码核查**：[lib/index.js:1228-1239](https://github.com/OrderG-X/dsh-design-studio/blob/21e01de94507e567fb7c4884bfea8a92d79f7322/lib/index.js#L1228-L1239)

关闭时清除预览状态和服务。

<details>
<summary>查看原文（12行）</summary>

```text
  async function closeRoute(req, res) {
    if (!admit(req, res)) return
    if (req.method !== 'POST') return json(res, 405, { error: 'method not allowed' })
    let body
    try { body = await readBody(req) } catch (e) { return json(res, 400, { error: e.message }) }
    const session = String(body.session || '')
    tracker.clear(session)
    designSelection.delete(session)
    phone.stop(session)
    pub.stop(session)
    json(res, 200, { ...tracker.snapshot(session), enabled: disabledStore.isEnabled(session) })
  }
```

</details>

**依据 3 · 作者声明**：[CHANGELOG.md:19-27](https://github.com/OrderG-X/dsh-design-studio/blob/21e01de94507e567fb7c4884bfea8a92d79f7322/CHANGELOG.md#L19-L27)

作者公开的舞台、设备框和动效变化。

```text
  - 移除顶栏紫蓝渐变、四角星 Logo、彩虹分段标签与青色霓虹发光，全站换装单色取景框 Logo 与精工浮起中性滑块，并补齐亮暗主题对比度与焦点环无障碍细节。
  - 快速预览与全页详情头部增加吸顶 `< 返回` / `×` 控制条且避开底部「输入消息」条遮挡；进入模板试用态时顶栏常驻 `← 返回原设计` 与 `✓ 保留`（连续试用不再覆盖原设计）。
- **真尺寸零滚轮舞台 + 真机外框 + 一键全屏**：
  - 桌面端预览按作品真实 `size` 自动缩放适配舞台，App 预览自动套上钛金属灵动岛与 Home Indicator 仿真机框，画幅预设补齐 iPhone 16 / 16 Pro / 16 Pro Max；支持右上角一键全屏（同步随侧栏宽度伸缩，隔离全屏键盘焦点并收口浮层层级）。
- **原生 iOS 屏内演示动效**：
  - 演示模式只保留一台静止手机壳，屏内原生支持 iOS 推屏视差（380ms + 旧屏左移压暗）、退屏反滑、底栏 Tab 淡入切换与按钮独立按压回弹；收紧 `picker.js` 的 Tab 识别，避免误将普通顶部导航/页脚判为 Tab 切页，并补齐慢网/快切竞态与减少动效（`prefers-reduced-motion`）兜底。
- **组件库增至 168 个 + 设计规范升级**：
  - 新增 11 个离线可交互组件（157 → 168）：10 个 MIT `ui-moments` 触感微交互（Bloom Toggle / Breath Orb / Elastic String / Jelly Cube / Magnet Grid / Merge Drops / Notch Slider / Pull Cord Lamp / Ripple Pad / Scrub Wave）与 1 个原生 iOS 液态悬浮胶囊底栏（`ios-pill-tabbar`）。
  - 升级内置 `ui-design` 技能规范：`app.md` 确立默认原生 iOS 旗舰质感与 ≥ 4.5:1 对比度基准，`craft.md` 将去 AI 味细化为硬禁项与直接替换手法（同时为特种风格卡和专项形态保留边界）。
```

#### 缺口

- 未运行真实浏览器、移动端、改写及恢复。
  **影响**：视觉结果或服务状态不能代替源文件检查。
  **进一步探讨**：在自有隔离项目核对预览、路径与停用。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样验证收益及撤回？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

需要反复和模型对齐页面修改的开发者可用独立样例项目选择一处目标，并和普通编辑器加浏览器相比。分别记录目标定位时间、保存产物、错误页面、返工及实际关闭效果。若只改已有代码、预览指向别处或占用超过收益，回普通编辑器与现有预览。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:1211-1239](https://github.com/OrderG-X/dsh-design-studio/blob/21e01de94507e567fb7c4884bfea8a92d79f7322/lib/index.js#L1211-L1239)

选择、保存与关闭各有路径。

<details>
<summary>查看原文（29行）</summary>

```text
    try {
      const result = (!body.selection || Object.keys(patch).length)
        ? await tracker.setView(session, { ...patch, targetKey: body.targetKey, requestId: body.requestId }) : null
      const after = tracker.snapshot(session)
      if (patch.focus) designSelection.delete(session)
      if (body.selection || patch.settings?.page) selectDesignScreen(session, after,
        body.selection?.targetKey || body.selection?.target || body.targetKey || patch.settings?.target,
        body.selection?.screen ?? patch.settings?.page)
      if (result?.change) promoteDesign(after.target)
      const enabled = disabledStore.isEnabled(session)
      const afterWithToggle = { ...after, enabled }
      json(res, 200, { ...afterWithToggle, ok: true, ...(result?.change ? { change: result.change, state: afterWithToggle } : {}), ...annotsField(session), pub: pub.status(session, { brief: true }) })
    } catch (e) {
      json(res, 400, { ok: false, reason: e.code || 'changed', error: e.message })
    }
  }

  async function closeRoute(req, res) {
    if (!admit(req, res)) return
    if (req.method !== 'POST') return json(res, 405, { error: 'method not allowed' })
    let body
    try { body = await readBody(req) } catch (e) { return json(res, 400, { error: e.message }) }
    const session = String(body.session || '')
    tracker.clear(session)
    designSelection.delete(session)
    phone.stop(session)
    pub.stop(session)
    json(res, 200, { ...tracker.snapshot(session), enabled: disabledStore.isEnabled(session) })
  }
```

</details>

**依据 2 · 源码核查**：[lib/tool.js:10-25](https://github.com/OrderG-X/dsh-design-studio/blob/21e01de94507e567fb7c4884bfea8a92d79f7322/lib/tool.js#L10-L25)

可以分会话观察工具状态。

<details>
<summary>查看原文（16行）</summary>

```text
export function apply(ctx) {
  const opts = { when: (c) => studio.isEnabled(c && c.agent && c.agent.session && c.agent.session.id) }
  const reg = (tool, withCtx = false) => ctx.tools.register({
    ...tool,
    execute: (args, exec) => {
      const sid = exec && exec.agent && exec.agent.session && exec.agent.session.id
      if (sid && !studio.isEnabled(sid)) {
        throw new Error('当前会话已关闭设计工作台，如需使用请先在输入框左下角重新打开「设计台」开关')
      }
      return withCtx ? tool.execute(args, exec, ctx) : tool.execute(args, exec)
    },
  }, opts)
  reg(previewTool)
  reg(readDesignChangesTool)
  // 截的图要存进 DSH 的附件库（ctx.get('attachments')），把这一行的 ctx 带进去
  reg(checkTool, true)
```

</details>

**依据 3 · 源码核查**：[lib/client.js:23248-23265](https://github.com/OrderG-X/dsh-design-studio/blob/21e01de94507e567fb7c4884bfea8a92d79f7322/lib/client.js#L23248-L23265)

可比较保留与返回。

<details>
<summary>查看原文（18行）</summary>

```text
        say(t(d.trial ? 'tplTrying' : 'zipOpened', { name: (t('lang') === 'en' ? tt.en || tt.zh : tt.zh || tt.en) || baseName(d.dir) }), acts.length ? acts : null)
        return true
      }
      // 试用的模板转正（进「我的 › 设计」和首页最近设计）：dir 不给就是正在看的这套
      function trialKept() { hwStore.bump(); if (poll) poll.kick() }
      async function keepTrial(dir) {
        const where = dir || (fileTarget ? (st.target.directory ? st.target.root : st.target.file) : '')
        if (!where) return false
        try {
          await post('works', { op: 'keep', dir: where })
          trialKept()
          if (!dir || (trialPrev && trialPrev.dir === dir)) setTrialPrev(null)
          say(t('trialKept'))
          return true
        } catch (er) {
          sayErr(t('libFail', { msg: er.message }))
          return false
        }
```

</details>

#### 缺口

- 没有真实误改率、工时或资源比较。
  **影响**：使用者未必从画布获益。
  **进一步探讨**：用一屏一项改动进行对照。

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
