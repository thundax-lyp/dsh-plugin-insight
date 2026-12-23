# Answer Me With HTML

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[2025df5](https://github.com/QingYunA/answer-me-with-html/tree/2025df59acca9ebf3eccb3cd3ccb73b9fac6157a)

<!-- BEGIN META -->
[![GitHub ★ 7,073](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=7%2C073&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/QingYunA/answer-me-with-html)
<!-- END META -->

> **功能**：将 Markdown 讲解稿生成可交互的单页 HTML。

> **亮点**：行号与讲解步骤绑定，并给静态阅读保留步骤表。[Q01](#research-q01)

> **主要限制**：导出页可能带原稿和图片，页面副本无法证明回复已经送达。[Q02](#research-q02)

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
  - [Q01 · 步骤怎样对应代码？](#detail-section-11)
  - [Q02 · 收到页面等于收到回复吗？](#detail-section-12)
  - [Q03 · 怎样验证复核效果？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要把逐行解释交给同事复核的作者。[Q01](#research-q01)

文字配截图需要手动对行。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 讲解 | 按行定位 | 范围重叠时后者优先 |
| 回复 | 复制反馈 | 需转交 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| Node 20+ | 必需 | 生成 | 版本不符未验证 |
| 浏览器 | 交互需要 | 查看 | 静态看清单 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 起草 | 作者标行 | 检查范围 |
| 生成 | 查看页面 | 核对原稿 |
| 反馈 | 读者转发 | 确认收件 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 本地安装 | 整理稿件 | 时长未知 |
| 持续使用 | 图片存储 | 校行 | 体积随图变化 |
| 失败恢复 | 副本存储 | 清理并重发 | 已发难撤 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 关联 | 行号标记 | 理解度 |
| 回执 | 支持复制 | 收件情况 |

> **思考**：导出页可能带原稿和图片，页面副本无法证明回复已经送达。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：行号与讲解步骤绑定，并给静态阅读保留步骤表。[Q01](#research-q01)

反向匹配让后列步骤优先。

<a id="detail-section-5"></a>

### 1.4 主要限制

导出页可能带原稿和图片，页面副本无法证明回复已经送达。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

用两段行号有重叠的示例对照交互版与打印版。分享前检查内嵌原稿和图片，复制回复后另请对方确认收到。停止试用时按保存位置清理可控副本。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持上述流程，实际效果和投入尚待验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、package.json、skills/answer-me-with-html/SKILL.md、src/steps.js、src/cli.js、index.js、src/render.js、src/page.js、src/images.js、src/runtime/reply.js、src/serve.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅对当前版本作静态分析。
- 下一步：按正确定位的代码段记录总用时。

**分析版本**

- **仓库**：[QingYunA/answer-me-with-html](https://github.com/QingYunA/answer-me-with-html)
- **版本号**：0.6.5（[固定提交 2025df5](https://github.com/QingYunA/answer-me-with-html/tree/2025df59acca9ebf3eccb3cd3ccb73b9fac6157a)）
- **版本日期**：2026-12-18（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

步骤旁加核对标记或能帮助读者找出错行。[Q03](#research-q03)

按正确定位的代码段记录总用时。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 92 | 5386 | — | — | 82118 |
| .mjs | source | 15 | 18086 | 17196 | 666 | — |
| .js | source | 144 | 21176 | 17584 | 2354 | — |
| .md | example | 10 | 613 | — | — | 3794 |
| .js | test | 115 | 28842 | 25161 | 1271 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-23），可前往 [GitHub Issues](https://github.com/QingYunA/answer-me-with-html/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：代码讲解页能否连同反馈一起交接？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 步骤怎样对应代码？

**研究主题**：场景与需求、贡献与相对优势、功能与机制、依赖、兼容与流程

#### 完整回答

讲解函数时，作者可让模型写短稿，由本地 CLI 形成单页。宿主从安装包解析专用技能目录，Node 下限为 20。行号标记按步骤范围反向匹配，重叠处归到最后一个匹配步骤。无脚本阅读另有编号清单。相比把截图和说明分开发，读者有对应位置可查，但需先消除歧义。包的 index.js 为空导出。配置关闭默认根并从已安装的包解析 skills 目录，实际加载依赖文件系统技能提供方和可调用 process.getBuiltinModule 的 Node 环境。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:13-19](https://github.com/QingYunA/answer-me-with-html/blob/2025df59acca9ebf3eccb3cd3ccb73b9fac6157a/cordis.patch.yml#L13-L19)

专用源。

```text
- insert:
    - id: answer-me-with-html-skill
      name: '@deepseek-ai/dsh-skill-filesystem'
      config:
        providerName: answer-me-with-html
        includeDefaultRoots: false
        bundledSkillDir: !!js process.getBuiltinModule('node:path').join(process.getBuiltinModule('node:path').dirname(process.getBuiltinModule('node:module').createRequire(baseUrl).resolve('answer-me-with-html/package.json')), 'skills')
```

**依据 2 · 源码核查**：[package.json:8-11](https://github.com/QingYunA/answer-me-with-html/blob/2025df59acca9ebf3eccb3cd3ccb73b9fac6157a/package.json#L8-L11)

命令入口。

```text
  "bin": {
    "am": "bin/am.js",
    "answer-me-with-html": "bin/am.js"
  },
```

**依据 3 · 源码核查**：[package.json:27-29](https://github.com/QingYunA/answer-me-with-html/blob/2025df59acca9ebf3eccb3cd3ccb73b9fac6157a/package.json#L27-L29)

运行要求。

```text
  "engines": {
    "node": ">=20"
  },
```

**依据 4 · 源码核查**：[skills/answer-me-with-html/SKILL.md:5-9](https://github.com/QingYunA/answer-me-with-html/blob/2025df59acca9ebf3eccb3cd3ccb73b9fac6157a/skills/answer-me-with-html/SKILL.md#L5-L9)

起草分工。

```text
  Turns an answer into a one-page visual HTML explainer: the model writes a short Markdown draft and
  the bundled CLI builds one page. Use it proactively and liberally in replies to the user, without being asked, whenever a
  page would help the reader more than plain text, even if plain text would also work: any explanation
  of how something works or how parts relate (flow, request path, architecture, code or folder
  structure, state machine, lifecycle, history); any comparison, trade-off or decision with pros and
```

**依据 5 · 源码核查**：[src/steps.js:105-121](https://github.com/QingYunA/answer-me-with-html/blob/2025df59acca9ebf3eccb3cd3ccb73b9fac6157a/src/steps.js#L105-L121)

反向关联与清单。

<details>
<summary>查看原文（17行）</summary>

```text
export function markCodeLines(html, steps) {
  return html.replace(/<span class="am-ln([^"]*)" data-n="(\d+)">/g, (whole, cls, n) => {
    const line = Number(n);
    const i = steps.findLastIndex((s) => line >= s.from && line <= s.to);
    return i < 0 ? whole : `<span class="am-ln${cls}" data-n="${n}" data-link="${i}"${line === steps[i].from ? ` data-sn="${i + 1}"` : ''}>`;
  });
}

const linesText = (s, t) => (s.from === s.to ? fill(t.line, { n: s.from }) : fill(t.lines, { from: s.from, to: s.to }));

// The numbered list of the steps: item, its lines, the note. Print, an image and a page with no JavaScript show it under the pair; the live page hides it.
export function stepsList(steps, ui) {
  const t = labels(ui);
  const items = steps.map((s, i) => `<li data-link="${i}"><span class="am-steps-item">${mdInline(s.item)}</span> <span class="am-steps-lines">${esc(linesText(s, t))}</span>${s.note ? ` <span class="am-steps-text">${mdInline(s.note)}</span>` : ''}</li>`);
  return `<ol class="am-steps-list" aria-label="${esc(t.list)}">${items.join('')}</ol>`;
}

```

</details>

**依据 6 · 源码核查**：[src/cli.js:842-857](https://github.com/QingYunA/answer-me-with-html/blob/2025df59acca9ebf3eccb3cd3ccb73b9fac6157a/src/cli.js#L842-L857)

页面写入。

<details>
<summary>查看原文（16行）</summary>

```text
  mkdirSync(dirname(file), { recursive: true });
  if (!inside(pages, path)) return writeFileSync(file, html);
  // pages_dir may be a shared folder another user can write to. The temp file has a random name and is created exclusively ('wx'
  // refuses an existing path, a planted symlink too), and only a temp file this call created is removed.
  const tmp = join(dirname(file), `.${basename(file)}.${process.pid}.${randomBytes(6).toString('hex')}.tmp`);
  // A page being replaced keeps its mode: the temp file starts private (0600) and takes the old page's mode before the rename,
  // instead of the default 0644 that would open a private page to other users. The old page is the one --replace names, or the
  // file already at this path.
  const mode = (modeFrom && modeOf(modeFrom)) ?? statSync(file, { throwIfNoEntry: false })?.mode;
  // Open first, so the temp file counts as ours before any byte is written: a write that fails half way (ENOSPC) still removes it.
  let fd = null;
  let created = false;
  try {
    fd = openSync(tmp, 'wx', mode === undefined ? 0o666 : 0o600);
    created = true;
    writeFileSync(fd, html);
```

</details>

**依据 7 · 源码核查**：[index.js:1-4](https://github.com/QingYunA/answer-me-with-html/blob/2025df59acca9ebf3eccb3cd3ccb73b9fac6157a/index.js#L1-L4)

根入口仅供安装器存在性检查

```text
// Package entry for installers that require one: dsh-plugin-hub 1.6.6 and older block a git install
// whose package.json entry (index.js by default) is missing. DSH itself loads this package only through
// dsh.bundle.patch (cordis.patch.yml), and the CLI is bin/am.js. Importing this module does nothing.
export {};
```

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 收到页面等于收到回复吗？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

页面可带回原稿，本地图也可能作为数据写入，分享前需读回全文确认范围。回复状态可在浏览器保存，服务模式另有服务端记录。复制成功只把回复送到剪贴板，还需人工转交。撤下页面不能确保已发出的副本或另存状态被一并清理。服务端先写入临时文件再改名，写入失败仍会尝试移除临时文件。

#### 证据与依据

**依据 1 · 源码核查**：[src/render.js:409-412](https://github.com/QingYunA/answer-me-with-html/blob/2025df59acca9ebf3eccb3cd3ccb73b9fac6157a/src/render.js#L409-L412)

附加原稿。

```text
</div>
${notice.popover}${exporter.menu}${pageBody}
${lightboxShell(ui, body.includes('class="am-diagram'))}${sourceTag(source)}
<script>${script}</script>
```

**依据 2 · 源码核查**：[src/page.js:39-48](https://github.com/QingYunA/answer-me-with-html/blob/2025df59acca9ebf3eccb3cd3ccb73b9fac6157a/src/page.js#L39-L48)

提取正文。

<details>
<summary>查看原文（10行）</summary>

```text
export function readPage(html) {
  const s = String(html);
  const root = s.match(/<html\b[^>]*>/)?.[0] ?? '';
  const attr = (name) => root.match(new RegExp(`\\s${name}="([^"]+)"`))?.[1];
  const video = /\sdata-video\b/.test(root);
  const open = s.lastIndexOf(SOURCE_OPEN);
  const m = open === -1 ? null : s.slice(open).match(SOURCE_RE);
  const before = open === -1 ? '' : s.slice(0, open).trimEnd();
  return {
    source: m ? unescapeHtml(m[1]) : null,
```

</details>

**依据 3 · 源码核查**：[src/images.js:96-99](https://github.com/QingYunA/answer-me-with-html/blob/2025df59acca9ebf3eccb3cd3ccb73b9fac6157a/src/images.js#L96-L99)

图片编码。

```text
  if (type === 'image/svg+xml' && SECRET_TEXT.test(buf.toString('utf8'))) {
    throw new ImageError(`"${ref}" looks like it holds a key or a token; it is not embedded`, ref);
  }
  return `data:${type};base64,${buf.toString('base64')}`;
```

**依据 4 · 源码核查**：[src/runtime/reply.js:67-82](https://github.com/QingYunA/answer-me-with-html/blob/2025df59acca9ebf3eccb3cd3ccb73b9fac6157a/src/runtime/reply.js#L67-L82)

本地保存。

<details>
<summary>查看原文（16行）</summary>

```text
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
```

</details>

**依据 5 · 源码核查**：[src/serve.js:327-336](https://github.com/QingYunA/answer-me-with-html/blob/2025df59acca9ebf3eccb3cd3ccb73b9fac6157a/src/serve.js#L327-L336)

服务端记录。

<details>
<summary>查看原文（10行）</summary>

```text
  const dir = join(home, STATE_DIR);
  mkdirSync(dir, { recursive: true, mode: 0o700 });
  const path = stateFile(home, token);
  const tmp = `${path}.${process.pid}.${randomBytes(8).toString('hex')}.tmp`;
  try {
    writeFileSync(tmp, `${JSON.stringify(record)}\n`, { mode: 0o600, flag: 'wx' });
    renameSync(tmp, path);
  } finally {
    rmSync(tmp, { force: true });
  }
```

</details>

**依据 6 · 源码核查**：[src/runtime/reply.js:187-201](https://github.com/QingYunA/answer-me-with-html/blob/2025df59acca9ebf3eccb3cd3ccb73b9fac6157a/src/runtime/reply.js#L187-L201)

复制与降级。

<details>
<summary>查看原文（15行）</summary>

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
```

</details>

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样验证复核效果？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

先用公开函数制作两处范围相交的讲解，分别打开交互版和打印版，核对最后命中的行号及回执内容。用普通文字对照，在步骤旁加复核标记，比较读者发现错行的比例与作者修订时间。若收益抵不过维护负担，保留文字说明，撤下页面并按保存位置清理记录。

#### 证据与依据

**依据 1 · 源码核查**：[src/steps.js:105-121](https://github.com/QingYunA/answer-me-with-html/blob/2025df59acca9ebf3eccb3cd3ccb73b9fac6157a/src/steps.js#L105-L121)

重叠优先级和静态阅读。

<details>
<summary>查看原文（17行）</summary>

```text
export function markCodeLines(html, steps) {
  return html.replace(/<span class="am-ln([^"]*)" data-n="(\d+)">/g, (whole, cls, n) => {
    const line = Number(n);
    const i = steps.findLastIndex((s) => line >= s.from && line <= s.to);
    return i < 0 ? whole : `<span class="am-ln${cls}" data-n="${n}" data-link="${i}"${line === steps[i].from ? ` data-sn="${i + 1}"` : ''}>`;
  });
}

const linesText = (s, t) => (s.from === s.to ? fill(t.line, { n: s.from }) : fill(t.lines, { from: s.from, to: s.to }));

// The numbered list of the steps: item, its lines, the note. Print, an image and a page with no JavaScript show it under the pair; the live page hides it.
export function stepsList(steps, ui) {
  const t = labels(ui);
  const items = steps.map((s, i) => `<li data-link="${i}"><span class="am-steps-item">${mdInline(s.item)}</span> <span class="am-steps-lines">${esc(linesText(s, t))}</span>${s.note ? ` <span class="am-steps-text">${mdInline(s.note)}</span>` : ''}</li>`);
  return `<ol class="am-steps-list" aria-label="${esc(t.list)}">${items.join('')}</ol>`;
}

```

</details>

**依据 2 · 源码核查**：[src/runtime/reply.js:187-201](https://github.com/QingYunA/answer-me-with-html/blob/2025df59acca9ebf3eccb3cd3ccb73b9fac6157a/src/runtime/reply.js#L187-L201)

回执出口。

<details>
<summary>查看原文（15行）</summary>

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
```

</details>

#### 缺口

- 缺少真实读者测试。
  **影响**：无法确认讲解节时。
  **进一步探讨**：按正确定位的代码段记录总用时。

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
