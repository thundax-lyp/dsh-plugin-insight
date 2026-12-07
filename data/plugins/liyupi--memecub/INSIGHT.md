# Memecub

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[4f9a0d0](https://github.com/liyupi/memecub/tree/4f9a0d0adf4aa2837c0f55590e49cc2a2f8fd8f0)

<!-- BEGIN META -->
[![GitHub ★ 40](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=40&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/liyupi/memecub) [![npm 30d 508](https://img.shields.io/static/v1?label=npm+30d&message=508&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-memecub) [![最新发布 2026-11-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-memecub)
<!-- END META -->

> **功能**：在 DSH 中连接远程表情图库，按情绪找图，在文章中插入带来源与署名信息的 Markdown。

> **亮点**：[Q01](#research-q01) 技能把配图位置、情绪关键词和带署名的 Markdown 联在一套编辑流程中。

> **主要限制**：[Q02](#research-q02) 远端匹配会接收正文，素材来源和授权仍需核对。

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
  - [Q01 · 怎样从文章段落得到合适的表情包？](#detail-section-11)
  - [Q02 · 短查询与一键配图对外发送的数据有什么差异？](#detail-section-12)
  - [Q03 · 插件本体负责什么，实际消费如何形成？](#detail-section-13)
  - [Q04 · 怎样验收它是否值得加入编辑节奏？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：公开中文稿件的编辑和内容运营。

手工从图库找素材，编辑自行确定配图位置并整理来源。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 技能 | 组织找图及写回 | 需编辑审稿 |
| 远程 MCP | 访问素材 | 取决于远端可用性 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| DSH skills 与远程网络 | 必要 | 挂载技能和素材服务 | 使用手工图库 |
| 服务账号 | 部分接口 | 整稿或生成 | 普通搜索或手工 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 找图 | 编辑选择公开稿和情绪词 | 查核出处 |
| 交付 | 编辑收录合适图片 | 留存署名或跳过 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次 | 按服务额度 | 校对来源 | 无实测 |
| 持续 | 搜索与制作计费可能不同 | 重查署名及素材有效性 | 以当前服务为准 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 位置与署名 | 作者提供流程与字段 | 真实贴合与许可 |

> **思考**：[Q02](#research-q02) 远端匹配会接收正文，素材来源和授权仍需核对。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 技能把配图位置、情绪关键词和带署名的 Markdown 联在一套编辑流程中。

[Q02](#research-q02) 短查询与整稿匹配的发送范围需要分开核对。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 远端匹配会接收正文，素材来源和授权仍需核对。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 用公开短稿比较三张配图的匹配、出处、署名和编辑时间。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持双入口。远端素材覆盖、匹配质量与使用费用未实测。

- 已检查：作者 README、包清单、源码路径 README.md、cordis.patch.yml、dsh/index.js、package.json、skills/memecub/SKILL.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包的 DSH 技能、远端连接方式和配图约定。未连接远端服务、发送文章或验证图片许可。
- 下一步：核对来源、插入位置和最终稿，记录真实调用消耗。

**分析版本**

- **仓库**：[liyupi/memecub](https://github.com/liyupi/memecub)
- **版本号**：1.0.0（[固定提交 4f9a0d0](https://github.com/liyupi/memecub/tree/4f9a0d0adf4aa2837c0f55590e49cc2a2f8fd8f0)）
- **版本日期**：2026-11-26（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 验证写回前的逐图来源清单能否减少漏查。

核对来源、插入位置和最终稿，记录真实调用消耗。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 4 | 510 | — | — | 4918 |
| .ts | source | 3 | 456 | 409 | 15 | — |
| .js | source | 1 | 61 | 55 | 0 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/liyupi/memecub/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/liyupi/memecub/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/liyupi/memecub/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：怎样在 DSH 给公开中文稿件配表情包，并把选图质量、对外传输和来源核对变成可验收步骤？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 怎样从文章段落得到合适的表情包？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

编辑器由 DSH 模型通读稿件，挑值得配图的段落，再把情绪或角色名作为简短搜索词。技能约定按语言搜，优先贴合语气并复用服务返回的带署名 Markdown，最终报告图片的位置和跳过项。和直接按关键词找图相比，额外结构是配图位置、人的反应和应保留的署名。实际搜索排序由远端服务决定。

#### 证据与依据

**依据 1 · 作者声明**：[skills/memecub/SKILL.md:42-52](https://github.com/liyupi/memecub/blob/4f9a0d0adf4aa2837c0f55590e49cc2a2f8fd8f0/skills/memecub/SKILL.md#L42-L52)

技能列出挑选、搜索、插入和回报。

<details>
<summary>查看原文（11行）</summary>

```text
## Placing memes into an article

Do the reading yourself; only call memecub for search. This keeps cost low and gives better picks.

1. **Read the whole piece.** Note its language, tone, audience, and whether it is commercial (ads, sponsored posts, client work).
2. **Pick the spots.** Default to one image per 400–600 words (Chinese: per 600–1000 characters), at most one per section, never more than the user asked for. Good spots: a punchline, a surprise or reveal, a pain point the reader recognizes, a win, an ironic aside. Skip the title, the first sentence, code blocks, tables and anything solemn.
3. **Describe each spot as a reaction, not a topic.** Search for what the reader should *feel*. Chinese 表情包 searches work best as short 2–4 character phrases: `无语`, `裂开`, `震惊`, `摸鱼`, `打工人`, `崩溃`, `感动哭了`. English: `facepalm`, `mind blown`, `this is fine`, `side eye`. For a named character (熊猫头, 奶龙, Drake) or the user's own mascot, search the name too.
4. **Search in the article's language first**, 2–3 phrasings per spot, with `min_size=150`. Chinese articles get Chinese 表情包 from Chinese queries; English queries mostly return English memes and emoji, so use them only as a fallback. For commercial pieces add `commercial=1` if the user wants to stay safe.
5. **Choose.** Prefer, in order: matches the reaction precisely; the caption (`title`) fits the sentence; visual variety across the article (don't use the same character twice in a row). Never reuse an image in one article.
6. **Insert** each image on its own line right after the paragraph it reacts to, with a blank line before and after, using the result's `markdown` field unchanged. It already includes the credit line when the license requires one; do not strip it.
7. **Report back** with a short list: where each image went, which image, and whether it is cleared for commercial use. Mention any spot you skipped because nothing fit well. Do not invent images or URLs.
```

</details>

#### 缺口

- 未送稿实测。
  **影响**：不能确认语气匹配与中文覆盖。
  **进一步探讨**：使用不涉隐私的公开短稿对照手工选图。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 短查询与一键配图对外发送的数据有什么差异？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

分段方式仅需要发送简短反应查询。服务端一键方式文档要求正文，返回修改后文稿和未放置的槽位，采用前需要确认素材允许发送。作者约定搜索结果带商用和署名字段，发布者应逐图核对来源及实际使用许可，服务元数据可作为核查入口。

#### 证据与依据

**依据 1 · 作者声明**：[skills/memecub/SKILL.md:8-13](https://github.com/liyupi/memecub/blob/4f9a0d0adf4aa2837c0f55590e49cc2a2f8fd8f0/skills/memecub/SKILL.md#L8-L13)

许可与署名字段为服务约定。

```text
memecub covers trending memes: Chinese 表情包 / 斗图 (熊猫头, 奶龙, 金馆长, 吗喽…), English reaction memes and templates (Drake, This Is Fine, Doge…), plus openly licensed emoji and art.

- Memes collected from the web: `license.commercial_use: false`.
- Openly licensed images: `license.commercial_use: true`, with `attribution` (a ready credit line) when `license.attribution_required` is true.

Each result has a `markdown` field that already contains the credit line when one is required.
```

**依据 2 · 作者声明**：[skills/memecub/SKILL.md:54-64](https://github.com/liyupi/memecub/blob/4f9a0d0adf4aa2837c0f55590e49cc2a2f8fd8f0/skills/memecub/SKILL.md#L54-L64)

一键匹配输入和服务返回结构。

<details>
<summary>查看原文（11行）</summary>

````text
## One-shot alternative

If the user has a key and just wants it done server-side:

```bash
curl -s -X POST https://memecub.com/api/v1/match \
  -H "Authorization: Bearer $MEMECUB_API_KEY" -H "Content-Type: application/json" \
  -d '{"text": "<the article, JSON-escaped>", "count": 4, "commercial": false}'
```

The response has `data.markdown` (the article with memes inserted) and `data.slots` (each spot, the chosen meme, alternatives, and `placed: false` if the sentence could not be found). It costs 20 credits per image actually placed (spots it could not fill and failed runs are not charged). Doing the reading yourself and calling search per spot costs 1 credit each, so prefer that.
````

</details>

#### 缺口

- 未核验远端留存和图库授权。
  **影响**：不能把作者字段当许可审查或数据保密的证明。
  **进一步探讨**：公开样稿核对原始许可与实际请求范围。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 插件本体负责什么，实际消费如何形成？

**研究主题**：依赖、兼容与流程、效果与总成本

#### 完整回答

发布入口在有 skills 服务时注册 bundled 技能，profile 另挂远程 MCP。技能还记载通过 HTTPS 搜索的路径，核心素材和匹配都依赖远端。作者给出的搜索、整稿匹配和生成计费不同，核算前应向服务查实际额度。无远端时可手工配图。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:1-9](https://github.com/liyupi/memecub/blob/4f9a0d0adf4aa2837c0f55590e49cc2a2f8fd8f0/cordis.patch.yml#L1-L9)

配置远端和本地注册。

```text
- insert:
    - id: memecub-mcp
      name: '@deepseek-ai/dsh-mcp-client'
      config:
        serverName: memecub
        transport: streamable-http
        url: https://memecub.com/mcp
    - id: memecub-skill
      name: 'dsh-plugin-memecub'
```

**依据 2 · 源码核查**：[dsh/index.js:29-59](https://github.com/liyupi/memecub/blob/4f9a0d0adf4aa2837c0f55590e49cc2a2f8fd8f0/dsh/index.js#L29-L59)

技能面向用户和模型。

<details>
<summary>查看原文（31行）</summary>

```text
export const name = "dsh-plugin-memecub";
export const inject = ["skills"];

export function apply(ctx) {
  const raw = readFileSync(SKILL_FILE, "utf8");
  const { meta, body } = parseFrontmatter(raw);
  const skillName = meta.name || "memecub";
  const description =
    meta.description ||
    "Search Chinese 表情包 and English reaction memes, place them into articles, or draw custom memes with AI.";

  const entry = {
    name: skillName,
    description,
    content: body,
    filePath: SKILL_FILE,
    source: "bundled",
    rank: BUNDLED_SKILL_RANK,
    invocation: {
      modelInvocable: true,
      userInvocable: true,
    },
  };

  if (ctx?.skills && typeof ctx.skills.registerProvider === "function") {
    ctx.skills.registerProvider({
      name: "dsh-plugin-memecub",
      rank: BUNDLED_SKILL_RANK,
      list: () => [entry],
      get: (id) => (id === skillName ? entry : undefined),
    });
```

</details>

**依据 3 · 作者声明**：[skills/memecub/SKILL.md:62-72](https://github.com/liyupi/memecub/blob/4f9a0d0adf4aa2837c0f55590e49cc2a2f8fd8f0/skills/memecub/SKILL.md#L62-L72)

作者给出匹配与生成额度。

<details>
<summary>查看原文（11行）</summary>

````text
```

The response has `data.markdown` (the article with memes inserted) and `data.slots` (each spot, the chosen meme, alternatives, and `placed: false` if the sentence could not be found). It costs 20 credits per image actually placed (spots it could not fill and failed runs are not charged). Doing the reading yourself and calling search per spot costs 1 credit each, so prefer that.

## Finding a single meme

For "find me a meme for X": search 2–3 phrasings, show the top 3–5 as Markdown images with whether each is cleared for commercial use, and let the user choose.

## Making a custom meme with AI

When nothing in the library fits after 2–3 searches, or the user explicitly asks for a meme of their own (their mascot, a specific joke, an English version of a Chinese meme), memecub can draw one. It needs `MEMECUB_API_KEY`, costs 500 credits per image (refunded if generation fails or is refused) and takes 10–30 seconds, so search first and confirm with the user before generating more than one.
````

</details>

#### 缺口

- 未检查当前额度或制品。
  **影响**：不能据固定说明估算实际现金与延迟。
  **进一步探讨**：仅用固定公开样例记录一次调用与消耗。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样验收它是否值得加入编辑节奏？

**研究主题**：采用判断、新假设与验证

#### 完整回答

挑一篇已公开的中文文章，让同一个人按相同图数要求做手工版和插件版。比较选图贴合度、出处、署名是否正确与返工时间。若没有合适来源就回到手工选择或保留原稿。可进一步验证把图的来源和使用条件在写回前放到同一份清单，能否减少漏查。

#### 证据与依据

**依据 1 · 作者声明**：[skills/memecub/SKILL.md:46-52](https://github.com/liyupi/memecub/blob/4f9a0d0adf4aa2837c0f55590e49cc2a2f8fd8f0/skills/memecub/SKILL.md#L46-L52)

技能定义可以复核的插入位置和报告。

```text
1. **Read the whole piece.** Note its language, tone, audience, and whether it is commercial (ads, sponsored posts, client work).
2. **Pick the spots.** Default to one image per 400–600 words (Chinese: per 600–1000 characters), at most one per section, never more than the user asked for. Good spots: a punchline, a surprise or reveal, a pain point the reader recognizes, a win, an ironic aside. Skip the title, the first sentence, code blocks, tables and anything solemn.
3. **Describe each spot as a reaction, not a topic.** Search for what the reader should *feel*. Chinese 表情包 searches work best as short 2–4 character phrases: `无语`, `裂开`, `震惊`, `摸鱼`, `打工人`, `崩溃`, `感动哭了`. English: `facepalm`, `mind blown`, `this is fine`, `side eye`. For a named character (熊猫头, 奶龙, Drake) or the user's own mascot, search the name too.
4. **Search in the article's language first**, 2–3 phrasings per spot, with `min_size=150`. Chinese articles get Chinese 表情包 from Chinese queries; English queries mostly return English memes and emoji, so use them only as a fallback. For commercial pieces add `commercial=1` if the user wants to stay safe.
5. **Choose.** Prefer, in order: matches the reaction precisely; the caption (`title`) fits the sentence; visual variety across the article (don't use the same character twice in a row). Never reuse an image in one article.
6. **Insert** each image on its own line right after the paragraph it reacts to, with a blank line before and after, using the result's `markdown` field unchanged. It already includes the credit line when the license requires one; do not strip it.
7. **Report back** with a short list: where each image went, which image, and whether it is cleared for commercial use. Mention any spot you skipped because nothing fit well. Do not invent images or URLs.
```

#### 缺口

- 没有成稿对照结果。
  **影响**：建议限于小规模编辑测试。
  **进一步探讨**：记录人审通过、来源命中、遗漏和编辑时间。

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
