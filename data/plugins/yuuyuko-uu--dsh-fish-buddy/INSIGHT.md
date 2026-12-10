# 鱼搭子

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[f4a873e](https://github.com/Yuuyuko-uu/dsh-fish-buddy/tree/f4a873efd1e103facf656bc9dd3985d6d010f315)

<!-- BEGIN META -->
[![GitHub ★ 84](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=84&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Yuuyuko-uu/dsh-fish-buddy) [![npm 30d 7,678](https://img.shields.io/static/v1?label=npm+30d&message=7%2C678&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-fish-buddy) [![最新发布 2026-11-25](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-25&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-fish-buddy)
<!-- END META -->

> **功能**：连接 Windows 桌面挂件与绑定的 DeepSeek Harness 会话，传入语音文字和截图，并将回复送回挂件。

> **亮点**：[Q01](#research-q01) 同一桥接把文字与画面送给宿主，并让结果回到桌面挂件。[Q02](#research-q02) 在整轮回传之外具备逐句呈现的实现。

> **主要限制**：[Q02](#research-q02) 绑定会话的手输响应也可能回传，输入与回传各自受不同条件控制。[Q03](#research-q03) 截图可能先于发送校验落盘，HTTP 成功与模型实际看到画面也可分离。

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
  - [Q01 · 想边看桌面内容边跟同一个 DSH 会话说话，使用者少做了哪一步？](#detail-section-11)
  - [Q02 · 挂件在什么情况下说出绑定会话的回复，流式模式损失了哪些保证？](#detail-section-12)
  - [Q03 · 截图和字幕经过哪些生命周期，关闭输入或收到成功回执后还需检查什么？](#detail-section-13)
  - [Q04 · 何时值得试，怎么判断更快的回话是否真的改善陪看体验？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已有 DSH 会话的 Windows 用户可一边看桌面内容，一边把识别文字和相关画面送入会话，并从挂件看答复。

系统听写或键盘输入文字，手工截图后在 DSH 附上，最后直接在会话中读内容。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 消息桥接 | 输入文本进入目标会话 | 目标代理已打开 |
| 画面关联 | 与文字一起送出实时或积累画面 | 需要 attachment 服务并验证实际交付 |
| 整轮和逐句回话 | 呈现绑定会话的文字回复 | 配置回调，当前会话发起方不限 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 声明兼容的 DSH、agents、webServer | 是 | 挂接会话和设置 | Host 无法完成相应接线 |
| 已打开的绑定代理、桌面挂件和回调 | 双向使用是 | 采集并呈现回复 | 会话找不到或挂件收不到回话 |
| attachments 服务 | 发图时是 | 生成真正的图片块 | 回执与实际宿主结果需分别核对 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户绑定隔离会话并确认回调 | 核对目标和实际接收方 |
| 输入 | 用合成图片和文字各提交一次 | 检查是正确会话收到附件 |
| 回应 | 分别用整轮或逐句回传 | 检查缺句、回调故障与实际关闭 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 桌面运行和识别模型存储 | 安装两份软件，配会话与回调 | 实际准备时间未测 |
| 持续 | 每轮模型、上下文与图像可能计费 | 复核自动触发和截图留存 | 仅有作者个例 |
| 恢复 | 重试与清理占用资源 | 排查端口、附件服务及回调 | 完整卸载与数据清除尚未验收 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 少切窗口 | 文字与画面可进入已打开会话，回复可回挂件 | 实际节省时间和次数 |
| 更早看到回复 | 按句模式可在结束事件前派发 | 首个有效句延迟和缺句 |
| 控制资源 | 可选择截图暂存、按次数与天数清理 | 供应商账单与全部副本的生命周期 |

> **思考**：[Q02](#research-q02) 绑定会话的手输响应也可能回传，输入与回传各自受不同条件控制。[Q03](#research-q03) 截图可能先于发送校验落盘，HTTP 成功与模型实际看到画面也可分离。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 同一桥接把文字与画面送给宿主，并让结果回到桌面挂件。[Q02](#research-q02) 在整轮回传之外具备逐句呈现的实现。

[Q02](#research-q02) 完成事件与流增量采用独立控制，回调静默窗口隔离短期故障但无重投。[Q03](#research-q03) 图片持久化、队列和发送结果各有不同状态。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 绑定会话的手输响应也可能回传，输入与回传各自受不同条件控制。[Q03](#research-q03) 截图可能先于发送校验落盘，HTTP 成功与模型实际看到画面也可分离。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先比手动流程、默认整轮与按句模式；[Q03](#research-q03) 输入开关之外，确认去除绑定和回调后相关端口及挂件状态。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码覆盖挂载、文字和附件发送、绑定会话回传及故障边界。固定宿主配合独立挂件的效果和费用未测。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、lib/client.js、lib/host.js、README.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：覆盖固定根包的 DSH Host、设置区以及独立挂件接口关系。本轮不运行 DSH 和桌面软件，也未全面审计识别模型或安装程序。
- 下一步：[Q04](#research-q04) 固定宿主和模型，用合成截图对照输入、挂件回话、取消和重连，记录模型次数及结果。

**分析版本**

- **仓库**：[Yuuyuko-uu/dsh-fish-buddy](https://github.com/Yuuyuko-uu/dsh-fish-buddy)
- **版本号**：0.9.4（[固定提交 f4a873e](https://github.com/Yuuyuko-uu/dsh-fish-buddy/tree/f4a873efd1e103facf656bc9dd3985d6d010f315)）
- **版本日期**：2026-12-08（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 对同一段合成素材比较整轮与逐句反馈，检验是否在不丢关键句的情况下缩短首个有效回话。

[Q04](#research-q04) 固定宿主和模型，用合成截图对照输入、挂件回话、取消和重连，记录模型次数及结果。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 2 | 2462 | — | — | 41719 |
| .js | source | 2 | 2725 | 2189 | 451 | — |
| .mjs | test | 4 | 758 | 598 | 83 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Yuuyuko-uu/dsh-fish-buddy/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 5](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=5&color=737b86&logo=github)](https://github.com/Yuuyuko-uu/dsh-fish-buddy/issues?q=is%3Aissue+created%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z) [![近30天关闭 6](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=6&color=737b86&logo=github)](https://github.com/Yuuyuko-uu/dsh-fish-buddy/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：桌面挂件和 DSH 插件之间的接线如何改变陪看与语音聊天？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 想边看桌面内容边跟同一个 DSH 会话说话，使用者少做了哪一步？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

在 Windows 桌面使用挂件且已有 DSH 会话的用户，可以在不切到 DSH 输入框的情况下说话、发送画面并在挂件上看回复。原流程是手输或用系统听写，再单独选择截图、提交并回到会话看结果。合格结果应同时满足选定会话收到正确文字和画面、挂件显示适合朗读的回复。若只需要偶尔把一句话变成文本，系统听写更直接。

补丁按根包名装入 Host，客户端在 DSH 设置区提供会话等配置。单独分发的 Python 挂件负责采集和呈现。插件在收到文字后检查总开关，解析这次指定的目标或绑定目标，查宿主已打开的代理，再用 user 角色的 followup 提交。未绑定、代理不存在和异步提交报错有显式失败结果。宿主持久化记录的尝试有独立分支。回复方向另由宿主会话事件与回调驱动，因此这条连接覆盖输入和输出两个方向。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:1-22](https://github.com/Yuuyuko-uu/dsh-fish-buddy/blob/f4a873efd1e103facf656bc9dd3985d6d010f315/package.json#L1-L22)

根清单描述功能并导出两个 DSH 入口。

<details>
<summary>查看原文（22行）</summary>

```text
{
  "name": "dsh-fish-buddy",
  "version": "0.9.4",
  "description": "鱼搭子 · DSH 这半边：桌面小挂件说的话送进你绑定的会话，她的回话再递回挂件。挂件是独立程序，这里只负责接线。",
  "license": "SEE LICENSE IN LICENSE",
  "type": "module",
  "keywords": [
    "deepseek-harness",
    "dsh-plugin",
    "companion",
    "voice",
    "call"
  ],
  "main": "lib/host.js",
  "exports": {
    ".": "./lib/host.js",
    "./client": "./lib/client.js",
    "./package.json": "./package.json",
    "./locale/*.json": "./locale/*.json",
    "./icon": "./icon.png"
  },
  "icon": "./icon.png",
```

</details>

**依据 2 · 源码核查**：[package.json:23-42](https://github.com/Yuuyuko-uu/dsh-fish-buddy/blob/f4a873efd1e103facf656bc9dd3985d6d010f315/package.json#L23-L42)

包文件与客户端服务声明，挂件目录不在 npm 白名单。

<details>
<summary>查看原文（20行）</summary>

```text
  "files": [
    "lib",
    "locale",
    "icon.png",
    "cordis.patch.yml",
    "README.md"
  ],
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
        "react"
      ]
    }
```

</details>

**依据 3 · 源码核查**：[cordis.patch.yml:7-9](https://github.com/Yuuyuko-uu/dsh-fish-buddy/blob/f4a873efd1e103facf656bc9dd3985d6d010f315/cordis.patch.yml#L7-L9)

根包名挂载。

```text
- insert:
    - id: fish-buddy
      name: 'dsh-fish-buddy'
```

**依据 4 · 源码核查**：[lib/client.js:544-552](https://github.com/Yuuyuko-uu/dsh-fish-buddy/blob/f4a873efd1e103facf656bc9dd3985d6d010f315/lib/client.js#L544-L552)

实际注册设置区。

```text
    function apply(ctx) {
      const slots = ctx.get('slots')
      if (slots === undefined) return
      slots.inject('settings.section', () =>
        slots.register(
          { name: 'settings.section', id: 'fish-buddy', order: 56, label: () => '鱼搭子' },
          Section,
        ),
      )
```

**依据 5 · 源码核查**：[lib/host.js:554-586](https://github.com/Yuuyuko-uu/dsh-fish-buddy/blob/f4a873efd1e103facf656bc9dd3985d6d010f315/lib/host.js#L554-L586)

目标解析、绑定状态、输入角色与发送结果。

<details>
<summary>查看原文（33行）</summary>

```text
  const 送进会话 = async (正文, 指定会话) => {
    const 配置 = 读配置()
    if (!配置.总开关) return { ok: false, 说: '总开关关着，没往里送' }
    const 目标 = String(指定会话 || 配置.会话 || '').trim()
    if (!目标) return { ok: false, 说: '还没绑定会话 —— 去 DSH 设置 → 鱼搭子 里选一间' }

    let agent
    try {
      agent = ctx.agents.get(目标)
      if (agent === undefined) agent = ctx.agents.get('session-' + 会话键(目标))
    } catch (error) {
      return { ok: false, 说: '找不到那间会话：' + 说(error) }
    }
    if (!agent) return { ok: false, 说: '那间会话没开着（DSH 里先把它打开一次）' }

    // ⭐ 0.2.8：以前写成「（挂件里说的话）」，电话里说的话也这么标，
    //   看着很怪 —— 那是在说话，不是「挂件在说话」。默认干脆不加；要加也只说「你说的」。
    const 文本 = 配置.带上来源 ? '（你说的）' + 正文 : 正文
    const 内容 = [{ type: 'text', text: 文本 }]
    try {
      // ⚠ 必须 await：followup 返回 Promise，不接住的话 reject 会变成未处理异常，把整个宿主带走
      await agent.followup({ id: randomUUID(), role: 'user', content: 内容, source: { kind: 'user' } })
    } catch (error) {
      return { ok: false, 说: '塞进去失败了：' + 说(error) }
    }

    状态.送出条数 += 1
    try {
      const 会话服务 = 取服务('sessions')
      if (会话服务 && typeof 会话服务.flush === 'function') await 会话服务.flush(agent.session)
    } catch (error) {}
    记账('挂件说的话送进会话了：' + 正文.slice(0, 40) + (正文.length > 40 ? '…' : ''))
    return { ok: true, 说: '送进去了' }
```

</details>

**依据 6 · 作者声明**：[README.md:3-17](https://github.com/Yuuyuko-uu/dsh-fish-buddy/blob/f4a873efd1e103facf656bc9dd3985d6d010f315/README.md#L3-L17)

作者区分桌面进程与插件分发。

<details>
<summary>查看原文（15行）</summary>

```text
桌面上一只小鲸鱼挂件 + 一个 DSH 插件。挂件负责听、看、说（语音、陪看字幕、游戏弹幕、截图），
插件负责把它和你绑定的一间会话接起来 —— 挂件说的话进那间会话，那边的回话再递回挂件。

这个仓库里**两半都在**：

| 目录 | 是什么 |
|---|---|
| `app/` | 桌面挂件（Python + tkinter，打包成单文件 exe） |
| `lib/` | DSH 插件（宿主半边 + 设置页） |
| `tests/` | 插件与程序的测试 |

> ⚠️ **两套版本号，别混**：`app/` 是挂件程序，`lib/` 是 DSH 插件，各自独立涨（不是同一个数）。
> - 当前是多少：看 `app/version.py` 和 `package.json`（README 里**故意不写死**，免得每发一版改一次）
> - 改了什么：看 `CHANGELOG.md`，条目开头会写「程序」还是「插件」
> - 下载：看 [Releases](https://github.com/Yuuyuko-uu/dsh-fish-buddy/releases)（exe 的资产名带版本号）
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 挂件在什么情况下说出绑定会话的回复，流式模式损失了哪些保证？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

默认整轮模式对当前绑定会话保留最后一段有内容的助手消息，轮次需正常完成且轮号匹配，通过去重判断后才发出。作者的协议说明仍称只回传挂件发起的轮次，当前事件逻辑不按轮次发起者过滤，绑定会话里直接打字的完整回合也可能被转发。纯图片或洗去格式后余下空文本的结果不会出声。回调缺失时跳过，失败时进入 30 秒静默窗口，没有可靠重投保证。回调目的地取配置，审查需覆盖绑定会话的应答数据及真实接收方。

设置可以切换为按句回传，按顺序排队等轻量文本增量并在段落边界释放余句，结束时免发整轮以避免重复。该分支在最终状态之前即可发出内容，整轮流中的部分文字可能先被听到。代码块标记依赖单个增量中出现完整围栏，跨增量分割时过滤效果需要实测。回调 fetch 没有同处的中止超时，慢接收端可能拖延队列。配置总开关在输入通道检查，回传函数和所检视的事件监听未发现在此开关上做对称停发。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:114-122](https://github.com/Yuuyuko-uu/dsh-fish-buddy/blob/f4a873efd1e103facf656bc9dd3985d6d010f315/README.md#L114-L122)

作者称只递挂件发起的回合。

````text
**DSH → 挂件**

```
POST <设置页里填的回调地址>      {"text": "她那句", "session": "session-xxx"}
GET  http://127.0.0.1:8778/hands/devices    → {"ok": true, "设备": [...], "版本": "<挂件版本>"}
```

- **只递「挂件叫起来的那一轮」**：你自己在 DSH 里聊的，不会往挂件推
- 回调没填就什么都不发（不会报错）
````

**依据 2 · 源码核查**：[lib/host.js:592-613](https://github.com/Yuuyuko-uu/dsh-fish-buddy/blob/f4a873efd1e103facf656bc9dd3985d6d010f315/lib/host.js#L592-L613)

回调地址、清洗、失败静默和发送参数。

<details>
<summary>查看原文（22行）</summary>

```text
  const 递回 = async (文本) => {
    const 配置 = 读配置()
    if (!配置.回调) return { ok: false, 说: '没配回调地址（设置页里填）' }
    if (现在() < 递回静音到) return { ok: false, 说: '挂件刚才没接住，过一会儿再试' }
    // ⭐ 0.9.4：markdown 原文会一路画到气泡上（满屏星号和换行），先洗成纯文字
    const 净 = 洗一遍(文本)
    if (!净) return { ok: false, 说: '洗完没剩下字' }
    try {
      const r = await fetch(配置.回调, {
        method: 'POST',
        headers: { 'content-type': 'application/json' },
        body: JSON.stringify({ text: 净, session: 配置.会话 }),
      })
      if (!r.ok) throw new Error('HTTP ' + r.status)
      递回静音到 = 0
      状态.递回条数 += 1
      return { ok: true, 说: '递回去了' }
    } catch (error) {
      递回静音到 = 现在() + 30000
      记账('回话没递到挂件：' + 说(error))
      return { ok: false, 说: 说(error) }
    }
```

</details>

**依据 3 · 源码核查**：[lib/host.js:640-677](https://github.com/Yuuyuko-uu/dsh-fish-buddy/blob/f4a873efd1e103facf656bc9dd3985d6d010f315/lib/host.js#L640-L677)

绑定会话筛选、完成校验及对发起方无条件转发。

<details>
<summary>查看原文（38行）</summary>

```text
  const 解绑监听 = ctx.on('session/event', (session, event) => {
    const 键 = 会话键(session && session.id)
    const 配置 = 读配置()
    if (!键 || 键 !== 会话键(配置.会话)) return
    最近动静 = 现在()   // 有字幕在流 / 它在回话，都算「有动静」
    const 类型 = event && event.type
    const 数据 = (event && event.data) || {}

    if (类型 === 'assistant/message') {
      if (数据.interrupted) {
        本轮.delete(键)
        return
      }
      const 文 = String(取正文(数据.message) || '').trim()
      if (文) 本轮.set(键, { 轮号: 数据.turn, 文本: 文 })
      return
    }

    if (类型 === 'turn/end') {
      // ⭐ 0.0.9：这一轮真的结束了 → 把字幕游标推到本轮拼到的位置（下一轮只发新的）
      字幕这轮发完了(键)
      // ⭐ 1.0.3：**只要有一轮对话结束，就把「自己开口」的计时重开** ——
      //   说完话、它刚回完又到点自己说一句，会像"连着说"。从这一刻重新计时。
      上次搭话 = 现在()
      const 完成 = !!(数据.reason && 数据.reason.kind === 'completed')
      const 攒的 = 本轮.get(键)
      const 标记 = 键 + ':' + String(数据.turn)
      本轮.delete(键)
      if (!完成 || !攒的 || 攒的.轮号 !== 数据.turn || 已递.has(标记)) return
      已递.add(标记)
      if (已递.size > 500) 已递.clear()

      状态.最后回话 = { 会话: 配置.会话, 文本: 攒的.文本, 时: 现在() }
      // 这间会话绑着挂件：一轮说完就把最后那句递回去（气泡 / 弹幕都靠它）。
      // 不管这轮是谁起的头 —— 电话、它自己搭话、你在 DSH 里直接打字，都一样。
      // ⭐ 0.9.4：开了「一句话一条」时，这一轮的话**流式已经逐句递过了**，
      //   这里再发一遍整轮就会重复（挂件会先听一遍碎的、再听一遍整的）。
      if (!配置.一句话一条) void 递回(攒的.文本)
```

</details>

**依据 4 · 源码核查**：[lib/host.js:697-730](https://github.com/Yuuyuko-uu/dsh-fish-buddy/blob/f4a873efd1e103facf656bc9dd3985d6d010f315/lib/host.js#L697-L730)

串行排队、绑定过滤及流分段边界。

<details>
<summary>查看原文（34行）</summary>

```text
  const 流缓冲 = new Map()   // 会话键 → 还没成句的尾巴
  const 代码块里 = new Map() // 会话键 → true = 正在代码块里（这段不进气泡）
  let 流队列 = Promise.resolve()
  const 排队递回 = (文) => {
    const t = String(文 || '').trim()
    if (!t) return 流队列
    流队列 = 流队列.then(() => 递回(t)).catch(() => {})
    return 流队列
  }
  const 解绑流 = ctx.on('agent/assistant-stream', (payload) => {
    try {
      const 配置 = 读配置()
      if (!配置.一句话一条) return
      const 键 = 会话键(配置.会话)
      if (!键) return
      const 帧 = payload && payload.frame
      if (!帧) return
      if (会话键(帧会话(帧)) !== 键) return
      if (帧.type === 'start') {
        // ⚠ 0.9.3（实测）：以前这里直接 `流缓冲.delete` —— 一段回复被切成好几个
        //   assistant 消息时（工具调用前后各一段、或者长回复分段），前面攒着的半句
        //   会被**直接丢掉**，表现就是「它只说了最后一句」。先发掉残留再清。
        const 剩 = 流缓冲.get(键)
        流缓冲.delete(键)
        代码块里.delete(键)     // 新的一段，代码块状态重新算
        if (剩) void 排队递回(剩)
        return
      }
      if (帧.type === 'end') {
        const 剩 = 流缓冲.get(键)
        流缓冲.delete(键)
        代码块里.delete(键)
        if (剩) void 排队递回(剩)
        return
```

</details>

**依据 5 · 源码核查**：[lib/host.js:732-766](https://github.com/Yuuyuko-uu/dsh-fish-buddy/blob/f4a873efd1e103facf656bc9dd3985d6d010f315/lib/host.js#L732-L766)

检查围栏、切句及逐句派发。

<details>
<summary>查看原文（35行）</summary>

````text
      if (帧.type !== 'chunk') return
      const 块 = 帧.chunk
      if (!块 || 块.type !== 'text-delta' || !块.text) return
      // ⭐ 0.9.4：**代码块里的东西不进气泡**。
      //   代码没有句号，切句切不开；整块攒到「硬切」才断，塞进气泡就是一大坨
      //   没有标点的东西（实测：「（辅助）版本会连在一起」）。
      //   气泡是说话的，画不了代码 —— 直接跳过，只把代码块外面的正文攒下来。
      let 剩 = String(块.text)
      let 攒 = ''
      let 守 = 0
      while (剩.length && 守++ < 50) {
        const 在 = 代码块里.get(键) === true
        const i = 剩.indexOf('```')
        if (在) {
          if (i < 0) {
            剩 = ''
            break
          }
          代码块里.set(键, false)
          剩 = 剩.slice(i + 3)
        } else {
          if (i < 0) {
            攒 += 剩
            剩 = ''
            break
          }
          攒 += 剩.slice(0, i)
          代码块里.set(键, true)
          剩 = 剩.slice(i + 3)
        }
      }
      if (!攒) return
      const 切 = 切一句((流缓冲.get(键) || '') + 攒)
      流缓冲.set(键, 切.剩)
      for (const 句 of 切.出) void 排队递回(句)
````

</details>

#### 缺口

- 未运行实际 DSH 流、取消后恢复与回调端重连。
  **影响**：首句延迟、分块格式、中断外溢与故障下的缺句未验收。
  **进一步探讨**：用合成助手回复核对绑定会话的手输与挂件回合、取消、围栏拆分和回调重启。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 截图和字幕经过哪些生命周期，关闭输入或收到成功回执后还需检查什么？

**研究主题**：依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

宿主依赖 agents 与 webServer，Web 部分用 slots，发图需要可用的 attachments 服务。字幕走会话缓存与动态上下文，单条接收无需为每条触发模型；缓冲有上限。图片先写插件自己的目录，再按送图模式走即时请求、记入攒图或等待伴随其它对话。带图说话可请挂件将较早的两到三张图拼合，新图单发；失败退回单张。立即发图分支即便代理返回中文失败文字，也仍可能给外部程序 HTTP 200 和 ok:true，验收以目标会话实际出现合格图片为准。

入口绑定回环且独立于 Host Web 设置路由，实际应用需核实本机调用者边界。插件图默认保留 30 天、最多 800 张，范围是插件目录。关总开关会拦截后续发图或输入，但接收分支写图在发图检查前，清理和关闭接收需分开核对。字幕与截图交给宿主后，后续是否发往外部及保存位置取决于宿主和模型供应商。自动启动桌面挂件的默认选项与停止插件也应分别确认，宿主启动的是 detached 进程。

#### 证据与依据

**依据 1 · 源码核查**：[lib/host.js:35-54](https://github.com/Yuuyuko-uu/dsh-fish-buddy/blob/f4a873efd1e103facf656bc9dd3985d6d010f315/lib/host.js#L35-L54)

主要宿主服务、回环端口及默认开关。

<details>
<summary>查看原文（20行）</summary>

```text
//   其余（sessions / sessionTitle / timer / attachments）一律不声明，用 ctx.get(...) 现取现用，
//   拿不到就降级（列不出会话 / 发不了图），而不是让整个插件挂掉。
export const inject = ['agents', 'webServer']

// ---------- 常量 ----------

const 目录 = process.env.DSH_HOME || join(homedir(), '.dsh')
const 配置文件 = join(目录, 'fish-buddy-config.json')
const 路由前缀 = '/dsh-fish-buddy'
// GitHub 问不到「最新 Release」时用这个兜底（版本号变了要跟着改）
// ⭐ 1.8.4：从 `.exe` 改成 `.zip` —— 挂件改成 onedir 目录版了（见 app/build/鱼搭子.spec）
const 下载兜底地址 = 'https://github.com/Yuuyuko-uu/dsh-fish-buddy/releases/latest/download/fish-buddy-v1.8.4.zip'
const 日志上限 = 60

const 默认配置 = {
  总开关: true,          // 关掉 = 挂件发什么都不往里塞（调试用）
  端口: 8777,            // 挂件往这个端口发
  会话: '',              // 绑哪一间（'session-…' 或裸 id 都认）
  回调: '',              // 她的回话递到哪：'http://127.0.0.1:8778/hands/reply'
  带上来源: false,       // 塞进会话时前面加一句「（你说的）」。默认关：电话里说的话就该像本人说的
```

</details>

**依据 2 · 源码核查**：[lib/host.js:57-72](https://github.com/Yuuyuko-uu/dsh-fish-buddy/blob/f4a873efd1e103facf656bc9dd3985d6d010f315/lib/host.js#L57-L72)

自动启动、截图清理与整轮回话默认值。

<details>
<summary>查看原文（16行）</summary>

```text
  // ⭐ 0.0.7：DSH 一起来就把挂件打开（默认开着，不然每次都得手动点）
  自动开挂件: true,
  // 挂件回话口的端口（回调没填时拿它探活；挂件默认 8778）
  回话端口: 8778,
  // ⭐ 0.0.5：陪看时让她自己开口 —— 0 = 关；0.0.8 起单位是**秒**
  // ⭐ 0.6.1：**游戏模式**里主动说一句的间隔（秒）。0 = 不说。
  //   ⚠ 只在「截图怎么送 = 攒着」时生效；「每张都说」那一档截图本来就会叫醒她，不叠这个。
  游戏搭话秒: 180,
  // ⭐ 0.7.9：插件自己攒的截图（陪看抽帧、开口/带图那几张）会一直堆着不清。
  //   这两个数管自动清：留几天 / 最多几张，0 = 那一条不限（两条都 0 = 不清）。
  //   只删插件自己这个目录里的图，别的地方不动。
  截图保留天: 30,
  截图最多张: 800,
  // ⭐ 0.9.4：说一句递一句，还是等整轮说完再递（挂件出声的节奏）。
  //   默认还是「整轮一条」—— 老路径稳，想边生成边出声就在设置里打开。
  一句话一条: false,
```

</details>

**依据 3 · 源码核查**：[lib/host.js:780-804](https://github.com/Yuuyuko-uu/dsh-fish-buddy/blob/f4a873efd1e103facf656bc9dd3985d6d010f315/lib/host.js#L780-L804)

字幕缓存设计与上限。

<details>
<summary>查看原文（25行）</summary>

```text
  //    所以这里不是「按时间窗截一段」而是**排队 + 游标**：
  //      · 每条字幕进队列时拿一个递增的「序号」；
  //      · 白板只拼「序号 > 已发到」的那些；
  //      · 等这一轮真正结束（turn/end）才把「已发到」推到本轮拼到的位置。
  //    好处：中间我隔一小时没说话也不丢句；同一句不会被塞两遍；全程本地数字运算，不花 token。
  const chr10 = String.fromCharCode(10)
  const 队列上限 = 400         // 最多存这么多条（再多从最旧的丢，并记「丢了 N 句」）
  const 单轮最多 = 80          // 一轮最多拼这么多句（太长就只发最近这些，并标明前面还有几句）
  const 字幕们 = new Map()      // 会话键 -> { 行: [{序, 时, 文}], 下一条: n, 已发到: 0, 本轮到: 0, 丢: 0, 最后: 0 }

  const 拿字幕桶 = (键) => {
    let 桶 = 字幕们.get(键)
    if (!桶) {
      桶 = { 行: [], 下一条: 1, 已发到: 0, 本轮到: 0, 丢: 0, 最后: 0 }
      字幕们.set(键, 桶)
    }
    return 桶
  }

  /**
   * ⭐ 1.1.1：陪看停了 —— 缸里攒的、还没发出去的字幕全扔掉。
   * 只清内容，不重置序号（游标跟着「下一条」走，免得下一轮又把旧的当成新的）。
   */
  const 清空字幕桶 = () => {
    const 键 = 会话键(读配置().会话)
```

</details>

**依据 4 · 源码核查**：[lib/host.js:1304-1326](https://github.com/Yuuyuko-uu/dsh-fish-buddy/blob/f4a873efd1e103facf656bc9dd3985d6d010f315/lib/host.js#L1304-L1326)

字幕进入缓存和动态上下文。

<details>
<summary>查看原文（23行）</summary>

```text
  ctx.effect(() => {
    const 配置 = 读配置()
    const 口 = createServer(async (req, res) => {
      const 路径 = String((req.url || '').split('?')[0])
      // 陪看：挂件每出来一句字幕就推过来（不当作消息，进白板）
      if (路径 === '/hands/subtitle') {
        if (req.method !== 'POST') return 回(res, 405, { ok: false, 说: '要 POST' })
        const 体 = await 读体(req)
        const 配置 = 读配置()
        记住搭话秒(体.随机搭话秒)
        记住节奏(体)
        const 键 = 会话键(体.session || 配置.会话)
        if (!键) return 回(res, 409, { ok: false, 说: '还没绑定会话 —— 去设置里选一间' })
        const 行们 = Array.isArray(体.lines) ? 体.lines : [体.text]
        let 收了几条 = 0
        for (const 一 of 行们) {
          const 文 = typeof 一 === 'string' ? 一 : (一 && (一.text || 一.文))
          if (!文) continue
          收一句字幕(键, 文, 一 && 一.ts)
          收了几条 += 1
        }
        挂白板()   // 有字幕了就把白板挂上（没挂的话）
        return 回(res, 200, { ok: true, 说: '收到 ' + 收了几条 + ' 句', 缓存: (字幕们.get(键) || {}).行 ? 字幕们.get(键).行.length : 0 })
```

</details>

**依据 5 · 源码核查**：[lib/host.js:1446-1466](https://github.com/Yuuyuko-uu/dsh-fish-buddy/blob/f4a873efd1e103facf656bc9dd3985d6d010f315/lib/host.js#L1446-L1466)

回环监听、端口冲突状态和关闭。

<details>
<summary>查看原文（21行）</summary>

```text
    口.on('error', (error) => {
      状态.口子 = { 起没起: false, 端口: 配置.端口, 错: 说(error) }
      if (String(error && error.code) === 'EADDRINUSE') {
        记账('端口 ' + 配置.端口 + ' 被别人占了 —— 换个端口，或关掉占它的程序')
      } else {
        记账('口子起不来：' + 说(error))
      }
    })

    口.listen(配置.端口, '127.0.0.1', () => {
      状态.口子 = { 起没起: true, 端口: 配置.端口, 错: '' }
      记账('本机口子开着：127.0.0.1:' + 配置.端口 + '/hands/say')
    })

    return () => {
      try {
        口.close()
      } catch (error) {}
      状态.口子 = { 起没起: false, 端口: 配置.端口, 错: '' }
    }
  })
```

</details>

**依据 6 · 源码核查**：[lib/host.js:1802-1828](https://github.com/Yuuyuko-uu/dsh-fish-buddy/blob/f4a873efd1e103facf656bc9dd3985d6d010f315/lib/host.js#L1802-L1828)

发图要求 attachments 并读取本机图像内容。

<details>
<summary>查看原文（27行）</summary>

```text
  const 做图片块从字节 = async (字节, 名) => {
    const 附件服务 = 取服务('attachments')
    if (!附件服务 || typeof 附件服务.saveImage !== 'function') {
      throw new Error('这个宿主没给 attachments 服务，图片发不进去')
    }
    const ref = await 附件服务.saveImage({
      data: new Uint8Array(字节),
      mediaType: 'image/jpeg',
      name: 名 || '画面',
    })
    return { type: 'image', attachment: ref }
  }

  const 做图片块 = async (路, 名) => {
    const 附件服务 = 取服务('attachments')
    if (!附件服务 || typeof 附件服务.saveImage !== 'function') {
      throw new Error('这个宿主没给 attachments 服务，图片发不进去')
    }
    const 字节 = readFileSync(路)
    const ref = await 附件服务.saveImage({
      data: new Uint8Array(字节),
      mediaType: 'image/jpeg',
      name: 名 || '画面',
    })
    return { type: 'image', attachment: ref }
  }

```

</details>

**依据 7 · 源码核查**：[lib/host.js:1885-1909](https://github.com/Yuuyuko-uu/dsh-fish-buddy/blob/f4a873efd1e103facf656bc9dd3985d6d010f315/lib/host.js#L1885-L1909)

旧图拼合与单张回退。

<details>
<summary>查看原文（25行）</summary>

```text
      // ⭐ 0.6.0：可以带**多张**（攒着的几张一起给）；不是刚截的，前面标一句「几分钟前」
      const 内容 = [{ type: 'text', text: 话 || '（看这个）' }]
      const 原们 = Array.isArray(路们) ? 路们 : [{ 路: 路们, 时: 现在() }]
      const 张们 = 原们.map((x) => (typeof x === 'string' ? { 路: x, 时: 现在() } : { 路: x && x.路, 时: (x && x.时) || 现在() }))
        .filter((x) => x.路)
      // ⭐ 1.6.0：**只拼 1 分钟以前的**，够 2 张就拼；刚截的那张（还有她自己截图发的那张）单发不拼
      const 分 = 该拼哪几张(张们, 现在())
      let 拼好了 = false
      if (分.该拼) {
        const 拼这几张 = 分.老的.slice(-3)          // 最多拼 3 张（取最新的 3 张老图；2 张就全带上）
        const 拼图 = await 请挂件拼图(拼这几张)
        if (拼图) {
          try {
            内容.push({ type: 'text', text: '（这 ' + 拼这几张.length + ' 张画面拼成了一张，从上到下；每格左上角是多久前）' })
            内容.push(await 做图片块从字节(Buffer.from(拼图, 'base64'), '说话时的画面'))
            拼好了 = true
          } catch (error) {
            记账('拼好的那张没贴进去（退回单张）：' + 说(error))
          }
        }
        if (拼好了) {
          for (const x of 分.老的.slice(0, -3)) {
            try { 内容.push(await 做图片块(x.路, '说话时的画面')) } catch (error) {}
          }
        }
```

</details>

**依据 8 · 源码核查**：[lib/host.js:1944-1964](https://github.com/Yuuyuko-uu/dsh-fish-buddy/blob/f4a873efd1e103facf656bc9dd3985d6d010f315/lib/host.js#L1944-L1964)

截图写盘与内存队列维护。

<details>
<summary>查看原文（21行）</summary>

```text
      writeFileSync(路, 字节)
      也许清截图()
      const 条 = {
        序: (帧账.length ? 帧账[帧账.length - 1].序 : 0) + 1,
        时: Number((体 && 体.时间点) || Date.now()) || Date.now(),
        文件: 路,
        大小: 字节.length,
        尺寸: String((体 && 体.尺寸) || ''),
        台词: Array.isArray(体 && 体.台词) ? 体.台词.slice(0, 10) : [],
      }
      帧账.push(条)
      // 一帧只发一次。队列别无限长 —— 攒太多就把最旧的丢掉。
      while (帧账.length > 8) 帧账.shift()
      // ⭐ 0.4.0（2026-10-28）：图**不单独发** —— 只跟着字幕一起出去。
      //   以前安静 8 秒就自己发一张：跟「字幕那一批」撞成两层，同一张图还可能出两次。
      //   现在：图先存本地、排进字幕队列；字幕在流的时候，跟那批字幕一起到。
      try {
        // ⚠ 0.7.2 的规矩：不限制张数，攒着就一直留着，全部带过去（60 张防跑飞）
        待发帧.push({ 路, 时: 条.时 })
        while (待发帧.length > 60) 待发帧.shift()
        记账('陪看：攒了一张画面（待发 ' + 待发帧.length + ' 张）')
```

</details>

**依据 9 · 源码核查**：[lib/host.js:1966-1985](https://github.com/Yuuyuko-uu/dsh-fish-buddy/blob/f4a873efd1e103facf656bc9dd3985d6d010f315/lib/host.js#L1966-L1985)

即时发送与攒图分支、HTTP 回执区别。

<details>
<summary>查看原文（20行）</summary>

```text
      // ⭐ 0.4.3：游戏模式 / 热键截的图是**立刻**发一轮的 —— 她要的是「她真看见画面」，
      //   而且没画面她也没法说点什么。陪看那一路还是排队等字幕。
      // ⭐ 0.6.0：**存档**（游戏截图「攒着」那一档）→ 只排队，不叫醒
      if (Number((体 && 体.存档) || 0) === 1) {
        try {
          收一张攒图(会话键(读配置().会话), 路, (体 && 体.时间点) || 现在())
        } catch (error) {}
        return 回(res, 200, { ok: true, 说: '攒着了（说话时一起给你看）', 攒: (攒图.get(会话键(读配置().会话)) || []).length })
      }
      const 立刻 = Number((体 && 体.立即) || 0) === 1
      if (立刻) {
        const 源 = String((体 && 体.来源) || '截图')
        const 结果 = await 发截图那一轮(路, 源)
        记账('收图（' + 源 + '）：' + Math.round(条.大小 / 1024) + 'KB → ' + 结果)
        return 回(res, 200, { ok: true, 说: 结果, 存: 条.文件 })
      }
      记账('收到一帧画面（' + Math.round(条.大小 / 1024) + 'KB' + (条.尺寸 ? '，' + 条.尺寸 : '')
        + '）—— 排进字幕里，下一轮跟字幕一起发')
      return 回(res, 200, { ok: true, 说: '收到 1 帧', 存: 条.文件, 帧数: 帧账.length })
    } catch (error) {
```

</details>

**依据 10 · 源码核查**：[lib/host.js:2130-2158](https://github.com/Yuuyuko-uu/dsh-fish-buddy/blob/f4a873efd1e103facf656bc9dd3985d6d010f315/lib/host.js#L2130-L2158)

探活、寻找桌面进程与 detached 启动。

<details>
<summary>查看原文（29行）</summary>

```text
  const 自动开挂件 = async () => {
    if (读配置().自动开挂件 === false) {
      记账('自动打开挂件是关着的（设置里能开回来）')
      return false
    }
    if (await 挂件在跑吗()) {
      记账('挂件本来就在跑，不重复开')
      return false
    }
    const 路径 = 找挂件()
    if (!路径) {
      记账('想自动打开挂件，但没找到它在哪 —— 设置里填一下它的位置')
      return false
    }
    try {
      const 子 = spawn(路径, [], { detached: true, stdio: 'ignore', windowsHide: false })
      // ⚠ 0.7.4：同上 —— 不挂 'error' 的话，打不开会把 DSH 一起带走
      子.on('error', (错) => { 记账('自动打开挂件没成：' + 说(错) + "（要管理员的话，自己右键用管理员启动它）") })
      子.unref()
      记账('顺手把挂件打开了：' + 路径)
      return true
    } catch (error) {
      记账('自动打开挂件失败：' + 说(error))
      return false
    }
  }

  // 等 DSH 自己站稳（8 秒）再去开挂件；测试环境用环境变量关掉，别真拉起程序。
  if (!process.env.DSH_FISHBUDDY_NO_LAUNCH) {
```

</details>

#### 缺口

- 没有实际启动 Windows 挂件、测试缺服务或核实资源退出后的状态。
  **影响**：用户不能用设置页或 200 状态替代端到端附件、数据去向和清理核查。
  **进一步探讨**：隔离环境用虚构画面验证写盘、保存、宿主实际发送以及关闭后各处状态。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 何时值得试，怎么判断更快的回话是否真的改善陪看体验？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

首次使用有两套独立版本和配置，先准备 DSH 与桌面挂件并核对可收到图文的绑定代理，再确认回调目的地、端口和附件服务。日常费用随触发次数、图像以及长上下文累计。作者列举一小时触发 111 次和每次约 60 万 token 上下文的个例，未提供固定提交下的任务和计费明细，不能用于预算估算。手动发送或攒图可以控制触发频率，仍需记录单次所带截图数量。失败时要排查回调、端口与素材留存，正式卸载效果未测。

建议观察。按句回传有减少首句等待的可能，最终价值取决于它能否少漏语句且避免把未完成的内容播出。最小对照固定同一宿主、模型、挂件及一段合成视频素材，比较手动输入、默认整轮和按句回传，记录切窗次数、首个有效回话时间、截图数、缺句与取消后的播报。若按句模式对首个有效回话帮助很小，或出现跨模式重复、取消后吐字、关键句掉落，就回到整轮或 DSH 手动流程。三步对照尚未执行。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:30-47](https://github.com/Yuuyuko-uu/dsh-fish-buddy/blob/f4a873efd1e103facf656bc9dd3985d6d010f315/package.json#L30-L47)

DSH Web、Node 与宿主声明。

<details>
<summary>查看原文（18行）</summary>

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
        "react"
      ]
    }
  },
  "engines": {
    "node": ">=22",
    "dsh": ">=0.2.1-rc.2"
  }
```

</details>

**依据 2 · 作者声明**：[README.md:32-54](https://github.com/Yuuyuko-uu/dsh-fish-buddy/blob/f4a873efd1e103facf656bc9dd3985d6d010f315/README.md#L32-L54)

作者安装配置与更新入口。

<details>
<summary>查看原文（23行）</summary>

````text
## 装好之后怎么配

**先把插件装上**（已经发布到 npm，不用 git）：

```bash
dsh plugin --profile desktop add dsh-fish-buddy
```

> 也可以在 npm 上直接看到这个包（含历史版本）：<https://www.npmjs.com/package/dsh-fish-buddy>

装完**重启一次 DSH**；挂件那个 exe 另外去 [Releases](https://github.com/Yuuyuko-uu/dsh-fish-buddy/releases) 下。

**DSH 设置 → 鱼搭子**（第一栏）：

| 项 | 填什么 |
|---|---|
| 开着 | 默认开。关掉之后挂件发什么都不往里送 |
| 送到哪一间 | 从下拉里选你那间会话（没选就送不进去） |
| 本机口子 | 端口，默认 8777。**改端口要重启 DSH 才生效** |
| 回话递回 | 挂件那边留的接收地址，例如 `http://127.0.0.1:8778/hands/reply` |
| 标一句来源 | 塞进会话时前面加「（挂件里说的话）」，方便你分清是打字的还是说的 |
| 截图留几天 / 最多几张 | 插件自己攒的截图按这两条清（默认 30 天 / 800 张，填 0 = 那一条不限）；只删它自己目录里的图 |
| **检查更新** | 点「查一下」：同时查**插件本身**（对比仓库 main 上的版本）和**挂件 exe**（对比最新 release） |
````

</details>

**依据 3 · 作者声明**：[README.md:124-134](https://github.com/Yuuyuko-uu/dsh-fish-buddy/blob/f4a873efd1e103facf656bc9dd3985d6d010f315/README.md#L124-L134)

作者费用个例和重启范围。

<details>
<summary>查看原文（11行）</summary>

```text
## 已知边界

- **端口是启动时定死的**：改端口要重启 DSH。
- 会话得在 DSH 里**打开过一次**，否则 `agents.get()` 找不到它（会回一句「那间会话没开着」）。
- 每送一句话 = 一轮模型请求 = 花额度。**上下文越长越贵**：同一个上下文每轮都要重读一遍，
  所以「一小时说了多少次话」直接决定账单（实测：一小时 111 次、每次约 60 万 token 上下文 → 几十块）。
- **游戏截图会制造轮次**：「每张都说」一小时能叫醒她几十轮；「攒着」只在你说话 / 主动看一眼时花一次。
  攒着的图**不删、不重复发**，但**攒得越多，那一次带过去的图越多、越贵**。
- 回话只取那一轮里**最后一段文字**；纯图轮的没有文字，不递。
- 攒图队列在**内存里**：DSH 重启就清空。图本身分两处：挂件自己在 `%LOCALAPPDATA%\鱼搭子\frames`
  留最近 20 张，插件收下的在 `~\.dsh\fish-buddy-frames`（按天数和张数自己清，见上面那节）。
```

</details>

**依据 4 · 源码核查**：[lib/host.js:658-677](https://github.com/Yuuyuko-uu/dsh-fish-buddy/blob/f4a873efd1e103facf656bc9dd3985d6d010f315/lib/host.js#L658-L677)

整轮是否完成和按句模式排他。

<details>
<summary>查看原文（20行）</summary>

```text
    if (类型 === 'turn/end') {
      // ⭐ 0.0.9：这一轮真的结束了 → 把字幕游标推到本轮拼到的位置（下一轮只发新的）
      字幕这轮发完了(键)
      // ⭐ 1.0.3：**只要有一轮对话结束，就把「自己开口」的计时重开** ——
      //   说完话、它刚回完又到点自己说一句，会像"连着说"。从这一刻重新计时。
      上次搭话 = 现在()
      const 完成 = !!(数据.reason && 数据.reason.kind === 'completed')
      const 攒的 = 本轮.get(键)
      const 标记 = 键 + ':' + String(数据.turn)
      本轮.delete(键)
      if (!完成 || !攒的 || 攒的.轮号 !== 数据.turn || 已递.has(标记)) return
      已递.add(标记)
      if (已递.size > 500) 已递.clear()

      状态.最后回话 = { 会话: 配置.会话, 文本: 攒的.文本, 时: 现在() }
      // 这间会话绑着挂件：一轮说完就把最后那句递回去（气泡 / 弹幕都靠它）。
      // 不管这轮是谁起的头 —— 电话、它自己搭话、你在 DSH 里直接打字，都一样。
      // ⭐ 0.9.4：开了「一句话一条」时，这一轮的话**流式已经逐句递过了**，
      //   这里再发一遍整轮就会重复（挂件会先听一遍碎的、再听一遍整的）。
      if (!配置.一句话一条) void 递回(攒的.文本)
```

</details>

**依据 5 · 源码核查**：[lib/host.js:699-730](https://github.com/Yuuyuko-uu/dsh-fish-buddy/blob/f4a873efd1e103facf656bc9dd3985d6d010f315/lib/host.js#L699-L730)

流式回传能提前发送实际文本。

<details>
<summary>查看原文（32行）</summary>

```text
  let 流队列 = Promise.resolve()
  const 排队递回 = (文) => {
    const t = String(文 || '').trim()
    if (!t) return 流队列
    流队列 = 流队列.then(() => 递回(t)).catch(() => {})
    return 流队列
  }
  const 解绑流 = ctx.on('agent/assistant-stream', (payload) => {
    try {
      const 配置 = 读配置()
      if (!配置.一句话一条) return
      const 键 = 会话键(配置.会话)
      if (!键) return
      const 帧 = payload && payload.frame
      if (!帧) return
      if (会话键(帧会话(帧)) !== 键) return
      if (帧.type === 'start') {
        // ⚠ 0.9.3（实测）：以前这里直接 `流缓冲.delete` —— 一段回复被切成好几个
        //   assistant 消息时（工具调用前后各一段、或者长回复分段），前面攒着的半句
        //   会被**直接丢掉**，表现就是「它只说了最后一句」。先发掉残留再清。
        const 剩 = 流缓冲.get(键)
        流缓冲.delete(键)
        代码块里.delete(键)     // 新的一段，代码块状态重新算
        if (剩) void 排队递回(剩)
        return
      }
      if (帧.type === 'end') {
        const 剩 = 流缓冲.get(键)
        流缓冲.delete(键)
        代码块里.delete(键)
        if (剩) void 排队递回(剩)
        return
```

</details>

#### 缺口

- 没有固定版本的语音识别、回话首延迟或账单对照。
  **影响**：无法确认个人长期使用是否省时间并控制费用。
  **进一步探讨**：用两种回话模式与手打流程观察相同内容的结果，再考虑日常使用。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
