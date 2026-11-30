# Hindsight Coding Agents

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[c828c7e](https://github.com/vectorize-io/hindsight/tree/c828c7e41527d0c4916cac0ba2b56334fed4a79d/hindsight-integrations/coding-agents)

<!-- BEGIN META -->
[![GitHub ★ 64,139](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=64%2C139&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/vectorize-io/hindsight) [![npm 30d 147,875](https://img.shields.io/static/v1?label=npm+30d&message=147%2C875&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@vectorize-io/hindsight-coding-agents) [![最新发布 2026-11-19](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-19&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@vectorize-io/hindsight-coding-agents)
<!-- END META -->

> **功能**：把 Hindsight 项目记忆接入 DeepSeek Harness，按工作区召回工程决策，并可自动写回会话。

> **亮点**：把项目页查询、工作区绑定及生命周期写回接到同一 DSH 宿主。服务恢复后，后续成功写回可从宿主存储重新读取部分失败会话，无须操作者逐个找回。[Q02](#research-q02) [Q04](#research-q04)

> **主要限制**：会话正文和工具中的部分文字可能进入远端。重放按旧记忆库配置恢复，无法重新判断原路径覆盖。应先核实写入范围与撤权后的遗留队列。[Q03](#research-q03) [Q04](#research-q04)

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
  - [Q01 · 哪种工程交接适合接入这个记忆层？](#detail-section-11)
  - [Q02 · DSH 如何装载、按工作区绑定记忆库并把资料送给模型？](#detail-section-12)
  - [Q03 · 冷启动、bank 配置与保留策略怎样限制进入远端的数据？](#detail-section-13)
  - [Q04 · 会话什么时候被写回，失败时如何重放，能证明到哪一步？](#detail-section-14)
  - [Q05 · 怎样在授权的仓库试用并核实退出成本？](#detail-section-15)
  - [Q06 · 有出处的验证方法会降低跨会话复核成本吗？](#detail-section-16)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：经批准的 DSH 软件项目可在新会话重新找回旧决策和验证方法，接手时再回到仓库证据核对。[Q01](#research-q01)

手工交接靠仓库文档、提交和工单，来源明确但需要逐项查找。Hindsight 可送来候选线索，正式工程依据仍由团队维护。[Q01](#research-q01)

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 按工作区召回 | 给新用户步提供项目资料 | 会话能绑定获准记忆库且服务响应 |
| 列页与读页 | 定位持续整理的项目知识 | 宿主提供工具注册表且记忆服务可达 |
| 反思查询 | 回顾旧决策及其原因 | 答案需回到原材料验证 |
| 记录文档 | 按配置保留批准的项目说明 | 有权将内容交给该服务 |
| 回合写回与恢复 | 记录当前会话及部分失败写回 | 依赖会话存储、既有配置及时间窗口 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 可加载包的 DSH、agents 服务 | 是 | 连接代理事件 | 无法接入该生命周期 |
| 有权限的 Hindsight 服务、项目 bank | 是 | 读取候选与保存授权内容 | 不做真实项目试用 |
| tools 与 sessionPersistence | 各自可选 | 工具注册与失败会话恢复 | 相应能力缺失，基本事件可独立接入 |
| 允许保存的示例对话与工作区 | 试用必需 | 限定数据来源 | 只做静态审查 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 管理者登记批准项目和独立 bank | 明确服务地址、权限、数据范围及退出 |
| 运行 | 开发者在测试配置用合成任务触发新步及结束 | 从实际该项目确认召回和已发内容 |
| 检查 | 另一位开发者回查决策与验证方法 | 证据可复核，异常写回能对账 |
| 退出 | 管理者停用测试配置并核对远端状态 | 主流程回初始状态，未完成或已有资料可盘点 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 配置服务和准备环境，费用未测 | 映射 bank、权限和批准路径 | 使用公开测试资料 |
| 持续 | 抽取、检索、模型输入与存储未测 | 回查来源、读写与错误状态 | 以完成一次可验证交接为单位 |
| 失败恢复 | 迁移或重试资源未测 | 检查队列、停止配置、处理远端数据 | 退出需要主客两侧确认 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 旧决策线索 | 按实际 DSH 会话查找页和准备注入 | 新问题是否找到准确来源 |
| 失败回补 | 读宿主过往记录并复用游标 | 重启及远端限流时的实际成功率 |
| 退出 | 配置可停用且查询受 bank 设置影响 | 现有远端数据删除或保留状态 |

> **思考**：会话正文和工具中的部分文字可能进入远端。重放按旧记忆库配置恢复，无法重新判断原路径覆盖。应先核实写入范围与撤权后的遗留队列。[Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把项目页查询、工作区绑定及生命周期写回接到同一 DSH 宿主。服务恢复后，后续成功写回可从宿主存储重新读取部分失败会话，无须操作者逐个找回。[Q02](#research-q02) [Q04](#research-q04)

正常写回根据当前会话指纹判断变化。恢复使用宿主只读会话句柄和原游标，重放仍受时间、配置及服务状态约束。[Q04](#research-q04)

<a id="detail-section-5"></a>

### 1.4 主要限制

会话正文和工具中的部分文字可能进入远端。重放按旧记忆库配置恢复，无法重新判断原路径覆盖。应先核实写入范围与撤权后的遗留队列。[Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q05](#research-q05) 用公开样例和明确批准的单个项目试用。先查有效 bank 和允许写入的内容，再看接手人能否回到原出处。实际范围或退出状态对不上时停用试用配置。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持按工作区注入、工具和受限的异步补偿。真实宿主的授权作用域、远端抽取结果和交接收益仍缺本轮验证。

- 已检查：作者 README、包清单、源码路径 hindsight-integrations/coding-agents/src/core/page-tools.ts、hindsight-integrations/coding-agents/src/core/runtime.ts、hindsight-integrations/coding-agents/package.json、hindsight-integrations/coding-agents/cordis.patch.yml、hindsight-integrations/coding-agents/src/dsh.ts、hindsight-integrations/coding-agents/src/core/host-client.ts、hindsight-integrations/coding-agents/src/core/session-start.ts、hindsight-integrations/coding-agents/src/core/config.ts、hindsight-integrations/coding-agents/src/core/transcript-dsh.ts、hindsight-integrations/coding-agents/src/core/transcript-util.ts、hindsight-integrations/coding-agents/src/core/retain-hook.ts、hindsight-integrations/coding-agents/src/core/retain-cursor.ts、hindsight-integrations/coding-agents/README.md 及固定范围 inventory；组件：hindsight-integrations/coding-agents。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：静态对照适配器与共享内核，核对 Git 固定提交、旧稿与关键端点差异。未独立核查发布归档和跨会话、服务端抽取执行或多项目权限隔离。
- 下一步：以同一仓库的公开样例构造连续和故障后重开的会话。核查已注入材料的路径、成功回执和远端可读取结果，检验撤权及退出行为。[Q04](#research-q04) [Q06](#research-q06)

**分析版本**

- **仓库**：[vectorize-io/hindsight](https://github.com/vectorize-io/hindsight)
- **版本号**：0.9.0（[固定提交 c828c7e](https://github.com/vectorize-io/hindsight/tree/c828c7e41527d0c4916cac0ba2b56334fed4a79d)）
- **版本日期**：2026-11-28（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

给允许保留的工程决策带上可复用验证方法和固定出处，再用同任务对照复核准确率。若只增加模型信任或治理负担，就保留人工查证流程。[Q06](#research-q06)

以同一仓库的公开样例构造连续和故障后重开的会话。核查已注入材料的路径、成功回执和远端可读取结果，检验撤权及退出行为。[Q04](#research-q04) [Q06](#research-q06)

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 1 | 13 | 1 | 12 | — |
| .md | source | 5 | 2301 | — | — | 24004 |
| .mjs | source | 1 | 157 | 103 | 45 | — |
| .ts | source | 138 | 24119 | 15245 | 7777 | — |
| .ts | test | 91 | 29097 | 24450 | 2481 | — |

</details>

**活跃度**

[![Issue 未关闭 165](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=165&color=737b86&logo=github)](https://github.com/vectorize-io/hindsight/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 426](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=426&color=737b86&logo=github)](https://github.com/vectorize-io/hindsight/issues?q=is%3Aissue+created%3A2026-10-31T07%3A40%3A10.738Z..2026-11-30T07%3A40%3A10.738Z) [![近30天关闭 417](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=417&color=737b86&logo=github)](https://github.com/vectorize-io/hindsight/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-10-31T07%3A40%3A10.738Z..2026-11-30T07%3A40%3A10.738Z)



统计日期：2026-11-30。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：团队在授权的单个 DSH 项目中，能否让可核验的工程决策在新会话中复用，同时知道哪些内容会写给记忆服务、失败如何补偿，以及怎样退出？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 哪种工程交接适合接入这个记忆层？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

适合在同一批准项目中多次开启 DSH 会话，需要找回为什么选择某种实现、如何验证以及有哪些适用范围的开发团队。手工基线是让下一位开发者从项目文档、提交和工单复原决策。Hindsight 可在新会话预带页目录，并按编号读页或问服务端关联的旧决策。同项目里能找回一条此前的选择及其验证方法，并让接手人用当前源码或原记录重走证据链，才算成功。接口本身不保证页新鲜或检索到的答案准确；最新的仓库规则和提交仍由团队维护。

#### 证据与依据

**依据 1 · 源码核查**：[hindsight-integrations/coding-agents/src/core/page-tools.ts:257-297](https://github.com/vectorize-io/hindsight/blob/c828c7e41527d0c4916cac0ba2b56334fed4a79d/hindsight-integrations/coding-agents/src/core/page-tools.ts#L257-L297)

列页、按编号读取以及服务端 reflect 分开提供。

<details>
<summary>查看原文（41行）</summary>

```text
      name: "hindsight_list_pages",
      description:
        "List this project's Hindsight pages — curated, continuously-updated " +
        "summaries of the project's durable knowledge (architecture, components, conventions, key " +
        "decisions, and in-flight initiatives). Returns each page's id, title, and a one-line " +
        "description of what it covers. Call this at the start of any non-trivial task, and again " +
        "periodically in long sessions, to see what the project already knows before you read code " +
        "or ask the user. The list changes as work is captured, so re-check it occasionally.",
      inputSchema: {},
      annotations: READ_ONLY_ANNOTATIONS,
      handler: guarded(async () => client.listPages()),
    },
    {
      name: "hindsight_read_page",
      description:
        "Read the full content of one page by its id (from " +
        "hindsight_list_pages). Call this whenever a listed page is relevant to what " +
        "you're about to do — e.g. read Conventions before writing new code, Component map before " +
        "changing a subsystem, or an initiative's page before continuing that feature. A page may " +
        "contain [[page:<id>]] links to related pages; follow one by calling this tool again with " +
        "that id. Prefer reading a page over re-deriving the same understanding from source.",
      inputSchema: { page_id: z.string() },
      annotations: READ_ONLY_ANNOTATIONS,
      handler: guarded(async ({ page_id }) => client.getPage(page_id)),
    },
    {
      name: "hindsight_reflect",
      description:
        "Deep memory reasoning: an agentic synthesis over this project's FULL memory (git " +
        "decisions, past sessions, ingested knowledge) that answers WHY questions — the past " +
        "decision and exact rule/values that explain a behavior, bug, or convention. Slower than " +
        "hindsight_search_pages (several seconds): reach for it when pages are too " +
        "shallow and you need the root cause or the decided literals. When the answer informs " +
        'your reply, credit it visibly with a blockquote header: "> 🧠 **From Hindsight memory** — <summary>".',
      inputSchema: { query: z.string().describe("the question to reason over memory about") },
      annotations: READ_ONLY_ANNOTATIONS,
      handler: guarded(async ({ query }: { query: string }) =>
        client.reflect(query, {
          budget: opts.reflectBudget ?? "high",
          timeoutMs: opts.reflectTimeoutMs ?? DEFAULT_REFLECT_TOOL_TIMEOUT_MS,
        })
```

</details>

**依据 2 · 源码核查**：[hindsight-integrations/coding-agents/src/core/runtime.ts:230-250](https://github.com/vectorize-io/hindsight/blob/c828c7e41527d0c4916cac0ba2b56334fed4a79d/hindsight-integrations/coding-agents/src/core/runtime.ts#L230-L250)

新会话的页前言来自该次输出，另可加载固定会话资料。

<details>
<summary>查看原文（21行）</summary>

```text
    const output = await buildHookOutput({
      harness: this.harness,
      prompt,
      cfg: this.cfg,
      client: this.client,
      cacheFile,
      preambleOnFirstTurn: true,
    });

    const blocks: string[] = [];
    // The SessionStart-equivalent preamble, injected once on the first turn (later turns get the
    // periodic refresh below). Built HERE, from this session's own roster, rather than reused from
    // plugin load: that one is a process-lifetime snapshot, so a host started before the pages
    // existed told every later session "No pages yet" while the same turn's memory block
    // listed pages by id (#4607).
    if (turns === 1) {
      blocks.push(buildPagesPreamble(output.pages, toolGuideOpts(this.cfg)));
      const pinned = await loadSessionContext(this.client, this.cfg.sessionContext, this.harness);
      if (pinned) blocks.push(pinned);
    }
    if (output.context) blocks.push(output.context);
```

</details>

#### 缺口

- 未见同项目与人工交接的错误率、工时数据。
  **影响**：无法量化哪类团队收益超过数据治理。
  **进一步探讨**：固定仓库版本和模型，对照同一项决策回忆与复核。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · DSH 如何装载、按工作区绑定记忆库并把资料送给模型？

**研究主题**：功能与机制、依赖、兼容与流程

#### 完整回答

清单暴露 /dsh 出口，补丁装载对应的 Cordis 模块。模块要求 agents，订阅会话开始、新步、回合停止和处置。正常带会话的调用通过会话头的工作区解析配置和 bank，解析不到明确 bank 或禁用时停止。子代理不另行写入或召回。只有新用户文本和能够进入的新步运行共享召回，临时工具续步不重复执行。首轮页目录来自会话本身，新块与上次相同则不再注入。工具注册表可选，真正执行时按 agent 所在工作区绑 bank。无 agent 的工具调用可退回注册模板，这是不同的调用边界。挂载模板会尝试启动目录以及配置中显式的路径，避免启动目录未获准时让所有已批准目录都没有工具。

#### 证据与依据

**依据 1 · 源码核查**：[hindsight-integrations/coding-agents/package.json:54-77](https://github.com/vectorize-io/hindsight/blob/c828c7e41527d0c4916cac0ba2b56334fed4a79d/hindsight-integrations/coding-agents/package.json#L54-L77)

npm 出口和 DSH bundle 元数据。

<details>
<summary>查看原文（24行）</summary>

```text
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "default": "./dist/index.js"
    },
    "./server": "./index.js",
    "./dsh": "./dist/dsh.js",
    "./cordis.patch.yml": "./cordis.patch.yml",
    "./package.json": "./package.json",
    "./dist/*": "./dist/*"
  },
  "files": [
    "skill",
    "dist",
    "index.js",
    "cordis.patch.yml",
    "plugin.json",
    "hooks"
  ],
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    }
  },
```

</details>

**依据 2 · 源码核查**：[hindsight-integrations/coding-agents/cordis.patch.yml:16-18](https://github.com/vectorize-io/hindsight/blob/c828c7e41527d0c4916cac0ba2b56334fed4a79d/hindsight-integrations/coding-agents/cordis.patch.yml#L16-L18)

Cordis 配置装载 /dsh。

```text
- insert:
    - id: hindsight
      name: "@vectorize-io/hindsight-coding-agents/dsh"
```

**依据 3 · 源码核查**：[hindsight-integrations/coding-agents/src/dsh.ts:207-239](https://github.com/vectorize-io/hindsight/blob/c828c7e41527d0c4916cac0ba2b56334fed4a79d/hindsight-integrations/coding-agents/src/dsh.ts#L207-L239)

按会话目录解析 bank 与配置，绑定工作区内核。

<details>
<summary>查看原文（33行）</summary>

```text
function workspaceRoot(agent: DshAgent): string {
  return agent.session.header.cwd || process.cwd();
}

/**
 * The memory runtime for one workspace root, built on first use.
 *
 * Bank derivation and the per-bank opt-out live here rather than in `apply`, because the plugin
 * loads before any session exists and the process may end up serving several unrelated
 * repositories. Building one has NO side effect: the seed is started by `ensureSeeded` when a
 * session actually opens, so merely registering the tools never seeds the launch directory.
 */
function workspaceFor(root: string): Workspace | undefined {
  const cached = workspaces.get(root);
  if (cached !== undefined) return cached ?? undefined;

  // One shared builder for every long-lived host (core/host-client.ts): the global switch, the
  // per-bank opt-out and `optInOnly` all land in `cfg.disabled`.
  const { cfg, bankId, client } = resolveHostMemory(HARNESS, root);
  if (cfg.disabled) {
    workspaces.set(root, null); // inert: same agent, no memory (baseline parity)
    return undefined;
  }
  // The 5th argument is this host's whole reason for existing here: RuntimeCore binds the
  // page tools (and retain stamps) to the workspace it is given, and dsh's process cwd is the
  // launch directory, routinely a different repository from the session's.
  const core = new RuntimeCore(client, bankId, cfg, HARNESS, root);
  // The write-back path reads the log back off the live agent — dsh keeps the whole session in
  // memory, so unlike opencode there is nothing to refetch over HTTP.
  core.setTranscriptSource(async (sessionId) => {
    const agent = liveAgents.get(sessionId);
    return agent ? readDshEvents(ownEvents(agent.session)) : [];
  });
```

</details>

**依据 4 · 源码核查**：[hindsight-integrations/coding-agents/src/dsh.ts:259-265](https://github.com/vectorize-io/hindsight/blob/c828c7e41527d0c4916cac0ba2b56334fed4a79d/hindsight-integrations/coding-agents/src/dsh.ts#L259-L265)

子代理退出。

```text
function workspaceForAgent(agent: DshAgent): Workspace | undefined {
  // A subagent session is a child of a conversation we already track: injecting into it would pay
  // for a second recall per delegation, and retaining it would file a fragment of a session that
  // the parent already stores in full.
  if (agent.session.header.origin === "subagent") return undefined;
  return workspaceFor(workspaceRoot(agent));
}
```

**依据 5 · 源码核查**：[hindsight-integrations/coding-agents/src/core/host-client.ts:32-49](https://github.com/vectorize-io/hindsight/blob/c828c7e41527d0c4916cac0ba2b56334fed4a79d/hindsight-integrations/coding-agents/src/core/host-client.ts#L32-L49)

全局禁用、不可辨识仓库和项目作用域处理。

<details>
<summary>查看原文（18行）</summary>

```text
export function resolveHostConfig(
  harness: string,
  directory: string
): { cfg: Config; bankId: string; project?: string } {
  const cfg0 = loadConfig({ harness });
  // A globally disabled plugin stops HERE, before bank derivation: `disabled` exists to be a
  // zero-overhead baseline — the same agent with no memory — not merely a silent one. Callers
  // return early on `cfg.disabled`, so the empty bank id never reaches a request.
  if (cfg0.disabled) return { cfg: cfg0, bankId: "" };
  const bankId = deriveBankIdOrSkip(cfg0, directory, harness);
  // An unidentifiable repository takes the same exit: no bank id is safer than a guessed one, and
  // `disabled` is the signal every caller already handles (#3950).
  if (bankId === null) return { cfg: { ...cfg0, disabled: true }, bankId: "" };
  const resolved = applyBankConfig(cfg0, bankId, directory);
  // The repository the bank is ABOUT, for page scoping — the same rule as deepen.ts: only a bank
  // that is this repo's, not one a `banks.<id>.bank` rename points several repos at (#4490).
  const project = resolved.bankId === bankId ? bankProjectName(resolved.cfg, directory) : undefined;
  return { ...resolved, project };
```

</details>

**依据 6 · 源码核查**：[hindsight-integrations/coding-agents/src/dsh.ts:339-368](https://github.com/vectorize-io/hindsight/blob/c828c7e41527d0c4916cac0ba2b56334fed4a79d/hindsight-integrations/coding-agents/src/dsh.ts#L339-L368)

允许进入、用户文字、空值和重复注入检查。

<details>
<summary>查看原文（30行）</summary>

```text
    async preStep(
      { agent, signal }: PreStepPayload,
      next: () => Promise<PreStepDecision>
    ): Promise<PreStepDecision> {
      const decision = await next();
      if (decision.kind !== "enter" || signal.aborted) return decision;
      const workspace = resolve(agent);
      if (!workspace) return decision;
      const sessionId = agent.session.header.id;
      liveAgents.set(sessionId, agent);
      // A resumed session gets no `agent/session-start` in some compositions; seeding here too
      // keeps the cold-check exactly-once without depending on which events a host fired.
      ensureSeeded(workspace);
      // No new human input means a tool continuation: recall already ran for this turn, and its
      // block is already in the history the model is about to be sent.
      const prompt = promptOf(decision.messages);
      if (!prompt) return decision;
      await workspace.core.onPrompt(sessionId, prompt);
      const injection = workspace.core.getInjection(sessionId);
      if (!injection) {
        diag(HARNESS, "inject_empty", { session: sessionId });
        return decision;
      }
      if (injection === lastInjectedText(dshSessionEvents(agent.session))) {
        diag(HARNESS, "inject_unchanged", { session: sessionId });
        return decision;
      }
      diag(HARNESS, "inject_ok", { session: sessionId, chars: injection.length });
      return { kind: "enter", messages: [...decision.messages, injectionMessage(injection)] };
    },
```

</details>

**依据 7 · 源码核查**：[hindsight-integrations/coding-agents/src/dsh.ts:445-489](https://github.com/vectorize-io/hindsight/blob/c828c7e41527d0c4916cac0ba2b56334fed4a79d/hindsight-integrations/coding-agents/src/dsh.ts#L445-L489)

工具模板候选与按实际调用会话重新绑定。

<details>
<summary>查看原文（45行）</summary>

```text
export function toolTemplate(launchDir: string): Workspace | undefined {
  const cfg = loadConfig({ harness: HARNESS });
  const candidates = [launchDir, ...cfg.optInPaths, ...Object.keys(cfg.mapPathToBank ?? {})];
  for (const dir of new Set(candidates.map(configuredDir))) {
    const workspace = workspaceFor(dir);
    if (workspace) return workspace;
  }
  return undefined;
}

/**
 * Register the hindsight_* suite on `ctx.tools`.
 *
 * The dsh tools registry is host+per-scope layered, so a host-plane registration is visible to
 * every agent — including the Web surface's per-session agent presets. Each call resolves the bank
 * from the CALLING agent's workspace, because one process serves many repositories.
 */
function registerTools(toolCtx: DshToolContext, fallbackRoot: string): void {
  const template = toolTemplate(fallbackRoot);
  if (!template) {
    log.info(
      HARNESS,
      "no hindsight tools registered: memory is off for every configured directory",
      {
        launchDir: fallbackRoot,
      }
    );
    return;
  }
  for (const spec of specsOf(template)) {
    toolCtx.tools.register({
      name: spec.name,
      description: spec.description,
      parameters: toDshParameters(spec),
      output: {
        schema: { type: "string" },
        render: (_args: unknown, value: string) => [{ type: "text", text: value }],
      },
      async execute(args: Record<string, unknown>, exec: DshToolRunContext): Promise<string> {
        // Bind to the caller's repository, not to whichever workspace happened to load first.
        const workspace = exec?.agent ? workspaceForAgent(exec.agent) : template;
        if (!workspace) return "Hindsight memory is disabled for this workspace.";
        const bound = specsOf(workspace).find((candidate) => candidate.name === spec.name);
        if (!bound) return `Hindsight tool ${spec.name} is unavailable.`;
        return runSpec(bound, args);
```

</details>

**依据 8 · 源码核查**：[hindsight-integrations/coding-agents/src/dsh.ts:515-536](https://github.com/vectorize-io/hindsight/blob/c828c7e41527d0c4916cac0ba2b56334fed4a79d/hindsight-integrations/coding-agents/src/dsh.ts#L515-L536)

事件和可选服务实际接线。

<details>
<summary>查看原文（22行）</summary>

```text
export function apply(ctx: DshContext): void {
  const hooks = createDshHooks(workspaceForAgent);
  ctx.on("agent/session-start", hooks.sessionStart);
  // `prepend: true` puts this listener outermost, so the injection is appended AFTER every other
  // contributor's messages — the memory block reads last, closest to the model's turn.
  ctx.on("agent/pre-step", hooks.preStep, { prepend: true });
  ctx.on("agent/turn-stopping", hooks.turnStopping);
  ctx.on("agent/disposed", hooks.disposed);
  // The tools registry is optional: a composition without it (a bare headless assembly) still gets
  // recall, injection and write-back.
  ctx.inject(["tools"], (toolCtx) => {
    registerTools(toolCtx, process.cwd());
  });
  // Optional too: without it, a session that failed to save before a restart is not retried.
  ctx.inject(["sessionPersistence"], (scoped) => {
    const store = scoped.sessionPersistence;
    sessionStore = store;
    // Cordis disposes this scope when the service goes away; a re-inject sets the new one.
    scoped.on?.("dispose", () => {
      if (sessionStore === store) sessionStore = undefined;
    });
  });
```

</details>

#### 缺口

- 未独立运行目标 CLI 或 Web 会话。
  **影响**：未核实每个组合配置是否提供会话和工具上下文。
  **进一步探讨**：在计划采用的同版本宿主检查批准工作区、非批准工作区及无 agent 上下文。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 冷启动、bank 配置与保留策略怎样限制进入远端的数据？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

关闭自动种子和禁用插件的范围不同。会话启动在后台维护记忆环境，可安装伴随 Skill、预热本地 daemon，并按配置尝试自动更新。种子／深化不执行的路径仍可能调用 configureBankSettings，写入抽取模式、策略配置与默认字段。关闭种子也没有关闭默认会话保留或文档写入工具。会话解析留下用户和助手正文，删除标记过的注入文本及工具输出；工具动作可保留命令首行、路径或查询，特殊注记与显式 keepToolInputs 字段可写入更长正文。该筛选缩小数据量，无法代替权限或内容审查。团队应分别核对批准范围、bank 路由、种子、写回和可主动发文档的工具。

#### 证据与依据

**依据 1 · 源码核查**：[hindsight-integrations/coding-agents/src/core/runtime.ts:154-183](https://github.com/vectorize-io/hindsight/blob/c828c7e41527d0c4916cac0ba2b56334fed4a79d/hindsight-integrations/coding-agents/src/core/runtime.ts#L154-L183)

启动包含伴随 Skill、daemon、更新和共享会话开始过程。

<details>
<summary>查看原文（30行）</summary>

```text
  async seedIfCold(repoPath: string | undefined): Promise<void> {
    // Anti-recursion: a headless survey session runs the agent (which loads this plugin) with
    // HINDSIGHT_DISABLE_HOOKS=1 — the tools stay registered (toolSpecs, so the survey can ingest),
    // but seeding/recall/write-back must no-op or the survey would re-seed itself (see core/survey.ts).
    if (process.env.HINDSIGHT_DISABLE_HOOKS) return;
    // Companion skill, the same housekeeping `runSessionStartHook` does for hook harnesses — but
    // with `install`, because a persistent-plugin host can be wired by its OWN plugin manager
    // (`dsh plugin add …`, `cline plugin install`), a route our installer never sees, leaving the
    // plugin loaded with its tools registered and no skill on disk at all (#4406). No-op for a host
    // with no skills directory (opencode; opencode2 registers it in memory instead).
    syncCompanionSkill(this.harness, { install: true });
    // Daemon mode: this is the SessionStart of a persistent-plugin host, so it owns the same
    // warm-up the hook harnesses do in `runSessionStartHook` — start it before the user has typed
    // anything, wait only briefly, and let a cold one keep coming up in the background. Without it
    // these hosts never started a daemon at all and every request failed with ECONNREFUSED (#3524);
    // `runSessionStartHook` is a hook-only wrapper, so calling `buildSessionStartContext` directly
    // (as every plugin harness does) skipped the ensure entirely.
    await ensureDaemon(this.cfg, this.harness, { waitMs: DAEMON_WAIT_SESSION_START_MS });
    // Same session-start housekeeping the hook harnesses do in `runSessionStartHook`: a persistent
    // plugin host is a session start too, and leaving it out would mean opencode/Kilo/Cline users
    // never got an update — the parity gap `ensureDaemon` above already had to be fixed for.
    void maybeAutoUpdate(this.cfg);
    try {
      const out = await buildSessionStartContext({
        cwd: repoPath || process.cwd(),
        bankId: this.bankId,
        cfg: this.cfg,
        client: this.client,
        harness: this.harness,
      });
```

</details>

**依据 2 · 源码核查**：[hindsight-integrations/coding-agents/src/core/session-start.ts:398-423](https://github.com/vectorize-io/hindsight/blob/c828c7e41527d0c4916cac0ba2b56334fed4a79d/hindsight-integrations/coding-agents/src/core/session-start.ts#L398-L423)

未深化时配置 bank，再按 autoSeed 判定是否建页。

<details>
<summary>查看原文（26行）</summary>

```text
  if (!deepening && !noAnswer) {
    // The deepen engine is what configures the bank; without it a session write-back would name a
    // `conversation` strategy the bank does not have, and the server would extract it with its
    // generic rules (CL-Bench: "The user is working on Question 11", "The agent ran a query").
    // Best-effort: an unreachable server is retried next session.
    const configured = await client
      .configureBankSettings?.({
        manage: cfg.manageBankConfig,
        extractionMode: cfg.retainExtractionMode,
        defaults: cfg.defaultBankConfig,
      })
      .then(
        () => true,
        (e: unknown) => {
          noAnswer = isNoAnswerError(e);
          return false;
        }
      );
    // A directory with no git history gets its pages here too (#5982): they are written from the
    // bank's memories, not from git, so only `autoSeed: false` (which also stops deepen) skips them.
    // Only once the settings went through: a server that just timed out on them would otherwise
    // make the session start wait out a second timeout for nothing.
    if (configured && cfg.autoSeed !== false) {
      // Best-effort, like the settings above.
      await client.seedPages?.(buildPageTrigger(cfg), cfg.pages, cfg.customPages).catch(() => {});
    }
```

</details>

**依据 3 · 源码核查**：[hindsight-integrations/coding-agents/src/core/config.ts:700-715](https://github.com/vectorize-io/hindsight/blob/c828c7e41527d0c4916cac0ba2b56334fed4a79d/hindsight-integrations/coding-agents/src/core/config.ts#L700-L715)

配置默认允许保留会话、管理 bank；可独立调整。

<details>
<summary>查看原文（16行）</summary>

```text
    dynamicBankId: raw.dynamicBankId,
    bankIdTemplate: raw.bankIdTemplate,
    mapPathToBank: raw.mapPathToBank,
    resolveWorktrees: raw.resolveWorktrees,
    optInOnly: raw.optInOnly ?? false,
    // Same shape as retainTags: a config typo must not become a path that silently approves nothing.
    optInPaths: Array.isArray(raw.optInPaths)
      ? raw.optInPaths.filter((p): p is string => typeof p === "string" && p.trim() !== "")
      : [],
    harness: raw.harness ?? "opencode",
    disabled: raw.disabled ?? false,
    retainSessions: raw.retainSessions ?? true, // write sessions back by default, every harness
    manageBankConfig: raw.manageBankConfig ?? true,
    retainExtractionMode: RETAIN_EXTRACTION_MODES.includes(raw.retainExtractionMode!)
      ? raw.retainExtractionMode!
      : DEFAULT_RETAIN_EXTRACTION_MODE,
```

</details>

**依据 4 · 源码核查**：[hindsight-integrations/coding-agents/src/core/transcript-dsh.ts:73-97](https://github.com/vectorize-io/hindsight/blob/c828c7e41527d0c4916cac0ba2b56334fed4a79d/hindsight-integrations/coding-agents/src/core/transcript-dsh.ts#L73-L97)

明确归一化哪些会话记录。

<details>
<summary>查看原文（25行）</summary>

```text
export function readDshEvents(events: readonly DshSessionEvent[]): TransportTurn[] {
  const turns: TransportTurn[] = [];
  for (const event of events || []) {
    if (!event || typeof event !== "object") continue;
    const stamp = stampOf(event);
    if (event.type === "user/message") {
      const message = event.data as DshMessage | undefined;
      if (!message || message.source?.kind !== "user") continue;
      const text = stripInjectedMemory(textOf(message)).trim();
      if (text) turns.push({ role: "user", content: text, ...stamp });
    } else if (event.type === "assistant/message") {
      const message = (event.data as { message?: DshMessage } | undefined)?.message;
      if (!message) continue;
      const text = stripInjectedMemory(textOf(message)).trim();
      if (text) turns.push({ role: "assistant", content: text, ...stamp });
    } else if (event.type === "tool/call") {
      const call = event.data as { name?: string; arguments?: string } | undefined;
      if (!call?.name) continue;
      turns.push({
        ...toolTurn(call.name, parseArgs(call.arguments)),
        ...stamp,
      });
    }
  }
  return turns;
```

</details>

**依据 5 · 源码核查**：[hindsight-integrations/coding-agents/src/core/transcript-util.ts:46-71](https://github.com/vectorize-io/hindsight/blob/c828c7e41527d0c4916cac0ba2b56334fed4a79d/hindsight-integrations/coding-agents/src/core/transcript-util.ts#L46-L71)

动作文本含短目标与特定注记。

<details>
<summary>查看原文（26行）</summary>

```text
const ACTION_TARGET_CAP = 100;

/**
 * Compact one tool call into an action line: the tool name plus its primary target — a file path,
 * command, pattern, … — with NO full arguments and NO output (e.g. `Edit boltons/strutils.py`).
 * Retaining raw args/outputs buries the session's decisions in mechanical noise; the extractor only
 * needs WHAT was touched. The one exception is a memory note, whose text is kept (memoryNoteText).
 */
function actionLine(tool: string, input: unknown): string {
  let target = "";
  if (input && typeof input === "object") {
    const rec = input as Record<string, unknown>;
    for (const k of TARGET_KEYS) {
      const v = rec[k];
      if (typeof v === "string" && v.trim()) {
        target = v.trim().split("\n")[0];
        break;
      }
    }
  } else if (typeof input === "string") {
    target = input.trim().split("\n")[0];
  }
  if (target.length > ACTION_TARGET_CAP) target = `${target.slice(0, ACTION_TARGET_CAP)}…`;
  const line = target ? `${tool} ${target}` : tool;
  const note = memoryNoteText(input);
  return note ? `${line}\n${truncate(note, MEMORY_NOTE_CAP)}` : line;
```

</details>

**依据 6 · 源码核查**：[hindsight-integrations/coding-agents/src/core/transcript-util.ts:99-128](https://github.com/vectorize-io/hindsight/blob/c828c7e41527d0c4916cac0ba2b56334fed4a79d/hindsight-integrations/coding-agents/src/core/transcript-util.ts#L99-L128)

显式保留的工具字段可变成助手回合。

<details>
<summary>查看原文（30行）</summary>

```text
  if (!rule || !input || typeof input !== "object") return "";
  const value = (input as Record<string, unknown>)[rule.field];
  if (typeof value !== "string") return "";
  const m = rule.match ? rule.match.exec(value) : null;
  if (rule.match && !m) return "";
  // A named group `text` keeps only the message: `^send-reply "(?<text>[\s\S]*)"$` drops the
  // command and its quoting (#6633). Without one, the whole field is kept.
  const said = m?.groups?.text ?? value;
  return truncate(stripInjectedMemory(said).trim(), MEMORY_NOTE_CAP);
}

/**
 * The turn one tool call becomes: an assistant turn holding the text it delivered, when it is a
 * tool the user named in `keepToolInputs`, otherwise the compact action line. A reply sent through
 * a tool IS what the assistant told the human; as a bare tool name the session kept none of it,
 * and the human's next message ("yes, do that") lost what it answered. A call the host reports as
 * FAILED delivered nothing, so it stays an action line: pass `failed` where the reader knows it.
 *
 * Every reader builds its tool turns here, so "each tool call becomes a compact action line" in the
 * readers' own docs always means: unless `keepToolInputs` names the tool.
 */
export function toolTurn(
  tool: string,
  input: unknown,
  failed = false
): { role: string; content: string } {
  const said = failed ? "" : keptToolText(tool, input);
  return said
    ? { role: "assistant", content: said }
    : { role: "action", content: actionLine(tool, input) };
```

</details>

**依据 7 · 源码核查**：[hindsight-integrations/coding-agents/src/core/page-tools.ts:346-386](https://github.com/vectorize-io/hindsight/blob/c828c7e41527d0c4916cac0ba2b56334fed4a79d/hindsight-integrations/coding-agents/src/core/page-tools.ts#L346-L386)

显式录入文档把内容交给服务端 retain。

<details>
<summary>查看原文（41行）</summary>

```text
      description:
        "Save an external document or a block of durable notes/findings into this project's " +
        "memory so it informs future recall and pages. Use for design notes, research, or " +
        "reference material you want remembered — not for the conversation you're already in " +
        "(that's captured automatically at session end). This is ALSO the correction mechanism: " +
        "when you verify that a retrieved memory is wrong or outdated, ingest a document titled " +
        "'Correction: <topic>' stating what memory claimed, what is actually true, and the " +
        "evidence — the newer fact supersedes the stale one in future retrieval.",
      inputSchema: { title: z.string(), content: z.string() },
      annotations: NON_DESTRUCTIVE_WRITE_ANNOTATIONS,
      handler: guarded(async ({ title, content }) => {
        const slug = title
          .toLowerCase()
          .replace(/[^a-z0-9]+/g, "-")
          .replace(/^-+|-+$/g, "");
        // ASCII-only slugs erased non-Latin titles (or shared the "doc" fallback),
        // overwriting unrelated documents. Hash the original title, not its content,
        // so re-ingestion still updates it; "--" cannot occur in a legacy slug.
        const docId =
          /[^\x00-\x7f]/.test(title) || !slug
            ? `${slug || "doc"}--${createHash("sha256").update(title).digest("hex")}`
            : slug;
        const stamp = opts.stampFor?.();
        const metadata = {
          ...stamp?.metadata,
          ...(opts.harness ? { harness: opts.harness } : {}),
        };
        await client.retain(
          content,
          "ingested document",
          docId,
          [
            ...new Set([
              ...(stamp?.tags ?? []),
              "source:upload",
              ...(opts.harness ? [`harness:${opts.harness}`] : []),
            ]),
          ],
          "document",
          Object.keys(metadata).length ? { metadata } : {}
        );
```

</details>

#### 缺口

- 当前试用服务的既有 bank 设置、访问控制、服务器持久化及内容规则未读取。
  **影响**：不能判定实际抽取、敏感信息处理或存续期限。
  **进一步探讨**：使用公开合成会话核对请求样本、bank 生效设置和服务器文档状态。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 会话什么时候被写回，失败时如何重放，能证明到哪一步？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

回合停止回读当前 agent 自己的事件，保留开启且指纹不同才把后台写回放进队列。短于旧指纹的重写记录也能重新提交。共享游标选择追加、跳过或全量替换，跟踪未确认提交，服务端异步接收与抽取应分别对账。后来有一次成功写回时，共享运行时尝试重放同宿主已结束的失败会话。DSH 通过可选 sessionPersistence 以只读方式取原会话，跳过 fork 继承前缀，关闭句柄，然后复用已记录的 bank 和游标。候选至少静默半小时、最久三天，运行时预算 60 秒。缺服务、记录已删除或已过期会造成无法回补；跨进程同时恢复还有竞态。重放从记录的 bank 应用配置，没有原工作目录，代码明确不重做文件夹覆盖；若撤销授权是按路径完成，不能仅据此承诺旧队列已失效。退出或停用前应把该类悬挂重放与已经接收、实际抽取的远端项一起对账。

#### 证据与依据

**依据 1 · 源码核查**：[hindsight-integrations/coding-agents/src/dsh.ts:131-146](https://github.com/vectorize-io/hindsight/blob/c828c7e41527d0c4916cac0ba2b56334fed4a79d/hindsight-integrations/coding-agents/src/dsh.ts#L131-L146)

宿主只读重取已存会话，跳过继承前缀，最后关闭。

<details>
<summary>查看原文（16行）</summary>

```text
export async function readStoredSession(sessionId: string): Promise<TransportTurn[]> {
  return sessionStore ? readPastSession(sessionStore, sessionId) : [];
}

/** A stored session's own turns, read through the host's store — the same slice `ownEvents` takes. */
export async function readPastSession(
  store: DshSessionPersistence,
  sessionId: string
): Promise<TransportTurn[]> {
  const handle = await store.open(sessionId, "read");
  try {
    const { events } = await handle.read();
    return readDshEvents(events.slice(handle.inheritedEventCount ?? 0));
  } finally {
    await handle.close();
  }
```

</details>

**依据 2 · 源码核查**：[hindsight-integrations/coding-agents/src/dsh.ts:370-378](https://github.com/vectorize-io/hindsight/blob/c828c7e41527d0c4916cac0ba2b56334fed4a79d/hindsight-integrations/coding-agents/src/dsh.ts#L370-L378)

回合停止触发内核 idle。

```text
    async turnStopping({ agent }: { agent: DshAgent }): Promise<void> {
      const workspace = resolve(agent);
      if (!workspace) return;
      const sessionId = agent.session.header.id;
      liveAgents.set(sessionId, agent);
      // The stop boundary is the only moment the completed exchange is readable, so this bypasses
      // the turn cadence exactly like the opencode idle path it shares (`onSessionIdle`).
      await workspace.core.onSessionIdle(sessionId);
    },
```

**依据 3 · 源码核查**：[hindsight-integrations/coding-agents/src/core/runtime.ts:332-365](https://github.com/vectorize-io/hindsight/blob/c828c7e41527d0c4916cac0ba2b56334fed4a79d/hindsight-integrations/coding-agents/src/core/runtime.ts#L332-L365)

保留开关与指纹去重，支持缩短重写。

<details>
<summary>查看原文（34行）</summary>

```text
  async onSessionIdle(sessionId: string): Promise<void> {
    if (process.env.HINDSIGHT_DISABLE_HOOKS) return; // anti-recursion (see seedIfCold)
    if (!sessionId || !this.fetchTranscript) return;
    let turns: TransportTurn[];
    try {
      turns = await this.fetchTranscript(sessionId);
    } catch (e) {
      diag(this.harness, "idle_fetch_failed", {
        error: describeError(e),
        session: sessionId,
      });
      return;
    }
    if (!turns.length) return;
    this.recordUsage(sessionId, turns, true); // idle: the reply is in
    if (!this.writeBackEnabled) return; // usage above is local and recorded regardless (#5391)
    const st = this.stateFor(sessionId);
    // idle can fire more than once for one exchange (and again on a session with no new activity),
    // so skip a transcript identical to the one idle last wrote. Only IDENTICAL: a growth-only count
    // stalled write-back for good once a compaction shortened the transcript (#6314) — the count
    // never climbed back past the old high-water mark. A shorter or rewritten transcript is retained
    // and planRetain turns it into a replace.
    const fingerprint = fingerprintTurns(turns, turns.length);
    if (fingerprint === st.retainedFingerprint) return;
    if (turns.length < st.retainedTurns)
      diag(this.harness, "retain_after_shrink", {
        from: st.retainedTurns,
        to: turns.length,
        session: sessionId,
      });
    st.retainedTurns = turns.length;
    st.retainedFingerprint = fingerprint;
    this.retain(sessionId, turns, st.startTs, "idle");
  }
```

</details>

**依据 4 · 源码核查**：[hindsight-integrations/coding-agents/src/core/runtime.ts:423-465](https://github.com/vectorize-io/hindsight/blob/c828c7e41527d0c4916cac0ba2b56334fed4a79d/hindsight-integrations/coding-agents/src/core/runtime.ts#L423-L465)

发送走后台链；成功后尝试补偿，失败写诊断。

<details>
<summary>查看原文（43行）</summary>

```text
    const write = ensureDaemon(this.cfg, this.harness, { waitMs: DAEMON_WAIT_RETAIN_MS })
      .then(() =>
        // Dated by the transcript's first turn when it has one, like the hook path: the date is in
        // the replace's bytes, and a replay from another process (which only has the turns) has to
        // rebuild the same bytes to go out as the same operation (#6559).
        retainLiveSession(
          this.client,
          sessionId,
          turns,
          turns[0]?.timestamp ?? startTs,
          this.harness,
          {
            cursors: this.cursors,
            stamp: buildRetainStamp(this.cfg, {
              directory: this.projectDir,
              harness: this.harness,
              bankId: this.bankId,
              sessionId,
            }),
          }
        )
      )
      .then(() => {
        diag(this.harness, "retain_ok", {
          ms: Date.now() - t0,
          turns: turns.length,
          session: sessionId,
          trigger,
        });
        // The server just took a write, so it is worth retrying the ones that failed (#6559).
        return this.replayOrphans(sessionId);
      })
      .catch((e) =>
        diag(this.harness, "retain_failed", {
          ms: Date.now() - t0,
          error: describeError(e),
          session: sessionId,
          trigger,
        })
      );
    this.inFlight.add(write);
    void write.finally(() => this.inFlight.delete(write));
  }
```

</details>

**依据 5 · 源码核查**：[hindsight-integrations/coding-agents/src/core/runtime.ts:473-489](https://github.com/vectorize-io/hindsight/blob/c828c7e41527d0c4916cac0ba2b56334fed4a79d/hindsight-integrations/coding-agents/src/core/runtime.ts#L473-L489)

运行时调用共享回放并控制并发与预算。

<details>
<summary>查看原文（17行）</summary>

```text
  private async replayOrphans(currentSessionId: string): Promise<void> {
    if (!this.fetchPastSession || replaying.has(this.harness)) return;
    replaying.add(this.harness);
    try {
      await replayOrphanedSessions({
        harness: this.harness,
        currentSessionId,
        // Unresolved: each orphan is routed through its OWN bank's overrides.
        cfg: loadConfig({ harness: this.harness }),
        fetchTurns: this.fetchPastSession,
        deadline: Date.now() + REPLAY_BUDGET_MS,
        cursors: this.cursors,
      });
    } catch (e) {
      diag(this.harness, "retain_replay_failed", { error: describeError(e) });
    } finally {
      replaying.delete(this.harness);
```

</details>

**依据 6 · 源码核查**：[hindsight-integrations/coding-agents/src/core/retain-hook.ts:190-209](https://github.com/vectorize-io/hindsight/blob/c828c7e41527d0c4916cac0ba2b56334fed4a79d/hindsight-integrations/coding-agents/src/core/retain-hook.ts#L190-L209)

候选期限和重新打开会话时的竞态边界。

<details>
<summary>查看原文（20行）</summary>

```text
/** A session must be this quiet before another one replays its write-back: a session that is
 *  still running retries on its own next Stop, and two processes writing one document race. */
const ORPHAN_IDLE_MS = 30 * 60 * 1000;
/** Past this a failed session is given up on: its transcript is likely gone. */
const ORPHAN_MAX_AGE_MS = 3 * 24 * 60 * 60 * 1000;

/**
 * Re-send the write-backs of this harness's OTHER sessions whose last one failed (#6097).
 *
 * The cursor of a failed session says so (`dirty` or `pending`), but only that session's own next
 * Stop reads it — a session that ended on a failure kept its last turns out of the bank forever.
 * Any later Stop of the same harness now picks it up: the transcript is re-read with this harness's
 * own reader and written exactly as that session's next Stop would have, through the same cursor,
 * so a write that did land collapses into its original operation server-side. The persistent-plugin
 * runtime (core/runtime.ts) also runs it after each of its own successful saves, reading an orphan's
 * turns back from the host through `fetchTurns`, since those sessions have no transcript file (#6559).
 *
 * ponytail: the idle window is the only guard against replaying a session that is still running in
 * another process; a session resumed at the very moment of a replay can race it. A per-session
 * lock file would close that if it is ever seen.
```

</details>

**依据 7 · 源码核查**：[hindsight-integrations/coding-agents/src/core/retain-hook.ts:230-266](https://github.com/vectorize-io/hindsight/blob/c828c7e41527d0c4916cac0ba2b56334fed4a79d/hindsight-integrations/coding-agents/src/core/retain-hook.ts#L230-L266)

按旧 bank 配置检查，缺原工作目录及存储失败分支。

<details>
<summary>查看原文（37行）</summary>

```text
  const { harness } = args;
  const orphans =
    args.orphans ??
    orphanedCursors(harness, { idleMs: ORPHAN_IDLE_MS, maxAgeMs: ORPHAN_MAX_AGE_MS });
  const cursors = args.cursors ?? fileCursorStore(harness);
  const readTranscript = args.readTranscript ?? readClaudeTranscript;
  for (const { sessionId, cursor } of orphans) {
    if (sessionId === args.currentSessionId) continue;
    // Never start one that cannot finish before the host kills this process.
    if (Date.now() + REQUEST_BUDGET_MS > args.deadline) return;
    // A cursor with no file is a persistent-plugin session: only its host can give its turns back.
    const transcriptPath = cursor.paths?.at(-1);
    if (transcriptPath ? !existsSync(transcriptPath) : !args.fetchTurns) continue;
    // Resolved from the bank id alone: the ended session's working folder is not known here, so a
    // folder-scoped (`paths`) override does not apply — a `banks.<id>` section does.
    const { cfg, bankId } = applyBankConfig(args.cfg, cursor.bank);
    if (cfg.disabled || !cfg.retainSessions) continue;
    if (transcriptPath && cfg.skipOriginators.length) {
      const originator = args.originator?.(transcriptPath);
      if (originator && cfg.skipOriginators.includes(originator)) continue;
    }
    let turns: TransportTurn[];
    try {
      // Guarded: a reader can throw on a damaged file (see transcript-qwen.ts), and one bad old
      // transcript must neither reject this Stop hook nor stop the others from being replayed.
      turns = transcriptPath ? readTranscript(transcriptPath) : await args.fetchTurns!(sessionId);
    } catch (e) {
      // A host that no longer has the session (deleted, or another project's) is not a failed
      // write: say so quietly. The cursor stays owed, so it is asked again — one cheap local read
      // per save — until the age window drops it. ponytail: clear its owed flags if that shows up.
      diag(harness, transcriptPath ? "retain_replay_failed" : "retain_replay_unavailable", {
        error: describeError(e),
        session: sessionId,
      });
      continue;
    }
    if (!turns.length) continue;
```

</details>

**依据 8 · 源码核查**：[hindsight-integrations/coding-agents/src/core/retain-cursor.ts:205-236](https://github.com/vectorize-io/hindsight/blob/c828c7e41527d0c4916cac0ba2b56334fed4a79d/hindsight-integrations/coding-agents/src/core/retain-cursor.ts#L205-L236)

游标依据前缀、记录状态决定覆盖或追加。

<details>
<summary>查看原文（32行）</summary>

```text
export function planRetain(
  turns: TransportTurn[],
  cursor: RetainCursor | undefined,
  opts: { appendSupported: boolean; bank: string; path?: string; now?: number }
): RetainPlan {
  if (!turns.length) return { mode: "skip" };
  if (!opts.appendSupported || !cursor || cursor.dirty) return { mode: "replace" };
  // Buffered appends we can no longer replay safely: replace subsumes them (and the caller drops
  // them), so the document is rebuilt from the transcript rather than left with a gap.
  if (!pendingReplayable(cursor, opts.now ?? Date.now())) return { mode: "replace" };
  // A different bank the session has never written to holds no document for it yet: start one,
  // and the caller renders only this bank's share of the transcript into it (see `segments`). A bank
  // it is coming BACK to already holds its earlier stretch, so it falls through to the ordinary
  // append of the turns since the last write-back — replacing would clobber that stretch.
  if (cursor.bank !== opts.bank && !cursor.segments?.some((s) => s.bank === opts.bank))
    return { mode: "replace" };
  // A file we have NEVER written whose turns do not continue what we wrote is a continuation
  // segment, not a rewrite (#4493): the earlier turns still exist, in the earlier file, and only
  // this file's turns are missing from the document. Append them all rather than replacing the
  // document with this segment alone. A resumed transcript that COPIES the earlier turns keeps a
  // matching prefix and falls through to the ordinary append below, so it is not duplicated. A file
  // already in `paths` is not a new segment however far the session has moved since, so a late hook
  // for it replaces (as it did before #4493) instead of appending its turns a second time.
  const seen = cursor.paths ?? [];
  const newFile = Boolean(opts.path && seen.length && !seen.includes(opts.path));
  const continues =
    cursor.turns <= turns.length && fingerprintTurns(turns, cursor.turns) === cursor.fingerprint;
  // Not a continuation of what we wrote — a shorter transcript, or a differing prefix — means the
  // file was rewritten (an edited or redacted turn, a truncated rollout), so replace.
  if (!continues) return newFile ? { mode: "append", fromTurn: 0 } : { mode: "replace" };
  if (cursor.turns === turns.length) return { mode: "skip" }; // nothing new since the last write
  return { mode: "append", fromTurn: cursor.turns };
```

</details>

#### 缺口

- 缺少实际丢包、重启和服务抽取原始回执。
  **影响**：无法确认重放命中率、远端最终状态或撤权后队列已清除。
  **进一步探讨**：用公开合成会话对照本地游标、服务端操作状态与可读取的记忆内容。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 怎样在授权的仓库试用并核实退出成本？

**研究主题**：效果与总成本、采用判断

#### 完整回答

先用公开或合成测试仓库和独立 bank，仅允许一个项目路径。已有远端或本地服务需明确数据责任人、访问授权、保留和删除范围。试用先比对默认开关和有效路由，再核对接收的内容、召回结果及人工追溯。首次投入是配置宿主与服务、权限、读写范围。持续成本包括远端抽取与搜索资源、模型输入、核对和纠错时间。失败恢复要定位工具注册、bank、写回或异步抽取，复核旧会话队列。停止该 profile 可禁用对应 row，按实际安装入口移除并重启核查宿主。已有远端资料、磁盘伴随 Skill 或本地日志须分别盘点，不从宿主停用推断已经删除。

#### 证据与依据

**依据 1 · 作者声明**：[hindsight-integrations/coding-agents/README.md:385-402](https://github.com/vectorize-io/hindsight/blob/c828c7e41527d0c4916cac0ba2b56334fed4a79d/hindsight-integrations/coding-agents/README.md#L385-L402)

作者区分全局安装器与按 profile 加包，描述伴随 Skill。

<details>
<summary>查看原文（18行）</summary>

````text
#### <img src="https://hindsight.vectorize.io/img/harness/dsh.svg" alt="" width="20" height="20" /> DeepSeek Harness

```bash
npx @vectorize-io/hindsight-coding-agents install dsh
```

A Cordis plugin row in `$DSH_HOME/cordis.patch.yml` (`~/.dsh` by default), which every dsh profile
composes — native tools, no MCP needed. Two dsh-specific notes: one dsh process serves **several
repositories** (its Web UI opens each session in whatever directory you pick), so the bank is
resolved per session workspace rather than once per process; and dsh has no plugin-facing notice
channel, so the seed line goes to the plugin log rather than the UI. A **forked** session saves only
the turns it adds after the fork — the part it inherited is already in the parent's conversation.
Everything model-facing —
recalled memory, the pages preamble, the `hindsight_*` tools — is unaffected. If you prefer the
published-package route, `dsh plugin --profile web add @vectorize-io/hindsight-coding-agents` works
too: the package ships the profile patch layer, so nothing else needs editing. Either route gets the
companion skill — a plugin wired by the host's own plugin manager installs it itself on the first
session, since that route never runs our installer.
````

</details>

**依据 2 · 源码核查**：[hindsight-integrations/coding-agents/cordis.patch.yml:9-18](https://github.com/vectorize-io/hindsight/blob/c828c7e41527d0c4916cac0ba2b56334fed4a79d/hindsight-integrations/coding-agents/cordis.patch.yml#L9-L18)

profile 中可指向对应挂载行的停用字段。

<details>
<summary>查看原文（10行）</summary>

```text
# Memory itself is configured OUTSIDE dsh, in ~/.hindsight/coding-agent.json (server URL, token,
# bank naming, opt-outs) — the same file every other Hindsight coding-agent harness reads. To turn
# it off for one profile without uninstalling, patch this row in the profile's own
# cordis.patch.yml:
#
#   - id: hindsight
#     disabled: true
- insert:
    - id: hindsight
      name: "@vectorize-io/hindsight-coding-agents/dsh"
```

</details>

**依据 3 · 作者声明**：[hindsight-integrations/coding-agents/README.md:643-664](https://github.com/vectorize-io/hindsight/blob/c828c7e41527d0c4916cac0ba2b56334fed4a79d/hindsight-integrations/coding-agents/README.md#L643-L664)

项目 opt-in、目录前缀与显式 bank 映射规则为作者说明。

<details>
<summary>查看原文（22行）</summary>

````text
rather nothing be remembered until you say so, turn memory off everywhere and name the projects
that may use it:

```jsonc
{
  "optInOnly": true,
  "optInPaths": ["~/work/client-x", "~/oss"],
}
```

Anything outside those paths is **inert**: no bank is created, nothing is retained, no seed runs,
and the agent behaves exactly as it would without the plugin. Approving costs nothing else —
`optInPaths` says _which projects_, not _which bank_, so an approved repo keeps its usual
`coding-agent::{gitProject}` name. Paths are prefixes, so approving `~/work` approves every repo
under it while each still gets its own bank.

A `mapPathToBank` entry counts as opted in too, since routing a path to a named bank already
declares that project. A bare `bankId` does not: it names a bank rather than a project, so it
cannot say which work may be remembered, and a privacy switch has to fail closed.

There is no per-repo opt-in file, for the same reason there is no repo-carried config at all: a
cloned repository must not be able to turn memory on.
````

</details>

**依据 4 · 源码核查**：[hindsight-integrations/coding-agents/src/core/host-client.ts:60-74](https://github.com/vectorize-io/hindsight/blob/c828c7e41527d0c4916cac0ba2b56334fed4a79d/hindsight-integrations/coding-agents/src/core/host-client.ts#L60-L74)

配置传入服务地址、鉴权、bank 和保留并发。

<details>
<summary>查看原文（15行）</summary>

```text
export function resolveHostMemory(harness: string, directory: string): HostMemory {
  const { cfg, bankId, project } = resolveHostConfig(harness, directory);
  return {
    cfg,
    bankId,
    client: new HindsightClient({
      apiUrl: cfg.apiUrl,
      apiToken: cfg.apiToken,
      headers: cfg.apiHeaders,
      bank: bankId,
      // Names the repo in the initiative pages this host captures, as the seeded pages do.
      project,
      pageScope: cfg.pageScope,
      maxParallelRetains: cfg.maxParallelRetains,
      observationScopes: cfg.observationScopes,
```

</details>

**依据 5 · 源码核查**：[hindsight-integrations/coding-agents/src/core/retain-hook.ts:230-249](https://github.com/vectorize-io/hindsight/blob/c828c7e41527d0c4916cac0ba2b56334fed4a79d/hindsight-integrations/coding-agents/src/core/retain-hook.ts#L230-L249)

退出要考虑仍在时限内的失败游标。

<details>
<summary>查看原文（20行）</summary>

```text
  const { harness } = args;
  const orphans =
    args.orphans ??
    orphanedCursors(harness, { idleMs: ORPHAN_IDLE_MS, maxAgeMs: ORPHAN_MAX_AGE_MS });
  const cursors = args.cursors ?? fileCursorStore(harness);
  const readTranscript = args.readTranscript ?? readClaudeTranscript;
  for (const { sessionId, cursor } of orphans) {
    if (sessionId === args.currentSessionId) continue;
    // Never start one that cannot finish before the host kills this process.
    if (Date.now() + REQUEST_BUDGET_MS > args.deadline) return;
    // A cursor with no file is a persistent-plugin session: only its host can give its turns back.
    const transcriptPath = cursor.paths?.at(-1);
    if (transcriptPath ? !existsSync(transcriptPath) : !args.fetchTurns) continue;
    // Resolved from the bank id alone: the ended session's working folder is not known here, so a
    // folder-scoped (`paths`) override does not apply — a `banks.<id>` section does.
    const { cfg, bankId } = applyBankConfig(args.cfg, cursor.bank);
    if (cfg.disabled || !cfg.retainSessions) continue;
    if (transcriptPath && cfg.skipOriginators.length) {
      const originator = args.originator?.(transcriptPath);
      if (originator && cfg.skipOriginators.includes(originator)) continue;
```

</details>

#### 缺口

- 真实远端的授权与删除规则、成本和响应时间未核验。
  **影响**：在敏感项目内不能估算风险或把试用等同部署。
  **进一步探讨**：用机构许可的独立 bank 校验收发范围、退出归档与删除流程。

<a id="research-q06"></a>

<a id="detail-section-16"></a>

### Q06 · 有出处的验证方法会降低跨会话复核成本吗？

**研究主题**：新假设与验证

#### 完整回答

候选假设是在批准的记忆输入中只保存脱敏的验证方法、适用提交与证据出处，再要求新会话先读页、回到源材料核对。原有流程是人工读项目文档和提交。对照两组同模型、同代码的任务，候选组用批准的记忆资料，分别记录准确找回原决策的比例、错误引用和复核耗时。若找回得更快但错误接受增多、结果难以定位到来源、额外治理成本吞没节省，则不推广。源码表明接口能读已整编的页并向服务端 reflect，未验证抽取会完整保留这些出处。

#### 证据与依据

**依据 1 · 源码核查**：[hindsight-integrations/coding-agents/src/core/page-tools.ts:257-297](https://github.com/vectorize-io/hindsight/blob/c828c7e41527d0c4916cac0ba2b56334fed4a79d/hindsight-integrations/coding-agents/src/core/page-tools.ts#L257-L297)

页列表、内容与反思查询可作为实验入口。

<details>
<summary>查看原文（41行）</summary>

```text
      name: "hindsight_list_pages",
      description:
        "List this project's Hindsight pages — curated, continuously-updated " +
        "summaries of the project's durable knowledge (architecture, components, conventions, key " +
        "decisions, and in-flight initiatives). Returns each page's id, title, and a one-line " +
        "description of what it covers. Call this at the start of any non-trivial task, and again " +
        "periodically in long sessions, to see what the project already knows before you read code " +
        "or ask the user. The list changes as work is captured, so re-check it occasionally.",
      inputSchema: {},
      annotations: READ_ONLY_ANNOTATIONS,
      handler: guarded(async () => client.listPages()),
    },
    {
      name: "hindsight_read_page",
      description:
        "Read the full content of one page by its id (from " +
        "hindsight_list_pages). Call this whenever a listed page is relevant to what " +
        "you're about to do — e.g. read Conventions before writing new code, Component map before " +
        "changing a subsystem, or an initiative's page before continuing that feature. A page may " +
        "contain [[page:<id>]] links to related pages; follow one by calling this tool again with " +
        "that id. Prefer reading a page over re-deriving the same understanding from source.",
      inputSchema: { page_id: z.string() },
      annotations: READ_ONLY_ANNOTATIONS,
      handler: guarded(async ({ page_id }) => client.getPage(page_id)),
    },
    {
      name: "hindsight_reflect",
      description:
        "Deep memory reasoning: an agentic synthesis over this project's FULL memory (git " +
        "decisions, past sessions, ingested knowledge) that answers WHY questions — the past " +
        "decision and exact rule/values that explain a behavior, bug, or convention. Slower than " +
        "hindsight_search_pages (several seconds): reach for it when pages are too " +
        "shallow and you need the root cause or the decided literals. When the answer informs " +
        'your reply, credit it visibly with a blockquote header: "> 🧠 **From Hindsight memory** — <summary>".',
      inputSchema: { query: z.string().describe("the question to reason over memory about") },
      annotations: READ_ONLY_ANNOTATIONS,
      handler: guarded(async ({ query }: { query: string }) =>
        client.reflect(query, {
          budget: opts.reflectBudget ?? "high",
          timeoutMs: opts.reflectTimeoutMs ?? DEFAULT_REFLECT_TOOL_TIMEOUT_MS,
        })
```

</details>

**依据 2 · 源码核查**：[hindsight-integrations/coding-agents/src/core/transcript-util.ts:46-71](https://github.com/vectorize-io/hindsight/blob/c828c7e41527d0c4916cac0ba2b56334fed4a79d/hindsight-integrations/coding-agents/src/core/transcript-util.ts#L46-L71)

显式注记与普通工具动作不同，说明记录验证细节需要边界。

<details>
<summary>查看原文（26行）</summary>

```text
const ACTION_TARGET_CAP = 100;

/**
 * Compact one tool call into an action line: the tool name plus its primary target — a file path,
 * command, pattern, … — with NO full arguments and NO output (e.g. `Edit boltons/strutils.py`).
 * Retaining raw args/outputs buries the session's decisions in mechanical noise; the extractor only
 * needs WHAT was touched. The one exception is a memory note, whose text is kept (memoryNoteText).
 */
function actionLine(tool: string, input: unknown): string {
  let target = "";
  if (input && typeof input === "object") {
    const rec = input as Record<string, unknown>;
    for (const k of TARGET_KEYS) {
      const v = rec[k];
      if (typeof v === "string" && v.trim()) {
        target = v.trim().split("\n")[0];
        break;
      }
    }
  } else if (typeof input === "string") {
    target = input.trim().split("\n")[0];
  }
  if (target.length > ACTION_TARGET_CAP) target = `${target.slice(0, ACTION_TARGET_CAP)}…`;
  const line = target ? `${tool} ${target}` : tool;
  const note = memoryNoteText(input);
  return note ? `${line}\n${truncate(note, MEMORY_NOTE_CAP)}` : line;
```

</details>

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
