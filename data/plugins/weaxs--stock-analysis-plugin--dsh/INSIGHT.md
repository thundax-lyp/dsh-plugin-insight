# Stock Analysis

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[59ddec6](https://github.com/Weaxs/stock-analysis-plugin/tree/59ddec6cca18a23e15a52ef2047e089b0a68c4c3/dsh)

<!-- BEGIN META -->
[![GitHub ★ 122](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=122&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Weaxs/stock-analysis-plugin) [![npm 30d 2,986](https://img.shields.io/static/v1?label=npm+30d&message=2%2C986&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@weaxs/dsh-stock-analysis) [![最新发布 2026-12-20](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-20&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@weaxs/dsh-stock-analysis)
<!-- END META -->

> **功能**：在 DSH 中接入行情查询、筛选与回测工具，并提供网页自选股仪表盘。

> **亮点**：按代理搜索工具并把批量刷新放进面板，减少来回翻阅命令的步骤。[Q02](#research-q02) [Q03](#research-q03)

> **主要限制**：同码可能走不同标的分支，刷新失败也可能保留旧值。[Q01](#research-q01) [Q03](#research-q03)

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
  - [Q01 · 同一代码在对话和仪表盘为何可能得到不同结果？](#detail-section-11)
  - [Q02 · 用工具搜索替代完整工具列表有什么取舍？](#detail-section-12)
  - [Q03 · 页面仍有价格是否代表刷新成功？](#detail-section-13)
  - [Q04 · 并列展示标的类型与最后成功时间能否减少误读？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：研究人员可在会话和自选列表之间复核历史样本。[Q01](#research-q01)

直接用原始脚本需要手工准备参数并比对来源。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 行情查询 | 按标的查询 | 需数据源 |
| 工具发现 | 按需加载分析工具 | 受宿主版本与权限限制 |
| 仪表盘 | 批量刷新列表 | 失败可保留旧值 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| Python 环境 | 查询需要 | 执行脚本 | 无法取得结果 |
| 数据服务 | 刷新需要 | 提供报价 | 可能显示旧值 |
| 网页服务 | 仪表盘需要 | 显示自选列表 | 缺少面板数据 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 研究人员选历史样本 | 核对标的类型 |
| 比较 | 对照工具与仪表盘 | 匹配来源和时间 |
| 退出 | 停用插件并保留清单 | 回原数据源 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 下载与存储未知 | 准备 Python | 未核验发布包 |
| 持续 | 数据许可和请求开销未知 | 复核时间口径 | 刷新可能失败 |
| 恢复 | 重复查询费用未知 | 核查缓存与原始记录 | 旧值仍可见 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 查询 | 命令结构可核对 | 数据准确度 |
| 刷新 | 错误保留上次结果 | 时效性 |

> **思考**：同码可能走不同标的分支，刷新失败也可能保留旧值。[Q01](#research-q01) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：按代理搜索工具并把批量刷新放进面板，减少来回翻阅命令的步骤。[Q02](#research-q02) [Q03](#research-q03)

分区批处理检查结果长度，服务重启重新创建工作池，仍需核对外部数据语义。[Q01](#research-q01) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

同码可能走不同标的分支，刷新失败也可能保留旧值。[Q01](#research-q01) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

只观察。先查脱敏历史样本，来源不明或出现旧值就回原数据源，不用于交易判断。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

核查双端源码、查询和缓存路径。未运行插件，未验证行情和策略效果。 统一展示类型和最后成功时间可能降低误认，若错误不降则放弃。[Q04](#research-q04)

- 已检查：作者 README、包清单、源码路径 dsh/package.json、dsh/cordis.patch.yml、package.json、dsh/index.ts、scripts/tool-calls.mjs、tools/tool_dispatch.json、dsh/dashboard.ts、tools/stock_data.py、dsh/discovery.ts、dsh/client.ts、dsh/worker-pool.ts、dsh/web/app.ts 及固定范围 inventory；组件：dsh。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核查双端源码、查询和缓存路径。未运行插件，未验证行情和策略效果。
- 下一步：对比同码、过期和查询失败样本。

**分析版本**

- **仓库**：[Weaxs/stock-analysis-plugin](https://github.com/Weaxs/stock-analysis-plugin)
- **版本号**：0.2.11（[固定提交 59ddec6](https://github.com/Weaxs/stock-analysis-plugin/tree/59ddec6cca18a23e15a52ef2047e089b0a68c4c3)）
- **版本日期**：2026-12-20（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

统一展示类型和最后成功时间可能降低误认，若错误不降则放弃。[Q04](#research-q04)

对比同码、过期和查询失败样本。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .ts | source | 12 | 3594 | 3263 | 101 | — |
| .md | source | 1 | 98 | — | — | 2540 |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/Weaxs/stock-analysis-plugin/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 16](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=16&color=737b86&logo=github)](https://github.com/Weaxs/stock-analysis-plugin/issues?q=is%3Aissue+created%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z) [![近30天关闭 15](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=15&color=737b86&logo=github)](https://github.com/Weaxs/stock-analysis-plugin/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z)



统计日期：2026-12-22。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：会话查询和网页行情是否能相互复核？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 同一代码在对话和仪表盘为何可能得到不同结果？

**研究主题**：场景与需求、功能与机制

#### 完整回答

研究人员核对自选列表时，需要对齐标的类型、来源和时间。宿主根据共享定义创建工具，调用分派表将 get_quote 映射到 Python 的单标的查询，结果以 JSON 文本回传。仪表盘将同一批标的打包并附加自选列表标志。对部分六位数字，带此标志时如果交易所查询明确无结果，可能回退到基金数据。价格不同要先核对标的身份和更新时间，不能只比较代码字符。

#### 证据与依据

**依据 1 · 源码核查**：[dsh/package.json:7-25](https://github.com/Weaxs/stock-analysis-plugin/blob/59ddec6cca18a23e15a52ef2047e089b0a68c4c3/dsh/package.json#L7-L25)

双端入口与配置

<details>
<summary>查看原文（19行）</summary>

```text
  "main": "./dist/index.js",
  "exports": {
    ".": "./dist/index.js",
    "./client": "./dist/client.js",
    "./cordis.patch.yml": "./cordis.patch.yml",
    "./research-role": "./dist/research-role.js",
    "./research.patch.yml": "./research.patch.yml",
    "./deepseek-search.patch.yml": "./deepseek-search.patch.yml",
    "./package.json": "./package.json",
    "./locale/*.json": "./locale/*.json"
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "immediately": true,
      "inject": [
```

</details>

**依据 2 · 源码核查**：[dsh/cordis.patch.yml:4-6](https://github.com/Weaxs/stock-analysis-plugin/blob/59ddec6cca18a23e15a52ef2047e089b0a68c4c3/dsh/cordis.patch.yml#L4-L6)

补丁挂载

```text
- insert:
    - id: stock-analysis
      name: "@weaxs/dsh-stock-analysis"
```

**依据 3 · 源码核查**：[package.json:64-64](https://github.com/Weaxs/stock-analysis-plugin/blob/59ddec6cca18a23e15a52ef2047e089b0a68c4c3/package.json#L64-L64)

仓库双端构建

```text
    "build:dsh": "esbuild dsh/index.ts dsh/research-role.ts --bundle --format=esm --platform=node --external:@deepseek-ai/* --outdir=dsh/dist && esbuild dsh/client.ts dsh/web/app.ts dsh/web/index.html dsh/web/style.css --bundle --format=iife --platform=browser --target=es2020 --outbase=dsh --outdir=dsh/dist --loader:.html=copy --loader:.css=copy"
```

**依据 4 · 源码核查**：[dsh/index.ts:132-148](https://github.com/Weaxs/stock-analysis-plugin/blob/59ddec6cca18a23e15a52ef2047e089b0a68c4c3/dsh/index.ts#L132-L148)

生成模型工具

<details>
<summary>查看原文（17行）</summary>

```text
export function apply(ctx: Context, config: {toolDiscovery?: boolean} = {}) {
  if (config.toolDiscovery !== undefined && typeof config.toolDiscovery !== "boolean") {
    throw new TypeError("toolDiscovery must be a boolean");
  }
  const tools: ToolDefinition[] = [];
  for (const schema of TOOL_SCHEMAS as JsonSchemaTool[]) {
    const { name, description, parameters: root } = schema;
    const tool = defineTool({
      name,
      description,
      parameters: dslProperties(root.properties ?? {}, root.required) as ParameterSchemaSpec,
      output: textOutput,
      execute: (args, exec) => callSignal.run(exec?.signal, () => callTool(name, withoutNulls(args), runPy)),
    });
    // Match the other hosts' closed root object for structured JSON-input tools.
    if (root.additionalProperties === false) tool.parameters.additionalProperties = false;
    tools.push(tool);
```

</details>

**依据 5 · 源码核查**：[dsh/index.ts:42-61](https://github.com/Weaxs/stock-analysis-plugin/blob/59ddec6cca18a23e15a52ef2047e089b0a68c4c3/dsh/index.ts#L42-L61)

运行 Python 并返回文本

<details>
<summary>查看原文（20行）</summary>

```text
function pythonBin(): string {
  // Staged-payload layout: the venv may still live at the repo root one level up.
  const own = venvPythonPath(pkgRoot);
  return existsSync(own) ? own : resolvePython(join(pkgRoot, ".."));
}

// The running tool call's exec.signal, so every execute body cancels its child without threading it by hand.
const callSignal = new AsyncLocalStorage<AbortSignal | undefined>();

async function runPy(script: string, args: string[], timeoutMs?: number, signal?: AbortSignal): Promise<string> {
  return executor(pythonBin(), [join(toolsDir, script), ...args], timeoutMs, signal ?? callSignal.getStore());
}

// One canonical stdout contract shared by every tool: execute returns the
// CLI's raw JSON text (same relay shape as the pi/openclaw adapters), render
// relays it to the model as a single text block.
const textOutput = {
  schema: { type: "string" as const },
  render: (_args: unknown, value: string) => [{ type: "text" as const, text: value }],
};
```

</details>

**依据 6 · 源码核查**：[scripts/tool-calls.mjs:100-107](https://github.com/Weaxs/stock-analysis-plugin/blob/59ddec6cca18a23e15a52ef2047e089b0a68c4c3/scripts/tool-calls.mjs#L100-L107)

参数验证及实际分派

```text
/** Run one tool call; `run(script, argv)` resolves to the CLI's JSON text. */
export function callTool(name, args, run) {
  const spec = TOOL_DISPATCH[name];
  const invalid = validateArgs(spec.args, args);
  if (invalid) return Promise.resolve(JSON.stringify({ error: invalid }));
  const { script, argv, input } = TOOL_CALLS[name];
  return input ? withJsonInput(input(args), (path) => run(script, argv(args, path))) : run(script, argv(args));
}
```

**依据 7 · 源码核查**：[tools/tool_dispatch.json:120-126](https://github.com/Weaxs/stock-analysis-plugin/blob/59ddec6cca18a23e15a52ef2047e089b0a68c4c3/tools/tool_dispatch.json#L120-L126)

单标的命令

```text
  "get_quote": {
    "script": "stock_data.py",
    "args": [
      "quote",
      { "pos": "symbol" }
    ]
  },
```

**依据 8 · 源码核查**：[dsh/dashboard.ts:379-390](https://github.com/Weaxs/stock-analysis-plugin/blob/59ddec6cca18a23e15a52ef2047e089b0a68c4c3/dsh/dashboard.ts#L379-L390)

批量命令及数据形状校验

<details>
<summary>查看原文（12行）</summary>

```text
    if (!batch) return;
    pendingBatches.delete(key);
    const args = [command, batch.map(item => item.symbol).join(","), ...(command === "klines" ? ["--count", "30"] : ["--watchlist"])];
    // The CLI times out slow rows itself after 30 s, so one hung provider cannot fail the whole batch.
    limiter.run(Math.min(...batch.map(item => item.priority)), () => py("stock_data.py", args, 40_000)).then(
      rows => {
        if (!Array.isArray(rows) || rows.length !== batch.length) {
          throw new Error(safeError((rows as { error?: unknown } | null)?.error, command === "quotes" ? "报价数据格式不正确" : "K线数据格式不正确"));
        }
        batch.forEach((item, index) => item.resolve(rows[index]));
      },
    ).catch(error => batch.forEach(item => item.reject(error)));
```

</details>

**依据 9 · 源码核查**：[tools/stock_data.py:1411-1431](https://github.com/Weaxs/stock-analysis-plugin/blob/59ddec6cca18a23e15a52ef2047e089b0a68c4c3/tools/stock_data.py#L1411-L1431)

标的类型分支和基金回退

<details>
<summary>查看原文（21行）</summary>

```text
def cmd_quote(args):
    watchlist = getattr(args, "watchlist", False)
    if re.fullmatch(r"TIAA\d{6}", args.symbol, re.IGNORECASE):
        return _quote_tiaa(args.symbol.upper(), include_disclosures=not watchlist)
    # detect_market reads every ^index as US; known region indices keep their own calendar for freshness.
    market = next(
        (region.upper() for region, symbols in _REGION_INDEX_SYMBOLS.items() if args.symbol.upper() in symbols),
        None,
    ) or detect_market(args.symbol)
    # Preserve explicit exchange prefixes for stocks and indices sharing a fund code.
    fund_fallback = watchlist and re.fullmatch(r"[0-9]{6}", args.symbol)
    symbol = _cn_code(args.symbol) if fund_fallback else args.symbol
    try:
        result = quote_a(symbol, evidence=True) if market == "A" else quote_yf(symbol, evidence=True)
    except Exception as e:
        result = {"error": error_message(e)}
        if fund_fallback and isinstance(e, _ExchangeQuoteMissing):
            fund = cmd_fund_quote(args, trend_count=30)
            if "error" in fund:
                return {"error": f"fund_quote:{args.symbol}: {fund['error']}"}
            return fund
```

</details>

#### 缺口

- 没有对照真实供应商数据。
  **影响**：不能确认跨端数值和时效。
  **进一步探讨**：以固定历史样本比对标识、类型、时间与来源。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 用工具搜索替代完整工具列表有什么取舍？

**研究主题**：贡献与相对优势、缺陷与关键质疑

#### 完整回答

相较手动查脚本参数，插件把查询、筛选、回测等命令映射成宿主工具，并扫描已打包的技能目录。支持按代理加载时，搜索先用工具名和描述匹配，再探测作用域是否允许候选并记录已加载集合。这样可以推迟展开无关工具，但模糊查询可能漏项，旧宿主或已有同名入口时可能改为全量注册。分析算法归共享脚本，适配器贡献在于发现和调度。

#### 证据与依据

**依据 1 · 源码核查**：[dsh/index.ts:107-124](https://github.com/Weaxs/stock-analysis-plugin/blob/59ddec6cca18a23e15a52ef2047e089b0a68c4c3/dsh/index.ts#L107-L124)

目录存在才登记技能

<details>
<summary>查看原文（18行）</summary>

```text
function registerSkills(ctx: Context) {
  if (!existsSync(skillsDir)) return;
  for (const child of readdirSync(skillsDir, { withFileTypes: true })) {
    if (!child.isDirectory()) continue;
    const skillFile = join(skillsDir, child.name, "SKILL.md");
    if (!existsSync(skillFile)) continue;
    const raw = readFileSync(skillFile, "utf-8");
    ctx.skills.register({
      name: child.name,
      description: frontmatterValue(raw, "description") ?? child.name,
      // The registry-facing body drops the frontmatter (metadata is carried by
      // the explicit name/description fields above).
      content: raw.replace(/^---\r?\n[\s\S]*?\r?\n---\r?\n?/, "").trimStart(),
      source: "bundled",
      path: skillFile,
      resourceBase: { kind: "directory", path: join(skillsDir, child.name) },
    });
  }
```

</details>

**依据 2 · 源码核查**：[dsh/index.ts:151-164](https://github.com/Weaxs/stock-analysis-plugin/blob/59ddec6cca18a23e15a52ef2047e089b0a68c4c3/dsh/index.ts#L151-L164)

装配发现与面板

<details>
<summary>查看原文（14行）</summary>

```text
  const createDashboardRunner = executor === __defaultExecutor
    ? () => {
        const pool = new PythonWorkerPool({ pythonBin, toolsDir, fallback: runPy });
        return {
          runPy: (script: string, args: string[], timeoutMs?: number, signal?: AbortSignal) =>
            pool.run(script, args, timeoutMs, signal),
          dispose: () => pool.dispose(),
        };
      }
    : undefined;
  registerDashboard(ctx, runPy, createDashboardRunner);
  registerSkills(ctx);
  return registerStockTools(ctx, tools, config.toolDiscovery !== false);
}
```

</details>

**依据 3 · 源码核查**：[dsh/discovery.ts:9-17](https://github.com/Weaxs/stock-analysis-plugin/blob/59ddec6cca18a23e15a52ef2047e089b0a68c4c3/dsh/discovery.ts#L9-L17)

兼容路径

```text
export function registerStockTools(ctx: Context, tools: ToolDefinition[], enabled: boolean) {
  if (enabled && typeof ctx.tools.include === "function" && typeof ctx.tools.getAll === "function") {
    return registerAgentTools(ctx, tools);
  }
  if (enabled && "resolve" in ctx.tools && typeof ctx.tools.resolve === "function" && !ctx.tools.get(SEARCH)) {
    return registerLegacyTools(ctx, tools);
  }
  for (const tool of tools) ctx.tools.register(tool);
}
```

**依据 4 · 源码核查**：[dsh/discovery.ts:29-39](https://github.com/Weaxs/stock-analysis-plugin/blob/59ddec6cca18a23e15a52ef2047e089b0a68c4c3/dsh/discovery.ts#L29-L39)

注册表及同名处理

<details>
<summary>查看原文（11行）</summary>

```text
async function registerAgentTools(ctx: Context, tools: ToolDefinition[]) {
  if (lookup(ctx, SEARCH)) {
    for (const tool of tools) ctx.tools.register(tool);
    return;
  }
  // Older dsh releases do not export the registry class.
  const { AgentToolRegistry } = await import("@deepseek-ai/dsh-tools/pipeline");
  const registry = new AgentToolRegistry();
  for (const tool of tools) registry.register(tool);
  const loaded = installSearch(ctx, tools, registry);
  ctx.tools.include(registry);
```

</details>

**依据 5 · 源码核查**：[dsh/discovery.ts:110-137](https://github.com/Weaxs/stock-analysis-plugin/blob/59ddec6cca18a23e15a52ef2047e089b0a68c4c3/dsh/discovery.ts#L110-L137)

排序、范围探测和保留集合

<details>
<summary>查看原文（28行）</summary>

```text
      const matches = candidates
        .map(({tool, text}) => {
          const score = (tool.name === needle ? 1000 : 0) + (text.includes(needle) ? 10 : 0)
            + terms.reduce((sum, term, index) => sum + weights[index]
              * (tool.name.includes(term) ? 3 : text.includes(term) ? 1 : 0), 0);
          return {tool, score};
        })
        .filter(match => match.score > 0)
        .sort((a, b) => b.score - a.score || a.tool.name.length - b.tool.name.length || a.tool.name.localeCompare(b.tool.name));
      const set = new Set(loaded.get(agent));
      const found = [];
      try {
        for (const {tool} of matches) {
          if (registry) {
            // A hidden tool cannot be resolved. Probe one match synchronously
            // through the host's scoped restrictions before reporting it.
            registry.set(agent, [SEARCH, ...set, tool.name]);
            if (ctx.tools.get(tool.name, agent) !== registry.get(tool.name)) continue;
          }
          set.add(tool.name);
          found.push(tool);
          if (found.length === limit) break;
        }
        loaded.set(agent, set);
      } finally {
        registry?.set(agent, [SEARCH, ...(loaded.get(agent) ?? [])]);
      }
      return JSON.stringify({loaded: found});
```

</details>

**依据 6 · 源码核查**：[tools/tool_dispatch.json:280-287](https://github.com/Weaxs/stock-analysis-plugin/blob/59ddec6cca18a23e15a52ef2047e089b0a68c4c3/tools/tool_dispatch.json#L280-L287)

筛选映射

```text
  "screen_stocks": {
    "script": "screener.py",
    "args": [
      "screen",
      { "flag": "--market", "param": "market", "default": "A" },
      { "flag": "--top", "param": "top", "default": 20 },
      { "flag": "--config", "param": "config", "when": "truthy" },
      { "switch": "--l2", "param": "l2" }
```

**依据 7 · 源码核查**：[tools/tool_dispatch.json:314-320](https://github.com/Weaxs/stock-analysis-plugin/blob/59ddec6cca18a23e15a52ef2047e089b0a68c4c3/tools/tool_dispatch.json#L314-L320)

回测映射

```text
  "run_backtest": {
    "script": "backtest.py",
    "args": [
      "run",
      { "pos": "strategy" },
      { "pos": "symbol" },
      { "flag": "--start", "param": "start", "when": "truthy" },
```

#### 缺口

- 未评估自然语言查询命中率。
  **影响**：不能保证减少上下文成本。
  **进一步探讨**：按同一查询集比对发现模式与完整列表的选中率。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 页面仍有价格是否代表刷新成功？

**研究主题**：工程质量与复用、依赖、兼容与流程、效果与总成本

#### 完整回答

仪表盘依赖网页服务，按服务生命周期创建工作池，不能复用时退到普通执行路径。刷新成功更新时间和值，失败保留上次值并记错误，前端可显示旧值标记且限制告警。已有缓存使页面不至于完全空白，也让用户必须查看错误提示。运行需 Python 和行情服务，安装清单声明准备脚本；卸载服务时释放路由和进程池，自选列表仍需另行管理。

#### 证据与依据

**依据 1 · 源码核查**：[dsh/dashboard.ts:843-862](https://github.com/Weaxs/stock-analysis-plugin/blob/59ddec6cca18a23e15a52ef2047e089b0a68c4c3/dsh/dashboard.ts#L843-L862)

自选文件、服务和释放

<details>
<summary>查看原文（20行）</summary>

```text
  if (typeof ctx.inject !== "function") return;
  const here = dirname(fileURLToPath(import.meta.url));
  // Published/dev bundle: dist/web next to dist/index.js; running dsh/index.ts from source uses the last build.
  const webDir = [join(here, "web"), join(here, "dist", "web")].find(dir => existsSync(join(dir, "app.js"))) ?? join(here, "web");
  const dataRoot = process.env.DSH_HOME || join(homedir(), ".dsh");
  const watchlistFile = process.env.STOCK_WATCHLIST_FILE || join(dataRoot, "stock-analysis", "watchlist.json");
  const plugin = installedPlugin(here);
  ctx.inject(["webServer"], nested => {
    const c = nested as WebServerContext;
    c.effect(() => {
      // Fresh worker pool per webServer activation so Cordis service restarts do not reuse a disposed pool.
      const runner = createRunner?.();
      const handler = createDashboardHandler({ runPy: runner?.runPy ?? runPy, watchlistFile, webDir, digestFile: process.env.STOCK_WATCHLIST_DIGEST_FILE, warm: true, plugin });
      const disposeRoute = c.webServer.register({ kind: "prefix", path: DASHBOARD_BASE, handler });
      return () => {
        handler.dispose();
        disposeRoute();
        runner?.dispose();
      };
    });
```

</details>

**依据 2 · 源码核查**：[dsh/client.ts:207-212](https://github.com/Weaxs/stock-analysis-plugin/blob/59ddec6cca18a23e15a52ef2047e089b0a68c4c3/dsh/client.ts#L207-L212)

侧栏入口

```text
      ctx.slots.inject("sidebar.panellist", () =>
        ctx.slots.register({ name: "sidebar.panellist", id: PANEL, order: 7, label: "股票仪表盘" }, StockIcon));
      ctx.slots.inject("main", () => ctx.slots.register({ name: "main", key: PANEL }, DashboardPanel));
    }

    return { isPlugin: true, inject: ["slots"], apply };
```

**依据 3 · 源码核查**：[dsh/worker-pool.ts:96-108](https://github.com/Weaxs/stock-analysis-plugin/blob/59ddec6cca18a23e15a52ef2047e089b0a68c4c3/dsh/worker-pool.ts#L96-L108)

回退和取消

<details>
<summary>查看原文（13行）</summary>

```text
  async run(script: string, args: string[], timeoutMs?: number, signal?: AbortSignal): Promise<string> {
    if (!this.canPool(script, args)) {
      this.fallbackActive += 1;
      this.trimIdle();
      try {
        return await this.opts.fallback(script, args, timeoutMs, signal);
      } finally {
        this.fallbackActive -= 1;
      }
    }
    if (signal?.aborted) {
      return cliJson("", failureMessage({ name: "AbortError" }));
    }
```

</details>

**依据 4 · 源码核查**：[dsh/dashboard.ts:502-517](https://github.com/Weaxs/stock-analysis-plugin/blob/59ddec6cca18a23e15a52ef2047e089b0a68c4c3/dsh/dashboard.ts#L502-L517)

成功和失败时间分开

<details>
<summary>查看原文（16行）</summary>

```text
    const task = (job.batched ? job.run() : limiter.run(job.priority, job.run)).then(
      value => {
        entry.value = value;
        entry.error = null;
        entry.failures = 0;
        entry.updatedAt = Date.now();
      },
      error => {
        // Keep the last good value; the page marks it as possibly stale.
        entry.error = safeError(error instanceof Error ? error.message : null, "数据暂不可用");
        entry.failures++;
      },
    ).finally(() => {
      entry.running = false;
      entry.checkedAt = Date.now();
      inflight.delete(task);
```

</details>

**依据 5 · 源码核查**：[dsh/web/app.ts:781-795](https://github.com/Weaxs/stock-analysis-plugin/blob/59ddec6cca18a23e15a52ef2047e089b0a68c4c3/dsh/web/app.ts#L781-L795)

限制告警并提示陈旧

<details>
<summary>查看原文（15行）</summary>

```text
    const hitAlert = alertsEnabled && !item.quoteError && !quote?.stale ? alertHit(item.symbol, price) : null;
    if (hitAlert) row.classList.add("is-alert");

    const nameCell = el("td", "c-name");
    const fullName = quote?.name || item.symbol;
    nameCell.append(el("span", "name", fullName));
    const meta = el("div", "meta");
    meta.append(el("span", "code", item.symbol), el("span", "tag", WATCH_REGION_NAMES[item.region]));
    const grp = state.groups[item.symbol];
    if (grp) meta.append(el("span", "tag group-tag", `#${grp}`));
    if (hitAlert) meta.append(el("span", "tag alert-badge", hitAlert));
    if (item.region === "fund" && quote?.nav_date) meta.append(el("span", "", `净值日 ${quote.nav_date}`));
    if (item.region === "advisor" && quote?.advisor_org) meta.append(el("span", "", quote.advisor_org));
    if (item.region !== "fund" && quote?.stale) meta.append(el("span", "stale", "报价可能不是最新"));
    if (item.quoteError) meta.append(el("span", "stale", quote ? "更新失败，显示上次数据" : item.quoteError));
```

</details>

**依据 6 · 源码核查**：[dsh/package.json:32-49](https://github.com/Weaxs/stock-analysis-plugin/blob/59ddec6cca18a23e15a52ef2047e089b0a68c4c3/dsh/package.json#L32-L49)

安装脚本和发布范围

<details>
<summary>查看原文（18行）</summary>

```text
  "scripts": {
    "postinstall": "node scripts/setup-python.mjs"
  },
  "files": [
    "dist/",
    "icon.svg",
    "locale/*.json",
    "research.patch.yml",
    "deepseek-search.patch.yml",
    "cordis.patch.yml",
    "README.md",
    "tools/",
    "skills/",
    "!skills/**/__pycache__/**",
    "schemas/",
    "templates/",
    "strategies/",
    "scripts/"
```

</details>

#### 缺口

- 数据许可、缓存新鲜度及进程量未测。
  **影响**：无法承诺及时更新或开销。
  **进一步探讨**：在模拟数据上记录更新时刻与失败提示。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 并列展示标的类型与最后成功时间能否减少误读？

**研究主题**：新假设与验证、采用判断、效果与总成本

#### 完整回答

建议观察。两端调用参数不同，失败后又能保留旧值，故可尝试在会话和面板统一显示标的类型、数据来源与最后成功时间。用同一批含过期和同码异类的历史样本对照逐条查源、当前界面和新增标记，测误认率与复核工时。若错误不降或核对更慢则放弃。仅用于研究资料整理，不据此交易。

#### 证据与依据

**依据 1 · 源码核查**：[dsh/dashboard.ts:502-517](https://github.com/Weaxs/stock-analysis-plugin/blob/59ddec6cca18a23e15a52ef2047e089b0a68c4c3/dsh/dashboard.ts#L502-L517)

检查时间可能晚于数据更新时间

<details>
<summary>查看原文（16行）</summary>

```text
    const task = (job.batched ? job.run() : limiter.run(job.priority, job.run)).then(
      value => {
        entry.value = value;
        entry.error = null;
        entry.failures = 0;
        entry.updatedAt = Date.now();
      },
      error => {
        // Keep the last good value; the page marks it as possibly stale.
        entry.error = safeError(error instanceof Error ? error.message : null, "数据暂不可用");
        entry.failures++;
      },
    ).finally(() => {
      entry.running = false;
      entry.checkedAt = Date.now();
      inflight.delete(task);
```

</details>

**依据 2 · 源码核查**：[tools/stock_data.py:1420-1431](https://github.com/Weaxs/stock-analysis-plugin/blob/59ddec6cca18a23e15a52ef2047e089b0a68c4c3/tools/stock_data.py#L1420-L1431)

同码查询分支

<details>
<summary>查看原文（12行）</summary>

```text
    # Preserve explicit exchange prefixes for stocks and indices sharing a fund code.
    fund_fallback = watchlist and re.fullmatch(r"[0-9]{6}", args.symbol)
    symbol = _cn_code(args.symbol) if fund_fallback else args.symbol
    try:
        result = quote_a(symbol, evidence=True) if market == "A" else quote_yf(symbol, evidence=True)
    except Exception as e:
        result = {"error": error_message(e)}
        if fund_fallback and isinstance(e, _ExchangeQuoteMissing):
            fund = cmd_fund_quote(args, trend_count=30)
            if "error" in fund:
                return {"error": f"fund_quote:{args.symbol}: {fund['error']}"}
            return fund
```

</details>

#### 缺口

- 缺少用户对照数据。
  **影响**：不能代替原始行情核查。
  **进一步探讨**：先复核同码与过期样本，无法解释时退回原数据源。

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
