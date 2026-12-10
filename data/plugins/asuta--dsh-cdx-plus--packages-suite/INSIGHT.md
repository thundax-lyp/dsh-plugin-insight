# DSH CDX Plus

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[7bbfbf5](https://github.com/Asuta/dsh-cdx-plus/tree/7bbfbf566ccdd6dfff79facc87bb117ae16313ae/packages/suite)

<!-- BEGIN META -->
[![GitHub ★ 103](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=103&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Asuta/dsh-cdx-plus) [![npm 30d 6,359](https://img.shields.io/static/v1?label=npm+30d&message=6%2C359&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-asuta-cdx-plus) [![最新发布 2026-12-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-asuta-cdx-plus)
<!-- END META -->

> **功能**：为 DSH 集成选中引用、侧边对话、Git 工作树和代码审查等功能，并在当前 profile 中管理子插件。

> **亮点**：[Q01](#research-q01) 和 [Q02](#research-q02) 所见增量是零散的插件装配可集中理解，并有引用到支线的实际附件交接。[Q03](#research-q03) 说明工作树与审查模块还提供真实 Git 和独立 Agent 机制。

> **主要限制**：[Q02](#research-q02) 和 [Q03](#research-q03) 显示，侧边会话继承旧上下文及工作目录，隐藏只改视图。工作树创建和环境脚本可能留下独立状态，完成后仍需核对真实目标和审查结论。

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
  - [Q01 · 套件本身做了什么，相对逐项装包增加什么？](#detail-section-11)
  - [Q02 · 引用到侧边对话如何交接，独立对话是否意味着数据隔离？](#detail-section-12)
  - [Q03 · 真实工作树与本地审查如何进入实际操作？](#detail-section-13)
  - [Q04 · 安装、退出与部分使用的成本，对哪类用户可接受？](#detail-section-14)
  - [Q05 · 如何验证对子包组合交接的错误更早发现？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：经常在 DSH 里就现有回答展开支线、维护 Git 工作树或核对代码改动的开发者，可以从一处配置管理多个独立增强。

分别安装子组件也能得到相应能力。该套件把相关版本与 profile 配置放在一处，实际操作仍有各自环境和权限。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 套件配置概览 | 在宿主插件详情查看缺失与启停 | 实际设置由各子插件提供 |
| 选中引用与侧边聊 | 携带引用附件展开支线 | 需对应组件，继承父会话上下文 |
| Git 工作树 | 准备独立项目检出和环境 | 需要授权和仓库；初始化可部分失败 |
| 工作树归档协调 | 在删除前确认关联会话 | 受会话活动及当前组件服务约束 |
| 本地代码审查 | 选择范围并由独立子代理汇报 | 需原生 spawn、工作目录与模型，报告需独立复核 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH profile 与插件详情、插槽服务 | 套件入口必需 | 加载 bundle 和显示状态 | 不能使用对应宿主入口 |
| 固定依赖包及适配 Node 版本 | 完整装载必需 | 解析实际子插件模块 | 概览提示缺包或部署失败 |
| 引用与侧边会话都启用 | 联动必需 | 把选中附件交给旁支 | 仍可保留独立引用 |
| Git、允许写入的独立项目 | 工作树必需 | 生成和核查真实工作区 | 不能验收工作树操作 |
| 独立原生 spawn 与模型 | 审查必需 | 运行独立审查会话 | 协议会报告不可用 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备独立环境 | 用户确认目标 DSH 基线和 profile | 子包可加载且没有重复副本 |
| 选定用例 | 用户先启用一项或一组明确组件 | 概览状态与实际入口一致 |
| 核对支线 | 在测试会话送出引用并核对父子关系 | 目标和内容对得上，历史范围明确 |
| 退出 | 按原生设置停用并核查项目与会话 | 需要保留的历史和目录可独立定位 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 下载安装依赖，模型和网络成本未知 | 准备独立配置并启用必要子项 | 宿主版本影响较大 |
| 持续使用 | 模型调用、终端与工作树磁盘 | 审阅报告、确认环境与引用历史 | 维护工时未测 |
| 失败恢复 | 可能留有新工作树或会话 | 查 setup 警告、确认回退路径 | 恢复时间和兼容性未知 |
| 退出 | 历史项目数据可能需保留 | 核查状态并按需转到单包 | 关开关不等于移除既有数据 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 子包组合管理 | 依赖、挂载、状态概览及缺失提示 | 未来 DSH 版本的完整兼容性 |
| 引用转侧边对话 | 实际附件、原生会话和继承记录 | 不同模型上下文成本和持久恢复 |
| 工作树操作 | Git 实际切出目录、复制和归档保护 | 所有宿主上的异常恢复表现 |
| 本地代码审查 | 独立子代理选择与报告输出 | 审查准确率及开发收益 |

> **思考**：[Q02](#research-q02) 和 [Q03](#research-q03) 显示，侧边会话继承旧上下文及工作目录，隐藏只改视图。工作树创建和环境脚本可能留下独立状态，完成后仍需核对真实目标和审查结论。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 和 [Q02](#research-q02) 所见增量是零散的插件装配可集中理解，并有引用到支线的实际附件交接。[Q03](#research-q03) 说明工作树与审查模块还提供真实 Git 和独立 Agent 机制。

[Q01](#research-q01) 的套件由宿主原生行统一呈现，避免在装配层重复实现子插件设置；[Q03](#research-q03) 的工作树删除确认绑定了关联会话，在状态变化时重新请求核对。独立会话和目录仍需在真实环境里验证。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 和 [Q03](#research-q03) 显示，侧边会话继承旧上下文及工作目录，隐藏只改视图。工作树创建和环境脚本可能留下独立状态，完成后仍需核对真实目标和审查结论。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 建议先用独立 profile 对无敏感信息的测试会话核对引用与侧边联动。若只用一项功能，先装该子包可降低升级负担。工作树和审查在明确环境中逐项试验。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持套件 UI、依赖和代表性子模块机制。当前仓库的作者发布记录有有限网页覆盖，本轮未做运行，其他子组件未全面验收。交接就绪状态是待验证设计。

- 已检查：作者 README、包清单、源码路径 packages/suite/package.json、packages/suite/cordis.patch.yml、packages/suite/index.js、packages/suite/client.js、packages/suite/README.md、packages/selection-quote/src/ui.js、packages/sidebar-chat/client.js、packages/sidebar-chat/index.js、packages/worktree-control/git.js、packages/worktree-control/managed.js、packages/codex-review/lib/index.js、packages/codex-review/lib/runtime.js、RELEASE_STATUS.md、README.md 及固定范围 inventory；组件：packages/suite。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码抽查组合入口、引用至侧边对话、工作树创建归档和本地审查。未安装、运行或生成 Git 工作树，未执行浏览器控制、通知、所有 22 项单独或全组合验收。
- 下一步：在独立 DSH profile 复测安装、开关和跨插件交接，用非敏感测试会话记录继承范围。若另行试 Git 功能，应在允许写入的弃置仓库观察脚本失败及恢复。

**分析版本**

- **仓库**：[Asuta/dsh-cdx-plus](https://github.com/Asuta/dsh-cdx-plus)
- **版本号**：0.1.27（[固定提交 7bbfbf5](https://github.com/Asuta/dsh-cdx-plus/tree/7bbfbf566ccdd6dfff79facc87bb117ae16313ae)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 提出在代表性跨插件交接前检验当前所需宿主能力，再用四种测试场景核对误报、重试和操作负担。尚无当前用户对照。

在独立 DSH profile 复测安装、开关和跨插件交接，用非敏感测试会话记录继承范围。若另行试 Git 功能，应在允许写入的弃置仓库观察脚本失败及恢复。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 2 | 219 | 216 | 1 | — |
| .md | source | 1 | 46 | — | — | 892 |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Asuta/dsh-cdx-plus/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/Asuta/dsh-cdx-plus/issues?q=is%3Aissue+created%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z)

暂未获取：近30天关闭。

统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查套件装配及代表性开发交接是否能减少配置摩擦，而不掩盖子插件与宿主的边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 套件本身做了什么，相对逐项装包增加什么？

**研究主题**：场景与需求、贡献与相对优势、工程质量与复用

#### 完整回答

面对同时需要选中引用、临时旁支讨论和项目 Git 管理的 DSH 用户，套件主要增加一次安装、多项独立控制的装配层。固定包 0.1.27 锁定 22 个子包的版本，并以补丁注册 22 个子项和一个套件入口。套件宿主 apply 为空，而 Web 客户端实际注册插件详情概览，依据宿主提供的 bundle rows 数启用项、标明缺失项，并提示引用与侧边对话的组合条件。开关是 DSH profile 的原生行和现有功能设置，套件页面不另起统一运行引擎。

分别安装组件可以做到类似效果，优势是按版本整套准备并快速发现配置缺口。合格体验要验证对应控件、实际接线和离开的旧状态，而不仅见安装成功或计数。单一需求例如只需要 Mermaid 展示时，独立组件通常更容易调整和回退。作者介绍的其他功能和 Codex 交互参考保留归属，不能把子包功能数解释为整体原创或真实采用。

#### 证据与依据

**依据 1 · 源码核查**：[packages/suite/package.json:24-58](https://github.com/Asuta/dsh-cdx-plus/blob/7bbfbf566ccdd6dfff79facc87bb117ae16313ae/packages/suite/package.json#L24-L58)

精确依赖版本及宿主加载声明。

<details>
<summary>查看原文（35行）</summary>

```text
  "dependencies": {
    "dsh-asuta-archived-sessions": "0.1.15",
    "dsh-asuta-codex-review": "0.1.6",
    "dsh-asuta-conversation-workbench": "0.1.15",
    "dsh-asuta-desktop-navigation": "0.1.24",
    "dsh-asuta-mermaid-renderer": "0.1.6",
    "dsh-asuta-notify-me": "0.1.13",
    "dsh-asuta-sidebrowser": "0.1.11",
    "dsh-asuta-git-branch": "0.1.0",
    "dsh-asuta-git-diff": "0.1.10",
    "dsh-asuta-hide-new-session": "0.1.6",
    "dsh-asuta-history-edit": "0.1.10",
    "dsh-asuta-model-group-label": "0.1.14",
    "dsh-asuta-plugin-folders": "0.1.0",
    "dsh-asuta-project-activity": "0.1.6",
    "dsh-asuta-projectless-chat": "0.1.22",
    "dsh-asuta-reasoning-effort-memory": "0.1.7",
    "dsh-asuta-selection-quote": "0.1.11",
    "dsh-asuta-session-mover": "0.1.7",
    "dsh-asuta-sidebar-chat": "0.1.22",
    "dsh-asuta-sidebar-more": "0.1.9",
    "dsh-asuta-user-agent-settings": "0.1.7",
    "dsh-asuta-worktree-control": "0.1.24"
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "inject": [
        "@deepseek-ai/dsh-client-ui-slots",
        "@deepseek-ai/dsh-client-ui-plugin-manager"
      ]
    }
```

</details>

**依据 2 · 源码核查**：[packages/suite/cordis.patch.yml:1-24](https://github.com/Asuta/dsh-cdx-plus/blob/7bbfbf566ccdd6dfff79facc87bb117ae16313ae/packages/suite/cordis.patch.yml#L1-L24)

套件和代表性子包均作为 Loader 行。

<details>
<summary>查看原文（24行）</summary>

```text
- insert:
    - id: asuta-suite
      name: dsh-asuta-cdx-plus
      config: {}

- insert:
    - id: archived-sessions
      name: 'dsh-asuta-archived-sessions'
      config: {}

- insert:
    - id: local-codex-review
      name: 'dsh-asuta-codex-review'
      config: {}

- insert:
    - id: conversation-workbench
      name: "dsh-asuta-conversation-workbench"
      config: {}

- insert:
    - id: desktop-enhancements
      name: 'dsh-asuta-desktop-navigation'
      config: {}
```

</details>

**依据 3 · 源码核查**：[packages/suite/cordis.patch.yml:183-211](https://github.com/Asuta/dsh-cdx-plus/blob/7bbfbf566ccdd6dfff79facc87bb117ae16313ae/packages/suite/cordis.patch.yml#L183-L211)

固定加载引用、侧边对话和工作树。

<details>
<summary>查看原文（29行）</summary>

```text
- insert:
    - id: selection-quote
      name: 'dsh-asuta-selection-quote'
      config: {}

- insert:
    - id: session-mover
      name: 'dsh-asuta-session-mover'
      config: {}

- insert:
    - id: sidebar-chat
      name: 'dsh-asuta-sidebar-chat'
      config: {}

- insert:
    - id: sidebar-more
      name: 'dsh-asuta-sidebar-more'
      config: {}

- insert:
    - id: user-agent-settings
      name: 'dsh-asuta-user-agent-settings'
      config: {}

- insert:
    - id: worktree-control
      name: "dsh-asuta-worktree-control"
      config: {}
```

</details>

**依据 4 · 源码核查**：[packages/suite/index.js:1-2](https://github.com/Asuta/dsh-cdx-plus/blob/7bbfbf566ccdd6dfff79facc87bb117ae16313ae/packages/suite/index.js#L1-L2)

宿主本体仅为装配入口。

```text
// The browser half contributes the suite overview and configuration links.
export function apply() {}
```

**依据 5 · 源码核查**：[packages/suite/client.js:186-215](https://github.com/Asuta/dsh-cdx-plus/blob/7bbfbf566ccdd6dfff79facc87bb117ae16313ae/packages/suite/client.js#L186-L215)

实际概览、缺失提示与注册。

<details>
<summary>查看原文（30行）</summary>

```text
    function Overview({ subject }) {
      if (subject.kind !== "bundle" || subject.pkg.name !== suiteName) return null;
      const zh = (document.documentElement.lang || navigator.language || "en").startsWith("zh");
      const rows = new Map(subject.pkg.rows.map(row => [row.moduleName, row]));
      const enabled = features.filter(feature => rows.get(feature.name)?.enabled).length;
      const missing = features.filter(feature => !rows.has(feature.name));
      const quote = features.find(feature => feature.directory === "selection-quote");
      const side = features.find(feature => feature.directory === "sidebar-chat");
      const sideHint = rows.get(quote.name)?.enabled && !rows.get(side.name)?.enabled;
      return h("section", { "data-dsh-cdx-plus": "overview", style: { font: "inherit", lineHeight: 1.6 } },
        h("strong", null, "DSH CDX Plus"),
        h("p", { role: "status" }, zh
          ? `${enabled} / ${features.length} 项功能已启用。下方组件开关分别控制每个功能。`
          : `${enabled} / ${features.length} features enabled. Use the component switches below to control each feature.`),
        missing.length ? h("p", { role: "alert" }, (zh ? "未找到组件：" : "Missing components: ") + missing.map(item => item.title).join(", ")) : null,
        sideHint ? h("p", null, zh
          ? "侧边对话已关闭：引用和批注仍可使用，从引用打开侧边对话需要开启该组件。"
          : "Side chat is disabled. Quotes and annotations still work; opening a side chat from a quote requires that component.") : null,
        h("p", null, zh
          ? "功能参数保留在各自的设置入口。开关作用于当前 profile；是否需要重启以 DSH 的提示为准。"
          : "Feature options remain in their own settings. Switches affect this profile; follow DSH if a restart is required.")
      );
    }

    function apply(ctx) {
      ctx.slots.inject("plugins.detail.section", () => ctx.slots.register({
        name: "plugins.detail.section", id: `${suiteName}:overview`, order: 10,
      }, Overview));
    }
    return { inject: ["slots"], apply };
```

</details>

**依据 6 · 作者声明**：[packages/suite/README.md:19-36](https://github.com/Asuta/dsh-cdx-plus/blob/7bbfbf566ccdd6dfff79facc87bb117ae16313ae/packages/suite/README.md#L19-L36)

作者陈述版本、功能与 profile 边界。

<details>
<summary>查看原文（18行）</summary>

```text
从 0.1.6 起，合集及全部 22 个子插件允许 DSH `>=0.2.2-rc.2`，包含后续预发布版和正式版。实际验证基线仍为 0.2.2-rc.5；未来接口变化仍可能需要适配。安装 0.1.6 后才应用新的版本规则。

Starting with 0.1.6, the suite and all 22 plugins allow DSH `>=0.2.2-rc.2`, including later prereleases and stable versions. The verified baseline remains 0.2.2-rc.5; future API changes may still require fixes. Install 0.1.6 or later to apply the new range.

    dsh plugin --profile desktop add dsh-asuta-cdx-plus

安装后打开「插件 → DSH CDX Plus」，按需控制 22 项功能。合集提供状态概览、引用与侧边对话的联动提示，以及内置浏览器配置入口；其他参数仍在各功能原有的设置页。

Open Plugins → DSH CDX Plus to toggle components. The suite provides status, integration hints and an embedded-browser settings entry; other settings stay in each feature's own UI.

## 主要功能 / Highlights

- **引用与侧边对话 / Quotes and side chats**：选中文字批注，继承上下文讨论支线；隐藏历史仅影响显示。
- **工作树与环境 / Worktrees and environments**：Git 工作树、.worktreeinclude、多份环境、setup 脚本与可见终端命令。
- **代码审查 / Code review**：/review 范围选择、独立子代理、带优先级和文件位置的报告。
- **对话与界面 / Conversations and UI**：Git diff、历史编辑、会话移动、归档管理、侧栏整理、Mermaid 与内置浏览器等。

开关作用于当前 profile；部分组合功能需要相关组件同时启用。避免重复启用开发版和发行版的同一功能；DSH 提示需要重启时按提示操作。
```

</details>

#### 缺口

- 未运行该 profile 的开关及升级流程。
  **影响**：不能确定停用顺序和宿主版本变化后的完整效果。
  **进一步探讨**：用独立 profile 验证首装、开关、刷新和重启。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 引用到侧边对话如何交接，独立对话是否意味着数据隔离？

**研究主题**：功能与机制、缺陷与关键质疑

#### 完整回答

引用组件将选中范围编码成带出处的附件，通过浏览器中的侧边对话接口请求打开新 chat。未启用或尚未挂接侧边接口时显示提示，附件编码失败和开启失败也有独立反馈。侧边对话会在父会话活动时取事件快照，以其为种子新建有自身 ID 的宿主原生会话，并继承相应配置及工作目录。输入附件随待处理队列交给侧栏 composer，目标要明确归属当前父会话。

主线和支线能分别交谈，但不是隔离工作区。后端明确设置 inheritedEventCount，包含父历史；客户端的隐藏继承历史仅给渲染节点做呈现调整，改显示不改变实际 seed。对于分享会话、变更文件或模型路由的工作流，需要按所有实际导入内容和会话权限理解。已归档且不活跃父会话、受阻的种子类型，以及插件加载时序都可能使这一组合不可用。

#### 证据与依据

**依据 1 · 源码核查**：[packages/selection-quote/src/ui.js:525-544](https://github.com/Asuta/dsh-cdx-plus/blob/7bbfbf566ccdd6dfff79facc87bb117ae16313ae/packages/selection-quote/src/ui.js#L525-L544)

经侧边对话接线移交引用附件和失败反馈。

<details>
<summary>查看原文（20行）</summary>

```text
function openSideChat() {
  if (pending === null) return false
  const api = typeof window === 'undefined' ? null : window.__dshSidebarChat
  if (api === null || api === undefined || typeof api.open !== 'function') {
    toast(label('sideChatMissing'))
    return false
  }
  // Side chat inserts the reference into its own composer. Ensure the codec
  // exists before handing it over, just as insertQuote does for the main chat.
  if (!ensureSource()) {
    toast(label('failed'))
    return false
  }
  const target = pending
  hideBar()
  const note = createNote(target.sessionId, target.text, '', target.code, target.source, target.range)
  Promise.resolve(api.open({ parentSessionId: target.sessionId, reference: noteAttachment(note), mode: 'new' })).catch(() => {
    noteRanges.delete(note.id)
    toast(label('sideChatFailed'))
  })
```

</details>

**依据 2 · 源码核查**：[packages/sidebar-chat/client.js:439-468](https://github.com/Asuta/dsh-cdx-plus/blob/7bbfbf566ccdd6dfff79facc87bb117ae16313ae/packages/sidebar-chat/client.js#L439-L468)

调用宿主新建和预填队列。

<details>
<summary>查看原文（30行）</summary>

```text

    /**
     * Create a native session; visibility is handled only in the list source.
     */
    async function createThread(ctx, parentSessionId, question = '') {
      const value = await call('new', {
        parentSessionId,
        question: typeof question === 'string' ? question : '',
        locale: navigator.language,
      })
      return value
    }

    /*
     * Prefill: other plugins (selection-quote) can hand a thread's composer a
     * draft. Texts wait here until that thread's Composer mounts, so opening a
     * tab and prefilling it in one go never loses the text.
     */
    const prefillQueue = new Map()
    const prefillListeners = new Set()

    function queuePrefill(childId, text) {
      const reference = text && typeof text === 'object' && typeof text.source === 'string'
        && typeof text.ref === 'string' && typeof text.clipboardText === 'string' && typeof text.label === 'string'
      if (typeof childId !== 'string' || childId === '' || (!reference && (typeof text !== 'string' || text.trim() === ''))) return false
      if (reference) text = { ...text }
      const list = prefillQueue.get(childId) || []
      if (!list.some(item => reference ? item?.source === text.source && item.ref === text.ref : item === text)) list.push(text)
      prefillQueue.set(childId, list)
      for (const listener of [...prefillListeners]) listener(childId)
```

</details>

**依据 3 · 源码核查**：[packages/sidebar-chat/index.js:627-667](https://github.com/Asuta/dsh-cdx-plus/blob/7bbfbf566ccdd6dfff79facc87bb117ae16313ae/packages/sidebar-chat/index.js#L627-L667)

活动父会话、种子、真实新会话和工作目录继承。

<details>
<summary>查看原文（41行）</summary>

```text
    await lifecycle.ready
    const parentSessionId = requireId(payload.parentSessionId, 'parentSessionId')
    return lifecycle.create(parentSessionId, async register => {
      const question = typeof payload.question === 'string' ? payload.question.trim() : ''
      const copy = copyOf(payload.locale)
      const parent = agentsOf().get(parentSessionId)
      if (parent === undefined) {
        throw fail('this conversation is not live; open it before starting a side chat', 'parent-not-live')
      }
      const parentEvents = parent.session.snapshotEvents()
      const header = parent.session.header ?? {}
      // Ordinary conversation forks also have parentSession, but retain depth 0.
      // Only delegated agents and still-attached side threads are disallowed.
      if ((isSideThreadHeader(header) && !lifecycle.isDetached(parentSessionId)) || header.origin === 'subagent') {
        throw fail('open the main conversation before starting a side chat', 'parent-seeded')
      }
      // The public rc.3 helper retains EVERY parent event, then appends only the
      // inherited marker and synthetic results/endings for an unfinished tail.
      const seed = parentEvents.length === 0 ? [] : buildForkSeed(parentEvents, parentEvents.length - 1)
      const workingDirectory = ctx.get('workingDirectory')
      const cwd = workingDirectory?.get(parent.session) ?? header.cwd
      const presetId = header.agentPreset
      const composed = await composedSetup(ctx, presetId)
      const childId = randomUUID()
      const handle = await agentsOf().create({
        sessionId: childId,
        meta: {
          // Workspace ownership follows the original project, while the seeded
          // working-directory events keep the child's effective worktree.
          ...((header.cwd ?? cwd) === undefined ? {} : { cwd: header.cwd ?? cwd }),
          parentSession: parentSessionId,
          isSeeded: true,
          delegationDepth: (Number.isSafeInteger(header.delegationDepth) ? header.delegationDepth : 0) + 1,
          ...(composed.agentPreset === undefined ? {} : { agentPreset: composed.agentPreset }),
        },
        seed,
        inheritedEventCount: parentEvents.length,
        agentOptions: { ...parent.options, ...(routeOf(parentEvents) ?? {}) },
        ...(composed.setup === undefined ? {} : { setup: composed.setup }),
        signal: AbortSignal.timeout(15000),
      })
```

</details>

**依据 4 · 源码核查**：[packages/sidebar-chat/index.js:676-701](https://github.com/Asuta/dsh-cdx-plus/blob/7bbfbf566ccdd6dfff79facc87bb117ae16313ae/packages/sidebar-chat/index.js#L676-L701)

注册后展示边界、失败释放及归属检查。

<details>
<summary>查看原文（26行）</summary>

```text
      const label = shortLabel(question, copy.newThread)
      // The native transcript shows the inherited prefix, so one visible marker
      // separates history from this thread's own task. The full boundary policy
      // still travels as required runtime context on every request.
      try {
        if (cwd !== undefined && workingDirectory?.get(handle.agent.session) !== cwd) {
          await workingDirectory?.set(handle.agent, cwd)
        }
        handle.agent.inject(userMessage(copy.marker, { kind: 'plugin:sidebar-chat' }))
        await register(handle.agent.session.header)
      } catch (error) {
        await disposeThread(childId)
        throw error
      }
      if (question !== '') handle.agent.followup(userMessage(question))
      return { childId, title: label.slice(LABEL_PREFIX.length), label }
    })
  }

  const prompt = async (payload) => {
    const childId = requireId(payload.childId, 'childId')
    const text = requireText(payload.text).trim()
    const copy = copyOf(payload.locale)
    const agent = await agentOf(childId)
    if (typeof payload.parentSessionId === 'string' && agent.session.header.parentSession !== payload.parentSessionId) {
      throw fail('thread does not belong to this conversation', 'forbidden')
```

</details>

**依据 5 · 源码核查**：[packages/sidebar-chat/client.js:813-839](https://github.com/Asuta/dsh-cdx-plus/blob/7bbfbf566ccdd6dfff79facc87bb117ae16313ae/packages/sidebar-chat/client.js#L813-L839)

隐藏继承历史属于视图处理。

<details>
<summary>查看原文（27行）</summary>

```text
    function SideChatThreadBody({ ctx, t, tab, parentId, childId, boundarySeq, hideHistory, useResource, SessionProvider, renderSlot }) {
      const label = translator(t)
      const resource = useResource(tab.contentId)
      const bodyRef = React.useRef(null)

      React.useLayoutEffect(() => {
        const root = bodyRef.current
        if (!root) return undefined
        if (!hideHistory || !Number.isSafeInteger(boundarySeq)) return undefined
        let binding, chat
        try {
          binding = ctx.sessions.binding(childId)
          chat = ctx.uiConversation.binding(binding).target('chat')
        } catch { return undefined }
        const scan = () => syncInheritedRows(root, binding, chat, boundarySeq)
        const observer = new MutationObserver(scan)
        observer.observe(root, { childList: true, subtree: true })
        const offEvents = binding.eventSource.subscribe(scan)
        const offChat = chat.subscribe(scan)
        scan()
        return () => {
          observer.disconnect()
          offEvents?.()
          offChat?.()
          for (const row of root.querySelectorAll('[data-dshc-inherited-history]')) row.removeAttribute('data-dshc-inherited-history')
        }
      }, [ctx, childId, boundarySeq, hideHistory, resource.value])
```

</details>

#### 缺口

- 未验证当前宿主中开关、刷新和会话权限变化后的跨组件状态。
  **影响**：无法宣称恢复后每条引用都落到正确且可用的上下文。
  **进一步探讨**：以无敏感信息的测试对话验证父子种子、附件与目标权限。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 真实工作树与本地审查如何进入实际操作？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

工作树组件按仓库锁核对基准提交和目标目录，调用真正的 Git worktree add。按选项捕获 dirty state 后，在目标复制暂存、未暂存及未跟踪内容，也另执行包含规则；冲突时可停止，但按调用条件可能保留尚未初始化的目录，setup 失败则作为警告返回。删除流程检查关联会话与确认票据，状态变化时拒绝继续；在子插件提供生命周期服务时使用它归档父子关系。可定位这些机制，仍需分别验证文件内容、目录指向和会话恢复。

代码审查入口先选审查对象，给当前对话排一条调用请求，实际使用 DSH 原生的独立上下文 spawn 并在当前工作目录执行审查。要求独立 provider 能力，不可用时报告失败。工具层会限制联网搜索和继续分发审查，完成后将子代理文本解析入报告，失败及取消也各自留出状态。报告依赖模型及当前工作目录，不能代替独立复核、测试或提交批准；独立上下文也不能据此等同为系统级隔离。

#### 证据与依据

**依据 1 · 源码核查**：[packages/worktree-control/git.js:467-491](https://github.com/Asuta/dsh-cdx-plus/blob/7bbfbf566ccdd6dfff79facc87bb117ae16313ae/packages/worktree-control/git.js#L467-L491)

真实目录、提交、Git 工作树与脏状态选项。

<details>
<summary>查看原文（25行）</summary>

```text
export async function createWorktree(cwd, options = {}) {
  const info = await listWorktrees(cwd)
  return withRepoLock(info.commonDir, async () => {
    const state = await loadState(info)
    const baseRef = options.baseRef || 'HEAD'
    if (baseRef !== 'HEAD' && !(await refs(info.root)).includes(baseRef)) throw new Error('请选择仓库中存在的分支或远端分支。')
    const baseCommit = (await git(info.root, ['rev-parse', '--verify', '--end-of-options', baseRef + '^{commit}'])).trim()
    const branch = safeBranch(options.branch ?? '')
    if (branch) await git(info.root, ['check-ref-format', '--branch', branch])
    if (branch && (await git(info.root, ['show-ref', '--verify', '--quiet', 'refs/heads/' + branch]).then(() => true).catch(() => false))) throw new Error('本地分支已存在：' + branch)
    const name = safeBranch(options.name || (branch ? branch.replaceAll('/', '--') : freshName()))
    const primaryRoot = info.worktrees.find(tree => !tree.bare)?.path ?? info.root
    const pool = state.worktreeRoot || resolve(primaryRoot, '.agents', 'worktrees')
    const destination = resolve(pool, ...name.split('/'))
    if (!inside(pool, destination) || samePath(destination, primaryRoot)) throw new Error('工作树目标目录无效。')
    if (await lstat(destination).catch(error => error.code === 'ENOENT' ? null : Promise.reject(error))) throw new Error('工作树目录已存在：' + destination)

    const source = resolve(cwd)
    const changes = options.includeChanges ? await captureDirtyState(info.root, info.stateDir) : { staged: '', unstaged: '', files: [] }
    await ensureWorktreePool(primaryRoot, pool, destination)
    await mkdir(dirname(destination), { recursive: true })
    const addArgs = branch ? ['worktree', 'add', '-b', branch, '--', destination, baseCommit] : ['worktree', 'add', '--detach', '--', destination, baseCommit]
    options.onProgress?.('checkout')
    await git(info.root, addArgs, { timeout: 120000 })
    const tree = { path: destination, branch, head: baseCommit, createdAt: new Date().toISOString(), lastUsedAt: new Date().toISOString(), pinned: false, sessionIds: options.sessionId ? [options.sessionId] : [], includedFiles: [] }
```

</details>

**依据 2 · 源码核查**：[packages/worktree-control/git.js:497-520](https://github.com/Asuta/dsh-cdx-plus/blob/7bbfbf566ccdd6dfff79facc87bb117ae16313ae/packages/worktree-control/git.js#L497-L520)

复制范围及实际 setup 行为。

<details>
<summary>查看原文（24行）</summary>

```text
      if (changes.staged) {
        const patchFile = resolve(tmpdir(), 'dsh-worktree-staged-' + randomUUID() + '.patch')
        await writeFile(patchFile, changes.staged, { flag: 'wx' })
        try { await git(destination, ['apply', '--3way', '--binary', '--index', patchFile], { timeout: 60000 }) }
        finally { await rm(patchFile, { force: true }) }
      }
      await applyPatch(destination, changes.unstaged, '未暂存')
      for (const file of changes.files) {
        const target = resolve(destination, file.path)
        if (!inside(destination, target)) throw new Error('未跟踪文件路径越界。')
        await assertSafeParents(destination, file.path)
        if (await lstat(target).catch(error => error.code === 'ENOENT' ? null : Promise.reject(error))) throw new Error('目标分支存在同名文件：' + file.path)
        await mkdir(dirname(target), { recursive: true })
        await copyFile(file.target, target)
      }
      const included = await copyIncluded(source, destination)
      tree.includedFiles = included
      if (options.retentionLimit !== undefined) state.retentionLimit = normalizeRetention(options.retentionLimit)
      await saveState(info, state)
      const setupScript = options.setupScript ?? (options.runSetup ? await readSetupScript(destination) : '')
      let setupOutput = '', setupWarning = ''
      if (setupScript) {
        try { setupOutput = await runSetup(destination, setupScript) }
        catch (error) { setupWarning = '工作树已创建，但环境初始化失败：' + error.message }
```

</details>

**依据 3 · 源码核查**：[packages/worktree-control/git.js:525-540](https://github.com/Asuta/dsh-cdx-plus/blob/7bbfbf566ccdd6dfff79facc87bb117ae16313ae/packages/worktree-control/git.js#L525-L540)

部分失败后的清理分支和保留目录条件。

<details>
<summary>查看原文（16行）</summary>

```text
    } catch (error) {
      if (options.rollbackOnFailure) {
        try {
          // The fork still points to its source. Roll back only the tree this
          // operation just checked out, while holding the repository lock.
          await git(info.root, ['worktree', 'remove', '--force', '--', destination], { timeout: 120000 })
        } catch (cleanupError) {
          throw new Error('初始化失败，且未能清理新工作树：' + destination + '。' + error.message + '；清理失败：' + cleanupError.message, { cause: error })
        }
        options.onCheckout?.(undefined)
        delete state.worktrees[destination]
        await saveState(info, state).catch(() => {}) // stale entries are ignored when Git no longer lists their path
        throw new Error('工作树初始化失败，已清理未完成的目录，可以重试。' + error.message, { cause: error })
      }
      throw new Error('工作树已创建，但初始化未完成；原工作树内容未改动。新目录：' + destination + '。' + error.message, { cause: error })
    }
```

</details>

**依据 4 · 源码核查**：[packages/worktree-control/managed.js:304-313](https://github.com/Asuta/dsh-cdx-plus/blob/7bbfbf566ccdd6dfff79facc87bb117ae16313ae/packages/worktree-control/managed.js#L304-L313)

删除计划和二次确认的先决条件。

<details>
<summary>查看原文（10行）</summary>

```text
  async function deletion(body, confirm, stop = signal) {
    // Rediscover the requested checkout in its own Git catalog; don't rescan every project.
    const { group, tree } = await targetOf(body, stop)
    const rows = await checkSessions(tree, stop)
    const plan = await deletionPlan(group, tree, rows, stop)
    stop.throwIfAborted()
    const { confirmation } = plan
    if (!confirm || body.confirmation !== confirmation) return { plan }
    if (plan.unknown) throw new Error('暂时无法确认全部对话的工作目录，未删除工作树。')
    if (plan.blocked) throw new Error(plan.blocked)
```

</details>

**依据 5 · 源码核查**：[packages/worktree-control/managed.js:340-364](https://github.com/Asuta/dsh-cdx-plus/blob/7bbfbf566ccdd6dfff79facc87bb117ae16313ae/packages/worktree-control/managed.js#L340-L364)

重新核实状态并归档关联会话。

<details>
<summary>查看原文（25行）</summary>

```text
        beforeRemoval: async (record, info) => {
          if (!samePath(info.commonDir, group.commonDir) || record.head !== tree.head) throw new Error('工作树已变化，请刷新后重试。')
          const latest = await checkSessions(tree)
          const fresh = await deletionPlan(group, tree, latest, signal)
          if (fresh.confirmation !== confirmation) {
            throw Object.assign(new Error('关联对话有变化，请重新确认。'), { plan: fresh })
          }
          if (fresh.unknown || fresh.blocked) throw new Error(fresh.blocked || '暂时无法确认全部对话的工作目录。')
          if (job.arrivals.size || hasNewLiveSession()) throw new Error('有对话正在加入工作树，未删除目录。请刷新后重试。')
          for (const row of latest.filter(row => belongs(path, row))) {
            job.related.add(row.id)
            job.ids.add(row.id)
          }
          archivePhase = true
          // Archive parents first so Sidebar Chat records which children should follow on restore.
          const direct = fresh.sessionIds.map((id, index) => ({ id, scope: fresh.scopes[index] }))
            .sort((a, b) => b.scope.length - a.scope.length)
          for (const { id, scope } of direct) {
            const side = ctx.get('sidebarChatLifecycle')
            if (side) {
              if (typeof side.archiveConfirmed !== 'function') throw new Error('侧边对话插件已变化，请刷新后重试。')
              await side.archiveConfirmed(id, scope)
            } else if (!archived().has(id)) await ctx.workspaceRegistry.archiveSession(id)
          }
          if (fresh.archiveIds.some(id => !archived().has(id))) throw new Error('受影响的对话尚未全部归档，未移除目录。')
```

</details>

**依据 6 · 源码核查**：[packages/codex-review/lib/index.js:51-76](https://github.com/Asuta/dsh-cdx-plus/blob/7bbfbf566ccdd6dfff79facc87bb117ae16313ae/packages/codex-review/lib/index.js#L51-L76)

范围选择后由当前 Agent 跟进工具交接。

<details>
<summary>查看原文（26行）</summary>

```text
  async function prepareRequest(agent, rawInput, signal) {
    if (active.has(agent.id)) return { kind: 'error', text: '当前对话已有代码审查或范围选择正在进行。' }
    const controller = new AbortController()
    active.set(agent.id, controller)
    const combined = AbortSignal.any([controller.signal, lifetime.signal, ...(signal ? [signal] : [])])
    try {
      combined.throwIfAborted()
      const target = await selectTarget(ctx, agent, rawInput, combined)
      const cwd = target.mode === 'custom' ? undefined : ctx.workingDirectory.get(agent.session)
      if (target.mode !== 'custom' && !cwd) throw new Error('当前对话没有工作目录。')
      const input = await reviewPrompt(target, cwd, combined)
      combined.throwIfAborted()
      const request = config.language === 'en'
        ? 'Please run a code review with these instructions:\n\n' + input
            + '\n\nCall codex_review once with input set to the instructions above verbatim. Present the complete tool report, including the verdict and confidence. If it fails, report the error without further investigation. Do not change files.'
        : '请按以下要求进行 Code Review：\n\n' + input
            + '\n\n请调用 codex_review 工具一次，input 参数使用上面的要求原文。完整呈现工具报告，包括整体判断和置信度；如果失败，请直接说明原因，不要继续调查。不要自行审查、修改结论或修改文件。'
      const id = randomUUID()
      agent.followup({
        id, role: 'user', source: { kind: 'user', rpcId: id },
        content: [{ type: 'text', text: request }],
      })
      return { kind: 'success', text: '已在当前对话启动代码审查请求。' }
    } catch (error) {
      return { kind: 'error', text: combined.aborted ? '审查范围选择已取消。'
        : (error instanceof Error ? error.message : String(error)) }
```

</details>

**依据 7 · 源码核查**：[packages/codex-review/lib/runtime.js:37-75](https://github.com/Asuta/dsh-cdx-plus/blob/7bbfbf566ccdd6dfff79facc87bb117ae16313ae/packages/codex-review/lib/runtime.js#L37-L75)

独立 provider 拒绝、工具 guard 和结果解析。

<details>
<summary>查看原文（39行）</summary>

```text
export async function runReview(ctx, parent, target, signal, options = {}) {
  const id = randomUUID()
  let activation
  let aborted = false
  try {
    const cwd = ctx.workingDirectory.get(parent.session)
    if (!cwd) throw new Error('当前对话没有工作目录。')
    const provider = ctx.subagents.getProvider('spawn')
    if (!provider || provider.inheritsParentContext !== false) throw new Error('独立上下文的原生 spawn 子代理不可用。')
    const prompt = await reviewPrompt(target, cwd, signal)
    const childId = randomUUID()
    const deny = EXCLUDED_TOOLS.filter(name => ctx.tools.get(name, parent) !== undefined)
    const stop = ctx.on('agent/created', ({ agent }) => {
      if (agent.id !== childId) return
      agent.ctx.systemPrompt.section({
        name: 'LOCAL_CODEX_REVIEW_RUBRIC',
        order: agent.ctx.systemPrompt.getSectionOrder('DEPLOYMENT_PERSONA_PREFIX'),
        text: reviewerPersona(options.language),
      })
      if (deny.length) agent.ctx.tools.restrict({ deny })
      agent.ctx.tools.guard(execution => isExcluded(execution.name) ? '审查代理不能使用联网搜索或创建其他审查代理。' : undefined)
    })
    try {
      activation = await ctx.subagents.startActivation({
        provider: 'spawn', childId, label: '代码审查', delivery: 'caller', signal,
        parent, cwd,
        prompt: [{ type: 'text', text: prompt }],
        ...(options.model ? { agentOptions: { model: options.model } } : {}),
      })
    } finally { stop() }
    const result = await awaitResult(activation, signal)
    signal.throwIfAborted()
    if (result.stopReason !== 'completed') throw new Error('审查代理未完成：' + result.stopReason + (result.diagnostic ? ' ' + result.diagnostic : ''))
    const raw = result.output.filter(block => block.type === 'text').map(block => block.text).join('')
    if (!raw.trim()) throw new Error('审查代理没有返回报告。')
    return { id, status: 'completed', target, report: parseReport(raw), createdAt: new Date().toISOString() }
  } catch (error) {
    aborted = signal.aborted
    return { id, status: aborted ? 'interrupted' : 'failed', target,
```

</details>

#### 缺口

- 未验证本提交在各宿主 OS 上的合成工作区、真实 terminal 输出及恢复。
  **影响**：只能说明源码机制，不可保证多平台恢复或审查准确率。
  **进一步探讨**：在允许 Git 写操作的独立仓库和独立 profile 依次验收。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 安装、退出与部分使用的成本，对哪类用户可接受？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断

#### 完整回答

适合熟悉 DSH profile、频繁并用引用/侧边聊天和项目开发的操作者。安装门槛取决 Node 和 DSH 声明版本、包分发以及各子功能平台限制。审查还需可用的模型与独立 spawn，工作树要求 Git 目录和工作区权限，内置浏览器的桌面能力需 Electron。作者记录本版在 DSH 0.2.2-rc.5 的新 web profile 确认了安装与当前 Git 分支的定向行为，未替换桌面配置。允许安装的版本范围更宽，不能外推整个范围已验收。

首次投入是选择 profile、了解子模块和相互依赖；持续投入是版本升级复测、独立审阅和相关模型调用。若更换版本或关掉组件，应在相同工作目录确认已有工作树与归档是否仍可见，停用 UI 不能承诺清理旧文件。只需要一两项时优先独立模块，组合试用从短小无敏感信息的临时会话开始，不需连带启用目录变更或终端功能。作者报告的旧版网页用例可以当复测范围，不可替代本次实机结果。

#### 证据与依据

**依据 1 · 源码核查**：[packages/suite/package.json:48-62](https://github.com/Asuta/dsh-cdx-plus/blob/7bbfbf566ccdd6dfff79facc87bb117ae16313ae/packages/suite/package.json#L48-L62)

声明宿主客户端和 Node、DSH 门槛。

<details>
<summary>查看原文（15行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "inject": [
        "@deepseek-ai/dsh-client-ui-slots",
        "@deepseek-ai/dsh-client-ui-plugin-manager"
      ]
    }
  },
  "engines": {
    "node": "^22.19.0 || >=24",
    "dsh": ">=0.2.2-rc.2"
```

</details>

**依据 2 · 作者声明**：[packages/suite/README.md:13-40](https://github.com/Asuta/dsh-cdx-plus/blob/7bbfbf566ccdd6dfff79facc87bb117ae16313ae/packages/suite/README.md#L13-L40)

作者描述基线、独立开关、重复副本及模型费用。

<details>
<summary>查看原文（28行）</summary>

```text
## 安装 / Installation

版本 0.1.27，适配 DSH 0.2.2-rc.5。以下命令安装 npm 最新正式版；各版本进度见发行仓库的 RELEASE_STATUS.md。

Version 0.1.27 targets DSH 0.2.2-rc.5. Install the latest published npm version with the command below. See RELEASE_STATUS.md in the release repository for version-specific status.

从 0.1.6 起，合集及全部 22 个子插件允许 DSH `>=0.2.2-rc.2`，包含后续预发布版和正式版。实际验证基线仍为 0.2.2-rc.5；未来接口变化仍可能需要适配。安装 0.1.6 后才应用新的版本规则。

Starting with 0.1.6, the suite and all 22 plugins allow DSH `>=0.2.2-rc.2`, including later prereleases and stable versions. The verified baseline remains 0.2.2-rc.5; future API changes may still require fixes. Install 0.1.6 or later to apply the new range.

    dsh plugin --profile desktop add dsh-asuta-cdx-plus

安装后打开「插件 → DSH CDX Plus」，按需控制 22 项功能。合集提供状态概览、引用与侧边对话的联动提示，以及内置浏览器配置入口；其他参数仍在各功能原有的设置页。

Open Plugins → DSH CDX Plus to toggle components. The suite provides status, integration hints and an embedded-browser settings entry; other settings stay in each feature's own UI.

## 主要功能 / Highlights

- **引用与侧边对话 / Quotes and side chats**：选中文字批注，继承上下文讨论支线；隐藏历史仅影响显示。
- **工作树与环境 / Worktrees and environments**：Git 工作树、.worktreeinclude、多份环境、setup 脚本与可见终端命令。
- **代码审查 / Code review**：/review 范围选择、独立子代理、带优先级和文件位置的报告。
- **对话与界面 / Conversations and UI**：Git diff、历史编辑、会话移动、归档管理、侧栏整理、Mermaid 与内置浏览器等。

开关作用于当前 profile；部分组合功能需要相关组件同时启用。避免重复启用开发版和发行版的同一功能；DSH 提示需要重启时按提示操作。

Switches apply to the current profile. Some integrations require both components enabled. Avoid duplicate development and release copies of the same feature, and follow any restart prompt from DSH.

本合集本身不要求 Codex 账号；模型使用 DSH 的配置，服务凭据和费用由相应提供商决定。
```

</details>

**依据 3 · 作者声明**：[RELEASE_STATUS.md:3-9](https://github.com/Asuta/dsh-cdx-plus/blob/7bbfbf566ccdd6dfff79facc87bb117ae16313ae/RELEASE_STATUS.md#L3-L9)

本版作者发布、隔离网页及未替换桌面边界。

```text
## 0.1.27：全部发布（2026-12-01）

- 首次发布 Git 分支 0.1.0，合集更新至 0.1.27；其余 21 个子插件不变。
- Git 聚焦测试通过；在 DSH 0.2.2-rc.5 隔离网页版验证分支选择、搜索、检出和受限工作树的只读行为。
- 官方 npm：Git 分支 0.1.0 通过维护者安全验证完成首发，GitHub Actions Trusted Publishing 运行 46542335606 发布合集 0.1.27。23 个包通过下载与内容校验；全新的 DSH web profile 从官方源安装成功，配置及已安装版本确认包含全部 22 个子插件。
- npmmirror：先同步 Git 分支插件，再同步合集；两个目标版本均为 latest，实际下载的 tarball 与官方 npm 的 SHA-512 一致。
- 未替换桌面 profile。Git 分支插件后续通过 CI 发布前需要单独绑定 Trusted Publisher。
```

**依据 4 · 作者声明**：[README.md:81-98](https://github.com/Asuta/dsh-cdx-plus/blob/7bbfbf566ccdd6dfff79facc87bb117ae16313ae/README.md#L81-L98)

作者区分本地试用依赖包和 Electron 边界。

<details>
<summary>查看原文（18行）</summary>

```text
<details>
<summary>现在想试用：从发行源码生成本地合集</summary>

需要 Git、Node.js 24+（含 npm）及 DSH 0.2.2-rc.5。克隆本公开发行仓库，生成本地试用包：

    git clone https://github.com/Asuta/dsh-cdx-plus.git
    cd dsh-cdx-plus
    node scripts/pack.mjs --local-preview

脚本最后会输出一个全新的本地合集 .tgz 路径，同时准备它依赖的 22 个子包。这个目录需要保留；不能只把合集 .tgz 单独发给别人。

为避免影响正在使用的配置，先在新 PowerShell 窗口中设置独立数据目录，然后安装到测试 web profile：

    $env:DSH_HOME = Join-Path ([IO.Path]::GetTempPath()) ('dsh-cdx-plus-preview-' + [guid]::NewGuid().ToString('N'))
    dsh plugin --profile web add "<脚本最后输出的合集 .tgz 绝对路径>"
    dsh web

打开启动命令给出的本地地址并配置模型。关闭此 PowerShell 窗口即可结束这次环境变量设置；测试数据仍留在临时目录。浏览器控制功能需要 Electron 桌面宿主，不能在此网页版试用中完整验证。
```

</details>

**依据 5 · 源码核查**：[packages/suite/client.js:200-206](https://github.com/Asuta/dsh-cdx-plus/blob/7bbfbf566ccdd6dfff79facc87bb117ae16313ae/packages/suite/client.js#L200-L206)

组合缺失、设置分开、开关作用范围。

```text
        missing.length ? h("p", { role: "alert" }, (zh ? "未找到组件：" : "Missing components: ") + missing.map(item => item.title).join(", ")) : null,
        sideHint ? h("p", null, zh
          ? "侧边对话已关闭：引用和批注仍可使用，从引用打开侧边对话需要开启该组件。"
          : "Side chat is disabled. Quotes and annotations still work; opening a side chat from a quote requires that component.") : null,
        h("p", null, zh
          ? "功能参数保留在各自的设置入口。开关作用于当前 profile；是否需要重启以 DSH 的提示为准。"
          : "Feature options remain in their own settings. Switches affect this profile; follow DSH if a restart is required.")
```

#### 缺口

- 缺少本轮端到端安装、更新、停用和典型工作量数据。
  **影响**：不能保证整套硬件和版本适配或时间收益。
  **进一步探讨**：在兼容版本建立独立 profile，记录两项组合功能启停前后是否可用。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 如何验证对子包组合交接的错误更早发现？

**研究主题**：新假设与验证

#### 完整回答

可以验证一个轻量改动：在从引用发起侧边对话或从当前项目发起审查前，给出相关子插件和当前会话依赖是否准备好，并将结果绑定到本次操作。现有套件概览能发现缺行和关掉的组件，引用会在实际调用时提示接口缺失，审查会在调用时检查独立 provider。新确认应验证真实的可调用条件而非再显示一次已启用数字。

用独立 profile 对照被禁用、功能正在启动、父会话已切换和模型路由不可用四种情况，比较现状与新确认在错误归因、重试次数和正常操作延时的差别。如果真实调用已经能清楚说明每次失败且不造成额外重试，或预检查随会话变化频繁误报，改动不足以增加价值。

#### 证据与依据

**依据 1 · 源码核查**：[packages/suite/client.js:186-206](https://github.com/Asuta/dsh-cdx-plus/blob/7bbfbf566ccdd6dfff79facc87bb117ae16313ae/packages/suite/client.js#L186-L206)

概览按 Loader 行和启用状态显示缺失。

<details>
<summary>查看原文（21行）</summary>

```text
    function Overview({ subject }) {
      if (subject.kind !== "bundle" || subject.pkg.name !== suiteName) return null;
      const zh = (document.documentElement.lang || navigator.language || "en").startsWith("zh");
      const rows = new Map(subject.pkg.rows.map(row => [row.moduleName, row]));
      const enabled = features.filter(feature => rows.get(feature.name)?.enabled).length;
      const missing = features.filter(feature => !rows.has(feature.name));
      const quote = features.find(feature => feature.directory === "selection-quote");
      const side = features.find(feature => feature.directory === "sidebar-chat");
      const sideHint = rows.get(quote.name)?.enabled && !rows.get(side.name)?.enabled;
      return h("section", { "data-dsh-cdx-plus": "overview", style: { font: "inherit", lineHeight: 1.6 } },
        h("strong", null, "DSH CDX Plus"),
        h("p", { role: "status" }, zh
          ? `${enabled} / ${features.length} 项功能已启用。下方组件开关分别控制每个功能。`
          : `${enabled} / ${features.length} features enabled. Use the component switches below to control each feature.`),
        missing.length ? h("p", { role: "alert" }, (zh ? "未找到组件：" : "Missing components: ") + missing.map(item => item.title).join(", ")) : null,
        sideHint ? h("p", null, zh
          ? "侧边对话已关闭：引用和批注仍可使用，从引用打开侧边对话需要开启该组件。"
          : "Side chat is disabled. Quotes and annotations still work; opening a side chat from a quote requires that component.") : null,
        h("p", null, zh
          ? "功能参数保留在各自的设置入口。开关作用于当前 profile；是否需要重启以 DSH 的提示为准。"
          : "Feature options remain in their own settings. Switches affect this profile; follow DSH if a restart is required.")
```

</details>

**依据 2 · 源码核查**：[packages/selection-quote/src/ui.js:525-544](https://github.com/Asuta/dsh-cdx-plus/blob/7bbfbf566ccdd6dfff79facc87bb117ae16313ae/packages/selection-quote/src/ui.js#L525-L544)

实际引用操作已有接口及失败提示。

<details>
<summary>查看原文（20行）</summary>

```text
function openSideChat() {
  if (pending === null) return false
  const api = typeof window === 'undefined' ? null : window.__dshSidebarChat
  if (api === null || api === undefined || typeof api.open !== 'function') {
    toast(label('sideChatMissing'))
    return false
  }
  // Side chat inserts the reference into its own composer. Ensure the codec
  // exists before handing it over, just as insertQuote does for the main chat.
  if (!ensureSource()) {
    toast(label('failed'))
    return false
  }
  const target = pending
  hideBar()
  const note = createNote(target.sessionId, target.text, '', target.code, target.source, target.range)
  Promise.resolve(api.open({ parentSessionId: target.sessionId, reference: noteAttachment(note), mode: 'new' })).catch(() => {
    noteRanges.delete(note.id)
    toast(label('sideChatFailed'))
  })
```

</details>

**依据 3 · 源码核查**：[packages/codex-review/lib/runtime.js:37-46](https://github.com/Asuta/dsh-cdx-plus/blob/7bbfbf566ccdd6dfff79facc87bb117ae16313ae/packages/codex-review/lib/runtime.js#L37-L46)

实际调用才检查工作目录和独立审查提供器。

<details>
<summary>查看原文（10行）</summary>

```text
export async function runReview(ctx, parent, target, signal, options = {}) {
  const id = randomUUID()
  let activation
  let aborted = false
  try {
    const cwd = ctx.workingDirectory.get(parent.session)
    if (!cwd) throw new Error('当前对话没有工作目录。')
    const provider = ctx.subagents.getProvider('spawn')
    if (!provider || provider.inheritsParentContext !== false) throw new Error('独立上下文的原生 spawn 子代理不可用。')
    const prompt = await reviewPrompt(target, cwd, signal)
```

</details>

#### 缺口

- 没有真实用户误操作和配置故障的观察数据。
  **影响**：无法预设检查更早就一定省时。
  **进一步探讨**：用可丢弃 profile 重放固定场景并记录错误定位。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
