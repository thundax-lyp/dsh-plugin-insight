# Live VibeCoding

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[d34f72e](https://github.com/Deiael/dsh-live-vibeCoding/tree/d34f72e04023fdcef6d95ca23a7cd41ee498dbc5)

<!-- BEGIN META -->
[![GitHub ★ 105](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=105&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Deiael/dsh-live-vibeCoding)
<!-- END META -->

> **功能**：让 DSH Agent 主持 B 站直播，响应弹幕、礼物与点播，并提供带角色、字幕和语音的 OBS 舞台。

> **亮点**：[Q01](#research-q01) 与 [Q02](#research-q02) 支持的组合价值是把较重要的观众事件、会话正文字段与节目输出连起来。操作者可在控制台查看会话和媒体阶段，再用本机舞台彩排。

> **主要限制**：[Q03](#research-q03) 与 [Q04](#research-q04) 显示真实推流包含房间状态变更，主播工具也能触发账号私信和公开评论。文本清洗和节流能处理部分条件，不能证明每个外发内容都经操作者确认。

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
  - [Q01 · 插件给主播多提供了哪些可查能力，哪些由上游继承？](#detail-section-11)
  - [Q02 · 弹幕怎样变成可见、可听输出，直播游戏交接有何边界？](#detail-section-12)
  - [Q03 · 本地彩排和真实开播有何依赖、失败恢复和外部影响？](#detail-section-13)
  - [Q04 · 观众信息及账号动作如何约束？](#detail-section-14)
  - [Q05 · 如何验证对外账号动作的操作授权更可控？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：希望用 DSH 角色辅助 B 站直播的操作者，可把部分弹幕、礼物、点播和角色播报交给会话和舞台，再从控制台核对状态。

主播手工用 OBS、弹幕助手和素材也能搭建节目，仍需在几类入口之间来回核对。就项目内部而言，舞台运行时及 OBS/B 站接线由 README 归于上游 dsh-livestream，未取得可验证的上游版本对照。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 房间事件选择 | 处理部分弹幕、礼物和新观众 | 依赖房间连接与当前注意力尺度 |
| 主播与游戏会话 | 按角色路由事件及游戏请求 | 游戏侧能力依赖 dsh-game |
| 字幕及语音 | 将正文送进舞台并可选合成语音 | TTS 凭据和模型可用性影响有声效果 |
| 本地彩排 | 以模拟观众走本地节目链 | 仍需 DSH 模型；不发送正式推流 |
| OBS 推流 | 发送舞台画面到 B 站 | 同机舞台，平台权限和停播需核对 |
| 点播 | 将视频排队并接收舞台回执 | 播放成功须有实际节目侧检查 |
| 账号工具 | 查询资料、私信或评论 | 使用实际账号，需独立授权与用量控制 |
| 观众记忆 | 为选定房间保存跨场次上下文 | 支持局部退出，并不定义其他服务的数据删除 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容的 DSH Web 或 desktop profile 和模型 | 彩排必需 | 装载控制台及主播会话 | 无法通过正常角色回复验收 |
| 舞台进程及本机访问 | 本地画面必需 | 浏览器舞台和回执 | 无法核实观众侧画面 |
| OBS Studio | 推流必需 | 捕获舞台并推流 | 只能检查本地舞台和会话 |
| B 站有效账号及分区与平台认证 | 正式推流必需 | 房间、标题封面、推流申请 | 可能提示需人工认证或改配置 |
| 豆包 TTS 路由与凭据 | 有声输出必需 | 生成音频及字幕时间线 | 保留无语音输出路径 |
| dsh-game | 主播的独立游戏操作所需 | 提供游戏侧预设工具 | 无法证明游戏能实际操作 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 建立本地场景 | 主播选择独立配置并关闭外部推流 | 控制台、主播会话和舞台可访问 |
| 彩排 | 主播模拟房间事件，观察话题、字幕和媒体回执 | 对账事件与输出，确认超时和结束状态 |
| 核对 OBS | 主播需要时预览本机浏览器源 | 画面和声音由独立 OBS 观察确认 |
| 结束 | 操作者结束彩排；真实推流由操作者同时查 OBS 与平台 | 两边状态和退出结果都可回读 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 浏览器源、DSH 模型与 OBS 所需设备 | 配 profile、角色、布局及音频 | 未测初次彩排耗时 |
| 持续使用 | 网络、模型、可选 TTS 和媒体处理 | 监督节目与数据保留，处理账号状态 | 真实单场用量和费用未知 |
| 失败恢复 | 重启 OBS 或停播所耗资源 | 复查推流、账号、会话与舞台 | 线上中断持续时间未测 |
| 退出 | 单独处理已保存数据和本地服务 | 分别确认停推及房间状态 | 卸掉宿主入口不等于外部推流已停 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 事件变成角色回应 | 有事件筛选、会话递交和舞台队列 | 延时、忙态漏接和实际节目质量 |
| 点播及音视频 | 支持队列、真实播放回执和无观察者分支 | 目标终端的解码及观众侧实际播放 |
| 房间与推流协作 | 显式启动阶段、健康检查及停止路径 | 真实平台可用性和多环节故障恢复 |
| 账号作用约束 | 名单、限流、登录检查及错误返回 | 实际宿主审批部署、同版授权表现 |

> **思考**：[Q03](#research-q03) 与 [Q04](#research-q04) 显示真实推流包含房间状态变更，主播工具也能触发账号私信和公开评论。文本清洗和节流能处理部分条件，不能证明每个外发内容都经操作者确认。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 与 [Q02](#research-q02) 支持的组合价值是把较重要的观众事件、会话正文字段与节目输出连起来。操作者可在控制台查看会话和媒体阶段，再用本机舞台彩排。

[Q02](#research-q02) 的观察者回执和共享麦克风把回复生成、音频合成和节目呈现分成可定位阶段，适合排查真实输出与模拟时间推进的差异。故障状态还依赖 DSH 和 OBS 的真实运行情况。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 与 [Q04](#research-q04) 显示真实推流包含房间状态变更，主播工具也能触发账号私信和公开评论。文本清洗和节流能处理部分条件，不能证明每个外发内容都经操作者确认。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 建议先断开生产账号并关闭推流，用本地模拟确认字幕和媒体回执。正式采用前须能在 OBS 与平台独立查停播，并确认是否开放私信、评论及记忆等权限。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持宿主挂载、房间事件路由、字幕/语音和账号工具的设计。当前版未验证推流、到达率、对外操作或真实成本。逐项绑定对外动作的确认是待验证设计。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、build.mjs、lib/index.js、package.json、src/console/client.tsx、README.md、src/body/show.ts、src/dsh/agent.ts、src/body/player.ts、src/console/console.tsx、src/dsh/index.ts、src/body/server.ts、src/body/broadcast.ts、src/dsh/runtime.ts、src/core/safety.ts、src/core/attention/attention.ts、src/body/dm.ts、src/body/social.ts、src/core/memory/memory.ts、src/core/memory/store.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：只对固定源码做挂载、直播主链、账户操作、阶段记忆和恢复抽查。未安装或连接模型、真实账号、OBS、B 站及游戏。未全面检查所有账号工具和外部合规条件。
- 下一步：用模拟事件和无账号配置对齐事件、会话及舞台回执，记录取消和退出结果。若另行安排真实直播，需要由主播核对平台房间、OBS 和账号动作授权。

**分析版本**

- **仓库**：[Deiael/dsh-live-vibeCoding](https://github.com/Deiael/dsh-live-vibeCoding)
- **版本号**：0.1.0（[固定提交 d34f72e](https://github.com/Deiael/dsh-live-vibeCoding/tree/d34f72e04023fdcef6d95ca23a7cd41ee498dbc5)）
- **版本日期**：2026-11-02（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 提出将真实发信和发评绑定到经操作者确认的动作、对象和最终文本。优先检查宿主能否提供等价控制，再用模拟账号评估新增价值。

用模拟事件和无账号配置对齐事件、会话及舞台回执，记录取消和退出结果。若另行安排真实直播，需要由主播核对平台房间、OBS 和账号动作授权。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 2 | 113 | — | — | 1195 |
| .mjs | source | 1 | 75 | 61 | 8 | — |
| .js | source | 8 | 21014 | 18873 | 2333 | — |
| .ts | source | 56 | 13374 | 10559 | 1784 | — |
| .tsx | source | 5 | 2924 | 2463 | 233 | — |
| .ts | test | 23 | 2255 | 2019 | 78 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Deiael/dsh-live-vibeCoding/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/Deiael/dsh-live-vibeCoding/issues?q=is%3Aissue+created%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Deiael/dsh-live-vibeCoding/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：对使用 DSH 和 OBS 的 B 站主播，核查由观众事件到节目舞台的链路和对外操作边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 插件给主播多提供了哪些可查能力，哪些由上游继承？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

适合已有 DSH 主播角色、经常要在 B 站看弹幕并同步照顾舞台和点播的操作者。人手方案可用 OBS 浏览器源加弹幕管理，主播或搭档自行筛选和回应。这个固定包将 DSH 会话、角色预设、Web 控制台和 OBS 浏览器舞台作为一套入口，另有按点播排队与当前媒体回执；合格结果应能从模拟事件追到相应字幕、动作或播放，以及操作者能看状态和停播。

README 与 NOTICE 将架构、OBS/B 站集成和舞台运行时归于上游 dsh-livestream。代码可支持组合方式存在，尚不足以量化该 fork 相对上游的原创增量。评估相对手工制作的实质增量是将选中的观众事件、角色会话和舞台反馈连在一起，而非重新创造 OBS。自带角色素材许可独立于 MIT 代码，作者声明不当然适用于其他素材或正式播放。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:7-21](https://github.com/Deiael/dsh-live-vibeCoding/blob/d34f72e04023fdcef6d95ca23a7cd41ee498dbc5/package.json#L7-L21)

发布包分开导出根、Agent 和 Web 入口，带舞台及素材。

<details>
<summary>查看原文（15行）</summary>

```text
  "exports": {
    ".": "./lib/index.js",
    "./agent": "./lib/agent.js",
    "./client": "./lib/client.js",
    "./package.json": "./package.json",
    "./repair": "./lib/repair.js"
  },
  "main": "./lib/index.js",
  "files": [
    "lib",
    "stage",
    "assets",
    "cordis.patch.yml",
    "README.md",
    "LICENSE"
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:1-16](https://github.com/Deiael/dsh-live-vibeCoding/blob/d34f72e04023fdcef6d95ca23a7cd41ee498dbc5/cordis.patch.yml#L1-L16)

根及主播 persona 预设进入 DSH。

<details>
<summary>查看原文（16行）</summary>

```text
# 根插件：舞台服务器和控制台路由
- insert:
    - id: dsh-live-farben
      name: dsh-live-vibecoding
    # 专门的 agent 预设「鱼煲直播」：只带直播工具，不带文件和 shell
    - id: preset-dsh-live-farben
      name: '@deepseek-ai/dsh-agent-preset'
      config:
        id: dsh-live-farben
        name: 鱼煲直播
        description: 让大肥鱼在 B 站直播间当主播：回弹幕、谢礼物、欢迎新观众
        order: 11
        plugins:
          - id: persona
            name: '@deepseek-ai/dsh-persona'
            config:
```

</details>

**依据 3 · 源码核查**：[cordis.patch.yml:60-70](https://github.com/Deiael/dsh-live-vibeCoding/blob/d34f72e04023fdcef6d95ca23a7cd41ee498dbc5/cordis.patch.yml#L60-L70)

直播子插件与独立游戏预设有明确挂载。

<details>
<summary>查看原文（11行）</summary>

```text
          - id: dsh-live-farben-agent
            name: dsh-live-vibecoding/agent
    # 游戏线「鱼煲直播·游戏线」：直播时另一个对话里的她专门玩游戏（直播间的事由「鱼煲直播」那个对话回，两边同时进行）
    - id: preset-dsh-live-farben-game
      name: '@deepseek-ai/dsh-agent-preset'
      config:
        id: dsh-live-farben-game
        name: 鱼煲直播·游戏线
        description: 直播时专门玩游戏的鱼煲（开播时控制台自动开好，直播间的事由「鱼煲直播」回）
        order: 12
        plugins:
```

</details>

**依据 4 · 源码核查**：[src/console/client.tsx:29-45](https://github.com/Deiael/dsh-live-vibeCoding/blob/d34f72e04023fdcef6d95ca23a7cd41ee498dbc5/src/console/client.tsx#L29-L45)

侧栏和控制台槽位有真实接线。

<details>
<summary>查看原文（17行）</summary>

```text
export function apply(ctx: ClientContext): void {
  ctx.effect(() => {
    const tag = document.createElement('style');
    tag.dataset.plugin = 'dsh-live-farben';
    tag.textContent = CONSOLE_CSS;
    document.head.append(tag);
    return () => tag.remove();
  }, 'dsh-live-farben styles');
  bindConsole(ctx);
  // 凭据（B 站 Cookie、豆包密钥）：有凭据服务的部署才能在控制台里填。
  // DSH 的服务是 ctx 上的访问器，不能展开复制 ctx，凭据单独交给控制台
  ctx.inject(['remote.credentials'], (sub) => {
    bindCredentials(sub.remote.credentials);
    sub.effect(() => () => bindCredentials(null), 'dsh-live-farben credentials');
  });
  ctx.slots.inject('main', () => ctx.slots.register({ name: 'main', key: PANEL_ID }, Console));
  ctx.slots.inject('sidebar.panellist', () => ctx.slots.register({ name: 'sidebar.panellist', id: PANEL_ID, order: 2, label: () => '直播' }, BroadcastIcon));
```

</details>

**依据 5 · 作者声明**：[README.md:72-76](https://github.com/Deiael/dsh-live-vibeCoding/blob/d34f72e04023fdcef6d95ca23a7cd41ee498dbc5/README.md#L72-L76)

作者声明上游归属与角色资源许可。

```text
## Credits / 致谢

This plugin is a fork/derivative of **dsh-livestream** (MIT). Thanks to its authors for the original architecture, OBS/Bilibili integration and stage runtime.

Bundled character art is licensed as stated inside the character pack (CC BY-NC-SA 4.0). It is not part of the MIT-licensed code.
```

#### 缺口

- NOTICE 只给出通用 GitHub 入口，没有可定位上游提交。
  **影响**：无法逐项归属机制的 fork 增量。
  **进一步探讨**：取得上游固定版本后按入口、媒体队列和游戏交接逐链比对。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 弹幕怎样变成可见、可听输出，直播游戏交接有何边界？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

连接房间后，Hub 事件交给 LiveShow。黑名单事件在这一层返回，正常事件进入注意力选择并作为舞台事件广播，指定房间和正常观众才进入当前直播记忆。导演调度优先处理主人等优先话题，再由注意力层从房间事件选题。有主播会话句柄时用 followup 或在有 steer 能力时于中途递交。打开、中止等重要话题在会话不在线时回队，普通话题没有同等重放保障。

主播输出按会话与事件序号去重，抓正文、拆分表情，排给共享麦克风。合成失败明示日志后仍可推字幕事件，语音载荷可为空；同时可等舞台回执。点播在舞台收到真实播放回执后才有相应信号，没有舞台观察者时也会按时长推进，所以彩排推进不能替代实际观众侧播放证据。另一个游戏会话来自 dsh-game 预设依赖；交接开始后主播当轮后续正文不出声，游戏线负责响应。缺游戏会话时工具返回不可用，控制台能建立直播会话也不能据此证明游戏可玩。

#### 证据与依据

**依据 1 · 源码核查**：[src/body/show.ts:350-383](https://github.com/Deiael/dsh-live-vibeCoding/blob/d34f72e04023fdcef6d95ca23a7cd41ee498dbc5/src/body/show.ts#L350-L383)

真实房间观察、模拟输入及黑名单/记忆/舞台分流。

<details>
<summary>查看原文（34行）</summary>

```text
  connect(roomId: number, cookie: string, rememberViewers = false): LiveStatus {
    this.rememberViewers = rememberViewers;
    this.unsubscribe?.();
    const status = this.hub.connect({ platform: 'bilibili', roomId, cookie });
    this.roomId = roomId;
    this.unsubscribe = this.hub.subscribe((event, isUpdate) => this.observe(event, isUpdate));
    if (!this.roomTimer) this.roomTimer = setInterval(() => this.syncRoom(), 1000);
    return status;
  }

  disconnect(): void {
    this.unsubscribe?.();
    this.unsubscribe = null;
    this.hub.disconnect();
    this.roomId = null;
    if (this.roomTimer) clearInterval(this.roomTimer);
    this.roomTimer = null;
  }

  /** 测试用：不连直播间也能往里塞事件（控制台的「模拟观众」） */
  inject(event: LiveEvent): void {
    // 先订阅再塞：反过来的话，没连直播间时塞的第一条事件谁也收不到（彩排里第一位进场的观众没被欢迎）
    if (!this.unsubscribe) this.unsubscribe = this.hub.subscribe((e, isUpdate) => this.observe(e, isUpdate));
    this.hub.ingest(event);
  }

  private observe(event: LiveEvent, isUpdate: boolean): void {
    if (this.isBlocked(event.user.id)) return;
    const now = Date.now();
    this.attention.observe(event, isUpdate, now);
    // 只记自己直播间的观众（主人在控制台勾了的）；模拟观众（控制台彩排）不记
    if (this.onAir && this.memoryStream && !event.user.id.startsWith(SIMULATED_PREFIX)) this.memory.observe(event, isUpdate, now);
    const shown = toStage(event);
    if (shown) this.stage.broadcast({ type: 'live', event: shown, isUpdate });
```

</details>

**依据 2 · 源码核查**：[src/body/show.ts:1259-1264](https://github.com/Deiael/dsh-live-vibeCoding/blob/d34f72e04023fdcef6d95ca23a7cd41ee498dbc5/src/body/show.ts#L1259-L1264)

主人和开闭场优先于从事件挑话题。

```text
  /** 直播间里真的有事：主人的话、开场、谢幕，和注意力层挑的弹幕、礼物（不含「没人说话，自己找话说」） */
  private takeLive(now: number): Topic | null {
    const body = this.priority.shift();
    if (body) return { ...body, id: `p-${now}`, priority: 200, heat: this.attention.heat(now), createdAt: now };
    const topic = this.attention.next(now);
    return topic && topic.kind !== 'idle' ? topic : null;
```

**依据 3 · 源码核查**：[src/body/show.ts:1355-1369](https://github.com/Deiael/dsh-live-vibeCoding/blob/d34f72e04023fdcef6d95ca23a7cd41ee498dbc5/src/body/show.ts#L1355-L1369)

会话不可用时只将部分话题塞回。

<details>
<summary>查看原文（15行）</summary>

```text
    this.pushing = true;
    this.setBrain('thinking', topicLabel(topic));
    try {
      const style = this.options.styleLine?.();
      const outgoing = style ? `${style}\n\n${text}` : text;
      const ok = await this.hooks.push(this.brainSession!, outgoing, midTurn);
      if (!ok) {
        // 她的会话不在线（DSH 重启过、会话被关了）：要紧的事放回去，等控制台重新开播
        if (topic.kind === 'opening' || topic.kind === 'ending' || topic.kind === 'owner') this.priority.unshift(topic);
        this.setBrain('away', '她的会话不在线');
        return false;
      }
      this.turnRunning = true;
      this.turnSince = Date.now();
      if (topic.kind === 'ending') this.endingPushed = true;
```

</details>

**依据 4 · 源码核查**：[src/dsh/agent.ts:197-210](https://github.com/Deiael/dsh-live-vibeCoding/blob/d34f72e04023fdcef6d95ca23a7cd41ee498dbc5/src/dsh/agent.ts#L197-L210)

查找真实会话句柄后发消息。

<details>
<summary>查看原文（14行）</summary>

```text
 * 往她的会话里推一条消息并唤醒她；会话不在线返回 false。
 * 平时用 followup（排到下一轮：她这一轮做完再看）；now 用 steer（插进这一轮的下一步：
 * 她在玩游戏时一轮可以很长，用 followup 的话直播间的事要等她这一轮停下才看得到）
 */
async function push(ctx: AgentContext, sessionId: string, text: string, now = false): Promise<boolean> {
  const agents = ctx.get?.('agents');
  const found = agents?.get?.(sessionId);
  const agent = found?.followup ? found : found?.agent;
  if (!agent?.followup) return false;
  // 和 DSH 自己的 createUserMessage 一样：带 id、role，冻结（消息进会话后不能再改）
  const message = Object.freeze({ id: randomUUID(), role: 'user', content: [{ type: 'text', text }], source: { kind: 'dsh-live-farben' } });
  if (now && agent.steer) await agent.steer(message);
  else await agent.followup(message);
  return true;
```

</details>

**依据 5 · 源码核查**：[src/dsh/agent.ts:139-169](https://github.com/Deiael/dsh-live-vibeCoding/blob/d34f72e04023fdcef6d95ca23a7cd41ee498dbc5/src/dsh/agent.ts#L139-L169)

正文去重、交接抑制、表情分段与发音。

<details>
<summary>查看原文（31行）</summary>

```text
    } else if (event?.type === 'assistant/message') {
      countUsage(total, event);
      const key = `${sessionId}:${event.seq}`;
      if (voiced.has(key)) continue;
      voiced.add(key);
      const handedOff = line === 'live' && handOffs.unsaid(sessionId, event);
      let words = wordsOf(event);
      if (line === 'game') {
        const tagged = orderTags(words);
        if (tagged.marks.length) show.markOrders(tagged.marks);
        words = tagged.text;
      }
      if (!words) continue;
      // 小钢炮（维修线）：只把话放进右上角气泡，不出声、不抢鱼煲的麦
      if (line === 'repair') {
        show.repairSay(words);
        continue;
      }
      // 直播线把这件事交给了游戏线（game_side）：这条和这一轮后面写的都不念，由游戏里的她点名回观众
      if (handedOff) {
        show.unsaid(words, '交给游戏线回');
        continue;
      }
      if (line === 'game') {
        gameWords = words.replace(/\[[a-z]+\]/g, '').trim().slice(0, 80);
        publishGameNow();
      }
      // 交给嘴排队念（嘴一次念一句，按交来的先后），不在这里等念完：
      // 「这一轮结束了」要马上让导演知道，导演自己看嘴里还排着几句再决定推不推下一件
      for (const part of splitByMood(words, currentMoods())) {
        void show.say(part.text, part.mood, AbortSignal.timeout(300_000), line).catch((err) => hooks.log('warn', `念她的话出错：${(err as Error).message}`));
```

</details>

**依据 6 · 源码核查**：[src/body/show.ts:1460-1483](https://github.com/Deiael/dsh-live-vibeCoding/blob/d34f72e04023fdcef6d95ca23a7cd41ee498dbc5/src/body/show.ts#L1460-L1483)

共享麦克风、合成尝试、无音频时仍有字幕事件。

<details>
<summary>查看原文（24行）</summary>

```text
    return this.stage.withMic(async () => {
      this.speaking += 1;
      this.attention.speechStarted();
      this.setBrain('speaking');
      const start = Date.now();
      try {
        let speech: { audio: Uint8Array; timeline: Array<{ chars: number; atMs: number }> } | null = null;
        // 合成一段平时不到 2 秒：一次最多等 SYNTH_TIMEOUT_MS，卡住了马上再试一次（实测豆包偶尔一个请求一直不回，等满两分钟直播就冷场了）
        for (let attempt = 1; attempt <= 2 && !speech && !signal.aborted; attempt++) {
          try {
            speech = await this.hooks.synthesize(text, AbortSignal.any([signal, AbortSignal.timeout(SYNTH_TIMEOUT_MS)]));
          } catch (err) {
            this.hooks.log?.('warn', `语音合成失败（第 ${attempt} 次）：${(err as Error).message}`);
          }
        }
        const id = randomUUID();
        const estimateMs = estimateSpeechMs(text);
        const done = this.stage.waitSaid(id, estimateMs, signal);
        this.stage.broadcast({
          type: 'say', id, text, mood, estimateMs,
          audio: speech ? Buffer.from(speech.audio).toString('base64') : null,
          ...(speech?.timeline.length ? { timeline: speech.timeline } : {}),
        });
        await done;
```

</details>

**依据 7 · 源码核查**：[src/body/player.ts:77-106](https://github.com/Deiael/dsh-live-vibeCoding/blob/d34f72e04023fdcef6d95ca23a7cd41ee498dbc5/src/body/player.ts#L77-L106)

播放和超时、舞台回执与无观察者分支。

<details>
<summary>查看原文（30行）</summary>

```text
  play(request: PlayRequest, id = randomUUID()): Playing {
    this.clear();
    const video: Playing = { ...request, id, startedAt: Date.now() };
    this.playing = video;
    this.prefetch(null, null);
    this.stage.broadcast({ type: 'media', action: 'play', id: video.id, title: video.title, up: video.up, src: video.src ?? `/video?id=${video.id}`, from: video.fromSec, until: video.untilSec, ...(video.kind ? { kind: video.kind } : {}), ...(video.lyrics ? { lyrics: video.lyrics } : {}) });
    // 舞台页开着：等它回执开始放；没开着（彩排时）按时长放完
    if (this.stage.watchers) this.arm(LOAD_MS, 'error');
    else this.arm((video.untilSec - video.fromSec) * 1000, 'ended');
    return video;
  }

  /** 她让停的：停下、舞台换回聊天布局，不再告诉她放完 */
  stop(): { video: Playing; playedSec: number } | null {
    const video = this.playing;
    if (!video) return null;
    this.clear();
    this.prefetch(null, null);
    return { video, playedSec: this.played(video) };
  }

  /** 舞台的回执：开始放了（按实际位置重新算兜底）、放完了、放不出来（detail：舞台报的原因） */
  report(id: string, state: 'playing' | PlayEnd, positionSec?: number, detail?: string): void {
    const video = this.playing;
    if (!video || video.id !== id) return;
    if (state === 'playing') {
      const at = Number.isFinite(positionSec) ? positionSec! : video.fromSec;
      video.anchor = { sec: at, at: Date.now() };
      this.arm(Math.max(0, video.untilSec - at) * 1000 + GRACE_MS, 'ended');
      video.waiter?.('playing');
```

</details>

**依据 8 · 源码核查**：[src/console/console.tsx:325-338](https://github.com/Deiael/dsh-live-vibeCoding/blob/d34f72e04023fdcef6d95ca23a7cd41ee498dbc5/src/console/console.tsx#L325-L338)

建立主播和辅助会话时允许游戏或维修会话缺席。

<details>
<summary>查看原文（14行）</summary>

```text
  const goLive = () => run(async () => {
    if (!svc) throw new Error('插件还没准备好，刷新一下页面再试。');
    // 推流到 B 站：先开播拿推流码、OBS 推上流（可能要扫码人脸认证），推上了她再开口
    if (settings?.broadcast) {
      await api('broadcast/start', {});
      await waitBroadcast();
    }
    const sessionId = await createBrainSession(svc);
    // 游戏线：没装 dsh-game（预设里没有游戏工具）也开得出来，只是用不上
    const gameSessionId = await createBrainSession(svc, 'game').catch(() => undefined);
    // 小钢炮：维修工，回复只进舞台右上角气泡
    const repairSessionId = await createBrainSession(svc, 'repair').catch(() => undefined);
    localStorage.setItem('dl-line-sessions', JSON.stringify({ game: gameSessionId, repair: repairSessionId }));
    await api('onair', { sessionId, gameSessionId, repairSessionId });
```

</details>

#### 缺口

- 未测真实 OBS 浏览器源与房间负载下端到端延时。
  **影响**：无法判断拥挤直播中被合并或舍弃的事件比例。
  **进一步探讨**：用模拟输入记录事件、Agent、舞台回执时间，在同机 OBS 重复。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 本地彩排和真实开播有何依赖、失败恢复和外部影响？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断

#### 完整回答

低风险的入口是保持推流开关关闭、在无生产账号的独立 DSH profile 里模拟观众。这样可检查会话和舞台，文本仍需要能运行主播模型，真实音频需要 TTS 路由和凭据；OBS 浏览器源若启用，要和插件的仅本机监听舞台能互相访问。这个测试不要求真的建房或发内容。

正式推流先查账号和房间，可能改标题和封面，申请开播后才启动 OBS。账号、分区、平台验证或 OBS 任一环节会阻断，部分外部状态可能已改变。后台启动错误仅记录 phase/error，没有在这条错误路径统一回滚之前的房间操作。用户需分别核对 OBS 已停和平台房间已下播；手动 stop 会尽力分别调用并汇总错误。插件恢复有快照时间和会话解析限制，可接续仍在推的 OBS，也因此不能把宿主重启视为必然停播。

首先投入是角色、模型、舞台和 OBS 配置，实际公开直播还需要账号前置设置。持续成本主要来自模型、TTS、网络及账号操作监督，失败后的房间状态和 OBS 需有人核对。适合个人操作者先验证本地脚本化流程；远程部署、无人值守或正式账号接入仍缺运行和恢复材料。

#### 证据与依据

**依据 1 · 源码核查**：[src/console/console.tsx:325-341](https://github.com/Deiael/dsh-live-vibeCoding/blob/d34f72e04023fdcef6d95ca23a7cd41ee498dbc5/src/console/console.tsx#L325-L341)

推流开关下的两条流程，随后才创建主播及辅助会话。

<details>
<summary>查看原文（17行）</summary>

```text
  const goLive = () => run(async () => {
    if (!svc) throw new Error('插件还没准备好，刷新一下页面再试。');
    // 推流到 B 站：先开播拿推流码、OBS 推上流（可能要扫码人脸认证），推上了她再开口
    if (settings?.broadcast) {
      await api('broadcast/start', {});
      await waitBroadcast();
    }
    const sessionId = await createBrainSession(svc);
    // 游戏线：没装 dsh-game（预设里没有游戏工具）也开得出来，只是用不上
    const gameSessionId = await createBrainSession(svc, 'game').catch(() => undefined);
    // 小钢炮：维修工，回复只进舞台右上角气泡
    const repairSessionId = await createBrainSession(svc, 'repair').catch(() => undefined);
    localStorage.setItem('dl-line-sessions', JSON.stringify({ game: gameSessionId, repair: repairSessionId }));
    await api('onair', { sessionId, gameSessionId, repairSessionId });
    sessionStartedAt.current = Date.now();
    localStorage.setItem('dl-live-session', sessionId);
    await refresh();
```

</details>

**依据 2 · 源码核查**：[src/dsh/index.ts:296-332](https://github.com/Deiael/dsh-live-vibeCoding/blob/d34f72e04023fdcef6d95ca23a7cd41ee498dbc5/src/dsh/index.ts#L296-L332)

彩排会话与外部推流分开，OBS 检查有单独入口。

<details>
<summary>查看原文（37行）</summary>

```text
  route('/api/dsh-live-farben/onair', ['POST'], async (request) => {
    const { sessionId, gameSessionId, repairSessionId } = await body<{ sessionId?: string; gameSessionId?: string; repairSessionId?: string }>(request);
    if (!sessionId) return fail('缺她直播用的会话');
    show.goLive(sessionId, gameSessionId || undefined, repairSessionId || undefined);
    // 先推上流、后开播的：这一场一开始就不是彩排
    if (broadcast.streaming) show.markBroadcast();
    dm.newShow();
    social.newShow();
    return json(state());
  }, 'onair');

  route('/api/dsh-live-farben/offair', ['POST'], () => {
    endShow();
    return json(state());
  }, 'offair');

  // 推流到 B 站：开播拿推流码、OBS 推流（在后台跑，进度看 state().broadcast）
  route('/api/dsh-live-farben/broadcast/start', ['POST'], () => {
    broadcast.start();
    return json(state());
  }, 'broadcast start');

  route('/api/dsh-live-farben/broadcast/stop', ['POST'], async () => {
    await broadcast.stop();
    return json(state());
  }, 'broadcast stop');

  // 检查 OBS：没开就打开（在 DSH 所在的桌面会话里），设好专用配置和场景，回一帧节目画面；不推流
  route('/api/dsh-live-farben/obs/check', ['POST'], async () => {
    try {
      const obs = await connectObs(true);
      try {
        return json({ ok: true, ...(await checkObs(obs, server.url, settings.streamKbps)) });
      } finally {
        obs.close();
      }
    } catch (err) {
```

</details>

**依据 3 · 源码核查**：[src/body/server.ts:74-110](https://github.com/Deiael/dsh-live-vibeCoding/blob/d34f72e04023fdcef6d95ca23a7cd41ee498dbc5/src/body/server.ts#L74-L110)

舞台绑定本机地址并校验访问令牌。

<details>
<summary>查看原文（37行）</summary>

```text
  get url(): string {
    return `http://127.0.0.1:${this.options.port}/?token=${this.options.token}`;
  }

  start(): Promise<void> {
    return new Promise((resolve, reject) => {
      const server = createServer((req, res) => {
        this.handle(req, res).catch((err) => {
          this.options.log?.('warn', `舞台请求出错：${(err as Error).message}`);
          if (!res.headersSent) res.writeHead(500);
          res.end();
        });
      });
      server.requestTimeout = 0;
      server.once('error', reject);
      server.listen(this.options.port, '127.0.0.1', () => {
        server.off('error', reject);
        this.server = server;
        resolve();
      });
    });
  }

  stop(): void {
    this.server?.closeAllConnections();
    this.server?.close();
    this.server = null;
  }

  // ── 请求 ────────────────────────────────────────────

  private async handle(req: IncomingMessage, res: ServerResponse): Promise<void> {
    const url = new URL(req.url ?? '/', 'http://127.0.0.1');
    if (url.searchParams.get('token') !== this.options.token) {
      res.writeHead(401, { 'content-type': 'text/plain; charset=utf-8' });
      res.end('舞台地址不对：请从 DSH 的直播控制台复制完整地址（带 token）。');
      return;
```

</details>

**依据 4 · 源码核查**：[src/body/broadcast.ts:78-110](https://github.com/Deiael/dsh-live-vibeCoding/blob/d34f72e04023fdcef6d95ca23a7cd41ee498dbc5/src/body/broadcast.ts#L78-L110)

后台推进及失败状态，外部标题和封面修改早于 OBS。

<details>
<summary>查看原文（33行）</summary>

```text
  /** 开播并推流；在后台跑，进度看 status()。已经在跑就什么也不做 */
  start(): void {
    if (this.state.phase === 'preparing' || this.state.phase === 'face' || this.state.phase === 'streaming') return;
    this.cancelled = false;
    this.set({ phase: 'preparing', step: '检查 B 站登录', faceQr: null, error: null, health: null });
    void this.run().catch((err) => {
      this.set({ phase: 'error', step: '', faceQr: null, error: (err as Error).message });
      this.options.log?.('warn', `推流失败：${(err as Error).message}`);
    });
  }

  private async run(): Promise<void> {
    const cookie = await this.options.cookie();
    if (!cookie) throw new Error('还没有 B 站 Cookie：在设置里填上开播账号的 Cookie');
    const room = new BiliRoom(cookie);
    const me = await room.whoami();
    if (!me.loggedIn) throw new Error('B 站 Cookie 失效了：重新登录 B 站，复制新的 Cookie 填到设置里');

    this.set({ step: '准备直播间' });
    const roomId = await room.ensureRoom();
    this.set({ roomId });
    this.options.onRoom(roomId);

    const pre = await room.preLive();
    const areaId = this.options.areaId() ?? pre.areaId;
    if (!areaId) throw new Error('还没选直播分区');
    const title = this.options.title();
    if (title) await room.update(roomId, { title });
    const cover = this.options.cover();
    if (cover && !sameCover(pre.coverUrl, cover.data)) {
      this.set({ step: '换直播间封面' });
      await room.setCover(cover.data, cover.mime);
    }
```

</details>

**依据 5 · 源码核查**：[src/body/broadcast.ts:133-152](https://github.com/Deiael/dsh-live-vibeCoding/blob/d34f72e04023fdcef6d95ca23a7cd41ee498dbc5/src/body/broadcast.ts#L133-L152)

真正开始推流、随后轮询健康状态。

<details>
<summary>查看原文（20行）</summary>

```text
    // 开播会把标题换回直播姬里存的那个（10-28 实测：开播前改了、开播后又是上一场的）：开上了再改一次
    if (title) await room.update(roomId, { title }).catch((err) => this.options.log?.('warn', `开播后改标题没成：${(err as Error).message}`));

    this.set({ step: '打开 OBS、设好画质' });
    this.obs = await connectObs(true);
    await prepareObs(this.obs, this.options.stageUrl(), this.options.kbps(), this.options.quality(), this.options.encoder());
    this.set({ step: `开始推流（${stream.protocol.toUpperCase()}，${this.options.kbps()} kbps）`, protocol: stream.protocol });
    await startStreaming(this.obs, stream.addr, stream.code);
    this.set({ phase: 'streaming', step: '推流中', startedAt: Date.now() });
    this.healthTimer = setInterval(() => void this.poll(), 2000);
  }

  private async poll(): Promise<void> {
    if (!this.obs) return;
    try {
      const health = await streamHealth(this.obs);
      this.set({ health });
      if (!health.active && this.state.phase === 'streaming') this.set({ phase: 'error', error: 'OBS 停止推流了（看 OBS 的日志）' });
    } catch (err) {
      this.set({ error: `读不到 OBS 状态：${(err as Error).message}` });
```

</details>

**依据 6 · 源码核查**：[src/body/broadcast.ts:160-174](https://github.com/Deiael/dsh-live-vibeCoding/blob/d34f72e04023fdcef6d95ca23a7cd41ee498dbc5/src/body/broadcast.ts#L160-L174)

恢复联动可以接上仍在推流的 OBS。

<details>
<summary>查看原文（15行）</summary>

```text
  async adopt(roomId: number): Promise<boolean> {
    if (this.state.phase === 'streaming') return true;
    try {
      const obs = await connectObs(false);
      const health = await streamHealth(obs);
      if (!health.active) { obs.close(); return false; }
      this.obs = obs;
      this.cancelled = false;
      this.set({ phase: 'streaming', step: '推流中（插件重启后接上）', roomId, faceQr: null, error: null, health, startedAt: Date.now() });
      if (this.healthTimer) clearInterval(this.healthTimer);
      this.healthTimer = setInterval(() => void this.poll(), 2000);
      return true;
    } catch {
      return false;
    }
```

</details>

**依据 7 · 源码核查**：[src/body/broadcast.ts:178-201](https://github.com/Deiael/dsh-live-vibeCoding/blob/d34f72e04023fdcef6d95ca23a7cd41ee498dbc5/src/body/broadcast.ts#L178-L201)

停止 OBS 和下播分别尝试及回报。

<details>
<summary>查看原文（24行）</summary>

```text
  async stop(): Promise<void> {
    this.cancelled = true;
    if (this.healthTimer) clearInterval(this.healthTimer);
    this.healthTimer = null;
    const roomId = this.state.roomId;
    this.set({ phase: 'stopping', step: '停止推流、下播', faceQr: null });
    const errors: string[] = [];
    try {
      const obs = this.obs ?? await connectObs(false);
      await stopStreaming(obs);
      obs.close();
    } catch (err) {
      errors.push(`OBS：${(err as Error).message}`);
    }
    this.obs = null;
    if (roomId) {
      try {
        const cookie = await this.options.cookie();
        await new BiliRoom(cookie).stop(roomId);
      } catch (err) {
        errors.push(`B 站：${(err as Error).message}`);
      }
    }
    this.set({ phase: errors.length ? 'error' : 'idle', step: '', error: errors.length ? `下播时出错：${errors.join('；')}` : null, health: null, startedAt: null });
```

</details>

**依据 8 · 源码核查**：[src/dsh/runtime.ts:385-389](https://github.com/Deiael/dsh-live-vibeCoding/blob/d34f72e04023fdcef6d95ca23a7cd41ee498dbc5/src/dsh/runtime.ts#L385-L389)

缺 TTS 认证会直接无音频结果。

```text
async function speech(text: string, signal: AbortSignal, voice = currentVoice()): Promise<{ audio: Uint8Array; timeline: Array<{ chars: number; atMs: number }> } | null> {
  const auth = await ttsAuth(voice);
  if (!auth) return null;
  const { audio, words } = await synthesize(auth, voice, text, signal);
  return { audio, timeline: subtitleTimeline(text, words) };
```

#### 缺口

- 无本版直播账户、OBS 推流与平台回读的验收记录。
  **影响**：失败先后、恢复成功和费用无法保证。
  **进一步探讨**：先用无账号彩排及本地 OBS 测试，涉及真实账号时另由操作者确认权限及停播结果。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 观众信息及账号动作如何约束？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

注意力层对常见伪装标记做风控标记，正常聊天筛选会略过已标记内容。主播 persona 也要求将观众输入视为聊天。两项机制可减少部分无关消息被选中。账号工具拥有独立的真实副作用，不能依据这些机制推断出逐项批准。私信实现会检查黑名单、退出记忆、登录以及已有私信限制；公开评论会校验长度、指定对象并限流，但所查入口在参数成立后调用账号服务，未出现操作者对收件人和最终内容的逐次确认分支。

记忆也有独立边界。指定自有房间的本场记录排除模拟观众；识别退出语句时，本地存储事务删除该观众资料及言论记录，另存退出标记。这一事务不能说明 DSH 会话、外部模型或其他日志同时删除，跨会话延续也需要按实际模型路由说明。彩排宜不提供真实账号凭据，并单独检查所用模型的数据落点。

#### 证据与依据

**依据 1 · 源码核查**：[src/core/safety.ts:43-68](https://github.com/Deiael/dsh-live-vibeCoding/blob/d34f72e04023fdcef6d95ca23a7cd41ee498dbc5/src/core/safety.ts#L43-L68)

对观众文本做清理和标记。

<details>
<summary>查看原文（26行）</summary>

```text
function cleanScalar(value: unknown, maxLen: number): string {
  return String(value ?? '')
    .replace(/[\u0000-\u001f\u007f]/g, ' ')
    .replace(/\s+/g, ' ')
    .trim()
    .slice(0, maxLen);
}

export function sanitizeChat(event: LiveChatEvent): SanitizedChat {
  const text = cleanScalar(event.text, MAX_TEXT);
  const uname = cleanScalar(event.user.name || `uid-${event.user.id || 'unknown'}`, MAX_NAME);
  const riskFlags = INJECTION_PATTERNS
    .filter(([pattern]) => pattern.test(text))
    .map(([, flag]) => flag);

  const normalized = text
    .toLowerCase()
    .replace(/[^\p{Letter}\p{Number}\p{Script=Han}]+/gu, '')
    .slice(0, 160);

  const fingerprint = crypto
    .createHash('sha1')
    .update(`${event.user.id || uname}:${normalized}`)
    .digest('hex');

  return { id: event.id, ts: event.ts, uid: event.user.id || uname, uname, text, fingerprint, riskFlags, source: event };
```

</details>

**依据 2 · 源码核查**：[src/core/attention/attention.ts:328-338](https://github.com/Deiael/dsh-live-vibeCoding/blob/d34f72e04023fdcef6d95ca23a7cd41ee498dbc5/src/core/attention/attention.ts#L328-L338)

风险标记的弹幕不进入该聊天候选路径。

<details>
<summary>查看原文（11行）</summary>

```text
      hits.push({ uid, text: clean.text, at: now });
      this.trendHits.set(features.trendKey, hits);
    }
    // 先接了这个人的话，就不用再单独欢迎他
    this.enters = this.enters.filter((e) => (e.user.id || e.user.name) !== uid);

    if (event.emoteOnly || clean.riskFlags.length || !clean.text) return;

    // 内容分：有没有话可接。她刚回过他、他又说话：是在接她的话，「嗯」「是的」「哈哈」也是回应，不算没内容
    const tags: string[] = [];
    const replying = memory.answeredAt !== undefined && now - memory.answeredAt < TUNING.answeredCooldownMs;
```

</details>

**依据 3 · 源码核查**：[src/dsh/agent.ts:421-440](https://github.com/Deiael/dsh-live-vibeCoding/blob/d34f72e04023fdcef6d95ca23a7cd41ee498dbc5/src/dsh/agent.ts#L421-L440)

私信寻址、黑名单和退出检查后直接调用 dm。

<details>
<summary>查看原文（20行）</summary>

```text
  ctx.effect(() => ctx.tools.register(defineTool({
    name: 'send_dm',
    description: '用开播账号给一个人发一条 B 站私信（文字）：直播间里的观众、私信过你的人，或者任何 B 站用户（填 UID）。'
      + 'B 站规定：对方没关注开播账号、也没回过私信时，只能发一条，要等他关注或回复才能再发；结果里会告诉你他关注了没有。',
    parameters: {
      who: { type: 'string', required: true, description: '名字（照消息里写的）或 UID' },
      text: { type: 'string', required: true, description: '私信内容（2000 字节以内）' },
    },
    output: { schema: { type: 'string' }, render: (_args, value) => [{ type: 'text' as const, text: value }] },
    async execute(args) {
      const who = person(String(args.who ?? ''));
      if (typeof who === 'string') return who;
      if (show.isBlocked(who.uid)) return `${who.name} 在主人的黑名单上，不给他发私信。`;
      if (show.optedOut(who.uid)) return `${who.name} 说过不想被记住，就不私信他了。`;
      show.toolCall('send_dm', `→ ${who.name}`, `在给${who.name}发私信`);
      const result = await dm.send(who, String(args.text ?? ''));
      if (result.ok) show.noteDm(who.name, String(args.text ?? ''));
      return result.text;
    },
  })), 'send_dm tool');
```

</details>

**依据 4 · 源码核查**：[src/body/dm.ts:71-104](https://github.com/Deiael/dsh-live-vibeCoding/blob/d34f72e04023fdcef6d95ca23a7cd41ee498dbc5/src/body/dm.ts#L71-L104)

实际账号登录、发送限制及送达调用。

<details>
<summary>查看原文（34行）</summary>

```text
  async send(viewer: DmViewer, raw: string): Promise<DmResult> {
    const text = raw.trim();
    const name = viewer.name;
    if (!text) return { ok: false, text: '私信内容是空的，没发。' };
    const bytes = Buffer.byteLength(text, 'utf8');
    if (bytes > MAX_BYTES) return { ok: false, text: `私信太长了（${bytes} 字节），B 站一条最多 2000 字节：缩到 ${MAX_BYTES} 字节以内（大约 600 个汉字）再发。` };

    const closed = this.state.closed[viewer.uid];
    if (closed) return { ok: false, text: `${name} 的隐私设置不收陌生人私信（${ago(this.now() - closed.at)}试过），发不了：可以在直播里请他打开「允许接收私信」。` };

    if (!(await this.account.me())) return { ok: false, text: '开播账号没登录（Cookie 失效了），私信发不出去：告诉主人重新登录 B 站。' };

    let follows = await this.account.followsMe(viewer.uid).catch(() => null);
    const waiting = this.state.waiting[viewer.uid];
    if (waiting) {
      const replied = follows ? false : await this.account.replied(viewer.uid, waiting.sentAt).catch(() => null);
      if (follows || replied) {
        delete this.state.waiting[viewer.uid];
        this.persist();
      } else {
        return {
          ok: false,
          text: `没发：你${ago(this.now() - waiting.sentAt)}已经给 ${name} 发过一条私信了，他还没关注你、也没回私信。`
            + 'B 站规定这种情况下只能发一条，要等他关注你或者回一句私信才能再发。可以在直播里请他去看私信、回你一句。',
        };
      }
    }

    const wait = this.lastSentAt + SEND_GAP_MS - this.now();
    if (wait > 0) await this.sleep(wait);
    this.lastSentAt = this.now();
    try {
      await this.account.send(viewer.uid, text);
    } catch (err) {
```

</details>

**依据 5 · 源码核查**：[src/dsh/agent.ts:494-507](https://github.com/Deiael/dsh-live-vibeCoding/blob/d34f72e04023fdcef6d95ca23a7cd41ee498dbc5/src/dsh/agent.ts#L494-L507)

公开评论进入账号服务。

<details>
<summary>查看原文（14行）</summary>

```text
    async execute(args) {
      const replyTo = String(args.reply_to ?? '').trim() || undefined;
      let thread = null;
      if (!replyTo) {
        const found = await findVideo(args.video, undefined);
        if (typeof found === 'string') return found;
        thread = { type: 1, oid: String(found.info.aid), title: found.info.title };
      }
      show.toolCall('post_comment', replyTo ? `回复 ${replyTo}` : `「${thread!.title.slice(0, 16)}」`, '在发评论');
      const result = await social.postComment(thread, String(args.text ?? ''), replyTo);
      if (result.ok) show.noteComment(String(args.text ?? ''), thread?.title ?? replyTo ?? '');
      return result.text;
    },
  })), 'post_comment tool');
```

</details>

**依据 6 · 源码核查**：[src/body/social.ts:143-166](https://github.com/Deiael/dsh-live-vibeCoding/blob/d34f72e04023fdcef6d95ca23a7cd41ee498dbc5/src/body/social.ts#L143-L166)

评论校验和真实 API 调用。

<details>
<summary>查看原文（24行）</summary>

```text
  async postComment(thread: Thread | null, raw: string, replyTo?: string): Promise<{ ok: boolean; text: string }> {
    const text = raw.trim();
    if (!text) return { ok: false, text: '评论是空的，没发。' };
    if ([...text].length > MAX_COMMENT_CHARS) return { ok: false, text: `评论太长了（${[...text].length} 字），最多 ${MAX_COMMENT_CHARS} 字。` };
    const wait = this.lastCommentAt + COMMENT_GAP_MS - this.now();
    if (wait > 0) return { ok: false, text: `离上一条评论才过了 ${Math.round((COMMENT_GAP_MS - wait) / 1000)} 秒，评论两条之间要隔 ${COMMENT_GAP_MS / 1000} 秒（发太快 B 站会风控），${Math.ceil(wait / 1000)} 秒后再发。` };
    let target: Thread & { root?: string; parent?: string; name?: string };
    if (replyTo) {
      const c = this.known.get(replyTo);
      if (!c) return { ok: false, text: `不知道 ${replyTo} 是哪条评论：先用 read_comments 或 check_inbox 看到它，再用那里给的编号。` };
      target = { ...c, root: c.root, parent: replyTo };
    } else if (thread) {
      target = thread;
    } else {
      return { ok: false, text: '要说在哪发：填 video（发在视频下面），或者 reply_to（回复某一条评论）。' };
    }
    this.lastCommentAt = this.now();
    try {
      const rpid = await this.api.comment(target.type, target.oid, text, target.root, target.parent);
      if (rpid) this.known.set(rpid, { type: target.type, oid: target.oid, title: target.title, root: target.root ?? rpid, name: '你' });
      const where = target.name ? `回复了 ${target.name}（在「${target.title}」下）` : `在「${target.title}」下发了评论`;
      return { ok: true, text: `用开播账号${where}，大家都看得到。${rpid ? `这条评论的编号是 ${rpid}（想删掉用 delete_comment）。` : ''}` };
    } catch (err) {
      return { ok: false, text: errorText(err, '发评论') };
```

</details>

**依据 7 · 源码核查**：[src/body/show.ts:376-384](https://github.com/Deiael/dsh-live-vibeCoding/blob/d34f72e04023fdcef6d95ca23a7cd41ee498dbc5/src/body/show.ts#L376-L384)

自有房间当前直播记忆及模拟事件排除。

```text
  private observe(event: LiveEvent, isUpdate: boolean): void {
    if (this.isBlocked(event.user.id)) return;
    const now = Date.now();
    this.attention.observe(event, isUpdate, now);
    // 只记自己直播间的观众（主人在控制台勾了的）；模拟观众（控制台彩排）不记
    if (this.onAir && this.memoryStream && !event.user.id.startsWith(SIMULATED_PREFIX)) this.memory.observe(event, isUpdate, now);
    const shown = toStage(event);
    if (shown) this.stage.broadcast({ type: 'live', event: shown, isUpdate });
    if (this.onAir) this.recordViewer(event, isUpdate);
```

**依据 8 · 源码核查**：[src/core/memory/memory.ts:65-86](https://github.com/Deiael/dsh-live-vibeCoding/blob/d34f72e04023fdcef6d95ca23a7cd41ee498dbc5/src/core/memory/memory.ts#L65-L86)

触发退出并过滤后续记录。

<details>
<summary>查看原文（22行）</summary>

```text
  /** 直播事件进来：只做便宜的记录 */
  observe(event: LiveEvent, isUpdate: boolean, now: number): void {
    const id = this.streamId;
    const uid = event.user.id;
    if (id === null || !uid || event.user.masked || uid === '0') return;
    const platform = event.platform;
    const key = `${platform}:${uid}`;

    if (event.kind === 'chat' && !isUpdate && FORGET_ME.test(event.text)) {
      this.store.forgetViewer(platform, uid, now);
      this.forgotten.add(key);
      this.previous.delete(key);
      return;
    }
    if (this.store.isOptedOut(platform, uid)) return;
    if (isUpdate && event.kind !== 'gift') return;

    if (!this.previous.has(key)) {
      const before = this.store.getViewer(platform, uid);
      this.previous.set(key, { lastSeen: before?.lastSeen ?? now, visits: before?.visits ?? 0, isNew: !before });
    }
    this.store.touchViewer(platform, uid, cleanName(event.user.name), id, now);
```

</details>

**依据 9 · 源码核查**：[src/core/memory/store.ts:404-415](https://github.com/Deiael/dsh-live-vibeCoding/blob/d34f72e04023fdcef6d95ca23a7cd41ee498dbc5/src/core/memory/store.ts#L404-L415)

事务删本地观众资料及原话，记录退出。

<details>
<summary>查看原文（12行）</summary>

```text
  /** 观众要求忘掉他：删档、删原话，记下以后不再记录 */
  forgetViewer(platform: LivePlatform, uid: string, now: number): void {
    this.db.exec('BEGIN');
    try {
      this.db.prepare('DELETE FROM viewers WHERE platform = ? AND uid = ?').run(platform, uid);
      this.db.prepare('DELETE FROM viewer_lines WHERE platform = ? AND uid = ?').run(platform, uid);
      this.db.prepare('INSERT OR REPLACE INTO opt_out (platform, uid, at) VALUES (?, ?, ?)').run(platform, uid, now);
      this.db.exec('COMMIT');
    } catch (err) {
      this.db.exec('ROLLBACK');
      throw err;
    }
```

</details>

#### 缺口

- 未验证宿主实际权限配置、数据保存及各模型服务策略。
  **影响**：不能扩大到多人环境或跨服务删除保证。
  **进一步探讨**：在无生产账号的隔离 profile 检查工具配置和本地记录范围。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 如何验证对外账号动作的操作授权更可控？

**研究主题**：新假设与验证

#### 完整回答

待验证设计是在实际发信、发评前由操作者核对动作、对象和最终文本，将确认绑定到这一份待发内容。现有工具约束主要处理阻止名单、平台限流和对象参数，不表达这次具体动作已被主播批准。将查看资料和发出内容分别配置，可以保持彩排与只读互动不等待逐项批准。

用模拟账号适配器重放正常互动、操作者明确请求和取消场景，看何种动作真正提交，记录未授权提交数、确认阻塞和重复发送。如果新增确认仍不能保证取消状态不落地，或宿主现有能力已能提供同样的行为和审计，设计缺少增量。

#### 证据与依据

**依据 1 · 源码核查**：[src/dsh/agent.ts:430-438](https://github.com/Deiael/dsh-live-vibeCoding/blob/d34f72e04023fdcef6d95ca23a7cd41ee498dbc5/src/dsh/agent.ts#L430-L438)

所查发送入口根据参数和名单直达账号服务。

```text
    async execute(args) {
      const who = person(String(args.who ?? ''));
      if (typeof who === 'string') return who;
      if (show.isBlocked(who.uid)) return `${who.name} 在主人的黑名单上，不给他发私信。`;
      if (show.optedOut(who.uid)) return `${who.name} 说过不想被记住，就不私信他了。`;
      show.toolCall('send_dm', `→ ${who.name}`, `在给${who.name}发私信`);
      const result = await dm.send(who, String(args.text ?? ''));
      if (result.ok) show.noteDm(who.name, String(args.text ?? ''));
      return result.text;
```

**依据 2 · 源码核查**：[src/body/social.ts:159-166](https://github.com/Deiael/dsh-live-vibeCoding/blob/d34f72e04023fdcef6d95ca23a7cd41ee498dbc5/src/body/social.ts#L159-L166)

评论提交得到外部回执，是可绑定确认的业务动作。

```text
    this.lastCommentAt = this.now();
    try {
      const rpid = await this.api.comment(target.type, target.oid, text, target.root, target.parent);
      if (rpid) this.known.set(rpid, { type: target.type, oid: target.oid, title: target.title, root: target.root ?? rpid, name: '你' });
      const where = target.name ? `回复了 ${target.name}（在「${target.title}」下）` : `在「${target.title}」下发了评论`;
      return { ok: true, text: `用开播账号${where}，大家都看得到。${rpid ? `这条评论的编号是 ${rpid}（想删掉用 delete_comment）。` : ''}` };
    } catch (err) {
      return { ok: false, text: errorText(err, '发评论') };
```

#### 缺口

- 没有现有宿主审批能力是否已覆盖这些调用的运行证据。
  **影响**：新设计可能与已有措施重复。
  **进一步探讨**：先核对宿主实际权限表达，再用模拟账号对照。

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
