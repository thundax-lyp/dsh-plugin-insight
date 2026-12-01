# DSH Graph Host

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[2526ba1](https://github.com/miuzel/dsh-graph/tree/2526ba1fc47d9d2abaf00df0bf3234305dcec2cd/dsh-graph-host)

<!-- BEGIN META -->
[![GitHub ★ 28](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=28&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/miuzel/dsh-graph) [![npm 30d 3,147](https://img.shields.io/static/v1?label=npm+30d&message=3%2C147&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-graph) [![最新发布 2026-11-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-graph)
<!-- END META -->

> **功能**：在 DSH 中管理目标图、验收条件与执行状态，并在会话内提供看板。

> **亮点**：[Q01](#research-q01) 对需要可追踪验收的多会话任务，宿主注册主管指南和目标图工具，实际工具调用转给各自的执行实现。 状态对照与人工文档的基线不变：判断是否少查一次会话，且验收制品仍能回读。不能依据任务数或工具数量推断节时。

> **主要限制**：[Q02](#research-q02) 尚无实际分发字节、相同宿主兼容或设置迁移成本。 [Q03](#research-q03) 当状态不明时，原入口及实际事件需独立回查。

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
  - [Q01 · 看板和目标工具怎样接入 DSH？](#detail-section-11)
  - [Q02 · 组件固定源码能否直接作为发布制品？](#detail-section-12)
  - [Q03 · 主管控制如何处理重试和过期视图？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：多个角色协作时需要让验收项、执行状态和主管判断在同一工作区可见。

用文档维护目标和验收项，再手工对照会话。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 目标看板 | 读项目状态 | 按工作区绑定 |
| 主管控制 | 管理状态流转 | 校验主管和修订 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH | 必要 | 装载工具和槽位 | 看板不可用 |
| 构建制品 | 必要 | 提供 core 和浏览器 bundle | 源码目录直接入口不足 |
| 主管会话 | 控制必要 | 授权控制 | 失败会返回标识 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 读取 | 选择并核对工作区 | 看板对应会话 |
| 推进 | 按验收条件推进目标 | 冲突时刷新 |
| 确认 | 主管核对实际制品 | 未完成时退回 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 宿主和包 | 核对兼容性与工作区 | 未计时 |
| 持续 | 模型和本地状态 | 维护验收项 | 未测 |
| 恢复 | 工作区快照 | 人工确认冲突及重复动作 | 待测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 交付追溯 | 存在验收图及会话视图 | 实用效果未测 |
| 控制一致性 | 实现幂等及版本检查 | 端到端未知 |

> **思考**：[Q02](#research-q02) 尚无实际分发字节、相同宿主兼容或设置迁移成本。 [Q03](#research-q03) 当状态不明时，原入口及实际事件需独立回查。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 对需要可追踪验收的多会话任务，宿主注册主管指南和目标图工具，实际工具调用转给各自的执行实现。 状态对照与人工文档的基线不变：判断是否少查一次会话，且验收制品仍能回读。不能依据任务数或工具数量推断节时。

[Q02](#research-q02) [Q03](#research-q03) 实际工程边界在源码定义的状态、权限和收尾分支；不能依据进入分支推断最终交付。尚未验证并发、断线重试和重启后的状态与事件。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 尚无实际分发字节、相同宿主兼容或设置迁移成本。 [Q03](#research-q03) 当状态不明时，原入口及实际事件需独立回查。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 以当前工作区和主管身份为判据，试用仅覆盖合成目标及可解释的控制回执。看板和工具读数不一致时暂停操作，先刷新实际状态并回查原始制品。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

[Q01](#research-q01) 宿主工具和会话看板共用目标图场景。 静态核查，无宿主、延迟或实际构建证据。

- 已检查：作者 README、包清单、源码路径 dsh-graph-host/index.js、dsh-graph-host/lib/client/plugin.js、dsh-graph-host/package.json、scripts/pack-packages.mjs 及固定范围 inventory；组件：dsh-graph-host。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：只研究 dsh-graph-host，打包脚本作为跨目录依赖。
- 下一步：未运行目标代码、真实宿主或外部服务。仅在批准的合成环境重放已确认的暂停回执、过期修订和主管更换，比较 revision 与实际事件。

**分析版本**

- **仓库**：[miuzel/dsh-graph](https://github.com/miuzel/dsh-graph)
- **版本号**：1.1.0（[固定提交 2526ba1](https://github.com/miuzel/dsh-graph/tree/2526ba1fc47d9d2abaf00df0bf3234305dcec2cd)）
- **版本日期**：2026-11-30（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 在界面同时展示提交修订、主管与工作区和返回状态，可降低超时后二次推进。用两份旧快照和一次正常暂停做对照：记录实际 revision、事件数及主管切换后的请求结局；若仍能误推进，或增加核对时间而未减少冲突，保留手工验收及原会话。

未运行目标代码、真实宿主或外部服务。仅在批准的合成环境重放已确认的暂停回执、过期修订和主管更换，比较 revision 与实际事件。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 31 | 33009 | 26472 | 5820 | — |
| .md | source | 19 | 638 | — | — | 11080 |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/miuzel/dsh-graph/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=1&color=737b86&logo=github)](https://github.com/miuzel/dsh-graph/issues?q=is%3Aissue+created%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z) [![近30天关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/miuzel/dsh-graph/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z)



统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：确认子包的 DSH 挂载、实际制品边界和目标状态交互。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 看板和目标工具怎样接入 DSH？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

对需要可追踪验收的多会话任务，宿主注册主管指南和目标图工具，实际工具调用转给各自的执行实现。Web 端用当前 conversation.view 注册看板，并在标题动作区提供主管标识。和在文档里手工维护列表相比，增量是会话中同时能查任务结构并操作对应工具。设置和侧栏能力的接线有独立降级，且技能注册失败被捕获；因此某个面板或图标显示不能证明技能登记、任务刷新或主管身份都已成功。验收应同时比对同一工作区的实际工具返回、看板中的任务和操作前后的状态。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-graph-host/index.js:12104-12124](https://github.com/miuzel/dsh-graph/blob/2526ba1fc47d9d2abaf00df0bf3234305dcec2cd/dsh-graph-host/index.js#L12104-L12124)

实际技能和工具登记。

<details>
<summary>查看原文（21行）</summary>

```text
      try {
        const unreg = skills.register({
          name: 'dsh-graph',
          description: lang === "en" ? 'dsh-graph goal board: manage goals, criteria, cards, execution' : 'dsh-graph 目标看板：用 graph_* 工具管理目标/判据/卡片/执行',
          source: 'dsh-graph-host',
          content: localizedPrompt("usage", lang),
        });
        if (typeof unreg === "function") unregisterSkills.push(unreg);
      } catch { /* 静默 */ }
    };
    registerGraphSkills();

    const toolLanguage = resolvePromptLanguage(readGraphSettings().promptLanguage, ctx);
    const disposers = tools.map((t) =>
      ctx.tools.register({
        ...t.def,
        description: sT(`tool.${t.def.name}`, toolLanguage),
        output: objOut,
        execute: (args, exec) => t.run(args, exec),
      }),
    );
```

</details>

**依据 2 · 源码核查**：[dsh-graph-host/lib/client/plugin.js:340-350](https://github.com/miuzel/dsh-graph/blob/2526ba1fc47d9d2abaf00df0bf3234305dcec2cd/dsh-graph-host/lib/client/plugin.js#L340-L350)

浏览器插槽。

<details>
<summary>查看原文（11行）</summary>

```text
        ctx.slots.inject("conversation.view", () =>
          ctx.slots.register(
            {
              name: "conversation.view",
              id: "dsh-graph-kanban",
              order: 80,
              // g-230：locale-following thunk——resolveSlotLabel 对 function 求值，切语言时重算
              label: () => dgT("board.title"),
            },
            (props) => h(KanbanView, props),
          ),
```

</details>

#### 缺口

- 缺真实 DSH 环境的工具、面板与权限联验，无法确认可见性和状态一致。
  **影响**：实际采用只能限定到有原生退路、可独立核对的授权环境。
  **进一步探讨**：在两个可弃工作区各建一项验收，核对工具状态、面板和主管标识。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 组件固定源码能否直接作为发布制品？

**研究主题**：依赖、兼容与流程、工程质量与复用、效果与总成本

#### 完整回答

包声明宿主和浏览器导出，打包清单还分别约束随附入口、提示材料和补丁；源码目录和已构建包的可见入口不同。宿主数据读写优先取会话目录，再退到宿主策略中的 workspaceRoot；没有这些条件不能把工作进程的当前目录当数据目录。显式绝对配置根是单独例外，不继承会话路径。首次成本是核对包内资产、宿主与工作区绑定；日常需维护验收项、保留状态并看冲突；故障后需要查实际任务结果和图状态。未检查发布包、模型花费或人工耗时，不能保证低成本。若工作区身份无法确认，应保留原任务文档而不靠看板更新。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-graph-host/package.json:8-17](https://github.com/miuzel/dsh-graph/blob/2526ba1fc47d9d2abaf00df0bf3234305dcec2cd/dsh-graph-host/package.json#L8-L17)

导出协议。

<details>
<summary>查看原文（10行）</summary>

```text
  "main": "index.js",
  "bin": {
    "goal-graph": "./bin/goal-graph.mjs"
  },
  "exports": {
    ".": "./index.js",
    "./client": "./lib/client.js",
    "./cordis.patch.yml": "./cordis.patch.yml",
    "./package.json": "./package.json"
  },
```

</details>

**依据 2 · 源码核查**：[scripts/pack-packages.mjs:129-138](https://github.com/miuzel/dsh-graph/blob/2526ba1fc47d9d2abaf00df0bf3234305dcec2cd/scripts/pack-packages.mjs#L129-L138)

打包所需文件。

<details>
<summary>查看原文（10行）</summary>

```text
  return {
    "dsh-graph": {
      entries: ["index.js", "lib/client.js", "lib/server-i18n.js"],
      // index.js 静态 import ./core/{ops,care,root,events}.js；宿主另读 lib/client.js。
      assets: ["prompts", "diagrams", "icon.svg", "cordis.patch.yml"],
    },
    "goal-graph-cli": {
      entries: ["bin/goal-graph.mjs", "core/cli/main.js"],
      // 携带 core/ ⇒ 必须带 prompts/（运行期现读）。cli 不读 diagrams/client。
      assets: ["prompts", "lib/client.js", "lib/client.css", "lib/standalone.js", "diagrams"],
```

</details>

**依据 3 · 源码核查**：[dsh-graph-host/index.js:6670-6684](https://github.com/miuzel/dsh-graph/blob/2526ba1fc47d9d2abaf00df0bf3234305dcec2cd/dsh-graph-host/index.js#L6670-L6684)

工作区来源。

<details>
<summary>查看原文（15行）</summary>

```text
export function apply(ctx, config) {
  // g-112：统一 root 解析 = resolve(workspaceRoot, config?.root ?? ".dsh-graph")
  // g-149 修复：apply 级别的 root 仅用于日志和 marker 自测——不调用 init()。
  // 无明确 workspace 的 apply 路径（process.cwd() 基准）不得创建骨架，
  // 避免在 package 子目录、子 Agent cwd 等非项目根意外 init。
  // 所有实际数据读写通过 rootFor(ex) / rootForReq(req, body) 走，
  // 它们有明确 session cwd 或 GUI request workspace 才 init。
  const root = resolveRoot(config); // 仅日志/marker 用
  // g-113 会话 workspace 跟随：session.header.cwd 优先（工具调用所在会话），
  // 缺失时兜底 sandboxPolicy.workspaceRoot（部署级 workspace 根）。
  // g-149 修复：不再兜底 process.cwd()——无明确 workspace 时返回 null，
  // 由 rootFor/rootForMeta 抛错，避免在服务进程 cwd 下意外 init .dsh-graph。
  // 绝对 config.root 时跳过 workspace 要求（root 完全由配置决定）。
  const isAbsoluteConfig = !!(config?.root && isAbsolute(config.root));
  const sessionWorkspace = (ex) => ex?.agent?.session?.header?.cwd ?? ctx.get?.("sandboxPolicy")?.workspaceRoot ?? null;
```

</details>

#### 缺口

- 尚无实际分发字节、相同宿主兼容或设置迁移成本。
  **影响**：实际采用只能限定到有原生退路、可独立核对的授权环境。
  **进一步探讨**：将固定提交的打包清单与实际发布包比对，并回查两个项目的数据路径。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 主管控制如何处理重试和过期视图？

**研究主题**：缺陷与关键质疑、新假设与验证、采用判断

#### 完整回答

主管控制先要求可解析工作区和当前活跃主管，再区分同一控制请求及当前目标状态。重复暂停或恢复若已经到达目标状态，可以在版本比较前返回；重置重试需要请求标识，标识重复且动作不一致会产生冲突。对仍需改变状态的请求，提交过期修订时拒绝。版本字段在这一路是可选条件，所以不能外推所有提交都有防陈旧保护，也不能从本地幂等推断重启或跨实例恰好一次。待验证假设是在界面同时展示提交修订、主管与工作区和返回状态，可降低超时后二次推进。用两份旧快照和一次正常暂停做对照：记录实际 revision、事件数及主管切换后的请求结局；若仍能误推进，或增加核对时间而未减少冲突，保留手工验收及原会话。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-graph-host/index.js:4494-4516](https://github.com/miuzel/dsh-graph/blob/2526ba1fc47d9d2abaf00df0bf3234305dcec2cd/dsh-graph-host/index.js#L4494-L4516)

检查身份、幂等和 revision。

<details>
<summary>查看原文（23行）</summary>

```text
    if (!sup.sid || !sup.live) return { ok: false, code: "no_live_supervisor" };
    if (entry.supervisorId !== sup.sid) return { ok: false, code: "identity_changed" };
    // g-506 返工 B14：同一次 HTTP 重试必须先按 requestId 识别，再校验 expectedRevision；
    // 否则第一次 reset 已递增 revision，带原 revision 的网络重试会被误判 409。
    const requestId = typeof opts.requestId === "string" && opts.requestId.trim()
      ? opts.requestId.trim().slice(0, 100) : null;
    if (requestId !== null && entry.group.lastControlRequestId === requestId) {
      if (action !== "reset" || entry.group.lastControlAction !== "reset") {
        return { ok: false, code: "request_conflict" };
      }
      return { ok: true, idempotent: true, status: statusFor(root) };
    }
    // pause/resume 的目标状态已达成 ⇒ 同一次网络重试（携带旧 expectedRevision）也应幂等；
    // 无副作用，不应以 revision 过期误报 409。reset 仍必须靠 requestId 识别重放。
    if (action === "pause" && entry.group.paused === true) {
      return { ok: true, idempotent: true, status: statusFor(root) };
    }
    if (action === "resume" && entry.group.paused !== true) {
      return { ok: true, idempotent: true, status: statusFor(root) };
    }
    if (typeof opts.expectedRevision === "number" && opts.expectedRevision !== entry.group.revision) {
      return { ok: false, code: "revision_conflict", revision: entry.group.revision };
    }
```

</details>

#### 缺口

- 尚未验证并发、断线重试和重启后的状态与事件。
  **影响**：实际采用只能限定到有原生退路、可独立核对的授权环境。
  **进一步探讨**：仅在批准的合成环境重放已确认的暂停回执、过期修订和主管更换，比较 revision 与实际事件。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
