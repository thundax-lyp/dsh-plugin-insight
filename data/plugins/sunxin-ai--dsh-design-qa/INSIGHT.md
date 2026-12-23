# dsh-design-qa

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[4174127](https://github.com/sunxin-ai/dsh-design-qa/tree/4174127f90c8dc34820ab9e6eee741561eaedb8a)

<!-- BEGIN META -->
[![GitHub ★ 44](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=44&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/sunxin-ai/dsh-design-qa) [![npm 30d 1,261](https://img.shields.io/static/v1?label=npm+30d&message=1%2C261&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-design-qa) [![最新发布 2026-08-20](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-20&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-design-qa)
<!-- END META -->

> **功能**：让纯文本模型通过另一条多模态路由询问图片内容。

> **亮点**：可把截图问题直接交给视觉模型，减少人工转述。[Q01](#research-q01)

> **主要限制**：拒绝截断答案仍无法排除流畅的错读，谁来验收按钮文字？[Q02](#research-q02)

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
  - [Q01 · 截图如何变成主模型可用的答案？](#detail-section-11)
  - [Q02 · 何时拿不到可信答案？](#detail-section-12)
  - [Q03 · 与手工读图相比值得吗？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：前端开发者要把设计稿上的文字和位置交给纯文本模型核对。

人工查看截图并转述给模型。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力|主要用途|使用条件与边界 |
| ---|---|--- |
| 图像转问|读取界面细节|需要另一条视觉路由 |

#### 启动与依赖

| 依赖或条件|是否必需|用途|缺失或不满足时 |
| ---|---|---|--- |
| 纯文本主模型|工具必需|发起转问|视觉主模型遭拒 |
| 支持图片的路由|必需|执行识别|配置名称不保证可用 |
| 附件和本地目录|粘贴场景需要|暂存图片|写入可能失败 |

#### 启动步骤

| 步骤|执行者与动作|成功判据或失败处理 |
| ---|---|--- |
| 准备|开发者核实外发许可|准备已标注截图 |
| 加载|启用插件并单独核对路由|确认工具可见 |
| 提问|指定控件与文字|截断时缩小问题 |
| 验收|对照原图|错读就手工核验 |

#### 成本

| 阶段|现金与资源成本|人工与时间投入|已知条件与未知项 |
| ---|---|---|--- |
| 首次使用|路由费用未知|检查权限|接入时长未知 |
| 持续使用|视觉请求及磁盘副本|逐项校验|单项价格未知 |
| 失败恢复|重试可能收费|手工转述并核对残留|耗时未知 |

#### 效果

| 效果项|当前证据支持|尚不能确定 |
| ---|---|--- |
| 图像问答|输出回答文本|设计还原准确性未知 |

> **思考**：拒绝截断答案仍无法排除流畅的错读，谁来验收按钮文字？[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：可把截图问题直接交给视觉模型，减少人工转述。[Q01](#research-q01)

在工具执行时检查当前路由，避免有视觉输入能力时重复转发。

<a id="detail-section-5"></a>

### 1.4 主要限制

拒绝截断答案仍无法排除流畅的错读，谁来验收按钮文字？[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

只试允许外发的样图，先问已知文字，有误就回看原图。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

转问机制已核，识别效果与分区方案未实测。

- 已检查：作者 README、包清单、源码路径 README.md、package.json、cordis.patch.yml、lib/index.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅检查工具转问，不确认模型供应商实际可用。
- 下一步：比较开放和分区提问的逐项错读率。

**分析版本**

- **仓库**：[sunxin-ai/dsh-design-qa](https://github.com/sunxin-ai/dsh-design-qa)
- **版本号**：0.1.4（[固定提交 4174127](https://github.com/sunxin-ai/dsh-design-qa/tree/4174127f90c8dc34820ab9e6eee741561eaedb8a)）
- **版本日期**：2026-12-18（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

分区域提问并允许报告看不清，或能减少密集界面上的遗漏。[Q03](#research-q03)

比较开放和分区提问的逐项错读率。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 6 | 1666 | 1124 | 450 | — |
| .md | source | 41 | 3044 | — | — | 37104 |
| .js | source | 1 | 483 | 370 | 121 | — |
| .ts | source | 1 | 637 | 411 | 199 | — |
| .mjs | test | 1 | 245 | 234 | 0 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-23），可前往 [GitHub Issues](https://github.com/sunxin-ai/dsh-design-qa/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：纯文本主模型能否可靠核对设计稿中的具体元素？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 截图如何变成主模型可用的答案？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

纯文本主模型可以通过工具转问另一条识图路由。对照稿件还原界面的开发者原先要把截图内容手工描述给模型；现在进入步骤时会尝试保存图片，工具解析图片参数，把附件和具体问题交给视觉模型，取回文字供主模型继续使用。已有原生视觉能力的路由会被拒绝转问。作者期待实现设计还原，但返回文字并不等于完成画面对比。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:9-13](https://github.com/sunxin-ai/dsh-design-qa/blob/4174127f90c8dc34820ab9e6eee741561eaedb8a/README.md#L9-L13)

作者目标。

```text
**让 DeepSeek Harness 里的纯文本模型能看图。**

做这个是为了在 DSH 上实现**产品设计**这项能力：从设计稿写出实现、再自己判断实现得像不像、
不像就修 —— 而 DeepSeek 写得了代码却看不见图，判定那一环做不了。本插件通过一个工具把
多模态能力借给它，让它具备执行产品设计功能所需的那只眼睛。
```

**依据 2 · 源码核查**：[package.json:58-62](https://github.com/sunxin-ai/dsh-design-qa/blob/4174127f90c8dc34820ab9e6eee741561eaedb8a/package.json#L58-L62)

入口与补丁。

```text
  "main": "./lib/index.js",
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    }
```

**依据 3 · 源码核查**：[cordis.patch.yml:12-17](https://github.com/sunxin-ai/dsh-design-qa/blob/4174127f90c8dc34820ab9e6eee741561eaedb8a/cordis.patch.yml#L12-L17)

加载配置。

```text
- insert:
    - id: design-qa
      name: dsh-design-qa
      config:
        provider: bailian
        model: qwen3.8-max
```

**依据 4 · 源码核查**：[lib/index.js:412-421](https://github.com/sunxin-ai/dsh-design-qa/blob/4174127f90c8dc34820ab9e6eee741561eaedb8a/lib/index.js#L412-L421)

注册监听和工具。

<details>
<summary>查看原文（10行）</summary>

```text
function apply(ctx, config) {
	ctx.on("agent/pre-step", async (payload, next) => {
		const decision = await next();
		if (decision.kind !== "enter") return decision;
		for (const message of decision.messages) if (Array.isArray(message.content)) await spillImages(ctx, message.content);
		return decision;
	});
	ctx.tools.register(defineTool({
		name: "deepseek_vision",
		description: "看一张图并回答关于它的问题。图片不进入本模型的上下文 —— 它被转交给配置的多模态模型，只有回答的文字回到这里。用户粘贴图片时，你看到的是一行 `[图片 …]` 提示；想知道图上是什么，把提示里的附件 id 传给本工具。\n\n一次把要读的点**一起问完**（\"标题是什么？按钮文案是什么？右上角图标是什么？\"），不要一个问题调一次 —— 每次调用都要重新把整张图送进识图模型，按像素计费。\n\n返回的内容与你的记忆或常识冲突时，**以本工具看到的为准**：图可能被改过、可能不是你以为的那个版本。需要确认就带着更具体的问题再调一次本工具。不要改用读源码、下载图片自己做像素分析、或凭印象作答来代替看图 —— 那既慢又不可靠。",
```

</details>

**依据 5 · 源码核查**：[lib/index.js:459-469](https://github.com/sunxin-ai/dsh-design-qa/blob/4174127f90c8dc34820ab9e6eee741561eaedb8a/lib/index.js#L459-L469)

执行条件和输出。

<details>
<summary>查看原文（11行）</summary>

```text
		async execute(args, exec) {
			if (await routeAcceptsImages(ctx, exec.agent, exec.signal)) throw new Error("dsh-design-qa: 当前模型本身就能看图，请直接看，不要用 deepseek_vision 转一手。 本工具只服务于看不到图片内容的纯文本模型。");
			await assertVisionRoute(ctx, config, exec.signal);
			const resolved = await resolveImageArg(args.image_path);
			const answer = await askVision(ctx, config, resolved, args.question, exec.signal);
			if (answer.trim().length === 0) throw new Error("dsh-design-qa: 识图返回空内容");
			return {
				image_path: resolved,
				question: args.question,
				answer: answer.trim()
			};
```

</details>

**依据 6 · 源码核查**：[lib/index.js:85-97](https://github.com/sunxin-ai/dsh-design-qa/blob/4174127f90c8dc34820ab9e6eee741561eaedb8a/lib/index.js#L85-L97)

图片与问题组合。

<details>
<summary>查看原文（13行）</summary>

```text
		messages: [createUserMessage({
			content: [{
				type: "image",
				attachment: ref
			}, {
				type: "text",
				text: prompt
			}],
			source: {
				kind: "plugin",
				plugin: name
			}
		})],
```

</details>

**依据 7 · 源码核查**：[lib/index.js:453-456](https://github.com/sunxin-ai/dsh-design-qa/blob/4174127f90c8dc34820ab9e6eee741561eaedb8a/lib/index.js#L453-L456)

展示回答。

```text
			render: (_args, value) => [{
				type: "text",
				text: value.answer
			}]
```

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 何时拿不到可信答案？

**研究主题**：依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

需要可接收图片的第二路模型，安装补丁只写供应商与模型名称。粘贴图片会尝试落盘，单个附件写失败被忽略，因而不能据工具出现推断图片可取。流被取消、报错、达到输出上限或结果为空都会拒绝交付；正常结束仍可能读错按钮文案。仅用可外发图片，核对磁盘副本和原图，避免把非空文本当作验收。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:9-11](https://github.com/sunxin-ai/dsh-design-qa/blob/4174127f90c8dc34820ab9e6eee741561eaedb8a/cordis.patch.yml#L9-L11)

路由配置另行处理。

```text
# 识图路由不在这里声明 —— 补丁层的 config 是整体替换而非深合并，
# 在这里写 llm-pi-ai 会抹掉 $DSH_HOME/settings.yaml 里已有的其它路由。
# 路由、skill、本体补丁由 `node install.mjs --route-only` 补齐，见 README。
```

**依据 2 · 源码核查**：[lib/index.js:42-42](https://github.com/sunxin-ai/dsh-design-qa/blob/4174127f90c8dc34820ab9e6eee741561eaedb8a/lib/index.js#L42-L42)

识图路由要求。

```text
	if ((await ctx.llm.resolveModelInfo(config.provider, config.model, signal)).inputModalities?.includes("image") !== true) throw new Error(`dsh-design-qa: 路由 "${config.provider}/${config.model}" 未声明 image 输入。 在 $DSH_HOME/settings.yaml 的 llm-pi-ai.providers 下补上该路由，并在其 models 条目里写 input: [text, image]； 未声明 image 的路由会被图像通路的门禁拒绝，这与 read_image 的行为一致。`);
```

**依据 3 · 源码核查**：[lib/index.js:369-380](https://github.com/sunxin-ai/dsh-design-qa/blob/4174127f90c8dc34820ab9e6eee741561eaedb8a/lib/index.js#L369-L380)

附件保存及异常。

<details>
<summary>查看原文（12行）</summary>

```text
	const images = blocks.filter((block) => block.type === "image");
	if (images.length === 0) return;
	await mkdir(SPILL_DIR, { recursive: true });
	for (const block of images) {
		const ref = block.attachment;
		if (spilled.has(ref.attachmentId)) continue;
		const path = spillPath(ref.attachmentId, ref.mediaType);
		try {
			await writeFile(path, (await ctx.attachments.readImage(ref)).data);
			spilled.set(ref.attachmentId, path);
		} catch {}
	}
```

</details>

**依据 4 · 源码核查**：[lib/index.js:100-104](https://github.com/sunxin-ai/dsh-design-qa/blob/4174127f90c8dc34820ab9e6eee741561eaedb8a/lib/index.js#L100-L104)

流式结束判断。

```text
	for await (const chunk of ctx.llm.stream(options)) assembler.push(chunk);
	const finish = assembler.finish;
	if (finish.kind === "error" || finish.kind === "aborted") throw new Error(`dsh-design-qa: 识图调用失败（${finish.failure.code}）：${finish.failure.message}`);
	if (finish.kind === "max-tokens") throw new Error(`dsh-design-qa: 识图输出被 maxTokens=${config.maxTokens} 截断。请调高插件配置的 maxTokens，或把问题问得更具体 —— 具体问题的回答本来也更短、更可靠。`);
	return assembler.blocks().filter((block) => block.type === "text").map((block) => block.text).join("");
```

**依据 5 · 源码核查**：[lib/index.js:464-464](https://github.com/sunxin-ai/dsh-design-qa/blob/4174127f90c8dc34820ab9e6eee741561eaedb8a/lib/index.js#L464-L464)

空回答处理。

```text
			if (answer.trim().length === 0) throw new Error("dsh-design-qa: 识图返回空内容");
```

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 与手工读图相比值得吗？

**研究主题**：效果与总成本、新假设与验证、采用判断

#### 完整回答

对重复核对文案和控件位置的任务，可先试一次合并提问，避免逐项上传。提出按区域列出待查项并允许明确回答看不清，可能减少遗漏，但密集截图仍可能混淆。将已标注截图分别交给人工、开放提问和分区提问，若分区没有减少误读或复核时间反增就退回人工。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:420-432](https://github.com/sunxin-ai/dsh-design-qa/blob/4174127f90c8dc34820ab9e6eee741561eaedb8a/lib/index.js#L420-L432)

工具建议具体提问。

<details>
<summary>查看原文（13行）</summary>

```text
		name: "deepseek_vision",
		description: "看一张图并回答关于它的问题。图片不进入本模型的上下文 —— 它被转交给配置的多模态模型，只有回答的文字回到这里。用户粘贴图片时，你看到的是一行 `[图片 …]` 提示；想知道图上是什么，把提示里的附件 id 传给本工具。\n\n一次把要读的点**一起问完**（\"标题是什么？按钮文案是什么？右上角图标是什么？\"），不要一个问题调一次 —— 每次调用都要重新把整张图送进识图模型，按像素计费。\n\n返回的内容与你的记忆或常识冲突时，**以本工具看到的为准**：图可能被改过、可能不是你以为的那个版本。需要确认就带着更具体的问题再调一次本工具。不要改用读源码、下载图片自己做像素分析、或凭印象作答来代替看图 —— 那既慢又不可靠。",
		parameters: {
			image_path: {
				type: "string",
				required: true,
				description: "三选一：图片的绝对路径；http(s) 图片地址（文档、网页里的图直接传 URL）；或上下文 `[图片 …]` 提示里的附件 id（`attachment=<id>` 或裸 id 都行）。"
			},
			question: {
				type: "string",
				required: true,
				description: "要问的问题。问得越具体，回答越可靠；「这是什么」这类开放问题只会得到概览。"
			}
```

</details>

**依据 2 · 源码核查**：[lib/index.js:100-104](https://github.com/sunxin-ai/dsh-design-qa/blob/4174127f90c8dc34820ab9e6eee741561eaedb8a/lib/index.js#L100-L104)

文本输出仍需复核。

```text
	for await (const chunk of ctx.llm.stream(options)) assembler.push(chunk);
	const finish = assembler.finish;
	if (finish.kind === "error" || finish.kind === "aborted") throw new Error(`dsh-design-qa: 识图调用失败（${finish.failure.code}）：${finish.failure.message}`);
	if (finish.kind === "max-tokens") throw new Error(`dsh-design-qa: 识图输出被 maxTokens=${config.maxTokens} 截断。请调高插件配置的 maxTokens，或把问题问得更具体 —— 具体问题的回答本来也更短、更可靠。`);
	return assembler.blocks().filter((block) => block.type === "text").map((block) => block.text).join("");
```

#### 缺口

- 缺少标注集与账单
  **影响**：无法比较每项正确核对的代价
  **进一步探讨**：按区域记录错读、耗时和调用费用。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
