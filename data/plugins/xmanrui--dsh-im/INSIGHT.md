# DSH IM

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)

源码版本：[608e46c](https://github.com/xmanrui/dsh-im/tree/608e46cfd8706754b518f9452ab912c60b88abae)

<!-- BEGIN META -->
[![GitHub ★ 4,118](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=4%2C118&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/xmanrui/dsh-im) [![npm 30d 98,359](https://img.shields.io/static/v1?label=npm+30d&message=98%2C359&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@xmanrui/dsh-im) [![最新发布 2026-12-15](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-15&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@xmanrui/dsh-im)
<!-- END META -->

> **功能**：把飞书等消息渠道接入 DSH，管理目标、投递和同步。

> **亮点**：统一管理机器人和目标，并在交互时按生产策略检查操作人。[Q01](#research-q01)

> **主要限制**：卡片派发后超时仍可能已送达，附件清理也可能独立停用。[Q02](#research-q02)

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
  - [Q01 · 生产入口如何区分机器人和目标？](#detail-section-11)
  - [Q02 · 消息和附件状态各有何边界？](#detail-section-12)
  - [Q03 · 怎样决定重发和退出？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在飞书里跟进任务并核实收件。[Q01](#research-q01)

手动复制答复后需自行记录收件位置。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 消息接入 | 飞书交互 | 需核对权限 |
| 投递 | 返回卡片编号 | 超时待核实 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH | 必需 | 运行服务 | 无法挂载 |
| 飞书机器人 | 此场景必需 | 收发 | 无法对账 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 配置 | 管理员核实策略 | 限定测试对话 |
| 发送 | 检查平台 | 核对编号 |
| 退出 | 解除测试绑定 | 确认附件保留 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 平台资源 | 设置权限 | 资费未知 |
| 持续使用 | 附件存储 | 对账 | 随流量变化 |
| 失败恢复 | 日志存储 | 查收件 | 时间未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 投递 | 区分回执 | 重复率 |
| 保留 | 读取后启动 | 剩余容量 |

> **思考**：卡片派发后超时仍可能已送达，附件清理也可能独立停用。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：统一管理机器人和目标，并在交互时按生产策略检查操作人。[Q01](#research-q01)

保留服务与消息渠道分开启动。

<a id="detail-section-5"></a>

### 1.4 主要限制

卡片派发后超时仍可能已送达，附件清理也可能独立停用。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

先验证一条完整往返。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持上述流程，实际效果和投入尚待验证。

- 已检查：作者 README、包清单、源码路径 plugin-src/host/index.mjs、plugin-src/host/channels/feishu/production.mjs、src/channels/feishu/bridge.mjs、plugin-src/host/delivery-service.mjs、plugin-src/host/inbound-ttl-runtime.mjs 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅对当前版本作静态分析。
- 下一步：按唯一收件编号对照派发记录。

**分析版本**

- **仓库**：[xmanrui/dsh-im](https://github.com/xmanrui/dsh-im)
- **版本号**：5.14.1（[固定提交 608e46c](https://github.com/xmanrui/dsh-im/tree/608e46cfd8706754b518f9452ab912c60b88abae)）
- **版本日期**：2026-12-15（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

把目标与平台编号一起交班或能减少重复投递。[Q03](#research-q03)

按唯一收件编号对照派发记录。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 425 | 109496 | 95088 | 8437 | — |
| .md | source | 115 | 25500 | — | — | 508643 |
| .js | source | 94 | 54248 | 51511 | 1404 | — |
| .mjs | test | 345 | 147805 | 135955 | 2701 | — |
| .js | test | 4 | 671 | 640 | 10 | — |
| .mjs | example | 3 | 322 | 290 | 12 | — |
| .js | example | 2 | 78 | 73 | 5 | — |
| .md | example | 1 | 34 | — | — | 223 |

</details>

**活跃度**

[![Issue 未关闭 131](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=131&color=737b86&logo=github)](https://github.com/xmanrui/dsh-im/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 70](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=70&color=737b86&logo=github)](https://github.com/xmanrui/dsh-im/issues?q=is%3Aissue+created%3A2026-11-17T12%3A21%3A53.800Z..2026-12-17T12%3A21%3A53.800Z) [![近30天关闭 54](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=54&color=737b86&logo=github)](https://github.com/xmanrui/dsh-im/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T12%3A21%3A53.800Z..2026-12-17T12%3A21%3A53.800Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：飞书接入后如何区分未送达与回执不明？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 生产入口如何区分机器人和目标？

**研究主题**：场景与需求、贡献与相对优势、功能与机制、依赖、兼容与流程

#### 完整回答

需要从飞书跟进 DSH 任务时，可由宿主统一提供机器人及目标列表，再把投递服务交给渠道。生产控制器按工作区和机器人接入访问策略，桥接处理交互时还会核对操作人。操作者需分别核实入站权限、会话绑定和发出目标，不能用一次机器人在线代替三项检查。

#### 证据与依据

**依据 1 · 源码核查**：[plugin-src/host/index.mjs:170-176](https://github.com/xmanrui/dsh-im/blob/608e46cfd8706754b518f9452ab912c60b88abae/plugin-src/host/index.mjs#L170-L176)

目标管理。

```text
          listTargets: async (botId) => (await deliveryService.listTargets(botId)).targets,
          createTarget: (botId, target) => deliveryService.createTarget(botId, target),
          listBots: () => deliveryService.listBots(),
        }));
      }
      const activate = async (readyCtx) => {
        await activateChannels(readyCtx, config, deliveryService);
```

**依据 2 · 源码核查**：[plugin-src/host/index.mjs:252-267](https://github.com/xmanrui/dsh-im/blob/608e46cfd8706754b518f9452ab912c60b88abae/plugin-src/host/index.mjs#L252-L267)

渠道启动。

<details>
<summary>查看原文（16行）</summary>

```text
        startDelivery(ctx, deliveryService, { authority: config.rpcAuthority });
      } catch (error) {
        logger.error?.('[dsh-im] failed to activate delivery management; continuing with channels', error);
      }
      try {
        installChannelListRpc(ctx, config.rpcAuthority, { dshHome: config.dshHome });
      } catch (error) {
        logger.error?.('[dsh-im] failed to activate channel list; continuing with channels', error);
      }
    }
    const failures = [];
    // Each channel mounts its management RPC before awaiting initialization.
    // Start them together so a slow channel cannot leave later routes absent.
    await Promise.all(channels.map(async ([channel, start]) => {
      try {
        await start(ctx, channelConfig(config, channel, deliveryService));
```

</details>

**依据 3 · 源码核查**：[plugin-src/host/channels/feishu/production.mjs:288-298](https://github.com/xmanrui/dsh-im/blob/608e46cfd8706754b518f9452ab912c60b88abae/plugin-src/host/channels/feishu/production.mjs#L288-L298)

生产策略来源。

<details>
<summary>查看原文（11行）</summary>

```text
        harness: workspaceScope.harness,
        state: workspaceScope.state,
        groupHistory: internals.groupHistory ?? getGroupHistoryStore(ctx, config),
        contextEnhancement: { botId: id, getSettings: () => workspaces.contextEnhancementFor(id) },
        accessPolicy: accessPolicyProvider(workspaces, id, {
          channel: 'feishu', config: botConfig,
        }),
        replyTimeoutMs: config.replyTimeoutMs ?? 600_000,
        slashCommands: config.slashCommands !== false,
        slashPanel: botConfig.slashPanel,
        ...(wsAgent ? { wsAgent } : {}),
```

</details>

**依据 4 · 源码核查**：[src/channels/feishu/bridge.mjs:6940-6950](https://github.com/xmanrui/dsh-im/blob/608e46cfd8706754b518f9452ab912c60b88abae/src/channels/feishu/bridge.mjs#L6940-L6950)

操作人核对。

<details>
<summary>查看原文（11行）</summary>

```text
        if (finished || signal?.aborted || this.#signal?.aborted
          || (!this.#accessPolicy && !this.#allowedSenderOpenIds.has('*')
            && !this.#allowedSenderOpenIds.has(context.actor))
          || !context.actor || !evaluateInboundAccess(this.#accessPolicy, {
            conversationType: 'direct', senderIds: [context.actor], text: 'yes',
          }).allowed) throw new Error('Question recipient is no longer available');
      } catch (cause) {
        await withdraw();
        throw Object.assign(new Error('Question is no longer answerable', { cause }), { code: 'interaction-not-pending' });
      }
    };
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 消息和附件状态各有何边界？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

卡片投递再次解析目标，目标变更可中止。派发后还要检查消息编号才生成回执，派发后的超时可能归为结果未知，直接重发有重复风险。入站附件又有单独的保留设置，读取失败时清理不启动，渠道仍可能继续工作。两种状态应分别处理。

#### 证据与依据

**依据 1 · 源码核查**：[plugin-src/host/delivery-service.mjs:942-959](https://github.com/xmanrui/dsh-im/blob/608e46cfd8706754b518f9452ab912c60b88abae/plugin-src/host/delivery-service.mjs#L942-L959)

目标检查、回执和未知结果。

<details>
<summary>查看原文（18行）</summary>

```text
        resolveTarget: (fingerprint) => {
          const current = this.#cardTarget(registration, id, alias, fingerprint, signal);
          if (current.targetKey !== targetKey) throw deliveryError('target-changed');
          if (secret && (!secret.current() || current.target.kind !== 'user'
            || current.target.route.openId !== secret.actor)) throw deliveryError('target-changed');
          return current.target;
        },
        onDispatch: () => { dispatched = true; },
      });
      if (!dispatched || typeof resultId !== 'string' || !CARD_MESSAGE_ID.test(resultId)
        || (messageId !== undefined && messageId !== resultId)) throw deliveryError('send-result-unknown');
      return { sent: true, receipt: { version: 1, targetKey, messageId: resultId, proof: this.#cardProof(targetKey, resultId) } };
    } catch (error) {
      // A rejection, abort, or timeout following an SDK call must never be
      // classified as safe for a second create. Keep SDK errors and secrets private.
      const code = dispatched && error?.code !== 'target-rejected' ? 'send-result-unknown'
        : options?.signal?.aborted || error?.name === 'AbortError' ? 'cancelled' : publicOperationError(error).code;
      throw Object.assign(deliveryError(code), { dispatched });
```

</details>

**依据 2 · 源码核查**：[plugin-src/host/channels/feishu/production.mjs:210-222](https://github.com/xmanrui/dsh-im/blob/608e46cfd8706754b518f9452ab912c60b88abae/plugin-src/host/channels/feishu/production.mjs#L210-L222)

接入保留服务。

<details>
<summary>查看原文（13行）</summary>

```text
  const inboundTtl = internals.inboundTtl ?? getInboundTtlRuntime(ctx, config);
  const inboundTtlService = inboundTtl?.service ?? inboundTtl;
  registerInboundTtlWorkspaces(ctx, inboundTtlService, {
    workspaces,
    configStore: observedConfigStore,
    defaultWorkspace,
    botIdFrom: (bot) => bot?.id,
  });
  const { controlExecutor, sessionMaintenanceExecutor, fileIngressExecutor } = createHarnessSessionExecutors(ctx, {
    controlExecutor: internals.controlExecutor,
    sessionMaintenanceExecutor: internals.sessionMaintenanceExecutor,
    fileIngressExecutor: internals.fileIngressExecutor,
    inboundTtlService,
```

</details>

**依据 3 · 源码核查**：[plugin-src/host/inbound-ttl-runtime.mjs:35-49](https://github.com/xmanrui/dsh-im/blob/608e46cfd8706754b518f9452ab912c60b88abae/plugin-src/host/inbound-ttl-runtime.mjs#L35-L49)

先读配置，注销时停止。

<details>
<summary>查看原文（15行）</summary>

```text
  runtimes.set(settingsPath, entry);
  // Load persisted settings before the first sweep so a keep-forever TTL can
  // never be overtaken by the in-memory default. An unreadable store keeps
  // sweeping disabled rather than deleting files of unknown intent.
  void store.load().then(
    () => service.start(),
    (error) => logger.error?.('[dsh-im] unable to load inbound attachment settings; sweeping stays disabled', error),
  );
  if (typeof ctx?.effect === 'function') {
    ctx.effect(() => () => {
      if (runtimes.get(settingsPath) !== entry) return;
      runtimes.delete(settingsPath);
      service.stop();
    }, 'dsh-im: stop inbound attachment TTL sweeper');
  }
```

</details>

**依据 4 · 源码核查**：[plugin-src/host/index.mjs:246-251](https://github.com/xmanrui/dsh-im/blob/608e46cfd8706754b518f9452ab912c60b88abae/plugin-src/host/index.mjs#L246-L251)

失败继续。

```text
        startInboundTtl(ctx, { config });
        startDeliverySync(ctx, { config });
      } catch (error) {
        logger.error?.('[dsh-im] failed to activate inbound TTL settings; continuing with channels', error);
      }
      try {
```

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样决定重发和退出？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

用专用测试对话核对绑定和一次卡片编号；结果不明时先向收件端核实。单列附件留存检查，退出时取消测试绑定并按约定处理留存。比较只记发送状态和同时记工作区、目标与收件编号的班次，核算重复发送和人工对账分钟数。若记录成本超过节省，限异常时使用。

#### 证据与依据

**依据 1 · 源码核查**：[plugin-src/host/delivery-service.mjs:949-959](https://github.com/xmanrui/dsh-im/blob/608e46cfd8706754b518f9452ab912c60b88abae/plugin-src/host/delivery-service.mjs#L949-L959)

编号与派发结果。

<details>
<summary>查看原文（11行）</summary>

```text
        onDispatch: () => { dispatched = true; },
      });
      if (!dispatched || typeof resultId !== 'string' || !CARD_MESSAGE_ID.test(resultId)
        || (messageId !== undefined && messageId !== resultId)) throw deliveryError('send-result-unknown');
      return { sent: true, receipt: { version: 1, targetKey, messageId: resultId, proof: this.#cardProof(targetKey, resultId) } };
    } catch (error) {
      // A rejection, abort, or timeout following an SDK call must never be
      // classified as safe for a second create. Keep SDK errors and secrets private.
      const code = dispatched && error?.code !== 'target-rejected' ? 'send-result-unknown'
        : options?.signal?.aborted || error?.name === 'AbortError' ? 'cancelled' : publicOperationError(error).code;
      throw Object.assign(deliveryError(code), { dispatched });
```

</details>

**依据 2 · 源码核查**：[plugin-src/host/inbound-ttl-runtime.mjs:36-42](https://github.com/xmanrui/dsh-im/blob/608e46cfd8706754b518f9452ab912c60b88abae/plugin-src/host/inbound-ttl-runtime.mjs#L36-L42)

清理条件。

```text
  // Load persisted settings before the first sweep so a keep-forever TTL can
  // never be overtaken by the in-memory default. An unreadable store keeps
  // sweeping disabled rather than deleting files of unknown intent.
  void store.load().then(
    () => service.start(),
    (error) => logger.error?.('[dsh-im] unable to load inbound attachment settings; sweeping stays disabled', error),
  );
```

#### 缺口

- 未做平台对账。
  **影响**：实际重复率未知。
  **进一步探讨**：按唯一收件编号对照派发记录。

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)
