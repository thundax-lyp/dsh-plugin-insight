# dsh-prime-memory

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[f3b4cb8](https://github.com/drscrewdriver/dsh-prime-memory/tree/f3b4cb83b3efcc88b6d424f57e7ed0e8b3aa1182)

<!-- BEGIN META -->
[![GitHub ★ 45](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=45&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/drscrewdriver/dsh-prime-memory) [![npm 30d 148,289](https://img.shields.io/static/v1?label=npm+30d&message=148%2C289&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-prime-memory) [![最新发布 2026-11-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-prime-memory)
<!-- END META -->

> **功能**：为 DeepSeek Harness 捕获对话并分层蒸馏记忆，在模型步骤前按相关性召回已存线索。

> **亮点**：[Q01](#research-q01) 将已捕获的原子记忆交回模型步骤，并留有接收确认。[Q03](#research-q03) 给两类常驻注入各自的回合边界。

> **主要限制**：[Q02](#research-q02) 的捕获水位在队列前更新，[Q04](#research-q04) 的历史和索引读面也有不同依赖。先核对持久证据与访问条件才可据此归因。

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
  - [Q01 · 固定项目约定如何从以往会话进入新会话？](#detail-section-11)
  - [Q02 · 轮末登记与蒸馏队列的两个动作怎样影响恢复？](#detail-section-12)
  - [Q03 · 新版常驻注入如何避免同轮重复，压缩后怎么办？](#detail-section-13)
  - [Q04 · 可写空间、历史收集器和日志释放影响哪些观察？](#detail-section-14)
  - [Q05 · 采用前怎样证明跨会话约定仍新鲜，使用成本是否相称？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：反复重开 DSH 会话继续同一项目时，需要快速找到仍有效的测试与协作规则。

手工仓库交接文档可供核对版本，固定源码显示记忆能进入会话，但正确规则和版本仍需回到仓库验证。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 捕获与后台蒸馏 | 提取跨会话约定 | 水位不能代表蒸馏成功 |
| 动态召回 | 将相关条目放入模型步骤 | 候选和已接收需分开核对 |
| 常驻槽位与技能 | 重复任务中保留规则 | 回合无效或压缩会改变去重行为 |
| 历史查询 | 核对往期文本 | 需要 DRSC，权限按读面验证 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH、Node 与 Cordis 服务 | 必需 | 登记捕获和召回 | 未加载时用仓库交接 |
| 可写数据目录 | 记忆管线必需 | 记录索引和诊断 | 降级 |
| DRSC | 历史读面必需 | 检索对话 | 返回不可用提示 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户选择可丢弃 profile、记录规则版本 | 确认模型路由和存储 |
| 对照 | 打开已知约定前后的会话 | 对照原始规则、注入回执与任务结果 |
| 退出 | 有错位时关闭并回当前仓库 | 记录异常源和受影响工作区 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 宿主和可写空间未测 | 确认依赖和模型 | 安装未执行 |
| 持续 | 前台召回、后台模型和存储 | 核对规则与额外调用 | 单位成本未知 |
| 恢复 | 回放和重建资源未知 | 检查日志并回人工交接 | 不同故障需分开 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 有来源的召回 | 候选进入消息并等待确认 | 任务正确率 |
| 回合去重 | 有回合编号时限制常驻重复 | 节省量 |
| 退出诊断 | 新 logger 可释放 | 终末写入完整性 |

> **思考**：[Q02](#research-q02) 的捕获水位在队列前更新，[Q04](#research-q04) 的历史和索引读面也有不同依赖。先核对持久证据与访问条件才可据此归因。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 将已捕获的原子记忆交回模型步骤，并留有接收确认。[Q03](#research-q03) 给两类常驻注入各自的回合边界。

捕获与召回有不同提交位置，常驻去重和日志刷新另有生命周期。把这些状态当不同证据使用，有助遇故障时定位。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的捕获水位在队列前更新，[Q04](#research-q04) 的历史和索引读面也有不同依赖。先核对持久证据与访问条件才可据此归因。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q05](#research-q05) 当前可关注其中的动态召回和回执。在确认来源边界及规则鲜度前继续采用仓库交接。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持挂载、捕获、召回和日志释放机制。尚无独立宿主、隔离或交接收益实测。

- 已检查：作者 README、包清单、源码路径 package.json、src/hooks/capture.ts、src/hooks/recall.ts、src/hooks/turn-inject-gate.ts、src/index.ts、src/tools/index.ts、src/util/filelog.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根，抽读召回、捕获、历史、常驻门控及日志。未逐一审计图谱清扫、外部驱动或所有历史兼容。
- 下一步：在个人隔离测试中核对源事件、配置、日志及规则版本变化。未运行插件、宿主或模型。

**分析版本**

- **仓库**：[drscrewdriver/dsh-prime-memory](https://github.com/drscrewdriver/dsh-prime-memory)
- **版本号**：0.29.5（[固定提交 f3b4cb8](https://github.com/drscrewdriver/dsh-prime-memory/tree/f3b4cb83b3efcc88b6d424f57e7ed0e8b3aa1182)）
- **版本日期**：2026-11-27（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 提议并列显示对应工作区、规则版本和回执以减少采用旧规则，需以合格任务验证。

在个人隔离测试中核对源事件、配置、日志及规则版本变化。未运行插件、宿主或模型。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 79 | 25829 | — | — | 503281 |
| .mjs | source | 43 | 8866 | 6987 | 1395 | — |
| .js | source | 3 | 1552 | 1255 | 229 | — |
| .tsx | source | 41 | 13221 | 11270 | 1493 | — |
| .ts | source | 210 | 69321 | 49354 | 16054 | — |
| .cjs | source | 3 | 528 | 336 | 170 | — |
| .ts | test | 248 | 47602 | 38834 | 5543 | — |
| .mjs | test | 1 | 200 | 148 | 37 | — |
| .cjs | example | 1 | 132 | 99 | 25 | — |

</details>

**活跃度**

[![Issue 未关闭 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=4&color=737b86&logo=github)](https://github.com/drscrewdriver/dsh-prime-memory/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 16](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=16&color=737b86&logo=github)](https://github.com/drscrewdriver/dsh-prime-memory/issues?q=is%3Aissue+created%3A2026-11-01T04%3A48%3A20.777Z..2026-12-01T04%3A48%3A20.777Z) [![近30天关闭 21](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=21&color=737b86&logo=github)](https://github.com/drscrewdriver/dsh-prime-memory/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T04%3A48%3A20.777Z..2026-12-01T04%3A48%3A20.777Z)



统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查可追溯的项目规则能否跨会话复用、何时失效，以及日志与历史边界如何影响采用。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 固定项目约定如何从以往会话进入新会话？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

目标是反复重开 DSH 会话但还要核对仓库测试约定的开发者。包声明根入口、浏览器、Cordis 补丁和 DRSC 收集器。宿主登记自动召回、工具、常驻槽位和两个投影。原子记忆命中后会包装为来源标记的用户侧消息，排在新消息之前。此时只登记 pending，实际持久日志出现该消息 ID 后才确认用于去重，所以候选、构造与已接受不是同一个状态。相对手工复制交接文件，这条链省去主动搬运步骤，不过命中只提示已有资料，实际仍须对照仓库当前版本。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:10-34](https://github.com/drscrewdriver/dsh-prime-memory/blob/f3b4cb83b3efcc88b6d424f57e7ed0e8b3aa1182/package.json#L10-L34)

根和客户端及收集器声明。

<details>
<summary>查看原文（25行）</summary>

```text
  "type": "module",
  "main": "dist/index.js",
  "types": "dist/index.d.ts",
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "default": "./dist/index.js"
    },
    "./client": "./dist/client.js",
    "./locale/*.json": "./locale/*.json",
    "./package.json": "./package.json"
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-client-ui-primitives"
      ],
      "platform": "web"
    },
    "pluginDependencies": [
      "dsh-reference-session-collector"
    ]
```

</details>

**依据 2 · 源码核查**：[src/index.ts:877-904](https://github.com/drscrewdriver/dsh-prime-memory/blob/f3b4cb83b3efcc88b6d424f57e7ed0e8b3aa1182/src/index.ts#L877-L904)

宿主登记各召回与投影视图。

<details>
<summary>查看原文（28行）</summary>

```text
  const recall = registerRecall(ctx, config, stores, logger, live, modes, dataDir, recallUsage);
  runner.setAfterRun(recall.invalidateProfile);
  const toolSeals = registerMemoryTools(ctx, config, stores, logger, modes, live, ruminate, storageOk ? roomRegistry : undefined, {
    // 确定性写面钩子(graph-write-plane R2/R3):runner 公开方法直连,工具三路径与
    // distill 分支共用同一个入队实现,不存在第二套优先级/去重逻辑。
    enqueueGraph: (ids) => runner.enqueueGraphFor(ids),
    reprojectGraph: (ids) => runner.reprojectGraph(ids),
    rebuildGraph: () => runner.rebuildGraph(),
    sweepGraph: (dryRun) => runner.sweepGraph(dryRun),
  });
  // 激活槽位(active slot):工具面 + 常驻注入 + 服务端投影(均走 ctx.effect,可撤销)
  registerSlotTools(ctx, config, stores.slots, logger, modes, live, stores.l1);
  const slotRecall = registerSlotRecall(ctx, config, stores.slots, logger, live);
  // 轨2 技能：工具面经宿主封印机制(seals)登记，与常驻注入分离（默认关时自 no-op，零表面积）。
  registerSkillTools(ctx, skillStore, logger, live, toolSeals);
  registerSkillRecall(ctx, config, skillStore, logger, live);
  // memorySlots 投影：常驻槽位（手动 pin 的约定）的展示契约，消费方是 dsh-brief-sidebar。
  // 宿主契约（dsh-session-projection/lib/index.js）：插件不注册时 key 从快照消失、
  // 客户端读作 capability absence（不会毒化历史加载），所以“摘注册”技术上可行；
  // 但那是把跨插件展示契约直接抽掉，旧版 brief-sidebar 会默默丢分区——隐藏请走它自己的
  // 「记忆槽位分区」开关。本包另提供一个会话感知的 memoryRecall 投影。
  registerSlotsProjection(ctx, stores.slots, stores.l1);
  // memoryRecall 投影：本会话“已注入且未被压缩覆盖”的召回集（会话感知，init 取 header.id），
  // 与常驻槽位是两条轴：那个是手动 pin 的硬注入约定，这个是非常驻的相关性浮现结果。
  // 带上反馈面：条目要显示人已经打过的那一笔（rating）。
  registerRecallProjection(ctx, stores.recalled, stores.l1, recallFeedback, logger);
  // 人打 -1 声明过时后，下一轮向模型一次性播报“这条已退场、别再依据它作答”。
  registerObsoleteNotice(ctx, config, obsoleteNotices, logger);
```

</details>

**依据 3 · 源码核查**：[src/hooks/recall.ts:699-749](https://github.com/drscrewdriver/dsh-prime-memory/blob/f3b4cb83b3efcc88b6d424f57e7ed0e8b3aa1182/src/hooks/recall.ts#L699-L749)

注入消息、pending 确认及 prepend。

<details>
<summary>查看原文（51行）</summary>

```text
            '<relevant-memories>',
            '以下是当前对话召回的相关记忆，不代表当前任务进程，仅作为参考：',
            '',
            ...lines,
            '',
            '</relevant-memories>',
          ].join('\n');
          logger.info(
            `[memory] 召回注入 ${lines.length} 条 L1(mode=${mode},query="${query.slice(0, 30).replace(/\n/g, ' ')}…",agent=${payload.agent.id},消息侧)`,
          );
          const injection = createUserMessage({
            content: [{ type: 'text', text }],
            // v4（宿主 ≥0.1.7-rc.1）署名为 producer-owned kind：plugin:<子系统名>。
            // 用展示友好的子系统名 memory,不用 cordis id(dsh-memory);宿主 UI 标题
            // 规则随之变化(不再有 catch-all 'plugin' 的通用"上下文注入"标题)。
            // v3 旧行(kind:'plugin'+plugin 字段)由宿主 v3→v4 迁移升格,读侧双形状兼容。
            source: { kind: 'plugin:memory', form: 'recall' },
          });
          // §D 注入确认(memorax-absorb):宿主接受 enter 后,注入消息以原样
          // `user/message` 进入会话日志(message.id 稳定保留)——capture 侧观察到
          // 该 id 才真正 dedupe.mark(recall-ack 两段式)。这里只登记 pending,
          // 未确认不标记:被覆盖/取消的注入不该压制这些记忆(下轮可重注)。
          registerPendingInjection(
            payload.agent.id,
            injection.id,
            fresh.slice(0, lines.length).map((h) => h.id),
          );
          // §F 追踪:注入轮
          trace({
            kind: 'recall_turn', ts: Date.now(), sessionId: sessionKey, queryChars, querySha, queryText,
            hitIds: scoped.map((h) => h.id), hitScores: scoped.map((h) => Number(h.score.toFixed(4))),
            injectedIds: fresh.slice(0, lines.length).map((h) => h.id), suppressedCount: scoped.length - fresh.length,
            durationMs: Date.now() - searchStart, outcome: 'injected',
          });
          // 使用统计:候选=scoped(尝试),进 topN(注入)=used
          usage?.recordAttempt(scoped.map((h) => h.id), fresh.slice(0, lines.length).map((h) => h.id));
          // G-live:按 **sessionKey**(=agent.session?.id ?? agent.id，与 pill 的 sessionId / 投影 header.id 同源，
          // 非 ownerId)记入本会话“活召回集”，供侧栏卡读取；压缩时同键 reset。
          // 路归因随注入透传(hybrid 融合才挂 lanes;单路策略下表空=不记,徽标无从渲染)。
          const injectedHits = fresh.slice(0, lines.length);
          const laneById = new Map<string, RecallLane[]>();
          for (const h of injectedHits) {
            if (h.lanes !== undefined && h.lanes.length > 0) laneById.set(h.id, h.lanes);
          }
          stores.recalled?.add(sessionKey, injectedHits.map((h) => h.id), injection.id, laneById);
          // 入账在成功构造注入消息之后、返回 enter 之前——任何前置抛错路径账目零扰动
          const led = ledgerFor(payload.agent.id);
          recordRecallInjection(led, text.length);
          occupancyStore.save(payload.agent.id, led);
          // 注入消息排在用户新消息之前(原版 prepend 语义:先线索后问题)
          return { kind: 'enter', messages: [injection, ...decision.messages] };
```

</details>

#### 缺口

- 未比较新会话能否稳定获取正确规则。
  **影响**：自动注入不能用来取代工程规则源。
  **进一步探讨**：用一条已有确定版本的约定对照两次新会话和实际注入事件。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 轮末登记与蒸馏队列的两个动作怎样影响恢复？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

捕获随着会话事件积累；轮末档位为 off 时本轮退出。正常路径先登记水位，再将可处理的消息交给 runner，原文历史由 DRSC 投影承担。如果崩溃发生在水位写入后而实际蒸馏尚未持久完成，水位只能证明有捕获记录。会话恢复读取宿主持久事件，从水位重构可对账回合，已有该轮水位则整轮略过，降低重复也可能留下未完成蒸馏。宿主日志不可读时不会声称恢复完成，会退出并记提示。验证应独立记录原始事件、捕获日记与产生的记忆。

#### 证据与依据

**依据 1 · 源码核查**：[src/hooks/capture.ts:176-194](https://github.com/drscrewdriver/dsh-prime-memory/blob/f3b4cb83b3efcc88b6d424f57e7ed0e8b3aa1182/src/hooks/capture.ts#L176-L194)

off 分支和水位先于 enqueue。

<details>
<summary>查看原文（19行）</summary>

```text
          // 轮末档位生效(中途切档:本轮按 turn/end 时的档位蒸馏)
          const mode = modes.get(sid);
          if (mode === 'off') {
            logger.info(`[memory] turn=${turn} 结束时档位为关闭,本轮不落盘不蒸馏(session=${sid})`);
            return;
          }
          logger.info(
            `[memory] L0 捕获 turn=${turn} ${messages.length} 条(${Object.entries(roles)
              .map(([k, v]) => `${k}=${v}`)
              .join('/')} ,session=${sid},mode=${mode})`,
          );
          // 写停:水位登记即"落盘"(正文由 DRSC 投影承接);蒸馏直传照旧
          settleTurn(sid, turn, messages);
          logger.info(`[memory] L0 写停登记 turn=${turn}(正文不落库,历史面经 DRSC)`);
          runner.enqueue(sid, messages, mode);
        }
      }
    } catch (err) {
      logger.warn(`[memory] session/event 处理失败: ${err instanceof Error ? err.message : String(err)}`);
```

</details>

**依据 2 · 源码核查**：[src/hooks/capture.ts:224-260](https://github.com/drscrewdriver/dsh-prime-memory/blob/f3b4cb83b3efcc88b6d424f57e7ed0e8b3aa1182/src/hooks/capture.ts#L224-L260)

回放、略过与依赖不可达。

<details>
<summary>查看原文（37行）</summary>

```text
                  sessionPersistence: get.call(ctx, 'sessionPersistence'),
                } as Parameters<typeof readPersistedEventsViaServices>[0])
              : {};
          const degraded = readPersistedEventsViaServices(svcs, sid);
          if (degraded === undefined) {
            if (!warnedRecoveryUnavailable) {
              warnedRecoveryUnavailable = true;
              logger.info('[memory] resume 恢复:宿主读日志服务不可得,跳过对账(一次性提示)');
            }
            return;
          }
          events = degraded;
        }
        const watermarkTurn = watermark.maxTurn(sid);
        const brackets = foldRecoverableTurns(events, watermarkTurn);
        if (brackets.length === 0) return;
        let recovered = 0;
        let skipped = 0;
        let total = 0;
        for (const bracket of brackets) {
          if (watermark.hasAny(sid, bracket.turn)) {
            // 水位表判"该轮已捕获":整轮跳过,宁少收不重复(≡ 退役前行存在性检查)
            skipped += 1;
            continue;
          }
          const messages = turnEventsToMessages(bracket.events, cfg, logger, sid, bracket.turn);
          if (messages.length === 0) continue;
          recovered += 1;
          total += messages.length;
          settleTurn(sid, bracket.turn, messages);
          runner.enqueue(sid, messages, mode);
        }
        if (recovered > 0 || skipped > 0) {
          logger.info(
            `[memory] resume 对账:水位线 ${watermarkTurn ?? '无'} → 恢复 ${recovered} 轮 ${total} 条,幂等跳过 ${skipped} 轮(session=${sid})`,
          );
        }
```

</details>

#### 缺口

- 未执行中断时序和不同存储故障的恢复。
  **影响**：不能把水位计数用作完成率。
  **进一步探讨**：在单独测试目录比较登记前、登记后、队列完成后的输出。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 新版常驻注入如何避免同轮重复，压缩后怎么办？

**研究主题**：功能与机制、贡献与相对优势、缺陷与关键质疑

#### 完整回答

新版门控为每个 agent 保存一次回合编号，常驻槽位与技能有各自实例，因此一轨注入不会阻断另一轨。它解决多步骤触发时重复放入同一批常驻文字的问题。无法获得有效回合号时按以前逻辑放行，缓存也按容量淘汰，不能永久保证只写一次。会话压缩后可按会话清除对应记录，下次需要时允许再次注入。动态相关原子记忆走独立流程，有自己的消息确认；不能把常驻门控结论推到所有召回路径。

#### 证据与依据

**依据 1 · 源码核查**：[src/hooks/turn-inject-gate.ts:10-42](https://github.com/drscrewdriver/dsh-prime-memory/blob/f3b4cb83b3efcc88b6d424f57e7ed0e8b3aa1182/src/hooks/turn-inject-gate.ts#L10-L42)

两轨设计、agent/turn 记录、回合号失效和容量。

<details>
<summary>查看原文（33行）</summary>

```text
 * 键 = agentId + turn。**不是**全局单例:slot-recall 与 skill-recall 各持一份,
 * 否则一段注入会把另一段在同回合里挡掉。
 *
 * 纯内存状态(回合内语义,进程重启即新回合),零 import,便于单测。
 */
export class TurnInjectGate {
  readonly cap: number;
  /** agentId → 最后一次放行的回合记账(置尾刷新,淘汰顺序对应最近活跃)。 */
  private readonly seen = new Map<string, { turn: number; sessionKey: string }>();

  constructor(cap = 512) {
    this.cap = Math.max(1, cap);
  }

  /**
   * 申请本回合的注入额度。
   * @returns `true` = 本回合首次,应当注入;`false` = 本回合已注入过。
   *
   * `turn` 非有限数(旧宿主/异常 payload)时**放行**:拿不到回合边界就不做去重,
   * 退化到修复前行为 —— 静默不注入才是真回归。
   */
  claim(agentId: string, turn: number, sessionKey: string): boolean {
    if (!Number.isFinite(turn)) return true;
    const last = this.seen.get(agentId);
    if (last !== undefined && last.turn === turn) return false;
    this.seen.delete(agentId);
    this.seen.set(agentId, { turn, sessionKey });
    while (this.seen.size > this.cap) {
      const oldest = this.seen.keys().next().value;
      if (oldest === undefined) break;
      this.seen.delete(oldest);
    }
    return true;
```

</details>

**依据 2 · 源码核查**：[src/hooks/turn-inject-gate.ts:45-65](https://github.com/drscrewdriver/dsh-prime-memory/blob/f3b4cb83b3efcc88b6d424f57e7ed0e8b3aa1182/src/hooks/turn-inject-gate.ts#L45-L65)

会话或 agent 层的复位。

<details>
<summary>查看原文（21行）</summary>

```text
  /**
   * 该会话的上下文被压缩/清空:作废名下所有 agent 的记账。
   *
   * 压缩把旧上下文逐出后,模型手里已经没有那份槽位文本了 —— 同回合必须允许重注,
   * 否则去重会把"氧气"也一并断掉。返回作废条数(0 = 无人在册,调用方可跳过日志)。
   */
  invalidateSession(sessionKey: string): number {
    let n = 0;
    for (const [agentId, hit] of this.seen) {
      if (hit.sessionKey === sessionKey) {
        this.seen.delete(agentId);
        n++;
      }
    }
    return n;
  }

  /** 单 agent 记账复位(agent 重建/清空时用)。 */
  reset(agentId: string): void {
    this.seen.delete(agentId);
  }
```

</details>

**依据 3 · 源码核查**：[src/index.ts:887-902](https://github.com/drscrewdriver/dsh-prime-memory/blob/f3b4cb83b3efcc88b6d424f57e7ed0e8b3aa1182/src/index.ts#L887-L902)

常驻轨和动态召回有独立入口。

<details>
<summary>查看原文（16行）</summary>

```text
  // 激活槽位(active slot):工具面 + 常驻注入 + 服务端投影(均走 ctx.effect,可撤销)
  registerSlotTools(ctx, config, stores.slots, logger, modes, live, stores.l1);
  const slotRecall = registerSlotRecall(ctx, config, stores.slots, logger, live);
  // 轨2 技能：工具面经宿主封印机制(seals)登记，与常驻注入分离（默认关时自 no-op，零表面积）。
  registerSkillTools(ctx, skillStore, logger, live, toolSeals);
  registerSkillRecall(ctx, config, skillStore, logger, live);
  // memorySlots 投影：常驻槽位（手动 pin 的约定）的展示契约，消费方是 dsh-brief-sidebar。
  // 宿主契约（dsh-session-projection/lib/index.js）：插件不注册时 key 从快照消失、
  // 客户端读作 capability absence（不会毒化历史加载），所以“摘注册”技术上可行；
  // 但那是把跨插件展示契约直接抽掉，旧版 brief-sidebar 会默默丢分区——隐藏请走它自己的
  // 「记忆槽位分区」开关。本包另提供一个会话感知的 memoryRecall 投影。
  registerSlotsProjection(ctx, stores.slots, stores.l1);
  // memoryRecall 投影：本会话“已注入且未被压缩覆盖”的召回集（会话感知，init 取 header.id），
  // 与常驻槽位是两条轴：那个是手动 pin 的硬注入约定，这个是非常驻的相关性浮现结果。
  // 带上反馈面：条目要显示人已经打过的那一笔（rating）。
  registerRecallProjection(ctx, stores.recalled, stores.l1, recallFeedback, logger);
```

</details>

#### 缺口

- 未测旧宿主回合号兼容性以及压缩恢复是否必然触发。
  **影响**：无法判断在真实长期任务中节省多少上下文。
  **进一步探讨**：在同一轮触发多步骤及一次压缩，对照实际插入次数。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 可写空间、历史收集器和日志释放影响哪些观察？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

数据目录不可创建时宿主继续启动，捕获、蒸馏会降级。历史工具直接请求 DRSC，收集器缺失或异常返回明确不可用提示，与正常空列表不同，不能依靠已退出的本地 L0 检索。原子索引的工作区过滤和历史工具的 DRSC 查询也不是同一个读取口径，需分开验权。新版文件日志初始化后把 close 登记到宿主 effect；释放时停掉周期刷新、移除进程退出监听，安排清空缓冲。最后一批异步写仍可能失败并被忽略，因此日志适合诊断生命周期，不应独立当成完整操作审计。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:109-136](https://github.com/drscrewdriver/dsh-prime-memory/blob/f3b4cb83b3efcc88b6d424f57e7ed0e8b3aa1182/src/index.ts#L109-L136)

日志登记释放，空间不可写则降级。

<details>
<summary>查看原文（28行）</summary>

```text
export async function apply(ctx: Context, config: MemoryConfig): Promise<void> {
  let logger: MemoryLogger = {
    debug: (m) => ctx.logger.debug(m),
    info: (m) => ctx.logger.info(m),
    warn: (m) => ctx.logger.warn(m),
    error: (m) => ctx.logger.error(m),
  };

  const dataDir = resolveDataDir(config);
  // dsh 宿主无持久化日志,镜像 info+ 到数据目录 memory.log 供蒸馏问题诊断
  const fileLogger = withFileLog(dataDir, logger);
  logger = fileLogger;
  // webServer/tools 等注入服务重启会让 Cordis 重跑 apply:不登记逆的话,
  // 每跑一次就多留一个 beforeExit 监听器 + 一个 500ms 定时器(issue #51)。
  ctx.effect(() => () => fileLogger.close());

  // 供应商拓扑变化(增删/改配置)→ 思考档位能力缓存失效,下次调用重新探询
  ctx.on('llm/adapters-updated', () => invalidateEffortCache());

  // 存储初始化失败只降级(禁用捕获/蒸馏),绝不拖垮宿主——
  // 记忆是增强能力,数据目录不可写时 dsh 本体必须照常启动。
  let storageOk = true;
  try {
    await ensureDir(dataDir);
  } catch (err) {
    storageOk = false;
    logger.error(
      `[memory] 数据目录不可写,记忆功能停用: ${dataDir} (${err instanceof Error ? err.message : String(err)})`,
```

</details>

**依据 2 · 源码核查**：[src/util/filelog.ts:58-112](https://github.com/drscrewdriver/dsh-prime-memory/blob/f3b4cb83b3efcc88b6d424f57e7ed0e8b3aa1182/src/util/filelog.ts#L58-L112)

异步刷新、忽略落盘失败和释放监听。

<details>
<summary>查看原文（55行）</summary>

```text
  const drain = (lines: string[]): void => {
    flushing = flushing
      .then(async () => {
        if (lines.length === 0) return;
        rotateIfNeeded();
        await appendFile(logPath, lines.join(''), 'utf-8');
      })
      .catch(() => {
        /* ignore */
      });
  };

  const flushNow = (): void => {
    if (buffer.length === 0) return;
    const batch = buffer;
    buffer = [];
    drain(batch);
  };

  const timer = setInterval(flushNow, FLUSH_INTERVAL_MS);
  timer.unref?.();
  // 退出前兜底同步刷盘。必须命名:close() 要用同一个函数引用解绑,
  // 匿名监听器摘不掉(issue #51:apply 重跑一次就多一份)。
  const onBeforeExit = (): void => {
    if (buffer.length > 0) {
      const batch = buffer;
      buffer = [];
      try {
        appendFileSync(logPath, batch.join(''), 'utf-8');
      } catch {
        /* ignore */
      }
    }
  };
  process.once('beforeExit', onBeforeExit);

  const write = (level: string, msg: string): void => {
    try {
      buffer.push(line(level, msg));
      if (buffer.length >= SIZE_CHECK_INTERVAL) flushNow();
    } catch {
      /* ignore */
    }
  };

  return {
    /**
     * 释放本实例持有的全局资源:Cordis 卸载/重跑 apply 时调用,幂等。
     * 收尾再 flushNow 一次,让卸载前缓冲的几行仍落进 memory.log。
     */
    close: () => {
      clearInterval(timer);
      process.off('beforeExit', onBeforeExit);
      flushNow();
    },
```

</details>

**依据 3 · 源码核查**：[src/tools/index.ts:325-343](https://github.com/drscrewdriver/dsh-prime-memory/blob/f3b4cb83b3efcc88b6d424f57e7ed0e8b3aa1182/src/tools/index.ts#L325-L343)

索引读使用配置范围。

<details>
<summary>查看原文（19行）</summary>

```text
        const family = familyOfCaller(exec);
        if (family === null) return { items: [], notice: blockNoticeOf(exec) };
        const limit = Math.min(Math.max(args.limit ?? 5, 1), 20);
        const hits = await stores.l1.search(args.query, limit, {
          type: args.type || undefined,
          family: family ?? undefined,
          // §E 可见范围:`cfg.scope` 非 workspace 时恒为 undefined(= 不过滤)，
          // 零漂移由 `scopeFilterOf` 一处收口保证，不靠各调用点各自判断。
          workspaceId: scopeFilterOf(cfg.scope, exec),
        });
        // ── 治理权重(ADR-0015 T1.10b):工具出口与召回出口同一函数、同一 cfg 门;
        // 软减权重排(score 不改写),默认关时逐字现状。
        let items = hits;
        if (cfg.recall.scopeFence?.enabled === true && hits.length > 1) {
          const currentRepoKey = resolveRepoScope(workspaceIdOf({ agent: exec.agent })).repoKey;
          const recordsById = new Map(stores.l1.getByIds(hits.map((h) => h.id)).map((r) => [r.id, r]));
          items = applyGovernanceWeights(hits, recordsById, {
            enabled: true,
            currentRepoKey,
```

</details>

**依据 4 · 源码核查**：[src/tools/index.ts:610-635](https://github.com/drscrewdriver/dsh-prime-memory/blob/f3b4cb83b3efcc88b6d424f57e7ed0e8b3aa1182/src/tools/index.ts#L610-L635)

历史工具走 DRSC，无本地回退。

<details>
<summary>查看原文（26行）</summary>

```text
        if (familyOfCaller(exec) === null) return { items: [], notice: blockNoticeOf(exec) };
        const limit = Math.min(Math.max(args.limit ?? 5, 1), 20);
        // T8.4 读切(spec R7):检索命中走 DRSC 原文 fts,返回文本取 redact=1 脱敏列。
        // 硬依赖无本地回退(l0 本地检索已退役)——collector 缺席/故障显式报错给模型,
        // 与「空结果」口径分清,不抛穿主流程。
        const drsc = stores.drsc;
        if (!drsc) {
          return { items: [], notice: '历史对话检索不可用:DRSC collector 未装配(本地 L0 检索已退役,无回退)。' };
        }
        try {
          const hits = await drsc.search(args.query, limit);
          return {
            items: hits
              .map((h) => ({ h, role: drscRoleOf(h.kind) }))
              .filter((e): e is { h: (typeof hits)[number]; role: 'user' | 'assistant' } => e.role !== undefined)
              .map(({ h, role }) => ({
                session_id: h.session_id,
                role,
                content: h.snippet,
                timestamp: h.time,
              })),
          };
        } catch (err) {
          const detail = err instanceof Error ? err.message : String(err);
          return { items: [], notice: `历史对话检索暂不可用(DRSC collector: ${detail})。` };
        }
```

</details>

#### 缺口

- 未分别确认部署的历史授权范围和释放期间最终写入。
  **影响**：共享部署无法因看到工作区过滤即宣称历史隔离。
  **进一步探讨**：用两个可丢弃工作区验证各自索引和历史读面，再测试宿主服务重载。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 采用前怎样证明跨会话约定仍新鲜，使用成本是否相称？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

建议先观察而不替代仓库交接约定。选一条不涉敏感内容的测试命令，在新会话做一次人工交接和一次自动召回；更改规则后再验证是否能识别旧版本。只有完成合格任务且没有错误的跨项目命中才计为收益。资源包括前台召回、后台蒸馏、日志及可选索引服务，失败还需排查模型或收集器，均未测量。可证伪假设是将工作区、规则版本及注入确认同时可见，能让用户更快拒绝旧规则；若用户仍采用失效约定或排查时间不降，应保留人工交接。

#### 证据与依据

**依据 1 · 源码核查**：[src/hooks/recall.ts:715-742](https://github.com/drscrewdriver/dsh-prime-memory/blob/f3b4cb83b3efcc88b6d424f57e7ed0e8b3aa1182/src/hooks/recall.ts#L715-L742)

关联来源、确认和值得比较的召回信号。

<details>
<summary>查看原文（28行）</summary>

```text
            source: { kind: 'plugin:memory', form: 'recall' },
          });
          // §D 注入确认(memorax-absorb):宿主接受 enter 后,注入消息以原样
          // `user/message` 进入会话日志(message.id 稳定保留)——capture 侧观察到
          // 该 id 才真正 dedupe.mark(recall-ack 两段式)。这里只登记 pending,
          // 未确认不标记:被覆盖/取消的注入不该压制这些记忆(下轮可重注)。
          registerPendingInjection(
            payload.agent.id,
            injection.id,
            fresh.slice(0, lines.length).map((h) => h.id),
          );
          // §F 追踪:注入轮
          trace({
            kind: 'recall_turn', ts: Date.now(), sessionId: sessionKey, queryChars, querySha, queryText,
            hitIds: scoped.map((h) => h.id), hitScores: scoped.map((h) => Number(h.score.toFixed(4))),
            injectedIds: fresh.slice(0, lines.length).map((h) => h.id), suppressedCount: scoped.length - fresh.length,
            durationMs: Date.now() - searchStart, outcome: 'injected',
          });
          // 使用统计:候选=scoped(尝试),进 topN(注入)=used
          usage?.recordAttempt(scoped.map((h) => h.id), fresh.slice(0, lines.length).map((h) => h.id));
          // G-live:按 **sessionKey**(=agent.session?.id ?? agent.id，与 pill 的 sessionId / 投影 header.id 同源，
          // 非 ownerId)记入本会话“活召回集”，供侧栏卡读取；压缩时同键 reset。
          // 路归因随注入透传(hybrid 融合才挂 lanes;单路策略下表空=不记,徽标无从渲染)。
          const injectedHits = fresh.slice(0, lines.length);
          const laneById = new Map<string, RecallLane[]>();
          for (const h of injectedHits) {
            if (h.lanes !== undefined && h.lanes.length > 0) laneById.set(h.id, h.lanes);
          }
```

</details>

**依据 2 · 源码核查**：[src/hooks/capture.ts:176-190](https://github.com/drscrewdriver/dsh-prime-memory/blob/f3b4cb83b3efcc88b6d424f57e7ed0e8b3aa1182/src/hooks/capture.ts#L176-L190)

捕获与后台工作的一部分成本来源。

<details>
<summary>查看原文（15行）</summary>

```text
          // 轮末档位生效(中途切档:本轮按 turn/end 时的档位蒸馏)
          const mode = modes.get(sid);
          if (mode === 'off') {
            logger.info(`[memory] turn=${turn} 结束时档位为关闭,本轮不落盘不蒸馏(session=${sid})`);
            return;
          }
          logger.info(
            `[memory] L0 捕获 turn=${turn} ${messages.length} 条(${Object.entries(roles)
              .map(([k, v]) => `${k}=${v}`)
              .join('/')} ,session=${sid},mode=${mode})`,
          );
          // 写停:水位登记即"落盘"(正文由 DRSC 投影承接);蒸馏直传照旧
          settleTurn(sid, turn, messages);
          logger.info(`[memory] L0 写停登记 turn=${turn}(正文不落库,历史面经 DRSC)`);
          runner.enqueue(sid, messages, mode);
```

</details>

**依据 3 · 源码核查**：[src/tools/index.ts:610-635](https://github.com/drscrewdriver/dsh-prime-memory/blob/f3b4cb83b3efcc88b6d424f57e7ed0e8b3aa1182/src/tools/index.ts#L610-L635)

历史读面可用于交叉核对，受 DRSC 依赖约束。

<details>
<summary>查看原文（26行）</summary>

```text
        if (familyOfCaller(exec) === null) return { items: [], notice: blockNoticeOf(exec) };
        const limit = Math.min(Math.max(args.limit ?? 5, 1), 20);
        // T8.4 读切(spec R7):检索命中走 DRSC 原文 fts,返回文本取 redact=1 脱敏列。
        // 硬依赖无本地回退(l0 本地检索已退役)——collector 缺席/故障显式报错给模型,
        // 与「空结果」口径分清,不抛穿主流程。
        const drsc = stores.drsc;
        if (!drsc) {
          return { items: [], notice: '历史对话检索不可用:DRSC collector 未装配(本地 L0 检索已退役,无回退)。' };
        }
        try {
          const hits = await drsc.search(args.query, limit);
          return {
            items: hits
              .map((h) => ({ h, role: drscRoleOf(h.kind) }))
              .filter((e): e is { h: (typeof hits)[number]; role: 'user' | 'assistant' } => e.role !== undefined)
              .map(({ h, role }) => ({
                session_id: h.session_id,
                role,
                content: h.snippet,
                timestamp: h.time,
              })),
          };
        } catch (err) {
          const detail = err instanceof Error ? err.message : String(err);
          return { items: [], notice: `历史对话检索暂不可用(DRSC collector: ${detail})。` };
        }
```

</details>

#### 缺口

- 无同模型同任务的实际正确率和资源证据。
  **影响**：仅能确认源码上有各项链路，无法由此升级推荐。
  **进一步探讨**：记录完整任务正确性、错误规则、人工时间和额外调用。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
