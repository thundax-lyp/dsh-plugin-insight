# 千星沙箱知识工具箱

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[59f978a](https://github.com/duduk233/dsh-plugin-miliastra-toolbox/tree/59f978a9a5b94e0685424f9aa53df944b4d9066e)

<!-- BEGIN META -->
[![GitHub ★ 43](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=43&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/duduk233/dsh-plugin-miliastra-toolbox) [![npm 30d 941](https://img.shields.io/static/v1?label=npm+30d&message=941&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-miliastra-toolbox) [![最新发布 2026-12-13](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-13&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-miliastra-toolbox)
<!-- END META -->

> **功能**：在 DSH 会话查询千星沙箱的节点、指南和客户端脚本资料。

> **亮点**：把客户端标题检索和取文接进会话，减少切换页面的操作。[Q01](#research-q01)

> **主要限制**：工具关闭后技能仍能出现，搜索空值也不能证明资料不存在。[Q02](#research-q02)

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
  - [Q01 · 同一个搜索能覆盖两端吗？](#detail-section-11)
  - [Q02 · 有返回值是否足以采用？](#detail-section-12)
  - [Q03 · 如何评价分流代价？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：编辑器作者反复排查控件时要确认引用资料对应正确执行端。

自己在网站或书签中查找。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力|主要用途|使用条件与边界 |
| ---|---|--- |
| 服务端查询|语义检索|不覆盖客户端 |
| 客户端取文|按标题查询|需开启工具 |

#### 启动与依赖

| 依赖或条件|是否必需|用途|缺失或不满足时 |
| ---|---|---|--- |
| Node 22.19 及以上和工具技能服务|必需|挂载插件|可能无法启动 |
| 远端知识接口|必需|检索正文|无答案 |
| 客户端工具开关|查客户端时必需|按标题取文|无法走该工具链 |

#### 启动步骤

| 步骤|执行者与动作|成功判据或失败处理 |
| ---|---|--- |
| 准备|选一篇已知客户端文档|记下出处 |
| 加载|启用插件与客户端工具|确认列表可用 |
| 查询|按标题取文|核对版本与段落 |
| 验收|对照原文|不符退回手查 |

#### 成本

| 阶段|现金与资源成本|人工与时间投入|已知条件与未知项 |
| ---|---|---|--- |
| 首次使用|网络费用未知|确认接口|设置时间未知 |
| 持续使用|可能多轮请求|复核来源|价格未知 |
| 失败恢复|重试流量未知|回查书签|耗时未知 |

#### 效果

| 效果项|当前证据支持|尚不能确定 |
| ---|---|--- |
| 知识查询|按端选择工具|语料新鲜度未知 |

> **思考**：工具关闭后技能仍能出现，搜索空值也不能证明资料不存在。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把客户端标题检索和取文接进会话，减少切换页面的操作。[Q01](#research-q01)

统一解析业务错误便于各工具复用，但空结果缺少原因分类。

<a id="detail-section-5"></a>

### 1.4 主要限制

工具关闭后技能仍能出现，搜索空值也不能证明资料不存在。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

用有出处的客户端问题试查，拿不到匹配正文便回查原文。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

分端入口可核，真实语料覆盖与分流收益未测。

- 已检查：作者 README、包清单、源码路径 README.md、package.json、cordis.yml、lib/index.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：未核对远端服务和语料规模。
- 下一步：对照书签查阅，记录正确引用率和耗时。

**分析版本**

- **仓库**：[duduk233/dsh-plugin-miliastra-toolbox](https://github.com/duduk233/dsh-plugin-miliastra-toolbox)
- **版本号**：0.2.0（[固定提交 59f978a](https://github.com/duduk233/dsh-plugin-miliastra-toolbox/tree/59f978a9a5b94e0685424f9aa53df944b4d9066e)）
- **版本日期**：2026-12-13（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

查找前先标明执行端，可能减少两类文档混用。[Q03](#research-q03)

对照书签查阅，记录正确引用率和耗时。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 1 | 266 | 207 | 60 | — |
| .md | source | 3 | 419 | — | — | 5113 |
| .ts | source | 5 | 351 | 248 | 82 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-23），可前往 [GitHub Issues](https://github.com/duduk233/dsh-plugin-miliastra-toolbox/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：千星编辑器作者如何避免把客户端问题查到服务端资料中？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 同一个搜索能覆盖两端吗？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

不能按统一搜索处理。千星编辑器作者排查节点与客户端控件时，需要先选符合执行端的资料。补丁加载后注册两份技能；工具说明把语义检索限定到服务端，客户端则默认另挂标题列表和按标题取文工具。相比自己翻网页，可以直接在会话请求具体文档，但关闭客户端工具仍会注册技能，看到技能并不保证这条工具链可用。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:1-3](https://github.com/duduk233/dsh-plugin-miliastra-toolbox/blob/59f978a9a5b94e0685424f9aa53df944b4d9066e/README.md#L1-L3)

作者定位。

```text
# dsh-plugin-miliastra-toolbox

在 DeepSeek Harness 里直接问[千星沙箱](https://ugc.070077.xyz)（原神千星奇域 UGC 编辑器）的问题：节点用法与参数、官方指南 / 教程 / FAQ、玩法排障。覆盖 300+ 篇官方文档，另含 10 篇客户端控件与客户端脚本（lua）文档。
```

**依据 2 · 源码核查**：[package.json:8-11](https://github.com/duduk233/dsh-plugin-miliastra-toolbox/blob/59f978a9a5b94e0685424f9aa53df944b4d9066e/package.json#L8-L11)

入口与宿主声明。

```text
  "main": "lib/index.js",
  "engines": {
    "node": ">=22.19",
    "dsh": "^0.1.0-rc.6 || ^0.2.0-rc.1 || ^0.3.0-alpha.1"
```

**依据 3 · 源码核查**：[package.json:62-65](https://github.com/duduk233/dsh-plugin-miliastra-toolbox/blob/59f978a9a5b94e0685424f9aa53df944b4d9066e/package.json#L62-L65)

补丁。

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.yml"
    }
```

**依据 4 · 源码核查**：[cordis.yml:5-10](https://github.com/duduk233/dsh-plugin-miliastra-toolbox/blob/59f978a9a5b94e0685424f9aa53df944b4d9066e/cordis.yml#L5-L10)

解析包名。

```text
- insert:
    - id: miliastra-knowledge
      # name 必须是 Node 能解析到的模块名，即 package.json 的 name（npm 包名）。
      # 不能写成 'miliastra-knowledge'（那是插件在 cordis context 里的注册名，对应 src/index.ts 的 export const name），
      # 否则 loader 执行 import('miliastra-knowledge') 会 ERR_MODULE_NOT_FOUND。
      name: dsh-plugin-miliastra-toolbox
```

**依据 5 · 源码核查**：[lib/index.js:255-266](https://github.com/duduk233/dsh-plugin-miliastra-toolbox/blob/59f978a9a5b94e0685424f9aa53df944b4d9066e/lib/index.js#L255-L266)

注入与开关。

<details>
<summary>查看原文（12行）</summary>

```text
const inject = ["tools", "skills"];
const Config = Schema.object({
	baseUrl: Schema.string().default("https://ugc.070077.xyz"),
	timeoutMs: Schema.number().default(3e4),
	clientTools: Schema.boolean().default(true)
});
function apply(ctx, config) {
	registerMiliastraTools(ctx, { baseUrl: config.baseUrl.replace(/\/+$/, "") }, config.timeoutMs, config.clientTools !== false);
	registerMiliastraSkill(ctx);
}
//#endregion
export { Config, apply, inject, name };
```

</details>

**依据 6 · 源码核查**：[lib/index.js:40-42](https://github.com/duduk233/dsh-plugin-miliastra-toolbox/blob/59f978a9a5b94e0685424f9aa53df944b4d9066e/lib/index.js#L40-L42)

两份技能注册。

```text
function registerMiliastraSkill(ctx) {
	ctx.skills.register(knowledgeSkill);
	ctx.skills.register(luaSkill);
```

**依据 7 · 源码核查**：[lib/index.js:171-173](https://github.com/duduk233/dsh-plugin-miliastra-toolbox/blob/59f978a9a5b94e0685424f9aa53df944b4d9066e/lib/index.js#L171-L173)

语义范围为工具描述。

```text
	ctx.tools.register(hostIndependent(defineTool({
		name: "rag_search",
		description: "对千星沙箱知识库做自然语言语义检索，返回相关文档片段（含相似度 similarity 与来源文档）。适合开放问题与「为什么不触发/不生效」类排障；能用节点名或文档名直接定位时优先用 get_node_info / get_document。仅覆盖服务端语料，客户端语料请用 list_client_documents / get_client_document。",
```

**依据 8 · 源码核查**：[lib/index.js:204-206](https://github.com/duduk233/dsh-plugin-miliastra-toolbox/blob/59f978a9a5b94e0685424f9aa53df944b4d9066e/lib/index.js#L204-L206)

按条件挂载。

```text
	if (includeClientTools) {
		ctx.tools.register(hostIndependent(defineTool({
			name: "list_client_documents",
```

**依据 9 · 源码核查**：[lib/index.js:220-225](https://github.com/duduk233/dsh-plugin-miliastra-toolbox/blob/59f978a9a5b94e0685424f9aa53df944b4d9066e/lib/index.js#L220-L225)

列表请求。

```text
			timeoutMs,
			isConcurrencySafe: () => true,
			async execute(args, exec) {
				if (args.keywords !== void 0) requireQueries(args.keywords, "keywords");
				return await callSkillApi(client, "list_client_documents", args.keywords === void 0 ? {} : { keywords: args.keywords }, exec.signal);
			}
```

**依据 10 · 源码核查**：[lib/index.js:245-248](https://github.com/duduk233/dsh-plugin-miliastra-toolbox/blob/59f978a9a5b94e0685424f9aa53df944b4d9066e/lib/index.js#L245-L248)

标题取文。

```text
			async execute(args, exec) {
				requireQueries(args.titles, "titles");
				return await callSkillApi(client, "get_client_document", { titles: args.titles }, exec.signal);
			}
```

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 有返回值是否足以采用？

**研究主题**：工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

不能。查询作为 JSON 发往配置的知识服务，检索会校验条数并传递取消信号，网络失败、非成功响应或业务拒绝都不能提供答案。即使业务成功，缺 result 也会返回空值。这里没有验证知识更新时间或资料是否匹配正在使用的编辑器版本，不能把空值解释为功能不存在。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:193-202](https://github.com/duduk233/dsh-plugin-miliastra-toolbox/blob/59f978a9a5b94e0685424f9aa53df944b4d9066e/lib/index.js#L193-L202)

范围检查与查询。

<details>
<summary>查看原文（10行）</summary>

```text
		timeoutMs,
		isConcurrencySafe: () => true,
		async execute(args, exec) {
			requireQueries(args.queries, "queries");
			if (args.top_k !== void 0 && (args.top_k < 1 || args.top_k > 20)) throw new ToolArgsError(["top_k must be between 1 and 20"]);
			return await callSkillApi(client, "rag_search", args.top_k === void 0 ? { queries: args.queries } : {
				queries: args.queries,
				top_k: args.top_k
			}, exec.signal);
		}
```

</details>

**依据 2 · 源码核查**：[lib/index.js:58-73](https://github.com/duduk233/dsh-plugin-miliastra-toolbox/blob/59f978a9a5b94e0685424f9aa53df944b4d9066e/lib/index.js#L58-L73)

请求与空值。

<details>
<summary>查看原文（16行）</summary>

```text
	const response = await fetch(`${client.baseUrl}/api/v1/skills/miliastra-knowledge/tools/${tool}`, {
		method: "POST",
		headers: {
			"Content-Type": "application/json",
			Accept: "application/json"
		},
		body: JSON.stringify(body),
		signal
	});
	if (!response.ok) throw new Error(`miliastra-knowledge ${tool}: HTTP ${response.status}`);
	const envelope = await response.json();
	if (!envelope.success) {
		const detail = typeof envelope.error === "string" ? envelope.error : JSON.stringify(envelope.error);
		throw new Error(`miliastra-knowledge ${tool}: ${detail ?? "request rejected"}`);
	}
	return envelope.data?.result ?? null;
```

</details>

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 如何评价分流代价？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

先用公开且已知出处的问题试查，逐项对照原文。对已持有书签的人，先列标题再取正文可能增加调用。可在查询前要求确认执行端，并比较手工查阅、直接搜索和先分流三组的错误引用率；若错误不减或正确定位时间增加就退回书签。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:171-173](https://github.com/duduk233/dsh-plugin-miliastra-toolbox/blob/59f978a9a5b94e0685424f9aa53df944b4d9066e/lib/index.js#L171-L173)

搜索适用端。

```text
	ctx.tools.register(hostIndependent(defineTool({
		name: "rag_search",
		description: "对千星沙箱知识库做自然语言语义检索，返回相关文档片段（含相似度 similarity 与来源文档）。适合开放问题与「为什么不触发/不生效」类排障；能用节点名或文档名直接定位时优先用 get_node_info / get_document。仅覆盖服务端语料，客户端语料请用 list_client_documents / get_client_document。",
```

**依据 2 · 源码核查**：[lib/index.js:245-248](https://github.com/duduk233/dsh-plugin-miliastra-toolbox/blob/59f978a9a5b94e0685424f9aa53df944b4d9066e/lib/index.js#L245-L248)

精确取文要求标题。

```text
			async execute(args, exec) {
				requireQueries(args.titles, "titles");
				return await callSkillApi(client, "get_client_document", { titles: args.titles }, exec.signal);
			}
```

#### 缺口

- 未取得实时语料与调用账单
  **影响**：不能确认每次正确定位的成本
  **进一步探讨**：记录来源版本、请求数、单次费用与复查时间。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
