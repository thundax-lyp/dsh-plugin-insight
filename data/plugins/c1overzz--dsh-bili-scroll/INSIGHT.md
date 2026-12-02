# DSH Bili Scroll

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[9af9832](https://github.com/c1overzz/dsh-bili-scroll/tree/9af983215cfe82117dff870b0d38021e53d18975)

<!-- BEGIN META -->
[![GitHub ★ 1,489](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C489&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/c1overzz/dsh-bili-scroll) [![npm 30d 48,750](https://img.shields.io/static/v1?label=npm+30d&message=48%2C750&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-bili-scroll) [![最新发布 2026-11-23](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-23&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-bili-scroll)
<!-- END META -->

> **功能**：通过 DeepSeek Harness 定时筛选 B 站内容、保存值班报告，并按需使用评论、私信和本地转写。

> **亮点**：周期任务留下可复核的筛选和报告。新版把慢转写与值班轮解开，下一轮可从磁盘恢复任务状态，见 [Q01](#research-q01)、[Q03](#research-q03)。

> **主要限制**：报告指纹、转写文件和投递回执描述三个不同阶段，均需另核内容与实际状态，见 [Q02](#research-q02)、[Q03](#research-q03)、[Q04](#research-q04)。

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
  - [Q01 · 值班流程有哪些可留档的阶段？](#detail-section-11)
  - [Q02 · 窗口何时计成功，失败如何重试？](#detail-section-12)
  - [Q03 · 转写跨轮靠什么状态，能否证明不重复？](#detail-section-13)
  - [Q04 · 怎样控制账号外发并定义有限试用？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：面向反复筛选同类 B 站内容并交接报告的人，收集候选和筛选依据。

人工逐页查找、维护已看清单并整理日报，能明确控制是否对外操作，也要承担重复检查。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 周期值班 | 收集候选并写报告 | 需要可访问内容及执行环境 |
| 异步转写 | 补查缺字幕视频 | ASR 与磁盘可用，需另验文本质量 |
| 账号外发 | 投递已筛内容 | 受工具配置、账号及审核影响 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Web、工具、配置及 headless | 是 | 管理与轮次运行 | 无接入或值班失败 |
| B 站访问和账户权限 | 特定操作需要 | 查内容或外发 | 无法读取或送达 |
| 本地 ASR | 可选 | 转写缺字幕视频 | 跳过或改看画面 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 配置 | 使用无写权测试账号，关闭互动与收藏，核对实际 profile 和工具 | 外发权限不符就停止 |
| 筛选 | 值班轮查询、判重和记录 | 人工能追踪报告和视频理由 |
| 转写 | 异步任务并回读状态 | 结果文本须另核 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 宿主、账号和可选 ASR | 核对权限与任务设置 | 准备时间和金额未知 |
| 持续使用 | 模型、网络、CPU 和磁盘 | 复核内容及报告 | 频率和单位成本未知 |
| 失败恢复 | 临时文件及诊断日志 | 检查任务、残留和报告 | 跨进程回收未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 周期筛选 | 定时条件和结果代理 | 报告质量及人力替代 |
| 跨轮转写 | 状态和结果有磁盘恢复路径 | 续跑成功率、互斥和节时 |

> **思考**：报告指纹、转写文件和投递回执描述三个不同阶段，均需另核内容与实际状态，见 [Q02](#research-q02)、[Q03](#research-q03)、[Q04](#research-q04)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：周期任务留下可复核的筛选和报告。新版把慢转写与值班轮解开，下一轮可从磁盘恢复任务状态，见 [Q01](#research-q01)、[Q03](#research-q03)。

轮次退出、报告指纹与转写作业分别有状态，便于故障定位。多个转写进程共享文件时，还要验证并发写和结果完整性。

<a id="detail-section-5"></a>

### 1.4 主要限制

报告指纹、转写文件和投递回执描述三个不同阶段，均需另核内容与实际状态，见 [Q02](#research-q02)、[Q03](#research-q03)、[Q04](#research-q04)。

<a id="detail-section-6"></a>

### 1.5 使用建议

关闭评论、私信、监听和自动收藏，核对实际 profile，使用无平台写权的测试账号试做一轮日报。权限、报告或转写状态不符时停止，见 [Q04](#research-q04)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持宿主调度、工具配置及转写状态恢复。真实账号、模型、宿主和转写表现未验证。

- 已检查：作者 README、包清单、源码路径 client.js、cordis.patch.yml、index.js、package.json、prompts/duty.md、vendor/bilibili-mcp/mcp_server.py 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核查固定根包、值班窗口、工具范围和异步转写。无真实账号或宿主运行。
- 下一步：比较一轮无外发值班与人工筛选，核对候选、报告、过期转写和持续使用成本。

**分析版本**

- **仓库**：[c1overzz/dsh-bili-scroll](https://github.com/c1overzz/dsh-bili-scroll)
- **版本号**：2.5.3（[固定提交 9af9832](https://github.com/c1overzz/dsh-bili-scroll/tree/9af983215cfe82117dff870b0d38021e53d18975)）
- **版本日期**：2026-11-23（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

分别记录转写进程终态和有效文本解析结果，再比较中断、空输出和重启后的错判与恢复成本，见 [Q03](#research-q03)、[Q04](#research-q04)。

比较一轮无外发值班与人工筛选，核对候选、报告、过期转写和持续使用成本。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 10 | 1745 | — | — | 32636 |
| .js | source | 2 | 4664 | 3640 | 1014 | — |
| .mjs | source | 15 | 1795 | 1271 | 443 | — |
| .mjs | test | 8 | 788 | 665 | 43 | — |

</details>

**活跃度**

[![Issue 未关闭 107](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=107&color=737b86&logo=github)](https://github.com/c1overzz/dsh-bili-scroll/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 29](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=29&color=737b86&logo=github)](https://github.com/c1overzz/dsh-bili-scroll/issues?q=is%3Aissue+created%3A2026-11-02T02%3A09%3A25.610Z..2026-12-02T02%3A09%3A25.610Z) [![近30天关闭 9](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=9&color=737b86&logo=github)](https://github.com/c1overzz/dsh-bili-scroll/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T02%3A09%3A25.610Z..2026-12-02T02%3A09%3A25.610Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：怎样形成可核对的周期筛选日报，跨轮转写和账号外发在哪里需要另验？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 值班流程有哪些可留档的阶段？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

持续筛选 B 站某类内容并交接日报的人，可把找视频、读字幕、判重、写报告与归档放进宿主值班轮。项目要求先处理报告及去重，再为缺字幕候选安排慢转写，判重表不可读时提示本轮不评论。这属于给模型的流程指引，实际接入的查询、固定写入和外发工具由宿主构造。对照人工逐页查找和更新已看清单，这里多出定时启动和可逅读的报告，报告仍要复核，轮次完成不表示各项已在平台产生结果。

#### 证据与依据

**依据 1 · 作者声明**：[prompts/duty.md:104-123](https://github.com/c1overzz/dsh-bili-scroll/blob/9af983215cfe82117dff870b0d38021e53d18975/prompts/duty.md#L104-L123)

判重、字幕、慢任务排程和归档。

<details>
<summary>查看原文（20行）</summary>

```text
   ⭐ **判重表用 `duty_seen_append(bvid, title, up, status)` 写**（一行一条；路径由工具自己定，你不用管）。
   ⚠️ **如果那份判重表读不出来（不存在 / 打不开）**：**不要当成"没记录过"** —— 那会让同一批视频反复推送、
   重复打扰一批人。正确做法是：**在报告里明写"判重表读不到"**，而且**这一轮不发评论**（宁可少发）。
3. 每条：
   - **读字幕原文**（⚠️ 别看摘要下判断）
   - 没有字幕时：**先按下面「什么时候该看画面」判断一次** —— 明显是演示类（教程 / 游戏 / 手工 / 舞蹈 / 美食）
     就先用 `bili_cover` 或 `bili_frames` 看一眼，看过再决定值不值得；画面也说明不了什么才算"读不到内容"。
     **只有**设置里开了「本地转写」才去转写；没开就跳过、别硬凑。
   转写**用工具**（不是命令），而且**别在轮中等它** —— 慢活会拖死整轮（2026-10-25 群友实测：两条并行 ⇒ 整条通道超时、私信都没发出去）：

  · ⭐ **推荐**：`bili_transcribe_start(bvid="BV...")` 立刻拿到 `job_id` ⇒ **这一轮先干别的**（写报告 / 记判重 / 发私信），
    下一轮或收尾前再用 `bili_transcribe_result(job_id)` 取；还是 `running` 就记一行「已排队，下一轮再判」
    （⭐ 转写进程会跨轮继续跑、结果落盘；已经转过的视频再调 `bili_transcribe` / `bili_transcribe_start` 会直接返回结果，不会重跑）
  · **一轮最多排一条**转写（whisper 吃 CPU，多开只会互相拖死）
  · `bili_transcribe(bvid)` 现在**最多只等 25 秒**：跑不完就把 `job_id` 交回给你（不会再让你干等到客户端超时）
    ⇒ 看到「已排进后台：job_id=…」就**别等**，先干别的，之后用 `bili_transcribe_result` 取
  · 🔴 **顺序红线**：报告 → 判重表 → 归档 → 私信，**这些落完地之后**才去做转写这种慢活
   ⚠️ **转写没装好（开头会告诉你）、或者你选择了不开转写时**：没字幕的视频只能跳过 ——
   但**跳过之前先用画面判断一次**（演示类必须看，见下面「什么时候该看画面」那一节），看过还是说不清才跳；
   并且**必须在报告里写一行「因无字幕跳过 N 条」**，别让它悄悄少几条（用户看不到"漏了什么"就以为全看过了）。
```

</details>

**依据 2 · 源码核查**：[index.js:1366-1383](https://github.com/c1overzz/dsh-bili-scroll/blob/9af983215cfe82117dff870b0d38021e53d18975/index.js#L1366-L1383)

值班轮实际候选工具。

<details>
<summary>查看原文（18行）</summary>

```text
  const mcpWhitelist = () => {
    const list = ['bili_search', 'bili_subtitle', 'bili_comments', 'bili_video_info',
      'bili_cover', 'bili_frames', 'bili_danmaku', 'bili_recommend']  // 看封面 / 画面帧 / 弹幕：只读，不需要额外的闸
    // ⭐⭐ 2.0.5（issue #96 安全加固）：值班轮改成最小权限 profile（没有 fs / shell / web）⇒
    //    写日报 / 判重表 / 归档、以及无字幕转写，全走这几只**固定路径的窄口工具** ✓
    list.push('duty_paths', 'duty_report_append', 'duty_seen_append', 'duty_digest_append', 'duty_seen_recent')
    // ⭐ 2026-10-25：转写改成 job 模型（start / result）—— 慢活不该占住一次工具调用；
    //    老的 bili_transcribe 还留着（仍能用，但它会等到跑完，别在一轮里连用两条）
    if (cfg.asrInstalled !== false) list.push('bili_transcribe', 'bili_transcribe_start', 'bili_transcribe_result')
    // ⭐⭐ 2.0.4（第三方体检第 3 条）：**"只发私信"时评论通道必须硬关** —— 以前只看 autoComment，
    //    用户以前开过自动评论、后来切到"只私信"，那个 true 还在 config 里 ⇒ 评论工具照样下发 ✗
    const dmOnly = String(cfg.dmMode || '').trim() === 'only'
    if (!dmOnly && (cfg.autoComment || cfg.replyToComments)) list.push('bili_reply')
    // ⭐ 2026-10-19（issue #25 / #16 的实证，做法参考社区 PR #37）：私信开着却忘了给 bili_send_message ⇒
    //   模型手里压根没有这只工具 ⇒ 表现成"开关也开了、这一轮也跑了，但从来没发出去过" ✗
    //   ⇒ dmMode 不是 off、且填了收件人 UID 才放进去（关着就不给，白名单别松）
  if (String(cfg.dmMode || 'off') !== 'off' || cfg.dmWatch) list.push('bili_send_message')   // 2026-10-21：UID 可能靠昵称查，别再拿 dmUid>0 当条件
    return list
```

</details>

#### 缺口

- 真实账号与任务上的日报遗漏率未知
  **影响**：无法判断是否替代人工巡检
  **进一步探讨**：比较同一主题和时间段的人工／插件候选及理由

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 窗口何时计成功，失败如何重试？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

午间或夜间窗口打开时，读取今日挑中数量、已用窗口及在途状态，通过才尝试启动。打开日报时，以当日文件修改时间与大小组成的指纹是否变动判断产生结果；关闭日报则用进程退出码。成功消耗窗口，累计三次未产出也封住当天这一档，启动失败清理内存标记。报告变化与退出码只描述被选作完成代理的状态，不能证明报告合格，更不能证明通知送达。

关闭日报时日计数达到一轮就不再调度，且计数在 runDuty 返回是否已启动之前就持久增加，启动未成功也可能用掉当天这一次。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:1942-1978](https://github.com/c1overzz/dsh-bili-scroll/blob/9af983215cfe82117dff870b0d38021e53d18975/index.js#L1942-L1978)

报告指纹、成功判定和失败次数。

<details>
<summary>查看原文（37行）</summary>

```text
  const MAX_WINDOW_TRIES = 3
  let windowInFlight = null
  let windowReportBefore = null
  const windowReportStamp = () => {
    try {
      const f = join(outDir, `${dayKey()}.md`)
      const s = statSync(f)
      return `${s.mtimeMs}:${s.size}`
    } catch { return null }
  }
  const finishWindowRound = (code) => {
    if (!windowInFlight) return
    const key = windowInFlight
    windowInFlight = null
    // reportLevel=off 时压根没有报告可看 ⇒ 只能信退出码
    const produced = String(cfg.reportLevel || 'full') === 'off'
      ? code === 0
      : windowReportStamp() !== windowReportBefore
    try {
      const s = readJson(dutyStateFile, {})
      const tries = { ...(s.windowTries || {}) }
      const kname = key.split(':')[1] || key
      if (produced) {
        delete tries[key]
        bumpState({ windows: { ...(s.windows || {}), [key]: true }, windowTries: tries })
        log(`这一档（${kname}）跑成了 ⇒ 记为今天用过`)
      } else {
        tries[key] = Number(tries[key] || 0) + 1
        if (tries[key] >= MAX_WINDOW_TRIES) {
          bumpState({ windows: { ...(s.windows || {}), [key]: true }, windowTries: tries })
          log(`这一档（${kname}）试了 ${tries[key]} 次都没产出报告 ⇒ 今天不再重试`)
        } else {
          bumpState({ windowTries: tries })
          log(`这一档（${kname}）这一轮没产出报告（第 ${tries[key]} 次）⇒ 下一跳会再试，最多 ${MAX_WINDOW_TRIES} 次`)
        }
      }
    } catch (e) { log('记窗口结果出错（已兜住）：' + String(e?.message ?? e)) }
```

</details>

**依据 2 · 源码核查**：[index.js:1980-2008](https://github.com/c1overzz/dsh-bili-scroll/blob/9af983215cfe82117dff870b0d38021e53d18975/index.js#L1980-L2008)

定时器读配置与日状态再尝试启动。

<details>
<summary>查看原文（29行）</summary>

```text
  const tick = () => {
    try {
      refreshCfg()                    // ⭐ 定时器活得比设置页久：每一跳都重新读一遍配置
      if (!cfg.peakValley) return
      const now = new Date()
      const st = readJson(dutyStateFile, {})
      const today = dayKey(now)
      // ⭐ 闸门看的是「今天已经**挑到几条**」（从今天的报告里数出来），不是「跑了几轮」
      if (autoPickedToday(now) >= Number(cfg.perDay || 0)) return
      // ⭐ 「不写日报」那档没有报告可数 ⇒ 数不出条数就保守一点：一天只跑一轮
      if (String(cfg.reportLevel || 'full') === 'off' && roundsToday(now) >= 1) return
      for (const k of ['noon', 'night']) {
        if (!cfg[k]) continue
        if (!inWindow(now, WINDOWS[k])) continue
        const key = `${today}:${k}`
        if (st.windows?.[key]) continue
        if (windowInFlight === key) continue            // 同一档正在跑，等它的 exit 说话
        if (Number(st.windowTries?.[key] || 0) >= MAX_WINDOW_TRIES) {
          bumpState({ windows: { ...(st.windows || {}), [key]: true } })
          log(`这一档（${k}）已经试了 ${MAX_WINDOW_TRIES} 次都没产出报告 ⇒ 今天不再重试`)
          continue
        }
        windowInFlight = key
        windowReportBefore = windowReportStamp()
        bumpState({ count: roundsToday(now) + 1, lastRunAt: now.toISOString(), lastWhy: k })
        const started = runDuty(`window:${k}`)
        // 没起来（上一轮没完 / 跨宿主锁 / 找不到 dsh）⇒ 别让它卡在"进行中"
        if (!started?.started) windowInFlight = null
        return
```

</details>

**依据 3 · 源码核查**：[index.js:944-947](https://github.com/c1overzz/dsh-bili-scroll/blob/9af983215cfe82117dff870b0d38021e53d18975/index.js#L944-L947)

日轮数读取当日持久 count。

```text
  const roundsToday = (now = new Date()) => {
    const st = readJson(dutyStateFile, {})
    return st.day === dayKey(now) ? Number(st.count || 0) : 0
  }
```

**依据 4 · 源码核查**：[index.js:1987-2007](https://github.com/c1overzz/dsh-bili-scroll/blob/9af983215cfe82117dff870b0d38021e53d18975/index.js#L1987-L2007)

关日报时按日计数限制，调用前已增加，未起只清内存标记。

<details>
<summary>查看原文（21行）</summary>

```text
      // ⭐ 闸门看的是「今天已经**挑到几条**」（从今天的报告里数出来），不是「跑了几轮」
      if (autoPickedToday(now) >= Number(cfg.perDay || 0)) return
      // ⭐ 「不写日报」那档没有报告可数 ⇒ 数不出条数就保守一点：一天只跑一轮
      if (String(cfg.reportLevel || 'full') === 'off' && roundsToday(now) >= 1) return
      for (const k of ['noon', 'night']) {
        if (!cfg[k]) continue
        if (!inWindow(now, WINDOWS[k])) continue
        const key = `${today}:${k}`
        if (st.windows?.[key]) continue
        if (windowInFlight === key) continue            // 同一档正在跑，等它的 exit 说话
        if (Number(st.windowTries?.[key] || 0) >= MAX_WINDOW_TRIES) {
          bumpState({ windows: { ...(st.windows || {}), [key]: true } })
          log(`这一档（${k}）已经试了 ${MAX_WINDOW_TRIES} 次都没产出报告 ⇒ 今天不再重试`)
          continue
        }
        windowInFlight = key
        windowReportBefore = windowReportStamp()
        bumpState({ count: roundsToday(now) + 1, lastRunAt: now.toISOString(), lastWhy: k })
        const started = runDuty(`window:${k}`)
        // 没起来（上一轮没完 / 跨宿主锁 / 找不到 dsh）⇒ 别让它卡在"进行中"
        if (!started?.started) windowInFlight = null
```

</details>

#### 缺口

- 跨重启、日切及部分写入组合未实测
  **影响**：可能影响窗口累计与日志解释
  **进一步探讨**：在隔离环境验证未产出、部分产出、未启动和关闭日报四种状态

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 转写跨轮靠什么状态，能否证明不重复？

**研究主题**：功能与机制、贡献与相对优势、工程质量与复用、效果与总成本

#### 完整回答

新版先检查与视频标识关联的结果文件，再看运行标记的 PID 是否存活；进程内还有信号量。转写进程通过平台分支脱离 MCP 父进程并将输出重定向日志，记录子进程 PID。下一轮缺少内存任务时，根据磁盘作业映射恢复视频并区分完成、运行、错误与未知。文件存在不证明内容有效，提示另要求检查空产出。运行标记先读后写，代码未显示原子占有标记；固定源码不能证明多个独立进程同时冷启动时只建一个作业。磁盘复用有机会减少重复计算，跨重启成功率和 CPU 代价未测。

#### 证据与依据

**依据 1 · 源码核查**：[vendor/bilibili-mcp/mcp_server.py:1573-1599](https://github.com/c1overzz/dsh-bili-scroll/blob/9af983215cfe82117dff870b0d38021e53d18975/vendor/bilibili-mcp/mcp_server.py#L1573-L1599)

缓存命中、进程标记与进程内信号量的执行顺序。

<details>
<summary>查看原文（27行）</summary>

```text
    py, script, out = _transcribe_paths(bv)
    if not py:
        return str(script)      # script 位置放的是错误文案
    # ① 磁盘命中：上一轮（同进程或跨进程）已经写好了，直接读
    if out.exists():
        return _transcribe_read(out)
    running = out.parent / (bv + ".running")
    # ② 别的进程起的转写还活着 ⇒ 别再起一份（whisper 吃 CPU，多开互相拖死）
    if running.exists():
        try:
            other = int(running.read_text(encoding="utf-8").strip() or "0")
        except Exception:
            other = 0
        if other and _pid_alive(other):
            return "这条视频已经在转写了（另一个进程还活着）—— 下一轮再来取结果"
        try:
            running.unlink()
        except Exception:
            pass
    async with _TRANSCRIBE_SEM:
        if out.exists():
            return _transcribe_read(out)
        try:
            running.write_text(str(os.getpid()), encoding="utf-8")
        except Exception:
            pass
        log = out.parent / (bv + ".log")
```

</details>

**依据 2 · 源码核查**：[vendor/bilibili-mcp/mcp_server.py:1605-1648](https://github.com/c1overzz/dsh-bili-scroll/blob/9af983215cfe82117dff870b0d38021e53d18975/vendor/bilibili-mcp/mcp_server.py#L1605-L1648)

分平台启动子进程、结果及日志。

<details>
<summary>查看原文（44行）</summary>

```text
        try:
            kwargs = {}
            if os.name == "nt":
                kwargs["creationflags"] = (subprocess.CREATE_NEW_PROCESS_GROUP | subprocess.DETACHED_PROCESS)
            else:
                kwargs["start_new_session"] = True
            # ⭐ 用同步 Popen，不用 asyncio.create_subprocess_exec：
            #    asyncio 的 subprocess transport 在事件循环关闭时会把自己的子进程收掉
            #    （实测父进程退出后子进程跑不到 3 秒）；Popen + DETACHED_PROCESS 才是真脱身。
            proc = subprocess.Popen(
                [py, str(script), bv, "-o", str(out)],
                stdin=subprocess.DEVNULL,
                # 输出重定向到日志文件：父进程（MCP）退出后管道不会跟着断，子进程能安心写完
                stdout=logf if logf else subprocess.DEVNULL,
                stderr=logf if logf else subprocess.DEVNULL,
                env={**os.environ, "PYTHONUTF8": "1", "PYTHONIOENCODING": "utf-8"},
                **kwargs,
            )
        except Exception as e:
            if logf:
                try:
                    logf.close()
                except Exception:
                    pass
            try:
                running.unlink()
            except Exception:
                pass
            return "转写启动失败：" + str(e)
        try:
            running.write_text(str(proc.pid), encoding="utf-8")
        except Exception:
            pass
        # ③ 轮询等它跑完（最多 15 分钟）：拿「结果文件出现」当完成信号，
        #    不依赖管道 —— 这样父进程提前退出也不会影响子进程。
        import time as _time
        deadline = _time.monotonic() + _TRANSCRIBE_TIMEOUT
        try:
            while _time.monotonic() < deadline:
                if out.exists():
                    return _transcribe_read(out)
                if proc.poll() is not None:
                    break
                await asyncio.sleep(0.5)
```

</details>

**依据 3 · 源码核查**：[vendor/bilibili-mcp/mcp_server.py:1790-1818](https://github.com/c1overzz/dsh-bili-scroll/blob/9af983215cfe82117dff870b0d38021e53d18975/vendor/bilibili-mcp/mcp_server.py#L1790-L1818)

下轮工件恢复。

<details>
<summary>查看原文（29行）</summary>

```text
    denied = _guard("bili_transcribe_result")
    if denied:
        return json.dumps({"ok": False, "error": denied}, ensure_ascii=False)
    jid = str(job_id or "").strip()
    job = _TRANSCRIBE_JOBS.get(jid)
    if not job:
        # ⭐ 内存里没有 ⇒ 上一轮那个进程早退了，但转写结果可能已经落盘（#201）
        bv = _job_bvid(jid)
        if bv:
            out = DUTY_HOME / "tmp" / (bv + ".txt")
            if out.exists():
                return json.dumps({"ok": True, "state": "done", "bvid": bv, "text": _transcribe_read(out)},
                                  ensure_ascii=False)
            running = DUTY_HOME / "tmp" / (bv + ".running")
            pid = 0
            try:
                if running.exists():
                    pid = int(running.read_text(encoding="utf-8").strip() or "0")
            except Exception:
                pid = 0
            if pid and _pid_alive(pid):
                return json.dumps({
                    "ok": True, "state": "running", "bvid": bv, "text": "",
                    "hint": "转写进程还活着（轮次结束后它自己继续跑），这一轮先干别的",
                }, ensure_ascii=False)
            return json.dumps({
                "ok": True, "state": "error", "bvid": bv, "text": "转写进程已经结束，但没产出结果文件 —— 这条按「读不到」跳过",
            }, ensure_ascii=False)
        return json.dumps({"ok": False, "state": "unknown", "error": "没有这个 job（可能已经过期，或者 id 打错了）"}, ensure_ascii=False)
```

</details>

**依据 4 · 作者声明**：[prompts/duty.md:114-125](https://github.com/c1overzz/dsh-bili-scroll/blob/9af983215cfe82117dff870b0d38021e53d18975/prompts/duty.md#L114-L125)

异步处理及空结果复核属于作者流程。

<details>
<summary>查看原文（12行）</summary>

```text
  · ⭐ **推荐**：`bili_transcribe_start(bvid="BV...")` 立刻拿到 `job_id` ⇒ **这一轮先干别的**（写报告 / 记判重 / 发私信），
    下一轮或收尾前再用 `bili_transcribe_result(job_id)` 取；还是 `running` 就记一行「已排队，下一轮再判」
    （⭐ 转写进程会跨轮继续跑、结果落盘；已经转过的视频再调 `bili_transcribe` / `bili_transcribe_start` 会直接返回结果，不会重跑）
  · **一轮最多排一条**转写（whisper 吃 CPU，多开只会互相拖死）
  · `bili_transcribe(bvid)` 现在**最多只等 25 秒**：跑不完就把 `job_id` 交回给你（不会再让你干等到客户端超时）
    ⇒ 看到「已排进后台：job_id=…」就**别等**，先干别的，之后用 `bili_transcribe_result` 取
  · 🔴 **顺序红线**：报告 → 判重表 → 归档 → 私信，**这些落完地之后**才去做转写这种慢活
   ⚠️ **转写没装好（开头会告诉你）、或者你选择了不开转写时**：没字幕的视频只能跳过 ——
   但**跳过之前先用画面判断一次**（演示类必须看，见下面「什么时候该看画面」那一节），看过还是说不清才跳；
   并且**必须在报告里写一行「因无字幕跳过 N 条」**，别让它悄悄少几条（用户看不到"漏了什么"就以为全看过了）。
   ⚠️ **转写完先看一眼产出**（文件大小 / 有没有内容）✓：**空、0 字节、或只有「字幕byXX」一行** ⇒
   一律按"**这条视频没有语音**"处理（**不是 ASR 坏了** ✗）⇒ 记「跳过（无语音）」、继续下一条，
```

</details>

#### 缺口

- 平台上的子任务残留、占用时长及并发竞争未知
  **影响**：无法保证全局互斥或跨轮结果可靠
  **进一步探讨**：在无外发测试中观察父进程退出、任务状态和内容有效性

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样控制账号外发并定义有限试用？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断、新假设与验证、缺陷与关键质疑

#### 完整回答

频繁做同类筛选的人可先关评论、回复、私信及私信监听，检查实际值班工具清单。最小值班 profile 部署失败会退回 headless，权限应根据实际运行及状态核实。评论发送回执与公开可见应分开看，回查无命中也可能是排序或审核。采用负担包括宿主、账号和模型配置、转写资源、报告复核和失效后的清理。可试验将转写进程终态与文本有效解析分别落盘，对照现行文件和 PID，用空输出、被取消及跨轮中断比较错误分类。若漏报和复查负担没有改善，保留现有流程。

关闭模型互动还不足以进入只读范围。宿主收尾在退出码为零且 favFolderId 大于零时另起自动收藏；该后台路径重读配置和登录状态，从当天报告取候选并写入收藏夹。试用应显式关闭自动收藏，检查实际 profile，并使用无平台写权的测试账号，从而让配置之外的路径也不能产生写操作。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:1366-1398](https://github.com/c1overzz/dsh-bili-scroll/blob/9af983215cfe82117dff870b0d38021e53d18975/index.js#L1366-L1398)

工具可按配置限制，专用 profile 有备用部署路径。

<details>
<summary>查看原文（33行）</summary>

```text
  const mcpWhitelist = () => {
    const list = ['bili_search', 'bili_subtitle', 'bili_comments', 'bili_video_info',
      'bili_cover', 'bili_frames', 'bili_danmaku', 'bili_recommend']  // 看封面 / 画面帧 / 弹幕：只读，不需要额外的闸
    // ⭐⭐ 2.0.5（issue #96 安全加固）：值班轮改成最小权限 profile（没有 fs / shell / web）⇒
    //    写日报 / 判重表 / 归档、以及无字幕转写，全走这几只**固定路径的窄口工具** ✓
    list.push('duty_paths', 'duty_report_append', 'duty_seen_append', 'duty_digest_append', 'duty_seen_recent')
    // ⭐ 2026-10-25：转写改成 job 模型（start / result）—— 慢活不该占住一次工具调用；
    //    老的 bili_transcribe 还留着（仍能用，但它会等到跑完，别在一轮里连用两条）
    if (cfg.asrInstalled !== false) list.push('bili_transcribe', 'bili_transcribe_start', 'bili_transcribe_result')
    // ⭐⭐ 2.0.4（第三方体检第 3 条）：**"只发私信"时评论通道必须硬关** —— 以前只看 autoComment，
    //    用户以前开过自动评论、后来切到"只私信"，那个 true 还在 config 里 ⇒ 评论工具照样下发 ✗
    const dmOnly = String(cfg.dmMode || '').trim() === 'only'
    if (!dmOnly && (cfg.autoComment || cfg.replyToComments)) list.push('bili_reply')
    // ⭐ 2026-10-19（issue #25 / #16 的实证，做法参考社区 PR #37）：私信开着却忘了给 bili_send_message ⇒
    //   模型手里压根没有这只工具 ⇒ 表现成"开关也开了、这一轮也跑了，但从来没发出去过" ✗
    //   ⇒ dmMode 不是 off、且填了收件人 UID 才放进去（关着就不给，白名单别松）
  if (String(cfg.dmMode || 'off') !== 'off' || cfg.dmWatch) list.push('bili_send_message')   // 2026-10-21：UID 可能靠昵称查，别再拿 dmUid>0 当条件
    return list
  }


  // ⭐⭐ 2.0.5（issue #96 / PR #97 思路）：把「值班轮专用 profile」铺到 <DSH_HOME>/profiles/bili-duty/
  //    · 组成 = dsh-base + dsh-headless + 我们那层 cordis.patch.yml（关掉 fs / shell / web / subagent / skill…）
  //    · 铺不上就明确退回 headless，并在日志里说清"这一轮不是最小权限"（失败要出声）
  let dutyProfileState = 'unknown'   // ok / missing / failed
  const dutyProfileDir = join(dirname(stateDir), 'profiles', 'bili-duty')
  const ensureDutyProfile = () => {
    try {
      const src = join(pluginDir, 'profile-template', 'bili-duty')
      if (!existsSync(src)) { dutyProfileState = 'missing'; return false }
      mkdirSync(dirname(dutyProfileDir), { recursive: true })
      // 每次启动都覆盖（模板很小；这是安全边界，用户改它也会被覆盖）
      cpSync(src, dutyProfileDir, { recursive: true, force: true })
```

</details>

**依据 2 · 源码核查**：[index.js:1557-1577](https://github.com/c1overzz/dsh-bili-scroll/blob/9af983215cfe82117dff870b0d38021e53d18975/index.js#L1557-L1577)

回执与公共页面可见的证据区别。

<details>
<summary>查看原文（21行）</summary>

```text
  /**
   * ⭐ 评论发出后复核（2026-10-16 加的行 —— 起因是用户在评论区反馈
   *    「**回执成功不等于公开可见，新号会被压审**」）：
   * 那一轮的 `bili_reply` 回"发送成功"只代表**接口收了**；新号 / 风控会让它进审核，
   * 那时候连 @ 通知都不会推 ⇒ 插件以为发了、下一轮又不再发 ⇒ **一条都没到人**。
   * 所以由**宿主**（有网络、有凭证、不受沙箱限制）去拉一次评论列表 / 楼中楼来核。
   * ⚠️ 措辞守则：看不到写「**没查到**」，**绝不写"没发出去"**（翻页/热度排序都会漏）。
   */
  let verifying = false
    // ⭐ #137：这一轮"投递层面"的实情，收尾写进报告（免得以为发了、晚上才发现没收到）
    // ⭐ #155：roundNotes 只管这一轮（runDuty 开跑前清空）；startupNotes 是启动时的告警，要重启才变，每轮都还算数
    const roundNotes = []
    const startupNotes = []
  const runVerify = async (why = 'manual') => {
    if (verifying) return { ok: false, error: '上一次复核还没跑完，等它完事' }
    verifying = true
    try {
      log(`评论复核开始（${why}）`)
      const r = await verifyRecent(stateDir, { log })
      // ⭐ #135：没有结果时 r.text 只是一句没标题的提示，写进去每轮多一行，还会把已有的真结果冲掉
      const f = r.checked.length ? appendVerifyToReport(stateDir, r.text) : null
```

</details>

**依据 3 · 源码核查**：[vendor/bilibili-mcp/mcp_server.py:1796-1818](https://github.com/c1overzz/dsh-bili-scroll/blob/9af983215cfe82117dff870b0d38021e53d18975/vendor/bilibili-mcp/mcp_server.py#L1796-L1818)

作业状态基于文件/PID，提供比较基线。

<details>
<summary>查看原文（23行）</summary>

```text
        # ⭐ 内存里没有 ⇒ 上一轮那个进程早退了，但转写结果可能已经落盘（#201）
        bv = _job_bvid(jid)
        if bv:
            out = DUTY_HOME / "tmp" / (bv + ".txt")
            if out.exists():
                return json.dumps({"ok": True, "state": "done", "bvid": bv, "text": _transcribe_read(out)},
                                  ensure_ascii=False)
            running = DUTY_HOME / "tmp" / (bv + ".running")
            pid = 0
            try:
                if running.exists():
                    pid = int(running.read_text(encoding="utf-8").strip() or "0")
            except Exception:
                pid = 0
            if pid and _pid_alive(pid):
                return json.dumps({
                    "ok": True, "state": "running", "bvid": bv, "text": "",
                    "hint": "转写进程还活着（轮次结束后它自己继续跑），这一轮先干别的",
                }, ensure_ascii=False)
            return json.dumps({
                "ok": True, "state": "error", "bvid": bv, "text": "转写进程已经结束，但没产出结果文件 —— 这条按「读不到」跳过",
            }, ensure_ascii=False)
        return json.dumps({"ok": False, "state": "unknown", "error": "没有这个 job（可能已经过期，或者 id 打错了）"}, ensure_ascii=False)
```

</details>

**依据 4 · 源码核查**：[index.js:1887-1893](https://github.com/c1overzz/dsh-bili-scroll/blob/9af983215cfe82117dff870b0d38021e53d18975/index.js#L1887-L1893)

退出收尾触发宿主独立自动收藏。

```text
      finishWindowRound(code)     // ⭐ 2.5.2（#195）：必须在补占位报告之前判断"这一轮到底写没写"
      stubReportIfMissing(code)   // ⭐ 没写报告就补一份占位 —— 别让使用者什么都看不到
      try { writeRoundNotesToReport() } catch { /* 写不进去也不能炸 */ }
    // ⭐ 2026-10-20：这一轮跑成了、并且使用者选了收藏夹 ⇒ 把挑中的存进去（后台做，别拖住收尾）
    if (code === 0 && Number(cfg.favFolderId) > 0) {
      favToday('auto').catch((error) => log('自动收藏出错（已兜住）：' + String(error?.message ?? error)))
    }
```

**依据 5 · 源码核查**：[index.js:2418-2441](https://github.com/c1overzz/dsh-bili-scroll/blob/9af983215cfe82117dff870b0d38021e53d18975/index.js#L2418-L2441)

宿主重读收藏配置，以实际账号向目标收藏夹逐条写入。

<details>
<summary>查看原文（24行）</summary>

```text
  let favBusy = false
  const favToday = async (why = 'manual') => {
    if (favBusy) return { ok: false, error: '上一次收藏还没跑完，等它完事' }
    favBusy = true
    try {
      refreshCfg()
      const fid = Math.max(0, Math.floor(Number(cfg.favFolderId) || 0))
      if (fid <= 0) return { ok: false, error: '还没选收藏夹（设置页「自动收藏到」选一个）' }
      if (!hasCredential()) return { ok: false, error: '还没扫码登录 B站' }
      const script = join(stateDir, 'favops.py')
      if (!existsSync(script)) return { ok: false, error: 'favops.py 不在家里（重启一次 dsh 会自动铺好）' }
      const report = join(outDir, `${dayKey()}.md`)
      const ids = pickIdsFromReport(report)
      if (!ids.length) return { ok: false, error: '今天的报告里没有挑中的视频（行首 ### BV号 那些）' }
      const failures = []
      let added = 0
      for (const bv of ids) {
        const r = await favOps(['add', bv, String(fid)])
        if (r && r.ok) added++
        else failures.push(bv + ': ' + ((r && r.error) || '未知原因'))
      }
      log(`自动收藏（${why}）：${added}/${ids.length} 条` + (failures.length ? '，失败 ' + failures.length : ''))
      if (failures.length) log('  收藏失败明细：' + failures.slice(0, 5).join(' | '))
      return { ok: true, added, total: ids.length, failures }
```

</details>

#### 缺口

- 账号外发有效性、真实成本和同任务改善未知
  **影响**：不宜据源码开启自动外发
  **进一步探讨**：非外发试用，工具、报告或转写状态不符即退出

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
