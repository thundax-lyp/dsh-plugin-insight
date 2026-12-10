# Oxrail DSH

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[3e09262](https://github.com/regrevia/Oxrail/tree/3e0926250373db5dffcd05a4e50dc9bb9474041d/integrations/dsh/oxrail-dsh)

<!-- BEGIN META -->
[![GitHub ★ 87](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=87&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/regrevia/Oxrail) [![npm 30d 529](https://img.shields.io/static/v1?label=npm+30d&message=529&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/oxrail-dsh) [![最新发布 2026-12-09](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-09&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/oxrail-dsh)
<!-- END META -->

> **功能**：通过 DSH MCP 子包接入 Chrome，按文本预算向代理提供页面资料与可见控件。

> **亮点**：把公开页面的结构、候选段落和阅读预算放入同一会话，保留普通浏览操作的页面引用。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：现有浏览器的标签归属检查没有提供账号隔离，连接降级和取消还会改变用户的实际复核成本。[Q03](#research-q03) [Q04](#research-q04)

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
  - [Q01 · DSH 如何实际启动浏览器工具？](#detail-section-11)
  - [Q02 · 公开网页资料能怎样进入代理？](#detail-section-12)
  - [Q03 · 已打开浏览器里的哪些边界由插件维护？](#detail-section-13)
  - [Q04 · 连接失败、空闲和取消后能否恢复到可信状态？](#detail-section-14)
  - [Q05 · 何时可评估节时，何时保持人工流程？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要反复核对公开技术文档的 DSH 使用者可在会话中请求页面摘录及上下文。

人工打开公开网页、站内查找，再把所需段落和页面地址复制进 DSH。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 页面地图和摘录 | 定位公开页面所需段落 | 受长度与抽取质量限制 |
| 可见控件引用 | 标记当前快照中的控件 | 动态页面变化可能让引用失效 |
| 标签管理 | 维护创建和关闭周期 | 现有 Chrome 账号状态仍适用 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH、MCP 客户端与 Node | 必需 | 挂载入口与通信 | 无法挂载 |
| Chrome 和可用附接扩展 | 附接路径必需 | 连接现有 Chrome | 可能转为独立 Chrome 或报错 |
| 随包运行时或开发构建产物 | 至少一种 | 服务进程入口 | 补丁报错 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 对照 | 用户人工核查公开页面 | 保留来源并记录时间 |
| 试验 | 代理读取相同公开页面 | 核对事实覆盖与错误 |
| 回收 | 用户确认关闭状态 | 检查测试标签及额外进程 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 浏览器及独立测试配置 | 扩展授权及兼容确认 | 实际时长未知 |
| 持续 | 浏览器进程、模型输入 | 抽查资料及引用 | 净节时和费用未知 |
| 退出 | 可能有额外浏览器进程 | 核查实际标签和状态 | 关停表现尚未验证 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 公开资料阅读 | 提供有预算的文本和候选段落 | 准确率及遗漏率 |
| 减少转录 | 资料通过 MCP 直接回给代理 | 实际节时 |
| 控制范围 | 扩展维护标签归属集合 | 采用风险及各浏览器的表现 |

> **思考**：现有浏览器的标签归属检查没有提供账号隔离，连接降级和取消还会改变用户的实际复核成本。[Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把公开页面的结构、候选段落和阅读预算放入同一会话，保留普通浏览操作的页面引用。[Q01](#research-q01) [Q02](#research-q02)

补丁优先随包入口。路由可回退至自有 Chrome。取消只处理应答标记，需结合浏览器实际状态。[Q01](#research-q01) [Q04](#research-q04)

<a id="detail-section-5"></a>

### 1.4 主要限制

现有浏览器的标签归属检查没有提供账号隔离，连接降级和取消还会改变用户的实际复核成本。[Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-6"></a>

### 1.5 使用建议

先用人工核查基线建立事实和耗时标准，得到隔离环境授权后比较公开页面，失败时保留人工流程。[Q05](#research-q05)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定子包证实实际 MCP 挂载、页面读取与标签归属检查。没有验证发行件、浏览器行为和节时。

- 已检查：作者 README、包清单、源码路径 integrations/dsh/oxrail-dsh/package.json、integrations/dsh/oxrail-dsh/cordis.patch.yml、integrations/dsh/oxrail-dsh/runtime/mcp.mjs、integrations/dsh/oxrail-dsh/README.md、integrations/dsh/oxrail-dsh/chrome-extension/manifest.json、integrations/dsh/oxrail-dsh/chrome-extension/background.js 及固定范围 inventory；组件：integrations/dsh/oxrail-dsh。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 DSH 子包，重点检查随包 MCP 入口、扩展标签归属、阅读与生命周期。仅静态核查。
- 下一步：核对固定发行件、隔离测试环境里的连接与退出，再对照公开页面的事实覆盖和总耗时。

**分析版本**

- **仓库**：[regrevia/Oxrail](https://github.com/regrevia/Oxrail)
- **版本号**：0.2.2（[固定提交 3e09262](https://github.com/regrevia/Oxrail/tree/3e0926250373db5dffcd05a4e50dc9bb9474041d)）
- **版本日期**：2026-12-09（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

公开文档中的章节地图和定向摘录可能减少窗口切换，但必须以事实覆盖和回查时间检验。[Q05](#research-q05)

核对固定发行件、隔离测试环境里的连接与退出，再对照公开页面的事实覆盖和总耗时。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 6 | 360 | — | — | 3749 |
| .js | source | 3 | 1282 | 1001 | 217 | — |
| .mjs | source | 1 | 8276 | 7907 | 374 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/regrevia/Oxrail/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=1&color=737b86&logo=github)](https://github.com/regrevia/Oxrail/issues?q=is%3Aissue+created%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/regrevia/Oxrail/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：确认 DSH 如何使用浏览器工具、公开资料的收益与共享浏览器的采用边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · DSH 如何实际启动浏览器工具？

**研究主题**：功能与机制、依赖、兼容与流程、工程质量与复用

#### 完整回答

组件的包清单声明 DSH 补丁和 MCP 客户端依赖。补丁把宿主 MCP 客户端挂在 profile，再由当前 Node 进程的可执行文件启动独立子进程。入口解析优先用安装包随附的 runtime，才查找 checkout 构建产物；两处都缺失时直接报错。固定分发入口实际支持工具枚举、调用及标准输入输出通信。本文沿随包入口追踪，两个产物在 checkout 的摘要不同。作者 README 把先构建 checkout 写成必要，本轮源码显示那是开发布局的回退条件。没有下载 npm 发行件确认其内容。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/dsh/oxrail-dsh/package.json:38-44](https://github.com/regrevia/Oxrail/blob/3e0926250373db5dffcd05a4e50dc9bb9474041d/integrations/dsh/oxrail-dsh/package.json#L38-L44)

声明运行时与宿主依赖。

```text
  "engines": {
    "node": ">=20",
    "dsh": ">=0.2.0"
  },
  "peerDependencies": {
    "@deepseek-ai/dsh-mcp-client": ">=0.2.0"
  },
```

**依据 2 · 源码核查**：[integrations/dsh/oxrail-dsh/cordis.patch.yml:24-40](https://github.com/regrevia/Oxrail/blob/3e0926250373db5dffcd05a4e50dc9bb9474041d/integrations/dsh/oxrail-dsh/cordis.patch.yml#L24-L40)

宿主挂载、入口解析、超时配置。

<details>
<summary>查看原文（17行）</summary>

```text
- insert:
    - id: oxrail-mcp
      name: "@deepseek-ai/dsh-mcp-client"
      config:
        serverName: oxrail
        transport: stdio
        command: !!js process.execPath
        args: !!js "[(() => { const fs = process.getBuiltinModule('node:fs'); const path = process.getBuiltinModule('node:path'); const packaged = path.join('runtime', 'mcp.mjs'); const artifact = path.join('dist', 'browser-control', 'mcp.mjs'); const probe = (dir, name) => { for (let at = dir, step = 0; step < 8; step += 1) { if (fs.existsSync(path.join(at, name))) return at; const up = path.dirname(at); if (up === at) return null; at = up; } return null; }; const candidates = []; try { candidates.push(fs.realpathSync(new URL('node_modules/oxrail-dsh/', ctx.baseUrl))); } catch (error) { void error; } if (process.env.OXRAIL_ROOT) candidates.push(process.env.OXRAIL_ROOT); candidates.push(process.cwd()); for (const dir of candidates) { const found = probe(dir, packaged); if (found) return path.join(found, packaged); } for (const dir of candidates) { const found = probe(dir, artifact); if (found) return path.join(found, artifact); } throw new Error('oxrail-dsh: no runtime/mcp.mjs in the installed package and no Oxrail checkout with ' + artifact + ' above ' + process.cwd() + '; reinstall the package, or build the checkout with pnpm build or set OXRAIL_ROOT'); })()]"
        # Five minutes is the route default; a person reading one long page can
        # leave a longer gap, and the next tool call would then answer "no
        # browser is running" instead of the page. Fifteen minutes is the
        # ceiling the route accepts, so a working session is not reaped between
        # two calls.
        env:
          OXRAIL_BROWSER_IDLE_MS: "900000"
        toolCallTimeoutMs: 120000
        failOnStartupError: true
```

</details>

**依据 3 · 源码核查**：[integrations/dsh/oxrail-dsh/runtime/mcp.mjs:7945-7967](https://github.com/regrevia/Oxrail/blob/3e0926250373db5dffcd05a4e50dc9bb9474041d/integrations/dsh/oxrail-dsh/runtime/mcp.mjs#L7945-L7967)

工具枚举和调用进入真实调度。

<details>
<summary>查看原文（23行）</summary>

```text
    switch (method) {
      case "server/discover":
        sendDiscover(id, params);
        return;
      case "initialize":
        sendInitialize(id, params);
        return;
      case "tools/list":
        write({
          jsonrpc: "2.0",
          id,
          result: {
            resultType: RESULT_TYPE,
            ttlMs: TOOLS_TTL_MS,
            cacheScope: TOOLS_CACHE_SCOPE,
            tools: TOOL_DEFINITIONS
          }
        });
        return;
      case "tools/call":
        startToolCall(id, params);
        return;
      case "ping":
```

</details>

**依据 4 · 源码核查**：[integrations/dsh/oxrail-dsh/runtime/mcp.mjs:8218-8226](https://github.com/regrevia/Oxrail/blob/3e0926250373db5dffcd05a4e50dc9bb9474041d/integrations/dsh/oxrail-dsh/runtime/mcp.mjs#L8218-L8226)

启动标准输入输出服务。

```text
  const route = new CdpBrowserRoute2();
  const server = serveMcp({
    stdin: process.stdin,
    stdout: process.stdout,
    stderr: process.stderr,
    route,
    version: VERSION,
    instructions: INSTRUCTIONS
  });
```

#### 缺口

- 发行件与仓库内 runtime 对应关系未实测。
  **影响**：宿主可否直接挂载仍待验证。
  **进一步探讨**：以同版发行件确认包含入口并在测试宿主验挂载。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 公开网页资料能怎样进入代理？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

核查公开产品文档或技术公告的人，通常要在浏览器查找术语、选段、复制并告诉代理这段文字来自哪一页。这里模型可以收到文章、标题地图、按词筛选或本页新增文本，先用紧凑快照定位再决定是否展开。普通快照还会把可见控件映射为本次页面的数字引用，可在公开站点用来导航；动态页面状态可以改变可引用对象。文本预算在运行时按字符串长度执行，控制送回的文本长度，无法保证截到正确段落，也不等价于模型账单。README 的 DOM 压缩数字仅为作者举例。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/dsh/oxrail-dsh/runtime/mcp.mjs:6576-6618](https://github.com/regrevia/Oxrail/blob/3e0926250373db5dffcd05a4e50dc9bb9474041d/integrations/dsh/oxrail-dsh/runtime/mcp.mjs#L6576-L6618)

工具声明文本、链接、文章、地图和查询模式。

<details>
<summary>查看原文（43行）</summary>

```text
    name: "browser_view",
    title: "Read the page",
    description: 'Read the current page as text. This is the cheap way to see the words and the controls: each control sits on its own line as [12] button "Sign in", and 12 is the ref that browser_click and browser_type take. A run of near-identical controls is folded onto one line as [0]-[39] button "Item 0" .. "Item 39" (40 controls, one line), and every number in that range still works. Use browser_shot only when layout or appearance matters. mode narrows the read to links or form controls; maxChars stops it early.',
    properties: {
      mode: {
        kind: "enum",
        values: ["text", "links", "forms"],
        description: "What to read: page text (default), links only, or form controls only."
      },
      maxChars: {
        kind: "integer",
        description: "Stop reading after this many characters.",
        extras: { minimum: 1 }
      }
    },
    async run(route, args) {
      const mode = stringValue(args, "mode");
      const maxChars = integerValue(args, "maxChars");
      const options = {
        ...mode === void 0 ? {} : { mode },
        ...maxChars === void 0 ? {} : { maxChars }
      };
      return textResult(formatSnapshot(await route.read(options)));
    }
  },
  {
    name: "browser_read",
    title: "Read only what you need",
    description: 'Read the page without taking the whole DOM. mode:"article" gives the reading column as Markdown; mode:"map" gives the headings and the numbered controls with no body text, to decide what to read next; mode:"query" plus a query gives only the passages that answer it, ranked locally, so a long page costs a few hundred words; mode:"changed" gives only what appeared since the last read. Prefer this over browser_view on any page longer than a few screens.',
    properties: {
      mode: {
        kind: "enum",
        values: ["article", "map", "query", "changed"],
        description: "article: the text. map: the shape. query: the passages that answer a query. changed: only what is new."
      },
      query: {
        kind: "string",
        description: "What you are looking for, for mode query."
      },
      maxChars: {
        kind: "integer",
        description: "Stop after this many characters. Default 2000.",
        extras: { minimum: 200 }
```

</details>

**依据 2 · 源码核查**：[integrations/dsh/oxrail-dsh/runtime/mcp.mjs:3646-3675](https://github.com/regrevia/Oxrail/blob/3e0926250373db5dffcd05a4e50dc9bb9474041d/integrations/dsh/oxrail-dsh/runtime/mcp.mjs#L3646-L3675)

生成输出前执行预算裁剪。

<details>
<summary>查看原文（30行）</summary>

```text
  /* A map is the shape of the page, not its words: the headings in order and
     the controls already numbered, so a caller can decide what to read next
     without having read anything yet. */
  if (MODE === "map") {
    const outline = [];
    const heads = [];
    const roots = [document];
    rootsOf(document, roots, 0);
    for (const root of roots) for (const el of root.querySelectorAll("h1,h2,h3,h4,h5,h6,[role=\\"heading\\"]")) heads.push(el);
    for (const el of heads) {
      if (!visible(el)) continue;
      const depth = Number(el.tagName.slice(1)) || 2;
      const said = nameOf(el);
      if (said === "") continue;
      outline.push("#".repeat(Math.min(6, Math.max(1, depth))) + " " + said);
      if (outline.length >= 80) { capped("headings"); break; }
    }
    text = outline.length > 0 ? outline.join("\\n") : "(no headings)";
  }

  /* Every branch above builds its own text after the body budget was applied, so
     a page made of nothing but links, form values or headings would otherwise
     raise its own ceiling: the body was cut, then discarded, and the replacement
     was never measured. One guard covers every mode, and the next one too. */
  if (text.length > MAX_CHARS) { text = text.slice(0, MAX_CHARS); capped("chars"); }

  return {
    url: location.href,
    title: (document.title || "").slice(0, 200),
    text,
```

</details>

**依据 3 · 源码核查**：[integrations/dsh/oxrail-dsh/runtime/mcp.mjs:4638-4656](https://github.com/regrevia/Oxrail/blob/3e0926250373db5dffcd05a4e50dc9bb9474041d/integrations/dsh/oxrail-dsh/runtime/mcp.mjs#L4638-L4656)

普通 click 将引用解析为当前页面对象。

<details>
<summary>查看原文（19行）</summary>

```text
      /** Refuse a write that does not come from a read.
       *
       * The two failures this names are different, and both are honest: nothing
       * has been read yet, or the last read of this page did not contain that
       * number. Neither is answered by trying harder — the answer is to read
       * again, which is also the only way to get a number that will work. */
      addressable(ref) {
        if (this.handed === null)
          throw new StaleRefError(
            `control ${ref} cannot be addressed: nothing has been read, so no read produced that number \u2014 call browser_view first`
          );
        if (!this.handed.refs.has(ref))
          throw new StaleRefError(
            `control ${ref} cannot be addressed: the last read of ${this.handed.url} did not contain it \u2014 call browser_view again and use a number it returns`
          );
      }
      async click(target) {
        return this.serial(async () => {
          if (target.ref !== void 0) this.addressable(target.ref);
```

</details>

**依据 4 · 作者声明**：[integrations/dsh/oxrail-dsh/README.md:57-65](https://github.com/regrevia/Oxrail/blob/3e0926250373db5dffcd05a4e50dc9bb9474041d/integrations/dsh/oxrail-dsh/README.md#L57-L65)

作者用数字举例描述输出折叠。

```text
## The budget is the point

A page with 65 000 DOM nodes returns 112 characters rather than 65 022. The read
filters what the question touches, folds a run of near-identical controls onto one
line, and stops at a ceiling. Nothing in the read clicks, types, or navigates.

Controls print one per line as `[12] button "Sign in"`, and a run becomes
`[0]-[39] button "Item 0" .. "Item 39" (40 controls, one line)` — every number in that
range still works.
```

#### 缺口

- 公开页面的抽取及链接准确率没有测量。
  **影响**：短输出可能漏掉脚注或边界条件。
  **进一步探讨**：与人工摘录对照同一批公开页面和关键字段。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 已打开浏览器里的哪些边界由插件维护？

**研究主题**：缺陷与关键质疑、工程质量与复用、依赖、兼容与流程

#### 完整回答

扩展需要浏览器授予调试、标签及脚本等权限。已接入现有 Chrome 时，它创建标签、尝试分组、记入自身集合，再与浏览器调试接口连接。对标签的调试和关闭检查由扩展依据自己的标签集合执行；分组失败可被忽略，视觉分组不是权限边界。该标签位于现有浏览器的用户环境中，网站登录态等受浏览器和网站既有规则影响，标签归属约束不提供账号隔离。日常已登录配置的影响面较大，公开文档场景也应另建无登录环境。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/dsh/oxrail-dsh/chrome-extension/manifest.json:6-18](https://github.com/regrevia/Oxrail/blob/3e0926250373db5dffcd05a4e50dc9bb9474041d/integrations/dsh/oxrail-dsh/chrome-extension/manifest.json#L6-L18)

扩展声明的浏览器权限范围。

<details>
<summary>查看原文（13行）</summary>

```text
  "description": "Relays the Oxrail route's CDP calls into this browser, only in tabs the extension opens itself.",
  "minimum_chrome_version": "116",
  "permissions": [
    "debugger",
    "tabs",
    "tabGroups",
    "storage",
    "scripting",
    "alarms"
  ],
  "host_permissions": ["http://127.0.0.1/*"],
  "background": {
    "service_worker": "background.js"
```

</details>

**依据 2 · 源码核查**：[integrations/dsh/oxrail-dsh/chrome-extension/background.js:445-454](https://github.com/regrevia/Oxrail/blob/3e0926250373db5dffcd05a4e50dc9bb9474041d/integrations/dsh/oxrail-dsh/chrome-extension/background.js#L445-L454)

对标签建立调试连接前检查归属。

<details>
<summary>查看原文（10行）</summary>

```text
  const tabs = await ownedTabs();
  if (!tabs.has(tabId)) {
    throw new RelayError(
      `Oxrail only drives tabs it opened itself; tab ${tabId} is not one of them.`,
      "not-owned",
    );
  }
  await ensureAttached(tabId);
  try {
    return await chrome.debugger.sendCommand({ tabId }, method, params);
```

</details>

**依据 3 · 源码核查**：[integrations/dsh/oxrail-dsh/chrome-extension/background.js:588-607](https://github.com/regrevia/Oxrail/blob/3e0926250373db5dffcd05a4e50dc9bb9474041d/integrations/dsh/oxrail-dsh/chrome-extension/background.js#L588-L607)

主动创建标签、尝试分组并登记归属。

<details>
<summary>查看原文（20行）</summary>

```text
async function createOwnedTab(params) {
  const url = typeof params.url === "string" ? params.url : "about:blank";
  const active = params.background !== true;
  const tab = await chrome.tabs.create({ url, active });
  if (tab.id === undefined) {
    throw new RelayError(
      "Chrome did not return a tab id for the new tab.",
      "other",
    );
  }
  const tabId = tab.id;
  /* Grouping is decoration, not part of acquiring control. Let it finish in
     parallel with the ownership write and debugger attach instead of putting
     its storage and tabGroups round trips in front of the first page command. */
  void groupTab(tabId);
  const tabs = await ownedTabs();
  tabs.add(tabId);
  await persistOwned();
  await ensureAttached(tabId);
  return { targetId: targetIdFor(tabId) };
```

</details>

**依据 4 · 源码核查**：[integrations/dsh/oxrail-dsh/chrome-extension/background.js:610-625](https://github.com/regrevia/Oxrail/blob/3e0926250373db5dffcd05a4e50dc9bb9474041d/integrations/dsh/oxrail-dsh/chrome-extension/background.js#L610-L625)

关闭路径检查归属后才操作标签。

<details>
<summary>查看原文（16行）</summary>

```text
async function closeOwnedTab(params) {
  const tabId = tabIdFromTarget(params.targetId);
  const tabs = await ownedTabs();
  if (tabId === null || !tabs.has(tabId)) {
    throw new RelayError(
      "Oxrail only closes tabs it opened itself; that target is not one of them.",
      "not-owned",
    );
  }
  await detachTab(tabId);
  // Guarded by the owned-set check two lines up: this removal can only ever run
  // for a tab this extension created, never for a tab the person opened.
  await chrome.tabs.remove(tabId);
  tabs.delete(tabId);
  await persistOwned();
  return { success: true };
```

</details>

#### 缺口

- 浏览器版本及企业扩展策略下的实际隔离行为未知。
  **影响**：测试账号和工作浏览器的风险判断不同。
  **进一步探讨**：在空白测试环境核对浏览器可见的权限与资源状态。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 连接失败、空闲和取消后能否恢复到可信状态？

**研究主题**：工程质量与复用、缺陷与关键质疑、效果与总成本

#### 完整回答

路由利用健康的现有页面，连接不再有效才重新建立。当前入口在期望附接但连接失败时继续尝试启动自有 Chrome，并在成功后记录降级；若自有启动也失败，报错包含两条路径。作者关于扩展未连即停止的表述与此路径不同。路由计时器在空闲后调用关闭，服务退出也清理路由；取消通知只给进行中请求标记，分派完成后抑制应答。超时或无应答时应先核对页面和进程状态，不能据此推断先前动作终止。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/dsh/oxrail-dsh/runtime/mcp.mjs:3836-3849](https://github.com/regrevia/Oxrail/blob/3e0926250373db5dffcd05a4e50dc9bb9474041d/integrations/dsh/oxrail-dsh/runtime/mcp.mjs#L3836-L3849)

刷新空闲关闭计时器。

<details>
<summary>查看原文（14行）</summary>

```text
      touch() {
        this.lastUse = Date.now();
        this.armRest();
      }
      armRest() {
        if (this.restTimer !== null) clearTimeout(this.restTimer);
        this.restTimer = null;
        if (this.browser === null) return;
        const wait = Math.max(1e3, this.lastUse + this.idleWindow - Date.now());
        this.restTimer = setTimeout(() => {
          this.restTimer = null;
          void this.close().catch(() => void 0);
        }, wait);
        this.restTimer.unref();
```

</details>

**依据 2 · 源码核查**：[integrations/dsh/oxrail-dsh/runtime/mcp.mjs:3948-3996](https://github.com/regrevia/Oxrail/blob/3e0926250373db5dffcd05a4e50dc9bb9474041d/integrations/dsh/oxrail-dsh/runtime/mcp.mjs#L3948-L3996)

路由复用以及附接失败后尝试自有 Chrome。

<details>
<summary>查看原文（49行）</summary>

```text
      async open(options = {}) {
        return this.serial(async () => {
          if (this.browser !== null && this.cdp !== null && this.page !== null) {
            if (this.browser.alive()) {
              if (options.url !== void 0 && options.url !== "")
                await this.navigate(options.url);
              return this.state();
            }
            await this.forget();
          }
          const wanted = options.transport ?? this.wanted;
          let why = null;
          if (wanted === "attach") {
            const attached = await AttachedBrowser.connect(
              attachOptions(this.env)
            ).catch((error) => {
              why = String(error instanceof Error ? error.message : error).replace(/\s+/g, " ").trim();
              return null;
            });
            if (attached !== null) {
              await this.adopt(attached);
              if (options.url !== void 0 && options.url !== "")
                await this.navigate(options.url);
              return this.state();
            }
          }
          const profile = options.profile ?? this.profile;
          const headless = options.headless ?? this.headless;
          const dir = profileDir(profile, this.env);
          mkdirSync2(dir, { recursive: true });
          reapOrphans();
          let chrome;
          try {
            chrome = await ChromeProcess.launch({
              headless,
              profile,
              ...process.env.OXRAIL_CHROME !== void 0 ? { binaryPath: process.env.OXRAIL_CHROME } : {},
              windowSize: this.size
            });
          } catch (error) {
            if (why === null) throw error;
            const said = error instanceof Error ? error.message : String(error);
            throw new Error(`attach was unavailable: ${why}. ${said}`);
          }
          this.attachNote = why;
          this.browser = chrome;
          this.live = "owned";
          this.runningHeadless = headless;
          this.runningProfile = profile;
```

</details>

**依据 3 · 源码核查**：[integrations/dsh/oxrail-dsh/runtime/mcp.mjs:7974-7981](https://github.com/regrevia/Oxrail/blob/3e0926250373db5dffcd05a4e50dc9bb9474041d/integrations/dsh/oxrail-dsh/runtime/mcp.mjs#L7974-L7981)

取消通知记录请求标记。

```text
  function handleNotification(method, params) {
    if (method === "notifications/cancelled") {
      const requestId = readCancelledId(params);
      if (requestId !== void 0) {
        const key = idKey(requestId);
        if (key !== null && inFlight.has(key)) cancelled.add(key);
      }
    }
```

**依据 4 · 源码核查**：[integrations/dsh/oxrail-dsh/runtime/mcp.mjs:8028-8041](https://github.com/regrevia/Oxrail/blob/3e0926250373db5dffcd05a4e50dc9bb9474041d/integrations/dsh/oxrail-dsh/runtime/mcp.mjs#L8028-L8041)

分派完成后根据取消标记抑制应答。

<details>
<summary>查看原文（14行）</summary>

```text
    if (key !== null) inFlight.add(key);
    const args = readToolArguments(params);
    void (async () => {
      let result;
      try {
        result = await dispatch(route, name, args);
      } catch (error) {
        result = failure2(error);
      }
      const wasCancelled = key !== null && cancelled.delete(key);
      if (key !== null) inFlight.delete(key);
      if (wasCancelled) return;
      write({ jsonrpc: "2.0", id, result: toCallResult(result) });
    })();
```

</details>

**依据 5 · 源码核查**：[integrations/dsh/oxrail-dsh/runtime/mcp.mjs:8228-8259](https://github.com/regrevia/Oxrail/blob/3e0926250373db5dffcd05a4e50dc9bb9474041d/integrations/dsh/oxrail-dsh/runtime/mcp.mjs#L8228-L8259)

退出时执行关停。

<details>
<summary>查看原文（32行）</summary>

```text
  const stop = () => {
    shutdown ??= (async () => {
      stopWatching?.();
      try {
        await bridge?.close();
      } catch (error) {
        const detail = error instanceof Error ? error.message : String(error);
        process.stderr.write(
          `browser-control: closing the extension bridge failed: ${detail}
`
        );
      }
      try {
        await route.close();
      } catch (error) {
        const detail = error instanceof Error ? error.message : String(error);
        process.stderr.write(
          `browser-control: closing the browser route failed: ${detail}
`
        );
      }
      server.close();
    })();
    return shutdown;
  };
  const onSignal = () => {
    void stop();
  };
  process.once("SIGTERM", onSignal);
  process.once("SIGINT", onSignal);
  await server.closed;
  await stop();
```

</details>

**依据 6 · 作者声明**：[integrations/dsh/oxrail-dsh/README.md:16-22](https://github.com/regrevia/Oxrail/blob/3e0926250373db5dffcd05a4e50dc9bb9474041d/integrations/dsh/oxrail-dsh/README.md#L16-L22)

作者对浏览器附接和失联的行为宣称。

```text
Nothing until a tool is called. On the first call it opens one tab in a visible tab
group named `Oxrail`, and every later call reuses it. It never touches a tab it did
not open: navigating, reading, clicking, typing and closing are all confined to its
own tabs, and a request for anything else is refused rather than redirected.

The tab is opened through the Oxrail extension. If the extension is not connected, the
tool says so and names the fix instead of opening a second, empty browser.
```

#### 缺口

- 宿主结束进程、页面失联或普通请求取消后的实时状态未测。
  **影响**：仍需核对标签残留及新浏览器进程。
  **进一步探讨**：只读请求验证重连、关闭和资源回收。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 何时可评估节时，何时保持人工流程？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

目标用户是反复核对公开文档的 DSH 使用者。先观察同一批公开页面的人工查阅时间和信息保真度；如可授权隔离环境，再以无登录浏览器比较由插件返回的事实覆盖、错误、回看次数和处理时间。浏览器和分发兼容、扩展确认、回退检查都是额外投入，字符预算下降未测得净收益。若结果频繁遗漏关键行、浏览器走到意外路径或退出状态不清楚，保持人工打开公开页面并摘录。无需登录或提交表单即可验证公开资料场景。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/dsh/oxrail-dsh/runtime/mcp.mjs:6601-6618](https://github.com/regrevia/Oxrail/blob/3e0926250373db5dffcd05a4e50dc9bb9474041d/integrations/dsh/oxrail-dsh/runtime/mcp.mjs#L6601-L6618)

可用公开页面检验按查询收窄的阅读输出。

<details>
<summary>查看原文（18行）</summary>

```text
  {
    name: "browser_read",
    title: "Read only what you need",
    description: 'Read the page without taking the whole DOM. mode:"article" gives the reading column as Markdown; mode:"map" gives the headings and the numbered controls with no body text, to decide what to read next; mode:"query" plus a query gives only the passages that answer it, ranked locally, so a long page costs a few hundred words; mode:"changed" gives only what appeared since the last read. Prefer this over browser_view on any page longer than a few screens.',
    properties: {
      mode: {
        kind: "enum",
        values: ["article", "map", "query", "changed"],
        description: "article: the text. map: the shape. query: the passages that answer a query. changed: only what is new."
      },
      query: {
        kind: "string",
        description: "What you are looking for, for mode query."
      },
      maxChars: {
        kind: "integer",
        description: "Stop after this many characters. Default 2000.",
        extras: { minimum: 200 }
```

</details>

**依据 2 · 源码核查**：[integrations/dsh/oxrail-dsh/cordis.patch.yml:32-40](https://github.com/regrevia/Oxrail/blob/3e0926250373db5dffcd05a4e50dc9bb9474041d/integrations/dsh/oxrail-dsh/cordis.patch.yml#L32-L40)

宿主显式配置工具及空闲时间窗。

```text
        # Five minutes is the route default; a person reading one long page can
        # leave a longer gap, and the next tool call would then answer "no
        # browser is running" instead of the page. Fifteen minutes is the
        # ceiling the route accepts, so a working session is not reaped between
        # two calls.
        env:
          OXRAIL_BROWSER_IDLE_MS: "900000"
        toolCallTimeoutMs: 120000
        failOnStartupError: true
```

**依据 3 · 作者声明**：[integrations/dsh/oxrail-dsh/README.md:67-77](https://github.com/regrevia/Oxrail/blob/3e0926250373db5dffcd05a4e50dc9bb9474041d/integrations/dsh/oxrail-dsh/README.md#L67-L77)

作者说明扩展设置、重启及安装权限条件。

<details>
<summary>查看原文（11行）</summary>

```text
## Requirements

- The Oxrail checkout, built: `pnpm build`. The server entry point is
  `dist/browser-control/mcp.mjs` inside it.
- Google Chrome.
- Nothing else. On start the server hands the extension to Chrome on its own: it
  packs it, writes `External Extensions/mjghldhbchillpfmfaghaiagmlgpijok.json` into the
  Chrome profile and serves the archive from its loopback bridge, so Chrome installs it
  without a click. Chrome has to restart once to read that file. When the profile is not
  writable by the server — the usual case for a daily Chrome on macOS — it prints the one
  command that writes it, and only then is **Load unpacked** from
```

</details>

#### 缺口

- 实际节时、准确率、扩展设置时间及停用后的资源状态未知。
  **影响**：收益可能被补查和设置抵消。
  **进一步探讨**：在独立测试环境对公开资料做人工基线对照。

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
