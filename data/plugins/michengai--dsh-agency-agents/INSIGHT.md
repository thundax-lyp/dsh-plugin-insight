# DSH Agency Agents

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[80e3689](https://github.com/MichengAI/dsh-agency-agents/tree/80e36898e4548e619b6cd4048d1aab5261239dfb)

<!-- BEGIN META -->
[![GitHub ★ 309](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=309&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/MichengAI/dsh-agency-agents) [![npm 30d 53,258](https://img.shields.io/static/v1?label=npm+30d&message=53%2C258&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@michengai/dsh-agency-agents) [![最新发布 2026-12-08](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-08&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@michengai/dsh-agency-agents)
<!-- END META -->

> **功能**：在 DSH 召唤专业角色或专家团，按模型路线分派并汇总成员意见。

> **亮点**：[Q01](#research-q01) 与 [Q02](#research-q02) 将专家身份、分工和模型参数组织为可复核调用。

> **主要限制**：[Q03](#research-q03) 的已接受、已产出和实际模型有独立判断，[Q04](#research-q04) 的兼容与采用未实测。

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

> **用途**：同一资料需要两种专业判断，主会话负责最终可复核交付。

在一个会话手工按要求分别评审，再合并。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

#### 可用能力

| 能力 | 用途 | 边界 |
| --- | --- | --- |
| 专家团 | 按角色调查资料 | 要求宿主子代理 |
| 当前语言 | 界面与内建名称回退 | 实际语言质量需审读 |

**流程与依赖**

#### 启动与依赖

| 依赖 | 用途 | 缺失时 |
| --- | --- | --- |
| DSH 子代理及可选团队服务 | 执行专家 | 调度不可用或改走普通路径 |
| 已授权模型 | 用指定路由运行成员 | 模型解析无法通过 |

#### 启动步骤

| 步骤 | 动作 | 验收 |
| --- | --- | --- |
| 检查 | 落实独立任务和允许模型 | 模型与成员可观察 |
| 执行 | 核各成员实际结果 | 有来源和明确终止 |
| 归档 | 各结果交回父会话 | 与单会话成本对照 |

**效果与成本**

#### 成本

| 阶段 | 资源 | 人工与未知 |
| --- | --- | --- |
| 首次 | 宿主及模型 | 环境核对 |
| 持续 | 多个模型请求 | 合并与验收时间待测 |

#### 效果

| 结果 | 证据 | 未知 |
| --- | --- | --- |
| 可分派专家 | 路由、角色和版本检查 | 专业性和质量 |
| 本地化 | 按 locale 匹配且回退 | 跨语言宿主实况 |

> **思考**：[Q03](#research-q03) 的已接受、已产出和实际模型有独立判断，[Q04](#research-q04) 的兼容与采用未实测。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 与 [Q02](#research-q02) 将专家身份、分工和模型参数组织为可复核调用。

[Q02](#research-q02) 配置先于派发，[Q03](#research-q03) 复用与新建各有明确边界。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 的已接受、已产出和实际模型有独立判断，[Q04](#research-q04) 的兼容与采用未实测。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 建议先试两项小型公开材料评审。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

1.4.5 重点为显示语言和回退，旧调度和成员结论保持。未运行宿主。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、package.json、src/i18n.ts、src/index.ts、CHANGELOG.md、src/team-engine.ts、src/client/index.ts、src/i18n.test.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：与最后成功源码 c26c8a760125be0da92c62941f999459733f3689 对照。未运行工具、真实模型、宿主或浏览器。
- 下一步：两专家最小样本同时记录模型、实际结论、引用、兼容和耗时。

**分析版本**

- **仓库**：[MichengAI/dsh-agency-agents](https://github.com/MichengAI/dsh-agency-agents)
- **版本号**：1.4.5（[固定提交 80e3689](https://github.com/MichengAI/dsh-agency-agents/tree/80e36898e4548e619b6cd4048d1aab5261239dfb)）
- **版本日期**：2026-12-08（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 测试冻结成员路线和交付状态能否降低人工合并成本。

两专家最小样本同时记录模型、实际结论、引用、兼容和耗时。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 674 | 161001 | — | — | 1442097 |
| .js | source | 4 | 7537 | 7152 | 348 | — |
| .ts | source | 76 | 16377 | 15090 | 566 | — |
| .mjs | source | 5 | 348 | 293 | 14 | — |
| .ts | test | 48 | 11179 | 10110 | 210 | — |
| .tsx | source | 9 | 1749 | 1663 | 34 | — |
| .tsx | test | 6 | 541 | 527 | 4 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/MichengAI/dsh-agency-agents/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 11](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=11&color=737b86&logo=github)](https://github.com/MichengAI/dsh-agency-agents/issues?q=is%3Aissue+created%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z) [![近30天关闭 11](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=11&color=737b86&logo=github)](https://github.com/MichengAI/dsh-agency-agents/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查 1.4.5 本地化和旧版团队调度结论。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 专家团如何发现并落到两种分发路径？

**研究主题**：功能与机制、场景与需求

#### 完整回答

适用场景是同一份材料需要两种独立专业判断且主会话负责统一交付。主会话通过 list 取启用团队，通过 get 读成员分工、协调说明和引擎状态。召唤时重新读取名册与专家目录，若修订不一致直接要求重读，避免用旧名册调度。具备宿主团队服务与相应代理能力时可以走原生入口，否则检查普通子代理 provider 及所需深度能力。选路失败可拒绝启动。与直接让同一会话分别评审两个角度相比，这里按角色组织独立执行，但简单同源任务可能只会增加协调。核验应记录选用模式、成员身份和各自有效证据。

1.4.5 更新本地化，专家名单仍由运行期工具按当前 locale 读出；非中文内建名称来自英文，缺描述时保留原文，不能将 UI 的多语言说成全人格翻译。

#### 证据与依据

**依据 1 · 源码核查**：[src/i18n.ts:225-239](https://github.com/MichengAI/dsh-agency-agents/blob/80e36898e4548e619b6cd4048d1aab5261239dfb/src/i18n.ts#L225-L239)

客户端及宿主使用的回退。

<details>
<summary>查看原文（15行）</summary>

```text
export function localizedDivision(division: string, locale: AgencyLocale): string {
  return divisionLabel(DIVISIONS[locale], division) ?? divisionLabel(EN_DIVISION, division) ?? division
}

/** 按当前语言取专家显示名。 */
export function localizedExpertName(expert: { readonly name: string; readonly nameEn: string }, locale: AgencyLocale): string {
  return personaLocale(locale) === 'en' ? expert.nameEn : expert.name
}

/** EN/PT/ES use the English description if present, otherwise the original. */
export function localizedExpertDescription(expert: { readonly description: string; readonly descriptionEn?: string }, locale: AgencyLocale): string {
  return personaLocale(locale) === 'en' && expert.descriptionEn !== undefined && expert.descriptionEn !== ''
    ? expert.descriptionEn
    : expert.description
}
```

</details>

**依据 2 · 源码核查**：[src/index.ts:1242-1260](https://github.com/MichengAI/dsh-agency-agents/blob/80e36898e4548e619b6cd4048d1aab5261239dfb/src/index.ts#L1242-L1260)

实际名册与团队状态。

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

#### 缺口

- 未运行实际宿主和成员
  **影响**：兼容、结果和费用仍未知
  **进一步探讨**：在隔离宿主用两份公开材料复核本题。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 团队覆盖和成员模型选择在哪个阶段生效？

**研究主题**：依赖、兼容与流程、贡献与相对优势、工程质量与复用

#### 完整回答

模型参数须在分发前解析，成员覆盖优先于团队默认，默认未填时可延续当前上下文。解析输入包括真实宿主 agent、目标成员、两层参数、取消信号及宿主的工具上下文。解析成功之后代码才选择原生或普通分发。修改某名成员的输入参数不保证该成员已经用新模型执行，特别是复用原生队友时。作者声明授权失败会阻断，但未按任何宿主组合实测。采用时应令一名成员沿用默认、另一名使用同一宿主明确允许的路由，并从可见执行记录比对，不能只看召唤参数。

1.4.4 作者验证了 DSH 0.2.3-alpha.4，包仍声明 0.2.2-rc.2 到 0.3.0 之前范围。沿用先解析模型、再查团队引擎的规则；本轮未对宿主版本实测。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:1299-1322](https://github.com/MichengAI/dsh-agency-agents/blob/80e36898e4548e619b6cd4048d1aab5261239dfb/src/index.ts#L1299-L1322)

先模型解析、后原生队。

<details>
<summary>查看原文（24行）</summary>

```text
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

**依据 2 · 作者声明**：[CHANGELOG.md:10-14](https://github.com/MichengAI/dsh-agency-agents/blob/80e36898e4548e619b6cd4048d1aab5261239dfb/CHANGELOG.md#L10-L14)

作者兼容记录。

```text
## [1.4.4] - 2026-12-07

- **Verified Compatibility with DeepSeek Harness `0.2.3-alpha.4`**:
  - **Full Host Compatibility**: Verified expert summoning, custom experts, expert teams, composer quick picker, and settings management on DeepSeek Harness `0.2.3-alpha.4` while preserving full backward compatibility down to `0.2.2-rc.2`;
  - **Support Matrix & Documentation**: Updated the host compatibility matrix, development dependencies, and multi-language README compatibility notes to cover `0.2.3-alpha.4`.
```

**依据 3 · 源码核查**：[package.json:24-38](https://github.com/MichengAI/dsh-agency-agents/blob/80e36898e4548e619b6cd4048d1aab5261239dfb/package.json#L24-L38)

依赖和入口。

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

#### 缺口

- 未运行实际宿主和成员
  **影响**：兼容、结果和费用仍未知
  **进一步探讨**：在隔离宿主用两份公开材料复核本题。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 复用队友和新建队友时怎样解释模型与回执？

**研究主题**：功能与机制、缺陷与关键质疑

#### 完整回答

原生调度可寻找同名且可续接的后代，运行中会先失败退出。如果找到可复用成员，任务正文通过消息交给既有会话；明确给出模型时，会比较现有配置，不符则提示沿用创建时路由。新建才把已解析模型参数传入启动。原生结果写的是接受委派并等待，普通路径则要求子任务返回 completed 后才取文本。主会话只在收到有材料依据的成员结论后才适合汇总。复用、启动确认、成员结论与取消各应留出独立观察位置，避免把迟到或重复输出计作交付。

固定源码再次确认原生复用通过给旧会话发消息并记录路由不一致提示。UI 本地化没有为复用成员换模型，也没有把接受派发变成成员已完成。

#### 证据与依据

**依据 1 · 源码核查**：[src/team-engine.ts:234-273](https://github.com/MichengAI/dsh-agency-agents/blob/80e36898e4548e619b6cd4048d1aab5261239dfb/src/team-engine.ts#L234-L273)

复用、启动和派发回执。

<details>
<summary>查看原文（40行）</summary>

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
                        });
                        launchedV2Ids.push(childId);
                    }
                    accepted = true;
                    launched.push(name);
                    args.signal.throwIfAborted();
                    return tx("委派已接受，等待成员结果。");
```

</details>

#### 缺口

- 未运行实际宿主和成员
  **影响**：兼容、结果和费用仍未知
  **进一步探讨**：在隔离宿主用两份公开材料复核本题。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何核对新宿主支持及对照收益？

**研究主题**：新假设与验证、采用判断、效果与总成本

#### 完整回答

首次成本是核对宿主、团队工具、允许模型及数据访问范围；持续成本是多路调用与主会话核对成员结论，故障成本是定位无结果成员并确认是否仍在运行。具体时间、token 与费用均未知。用两份可公开的独立材料分别实施两个成员评审，与单会话逐份评审保持同样合格标准，记录引用正确、遗漏、重复判断、停止和总等待。可检验假设是冻结成员路由及交付状态能降低核对成本。若实际成员模型无法复核，或合并成本抵消收益，就回到单会话，不仅凭作者版本支持升档。

增加语言切换和移动软键盘的对照：内建、多语言回退和用户自写专家分别检查，记录列表可滚动及启动成功，再单独观察输出与费用。

#### 证据与依据

**依据 1 · 作者声明**：[CHANGELOG.md:3-20](https://github.com/MichengAI/dsh-agency-agents/blob/80e36898e4548e619b6cd4048d1aab5261239dfb/CHANGELOG.md#L3-L20)

维护者记录本地化和移动特性。

<details>
<summary>查看原文（18行）</summary>

```text
## [1.4.5] - 2026-12-08

- **Fixed Expert Roster and UI Shell Displaying Chinese in Non-Chinese Host Locales** ([#51](https://github.com/MichengAI/dsh-agency-agents/issues/51)):
  - **English Fallback for Built-in Experts**: Across non-Chinese host languages (English, Japanese, Spanish, French, German, Russian, and Portuguese), all 331 built-in expert names, descriptions, and prompts now fall back to English instead of Chinese, with missing English description metadata filled in;
  - **Full 8-Locale UI Localization**: Localized settings navigation labels, Experts/Teams library tabs, all 22 division filter options and badges, smart task suggestion bar labels and reasons, `@` mention menu group headings, and modal close controls across all eight supported languages (`zh`, `en`, `ja`, `es`, `fr`, `de`, `ru`, `pt`);
  - **Locale Terminology Refinements**: Fixed the Spanish Paid Media category label (`Publicidad de pago`) and unified Brazilian Portuguese team terminology (`Equipe` / `Equipes de especialistas`).

## [1.4.4] - 2026-12-07

- **Verified Compatibility with DeepSeek Harness `0.2.3-alpha.4`**:
  - **Full Host Compatibility**: Verified expert summoning, custom experts, expert teams, composer quick picker, and settings management on DeepSeek Harness `0.2.3-alpha.4` while preserving full backward compatibility down to `0.2.2-rc.2`;
  - **Support Matrix & Documentation**: Updated the host compatibility matrix, development dependencies, and multi-language README compatibility notes to cover `0.2.3-alpha.4`.

## [1.4.3] - 2026-12-03

- **Fixed Expert Popover Misalignment and List Scrolling Under Mobile Soft Keyboards** ([#48](https://github.com/MichengAI/dsh-agency-agents/issues/48)):
  - **Anchored Above Trigger Within the Visible Area**: On mobile browsers such as iPhone Safari, when focusing the search box opens the soft keyboard or lifts the composer bar, the Experts popover now recalibrates its placement and clamps its height to remain cleanly anchored above the Experts button inside the visible area above the keyboard instead of drifting off-screen or hiding behind it;
  - **Scrollable Lists in Compressed Popups**: When available popup height is reduced by the soft keyboard, both the **Experts** list and the compact **Teams** list keep the mode tabs and search field fixed at the top while shrinking and scrolling the list region vertically so all matching entries remain reachable.
```

</details>

**依据 2 · 源码核查**：[src/client/index.ts:983-1014](https://github.com/MichengAI/dsh-agency-agents/blob/80e36898e4548e619b6cd4048d1aab5261239dfb/src/client/index.ts#L983-L1014)

系统视口和软键盘下可见范围。

<details>
<summary>查看原文（32行）</summary>

```text
  const vv = typeof window !== 'undefined' ? window.visualViewport : null
  const scrollX = typeof window !== 'undefined' ? (window.scrollX ?? 0) : 0
  const scrollY = typeof window !== 'undefined' ? (window.scrollY ?? 0) : 0
  return {
    // WebKit 在键盘自动滚屏时同时推进 window.scrollY 与 visualViewport.offsetTop；
    // 此时 getBoundingClientRect() 已在可视屏原点，仅扣除二者之差（如缩放平移）避免双倍扣减。
    left: Math.max(0, (vv?.offsetLeft ?? 0) - scrollX),
    top: Math.max(0, (vv?.offsetTop ?? 0) - scrollY),
    width: vv?.width ?? layout.width,
    height: vv?.height ?? layout.height,
  }
}

export function computeExpertMenuCoords(root: HTMLElement): ExpertMenuLayoutCoords {
  const rect = root.getBoundingClientRect()
  const layout = readLayoutViewport()
  const visible = readVisibleViewport(layout)
  const next = resolveExpertMenuPosition(rect, visible.height, visible.top)
  const width = Math.min(340, Math.max(0, visible.width - 24))
  const left = Math.max(visible.left + 12, Math.min(rect.left, visible.left + visible.width - 12 - width))
  const maxHeight = Math.min(360, next.maxHeight)
  return {
    menuLeft: Math.max(visible.left + 12 - rect.left, Math.min(0, visible.left + visible.width - 12 - width - rect.left)),
    position: next,
    coords: {
      placement: next.placement,
      left,
      // position: fixed 的 bottom 始终相对布局视口底边，不能用会随软键盘缩小的 visualViewport.height。
      bottom: Math.max(0, Math.floor(layout.height - rect.top + 4)),
      top: Math.max(0, Math.floor(rect.bottom + 4)),
      maxHeight,
    },
```

</details>

**依据 3 · 源码核查**：[src/i18n.test.ts:95-113](https://github.com/MichengAI/dsh-agency-agents/blob/80e36898e4548e619b6cd4048d1aab5261239dfb/src/i18n.test.ts#L95-L113)

作者测试对英语回退和用户专家的覆盖。

<details>
<summary>查看原文（19行）</summary>

```text

  it.each(['en', 'pt', 'es'] as const)('uses the English persona display fields for %s when provided', (locale) => {
    const stock = { name: '工程师', nameEn: 'Engineer', description: '原文', descriptionEn: 'English summary' }
    expect(localizedExpertName(stock, locale)).toBe('Engineer')
    expect(localizedExpertDescription(stock, locale)).toBe('English summary')
    expect(localizedExpertDescription({ ...stock, descriptionEn: '' }, locale)).toBe('原文')
    expect(localizedExpertDescription({ description: '原文' }, locale)).toBe('原文')
  })

  it('keeps the existing Chinese persona fields', () => {
    expect(localizedExpertName({ name: '工程师', nameEn: 'Engineer' }, 'zh')).toBe('工程师')
    expect(localizedExpertDescription({ description: '原文', descriptionEn: 'English summary' }, 'zh')).toBe('原文')
  })

  it.each(['zh', 'en', 'pt', 'es'] as const)('preserves custom persona data in %s', (locale) => {
    const custom = { name: 'Análise técnica', nameEn: 'Análise técnica', description: 'Não alterar $&', descriptionEn: '' }
    expect(localizedExpertName(custom, locale)).toBe(custom.name)
    expect(localizedExpertDescription(custom, locale)).toBe(custom.description)
  })
```

</details>

#### 缺口

- 未运行实际宿主和成员
  **影响**：兼容、结果和费用仍未知
  **进一步探讨**：在隔离宿主用两份公开材料复核本题。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
