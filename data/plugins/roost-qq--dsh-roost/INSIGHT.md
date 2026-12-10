# DSH Roost

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[a5b4ac9](https://github.com/roost-qq/dsh-roost/tree/a5b4ac9ef1efe2c90db5124fd47bb459ef1bce35)

<!-- BEGIN META -->
[![GitHub ★ 58](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=58&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/roost-qq/dsh-roost) [![npm 30d 16,680](https://img.shields.io/static/v1?label=npm+30d&message=16%2C680&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-roost) [![最新发布 2026-12-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-roost)
<!-- END META -->

> **功能**：把 QQ 开放平台机器人经 Roost 接入 DSH，为不同会话保存上下文并显示权限、记忆和送达。

> **亮点**：[Q01](#research-q01) QQ 到 DSH 的持久会话桥。[Q02](#research-q02) 对话权限与平台送达的不同状态在宿主可查。

> **主要限制**：[Q02](#research-q02) 工具权和平台回执都要从实际路径核对，[Q03](#research-q03) 留存与认证依赖部署。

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
  - [Q01 · QQ 管理员把机器人接到 DSH 后，增加了什么？](#detail-section-11)
  - [Q02 · 身份、工具和送达之间怎样验证真实边界？](#detail-section-12)
  - [Q03 · 启动向导、持久记忆和管理面板分别依赖哪些条件？](#detail-section-13)
  - [Q04 · 一条测试回复能说明长期采用值得吗？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已管理 QQ 机器人的用户需要在 DSH 处理一个私聊或群组，并核验真实回复。

在既有 QQ 机器人处理消息，按需手工复制材料给 DSH。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 消息桥 | QQ 发言映射到 DSH | 需内核和正确会话 |
| 访问权限 | 决定本轮可用工具 | 按身份和宿主配置 |
| 送达账本 | 区分未知及失败 | 依赖平台实际回执 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Host/Web、模型 | 是 | 处理会话 | 直接用原聊天 |
| QQ 机器人与 Roost 内核 | 真实收发必须 | 平台事件与发送 | 只观察本地 |
| 可选语音服务 | 否 | 播放和识别 | 关闭语音 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 隔离本地环境且使用模拟资料 | 确认权限与目标 |
| 验证 | 查看真实宿主映射及模拟回执 | 能区分待查、失败及未知 |
| 退出 | 关通道并检查状态 | 不对未知重复发送 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 内核、设备和可能模型开销 | 账号、版本和授权 | 实测未知 |
| 持续 | 模型、可选语音与存储 | 核对数据和结果 | 账单未测 |
| 恢复 | 备份和重做 | 查内核、宿主和平台 | 真实恢复未验 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 保留上下文 | 稳定会话键和文件 | 重启成效 |
| 实际回执 | 状态机与独立通道 | 平台可用性 |

> **思考**：[Q02](#research-q02) 工具权和平台回执都要从实际路径核对，[Q03](#research-q03) 留存与认证依赖部署。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) QQ 到 DSH 的持久会话桥。[Q02](#research-q02) 对话权限与平台送达的不同状态在宿主可查。

[Q02](#research-q02) 出站要区分发送和查询。[Q03](#research-q03) 映射的坏文件有独立恢复路径。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 工具权和平台回执都要从实际路径核对，[Q03](#research-q03) 留存与认证依赖部署。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 以本地试运行和门控为先，检查身份与结果后做采用判断。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码确认管理界面、事件连接、权限计算和送达状态。未启动内核或账户。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、src/host.js、src/sessions.js、src/turn.js、client/client.js、README.md、src/capabilities.js、src/delivery.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包与代表性 QQ 通道、会话、权限、送达及管理。没有实际发送或运行。
- 下一步：[Q04](#research-q04) 比较同一模拟聊天的身份、日志、回执及重复。

**分析版本**

- **仓库**：[roost-qq/dsh-roost](https://github.com/roost-qq/dsh-roost)
- **版本号**：1.4.13（[固定提交 a5b4ac9](https://github.com/roost-qq/dsh-roost/tree/a5b4ac9ef1efe2c90db5124fd47bb459ef1bce35)）
- **版本日期**：2026-12-10（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 同一个测试聊天对照重启前后连接和状态可解释性。

[Q04](#research-q04) 比较同一模拟聊天的身份、日志、回执及重复。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 20 | 4189 | — | — | 80604 |
| .ts | source | 255 | 140471 | 86975 | 46561 | — |
| .js | source | 255 | 136414 | 90290 | 46518 | — |
| .mjs | example | 2 | 161 | 125 | 23 | — |
| .mjs | source | 9 | 1306 | 913 | 304 | — |
| .js | test | 344 | 90573 | 71424 | 10451 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/roost-qq/dsh-roost/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 7](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=7&color=737b86&logo=github)](https://github.com/roost-qq/dsh-roost/issues?q=is%3Aissue+created%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z) [![近30天关闭 7](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=7&color=737b86&logo=github)](https://github.com/roost-qq/dsh-roost/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：QQ 管理员把一个会话接到 DSH 后，能否跟踪消息、权限、记忆与平台送达？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · QQ 管理员把机器人接到 DSH 后，增加了什么？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

已经使用 QQ 开放平台机器人的管理员，可以把某个 QQ 会话交给 DSH 接收并保留独立历史。原流程用 QQ 侧的机器人助手，另开 DSH 讨论或复制消息。合格结果是快照中正确的私聊或群聊能在宿主找到，回复回到同一会话，并能对照平台结果。

根包实际挂载自己、私聊与群聊预设及 Web 主面板。外接 Roost 框架负责平台传输，插件从外接事件把消息放入调度，并用宿主 followup 发给映射后的代理，对相应会话尝试 flush。映射以稳定会话键存盘；落盘写入和消息是否送出去是不同层。插件给实际 DSH 模型轮次增加权限、记忆和发送接口，QQ 账户注册及原始事件仍由平台和 Roost 内核掌控。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:1-13](https://github.com/roost-qq/dsh-roost/blob/a5b4ac9ef1efe2c90db5124fd47bb459ef1bce35/package.json#L1-L13)

固定版本和 Host/Web 入口。

<details>
<summary>查看原文（13行）</summary>

```text
{
  "name": "dsh-roost",
  "version": "1.4.13",
  "description": "把 QQ 开放平台的官方机器人接进 DeepSeek Harness：首次接入向导自动装好 Roost 内核并完成一键直连，每个会话独立持久上下文，三层记忆（事实/日记/图谱），情绪影响主动搭话，按说话人分档收放本地工具，扩展以 MCP server 形式装载。",
  "license": "AGPL-3.0-only",
  "type": "module",
  "main": "src/host.js",
  "exports": {
    ".": "./src/host.js",
    "./client": "./client/client.js",
    "./cordis.patch.yml": "./cordis.patch.yml",
    "./package.json": "./package.json"
  },
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:16-26](https://github.com/roost-qq/dsh-roost/blob/a5b4ac9ef1efe2c90db5124fd47bb459ef1bce35/cordis.patch.yml#L16-L26)

供宿主挂载的两个入口。

<details>
<summary>查看原文（11行）</summary>

```text
- insert:
    - id: roost
      name: dsh-roost

    - id: preset-roost-private
      name: '@deepseek-ai/dsh-agent-preset'
      config:
        id: roost-private
        name: Roost · 私聊
        description: 在 QQ 上和主人私聊时用
        order: 60
```

</details>

**依据 3 · 源码核查**：[src/host.js:5318-5339](https://github.com/roost-qq/dsh-roost/blob/a5b4ac9ef1efe2c90db5124fd47bb459ef1bce35/src/host.js#L5318-L5339)

外接事件进入本插件。

<details>
<summary>查看原文（22行）</summary>

```text
        const roost = createRoostHost({
            baseUrl: () => cfg.roostHost?.url || '',
            token: () => cfg.roostHost?.token || '',
            onMessage: (evt) => {
                /** 只入队，绝不在事件流里 await */
                try {
                    deliverFromRoost(evt);
                }
                catch (e) {
                    notePathError('入队', e);
                }
            },
            onNotice: (data, frame) => {
                /** 插件启停导致 tool.* 变化时，框架会推这条事件；立刻重拉能力表 */
                if (frame?.event === 'capabilities.changed')
                    refreshCaps();
                /**
                 * 框架插件调扩展：只入队，绝不在 SSE 事件流里 await（会堵住补拉）。
                 * 执行完用 RPC `ext.call.reply` 把结果送回去。
                 */
                if (frame?.event === 'ext.call.request') {
                    void handleExtCallRequest(data).catch((e) => log.warn(`扩展反向调用失败：${e?.message ?? e}`));
```

</details>

**依据 4 · 源码核查**：[src/sessions.js:34-59](https://github.com/roost-qq/dsh-roost/blob/a5b4ac9ef1efe2c90db5124fd47bb459ef1bce35/src/sessions.js#L34-L59)

会话键与本地映射。

<details>
<summary>查看原文（26行）</summary>

```text
/**
 * 会话映射的键：`sessionKey` 是正解，缺了才退回 `chatId`。
 *
 * **手写的 chat 字面量常常漏 `sessionKey`**（主动搭话、巩固、自测、系统窗口
 * 都是这么写出来的）。少了它，`sessions.get(undefined)` 一律命中同一个键 ——
 * 落盘后键名就是字符串 `"undefined"`，于是「刷B站」「她的短记」「主动搭话」
 * 全挤在同一个 DSH 会话里：短记窗口里冒出主动搭话的整段提示词，就是这条路。
 *
 * 所以这里统一收口：谁都能少写，但到这里一定会变成唯一且稳定的键。
 */
export function chatSessionKey(chat) {
    return String(chat?.sessionKey || chat?.chatId || '').trim();
}
export function createSessions({ dataDir, log = () => { } }) {
    const file = join(dataDir, 'sessions.json');
    let map = { chats: {} };
    /**
     * chatId → 删除时刻。
     *
     * 只用来挡「写前合并」：`remove()` 之后磁盘上还有旧记录，合并时若不排除这个键，
     * 刚删掉的会话会被磁盘版本原样捞回来。
     *
     * **不拦显式 `set()`**——「清上下文」之后同一个会话必然要重新绑定，
     * 墓碑若连显式写入也拦，等于把「清上下文」变成「永久断链」。
     */
    const tombs = new Map();
```

</details>

**依据 5 · 源码核查**：[src/turn.js:648-681](https://github.com/roost-qq/dsh-roost/blob/a5b4ac9ef1efe2c90db5124fd47bb459ef1bce35/src/turn.js#L648-L681)

真实会话发言和有条件刷新。

<details>
<summary>查看原文（34行）</summary>

```text
                const content = [{ type: 'text', text }];
                const saved = [];
                for (const img of images ?? []) {
                    if (!img?.data)
                        continue;
                    const file = saveImage(img.data, img.mediaType);
                    if (file)
                        saved.push(file);
                }
                if (saved.length) {
                    /**
                     * **不要引导模型去读文件。**
                     * 群消息里普通成员的工具是被收走的（permissions 的 chat 档），
                     * 它真去调 fs 会失败，DSH 直接把这一轮判成 blocked：
                     *   「这一轮没正常结束（blocked）」
                     * 所以只陈述「存了一份」，别让它动工具。
                     */
                    content[0].text += `\n\n（另外存了一份到本地：${saved.join('、')}）`;
                }
                await agent.followup({
                    id: randomUUID(),
                    role: 'user',
                    content,
                    source,
                });
                /**
                 * `flush` 只对「宿主自己维护的 QQ 会话」有意义。独立会话（/v1/agent.*）
                 * 拿到的 `agents.create()` handle 在 DSH 里可能已经是 closed，硬 flush 会抛
                 * `session "xxx": flush on a closed handle`，整轮直接 502。aurabot 的
                 * `runSystemTurn` 也只 followup、不 flush —— 事件驱动的一轮不需要它。
                 * 默认 true，QQ 私聊那六个调用点行为不变。
                 */
                if (flush)
                    await ctx.sessions?.flush?.(agent.session);
```

</details>

**依据 6 · 源码核查**：[client/client.js:25322-25329](https://github.com/roost-qq/dsh-roost/blob/a5b4ac9ef1efe2c90db5124fd47bb459ef1bce35/client/client.js#L25322-L25329)

注册主面板和侧栏。

```text
            const slots = ctx.get('slots');
            if (slots === undefined)
                return;
            slots.inject('main', () => slots.register({ name: 'main', key: PANEL_ID }, () => h(RenderBoundary, null, h(RoostPage))));
            slots.inject('sidebar.panellist', () => slots.register({ name: 'sidebar.panellist', id: PANEL_ID, order: 20, label: () => 'Roost' }, RoostIcon));
        }
        exports.apply = apply;
        exports.inject = inject;
```

**依据 7 · 作者声明**：[README.md:27-49](https://github.com/roost-qq/dsh-roost/blob/a5b4ac9ef1efe2c90db5124fd47bb459ef1bce35/README.md#L27-L49)

作者对通道分工的描述。

<details>
<summary>查看原文（23行）</summary>

````text
给每个 QQ 会话建一个长期存在的 DSH 会话——一个群、一个私聊各对应一个，断线重连、重启之后映射还在。之后的每一轮：

1. **认人**：判断这句话是谁说的，按档位收好这一轮能用的工具
2. **交给 DSH**：把消息送进对应会话，等 AI 说完；工具、记忆、上下文压缩、人格都由 DSH 提供
3. **送回去**：通过框架外接协议回话，分几段说、配图、发语音、要不要收尾，都由模型自己调工具决定

能力从哪来，一眼看清：

| 你要的能力                                         | 由谁提供                                                                                                                  |
| --------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| 收发 QQ 消息、语音 ASR、引用 / 合并转发、切段、防吵（冷却 / 配额 / 认领） | [Roost](https://github.com/roost-qq/qq-bot-roost) 框架的外接协议 `roost-host/1` |
| 会话、工具（文件 / 命令）、三层记忆、上下文压缩、人格                  | DSH                                                                                                                   |
| 会话映射、逐条权限、侧栏面板、一键接入、主动搭话与排期                  | **dsh-roost**                                                                                                         |

**为什么值得接**：让 QQ 消息直接进 DSH 会话之后，AI 不只能聊天，还能用 DSH 的工具（文件、命令）、三层记忆、上下文压缩——这是这一层接入存在的全部理由。

<details>

<summary>数据怎么走（链路图）</summary>

```
QQ ⇄ Roost 框架 ⇄ 外接协议事件流 / RPC ⇄ dsh-roost ⇄ DSH 会话 ⇄ DeepSeek
```
````

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 身份、工具和送达之间怎样验证真实边界？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

宿主按说话人档位和会话计算本轮工具，结合实际已注册清单、角色和配置。能力表未就绪、排序异常或当前工具不匹配时，部分路径会返回旧权限规则，不能只依据新面板上的规则判定一次执行。权限约束的是模型看见哪些工具，插件作为宿主进程仍运行在当前用户环境。默认档位以及特定群规则应分别核对。内容提示和会话名字不能作为授权证明。

出站通道将总开关和试运行逻辑集中在最后一层。发送账本区分待查、已发、确定失败和未知；网络查询报错时保留原状态，不能据此重发，平台没有该记录也会结束追踪。真实发送状态依赖外部平台，不因宿主代理完成一轮就成立。测试前应关掉真正发送，验证只读、拒绝以及模拟回执是否正确分类。

#### 证据与依据

**依据 1 · 源码核查**：[src/host.js:771-806](https://github.com/roost-qq/dsh-roost/blob/a5b4ac9ef1efe2c90db5124fd47bb459ef1bce35/src/host.js#L771-L806)

实际权限计算与回到旧规则的条件。

<details>
<summary>查看原文（36行）</summary>

```text
                const r = resolvePolicy({
                    pool,
                    bucket: bucket || 'member',
                    chatId: chatId || '',
                    store: capStore.get(),
                    personaTools,
                    forceDeny: forced,
                    forceAllow: allowMemberLook ? ['chat_look'] : [],
                });
                if (!r.ok) {
                    log.warn(`能力页：${r.reason}，这一轮按旧规则收`);
                    return null;
                }
                if (r.warnings?.length)
                    log.info(`能力页：${r.warnings.join('；')}`);
                if (r.removed?.length)
                    log.info(`能力页：配置里有 ${r.removed.length} 个工具已经不在了（${r.removed.slice(0, 5).join('、')}）`);
                /**
                 * **一个配置里的名字都没落到池子里**：算不出来，别硬收。
                 *
                 * 池子（`tools.schemas()`）是「这一轮真挂上去的工具」，而插件是在会话绑定时
                 * 才注册 memory / qq / sticker 那几组（`registerQqTools` 等）。刚重启那几秒
                 * 如果先来了一轮对话，池子里可能只有 DSH 自带工具——2026-11-13 09:26:40
                 * 实机就报「配置里有 4 个工具已经不在了（memory_search、memory_note、
                 * qq_send、sticker_pick）」，紧接着表情工具那行才打印「已挂上」。
                 *
                 * 这时如果照常算下去：`finalAllow = allow ∩ pool = 空` → `deny = pool 全部`
                 * ——等于因为一次注册时序把这一轮的工具**全砍掉**。所以按「算不出来」返回
                 * `null`，调用方回退旧逻辑（和 `capabilities.json` 不存在时同一条安全阀）。
                 */
                if (r.removed?.length && !r.allow.length && pool.length) {
                    log.info('能力页：配置里的工具一个都没在池子里（多半是插件还没注册完），这一轮按旧规则走');
                    return null;
                }
                // 额外要收的（主动搭话的 qq 工具）叠加在策略之上，且只收池子里真有的
                const denySet = new Set(r.deny);
```

</details>

**依据 2 · 源码核查**：[src/capabilities.js:343-365](https://github.com/roost-qq/dsh-roost/blob/a5b4ac9ef1efe2c90db5124fd47bb459ef1bce35/src/capabilities.js#L343-L365)

真实工具池和基础身份策略。

<details>
<summary>查看原文（23行）</summary>

```text
export function resolvePolicy({ pool, bucket, chatId = '', store, personaTools, forceDeny = [], forceAllow = [] }) {
    if (!Array.isArray(pool))
        return { ok: false, reason: 'pool 不是数组' };
    if (!pool.length)
        return { ok: false, reason: 'DSH 报不出工具清单（schemas 是空的）' };
    const S = normalizeStore(store);
    const bk = BUCKETS.includes(bucket) ? bucket : 'unknown';
    const warnings = [];
    const poolSet = new Set(pool);
    // ① 档位基线：**累加**这一档和所有更低的档（见 accumulateAllow）
    const acc = accumulateAllow(S, bk);
    /**
     * 方案 C′（扩展机制 1.3）：这里**不再**用 `acc.deny` 过滤字面 allow 条目。
     *
     * 旧写法有两个漏洞：① `group:ext_bili` 这类条目是字符串，deny 的通配
     * 匹配不到，展开之后照样放行；② `acc.deny` 是「这一档 + 所有更低档」的
     * 累加，低档的 deny 会连坐高档。判定统一挪到 ⑤.5，按展开后的最终工具名
     * 一次过滤，且只取当前档的 deny（见 §4.2 / §10.7-bis）。
     * `accumulateAllow()` 本身不动，它返回的 deny 仍供面板展示继承来源。
     */
    const rawAllow = acc.allow;
    const exp = expandAllow(rawAllow, pool, S.groups);
    let allow = exp.allow;
```

</details>

**依据 3 · 源码核查**：[src/capabilities.js:464-477](https://github.com/roost-qq/dsh-roost/blob/a5b4ac9ef1efe2c90db5124fd47bb459ef1bce35/src/capabilities.js#L464-L477)

最终过滤。

<details>
<summary>查看原文（14行）</summary>

```text
    const forced = (Array.isArray(forceDeny) ? forceDeny : []).filter((x) => typeof x === 'string' && x);
    const denyPatterns = [
        ...(Array.isArray(S.defaults?.[bk]?.deny) ? S.defaults[bk].deny : []),
        ...(chat && !chat.chatOnly && Array.isArray(chat.deny) ? chat.deny : []),
        ...forced,
    ].filter((x) => typeof x === 'string' && x);
    if (denyPatterns.length) {
        allow = new Set([...allow].filter((n) => !denyPatterns.some((p) => matchPattern(n, p))));
    }
    // ⑥ 只保留 pool 里真有的名字；其余记为「失效」，不参与 restrict
    const removed = [...new Set([...unknown, ...[...allow].filter((n) => !poolSet.has(n))])].filter((n) => !poolSet.has(n));
    const finalAllow = [...allow].filter((n) => poolSet.has(n));
    // ⑦ 差集。deny 必须全部来自 pool —— 这条是这个模块存在的理由
    const allowSet = new Set(finalAllow);
```

</details>

**依据 4 · 源码核查**：[src/host.js:5647-5668](https://github.com/roost-qq/dsh-roost/blob/a5b4ac9ef1efe2c90db5124fd47bb459ef1bce35/src/host.js#L5647-L5668)

发送通道共有的试运行及总开关。

<details>
<summary>查看原文（22行）</summary>

```text
        const channels = createChannelRegistry({
            impls: {
                roost: createRoostHostChannel({
                    host: roost,
                    log: (m) => log.warn(m),
                    /** 旧 ai-chat 面板的 markdown 开关，热读 */
                    markdownEnabled: () => cfg.roostHost?.markdown !== false,
                    /**
                     * 试运行。拦在通道层是**唯一能覆盖四条出站路**的位置：主动消息走
                     * `sendOut`，主回复走 `outActions` 的裸通道，`qq_send` 与扩展
                     * `/v1/message` 走 `postReply`——四条最后都掉进 `send`。
                     */
                    dryRunOf: () => dryRunOn(),
                    /** 出站近似去重阈值（默认 0 = 关）：四条出站路在通道层统一拦 */
                    dupSimilarityOf: () => Number(cfg.chat?.dupSimilarity) || 0,
                    /**
                     * 总开关。`judge()` 与 `sendOut()` 之外的最后一道：盖住「模型在跑、
                     * 主人才关掉」那段在途窗口——那一轮不经过 `judge()`，也不一定经过
                     * `sendOut()`（被动回复走裸通道），只有这里能同时管住四条出站路。
                     */
                    masterOffOf: () => masterOff(),
                }),
```

</details>

**依据 5 · 源码核查**：[src/delivery.js:207-225](https://github.com/roost-qq/dsh-roost/blob/a5b4ac9ef1efe2c90db5124fd47bb459ef1bce35/src/delivery.js#L207-L225)

出站平台状态的分类。

<details>
<summary>查看原文（19行）</summary>

```text
        if (!r)
            return { state: prev, settled: false };
        if (r.gone)
            return { state: 'gone', settled: true };
        /**
         * 网络类错误 / 没回 JSON：**不是结论**，保持原样下次再问。
         * 这里如果顺手记成 failed，一条其实已经送达的消息就被记成没发了。
         */
        if (!r.ok)
            return { state: prev, settled: false };
        const s = String(r.state || '');
        if (s === 'sent')
            return { state: 'sent', settled: true };
        if (s === 'failed')
            return { state: 'failed', settled: true };
        if (s === 'unknown')
            return { state: 'unknown', settled: true };
        // pending / audited / 认不出来的：还在等
        return { state: 'waiting', settled: false };
```

</details>

**依据 6 · 作者声明**：[README.md:136-144](https://github.com/roost-qq/dsh-roost/blob/a5b4ac9ef1efe2c90db5124fd47bb459ef1bce35/README.md#L136-L144)

作者说明宿主权限与数据范围。

```text
## 安全与隐私

| 关注点             | 实际情况                                                                                                                                                         |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **不是插件沙箱**      | 权限层约束的是「AI 这一轮能调哪些工具」，不是「插件代码能做什么」。dsh-roost 作为 DSH 插件运行在你的账户下，拥有与本机同等的文件、命令和网络权限。真要隔离只能靠外部进程 + 系统级沙箱，本项目没有做。详见 [手册 · 权限](docs/USER-MANUAL.md#权限ai-知道是谁在说话)。 |
| **数据都在本机**      | 配置、记忆、日记、图谱、人格、表情包默认在 `~/.dsh/dsh-roost/`，可用 `DSH_ROOST_DATA` 改目录；不上传、不共享。备份 zip 也只写到你自己指定的位置。                                                               |
| **绑定 QQ 号完全自愿** | QQ 官方接口不提供 QQ号 / 群号，本项目不会获取、推算或抓取；号码只来自本人主动提供。不绑定不影响任何功能，昵称候选只提示不自动绑。详见 [手册 · 账号迁移](docs/USER-MANUAL.md#账号迁移v100)。                                           |
| **语音会发文本给谁**    | 本地 `sherpa` 完全离线；微软 `edge` 会把要念的文本发到微软服务器；OpenAI 兼容 / 小米 MiMo 发给你自己填的上游。不配 TTS 就完全静默。                                                                        |
| **密钥**          | `server.token` 是固定服务（`/v1` 控制面、TTS）的共享密钥；`roostHost.token` 是外接协议的 bearer 凭证，两者都别贴进 issue 或截图。                                              |
```

#### 缺口

- 未使用 QQ 账号或运行宿主做权限矩阵实测。
  **影响**：不能认定所有默认配置都已验证隔离。
  **进一步探讨**：用模拟身份分别检查会话专属范围、禁止权限和各状态。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 启动向导、持久记忆和管理面板分别依赖哪些条件？

**研究主题**：依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

按作者描述要有兼容 DSH 与 Node、官方 QQ 机器人和能运行外接协议的 Roost 内核。宿主 Web 提供配置前台，实际接入依赖内核连接和后端自测。模型轮次还依赖所选供应商。Host 路由声明宿主认证，较新宿主从 Peer 获取身份，老宿主另用连接栅栏，只有特定静态页面走不同路径；工作数据的实际访问受部署方式影响。

会话映射读磁盘时区分不存在、坏文件及有效数据。损坏尝试留独立副本，当前会话仍可能需要重建关联。日记图谱是额外数据，作者记录本地保存与可选语音上游。内容进入模型或外部语音时应分别理解数据路径。接入向导的自测与完整 QQ 送达、权限核查、备份恢复是三项不同验收。

#### 证据与依据

**依据 1 · 源码核查**：[src/sessions.js:62-116](https://github.com/roost-qq/dsh-roost/blob/a5b4ac9ef1efe2c90db5124fd47bb459ef1bce35/src/sessions.js#L62-L116)

分辨坏文件并保留备份。

<details>
<summary>查看原文（55行）</summary>

```text
    /**
     * 读磁盘，三态返回：
     *   - `null`      确实没有这个文件（首次启动）
     *   - `undefined` 文件在但坏了（解析失败 / 结构不对 / 读不动）
     *   - `object`    正常
     *
     * 三态是必须的：老写法把「没有」和「坏了」都当空，坏了的那次还会被下一次写盘
     * 覆盖成空文件，等于把还能人工抢救的数据直接删了。
     */
    function readDisk() {
        let text;
        try {
            text = readFileSync(file, 'utf8');
        }
        catch (e) {
            /** 只有 ENOENT 才是「确实没有」；EACCES / EIO 之类一律按「不清楚」处理 */
            return e.code === 'ENOENT' ? null : undefined;
        }
        try {
            const raw = JSON.parse(text);
            const ok = raw &&
                typeof raw === 'object' &&
                !Array.isArray(raw) &&
                raw.chats &&
                typeof raw.chats === 'object' &&
                !Array.isArray(raw.chats);
            return ok ? raw : undefined;
        }
        catch {
            return undefined;
        }
    }
    /** 坏文件先另存一份再降级：不备份的话，下一次写盘就把原文件彻底覆盖了 */
    function quarantine() {
        /** 同一份坏文件只隔离一次：`load()` 和首次 `save()` 都会走到这里 */
        if (quarantinedOnce)
            return false;
        quarantinedOnce = true;
        try {
            const bak = `${file}.corrupted.${Date.now()}`;
            copyFileSync(file, bak);
            /** 只留最近 CORRUPT_KEEP 份（文件名里是等长毫秒时间戳，字典序即时间序） */
            const olds = readdirSync(dirname(file))
                .filter((n) => n.startsWith('sessions.json.corrupted.'))
                .sort()
                .slice(0, -CORRUPT_KEEP);
            for (const n of olds) {
                try {
                    unlinkSync(join(dirname(file), n));
                }
                catch {
                    /* 删不掉就算了，不能因为清理失败把启动搞挂 */
                }
            }
            log(`会话映射损坏（解析失败或结构不对），已备份到 ${bak}`);
```

</details>

**依据 2 · 源码核查**：[src/host.js:11941-11960](https://github.com/roost-qq/dsh-roost/blob/a5b4ac9ef1efe2c90db5124fd47bb459ef1bce35/src/host.js#L11941-L11960)

宿主认证声明。

<details>
<summary>查看原文（20行）</summary>

```text
            const route = (path, handler, { skipFence = false } = {}) => {
                try {
                    return ctx.webServer.register({
                        kind: 'exact',
                        path: API + path,
                        /**
                         * **宿主路由鉴权声明**（DSH 0.2.3-alpha.1 起生效，旧宿主忽略）。
                         *
                         * 0.2.3 起 `webServer.register` 的 `auth` 默认是 `required`，宿主会在
                         * 调用 handler **之前**完成鉴权，并把准入 Peer 作为 handler 第三个
                         * 参数传进来（`docs/upgrade-guide/v0.2.2-rc.2/connection-page-peer`）。
                         * 旧宿主（0.2.2-rc.1 及之前）的 `register` 只做 `table.set(path, route)`，
                         * 不认识这个字段也不会报错，所以两代宿主可以共用同一份声明。
                         *
                         * `anonymous` 只给扩展静态页：iframe 导航带不了凭据，宿主对匿名路由
                         * 仍会做 Host/Origin 来源检查（不是完全不判）。
                         */
                        auth: skipFence ? 'anonymous' : 'required',
                        handler: (req, res, peer) => {
                            /**
```

</details>

**依据 3 · 源码核查**：[src/host.js:11983-12004](https://github.com/roost-qq/dsh-roost/blob/a5b4ac9ef1efe2c90db5124fd47bb459ef1bce35/src/host.js#L11983-L12004)

较新宿主与旧宿主的不同身份路径。

<details>
<summary>查看原文（22行）</summary>

```text
                            if (!skipFence) {
                                /**
                                 * **新宿主：Peer 由宿主交回，直接用，别再二次鉴权。**
                                 *
                                 * 0.2.3 起 webServer 已经按 `auth` 做完准入，handler 第三参数就是
                                 * 那个 Peer。以前这里会再调一次 `fence(req)` → `connection.admit()`，
                                 * 等于对同一个请求鉴权两次；新版 `admit()` 要求
                                 * `ConnectionTrustRequest` 形状，与裸 `IncomingMessage` 不完全一致，
                                 * 会误判成未授权 → 面板所有接口 403，前端只看到「读不到宿主状态」。
                                 */
                                if (peer) {
                                    req[PEER] = peer;
                                    const kind = peer?.principal?.kind;
                                    if (kind !== undefined && kind !== 'owner') {
                                        log.warn(`面板 API 拒绝 ${path}：调用方不是本机所有者`);
                                        return send(res, 403, { ok: false, message: '调用方不是本机所有者' });
                                    }
                                }
                                else {
                                    /**
                                     * **旧宿主：没有 Peer 参数，走原来的栅栏。**
                                     *
```

</details>

**依据 4 · 作者声明**：[README.md:95-120](https://github.com/roost-qq/dsh-roost/blob/a5b4ac9ef1efe2c90db5124fd47bb459ef1bce35/README.md#L95-L120)

作者说明向导、通道和凭据。

<details>
<summary>查看原文（26行）</summary>

````text
**你需要**：DSH 桌面版 / Web 组合（要有 `sessionController` 和 `agents`）、Node 22+、一个 QQ 开放平台机器人（AppID / AppSecret）。Roost 不用提前准备 —— 首次启动向导里会装。

### 1. 装插件

DSH 插件市场里输入包名 `dsh-roost`，或命令行：

```bash
dsh plugin --profile web add dsh-roost
```

从源码装也行：`git clone https://github.com/roost-qq/dsh-roost.git`（零依赖，不用 `npm install`）。

### 2. 找到入口

装好后**首次打开面板会强制走一遍「首次接入向导」**：新装和老版本升级都会弹，因为这一版移除了 ai-chat 中间层，老配置的接入方式已不存在，不重接就是哑的。四步：接入说明 → 确认 Roost 装好并启动 → 一键直连 → 自测完成。**完成必须由后端真跑一次直连自测**，前端点「完成」只是发请求，不能自己宣布成功。老版本 Roost 没有外接协议时可以「暂时跳过」进面板去升级，概览页会一直提示。

之后在 **DSH 侧栏「Roost → 接入」** 是六步路径，能自动的都自动做掉：

| 步 | 做什么                    | 自动？                         |
| - | ---------------------- | --------------------------- |
| 1 | 装 Roost（下载解压，零依赖）      | ✅ 点一下 · 已装过可点「已装过？」填路径绑定    |
| 2 | 启动 Roost               | ✅ 点一下（没填凭据也能起，正好用来扫码）       |
| 3 | 扫码 / 填 AppID、AppSecret | ✋ 开放平台拿；存完自动重启 Roost 让新凭据生效 |
| 4 | 一键直连（推荐）              | ✅ 点一下：自动开协议、生成密钥、读回真实端口      |
| 5 | 去群里说句话                 | ✋ 群主在手机 QQ 开「接收所有消息」+ 机器人进群 |
| 6 | 配置主人                   | ✅ 点一下，直接跳到 Roost 面板的「主人与群组」 |
````

</details>

**依据 5 · 作者声明**：[README.md:136-144](https://github.com/roost-qq/dsh-roost/blob/a5b4ac9ef1efe2c90db5124fd47bb459ef1bce35/README.md#L136-L144)

作者说明留存及可选语音去向。

```text
## 安全与隐私

| 关注点             | 实际情况                                                                                                                                                         |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **不是插件沙箱**      | 权限层约束的是「AI 这一轮能调哪些工具」，不是「插件代码能做什么」。dsh-roost 作为 DSH 插件运行在你的账户下，拥有与本机同等的文件、命令和网络权限。真要隔离只能靠外部进程 + 系统级沙箱，本项目没有做。详见 [手册 · 权限](docs/USER-MANUAL.md#权限ai-知道是谁在说话)。 |
| **数据都在本机**      | 配置、记忆、日记、图谱、人格、表情包默认在 `~/.dsh/dsh-roost/`，可用 `DSH_ROOST_DATA` 改目录；不上传、不共享。备份 zip 也只写到你自己指定的位置。                                                               |
| **绑定 QQ 号完全自愿** | QQ 官方接口不提供 QQ号 / 群号，本项目不会获取、推算或抓取；号码只来自本人主动提供。不绑定不影响任何功能，昵称候选只提示不自动绑。详见 [手册 · 账号迁移](docs/USER-MANUAL.md#账号迁移v100)。                                           |
| **语音会发文本给谁**    | 本地 `sherpa` 完全离线；微软 `edge` 会把要念的文本发到微软服务器；OpenAI 兼容 / 小米 MiMo 发给你自己填的上游。不配 TTS 就完全静默。                                                                        |
| **密钥**          | `server.token` 是固定服务（`/v1` 控制面、TTS）的共享密钥；`roostHost.token` 是外接协议的 bearer 凭证，两者都别贴进 issue 或截图。                                              |
```

#### 缺口

- 未验证真实内核版本、路由权限、账户接入恢复或备份。
  **影响**：数据及复接不能只靠配置页状态判断。
  **进一步探讨**：先在隔离 profile 用本地模拟端区分宿主、内核与传输自测。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 一条测试回复能说明长期采用值得吗？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

采用需要启动宿主和内核、设置模型与权限、管理本地备份和凭据，并查看失败、重复、延迟及潜在的额外模型和语音费用。首次接入依赖多，长期要留心升级和本地数据。只建议观察本地试运行或测试会话；先限制真实外部动作，再确认关闭通道不会漏在途回执。

假设是持久映射和声明式工具权限能减少重连后的上下文投诉，又不会让否决或未知动作留在不可见状态。固定同一私聊及测试事件，分别以原有聊天工具与 DSH 接入观察对照，记录重启会话身份、消息影子和实际回执、权限说明及人工时间。模拟未知状态时以账本可以解释为合格。若跨会话资料混淆、外部动作无法确认，继续原流程并取消自动接入。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:95-120](https://github.com/roost-qq/dsh-roost/blob/a5b4ac9ef1efe2c90db5124fd47bb459ef1bce35/README.md#L95-L120)

作者说明安装与独立账号手续。

<details>
<summary>查看原文（26行）</summary>

````text
**你需要**：DSH 桌面版 / Web 组合（要有 `sessionController` 和 `agents`）、Node 22+、一个 QQ 开放平台机器人（AppID / AppSecret）。Roost 不用提前准备 —— 首次启动向导里会装。

### 1. 装插件

DSH 插件市场里输入包名 `dsh-roost`，或命令行：

```bash
dsh plugin --profile web add dsh-roost
```

从源码装也行：`git clone https://github.com/roost-qq/dsh-roost.git`（零依赖，不用 `npm install`）。

### 2. 找到入口

装好后**首次打开面板会强制走一遍「首次接入向导」**：新装和老版本升级都会弹，因为这一版移除了 ai-chat 中间层，老配置的接入方式已不存在，不重接就是哑的。四步：接入说明 → 确认 Roost 装好并启动 → 一键直连 → 自测完成。**完成必须由后端真跑一次直连自测**，前端点「完成」只是发请求，不能自己宣布成功。老版本 Roost 没有外接协议时可以「暂时跳过」进面板去升级，概览页会一直提示。

之后在 **DSH 侧栏「Roost → 接入」** 是六步路径，能自动的都自动做掉：

| 步 | 做什么                    | 自动？                         |
| - | ---------------------- | --------------------------- |
| 1 | 装 Roost（下载解压，零依赖）      | ✅ 点一下 · 已装过可点「已装过？」填路径绑定    |
| 2 | 启动 Roost               | ✅ 点一下（没填凭据也能起，正好用来扫码）       |
| 3 | 扫码 / 填 AppID、AppSecret | ✋ 开放平台拿；存完自动重启 Roost 让新凭据生效 |
| 4 | 一键直连（推荐）              | ✅ 点一下：自动开协议、生成密钥、读回真实端口      |
| 5 | 去群里说句话                 | ✋ 群主在手机 QQ 开「接收所有消息」+ 机器人进群 |
| 6 | 配置主人                   | ✅ 点一下，直接跳到 Roost 面板的「主人与群组」 |
````

</details>

**依据 2 · 作者声明**：[README.md:169-185](https://github.com/roost-qq/dsh-roost/blob/a5b4ac9ef1efe2c90db5124fd47bb459ef1bce35/README.md#L169-L185)

作者给出从宿主到 QQ 的排查区别。

<details>
<summary>查看原文（17行）</summary>

```text
先看**概览 → 直连状态**：`seq` 不动就是事件没进来，`state=error` 会带出具体原因（常见是 Roost 没开外接协议、token 对不上、依赖 `ws` 没装）。固定服务的 `server.token` 不对会让 `/capabilities`、`/tts` 返 401；端口被占用时会自动顺延（`lease.js`），以启动日志和面板为准，**不是固定 17321**。还没走完首次接入向导的话，先走完它。详见 [手册 · 配置](docs/USER-MANUAL.md#配置)。

</details>

<details>

<summary>「逐条权限」是不是把插件关进沙箱了</summary>

不是。它只约束「AI 这一轮能调哪些工具」，插件代码本身运行在你账户下，拥有与本机同等的文件、命令和网络权限。见 [安全与隐私](#安全与隐私)。

</details>

<details>

<summary>DeepSeek 抽风 / 502 了怎么办</summary>

**模型服务挂了插件救不了**。网关 502 时补重试能救回一部分，整体挂掉只能等它恢复；这种时候插件回一句「模型服务那边暂时抽风了」，不会把内部报错糊给你。可以先点面板「概览」里的**跑一次自测**——它不经过 QQ，直接跑一轮 DSH 对话，能区分是「会话建不起来」还是「QQ 那半边没通」。
```

</details>

**依据 3 · 源码核查**：[src/delivery.js:17-41](https://github.com/roost-qq/dsh-roost/blob/a5b4ac9ef1efe2c90db5124fd47bb459ef1bce35/src/delivery.js#L17-L41)

设计区分账本和模式。

<details>
<summary>查看原文（25行）</summary>

```text
 * ── 状态机 ──
 *
 *   waiting ──查一次──┬── pending / audited ──→ 还是 waiting（下次再问）
 *                     ├── sent ───────────────→ sent
 *                     ├── failed ─────────────→ failed（含审核驳回，带 code）
 *                     ├── unknown ────────────→ unknown（**永不重发**）
 *                     └── gone ───────────────→ gone（账本里没这条，放弃跟踪）
 *
 * 三个非显然的点：
 *
 * 1. **`unknown` 和 `failed` 要分开。** `failed` 是「确定没发出去」，
 *    可以再发一次；`unknown` 是「不知道发没发」——重发可能让用户收到两条。
 *    这两者在面板上必须长得不一样，否则人会按错按钮。
 *
 * 2. **查询失败（网络/插件没起）不等于发送失败。** 保持 `waiting` 下次再问，
 *    绝不能因为「问不到」就结案——那会把一条其实发出去的消息记成没发。
 *
 * 3. **`gone` 要放弃而不是重试。** 账本里没有这条记录的原因很多
 *    （插件没开账本、框架太老、记录过了保留期），无论哪种，继续问都是白问。
 *
 * ── 为什么不复用 `awake` 的 state ──
 *
 * `awake.json` 存的是「这个群今天说了几次、下次什么时候能说」——是**节奏**。
 * 这里存的是「某一条消息的归宿」——是**账**。两者生命周期差一个数量级
 * （节奏按天滚，账要留几天给人核对），混在一起以后谁都不敢清。
```

</details>

**依据 4 · 源码核查**：[src/turn.js:689-702](https://github.com/roost-qq/dsh-roost/blob/a5b4ac9ef1efe2c90db5124fd47bb459ef1bce35/src/turn.js#L689-L702)

对续推与重复回应的条件。

<details>
<summary>查看原文（14行）</summary>

```text
        /**
         * **上游错误（502/429/超时）在插件层再试一次。**
         *
         * 为什么 DSH 重试 5 次了还要我们再试：
         * DSH 的重试是**同一个请求**连发 5 次，退避最长 7.8 秒，
         * 全程都在同一个连接上——上游要是整个网关挂了 30 秒，它 5 次全挂。
         * 我们这里等几秒**重新投一轮**，等于给它一个「上游恢复了」的窗口。
         *
         * 只对 upstream 重试：blocked（要人工处理）、empty（模型没说话）、
         * busy（上一轮还在跑）重试都没意义，重投只会让群里刷屏。
         *
         * **只在这一轮一个字都没吐出来时才重投**（`hadOutput`）。
         * 吐了一半才断的，重投等于让人收到两条半截话——
         * 那不是「间隔太短」，那是自己制造重复回复。
```

</details>

#### 缺口

- 没有同版本官方账号、真实回执或长期资源数据。
  **影响**：无法确认群聊和多账户的长期质量。
  **进一步探讨**：先以本地试运行对照，保留已知状态与拒绝测试。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
