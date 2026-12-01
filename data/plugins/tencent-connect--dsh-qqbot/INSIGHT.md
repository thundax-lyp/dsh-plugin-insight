# 腾讯 QQ Bot

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[bf36bf9](https://github.com/tencent-connect/dsh-qqbot/tree/bf36bf96202eea7825784b5757de7328f3a81f47)

<!-- BEGIN META -->
[![GitHub ★ 639](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=639&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/tencent-connect/dsh-qqbot) [![npm 30d 63,040](https://img.shields.io/static/v1?label=npm+30d&message=63%2C040&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@tencent-connect/dsh-qqbot) [![最新发布 2026-10-30](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-30&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@tencent-connect/dsh-qqbot)
<!-- END META -->

> **功能**：将经授权的 QQ 私聊或群聊接入 DSH 对话并向对应来源回送回复，支持队列及处理中补充消息。

> **亮点**：[Q01](#research-q01) 同一个来源目标把 QQ 对话接入 DSH Agent，按当前状态选择分轮排队或补充当前生成。

> **主要限制**：[Q02](#research-q02) 私聊、群聊、命令是分层设置。本次源码将私聊 schema 默认设为开放，试用前应显式核对三层配置并验证未授权用户被拒绝。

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
  - [Q01 · 消息如何沿原目标执行并处理忙时输入？](#detail-section-11)
  - [Q02 · 接入、命令以及配置写入各有限制吗？](#detail-section-12)
  - [Q03 · 试用需要哪些账号、宿主和退出动作？](#detail-section-13)
  - [Q04 · QQ 中继续对话会减少切换吗？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：使用自己的测试机器人，希望 QQ 对话可沿用 DSH 模型、会话和工作范围的维护者。

直接用 DSH 可以避开机器人、外部会话路由和推送；QQ 入站适合人员已在 QQ 的场景。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

| 能力 | 作用 |
| --- | --- |
| 消息渠道 | 接 QQ 私聊或群聊并回送 Agent 回复。 |
| 账号设置 | 独立命令范围和版本保护的访问配置。 |

**流程与依赖**

| 依赖 | 用途 | 失败时 |
| --- | --- | --- |
| QQ Bot 账号及授权 | 建立通道 | 留 DSH 内对话 |
| 匹配的 DSH 宿主 | 会话与绑定接口 | 锁回已验证组合 |

| 步骤 | 动作 | 验收 |
| --- | --- | --- |
| 准备 | 隔离 profile 和自有允许名单 | 先验证允许和拒绝组 |
| 比较 | 发两条仅文本测试消息 | 回送对应会话且分轮符合设置 |
| 退出 | 解绑 | QQ 停止接收 |

**效果与成本**

| 阶段 | 资源和人工 | 未知 |
| --- | --- | --- |
| 初用 | 账号、宿主及名单设置 | 设置时长 |
| 运行 | QQ 通道、模型及会话维护 | 延迟和模型消耗 |
| 退出 | 解绑并核配置 | 会话残留生命周期 |

| 效果 | 机制 | 未知 |
| --- | --- | --- |
| QQ 内续问 | Agent 会话桥接 | 真实成功率 |
| 处理中补充 | 运行时 steer | 内容整合质量 |

> **思考**：[Q02](#research-q02) 私聊、群聊、命令是分层设置。本次源码将私聊 schema 默认设为开放，试用前应显式核对三层配置并验证未授权用户被拒绝。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 同一个来源目标把 QQ 对话接入 DSH Agent，按当前状态选择分轮排队或补充当前生成。

进入时建立 QQ 来源目标并解析会话，按配置走 followup 或 steer；用户打开宿主绑定设置并管理独立的命令白名单。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 私聊、群聊、命令是分层设置。本次源码将私聊 schema 默认设为开放，试用前应显式核对三层配置并验证未授权用户被拒绝。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 用自有机器人和独立 profile，显式设允许名单，先只做两条无工具、无附件的授权私聊。若范围、并发或回送有偏差，解除绑定并回原生 DSH。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码与研究边界已核对。实际宿主运行、收益和目标环境兼容性待验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、src/index.ts、src/transport/inbound.ts、src/gateway/middleware-setup.ts、src/commands/index.ts、src/config.ts、src/runtime/config-routes.ts、package.json、README.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：静态源码。未验真实宿主配置保存和重新连接。
- 下一步：在隔离环境记录两条消息最终归属和是否需要重发。

**分析版本**

- **仓库**：[tencent-connect/dsh-qqbot](https://github.com/tencent-connect/dsh-qqbot)
- **版本号**：0.5.5（[固定提交 bf36bf9](https://github.com/tencent-connect/dsh-qqbot/tree/bf36bf96202eea7825784b5757de7328f3a81f47)）
- **版本日期**：2026-11-24（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 用同一组已授权消息比较排队和插话的回复归属、等待时间和遗漏。

在隔离环境记录两条消息最终归属和是否需要重发。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 4 | 910 | — | — | 11647 |
| .js | source | 94 | 10816 | 8914 | 1934 | — |
| .ts | test | 58 | 8840 | 7406 | 339 | — |
| .ts | source | 112 | 13340 | 9596 | 2562 | — |

</details>

**活跃度**

[![Issue 未关闭 28](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=28&color=737b86&logo=github)](https://github.com/tencent-connect/dsh-qqbot/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 14](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=14&color=737b86&logo=github)](https://github.com/tencent-connect/dsh-qqbot/issues?q=is%3Aissue+created%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z) [![近30天关闭 8](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=8&color=737b86&logo=github)](https://github.com/tencent-connect/dsh-qqbot/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z)



统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：确认 QQ 对话桥接在本次更新后的消息处理、身份管理与宿主配置边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 消息如何沿原目标执行并处理忙时输入？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

需要用自有机器人接续 DSH 的维护者，可以在隔离配置将一条已授权私聊绑定到测试会话。入站先通过 manager 查目标和 Agent，再根据配置及运行状态分支。开启插话且 Agent 正在运行时向当前生成发 steer，其他情形进入 followup。两种路径改变的是回合归属，不能从收到一条 QQ 消息推出宿主新建了一轮，也不能凭分发结果推定回送已到达。原生界面或手工转贴适合偶发操作。试用须核对消息、会话、回合和准确回复四者一致。

#### 证据与依据

**依据 1 · 源码核查**：[src/transport/inbound.ts:109-147](https://github.com/tencent-connect/dsh-qqbot/blob/bf36bf96202eea7825784b5757de7328f3a81f47/src/transport/inbound.ts#L109-L147)

构造输入并解析会话。

<details>
<summary>查看原文（39行）</summary>

```text
export async function handleInbound(
  ctx: MiddlewareContext,
  manager: SessionManager,
  config: ImQQBotConfig,
  logger: Logger,
  inputs: QqInputRegistry,
): Promise<void> {
  const msg = ctx.message as unknown as ProcessedMessage;
  const mwState = ctx.state as MiddlewareState;
  const { bot } = ctx;

  const scope: ChatScope = msg.kind === 'group' ? 'group' : 'c2c';
  const peerId = scope === 'group' ? (msg.groupOpenid ?? msg.senderId) : msg.senderId;

  const replyTarget: ReplyTarget = {
    scope,
    targetId: peerId,
    msgId: msg.messageId,
  };

  // ── 组装 agentBody（下载结果经 mwState.downloadedFiles 提供） ──
  const agentBody = assembleAgentBody(msg, mwState, scope, logger);

  if (!agentBody) return;

  logger.info(`Processing: scope=${scope} peerId=${peerId} body="${agentBody.slice(0, 200)}"`);

  // ── 获取或创建会话 ──
  let record;
  try {
    record = await manager.getOrCreate(scope, peerId, msg.senderId, replyTarget);
  } catch (err) {
    logger.error(`ERROR creating session: ${err instanceof Error ? err.message : String(err)}`);
    // 同一会话同一种原因连续失败时只提示一次：用户刚收到过同样的说明，
    // 再刷几条只会淹没有效信息（日志仍然逐条记录）。
    const kind = classifySessionError(err);
    if (!manager.shouldNotifyFailure(scope, peerId, kind)) {
      logger.info(`failure notice suppressed (repeated ${kind}): key=${scope}:${peerId}`);
      return;
```

</details>

**依据 2 · 源码核查**：[src/transport/inbound.ts:164-191](https://github.com/tencent-connect/dsh-qqbot/blob/bf36bf96202eea7825784b5757de7328f3a81f47/src/transport/inbound.ts#L164-L191)

按模式和运行状态分派。

<details>
<summary>查看原文（28行）</summary>

```text
  });

  // 按宿主保证跨边界不变的 Message.id 登记 QQ 入站，出站据此认领回合归属
  //（不在 source 上写非契约字段，也不在 SessionRecord 上抢标记）。
  inputs.register(String(message.id));

  // 插话模式且任务运行中 → steer 补充到当前任务；否则 followup 开新任务
  const interject = config.messageHandlingMode === 'interrupt' && record.agent.status === 'running';

  // 群消息计入上下文后清空历史缓存（避免下次 @ 时重复组包）
  if (scope === 'group') {
    clearGroupHistory(config.appId, msg.groupOpenid ?? msg.senderId);
  }

  if (interject) {
    record.agent.steer(message);
    logger.info(`→ steer sent: key=${scope}:${peerId}`);
    return; // fire-and-forget：宿主在下一步边界消费
  }

  record.agent.followup(message);
  logger.info(`→ followup sent: key=${scope}:${peerId}`);

  // 等待 turn 收敛；排队模式下这也是并发守卫释放锁的时机
  try {
    await record.agent.whenIdle();
  } catch (err) {
    logger.warn(`whenIdle rejected: ${err instanceof Error ? err.message : String(err)}`);
```

</details>

#### 缺口

- 未发任何 QQ 实测消息。
  **影响**：无法验证并发时的体感和目标归属。
  **进一步探讨**：用获许可测试机器人和临时会话核验。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 接入、命令以及配置写入各有限制吗？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

普通私聊与群消息从配置进入各自中间件，命令另看发送者限制。固定 schema 的默认开放使安装后不能沿用默认当批准名单。设置路由核对当前修订，减少陈旧编辑覆盖新配置，但这只是写入条件，不能代替权限测试。采用前先在隔离机器人检查明确允许的测试发送者及被拒绝的合成身份，并分开查入站消息、命令和回送通道。共享或生产群不适合拿来核对边界。

#### 证据与依据

**依据 1 · 源码核查**：[src/gateway/middleware-setup.ts:63-80](https://github.com/tencent-connect/dsh-qqbot/blob/bf36bf96202eea7825784b5757de7328f3a81f47/src/gateway/middleware-setup.ts#L63-L80)

私聊和群聊访问数据交给中间件。

<details>
<summary>查看原文（18行）</summary>

```text
        logger.error(`im-qqbot: 认领处理失败: ${err instanceof Error ? err.message : String(err)}`);
        try { await ctx.bot.sendText(ctx.replyTarget, '⚠️ 认领处理失败，请稍后重试。'); } catch { /* reply best-effort */ }
      }
      ctx.stop('claim-result');
    }));
  });

  // 3. 访问控制（空名单 = 拒绝所有人，fail-closed）
  bot.use((ctx, next) => {
    const access = manager.accountAccess?.currentAccess() ?? config.access;
    return accessPolicy({
      c2c: { mode: access.c2cMode, allow: access.c2cAllow },
      group: { mode: access.groupMode, allow: access.groupAllow },
      onBlock: (_ctx, reason) => { if (config.debug) logger.debug('Access blocked: ' + reason); },
    })(ctx, next);
  });

  // 4. 群历史缓冲 — 放在门控之前，确保所有消息（含未 @bot）都计入上下文
```

</details>

**依据 2 · 源码核查**：[src/commands/index.ts:44-64](https://github.com/tencent-connect/dsh-qqbot/blob/bf36bf96202eea7825784b5757de7328f3a81f47/src/commands/index.ts#L44-L64)

命令独立按策略决定。

<details>
<summary>查看原文（21行）</summary>

```text
      const service = deps.manager.accountAccess;
      const error = service ? service.commandAccessError(ctx.message.senderId) : '斜杠命令服务尚未就绪。';
      return error ? Promise.resolve(error) : original(ctx);
    };
  }
  return commands;
}
export function describeCommands(deps: CommandDeps): SlashCommandDescriptor[] {
  const mode = deps.manager.accountAccess?.currentAccess().commandMode ?? deps.config.access.commandMode ?? 'open';
  return buildCommandList(deps).map((command): SlashCommandDescriptor => {
    const names = Array.isArray(command.name) ? command.name : [command.name];
    return {
      name: names[0] ?? '',
      aliases: names.slice(1),
      description: command.description ?? '',
      category: command.category,
      scope: mode === 'open' ? 'all' : mode === 'disabled' ? 'disabled' : 'owner',
      ...(command.hidden === true ? { hidden: true } : {}),
    };
  }).filter((descriptor) => descriptor.name !== '');
}
```

</details>

**依据 3 · 源码核查**：[src/config.ts:127-138](https://github.com/tencent-connect/dsh-qqbot/blob/bf36bf96202eea7825784b5757de7328f3a81f47/src/config.ts#L127-L138)

声明范围默认值。

<details>
<summary>查看原文（12行）</summary>

```text
export const AccessControlSchema: Schema<AccessControlConfig> = Schema.object({
  c2cMode: Schema.union(['open', 'allowlist', 'disabled']).default('open').description('C2C访问模式（默认开放）'),
  commandMode: Schema.union(['open', 'allowlist', 'disabled']).default('open').description('斜杠命令模式（所有人／白名单／关闭）'),
  c2cAllow: Schema.array(Schema.string()).default([]).description('C2C白名单（QQ OpenID）'),
  groupMode: Schema.union(['open', 'allowlist', 'disabled']).default('open').description('群聊访问模式（默认开放：群自带进群门槛 + @bot 触发）'),
  groupAllow: Schema.array(Schema.string()).default([]).description('群聊白名单（群 OpenID）'),
});

export const ConfigSchema: Schema<ImQQBotConfig> = Schema.object({
  appId: Schema.string().default('').description('QQ 机器人 AppID'),
  appSecret: Schema.string().default('').description('QQ 机器人 AppSecret'),
  provider: Schema.string().description('LLM provider name'),
```

</details>

**依据 4 · 源码核查**：[src/runtime/config-routes.ts:177-187](https://github.com/tencent-connect/dsh-qqbot/blob/bf36bf96202eea7825784b5757de7328f3a81f47/src/runtime/config-routes.ts#L177-L187)

拒绝过期访问配置。

<details>
<summary>查看原文（11行）</summary>

```text
    const expectedAppId = options.boundAppId?.() ?? (typeof current.appId === 'string' ? current.appId : undefined);
    const { revision, appId } = readProfileAccessSnapshot(current.access, profileDir, expectedAppId);
    if (payload.expectedAppId !== (appId.length === 0 ? null : appId)) {
      return rpcFailure(RPC_ERROR_CODES.accountChanged, 'QQ 账号已变化，请刷新配置后重试。');
    }
    if (validated.access !== undefined && payload.accessRevision !== revision) {
      return rpcFailure(RPC_ERROR_CODES.configConflict, new AccessConfigConflict().message);
    }
    persisted = options.onUpdateConfig === undefined
      ? updateProfileConfig(validated, profileDir, undefined,
        validated.access === undefined ? undefined : { revision, fallback: current.access, appId: expectedAppId })
```

</details>

#### 缺口

- 未验真实宿主配置保存和重新连接。
  **影响**：默认值和语义漂移会改变试用边界。
  **进一步探讨**：普通管理员显式配置允许名单并做正反对照。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 试用需要哪些账号、宿主和退出动作？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断

#### 完整回答

包声明了宿主与运行依赖，实际可用还取决于已授权机器人、兼容宿主、工作范围及连接。首次要核对账户与名单，持续要看重连、模型任务和错误回送，退出要解绑并确认停收。现金、消息限额和人工时间均未测。两条无附件且不调用工具的私聊足以核回合和来源；如果只用本地 DSH 即可满足，原生会话省去外部入口配置，若消息落错位置应停止远端入口并回原生。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:47-65](https://github.com/tencent-connect/dsh-qqbot/blob/bf36bf96202eea7825784b5757de7328f3a81f47/package.json#L47-L65)

记录插件挂载和宿主兼容声明。

<details>
<summary>查看原文（19行）</summary>

```text
    "type": "git",
    "url": "https://github.com/tencent-connect/dsh-qqbot.git"
  },
  "homepage": "https://github.com/tencent-connect/dsh-qqbot#readme",
  "bugs": {
    "url": "https://github.com/tencent-connect/dsh-qqbot/issues"
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web"
    },
    "compatibility": {
      "dshReleases": {
        "0.2.0-rc.2": "compatible",
        "0.2.2-rc.1": "compatible"
      },
```

</details>

**依据 2 · 源码核查**：[README.md:35-56](https://github.com/tencent-connect/dsh-qqbot/blob/bf36bf96202eea7825784b5757de7328f3a81f47/README.md#L35-L56)

作者指明绑定和账号方式。

<details>
<summary>查看原文（22行）</summary>

````text
```

## 安装

### 方式一：桌面版安装（推荐）

无需命令行，全程在应用内完成：

1. **安装**：左侧栏点击「插件」→「添加插件」→ 输入 `@tencent-connect/dsh-qqbot@latest` → 安装并立即启动

<img src="./assets/docs/install.png" alt="端内添加插件" width="560" />

2. **连接**：左下角头像 → 设置 →「QQ 机器人」→ 手机 QQ 扫码连接

<img src="./assets/docs/setting.png" alt="设置页扫码连接" width="560" />

扫码成功后凭据自动保存，后续启动无需再次扫码。

### 方式二：手动执行

```bash
# 安装到 profile
````

</details>

#### 缺口

- 无实际连接、解除和安装计量。
  **影响**：只适合限定账号试用。
  **进一步探讨**：在隔离配置验收完成后退出账号。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · QQ 中继续对话会减少切换吗？

**研究主题**：新假设与验证

#### 完整回答

候选假设是显式标注插话或新轮与目标的回执能降低操作者误判。用内容固定的两条测试请求，分别通过原生 DSH、排队和插话，记录实际回合、回送方向、完成时间、遗漏及人工定位耗时。模拟已有运行和空闲两种状态；若处置后两条无法回查，或插话破坏分轮确认，则使用排队或停止集成。源码核查只支持这种对照设计，未取得真实 QQ 端结果。

#### 证据与依据

**依据 1 · 源码核查**：[src/transport/inbound.ts:164-191](https://github.com/tencent-connect/dsh-qqbot/blob/bf36bf96202eea7825784b5757de7328f3a81f47/src/transport/inbound.ts#L164-L191)

支持排队与插话对照。

<details>
<summary>查看原文（28行）</summary>

```text
  });

  // 按宿主保证跨边界不变的 Message.id 登记 QQ 入站，出站据此认领回合归属
  //（不在 source 上写非契约字段，也不在 SessionRecord 上抢标记）。
  inputs.register(String(message.id));

  // 插话模式且任务运行中 → steer 补充到当前任务；否则 followup 开新任务
  const interject = config.messageHandlingMode === 'interrupt' && record.agent.status === 'running';

  // 群消息计入上下文后清空历史缓存（避免下次 @ 时重复组包）
  if (scope === 'group') {
    clearGroupHistory(config.appId, msg.groupOpenid ?? msg.senderId);
  }

  if (interject) {
    record.agent.steer(message);
    logger.info(`→ steer sent: key=${scope}:${peerId}`);
    return; // fire-and-forget：宿主在下一步边界消费
  }

  record.agent.followup(message);
  logger.info(`→ followup sent: key=${scope}:${peerId}`);

  // 等待 turn 收敛；排队模式下这也是并发守卫释放锁的时机
  try {
    await record.agent.whenIdle();
  } catch (err) {
    logger.warn(`whenIdle rejected: ${err instanceof Error ? err.message : String(err)}`);
```

</details>

#### 缺口

- 没有用户对照数据。
  **影响**：暂不声称节约时间。
  **进一步探讨**：在隔离环境记录两条消息最终归属和是否需要重发。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
