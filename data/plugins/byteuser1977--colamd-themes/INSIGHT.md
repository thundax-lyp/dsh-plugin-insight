# ColaMD Themes

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[d5bc195](https://github.com/byteuser1977/ColaMD-themes/tree/d5bc19535872617fa16beef61708a96035e7d32e)

<!-- BEGIN META -->
[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/byteuser1977/ColaMD-themes) [![npm 30d 4,777](https://img.shields.io/static/v1?label=npm+30d&message=4%2C777&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@bytechain.cn/colamd-themes) [![最新发布 2026-12-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@bytechain.cn/colamd-themes)
<!-- END META -->

> **功能**：为 DSH 文档增加本地主题预览和全屏呈现，并装配主题制作 Skill。

> **亮点**：经常在 DSH 核对文档和演示版式的人，可在同一文档上应用主题和查看全屏。 客户端注册文档预览相关槽位，宿主选本地主题并将 Markdown 生成文档或幻灯片片段。全屏内容走宿主准备的短期记录。 见 [Q01](#research-q01) 与 [Q02](#research-q02)。

> **主要限制**：全屏记录包含渲染后的文档，持久偏好与内存预览记录应分开核对。主机环境变化时，Skill 和客户端槽位也有分别的兼容性风险。 见 [Q03](#research-q03)。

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
  - [Q01 · 谁会反复需要在 DSH 核对同一文档的几种版式？](#detail-section-11)
  - [Q02 · 同一 Markdown 在宿主与客户端间如何形成主题预览？](#detail-section-12)
  - [Q03 · 全屏的短期状态和退出範围是什么？](#detail-section-13)
  - [Q04 · 展示一致的渲染版本能否避免分享或展示旧内容？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：经常在 DSH 核对文档和演示版式的人，可在同一文档上应用主题和查看全屏。 见 [Q01](#research-q01)。

用 DSH 原生预览或将 Markdown 粘贴到独立排版器。项目包还声明 CLI 与 MCP；本轮专注 DSH Web 和并行的宿主 Skill 接入。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 界面 | 主题选择和文档预览 | 需兼容客户端槽位 |
| Host 路由 | 宿主渲染文档和预览 | 隔离样稿验证短期全屏记录 |
| Skill | 提供主题相关 Skill | 注册失败仍可观察 Host 路由 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 当前 DSH Web | 是 | 侧栏与文档预览 | 回到原预览 |
| 可读的本地主题目录 | 是 | 生成主题片段 | 无主题时报错 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 隔离 | 准备公开样稿 | 不要复用真实资料 |
| 验证 | 内嵌切全屏再修改样稿 | 核对相同主题和版本 |
| 退出 | 停止插件并使用原预览 | 确认旧预览失效和持久主题状态 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 初次 | 宿主和主题资源 | 配合样稿比较 | 无耗时测量 |
| 持续 | 渲染、维护主题 | 核对演示效果 | 资源占用未测 |
| 退出 | 原文仍走原入口 | 检查会话中旧链接与偏好 | 未测恢复时长 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 主题一致性 | 可核对同一 catalog 与 theme ID | 真实大文件格式一致性 |
| 便捷预览 | 宿主可生成片段和全屏 | 与分开排版的收益大小 |

> **思考**：全屏记录包含渲染后的文档，持久偏好与内存预览记录应分开核对。主机环境变化时，Skill 和客户端槽位也有分别的兼容性风险。 见 [Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：经常在 DSH 核对文档和演示版式的人，可在同一文档上应用主题和查看全屏。 客户端注册文档预览相关槽位，宿主选本地主题并将 Markdown 生成文档或幻灯片片段。全屏内容走宿主准备的短期记录。 见 [Q01](#research-q01) 与 [Q02](#research-q02)。

客户端注册文档预览相关槽位，宿主选本地主题并将 Markdown 生成文档或幻灯片片段。全屏内容走宿主准备的短期记录。 见 [Q02](#research-q02)。

<a id="detail-section-5"></a>

### 1.4 主要限制

全屏记录包含渲染后的文档，持久偏好与内存预览记录应分开核对。主机环境变化时，Skill 和客户端槽位也有分别的兼容性风险。 见 [Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

经常在 DSH 交付 Markdown 文档的操作者，可以在独立配置用一份无敏感内容的样稿核对内嵌与全屏版式。相对把 Markdown 粘贴到单独编辑器，这个插件让同样的本地主题用于文档和演示预览，并在宿主保存短期全屏记录。若全屏内容与正在编辑的版本不一致、宿主范围不符或文档读取需要更强隔离，就关闭插件并回到 DSH 原生文档预览。 见 [Q03](#research-q03)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持以下组件机制和可控试用条件，实际宿主功能及效果未执行。

- 已检查：作者 README、包清单、源码路径 package.json、client/client.js、src/dsh-plugin.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：以固定源码的所列分支作为分析边界，未执行目标或其测试。
- 下一步：以同一公开样稿连续改稿，交替看内嵌和全屏页，对照在两处展示由宿主生成的版本标识。记录错误展示旧段落的次数和操作时间；如果错版不减少或显示的新标识对应旧内容，否证该增量。

**分析版本**

- **仓库**：[byteuser1977/ColaMD-themes](https://github.com/byteuser1977/ColaMD-themes)
- **版本号**：0.8.11（[固定提交 d5bc195](https://github.com/byteuser1977/ColaMD-themes/tree/d5bc19535872617fa16beef61708a96035e7d32e)）
- **版本日期**：2026-12-02（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

将宿主侧的内嵌与全屏预览显示同一来源版本，比较切换时出现陈旧内容的比例。若不能降低错版，或者状态标签自身不能可靠匹配渲染版本，则否证。 见 [Q04](#research-q04)。

以同一公开样稿连续改稿，交替看内嵌和全屏页，对照在两处展示由宿主生成的版本标识。记录错误展示旧段落的次数和操作时间；如果错版不减少或显示的新标识对应旧内容，否证该增量。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 21 | 9219 | — | — | 102230 |
| .js | source | 4 | 1877 | 1578 | 178 | — |
| .ts | source | 31 | 12965 | 9998 | 1878 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-04），可前往 [GitHub Issues](https://github.com/byteuser1977/ColaMD-themes/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：DSH 内如何为 Markdown 预览换主题并打开全屏，同源渲染在哪些条件下可替代复制到单独编辑器？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 谁会反复需要在 DSH 核对同一文档的几种版式？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

需要用 DSH 产出 Markdown 并当场检查交付版式的人可以在文档侧栏试主题，再看演示渲染。对照原预览和复制到单独编辑器，具体增量是用当前原文重新选择主题后核对版式，导出、原文编辑与 Markdown 内容正确性仍分别判断。包声明 CLI 和 MCP 入口不证明 DSH 面板调用了这些入口。

#### 证据与依据

**依据 1 · 源码核查**：[client/client.js:1653-1675](https://github.com/byteuser1977/ColaMD-themes/blob/d5bc19535872617fa16beef61708a96035e7d32e/client/client.js#L1653-L1675)

挂载语言、主题及侧栏。

<details>
<summary>查看原文（23行）</summary>

```text
        return ctx.locale.register(NS, { zh: ZH, en: EN });
      }, 'colamd-themes: dictionaries');

      ctx.effect(() => {
        tDict = ctx.locale.bind(NS);
        return injectStyles();
      }, 'colamd-themes: ui styles');

      safeEffect(ctx, 'composer picker', () =>
        ctx.slots.inject(PICKER_SLOT, () =>
          ctx.slots.register(
            { name: PICKER_SLOT, id: PICKER_ID, order: 12, locale: NS },
            (props) => h(ThemePicker, Object.assign({}, props, { t: ctx.locale.bind(NS) }))
          )
        )
      );

      if (ctx.sidebarRightTabs && ctx.sidebarRightTabs.register) {
        safeEffect(ctx, 'preview tab type', () =>
          ctx.sidebarRightTabs.register({
            id: TAB_ID,
            kind: TAB_KIND,
            title: () => pick(tDict, 'previewTab'),
```

</details>

**依据 2 · 源码核查**：[client/client.js:1701-1713](https://github.com/byteuser1977/ColaMD-themes/blob/d5bc19535872617fa16beef61708a96035e7d32e/client/client.js#L1701-L1713)

注册 Markdown 文档预览。

<details>
<summary>查看原文（13行）</summary>

```text
      if (ctx.documentPreviews && ctx.documentPreviews.register) {
        safeEffect(ctx, 'document renderer type', () =>
          ctx.documentPreviews.register({
            id: DOC_ID,
            extensions: DOC_EXTENSIONS,
            priority: 'extension',
            title: () => pick(tDict, 'docRenderer'),
            loading: 'text-pages',
            wrap: false,
          })
        );

        safeEffect(ctx, 'document renderer body', () =>
```

</details>

**依据 3 · 源码核查**：[package.json:12-29](https://github.com/byteuser1977/ColaMD-themes/blob/d5bc19535872617fa16beef61708a96035e7d32e/package.json#L12-L29)

声明客户端、CLI 与 MCP 导出。

<details>
<summary>查看原文（18行）</summary>

```text
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "default": "./dist/index.js"
    },
    "./client": "./client/client.js",
    "./package.json": "./package.json",
    "./dist/*": "./dist/*",
    "./themes/*": "./themes/*",
    "./skills/*": "./skills/*",
    "./locale/*.json": "./locale/*.json",
    "./icon": "./assets/icon.png"
  },
  "icon": "./assets/icon.png",
  "bin": {
    "colamd-themes": "dist/cli.js",
    "cthemes": "dist/cli.js",
    "colamd-themes-mcp": "mcp-server/dist/index.js"
```

</details>

#### 缺口

- 未观察已上手的作者
  **影响**：不能估计重复排版负担
  **进一步探讨**：以同一份报告比较两边的任务用时

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 同一 Markdown 在宿主与客户端间如何形成主题预览？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

客户端的文档入口交由宿主处理 Markdown。预览仅从主题目录选已存在的 CSS，未给主题时读取当前偏好；无可用主题返回失败。宿主先处理 Mermaid，再按文档或演示模式生成片段和 CSS。偏好保存单独先检查请求和主题，再写选中值。Skill 注册独立容错，即使注册失败仍走宿主路由。

#### 证据与依据

**依据 1 · 源码核查**：[src/dsh-plugin.ts:362-395](https://github.com/byteuser1977/ColaMD-themes/blob/d5bc19535872617fa16beef61708a96035e7d32e/src/dsh-plugin.ts#L362-L395)

验证、读写已选主题。

<details>
<summary>查看原文（34行）</summary>

```text
  const selectionHandler = async (request: IncomingMessage, response: ServerResponse): Promise<void> => {
    const method = request.method ?? "GET";
    if (method === "GET" || method === "HEAD") {
      const entries = await loadThemeCatalog(themesDir);
      const stored = await readUiState();
      sendJson(response, 200, { ok: true, selected: resolveSelection(entries, stored) });
      return;
    }
    if (method !== "POST") {
      response.writeHead(405, { allow: "GET, HEAD, POST" });
      response.end();
      return;
    }
    if (!isSameOrigin(request)) {
      sendJson(response, 403, { ok: false, error: "untrusted-origin" });
      return;
    }
    const body = await readJsonBody(request);
    const theme =
      typeof body === "object" && body !== null && typeof (body as { theme?: unknown }).theme === "string"
        ? (body as { theme: string }).theme
        : undefined;
    if (theme === undefined) {
      sendJson(response, 400, { ok: false, error: "missing-theme" });
      return;
    }
    const entries = await loadThemeCatalog(themesDir);
    if (!entries.some((entry) => entry.id === theme)) {
      sendJson(response, 404, { ok: false, error: "unknown-theme", theme });
      return;
    }
    await writeUiState({ theme });
    sendJson(response, 200, { ok: true, selected: theme });
  };
```

</details>

**依据 2 · 源码核查**：[src/dsh-plugin.ts:401-446](https://github.com/byteuser1977/ColaMD-themes/blob/d5bc19535872617fa16beef61708a96035e7d32e/src/dsh-plugin.ts#L401-L446)

限制输入、查目录、生成渲染片段。

<details>
<summary>查看原文（46行）</summary>

````text
  const renderHandler = async (request: IncomingMessage, response: ServerResponse): Promise<void> => {
    if (request.method !== "POST") {
      response.writeHead(405, { allow: "POST" });
      response.end();
      return;
    }
    if (!isSameOrigin(request)) {
      sendJson(response, 403, { ok: false, error: "untrusted-origin" });
      return;
    }
    const body = await readJsonBody(request, RENDER_BODY_LIMIT);
    const payload =
      typeof body === "object" && body !== null
        ? (body as { markdown?: unknown; theme?: unknown; mode?: unknown })
        : {};
    if (typeof payload.markdown !== "string") {
      sendJson(response, 400, { ok: false, error: "missing-markdown" });
      return;
    }
    const entries = await loadThemeCatalog(themesDir);
    const requested = typeof payload.theme === "string" && /^[A-Za-z0-9._-]+$/.test(payload.theme) ? payload.theme : undefined;
    const id =
      requested !== undefined && entries.some((entry) => entry.id === requested)
        ? requested
        : resolveSelection(entries, await readUiState());
    const entry = entries.find((item) => item.id === id);
    const css = entry === undefined ? undefined : await readThemeCss(entries, id);
    if (entry === undefined || css === undefined) {
      sendJson(response, 500, { ok: false, error: "no-theme", theme: id });
      return;
    }
    // 先把 ```mermaid 预渲染成 SVG（块级 HTML），document / slides 两条路径都能画出图。
    const markdown = await preRenderMermaidBlocks(payload.markdown);
    const fragment =
      payload.mode === "slides"
        ? renderSlidesFragment(entry, css, markdown, { title: entry.title })
        : renderThemeFragment(entry, css, markdown);
    sendJson(response, 200, {
      ok: true,
      theme: id,
      title: entry.title,
      tone: entry.tone,
      mode: payload.mode === "slides" ? "slides" : "document",
      css: fragment.css,
      html: fragment.html,
    });
````

</details>

**依据 3 · 源码核查**：[src/dsh-plugin.ts:668-685](https://github.com/byteuser1977/ColaMD-themes/blob/d5bc19535872617fa16beef61708a96035e7d32e/src/dsh-plugin.ts#L668-L685)

Skill 和宿主路由的接入顺序与降级。

<details>
<summary>查看原文（18行）</summary>

```text
async function apply(ctx: DshPluginContext): Promise<() => void> {
  // Fault tolerance across DSH runtime upgrades: if the host's skills service
  // shape ever drifts (renamed registerProvider, changed inject contract),
  // degrade to a warning instead of crashing profile composition — the CLI
  // bins keep working regardless, and a later runtime can re-register.
  try {
    const skillRoot = fileURLToPath(new URL("../skills/colamd-themes", import.meta.url));
    registerSkill(ctx, skillRoot, await bundledSkillRank());
  } catch (e) {
    console.warn(
      `[colamd-themes] bundled skill registration failed (runtime may have changed its skills service): ` +
      `${e instanceof Error ? e.message : String(e)}`
    );
  }

  const disposeRoutes = registerRoutes(ctx);
  return disposeRoutes;
}
```

</details>

#### 缺口

- 未真实安装宿主验证槽位
  **影响**：不能覆盖作者列出的广泛兼容范围
  **进一步探讨**：在明确目标版本查看侧栏、预览和卸载

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 全屏的短期状态和退出範围是什么？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、效果与总成本、采用判断

#### 完整回答

编队后的 HTML 可进入宿主内存作为全屏预览，过期条目有清理，数量也有限。退出时回到宿主原生预览；曾生成的全屏链接应按原宿主状态检查，已存主题偏好也和内存内预览分开。初始只采用公开样稿，在真实部署验证身份边界前不能假定新预览具备与原文相同的授权和过期规则。

#### 证据与依据

**依据 1 · 源码核查**：[src/dsh-plugin.ts:527-532](https://github.com/byteuser1977/ColaMD-themes/blob/d5bc19535872617fa16beef61708a96035e7d32e/src/dsh-plugin.ts#L527-L532)

期限分支和取预览输出。

```text
          presentStore.delete(token);
          sendHtml(response, 404, "<!doctype html><meta charset=\"utf-8\"><title>预览已过期</title><p style=\"font:16px/1.6 system-ui;padding:48px\">预览已过期，请回到 DSH 重新点击「全屏」。</p>");
          return;
        }
        sendHtml(response, 200, stored.html);
        return;
```

**依据 2 · 源码核查**：[src/dsh-plugin.ts:554-569](https://github.com/byteuser1977/ColaMD-themes/blob/d5bc19535872617fa16beef61708a96035e7d32e/src/dsh-plugin.ts#L554-L569)

全屏登记路径的源和输入检查。

<details>
<summary>查看原文（16行）</summary>

```text
    if (request.method !== "POST") {
      response.writeHead(405, { allow: "GET, HEAD, POST" });
      response.end();
      return;
    }
    if (!isSameOrigin(request)) {
      sendJson(response, 403, { ok: false, error: "untrusted-origin" });
      return;
    }
    const body = await readJsonBody(request, RENDER_BODY_LIMIT);
    const payload =
      typeof body === "object" && body !== null
        ? (body as { markdown?: unknown; theme?: unknown; mode?: unknown; title?: unknown; token?: unknown })
        : {};
    if (typeof payload.markdown !== "string" || payload.markdown.trim() === "") {
      sendJson(response, 400, { ok: false, error: "missing-markdown" });
```

</details>

**依据 3 · 源码核查**：[src/dsh-plugin.ts:585-612](https://github.com/byteuser1977/ColaMD-themes/blob/d5bc19535872617fa16beef61708a96035e7d32e/src/dsh-plugin.ts#L585-L612)

宿主侧限量保存已渲染 HTML。

<details>
<summary>查看原文（28行）</summary>

```text
    const title =
      typeof payload.title === "string" && payload.title.trim() !== "" ? payload.title.trim() : entry.title;
    // 客户端可以复用同一个 token 反复刷新内容：这样「全屏」链接在重渲染后
    // 地址不变，页签已开着的窗口也不会因为过期而 404。
    const reuse =
      typeof payload.token === "string" && /^[A-Za-z0-9_-]{8,64}$/.test(payload.token) ? payload.token : undefined;
    const token = reuse ?? randomUUID();
    const now = Date.now();
    for (const [key, stored] of presentStore) {
      if (now - stored.at > PRESENT_TTL_MS) presentStore.delete(key);
    }
    if (reuse !== undefined) presentStore.delete(reuse);
    while (presentStore.size >= PRESENT_MAX_ENTRIES) {
      const oldest = presentStore.keys().next();
      if (oldest.done === true) break;
      presentStore.delete(oldest.value);
    }
    presentStore.set(token, {
      html: renderPresentDocument(entry, css, await preRenderMermaidBlocks(payload.markdown), { title, mode }),
      at: now,
    });
    sendJson(response, 200, {
      ok: true,
      token,
      mode,
      theme: id,
      url: `${ROUTE_BASE}/present?token=${encodeURIComponent(token)}`,
    });
```

</details>

**依据 4 · 源码核查**：[package.json:65-85](https://github.com/byteuser1977/ColaMD-themes/blob/d5bc19535872617fa16beef61708a96035e7d32e/package.json#L65-L85)

适配的客户端注入与 Skill peer 约束。

<details>
<summary>查看原文（21行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "immediately": true,
      "inject": [
        "@deepseek-ai/dsh-client-ui-conversation",
        "@deepseek-ai/dsh-client-ui-sidebar-right",
        "@deepseek-ai/dsh-client-ui-sidebar-documentpreview",
        "@deepseek-ai/dsh-client-locale"
      ]
    }
  },
  "peerDependencies": {
    "@deepseek-ai/dsh-skill": "^0.2.0-rc || ^0.2.1-rc || ^0.2.2-rc || ^0.2.3-rc || ^0.2.4-rc || ^0.2.5-rc || ^0.2.6-rc || ^0.2.7-rc || ^0.2.8-rc || ^0.2.9-rc"
  },
  "peerDependenciesMeta": {
    "@deepseek-ai/dsh-skill": {
      "optional": true
```

</details>

#### 缺口

- 未检查远程代理、真实用户绑定和长文渲染资源
  **影响**：不能扩大到内部文档
  **进一步探讨**：在独立宿主核对全屏内容、到期与关闭后的退出

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 展示一致的渲染版本能否避免分享或展示旧内容？

**研究主题**：新假设与验证

#### 完整回答

以同一公开样稿连续改稿，交替看内嵌和全屏页，对照在两处展示由宿主生成的版本标识。记录错误展示旧段落的次数和操作时间；如果错版不减少或显示的新标识对应旧内容，否证该增量。

#### 证据与依据

**依据 1 · 源码核查**：[src/dsh-plugin.ts:338-347](https://github.com/byteuser1977/ColaMD-themes/blob/d5bc19535872617fa16beef61708a96035e7d32e/src/dsh-plugin.ts#L338-L347)

主题样例按模式、宽度及时间缓存。

<details>
<summary>查看原文（10行）</summary>

```text
    const slides = url.searchParams.get("mode") === "slides";
    const widthParam = Number.parseInt(url.searchParams.get("width") ?? "", 10);
    const width = Number.isFinite(widthParam) && widthParam >= 320 && widthParam <= 1600 ? widthParam : undefined;
    // 缓存键要带上模式与宽度：窄栏 / 宽栏是两份不同的 HTML，共用一个键会让
    // 20 秒 TTL 内的切换拿到上一档的宽度。
    const cacheKey = `${slides ? "slides" : "document"}:${width ?? "auto"}:${id}`;
    const cached = previewCache.get(cacheKey);
    if (cached !== undefined && cached.mtimeMs === mtimeMs && Date.now() - cached.at < PREVIEW_CACHE_MS) {
      sendText(response, 200, "text/html; charset=utf-8", cached.html);
      return;
```

</details>

**依据 2 · 源码核查**：[src/dsh-plugin.ts:585-605](https://github.com/byteuser1977/ColaMD-themes/blob/d5bc19535872617fa16beef61708a96035e7d32e/src/dsh-plugin.ts#L585-L605)

全屏内容允许复用链接并替换原记录。

<details>
<summary>查看原文（21行）</summary>

```text
    const title =
      typeof payload.title === "string" && payload.title.trim() !== "" ? payload.title.trim() : entry.title;
    // 客户端可以复用同一个 token 反复刷新内容：这样「全屏」链接在重渲染后
    // 地址不变，页签已开着的窗口也不会因为过期而 404。
    const reuse =
      typeof payload.token === "string" && /^[A-Za-z0-9_-]{8,64}$/.test(payload.token) ? payload.token : undefined;
    const token = reuse ?? randomUUID();
    const now = Date.now();
    for (const [key, stored] of presentStore) {
      if (now - stored.at > PRESENT_TTL_MS) presentStore.delete(key);
    }
    if (reuse !== undefined) presentStore.delete(reuse);
    while (presentStore.size >= PRESENT_MAX_ENTRIES) {
      const oldest = presentStore.keys().next();
      if (oldest.done === true) break;
      presentStore.delete(oldest.value);
    }
    presentStore.set(token, {
      html: renderPresentDocument(entry, css, await preRenderMermaidBlocks(payload.markdown), { title, mode }),
      at: now,
    });
```

</details>

#### 缺口

- 版本标识未实现或验证
  **影响**：不能宣称减少错版
  **进一步探讨**：以试样在人为重复修改时收集对照

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
