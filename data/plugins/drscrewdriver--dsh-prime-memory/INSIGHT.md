# dsh-prime-memory

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[a4bdfd3](https://github.com/drscrewdriver/dsh-prime-memory/tree/a4bdfd3dfd403de3b343501ff37cfe186a47788d)

<!-- BEGIN META -->
[![GitHub ★ 61](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=61&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/drscrewdriver/dsh-prime-memory) [![npm 30d 188,401](https://img.shields.io/static/v1?label=npm+30d&message=188%2C401&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-prime-memory) [![最新发布 2026-12-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-prime-memory)
<!-- END META -->

> **功能**：为 DeepSeek Harness 捕获对话、分层蒸馏记忆，并在模型步骤前召回相关线索。

> **亮点**：捕获、持续提炼与模型前置召回构成可追溯链路，已构造的消息需等宿主接受才去重。[Q01](#research-q01) [Q03](#research-q03) 可选 git-common 身份同时读取旧目录键，方便同仓工作树复用约定。[Q04](#research-q04)

> **主要限制**：轮末水位记录先于实际蒸馏，[Q02](#research-q02) 所见中断窗口会使有捕获记录却没有可召回结果。自动注入也不会自动确认版本仍适用，工作区缺席可能进入不过滤路径。[Q04](#research-q04) [Q07](#research-q07)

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
  - [Q01 · 一条约定怎样变成新会话可用的上下文？](#detail-section-11)
  - [Q02 · 捕获水位、排除标记、历史读入口如何影响恢复？](#detail-section-12)
  - [Q03 · 相关召回与常驻注入分别怎样处理重复和压缩？](#detail-section-13)
  - [Q04 · 工作树共享是否会混入别的仓库，旧键怎样处理？](#detail-section-14)
  - [Q05 · 设置变更何时影响远程向量检索？](#detail-section-15)
  - [Q06 · 合并、标签与图性能变更是否改变用户观察？](#detail-section-16)
  - [Q07 · 是否能代替人工交接，用什么对照验证？](#detail-section-17)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：反复重开 DSH 会话的开发者，可把曾确认的仓库测试或协作约定作为继续任务的候选线索。[Q01](#research-q01)

直接维护仓库交接文件能显式选择生效版本，代价是用户或 Agent 每次主动读回。Prime Memory 自动提供上下文候选，在仍需版本核对的任务中减少一次人工搬运。[Q01](#research-q01) [Q07](#research-q07)

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 捕获与分层蒸馏 | 把过去对话沉淀为线索 | 受会话模式、宿主和后台模型影响 |
| 相关召回与常驻注入 | 在模型执行前补入相关约定 | 候选、确认与实际遵循需分别核验 |
| 工作区身份迁移 | 在 opt-in 模式下统一旧目录键 | 默认只显示差异，实写需权限 |
| 远程向量接入 | 使用指定端点建立和查询向量 | 确认实际服务和数据外发范围 |
| 记忆图 | 查看实体和关系 | 大图可能只返回代表样本 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH llm、tools、systemPrompt、connection、webServer | 插件接线需要 | 注册蒸馏、召回、工具及 RPC | 注入条件不齐，功能不完整 |
| 可写数据目录及索引依赖 | 持久捕获和查询需要 | 水位、原子索引、日志和诊断 | 捕获或索引降级 |
| DRSC 收集器 | 历史检索需要 | 提供旧会话历史读面 | 历史查询不可用 |
| 远端或本地向量服务 | 向量和混合方式需要 | 文本嵌入与索引 | 可用检索方式变少 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 启动试用 | 维护者确定独立数据目录、宿主服务和模式 | 可读回配置，识别降级状态 |
| 写入可验证的约定 | 用户在测试会话提交一条明确规则 | 确认捕获、随后 L1 可读 |
| 继续任务 | 在新会话核对工作区、候选和实际注入 | 对照仓库当前版本和实际结果 |
| 退出 | 停止测试环境中的记忆处理，分别核对各存储 | 不再向试用会话注入，已有数据有清单 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 模型、运行时和索引空间用量未知 | 接通宿主和收集器、核对路由与范围 | 向量服务不是所有功能的硬前提 |
| 持续使用 | 背景蒸馏、前台上下文、存储，数量未知 | 推核规则版本、处理误召回 | 外部服务另有文本传输 |
| 失败恢复 | 重嵌和补库可能重复消耗资源 | 查明水位、正文、索引及接受回执 | 场景与时延暂无对照 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 跨会话线索 | 宿主消息 ID 提供可回读的注入依据 | 模型是否遵循当前规则 |
| 同仓共享 | 可选 Git 仓库身份与旧键兼容 | 实际团队数据安全和误命中情况 |
| 图和标签 | 有界标签补齐及代表性图样本 | 真实大库渲染和查询改善量 |

> **思考**：轮末水位记录先于实际蒸馏，[Q02](#research-q02) 所见中断窗口会使有捕获记录却没有可召回结果。自动注入也不会自动确认版本仍适用，工作区缺席可能进入不过滤路径。[Q04](#research-q04) [Q07](#research-q07)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：捕获、持续提炼与模型前置召回构成可追溯链路，已构造的消息需等宿主接受才去重。[Q01](#research-q01) [Q03](#research-q03) 可选 git-common 身份同时读取旧目录键，方便同仓工作树复用约定。[Q04](#research-q04)

回执与捕获水位、向量物理表状态和界面采样分别表达不同事实，便于把异常定位到对应层。仍需要把持久队列交接和旧规则版本纳入验收。[Q02](#research-q02) [Q05](#research-q05) [Q06](#research-q06)

<a id="detail-section-5"></a>

### 1.4 主要限制

轮末水位记录先于实际蒸馏，[Q02](#research-q02) 所见中断窗口会使有捕获记录却没有可召回结果。自动注入也不会自动确认版本仍适用，工作区缺席可能进入不过滤路径。[Q04](#research-q04) [Q07](#research-q07)

<a id="detail-section-6"></a>

### 1.5 使用建议

继续以仓库文档作为执行约定。若试用只用非敏感样例，先确认工作区隔离，分别检查捕获水位、L1 条目、宿主接受回执和任务结果。遇到过时或越范围召回时停止自动注入并检查历史与存储。[Q02](#research-q02) [Q04](#research-q04) [Q07](#research-q07)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

捕获水位、验收回执、工作区身份和远程配置接线有固定源码。团队采用收益与错误减少的假设待验证。

- 已检查：作者 README、包清单、源码路径 README.md、package.json、src/index.ts、src/hooks/capture.ts、src/hooks/recall.ts、src/tools/index.ts、src/hooks/turn-inject-gate.ts、src/hooks/slot-recall.ts、src/hooks/skill-recall.ts、src/util/filelog.ts、src/workspace.ts、src/store/embedding-source.ts、src/store/embedding.ts、src/pipeline/l1.ts、src/pipeline/relabel.ts、src/pipeline/ruminate.ts、src/graph/preview.ts、client/src/tabs/graph-canvas-data.ts、client/src/tabs/GraphCanvas.tsx 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：覆盖固定版本的宿主接线、数据流、工作区和向量策略。未执行真实宿主或外部服务，也未测重启恢复及项目隔离。
- 下一步：试用同一条测试约定的两版，对照自动与人工路径，记录每次生产候选、作用域、实际注入和完成合格任务所需的成本。

**分析版本**

- **仓库**：[drscrewdriver/dsh-prime-memory](https://github.com/drscrewdriver/dsh-prime-memory)
- **版本号**：0.31.1（[固定提交 a4bdfd3](https://github.com/drscrewdriver/dsh-prime-memory/tree/a4bdfd3dfd403de3b343501ff37cfe186a47788d)）
- **版本日期**：2026-12-06（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

待验证的是将规则版本、实际工作区与宿主注入回执合并展示，能减少用户采用旧约定。按 [Q07](#research-q07) 比较人工交接与自动召回；规则误用不降或新增复核成本较高时应保留原交接流程。

试用同一条测试约定的两版，对照自动与人工路径，记录每次生产候选、作用域、实际注入和完成合格任务所需的成本。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 79 | 26079 | — | — | 512408 |
| .mjs | source | 43 | 8866 | 6987 | 1395 | — |
| .js | source | 3 | 1566 | 1261 | 236 | — |
| .tsx | source | 41 | 13665 | 11627 | 1566 | — |
| .ts | source | 218 | 71833 | 50977 | 16796 | — |
| .cjs | source | 3 | 528 | 336 | 170 | — |
| .ts | test | 259 | 49878 | 40689 | 5788 | — |
| .mjs | test | 1 | 200 | 148 | 37 | — |
| .cjs | example | 1 | 132 | 99 | 25 | — |

</details>

**活跃度**

[![Issue 未关闭 7](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=7&color=737b86&logo=github)](https://github.com/drscrewdriver/dsh-prime-memory/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 24](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=24&color=737b86&logo=github)](https://github.com/drscrewdriver/dsh-prime-memory/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 21](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=21&color=737b86&logo=github)](https://github.com/drscrewdriver/dsh-prime-memory/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：反复重开 DSH 会话的开发者能否通过分层记忆重新获取仍有效的仓库约定，并能核对写入、隔离、检索与最终注入？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 一条约定怎样变成新会话可用的上下文？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

维护多个会话的 DSH 开发者会重复查找测试命令、协作方式等仓库约定。该包从宿主会话事件积累文本，经轮末捕获交给后台蒸馏，再经检索选择相关原子记忆。使用者在新会话提问时，宿主调用召回钩子，插件把已选出的一组记忆放在新的用户消息之前，并把注入消息 ID 交给确认机制。模型收到文本的必要条件比「历史里有」更强，它还需要捕获、蒸馏、当轮命中和宿主接收。已知的手工方式是在仓库文件维护约定，再显式读回；插件的实际增量是从已有对话自动提出候选并传到执行上下文。正确性、版本有效性和仓库验收仍由当前源码或文档判断。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:5-9](https://github.com/drscrewdriver/dsh-prime-memory/blob/a4bdfd3dfd403de3b343501ff37cfe186a47788d/README.md#L5-L9)

作者说明分层蒸馏与召回目的

```text
# dsh-prime-memory

**DeepSeek Harness 的分层蒸馏记忆插件：对话在后台自动完成 L0 捕获 → L1 原子记忆 → L2 场景整合 → L3 画像蒸馏，模型每一步前自动把相关记忆注入上下文。**

[English](README.en.md) · [最新发行版](https://github.com/drscrewdriver/dsh-prime-memory/releases/latest) · [反馈问题](https://github.com/drscrewdriver/dsh-prime-memory/issues) · [Português](README.pt.md)
```

**依据 2 · 源码核查**：[package.json:11-34](https://github.com/drscrewdriver/dsh-prime-memory/blob/a4bdfd3dfd403de3b343501ff37cfe186a47788d/package.json#L11-L34)

双端入口与 bundle、DRSC 依赖

<details>
<summary>查看原文（24行）</summary>

```text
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

**依据 3 · 源码核查**：[src/index.ts:103-126](https://github.com/drscrewdriver/dsh-prime-memory/blob/a4bdfd3dfd403de3b343501ff37cfe186a47788d/src/index.ts#L103-L126)

宿主服务注入和应用入口

<details>
<summary>查看原文（24行）</summary>

```text
export const inject = ['llm', 'tools', 'systemPrompt', 'connection', 'webServer'];

/**
 * 插件配置 schema。导出名必须是 `Config`——cordis 运行时只读 plugin.Config
 * (Standard Schema 接口)做校验与默认值填充;导出 `schema` 会被静默忽略,
 * 导致 config 里嵌套对象为 undefined、apply 抛错、fiber FAILED 拖垮宿主启动。
 */
export const Config = memorySchema;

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
```

</details>

**依据 4 · 源码核查**：[src/index.ts:901-916](https://github.com/drscrewdriver/dsh-prime-memory/blob/a4bdfd3dfd403de3b343501ff37cfe186a47788d/src/index.ts#L901-L916)

注册相关召回和常驻注入

<details>
<summary>查看原文（16行）</summary>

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
```

</details>

**依据 5 · 源码核查**：[src/hooks/capture.ts:181-203](https://github.com/drscrewdriver/dsh-prime-memory/blob/a4bdfd3dfd403de3b343501ff37cfe186a47788d/src/hooks/capture.ts#L181-L203)

轮末把有条件捕获交给蒸馏

<details>
<summary>查看原文（23行）</summary>

```text
        if (messages.length > 0) {
          const roles = messages.reduce<Record<string, number>>((acc, m) => {
            acc[m.role] = (acc[m.role] ?? 0) + 1;
            return acc;
          }, {});
          // 轮末档位生效(中途切档:本轮按 turn/end 时的档位蒸馏)
          const mode = modes.get(sid);
          if (mode === 'off' || isExcluded(sid)) {
            logger.info(
              `[memory] turn=${turn} 结束时档位为关闭/已持久排除,本轮不落盘不蒸馏(session=${sid},excluded=${isExcluded(sid)})`,
            );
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
```

</details>

**依据 6 · 源码核查**：[src/hooks/recall.ts:717-736](https://github.com/drscrewdriver/dsh-prime-memory/blob/a4bdfd3dfd403de3b343501ff37cfe186a47788d/src/hooks/recall.ts#L717-L736)

召回消息登记、追踪分别有明确状态

<details>
<summary>查看原文（20行）</summary>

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
```

</details>

**依据 7 · 源码核查**：[src/hooks/recall.ts:745-754](https://github.com/drscrewdriver/dsh-prime-memory/blob/a4bdfd3dfd403de3b343501ff37cfe186a47788d/src/hooks/recall.ts#L745-L754)

记账之后才将候选放入执行上下文

<details>
<summary>查看原文（10行）</summary>

```text
          stores.recalled?.add(sessionKey, injectedHits.map((h) => h.id), injection.id, laneById);
          // 入账在成功构造注入消息之后、返回 enter 之前——任何前置抛错路径账目零扰动
          const led = ledgerFor(payload.agent.id);
          recordRecallInjection(led, text.length);
          occupancyStore.save(payload.agent.id, led);
          // 注入消息排在用户新消息之前(原版 prepend 语义:先线索后问题)
          return { kind: 'enter', messages: [injection, ...decision.messages] };
        } catch (err) {
          logger.warn(`[memory] 召回注入失败(跳过本轮): ${errDetail(err)}`);
          return decision;
```

</details>

#### 缺口

- 从合格仓库任务回溯的成功率未测。
  **影响**：不能把有注入记录等同于模型按最新约定完成测试。
  **进一步探讨**：隔离配置运行两个会话，对比仓库文档与当轮模型实际采用的命令。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 捕获水位、排除标记、历史读入口如何影响恢复？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

轮末捕获先读会话档位，关闭或持久排除会跳过当前轮。通常路径先同步登记捕获水位再把正文交给 runner；本地旧 L0 正文表已经退出，原历史由 DRSC 提供。因此水位可能早于蒸馏落盘。恢复从宿主日志读回合，已有水位的整轮跳过，避免重复的代价是进程恰在两步之间中断时会漏蒸馏。没有可写存储时 apply 不登记捕获；缺 DRSC 时工具给出不可用说明，区别于空的搜索结果。日常捕获会尝试脱敏，但是配置可关闭，脱敏异常也会继续处理，不能将这条链视为完整数据保护。排除标识针对插件自身的处理范围，既有历史与其他宿主写入要独立核对。

#### 证据与依据

**依据 1 · 源码核查**：[src/hooks/capture.ts:33-43](https://github.com/drscrewdriver/dsh-prime-memory/blob/a4bdfd3dfd403de3b343501ff37cfe186a47788d/src/hooks/capture.ts#L33-L43)

脱敏失败及显式关闭分支

<details>
<summary>查看原文（11行）</summary>

```text
function redactContent(content: string, cfg: MemoryConfig, logger: MemoryLogger): string {
  if (cfg.capture?.redactSecrets === false) return content;
  try {
    return redactSecrets(content).text;
  } catch (err) {
    if (!redactWarnedOnce) {
      redactWarnedOnce = true;
      logger.warn(`[memory] 脱敏失败,本轮放行原文(一次性提示): ${err instanceof Error ? err.message : String(err)}`);
    }
    return content;
  }
```

</details>

**依据 2 · 源码核查**：[src/hooks/capture.ts:128-145](https://github.com/drscrewdriver/dsh-prime-memory/blob/a4bdfd3dfd403de3b343501ff37cfe186a47788d/src/hooks/capture.ts#L128-L145)

本地历史减少为水位，正文走收集器投影

<details>
<summary>查看原文（18行）</summary>

```text
  const startFloor = Date.now();
  const buffers = new CaptureBuffers();
  // task_8 一次性提示标记:宿主读日志服务不可得时只提示一次(防每次 resume 刷屏)
  let warnedRecoveryUnavailable = false;
  // T8.4 写停(drsc-redact-memory-wiring R6):l0 正文三表(l0_conversations/l0_fts/
  // l0_vec)与 JSONL 事实源一并退役——历史读面由 DRSC 投影供给,本地只剩水位表
  // 做 §A 恢复幂等自检。蒸馏直传不经 DRSC(capture 单点脱敏照旧)。
  // 水位登记是同步 SQLite 写,事件循环天然串行,无需再排队。
  const settleTurn = (sid: string, turn: number, messages: ConversationMessage[]): void => {
    watermark.record(sid, turn, lastStepOf(messages));
  };

  /**
   * 持久排除判定(防御式:测试替身可能只实现 get())。
   * 缺席 isExcluded ⇒ 视为不排除,与旧行为逐字节一致。
   */
  const isExcluded = (sessionId: string): boolean =>
    typeof (modes as { isExcluded?: (id: string) => boolean }).isExcluded === 'function'
```

</details>

**依据 3 · 源码核查**：[src/hooks/capture.ts:181-203](https://github.com/drscrewdriver/dsh-prime-memory/blob/a4bdfd3dfd403de3b343501ff37cfe186a47788d/src/hooks/capture.ts#L181-L203)

排除门、先登记再入队的明确顺序

<details>
<summary>查看原文（23行）</summary>

```text
        if (messages.length > 0) {
          const roles = messages.reduce<Record<string, number>>((acc, m) => {
            acc[m.role] = (acc[m.role] ?? 0) + 1;
            return acc;
          }, {});
          // 轮末档位生效(中途切档:本轮按 turn/end 时的档位蒸馏)
          const mode = modes.get(sid);
          if (mode === 'off' || isExcluded(sid)) {
            logger.info(
              `[memory] turn=${turn} 结束时档位为关闭/已持久排除,本轮不落盘不蒸馏(session=${sid},excluded=${isExcluded(sid)})`,
            );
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
```

</details>

**依据 4 · 源码核查**：[src/hooks/capture.ts:249-267](https://github.com/drscrewdriver/dsh-prime-memory/blob/a4bdfd3dfd403de3b343501ff37cfe186a47788d/src/hooks/capture.ts#L249-L267)

恢复按水位跳过已登记回合

<details>
<summary>查看原文（19行）</summary>

```text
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
```

</details>

**依据 5 · 源码核查**：[src/index.ts:730-738](https://github.com/drscrewdriver/dsh-prime-memory/blob/a4bdfd3dfd403de3b343501ff37cfe186a47788d/src/index.ts#L730-L738)

写入空间不可用时省略捕获初始化

```text
  const ruminate =
    storageOk && !db.isDegraded() && ruminateFile
      ? new RuminateController(ctx, config, runner, stores, logger, live, ruminateFile, roomRegistry, modes)
      : undefined;

  let flushL0: (() => Promise<void>) | undefined;
  if (storageOk) {
    flushL0 = registerCapture(ctx, config, runner, db.l0Watermark, logger, live, modes);
  }
```

**依据 6 · 源码核查**：[src/tools/index.ts:683-708](https://github.com/drscrewdriver/dsh-prime-memory/blob/a4bdfd3dfd403de3b343501ff37cfe186a47788d/src/tools/index.ts#L683-L708)

历史检索在 DRSC 缺失和异常时显式提示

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

- 未测进程在状态窗口中被中断的实际数据。
  **影响**：不能认为每条有水位的消息都已形成可召回记忆。
  **进一步探讨**：对非敏感样例做有界异常演练，对照源事件、水位、历史查询及 L1 是否真正形成。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 相关召回与常驻注入分别怎样处理重复和压缩？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

相关召回构造消息后登记 pending，只在宿主日志中出现同一消息 ID 才确认去重，取消或覆盖的回执不能压过下一回合。常驻槽位和技能轨使用各自 gate，登记到 agent 与回合；回合非法时放行，有限缓存超过容量淘汰，故旧宿主也能退回之前行为。压缩成功会作废对应会话登记，允许重新补上被压出上下文的约定。投影、使用统计与宿主确认通过不同路径产生，应分别检查是否来自候选还是实际接受。宿主服务重启还会重跑 apply，日志句柄以 effect 释放定时器及退出监听，尾部冲刷只负责诊断日志，不能据其重建完整审计。

#### 证据与依据

**依据 1 · 源码核查**：[src/hooks/recall.ts:719-735](https://github.com/drscrewdriver/dsh-prime-memory/blob/a4bdfd3dfd403de3b343501ff37cfe186a47788d/src/hooks/recall.ts#L719-L735)

相关召回登记 pending 及统计范围

<details>
<summary>查看原文（17行）</summary>

```text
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
```

</details>

**依据 2 · 源码核查**：[src/hooks/turn-inject-gate.ts:26-59](https://github.com/drscrewdriver/dsh-prime-memory/blob/a4bdfd3dfd403de3b343501ff37cfe186a47788d/src/hooks/turn-inject-gate.ts#L26-L59)

回合去重、有限缓存及会话作废

<details>
<summary>查看原文（34行）</summary>

```text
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
  }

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
```

</details>

**依据 3 · 源码核查**：[src/hooks/slot-recall.ts:88-121](https://github.com/drscrewdriver/dsh-prime-memory/blob/a4bdfd3dfd403de3b343501ff37cfe186a47788d/src/hooks/slot-recall.ts#L88-L121)

槽位在压缩成功后作废并独立 claim

<details>
<summary>查看原文（34行）</summary>

```text

  // 压缩完成(无 error)→ 上下文已被摘要替换,模型手里没有那份槽位文本了:
  // 作废记账,允许同回合重注。判定与 recall.ts 的 PostCompactionTracker 同源。
  ctx.on('session/event', (session, event) => {
    if (event.type !== 'compaction/end' || event.data?.error) return;
    const sid = String(session.id ?? session);
    if (gate.invalidateSession(sid) > 0) {
      logger.debug?.(`[memory] 压缩完成:作废槽位注入记账,同回合可重注(session=${sid})`);
    }
  });
  // 清空/压缩重建的 agent:记账整体复位(resume/startup 不重置——历史仍在,模型还持有)。
  ctx.on('agent/created', (payload) => {
    if (payload.source === 'compact' || payload.source === 'clear') gate.reset(payload.agent.id);
    return undefined;
  });

  ctx.on(
    'agent/pre-step',
    async (payload, next) => {
      const decision = await next();
      if (decision.kind === 'reject' || (payload.signal && payload.signal.aborted)) return decision;
      if (!cfg.slots.enabled) return decision;
      try {
        // validUntil 机械清算(纯比较,不触发任何 LLM):每次注入前先过期到期条目,
        // 否则 `validUntil` 只是装饰——过期槽位会一直常驻注入。无到期条目时零写盘。
        // 注意:清算留在**每步**路径上(不是每回合),否则同回合内到期的槽位会因去重继续生效。
        await slots.expireDue();
        // 先判"有没有可注入内容",再扣额度:空槽位回合不该白烧掉本回合的注入机会。
        const hit = pick();
        if (!hit) return decision;
        if (!gate.claim(payload.agent.id, payload.turn, sessionOf(payload.agent))) return decision;
        const injection = createUserMessage({
          content: [{ type: 'text', text: hit.text }],
          // v4 producer-owned kind(宿主 ≥0.1.7-rc.1);form 沿用 'recall' 分组
```

</details>

**依据 4 · 源码核查**：[src/hooks/skill-recall.ts:94-122](https://github.com/drscrewdriver/dsh-prime-memory/blob/a4bdfd3dfd403de3b343501ff37cfe186a47788d/src/hooks/skill-recall.ts#L94-L122)

技能轨使用自己的回合门控

<details>
<summary>查看原文（29行）</summary>

```text

  const buildInjection = (): string | null => pick()?.text ?? null;

  // 压缩完成(无 error)/清空 → 注入内容已不在模型上下文里:作废记账,允许同回合重注。
  ctx.on('session/event', (session, event) => {
    if (event.type !== 'compaction/end' || event.data?.error) return;
    const sid = String(session.id ?? session);
    if (gate.invalidateSession(sid) > 0) {
      logger.debug?.(`[memory] 压缩完成:作废技能注入记账,同回合可重注(session=${sid})`);
    }
  });
  ctx.on('agent/created', (payload) => {
    if (payload.source === 'compact' || payload.source === 'clear') gate.reset(payload.agent.id);
    return undefined;
  });

  ctx.on('agent/pre-step', async (payload, next) => {
    const decision = await next();
    if (decision.kind === 'reject' || (payload.signal && payload.signal.aborted)) return decision;
    if (!on() || !cfg.skills.inject) return decision;
    try {
      // 闲置归档留在**每步**路径(廉价、幂等):同回合内到期的技能不该因去重继续常驻。
      await skills.archiveDue(Date.now(), cfg.skills.idleArchiveDays);
      // 先判"有没有可注入内容",再扣额度:无技能回合不烧本回合的注入机会。
      const hit = pick();
      if (!hit) return decision;
      if (!gate.claim(payload.agent.id, payload.turn, sessionOf(payload.agent))) return decision;
      const injection = createUserMessage({
        content: [{ type: 'text', text: hit.text }],
```

</details>

**依据 5 · 源码核查**：[src/index.ts:120-126](https://github.com/drscrewdriver/dsh-prime-memory/blob/a4bdfd3dfd403de3b343501ff37cfe186a47788d/src/index.ts#L120-L126)

宿主重启时日志句柄受 effect 管理

```text
  const dataDir = resolveDataDir(config);
  // dsh 宿主无持久化日志,镜像 info+ 到数据目录 memory.log 供蒸馏问题诊断
  const fileLogger = withFileLog(dataDir, logger);
  logger = fileLogger;
  // webServer/tools 等注入服务重启会让 Cordis 重跑 apply:不登记逆的话,
  // 每跑一次就多留一个 beforeExit 监听器 + 一个 500ms 定时器(issue #51)。
  ctx.effect(() => () => fileLogger.close());
```

**依据 6 · 源码核查**：[src/util/filelog.ts:107-115](https://github.com/drscrewdriver/dsh-prime-memory/blob/a4bdfd3dfd403de3b343501ff37cfe186a47788d/src/util/filelog.ts#L107-L115)

关闭句柄清理周期工作和退出监听

```text
     */
    close: () => {
      clearInterval(timer);
      process.off('beforeExit', onBeforeExit);
      flushNow();
    },
    debug: (m) => logger.debug?.(m),
    info: (m) => {
      logger.info(m);
```

#### 缺口

- 目标宿主不同取消和压缩顺序下的回执覆盖未测。
  **影响**：无法保证所有宿主版本都没有同轮重复或遗漏。
  **进一步探讨**：记录普通、取消和压缩三种路径下的构造、消息 ID、宿主持久化和当轮实际上下文。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 工作树共享是否会混入别的仓库，旧键怎样处理？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

选择 work 记忆按 workspace 过滤时，可把 cwd 键改成 git-common。默认 cwd 路径仍从会话头读取并归一；新档读取实际工作目录后根据本地 Git 元数据归并同仓工作树。旧目录键可按仓库身份进入别名集合，因此试用新键无需先批量改库。无法识别的目录回到归一 cwd，已删除的旧目录不能加入别名；没有 cwd 或禁用 scope 过滤时返回 undefined，会进入不过滤分支，不能以工作区标签充当权限边界。迁移工具默认只展示映射，实际写入需要显式请求和 mutate 权限，保留原键并以事务提交。相对人工分项目记约定，这适合主仓和工作树共享项目规则，分支特有规则仍需明确版本并校验。

#### 证据与依据

**依据 1 · 源码核查**：[src/workspace.ts:105-149](https://github.com/drscrewdriver/dsh-prime-memory/blob/a4bdfd3dfd403de3b343501ff37cfe186a47788d/src/workspace.ts#L105-L149)

身份选择、回退及无过滤条件

<details>
<summary>查看原文（45行）</summary>

```text
function applyRepoIdentity(cwdNorm: string | undefined, identity: unknown): string | undefined {
  if (cwdNorm === undefined) return undefined;
  if (normWorkspaceIdentity(identity) !== 'git-common') return cwdNorm;
  const resolved = resolveRepoIdentity(cwdNorm);
  if (resolved.kind === 'git') {
    // 同源再归一次:common dir 来自 git 写的字面量,拼写可能与 cwd 不同(findings 风险条 3),
    // 必须过同一个归一分母才能与既有键对得上。
    return normalizeWorkspacePath(resolved.root) ?? cwdNorm;
  }
  return cwdNorm;
}

/**
 * 从工具执行上下文取当前工作区标识。取不到 → `undefined`(**不隔离**)。
 *
 * 这是 §E 唯一从宿主读工作区的入口——所有调用点共用它,免得某处自己拼
 * `exec.agent.session.header.cwd` 而漏掉归一(那会让两个拼写不同的同一目录
 * 各写各的归属)。
 *
 * `opts` 缺席 = 0.29.13 原路(header.cwd + 归一);`opts.identity='git-common'`
 * 时先经 `currentCwdOf` 取当前目录,再按仓库根归并(issue #52)。
 * `cwd` 档即使传了 opts 也**不碰服务**——需求 5「默认部署零漂移」优先于接线表的
 * 取序描述(移动后陈旧属新轴要修的问题,旧轴行为不动)。
 */
export function workspaceIdOf(exec: unknown, opts?: WorkspaceIdOptions): string | undefined {
  const session = (exec as WorkspaceExecLike | undefined)?.agent?.session;
  const useService = opts !== undefined && normWorkspaceIdentity(opts.identity) === 'git-common';
  const cwd = useService
    ? currentCwdOf(opts?.ctx, session)
    : session?.header?.cwd;
  return applyRepoIdentity(normalizeWorkspacePath(cwd), opts?.identity);
}

/**
 * §E 统一的「要不要过滤」判据:配置归一后**不是** `workspace` 时返回 `undefined`,
 * 调用方把它原样传给 `L1SearchOptions.workspaceId` → 走"不过滤"分支。
 *
 * 把判断收在这**一个**函数里,是为了让**零漂移成为结构性保证**:
 * 既有部署(`scope='global'`)在任何调用点都**不可能**意外传进一个工作区标识。
 * 若让每个调用点自己去读 `cfg.scope`,迟早有一处漏判——而漏判的表现是
 * "某条路径悄悄不做隔离",不会有任何报错。
 */
export function scopeFilterOf(cfgScope: unknown, exec: unknown, opts?: WorkspaceIdOptions): string | undefined {
  if (normScope(cfgScope) !== 'workspace') return undefined;
  return workspaceIdOf(exec, opts);
```

</details>

**依据 2 · 源码核查**：[src/workspace.ts:179-198](https://github.com/drscrewdriver/dsh-prime-memory/blob/a4bdfd3dfd403de3b343501ff37cfe186a47788d/src/workspace.ts#L179-L198)

兼容已存在且身份可解析的旧目录键

<details>
<summary>查看原文（20行）</summary>

```text
 * 读侧双键的派生器(spec §存量迁移):从库中已有的 `workspace_id` 全集里挑出
 * 「与 `want`(某仓库根键)同仓的 legacy cwd 键」——迁移前按 cwd 写入的记录在
 * 切到 `git-common` 后仍能召回,而不是静默分裂。
 *
 * 纯函数(键计算交给调用方持有的 distinct 查询),容量上限由调用侧钳。
 * 已删除的目录解析不出仓库身份 → 不进别名集(宁缺勿猜,方向同 workspace-relink)。
 */
export function legacyWorkspaceKeysFor(distinctKeys: readonly string[], want: string): string[] {
  const out: string[] = [];
  for (const k of distinctKeys) {
    if (typeof k !== 'string' || k === '' || k === want) continue;
    try {
      const resolved = resolveRepoIdentity(k);
      if (resolved.kind !== 'git') continue;
      if (normalizeWorkspacePath(resolved.root) === want) out.push(k);
    } catch {
      // 单个键解析异常不影响其余别名(回落计数已在 resolve 内部) 
    }
  }
  return out;
```

</details>

**依据 3 · 源码核查**：[src/tools/index.ts:582-593](https://github.com/drscrewdriver/dsh-prime-memory/blob/a4bdfd3dfd403de3b343501ff37cfe186a47788d/src/tools/index.ts#L582-L593)

迁移入口、默认 dry-run 和权限说明

<details>
<summary>查看原文（12行）</summary>

```text
  // ── memory_migrate_workspace_identity(issue #52 task_8:存量身份键迁移,默认 dry-run) ──
  // 旧值留 metadata_json.migrated_from;回滚走事务(单批全退);读侧双键已保召回,
  // 本命令只把兼容期收敛掉——不跑也不会静默分裂(spec §存量迁移)。
  reg('mutate', () => ctx.tools.register(
    defineTool({
      name: 'memory_migrate_workspace_identity',
      description:
        '把历史按目录写入的 workspace_id 键迁移到 git 仓库根键(配合配置 workspaceIdentity="git-common" 使用)。' +
        '缺省只干跑:返「旧键 → 新键 → 条数」映射表、迁移前 user_version 快照与保持原样的键清单;' +
        'apply="true" 才写库(高权限;单事务批写,旧值留存于 metadata_json.migrated_from,中途失败整批回退)。',
      parameters: {
        apply: { type: 'string', description: '缺省 "false"(干跑,零写入);"true" 才实际写库(需高权限模式开启)' },
```

</details>

**依据 4 · 源码核查**：[src/tools/index.ts:618-648](https://github.com/drscrewdriver/dsh-prime-memory/blob/a4bdfd3dfd403de3b343501ff37cfe186a47788d/src/tools/index.ts#L618-L648)

实际执行分支与迁移处理

<details>
<summary>查看原文（31行）</summary>

```text
      execute: async (args) => {
        const apply = String(args.apply ?? 'false').toLowerCase() === 'true';
        if (apply && !live.get().memoryMutate) return { notice: MUTATE_OFF_NOTICE, mappings: [], migrated: 0 };
        try {
          const report = await migrateWorkspaceIdentity({
            l1: stores.l1,
            apply,
            dbPath: path.join(resolveDataDir(cfg), 'memory.db'),
            logger,
          });
          const lines = report.mappings.slice(0, 20).map((m) => `- ${m.from} → ${m.to}(${m.count} 条)`);
          const notice =
            `${report.dryRun ? '[干跑]' : '[已落库]'}映射 ${report.mappings.length} 组(覆盖 ${report.toMigrate} 条)` +
            `，保持原样 ${report.unmapped.length} 键${report.dryRun ? '' : `，实写 ${report.migrated} 条`}。` +
            `迁移前 user_version=${report.userVersion}，库文件 ${report.dbPath}——建议先备份再 apply。` +
            (report.mappings.length > 0 ? `\n${lines.join('\n')}${report.mappings.length > 20 ? `\n…共 ${report.mappings.length} 组` : ''}` : '') +
            (report.dryRun && report.mappings.length > 0 ? '\n确认无误后以 apply="true" 重跑。' : '');
          return {
            notice,
            mappings: report.mappings.slice(0, 50),
            migrated: report.migrated,
          };
        } catch (err) {
          return { notice: `迁移失败: ${err instanceof Error ? err.message : String(err)}`, mappings: [], migrated: 0 };
        }
      },
    }),
  ));

  // ── conversation_search: L0 原始对话 ──
  ctx.tools.register(
```

</details>

#### 缺口

- 真实团队的数据目录拓扑和无 cwd 分支未实测。
  **影响**：同仓共享功能无法替代跨用户的访问边界。
  **进一步探讨**：用同仓两工作树及一个独立仓验证候选集合，另放一个无目录会话确认默认行为。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 设置变更何时影响远程向量检索？

**研究主题**：依赖、兼容与流程、功能与机制、效果与总成本

#### 完整回答

初始化从生效配置选择向量服务，运行时管理器也从 live 的生效配置读取远端档可选情况和回显。选择远程后才根据当前模型、端点、维度和 inputType 构造新服务。这把设置状态和真正接入向量服务分开；单看远程选项点亮只能说明参数条件齐备。请求把受长度约束的文本送到管理者配置的端点，inputType 非空才带对应字段，在这个实现中它是服务设置值，尚不能假设每一次查询与索引分别自动切换类型。切换服务后 provider 信息变化可触发向量表变动与重嵌，改设后需检查实际服务和索引，不能只看回显。前台检索超时预算、后台补齐以及外部流量均可能改变采用成本。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:204-216](https://github.com/drscrewdriver/dsh-prime-memory/blob/a4bdfd3dfd403de3b343501ff37cfe186a47788d/src/index.ts#L204-L216)

启动读实时生效配置

<details>
<summary>查看原文（13行）</summary>

```text
    try {
      await sourceStore.init();
      // 初始解析读**生效配置**（#62）：设置页写入的 embedRemote* 经 live 覆盖后，
      // 重启也要第一次就拿到远程端点，否则日志永远是「embedding 未启用、按 keyword 检索」。
      initial = await resolveInitialEmbedding(effectiveCfg(config, live), sourceStore, downloader, makeLocalService, logger);
    } catch (err) {
      logger.warn(`[memory] 嵌入源初始解析失败(降级纯 FTS): ${errDetail(err)}`);
    }
  }
  /** meta 写入永远用当前目标(杜绝启动期闭包里的陈旧 providerInfo 腐蚀 embedding_meta)。 */
  const currentProviderInfo = (): EmbeddingProviderInfo | undefined =>
    embedManagerRef?.currentProviderInfo() ?? initial.providerInfo;

```

</details>

**依据 2 · 源码核查**：[src/index.ts:613-624](https://github.com/drscrewdriver/dsh-prime-memory/blob/a4bdfd3dfd403de3b343501ff37cfe186a47788d/src/index.ts#L613-L624)

管理器消费实时设置

<details>
<summary>查看原文（12行）</summary>

```text
  const embedManager =
    storageOk && !db.isDegraded()
      ? new EmbeddingManager({
          dataDir,
          cfg: config,
          // #62：把生效配置读取器接上——此前 getEff 只有声明无赋值，eff() 恒回退静态 cfg，
          // 设置页写的 embedRemote* 永远进不了 snapshot/remoteCeiling（「远程」档恒灰）。
          getEff: () => effectiveCfg(config, live),
          db,
          l1: stores.l1,
          sourceStore,
          installer,
```

</details>

**依据 3 · 源码核查**：[src/store/embedding-source.ts:503-517](https://github.com/drscrewdriver/dsh-prime-memory/blob/a4bdfd3dfd403de3b343501ff37cfe186a47788d/src/store/embedding-source.ts#L503-L517)

选择远程时才创建对应实例

<details>
<summary>查看原文（15行）</summary>

```text
      } else if (next.source === 'remote') {
        this.applyPhase = 'switching';
        const re = this.eff().embedding;
        svc = new RemoteEmbeddingService({
          baseUrl: re.baseUrl,
          apiKey: re.apiKey,
          model: re.model,
          dimensions: re.dimensions,
          maxInputChars: re.maxInputChars,
          timeoutMs: re.timeoutMs,
          // #62:活切远程时把生效配置里的 input_type 一并带进请求面
          inputType: re.inputType,
          logger: this.deps.logger,
        });
        providerInfo = svc.getProviderInfo();
```

</details>

**依据 4 · 源码核查**：[src/store/embedding-source.ts:540-555](https://github.com/drscrewdriver/dsh-prime-memory/blob/a4bdfd3dfd403de3b343501ff37cfe186a47788d/src/store/embedding-source.ts#L540-L555)

provider 信息驱动向量表切换和重建状态

<details>
<summary>查看原文（16行）</summary>

```text
      // 换服务 + 换表(providerInfo 变化 → drop 向量表按新维度重建)
      let needsReindex = false;
      if (providerInfo) {
        const swap = this.deps.db.swapProvider(providerInfo);
        if (!swap.ok) throw new Error(swap.error ?? '切换向量引擎失败');
        needsReindex = swap.needsReindex;
        // 物理表在 swap 成功那一刻已是新维度——meta 立即跟上(即使后续重嵌被取消/
        // 部分失败):meta 的语义是"物理表现状",缺失行由 backfill 按 missing 计数补,
        // 不依赖 meta。拖着不写会把"meta=旧 provider"留给下次比对埋雷。
        this.deps.db.markEmbeddingSynced(providerInfo);
        this.currentInfo = providerInfo;
      }
      const oldLocal = this.localSvc;
      this.localSvc = next.source === 'local' ? (svc as LocalEmbeddingService) : null;
      this.current = svc;
      this.deps.l1.setEmbeddingService(svc);
```

</details>

**依据 5 · 源码核查**：[src/store/embedding-source.ts:664-677](https://github.com/drscrewdriver/dsh-prime-memory/blob/a4bdfd3dfd403de3b343501ff37cfe186a47788d/src/store/embedding-source.ts#L664-L677)

面板读回后的值和配置上限

<details>
<summary>查看原文（14行）</summary>

```text
    const state = this.sourceStore.get();
    const effE = this.eff().embedding;
    return {
      source: state.source,
      activeModel: state.activeModel,
      ceilings: { remote: remoteCeiling(this.eff()), local: this.deps.cfg.embedding.allowLocalModels },
      remote: {
        baseURL: effE.baseUrl ?? '',
        model: effE.model ?? '',
        dimensions: effE.dimensions ?? 0,
        // #62:生效值回显（旧部署配置无此键 = '' = 不发送）
        inputType: effE.inputType ?? '',
        // API key:生效(运行时覆盖 ? 静态配置)非空即视为已配置——明文不回传
        apiKeySet: Boolean(effE.apiKey),
```

</details>

**依据 6 · 源码核查**：[src/store/embedding.ts:169-187](https://github.com/drscrewdriver/dsh-prime-memory/blob/a4bdfd3dfd403de3b343501ff37cfe186a47788d/src/store/embedding.ts#L169-L187)

实际远程请求、可选 input_type 和超时限制

<details>
<summary>查看原文（19行）</summary>

```text
  private async callOnce(texts: string[], callOpts?: EmbedCallOptions): Promise<Float32Array[]> {
    const input = texts.map((t) => t.slice(0, this.opts.maxInputChars));
    const base = this.opts.baseUrl.replace(/\/+$/, '');
    // 内层钳制只缩短不放大:召回路径传短超时,给 FTS 降级留时间
    const timeoutMs = Math.min(this.opts.timeoutMs, callOpts?.timeoutMs ?? this.opts.timeoutMs);
    const headers: Record<string, string> = { 'content-type': 'application/json' };
    // 免 key 自托管不设鉴权头(空 Bearer 会被部分服务拒绝)
    if (this.opts.apiKey) headers.authorization = `Bearer ${this.opts.apiKey}`;
    const res = await fetch(`${base}/embeddings`, {
      method: 'POST',
      headers,
      // #62:inputType 空值不发送——保持存量请求体逐字不变(零漂移)
      body: JSON.stringify({
        model: this.opts.model,
        input,
        ...(this.opts.inputType ? { input_type: this.opts.inputType } : {}),
      }),
      signal: AbortSignal.timeout(timeoutMs),
    });
```

</details>

#### 缺口

- 未验证任何目标端点对 input_type 的接纳和同库检索质量。
  **影响**：回显正确不足以担保外部请求或重建后的召回效果。
  **进一步探讨**：在隔离库和可控端点分别回读设置、统计请求以及端到端有效命中和耗时。

<a id="research-q06"></a>

<a id="detail-section-16"></a>

### Q06 · 合并、标签与图性能变更是否改变用户观察？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

重复合并先选择可能继承的外部键，再查询是否仍有占用者；软退场行仍在，检测到占用时合并产物不继承该锚。这样保留导入幂等参照，并减少合并进入已有键冲突的路径，不能据此说所有写入冲突消失。分类标注还独立收集已有 hall 但缺标签的记录，受开关与每轮预算控制，轻量刷新也发起有界孤儿预标记。2D 图在大库倾向选邻域，完整图达到上限会按节点重要性选代表样本；力导动画关闭后仍有同步布局计算。界面未画出的边和节点不能作为数据丢失证据。用户应区分原始记录、标签或图派生指标以及模型是否使用该条。

#### 证据与依据

**依据 1 · 源码核查**：[src/pipeline/l1.ts:889-917](https://github.com/drscrewdriver/dsh-prime-memory/blob/a4bdfd3dfd403de3b343501ff37cfe186a47788d/src/pipeline/l1.ts#L889-L917)

合并前检查外键占用并区分日志

<details>
<summary>查看原文（29行）</summary>

```text
    const inheritedName = targetRecords.find((r) => typeof r.name === 'string' && r.name.length > 0)?.name;
    // extKey 不能无条件继承（#61）：retire 是软删，target 行与它的 ext_key 都还在表内，
    // 部分唯一索引 l1_records_ext_key_uidx 对退场行同样生效 → 合并产物同键插入必然撞
    // 索引、整批回滚（真机 90 连撞）。口径与 `tools/index.ts`「extKey 不随血缘走」同源：
    // 锚点留在原记录，幂等预检 findIdByExtKey 不筛退场态，同一 (来源, 稳定身份) 重导照样被挡住。
    const candidateExtKey = targetRecords.find((r) => typeof r.extKey === 'string' && r.extKey.length > 0)?.extKey;
    const extKeyOwner = candidateExtKey === undefined ? undefined : store.findIdByExtKey(candidateExtKey);
    const inheritedExtKey = candidateExtKey !== undefined && extKeyOwner === undefined ? candidateExtKey : undefined;
    const axes = mergeAxes(m.metadata, targetRecords.map((r) => r.metadata));
    // 名字优先继承（保持文件身份连续）；没得继承就留空，由写库前的起名器按**合并后的正文**分。
    // 继承来的名字如果已被库里另一条占着（典型：本轮正要退场的那条旧记录），
    // `assignMissingNames` 会把它重命到一个带后缀的变体——不能直接写，写了就是撞唯一索引、
    // 整条合并产物丢进不了检索库。
    const mergedName = inheritedName;
    // 丢东西必须说话：静默合并是这一整期要结的账。#61 后锚点可能因占用而不继承，
    // 三态日志写明原因与占用者，不得再声称「已继承」一个实际没继承的锚点。
    for (const note of axes.notes) {
      logger.info(`[memory] merge 轴冲突(${m.record_id} ← ${targets.join(',')}): ${note}`);
    }
    const extKeyNote = candidateExtKey === undefined
      ? '(无)'
      : inheritedExtKey !== undefined
        ? inheritedExtKey
        : `(被 ${extKeyOwner ?? '?'} 占用，未继承)`;
    logger.info(
      `[memory] merge 传播身份(${m.record_id} ← ${targets.length} 条): `
      + `name=${mergedName ?? '(本轮没继承到，由起名器分配)'} extKey=${extKeyNote} `
      + `tags=${Array.isArray(axes.metadata.tags) ? (axes.metadata.tags as unknown[]).length : 0}`,
    );
```

</details>

**依据 2 · 源码核查**：[src/pipeline/relabel.ts:165-191](https://github.com/drscrewdriver/dsh-prime-memory/blob/a4bdfd3dfd403de3b343501ff37cfe186a47788d/src/pipeline/relabel.ts#L165-L191)

标签队列不和 wing 回填共用完成判据

<details>
<summary>查看原文（27行）</summary>

```text
      }

      // tags 队列:wing 已合法但尚未产出涌现标签的记录。
      // 与 wing 队列**平行**采集——不能挂在「本轮刚补上 wing」上,否则库内 wing 补齐后终生空转。
      const tagsNow = meta.tags;
      const hasTags = Array.isArray(tagsNow) && tagsNow.length > 0;
      if (typeof after === 'string' && after !== '' && !hasTags) {
        if (!needTagSeen.has(r.id)) {
          needTagSeen.add(r.id);
          needTagIds.push(r.id);
        }
      }
    }
    scanned += page.length;
    offset += PAGE;
    opts.progress?.(`标注校验:机械巡检 ${scanned}/${total} 条`, scanned, total, '机械巡检');
    await yieldLoop(); // 每批让位:面板状态 RPC 优先于后台巡检
  }
  stats.checked = scanned;

  // ── LLM 重标定(有界;hall.enabled 关闭则跳过两段) ──
  const wingEnabled = normWingEnabled(cfg.hall?.enabled);
  // 总闸只看 band 级开关:两条 LLM 段共用同一个「能不能花 LLM」判定。
  // 队列空**不再是**总闸条件——wing 队列空但 tag 队列非空时必须继续跑(issue #58 根因 A)。
  if (wingEnabled.length === 0) return stats;
  if (needWingIds.length === 0 && needTagIds.length === 0) return stats;

```

</details>

**依据 3 · 源码核查**：[src/pipeline/relabel.ts:258-280](https://github.com/drscrewdriver/dsh-prime-memory/blob/a4bdfd3dfd403de3b343501ff37cfe186a47788d/src/pipeline/relabel.ts#L258-L280)

按有序有界队列提示进度

<details>
<summary>查看原文（23行）</summary>

```text
  // 池 = 本轮补上 wing 的 ∪ 有 hall 无 tags 的(long tail 排空的主力)。
  // getByIds 不保证顺序(SQLite IN 主键批查),故按 tagIds 重排后送给标注器,进度才可读、可复现。
  const tagIds = [...new Set([...wingTaggedIds, ...needTagIds])].slice(0, TAG_CAP);
  const tagById = new Map(
    (tagIds.length > 0 ? await backend.getByIds(tagIds) : []).map((rec) => [rec.id, rec] as const),
  );
  const tagBatch = tagIds
    .map((id) => tagById.get(id))
    .filter((rec): rec is MemoryRecord => rec !== undefined);
  const tagger = overrides.tagger ?? ((rec: MemoryRecord) => tagOne(ctx, cfg, logger, rec));
  for (let i = 0; i < tagBatch.length; i++) {
    if (overBudget()) break;
    opts.progress?.(`重标定:提炼涌现标签 第 ${i + 1}/${tagBatch.length} 条`, i, tagBatch.length, '提炼标签');
    let rawTags: string[] | null;
    try {
      rawTags = await tagger(tagBatch[i]);
    } catch (err) {
      logger.warn(
        `[memory] 重标定 tags 第 ${i + 1}/${tagBatch.length} 条标注器抛错,跳过: ${err instanceof Error ? err.message : String(err)}`,
      );
      continue;
    }
    if (!rawTags) continue;
```

</details>

**依据 4 · 源码核查**：[src/pipeline/ruminate.ts:560-569](https://github.com/drscrewdriver/dsh-prime-memory/blob/a4bdfd3dfd403de3b343501ff37cfe186a47788d/src/pipeline/ruminate.ts#L560-L569)

轻量刷新补标孤儿

<details>
<summary>查看原文（10行）</summary>

```text

    // 孤儿候选预标记(长尾治理):**两条收尾路径都必须挂**(issue #58 根因 B)。
    // 原先只挂在 finalize(),而日常 pending 长期为空 → 本方法是唯一走到的收尾路径 →
    // annotate 永不执行 → roomCandidates 恒空 → memory_room_review action=next 恒空。
    // 不新增 step 计数:无孤儿时 selectPendingOrphans 返回空、零 LLM;有孤儿时每轮 ≤40,
    // 天然有界(见 annotateOrphans 的实现注释),所以不必另设节流器。
    await this.annotateOrphans('轻量刷新');

    // md 投射收尾（task_2.8）：与 finalize 同一动作的两个挂载点之一——历史教训是
    // `sessions.length === 0` 走本路径，只挂 finalize 等于没挂。
```

</details>

**依据 5 · 源码核查**：[src/graph/preview.ts:315-344](https://github.com/drscrewdriver/dsh-prime-memory/blob/a4bdfd3dfd403de3b343501ff37cfe186a47788d/src/graph/preview.ts#L315-L344)

全图样本选取实际实现

<details>
<summary>查看原文（30行）</summary>

```text
export function buildFullView(
  nodes: readonly GraphNode[],
  edges: readonly GraphEdge[],
  caps: FullViewCaps = {},
): GraphFullView {
  const nodeCap = Math.max(1, Math.floor(caps.nodeCap ?? GRAPH_PREVIEW_FULL_NODES));
  const edgeCap = Math.max(1, Math.floor(caps.edgeCap ?? GRAPH_PREVIEW_FULL_EDGES));
  // 老化剔除线（仅当注入 agingOf 时生效）：aging < 0.2 的节点及其悬挂边不渲染。
  // aging=null（衰减关/无存活来源）不剔——不能因为拿不到数值就把节点删掉。
  const cullByAging = caps.agingOf !== undefined;
  const visibleNodes = nodes.filter((n) => {
    if (!visible(n)) return false;
    if (!cullByAging) return true;
    const a = caps.agingOf!(n.id);
    return a == null || a >= GRAPH_AGING_CULL_FLOOR;
  });
  // 代表性打样：先打分排序取 Top-K，再按原行序还原输出集（确定性同 rankByImportance）。
  const dm = degreeMaps(nodes, edges);
  const ranked = rankByImportance(visibleNodes, dm);
  const nodesTruncated = ranked.length > nodeCap;
  const picked = new Set<string>(ranked.slice(0, nodeCap).map((r) => r.n.id));
  const drawn = visibleNodes.filter((n) => picked.has(n.id));
  const keep = new Set<string>(drawn.map((n) => n.id));
  const outEdges: FullViewEdge[] = [];
  let edgesTruncated = false;
  for (const e of edges) {
    if (e.status !== 'active') continue;
    if (!keep.has(e.fromNodeId) || !keep.has(e.toNodeId)) continue;
    if (outEdges.length >= edgeCap) {
      edgesTruncated = true;
```

</details>

**依据 6 · 源码核查**：[client/src/tabs/graph-canvas-data.ts:54-72](https://github.com/drscrewdriver/dsh-prime-memory/blob/a4bdfd3dfd403de3b343501ff37cfe186a47788d/client/src/tabs/graph-canvas-data.ts#L54-L72)

规模触发邻域和拖拽降级

<details>
<summary>查看原文（19行）</summary>

```text
/** 方案3：进 Tab 默认视图判定——大图默认落 ego 邻域态，全图降级为显式切换（纯函数，GraphTab 消费）。 */
export function defaultViewFor(nodeCount: number): 'full' | 'ego' {
  return nodeCount >= DEFAULT_EGO_NODE_THRESHOLD ? 'ego' : 'full';
}

/** 方案4：边标签模式——'all'（≤220 边全标）/ 'causal'（中间档仅因果边，维持现行为）/ 'none'（>1000 边全不标）。 */
export function edgeLabelMode(edgeCount: number): 'all' | 'causal' | 'none' {
  return edgeCount <= EDGE_LABEL_MAX ? 'all' : edgeCount <= GRAPH_STYLED_EDGE_MAX ? 'causal' : 'none';
}

/** 方案4：是否画箭头（节点数 ≤ ARROW_NODE_MAX 才画）。 */
export function showArrows(nodeCount: number): boolean {
  return nodeCount <= ARROW_NODE_MAX;
}

/** 方案5：是否启用 force 拖拽（钉位）——节点数 ≤ FORCE_DRAG_NODE_MAX 才启用。 */
export function allowForceDrag(nodeCount: number): boolean {
  return nodeCount <= FORCE_DRAG_NODE_MAX;
}
```

</details>

**依据 7 · 源码核查**：[client/src/tabs/GraphCanvas.tsx:256-273](https://github.com/drscrewdriver/dsh-prime-memory/blob/a4bdfd3dfd403de3b343501ff37cfe186a47788d/client/src/tabs/GraphCanvas.tsx#L256-L273)

停止动画后保留终态布局计算

<details>
<summary>查看原文（18行）</summary>

```text
      },
      layout: {
        type: 'd3-force',
        // 星空化：几何冻结——300 轮同步收敛后只画一帧，不再逐 tick 重绘。
        // 旧版 animated/alphaMin 的“持续漂浮”思路是把物理模拟耦到视图帧上，主因即在此；
        // 动效若要补回应走 CSS transform 合成器层，不再碰这里（findings 教训锚点）。
        animation: false,
        iterations: 300,
        // 收敛品质参数保留：animation:false 下 d3 仍按这些跑完 300 轮再出图
        // ——alphaMin 停摆线、alphaDecay 冷却、velocityDecay 阻尼（与漂浮版同源）。
        alphaMin: 0.012,
        alphaDecay: 0.028,
        velocityDecay: 0.55,
        link: { distance: 90, strength: 0.6 },
        collide: { radius: 14, strength: 0.8 },
        manyBody: { strength: -60 },
        center: { x: 0, y: 0 },
        randomSource: seededRandom(hash32(nodeKey)),
```

</details>

#### 缺口

- 未测大库合并成功率、标签处理吞吐及首帧延迟。
  **影响**：不能从源码宣称全部图交互卡顿已经修复。
  **进一步探讨**：固定同一快照记录实际软退场、标签处理量、节点样本及图首帧耗时。

<a id="research-q07"></a>

<a id="detail-section-17"></a>

### Q07 · 是否能代替人工交接，用什么对照验证？

**研究主题**：新假设与验证、采用判断、效果与总成本

#### 完整回答

建议观察。对频繁重开会话的团队，插件可作为人工交接的旁路提示；仍需仓库文件证明约定适用于当前版本。最小比较是在非生产 profile 让一道测试规则先后改动一次，记录人工交接与自动注入各自的任务结果，另从同仓工作树和其他仓库发出相同查询。前台上下文、后台 LLM、索引与日志开销应独立记录。待验证假设是把规则有效版本、工作区作用域、实际注入确认同时展示，会减少旧规则误用；若被试依旧沿用已失效约定或跨库误用，或核验成本增加，即保留人工流程。退出时停用测试环境的捕获、注入与远程服务，并单独核查已写入的记忆和 DRSC 历史范围。

#### 证据与依据

**依据 1 · 源码核查**：[src/hooks/recall.ts:719-736](https://github.com/drscrewdriver/dsh-prime-memory/blob/a4bdfd3dfd403de3b343501ff37cfe186a47788d/src/hooks/recall.ts#L719-L736)

注入确认与追踪可作为独立指标

<details>
<summary>查看原文（18行）</summary>

```text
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
```

</details>

**依据 2 · 源码核查**：[src/workspace.ts:138-149](https://github.com/drscrewdriver/dsh-prime-memory/blob/a4bdfd3dfd403de3b343501ff37cfe186a47788d/src/workspace.ts#L138-L149)

作用域过滤可能缺席

<details>
<summary>查看原文（12行）</summary>

```text
/**
 * §E 统一的「要不要过滤」判据:配置归一后**不是** `workspace` 时返回 `undefined`,
 * 调用方把它原样传给 `L1SearchOptions.workspaceId` → 走"不过滤"分支。
 *
 * 把判断收在这**一个**函数里,是为了让**零漂移成为结构性保证**:
 * 既有部署(`scope='global'`)在任何调用点都**不可能**意外传进一个工作区标识。
 * 若让每个调用点自己去读 `cfg.scope`,迟早有一处漏判——而漏判的表现是
 * "某条路径悄悄不做隔离",不会有任何报错。
 */
export function scopeFilterOf(cfgScope: unknown, exec: unknown, opts?: WorkspaceIdOptions): string | undefined {
  if (normScope(cfgScope) !== 'workspace') return undefined;
  return workspaceIdOf(exec, opts);
```

</details>

**依据 3 · 源码核查**：[src/store/embedding.ts:169-187](https://github.com/drscrewdriver/dsh-prime-memory/blob/a4bdfd3dfd403de3b343501ff37cfe186a47788d/src/store/embedding.ts#L169-L187)

外部文本处理形成额外运营边界

<details>
<summary>查看原文（19行）</summary>

```text
  private async callOnce(texts: string[], callOpts?: EmbedCallOptions): Promise<Float32Array[]> {
    const input = texts.map((t) => t.slice(0, this.opts.maxInputChars));
    const base = this.opts.baseUrl.replace(/\/+$/, '');
    // 内层钳制只缩短不放大:召回路径传短超时,给 FTS 降级留时间
    const timeoutMs = Math.min(this.opts.timeoutMs, callOpts?.timeoutMs ?? this.opts.timeoutMs);
    const headers: Record<string, string> = { 'content-type': 'application/json' };
    // 免 key 自托管不设鉴权头(空 Bearer 会被部分服务拒绝)
    if (this.opts.apiKey) headers.authorization = `Bearer ${this.opts.apiKey}`;
    const res = await fetch(`${base}/embeddings`, {
      method: 'POST',
      headers,
      // #62:inputType 空值不发送——保持存量请求体逐字不变(零漂移)
      body: JSON.stringify({
        model: this.opts.model,
        input,
        ...(this.opts.inputType ? { input_type: this.opts.inputType } : {}),
      }),
      signal: AbortSignal.timeout(timeoutMs),
    });
```

</details>

**依据 4 · 作者声明**：[README.md:137-144](https://github.com/drscrewdriver/dsh-prime-memory/blob/a4bdfd3dfd403de3b343501ff37cfe186a47788d/README.md#L137-L144)

作者描述蒸馏开销可按模型记录

```text
**成本看板**：每次蒸馏 LLM 调用（抽取/去重/L2/L3）的 token 成本按 `provider/model` 写入
SQLite 明细表（保留期可配置，默认 365 天，写入时滚动清理；记账失败只告警、绝不阻塞蒸馏），
设置页 → 记忆 → **成本** Tab 可视化：按模型分色的趋势折线（日/周/月粒度 + 近 N 天窗口 +
L1/L2/L3 层级过滤）、层级 × 时间窗口表格（调用数 / 输出与思考 token / 均值 / 中位数）、
按模型累计——蒸馏开销一目了然。输入按字符计（dsh 流式 usage 不含输入 token），
输出与思考按 token 计。

**记忆工具(3):**
```

#### 缺口

- 没有规则变更前后的同条件任务验收或成本材料。
  **影响**：暂不足以建议替代手工交接。
  **进一步探讨**：仅在隔离库对照规则新旧、实际注入与合格结果，同时记录时间和外部调用。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
