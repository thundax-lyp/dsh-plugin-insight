# 抖音日常

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[5c3a644](https://github.com/kdcadmin/dsh_douyin_tools/tree/5c3a644d3586d81e9473b14ad76b7776d7137b93)

<!-- BEGIN META -->
[![GitHub ★ 54](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=54&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/kdcadmin/dsh_douyin_tools)
<!-- END META -->

> **功能**：将公开内容候选、日报及可选账号操作接到 DSH。

> **亮点**：按日和分轮编排候选、报告及带确认的账号动作。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：报告和平台回执各有含义，功能关闭与实际资料退出还需复核。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 谁用它查看日报，宿主如何接入？](#detail-section-11)
  - [Q02 · 对外动作何时允许和确认？](#detail-section-12)
  - [Q03 · 哪种小场景值得观察，可怎样退出？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：个人希望以简报减少进入社交平台反复筛选内容的时间。

手工浏览、收藏，按链接提供自己的摘要。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 日报 | 展示每日候选 | 摘要需核查 |
| 动作状态 | 区分未知及完成 | 实际外部可见性需验证 |
| 开关 | 配置动作与日报 | 不同能力需分别核对 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH、Node | 插件运行需要 | 挂载设置 | 沿用手工 |
| 可用模型及媒体工具 | 内容理解需要 | 输出摘要 | 手工检查 |
| 账号授权与平台兼容 | 各外部动作需要 | 提交外部动作 | 保持关闭 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户选公开内容 | 有人工对照 |
| 比较 | 检查日报候选和依据 | 遇到错误回读来源 |
| 退出 | 确认资料及状态 | 停用即回手工 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 宿主与配置 | 确认权限 | 耗时未知 |
| 持续 | 模型和媒体处理 | 核对摘要 | 未测成本 |
| 停用 | 留存及日志 | 核对资料和关闭 | 未实跑 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 日报 | 按设置汇总 | 内容质量 |
| 边界 | 默认外部动作关闭 | 配置覆盖和回执 |
| 节时 | 减少查阅入口 | 总体收益 |

> **思考**：报告和平台回执各有含义，功能关闭与实际资料退出还需复核。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：按日和分轮编排候选、报告及带确认的账号动作。[Q01](#research-q01) [Q02](#research-q02)

日报、动作发起、平台确认和本地状态属于不同过程。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

报告和平台回执各有含义，功能关闭与实际资料退出还需复核。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

用人工收藏作基线，先观察公开候选与本地报告，不开展账号动作。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码确认报告、默认动作关及确认判断，未跑宿主、平台或模型。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、index.js、lib/actions.mjs、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包的报告与动作状态代表路径，未装载账号或运行目标代码。
- 下一步：以公开或合成样本检查日报和停止条件。

**分析版本**

- **仓库**：[kdcadmin/dsh_douyin_tools](https://github.com/kdcadmin/dsh_douyin_tools)
- **版本号**：0.2.9（[固定提交 5c3a644](https://github.com/kdcadmin/dsh_douyin_tools/tree/5c3a644d3586d81e9473b14ad76b7776d7137b93)）
- **版本日期**：2026-11-11（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

只核对少量公开候选的摘要可能省浏览时间，以准确度和实际操作成本验证。[Q03](#research-q03)

以公开或合成样本检查日报和停止条件。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 2 | 6358 | 5651 | 550 | — |
| .md | source | 6 | 1512 | — | — | 21269 |
| .mjs | source | 10 | 1051 | 810 | 187 | — |
| .mjs | test | 11 | 651 | 636 | 12 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/kdcadmin/dsh_douyin_tools/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/kdcadmin/dsh_douyin_tools/issues?q=is%3Aissue+created%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/kdcadmin/dsh_douyin_tools/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查日报、确认、退出和采用。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 谁用它查看日报，宿主如何接入？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

想少花时间浏览内容的人可以让 DSH 提出候选并把结果写成每日本地报告，较手动逐条保存多了统一整理入口。宿主补丁加载设置及运行逻辑。可设日报为简版、完整版或关闭；运行轮结果同时带候选计数、报告路径和动作，报告存在不能证明内容实际准确。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:14-19](https://github.com/kdcadmin/dsh_douyin_tools/blob/5c3a644d3586d81e9473b14ad76b7776d7137b93/cordis.patch.yml#L14-L19)

宿主实例装载。

```text
- insert:
    - id: douyin-life
      name: dsh-douyin-life
      config:
        # 真正的用户配置在插件自己的 config.json / 设置里，这里只放默认值
        enabled: true
```

**依据 2 · 源码核查**：[index.js:303-316](https://github.com/kdcadmin/dsh_douyin_tools/blob/5c3a644d3586d81e9473b14ad76b7776d7137b93/index.js#L303-L316)

宿主默认及报告设置。

<details>
<summary>查看原文（14行）</summary>

```text

  const DEFAULTS = {
    perDay: 5, peakValley: false, noon: true, night: true,
    autoLike: false, autoComment: false, autoPublish: false, autoClean: true, replyWorksDays: 3,
    mentionName: '', commentPerRound: 1, keywords: [],
    pythonPath: 'python', dshBin: '', headlessProfile: 'headless', overlayMcp: true,
    workspace: '', reportLevel: 'full',
    personaPrompt: '',
    memory: true,
    autoReply: false, replyPerRun: 3, replyPerDay: 10, replyAllDay: true, replyRandom: true, replyVideoIds: '', replyOneShot: true, myNickname: '', modelShareNote: true, replyOncePerUser: false, replyIntervalMin: 30, skipLive: true, shareToNick: '', streakSticker: '大肥鱼', streakNick: '', streakPerDay: 1, askDoubao: false,
    headlessModel: '',
    shareWithNote: true, shareNote: '', sharePerDay: 10, pickPerRound: 2, watchBeforeAct: true, watchSeconds: 90, watchFrames: 10, skipOverMin: 60, skimOverMin: 5, autoCommentPlain: false, plainCommentPerDay: 10, msgAllowTo: '', dmAutoReply: true, dmAutoIntervalSec: 15, dmReply: false, dmReplyOnlyTo: '', dmReplyPerContact: 1, dmReplyPerDay: 5, dmFastReply: true, dmFastProvider: '', dmFastModel: '', dmFastReasoning: 'off', dmFastVision: true, dmFastVisionModel: 'qwen3-vl-plus', dmFastImageAttach: true, dmAssumeInbound: false, dmDuringHeadless: true, localRound: true,
    comfyUrl: '',
    comfyOutputDir: '',
```

</details>

**依据 3 · 源码核查**：[index.js:3728-3740](https://github.com/kdcadmin/dsh_douyin_tools/blob/5c3a644d3586d81e9473b14ad76b7776d7137b93/index.js#L3728-L3740)

按日与额度确定本轮。

<details>
<summary>查看原文（13行）</summary>

```text
    const roundReport = reportFileOf(roundDate)
    const quota = Math.max(0, Number(cfg.perDay) || 0)
    const picked = countPickedToday()
    // perDay=0 表示「不自动刷」，但手动点「现在跑一轮」仍应能跑（最多一轮的 pickPerRound）
    // 额度按挑中的条数算。只点赞、没转写的也占名额，否则每天条数挡不住重复开一轮。
    const left = quota > 0
      ? Math.max(0, quota - picked)
      : (opts.manual ? Math.max(1, Number(cfg.pickPerRound) || 2) : 0)
    if (left <= 0) {
      return { ok: true, picked: 0, skipped: quota > 0 ? `今天已经挑够 ${quota} 条了（不再重复挑）` : '每天最多挑几条=0，已停止自动刷', report: roundReport, actions: [] }
    }
    const notes = []
    let items = []
```

</details>

**依据 4 · 源码核查**：[index.js:3805-3818](https://github.com/kdcadmin/dsh_douyin_tools/blob/5c3a644d3586d81e9473b14ad76b7776d7137b93/index.js#L3805-L3818)

候选及报告实际写入。

<details>
<summary>查看原文（14行）</summary>

```text
        '',
      )
      try { await call('douyin_thumb', { aweme_id: v.aweme_id }, { timeoutMs: 90_000 }) } catch { /* 截图失败不影响 */ }
    }
    try {
      mkdirSync(outDir, { recursive: true })
      if (cfg.reportLevel !== 'off') appendFileSync(roundReport, "\n" + (cfg.reportLevel === 'brief' ? lines.filter(l => !/^[-] (作者|点赞|为什么)/.test(l)) : lines).join("\n") + "\n", 'utf8')
    } catch (e) {
      return { ok: false, error: '报告写不进去：' + String(e?.message ?? e), notes }
    }

    const selected = readLedger()
    for (const v of take) selected.picks[`${roundDay}:${v.aweme_id}`] = { ...v, day: roundDay, at: new Date().toISOString(), source: 'local' }
    writeLedger(selected)
```

</details>

#### 缺口

- 未验真实浏览、模型与报告。
  **影响**：候选相关性和节时未知。
  **进一步探讨**：比较用户已持有的公开样本与手工摘要。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 对外动作何时允许和确认？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

自动点赞、评论、发布默认关闭，查看当前保存设置比假定默认更可靠。动作路径会检查额度，将 pending 写入本地后才能调用外部动作。明确平台确认时才记录 succeeded；未知和部分结果单列，默认不会当成功重发。未知状态需要由人核对，失去回执不表示对方没看到。这个机制降低重复的意图不能等同于完整防重复或所有通道的权限隔离。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:303-316](https://github.com/kdcadmin/dsh_douyin_tools/blob/5c3a644d3586d81e9473b14ad76b7776d7137b93/index.js#L303-L316)

点赞、评论及发布默认关闭。

<details>
<summary>查看原文（14行）</summary>

```text

  const DEFAULTS = {
    perDay: 5, peakValley: false, noon: true, night: true,
    autoLike: false, autoComment: false, autoPublish: false, autoClean: true, replyWorksDays: 3,
    mentionName: '', commentPerRound: 1, keywords: [],
    pythonPath: 'python', dshBin: '', headlessProfile: 'headless', overlayMcp: true,
    workspace: '', reportLevel: 'full',
    personaPrompt: '',
    memory: true,
    autoReply: false, replyPerRun: 3, replyPerDay: 10, replyAllDay: true, replyRandom: true, replyVideoIds: '', replyOneShot: true, myNickname: '', modelShareNote: true, replyOncePerUser: false, replyIntervalMin: 30, skipLive: true, shareToNick: '', streakSticker: '大肥鱼', streakNick: '', streakPerDay: 1, askDoubao: false,
    headlessModel: '',
    shareWithNote: true, shareNote: '', sharePerDay: 10, pickPerRound: 2, watchBeforeAct: true, watchSeconds: 90, watchFrames: 10, skipOverMin: 60, skimOverMin: 5, autoCommentPlain: false, plainCommentPerDay: 10, msgAllowTo: '', dmAutoReply: true, dmAutoIntervalSec: 15, dmReply: false, dmReplyOnlyTo: '', dmReplyPerContact: 1, dmReplyPerDay: 5, dmFastReply: true, dmFastProvider: '', dmFastModel: '', dmFastReasoning: 'off', dmFastVision: true, dmFastVisionModel: 'qwen3-vl-plus', dmFastImageAttach: true, dmAssumeInbound: false, dmDuringHeadless: true, localRound: true,
    comfyUrl: '',
    comfyOutputDir: '',
```

</details>

**依据 2 · 源码核查**：[index.js:698-729](https://github.com/kdcadmin/dsh_douyin_tools/blob/5c3a644d3586d81e9473b14ad76b7776d7137b93/index.js#L698-L729)

重发闸、先保存状态和之后的归类。

<details>
<summary>查看原文（32行）</summary>

```text
      const old = ledger.actions[key]
      if (old && ['pending', 'unknown', 'interrupted', 'succeeded'].includes(old.status) && !force) {
        const held = old.status === 'succeeded'
          ? '该动作已完成，未重复发送'
          : '此前发送没有平台回执，未自动重发。请先核对会话，确认没有发出再处理'
        return { ok: false, already: old.status === 'succeeded', status: old.status, verified: false, error: held }
      }
      const uncertain = Object.values(ledger.actions).filter(a => a.day === dayKey() && a.kind === kind && ['pending','unknown'].includes(a.status)).length
      used = Math.max(used, Object.values(ledger.actions).filter(a => a.day === dayKey() && a.kind === kind && a.status === 'succeeded').length)
      if (!force && used + uncertain >= Number(cap)) return { ok: false, blocked: true, cap, error: '该动作今日额度已用完或有待确认发送' }
      if (context.origin === 'headless') {
        const roundCap = kind === 'comment' || kind === 'plain' ? cfg.commentPerRound : kind === 'reply' ? cfg.replyPerRun : Infinity
        const roundUsed = Object.values(ledger.actions).filter(a => a.runId === context.runId && (['comment','plain'].includes(kind) ? ['comment','plain'].includes(a.kind) : a.kind === kind) && a.status !== 'failed').length
        if (roundUsed >= roundCap) return { ok: false, blocked: true, error: '本轮动作额度已用完' }
        if (aid && !['publish','reply'].includes(kind) && !ledger.picks[`${dayKey()}:${aid}`]) {
          if (countWatchedToday() >= Number(cfg.perDay || 0)) return { ok: false, blocked: true, error: '今日看片额度已用完' }
          ledger.picks[`${dayKey()}:${aid}`] = { day: dayKey(), aweme_id: aid, source: 'headless-action', runId: context.runId }
        }
      }
      if (force) key += ':' + randomUUID()
      ledger.actions[key] = { day: dayKey(), at: new Date().toISOString(), runId: context.runId || '', kind, status: 'pending', awemeId: aid, peer: nick }
      writeLedger(ledger) // Failure here prevents the external side effect.
      let result
      try { result = await invoke() } catch (e) { result = { ok: false, status: 'unknown', error: String(e?.message || e) } }
      // 分享这类动作：只要确实点了分享（clicked），就算操作过，允许上层继续补附言；
      // 但仍然标 unknown，不谎报「已确认」。
      if (kind === 'share' && result && result.clicked && !confirmed(result)) {
        result = { ...result, ok: true, status: 'unknown', error: '已点击分享（回执未确认）' }
      } else if (result.ok && !confirmed(result)) result = { ...result, ok: false, status: 'unknown', error: '已操作但未取得平台确认，未记成功且不会自动重发' }
      const next = readLedger()
      next.actions[key] = { ...next.actions[key], status: confirmed(result) ? 'succeeded' : ['unknown','partial'].includes(result.status) ? 'unknown' : 'failed', finishedAt: new Date().toISOString(), platformId: result.cid || result.messageId || result.platformId || result.aweme_id || '' }
      writeLedger(next)
```

</details>

**依据 3 · 源码核查**：[lib/actions.mjs:50-52](https://github.com/kdcadmin/dsh_douyin_tools/blob/5c3a644d3586d81e9473b14ad76b7776d7137b93/lib/actions.mjs#L50-L52)

确认需要成功、已验证且无需登录。

```text
}

export const confirmed = r => Boolean(r && typeof r === 'object' && !Array.isArray(r) && r.ok === true && r.verified === true && !r.needLogin)
```

#### 缺口

- 真实已发未确认及重新授权表现未测。
  **影响**：状态与外部可见可能不一致。
  **进一步探讨**：先用隔离和模拟输入检查状态，不执行账号动作。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 哪种小场景值得观察，可怎样退出？

**研究主题**：采用判断、效果与总成本、新假设与验证、依赖、兼容与流程

#### 完整回答

已有少量公开候选的人可先比较手工摘要与只查看日报的用时、推荐理由准确性和过时内容计数。真实浏览还涉及账号、自动化兼容、媒体处理和模型成本，应核对是否确有必要。出现摘要证据不足、应用留下未知外部动作或不能核查账号退出时，继续用手工收藏，不启动自动互动或发布。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:33-55](https://github.com/kdcadmin/dsh_douyin_tools/blob/5c3a644d3586d81e9473b14ad76b7776d7137b93/package.json#L33-L55)

分发的媒体理解、Python 组件和宿主要求。

<details>
<summary>查看原文（23行）</summary>

```text
  "files": [
    "index.js",
    "client.js",
    "cordis.patch.yml",
    "lib/",
    "prompts/",
    "docs/AGENT_ONBOARDING.md",
    "vendor/douyin-mcp/mcp_server.py",
    "vendor/douyin-mcp/requirements.txt",
    "video-understanding-lab/run.py",
    "video-understanding-lab/lab.py",
    "video-understanding-lab/asr.py",
    "video-understanding-lab/media.py",
    "video-understanding-lab/capture.py",
    "video-understanding-lab/evidence.py",
    "video-understanding-lab/replay.py",
    "README.md",
    "SPEC.md",
    "LICENSE"
  ],
  "engines": {
    "dsh": ">=0.1.7-rc.1",
    "node": ">=22"
```

</details>

**依据 2 · 源码核查**：[index.js:3728-3740](https://github.com/kdcadmin/dsh_douyin_tools/blob/5c3a644d3586d81e9473b14ad76b7776d7137b93/index.js#L3728-L3740)

不继续选取与每日额度。

<details>
<summary>查看原文（13行）</summary>

```text
    const roundReport = reportFileOf(roundDate)
    const quota = Math.max(0, Number(cfg.perDay) || 0)
    const picked = countPickedToday()
    // perDay=0 表示「不自动刷」，但手动点「现在跑一轮」仍应能跑（最多一轮的 pickPerRound）
    // 额度按挑中的条数算。只点赞、没转写的也占名额，否则每天条数挡不住重复开一轮。
    const left = quota > 0
      ? Math.max(0, quota - picked)
      : (opts.manual ? Math.max(1, Number(cfg.pickPerRound) || 2) : 0)
    if (left <= 0) {
      return { ok: true, picked: 0, skipped: quota > 0 ? `今天已经挑够 ${quota} 条了（不再重复挑）` : '每天最多挑几条=0，已停止自动刷', report: roundReport, actions: [] }
    }
    const notes = []
    let items = []
```

</details>

**依据 3 · 源码核查**：[index.js:719-737](https://github.com/kdcadmin/dsh_douyin_tools/blob/5c3a644d3586d81e9473b14ad76b7776d7137b93/index.js#L719-L737)

未知和确认分开。

<details>
<summary>查看原文（19行）</summary>

```text
      writeLedger(ledger) // Failure here prevents the external side effect.
      let result
      try { result = await invoke() } catch (e) { result = { ok: false, status: 'unknown', error: String(e?.message || e) } }
      // 分享这类动作：只要确实点了分享（clicked），就算操作过，允许上层继续补附言；
      // 但仍然标 unknown，不谎报「已确认」。
      if (kind === 'share' && result && result.clicked && !confirmed(result)) {
        result = { ...result, ok: true, status: 'unknown', error: '已点击分享（回执未确认）' }
      } else if (result.ok && !confirmed(result)) result = { ...result, ok: false, status: 'unknown', error: '已操作但未取得平台确认，未记成功且不会自动重发' }
      const next = readLedger()
      next.actions[key] = { ...next.actions[key], status: confirmed(result) ? 'succeeded' : ['unknown','partial'].includes(result.status) ? 'unknown' : 'failed', finishedAt: new Date().toISOString(), platformId: result.cid || result.messageId || result.platformId || result.aweme_id || '' }
      writeLedger(next)
      if (confirmed(result)) {
        if (kind === 'comment') noteComment({ aweme_id: aid, text: args.text })
        if (kind === 'plain') notePlainComment(aid, args.text)
        if (kind === 'reply') noteReply(args.reply_cid, { aweme_id: aid, text: args.text, ok: true })
        if (kind === 'share') noteShare(aid, { to: nick })
        if (kind === 'publish') notePublish(videoKey(args.video_path), { video: args.video_path, title: args.title, draft: args.draft, url: result.url || '', awemeId: result.aweme_id || '', draftId: result.draftId || '' })
      }
      return result
```

</details>

#### 缺口

- 没有实际运行、费用或账号兼容证据。
  **影响**：一次样例无法预测真实每日效果。
  **进一步探讨**：以合成报告、公开样本和人工摘要对照。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
