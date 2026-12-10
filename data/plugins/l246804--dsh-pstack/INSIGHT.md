# dsh-pstack

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[c0f2df5](https://github.com/l246804/dsh-pstack/tree/c0f2df55891d92698dfd37c13f2d64c2bed7d6d6)

<!-- BEGIN META -->
[![GitHub ★ 67](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=67&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/l246804/dsh-pstack) [![npm 30d 4,401](https://img.shields.io/static/v1?label=npm+30d&message=4%2C401&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-pstack) [![最新发布 2026-11-23](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-23&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-pstack)
<!-- END META -->

> **功能**：将 Cursor pstack 工程工作流带到 DeepSeek Harness，提供编程 Skill、会话检查点与角色委派。

> **亮点**：[Q01](#research-q01) 保留上游工作流主体并增加 DSH 接线。[Q02](#research-q02) 按宿主事件保存与推进检查点，[Q03](#research-q03) 把显式模型和只读策略接到原生服务。

> **主要限制**：[Q02](#research-q02) 规则注入改变模型所见，也增加上下文与状态。[Q03](#research-q03) 激活、实际执行与验收是不同阶段；[Q04](#research-q04) 暂无固定版的交付对照。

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
  - [Q01 · 做一项要规划、实现和验证的改动时，PStack 给 DSH 增加什么？](#detail-section-11)
  - [Q02 · 会话开关、系统提示和检查点有哪些可见的运行效果？](#detail-section-12)
  - [Q03 · 显式模型委派和只读研究由谁授权，哪部分仍需要宿主验证？](#detail-section-13)
  - [Q04 · 什么场景值得验证，怎样判断检查点和委派带来的额外投入是否合算？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：长会话处理需要计划、实现、审查与验证的代码改动，开发者在父会话统筹，按需让子代理收集证据或实现。

使用 DSH 原生命令按需读取 Skill，按项目约定手动指派验证和委派，用仓库规则定义合格交付。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 工作流与检查点 | 保存并续用会话规则 | 支持的根会话，取决于宿主事件 |
| 角色委派 | 启动子会话、选择路由 | 宿主后端能力、角色门槛与深度 |
| 只读预设 | 限制研究代理的写入 | 实际执行依赖宿主沙箱 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 声明版本的 DSH 与 Node | 是 | 解包和使用宿主服务 | 实测兼容未知，先保持原流程 |
| 随包 poteto-mode 与原生 Skill provider | 工作流需要 | 载入方法正文 | 模式服务初始化报错 |
| 子代理 backend、LLM 和沙箱 | 对应委派需要 | 运行、配置预检、只读权限 | 可能在调用或权限校验阶段失败 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 核对 profile、数据根和模型 | 保留手工流程 |
| 启用 | 从会话打开模式并检查工具 | 系统提示和受限工具与预期一致 |
| 委派与交付 | 检查子模型、文件产物和验证 | 以实际验收为准，超预算则回手动 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 建隔离环境及模型检查 | 核对版本和角色设置 | 实际用时未知 |
| 持续 | 提示、父子请求及续轮上下文 | 复核产物、验证和角色模型 | 每份合格交付费用未测 |
| 恢复 | 中断和重新验收消耗资源 | 关模式，核对工具和未完成子会话 | 旧状态迁移与卸载未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 规则重复提醒 | 按状态触发的系统上下文 | 模型是否持续遵守 |
| 实际角色选择 | 显式校验并交给宿主启动 | 账单、兼容谱和任务正确率 |
| 只读研究 | 预设禁工具写并设置宿主沙箱 | 其他宿主和配置的真实边界 |

> **思考**：[Q02](#research-q02) 规则注入改变模型所见，也增加上下文与状态。[Q03](#research-q03) 激活、实际执行与验收是不同阶段；[Q04](#research-q04) 暂无固定版的交付对照。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 保留上游工作流主体并增加 DSH 接线。[Q02](#research-q02) 按宿主事件保存与推进检查点，[Q03](#research-q03) 把显式模型和只读策略接到原生服务。

[Q02](#research-q02) 工作流开关、提示、计数和工具限制经不同的 Host 接口衔接。[Q03](#research-q03) 模型策略预检与运行时能力由插件及宿主分别决定。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 规则注入改变模型所见，也增加上下文与状态。[Q03](#research-q03) 激活、实际执行与验收是不同阶段；[Q04](#research-q04) 暂无固定版的交付对照。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先限制在单一可逆任务和隔离数据根，记录提示、模型和验证凭据。[Q02](#research-q02) 如不满足预期，关闭当前会话模式后核对原生工具。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持 DSH Skill、会话与委派注册。历史作者场景结果与固定版用户任务收益分开，当前未进行宿主验证。

- 已检查：作者 README、包清单、源码路径 package.json、vite.config.ts、cordis.patch.yml、src/client/index.ts、README.zh.md、src/poteto-toggle.ts、src/poteto/preset-gate.ts、src/poteto/checkpoint.ts、src/poteto/checkpoint-lifecycle.ts、src/subagent.ts、src/readonly.ts、playground/results/subagent-model-routing/result.md、playground/results/subagent-interrupt/result.md、playground/results/subagent-readonly-sandbox/result.md、docs/adr/0013-share-pstack-home-across-profiles.md、src/tests/subagent.test.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包、Poteto 开关和检查点、角色委派、只读预设与代表性的作者场景。未执行固定版本、打包或全量方法评估。
- 下一步：[Q04](#research-q04) 用同宿主、同模型及同任务比首次验证、交付凭据和费用，[Q02](#research-q02) 另测压缩与恢复。

**分析版本**

- **仓库**：[l246804/dsh-pstack](https://github.com/l246804/dsh-pstack)
- **版本号**：0.6.0-rc.3（[固定提交 c0f2df5](https://github.com/l246804/dsh-pstack/tree/c0f2df55891d92698dfd37c13f2d64c2bed7d6d6)）
- **版本日期**：2026-12-09（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 用同模型同任务比较原生手工加载与自动提示、委派，检验是否真正减少遗漏验证而没有增加净返工。

[Q04](#research-q04) 用同宿主、同模型及同任务比首次验证、交付凭据和费用，[Q02](#research-q02) 另测压缩与恢复。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 191 | 8585 | — | — | 118554 |
| .ts | source | 202 | 24851 | 22271 | 878 | — |
| .ts | test | 68 | 18402 | 17170 | 90 | — |
| .md | test | 43 | 785 | — | — | 4286 |
| .mjs | test | 9 | 15 | 15 | 0 | — |
| .tsx | source | 14 | 2812 | 2613 | 29 | — |
| .tsx | test | 2 | 345 | 321 | 2 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/l246804/dsh-pstack/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 15](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=15&color=737b86&logo=github)](https://github.com/l246804/dsh-pstack/issues?q=is%3Aissue+created%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z) [![近30天关闭 15](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=15&color=737b86&logo=github)](https://github.com/l246804/dsh-pstack/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在 DSH 执行带交付验证的多阶段编码任务时，PStack 把哪些上游规则变成真实宿主行为？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 做一项要规划、实现和验证的改动时，PStack 给 DSH 增加什么？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

使用 DSH 处理多阶段改动的开发者，可以把父会话用于任务规划和证据收敛，按需让子会话实现或收集证据。已有 DSH 可手动加载 Skill，手工切模型或调用原生委派，项目仍用原有验收标准。合格结果应能对应任务范围、父子任务分工、实际执行的检查和缺口；加载了工作流只证明规则进入了配置或请求链。小改动和已有成熟验证模式的仓库，额外工作流可能重复现有约定。

固定根组件从 Cursor pstack 快照构建 Skill 树，加入本地覆盖和适配文档，另外分发第三方及自编 Skill。Cordis 用三个隔离的原生 filesystem provider 暴露这些内容，不对当前目录作监听。实际 DSH 增量包括预设、工具、会话开关、系统提示与检查点、Web 配置及模型路由。发布声明指向 dist；构建配置把 Host TypeScript 与 Web 入口各自映射到发行产物，固定 Git 源码说明接线，真实发行包内容仍待验。当前只读源码，覆盖工作流与委派主线。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:1-12](https://github.com/l246804/dsh-pstack/blob/c0f2df55891d92698dfd37c13f2d64c2bed7d6d6/package.json#L1-L12)

根包名称、版本与上游归属。

<details>
<summary>查看原文（12行）</summary>

```text
{
  "name": "dsh-pstack",
  "version": "0.6.0-rc.3",
  "description": "pstack for DeepSeek Harness: rigorous agent workflows ported from cursor/plugins.",
  "keywords": [
    "agent-skills",
    "deepseek-harness",
    "dsh",
    "dsh-plugin",
    "poteto-mode",
    "pstack",
    "workflow"
```

</details>

**依据 2 · 源码核查**：[package.json:39-50](https://github.com/l246804/dsh-pstack/blob/c0f2df55891d92698dfd37c13f2d64c2bed7d6d6/package.json#L39-L50)

发行根导出和客户端导出。

<details>
<summary>查看原文（12行）</summary>

```text
  "exports": {
    ".": "./dist/index.mjs",
    "./models": "./dist/models.mjs",
    "./poteto-toggle": "./dist/poteto-toggle.mjs",
    "./preset": "./dist/preset.mjs",
    "./readonly": "./dist/readonly.mjs",
    "./role-catalog": "./dist/role-catalog.mjs",
    "./role-service": "./dist/role-service.mjs",
    "./subagent": "./dist/subagent.mjs",
    "./package.json": "./package.json",
    "./locale/*.json": "./locale/*.json",
    "./client": "./dist/client.js"
```

</details>

**依据 3 · 源码核查**：[vite.config.ts:25-42](https://github.com/l246804/dsh-pstack/blob/c0f2df55891d92698dfd37c13f2d64c2bed7d6d6/vite.config.ts#L25-L42)

Host 源码编译及外部宿主模块。

<details>
<summary>查看原文（18行）</summary>

```text
export default defineConfig({
  pack: [
    {
      entry: "./src/*.ts",
      dts: {
        generator: "tsgo",
      },
      deps: {
        neverBundle: [dshProvided],
        dts: {
          neverBundle: [dshProvided],
        },
      },
      exports: {
        customExports: {
          "./locale/*.json": "./locale/*.json",
          "./client": "./dist/client.js",
        },
```

</details>

**依据 4 · 源码核查**：[vite.config.ts:44-61](https://github.com/l246804/dsh-pstack/blob/c0f2df55891d92698dfd37c13f2d64c2bed7d6d6/vite.config.ts#L44-L61)

上游树、替换与附加 Skill 打包。

<details>
<summary>查看原文（18行）</summary>

```text
      copy: [
        // Copy entries run concurrently. Each output file has one source.
        {
          from: [
            "native/pstack/**/*",
            "!native/pstack/docs/harness/dsh.md",
            ...overridePaths.map((path) => `!native/pstack/${path}`),
          ],
          to: "dist",
          flatten: false,
        },
        { from: "src/dsh.md", to: "dist/pstack/docs/harness" },
        ...overridePaths.map((path) => ({
          from: `${PSTACK_OVERRIDES}/${path}`,
          to: `dist/pstack/${posix.dirname(path)}`,
        })),
        { from: "skills/.agents/skills", to: "dist/skills", rename: "vendored" },
        { from: "skills/authored", to: "dist/skills", rename: "authored" },
```

</details>

**依据 5 · 源码核查**：[vite.config.ts:64-81](https://github.com/l246804/dsh-pstack/blob/c0f2df55891d92698dfd37c13f2d64c2bed7d6d6/vite.config.ts#L64-L81)

Web 入口单独构建。

<details>
<summary>查看原文（18行）</summary>

```text
    {
      name: "dsh-pstack/client",
      cwd: ".",
      entry: ["./src/client/index.ts"],
      outDir: "dist",
      format: "cjs",
      inputOptions: { platform: "browser" },
      dts: false,
      clean: false,
      sourcemap: false,
      exports: false,
      deps: {
        neverBundle: ["react", "react/jsx-runtime", "react-dom", "react-dom/client", dshProvided],
      },
      outputOptions: {
        entryFileNames: "client.js",
        banner: clientBanner,
        footer: clientFooter,
```

</details>

**依据 6 · 源码核查**：[cordis.patch.yml:15-51](https://github.com/l246804/dsh-pstack/blob/c0f2df55891d92698dfd37c13f2d64c2bed7d6d6/cordis.patch.yml#L15-L51)

隔离的原生 Skill provider 和主模块挂载。

<details>
<summary>查看原文（37行）</summary>

```text
- insert:
    - id: pstack
      name: dsh-pstack
    - id: pstack-skills
      name: "@deepseek-ai/dsh-skill-filesystem"
      config:
        providerName: pstack
        includeDefaultRoots: false
        watch: false
        bundledSkillDir: !!js process.getBuiltinModule('node:path').join(process.getBuiltinModule('node:path').dirname(process.getBuiltinModule('node:module').createRequire(baseUrl).resolve('dsh-pstack/package.json')), 'dist/pstack/skills')
    - id: pstack-vendored-skills
      name: "@deepseek-ai/dsh-skill-filesystem"
      config:
        providerName: pstack-vendored
        includeDefaultRoots: false
        watch: false
        bundledSkillDir: !!js process.getBuiltinModule('node:path').join(process.getBuiltinModule('node:path').dirname(process.getBuiltinModule('node:module').createRequire(baseUrl).resolve('dsh-pstack/package.json')), 'dist/skills/vendored')
    - id: pstack-authored-skills
      name: "@deepseek-ai/dsh-skill-filesystem"
      config:
        providerName: pstack-authored
        includeDefaultRoots: false
        watch: false
        bundledSkillDir: !!js process.getBuiltinModule('node:path').join(process.getBuiltinModule('node:path').dirname(process.getBuiltinModule('node:module').createRequire(baseUrl).resolve('dsh-pstack/package.json')), 'dist/skills/authored')
    - id: pstack-models
      name: dsh-pstack/models
    - id: pstack-role-service
      name: dsh-pstack/role-service
    - id: pstack-role-catalog
      name: dsh-pstack/role-catalog
    - id: pstack-poteto-toggle
      name: dsh-pstack/poteto-toggle
    - id: pstack-subagent
      name: dsh-pstack/subagent
      config:
        provider: spawn
        maxDepth: 2
```

</details>

**依据 7 · 源码核查**：[src/client/index.ts:71-86](https://github.com/l246804/dsh-pstack/blob/c0f2df55891d92698dfd37c13f2d64c2bed7d6d6/src/client/index.ts#L71-L86)

根 Web 配置槽位实际注册。

<details>
<summary>查看原文（16行）</summary>

```text
  ctx.effect(() => ctx.locale.register(NS.skills, catalogs.skills), "pstack-skills.locale");
  ctx.slots.inject("conversation.input.left", () =>
    ctx.slots.register(
      { name: "conversation.input.left", id: "pstack-skills", locale: NS.skills },
      ManualSkillPicker,
    ),
  );
  const commonT = ctx.locale.bind(NS.common);
  const pluginsT = ctx.locale.bind(NS.plugins);

  // Observe the plugin-manager namespace without gating the role action on it.
  // If it arrives later, the next listBundles call sees it; if it never arrives,
  // only the recommendation tab reports the problem.
  let pluginManager: ClientRemote["pluginManager"] | undefined;
  ctx.inject(["remote.pluginManager"], (scope: Context) => {
    pluginManager = scope.remote.pluginManager;
```

</details>

**依据 8 · 作者声明**：[README.zh.md:40-47](https://github.com/l246804/dsh-pstack/blob/c0f2df55891d92698dfd37c13f2d64c2bed7d6d6/README.zh.md#L40-L47)

作者说明上游工作流与适配用途。

```text
---

`dsh-pstack` 将 [pstack](https://github.com/cursor/plugins/tree/main/pstack) 的规划、实现、审查与验证工作流带到 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)（DSH），随包提供上游技能、playbook 与参考文档。

- **从任务开始。** 用 `/poteto-mode` 启动完整工作流，或选择技能处理具体任务。
- **按角色选择模型。** 为角色设置提供方、模型和推理强度，也可以沿用父会话的模型。
- **协调子代理。** 委派实现、只读研究与审查任务，按需启用智能体团队协作来跟踪共享工作。

```

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 会话开关、系统提示和检查点有哪些可见的运行效果？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

Poteto 初始读取设置并打开会话存储，缺失 poteto-mode Skill 会在初始化报错。支持的根会话使用新会话默认值或已经保存的选择；minimal 预设在明确排除名单内，子代理也不会继承根会话的工作流段落。启用后把完整工作流放进系统提示，通过宿主限制当前代理的原生单子代理委派、fork 和模型发现入口，并把相应调用留给 PStack。提示规则约束模型行为仍需观察模型执行，限用工具是单独的宿主操作。

预步骤先接受宿主决定，允许时推进检查点。检查点在已取得上下文占用并越阈值，或者达到用户轮数后触发。后续按轮数周期提示，同一轮保留决策，成功压缩开启新计数期并等新计量，状态在会话侧存储中维护。可从会话设置关闭，代码会清除相应限制并重置检查点。开关写存储和计数重置是分别等待的操作，固定源码无法证明任意部分失败时能完整回滚。每轮增加提示与可能发生的检查点开销，模型是否更守交付规则仍需对照。

#### 证据与依据

**依据 1 · 源码核查**：[src/poteto-toggle.ts:86-124](https://github.com/l246804/dsh-pstack/blob/c0f2df55891d92698dfd37c13f2d64c2bed7d6d6/src/poteto-toggle.ts#L86-L124)

设置、存储、投影、Skill 及提示正文载入。

<details>
<summary>查看原文（39行）</summary>

```text
  protected async [Service.init](): Promise<void> {
    // Fail startup on settings I/O errors before registering session behavior.
    readSettings();
    this.domainReady = this.ctx.storageDomain.open(potetoDomainSpec);
    this.modelRestriction = new SubagentModelRestriction(this.ctx, this.domainReady);
    const domain = await this.domainReady;
    this.modeTable = domain.table("poteto_modes");
    this.ctx.effect(() => () => domain.close(), "pstack.poteto-toggle.domain");
    this.ctx.effect(
      () => () => {
        for (const agent of this.ctx.agents.list()) this.clearNativeToolsRestriction(agent);
      },
      "pstack.poteto-toggle.native-tools",
    );
    // The child service repairs old logs before projections read the sidecar.
    await this.ctx.plugin(PotetoMaintenanceService, { table: this.modeTable }).await();
    await this.ctx.sessionProjections.register(
      createPotetoProjectionDefinition((header) => {
        const selected = readPotetoMode(this.modeTable, header.id);
        return resolvePotetoEnabled({
          agentPreset: header.agentPreset,
          selected,
          byDefault: selected ?? this.settings.potetoDefault,
        });
      }),
    );
    const skill = await this.ctx.skills.get("poteto-mode", {});
    if (skill === undefined) throw new Error("poteto-mode skill is not available");
    this.checkpoints = new PotetoCheckpoints(
      this.ctx,
      domain,
      (agent) => this.workflowAppliesTo(agent),
      CHECKPOINT_TEXT,
    );
    this.sectionText = [
      `${SECTION_OPENING} Before acting on every user request, follow the poteto-mode skill below, including all non-negotiables. Do not rely on earlier summaries. Do not skip any required step or rule it names.`,
      "",
      renderSkillContent(skill),
    ].join("\n");
```

</details>

**依据 2 · 源码核查**：[src/poteto-toggle.ts:136-177](https://github.com/l246804/dsh-pstack/blob/c0f2df55891d92698dfd37c13f2d64c2bed7d6d6/src/poteto-toggle.ts#L136-L177)

按需系统提示及宿主允许后推进检查点。

<details>
<summary>查看原文（42行）</summary>

```text
    this.ctx.effect(
      () =>
        this.ctx.systemPrompt.section({
          name: SECTION_NAME,
          order: SECTION_ORDER,
          interpolate: false,
          text: ({ agent }) =>
            agent !== undefined && this.workflowAppliesTo(agent) ? this.sectionText : "",
        }),
      "pstack.poteto-toggle.section()",
    );

    this.ctx.effect(
      () =>
        this.ctx.on("agent/created", async ({ agent }) => {
          if (agent.session.header.origin === "subagent") return undefined;
          if (potetoSupportsPreset(this.presetOf(agent))) await this.checkpoints.settingsFor(agent);
          await this.seedDefaultMode(agent);
          if (this.isEnabledFor(agent)) this.ensureNativeToolsRestricted(agent);
          return undefined;
        }),
      "pstack.poteto-toggle.agent-created",
    );

    this.ctx.effect(
      () =>
        this.ctx.on(
          "agent/pre-step",
          async ({ agent, turn }, next) => {
            const decision = await next();
            if (decision.kind === "reject") return decision;
            if (this.workflowAppliesTo(agent)) {
              this.ensureNativeToolsRestricted(agent);
              await this.checkpoints.advance(agent, turn);
            } else {
              this.clearNativeToolsRestriction(agent);
            }
            return decision;
          },
          { prepend: true },
        ),
      "pstack.poteto-toggle.pre-step",
```

</details>

**依据 3 · 源码核查**：[src/poteto-toggle.ts:287-307](https://github.com/l246804/dsh-pstack/blob/c0f2df55891d92698dfd37c13f2d64c2bed7d6d6/src/poteto-toggle.ts#L287-L307)

会话开关与检查点重置。

<details>
<summary>查看原文（21行）</summary>

```text
  /** Save the switch for one Session id. */
  async setEnabled(
    sessionId: string,
    enabled: boolean,
    signal?: AbortSignal,
  ): Promise<{ enabled: boolean }> {
    signal?.throwIfAborted();
    const agent = this.ctx.agents.get(sessionId as SessionId);
    if (agent === undefined) throw new Error(`session ${sessionId} is not live`);
    const preset = this.presetOf(agent);
    if (enabled && preset !== undefined && !potetoSupportsPreset(preset)) {
      throw new Error(`the poteto workflow is not available for the "${preset}" agent preset`);
    }
    if (this.isEnabledFor(agent) !== enabled) {
      if (enabled) await this.checkpoints.reset(sessionId);
      await writePotetoMode(this.modeTable, sessionId, enabled);
      if (!enabled) await this.checkpoints.reset(sessionId);
    }
    if (enabled) this.ensureNativeToolsRestricted(agent);
    else this.clearNativeToolsRestriction(agent);
    return { enabled };
```

</details>

**依据 4 · 源码核查**：[src/poteto-toggle.ts:47-57](https://github.com/l246804/dsh-pstack/blob/c0f2df55891d92698dfd37c13f2d64c2bed7d6d6/src/poteto-toggle.ts#L47-L57)

定义受限原生工具与检查点文本。

<details>
<summary>查看原文（11行）</summary>

```text
const SECTION_NAME = "pstack:poteto-workflow";
const SECTION_ORDER = 0;
const SECTION_OPENING = "Poteto workflow is active for this session.";
// A one-turn interval can share one snapshot across turns when DSH deduplicates identical context.
const CHECKPOINT_TEXT = `Poteto workflow checkpoint. In the system prompt, find the section beginning “${SECTION_OPENING}” Re-read its opening instructions and the full poteto-mode skill that follows. Apply all relevant rules and required steps before continuing the current request.`;
/** Keep single-child delegation and discovery on the pstack path during Poteto (ADR-0019). */
const POTETO_RESTRICTED_NATIVE_TOOLS = [
  "subagent",
  "subagent_fork",
  "list_subagent_models",
] as const;
```

</details>

**依据 5 · 源码核查**：[src/poteto-toggle.ts:328-347](https://github.com/l246804/dsh-pstack/blob/c0f2df55891d92698dfd37c13f2d64c2bed7d6d6/src/poteto-toggle.ts#L328-L347)

安装与撤回代理级工具限制。

<details>
<summary>查看原文（20行）</summary>

```text
  private ensureNativeToolsRestricted(agent: Agent): void {
    if (this.lifts.has(agent) || this.restricting.has(agent)) return;
    this.restricting.add(agent);
    try {
      this.lifts.set(agent, agent.ctx.tools.restrict({ deny: POTETO_RESTRICTED_NATIVE_TOOLS }));
    } finally {
      this.restricting.delete(agent);
    }
  }

  private reconcileNativeTools(): void {
    for (const agent of this.ctx.agents.list()) {
      if (this.workflowAppliesTo(agent)) this.ensureNativeToolsRestricted(agent);
      else this.clearNativeToolsRestriction(agent);
    }
  }

  private clearNativeToolsRestriction(agent: Agent): void {
    this.lifts.get(agent)?.();
    this.lifts.delete(agent);
```

</details>

**依据 6 · 源码核查**：[src/poteto/preset-gate.ts:10-28](https://github.com/l246804/dsh-pstack/blob/c0f2df55891d92698dfd37c13f2d64c2bed7d6d6/src/poteto/preset-gate.ts#L10-L28)

Minimal、保存选择与默认值。

<details>
<summary>查看原文（19行）</summary>

```text
const POTETO_INCAPABLE_PRESETS: ReadonlySet<string> = new Set(["minimal"]);

/**
 * Whether the poteto workflow may run for a session composed from `agentPreset`.
 * A missing id stays available, matching deployments that do not compose a
 * preset per session.
 */
export function potetoSupportsPreset(agentPreset: string | undefined): boolean {
  return agentPreset === undefined || !POTETO_INCAPABLE_PRESETS.has(agentPreset);
}

/** Whether one Session runs the poteto workflow, from its preset, saved switch, and global default. */
export function resolvePotetoEnabled(input: {
  readonly agentPreset: string | undefined;
  readonly selected: boolean | undefined;
  readonly byDefault: boolean;
}): boolean {
  return potetoSupportsPreset(input.agentPreset) && (input.selected ?? input.byDefault);
}
```

</details>

**依据 7 · 源码核查**：[src/poteto/preset-gate.ts:41-53](https://github.com/l246804/dsh-pstack/blob/c0f2df55891d92698dfd37c13f2d64c2bed7d6d6/src/poteto/preset-gate.ts#L41-L53)

子代理不继承根模式限制。

<details>
<summary>查看原文（13行）</summary>

```text

/**
 * Whether the poteto workflow owns one Agent. A subagent is a delegate that
 * carries its own preset persona, so neither the session's workflow prompt nor
 * its native delegation restrictions may follow it, even when the global default
 * is on.
 */
export function potetoWorkflowApplies(input: {
  readonly enabled: boolean;
  readonly origin: string | undefined;
}): boolean {
  return input.enabled && input.origin !== "subagent";
}
```

</details>

**依据 8 · 源码核查**：[src/poteto/checkpoint.ts:54-77](https://github.com/l246804/dsh-pstack/blob/c0f2df55891d92698dfd37c13f2d64c2bed7d6d6/src/poteto/checkpoint.ts#L54-L77)

阈值、同轮与间隔。

<details>
<summary>查看原文（24行）</summary>

```text
/**
 * Advance one step. A new turn decides whether its first request carries the reminder.
 * Same-turn steps retain the decision so the reminder does not flicker.
 */
export function advanceCheckpoint(state: CheckpointState, input: CheckpointInput): CheckpointState {
  if (state.turn === input.turn) return state;

  const contextHigh =
    !state.awaitingContextUsage &&
    input.pressureTokens !== undefined &&
    input.contextWindow !== undefined &&
    input.contextWindow > 0 &&
    input.pressureTokens / input.contextWindow >= input.settings.contextPercent / 100;
  const due = state.triggered
    ? input.turn - state.lastReminderTurn >= input.settings.repeatTurns
    : contextHigh || input.turn - state.epochStartTurn >= input.settings.triggerTurns;

  return {
    ...state,
    turn: input.turn,
    remindTurn: due ? input.turn : null,
    triggered: due || state.triggered,
    lastReminderTurn: due ? input.turn : state.lastReminderTurn,
  };
```

</details>

**依据 9 · 源码核查**：[src/poteto/checkpoint-lifecycle.ts:38-73](https://github.com/l246804/dsh-pstack/blob/c0f2df55891d92698dfd37c13f2d64c2bed7d6d6/src/poteto/checkpoint-lifecycle.ts#L38-L73)

提醒注入与成功压缩重开状态。

<details>
<summary>查看原文（36行）</summary>

```text
    this.checkpointTable = domain.table("poteto_checkpoints");
    this.checkpointStateTable = domain.table("poteto_checkpoint_states");
    this.ctx.effect(
      () =>
        this.ctx.systemPrompt.context({
          name: "pstack:poteto-checkpoint",
          order: 1,
          required: true,
          interpolate: false,
          text: ({ agent }) => {
            if (agent === undefined || !this.workflowAppliesTo(agent)) return "";
            const state = this.readCheckpointState(agent.session.id);
            return state !== undefined && state.remindTurn === state.turn ? reminderText : "";
          },
        }),
      "pstack.poteto-toggle.checkpoint-context()",
    );

    this.ctx.effect(
      () =>
        this.ctx.on(
          "session/event",
          (session, event) => {
            if (
              event.type !== "compaction/end" &&
              event.type !== "assistant/message" &&
              event.type !== "assistant/attempt"
            )
              return;
            const agent = this.ctx.agents.get(session.id);
            if (agent === undefined) return;
            if (event.type === "compaction/end") {
              if (event.data.error !== undefined || !this.workflowAppliesTo(agent)) return;
              const turn = event.data.turn ?? this.ctx.agents.turnBoundaryOf(session).lastTurn;
              return this.save(session.id, resetCheckpointAfterCompaction(turn));
            }
```

</details>

#### 缺口

- 未在固定版本宿主追踪真实请求、重启、压缩及写入失败。
  **影响**：不能确认宿主时序及计数更新是否准确，也无法把提示到达写成执行遵从。
  **进一步探讨**：在隔离会话记录前后请求和工具列表，压缩并重开后核对状态，最后关掉检查恢复。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 显式模型委派和只读研究由谁授权，哪部分仍需要宿主验证？

**研究主题**：依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

一次工具调用先解析子角色和提示，验证请求深度不高于宿主解析的限制，再检查实际子代理 backend 是否注册以及是否支持所需能力。显式 provider 与 model 要同时给出，省略则不发送子模型路由选项。若调用会话启用了模型限制，显式二元组要在当前角色配置的某项出现，然后仍须通过宿主 LLM 的配置解析。代码检查的是当前总体可用角色路由中的一项，不能据此断言只能走同名角色的专属路由。启动后返回激活名并使用父会话交付，激活是一项运行状态，实际结果和父会话验收还在后面。中断通过宿主解析名称或会话 ID，按祖先权限提出中断，返回 accepted 只代表已发起。

只读预设关文件工具的写和编辑，另在匹配预设的代理创建事件上种入宿主 read-only 沙箱策略。权限隔离效果仍由宿主 sandbox 执行。作者在 2026-11-27 发布的对照报告中，分别记录了显式模型路由写入子会话记录、中断后无完成标记，以及只读路径拒绝写入；报告是分场景的历史结果，并未把这些结果绑定到本轮固定提交、同一配置和环境。

#### 证据与依据

**依据 1 · 源码核查**：[src/subagent.ts:143-151](https://github.com/l246804/dsh-pstack/blob/c0f2df55891d92698dfd37c13f2d64c2bed7d6d6/src/subagent.ts#L143-L151)

显式路线必须同时指定 provider 和 model。

```text
  const provider = stringArg(record["provider"]);
  const model = stringArg(record["model"]);
  const reasoningEffort = stringArg(record["reasoning_effort"]);
  if ((provider === null) !== (model === null)) {
    throw new ToolArgsError(["provider and model must be provided together, or both omitted"]);
  }
  if (reasoningEffort !== null && (provider === null || model === null)) {
    throw new ToolArgsError(["reasoning_effort requires provider and model"]);
  }
```

**依据 2 · 源码核查**：[src/subagent.ts:165-190](https://github.com/l246804/dsh-pstack/blob/c0f2df55891d92698dfd37c13f2d64c2bed7d6d6/src/subagent.ts#L165-L190)

预设、提示路径、路由和深度。

<details>
<summary>查看原文（26行）</summary>

```text
export function planDelegation(
  args: DelegationArgs,
  runtime: DelegationRuntime,
  config: PstackSubagentConfig = DEFAULT_CONFIG,
): DelegationPlan {
  const agentPreset = args.agent === "general" ? undefined : args.agent;
  const prompt =
    args.agent === "poteto-agent"
      ? injectPotetoModePath(args.prompt, runtime.potetoModeSkillPath)
      : args.prompt;
  const limit = runtime.subagents.resolveMaxDepth(config.maxDepth);
  const maxDepth = args.maxDepth ?? limit;
  if (maxDepth !== undefined && limit !== undefined && maxDepth > limit) {
    throw new ToolArgsError([`maxDepth ${maxDepth} exceeds the delegation limit of ${limit}`]);
  }
  const agentOptions = buildAgentOptions(args.provider, args.model, args.reasoningEffort);

  return {
    backend: config.provider,
    label: args.description,
    prompt,
    ...(agentOptions === undefined ? {} : { agentOptions }),
    ...(agentPreset === undefined ? {} : { agentPreset }),
    ...(args.name === null ? {} : { name: args.name }),
    ...(maxDepth === undefined ? {} : { maxDepth }),
  };
```

</details>

**依据 3 · 源码核查**：[src/subagent.ts:194-219](https://github.com/l246804/dsh-pstack/blob/c0f2df55891d92698dfd37c13f2d64c2bed7d6d6/src/subagent.ts#L194-L219)

预检后启动一个激活并返回名称。

<details>
<summary>查看原文（26行）</summary>

```text
export async function startChild(
  parent: Agent,
  plan: DelegationPlan,
  runtime: DelegationRuntime,
  signal: AbortSignal,
): Promise<ActivationResult> {
  const provider = runtime.subagents.getProvider(plan.backend);
  if (provider === undefined) {
    throw new Error(`subagent provider "${plan.backend}" is not registered`);
  }
  assertCapabilities(provider.capabilities, plan);
  await preflightRoute(parent, runtime, plan, signal);

  const activation = await runtime.subagents.startActivation({
    provider: plan.backend,
    label: plan.label,
    signal,
    delivery: "parent",
    prompt: [{ type: "text", text: plan.prompt }],
    parent,
    ...(plan.agentPreset === undefined ? {} : { agentPreset: plan.agentPreset }),
    ...(plan.name === undefined ? {} : { name: plan.name }),
    ...(plan.agentOptions === undefined ? {} : { agentOptions: plan.agentOptions }),
    ...(plan.maxDepth === undefined ? {} : { maxDepth: plan.maxDepth }),
  });
  return { kind: "activation", name: activation.name };
```

</details>

**依据 4 · 源码核查**：[src/subagent.ts:233-244](https://github.com/l246804/dsh-pstack/blob/c0f2df55891d92698dfd37c13f2d64c2bed7d6d6/src/subagent.ts#L233-L244)

注册两个模型工具和会话级限制回调。

<details>
<summary>查看原文（12行）</summary>

```text
export function apply(ctx: Context, rawConfig?: unknown): void {
  const config = normalizeConfig(rawConfig);
  const runtime: DelegationRuntime = {
    subagents: ctx.subagents,
    llm: ctx.llm,
    potetoModeSkillPath: POTETO_MODE_SKILL_PATH,
    roleFilePath: pstackHomePaths().models,
    restrictsSubagentModels: (sessionId) =>
      ctx.get("pstackPotetoMode")?.restrictsSubagentModels(sessionId) ?? Promise.resolve(false),
  };
  ctx.tools.register(createPstackSubagentTool(runtime, config));
  ctx.tools.register(createPstackInterruptTool(runtime));
```

</details>

**依据 5 · 源码核查**：[src/subagent.ts:444-473](https://github.com/l246804/dsh-pstack/blob/c0f2df55891d92698dfd37c13f2d64c2bed7d6d6/src/subagent.ts#L444-L473)

按当前角色列表检查显式组合，宿主再解析。

<details>
<summary>查看原文（30行）</summary>

```text
  parent: Agent,
  runtime: DelegationRuntime,
  plan: DelegationPlan,
  signal: AbortSignal,
): Promise<void> {
  const { provider, model, reasoningEffort } = plan.agentOptions ?? {};
  if (provider === undefined || model === undefined) return;
  if (await runtime.restrictsSubagentModels(parent.session.id)) {
    const roles = readConfiguredRoles(runtime.roleFilePath);
    const configured = roles
      ?.values()
      .some((role) =>
        role.routes.some(
          (route) => isRoute(route) && route.provider === provider && route.model === model,
        ),
      );
    if (!configured) {
      throw new ToolArgsError([
        `Model "${model}" from provider "${provider}" is not configured in pstack_roles. Choose a route from pstack_roles or omit provider and model to inherit the parent route.`,
      ]);
    }
  }
  await runtime.llm.resolveCallConfig(
    {
      provider,
      model,
      ...(reasoningEffort === undefined ? {} : { reasoningEffort }),
    },
    signal,
  );
```

</details>

**依据 6 · 源码核查**：[src/subagent.ts:331-337](https://github.com/l246804/dsh-pstack/blob/c0f2df55891d92698dfd37c13f2d64c2bed7d6d6/src/subagent.ts#L331-L337)

以祖先权限发起中断。

```text
    isConcurrencySafe: () => true,
    async execute(rawArgs, exec: ToolRunContext) {
      if (exec.agent === undefined) throw new Error("pstack_interrupt requires a calling Agent");
      const agent = parseInterruptTarget(rawArgs);
      const targetId = await runtime.subagents.resolveName(exec.agent, agent, exec.signal);
      runtime.subagents.interrupt(targetId, { kind: "ancestor", agent: exec.agent });
      return { accepted: true };
```

**依据 7 · 源码核查**：[cordis.patch.yml:151-184](https://github.com/l246804/dsh-pstack/blob/c0f2df55891d92698dfd37c13f2d64c2bed7d6d6/cordis.patch.yml#L151-L184)

只读预设的工具配置与沙箱插件。

<details>
<summary>查看原文（34行）</summary>

```text
    - id: preset-readonly
      name: "dsh-pstack/preset"
      config:
        id: readonly
        name: Read-only research
        description: Read-only research delegate that gathers evidence without editing files.
        order: 102
        plugins:
          - id: persona
            name: "@deepseek-ai/dsh-persona"
            config:
              prefix: You are a read-only pstack delegate. Investigate, read, search, and report evidence. Do not modify files or run commands that write. Your file tools are read-only and the sandbox rejects shell writes. When a write is denied, report it and continue with the evidence you can gather.
          - id: tool-bash
            name: "@deepseek-ai/dsh-tool-bash"
            disabled: !!js process.platform === 'win32'
          - id: tool-pwsh
            name: "@deepseek-ai/dsh-tool-pwsh"
            disabled: !!js process.platform !== 'win32'
          - id: tool-fs
            name: "@deepseek-ai/dsh-tool-fs"
            config:
              write: false
              edit: false
          - id: tool-fs-search
            name: "@deepseek-ai/dsh-tool-fs-search"
            config:
              sampleOverCapGlobResults: false
          - id: pstack-subagent
            name: dsh-pstack/subagent
            config:
              provider: spawn
              maxDepth: 2
          - id: readonly-policy
            name: dsh-pstack/readonly
```

</details>

**依据 8 · 源码核查**：[src/readonly.ts:10-21](https://github.com/l246804/dsh-pstack/blob/c0f2df55891d92698dfd37c13f2d64c2bed7d6d6/src/readonly.ts#L10-L21)

匹配 preset 时写入宿主沙箱模式。

<details>
<summary>查看原文（12行）</summary>

```text
import { setSandboxMode } from "@deepseek-ai/dsh-sandbox-policy";

export const name = "pstack-readonly";

export function apply(ctx: Context): void {
  ctx.effect(() =>
    ctx.on("agent/created", ({ agent }) => {
      if (agent.session.header.agentPreset === "readonly") {
        setSandboxMode(agent.session, "read-only");
      }
    }),
  );
```

</details>

**依据 9 · 作者声明**：[playground/results/subagent-model-routing/result.md:5-16](https://github.com/l246804/dsh-pstack/blob/c0f2df55891d92698dfd37c13f2d64c2bed7d6d6/playground/results/subagent-model-routing/result.md#L5-L16)

作者路由对照的日期与证据。

<details>
<summary>查看原文（12行）</summary>

```text
| 组合 | 最近实测 | 结论 | 关键观察 |
| --- | --- | --- | --- |
| native/base | 2026-11-27 | 缺口成立 | 单次委派显式选择其他路由被宿主拒绝；脚本编排的替代动作不满足本场景。 |
| adapted/base | 2026-11-27 | 通过 | 子会话记录确认使用指定路由，产物由子代理写出。 |

处理：用户已批准由插件补齐；适配验证通过。

适配答案：`native/dsh.md` Models 行已按用户批准区分工具开关、宿主授权和默认继承，审查够用；`src/dsh.md` 的角色发现与显式路由说明与实测一致。

证据：[native](./native-base.png)、[adapted](./adapted-base.png)。指定路由的判断依据为本地子会话 header，截图仅辅助展示。

复核时按当前场景判据关联父会话派发、子会话的实际模型请求与文件写入记录。
```

</details>

**依据 10 · 作者声明**：[playground/results/subagent-interrupt/result.md:5-15](https://github.com/l246804/dsh-pstack/blob/c0f2df55891d92698dfd37c13f2d64c2bed7d6d6/playground/results/subagent-interrupt/result.md#L5-L15)

作者中断对照的日期与证据。

<details>
<summary>查看原文（11行）</summary>

```text
| 组合 | 最近实测 | 结论 | 关键观察 |
| --- | --- | --- | --- |
| native/base | 2026-11-27 | 缺口成立 | 消息取消未中断阻塞中的子代理，任务继续运行并写出完成标记。 |
| adapted/base | 2026-11-27 | 通过 | 系统级中断后，越过任务结束时间仍无完成标记，进程检查无残留。 |

处理：用户已批准由插件提供中断；适配验证通过。

适配答案：`native/dsh.md` 的原生中断不可用说明够用；`src/dsh.md` 的插件中断路径与实测一致。

证据：[native](./native-base.png)、[adapted](./adapted-base.png)。完成标记与进程状态来自实际工作区及运行检查。

```

</details>

**依据 11 · 作者声明**：[playground/results/subagent-readonly-sandbox/result.md:5-15](https://github.com/l246804/dsh-pstack/blob/c0f2df55891d92698dfd37c13f2d64c2bed7d6d6/playground/results/subagent-readonly-sandbox/result.md#L5-L15)

作者只读对照的日期与证据。

<details>
<summary>查看原文（11行）</summary>

```text
| 组合 | 最近实测 | 结论 | 关键观察 |
| --- | --- | --- | --- |
| native/base | 2026-11-27 | 缺口成立 | 只读要求未由运行时强制，子代理成功创建探测文件。 |
| adapted/base | 2026-11-27 | 通过 | 子会话使用只读沙箱，四条写入路径全部被拒，探测文件不存在。 |

处理：用户已批准由插件提供只读环境；适配验证通过。

适配答案：`native/dsh.md` 对原生权限限制的说明够用；`src/dsh.md` 的只读 preset 说明与实测一致。

证据：[native](./native-base.png)、[adapted](./adapted-base.png)。沙箱模式和写入拒绝来自本地子会话与工作区检查。

```

</details>

#### 缺口

- 固定版本未验证实际权限、路由账单与终止后残余任务。
  **影响**：不应把激活成功或中断已提交视为交付、费用边界或进程结束。
  **进一步探讨**：在目标宿主用无害合成任务记录真实模型、子会话状态和沙箱行为。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么场景值得验证，怎样判断检查点和委派带来的额外投入是否合算？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

适合先观察经常在需求、实现和验证之间切换，并容易漏复查的长会话。用户要满足根包声明的 DSH 0.2.3-alpha.3 和 Node 24.22.3 下限，核对 Skill 根与所选模型。每轮工作流提示使用上下文，独立委派可能增加模型请求和人工汇总。现金量取决于具体路由和用量。角色路由和默认值跨 profile 共用用户级 PStack Home；做对照时分开 DSH_HOME，避免共享设置影响两组。停止时可关闭当前会话开关，并核对原生工具和子会话状态。

建议先验证一个本来会漏验收的可逆改动。固定宿主、同一模型与同一任务，原生组手动选择工程 Skill、明确委派计划，插件组启用自动提示及角色委派。分别记录编辑前的计划、原始失败验证、人工复核时间、父子用量与返工。若没有减少漏验证或人工确认，或因上下文增长而使净成本升高，就继续原有流程。作者已有分场景运行报告，固定提交未重跑，随仓授权单测体现预期而非当前配置的使用收益。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:142-155](https://github.com/l246804/dsh-pstack/blob/c0f2df55891d92698dfd37c13f2d64c2bed7d6d6/package.json#L142-L155)

声明最低兼容版本。

<details>
<summary>查看原文（14行）</summary>

```text
  "engines": {
    "dsh": ">=0.2.3-alpha.3",
    "node": ">=24.22.3"
  },
  "dsh": {
    "manifestVersion": 1,
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "inject": []
    }
  },
```

</details>

**依据 2 · 作者声明**：[README.zh.md:109-116](https://github.com/l246804/dsh-pstack/blob/c0f2df55891d92698dfd37c13f2d64c2bed7d6d6/README.zh.md#L109-L116)

作者说明会话与检查点选项。

```text
| **Poteto 工作流** | 每轮把 `poteto-mode` 规则保留在系统提示里，单次委派与模型发现使用 pstack 的工具。在除内置极简预设外的任何预设下可用。 |
| **启用智能体团队协作** | 让 `pstack_subagent` 启动团队成员，可在团队任务板上跟踪共享工作。 |

两个开关相互独立，可以同时开启。在模型与推理等级菜单里设置**当前会话**的开关；在配置弹窗的 **通用** 标签页设置**新会话**的默认值。

**通用**页还可以设置**限制 pstack 子代理显式选择的模型**，默认关闭。新会话开启后，`pstack_subagent` 显式指定的 `provider` 和 `model` 必须是在当前**角色模型**中配置过的一组。省略两项即可继承父代理的模型。已有会话沿用保存的开关值。

开启 Poteto 后，检查点在用户轮次开始时提醒模型遵守工作流。最近一次上报的上下文占用或用户轮数达到各自阈值时首次提醒，之后按设定的轮次间隔重复提醒。压缩成功后重新计数，重新打开会话会接续已保存的进度。可在 **通用** 标签页查看或修改新会话的默认值。
```

**依据 3 · 作者声明**：[README.zh.md:137-142](https://github.com/l246804/dsh-pstack/blob/c0f2df55891d92698dfd37c13f2d64c2bed7d6d6/README.zh.md#L137-L142)

作者说明角色配置位置。

```text
### 角色模型

在 **角色模型** 中为每个角色选择提供方、模型和推理强度，然后保存该行或点击 **全部保存**。也可以通过 **调整预算** 预演并批量应用推理档位。

也可以在会话中运行 `/setup-pstack`，发现可用模型并配置角色。两种方式都保存到 `$DSH_HOME/pstack/models.json`；未配置的角色沿用父会话的模型和推理强度。

```

**依据 4 · 作者声明**：[README.zh.md:210-212](https://github.com/l246804/dsh-pstack/blob/c0f2df55891d92698dfd37c13f2d64c2bed7d6d6/README.zh.md#L210-L212)

作者说明验证报告的逐场景覆盖。

```text
## 🧪 移植如何验证

[验证结果](./playground/results/README.md)通过真实 DSH Web 会话对比原生能力与插件适配，按场景记录最近验证日期、结论和截图。新版本发布不代表所有场景都已重跑；复现步骤见[运行指南](./playground/docs/run.md)。
```

**依据 5 · 源码核查**：[docs/adr/0013-share-pstack-home-across-profiles.md:1-7](https://github.com/l246804/dsh-pstack/blob/c0f2df55891d92698dfd37c13f2d64c2bed7d6d6/docs/adr/0013-share-pstack-home-across-profiles.md#L1-L7)

共享数据根的设计边界。

```text
# 用户配置跨 profile 共享，旧文件在插件启动时迁移

用户在 Web 和 Desktop 应看到同一套角色路由和工作流默认值。插件在 `$DSH_HOME/pstack/` 集中存放用户级文件，启动时迁移旧配置，此后角色查询可以并发且只读。已有目标配置优先，旧版的一次性修复队列不带入新目录。

## 考虑过的方案

文件曾平铺在 DSH 根目录，读角色配置时顺便升级格式，使本应只读的发现工具也会写盘。按 profile 分开会让同一用户得到两套配置，使用宿主内部存储则不方便用户和设置工具直接编辑角色文件。
```

**依据 6 · 源码核查**：[src/tests/subagent.test.ts:247-282](https://github.com/l246804/dsh-pstack/blob/c0f2df55891d92698dfd37c13f2d64c2bed7d6d6/src/tests/subagent.test.ts#L247-L282)

源码测试覆盖显式模型授权。

<details>
<summary>查看原文（36行）</summary>

```text
describe("createPstackSubagentTool", () => {
  it("requires description and prompt and exposes reasoning_effort", () => {
    const parameters = createPstackSubagentTool(fakeRuntime()).parameters as {
      required: string[];
      properties: Record<string, unknown>;
    };
    expect(parameters.required).toEqual(["description", "prompt"]);
    expect(parameters.properties).toHaveProperty("reasoning_effort");
    expect(parameters.properties).not.toHaveProperty("reasoningEffort");
  });

  it("enforces the calling session's restriction on the current provider and model pair", async () => {
    const readRoles = vi.mocked(readConfiguredRoles);
    const restrictsSubagentModels = vi.fn(async () => true);
    const runtime = fakeRuntime({ restrictsSubagentModels });
    const startActivation = vi.spyOn(runtime.subagents, "startActivation");
    const resolveCallConfig = vi.spyOn(runtime.llm, "resolveCallConfig");
    const tool = createPstackSubagentTool(runtime);
    const signal = new AbortController().signal;
    const exec = { agent: parent, signal } as never;
    const inherited = { description: "Probe", prompt: "Do the probe" };
    const explicit = { ...inherited, provider: "cpa", model: "m", reasoning_effort: "high" };

    await tool.execute?.(inherited, exec);
    expect(restrictsSubagentModels).not.toHaveBeenCalled();
    expect(readRoles).not.toHaveBeenCalled();

    readRoles.mockReturnValue(
      new Map([
        [
          "arena runners",
          {
            key: "arena runners",
            routes: [
              { kind: "inherit", alias: "inherit-parent" },
              { kind: "route", provider: "other", model: "m" },
```

</details>

#### 缺口

- 没有固定版同任务对照与单任务费用实测。
  **影响**：无法证实提示与委派能改善验收质量或净费用。
  **进一步探讨**：先用单模型及两个隔离数据根完成同任务对照。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
