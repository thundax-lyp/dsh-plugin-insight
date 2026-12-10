# Oh Story

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[b920a75](https://github.com/zenstory-ai/oh-story-dsh/tree/b920a75afe434ac2e104d4da3fdfd315650e333b/packages/dsh-plugin)

<!-- BEGIN META -->
[![GitHub ★ 883](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=883&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zenstory-ai/oh-story-dsh) [![npm 30d 7,970](https://img.shields.io/static/v1?label=npm+30d&message=7%2C970&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@oh-story/dsh) [![最新发布 2026-12-08](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-08&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@oh-story/dsh)
<!-- END META -->

> **功能**：面向 DeepSeek Harness 的小说、短剧、互动游戏与视频解说工作台，在会话中查看编辑文件和预览产物。

> **亮点**：[Q01](#research-q01) 宿主会话里将创作阶段、文件和领域视图结合。[Q02](#research-q02) 工件与任务投递在同一会话中可对照，并支持主动载入新的游戏版本。

> **主要限制**：[Q02](#research-q02) 任务投递、发现工件和内容验收是三个不同结果。[Q03](#research-q03) 权限与编辑一致性依赖宿主，媒体能力还要单独装配。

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
  - [Q01 · 已有原始故事素材的创作者通过工作台可以少做哪些交接？](#detail-section-11)
  - [Q02 · 模型指令、短剧制作和互动游戏的实际结果如何区分？](#detail-section-12)
  - [Q03 · 手改稿件与 Agent 并行，以及媒体设备缺失时，哪些条件决定产物能否交付？](#detail-section-13)
  - [Q04 · 投入和退出成本如何判断，怎样验证这套工作台真能减少返工？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：独立创作者要将已有故事素材改成短篇互动原型或解说，并能对照原始素材和阶段结果。

在 DSH 完成写作和代码操作，分别用文件编辑器、浏览器与播放器手工检查工程。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 领域工作台 | 预览和编辑当前创作项目 | 兼容 DSH Web 与目标会话 |
| 角色和制作 | 按当前会话派发提示及聚焦任务 | 依赖宿主工具与独立媒体服务 |
| 游戏与媒体预览 | 核对构建和制作产物 | 有可访问构建或媒体才能打开 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 Node、DSH Web 和会话服务 | 是 | 加载工作台并编辑项目 | 使用标准编辑器与原始项目文件 |
| 宿主模型、原生权限和会话文件服务 | 主动生产需要 | 发提示、读写文件及跟踪队列 | 只读查看或退出工作台 |
| Python、ffmpeg、媒体供应商 | 按生产阶段 | 本地处理或可选生成 | 仅浏览或人工处理，核查 preflight |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 创作者打开隔离工程并选择工作台 | 版本、会话和目录匹配 |
| 制作 | 给当前会话发需求并记录果物 | 工作台能对应实际文件和版本 |
| 验收 | 试玩一条完整交互或回看质检提示 | 问题无法定位时回普通文件和宿主日志 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 本机运行环境与素材 | 核对宿主和项目类型 | 安装用时未测 |
| 持续 | 模型、可选供应商与本地渲染 | 核对实际工件与费用 | 固定版单任务费用未知 |
| 恢复 | 重算或重生成成本未知 | 读回队列、比较磁盘与草稿 | 查明状态后再决定重试 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 减少工具切换 | 多种项目视图与原生会话结合 | 实际用时与返工 |
| 预览游戏与媒体 | 根据已有工件提供版本及预览状态 | 游戏可完成性和内容质量 |
| 区分失败与完成 | 版本对比、任务关联和质检提示 | 重试费用及生产服务运行结果 |

> **思考**：[Q02](#research-q02) 任务投递、发现工件和内容验收是三个不同结果。[Q03](#research-q03) 权限与编辑一致性依赖宿主，媒体能力还要单独装配。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 宿主会话里将创作阶段、文件和领域视图结合。[Q02](#research-q02) 工件与任务投递在同一会话中可对照，并支持主动载入新的游戏版本。

[Q03](#research-q03) Host 与工作区文件服务负责协调编辑，[Q02](#research-q02) 工作台承担任务和工件视图，实际运行和授权仍由宿主控制。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 任务投递、发现工件和内容验收是三个不同结果。[Q03](#research-q03) 权限与编辑一致性依赖宿主，媒体能力还要单独装配。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 在独立 profile 用短篇合成素材制作一个小原型，实际完成一条互动后再评价是否扩展；[Q02](#research-q02) 派发不明时先读回成果。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持插件挂载、会话级编辑预览与生产跟踪。媒体链、浏览器兼容和交付效率未在固定版本实测。

- 已检查：作者 README、包清单、源码路径 packages/dsh-plugin/package.json、packages/dsh-plugin/cordis.patch.yml、packages/dsh-plugin/src/index.ts、packages/dsh-plugin/src/client/index.tsx、packages/dsh-plugin/README.md、packages/dsh-plugin/src/production-tool.ts、packages/dsh-plugin/src/client/production-runtime.ts、packages/dsh-plugin/src/role-tool.ts、packages/dsh-plugin/src/workspace-route.ts、packages/dsh-plugin/src/video-project.ts、packages/dsh-plugin/tests/game-preview-state.test.ts、packages/dsh-plugin/tests/production-runtime.test.ts 及固定范围 inventory；组件：packages/dsh-plugin。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：覆盖固定的 packages/dsh-plugin 子包及代表性的创作、角色、文件和预览主线。未执行插件、外部生成、浏览器验收或各技能的完整生产流程。
- 下一步：[Q04](#research-q04) 以相同素材和验收口径比较首次可用结果和返工。[Q03](#research-q03) 另做冲突与预检复核。

**分析版本**

- **仓库**：[zenstory-ai/oh-story-dsh](https://github.com/zenstory-ai/oh-story-dsh)
- **版本号**：0.1.32（[固定提交 b920a75](https://github.com/zenstory-ai/oh-story-dsh/tree/b920a75afe434ac2e104d4da3fdfd315650e333b)）
- **版本日期**：2026-12-08（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 对照同素材和验收标准，观察同一会话的工件版本、预览和问题定位能否减少返工且保持验收正确率。

[Q04](#research-q04) 以相同素材和验收口径比较首次可用结果和返工。[Q03](#research-q03) 另做冲突与预检复核。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .ts | source | 36 | 8821 | 7511 | 695 | — |
| .md | source | 1 | 85 | — | — | 1872 |
| .tsx | source | 16 | 6994 | 6459 | 210 | — |
| .ts | test | 27 | 6360 | 5744 | 183 | — |
| .tsx | test | 14 | 2602 | 2397 | 45 | — |

</details>

**活跃度**

[![Issue 未关闭 5](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=5&color=737b86&logo=github)](https://github.com/zenstory-ai/oh-story-dsh/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 23](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=23&color=737b86&logo=github)](https://github.com/zenstory-ai/oh-story-dsh/issues?q=is%3Aissue+created%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z) [![近30天关闭 21](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=21&color=737b86&logo=github)](https://github.com/zenstory-ai/oh-story-dsh/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：独立创作者处理原始故事素材时，Oh Story 如何把会话、创作阶段和可复核产物结合起来？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 已有原始故事素材的创作者通过工作台可以少做哪些交接？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

独立创作者可用同个 DSH Web 会话将素材、对话、编辑及预览放在一处。原流程通常是聊天生成计划或文本，再切到文件编辑器、游戏运行页或视频播放器核对。小说和短剧首先要检查原始文本、设定或分镜与文件产物之间关系，互动游戏应至少在试玩视图中完成约定的一条交互，视频解说需要连同原片与旁白比对。文本很短且不用媒体预览时，原生会话配普通文件已可完成。

固定子包 @oh-story/dsh 0.1.32 实际注册小说、短剧、互动游戏与视频解说四组领域 Skill provider，并接入 DSH Web 的设置、初次引导与会话级覆盖层。生产提示、聊天聚焦、取消及取消排队分别使用原生 conversation 服务。插件加入的是文件和画布等对应业务视图，以及把制作上下文传入一条已拥有权限的会话；实际模型、队列、权限与会话属于宿主。包清单的发布文件从子包构建，根工作区只参与构建和资源整理。四个工作台的真实挂载有源码，作者列举的具体外部模型、分发产物和各工作流完整质量未逐一实测。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-plugin/package.json:24-73](https://github.com/zenstory-ai/oh-story-dsh/blob/b920a75afe434ac2e104d4da3fdfd315650e333b/packages/dsh-plugin/package.json#L24-L73)

发布子包、Host/Web 入口和产物。

<details>
<summary>查看原文（50行）</summary>

```text
  "repository": {
    "type": "git",
    "url": "git+https://github.com/zenstory-ai/oh-story-dsh.git",
    "directory": "packages/dsh-plugin"
  },
  "publishConfig": {
    "access": "public",
    "provenance": true
  },
  "engines": {
    "node": ">=24.0.0",
    "dsh": ">=0.2.2-rc.5 <0.2.3-0 || >=0.2.3-alpha.3 <0.2.4-0"
  },
  "type": "module",
  "main": "./lib/index.js",
  "types": "./lib/types/index.d.ts",
  "exports": {
    ".": {
      "types": "./lib/types/index.d.ts",
      "default": "./lib/index.js"
    },
    "./client": {
      "types": "./lib/types/client/index.d.ts",
      "default": "./lib/client.js"
    },
    "./package.json": "./package.json"
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-client-store",
        "@deepseek-ai/dsh-client-ui-conversation",
        "@deepseek-ai/dsh-client-ui-layout",
        "@deepseek-ai/dsh-client-ui-tool"
      ],
      "platform": "web"
    }
  },
  "files": [
    "cordis.patch.yml",
    "lib/**/*",
    "LICENSE",
    "README.md"
  ],
  "scripts": {
    "build": "tsx ../../scripts/build-dsh-plugin.ts && tsc -p tsconfig.build.json",
    "prepack": "pnpm build",
```

</details>

**依据 2 · 源码核查**：[packages/dsh-plugin/cordis.patch.yml:1-3](https://github.com/zenstory-ai/oh-story-dsh/blob/b920a75afe434ac2e104d4da3fdfd315650e333b/packages/dsh-plugin/cordis.patch.yml#L1-L3)

挂载真实子包。

```text
- insert:
    - id: oh-story
      name: '@oh-story/dsh'
```

**依据 3 · 源码核查**：[packages/dsh-plugin/src/index.ts:82-112](https://github.com/zenstory-ai/oh-story-dsh/blob/b920a75afe434ac2e104d4da3fdfd315650e333b/packages/dsh-plugin/src/index.ts#L82-L112)

四组 Skills、工具、路由和预热。

<details>
<summary>查看原文（31行）</summary>

```text
export async function apply(context: Context, config: Config = {}): Promise<void> {
  const trustedHosts = config.trustedHosts ?? [];
  for (const entry of trustedHosts) assertTrustedWorkspaceAuthority(entry);
  void context.inject(["settings"], (child) => {
    const settings = child.get("settings") as SettingsPolicyService | undefined;
    if (settings !== undefined) child.effect(() => settings.configure({ auto: false }, context.fiber));
  });
  context.skills.registerProvider(() => createOhStorySkillProvider());
  context.skills.registerProvider(() => createDramaSkillProvider());
  context.skills.registerProvider(() => createNovelToGameSkillProvider());
  context.skills.registerProvider(() => createVideoRecapSkillProvider());
  registerOhStoryHooks(context);
  registerOhStoryProductionTool(context);
  registerWorkspaceRoute(context, {
    maxBytes: config.editorMaxBytes ?? 2_097_152,
    trustedHosts,
    welcomeGuide: () => readWelcomeGuideConfig(config.welcomeGuide)
  });
  // Pre-warm the bundled Drama adapter config asynchronously so plugin activation
  // never blocks on Python subprocess probes; cancellation stops writes on dispose.
  context.effect(() => {
    let disposed = false;
    void hostPython(DRAMA_PYTHON)
      .then((probe) => {
        if (disposed || context.fiber.uid === null) return;
        return ensureDramaAdapterConfig(defaultDramaSkillRoot(), { python: probe.command });
      })
      .catch(() => undefined);
    return () => { disposed = true; };
  }, "oh-story: drama adapter prewarm");
  await registerOhStoryRoleTool(context);
```

</details>

**依据 4 · 源码核查**：[packages/dsh-plugin/src/client/index.tsx:2879-2898](https://github.com/zenstory-ai/oh-story-dsh/blob/b920a75afe434ac2e104d4da3fdfd315650e333b/packages/dsh-plugin/src/client/index.tsx#L2879-L2898)

按宿主槽位和会话挂载业务界面。

<details>
<summary>查看原文（20行）</summary>

```text
  context.slots.inject("plugins.bundle.config", () => context.slots.register({
    name: "plugins.bundle.config",
    key: "@oh-story/dsh"
  }, ({ view }) => <><OnceWorkbenchStylesheet /><OhStoryPluginConfig view={view} controller={controller} /></>));
  context.slots.inject("conversation.hero.frame", () => context.slots.register({
    name: "conversation.hero.frame",
    id: "oh-story-welcome"
  }, HeroWelcomeFrame));
  context.slots.inject("shell.overlay", () => {
    const disposeSeat = context.slots.register({
      name: "shell.overlay",
      id: "oh-story-workspace",
      order: -100,
      children: { "oh-story.workspace": { kind: "single", scope: "session" } }
    }, WorkbenchSeat);
    const disposeWorkbench = context.slots.register({
      name: "oh-story.workspace",
      store: createWorkbenchStore,
      inject: (sessionId) => {
        const binding = (context.sessions as unknown as ISessions).binding(sessionId);
```

</details>

**依据 5 · 源码核查**：[packages/dsh-plugin/src/client/index.tsx:2897-2917](https://github.com/zenstory-ai/oh-story-dsh/blob/b920a75afe434ac2e104d4da3fdfd315650e333b/packages/dsh-plugin/src/client/index.tsx#L2897-L2917)

实际使用宿主对话发送、取消和队列。

<details>
<summary>查看原文（21行）</summary>

```text
      inject: (sessionId) => {
        const binding = (context.sessions as unknown as ISessions).binding(sessionId);
        const conversation = binding?.ctx.get("conversation");
        if (binding === undefined || conversation === undefined) {
          return {
            sendProductionPrompt: () => Promise.reject(new Error("DSH 会话当前不可用。")),
            focusProductionChat: () => false,
            cancelProduction: () => Promise.reject(new Error("DSH 会话当前不可用。")),
            removeQueuedProduction: () => Promise.reject(new Error("DSH 会话当前不可用。"))
          };
        }
        return {
          sendProductionPrompt: (prompt: string) => conversation.send(prompt),
          focusProductionChat: (prompt?: string) => {
            return focusChatContext(conversation.input, binding, prompt);
          },
          cancelProduction: () => conversation.cancel(),
          removeQueuedProduction: (itemId: string) => conversation.updateQueue(itemId as Parameters<IConversation["updateQueue"]>[0], { kind: "remove" })
        };
      }
    }, CreativeSplitBridge);
```

</details>

**依据 6 · 作者声明**：[packages/dsh-plugin/README.md:34-60](https://github.com/zenstory-ai/oh-story-dsh/blob/b920a75afe434ac2e104d4da3fdfd315650e333b/packages/dsh-plugin/README.md#L34-L60)

作者说明四种工作流与项目视图。

<details>
<summary>查看原文（27行）</summary>

```text
## 四个创作工作台

四个工作台都跑在官方 DSH Web 会话里，右侧对话、模型切换、Token 统计与权限审批均为原生 DSH 界面。只用其中一部分时，可在页卡旁的「工作台设置」隐藏其余页卡，随时点「显示全部」恢复；设置按当前工作区保存，隐藏页卡不会删文件或停用技能。

### 小说工作台

![小说工作台](https://raw.githubusercontent.com/zenstory-ai/oh-story-dsh/main/docs/images/story-workbench-demo.gif)

文件树、Markdown 编辑器与右侧对话同屏联动：Agent 写设定、大纲或正文时编辑器实时跟进，点对话里的文件路径就能打开对应文稿，你正在手动改写的未保存草稿也不会被 Agent 覆盖。覆盖选题、扫榜、拆文、长短篇连载、审稿、去 AI 味、番茄建书资料与封面提示词。

### 短剧工作台

![短剧工作台](https://raw.githubusercontent.com/zenstory-ai/oh-story-dsh/main/docs/images/drama-canvas-workbench.png)

每集按需维护最多五份文档：`剧本.md`、`视觉设定.md`、`分镜.md`、`图片提示词.md`、`视频提示词.md`。无限画布把剧本场次、角色与场景参考板、分镜关键帧和视频片段串在同一视图里，可自由缩放、切换采用版本，或点选镜头送进右侧对话接着改。「制作详情」会标出重复 ID 与跨文件断链的具体行号；生图、生视频、配音与配乐一律先在对话里预览参数并经你确认才调付费接口，成片由 `/short-drama-edit` 按 `剪辑单.md` 渲染到 `剧集/<EP>/制作成果/成片/`。

### 互动游戏工作台

![游戏工作台](https://raw.githubusercontent.com/zenstory-ai/oh-story-dsh/main/docs/images/game-creative-workbench.png)

围绕 `game-adaptations/<project>/` 提供「试玩 / 创作画布 / 文稿」三种视图。左侧独立沙箱直接运行 `build/app/index.html` 可玩版本，画布对照展示原著依据、核心玩法、人物世界与当前构建；切视图或收起对话不会打断试玩进度，新构建生成后也由你决定何时载入。

### 视频解说工作台

![视频工作台](https://raw.githubusercontent.com/zenstory-ai/oh-story-dsh/main/docs/images/video-narrative-workbench.png)

围绕 `video-recaps/<project>/` 提供「预览 / 创作画布 / 文稿」三种视图。边看成片边核对分段旁白与原声留白，有剪辑映射时可一键跳回原片对应区间；解说词可逐段改写保存，保留原有时间轴且不会擅自重做已有配音。
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 模型指令、短剧制作和互动游戏的实际结果如何区分？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

短剧工作台允许 Agent 指定要聚焦的制作对象、显式镜头顺序和任务关联。oh_story_production 验证意图及回报描述，不会自行生成媒体、改创作者文稿或签发付费授权。工作台投递提示给当前会话，任务记录综合队列、会话运行及文件匹配判断。文件达到预期时可置成功，但这只是有对应输出。轮次结束又找不到结果会保留分发状态不明，需先查供应商及实际产物，再决定是否重试。作者要求生成前确认参数；此工具的接口与投递分支不能证明所有付费调用都有不可绕过的统一授权门。

角色工具先根据当前代理和父范围实际提供的工具过滤，缺必要的 read 或子代理服务时失败。角色可以作为原生子会话，模型和最终质量仍由宿主及实际任务决定。互动游戏的试玩样例来自当前项目 build/app 中的工件，服务端用版本标记辨别变化；页面可以维持已选择的预览并提示用户载入新版本，有沙箱 iframe、探测和运行错误提示。试验应真正做一次交互并检查重载行为。iframe 到达事件、可用工件与游戏正确性各有不同验收依据。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-plugin/src/production-tool.ts:20-55](https://github.com/zenstory-ai/oh-story-dsh/blob/b920a75afe434ac2e104d4da3fdfd315650e333b/packages/dsh-plugin/src/production-tool.ts#L20-L55)

语义工具实际只处理生产投影意图。

<details>
<summary>查看原文（36行）</summary>

```text
export function createOhStoryProductionTool(): ToolDefinition {
  return independentTool(defineTool({
    name: OH_STORY_PRODUCTION_TOOL_NAME,
    description: "Operate the native oh-story short-drama production projection in the current DSH Session. It can open or focus semantic production targets, set an explicit shot order, or track a job the Agent is actually executing. It never controls cosmetic canvas layout, generates media, changes creator documents, or counts as creator confirmation for paid production.",
    parameters: {
      action: { type: "string", required: true, enum: PRODUCTION_INTENT_ACTIONS, description: "The exact production UI/task projection operation." },
      episode: { type: "string", required: true, description: "Creator-first episode directory, for example 剧集/EP001." },
      section: { type: "string", enum: PRODUCTION_INTENT_SECTIONS },
      targetId: { type: "string" },
      shotIds: { type: "array", items: { type: "string" } },
      jobId: { type: "string", description: "Stable ID that must also appear in produced output filenames." },
      jobKind: { type: "string", enum: PRODUCTION_INTENT_JOB_KINDS },
      expectedOutputs: { type: "integer", description: "Number of media files this job will produce. Repeat the count the creator approved when re-registering a batch; omit it to keep the count the workbench already recorded." },
      prompt: { type: "string", description: "Exact prompt/specification for a tracked job; not a production authorization." }
    },
    output: {
      schema: {
        type: "object",
        additionalProperties: false,
        properties: {
          action: { type: "string", required: true, enum: PRODUCTION_INTENT_ACTIONS },
          episode: { type: "string", required: true },
          message: { type: "string", required: true }
        }
      },
      render: (_args, value) => [{ type: "text", text: value.message }]
    },
    isConcurrencySafe: () => true,
    execute(args) {
      const intent = validateProductionIntent(args);
      return Promise.resolve({ action: intent.action, episode: intent.episode, message: intentMessage(intent) });
    }
  }));
}

export function registerOhStoryProductionTool(context: Context): void {
```

</details>

**依据 2 · 源码核查**：[packages/dsh-plugin/src/client/production-runtime.ts:275-312](https://github.com/zenstory-ai/oh-story-dsh/blob/b920a75afe434ac2e104d4da3fdfd315650e333b/packages/dsh-plugin/src/client/production-runtime.ts#L275-L312)

任务关联文件和派发未知的分支。

<details>
<summary>查看原文（38行）</summary>

```text
  const reconciled = settleCompositions(jobs).map((job): ProductionJob => {
    const queued = queuedItemForJob(job.id, queue) !== undefined;
    // A terminal job is never revived by a result that arrived later. This matters most for
    // `outputPath`: a shared deliverable name carries no job identity, so without this guard
    // the next cut would complete a job the creator canceled, and bury the error a failed one
    // reported. A job-id correlated failure keeps its old behaviour — that output really is its own.
    if (job.status === "canceled" || job.status === "succeeded") return job;
    if (job.status === "failed" && job.outputPath !== undefined) return job;
    const outputs = outputsForJob(job, versions);

    if (outputs.length >= job.expectedOutputs) {
      return {
        ...job,
        status: "succeeded",
        progress: 100,
        completedOutputs: outputs.length,
        output: outputs[0],
        error: undefined
      };
    }
    if (job.status === "awaiting_confirmation" && outputs.length === 0) return job;
    if (job.status === "running" && queued) return { ...job, status: "pending", progress: 0 };
    if (job.status === "pending" && sessionRunning && !queued && job === latestPending) {
      return { ...job, status: "running", progress: Math.max(10, job.progress), error: undefined };
    }
    if (!sessionRunning && !queued && (job.status === "running" || job.status === "dispatched_unknown")) {
      return {
        ...job,
        status: "dispatched_unknown",
        progress: Math.round(outputs.length / job.expectedOutputs * 100),
        completedOutputs: outputs.length,
        // Assembly is local ffmpeg, so nothing was billed: a missing cut usually means edit_tool
        // check blocked the render, and those findings — not a billing warning — are what to show.
        error: outputs.length > 0
          ? `DSH Turn 已结束，已发现 ${String(outputs.length)}/${String(job.expectedOutputs)} 项成果；请刷新核对剩余输出。`
          : job.kind === "composition"
            ? "成片未生成：请在 Chat 查看 edit_tool check 的阻断项（未采用镜头理由、画幅/帧率不一致等），修正后再合成。"
            : "DSH Turn 已结束，尚未发现关联成果。任务可能已派发，请先刷新成果，避免重复计费。"
```

</details>

**依据 3 · 源码核查**：[packages/dsh-plugin/src/role-tool.ts:193-219](https://github.com/zenstory-ai/oh-story-dsh/blob/b920a75afe434ac2e104d4da3fdfd315650e333b/packages/dsh-plugin/src/role-tool.ts#L193-L219)

受宿主工具范围与子代理运行环境约束。

<details>
<summary>查看原文（27行）</summary>

```text
      if (exec.agent === undefined) throw new Error("oh_story_role requires a calling DSH Agent.");
      const persona = personas.get(args.role);
      if (persona === undefined) throw new Error(`Oh Story Role ${args.role} is not bundled.`);
      const allowed = restrictableRoleTools(exec.agent.ctx.tools, exec.agent, roleToolFilter(args.role).allow);
      assertRoleCanReadProject(args.role, allowed);
      const runtime = subagents ?? exec.agent.ctx.get("subagents");
      if (runtime === undefined) throw new Error("oh_story_role requires the DSH subagent runtime.");
      const run = await startRole(runtime, args.role, {
        // DSH persists this label in the child's subagent/descriptor; the
        // native hooks read the Role back from it before the child's first tool call.
        label: ohStoryRoleLabel(args.role),
        prompt: [{ type: "text", text: args.prompt }],
        parent: exec.agent,
        persona,
        toolFilter: { allow: allowed },
        maxDepth: 1,
        signal: exec.signal
      });
      if (run.localAgent !== undefined) markOhStoryRoleSession(run.localAgent.session, args.role);
      try {
        const result = await run.result;
        if (result.stopReason !== "completed") {
          throw new Error(`Oh Story Role ${args.role} ended with ${result.stopReason}${result.diagnostic === undefined ? "" : `: ${result.diagnostic}`}`);
        }
        return {
          role: args.role,
          runId: run.id,
```

</details>

**依据 4 · 源码核查**：[packages/dsh-plugin/src/workspace-route.ts:989-1013](https://github.com/zenstory-ai/oh-story-dsh/blob/b920a75afe434ac2e104d4da3fdfd315650e333b/packages/dsh-plugin/src/workspace-route.ts#L989-L1013)

用项目构建文件形成可试玩版本信号。

<details>
<summary>查看原文（25行）</summary>

```text
async function previewDigest(realm: WorkspaceRealm, projectRoot: string, signal?: AbortSignal): Promise<{ readonly ready: boolean; readonly version: string }> {
  const appPath = `${projectRoot}/build/app`;
  const app = await realm.fs.resolve(appPath, signal === undefined ? { cwd: realm.cwd } : { cwd: realm.cwd, signal });
  if (!realm.fs.contains(realm.root, app) || (await realm.fs.stat(app, signal))?.type !== "directory") return { ready: false, version: "missing" };
  const entries: string[] = [];
  const visited = new Set<string>();
  let ready = false;
  const visit = async (directory: FsTarget, path: string, depth: number): Promise<void> => {
    if (depth > MAX_WALK_DEPTH || visited.has(directory.targetKey)) return;
    visited.add(directory.targetKey);
    for (const entry of await realm.fs.listDir(directory, signal)) {
      if (entry.name.startsWith(".") || SKIPPED_SCAN_DIRECTORIES.has(entry.name) || !realm.fs.contains(app, entry.target)) continue;
      const childPath = path === "" ? entry.name : `${path}/${entry.name}`;
      if (entry.type === "directory") await visit(entry.target, childPath, depth + 1);
      else if (entry.type === "file") {
        const info = entry.version === undefined ? await realm.fs.stat(entry.target, signal) : undefined;
        const version = entry.version ?? info?.version;
        if (version !== undefined) entries.push(`${childPath}\0${version}`);
        if (childPath === "index.html") ready = true;
      }
      if (entries.length >= 5_000) return;
    }
  };
  await visit(app, "", 0);
  return { ready, version: createHash("sha256").update(entries.sort().join("\n")).digest("hex").slice(0, 16) };
```

</details>

**依据 5 · 源码核查**：[packages/dsh-plugin/src/client/index.tsx:783-832](https://github.com/zenstory-ai/oh-story-dsh/blob/b920a75afe434ac2e104d4da3fdfd315650e333b/packages/dsh-plugin/src/client/index.tsx#L783-L832)

新版本等待用户接受。

<details>
<summary>查看原文（50行）</summary>

```text
  const pending = project.previewReady && project.previewVersion !== loadedVersion;
  const latestRuntimeError = runtimeErrors.at(-1) ?? null;
  /** Accept the newer build the creator just chose. */
  const reload = (): void => {
    setLoaded(false);
    setLoadError(false);
    setRuntimeErrors([]);
    setErrorsExpanded(false);
    setLoadedVersion(project.previewVersion);
    setAcceptedPreviewUrl(project.previewUrl);
    setRevision((value) => value + 1);
  };
  /** Re-run the build the creator already accepted; never silently adopt a newer one. */
  const refresh = (): void => {
    setLoaded(false);
    setLoadError(false);
    setRuntimeErrors([]);
    setErrorsExpanded(false);
    if (project.previewUrl !== undefined && !pending) setAcceptedPreviewUrl(project.previewUrl);
    setRevision((value) => value + 1);
  };
  const status = gamePreviewStatus({
    frameLoaded: loaded,
    frameError: loadError,
    // A result for an earlier URL describes a build the frame no longer shows.
    probe: probe?.href === preview.probeHref ? probe.result : "pending",
    building,
    pending,
    isolated: preview.isolated,
    runtimeError: latestRuntimeError
  });
  const runtimeState = status.label;
  const fullscreen = (): void => {
    const shell = shellRef.current;
    if (shell === null) return;
    const doc = shell.ownerDocument;
    if (doc.fullscreenElement === shell) {
      void doc.exitFullscreen().catch(() => { setFullscreenNotice("暂时无法退出全屏，请按 Esc 键退出。"); });
      return;
    }
    setFullscreenNotice(undefined);
    restoreFullscreenFocus.current = true;
    void shell.requestFullscreen().catch(() => {
      restoreFullscreenFocus.current = false;
      setFullscreenNotice("当前环境暂不支持全屏试玩。");
    });
  };
  return <div ref={shellRef} className="oh-game-preview-shell" data-state={status.tone} data-device={device} data-update={pending && !building ? "pending" : undefined} data-runtime-error={latestRuntimeError !== null || undefined}>
    {fullscreenNotice !== undefined && <div className="oh-story-production-notice" role="status"><span>{fullscreenNotice}</span><button type="button" aria-label="关闭提示" onClick={() => { setFullscreenNotice(undefined); }}>×</button></div>}
    {pending && !building && <div className="oh-game-new-version" role="status"><div><strong>新的试玩版本已准备好</strong><span>可以先玩完这里，再选择载入更新。</span></div><button type="button" onClick={reload}>载入新版本</button></div>}
```

</details>

**依据 6 · 源码核查**：[packages/dsh-plugin/src/client/index.tsx:863-880](https://github.com/zenstory-ai/oh-story-dsh/blob/b920a75afe434ac2e104d4da3fdfd315650e333b/packages/dsh-plugin/src/client/index.tsx#L863-L880)

探测、iframe 沙箱及加载状态。

<details>
<summary>查看原文（18行）</summary>

```text
    <PreviewProbe href={preview.probeHref} onResult={(href, result) => { setProbe({ href, result }); }} />
    <div className="oh-game-iframe-stage">
      <iframe
        ref={iframeRef}
        key={`${project.id}:${loadedVersion}:${String(revision)}`}
        src={preview.href}
        title={`《${project.title}》可试玩预览`}
        sandbox={preview.isolated
          ? "allow-scripts allow-same-origin allow-forms allow-modals allow-downloads"
          : "allow-scripts allow-forms allow-modals allow-downloads"}
        allow="autoplay; fullscreen; gamepad"
        allowFullScreen
        referrerPolicy="no-referrer"
        onLoad={() => { setLoaded(true); }}
        onError={() => { setLoaded(false); setLoadError(true); }}
        onFocus={() => { setFocused(true); }}
        onBlur={() => { setFocused(false); }}
      />
```

</details>

**依据 7 · 作者声明**：[packages/dsh-plugin/README.md:44-54](https://github.com/zenstory-ai/oh-story-dsh/blob/b920a75afe434ac2e104d4da3fdfd315650e333b/packages/dsh-plugin/README.md#L44-L54)

作者说明确认要求及试听/试玩用途。

<details>
<summary>查看原文（11行）</summary>

```text
### 短剧工作台

![短剧工作台](https://raw.githubusercontent.com/zenstory-ai/oh-story-dsh/main/docs/images/drama-canvas-workbench.png)

每集按需维护最多五份文档：`剧本.md`、`视觉设定.md`、`分镜.md`、`图片提示词.md`、`视频提示词.md`。无限画布把剧本场次、角色与场景参考板、分镜关键帧和视频片段串在同一视图里，可自由缩放、切换采用版本，或点选镜头送进右侧对话接着改。「制作详情」会标出重复 ID 与跨文件断链的具体行号；生图、生视频、配音与配乐一律先在对话里预览参数并经你确认才调付费接口，成片由 `/short-drama-edit` 按 `剪辑单.md` 渲染到 `剧集/<EP>/制作成果/成片/`。

### 互动游戏工作台

![游戏工作台](https://raw.githubusercontent.com/zenstory-ai/oh-story-dsh/main/docs/images/game-creative-workbench.png)

围绕 `game-adaptations/<project>/` 提供「试玩 / 创作画布 / 文稿」三种视图。左侧独立沙箱直接运行 `build/app/index.html` 可玩版本，画布对照展示原著依据、核心玩法、人物世界与当前构建；切视图或收起对话不会打断试玩进度，新构建生成后也由你决定何时载入。
```

</details>

#### 缺口

- 未执行同版本工件、生产队列或付费流程。
  **影响**：无法确认显示成功后的媒体质量、账号费用或重试结果。
  **进一步探讨**：用合成项目验证会话派发、取消、工件关联和实际输入，不以标签代替结果。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 手改稿件与 Agent 并行，以及媒体设备缺失时，哪些条件决定产物能否交付？

**研究主题**：依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

Host 从实际会话解析工作目录与文件服务，并拒绝子代理会话使用创作编辑器。工作台的目标文件先经过创作路径分类、根包含判断和可用时的符号链接检查。编辑走宿主文件系统、会话沙箱策略和 replaceIfVersion；旧版本提交走冲突处理，Web 可留人工未保存版本，再由用户选择磁盘——这限制了盲覆盖。保护边界还依赖宿主文件服务对版本、路径和策略的语义。短期签名的游戏预览与继承宿主连接的 JSON 及媒体路由分开，不能把本轮源码等同于实际部署的隔离测试。

短剧和视频的额外依赖应按阶段算。Host 的短剧 Python 探测在初始化之后异步跑，失败不应被当作所有媒体能力已装。视频预检会看 Python、ffmpeg、ffprobe 及滤镜状态，可选转写、配音或生成服务仍需帐号、配置和真实请求测试。作者安装说明对 Node 建议 24.9+，根清单引擎门槛写 24.0+；采用时优先遵循作者运行组合并验证，而不是把两个版本视为等价。连接服务缺失时文件路由无法按该路径注册，先用原目录与普通编辑器验收。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-plugin/src/workspace-route.ts:750-769](https://github.com/zenstory-ai/oh-story-dsh/blob/b920a75afe434ac2e104d4da3fdfd315650e333b/packages/dsh-plugin/src/workspace-route.ts#L750-L769)

实际根会话、工作目录文件服务和沙箱策略。

<details>
<summary>查看原文（20行）</summary>

```text
async function workspaceRealmForSession(context: Context, rawId: string, signal?: AbortSignal): Promise<WorkspaceRealm> {
  if (rawId === "") throw new WorkspaceHttpError(400, "缺少 DSH sessionId。");
  const lookup = context.typert.lookups.get("agent");
  if (lookup === undefined) throw new WorkspaceHttpError(503, "DSH Agent lookup 当前不可用。");
  let agent: Agent | undefined;
  try {
    agent = await lookup.resolve(SessionId(rawId)) as Agent | undefined;
  } catch {
    throw new WorkspaceHttpError(404, "DSH 会话不可用。");
  }
  if (agent === undefined) throw new WorkspaceHttpError(404, "DSH 会话不可用。");
  if (agent.session.header.parentSession !== undefined || agent.session.header.origin === "subagent") {
    throw new WorkspaceHttpError(403, "子 Agent 会话不开放创作编辑器。");
  }
  const cwd = agent.session.header.cwd;
  if (cwd === undefined) throw new WorkspaceHttpError(409, "当前 DSH 会话没有工作目录。");
  const fs = agent.ctx.get("fs");
  const sandboxPolicy = agent.ctx.get("sandboxPolicy");
  if (fs === undefined || sandboxPolicy === undefined) throw new WorkspaceHttpError(503, "DSH 文件系统当前不可用。");
  return { sessionId: rawId, agent, fs, sandboxPolicy, cwd, root: await fs.resolve(cwd, signal === undefined ? undefined : { signal }) };
```

</details>

**依据 2 · 源码核查**：[packages/dsh-plugin/src/workspace-route.ts:779-805](https://github.com/zenstory-ai/oh-story-dsh/blob/b920a75afe434ac2e104d4da3fdfd315650e333b/packages/dsh-plugin/src/workspace-route.ts#L779-L805)

创作路径与目录限制。

<details>
<summary>查看原文（27行）</summary>

```text
async function assertNoSymlinkSegments(realm: WorkspaceRealm, relativePath: string, signal?: AbortSignal): Promise<void> {
  if (typeof realm.fs.lstat !== "function") return;
  const parts = relativePath.split("/");
  const prefixes: string[] = [];
  for (let index = 0; index < parts.length; index += 1) {
    prefixes.push(parts.slice(0, index + 1).join("/"));
  }
  const results = await Promise.all(prefixes.map((prefix) => realm.fs.lstat(prefix, { cwd: realm.cwd }, signal)));
  if (results.some((info) => info?.type === "symlink")) {
    throw new WorkspaceHttpError(403, "工作台不允许访问符号链接路径。");
  }
}

async function creativeTarget(realm: WorkspaceRealm, path: string, kind: "text" | "media" = "text", signal?: AbortSignal): Promise<FsTarget> {
  assertCreativePath(path, kind);
  await assertNoSymlinkSegments(realm, path, signal);
  const creativeRootPath = creativeRootDirectory(path);
  if (creativeRootPath === undefined) throw new WorkspaceHttpError(403, "文件路径不在创作工作台中。");
  const resolveOpts = signal === undefined ? { cwd: realm.cwd } : { cwd: realm.cwd, signal };
  const [creativeRoot, target] = await Promise.all([
    creativeRootPath === "" ? Promise.resolve(realm.root) : realm.fs.resolve(creativeRootPath, resolveOpts),
    realm.fs.resolve(path, resolveOpts)
  ]);
  if (!realm.fs.contains(realm.root, creativeRoot) || !realm.fs.contains(creativeRoot, target)) {
    throw new WorkspaceHttpError(403, "文件路径离开了创作工作台目录。");
  }
  return target;
```

</details>

**依据 3 · 源码核查**：[packages/dsh-plugin/src/workspace-route.ts:1471-1486](https://github.com/zenstory-ai/oh-story-dsh/blob/b920a75afe434ac2e104d4da3fdfd315650e333b/packages/dsh-plugin/src/workspace-route.ts#L1471-L1486)

按基础版本与当前宿主策略写入。

<details>
<summary>查看原文（16行）</summary>

```text
    if (routeName === "file" && (request.method === "PUT" || request.method === "POST")) {
      const realm = await workspaceRealm(context, url, signal);
      const path = url.searchParams.get("path");
      if (path === null) throw new WorkspaceHttpError(400, "缺少文件路径。");
      const input = await fetchJsonBody(request, options.maxBytes * 6 + 1_024);
      if (typeof input.content !== "string") throw new WorkspaceHttpError(400, "content 必须是字符串。");
      if (typeof input.baseVersion !== "string" || input.baseVersion === "") throw new WorkspaceHttpError(400, "baseVersion 必须是有效版本。");
      if (Buffer.byteLength(input.content) > options.maxBytes) throw new WorkspaceHttpError(413, "文件超过工作台大小限制。");
      const outcome = await realm.fs.writeText(
        await creativeTarget(realm, path, "text", signal),
        input.content,
        { kind: "replaceIfVersion", version: input.baseVersion as FsVersion },
        signal,
        realm.sandboxPolicy.resolve({ session: realm.agent.session })
      );
      return jsonResponse(200, { path, content: outcome.after, bytes: Buffer.byteLength(outcome.after), version: outcome.version });
```

</details>

**依据 4 · 源码核查**：[packages/dsh-plugin/src/client/index.tsx:2324-2339](https://github.com/zenstory-ai/oh-story-dsh/blob/b920a75afe434ac2e104d4da3fdfd315650e333b/packages/dsh-plugin/src/client/index.tsx#L2324-L2339)

保存与冲突确认入口。

<details>
<summary>查看原文（16行）</summary>

```text
          {(dirty || saving) && selected !== undefined && buffer?.missing !== true && <button className="oh-story-save" data-dirty={dirty || undefined} title="保存（⌘S / Ctrl+S）" type="button" disabled={saving} onClick={() => { void savePath(selected); }}>
            {saving ? "保存中…" : "保存"}
          </button>}
        </div>
      </header>
      {((workbench === "drama" && !dramaFilesOpen) || (workbench === "story" && (compactLayout ? !storyFilesOpen : storySidebarCollapsed))) && error !== undefined && <div className="oh-story-error" role="alert"><span>{error}</span><button type="button" onClick={refreshCreative}>重试</button></div>}
      {((workbench === "drama" && !dramaFilesOpen) || (workbench === "story" && (compactLayout ? !storyFilesOpen : storySidebarCollapsed))) && workspace?.metadataErrors.map((message) => <div className="oh-story-warning" key={message} role="status">{message}</div>)}
      {workspace?.truncated === true && <div className="oh-story-warning oh-story-truncated-banner" role="status">工作区文件数已达上限，部分文件未列出；请清理临时目录或刷新。</div>}
      {activity !== undefined && activityPath !== undefined && activityPath === selected && <div className="oh-story-stream" data-stage={activity.stage} role="status" aria-live="polite">● {activity.stage === "running" ? `Agent 正在更新${fileActivityLabel(activityPath) ?? "文件"}` : `Agent 正在生成${fileActivityLabel(activityPath) ?? "文件"}`}</div>}
      {conflict !== undefined && <div className="oh-story-conflict" role="alert">
        <span>{conflict.message}</span>
        {conflict.theirs !== undefined && conflict.theirsVersion !== undefined && selected !== undefined && <div>
          <ConfirmButton label="载入磁盘版本" confirmLabel="确认覆盖本地草稿" onConfirm={() => { resolveConflict(false); }} />
          <button type="button" onClick={() => { resolveConflict(true); }}>保留本地草稿</button>
        </div>}
      </div>}
```

</details>

**依据 5 · 源码核查**：[packages/dsh-plugin/src/workspace-route.ts:1584-1614](https://github.com/zenstory-ai/oh-story-dsh/blob/b920a75afe434ac2e104d4da3fdfd315650e333b/packages/dsh-plugin/src/workspace-route.ts#L1584-L1614)

宿主连接注册及游戏预览的职责。

<details>
<summary>查看原文（31行）</summary>

```text
/**
 * Mount the Oh Story editor API:
 * - All non-game JSON/media/CSS endpoints register on DSH `connection.fetch.register`
 *   under `/api/oh-story/*` (inheriting DSH's connection auth, remote login, reverse proxies,
 *   Electron IPC, and `client-connection.trustedHosts` natively).
 * - `/oh-story/game-preview/<token>/<path>` stays on `webServer.register` because
 *   opaque-origin sandboxed game iframes cannot send auth cookies and instead carry a
 *   short-lived Host-bound HMAC token.
 */
export function registerWorkspaceRoute(context: Context, options: WorkspaceRouteOptions): void {
  const previewSecret = options.previewTokenSecret ?? createPreviewTokenSecret();
  const fetchRoutes = buildConnectionFetchRoutes(context, options, previewSecret);

  // Pre-warm the static CSS hash so `webserver/index-inject` emits a versioned `<link>` immediately.
  void loadWorkbenchStylesheet().catch(() => undefined);

  const registerFetchRoutesOn = (conn: ConnectionFetchService): (() => Promise<void>) | undefined => {
    const fetchService = conn.fetch;
    if (fetchService === undefined || typeof fetchService.register !== "function") return undefined;
    const disposers = fetchRoutes.map((route) => fetchService.register(route));
    return async () => {
      await Promise.all(disposers.map((dispose) => Promise.resolve(dispose()).catch(() => undefined)));
    };
  };

  if (typeof (context as { inject?: unknown }).inject === "function") {
    void context.inject(["connection"] as never, (connCtx: Context) => {
      const conn = connCtx.get("connection") as ConnectionFetchService | undefined;
      if (conn?.fetch?.register === undefined) return;
      connCtx.effect(() => registerFetchRoutesOn(conn) ?? (() => {}), "oh-story: DSH connection.fetch API");
    });
```

</details>

**依据 6 · 源码核查**：[packages/dsh-plugin/src/index.ts:100-110](https://github.com/zenstory-ai/oh-story-dsh/blob/b920a75afe434ac2e104d4da3fdfd315650e333b/packages/dsh-plugin/src/index.ts#L100-L110)

短剧预热的可恢复流程。

<details>
<summary>查看原文（11行）</summary>

```text
  // Pre-warm the bundled Drama adapter config asynchronously so plugin activation
  // never blocks on Python subprocess probes; cancellation stops writes on dispose.
  context.effect(() => {
    let disposed = false;
    void hostPython(DRAMA_PYTHON)
      .then((probe) => {
        if (disposed || context.fiber.uid === null) return;
        return ensureDramaAdapterConfig(defaultDramaSkillRoot(), { python: probe.command });
      })
      .catch(() => undefined);
    return () => { disposed = true; };
```

</details>

**依据 7 · 源码核查**：[packages/dsh-plugin/src/workspace-route.ts:406-447](https://github.com/zenstory-ai/oh-story-dsh/blob/b920a75afe434ac2e104d4da3fdfd315650e333b/packages/dsh-plugin/src/workspace-route.ts#L406-L447)

视频预检检查项与能力状态。

<details>
<summary>查看原文（42行）</summary>

```text
    ffmpegOutput,
    ffmpegFilters,
    ffprobeOutput,
    hasSay,
    hasEspeakNg,
    hasEspeak,
    hasWhisper,
    hasFasterWhisper,
    hasMlxWhisper,
    hasWhisperCli,
    whisperModelExists
  ] = await Promise.all([
    hostPython(VIDEO_PYTHON, probeCommand, platform),
    probeCommand("ffmpeg", ["-version"]),
    probeCommand("ffmpeg", ["-hide_banner", "-filters"]),
    probeCommand("ffprobe", ["-version"]),
    platform === "darwin" ? has("say") : Promise.resolve(false),
    has("espeak-ng"),
    has("espeak"),
    has("whisper"),
    has("faster-whisper"),
    has("mlx_whisper"),
    has("whisper-cli"),
    whisperModelPath !== "" ? checkFile(whisperModelPath) : Promise.resolve(false)
  ]);

  const localTtsEngine: "say" | "espeak-ng" | "espeak" | undefined = hasSay ? "say"
    : hasEspeakNg ? "espeak-ng"
      : hasEspeak ? "espeak"
        : undefined;
  const whisperCliReady = hasWhisperCli && whisperModelExists;
  const localWhisperCli: "whisper" | "faster-whisper" | "mlx_whisper" | "whisper-cli" | undefined = hasWhisper ? "whisper"
    : hasFasterWhisper ? "faster-whisper"
      : hasMlxWhisper ? "mlx_whisper"
        : whisperCliReady ? "whisper-cli"
          : undefined;
  const openaiApiKey = configured(env, "OPENAI_API_KEY");
  const openaiAuto = openaiApiKey && configured(env, "TTS_API_URL");

  return {
    python: pythonResult.probe,
    ffmpeg: { ok: ffmpegOutput !== undefined, subtitles: /\bsubtitles\b/u.test(ffmpegFilters ?? "") },
```

</details>

**依据 8 · 作者声明**：[packages/dsh-plugin/README.md:14-32](https://github.com/zenstory-ai/oh-story-dsh/blob/b920a75afe434ac2e104d4da3fdfd315650e333b/packages/dsh-plugin/README.md#L14-L32)

作者给出兼容配置与启动组合。

<details>
<summary>查看原文（19行）</summary>

````text
## 安装与启动

默认配套 DSH `0.2.2-rc.5`，需要 **Node.js 24.9+**（命令已自带临时 `pnpm`，无需提前全局安装）：

```bash
npx -y --package pnpm@11.7.0 --package @deepseek-ai/dsh@0.2.2-rc.5 dsh plugin --profile web add @oh-story/dsh@0.1.32 &&
npx -y @deepseek-ai/dsh@0.2.2-rc.5 web
```

也可直接安装 GitHub Release 预构建包：

```bash
npx -y --package pnpm@11.7.0 --package @deepseek-ai/dsh@0.2.2-rc.5 dsh plugin --profile web add https://github.com/zenstory-ai/oh-story-dsh/releases/download/v0.1.32/oh-story-dsh-0.1.32.tgz &&
npx -y @deepseek-ai/dsh@0.2.2-rc.5 web
```

保持终端开启；浏览器若未自动弹出，复制终端打印的完整 `http://127.0.0.1:3080/?token=...` 链接打开（首次登录靠链接里的 `token` 认证）。进入后在「设置 → 模型」填入 Provider 与 API Key，或在启动前设置环境变量 `DEEPSEEK_API_KEY`；只看本地已有工程可在首次引导点「稍后配置 / Configure later」。

安装和启动请保持同一个 DSH 版本。默认配套 `0.2.2-rc.5`，并支持 `0.2.3-alpha.4`（兼容范围 `>=0.2.2-rc.5 <0.2.3-0 || >=0.2.3-alpha.3 <0.2.4-0`；旧版 DSH `<0.2.2-rc.5` 请固定插件 `0.1.28`）。
````

</details>

**依据 9 · 作者声明**：[packages/dsh-plugin/README.md:62-65](https://github.com/zenstory-ai/oh-story-dsh/blob/b920a75afe434ac2e104d4da3fdfd315650e333b/packages/dsh-plugin/README.md#L62-L65)

作者列出可选媒体依赖。

```text
## 媒体 API 与本地依赖

- **短剧媒体生成（可选）**：需本机安装 Python 3.9+，合成成片另需 `ffmpeg`/`ffprobe`。启动 DSH 前按需导出环境变量即可：图片 `OPENAI_API_KEY` + `OPENAI_IMAGE_MODEL`（或任务 `parameters.model`，`openai-image`）；视频 `ARK_API_KEY` + `SEEDANCE_MODEL`（Seedance）或 `MINIMAX_API_KEY` + `MINIMAX_VIDEO_MODEL`（MiniMax H3）；语音 `MINIMAX_API_KEY`；音乐 `MINIMAX_API_KEY` + `MINIMAX_MUSIC_MODEL`（或任务 `parameters.model`）。内置 `seedance` 与 `minimax-h3` 默认支持角色参考音频 `reference_audio`（仍请确认所选模型本身支持音频输入）；要自定义外部适配器或声明 `reference_roles`，将 `OH_STORY_DRAMA_ADAPTER_CONFIG` 指向自定义配置文件即可。
- **视频解说依赖（按需）**：0.9.0 默认本地优先，只需本机安装 Python 3.10+ 与可在 `PATH` 中调用的 `ffmpeg`/`ffprobe`；如需云端转写或配音再按需设置 `ASR_API_URL`/`ASR_API_KEY`、`FISH_API_KEY`（或 `FISH_AUDIO_API_KEY`）、`OPENAI_API_KEY` 或 `INDEX_TTS_ENDPOINT`。`ffmpeg` 带 `libass` 滤镜时默认烧录硬字幕。
```

#### 缺口

- 未验收固定宿主的并行写入、预览部署、外部模型与费用。
  **影响**：只能核实写入意图和能力探测，实际文件隔离及生成服务仍需单独确认。
  **进一步探讨**：在一份无敏感数据的本地工程对照磁盘冲突并观测媒体预检和真实工件。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 投入和退出成本如何判断，怎样验证这套工作台真能减少返工？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

先试用一个只涉及本地文件与现成浏览器工件的互动短篇，对照原生会话和单独浏览器的流程。在开始前核对两个 DSH 兼容范围之一、Node 版本和独立 profile。持续成本来自对话 token、本机媒体处理、首次生成资产及后续返工；可选服务按供应商计费，没有此固定版本的可重复单项目账单。实际运行服务前应先确认素材、模型配置、预期结果和预算。媒体生产异常先把工作区和队列回读，再判断是否重发。关闭工作台或退回原生会话和普通文件编辑器后，可以继续人工验收这些目录，实物打包与完整卸载未测。

假设是把原始依据、需求、预览版本和缺陷检查保留在同一会话，可减少反复切界面并缩短定位返工。固定相同素材、模型与验收任务，测两组从发现问题到产出一个可重现工件的时间、切换次数与首次验收率，同时把标签和实际结果分别记录。游戏实际点过至少一个完成条件，视频必要时回看每个待复核时间点。视频质量面板从工程质检文件解析失败、警告及待复核提示；物理检查通过尤其不能替代内容审阅。若大屏更快但素材和工件关系仍找不回，或真实首次通过率下降，则回原文件流程。随仓预览和输出归属测试体现目标行为，未执行。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-plugin/package.json:33-36](https://github.com/zenstory-ai/oh-story-dsh/blob/b920a75afe434ac2e104d4da3fdfd315650e333b/packages/dsh-plugin/package.json#L33-L36)

声明兼容范围。

```text
  "engines": {
    "node": ">=24.0.0",
    "dsh": ">=0.2.2-rc.5 <0.2.3-0 || >=0.2.3-alpha.3 <0.2.4-0"
  },
```

**依据 2 · 作者声明**：[packages/dsh-plugin/README.md:67-81](https://github.com/zenstory-ai/oh-story-dsh/blob/b920a75afe434ac2e104d4da3fdfd315650e333b/packages/dsh-plugin/README.md#L67-L81)

作者的独立 profile 与项目打开边界。

<details>
<summary>查看原文（15行）</summary>

````text
## 独立 Profile 按需加载

想让默认 `web` 环境保持原样，可把插件装进独立的 `story` profile：

```bash
npx -y --package pnpm@11.7.0 --package @deepseek-ai/dsh@0.2.2-rc.5 dsh plugin --profile story add @oh-story/dsh@0.1.32
```

将 `~/.dsh/profiles/story/package.json` 中的 `dsh.profile.bundles` 设为 `["@deepseek-ai/dsh-base", "@deepseek-ai/dsh-web-app", "@oh-story/dsh"]`，之后即可用 `npx -y @deepseek-ai/dsh@0.2.2-rc.5 --profile story --port 3081` 单独启动创作工作台。

## 常见问题与升级说明

- **安装报 `pnpm not found on PATH`，或要求认证 / 端口冲突**：执行上方带 `--package pnpm@11.7.0` 的完整安装命令；提示需要认证时打开终端打印的完整 `?token=...` 链接，端口 `3080` 被占用可改用 `web --port 3081`。
- **看不到工作台标签或技能未生效**：打开已有作品目录即可自动展开工作台；从空目录新建作品时，请确认当前会话模式支持加载技能（如默认的 `Standard` 或 `PTC`，`Minimal` 模式不加载插件技能），在对话里发 `/story`、`/short-drama`、`/novel-to-game quick` 或 `/video-recap` 写出首个项目文件即可。已收起的工作台可点会话角落的「创作工作台」恢复；空白会话的入门引导可点右上角「关闭欢迎引导」，或在「插件 → `@oh-story/dsh`」随时开关。若本机 `~/.agents/skills` 装过同名 Skill，启动前设 `DSH_AGENTS_HOME=~/.dsh-agents` 即可使用插件内置版本。
- **旧版工程升级提示**：Drama Skills `0.12.0` 之前的短剧文稿只浏览无需改动，续写或运行 `creator_markdown_check.py` 前需把旧字段名改为现行字段名；video-recap `0.7+` 续跑旧 `work/` 时需去掉 `--edit-mode dub`、`--review-narration` 等已移除参数。完整说明见仓库 [README](https://github.com/zenstory-ai/oh-story-dsh#升级到新版本后要做什么) 与 [CHANGELOG](https://github.com/zenstory-ai/oh-story-dsh/blob/main/CHANGELOG.md)。
````

</details>

**依据 3 · 源码核查**：[packages/dsh-plugin/src/video-project.ts:389-413](https://github.com/zenstory-ai/oh-story-dsh/blob/b920a75afe434ac2e104d4da3fdfd315650e333b/packages/dsh-plugin/src/video-project.ts#L389-L413)

质检文件的解析和人工复核状态。

<details>
<summary>查看原文（25行）</summary>

```text
  }

  const failedCount = checks.filter((item) => item.status === "fail").length;
  const ok = doc.ok === false ? false : failedCount === 0;
  const hasWarn = reviewHints.length > 0 || checks.some((item) => item.status === "warn");
  const status: VideoQualityCheckSummary["status"] = !ok ? "fail" : hasWarn ? "warn" : "pass";
  const summary = status === "fail"
    ? `物理体检未通过（${String(Math.max(1, failedCount))} 项失败）`
    : status === "warn"
      ? `物理体检通过，${String(reviewHints.length > 0 ? reviewHints.length : checks.filter((item) => item.status === "warn").length)} 条待复核`
      : `${String(checks.filter((item) => item.status === "pass").length)} 项体检通过`;

  const rawMedia = text(doc.media);
  const resolvedMedia = rawMedia === undefined ? undefined : options.resolveMedia?.(rawMedia);
  const media = resolvedMedia?.path ?? rawMedia;
  const mediaRole = resolvedMedia?.role;

  return {
    ok,
    status,
    summary,
    checks,
    reviewHints,
    ...(media === undefined ? {} : { media }),
    ...(mediaRole === undefined ? {} : { mediaRole }),
```

</details>

**依据 4 · 源码核查**：[packages/dsh-plugin/tests/game-preview-state.test.ts:17-49](https://github.com/zenstory-ai/oh-story-dsh/blob/b920a75afe434ac2e104d4da3fdfd315650e333b/packages/dsh-plugin/tests/game-preview-state.test.ts#L17-L49)

随仓用例覆盖加载、探测及运行错误。

<details>
<summary>查看原文（33行）</summary>

```text
  it("reports a loaded build as ready", () => {
    expect(gamePreviewStatus(settled)).toEqual({ tone: "ready", label: "预览已载入" });
    expect(gamePreviewStatus({ ...settled, isolated: false }).label).toContain("暂不支持本地存档");
  });

  it("reports a failed probe for the build on screen as an error", () => {
    expect(gamePreviewStatus({ ...settled, probe: "failed" }).tone).toBe("error");
    expect(gamePreviewStatus({ ...settled, frameLoaded: false, frameError: true }).tone).toBe("error");
  });

  it("does not let an iframe load hide a failure the probe saw", () => {
    expect(gamePreviewStatus({ ...settled, frameLoaded: true, probe: "failed" }).tone).toBe("error");
  });

  // Audit 2026-10-19 #15: the red dot sat beside a working game while a newer build waited.
  it("shows a waiting new version, not a failure, once a newer build replaced the one that failed", () => {
    expect(gamePreviewStatus({ ...settled, probe: "failed", pending: true })).toEqual({ tone: "loading", label: "新版本已就绪 · 由你决定何时载入" });
    expect(gamePreviewStatus({ ...settled, pending: true })).toEqual({ tone: "ready", label: "新版本已就绪 · 由你决定何时载入" });
  });

  it("shows the Agent's rewrite in progress instead of a failure caused by it", () => {
    expect(gamePreviewStatus({ ...settled, probe: "failed", building: true }).tone).toBe("building");
  });

  it("waits for the frame before claiming the build is loaded", () => {
    expect(gamePreviewStatus({ ...settled, frameLoaded: false, probe: "pending" })).toEqual({ tone: "loading", label: "正在载入预览…" });
  });

  it("surfaces runtime errors even after iframe load and clears cleanly on retry", () => {
    const failedStatus = gamePreviewStatus({ ...settled, runtimeError: "ReferenceError: player is not defined" });
    expect(failedStatus.tone).toBe("error");
    expect(failedStatus.label).toContain("运行报错");
    expect(gamePreviewStatus({ ...settled, runtimeError: clearRuntimeError() })).toEqual({ tone: "ready", label: "预览已载入" });
```

</details>

**依据 5 · 源码核查**：[packages/dsh-plugin/tests/production-runtime.test.ts:78-136](https://github.com/zenstory-ai/oh-story-dsh/blob/b920a75afe434ac2e104d4da3fdfd315650e333b/packages/dsh-plugin/tests/production-runtime.test.ts#L78-L136)

随仓用例区分新旧产物和终止任务。

<details>
<summary>查看原文（59行）</summary>

```text
  it("completes an assembly job on the newly rendered cut rather than a stale one", () => {
    const cutPath = "剧集/EP001/制作成果/成片/成片.mp4";
    const stale: ProductionMediaVersion = { id: `workspace:${cutPath}:3`, targetId: "剧集/EP001", kind: "video", url: "/media/old", path: cutPath };
    const job = createPendingJob({
      id: "compose-1",
      targetId: "剧集/EP001",
      kind: "composition",
      prompt: "按成片顺序合成",
      outputPath: cutPath,
      supersededOutputIds: [stale.id]
    });

    // short-drama-edit names the cut, not the workbench, so the job id never reaches the filename.
    expect(mediaVersionMatchesJob(stale, job.id)).toBe(false);
    const beforeRender = reconcileProductionJobs([{ ...job, status: "running" }], [], true, [stale]);
    expect(beforeRender[0]).toMatchObject({ status: "running", completedOutputs: 0 });

    const rendered: ProductionMediaVersion = { ...stale, id: `workspace:${cutPath}:4`, url: "/media/new" };
    const afterRender = reconcileProductionJobs([{ ...job, status: "running" }], [], true, [rendered]);
    expect(afterRender[0]).toMatchObject({ status: "succeeded", progress: 100, completedOutputs: 1 });
    expect(afterRender[0]?.output?.id).toBe(rendered.id);
  });

  it("never lets a later cut revive an assembly job the creator canceled or that failed", () => {
    const cutPath = "剧集/EP001/制作成果/成片/成片.mp4";
    const assembly = (id: string) => createPendingJob({
      id, targetId: "剧集/EP001", kind: "composition", prompt: "按成片顺序合成", outputPath: cutPath, supersededOutputIds: []
    });
    // Every composition renders to this one upstream path, so the cut carries no job identity.
    const cut: ProductionMediaVersion = { id: `workspace:${cutPath}:1`, targetId: "剧集/EP001", kind: "video", url: "/media/new", path: cutPath };

    const canceled = reconcileProductionJobs([{ ...assembly("compose-canceled"), status: "canceled" }], [], true, [cut]);
    expect(canceled[0]).toMatchObject({ status: "canceled", progress: 0 });

    const failed = reconcileProductionJobs(
      [{ ...assembly("compose-failed"), status: "failed", error: "CUT-EP001-002 的素材不存在" }], [], true, [cut]
    );
    expect(failed[0]).toMatchObject({ status: "failed", error: "CUT-EP001-002 的素材不存在" });

    // A job keyed on its own id keeps the old behaviour: that output really is its own.
    const legacy = createPendingJob({ id: "compose-legacy", targetId: "剧集/EP001", kind: "composition", prompt: "合成" });
    const legacyCut: ProductionMediaVersion = {
      id: "workspace:legacy:1", targetId: "剧集/EP001", kind: "video", url: "/media", path: "剧集/EP001/制作成果/成片-compose-legacy.mp4"
    };
    expect(reconcileProductionJobs([{ ...legacy, status: "failed" }], [], true, [legacyCut])[0]).toMatchObject({ status: "succeeded" });
  });

  it("keeps a succeeded assembly job pinned to the cut it produced", () => {
    const cutPath = "剧集/EP001/制作成果/成片/成片.mp4";
    const first: ProductionMediaVersion = { id: `workspace:${cutPath}:1`, targetId: "剧集/EP001", kind: "video", url: "/media/1", path: cutPath };
    const job = {
      ...createPendingJob({ id: "compose-1", targetId: "剧集/EP001", kind: "composition", prompt: "合成", outputPath: cutPath, supersededOutputIds: [] }),
      status: "succeeded" as const, output: first, completedOutputs: 1, progress: 100
    };
    const second: ProductionMediaVersion = { ...first, id: `workspace:${cutPath}:2`, url: "/media/2" };
    expect(reconcileProductionJobs([job], [], true, [second])[0]?.output?.id).toBe(first.id);
  });

  it("reports an unsettled composition so a second one cannot claim the same cut", () => {
```

</details>

#### 缺口

- 没有同任务固定版本的试玩、质量验收和实测费用。
  **影响**：只能建议可逆的本地试用，不能证明生产项目的交付效率。
  **进一步探讨**：用可合法复用的合成素材运行原生会话与工作台的同条件对照。

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
