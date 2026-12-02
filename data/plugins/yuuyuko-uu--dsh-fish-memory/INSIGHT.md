# DSH Fish Memory

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[4ec4855](https://github.com/Yuuyuko-uu/dsh-fish-memory/tree/4ec4855d8733f34f1847356bdb225bc26ceaca0a)

<!-- BEGIN META -->
[![GitHub ★ 559](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=559&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Yuuyuko-uu/dsh-fish-memory) [![npm 30d 50,098](https://img.shields.io/static/v1?label=npm+30d&message=50%2C098&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-fish-memory) [![最新发布 2026-11-25](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-25&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-fish-memory)
<!-- END META -->

> **功能**：为 DeepSeek Harness 会话保存和召回长期记忆，在设置页管理记忆、检索策略和诊断记录。

> **亮点**：把工具写入、中文相关性检索、轮次防重和可查装配状态串入同一会话。新的字频兜底减少常见字组合被当成稀有词的情形，见 [Q01](#research-q01)、[Q02](#research-q02)。

> **主要限制**：扩词会将记录正文交给宿主所选模型。删除和编辑仍需查回写及沿用的上一段上下文，见 [Q02](#research-q02)、[Q03](#research-q03)。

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
  - [Q01 · 会话如何提供可记忆输入，新的人称与来源过滤改变什么？](#detail-section-11)
  - [Q02 · 中文短问与重复出现在同一会话时如何筛选？](#detail-section-12)
  - [Q03 · 下载到本地的记忆，删除后有哪些不同留存层？](#detail-section-13)
  - [Q04 · 是否可在无 Web 宿主运行，管理拒绝由谁决定？](#detail-section-14)
  - [Q05 · 如何验证少注入是否改善同一会话的效果和成本？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：适用于反复确认称呼、约定和偏好的单人长会话，维护者需要查看实际装配及本地记录。

手工维护一份偏好清单时需要用户明确给出材料，能更容易控制每次传入哪些内容，也要多做重复检查。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 记忆工具 | 写入、强化重复的记忆 | 依赖宿主工具和会话服务 |
| 会话上下文 | 选择相关记忆供模型使用 | 无命中默认可能沿用旧块 |
| Web 管理 | 调参、检查诊断和整理记录 | 依赖 Web 服务与管理准入 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 宿主提示、会话、定时、工具和模型服务 | 是 | 注册记忆与后台处理 | 主逻辑不能挂载 |
| Web server、slots、宿主管理连接服务 | 设置功能需要 | 管理路由、界面和拒绝判据 | 会话可单独运行，管理不能完整使用 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 在测试会话打开插件并添加非敏感记录 | 能核对写入条目和称呼 |
| 使用 | 用短问、专名和无关问题触发检索 | 分别查看候选、实际装配及答案 |
| 退出 | 停用并核对主库、备份与宿主历史 | 仍出现旧块时停止处理敏感材料 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 本地磁盘和宿主服务 | 调整会话与来源设置 | 金额和耗时无实测 |
| 持续使用 | 提示、诊断写入和可能的后台扩词调用 | 处理误召回及记录校正 | 模型调用总量和成本未测 |
| 失败恢复 | 备份存储，可能需迁移测试会话 | 清理、复核上下文和旧存量记录 | 删除不同层的耗时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 记忆条目复用 | 有按会话落盘及筛选 | 实际模型利用率 |
| 短问与新词 | 有字频、补片与轮次限制 | 同任务检索准确率 |
| 宿主上下文稳定 | 无候选可能沿用相同文本 | 资源成本下降幅度及陈旧信息影响 |

> **思考**：扩词会将记录正文交给宿主所选模型。删除和编辑仍需查回写及沿用的上一段上下文，见 [Q02](#research-q02)、[Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把工具写入、中文相关性检索、轮次防重和可查装配状态串入同一会话。新的字频兜底减少常见字组合被当成稀有词的情形，见 [Q01](#research-q01)、[Q02](#research-q02)。

将选中、装配和后续消费分别追踪，便于确认问题发生在检索还是宿主利用；旧 context 的保留与候选防重仍需联合核查。

<a id="detail-section-5"></a>

### 1.4 主要限制

扩词会将记录正文交给宿主所选模型。删除和编辑仍需查回写及沿用的上一段上下文，见 [Q02](#research-q02)、[Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

在可抛弃单人会话试非敏感记忆，先核实际共库范围和供应方。要求记忆正文不出本机时关闭自动扩词，再验证宿主模型本身的数据边界。删改后仍进入答案时停止试用，见 [Q03](#research-q03)、[Q05](#research-q05)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持会话写入、检索、设置与本地诊断；真实宿主的资源和正确率收益未知。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、lib/client.js、lib/index.js、lib/selfupdate.mjs、lib/准入.mjs、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：当前研究覆盖根组件源代码、管理服务接线与固定版本；未测宿主、检索或持久化负载。
- 下一步：用固定会话、模型和无敏感文本的对照组核对候选、最终上下文、答案及实际模型用量。

**分析版本**

- **仓库**：[Yuuyuko-uu/dsh-fish-memory](https://github.com/Yuuyuko-uu/dsh-fish-memory)
- **版本号**：1.6.7（[固定提交 4ec4855](https://github.com/Yuuyuko-uu/dsh-fish-memory/tree/4ec4855d8733f34f1847356bdb225bc26ceaca0a)）
- **版本日期**：2026-11-25（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

在沿用旧块之前加入同一会话的有限保留期与已删除对象检查。若实际误沿用不下降或快照成本显著上升，应收回这一策略，见 [Q03](#research-q03)、[Q05](#research-q05)。

用固定会话、模型和无敏感文本的对照组核对候选、最终上下文、答案及实际模型用量。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 2 | 1823 | — | — | 27107 |
| .mjs | source | 5 | 581 | 447 | 112 | — |
| .js | source | 3 | 12683 | 9710 | 2696 | — |
| .mjs | test | 21 | 2567 | 2155 | 170 | — |
| .md | test | 1 | 25 | — | — | 240 |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/Yuuyuko-uu/dsh-fish-memory/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 14](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=14&color=737b86&logo=github)](https://github.com/Yuuyuko-uu/dsh-fish-memory/issues?q=is%3Aissue+created%3A2026-11-02T02%3A09%3A25.610Z..2026-12-02T02%3A09%3A25.610Z) [![近30天关闭 13](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=13&color=737b86&logo=github)](https://github.com/Yuuyuko-uu/dsh-fish-memory/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T02%3A09%3A25.610Z..2026-12-02T02%3A09%3A25.610Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：怎样在长会话自动复用有效记忆，并发现已删或无关历史仍持留的时机？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 会话如何提供可记忆输入，新的人称与来源过滤改变什么？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

在需要跨多轮复用称呼、约定或偏好的会话中，插件用宿主的提示区提示模型主动调用 remember，再把检索到的内容加进宿主 context。重复记录经过归一文本比较，可强化同一条活跃度而保留一个对象。新版对已知机器事件和 plugin 来源加筛，未识别来源交给后续文本筛选；用户称呼按配置转成第三人称，减少与模型称呼混淆。固定来源只证明新写入的归一方式，存量文字仍可能含指代歧义。相比人工每轮重贴偏好，价值是复用入库操作和按会话装配，同时需要复核写入和指代。

库名由配置模式决定，工作区模式让同工作区会话共用一份库，无法解析时退回会话名。模型工具在获得会话 ID、插件记忆开关允许并满足写入约束时直接持久化，插件没有额外的逐条用户确认步骤；实际宿主工具审批策略另计。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:986-1028](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/4ec4855d8733f34f1847356bdb225bc26ceaca0a/lib/index.js#L986-L1028)

新写入的人称转换和名字讨论豁免。

<details>
<summary>查看原文（43行）</summary>

```text
//   所以写库时统一换成一个人称。
//
// ⭐ 1.7.x（2026-11-25 用户反馈）：**不能换成「你」**。
//   注入块的开头是「【你记得的事】」，那里的「你」指的是**模型自己**。
//   于是记忆里的「由你自己维护」（本意「由用户自己维护」）会被读成
//   「由我自己维护」，主语直接反了 —— 用户说这已经让他工作流走过火。
//   换成第三人称（ta / 他 / 她，取用户自己的设置）：
//     · 仍然是「统一一个人称」，换昵称不用回头改旧记忆
//     · 但第三人称明确指向用户，不会再和「你记得的事」撞语义
//   存量记忆里的「你」无法自动分辨（分不清是替换来的还是原文引用），
//   所以这一版只保证**新写的**不再产生歧义。
function normalizeOwner(text, sid) {
  const 叫法 = ownerNameOf(sid)
  return normalizePersonAs(text, 叫法, userPronoun())
}

function normalizePerson(text, name) {
  return normalizePersonAs(text, name, selfPronoun())
}

// 同一套「认边界」的替换：换成「我」（她自己）还是「你」（用户），由调用方定
function normalizePersonAs(text, name, 换成) {
  const t = String(text || '')
  if (!name || name.length < 2 || NOT_A_NAME.has(name)) return t
  if (!t.includes(name)) return t
  let out = ''
  let i = 0
  for (;;) {
    const j = t.indexOf(name, i)
    if (j < 0) {
      out += t.slice(i)
      break
    }
    const before = t.slice(Math.max(0, j - 6), j)
    // ⚠ 这里原来只取 4 个字符，而「gunsteel 这个名字是…」里 after 是
    //   " 这个名" —— 扣掉空格只剩「这个名」，`^这个名字` 永远匹配不上，
    //   于是「在说名字」被判成「在指人」，名字被换成代词（2026-11-25 发现）。
    //   放宽到 8 个字符，「这个名字」「的名字」「这个称呼」都装得下。
    const after = t.slice(j + name.length, j + name.length + 8)
    const 在说名字 =
      NAME_IS_MENTIONED.test(before.trimEnd()) ||
      NAME_IS_DEFINED.test(after.trimStart()) ||
      NAME_IN_QUOTES_BEFORE.test(before) ||
```

</details>

**依据 2 · 源码核查**：[lib/index.js:2406-2420](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/4ec4855d8733f34f1847356bdb225bc26ceaca0a/lib/index.js#L2406-L2420)

依据事件种类过滤，未知来源继续处理。

<details>
<summary>查看原文（15行）</summary>

```text
function 来源种类(e) {  try {
    const 源 = e && e.data && e.data.source
    return (源 && typeof 源.kind === 'string' && 源.kind) || ''
  } catch (error) {
    return ''
  }
}

// 认不出来源的老会话 / 第三方渠道：**不拦**（交给文本净化兜底），免得把真话也丢了
function 不是人说的话(e) {
  const 种 = 来源种类(e)
  if (!种) return false
  if (机器来源.has(种)) return true
  // `plugin:xxx` 那种是插件自报家门塞进来的（如 plugin:chat-import / plugin:meow-memory）
  return 种.startsWith('plugin:')
```

</details>

**依据 3 · 源码核查**：[lib/index.js:4042-4073](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/4ec4855d8733f34f1847356bdb225bc26ceaca0a/lib/index.js#L4042-L4073)

去重、强化并落盘。

<details>
<summary>查看原文（32行）</summary>

```text
      // 去重：内容太像的不重复记 —— 但**强化**它（照 AAAAGENT）
      // 「她又提到这件事了」说明这件事还在她心里，该记得更牢一点 ✓
      // （注意：只有她真的又提一次才强化；光是召回想起来**不**强化 ——
      //   「仅浏览、搜索不会把记忆越看越重要」✓）
      const norm = (s) => String(s || '').replace(/[\s，。、！？,.!?]/g, '')
      const nt = norm(text)
      for (const m of data.memories) {
        const a = norm(m.text)
        if (a && (a === nt || (a.length > 8 && nt.length > 8 && (a.includes(nt) || nt.includes(a))))) {
          const I0 = typeof m.importance === 'number' ? m.importance : 0
          const H0 = policy.baseHalfLifeDays * (1 + 2 * I0)
          const 旧锚 = m.activationAnchor ? Date.parse(m.activationAnchor) : m.at ? Date.parse(m.at) : now
          const 旧A0 = typeof m.activation0 === 'number' && isFinite(m.activation0) ? Math.max(0, Math.min(1, m.activation0)) : 1
          // ⚠ 这里必须和 evaluate 用**同一套规则**，否则「涨」的起点不对：
          //   没时间戳又还没锚的，起点是那个常数（她设 0.5 就从 0.5 往上涨）；
          //   以前只特判了 stable_profile，对它们算出 旧A=1 → 新A 还是 1 → 记了个寂寞 ✗
          const 没时间又没锚 = !m.at && !m.activationAnchor
          const 旧A = m.category === 'stable_profile'
            ? 1
            : 没时间又没锚
              ? clampNum(typeof policy.unknownActivation === 'number' ? policy.unknownActivation : 1, 0, 1)
              : 旧A0 * Math.pow(2, -Math.max(0, (now - 旧锚) / DAY) / H0)
          const 新A = 旧A + 0.2 * (1 - 旧A) // ⭐ A' = A + 0.2(1-A)
          m.activation0 = Math.max(0, Math.min(1, 新A))
          m.activationAnchor = new Date(now).toISOString()
          m.reinforcedAt = new Date(now).toISOString()
          m.lastReinforcedDay = dayKey(now)
          m.reinforceCount = (typeof m.reinforceCount === 'number' ? m.reinforceCount : 0) + 1
          saveStore(sid, data)
          冲注入缓存(sid)   // 刚写过 → 下次装配重算，别让新内容等下一轮
          diag('remember：这条记过了，强化一下 → 活跃度 ' + 旧A.toFixed(2) + ' → ' + m.activation0.toFixed(2))
          return { ok: true, message: '这条记过了，已经把它记得更牢一点（第 ' + m.reinforceCount + ' 次）。' }
```

</details>

**依据 4 · 源码核查**：[lib/index.js:4675-4687](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/4ec4855d8733f34f1847356bdb225bc26ceaca0a/lib/index.js#L4675-L4687)

给模型的 remember 触发指引。

<details>
<summary>查看原文（13行）</summary>

```text
        text: () => {
          const p = ownerNameOf(sid) || pronounOf(sid)
          const self = selfNameOf(sid)
          return (
            '【记忆】这一轮如果有值得长期记住的事（' + p + '重要的话、约定、' + p + '的喜好、' + p + '的状态），' +
            '直接调用 remember 工具记下来 —— **不用等' + p + '提醒**。' +
            '日常琐事（吃了什么、今天天气）不用记。' +
            '**人称**：你自己是「' + selfPronounOf(sid) + '」，用户是「' + p + '」，别人和别的 AI 直接写名字' +
            (self ? '（你写成「' + self + '」也会自动换成「我」）' : '') +
            '；也不要写「今天/昨天」，时间交给系统。'
          )
        },
      })
```

</details>

**依据 5 · 源码核查**：[lib/index.js:313-319](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/4ec4855d8733f34f1847356bdb225bc26ceaca0a/lib/index.js#L313-L319)

存储位置按模式及库名决定，并非固定每会话独立。

```text
function storePath(sid) {
  // ⭐ 1.4.5：工作区模式下，同一工作区的所有会话指向**同一个库文件**。
  //   放在最底层改（而不是改每个调用点）—— 少一处漏改就少一个「这个库怎么没带上记忆」。
  //   模式从配置里读一次（用户可能在设置页切）；读不到 / 算不出工作区都退回按会话，
  //   绝不因为工作区算不出来就把记忆弄丢。
  const 用名 = String(库名(sid, { 模式: 读模式() }) || sid)
  return join(STORE_DIR, 用名.replace(/[^a-zA-Z0-9_-]/g, '_') + '.json')
```

**依据 6 · 源码核查**：[lib/index.js:4014-4023](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/4ec4855d8733f34f1847356bdb225bc26ceaca0a/lib/index.js#L4014-L4023)

工具从实际执行上下文取得会话，检查记忆开关。

<details>
<summary>查看原文（10行）</summary>

```text
    async execute(args, exec) {
      const sid = sessionIdFromExec(exec)
      if (!sid) {
        diag('remember：拿不到会话 id（exec 的字段：' + (exec ? Object.keys(exec).join(',') : 'null') + '）')
        return { ok: false, message: '没记住（拿不到会话）' }
      }
      // 这个会话没开记忆 → 不记（关掉就是真的不想用）✓
      if (!isEnabled(sid)) {
        diag('remember：' + sid + ' 没开记忆，跳过')
        return { ok: false, message: '这个会话的记忆是关着的，先到设置里打开' }
```

</details>

**依据 7 · 源码核查**：[lib/index.js:4152-4168](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/4ec4855d8733f34f1847356bdb225bc26ceaca0a/lib/index.js#L4152-L4168)

新记录入库后收敛事实键、保存并安排扩词，没有插件自有逐条确认。

<details>
<summary>查看原文（17行）</summary>

```text
      // ⭐⭐ 同一个键只留最新那条 —— 新条**已经进库了**再收敛，
      //   这样「最新」的比较里包含它自己，一定留的是它 ✓
      //   （顺序很要紧：先 push 再收敛，反过来会把新条自己也算成旧的 ✗）
      if (键) {
        try {
          for (const id of 按键收敛(data, 新id)) if (作废的.indexOf(id) < 0) 作废的.push(id)
        } catch (error) {}
      }
      saveStore(sid, data)
      冲注入缓存(sid)   // 刚记了一条 → 下次装配重算，别让「刚记住的事」等到下一轮
      diag('remember：' + sid + ' 记了「' + text.slice(0, 40) + '」' + (键 ? '（事实键 ' + 键 + '）' : '') + '（今天第 ' + (todayCount + 1) + ' 条）')
      // ⭐ 自动补「检索词」：以前得她去设置页点「开始扩词」，现在记完就顺手补上
      //    ⚠️ 不 await（模型调用要几秒，不能卡住记账）；但**必须 .catch** ——
      //      裸的 rejected promise 会被 Node 当致命错误，整个宿主退出（今天早上刚踩过）
      try {
        后台排队(sid, () => 自动扩词(ctx, sid, 2))
      } catch (error) {}
```

</details>

#### 缺口

- 第三方渠道来源标记和模型遵循程度未知
  **影响**：不能把来源集合当覆盖所有渠道
  **进一步探讨**：用合成用户及后台事件核对进库条目、原始文本和归一差异

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 中文短问与重复出现在同一会话时如何筛选？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

对不在通用词表的多字查询，现取各字稀有度的最大值，常见字组成的新组合不会仅因词表缺失就拿满。专名补片路径允许无法正常分词的连续汉字参与候选。默认关闭短句拼接上文，15 轮内选中过的条目在分配候选名额前被抑制。但默认没有新命中会沿用上一次非空文本，候选名单为空并不等于给宿主的上下文为空。日志行能显示装配目标，仍需核对实际 context 对相关性的影响。

上轮长期事实的排除状态已经改变。事实先过原问题词面门，常态至少两条实词重合且一条罕见，另有罕见且库 df 为 0 的单词例外。通过打分、重复和去重之后，事件先按档位拿实际名额，事实仅补总上限的剩余，可配 factCap 为 0，最终还受统一字数预算。长期事实类别本身不会被全盘排除，也不构成无条件常驻。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:165-178](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/4ec4855d8733f34f1847356bdb225bc26ceaca0a/lib/index.js#L165-L178)

重复窗口、短句回退及无命中沿用的默认值。

<details>
<summary>查看原文（14行）</summary>

```text
  // ⭐ 1.6.3：同一条记忆，这么多轮之内不再重复注入。0 = 关掉。
  repeatWindow: 15,
  // ⭐ 1.6.5：短句补上文。默认 0（关）。
  //   以前写死：这一轮的话不到 6 个字，就把前几句拼上来一起检索。
  //   拼起来之后线索会被稀释，容易撞出跟当下毫无关系的旧事。
  //   关掉之后：短句就按原话检索，搜不到就不注入。
  补上文: 0,
  // ⭐ 1.6.6：这一轮没命中记忆时，沿用上一次注入出去的那段文字（默认 1 = 开）。
  //   原因见注入那段 text() 里的注释：记忆这一段一变，宿主整块 runtime-context
  //   就判定为变了，跟着追加一份新快照。沿用之后没命中的那些轮次文字逐字不变，
  //   宿主不再追加。关掉（0）就恢复成「没命中就吐空」。
  没命中沿用上一条: 1,
  // ⭐ 1.6.3：长期事实（stable_profile）每轮最多给几条。0 = 一条都不给。
  //   默认 1，能自己调。
```

</details>

**依据 2 · 源码核查**：[lib/index.js:2617-2629](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/4ec4855d8733f34f1847356bdb225bc26ceaca0a/lib/index.js#L2617-L2629)

未登录词的字频兜底。

<details>
<summary>查看原文（13行）</summary>

```text
export function 通用稀有(k) {
  const m = 装词频()
  if (!m.size) return 1
  const v = m.get(k)
  if (v !== undefined) return v / 99
  const 字们 = [...String(k || '')]
  if (字们.length <= 1) return 1
  let mx = 0
  for (const ch of 字们) {
    const cv = m.get(ch)
    mx = Math.max(mx, cv === undefined ? 1 : cv / 99)
  }
  return mx
```

</details>

**依据 3 · 源码核查**：[lib/index.js:2789-2819](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/4ec4855d8733f34f1847356bdb225bc26ceaca0a/lib/index.js#L2789-L2819)

为分到单字的专名补连续汉字词元。

<details>
<summary>查看原文（31行）</summary>

```text
/**
 * ⭐ 1.6.3（issue #40 补的那层）：**词表里没有的专有名词**要能当线索。
 *
 *   词表切不出来的词会被切成单字，而「单字一律不当线索」把它们全丢掉 ——
 *   于是「糯鲸」（人名）这种在检索里**等于不存在**：C 恒等于 0。
 *
 *   这里补一步：原文里 2~4 个**连续的、每个字都只切出单字**的汉字串，
 *   整串也当成一个线索加进去。真词早被词表切走了，剩下的连续单字基本就是
 *   人名、地名、自造词这类。加进去之后两边（问句 / 记忆）都按同一个词比，
 *   稀有度照旧按库里 df 算，不会因为「是整串」就虚高。
 */
function 补专名(集, s) {
  try {
    const 文 = normalize(String(s || ''))
    const 是单 = (ch) => 集.has(ch) && String(ch).length === 1
    // 只补 2~4 字的窗口：每个字都只切出单字（说明词表里没有这个词）
    for (let 起 = 0; 起 < 文.length; 起++) {
      for (let 长 = 2; 长 <= 4 && 起 + 长 <= 文.length; 长++) {
        const 串 = 文.slice(起, 起 + 长)
        if (集.has(串)) continue
        let 全单 = true
        for (const ch of 串) {
          if (!是单(ch)) { 全单 = false; break }
        }
        if (全单) 集.add(串)
      }
    }
  } catch (error) {}
  return 集
}

```

</details>

**依据 4 · 源码核查**：[lib/index.js:3729-3748](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/4ec4855d8733f34f1847356bdb225bc26ceaca0a/lib/index.js#L3729-L3748)

防重在名额分配前执行。

<details>
<summary>查看原文（20行）</summary>

```text
  // ⭐⭐ 1.6.3：刚给过的，N 轮之内不再重复注入（道理见上面「最近注入」那段）。
  //   ⚠ 放在**分名额之前** —— 被挡掉的位置让给别的记忆，而不是留个空位。
  //   ⚠ 只在「有轮次」时才生效：没数到轮（插件刚挂上、还没收到她的消息）就照老样子。
  const 窗口 = Math.max(0, Number.isFinite(policy.repeatWindow) ? policy.repeatWindow : 15)
  const 本次轮 = Number(opts && opts.轮) || 0
  if (窗口 > 0 && 本次轮 > 0) {
    const s = 最近注入.get(String(sid || ''))
    if (s && s.见.size) {
      const 留 = []
      for (const row of picked) {
        const 上次 = s.见.get(String(row.m.id))
        if (上次 !== undefined && 本次轮 - 上次 < 窗口) {
          row.omission = 'repeat' // 设置页上写「刚给过」
          continue
        }
        留.push(row)
      }
      picked = 留
    }
  }
```

</details>

**依据 5 · 源码核查**：[lib/index.js:4845-4856](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/4ec4855d8733f34f1847356bdb225bc26ceaca0a/lib/index.js#L4845-L4856)

空选择时可返回上一份已渲染文本。

<details>
<summary>查看原文（12行）</summary>

```text
          if (!selected.length && Number(policy.没命中沿用上一条) !== 0) {
            const 上次 = 上次注入文本.get(sid)
            if (上次) {
              try { diag('注入 0 条：沿用上一次那条（和上一轮逐字相同，宿主不会追加新快照）') } catch (error) {}
              注入缓存.键 = 缓存键
              注入缓存.时 = now
              注入缓存.文 = 上次
              return 上次
            }
          }
          const 注入文本 = render(selected, now, selfNameOf(sid))
          if (注入文本) 上次注入文本.set(sid, 注入文本)
```

</details>

**依据 6 · 源码核查**：[lib/index.js:3668-3692](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/4ec4855d8733f34f1847356bdb225bc26ceaca0a/lib/index.js#L3668-L3692)

长期事实要匹配实词及罕见信号，专名有明确例外。

<details>
<summary>查看原文（25行）</summary>

```text
  const 原词实 = 原词.filter((k) => String(k).length > 1)
  const 原罕见 = 原词实.filter((k) => {
    const d = df.get(k) || 0
    return d <= 稀有门 && 算线索(k)
  })
  const 事实门过 = (row) => {
    const m = row && row.m
    if (!m || m.category !== 'stable_profile') return true
    const 集 = 记忆词集(m)
    const 撞 = 原词实.filter((k) => 集.has(k))
    const 罕见撞 = 原罕见.filter((k) => 集.has(k))
    row.事实门 = { 撞, 罕见撞 }
    // ⚠ 两个条件都要：
    //   ① 至少撞上 2 个不同的实词 —— 挡住「只有一个词撞上」的单点巧合。
    //      真机上就是这么漏的：「宝宝你好厉害」切出来是 宝宝/你好/厉害，
    //      「你好」正好撞在一条讲性格的长记忆里「我更想你好」那句上，
    //      一个词就把整条长记忆拽进来了。
    //   ② 其中至少 1 个是罕见的（库里少见、也不是通用中文）——
    //      挡住「宝宝 / 厉害」这种满库都有的常见词。
    //   ⭐ 例外：**只撞上一个、但稀有表压根不认识那个词（df = 0）也放行** ——
    //     这是专有名词的签名。「糯鲸」在库里只出现在那一条上，稀有表从不数它，
    //     若按「必须两个词」判，1.6.2 刚救回来的专名召回又没了（自检逮到两次）。
    //     「你好」这种不是专名：库里数得到（df = 2），所以照挡。
    const 单点专名 = 撞.length === 1 && (df.get(撞[0]) || 0) === 0
    return 罕见撞.length >= 1 && (撞.length >= 2 || 单点专名)
```

</details>

**依据 7 · 源码核查**：[lib/index.js:3811-3847](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/4ec4855d8733f34f1847356bdb225bc26ceaca0a/lib/index.js#L3811-L3847)

实际去重后的事件先取，事实补空位并受字数限制。

<details>
<summary>查看原文（37行）</summary>

```text
  // ⚠ 1.6.1（issue #38）：以前这里还有一道 `.filter(row => row.m?.category !== 'stable_profile')`
  //   —— 那是给「长期事实」那个格子留的，格子删了这道过滤没跟着删。
  //   结果：重要度 1（要记一辈子）的那些**恰好**被写成 stable_profile，
  //   于是「最该被想起来的」反而一条都召不回来。现在不再按 category 剔。
  // ⭐ 1.6.3（2026-11-17）：**长期事实单独管，名额从原名额里扣。**
  //   条数做成设置（`factCap`，默认 1 条，0 = 一条都不给），她能自己调。
  //   规则：
  //     · 事件一条都没命中 → 事实可以占位（这是 #38 要的效果：该想起来的时候要想起来）
  //     · 事件已经占满本趟名额 → 事实不进（它不额外多给位子）
  //     · 还有空位 → 事实补上去，排在事件后面
  //   「真的对上了」那道门在上面 `事实门过`，这里只数名额。
  const 全部行 = 去重后.map((x) => x.row)
  const 事实们 = 全部行.filter((r) => r.m && r.m.category === 'stable_profile')
  const 事件们 = 全部行.filter((r) => !(r.m && r.m.category === 'stable_profile'))
  const 最高事件分 = 事件们.length && 事件们[0].s ? 事件们[0].s.C : 0
  const 事件本趟上限 = 事件们.length ? 分档.find(([线]) => 最高事件分 >= 线)[1] : 0
  const 事件名额 = Math.min(事件本趟上限, policy.maxItems)
  // ⚠ 看的是**实际能进几条事件**，不是「本趟上限」—— 上限 2、实际只命中 1 条时，
  //   那个空位该给事实，不然「位子明明空着却不给它」也说不过去。
  const 事件进 = Math.min(事件们.length, 事件名额)
  // ⭐ 1.6.3：长期事实每轮最多几条，做成设置（默认 1，能自己调）。
  const 事实上限 = Math.max(0, Number.isFinite(policy.factCap) ? policy.factCap : 1)
  let 事实名额 = 0
  if (事实们.length && 事实上限 > 0 && 事件进 < policy.maxItems) {
    事实名额 = Math.min(事实上限, policy.maxItems - 事件进)
  }
  const 条数内 = 事件们.slice(0, 事件名额).concat(事实名额 ? 事实们.slice(0, 事实名额) : [])
  for (const row of 事件们.slice(事件名额)) {
    if (!row.omission) row.omission = 'weak' // 设置页上会写「这趟给的条数到顶了」
  }
  for (const row of 事实们.slice(事实名额)) {
    if (!row.omission) row.omission = 'fact_cap' // 「长期事实这趟已经有一条了」
  }

  const { selected, 字数: 已用 } = 按字数收(条数内, policy)
  // ⭐ 1.6.3：记下「这一轮给了谁」—— 接下来 N 轮之内不再重复给（见「最近注入」那段）
  if (窗口 > 0 && 本次轮 > 0 && selected.length) 记给过(sid, 本次轮, selected)
```

</details>

#### 缺口

- 中英文混排、专名歧义和否定句的精确率未知
  **影响**：默认词频和窗口不能保证相关性
  **进一步探讨**：对同一批短问、专名、常见字组合比较预期条目、trace 与最终 context

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 下载到本地的记忆，删除后有哪些不同留存层？

**研究主题**：缺陷与关键质疑、工程质量与复用、效果与总成本

#### 完整回答

普通批量删除把记录移入 deleted 并将 trace 置无效。清空已删记录会先做副本，再以 raw 方式写入以免主库合并将删除对象带回。会话内检索缓存可在写入后重算，但另一个 Map 保存上一段非空 context，在仍有其他记忆、此轮无候选并启用沿用时可能继续返回已装配文字。备份和宿主此前已接收的内容也各有生命周期。要撤回敏感信息时，应分别核对主库、备份与宿主历史，并停用保留旧块的策略。

自动扩词从记入或未能选到合适事件时排入会话队列。任务取库内无 related 的记录文本送交宿主选出的模型，配置可关闭扩词；实际传输范围取决于模型供应方。响应回来才重新读库，彻底清理代际变化时丢弃，目标 ID 删除时跳过，这些回写守卫无法召回已提交的请求。同一 ID 编辑只改正文等字段并设旧 trace 无效，扩词回写仍按 ID 找记录，没有对比原文本或 editedAt，旧文本衍生的词仍可能覆盖当前值。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:6206-6229](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/4ec4855d8733f34f1847356bdb225bc26ceaca0a/lib/index.js#L6206-L6229)

清空前副本与软删除分别存在。

<details>
<summary>查看原文（24行）</summary>

```text
        } else if (action === 'purgeall') {
          const n = data.deleted.length
          // ⚠⚠ 2026-09-23：**真销毁** —— 动之前另存一份带时间戳的（见 销毁前另存 的说明）✓
          if (n > 0) {
            销毁前另存(sid)
            data.deleted = []
            saveStore(sid, data, { raw: true }) // 真销毁：不许合并把盘上的捡回来
          }
          diag('清空已删掉的：' + sid + '（' + n + ' 条）')
          out = { ok: true, message: n ? '清掉了 ' + n + ' 条（清空前的整份另存在「销毁前」里）' : '没有要清掉的' }
        } else if (action === 'batchdelete') {
          // ⭐⭐ 2026-09-22（她要的）：**批量删除**（界面上是二次确认的）
          //   跟单条删一样：**收进 deleted**（不是销毁），手滑找得回来 ✓
          const ids = Array.isArray(b.ids) ? b.ids.map(String).slice(0, 2000) : []
          const 要删 = new Set(ids)
          const 留着 = []
          let n = 0
          for (const m of data.memories) {
            if (要删.has(String(m.id))) {
              m.deletedAt = new Date().toISOString()
              m.批量删的 = true // 跟「合并掉的」一样，留个记号好认
              data.deleted.push(m)
              markTraceStatus(data, m.id, 'invalidated')
              n++
```

</details>

**依据 2 · 源码核查**：[lib/index.js:4770-4783](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/4ec4855d8733f34f1847356bdb225bc26ceaca0a/lib/index.js#L4770-L4783)

重算本次候选与读取更新后主库。

<details>
<summary>查看原文（14行）</summary>

```text
          const 缓存键 = sid + '|' + query + '|' + String(lastText || '').slice(0, 80)
          // ⭐ 1.6.2：这一轮里刚写过记忆（remember / 手动加 / 删）→ 这次强制重算
          if (注入该冲.has(String(sid))) {
            注入该冲.delete(String(sid))
            注入缓存.键 = ''
          }
          if (缓存键 === 注入缓存.键 && now - 注入缓存.时 < 10 * 60 * 1000) {
            return 注入缓存.文
          }
          const data = loadStore(sid)
          策略快照.set(String(sid), (data && data.policy) || {})
          if (!data.memories.length) return ''
          补历史尺(sid, agent.session) // ⭐ 第一次用到时把她的会话历史补成尺子（只做一次）✓
          const { selected, scored, gate } = recall(data, query, now, sid, { 原句: lastText, 轮: 本次轮 })
```

</details>

**依据 3 · 源码核查**：[lib/index.js:4845-4856](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/4ec4855d8733f34f1847356bdb225bc26ceaca0a/lib/index.js#L4845-L4856)

另一个 Map 在本次未选候选时可提供旧文本。

<details>
<summary>查看原文（12行）</summary>

```text
          if (!selected.length && Number(policy.没命中沿用上一条) !== 0) {
            const 上次 = 上次注入文本.get(sid)
            if (上次) {
              try { diag('注入 0 条：沿用上一次那条（和上一轮逐字相同，宿主不会追加新快照）') } catch (error) {}
              注入缓存.键 = 缓存键
              注入缓存.时 = now
              注入缓存.文 = 上次
              return 上次
            }
          }
          const 注入文本 = render(selected, now, selfNameOf(sid))
          if (注入文本) 上次注入文本.set(sid, 注入文本)
```

</details>

**依据 4 · 源码核查**：[lib/index.js:1802-1817](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/4ec4855d8733f34f1847356bdb225bc26ceaca0a/lib/index.js#L1802-L1817)

后台任务选择无检索词的文本并提交给模型。

<details>
<summary>查看原文（16行）</summary>

```text
async function 自动扩词(ctx, sid, 上限 = 2) {
  try {
    if (!sid) return 0
    const data = loadStore(sid)
    if (!data || !Array.isArray(data.memories)) return 0
    if (data.policy && data.policy.autoExpand === false) return 0
    const 要扩 = data.memories.filter((m) => !Array.isArray(m.related) || !m.related.length).slice(0, Math.max(1, 上限))
    if (!要扩.length) return 0
    const agent = (ctx.agents && typeof ctx.agents.get === 'function' ? ctx.agents.get(sid) : null)
      || ((ctx.agents && typeof ctx.agents.list === 'function' ? ctx.agents.list() : []) || [])[0]
    if (!agent) { diag('自动扩词：' + sid + ' 这会儿没有活着的 agent，跳过'); return 0 }
    const 输入 = 要扩.map((m, k) => k + 1 + '|' + String(m.text || '')).join('\n')
    const t0 = Date.now()
    const r = await 问模型(ctx, agent, 换自称成(换称呼(扩词系统_v2, pronounOf(sid)), selfPronounOf(sid)), 输入, 6000)
    if (!r || !r.ok) { diag('自动扩词：模型没回（' + ((r && r.message) || '?') + '）'); return 0 }
    const 表 = 解析扩词(r.text, 要扩.length)
```

</details>

**依据 5 · 源码核查**：[lib/index.js:1822-1838](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/4ec4855d8733f34f1847356bdb225bc26ceaca0a/lib/index.js#L1822-L1838)

回写复核清理代际、目标 ID，不核原文或编辑时间。

<details>
<summary>查看原文（17行）</summary>

```text
    const 目标ids = 要扩.map((m) => String(m.id))
    const 新库 = loadStore(sid)
    if (purgeEpochOf(data) !== purgeEpochOf(新库)) {
      diag('自动扩词：记忆库已彻底清理，丢弃旧结果')
      return 0
    }
    let 改了 = 0
    for (const k of Object.keys(表)) {
      const id = 目标ids[Number(k)]
      if (!id || !Array.isArray(表[Number(k)])) continue
      const m = (新库.memories || []).find((x) => String(x.id) === id)
      if (!m) continue // 这中间它被删了 / 被合了 → 跳过，别硬写
      m.related = 表[Number(k)]
      m.relatedAt = new Date().toISOString()
      改了++
    }
    if (改了) saveStore(sid, 新库)
```

</details>

**依据 6 · 源码核查**：[lib/index.js:1521-1530](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/4ec4855d8733f34f1847356bdb225bc26ceaca0a/lib/index.js#L1521-L1530)

把记录文本包装为插件来源消息。

<details>
<summary>查看原文（10行）</summary>

```text
async function 问模型(ctx, agent, 系统, 用户, 最多, 指定) {
  const t = 指定 && 指定.provider && 指定.model ? 指定 : 取模型(ctx, agent)
  if (!t) return { ok: false, message: '拿不到这个会话在用的模型' }
  let messages
  try {
    messages = [
      createUserMessage({
        content: [{ type: 'text', text: 用户 }],
        source: { kind: 'plugin', plugin: 'dsh-fish-memory' },
      }),
```

</details>

**依据 7 · 源码核查**：[lib/index.js:1541-1551](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/4ec4855d8733f34f1847356bdb225bc26ceaca0a/lib/index.js#L1541-L1551)

调用宿主所选 provider 与 model 的流接口。

<details>
<summary>查看原文（11行）</summary>

```text
  try { 会话号 = sessionIdOf(agent && agent.session) } catch { 会话号 = '' }
  try {
    for await (const chunk of ctx.llm.stream({
      provider: t.provider,
      model: t.model,
      system: 系统,
      messages: messages,
      ...(会话号 ? { sessionId: 会话号 } : {}),
      maxTokens: 最多 || 600,
      temperature: 0.1,
    })) {
```

</details>

**依据 8 · 源码核查**：[lib/index.js:6295-6305](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/4ec4855d8733f34f1847356bdb225bc26ceaca0a/lib/index.js#L6295-L6305)

编辑同 ID 更新文本和 editedAt，失效 trace。

<details>
<summary>查看原文（11行）</summary>

```text
          const data = loadStore(sid)
          const m =
            (data.memories || []).find((x) => String(x.id) === id) ||
            (data.deleted || []).find((x) => String(x.id) === id)
          if (m) {
            const 旧 = String(m.text || '')
            // 跟 remember 一样的机械保证（「叫小明」那种说名字的不动）✓
            m.text = normalizePerson(新文本, selfNameOf(sid))
            m.editedAt = new Date().toISOString()
            m.source = '她改过的'
            if (String(旧) !== String(m.text)) markTraceStatus(data, id, 'invalidated') // 内容变了，以前那条就不算数了 ✓
```

</details>

#### 缺口

- 真实宿主与后台队列各自如何回收历史和进程数据尚未联测
  **影响**：无法把删除按钮视为彻底清除
  **进一步探讨**：用非敏感哨兵串分别观察事件、设置页、备份及宿主历史

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 是否可在无 Web 宿主运行，管理拒绝由谁决定？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

记忆主逻辑的硬依赖清单包括 systemPrompt、agents、timer、tools、sessions、sessionTitle 和 llm。Web 只用于管理设置与路由，有宿主 Web 服务时通过可选注入注册，并把同一个准入函数传给自更新。管理准入先消费宿主连接服务，再对请求来源施加本地边界；服务不可用时拒绝，更新检查路径也消费拒绝结果。部署可先封闭管理 Web 暴露，保留会话记忆能力；宿主是否满足这些服务契约仍要按目标版本确认。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:37-39](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/4ec4855d8733f34f1847356bdb225bc26ceaca0a/lib/index.js#L37-L39)

硬依赖清单有提示装配和模型，不含可选 Web。

```text
// webServer 不放进 inject：放进去就是硬依赖，没有网页服务的 profile（比如只跑 QQ 机器人的无界面部署）
// 整个插件会一直 pending、记忆完全不工作。设置页的路由在下面用 ctx.inject(['webServer']) 按需挂。
export const inject = ['systemPrompt', 'agents', 'timer', 'tools', 'sessions', 'sessionTitle', 'llm']
```

**依据 2 · 源码核查**：[lib/index.js:5213-5225](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/4ec4855d8733f34f1847356bdb225bc26ceaca0a/lib/index.js#L5213-L5225)

管理准入创建和按需注册路由。

<details>
<summary>查看原文（13行）</summary>

```text
    const 准入 = 建准入(ctx, diag)
    const 只认本人 = (handler) => 包准入(准入, handler, diag)

    // ⭐ 网页服务是可选的：有 webServer 才挂设置页（跟 DSH 自己的写法一样，ctx.inject 按服务在不在挂/卸）。
    //   没有网页服务时（无界面 profile）记忆照常记、照常想起来，只是没有设置页 —— 而不是整个插件起不来。
    //   宿主没有 ctx.inject（老宿主 / 测试替身）就照旧直接挂。
    const mroute = (path, handler) =>
      typeof ctx.inject === 'function'
        ? ctx.inject(['webServer'], (c) => 挂路由(c, path, handler))
        : 挂路由(ctx, path, handler)
    const 挂路由 = (ctx, path, handler) =>
      ctx.effect(() =>
        ctx.webServer.register({
```

</details>

**依据 3 · 源码核查**：[lib/index.js:5241-5257](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/4ec4855d8733f34f1847356bdb225bc26ceaca0a/lib/index.js#L5241-L5257)

自更新显式传递同一管理准入。

<details>
<summary>查看原文（17行）</summary>

```text
    // ⭐ 设置页那个「检查更新」：查这个插件自己的仓库（地址从 package.json 读）
    const 自查更新 = createSelfUpdate({
      packageRoot: join(dirname(fileURLToPath(import.meta.url)), '..'),
      diag,
    })
    // ⭐ 1.5.7（issue #35）：
    //   ① `/install`（一键更新）以前**根本没注册** —— 设置页那个按钮点了只会 404；
    //   ② 而 `selfupdate.register()` 里的两个路由又不带准入。
    //   现在统一走它，并且把准入一起传进去：两个路由都受管，按钮也真的能用。
    // ⭐ 1.5.8（issue #36）：这里以前把裸 ctx 递进去，selfupdate 内部直接用 ctx.webServer，
    //   没有 webServer 注入就抛「cannot get property "webServer" without inject」，
    //   两个路由都挂不上（设置页「检查更新 / 一键更新」点了没反应）。
    //   跟上面的 mroute() 一样，先用 ctx.inject(['webServer'], ...) 声明依赖。
    if (typeof ctx.inject === 'function') {
      ctx.inject(['webServer'], (c) => 自查更新.register(c, '/dsh-fish-memory', 准入))
    } else {
      自查更新.register(ctx, '/dsh-fish-memory', 准入)
```

</details>

**依据 4 · 源码核查**：[lib/准入.mjs:14-37](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/4ec4855d8733f34f1847356bdb225bc26ceaca0a/lib/%E5%87%86%E5%85%A5.mjs#L14-L37)

管理依赖宿主连接服务和来源限制。

<details>
<summary>查看原文（24行）</summary>

```text
export function 建准入(ctx, 记账 = () => {}) {
  return function 准入(req) {
    let 拒
    try {
      const 连接 = ctx.get('connection')
      if (!连接 || typeof 连接.requestRejection !== 'function') {
        // ⚠ 失败即拒绝：拿不到宿主的准入服务，就当这个请求不可信
        return { 码: 503, 说: '拿不到宿主的 connection 服务' }
      }
      拒 = 连接.requestRejection(req)
    } catch (error) {
      return { 码: 503, 说: '准入服务自己抛错：' + ((error && error.message) || error) }
    }
    if (拒 === 401 || 拒 === 403) return { 码: 拒, 说: '宿主判了外来请求' }

    // 再兜一层：浏览器带的「跨站」标记 / 不是本机来的 Origin
    const 头 = (req && req.headers) || {}
    if (String(头['sec-fetch-site'] || '').toLowerCase() === 'cross-site') {
      return { 码: 403, 说: '跨站请求' }
    }
    const 源 = String(头.origin || '')
    if (源 && !本地来源.test(源)) return { 码: 403, 说: '来源不是本机：' + 源.slice(0, 80) }
    return null
  }
```

</details>

**依据 5 · 源码核查**：[lib/selfupdate.mjs:241-266](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/4ec4855d8733f34f1847356bdb225bc26ceaca0a/lib/selfupdate.mjs#L241-L266)

更新路由包装管理准入结果。

<details>
<summary>查看原文（26行）</summary>

```text
  function register(ctx, route, 准入) {
    const send = (res, code, obj) => {
      res.writeHead(code, { 'content-type': 'application/json; charset=utf-8', 'cache-control': 'no-store' })
      res.end(JSON.stringify(obj))
    }
    // ⭐ 1.5.7（issue #35）：这两个路由以前**没有准入** —— 本机任意网页都能触发安装。
    //   现在一律先过准入（失败即拒绝）。
    const 过 = (handler) => async (req, res) => {
      if (typeof 准入 === 'function') {
        const 结果 = 准入(req)
        if (结果) {
          try { log('管理接口拒了一次（' + 结果.码 + '，' + 结果.说 + '）：' + String((req && req.url) || '')) } catch (e) {}
          return send(res, 结果.码, {
            ok: false,
            error: 结果.码 === 401 ? 'authentication_required'
              : 结果.码 === 503 ? 'management_unavailable' : 'management_forbidden',
          })
        }
      }
      return handler(req, res)
    }
    try {
      ctx.effect(() => ctx.webServer.register({
        kind: 'exact',
        path: route + '/update',
        handler: 过(async (req, res) => {
```

</details>

#### 缺口

- 不同宿主版本的连接和更新服务行为未联测
  **影响**：不能推断所有无界面、桌面或远程部署的管理可用性
  **进一步探讨**：在目标宿主检查已批准的本地管理路径及连接服务缺失时有无清晰拒绝

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 如何验证少注入是否改善同一会话的效果和成本？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

用临时单人会话固定同一非敏感记录库，连续运行明确命中、无命中和更正三组话。比较关闭自动记忆、开启并停用旧块沿用，以及开启沿用三组，记录实际注入的条目、模型答案、上下文快照和调用账单。连续沿用可能压低上下文变化次数也可能把无关历史带进下一轮。若更正后仍消费旧块，或未减少资源开销，就否决默认沿用的收益假设。首次准备数据和人工核牌、持续调参及退出后清理备份都需计时，现金金额无直接依据。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:4790-4798](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/4ec4855d8733f34f1847356bdb225bc26ceaca0a/lib/index.js#L4790-L4798)

没有事件候选时可经节流调度背景扩词。

```text
            //   常驻层那几条每轮都在，不算「挑中了」—— 看的是事件有没有挑中。
            if (!selected.some((r) => !r.常驻) && !(gate && gate.挡了)) {
              const 现 = Date.now()
              const 待补 = scored.find((r) => r.omission === 'below_threshold')
              if (待补 && 现 - 上次补词 > 60000) {
                上次补词 = 现
                后台排队(sid, () => 自动扩词(ctx, sid, 1))
              }
            }
```

**依据 2 · 源码核查**：[lib/index.js:4812-4828](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/4ec4855d8733f34f1847356bdb225bc26ceaca0a/lib/index.js#L4812-L4828)

trace 保存候选和装配状态。

<details>
<summary>查看原文（17行）</summary>

```text
          const 这条 = {
            at: now,
            session: sid,
            query: query.slice(0, 200),
            // 这道门挡下来的时候记一笔，设置页上就能看见「为什么这次没翻记忆」✓
            gate: gate ? gate.信息量 : null,
            gateLimit: gate ? gate.门槛 : null,
            picked: selected.map((r) => r.m.id),
            rows: scored.slice(0, 24).map((r) => ({
              id: r.m.id,
              C: Number(r.s.C.toFixed(3)),
              P: Number(r.s.P.toFixed(3)),
              omission: r.omission,
              timeHit: r.s.timeHit,
              // 进到提示词里的算 assembled；后面她回复里用上了就变 consumed ✓
              status: r.omission ? null : 'assembled',
            })),
```

</details>

**依据 3 · 源码核查**：[lib/index.js:4835-4856](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/4ec4855d8733f34f1847356bdb225bc26ceaca0a/lib/index.js#L4835-L4856)

新版旧块沿用逻辑和作者对宿主快照的解释。

<details>
<summary>查看原文（22行）</summary>

```text
          // ⭐ 1.6.6：**这一轮没命中就沿用上一次的注入文本**。
          //
          //   为什么要这样：注入这一段住在宿主的 runtime-context 里，而 runtime-context
          //   是**一整块**一起变的。这一轮翻到了记忆、下一轮没翻到，那一段就从有变空，
          //   整块文字跟着变 → 宿主认为「变了」→ 追加一份新快照（约 230 token）。
          //   实测对比相邻两轮：25 行里只有 7 行不同，全都在这段记忆上，其余 18 行逐字一样。
          //   于是「每轮一条快照」全是这段记忆造成的，几百轮下来就是十几万 token。
          //
          //   改成沿用之后：没命中的那一轮文字跟上一轮**逐字相同** → 宿主判定没变 → 不追加。
          //   代价：那条旧记忆会一直挂在上下文里，直到下一次命中把它换掉。
          if (!selected.length && Number(policy.没命中沿用上一条) !== 0) {
            const 上次 = 上次注入文本.get(sid)
            if (上次) {
              try { diag('注入 0 条：沿用上一次那条（和上一轮逐字相同，宿主不会追加新快照）') } catch (error) {}
              注入缓存.键 = 缓存键
              注入缓存.时 = now
              注入缓存.文 = 上次
              return 上次
            }
          }
          const 注入文本 = render(selected, now, selfNameOf(sid))
          if (注入文本) 上次注入文本.set(sid, 注入文本)
```

</details>

#### 缺口

- 同任务 token、资金、回答正确率和误召回率未测
  **影响**：无法比较全周期收益
  **进一步探讨**：按同一宿主、模型和问题库重复测实际装配及账单，处理更正后再考虑扩大

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
