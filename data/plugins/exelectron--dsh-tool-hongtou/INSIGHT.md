# DSH 红头公文工具

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[f193135](https://github.com/ExElectron/dsh-tool-hongtou/tree/f1931356f1ef4cc95e476d9216d7c2f6cfd862d4)

<!-- BEGIN META -->
[![GitHub ★ 27](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=27&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ExElectron/dsh-tool-hongtou) [![npm 30d 256](https://img.shields.io/static/v1?label=npm+30d&message=256&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-tool-hongtou) [![最新发布 2026-08-22](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-22&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-tool-hongtou)
<!-- END META -->

> **功能**：把当前 DSH 会话生成 Word 2003 XML 公文草稿。

> **亮点**：[Q01](#research-q01) 聊天到结构提纲和文件走同一命令，[Q02](#research-q02) 模型失败后仍可呈现草稿来源。

> **主要限制**：[Q03](#research-q03) XML 通过只表示若干预期格式标记存在。嵌入图样没有签发授权，仍要独立检查内容、实际版式和发布资格。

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
  - [Q01 · 命令读取哪些输入，什么情况下会向模型发送？](#detail-section-11)
  - [Q02 · 模型失败如何继续，最终草稿来源怎样回读？](#detail-section-12)
  - [Q03 · XML 通过校验后可以作为正式发布依据吗？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要将授权会话内容整理为可人工审校的固定格式文档。

人工回看对话并套用 Word 模板。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 草稿提炼 | 整理会话 | 会话须有事件 |
| 模板渲染 | 生成 XML | 视觉和内容待人工核查 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 会话 | 必要 | 读取事件 | 无事件时拒绝 |
| 模型 | 可选 | 拟制提纲 | 确定性回退 |
| 兼容的阅读器和字体 | 查验必要 | 查看版式 | 显示可能出入 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 创建授权示例会话 | 已有有效事件 |
| 生成 | 识别拟制方式 | 确认落盘位置 |
| 审阅 | 人工对照事实和版式 | 错漏退回草稿 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | DSH 和文档阅读器 | 确认模板适用 | 未测 |
| 持续 | 模型或本地回退 | 人工审校 | 费用未测 |
| 恢复 | 保留会话 | 手工套版 | 未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 草稿交付 | 有 XML 生成流程 | 可用排版与准确性未知 |
| 可查来源 | 返回提炼方式和事件数 | 不能替代事实核对 |

> **思考**：[Q03](#research-q03) XML 通过只表示若干预期格式标记存在。嵌入图样没有签发授权，仍要独立检查内容、实际版式和发布资格。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 聊天到结构提纲和文件走同一命令，[Q02](#research-q02) 模型失败后仍可呈现草稿来源。

[Q02](#research-q02) 对无效模型提纲的捕获分支尝试给 const 变量赋值，会落入外部确定性提炼。代码中的两次尝试上限不能直接解释为已完成两次。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) XML 通过只表示若干预期格式标记存在。嵌入图样没有签发授权，仍要独立检查内容、实际版式和发布资格。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 只把生成件当作无章草稿，用虚构或明确授权的资料对照实际打开结果和人工套版。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

[Q01](#research-q01) 聊天到结构提纲和文件走同一命令，[Q02](#research-q02) 模型失败后仍可呈现草稿来源。 未生成文件或调用模型，Office 与 WPS 显示未验证。

- 已检查：作者 README、包清单、源码路径 lib/index.js、lib/phase2-render.js、lib/phase1-llm.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 Host 命令和文档生成链。
- 下一步：未生成文件或调用模型，Office 与 WPS 显示未验证。

**分析版本**

- **仓库**：[ExElectron/dsh-tool-hongtou](https://github.com/ExElectron/dsh-tool-hongtou)
- **版本号**：0.2.0（[固定提交 f193135](https://github.com/ExElectron/dsh-tool-hongtou/tree/f1931356f1ef4cc95e476d9216d7c2f6cfd862d4)）
- **版本日期**：2026-09-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 对照人工套版的返修次数和事实错漏。

未生成文件或调用模型，Office 与 WPS 显示未验证。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 2 | 116 | — | — | 1380 |
| .js | source | 6 | 842 | 688 | 96 | — |
| .js | test | 6 | 433 | 389 | 11 | — |

</details>

**活跃度**

[![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/ExElectron/dsh-tool-hongtou/issues?q=is%3Aissue+created%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/ExElectron/dsh-tool-hongtou/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z)

暂未获取：Issue 未关闭。

统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：确认从会话到 XML 的处理、回退、输出和人工查验边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 命令读取哪些输入，什么情况下会向模型发送？

**研究主题**：场景与需求、依赖、兼容与流程、功能与机制

#### 完整回答

用 DSH 整理会话纪要的授权编辑人员可从当前交互发起草稿生成。入口取会话标识和命令事由，还从会话查询服务读取事件；无事件时明确拒绝。模型分支优先取当前请求的模型路由，再看 Agent 的路由，并把序列化日志及事由编入模型消息。日志超长时保留头尾，省略中段，因此转述不能代表完整事实。事件统计从原始事件集计数，也不能用来证明模型读到每个事件。未核实部署中的模型端点和保留条件，也没有在此命令路径看到独立的外发审批。比较简单的人工整理方式时，应先由执行者确认自己有权使用该会话及接收方，只选择虚构记录核对输入。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:64-76](https://github.com/ExElectron/dsh-tool-hongtou/blob/f1931356f1ef4cc95e476d9216d7c2f6cfd862d4/lib/index.js#L64-L76)

读取当前会话并拒绝空事件。

<details>
<summary>查看原文（13行）</summary>

```text
async function run(ctx, invocation) {
  const agent = invocation.agent;
  const sessionId = agent?.session?.id;
  const date = new Date();
  const subjectRaw = invocation.rawInput.trim();
  const subject = subjectRaw || "当前会话事项办理情况";

  const snapshot = await ctx.sessionQuery.readSession(sessionId);
  const events = Array.isArray(snapshot?.events) ? snapshot.events : [];
  if (events.length === 0) {
    return { kind: "error", text: "当前会话尚未产生任何事件记录，无法生成公文。请先完成至少一轮对话后重试。" };
  }

```

</details>

**依据 2 · 源码核查**：[lib/index.js:120-126](https://github.com/ExElectron/dsh-tool-hongtou/blob/f1931356f1ef4cc95e476d9216d7c2f6cfd862d4/lib/index.js#L120-L126)

命令注册和入口。

```text
function apply(ctx) {
  ctx.commands.register({
    name: "hongtou",
    description: "将当前会话完整上下文生成为红头公文 Word 2003 XML",
    input: { hint: "[事由/标题]" },
    handler: (invocation) => run(ctx, invocation),
  });
```

**依据 3 · 源码核查**：[lib/phase1-llm.js:39-59](https://github.com/ExElectron/dsh-tool-hongtou/blob/f1931356f1ef4cc95e476d9216d7c2f6cfd862d4/lib/phase1-llm.js#L39-L59)

从现有路由发另外一次模型请求。

<details>
<summary>查看原文（21行）</summary>

````text
function targetFromAgent(agent) {
  const current = agent?.session?.requestHeader?.()?.config;
  if (current?.provider && current?.model) return { provider: current.provider, model: current.model };
  if (agent?.options?.provider && agent?.options?.model) return { provider: agent.options.provider, model: agent.options.model };
  return null;
}

async function requestJson(ctx, target, system, user) {
  const messages = [
    { id: `hongtou-${Date.now()}-system`, role: "system", source: { kind: "plugin", plugin: "dsh-hongtou" }, content: [{ type: "text", text: system }] },
    { id: `hongtou-${Date.now()}`, role: "user", source: { kind: "plugin", plugin: "dsh-hongtou", form: "notice", summary: "拟制红头公文提纲" }, content: [{ type: "text", text: user }] },
  ];
  let output = "";
  let failure = null;
  for await (const chunk of ctx.llm.stream({
    ...target,
    messages,
    maxTokens: 5000,
    temperature: 0.2,
    stop: ["```"],
  })) {
````

</details>

**依据 4 · 源码核查**：[lib/phase1-llm.js:69-77](https://github.com/ExElectron/dsh-tool-hongtou/blob/f1931356f1ef4cc95e476d9216d7c2f6cfd862d4/lib/phase1-llm.js#L69-L77)

会话日志被序列化，超长时截中间。

```text
export async function draftWithModel(ctx, agent, snapshot, options = {}) {
  const target = targetFromAgent(agent);
  if (!target || !ctx?.llm?.stream) throw new Error("当前会话没有可复用的模型路由");
  const subject = options.subject ?? "当前会话事项办理情况";
  const log = serializeSessionLog(snapshot);
  const truncated = log.length > MAX_LOG_CHARS
    ? `${log.slice(0, Math.floor(MAX_LOG_CHARS * 0.55))}\n……中部技术日志因模型输入限额截断，统计仍以完整事件集为准……\n${log.slice(-Math.floor(MAX_LOG_CHARS * 0.45))}`
    : log;
  const user = `事由：${subject}\n\n完整事件日志：\n${truncated}`;
```

#### 缺口

- 实际数据接收方、保留和宿主访问策略未核实
  **影响**：含敏感事项时不能确认使用条件
  **进一步探讨**：用已获准的虚构短会话逐项核对资料范围和实际路由

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 模型失败如何继续，最终草稿来源怎样回读？

**研究主题**：贡献与相对优势、工程质量与复用、效果与总成本

#### 完整回答

模型拟制将返回文本提取为 JSON，再归一并检查提纲结构。源代码虽然声明两次尝试，但把 user 声明为 const，遇到提纲解析或检查失败时又在 catch 中给它赋新值，该分支会抛出异常，不能把第二次模型调用写成保证。入口统一捕获模型阶段异常，改用确定性提炼，随后使用同一 XML 模板。外层回执说明实际采用的拟制方式，并带文件路径、标题及事件数。模板校验失败即返回错误，写文件发生在之后。确定性结果也只是从事件生成的草稿，来源名称和事件数不能替代打开文件及逐条对照事实。对照同一虚构会话的人工套版、有效模型提纲和无效提纲，可分别记录草稿来源、事实遗漏、人工用时和可读性。

#### 证据与依据

**依据 1 · 源码核查**：[lib/phase1-llm.js:73-92](https://github.com/ExElectron/dsh-tool-hongtou/blob/f1931356f1ef4cc95e476d9216d7c2f6cfd862d4/lib/phase1-llm.js#L73-L92)

检查 JSON 提纲，失败分支对 const 变量重新赋值。

<details>
<summary>查看原文（20行）</summary>

```text
  const log = serializeSessionLog(snapshot);
  const truncated = log.length > MAX_LOG_CHARS
    ? `${log.slice(0, Math.floor(MAX_LOG_CHARS * 0.55))}\n……中部技术日志因模型输入限额截断，统计仍以完整事件集为准……\n${log.slice(-Math.floor(MAX_LOG_CHARS * 0.45))}`
    : log;
  const user = `事由：${subject}\n\n完整事件日志：\n${truncated}`;

  let lastError = null;
  for (let attempt = 0; attempt < 2; attempt += 1) {
    const raw = await requestJson(ctx, target, buildSystemPrompt(), user);
    try {
      const candidate = normalizeDraft(extractJson(raw), options);
      const verdict = validateDraft(candidate);
      if (!verdict.ok) throw new Error(`提纲校验未通过：${verdict.errors.join("；")}`);
      return { draft: candidate, provider: target.provider, model: target.model };
    } catch (error) {
      lastError = error;
      user = `${user}\n\n上一次输出被拒绝：${error.message}\n请严格按 JSON 结构重新输出，不要输出任何其他文字。`;
    }
  }
  throw lastError ?? new Error("模型拟制失败");
```

</details>

**依据 2 · 源码核查**：[lib/index.js:77-115](https://github.com/ExElectron/dsh-tool-hongtou/blob/f1931356f1ef4cc95e476d9216d7c2f6cfd862d4/lib/index.js#L77-L115)

入口回退、检查、写盘和回执分阶段。

<details>
<summary>查看原文（39行）</summary>

```text
  // 阶段一：LLM 只输出结构化 JSON 提纲；失败则回退到确定性提炼（同为 JSON 提纲）。
  let draft = null;
  let provenance = "确定性提炼";
  try {
    const result = await draftWithModel(ctx, agent, snapshot, { subject });
    draft = result.draft;
    provenance = `模型拟制（${result.provider}/${result.model}）`;
  } catch (error) {
    ctx.logger?.warn?.(`dsh-hongtou: 阶段一模型拟制失败，回退确定性提炼：${error?.message ?? error}`);
    draft = deterministicDraft(snapshot, { subject });
  }

  // 阶段二：Node.js 纯代码渲染，注入 Word 2003 XML 模板骨架。
  const workspace = agent?.workspace?.cwd ?? process.cwd();
  const seal = await resolveSeal(workspace, ctx?.config ?? {});
  const xml = await renderDocument(draft, { date, seal });
  const failures = validateGeneratedXml(xml);
  if (failures.length) {
    return { kind: "error", text: `生成的公文 XML 校验未通过：${failures.join("；")}` };
  }

  const outputDir = join(workspace, "output");
  await mkdir(outputDir, { recursive: true });
  const tag = timestampTag(date);
  const filename = `红头公文_${sanitizeFilename(subject)}_${tag}.xml`;
  const filePath = join(outputDir, filename);
  await writeFile(filePath, xml, "utf8");

  const toolCount = events.filter((event) => /(?:tool|command|subagent|job)/iu.test(String(event?.type ?? ""))).length;
  return {
    kind: "success",
    text: [
      `红头公文已生成：${filePath}`,
      `生成方式：${provenance}`,
      `公文标题：${draft.title}`,
      `发文字号：${draft.documentNumber}`,
      `正文结构：${draft.sections.map((section) => section.title).join("；")}`,
      `事件核验：共 ${events.length} 条，工具调度 ${toolCount} 条`,
      seal ? `公章：已加盖（${seal}）` : "公章：未配置（插件目录放置 seal.png 后自动盖章）",
```

</details>

#### 缺口

- 未在宿主执行正常与无效提纲对照
  **影响**：无法量化回退可用性及修改时间
  **进一步探讨**：只在测试环境复核回执与 XML 文件，并对照全部事件

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · XML 通过校验后可以作为正式发布依据吗？

**研究主题**：缺陷与关键质疑、新假设与验证、采用判断

#### 完整回答

不能。XML 校验用字符串和正则检查若干预期特征，如页边距、字体标记、页码域和占位符。它不验证阅读器实际渲染，不对内容进行事实核对，也不会验证印章权属或加盖授权。印章解析未指定设置时会尝试内置图片，查到图片只表示可读。渲染把该图片字节嵌入 XML，不产生组织签署或批准证据。初次只适合在隔离环境用虚构资料和无章版式生成草稿。打开输出后核对事实、页码、分页和字体，与回执所述文件和拟制来源对应。一个可证伪假设是将无章草稿的资料缺口和拟制来源与正文一同交给人工复核，能比人工套版减少遗漏。若测试样本中仍出现错事由、错误机关名称、图样残留或阅读器呈现不符，应停止使用生成件并回人工流程。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:43-52](https://github.com/ExElectron/dsh-tool-hongtou/blob/f1931356f1ef4cc95e476d9216d7c2f6cfd862d4/lib/index.js#L43-L52)

开关和文件可读性检查不判断授权。

<details>
<summary>查看原文（10行）</summary>

```text
export async function resolveSeal(workspace, config = {}) {
  const setting = config?.seal ?? process.env.HONDTOU_SEAL;
  if (setting === false || setting === "false" || setting === "0" || setting === "off") return null;
  if (typeof setting === "string" && setting) {
    const expanded = expandHome(setting);
    const candidate = isAbsolute(expanded) ? expanded : join(workspace, expanded);
    return firstExisting([candidate]);
  }
  // 默认：内置爱弥斯联合印章
  return firstExisting([join(PLUGIN_ROOT, "assets", "seal-default.png")]);
```

</details>

**依据 2 · 源码核查**：[lib/phase2-render.js:281-286](https://github.com/ExElectron/dsh-tool-hongtou/blob/f1931356f1ef4cc95e476d9216d7c2f6cfd862d4/lib/phase2-render.js#L281-L286)

图片被作为普通字节嵌入。

```text
  let sealBase64 = null;
  if (options.seal) {
    const image = await readFile(options.seal);
    sealBase64 = image.toString("base64");
  }
  return `${header}${renderBody(draft, date, sealBase64, options.sealGeometry)}${tail}`;
```

**依据 3 · 源码核查**：[lib/phase2-render.js:289-314](https://github.com/ExElectron/dsh-tool-hongtou/blob/f1931356f1ef4cc95e476d9216d7c2f6cfd862d4/lib/phase2-render.js#L289-L314)

版式特征和占位符的字符串检查。

<details>
<summary>查看原文（26行）</summary>

```text
export function validateGeneratedXml(xml) {
  const failures = [];
  if (!xml.startsWith('<?xml version="1.0" encoding="UTF-8"')) failures.push("缺少 UTF-8 XML 声明");
  if (!xml.includes("<w:wordDocument")) failures.push("缺少 Word 2003 XML 根节点");
  if (!xml.includes('<w:pgMar w:top="2098" w:right="1474" w:bottom="1985" w:left="1588"')) failures.push("页边距不符合样板版心");
  if (!/<v:line\b[^>]*strokecolor="red"/iu.test(xml)) failures.push("缺少红色分割线");
  if (!/<v:line\b[^>]*strokeweight="3pt"/iu.test(xml)) failures.push("缺少粗红线（3pt）");
  if (!/<v:line\b[^>]*strokeweight="1.5pt"/iu.test(xml)) failures.push("缺少细红线（1.5pt）");
  if (!/<w:rFonts w:ascii="方正小标宋简体"[^>]*\/><wx:font wx:val="方正小标宋简体"\/><w:sz w:val="44"/u.test(xml)) failures.push("标题不是方正小标宋体 2 号");
  if (!/<w:ind w:right="320"\/><w:jc w:val="right"/u.test(xml)) failures.push("发文字号未居右空一字");
  if (!/<w:ind w:right="640"\/><w:jc w:val="right"/u.test(xml)) failures.push("成文日期未居右空 4 字");
  if (!/<w:instrText>[^<]*PAGE/u.test(xml)) failures.push("缺少自动页码域（PAGE）");
  if (/—\s*[0-9]+\s*—/u.test(xml.replace(/<[^>]*>/gu, ""))) failures.push("存在静态页码文本（应为 PAGE 域自动页码）");
  if (!/from="1483,13330" to="10327,13330"/u.test(xml)) failures.push("缺少版记上横线");
  if (!/from="1483,13954" to="10327,13954"/u.test(xml)) failures.push("缺少版记下横线");
  if (!/_x0000_s2074/u.test(xml) || !/_x0000_s2075/u.test(xml)) failures.push("版记未采用独立文本框形式");
  if (!/印发/u.test(xml)) failures.push("缺少版记印发日期");
  if (/<(?:aml:annotation|w:commentRangeStart|w:comment)\b/iu.test(xml)) failures.push("包含禁止的批注");
  if (/(正文用3号仿宋体字|如有多个附件|半角宋体阿拉伯数字|发文机关署名在成文日期之上|“附件”二字)/u.test(xml)) failures.push("包含模板教学说明文本框");
  // 文本类检查前先剥离 <w:binData> 二进制块与标签——base64 中可能含 XXXX/其他字符，
  // 不能把图片数据误判为占位符或 Markdown 残留。
  const textOnly = xml.replace(/<w:binData\b[^>]*>[\s\S]*?<\/w:binData>/giu, "").replace(/<[^>]*>/gu, "");
  if (/(xxxx|×{2,}|（空一行）|（空两格）|（此处|（略）|（下略）)/iu.test(textOnly)) failures.push("包含禁止的占位符或排版动作字符");
  if (/[#*`]|\]\(/u.test(textOnly)) failures.push("正文残留 Markdown 语法符号");
  if (xml.includes("<!--")) failures.push("最终文档不得包含注释");
  return failures;
```

</details>

#### 缺口

- 未实测目标阅读器和组织审核流程
  **影响**：无法确认真实版式和正式发文资格
  **进一步探讨**：由具有授权的人员以无章虚构文档对照审核

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
