# DSH B站子代理与通知

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[2c1759a](https://github.com/Yuuyuko-uu/dsh-bili-subagent/tree/2c1759a8d964cfea35dd50435991f81d48bc2362)

<!-- BEGIN META -->
[![GitHub ★ 123](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=123&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Yuuyuko-uu/dsh-bili-subagent) [![npm 30d 11,570](https://img.shields.io/static/v1?label=npm+30d&message=11%2C570&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-bili-subagent) [![最新发布 2026-12-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-bili-subagent)
<!-- END META -->

> **功能**：在 DSH 伙伴会话汇报公开内容和平台通知。

> **亮点**：新版在计数遗漏时按周期补查，通知与确认分开。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：通知送达、条目确认及平台动作需分别核验。[Q03](#research-q03)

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
  - [Q01 · 用伙伴汇报和手工翻通知有何区别？](#detail-section-11)
  - [Q02 · 新通知批次如何计入成功与重试？](#detail-section-12)
  - [Q03 · 怎样保留平台写操作和退出边界？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：希望减少翻看多个提醒页面的伙伴用户

由用户到平台打开内容、通知和评论。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 提醒 | 向 DSH 提供批量消息 | 需平台授权 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 与已授权平台 | 必需 | 会话接线和提醒 | 回原平台 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 观察 | 隔离会话只查回执 | 结果与平台可对照 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 持续 | 模型与平台用量 | 观察与复查 | 未量化 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 提醒 | 源码有补查与确认 | 重复和准确率未测 |

> **思考**：通知送达、条目确认及平台动作需分别核验。[Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：新版在计数遗漏时按周期补查，通知与确认分开。[Q01](#research-q01) [Q02](#research-q02)

通过宿主工具与定时检查驱动会话汇报，通知后才确认已处理提示。

<a id="detail-section-5"></a>

### 1.4 主要限制

通知送达、条目确认及平台动作需分别核验。[Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

经常通过 DSH 伙伴接收内容的用户，可在隔离会话先观察公开素材。相比手工翻多个平台提醒，可让插件归纳通知并记本次确认的范围。若出现重复、错对象或停用后仍新增通知，就回平台人工查看。 [Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定版本源码核查。现场运行、耗时、服务和成本未验证。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、index.js、lib/watch.mjs 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅研究固定组件与已引证的直接依赖。
- 下一步：选择公开素材和隔离会话，只观察内容与通知，保留人工打开平台核对。旧报告的用户授权条件仍适用，设置或子任务状态不等于平台写成功。核更新是否只降低漏报且未增加重复；如果混错对象、通知无法停止或原内容回查失败，则停用观察并回平台。

**分析版本**

- **仓库**：[Yuuyuko-uu/dsh-bili-subagent](https://github.com/Yuuyuko-uu/dsh-bili-subagent)
- **版本号**：1.0.5（[固定提交 2c1759a](https://github.com/Yuuyuko-uu/dsh-bili-subagent/tree/2c1759a8d964cfea35dd50435991f81d48bc2362)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

为缺失汇总和确认失败建立可重复通知样本。[Q03](#research-q03)

选择公开素材和隔离会话，只观察内容与通知，保留人工打开平台核对。旧报告的用户授权条件仍适用，设置或子任务状态不等于平台写成功。核更新是否只降低漏报且未增加重复；如果混错对象、通知无法停止或原内容回查失败，则停用观察并回平台。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 5 | 1849 | — | — | 31614 |
| .mjs | source | 13 | 1886 | 1398 | 390 | — |
| .js | source | 2 | 4351 | 3470 | 798 | — |
| .mjs | test | 7 | 762 | 647 | 39 | — |
| .md | test | 1 | 22 | — | — | 205 |

</details>

**活跃度**

[![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/Yuuyuko-uu/dsh-bili-subagent/issues?q=is%3Aissue+created%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Yuuyuko-uu/dsh-bili-subagent/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z)

暂未获取：Issue 未关闭。

统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在 DSH 伙伴会话汇报公开内容和平台通知。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 用伙伴汇报和手工翻通知有何区别？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

DSH 伙伴用户可把公开内容阅读交给子任务，伙伴在会话里总结；新版同时改进观看记录和通知检查。相对手工翻多处页面，新固定代码在摘要计数都为零时也按间隔复核提醒，但这只是主动查回执，来源数据不保证完整。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:15-20](https://github.com/Yuuyuko-uu/dsh-bili-subagent/blob/2c1759a8d964cfea35dd50435991f81d48bc2362/cordis.patch.yml#L15-L20)

根挂载。

```text
- insert:
    - id: bili-scroll
      name: dsh-bili-subagent
      config:
        # 真正的用户配置在插件自己的 config 里（设置页可改），这里只放默认值
        enabled: true
```

**依据 2 · 源码核查**：[index.js:885-896](https://github.com/Yuuyuko-uu/dsh-bili-subagent/blob/2c1759a8d964cfea35dd50435991f81d48bc2362/index.js#L885-L896)

宿主工具注册。

<details>
<summary>查看原文（12行）</summary>

```text
  const tool = (spec) => ctx.tools.register(defineTool({
    ...spec,
    output: textOutput,
    async execute(args, exec) { return safe(await spec.execute(args, exec)) },
  }))

  // 派一个子代理去刷 B 站（spawn 后端 + 可选模型），返回 { ok, report|error }
  // ⭐ 子代理的会话与记录**不由本插件清理**：留着还能回看当时刷了什么，也避免误伤别的会话。
  // ⭐ 这一轮「该发但还没发」的评论：没发评论就不让发私信（模型老跳过评论，只能硬约束）
  let pendingComment = null
  // ⭐ 0.8.5：现在「她自己看的」也会记一条笔记（卡片墙读的就是这些笔记）。
  //   但刷B站那一轮里，子代理会为**每条候选**调 bili_subtitle —— 那不能全记（会把墙刷满没挑中的）。
```

</details>

**依据 3 · 源码核查**：[lib/watch.mjs:79-94](https://github.com/Yuuyuko-uu/dsh-bili-subagent/blob/2c1759a8d964cfea35dd50435991f81d48bc2362/lib/watch.mjs#L79-L94)

新提醒巡检判据。

<details>
<summary>查看原文（16行）</summary>

```text
/**
 * ⭐ 1.0.5：**这一跳到底要不要去看 @ / 回复**。
 *
 * 用户报「动态收不到提醒」，根子在这里：以前只看 `at` 和 `recv_reply` 两个数，
 * 两个都是 0 就一个请求都不发。可 ① 动态那类的 @ / 回复不一定落进这两个计数；
 * ② 汇总本身会撒谎 —— 私信那次已经证过一次（chat 永远 0，列表里却有未读）。
 *
 * 所以：计数**几个一起看**（at / reply / recv_reply，任一有数就去），
 * 全都没有也不认死 —— 每 `全扫间隔` 硬扫一遍收件箱兜底。
 */
export function 要不要看提醒(数, { 上次全扫 = 0, now = Date.now(), 全扫间隔 = 10 * 60 * 1000 } = {}) {
  const 计数们 = ['at', 'reply', 'recv_reply'].map((k) => Number((数 && 数[k]) || 0))
  const 汇总有数 = 计数们.some((n) => n > 0)
  const 到全扫时间 = now - Number(上次全扫 || 0) >= 全扫间隔
  return { 汇总有数, 该全扫: !汇总有数 && 到全扫时间, 要跑: 汇总有数 || 到全扫时间 }
}
```

</details>

#### 缺口

- 真实提醒正确率未测
  **影响**：私信、提及和回复可能部分缺失
  **进一步探讨**：用离线样本分别比较汇总变化与列表回执

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 新通知批次如何计入成功与重试？

**研究主题**：功能与机制、工程质量与复用、依赖、兼容与流程

#### 完整回答

定时执行先刷新配置，停用、忙或未到时就跳过。检查失败加长下一次等待。通知批次有限额，只有交付函数报告可继续才尝试确认该批中的条目；超过上限或未通知的数据不视作确认。

#### 证据与依据

**依据 1 · 源码核查**：[lib/watch.mjs:72-76](https://github.com/Yuuyuko-uu/dsh-bili-subagent/blob/2c1759a8d964cfea35dd50435991f81d48bc2362/lib/watch.mjs#L72-L76)

有限批次与交付后确认。

```text
export async function deliverWatchBatch({ privateMessages, mentions, deliver, acknowledge }) {
  const batch = [...privateMessages, ...mentions].slice(0, 6)
  if (!batch.length || await deliver(batch) === false) return
  const sent = new Set(batch)
  await acknowledge(privateMessages.filter((x) => sent.has(x)), mentions.filter((x) => sent.has(x)))
```

**依据 2 · 源码核查**：[lib/watch.mjs:96-116](https://github.com/Yuuyuko-uu/dsh-bili-subagent/blob/2c1759a8d964cfea35dd50435991f81d48bc2362/lib/watch.mjs#L96-L116)

互斥和失败延期。

<details>
<summary>查看原文（21行）</summary>

```text
export function createWatchTick({ refresh, enabled, intervalMs, run, onError, now = Date.now }) {
  let busy = false
  let nextAt = 0
  return async () => {
    try {
      refresh()
      if (!enabled() || busy || now() < nextAt) return
      nextAt = now() + intervalMs()
      busy = true
      try {
        await run()
      } catch (error) {
        nextAt = now() + intervalMs() * 3
        onError(error)
      } finally {
        busy = false
      }
    } catch (error) {
      onError(error)
    }
  }
```

</details>

**依据 3 · 源码核查**：[index.js:2508-2515](https://github.com/Yuuyuko-uu/dsh-bili-subagent/blob/2c1759a8d964cfea35dd50435991f81d48bc2362/index.js#L2508-L2515)

宿主调用通知批次。

```text
    await deliverWatchBatch({
      privateMessages: 私信,
      mentions: 提醒,
      deliver: async (batch) => {
        const 递 = await 取目标会话('提醒')
        if (!递) return false
        await 递.agent.followup({
          id: randomUUID(),
```

#### 缺口

- SDK 投递与远端确认未测
  **影响**：一次成功函数返回不能证明用户收到了内容
  **进一步探讨**：模拟交付失败及确认失败，核下轮重复可能

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样保留平台写操作和退出边界？

**研究主题**：缺陷与关键质疑、采用判断、效果与总成本、新假设与验证

#### 完整回答

选择公开素材和隔离会话，只观察内容与通知，保留人工打开平台核对。旧报告的用户授权条件仍适用，设置或子任务状态不等于平台写成功。核更新是否只降低漏报且未增加重复；如果混错对象、通知无法停止或原内容回查失败，则停用观察并回平台。

#### 证据与依据

**依据 1 · 源码核查**：[lib/watch.mjs:72-76](https://github.com/Yuuyuko-uu/dsh-bili-subagent/blob/2c1759a8d964cfea35dd50435991f81d48bc2362/lib/watch.mjs#L72-L76)

通知与确认分开。

```text
export async function deliverWatchBatch({ privateMessages, mentions, deliver, acknowledge }) {
  const batch = [...privateMessages, ...mentions].slice(0, 6)
  if (!batch.length || await deliver(batch) === false) return
  const sent = new Set(batch)
  await acknowledge(privateMessages.filter((x) => sent.has(x)), mentions.filter((x) => sent.has(x)))
```

**依据 2 · 源码核查**：[lib/watch.mjs:96-112](https://github.com/Yuuyuko-uu/dsh-bili-subagent/blob/2c1759a8d964cfea35dd50435991f81d48bc2362/lib/watch.mjs#L96-L112)

停用后不继续执行新 tick。

<details>
<summary>查看原文（17行）</summary>

```text
export function createWatchTick({ refresh, enabled, intervalMs, run, onError, now = Date.now }) {
  let busy = false
  let nextAt = 0
  return async () => {
    try {
      refresh()
      if (!enabled() || busy || now() < nextAt) return
      nextAt = now() + intervalMs()
      busy = true
      try {
        await run()
      } catch (error) {
        nextAt = now() + intervalMs() * 3
        onError(error)
      } finally {
        busy = false
      }
```

</details>

#### 缺口

- 停用与已在途任务、平台动作各终态未测
  **影响**：误报可能导致重复操作
  **进一步探讨**：模拟同一条目先完成、后确认失败，再切换停用并核已有任务

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
