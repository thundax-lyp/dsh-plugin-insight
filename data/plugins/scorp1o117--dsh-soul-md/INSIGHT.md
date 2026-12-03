# dsh-soul-md

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[11bcb4c](https://github.com/Scorp1o117/dsh-soul-md/tree/11bcb4cee3d00fb3d7a32d2228efb01c614901d5)

<!-- BEGIN META -->
[![GitHub ★ 47](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=47&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Scorp1o117/dsh-soul-md) [![npm 30d 49,031](https://img.shields.io/static/v1?label=npm+30d&message=49%2C031&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-soul-md) [![最新发布 2026-11-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-soul-md)
<!-- END META -->

> **功能**：为 DSH 提供可按工作区和会话切换的 Markdown 人设卡、分层文件记忆与记忆整理建议。

> **亮点**：把卡片选择、持久记忆与提示组装接在一起，增加能读回保存状态的卡片库，并让会话复盘先产生可检视的修改草案。[Q01](#research-q01) [Q03](#research-q03)

> **主要限制**：卡片关闭与记忆关闭不同，普通读取能回退全局。摘要将候选相关的对话和记忆交给所选模型，后续重写可覆盖文件。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 新卡片页面如何保存并影响会话人设，与手工项目笔记相比多完成了什么？](#detail-section-11)
  - [Q02 · 分层记忆如何选择来源并进入提示，禁用某张卡片能否阻断继承？](#detail-section-12)
  - [Q03 · 新的摘要工具会读取、传给模型和写入哪些内容？](#detail-section-13)
  - [Q04 · 在什么条件下值得试用，如何检验更明确的记忆来源提示？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：适合重复跨工作区切换角色并复用历史笔记的 DSH 用户，尤其是需要在不同会话核对来源和保存状态的人。

直接维护项目说明并按会话手工粘贴，能够明确确认发送内容，但需要跨会话重复准备；会话回顾和笔记整理由人工完成。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 卡片库和会话切换 | 管理与选用 Markdown 人设 | 宿主配置服务，选卡与记忆禁用独立 |
| 文件记忆与提示挂载 | 按卡片与全局注入核心、索引和召回 | 受字符预算、宿主上下文能力与禁用状态约束 |
| 记忆读取、检索及写入 | 查看或修改持久笔记 | 重写覆盖目标文件，先留备份 |
| 复盘候选 | 让当前模型建议追加、重写或删除 | 需要分层记忆和有效模型路由，工具本身只回候选 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 包声明的 Node ≥20.18 与 DSH 0.2 系对应版本 | 宿主条件 | 提示、工具与配置加载 | 版本矩阵为作者声明，先确认实际入口 |
| 宿主 systemPrompt、tools 及 Web configForms、slots | 对应操作必需 | 提示挂载、工具注册与界面写入 | 缺服务时无法完成相应流程 |
| 可写的托管目录和宿主模型路由 | 按操作需要 | 文件写入与摘要 | 摘要缺模型报错，覆写需先备份 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 1 | 用户在隔离配置准备双卡和全局记忆 | 为各范围留可区分标记 |
| 2 | 用户切卡并检查保存与提示 | 下轮模型只能获得本应纳入的范围，意外回退即暂停 |
| 3 | 对可披露样本发起摘要并核对目标 | 确认草案和备份再改写，读回文件 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | DSH 环境与本地存储 | 整理测试卡及备份 | 真实安装和配置时间未知 |
| 持续 | 记忆占输入，摘要增加一次模型调用 | 检查来源和草案，处理保存反馈 | token、速度及服务报价未核 |
| 失败恢复 | 可能需额外调试请求 | 检查错误范围并从备份恢复 | 覆写失败、并发更新的实测未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 重复使用角色说明 | 有配置优先序且实际注入 | 多会话节省时间及边缘宿主兼容 |
| 整理历史记录 | 额外模型返回无写入的候选 | 候选准确、数据处理及真实成本 |

> **思考**：卡片关闭与记忆关闭不同，普通读取能回退全局。摘要将候选相关的对话和记忆交给所选模型，后续重写可覆盖文件。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把卡片选择、持久记忆与提示组装接在一起，增加能读回保存状态的卡片库，并让会话复盘先产生可检视的修改草案。[Q01](#research-q01) [Q03](#research-q03)

Web 端共享设置写队列，再用快照复核持久化结果。宿主按生命周期检测停用，记忆重写剥除运行时生成的主题索引。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

卡片关闭与记忆关闭不同，普通读取能回退全局。摘要将候选相关的对话和记忆交给所选模型，后续重写可覆盖文件。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先逐会话确认卡片与全局内容来源，摘要试用从可披露的样本开始，读回草案落点。发生意外回退或无法恢复时，退回手工项目说明。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核对 0.14.0 固定源码中的选择、提示和摘要依赖，宿主实际表现与采用成本仍待验证。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、index.js、client.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核对固定版本宿主加载、客户端写入、上下文注入、摘要和覆写路径。声明的宿主兼容与作者测试均未作为本轮执行结果。
- 下一步：用互斥双卡标记与同名全局主题，对照切换后的最终请求，以及摘要后的目标文件与复核成本。[Q04](#research-q04)

**分析版本**

- **仓库**：[Scorp1o117/dsh-soul-md](https://github.com/Scorp1o117/dsh-soul-md)
- **版本号**：0.14.0（[固定提交 11bcb4c](https://github.com/Scorp1o117/dsh-soul-md/tree/11bcb4cee3d00fb3d7a32d2228efb01c614901d5)）
- **版本日期**：2026-11-30（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

给候选并排标注读取来源与拟写入文件，或能暴露换卡后把全局内容写错范围的情况。[Q04](#research-q04)

用互斥双卡标记与同名全局主题，对照切换后的最终请求，以及摘要后的目标文件与复核成本。[Q04](#research-q04)

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 6 | 3146 | 2327 | 699 | — |
| .md | source | 6 | 353 | — | — | 8370 |
| .md | example | 2 | 45 | — | — | 270 |
| .mjs | test | 13 | 2533 | 2230 | 93 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/Scorp1o117/dsh-soul-md/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 8](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=8&color=737b86&logo=github)](https://github.com/Scorp1o117/dsh-soul-md/issues?q=is%3Aissue+created%3A2026-11-03T03%3A14%3A37.728Z..2026-12-03T03%3A14%3A37.728Z) [![近30天关闭 8](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=8&color=737b86&logo=github)](https://github.com/Scorp1o117/dsh-soul-md/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-03T03%3A14%3A37.728Z..2026-12-03T03%3A14%3A37.728Z)



统计日期：2026-12-03。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：多卡片用户如何确认本轮模型的记忆来源、审阅新的摘要提议，并在换卡或停用后保留控制权？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 新卡片页面如何保存并影响会话人设，与手工项目笔记相比多完成了什么？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

反复在不同工作区切换写作角色或项目助手的用户，可以从卡片库编辑同一份 Markdown，再在当前会话切换。宿主每次解析时优先会话选择，其次工作区映射，最后全局默认。会话或工作区显式选 none 会在该层结束解析，找不到有效卡片则继续回退。因此显示的库卡片和模型本轮实际取到的卡片必须对照，尤其是删除或改名以后。

旧版已有分级覆盖，新版增量主要在配置编辑的可见回执。客户端从同一配置文档建立共享写函数，将包含卡片和选择的设置操作串行；存在 mutate 时以当前快照的 revision 一并提交，并读回检查是否生效，旧宿主逐项等待，不具有同样的合并提交边界。编辑器区分保存中、失败和冲突。手工粘贴项目笔记可逐字确认输入，跨会话重复维护更多；插件把选卡与后续组装联动，但配置读回只能说明保存，不能单凭已保存状态断言下一次实际模型请求内容。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:206-228](https://github.com/Scorp1o117/dsh-soul-md/blob/11bcb4cee3d00fb3d7a32d2228efb01c614901d5/index.js#L206-L228)

固定次序及显式 none 的返回分支。

<details>
<summary>查看原文（23行）</summary>

```text
  /** The persona card ACTIVE for one agent: session choice > workspace mapping > default card > none. */
  const cardNameOf = (agent) => {
    const c = cfg();
    const sid = sessionIdOf(agent);
    if (sid) {
      const choice = c.sessions?.[sid];
      if (choice === CHOICE_NONE) return null;
      if (typeof choice === "string" && choice && c.cards?.[choice] !== void 0) return choice;
    }
    const cwd = workspaceDirOf(agent);
    if (cwd) {
      const key = wsPathIndex.get(String(cwd).toLowerCase()) ?? cwd;
      const choice = c.workspaces?.[key];
      if (choice === CHOICE_NONE) return null;
      if (typeof choice === "string" && choice && c.cards?.[choice] !== void 0) return choice;
    }
    return c.active && c.cards?.[c.active] !== void 0 ? c.active : null;
  };

  const resolveCard = (agent) => {
    const cardName = cardNameOf(agent);
    if (!cardName) return { name: null, text: null };
    return { name: cardName, text: cfg().cards[cardName] ?? null };
```

</details>

**依据 2 · 源码核查**：[client.js:276-315](https://github.com/Scorp1o117/dsh-soul-md/blob/11bcb4cee3d00fb3d7a32d2228efb01c614901d5/client.js#L276-L315)

客户端使用版本围栏选择批量或顺序写，且以快照读回判定。

<details>
<summary>查看原文（40行）</summary>

```text
     * Apply one batch of namespace operations; resolves whether it took effect.
     *
     * One mutate() carries one revision fence and one persistence decision for
     * the whole batch. Issuing the same changes as separate set()/unset() calls
     * gives each its own fence, and a fence behind the Host document is refused —
     * so an edit could be rejected while the UI still reported success. Hosts
     * without mutate() apply the operations in order, each waiting for its
     * predecessor, which keeps the revision chain intact; never in parallel.
     */
    function commitSettingsOps(scope, ops) {
      if (ops.length === 0) return Promise.resolve(true);
      var run;
      if (typeof scope.mutate === "function") {
        run = scope.mutate(ops, scope.getSnapshot().revision);
      } else {
        run = ops.reduce(function (chain, op) {
          return chain.then(function () {
            return op.op === "unset" ? scope.unset(op.path[0]) : scope.set(op.path[0], op.value);
          });
        }, Promise.resolve());
      }
      return Promise.resolve(run).then(function () {
        return settingsOpsApplied(scope.getSnapshot(), ops);
      });
    }
    // The settings scope queues wire requests, but callers that build a whole
    // sessions map before that queue runs can otherwise overwrite each other.
    // Serialize plugin writes and construct session edits from the latest view.
    function createSettingsWriter(scope) {
      var tail = null;
      return function (ops) {
        function write() {
          try { return Promise.resolve(commitSettingsOps(scope, typeof ops === "function" ? ops() : ops)); }
          catch (error) { return Promise.reject(error); }
        }
        var pending = tail ? tail.then(write) : write();
        var current = pending.then(function () {}, function () {});
        tail = current;
        current.then(function () { if (tail === current) tail = null; });
        return pending;
```

</details>

**依据 3 · 源码核查**：[client.js:1215-1222](https://github.com/Scorp1o117/dsh-soul-md/blob/11bcb4cee3d00fb3d7a32d2228efb01c614901d5/client.js#L1215-L1222)

编辑器按转移状态出具提示。

```text
      // Keep the result next to the save action even while the document scrolls.
      function saveState() {
        var conflict = error && /^libraryCard(Changed|Exists)$/.test(error.detailKey || "");
        var state = busy ? "saving" : conflict ? "conflict" : error ? "failed" : notice?.key === "saved" ? "saved" : dirty ? "dirty" : "idle";
        var text = { saving: t("saving"), conflict: t("librarySaveConflict"), failed: t("librarySaveFailed"), saved: t("saved"), dirty: t("libraryDirty"), idle: "" }[state];
        var mark = state === "saved" ? icon("check", 14) : state === "failed" || state === "conflict" ? icon("alert", 14) : state === "saving" ? h("span", { className: "sm-save-spin", "aria-hidden": true }) : null;
        return h("span", { className: "sm-save-state", "data-state": state, role: "status" }, mark, h("span", null, readingCover ? t("libraryCoverProcessing") : text));
      }
```

#### 缺口

- 缺少两客户端同时编辑同一卡片的真实宿主证据
  **影响**：不能量化保存冲突及省下的维护工作
  **进一步探讨**：并开会话和配置页改同一卡，比较文档、回执和下一轮实际使用文本

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 分层记忆如何选择来源并进入提示，禁用某张卡片能否阻断继承？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

记忆作用域与卡片选择相邻但有独立语义。默认搜索当前卡片再查全局，同名主题先保留最先出现的条目；配置为 global 则仅使用全局，没有有效卡片也走全局，因此选 none 仍不能视为禁用记忆。新版本的 disabledCards 追溯代理及其委派祖先，即使父会话已不在线也尝试按保存的会话选择重新解析；但未能解析的上游链不保证继续可查。这能阻断召回组装和受门控的记忆工具，边界取决于实际能重建的祖先。

用户消息被领取时保存有界文本，压缩成功或 prune 后把主题恢复标记给下一次用户步骤，失败的 compaction/end 不触发。生成时按主题来源校验恢复条目、从第二条用户消息起做可选关键词召回，并从总字符预算扣除基础注入部分。具备 context API 的宿主优先把召回作为运行上下文，原接口缺失可回到提示区段；已注册但模板插值标志被丢掉时把文本封成单变量交给宿主。生命周期 guard 抑制停用后事件或微任务再次挂载。字符上限只约束注入片段而没有给出 token 费用和真实召回准确率。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:231-276](https://github.com/Scorp1o117/dsh-soul-md/blob/11bcb4cee3d00fb3d7a32d2228efb01c614901d5/index.js#L231-L276)

显式禁用检查祖先，普通记忆范围则在卡片与全局间回退。

<details>
<summary>查看原文（46行）</summary>

```text
  /** Return the disabled card for this agent or its delegated ancestry, if any. */
  const disabledMemoryCard = (agent) => {
    const disabled = cfg().memory?.disabledCards;
    if (!Array.isArray(disabled) || disabled.length === 0) return null;
    const seen = new Set();
    let current = agent;
    while (true) {
      const card = cardNameOf(current);
      if (card && disabled.includes(card)) return card;
      let header;
      try { header = current?.session?.header; } catch { return null; }
      const parentId = header?.origin === "subagent" ? header.parentSession : undefined;
      if (typeof parentId !== "string" || !parentId || seen.has(parentId)) return null;
      seen.add(parentId);
      let parent;
      try {
        parent = ctx.get("agents")?.get?.(parentId);
        if (!parent) {
          const session = ctx.get("sessions")?.get?.(parentId);
          if (session) parent = { session };
        }
      } catch { /* resolve the direct parent from its saved session choice */ }
      if (parent) {
        current = parent;
      } else {
        // Subagents inherit cwd from their parent. This also resolves an
        // explicit parent-session card if the parent is no longer live.
        current = { session: { id: parentId, header: { cwd: header.cwd } } };
      }
    }
  };

  const requireMemoryEnabled = (agent) => {
    const card = disabledMemoryCard(agent);
    if (card) throw new Error(`Memory is disabled for persona ${JSON.stringify(card)}; enable it in the plugin settings.`);
  };

  /** Managed memory directory (created on demand). */
  const memoryDir = () => join(resolveDshHome(), MEMORY_DIR);

  const memoryLayout = createMemoryLayout(memoryDir, readCached);

  const memoryScopes = (agent) => {
    if (cfg().memory?.scope === "global") return ["global"];
    const cardName = cardNameOf(agent);
    return cardName ? [cardName, "global"] : ["global"];
```

</details>

**依据 2 · 源码核查**：[index.js:315-355](https://github.com/Scorp1o117/dsh-soul-md/blob/11bcb4cee3d00fb3d7a32d2228efb01c614901d5/index.js#L315-L355)

主题去重、入箱状态及压缩回调。

<details>
<summary>查看原文（41行）</summary>

```text
  const searchableTopics = (agent) => {
    const seen = new Set();
    return memoryScopes(agent).flatMap((source) => memoryLayout.listTopics(source).flatMap((topic) => {
      if (seen.has(topic.key) || !normalizeMemoryTopic(topic.key)) return [];
      seen.add(topic.key);
      return [{ ...topic, source }];
    }));
  };
  // DSH assembles the prompt BEFORE agent/pre-step. Inbox claim is the
  // synchronous hook before that assembly, so recall belongs to this message,
  // not to the following step or turn.
  ctx.on("agent/inbox/claimed", ({ agent, message, turn }) => {
    const c = cfg();
    if (disabledMemoryCard(agent)) {
      if (agent?.session) recallStates.delete(agent.session);
      return;
    }
    if (message.source?.kind !== "user" || !layeredEnabled(c)
      || (recallMode(c) !== "keyword" && !recoveryEnabled(c))
      || skipsSubagentSections(c, agent)) return;
    const state = stateOf(agent, true);
    if (!state || state.seen.has(message.id)) return;
    state.seen.add(message.id);
    if (state.seen.size > 128) state.seen.delete(state.seen.values().next().value);
    state.count += 1;
    state.query = message.content.filter((block) => block.type === "text")
      .map((block) => block.text).join("\n").slice(0, 2000);
    if (recoveryEnabled(c) && state.pending) state.recovery = [...state.consulted.values()];
    else if (state.turn !== turn) state.recovery = [];
    state.turn = turn;
    state.pending = false;
  });
  // compaction/* are durable session events in DSH 0.2, not independent
  // Cordis notifications. Failed compaction must not trigger recovery.
  ctx.on("session/event", (session, event) => {
    if (!recoveryEnabled()) return;
    const state = recallStates.get(session);
    if (state && (event.type === "compaction/prune"
      || (event.type === "compaction/end" && event.data.error === undefined))) state.pending = true;
  });
  ctx.on("session/disposed", (session) => recallStates.delete(session));
```

</details>

**依据 3 · 源码核查**：[index.js:424-445](https://github.com/Scorp1o117/dsh-soul-md/blob/11bcb4cee3d00fb3d7a32d2228efb01c614901d5/index.js#L424-L445)

预算计算和恢复匹配。

<details>
<summary>查看原文（22行）</summary>

```text
  const renderMemoryRecall = (assembly) => {
    const c = cfg();
    if (!c.memory?.inject || !layeredEnabled(c) || disabledMemoryCard(assembly?.agent)
      || skipsSubagentSections(c, assembly?.agent)) return "";
    const state = stateOf(assembly?.agent);
    if (!state) return "";
    const topics = searchableTopics(assembly.agent);
    const limit = boundedInteger(c.memory.recallMaxTopics, 5, 20);
    const recovered = recoveryEnabled(c) && limit ? state.recovery.flatMap((entry) => {
      const topic = topics.find((topic) => topic.key === entry.key && topic.source === entry.source);
      return topic ? [topic] : [];
    }).slice(-limit) : [];
    const recoveredKeys = new Set(recovered.map((topic) => topic.key));
    const recalled = recallMode(c) === "keyword" && state.count >= 2
      ? searchTopics(topics, state.query, readCached, limit).filter((topic) => !recoveredKeys.has(topic.key)) : [];
    const { totalCap, cap } = memoryBudget(assembly?.agent);
    const billed = separateCore(c) ? Math.min(memoryParts(assembly).index.length, cap) : renderMemory(assembly).length;
    const remaining = Math.max(0, totalCap - billed - 2);
    return renderRecall([
      { heading: "压缩后曾查阅的主题 / Topics consulted before compaction (use memory_read):", topics: recovered },
      { heading: "可能相关的记忆，仅供参考 / Possibly relevant memory; verify with memory_read:", topics: recalled },
    ], Math.min(remaining, boundedInteger(c.memory.recallMaxChars, 1600, 8000)));
```

</details>

**依据 4 · 源码核查**：[index.js:448-482](https://github.com/Scorp1o117/dsh-soul-md/blob/11bcb4cee3d00fb3d7a32d2228efb01c614901d5/index.js#L448-L482)

运行上下文、插值和系统提示退路。

<details>
<summary>查看原文（35行）</summary>

```text
  const recallEnabled = () => recallMode() === "keyword" || recoveryEnabled();
  const wantsRecallContext = () => cfg().memory?.recallPlacement !== "system";
  const supportsRecallContext = () => typeof ctx.systemPrompt.context === "function";

  // If the host suppresses runtime contexts, preserve recall in its previous
  // system-prompt position. A registered but empty context is still present in
  // the assembly, so it does not trigger this fallback on ordinary turns.
  ctx.on("system-prompt/assemble", async (_assembly, context, next) => {
    // Cooperate with agent-scoped middleware, including model selection.
    const assembly = await next();
    if (!recallEnabled() || !wantsRecallContext() || !supportsRecallContext()
      || !Array.isArray(assembly.contexts) || !Array.isArray(assembly.sections)) return assembly;
    const recall = assembly.contexts.find((entry) => entry.name === SECTION_RECALL);
    if (recall) {
      if (recall.interpolate === false) return assembly;
      // DSH 0.2.0-rc.2 discards context.interpolate. Substitute the resolved
      // recall as one variable: host interpolation does not rescan its value.
      // Newer hosts retain interpolate:false and refresh the provider directly.
      const variables = { ...assembly.variables };
      let variable = RECALL_VARIABLE;
      for (let i = 1; Object.hasOwn(variables, variable); i++) variable = `${RECALL_VARIABLE}_${i}`;
      variables[variable] = recall.text;
      return { ...assembly, variables, contexts: assembly.contexts.map((entry) =>
        entry === recall ? { ...entry, text: `{{${variable}}}` } : entry) };
    }
    if (assembly.sections.some((entry) => entry.name === SECTION_RECALL)) return assembly;
    const text = renderMemoryRecall(context);
    if (!text) return assembly;
    const sections = [...assembly.sections];
    const memoryIndex = sections.findIndex((entry) => entry.name === SECTION_MEMORY);
    sections.splice(memoryIndex < 0 ? sections.length : memoryIndex + 1, 0, {
      name: SECTION_RECALL, text, interpolate: false,
    });
    return { ...assembly, sections };
  });
```

</details>

**依据 5 · 源码核查**：[index.js:492-504](https://github.com/Scorp1o117/dsh-soul-md/blob/11bcb4cee3d00fb3d7a32d2228efb01c614901d5/index.js#L492-L504)

停用检测限制重新注册。

<details>
<summary>查看原文（13行）</summary>

```text
  let disposed = false;
  ctx.effect(() => () => { disposed = true; }, "soul-md.lifecycle()");
  const active = () => {
    if (disposed) return false;
    try {
      return ctx.fiber?.uid !== null;
    } catch {
      return false;
    }
  };
  function registerSections() {
    if (!active()) return;
    if (sectionDisposers.recall) {
```

</details>

#### 缺口

- 没有捕获真实宿主的最终提示与委派祖先状态
  **影响**：未确认兼容分支在声明的宿主版本上均有效
  **进一步探讨**：用互斥标记分别构造当前卡、全局与禁用的委派父会话并检查请求文本

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 新的摘要工具会读取、传给模型和写入哪些内容？

**研究主题**：依赖、兼容与流程、效果与总成本、功能与机制

#### 完整回答

memory_digest 需要开启分层记忆，先按执行代理做禁用检查，读取最近的用户与助手有效文本。它从当前读取链构造核心记忆及主题索引，按字符串线索选相关主题摘录，与近期对话一并交给当前模型或宿主默认模型的一次额外调用。无模型路由时报错，没有可读消息时直接返回空；有路由则用截止时间和调用方取消信号，模型输出达上限时标记截断，其他调用失败返回带原因的空候选。定价、内容保留及数据落点取决于宿主选定模型和部署。

摘要阶段不给模型工具，也未在返回前写记忆。工具描述要求用户先看提议，再用追加或重写落实，按源码不能将描述视为独立的宿主级授权锁。重写是另一条可执行路径，会按代理的作用域找到目标、检查字节限制并覆写；topic 索引只在重写核心记忆时剥除，降低复制渲染索引回磁盘的概率。用户若采纳错误摘要，仍可能覆盖原文。与自己比对会话及文件相比，摘要减少初筛操作，但多一次模型请求且需要人工检查和备份。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:1017-1045](https://github.com/Scorp1o117/dsh-soul-md/blob/11bcb4cee3d00fb3d7a32d2228efb01c614901d5/index.js#L1017-L1045)

工具读近期消息并拣选主题。

<details>
<summary>查看原文（29行）</summary>

```text
    async execute(args, exec) {
      const agent = agentOf(exec);
      requireMemoryEnabled(agent);
      if (!layeredEnabled()) throw new Error("memory_digest: requires memory.layered to be enabled");
      const session = agent?.session;
      const messages = (session?.deriveMessages?.() ?? []).filter((message) =>
        message.role === "assistant" || (message.role === "user" && message.source?.kind === "user"));
      if (messages.length === 0) return { candidates: [], note: "当前会话没有可读的消息。", raw: "", ms: 0 };

      const limits = {
        maxMessages: Math.max(1, boundedInteger(args.maxMessages, DIGEST.maxMessages, 200)),
        maxCharsPerMessage: DIGEST.maxCharsPerMessage,
        maxTranscriptChars: DIGEST.maxTranscriptChars,
      };
      const transcript = renderDigestTranscript(messages, limits);
      if (transcript.trim() === "") return { candidates: [], note: "transcript 为空（没有可读的文本消息）。", raw: "", ms: 0 };

      const chain = memoryReadChain(agent);
      const candidates = searchableTopics(agent);
      // searchTopics() returns descriptors only; recover each hit's file from the input list.
      const fileOf = new Map(candidates.map((topic) => [topic.key, topic.file]));
      const focus = String(args.focus ?? "").trim().slice(0, 1000);
      const query = [focus, transcript.slice(-(1999 - focus.length))].filter(Boolean).join("\n");
      const related = searchTopics(candidates, query, readCached, DIGEST.topTopics);
      const topicBlocks = related.map((hit) => ({
        key: hit.key,
        source: hit.source,
        text: (readCached(fileOf.get(hit.key)) ?? "").slice(0, DIGEST.topicBodyMax),
      }));
```

</details>

**依据 2 · 源码核查**：[index.js:1046-1069](https://github.com/Scorp1o117/dsh-soul-md/blob/11bcb4cee3d00fb3d7a32d2228efb01c614901d5/index.js#L1046-L1069)

组合模型输入与路由、缺失和超时条件。

<details>
<summary>查看原文（24行）</summary>

```text
      const index = chain.index ?? "";
      const boundedIndex = index.length <= DIGEST.indexMax
        ? index : index.slice(0, Math.max(0, index.lastIndexOf("\n", DIGEST.indexMax)));
      const memoryBlock = [
        `### core.md（${chain.source}）\n${chain.text?.slice(0, DIGEST.coreMax) || "（空）"}`,
        boundedIndex,
        topicBlocks.length
          ? `### 相关主题摘录\n${topicBlocks.map((t) => `#### topic: ${t.key}（${t.source}）\n${t.text}`).join("\n\n---\n\n")}`
          : "### 相关主题摘录\n（没有命中相关主题）",
      ].filter(Boolean).join("\n\n");

      const prompt = [
        focus ? `\n## 本轮焦点\n${focus}` : "",
        `\n## 现有记忆库\n${memoryBlock}`,
        `\n## 最近对话 transcript\n${transcript}`,
      ].filter(Boolean).join("\n");

      const llm = ctx.get("llm");
      const selection = agent?.model?.current?.() ?? ctx.get("agentDefaultModel")?.currentSelection?.();
      if (!llm?.stream || !selection?.provider || !selection?.model) {
        throw new Error("memory_digest: no model route available for this session");
      }
      const timeoutSec = Math.max(1, boundedInteger(args.timeoutSec, DIGEST.timeoutSec, 600));
      const deadline = AbortSignal.timeout(timeoutSec * 1000);
```

</details>

**依据 3 · 源码核查**：[index.js:1074-1104](https://github.com/Scorp1o117/dsh-soul-md/blob/11bcb4cee3d00fb3d7a32d2228efb01c614901d5/index.js#L1074-L1104)

无工具请求、输出解析和异常返回。

<details>
<summary>查看原文（31行）</summary>

```text
      try {
        signal.throwIfAborted();
        for await (const chunk of llm.stream({
          provider: selection.provider,
          model: selection.model,
          reasoningEffort: selection.reasoningEffort,
          system: DIGEST_INSTRUCTIONS,
          messages: [{ role: "user", content: [{ type: "text", text: prompt }] }],
          tools: [],
          maxTokens: 4096,
          signal,
        })) {
          if (chunk.type === "text-delta") finalText += chunk.text;
          if (chunk.type !== "finish" || chunk.reason.kind === "stop") continue;
          signal.throwIfAborted();
          if (chunk.reason.kind !== "max-tokens") throw new Error(chunk.reason.kind);
          truncated = true;
        }
        signal.throwIfAborted();
      } catch (error) {
        if (exec?.signal?.aborted) exec.signal.throwIfAborted();
        const note = deadline.aborted ? `复盘超时（${timeoutSec}s）。` : `复盘请求失败：${error.message}`;
        return { candidates: [], note, raw: "", ms: Date.now() - started };
      }

      const parsed = parseDigestOutput(finalText);
      const note = truncated
        ? ["复盘输出达到 token 上限（max-tokens）。", parsed.note].filter(Boolean).join(" ")
        : parsed.note;
      return { candidates: parsed.candidates, note, raw: parsed.raw, ms: Date.now() - started };
    },
```

</details>

**依据 4 · 源码核查**：[index.js:943-974](https://github.com/Scorp1o117/dsh-soul-md/blob/11bcb4cee3d00fb3d7a32d2228efb01c614901d5/index.js#L943-L974)

直接覆写路径与索引去重。

<details>
<summary>查看原文（32行）</summary>

```text
    isConcurrencySafe: () => false,
    async execute(args, exec) {
      const agent = agentOf(exec);
      requireMemoryEnabled(agent);
      const topic = normalizeMemoryTopic(args.topic);
      if (topic && !layeredEnabled()) {
        throw new Error("memory_rewrite: `topic` requires memory.layered to be enabled");
      }
      // The injected index is a render of topics/*.md and exists only in layered
      // mode. Writing a copied one into core.md froze a snapshot that the next
      // assembly rendered twice; drop it here so a read-edit-write round trip
      // stores the body alone. A single-file memory keeps such a heading: it is
      // user content there, because nothing injects an index into it.
      const { text: content, stripped } = !layeredEnabled() || topic
        ? { text: String(args.content ?? ""), stripped: "" }
        : stripTopicIndex(String(args.content ?? ""));
      const bytes = byteLen(content);
      if (bytes > (cfg().memory?.maxBytes ?? 1024 * 1024)) {
        throw new Error(`memory_rewrite: content exceeds maxBytes (${cfg().memory.maxBytes})`);
      }
      const target = memoryTarget(agent, topic);
      await ensureParent(target.file);
      requireMemoryEnabled(agent);
      await writeFile(target.file, content, "utf8");
      fileCache.delete(target.file);
      rememberTopic(agentOf(exec), target.scope, target.topic);
      const result = { bytes, scope: target.scope, topic: target.topic };
      if (stripped) {
        result.strippedBytes = byteLen(stripped);
        result.hint = `Stripped ${result.strippedBytes} bytes of rendered topic index before writing; the index is rebuilt from topics/*.md on every injection and belongs in no file.`;
      }
      return result;
```

</details>

#### 缺口

- 没有相同任务的摘要费用和人工复核工作量
  **影响**：无法判断它是否比手工整理划算
  **进一步探讨**：在同模型上对照相同的无敏感样本文本，记录请求用量、误提议和审核时间

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 在什么条件下值得试用，如何检验更明确的记忆来源提示？

**研究主题**：采用判断、新假设与验证

#### 完整回答

先用双卡片和一个全局文件的隔离配置，给每个范围放不同标记，验证卡片覆盖、显式 none 仍可访问全局的情况和 disabledCards 开关。先只检查读取与提示，确认回退可理解后再对无敏感内容试摘要，并先备份受管理目录再落实候选。用户要读回改动文件再进入下一轮。读出处看不清、禁用状态仍携带意外文本、或不能恢复原文时，把项目说明留在人工审阅的显式文件中。

未来设计假设是在摘要建议旁为每条变化显示当前文本的作用域和行号，并单独标出即将写入的目标文件与覆盖片段，再由用户确认。现有摘要已把核心来源与相关主题传给模型，提议结果却主要按动作、主题和理由排版，且写入由后续工具按执行代理重新选地址；它们之间的错配是这个假设的依据。对同一组故意放置全局同名条目、换卡再保存的案例，比较有无区别标注时用户能否识别错误目标。错误率未下降或额外复核代价高于人工方法时，放弃方案。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:273-290](https://github.com/Scorp1o117/dsh-soul-md/blob/11bcb4cee3d00fb3d7a32d2228efb01c614901d5/index.js#L273-L290)

读取范围与写入目标均由当下代理和配置决定。

<details>
<summary>查看原文（18行）</summary>

```text
  const memoryScopes = (agent) => {
    if (cfg().memory?.scope === "global") return ["global"];
    const cardName = cardNameOf(agent);
    return cardName ? [cardName, "global"] : ["global"];
  };

  /** Writes use only the primary scope. */
  const memoryTarget = (agent, topic = "") => {
    const [scope] = memoryScopes(agent);
    return {
      ...memoryLayout.writeTarget(scope, { layered: layeredEnabled(), topic }),
      scope,
    };
  };

  /** First EXISTING memory along the chain (read/inject path). */
  const memoryReadChain = (agent, topic = "") => memoryLayout.readChain(memoryScopes(agent), {
    layered: layeredEnabled(),
```

</details>

**依据 2 · 源码核查**：[index.js:1000-1013](https://github.com/Scorp1o117/dsh-soul-md/blob/11bcb4cee3d00fb3d7a32d2228efb01c614901d5/index.js#L1000-L1013)

摘要回执是候选及依据的文本呈现。

<details>
<summary>查看原文（14行）</summary>

```text
        const raw = value.raw ? `\n\n原始输出：\n${value.raw}` : "";
        if (!value.candidates.length) {
          return [{ type: "text", text: `memory_digest: 没有候选（${ms} ms）。${note}${raw}` }];
        }
        const lines = value.candidates.map((c, i) => [
          `${i + 1}. [${c.action}] ${c.topic}${c.section ? ` / ${c.section}` : ""}`,
          c.reason ? `   why: ${c.reason}` : "",
          c.evidence ? `   evidence: ${c.evidence}` : "",
          c.content ? `   content: ${c.content}` : "",
        ].filter(Boolean).join("\n"));
        return [{
          type: "text",
          text: `memory_digest: ${value.candidates.length} 条候选（${ms} ms）——尚未写入，确认后用 memory_append / memory_rewrite 落地。${note}\n\n${lines.join("\n\n")}`,
        }];
```

</details>

**依据 3 · 源码核查**：[index.js:959-970](https://github.com/Scorp1o117/dsh-soul-md/blob/11bcb4cee3d00fb3d7a32d2228efb01c614901d5/index.js#L959-L970)

写入确认后有真实文件覆写和路径范围回执。

<details>
<summary>查看原文（12行）</summary>

```text
      const bytes = byteLen(content);
      if (bytes > (cfg().memory?.maxBytes ?? 1024 * 1024)) {
        throw new Error(`memory_rewrite: content exceeds maxBytes (${cfg().memory.maxBytes})`);
      }
      const target = memoryTarget(agent, topic);
      await ensureParent(target.file);
      requireMemoryEnabled(agent);
      await writeFile(target.file, content, "utf8");
      fileCache.delete(target.file);
      rememberTopic(agentOf(exec), target.scope, target.topic);
      const result = { bytes, scope: target.scope, topic: target.topic };
      if (stripped) {
```

</details>

#### 缺口

- 来源提示的帮助仅为设计假设
  **影响**：不得拿它支撑当前采用分
  **进一步探讨**：用双卡片和全局同名主题做盲标注对照

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
