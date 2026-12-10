# DSH Sweeper

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[dd6f8a0](https://github.com/Dushiqi1987/dsh-sweeper/tree/dd6f8a004625454a95b2536900f4be40f1f067c6)

<!-- BEGIN META -->
[![GitHub ★ 104](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=104&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Dushiqi1987/dsh-sweeper) [![npm 30d 16,703](https://img.shields.io/static/v1?label=npm+30d&message=16%2C703&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-sweeper) [![最新发布 2026-12-10](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-10&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-sweeper)
<!-- END META -->

> **功能**：从 DSH 历史对话识别临时文件和工具产物，支持模型复核，并将选中的文件移入可尝试恢复的插件回收站。

> **亮点**：[Q01](#research-q01) 与 [Q02](#research-q02) 支持的贡献是把会话账本、文件状态复核和批次回收放在同一设置入口，帮助用户按产生及使用上下文核对产物。

> **主要限制**：[Q02](#research-q02) 和 [Q03](#research-q03) 显示，模型复核默认可移动静态安全档中的部分文件；移动与逐项记录之间也存在故障窗口。结果仍需核对回收记录和实际内容。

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
  - [Q01 · 相对按大小或日期手工清理，静态扫描提供哪些可信线索？](#detail-section-11)
  - [Q02 · 设置页选项如何变成移动、恢复或永久删除？](#detail-section-12)
  - [Q03 · 模型路径能看到什么，模型选择能否直接驱动移动？](#detail-section-13)
  - [Q04 · 什么人值得用，哪种范围仍需观察？](#detail-section-14)
  - [Q05 · 批量移动能否提供更强的可恢复凭据？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：频繁用 DSH 生成临时脚本、工具长输出或缓存文件的用户，可按来源会话和后续使用线索排查哪些对象还能丢弃。

文件管理器按大小和日期整理可以覆盖许多简单目录。这里增加的线索是源会话、工具调用及后续使用，帮助回到上下文确认归属。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 静态扫描 | 按历史会话识别临时产物并分档 | 日志与路径覆盖有限，可纯本地使用 |
| 手工移入回收站 | 将获确认的候选移入批次目录 | 会重查当前列表及文件条件 |
| 模型复核 | 对候选清单分档或提出反问 | 需宿主模型，入口可自动移动部分候选 |
| 深度清理 | 按会话汇总上下文与模型候选 | 会发送摘要或元数据，应用候选仍需后续操作 |
| 批次恢复 | 回到有效且未占用的原位置 | 缺映射或目标冲突时不能保证恢复 |
| 彻底删除 | 永久清空一个回收批次 | 需明确确认，回收能力随之消失 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Web 宿主与会话持久层 | 静态路径必需 | 提供设置入口、Web 路由和历史事件 | 无法查历史账本 |
| 本机文件权限与插件回收区 | 移动恢复必需 | 核对源对象和保存批次 | 拒绝或返回逐项失败 |
| Git 核验 | Git 工作区中影响分档 | 确认候选未被跟踪 | 核不清时受保护 |
| DSH 模型路由 | 模型功能必需 | 分档和按会话分析 | 静态扫描仍可独立使用 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 建测试范围 | 用户在独立配置准备可丢件 | 数据归属和预期用途明确 |
| 读取报告 | 用户查看来源、日志缺口和保护项 | 只选能确认可丢的文件 |
| 移动并观察 | 用户手工确认少量项目 | 成功数、拒绝原因与实际文件状态对得上 |
| 恢复验证 | 用户还原批次并检查内容 | 冲突或丢记录时停止后续回收操作 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 需要宿主及测试文件容量 | 安装、会话和回收区核对 | 时长未测 |
| 持续使用 | 本地磁盘、可选模型 token | 审核来源、路径和共享使用 | 当前用量、频次未知 |
| 失败恢复 | 跨卷可能需要额外容量 | 处理目标冲突与缺映射 | 不能承诺无损恢复 |
| 退出 | 已移入回收区的内容继续占空间 | 逐批确认恢复或清空 | 停用入口不逆转移动 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 候选归因 | 依据会话、工具和磁盘状态记录理由 | 外部文件使用是否遗漏及误标率 |
| 批次回收 | 路径重查、日志和冲突拒绝 | 故障前后恢复率或跨卷完整性 |
| 实际容量改善 | 移走的是文件，彻底删除可减少回收区占用 | 当前释放空间及相对手工收益 |
| 模型辅助 | 复核与深度分析有明确调用、反馈和执行边界 | 建议准确率、费用和隐私条件 |

> **思考**：[Q02](#research-q02) 和 [Q03](#research-q03) 显示，模型复核默认可移动静态安全档中的部分文件；移动与逐项记录之间也存在故障窗口。结果仍需核对回收记录和实际内容。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 与 [Q02](#research-q02) 支持的贡献是把会话账本、文件状态复核和批次回收放在同一设置入口，帮助用户按产生及使用上下文核对产物。

[Q01](#research-q01) 将不可读日志按证据缺口处理，避免把已知不全的记录直接当成安全许可。[Q02](#research-q02) 的批次回执能定位部分故障和恢复冲突，维护时还需要明确定义移动成功但回执未知的状态。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 和 [Q03](#research-q03) 显示，模型复核默认可移动静态安全档中的部分文件；移动与逐项记录之间也存在故障窗口。结果仍需核对回收记录和实际内容。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 建议个人独立配置先看静态扫描，核对可重建样本后验证恢复。若看起来有日志缺口或是项目文件，保留并手工确认；涉及模型功能先核对该入口是否移动文件及宿主数据处理。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持会话扫描、批次回收与模型接线。当前宿主运行、误标率、全周期磁盘与恢复效果未验证。先登记移动意图是待验证设计。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、lib/client.js、lib/index.js、lib/scan.js、lib/trash.js、lib/review.js、lib/deep.js、lib/deep-agent.js、lib/fs-tools.js、README.md、docs/verification.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：检查固定提交的 DSH 组合接线、扫描、回收站及模型路径。未运行插件、发起模型请求、装入宿主或清理文件；作者报告独立保留其版本和范围。仓库内的浏览器状态数据没有作为研究证据引入。
- 下一步：以独立 profile 和已知真值的测试文件核实报告、路径冲突和恢复后的内容；观察回收前后同卷及跨卷容量，再评估真实任务是否值得临时文件清理的额外流程。

**分析版本**

- **仓库**：[Dushiqi1987/dsh-sweeper](https://github.com/Dushiqi1987/dsh-sweeper)
- **版本号**：1.5.52（[固定提交 dd6f8a0](https://github.com/Dushiqi1987/dsh-sweeper/tree/dd6f8a004625454a95b2536900f4be40f1f067c6)）
- **版本日期**：2026-12-10（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 提出先写逐项移动意图再登记结果的待验证设计，用可丢弃文件比较无法归位的对象与额外写入代价。

以独立 profile 和已知真值的测试文件核实报告、路径冲突和恢复后的内容；观察回收前后同卷及跨卷容量，再评估真实任务是否值得临时文件清理的额外流程。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 3 | 210 | 161 | 30 | — |
| .md | source | 2 | 1199 | — | — | 27202 |
| .js | source | 11 | 6054 | 5011 | 719 | — |
| .mjs | test | 18 | 2573 | 1987 | 391 | — |
| .js | test | 1 | 249 | 221 | 19 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/Dushiqi1987/dsh-sweeper/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=1&color=737b86&logo=github)](https://github.com/Dushiqi1987/dsh-sweeper/issues?q=is%3Aissue+created%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Dushiqi1987/dsh-sweeper/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查 DSH Sweeper 能否给历史工具产物提供有来源、可审阅及可恢复的有限清理流程。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 相对按大小或日期手工清理，静态扫描提供哪些可信线索？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

长期在 DSH 中用工具生成临时脚本或把长输出落盘的用户，可以在设置页用来源会话和后续使用线索找清理对象；按文件大小或修改时间浏览，只能看到文件系统属性。扫描通过宿主 sessionPersistence 读历史事件，第一轮建立产物记录，第二轮区分普通提及与实际工具参数里出现的后续引用，只给后者累计使用次数。与磁盘对账后，DSH 自身状态、近期使用、活跃生产会话、Git 已跟踪或无法核实的对象跳过。候选依来源和使用轨迹分档。失败半成品、较大文件或来源证据不强的对象进入待复核。

合格结果是一份带来源、路径和风险档的待办清单，用户可回到工作区确认数据可重新生成。读不到的首轮会话触发全局安全档降级，但第二轮打开失败在该分支直接跳过，且扫描天然无法观察外部程序、没记录在会话中的人工使用或未来依赖。文件历史可提高筛选质量，仍需核对各工作流的实际责任和备份。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:464-479](https://github.com/Dushiqi1987/dsh-sweeper/blob/dd6f8a004625454a95b2536900f4be40f1f067c6/lib/index.js#L464-L479)

宿主注入与扫描报告路由。

<details>
<summary>查看原文（16行）</summary>

```text
  ctx.inject(['webServer'], (inner) => {
    const web = svc(inner, 'webServer')
    if (!web || typeof web.register !== 'function') return
    const route = (path, fn) => {
      state.routes.set(path, fn)
      ctx.__sweeperRoutes = state.routes
      return inner.effect(() => web.register({ kind: 'exact', path, handler: handle(fn) }), 'dsh-sweeper: ' + path)
    }

    route(BASE + '/report', async (req, res) => {
      // `run` already coalesces concurrent callers onto one pass and resolves
      // with the published view, so a second `publish` here would hand the
      // report a fresh token while the page is still holding the old one.
      const force = /[?&]refresh=1/.test(String((req && req.url) || ''))
      sendJSON(res, 200, await run(force))
    })
```

</details>

**依据 2 · 源码核查**：[lib/scan.js:284-301](https://github.com/Dushiqi1987/dsh-sweeper/blob/dd6f8a004625454a95b2536900f4be40f1f067c6/lib/scan.js#L284-L301)

读取会话、活跃集合和产物账本。

<details>
<summary>查看原文（18行）</summary>

```text
export async function scan(ctx, opts = {}) {
  const started = Date.now()
  const now = opts.now ?? Date.now()
  const week = opts.week ?? WEEK
  const cutoff = now - week

  const persistence = ctx.get ? ctx.get('sessionPersistence') : ctx.sessionPersistence
  if (!persistence) throw new Error('sessionPersistence service is not available')
  const liveIds = await liveSessionIds(ctx)

  const snapshots = await persistence.list()
  const list = Array.isArray(snapshots) ? snapshots : [...(snapshots || [])]

  const artifacts = new Map()   // key -> record
  const suffix = new Map()      // last2 -> Set<key>
  const callMeta = new Map()    // callId -> {name, ok, time, turn, step}
  const unreadable = []
  const stats = { sessions: 0, events: 0, toolCalls: 0, errors: 0, openJobs: 0 }
```

</details>

**依据 3 · 源码核查**：[lib/scan.js:380-399](https://github.com/Dushiqi1987/dsh-sweeper/blob/dd6f8a004625454a95b2536900f4be40f1f067c6/lib/scan.js#L380-L399)

从工具结果识别 spill，第一轮记录读取失败。

<details>
<summary>查看原文（20行）</summary>

```text
            const m = SPILL_TEXT.exec(text)
            if (m) {
              const p = m[1].replace(/\s+$/, '')
              addArtifact(p, {
                sessionId: String(id), tool: (meta && meta.name) || '?', callId,
                time, turn: d.turn, step: d.step, spill: true,
              })
            }
          }
        } else if (type === 'job/registered') {
          const jid = d.jobId || d.id
          if (jid) jobs.add(String(jid))
        } else if (type === 'job/settled') {
          const jid = d.jobId || d.id
          if (jid) jobs.delete(String(jid))
        }
      })
    } catch (err) {
      unreadable.push(String(id))
    } finally {
```

</details>

**依据 4 · 源码核查**：[lib/scan.js:407-442](https://github.com/Dushiqi1987/dsh-sweeper/blob/dd6f8a004625454a95b2536900f4be40f1f067c6/lib/scan.js#L407-L442)

第二轮匹配及强使用计数。

<details>
<summary>查看原文（36行）</summary>

```text
  // ── pass 2: references (any later text that names a known path) ─────────
  let passTwo = 0
  for (const snap of list) {
    tick(2, passTwo++)

    const id = idOf(snap)
    if (!id || unreadable.includes(String(id))) continue
    let handle
    try { handle = await persistence.open(id, 'read') } catch { continue }
    const sid = String(id)
    try {
      await forEachEvent(handle, (ev) => {
        const type = ev && ev.type
        if (type !== 'tool/call' && type !== 'tool/result' && type !== 'assistant/message') return
        const time = (ev && ev.time) || 0
        const text = textOf(ev)
        if (!text) return
        const d = (ev && ev.data) || {}
        const callId = String(d.callId || (d.message && d.message.toolCallId) || '')
        // A real "use" is a later tool call that names the path as an argument
        // (running the script, reading the file). Plain mentions inside output
        // text still count for the 7-day protection, but not for the split.
        const strong = type === 'tool/call' && !!callId

        const bump = (k, t) => {
          const rec = artifacts.get(k)
          if (!rec || t <= rec.firstTime) return
          rec.refCount++
          if (t > rec.lastRef) { rec.lastRef = t; rec.lastRefSession = sid }
          if (!strong) return
          if (rec.producers.some((pr) => pr.callId === callId)) return
          if (!rec.useCalls) rec.useCalls = new Set()
          if (rec.useCalls.has(callId)) return
          rec.useCalls.add(callId)
          rec.uses = (rec.uses || 0) + 1
          if (t > (rec.lastUse || 0)) rec.lastUse = t
```

</details>

**依据 5 · 源码核查**：[lib/scan.js:473-520](https://github.com/Dushiqi1987/dsh-sweeper/blob/dd6f8a004625454a95b2536900f4be40f1f067c6/lib/scan.js#L473-L520)

依文件状态、活跃和 Git 过滤及分档。

<details>
<summary>查看原文（48行）</summary>

```text
  for (const rec of artifacts.values()) {
    if (insideDsh(rec.key)) { protectedCounts.unsafe++; continue }
    const st = statOf(rec.raw)
    if (!st.exists || st.dir) { protectedCounts.gone++; continue }

    const producer = rec.producers[0] || null
    const meta = producer && producer.callId ? callMeta.get(producer.callId) : null
    const failed = !!(producer && producer.callId && callMeta.get(producer.callId) && callMeta.get(producer.callId).ok === false)
    const isSpill = SPILL.test(rec.key)
    const isScratch = !isSpill && SCRATCH.test(rec.key) && PRODUCER_TOOLS.has(producer ? producer.tool : '')
    const kind = isSpill ? 'spill' : isScratch ? 'scratch' : failed && st.size < 1024 ? 'failed' : 'other'
    if (kind === 'other') continue

    // Protection follows real use (a later tool call naming the path), not every
    // chat mention: otherwise the report's own output would protect its items.
    const lastUse = Math.max(rec.lastUse || 0, st.mtime || 0, rec.firstTime || 0)
    const age = now - lastUse
    const inLive = (producer && liveIds.has(producer.sessionId)) ||
      (isSpill && [...liveIds].some((lid) => spilledBy(lid, rec.key)))

    if (age < week) { protectedCounts.recent++; continue }
    if (inLive) { protectedCounts.live++; continue }

    const tracked = await gitTracked(rec.raw, repoCache)
    if (tracked === true || tracked === 'unknown') { protectedCounts.tracked++; continue }

    const uses = rec.uses || 0
    const reasons = []
    let tier = 'unsure'
    const clearlyTemp = DEEP_TEMP.test(rec.key)
    if (kind === 'spill') {
      reasons.push('遗留在系统临时目录的完整工具输出')
      if (uses === 0) { tier = 'safe'; reasons.push('之后再没被当文件打开或执行过') }
      else reasons.push('之后还被用过 ' + uses + ' 次')
    } else if (kind === 'scratch') {
      if (clearlyTemp && uses === 0 && !failed) {
        tier = 'safe'
        reasons.push('临时目录里的脚本/产物')
        reasons.push('产生后再没被用过')
      } else if (clearlyTemp) {
        if (uses > 0) reasons.push('临时目录，但之后还被用过 ' + uses + ' 次')
        else reasons.push('临时目录')
      } else {
        reasons.push('由 write/edit 写出，目录不像明确的临时目录')
      }
    }
    if (failed) { tier = 'unsure'; reasons.push('产生它的工具调用失败了，可能是半成品') }
    if (st.size > 1024 * 1024) { tier = 'unsure'; reasons.push('体积超过 1 MB') }
```

</details>

**依据 6 · 源码核查**：[lib/scan.js:544-546](https://github.com/Dushiqi1987/dsh-sweeper/blob/dd6f8a004625454a95b2536900f4be40f1f067c6/lib/scan.js#L544-L546)

已记录不可读日志触发降级。

```text
  // A log that could not be read is a hole in the evidence; nothing stays in the
  // one-click tier while such a hole exists.
  const demoted = guardUnreadable(items, unreadable.length)
```

#### 缺口

- 未取得带已知真值及会话读失败的同条件文件清单。
  **影响**：无法量化旧文件识别召回率或误标。
  **进一步探讨**：用独立 profile 的已知产物、Git 文件及外部使用样本比较实际清单。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 设置页选项如何变成移动、恢复或永久删除？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

手工清理把选中项按当前报告键解析，要求确认，遇到待复核档再额外确认。过期报告拒绝继续，移动前检查真实路径、文件类型、保护目录、大小与修改时间。它优先 rename 到插件的批次目录，并追加来源映射；跨卷等条件走复制再移除原件，移后对大小，差异时尝试放回。该分支已经先移除原件，放回本身可能失败。清理后若旧源和回收区在同一卷，逻辑 movedBytes 表示已移动对象大小，空闲容量通常要到彻底删除后才可改善。

恢复查 manifest 或 journal，已存在目标时保留条目，部分失败会返回相应数量和原因。具体中断点仍可能出现已移动且缺原路径记录的文件，因此回收站不是备份。彻底删除是独立有确认的动作，删除已保存的批次内容。多个请求的批次锁保护恢复和清空同一批，不能从此推出跨批对象与外部编辑锁已覆盖。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:407-419](https://github.com/Dushiqi1987/dsh-sweeper/blob/dd6f8a004625454a95b2536900f4be40f1f067c6/lib/index.js#L407-L419)

报告令牌绑定当前视图，过期拒绝。

<details>
<summary>查看原文（13行）</summary>

```text
  const requireReport = () => {
    if (!state.report) throw fail(409, 'no report yet; scan first')
    return state.report
  }

  const requireToken = (body) => {
    requireReport()
    if (body.token !== state.token) {
      // A second tab (or a rescan) rotated the token. The selection on that page
      // points at a list that no longer exists, so say so plainly and tell the
      // page it may refresh by itself.
      throw fail(409, 'this list is out of date because the report was refreshed elsewhere; scanning again', { stale: true })
    }
```

</details>

**依据 2 · 源码核查**：[lib/index.js:481-518](https://github.com/Dushiqi1987/dsh-sweeper/blob/dd6f8a004625454a95b2536900f4be40f1f067c6/lib/index.js#L481-L518)

勾选键、手工确认和待复核确认到实际移动。

<details>
<summary>查看原文（38行）</summary>

```text
    route(BASE + '/delete', async (req, res) => {
      const body = await readBody(req)
      requireToken(body)
      const keys = Array.isArray(body.keys) ? [...new Set(body.keys.map(String))].slice(0, 5000) : []
      if (!keys.length) throw fail(400, 'no keys selected')
      if (body.confirmed !== true) throw fail(400, 'confirmation required')

      const deepPick = body.deep === true
      const extraPick = body.extra === true
      const source = deepPick ? (deep ? deep.byKey : new Map()) : extraPick ? state.extra.byKey : state.byKey
      const picked = []
      const refused = []
      for (const key of keys) {
        if (deepPick && !deep) {
          refused.push({ key, reason: 'the deep pass has no results yet' })
          continue
        }
        const item = source.get(key)
        if (!item) {
          refused.push({
            key,
            reason: deepPick ? 'not in the current deep results' : extraPick ? 'not in the current model proposals' : 'not in the current report',
          })
          continue
        }
        picked.push(item)
      }
      if (!picked.length) {
        sendJSON(res, 200, { batch: null, moved: [], failed: [], refused, tiers: state.report ? state.report.tiers : null, items: state.report ? state.report.items.length : 0 })
        return
      }
      if (picked.some((it) => it.tier === 'unsure') && body.acknowledge !== true) {
        throw fail(400, 'selection contains uncertain items; acknowledge them explicitly')
      }
      const note = body.note || (deepPick ? 'deep review' : extraPick ? 'model proposal' : 'manual selection')
      const result = await quarantine(picked, { note })
      noteDiskChanged()
      forgetPaths(picked.map((it) => it.path))
```

</details>

**依据 3 · 源码核查**：[lib/trash.js:51-72](https://github.com/Dushiqi1987/dsh-sweeper/blob/dd6f8a004625454a95b2536900f4be40f1f067c6/lib/trash.js#L51-L72)

移动前文件路径及类型保护。

<details>
<summary>查看原文（22行）</summary>

```text
export async function rejectionReason(p) {
  if (typeof p !== 'string' || !p) return 'empty path'
  const raw = p.trim()
  if (!isAbsPath(raw)) return 'not an absolute path'
  if (raw.includes('..')) return 'path contains ..'
  if (raw.replace(/[.\\ ]+$/, '').length !== raw.replace(/[. ]+$/, '').length) return 'path ends with a dot or space'
  const depth = raw.split(WIN ? /[\\/]+/ : /\/+/).filter(Boolean).length
  if (depth < 3) return 'refuses to touch a drive root or top-level directory'

  const n = normKey(raw)
  for (const root of protectedRoots()) {
    if (isInside(n, root)) return 'inside DSH state'
  }

  let real
  try { real = await realpath(raw) } catch { return 'gone' }
  if (normKey(real) !== n) return 'path crosses a link or junction'
  try {
    const st = await stat(real)
    if (!st.isFile()) return 'not a regular file'
  } catch { return 'gone' }
  return null
```

</details>

**依据 4 · 源码核查**：[lib/trash.js:92-108](https://github.com/Dushiqi1987/dsh-sweeper/blob/dd6f8a004625454a95b2536900f4be40f1f067c6/lib/trash.js#L92-L108)

区分 rename 与复制后移除源件。

<details>
<summary>查看原文（17行）</summary>

```text
/** Move a file across volumes: rename first, fall back to copy+unlink. */
async function moveFile(src, dest) {
  try {
    await rename(src, dest)
    return { mode: 'rename' }
  } catch (err) {
    const code = err && err.code
    if (code !== 'EXDEV' && code !== 'EPERM' && code !== 'EACCES') throw err
  }
  await copyFile(src, dest)
  try {
    await unlink(src)
  } catch (err) {
    try { await unlink(dest) } catch { /* ignore */ }
    throw err
  }
  return { mode: 'copy' }
```

</details>

**依据 5 · 源码核查**：[lib/trash.js:250-289](https://github.com/Dushiqi1987/dsh-sweeper/blob/dd6f8a004625454a95b2536900f4be40f1f067c6/lib/trash.js#L250-L289)

对账、移动、移后核验及追加记录的顺序。

<details>
<summary>查看原文（40行）</summary>

```text
  for (const item of items) {
    const reason = await rejectionReason(item.path)
    if (reason) { failed.push({ path: item.path, reason }); continue }
    let st
    try { st = await stat(item.path) } catch { failed.push({ path: item.path, reason: 'gone' }); continue }
    if (item.size != null && st.size !== item.size) { failed.push({ path: item.path, reason: 'changed size since the scan' }); continue }
    if (item.mtime != null && Math.abs(st.mtimeMs - item.mtime) > 1000) { failed.push({ path: item.path, reason: 'modified since the scan' }); continue }

    index += 1
    const rel = String(index).padStart(4, '0') + '-' + basename(item.path).replace(/[^\w.@-]+/g, '_').slice(0, 80)
    const dest = join(dir, rel)
    try {
      await moveFile(item.path, dest)
    } catch (err) {
      failed.push({ path: item.path, reason: moveReason(err) })
      continue
    }

    // The copy path can truncate silently on a full disk: trust but verify.
    let moved = 0
    try { moved = (await stat(dest)).size } catch { moved = -1 }
    if (moved !== st.size) {
      try { await moveFile(dest, item.path) } catch { /* ignore */ }
      failed.push({ path: item.path, reason: 'copy was incomplete; put back' })
      continue
    }

    manifest.entries.push({
      key: item.key || null,
      orig: item.path,
      rel,
      size: st.size,
      mtime: st.mtimeMs,
      tier: item.tier || null,
      reasons: item.reasons || [],
      at: Date.now(),
    })
    // Append, don't rewrite: a crash must not lose the mapping, and the mapping
    // must not cost O(n²) writes to keep.
    try { await appendJournal(dir, manifest.entries[manifest.entries.length - 1]) } catch { /* best effort */ }
```

</details>

**依据 6 · 源码核查**：[lib/trash.js:335-384](https://github.com/Dushiqi1987/dsh-sweeper/blob/dd6f8a004625454a95b2536900f4be40f1f067c6/lib/trash.js#L335-L384)

拒绝覆盖和恢复的部分失败处理。

<details>
<summary>查看原文（50行）</summary>

```text
export async function restore(id) {
  if (!safeId(id)) throw badRequest('bad batch id')
  const unlock = lockBatch(id)
  const dir = join(trashRoot(), id)
  const restored = []
  const failed = []
  const keep = []
  try {
    const manifest = await readManifest(dir)
    manifest.entries = await entriesOf(dir, manifest)
    if (!manifest.entries.length && (await strayNames(dir)).length) {
      // Restoring would have to guess, and the existing code deletes a batch it
      // considers fully restored: that would throw away files it cannot place.
      throw Object.assign(new Error('this batch has no record of where its files came from; purge it to discard them'), { status: 409 })
    }
    for (const entry of manifest.entries) {
      const src = join(dir, String(entry.rel || ''))
      if (!entry.rel || entry.rel.includes('..') || entry.rel.includes('/') || entry.rel.includes('\\')) {
        failed.push({ path: entry.orig, reason: 'bad manifest entry' })
        keep.push(entry)
        continue
      }
      try { await stat(src) } catch {
        failed.push({ path: entry.orig, reason: 'missing from trash' })
        continue
      }
      const problem = restoreTargetProblem(entry.orig)
      if (problem) {
        failed.push({ path: entry.orig, reason: problem })
        keep.push(entry)
        continue
      }
      try {
        const st = await stat(entry.orig).catch(() => null)
        if (st) { failed.push({ path: entry.orig, reason: 'a file already exists there' }); keep.push(entry); continue }
        await mkdir(dirname(entry.orig), { recursive: true })
        await moveFile(src, entry.orig)
        restored.push(entry.orig)
      } catch (err) {
        failed.push({ path: entry.orig, reason: moveReason(err) })
        keep.push(entry)
      }
    }
    if (!keep.length) {
      try { await rm(dir, { recursive: true, force: true }) } catch { /* ignore */ }
    } else {
      manifest.entries = keep
      try { await writeManifest(dir, manifest) } catch { /* ignore */ }
    }
    return { id, restored: restored.length, restoredPaths: restored, failed, remaining: keep.length }
```

</details>

**依据 7 · 源码核查**：[lib/index.js:843-850](https://github.com/Dushiqi1987/dsh-sweeper/blob/dd6f8a004625454a95b2536900f4be40f1f067c6/lib/index.js#L843-L850)

永久清空需确认。

```text
    route(BASE + '/purge', async (req, res) => {
      const body = await readBody(req)
      if (body.confirmed !== true) throw fail(400, 'confirmation required')
      const gone = await purge(body.batchId)
      if (gone.missing) throw fail(404, 'that batch is already gone')
      // A purge makes those paths unrecoverable. Rows still naming them would
      // only fail on the next click ("the file is gone"), and the plan counts
      // are as stale as after any other move.
```

#### 缺口

- 未在断电、只读卷、同卷与跨卷下执行恢复对照。
  **影响**：移动容量与恢复成功不能视为已验证的磁盘或可靠性收益。
  **进一步探讨**：用临时数据独立验证移动、卷可用空间、冲突及恢复路径。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 模型路径能看到什么，模型选择能否直接驱动移动？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

模型复核会经 DSH 的 llm 服务将候选绝对路径、大小、闲置天数、档位等发送给选择的模型，超出清单上限的内容不参与。深度分析可发送会话标题、工作目录、最初请求、最近回答、工具轨迹摘要和候选路径。带工具的模式调用受限文件元数据工具，工具有路径和遍历边界，能返回名称、大小和时间等元数据。真实模型由宿主选择，组织数据是否离开设备取决该服务的实际部署。

两类入口的执行意义不同。静态列表里的 safe 项如果模型判断应清理，普通设置页的模型复核请求默认可将它移动到回收站，待复核档留给用户确认，清单外自动应用另需明确选择。模型回复回来时会核对报告是否已更新。深度分析先审查输出，检查路径、Git、大小及其他会话用途，再形成候选列表；独立的清理请求才消费这些候选。因而不想发生移动或传递路径时应使用静态报告，不能将模型复核按钮视为预览。

#### 证据与依据

**依据 1 · 源码核查**：[lib/review.js:164-171](https://github.com/Dushiqi1987/dsh-sweeper/blob/dd6f8a004625454a95b2536900f4be40f1f067c6/lib/review.js#L164-L171)

复核依赖宿主 llm 并限制报表范围。

```text
export async function review(ctx, report, opts = {}) {
  const llm = typeof ctx.get === 'function' ? ctx.get('llm') : null
  if (!llm || typeof llm.prepareCall !== 'function') throw new Error('the host llm service is not available')
  const route = resolveRoute(ctx, opts.model)
  const allItems = report.items || []
  const allHints = report.hints || []
  const items = allItems.slice(0, MAX_ITEMS)
  const hints = allHints.slice(0, MAX_HINTS)
```

**依据 2 · 源码核查**：[lib/review.js:185-211](https://github.com/Dushiqi1987/dsh-sweeper/blob/dd6f8a004625454a95b2536900f4be40f1f067c6/lib/review.js#L185-L211)

复核提交的路径和元数据。

<details>
<summary>查看原文（27行）</summary>

```text
  const payload = items.map((it, i) => ({
    id: 'i' + (i + 1),
    p: it.path,
    t: it.tier,
    k: it.kind,
    b: it.size,
    d: it.ageDays,
    u: it.uses,
    f: !!it.failed,
  }))
  const extra = hints.map((h, i) => ({
    id: 'x' + (i + 1),
    p: h.path,
    b: h.size,
    d: h.ageDays,
  }))
  const user = [
    '字段含义：id=编号（原样复制），p=路径，t=档位（safe=无脑删 / unsure=需确认），k=来源，b=字节数，d=闲置天数，u=产生后被工具使用次数，f=产生它那次调用是否失败。',
    '',
    ...(items.length
      ? ['A 段 · 候选清单（这些已经被规则筛过一轮）：', JSON.stringify(payload), '']
      : ['A 段 · 这次没有候选清单，只回答 B 段。', '']),
    ...(hints.length
      ? ['B 段 · 清单外观察到的文件（在已知临时目录里、但任何会话日志都没提到过；只根据路径和闲置天数判断）'
          + (report.hintsTruncated ? '（清单外文件很多，这里只列了前 ' + extra.length + ' 个；磁盘上还有更多没有列出来）' : '')
          + '：', JSON.stringify(extra), '']
      : ['B 段 · 这次没有清单外文件。', '']),
```

</details>

**依据 3 · 源码核查**：[lib/deep.js:321-357](https://github.com/Dushiqi1987/dsh-sweeper/blob/dd6f8a004625454a95b2536900f4be40f1f067c6/lib/deep.js#L321-L357)

深度摘要的会话、路径和工具数据。

<details>
<summary>查看原文（37行）</summary>

```text
export function buildDigest(info, candidates, now = Date.now(), opts = {}) {
  const lines = []
  lines.push('对话：' + (info.title || '(无标题)'))
  if (info.cwd) lines.push('工作目录：' + info.cwd)
  lines.push('时间：' + (info.createdAt ? new Date(info.createdAt).toISOString().slice(0, 10) : '?')
    + ' → ' + (info.lastTime ? new Date(info.lastTime).toISOString().slice(0, 10) : '?')
    + '（最后活动 ' + ageText(info.lastTime, now) + '前）')
  if (info.truncated) {
    lines.push('')
    lines.push('注意：这段对话的事件超过 ' + info.events + ' 条，下面只覆盖了最早的部分；')
    lines.push('它最近在做什么没有被读到，判断时请把这一点算进去。')
  }
  const tools = Object.entries(info.tools).sort((a, b) => b[1] - a[1]).slice(0, 8)
    .map(([k, v]) => k + ' ' + v).join(' / ')
  lines.push('工具调用：' + info.toolCalls + ' 次（' + (tools || '无') + '），其中 ' + info.errors + ' 次失败')
  if (info.firstAsk) lines.push('', '用户最初的请求：' + info.firstAsk)
  if (info.lastAnswer) lines.push('', '最近一次回答（可能是交付结论）：' + info.lastAnswer)
  if (info.tail.length) {
    lines.push('', '最近 ' + Math.min(MAX_TOOL_LINES, info.tail.length) + ' 次工具调用：')
    for (const step of info.tail.slice(-MAX_TOOL_LINES)) lines.push('- ' + step.text)
  }
  lines.push('', '这次对话留下、目前仍然存在的文件：')
  if (opts.canLook) {
    lines.push('- 除了下面这些，你也可以用工具查看工作目录，找清单里没有的大文件（改用绝对路径回答）')
  }
  if (candidates.hidden) {
    lines.push('- 清单只列了前 ' + candidates.length + ' 个；这段对话还有 ' + candidates.hidden + ' 个临时文件没有列出来（不影响你判断上面的）')
  }
  if (!candidates.length) lines.push(opts.canLook ? '- （清单为空；请用 list_dir / find_files 查看工作目录）' : '- （没有）')
  for (let i = 0; i < candidates.length; i++) {
    const c = candidates[i]
    lines.push('i' + (i + 1) + '. ' + c.path + ' | ' + sizeText(c.size) + ' | '
      + ageText(c.mtime, now) + ' | ' + c.kind + ' | 由 ' + (c.tool || '?') + ' 产生')
  }

  let text = lines.join('\n')
  if (text.length > MAX_DIGEST_CHARS) text = text.slice(0, MAX_DIGEST_CHARS) + '\n…（摘要已截断，未列出的文件不要判断）'
```

</details>

**依据 4 · 源码核查**：[lib/deep-agent.js:59-81](https://github.com/Dushiqi1987/dsh-sweeper/blob/dd6f8a004625454a95b2536900f4be40f1f067c6/lib/deep-agent.js#L59-L81)

受限工具交给模型循环。

<details>
<summary>查看原文（23行）</summary>

```text
export async function auditWithTools(ctx, info, digest, opts = {}) {
  const roots = rootsFor(info.cwd, opts.extraRoots)
  const tools = makeFsTools({ roots, deny: opts.deny || [] })
  const started = Date.now()
  const goal = [
    digest,
    '',
    'Workspace of this conversation: ' + (info.cwd || '(unknown)'),
    '',
    'Decide now. Use the tools first if you need to see sizes or look deeper, then answer with',
    'the S/O/K lines only. Anything larger than a few megabytes deserves an explicit reason.',
  ].join('\n')
  const result = await runAgentLoop(ctx, {
    system: SYSTEM,
    goal,
    route: opts.route,
    tools,
    maxTurns: opts.maxTurns,
    maxCalls: opts.maxCalls,
    timeoutMs: opts.timeoutMs,
    signal: opts.signal,
    onCall: opts.onCall,
  })
```

</details>

**依据 5 · 源码核查**：[lib/fs-tools.js:199-218](https://github.com/Dushiqi1987/dsh-sweeper/blob/dd6f8a004625454a95b2536900f4be40f1f067c6/lib/fs-tools.js#L199-L218)

工具报告遍历限制，实际暴露是目录、stat、查找。

<details>
<summary>查看原文（20行）</summary>

```text
      const cappedNote = capped
        ? '\n… walked only the first ' + MAX_WALK + ' entries (cap); narrow the path or lower depth to see the rest'
        : ''
      const skippedNote = [
        links ? '… ' + links + ' symbolic link' + (links === 1 ? '' : 's') + ' not followed' : '',
        unreadableDirs ? '… ' + unreadableDirs + ' director' + (unreadableDirs === 1 ? 'y' : 'ies') + ' could not be read' : '',
        skippedDirs ? '… ' + skippedDirs + ' cache or build director' + (skippedDirs === 1 ? 'y was' : 'ies were') + ' not searched' : '',
        unreadable ? '… ' + unreadable + ' entr' + (unreadable === 1 ? 'y' : 'ies') + ' could not be read' : '',
      ].filter(Boolean).join('\n')
      const extra = cappedNote + (skippedNote ? '\n' + skippedNote : '')
      if (shown.length === 0) {
        return ok.real + '\n' + (capped ? 'capped before any match' : 'no file matched') + extra
      }
      return ok.real + '\n' + shown.map((row) => human(row.size).padStart(9) + '  ' + day(row.mtime) + '  ' + row.full).join('\n')
        + (found.length > shown.length ? '\n… ' + (found.length - shown.length) + ' more matches not shown' : '')
        + extra
    },
  }

  return [listDir, statPath, findFiles]
```

</details>

**依据 6 · 源码核查**：[lib/client.js:1431-1445](https://github.com/Dushiqi1987/dsh-sweeper/blob/dd6f8a004625454a95b2536900f4be40f1f067c6/lib/client.js#L1431-L1445)

设置页模型复核请求与自动清理提示。

<details>
<summary>查看原文（15行）</summary>

```text
      const runReview = async () => {
        if (!report || reviewing) return
        setReviewing(true)
        setReviewErr(null)
        reviewStart.current = Date.now()
        try {
          const res = await post('/review', { token: report.token })
          // Remember which scan the verdicts belong to: a later rescan makes
          // some of them point at files that no longer exist.
          setReview(res)
          setExtraSel(new Set())
          setToast({
            tone: 'success',
            text: '模型判定完成：自动清理 ' + (res.moved || []).length + ' 项，待确认 ' + (res.asks || []).length + ' 项',
          })
```

</details>

**依据 7 · 源码核查**：[lib/index.js:563-596](https://github.com/Dushiqi1987/dsh-sweeper/blob/dd6f8a004625454a95b2536900f4be40f1f067c6/lib/index.js#L563-L596)

丢弃过期结论与执行普通、额外候选的不同条件。

<details>
<summary>查看原文（34行）</summary>

```text
        // A rescan during the model call replaces the token. Acting on the old
        // list would move files the user is no longer looking at.
        if (state.token !== tokenAt) {
          sendJSON(res, 409, { error: 'the report changed while the model was reading it; nothing was moved — rescan and try again' })
          return
        }
        const plan = applyVerdict(report, out.verdict)
        const veto = await vetProposals(out.proposals || {}, report)
        state.extra = {
          sweep: veto.sweep,
          optional: veto.optional,
          rejected: veto.rejected,
          byKey: new Map(veto.sweep.concat(veto.optional).map((it) => [it.key, it])),
        }
        let moved = []
        let movedBytes = 0
        let failed = []
        let batch = null
        const sizeOf = new Map(report.items.map((it) => [it.key, it.size || 0]))
        if (plan.auto.length && body.autoDelete !== false) {
          const result = await quarantine(plan.auto, { note: 'model review' })
          noteDiskChanged()
          forgetPaths(plan.auto.map((it) => it.path))
          moved = result.moved || []
          failed = result.failed || []
          batch = result.batch
          movedBytes = moved.reduce((n, k) => n + (sizeOf.get(k) || 0), 0)
          if (moved.length) dropKeys(moved)
        }
        // Proposals are never acted on unless the caller opts in explicitly.
        let extraMoved = []
        let extraMovedBytes = 0
        if (body.extraAuto === true && state.extra.sweep.length) {
          const result = await quarantine(state.extra.sweep, { note: 'model proposal' })
```

</details>

**依据 8 · 源码核查**：[lib/review.js:364-377](https://github.com/Dushiqi1987/dsh-sweeper/blob/dd6f8a004625454a95b2536900f4be40f1f067c6/lib/review.js#L364-L377)

复核只自动应用静态安全档候选。

<details>
<summary>查看原文（14行）</summary>

```text
  for (const key of verdict.delete || []) {
    const it = byKey.get(key)
    if (!it) { unknown.push(key); continue }
    if (!once(key)) continue
    if (it.tier === 'safe') auto.push(it)
    else {
      asks.push({
        key,
        path: it.path,
        tier: it.tier,
        size: it.size,
        question: '模型认为可以删，但它属于「不确定」档：' + ((it.reasons || []).join('；') || '没有更多信息'),
      })
    }
```

</details>

**依据 9 · 源码核查**：[lib/index.js:750-785](https://github.com/Dushiqi1987/dsh-sweeper/blob/dd6f8a004625454a95b2536900f4be40f1f067c6/lib/index.js#L750-L785)

深度分析回填候选和错误，没有在该回调移动。

<details>
<summary>查看原文（36行）</summary>

```text
        onResult: async (session, payload) => {
          const row = job.sessions.get(session.id)
          if (!row) return
          try {
            if (job.cancelled) { row.status = 'cancelled'; return }
            if (!payload.ok) {
              row.status = 'failed'
              row.error = payload.error || 'model call failed'
              job.fail += 1
              mergeDeep(job)
              return
            }
            if (job.debug) {
              row.debug = {
                estTokens: payload.estTokens,
                digestChars: payload.digestChars,
                parsed: payload.parsed,
                trace: payload.trace,
                raw: String(payload.raw || '').slice(0, 1500),
              }
            }
            const veto = await deepVet(row, payload.parsed)
            row.items = veto.sweep.concat(veto.optional)
            row.rejected = veto.rejected
            row.status = 'done'
            row.agent = payload.agent === true
            row.turns = payload.turns || 0
            row.calls = payload.calls || 0
            row.usage = payload.usage || null
            row.cutShort = payload.cutShort === true
            row.ms = payload.ms || 0
            row.estTokens = payload.estTokens || row.estTokens
            job.done += 1
            if (job.rejectedAll === undefined) job.rejectedAll = []
            job.rejectedAll = job.rejectedAll.concat(veto.rejected)
            mergeDeep(job)
```

</details>

#### 缺口

- 未核对实际宿主连接鉴权及各模型路由的数据保留条款。
  **影响**：不能替用户确认多用户配置的隔离或第三方模型的数据处理。
  **进一步探讨**：只在独立配置验证服务识别、只读数据流和已批准模型路由。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么人值得用，哪种范围仍需观察？

**研究主题**：采用判断、效果与总成本

#### 完整回答

对能识别临时脚本和可重新生成产物的高频 DSH 用户，静态报告可在独立 profile 试用，首轮只用可丢弃的测试文件。先看会话、时间和日志覆盖，少量移动后立即走恢复，核对原路径和内容。相比系统的大文件列表，价值来自会话来源和使用轨迹。已有成熟项目清理脚本或产物集中在单一目录时，继续用既有办法的成本可能更低。

首次投入主要是安装、确认 Web 注入和准备测试件，持续成本取决历史扫描规模与人工核对；模型路径还增加路径及会话数据的合规确认与模型调用支出。作者记录有服务端模型调用和浏览器回放，Electron 真人点击未覆盖。需要长期或多人环境时，应先核实真实访问控制、模型数据和恢复条件。碰到未知所有权、日志读取失败或恢复位置冲突时，应保留文件并用原工作区核对。退出可以停用入口，已有回收区和数据仍需单独处理。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:39-65](https://github.com/Dushiqi1987/dsh-sweeper/blob/dd6f8a004625454a95b2536900f4be40f1f067c6/package.json#L39-L65)

安装入口和 Web 客户端边界。

<details>
<summary>查看原文（27行）</summary>

```text
  "exports": {
    ".": "./lib/index.js",
    "./client": "./lib/client.js",
    "./locale/*.json": "./locale/*.json",
    "./icon": "./icon.svg",
    "./package.json": "./package.json",
    "./cordis.patch.yml": "./cordis.patch.yml"
  },
  "files": [
    "LICENSE",
    "README.md",
    "cordis.patch.yml",
    "icon.svg",
    "lib",
    "locale"
  ],
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "inject": [
        "@deepseek-ai/dsh-client-ui-renderer",
        "@deepseek-ai/dsh-client-locale"
      ]
    }
```

</details>

**依据 2 · 作者声明**：[README.md:90-97](https://github.com/Dushiqi1987/dsh-sweeper/blob/dd6f8a004625454a95b2536900f4be40f1f067c6/README.md#L90-L97)

作者描述四项页签和静态扫描责任。

```text
## 怎么用

装好后，DSH 设置的左侧栏出现「清理对话垃圾」。打开它：

0. 四个页签：**扫描结果**（静态）· **模型复核**（可选，一次模型调用给整份清单评档）· **深度清理**（可选，按对话问模型）· **回收站**。
1. 静态读取所有会话的工具执行流（`tool/call` / `tool/result` / `job/*`），不需要模型参与，不产生对话，不花 token。
2. 建一份产物账本：每个被 `write`/`edit` 写过的文件、每个 `dsh-spill` 落盘文件，记录产生它的会话、轮次、工具、时间，以及之后有没有被**工具再次使用**。
3. 与磁盘对账（是否存在、大小、mtime），按两档列出：
```

**依据 3 · 作者声明**：[docs/verification.md:5-13](https://github.com/Dushiqi1987/dsh-sweeper/blob/dd6f8a004625454a95b2536900f4be40f1f067c6/docs/verification.md#L5-L13)

作者交代服务端、浏览器回放与桌面验证范围。

```text
## 一条必须说清楚的分界

| 验证方式 | 覆盖什么 | 不覆盖什么 |
| --- | --- | --- |
| 宿主内自测（`selftest.json` 触发） | 真实会话日志 → 真实模型调用 → 真实校验 → 真实 JSON | 界面渲染 |
| 真浏览器回放（`test/browser`） | 用**同一份 `client.js`** 渲染上面抓到的真实 JSON | Electron 窗口里的点击 |
| 桌面对点（computer use） | 真实窗口里点一遍 | —— **本次未能完成**（执行期间桌面一直处于锁屏） |

所以下面这些截图与数字，证明的是「服务端产物正确」+「同一份前端代码能把它正确画出来」，不等于「有人在 Electron 里亲手点过」。最后一步留给有解锁桌面的人。
```

**依据 4 · 源码核查**：[lib/index.js:382-404](https://github.com/Dushiqi1987/dsh-sweeper/blob/dd6f8a004625454a95b2536900f4be40f1f067c6/lib/index.js#L382-L404)

每次宿主请求检查连接服务或使用回退。

<details>
<summary>查看原文（23行）</summary>

```text
  // The Connection service is read per request, not captured at registration:
  // webServer and connection arrive independently, and a late-arriving
  // authenticator must still fence the routes registered before it.
  const rejectionFor = (req) => {
    let connection
    try { connection = typeof ctx.get === 'function' ? ctx.get('connection') : undefined } catch { connection = undefined }
    return typeof connection?.requestRejection === 'function'
      ? connection.requestRejection(req)
      : fallbackRejection(req)
  }

  const handle = (fn) => async (req, res) => {
    const rejection = rejectionFor(req)
    if (rejection !== undefined) {
      if (!res.writableEnded && !res.headersSent) {
        res.writeHead(rejection, { 'content-type': 'text/plain; charset=utf-8', 'cache-control': 'no-store' })
        res.end(rejection === 401 ? 'unauthorized' : 'forbidden')
      }
      return
    }
    try { await fn(req, res) } catch (err) {
      sendJSON(res, (err && err.status) || 500, { error: (err && err.message) || String(err) })
    }
```

</details>

**依据 5 · 源码核查**：[lib/trash.js:361-384](https://github.com/Dushiqi1987/dsh-sweeper/blob/dd6f8a004625454a95b2536900f4be40f1f067c6/lib/trash.js#L361-L384)

恢复冲突的人工处理责任。

<details>
<summary>查看原文（24行）</summary>

```text
      const problem = restoreTargetProblem(entry.orig)
      if (problem) {
        failed.push({ path: entry.orig, reason: problem })
        keep.push(entry)
        continue
      }
      try {
        const st = await stat(entry.orig).catch(() => null)
        if (st) { failed.push({ path: entry.orig, reason: 'a file already exists there' }); keep.push(entry); continue }
        await mkdir(dirname(entry.orig), { recursive: true })
        await moveFile(src, entry.orig)
        restored.push(entry.orig)
      } catch (err) {
        failed.push({ path: entry.orig, reason: moveReason(err) })
        keep.push(entry)
      }
    }
    if (!keep.length) {
      try { await rm(dir, { recursive: true, force: true }) } catch { /* ignore */ }
    } else {
      manifest.entries = keep
      try { await writeManifest(dir, manifest) } catch { /* ignore */ }
    }
    return { id, restored: restored.length, restoredPaths: restored, failed, remaining: keep.length }
```

</details>

#### 缺口

- 当前版本未在宿主运行，且没有同任务的人时、费用、磁盘收益和恢复成功对照。
  **影响**：限定在个人独立配置和可丢弃样本中判断是否合用。
  **进一步探讨**：记录同一批测试件的人工发现时间、试用成本和恢复结果。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 批量移动能否提供更强的可恢复凭据？

**研究主题**：新假设与验证

#### 完整回答

待验证的改动是先持久化逐项移动意图，再记录移动完成与内容核验状态，让恢复可以区分未移动、移动已完成、结果不明。现有批次 manifest 和追加日志能覆盖部分中断，真实移动在逐项日志之前。源码能够指出中断窗口，尚需测试它在普通恢复之外带来多少可归位信息。

对可丢弃的多卷样本，按相同输入故障点比较当前处理和意图记录，度量无来源映射件、错误恢复数、空间额外占用与 I/O 成本。比较对象包含当前 manifest、journal、未知文件计数及人工核对。如果新方案不能降低无归属件或把无法核对的内容当作已恢复，就应取消采用该机制。

#### 证据与依据

**依据 1 · 源码核查**：[lib/trash.js:247-267](https://github.com/Dushiqi1987/dsh-sweeper/blob/dd6f8a004625454a95b2536900f4be40f1f067c6/lib/trash.js#L247-L267)

初始 manifest 先写，但逐项来源未先写入。

<details>
<summary>查看原文（21行）</summary>

```text
  // Written once so readers know the batch exists; entries arrive via the journal.
  try { await writeManifest(dir, manifest) } catch { /* ignore */ }

  for (const item of items) {
    const reason = await rejectionReason(item.path)
    if (reason) { failed.push({ path: item.path, reason }); continue }
    let st
    try { st = await stat(item.path) } catch { failed.push({ path: item.path, reason: 'gone' }); continue }
    if (item.size != null && st.size !== item.size) { failed.push({ path: item.path, reason: 'changed size since the scan' }); continue }
    if (item.mtime != null && Math.abs(st.mtimeMs - item.mtime) > 1000) { failed.push({ path: item.path, reason: 'modified since the scan' }); continue }

    index += 1
    const rel = String(index).padStart(4, '0') + '-' + basename(item.path).replace(/[^\w.@-]+/g, '_').slice(0, 80)
    const dest = join(dir, rel)
    try {
      await moveFile(item.path, dest)
    } catch (err) {
      failed.push({ path: item.path, reason: moveReason(err) })
      continue
    }

```

</details>

**依据 2 · 源码核查**：[lib/trash.js:277-304](https://github.com/Dushiqi1987/dsh-sweeper/blob/dd6f8a004625454a95b2536900f4be40f1f067c6/lib/trash.js#L277-L304)

逐项 journal 在移动后写入，再折叠到 manifest。

<details>
<summary>查看原文（28行）</summary>

```text
    manifest.entries.push({
      key: item.key || null,
      orig: item.path,
      rel,
      size: st.size,
      mtime: st.mtimeMs,
      tier: item.tier || null,
      reasons: item.reasons || [],
      at: Date.now(),
    })
    // Append, don't rewrite: a crash must not lose the mapping, and the mapping
    // must not cost O(n²) writes to keep.
    try { await appendJournal(dir, manifest.entries[manifest.entries.length - 1]) } catch { /* best effort */ }
  }

  if (!manifest.entries.length) {
    // Every item failed its re-check (moved, changed size, locked). That is a
    // normal outcome of a scan that went stale, not a server error: throwing
    // here turned it into a red "please retry" banner and threw away the
    // per-file reasons. Leave no empty batch behind and hand the list back.
    try { await rm(dir, { recursive: true, force: true }) } catch { /* ignore */ }
    return { batch: null, moved: [], movedPaths: [], failed }
  }
  // Fold the journal into the manifest so the batch is one readable file again.
  try {
    await writeManifest(dir, manifest)
    await unlink(join(dir, JOURNAL))
  } catch { /* the journal is still a valid record */ }
```

</details>

**依据 3 · 源码核查**：[lib/trash.js:150-159](https://github.com/Dushiqi1987/dsh-sweeper/blob/dd6f8a004625454a95b2536900f4be40f1f067c6/lib/trash.js#L150-L159)

恢复使用 manifest 或 journal，源码指出未知归属的来源。

<details>
<summary>查看原文（10行）</summary>

```text
/** Manifest entries, falling back to the journal of a batch that never folded. */
async function entriesOf(dir, manifest) {
  const entries = Array.isArray(manifest.entries) ? manifest.entries : []
  return entries.length ? entries : readJournal(dir)
}

/**
 * Files inside a batch that no manifest entry and no journal line points at.
 * A crash between moving a file and recording it leaves exactly this: the file
 * is in the batch, but nothing says where it came from.
```

</details>

**依据 4 · 源码核查**：[lib/trash.js:343-349](https://github.com/Dushiqi1987/dsh-sweeper/blob/dd6f8a004625454a95b2536900f4be40f1f067c6/lib/trash.js#L343-L349)

缺映射但留有内容时拒绝猜测恢复位置。

```text
    const manifest = await readManifest(dir)
    manifest.entries = await entriesOf(dir, manifest)
    if (!manifest.entries.length && (await strayNames(dir)).length) {
      // Restoring would have to guess, and the existing code deletes a batch it
      // considers fully restored: that would throw away files it cannot place.
      throw Object.assign(new Error('this batch has no record of where its files came from; purge it to discard them'), { status: 409 })
    }
```

#### 缺口

- 未实现和测试意图记录方案，也未量化现有日志的最常见实际故障。
  **影响**：只能提出可证伪改动。
  **进一步探讨**：在隔离测试数据设计中断对照，检查内容与容量。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
