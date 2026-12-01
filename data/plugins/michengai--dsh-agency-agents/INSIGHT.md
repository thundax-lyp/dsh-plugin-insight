# Agency Agents

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[c26c8a7](https://github.com/MichengAI/dsh-agency-agents/tree/c26c8a760125be0da92c62941f999459733f3689)

<!-- BEGIN META -->
[![GitHub ★ 295](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=295&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/MichengAI/dsh-agency-agents) [![npm 30d 56,069](https://img.shields.io/static/v1?label=npm+30d&message=56%2C069&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@michengai/dsh-agency-agents) [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@michengai/dsh-agency-agents)
<!-- END META -->

> **功能**：在 DSH 会话调用专家和专家团，并按团队或角色选择宿主授权的模型。

> **亮点**：[Q01](#research-q01) 固定职责和协调规则。[Q02](#research-q02) 执行分支前解析团队及成员模型。

> **主要限制**：[Q03](#research-q03) 已复用队友仍保留原模型，且委派回执先于结果。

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
  - [Q01 · 专家团如何发现并落到两种分发路径？](#detail-section-11)
  - [Q02 · 团队覆盖和成员模型选择在哪个阶段生效？](#detail-section-12)
  - [Q03 · 复用队友和新建队友时怎样解释模型与回执？](#detail-section-13)
  - [Q04 · 如何核对新宿主支持及对照收益？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：软件交付人员希望把同一评审按职责分给专家，再统一对照结论。

主会话以同一模型逐项评审并手工合并结论。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 名册查询 | 选择评审职责 | 名册和目录须同版本 |
| 队友分发 | 并行评审 | 启动与完成分开 |
| 成员模型 | 按职责选择路由 | 受宿主设置约束，复用队友保留创建时模型 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH | 必要 | 加载插件及调度 | 无宿主不可用 |
| 宿主 Agent Team | 原生路径必要 | 复用队友及任务消息 | 条件不足转普通子代理 |
| 宿主授权模型 | 覆写必要 | 解析模型 | 未启用时按作者说明拒绝显式覆写 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 定义 | 主会话查队伍并锁定评审范围 | 名册版本冲突时重新读取 |
| 分发 | 首次启动核对成员模型 | 复用说明与队友结果均需记录 |
| 汇总 | 等待成员结论再去重 | 任务号以及最终报告齐备 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 宿主和模型 | 选角色及设置许可 | 耗时未测 |
| 持续 | 多角色可能增加推理开销 | 等待与去重 | Token 和响应未测 |
| 恢复 | 单会话可继续分析 | 重新定范围 | 失败面未实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 团队协作 | 有两种实际分发路径 | 团队是否改善发现 |
| 模型分工 | 成员设置和复用说明可区分 | 是否降低总成本 |

> **思考**：[Q03](#research-q03) 已复用队友仍保留原模型，且委派回执先于结果。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 固定职责和协调规则。[Q02](#research-q02) 执行分支前解析团队及成员模型。

根补丁加载接口，运行依赖宿主工具集合及可用模型。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 已复用队友仍保留原模型，且委派回执先于结果。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 在新会话用非敏感评审材料测试两角色，每人确认模型及完成回执。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码识别执行分支和成员模型路由，真实宿主兼容与评审收益未验证。

- 已检查：作者 README、包清单、源码路径 src/index.ts、src/team-engine.ts、CHANGELOG.md、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包，关注团队分发、模型与实际交付，版本覆盖仅记载声明。
- 下一步：本次静态查证，未调用宿主或模型。

**分析版本**

- **仓库**：[MichengAI/dsh-agency-agents](https://github.com/MichengAI/dsh-agency-agents)
- **版本号**：1.4.1（[固定提交 c26c8a7](https://github.com/MichengAI/dsh-agency-agents/tree/c26c8a760125be0da92c62941f999459733f3689)）
- **版本日期**：2026-11-29（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 以同一材料比较双角色和单会话的去重后有效发现、等待时间以及模型消耗。

本次静态查证，未调用宿主或模型。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 674 | 160950 | — | — | 1440781 |
| .js | source | 4 | 7534 | 7149 | 348 | — |
| .ts | source | 76 | 16192 | 14919 | 556 | — |
| .mjs | source | 5 | 346 | 291 | 14 | — |
| .ts | test | 48 | 10338 | 9320 | 203 | — |
| .tsx | source | 9 | 1735 | 1649 | 34 | — |
| .tsx | test | 6 | 528 | 514 | 4 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/MichengAI/dsh-agency-agents/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 12](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=12&color=737b86&logo=github)](https://github.com/MichengAI/dsh-agency-agents/issues?q=is%3Aissue+created%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z) [![近30天关闭 12](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=12&color=737b86&logo=github)](https://github.com/MichengAI/dsh-agency-agents/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z)



统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：查明 1.4.1 的模型路由和旧版团队成果交付边界是否变化，建立有同材料基线的使用判据。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 专家团如何发现并落到两种分发路径？

**研究主题**：功能与机制、场景与需求

#### 完整回答

适用场景是同一份材料需要两种独立专业判断且主会话负责统一交付。主会话通过 list 取启用团队，通过 get 读成员分工、协调说明和引擎状态。召唤时重新读取名册与专家目录，若修订不一致直接要求重读，避免用旧名册调度。具备宿主团队服务与相应代理能力时可以走原生入口，否则检查普通子代理 provider 及所需深度能力。选路失败可拒绝启动。与直接让同一会话分别评审两个角度相比，这里按角色组织独立执行，但简单同源任务可能只会增加协调。核验应记录选用模式、成员身份和各自有效证据。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:1242-1260](https://github.com/MichengAI/dsh-agency-agents/blob/c26c8a760125be0da92c62941f999459733f3689/src/index.ts#L1242-L1260)

名册读取和主会话协调。

<details>
<summary>查看原文（19行）</summary>

```text
ctx.tools.register(localizeTeamTool(defineTool({ name: 'list_expert_teams', description: "列出已启用专家团。召唤前使用 get_expert_team 读取主理人规则及成员分工。", parameters: {}, output: teamOutput,
    async execute(_args, exec) {
        const locale = teamLocale();
        requireParent(exec, locale);
        const snapshot = await teamLibrary.snapshot();
        const teams = snapshot.teams.filter(team => snapshot.enabledTeams.includes(team.id)).map(team => localizeTeam(team, locale));
        return { report: JSON.stringify(teams.map(({ id, name, description }) => ({ id, name, description }))) };
    },
}), teamLocale));
ctx.tools.register(localizeTeamTool(defineTool({ name: 'get_expert_team', description: "读取已启用专家团的目标、分工和主理人提示词。当前主会话应先按该规则澄清任务，再调用 summon_expert_team，之后统一汇总。",
    parameters: { team: { type: 'string', required: true, description: "专家团稳定标识或完整名称。" } }, output: teamOutput,
    async execute(args, exec) {
        const locale = teamLocale();
        requireParent(exec, locale);
        const snapshot = await teamLibrary.snapshot();
        const team = requireTeam(snapshot, args.team, locale);
        const engine = resolveTeamEngine(ctx, exec.agent, maxDepth, locale).status;
        return { report: JSON.stringify({ ...team, engine, coordinator: effectiveCoordinator(team, locale), collaboration: teamCollaboration(team, locale), revision: snapshot.revision, instruction: teamText(locale, "确认目标与评审范围后立即将简报传给 summon_expert_team，相关资料路径可直接交给专家阅读，主理人不要预先读完整个项目。只有确实无法确定评审对象时才询问；用户已明确整体评审后不再反复确认。若 engine.recommendation 非空，简短建议开启 Agent Team，但不阻断普通调用、不自行修改配置。原生模式返回的是启动确认，必须等待实际成员结论后才汇总。") }) };
    },
```

</details>

**依据 2 · 源码核查**：[src/team-engine.ts:136-146](https://github.com/MichengAI/dsh-agency-agents/blob/c26c8a760125be0da92c62941f999459733f3689/src/team-engine.ts#L136-L146)

产品都有状态、模式和说明。

<details>
<summary>查看原文（11行）</summary>

```text
    const tx = (key: string, values?: readonly unknown[]) => teamText(locale, key, values);

    const compatible = isV2TeamService(service) && isV2SubagentTeamRuntime(subagents);
    if (!supported && !compatible)
        return { state: 'unsupported', mode: 'subagent', reason: tx("当前宿主未检测到兼容的 Agent Team 能力，使用普通子代理。"), recommendation: '' };
    if (!compatible || !toolsReady)
        return { state: 'disabled', mode: 'subagent', reason: tx("Agent Team 服务或当前会话工具尚未就绪。"), recommendation: tx("建议在插件页开启 Agent Team 的 Host 与 Web 层，并重新加载会话；未开启也可继续使用普通专家团。") };
    if (maxDepth !== undefined)
        return { state: 'enabled', mode: 'subagent', reason: tx("原生 Agent Team 暂不支持本插件配置的深度限制，本次使用普通子代理以保留该限制。"), recommendation: '' };
    return { state: 'enabled', mode: 'native', reason: tx("Agent Team 已启用，使用原生团队协作。"), recommendation: '' };
}
```

</details>

#### 缺口

- 宿主实际注入工具集合未知
  **影响**：不能确认每个版本的选路表现
  **进一步探讨**：在授权宿主的两种配置记录模式和完成输出

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 团队覆盖和成员模型选择在哪个阶段生效？

**研究主题**：依赖、兼容与流程、贡献与相对优势、工程质量与复用

#### 完整回答

模型参数须在分发前解析，成员覆盖优先于团队默认，默认未填时可延续当前上下文。解析输入包括真实宿主 agent、目标成员、两层参数、取消信号及宿主的工具上下文。解析成功之后代码才选择原生或普通分发。修改某名成员的输入参数不保证该成员已经用新模型执行，特别是复用原生队友时。作者声明授权失败会阻断，但未按任何宿主组合实测。采用时应令一名成员沿用默认、另一名使用同一宿主明确允许的路由，并从可见执行记录比对，不能只看召唤参数。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:1262-1283](https://github.com/MichengAI/dsh-agency-agents/blob/c26c8a760125be0da92c62941f999459733f3689/src/index.ts#L1262-L1283)

团队模型和按成员覆盖参数。

<details>
<summary>查看原文（22行）</summary>

```text
ctx.tools.register(localizeTeamTool(defineTool({ name: 'summon_expert_team', description: "按专家团配置并行委派。先读取 get_expert_team 的主理人规则；提供完整任务及资料。返回成员结果和冻结的汇总规则，由当前主会话完成最终交付，不额外启动团长。",
    parameters: {
        team: { type: 'string', required: true, description: "专家团稳定标识或完整名称。" },
        task: { type: 'string', required: true, description: "目标、约束和文件路径。不要粘贴源码、CSS、HTML 或带引号的代码，否则工具参数会变成非法 JSON。最多{0}字。" },
        provider: { type: 'string', description: "可选：团队默认 LLM provider ID（需与 model 成对提供）。不传时默认沿用当前会话模型；如需更换模型，请先通过 list_subagent_models 查询已授权路线（若该工具可用）。" },
        model: { type: 'string', description: "可选：团队默认模型 ID（需与 provider 成对提供）。" },
        reasoning_effort: { type: 'string', description: "可选：团队默认推理强度 ID（需同时提供 provider 与 model；省略时使用目标模型默认值）。" },
        member_models: {
            type: 'array',
            description: "可选：按团队成员覆盖模型配置，优先级高于团队默认模型。",
            items: {
                type: 'object',
                additionalProperties: false,
                properties: {
                    expert: { type: 'string', required: true, description: "团队成员的 slug 或显示名称。" },
                    provider: { type: 'string', description: "可选：该成员单独使用的 LLM provider ID（需与 model 成对提供）。" },
                    model: { type: 'string', description: "可选：该成员单独使用的模型 ID（需与 provider 成对提供）。" },
                    reasoning_effort: { type: 'string', description: "可选：该成员单独使用的推理强度 ID。" },
                },
            },
        },
    }, output: teamOutput,
```

</details>

**依据 2 · 源码核查**：[src/index.ts:1298-1322](https://github.com/MichengAI/dsh-agency-agents/blob/c26c8a760125be0da92c62941f999459733f3689/src/index.ts#L1298-L1322)

解析上下文在分发前进入。

<details>
<summary>查看原文（25行）</summary>

```text
        });
        const memberAgentOptions = await resolveTeamMemberModels({
            ctx: ctx as unknown as ModelSelectionContext,
            providerName: config.provider,
            agent: exec.agent,
            targets: teamTargets,
            teamRequest: {
                provider: args.provider,
                model: args.model,
                reasoning_effort: args.reasoning_effort,
            },
            memberModels: args.member_models,
            locale,
            teamLocale: locale,
            signal: exec.signal,
            toolSet: (exec as { toolSet?: unknown }).toolSet,
            toolStep: (exec as { toolStep?: unknown }).toolStep,
        });
        const engine = resolveTeamEngine(ctx, exec.agent, maxDepth, locale);
        if (engine.status.mode === 'native' && engine.service && engine.subagents) {
            const result = await dispatchNativeTeam({ team, locale, experts: catalog.experts, enabled: catalog.enabled, task: String(args.task ?? ''), revision: snapshot.revision,
                signal: exec.signal, agent: exec.agent!, service: engine.service, subagents: engine.subagents, ctx, provider: config.provider,
                memberAgentOptions,
                readPersona: async (expert, assetLocale) => sanitize((await personaSource.getPrompt(expert.slug, expert.division, assetLocale)).prompt) });
            return { report: JSON.stringify({ ...result, engine: engine.status }) };
```

</details>

**依据 3 · 作者声明**：[CHANGELOG.md:10-16](https://github.com/MichengAI/dsh-agency-agents/blob/c26c8a760125be0da92c62941f999459733f3689/CHANGELOG.md#L10-L16)

作者声明宿主授权边界。

```text
## [1.4.0] - 2026-11-27

- **Per-Task Model & Reasoning Selection for Experts and Teams via Natural Language** ([#47](https://github.com/MichengAI/dsh-agency-agents/issues/47)):
  - **Just Ask in Chat**: When summoning an expert, multiple experts, or an expert team, simply state the model or reasoning effort you want in plain language (for example, asking a reviewer to run with a lighter model or lower reasoning effort). When omitted, experts continue to inherit the current conversation's model.
  - **Flexible Batch & Team Overrides**: When calling multiple experts or a team together, you can set a default model for the whole group while assigning a different model or reasoning effort to specific experts or team members.
  - **Respects Host Allowlists & Clear Feedback**: Only models enabled under **Settings → Plugins → Subagent** are permitted. If subagent model selection is disabled or the requested model is not allowed, the request stops immediately with a clear message instead of silently falling back. Reusing an already active native teammate in the same conversation keeps its initial model and notes this in the result.
  - **Prerequisite**: Make sure subagent model selection is enabled and allowed models are checked under **Settings → Plugins → Subagent** (some minimal or custom setups keep this off by default).
```

#### 缺口

- 授权拒绝与时序未运行
  **影响**：默认路由、成员覆盖和拒绝效果待确认
  **进一步探讨**：使用宿主允许的空白测试任务验证

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 复用队友和新建队友时怎样解释模型与回执？

**研究主题**：功能与机制、缺陷与关键质疑

#### 完整回答

原生调度可寻找同名且可续接的后代，运行中会先失败退出。如果找到可复用成员，任务正文通过消息交给既有会话；明确给出模型时，会比较现有配置，不符则提示沿用创建时路由。新建才把已解析模型参数传入启动。原生结果写的是接受委派并等待，普通路径则要求子任务返回 completed 后才取文本。主会话只在收到有材料依据的成员结论后才适合汇总。复用、启动确认、成员结论与取消各应留出独立观察位置，避免把迟到或重复输出计作交付。

#### 证据与依据

**依据 1 · 源码核查**：[src/team-engine.ts:234-266](https://github.com/MichengAI/dsh-agency-agents/blob/c26c8a760125be0da92c62941f999459733f3689/src/team-engine.ts#L234-L266)

复用时核对实际配置，新建时传入模型。

<details>
<summary>查看原文（33行）</summary>

```text
                    if (existing) {
                        await v2Subagents.sendMessage(args.agent, existing.id, [{ type: 'text', text }], { signal: args.signal });
                        launchedV2Ids.push(existing.id);
                        if (memberOptions !== undefined) {
                            const liveOptions = agentsRegistry?.get?.(existing.id)?.options;
                            const sameRoute = liveOptions !== undefined
                                && liveOptions.provider === memberOptions.provider
                                && liveOptions.model === memberOptions.model
                                && liveOptions.reasoningEffort === memberOptions.reasoningEffort;
                            if (!sameRoute) {
                                notes.set(member.slug, tx("复用已存在的原生队友，继续沿用其创建时模型；当前显式指定的模型未重新生效。"));
                            }
                        }
                    }
                    else {
                        const childId = SessionId(randomUUID());
                        createdChildId = childId;
                        recordSubagentConfig(childId, {
                            slug: member.slug,
                            persona: member.persona,
                            toolFilter: { deny: [...EXPERT_TOOL_DENY] },
                            nativeTeammate: true,
                        }, args.ctx);
                        await v2Subagents.startActivation({
                            provider: args.provider,
                            label: member.name.slice(0, 180),
                            name,
                            childId,
                            parent: args.agent,
                            prompt: [{ type: 'text', text }],
                            ...(memberOptions === undefined ? {} : { agentOptions: memberOptions }),
                            signal: args.signal,
                            delivery: 'parent',
```

</details>

**依据 2 · 源码核查**：[src/team-engine.ts:268-273](https://github.com/MichengAI/dsh-agency-agents/blob/c26c8a760125be0da92c62941f999459733f3689/src/team-engine.ts#L268-L273)

返回已接受待成员结果。

```text
                        launchedV2Ids.push(childId);
                    }
                    accepted = true;
                    launched.push(name);
                    args.signal.throwIfAborted();
                    return tx("委派已接受，等待成员结果。");
```

#### 缺口

- 真实完成、取消和异常恢复未验证
  **影响**：不能把已接受用作交付判据
  **进一步探讨**：逐个记录成员结果、超时及取消状态

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何核对新宿主支持及对照收益？

**研究主题**：新假设与验证、采用判断、效果与总成本

#### 完整回答

首次成本是核对宿主、团队工具、允许模型及数据访问范围；持续成本是多路调用与主会话核对成员结论，故障成本是定位无结果成员并确认是否仍在运行。具体时间、token 与费用均未知。用两份可公开的独立材料分别实施两个成员评审，与单会话逐份评审保持同样合格标准，记录引用正确、遗漏、重复判断、停止和总等待。可检验假设是冻结成员路由及交付状态能降低核对成本。若实际成员模型无法复核，或合并成本抵消收益，就回到单会话，不仅凭作者版本支持升档。

#### 证据与依据

**依据 1 · 作者声明**：[CHANGELOG.md:3-8](https://github.com/MichengAI/dsh-agency-agents/blob/c26c8a760125be0da92c62941f999459733f3689/CHANGELOG.md#L3-L8)

作者列出新宿主支持与诊断变化。

```text
## [1.4.1] - 2026-11-29

- **Full Compatibility with DeepSeek Harness `0.2.3-alpha.3`**:
  - **Model Selection & Prompt Guidance Continuity**: Adapted expert and expert-team model selection, route discovery hints, and team collaboration checks to run reliably on DeepSeek Harness `0.2.3-alpha.3` (including PTC and step-scoped tool modes) while preserving full backward compatibility down to `0.2.2-rc.2`;
  - **Diagnostic Resilience**: Unexpected host tool-lookup failures now log a deduplicated warning per session instead of failing silently or flooding logs;
  - **Support Matrix & Documentation**: Aligned development dependencies, CI host compatibility matrix, and multi-language README compatibility notes to cover `0.2.3-alpha.3`.
```

**依据 2 · 源码核查**：[package.json:24-38](https://github.com/MichengAI/dsh-agency-agents/blob/c26c8a760125be0da92c62941f999459733f3689/package.json#L24-L38)

运行时范围和入口。

<details>
<summary>查看原文（15行）</summary>

```text
  "type": "module",
  "packageManager": "pnpm@11.22.0",
  "engines": {
    "node": "^22.19.0 || >=24.0.0",
    "dsh": ">=0.2.2-rc.2 <0.3.0-0"
  },
  "main": "lib/index.js",
  "types": "lib/index.d.ts",
  "exports": {
    ".": {
      "types": "./lib/index.d.ts",
      "default": "./lib/index.js"
    },
    "./client": {
      "default": "./lib/client.js"
```

</details>

**依据 3 · 源码核查**：[src/index.ts:1303-1318](https://github.com/MichengAI/dsh-agency-agents/blob/c26c8a760125be0da92c62941f999459733f3689/src/index.ts#L1303-L1318)

解析器收到两种工具上下文。

<details>
<summary>查看原文（16行）</summary>

```text
            targets: teamTargets,
            teamRequest: {
                provider: args.provider,
                model: args.model,
                reasoning_effort: args.reasoning_effort,
            },
            memberModels: args.member_models,
            locale,
            teamLocale: locale,
            signal: exec.signal,
            toolSet: (exec as { toolSet?: unknown }).toolSet,
            toolStep: (exec as { toolStep?: unknown }).toolStep,
        });
        const engine = resolveTeamEngine(ctx, exec.agent, maxDepth, locale);
        if (engine.status.mode === 'native' && engine.service && engine.subagents) {
            const result = await dispatchNativeTeam({ team, locale, experts: catalog.experts, enabled: catalog.enabled, task: String(args.task ?? ''), revision: snapshot.revision,
```

</details>

#### 缺口

- 无宿主运行和评审效果样本
  **影响**：无法确认兼容与节省成本
  **进一步探讨**：在固定模型与材料下记录对照

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
