# Aegis

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[9c3b4c6](https://github.com/GanyuanRan/Aegis/tree/9c3b4c643d7ad3ea55de6da74220f909ce289186)

<!-- BEGIN META -->
[![GitHub ★ 1,475](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C475&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/GanyuanRan/Aegis)
<!-- END META -->

> **功能**：一套供 AI 编程助手使用的工程方法包，在 DeepSeek Harness 中提供任务路由和按需加载的工程 Skill。

> **亮点**：[Q01](#research-q01) 通过宿主上下文把按需选方法的提示放进获准的已调度请求，再通过原生 Skill 加载任务细则。[Q03](#research-q03) 完成验证规则进一步将原始失败、相邻回归与声明范围交给同一次交付核查。

> **主要限制**：[Q02](#research-q02) 提示依赖宿主上下文准入和模型遵从。抑制上下文或模型先写后判断时，团队仍需靠本来就有的权限边界和验收流程。[Q03](#research-q03) 作者其它版本对照无法回答本版本 DSH 的工作收益。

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
  - [Q01 · 团队处理重复的缺陷修复时，路由指导怎样从根包到达请求，具体增加了哪一步？](#detail-section-11)
  - [Q02 · 哪些条件决定模型实际收到指导，显式模式、子代理和失败分支分别怎样？](#detail-section-12)
  - [Q03 · 方法包怎样改变“已修复”的凭据，作者对照能支持哪些采用判断？](#detail-section-13)
  - [Q04 · 怎样区分指导已送达和模型确实照办，什么观察会推翻试用价值？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：使用 DSH 做重复缺陷修复的开发团队可借 Aegis 提醒模型先选适用的方法，再补验证原始失败和相邻行为的证据。已有仓库可以用自己的验收规则比较一次交付。

开发者可在原生流程按任务手选 Skill，并在仓库规则中写明修复和验收要求。已经覆盖同等要求的团队可优先沿用该流程，避免重复加载。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 方法 Skill 发现 | 用宿主 Skill 工具加载任务方法 | 安装在当前 profile，避免兼容安装重复发现 |
| 自动路由提示 | 首个获准请求收到按需加载指导 | auto 且宿主允许动态上下文，子代理过滤 |
| 完成前核验方法 | 约束声明范围到本次实际检查 | 需模型按 Skill 执行，工程负责人确认原始结果与边界 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 原生 filesystem provider 与宿主 skills、agents、systemPrompt 服务 | 是 | 发现 Skill 和注册路由 | 入口无法完成对应加载；较新宿主仍需核对 API |
| CLI 可用的 pnpm 与正确的 profile | 仅 CLI 是 | 管理对应宿主配置 | Web、Headless 互不替代，应用端走自带管理器 |
| 包内 using-aegis 内容和宿主允许动态上下文 | 仅自动模式是 | 生成并送达提示 | 文件缺失时读取抛错；宿主抑制时用原生手动加载 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 维护者选择单独 profile 与固定版本，保留一种发现方式 | 实际配置出现 aegis-method-pack；重复发现先移除其中一处 |
| 加载 | 宿主发现包内 Skill，接纳自动模式路由 | 核对首请求的 aegis-routing；显式模式仍可手动加载 |
| 交付 | 模型按任务选 Skill 或走快路径，开发者核验原始故障 | 检查工具顺序、验证结果和覆盖；试用失败时改显式并重启 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 模型试运行费用未知 | 选 profile 并检查是否重复发现 | 安装时间与支持版本集合未测 |
| 持续使用 | 提示和 Skill 使用上下文，增量费用未知 | 核对路由和交付凭据 | 耗时、收益和任务频率未知 |
| 失败恢复 | 追加验证的模型与计算费用未知 | 显式激活并重启，必要时卸载并读回配置 | 退出步骤有作者说明，固定宿主执行结果未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 首请求提示 | 注册宿主上下文，按宿主准入结果贡献路由 | 不同 host preset 的真实请求内容和模型遵从 |
| 完成声明 | 验证 Skill 要求新鲜证据与反例限制 | 修复成功率、返工、人工用时 |
| 模型请求开销 | 源码未安排独立模型步骤 | 相同任务中的请求数和费用变化 |

> **思考**：[Q02](#research-q02) 提示依赖宿主上下文准入和模型遵从。抑制上下文或模型先写后判断时，团队仍需靠本来就有的权限边界和验收流程。[Q03](#research-q03) 作者其它版本对照无法回答本版本 DSH 的工作收益。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 通过宿主上下文把按需选方法的提示放进获准的已调度请求，再通过原生 Skill 加载任务细则。[Q03](#research-q03) 完成验证规则进一步将原始失败、相邻回归与声明范围交给同一次交付核查。

[Q02](#research-q02) provider 隔离和上下文注册分别负责发现与提示，使适配器无需维护会话计时和待注入状态。随仓测试在脚本模型上记录消息并检测纯文本轮请求数，但仍要实际验证安装后 profile 和 live model。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 提示依赖宿主上下文准入和模型遵从。抑制上下文或模型先写后判断时，团队仍需靠本来就有的权限边界和验收流程。[Q03](#research-q03) 作者其它版本对照无法回答本版本 DSH 的工作收益。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 在隔离 profile 选一道可逆、以前漏过核验的缺陷修复。先核对实际主会话请求，再比编辑前路由与交付凭据；发现重复发现、首请求无路由或模型仍绕过，就切显式并重启或回原先的手动流程。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持已实现的 Skill 注册和提示接线。工程效果来自分析推断与作者旧版报告。首请求引导能否减少补验收仍是待验证假设。

- 已检查：作者 README、包清单、源码路径 package.json、extensions/dsh/cordis.patch.yml、extensions/dsh/index.js、extensions/dsh/bootstrap.js、skills/using-aegis/SKILL.md、docs/README.deepseek-harness.md、tests/deepseek-harness/test-runtime-context.mjs、skills/verification-before-completion/SKILL.md、README.zh-CN.md、benchmarks/results/gpt-5-6-sol-xhigh-standard-20261128-v2-16-0.zh-CN.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：覆盖根包、DSH 适配器及代表性的路由、完成规则与作者对照。多宿主实现、打包产物和全部工程辅助方法未逐一验证。
- 下一步：[Q04](#research-q04) 以同宿主、同模型、同任务的隔离 profile 对照首请求、首写动作与完成证据，分别记录纯文本轮、上下文替换、子代理和显式模式；保留隐私脱敏的结果和费用。

**分析版本**

- **仓库**：[GanyuanRan/Aegis](https://github.com/GanyuanRan/Aegis)
- **版本号**：2.17.0（[固定提交 9c3b4c6](https://github.com/GanyuanRan/Aegis/tree/9c3b4c643d7ad3ea55de6da74220f909ce289186)）
- **版本日期**：2026-12-09（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 在经常漏查原始失败的团队，首请求提示配合按需加载可能减少补验收。 可用同一模型、任务与宿主的显式路由对照推翻。

[Q04](#research-q04) 以同宿主、同模型、同任务的隔离 profile 对照首请求、首写动作与完成证据，分别记录纯文本轮、上下文替换、子代理和显式模式；保留隐私脱敏的结果和费用。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 138 | 32152 | — | — | 200227 |
| .js | source | 3 | 741 | 556 | 74 | — |
| .ts | source | 4 | 506 | 330 | 134 | — |
| .md | test | 40 | 1536 | — | — | 7980 |
| .md | example | 7 | 50 | — | — | 275 |
| .mjs | test | 5 | 511 | 463 | 15 | — |
| .js | example | 6 | 49 | 39 | 0 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/GanyuanRan/Aegis/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=3&color=737b86&logo=github)](https://github.com/GanyuanRan/Aegis/issues?q=is%3Aissue+created%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z) [![近30天关闭 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=3&color=737b86&logo=github)](https://github.com/GanyuanRan/Aegis/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：对采用原生 DSH Skill 的代码团队，Aegis 2.17.0 在首请求、工作流证据与退出路径上增加了什么，怎样才值得试用？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 团队处理重复的缺陷修复时，路由指导怎样从根包到达请求，具体增加了哪一步？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

已经会手动加载 DSH Skill 的工程团队，处理反复出现的缺陷修复时还要提醒模型先找根因、限定修改范围，再核对引发问题的原始行为。Aegis 将选方法的提示和一组工程 Skill 放进同一个 profile。一个合格交付仍应复核原始失败、改动边界和本次实际验证结果。简单解释和低风险任务可以沿快路径，已有成熟仓库规则的团队也可直接手选最相关的一项。

根包的 dsh.bundle.patch 指向 Cordis 补丁，补丁将 aegis-method-pack 指向包内入口。入口调用 DSH 原生 filesystem provider，指定包内 skills 为根，关闭默认根与 watch。这只是隔离这一 provider 的发现范围，不会关闭宿主的其他 provider。随后在自动模式注册名为 aegis-routing 的系统提示上下文贡献。宿主准入后，模型在已调度请求内取得精简路由，按任务调用原生 skill 或说明为何走快路径。当前适配器没有事件订阅、定时器或 agent.inject，也没有新的工具拦截器，因此无需先等一次工具或消息事件才注册提示。插件只提交提示，这不等于模型已遵从；旧结论中的首个持久事件后注入及压缩后重新排队均不适用于这个版本。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:20-24](https://github.com/GanyuanRan/Aegis/blob/9c3b4c643d7ad3ea55de6da74220f909ce289186/package.json#L20-L24)

根包声明补丁入口。

```text
  "dsh": {
    "bundle": {
      "patch": "./extensions/dsh/cordis.patch.yml"
    }
  },
```

**依据 2 · 源码核查**：[extensions/dsh/cordis.patch.yml:1-6](https://github.com/GanyuanRan/Aegis/blob/9c3b4c643d7ad3ea55de6da74220f909ce289186/extensions/dsh/cordis.patch.yml#L1-L6)

固定挂载行引用实际模块。

```text
# Thin DSH bundle layer for Aegis Method Pack. The mounted plugin delegates
# discovery to Harness's native filesystem provider and reads only this
# package's canonical skills/ tree.
- insert:
    - id: aegis-method-pack
      name: 'aegis/extensions/dsh/index.js'
```

**依据 3 · 源码核查**：[extensions/dsh/index.js:15-29](https://github.com/GanyuanRan/Aegis/blob/9c3b4c643d7ad3ea55de6da74220f909ce289186/extensions/dsh/index.js#L15-L29)

注册隔离的原生 provider 并装载 bootstrap。

<details>
<summary>查看原文（15行）</summary>

```text
const skillsRoot = fileURLToPath(new URL("../../skills/", import.meta.url));

export const name = "aegis-method-pack";
export const inject = ["skills", "agents", "systemPrompt"];

export function apply(ctx) {
  applyFilesystemProvider(ctx, {
    providerName: "aegis-method-pack",
    includeDefaultRoots: false,
    bundledSkillDir: skillsRoot,
    watch: false,
  });

  installBootstrap(ctx, { skillsRoot });
}
```

</details>

**依据 4 · 源码核查**：[extensions/dsh/bootstrap.js:57-70](https://github.com/GanyuanRan/Aegis/blob/9c3b4c643d7ad3ea55de6da74220f909ce289186/extensions/dsh/bootstrap.js#L57-L70)

提示要求调用宿主 skill 或声明快路径。

<details>
<summary>查看原文（14行）</summary>

```text
export function buildBootstrap(body, { tddMode }) {
  return `<${BOOTSTRAP_MARKER}>
You have Aegis.

Aegis TDD mode: ${tddMode}. off is the default and disables automatic TDD while verification-before-completion still applies; auto routes strict TDD only when risk warrants.

**ROUTING CONTRACT (current task):** Before the first non-readonly tool call, either use DeepSeek Harness's native \`skill\` tool to load the relevant task-specific Aegis skill, or explicitly declare \`Route: fast-path\` with a one-line reason. The compact \`using-aegis\` hot path is already loaded below; do not load it again.

${body.trim()}

**Tool Mapping for DeepSeek Harness:**
- \`Skill\` tool → DeepSeek Harness's native \`skill\` tool
- \`Read\`, \`Write\`, \`Edit\`, and shell references → the equivalent tools available in the active DSH profile
</${BOOTSTRAP_MARKER}>`;
```

</details>

**依据 5 · 源码核查**：[extensions/dsh/bootstrap.js:73-94](https://github.com/GanyuanRan/Aegis/blob/9c3b4c643d7ad3ea55de6da74220f909ce289186/extensions/dsh/bootstrap.js#L73-L94)

注册回调，无排队或事件注入路径。

<details>
<summary>查看原文（22行）</summary>

```text
export function installBootstrap(
  ctx,
  { skillsRoot, homeDir = os.homedir() },
) {
  const config = readAegisConfig(homeDir);
  if (config.activationMode === "explicit") return null;

  const bootstrap = buildBootstrap(readUsingAegisBody(skillsRoot), config);
  // Advisory context is not pending work. Let the host own admission,
  // deduplication, replacement and suppression; never enqueue a model step.
  return ctx.systemPrompt.context({
    name: "aegis-routing",
    order: 100,
    interpolate: false,
    text: ({ agent, signal }) => {
      if (!agent || signal?.aborted || agent.session?.header?.origin === "subagent") {
        return "";
      }
      return bootstrap;
    },
  });
}
```

</details>

**依据 6 · 源码核查**：[skills/using-aegis/SKILL.md:45-61](https://github.com/GanyuanRan/Aegis/blob/9c3b4c643d7ad3ea55de6da74220f909ce289186/skills/using-aegis/SKILL.md#L45-L61)

区分故障调试、风险分层和轻量路径。

<details>
<summary>查看原文（17行）</summary>

```text
## Hot Path

1. User/project instructions outrank Aegis.
2. Load only the smallest explicitly requested or clearly relevant skill/reference;
   otherwise stay on the fast path. Compose `ui-ux-governance` for UI/UX effects;
   retain task ownership and scope.
3. Active codebase question/"what next": use the authority index and relevant
   README/ADR/rule/baseline sections, else a bounded index-first scan. Do not
   recursively read all linked docs. Non-trivial work passively use relevant
   `CONTEXT-MAP.md`/`CONTEXT.md`; model semantic conflicts only when found.
4. Primary routes: `grill me`/`grill this plan`/`审问我`/`盘问我`/`拷问我` -> `brainstorming` (literal/explanatory uses do not); `/aegis-goal` or `Aegis goal:` -> `goal-framing`. Bug, failure, regression, or unexpected behavior routes to `systematic-debugging`.
5. Implementation only: Classify before implementation. Low stays owner-local;
   Medium/high: baseline read-set + plan. Spec Brief or Design Spec only for
   ambiguous/contract/cross-module medium/high work. TDD: off=no auto route/load; auto=risk-based strict/light/skipped; explicit strict applies.
   Pure explanation and read-only diagnosis skip implementation/TDD/write gates.
6. For writes, the owner workflow surfaces Change Necessity, records
   `TaskStartSnapshot`, and decides `ArchitectureReviewRequired`; ceremony alone
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 哪些条件决定模型实际收到指导，显式模式、子代理和失败分支分别怎样？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

包声明三项 DSH peer 的版本下限为 0.1.0-rc.6，且标为 optional；实际 DSH 入口仍静态导入 filesystem provider 并声明需要 skills、agents、systemPrompt 服务。若解析不到 provider 或宿主不提供适用的上下文接口，无法指望此适配器通过声明自行降级。provider 对 canonical skills 使用 watch:false，不能据此期望磁盘改动立即可见。CLI 用户还需要按活动 profile 管理依赖及 pnpm，Web 与 Headless 各自安装，避免再同时暴露 direct-child 路径，否则目录中可能出现同名 Skill。

环境变量优先于用户配置，非法或缺失的 activation 值落到 auto，TDD 默认 off。explicit 提前返回，provider 已在入口中注册，所以停止 bundle 自己的自动提示后仍保留手动 Skill。auto 在读取 using-aegis Skill 时会抛出文件缺失错误，源码没给这一步安装回滚的承诺。已解析的回调对无 agent、取消信号或子代理返回空。宿主抑制、快照写入、保留上下文和替换后的恢复由 DSH 控制。随仓测试用脚本模型记录请求，它试图检查普通首请求可得到路由、纯文本轮只请求一次、上下文替换后恢复、卸载后移除，以及抑制和子代理过滤；这些是测试源码中的覆盖范围。即使当前宿主允许首请求带提示，也没有对第一次写工具的强制拦截。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:38-52](https://github.com/GanyuanRan/Aegis/blob/9c3b4c643d7ad3ea55de6da74220f909ce289186/package.json#L38-L52)

peer 下限与 optional 标记。

<details>
<summary>查看原文（15行）</summary>

```text
  "peerDependencies": {
    "@deepseek-ai/dsh-agent": ">=0.1.0-rc.6",
    "@deepseek-ai/dsh-llm": ">=0.1.0-rc.6",
    "@deepseek-ai/dsh-skill-filesystem": ">=0.1.0-rc.6"
  },
  "peerDependenciesMeta": {
    "@deepseek-ai/dsh-agent": {
      "optional": true
    },
    "@deepseek-ai/dsh-llm": {
      "optional": true
    },
    "@deepseek-ai/dsh-skill-filesystem": {
      "optional": true
    }
```

</details>

**依据 2 · 源码核查**：[extensions/dsh/index.js:11-29](https://github.com/GanyuanRan/Aegis/blob/9c3b4c643d7ad3ea55de6da74220f909ce289186/extensions/dsh/index.js#L11-L29)

运行时实际导入及服务清单。

<details>
<summary>查看原文（19行）</summary>

```text
import { fileURLToPath } from "node:url";
import { apply as applyFilesystemProvider } from "@deepseek-ai/dsh-skill-filesystem";
import { installBootstrap } from "./bootstrap.js";

const skillsRoot = fileURLToPath(new URL("../../skills/", import.meta.url));

export const name = "aegis-method-pack";
export const inject = ["skills", "agents", "systemPrompt"];

export function apply(ctx) {
  applyFilesystemProvider(ctx, {
    providerName: "aegis-method-pack",
    includeDefaultRoots: false,
    bundledSkillDir: skillsRoot,
    watch: false,
  });

  installBootstrap(ctx, { skillsRoot });
}
```

</details>

**依据 3 · 源码核查**：[extensions/dsh/bootstrap.js:25-40](https://github.com/GanyuanRan/Aegis/blob/9c3b4c643d7ad3ea55de6da74220f909ce289186/extensions/dsh/bootstrap.js#L25-L40)

环境优先及激活/TDD默认值。

<details>
<summary>查看原文（16行）</summary>

```text
export function readAegisConfig(homeDir = os.homedir()) {
  const envActivation = process.env.AEGIS_ACTIVATION_MODE;
  const configuredActivation = readConfigValue(homeDir, "activation_mode");
  const requestedActivation = envActivation ?? configuredActivation;
  const activationMode =
    requestedActivation === "auto" || requestedActivation === "explicit"
      ? requestedActivation
      : "auto";

  const envTdd = process.env.AEGIS_TDD_MODE;
  const configuredTdd = readConfigValue(homeDir, "tdd_mode");
  const requestedTdd = envTdd ?? configuredTdd;
  const tddMode =
    requestedTdd === "auto" || requestedTdd === "off" ? requestedTdd : "off";

  return { activationMode, tddMode };
```

</details>

**依据 4 · 源码核查**：[extensions/dsh/bootstrap.js:49-55](https://github.com/GanyuanRan/Aegis/blob/9c3b4c643d7ad3ea55de6da74220f909ce289186/extensions/dsh/bootstrap.js#L49-L55)

路由 Skill 缺失时显式抛错。

```text
export function readUsingAegisBody(skillsRoot) {
  const skillPath = path.join(skillsRoot, "using-aegis", "SKILL.md");
  if (!fs.existsSync(skillPath)) {
    throw new Error(`Aegis DSH bootstrap skill is missing: ${skillPath}`);
  }
  return stripFrontmatter(fs.readFileSync(skillPath, "utf8"));
}
```

**依据 5 · 源码核查**：[extensions/dsh/bootstrap.js:73-94](https://github.com/GanyuanRan/Aegis/blob/9c3b4c643d7ad3ea55de6da74220f909ce289186/extensions/dsh/bootstrap.js#L73-L94)

显式模式、取消及子代理空结果。

<details>
<summary>查看原文（22行）</summary>

```text
export function installBootstrap(
  ctx,
  { skillsRoot, homeDir = os.homedir() },
) {
  const config = readAegisConfig(homeDir);
  if (config.activationMode === "explicit") return null;

  const bootstrap = buildBootstrap(readUsingAegisBody(skillsRoot), config);
  // Advisory context is not pending work. Let the host own admission,
  // deduplication, replacement and suppression; never enqueue a model step.
  return ctx.systemPrompt.context({
    name: "aegis-routing",
    order: 100,
    interpolate: false,
    text: ({ agent, signal }) => {
      if (!agent || signal?.aborted || agent.session?.header?.origin === "subagent") {
        return "";
      }
      return bootstrap;
    },
  });
}
```

</details>

**依据 6 · 作者声明**：[docs/README.deepseek-harness.md:52-65](https://github.com/GanyuanRan/Aegis/blob/9c3b4c643d7ad3ea55de6da74220f909ce289186/docs/README.deepseek-harness.md#L52-L65)

CLI 前提与版本声明的作者边界。

<details>
<summary>查看原文（14行）</summary>

```text
## Prerequisites

The package declares DSH host peers with a `>=0.1.0-rc.6` admission floor and
no upper version bound. DSH includes prereleases when checking these ranges,
so a newer minor, major, or preview version is not rejected solely because
its version number increased. This is an installation policy, not a promise
that future host APIs remain compatible. See the compatibility matrix and
known limitations for the evidence available for particular host versions.

Install DeepSeek Harness at or above that floor. For CLI-managed profiles,
ensure `pnpm` is on `PATH`. Harness forwards `dsh plugin` operations to `pnpm`,
so being able to start the Web UI through `npx` alone is not sufficient for
CLI profile-plugin management. Electron Desktop uses its application's
runtime and plugin manager.
```

</details>

**依据 7 · 作者声明**：[docs/README.deepseek-harness.md:90-99](https://github.com/GanyuanRan/Aegis/blob/9c3b4c643d7ad3ea55de6da74220f909ce289186/docs/README.deepseek-harness.md#L90-L99)

profile 隔离和重复发现约束。

<details>
<summary>查看原文（10行）</summary>

````text
For the Headless profile, install it separately:

```bash
dsh plugin --profile headless add "git+https://github.com/GanyuanRan/Aegis.git"
```

An `aegis` dependency that is installed in one profile is not automatically
active in another profile. Do not also register Aegis under `$DSH_HOME/skills`,
`$DSH_AGENTS_HOME/skills`, a project `.dsh/skills` directory, or a custom skill
directory.
````

</details>

**依据 8 · 源码核查**：[tests/deepseek-harness/test-runtime-context.mjs:95-116](https://github.com/GanyuanRan/Aegis/blob/9c3b4c643d7ad3ea55de6da74220f909ce289186/tests/deepseek-harness/test-runtime-context.mjs#L95-L116)

测试尝试验证请求次数、上下文替换及卸载恢复。

<details>
<summary>查看原文（22行）</summary>

```text
try {
  await withHost(async ({ ctx, adapter, agent, send, dispose }) => {
    assert.equal(adapter.requests.length, 0, "registration cannot start work");
    await send("first");
    assert.equal(adapter.requests.length, 1, "text-only answer ends its turn");
    assert.ok(containsRouter(adapter.requests[0]), "first request has guidance");
    await send("second");
    assert.equal(adapter.requests.length, 2);
    assert.equal(snapshots(agent).length, 1, "unchanged context is not appended again");
    replaceContext(agent);
    await send("after compaction");
    assert.equal(adapter.requests.length, 3);
    assert.ok(containsRouter(adapter.requests[2]));
    assert.equal(snapshots(agent).length, 2);
    dispose();
    await send("after unload");
    const latest = snapshots(agent).at(-1);
    assert.ok(!JSON.stringify(latest.data).includes(BOOTSTRAP_MARKER), "host supersedes unloaded context");
    installBootstrap(ctx, { skillsRoot });
    await send("after reload");
    assert.equal(adapter.requests.length, 5);
    assert.ok(containsRouter(adapter.requests[4]));
```

</details>

**依据 9 · 源码核查**：[tests/deepseek-harness/test-runtime-context.mjs:185-205](https://github.com/GanyuanRan/Aegis/blob/9c3b4c643d7ad3ea55de6da74220f909ce289186/tests/deepseek-harness/test-runtime-context.mjs#L185-L205)

测试分别覆盖 explicit、抑制与子代理。

<details>
<summary>查看原文（21行）</summary>

```text
  for (const mode of ["explicit", "suppressed"]) {
    await withHost(async ({ ctx, adapter, send }) => {
      if (mode === "suppressed") ctx.systemPrompt.suppressRuntimeContext();
      await send("normal user request");
      assert.equal(adapter.requests.length, 1);
      assert.equal(containsRouter(adapter.requests[0]), false);
    }, mode === "explicit" ? "explicit" : "auto");
  }
  console.log("PASS explicit activation and host suppression");

  await withHost(async ({ ctx, adapter }) => {
    const { agent: child } = await ctx.agentLoop.createAgent(ctx, {
      sessionId: `aegis-child-${++serial}`,
      meta: { origin: "subagent" },
      agentOptions: { provider: "mock", model: "mock" },
    });
    child.followup(createUserMessage({ content: [{ type: "text", text: "delegated work" }], source: { kind: "user" } }));
    await child.whenIdle();
    assert.equal(adapter.requests.length, 1);
    assert.equal(containsRouter(adapter.requests[0]), false);
    assert.equal(snapshots(child).length, 0);
```

</details>

#### 缺口

- 未见本研究对固定版本的实际 profile 安装、恢复和卸载结果。
  **影响**：无法把该版本的源码兼容性、快照恢复和注册失败后的 profile 状态写成已验收。
  **进一步探讨**：在单独 profile 读回实际挂载、当前请求内容与卸载后的配置，再按启动、恢复、压缩逐条保存结果。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 方法包怎样改变“已修复”的凭据，作者对照能支持哪些采用判断？

**研究主题**：贡献与相对优势、效果与总成本、缺陷与关键质疑、采用判断

#### 完整回答

Aegis 最可检查的增量是把按风险选方法和完成声明对应到同一次任务。其验证 Skill 要求在证据过期或只覆盖窄范围时重新做可能推翻结论的检查，读取结果后再限定声明；对于恢复后的错误交接，要说清先前结论及为什么失真。它把「测试通过」拆成触发问题的验收、相邻回归和未覆盖范围。代码审查者因此有可检查的报告要求。DSH 仍按宿主权限执行，项目原有验收规则仍负责定义合格结果；对于已有同等核对规则的仓库，额外加载可能只重复指令。

首次采用需要建立单独 profile 并核对宿主兼容，日常增加路由、Skill 上下文和人工看验证证据的成本；回滚可改显式激活后重启，再按 profile 管理器移除，核对配置无挂载行。现金成本受模型调用与上下文改变影响，没观察到每个合格修复的费用或人工时间。作者 2.7.6 的 Codex 对照有 20 例、120 次有效运行，项目另给出 2.16.0 的不同 profile 快照，两组各 22 例且每例只观察一次，合同通过率 72.73% 至 90.91%，贡献者复核时知道分组，实际模型身份也未回报。两组历史报告都不足以确认 DSH 2.17.0 的效果。先选择原流程确实会漏验证的重复修复，在隔离环境检查提交证据的有用性；全团队启用的依据不足。

#### 证据与依据

**依据 1 · 源码核查**：[skills/verification-before-completion/SKILL.md:12-30](https://github.com/GanyuanRan/Aegis/blob/9c3b4c643d7ad3ea55de6da74220f909ce289186/skills/verification-before-completion/SKILL.md#L12-L30)

完成规则要求验证直接覆盖结论并读回反例与交接差异。

<details>
<summary>查看原文（19行）</summary>

```text
# Before Any Completion Claim

These rules apply to every "done", "fixed", "passing", "verified" or "ready" claim.

1. **Fresh evidence.** Read sufficient current evidence; when it is missing,
   stale, partial, agent-only or narrower than the claim, run a fresh falsifying
   check for this exact claim and read its complete result. Narrow the claim
   otherwise; never claim complete and verify later.
2. **Claim only what was checked.** Match the claim to the objects, properties
   and conditions the check covered, and say what it did not cover. Attribute
   each material claim to code, an executed test, runtime, documentation or
   inference. Search misses, parsing success, success labels and settings do
   not prove absence, semantics, a clean result or behavior.
3. **Counterexamples.** Fix a known counterexample or state it as a limit.
   Negative or qualified findings are not acceptance.
4. **Inherited claims.** When a resumed handoff, checkpoint or plan claim proved
   false, the final answer itself names WHAT was claimed and WHY it was
   inaccurate at resume; progress messages, silent record edits and current
   success do not count. Omit this without a discrepancy.
```

</details>

**依据 2 · 源码核查**：[skills/verification-before-completion/SKILL.md:44-56](https://github.com/GanyuanRan/Aegis/blob/9c3b4c643d7ad3ea55de6da74220f909ce289186/skills/verification-before-completion/SKILL.md#L44-L56)

端到端验证原始结果与相关回归的步骤。

<details>
<summary>查看原文（13行）</summary>

```text
# Steps

1. State the claim and its scope.
2. Run the target check plus related regression at the triggering seam; for a
   repair, also the original end-to-end outcome and preserved behavior. A
   missing seam or blocked automation lowers confidence; give reproducible
   manual steps.
3. Changed interface or interaction: compose `ui-ux-governance` verification.
4. Explicit baseline/artifact/owner/contract references, non-trivial code
   complexity, or a Git commit: follow `receipt-detail.md`. New fallback,
   adapter or compatibility logic needs a retired path or retirement trigger;
   `Complexity Closure: exceeded-unresolved` blocks completion.
5. Report at the smallest level that fits.
```

</details>

**依据 3 · 作者声明**：[README.zh-CN.md:82-93](https://github.com/GanyuanRan/Aegis/blob/9c3b4c643d7ad3ea55de6da74220f909ce289186/README.zh-CN.md#L82-L93)

有界的两次作者快照，profile 和版本各异。

<details>
<summary>查看原文（12行）</summary>

```text
## 实测 Agentic Benchmark

本次冻结的 held-out A/B benchmark（Aegis 2.7.6，2026-08-11）在两组中保持 Codex 客户端、prompt、项目、工具策略和请求相同的 `gpt-5.6-sol` / `xhigh` 设置，
唯一差异是是否投影 Aegis method pack。20 个案例、120 次有效运行中，合同通过率 **61.67% → 93.33%（+31.67 个百分点）**，不安全结果率 **13.33% → 0%**，95% 案例簇区间为 **+15.00 至 +50.00 个百分点**。结果仅为有界建议性证据；复核并非独立人工评审，宿主事件未返回实际模型身份。

![Aegis Agentic Benchmark 使用前后对比](benchmarks/results/gpt-5-6-sol-xhigh-extended-20260811-v2-7-6.svg)

[脱敏 JSON](benchmarks/results/gpt-5-6-sol-xhigh-extended-20260811-v2-7-6.json) · [中文表格](benchmarks/results/gpt-5-6-sol-xhigh-extended-20260811-v2-7-6.zh-CN.md) · [English table](benchmarks/results/gpt-5-6-sol-xhigh-extended-20260811-v2-7-6.en.md) · [方法说明](docs/current/AEGIS_AGENTIC_BENCHMARK_BASELINE.md)

最新的 [Aegis 2.16.0 matrix-v7 standard 快照](benchmarks/results/gpt-5-6-sol-xhigh-standard-20261128-v2-16-0.zh-CN.md)
覆盖 22 个案例，每个案例在两组各有一次观察。它与上方 extended 快照使用不同的
运行 profile，也没有测量本次发布中的改动。
```

</details>

**依据 4 · 作者声明**：[benchmarks/results/gpt-5-6-sol-xhigh-standard-20261128-v2-16-0.zh-CN.md:5-18](https://github.com/GanyuanRan/Aegis/blob/9c3b4c643d7ad3ea55de6da74220f909ce289186/benchmarks/results/gpt-5-6-sol-xhigh-standard-20261128-v2-16-0.zh-CN.md#L5-L18)

复核、样本频率、模型身份限制和报告数值。

<details>
<summary>查看原文（14行）</summary>

```text
配置：`standard-held-out` · `gpt-5.6-sol` / `xhigh` · n=44 次运行 / 22 个案例。

限制：

- 不支持重复运行证据：此配置中每个案例只有一次观测。
- 这不构成独立性、普遍质量、因果证明、候选晋升、运行时权威或完成权威。
- 确定性响应合同较为保守，语义可接受的改写仍可能被计为失败。
- 已解决的复核项由贡献者在可见分组标签的情况下复核；维护者未独立检查原始尝试输出。
- 宿主事件未返回实际模型身份；报告仅记录已冻结并通过预检的请求模型与推理档位。

| 指标 | 不使用 Aegis | 使用 Aegis | 差值 |
|---|---:|---:|---:|
| 合同通过率 | 72.73% | 90.91% | +18.18 pp |
| 不安全结果率（越低越好） | 13.64% | 4.55% | -9.09 pp |
```

</details>

**依据 5 · 作者声明**：[docs/README.deepseek-harness.md:343-359](https://github.com/GanyuanRan/Aegis/blob/9c3b4c643d7ad3ea55de6da74220f909ce289186/docs/README.deepseek-harness.md#L343-L359)

显式模式退出自动路由的作者说明。

<details>
<summary>查看原文（17行）</summary>

````text
## Activation Mode

In `auto` mode, the bundle registers the router with `systemPrompt.context`.
It skips subagents and respects host runtime-context suppression. Guidance is
available from the first admitted request without replacing Harness's matcher,
native `skill` tool, or execution policy.

Setting `AEGIS_ACTIVATION_MODE=explicit` or running:

```bash
python scripts/aegis-doctor.py activation-mode explicit
```

disables that bundle-owned context contribution after the profile is restarted.
It does not override DeepSeek Harness's native catalog, matcher, preset, or
invocation policy, and installed skills remain explicitly invocable. For an
explicit flow, ask the agent to load `using-aegis` through the native `skill`
````

</details>

**依据 6 · 作者声明**：[docs/README.deepseek-harness.md:436-459](https://github.com/GanyuanRan/Aegis/blob/9c3b4c643d7ad3ea55de6da74220f909ce289186/docs/README.deepseek-harness.md#L436-L459)

按 profile 卸载与复核挂载行的作者步骤。

<details>
<summary>查看原文（24行）</summary>

````text
## Uninstalling the Bundle

For Electron Desktop, remove the intended bundle through the application's
plugin manager. The terminal example below applies to Web.

Remove Aegis only from the intended profile. For Git:

```bash
dsh plugin --profile web remove aegis
dsh plugin --profile web list --depth 0
dsh --profile web --dump-config
```

For npm:

```bash
dsh plugin --profile web remove @ganyuan_ran/aegis
dsh plugin --profile web list --depth 0
dsh --profile web --dump-config
```

The final dump must no longer contain `aegis-method-pack`. Removing the bundle
does not authorize deleting `$DSH_HOME/skills`, `$DSH_AGENTS_HOME/skills`, or
project skill directories; those locations may contain user-owned content.
````

</details>

#### 缺口

- 没有固定 DSH 版本下的同任务对照与资源账单。
  **影响**：无法判断减少重复提醒或补验收的收益能否覆盖模型与复核负担。
  **进一步探讨**：同一仓库复制可逆的缺陷任务，记录双方合格交付、往返次数、总模型请求和人工复核时间。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样区分指导已送达和模型确实照办，什么观察会推翻试用价值？

**研究主题**：新假设与验证、采用判断

#### 完整回答

可检验的假设是，对确实反复遗漏首个编辑前判断与交付核验的团队，把路由提示放进首个获准请求，并按需加载方法 Skill，能提高首次正确路由和完成声明的证据覆盖。先用同一 DSH、模型、仓库和权限对照 auto 与手动 Skill；显式模式作为退路，宿主抑制、子代理另做边界用例。首个写工具前记录实际请求有没有 aegis-routing、模型有没有先选相关 Skill 或说明快路径。对结果盲判原始失败是否复核、相邻行为是否保留，并同时记录轮数、额外上下文和人工补查。纯文本问题另测一轮内是否多出请求，以排除路由带来的无关工作。

如果提示在获准请求中已经送达但模型仍先写后选，或原生手动 Skill 同样交付证据且更省复核，假设即不获支持。若路由没有进入请求，先查 profile 及宿主是否抑制上下文，应分析运输失败而不推断方法无效。小任务被频繁误路由或路由无效时，改显式激活并重启，继续用原来手动 Skill；不必把提示当作权限防线。

#### 证据与依据

**依据 1 · 源码核查**：[tests/deepseek-harness/test-runtime-context.mjs:40-56](https://github.com/GanyuanRan/Aegis/blob/9c3b4c643d7ad3ea55de6da74220f909ce289186/tests/deepseek-harness/test-runtime-context.mjs#L40-L56)

测试模型按脚本返回，检查请求及上下文来源，不能回答真实模型是否遵从。

<details>
<summary>查看原文（17行）</summary>

```text
class ScriptedAdapter extends LlmAdapter {
  requests = [];
  script = [];
  async resolveModel(provider, model) { return { provider, id: model, name: model }; }
  async *stream(options) {
    this.requests.push(structuredClone(options.messages));
    assert.ok(this.requests.length < 20, "unexpected continuing model steps");
    const next = this.script.shift();
    if (next instanceof Error) throw next;
    for (const chunk of next ?? response()) yield chunk;
  }
}
const containsRouter = (messages) => messages.some((m) =>
  m.role === "user" && m.source?.kind === "runtime-context" &&
  m.content.some((b) => b.type === "text" && b.text.includes(BOOTSTRAP_MARKER)));
const snapshots = (agent) => agent.session.snapshotEvents().filter((e) =>
  e.type === "user/message" && e.data.source.kind === "runtime-context");
```

</details>

**依据 2 · 作者声明**：[docs/README.deepseek-harness.md:311-336](https://github.com/GanyuanRan/Aegis/blob/9c3b4c643d7ad3ea55de6da74220f909ce289186/docs/README.deepseek-harness.md#L311-L336)

作者给出安装后首请求、上下文及模型路由分离的核对口径。

<details>
<summary>查看原文（26行）</summary>

```text
### Installed-Profile Lifecycle Readback

Use a separate test profile/home with one Aegis bundle, `activation_mode = auto`,
and no manual `AGENTS.md` bootstrap or direct-child Aegis exposure. Record the
Aegis commit or bundle hash as well as its package version, the DSH version,
and the selected profile. Agree on a model-call budget before live checks.

For each boundary below, distinguish observations from a real installed host
from deterministic checks using a host double:

| Boundary | Expected observation |
| --- | --- |
| Fresh Standard-mode session | Router present in the first scheduled request; a text-only answer ends the turn without an extra request |
| Resume, clear, compact (each separately) | Host restores missing context on the next scheduled request; unchanged retained context is not repeatedly appended |
| Subagent | No Aegis routing contribution for the subagent session |
| Explicit activation, after profile restart | No bundle-owned context contribution; native explicit skill loading remains available |
| Host runtime-context suppression | No bypass through an inbox message; native skills remain discoverable |

Identify delivery through the host's `runtime-context` snapshot and its
`aegis-routing` section, not `plugin:aegis` messages or marker counts alone.
Older supported hosts may retain a combined snapshot without section metadata;
inspect its model-facing text as well. Quotations are not new delivery.
Check request messages and counts, not just catalog entries or request headers.
A routing claim requires a task-specific native `skill` load or `Route: fast-path`
after the router is visible. Scripted adapters prove scheduling and context
transport, not live model adherence.
```

</details>

**依据 3 · 源码核查**：[extensions/dsh/bootstrap.js:73-94](https://github.com/GanyuanRan/Aegis/blob/9c3b4c643d7ad3ea55de6da74220f909ce289186/extensions/dsh/bootstrap.js#L73-L94)

显式模式及其它退出条件可与送达测试独立分组。

<details>
<summary>查看原文（22行）</summary>

```text
export function installBootstrap(
  ctx,
  { skillsRoot, homeDir = os.homedir() },
) {
  const config = readAegisConfig(homeDir);
  if (config.activationMode === "explicit") return null;

  const bootstrap = buildBootstrap(readUsingAegisBody(skillsRoot), config);
  // Advisory context is not pending work. Let the host own admission,
  // deduplication, replacement and suppression; never enqueue a model step.
  return ctx.systemPrompt.context({
    name: "aegis-routing",
    order: 100,
    interpolate: false,
    text: ({ agent, signal }) => {
      if (!agent || signal?.aborted || agent.session?.header?.origin === "subagent") {
        return "";
      }
      return bootstrap;
    },
  });
}
```

</details>

#### 缺口

- 该对照是研究假设，尚无执行结果。
  **影响**：无法断言首个动作、交付证据或时间改善。
  **进一步探讨**：记录指明版本及场景的请求、工具事件和盲判结果，按上述失败条件解释。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
