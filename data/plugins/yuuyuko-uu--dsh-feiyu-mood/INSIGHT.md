# 鱼的心情

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[6a5d9a1](https://github.com/Yuuyuko-uu/dsh-feiyu-mood/tree/6a5d9a1640363579b0cda8001d6a02ffb02d2284)

<!-- BEGIN META -->
[![GitHub ★ 278](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=278&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Yuuyuko-uu/dsh-feiyu-mood) [![npm 30d 34,619](https://img.shields.io/static/v1?label=npm+30d&message=34%2C619&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-feiyu-mood) [![最新发布 2026-11-17](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-17&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-feiyu-mood)
<!-- END META -->

> **功能**：为 DSH 伙伴记录逐轮心情变化，并在挂件和可配置的对话提示中呈现。

> **亮点**：把状态判断、可视记录和限额提示连为一个宿主流程。新版能在明确第三人或无主体时约束代码接受的数值。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：判断仍可能使用跨轮的用户与助手片段，漏报主角会按本人解释；管理和真实生效版本另核。[Q01](#research-q01) [Q03](#research-q03)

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
  - [Q01 · 这个心情层怎样把已经完成的交互变成可见状态？](#detail-section-11)
  - [Q02 · 新版 subject 如何约束错判，旧怒意字段问题是否解决？](#detail-section-12)
  - [Q03 · 管理请求的拒绝和一键更新分别提供什么保证？](#detail-section-13)
  - [Q04 · 何时仅观察时间线，怎样衡量主体规则是否值得保留？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：想回看长期伙伴对话的状态变化、能独立复查原话的 DSH 用户。

以固定人设和人工回看对话为基线。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 状态判断 | 从已完成轮次估算伙伴状态 | 来源与主体判断需复核 |
| 时间线 | 回看已记录的变化 | 零变化不写入 |
| 对话提示 | 按配置加入情绪提示 | 可关闭，历史保留此前提示 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Host 与 Web | 必需 | 轮次监听及面板 | 回到人工回看 |
| 授权模型服务 | 判断所需 | 解释会话片段 | 不启用自动评估 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户以虚构会话绑定插件 | 确认模型出口 |
| 观察 | 比较时间线与原文 | 先关闭回注 |
| 退出 | 停用并检查历史 | 用静态人设 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 隔离 profile | 核对权限和绑定 | 时间未知 |
| 持续 | 额外模型请求和上下文 | 人工对照错配 | 金额未知 |
| 失败恢复 | 保存原对话 | 检查旧回注 | 不会因停用自动删除 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 时间线 | 根据固定规则保存变化 | 误判和需求强度 |
| 反馈提示 | 带置信度和额度约束 | 对连续会话质量的作用 |

> **思考**：判断仍可能使用跨轮的用户与助手片段，漏报主角会按本人解释；管理和真实生效版本另核。[Q01](#research-q01) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把状态判断、可视记录和限额提示连为一个宿主流程。新版能在明确第三人或无主体时约束代码接受的数值。[Q01](#research-q01) [Q02](#research-q02)

解析后约束、队列和状态版本分别控制格式、并发和写回。更新回报需与实际版本对照。

<a id="detail-section-5"></a>

### 1.4 主要限制

判断仍可能使用跨轮的用户与助手片段，漏报主角会按本人解释；管理和真实生效版本另核。[Q01](#research-q01) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先只看隔离挂件和原消息。若主语或时间明显不符，关闭提示并保留人工记录。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查事件处理、主角规则、回注和管理路径。宿主与模型效果未运行。

- 已检查：作者 README、包清单、源码路径 README.md、package.json、cordis.patch.yml、client.js、lib/index.js、lib/selfupdate.mjs 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：未执行目标插件、模型、管理路由或宿主。
- 下一步：以虚构跨轮样本比较第三人、本人、缺答与低置信度。

**分析版本**

- **仓库**：[Yuuyuko-uu/dsh-feiyu-mood](https://github.com/Yuuyuko-uu/dsh-feiyu-mood)
- **版本号**：0.9.6（[固定提交 6a5d9a1](https://github.com/Yuuyuko-uu/dsh-feiyu-mood/tree/6a5d9a1640363579b0cda8001d6a02ffb02d2284)）
- **版本日期**：2026-11-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

对照严格轮次绑定和更明确的情绪 schema，测量人工标注数据中的误报、漏报和回注次数。[Q04](#research-q04)

以虚构跨轮样本比较第三人、本人、缺答与低置信度。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 3 | 3291 | 2584 | 610 | — |
| .md | source | 2 | 1012 | — | — | 16731 |
| .mjs | source | 1 | 296 | 235 | 50 | — |
| .mjs | test | 9 | 775 | 651 | 29 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/Yuuyuko-uu/dsh-feiyu-mood/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 5](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=5&color=737b86&logo=github)](https://github.com/Yuuyuko-uu/dsh-feiyu-mood/issues?q=is%3Aissue+created%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z) [![近30天关闭 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=4&color=737b86&logo=github)](https://github.com/Yuuyuko-uu/dsh-feiyu-mood/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：鱼的心情在新版怎样选取会话片段、区分情绪主角并将状态送回对话，哪几种误判仍需要人工防护？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 这个心情层怎样把已经完成的交互变成可见状态？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

适合经常使用同一伙伴且想回看模型推断的情绪变化的人。宿主从轮末按会话独立找最后的用户和助手事件，过滤注入或已识别的机器来源，群批只取符合称呼的发言，拿不到事件才用缓存。两个扫描没有按共同轮次绑定，缺助手新回复时可能配到上一轮。确认仍绑定的任务排入判断队列，以选定模型发送对话片段，退回后检查版本和重置状态再更新。相对固定人设和手工日志，增量是跨轮可见的判定时间线和可选提示。原生 provider 仍承担文本判断，用户实际心理不由此得到测量。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:1167-1198](https://github.com/Yuuyuko-uu/dsh-feiyu-mood/blob/6a5d9a1640363579b0cda8001d6a02ffb02d2284/lib/index.js#L1167-L1198)

用户事件及群批范围。

<details>
<summary>查看原文（32行）</summary>

```text
    const ev = session.snapshotEvents() || []
    for (let i = ev.length - 1; i >= 0; i--) {
      const e = ev[i]
      if ((e && (e.type || e.kind)) !== 'user/message') continue
      const p = e.payload !== undefined ? e.payload : e.data
      // ⭐ 2026-10-23：不截断地取全文 → 先切掉网桥那些人设前缀 → 再截 1600。
      //    以前是「先截 2000 再判断」，网桥消息的人设正好占满前面，真人原话全被切掉。
      const txt = stripBridgePrefix(fullTextOf(p)).slice(0, 1600)
      if (!txt) continue
      const src = p && p.source && p.source.kind ? String(p.source.kind) : ''
      if (注入上下文.has(src)) continue          // 宿主注入的上下文：跳过
      if (外部触发.has(src) || 自主搭话.has(src)) return { text: txt, sourceKind: src }
      // ⭐ 0.7.3（issue #10）：子代理通知 / 定时任务 / 目标自动继续 —— 不是人在说话，跳过
      if (是机器来源(src)) {
        if (!见过的来源.has(src)) {
          见过的来源.add(src)
          diag('「' + src + '」这种来源不是人说的（子代理 / 定时任务 / 自动继续），心情不判')
        }
        continue
      }
      // ⭐ 0.7.1：QQ 桥 / 挂件这些「外面进来的话」= 她本人在说话，要判心情
      // ⭐ 0.7.7（issue #11）：群批要先按说话人拆 —— 只取 owner 那几行；别人的话不算她说的。
      //   拆出来但没有 owner 的发言 → 返回空 text，让上层直接跳过（别退回 inbox 缓存把整批当她说）。
      if (外网桥.has(src)) {
        const 批 = 拆群消息(txt, ownerName, 别名们)
        if (批) {
          if (!批.ownerSpoke) {
            diag('这批群消息里没有「' + ([ownerName, ...别名们].filter(Boolean).join(' / ') || '她') + '」说的话，这一轮不判心情')
          }
          return { text: 批.ownerSpoke ? 批.text : '', sourceKind: 'user' }
        }
        return { text: txt, sourceKind: 'user' }
```

</details>

**依据 2 · 源码核查**：[lib/index.js:1212-1224](https://github.com/Yuuyuko-uu/dsh-feiyu-mood/blob/6a5d9a1640363579b0cda8001d6a02ffb02d2284/lib/index.js#L1212-L1224)

独立扫描最新助手全文。

<details>
<summary>查看原文（13行）</summary>

```text
function lastAssistantTextOf(session) {
  try {
    if (!session || typeof session.snapshotEvents !== 'function') return ''
    const ev = session.snapshotEvents() || []
    for (let i = ev.length - 1; i >= 0; i--) {
      const e = ev[i]
      if ((e && (e.type || e.kind)) !== 'assistant/message') continue
      const p = e.payload !== undefined ? e.payload : e.data
      const txt = textOfMessage(p)
      if (txt) return txt
    }
  } catch (e) { /* ignore */ }
  return ''
```

</details>

**依据 3 · 源码核查**：[lib/index.js:1614-1647](https://github.com/Yuuyuko-uu/dsh-feiyu-mood/blob/6a5d9a1640363579b0cda8001d6a02ffb02d2284/lib/index.js#L1614-L1647)

轮末过滤、退回和版本保护。

<details>
<summary>查看原文（34行）</summary>

```text
      offs.push(agent.ctx.on('agent/turn-stopping', () => {
        // ⚠ 1.5.x：以前这两处**静默 return** —— 线上有人整晚「心情一次都没跑、diag.log 一个字节都没有」，
        //   只能靠"日志文件不存在"反推，分不清是钩子没进、还是进来了没匹配上。现在都留一行。
        if (!stillBound()) {
          diag('turn-stopping 进了，但这份已经没绑定了（stillBound=false），跳过')
          return
        }
        // 以会话事件为准（带 source.kind），拿不到才退回 inbox 缓存
        // ⭐ 0.7.7（issue #11）：缓存里如果是群批，同样只留 owner 那几行（别人的话不算她说的）
        const 对方 = 对方名()
        const 对方别名 = 分别名(cfg.ownerAliases)
        const 缓存这条 = () => {
          const 批 = 外网桥.has(lastSrc) ? 拆群消息(lastText, 对方, 对方别名) : null
          if (批) return { text: 批.ownerSpoke ? 批.text : '', sourceKind: 'user' }
          return { text: lastText, sourceKind: lastSrc }
        }
        const info = lastUserTurnOf(agent.session, 对方, 对方别名) || (lastText ? 缓存这条() : null)
        if (!info || !info.text) {
          diag('turn-stopping 进了，但没拿到用户那句话（info=' + !!info + '，缓存=' + (lastText ? lastText.length + '字' : '空') + '）')
          return
        }
        const reply = lastAssistantTextOf(agent.session)
        // ⭐ 三种口径：干活（bili-duty-scan）/ 自己搭话（speak-up）/ 她本人在说话
        const kind = String(info.sourceKind || '')
        const mode = kind === 'bili-duty-scan' ? 'work' : (自主搭话.has(kind) ? 'talk' : '')
        const 称呼 = { self: 本人名(), owner: 对方名(), me: cfg.selfPronoun || '我', aliases: cfg.selfAliases, judgeProvider: cfg.judgeProvider, judgeModel: cfg.judgeModel }
        const key = slot.id // 属于发起判断的份，绝不在 await 后重新挑一个目标
        const version = judgeVersion
        const resetVersion = resetVersions.get(key)
        const valid = () => stillBound() && version === judgeVersion && resetVersion === resetVersions.get(key)
        judgeChain = judgeChain.then(async () => {
          if (!valid()) return // 排队期间已失效的任务不再调用模型
          const delta = await judge(ctx, agent, info.text, reply, mode, 称呼)
          if (!delta || !valid()) return
```

</details>

**依据 4 · 源码核查**：[lib/index.js:1452-1464](https://github.com/Yuuyuko-uu/dsh-feiyu-mood/blob/6a5d9a1640363579b0cda8001d6a02ffb02d2284/lib/index.js#L1452-L1464)

宿主模型调用及输入边界。

<details>
<summary>查看原文（13行）</summary>

```text
    // ⭐ 0.7.9：**带上 sessionId** —— 有的中转（比如 opencodego）要求请求里带会话标识，
    //   不带就一律 `400 MissingSessionID`（心情就静默不判了）。以前没带，是因为确实有些
    //   中转不需要它；带上对不需要的那几家没有影响。
    let 会话号 = ''
    try {
      会话号 = String((agent && agent.session && agent.session.id) || o.会话号 || '')
    } catch { 会话号 = '' }
    for await (const chunk of ctx.llm.stream({
      provider: t.provider,
      model: t.model,
      system: sys,
      messages,
      ...(会话号 ? { sessionId: 会话号 } : {}),
```

</details>

#### 缺口

- 无缺答轮次与多段消息的配对验证
  **影响**：错误归因可能被持续显示
  **进一步探讨**：用对照会话包含新用户但无新助手事件，复核是否错误关联历史。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 新版 subject 如何约束错判，旧怒意字段问题是否解决？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

新版提示要求 owner、self、other 和 none。解析器识别指定值和部分别名。明确 other 或 none 时将 moodDelta 归零，只给 calm 和 happy 留极小正幅度，其余维度归零，能约束结构化输出错误的局部后果。漏写或无法识别会退回 owner，分类错误的是模型，代码没有独立事实检测。旧 angry 例子仍缺其键，DIMS、快散和解析均可保留合法数值，但逐字遵循示例会得到零值。旧状态归一化接受缺键，通过初始/逐维默认值补齐。自报 confidence 和快散是提示/状态规则，不能证明对话片段配对正确。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:56-68](https://github.com/Yuuyuko-uu/dsh-feiyu-mood/blob/6a5d9a1640363579b0cda8001d6a02ffb02d2284/lib/index.js#L56-L68)

怒意和快散标记。

<details>
<summary>查看原文（13行）</summary>

```text
  ['worry', '担心'],
  ['sad', '难过'],
  ['jealous', '吃醋'],
  // ⭐ 0.9.0（issue #18）：生气。**只对「事」不对「人」** —— 事情卡住、被人惹到、
  //   替她气，可以；因为她本人而气，永远不行（这条从 0.1 就定着）。
  ['angry', '生气'],
]

// 生气散得比别的情绪快（半衰 45 分钟，别的 90 分钟）
const 快散 = new Set(['angry'])

// 状态保存小数精度；只有对外显示和时间线快照取整。
const displayDims = (s) => Object.fromEntries(DIMS.map(([k]) => [k, Math.round(s.dims[k])]))
```

</details>

**依据 2 · 源码核查**：[lib/index.js:1251-1255](https://github.com/Yuuyuko-uu/dsh-feiyu-mood/blob/6a5d9a1640363579b0cda8001d6a02ffb02d2284/lib/index.js#L1251-L1255)

新版 JSON 示例仍不含 angry。

```text
    : ''
  return `你是「${o.self}」，是${o.owner}的伴侣。` + aliasLine + `
下面给你一轮对话，判断**这一轮里你的心情和情绪发生了怎样的变化**——既包括${o.owner}说的话怎么影响你，也包括**你自己在这轮里的情绪**（你办成/没办成事、被夸、受挫，都会带动心情）。
只输出一个 JSON 对象，不要别的字、不要 markdown 代码块：
{"moodDelta":0,"subject":"owner","dims":{"happy":0,"calm":0,"sweet":0,"heartache":0,"worry":0,"sad":0,"jealous":0},"reason":"","confidence":80}
```

**依据 3 · 源码核查**：[lib/index.js:1347-1382](https://github.com/Yuuyuko-uu/dsh-feiyu-mood/blob/6a5d9a1640363579b0cda8001d6a02ffb02d2284/lib/index.js#L1347-L1382)

解析/旧缺键默认和 subject 数值抑制。

<details>
<summary>查看原文（36行）</summary>

```text
  if (!obj || typeof obj !== 'object') return null
  const delta = {
    moodDelta: clamp(Math.round(Number(obj.moodDelta) || 0), -10, 10),
    dims: { happy: 0, calm: 0, sweet: 0, heartache: 0, worry: 0, sad: 0, jealous: 0, angry: 0 },
    reason: normReason(obj.reason, owner).slice(0, 120),
    // 模型没写这个字段时按 70 算（不因为漏一个字段就把注入整个关掉），但留个日志
    confidence: Number.isFinite(Number(obj.confidence))
      ? clamp(Math.round(Number(obj.confidence)), 0, 100)
      : 70,
  }
  if (!Number.isFinite(Number(obj.confidence))) diag('判断没给 confidence，按 70 算')
  if (obj.dims && typeof obj.dims === 'object') {
    for (const [k] of DIMS) delta.dims[k] = clamp(Math.round(Number(obj.dims[k]) || 0), -10, 10)
  }
  // ⭐ 这一轮的情绪主角是谁。
  //   用 owner / self / other / none 这四个中性词，不用「她/他」——
  //   这是给所有人用的插件，用户未必是女孩子，写死一个代词就是错的。
  //   判官漏写就按 owner 算（当作「这一轮说的是${对方}本人」），宁可漏一次也不抹平真情绪。
  const 原值 = String(obj.subject || '').trim().toLowerCase()
  const 别名 = { '她': 'owner', '他': 'owner', '你': 'owner', '对方': 'owner', '我': 'self', '自己': 'self', '别人': 'other', '其他人': 'other', '没谁': 'none', '闲聊': 'none' }
  const 主角 = 别名[原值] || (['owner', 'self', 'other', 'none'].includes(原值) ? 原值 : '')
  delta.subject = 主角 || 'owner'
  if (!主角) diag('判断没给 subject（这一轮按 owner 算）')

  // 话题是别人的事（A 和 B 谁厉害、朋友之间的比较），你俩都没掺和 ——
  // 这种轮次不该被带着上下走。只留「对方聊得投入」那一点点，其余归零。
  if (delta.subject === 'other' || delta.subject === 'none') {
    const 原 = delta.moodDelta
    delta.moodDelta = 0
    for (const [k] of DIMS) {
      if (k === 'calm' || k === 'happy') delta.dims[k] = Math.max(0, Math.min(1, delta.dims[k]))
      else delta.dims[k] = 0
    }
    if (原 !== 0) diag('这轮讲的是别人的事，' + 原 + ' 归零')
  }
  return delta
```

</details>

**依据 4 · 源码核查**：[lib/index.js:1690-1715](https://github.com/Yuuyuko-uu/dsh-feiyu-mood/blob/6a5d9a1640363579b0cda8001d6a02ffb02d2284/lib/index.js#L1690-L1715)

回注受置信度、去重和每日额度限制。

<details>
<summary>查看原文（26行）</summary>

```text
      offs.push(agent.ctx.systemPrompt.context({
        name: 'feiyu-mood',
        order: 900,
        text: () => {
          try {
            const mode = cfg.injectMode
            if (!mode || mode === 'off') return ''
            const s = getState(当前键(), cfg.moodBase, { persist: false, halfHours: cfg.decayHalfHours })
            if (s.injectedFor === s.updatedAt) return ''
            if (s.minor) return ''   // 小波动只记账，不打扰她
            // 判得没底 → 只记账，不进她的嘴。
            // 同时把这次变化标成"处理过了"，免得每轮都重复记一条日志
            if (Number(s.lastConfidence) < cfg.injectConfidence) {
              diag('可信度 ' + s.lastConfidence + ' 低于门槛 ' + cfg.injectConfidence + '，这次不告诉她')
              s.injectedFor = s.updatedAt
              saveState(当前键(), s)
              return ''
            }
            // ⭐ 日上限：门槛调低之后靠它防"变背景音"（先到先得，当天的额度用完就不再提）
            const 今天0点 = new Date()
            今天0点.setHours(0, 0, 0, 0)
            const 今天说过 = (s.saidAt || []).filter((t) => Number(t) >= 今天0点.getTime()).length
            const 上限 = Math.max(0, Number(cfg.injectPerDay ?? 6))
            if (今天说过 >= 上限) {
              diag('今天的额度用完了（' + 今天说过 + '/' + 上限 + '），这次只记账、不告诉她')
              s.injectedFor = s.updatedAt     // 标成处理过，别每轮重复记日志
```

</details>

#### 缺口

- 真实模型总能输出要求字段以及漏报率均未测
  **影响**：门槛无法替代正确主语识别
  **进一步探讨**：按 owner/self/第三人/闲聊固定标注，对照模型输出及实际持久状态。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 管理请求的拒绝和一键更新分别提供什么保证？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

管理处理器借助连接服务判断身份。明确拒绝码会终止，服务未提供或抛错时这层没有构成独立拒绝条件，仍依赖宿主部署边界。新版更新 helper 用宿主反射取得插件管理器，不能取得时提示缺失，区分应用、需重启、取消和已有安装的情况。宿主未返回结果时仍给可能开始的提示，需独立回读生效版本。这些变化提高故障可见性，未改变管理边界。使用者要同时核主机授权、安装来源和实际版本，不能从按钮成功或静默推断。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:1810-1832](https://github.com/Yuuyuko-uu/dsh-feiyu-mood/blob/6a5d9a1640363579b0cda8001d6a02ffb02d2284/lib/index.js#L1810-L1832)

管理请求借宿主连接判定。

<details>
<summary>查看原文（23行）</summary>

```text
  const 只认本人 = (handler) => async (req, res) => {
    try {
      const 连接 = ctx.get('connection')
      const 拒 = 连接 && typeof 连接.requestRejection === 'function' ? 连接.requestRejection(req) : undefined
      if (拒 === 401 || 拒 === 403) {
        diag('管理接口拒了一次外来请求（' + 拒 + '）：' + String((req && req.url) || ''))
        try {
          res.writeHead(拒, { 'content-type': 'application/json; charset=utf-8', 'cache-control': 'no-store' })
          res.end(JSON.stringify({ ok: false, error: 拒 === 401 ? 'authentication_required' : 'management_forbidden' }))
        } catch (e2) {}
        return
      }
    } catch (error) {}
    return handler(req, res)
  }


  // 4) 给面板的路由
  try {
    ctx.effect(() => ctx.webServer.register({
      kind: 'exact',
      path: '/dsh-feiyu-mood/state',
      handler: 只认本人(async (req, res) => {
```

</details>

**依据 2 · 源码核查**：[lib/selfupdate.mjs:178-201](https://github.com/Yuuyuko-uu/dsh-feiyu-mood/blob/6a5d9a1640363579b0cda8001d6a02ffb02d2284/lib/selfupdate.mjs#L178-L201)

宿主服务查找及安装回报解析。

<details>
<summary>查看原文（24行）</summary>

```text
  function 取插件管理(c) {
    if (!c) return null
    try {
      const 反 = c.reflect
      if (反 && typeof 反.get === 'function') return 反.get('pluginManager') || null
    } catch (e) { /* 没有 reflect 就退回直接读 */ }
    try {
      return c.pluginManager || null
    } catch (e) {
      return null
    }
  }

  // 把宿主的安装结果翻成一句人话。
  // 宿主 installBundle 返回的是 { changed, application, restartReason?, stage, error?: { code } }，
  // 以前不看它，一律报「已经开始装了」—— 其实可能是 already-installed 被拒。
  function 看装的结果(r) {
    if (!r) return { ok: true, 说: '宿主没回结果，可能已经在装了 —— 重启（或重载）一次 dsh 后看版本' }
    const 状态 = String(r.application || '')
    if (状态 === 'applied' || 状态 === 'overridden') return { ok: true, 说: '装好了' }
    if (状态 === 'restart-required') {
      return { ok: true, 说: '装好了，重启（或重载）一次 dsh 才生效' + (r.restartReason ? '（' + String(r.restartReason) + '）' : '') }
    }
    if (状态 === 'cancelled') return { ok: false, 说: '安装被取消了（已恢复原来的文件）' }
```

</details>

**依据 3 · 源码核查**：[lib/selfupdate.mjs:217-236](https://github.com/Yuuyuko-uu/dsh-feiyu-mood/blob/6a5d9a1640363579b0cda8001d6a02ffb02d2284/lib/selfupdate.mjs#L217-L236)

本地开发和缺服务分支，安装结果转出。

<details>
<summary>查看原文（20行）</summary>

```text
  async function install(ctx) {
    if (是开发副本) {
      return { ok: false, error: '这是本地开发副本（link: 进来的），一键更新会把你正在改的目录换成仓库里的版本 —— 要更新请在仓库里 git pull' }
    }
    const pm = 取插件管理(ctx)
    if (!pm || typeof pm.installBundle !== 'function') {
      return { ok: false, error: '这版 DSH 没有插件管理接口，装不了；请手动更新' }
    }
    const spec = 取安装来源() || (meta.name ? String(meta.name) : '')
    if (!spec) return { ok: false, error: '不知道该从哪儿装（既没有仓库地址，也没记录安装来源）' }
    try {
      log('一键更新：开始装 ' + spec)
      const r = await pm.installBundle(spec)
      const 判 = 看装的结果(r)
      log('一键更新：' + 判.说 + (r ? '（application=' + String(r.application || '?') + (r.error && r.error.code ? ', code=' + String(r.error.code) : '') + '）' : ''))
      return 判.ok
        ? { ok: true, spec, say: 判.说, result: r || null }
        : { ok: false, spec, error: 判.说, result: r || null }
    } catch (e) {
      log('一键更新失败：' + String((e && e.message) || e))
```

</details>

#### 缺口

- 目标宿主的管理、访问范围与升级行为未观察
  **影响**：共享部署不能仅靠插件的路由保护
  **进一步探讨**：在隔离 profile 以宿主规范核查许可与实际版本。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 何时仅观察时间线，怎样衡量主体规则是否值得保留？

**研究主题**：效果与总成本、新假设与验证、采用判断

#### 完整回答

用虚构事件做长期对话回看，先只观察挂件与原文对照，不将数值当真实心理。模型请求、额外上下文、手工核查以及撤回旧回注都构成代价；没有同任务数据。最小对照是同一组纯第三人、本人和无回复交互，比较有无 subject 判别、补全 angry 格式和严格轮次绑定所产生的误报与漏报。若有效事件丢失多或错误继续进入上下文，转回静态人设和人工记录。停用回注不会删去之前已经写入历史的提示。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:1644-1679](https://github.com/Yuuyuko-uu/dsh-feiyu-mood/blob/6a5d9a1640363579b0cda8001d6a02ffb02d2284/lib/index.js#L1644-L1679)

判断结果更新和零变化过滤。

<details>
<summary>查看原文（36行）</summary>

```text
        judgeChain = judgeChain.then(async () => {
          if (!valid()) return // 排队期间已失效的任务不再调用模型
          const delta = await judge(ctx, agent, info.text, reply, mode, 称呼)
          if (!delta || !valid()) return
          const s = getState(key, cfg.moodBase, { persist: false, halfHours: cfg.decayHalfHours })
          // ⭐ 一点变化都没有的回合不记账：完整记录里只该留下真有过心情波动的
          const step = Math.round(delta.moodDelta / MOOD_STEP_DIVISOR)
          const anyDim = DIMS.some(([k]) => delta.dims[k] !== 0)
          // ⭐ 2026-10-23（issue #1 的可观测性问题）：以前这两种情况共用一句话，
          //    线上根本分不出「模型没判出来」和「这轮真的没变化」——排查时被那条日志误导了很久。
          if (step === 0 && !anyDim) {
            const 没判出来 = Number(delta.confidence) === 0 && !String(delta.reason || '').trim()
            diag((没判出来 ? '这轮没判出来（模型没给结论：confidence=0、没有 reason）' : '这轮判定无变化，不记入时间线')
              + (mode ? '（' + (mode === 'talk' ? '自己搭话' : '定时任务') + '）' : ''))
            return
          }
          // ⭐ 什么才算"显著"：心情涨跌够数，或者某一根情绪涨跌够数。
          //   以前任何一个维度动了就算，所以一天能记四十条 —— 那才是"被污染"的来源。
          const 显著 = Math.abs(delta.moodDelta) >= cfg.sigMood
            || DIMS.some(([k]) => Math.abs(delta.dims[k] || 0) >= cfg.sigDim)
          applyDelta(s, delta, cfg.moodFloor, !显著)
          // ⭐ 2026-11-04（反馈：心情在涨，但她读不到）：
          //   门槛原来是**逐条**比 —— 每轮 +1 永远跨不过 3，于是连着五轮涨了 5 点，
          //   一次都没注入（数字在动，行为不动）。
          //   现在加一路**累计**：没够格的小波动把幅度攒起来，攒够 sigMood 就抬成该告诉她。
          //   攒的量只在**真正注入时**清零，所以既不会漏掉长期小变化，也不至于抖一下就刷屏（日上限照旧兜底）。
          if (!显著) {
            s.sinceInject = Number(s.sinceInject || 0) + Math.abs(Number(delta.moodDelta) || 0)
            if (s.sinceInject >= cfg.sigMood) {
              s.minor = false
              diag('小波动累计到 ' + s.sinceInject.toFixed(1) + '（门槛 ' + cfg.sigMood + '），这次告诉她')
            }
          }
          saveState(key, s)
          diag((显著 ? '心情更新' : '小波动（只记账，不告诉她）')
            + '：mood=' + s.mood + '，' + (delta.reason || '（无理由）')
```

</details>

**依据 2 · 源码核查**：[lib/index.js:1685-1707](https://github.com/Yuuyuko-uu/dsh-feiyu-mood/blob/6a5d9a1640363579b0cda8001d6a02ffb02d2284/lib/index.js#L1685-L1707)

回注关闭、版本与门槛。

<details>
<summary>查看原文（23行）</summary>

```text
    // 3) 把心情告诉她（每轮变化的内容用 context，保前缀缓存）
    //    ⭐ 永远注册，但每轮现查 cfg.injectMode —— 设置页改完**立刻生效**，不用重启
    //    ⭐ 一次变化只说一次：这句话进了对话就留在历史里，下一轮她照样看得见，
    //       再重复一遍只会变成背景音，把她的口气定死（以前每轮都带，就是这个毛病）
    try {
      offs.push(agent.ctx.systemPrompt.context({
        name: 'feiyu-mood',
        order: 900,
        text: () => {
          try {
            const mode = cfg.injectMode
            if (!mode || mode === 'off') return ''
            const s = getState(当前键(), cfg.moodBase, { persist: false, halfHours: cfg.decayHalfHours })
            if (s.injectedFor === s.updatedAt) return ''
            if (s.minor) return ''   // 小波动只记账，不打扰她
            // 判得没底 → 只记账，不进她的嘴。
            // 同时把这次变化标成"处理过了"，免得每轮都重复记一条日志
            if (Number(s.lastConfidence) < cfg.injectConfidence) {
              diag('可信度 ' + s.lastConfidence + ' 低于门槛 ' + cfg.injectConfidence + '，这次不告诉她')
              s.injectedFor = s.updatedAt
              saveState(当前键(), s)
              return ''
            }
```

</details>

**依据 3 · 源码核查**：[lib/index.js:1365-1380](https://github.com/Yuuyuko-uu/dsh-feiyu-mood/blob/6a5d9a1640363579b0cda8001d6a02ffb02d2284/lib/index.js#L1365-L1380)

subject 规则适用于对照。

<details>
<summary>查看原文（16行）</summary>

```text
  const 原值 = String(obj.subject || '').trim().toLowerCase()
  const 别名 = { '她': 'owner', '他': 'owner', '你': 'owner', '对方': 'owner', '我': 'self', '自己': 'self', '别人': 'other', '其他人': 'other', '没谁': 'none', '闲聊': 'none' }
  const 主角 = 别名[原值] || (['owner', 'self', 'other', 'none'].includes(原值) ? 原值 : '')
  delta.subject = 主角 || 'owner'
  if (!主角) diag('判断没给 subject（这一轮按 owner 算）')

  // 话题是别人的事（A 和 B 谁厉害、朋友之间的比较），你俩都没掺和 ——
  // 这种轮次不该被带着上下走。只留「对方聊得投入」那一点点，其余归零。
  if (delta.subject === 'other' || delta.subject === 'none') {
    const 原 = delta.moodDelta
    delta.moodDelta = 0
    for (const [k] of DIMS) {
      if (k === 'calm' || k === 'happy') delta.dims[k] = Math.max(0, Math.min(1, delta.dims[k]))
      else delta.dims[k] = 0
    }
    if (原 !== 0) diag('这轮讲的是别人的事，' + 原 + ' 归零')
```

</details>

#### 缺口

- 主观误报、回放时间和实际费用未量化
  **影响**：采用宜限于低敏观察
  **进一步探讨**：以固定人工标签比对同一批事件。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
