# DSH Fish

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[53f4208](https://github.com/mochi-fish/dsh-fish/tree/53f42081b6651e227de28261b64342dbf65ca957)

<!-- BEGIN META -->
[![GitHub ★ 234](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=234&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/mochi-fish/dsh-fish) [![npm 30d 21,171](https://img.shields.io/static/v1?label=npm+30d&message=21%2C171&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@ssamurias/dsh-fish) [![最新发布 2026-12-04](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-04&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@ssamurias/dsh-fish)
<!-- END META -->

> **功能**：在 DSH 中以本地事件记录对话、记忆和判断变化，并提供分阶段成长与查阅。

> **亮点**：[Q01](#research-q01) 用带引用的事件和阶段派生保留变化依据，[Q02](#research-q02) 给回忆撤回到原记录的线索。

> **主要限制**：[Q01](#research-q01) 的阶段可能因超期升档，[Q02](#research-q02) 的检索不能等同原文删除、事实证明或隔离保证。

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
  - [Q01 · 一次对话判断如何进入可重建记录，又怎么影响成长状态？](#detail-section-11)
  - [Q02 · 检索、归属和删改边界是否能支撑可信回忆？](#detail-section-12)
  - [Q03 · 哪种合成会话能低负担检验是否比手动记录更有用？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：对持续的会话演绎感兴趣的用户，需要比较记忆来源和不同阶段的规则。

使用普通会话陪伴并手工保存关键对话、关系与规则变更。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 事件捕获 | 留存合成对话中的判断和变更 | 不把语料真实可信作为写入保证 |
| 回忆 | 按相关性或时间筛选记录 | 覆盖不足或没有权限则不返回 |
| 派生状态 | 回算阶段和行为证据 | 期限放行与实际过门须区分 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH Host 及 Client | 必需 | 加载事件工具和界面 | 回人工日志 |
| 独立本地合成事件目录 | 本次观察范围 | 限制数据与备份范围 | 保持插件关闭 |
| 外部账号与网络 | 非本次观察依赖 | 可选外界活动 | 不接入 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 建立独立合成会话 | 使用无敏数据 |
| 对照 | 核引用和强制阶段 | 无法定位时留空 |
| 退出 | 核暂停状态与备份 | 切回人工笔记 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 宿主与本地目录 | 准备样本及权限 | 设置耗时未知 |
| 持续 | 模型上下文和存储 | 检查来源与阶段 | 总负担未知 |
| 退出 | 事件备份与持有空间 | 核数据范围和后台终止 | 恢复代价未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 回溯历史 | 事件及阶段有可读回证据 | 真实回忆查准程度 |
| 退出 | Host 装有回收回调 | 后台、备份实际完成性 |

> **思考**：[Q01](#research-q01) 的阶段可能因超期升档，[Q02](#research-q02) 的检索不能等同原文删除、事实证明或隔离保证。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 用带引用的事件和阶段派生保留变化依据，[Q02](#research-q02) 给回忆撤回到原记录的线索。

账本与派生状态分层，写入及迁移失败明确返回。读资格、活动停止及备份需要另验运行环境。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q01](#research-q01) 的阶段可能因超期升档，[Q02](#research-q02) 的检索不能等同原文删除、事实证明或隔离保证。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 保持观察，不导入真实对话。先用隔离合成记录回查事件，检查自动活动和备份边界。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码确认事件、阶段、读写及卸载路径。未实测主机、模型和外部连接。

- 已检查：作者 README、包清单、源码路径 lib/index.js、lib/capture.js、lib/store.js、lib/derive.js、lib/recall.js、lib/backup.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根 Host、事件、阶段、回忆及后台生命周期。未核外部任务、社交动作、云存储或模型本身。
- 下一步：未运行插件。规划用可预测合成记录对照人工回忆。

**分析版本**

- **仓库**：[mochi-fish/dsh-fish](https://github.com/mochi-fish/dsh-fish)
- **版本号**：1.2.2（[固定提交 53f4208](https://github.com/mochi-fish/dsh-fish/tree/53f42081b6651e227de28261b64342dbf65ca957)）
- **版本日期**：2026-12-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 将阶段与原证据同屏比较，待测能否降低把时间兜底误读为行为变化的比例。

未运行插件。规划用可预测合成记录对照人工回忆。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 13 | 1680 | 1315 | 256 | — |
| .md | source | 68 | 13834 | — | — | 452069 |
| .js | source | 216 | 96597 | 65652 | 26730 | — |
| .mjs | test | 289 | 82845 | 67635 | 7836 | — |

</details>

**活跃度**

[![Issue 未关闭 7](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=7&color=737b86&logo=github)](https://github.com/mochi-fish/dsh-fish/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 62](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=62&color=737b86&logo=github)](https://github.com/mochi-fish/dsh-fish/issues?q=is%3Aissue+created%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z) [![近30天关闭 66](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=66&color=737b86&logo=github)](https://github.com/mochi-fish/dsh-fish/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z)



统计日期：2026-12-08。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：本地长期对话如何用可回读事件展示回答变化，同时给用户明确的数据与后台活动边界？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 一次对话判断如何进入可重建记录，又怎么影响成长状态？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、工程质量与复用

#### 完整回答

愿意在 DSH 中观察长期对话规则如何变化的人，通常要自己维护摘要或回看旧聊天。插件把当前判断、对旧判断的修订和引用组织为事件流，Host 注册的捕获工具将内容交给追加器，写失败记日志并抛出。状态快照从事件重新计算，不承担原始记录。阶段推进不是单一日历，也并非必须每道门自然通过：成长期内按判断、拒绝和修订事件计数，超期允许以 forced 标记放行，显示阶段同时受时间和门约束。价值是观察可回查的演变轨迹；这些规则和时间不能证明模型获得了自我或现实可靠性。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:487-497](https://github.com/mochi-fish/dsh-fish/blob/53f42081b6651e227de28261b64342dbf65ca957/lib/index.js#L487-L497)

注册真实捕获工具。

<details>
<summary>查看原文（11行）</summary>

```text
    if (ctx.tools?.register) {
      // 工具使用经验（2026-11-07，用户 m00882）：注册期间把 register 换成
      // 「包一层 execute 再交出去」的版本，用完立刻换回来。这样 12 个 registerXxx
      // 一行都不用改，`defineTool` 的「定义原样交出去」约定也不动。
      withUseDuringRegistration(ctx, root, () => {
        for (const reg of [
          () => registerCapture(ctx, { root, tenant: tenancy }),
          // 2026-11-01（issue #16 第二半，用户 m03454）：这两个以前没拿到 tenancy，
          // 于是同机任何工作区加载这个插件都能替她写一条 looked:（"她看过了"）——
          // 看过就是永久判决，而按下判决的人不留名字。现在与 growth_commit 同一条闸。
          () => registerLook(ctx, { root, client: baseConfig.client, tenant: tenancy }),
```

</details>

**依据 2 · 源码核查**：[lib/capture.js:677-689](https://github.com/mochi-fish/dsh-fish/blob/53f42081b6651e227de28261b64342dbf65ca957/lib/capture.js#L677-L689)

输入及引用形成追加事件。

<details>
<summary>查看原文（13行）</summary>

```text
          const ev = await appendEvent(
            {
              type: args?.type,
              text: words,
              refs: refIds.length ? refIds : undefined,
              verdict: args?.verdict,
              confidence: args?.confidence == null ? undefined : Number(args.confidence),
              // 承诺档位与理由（2026-12-05，用户 m02670 / m02712）：只在判断上记。
              ...(stand ? { stand } : {}),
              ...(whyArg ? { why: whyArg } : {}),
              // 锚（1.2.1）：pin:false 是撤销，必须落盘；reviewAt 只跟 true 一起。
              ...(pinArg !== null ? { pin: pinArg } : {}),
              ...(reviewAtArg ? { reviewAt: reviewAtArg } : {}),
```

</details>

**依据 3 · 源码核查**：[lib/store.js:398-413](https://github.com/mochi-fish/dsh-fish/blob/53f42081b6651e227de28261b64342dbf65ca957/lib/store.js#L398-L413)

实际追加与写失败。

<details>
<summary>查看原文（16行）</summary>

```text
    await ensureDir(p.root)
    await appendLine(p.events, JSON.stringify(ev), root)
  } catch (err) {
    // 2026-10-29（用户 m02241）：写失败以前是**完全静默**的——磁盘满、权限、文件被独占，
    // 调用方普遍写成 `.catch(() => {})`，于是「她说了但没落盘」这种最典型的故障
    // 在日志里一个字都不留。0.7.4 那三个 appendEvent 参数错位 bug 能潜伏整个 0.6.x，
    // 就是因为这一层没有声音。这里补一行，错误继续往上抛（调用方的语义不变）。
    logLine('error', [
      '事件没写进去：',
      `type=${type || '?'}`,
      `source=${String(ctx?.source ?? '?')}`,
      `${err?.code ?? ''} ${String(err?.message ?? err).slice(0, 300)}`,
    ], root)
    throw err
  }
  return ev
```

</details>

**依据 4 · 源码核查**：[lib/store.js:430-448](https://github.com/mochi-fish/dsh-fish/blob/53f42081b6651e227de28261b64342dbf65ca957/lib/store.js#L430-L448)

从事件派生结束状态。

<details>
<summary>查看原文（19行）</summary>

```text
export async function rebuild(root = rootDir(), opts = {}) {
  const { events } = await readEvents(root)
  // 惰性 import：避免 store ←→ derive 的静态循环（derive 不依赖 store，但这样更稳）
  const { deriveSelf } = await import('./derive.js')
  const model = deriveSelf(events, opts)
  const state = {
    builtAt: new Date().toISOString(),
    events: events.length,
    day: model.day,
    stage: model.stage,
    stageName: model.stageName,
    stageForced: model.stageForced,
    name: model.name,
    beliefCount: model.beliefCount,
    absenceDays: model.absenceDays,
    // needs 落盘只是为了排查，观测台与提示词都不会返回它（N2）
    needs: model.needs,
  }
  await writeState(state, root)
```

</details>

**依据 5 · 源码核查**：[lib/derive.js:2610-2644](https://github.com/mochi-fish/dsh-fish/blob/53f42081b6651e227de28261b64342dbf65ca957/lib/derive.js#L2610-L2644)

通过和期限放行保留不同记录。

<details>
<summary>查看原文（35行）</summary>

```text
  const passed = []
  const forced = []
  let gateStage = 1
  for (let s = 1; s <= 3; s++) {
    const gate = GATE_ORDER[s - 1]
    if (gatePassed(gate, model)) {
      passed.push(gate)
      gateStage = s + 1
      continue
    }
    if (day > growthDays) {
      forced.push(gate)
      gateStage = s + 1
      continue
    }
    break
  }

  model.stageGate = {
    passed,
    // 下一道还没过、也没被时间兜底放行的门。原来取 GATE_ORDER[passed.length]：成长期过后
    // 兜底放行的进 forced、不进 passed，信任、主动过了而自主没过时，会指着已经过了的「主动」。
    // 成长期里 passed 总是从头连着的，两种取法一样；成长期过后没过的都放行了，这里就是 null。
    pending: GATE_ORDER.find((g) => !passed.includes(g) && !forced.includes(g)) ?? null,
    // 第一道还没真过的门，不管它是不是兜底放行了。pending 是给人看的「下一个瓶颈」，
    // 成长期过后恒为 null；选卡加权（generator.js）要的是这个：立场清单只认真过的三道门
    // （stance.js 的 gatesDone），兜底放行不算数，期满以后还得把推门的卡往前摆。
    // 成长期里它和 pending 一样。
    next: GATE_ORDER.find((g) => !passed.includes(g)) ?? null,
    forced,
    gateStage,
  }
  model.elapsedStage = elapsedStage
  model.stage = Math.min(elapsedStage, gateStage)
  model.stageName = STAGE_NAMES[model.stage - 1]
```

</details>

**依据 6 · 源码核查**：[lib/derive.js:2694-2708](https://github.com/mochi-fish/dsh-fish/blob/53f42081b6651e227de28261b64342dbf65ca957/lib/derive.js#L2694-L2708)

行为事件定义门槛。

<details>
<summary>查看原文（15行）</summary>

```text
function gatePassed(gate, m) {
  const f = m.facts || {}
  const need = gateNeed(m.growthDays)
  switch (gate) {
    case 'trust': return m.beliefCount >= need.trust
    // 自主：真的拒绝执行过某件事。30 天口径仍是两次（2026-10-24 收紧）；
    // 7 / 14 天降到一次（见 gateNeed）。
    // 只认 refusal 事件与「我 + 拒绝词 + 具体动作」，追问式的「要不要」不算；
    // 原来是 needs.autonomy >= 0.3，那是给关系套一个 0–1 的隐形分。
    case 'autonomy': return (f.refused ?? 0) >= need.autonomy
    // 主动：她至少推翻/修正自己先前的判断（revise 事件，或 corrected 标记）。
    // 短周期同样降到一次。
    case 'competence': return (f.revises || 0) + (f.corrected || 0) >= need.competence
    default: return true
  }
```

</details>

#### 缺口

- 未把相同对话语料在多个模型进行可复算对照。
  **影响**：不能以阶段表示人格成长效果。
  **进一步探讨**：固定合成事件、时间及判据并检查通过与 forced 两种状态。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 检索、归属和删改边界是否能支撑可信回忆？

**研究主题**：功能与机制、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

回忆先检查当前读取资格，然后根据词、范围和记录关联评分。前排候选覆盖不足时返回空，软时间窗口可以再尝试更宽范围，严格时间窗口不会。事件记录可重建，用户的日常遗忘和一条记录没有进入当前查询输出不等于原事件删除。捕获层对无有效事件形状的确认降为猜测，带引用事件在追加时尝试核历史编号；读取失败时该层只有更窄的验证，强可信依然要回原材料和读回结果。若根迁移完成但 Host 未重启，追加明确拒绝旧位置，可防止写进空旧库。

#### 证据与依据

**依据 1 · 源码核查**：[lib/recall.js:1414-1419](https://github.com/mochi-fish/dsh-fish/blob/53f42081b6651e227de28261b64342dbf65ca957/lib/recall.js#L1414-L1419)

回忆工具实际读取资格检查。

```text
      async execute(args, exec) {
        // 2026-12-07（用户 m02895）：只读工具以前没有这道门——别的屋子顺手调一下就把她的旧事读走了。
        // 拒绝时回 found:false + 那句话；不抛错，免得调用方把「不是你的」当成「插件坏了」。
        const guard = guardRead(root, exec, 'her_recall')
        if (!guard.ok) return { found: false, text: guard.note }
        const wantKind = String(args?.kind ?? '').trim()
```

**依据 2 · 源码核查**：[lib/recall.js:854-871](https://github.com/mochi-fish/dsh-fish/blob/53f42081b6651e227de28261b64342dbf65ca957/lib/recall.js#L854-L871)

覆盖不足留空及软窗口可扩大。

<details>
<summary>查看原文（18行）</summary>

```text
  if (!timeline && coverageGate && scored.length) {
    let topCov = 0
    for (const s of scored.slice(0, limit)) if (s.cov > topCov) topCov = s.cov
    if (topCov < COVERAGE_FLOOR) scored = []
  }

  // 「几天前」这类模糊窗口里全是无关的事，但那条她要的就在附近（2026-12-03，
  // PR #195 第一刀）：窗口没命中，退回不带窗口再找一次。严格窗口不退——
  // 「昨天下午」就是昨天下午，找不到就是找不到。
  if (!scored.length && !timeline && intent?.soft && !o.retriedWithoutWindow
    && (intent.from !== undefined || intent.to !== undefined)) {
    return searchEvents(events, intent.text, {
      ...o,
      retriedWithoutWindow: true,
      missedLabel: String(intent.label ?? ''),
      missedFrom: intent.from,
      missedTo: intent.to,
    })
```

</details>

**依据 3 · 源码核查**：[lib/capture.js:610-619](https://github.com/mochi-fish/dsh-fish/blob/53f42081b6651e227de28261b64342dbf65ca957/lib/capture.js#L610-L619)

未有对应事件形状的判断降档。

<details>
<summary>查看原文（10行）</summary>

```text
          const standArg = ['view', 'hold', 'guess'].includes(String(args?.stand ?? ''))
            ? String(args.stand)
            : ''
          // 没有具体事件可指的「我认下」不能算 hold：那是把一句顺口的话升成锚。
          // 这里降成 guess 并把原因带在回执里；schema 还有最后一道校验，直接 appendEvent 也绕不过。
          const heldRef = refIds.some((id) => /^ev_[0-9A-Z]{26}$/.test(id))
          const stand = standArg === 'hold' && !heldRef ? 'guess' : standArg
          const standNote = standArg === 'hold' && !heldRef
            ? '这条没有指回具体的事，先按「我猜的」放；要认下，下次带上 refs。'
            : ''
```

</details>

**依据 4 · 源码核查**：[lib/store.js:344-378](https://github.com/mochi-fish/dsh-fish/blob/53f42081b6651e227de28261b64342dbf65ca957/lib/store.js#L344-L378)

拒向迁移前目录写并检查部分带引用事件。

<details>
<summary>查看原文（35行）</summary>

```text
async function appendEventUnlocked(raw, ctx, root) {
  // 迁移写完指针之后、重启之前：这个 root 已经搬走了（老目录改名封存）。
  // 以前这里照写——ensureDir 把老位置重新建出来，写出一份只有新事件的 events.jsonl，
  // 重启后走指针去新位置，这几条就丢了。现在直接拒：没写成要让调用方知道。
  if (movedTo(root)) {
    logLine('warn', [
      '事件没写（数据目录已经迁走，等重启）：',
      `type=${String(raw?.type ?? '') || '?'}`,
      `source=${String(ctx?.source ?? '?')}`,
    ], root)
    const err = new Error(MOVED_NOTE)
    err.code = 'EFISHMOVED'
    throw err
  }
  // 2026-10-27（0.5.8）：把「已有事件的 id 集合」交给校验器，让 refs 能真的查到。
  //
  // 只在写 revise / narration 时才去读一遍全量事件流——这两类才带 refs 义务，
  // 别的写（meta、diary、voice…）占绝大多数，不该为它们多读一次盘。
  // 读失败当「不知道有哪些 id」处理（knownIds = null），退化成 0.5.7 的只查非空，
  // 不能因为查不了就拒收她的正常写入。
  let knownIds = null
  const type = String(raw?.type ?? '')
  // 2026-12-07（审查报告 P1-1）：`scene` / `dream` 也带 refs（画面要指回具体那件事），
  // 以前它们不在名单里，refs 只查了「非空」、没查「真的有这一条」。
  if (type === 'revise' || type === 'narration' || type === 'scene' || type === 'dream') {
    try {
      const { events } = await readEvents(root)
      knownIds = new Set(events.map((e) => e.id).filter(Boolean))
    } catch {
      knownIds = null
    }
  }
  let ev
  try {
    ev = cleanStrings(validateEvent(raw, { ...ctx, knownIds }))
```

</details>

**依据 5 · 源码核查**：[lib/store.js:430-448](https://github.com/mochi-fish/dsh-fish/blob/53f42081b6651e227de28261b64342dbf65ca957/lib/store.js#L430-L448)

材料仍存在于事件文件。

<details>
<summary>查看原文（19行）</summary>

```text
export async function rebuild(root = rootDir(), opts = {}) {
  const { events } = await readEvents(root)
  // 惰性 import：避免 store ←→ derive 的静态循环（derive 不依赖 store，但这样更稳）
  const { deriveSelf } = await import('./derive.js')
  const model = deriveSelf(events, opts)
  const state = {
    builtAt: new Date().toISOString(),
    events: events.length,
    day: model.day,
    stage: model.stage,
    stageName: model.stageName,
    stageForced: model.stageForced,
    name: model.name,
    beliefCount: model.beliefCount,
    absenceDays: model.absenceDays,
    // needs 落盘只是为了排查，观测台与提示词都不会返回它（N2）
    needs: model.needs,
  }
  await writeState(state, root)
```

</details>

#### 缺口

- 未核实多租户、历史迁移和隐私清除的实际行为。
  **影响**：不宜将含敏感内容的真实记忆导入。
  **进一步探讨**：仅对合成样本复查上下文隔离、断开和事件不篡改。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 哪种合成会话能低负担检验是否比手动记录更有用？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

观察用两条先后矛盾的合成记录，与手工保存日志并回看对照。要求能指出所引用的原事件、哪些只是草稿判断、发生时间兜底时的状态。费用分别计模型上下文、持久目录和备份空间、人工检查；未见量化。后台调度在宿主激活时装配，停用尝试回收，退出时的备份有时限，不能视作已完成保护。备份路径可按开关省略凭据，默认擦除相关字段，但日志正文不是经实际保密验证的工件。保持外部连接和主动活动关闭，只保留合成材料。待测试在回忆中同时显示阶段证据和原判定，若不能减少用户误读或增加总体成本，应保留手工日志。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:586-596](https://github.com/mochi-fish/dsh-fish/blob/53f42081b6651e227de28261b64342dbf65ca957/lib/index.js#L586-L596)

宿主启动调度。

<details>
<summary>查看原文（11行）</summary>

```text
    scheduler = startScheduler(ctx, {
      root,
      herDir,
      wsId: home.wsId,
      sessionId: home.sessionId,
      log: (...a) => logger.info(...a),
      // 2026-11-20（用户 m02056）：调度器以前只有一条 info 车道，tick/wake/proactive
      // 这些真失败也写成 info，`grep warn` 一条抓不到。现在给它两条真车道。
      logWarn: (...a) => logger.warn(...a),
      logError: (...a) => logger.error(...a),
    })
```

</details>

**依据 2 · 源码核查**：[lib/index.js:648-664](https://github.com/mochi-fish/dsh-fish/blob/53f42081b6651e227de28261b64342dbf65ca957/lib/index.js#L648-L664)

卸载停止调度与有限时长备份。

<details>
<summary>查看原文（17行）</summary>

```text
    try { scheduler?.dispose?.() } catch { /* ignore */ }
    try { clearWakeSection() } catch { /* ignore */ }
    for (const d of disposers) { try { d() } catch { /* ignore */ } }
    // 临走前抢刷一次兜底备份（用户 m00597）：谁也不知道哪次启动是最后一次，
    // 关机前这一下是最后的机会。跟 released 一起 race，且自带 2 秒上限——
    // 磁盘卡住时不能把卸载也挂住，依赖这个插件的服务还在等它。
    const flushed = Promise.resolve()
      .then(() => scheduler?.flushBackup?.())
      .catch(() => {})
    // 磁盘卡住时别把卸载也挂住，依赖这个插件的服务要等它。用不 ref 的定时器，它不该拖住进程
    return Promise.race([Promise.all([released, flushed]), sleep(2000, undefined, { ref: false })])
  }

  // 宿主的 cordis 4 没有 'dispose' 事件，也不管 apply 返回的 { dispose }，只认 ctx.effect。
  // 只挂事件的话，插件停用后定时器还在跑，再启用时新旧两个调度器一起叫她。
  if (typeof ctx.effect === 'function') ctx.effect(() => shutdown, 'dsh-fish.shutdown')
  else ctx.on?.('dispose', shutdown)
```

</details>

**依据 3 · 源码核查**：[lib/backup.js:407-416](https://github.com/mochi-fish/dsh-fish/blob/53f42081b6651e227de28261b64342dbf65ca957/lib/backup.js#L407-L416)

默认备份执行凭据清理，解析失败时排除。

<details>
<summary>查看原文（10行）</summary>

```text
      // 凭据默认不进包（2026-11-16，用户 m00605）：擦完的字节数才是它在包里的体积，
      // 后面的 64MB / 恢复上限都按这个数算，不能拿原始文件大小顶替。
      let data = text
      if (!withSecrets) {
        const scrubbed = scrubSecrets(f.rel, text)
        // 结构读不出来就不装这个文件：宁可包里缺 owner.json（恢复后重新登录一次），
        // 也不赌一份解析不了的文本里没有凭据。skipped 里会照实写一行。
        if (scrubbed?.broken) {
          out.push({ rel: f.rel, why: '结构读不出来，凭据擦不干净，没装进包' })
          return null
```

</details>

**依据 4 · 源码核查**：[lib/derive.js:2628-2644](https://github.com/mochi-fish/dsh-fish/blob/53f42081b6651e227de28261b64342dbf65ca957/lib/derive.js#L2628-L2644)

通过及强制放行字段可用于对照。

<details>
<summary>查看原文（17行）</summary>

```text
  model.stageGate = {
    passed,
    // 下一道还没过、也没被时间兜底放行的门。原来取 GATE_ORDER[passed.length]：成长期过后
    // 兜底放行的进 forced、不进 passed，信任、主动过了而自主没过时，会指着已经过了的「主动」。
    // 成长期里 passed 总是从头连着的，两种取法一样；成长期过后没过的都放行了，这里就是 null。
    pending: GATE_ORDER.find((g) => !passed.includes(g) && !forced.includes(g)) ?? null,
    // 第一道还没真过的门，不管它是不是兜底放行了。pending 是给人看的「下一个瓶颈」，
    // 成长期过后恒为 null；选卡加权（generator.js）要的是这个：立场清单只认真过的三道门
    // （stance.js 的 gatesDone），兜底放行不算数，期满以后还得把推门的卡往前摆。
    // 成长期里它和 pending 一样。
    next: GATE_ORDER.find((g) => !passed.includes(g)) ?? null,
    forced,
    gateStage,
  }
  model.elapsedStage = elapsedStage
  model.stage = Math.min(elapsedStage, gateStage)
  model.stageName = STAGE_NAMES[model.stage - 1]
```

</details>

#### 缺口

- 未验证真实网络隔离、备份内容和停用后的异步活动。
  **影响**：只能观察，不能把开关当成实际无后台作用。
  **进一步探讨**：在离线隔离环境仅用合成记录检查，保持人工笔记随时接管。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
