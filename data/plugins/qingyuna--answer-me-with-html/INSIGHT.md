# Answer me with HTML

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[dd02b7a](https://github.com/QingYunA/answer-me-with-html/tree/dd02b7a5bdb11f8a4fdcb611b20f81f85fb15697)

<!-- BEGIN META -->
[![GitHub ★ 6,852](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=6%2C852&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/QingYunA/answer-me-with-html)
<!-- END META -->

> **功能**：将 Markdown 草稿生成包含图示、分步讲解和图片的单页 HTML，供本地浏览与复核。

> **亮点**：将图示布局和分步交互交给 CLI，用同一页面组织可选择的方案卡片与可人工转发的复核回执；额外导出与语音各有独立边界。[Q01](#research-q01) [Q02](#research-q02) [Q04](#research-q04)

> **主要限制**：格式检查和脚本策略约束输出，不能确认事实或是否可分享；原稿和本地图可能嵌入 HTML，讨论状态还可能保存到浏览器或服务端，点击复制或打印要核对实际结果。[Q02](#research-q02) [Q03](#research-q03) [Q04](#research-q04)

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
  - [Q01 · 一页 HTML 能替架构解释者完成哪一步？](#detail-section-11)
  - [Q02 · 分步说明和大图查看的新版交互有什么约束？](#detail-section-12)
  - [Q03 · 本地素材和草稿进入 HTML 后，交付边界是什么？](#detail-section-13)
  - [Q04 · 什么情况下值得试用或退回纯文字？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：经常向团队解释调用链或状态流程的开发者可以用本地单页讲解稿展示结构与步骤。[Q01](#research-q01)

Markdown 便于直接发给阅读者，手工 HTML 可精调展示。插件把布局和步骤连接交给独立渲染器。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 结构化解释页 | 把草稿变为本地图文页面 | 需要 Node 与可用目录 |
| 分步导览与图像查看 | 按节点阅读说明和原图 | 依赖浏览器及相应脚本 |
| 讨论回执 | 收集方案、评论和批注，供手动转交 | 浏览器或服务稿与实际复制分开 |
| 另存 PDF 和 PNG | 提供浏览器菜单或独立 CLI 输出 | 分别验证环境和成品 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| Node 20+ | 是 | 执行 CLI | 退回文字 |
| DSH 文件技能 provider | 宿主路径才需 | 读取技能与规则 | CLI 仍独立 |
| 授权输出目录与浏览器 | 生成和验收必需 | 读写并核对页面 | 改用文字 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 开发者写无敏感 Markdown 草稿 | 关系与现象可核 |
| 渲染 | CLI 检查并创建本地解释页 | 保留草稿和旧页 |
| 验收 | 读者打开并复核方向、链接及素材 | 不清晰时回文字 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 运行环境资源未测 | 核版本和输出目录 | 安装未执行 |
| 持续 | 模型、浏览器、页面与回复状态占用未知 | 核对原稿、图片及讨论内容 | 收益未测 |
| 导出与语音 | 浏览器光栅化、写盘及语音服务用量未知 | 复核每件文件和作用域 | 可能逐项部分完成 |
| 失败恢复 | 重渲染或保留文件占用未知 | 查旧页、复制原稿或退纯字幕 | 仅整理获准产物 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 排版 | 自动布局、图片和分步引导 | 读者错误率 |
| 反馈 | 选项、评论和批注合成可复制回执 | 宿主浏览与持久化 |
| 另存 | 页面打印与 CLI 产物顺序分开 | 目标环境可用性 |

> **思考**：格式检查和脚本策略约束输出，不能确认事实或是否可分享；原稿和本地图可能嵌入 HTML，讨论状态还可能保存到浏览器或服务端，点击复制或打印要核对实际结果。[Q02](#research-q02) [Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：将图示布局和分步交互交给 CLI，用同一页面组织可选择的方案卡片与可人工转发的复核回执；额外导出与语音各有独立边界。[Q01](#research-q01) [Q02](#research-q02) [Q04](#research-q04)

渲染先于替换，样式与固定哈希脚本随内容装配。讨论回执按状态和页面版本保存及读取，剪贴板、导出与语音各有独立失败路径。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-5"></a>

### 1.4 主要限制

格式检查和脚本策略约束输出，不能确认事实或是否可分享；原稿和本地图可能嵌入 HTML，讨论状态还可能保存到浏览器或服务端，点击复制或打印要核对实际结果。[Q02](#research-q02) [Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-6"></a>

### 1.5 使用建议

先从无敏感短流程试一页，核对实际 HTML 的源稿、图文和目标阅读端。任何复制失败应复核手工文本，另存失败保留原 HTML 或用文字继续；确需语音且配置不可核对时用纯字幕。[Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持组件挂载、渲染与说明交互。宿主预览、导出和任务收益未实际验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、skills/answer-me-with-html/SKILL.md、src/cli.js、src/steps.js、changelog/0.6.4.md、src/runtime/image-lightbox.js、src/render.js、src/components/ask.js、src/runtime/reply.js、src/components/state.js、src/components/api.js、src/components/class.js、package.json、src/images.js、src/csp.js、src/page.js、src/serve.js、src/runtime/export-menu.js、src/export.js、src/video/tts.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：检查固定根包与代表性 steps、图像、ask 卡片、复制和状态回执、输出菜单及 CLI 导出、语音选择与提交数据路径。state、api、class 仅核对单独的解析或渲染入口，不将所有组合宣称已复核。没有运行生成器、浏览器、DSH 预览、导出或配音。
- 下一步：用同一非敏感样稿核对无／有代码步骤、交互卡片、重载回执及剪贴板退路，再独立核 PDF、PNG 与字幕输出。实际读取目标和总时间均需对照纯文本。[Q04](#research-q04)

**分析版本**

- **仓库**：[QingYunA/answer-me-with-html](https://github.com/QingYunA/answer-me-with-html)
- **版本号**：0.6.4（[固定提交 dd02b7a](https://github.com/QingYunA/answer-me-with-html/tree/dd02b7a5bdb11f8a4fdcb611b20f81f85fb15697)）
- **版本日期**：2026-12-04（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

在关键节点旁标明依据和人工核对状态，可能帮助读者发现箭头与内容不一致。待通过错误边对照验证。[Q04](#research-q04)

用同一非敏感样稿核对无／有代码步骤、交互卡片、重载回执及剪贴板退路，再独立核 PDF、PNG 与字幕输出。实际读取目标和总时间均需对照纯文本。[Q04](#research-q04)

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 91 | 5061 | — | — | 76129 |
| .mjs | source | 15 | 17379 | 16528 | 639 | — |
| .js | source | 136 | 19773 | 16347 | 2269 | — |
| .md | example | 9 | 565 | — | — | 3601 |
| .js | test | 108 | 25921 | 22564 | 1230 | — |

</details>

**活跃度**

[![Issue 未关闭 8](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=8&color=737b86&logo=github)](https://github.com/QingYunA/answer-me-with-html/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 29](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=29&color=737b86&logo=github)](https://github.com/QingYunA/answer-me-with-html/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 27](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=27&color=737b86&logo=github)](https://github.com/QingYunA/answer-me-with-html/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：技术说明者如何交付一页可复核的解释页，并控制图、草稿和阅读边界？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 一页 HTML 能替架构解释者完成哪一步？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

反复向团队讲解一条调用链的开发者，可以把标题、节点和关系写在可修订的 Markdown 草稿，让 CLI 生成布局和样式。纯 Markdown 更方便直接发给终端用户，手工 HTML 更灵活；本包的增量是让模型提供内容与结构，布局由可复用程序处理。DSH 组合补丁独立挂载文件技能 provider，定位已安装包的技能目录，入口为空不影响此路径。技能区分用户交付和内部研究报告，CLI 在草稿渲染错误时先返回，成功写入才处理旧页面。合格交付需要看得懂的流程、可打开的页面及复核过的节点说明。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:13-19](https://github.com/QingYunA/answer-me-with-html/blob/dd02b7a5bdb11f8a4fdcb611b20f81f85fb15697/cordis.patch.yml#L13-L19)

真正注册宿主技能目录。

```text
- insert:
    - id: answer-me-with-html-skill
      name: '@deepseek-ai/dsh-skill-filesystem'
      config:
        providerName: answer-me-with-html
        includeDefaultRoots: false
        bundledSkillDir: !!js process.getBuiltinModule('node:path').join(process.getBuiltinModule('node:path').dirname(process.getBuiltinModule('node:module').createRequire(baseUrl).resolve('answer-me-with-html/package.json')), 'skills')
```

**依据 2 · 源码核查**：[skills/answer-me-with-html/SKILL.md:18-22](https://github.com/QingYunA/answer-me-with-html/blob/dd02b7a5bdb11f8a4fdcb611b20f81f85fb15697/skills/answer-me-with-html/SKILL.md#L18-L22)

草稿与生成器分工。

```text
# Answer me with HTML: answer a complex question with one HTML page

You write only the **content draft** (extended Markdown). The `am` CLI does all layout, colours, dark mode and diagram coordinates. **Do not hand-write HTML / CSS / SVG.**

Reply to the user, and write the draft, in the user's language.
```

**依据 3 · 源码核查**：[skills/answer-me-with-html/SKILL.md:30-47](https://github.com/QingYunA/answer-me-with-html/blob/dd02b7a5bdb11f8a4fdcb611b20f81f85fb15697/skills/answer-me-with-html/SKILL.md#L30-L47)

任务划分与内部交付边界。

<details>
<summary>查看原文（18行）</summary>

```text
## 1. Decide: produce a page or not

Produce a page if any of these is true:
- There are ≥3 interrelated concepts, and the reader needs to see how they relate.
- There is a flow, protocol, call chain or state transition (especially with branches or several actors).
- There is a comparison across ≥3 dimensions, a trade-off between options, or a "can / cannot" list.
- There is a hierarchy or an evolution over time.

Otherwise answer in plain text. When unsure: the more the question "needs a picture to understand", the more it calls for a page.

When the user asks you to explain a repository, draw its architecture or show how its code is organized: read `${CLAUDE_SKILL_DIR}/references/codebase.md` and follow it before you write the draft.

Automatic pages are for replies to the user. An internal report returned to another agent is not one:

- If a parent agent or a coordinator delegated research, implementation, a review or a progress report, return the text or structure it asked for, with the findings and the evidence. Render no page.
- The parent consolidates the reports. Its reply to the user follows the normal rules of this section.
- If the delegated task explicitly asks for a page, render it, and return the page path together with the verification details the parent asked for. A video needs an explicit video request; delegation alone never authorizes one.
- Judge this by who receives the reply and what was asked for, not by the host or agent name.
```

</details>

**依据 4 · 源码核查**：[src/cli.js:356-375](https://github.com/QingYunA/answer-me-with-html/blob/dd02b7a5bdb11f8a4fdcb611b20f81f85fb15697/src/cli.js#L356-L375)

先渲染，再写出和处理旧页面。

<details>
<summary>查看原文（20行）</summary>

```text
  const { theme, mode, style } = config.values;
  await loadMath(src);
  let result;
  try {
    result = renderDoc(src, { theme: opts.theme, template: opts.template, style: opts.style, mode: opts.mode }, { theme, mode, style }, { themes: ctx.themes, baseDir, codeDir: ctx.io.cwd ?? process.cwd(), update: updateFor(config, ctx), closeAfter: config.values.close_after_reply, colophon: config.values.colophon, scale: config.values.scale });
  } catch (e) {
    return reportDraftError(e, src, from, ctx);
  }
  const file = outputPath('pages', nameSource(result.meta), opts, ctx, pages);
  if (!file) return 2;
  const written = emit(result, file, ctx, { fallback: opts.out ? undefined : 'pages', pages, modeFrom: replaced });
  if (!written) return 1;
  if (opts.out && !extname(file)) print('! -o names a file without an extension; use .html for an HTML page');
  // Delete the earlier attempt only now: a render that fails above keeps it.
  if (replaced && replaced !== resolve(written)) removeEarlier(replaced, ctx);
  keepDraft(result, src, from, ctx);
  // A page with STE, code, ref or math warnings is likely to be rendered again, so it opens only when --open asks for it.
  const held = !opts.open && hasRetryWarnings(result) && shouldOpen(opts, ctx.env, config.values);
  if (held) print(`  Not opened because of the warnings; to render again, add --replace ${written}`);
  return finish(written, held ? { ...opts, 'no-open': true } : opts, config, ctx);
```

</details>

#### 缺口

- 没有同一问题在 Markdown 与解释页中的合格结果对照。
  **影响**：图形可能更便于浏览，但耗时与事实错误率未知。
  **进一步探讨**：用同一服务调用链测两种交付下的复核正确率和耗时。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 分步说明和大图查看的新版交互有什么约束？

**研究主题**：工程质量与复用、功能与机制

#### 完整回答

有图无代码时，steps 解释档把每行首个冒号前的文本作项目名，后面作为说明，不要求代码行号；配代码档保持行引用和配对。交付时图和说明可以一起浏览，无脚本时作者说明仍由编号支持阅读。当前固定提交新增图像查看器，目标从相应正文图片过滤掉有链接祖先的元素，保持链接导航；其他图可用点击、Enter 或空格打开，ESC 关闭并把焦点送回原图。渲染器仅在需要时附加对应运行脚本并以同一页面策略固定脚本哈希。节点命中和图片能放大仅改善阅读操作，因果方向和素材正确仍需审稿。

这版的 ask 将问题与带可选预览的卡片绑定，每个选项最多带一个预览，草稿中用建议标签标记；建议与读者实际选中或触碰状态单独写入回执。回复框把选择、面板评论和块备注合成为 Markdown，并提供原文预览与复制。使用者仍需检查实际文本后主动交给 Agent，勾选或打开告知框都不会自动发出反馈。复制失败时保留可手动复制的文本并显示失败，不能把点击视为回复已送达。另有 state、api 和 class 三个独立 DSL 组件分别表达状态、端点和类关系；本轮定位解析和渲染入口，未逐一核对布局、语法错误、导出和视觉结果，评分依据集中在分步、图像和讨论交接。

#### 证据与依据

**依据 1 · 源码核查**：[src/steps.js:39-59](https://github.com/QingYunA/answer-me-with-html/blob/dd02b7a5bdb11f8a4fdcb611b20f81f85fb15697/src/steps.js#L39-L59)

无代码解释档与普通解析分流。

<details>
<summary>查看原文（21行）</summary>

```text
// Explain mode (no code block): "Place order: The customer pays." → { item, head, note, line }. There are no line numbers, so the item is
// everything before the first colon, and it may end in a number ("Step 2").
function parseExplained(text, line) {
  noImage(text, line);
  const colon = text.indexOf(':');
  if (colon < 0) throw new ComponentError(`steps: write each step as ${EXPLAIN_FORM}, for example "Start: Begin here."`, line);
  const item = text.slice(0, colon).trim();
  if (!item) throw new ComponentError(`steps: write the item before its explanation; ${EXPLAIN_FORM}`, line);
  return { item, head: item, note: text.slice(colon + 1).trim(), line };
}

// mode: 'code' (a step names lines of the code block) or 'explain' (a step is an item and its explanation).
export function parseSteps(text, mode = 'code') {
  const parse = mode === 'explain' ? parseExplained : parseStep;
  const steps = contentLines(text).map((l) => parse(l.text, l.line));
  if (!steps.length) throw new ComponentError(`steps: write at least one step, as ${mode === 'explain' ? EXPLAIN_FORM : FORM}`, 1);
  return steps;
}

// An item is matched by its text. Backticks and runs of spaces do not count, so `parse()` in a tree label is found by parse().
export const normalize = (text) => String(text).replace(/`/g, '').replace(/\s+/g, ' ').trim();
```

</details>

**依据 2 · 源码核查**：[src/steps.js:126-134](https://github.com/QingYunA/answer-me-with-html/blob/dd02b7a5bdb11f8a4fdcb611b20f81f85fb15697/src/steps.js#L126-L134)

生成解释或代码档的布局与说明。

```text
// The pair (or the code alone, for a walkthrough) with its list. The labels the runtime needs for its bar come along as data-.
// mode 'explain': the pair already holds the list, and the hint is the one for a list instead of code.
export function stepsBlock(pair, steps, ui, mode = 'code') {
  const t = labels(ui);
  const m = steps.length;
  const explain = mode === 'explain';
  const hint = explain ? t.hintExplain ?? en.ui.steps.hintExplain : t.hint;
  const after = explain ? '' : stepsList(steps, ui);
  return `<div class="am-steps"${explain ? ' data-mode="explain"' : ''} data-steps="${m}" data-count="${esc(t.count)}" data-idle="${esc(fill(t.idle, { m }))}" data-prev="${esc(t.prev)}" data-next="${esc(t.next)}" data-hint="${esc(hint)}" data-bar="${esc(t.bar)}"><div class="am-steps-pair">${pair}</div>${after}</div>`;
```

**依据 3 · 作者声明**：[changelog/0.6.4.md:47-49](https://github.com/QingYunA/answer-me-with-html/blob/dd02b7a5bdb11f8a4fdcb611b20f81f85fb15697/changelog/0.6.4.md#L47-L49)

作者说明无脚本与编号行为。

```text
- **在页面上**：图和带编号的讲解列表按你书写的先后并排；窄屏时上下堆叠，图在上。点击图中的项目或某条讲解（或在两者上按 Enter、空格），项目、它的连线和那条讲解一起高亮。“上一步”“下一步”和方向键切换，当前讲解会滚进视野；Esc 取消。
- **打印、PNG、PDF 和没有脚本时**：每一步的编号标在它的图项目上，旁边是带编号的讲解列表。
- **写法**：每行写 `<项目>: <讲解>`，不带行号。`am render` 会报告不在图里的项目；如果这一步看起来是带着行号写的，也会提示。有代码的面板和 0.6.3 一样。
```

**依据 4 · 源码核查**：[src/runtime/image-lightbox.js:1-6](https://github.com/QingYunA/answer-me-with-html/blob/dd02b7a5bdb11f8a4fdcb611b20f81f85fb15697/src/runtime/image-lightbox.js#L1-L6)

排除带链接图片。

```text
// Pages with an image only: src/render.js adds this script after the page script.
// A Markdown image fits its panel; click it, or press Enter / Space, to inspect the full image.
(() => {
  // A linked image keeps its link; the viewer is for images that stand on their own.
  const images = [...document.querySelectorAll('.am-md img, .am-intro img, .am-panel-body img[src]')].filter((image) => !image.closest('a[href]'));
  if (!images.length || !document.body) return;
```

**依据 5 · 源码核查**：[src/runtime/image-lightbox.js:28-60](https://github.com/QingYunA/answer-me-with-html/blob/dd02b7a5bdb11f8a4fdcb611b20f81f85fb15697/src/runtime/image-lightbox.js#L28-L60)

焦点、打开及键触发机制。

<details>
<summary>查看原文（33行）</summary>

```text
  const hide = () => {
    if (lightbox.hidden) return;
    lightbox.hidden = true;
    document.body.classList.remove('am-image-lightbox-open');
    active?.focus();
    active = null;
  };
  const show = (image) => {
    active = image;
    large.src = image.currentSrc || image.src;
    large.alt = image.alt || '';
    lightbox.setAttribute('aria-label', image.alt || openLabel);
    lightbox.hidden = false;
    document.body.classList.add('am-image-lightbox-open');
    close.focus();
  };

  for (const image of images) {
    image.loading ||= 'lazy';
    image.decoding ||= 'async';
    image.tabIndex = 0;
    image.setAttribute('role', 'button');
    image.setAttribute('aria-label', image.alt ? `${image.alt}${labelSeparator}${openLabel}` : openLabel);
    image.addEventListener('click', (event) => {
      // An image in an ask card preview opens the viewer, not the answer.
      event.preventDefault();
      event.stopPropagation();
      show(image);
    });
    image.addEventListener('keydown', (event) => {
      if (event.key !== 'Enter' && event.key !== ' ') return;
      event.preventDefault();
      show(image);
```

</details>

**依据 6 · 源码核查**：[src/render.js:359-374](https://github.com/QingYunA/answer-me-with-html/blob/dd02b7a5bdb11f8a4fdcb611b20f81f85fb15697/src/render.js#L359-L374)

条件运行脚本与 CSP 同源生成。

<details>
<summary>查看原文（16行）</summary>

```text
  const root = { lang: language.htmlLang, dir: language.dir, theme: meta.theme, mode: meta.mode, style: meta.style, scale };
  // The one inline script, as the browser reads it: the policy pins a hash of exactly this text.
  const interactiveTable = body.includes('<table data-am-table=');
  const hasImages = hasImageTag(body);
  const imageAttrs = hasImages ? ` data-am-image-open="${esc(ui.image.open)}" data-am-image-close="${esc(ui.image.close)}" data-am-image-sep="${esc(ui.colon)}"` : '';
  const script = `\n${RUNTIME_JS}${interactiveTable ? TABLE_JS : ''}${hasDelta(body) ? DELTA_JS : ''}${hasSteps(body) ? STEPS_JS : ''}${hasImages ? IMAGE_LIGHTBOX_JS : ''}${update ? UPDATE_JS : ''}${closeAfter ? CLOSE_AFTER_JS : ''}`;
  return `<!doctype html>
${rootTag(root)}
<head>
<meta charset="utf-8">
${cspMeta([script], { live: true })}
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="generator" content="Answer me with HTML ${VERSION}">
<title>${esc(meta.title || 'Answer me with HTML')}</title>
<style>
${pageCss(embedded, { diff: body.includes('class="am-codeblock am-codeblock--diff"'), delta: hasDelta(body), rtl: language.dir === 'rtl', math: hasMath(body), chart: hasChart(body), steps: hasSteps(body), image: hasImages, table: interactiveTable, update: Boolean(update), closeAfter, scale })}
```

</details>

**依据 7 · 源码核查**：[src/components/ask.js:130-160](https://github.com/QingYunA/answer-me-with-html/blob/dd02b7a5bdb11f8a4fdcb611b20f81f85fb15697/src/components/ask.js#L130-L160)

每项的预览、建议标记与卡片选择接线。

<details>
<summary>查看原文（31行）</summary>

```text
   * Render the ask fieldset. A preview is passed to the caller's nested block renderer,
   * so it can use any component, html or svg.
   */
  render(text, { args, uid, ui = {}, line = 0, render }) {
    const multi = /(^|\s)multi(\s|$)/.test(args);
    const cards = /(^|\s)cards(\s|$)/.test(args);
    const { question, options } = readAsk(text);
    if (options.length < 2 || options.length > 6) throw new ComponentError(`ask: write 2 to 6 options, not ${options.length}`, question.line);
    const suggested = options.filter((o) => o.suggested).length;
    if (!multi && suggested !== 1) {
      throw new ComponentError(`ask: mark exactly one option with * as your suggestion (found ${suggested}); add multi to let the reader pick several`, question.line);
    }
    const seen = new Set();
    for (const o of options) {
      if (seen.has(o.label)) throw new ComponentError(`ask: two options are both "${o.label}"`, o.line);
      seen.add(o.label);
    }
    const id = uid();
    const type = multi ? 'checkbox' : 'radio';
    const items = options.map((o) => {
      let preview = '';
      if (o.preview) {
        if (!render) throw new ComponentError('ask: a preview needs a page, not a video', o.preview.line);
        const at = line + o.preview.line;
        const block = { type: 'fence', lang: o.preview.lang, args: o.preview.args, text: o.preview.text, line: at };
        preview = `<div class="am-ask-preview">${render([block])}</div>`;
      }
      const body = `<span class="am-ask-body"><span class="am-ask-label">${mdInline(o.label)}</span>${o.suggested ? ` <span class="am-ask-tag">${esc(ui.reply?.suggested ?? 'suggested')}</span>` : ''}${o.note ? `<small class="am-ask-note">${mdInline(o.note)}</small>` : ''}</span>`;
      return `<div class="am-ask-card"><label class="am-ask-opt"><input type="${type}" name="${id}" value="${esc(o.label)}"${o.suggested ? ' data-suggested' : ''}>${body}</label>${preview}</div>`;
    });
    return `<fieldset class="am-ask${cards ? ' am-ask--cards' : ''}" data-ask="${id}"${multi ? ' data-multi' : ''}><legend class="am-ask-q">${mdInline(question.text)}</legend><div class="am-ask-opts">${items.join('')}</div></fieldset>`;
```

</details>

**依据 8 · 源码核查**：[src/runtime/reply.js:172-185](https://github.com/QingYunA/answer-me-with-html/blob/dd02b7a5bdb11f8a4fdcb611b20f81f85fb15697/src/runtime/reply.js#L172-L185)

选择、建议、触碰、评论和备注进入回执组合。

<details>
<summary>查看原文（14行）</summary>

```text
  const compose = () => {
    const decisions = asks.map((ask) => ({
      panel: panelOf(ask).id,
      question: textOf(ask.querySelector('legend')) ?? '',
      picked: picked(ask),
      suggested: inputsOf(ask).filter((i) => i.hasAttribute('data-suggested')).map((i) => i.value),
      touched: touched.has(ask),
    }));
    const comments = [...boxes].map(([id, box]) => ({ panel: id, title: panelOf(box).title, text: box.value }));
    const remarks = window.__amRemarkData?.() ?? [];
    const empty = !decisions.length && !comments.some((c) => c.text.trim()) && !remarks.length;
    const title = textOf(document.querySelector('.am-head h1')) ?? document.title;
    return empty ? '' : replyText({ title, decisions, comments, remarks, ui, rtl: document.documentElement.dir === 'rtl' });
  };
```

</details>

**依据 9 · 源码核查**：[src/runtime/reply.js:187-221](https://github.com/QingYunA/answer-me-with-html/blob/dd02b7a5bdb11f8a4fdcb611b20f81f85fb15697/src/runtime/reply.js#L187-L221)

剪贴板成功后才产生已复制信号，失败有手工退路。

<details>
<summary>查看原文（35行）</summary>

```text
  // The text goes through the clipboard API; a page the browser treats as insecure (file://) falls back to selecting a temporary
  // textarea, because the sheet's own textarea can sit inside a closed fold, where it cannot be selected.
  // That fallback reports whether it worked. When it does not, the text stays selected (so Cmd/Ctrl+C still copies it) and the
  // button says what to do instead of showing the "Copied ✓" label the reader cannot trust.
  const copyText = async (str, btn) => {
    stuck?.remove();
    stuck = null;
    try {
      await navigator.clipboard.writeText(str);
      // The close_after_reply script (close-after-reply.js) closes the tab once the reply is on the clipboard.
      document.dispatchEvent(new Event('am-reply-copied'));
    } catch {
      const tmp = Object.assign(document.createElement('textarea'), { value: str });
      tmp.style.cssText = 'position:fixed;top:-100px;opacity:0';
      // Inside the sheet while it is open: while a modal dialog is open the rest of the document cannot take focus, so a textarea
      // in the body can be selected but not focused, and the keyboard shortcut the reader is told to press would copy nothing.
      // The bottom bar copies while the sheet is closed, and a closed dialog is not rendered, so there the textarea goes in the body.
      (sheet.open ? sheet : document.body).append(tmp);
      tmp.select();
      let copied = false;
      try {
        copied = document.execCommand('copy');
      } catch {
        copied = false;
      }
      if (!copied) {
        stuck = tmp;
        btn.textContent = ui.copyFailed;
        setTimeout(() => { btn.textContent = ui.copy; }, 3000);
        return;
      }
      tmp.remove();
    }
    btn.textContent = ui.done;
    setTimeout(() => { btn.textContent = ui.copy; }, 1400);
```

</details>

**依据 10 · 源码核查**：[src/components/state.js:49-58](https://github.com/QingYunA/answer-me-with-html/blob/dd02b7a5bdb11f8a4fdcb611b20f81f85fb15697/src/components/state.js#L49-L58)

独立状态图入口进入解析。

<details>
<summary>查看原文（10行）</summary>

```text
  render(text, { args, uid, ui, video, link, dir: pageDir = 'ltr' }) {
    const model = parseState(text);
    const dir = (args.match(/\b(TB|LR|BT|RL)\b/i)?.[1] ?? 'TB').toUpperCase();
    const html = `<figure class="am-diagram am-state">${layout(model, DIRS.has(dir) ? dir : 'TB', uid(), ui, pageDir, video, link)}</figure>`;
    return withDelta(html, [...model.nodes.values(), ...model.edges].map((x) => x.state ?? null), { ui, video });
  },
};

export function parseState(text) {
  const nodes = new Map();
```

</details>

**依据 11 · 源码核查**：[src/components/api.js:88-110](https://github.com/QingYunA/answer-me-with-html/blob/dd02b7a5bdb11f8a4fdcb611b20f81f85fb15697/src/components/api.js#L88-L110)

端点组件交付自己的渲染结果。

<details>
<summary>查看原文（23行）</summary>

````text
- To show exact old and new types, names or requirements, write the old field/section/endpoint with - and its replacement with +. A lone ~ has no old value to reconstruct.
- One Before / Changes / After switch applies to every endpoint in the block. Before hides added items; After hides removed items; unchanged items stay in both views. Counts include inherited markers.
- This displays a contract; it does not send requests or import OpenAPI / protobuf files.`,
  example: '```api\nRPC users.UserService/GetUser\nrequest GetUserRequest\n  id string required\nresponse OK User\n  id string required\n  email string optional\nresponse NOT_FOUND\n```',
  // render emits semantic tables, escaping every author-supplied contract value and translating the surrounding labels.
  render(text, { ui, video } = {}) {
    const { endpoints } = parseApi(text);
    const words = ui?.api ?? FALLBACK.ui.api;
    // A field shows in Before unless it is added, and in After unless it is removed; Changes shows every field.
    const VISIBLE = { before: (state) => state !== 'added', after: (state) => state !== 'removed' };
    // hideIn lists the views (before, after) where an element is hidden although its own marker would leave it visible.
    const hideIn = (needed) => {
      const views = Object.keys(VISIBLE).filter((view) => !needed(VISIBLE[view]));
      return views.length ? ` data-api-hide="${views.join(' ')}"` : '';
    };
    // A column is drawn when any field needs it, and hidden in a view where no field visible in that view needs it.
    const column = (fields, key) => hideIn((visible) => fields.some((field) => visible(field.state) && field[key]));
    // lead: the views in which a later contract is the first one shown, so it drops the separator above it.
    const leadIn = (index) => {
      if (!index) return '';
      const views = Object.keys(VISIBLE).filter((view) => VISIBLE[view](endpoints[index].state) && !endpoints.slice(0, index).some((item) => VISIBLE[view](item.state)));
      return views.length ? ` data-api-lead="${views.join(' ')}"` : '';
    };
````

</details>

**依据 12 · 源码核查**：[src/components/class.js:74-95](https://github.com/QingYunA/answer-me-with-html/blob/dd02b7a5bdb11f8a4fdcb611b20f81f85fb15697/src/components/class.js#L74-L95)

类图模块将自己的输入解析用于绘制。

<details>
<summary>查看原文（22行）</summary>

```text
  render(text, { args = '', uid, ui, dir = 'ltr' }) {
    const { classes, relations } = parseClass(text);
    const id = uid();
    const g = new dagre.graphlib.Graph({ multigraph: true });
    g.setGraph({ rankdir: args.match(/\b(TB|LR|BT|RL)\b/i)?.[1].toUpperCase() ?? 'TB', nodesep: 44, ranksep: 64, marginx: 18, marginy: 18 });
    g.setDefaultEdgeLabel(() => ({}));
    const keys = new Map([...classes.keys()].map((name, i) => [name, `n${i}`]));
    for (const c of classes.values()) {
      const stereotype = c.kind === 'class' ? [] : [c.kind];
      const attributes = c.members.filter((m) => !METHOD.test(m));
      const methods = c.members.filter((m) => METHOD.test(m));
      const groups = [[...stereotype, c.name], attributes, methods].filter((rows) => rows.length);
      const widths = groups.flatMap((rows, i) => rows.map((row, n) => measure(row, i || (stereotype.length && !n) ? DRAWING.field : DRAWING.node, { bold: c.hi })));
      g.setNode(keys.get(c.name), { ...c, groups, width: Math.ceil(Math.max(100, ...widths.map((w) => w + 2 * PAD))), height: groups.reduce((n, rows) => n + rows.length * ROW + PAD, 0) });
    }
    relations.forEach((rel, i) => {
      g.setEdge(keys.get(rel.from), keys.get(rel.to), {
        ...rel, width: rel.label ? measure(rel.label, DRAWING.edge) + 12 : 0, height: rel.label ? 20 : 0, labelpos: 'c',
      }, `e${i}`);
    });
    dagre.layout(g, { customOrder: orderRanks });
    if (dir === 'rtl') mirrorLayout(g);
```

</details>

#### 缺口

- 没有执行目标浏览器、DSH 预览或无脚本环境中的分步、卡片与剪贴板测试。
  **影响**：无法确认选项互动、图像大图及复制状态能在各预览器保留。
  **进一步探讨**：分别核对同一合成文稿中的带链接图、选项卡、摘录和可手工复制的退路。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 本地素材和草稿进入 HTML 后，交付边界是什么？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

Node 和获准写目录是生成前提，DSH profile 及 filesystem provider 用于宿主技能入口，读者验收还需要可用浏览器。图片可能转换为 data URI，检查真实文件路径、允许扩展、文件大小和头部；这些是准入约束，不能替用户判断图像内容是否包含敏感或不应分享的材料。生成页面内的 CSP 限制任意脚本与外部引用，页面仍保存可编辑源草稿，离线运行不意味着发送页面可以只分享视觉内容。交付前应把 HTML 和内嵌原稿都当作输出审阅；预览器过滤或脚本策略也可能改变交互性。

讨论稿的数据位置取决于页面如何打开。直接文件页尝试用当前路径对应的浏览器存储保存选项与评论，浏览器禁用存储时只能留在当前页面。由 am serve 提供的页面还会把回复与备注补丁写到服务端自己的状态路由，按页面令牌、版本和大小处理；旧版本的稿不会自动贴到重渲染后不同版本的页面。客户端保存请求失败被吞下，因此导出或关闭前先确认本次内容能回读，或显式复制给自己。不要把可访问的页面链接、浏览器存储、主机保存记录和用户发给 Agent 的文本理解成同一处数据。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:24-31](https://github.com/QingYunA/answer-me-with-html/blob/dd02b7a5bdb11f8a4fdcb611b20f81f85fb15697/package.json#L24-L31)

声明 DSH 补丁和 Node 20 以上。

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    }
  },
  "engines": {
    "node": ">=20"
  },
```

**依据 2 · 源码核查**：[src/images.js:73-99](https://github.com/QingYunA/answer-me-with-html/blob/dd02b7a5bdb11f8a4fdcb611b20f81f85fb15697/src/images.js#L73-L99)

图片真实路径、大小及格式约束。

<details>
<summary>查看原文（27行）</summary>

```text
function readImage(ref, baseDir) {
  const path = localPath(ref, baseDir);
  const ext = extname(path).toLowerCase();
  const type = TYPES[ext];
  if (!type) throw new ImageError(`"${ref}" is not an image file; use ${Object.keys(TYPES).join(' ')}`, ref);
  let real;
  let stat;
  try {
    real = realpathSync(path);
    stat = statSync(real);
  } catch {
    return null;
  }
  if (inSecretDir(path) || inSecretDir(real)) {
    throw new ImageError(`"${ref}" is in a folder that holds keys or logins (${[...SECRET_DIR].join(' ')}); it is not embedded. Copy the image somewhere else first`, ref);
  }
  if (!stat.isFile()) throw new ImageError(`"${ref}" is not a file`, ref);
  const size = stat.size;
  if (size > MAX_IMAGE_BYTES) {
    throw new ImageError(`"${ref}" is ${(size / 1048576).toFixed(1)} MB; the limit is ${MAX_IMAGE_BYTES / 1048576} MB. Shrink or crop the image first`, ref);
  }
  const buf = readFileSync(real);
  if (!MAGIC[type](buf)) throw new ImageError(`"${ref}" is named ${ext} but its content is not ${type === 'image/svg+xml' ? 'SVG' : type.slice(6).toUpperCase()} data; it is not embedded`, ref);
  if (type === 'image/svg+xml' && SECRET_TEXT.test(buf.toString('utf8'))) {
    throw new ImageError(`"${ref}" looks like it holds a key or a token; it is not embedded`, ref);
  }
  return `data:${type};base64,${buf.toString('base64')}`;
```

</details>

**依据 3 · 源码核查**：[src/csp.js:21-35](https://github.com/QingYunA/answer-me-with-html/blob/dd02b7a5bdb11f8a4fdcb611b20f81f85fb15697/src/csp.js#L21-L35)

脚本哈希和外部资源限制。

<details>
<summary>查看原文（15行）</summary>

```text
// `scripts`: the exact text of each executable inline <script> in the page. connect-src 'self' is for the live-reload EventSource.
export function cspMeta(scripts, { live = false } = {}) {
  const hashes = [...scripts, ...(live ? [LIVE_SCRIPT_BODY] : [])].map(scriptHash);
  const policy = [
    "default-src 'none'",
    `script-src ${hashes.join(' ')}`,
    "style-src 'unsafe-inline'",
    'img-src data:',
    'font-src data:',
    'media-src data:',
    "connect-src 'self'",
    "form-action 'none'",
    "base-uri 'none'",
  ].join('; ');
  return `<meta http-equiv="Content-Security-Policy" content="${policy}">`;
```

</details>

**依据 4 · 源码核查**：[src/page.js:28-35](https://github.com/QingYunA/answer-me-with-html/blob/dd02b7a5bdb11f8a4fdcb611b20f81f85fb15697/src/page.js#L28-L35)

页面内携带可回读源稿。

```text
}

// Must be the page's last textarea, right after the optional audioTag.
export function sourceTag(source) {
  return `${SOURCE_OPEN} hidden readonly aria-hidden="true">${esc(source)}</textarea>`;
}

// Read the envelope back: { source, video, template, theme, mode, style, scale, lang, voice, voiced }. source is null when there is no source draft.
```

**依据 5 · 源码核查**：[src/runtime/reply.js:10-42](https://github.com/QingYunA/answer-me-with-html/blob/dd02b7a5bdb11f8a4fdcb611b20f81f85fb15697/src/runtime/reply.js#L10-L42)

服务页面可延迟写状态，提交失败不等同显示失败。

<details>
<summary>查看原文（33行）</summary>

```text
  const ui = JSON.parse(replyBtn.dataset.ui);
  const storeKey = `am-reply:${location.pathname}`;
  // A page served by `am serve` runs without localStorage and the phone may discard its tab, so it keeps the answers on the
  // server: data-am-save names the write route and data-am-state carries what the server already holds for this page version.
  const serve = (() => {
    const { amSave: save, amState: state } = document.body?.dataset ?? {};
    if (!save) return null;
    try {
      return { save, restored: state ? JSON.parse(state) : null };
    } catch {
      return { save, restored: null };
    }
  })();
  let saveTimer = null;
  let pendingPatch = null;
  const sendSave = (patch) => {
    fetch(serve.save, { method: 'PUT', headers: { 'content-type': 'application/json' }, body: JSON.stringify(patch), keepalive: true })
      .catch(() => {}); // a page that cannot reach the server keeps its state until it closes, as before
  };
  // Typing must not put one request per keystroke on the server; localStorage is written at once, the network follows.
  const saveSoon = (patch) => {
    clearTimeout(saveTimer);
    pendingPatch = patch;
    saveTimer = setTimeout(() => {
      pendingPatch = null;
      sendSave(patch);
    }, 400);
  };
  // A hidden or closing page sends the change it still holds, before the timer can run.
  const flushSave = () => {
    if (!pendingPatch) return;
    clearTimeout(saveTimer);
    sendSave(pendingPatch);
```

</details>

**依据 6 · 源码核查**：[src/runtime/reply.js:66-83](https://github.com/QingYunA/answer-me-with-html/blob/dd02b7a5bdb11f8a4fdcb611b20f81f85fb15697/src/runtime/reply.js#L66-L83)

文件页以浏览器存储保留答案与评论。

<details>
<summary>查看原文（18行）</summary>

```text
  const load = () => {
    if (serve?.restored?.reply) return serve.restored.reply;
    try {
      return JSON.parse(localStorage.getItem(storeKey)) || {};
    } catch {
      return {};
    }
  };
  const save = () => {
    const state = {
      asks: Object.fromEntries(asks.map((a) => [keyOf(a), { picked: picked(a), touched: touched.has(a) }])),
      comments: Object.fromEntries([...boxes].map(([id, box]) => [id, box.value]).filter(([, text]) => text.trim())),
    };
    try {
      localStorage.setItem(storeKey, JSON.stringify(state));
    } catch {
      // Storage may be off (private window, file:// policy); answers then last until the page closes.
    }
```

</details>

**依据 7 · 源码核查**：[src/serve.js:339-366](https://github.com/QingYunA/answer-me-with-html/blob/dd02b7a5bdb11f8a4fdcb611b20f81f85fb15697/src/serve.js#L339-L366)

重载版本限制与受控写入路由。

<details>
<summary>查看原文（28行）</summary>

```text
// The state to hand a page: only the parts it may restore, and only while the page file is the one the state was saved for.
function restorable(record, version) {
  if (!record || version === null || record.version !== version) return null;
  const state = Object.fromEntries(STATE_KEYS.filter((k) => record[k] !== undefined).map((k) => [k, record[k]]));
  return Object.keys(state).length ? state : null;
}

// PUT /r/<token>/<file>: the page's own capabilitiy saves its state. OPTIONS answers the preflight a JSON content type triggers.
async function saveState(req, res, home, secret, file, token, version) {
  const allow = 'PUT, OPTIONS';
  const cors = {
    'Access-Control-Allow-Origin': 'null',
    'Access-Control-Allow-Methods': allow,
    'Access-Control-Allow-Headers': 'content-type',
    'Access-Control-Max-Age': '600',
  };
  if (req.method === 'OPTIONS') {
    res.writeHead(204, { ...HEADERS, ...cors, Allow: allow });
    return res.end();
  }
  if (req.method !== 'PUT') {
    res.setHeader('Allow', allow);
    return reply(req, res, 405, 'text/plain; charset=utf-8', 'Method not allowed\n');
  }
  // Same request shape as openEvents: a sandboxed page's own fetch arrives with an opaque origin and an empty destination.
  const { origin, 'sec-fetch-dest': dest } = req.headers;
  if ((origin !== undefined && origin !== 'null') || (dest !== undefined && dest !== 'empty')) return notFound(req, res);
  if (!tokenMatches(secret, 'pages', file, token) || version === null) return notFound(req, res);
```

</details>

**依据 8 · 源码核查**：[src/serve.js:390-406](https://github.com/QingYunA/answer-me-with-html/blob/dd02b7a5bdb11f8a4fdcb611b20f81f85fb15697/src/serve.js#L390-L406)

版本匹配时合并回复和备注，限制大小并在实际保存后应答。

<details>
<summary>查看原文（17行）</summary>

```text
  const part = Object.fromEntries(STATE_KEYS.filter((k) => patch[k] !== undefined).map((k) => [k, patch[k]]));
  if (!Object.keys(part).length) return reply(req, res, 400, 'text/plain; charset=utf-8', 'Nothing to save\n');
  // A record from another version of the page is dropped rather than merged: its answers name panels that may be gone.
  const previous = readState(home, token);
  const base = previous && previous.version === version ? previous : {};
  // The cap covers the record that is stored, not each patch: reply and remark merge into one.
  const next = { ...base, ...part, version, file };
  if (Buffer.byteLength(`${JSON.stringify(next)}\n`) > MAX_STATE_BYTES) {
    return reply(req, res, 413, 'text/plain; charset=utf-8', 'State too large\n');
  }
  try {
    writeState(home, token, next);
  } catch {
    return reply(req, res, 500, 'text/plain; charset=utf-8', 'Cannot save the state\n');
  }
  res.writeHead(204, { ...HEADERS, ...cors });
  return res.end();
```

</details>

#### 缺口

- 未验证目标部署中的草稿保存权限、版本重载及状态回读。
  **影响**：无法确认讨论状态实际已落盘或适合共享页面链接。
  **进一步探讨**：用非敏感的两版草稿分别核对文件页和授权服务页的保存、重载及手动复制。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么情况下值得试用或退回纯文字？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

适合经常给团队讲清流程的开发者先用一段不含项目机密的交付样稿，检查流程方向、图文链接和能否在目标阅读端打开。首次需要核对 Node 与宿主技能、处理草稿；持续需要消耗模型输入和渲染资源，实际 token 与人工审阅省时未知；修改失败时保留旧页面并检查临时输出。如果页面无法打开、关键内容没有清楚保留或嵌入素材不适合共享，应改用文字并保留草稿。可进一步试验给每个关键流程节点并排展示证据位置与人工复核标记；用两份带一个错误边的合成讲解比较当前页面与改版的错误发现率，若定位耗时并未下降就不加入该标记。设想尚未验证。

新版可以从页面菜单复制图片、下载 PNG 或打开浏览器打印。复制与下载走同一光栅化流程，但剪贴板被拒绝时只报告失败，不代替用户下载；打印动作也没有确认实际写成 PDF。CLI 的导出另需 Node 22 提供 WebSocket 及可用的 Chromium 系浏览器，并检查输出与 HTML、切片名称碰撞。PDF 和 PNG 是独立阶段，前者可能成功而后者失败，应分别核对实际产物。语音属于明确的另一份视频交付。CLI 可选择配置的语音服务、本地兼容接口、命令行合成或预置音频映射，并在可写时保存朗读缓存。经过外部配置的语音端点会收到朗读文本，因此非敏感样稿也应先确认端点归属；合成失败可使用仅字幕，而解释页根本不需要启用语音。源 HTML 可作为导出失败时的保留交付，配合纯文字退路。

#### 证据与依据

**依据 1 · 源码核查**：[src/cli.js:356-375](https://github.com/QingYunA/answer-me-with-html/blob/dd02b7a5bdb11f8a4fdcb611b20f81f85fb15697/src/cli.js#L356-L375)

明确失败、中止与替换顺序。

<details>
<summary>查看原文（20行）</summary>

```text
  const { theme, mode, style } = config.values;
  await loadMath(src);
  let result;
  try {
    result = renderDoc(src, { theme: opts.theme, template: opts.template, style: opts.style, mode: opts.mode }, { theme, mode, style }, { themes: ctx.themes, baseDir, codeDir: ctx.io.cwd ?? process.cwd(), update: updateFor(config, ctx), closeAfter: config.values.close_after_reply, colophon: config.values.colophon, scale: config.values.scale });
  } catch (e) {
    return reportDraftError(e, src, from, ctx);
  }
  const file = outputPath('pages', nameSource(result.meta), opts, ctx, pages);
  if (!file) return 2;
  const written = emit(result, file, ctx, { fallback: opts.out ? undefined : 'pages', pages, modeFrom: replaced });
  if (!written) return 1;
  if (opts.out && !extname(file)) print('! -o names a file without an extension; use .html for an HTML page');
  // Delete the earlier attempt only now: a render that fails above keeps it.
  if (replaced && replaced !== resolve(written)) removeEarlier(replaced, ctx);
  keepDraft(result, src, from, ctx);
  // A page with STE, code, ref or math warnings is likely to be rendered again, so it opens only when --open asks for it.
  const held = !opts.open && hasRetryWarnings(result) && shouldOpen(opts, ctx.env, config.values);
  if (held) print(`  Not opened because of the warnings; to render again, add --replace ${written}`);
  return finish(written, held ? { ...opts, 'no-open': true } : opts, config, ctx);
```

</details>

**依据 2 · 源码核查**：[src/render.js:53-69](https://github.com/QingYunA/answer-me-with-html/blob/dd02b7a5bdb11f8a4fdcb611b20f81f85fb15697/src/render.js#L53-L69)

解析质量检查不覆盖事实判断。

<details>
<summary>查看原文（17行）</summary>

```text
  const { doc: parsed, errors } = parseDocLoose(source, { defaults, choices });
  const meta = applyOverrides(parsed.meta, overrides, { ...CHOICES, ...choices });
  if (meta.template === 'video') throw new ParseError('template: video is a video draft; render it with am video', 0);
  const problem = themes.problem(meta.theme, 'page');
  if (problem) throw new ParseError(problem, 0);
  // theme: auto becomes a real theme here, so the page, the summary and later patches name the theme that was used.
  const doc = { ...parsed, meta: meta.theme === AUTO ? { ...meta, theme: pickTheme({ scope: 'page', template: meta.template, visuals: hasVisuals(parsed) }) } : meta };

  const language = resolveLanguage({ declared: doc.meta.lang, previous: previousLanguage, text: source });
  const warnings = doc.meta.style === 'off' ? [] : lintDoc(doc, language);
  if (doc.meta.style === 'strict' && warnings.length) {
    raiseAll(errors); // the draft errors come first: they have to be fixed anyway
    throw new LintError(warnings);
  }

  // path:line spans in prose are checked against the folder code blocks read from, when the caller names one (am render, am patch).
  const refWarnings = codeDir ? checkRefs([...doc.intro, ...doc.panels.flatMap((p) => p.blocks)], { baseDir: codeDir }) : [];
```

</details>

**依据 3 · 源码核查**：[src/steps.js:39-59](https://github.com/QingYunA/answer-me-with-html/blob/dd02b7a5bdb11f8a4fdcb611b20f81f85fb15697/src/steps.js#L39-L59)

已有步骤可作为对照单元。

<details>
<summary>查看原文（21行）</summary>

```text
// Explain mode (no code block): "Place order: The customer pays." → { item, head, note, line }. There are no line numbers, so the item is
// everything before the first colon, and it may end in a number ("Step 2").
function parseExplained(text, line) {
  noImage(text, line);
  const colon = text.indexOf(':');
  if (colon < 0) throw new ComponentError(`steps: write each step as ${EXPLAIN_FORM}, for example "Start: Begin here."`, line);
  const item = text.slice(0, colon).trim();
  if (!item) throw new ComponentError(`steps: write the item before its explanation; ${EXPLAIN_FORM}`, line);
  return { item, head: item, note: text.slice(colon + 1).trim(), line };
}

// mode: 'code' (a step names lines of the code block) or 'explain' (a step is an item and its explanation).
export function parseSteps(text, mode = 'code') {
  const parse = mode === 'explain' ? parseExplained : parseStep;
  const steps = contentLines(text).map((l) => parse(l.text, l.line));
  if (!steps.length) throw new ComponentError(`steps: write at least one step, as ${mode === 'explain' ? EXPLAIN_FORM : FORM}`, 1);
  return steps;
}

// An item is matched by its text. Backticks and runs of spaces do not count, so `parse()` in a tree label is found by parse().
export const normalize = (text) => String(text).replace(/`/g, '').replace(/\s+/g, ' ').trim();
```

</details>

**依据 4 · 源码核查**：[src/runtime/export-menu.js:261-284](https://github.com/QingYunA/answer-me-with-html/blob/dd02b7a5bdb11f8a4fdcb611b20f81f85fb15697/src/runtime/export-menu.js#L261-L284)

图片复制、下载和错误通知各自处理。

<details>
<summary>查看原文（24行）</summary>

```text
  // Start rasterizing, then hand the pending blob to ClipboardItem and write within the same click task so the browser keeps the
  // user's activation. Awaiting the raster first would spend it, and the write would be rejected. The write can be refused at once
  // while the page is still being drawn; wait for both to settle, so a retry cannot start a second rasterization beside the first.
  const copy = async () => {
    const blobPromise = rasterize();
    const written = (async () => {
      await navigator.clipboard.write([new ClipboardItem({ 'image/png': blobPromise })]);
    })();
    const [write] = await Promise.allSettled([written, blobPromise]);
    if (write.status === 'rejected') throw write.reason;
  };
  const save = async () => { download(await rasterize()); };

  async function run(work, done) {
    busy = true;
    sync();
    say(text.working, false);
    try {
      await work();
      say(done, true);
    } catch (e) {
      console.error('[am] export failed', e);
      say(text.failed, true);
    } finally {
```

</details>

**依据 5 · 源码核查**：[src/runtime/export-menu.js:357-364](https://github.com/QingYunA/answer-me-with-html/blob/dd02b7a5bdb11f8a4fdcb611b20f81f85fb15697/src/runtime/export-menu.js#L357-L364)

PDF 菜单启动打印而非确认生成文件。

```text
  menu.addEventListener('click', (e) => {
    const el = e.target.closest('[data-export]');
    if (!el || el.getAttribute('aria-disabled') === 'true') return;
    close();
    if (el === pdfItem) window.print();
    else if (el === copyItem) run(copy, text.copied);
    else run(save, text.saved);
  });
```

**依据 6 · 源码核查**：[src/export.js:59-80](https://github.com/QingYunA/answer-me-with-html/blob/dd02b7a5bdb11f8a4fdcb611b20f81f85fb15697/src/export.js#L59-L80)

CLI 的运行依赖和输出碰撞检查。

<details>
<summary>查看原文（22行）</summary>

```text
export async function exportPage(file, { pdf, png, env = process.env, onFile = () => {}, onWarn = () => {} } = {}) {
  if (typeof WebSocket === 'undefined') throw new ExportError('Export needs Node.js 22 or later (built-in WebSocket)');
  // The page holds the source draft in #am-source, so writing the PDF over it would lose the draft.
  if (pdf && existsSync(pdf) && sameFile(pdf, file)) {
    throw new ExportError(`The PDF ${pdf} is the input page: choose another file name`);
  }
  // A PDF named like a PNG slice in the --png folder would be overwritten by that slice, or removed afterwards as a
  // stale slice. Compare the directories by path and by identity: a symlink to the folder is the same folder.
  if (pdf && png && sameDirectory(dirname(pdf), png) && isSliceOf(basename(pdf), sliceName(file))) {
    throw new ExportError(`The PDF ${pdf} has the name of a PNG slice in ${png}: choose another file name`);
  }
  // A dangling symlink has no target to compare, so check the name it points at: writing would create that slice file.
  if (pdf && png && lstatSync(pdf, { throwIfNoEntry: false })?.isSymbolicLink()) {
    const target = resolve(dirname(pdf), readlinkSync(pdf));
    if (sameDirectory(dirname(target), png) && isSliceOf(basename(target), sliceName(file))) {
      throw new ExportError(`The PDF ${pdf} has the name of a PNG slice in ${png}: choose another file name`);
    }
  }
  // Check existing links before writing PDF bytes through them into a PNG slice.
  if (pdf && png && existsSync(pdf)) checkPdfCollision(file, pdf, png);
  const chrome = findChrome(env);
  if (!chrome) throw new ExportError('No Chrome / Chromium / Edge found. Set the browser path with the AM_CHROME environment variable');
```

</details>

**依据 7 · 源码核查**：[src/export.js:92-118](https://github.com/QingYunA/answer-me-with-html/blob/dd02b7a5bdb11f8a4fdcb611b20f81f85fb15697/src/export.js#L92-L118)

PDF 和切片依次产出并在退出关闭页面。

<details>
<summary>查看原文（27行）</summary>

```text
  const page = await openPage(pathToFileURL(file).href, {
    env,
    chromePath: chrome,
    width: VIEWPORT,
    height: 900,
    deviceScaleFactor: DEVICE_SCALE,
    media: 'screen',
  });
  const written = [];
  try {
    if (pdf) {
      const writtenPdf = await writePdf(page, pdf);
      // Once the PDF exists, identity catches links and case aliases on macOS / Windows, including parents that
      // were missing during preflight. Check before any PNG can overwrite the PDF or cleanup can unlink its target.
      if (png) checkPdfCollision(file, pdf, png);
      written.push(writtenPdf);
      onFile(writtenPdf);
    }
    if (png) {
      const writtenPngs = await writePngSlices(page, file, png, onWarn, inputStat);
      written.push(...writtenPngs);
      writtenPngs.forEach(onFile);
    }
  } finally {
    await page.close();
  }
  return written;
```

</details>

**依据 8 · 源码核查**：[src/video/tts.js:32-49](https://github.com/QingYunA/answer-me-with-html/blob/dd02b7a5bdb11f8a4fdcb611b20f81f85fb15697/src/video/tts.js#L32-L49)

语音供应商选择区分显式、本机与自动。

<details>
<summary>查看原文（18行）</summary>

```text
// Pick the voice-over actually used. Returns { name, synth(text) → Int16Array } or null (captions only).
export function pickProvider(choice, env, { platform = process.platform, which = hasCommand, timeoutMs = LOCAL_TIMEOUT_MS } = {}) {
  const eleven = () => elevenLabs(env);
  const system = () => systemVoice(platform, which);
  if (choice === 'off') return null;
  if (choice === 'elevenlabs') {
    if (!env.ELEVENLABS_API_KEY) throw new TtsError('voice=elevenlabs needs the ELEVENLABS_API_KEY environment variable');
    return eleven();
  }
  if (choice === 'local') return localSpeech(env);
  if (choice === 'cmd') return commandVoice(env, { which, timeoutMs });
  if (choice === 'system') {
    const p = system();
    if (!p) throw new TtsError('No system TTS found: macOS has say built in; on Linux install espeak-ng');
    return p;
  }
  if (env.ELEVENLABS_API_KEY) return eleven();
  return system();
```

</details>

**依据 9 · 源码核查**：[src/video/tts.js:106-116](https://github.com/QingYunA/answer-me-with-html/blob/dd02b7a5bdb11f8a4fdcb611b20f81f85fb15697/src/video/tts.js#L106-L116)

语音接口会接收朗读文本。

<details>
<summary>查看原文（11行）</summary>

```text
  const headers = { 'content-type': 'application/json', ...(env.AM_TTS_API_KEY ? { authorization: `Bearer ${env.AM_TTS_API_KEY}` } : {}) };
  const request = async (text) => {
    const signal = AbortSignal.timeout(LOCAL_TIMEOUT_MS);
    const why = (e) => (signal.aborted ? `not finished within ${LOCAL_TIMEOUT_MS / 1000} seconds` : e.message);
    let res;
    try {
      res = await fetch(url, {
        method: 'POST',
        headers,
        body: JSON.stringify({ ...body, input: text }),
        signal,
```

</details>

**依据 10 · 源码核查**：[src/cli.js:695-703](https://github.com/QingYunA/answer-me-with-html/blob/dd02b7a5bdb11f8a4fdcb611b20f81f85fb15697/src/cli.js#L695-L703)

合成失败能走纯字幕退路。

```text
  let file = opts.out ? outputPath('videos', '', opts, ctx) : null;
  if (opts.out && !file) return 2;
  let result;
  try {
    result = await buildVideo(src, voice, opts, config, ctx);
  } catch (e) {
    if (!(e instanceof TtsError)) return reportDraftError(e, src, from, ctx);
    fail(`✗ Voice-over failed: ${e.message}. ${opts['audio-map'] === undefined ? 'Add --voice off' : 'Remove --audio-map and add --voice off'} for captions only`);
    return 1;
```

**依据 11 · 源码核查**：[src/cli.js:736-761](https://github.com/QingYunA/answer-me-with-html/blob/dd02b7a5bdb11f8a4fdcb611b20f81f85fb15697/src/cli.js#L736-L761)

预设音频、可选服务和语音缓存。

<details>
<summary>查看原文（26行）</summary>

```text
async function buildVideo(src, voice, opts, config, { fail, env, io, themes }) {
  const provider = opts['audio-map'] !== undefined
    ? audioMapProvider(resolve(io.cwd ?? process.cwd(), opts['audio-map']))
    : io.ttsProvider !== undefined ? io.ttsProvider : pickProvider(voice, env);
  const result = await renderVideo(src, {
    provider,
    cacheDir: provider ? narrationCache(amHome(env)) : undefined,
    defaults: { style: config.values.style, theme: config.values.theme, mode: config.values.mode },
    overrides: { style: opts.style, theme: opts.theme, mode: opts.mode },
    previousLanguage: opts.previousLanguage,
    onProgress: (msg) => fail(`  ${msg}`),
    themes,
  });
  return { ...result, voiceName: voiceSummary(provider, result.captionsOnly) };
}

// The narration cache lives in the data directory. A data directory the session may not write to gives no cache: the video is
// still made, and a render after it synthesizes every line again.
function narrationCache(home) {
  try {
    ensureHome(home);
  } catch (e) {
    if (!isDenied(e)) throw e;
    return undefined;
  }
  return join(home, 'cache', 'tts');
```

</details>

#### 缺口

- 未执行同版本导出、配音或真实阅读流程，不掌握处理时长和模型账单。
  **影响**：浏览预览、打印通知或复制提示均不足以确认最终 PDF、PNG、音频和实际交付成本。
  **进一步探讨**：用非敏感本地文稿单独核对输出文件、字幕退路、读者复核和总耗时。

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
