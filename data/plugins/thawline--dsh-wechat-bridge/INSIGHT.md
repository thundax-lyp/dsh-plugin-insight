# DSH WeChat Bridge

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[ebacf9c](https://github.com/thawline/dsh-wechat-bridge/tree/ebacf9cce7c4d8cb65b44ec4e43fdc6b4ac4712f)

<!-- BEGIN META -->
[![GitHub ★ 40](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=40&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/thawline/dsh-wechat-bridge) [![npm 30d 620](https://img.shields.io/static/v1?label=npm+30d&message=620&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-wechat-bridge) [![最新发布 2026-08-14](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-14&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-wechat-bridge)
<!-- END META -->

> **功能**：将微信对话接入 DSH，提供入站名单和外部轮次工具限制。

> **亮点**：入站名单可在转入会话前筛选联系人。[Q01](#research-q01)

> **主要限制**：空名单不限制来信，外部轮次控制覆盖面仍待验证。[Q02](#research-q02)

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
  - [Q01 · 如何限定测试会话？](#detail-section-11)
  - [Q02 · 怎样判断外部消息的工具边界？](#detail-section-12)
  - [Q03 · 怎样核对停止与退出？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已获沟通双方授权且需要限定参与人的消息转接。[Q01](#research-q01)

人工转交可逐条筛选，操作较多。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 名单 | 限定转入 | 空名单不限制 |
| 停止 | 请求结束 | 需核实退出 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 宿主 | 必需 | 接入会话 | 无法工作 |
| 授权和隔离环境 | 采用前提 | 保护参与人 | 暂缓接入 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 管理者核实授权 | 范围明确 |
| 检查 | 核对名单与会话 | 有疑虑保持停用 |
| 退出 | 确认进程状态 | 核对留存 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 独立环境 | 整理授权 | 工时未知 |
| 持续使用 | 本机资源 | 复核名单 | 频率未知 |
| 失败恢复 | 消息留存 | 核实退出 | 已转交难撤 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 参与者 | 名单判断 | 真实隔离 |
| 停止 | 发出请求 | 进程退出 |

> **思考**：空名单不限制来信，外部轮次控制覆盖面仍待验证。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：入站名单可在转入会话前筛选联系人。[Q01](#research-q01)

轮次结束会移除标记。

<a id="detail-section-5"></a>

### 1.4 主要限制

空名单不限制来信，外部轮次控制覆盖面仍待验证。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

保持停用至授权和退出均可核实。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持上述流程，实际效果和投入尚待验证。

- 已检查：作者 README、包清单、源码路径 lib/client.js、lib/host.js、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅对当前版本作静态分析。
- 下一步：在授权测试环境逐次核对实际退出与界面反馈。

**分析版本**

- **仓库**：[thawline/dsh-wechat-bridge](https://github.com/thawline/dsh-wechat-bridge)
- **版本号**：1.4.0（[固定提交 ebacf9c](https://github.com/thawline/dsh-wechat-bridge/tree/ebacf9cce7c4d8cb65b44ec4e43fdc6b4ac4712f)）
- **版本日期**：2026-11-05（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

单列实际退出确认或能减少误认为已停的情况。[Q03](#research-q03)

在授权测试环境逐次核对实际退出与界面反馈。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 2 | 386 | 328 | 28 | — |
| .md | source | 2 | 280 | — | — | 4733 |
| .js | source | 3 | 2539 | 2193 | 171 | — |

</details>

**活跃度**

[![Issue 未关闭 6](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=6&color=737b86&logo=github)](https://github.com/thawline/dsh-wechat-bridge/issues?q=is%3Aissue+is%3Aopen)

暂未获取：近30天新建、近30天关闭。

统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：微信桥接怎样限定参与者并核实停止？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 如何限定测试会话？

**研究主题**：场景与需求、贡献与相对优势、功能与机制、依赖、兼容与流程

#### 完整回答

在沟通双方均授权的情况下，管理者可从设置页指定入站名单，宿主在转入前判定。默认名单为空时不据此筛选，指定主人另有放行规则。因此应先核实授权人员与目的会话，再评估连接；仅有设置页或名单字段无法说明范围已经收紧。

#### 证据与依据

**依据 1 · 源码核查**：[lib/client.js:668-680](https://github.com/thawline/dsh-wechat-bridge/blob/ebacf9cce7c4d8cb65b44ec4e43fdc6b4ac4712f/lib/client.js#L668-L680)

名单输入。

<details>
<summary>查看原文（13行）</summary>

```text
            h('span', { style: S.lab }, '入站白名单'),
            h('input', {
              style: { ...S.input, width: 380 },
              value: (配置.入站白名单 || []).join(', '),
              placeholder: '留空 = 谁都能发进来；填了只放行名单里的（wxid 或昵称，逗号分隔）',
              onChange: (e) =>
                改配置({
                  入站白名单: e.target.value
                    .split(/[,，]/)
                    .map((s) => s.trim())
                    .filter(Boolean),
                }),
            }),
```

</details>

**依据 2 · 源码核查**：[lib/host.js:85-88](https://github.com/thawline/dsh-wechat-bridge/blob/ebacf9cce7c4d8cb65b44ec4e43fdc6b4ac4712f/lib/host.js#L85-L88)

默认值。

```text
  /** 只有主人能让它动电脑；外人只能聊天（工具会被硬拦） */
  外人只能聊天: true,
  /** 入站白名单：空 = 谁都能发进来；填了只有名单里的人能触发一轮（主人永远放行） */
  入站白名单: [],
```

**依据 3 · 源码核查**：[lib/host.js:581-591](https://github.com/thawline/dsh-wechat-bridge/blob/ebacf9cce7c4d8cb65b44ec4e43fdc6b4ac4712f/lib/host.js#L581-L591)

入站决定。

<details>
<summary>查看原文（11行）</summary>

```text
    // 入站白名单：空 = 谁都能进（默认）；填了只放行名单里的（主人永远放行，不用写进来）
    const 白名单 = 配置.入站白名单 || []
    if (白名单.length) {
      const 来id = String((来 && (来.senderId || 来.sender_id)) || '').trim()
      const 来名 = String((来 && (来.sender || 来.nickname)) || '').trim()
      const 放行 =
        是主人(来id, 来名) || (来id && 白名单.includes(来id)) || (来名 && 白名单.includes(来名))
      if (!放行) {
        记账(`入站白名单拦下一条（${聊天} / ${来名 || 来id || '?'}）：没转进去`)
        return { ok: false, 说: '这个发送者不在入站白名单里 —— 没有转进 DSH' }
      }
```

</details>

**依据 4 · 源码核查**：[package.json:21-30](https://github.com/thawline/dsh-wechat-bridge/blob/ebacf9cce7c4d8cb65b44ec4e43fdc6b4ac4712f/package.json#L21-L30)

宿主与客户端声明。

<details>
<summary>查看原文（10行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "inject": [
        "slots"
      ],
      "external": [
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 怎样判断外部消息的工具边界？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

插件记录外部参与者对应的轮次，工具执行前有拒绝处理，轮次结束移除标记。该证据只支持存在应用层控制，不能确认所有宿主和并发场景都受同样限制。授权聊天也不意味着可以共享工作目录或历史对话，应以独立低权限环境和独立会话为采用前提。

#### 证据与依据

**依据 1 · 源码核查**：[lib/host.js:465-480](https://github.com/thawline/dsh-wechat-bridge/blob/ebacf9cce7c4d8cb65b44ec4e43fdc6b4ac4712f/lib/host.js#L465-L480)

工具限制。

<details>
<summary>查看原文（16行）</summary>

```text
  /** 给这间会话的 agent 挂一个工具闸：外人轮里任何工具调用都被拒。 */
  const 挂工具闸 = (agent, 键) => {
    if (!agent || !键 || 挂了工具闸.has(键)) return
    try {
      const 工具 = agent.ctx && agent.ctx.tools
      if (!工具 || typeof 工具.guard !== 'function') {
        记账('这层宿主没有 tools.guard —— 外人只能聊天这条挡不住，自己留神')
        return
      }
      const off = 工具.guard(() => {
        if (外人轮.has(键)) {
          return '这一轮是从微信转进来的，说话的人不是你主人 —— 只能聊天，不能调用任何工具（不能跑命令、不能读写文件、不能改设置）。'
        }
        return undefined
      })
      挂了工具闸.add(键)
```

</details>

**依据 2 · 源码核查**：[lib/host.js:656-663](https://github.com/thawline/dsh-wechat-bridge/blob/ebacf9cce7c4d8cb65b44ec4e43fdc6b4ac4712f/lib/host.js#L656-L663)

轮次登记。

```text
    const 键 = 会话键(目标)
    挂工具闸(agent, 键)
    if (配置.外人只能聊天 && !主人说的) {
      外人轮.set(键, Date.now())
    } else {
      外人轮.delete(键)
    }

```

**依据 3 · 源码核查**：[lib/host.js:810-814](https://github.com/thawline/dsh-wechat-bridge/blob/ebacf9cce7c4d8cb65b44ec4e43fdc6b4ac4712f/lib/host.js#L810-L814)

释放标记。

```text
      上一轮们.set(键, 空轮())
      当前说话人.delete(键)
      外人轮.delete(键)      // 这一轮完了，工具闸抬起来
      if (已发轮.size > 300) {
        const 全 = [...已发轮]
```

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样核对停止与退出？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

停止入口尝试终止子进程，随后清空引用并回复成功，未在此处等待退出。应通过独立进程状态及最后一条已授权测试消息核对，再处理留存。可比较只显示停止与另列退出确认时的误判次数和排查时间。无法核实进程或授权范围时保持停用。

#### 证据与依据

**依据 1 · 源码核查**：[lib/host.js:1101-1112](https://github.com/thawline/dsh-wechat-bridge/blob/ebacf9cce7c4d8cb65b44ec4e43fdc6b4ac4712f/lib/host.js#L1101-L1112)

停止与状态。

<details>
<summary>查看原文（12行）</summary>

```text
  const 停止桥接 = () => {
    if (!桥进程) return { ok: false, 说: '桥接没在跑' }
    try {
      桥进程.kill()
    } catch (error) {}
    桥进程 = null
    记账('桥接已停止')
    return { ok: true, 说: '停了' }
  }

  const 桥状态 = () => ({
    venv就绪: venv就绪(),
```

</details>

**依据 2 · 源码核查**：[lib/host.js:1356-1359](https://github.com/thawline/dsh-wechat-bridge/blob/ebacf9cce7c4d8cb65b44ec4e43fdc6b4ac4712f/lib/host.js#L1356-L1359)

停止入口。

```text
  路线(`${路由前缀}/bridge/stop`, async (req, res) => {
    await 读体(req)
    return 回(res, 停止桥接())
  })
```

#### 缺口

- 没有进程退出和消息留存实测。
  **影响**：不能确认完整停用。
  **进一步探讨**：在授权测试环境逐次核对实际退出与界面反馈。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
