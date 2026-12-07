# DSH QQBot

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[5910781](https://github.com/zaofan-make/dsh-qqbot/tree/59107811aa5e1c23a149313a58bb946ab96f2e10)

<!-- BEGIN META -->
[![GitHub ★ 292](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=292&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zaofan-make/dsh-qqbot) [![npm 30d 30,379](https://img.shields.io/static/v1?label=npm+30d&message=30%2C379&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@zaofan/dsh-qqbot) [![最新发布 2026-12-03](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-03&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@zaofan/dsh-qqbot)
<!-- END META -->

> **功能**：把 QQ 私聊或群聊接到 DSH 会话，支持会话管理、模型选择和消息交付。

> **亮点**：将通道与宿主会话接线，并明确按回合身份判断扩展权限。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：群角色只限制符合该判定的操作，安装的高权限扩展仍需独立信任；模型反馈和真实文件也要分别验证。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 怎样将已有 DSH 工作接到 QQ？](#detail-section-11)
  - [Q02 · 群聊扩展以谁的权限执行？](#detail-section-12)
  - [Q03 · 模型切换和媒体发送分别能确认什么？](#detail-section-13)
  - [Q04 · 怎样在合成群聊中验收交付？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已有授权 QQ Bot 的 DSH 用户可将指定聊天接到宿主会话。[Q01](#research-q01)

在 DSH Web 运行，向 QQ 手工发送一条可核验状态。[Q04](#research-q04)

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

| 能力 | 用途 | 边界 |
| --- | --- | --- |
| 群和私聊入口 | 回到宿主会话 | 核对真实范围 |
| 模型命令 | 更新当前会话 | 下一次模型需核对 |
| 媒体处理 | 文件和降级文本 | 需要实际文件回执 |

**流程与依赖**

| 条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| DSH 及完整 npm 制品 | 是 | 加载 Host | 无法装配 |
| 已获准的 QQ Bot | 是 | 接受与发送 | 无真实交付 |

| 阶段 | 操作 | 判据 |
| --- | --- | --- |
| 接入 | 用户建测试会话 | 同一会话可查 |
| 结果 | 对照模型和文件 | 失败与成功可区分 |
| 回退 | 改用 Web | 确认频道停用 |

**效果与成本**

| 阶段 | 资源 | 人工 | 限制 |
| --- | --- | --- | --- |
| 首次 | Bot 和宿主 | 权限配置 | 时长未测 |
| 持续 | 模型和素材额度 | 日常核验 | 开销未知 |
| 恢复 | 原宿主入口 | 查异常发送 | 实际恢复未测 |

| 效果 | 已有 | 待验 |
| --- | --- | --- |
| 会话接线 | 实例管理 | 实际群消息 |
| 权限 | 回合身份 | 多角色运行 |
| 文件 | 降级处理 | 传输和回执 |

> **思考**：群角色只限制符合该判定的操作，安装的高权限扩展仍需独立信任；模型反馈和真实文件也要分别验证。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：将通道与宿主会话接线，并明确按回合身份判断扩展权限。[Q01](#research-q01) [Q02](#research-q02)

区分扩展信任、通道操作角色和实际 DSH 会话，再检查模型和媒体结果。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

群角色只限制符合该判定的操作，安装的高权限扩展仍需独立信任；模型反馈和真实文件也要分别验证。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先在可控制的测试群禁用第三方扩展，确认身份、文件回执和退出。保留 DSH Web 作为回退。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码确认权限决定与失败媒体清理，未接真实 QQ。

- 已检查：作者 README、包清单、源码路径 CHANGELOG.md、entry.js、src/channel-tools.ts、src/commands/model.ts、src/index.ts、src/session/turn-activity.ts、src/transport/inbound.ts、src/transport/outbound.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根 npm 的会话入口、角色、模型与降级输出。
- 下一步：固定 Git 树对照和源码检查，未发送任何真实消息。

**分析版本**

- **仓库**：[zaofan-make/dsh-qqbot](https://github.com/zaofan-make/dsh-qqbot)
- **版本号**：1.13.49（[固定提交 5910781](https://github.com/zaofan-make/dsh-qqbot/tree/59107811aa5e1c23a149313a58bb946ab96f2e10)）
- **版本日期**：2026-12-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

明确身份及文件回执后，手机通道可减少操作；若出现误投或回执差异即放弃。[Q04](#research-q04)

固定 Git 树对照和源码检查，未发送任何真实消息。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 15 | 17327 | — | — | 239205 |
| .js | source | 4 | 16603 | 13205 | 3387 | — |
| .mjs | example | 31 | 9523 | 6266 | 2805 | — |
| .md | example | 6 | 875 | — | — | 10919 |
| .js | example | 2 | 349 | 292 | 42 | — |
| .mjs | source | 8 | 765 | 604 | 102 | — |
| .ts | source | 155 | 52042 | 33568 | 16487 | — |
| .ts | test | 75 | 11601 | 9038 | 1524 | — |

</details>

**活跃度**

[![Issue 未关闭 9](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=9&color=737b86&logo=github)](https://github.com/zaofan-make/dsh-qqbot/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 25](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=25&color=737b86&logo=github)](https://github.com/zaofan-make/dsh-qqbot/issues?q=is%3Aissue+created%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z) [![近30天关闭 19](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=19&color=737b86&logo=github)](https://github.com/zaofan-make/dsh-qqbot/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：群或私聊里的 DSH 轮次能否保持正确操作者和可确认的媒体交付？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 怎样将已有 DSH 工作接到 QQ？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

已有获准的 QQ Bot 且常使用 DSH 的负责人，可将允许范围内的消息进入相关宿主会话，在原频道读回进展。Host 入口检查已提供的发布构建和客户端资源，随后按实例取得会话管理及扩展工具接线。相对在浏览器手工转发状态，它增加双向通道，实际群配置和会话身份须单独确认。

#### 证据与依据

**依据 1 · 源码核查**：[entry.js:12-22](https://github.com/zaofan-make/dsh-qqbot/blob/59107811aa5e1c23a149313a58bb946ab96f2e10/entry.js#L12-L22)

制品完整性守卫

<details>
<summary>查看原文（11行）</summary>

```text
import { existsSync } from 'node:fs';
import { fileURLToPath } from 'node:url';
import { dirname, join } from 'node:path';

const here = dirname(fileURLToPath(import.meta.url));
const missing = [];
for (const rel of ['dist/index.js', 'client/qqbot-settings.js', 'settings-host.js', 'cordis.patch.yml']) {
  if (!existsSync(join(here, rel))) missing.push(rel);
}

if (missing.length > 0) {
```

</details>

**依据 2 · 源码核查**：[src/index.ts:441-470](https://github.com/zaofan-make/dsh-qqbot/blob/59107811aa5e1c23a149313a58bb946ab96f2e10/src/index.ts#L441-L470)

宿主会话管理和扩展能力

<details>
<summary>查看原文（30行）</summary>

```text
          // manager 按实例注册在 session-registry 里（`registerSessionManager(ns, m)`）。
          // 预热时**每个 target 单独解析**更稳：并发/多实例下 ns→manager 的映射可能还没建立，
          // 而 `findManagerByPeer` 会先查活跃表、再按群注册表/台账归属匹配、最后回退。
          const reg = await import('./features/session-registry.js');
          const dataRoot0 = String(
            (resolvedConfig as unknown as { dataRoot?: string }).dataRoot
            || join(String((resolvedConfig as unknown as { cwd?: string }).cwd || process.cwd()), 'dshqqbot'),
          );
          const tag0 = String((resolvedConfig as unknown as { preset?: string }).preset || '').trim();
          await warmSessions({
            dataRoot: dataRoot0,
            tag: tag0,
            maxSessions: Number(cfg.warmMaxSessions ?? 12),
            logger,
            getOrCreate: async (scope, peerId) => {
              // ★★ 2026-11-06（trace 实证：预热把 6 个会话建到了**别的实例**）：
              //   原来用 `findManagerByPeer(scope, peerId)` —— 它会遍历所有 manager、
              //   按活跃表/群注册表命中的**第一个**返回，多实例下极可能拿到另一个实例的 manager
              //   ⇒ 会话建到了错的数据根，本实例的 sessions 表里依然没有。
              //   必须按**本实例 ns** 精确取。
              const mm = reg.getManagerByNs(ns) as unknown as {
                getOrCreate?: (s: string, p: string, sender: string, rt: unknown) => Promise<{ agentCtx?: unknown } | undefined>;
              } | undefined;
              if (!mm || typeof mm.getOrCreate !== 'function') return undefined;
              return await mm.getOrCreate(scope, peerId, '', { scope, targetId: peerId });
            },
            register: (agentCtx, tag) => applyExtToolVisibility(agentCtx, tag),
          });
        } catch (err) {
          logger.debug?.(`实例 ${ns}: 会话预热失败(不影响启动): ${err instanceof Error ? err.message : String(err)}`);
```

</details>

**依据 3 · 源码核查**：[src/transport/inbound.ts:1234-1247](https://github.com/zaofan-make/dsh-qqbot/blob/59107811aa5e1c23a149313a58bb946ab96f2e10/src/transport/inbound.ts#L1234-L1247)

在入站分支绑定发起人

<details>
<summary>查看原文（14行）</summary>

```text
  } catch { /* ignore */ }
  // ★ 2026-11-30：唤醒前那一刻（onWake / phase='wakeStart'）—— 必须早于 followup
  if (segNothink) {
    await callWakeHooks({ manager, config, logger, seg: segNothink, scope, peerId, msg, isOwner: !!segOwnerOpenid, path: 'nothink-followup', origin: wakeOriginOf(msg, mwState as Record<string, unknown>) });
  }
  // 紧贴 followup 同步绑定身份并置 turnDispatched（中间零 await）：
  //   · 仅真人消息才绑定发起人；scheduled/synthetic 后台伪入站一律清 undefined（fail-closed）；
  //   · 若期间已有回合抢先发车，绝不覆写其身份。
  const hostBusyNothink = record.turnDispatched === true;
  if (!hostBusyNothink) record.turnSenderId = isHumanInbound ? String(msg.senderId ?? '') : undefined;
  record.agent.followup(message);
  markTurnDispatched(record, Date.now(), { refresh: !hostBusyNothink });
    logger.debug(`→ followup sent(nothink 兜底): key=${scope}:${peerId}`);
    return;
```

</details>

#### 缺口

- 同版真实消息是否正确绑定已存在会话。
  **影响**：消息落错会话会暴露或误改任务。
  **进一步探讨**：在小测试群用两个合成任务交叉检查。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 群聊扩展以谁的权限执行？

**研究主题**：缺陷与关键质疑、工程质量与复用、依赖、兼容与流程

#### 完整回答

固定源码从当前回合取 actor，缺失时视为非管理员，不以建会话人兜底。主路径在异步附件聚合结束后仍要求原先有活跃回合、当前仍活跃且宿主提供 inject，随后仅在识别到实际管理员插话时、紧接提交前更新回合身份；普通插话不更新。新开回合在 followup 前、没有其他回合已出发时绑定真实发起人。这个标记约束以其判断为条件的宿主操作。已安装的扩展必须处于信任范围，能力对象接线还为扩展提供本 Bot 实例的凭据配置引用，角色标记本身没有把第三方扩展从宿主或 Bot 权限中沙箱化。

#### 证据与依据

**依据 1 · 源码核查**：[src/channel-tools.ts:3342-3366](https://github.com/zaofan-make/dsh-qqbot/blob/59107811aa5e1c23a149313a58bb946ab96f2e10/src/channel-tools.ts#L3342-L3366)

回合 actor 与 owner 判断，以及向扩展能力对象提供实例配置引用；原文只有字段引用，无实际凭据

<details>
<summary>查看原文（25行）</summary>

```text
              // ★ 2026-12-06（审计 1.7④ + DSH P1 + 主人定）：
              //   身份（user.openid / senderOpenid / openid / actorOpenid）与权限（isOwner / user.isOwner）
              //   统一绑定 `record.turnSenderId`（当前回合归属者：新开回合的发起人，或回合中主人亲自 inject 授意），
              //   绝不再拿建会话者 `senderId` 兜底，避免 `env.owners.includes(env.user.openid)` 与 `env.user.isOwner` 互相打架。
              //   缺失时 fail-closed（openid=undefined, isOwner=false）并留痕。
              const turnActorOpenid = recAny?.turnSenderId ? String(recAny.turnSenderId) : undefined;
              const turnIsOwner = (() => {
                if (!turnActorOpenid) {
                  try { diagWrite('qqbot-extglob', '[isOwner] record.turnSenderId 缺失，按 false 处理（非 QQ 回合或无发言人）'); } catch { /* ignore */ }
                  return false;
                }
                return ownerWhitelistOf(mgr).includes(turnActorOpenid);
              })();
              const caps = makeExtCaps({
                dataRoot: extRoot,
                logger: (ctx as { logger?: unknown }).logger as never,
                appId: mgr?.config?.appId,
                appSecret: mgr?.config?.appSecret,
                owners: ownerWhitelistOf(mgr),
                // 2026-10-25：按 docs/extension-contract.md §2 补齐 user / peer 命名空间（见下方），
                //   并额外给一个**顶层 isOwner 布尔值** —— 这是最省事的判据，
                //   扩展直接 `if (!env.isOwner) return` 即可，不必自己比对 owners 数组。
                // 2026-10-25：扩展可能从 env.config.appId/appSecret 自取凭证换 token
                config: { appId: mgr?.config?.appId, appSecret: mgr?.config?.appSecret },
                isOwner: turnIsOwner,
```

</details>

**依据 2 · 源码核查**：[src/transport/inbound.ts:1287-1299](https://github.com/zaofan-make/dsh-qqbot/blob/59107811aa5e1c23a149313a58bb946ab96f2e10/src/transport/inbound.ts#L1287-L1299)

聚合后仍活跃且可 inject 时，管理员插话紧接提交前更新归属

<details>
<summary>查看原文（13行）</summary>

```text
  // ★ issue #90：回合进行中 → inject 插进当前回合，不 followup。
  //   followup 进 next-turn（每次只 claim 1 条），inject 进 next-step（一次全 claim）。
  //   位置在图片聚合**之后**：插话也要带上本批攒的图，否则这条会丢图。
  //   跳过 captureSegment：那条说的是「唤醒 = 这一段结束」，插话没唤醒，不该把分段定格清空。
  //   ⚠️ 判断要用「聚合之后」的实时状态，不能只看进来时存的 wasTurnActive ——
  //      buildAggregateBlocks 是 await，期间完全可能收到 turn/end 把 record.turnActive 置回 false；
  //      若那时仍走 inject，消息会躺在 next-step 里等下一次外部唤醒（等于漏回）。
  if (wasTurnActive && record.turnActive === true && typeof record.agent.inject === 'function') {
    // ★ 主人定：主人在场亲自插话进当前回合（inject）允许中途提权，便于多步回合中授权；
    //   非主人插话及不进当前回合的静默旁观/低分拦截绝不改写 turnSenderId。
    if (segOwnerOpenid) record.turnSenderId = segOwnerOpenid;
    record.agent.inject(message);
    logger.debug(`→ inject sent(回合中): key=${scope}:${peerId}`);
```

</details>

**依据 3 · 源码核查**：[src/transport/inbound.ts:1316-1326](https://github.com/zaofan-make/dsh-qqbot/blob/59107811aa5e1c23a149313a58bb946ab96f2e10/src/transport/inbound.ts#L1316-L1326)

新轮次在 followup 前绑定且不覆盖已出发回合

<details>
<summary>查看原文（11行）</summary>

```text
  // ★ 2026-11-30：唤醒前那一刻（onWake / phase='wakeStart'）—— 必须早于 followup
  if (segMain) {
    await callWakeHooks({ manager, config, logger, seg: segMain, scope, peerId, msg, isOwner: !!segOwnerOpenid, path: 'followup', origin: wakeOriginOf(msg, mwState as Record<string, unknown>) });
  }
  // ★ 2026-12-06（CodeRabbit 第九/十轮 Major）：紧贴 followup 同步绑定身份并置 `turnDispatched=true`（中间零 await）：
  //   · 若宿主此刻确实空闲（`turnDispatched !== true`），仅真人消息绑定发起人，scheduled/synthetic 后台任务置 undefined；
  //   · 若 `await` 期间已有后台回合抢先发车（`turnDispatched === true`），绝不覆写正在运行的回合身份。
  const hostBusy = record.turnDispatched === true;
  if (!hostBusy) record.turnSenderId = isHumanInbound ? String(msg.senderId ?? '') : undefined;
  record.agent.followup(message);
  markTurnDispatched(record, Date.now(), { refresh: !hostBusy });
```

</details>

**依据 4 · 源码核查**：[src/session/turn-activity.ts:66-76](https://github.com/zaofan-make/dsh-qqbot/blob/59107811aa5e1c23a149313a58bb946ab96f2e10/src/session/turn-activity.ts#L66-L76)

释放回合身份

<details>
<summary>查看原文（11行）</summary>

```text
/** 复位「回合进行中」标记、发车标记、两个时间戳与当前回合权限发起者（严格 fail-closed，不搞影子队列猜顺序） */
export function clearTurnActive(record: SessionRecord): void {
  record.turnActive = false;
  record.turnDispatched = false;
  record.turnActiveAt = undefined;
  record.turnProgressAt = undefined;
  record.turnSenderId = undefined;
}

/**
 * 把一整组「回合内」状态清干净。
```

</details>

#### 缺口

- 实际群时序和宿主审批未测；本研究没有评估任意第三方扩展代码。
  **影响**：仅由角色提示推断扩展隔离会低估已安装代码的信任范围。
  **进一步探讨**：在关闭第三方扩展的受控测试群验证正常成员和管理员的界面、审批与交付差异。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 模型切换和媒体发送分别能确认什么？

**研究主题**：功能与机制、缺陷与关键质疑、效果与总成本

#### 完整回答

模型命令检查匹配目录并尝试保存每个会话的配置；工具反馈切换完成仍应看下一次有效请求所选模型。媒体出口另对 Markdown 本地图片做处理，降级纯文本前可剥离图片路径并以占位表示。收到说明或占位只证明文本路径交付；原始文件是否送达要检查实际结果。媒体额度、网络和宿主输出都会增加恢复开销。

#### 证据与依据

**依据 1 · 源码核查**：[src/commands/model.ts:145-175](https://github.com/zaofan-make/dsh-qqbot/blob/59107811aa5e1c23a149313a58bb946ab96f2e10/src/commands/model.ts#L145-L175)

命令查目录和变更当前会话

<details>
<summary>查看原文（31行）</summary>

```text
        return `⚠️ 没有这个模型: ${provider}/${model}${tip}\n${cardMsg || '可用 /bot-model 不带参数查看全部可选模型'}`;
      }

        // 思考强度已在上面（校验模型之前）拆出来了
        if (explicitEffort) {
          // ★ 2026-11-29：回执必须**如实** —— setModelOverride 会按宿主真实能力清洗档位，
          //   原来这里无条件回 "思考强度: xxx / 已生效"，可那句档位可能已经被丢掉了
          //   （模型不支持），用户按假回执去排查只会更困惑。
          const applied = await manager.setModelOverride(scope, peerId, { provider, model: hit.id, effort: explicitEffort });
          if (applied.superseded) {
            return '⚠️ 本次模型切换已被更新的操作取代，未生效（请以当前会话模型为准）。';
          }
          const effortLine = applied.effort
            ? '思考强度: ' + applied.effort
            : '思考强度: （该模型不支持 "' + explicitEffort + '"，已不设档位）';
          return '✅ 模型已切换: ' + provider + '/' + model + '\n' + effortLine + '\n立即生效，对话上下文保留。';
        }
        // ★ 2026-11-08：手动指定也走「两步」——先弹思考强度卡再落定
        const nsEff = String((config as { settingsNs?: string }).settingsNs ?? '').trim() || 'im-qqbot';
        try {
          const { target } = resolveCommandTarget(cmdCtx as never);
          if (target && target.targetId) {
            const m2 = await pickEffort(nsEff, target, scope as 'group' | 'c2c', peerId, { provider, model: hit.id, name: hit.name || hit.id });
            if (m2) return m2;
          }
        } catch { /* 拿不到 target 就直切 */ }
        const applied = await manager.setModelOverride(scope, peerId, { provider, model: hit.id });
        if (applied.superseded) {
          return '⚠️ 本次模型切换已被更新的操作取代，未生效（请以当前会话模型为准）。';
        }
        return '✅ 模型已切换: ' + provider + '/' + model + '\n立即生效，对话上下文保留。';
```

</details>

**依据 2 · 源码核查**：[src/transport/outbound.ts:1173-1193](https://github.com/zaofan-make/dsh-qqbot/blob/59107811aa5e1c23a149313a58bb946ab96f2e10/src/transport/outbound.ts#L1173-L1193)

卡片降级时的图片标记及纯文本清理

<details>
<summary>查看原文（21行）</summary>

```text
              (m) => this.logger.error(m), () => this.resolveTarget(_record), this.chunkTargetFn(_record),
              undefined, this.refLookupFor(_record), this.onSendErrorFor(_record), this.outboundHookFor(_record, source),
            );
            return;
          }
          try {
            await this.bot.sendMarkdown(this.activeTarget(_record), t);
          } catch (err) {
            this.logger.error('im-qqbot: markdown(含图) 失败，回落普通文本: ' + (err instanceof Error ? err.message : String(err)));
            // 2026-10-30/31：回落时绝不把 qqbot-media 引用或原始 markdown 当文本发出去 ——
            //   本地图 → [MEDIA:image|路径]；qqbot-media/http 图 → [图片：说明]。
            await sendRichOutbound(
              this.bot, _record.replyTarget,
              stripMarkdownImagesForPlainText(localMarkdownImagesToMediaMarkers(t)),
              this.config.textChunkLimit, this.config.cwd,
              (m) => this.logger.error(m), () => this.resolveTarget(_record), this.chunkTargetFn(_record),
              undefined, this.refLookupFor(_record), this.onSendErrorFor(_record), this.outboundHookFor(_record, source),
            );
          }
        };
        let _mediaBuf: Array<{ kind?: string; source?: string }> = [];
```

</details>

**依据 3 · 作者声明**：[CHANGELOG.md:1-12](https://github.com/zaofan-make/dsh-qqbot/blob/59107811aa5e1c23a149313a58bb946ab96f2e10/CHANGELOG.md#L1-L12)

作者对上传失败和路径隔离的说明

<details>
<summary>查看原文（12行）</summary>

```text
## 1.13.49 (2026-12-06)

### 一句话：一批「静默吃消息 / 悄悄漏路径」的 bug 收口，扩展的主人权限修成真的

### ① 图片发不出去时，**本地绝对路径不再进群**

图片上传失败（素材额度满、apiCall 报错、没有素材句柄）时，正文里会留下本地路径。
以前它会以两种方式漏出去：纯文本降级时被 `bot.sendText` 原样发出、卡片通道里被当字面量渲染。
**群里会看到 `D:\Users\…\a.png` 这种带用户名和目录树的路径。**

现在：纯文本出口统一折成 `[图片]` / `[图片：说明]`（若说明本身含本地路径也会一并剥离；卡片发送失败降级到纯文本时，`qqbot-media://` 与外链图片同样折成占位）；卡片出口剥离残余 `[MEDIA:image|…]` 与未上传成功的本地 Markdown 图片，仅保留已上传成功的 `qqbot-media://` 与 `http(s)` 图片照常显示。

```

</details>

#### 缺口

- 实际模型变更用量和 QQ 文件交付未独立验证。
  **影响**：不能按文本提示对账号或文件对账。
  **进一步探讨**：做一次正常变更和一份获准的附件，并回读实际模型或文件。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样在合成群聊中验收交付？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

只在自己控制的测试群、禁用第三方扩展并使用合成内容时，分别检验消息入会话、正常角色审批、实际文件和停止，再与手工发送对照。假设通道减少搬运时间且身份和文件均可追查；若会话归属、权限审批或文件回执无法解释，就恢复 DSH Web。对准备启用的任何扩展另由管理员按高权限代码审核，不能用群成员角色判断替代扩展信任评审。

#### 证据与依据

**依据 1 · 源码核查**：[src/transport/inbound.ts:1234-1247](https://github.com/zaofan-make/dsh-qqbot/blob/59107811aa5e1c23a149313a58bb946ab96f2e10/src/transport/inbound.ts#L1234-L1247)

对照入口和回合主体

<details>
<summary>查看原文（14行）</summary>

```text
  } catch { /* ignore */ }
  // ★ 2026-11-30：唤醒前那一刻（onWake / phase='wakeStart'）—— 必须早于 followup
  if (segNothink) {
    await callWakeHooks({ manager, config, logger, seg: segNothink, scope, peerId, msg, isOwner: !!segOwnerOpenid, path: 'nothink-followup', origin: wakeOriginOf(msg, mwState as Record<string, unknown>) });
  }
  // 紧贴 followup 同步绑定身份并置 turnDispatched（中间零 await）：
  //   · 仅真人消息才绑定发起人；scheduled/synthetic 后台伪入站一律清 undefined（fail-closed）；
  //   · 若期间已有回合抢先发车，绝不覆写其身份。
  const hostBusyNothink = record.turnDispatched === true;
  if (!hostBusyNothink) record.turnSenderId = isHumanInbound ? String(msg.senderId ?? '') : undefined;
  record.agent.followup(message);
  markTurnDispatched(record, Date.now(), { refresh: !hostBusyNothink });
    logger.debug(`→ followup sent(nothink 兜底): key=${scope}:${peerId}`);
    return;
```

</details>

**依据 2 · 源码核查**：[src/channel-tools.ts:3342-3354](https://github.com/zaofan-make/dsh-qqbot/blob/59107811aa5e1c23a149313a58bb946ab96f2e10/src/channel-tools.ts#L3342-L3354)

权限回退分支

<details>
<summary>查看原文（13行）</summary>

```text
              // ★ 2026-12-06（审计 1.7④ + DSH P1 + 主人定）：
              //   身份（user.openid / senderOpenid / openid / actorOpenid）与权限（isOwner / user.isOwner）
              //   统一绑定 `record.turnSenderId`（当前回合归属者：新开回合的发起人，或回合中主人亲自 inject 授意），
              //   绝不再拿建会话者 `senderId` 兜底，避免 `env.owners.includes(env.user.openid)` 与 `env.user.isOwner` 互相打架。
              //   缺失时 fail-closed（openid=undefined, isOwner=false）并留痕。
              const turnActorOpenid = recAny?.turnSenderId ? String(recAny.turnSenderId) : undefined;
              const turnIsOwner = (() => {
                if (!turnActorOpenid) {
                  try { diagWrite('qqbot-extglob', '[isOwner] record.turnSenderId 缺失，按 false 处理（非 QQ 回合或无发言人）'); } catch { /* ignore */ }
                  return false;
                }
                return ownerWhitelistOf(mgr).includes(turnActorOpenid);
              })();
```

</details>

**依据 3 · 源码核查**：[src/transport/outbound.ts:1173-1193](https://github.com/zaofan-make/dsh-qqbot/blob/59107811aa5e1c23a149313a58bb946ab96f2e10/src/transport/outbound.ts#L1173-L1193)

媒体失败核验入口

<details>
<summary>查看原文（21行）</summary>

```text
              (m) => this.logger.error(m), () => this.resolveTarget(_record), this.chunkTargetFn(_record),
              undefined, this.refLookupFor(_record), this.onSendErrorFor(_record), this.outboundHookFor(_record, source),
            );
            return;
          }
          try {
            await this.bot.sendMarkdown(this.activeTarget(_record), t);
          } catch (err) {
            this.logger.error('im-qqbot: markdown(含图) 失败，回落普通文本: ' + (err instanceof Error ? err.message : String(err)));
            // 2026-10-30/31：回落时绝不把 qqbot-media 引用或原始 markdown 当文本发出去 ——
            //   本地图 → [MEDIA:image|路径]；qqbot-media/http 图 → [图片：说明]。
            await sendRichOutbound(
              this.bot, _record.replyTarget,
              stripMarkdownImagesForPlainText(localMarkdownImagesToMediaMarkers(t)),
              this.config.textChunkLimit, this.config.cwd,
              (m) => this.logger.error(m), () => this.resolveTarget(_record), this.chunkTargetFn(_record),
              undefined, this.refLookupFor(_record), this.onSendErrorFor(_record), this.outboundHookFor(_record, source),
            );
          }
        };
        let _mediaBuf: Array<{ kind?: string; source?: string }> = [];
```

</details>

#### 缺口

- 未做真实 QQ/DSH 账户验收。
  **影响**：只建议在受控环境、非生产群验证。
  **进一步探讨**：关闭第三方扩展，用两类预先获准的测试身份观察正常界面和交付。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
