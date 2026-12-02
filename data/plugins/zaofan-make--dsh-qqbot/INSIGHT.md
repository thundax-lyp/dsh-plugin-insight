# DSH QQBot

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[6dd26ed](https://github.com/zaofan-make/dsh-qqbot/tree/6dd26ed9d7130d4dada36e9976a80caabeb7968f)

<!-- BEGIN META -->
[![GitHub ★ 289](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=289&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zaofan-make/dsh-qqbot) [![npm 30d 31,049](https://img.shields.io/static/v1?label=npm+30d&message=31%2C049&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@zaofan/dsh-qqbot) [![最新发布 2026-12-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@zaofan/dsh-qqbot)
<!-- END META -->

> **功能**：将 QQ 机器人消息和交付物接入 DeepSeek Harness 会话，支持模型与会话控制。

> **亮点**：渠道接线减少在宿主与 QQ 间搬运，新增活动回合注入及写前档位清洗，见 [Q01](#research-q01)、[Q02](#research-q02)。

> **主要限制**：投递登记、真实送达、路径边界与控制授权都是分立判据，不能从普通消息成功推断，见 [Q03](#research-q03)、[Q04](#research-q04)。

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
  - [Q01 · QQ 消息什么时候在既有 DSH 会话开始一轮？](#detail-section-11)
  - [Q02 · 模型和思考强度变化如何确认实际生效？](#detail-section-12)
  - [Q03 · 助手交付文件为何不能只看到文本就算已送达？](#detail-section-13)
  - [Q04 · 群准入、控制与审批为何需要单独核验？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：平时在 QQ 协作又希望使用一个既有 DSH 工作流的人，从单用户私聊发起只读小任务。

人工在两个界面之间复制指令、状态及附件，能够手工校验目标。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | QQ 对话桥 | 在指定聊天继续宿主任务 | 实际回复取决于准入和会话 | 
 | 模型管理 | 切换受支持目标和档位 | 回执和下次调用分开核对 | 
 | 交付通知 | 异步返回文件尝试和故障提示 | 平台送达需独立检查 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | DSH Agent 与 QQ 网关 | 是 | 实际运行及持久会话 | 不能建立连接或路由 | 
 | 已授权机器人账号 | 是 | 接收发送与权限校验 | 不应投入真实对话 | 
 | 平台附件和审批权限 | 按功能 | 外部交付 | 独立核对，试用宜关闭 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 准备 | 测试账号、独立 profile 和显式准入 | 仅指定个人可访问 | 
 | 文本任务 | 发送不含敏感内容的只读题 | 宿主回查原会话和模型 | 
 | 停止 | 关闭账号并查实际输出 | 权限或出站不符时改用宿主 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | 宿主和测试渠道连接 | 配置账号、权限和模型 | 费用及时间未知 | 
 | 持续 | 模型、网络和本地记录 | 核对版本、身份与收件目标 | 频率未知 | 
 | 失败 | 可能留下外部回执 | 检查原会话和已送达结果 | 无端到端对照 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 跨端续接 | 源码有会话路由 | 实际任务时长 | 
 | 模型切换 | 档位清洗及记录 | 下一次请求是否采用 | 
 | 附件 | 按批尝试并留失败提示 | 真正送达及范围 |

> **思考**：投递登记、真实送达、路径边界与控制授权都是分立判据，不能从普通消息成功推断，见 [Q03](#research-q03)、[Q04](#research-q04)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：渠道接线减少在宿主与 QQ 间搬运，新增活动回合注入及写前档位清洗，见 [Q01](#research-q01)、[Q02](#research-q02)。

将回合归属、权限层、模型能力和实际投递留作独立观测。文件去重前置会让失败依赖人工回查。

<a id="detail-section-5"></a>

### 1.4 主要限制

投递登记、真实送达、路径边界与控制授权都是分立判据，不能从普通消息成功推断，见 [Q03](#research-q03)、[Q04](#research-q04)。

<a id="detail-section-6"></a>

### 1.5 使用建议

用独立 profile 和单用户私聊试一条只读纯文本任务，核对 Web 会话及模型。权限或回执不符时停收并在宿主完成，见 [Q04](#research-q04)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持宿主和 QQ 接入、模型写前校验以及异步交付。真实租户和宿主边界未验收。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、entry.js、src/features/ext-inbound.ts、src/features/model-switcher.ts、src/features/qq-approval.ts、src/gateway/middleware-setup.ts、src/index.ts、src/session/session-manager.ts、src/transport/deliverables.ts、src/transport/inbound.ts、src/transport/outbound.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：复核固定根模块、消息、模型、文件和权限代表链路；未启动 QQ、宿主或扩展。
- 下一步：使用批准的低权私聊和非敏感文字，核对回合、实际模型及停止结果。

**分析版本**

- **仓库**：[zaofan-make/dsh-qqbot](https://github.com/zaofan-make/dsh-qqbot)
- **版本号**：1.13.45（[固定提交 6dd26ed](https://github.com/zaofan-make/dsh-qqbot/tree/6dd26ed9d7130d4dada36e9976a80caabeb7968f)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

同步记录权限、模型实际请求和各附件的实际回执，对照跨端重复及失败，见 [Q04](#research-q04)。

使用批准的低权私聊和非敏感文字，核对回合、实际模型及停止结果。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 15 | 16610 | — | — | 225566 |
| .js | source | 4 | 16370 | 13088 | 3265 | — |
| .mjs | example | 29 | 8884 | 5878 | 2590 | — |
| .md | example | 6 | 804 | — | — | 9771 |
| .js | example | 2 | 349 | 292 | 42 | — |
| .mjs | source | 8 | 765 | 604 | 102 | — |
| .ts | source | 152 | 50806 | 32992 | 15836 | — |
| .ts | test | 62 | 9389 | 7375 | 1195 | — |

</details>

**活跃度**

[![Issue 未关闭 8](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=8&color=737b86&logo=github)](https://github.com/zaofan-make/dsh-qqbot/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 25](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=25&color=737b86&logo=github)](https://github.com/zaofan-make/dsh-qqbot/issues?q=is%3Aissue+created%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z) [![近30天关闭 19](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=19&color=737b86&logo=github)](https://github.com/zaofan-make/dsh-qqbot/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：怎样从可信 QQ 私聊继续宿主任务并核对实际会话、模型和交付状态？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · QQ 消息什么时候在既有 DSH 会话开始一轮？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

已有 DSH 工作和 QQ 机器人权限的人可在专用私聊发送一条文本，宿主按配置启动渠道和会话。常态入站先过渠道规则，再交宿主 followup；新版本在当前回合仍活跃且宿主有 inject 时可放入当前回合，使用实际即时状态以减少回合结束时丢进旧队列，也仍有历史追加而不触发模型的路径。新版 pre-wake 扩展可在唤醒前处理并有时限，失败跳过后仍开始这轮，不能作为主链已处理完的依据。相比复制文本，收益是少重复搬运，但实际平台和会话必须分别检查。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:405-418](https://github.com/zaofan-make/dsh-qqbot/blob/6dd26ed9d7130d4dada36e9976a80caabeb7968f/src/index.ts#L405-L418)

仅可用凭据存在时引导网关。

<details>
<summary>查看原文（14行）</summary>

```text
  const tryStartGateway = async (): Promise<void> => {
    if (gatewayStarted) return;
    const cur = resolvedConfig as unknown as Record<string, unknown>;
    const id = String(cur.appId ?? '');
    const sec = String(cur.appSecret ?? '');
    if (!id || !sec) return;
    gatewayStarted = true;
    try {
      logger.info(`实例 ${ns}: 检测到凭据已就绪，开始启动网关…`);
      await bootstrapGateway(ctx, agents, resolvedConfig, logger, {
        // 拿到"拆卸本次网关"的函数 —— 保存了连接相关设置后要靠它先拆后建（否则永不重连）
        onDisposer: (d) => { gatewayDispose = d; },
      });
      logger.info(`实例 ${ns}: 网关已启动（凭据热更新生效，无需重启）`);
```

</details>

**依据 2 · 源码核查**：[src/transport/inbound.ts:1186-1201](https://github.com/zaofan-make/dsh-qqbot/blob/6dd26ed9d7130d4dada36e9976a80caabeb7968f/src/transport/inbound.ts#L1186-L1201)

历史追加及不支持时的回退。

<details>
<summary>查看原文（16行）</summary>

```text
        }
        return;
      } catch (err) {
        logger.warn(`[nothink] append 失败, 退回正常 followup: ${err instanceof Error ? err.message : String(err)}`);
      }
    } else {
      logger.warn(`[nothink] 会话无 append 能力, 退回正常 followup: key=${scope}:${peerId}`);
    }
    // 无 append 能力 → 兜底照常 followup(保证消息不丢, 但会唤醒; 罕见路径)
    record.lastInboundAt = Date.now();
    // ★ issue #90：先记下进来时回合是否已在跑 —— 必须在下面置 true 之前，置完就判断不出来了
    const wasTurnActiveNothink = record.turnActive === true;
    record.turnActive = true;
    // ★ issue #90：回合进行中 → inject 插进当前回合，不 followup。
    //   理由：followup 进 next-turn 队列，而宿主 `claim()` 对 next-turn **每次只取 1 条**
    //   （next-step 才是全取）⇒ 同回合堆多条会被静默挤掉。inject 走的正是 next-step。
```

</details>

**依据 3 · 源码核查**：[src/transport/inbound.ts:1256-1286](https://github.com/zaofan-make/dsh-qqbot/blob/6dd26ed9d7130d4dada36e9976a80caabeb7968f/src/transport/inbound.ts#L1256-L1286)

当前回合与新回合实际分流。

<details>
<summary>查看原文（31行）</summary>

```text
  // ★ issue #90：回合进行中 → inject 插进当前回合，不 followup。
  //   followup 进 next-turn（每次只 claim 1 条），inject 进 next-step（一次全 claim）。
  //   位置在图片聚合**之后**：插话也要带上本批攒的图，否则这条会丢图。
  //   跳过 captureSegment：那条说的是「唤醒 = 这一段结束」，插话没唤醒，不该把分段定格清空。
  //   ⚠️ 判断要用「聚合之后」的实时状态，不能只看进来时存的 wasTurnActive ——
  //      buildAggregateBlocks 是 await，期间完全可能收到 turn/end 把 record.turnActive 置回 false；
  //      若那时仍走 inject，消息会躺在 next-step 里等下一次外部唤醒（等于漏回）。
  if (wasTurnActive && record.turnActive === true && typeof record.agent.inject === 'function') {
    record.agent.inject(message);
    logger.debug(`→ inject sent(回合中): key=${scope}:${peerId}`);
    // 插话分支提前 return，别漏掉群历史缓存清理：否则这批内容下次还会被当 [历史] 再打包一遍。
    if (scope === 'group') {
      clearGroupHistory(config.appId, msg.groupOpenid ?? msg.senderId);
    }
    return;
  }

  // 唤醒 = 这一段结束：先定格快照（含本条）再清空（主人定：唤醒即清空）
  let segMain: ReturnType<typeof captureSegment> | undefined;
  try {
    segMain = captureSegment(segKey, {
      wokeById: String(msg.messageId ?? ''),
      wokeSenderId: String(msg.senderId ?? ''),
      ownerOpenid: segOwnerOpenid,
    });
  } catch { /* ignore */ }
  // ★ 2026-11-30：唤醒前那一刻（onWake / phase='wakeStart'）—— 必须早于 followup
  if (segMain) {
    await callWakeHooks({ manager, config, logger, seg: segMain, scope, peerId, msg, isOwner: !!segOwnerOpenid, path: 'followup', origin: wakeOriginOf(msg, mwState as Record<string, unknown>) });
  }
  record.agent.followup(message);
```

</details>

**依据 4 · 源码核查**：[src/features/ext-inbound.ts:828-865](https://github.com/zaofan-make/dsh-qqbot/blob/6dd26ed9d7130d4dada36e9976a80caabeb7968f/src/features/ext-inbound.ts#L828-L865)

唤醒前扩展的时限和跳过。

<details>
<summary>查看原文（38行）</summary>

```text
  const hooks = exts.filter((e) => typeof e.onWake === 'function');
  if (hooks.length === 0) return out;
  const budget = Math.max(0, Number(opts?.timeoutMs ?? DEFAULT_WAKE_TIMEOUT_MS));
  const start = Date.now();
  for (const ext of hooks) {
    const left = budget - (Date.now() - start);
    if (left <= 0) {
      out.timedOut = true;
      // ★ 跳过数要减掉**已失败**的（ran 只数成功的；不减的话日志会把失败的那几个也算成"被跳过"）
      const skipped = hooks.length - out.ran - out.failed.length;
      logger.warn?.(`[ext-inbound] onWake 预算 ${budget}ms 用尽，跳过剩余 ${skipped} 个扩展（回合照常开始）`);
      break;
    }
    const per = { expired: false };
    let timer: ReturnType<typeof setTimeout> | undefined;
    try {
      // ★ 计时器必须**先装**再调钩子（2026-11-30 CodeRabbit #104 Minor）：
      //   原来把 `ext.onWake(...)` 直接写在 Promise.race 的第一个元素里 —— 数组元素**按顺序求值**，
      //   所以钩子先同步跑完才轮到装计时器。钩子若同步忙 1000ms 再返回未完成 promise，
      //   实际等待会变成 1000 + 1500 = 2500ms，而不是约定的 1500ms。
      const timeoutP = new Promise<never>((_resolve, reject) => {
        timer = setTimeout(() => {
          per.expired = true;          // ★ 先置位再 reject：让它的迟到动作立即作废
          reject(new Error(`onWake 超过 ${left}ms`));
        }, left);
        // 不让一个告警计时器把进程吊着（Node 才有 unref，浏览器/测试环境没有）
        (timer as unknown as { unref?: () => void }).unref?.();
      });
      // 钩子放进微任务：保证计时器已装好之后再调用
      const hookP = Promise.resolve().then(() => ext.onWake!(guardedWakeOf(wake, per)));
      await Promise.race([hookP, timeoutP]);
      out.ran += 1;
    } catch (err) {
      per.expired = true;               // 超时/异常：拦住它之后可能还有的异步尾巴
      const msg = err instanceof Error ? err.message : String(err);
      out.failed.push({ file: ext.file, error: msg });
      logger.warn?.(`[ext-inbound] ${ext.file} 的 onWake 失败(已忽略, 回合照常开始): ${msg}`);
    } finally {
```

</details>

#### 缺口

- 真实 QQ 与 DSH 会话续接未测试
  **影响**：不能保证全部消息会触发任务
  **进一步探讨**：测试私聊送固定文字，核对会话 ID、回合和回执

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 模型和思考强度变化如何确认实际生效？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

QQ 发选择卡后按聊天对象消费待选项，档位仍以索引查当前同模型列表。缺项会提示并可先切模型；新版写入模型前清洗实际支持的档位，回执用了返回的档位，不支持时明示未设。模型相同只改强度不 fork，切模型才派生；宿主界面选择由值比较采纳，宿主缺省未包含档位时可保留存值。选择默认且同模型的卡片路径仍会提前返回，因此选择和下次真正发送请求要分别核对；不能从一个按钮或成功提示推断同一模型档位和并发顺序。

#### 证据与依据

**依据 1 · 源码核查**：[src/features/model-switcher.ts:376-418](https://github.com/zaofan-make/dsh-qqbot/blob/6dd26ed9d7130d4dada36e9976a80caabeb7968f/src/features/model-switcher.ts#L376-L418)

当前列表、同模型短路、无有效档位和修订回执。

<details>
<summary>查看原文（43行）</summary>

```text
          if (curRoute && curRoute.provider === pending.provider && curRoute.model === pending.model) {
            pendingEffort.delete(`${scope}:${peerId}`);
            await this.sender.sendMarkdown(target, `ℹ️ 当前已经是 ${pending.name} 了，没有做任何改动。`);
            return true;
          }
        }
        if (effPick === 'skip') {
          await this.manager.setModelOverride(scope, peerId, { provider: pending.provider, model: pending.model });
          pendingEffort.delete(`${scope}:${peerId}`);
          await this.sender.sendMarkdown(target, `✅ 模型已切换: ${pending.name}
思考强度：模型默认档`);
          return true;
        }
        // ⚠️ 必须和 `sendEffortCard` 用**同一份列表**（同一个模型的真实档位），
        //   否则按钮下标对不上 —— 原来一个按模型、一个按全局兜底，列表长度一变就错位。
        let efforts: string[] = [];
        try { efforts = await this.manager.listModelEfforts(pending.provider, pending.model); } catch { /* ignore */ }
        const effort = efforts[effPick.idx];
        if (!effort) {
          // 列表变了（能力被重新拉取 / 配置改过）⇒ 照样把模型切过去，
          // 别让用户卡在"点了一下什么也没发生"。档位交给下一次重新评估。
          pendingEffort.delete(`${scope}:${peerId}`);
          const appliedFallback = await this.manager.setModelOverride(scope, peerId, {
            provider: pending.provider,
            model: pending.model,
          });
          const line = appliedFallback.effort
            ? `思考强度：${appliedFallback.effort}`
            : '思考强度：（该模型没有可选的档位，未设置）';
          await this.sender.sendMarkdown(target, `✅ 模型已切换: ${pending.name}\n${line}\n（你点的那个档位已不在列表里了）`);
          return true;
        }
        // ★ 2026-11-29：回执要**如实** —— 这张卡片列的是全量兜底档位
        //   （`listReasoningEfforts()` 问的 `llm.reasoningEfforts()` 在宿主门面里不存在），
        //   用户完全可能点到一个该模型不支持的档；`setModelOverride` 会把它清掉，
        //   这时候再回「思考强度：xxx / 已生效」就是假回执。
        const applied = await this.manager.setModelOverride(scope, peerId, { provider: pending.provider, model: pending.model, effort });
        pendingEffort.delete(`${scope}:${peerId}`);
        const effortLine = applied.effort
          ? `思考强度：${applied.effort}\n立即生效，对话上下文保留。`
          : `思考强度：（该模型不支持 "${effort}"，已不设档位）\n立即生效，对话上下文保留。`;
        await this.sender.sendMarkdown(target, `✅ 模型已切换: ${pending.name}\n${effortLine}`);
        return true;
```

</details>

**依据 2 · 源码核查**：[src/session/session-manager.ts:321-363](https://github.com/zaofan-make/dsh-qqbot/blob/6dd26ed9d7130d4dada36e9976a80caabeb7968f/src/session/session-manager.ts#L321-L363)

写前清洗、只改强度和派生会话。

<details>
<summary>查看原文（43行）</summary>

```text
  async setModelOverride(scope: ChatScope, peerId: string, inputRoute: ModelRoute): Promise<ModelRoute> {
    const key = this.sessionKey(scope, peerId);
    // ★ 2026-11-29（CodeRabbit 严重）：**写路径也必须清洗档位**。
    //   原来只有读路径（`getEffectiveRoute`）过 `withEffort`；而 `/bot-model provider/model medium`
    //   这类**用户显式指定**的 route 直接落进 `setOverride` / `applyModelRoute` / `forkCurrentSession`，
    //   绕过了所有校验 ⇒ 一句不支持的档位就能把宿主喂坏：
    //      本轮运行失败  provider "opencode" model "…" does not support reasoning effort "medium"
    //   而这个不对称最要命的地方是："用户手打"恰恰是最常见的入口。
    //   返回清洗后的 route，好让命令层回执如实（别报"已生效"其实是丢掉了）。
    const route = await this.modelResolver.sanitizeRouteAsync(inputRoute);

    const record = this.sessions.get(key);
    if (!record) {
      // 无活跃会话：挂到当前/派生 sessionId(下次 create/resume 会命中)
      const sid = this.currentSessionId(key);
      this.modelResolver.setOverride(key, sid, route);
      this.logger.info(`model pref saved (no active session): key=${key} sid=${sid} → ${route.provider}/${route.model}`);
      return route;
    }

    // ★ 2026-11-08：**同模型同强度 → 什么都不用做**（原来会白 fork 一个新会话）。
    //   仅"思考强度"变化也不 fork —— 强度是随请求下发的，改活动 agent 的选择即可。
    const cur = this.getEffectiveModel(scope, peerId);
    if (cur && cur.provider === route.provider && cur.model === route.model) {
      const sameEffort = (cur.effort ?? '') === (route.effort ?? '');
      if (sameEffort) {
        this.logger.info(`model pref unchanged: key=${key} → ${route.provider}/${route.model}${route.effort ? ` effort=${route.effort}` : ''}`);
        return route;
      }
      try {
        this.applyModelRoute(record.agent, route, 'effort-only');
      } catch { /* fail-soft：拿不到 agent 就走下面的 fork */ }
      this.modelResolver.setOverride(key, record.sessionId, route);
      this.logger.info(`model effort updated (no fork): key=${key} effort=${route.effort}`);
      return route;
    }

    // fork 旧会话历史作为 seed → 子会话保留上下文继续聊(换模型不丢记忆)
    await this.forkCurrentSession(key, record, route, true);
    // fork 后 record.sessionId = childId；override 挂到新会话(会话级绑定)
    this.modelResolver.setOverride(key, record.sessionId, route);
    this.logger.info(`model pref saved (forked): key=${key} sid=${record.sessionId} → ${route.provider}/${route.model}`);
    return route;
```

</details>

**依据 3 · 源码核查**：[src/session/session-manager.ts:1191-1226](https://github.com/zaofan-make/dsh-qqbot/blob/6dd26ed9d7130d4dada36e9976a80caabeb7968f/src/session/session-manager.ts#L1191-L1226)

宿主变化采纳与缺默认档处理。

<details>
<summary>查看原文（36行）</summary>

```text
      const cur = a?.model && typeof a.model.current === 'function'
        ? (a.model.current() as { provider?: string; model?: string; reasoningEffort?: string } | undefined)
        : undefined;
      if (!cur?.provider || !cur?.model) return false;

      // ⚠️ 必须和**偏好文件里存的**比，不能和 getEffectiveModel() 比 ——
      //   后者自己就会读 model.current()，两边永远相等 ⇒ 永远不采纳（第一版就这么写错的）。
      const key = this.sessionKey(scope, peerId);
      const rec = this.sessions.get(key);
      const sid = rec?.sessionId ?? this.currentSessionId(key);
      const stored = this.modelResolver.getEffectiveRoute(key, sid);
      const hostEffort = typeof cur.reasoningEffort === 'string' ? cur.reasoningEffort : undefined;

      // ★ 只认"宿主变了"：与上次看到的一致 → 说明不是用户在界面上切的，直接不动（防拉锯）
      const hostKey = `${cur.provider}/${cur.model}/${hostEffort ?? ''}`;
      const lastSeen = this.lastHostModel.get(key);
      if (lastSeen === hostKey) return false;
      this.lastHostModel.set(key, hostKey);

      const sameRoute = !!stored && stored.provider === cur.provider && stored.model === cur.model;
      // ★ 2026-11-28（紧急修）：**不再硬补默认档**。宿主的模型未必支持某个固定档
      //   （实测 `provider "opencode" model "deepseek-v4.1-flash" does not support reasoning effort "medium"`
      //    会让整个回合"本轮运行失败"）。宿主没带、存里也没有 ⇒ 就不写 effort 字段，让宿主自己决定。
      const effectiveEffort = hostEffort ?? stored?.effort;
      const sameEffort = (stored?.effort ?? '') === (effectiveEffort ?? '');
      if (sameRoute && sameEffort) return false;

      const route: ModelRoute = {
        provider: cur.provider,
        model: cur.model,
        // ★ 2026-11-27 修：宿主**没带**思考强度时，不能把已存的强度抹掉 ——
        //   原来这里写成 ...(hostEffort ? { effort: hostEffort } : {})，于是 model-prefs.json 里
        //   手工写好的 effort 会被宿主的一次无档位选择清空。这里用 effectiveEffort 保住已存值。
        ...(effectiveEffort ? { effort: effectiveEffort } : {}),
      };
      // 直接写偏好：**不能走 setModelOverride** —— 它现在"同模型同强度就 return"（防白 fork），
```

</details>

#### 缺口

- 实际宿主或下游 provider 的档位生效未知
  **影响**：需要回查下一次请求证据
  **进一步探讨**：同一模型对照显式、默认、失效档位和跨界面选择

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 助手交付文件为何不能只看到文本就算已送达？

**研究主题**：缺陷与关键质疑、效果与总成本、工程质量与复用

#### 完整回答

固定宿主事件分流在非静默路径开始异步文件发送，先把全部声明文件的比较路径登记，再按每次交付上限逐项发送；失败和超额尝试汇总提醒，提醒也可能失败。路径标记用于去重但在实际发送前已登记，因此不构成平台回执，仍要查收件人和宿主原文件。一次列表上限不是同轮跨事件总上限。输出引用解析由宿主、适配器和平台共同约束，路径规范化也不是部署级文件边界。

#### 证据与依据

**依据 1 · 源码核查**：[src/transport/outbound.ts:734-754](https://github.com/zaofan-make/dsh-qqbot/blob/6dd26ed9d7130d4dada36e9976a80caabeb7968f/src/transport/outbound.ts#L734-L754)

去重登记早于发文件。

<details>
<summary>查看原文（21行）</summary>

```text
  private onDeliverables(record: SessionRecord, event: DeliverablesPresentedEvent): void {
    if (this.gateSilenced.has(record.sessionKey)) {
      this.logger.debug(`im-qqbot: 闸门静默回合 → 跳过 ${event.files.length} 个交付物`);
      return;
    }
    this.logger.debug(
      `im-qqbot: deliverables/presented turn=${event.turn} callId=${event.callId} files=${event.files.length}`,
    );
    // 登记已交付路径：正文里若还写了 [MEDIA:file|同一文件]，send() 会剔除，避免重复发送
    const key = record.sessionKey;
    let set = this.deliveredFiles.get(key);
    if (set === undefined) {
      set = new Set<string>();
      this.deliveredFiles.set(key, set);
    }
    for (const file of event.files) set.add(normalizePathForCompare(resolvePresentedPath(file.path, this.config.cwd)));
    void this.deliverables.deliver(record, event.files).catch((err: unknown) => {
      this.logger.error(
        `im-qqbot: deliverables deliver failed: ${err instanceof Error ? err.message : String(err)}`,
      );
    });
```

</details>

**依据 2 · 源码核查**：[src/transport/deliverables.ts:39-83](https://github.com/zaofan-make/dsh-qqbot/blob/6dd26ed9d7130d4dada36e9976a80caabeb7968f/src/transport/deliverables.ts#L39-L83)

路径解析、每批限额、发送事件和失败提醒。

<details>
<summary>查看原文（45行）</summary>

```text
  /** 轮末投递一批声明文件：逐个发送，未送达的聚合为一条文字提示 */
  public async deliver(record: SessionRecord, files: PresentedFileRef[]): Promise<void> {
    const limit = Math.max(1, this.config.sendFile?.maxFiles ?? 4);
    const cwd = this.config.cwd || process.cwd();
    const missed: string[] = [];
    let sent = 0;

    for (const [index, file] of files.entries()) {
      // 宿主给的是绝对路径；兼容 file:// 与历史相对路径（交给 resolveSource 统一解析）
      const src = resolveSource(file.path, cwd);
      const absPath = src.kind === 'localPath' ? src.path : src.url;
      const display = basename(absPath);
      if (index >= limit) {
        missed.push(`${display}（超出单轮投递上限 ${limit} 个，未发送）`);
        continue;
      }
      const target = this.resolveTarget ? this.resolveTarget(record) : record.replyTarget;
      try {
        const out = await this.sender.sendMedia(
          target,
          'file',
          src.kind === 'url' ? { url: src.url } : { localPath: src.path },
        );
        const id = out?.id;
        sent += 1;
        this.logger.info(
          `im-qqbot: 交付物已发送 ${display}${id ? ` (id=${id})` : ''} → ${target.scope}:${target.targetId}`,
        );
      } catch (err) {
        const msg = err instanceof Error ? err.message : String(err);
        this.logger.warn(`im-qqbot: 交付物发送失败 ${display}: ${msg}`);
        missed.push(`${display}（${msg.slice(0, 80)}）`);
      }
    }

    if (missed.length > 0) {
      const text = ['📎 已生成文件（未能直接发送）：', ...missed.map((name) => `- ${name}`)].join('\n');
      for (const chunk of chunkMarkdownText(text, this.config.textChunkLimit)) {
        try {
          const target = this.resolveTarget ? this.resolveTarget(record) : record.replyTarget;
          await this.sender.sendMarkdown(target, chunk);
        } catch (err) {
          this.logger.error(
            `im-qqbot: deliverables notice failed: ${err instanceof Error ? err.message : String(err)}`,
          );
```

</details>

**依据 3 · 源码核查**：[src/transport/outbound.ts:1071-1077](https://github.com/zaofan-make/dsh-qqbot/blob/6dd26ed9d7130d4dada36e9976a80caabeb7968f/src/transport/outbound.ts#L1071-L1077)

正文使用去重集。

```text

      // 2026-10-27: 已被 present 直发的文件，正文里同路径的 [MEDIA:file|…] 标记剔除，避免一份文件发两遍
      const deduped = stripDeliveredFileMarkers(normalizeMediaMarkers(text), this.deliveredFiles.get(_record.sessionKey), this.config.cwd);
      if (deduped.trim() === '') return; // 整段只剩"已被 present 的同一文件"→ 不再发空消息
      text = deduped;

      // ★ 2026-11-19 issue #72：剔掉模型从入站渲染学来的痕迹（行首时间头 / 【表情: XX】）。
```

#### 缺口

- 真实服务回执、重复和文件暴露范围未验证
  **影响**：不宜将渠道作为唯一文件交付记录
  **进一步探讨**：先用无敏感样本核对收到的附件和宿主保存位置

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 群准入、控制与审批为何需要单独核验？

**研究主题**：采用判断、缺陷与关键质疑、依赖、兼容与流程、新假设与验证

#### 完整回答

普通消息门、通用受权命令、专用控制、文本审批与按钮来自不同接线。代码仍有专用控制入口不复用通用命令授权，按钮与文本审批复核身份的范围也不等价；需要结合 SDK 和宿主可信边界验证，源码不能证明真实群权限。仅在独立 profile、显式最小白名单、单用户私聊和无附件的低影响任务试，任何权限或目标不明就停用。可在宿主侧用统一的会话身份与事件状态记录实际发起、选择及送达，比较跨端重复、漏投和人工复核，若无改善则用宿主操作。

#### 证据与依据

**依据 1 · 源码核查**：[src/gateway/middleware-setup.ts:650-692](https://github.com/zaofan-make/dsh-qqbot/blob/6dd26ed9d7130d4dada36e9976a80caabeb7968f/src/gateway/middleware-setup.ts#L650-L692)

专用控制和普通命令的授权层不同。

<details>
<summary>查看原文（43行）</summary>

```text
    if (!content || !content.startsWith('/')) return next();
    const cleaned = content.replace(/<@!?[^>]+>\s*/g, '').trim();
    if (!cleaned.startsWith('/')) return next();
    const body = cleaned.slice(1);
    const m = /^(\S+)(?:\s+(.*))?$/.exec(body);
    if (!m) return next();
    const name = String(m[1]).toLowerCase();
    if (name === 'stop' || name === 'bot-stop') {
      // 真正打断: cancel 当前 peer 的活跃回合(不只是消费消息)
      try {
        const isGroup = ctx.message?.kind === 'group';
        const scope = isGroup ? 'group' : 'c2c';
        const peerId = isGroup ? ctx.message.groupOpenid : ctx.message.senderId;
        const rec = peerId ? manager.findByPeer(scope as never, peerId) : undefined;
        if (rec && rec.agent && typeof rec.agent.cancel === 'function') {
          rec.agent.cancel({ kind: 'user' });
          try { await ctx.bot?.sendText(ctx.replyTarget, '⏹ 已停止当前生成'); } catch { /* ignore */ }
        } else {
          try { await ctx.bot?.sendText(ctx.replyTarget, '当前没有在生成的回合'); } catch { /* ignore */ }
        }
      } catch (e) { /* ignore */ }
      if (typeof ctx.stop === 'function') { ctx.stop('command:' + name); return; }
    }
    const cmd = cmdMap.get(name);
    if (!cmd) return next(); // 未知命令放行

    // ★ 2026-10-30 修（主人报「别人用 /preset、/model 照样把卡片发出来」）：
    //   本插件有**两条命令通道** —— ① SDK 的 slashCommand 中间件（会检查 cmd.authorized）
    //   ② 下面这套自建分发（直接 cmd.handler）。② 以前完全不看 authorized，
    //   于是白名单外的用户照样触发了 handler（卡片就发出去了）。
    //   这里补上同一口径的检查，与 slash-command.js 的 `if (auth !== true) { 发提示 + stop }` 一致。
    {
      const authFn = (cmd as { authorized?: (c: unknown) => boolean | string }).authorized;
      if (typeof authFn === 'function') {
        let auth: boolean | string = true;
        try { auth = authFn(ctx); } catch { auth = false; }
        if (auth !== true) {
          const authMsg = typeof auth === 'string' ? auth : '⚠️ 无权限执行此命令';
          try { await ctx.bot?.sendText(ctx.replyTarget, authMsg); } catch { /* ignore */ }
          if (typeof ctx.stop === 'function') { ctx.stop('command:unauthorized:' + name); return; }
          return next();
        }
      }
```

</details>

**依据 2 · 源码核查**：[src/features/qq-approval.ts:263-288](https://github.com/zaofan-make/dsh-qqbot/blob/6dd26ed9d7130d4dada36e9976a80caabeb7968f/src/features/qq-approval.ts#L263-L288)

文本审批绑定决策人和来源会话。

<details>
<summary>查看原文（26行）</summary>

```text
    const command = parseApprovalCommand(msg.content ?? '');
    if (!command) return false;

    const pending = this.pending.get(command.code);
    if (!pending) {
      try { await this.sender.sendMarkdown(replyTarget, '该权限申请不存在或已过期。'); } catch { /* ignore */ }
      return true;
    }

    // 双校验: "发起者本人 **或 主人白名单**" 且 "同一会话"(群聊里其他人看到 CODE 也不能批)
    // ⚠️ 2026-10-08 修：白名单以前只进了"发卡片时的可点名单"，这里却只认 rec.senderId
    //   ⇒ 主人能发得出 /approve 却被回"你无权处理"。现统一走 allowedDeciders(rec)。
    const rec = pending.record;
    const allowed = this.allowedDeciders(rec);
    const sameSender = allowed.has(String(msg.senderId ?? ''));
    const samePeer = rec.scope === 'c2c'
      ? msg.kind === 'c2c' && msg.senderId === rec.peerId
      : msg.kind === 'group' && msg.groupOpenid === rec.peerId;
    if (!sameSender || !samePeer) {
      this.logger.warn?.(`[qq-approval] /approve 被拒(非授权者): sender=${tail(msg.senderId)} allowed=[${[...allowed].map((x) => tail(x)).join(', ')}] scope=${String(rec.scope)} peer=${tail(rec.peerId)} samePeer=${String(samePeer)} code=${command.code}`);
      try { await this.sender.sendMarkdown(replyTarget, '你无权处理这项权限申请。'); } catch { /* ignore */ }
      return true;
    }

    this.settleWithReceipt(command.code, command.outcome, pending, replyTarget);
    return true;
```

</details>

**依据 3 · 源码核查**：[src/features/qq-approval.ts:296-321](https://github.com/zaofan-make/dsh-qqbot/blob/6dd26ed9d7130d4dada36e9976a80caabeb7968f/src/features/qq-approval.ts#L296-L321)

平台回调的实际决策人检查。

<details>
<summary>查看原文（26行）</summary>

```text
  async handleInteraction(event: unknown, replyTarget: ReplyTarget): Promise<boolean> {
    const e = event as {
      data?: { type?: number; resolved?: { button_data?: string } };
      group_member_openid?: string;
      user_openid?: string;
    };
    if (e?.data?.type !== 11) return false;
    const parsed = parseApprovalButton(e.data.resolved?.button_data);
    if (!parsed) return false;

    const pending = this.pending.get(parsed.code);
    if (!pending) {
      try { await this.sender.sendMarkdown(replyTarget, '该权限申请不存在或已过期。'); } catch { /* ignore */ }
      return true;
    }
    // 校验: "发起者本人 **或 主人白名单**"(c2c 看 user_openid; group 看 group_member_openid)
    //   —— 与发卡片时的可点名单同一口径（2026-10-08 修，详见 allowedDeciders 注释）。
    const presserId = String(e.group_member_openid ?? e.user_openid ?? '');
    const allowed = this.allowedDeciders(pending.record);
    if (!presserId || !allowed.has(presserId)) {
      this.logger.warn?.(`[qq-approval] 按钮被拒(非授权点击者): presser=${tail(presserId)} allowed=[${[...allowed].map((x) => tail(x)).join(', ')}] code=${parsed.code}`);
      try { await this.sender.sendMarkdown(replyTarget, '你无权处理这项权限申请。'); } catch { /* ignore */ }
      return true;
    }
    this.settleWithReceipt(parsed.code, parsed.act === 'allow' ? 'allowed-once' : 'rejected', pending, replyTarget);
    return true;
```

</details>

#### 缺口

- 真实渠道认证、跨设备重复、付费与运维投入未测
  **影响**：不宜用群审批处理高影响任务
  **进一步探讨**：只用许可的模拟数据验证各条分流并核对宿主终态

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
