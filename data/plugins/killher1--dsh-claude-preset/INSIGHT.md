# DSH Claude Preset

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[9878fcd](https://github.com/killher1/dsh-claude-preset/tree/9878fcdbda2707f9f726262b7e9fd488b3e0d9d1)

<!-- BEGIN META -->
[![GitHub ★ 118](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=118&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/killher1/dsh-claude-preset) [![npm 30d 21,376](https://img.shields.io/static/v1?label=npm+30d&message=21%2C376&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-claude-preset) [![最新发布 2026-12-07](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-07&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-claude-preset)
<!-- END META -->

> **功能**：在 DeepSeek Harness 中提供 Claude Code 风格的 Agent 预设、规划引导与会话压缩。

> **亮点**：在选定预设内组织规划说明、工具描述和压缩格式，可沿用宿主工具与会话能力。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：工具文字与实际权限由不同层处理。压缩仍依赖原生消息形状，空摘要可能保留原输出。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 预设改变模型看到的什么？](#detail-section-11)
  - [Q02 · 切换预设、服务变更和规划有什么边界？](#detail-section-12)
  - [Q03 · 压缩模式、依赖和失败处理如何生效？](#detail-section-13)
  - [Q04 · 作者所示节时能否支撑试用？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：熟悉 Claude Code 工作方式，希望把规划与工具说明用于本机 DSH 的开发者。

保留 DSH 标准预设并手工增加工作方法说明。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| Agent 预设 | 提供独立工作提示 | 需要兼容 DSH 并明确选择 |
| 描述覆盖 | 改变模型看到的原生工具说明 | 不增加另一套执行器 |
| 规划引导 | 接入宿主的计划批准流程 | 真实审批取决于宿主配置 |
| 上下文压缩 | 使用结构化说明生成摘要 | 依赖原生引擎，解析可回退 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH 和 Agent 预设服务 | 必需 | 隔离并组合预设 | 无法加载预设 |
| 宿主工具与规划服务 | 使用相应能力时 | 动作和批准 | 查当前工具清单 |
| 基本压缩或可选 Weave | 压缩需要 | 构造历史摘要 | 降级或继续无压缩 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 使用独立 profile | 能切换并确定预设 |
| 对照 | 开发者核对相同小任务 | 计划与实际工具权限一致 |
| 退出 | 出现兼容或摘要错误时切回标准 | 用人工笔记继续任务 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 宿主与模型资源 | 确认工具及压缩模式 | 未量化 |
| 持续 | 模型上下文、输出与压缩 | 复核规划与续接 | 实际用量未知 |
| 失败恢复 | 保留原始会话 | 切回标准并找回遗漏 | 未测耗时 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 工作方式 | 独立 persona 与规划 | 行为稳定性和节时 |
| 工具说明 | 局部覆盖描述 | 实际权限与行为 |
| 历史压缩 | 替换摘要请求并提取输出 | 事实保留和实际成本 |

> **思考**：工具文字与实际权限由不同层处理。压缩仍依赖原生消息形状，空摘要可能保留原输出。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：在选定预设内组织规划说明、工具描述和压缩格式，可沿用宿主工具与会话能力。[Q01](#research-q01) [Q02](#research-q02)

预设子作用域的登记及注销可独立核对。摘要替换保留前缀消息，输出解析有明确回退。

<a id="detail-section-5"></a>

### 1.4 主要限制

工具文字与实际权限由不同层处理。压缩仍依赖原生消息形状，空摘要可能保留原输出。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先用隔离 profile 对照标准预设，复核批准结果、可用工具和实际摘要。出现意外执行或续接丢失信息时回原生预设。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码显示作用域提示和工具说明覆盖，以及基于 DSH 原生引擎的压缩替换。真实收益待测。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、index.js、tool-descriptions.js、compaction.js、README.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码的预设、描述覆盖、规划配置和压缩，不执行目标代码。
- 下一步：在可抛弃会话对照计划、工具权限、基础/定制摘要和合格交付。

**分析版本**

- **仓库**：[killher1/dsh-claude-preset](https://github.com/killher1/dsh-claude-preset)
- **版本号**：1.0.3（[固定提交 9878fcd](https://github.com/killher1/dsh-claude-preset/tree/9878fcdbda2707f9f726262b7e9fd488b3e0d9d1)）
- **版本日期**：2026-12-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

结构化的摘要可能减少接续任务漏读。将相同模型和任务下的事实保留、权限结果和实际用量与原生预设对照。[Q03](#research-q03) [Q04](#research-q04)

在可抛弃会话对照计划、工具权限、基础/定制摘要和合格交付。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 4 | 1194 | 869 | 142 | — |
| .md | source | 1 | 186 | — | — | 1998 |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/killher1/dsh-claude-preset/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 6](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=6&color=737b86&logo=github)](https://github.com/killher1/dsh-claude-preset/issues?q=is%3Aissue+created%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z) [![近30天关闭 6](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=6&color=737b86&logo=github)](https://github.com/killher1/dsh-claude-preset/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z)



统计日期：2026-12-09。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：固定 Claude Preset 在 DSH 中具体改变哪些模型可见行为，实际执行和上下文压缩依赖什么？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 预设改变模型看到的什么？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

熟悉 Claude Code 规划习惯的开发者，在 DSH 标准模式需要自己叠加工作说明。固定 bundle 新建独立预设，挂载本包并组合原生文件、搜索和其他工具。主模块让身份行为空，并注册作者打包的 persona 与搜索引导。它取宿主基础工具定义浅复制，在选中预设的 agent 子作用域只覆盖 description，同时保留原定义的执行字段。Bash 和 PowerShell 的描述保留宿主文字再追加指导，glob 和 grep 未替换其真实对象。

改变说明会改变模型可能选择的动作，实际执行、工具路由和模型提供方仍由各项宿主配置决定。预设也显式改动一些原生工具参数，例如文件工具禁用 applyPatch，不能把全部行为差异只归因于 persona。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:12-42](https://github.com/killher1/dsh-claude-preset/blob/9878fcdbda2707f9f726262b7e9fd488b3e0d9d1/cordis.patch.yml#L12-L42)

预设注册、本包模块和有差异的原生参数。

<details>
<summary>查看原文（31行）</summary>

```text
- insert:
    - id: preset-claude-code
      name: '@deepseek-ai/dsh-agent-preset'
      config:
        id: claude-code
        name: Claude Code
        description: Agent preset whose system prompt is Claude Code's own prompt text.
        order: 5
        plugins:
          - id: claude-code-prompt
            name: 'dsh-claude-preset'
          - id: agent-instructions
            name: '@deepseek-ai/dsh-agent-instructions'
            config:
              maxBytes: 65536
          - id: time-context
            name: '@deepseek-ai/dsh-time-context'
          - id: tool-bash
            name: '@deepseek-ai/dsh-tool-bash'
            disabled: !!js process.platform === 'win32'
          - id: tool-pwsh
            name: '@deepseek-ai/dsh-tool-pwsh'
            disabled: !!js process.platform !== 'win32'
          - id: tool-fs
            name: '@deepseek-ai/dsh-tool-fs'
            config:
              applyPatch: false
          - id: tool-fs-search
            name: '@deepseek-ai/dsh-tool-fs-search'
            config:
              sampleOverCapGlobResults: false
```

</details>

**依据 2 · 源码核查**：[index.js:52-76](https://github.com/killher1/dsh-claude-preset/blob/9878fcdbda2707f9f726262b7e9fd488b3e0d9d1/index.js#L52-L76)

身份、persona、搜索引导的实际注册。

<details>
<summary>查看原文（25行）</summary>

```text
export function apply(ctx) {
  // Empty text is dropped at render, so this only removes the harness identity line.
  ctx.effect(() => ctx.systemPrompt.section({
    name: 'harness:identity',
    order: ctx.systemPrompt.getSectionOrder('HARNESS_IDENTITY'),
    text: '',
  }), 'claude-code-prompt.identity()');

  ctx.effect(() => ctx.systemPrompt.section({
    name: 'deployment:persona-prefix',
    order: ctx.systemPrompt.getSectionOrder('DEPLOYMENT_PERSONA_PREFIX'),
    // Literal prose: the text is shipped verbatim, so no {{variable}} scanning.
    text: CLAUDE_CODE_PROMPT,
    interpolate: false,
  }), 'claude-code-prompt.persona()');

  ctx.effect(() => {
    const searchOrder = ctx.systemPrompt.getSectionOrder('TOOL_GREP')
      ?? ctx.systemPrompt.getSectionOrder('DEPLOYMENT_PERSONA_PREFIX');
    return ctx.systemPrompt.section({
      name: 'claude-code:search-guidance',
      order: searchOrder,
      text: SEARCH_TOOLS_GUIDANCE,
      interpolate: false,
    });
```

</details>

**依据 3 · 源码核查**：[index.js:179-194](https://github.com/killher1/dsh-claude-preset/blob/9878fcdbda2707f9f726262b7e9fd488b3e0d9d1/index.js#L179-L194)

复制宿主工具并只覆盖描述字段。

<details>
<summary>查看原文（16行）</summary>

```text
          for (const [toolName, buildDescription] of Object.entries(TOOL_DESCRIPTION_BUILDERS)) {
            const baseDef = shadowCtx.tools.get(toolName, presetKey);
            const prev = entry.tools.get(toolName);
            if (baseDef === prev?.baseDef) continue;
            if (prev !== undefined) {
              safeDispose(prev.dispose);
              entry.tools.delete(toolName);
            }
            if (baseDef !== undefined) {
              const shadowedDef = {
                ...baseDef,
                description: buildDescription(baseDef),
              };
              const dispose = agent.ctx.tools.register(shadowedDef, getRegistrationOptions(toolName));
              entry.tools.set(toolName, { baseDef, dispose });
            }
```

</details>

**依据 4 · 源码核查**：[tool-descriptions.js:152-167](https://github.com/killher1/dsh-claude-preset/blob/9878fcdbda2707f9f726262b7e9fd488b3e0d9d1/tool-descriptions.js#L152-L167)

命令行工具保留原说明再追加。

<details>
<summary>查看原文（16行）</summary>

```text
/**
 * Append Claude Code guidance after DSH's native tool description so runtime
 * sandbox, escalation, and spill-file contracts stay intact across DSH updates.
 */
function appendDescription(baseDef, fallbackIntro, guidance) {
  const base = typeof baseDef?.description === 'string' ? baseDef.description.trim() : '';
  return `${base.length > 0 ? base : fallbackIntro}\n\n${guidance}`;
}

function buildBashDescription(baseDef) {
  return appendDescription(baseDef, BASH_FALLBACK_INTRO, BASH_CLAUDE_GUIDANCE);
}

function buildPwshDescription(baseDef) {
  return appendDescription(baseDef, PWSH_FALLBACK_INTRO, PWSH_CLAUDE_GUIDANCE);
}
```

</details>

**依据 5 · 源码核查**：[tool-descriptions.js:245-262](https://github.com/killher1/dsh-claude-preset/blob/9878fcdbda2707f9f726262b7e9fd488b3e0d9d1/tool-descriptions.js#L245-L262)

覆盖列表排除 glob 和 grep。

<details>
<summary>查看原文（18行）</summary>

```text
 *
 * `glob` and `grep` are intentionally omitted so `dsh-tool-fs-search` retains
 * exact `ToolDefinition` object identity for overflow spill-file creation;
 * their Claude Code usage discipline lives in `SEARCH_TOOLS_GUIDANCE`.
 */
export const TOOL_DESCRIPTION_BUILDERS = Object.freeze({
  read: () => READ_DESCRIPTION,
  write: () => WRITE_DESCRIPTION,
  edit: () => EDIT_DESCRIPTION,
  bash: buildBashDescription,
  pwsh: buildPwshDescription,
  todo_write: () => TODO_WRITE_DESCRIPTION,
  ask_user_question: () => ASK_USER_QUESTION_DESCRIPTION,
  subagent: buildSubagentDescription,
  subagent_fork: buildSubagentForkDescription,
  web_fetch: () => WEB_FETCH_DESCRIPTION,
  web_search: buildWebSearchDescription,
});
```

</details>

#### 缺口

- 没有相同 DSH 版本的实际工具清单
  **影响**：不能确认运行权限和功能组合与某个基线完全一致
  **进一步探讨**：对照隔离 profile 的原生与新预设工具、参数和实际判断

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 切换预设、服务变更和规划有什么边界？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

宿主预设选择用于限定工具覆盖对象。插件在 Agent 创建时排队取得预设作用域；切换到别的预设时撤除覆盖，工具状态变化时会合并重同步并依基础定义替换旧对象。卸载路径移除跟踪的工具和提示覆盖。Web 覆盖工具另根据当前模型供应方能力选择可用性。

Plan Mode 是单独隔离的小组，使用宿主原生 Plan Mode 插件并替换计划说明。它要求在退出规划前等正式批准；固定代码表明此处配置了说明和宿主插件，审批执行强度还需在目标宿主验收。选择一个预设不会变成原生 Claude Code 运行时，也没有根据模型名选择一个新提供方。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:106-118](https://github.com/killher1/dsh-claude-preset/blob/9878fcdbda2707f9f726262b7e9fd488b3e0d9d1/index.js#L106-L118)

Web 工具受供应方能力限制。

<details>
<summary>查看原文（13行）</summary>

```text
    const getRegistrationOptions = (toolName) => {
      if (toolName === 'web_fetch') {
        return {
          when: ({ modelSelection }) => Boolean(shadowCtx.get('web')?.fetchReady(modelSelection.provider)),
        };
      }
      if (toolName === 'web_search') {
        return {
          when: ({ modelSelection }) => Boolean(shadowCtx.get('web')?.searchReady(modelSelection.provider)),
        };
      }
      return {};
    };
```

</details>

**依据 2 · 源码核查**：[index.js:120-127](https://github.com/killher1/dsh-claude-preset/blob/9878fcdbda2707f9f726262b7e9fd488b3e0d9d1/index.js#L120-L127)

撤除覆盖的生命周期。

```text
    const detachAgent = (agent) => {
      const entry = tracked.get(agent);
      if (entry === undefined) return;
      tracked.delete(agent);
      for (const record of entry.tools.values()) safeDispose(record.dispose);
      entry.tools.clear();
      for (const disposeSection of entry.sections) safeDispose(disposeSection);
      entry.sections.length = 0;
```

**依据 3 · 源码核查**：[index.js:202-222](https://github.com/killher1/dsh-claude-preset/blob/9878fcdbda2707f9f726262b7e9fd488b3e0d9d1/index.js#L202-L222)

创建和切换时分别登记与卸载。

<details>
<summary>查看原文（21行）</summary>

```text
    shadowCtx.on('agent/created', async ({ agent }) => {
      await enqueue(() => withPresetKey((key) => syncAgentsWithKey([agent], key)));
    });

    shadowCtx.on('session/event', (session, event) => {
      if (disposed || event?.type !== 'agent-preset/selected') return;
      const agent = shadowCtx.agents.get(session.id);
      if (agent === undefined) return;
      if (shadowCtx.agentPresets.composedPreset(agent.ctx) !== PRESET_ID) {
        syncing++;
        try {
          detachAgent(agent);
        } finally {
          syncing--;
        }
        return;
      }
      void enqueue(() => withPresetKey((key) => syncAgentsWithKey([agent], key))).catch((error) => {
        shadowCtx.logger.warn(`claude-code-prompt: failed to sync shadows on preset select: ${String(error)}`);
      });
    });
```

</details>

**依据 4 · 源码核查**：[index.js:224-248](https://github.com/killher1/dsh-claude-preset/blob/9878fcdbda2707f9f726262b7e9fd488b3e0d9d1/index.js#L224-L248)

合并工具变化通知。

<details>
<summary>查看原文（25行）</summary>

```text
    shadowCtx.on('tools/change', () => {
      if (disposed || syncing > 0 || tracked.size === 0 || changeScheduled) return;
      changeScheduled = true;
      queueMicrotask(() => {
        changeScheduled = false;
        if (disposed || tracked.size === 0) return;
        const remaining = [];
        syncing++;
        try {
          for (const agent of [...tracked.keys()]) {
            if (shadowCtx.agentPresets.composedPreset(agent.ctx) !== PRESET_ID) {
              detachAgent(agent);
            } else {
              remaining.push(agent);
            }
          }
        } finally {
          syncing--;
        }
        if (remaining.length === 0) return;
        void enqueue(() => withPresetKey((key) => syncAgentsWithKey(remaining, key))).catch((error) => {
          shadowCtx.logger.warn(`claude-code-prompt: failed to sync shadows on tools/change: ${String(error)}`);
        });
      });
    });
```

</details>

**依据 5 · 源码核查**：[cordis.patch.yml:57-82](https://github.com/killher1/dsh-claude-preset/blob/9878fcdbda2707f9f726262b7e9fd488b3e0d9d1/cordis.patch.yml#L57-L82)

原生规划小组与文本约束。

<details>
<summary>查看原文（26行）</summary>

```text
          - id: planning
            name: cordis:group
            group: true
            isolate:
              planMode: true
            config:
              - id: plan-mode
                name: '@deepseek-ai/dsh-plan-mode'
                config:
                  section: |
                    You are in plan mode. Stay in plan mode until the user approves your plan through exit_plan_mode or switches the session mode. Imperative language to implement changes means plan the implementation, not execute it. A user's conversational agreement — including an answer confirming something you asked — approves nothing and does not end plan mode; fold the confirmed decision into the plan and submit it through exit_plan_mode.

                    Explore first. Use non-mutating reads, searches, static analysis, and checks to ground the plan in the actual repository. Do not edit or write files, change configuration, run formatters or code generation that rewrites tracked files, commit, or otherwise carry out the plan. Prefer existing functions and patterns over new machinery.

                    The tool catalog stays the same across modes for request-cache stability. These plan-mode rules override any later tool description or guidance that suggests using mutation tools; those tools remain listed to keep the tool catalog unchanged. Do not use todo_write to track this planning phase: it tracks implementation after an approved plan, while the plan itself belongs in exit_plan_mode.

                    Resolve discoverable facts by inspection. Use ask_user_question only for user-owned choices or material ambiguity that inspection cannot answer. Do not ask the user where code lives or how current behavior works when you can find out.

                    Make the plan decision-complete and concise enough to scan quickly while detailed enough to execute without making design decisions:
                    - Begin with a **Context** section: explain why this change is being made — the problem or need it addresses, what prompted it, and the intended outcome.
                    - Include only your recommended approach, not all alternatives.
                    - Name the critical files to be modified (for changes that repeat a pattern across many files, describe the pattern once and list a few representative paths rather than enumerating every file or line number), and identify public API, schema, data-flow, edge-case, and failure-mode changes.
                    - Reference existing functions and utilities you found that should be reused, with their file paths.
                    - Include a **Verification** section describing how to test the changes end-to-end (running the code, tests, or tools).

                    When ready, call exit_plan_mode with the complete plan markdown, starting with a # title. Make exit_plan_mode the only and final tool call in that assistant response: it presents the plan for approval, and implementation begins only in a later step after approval. Do not paste the final plan as a plain reply or ask "should I proceed?" through prose or ask_user_question. If review rejects it, incorporate the feedback and present again. If the review channel is unavailable or aborted, stay in plan mode and ask the user to switch modes manually; do not proceed with implementation.
```

</details>

#### 缺口

- 没有权限、模式与作用域切换的实际验收
  **影响**：无法确定新 Host 事件顺序和已有任务是否都按预期切换
  **进一步探讨**：在本机测试两种预设切换及未审批动作的实际拒绝

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 压缩模式、依赖和失败处理如何生效？

**研究主题**：依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

压缩入口依赖宿主 LLM、计量和会话服务。Claude 模式继承 BasicCompactionEngine，通过代理 LLM 替换末位 user 消息的压缩说明，前缀保持原消息对象，最后从输出取摘要文字。该做法依赖基础引擎的消息形状。若末位身份不同，原指令不会换；若本应移除的分析块被剥掉后没有可用摘要或剩余正文，返回原块。因此题目所说的结构化输出不能当作强制 Schema 或数据脱敏保证。

可选择关闭、基本版或外部 Weave；外部接线不可用时尝试回宿主基本版，基础模块缺失或初始化失败时可能不装压缩。实际模式须看宿主日志和一次可核对的续接，而非只看设置。

#### 证据与依据

**依据 1 · 源码核查**：[compaction.js:23-30](https://github.com/killher1/dsh-claude-preset/blob/9878fcdbda2707f9f726262b7e9fd488b3e0d9d1/compaction.js#L23-L30)

压缩模块实际依赖。

```text
/** Cordis plugin name. */
export const name = 'compaction-claude-code';

/** Services required before instantiating the compaction backend. */
export const inject = ['llm', 'tokenMeter', 'sessions'];

const COMPACTION_BASIC_SPECIFIER = '@deepseek-ai/dsh-compaction-basic';
const COMPACTION_WEAVE_ENGINE_SPECIFIER = 'dsh-compaction-weave/engine';
```

**依据 2 · 源码核查**：[compaction.js:127-164](https://github.com/killher1/dsh-claude-preset/blob/9878fcdbda2707f9f726262b7e9fd488b3e0d9d1/compaction.js#L127-L164)

摘要提取、原块回退与末位消息形状约束。

<details>
<summary>查看原文（38行）</summary>

```text
export function extractSummaryBlocks(blocks) {
  if (!Array.isArray(blocks) || blocks.length === 0) return blocks;
  const rawText = blocks
    .filter((block) => block?.type === 'text' && typeof block.text === 'string')
    .map((block) => block.text)
    .join('\n');
  if (rawText.trim().length === 0) return blocks;

  // Remove analysis blocks first so any <summary> mention inside analysis is ignored.
  const withoutAnalysis = rawText.replace(/<analysis\b[^>]*>[\s\S]*?<\/analysis>/gi, '').trim();

  const matches = [...withoutAnalysis.matchAll(/<summary\b[^>]*>([\s\S]*?)<\/summary>/gi)];
  for (let i = matches.length - 1; i >= 0; i -= 1) {
    const inner = matches[i][1].trim();
    if (inner.length > 0) return [{ type: 'text', text: inner }];
  }

  const stripped = withoutAnalysis.replace(/<\/?summary\b[^>]*>/gi, '').trim();
  if (stripped.length > 0) return [{ type: 'text', text: stripped }];

  return blocks;
}

/**
 * Replace only the trailing `user` compaction directive message while keeping all
 * preceding `input.messages` untouched by reference for KV-cache prefix alignment.
 */
export function replaceTrailingCompactionInstruction(messages, instruction = CLAUDE_CODE_COMPACTION_INSTRUCTION) {
  if (!Array.isArray(messages) || messages.length === 0) return messages;
  const copy = [...messages];
  const lastIndex = copy.length - 1;
  const last = copy[lastIndex];
  if (last?.role !== 'user') return copy;
  copy[lastIndex] = Object.freeze({
    ...last,
    content: Object.freeze([{ type: 'text', text: instruction }]),
  });
  return copy;
```

</details>

**依据 3 · 源码核查**：[compaction.js:171-210](https://github.com/killher1/dsh-claude-preset/blob/9878fcdbda2707f9f726262b7e9fd488b3e0d9d1/compaction.js#L171-L210)

使用代理请求和原生引擎。

<details>
<summary>查看原文（40行）</summary>

```text
export function createClaudeCodeCompactionEngineClass(BasicCompactionEngine) {
  if (typeof BasicCompactionEngine !== 'function') {
    throw new TypeError('compaction-claude-code: expected BasicCompactionEngine constructor');
  }

  return class ClaudeCodeCompactionEngine extends BasicCompactionEngine {
    async summarize(input, agent, signal) {
      const origLlm = this.ctx.llm;
      const proxyLlm = Object.create(origLlm, {
        stream: {
          value(options) {
            const nextOptions = {
              ...options,
              messages: replaceTrailingCompactionInstruction(options?.messages, CLAUDE_CODE_COMPACTION_INSTRUCTION),
            };
            return origLlm.stream(nextOptions);
          },
          enumerable: true,
          configurable: true,
        },
      });
      const proxyCtx = Object.create(this.ctx, {
        llm: {
          value: proxyLlm,
          enumerable: true,
          configurable: true,
        },
      });
      const self = Object.create(this, {
        ctx: {
          value: proxyCtx,
          enumerable: true,
          configurable: true,
        },
      });
      const result = await super.summarize.call(self, input, agent, signal);
      return {
        ...result,
        summary: extractSummaryBlocks(result.summary),
      };
```

</details>

**依据 4 · 源码核查**：[compaction.js:402-447](https://github.com/killher1/dsh-claude-preset/blob/9878fcdbda2707f9f726262b7e9fd488b3e0d9d1/compaction.js#L402-L447)

关闭与外部模块降级。

<details>
<summary>查看原文（46行）</summary>

```text
export async function apply(ctx, config = {}) {
  const logInfo = (...args) => (typeof ctx.logger?.info === 'function' ? ctx.logger.info(...args) : console.info(...args));
  const logWarn = (...args) => (typeof ctx.logger?.warn === 'function' ? ctx.logger.warn(...args) : console.warn(...args));

  const mode = resolveCompactionMode(config);
  if (mode === 'off') {
    logInfo('compaction-claude-code: compaction disabled (mode=off); skipping registration');
    return;
  }

  // Strip plugin-only keys so BasicCompactionEngine's strict config key check does not reject them.
  const { enabled: _enabled, mode: _mode, compaction: _compaction, ...basicConfig } = config ?? {};

  try {
    if (mode === 'weave') {
      const { mod: weaveMod, error: weaveError } = await loadModule(ctx, COMPACTION_WEAVE_ENGINE_SPECIFIER);
      const weavePlugin = weaveMod?.default ?? (typeof weaveMod?.apply === 'function' ? weaveMod : undefined);
      if (weavePlugin !== undefined) {
        logInfo(`compaction-claude-code: delegating compaction to ${COMPACTION_WEAVE_ENGINE_SPECIFIER} (mode=weave)`);
        await mountCompactionPlugin(ctx, weavePlugin, basicConfig);
        return;
      }
      const weaveDetail = weaveError instanceof Error ? weaveError.message : String(weaveError ?? 'not found');
      logWarn(
        `compaction-claude-code: mode=weave requested, but ${COMPACTION_WEAVE_ENGINE_SPECIFIER} could not be loaded (${weaveDetail}); ` +
        'falling back to native DSH BasicCompactionEngine.',
      );
      const { Base: FallbackBase, error: fallbackError } = await loadBasicCompactionEngine(ctx);
      if (typeof FallbackBase !== 'function') {
        const detail = fallbackError instanceof Error ? fallbackError.message : String(fallbackError ?? 'unknown error');
        logWarn(`compaction-claude-code: unable to load ${COMPACTION_BASIC_SPECIFIER} (${detail}); continuing without compaction.`);
        return;
      }
      await mountCompactionPlugin(ctx, FallbackBase, basicConfig);
      return;
    }

    const { Base, error } = await loadBasicCompactionEngine(ctx);
    if (typeof Base !== 'function') {
      const detail = error instanceof Error ? error.message : String(error ?? 'unknown error');
      logWarn(
        `compaction-claude-code: unable to load ${COMPACTION_BASIC_SPECIFIER} (${detail}); ` +
        'Claude Code 9-section compaction is disabled and the preset will continue without it.',
      );
      return;
    }
```

</details>

**依据 5 · 源码核查**：[compaction.js:466-482](https://github.com/killher1/dsh-claude-preset/blob/9878fcdbda2707f9f726262b7e9fd488b3e0d9d1/compaction.js#L466-L482)

基本方法缺失及加载异常。

<details>
<summary>查看原文（17行）</summary>

```text
    if (typeof Base.prototype?.summarize !== 'function') {
      logWarn(
        `compaction-claude-code: ${COMPACTION_BASIC_SPECIFIER}'s BasicCompactionEngine.prototype.summarize is missing; ` +
        'falling back to default DSH compaction.',
      );
      await mountCompactionPlugin(ctx, Base, basicConfig);
      return;
    }

    const ClaudeCodeCompactionEngine = createClaudeCodeCompactionEngineClass(Base);
    await mountCompactionPlugin(ctx, ClaudeCodeCompactionEngine, basicConfig);
  } catch (error) {
    const detail = error instanceof Error ? error.message : String(error);
    logWarn(
      `compaction-claude-code: failed to initialize Claude Code compaction (${detail}); ` +
      'continuing without Claude Code compaction.',
    );
```

</details>

**依据 6 · 源码核查**：[cordis.patch.yml:147-154](https://github.com/killher1/dsh-claude-preset/blob/9878fcdbda2707f9f726262b7e9fd488b3e0d9d1/cordis.patch.yml#L147-L154)

压缩服务隔离和独立挂载。

```text
            isolate:
              compaction: true
              toolResultPruner: true
            config:
              - id: compaction-basic
                name: 'dsh-claude-preset/compaction'
              - id: command-compact
                name: '@deepseek-ai/dsh-command-compact'
```

#### 缺口

- 未确认目标宿主原生引擎及模型实际摘要格式
  **影响**：无法判断该模式下历史续接、成本或输出是否丢失
  **进一步探讨**：用虚构会话在标准和定制模式对照必要事实、未完成项与真实用量

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 作者所示节时能否支撑试用？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

作者给出同一模型与提示任务的两组总耗时和 token，但 README 没展示重复次数、测试环境、完整日志或等价交付验收。一次作者对照可以解释为什么值得检查，不能推出其他任务会获得相同下降。初始接入需核对宿主版本、基本压缩能力和工具清单；持续成本包括更多或更少的模型上下文、摘要遗漏返工和会话维护。

有相同工作方法偏好的 DSH 用户可在可抛弃 profile 用固定模型执行相同的小任务，先核对计划批准和工具行为，再比较相同验收标准的工时与成本。若上下文压缩无法正确续接或出现权限与工具差异，切回原生预设。保存必要事实的压缩格式可能更适合代码交接，能否减少返工要与未改动的基本引擎对照。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:10-18](https://github.com/killher1/dsh-claude-preset/blob/9878fcdbda2707f9f726262b7e9fd488b3e0d9d1/README.md#L10-L18)

作者单任务对照数字和声明范围。

```text
## 实测对比（DeepSeek V4.1 1017）

在同一模型、同一提示词任务（制作“鹈鹕骑自行车”交互网页）下的实测结果：

| 指标 | 标准模式 | 插件模式 (`dsh-claude-preset`) | 提升幅度 |
| --- | --- | --- | --- |
| **任务总耗时** | 11 分 26 秒 (686s) | **6 分 23 秒 (383s)** | **快 44.2%** |
| **Token 总用量** | 5,370,913 tok | **2,292,784 tok** | **省 57.3%** |
| **输出 Token** | 83,010 tok | **56,574 tok** | **省 31.8%** |
```

**依据 2 · 源码核查**：[index.js:179-194](https://github.com/killher1/dsh-claude-preset/blob/9878fcdbda2707f9f726262b7e9fd488b3e0d9d1/index.js#L179-L194)

描述调整保持底层工具定义。

<details>
<summary>查看原文（16行）</summary>

```text
          for (const [toolName, buildDescription] of Object.entries(TOOL_DESCRIPTION_BUILDERS)) {
            const baseDef = shadowCtx.tools.get(toolName, presetKey);
            const prev = entry.tools.get(toolName);
            if (baseDef === prev?.baseDef) continue;
            if (prev !== undefined) {
              safeDispose(prev.dispose);
              entry.tools.delete(toolName);
            }
            if (baseDef !== undefined) {
              const shadowedDef = {
                ...baseDef,
                description: buildDescription(baseDef),
              };
              const dispose = agent.ctx.tools.register(shadowedDef, getRegistrationOptions(toolName));
              entry.tools.set(toolName, { baseDef, dispose });
            }
```

</details>

**依据 3 · 源码核查**：[compaction.js:171-210](https://github.com/killher1/dsh-claude-preset/blob/9878fcdbda2707f9f726262b7e9fd488b3e0d9d1/compaction.js#L171-L210)

可与原生引擎比较的提示和后处理。

<details>
<summary>查看原文（40行）</summary>

```text
export function createClaudeCodeCompactionEngineClass(BasicCompactionEngine) {
  if (typeof BasicCompactionEngine !== 'function') {
    throw new TypeError('compaction-claude-code: expected BasicCompactionEngine constructor');
  }

  return class ClaudeCodeCompactionEngine extends BasicCompactionEngine {
    async summarize(input, agent, signal) {
      const origLlm = this.ctx.llm;
      const proxyLlm = Object.create(origLlm, {
        stream: {
          value(options) {
            const nextOptions = {
              ...options,
              messages: replaceTrailingCompactionInstruction(options?.messages, CLAUDE_CODE_COMPACTION_INSTRUCTION),
            };
            return origLlm.stream(nextOptions);
          },
          enumerable: true,
          configurable: true,
        },
      });
      const proxyCtx = Object.create(this.ctx, {
        llm: {
          value: proxyLlm,
          enumerable: true,
          configurable: true,
        },
      });
      const self = Object.create(this, {
        ctx: {
          value: proxyCtx,
          enumerable: true,
          configurable: true,
        },
      });
      const result = await super.summarize.call(self, input, agent, signal);
      return {
        ...result,
        summary: extractSummaryBlocks(result.summary),
      };
```

</details>

#### 缺口

- 没有多轮同质量交付对照
  **影响**：无法估计任务收益与失败恢复负担
  **进一步探讨**：对同一任务重复测验收、耗时、记录和实际模型用量

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
