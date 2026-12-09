# DSH Fish Memory

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[39f0601](https://github.com/Yuuyuko-uu/dsh-fish-memory/tree/39f0601e6885c9f428b4e2333cf4426339dfc83e)

<!-- BEGIN META -->
[![GitHub ★ 563](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=563&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Yuuyuko-uu/dsh-fish-memory) [![npm 30d 30,403](https://img.shields.io/static/v1?label=npm+30d&message=30%2C403&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-fish-memory) [![最新发布 2026-12-08](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-08&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-fish-memory)
<!-- END META -->

> **功能**：为 DeepSeek Harness 会话保存和召回长期记忆，在设置页管理记忆、检索策略和诊断记录。

> **亮点**：同一会话中连接记忆写入、原有中文检索和上下文回执。本版增加空查询时的会话级旧查询回退，管理拒绝也有明确的前端状态。[Q01](#research-q01) [Q02](#research-q02) [Q04](#research-q04)

> **主要限制**：上次查询与旧上下文各有生命周期，写回后的库状态不能单独证明旧文字已退出。管理兼容还需核对宿主的真实认证。[Q02](#research-q02) [Q03](#research-q03) [Q04](#research-q04)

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
  - [Q01 · 项目约定怎样写入并区分会话和工作区？](#detail-section-11)
  - [Q02 · 定时轮次为何能重用检索词，什么仍会召回错误？](#detail-section-12)
  - [Q03 · 下载到本地的记忆，删除后有哪些不同留存层？](#detail-section-13)
  - [Q04 · 新宿主设置页如何显示和处理不同类型的认证结果？](#detail-section-14)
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
| 记忆写入 | 保存约定或偏好 | 需要会话、开关和配额符合要求 |
| 自动召回 | 根据当前或上次查询选择条目 | 上次查询可能与触发事件无关 |
| 管理设置 | 管理库与检索策略 | 依赖 Web 和宿主授权 |
| 清理与备份 | 从库中移除已选记录 | 还要核对备份、旧注入及宿主历史 |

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

> **思考**：上次查询与旧上下文各有生命周期，写回后的库状态不能单独证明旧文字已退出。管理兼容还需核对宿主的真实认证。[Q02](#research-q02) [Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：同一会话中连接记忆写入、原有中文检索和上下文回执。本版增加空查询时的会话级旧查询回退，管理拒绝也有明确的前端状态。[Q01](#research-q01) [Q02](#research-q02) [Q04](#research-q04)

库代际和上下文缓存分别管理并发回写与结果展示。管理拒绝、真实拒绝后页面显示和召回缓存可独立验收。

<a id="detail-section-5"></a>

### 1.4 主要限制

上次查询与旧上下文各有生命周期，写回后的库状态不能单独证明旧文字已退出。管理兼容还需核对宿主的真实认证。[Q02](#research-q02) [Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-6"></a>

### 1.5 使用建议

先在可抛弃会话试非敏感约定，确认实际库范围、模型与管理授权。出现无关历史、删除后旧文字保留或身份不明时，停止并回人工清单。[Q03](#research-q03) [Q05](#research-q05)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码确认会话级上次查询回退、管理准入适配及错误状态渲染。自动轮次命中和宿主级权限均未实测。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、lib/index.js、lib/准入.mjs、lib/selfupdate.mjs、lib/client.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核查固定宿主和 Web 入口、查询选择、写入合并、扩词出站、缓存与管理准入。
- 下一步：固定宿主、模型及虚构约定，核对手动提问、无输入提醒、编辑重问与实际退出。

**分析版本**

- **仓库**：[Yuuyuko-uu/dsh-fish-memory](https://github.com/Yuuyuko-uu/dsh-fish-memory)
- **版本号**：1.6.8（[固定提交 39f0601](https://github.com/Yuuyuko-uu/dsh-fish-memory/tree/39f0601e6885c9f428b4e2333cf4426339dfc83e)）
- **版本日期**：2026-12-08（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

将查询沿用与已渲染文本的保留分别限制，并在复用前重核目标，可能减少连续自动轮次使用陈旧材料。用合成任务对照不同策略的结果和费用。[Q02](#research-q02) [Q03](#research-q03) [Q05](#research-q05)

固定宿主、模型及虚构约定，核对手动提问、无输入提醒、编辑重问与实际退出。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 2 | 1858 | — | — | 27914 |
| .mjs | source | 5 | 639 | 472 | 142 | — |
| .js | source | 3 | 12729 | 9727 | 2724 | — |
| .mjs | test | 22 | 2785 | 2317 | 195 | — |
| .md | test | 1 | 25 | — | — | 240 |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/Yuuyuko-uu/dsh-fish-memory/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 11](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=11&color=737b86&logo=github)](https://github.com/Yuuyuko-uu/dsh-fish-memory/issues?q=is%3Aissue+created%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z) [![近30天关闭 10](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=10&color=737b86&logo=github)](https://github.com/Yuuyuko-uu/dsh-fish-memory/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z)



统计日期：2026-12-09。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：Fish Memory 1.6.8 如何支持主动与自动轮次的记忆复用，管理兼容与数据留存怎样约束采用？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 项目约定怎样写入并区分会话和工作区？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

在需要跨多轮复用称呼、约定或偏好的会话中，插件用宿主的提示区提示模型主动调用 remember，再把检索到的内容加进宿主 context。重复记录经过归一文本比较，可强化同一条活跃度而保留一个对象。固定实现对已知机器事件和 plugin 来源加筛，未识别来源交给后续文本筛选；用户称呼按配置转成第三人称，减少与模型称呼混淆。固定来源只证明新写入的归一方式，存量文字仍可能含指代歧义。相比人工每轮重贴偏好，价值是复用入库操作和按会话装配，同时需要复核写入和指代。

库名由配置模式决定，工作区模式让同工作区会话共用一份库，无法解析时退回会话名。模型工具在获得会话 ID、插件记忆开关允许并满足写入约束时直接持久化，插件没有额外的逐条用户确认步骤；实际宿主工具审批策略另计。 固定 1.6.8 没有迁改旧记录的人称表达。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:451-457](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/39f0601e6885c9f428b4e2333cf4426339dfc83e/lib/index.js#L451-L457)

配置决定会话库或工作区共库。

```text
export function 库名(sid, 配置) {
  // ⚠ 不在这里读全局配置 —— 调用方把「模式」传进来。
  //   自己读配置会让这个函数没法单测（而且 storePath 在模块加载早期就会被调用）。
  const 模式 = String((配置 && 配置.模式) || 'session')
  if (模式 !== 'workspace') return String(sid)
  const ws = 会话的工作区(sid)
  return ws ? 'ws_' + ws : String(sid)
```

**依据 2 · 源码核查**：[lib/index.js:4036-4073](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/39f0601e6885c9f428b4e2333cf4426339dfc83e/lib/index.js#L4036-L4073)

工具检查会话开关、内容、配额与归一后的重复项。

<details>
<summary>查看原文（38行）</summary>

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
      }
      const 原始 = String((args && args.text) || '').trim()
      // ⭐ 机械保证：她自己写成「小明」也换成「我」✓
      const text = normalizeOwner(normalizePerson(原始, selfNameOf(sid)), sid)
      if (!text) return { ok: false, message: '没记住（内容是空的）' }
      if (text !== 原始) diag('remember：人称换过了 →「' + text + '」')

      const data = loadStore(sid)
      const policy = data.policy
      const now = Date.now()

      // 配额（每天最多几条，先宽松）
      const today = dayKey(now)
      const todayCount = data.memories.filter((m) => m.createdAt && dayKey(Date.parse(m.createdAt)) === today).length
      if (todayCount >= policy.dailyQuota) {
        return { ok: false, message: '今天记满了（' + policy.dailyQuota + ' 条），明天再说。' }
      }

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
```

</details>

**依据 3 · 源码核查**：[lib/index.js:4174-4187](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/39f0601e6885c9f428b4e2333cf4426339dfc83e/lib/index.js#L4174-L4187)

写入结果取决于持久化回执。

<details>
<summary>查看原文（14行）</summary>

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
```

</details>

**依据 4 · 源码核查**：[lib/index.js:4731-4741](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/39f0601e6885c9f428b4e2333cf4426339dfc83e/lib/index.js#L4731-L4741)

会话上下文通过宿主接口注册。

<details>
<summary>查看原文（11行）</summary>

```text
    const 注入缓存 = { 键: '', 时: 0, 文: '' }
    const 注入off = agent.ctx.systemPrompt.context({
      name: 'memory',
      order: 900, // 排在沙箱/审批/子代理那几条（110/115/120）后面
      // ⭐ 1.3.5：**这段是纯文本，不许被当提示词模板解析**。
      //   宿主的 context / section 默认会做变量替换：`{{time}}` 这种会被当成变量名，
      //   查不到就抛 `unknown prompt variable` —— 记忆里只要存了一句带双花括号的话
      //   （代码片段、模板、日志都可能有），整间会话每一轮都直接失败，用户只能关插件。
      //   `interpolate: false` 是宿主自己给的开关（dsh-tools / working-directory 都在用）。
      interpolate: false,
      text: () => {
```

</details>

#### 缺口

- 第三方渠道来源标记和模型遵循程度未知
  **影响**：不能把来源集合当覆盖所有渠道
  **进一步探讨**：用合成用户及后台事件核对进库条目、原始文本和归一差异

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 定时轮次为何能重用检索词，什么仍会召回错误？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

固定 1.6.8 回溯用户消息时先过滤已知发送类型，再清理注入内容，跳过净化后超过 600 字符的历史文本。当前监听消息优先于历史，长度约束只在历史挑选路径。查询仍为空则以会话 ID 查上次非空查询，而有新查询时更新该记录。这能给无输入的触发轮次提供线索，未从历史或缓存得到词时仍空搜。过长的自然历史发言也可能被跳过。缓存分支未按触发事件主题或有效期重新核对上次查询，自动提醒与以前话题不同时可能把旧事项带回。

原有中文短问的上文拼接仍由策略控制。字频和候选评分仍独立，输入选择改变并不证明召回正确率提高。对照时应区分实际查询、召回候选和最终上下文。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:2329-2338](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/39f0601e6885c9f428b4e2333cf4426339dfc83e/lib/index.js#L2329-L2338)

监听消息优先，历史消息作为回退。

<details>
<summary>查看原文（10行）</summary>

```text
export function 选查询词(会话里那句, 监听那句) {
  const 会话 = String(会话里那句 == null ? '' : 会话里那句).trim()
  const 监听 = String(监听那句 == null ? '' : 监听那句).trim()
  // ⚠ 2026-11-04 修（反馈：检索永远慢一轮）：
  //   systemPrompt.context 的 text() 是在**请求装配时**求值的，而这一轮的 user 消息
  //   要等装配完才落进 session.snapshotEvents()。所以「会话里最后一句」拿到的是**上一轮**。
  //   监听 agent/inbox/inserted 拿到的 lastText 才是这一轮真话，必须优先。
  if (监听) return 监听
  return 会话
}
```

</details>

**依据 2 · 源码核查**：[lib/index.js:2439-2468](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/39f0601e6885c9f428b4e2333cf4426339dfc83e/lib/index.js#L2439-L2468)

历史挑选按净化后长度过滤。

<details>
<summary>查看原文（30行）</summary>

```text
export const 最长真话字数 = 600

/**
 * ⭐ 1.4.4：从事件流里挑「这一轮她真正说的那句话」——抽成纯函数，好单测。
 * 返回原（未净化）文本；调用方再净化一次（跟以前一样，净化结果为空就说明这条不算）。
 * @param {Array} 事件们 session.snapshotEvents() 的结果
 * @returns {string} 原文本；找不到返回 ''
 */
export function 挑这一轮的真话(事件们) {
  const ev = Array.isArray(事件们) ? 事件们 : []
  for (let i = ev.length - 1; i >= 0; i--) {
    const e = ev[i]
    const type = e && (e.type || e.kind)
    if (type !== 'user/message') continue
    // ⭐ 1.4.4：宿主塞的上下文（运行环境 / 时间 / 技能目录 / 记忆提醒 / 压缩摘要 …）整条跳过
    if (不是人说的话(e)) continue
    const p = e.payload !== undefined ? e.payload : e.data
    const txt = textOfMessage(p)
    if (!txt) continue
    // ⭐ 1.4.1：宿主会把「运行环境」「【你记得的事】」这类东西跟真话夹在同一条里 ——
    //   净化之后是空的就**往前再找一条**，别拿它当线索。
    const 净 = 清掉注入上下文(txt)
    if (!净 || !净.trim()) continue
    // ⭐ 1.6.8（issue #49）：净化之后还这么长 —— 那是整段系统提示词，不是她打的字。
    //   跳过之后继续往前找；一条都没有时，调用方会沿用上一轮的检索词。
    if (净.length > 最长真话字数) continue
    return txt
  }
  return ''
}
```

</details>

**依据 3 · 源码核查**：[lib/index.js:4753-4778](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/39f0601e6885c9f428b4e2333cf4426339dfc83e/lib/index.js#L4753-L4778)

策略和当前会话的上次非空查询参与输入选择。

<details>
<summary>查看原文（26行）</summary>

```text
          const policy = { ...DEFAULT_POLICY, ...(策略快照.get(String(sid)) || {}) }
          // ⚠ 2026-11-04 修：**监听那句（这一轮刚收到的）优先**。
          //   原来的注释假设「会话里最后一条 user 消息就是这一轮」，在 DSH 这个时序下不成立：
          //   systemPrompt.context 在请求装配时求值，而 user 消息要等装配完才落进 session，
          //   于是永远拿到上一轮 —— 实测问「莱拉是谁」，拿去检索的是前几轮那句 49 字的闲聊。
          //   会话那句只在监听为空时兜底（插件中途挂上、重启后第一轮还没收到消息）。
          let query = 清掉注入上下文(选查询词(lastUserTextOf(agent.session), lastText))
          // ⭐ 1.4.2：一两个字的句子（「推」「在吗」）单独去搜什么都搜不到 —— 借上文一起搜
          // ⭐ 1.6.5：改成开关，**默认关**。拼上文会把很短的一句跟前面几轮搅在一起，
          //   线索被稀释，撞出来的常常是跟当下无关的旧事。
          try {
            if (Number(policy.补上文) === 1 && query.trim().length < 6) query = 补线索(query, 最近几句(agent.session, 3))
          } catch (error) {}
          // ⭐ 1.6.8（issue #49）：这一轮**一句真话都没有** —— 典型是定时提醒 / 事件推送唤起的轮次，
          //   她一个字都没打（系统提示词那条已经被长度闸挡掉了）。
          //   拿空词去检索必然 0 条；沿用上一轮真正用过的那句，至少还能想起相关的事。
          if (!query) {
            const 上轮 = 上次检索词.get(String(sid))
            if (上轮) {
              query = 上轮
              try { diag('  这一轮没有真话，沿用上一轮的检索词：' + query.length + ' 字') } catch (error) {}
            }
          } else {
            // 有真话就记下来，留给下一轮自动轮次兜底
            上次检索词.set(String(sid), query)
          }
```

</details>

**依据 4 · 源码核查**：[lib/index.js:4797-4818](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/39f0601e6885c9f428b4e2333cf4426339dfc83e/lib/index.js#L4797-L4818)

查询仍走轮次处理和已有召回。

<details>
<summary>查看原文（22行）</summary>

```text
          if (!query) return ''
          // ⭐ 1.6.2（issue #41）：**一条用户消息 = 一次检索**。
          //   1.5.2 那个 1.5 秒缓存只盖得住同一次装配里的几遍；一轮里每次工具调用
          //   都是一次新请求、间隔 2~8 秒，于是同一句被重算十几次、trace 被刷满。
          //   现在键里带上「最近一条用户消息」：只要她没发新话，这一轮里怎么调都复用；
          //   发了新话 → 键变 → 照常重算。写入记忆时还会主动冲掉（见 冲注入缓存）。
          // ⭐ 1.6.3：她每发一句新的，算一轮（同一次请求里 text() 调几遍都只算一轮）
          const 本次轮 = 记一轮(sid, lastText)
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

**依据 5 · 源码核查**：[lib/index.js:2639-2667](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/39f0601e6885c9f428b4e2333cf4426339dfc83e/lib/index.js#L2639-L2667)

文本中常见字符及稀有线索的判断。

<details>
<summary>查看原文（29行）</summary>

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
}

// 这个词算不算「线索」——最常用的那些中文词不算 ✓
//   门槛口径：**通用中文里最常用的前若干千个词**不当线索。
//   0.40 大约对应「词频前 4000 名」。实测（她那 40 句真话 + 10 句手写回归）：
//     挡掉「表示(0.34) 正式(0.39) 比较(0.35) 今天(0.35)」这些通用词，
//     留住「输(0.46) 一把(0.43) 婚礼(0.55) 生日(0.54) 胃(0.52) 抑郁(0.62)」✓
//   ⚠ 读不到词频表时通用稀有恒为 1 → 这道门自动失效 → 完全退回老行为，不会误伤新用户 ✓
const 通用门槛 = 0.4
// ⭐ 1.6.6：不再单独列「哪些词算虚词」—— 交给上面 通用稀有 的字频兜底去判。
//   一个词不会比它里面最具体的那个字更具体：全是常用字拼出来的，就不算线索。
//   （保留这个函数名只是为了自测和别处的调用还能用）
export function 是虚词组合(k) {
  return 通用稀有(k) < 通用门槛
}
export const 算线索 = (k) => 通用稀有(k) >= 通用门槛
```

</details>

**依据 6 · 源码核查**：[lib/index.js:3572-3606](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/39f0601e6885c9f428b4e2333cf4426339dfc83e/lib/index.js#L3572-L3606)

实际召回入口与查询特征。

<details>
<summary>查看原文（35行）</summary>

```text
function recall(data, query, now, sid, opts) {
  const policy = data.policy
  const 原句 = String((opts && opts.原句) || '').trim() || String(query || '')
  // ⭐ 2026-09-21（E）：**提炼判成「跳过」的，不再参与召回** ✓
  //   它们还留在库里（设置页看得见、能「重跑」放回来），只是不再被想起来。
  //   老代码把「跳过」当成一个纯展示标记 —— 判了跳过照样会被召回来，等于白判 ✗
  //
  // ⭐⭐ 2026-09-23：**「已被取代」的也不再参与召回** ✓
  //   有些记忆记的是**当时的状态**，会变（「拼团还没开」「暂时读不到视频列表」）。
  //   它们既不会被删、也不会淡掉（淡忘只让排序往后掉，词对得上照样回来），
  //   于是**过时的信息会一直当现在的事实注进去** ✗
  //   → 标了「已被取代」的就不注入；东西还留着，设置页看得见、能撤销 ✓
  const memories = (Array.isArray(data.memories) ? data.memories : []).filter((m) => !m || (!m.refinedSkip && !m.已被取代))
  // ⭐ 先把「这个会话的搭配表」挂上，再切词 —— 半个词（天去／去公）不该当线索 ✓
  //   （记忆那边的词表也走同一张搭配表，两边才配得上）
  装搭配(sid)
  const df = 稀有表(memories)
  // ⚠⚠ 2026-09-22（反馈的两轮注入）：**把「她自己怎么说话」那张尺子也带进打分** ✓
  //   原来它只用在**问句门槛**上（这句话值不值得翻记忆），没用在**打分**上 ——
  //   于是「宝宝」「今天」「晚上」这种她天天说的词，照样当满额证据 ✗
  //   实测她那两轮：命中「宝宝」的话0.13（天天喊）、命中「饿」的话0.73（偶尔说）——
  //   两个词在库里的稀有度却差不多（0.64 / 0.82），分不出来。
  //   乘上说话稀有度之后，天天说的词自然贬值 ✓
  //   ⚠ 样本太少（< 20 句）就不压，免得新会话被误伤
  const 尺 = { df, 说话: 拿尺(sid) }

  // ⭐⭐ 第一道门开在**问句**上，不在记忆上（2026-09-21 加）
  //   「在吗」「嗯」「哈哈」这种话本身没内容，就不该去翻几百条记忆 ——
  //   实测过：只换打分公式，它们照样六条，因为**总能比出六条来**。
  //   尺子是「她自己怎么说话」：天天说的词不算信息，偶尔说的才算 ✓
  const 门槛 = typeof policy.queryGate === 'number' ? policy.queryGate : 0.8
  let gate = null
  if (门槛 > 0 && sid) {
    const v = 问句信息量(sid, query, df)
    if (v < 门槛) {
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

**依据 1 · 源码核查**：[lib/index.js:668-701](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/39f0601e6885c9f428b4e2333cf4426339dfc83e/lib/index.js#L668-L701)

库清理代际及写回合并防止部分陈旧快照复活。

<details>
<summary>查看原文（34行）</summary>

```text
    const epoch = recoveryEpoch ?? purgeEpochOf(盘)
    // 清掉墓碑后，按 id 合并无法分辨新增与旧快照；先拒绝整批过期写入。
    if (purgeEpochOf(data) !== epoch) {
      const error = new Error('记忆库已彻底清理，本次旧任务未写入，请重新运行')
      error.code = 'MEMORY_PURGED'
      throw error
    }
    mkdirSync(STORE_DIR, { recursive: true })
    if (!Array.isArray(data.deleted)) data.deleted = []
    if (!Array.isArray(data.traces)) data.traces = []
    // ⭐ 2026-10-24：**写之前先把盘上的读回来合并**，不许拿旧快照整份盖
    //   （详见 合并库 上面那段：自动扩词等模型那几秒里新记的记忆，就是这么丢的）
    //   raw = 真销毁（清空已删 / 彻底删一条），那时**不许**把盘上的捡回来
    if (!(选项 && 选项.raw)) {
      if (盘 && Array.isArray(盘.memories)) data = 合并库(盘, data, 选项)
    }
    // ⭐ 1.4.4：合并会把盘上的旧 trace 捡回来，所以**这里也得清一遍**
    //   （只在加载时清没用：下一次保存又原样回来了）。
    if (Array.isArray(data.traces) && data.traces.length) {
      data.traces = data.traces.filter((t) => {
        const q = typeof (t && t.query) === 'string' ? t.query : ''
        if (!q) return true
        return !明显是机器写的(清掉注入上下文(q))
      })
    }
    // 与内容一起原子发布；其他实例后续读取时也能识别旧代际（并非跨进程事务）。
    // 先构造待写副本；写失败时保留恢复候选的原代际，允许同对象安全重试。
    data = { ...data, purgeEpoch: 选项 && 选项.raw ? randomUUID() : epoch }
    if (data.traces.length > 100) data.traces = data.traces.slice(-100)
    // 记忆变了才备份（只写 trace 的时候不备，不然一天几百份）
    const sig = memSig(data.memories)
    if (lastSig.get(String(sid)) !== sig) {
      backupStore(sid)
    }
```

</details>

**依据 2 · 源码核查**：[lib/index.js:1802-1835](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/39f0601e6885c9f428b4e2333cf4426339dfc83e/lib/index.js#L1802-L1835)

扩词正文调用模型，回写后复核库代际与对象是否仍有。

<details>
<summary>查看原文（34行）</summary>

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
    // ⚠⚠ 2026-10-24 修（用户报「记忆静默丢失」的**真凶**就在这几行）：
    //   原来是拿 await **之前**的快照 `data` 整份写回 —— 等模型那几秒里
    //   别人新记的记忆会被这一句直接盖掉（时间线证据：记完第 2 条 9 秒后被吞）。
    //   → 现在等完**重新读一遍**，按 id 找到那几条再改。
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
```

</details>

**依据 3 · 源码核查**：[lib/index.js:4805-4816](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/39f0601e6885c9f428b4e2333cf4426339dfc83e/lib/index.js#L4805-L4816)

注入缓存失效只迫使重新读取。

<details>
<summary>查看原文（12行）</summary>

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
```

</details>

**依据 4 · 源码核查**：[lib/index.js:4879-4906](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/39f0601e6885c9f428b4e2333cf4426339dfc83e/lib/index.js#L4879-L4906)

无命中时另一份先前上下文可能被返回。

<details>
<summary>查看原文（28行）</summary>

```text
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
          // ⭐ 2026-10-22 她要能看见「这一轮到底注入了什么」：
          //    搬到官方桌面端之后界面上看不到了，那就写进 diag.log，一眼能翻。
          //    只记一行、截断 400 字，不占空间。
          try {
            diag('注入 ' + selected.length + ' 条：' + (注入文本 || '（空）').split(String.fromCharCode(10)).join(' ⏎ ').slice(0, 400))
          } catch (error) {}
          // ⭐ 1.5.2：记下这次的答案，同一次请求后面那几遍直接用
          注入缓存.键 = 缓存键
          注入缓存.时 = now
          注入缓存.文 = 注入文本
          return 注入文本
        } catch (error) {
          return '' // 记忆坏了也不能影响对话
        }
      },
```

</details>

#### 缺口

- 真实宿主与后台队列各自如何回收历史和进程数据尚未联测
  **影响**：无法把删除按钮视为彻底清除
  **进一步探讨**：用非敏感哨兵串分别观察事件、设置页、备份及宿主历史

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 新宿主设置页如何显示和处理不同类型的认证结果？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

新版将宿主提供的已验证连接身份贯穿设置路由与自更新路由。旧宿主仍调用自身准入处理，明确拒绝或准入异常保持拒绝。两种认证信息都不可用时，现在按本机来源作兼容检查。来源检查可以约束浏览器请求范围，无法独立认证当前管理员。管理面有可写及更新能力，应与目标宿主实际路由认证共同核对。

设置前端对服务返回的 ok=false 直接显示错误，因而不会在取得拒绝响应后还等待缺失的参数。网络错误继续走异常分支。工具和提示功能可以在没有 Web 服务时继续挂载；设置页和自更新接口是独立路径。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:5248-5267](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/39f0601e6885c9f428b4e2333cf4426339dfc83e/lib/index.js#L5248-L5267)

设置路由接收并转交已认证连接。

<details>
<summary>查看原文（20行）</summary>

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
          kind: 'exact',
          path: path,
          // ⭐ 1.6.8（issue #47）：第三个参数是 DSH 0.2.3 起的 `peer`（宿主在路由层认证完的证据）。
          //   老宿主不会传它，`peer` 就是 undefined，准入那边退回老路径。
          handler: async (req, res, peer) => {
            try {
              await 只认本人(handler)(req, res, peer)
```

</details>

**依据 2 · 源码核查**：[lib/准入.mjs:60-82](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/39f0601e6885c9f428b4e2333cf4426339dfc83e/lib/%E5%87%86%E5%85%A5.mjs#L60-L82)

已认证身份与旧宿主裁决；明确拒绝和异常被保留。

<details>
<summary>查看原文（23行）</summary>

```text
  let 说过一次 = false
  return function 准入(req, peer) {
    // ① 新宿主（0.2.3+）：内核在路由层认证完，peer 就是证据
    if (peer) return null

    // ② 老宿主：问宿主的准入服务
    let 连接
    try {
      连接 = ctx.get('connection')
    } catch (error) {
      连接 = undefined
    }
    if (连接 && typeof 连接.requestRejection === 'function') {
      let 拒
      try {
        拒 = 连接.requestRejection(req)
      } catch (error) {
        // 服务在、但它自己抛了 —— 仍然失败即拒绝（issue #35）
        return { 码: 503, 说: '准入服务自己抛错：' + ((error && error.message) || error) }
      }
      if (拒 === 401 || 拒 === 403) return { 码: 拒, 说: '宿主判了外来请求' }
      // 老宿主原来的兜底就是这两样，别加码（局域网部署的 Host 不是回环，加了会被误杀）
      return 来源检查(req)
```

</details>

**依据 3 · 源码核查**：[lib/准入.mjs:85-93](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/39f0601e6885c9f428b4e2333cf4426339dfc83e/lib/%E5%87%86%E5%85%A5.mjs#L85-L93)

缺少宿主认证信息时使用来源兼容分支。

```text
    // ③ 两样都没有（0.2.3 删了 requestRejection）：按来源判，不再一律 503
    if (!说过一次) {
      说过一次 = true
      try {
        记账('准入：宿主既没给 peer 也没有 requestRejection，按来源栅栏判')
      } catch (error) {}
    }
    return 来源栅栏(req)
  }
```

**依据 4 · 源码核查**：[lib/selfupdate.mjs:250-259](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/39f0601e6885c9f428b4e2333cf4426339dfc83e/lib/selfupdate.mjs#L250-L259)

自更新包装使用同一认证判断。

<details>
<summary>查看原文（10行）</summary>

```text
    const 过 = (handler) => async (req, res, peer) => {
      if (typeof 准入 === 'function') {
        const 结果 = 准入(req, peer)
        if (结果) {
          try { log('管理接口拒了一次（' + 结果.码 + '，' + 结果.说 + '）：' + String((req && req.url) || '')) } catch (e) {}
          return send(res, 结果.码, {
            ok: false,
            error: 结果.码 === 401 ? 'authentication_required'
              : 结果.码 === 503 ? 'management_unavailable' : 'management_forbidden',
          })
```

</details>

**依据 5 · 源码核查**：[lib/client.js:347-363](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/39f0601e6885c9f428b4e2333cf4426339dfc83e/lib/client.js#L347-L363)

客户端识别业务拒绝并保存错误原因。

<details>
<summary>查看原文（17行）</summary>

```text
      const load = React.useCallback(() => {
        get('/list')
          .then((x) => {
            // ⭐ 1.6.8（issue #47）：管理接口被拒时以前也走这里 ——
            //   fetch 收到 503 **不会 reject**，`.catch` 根本不触发；`x` 是个
            //   { ok:false, error:'management_unavailable' }，没有 policy，`params` 永远是 null，
            //   于是下面那句「加载中…」永远成立 —— **它不是在等，是已经失败了还在假装在等**。
            //   现在把宿主的说法（`说` / `error`）直接摆到页面上，不用再翻 diag.log。
            if (x && x.ok === false) {
              setErr(String(x.说 || x.error || '管理接口暂时不可用'))
              return
            }
            setD(x)
            if (x && x.policy) setParams(Object.assign({}, x.policy))
            setErr(null)
          })
          .catch((e) => setErr(String((e && e.message) || e)))
```

</details>

**依据 6 · 源码核查**：[lib/client.js:450-455](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/39f0601e6885c9f428b4e2333cf4426339dfc83e/lib/client.js#L450-L455)

前端实际渲染错误。

```text
          document.removeEventListener('visibilitychange', 回来就重读)
        }
      }, [load])

      if (err) return React.createElement('div', { style: S.wrap }, React.createElement('div', { style: S.drop }, '出错了：' + err))
      if (!d || !params) return React.createElement('div', { style: S.wrap }, '加载中…')
```

#### 缺口

- 未执行固定版本的真实宿主管理权限检查
  **影响**：无法确认所用宿主路由认证与兼容分支实际组合
  **进一步探讨**：在独立合规环境分别核对已授权访问、未获准拒绝及错误显示

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 如何验证少注入是否改善同一会话的效果和成本？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

用临时单人会话固定同一非敏感记录库，连续运行明确命中、无命中和更正三组话。比较关闭自动记忆、开启并停用旧块沿用，以及开启沿用三组，记录实际注入的条目、模型答案、上下文快照和调用账单。连续沿用可能压低上下文变化次数也可能把无关历史带进下一轮。若更正后仍消费旧块，或未减少资源开销，就否决默认沿用的收益假设。首次准备数据和人工核牌、持续调参及退出后清理备份都需计时，现金金额无直接依据。 本版应追加测试同一会话中的无输入自动提醒，检查上次查询是否属于当下主题。若自动轮次沿用错误查询，即使有候选也不计为合格结果。给旧查询和保留的上下文设置独立的可验证时限，是尚需对照的一项假设。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:4759-4778](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/39f0601e6885c9f428b4e2333cf4426339dfc83e/lib/index.js#L4759-L4778)

自动轮次的输入选择和旧查询使用。

<details>
<summary>查看原文（20行）</summary>

```text
          let query = 清掉注入上下文(选查询词(lastUserTextOf(agent.session), lastText))
          // ⭐ 1.4.2：一两个字的句子（「推」「在吗」）单独去搜什么都搜不到 —— 借上文一起搜
          // ⭐ 1.6.5：改成开关，**默认关**。拼上文会把很短的一句跟前面几轮搅在一起，
          //   线索被稀释，撞出来的常常是跟当下无关的旧事。
          try {
            if (Number(policy.补上文) === 1 && query.trim().length < 6) query = 补线索(query, 最近几句(agent.session, 3))
          } catch (error) {}
          // ⭐ 1.6.8（issue #49）：这一轮**一句真话都没有** —— 典型是定时提醒 / 事件推送唤起的轮次，
          //   她一个字都没打（系统提示词那条已经被长度闸挡掉了）。
          //   拿空词去检索必然 0 条；沿用上一轮真正用过的那句，至少还能想起相关的事。
          if (!query) {
            const 上轮 = 上次检索词.get(String(sid))
            if (上轮) {
              query = 上轮
              try { diag('  这一轮没有真话，沿用上一轮的检索词：' + query.length + ' 字') } catch (error) {}
            }
          } else {
            // 有真话就记下来，留给下一轮自动轮次兜底
            上次检索词.set(String(sid), query)
          }
```

</details>

**依据 2 · 源码核查**：[lib/index.js:4879-4896](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/39f0601e6885c9f428b4e2333cf4426339dfc83e/lib/index.js#L4879-L4896)

旧上下文与日志的行为。

<details>
<summary>查看原文（18行）</summary>

```text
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
          // ⭐ 2026-10-22 她要能看见「这一轮到底注入了什么」：
          //    搬到官方桌面端之后界面上看不到了，那就写进 diag.log，一眼能翻。
          //    只记一行、截断 400 字，不占空间。
          try {
            diag('注入 ' + selected.length + ' 条：' + (注入文本 || '（空）').split(String.fromCharCode(10)).join(' ⏎ ').slice(0, 400))
```

</details>

**依据 3 · 源码核查**：[lib/index.js:1802-1816](https://github.com/Yuuyuko-uu/dsh-fish-memory/blob/39f0601e6885c9f428b4e2333cf4426339dfc83e/lib/index.js#L1802-L1816)

自动扩词可调用宿主选用的模型。

<details>
<summary>查看原文（15行）</summary>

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
```

</details>

#### 缺口

- 同任务 token、资金、回答正确率和误召回率未测
  **影响**：无法比较全周期收益
  **进一步探讨**：按同一宿主、模型和问题库重复测实际装配及账单，处理更正后再考虑扩大

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
