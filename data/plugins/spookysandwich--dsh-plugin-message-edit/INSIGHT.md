# dsh-plugin-message-edit

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[8d6220a](https://github.com/SpookySandwich/dsh-plugin-message-edit/tree/8d6220a8b94569d9515f88ce6c2af4f10d58798d)

<!-- BEGIN META -->
[![GitHub ★ 33](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=33&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/SpookySandwich/dsh-plugin-message-edit) [![npm 30d 5,585](https://img.shields.io/static/v1?label=npm+30d&message=5%2C585&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-message-edit) [![最新发布 2026-11-22](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-22&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-message-edit)
<!-- END META -->

> **功能**：在 DeepSeek Harness 中编辑或重试历史提示并创建分支，通过版本计数器和树查看不同方案。

> **亮点**：[Q01](#research-q01) 以会话事件边界取回上下文，避免手工重建全部前缀。[Q03](#research-q03) 用版本控件回到原方案或不同分支。

> **主要限制**：[Q02](#research-q02) 停止旧分支可能先于新分支创建，外部执行结果无法从版本导航撤销，授权范围依赖实际部署确认。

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
  - [Q01 · 编辑历史提示如何保留当时上下文并让用户比较不同结果？](#detail-section-11)
  - [Q02 · 编辑、停止旧分支和重新运行各自会产生什么影响？](#detail-section-12)
  - [Q03 · 版本树和普通消息控件怎样挂载，故障时能否回到原会话？](#detail-section-13)
  - [Q04 · 什么情况下值得用版本树而非手工新会话？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：开发者想改写早期约束并对照原结果。合格结果是以正确历史重新生成，同时保留原提示和版本关系。

从旧会话复制必要上下文并手工开新会话。任务简单时人工记录开销可能更小。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 历史编辑 | 保持原版并重跑改版 | 已落定回合的用户文本 |
| 原提示重试 | 对照不同结果 | 分支会实际再生成 |
| 版本导航 | 回到原方案或其他分支 | 归档需激活，删除版本不可打开 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| DSH 会话和持久化服务 | 必需 | 建立和回查分支 | 不能确认创建 |
| Web 客户端槽位 | 编辑界面需要 | 注册控件及版本树 | 编辑或导航可能不可用 |
| 授权、隔离的试用环境 | 受控试用需要 | 避免真实外部影响 | 保留人工流程 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 准备 | 用户选可比较的两条提示 | 不依赖真实外部副作用 |
| 分叉 | 用户编辑已落定回合 | 新版使用正确前缀 |
| 核对 | 用户用版本树读回原、新结果 | 对不上时返回手工记录 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次使用 | 宿主和本地存储 | 核对兼容与安装 | 工时未知 |
| 持续使用 | 重跑的模型调用及会话资料 | 定位版本和比较 | 单轮费用未知 |
| 恢复 | 可能需要保留额外会话 | 手工回看原版与执行状态 | 恢复时间未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 回溯 | 源事件边界和新会话 | 实际宿主重启一致性 |
| 对照 | 版本导航与归档处理 | 大树响应和失败率 |
| 效率 | 避免手抄的机制 | 节时、词元或费用变化 |

> **思考**：[Q02](#research-q02) 停止旧分支可能先于新分支创建，外部执行结果无法从版本导航撤销，授权范围依赖实际部署确认。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 以会话事件边界取回上下文，避免手工重建全部前缀。[Q03](#research-q03) 用版本控件回到原方案或不同分支。

以可读父边界和独立版本标记区分历史关系，显示槽出现冲突时编辑入口单独降级。工作区附加失败独立处理。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 停止旧分支可能先于新分支创建，外部执行结果无法从版本导航撤销，授权范围依赖实际部署确认。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先用无外部副作用的临时会话比较两个提示并核对源会话。遇到分支错位或停止状态不明时返回手工记录。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码确认分支构建、持久化和控件接线。实际授权、跨版本恢复及节时尚未验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、lib/index.js、scripts/build-client.mjs、plugin.client.js、package.json、README.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：读取固定根包、Host 分支、Web 控件和兼容声明，聚焦无外部副作用的交互。
- 下一步：只检查源码与声明，未安装或执行宿主与目标插件。

**分析版本**

- **仓库**：[SpookySandwich/dsh-plugin-message-edit](https://github.com/SpookySandwich/dsh-plugin-message-edit)
- **版本号**：1.6.5（[固定提交 8d6220a](https://github.com/SpookySandwich/dsh-plugin-message-edit/tree/8d6220a8b94569d9515f88ce6c2af4f10d58798d)）
- **版本日期**：2026-11-22（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 用同一历史提示对照人工重开，检验版本标记能否减少找回旧结果的工时并保持前缀正确。

只检查源码与声明，未安装或执行宿主与目标插件。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 15 | 1741 | 1629 | 75 | — |
| .md | source | 29 | 2721 | — | — | 31486 |
| .js | source | 4 | 3313 | 2693 | 420 | — |
| .mjs | test | 11 | 2475 | 2257 | 69 | — |
| .mjs | example | 4 | 307 | 287 | 13 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-01），可前往 [GitHub Issues](https://github.com/SpookySandwich/dsh-plugin-message-edit/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：验证历史提示编辑、重试与版本导航怎样衔接 DSH 持久会话，识别原分支、应用副作用和宿主访问控制的边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 编辑历史提示如何保留当时上下文并让用户比较不同结果？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

开发者在同一个会话尝试不同约束时，想保留原方案并从特定回合重跑。用户编辑只接受已落定回合中的原用户消息文本块，形成目标回合开始前的边界；重试用该回合原提示。实际创建独立 Agent 会话并引用父会话已持久化的前缀，同时清除继承的任务队列。分支写入前缀后才安排新的用户回合，旧历史不会因这次分叉直接被改写。相对用户手抄历史到新聊天，提供固定起点和原方案的导航；合格结果是父分支和新分支均可回读、提示未重复。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:5-7](https://github.com/SpookySandwich/dsh-plugin-message-edit/blob/8d6220a8b94569d9515f88ce6c2af4f10d58798d/cordis.patch.yml#L5-L7)

以稳定 ID 加载根模块。

```text
- insert:
    - id: message-tree
      name: dsh-plugin-message-edit
```

**依据 2 · 源码核查**：[lib/index.js:97-131](https://github.com/SpookySandwich/dsh-plugin-message-edit/blob/8d6220a8b94569d9515f88ce6c2af4f10d58798d/lib/index.js#L97-L131)

文本编辑与原提示重试的共同回溯边界。

<details>
<summary>查看原文（35行）</summary>

```text
/** Edit a user message: rewind to before its turn, queue the edited prompt. */
function editPlan(operation, turns) {
  const turn = turns.find((candidate) => operation.eventSeq > candidate.startSeq && operation.eventSeq < candidate.endSeq);
  if (turn === undefined) throw new Error('所选消息不属于已落定回合。');
  if (turn.user === undefined || turn.user.seq !== operation.eventSeq) throw new Error('所选消息不是用户消息。');
  const before = turn.user.data.content[operation.blockIndex];
  if (before?.type !== 'text') throw new Error('所选用户消息块不是文本。');
  const edited = cloneUser(turn.user.data, replaceTextBlock(turn.user.data.content, operation.blockIndex, operation.text));
  return {
    boundary: turn.startSeq - 1,
    version: pairVersionEffect(operation.sessionId, {
      operation: 'edit',
      targetTurn: turn.turn,
      targetEventSeq: turn.user.seq,
      before: before.text,
      after: operation.text,
    }),
    queuedUsers: [edited],
  };
}

/** Regenerate a turn: rewind to before it, queue the original prompt again. */
function retryPlan(sessionId, turnNumber, turns) {
  const turn = turns.find((candidate) => candidate.turn === turnNumber);
  if (turn?.user === undefined) throw new Error('所选回合没有可重放的用户输入。');
  return {
    boundary: turn.startSeq - 1,
    version: pairVersionEffect(sessionId, {
      operation: 'retry',
      targetTurn: turn.turn,
      targetEventSeq: turn.user.seq,
      before: userText(turn.user.data),
    }),
    queuedUsers: [cloneUser(turn.user.data)],
  };
```

</details>

**依据 3 · 源码核查**：[lib/index.js:266-282](https://github.com/SpookySandwich/dsh-plugin-message-edit/blob/8d6220a8b94569d9515f88ce6c2af4f10d58798d/lib/index.js#L266-L282)

清继承队列并绑定父会话与边界。

<details>
<summary>查看原文（17行）</summary>

```text
  const setup = async (agentCtx, agent) => {
    // Rewinding before turn/start also rewinds before the durable inbox claim.
    // Clear BOTH inherited queues before publication can start the agent. The
    // original input and any queued follow-ups must not run in the new branch.
    agent?.inbox?.clear();
    if (agentPreset !== undefined) await presets.mount(agentCtx, agentPreset);
  };
  const seedOptions = branchSeedOptions(source, seed.inheritedLength);
  const child = await ctx.agents.create({
    sessionId: childId,
    seed: seed.events,
    parentSource: { sessionId: source.id, endSeq: Math.min(plan.boundary + 1, source.persistedEventCount) },
    ...seedOptions,
    meta: {
      ...source.header.cwd === undefined ? {} : { cwd: source.header.cwd },
      parentSession: source.id ?? source.header.id,
      ...seedOptions.meta,
```

</details>

**依据 4 · 源码核查**：[lib/index.js:306-315](https://github.com/SpookySandwich/dsh-plugin-message-edit/blob/8d6220a8b94569d9515f88ce6c2af4f10d58798d/lib/index.js#L306-L315)

持久化失败时退出新 Agent。

<details>
<summary>查看原文（10行）</summary>

```text
    agentOptions: options,
    setup,
  });
  try {
    await ctx.sessions.flush(child.agent.session);
    return child;
  } catch (error) {
    await child.dispose();
    throw error;
  }
```

</details>

**依据 5 · 源码核查**：[lib/index.js:564-584](https://github.com/SpookySandwich/dsh-plugin-message-edit/blob/8d6220a8b94569d9515f88ce6c2af4f10d58798d/lib/index.js#L564-L584)

落定边界、创建分支、应用团队设置和送入新消息。

<details>
<summary>查看原文（21行）</summary>

```text
      const record = sessionRecord(source.session);
      const events = record.events;
      const plan = planOperation(operation, events);
      const options = agentOptions(events, source.options);
      const attach = await resolveAttachSession(ctx, record, plan.version.effect.targetTurn);
      if (sessionRecordId(attach) !== record.id) {
        const turn = closedTurns(attach.events).find((candidate) => candidate.turn === plan.version.effect.targetTurn);
        if (turn === undefined) throw new Error('无法在父会话上定位同一回合。');
        plan.boundary = turn.startSeq - 1;
        plan.version.inverse.sessionId = sessionRecordId(attach);
      }
      const child = await createVersionAgent(ctx, attach, childId, plan, options);
      inverses.push(() => child.dispose());
      const teams = ctx.get('agentTeams');
      if (typeof teams?.setEnabled === 'function' && source.session.header.origin !== 'subagent') {
        await teams.setEnabled(child.agent, teams.isEnabled(source));
      }
      for (const message of plan.queuedUsers) child.agent.followup(message);
      inverses.length = 0;
      await attachToParentWorkspace(ctx, sessionRecordId(attach), childId);
      return { sessionId: childId, queuedTurns: plan.queuedUsers.length };
```

</details>

#### 缺口

- 当前宿主不同会话持久化格式的实际结果未测
  **影响**：可能影响重启后分支与父历史定位
  **进一步探讨**：用同一低风险合成会话验证两个分支及重启读回

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 编辑、停止旧分支和重新运行各自会产生什么影响？

**研究主题**：缺陷与关键质疑、工程质量与复用、效果与总成本

#### 完整回答

用户明确选停止旧分支时，服务先尝试停止同家族正在运行的回合；这发生在新分支计划之前。如果定位家族失败，回退到源会话。分支创建后有一组逆操作保护到排队阶段，送入新请求后则不继续按未提交操作回滚。工作区归属的附加动作失败可被忽略。版本树改变的是会话历史，不会逆转原回合已修改的文件或外部副作用；也不保证新旧 Agent 同一时刻的执行状态。根 Web 处理器解析并变更会话，但在该处理器范围内没有看到显式逐调用者会话授权，本轮未核实宿主的部署级控制。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:410-416](https://github.com/SpookySandwich/dsh-plugin-message-edit/blob/8d6220a8b94569d9515f88ce6c2af4f10d58798d/lib/index.js#L410-L416)

工作区附加失败不阻断分支。

```text
async function attachToParentWorkspace(ctx, parentId, childId) {
  try {
    const registry = ctx.get('workspaceRegistry');
    const workspace = registry?.list().find((w) => w.sessionIds.includes(parentId));
    if (workspace !== undefined) await workspace.attachSession(childId);
  } catch (error) {}
}
```

**依据 2 · 源码核查**：[lib/index.js:543-560](https://github.com/SpookySandwich/dsh-plugin-message-edit/blob/8d6220a8b94569d9515f88ce6c2af4f10d58798d/lib/index.js#L543-L560)

停止家族发生在创建分支之前。

<details>
<summary>查看原文（18行）</summary>

```text
async function stopFamilyTurns(ctx, sessionId) {
  let ids;
  try {
    ids = await familySessionIds(ctx, sessionId);
  } catch (error) {
    ids = [sessionId];
  }
  let stopped = 0;
  for (const id of ids) {
    if (await stopRunningTurn(ctx, id)) stopped += 1;
  }
  return stopped;
}

async function runOperation(ctx, operation) {
  const sourceId = sessionIdOf(operation.sessionId);
  if (operation.stopPrevious === true) await stopFamilyTurns(ctx, sourceId);
  return withSourceAgent(ctx, sourceId, async (source) => {
```

</details>

**依据 3 · 源码核查**：[lib/index.js:575-592](https://github.com/SpookySandwich/dsh-plugin-message-edit/blob/8d6220a8b94569d9515f88ce6c2af4f10d58798d/lib/index.js#L575-L592)

逆操作覆盖区间与排队后边界。

<details>
<summary>查看原文（18行）</summary>

```text
      const child = await createVersionAgent(ctx, attach, childId, plan, options);
      inverses.push(() => child.dispose());
      const teams = ctx.get('agentTeams');
      if (typeof teams?.setEnabled === 'function' && source.session.header.origin !== 'subagent') {
        await teams.setEnabled(child.agent, teams.isEnabled(source));
      }
      for (const message of plan.queuedUsers) child.agent.followup(message);
      inverses.length = 0;
      await attachToParentWorkspace(ctx, sessionRecordId(attach), childId);
      return { sessionId: childId, queuedTurns: plan.queuedUsers.length };
    } catch (error) {
      try {
        await recoverOperation(inverses);
      } catch (recoveryError) {
        throw new AggregateError([error, recoveryError], '版本操作及其恢复均失败。');
      }
      throw error;
    }
```

</details>

**依据 4 · 源码核查**：[lib/index.js:820-851](https://github.com/SpookySandwich/dsh-plugin-message-edit/blob/8d6220a8b94569d9515f88ce6c2af4f10d58798d/lib/index.js#L820-L851)

HTTP 工作范围，以宿主访问控制为独立验收条件。

<details>
<summary>查看原文（32行）</summary>

```text
async function handleRoute(ctx, request, response) {
  try {
    if (request.method === 'GET') {
      const url = new URL(request.url ?? MESSAGE_TREE_PATH, 'http://message-tree.local');
      respondJson(response, 200, await tree(ctx, sessionIdOf(url.searchParams.get('sessionId'))));
      return;
    }
    if (request.method === 'POST') {
      const body = await requestJson(request);
      // activate = make an archived version navigable again. Kept apart from
      // decodeOperation: it creates nothing, it only clears the archive flag.
      if (body !== null && typeof body === 'object' && body.action === 'activate') {
        respondJson(response, 200, await activateVersion(ctx, sessionIdOf(body.sessionId)));
        return;
      }
      respondJson(response, 200, await runOperation(ctx, decodeOperation(body)));
      return;
    }
    response.writeHead(405);
    response.end();
  } catch (error) {
    const message = error instanceof Error ? error.message : String(error);
    respondJson(response, error instanceof TypeError ? 400 : 409, { error: message });
  }
}

function apply(ctx) {
  ctx.effect(() => ctx.webServer.register({
    kind: 'exact',
    path: MESSAGE_TREE_PATH,
    handler: (request, response) => handleRoute(ctx, request, response),
  }), 'message-tree: HTTP route');
```

</details>

#### 缺口

- 多用户隔离和实际停机之后的状态未测
  **影响**：不能据 UI 表现采用在共享或有真实副作用的会话
  **进一步探讨**：仅在隔离环境用只计数的任务核对停止、分叉失败和宿主授权

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 版本树和普通消息控件怎样挂载，故障时能否回到原会话？

**研究主题**：工程质量与复用、功能与机制、贡献与相对优势

#### 完整回答

浏览器构建器把手写片段包成 DSH 模块。客户端只注册普通用户消息槽的编辑控件，并单独注册版本视图，注册冲突时可保留其他界面。宿主解析持久版本标记和轮次，缓存按当前事件数及会话对象更新。归档版本跳转前尝试激活，再等宿主会话列表出现；删除节点不会直接打开。界面读起来顺滑的潜力来自缓存与导航门槛，不能把作者的零延迟声明写成测量值；激活失败和宿主版本差异仍要人工核对。

#### 证据与依据

**依据 1 · 源码核查**：[scripts/build-client.mjs:47-57](https://github.com/SpookySandwich/dsh-plugin-message-edit/blob/8d6220a8b94569d9515f88ce6c2af4f10d58798d/scripts/build-client.mjs#L47-L57)

构建派生产物并检查同步。

<details>
<summary>查看原文（11行）</summary>

```text
const fragment = readFileSync(join(root, 'plugin.client.js'), 'utf8');
const out = PROLOGUE + fragment + EPILOGUE;
const target = join(root, 'lib', 'client.js');

if (process.argv.includes('--check')) {
  const current = readFileSync(target, 'utf8');
  if (current !== out) {
    console.error('lib/client.js is stale — run: node scripts/build-client.mjs');
    process.exit(1);
  }
  console.log('lib/client.js is up to date');
```

</details>

**依据 2 · 源码核查**：[plugin.client.js:658-677](https://github.com/SpookySandwich/dsh-plugin-message-edit/blob/8d6220a8b94569d9515f88ce6c2af4f10d58798d/plugin.client.js#L658-L677)

归档激活、删除节点和导航等待。

<details>
<summary>查看原文（20行）</summary>

```text
async function openVersionTarget(navigation, v) {
  if (!v || v.deleted || !navigation) return;
  if (v.archived) {
    try {
      await mutate({ action: 'activate', sessionId: v.sessionId });
      treeStore.invalidate();
    } catch (e) {}
  }
  openWhenListed(navigation, v.sessionId);
}

function openWhenListed(navigation, sessionId) {
  const list = navigation.list;
  const open = navigation.openVersion;
  if (!list || typeof list.getSnapshot !== 'function') { open(sessionId); return; }
  if (list.getSnapshot().byId[sessionId] !== undefined) { open(sessionId); return; }
  const stop = list.subscribe(function () {
    if (list.getSnapshot().byId[sessionId] !== undefined) {
      stop();
      open(sessionId);
```

</details>

**依据 3 · 源码核查**：[plugin.client.js:2032-2058](https://github.com/SpookySandwich/dsh-plugin-message-edit/blob/8d6220a8b94569d9515f88ce6c2af4f10d58798d/plugin.client.js#L2032-L2058)

用户消息控件和树视图独立注册。

<details>
<summary>查看原文（27行）</summary>

```text
    // Shadow only the plain user bubble; steering and context rows keep the
    // host renderer. A collision with another user-bubble plugin degrades to
    // "they win" rather than failing this plugin's other registrations.
    slots.inject('conversation.chat.node', function () {
      try {
        return slots.register(
          { name: 'conversation.chat.node', key: 'user', priority: -1 },
          UserMessageView
        );
      } catch (e) {
        console.warn('[dsh-plugin-message-edit] Failed to register the user-message view; editing is unavailable.', e);
        return function () {};
      }
    });

    slots.inject('conversation.view', function () {
      return slots.register(
        {
          name: 'conversation.view',
          id: 'message-tree',
          order: VIEW_ORDER,
          label: function () { return t('view'); },
          inject: function (sessionId) { return { sessionId: sessionId }; },
        },
        VersionsView
      );
    });
```

</details>

**依据 4 · 源码核查**：[lib/index.js:658-690](https://github.com/SpookySandwich/dsh-plugin-message-edit/blob/8d6220a8b94569d9515f88ce6c2af4f10d58798d/lib/index.js#L658-L690)

按当前事件数和对象判断缓存，读取持久版本记录。

<details>
<summary>查看原文（33行）</summary>

```text
const SESSION_CACHE_MAX = 500;
const sessionParsedCaches = new WeakMap();

async function sessionParsedData(ctx, record) {
  if (!record || !record.header) return { turns: [], effect: undefined, time: undefined };
  const id = record.header.id;
  let sessionParsedCache = sessionParsedCaches.get(ctx);
  if (!sessionParsedCache) sessionParsedCaches.set(ctx, sessionParsedCache = new Map());
  const live = ctx.sessions.get(id);
  // Header creation timestamps never change when a cold log grows. Read a
  // cold snapshot before caching by length; live logs expose a cheap count.
  const snapshot = live === undefined ? await loadSessionRecord(ctx, id) : undefined;
  const key = live === undefined ? snapshot.events.length : sessionEventCount(live);
  const cached = sessionParsedCache.get(id);
  if (cached !== undefined && cached.key === key && cached.live?.deref() === live) {
    return cached;
  }

  const source = snapshot ?? sessionRecord(live);
  const events = source.events;
  const turns = extractTurns(events);
  let effect;
  let time;
  try {
    const version = ownVersionEvent(source);
    effect = version?.effect;
    time = version?.time;
  } catch (error) {
    effect = undefined;
  }

  // Cache identity without keeping a disposed session's entire log alive.
  const entry = { key, live: live === undefined ? undefined : new WeakRef(live), turns, effect, time };
```

</details>

#### 缺口

- 大规模分支、重启后延迟及归档失败体验未测
  **影响**：不能证明树规模或宿主版本的稳定范围
  **进一步探讨**：在小树与大树分别核对加载、归档激活和原会话回退

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么情况下值得用版本树而非手工新会话？

**研究主题**：新假设与验证、采用判断、效果与总成本

#### 完整回答

在临时会话用两条无外部写入动作的提示分别建立原版和改版，对照手工复制同一前缀重开会话。量化前缀正确度、撤回旧分支耗时、导航人工步骤和额外模型开销。待验证假设是稳定版本标记减少找回原方案的时间，代价是额外会话、重跑调用与持续维护。若版本归属、停止状态或重新打开无法核对，回到手工保留原提示与两个独立会话。必要时先核实当前宿主配套，兼容清单不等于本次测试。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:74-79](https://github.com/SpookySandwich/dsh-plugin-message-edit/blob/8d6220a8b94569d9515f88ce6c2af4f10d58798d/package.json#L74-L79)

宿主兼容声明。

```text
  "peerDependencies": {
    "@deepseek-ai/dsh": ">=0.2.0-rc.2 <0.3.0-0 || 0.2.1-rc.2 || 0.2.1-rc.5 || 0.2.2-rc.1 || 0.2.2-rc.3 || 0.2.2-rc.4 || 0.2.2-rc.5 || 0.2.3-alpha.1 || 0.2.3-alpha.2"
  },
  "engines": {
    "dsh": ">=0.2.0-rc.2 <0.3.0-0 || 0.2.1-rc.2 || 0.2.1-rc.5 || 0.2.2-rc.1 || 0.2.2-rc.3 || 0.2.2-rc.4 || 0.2.2-rc.5 || 0.2.3-alpha.1 || 0.2.3-alpha.2"
  },
```

**依据 2 · 源码核查**：[lib/index.js:575-584](https://github.com/SpookySandwich/dsh-plugin-message-edit/blob/8d6220a8b94569d9515f88ce6c2af4f10d58798d/lib/index.js#L575-L584)

真实分支、重排请求和附加工作区。

<details>
<summary>查看原文（10行）</summary>

```text
      const child = await createVersionAgent(ctx, attach, childId, plan, options);
      inverses.push(() => child.dispose());
      const teams = ctx.get('agentTeams');
      if (typeof teams?.setEnabled === 'function' && source.session.header.origin !== 'subagent') {
        await teams.setEnabled(child.agent, teams.isEnabled(source));
      }
      for (const message of plan.queuedUsers) child.agent.followup(message);
      inverses.length = 0;
      await attachToParentWorkspace(ctx, sessionRecordId(attach), childId);
      return { sessionId: childId, queuedTurns: plan.queuedUsers.length };
```

</details>

**依据 3 · 作者声明**：[README.md:21-31](https://github.com/SpookySandwich/dsh-plugin-message-edit/blob/8d6220a8b94569d9515f88ce6c2af4f10d58798d/README.md#L21-L31)

作者声明的界面和版本管理用途。

<details>
<summary>查看原文（11行）</summary>

```text
## 功能

- **编辑并分叉**：修改过去的提问并发送，新分支会带着该轮 *之前* 的完整上下文重新生成。这是真正的回溯，而不是从末尾继续的 fork。分支沿用该对话的模型、推理等级、智能体预设与**智能体团队协作**设置。
- **版本计数**：一条消息存在多个版本时，下方出现 `‹ n/m ›`，左右箭头在各版本间即时切换。
- **版本树**：新增「版本」标签页，以图的方式展示所有分支，可平移、缩放、拖动。当前所在分支高亮，点击任意节点即可跳转。
- **零延迟与即时切换**：客户端家族级 SWR 缓存与乐观预加载，点击箭头或树节点切换版本 0ms 响应，无指示器闪烁或加载白屏。
- **高性能内存缓存**：宿主端内存解析缓存，消除重复磁盘 I/O 与日志重析，即便是深度分叉的庞大家族树也能毫秒级响应。
- **自动中止旧分支**：分叉时自动停止同家族中仍在流式生成的回复，避免浪费 Token 与计算资源。
- **重试**：不修改内容，直接重跑该轮（Claude 布局）。
- **复制**：把消息文本复制到剪贴板。
- **持久可靠**：每个分支都是真实会话，版本关系写入持久事件，重启后依旧完整。新分支自动归入父会话的工作区。
```

</details>

#### 缺口

- 无明确的任务成功率或单次开销
  **影响**：无法认定更省模型调用或工时
  **进一步探讨**：用无副作用提示比较两种方法的验证成本

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
