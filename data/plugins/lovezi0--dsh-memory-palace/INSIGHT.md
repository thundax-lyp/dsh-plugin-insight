# DSH Memory Palace

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[dd30e71](https://github.com/lovezi0/dsh-memory-palace/tree/dd30e71838f99c56c7a80cd784f55e881177fcb9)

<!-- BEGIN META -->
[![GitHub ★ 32](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=32&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/lovezi0/dsh-memory-palace) [![npm 30d 5,378](https://img.shields.io/static/v1?label=npm+30d&message=5%2C378&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-memory-palace) [![最新发布 2026-11-17](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-17&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-memory-palace)
<!-- END META -->

> **功能**：在 DeepSeek Harness 中维护跨会话的用户和工作区 Markdown 记忆，并整理每日会话日志。

> **亮点**：将原生与伙伴 Markdown 文件接到 DSH 项目会话，使用宿主事件分别处理读取和整理。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：读目录和写目录优先级不同，同一文件的旧投影还可能继续可见。后台整理可调用模型服务，需要单独核对出口。[Q01](#research-q01) [Q02](#research-q02)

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
  - [Q01 · 下次对话能读到哪些文件，已有长会话编辑会立刻更新吗？](#detail-section-11)
  - [Q02 · 每轮的自动整理写到哪里，模型和失败状态怎么核对？](#detail-section-12)
  - [Q03 · 删除记忆怎样等到人类决定，哪里仍要手工核对？](#detail-section-13)
  - [Q04 · 什么用户值得在项目试用，如何检查文件自动维护是否降低交接负担？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：跨会话维护项目规则、希望人能直接编辑长期记录的 DSH 用户。

人工维护项目说明与日记，切换会话时按需读取。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 文件投影 | 将用户与项目记忆送入会话 | 使用当前文件身份，历史可有旧快照 |
| 整理日志 | 后台模型维护每日日志 | 需要有效模型和项目目录 |
| 删除预览 | 检查实际候选并申请宿主批准 | 数据留存和宿主弹窗分别确认 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Web 及宿主 LLM 与工具 | 必需 | 插件挂载和模型维护 | 使用人工文档 |
| 可编辑项目目录 | 工作区维护必需 | 保留可读文件 | 不应启用自动写盘 |
| 宿主批准 | 真实删除必需 | 确认目标操作 | 停在预览 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户创建独立项目和样例 | 明确用户级和项目级范围 |
| 跨会话 | 检查投影与实际落盘 | 能查到生效文件 |
| 退出 | 用户停用并保留必要文档 | 核对后续会话无新的写入 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 配置和备份空间 | 核模型及路径 | 投入未测 |
| 持续 | 模型和本地日志 | 审阅与修订记忆 | 请求金额未知 |
| 失败恢复 | 原文件与备份 | 检查桥接目录及旧会话 | 无实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 跨会话延续 | 按文件身份投影 | 交接准确率 |
| 写盘维护 | 会话结算驱动并按目录写入 | 失败后内容完整性 |

> **思考**：读目录和写目录优先级不同，同一文件的旧投影还可能继续可见。后台整理可调用模型服务，需要单独核对出口。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：将原生与伙伴 Markdown 文件接到 DSH 项目会话，使用宿主事件分别处理读取和整理。[Q01](#research-q01) [Q02](#research-q02)

减小不同会话共享错误路径的风险，保留静默模式和日志门控。独立核对读、写和删除历史。

<a id="detail-section-5"></a>

### 1.4 主要限制

读目录和写目录优先级不同，同一文件的旧投影还可能继续可见。后台整理可调用模型服务，需要单独核对出口。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

从无敏感测试项目开始，用独立编辑器对照磁盘和新会话。桥接目录或出站模型拿不准时回到人工维护。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持会话投影、自动整理和删除批准请求。实际日志质量和宿主权限未验证。

- 已检查：作者 README、包清单、源码路径 README.md、package.json、cordis.patch.yml、lib/common/paths.mjs、lib/projection.mjs、lib/index.js、lib/hybrid/subagent.mjs、lib/tools.mjs 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅查固定源码，未运行真实目标、宿主、模型或文件变更。
- 下一步：将人工交接与自动投影对照，分别加入改写、错误和静默样例。

**分析版本**

- **仓库**：[lovezi0/dsh-memory-palace](https://github.com/lovezi0/dsh-memory-palace)
- **版本号**：1.8.6（[固定提交 dd30e71](https://github.com/lovezi0/dsh-memory-palace/tree/dd30e71838f99c56c7a80cd784f55e881177fcb9)）
- **版本日期**：2026-11-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

为自动记录增加可核的来源及范围说明，比较能否减少读错快照的情况。[Q04](#research-q04)

将人工交接与自动投影对照，分别加入改写、错误和静默样例。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 5 | 824 | — | — | 16840 |
| .mjs | source | 35 | 6315 | 4590 | 1469 | — |
| .js | source | 9 | 2525 | 1903 | 533 | — |
| .mjs | test | 10 | 3299 | 2729 | 333 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/lovezi0/dsh-memory-palace/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=1&color=737b86&logo=github)](https://github.com/lovezi0/dsh-memory-palace/issues?q=is%3Aissue+created%3A2026-11-02T02%3A09%3A25.610Z..2026-12-02T02%3A09%3A25.610Z) [![近30天关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/lovezi0/dsh-memory-palace/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T02%3A09%3A25.610Z..2026-12-02T02%3A09%3A25.610Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：DSH 用户怎样让跨会话 Markdown 记忆延续工程约定，如何核对文件范围、自动维护和人类确认？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 下次对话能读到哪些文件，已有长会话编辑会立刻更新吗？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

同一项目重复交接时，用户可将跨项目偏好写在用户文件，把项目规则放项目文件。区别于每次手动粘贴，插件在宿主准入后构造用户、项目及当日日志投影。项目依据当前会话 cwd，读取先看 DSH，再叠加已有的 WorkBuddy/CodeBuddy 目录。加入前按文件身份和现有消息表面去重，因此同一文件在当前可见表面已经出现时，即使磁盘内容改变也不会立刻附新副本。以后压缩移除原投影时才有重新加入的机会。静默/停用可跳过构建，不能据此推导以前已经保存到会话的内容消失。

#### 证据与依据

**依据 1 · 源码核查**：[lib/common/paths.mjs:23-36](https://github.com/lovezi0/dsh-memory-palace/blob/dd30e71838f99c56c7a80cd784f55e881177fcb9/lib/common/paths.mjs#L23-L36)

项目读取顺序和路径。

<details>
<summary>查看原文（14行）</summary>

```text
  // 读取源：dsh 原生目录恒在首位（不设 existsSync 门槛——即便每日日志目录尚未创建，
  // 也要能读到同级的 .deepseek-harness/MEMORY.md），其后叠加磁盘上已存在的 buddy 目录。
  // 修复：旧实现是「目录级排他」——buddyDirs() 命中即 return b，导致项目同时存在
  // .workbuddy/memory（哪怕只有日志、无 MEMORY.md）时，.deepseek-harness/MEMORY.md 既读不到
  // 也写不进、长期静默失效。现改为「dsh 优先 + buddy 叠加」，两者都可被读到。
  // 顺序定义：[.deepseek-harness > .workbuddy > .codebuddy]
  function readDirs(cwd = activeCwd()) {
    const c = cfg();
    if (!c.enabled) return [];
    const out = [];
    const d = cwd ? join(cwd, c.workspaceMemoryDir) : null;
    if (d) out.push(d);
    out.push(...buddyDirs(cwd));
    return out;
```

</details>

**依据 2 · 源码核查**：[lib/projection.mjs:108-151](https://github.com/lovezi0/dsh-memory-palace/blob/dd30e71838f99c56c7a80cd784f55e881177fcb9/lib/projection.mjs#L108-L151)

按会话路径构造各层记忆。

<details>
<summary>查看原文（44行）</summary>

```text
export function buildProjections({ getConfig, paths, session, isSilent, skipProjectSide = false }) {
  const cfg = getConfig();
  if (!cfg.enabled) return [];
  // 静默会话（极简模式等）不投影——投影消息是**常驻历史**，比 section 更"重"：
  // 它要一路吃 token 直到 compaction，正是"裸测环境"最不该有的东西。
  if (isSilent?.(session)) return [];
  const out = [];
  // 用户级 MEMORY.md（**始终投影**——skipProjectSide 只针对项目级与今日日志，用户级不受重整影响）
  const userFile = expandHome(cfg.userMemoryPath);
  const userText = readMdSync(userFile);
  if (userText) {
    // 修复：先剥墓碑/标签再裁剪——旧顺序 budgetClip 在内层，墓碑先消耗
    // 预算再被外层剥掉 = 白白挤掉有效条目。三处（用户级/项目级/今日日志）同此顺序。
    const clipped = budgetClip(stripDeletedLines(stripSmartTag(userText)), cfg.userBudgetChars);
    const msg = buildProjection(clipped, `# 用户级记忆 (${toHomeShort(userFile)})`);
    if (msg) out.push(msg);
  }
  // 命令 /memory_reorganize 触发的请求**首步**跳过项目级 MEMORY.md 与今日日志投影
  // （agent 正在自行读文件重整，投影旧内容纯属冗余）；用户级照常。
  if (!skipProjectSide) {
    // 项目级 MEMORY.md：按 readDirs 顺序（dsh 优先叠加 buddy），同一文件路径只取一次。
    // 显式透传当前会话 cwd，避免依赖闭包 activeCwd 造成多会话并发/切换工作区时记忆串台
    const seen = new Set();
    const cwd = session?.header?.cwd;
    for (const dir of paths.readDirs(cwd)) {
      for (const file of paths.memoryReadCandidates(dir, cwd)) {
        if (seen.has(file)) continue;
        seen.add(file);
        const text = readMdSync(file);
        if (!text) continue;
        const clipped = budgetClip(stripDeletedLines(stripSmartTag(text)), cfg.workspaceBudgetChars);
        const msg = buildProjection(clipped, `# 项目级记忆 (${toHomeShort(file)})`);
        if (msg) out.push(msg);
      }
    }
    // 今日工作日志。heading 沿用原 section 格式，
    // 天然含日期与目录 → 跨天 / 换目录自动成为新身份。预算沿用 workspaceBudgetChars，
    // 与项目级 MEMORY.md 各自独立 budgetClip，互不挤占。
    for (const dir of paths.readDirs(cwd)) {
      const text = readMdSync(join(dir, `${todayISO()}.md`));
      if (!text) continue;
      const clipped = budgetClip(stripDeletedLines(stripSmartTag(text)), cfg.workspaceBudgetChars);
      const msg = buildProjection(clipped, `# 今日工作日志 (${todayISO()} @ ${toHomeShort(dir)})`);
      if (msg) out.push(msg);
```

</details>

**依据 3 · 源码核查**：[lib/projection.mjs:162-187](https://github.com/lovezi0/dsh-memory-palace/blob/dd30e71838f99c56c7a80cd784f55e881177fcb9/lib/projection.mjs#L162-L187)

按准入与文件身份去重、插入。

<details>
<summary>查看原文（26行）</summary>

```text
export function registerProjection({ ctx, getConfig, paths, isSilent, skipProjectSide, logger }) {
  ctx.on("agent/pre-step", async ({ agent, messages, step, signal }, next) => {
    // 先让瀑布流继续，拿到宿主与其他插件合成后的决策——投影要折叠进它的 messages。
    const decision = await next();
    try {
      signal?.throwIfAborted?.();
      if (decision.kind !== "enter") return decision;
      const session = agent?.session;
      // 静默会话（极简模式等）不投影。放在 next() 之后、构造之前，成本最低。
      if (isSilent?.(session)) return decision;
      // 命令 /memory_reorganize 触发请求的首步 → 只投影用户级记忆
      // （命中即清除的消费语义在 index.mjs 的回调里，此处只问结果）。
      const skipSide = skipProjectSide?.(session) === true;
      const desired = buildProjections({ getConfig, paths, session, isSilent, skipProjectSide: skipSide });
      if (!desired.length) return decision;
      // 逐条去重（按**文件身份**、非内容）：已被本步 messages 覆盖、或已在 surface 上的，跳过。
      const pending = desired.filter((msg) =>
        !messages.some((m) => sameProjectionIdentity(m, msg))
        && !decision.messages.some((m) => sameProjectionIdentity(m, msg))
        && !alreadyOnSurface(session, msg));
      if (!pending.length) return decision;
      // 折叠位置：紧跟在"本步被认领的消息"之后，使直接提示在前、驱动追加的 runtime context 在后。
      // 照抄 agent-instructions：lastClaimedIndex 可能为 -1（本步无认领消息），此时插到最前。
      const lastClaimedIndex = decision.messages.findLastIndex((m) => messages.includes(m));
      const entered = decision.messages.toSpliced(lastClaimedIndex + 1, 0, ...pending);
      return { ...decision, messages: entered };
```

</details>

#### 缺口

- 真实用户能否分清当前文件与历史快照未试
  **影响**：已有会话中的陈旧规则可能需要显式复核
  **进一步探讨**：两个临时工作区编辑同名文件，对比新会话和压缩后的可见内容。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 每轮的自动整理写到哪里，模型和失败状态怎么核对？

**研究主题**：功能与机制、依赖、兼容与流程、效果与总成本

#### 完整回答

已绑定的会话通过计划模式、启用、静默和目标目录筛选后，后台组织该会话的写入。桥接配置命中时写到现存的伙伴目录，可能同步多个；没有伙伴目录才写 DSH 默认目录。这与先读原生目录的顺序不同，过时与同步状态需要单独比较。子代理通过宿主 LLM 请求维护每日日志，用按会话分开的断点，代码注释约定失败不推进并待后续结算；这不等同于本轮项目记忆已保存。模型可能不是本地，文件式持久化仅描述存储形式，转录内容及调用出口还要独立核实。

#### 证据与依据

**依据 1 · 源码核查**：[lib/common/paths.mjs:17-46](https://github.com/lovezi0/dsh-memory-palace/blob/dd30e71838f99c56c7a80cd784f55e881177fcb9/lib/common/paths.mjs#L17-L46)

伙伴目录识别及读写不对称。

<details>
<summary>查看原文（30行）</summary>

```text
    const c = cfg();
    if (!c.enabled || !c.bridgeBuddyMemory || !cwd) return [];
    return c.buddyWorkspaceMemoryDirs
      .map((rel) => join(cwd, rel))
      .filter((d) => existsSync(d));
  }
  // 读取源：dsh 原生目录恒在首位（不设 existsSync 门槛——即便每日日志目录尚未创建，
  // 也要能读到同级的 .deepseek-harness/MEMORY.md），其后叠加磁盘上已存在的 buddy 目录。
  // 修复：旧实现是「目录级排他」——buddyDirs() 命中即 return b，导致项目同时存在
  // .workbuddy/memory（哪怕只有日志、无 MEMORY.md）时，.deepseek-harness/MEMORY.md 既读不到
  // 也写不进、长期静默失效。现改为「dsh 优先 + buddy 叠加」，两者都可被读到。
  // 顺序定义：[.deepseek-harness > .workbuddy > .codebuddy]
  function readDirs(cwd = activeCwd()) {
    const c = cfg();
    if (!c.enabled) return [];
    const out = [];
    const d = cwd ? join(cwd, c.workspaceMemoryDir) : null;
    if (d) out.push(d);
    out.push(...buddyDirs(cwd));
    return out;
  }
  // 写入目标：存在 buddy 目录则全部同步写入；否则回退 dsh 目录（按需创建）。
  // 写入优先级保持 buddy 优先不变（读 dsh 优先 / 写 buddy 优先，读写刻意不对称）。
  function writeDirs(cwd = activeCwd()) {
    const c = cfg();
    if (!c.enabled) return [];
    const b = buddyDirs(cwd);
    if (b.length) return b;
    const d = cwd ? join(cwd, c.workspaceMemoryDir) : null;
    return d ? [d] : [];
```

</details>

**依据 2 · 源码核查**：[lib/index.js:653-695](https://github.com/lovezi0/dsh-memory-palace/blob/dd30e71838f99c56c7a80cd784f55e881177fcb9/lib/index.js#L653-L695)

结算和会话独立断点，自动交给子代理。

<details>
<summary>查看原文（43行）</summary>

```text
  // ---------- 结算一个完整 request：交给记忆子代理写今日日志（不在此处做任何直接写入） ----------
  // 原「防闲聊闸门 + 轻量兜底 + 错误捕获」（plugin）、「LLM 摘要分派」（smart）
  // 与「记忆写入总开关」(summarize) 均已删除，本函数收敛为单一路径：前置闸门 → 算错误信号 → 子代理。
  async function _settle(capturedTurn, isError, sid, boundSession) {
    // 会话身份只取入参，**不回落**全局 state.activeSession：
    // 宿主 session/event 的 session 参数恒为非空 Session 实例，bound.session 在生产路径不会缺失；
    // 而回落全局会拿到"最近活跃的另一个会话"→ cwd 错 → 内容写进别的项目日志（issue #3 复发路径）。
    // 真缺失时宁可跳过（下方 writeDirs(null) 返回空数组 → 提前 return），绝不写错地方。
    const session = boundSession;
    if (!session) return;
    // 计划模式禁写（硬编码默认，无开关）：plan 模式是**会话级**状态 → 只拦该会话本身；写入路径在此一处拦截
    if (planModeOf(state, session)) return;
    const cfg = source();
    if (!cfg.enabled) return;
    // 静默会话（极简等预设）不写任何记忆——记忆子代理在此一处提前返回。
    if (isSessionSilent(session)) return;
    const cwd = session?.header?.cwd ?? null;
    const dirs = paths.writeDirs(cwd);
    if (!dirs.length) return;

    // 错误信号：request 级终态错误（任一 turn/end reason.kind==='error'）或 工具/代码执行期错误。
    // 只作布尔传给子代理（错误现象本身在对话里，子代理自己看得到）——原 plugin 模式据此写
    // MEMORY.md 的 `in-session 错误` 行，该链路已随 plugin 模式删除。
    const effectiveIsError = isError || !!extractToolErrorText(capturedTurn);

    // 原「记忆写入总开关」(summarize) 已删除——走到这里即写入。
    // 停写只剩两条路：`enabled=false`（profile config）与 `silentPresets` 命中（会话预设级静默），二者均在上方拦截。
    // hybrid：记忆子代理每轮必跑（定案——不走内容闸门；plan 模式与静默会话在上方已拦）。
    // 失败【不】降级为任何轻量写入——
    // 子代理内部不推进断点，下一次 turn/end 自动补蒸。
    void hybrid
      .runMemorySubagent({
        ctx,
        getConfig: () => source(),
        paths,
        state,
        session,
        dirs,
        isError: effectiveIsError,
        logger,
        // 断点按会话分桶：全局单值在并发会话下会被互相重置，导致子代理静默 noop、日志不落盘。
        getSeq: () => state.seqBySession.get(sid) ?? session?.firstLiveSeq ?? 0,
        setSeq: (v) => state.seqBySession.set(sid, v),
```

</details>

**依据 3 · 源码核查**：[lib/index.js:697-705](https://github.com/lovezi0/dsh-memory-palace/blob/dd30e71838f99c56c7a80cd784f55e881177fcb9/lib/index.js#L697-L705)

终态记录受日志开关控制。

```text
      .then((r) => {
        // 终态台账：每轮结算留一行（info 级 → info.log），把子代理结果与其已算好的
        // 统计量落盘。原先这些量算完即弃，导致「本轮跑没跑、成没成、写了几条」无从查证。
        // 写入本身同样受 distillDebugLog 门控（emit 内部判定），失败静默、绝不影响主流程。
        logger.for(sid, "subagent").info(`done ok=${!!r?.ok} mode=${r?.mode ?? "?"}`, {
          ...(r?.stats ?? {}), cwd: cwd ?? "", isError: effectiveIsError,
        });
      })
      .catch(() => {});
```

**依据 4 · 源码核查**：[lib/hybrid/subagent.mjs:57-72](https://github.com/lovezi0/dsh-memory-palace/blob/dd30e71838f99c56c7a80cd784f55e881177fcb9/lib/hybrid/subagent.mjs#L57-L72)

后台组织宿主模型流。

<details>
<summary>查看原文（16行）</summary>

```text
// 无法判断慢在网关排队还是模型生成。
async function streamTurn(ctx, params, timeoutMs) {
  const signal = AbortSignal.timeout(timeoutMs);
  const t0 = Date.now();
  let chunks = 0;
  let deltaChars = 0;
  let tFirstChunk = null;
  const res = ctx.llm.stream({ ...params, signal });
  const asm = new BlockAssembler();
  for await (const ch of res) {
    signal.throwIfAborted();
    chunks++;
    deltaChars += ch.text?.length || 0;
    if (tFirstChunk === null) tFirstChunk = Date.now() - t0;
    asm.push(ch);
  }
```

</details>

#### 缺口

- 分派失败后的后续写回、运行耗时与费用均未验证
  **影响**：需观察日志和磁盘，不能只看主会话完成
  **进一步探讨**：使用受控模型模拟失败和成功，检查两个工作区和多个伙伴目录。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 删除记忆怎样等到人类决定，哪里仍要手工核对？

**研究主题**：缺陷与关键质疑、工程质量与复用、依赖、兼容与流程

#### 完整回答

删除工具的预览分支由工具自身提供候选；请求确实执行删除时，宿主工具前置事件重新查候选，有匹配时返回 ask 给宿主批准流程，预览失败则拒绝。计划模式以实际会话判定，对已列出的写工具返回 deny。批准的对象、实际候选文件以及最后落盘是不同状态，需验证真正宿主是否装好了许可处理。与普通直接编辑 Markdown 不同，宿主能替特定工具发起批准；人工文件编辑不通过该工具前置约束，且标删和彻底擦除需要逐层区分。

#### 证据与依据

**依据 1 · 源码核查**：[lib/tools.mjs:449-485](https://github.com/lovezi0/dsh-memory-palace/blob/dd30e71838f99c56c7a80cd784f55e881177fcb9/lib/tools.mjs#L449-L485)

计划模式拦截和删除 ask/deny。

<details>
<summary>查看原文（37行）</summary>

```text
  // 删除记忆的硬确认闸门：把"实际删除（confirm:true）"路由到 harness 原生确认弹窗。
  // 这用到 dsh-tools 的 `tools/pre-execute` 事件瀑布 + dsh-user-approval 的 `approval.request` 弹窗
  // （即删除用户记忆时你看到的「沙箱授权弹窗」）——比两阶段的 AI 级 confirm:true 更可靠：
  // 即便模型误传 confirm:true，没有真人点击弹窗允许也绝不会真正删除。
  // 预览（confirm 省略或为 false）直接放行、不弹窗，由 execute 返回候选供 AI 转述、供用户选择删哪几条。
  // 计划模式禁写（硬编码默认，无开关）：三个写工具统一 deny（连预览/确认都拦），仅禁写不禁读。
  const WRITE_TOOLS = new Set(["memory_note", "memory_note_user", "memory_delete"]);
  ctx.on("tools/pre-execute", async (exec, next) => {
    const name = exec?.name;
    // plan 模式禁写：三个写工具一律 deny，连预览/确认都拦。
    // 按**会话**判定（plan 模式是会话级状态，见 common/planmode.mjs）——别的会话进 plan 不该 deny 本会话。
    if (planModeOf(state, exec?.agent?.session) && WRITE_TOOLS.has(name)) {
      return { kind: "deny", reason: "plan 模式下禁止写入记忆" };
    }
    if (name !== "memory_delete") return next();
    const a = (exec.arguments && typeof exec.arguments === "object") ? exec.arguments : {};
    const confirm = a.confirm === true;
    if (!confirm) return next(); // 预览阶段：只查不删，无需弹窗
    const level = (a.level || "user").toLowerCase();
    if (!["user", "project", "daily"].includes(level)) return next();
    const match = (a.match || "").trim();
    if (!match) return next();
    try {
      const candidates = await deleteCandidates(level, sessionCwd(exec));
      const matches = [];
      for (const cand of candidates) {
        const found = findMatches(cand.file, match, cand.tier, cand.path);
        for (const f of found) matches.push(f);
      }
      // 没匹配到就不弹窗，放行后由 execute 回"未找到"
      if (matches.length === 0) return next();
      const reason = buildConfirmPrompt(level, match, matches);
      return { kind: "ask", reason };
    } catch (err) {
      // 预览失败按拒绝处理，宁可不让删也不误删
      return { kind: "deny", reason: `删除前预览失败，已阻止删除：${err?.message || String(err)}` };
    }
```

</details>

**依据 2 · 源码核查**：[lib/projection.mjs:117-121](https://github.com/lovezi0/dsh-memory-palace/blob/dd30e71838f99c56c7a80cd784f55e881177fcb9/lib/projection.mjs#L117-L121)

读取投影前过滤删除标记。

```text
  const userText = readMdSync(userFile);
  if (userText) {
    // 修复：先剥墓碑/标签再裁剪——旧顺序 budgetClip 在内层，墓碑先消耗
    // 预算再被外层剥掉 = 白白挤掉有效条目。三处（用户级/项目级/今日日志）同此顺序。
    const clipped = budgetClip(stripDeletedLines(stripSmartTag(userText)), cfg.userBudgetChars);
```

**依据 3 · 作者声明**：[README.md:57-69](https://github.com/lovezi0/dsh-memory-palace/blob/dd30e71838f99c56c7a80cd784f55e881177fcb9/README.md#L57-L69)

作者分别描述日志、删除、写入与重整。

<details>
<summary>查看原文（13行）</summary>

```text
日志文件头统一为日期标题，写入时自动补齐（历史文件不回填）。日志由子代理维护、**永不过期不删**（作为可追溯的证据层）。

**工具**——AI 在对话中按需调用：

| 工具 | 层级 | 作用 |
|---|---|---|
| `memory_note` | 项目级 | 章节化写入当前项目全部目标 `MEMORY.md`（同 `memory_write` 格式；`section` 可选，默认「项目约定」；同章节去重） |
| `memory_note_user` | 用户级 | 章节化写入 `~/.deepseek-harness/MEMORY.md`（与项目级同构；`section` 可选，默认「用户偏好」；同章节去重） |
| `memory_read` | 按需 | 读取记忆。`scope` 默认 `memory`（用户级 + 项目级）；可选 `project`（仅项目级，与 `memory_write` 的写侧 scope 同名）/ `today` / `yesterday` / `daily`（近三天日志）/ `all`（长期记忆 + 日志） |
| `memory_delete` | 用户级/项目级/每日级 | 按内容删除记忆条目（两阶段确认：先预览匹配位置与内容，用户确认后再删；删除动作经 harness 原生确认弹窗硬闸门，真人点允许才真正执行） |
| `memory_write` | 项目级/用户级 | 章节化写入：章节存在则末尾追加，不存在则新建章节（章节化格式规范） |
| `memory_update_section` | 项目级/用户级 | 整章节精确替换/单条标记删除：oldText 归一化精确匹配防 stale，失败拒绝并回显实际内容 |
| `memory_reorganize` | 仅项目级 | 全量重整 MEMORY.md：双门禁（超出注入预算 且 距上次重整 ≥ 冷却天数）机器校验，原子替换 + 时间戳注释，用户确认弹窗 |
```

</details>

#### 缺口

- 完整宿主批准失败、标删后的历史留存和文件冲突未验证
  **影响**：无法从不再注入推断所有磁盘与历史副本已清理
  **进一步探讨**：在虚构项目仅核对拒绝、批准与读回三个结果。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么用户值得在项目试用，如何检查文件自动维护是否降低交接负担？

**研究主题**：新假设与验证、采用判断、效果与总成本

#### 完整回答

已有可编辑项目说明的维护者可以先用虚构内容开启两次会话，比较人工交接所需时间、记忆记录的范围及是否含已废弃规则。首次包括临时 profile、备份和普通模型；持续需要访问模型及核对每日日志。失败时恢复原文件并检查有没有写到桥接目录，验证退出后新会话不再注入。可试验在记录事件旁另保留精简的来源文件、范围与生成步骤摘要，测量用户是否更准确区分老会话快照和磁盘现状。若仍出现陈旧规则或无适当模型/数据授权，则继续用仓库文档。

#### 证据与依据

**依据 1 · 源码核查**：[lib/projection.mjs:174-187](https://github.com/lovezi0/dsh-memory-palace/blob/dd30e71838f99c56c7a80cd784f55e881177fcb9/lib/projection.mjs#L174-L187)

按身份注入的边界供做对照。

<details>
<summary>查看原文（14行）</summary>

```text
      const skipSide = skipProjectSide?.(session) === true;
      const desired = buildProjections({ getConfig, paths, session, isSilent, skipProjectSide: skipSide });
      if (!desired.length) return decision;
      // 逐条去重（按**文件身份**、非内容）：已被本步 messages 覆盖、或已在 surface 上的，跳过。
      const pending = desired.filter((msg) =>
        !messages.some((m) => sameProjectionIdentity(m, msg))
        && !decision.messages.some((m) => sameProjectionIdentity(m, msg))
        && !alreadyOnSurface(session, msg));
      if (!pending.length) return decision;
      // 折叠位置：紧跟在"本步被认领的消息"之后，使直接提示在前、驱动追加的 runtime context 在后。
      // 照抄 agent-instructions：lastClaimedIndex 可能为 -1（本步无认领消息），此时插到最前。
      const lastClaimedIndex = decision.messages.findLastIndex((m) => messages.includes(m));
      const entered = decision.messages.toSpliced(lastClaimedIndex + 1, 0, ...pending);
      return { ...decision, messages: entered };
```

</details>

**依据 2 · 源码核查**：[lib/index.js:683-705](https://github.com/lovezi0/dsh-memory-palace/blob/dd30e71838f99c56c7a80cd784f55e881177fcb9/lib/index.js#L683-L705)

模型整理及实际写入结果需要观测。

<details>
<summary>查看原文（23行）</summary>

```text
    void hybrid
      .runMemorySubagent({
        ctx,
        getConfig: () => source(),
        paths,
        state,
        session,
        dirs,
        isError: effectiveIsError,
        logger,
        // 断点按会话分桶：全局单值在并发会话下会被互相重置，导致子代理静默 noop、日志不落盘。
        getSeq: () => state.seqBySession.get(sid) ?? session?.firstLiveSeq ?? 0,
        setSeq: (v) => state.seqBySession.set(sid, v),
      })
      .then((r) => {
        // 终态台账：每轮结算留一行（info 级 → info.log），把子代理结果与其已算好的
        // 统计量落盘。原先这些量算完即弃，导致「本轮跑没跑、成没成、写了几条」无从查证。
        // 写入本身同样受 distillDebugLog 门控（emit 内部判定），失败静默、绝不影响主流程。
        logger.for(sid, "subagent").info(`done ok=${!!r?.ok} mode=${r?.mode ?? "?"}`, {
          ...(r?.stats ?? {}), cwd: cwd ?? "", isError: effectiveIsError,
        });
      })
      .catch(() => {});
```

</details>

**依据 3 · 源码核查**：[lib/common/paths.mjs:38-46](https://github.com/lovezi0/dsh-memory-palace/blob/dd30e71838f99c56c7a80cd784f55e881177fcb9/lib/common/paths.mjs#L38-L46)

退出时要核桥接路径。

```text
  // 写入目标：存在 buddy 目录则全部同步写入；否则回退 dsh 目录（按需创建）。
  // 写入优先级保持 buddy 优先不变（读 dsh 优先 / 写 buddy 优先，读写刻意不对称）。
  function writeDirs(cwd = activeCwd()) {
    const c = cfg();
    if (!c.enabled) return [];
    const b = buddyDirs(cwd);
    if (b.length) return b;
    const d = cwd ? join(cwd, c.workspaceMemoryDir) : null;
    return d ? [d] : [];
```

#### 缺口

- 真实交接准确率、成本和备份工作量未测
  **影响**：有效试用限于独立项目和低敏数据
  **进一步探讨**：比较误采旧规则及人工清理时间。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
