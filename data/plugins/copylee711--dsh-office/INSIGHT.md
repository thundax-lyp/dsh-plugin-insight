# DSH Office

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)

源码版本：[353a45f](https://github.com/copylee711/dsh-office/tree/353a45fa633ef9e6c1ab16dfe4125a78ba94adfa)

<!-- BEGIN META -->
[![GitHub ★ 39](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=39&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/copylee711/dsh-office) [![npm 30d 7,963](https://img.shields.io/static/v1?label=npm+30d&message=7%2C963&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@copylee/dsh-office) [![最新发布 2026-11-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@copylee/dsh-office)
<!-- END META -->

> **功能**：在 Windows 的原生 Word、Excel 与 PowerPoint 中读取、编辑、渲染和保存当前文档。

> **亮点**：[Q01](#research-q01) 把结构化编辑和现有桌面文档连接，保留当前窗口与应用提供的文档语义。

> **主要限制**：[Q02](#research-q02) COM 使用实际脚注集合索引与正文前缀。首次失败停止批次，已做改动需回查并按套件恢复。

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
  - [Q01 · 为什么能直接编辑当前 Word 文档？](#detail-section-11)
  - [Q02 · Word 如何校验原生脚注的定位，批次停下后怎样确认已写入的部分和撤销？](#detail-section-12)
  - [Q03 · 环境和保密边界在哪里？](#detail-section-13)
  - [Q04 · 怎样判断现有论文编辑流程是否节省时间？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：Windows Word 已打开的长文稿及原生引用修改。

手工编辑打开的文档，或生成一份新文件再用 Office 对照修改。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 文档工具 | 读结构与批改 | 不承诺所有套件撤销 |
| 渲染 | 任务中复核 | 走附件留存 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| Windows、兼容 DSH 及 Office | 必要 | 桌面应用的文档操作 | 手工修改 |
| 系统 C# 编译环境 | 必要 | 生成本地辅助程序 | 不能建立原生桥接 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 创建副本 | 用户选择明确路径 | 读到正确段落和脚注 |
| 保存与返查 | 完成批改后用户回读 | 对照副本及当前文件 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次 | Windows 套件 | 核对兼容和编译 | 本实验未装 |
| 持续 | 模型和套件资源 | 读回并校稿 | 旧版测量不可直接外推 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 原生脚注 | 集合索引和文本锚点 | 当前版本整体兼容 |
| 原生窗口 | 读写 helper 接口 | 真实并行编辑 |

> **思考**：[Q02](#research-q02) COM 使用实际脚注集合索引与正文前缀。首次失败停止批次，已做改动需回查并按套件恢复。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 把结构化编辑和现有桌面文档连接，保留当前窗口与应用提供的文档语义。

[Q02](#research-q02) 脚注可按段落添加，修改与删除需要实际集合索引和原文；Word 自定义撤销组有 COM 依赖，失败路径不会自动回滚。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) COM 使用实际脚注集合索引与正文前缀。首次失败停止批次，已做改动需回查并按套件恢复。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 用副本文稿核对连续与每页编号、批次部分失败和保存。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码证实工具与本地辅助程序接口，维护者旧版样例提供有限运行依据。

- 已检查：作者 README、包清单、源码路径 README.md、cordis.patch.yml、docs/verification.md、helper/OfficeHelper.cs、package.json、src/helper-client.ts、src/index.ts、src/tools.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包 v1.2.2 的宿主、工具、Word 脚注与桌面套件差异。Excel 与 PowerPoint 只用于标注撤销和兼容风险，未操作实际文档。
- 下一步：对临时副本分别验证重新编号、旧锚点导致批次中止、Word 撤销后的全文、以及 Excel 与 PowerPoint 的备份恢复。

**分析版本**

- **仓库**：[copylee711/dsh-office](https://github.com/copylee711/dsh-office)
- **版本号**：1.2.2（[固定提交 353a45f](https://github.com/copylee711/dsh-office/tree/353a45fa633ef9e6c1ab16dfe4125a78ba94adfa)）
- **版本日期**：2026-12-05（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 验证改前锚点和改后读回并排展示，是否能减少脚注位置返查。

对临时副本分别验证重新编号、旧锚点导致批次中止、Word 撤销后的全文、以及 Excel 与 PowerPoint 的备份恢复。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 2 | 1249 | — | — | 33777 |
| .mjs | source | 4 | 366 | 338 | 17 | — |
| .ts | source | 12 | 1836 | 1534 | 159 | — |
| .ts | test | 5 | 509 | 459 | 5 | — |

</details>

**活跃度**

[![近30天关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/copylee711/dsh-office/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)

暂未获取：Issue 未关闭、近30天新建。

统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：Windows 上编辑打开着的 Word 稿件时，怎么在原生脚注修改、并行编辑和保存之间建立可复核流程？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 为什么能直接编辑当前 Word 文档？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

Windows 上，模型工具读取已打开文档的结构和当前内容，再把带目标和操作数组的批次发给本地 helper。作者说明 helper 通过 COM 让当前 Office 应用处理读写，修改因此发生在原生应用里。与生成新文件再替换相比，使用者可查看正在变化的同一个文档。具体结果依赖目标选择、已打开文件和应用版本，采用时用副本并显式核对目标。

#### 证据与依据

**依据 1 · 源码核查**：[src/tools.ts:350-374](https://github.com/copylee711/dsh-office/blob/353a45fa633ef9e6c1ab16dfe4125a78ba94adfa/src/tools.ts#L350-L374)

读取目标文档结构并调用 helper。

<details>
<summary>查看原文（25行）</summary>

```text
  tools.push(defineTool({
    name: 'office_read',
    description: 'Read an open document as text, exactly as it is now (including what the user just changed). Word: numbered paragraphs with heading levels and tables; table=N reads one table. Excel: the sheets, then the cells of a range (default: the used range of the active sheet) with their formulas. PowerPoint: every slide with its shapes (name, type, [left, top, width, height] in points, text).',
    parameters: {
      doc: DOC,
      app: APP,
      from: { type: 'integer', description: 'Word: first paragraph to list (default 1).' },
      count: { type: 'integer', description: 'Word: how many paragraphs (default 120, max 400).' },
      full: { type: 'boolean', description: 'Word / PowerPoint: full text instead of the first 100 / 200 characters of each paragraph / shape.' },
      footnotes: { type: 'boolean', description: 'Word: include every native footnote, independent of the body paragraph range. Default: only notes anchored in the paragraphs read. Use full:true for complete note text.' },
      table: { type: 'integer', description: 'Word: read the cells of table N.' },
      sheet: { type: 'string', description: 'Excel: sheet name.' },
      range: { type: 'string', description: 'Excel: A1-style range, e.g. A1:F40.' },
      profile: { type: 'boolean', description: 'Excel: also describe every column of the block (kinds of values, range, distinct values, what looks wrong). Given by itself for a table too long to show whole.' },
      slide: { type: 'integer', description: 'PowerPoint: only this slide.' },
    },
    output,
    timeoutMs: 60_000,
    isConcurrencySafe: () => true,
    async execute(args, exec): Promise<Value> {
      const input = args as Target & Record<string, unknown>
      const { doc: _doc, app: _app, ...rest } = input
      const on = target(input), kind = on.app
      const result = await helper.call<unknown>('read', { ...on, ...rest }, 50_000)
      return { text: (kind === 'word' ? formatWord(result as WordRead) : kind === 'excel' ? formatExcel(result as ExcelRead) : formatPpt(result as PptRead)) + guide(exec, kind) }
```

</details>

**依据 2 · 源码核查**：[src/tools.ts:379-403](https://github.com/copylee711/dsh-office/blob/353a45fa633ef9e6c1ab16dfe4125a78ba94adfa/src/tools.ts#L379-L403)

批次校验和交给 helper。

<details>
<summary>查看原文（25行）</summary>

```text
  tools.push(defineTool({
    name: 'office_edit',
    description: EDIT_CORE,
    parameters: {
      doc: DOC,
      app: APP,
      ops: {
        type: 'array', required: true, description: 'Operations to run in order, e.g. [{"op":"set_text","para":3,"expect":"Old start","text":"New text"}].',
        items: { type: 'object', additionalProperties: true, properties: { op: { type: 'string', required: true, description: 'Operation name.' } } },
      },
    },
    output,
    timeoutMs: 5 * 60_000,
    async execute(args, exec): Promise<Value> {
      const input = args as unknown as Target & { ops: unknown }
      if (!Array.isArray(input.ops) || input.ops.length === 0) throw new Error('ops must be a non-empty array.')
      if (input.ops.length > 200) throw new Error('At most 200 operations per call.')
      const { follow, typing, card, silent } = host.settings()
      const on = target(input)
      // WPS does not build equations itself: the formulas of the batch go along converted, for the helper to put in there.
      const math = formulasOf(input.ops)
      const result = await helper.call<EditResult>('edit', { ...on, ops: input.ops, follow, typing, card: silent ? false : card, silent, ...(Object.keys(math).length > 0 ? { math } : {}) }, 4.5 * 60_000)
      if (result.done.length > 0) unseen.add(keyOf(on))
      // A conversation that edits without having opened or read (the document was open already) gets the list here.
      return { text: formatEdit(result) + guide(exec, on.app) }
```

</details>

**依据 3 · 作者声明**：[README.md:155-157](https://github.com/copylee711/dsh-office/blob/353a45fa633ef9e6c1ab16dfe4125a78ba94adfa/README.md#L155-L157)

作者说明 COM 和逐行 JSON。

```text
## 工作原理

宿主侧是一个 Cordis 插件，注册上面六个工具。它启动一个常驻的小程序（`helper/OfficeHelper.cs`，C# 5，运行时由系统自带的 `csc.exe` 编译，按源码哈希缓存在 `%LOCALAPPDATA%\dsh-office\`），通过标准输入输出逐行交换 JSON。helper 用 COM 附着到正在运行的 Office 应用（没有运行则启动并显示出来），按后期绑定调用它们的对象模型。每条命令结束后 helper 释放全部 COM 引用，这样你关掉 Office 时进程能正常退出。
```

#### 缺口

- 未在本机 Windows 运行。
  **影响**：不能确认当前固定版与特定 Office 构建兼容。
  **进一步探讨**：准备只含两段和一个脚注的副本操作。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · Word 如何校验原生脚注的定位，批次停下后怎样确认已写入的部分和撤销？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

修改或删除通过 COM 的文档级脚注集合取索引，检查非空集合范围，并要求提供上次读出的正文起始词。它清理当前脚注正文后按字面比较前缀。空前缀或多个脚注共享前缀会削弱确认，因此还应检查较长且可区分的前缀。新增脚注另校验原段落的索引和起始文字，按段落中的指定文字定位或附在段末，再用 COM 创建。页面重排后应重新读取集合索引。批次逐条执行，首个失败记录操作索引和错误并停止，先成功的操作及失败操作可能已做出的部分改动需要回读。Word 仅在 COM 提供 UndoRecord 时尝试把批次编成一步撤销，异常不会自动回滚，且实际撤销步数要从当前文档确认。Excel 和 PowerPoint 的 helper 明确拒绝同一路径，故应保留副本并逐批核对。

#### 证据与依据

**依据 1 · 源码核查**：[helper/OfficeHelper.cs:2085-2099](https://github.com/copylee711/dsh-office/blob/353a45fa633ef9e6c1ab16dfe4125a78ba94adfa/helper/OfficeHelper.cs#L2085-L2099)

定位正文段落并比对清理后的文本前缀。

<details>
<summary>查看原文（15行）</summary>

```text
    static dynamic Para(dynamic doc, int index, string expect)
    {
        int total = (int)doc.Paragraphs.Count;
        if (index < 1 || index > total) throw new Fail("ANCHOR_MISSING", "There is no paragraph " + index + " (the document has " + total + "). Call office_read again.");
        dynamic p = doc.Paragraphs[index];
        Follow(doc, p.Range);
        if (expect != null)
        {
            string text = Squash(MarkNotes(doc, p.Range)), want = Squash(expect);
            if (want.Length == 0 ? text.Length > 0 : !text.StartsWith(want, StringComparison.Ordinal))
            {
                throw new Fail("ANCHOR_MISMATCH", "Paragraph " + index + " now starts with \"" + Clip(Clean((string)p.Range.Text), 40) + "\", not " + (want.Length == 0 ? "empty" : "\"" + Clip(expect, 40) + "\"") + ". The document was edited since you read it: call office_read again and retry from this operation.");
            }
        }
        return p;
```

</details>

**依据 2 · 源码核查**：[helper/OfficeHelper.cs:2169-2178](https://github.com/copylee711/dsh-office/blob/353a45fa633ef9e6c1ab16dfe4125a78ba94adfa/helper/OfficeHelper.cs#L2169-L2178)

从 COM 文档集合按索引读取并校验脚注正文起始词。

<details>
<summary>查看原文（10行）</summary>

```text
    static dynamic FindNote(dynamic doc, Bag op)
    {
        if (op.Has("para") || op.Has("to")) throw new Fail("BAD_ARGS", "footnote cannot be combined with para/to.");
        int index = op.Int("footnote", 0);
        if (index < 1 || index > (int)doc.Footnotes.Count) throw new Fail("ANCHOR_MISSING", "There is no footnote " + index + ". Read footnotes again.");
        if (op.Raw("expect") == null) throw new Fail("BAD_ARGS", "Footnote edits need expect: the first words of the note as last read.");
        dynamic note = doc.Footnotes[index];
        string actual = Clean((string)NoteBody(note).Text), expect = op.Str("expect", "");
        if (!actual.StartsWith(expect, StringComparison.Ordinal)) throw new Fail("ANCHOR_MISMATCH", "Footnote " + index + " no longer starts with expect. Read footnotes again.");
        return note;
```

</details>

**依据 3 · 源码核查**：[helper/OfficeHelper.cs:2243-2282](https://github.com/copylee711/dsh-office/blob/353a45fa633ef9e6c1ab16dfe4125a78ba94adfa/helper/OfficeHelper.cs#L2243-L2282)

独立验证新增位置，原生创建脚注，编辑或删除走 FindNote。

<details>
<summary>查看原文（40行）</summary>

```text
        if (type == "insert_footnote")
        {
            string text = op.Need("text"); CheckNoteText(text);
            if (op.Raw("expect") == null) throw new Fail("BAD_ARGS", "insert_footnote needs para and expect.");
            dynamic p = Para(doc, op.Int("para", 0), op.Str("expect", null));
            dynamic spot = p.Range.Duplicate;
            spot.End = (int)spot.End - 1;
            if (op.Has("find"))
            {
                string find = op.Need("find"), where = op.Str("where", "after");
                int occurrence = op.Int("occurrence", 1);
                if (find.Length == 0 || occurrence < 1 || (where != "before" && where != "after")) throw new Fail("BAD_ARGS", "Use nonempty find, occurrence >= 1 and where before/after.");
                int end = (int)spot.End;
                for (int i = 0; i < occurrence; i++)
                {
                    if (!(bool)spot.Find.Execute(FindText: find.Replace("^", "^^"), MatchCase: true, MatchWildcards: false, Forward: true, Wrap: 0)) throw new Fail("NOT_FOUND", "The requested occurrence was not found in this paragraph.");
                    if (i + 1 < occurrence) { spot.Collapse(0); spot.End = end; }
                }
                spot.Collapse(where == "before" ? 1 : 0);
            }
            else
            {
                if (op.Has("where") || op.Has("occurrence")) throw new Fail("BAD_ARGS", "where/occurrence need find; without find the note is at paragraph end.");
                spot.Collapse(0);
            }
            dynamic note = doc.Footnotes.Add(Range: spot, Text: " ");
            FillNote(doc, note, text, op);
            // WPS may return the append index until it next paginates/sorts the
            // collection. Never expose that stale index as a usable identifier.
            return "inserted native footnote (read footnotes for current collection indices)" + MathNote();
        }
        dynamic target = FindNote(doc, op);
        if (type == "delete_footnote") { target.Delete(); return "deleted footnote; native numbering adjusts automatically"; }
        if (op.Has("text"))
        {
            string text = op.Need("text"); CheckNoteText(text);
            FillNote(doc, target, text, op);
        }
        else WordFormat(NoteBody(target), op);
        return "edited footnote " + op.Int("footnote", 0) + MathNote();
```

</details>

**依据 4 · 源码核查**：[helper/OfficeHelper.cs:3228-3237](https://github.com/copylee711/dsh-office/blob/353a45fa633ef9e6c1ab16dfe4125a78ba94adfa/helper/OfficeHelper.cs#L3228-L3237)

拒绝会丢失已存在脚注的整段替换。

<details>
<summary>查看原文（10行）</summary>

```text
        if ((type == "set_text" || (type == "delete_range" && op.Has("para"))) && op.Raw("expect") == null)
        {
            throw new Fail("BAD_ARGS", type + " needs \"expect\": the first words of paragraph " + op.Int("para", 0) + " as you last read it (\"\" for an empty paragraph), so that the wrong paragraph is never changed.");
        }
        if (type == "set_text")
        {
            dynamic p = Para(doc, op.Int("para", 0), op.Str("expect", null));
            string replacement = Lines(op.Raw("text") ?? "");
            ParseNotes(replacement);
            if ((int)p.Range.Footnotes.Count > 0) throw new Fail("BAD_ARGS", "This paragraph contains native footnotes. Use replace_text on a smaller piece; set_text would discard the notes.");
```

</details>

**依据 5 · 源码核查**：[helper/OfficeHelper.cs:9720-9749](https://github.com/copylee711/dsh-office/blob/353a45fa633ef9e6c1ab16dfe4125a78ba94adfa/helper/OfficeHelper.cs#L9720-L9749)

Word 尝试建立撤销组，逐项执行，报告第一个失败并停止。

<details>
<summary>查看原文（30行）</summary>

```text
        string docName = (string)doc.Name;
        dynamic undo = null;
        // One undo step for the whole batch: the user takes it back with a single Ctrl+Z.
        if (kind == "word") { try { undo = app.UndoRecord; undo.StartCustomRecord("AI edit"); } catch (COMException) { undo = null; } }
        try
        {
            for (int i = 0; i < ops.Count; i++)
            {
                string type = "?";
                try
                {
                    Bag op = new Bag(ops[i]);
                    type = op.Need("op");
                    if (card) Card.Hold = true;
                    if (card) Card.Report("AI 正在编辑 " + docName + (ops.Count > 1 ? " · " + (i + 1) + "/" + ops.Count : ""));
                    string line = kind == "word" ? WordOp(doc, type, op) : kind == "excel" ? ExcelOp(app, doc, type, op) : PptOp(doc, type, op);
                    string ignored = op.Unread();
                    done.Add(ignored.Length == 0 ? line : line + " — IGNORED field(s) " + ignored + ": " + type + " does not take them, check the operation list");
                }
                catch (Exception error)
                {
                    string code;
                    Dictionary<string, object> failed = new Dictionary<string, object>();
                    failed["index"] = i;
                    failed["op"] = type;
                    failed["error"] = Describe(error, out code);
                    failed["code"] = code;
                    result["failed"] = failed;
                    break;
                }
```

</details>

**依据 6 · 源码核查**：[helper/OfficeHelper.cs:9781-9788](https://github.com/copylee711/dsh-office/blob/353a45fa633ef9e6c1ab16dfe4125a78ba94adfa/helper/OfficeHelper.cs#L9781-L9788)

批次收尾结束撤销记录，返回 done/total。

```text
                if (uncited.Length > 0) done.Add(uncited);
            }
            if (undo != null) { try { undo.EndCustomRecord(); } catch (COMException) { } }
        }
        if (card) { Card.Hold = false; Card.Report("AI 已编辑 " + docName, Linger); }
        result["done"] = done;
        result["total"] = ops.Count;
        return result;
```

**依据 7 · 源码核查**：[helper/OfficeHelper.cs:920-924](https://github.com/copylee711/dsh-office/blob/353a45fa633ef9e6c1ab16dfe4125a78ba94adfa/helper/OfficeHelper.cs#L920-L924)

Word 的显式撤销分支，其他套件拒绝。

```text
        if (cmd == "undo")
        {
            if (kind != "word") throw new Fail("BAD_ARGS", "Only Word keeps the agent's edits on its undo stack.");
            return (bool)doc.Undo(Math.Max(1, a.Int("times", 1))) ? "undone" : "nothing to undo";
        }
```

**依据 8 · 作者声明**：[README.md:112-118](https://github.com/copylee711/dsh-office/blob/353a45fa633ef9e6c1ab16dfe4125a78ba94adfa/README.md#L112-L118)

作者说明界面显示编号和文档级索引的差异。

```text
修改已有文稿，先 `office_read {"footnotes":true,"full":true}` 读取全部脚注；新增时用 `insert_footnote {para, expect, find?, occurrence?, where?, text}`，不传 `find` 插在段末，传入时默认位于第一次匹配文字之后。编辑、删除用 `edit_footnote` / `delete_footnote`，必填 `footnote`（读取结果的集合序号）和 `expect`（脚注原文开头）。`edit_footnote` 可以更新 `text` 及格式；局部格式用 `format_text {footnote, expect, find, italic: true}` 等。

正文中的 `[footnote:7]` 表示脚注集合第 7 条；每页或每节重编号时，页面显示的编号可能是 1，不能用它代替集合序号。增删后重新读取再操作。读取结果同时给出正文段落、段内位置、页与节；非常规编号样式无法可靠表示时，显示编号标为不可用，不会拿集合序号冒充。

`footnote_settings {numbering: "continuous" | "section" | "page", section?}` 调整全篇或指定节的编号规则。普通插入保留文档原有规则和样式。脚注中可以写 `**加粗**` 和 `$E=mc^2$`；内联语法支持配对花括号/方括号及转义分隔符，不支持脚注嵌套，未闭合或空脚注会被拒绝。给脚注起始符加一个反斜杠可保留字面文本。

含已有脚注的段落禁止整段 `set_text`，请用不跨过脚注引用标记的局部 `replace_text`；明确删除正文范围的 `delete_range` 会连同其中的脚注一起删除，并报告数量。
```

**依据 9 · 作者声明**：[docs/verification.md:11-19](https://github.com/copylee711/dsh-office/blob/353a45fa633ef9e6c1ab16dfe4125a78ba94adfa/docs/verification.md#L11-L19)

作者旧版 Word 批次撤掉和正文锚点拒绝记录。

```text
### helper 实测（`node scripts/office-smoke.mjs`，全部通过）

只操作脚本自己在临时目录新建的文档，窗口不在前台（`show: false`）。

- Word：新建并保存、对已打开的文件再次打开时附着、插入标题 / 正文 / 表格 / 图片、查找替换、按段落改写、按文字设格式、改单元格、读回比对、渲染第 1 页为 PNG、导出 PDF、保存。
- Word 的一批修改（替换 + 插入段落 + 改写标题）用一次撤销全部撤回。
- Word 段落的开头文字与预期不符时拒绝执行，批次停在这一步，后面的操作不执行。
- Excel：写入值和公式并读回计算结果（合计 43）、设格式、自动列宽、插入图表、新建工作表、工作表不存在时报错并列出现有工作表、渲染区域为 PNG、保存。
- PowerPoint：新建三种版式的幻灯片、加文本框和图片、改标题、改形状位置和填充色、移动幻灯片、删除形状、形状不存在时报错并列出现有形状、渲染为 PNG、保存。
```

#### 缺口

- 在固定 v1.2.2 未运行 Office/WPS COM。
  **影响**：无法确认各套件是否提供撤销组、重排后索引是否更新及发生部分修改时的真实恢复结果。
  **进一步探讨**：用临时 Word 副本让首个脚注修改成功、后续操作因旧锚点停止，读回已写内容后验证一次撤销和最终文件。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 环境和保密边界在哪里？

**研究主题**：依赖、兼容与流程、效果与总成本

#### 完整回答

非 Windows 直接不注册工具。本地 helper 需要编译，源码变更影响缓存，安装需要兼容 Office 或选定的支持套件。渲染图片通过 DSH 附件存下来，文档虽然由本地 Office 处理，但模型请求和会话保留仍由宿主配置决定。首次测试应以非敏感副本检查启动和附件。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:85-98](https://github.com/copylee711/dsh-office/blob/353a45fa633ef9e6c1ab16dfe4125a78ba94adfa/src/index.ts#L85-L98)

Windows 限制和子进程生命周期。

<details>
<summary>查看原文（14行）</summary>

```text
export function apply(ctx: Context, config: Config = {}): void {
  if (process.platform !== 'win32') {
    ctx.logger.warn('dsh-office only supports Windows; no tools registered.')
    return
  }
  const settings = (): Settings => resolveConfig(config)
  const client = new HelperClient(message => ctx.logger.warn(message))
  // Every command says which suite the user chose; the helper still follows a document to where it is open.
  const helper = {
    call: <T = unknown>(cmd: string, args: Record<string, unknown> = {}, timeoutMs?: number): Promise<T> => client.call<T>(cmd, { suite: settings().suite, ...args }, timeoutMs),
    onEvent: (listener: Parameters<HelperClient['onEvent']>[0]) => client.onEvent(listener),
    dispose: (): void => client.dispose(),
  }
  ctx.effect(() => () => helper.dispose(), 'office: helper')
```

</details>

**依据 2 · 源码核查**：[src/index.ts:119-128](https://github.com/copylee711/dsh-office/blob/353a45fa633ef9e6c1ab16dfe4125a78ba94adfa/src/index.ts#L119-L128)

生成的图交宿主附件服务。

<details>
<summary>查看原文（10行）</summary>

```text
  const tools = createTools({
    helper,
    settings,
    saveImage: (data, fileName) => (ctx.attachments as AttachmentStore).saveImage({ data, mediaType: 'image/png', name: fileName }),
    vision: raw => {
      const exec = raw as { agent?: AgentLike; signal: AbortSignal }
      return supportsVision(exec.agent, exec.signal)
    },
  })
  for (const tool of tools) ctx.effect(() => ctx.tools.register(tool), `office: tool ${tool.name}`)
```

</details>

**依据 3 · 源码核查**：[src/helper-client.ts:38-65](https://github.com/copylee711/dsh-office/blob/353a45fa633ef9e6c1ab16dfe4125a78ba94adfa/src/helper-client.ts#L38-L65)

需编译器并按哈希缓存。

<details>
<summary>查看原文（28行）</summary>

```text
  const windir = process.env.SystemRoot ?? process.env.windir ?? 'C:\\Windows'
  for (const arch of ['Framework64', 'Framework']) {
    const dir = join(windir, 'Microsoft.NET', arch, 'v4.0.30319')
    if (existsSync(join(dir, 'csc.exe'))) return dir
  }
  throw new Error('The .NET Framework 4 C# compiler (csc.exe) was not found. It ships with Windows 10/11; enable ".NET Framework 4.8" in Windows Features.')
}

function cacheRoot(): string {
  return join(process.env.LOCALAPPDATA ?? tmpdir(), 'dsh-office')
}

let building: Promise<string> | undefined

/** Compile the helper if this source version has no cached exe yet; returns the exe path. */
export async function ensureHelperExe(source = helperSourcePath()): Promise<string> {
  building ??= (async () => {
    const code = await readFile(source)
    const hash = createHash('sha256').update(code).digest('hex').slice(0, 12)
    // With DSH_OFFICE_DEBUG=1 the helper is built with line numbers for the stack traces it then writes to stderr.
    const debug = process.env.DSH_OFFICE_DEBUG === '1'
    const dir = join(cacheRoot(), `helper-${hash}${debug ? '-debug' : ''}`)
    const exe = join(dir, 'office-helper.exe')
    if (existsSync(exe)) return exe
    await mkdir(dir, { recursive: true })
    const fw = frameworkDir()
    const temp = join(dir, `build-${process.pid}-${Date.now()}.exe`)
    const args = [
```

</details>

**依据 4 · 作者声明**：[README.md:146-153](https://github.com/copylee711/dsh-office/blob/353a45fa633ef9e6c1ab16dfe4125a78ba94adfa/README.md#L146-L153)

作者声明套件差异与附件保留。

```text
- 引用按编号书写，插入或删除文献后不会自动重新编号。
- 兼容模式（Word 97–2003 格式）的文档里不能建立原生公式。
- WPS 文字里的公式是原生公式（由插件把 LaTeX 转成公式格式后插入），带编号的公式其编号跟在公式后面而不是靠右；WPS 演示不接受公式（不能建立，也不能粘贴），那里的公式由 WPS 文字排好后以矢量图片叠在文字上：颜色和字号与所在文字一致，放大不糊，但不能编辑，也不能转回文字；移动或改写带公式的文本框后需要重写其文本以重新摆放。幻灯片里公式多的话，推荐用 PowerPoint。WPS 文字里窗口不会跟随滚动到修改位置；资源管理器里双击后台文档时的行为没有像微软 Office 那样专门处理。其余操作与微软 Office 相同。
- 没有打开 Office 时处理文件、批量转换格式不在本插件范围内。

## 数据与隐私

插件只在本机运行，不联网。它读写的是你让 AI 处理的文档；`office_render` 生成的图片作为附件保存在会话历史里，和 DSH 的其他图片附件一样。
```

#### 缺口

- 固定版本未执行，未清点宿主数据流。
  **影响**：本地 COM 无法证明整个系统都离线。
  **进一步探讨**：核查选中的模型、文档副本及会话附件保留。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样判断现有论文编辑流程是否节省时间？

**研究主题**：采用判断、新假设与验证

#### 完整回答

作者在旧的 0.1.0 验证中用 Windows 11 和 Office 2024 测过读、写、渲染和模型短任务，Word 对照每类只有一次有效运行。该旧结果不能外推到当前 v1.2.2，尤其脚注和 WPS。对同一份合成稿用人工和插件各做三处脚注更改，验收锚点、编号、保存和恢复。待验证的改进是同时展示操作预期锚点和改后回读证据，能否减少人工返查。

#### 证据与依据

**依据 1 · 作者声明**：[docs/verification.md:11-22](https://github.com/copylee711/dsh-office/blob/353a45fa633ef9e6c1ab16dfe4125a78ba94adfa/docs/verification.md#L11-L22)

维护者早期 COM 冒烟记录。

<details>
<summary>查看原文（12行）</summary>

```text
### helper 实测（`node scripts/office-smoke.mjs`，全部通过）

只操作脚本自己在临时目录新建的文档，窗口不在前台（`show: false`）。

- Word：新建并保存、对已打开的文件再次打开时附着、插入标题 / 正文 / 表格 / 图片、查找替换、按段落改写、按文字设格式、改单元格、读回比对、渲染第 1 页为 PNG、导出 PDF、保存。
- Word 的一批修改（替换 + 插入段落 + 改写标题）用一次撤销全部撤回。
- Word 段落的开头文字与预期不符时拒绝执行，批次停在这一步，后面的操作不执行。
- Excel：写入值和公式并读回计算结果（合计 43）、设格式、自动列宽、插入图表、新建工作表、工作表不存在时报错并列出现有工作表、渲染区域为 PNG、保存。
- PowerPoint：新建三种版式的幻灯片、加文本框和图片、改标题、改形状位置和填充色、移动幻灯片、删除形状、形状不存在时报错并列出现有形状、渲染为 PNG、保存。
- 操作里写了它不认识的字段时，结果里指出被忽略的字段名；`set_text` 缺 `text` 时报错。

各命令耗时：打开 0.2–1.3 秒（PowerPoint 冷启动一次 6 秒），一批编辑 0.03–1.2 秒，读取 0.06–0.7 秒，渲染 0.07–0.45 秒，保存 0.06–0.34 秒。
```

</details>

**依据 2 · 作者声明**：[docs/verification.md:24-35](https://github.com/copylee711/dsh-office/blob/353a45fa633ef9e6c1ab16dfe4125a78ba94adfa/docs/verification.md#L24-L35)

维护者旧版模型对照，样本有限。

<details>
<summary>查看原文（12行）</summary>

```text
### 真实模型端到端（隔离的 `dsh web`，DeepSeek 官方模型，思考强度 high）

每个任务要求新建文档、写入内容、保存到指定路径，以文件存在且大于 4 KB 为通过。

| 任务 | 方式 | 步数 | 耗时 | token |
|---|---|---|---|---|
| Word：标题、两个小标题各两段正文、一个 3×2 表格 | 本插件 | 8 | 16.4 秒 | 104K |
| Word：同上 | 仅 dsh-computer-use（鼠标键盘） | 16 | 167.3 秒 | 538K |
| Excel：4 行数据、金额公式、合计、表头加粗、柱状图 | 本插件 | 5 | 11.0 秒 | 63.5K |
| PowerPoint：3 页（封面、优点、缺点各 3 条） | 本插件 | 12 | 21.9 秒 | 182K |

每种只跑了 1 次有效运行，数字只说明量级。Excel 和 PowerPoint 的产物另外渲染成图片人工看过：公式结果正确、图表生成、要点成列表。
```

</details>

#### 缺口

- 缺当前版本 Windows 样本。
  **影响**：结论为试用适用性。
  **进一步探讨**：重跑相同任务并加入脚注重编号和救援步骤。

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)
