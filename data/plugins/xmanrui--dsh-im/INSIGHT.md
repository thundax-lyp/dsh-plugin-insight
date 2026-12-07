# dsh-im

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)

源码版本：[f59d193](https://github.com/xmanrui/dsh-im/tree/f59d193c212d11aa914f5a5775abeb080427a901)

<!-- BEGIN META -->
[![GitHub ★ 3,998](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3%2C998&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/xmanrui/dsh-im) [![npm 30d 98,665](https://img.shields.io/static/v1?label=npm+30d&message=98%2C665&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@xmanrui/dsh-im) [![最新发布 2026-12-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@xmanrui/dsh-im)
<!-- END META -->

> **功能**：将飞书、微信、Telegram 等消息渠道接入 DSH 工作区，提供机器人管理、会话绑定与回复投递。

> **亮点**：把指定渠道接到 DSH 已有会话并统一管理，对飞书过程与最终回答提供独立呈现，也让未知投递可单独追查。[Q01](#research-q01) [Q03](#research-q03)

> **主要限制**：生产飞书按实际已提交策略判定普通入站，与直接 Bridge 测试兼容不同。群历史、引用范围及主动同步目标又是独立边界，必须对照最终消息确实落入预期会话。[Q02](#research-q02) [Q04](#research-q04)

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
  - [Q01 · 一项已有工作区任务如何从外部 IM 进入 DSH？](#detail-section-11)
  - [Q02 · 访问许可、群历史和投递落点是同一件事吗？](#detail-section-12)
  - [Q03 · 飞书过程层如何避免把最终段落再次发到进度里？](#detail-section-13)
  - [Q04 · 投递不确定时怎样复查，什么改进值得测试？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：离开 DSH 桌面界面的操作者，可以在获准的机器人测试对话里提交一条查询，再核对工作区与回复落点。[Q01](#research-q01)

原生 DSH Web 可直接读写会话；独立机器人可接平台，但需要另行处理宿主会话绑定和出站状态。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 聊天渠道接入 | 从所绑定会话访问 DSH 工作区 | 按已授权机器人和当前渠道 |
| 过程与最终展示 | 提供飞书过程或只发最终回答 | 对话类型和设置决定路径 |
| 投递核对 | 区分成功、失败、未知并检查落点 | 未知时先查平台 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| DSH 宿主与会话服务 | 是 | 提供任务与管理入口 | 回 Web |
| 已授权机器人和网络 | 对应渠道必需 | 接收及反馈 | 停止跨平台处理 |
| 明确工作区绑定和目标 | 是 | 确保任务落点 | 先暂停查记录 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 在隔离聊天核对机器人及目标 | 准确定位工作区和会话 |
| 测试 | 用无敏感查询查看过程和回复 | 最终内容只核对到真实平台记录 |
| 恢复 | 未知时查原平台和 DSH | 不立即补发 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 宿主和平台资源未知 | 权限、绑定和目标核对 | 未执行 |
| 持续 | 模型、轮询和历史量未知 | 查看真实会话 | 节时未知 |
| 失败恢复 | 可能有重复任务成本 | 查平台与原会话 | 回执可未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 移动入口 | 已有 DSH 任务接到多个 IM | 实际持续可用率 |
| 飞书过程 | 在合适分支隔离尾段 | 多话题表现 |
| 出站结果 | 收据区分失败和未知 | 端到端送达 |

> **思考**：生产飞书按实际已提交策略判定普通入站，与直接 Bridge 测试兼容不同。群历史、引用范围及主动同步目标又是独立边界，必须对照最终消息确实落入预期会话。[Q02](#research-q02) [Q04](#research-q04)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把指定渠道接到 DSH 已有会话并统一管理，对飞书过程与最终回答提供独立呈现，也让未知投递可单独追查。[Q01](#research-q01) [Q03](#research-q03)

渠道启动局部失败隔离，飞书过程事件失败不阻止最终路径；同一同步开关同时约束共享和通道侧目标解析。生产实际策略和最终回执仍需分别核对。[Q02](#research-q02) [Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-5"></a>

### 1.4 主要限制

生产飞书按实际已提交策略判定普通入站，与直接 Bridge 测试兼容不同。群历史、引用范围及主动同步目标又是独立边界，必须对照最终消息确实落入预期会话。[Q02](#research-q02) [Q04](#research-q04)

<a id="detail-section-6"></a>

### 1.5 使用建议

先用已有权限的隔离机器人提交一条无敏感查询，核对绑定、最终应答和接收会话。目标或投递结果无法查清时停止，并回到原生 DSH。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持多通道装配、代表性入站访问、过程层缓冲与投递状态；各渠道真实连接及出站一致性未执行验证。

- 已检查：作者 README、包清单、源码路径 package.json、plugin-src/host/build.mjs、plugin-src/host/index.mjs、CHANGELOG.md、src/channels/feishu/bridge.mjs、src/channels/shared/inbound-access.mjs、plugin-src/host/channels/weixin/rpc.mjs、plugin-src/host/channels/feishu/production.mjs、src/channels/feishu/feishu-runtime.mjs、plugin-src/host/channels/shared/access-policy-production.mjs、src/channels/shared/bot-workspace-store.mjs、src/channels/shared/access-policy.mjs、src/channels/feishu/message-utils.mjs、src/channels/feishu/live-cot.mjs、src/channels/shared/semantic/delivery.mjs、src/channels/weixin/weixin-bridge.mjs、src/channels/shared/delivery-sync-settings.mjs、plugin-src/host/session-sync-targets.mjs、plugin-src/host/delivery-service.mjs 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定宿主、飞书内部正常文字收发及引用合并转发、生产策略提供链、主动同步设置的消费、微信管理委托与未知回执。未发送或读取真实消息，未执行目标代码；不外推至独立外部消费者、其他渠道与全部授权组合。
- 下一步：在隔离账号分别验证普通文字收发、合并转发引用、生产已提交策略和主动镜像关闭。用合成事件比较过程尾段、改绑和丢回执后的复核成本。[Q02](#research-q02) [Q04](#research-q04)

**分析版本**

- **仓库**：[xmanrui/dsh-im](https://github.com/xmanrui/dsh-im)
- **版本号**：5.12.0（[固定提交 f59d193](https://github.com/xmanrui/dsh-im/tree/f59d193c212d11aa914f5a5775abeb080427a901)）
- **版本日期**：2026-12-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可为一次操作关联工作区、机器人、对话和平台回执，在断线或改绑后验证是否减少重复投递判断。该设想未验证。[Q04](#research-q04)

在隔离账号分别验证普通文字收发、合并转发引用、生产已提交策略和主动镜像关闭。用合成事件比较过程尾段、改绑和丢回执后的复核成本。[Q02](#research-q02) [Q04](#research-q04)

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 413 | 105921 | 92157 | 7963 | — |
| .md | source | 108 | 25146 | — | — | 499574 |
| .js | source | 93 | 53282 | 50615 | 1357 | — |
| .mjs | test | 329 | 141264 | 129866 | 2625 | — |
| .js | test | 4 | 575 | 549 | 8 | — |
| .mjs | example | 3 | 322 | 290 | 12 | — |
| .js | example | 2 | 78 | 73 | 5 | — |
| .md | example | 1 | 34 | — | — | 223 |

</details>

**活跃度**

[![Issue 未关闭 150](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=150&color=737b86&logo=github)](https://github.com/xmanrui/dsh-im/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 80](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=80&color=737b86&logo=github)](https://github.com/xmanrui/dsh-im/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 14](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=14&color=737b86&logo=github)](https://github.com/xmanrui/dsh-im/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：已有 DSH 工作区的操作者如何通过获准测试 IM 对话发起任务并确认最终结果？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 一项已有工作区任务如何从外部 IM 进入 DSH？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

已有工作区的操作者若暂时离开 DSH 界面，可以通过配置的单机器人发送不含敏感信息的任务，并在预期会话读取回复。直接用 DSH Web 操作更少依赖外部平台，通用自建机器人仍需各自处理通道与工作区接线，本包将通道启动与管理集成于同一宿主。源码允许构建时裁去无关通道，主入口并发启动选中通道，局部失败记日志后继续，其余能力可能仍可用；全部失败才抛出聚合错误。管理入口出现不等于渠道连通或已正确绑定。合格结果是可核对工作区、机器人与回执对应一个会话。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:77-90](https://github.com/xmanrui/dsh-im/blob/f59d193c212d11aa914f5a5775abeb080427a901/package.json#L77-L90)

明确宿主补丁和 Web 客户端。

<details>
<summary>查看原文（14行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-client-connection",
        "@deepseek-ai/dsh-client-locale",
        "@deepseek-ai/dsh-client-ui-renderer",
        "@deepseek-ai/dsh-client-ui-settings",
        "@deepseek-ai/dsh-client-ui-workspace"
      ],
      "platform": "web"
    },
```

</details>

**依据 2 · 源码核查**：[plugin-src/host/build.mjs:15-20](https://github.com/xmanrui/dsh-im/blob/f59d193c212d11aa914f5a5775abeb080427a901/plugin-src/host/build.mjs#L15-L20)

宿主产物可在构建期选择渠道。

```text
const sourceDirectory = dirname(fileURLToPath(import.meta.url));
const packageRoot = resolve(sourceDirectory, '../..');
const outputPath = resolve(packageRoot, 'lib/index.js');
// `--channels=feishu` or DSH_IM_CHANNELS=feishu builds a Host bundle with only
// those channels; unset keeps every channel (what the npm package ships).
const selection = parseChannelSelection(channelSelectionArgument(process.argv.slice(2)));
```

**依据 3 · 源码核查**：[plugin-src/host/index.mjs:262-274](https://github.com/xmanrui/dsh-im/blob/f59d193c212d11aa914f5a5775abeb080427a901/plugin-src/host/index.mjs#L262-L274)

渠道并发启动和局部降级。

<details>
<summary>查看原文（13行）</summary>

```text
    // Each channel mounts its management RPC before awaiting initialization.
    // Start them together so a slow channel cannot leave later routes absent.
    await Promise.all(channels.map(async ([channel, start]) => {
      try {
        await start(ctx, channelConfig(config, channel, deliveryService));
      } catch (error) {
        failures.push(error);
        logger.error?.(`[dsh-im] failed to activate ${channel}; continuing with the remaining channels`, error);
      }
    }));
    if (failures.length === channels.length) {
      throw new AggregateError(failures, 'dsh-im failed to activate every channel');
    }
```

</details>

**依据 4 · 作者声明**：[CHANGELOG.md:37-44](https://github.com/xmanrui/dsh-im/blob/f59d193c212d11aa914f5a5775abeb080427a901/CHANGELOG.md#L37-L44)

作者记录当前新增绑定和打包模式。

```text
- 飞书可读取合并转发记录，并在引用后续提问时带上相关上下文。Discord 将 Markdown 表格显示为对齐的代码块。
  Feishu reads merged-forward records and includes them as context in quoted follow-ups. Discord renders Markdown tables as aligned code blocks.

- 微信新增 `bot.session-binding.get` 和 `bot.session-binding.set` 管理 RPC，用于读取和切换私聊的 Session 绑定。写入复用现有会话绑定流程，仅限当前微信账号所有者的单聊及其当前工作区；归档会话、过期绑定和已绑定 DS Bot 的对话不能用此接口切换。
  Weixin adds management RPCs `bot.session-binding.get` and `bot.session-binding.set` to read and switch private-chat Session bindings. Writes reuse the existing binding flow and are limited to the account owner’s private chat and its current workspace; archived Sessions, stale bindings, and DS Bot-managed conversations cannot be switched through this endpoint. ([#561](https://github.com/xmanrui/dsh-im/pull/561))

- 新增构建期渠道选择：`DSH_IM_CHANNELS`（逗号分隔）或 `--channels=` 只把指定渠道打进 Host／Client 产物，其余渠道在构建期替换为空模块、不进入渠道列表与设置页；`npm run build:lite` 等价于只保留飞书。未设置时行为与体积不变。实测 `--channels=feishu`：Host 10.15 MB → 4.32 MB，Client 1.89 MB → 1.48 MB。
  Added build-time channel selection: `DSH_IM_CHANNELS` (comma separated) or `--channels=` bundles only the named channels, replacing the rest with empty modules so they disappear from the channel list and the settings page; `npm run build:lite` keeps Feishu only. Unset keeps today's behavior and size. Measured with `--channels=feishu`: Host 10.15 MB → 4.32 MB, Client 1.89 MB → 1.48 MB.
```

#### 缺口

- 没有在真实平台从入站到出站完成同一项查询。
  **影响**：可靠性与移动端替代收益未知。
  **进一步探讨**：只在获准测试机器人和无敏感样稿中核对绑定及结果。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 访问许可、群历史和投递落点是同一件事吗？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

飞书入站先把身份、私聊或群聊和命令类型交给统一策略。直接构造 Bridge 而没有 provider 的旧兼容路径会返回允许，这解释开发测试装配，不能当作生产默认。生产飞书构造运行时时注入 per-bot provider，正常内部消费者把它交给 Bridge。provider 从工作区读该机器人已提交的策略；找不到返回空，读取出错也会以空值进入规范化，正常非特权路径拒绝缺失或损坏的策略。明确配置的可信拥有者是单独的特权路径，查找异常不绕过策略；有效 open 策略仍可能授权相应消息或命令，新接入机器人的初始化和已有配置的迁移也是不同环节。

入站获准并不同时授权群历史、引用查询或向任意会话投递。相对上一正式提交，新合并转发路径将转发记录作为参考，通过引用查找读取并格式化成上下文，子附件不随之下载，也不会把转发正文当成命令。代表性无引用的单条文字查询不走此新增分支；一旦回复引用合并转发，参与任务的上下文范围会扩大，应确认素材及来源授权。当前微信绑定 RPC 委托已存在的绑定控制器，不能将飞书判据直接套到微信。

#### 证据与依据

**依据 1 · 源码核查**：[src/channels/feishu/bridge.mjs:1262-1288](https://github.com/xmanrui/dsh-im/blob/f59d193c212d11aa914f5a5775abeb080427a901/src/channels/feishu/bridge.mjs#L1262-L1288)

飞书按发送者、会话类型和命令条件做入站判定。

<details>
<summary>查看原文（27行）</summary>

```text
    const commandMessage = extractInboundMessage(event, this.#client);
    const commandText = nonEmptyString(commandMessage.content) ?? '';
    const hasImages = hasInboundImages(commandMessage);
    const hasFiles = hasInboundFiles(commandMessage);
    const conversationType = event.message.chat_type === 'p2p' ? 'direct'
      : event.message.chat_type === 'group' ? 'group' : null;
    const access = evaluateInboundAccess(this.#accessPolicy, {
      conversationType,
      senderIds: senderOpenId(event),
      text: commandText,
      hasImages,
      hasFiles,
      isCommand: isSharedLocalCommand(commandText, {
        hasImages,
        hasFiles,
      }) || isFeishuLocalCommand(commandText, { hasImages, hasFiles })
        || (!hasImages && !hasFiles && NUMBER_REPLY.test(commandText) && this.#menus.has(key))
        // Opening the menu on a bare mention is the `/m` command by another
        // route, so it must clear the same command gate. Treating it as plain
        // chat let a sender without `canExecuteCommands` receive a menu that
        // carries workspace paths and other session titles.
        || isBareMentionMenuRequest(event, commandText, {
          hasImages,
          hasFiles,
          hasReply: hasReplyReference(commandMessage),
        }),
    });
```

</details>

**依据 2 · 源码核查**：[src/channels/shared/inbound-access.mjs:15-51](https://github.com/xmanrui/dsh-im/blob/f59d193c212d11aa914f5a5775abeb080427a901/src/channels/shared/inbound-access.mjs#L15-L51)

未配置策略与特权错误的处理不同。

<details>
<summary>查看原文（37行）</summary>

```text
const POLICY_NOT_CONFIGURED = Object.freeze({ allowed: true, reason: 'policy-not-configured' });
const PRIVILEGED_SENDER = Object.freeze({ allowed: true, reason: 'privileged-sender' });

/**
 * Read one committed policy snapshot and decide a single inbound event.
 * A missing provider is kept backward-compatible for direct bridge fixtures;
 * production always injects a provider, whose missing/damaged value fails closed.
 */
export function evaluateInboundAccess(accessPolicy, {
  conversationType,
  senderIds,
  text = '',
  hasImages = false,
  hasFiles = false,
  isCommand = isSharedLocalCommand(text, { hasImages, hasFiles }),
} = {}) {
  if (!accessPolicy) return POLICY_NOT_CONFIGURED;
  try {
    if (typeof accessPolicy.isPrivileged === 'function'
      && accessPolicy.isPrivileged(senderIds, conversationType) === true) {
      return PRIVILEGED_SENDER;
    }
  } catch {
    // A broken privilege lookup must not bypass the persisted policy.
  }
  let policy = null;
  try {
    policy = accessPolicy.getSettings();
  } catch {
    // Provider failures are equivalent to an unavailable persisted policy.
  }
  return evaluateAccessPolicy(policy, {
    conversationType,
    senderIds,
    isCommand,
    command: commandNameFromText(text),
    ...(typeof accessPolicy.equals === 'function' ? { equals: accessPolicy.equals } : {}),
```

</details>

**依据 3 · 源码核查**：[plugin-src/host/channels/weixin/rpc.mjs:307-325](https://github.com/xmanrui/dsh-im/blob/f59d193c212d11aa914f5a5775abeb080427a901/plugin-src/host/channels/weixin/rpc.mjs#L307-L325)

绑定读写委托的实际动作。

<details>
<summary>查看原文（19行）</summary>

```text
      } else if (endpoint === WEIXIN_ENDPOINTS.getSessionBinding) {
        if (typeof controller.getSessionBinding !== 'function') throw new Error('Session binding read is unavailable');
        const current = await controller.getSessionBinding(payload.botId, { signal });
        const sessions = current?.sessions ?? {};
        value = payload.conversationKey === undefined
          ? { botId: payload.botId, sessions }
          : {
            botId: payload.botId,
            conversationKey: payload.conversationKey,
            sessionId: Object.hasOwn(sessions, payload.conversationKey) ? sessions[payload.conversationKey] : null,
          };
      } else if (endpoint === WEIXIN_ENDPOINTS.setSessionBinding) {
        if (typeof controller.setSessionBinding !== 'function') throw new Error('Session binding write is unavailable');
        value = await controller.setSessionBinding(payload.botId, {
          conversationKey: payload.conversationKey,
          sessionId: payload.sessionId,
          signal,
        });
      } else {
```

</details>

**依据 4 · 作者声明**：[CHANGELOG.md:40-41](https://github.com/xmanrui/dsh-im/blob/f59d193c212d11aa914f5a5775abeb080427a901/CHANGELOG.md#L40-L41)

作者报告微信绑定限制，此处未执行。

```text
- 微信新增 `bot.session-binding.get` 和 `bot.session-binding.set` 管理 RPC，用于读取和切换私聊的 Session 绑定。写入复用现有会话绑定流程，仅限当前微信账号所有者的单聊及其当前工作区；归档会话、过期绑定和已绑定 DS Bot 的对话不能用此接口切换。
  Weixin adds management RPCs `bot.session-binding.get` and `bot.session-binding.set` to read and switch private-chat Session bindings. Writes reuse the existing binding flow and are limited to the account owner’s private chat and its current workspace; archived Sessions, stale bindings, and DS Bot-managed conversations cannot be switched through this endpoint. ([#561](https://github.com/xmanrui/dsh-im/pull/561))
```

**依据 5 · 源码核查**：[plugin-src/host/channels/feishu/production.mjs:287-295](https://github.com/xmanrui/dsh-im/blob/f59d193c212d11aa914f5a5775abeb080427a901/plugin-src/host/channels/feishu/production.mjs#L287-L295)

生产运行时每个机器人收到工作区 policy provider。

```text
        ownerOpenIds: botConfig.ownerOpenIds ?? [botConfig.ownerOpenId],
        harness: workspaceScope.harness,
        state: workspaceScope.state,
        groupHistory: internals.groupHistory ?? getGroupHistoryStore(ctx, config),
        contextEnhancement: { botId: id, getSettings: () => workspaces.contextEnhancementFor(id) },
        accessPolicy: accessPolicyProvider(workspaces, id, {
          channel: 'feishu', config: botConfig,
        }),
        replyTimeoutMs: config.replyTimeoutMs ?? 600_000,
```

**依据 6 · 源码核查**：[src/channels/feishu/feishu-runtime.mjs:379-394](https://github.com/xmanrui/dsh-im/blob/f59d193c212d11aa914f5a5775abeb080427a901/src/channels/feishu/feishu-runtime.mjs#L379-L394)

内部消息桥承接 provider；外部消费者是独立范围。

<details>
<summary>查看原文（16行）</summary>

```text
      const client = new this.#lark.Client(larkConfig);
      this.#client = client;
      const channel = new VerifiedFeishuChannel({
        client,
        initialText: t('已连接 DeepSeek Harness，正在思考…'),
      });
      const bridge = this.#consumerMode === 'external-consumer' ? null : new FeishuHarnessBridge({
        client,
        channel,
        harness: this.#harness,
        state: this.#state,
        contextEnhancement: this.#contextEnhancement,
      groupHistory: this.#groupHistory,
        groupHistoryScope: this.#domain,
        accessPolicy: this.#accessPolicy,
        status: this.#status,
```

</details>

**依据 7 · 源码核查**：[plugin-src/host/channels/shared/access-policy-production.mjs:138-158](https://github.com/xmanrui/dsh-im/blob/f59d193c212d11aa914f5a5775abeb080427a901/plugin-src/host/channels/shared/access-policy-production.mjs#L138-L158)

provider 读提交策略，可信拥有者名单是独立判断。

<details>
<summary>查看原文（21行）</summary>

```text
export function accessPolicyProvider(workspaces, botId, { channel, config, equals } = {}) {
  if (!workspaces || typeof workspaces.accessPolicyFor !== 'function') {
    throw new TypeError('A workspace store with access policies is required');
  }
  const privilegedSenderIds = new Set(privilegedSenderIdsFor(channel, config));
  const sameSender = typeof equals === 'function' ? equals : (left, right) => left === right;
  return Object.freeze({
    botId,
    getSettings: () => workspaces.accessPolicyFor(botId),
    isPrivileged(senderIds, conversationType) {
      if (!['direct', 'group'].includes(conversationType)) return false;
      const candidates = Array.isArray(senderIds) ? senderIds : [senderIds];
      try {
        return candidates.some((senderId) => typeof senderId === 'string'
          && [...privilegedSenderIds].some((privilegedId) => (
            sameSender(senderId.trim(), privilegedId) === true
          )));
      } catch {
        return false;
      }
    },
```

</details>

**依据 8 · 源码核查**：[plugin-src/host/channels/shared/access-policy-production.mjs:100-119](https://github.com/xmanrui/dsh-im/blob/f59d193c212d11aa914f5a5775abeb080427a901/plugin-src/host/channels/shared/access-policy-production.mjs#L100-L119)

新建机器人初始化与迁移区分，已配置可允许。

<details>
<summary>查看原文（20行）</summary>

```text
/**
 * Seed newly connected bots after startup has migrated existing bots with
 * initialAccessPolicyFor(). Open Feishu/QQ messages and commands in both chat
 * types; workspace ensure() preserves any policy already saved.
 */
export function newBotAccessPolicyFor(channel, config = {}) {
  const key = String(channel ?? '').trim().toLowerCase();
  // New Telegram bots must not implicitly admit every group participant.
  // Saved policies and the legacy migration path deliberately remain unchanged.
  if (key === 'telegram') {
    const users = cleanIds(config.allowedUsers);
    return createAccessPolicy({
      direct: allowlistScope(users),
      group: allowlistScope(users),
    });
  }
  if (key === 'feishu' || key === 'qq') {
    return createAccessPolicy({ direct: openScope(), group: openScope() });
  }
  return initialAccessPolicyFor(channel, config);
```

</details>

**依据 9 · 源码核查**：[src/channels/shared/bot-workspace-store.mjs:780-785](https://github.com/xmanrui/dsh-im/blob/f59d193c212d11aa914f5a5775abeb080427a901/src/channels/shared/bot-workspace-store.mjs#L780-L785)

工作区已保存快照无对应记录时返回空。

```text
  accessPolicyFor(botId) {
    const id = botIdOf(botId);
    return this.has(id) && Object.hasOwn(this.#accessPolicies, id)
      ? this.#accessPolicies[id]
      : null;
  }
```

**依据 10 · 源码核查**：[src/channels/shared/access-policy.mjs:198-220](https://github.com/xmanrui/dsh-im/blob/f59d193c212d11aa914f5a5775abeb080427a901/src/channels/shared/access-policy.mjs#L198-L220)

提交策略规范化失败直接拒绝。

<details>
<summary>查看原文（23行）</summary>

```text
const POLICY_UNAVAILABLE = Object.freeze({ allowed: false, reason: 'policy-unavailable' });
const INVALID_CONTEXT = Object.freeze({ allowed: false, reason: 'invalid-context' });
const SENDER_UNAVAILABLE = Object.freeze({ allowed: false, reason: 'sender-unavailable' });
const SENDER_NOT_ALLOWED = Object.freeze({ allowed: false, reason: 'sender-not-allowed' });
const COMMAND_NOT_ALLOWED = Object.freeze({ allowed: false, reason: 'command-not-allowed' });

/**
 * Decide access for one ordinary message or one already-recognized command.
 * `senderIds` accepts multiple identities so WhatsApp can reuse its JID aliases.
 * Privileged/owner bypass is intentionally handled by the inbound adapter.
 */
export function evaluateAccessPolicy(policy, {
  conversationType,
  senderIds,
  isCommand = false,
  command = null,
  equals = (left, right) => left === right,
} = {}) {
  const normalizedPolicy = normalizeAccessPolicy(policy);
  if (!normalizedPolicy) return POLICY_UNAVAILABLE;
  if (!ACCESS_POLICY_CONVERSATION_TYPES.includes(conversationType)
    || typeof isCommand !== 'boolean' || typeof equals !== 'function') {
    return INVALID_CONTEXT;
```

</details>

**依据 11 · 源码核查**：[src/channels/feishu/message-utils.mjs:555-569](https://github.com/xmanrui/dsh-im/blob/f59d193c212d11aa914f5a5775abeb080427a901/src/channels/feishu/message-utils.mjs#L555-L569)

合并转发从实际引用记录格式化而来。

<details>
<summary>查看原文（15行）</summary>

```text
          message_id: messageId,
          message_type: messageType,
          content: item.body?.content,
          mentions: item.mentions ?? [],
        },
      };
      const parsed = parsedMessageContent(quotedEvent);
      const post = postContent(quotedEvent, parsed);
      const quoted = extractInboundMessage(quotedEvent, client);
      const content = messageType === 'merge_forward'
        ? formatFeishuMergeForward(items, messageId)
        : messageType === 'interactive'
          ? interactiveCardText(parsed)
          : quoted.content;
      const attachments = feishuReplyAttachments(messageType, parsed, post);
```

</details>

**依据 12 · 源码核查**：[src/channels/feishu/message-utils.mjs:597-612](https://github.com/xmanrui/dsh-im/blob/f59d193c212d11aa914f5a5775abeb080427a901/src/channels/feishu/message-utils.mjs#L597-L612)

合并转发标为参考而非命令，子附件不下载。

<details>
<summary>查看原文（16行）</summary>

```text
  const post = postContent(event, parsed);
  const standaloneImageKey = messageType === 'image'
    ? nonEmptyString(parsed?.image_key)
    : null;
  const imageKeys = standaloneImageKey ? [standaloneImageKey] : post?.imageKeys ?? [];
  const file = messageType === 'file' ? feishuFileSource(event, client, parsed) : null;
  // A merged record is reference material, not command text. Resolve it lazily
  // through the same permission-checked message lookup as a quoted record;
  // never download its child resources (Feishu rejects those with 234043).
  const replyTo = messageType === 'merge_forward'
    ? feishuReplyReference(event, client, nonEmptyString(event?.message?.message_id))
    : feishuReplyReference(event, client);
  // A forwarded card arrives as `interactive`. Without this branch its text was
  // dropped entirely, so the message looked empty and the reader got the
  // "text, image and file only" notice — even though the same extraction is
  // already trusted for quoted cards (`feishuReplyReference`).
```

</details>

#### 缺口

- 没有运行目标部署，实际机器人已提交策略、群留存和引用查找权限未知。
  **影响**：源码能解释生产缺损策略与直接 Bridge 的差异，不能确认现场的有效 open 策略、拥有者和绑定范围。
  **进一步探讨**：在隔离测试机器人逐项核对生产已提交策略、获准普通消息、引用与历史读取。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 飞书过程层如何避免把最终段落再次发到进度里？

**研究主题**：工程质量与复用、功能与机制

#### 完整回答

在使用原生过程事件的回合，助手正文更新会按可识别 step 暂存；同一步的后续更新替代既有项，真正遇到工具调用才刷出此前正文，并清理进行中的阶段标记。转入结束时暂存尾段直接清空，所以不会由这条原生过程层再送最后一组正文。最终回答沿原有独立路径处理，过程失败只影响过程；只发最终答的模式不开原生过程，也不建过程卡，话题中则使用线程卡片而非原生过程。Goal 继续回合根据事件 turn 和来源归属而非上一条 IM 请求的快照，故完成前后的呈现关联需要分别验收。此处没有把状态 done 当作平台一定收到了最终正文。

#### 证据与依据

**依据 1 · 源码核查**：[src/channels/feishu/live-cot.mjs:173-209](https://github.com/xmanrui/dsh-im/blob/f59d193c212d11aa914f5a5775abeb080427a901/src/channels/feishu/live-cot.mjs#L173-L209)

正文暂存、按 step 替换和工具事件刷出。

<details>
<summary>查看原文（37行）</summary>

```text
  #holdAssistant(update) {
    if (!update?.text) return;
    const step = Number.isSafeInteger(update.step) ? update.step : null;
    const index = step === null
      ? -1
      : this.#heldAssistant.findIndex((assistant) => assistant.step === step);
    if (index >= 0) this.#heldAssistant[index] = update;
    else this.#heldAssistant.push(update);
  }

  async handle(update) {
    if (!update || this.#finished || this.#broken) return;
    if (update.type === 'turn-start') {
      await this.#start(update.turn);
      return;
    }
    await this.#start(update.turn);
    if (update.type === 'reasoning') {
      if (!update.text) return;
      const messageId = `reasoning-${this.#turn}`;
      if (!this.#reasoningOpen) {
        this.#reasoningOpen = true;
        await this.#write([
          cotEvent('REASONING_MESSAGE_START', { messageId, role: 'reasoning' }),
        ]);
      }
      await this.#write([
        cotEvent('REASONING_MESSAGE_CONTENT', { messageId, delta: update.text }),
      ]);
      return;
    }
    if (update.type === 'assistant-message') {
      this.#holdAssistant(update);
      return;
    }
    if (update.type === 'tool') {
      await this.#flushHeldAssistant();
```

</details>

**依据 2 · 源码核查**：[src/channels/feishu/live-cot.mjs:245-270](https://github.com/xmanrui/dsh-im/blob/f59d193c212d11aa914f5a5775abeb080427a901/src/channels/feishu/live-cot.mjs#L245-L270)

结束时只封过程链且丢弃尾段。

<details>
<summary>查看原文（26行）</summary>

```text
  async finish(reason) {
    if (this.#finished) {
      await this.#chain;
      return;
    }
    this.#finished = true;
    this.#heldAssistant = [];
    if (this.#turn === null || this.#broken) {
      await this.#chain;
      return;
    }
    await this.#closeReasoning();
    const failure = reason instanceof Error
      ? reason.message
      : turnFailure(reason);
    await this.#write([
      failure
        ? cotEvent('RUN_ERROR', { message: failure, code: 'TURN_FAILED' })
        : cotEvent('RUN_FINISHED', {
            threadId: this.#chatId,
            runId: `turn-${this.#turn}`,
            status: 'done',
          }),
    ]);
    await this.#chain;
  }
```

</details>

**依据 3 · 源码核查**：[src/channels/feishu/bridge.mjs:6012-6036](https://github.com/xmanrui/dsh-im/blob/f59d193c212d11aa914f5a5775abeb080427a901/src/channels/feishu/bridge.mjs#L6012-L6036)

仅最终答、话题卡与原生过程分支。

<details>
<summary>查看原文（25行）</summary>

```text
    // 飞书原生思考过程按 chat_id 创建，不会落进话题（#244）；话题内的回合改用
    // 实时过程卡（以 reply_in_thread 回复留在话题内），避免过程出现在话题外。
    // 只发最终回答的回合（三项内容全关）不能留下任何过程呈现：原生思考过程、
    // 实时过程卡与"思考中"心跳都是过程内容，答案出现即是唯一消息。
    const replyContent = normalizeReplyContent(this.#harness.currentReplyContent?.());
    const answerOnly = !replyContent.narration && !replyContent.tools && !replyContent.thinking;
    const liveCotInTopic = this.#stepPushMode === FEISHU_STEP_PUSH_MODES.LIVE_COT
      && this.#replyInThreadFor(messageId);
    const streamingCard = !answerOnly
      && (this.#stepPushMode === FEISHU_STEP_PUSH_MODES.STREAMING_CARD || liveCotInTopic);
    const liveCot = !answerOnly
      && this.#stepPushMode === FEISHU_STEP_PUSH_MODES.LIVE_COT
      && !liveCotInTopic
      && typeof this.#channel?.createCot === 'function'
      && typeof this.#channel?.writeCotEvents === 'function';
    const cot = liveCot
      ? new FeishuLiveCot(this.#channel, chatId, {
          replyTo: messageId,
          hidden: false,
          onFailure: (error) => this.#logger.warn?.(
            '[dsh-feishu] native live process failed; final answer will continue:',
            error?.message ?? String(error),
          ),
        })
      : null;
```

</details>

**依据 4 · 源码核查**：[src/channels/feishu/bridge.mjs:4590-4633](https://github.com/xmanrui/dsh-im/blob/f59d193c212d11aa914f5a5775abeb080427a901/src/channels/feishu/bridge.mjs#L4590-L4633)

Goal 与背景继续按事件 turn 及来源判定。

<details>
<summary>查看原文（44行）</summary>

```text
   *
   * Ownership is decided from the event itself, never from `#imTurnKeys`: the
   * goal driver opens the next round in the same tick as `turn/end`, while the
   * previous IM ask is still sealing its card, so an `#isImTurn` snapshot taken
   * then is stale and used to drop the whole round.
   */
  async #feedGoalRoundTurn(sessionId, event) {
    if (this.#signal?.aborted) return;
    const type = event.type;
    const started = this.#goalTurnStarts.get(sessionId);
    if (type === 'turn/start') {
      const turn = event.data?.turn;
      if (Number.isSafeInteger(turn) && (!started || event.seq > started.seq)) {
        this.#goalTurnStarts.set(sessionId, { turn, seq: event.seq, hasInput: false });
      }
      return;
    }
    if (type === 'step/start') {
      if (started?.turn === event.data?.turn && event.seq > (started.stepSeq ?? started.seq)) {
        started.step = event.data?.step;
        started.stepSeq = event.seq;
      }
      return;
    }
    if (type === 'user/message') {
      const source = event.data?.source;
      const backgroundNotice = isToolJobCompletion(source);
      const turn = this.#goalRoundTurn(sessionId, event);
      const matchingStart = started && started.turn === turn && event.seq > started.seq;
      if (backgroundNotice) {
        // Harness uses the same notice for wakeups and injections. Only the
        // first substantive input of the first step can open a delivery.
        if (event.surfaceOp !== 'append' || !matchingStart || started.ended
          || started.step !== 1 || started.hasInput) return;
        started.hasInput = true;
        started.background = true;
      } else {
        // Runtime snapshots are context, not a human taking over the card.
        if (source?.kind === 'runtime-context' || source?.form === 'snapshot') return;
        if (matchingStart) started.hasInput = true;
        if (source?.kind !== 'goal') {
          this.#releaseGoalRounds(sessionId);
          return;
        }
```

</details>

#### 缺口

- 没有真实飞书话题、断线与多段最终答并发的本轮记录。
  **影响**：不能保证所有通道、模式或远端界面无重复。
  **进一步探讨**：使用合成的过程正文、工具调用、多段最终答和断线时间线对照目标回执。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 投递不确定时怎样复查，什么改进值得测试？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

建议已有授权的单机器人先在隔离聊天验证一份无敏感文本回执。首次成本是凭据、机器人权限、工作区配置和会话确认；持续成本有消息平台、宿主和模型用量以及人工核对；失败成本取决于有没有回执及需要人工补查的时间。共享收据能表示 sent、failed 和 unknown 并保存 providerMessageIds，微信材料错误就有明确的未知结果提示，提醒先查会话而非立即重投。可进一步试验把同一操作关联 ID 在工作区、账号、会话的最终回执中直观显示；用合成丢失回执及重新绑定事件检验重复投递误报和审阅时间，若仍无法确定目标并且重复率不降，则保留人工回查。没有实施该方案或运行发送测试。

固定差异显示，共用投递设置文档和 per-bot 回复内容模型未变化，宿主新增在会话同步目标查询上执行开关，通道侧目标解析也使用同一判断。两项都关时返回空的会话同步目标，从而对原 DSH Web 输入或外部服务通知产生的镜像过程和答复生效；读取抛错则保留原查询路径，与设置文档规范化受损值判为关闭是不同情形。它不关闭由当前机器人聊天发起的代表性普通回复；普通答复用飞书本回合的独立过程与结束路径。管理 RPC 的目标建议新增发言人显示名和时间的允许字段，但建议不是已验证的会话或实际投递。WhatsApp 恢复、微信视频和 Discord 表格只按相应作者变更记录保留，不把飞书文字范围外推。

#### 证据与依据

**依据 1 · 源码核查**：[src/channels/shared/semantic/delivery.mjs:109-137](https://github.com/xmanrui/dsh-im/blob/f59d193c212d11aa914f5a5775abeb080427a901/src/channels/shared/semantic/delivery.mjs#L109-L137)

共享回执状态及平台消息引用。

<details>
<summary>查看原文（29行）</summary>

```text
export function artifactOutcomeForError(error) {
  const code = typeof error === 'string' ? error : error?.code;
  if (code === 'artifact-delivery-uncertain') return 'unknown';
  if (REJECTED_ARTIFACT_ERRORS.has(code)) return 'rejected';
  return 'failed';
}

export function createDeliveryReceipt({
  deliveryId,
  presentation,
  providerMessageIds = [],
  artifacts = [],
  deliveryOutcome,
  reason,
}) {
  if (deliveryOutcome !== undefined && !DELIVERY_OUTCOMES.has(deliveryOutcome)) {
    throw new TypeError('deliveryOutcome must be sent, failed, or unknown');
  }
  const normalizedReason = reason === undefined
    ? undefined
    : requiredString(reason, 'delivery reason');
  return Object.freeze({
    schemaVersion: DELIVERY_RECEIPT_SCHEMA_VERSION,
    deliveryId: requiredString(deliveryId, 'deliveryId'),
    presentation: requiredString(presentation, 'presentation'),
    providerMessageIds: providerIds(providerMessageIds),
    ...(deliveryOutcome === undefined ? {} : { deliveryOutcome }),
    ...(normalizedReason === undefined ? {} : { reason: normalizedReason }),
    artifacts: artifactResults(artifacts),
```

</details>

**依据 2 · 源码核查**：[src/channels/weixin/weixin-bridge.mjs:277-291](https://github.com/xmanrui/dsh-im/blob/f59d193c212d11aa914f5a5775abeb080427a901/src/channels/weixin/weixin-bridge.mjs#L277-L291)

未知结果提示与权限、限流、超时区分。

<details>
<summary>查看原文（15行）</summary>

```text
function artifactFailureText(fileName, error) {
  const name = String(fileName ?? t('结果文件')).replace(/[\r\n]+/g, ' ').trim() || t('结果文件');
  switch (error?.code) {
    case 'artifact-delivery-uncertain':
      return t('结果文件「{name}」发送结果未能确认，请先检查聊天内是否已收到，不要立即重试。', { name });
    case 'artifact-permission-required':
      return t('结果文件「{name}」已生成，但微信机器人当前没有文件消息发送权限，请检查机器人文件消息能力。', { name });
    case 'artifact-too-large':
      return t('结果文件「{name}」超过当前微信会话可发送的文件大小，未发送。', { name });
    case 'artifact-upload-timeout':
      return t('结果文件「{name}」上传微信时长时间没有进展，已超时，文件尚未发送。请检查网络后重试，或压缩、拆分文件后发送。', { name });
    case 'artifact-rate-limited':
      return t('结果文件「{name}」暂时被微信限流，未能发送，请稍后重试。', { name });
    case 'artifact-provider-rejected':
      return t('结果文件「{name}」已生成，但微信拒绝了该文件消息。', { name });
```

</details>

**依据 3 · 作者声明**：[CHANGELOG.md:18-25](https://github.com/xmanrui/dsh-im/blob/f59d193c212d11aa914f5a5775abeb080427a901/CHANGELOG.md#L18-L25)

作者区分微信回退、飞书重新绑定与交接。

```text
- 微信发送 `.mp4`、`.mov` 或 `.m4v` 产物时优先使用 iLink 原生视频消息（`media_type=2`、`video_item`）。仅在服务明确拒绝原生视频时回退为文件；遇到限流、取消或投递结果不确定时不会立即重发。
  Weixin sends `.mp4`, `.mov`, and `.m4v` artifacts as native iLink video messages (`media_type=2`, `video_item`). An explicit provider rejection can fall back to a file; rate-limited, canceled, or uncertain deliveries are not retried as files. ([#613](https://github.com/xmanrui/dsh-im/pull/613))

- 目标续跑的轮次在「刚刚由 IM 消息创建/接续」时整轮静默：事件归属原先按 `#isImTurn()` 快照判断，而上一条 IM 回答还在投递、`#imTurnKeys` 尚未清空，Goal driver 已经在同一个 `turn/end` 后开了下一轮，于是这一轮被误判成 IM 回合整个丢弃——不开卡、不推工具、不推结果。现在归属由事件自身决定（`source.kind === "goal"` 才开轮，过程事件按 `turn` 精确匹配），人手回合改为只交还卡片不封卡，并在开卡前等待上一条 IM 回合封卡完成。
  The first continuation round stayed silent when a Goal was created or continued straight out of an IM message: ownership was read from an `#isImTurn()` snapshot while the previous IM answer was still being delivered, so the round the Goal driver had already opened in the same tick was dropped as if it were an IM turn — no card, no tool progress, no result. Ownership now comes from the events themselves (`source.kind === "goal"` opens a round, process events match their `turn`), a human turn hands the card back without sealing it, and a new round waits for the previous IM turn to seal its card first.

- 交接等待期间若会话已重新绑定或连接已关闭，放弃旧 Goal 的建卡，避免旧会话内容进入新绑定。
  Recheck conversation binding and connection lifetime after handover waits so an old Goal cannot open a card after rebinding or shutdown.
```

**依据 4 · 源码核查**：[src/channels/shared/delivery-sync-settings.mjs:1-22](https://github.com/xmanrui/dsh-im/blob/f59d193c212d11aa914f5a5775abeb080427a901/src/channels/shared/delivery-sync-settings.mjs#L1-L22)

同步设置限定非会话原渠道发起的输入或答复。

<details>
<summary>查看原文（22行）</summary>

```text
// Global (not per-bot) settings that decide whether dsh-im delivers turns the
// IM user did not start themselves: a turn initiated in the DSH Web GUI and a
// turn initiated by a service notice (a schedule reminder, a subagent settling,
// an answered question). The same document also carries the two text prefixes
// that mark a mirrored user message and a delivered model answer.

export const DELIVERY_SYNC_SETTINGS_VERSION = 1;

/** Longest accepted icon prefix, in characters. */
export const DELIVERY_SYNC_ICON_MAX_LENGTH = 32;

export const DEFAULT_DELIVERY_SYNC_SETTINGS = Object.freeze({
  // Mirror the user's own Web input into the chat. Off by default: a chat that
  // receives every desktop keystroke is noisy until the reader asks for it.
  mirrorUserInput: false,
  // Deliver the model answer of a turn that did not start in this chat. Off by
  // default like the input mirror: mirroring is something the reader asks for,
  // never something a fresh or unreadable document starts on its own.
  deliverModelAnswers: false,
  inputIcon: '',
  modelIcon: '',
});
```

</details>

**依据 5 · 源码核查**：[src/channels/shared/delivery-sync-settings.mjs:69-81](https://github.com/xmanrui/dsh-im/blob/f59d193c212d11aa914f5a5775abeb080427a901/src/channels/shared/delivery-sync-settings.mjs#L69-L81)

损坏值的规范化回退，与读取抛错有区别。

<details>
<summary>查看原文（13行）</summary>

```text
/**
 * Whether both delivery switches are off. This is the one predicate for
 * silencing a Session's targets: the coordinator's target path and a channel's
 * own mirror (the Feishu process card) both consult it, so "both off means this
 * chat receives nothing" holds for every path that follows a Session.
 *
 * A value that cannot be normalized counts as off, so a damaged document fails
 * closed here as it does in the coordinator.
 */
export function deliverySwitchesOff(value) {
  const settings = normalizeDeliverySyncSettings(value) ?? DEFAULT_DELIVERY_SYNC_SETTINGS;
  return settings.mirrorUserInput === false && settings.deliverModelAnswers === false;
}
```

</details>

**依据 6 · 源码核查**：[plugin-src/host/index.mjs:118-131](https://github.com/xmanrui/dsh-im/blob/f59d193c212d11aa914f5a5775abeb080427a901/plugin-src/host/index.mjs#L118-L131)

宿主会话同步目标被双 off 门控，读取抛错保留原路径。

<details>
<summary>查看原文（14行）</summary>

```text
      // The delivery switches are the master for everything that follows a Session
      // through its targets: with both off, `listSessionSyncTargets` answers empty,
      // so neither the coordinator nor a channel's own mirror (Feishu card) sends.
      // A settings read failure must not disable delivery, so it falls through.
      if (typeof deliveryService.listSessionSyncTargets === 'function') {
        const rawListSessionSyncTargets = deliveryService.listSessionSyncTargets.bind(deliveryService);
        deliveryService.listSessionSyncTargets = async (sessionId) => {
          try {
            if (deliverySwitchesOff(await getDeliverySyncSettingsStore(config).get())) return [];
          } catch {
            // keep the unwrapped behaviour
          }
          return rawListSessionSyncTargets(sessionId);
        };
```

</details>

**依据 7 · 源码核查**：[plugin-src/host/session-sync-targets.mjs:36-48](https://github.com/xmanrui/dsh-im/blob/f59d193c212d11aa914f5a5775abeb080427a901/plugin-src/host/session-sync-targets.mjs#L36-L48)

通道侧也在解析目标前检查当前同步设置。

<details>
<summary>查看原文（13行）</summary>

```text
  const switchesOff = async () => {
    try {
      return deliverySwitchesOff(await loadSettings());
    } catch {
      return false;
    }
  };

  return async function sessionSyncTargetsFor(sessionId) {
    if (typeof workspaces?.listSessionSyncTargets !== 'function') return [];
    if (typeof sessionId !== 'string' || !sessionId) return [];
    if (await switchesOff()) return [];
    const matches = [];
```

</details>

**依据 8 · 源码核查**：[plugin-src/host/delivery-service.mjs:274-291](https://github.com/xmanrui/dsh-im/blob/f59d193c212d11aa914f5a5775abeb080427a901/plugin-src/host/delivery-service.mjs#L274-L291)

目标建议仅带白名单显示字段。

<details>
<summary>查看原文（18行）</summary>

```text
        channel: adapter.channel,
        suggestions: suggestions.map((suggestion) => {
          // Only the two display fields cross the management RPC boundary.
          const { context: display, ...target } = suggestion ?? {};
          const { speakerName, lastSpokeAt } = display ?? {};
          const context = {
            ...(typeof speakerName === 'string' && speakerName.trim()
              ? { speakerName: speakerName.trim().slice(0, 80) } : {}),
            ...(typeof lastSpokeAt === 'string' && Number.isFinite(Date.parse(lastSpokeAt))
              ? { lastSpokeAt } : {}),
          };
          return {
            ...normalizeDeliveryTarget(adapter.channel, target, { targetIdRequired: false }),
            ...(Object.keys(context).length ? { context } : {}),
          };
        }),
      };
    } catch (error) {
```

</details>

**依据 9 · 源码核查**：[src/channels/feishu/bridge.mjs:6012-6036](https://github.com/xmanrui/dsh-im/blob/f59d193c212d11aa914f5a5775abeb080427a901/src/channels/feishu/bridge.mjs#L6012-L6036)

当前飞书聊天回合使用独立过程/只答分支。

<details>
<summary>查看原文（25行）</summary>

```text
    // 飞书原生思考过程按 chat_id 创建，不会落进话题（#244）；话题内的回合改用
    // 实时过程卡（以 reply_in_thread 回复留在话题内），避免过程出现在话题外。
    // 只发最终回答的回合（三项内容全关）不能留下任何过程呈现：原生思考过程、
    // 实时过程卡与"思考中"心跳都是过程内容，答案出现即是唯一消息。
    const replyContent = normalizeReplyContent(this.#harness.currentReplyContent?.());
    const answerOnly = !replyContent.narration && !replyContent.tools && !replyContent.thinking;
    const liveCotInTopic = this.#stepPushMode === FEISHU_STEP_PUSH_MODES.LIVE_COT
      && this.#replyInThreadFor(messageId);
    const streamingCard = !answerOnly
      && (this.#stepPushMode === FEISHU_STEP_PUSH_MODES.STREAMING_CARD || liveCotInTopic);
    const liveCot = !answerOnly
      && this.#stepPushMode === FEISHU_STEP_PUSH_MODES.LIVE_COT
      && !liveCotInTopic
      && typeof this.#channel?.createCot === 'function'
      && typeof this.#channel?.writeCotEvents === 'function';
    const cot = liveCot
      ? new FeishuLiveCot(this.#channel, chatId, {
          replyTo: messageId,
          hidden: false,
          onFailure: (error) => this.#logger.warn?.(
            '[dsh-feishu] native live process failed; final answer will continue:',
            error?.message ?? String(error),
          ),
        })
      : null;
```

</details>

**依据 10 · 作者声明**：[CHANGELOG.md:13-19](https://github.com/xmanrui/dsh-im/blob/f59d193c212d11aa914f5a5775abeb080427a901/CHANGELOG.md#L13-L19)

各其他平台的修复只引用作者范围。

```text
- 飞书带标题的 `/new` 可在消息队列外处理。卡片操作超时时可回退到文字投递，后台任务完成后可向聊天发送结果。
  Feishu handles titled `/new` commands outside the message queue, preserves text fallback when card operations time out, and delivers background job results.
- WhatsApp 在 Web 版本遭拒时可恢复连接，并过滤控制事件。
  WhatsApp recovers from Web version rejection and filters control events.

- 微信发送 `.mp4`、`.mov` 或 `.m4v` 产物时优先使用 iLink 原生视频消息（`media_type=2`、`video_item`）。仅在服务明确拒绝原生视频时回退为文件；遇到限流、取消或投递结果不确定时不会立即重发。
  Weixin sends `.mp4`, `.mov`, and `.m4v` artifacts as native iLink video messages (`media_type=2`, `video_item`). An explicit provider rejection can fall back to a file; rate-limited, canceled, or uncertain deliveries are not retried as files. ([#613](https://github.com/xmanrui/dsh-im/pull/613))
```

#### 缺口

- 没有同版本真实平台投递、断连恢复和账单证据。
  **影响**：收据未验证为端到端送达，也不能许诺恰好一次。
  **进一步探讨**：在获准临时聊天用固定时间线对照平台记录、回执和原 DSH 会话。

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)
