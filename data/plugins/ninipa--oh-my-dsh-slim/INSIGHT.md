# Oh My DSH Slim

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[1615b28](https://github.com/ninipa/oh-my-dsh-slim/tree/1615b2812099c7f964b632c33bbbdcfdca483ec9)

<!-- BEGIN META -->
[![GitHub ★ 20](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=20&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ninipa/oh-my-dsh-slim) [![npm 30d 2,500](https://img.shields.io/static/v1?label=npm+30d&message=2%2C500&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/oh-my-dsh-slim) [![最新发布 2026-11-18](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-18&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/oh-my-dsh-slim)
<!-- END META -->

> **功能**：为 DeepSeek Harness 提供可配置的后台专家预设与多席议会，可为角色选择模型及工具。

> **亮点**：[Q01](#research-q01) 的原生角色配置与 [Q03](#research-q03) 可见工具门槛组织专家、MCP 和多席模式。

> **主要限制**：[Q02](#research-q02) 的消息读回没有结算状态证明，[Q03](#research-q03) 的提示也不能替代每个子任务真实确认。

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
  - [Q01 · 原生预设怎样加载，哪些角色模型和配置可以生效？](#detail-section-11)
  - [Q02 · 如何读取后台子代理输出，工具字样是否证明已经结算？](#detail-section-12)
  - [Q03 · Council 和角色专用 MCP 如何启动，权限与消费有哪些边界？](#detail-section-13)
  - [Q04 · 何时值得试用，怎样验证专家分工不是多次重复？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要并行代码阅读和独立复核的维护者可复用角色配置及后台安排。

宿主原生单会话或手工委派也可完成同任务，预设简化重复配置与角色分配。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 原生预设 | 组织可续聊角色 | 依宿主版本和当前配置优先级 |
| 结果回读 | 查询直接子任务输出 | 读取到助手消息不证明已经结算 |
| 多席议会 | 收集多视角意见后合成 | 依实际工具挂载和所选模型 |
| 角色 MCP | 按配置作用域接入外部功能 | 需核其权限与信任，议会角色排除 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH 声明预设 | 必需 | 注册宿主角色 | 宿主检查或预设注册可能失败 |
| 模型和凭据 | 任务必需 | 发出委派模型请求 | 继承会话或配置有效线路 |
| 宿主 MCP 客户端 | 启用外部服务才需 | 按角色作用域挂载 | 尝试降级，首任务不一定有外部工具 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 选择预设 | 用户核查有效配置 | 新任务可见预期角色 |
| 处理任务 | 主宿主委派单个只读角色 | 等待实际结算并核资料 |
| 回退或比较 | 操作者查看实际结果后切回 | 保留配置及记录 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 宿主、模型权限资源 | 核预设及账户 | 具体消费未知 |
| 持续 | 多模型调用和上下文 | 核实交付、处理失败 | Council 条件变化影响次数 |
| 恢复 | 再次调用或等待资源 | 终止后台任务，切原生预设 | 恢复步骤仍需验收 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 角色工具与设置 | 声明式预设、原生角色和选项 | 任务质量相对提高 |
| 多席评估 | 可见条件和提示组织 | 实际独立性、终态准确及费用 |
| 按角色外部工具 | 作用域挂载 | 真实服务可达及授权 |

> **思考**：[Q02](#research-q02) 的消息读回没有结算状态证明，[Q03](#research-q03) 的提示也不能替代每个子任务真实确认。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 的原生角色配置与 [Q03](#research-q03) 可见工具门槛组织专家、MCP 和多席模式。

[Q02](#research-q02) 按父子关联限制读取；[Q03](#research-q03) 按工具可见和作用域限制能力显露。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的消息读回没有结算状态证明，[Q03](#research-q03) 的提示也不能替代每个子任务真实确认。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先用只读任务，核对提示、结算和内容，再判断扩展。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持声明式装配和作用域。任务完成、模型费用及外部连接仍缺实测。

- 已检查：作者 README、包清单、源码路径 README.zh.md、cordis.patch.yml、npm-package/lib/host-version.js、npm-package/lib/index.js、npm-package/preset/config.js、npm-package/preset/council-mode.js、npm-package/preset/preset.js、npm-package/preset/role-mcp.js、npm-package/preset/roles.js、npm-package/preset/subagent-result.js、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核对预设组装、角色路由、后台结果与 MCP；无安装、模型服务或真实宿主运行。
- 下一步：同宿主对照两个代码阅读任务，记录现有模型、可见工具、结算证据和实际结果。

**分析版本**

- **仓库**：[ninipa/oh-my-dsh-slim](https://github.com/ninipa/oh-my-dsh-slim)
- **版本号**：0.8.10（[固定提交 1615b28](https://github.com/ninipa/oh-my-dsh-slim/tree/1615b2812099c7f964b632c33bbbdcfdca483ec9)）
- **版本日期**：2026-11-18（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 建议以结算收据拦截提前汇总，再同宿主现有通知做对照。

同宿主对照两个代码阅读任务，记录现有模型、可见工具、结算证据和实际结果。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 17 | 4932 | — | — | 56454 |
| .js | example | 8 | 959 | 700 | 219 | — |
| .md | example | 2 | 50 | — | — | 240 |
| .js | source | 43 | 11023 | 8052 | 2311 | — |
| .mjs | source | 40 | 9110 | 7553 | 896 | — |
| .mjs | test | 23 | 4607 | 3911 | 424 | — |
| .cjs | test | 8 | 1292 | 1049 | 196 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-03），可前往 [GitHub Issues](https://github.com/ninipa/oh-my-dsh-slim/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：普通 DSH 代码维护任务使用声明式专家预设能得到怎样的后台协作，何时应继续用原生单会话？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 原生预设怎样加载，哪些角色模型和配置可以生效？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

面向需要并行代码阅读或实现协作的 DSH 用户。补丁装入预设、配置登记与伴随入口；预设 apply 实际注册宿主 agentPresets，释放时等待挂载并清理登记。角色表配置 spawn、可续聊后台和深度限制，复用原生角色运行时。模型和供应商要成对配置，否则采用会话的当前路由；合并后的角色过滤、提示和代理工具能力不自动随模型变化。配置优先取明确环境文件，其次命名配置或快照，再原生设置与旧 JSON，最后随包默认。原生设置页所见值可被更高档覆盖，查看有效配置比只看表单可靠。相比手工让宿主原生子代理接任务，插件提供可复用角色分工和配置组织，具体模型质量仍来自选择的模型及交付验收。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:21-32](https://github.com/ninipa/oh-my-dsh-slim/blob/1615b2812099c7f964b632c33bbbdcfdca483ec9/cordis.patch.yml#L21-L32)

不同宿主挂载条目及客户端归属。

<details>
<summary>查看原文（12行）</summary>

```text
# Exported subpaths mark preset/registry rows as non-client modules; only the
# bare root companion contributes the package's browser module. This prevents
# multiple active client sources from the same package on a full web host.
# The shipped npm package carries the same declaration; test/package.test.mjs
# verifies that the two export maps resolve the same source modules.
- insert:
    - id: preset-oh-my-dsh-slim
      name: 'oh-my-dsh-slim/preset'
    - id: oh-my-dsh-slim-profiles
      name: 'oh-my-dsh-slim/profile-registry'
    - id: oh-my-dsh-slim
      name: 'oh-my-dsh-slim'
```

</details>

**依据 2 · 源码核查**：[npm-package/preset/preset.js:793-817](https://github.com/ninipa/oh-my-dsh-slim/blob/1615b2812099c7f964b632c33bbbdcfdca483ec9/npm-package/preset/preset.js#L793-L817)

真实挂载、失败和卸载。

<details>
<summary>查看原文（25行）</summary>

```text
export function apply(ctx) {
  assertNativePresetRegistry(ctx);
  ctx.effect(() => {
    let disposed = false;
    let release;
    const registration = ctx.agentPresets.register(resolvedDefinition(ctx)).then(
      async (unregister) => {
        if (disposed) return await unregister();
        release = unregister;
        ctx.logger.info('oh-my-dsh-slim: preset "%s" registered (%d plugins)', PRESET_ID, plugins.length);
      },
      (error) => {
        ctx.logger.warn('oh-my-dsh-slim: preset registration failed: %s', String(error?.message ?? error));
      },
    );
    return async () => {
      disposed = true;
      await registration;
      if (release) {
        const unregister = release;
        release = undefined;
        await unregister();
      }
    };
  });
```

</details>

**依据 3 · 源码核查**：[npm-package/preset/preset.js:46-57](https://github.com/ninipa/oh-my-dsh-slim/blob/1615b2812099c7f964b632c33bbbdcfdca483ec9/npm-package/preset/preset.js#L46-L57)

角色行定义后台与深度。

<details>
<summary>查看原文（12行）</summary>

```text
/** One role tool: a ./roles.js row whose config carries the role definition. */
function roleRow(roleId, toolId, persona) {
  return {
    id: toolId,
    name: here('roles.js'),
    config: {
      provider: 'spawn',
      backgroundMode: 'continuable',
      maxDepth: 1,
      definition: { roleId, persona },
    },
  };
```

</details>

**依据 4 · 源码核查**：[npm-package/preset/roles.js:381-428](https://github.com/ninipa/oh-my-dsh-slim/blob/1615b2812099c7f964b632c33bbbdcfdca483ec9/npm-package/preset/roles.js#L381-L428)

模型回退分支及角色过滤。

<details>
<summary>查看原文（48行）</summary>

```text
  // A route is provider AND model, or neither. A half route cannot describe a
  // reachable target, and filling the missing half from the host would silently
  // pair one provider id with another provider's model id. Roles ship no route
  // (issue #11): an unset route means the child inherits the session's model.
  const model = roleConfig.model ?? config.agentOptions?.model;
  const provider = roleConfig.provider ?? config.agentOptions?.provider;
  const routed = text(model) && text(provider);
  if (routed) {
    agentOptions.provider = provider;
    agentOptions.model = model;
  } else if (text(model) !== text(provider)) {
    ctx?.logger?.warn?.(
      'oh-my-dsh-slim: role "' + row.roleId + '" configures only ' + (text(model) ? 'model' : 'provider') +
      '; a route needs both, so this role inherits the session model instead',
    );
  }
  // The host preflights `agentOptions` (route + effort) BEFORE it creates the
  // child, and rejects a level the effective model does not declare. On an
  // inherited route the effective model is the session's main model — which can
  // change between sessions — so forwarding the role's effort here would make a
  // new main model without that level REJECT the delegation before the
  // request-time fallback in subagent-roles can run. A pinned route keeps the
  // spawn-time effort (the card gates it against that exact model); an
  // inherited route leaves the child on the session's own effort, and
  // subagent-roles applies the role's level per request when the model supports
  // it. `effort` stays an adapter-owned token, never a baked-in vocabulary.
  const effort = roleConfig.effort ?? shipped.effort ?? config.agentOptions?.reasoningEffort;
  if (routed && text(effort) && effort !== 'none') agentOptions.reasoningEffort = effort;
  // maxTokens is a route capability as well (the host's AgentOptions are
  // provider/model/effort/maxTokens). On an inherited route the session's own
  // cap applies: a role-specific budget could exceed the new main model's
  // output limit and fail the call, so only a pinned route carries it.
  const maxTokens = roleConfig.maxTokens ?? config.agentOptions?.maxTokens;
  if (routed && typeof maxTokens === 'number') agentOptions.maxTokens = maxTokens;
  const persona = composeRolePersona(row.roleId, definition.persona, roleConfig.personaAppend, config.persona);
  const toolFilter = effectiveRoleFilter(row.roleId, roleConfig, definition);
  const toolName = text(definition.toolName) ? definition.toolName : row.toolName;
  return {
    row,
    roleId: row.roleId,
    toolName,
    description: text(definition.description) ? definition.description : row.description,
    enabled: roleEnabled(config, roleConfig, shipped),
    persona,
    agentOptions,
    toolFilter,
    mcps: roleConfig.mcps ?? [],
    stock: stockConfig(config, { agentOptions, persona, toolFilter, toolName }),
```

</details>

**依据 5 · 源码核查**：[npm-package/preset/config.js:292-315](https://github.com/ninipa/oh-my-dsh-slim/blob/1615b2812099c7f964b632c33bbbdcfdca483ec9/npm-package/preset/config.js#L292-L315)

实际配置读取优先次序。

<details>
<summary>查看原文（24行）</summary>

```text
export function loadConfig(ctx) {
  const defaults = readDefaults();
  const envPath = process.env.OH_MY_DSH_SLIM_CONFIG;
  const namedId = ctx && profileContexts.get(ctx);
  const named = envPath === undefined && namedId !== undefined ? ctx.get('omdsProfiles')?.read(namedId) : undefined;
  if (envPath === undefined && namedId !== undefined && named === undefined) throw new Error('oh-my-dsh-slim: named profile unavailable: ' + namedId);
  const snapshot = envPath === undefined ? (named ?? readProfileSnapshot()) : undefined;
  const nativeSettings = envPath === undefined && snapshot === undefined ? readHostConfig(ctx) : undefined;
  let user;
  let source;
  if (envPath !== undefined) {
    user = existsSync(envPath) ? readJson(envPath) : {};
    source = envPath;
  } else if (snapshot !== undefined) {
    user = snapshot;
    source = namedId !== undefined ? 'named profile: ' + namedId : 'profile snapshot: ' + join(profileSnapshotDir(), PROFILE_SNAPSHOT_NAME);
  } else if (nativeSettings !== undefined) {
    user = nativeSettings;
    source = 'DSH plugin settings: ' + SETTINGS_NS;
  } else {
    const path = userConfigPath();
    user = path && existsSync(path) ? readJson(path) : {};
    source = path ?? 'bundled defaults.json';
  }
```

</details>

#### 缺口

- 多模型在相同任务的实际交付质量和费用未知
  **影响**：不能借分工断言整体能力提升
  **进一步探讨**：用一项不涉及敏感信息的代码阅读任务，在同一宿主比较

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 如何读取后台子代理输出，工具字样是否证明已经结算？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

subagent_result 通过宿主会话查询读取直接子会话的视图，必须有调用 agent 和 sessionQuery。路径核对 session.parentSession 是否为当前父 ID；未找到会话或跨父范围直接报错。成功时取子代理自身最新助手消息，并不恢复子任务。代码在 parent 检查后直接返回最新消息，没有独立读取宿主任务 settled 状态。因而工具渲染的 final message 仍只是读取到的消息；在主流程中应先等待宿主结算通知，再取读并检查证据。没有消息时工具报告还未产生助手内容，这也只是单个观察，不提供精确排队或取消的结论。

#### 证据与依据

**依据 1 · 源码核查**：[npm-package/preset/subagent-result.js:130-168](https://github.com/ninipa/oh-my-dsh-slim/blob/1615b2812099c7f964b632c33bbbdcfdca483ec9/npm-package/preset/subagent-result.js#L130-L168)

读取父子鉴权、最新助手消息和无输出分支。

<details>
<summary>查看原文（39行）</summary>

```text
      render: (_args, value) => [{
        type: 'text',
        text: value.kind === 'result'
          ? `final message of ${value.subagentId}:\n${value.text}`
          : `${value.subagentId} has not produced any assistant message yet (log captured through seq ${value.capturedThroughSeq}); it is likely still running`,
      }],
    },
    isConcurrencySafe: () => true,
    async execute(args, exec) {
      const parent = exec.agent;
      if (!parent) throw new Error('subagent_result requires a calling agent (exec.agent was undefined)');
      const query = ctx.get('sessionQuery');
      if (query === void 0) {
        throw new Error('subagent_result: ctx.sessionQuery is not mounted (load @deepseek-ai/dsh-session-query-sqlite)');
      }
      // 0.2.2-rc.2 returns an agent name from the delegation tool; resolve it
      // through the host's own tree lookup before reading the Session surface.
      const target = await resolveSubagentTarget(ctx, parent, args.subagent_id, new AbortController().signal);
      let snapshot;
      try {
        snapshot = await query.readSurface(SessionId(target));
      } catch (error) {
        if (error?.code === 'SESSION_QUERY_SESSION_NOT_FOUND') {
          throw new Error(`subagent_result: no session "${args.subagent_id}" — check the id recorded when the subagent started`);
        }
        throw error;
      }
      // Authorization: only lanes this session spawned itself. The header is
      // immutable creation metadata, so parentSession is the spawn-time truth.
      if (snapshot.session.parentSession !== parent.id) {
        throw new Error(`subagent_result: session "${args.subagent_id}" is not a direct child of this session`);
      }
      const result = latestOwnAssistant(snapshot);
      if (result) return { ...result, subagentId: target };
      return {
        kind: 'no-assistant-message',
        subagentId: target,
        capturedThroughSeq: snapshot.capturedThroughSeq ?? 0,
      };
```

</details>

**依据 2 · 作者声明**：[README.zh.md:101-103](https://github.com/ninipa/oh-my-dsh-slim/blob/1615b2812099c7f964b632c33bbbdcfdca483ec9/README.zh.md#L101-L103)

作者规定 reported 不等于 settled，并要求正式结束后整合。

```text
委派默认后台且可续聊。独立任务一起派发，主代理不能重做运行中子任务或把中间回报当成完成。
**reported 不等于 settled**；正式结束通知后再整合。`subagent_result` 只读已结束子代理最终消息，
不唤醒子代理、不消耗额外模型回合。
```

#### 缺口

- 真实宿主后台终态与消息持久化时序未执行
  **影响**：过早汇总可能漏掉最后的子任务产物
  **进一步探讨**：在测试会话观察子任务结算通知与最终消息到达顺序

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · Council 和角色专用 MCP 如何启动，权限与消费有哪些边界？

**研究主题**：依赖、兼容与流程、效果与总成本、缺陷与关键质疑

#### 完整回答

Council 默认需要达到至少两个启用席位，代码还核当前 scope 中席位工具和合成器真实存在；若无装载则隐藏提示并发日志。其主流程在顶层插入提示策略，等待各席位结算和同题汇总主要依宿主和编排器遵守提示，不会仅因字符串说明就形成运行保障。若席位全部继承同一主模型，得到的是相同模型的多次采样，不应当作不同模型独立意见。额外席位与合成器发起各自模型调用，费用随账号模型和次数改变。

MCP 只为属于该预设且可续聊的许可角色按配置挂载，使用其具体 Agent 的宿主 MCP 客户端。当前源码不将 Council 席位或合成器纳入 MCP。首调用路按版本进行有限等待和 schema 刷新，失败后保留此前成功节点，不借失败强制所有角色阻塞。普通只读角色的内置工具限制不能保证它另外登记的远端 MCP 工具都是只读，采用者应核准服务和工具权限。

#### 证据与依据

**依据 1 · 源码核查**：[npm-package/preset/council-mode.js:66-102](https://github.com/ninipa/oh-my-dsh-slim/blob/1615b2812099c7f964b632c33bbbdcfdca483ec9/npm-package/preset/council-mode.js#L66-L102)

真实提示挂载按顶层与可见工具条件。

<details>
<summary>查看原文（37行）</summary>

```text
export async function apply(ctx, config = {}) {
  bindProfileContext(ctx, config.profileId);
  // One line per reason: a council that is configured active but unusable must
  // be visible in the host log, not look identical to "not enabled".
  const warned = new Set();
  const warnOnce = (key, message) => {
    if (warned.has(key)) return;
    warned.add(key);
    ctx.logger?.warn?.('oh-my-dsh-slim: ' + message);
  };
  ctx.systemPrompt.section({
    name: 'council-mode',
    order: 116.46,
    // The text is assembled from role ids only and carries no variables; keep
    // it literal so a host-side interpolation change can never abort a turn.
    interpolate: false,
    text: (context) => {
      // The section lives in the shared composition; only the top-level agent
      // is told to orchestrate a council.
      if (context?.agent === undefined || isSubagent(context.agent)) return '';
      let config;
      try {
        config = loadConfig(ctx);
      } catch {
        warnOnce('config', 'the council configuration is invalid; the Council Mode section is hidden (see the role-row error above)');
        return '';
      }
      const configured = councilSeats(config.roles);
      if (configured.length < MIN_COUNCIL_SEATS) return '';
      const seats = visibleSeats(ctx, context, configured);
      if (seats.length < MIN_COUNCIL_SEATS) {
        warnOnce('seats', 'council is configured active but only ' + String(seats.length) + ' of ' + String(configured.length) + ' seat tools are mounted; the Council Mode section is hidden');
        return '';
      }
      if (ctx.tools.get(COUNCIL_TOOL_NAME, context.scope) === undefined) {
        warnOnce('synth', 'council is configured active but the synthesizer tool is not mounted; the Council Mode section is hidden');
        return '';
```

</details>

**依据 2 · 作者声明**：[README.zh.md:105-128](https://github.com/ninipa/oh-my-dsh-slim/blob/1615b2812099c7f964b632c33bbbdcfdca483ec9/README.zh.md#L105-L128)

作者给出启用、同模型与成本条件。

<details>
<summary>查看原文（24行）</summary>

```text
## Council 议会（0.8.0）

三个只读议员席位加一个零工具合成器：把同一个问题交给多个模型独立分析，再合成一份带共识等级的
报告。默认全部关闭；**至少启用 2 个议员才算 Council**，只开 1 个时该席位是普通只读委派。

| 角色 | 工具 | 权限 | 默认 |
|---|---|---|---|
| councillor-alpha / beta / gamma | subagent_councillor_alpha / … | 只读（read/glob/grep，固定上限，只能收窄） | 关闭 |
| council | subagent_council | 零工具（合成专用） | 随席位派生 |

- 在设置卡片的 Council 分组里给每个议员选 provider/model/思考强度；建议三席使用不同模型。
- **未配置 provider/model 的席位继承当前会话模型**；如果所有席位都继承，议会只是同一模型的重复采样，卡片会给出提示。
- 合成器没有独立开关：≥2 席启用时自动挂载；席位全关时整个 Council 不出现（工具与提示段都没有）。
- 席位与合成器都不能使用 MCP（配置会拒绝 `mcps`），外部资料由主代理先抓取后放进问题里。
- 席位提示词可在席位的“高级”里追加（`personaAppend`）；提示词按字面量渲染，不要写 `{{变量}}`。
- 用法：在新会话里明确说“用 council 评估 …”或“让几个模型分别看 …”。编排模型会在同一条消息里
  并行派发、等全部席位返回后再调用合成器；普通问题不会自动触发，成本敏感时可直接说“不要用 council”。
- 成本：一次 Council 至少 4 个模型会话（3 议员 + 1 合成），是系统里最贵的路径，按需使用。
- 限制：固定 3 席；不支持任意席位数与模型 fallback 链；没有 `@council` 提及路由（用自然语言）。
  Council 段只注入顶层会话；冷恢复后的席位仍保持只读。
- 排障：如果卡片显示 Council 已启用但新会话里没有 `subagent_councillor_*` / `subagent_council`，先确认是新会话；
  宿主日志里的 `omds-council-mode` 警告会说明是席位工具还是合成器没有挂上。
- 其它已知边界：一次 Council 占用 3 席 + 1 合成器，与其它后台 lane 共享宿主 `maxActiveSubagents`（默认 8）；
  没有代码级超时或 kill-switch，卡住时需自行中止；per-seat MCP 是**有意禁止**（MCP 会绕过 `tools.restrict`）。
```

</details>

**依据 3 · 源码核查**：[npm-package/preset/role-mcp.js:103-155](https://github.com/ninipa/oh-my-dsh-slim/blob/1615b2812099c7f964b632c33bbbdcfdca483ec9/npm-package/preset/role-mcp.js#L103-L155)

按角色挂载、限时就绪与 schema 刷新。

<details>
<summary>查看原文（53行）</summary>

```text
    if (!belongs(agent) || !isContinuableAgent(agent)) return void 0;
    const loaded = loadConfig(ctx);
    const roleId = roleIdForAgent(agent);
    const role = loaded.roles[roleId];
    if (!role || role.enabled === false) return void 0;
    // Council seats are read-only and the synthesizer is tool-less. MCP tools
    // are appended to the assembly outside tools.restrict, so mounting them for
    // a council role would bypass that boundary. Config validation rejects a
    // non-empty mcps list too; this is the defense-in-depth half.
    if (!roleSupportsMcp(roleId)) return void 0;
    const names = [...new Set(role.mcps ?? [])].filter((id) => loaded.servers[id] !== undefined);
    if (!names.length) return void 0;
    const entry = { fibers: [], stopped: false, waited: false, ready: undefined };
    entries.set(agent, entry);
    // 0.2.1 and older build the tool list during prompt assembly and expose it
    // to the waterfall, so waiting there (and refreshing the snapshot) keeps
    // the bound independent of agent creation. 0.2.2 resolves the step's tool
    // set first; that wait moves to agent/created below.
    if (!preStepWait) {
      entry.unlisten = agent.ctx.on('system-prompt/assemble', async (assembly, context, next) => {
        if (!entry.waited && !entry.stopped) {
          entry.waited = true;
          let timer;
          const timeout = new Promise((resolve) => {
            entry.cancelWait = resolve;
            timer = setTimeout(resolve, MCP_WAIT_TIMEOUT_MS);
          });
          try {
            await Promise.allSettled([Promise.race([entry.ready, timeout])]);
          } finally {
            clearTimeout(timer);
            entry.cancelWait = undefined;
          }
          if (!entry.stopped) {
            // assemble has already captured its tool snapshot. Refresh only the
            // exact Agent's native MCP schemas, preserving all existing entries.
            for (const tool of agent.ctx.tools.schemas(context.agent ?? agent)) {
              if (tool.name.startsWith('mcp__') && !assembly.tools.some((item) => item.name === tool.name)) assembly.tools.push(tool);
            }
          }
        }
        return next();
      });
    }
    // Serialize clients, matching the legacy install order. Created observers
    // do not return this readiness promise: only the first step waits.
    entry.ready = Promise.resolve().then(async () => {
      for (const serverName of names) {
        if (disposed || entry.stopped) return;
        const fiber = agent.ctx.plugin(mcp, serverConfig(serverName, loaded.servers[serverName]));
        entry.fibers.push(fiber);
        await fiber.await();
      }
```

</details>

#### 缺口

- 配置阶段可见的 MCP 能力与真实服务器行为未验证
  **影响**：最近的权限和工具结果仍需使用者核对
  **进一步探讨**：仅用获准的只读服务核对工具列表，或不开启外部连接

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 何时值得试用，怎样验证专家分工不是多次重复？

**研究主题**：采用判断、新假设与验证

#### 完整回答

适合已有兼容宿主、愿意核对独立角色输出的代码维护者。先用单个只读角色完成仓库模块关系梳理，比较原生会话的引用准确度和人工复核量。确认后台任务都终止、证据完整且没有意外服务连接后，再考虑多席对照。失败后要先处理后台任务，切回原有宿主预设，保留原配置。环境文件、命名预设和原生设置是不同有效源，停用入口不自动删除文档。

假设为子代理结算提供显式收据并在进入综合前校验可以减少提前汇总。对相同的单读任务记录有无明确完成证据、合并被推翻和总模型用量；如果宿主已有通知覆盖得同样好，附加门槛不必要。

#### 证据与依据

**依据 1 · 源码核查**：[npm-package/preset/subagent-result.js:157-168](https://github.com/ninipa/oh-my-dsh-slim/blob/1615b2812099c7f964b632c33bbbdcfdca483ec9/npm-package/preset/subagent-result.js#L157-L168)

结果读回不检查任务状态，有可检验缺口。

<details>
<summary>查看原文（12行）</summary>

```text
      // Authorization: only lanes this session spawned itself. The header is
      // immutable creation metadata, so parentSession is the spawn-time truth.
      if (snapshot.session.parentSession !== parent.id) {
        throw new Error(`subagent_result: session "${args.subagent_id}" is not a direct child of this session`);
      }
      const result = latestOwnAssistant(snapshot);
      if (result) return { ...result, subagentId: target };
      return {
        kind: 'no-assistant-message',
        subagentId: target,
        capturedThroughSeq: snapshot.capturedThroughSeq ?? 0,
      };
```

</details>

**依据 2 · 源码核查**：[npm-package/preset/config.js:292-315](https://github.com/ninipa/oh-my-dsh-slim/blob/1615b2812099c7f964b632c33bbbdcfdca483ec9/npm-package/preset/config.js#L292-L315)

配置来源在切换与退出时不同。

<details>
<summary>查看原文（24行）</summary>

```text
export function loadConfig(ctx) {
  const defaults = readDefaults();
  const envPath = process.env.OH_MY_DSH_SLIM_CONFIG;
  const namedId = ctx && profileContexts.get(ctx);
  const named = envPath === undefined && namedId !== undefined ? ctx.get('omdsProfiles')?.read(namedId) : undefined;
  if (envPath === undefined && namedId !== undefined && named === undefined) throw new Error('oh-my-dsh-slim: named profile unavailable: ' + namedId);
  const snapshot = envPath === undefined ? (named ?? readProfileSnapshot()) : undefined;
  const nativeSettings = envPath === undefined && snapshot === undefined ? readHostConfig(ctx) : undefined;
  let user;
  let source;
  if (envPath !== undefined) {
    user = existsSync(envPath) ? readJson(envPath) : {};
    source = envPath;
  } else if (snapshot !== undefined) {
    user = snapshot;
    source = namedId !== undefined ? 'named profile: ' + namedId : 'profile snapshot: ' + join(profileSnapshotDir(), PROFILE_SNAPSHOT_NAME);
  } else if (nativeSettings !== undefined) {
    user = nativeSettings;
    source = 'DSH plugin settings: ' + SETTINGS_NS;
  } else {
    const path = userConfigPath();
    user = path && existsSync(path) ? readJson(path) : {};
    source = path ?? 'bundled defaults.json';
  }
```

</details>

**依据 3 · 作者声明**：[npm-package/lib/host-version.js:20-50](https://github.com/ninipa/oh-my-dsh-slim/blob/1615b2812099c7f964b632c33bbbdcfdca483ec9/npm-package/lib/host-version.js#L20-L50)

宿主兼容下界及作者的显式声明。

<details>
<summary>查看原文（31行）</summary>

```text
export const MIN_HOST_VERSION = '0.2.0-rc.2';
export const MAX_HOST_VERSION_EXCLUSIVE = '0.3.0-0';

/**
 * Core versions whose prereleases this release admits.
 *
 * npm's default rule (a comparator naming `0.2.0-rc.2` admits later `0.2.0`
 * prereleases only) stops at the first new patch core: `0.2.1-rc.2` is
 * "unsupported" even though it is inside the declared range. The 0.7.0 line
 * runs the same runtime channel on 0.2.0 and 0.2.1 (see
 * PLAN-DSH-0.2.1-PORT.md), so the prerelease test becomes an explicit
 * per-core allow-list instead of npm's implicit one.
 *
 * A prerelease of an admitted core is admitted, not verified: `VERIFIED_HOST_VERSIONS`
 * names the exact builds exercised here. A future 0.2.2-rc.1 needs a new
 * release that adds its core, preserving the "verify a new prerelease first"
 * policy. Stable versions are admitted by the range alone.
 *
 * NOTE: the host's own manifest gate uses `includePrerelease: true`; this list
 * is OUR runtime policy and the two must be reasoned about separately.
 */
export const ADMITTED_PRERELEASE_CORES = ['0.2.0', '0.2.1', '0.2.2'];

/**
 * Stable core version of the declarative preset line. Admission uses the
 * prerelease-aware minimum above, not this stable core marker.
 */
export const DECLARATIVE_PRESET_VERSION = '0.2.0';

/** Exact hosts verified with this line, newest first. */
export const VERIFIED_HOST_VERSIONS = ['0.2.2-rc.4', '0.2.2-rc.1', '0.2.1-rc.5', '0.2.1-rc.3', '0.2.1-rc.2', '0.2.0-rc.2'];
```

</details>

#### 缺口

- 节约与错误是否少于直接使用原生子代理未知
  **影响**：采用理由限于可控试用
  **进一步探讨**：在完全相同的输入和模型下对照核查内容和资源

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
