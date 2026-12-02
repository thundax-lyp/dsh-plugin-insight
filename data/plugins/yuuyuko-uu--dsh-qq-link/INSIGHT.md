# DSH QQ Link

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[61a859a](https://github.com/Yuuyuko-uu/dsh-qq-link/tree/61a859a861eee8ae639f70246efaada1d1b68172)

<!-- BEGIN META -->
[![GitHub ★ 193](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=193&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Yuuyuko-uu/dsh-qq-link) [![npm 30d 12,706](https://img.shields.io/static/v1?label=npm+30d&message=12%2C706&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-qq-link) [![最新发布 2026-11-25](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-25&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-qq-link)
<!-- END META -->

> **功能**：把授权 QQ 聊天与 DSH 会话绑定，并为部分未受理文字提供存盘补投。

> **亮点**：[Q01](#research-q01) 绑定后直接转入及有限的离线补投。

> **主要限制**：[Q02](#research-q02) 入队、受理与最终收件的回执能否分别核对？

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
  - [Q01 · 新版桥如何避免会话暂不可用时直接丢文字？](#detail-section-11)
  - [Q02 · 哪些传送与源数据需要单独治理？](#detail-section-12)
  - [Q03 · 怎样以一个私聊任务判断收益和停止条件？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 在获授权私聊中交接问题和回复。

手工在 QQ 与 DSH 之间复制结果。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 消息转交 | 对话绑定 | 授权并独立核收件 |
| 补投 | 恢复特定失败 | 有限保留与存盘缺口 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 与授权 OneBot | 是 | 绑定和实际通信 | 手工转交 |
| 受控宿主网络 | 是 | 管理接入和用户数据 | 暂不启用 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 观察 | 双方核一条私聊内容 | 两端及队列结果可对照 |
| 退出 | 管理员停用并核历史与收件 | 无新增出站 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 本机桥与模型 | 绑定和对账 | 实际成本未知 |
| 退出 | 队列和外部历史 | 清理和检查 | 未验 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 转交 | 绑定与有限排队 | 真实成功率 |
| 退出 | 开关与留存可查 | 外部数据恢复 |

> **思考**：[Q02](#research-q02) 入队、受理与最终收件的回执能否分别核对？

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 绑定后直接转入及有限的离线补投。

区分队列、宿主受理和最终收件。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 入队、受理与最终收件的回执能否分别核对？

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 只做普通授权私聊观察。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查，真实收件、持久状态及退出未验。

- 已检查：作者 README、包清单、源码路径 lib/host.js、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包及防御性边界。
- 下一步：仅固定源码静读。

**分析版本**

- **仓库**：[Yuuyuko-uu/dsh-qq-link](https://github.com/Yuuyuko-uu/dsh-qq-link)
- **版本号**：1.6.9（[固定提交 61a859a](https://github.com/Yuuyuko-uu/dsh-qq-link/tree/61a859a861eee8ae639f70246efaada1d1b68172)）
- **版本日期**：2026-11-27（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 有限补投可减少偶发重连时的丢字。

仅固定源码静读。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 4 | 1671 | — | — | 27669 |
| .js | source | 4 | 5294 | 4194 | 1018 | — |
| .mjs | source | 2 | 593 | 486 | 85 | — |
| .mjs | test | 11 | 3146 | 2666 | 363 | — |

</details>

**活跃度**

[![Issue 未关闭 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=3&color=737b86&logo=github)](https://github.com/Yuuyuko-uu/dsh-qq-link/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 11](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=11&color=737b86&logo=github)](https://github.com/Yuuyuko-uu/dsh-qq-link/issues?q=is%3Aissue+created%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z) [![近30天关闭 8](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=8&color=737b86&logo=github)](https://github.com/Yuuyuko-uu/dsh-qq-link/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：对照正式旧 4ad27f4ca8177ca409aae30dd5ba25f0ef9aaa64 Q01–Q03 与固定 61a859a861eee8ae639f70246efaada1d1b68172，追普通、群缓冲、队列与外部交付。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 新版桥如何避免会话暂不可用时直接丢文字？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

新的普通转入遇到目标会话未就绪时，先尝试保存排队文字，再等会话可用时补投；图片不会和队列文字一起保存。回执只说明宿主是否受理，不能推出模型完成或 QQ 送达。保存函数返回失败时，入队调用没有核对该返回值，却仍可能报告已排队并推进水位，因此不能用作可靠交付渠道。旧报告的群缓冲另有内存状态和水位行为，落盘队列不可外推覆盖它。

#### 证据与依据

**依据 1 · 源码核查**：[lib/host.js:1365-1392](https://github.com/Yuuyuko-uu/dsh-qq-link/blob/61a859a861eee8ae639f70246efaada1d1b68172/lib/host.js#L1365-L1392)

队列存盘与返回结果、保留边界

<details>
<summary>查看原文（28行）</summary>

```text
  const 存排队 = (队列) => {
    try {
      writeFileSync(排队文件, JSON.stringify(队列, null, 2), 'utf8')
      return true
    } catch (error) {
      return false
    }
  }
  // 入队：去重、按上限和保留时长收尾
  const 排队放入 = (项) => {
    const 配置 = 读配置()
    if (配置.排队不丢 === false) return false
    const 队列 = 读排队()
    if (队列.some((x) => x && String(x.message_id) === String(项.message_id))) return false
    队列.push(项)
    const 上限 = Math.max(1, Number(配置.排队上限) || 50)
    const 留时 = Math.max(1, Number(配置.排队保留小时) || 24) * 3600 * 1000
    const 现 = Date.now()
    let 收 = 队列.filter((x) => x && 现 - Number(x.收到 || 0) < 留时)
    const 丢旧 = 收.length - 上限
    if (丢旧 > 0) {
      收 = 收.slice(丢旧)
      记账('排队满了（上限 ' + 上限 + ' 条），丢掉最旧的 ' + 丢旧 + ' 条')
    }
    存排队(收)
    记账('会话没活着，这条先排队（待投 ' + 收.length + ' 条）')
    return true
  }
```

</details>

**依据 2 · 源码核查**：[lib/host.js:3981-4014](https://github.com/Yuuyuko-uu/dsh-qq-link/blob/61a859a861eee8ae639f70246efaada1d1b68172/lib/host.js#L3981-L4014)

宿主恢复后补投及保留

<details>
<summary>查看原文（34行）</summary>

```text
    try {
      const 队列 = 读排队()
      if (队列.length) {
        const 还留 = []
        let 投了 = 0
        for (const 项 of 队列) {
          if (信号.aborted) { 还留.push(项); continue }
          const 那行 = (读配置().绑定 || []).find((b) => 会话键(b.会话) === String(项.会话 || '')) || null
          if (!那行 || 那行.开 === false) { 还留.push(项); continue }
          const 活 = 找agent(项.会话)
          if (!活) { 还留.push(项); continue }
          try {
            const 回 = await 转入一条(String(项.文字 || ''), [], 项.message_id || '', 那行,
              { 昵称: String((项.发送者 && 项.发送者.昵称) || ''), 号码: Number((项.发送者 && 项.发送者.号码) || 0) },
              false, 信号, null)
            if (回 && 回.ok) {
              投了++
              排队删掉(项.message_id)
              记账('排队补投成功（' + 短id(项.会话) + '，还剩 ' + Math.max(0, 队列.length - 投了) + ' 条）')
            } else if (/没活着|先把它打开/.test(String((回 && 回.说) || ''))) {
              还留.push(项)
            } else {
              还留.push(项)
              记账('排队补投没成功：' + String((回 && 回.说) || '原因不明'))
            }
          } catch (error) {
            还留.push(项)
            记账('排队补投抛错：' + String((error && error.message) || error))
          }
        }
        if (投了) 存排队(还留)
      }
    } catch (error) {
      记账('补投排队消息时出错：' + String((error && error.message) || error))
```

</details>

**依据 3 · 源码核查**：[lib/host.js:4104-4138](https://github.com/Yuuyuko-uu/dsh-qq-link/blob/61a859a861eee8ae639f70246efaada1d1b68172/lib/host.js#L4104-L4138)

正常水位和队列确认、图片降级

<details>
<summary>查看原文（35行）</summary>

```text
        const 结果 = await 转入一条(文字, 一批.图们, 一批.ids[0], 行, 是群行 ? null : 一批.发送者, 一批.点名, 信号, () => {
          for (const id of 一批.ids) 已转消息.add(id)
          上次 = Math.max(上次, 一批.末时 || 一批.末 || 上次)
          存水位({ 键: 键2, 时间: 上次, ids: 一批.ids })
          if (是群行) 记一发(键2)
        })
        if (信号.aborted) return false
        if (结果 && 结果.ok) return true
        // ⭐ 1.6.7（issue #41）：「会话没活着」不再丢 —— 排进队列，等它活过来补投。
        //   以前这里返回 false，下一跳重试，直到超过补投窗口就被当旧消息永久丢掉。
        const 没活着 = !结果 || /没活着|先把它打开/.test(String((结果 && 结果.说) || ''))
        if (没活着 && 配置.排队不丢 !== false) {
          const 带图 = 一批.图们 && 一批.图们.length
            ? 文字 + String.fromCharCode(10) + '（这条当时还带了 ' + 一批.图们.length + ' 张图，排队补投时图片没保留）'
            : 文字
          const 放了 = 排队放入({
            message_id: 一批.ids[0] || ('q' + Date.now()),
            ids: 一批.ids,
            会话: 会话键(行.会话),
            文字: 带图,
            发送者: 一批.发送者 || null,
            群: Boolean(是群行),
            号码: Number(行.号码) || 0,
            收到: Date.now(),
            时间: Number(一批.末时 || 一批.末) || Math.floor(Date.now() / 1000),
          })
          if (放了) {
            // 已经接下来了（排进队列）—— 该推进水位、标记已转，别再让下一跳重试
            for (const id of 一批.ids) 已转消息.add(id)
            上次 = Math.max(上次, 一批.末时 || 一批.末 || 上次)
            上次时间.set(键2, 上次)
            存水位({ 键: 键2, 时间: 上次, ids: 一批.ids })
            return true
          }
        }
```

</details>

**依据 4 · 源码核查**：[lib/host.js:4206-4216](https://github.com/Yuuyuko-uu/dsh-qq-link/blob/61a859a861eee8ae639f70246efaada1d1b68172/lib/host.js#L4206-L4216)

非点名缓冲水位独立

<details>
<summary>查看原文（11行）</summary>

```text
          上次 = 条.time || 上次
          // ⚠ 1.5.10：攒着的那批也必须把水位落盘。
          //   以前只改了内存里的 上次 / 已转消息，重启之后磁盘上还是旧的 ——
          //   那一批会被当成新消息**再转一遍**（用户报的「莫名其妙冒出一条以前的消息」就是这个形状）。
          上次时间.set(键2, 上次)
          存水位({ 键: 键2, 时间: 上次, ids: [条.message_id] })
          const 够条数 = 池.条目.length >= 配置.缓冲条数
          const 够时间 = Date.now() - 池.起 >= 配置.缓冲分钟 * 60000
          if (!够条数 && !够时间) { 缓冲池.set(键2, 池); continue }
          const 判 = 该放行缓冲(池.条目)
          if (!判.放行) {
```

</details>

#### 缺口

- 无受控宿主受理或盘故障验收
  **影响**：可能缺文字、重复或图片
  **进一步探讨**：用已授权测试会话观察停机重连与真实受理

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 哪些传送与源数据需要单独治理？

**研究主题**：工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

普通自动出站有试运行开关。人工测试会真实送外部，空间动作等另有治理路径，普通试运行不能代表全部外部动作已关闭。宿主管理与入站接收采用不同保护，需核实际网络范围；新队列保留部分消息文本及发送者信息，停用不表明历史队列已清空。图片根、图片过滤与参与者授权仍应分开核，当前源码不能证明安全隔离。

#### 证据与依据

**依据 1 · 源码核查**：[lib/host.js:1770-1779](https://github.com/Yuuyuko-uu/dsh-qq-link/blob/61a859a861eee8ae639f70246efaada1d1b68172/lib/host.js#L1770-L1779)

普通自动发送试运行隔离

<details>
<summary>查看原文（10行）</summary>

```text
    const 图标 = 几张 ? `（还有 ${几张} 张图）` : ''
    const 净文 = String(抠过.净文字 || '')
    if (配置.试运行) {
      return 记账(`试运行：本来要发到 QQ →「${净文.slice(0, 40)}${净文.length > 40 ? '…' : ''}」${图标}`)
    }
    const 结果 = await 发到QQ(配置, 待发文字, 图们, 方向, 艾特)
    const 全过 = 结果.length > 0 && 结果.every((r) => r.ok)
    if (结果.length === 0) {
      记账('这一边（' + (方向 || '私聊+群') + '）没开或没填号，或者这轮既没有文字也没有图（而且图都没转成）：没地方发')
      return
```

</details>

**依据 2 · 源码核查**：[lib/host.js:2312-2326](https://github.com/Yuuyuko-uu/dsh-qq-link/blob/61a859a861eee8ae639f70246efaada1d1b68172/lib/host.js#L2312-L2326)

管理路由默认保护与独立入站

<details>
<summary>查看原文（15行）</summary>

```text
      ctx.webServer.register({
        kind: 'exact',
        path: 路径,
        handler: async (req, res) => {
          try {
            // ⭐ 1.5.0：管理类接口默认只认本人；
            //   `/receive` 是「外面往插件里推消息」的数据口，不走这道门（不然接不进来）
            const 跑 = 选项.公开 ? handler : 只认本人(handler)
            await 跑(req, res)
          } catch (error) {
            回(res, { ok: false, 说: String((error && error.message) || error) })
          }
        },
      }),
    )
```

</details>

**依据 3 · 源码核查**：[lib/host.js:1365-1392](https://github.com/Yuuyuko-uu/dsh-qq-link/blob/61a859a861eee8ae639f70246efaada1d1b68172/lib/host.js#L1365-L1392)

队列存盘与返回结果、保留边界

<details>
<summary>查看原文（28行）</summary>

```text
  const 存排队 = (队列) => {
    try {
      writeFileSync(排队文件, JSON.stringify(队列, null, 2), 'utf8')
      return true
    } catch (error) {
      return false
    }
  }
  // 入队：去重、按上限和保留时长收尾
  const 排队放入 = (项) => {
    const 配置 = 读配置()
    if (配置.排队不丢 === false) return false
    const 队列 = 读排队()
    if (队列.some((x) => x && String(x.message_id) === String(项.message_id))) return false
    队列.push(项)
    const 上限 = Math.max(1, Number(配置.排队上限) || 50)
    const 留时 = Math.max(1, Number(配置.排队保留小时) || 24) * 3600 * 1000
    const 现 = Date.now()
    let 收 = 队列.filter((x) => x && 现 - Number(x.收到 || 0) < 留时)
    const 丢旧 = 收.length - 上限
    if (丢旧 > 0) {
      收 = 收.slice(丢旧)
      记账('排队满了（上限 ' + 上限 + ' 条），丢掉最旧的 ' + 丢旧 + ' 条')
    }
    存排队(收)
    记账('会话没活着，这条先排队（待投 ' + 收.length + ' 条）')
    return true
  }
```

</details>

**依据 4 · 源码核查**：[lib/host.js:4104-4138](https://github.com/Yuuyuko-uu/dsh-qq-link/blob/61a859a861eee8ae639f70246efaada1d1b68172/lib/host.js#L4104-L4138)

正常水位和队列确认、图片降级

<details>
<summary>查看原文（35行）</summary>

```text
        const 结果 = await 转入一条(文字, 一批.图们, 一批.ids[0], 行, 是群行 ? null : 一批.发送者, 一批.点名, 信号, () => {
          for (const id of 一批.ids) 已转消息.add(id)
          上次 = Math.max(上次, 一批.末时 || 一批.末 || 上次)
          存水位({ 键: 键2, 时间: 上次, ids: 一批.ids })
          if (是群行) 记一发(键2)
        })
        if (信号.aborted) return false
        if (结果 && 结果.ok) return true
        // ⭐ 1.6.7（issue #41）：「会话没活着」不再丢 —— 排进队列，等它活过来补投。
        //   以前这里返回 false，下一跳重试，直到超过补投窗口就被当旧消息永久丢掉。
        const 没活着 = !结果 || /没活着|先把它打开/.test(String((结果 && 结果.说) || ''))
        if (没活着 && 配置.排队不丢 !== false) {
          const 带图 = 一批.图们 && 一批.图们.length
            ? 文字 + String.fromCharCode(10) + '（这条当时还带了 ' + 一批.图们.length + ' 张图，排队补投时图片没保留）'
            : 文字
          const 放了 = 排队放入({
            message_id: 一批.ids[0] || ('q' + Date.now()),
            ids: 一批.ids,
            会话: 会话键(行.会话),
            文字: 带图,
            发送者: 一批.发送者 || null,
            群: Boolean(是群行),
            号码: Number(行.号码) || 0,
            收到: Date.now(),
            时间: Number(一批.末时 || 一批.末) || Math.floor(Date.now() / 1000),
          })
          if (放了) {
            // 已经接下来了（排进队列）—— 该推进水位、标记已转，别再让下一跳重试
            for (const id of 一批.ids) 已转消息.add(id)
            上次 = Math.max(上次, 一批.末时 || 一批.末 || 上次)
            上次时间.set(键2, 上次)
            存水位({ 键: 键2, 时间: 上次, ids: 一批.ids })
            return true
          }
        }
```

</details>

#### 缺口

- 无真实 OneBot 权限、队列清理和媒体验收
  **影响**：参与者数据和多个出站可能需要独立许可
  **进一步探讨**：只在获授权私聊用公开样本，验默认、日志和留存

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样以一个私聊任务判断收益和停止条件？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

经常在获授权 QQ 私聊转交问题的操作者可先观察一个无敏样本。相较手工转贴，桥把消息转至绑定会话，并在特定会话未就绪时尝试存盘补投。错会话、重复、确认未知、图片不全或正文留存超出预期时停用，逐端核对并回手工。建议仅按成功受理及实际收件分开记录。

#### 证据与依据

**依据 1 · 源码核查**：[lib/host.js:1365-1392](https://github.com/Yuuyuko-uu/dsh-qq-link/blob/61a859a861eee8ae639f70246efaada1d1b68172/lib/host.js#L1365-L1392)

队列存盘与返回结果、保留边界

<details>
<summary>查看原文（28行）</summary>

```text
  const 存排队 = (队列) => {
    try {
      writeFileSync(排队文件, JSON.stringify(队列, null, 2), 'utf8')
      return true
    } catch (error) {
      return false
    }
  }
  // 入队：去重、按上限和保留时长收尾
  const 排队放入 = (项) => {
    const 配置 = 读配置()
    if (配置.排队不丢 === false) return false
    const 队列 = 读排队()
    if (队列.some((x) => x && String(x.message_id) === String(项.message_id))) return false
    队列.push(项)
    const 上限 = Math.max(1, Number(配置.排队上限) || 50)
    const 留时 = Math.max(1, Number(配置.排队保留小时) || 24) * 3600 * 1000
    const 现 = Date.now()
    let 收 = 队列.filter((x) => x && 现 - Number(x.收到 || 0) < 留时)
    const 丢旧 = 收.length - 上限
    if (丢旧 > 0) {
      收 = 收.slice(丢旧)
      记账('排队满了（上限 ' + 上限 + ' 条），丢掉最旧的 ' + 丢旧 + ' 条')
    }
    存排队(收)
    记账('会话没活着，这条先排队（待投 ' + 收.length + ' 条）')
    return true
  }
```

</details>

**依据 2 · 源码核查**：[lib/host.js:3981-4014](https://github.com/Yuuyuko-uu/dsh-qq-link/blob/61a859a861eee8ae639f70246efaada1d1b68172/lib/host.js#L3981-L4014)

宿主恢复后补投及保留

<details>
<summary>查看原文（34行）</summary>

```text
    try {
      const 队列 = 读排队()
      if (队列.length) {
        const 还留 = []
        let 投了 = 0
        for (const 项 of 队列) {
          if (信号.aborted) { 还留.push(项); continue }
          const 那行 = (读配置().绑定 || []).find((b) => 会话键(b.会话) === String(项.会话 || '')) || null
          if (!那行 || 那行.开 === false) { 还留.push(项); continue }
          const 活 = 找agent(项.会话)
          if (!活) { 还留.push(项); continue }
          try {
            const 回 = await 转入一条(String(项.文字 || ''), [], 项.message_id || '', 那行,
              { 昵称: String((项.发送者 && 项.发送者.昵称) || ''), 号码: Number((项.发送者 && 项.发送者.号码) || 0) },
              false, 信号, null)
            if (回 && 回.ok) {
              投了++
              排队删掉(项.message_id)
              记账('排队补投成功（' + 短id(项.会话) + '，还剩 ' + Math.max(0, 队列.length - 投了) + ' 条）')
            } else if (/没活着|先把它打开/.test(String((回 && 回.说) || ''))) {
              还留.push(项)
            } else {
              还留.push(项)
              记账('排队补投没成功：' + String((回 && 回.说) || '原因不明'))
            }
          } catch (error) {
            还留.push(项)
            记账('排队补投抛错：' + String((error && error.message) || error))
          }
        }
        if (投了) 存排队(还留)
      }
    } catch (error) {
      记账('补投排队消息时出错：' + String((error && error.message) || error))
```

</details>

**依据 3 · 源码核查**：[lib/host.js:4104-4138](https://github.com/Yuuyuko-uu/dsh-qq-link/blob/61a859a861eee8ae639f70246efaada1d1b68172/lib/host.js#L4104-L4138)

正常水位和队列确认、图片降级

<details>
<summary>查看原文（35行）</summary>

```text
        const 结果 = await 转入一条(文字, 一批.图们, 一批.ids[0], 行, 是群行 ? null : 一批.发送者, 一批.点名, 信号, () => {
          for (const id of 一批.ids) 已转消息.add(id)
          上次 = Math.max(上次, 一批.末时 || 一批.末 || 上次)
          存水位({ 键: 键2, 时间: 上次, ids: 一批.ids })
          if (是群行) 记一发(键2)
        })
        if (信号.aborted) return false
        if (结果 && 结果.ok) return true
        // ⭐ 1.6.7（issue #41）：「会话没活着」不再丢 —— 排进队列，等它活过来补投。
        //   以前这里返回 false，下一跳重试，直到超过补投窗口就被当旧消息永久丢掉。
        const 没活着 = !结果 || /没活着|先把它打开/.test(String((结果 && 结果.说) || ''))
        if (没活着 && 配置.排队不丢 !== false) {
          const 带图 = 一批.图们 && 一批.图们.length
            ? 文字 + String.fromCharCode(10) + '（这条当时还带了 ' + 一批.图们.length + ' 张图，排队补投时图片没保留）'
            : 文字
          const 放了 = 排队放入({
            message_id: 一批.ids[0] || ('q' + Date.now()),
            ids: 一批.ids,
            会话: 会话键(行.会话),
            文字: 带图,
            发送者: 一批.发送者 || null,
            群: Boolean(是群行),
            号码: Number(行.号码) || 0,
            收到: Date.now(),
            时间: Number(一批.末时 || 一批.末) || Math.floor(Date.now() / 1000),
          })
          if (放了) {
            // 已经接下来了（排进队列）—— 该推进水位、标记已转，别再让下一跳重试
            for (const id of 一批.ids) 已转消息.add(id)
            上次 = Math.max(上次, 一批.末时 || 一批.末 || 上次)
            上次时间.set(键2, 上次)
            存水位({ 键: 键2, 时间: 上次, ids: 一批.ids })
            return true
          }
        }
```

</details>

**依据 4 · 源码核查**：[lib/host.js:1770-1779](https://github.com/Yuuyuko-uu/dsh-qq-link/blob/61a859a861eee8ae639f70246efaada1d1b68172/lib/host.js#L1770-L1779)

普通自动发送试运行隔离

<details>
<summary>查看原文（10行）</summary>

```text
    const 图标 = 几张 ? `（还有 ${几张} 张图）` : ''
    const 净文 = String(抠过.净文字 || '')
    if (配置.试运行) {
      return 记账(`试运行：本来要发到 QQ →「${净文.slice(0, 40)}${净文.length > 40 ? '…' : ''}」${图标}`)
    }
    const 结果 = await 发到QQ(配置, 待发文字, 图们, 方向, 艾特)
    const 全过 = 结果.length > 0 && 结果.every((r) => r.ok)
    if (结果.length === 0) {
      记账('这一边（' + (方向 || '私聊+群') + '）没开或没填号，或者这轮既没有文字也没有图（而且图都没转成）：没地方发')
      return
```

</details>

#### 缺口

- 无完整私聊对照、投入或退出记录
  **影响**：无法用宿主受理估计最终成功
  **进一步探讨**：经授权场景比较两端结果和恢复

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
