# SGME Git 装载入口

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[127095e](https://github.com/freehul/sgme/tree/127095e80e12ae4095434611c833e55e371ef0ab)

<!-- BEGIN META -->
[![GitHub ★ 20](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=20&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/freehul/sgme) [![npm 30d 1,475](https://img.shields.io/static/v1?label=npm+30d&message=1%2C475&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-sgme) [![最新发布 2026-11-03](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-03&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-sgme)
<!-- END META -->

> **功能**：从 Git 根装入 DSH 的 SGME 记忆桥，提供上下文注入、状态查询与回合写入。

> **亮点**：[Q01](#research-q01) 让主会话可调用项目上下文与自动回合留档。

> **主要限制**：[Q02](#research-q02) 写入和提炼各自验收，部署根与独立 npm 版本不可混用。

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
  - [Q01 · Git 根如何解析并挂载 DSH 记忆？](#detail-section-11)
  - [Q02 · 一条回合交接怎样避免把写入和提炼混为一谈？](#detail-section-12)
  - [Q03 · 切换配置或服务异常时应怎样核对？](#detail-section-13)
  - [Q04 · 什么时候能替代手工项目笔记？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要保留多个项目工作记录的 DSH 使用者。

用人工项目笔记或单独访问记忆服务。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 记忆桥 | 交接上下文 | 核对服务和数据范围 |
| 同步 | 把回合送往服务 | 提交回执与召回分别确认 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| 兼容 DSH 和已批准记忆服务 | 必要 | 接入与回忆 | 人工笔记 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 检查 | 维护者核对实际载具和服务 | 确认预期身份 |
| 回读 | 检索合成记录 | 不一致时退回 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 部署 | 本机与测试服务 | 确认权限和入口 | 未知 |
| 持续 | 记忆服务和调用 | 检查回执与提炼 | 未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 会话接续 | 事件上报和查询路径 | 实际召回 |

> **思考**：[Q02](#research-q02) 写入和提炼各自验收，部署根与独立 npm 版本不可混用。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 让主会话可调用项目上下文与自动回合留档。

[Q02](#research-q02) 回合写入靠服务回执，召回需实际核对。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 写入和提炼各自验收，部署根与独立 npm 版本不可混用。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先定两个合成项目，人工和插件并行。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持调用和配置关系。未验证服务回读。

- 已检查：作者 README、包清单、源码路径 README.md、adapters/dsh/sgme-bridge/package.json、adapters/dsh/sgme-bridge/src/context.ts、adapters/dsh/sgme-bridge/src/index.ts、adapters/dsh/sgme-bridge/src/session-sync.ts、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 root Git 载具 v0.6.3 与其直指的本地 bridge 源码，子包自身 v0.6.9。未调用服务、系统凭据、DSH 或模型。
- 下一步：检查根版本、实际入口、注入和真实召回。

**分析版本**

- **仓库**：[freehul/sgme](https://github.com/freehul/sgme)
- **版本号**：0.6.3（[固定提交 127095e](https://github.com/freehul/sgme/tree/127095e80e12ae4095434611c833e55e371ef0ab)）
- **版本日期**：2026-11-20（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 把提交、可读和提炼分开显示并对照误判率。

检查根版本、实际入口、注入和真实召回。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 85 | 10752 | — | — | 138993 |
| .js | source | 2 | 14612 | 12436 | 2254 | — |
| .ts | source | 52 | 16873 | 13219 | 2677 | — |
| .ts | test | 24 | 5598 | 4541 | 471 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/freehul/sgme/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/freehul/sgme/issues?q=is%3Aissue+created%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/freehul/sgme/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：从 SGME Git 根装入 DSH 后，如何核对管理入口连接预期记忆服务，且一次会话事实完成写入、提炼和跨会话读取？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · Git 根如何解析并挂载 DSH 记忆？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

根清单以自己为 Git 安装对象，将主入口和补丁指向同仓桥；补丁加载同名包，桥注册上下文、查看状态和查询命令。相较手工使用记忆网关客户端，可以从当前 DSH 工作中安排查询。实际解析若拿到独立 npm 包，必须另看那个版本及输出。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:2-18](https://github.com/freehul/sgme/blob/127095e80e12ae4095434611c833e55e371ef0ab/package.json#L2-L18)

Git 载具与 bridge 文件关系。

<details>
<summary>查看原文（17行）</summary>

```text
  "name": "dsh-sgme",
  "version": "0.6.3",
  "description": "SGME 仓库级 DSH 插件包装（真实插件包在 adapters/dsh/sgme-bridge/，dsh-sgme 已发布 npm）。本文件让 dsh plugin add github:freehul/sgme 直接可装，并让 dshfind 能推导出 npm 安装命令。",
  "repository": {
    "type": "git",
    "url": "git+https://github.com/freehul/sgme.git"
  },
  "homepage": "https://github.com/freehul/sgme#readme",
  "bugs": {
    "url": "https://github.com/freehul/sgme/issues"
  },
  "type": "module",
  "main": "adapters/dsh/sgme-bridge/lib/index.js",
  "dsh": {
    "bundle": {
      "patch": "./adapters/dsh/sgme-bridge/cordis.patch.yml"
    }
```

</details>

**依据 2 · 源码核查**：[adapters/dsh/sgme-bridge/package.json:2-4](https://github.com/freehul/sgme/blob/127095e80e12ae4095434611c833e55e371ef0ab/adapters/dsh/sgme-bridge/package.json#L2-L4)

独立桥的版本与身份。

```text
  "name": "dsh-sgme",
  "version": "0.6.9",
  "description": "SGME memory engine bridge for DeepSeek Harness — multi-agent shared long-term memory via HTTP.",
```

**依据 3 · 源码核查**：[adapters/dsh/sgme-bridge/src/index.ts:153-180](https://github.com/freehul/sgme/blob/127095e80e12ae4095434611c833e55e371ef0ab/adapters/dsh/sgme-bridge/src/index.ts#L153-L180)

上下文与 /sgme 命令。

<details>
<summary>查看原文（28行）</summary>

```text
  // 2. 画像首步注入（turn/start 拦截，对齐 dsh-agent-instructions 的 session/event 用法）
  const contextCtx = {
    on: ctx.on,
    logger: { info: logger.info, warn: logger.warn },
  }
  const projectHint = config.projectHint
    || (process.env.SGME_PROJECT_HINT ?? '')

  const disposeContext = registerContextInjection(contextCtx, client, {
    injectMode: config.injectMode,
    injectMaxTokens: config.injectMaxTokens,
    ...(config.roleInject !== undefined ? { roleInject: config.roleInject } : {}),
    searchLimit: config.searchLimit,
    eventSubscriber,
    ...(config.eventNotifyTypes ? { eventNotifyTypes: config.eventNotifyTypes } : {}),
    ...(projectHint ? { projectHint } : {}),
  })
  ctx.effect(() => disposeContext, 'sgme-context-injection')

  // 3. /sgme 命令（status 自检 + 检索）
  const commandsCtx = { commands: ctx.commands }
  registerSgmeCommand(commandsCtx, client, {
    searchLimit: config.searchLimit,
    baseUrl: config.baseUrl,
    agentKeySet: !!config.agentKey,
    adminKeySet: !!config.adminKey,
  })
  logger.info('命令已注册：/sgme（status 自检 + 检索）')
```

</details>

#### 缺口

- 未将 Git 载具装入宿主。
  **影响**：根和独立发布不可推断行为相同。
  **进一步探讨**：在隔离 profile 核实际解析源。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 一条回合交接怎样避免把写入和提炼混为一谈？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

桥在回合结束时打包已累积事件，向服务发起 append。空回执会记录失败并退出后续处理；接收状态可返回幂等，但提炼是后续动作，单次 API 回执不证明用户可召回。采用时回查原会话和关联服务记录。

#### 证据与依据

**依据 1 · 源码核查**：[adapters/dsh/sgme-bridge/src/index.ts:182-194](https://github.com/freehul/sgme/blob/127095e80e12ae4095434611c833e55e371ef0ab/adapters/dsh/sgme-bridge/src/index.ts#L182-L194)

按配置装入回合同步。

<details>
<summary>查看原文（13行）</summary>

```text
  // 4. turn/end 会话入库
  const syncCtx = {
    on: ctx.on,
    logger: { info: logger.info, warn: logger.warn },
  }
  const disposeSync = registerSessionSync(syncCtx, client, {
    agentId: config.agentId,
    syncOnTurnEnd: config.syncOnTurnEnd,
    turnBatchSize: config.turnBatchSize,
    ...(config.evolveEnabled !== undefined ? { evolveEnabled: config.evolveEnabled } : {}),
    ...(config.evolveMinRounds !== undefined ? { evolveMinRounds: config.evolveMinRounds } : {}),
  })
  ctx.effect(() => disposeSync, 'sgme-session-sync')
```

</details>

**依据 2 · 源码核查**：[adapters/dsh/sgme-bridge/src/session-sync.ts:321-343](https://github.com/freehul/sgme/blob/127095e80e12ae4095434611c833e55e371ef0ab/adapters/dsh/sgme-bridge/src/session-sync.ts#L321-L343)

返回空、成功和服务端幂等标识不同。

<details>
<summary>查看原文（23行）</summary>

```text
    const startedAt = payload.startedAt ?? messages[0]!.ts

    // 1. L0 写入
    const appendResp = await client.append({
      session_key: sessionKey,
      started_at: startedAt,
      content: l0Text,
      agent_id: config.agentId,
      ...(payload.endedAt ? { ended_at: payload.endedAt } : {}),
    })

    if (!appendResp) {
      ctx.logger.warn(`[SGME session-sync] append 失败：session=${sessionKey}`)
      return
    }

    ctx.logger.info(
      `[SGME session-sync] append 成功：session=${sessionKey} status=${appendResp.status}` +
      (appendResp.idempotent ? ' (幂等命中)' : '') +
      (appendResp.appended ? ' (追加段)' : ''),
    )

    // 2. 触发提炼（fire-and-forget，失败不阻塞）
```

</details>

#### 缺口

- 未模拟中断、重复回合或误关联。
  **影响**：无法确认服务去重和恢复在实际环境成立。
  **进一步探讨**：使用合成摘要查服务回读及重复处理。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 切换配置或服务异常时应怎样核对？

**研究主题**：依赖、兼容与流程、效果与总成本

#### 完整回答

前置上下文按角色与项目提示配置取回并准备注入，失败时应核对下轮是否重取。根安装元信息列出事务适配与回滚意图，不等于宿主已实测。运行依赖 DSH 和合适的服务权限；独立配置验证时使用可丢弃的合成数据。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:20-36](https://github.com/freehul/sgme/blob/127095e80e12ae4095434611c833e55e371ef0ab/package.json#L20-L36)

根工作坊元信息为声明。

<details>
<summary>查看原文（17行）</summary>

```text
  "dshWorkshop": {
    "schema": "omdsh-workshop-package/v1",
    "type": "plugin",
    "integration": {
      "protocol": "harness-profile",
      "artifact": "adapters/dsh/sgme-bridge/cordis.patch.yml"
    },
    "install": {
      "mode": "transactional",
      "adapter": "profile-bundle",
      "failurePolicy": "generation-rollback",
      "touchesCurrentBeforeActivation": false
    },
    "lifecycle": {
      "activation": "restart-profile",
      "dispose": "supported"
    },
```

</details>

**依据 2 · 源码核查**：[adapters/dsh/sgme-bridge/src/context.ts:363-390](https://github.com/freehul/sgme/blob/127095e80e12ae4095434611c833e55e371ef0ab/adapters/dsh/sgme-bridge/src/context.ts#L363-L390)

预取与失败重试边界。

<details>
<summary>查看原文（28行）</summary>

```text
  /** 预拉取画像 + 相关记忆（turn/start 触发，失败不置位，下轮重试）。 */
  const prefetch = (projectHint: string | undefined): void => {
    if (fetching) return
    fetching = (async () => {
      try {
        const [profile, related] = await Promise.all([
          client.inject({ mode: config.injectMode }),
          projectHint
            ? client.search({
                query: projectHint,
                scopes: ['memory'],
                limit: config.searchLimit,
              })
            : Promise.resolve(null),
          fetchRole(),
        ])
        const text = buildInjectionText(profile, related)
        if (text) {
          profileCache = { text, ts: Date.now() }
        }
      } catch (e) {
        ctx.logger.warn(`[SGME 画像预拉取失败] ${e instanceof Error ? e.message : String(e)}`)
      } finally {
        fetching = null
      }
    })()
  }

```

</details>

**依据 3 · 源码核查**：[adapters/dsh/sgme-bridge/src/index.ts:158-180](https://github.com/freehul/sgme/blob/127095e80e12ae4095434611c833e55e371ef0ab/adapters/dsh/sgme-bridge/src/index.ts#L158-L180)

项目上下文与单独 status。

<details>
<summary>查看原文（23行）</summary>

```text
  const projectHint = config.projectHint
    || (process.env.SGME_PROJECT_HINT ?? '')

  const disposeContext = registerContextInjection(contextCtx, client, {
    injectMode: config.injectMode,
    injectMaxTokens: config.injectMaxTokens,
    ...(config.roleInject !== undefined ? { roleInject: config.roleInject } : {}),
    searchLimit: config.searchLimit,
    eventSubscriber,
    ...(config.eventNotifyTypes ? { eventNotifyTypes: config.eventNotifyTypes } : {}),
    ...(projectHint ? { projectHint } : {}),
  })
  ctx.effect(() => disposeContext, 'sgme-context-injection')

  // 3. /sgme 命令（status 自检 + 检索）
  const commandsCtx = { commands: ctx.commands }
  registerSgmeCommand(commandsCtx, client, {
    searchLimit: config.searchLimit,
    baseUrl: config.baseUrl,
    agentKeySet: !!config.agentKey,
    adminKeySet: !!config.adminKey,
  })
  logger.info('命令已注册：/sgme（status 自检 + 检索）')
```

</details>

#### 缺口

- 未测服务不可达或更改工作区。
  **影响**：无法确认隔离、费用及退出清理。
  **进一步探讨**：分别查服务状态、注入和回合录入。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么时候能替代手工项目笔记？

**研究主题**：采用判断、新假设与验证

#### 完整回答

在两个隔离项目建立不同标记，比较手工笔记和服务回忆。记录成功写入、可检索和人工复核耗时，无法回回原始内容或权限不明时保留纸面记录。待验证并列显示写入确认、可读取和提炼阶段是否减少误判断。

#### 证据与依据

**依据 1 · 源码核查**：[adapters/dsh/sgme-bridge/src/session-sync.ts:324-343](https://github.com/freehul/sgme/blob/127095e80e12ae4095434611c833e55e371ef0ab/adapters/dsh/sgme-bridge/src/session-sync.ts#L324-L343)

可辨识写入回执。

<details>
<summary>查看原文（20行）</summary>

```text
    const appendResp = await client.append({
      session_key: sessionKey,
      started_at: startedAt,
      content: l0Text,
      agent_id: config.agentId,
      ...(payload.endedAt ? { ended_at: payload.endedAt } : {}),
    })

    if (!appendResp) {
      ctx.logger.warn(`[SGME session-sync] append 失败：session=${sessionKey}`)
      return
    }

    ctx.logger.info(
      `[SGME session-sync] append 成功：session=${sessionKey} status=${appendResp.status}` +
      (appendResp.idempotent ? ' (幂等命中)' : '') +
      (appendResp.appended ? ' (追加段)' : ''),
    )

    // 2. 触发提炼（fire-and-forget，失败不阻塞）
```

</details>

**依据 2 · 源码核查**：[adapters/dsh/sgme-bridge/src/index.ts:172-194](https://github.com/freehul/sgme/blob/127095e80e12ae4095434611c833e55e371ef0ab/adapters/dsh/sgme-bridge/src/index.ts#L172-L194)

状态与写入不同入口。

<details>
<summary>查看原文（23行）</summary>

```text
  // 3. /sgme 命令（status 自检 + 检索）
  const commandsCtx = { commands: ctx.commands }
  registerSgmeCommand(commandsCtx, client, {
    searchLimit: config.searchLimit,
    baseUrl: config.baseUrl,
    agentKeySet: !!config.agentKey,
    adminKeySet: !!config.adminKey,
  })
  logger.info('命令已注册：/sgme（status 自检 + 检索）')

  // 4. turn/end 会话入库
  const syncCtx = {
    on: ctx.on,
    logger: { info: logger.info, warn: logger.warn },
  }
  const disposeSync = registerSessionSync(syncCtx, client, {
    agentId: config.agentId,
    syncOnTurnEnd: config.syncOnTurnEnd,
    turnBatchSize: config.turnBatchSize,
    ...(config.evolveEnabled !== undefined ? { evolveEnabled: config.evolveEnabled } : {}),
    ...(config.evolveMinRounds !== undefined ? { evolveMinRounds: config.evolveMinRounds } : {}),
  })
  ctx.effect(() => disposeSync, 'sgme-session-sync')
```

</details>

#### 缺口

- 无真实模型收益、吞吐和延迟。
  **影响**：只能在合成范围试验。
  **进一步探讨**：检查两个项目误混入及本地回读。

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
