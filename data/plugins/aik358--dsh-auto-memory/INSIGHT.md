# DSH Auto Memory

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[8c00f4b](https://github.com/Aik358/dsh-auto-memory/tree/8c00f4bc80659bb997ee438147deb1b62bc02e99)

<!-- BEGIN META -->
[![GitHub ★ 216](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=216&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Aik358/dsh-auto-memory) [![npm 30d 19,400](https://img.shields.io/static/v1?label=npm+30d&message=19%2C400&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@a9i5k4/dsh-auto-memory) [![最新发布 2026-11-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@a9i5k4/dsh-auto-memory)
<!-- END META -->

> **功能**：给 DSH 会话提供工作区和用户级记忆、上下文注入、事实保护、检索及后台归并。

> **亮点**：把记忆投递绑定到实际请求，并将预装配保留文本和最终准入分开。事实库还保留用户明确来源的覆盖保护。[Q01](#research-q01) [Q03](#research-q03)

> **主要限制**：按敏感标题过滤的规则不覆盖所有私有数据；宿主诊断和其它读取通路仍需分别限定。后台状态也不能从单个 UI 概括。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 重复跨会话协作时，持久记录怎样进入本次实际模型请求？](#detail-section-11)
  - [Q02 · 自动过滤是否能把所有敏感内容留在模型之外？](#detail-section-12)
  - [Q03 · 显式事实保护和后台归并能保证哪些写入行为？](#detail-section-13)
  - [Q04 · 怎样在不带真实私有材料时检验采用价值和退出？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：长期使用 DSH 并维护多个工作区的人，需要在不同会话复用约定、回看来源并限制模型读取范围。[Q01](#research-q01)

手工将项目规则与 Markdown 笔记放进当前请求，内容和时点由用户控制；插件以动态会话框架和持久记忆降低重复输入。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 动态记忆投递 | 复用工作区与用户级约定 | 依据真实请求范围，不能担保模型采纳 |
| 敏感段准入 | 阻止已标记段进入自动上下文 | 非全面脱敏，原文件不变 |
| 显式事实保护 | 防止推断取代用户事实 | 只对能辨认来源的事实成立 |
| 后台归并 | 从近期内容形成更新候选 | 可信回执及用户级待确认有要求 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 会话及工具服务 | 是 | 装配上下文和运行能力 | 停止适用 |
| 可写隔离数据与明确工作区来源 | 对持久成果必需 | 防止规则或事实混入错误资料 | 先保留手工记录 |
| 子代理、语义组件或解释器 | 依具体功能 | 归并或选择特定检索 | 功能失败、未知或退回已有模式 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 选用合成规则与空白工作区 | 不携入用户和项目私有资料 |
| 核对 | 比较用户消息和工具续接的投递 | 检查准入内容和事实拒绝原因 |
| 结束 | 停用注入与写入并保留副本 | 确认来源未扩张，回到手工资料 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 安装和索引开销未测 | 划定资料与权限 | 插件设置范围广 |
| 持续 | 子代理调用、磁盘增长未知 | 管理目录、历史与事实审核 | 模型调用成本不能从代码估计 |
| 退出 | 迁移成本未知 | 保留证据，回读停用状态 | 人工 Markdown 可继续使用 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 自动会话提示 | 请求级装配和保留规则 | 回答收益与实际用量 |
| 敏感段过滤 | 按标题和原文位置准入 | 全部资料私密性 |
| 显式事实 | 推断保护与事务适配 | 真实并发与迁移完整性 |

> **思考**：按敏感标题过滤的规则不覆盖所有私有数据；宿主诊断和其它读取通路仍需分别限定。后台状态也不能从单个 UI 概括。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把记忆投递绑定到实际请求，并将预装配保留文本和最终准入分开。事实库还保留用户明确来源的覆盖保护。[Q01](#research-q01) [Q03](#research-q03)

按事件识别请求，比跨步沿用一次真人输入更贴近交付。持久事实重载校验、既有来源保护和归并结果各使用独立判断。[Q01](#research-q01) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

按敏感标题过滤的规则不覆盖所有私有数据；宿主诊断和其它读取通路仍需分别限定。后台状态也不能从单个 UI 概括。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先观察合成事实与设备侧的隔离状态，核对被送出的段落和实际接收文本。若来源或日志范围失控，关闭自动注入和写入并回手工记录。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查固定 3.4.7 的真实宿主装配、过滤和库写入规则。作者回归未由本轮复跑，未验证真实模型、跨工作区权限和 CUDA。

- 已检查：作者 README、包清单、源码路径 README.zh-CN.md、lib/injection/request-scope.js、lib/index.js、lib/injection-policy.js、lib/fact-store.js、CHANGELOG.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码更新研究覆盖旧稿注入、敏感过滤和退出；新增核查请求身份与用户事实保护。Python、团队、供应商、历史导入与全部检索路径未做运行验证。
- 下一步：用合成条目对照真实请求对应帧和本机记录，比较不受准入与可控退出的情况。

**分析版本**

- **仓库**：[Aik358/dsh-auto-memory](https://github.com/Aik358/dsh-auto-memory)
- **版本号**：3.4.7（[固定提交 8c00f4b](https://github.com/Aik358/dsh-auto-memory/tree/8c00f4bc80659bb997ee438147deb1b62bc02e99)）
- **版本日期**：2026-12-04（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可验证的改进是把实际投递文本的内容指纹与被拒绝的来源分开记录，以减少试用时误以为已排除或已送出的情况。[Q04](#research-q04)

用合成条目对照真实请求对应帧和本机记录，比较不受准入与可控退出的情况。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 232 | 125156 | 88128 | 33335 | — |
| .md | source | 938 | 184550 | — | — | 2809943 |
| .mjs | source | 24 | 6868 | 5164 | 1522 | — |
| .md | example | 3 | 480 | — | — | 4779 |
| .mjs | test | 689 | 136211 | 108093 | 20618 | — |
| .md | test | 6 | 37 | — | — | 121 |

</details>

**活跃度**

[![Issue 未关闭 23](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=23&color=737b86&logo=github)](https://github.com/Aik358/dsh-auto-memory/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 38](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=38&color=737b86&logo=github)](https://github.com/Aik358/dsh-auto-memory/issues?q=is%3Aissue+created%3A2026-11-04T03%3A19%3A25.364Z..2026-12-04T03%3A19%3A25.364Z) [![近30天关闭 51](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=51&color=737b86&logo=github)](https://github.com/Aik358/dsh-auto-memory/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-04T03%3A19%3A25.364Z..2026-12-04T03%3A19%3A25.364Z)



统计日期：2026-12-04。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：记忆如何进入本次模型请求，过滤与事实写入各能保护什么，何时应回到手工记录？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 重复跨会话协作时，持久记录怎样进入本次实际模型请求？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

目标是反复向 Agent 解释项目约定、又希望约定可复查的开发者。相比每次把 Markdown 人工贴入对话，宿主可从持久层拼接需要的上下文，在当前请求附近区分真人消息、工具续接与预装配。request-scope 借最近 turn/start、step/end 和 step/start 计算真实位置，预装配回退到最近保留的 runtime section，遇压缩或被替换的历史引用则不给旧帧。实际装配依据调用环境和请求阶段，避免把初步拼接当成完整帧已经送达；最终准入的规则审计与实际保留文本关联。这是交付范围改进，不能从事件阶段直接获得模型实际采纳率、缓存命中或结果质量。

#### 证据与依据

**依据 1 · 作者声明**：[README.zh-CN.md:237-246](https://github.com/Aik358/dsh-auto-memory/blob/8c00f4bc80659bb997ee438147deb1b62bc02e99/README.zh-CN.md#L237-L246)

作者描述静态纪律与动态记忆的持久化愿景。

<details>
<summary>查看原文（10行）</summary>

```text
- **每次追加检查点后必须重写 `sections`。** 只追加不刷四段，四段会静默烂成陈旧快照——注入的 `next` 会开始指向你早就做完的事。

白板（`handoff/PLAN.md`）是**事件的投影**，不是手写文档：改事件，它自己会重渲染。

静态纪律进 system prompt——字节级稳定，前缀缓存持续命中，从不反复重编码历史；动态记忆走运行时快照，只带最近一天的日志与反思摘要，其余按需经 `memory_read` / `memory_recall` 取回。**凭证/密钥段永远被过滤在提示词之外。**

**记，不需要你动手。** 每轮对话结束，一个小型子代理静默做一次"要不要记"的判断：值得记的主题分组写进日志（`## 主题（HH:MM）`+要点），长期决策晋升项目笔记，跨项目规则晋升用户级记忆，闲聊跳过。失败不慌——进队列，每 5 分钟重试，一个 15 秒心跳文件证明循环活着。每日写入有预算，超限时 AI 先合并去重再落笔——她记得节制，也记得不丢。

阶段性再回头一次：`memory_consolidate` 让她通读近期日志，发散提炼值得长期固化的要点升格进项目笔记——自动沉淀管"每轮结束记流水"，这一步管"过一阵子，什么值得留下来"。

```

</details>

**依据 2 · 源码核查**：[lib/injection/request-scope.js:14-42](https://github.com/Aik358/dsh-auto-memory/blob/8c00f4bc80659bb997ee438147deb1b62bc02e99/lib/injection/request-scope.js#L14-L42)

以宿主事件划分请求与用户来源。

<details>
<summary>查看原文（29行）</summary>

```text
export function deliveryRequestScope(events) {
  let open, newestHuman, openHuman;
  let key = '';
  if (Array.isArray(events)) for (let i = events.length - 1; i >= 0; i--) {
    const e = events[i];
    if (!e) continue;
    if (e.type === 'step/end' || e.type === 'turn/start' || e.type === 'turn/end') {
      const prefix = e.type === 'step/end' ? 'e:' : e.type === 'turn/start' ? 't:' : 'closed:';
      if (isSequence(e.seq)) key = prefix + e.seq;
      return { key, position: position(open?.data), phase: open ? 'open' : 'proposal',
        human: e.type !== 'turn/end' && !!newestHuman, humanSeq: e.type !== 'turn/end' ? newestHuman?.seq ?? null : null };
    }
    if (e.type === 'step/start') {
      if (open) break;
      open = e;
      openHuman = newestHuman;
    } else if (!newestHuman && e.type === 'user/message' && isUserInput(e.data)) {
      newestHuman = e;
    }
  }
  return { key: open && isSequence(open.seq) ? 's:' + open.seq : '', position: position(open?.data),
    phase: open ? 'open' : 'unknown', human: !!openHuman, humanSeq: openHuman?.seq ?? null };
}

export function claimedHuman(scope, claim) {
  if (scope.phase === 'open' && scope.position && claim?.position === scope.position &&
      (!claim.key || !scope.key || claim.key === scope.key)) return claim.human === true;
  return scope.human === true;
}
```

</details>

**依据 3 · 源码核查**：[lib/injection/request-scope.js:44-65](https://github.com/Aik358/dsh-auto-memory/blob/8c00f4bc80659bb997ee438147deb1b62bc02e99/lib/injection/request-scope.js#L44-L65)

预装配取仍有效的上下文快照。

<details>
<summary>查看原文（22行）</summary>

```text
// The first assembly only proposes a request. Returning the last retained text avoids both
// spending a grant and introducing a main-section change just to open an otherwise empty step.
export function retainedSection(events, name) {
  if (!Array.isArray(events)) return '';
  let replaced;
  for (let i = events.length - 1; i >= 0; i--) {
    const e = events[i];
    if (!e) continue;
    if (e.type === 'compaction/summary') return '';
    if (e.surfaceOp?.op === 'replace' && Array.isArray(e.sourceEventSeqs)) {
      replaced ??= new Set();
      for (const seq of e.sourceEventSeqs) replaced.add(seq);
    }
    const src = e.type === 'user/message' && e.data?.source;
    if (src?.kind === 'runtime-context' && src.form === 'snapshot') {
      if (replaced?.has(e.seq)) return '';
      const text = Array.isArray(src.sections) && src.sections.find(s => s?.name === name)?.text;
      return typeof text === 'string' ? text : '';
    }
  }
  return '';
}
```

</details>

**依据 4 · 源码核查**：[lib/index.js:24393-24424](https://github.com/Aik358/dsh-auto-memory/blob/8c00f4bc80659bb997ee438147deb1b62bc02e99/lib/index.js#L24393-L24424)

宿主装配依据 proposal/toolSet，保留已有上下文并绑定准入审计。

<details>
<summary>查看原文（32行）</summary>

```text
          if (context.toolSet === undefined) engine._lastRulesAudit = null
          return ''
        }
        const _deliveryTriggersPre = _savedPolicyPre ? effectiveTriggers(engine.config, _runtimePolicyPre) : null
        const _useDeliveryUnitsPre = typeof readDeliveryMode === 'function' && readDeliveryMode(engine.config).mode === 'units'
        const _deliveryTransportPre = _savedPolicyPre && !_useDeliveryUnitsPre ? frameTransport(engine.config, _runtimePolicyPre) : null
        const _transportKeyPre = _deliveryTransportPre ? JSON.stringify(_deliveryTransportPre) : ''
        // M0/M1: 绑定到该 agent 的 runtime 再读取(state 是 per-session getter,避免落到 default runtime 读到空)
        return engine.withAgent(agent, () => {
          const st = engine.stateFor(agent)
          const _requestEventsPre = sessionEventsOf(agent.session)
          const _scopePre = deliveryRequestScope(_requestEventsPre)
          if (context.toolSet !== undefined || (_scopePre.phase === 'proposal' && !_scopePre.human)) {
            // A historical compaction is only a baseline; a new one after this proposal will
            // still advance the sequence seen by the admitted render.
            if (st._compactSeqSeenPre === undefined) {
              st._compactSeqSeenPre = Number(scanPressureSignalsPre(_requestEventsPre).compactionSeq) || 0
            }
            return retainedSection(_requestEventsPre, 'dsh:auto-memory-pre')
          }
          const rememberRulesBudgetPre = (text, audit, reuse = false) => {
            if (!reuse) {
              st._admittedRulesBudgetPre = text && audit?.totalChars > 0
                ? { text, audit: { ...audit, at: Date.now() } } : null
            }
            const admitted = st._admittedRulesBudgetPre
            engine._lastRulesAudit = admitted && admitted.text === text ? admitted.audit : null
            return text
          }
          const rejected = _transportKeyPre && st._deliveryTransportReceiptPre
          if (rejected && !rejected.ok && !rejected.reminderOnly && rejected.transportKey === _transportKeyPre
              && rejected.requestKey && rejected.requestKey === String(engine.requestIdPre(agent) || '')) return rememberRulesBudgetPre('')
```

</details>

#### 缺口

- 未调用真实模型核验一轮多步的实际上下文
  **影响**：不能确认减少重复解释或费用
  **进一步探讨**：只用合成规则对照模型接收事件、准入规则记录与最终结果

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 自动过滤是否能把所有敏感内容留在模型之外？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

固定过滤以 Markdown 二级标题的敏感关键词识别段落，保留原文件与字节位置；对已有敏感段落的来源，命中条目必须提供安全原文行号，旧派生摘要在可准入时从原文重新拼接。该机制可降低已标记敏感段通过目录或摘要进入自动上下文的机会，无法证明未标记文本、其他来源及显式全文读取都安全。固定产物还含 pre-step 诊断段，条件允许时可尝试将部分消息前缀追加到本机调试文件；源码说明这是一条条件路径，未运行确认写出。授权和保留要求不能只靠标题过滤解决，涉及凭证或未授权文件应保留外部隔离并检查日志和注入实际范围。

#### 证据与依据

**依据 1 · 源码核查**：[lib/injection-policy.js:1-28](https://github.com/Aik358/dsh-auto-memory/blob/8c00f4bc80659bb997ee438147deb1b62bc02e99/lib/injection-policy.js#L1-L28)

过滤只针对自动注入，按标题识别且保留原文件。

<details>
<summary>查看原文（28行）</summary>

```text
// Automatic injection policy only. Source files, anchors, digests and explicit
// user-authorized full-file reads remain intact.
export function sensitiveSections(text) {
  const lines = String(text || '').split('\n')
  const blocked = []
  const ranges = []
  let skip = false, byte = 0
  for (const line of lines) {
    // A supported UTF-8 BOM belongs to the source bytes, not the first heading.
    // Ignore it only for recognition; keep lines and byte coordinates intact.
    const heading = blocked.length === 0 ? line.replace(/^\uFEFF/, '') : line
    if (/^## /.test(heading)) skip = /敏感|凭据|令牌|口令|token|密钥|secret|password|credential|pat\b|api\s*key/i.test(heading)
    blocked.push(skip)
    const end = byte + Buffer.byteLength(line + '\n', 'utf8')
    if (skip) ranges.push({ start: byte, end })
    byte = end
  }
  return { lines, blocked, ranges }
}

export function stripSensitiveSections(text, { preserveLines = false } = {}) {
  const { lines, blocked } = sensitiveSections(text)
  const safe = lines.map((line, i) => blocked[i] ? '' : line).join('\n')
  return preserveLines ? safe : safe.replace(/\n{3,}/g, '\n\n').trim()
}

export function sensitiveRecord(policy, start, end) {
  return policy.ranges.some(r => start < r.end && end > r.start)
```

</details>

**依据 2 · 源码核查**：[lib/injection-policy.js:31-57](https://github.com/Aik358/dsh-auto-memory/blob/8c00f4bc80659bb997ee438147deb1b62bc02e99/lib/injection-policy.js#L31-L57)

对敏感来源按原文范围准入并重建摘录。

<details>
<summary>查看原文（27行）</summary>

```text
// A summarized hit no longer carries its parent section. Require its original
// line range when its source has excluded sections; old unlocated projections
// fail closed for that source, while entirely ordinary sources stay compatible.
export function filterSensitiveHits(hits, sources) {
  const entries = sources.map(s => ({ ...s, policy: sensitiveSections(s.text) }))
  const kept = [], dropped = []
  for (const h of Array.isArray(hits) ? hits : []) {
    if (!h) continue
    const ref = String(h.sourceRef || h.path || '')
    const source = entries.find(s => ref && (ref === s.path || ref === s.sourceRef))
      || entries.find(s => s.layer === h.layer)
    let allowed = true, admitted = h
    if (source && source.policy.ranges.length) {
      const start = Number(h.lineStart), end = Number(h.lineEnd)
      allowed = Number.isInteger(start) && Number.isInteger(end) && start > 0 && end >= start
        && end <= source.policy.lines.length
        && !source.policy.blocked.slice(start - 1, end).some(Boolean)
      if (allowed) {
        // Do not trust an old derived summary merely because its locator is safe.
        // Rebuild drilldown from admitted original lines before rendering.
        const text = source.policy.lines.slice(start - 1, end).join('\n')
        admitted = { ...h, excerpt: text, excerptFull: text, text, oneLine: '', summary: '', title: '' }
      }
    }
    // Covers complete self-contained blocks from other sources, too.
    if (allowed) allowed = !['excerptFull', 'excerpt', 'text', 'heading', 'title', 'summary', 'oneLine']
      .some(key => admitted[key] && sensitiveSections(admitted[key]).ranges.length)
```

</details>

**依据 3 · 源码核查**：[lib/index.js:24101-24141](https://github.com/Aik358/dsh-auto-memory/blob/8c00f4bc80659bb997ee438147deb1b62bc02e99/lib/index.js#L24101-L24141)

诊断分支提取有限消息内容，并在条件满足时尝试写出。

<details>
<summary>查看原文（41行）</summary>

```text
  ctx.on('agent/pre-step', async (payload, next) => {
    // ★★2026-10-28 无条件探针（方案 A 第二次尝试）：必须放在 handler **最外层**。
    //   上一次失败原因：探针被包在 `if (stP && okNum(turn) && okNum(step))` 里面，
    //   而 stP 还依赖 hasReliableSessionIdentity(agent) —— 三层条件任一不满足就静默不写盘。
    //   现在先无条件记录「handler 有没有被调用 / payload 有什么 / messages 几条」。
    try {
      if (engine._hubProbe !== false) {
        const _ms = (payload && Array.isArray(payload.messages)) ? payload.messages : null
        const _pick = function (m) {
          const row = { role: (m && m.role) || '', srcType: typeof (m && m.source) }
          try { const sv = m && m.source; row.src = (sv && typeof sv === 'object') ? Object.assign({}, sv) : String(sv) } catch (_) { row.src = null }
          try {
            const c = m && m.content
            if (typeof c === 'string') row.head = c.slice(0, 130)
            else if (Array.isArray(c)) row.head = c.map(function (b) { return (b && b.text) || '' }).join('').slice(0, 130)
            else row.head = ''
          } catch (_) { row.head = '' }
          return row
        }
        let _acwd = '', _wcwd = '', _eq = null, _hasId = null
        try { _acwd = String((payload.agent.session.header && payload.agent.session.header.cwd) || '') } catch (_) {}
        try { _wcwd = String(engine._workbenchCwd() || '') } catch (_) {}
        try { if (_acwd && _wcwd) _eq = engine._pathKey(_acwd) === engine._pathKey(_wcwd) } catch (_) {}
        try { _hasId = !!engine.hasReliableSessionIdentity(payload.agent) } catch (_) {}
        appendFileSync('D:/dsh-auto-memory/artifacts/_hub-prestep-probe.jsonl', JSON.stringify({
          at: Date.now(),
          phase: 'entry',
          payloadKeys: payload ? Object.keys(payload) : null,
          turn: payload ? payload.turn : null,
          step: payload ? payload.step : null,
          hasAgent: !!(payload && payload.agent),
          msgsIsArray: Array.isArray(payload && payload.messages),
          msgsLen: _ms ? _ms.length : null,
          msgs: _ms ? _ms.slice(0, 4).map(_pick) : null,
          agentCwd: _acwd,
          workbenchCwd: _wcwd,
          cwdKeyEqual: _eq,
          hasSessionIdentity: _hasId,
        }) + String.fromCharCode(10))
      }
    } catch (_) {}
```

</details>

#### 缺口

- 未确认当前宿主所有路径对误分类与诊断文件的运行边界
  **影响**：无法把固定标题策略当作数据丢失防护
  **进一步探讨**：用不含真实凭证的对照标记检查过滤、读取与本地记录各自范围

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 显式事实保护和后台归并能保证哪些写入行为？

**研究主题**：功能与机制、工程质量与复用、依赖、兼容与流程

#### 完整回答

缓存、日志归纳与事实库不是一个状态。新事实覆盖先读同元组生效记录，若库中有用户明确来源，自动推断的不同值被拒，同值也不会改有效期和来源。文件适配器有单个写操作的事务重读和回滚，纯内存适配器不会走这个文件事务。归并需要宿主子代理服务，读取失败、超时、无可信结果和未知状态有状态值，无可信正文时不写入；允许生成候选后仍须对用户级记忆经过确定性过滤与待确认流程。作者记录了新后台激活归并保护、搜索诊断及 Python 环境切换自检，均是作者范围内结果，本轮未复跑 CUDA 或多宿主授权。

#### 证据与依据

**依据 1 · 源码核查**：[lib/fact-store.js:732-755](https://github.com/Aik358/dsh-auto-memory/blob/8c00f4bc80659bb997ee438147deb1b62bc02e99/lib/fact-store.js#L732-L755)

按已有用户来源阻止属于推断的覆盖。

<details>
<summary>查看原文（24行）</summary>

```text
  function supersede(cand) {
    if (disposed) return { ok: false, reason: 'disposed', outcome: 'disposed' }
    const v = validateFactCandidatePre(cand)
    if (!v.ok) return { ok: false, reason: v.reason, outcome: 'invalid' }
    // #183：保持事实性拒绝的相同回执和诊断计数。
    if (!looksFactCandidatePre(v.candidate).ok) return upsert(v.candidate)
    const c = { ...v.candidate }
    if (c.epistemicStatus === undefined) c.epistemicStatus = defaultEpistemicStatusPre(c)
    const now = nowFn()
    const active = facts.filter((f) => isActiveTuple(f, c.scope, c.subject, c.predicate, now))
    const existing = active[0]
    const replacing = existing && isFactConflict(existing, c)
    // #550：判断依据是已保存的来源。旧快照也可能用 sourceClass/origin 记录用户来源。
    const hasUserFact = active.some((f) =>
      f.sourceKind === 'explicit' || f.sourceClass === 'user-memory' || f.origin === 'user')
    if (hasUserFact && c.sourceKind !== 'explicit') {
      if (replacing) return { ok: false, outcome: 'supersede-blocked', reason: 'explicit-fact-protected' }
      // 同值不需要更改用户事实（包括有效期、来源等元数据）。
      stats.upserts++
      stats.inferenceBlocked++
      return { ok: true, outcome: 'inference-blocked', existing: cloneFact(existing) }
    }
    // 旧快照可能用不同 ID 保存同一元组；遇到多条生效记录时不猜替换目标。
    if (replacing && active.length > 1) {
```

</details>

**依据 2 · 源码核查**：[lib/fact-store.js:1186-1224](https://github.com/Aik358/dsh-auto-memory/blob/8c00f4bc80659bb997ee438147deb1b62bc02e99/lib/fact-store.js#L1186-L1224)

只有文件事务适配器执行快照重读与失败回滚。

<details>
<summary>查看原文（39行）</summary>

```text
   * ★#274：**单个写操作的事务包装**（重读最新 → 决策 → 提交，全在跨进程锁内）。
   *
   * 为什么必须在门内**重建内存态**（而不是把盘上的行并进内存）：
   *   facts 不是可求并集的集合 —— 撤销、取代、冲突、保留上限淘汰都带方向性，
   *   "取并集"会把已撤销的记录复活、把已解决的冲突带回来。所以这里做的是
   *   「以盘上最新为准重放本次操作」，而不是「合并两份快照」。
   *
   * 失败语义与既有 A-8 契约一致：任何一步失败 ⇒ 还原操作前的内存态、返回 ok:false，
   *   **盘上保持操作前的字节**（原始文件不被半成品覆盖）。
   */
  function mutation(job, fallback = {}) {
    return (...args) => {
      if (disposed) return job(...args)
      if (transactionDepth) return job(...args)                       // 已在门内：单层事务
      if (typeof io.transaction !== 'function') return job(...args)   // 纯内存适配器：原样
      try {
        return io.transaction(fresh => {
          // 盘上是空/无文件，或**本批尚未落盘、且本进程还没加载过**（fresh.facts 非数组）⇒ 以空库为基准。
          // 后者只出现在「批内且批开始前文件不存在」这一种情形（批已落盘中时 transaction 会直接
          // 把本批待写快照交进来）；其余情况一律真实重放，绝不"半个库接着写"。
          if (fresh === null || !Array.isArray(fresh.facts)) { facts = []; conflicts = []; teamReceipts = Object.create(null) }
          else {
            if (fresh.facts.some(f => !validateFactPre(f).ok)) {
              throw new Error('facts-reload-refused: invalid fact snapshot; original file preserved')
            }
            const r = restore(fresh)
            if (!r || r.ok !== true) throw new Error('facts-reload-refused: ' + ((r && r.reason) || 'restore-failed'))
          }
          const before = snapshot({ includeRevoked: true })
          // ★2026-11-09（1.2 第1步）：conflicts 已不在 snapshot 里，回滚基线必须单独存，
          //   否则失败操作对冲突集的改动（新增/解决）不会被还原。
          const beforeConflicts = cloneConflicts()
          const beforeStats = { ...stats }
          const beforePrune = lastPrune
          const restoreAll = () => {
            restore(before)
            conflicts = beforeConflicts.map((c) => ({ ...c }))
            restoreFactStats(beforeStats, beforePrune)
          }
```

</details>

**依据 3 · 源码核查**：[lib/index.js:19832-19874](https://github.com/Aik358/dsh-auto-memory/blob/8c00f4bc80659bb997ee438147deb1b62bc02e99/lib/index.js#L19832-L19874)

归并服务依赖和未知、失败与准备确认的分类。

<details>
<summary>查看原文（43行）</summary>

```text
  async consolidateMemory(agent, days = 7, report = () => {}) {
    const result = (outcome, message) => { report(outcome); return message }
    if (!this._subagents) return result({ kind: 'blocked' }, 'memory_consolidate: subagents 服务不可用,无法调用 AI 提炼。')
    const p = await this.resolvePaths(agent)
    const useConsolidationSources = true
    const { prompt, message, unreadableChannels = [] } = useConsolidationSources
      ? await prepareProductionConsolidationPre({
        paths: p, days, truncateTail,
        listDailyLogs: this.listDailyLogs.bind(this),
        listReflections: this.listReflections.bind(this),
        readMaintenanceLedger: this.config.ledgerDocEnabled === true
          ? this.readLedgerDocForPre.bind(this) : undefined,
      })
      : await this.legacyConsolidationPromptPre(p, days)
    const incompleteSources = unreadableChannels.length > 0
    if (!prompt) return result(incompleteSources ? { kind: 'failed', code: 'SOURCE_READ_FAILED', retryable: true } : { kind: 'noop' }, message)
    const outcome = await this.runSubagentOutcomePre(prompt, 'auto-memory-consolidate-logs', agent)
    if (outcome.kind === 'uncertain' && outcome.timeoutMs) {
      return result(outcome, 'memory_consolidate: AI 提炼超时，已等待 ' + Math.round(outcome.timeoutMs / 1000)
        + ' 秒。子代理结算待核实，本次未写入。可检查「子代理等待上限（秒）」(subagentTimeoutSeconds) 或缩短回看天数。')
    }
    if (outcome.kind !== 'ok') {
      const messages = {
        empty: '子代理完成但没有正文。调大超时无效，可检查所选模型。', blocked: '子代理未获准启动。',
        failed: '宿主报告子代理执行失败。', uncertain: '缺少可信的子代理完成回执。',
      }
      return result(outcome, 'memory_consolidate: ' + messages[outcome.kind] + ' 本次未写入。')
    }
    const text = outcome.text
    const { projectPts, userPts, reason } = useConsolidationSources
      ? parseProductionConsolidationResultPre(text)
      : this.parseLegacyConsolidationPre(text)
    if (reason === 'none-marker') return result({ kind: incompleteSources ? 'partial' : 'noop' }, useConsolidationSources
      ? 'memory_consolidate: AI 判断近期工作材料没有值得长期记录的新内容。'
      : 'memory_consolidate: AI 判断最近日志没有值得长期记录的内容。')
    if (reason === 'unknown-status') return result({ kind: 'uncertain' }, 'memory_consolidate: AI 返回未知状态，未写入任何内容。')
    const today = this.memToday()
    const written = []
    const skipped = []
    // ★批次 G（#167·P0）：与 consolidateTurn **同一语义的第二处直写点**，必须一次改全 ——
    //   否则「[USER] 不直写全局」只在自动沉淀那条路成立，做梦式固化这条路照样穿透。
    //   此处同样先过确定性过滤，再落**待确认区**，人工确认后才可晋升到用户级 MEMORY.md。
    //   ⚠️ 必须**先算后清**：若写成「先 length=0 再 filterPointsPre(projectPts)」，过滤函数读到的是空数组。
```

</details>

**依据 4 · 作者声明**：[CHANGELOG.md:14-25](https://github.com/Aik358/dsh-auto-memory/blob/8c00f4bc80659bb997ee438147deb1b62bc02e99/CHANGELOG.md#L14-L25)

作者说明归并、诊断、Python 测试和仍待验证范围。

<details>
<summary>查看原文（12行）</summary>

```text
### Implemented and tested in isolation

- Background consolidation keeps the original activation through a slow response. Cross-process job claims are serialized, completed output is attributed to its original turn, and an uncertain result still prevents duplicate dispatch (#585, #559).
- Preserve manual team pauses during recovery. Continuation reserves the source session before preparing materials, returns the recorded successor on replay, and uses the source session to scope confirmation and cancellation (#555, #571, #566).
- Water-level displays use the active route evidence and the measured session values. Pressure detection, background outcome reporting, and damaged or ambiguous old-session lookups retain their safeguards (#588).
- Settings and diagnostics count admitted rule text. Rows identify user and project sources. Recall supplements eligible coverage gaps with bounded work and preserves a disabled search status (#583, #576, #460, #476).
- Python setup verifies the selected ONNX Runtime distribution and provider before switching the active environment. A failed or canceled install preserves the previous environment (#563).
- The earlier fixes for provider selection and disabled-tier snapshot retention are included (#558, #587). The recall diagnostic preserves the observation identifier (#574).

### Remaining environment verification

- The CUDA success path, supplier-specific overflow replies, and permission inheritance and registration across two real Desktop hosts remain to be verified in those environments. The patch retains existing rule classification and search visibility policies.
```

</details>

#### 缺口

- 未验证两进程使用同一 facts 文件以及后台结果丢失
  **影响**：不能宣称所有写入竞争或维护路径都已安全通过
  **进一步探讨**：先用可丢弃事实库比较两次确认、推断拒绝和归并超时后的本地数据

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样在不带真实私有材料时检验采用价值和退出？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断、新假设与验证

#### 完整回答

先在新工作区写三条虚构规则，分别使用普通段、需排除段和显式事实，固定可读的旧会话与当前用户请求。检查完整帧、工具续接帧、被拒绝的覆盖和值的来源，再与纯 Markdown 手工提示比较人工反复填写、误注入和维护成本。安装与模型调用均须单独满足宿主及配置；语义索引另有可选 Python 环境和资源负担。观察中出现未知文本、旧材料误回放、调试记录范围不明或显式事实改变时，停用记忆注入及自动写入，保留并复查本地材料，回到手工 Markdown。待验证的设计是将拒绝理由与模型实际输入所对应的短内容指纹并行展示，只有当误判与处理时间都改善才建议引入。

#### 证据与依据

**依据 1 · 源码核查**：[lib/injection/request-scope.js:44-65](https://github.com/Aik358/dsh-auto-memory/blob/8c00f4bc80659bb997ee438147deb1b62bc02e99/lib/injection/request-scope.js#L44-L65)

可用保留帧与模型请求范围做对照。

<details>
<summary>查看原文（22行）</summary>

```text
// The first assembly only proposes a request. Returning the last retained text avoids both
// spending a grant and introducing a main-section change just to open an otherwise empty step.
export function retainedSection(events, name) {
  if (!Array.isArray(events)) return '';
  let replaced;
  for (let i = events.length - 1; i >= 0; i--) {
    const e = events[i];
    if (!e) continue;
    if (e.type === 'compaction/summary') return '';
    if (e.surfaceOp?.op === 'replace' && Array.isArray(e.sourceEventSeqs)) {
      replaced ??= new Set();
      for (const seq of e.sourceEventSeqs) replaced.add(seq);
    }
    const src = e.type === 'user/message' && e.data?.source;
    if (src?.kind === 'runtime-context' && src.form === 'snapshot') {
      if (replaced?.has(e.seq)) return '';
      const text = Array.isArray(src.sections) && src.sections.find(s => s?.name === name)?.text;
      return typeof text === 'string' ? text : '';
    }
  }
  return '';
}
```

</details>

**依据 2 · 源码核查**：[lib/injection-policy.js:1-28](https://github.com/Aik358/dsh-auto-memory/blob/8c00f4bc80659bb997ee438147deb1b62bc02e99/lib/injection-policy.js#L1-L28)

停用前需理解源文件与自动呈现分离。

<details>
<summary>查看原文（28行）</summary>

```text
// Automatic injection policy only. Source files, anchors, digests and explicit
// user-authorized full-file reads remain intact.
export function sensitiveSections(text) {
  const lines = String(text || '').split('\n')
  const blocked = []
  const ranges = []
  let skip = false, byte = 0
  for (const line of lines) {
    // A supported UTF-8 BOM belongs to the source bytes, not the first heading.
    // Ignore it only for recognition; keep lines and byte coordinates intact.
    const heading = blocked.length === 0 ? line.replace(/^\uFEFF/, '') : line
    if (/^## /.test(heading)) skip = /敏感|凭据|令牌|口令|token|密钥|secret|password|credential|pat\b|api\s*key/i.test(heading)
    blocked.push(skip)
    const end = byte + Buffer.byteLength(line + '\n', 'utf8')
    if (skip) ranges.push({ start: byte, end })
    byte = end
  }
  return { lines, blocked, ranges }
}

export function stripSensitiveSections(text, { preserveLines = false } = {}) {
  const { lines, blocked } = sensitiveSections(text)
  const safe = lines.map((line, i) => blocked[i] ? '' : line).join('\n')
  return preserveLines ? safe : safe.replace(/\n{3,}/g, '\n\n').trim()
}

export function sensitiveRecord(policy, start, end) {
  return policy.ranges.some(r => start < r.end && end > r.start)
```

</details>

**依据 3 · 源码核查**：[lib/fact-store.js:744-752](https://github.com/Aik358/dsh-auto-memory/blob/8c00f4bc80659bb997ee438147deb1b62bc02e99/lib/fact-store.js#L744-L752)

显式来源保护提供可复核结果。

```text
    // #550：判断依据是已保存的来源。旧快照也可能用 sourceClass/origin 记录用户来源。
    const hasUserFact = active.some((f) =>
      f.sourceKind === 'explicit' || f.sourceClass === 'user-memory' || f.origin === 'user')
    if (hasUserFact && c.sourceKind !== 'explicit') {
      if (replacing) return { ok: false, outcome: 'supersede-blocked', reason: 'explicit-fact-protected' }
      // 同值不需要更改用户事实（包括有效期、来源等元数据）。
      stats.upserts++
      stats.inferenceBlocked++
      return { ok: true, outcome: 'inference-blocked', existing: cloneFact(existing) }
```

**依据 4 · 作者声明**：[CHANGELOG.md:19-25](https://github.com/Aik358/dsh-auto-memory/blob/8c00f4bc80659bb997ee438147deb1b62bc02e99/CHANGELOG.md#L19-L25)

作者说明运行时环境切换与能力验证边界。

```text
- Settings and diagnostics count admitted rule text. Rows identify user and project sources. Recall supplements eligible coverage gaps with bounded work and preserves a disabled search status (#583, #576, #460, #476).
- Python setup verifies the selected ONNX Runtime distribution and provider before switching the active environment. A failed or canceled install preserves the previous environment (#563).
- The earlier fixes for provider selection and disabled-tier snapshot retention are included (#558, #587). The recall diagnostic preserves the observation identifier (#574).

### Remaining environment verification

- The CUDA success path, supplier-specific overflow replies, and permission inheritance and registration across two real Desktop hosts remain to be verified in those environments. The patch retains existing rule classification and search visibility policies.
```

#### 缺口

- 没有代用户运行隔离样本或比较真实采用情况
  **影响**：支持观察及分开核对，不支持给出稳定收益
  **进一步探讨**：在已有权限范围内先测合成条目，再按用户实际数据约束决定

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
