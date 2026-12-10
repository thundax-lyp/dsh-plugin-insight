# 刷抖音

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)

源码版本：[0b985e2](https://github.com/NEWJO123/dsh-douyin-scroll/tree/0b985e27faf456ce6d7df6addfb3ff8193e5c11d)

<!-- BEGIN META -->
[![GitHub ★ 87](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=87&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/NEWJO123/dsh-douyin-scroll)
<!-- END META -->

> **功能**：在 DSH 设置页查看基于文案、互动和部分评论筛出的抖音候选，并按时段汇总报告。

> **亮点**：[Q01](#research-q01) 和 [Q04](#research-q04) 支持的增量是把候选、判断证据、推荐和轮次状态放进 DSH 可查的报告。

> **主要限制**：[Q02](#research-q02) 已启动即会标记窗口用过，[Q03](#research-q03) 依赖外部登录和文本证据，缺失与执行失败会制约日报价值。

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
  - [Q01 · 视频候选怎样进入 DSH 的可浏览报告？](#detail-section-11)
  - [Q02 · 时段任务如何判断该跑、已跑和跳过？](#detail-section-12)
  - [Q03 · 正式使用依赖什么，输出质量在哪里受限？](#detail-section-13)
  - [Q04 · 怎样判断日报值得纳入日常工作？](#detail-section-14)
  - [Q05 · 证据不足时降低排序能否减少无效点击？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：希望以简短日报压缩推荐流浏览时间，愿意自行确认候选与原视频是否相符。

直接浏览推荐流并自行收藏有价值的内容。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

#### 可用能力

| 能力 | 用途 | 边界 |
| --- | --- | --- |
| 候选证据 | 汇总结构化视频信息和部分评论 | 缺第一手画面与声音 |
| 定时 | 工作日和可跨午夜时段 | 受登录、额度和宿主运行约束 |
| 报告 | 查看当天结果或最近一轮 | 质量和省时未测 |

**流程与依赖**

#### 启动与依赖

| 条件 | 用途 | 缺失时 |
| --- | --- | --- |
| DSH Web、Node 及 Python 环境 | 宿主入口与采集依赖 | 报告无法按该路径运行 |
| 模型及独立 profile | 生成建议和本轮结果 | 无法完成判断 |
| 外部平台访问与本地登录态 | 获取账号可见候选 | 自动轮次跳过或采集失败 |

#### 启动步骤

| 步骤 | 动作 | 验收 |
| --- | --- | --- |
| 设范围 | 先校验离线样本 | 候选和证据来源可追溯 |
| 读报告 | 核对本轮状态及排序理由 | 区分空结果和失败 |
| 验收 | 人工对照前三条与源内容 | 记录命中与耗时 |

**效果与成本**

#### 成本

| 阶段 | 资源 | 人工与未知 |
| --- | --- | --- |
| 首次 | DSH、独立环境与状态目录 | 环境设置及依赖核对 |
| 持续 | 本地运行、外部网络与模型费用 | 复核推荐与登录状态 |
| 退出 | 可独立读取 Markdown | 单独管理本地记录与凭据 |

#### 效果

| 效果 | 已有依据 | 未知 |
| --- | --- | --- |
| 候选筛查 | 压缩文案、互动比和部分评论 | 真实命中和漏荐率 |
| 定时日报 | 运行状态、日期与最近报告读取 | 跨日和重启恢复表现 |

> **思考**：[Q02](#research-q02) 已启动即会标记窗口用过，[Q03](#research-q03) 依赖外部登录和文本证据，缺失与执行失败会制约日报价值。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 和 [Q04](#research-q04) 支持的增量是把候选、判断证据、推荐和轮次状态放进 DSH 可查的报告。

[Q02](#research-q02) 用本地开始日期计算跨午夜时段，校验重叠和映射已经消费的设置窗口，[Q04](#research-q04) 将运行轮次与按日 Markdown 分开读取。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 已启动即会标记窗口用过，[Q03](#research-q03) 依赖外部登录和文本证据，缺失与执行失败会制约日报价值。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 观察离线样本的命中率与浏览工时。在核实服务和身份条件前，建议以现有信息流作为实际浏览入口。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查固定源码的宿主入口、推荐证据、跨日时段和报告读取。实际平台行为与质量未测。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、client.js、index.js、lib/schedule.mjs、package.json、README.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 DSH 源码审阅涵盖设置、采集证据、定时、报告与外部依赖。未安装、登录、联网执行、观察真实报告或评估消息发送行为。
- 下一步：离线对照候选与报告，模拟跨日窗口和任务失败，再按固定人工偏好测量推荐命中与阅读耗时。

**分析版本**

- **仓库**：[NEWJO123/dsh-douyin-scroll](https://github.com/NEWJO123/dsh-douyin-scroll)
- **版本号**：0.7.10（[固定提交 0b985e2](https://github.com/NEWJO123/dsh-douyin-scroll/tree/0b985e27faf456ce6d7df6addfb3ff8193e5c11d)）
- **版本日期**：2026-11-25（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 提出在报告中展示证据完整度并比较前三项命中率和漏荐。

离线对照候选与报告，模拟跨日窗口和任务失败，再按固定人工偏好测量推荐命中与阅读耗时。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 27 | 4522 | — | — | 62103 |
| .mjs | source | 53 | 13414 | 10101 | 2743 | — |
| .js | source | 2 | 8515 | 6491 | 1901 | — |
| .mjs | test | 5 | 1064 | 987 | 23 | — |
| .cjs | source | 3 | 434 | 312 | 97 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/NEWJO123/dsh-douyin-scroll/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=3&color=737b86&logo=github)](https://github.com/NEWJO123/dsh-douyin-scroll/issues?q=is%3Aissue+created%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z) [![近30天关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/NEWJO123/dsh-douyin-scroll/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断 DSH 中的抖音候选筛选、定时和报告是否支持可复核的个人浏览辅助。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 视频候选怎样进入 DSH 的可浏览报告？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

适合希望压缩随手刷推荐流时间、愿意自己点选结果的人。与直接浏览信息流相比，DSH 设置里的「刷抖音」面板可汇集候选及可读的判断理由。根补丁装载插件并注册宿主路由，插件脚本把描述、作者、时长、互动比例和链接压缩成证据包；源码只为排序前五且评论数大于零的候选补充最多五条评论。最近两天已荐条目随包供模型去重。若采集失败仍用空列表记录，不能根据一次空日报推断平台无内容。合格交付应把推荐理由与本轮素材对应，并显示采集失败或证据不足。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:14-19](https://github.com/NEWJO123/dsh-douyin-scroll/blob/0b985e27faf456ce6d7df6addfb3ff8193e5c11d/cordis.patch.yml#L14-L19)

实际根挂载。

```text
- insert:
    - id: douyin-scroll          # ⭐ 必须等于命名空间名（设置页 volatile 写入的前提）
      name: dsh-douyin-scroll
      config:
        # 真正的用户配置在插件自己的 config 里（设置页可改），这里只放默认值
        enabled: true
```

**依据 2 · 源码核查**：[client.js:2257-2264](https://github.com/NEWJO123/dsh-douyin-scroll/blob/0b985e27faf456ce6d7df6addfb3ff8193e5c11d/client.js#L2257-L2264)

入口是设置页。

```text
        const slots = (typeof ctx.get === 'function' ? ctx.get('slots') : undefined) || ctx.slots
        if (!slots) return
        slots.inject('settings.section', () => slots.register(
          { name: 'settings.section', id: 'douyin-scroll', order: 31, label: '刷抖音' },
          () => h(Boundary, null, h(Panel)),
        ))
        // ⭐ 桌面小宠（2026-10-24 v3）：她整个搬去独立插件 dsh-deskpet ——
        //    这里不再注册任何浮层/窗口（开关和功能都在 dsh-deskpet 插件里）。
```

**依据 3 · 源码核查**：[index.js:3612-3651](https://github.com/NEWJO123/dsh-douyin-scroll/blob/0b985e27faf456ce6d7df6addfb3ff8193e5c11d/index.js#L3612-L3651)

证据字段、部分评论和历史推荐。

<details>
<summary>查看原文（40行）</summary>

```text
      try { picked = JSON.parse(readFileSync(join(stateDir, 'forward-pick.json'), 'utf8')) } catch { picked = {} }
      const rows = (Array.isArray(picked.rows) ? picked.rows : []).slice(0, max)
      const list = []
      for (let i = 0; i < rows.length; i++) {
        const x = rows[i]
        const item = {
          aweme_id: x.aweme_id, desc: x.desc, author: x.author,
          duration_s: x.duration_s, age_h: x.age_h,
          digg: x.digg, comment: x.comment, collect: x.collect, share: x.share,
          ratios: {
            '评/赞': x.comment_ratio,
            '藏/赞': x.digg ? Number((x.collect / x.digg).toFixed(4)) : 0,
            '转/赞': x.digg ? Number((x.share / x.digg).toFixed(4)) : 0,
          },
          share_url: x.share_url, web_url: x.web_url,
        }
        // 前 5 条顺手拉一下高赞评论 —— 这是判断"好不好玩"最有力的证据
        if (i < 5 && Number(x.comment) > 0) {
          const c = await runPy('api-comments.py', [String(x.aweme_id)], { timeout: 200_000 })
          const lines = String(c.stdout || '').split('\n').filter((l) => /^\s{2}cid=/.test(l))
          item.top_comments = lines.slice(0, 5).map((s) => s.replace(/^\s+/, '').replace(/^cid=\d+\s+/, '').slice(0, 160))
        }
        list.push(item)
      }
      // ⭐ 2026-11-11（挖坑坐实）：判重的权威数据（ledger）值班模型看不到 —— 它只看
      //    自己写的 seen.md，漏记就会把推荐流里刷出来的旧视频再挑一遍 ⇒ 提交被去重，
      //    白跑一轮。证据包里带上最近两天已推的 ID + 标题，duty.md 引导直接跳过。
      const dayKeys = [dayKey(), dayKey(new Date(Date.now() - 86_400_000))]
      const alreadyMap = new Map()
      for (const d of dayKeys) for (const p of dayRecommendations(stateDir, d)) if (!alreadyMap.has(p.id)) alreadyMap.set(p.id, String(p.title || '').slice(0, 40))
      const alreadyPicked = [...alreadyMap.entries()].map(([id, title]) => ({ id, title }))
      writeJson(join(stateDir, 'round-evidence.json'), {
        builtAt: new Date().toISOString(),
        sources: picked.meta || [],
        dropped: picked.dropped || {},
        thresholds: picked.thresholds || {},
        alreadyPicked,
        count: list.length,
        list,
      })
```

</details>

**依据 4 · 源码核查**：[index.js:3736-3747](https://github.com/NEWJO123/dsh-douyin-scroll/blob/0b985e27faf456ce6d7df6addfb3ff8193e5c11d/index.js#L3736-L3747)

把候选或空结果写入本轮记录。

<details>
<summary>查看原文（12行）</summary>

```text
          const ev = await buildEvidence(Math.max(1, Math.min(Number(cfg.maxPerRun) || 12, 30)))
          const evidence = ev.ok ? readJson(join(stateDir, 'round-evidence.json'), {}) : { builtAt: new Date().toISOString(), list: [] }
          evidence.roundId = round.id
          writeJson(join(stateDir, 'round-evidence.json'), evidence)
          round.candidates = evidence.list || []
          writeRecord(stateDir, round)
          recordEvent(stateDir, round.id, { stage: 'candidates', level: ev.ok ? 'info' : 'warning', message: ev.ok ? `已取得 ${ev.count} 条候选` : `候选未取得：${ev.error}` })
          const missingComments = round.candidates.slice(0, 5).filter((item) => Number(item.comment) > 0 && !item.top_comments?.length).length
          if (missingComments) recordEvent(stateDir, round.id, { stage: 'comments', level: 'warning', message: `有 ${missingComments} 条候选的评论未读取到，判断只使用已有证据` })
          log(ev.ok
            ? `证据包已备好：${ev.count} 条 → ${join(stateDir, 'round-evidence.json')}`
            : `证据包没备成（${ev.error}）—— 这一轮照样起，模型会读到空包并如实写进报告`)
```

</details>

#### 缺口

- 未验证真实推荐流及模型每次引用的证据。
  **影响**：频繁空结果、候选误判或高相关片段被漏掉都会降低价值。
  **进一步探讨**：优先用用户持有的离线候选快照对照报告与原内容。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 时段任务如何判断该跑、已跑和跳过？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

自动任务刷新配置，读取状态，再检查自动开关、每日额度和凭据。活动窗口按本地开始日期生成键，跨午夜属于前一天开始的窗口。窗口只有在任务成功启动时标记消耗，因此已启动却失败与未启动不同。修改时间设置时校验重叠，跨周也参与比较；键映射尝试保留已消耗窗口。后台每分钟查一次，停用后清理计时器。实际休眠、崩溃及跨午夜交界仍应针对固定宿主验证。

#### 证据与依据

**依据 1 · 源码核查**：[lib/schedule.mjs:47-66](https://github.com/NEWJO123/dsh-douyin-scroll/blob/0b985e27faf456ce6d7df6addfb3ff8193e5c11d/lib/schedule.mjs#L47-L66)

跨午夜和跨周重叠检查。

<details>
<summary>查看原文（20行）</summary>

```text
  const rows = configuredWindows(cfg)
  const intervals = []
  for (const day of scheduleDays(cfg.scheduleDays)) {
    for (const [row, w] of rows.entries()) {
      const start = day * 1440 + minutes(w.start)
      const end = day * 1440 + minutes(w.end) + (minutes(w.end) < minutes(w.start) ? 1440 : 0)
      intervals.push({ row, start, end })
    }
  }
  for (let i = 0; i < intervals.length; i++) {
    for (let j = i + 1; j < intervals.length; j++) {
      const a = intervals[i], b = intervals[j]
      if (a.row === b.row) continue
      // Include the adjacent week so a Sunday overnight window is compared with Monday.
      if ([-10080, 0, 10080].some((offset) => a.start < b.end + offset && b.start + offset < a.end)) {
        return `「${rows[a.row].label}」与「${rows[b.row].label}」的时段重叠，请调整后保存`
      }
    }
  }
  return ''
```

</details>

**依据 2 · 源码核查**：[lib/schedule.mjs:71-109](https://github.com/NEWJO123/dsh-douyin-scroll/blob/0b985e27faf456ce6d7df6addfb3ff8193e5c11d/lib/schedule.mjs#L71-L109)

配置变更映射和本地窗口生成。

<details>
<summary>查看原文（39行）</summary>

```text
/** Keep consumed intervals consumed when settings rows move or presets become custom rows. */
export function remapUsedWindows(previous, next, used = {}, now = new Date()) {
  const before = configuredWindows(previous), after = configuredWindows(next)
  const sameRange = (a, b) => minutes(a.start) === minutes(b.start) && minutes(a.end) === minutes(b.end)
  const result = { ...used }
  for (const offset of [-1, 0]) {
    const date = localDay(new Date(now.getFullYear(), now.getMonth(), now.getDate() + offset))
    const consumed = before.filter((w) => used[`${date}:${w.key}`])
    for (const w of after) {
      if (consumed.some((old) => sameRange(old, w))) result[`${date}:${w.key}`] = true
    }
    // An edited preset loses its source key. With no persistent row IDs, defer only newly
    // introduced ranges when a consumed source disappears, rather than replay its replacement.
    const replaced = consumed.some((old) => !after.some((w) => w.key === old.key || sameRange(old, w)))
    if (replaced) {
      for (const w of after) if (!before.some((old) => sameRange(old, w))) result[`${date}:${w.key}`] = true
    }
  }
  return result
}

export function scheduledWindows(cfg, now = new Date(), used = {}) {
  if (!autoEnabled(cfg)) return []
  const days = scheduleDays(cfg.scheduleDays)
  const result = []
  for (let offset = -1; offset < 8; offset++) {
    const startDay = new Date(now.getFullYear(), now.getMonth(), now.getDate() + offset)
    if (!days.includes(startDay.getDay())) continue
    for (const w of configuredWindows(cfg)) {
      const s = minutes(w.start), e = minutes(w.end)
      const start = new Date(startDay), end = new Date(startDay)
      start.setMinutes(s)
      end.setDate(end.getDate() + (e < s ? 1 : 0)); end.setMinutes(e)
      const key = `${localDay(startDay)}:${w.key}`
      if (end <= now || used[key]) continue
      result.push({ ...w, key, startsAt: +start, endsAt: +end, active: start <= now && now < end })
    }
  }
  return result.sort((a, b) => a.startsAt - b.startsAt)
```

</details>

**依据 3 · 源码核查**：[index.js:3958-3993](https://github.com/NEWJO123/dsh-douyin-scroll/blob/0b985e27faf456ce6d7df6addfb3ff8193e5c11d/index.js#L3958-L3993)

额度、登录、标记和清理。

<details>
<summary>查看原文（36行）</summary>

```text
      let skip = ''
      if (!autoEnabled(cfg) || countsToday(now).auto >= Number(cfg.perDay || 0)) {
        skip = countsToday(now).auto >= Number(cfg.perDay || 0)
          ? `今日自动额度已满（${countsToday(now).auto}/${Number(cfg.perDay || 0)}）`
          : '自动计划已暂停'
      } else if (!hasCredential(stateDir)) {
        // ⭐ 未登录不自动值班（2026-10-31，B 站「装了就卡死」）：没 Cookie 时这一轮
        //    注定失败，白冻结宿主一次探测 —— 装完插件安安静静等用户先登录。手动跑不受影响。
        skip = '还没登录（没有 Cookie）—— 登录后自动值班会恢复'
      } else {
        // ⭐ 把所有生效的时段拼成一个列表：内置中午/晚上 + 用户自定义
        //    自定义按「开始日期一次」去重，key 用 `custom:<下标>`；设置保存时保留/重映射已用记录。
        const range = scheduledWindows(cfg, now, st.windows || {})
        const w = range.find((x) => x.active)
        if (!w) skip = '所有时段都关着（中午/晚上/自定义）—— 开任意一个时段，自动值班就恢复'
        else {
          const result = runDuty(`window:${w.key}`)
          if (result.started) bumpState({ windows: { ...(st.windows || {}), [w.key]: true } })
          lastAutoSkip = ''
          return
        }
      }
      if (skip !== lastAutoSkip) {
        log(`值班自动跳过：${skip} —— 想立即跑一轮可点「现在跑一轮」`)
        lastAutoSkip = skip
        try { bumpState({ lastAutoSkip: skip }) } catch { /* 状态写不进就算了 */ }
      }
    } catch (e) {
      log(`定时器这一跳出错（已兜住，不影响宿主）：${e?.stack ?? e}`)
    }
  }
  try {
    const timer = setInterval(tick, 60_000)
    timer.unref?.()
    ctx.effect(() => () => clearInterval(timer), 'douyin-duty: 谷时定时器')
  } catch (e) { log(`定时器没起来：${e?.message ?? e}`) }
```

</details>

#### 缺口

- 未实测重启、系统睡眠及同一已启动窗口的失败恢复。
  **影响**：时段只有在宿主运行并被定时器观察到时才可能触发，失败补偿范围待验。
  **进一步探讨**：用模拟本地时间和离线任务执行桩检查跨日、重启和失败三种情况。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 正式使用依赖什么，输出质量在哪里受限？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

安装包清单声明 Node 22+ 及 DSH 版本范围，作者记录主依赖用独立 Python 环境。后台自动轮次依赖有效登录态、可达的第三方采集来源及 headless DSH 和模型配置；未登录时自动任务会跳过。文本证据包没有画面或声音，评论也许缺失，因此内容排序只适合作为待核查线索。维护者将私信、卡片和评论描述为默认关闭的另一路径，后台筛选采用评估只覆盖报告。账户使用及外部服务稳定性需要独立核实。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:52-68](https://github.com/NEWJO123/dsh-douyin-scroll/blob/0b985e27faf456ce6d7df6addfb3ff8193e5c11d/package.json#L52-L68)

版本及依赖范围。

<details>
<summary>查看原文（17行）</summary>

```text
  "engines": {
    "dsh": ">=0.1.7-rc.1",
    "node": ">=22"
  },
  "peerDependencies": {
    "@deepseek-ai/dsh-tools": ">=0.1.7-rc.1 <0.1.8-0 || >=0.1.8-0 <0.1.9-0 || >=0.2.0-alpha.1 <0.2.1-0 || >=0.2.1-alpha.1 <0.2.2-0 || >=0.2.2-alpha.1 <0.3.0-0 || 0.2.3-alpha.1 || 0.2.3-alpha.2",
    "@deepseek-ai/schemastery": ">=3.18.1-rc.1 <3.19.0-0 || 3.18.5-alpha.1 || 3.18.5-alpha.2 || 3.18.6-alpha.1 || 3.18.6-alpha.2 || >=3.19.0-0 <3.20.0-0 || >=3.20.0-0 <3.21.0-0"
  },
  "dependencies": {
    "@deepseek-ai/schemastery": "^3.18.1"
  },
  "peerDependenciesMeta": {
    "@deepseek-ai/dsh-tools": {
      "optional": true
    },
    "@deepseek-ai/schemastery": {
      "optional": true
```

</details>

**依据 2 · 源码核查**：[README.md:3-9](https://github.com/NEWJO123/dsh-douyin-scroll/blob/0b985e27faf456ce6d7df6addfb3ff8193e5c11d/README.md#L3-L9)

作者说明凭据与发送功能默认值。

```text
> [!WARNING]
> **用之前先想清楚（风险自担）**
> - 这个插件会把**你自己的抖音登录凭证（Cookie）**交给本机脚本，替你调用抖音的接口。这不是抖音官方功能 —— 属于**个人学习性质的自动化**，可能违反抖音的用户协议，**账号风险由你自己承担**。
> - Cookie 等同于登录态：**只存在本机**（`$DSH_HOME/douyin-duty/`，不进仓库、不上传任何服务器 —— 代码全是本地的，可自行审阅）。但请你**别把 Cookie 贴给任何人**，也别在公共电脑上用。
> - 自动发送（私信 / 卡片 / 评论）默认关闭，且每一道都有 `confirm` 闸 —— 请在**了解每一项开关做什么**之后再打开；在别人视频下发评论是**公开行为**。
> - 推荐流的筛选是**启发式**（互动比值 + 评论文本），不是内容理解 —— 它会误判，见「已知局限」。
> - 仅供个人学习研究，请勿用于商业用途或大规模账号操作。
```

**依据 3 · 源码核查**：[README.md:111-115](https://github.com/NEWJO123/dsh-douyin-scroll/blob/0b985e27faf456ce6d7df6addfb3ff8193e5c11d/README.md#L111-L115)

独立 Python 环境。

```text
## 首次使用（三步，约 2 分钟）

### 第 1 步：装主依赖
设置页点「**装主依赖**」。它会在插件家目录建一个**独立 venv**、装 `curl_cffi` + `httpx`（走国内镜像，通常 30 秒）。
进度看 `install.log`，**不卡页面**。
```

**依据 4 · 源码核查**：[index.js:3743-3759](https://github.com/NEWJO123/dsh-douyin-scroll/blob/0b985e27faf456ce6d7df6addfb3ff8193e5c11d/index.js#L3743-L3759)

评论缺失、中间证据和独立执行 profile。

<details>
<summary>查看原文（17行）</summary>

```text
          const missingComments = round.candidates.slice(0, 5).filter((item) => Number(item.comment) > 0 && !item.top_comments?.length).length
          if (missingComments) recordEvent(stateDir, round.id, { stage: 'comments', level: 'warning', message: `有 ${missingComments} 条候选的评论未读取到，判断只使用已有证据` })
          log(ev.ok
            ? `证据包已备好：${ev.count} 条 → ${join(stateDir, 'round-evidence.json')}`
            : `证据包没备成（${ev.error}）—— 这一轮照样起，模型会读到空包并如实写进报告`)
          petSay(ev.ok ? `捞到 ${ev.count} 条候选，鱼在挨个看…` : '候选没捞着…鱼空着手也要把这轮跑完')
          const dsh = await resolveDsh()
          /**
           * ⭐ Issue #6②：桌面版用户机器上通常只有 `desktop`（Electron 独占，命令行用不了），
           *    而 `headless` 要手动建。profile 不存在时 dsh 只回一句
           *    `profile "headless" does not exist`，翻 duty.log 很难看出「要先建一个」。
           *    这里提前把命令打出来 —— 建 profile 要真跑 dsh，插件不替使用者做这件事。
           */
          const prof = String(cfg.headlessProfile || 'headless')
          try {
            const profilesRoot = join(process.env.DSH_HOME || dirname(stateDir), 'profiles')
            if (!existsSync(join(profilesRoot, prof))) {
```

</details>

#### 缺口

- 未读取凭据、验证账号状态或运行外部服务。
  **影响**：跨平台兼容、服务可用性与维护成本未知。
  **进一步探讨**：先评估离线样本和宿主依赖，只有在可批准的使用环境下再讨论正式采用。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样判断日报值得纳入日常工作？

**研究主题**：效果与总成本、采用判断

#### 完整回答

宿主 report 接口有当日与最近一轮两种读取范围，最近一轮按结果 ID 取报告，按日记录则读本地 Markdown 和推荐汇总。用户可从报告ID、候选理由、外链和采集状态区分实际内容、重复及空结果。用离线候选验证筛选后，才能评估增加配置、凭据维护、独立 profile 和模型耗用是否划算。当前判断为观察：如果报告前几项的命中率和浏览时间都未改善，保留已有信息流即可。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:6031-6042](https://github.com/NEWJO123/dsh-douyin-scroll/blob/0b985e27faf456ce6d7df6addfb3ff8193e5c11d/index.js#L6031-L6042)

当天与最近一轮报告的不同数据源。

<details>
<summary>查看原文（12行）</summary>

```text
    if (req.method === 'GET' && path === '/api/douyin-duty/report') {
      const scope = url.searchParams.get('scope') === 'recent' ? 'recent' : 'today'
      const state = readJson(dutyStateFile, {})
      const recent = scope === 'recent' ? readRecord(stateDir, state.lastResultRoundId) : null
      const day = recent?.day || String(url.searchParams.get('day') || dayKey()).replace(/[^0-9-]/g, '') || dayKey()
      const file = join(outDir, day + '.md')
      let text = ''
      let exists = false
      try { exists = existsSync(file); if (exists) text = readFileSync(file, 'utf8').slice(0, 200000) } catch { /* 读不到就给空 */ }
      const picks = scope === 'recent' ? recent?.result?.picks || [] : dayRecommendations(stateDir, day)
      if (scope === 'recent') { text = recent?.reportText || ''; exists = Boolean(text) }
      return sendJson(res, 200, { ok: true, scope, day, exists, file, text: safeLog(text), picks, roundId: recent?.id || '', counts: recommendationCounts(stateDir, day) })
```

</details>

**依据 2 · 源码核查**：[index.js:6230-6245](https://github.com/NEWJO123/dsh-douyin-scroll/blob/0b985e27faf456ce6d7df6addfb3ff8193e5c11d/index.js#L6230-L6245)

宿主注册路由及 MCP 生命周期。

<details>
<summary>查看原文（16行）</summary>

```text
  ctx.inject(['webServer'], (webCtx) => {
    try {
      webCtx.effect(() => webCtx.get('webServer').register({
        kind: 'prefix',
        path: '/api/douyin-duty',
        handler: async (req, res) => {
          try { await handle(req, res, new URL(req.url, 'http://127.0.0.1')) } catch (e) {
            sendJson(res, 500, { ok: false, error: e?.message ?? String(e) })
          }
        },
      }), 'douyin-duty: /api/douyin-duty 路由')
      log('设置页接口已就绪')
    } catch (e) { log(`HTTP 路由没挂上：${e?.message ?? e}`) }
  })

  ctx.effect(() => () => { try { mcp?.stop() } catch { /* 收摊 */ } }, 'douyin-duty: 收 MCP 子进程')
```

</details>

**依据 3 · 源码核查**：[index.js:3729-3747](https://github.com/NEWJO123/dsh-douyin-scroll/blob/0b985e27faf456ce6d7df6addfb3ff8193e5c11d/index.js#L3729-L3747)

每轮记录与失败说明。

<details>
<summary>查看原文（19行）</summary>

```text
        lastWhy: why,
        roundId: round.id, ownerPid: process.pid, childPid: 0,
        count: roundsToday() + 1,
      })
      ;(async () => {
        try {
          petSay('刷抖音喽！鱼先去把候选捞回来～')
          const ev = await buildEvidence(Math.max(1, Math.min(Number(cfg.maxPerRun) || 12, 30)))
          const evidence = ev.ok ? readJson(join(stateDir, 'round-evidence.json'), {}) : { builtAt: new Date().toISOString(), list: [] }
          evidence.roundId = round.id
          writeJson(join(stateDir, 'round-evidence.json'), evidence)
          round.candidates = evidence.list || []
          writeRecord(stateDir, round)
          recordEvent(stateDir, round.id, { stage: 'candidates', level: ev.ok ? 'info' : 'warning', message: ev.ok ? `已取得 ${ev.count} 条候选` : `候选未取得：${ev.error}` })
          const missingComments = round.candidates.slice(0, 5).filter((item) => Number(item.comment) > 0 && !item.top_comments?.length).length
          if (missingComments) recordEvent(stateDir, round.id, { stage: 'comments', level: 'warning', message: `有 ${missingComments} 条候选的评论未读取到，判断只使用已有证据` })
          log(ev.ok
            ? `证据包已备好：${ev.count} 条 → ${join(stateDir, 'round-evidence.json')}`
            : `证据包没备成（${ev.error}）—— 这一轮照样起，模型会读到空包并如实写进报告`)
```

</details>

#### 缺口

- 未测安装时长、真实输出和每日人工复核开销。
  **影响**：运行成本与实际节约不能量化。
  **进一步探讨**：用带预期的固定样本记录前三项命中率、阅读耗时和采集失败的可解释性。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 证据不足时降低排序能否减少无效点击？

**研究主题**：新假设与验证

#### 完整回答

只为前排一部分候选取评论，且可能读不到。低证据候选如果与证据齐备的候选混排，排名容易受互动数和分组偏差影响。可验证假设是在报告里显式显示每条判断的证据完整度，并把无评论或证据冲突项延后，在同样前三条阅读量下能减少无效点击。固定样本分别做有评论、无评论和文案与评论冲突三类，比较既有证据包与加入缺失标记的报告。若两组命中率和判断耗时未改善，或漏掉明显值得看的片段变多，假设不成立。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:3617-3635](https://github.com/NEWJO123/dsh-douyin-scroll/blob/0b985e27faf456ce6d7df6addfb3ff8193e5c11d/index.js#L3617-L3635)

部分候选补评论，其他候选以元数据为主。

<details>
<summary>查看原文（19行）</summary>

```text
        const item = {
          aweme_id: x.aweme_id, desc: x.desc, author: x.author,
          duration_s: x.duration_s, age_h: x.age_h,
          digg: x.digg, comment: x.comment, collect: x.collect, share: x.share,
          ratios: {
            '评/赞': x.comment_ratio,
            '藏/赞': x.digg ? Number((x.collect / x.digg).toFixed(4)) : 0,
            '转/赞': x.digg ? Number((x.share / x.digg).toFixed(4)) : 0,
          },
          share_url: x.share_url, web_url: x.web_url,
        }
        // 前 5 条顺手拉一下高赞评论 —— 这是判断"好不好玩"最有力的证据
        if (i < 5 && Number(x.comment) > 0) {
          const c = await runPy('api-comments.py', [String(x.aweme_id)], { timeout: 200_000 })
          const lines = String(c.stdout || '').split('\n').filter((l) => /^\s{2}cid=/.test(l))
          item.top_comments = lines.slice(0, 5).map((s) => s.replace(/^\s+/, '').replace(/^cid=\d+\s+/, '').slice(0, 160))
        }
        list.push(item)
      }
```

</details>

**依据 2 · 源码核查**：[index.js:3741-3744](https://github.com/NEWJO123/dsh-douyin-scroll/blob/0b985e27faf456ce6d7df6addfb3ff8193e5c11d/index.js#L3741-L3744)

只在轮次记录中说明有缺失。

```text
          writeRecord(stateDir, round)
          recordEvent(stateDir, round.id, { stage: 'candidates', level: ev.ok ? 'info' : 'warning', message: ev.ok ? `已取得 ${ev.count} 条候选` : `候选未取得：${ev.error}` })
          const missingComments = round.candidates.slice(0, 5).filter((item) => Number(item.comment) > 0 && !item.top_comments?.length).length
          if (missingComments) recordEvent(stateDir, round.id, { stage: 'comments', level: 'warning', message: `有 ${missingComments} 条候选的评论未读取到，判断只使用已有证据` })
```

**依据 3 · 源码核查**：[README.md:64-70](https://github.com/NEWJO123/dsh-douyin-scroll/blob/0b985e27faf456ce6d7df6addfb3ff8193e5c11d/README.md#L64-L70)

作者提出按证据判断并允许不推荐。

````text
第 2 层  语义判断（模型）
         输入是**压缩过的证据包**，不是原始 JSON：
           文案 / 作者 / 时长 / 发布时间 / 互动四件套 / 三个比值 / 高赞评论 top5
         模型必须**引用具体证据**（哪条评论、哪个比值），禁止"感觉有趣"
第 3 层  不确定就不推
         证据不够 ⇒ 进「判断不了」区，**不出现在推荐里**
```
````

#### 缺口

- 未接触过真实内容及人工标注样本。
  **影响**：缺失提示是否改善筛选无法从源码推出。
  **进一步探讨**：用同模型同候选在离线环境做两组人工盲评。

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)
