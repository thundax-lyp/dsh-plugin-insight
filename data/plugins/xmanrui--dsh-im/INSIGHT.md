# dsh-im

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[6d49cfe](https://github.com/xmanrui/dsh-im/tree/6d49cfe625a383da76ebc03723e60654539f70f8)

<!-- BEGIN META -->
[![GitHub ★ 3,908](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3%2C908&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/xmanrui/dsh-im) [![npm 30d 111,263](https://img.shields.io/static/v1?label=npm+30d&message=111%2C263&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@xmanrui/dsh-im) [![最新发布 2026-11-04](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-04&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@xmanrui/dsh-im)
<!-- END META -->

> **功能**：将 Telegram、飞书等即时通信渠道接入 DSH，以机器人收发任务、结果和状态。

> **亮点**：[Q01](#research-q01) 在 DSH 工作区基础上接入聊天渠道，[Q03](#research-q03) 细化部分通道的回复过程控制。

> **主要限制**：[Q02](#research-q02) 的访问和群留存处于不同环节，[Q04](#research-q04) 的平台回执也可能未知。需要分别核对实际记录和消息去向。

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
  - [Q01 · 有哪些远程任务适合这个桥，何时算渠道启动？](#detail-section-11)
  - [Q02 · 机器人回复允许名单是否也控制群历史持久化和命令？](#detail-section-12)
  - [Q03 · 新版回复内容开关怎样改变飞书可见答复，能否据此控制内部记录？](#detail-section-13)
  - [Q04 · 怎样试用主动投递并识别未知结果，何时退回原 Web？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：离开 DSH 桌面后，希望在个人聊天窗口提交一个已有工作区任务，并确认结果回到预期会话。

原 DSH Web 已可完成会话任务；插件增加手机聊天和通知出口，需要逐个平台确认投递目标。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 会话桥 | 从聊天提交 DSH 任务 | 需要真实机器人与对应工作区 |
| 回复内容控制 | 调整过程在 IM 的可见性 | 另核对标题、入站和历史留存 |
| 主动投递核对 | 检查实际目标和账户 | 无有效回执时保留未知 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 会话与工作区服务 | 必需 | 启用机器人背后的任务 | 管理入口不代表连接 |
| 已授权机器人及网络 | 对应渠道必需 | 收发平台事件 | 不要切别的目标补发 |
| 目标与账户核对 | 主动投递必需 | 确认落点 | 未知时回平台查询 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户创建独立测试会话 | 确认账户及允许范围 |
| 对照 | 用户查看消息来源和平台结果 | 目标与预期匹配 |
| 退出 | 结果未知先查平台 | 确认前不重发 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 机器人账号或模型用量未测 | 设置权限和绑定 | 按平台单独核查 |
| 持续 | 轮询和历史存储量未知 | 核对实际落点 | 隐私边界尚未实证 |
| 恢复 | 重复发送成本未估 | 等回执并对照平台 | 可撤回性因服务而异 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 远程入口 | 渠道接到共享宿主会话 | 真实持续可用率 |
| 回复控制 | 共享类型过滤及飞书判断 | 各通道实际展示 |
| 目标核对 | 摘要、指纹和回执检查 | 断连后最终状态 |

> **思考**：[Q02](#research-q02) 的访问和群留存处于不同环节，[Q04](#research-q04) 的平台回执也可能未知。需要分别核对实际记录和消息去向。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 在 DSH 工作区基础上接入聊天渠道，[Q03](#research-q03) 细化部分通道的回复过程控制。

通道启用局部失败可隔离。消息留存、回复展示、真实投递要使用不同证据确认。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的访问和群留存处于不同环节，[Q04](#research-q04) 的平台回执也可能未知。需要分别核对实际记录和消息去向。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 以单机器人和无敏感内容测试聊天观察。无法核对落点时退出并回原 Web。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查源码的宿主挂载、代表入站、访问策略和回复投递。未验证任何平台、宿主或真实任务。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、package.json、plugin-src/host/delivery-service.mjs、plugin-src/host/index.mjs、src/channels/feishu/bridge.mjs、src/channels/shared/access-policy.mjs、src/channels/shared/reply-content.mjs、src/channels/telegram/telegram-runtime.mjs 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：抽读根包启动、Telegram、飞书设置和共享投递，不审计所有平台与独立桌面子包。
- 下一步：用独立机器人、两个已知聊天与一个公开任务核对平台和宿主来源。未运行。

**分析版本**

- **仓库**：[xmanrui/dsh-im](https://github.com/xmanrui/dsh-im)
- **版本号**：5.11.0（[固定提交 6d49cfe](https://github.com/xmanrui/dsh-im/tree/6d49cfe625a383da76ebc03723e60654539f70f8)）
- **版本日期**：2026-11-26（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 提出可回查的操作 ID 同步绑定目标、账号和回执，检验重启或丢回执能否少发重复消息。

用独立机器人、两个已知聊天与一个公开任务核对平台和宿主来源。未运行。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 407 | 104211 | 90869 | 7619 | — |
| .md | source | 107 | 24963 | — | — | 494148 |
| .js | source | 93 | 52525 | 49929 | 1312 | — |
| .mjs | test | 318 | 138057 | 126922 | 2554 | — |
| .js | test | 4 | 575 | 549 | 8 | — |
| .mjs | example | 3 | 322 | 290 | 12 | — |
| .js | example | 2 | 78 | 73 | 5 | — |
| .md | example | 1 | 34 | — | — | 223 |

</details>

**活跃度**

[![近30天新建 90](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=90&color=737b86&logo=github)](https://github.com/xmanrui/dsh-im/issues?q=is%3Aissue+created%3A2026-11-01T04%3A48%3A20.777Z..2026-12-01T04%3A48%3A20.777Z) [![近30天关闭 13](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=13&color=737b86&logo=github)](https://github.com/xmanrui/dsh-im/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T04%3A48%3A20.777Z..2026-12-01T04%3A48%3A20.777Z)

暂未获取：Issue 未关闭。

统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断 DSH 任务能否从个人测试聊天进入会话并安全交付，明确管理、留存和未知投递状态。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 有哪些远程任务适合这个桥，何时算渠道启动？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

适合 DSH 主机后台执行任务、用户离开电脑后想从熟悉 IM 提交和查看结果。根包有独立 CLI、宿主和客户端声明，补丁插入插件。宿主等待会话与工作区服务，建立管理接口并并发激活各渠道。一个渠道初始化异常被单独捕获，所有渠道都失败才聚合报错，不应把看到管理页面当作机器人已上线。Telegram 代表路径按会话队列进入 bridge，语音准备取消可留待重启。相对直接用原 Web，增量是个人聊天中的入口，但平台权限、已连接账号及会话落点均需核对。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:42-56](https://github.com/xmanrui/dsh-im/blob/6d49cfe625a383da76ebc03723e60654539f70f8/package.json#L42-L56)

三个入口及补丁打包。

<details>
<summary>查看原文（15行）</summary>

```text
  "bin": {
    "dsh-im": "bin/dsh-im.mjs"
  },
  "main": "./lib/index.js",
  "exports": {
    ".": "./lib/index.js",
    "./client": "./lib/client.js",
    "./package.json": "./package.json",
    "./locale/*.json": "./locale/*.json"
  },
  "files": [
    "assets",
    "bin",
    "cordis.patch.yml",
    "lib",
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:1-3](https://github.com/xmanrui/dsh-im/blob/6d49cfe625a383da76ebc03723e60654539f70f8/cordis.patch.yml#L1-L3)

根插件挂载。

```text
- insert:
    - id: xmanrui-dsh-im
      name: '@xmanrui/dsh-im'
```

**依据 3 · 源码核查**：[plugin-src/host/index.mjs:162-177](https://github.com/xmanrui/dsh-im/blob/6d49cfe625a383da76ebc03723e60654539f70f8/plugin-src/host/index.mjs#L162-L177)

会话、工作区与 web 管理接线。

<details>
<summary>查看原文（16行）</summary>

```text
      const activate = async (readyCtx) => {
        await activateChannels(readyCtx, config, deliveryService);
      };
      if (typeof ctx?.inject === 'function') {
        await ctx.inject(
          ['sessionController', 'workspaceController'],
          activate,
        );
        ctx.inject(['webServer'], (httpCtx) => {
          startDeliveryHttp(httpCtx, deliveryService);
        });
        return;
      }
      await activate(ctx);
      if (ctx?.webServer?.register && typeof ctx?.effect === 'function') {
        startDeliveryHttp(ctx, deliveryService);
```

</details>

**依据 4 · 源码核查**：[plugin-src/host/index.mjs:252-265](https://github.com/xmanrui/dsh-im/blob/6d49cfe625a383da76ebc03723e60654539f70f8/plugin-src/host/index.mjs#L252-L265)

并发渠道启用及失败边界。

<details>
<summary>查看原文（14行）</summary>

```text
    const failures = [];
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

**依据 5 · 源码核查**：[src/channels/telegram/telegram-runtime.mjs:1821-1845](https://github.com/xmanrui/dsh-im/blob/6d49cfe625a383da76ebc03723e60654539f70f8/src/channels/telegram/telegram-runtime.mjs#L1821-L1845)

会话队列、准备和桥接。

<details>
<summary>查看原文（25行）</summary>

```text
    let accepted = false;
    void this.#conversationQueue.run(message.conversationId, async () => {
      try {
        if (signal.aborted) return;
        if (needsPreparation) await this.#transcribeVoice(message, signal);
        if (signal.aborted) return;
        await captureGroupHistory(this.#groupHistory, message, groupHistoryEntry('telegram', update, message), {
          logger: this.#logger,
        });
        accepted = true;
        // The bridge owns turn ordering; awaiting it here would park the
        // conversation behind a turn that waits for the user.
        void this.#bridge.accept(message, { contextSnapshot }).catch((error) => {
          if (signal.aborted) return;
          this.#logger.error?.(
            `[dsh-im:telegram] bot ${this.#config.botId} message handling failed:`,
            extractConnectionEvidence(error).details,
          );
        });
      } finally {
        // A cancelled prepare keeps the record: the next start replays it.
        if (needsPreparation && accepted) {
          await this.#state.removePendingMessage(pendingId).catch(() => {});
        }
      }
```

</details>

#### 缺口

- 未运行机器人或宿主。
  **影响**：挂载可追踪，生产渠道连接和交付延迟未知。
  **进一步探讨**：由授权个人使用一个测试机器人，核对在线状态、对话及返回。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 机器人回复允许名单是否也控制群历史持久化和命令？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、工程质量与复用

#### 完整回答

共享策略先归一候选发送者，缺身份或未匹配 allowlist 时拒绝。普通消息与已识别命令有不同分支，默认不能执行命令时仍可查看开放范围或匹配用户的例外命令名单，不能仅从允许发送普通消息推知全部命令权限。Telegram 路径在数据准备后先调用群历史捕获，再进入共享 bridge；最终无回复时，也要分别核查采集开关与清理，不能用命令失败或回复被禁反推群内容没留存。其他平台有各自上游识别方式，代表源码不足以统一证明。

#### 证据与依据

**依据 1 · 源码核查**：[src/channels/shared/access-policy.mjs:219-263](https://github.com/xmanrui/dsh-im/blob/6d49cfe625a383da76ebc03723e60654539f70f8/src/channels/shared/access-policy.mjs#L219-L263)

核对身份、会话类型和命令例外。

<details>
<summary>查看原文（45行）</summary>

```text
    || typeof isCommand !== 'boolean' || typeof equals !== 'function') {
    return INVALID_CONTEXT;
  }
  const normalizedCommand = normalizeCommandName(command);
  const candidates = (Array.isArray(senderIds) ? senderIds : [senderIds])
    .flatMap((candidate) => {
      try {
        return [normalizeAccessPolicyUserId(candidate)];
      } catch {
        return [];
      }
    });
  if (candidates.length === 0) return SENDER_UNAVAILABLE;

  const scope = normalizedPolicy[conversationType];
  const users = scope.mode === 'open'
    ? scope.open.commandPermissionOverrides
    : scope.allowlist.users;
  let matchedUsers;
  try {
    matchedUsers = users.filter((user) => (
      candidates.some((candidate) => equals(candidate, user.id) === true)
    ));
  } catch {
    return INVALID_CONTEXT;
  }
  if (scope.mode === 'allowlist' && matchedUsers.length === 0) return SENDER_NOT_ALLOWED;
  if (isCommand) {
    const canExecuteCommands = scope.mode === 'open'
      ? (matchedUsers.length > 0
        ? matchedUsers.every((user) => user.canExecuteCommands)
        : scope.open.defaultCanExecuteCommands)
      : matchedUsers.every((user) => user.canExecuteCommands);
    if (!canExecuteCommands) {
      const scopeAllowsCommand = scope.mode === 'open'
        && normalizedCommand !== null
        && (scope.open.commandAllowlist ?? []).includes(normalizedCommand);
      const usersAllowCommand = matchedUsers.length > 0
        && normalizedCommand !== null
        && matchedUsers.every((user) => user.commandAllowlist?.includes(normalizedCommand) === true);
      if (!scopeAllowsCommand && !usersAllowCommand) return COMMAND_NOT_ALLOWED;
    }
  }
  return ALLOWED;
}
```

</details>

**依据 2 · 源码核查**：[src/channels/telegram/telegram-runtime.mjs:1821-1845](https://github.com/xmanrui/dsh-im/blob/6d49cfe625a383da76ebc03723e60654539f70f8/src/channels/telegram/telegram-runtime.mjs#L1821-L1845)

群采集早于桥接。

<details>
<summary>查看原文（25行）</summary>

```text
    let accepted = false;
    void this.#conversationQueue.run(message.conversationId, async () => {
      try {
        if (signal.aborted) return;
        if (needsPreparation) await this.#transcribeVoice(message, signal);
        if (signal.aborted) return;
        await captureGroupHistory(this.#groupHistory, message, groupHistoryEntry('telegram', update, message), {
          logger: this.#logger,
        });
        accepted = true;
        // The bridge owns turn ordering; awaiting it here would park the
        // conversation behind a turn that waits for the user.
        void this.#bridge.accept(message, { contextSnapshot }).catch((error) => {
          if (signal.aborted) return;
          this.#logger.error?.(
            `[dsh-im:telegram] bot ${this.#config.botId} message handling failed:`,
            extractConnectionEvidence(error).details,
          );
        });
      } finally {
        // A cancelled prepare keeps the record: the next start replays it.
        if (needsPreparation && accepted) {
          await this.#state.removePendingMessage(pendingId).catch(() => {});
        }
      }
```

</details>

#### 缺口

- 未核实真实群留存开关、存储范围和停用后清理。
  **影响**：保持个人测试聊天，公开群权限需独立核对。
  **进一步探讨**：用一条允许和拒绝命令的非敏感样本分别查平台可见回复与历史是否写入。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 新版回复内容开关怎样改变飞书可见答复，能否据此控制内部记录？

**研究主题**：功能与机制、贡献与相对优势、缺陷与关键质疑、效果与总成本

#### 完整回答

共享配置分 narration、tools、thinking 三个开关，读取坏值回默认，设置写入则对三字段严格校验。最终回答和过程内容是不同类型，内容接口允许检查相应开关，飞书路径读取该覆盖并在三者均关闭时判定 answerOnly。相对总是同步过程，这允许把用户需要的交付限制到更少的信息；操作上仍要核查首次设置、改模型、回退和真实回复。该配置针对送到聊天的输出内容，不能代替上游从源事件持久化或 Agent 工作目录的留存设置，也未实测所有渠道的遵从。

#### 证据与依据

**依据 1 · 源码核查**：[src/channels/shared/reply-content.mjs:33-77](https://github.com/xmanrui/dsh-im/blob/6d49cfe625a383da76ebc03723e60654539f70f8/src/channels/shared/reply-content.mjs#L33-L77)

缺值修复与各进度类型显示规则。

<details>
<summary>查看原文（45行）</summary>

```text
function booleanOr(value, fallback) {
  return typeof value === 'boolean' ? value : fallback;
}

/**
 * A complete, frozen switch set. A missing or damaged key falls back to its
 * default, so one bad field can never silence a bot.
 */
export function normalizeReplyContent(value) {
  const source = value && typeof value === 'object' && !Array.isArray(value) ? value : {};
  return Object.freeze({
    narration: booleanOr(source.narration, DEFAULT_REPLY_CONTENT.narration),
    tools: booleanOr(source.tools, DEFAULT_REPLY_CONTENT.tools),
    thinking: booleanOr(source.thinking, DEFAULT_REPLY_CONTENT.thinking),
  });
}

/** Whether this switch set is the all-on default (and so need not be stored). */
export function isDefaultReplyContent(value) {
  const content = normalizeReplyContent(value);
  return REPLY_CONTENT_KEYS.every((key) => content[key] === DEFAULT_REPLY_CONTENT[key]);
}

/** True when at least one part of the turn is filtered out. */
export function filtersProcessContent(value) {
  const content = normalizeReplyContent(value);
  return REPLY_CONTENT_KEYS.some((key) => content[key] === false);
}

/**
 * The answer a bot should deliver for this switch set.
 *
 * narration=false asks for the answer alone, so the text of every completed
 * step before the last tool call is process prose rather than the answer.
 */
export function replyContentFinalAnswerOnly(value) {
  return normalizeReplyContent(value).narration === false;
}

/** Whether a progress update of this kind may be delivered. */
export function allowsReplyContent(value, kind) {
  const content = normalizeReplyContent(value);
  if (kind === 'narration' || kind === 'tools' || kind === 'thinking') return content[kind];
  return true;
}
```

</details>

**依据 2 · 源码核查**：[src/channels/shared/reply-content.mjs:79-101](https://github.com/xmanrui/dsh-im/blob/6d49cfe625a383da76ebc03723e60654539f70f8/src/channels/shared/reply-content.mjs#L79-L101)

设置端严格拒绝形状错误。

<details>
<summary>查看原文（23行）</summary>

```text
/**
 * Strict shape for the settings endpoint: every switch must be present and
 * boolean. Validation is separate from normalization so a malformed request is
 * rejected instead of silently rewritten.
 */
export function isReplyContent(value) {
  return value !== null && typeof value === 'object' && !Array.isArray(value)
    && Object.keys(value).length === REPLY_CONTENT_KEYS.length
    && REPLY_CONTENT_KEYS.every((key) => typeof value[key] === 'boolean');
}

/** A strict set, or a thrown error naming the field that is wrong. */
export function validateReplyContent(value) {
  if (!isReplyContent(value)) {
    const error = new Error('replyContent must carry boolean narration, tools and thinking switches.');
    error.code = 'reply-content-invalid';
    throw error;
  }
  return Object.freeze({
    narration: value.narration,
    tools: value.tools,
    thinking: value.thinking,
  });
```

</details>

**依据 3 · 源码核查**：[src/channels/feishu/bridge.mjs:5883-5898](https://github.com/xmanrui/dsh-im/blob/6d49cfe625a383da76ebc03723e60654539f70f8/src/channels/feishu/bridge.mjs#L5883-L5898)

飞书使用动态设置判断 answerOnly。

<details>
<summary>查看原文（16行）</summary>

```text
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
```

</details>

#### 缺口

- 未观测各真实渠道内的编辑、流状态及输出截断。
  **影响**：用户不能据开关宣称敏感内容不会留存或出现在其他路径。
  **进一步探讨**：比较同一获准任务的机器人可见文本、宿主记录与版本。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样试用主动投递并识别未知结果，何时退回原 Web？

**研究主题**：采用判断、新假设与验证、效果与总成本、工程质量与复用

#### 完整回答

先用个人测试聊天交替切换源会话和目标，不发送真实业务消息。checked 路径读当前目标，重算路由摘要并核对账户指纹，只有满足回执能力等条件才走带回执的请求。返回回执目标不等或缺必要字段时，代码把结果判为未知，此时平台可能已接受，不能因未成功显示便再发。对照原 Web 记录任务成功率、人工核对时间、网络和机器人资源；首用还包括授权及配置，均未测量。假设是把目标、账号和平台回执绑定到可回查操作 ID 后，切换、重启或丢回执能减少重复发送。若仍产生错目标或不明结果被误报成功，退出到原 Web。

#### 证据与依据

**依据 1 · 源码核查**：[plugin-src/host/delivery-service.mjs:695-736](https://github.com/xmanrui/dsh-im/blob/6d49cfe625a383da76ebc03723e60654539f70f8/plugin-src/host/delivery-service.mjs#L695-L736)

逐次比较目标、账户、回执条件与未知结果。

<details>
<summary>查看原文（42行）</summary>

```text
  async sendChecked(botId, targetId, text, { expectedFingerprint, expectedTargetDigest, signal, format = 'plain', receipt = false } = {}) {
    const id = botIdOf(botId);
    const key = targetIdOf(targetId);
    if (typeof text !== 'string' || !text.trim() || !['plain', 'markdown'].includes(format) || typeof receipt !== 'boolean'
      || !/^[a-f0-9]{64}$/.test(expectedFingerprint ?? '') || !/^[a-f0-9]{64}$/.test(expectedTargetDigest ?? '')) {
      throw deliveryError('bad-request');
    }
    cancellation(signal);
    const registration = await this.#checkedRegistrationFor(id);
    const { adapter } = registration;
    if (typeof adapter.describeAccount !== 'function') throw deliveryError('capability-unavailable');
    this.#assertRegistered(registration);
    try {
      const candidates = await adapter.listTargets(id);
      const saved = candidates.find((target) => target?.targetId === key);
      if (!saved) throw deliveryError('unknown-target');
      const target = normalizeDeliveryTarget(adapter.channel, {
        targetId: saved.targetId, kind: saved.kind, route: structuredClone(saved.route),
      });
      const digest = createHash('sha256').update(JSON.stringify({ kind: target.kind,
        route: Object.fromEntries(Object.entries(target.route).sort(([a], [b]) => a < b ? -1 : a > b ? 1 : 0)) })).digest('hex');
      if (digest !== expectedTargetDigest) throw deliveryError('target-changed');
      const account = await adapter.describeAccount(id);
      if (account?.version !== 1 || !account.capabilities?.includes('proactive-text-checked')) {
        throw deliveryError('capability-unavailable');
      }
      if (account.account?.fingerprint !== expectedFingerprint) throw deliveryError('account-changed');
      if (receipt && (!account.capabilities?.includes('proactive-receipt-checked') || target.kind !== 'group'))
        throw deliveryError('capability-unavailable');
      const beforeSend = () => {
        cancellation(signal);
        this.#assertRegistered(registration);
      };
      beforeSend();
      const result = await adapter.sendText(id, target, text, { signal, expectedFingerprint, beforeSend,
        ...(receipt ? { receipt: true } : {}),
        ...(format === 'markdown' ? { format } : {}) });
      if (!receipt) return { sent: true };
      if (result?.sent !== true || result.receipt?.version !== 1
        || typeof result.receipt.messageId !== 'string' || !result.receipt.messageId || result.receipt.messageId.length > 512
        || result.receipt.conversationId !== target.route.chatId)
        throw deliveryError('send-result-unknown');
```

</details>

**依据 2 · 源码核查**：[plugin-src/host/index.mjs:235-250](https://github.com/xmanrui/dsh-im/blob/6d49cfe625a383da76ebc03723e60654539f70f8/plugin-src/host/index.mjs#L235-L250)

投递系统独立管理。

<details>
<summary>查看原文（16行）</summary>

```text
      try {
        startInboundTtl(ctx, { config });
        startDeliverySync(ctx, { config });
      } catch (error) {
        logger.error?.('[dsh-im] failed to activate inbound TTL settings; continuing with channels', error);
      }
      try {
        startDelivery(ctx, deliveryService, { authority: config.rpcAuthority });
      } catch (error) {
        logger.error?.('[dsh-im] failed to activate delivery management; continuing with channels', error);
      }
      try {
        installChannelListRpc(ctx, config.rpcAuthority, { dshHome: config.dshHome });
      } catch (error) {
        logger.error?.('[dsh-im] failed to activate channel list; continuing with channels', error);
      }
```

</details>

**依据 3 · 源码核查**：[src/channels/telegram/telegram-runtime.mjs:1849-1871](https://github.com/xmanrui/dsh-im/blob/6d49cfe625a383da76ebc03723e60654539f70f8/src/channels/telegram/telegram-runtime.mjs#L1849-L1871)

代表渠道可在恢复后重建准备时消息。

<details>
<summary>查看原文（23行）</summary>

```text
  /**
   * Replay voice messages whose preparation was interrupted by a restart.
   *
   * The raw update travels with the pending record, so the message is rebuilt
   * exactly as the poller first saw it.
   */
  async #replayPendingVoice(signal) {
    let entries = [];
    try {
      entries = typeof this.#state.pendingMessages === 'function' ? this.#state.pendingMessages() : [];
    } catch {
      return;
    }
    for (const entry of entries) {
      const replayed = entry?.target?.voiceReplay;
      if (!replayed || !replayed.update) continue;
      if (signal.aborted) return;
      const message = normalizeTelegramUpdate(replayed.update, {
        botId: this.#config.platformId,
        username: this.#config.username,
        // Same rules the poller applied: a replayed group update must keep the
        // addressing decision that queued it.
        groupTriggers: this.#groupTriggers,
```

</details>

#### 缺口

- 未实际发送或获取外部回执，无法衡量私聊延迟与消息交付正确率。
  **影响**：目前适合先观察私聊和只读管理状态。
  **进一步探讨**：用两个隔离聊天及明确可见的测试消息核完整交付，结果未知先查渠道。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
