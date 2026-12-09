# DeepSeek Design

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[85660cb](https://github.com/Devin-AXIS/deepseek-design/tree/85660cb3c5198de86efd5e4fa4ad9bd19cf4ea54/packages/deepseek-design)

<!-- BEGIN META -->
[![GitHub ★ 2,215](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2%2C215&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Devin-AXIS/deepseek-design) [![npm 30d 3,175](https://img.shields.io/static/v1?label=npm+30d&message=3%2C175&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/deepseek-idesign) [![最新发布 2026-11-16](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-16&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/deepseek-idesign)
<!-- END META -->

> **功能**：把 HTML 设计与演示编辑器接入 DeepSeek Harness 原生面板，支持修改文本、管理版本和标注会话。

> **亮点**：[Q01](#research-q01) 将原生面板的会话、文件和交付连接起来，[Q02](#research-q02) 的修订绑定可保留非目标源码，[Q04](#research-q04) 让标注直接回到现会话。

> **主要限制**：[Q02](#research-q02) 的源码区间保留无法保证长文排版和导出。模型与外部发布分别需核对实际处理路径，见 [Q04](#research-q04) 和 [Q05](#research-q05)。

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
  - [Q01 · 如何把 workspace HTML 变成原生可编辑交付？](#detail-section-11)
  - [Q02 · 模板文字替换有哪些真实约束？](#detail-section-12)
  - [Q03 · 浏览历史与恢复编辑如何区分，禁用以后会怎样？](#detail-section-13)
  - [Q04 · 编辑器选区和标注如何进入会话？](#detail-section-14)
  - [Q05 · 何时会发生内容外发和发布？](#detail-section-15)
  - [Q06 · 哪些团队有理由试用，怎样证伪节省返工？](#detail-section-16)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：现有 DSH 用户在同一模板上反复改网页或演示，希望审阅者仍可直接打开和修改交付。

以同样的 HTML 文件比较手改源码、独立浏览器预览和手工发送截图，保留现有 PowerPoint 交付校样。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 原生 Design 面板 | 编辑网页、演示与文档 HTML | 兼容宿主和已登记会话 |
| 定点文本替换 | 保留模板源码结构地改文案 | 活跃文件、写权限与当前修订 |
| 历史预览与恢复 | 对照已保存版本并按需写回 | 支持记录范围内的 HTML |
| 标注发送 | 让当前 Agent 看指定画面 | 确认素材可进入已许可的宿主模型 |
| 可选发布 | 交给配置好的外部绑定 | 需要公开权限和资产审阅 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| 兼容 DSH 和 Node >=24.9 | 装载所需 | 加载 Host、Web 与工作区上下文 | 无版号外兼容依据 |
| 登记会话、活跃 HTML 与写权限 | 改稿所需 | 定位文件并验证修订 | 只读、历史预览或无会话不能修改 |
| 适用模型与素材许可 | 仅模型协作所需 | 发送标记和指令 | 继续原编辑器手工改 |
| 外部发布绑定 | 仅公开发布所需 | 提交确认的入口和资产 | 保持本地 HTML |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 准备 | 用户确认宿主、模板和素材后保留副本 | 使用虚构素材先试 |
| 编辑 | 在 Design 会话打开，按修订替换 | 当前文件和文本符合预期 |
| 校样 | 对比原结构、历史和实际导出 | 超差即退回原方法 |
| 退出 | 禁用或用已确认版本继续 | 原稿仍能独立编辑 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|
| 首次使用 | 宿主与模板副本 | 版本、字体及权限核对 | 初始化工时未知 |
| 持续使用 | 模型、历史空间与可选发布 | 检查布局、输出、请求及冲突 | 实际单次费用未知 |
| 失败恢复 | 保存 HTML 与必要素材 | 核对历史及退回原编辑器 | 回滚时间和远端政策未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 文本改稿 | 修订检查和定点替换 | 导出保真及实际返工 |
| 文件历史 | 预览与明确恢复分开 | 并发故障下完整恢复 |
| 标注协作 | 指令和 PNG 提交现会话 | 模型效果、目的地址和费用 |

> **思考**：[Q02](#research-q02) 的源码区间保留无法保证长文排版和导出。模型与外部发布分别需核对实际处理路径，见 [Q04](#research-q04) 和 [Q05](#research-q05)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 将原生面板的会话、文件和交付连接起来，[Q02](#research-q02) 的修订绑定可保留非目标源码，[Q04](#research-q04) 让标注直接回到现会话。

在宿主按路径串行保存并区分文档状态和会话选择。实际文件、历史和外部服务有不同的确认点。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的源码区间保留无法保证长文排版和导出。模型与外部发布分别需核对实际处理路径，见 [Q04](#research-q04) 和 [Q05](#research-q05)。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q06](#research-q06) 用非敏感模板副本确认替换、冲突、历史及交付，发现错文件、输出失真或无法判断数据去向时退出该路径。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码可核查机制。实际宿主、排版、导出及外部服务未运行。

- 已检查：作者 README、包清单、源码路径 packages/deepseek-design/README.md、packages/deepseek-design/cordis.patch.yml、packages/deepseek-design/package.json、packages/deepseek-design/src/client.tsx、packages/deepseek-design/src/index.ts、packages/studio-core/src/client.tsx、packages/studio-core/src/design-documents.ts、packages/studio-core/src/design-edit-text.ts、packages/studio-core/src/design-history.ts、packages/studio-core/src/design-markup.tsx、packages/studio-core/src/http.ts、packages/studio-core/src/markup-prompt.ts、packages/studio-core/src/presentation-document.ts、packages/studio-core/src/publication.ts、packages/studio-core/src/service-center.ts、packages/studio-core/src/services.ts、packages/studio-core/src/surface.tsx、scripts/build.mjs、scripts/studio-build.mjs 及固定范围 inventory；组件：packages/deepseek-design。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 Design 子包及实际接线的 studio-core。覆盖 HTML、原生面板、文本、历史、标注与发布边界。
- 下一步：使用合成模板对照现有编辑流程，核实版式、修订、恢复和可编辑交付。

**分析版本**

- **仓库**：[Devin-AXIS/deepseek-design](https://github.com/Devin-AXIS/deepseek-design)
- **版本号**：1.0.0-beta.38（[固定提交 85660cb](https://github.com/Devin-AXIS/deepseek-design/tree/85660cb3c5198de86efd5e4fa4ad9bd19cf4ea54)）
- **版本日期**：2026-11-23（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q06](#research-q06) 提出一项待验证假设。原生会话中按修订编辑文本，可能减少改模板时的版式返工，保留确认过的 HTML 作为退路。

使用合成模板对照现有编辑流程，核实版式、修订、恢复和可编辑交付。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 2 | 45 | — | — | 1295 |
| .tsx | source | 3 | 203 | 196 | 3 | — |
| .ts | source | 2 | 920 | 895 | 1 | — |

</details>

**活跃度**

[![Issue 未关闭 6](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=6&color=737b86&logo=github)](https://github.com/Devin-AXIS/deepseek-design/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/Devin-AXIS/deepseek-design/issues?q=is%3Aissue+created%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Devin-AXIS/deepseek-design/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z)



统计日期：2026-12-09。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：对于 DSH 中反复改网页和演示稿的用户，原生面板是否能把素材、修改、交付和退出留在同一可回查工作流？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 如何把 workspace HTML 变成原生可编辑交付？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

在 DSH 反复制作网页汇报或修改同一 HTML 演示稿的人，可直接打开工作区里的文档。实际发布身份为 deepseek-idesign，仓库根只负责构建。Host 由构建脚本编译到 lib/index.js，Web 入口由宿主模块装载器加载。客户端注入宿主会话与布局后注册 Design 原生面板。design_open 要求已登记的工作区会话，可绑定 HTML，写权限存在时也可新建或派生。静态结构识别能为独立 HTML 演示打开页面控制，但依赖其能识别的标记或同级页结构。活跃 Design 的 present 门禁要求交付可编辑 HTML，拒绝直接提交 PPTX、PPT 或 PDF。与手改文件并用独立浏览器校样相比，增量是会话、工作区和编辑器使用同一文件身份。编辑器另有作者所述的 PowerPoint 导出，主交付契约不保证导出可无损往返。

#### 证据与依据

**依据 1 · 源码核查**：[packages/deepseek-design/package.json:2-36](https://github.com/Devin-AXIS/deepseek-design/blob/85660cb3c5198de86efd5e4fa4ad9bd19cf4ea54/packages/deepseek-design/package.json#L2-L36)

独立发布身份、Host 与客户端导出及宿主依赖。

<details>
<summary>查看原文（35行）</summary>

```text
  "name": "deepseek-idesign",
  "version": "1.0.0-beta.38",
  "description": "Native Design and PPT editor for DeepSeek Harness with independent services and native panel integration.",
  "type": "module",
  "license": "SEE LICENSE IN LICENSE",
  "engines": {
    "node": ">=24.9.0",
    "dsh": ">=0.2.2-rc.3 <0.2.3-0"
  },
  "exports": {
    ".": "./lib/index.js",
    "./client": "./lib/client.js",
    "./package.json": "./package.json"
  },
  "files": [
    "lib",
    "cordis.patch.yml",
    "README.md",
    "LICENSE",
    "icon.svg",
    "skills"
  ],
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "inject": [
        "@deepseek-ai/dsh-client-ui-sidebar-right",
        "@deepseek-ai/dsh-client-ui-sidebar",
        "@deepseek-ai/dsh-client-ui-plugin-manager",
        "@deepseek-ai/dsh-client-ui-settings",
        "@deepseek-ai/dsh-client-ui-conversation"
      ]
```

</details>

**依据 2 · 源码核查**：[scripts/build.mjs:28-42](https://github.com/Devin-AXIS/deepseek-design/blob/85660cb3c5198de86efd5e4fa4ad9bd19cf4ea54/scripts/build.mjs#L28-L42)

实际 Host 构建映射。

<details>
<summary>查看原文（15行）</summary>

```text
for (const kind of ["design", "video"]) {
  const root = `packages/deepseek-${kind}`;
  await rm(root + "/lib", { recursive: true, force: true });
  await mkdir(root + "/lib", { recursive: true });
  await build({
    entryPoints: [root + "/src/index.ts"],
    outfile: root + "/lib/index.js",
    bundle: true,
    platform: "node",
    format: "esm",
    external: [
      "@deepseek-ai/*",
      "@huggingface/*",
      "puppeteer-core",
      "playwright-core",
```

</details>

**依据 3 · 源码核查**：[scripts/studio-build.mjs:192-216](https://github.com/Devin-AXIS/deepseek-design/blob/85660cb3c5198de86efd5e4fa4ad9bd19cf4ea54/scripts/studio-build.mjs#L192-L216)

客户端产物与原生装载。

<details>
<summary>查看原文（25行）</summary>

```text
  const id = kind === "design" ? "deepseek-idesign" : "deepseek-ivideo";
  const assets = {
    rendererUrl: `/ipollowork-${kind}/assets/${entry.fileName}`,
    stylesheetUrl: `/ipollowork-${kind}/assets/${styleName}`,
  };
  await writeFile(
    resolve(root, "../lib/client.js"),
    buildNativeClient(id, assets, shellScript.text, shellStyle?.text ?? ""),
  );
}

/** Wrap native code and its CSS in the DSH loader; styles share the plugin lifetime. */
export function buildNativeClient(id, assets, code, css) {
  return `window.__ModuleLoader__.load({id:${JSON.stringify(id)},factory(hostRequire){const renderer=${JSON.stringify(assets)};function require(id){return id==="@ipollo/native-renderer"?renderer:hostRequire(id);}const module={exports:{}};const exports=module.exports;\n${code}\nreturn {...module.exports,apply(ctx){ctx.effect(()=>{const style=document.createElement("style");style.textContent=${JSON.stringify(css)};document.head.append(style);return()=>style.remove();});return module.exports.apply(ctx);}};}});\n`;
}

/** Compile the native DSH slot entry with its explicit browser and JSX configuration. */
export async function buildDshShell(kind) {
  const root = resolve(`packages/deepseek-${kind}/studio`);
  return buildClient({
    entryPoints: [resolve(root, "../src/client.tsx")],
    outfile: resolve(root, "../lib/client.js"),
    tsconfig: resolve("tsconfig.studio.json"),
    jsx: "automatic",
    bundle: true,
```

</details>

**依据 4 · 源码核查**：[packages/studio-core/src/client.tsx:37-74](https://github.com/Devin-AXIS/deepseek-design/blob/85660cb3c5198de86efd5e4fa4ad9bd19cf4ea54/packages/studio-core/src/client.tsx#L37-L74)

运行时面板注册。

<details>
<summary>查看原文（38行）</summary>

```text
export function createClient(
  kind: "design" | "video",
  Editor: ComponentType<PluginSurfaceProps>,
) {
  return {
    inject: [
      "slots",
      "locale",
      "configForms",
      "sidebarRight",
      "sidebarRightTabs",
      "layout",
      "uiWorkspace",
      "sessions",
      "conversation",
      "uiConversation",
      "pluginNavigation",
      "resources",
    ],
    apply(ctx: Context) {
      if (kind === "design") registerDesignContextChip(ctx);
      const design =
        kind === "design" ? registerDesignConnection(ctx) : undefined;
      const video = kind === "video" ? registerVideoConnection(ctx) : undefined;
      registerPluginSurface(ctx, {
        design,
        video,
        actionStyles,
        id: "deepseek-" + kind,
        packageName: kind === "design" ? "deepseek-idesign" : "deepseek-ivideo",
        title: kind === "design" ? "Design" : "Video",
        order: kind === "design" ? 20 : 21,
        content: Editor,
        settings: createServiceSettings(ctx, kind),
        icon: () => <StudioIcon video={kind === "video"} />,
      });
      registerTemplateNavigation(ctx, kind);
    },
```

</details>

**依据 5 · 源码核查**：[packages/studio-core/src/design-documents.ts:783-815](https://github.com/Devin-AXIS/deepseek-design/blob/85660cb3c5198de86efd5e4fa4ad9bd19cf4ea54/packages/studio-core/src/design-documents.ts#L783-L815)

工作区权限和当前文件绑定。

<details>
<summary>查看原文（33行）</summary>

```text
          const { path, mode } = parsed.data;
          const readOnly =
            ctx.sandboxPolicy.resolve({ session }).mode === "read-only";
          const current = await documents.read(workspace.path, session.id);
          if (mode !== "open" || (!path && !current)) {
            if (readOnly)
              throw new StudioError(
                "DESIGN_READ_ONLY",
                "Creating a Design file requires workspace write access.",
                403,
              );
            if (mode === "fork" && !path && !current)
              throw new StudioError(
                "DESIGN_CONTEXT",
                "Choose a Design file to copy.",
              );
            return {
              ...(await documents.create(
                workspace.path,
                session.id,
                mode === "fork"
                  ? (path ?? current!.viewingVersion ?? current!.entry)
                  : undefined,
                mode === "new" ? path : undefined,
              )),
            };
          }
          const value = await documents.bind(
            workspace.path,
            session.id,
            path ?? current!.entry,
            true,
            !readOnly,
```

</details>

**依据 6 · 源码核查**：[packages/studio-core/src/design-documents.ts:705-716](https://github.com/Devin-AXIS/deepseek-design/blob/85660cb3c5198de86efd5e4fa4ad9bd19cf4ea54/packages/studio-core/src/design-documents.ts#L705-L716)

活跃 Design 的交付类型门禁。

<details>
<summary>查看原文（12行）</summary>

```text
  ctx.on("tools/pre-execute", async (execution, next) => {
    const session = execution.agent?.session;
    if (execution.name !== "present" || !session) return next();
    const workspace = workspaceOf(session);
    const entry = workspace && (await documents.read(workspace.path, session.id))?.entry;
    if (!entry) return next();
    const args = z.object({ files: z.array(z.object({ path: z.string() })) }).safeParse(execution.arguments);
    if (args.success && args.data.files.some(file => /\.(pptx|ppt|pdf)$/i.test(file.path.trim()))) {
      return { kind: "deny", reason: `Deliver the editable Design HTML: ${entry}. Update it and present that HTML file so it opens in Design for editing. PowerPoint export is available in Design.` };
    }
    return next();
  });
```

</details>

**依据 7 · 源码核查**：[packages/studio-core/src/presentation-document.ts:22-45](https://github.com/Devin-AXIS/deepseek-design/blob/85660cb3c5198de86efd5e4fa4ad9bd19cf4ea54/packages/studio-core/src/presentation-document.ts#L22-L45)

静态识别演示结构。

<details>
<summary>查看原文（24行）</summary>

```text
    const classes = (attributes.get("class") ?? "").split(/\s+/);
    const marked =
      attributes.has("data-ipw-slide") ||
      attributes.get("data-ipw-template-kind") === "slides";
    explicit ||= marked;
    const stage =
      inStage ||
      /^(?:stage|deck|slides|presentation)$/.test(attributes.get("id") ?? "") ||
      classes.some((value) => /^(?:stage|deck|presentation)$/.test(value));
    const slide =
      classes.some((value) => value === "slide" || value === "slide-frame") ||
      attributes.has("data-ipw-slide");
    if (
      slide &&
      !inSlide &&
      node.parentNode &&
      (stage ||
        ("tagName" in node.parentNode && node.parentNode.tagName === "body"))
    )
      groups.set(node.parentNode, (groups.get(node.parentNode) ?? 0) + 1);
    node.childNodes.forEach((child) => visit(child, stage, inSlide || slide));
  };
  visit(document);
  return explicit || [...groups.values()].some((count) => count > 1);
```

</details>

#### 缺口

- 目标宿主的官方发行包和导出未验
  **影响**：无法确认挂载和 PPT 可编辑性
  **进一步探讨**：用合成文件验证实际交付格式

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 模板文字替换有哪些真实约束？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

工具从执行 Agent 所属工作区和会话定位活跃文件，不接收任意文件路径。HTML 解析器为带源码偏移的可编辑文本分页，排除脚本、样式和隐藏子树等节点。提交时必须给出整个 HTML 的当前哈希，冲突要求重读，非法和重复槽位拒绝。替换将文本转义后从末尾向前写入源区间，未选区间不会由工具重新序列化。只读会话和历史预览均阻止写入。Host 写入在同一进程按路径排队并用已有读时间做冲突判断，以临时文件替换目的文件。结构保留有源码依据，长文本、字体、CSS 约束和 PPT 渲染仍可能变化。其他进程可能不受这套锁覆盖，不能把文件级检查解释为跨宿主的写入隔离。

#### 证据与依据

**依据 1 · 源码核查**：[packages/studio-core/src/design-edit-text.ts:12-61](https://github.com/Devin-AXIS/deepseek-design/blob/85660cb3c5198de86efd5e4fa4ad9bd19cf4ea54/packages/studio-core/src/design-edit-text.ts#L12-L61)

槽位和排除节点。

<details>
<summary>查看原文（50行）</summary>

```text
const excluded = new Set([
  "script",
  "style",
  "noscript",
  "template",
  "svg",
  "title",
  "button",
  "select",
  "textarea",
]);
export function designTextSlots(html: string) {
  const slots: Array<{
    id: string;
    slide?: string;
    text: string;
    start: number;
    end: number;
  }> = [];
  let slideCount = 0;
  const visit = (node: Node, slide?: string) => {
    if ("tagName" in node) {
      if (excluded.has(node.tagName)) return;
      const attrs = new Map(node.attrs.map((a) => [a.name, a.value]));
      if (
        attrs.has("data-ipw-slide") ||
        /(?:^|\s)(?:slide|slide-frame)(?:\s|$)/.test(attrs.get("class") ?? "")
      )
        slide = attrs.get("data-ipw-slide") || String(++slideCount);
      if (attrs.has("hidden") || attrs.get("aria-hidden") === "true") return;
    }
    if (
      node.nodeName === "#text" &&
      "value" in node &&
      node.value.trim() &&
      node.sourceCodeLocation
    ) {
      const { startOffset: start, endOffset: end } = node.sourceCodeLocation;
      slots.push({
        id: `text-${start}`,
        ...(slide ? { slide } : {}),
        text: node.value,
        start,
        end,
      });
    }
    if ("childNodes" in node)
      node.childNodes.forEach((child) => visit(child, slide));
  };
  visit(parse(html, { sourceCodeLocationInfo: true }));
```

</details>

**依据 2 · 源码核查**：[packages/studio-core/src/design-edit-text.ts:64-99](https://github.com/Devin-AXIS/deepseek-design/blob/85660cb3c5198de86efd5e4fa4ad9bd19cf4ea54/packages/studio-core/src/design-edit-text.ts#L64-L99)

哈希、ID、转义与区间编辑。

<details>
<summary>查看原文（36行）</summary>

```text
export const designTextRevision = (html: string) =>
  createHash("sha256").update(html).digest("hex");
export function replaceDesignText(
  html: string,
  revision: string,
  replacements: Array<{ id: string; text: string }>,
) {
  if (designTextRevision(html) !== revision)
    throw new StudioError(
      "DESIGN_STALE_TEXT",
      "The Design changed. Read design_edit_text again before editing.",
      409,
    );
  const slots = new Map(designTextSlots(html).map((slot) => [slot.id, slot]));
  const seen = new Set<string>();
  const edits = replacements
    .map((change) => {
      const slot = slots.get(change.id);
      if (!slot || seen.has(change.id))
        throw new StudioError(
          "DESIGN_TEXT_SLOT",
          "Choose each current Design text ID only once.",
        );
      seen.add(change.id);
      return {
        ...slot,
        text: change.text
          .replace(/&/g, "&amp;")
          .replace(/</g, "&lt;")
          .replace(/>/g, "&gt;"),
      };
    })
    .sort((a, b) => b.start - a.start);
  for (const edit of edits)
    html = html.slice(0, edit.start) + edit.text + html.slice(edit.end);
  return html;
```

</details>

**依据 3 · 源码核查**：[packages/studio-core/src/design-edit-text.ts:162-206](https://github.com/Devin-AXIS/deepseek-design/blob/85660cb3c5198de86efd5e4fa4ad9bd19cf4ea54/packages/studio-core/src/design-edit-text.ts#L162-L206)

会话绑定、权限和预览边界。

<details>
<summary>查看原文（45行）</summary>

```text
          const session = exec.agent?.session;
          const workspace =
            session &&
            ctx.workspaceRegistry
              .list()
              .find(
                (w) =>
                  w.path === session.header.cwd &&
                  w.sessionIds.includes(session.id),
              );
          if (!session || !workspace)
            throw new StudioError(
              "DESIGN_CONTEXT",
              "Open a workspace conversation first.",
            );
          return documents.withActiveDocument(
            workspace.path,
            session.id,
            async (current) => {
              if (!current)
                throw new StudioError(
                  "DESIGN_CONTEXT",
                  "Open a Design document first.",
                );
              if (
                args.replacements &&
                ctx.sandboxPolicy.resolve({ session }).mode === "read-only"
              )
                throw new StudioError(
                  "DESIGN_READ_ONLY",
                  "Editing a Design file requires workspace write access.",
                  403,
                );
              if (current.viewingVersion)
                throw new StudioError(
                  "DESIGN_HISTORY",
                  "Resume the current Design with design_open before editing text.",
                  409,
                );
              const file = await readStudioText({
                root: workspace.path,
                requested: current.entry,
                prefix: current.entry,
                studioTitle: "Design",
                maxBytes: 20 * 1024 * 1024,
```

</details>

**依据 4 · 源码核查**：[packages/studio-core/src/design-edit-text.ts:208-246](https://github.com/Devin-AXIS/deepseek-design/blob/85660cb3c5198de86efd5e4fa4ad9bd19cf4ea54/packages/studio-core/src/design-edit-text.ts#L208-L246)

写入与返回的下一页、修订。

<details>
<summary>查看原文（39行）</summary>

```text
              let html = file.content;
              if (args.replacements) {
                if (!args.revision)
                  throw new StudioError(
                    "DESIGN_STALE_TEXT",
                    "Read design_edit_text and supply its revision before editing.",
                    409,
                  );
                html = replaceDesignText(
                  html,
                  args.revision,
                  args.replacements,
                );
                exec.signal.throwIfAborted();
                await writeStudioText({
                  root: workspace.path,
                  requested: current.entry,
                  prefix: current.entry,
                  studioTitle: "Design",
                  maxBytes: 20 * 1024 * 1024,
                  content: html,
                  baseUpdatedAt: file.updatedAt,
                });
                await documents.refresh(workspace.path, session.id);
              }
              const slots = designTextSlots(html);
              const page = slots.slice(args.offset, args.offset + args.limit);
              return {
                file: current.entry,
                revision: designTextRevision(html),
                total: slots.length,
                offset: args.offset,
                nextOffset:
                  args.offset + page.length < slots.length
                    ? args.offset + page.length
                    : null,
                slots: page.map(
                  ({ start: _start, end: _end, ...slot }) => slot,
                ),
```

</details>

**依据 5 · 源码核查**：[packages/studio-core/src/http.ts:240-276](https://github.com/Devin-AXIS/deepseek-design/blob/85660cb3c5198de86efd5e4fa4ad9bd19cf4ea54/packages/studio-core/src/http.ts#L240-L276)

并发队列及读时间冲突。

<details>
<summary>查看原文（37行）</summary>

```text
  const path = await verifiedWritePath(
    input.root,
    input.requested,
    input.prefix,
    input.studioTitle,
  );
  const previous = pendingWrites.get(path) ?? Promise.resolve();
  let release!: () => void;
  const done = new Promise<void>((resolve) => {
    release = resolve;
  });
  const queued = previous.then(() => done);
  pendingWrites.set(path, queued);
  await previous;
  try {
    const current = await stat(path).catch((error: unknown) => {
      if (errorCode(error) === "ENOENT") return null;
      throw error;
    });
    if (input.createOnly && current) {
      throw new StudioHttpError(
        409,
        "The Studio file already exists. Reload before saving.",
      );
    }
    if (
      !input.force &&
      input.baseUpdatedAt != null &&
      (!current || Math.abs(current.mtimeMs - input.baseUpdatedAt) > 0.5)
    ) {
      throw new StudioHttpError(
        409,
        input.conflictMessage ??
          `${input.studioTitle} changed since it was loaded. Reload before saving.`,
      );
    }
    const temporary = resolve(
```

</details>

**依据 6 · 源码核查**：[packages/studio-core/src/http.ts:280-309](https://github.com/Devin-AXIS/deepseek-design/blob/85660cb3c5198de86efd5e4fa4ad9bd19cf4ea54/packages/studio-core/src/http.ts#L280-L309)

临时文件提交。

<details>
<summary>查看原文（30行）</summary>

```text
    try {
      const file = await open(temporary, "wx");
      let info: Stats;
      try {
        await file.writeFile(input.content, "utf8");
        info = await file.stat();
        if (current && info.mtimeMs <= current.mtimeMs + 0.5) {
          await file.utimes(info.atime, new Date(Math.ceil(current.mtimeMs) + 1));
          info = await file.stat();
        }
      } finally {
        await file.close();
      }
      if (input.createOnly) {
        try {
          await link(temporary, path);
        } catch (error) {
          if (errorCode(error) !== "EEXIST") throw error;
          throw new StudioHttpError(
            409,
            "The Studio file already exists. Reload before saving.",
          );
        }
      } else await rename(temporary, path);
      return {
        ok: true,
        path: input.requested,
        bytes: info.size,
        updatedAt: info.mtimeMs,
        revision: `${info.mtimeMs}-${info.size}`,
```

</details>

#### 缺口

- 无多字体或文本超长的精度对照
  **影响**：无法确认视觉保真
  **进一步探讨**：用不同长度的文字替换对照模板 page 数、溢出和字体

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 浏览历史与恢复编辑如何区分，禁用以后会怎样？

**研究主题**：工程质量与复用、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

普通 HTML 的快照归属由文件路径哈希区分，选中状态还绑定会话。选择旧版本时检查该文件对应的快照范围，只设置预览目标。活跃 AI 回合中观察到的变化由回合结束或取消时捕获，普通同步有时更新最近一项，也不保证每次保存都形成不可变审计。明确恢复历史才先捕获当前稿件，按当前文件修改时间检查并写回旧内容。插件禁用时停止文档、服务和资源接单，并等待跟踪回合及队列处理后释放状态；源码没有安排顺带清除工作区原稿。该恢复针对文档，不能确定外部发布、资产引用或其他进程编辑会一并回滚。

#### 证据与依据

**依据 1 · 源码核查**：[packages/studio-core/src/design-history.ts:75-96](https://github.com/Devin-AXIS/deepseek-design/blob/85660cb3c5198de86efd5e4fa4ad9bd19cf4ea54/packages/studio-core/src/design-history.ts#L75-L96)

文件级范围和会话选择。

<details>
<summary>查看原文（22行）</summary>

```text
      const manifest = templateManifestV1Schema.parse(
        JSON.parse(await readFile(path, "utf8")),
      );
      if (manifest.surface === "design" && manifest.category !== "slides")
        canonical = `design/${owner}/${manifest.entry}`;
      else if (!entry || entry === `design/${owner}/${manifest.entry}`)
        return undefined;
    } catch (error) {
      if (!missing(error)) throw error;
    }
    entry ??= canonical;
    if (!entry) return undefined;
    const prefix =
      entry === canonical
        ? `design/.versions/${owner}`
        : `design/.versions/documents/${createHash("sha256").update(entry).digest("hex")}`;
    return {
      entry,
      prefix,
      key: `${root}\0${entry}`,
      selectionKey: `${root}\0${sessionId}\0${entry}`,
    };
```

</details>

**依据 2 · 源码核查**：[packages/studio-core/src/design-history.ts:203-248](https://github.com/Devin-AXIS/deepseek-design/blob/85660cb3c5198de86efd5e4fa4ad9bd19cf4ea54/packages/studio-core/src/design-history.ts#L203-L248)

预览、回合观察及最终捕获。

<details>
<summary>查看原文（46行）</summary>

```text
  /** Select a snapshot for preview, rejecting snapshots from another document. */
  async select(
    root: string,
    sessionId: string,
    path: string,
    entry?: string,
  ): Promise<HistoryState> {
    const target = await this.target(root, sessionId, entry);
    if (!target)
      throw new StudioError(
        "STUDIO_HISTORY_CATEGORY",
        "Version history is available for HTML designs.",
      );
    await this.queue(target.key, async () => {
      if (path !== "current") {
        safeRelativePath(path, target.prefix, "Design history");
        if (dirname(path) !== target.prefix || !/\.html?$/i.test(path))
          throw new StudioError(
            "STUDIO_HISTORY_PATH",
            "Select a version of this document.",
          );
        await verifiedExistingPath(root, path, target.prefix, "Design history");
      }
      this.selectPath(target.selectionKey, path);
    });
    return this.read(root, sessionId, target.entry);
  }
  /** Mark an active AI turn without reading or changing the document. */
  beginAi(root: string, sessionId: string, entry?: string): void {
    this.aiSessions.set(`${root}\0${sessionId}`, new Set(entry ? [entry] : []));
  }
  /** Watchers refresh manual saves without creating versions during AI generation. */
  async observe(root: string, sessionId: string, entry: string): Promise<void> {
    const session = this.aiSessions.get(`${root}\0${sessionId}`);
    if (session) { session.add(entry); return; }
    if ([...this.aiSessions.entries()].some(([key, paths]) => key.startsWith(`${root}\0`) && paths.has(entry))) return;
    await this.synchronize(root, sessionId, entry);
  }
  /** Finalize changed AI content once per document when a turn ends or is cancelled. */
  async finishAi(root: string, sessionId: string, entry?: string): Promise<void> {
    const key = `${root}\0${sessionId}`;
    const paths = this.aiSessions.get(key);
    if (!paths) return;
    if (entry) paths.add(entry);
    try { for (const path of paths) await this.capture(root, sessionId, path); }
    finally { if (this.aiSessions.get(key) === paths) this.aiSessions.delete(key); }
```

</details>

**依据 3 · 源码核查**：[packages/studio-core/src/design-history.ts:315-355](https://github.com/Devin-AXIS/deepseek-design/blob/85660cb3c5198de86efd5e4fa4ad9bd19cf4ea54/packages/studio-core/src/design-history.ts#L315-L355)

普通同步与明确恢复的差异。

<details>
<summary>查看原文（41行）</summary>

```text
      if (!hasDesignContent(current.content)) return;
      const latest = (await this.entries(root, target.prefix))[0];
      if (!latest) return this.captureTarget(root, target);
      const previous = await readStudioText({ root, requested: latest.path, prefix: target.prefix, studioTitle: "Design history", maxBytes: this.maxBytes });
      if (previous.content !== current.content) await writeStudioText({ root, requested: latest.path, prefix: target.prefix, studioTitle: "Design history", maxBytes: this.maxBytes, content: current.content, baseUpdatedAt: previous.updatedAt });
    });
  }
  /** Explicitly resume a previewed version after preserving the latest current document. */
  async resume(root: string, sessionId: string, entry?: string): Promise<void> {
    const target = await this.target(root, sessionId, entry);
    if (!target) return;
    await this.queue(target.key, async () => {
      const selected = this.selections.get(target.selectionKey) ?? "current";
      if (selected === "current") return;
      await this.captureTarget(root, target);
      const current = await readStudioText({
        root,
        requested: target.entry,
        prefix: target.entry,
        studioTitle: "Design",
        maxBytes: this.maxBytes,
      });
      const source = await readStudioText({
        root,
        requested: selected,
        prefix: target.prefix,
        studioTitle: "Design history",
        maxBytes: this.maxBytes,
      });
      await writeStudioText({
        root,
        requested: target.entry,
        prefix: target.entry,
        studioTitle: "Design",
        maxBytes: this.maxBytes,
        content: source.content,
        baseUpdatedAt: current.updatedAt,
      });
      this.selectPath(target.selectionKey, "current");
    });
  }
```

</details>

**依据 4 · 源码核查**：[packages/studio-core/src/design-documents.ts:810-827](https://github.com/Devin-AXIS/deepseek-design/blob/85660cb3c5198de86efd5e4fa4ad9bd19cf4ea54/packages/studio-core/src/design-documents.ts#L810-L827)

design_open 恢复接线。

<details>
<summary>查看原文（18行）</summary>

```text
          const value = await documents.bind(
            workspace.path,
            session.id,
            path ?? current!.entry,
            true,
            !readOnly,
          );
          if (!readOnly && value.viewingVersion) {
            await resume(workspace.path, session.id);
            await documents.selectVersion(
              workspace.path,
              session.id,
              "current",
              value.entry,
            );
            return {
              ...(await documents.refresh(workspace.path, session.id))!,
            };
```

</details>

**依据 5 · 源码核查**：[packages/deepseek-design/src/index.ts:777-790](https://github.com/Devin-AXIS/deepseek-design/blob/85660cb3c5198de86efd5e4fa4ad9bd19cf4ea54/packages/deepseek-design/src/index.ts#L777-L790)

关闭时停止接单及排空处理。

<details>
<summary>查看原文（14行）</summary>

```text
        async () => {
          await Promise.all([...activeTurns.keys()].map(finishTurn));
          await runtime.documents.dispose();
          await runtime.history.dispose();
          await Promise.all([
            runtime.resources.dispose(),
            runtime.services.dispose(),
          ]);
        },
        () => {
          runtime.documents.stop();
          runtime.resources.stop();
          runtime.services.stop();
        },
```

</details>

#### 缺口

- 未测多进程修改与关停
  **影响**：不能保证写入已排空或恢复完整
  **进一步探讨**：用两个合成文档核对预览不写入、恢复前留当前稿及停用后文件仍可读

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 编辑器选区和标注如何进入会话？

**研究主题**：功能与机制、贡献与相对优势、缺陷与关键质疑

#### 完整回答

编辑器发送时保留指定 DSH 会话的服务引用，不必强制切走 Design 面板。纯文字走当前原生会话，标注由画布生成图片，和指令一起送入原生队列，不会因此改写源 HTML。界面只在无异常后清空输入和图层；异常可显示并保留本次输入。当前 HTML、修订、选择的历史及模板材料能从绑定进入会话动态上下文，减少重贴设计信息。队列接收只表明 DSH 收到了任务，不能证明模型识别正确或文件已修改。图像和上下文可能由实际配置的模型路线处理，发送前需要确认素材可用于该会话。

#### 证据与依据

**依据 1 · 源码核查**：[packages/studio-core/src/surface.tsx:295-305](https://github.com/Devin-AXIS/deepseek-design/blob/85660cb3c5198de86efd5e4fa4ad9bd19cf4ea54/packages/studio-core/src/surface.tsx#L295-L305)

保留当前会话并根据输入分派。

<details>
<summary>查看原文（11行）</summary>

```text
  const sendAi = async (sessionId: SessionId, prompt: string, image?: File) => {
    if (definition.id !== "deepseek-design") ctx.uiWorkspace.openSession(sessionId);
    await ctx.sessions.using(
      sessionId,
      { source: "controllerOperation" },
      async (reference) => {
        const binding = await reference.ready;
        if (image) await sendMarkupPrompt(binding.session, prompt, image); else await sendStudioPrompt(binding.ctx, prompt);
      },
    );
    return true;
```

</details>

**依据 2 · 源码核查**：[packages/studio-core/src/markup-prompt.ts:4-27](https://github.com/Devin-AXIS/deepseek-design/blob/85660cb3c5198de86efd5e4fa4ad9bd19cf4ea54/packages/studio-core/src/markup-prompt.ts#L4-L27)

PNG 与文字一起进入队列，回执失败上抛。

<details>
<summary>查看原文（24行）</summary>

```text
/** Send the instruction and PNG together; a rejected native admission remains a visible failure. */
export async function sendMarkupPrompt(
  session: Pick<SessionFace, "prompt">,
  text: string,
  image: File,
): Promise<void> {
  const bytes = new Uint8Array(await image.arrayBuffer());
  const chunks: string[] = [];
  for (let offset = 0; offset < bytes.length; offset += 8192)
    chunks.push(String.fromCharCode(...bytes.subarray(offset, offset + 8192)));
  const result = await session.prompt(
    [
      { type: "text", text },
      {
        type: "image",
        mediaType: "image/png",
        data: btoa(chunks.join("")),
        name: image.name,
      },
    ],
    "queue",
  );
  if (!result.ok) throw new Error(result.error.message);
}
```

</details>

**依据 3 · 源码核查**：[packages/studio-core/src/design-markup.tsx:363-378](https://github.com/Devin-AXIS/deepseek-design/blob/85660cb3c5198de86efd5e4fa4ad9bd19cf4ea54/packages/studio-core/src/design-markup.tsx#L363-L378)

失败保留、成功清理。

<details>
<summary>查看原文（16行）</summary>

```text
      await onSend(
        instruction.trim(),
        new File([blob], "design-markup.png", { type: "image/png" }),
      );
      setInstruction("");
      setHistory({ entries: [[]], index: 0 });
      setSelected(null);
      onClose();
    } catch (cause) {
      setError(
        cause instanceof Error ? cause.message : t("design.markup.send_error"),
      );
    } finally {
      sendingRef.current = false;
      setSending(false);
    }
```

</details>

**依据 4 · 源码核查**：[packages/studio-core/src/design-documents.ts:387-399](https://github.com/Devin-AXIS/deepseek-design/blob/85660cb3c5198de86efd5e4fa4ad9bd19cf4ea54/packages/studio-core/src/design-documents.ts#L387-L399)

文档、修订与模板材料。

<details>
<summary>查看原文（13行）</summary>

```text
  /** Cache-only context; file watchers perform all I/O outside Agent requests. */
  context(root: string, sessionId: string): string {
    const current = this.bindings.get(this.key(root, sessionId));
    return current
      ? `Design: ${JSON.stringify({ file: current.entry, output: "editable-html", revision: current.revision, ...(current.viewingVersion ? { view: current.viewingVersion } : {}), ...(current.tokens ? { tokens: current.tokens } : {}), ...(current.templateId ? { template: current.templateId } : {}), ...(this.templateContexts.has(`${root}\0${current.documentId}`) ? { templateSourceData: this.templateContexts.get(`${root}\0${current.documentId}`) } : {}) })}`
      : "";
  }
  activeEntry(root: string, sessionId: string): string | undefined {
    return this.bindings.get(this.key(root, sessionId))?.entry;
  }
  /** Serialize model edits with document activation and await admitted work on disposal. */
  withActiveDocument<T>(root: string, sessionId: string, action: (current: DesignDocument | undefined) => Promise<T>) {
    return this.queue(this.key(root, sessionId), async () => action(await this.read(root, sessionId)));
```

</details>

**依据 5 · 源码核查**：[packages/studio-core/src/design-documents.ts:690-703](https://github.com/Devin-AXIS/deepseek-design/blob/85660cb3c5198de86efd5e4fa4ad9bd19cf4ea54/packages/studio-core/src/design-documents.ts#L690-L703)

上下文和 Skill 指引注入。

<details>
<summary>查看原文（14行）</summary>

```text
  ctx.effect(() =>
    ctx.systemPrompt.context({
      name: "ipollo:design-document",
      order: 11000,
      interpolate: false,
      required: true,
      text: ({ agent }) => {
        const workspace = agent && workspaceOf(agent.session);
        const document = workspace && agent ? documents.context(workspace.path, agent.session.id) : "";
        return document && skillInstructions
          ? `${document}\n\nDesign Skill instructions (ipollowork-design):\n${skillInstructions}`
          : document;
      },
    }),
```

</details>

#### 缺口

- 没有模型请求或队列观测
  **影响**：不能确定理解率、流量目的地与产品节时
  **进一步探讨**：在已批准路线验证无敏标注的最终会话与文件结果

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 何时会发生内容外发和发布？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、效果与总成本

#### 完整回答

本地 HTML 编辑与公开发布相互独立。模型收到标注时走 DSH 会话，公开发布则由额外 storage 行为提交文件。共享服务可选接入 ipolloServices，只在有 publish 能力时走 iPolloWork 发布状态和文件路径，其他 storage 请求可落到设置好的供应商扩展。原生发布核查源列表包含入口，限制路径与文件类型、数量和累计字节，把符合条件的文件流交给外部绑定。允许的文件类型内也可能有用户没打算公开的内容，仍要确认发布对象。作者提出原 URL 更新及失败保留前版，但固定插件只包含外部绑定界面，未获独立服务的实现与验收，不能承诺原子切换、持续可访问、撤回或费用。

#### 证据与依据

**依据 1 · 源码核查**：[packages/studio-core/src/services.ts:157-166](https://github.com/Devin-AXIS/deepseek-design/blob/85660cb3c5198de86efd5e4fa4ad9bd19cf4ea54/packages/studio-core/src/services.ts#L157-L166)

服务为可选注入。

<details>
<summary>查看原文（10行）</summary>

```text
  constructor(
    private ctx: Context,
    private kind: "design" | "video",
    private options: ServiceConfig,
    private packageRoot: string,
  ) {
    ctx.inject(["ipolloServices"], scope => { const service:ServiceCenter=scope.get("ipolloServices");this.center=service;scope.effect(()=>()=>{if(this.center===service)this.center=undefined;}); });
    for (const reference of Object.values(options.serviceCredentials ?? {}))
      if (reference) validateStudioCredential(reference);
    ctx.effect(
```

</details>

**依据 2 · 源码核查**：[packages/studio-core/src/service-center.ts:7-16](https://github.com/Devin-AXIS/deepseek-design/blob/85660cb3c5198de86efd5e4fa4ad9bd19cf4ea54/packages/studio-core/src/service-center.ts#L7-L16)

绑定只定义发布能力与回执。

<details>
<summary>查看原文（10行）</summary>

```text
export interface ServiceBinding {
  /** A cloud binding never falls back to launching a browser on the host. */
  browser?(signal?:AbortSignal):Promise<BrowserLease>;
  publicationStatus?():Promise<boolean>;
  publicationInfo?(workspaceId:string,entry:string):Promise<{url:string|null}>;
  publish?(input:{workspaceId:string;entry:string;files:{path:string;bytes:number;open():ReadableStream<Uint8Array>}[]}):Promise<{url:string}>;
  official(provider:string,hasOwnKey?:boolean):Promise<boolean>;
  fetch(input:string|URL|Request,init?:RequestInit):Promise<Response>;
}
export interface ServiceCenter { bind(signal?:AbortSignal):Promise<ServiceBinding> }
```

</details>

**依据 3 · 源码核查**：[packages/studio-core/src/services.ts:464-480](https://github.com/Devin-AXIS/deepseek-design/blob/85660cb3c5198de86efd5e4fa4ad9bd19cf4ea54/packages/studio-core/src/services.ts#L464-L480)

依绑定走发布或存储扩展。

<details>
<summary>查看原文（17行）</summary>

```text
  private async dispatch(input: Call, binding?: ServiceBinding): Promise<unknown> {
    const { extensionId, action, args, context } = input;
    const scope = this.scope(context.workspaceId);
    if (extensionId === "storage" && binding?.publish) {
      if (action === "status") {
        const available=await binding.publicationStatus?.();
        if(!available)throw new StudioError("STUDIO_PUBLISH_UNAVAILABLE", "The publishing service is unavailable. Check the account connection.",503);
        const publication = typeof args.entryPath === "string" && binding.publicationInfo ? await binding.publicationInfo(context.workspaceId,args.entryPath) : undefined;
        return {ok:true,extensionId,action,result:{defaultProvider:"ipollowork",providers:["ipollowork"],publicationUrl:publication?.url},context};
      }
      if(action==="publish_workspace_files")return publishWorkspaceFiles(binding, workspaceRoot(this.ctx,context.workspaceId),context.workspaceId,args,this.options.maxLocalMediaBytes);
    }
    if (extensionId === "storage")
      return callStorageExtensionAction(
        scope.config,
        scope.authorization,
        action,
```

</details>

**依据 4 · 源码核查**：[packages/studio-core/src/publication.ts:24-78](https://github.com/Devin-AXIS/deepseek-design/blob/85660cb3c5198de86efd5e4fa4ad9bd19cf4ea54/packages/studio-core/src/publication.ts#L24-L78)

发布源检查及文件流。

<details>
<summary>查看原文（55行）</summary>

```text
  const value = z
    .object({
      entryPath: z.string(),
      sourcePaths: z.array(z.string()).min(1).max(100),
    })
    .strict()
    .parse(input);
  const entry = safeAssetPath(value.entryPath);
  const paths = [...new Set(value.sourcePaths.map(safeAssetPath))];
  if (!paths.includes(entry))
    throw new StudioError(
      "STUDIO_PUBLISH_ENTRY",
      "Select the entry page before publishing.",
    );
  const directory = await realpath(root);
  let total = 0;
  const files = [];
  for (const path of paths) {
    if (
      path.split("/").some((part) => part.startsWith(".")) ||
      !/\.(?:avif|css|gif|html?|ico|jpe?g|js|json|map|mjs|png|svg|webp|woff2?|ttf|otf|pdf|mp4|webm)$/i.test(
        path,
      )
    )
      throw new StudioError(
        "STUDIO_PUBLISH_FILE",
        "Only output documents and their assets can be published.",
      );
    const absolute = await realpath(resolve(directory, path));
    if (!inside(directory, absolute))
      throw new StudioError(
        "STUDIO_PUBLISH_PATH",
        "Published files must stay inside the workspace.",
        403,
      );
    const info = await stat(absolute);
    if (!info.isFile())
      throw new StudioError("STUDIO_PUBLISH_FILE", "Select a file to publish.");
    total += info.size;
    if (total > maxBytes)
      throw new StudioError(
        "STUDIO_PUBLISH_SIZE",
        "The selected publication exceeds the upload limit.",
        413,
      );
    files.push({
      path,
      bytes: info.size,
      open: () =>
        Readable.toWeb(
          createReadStream(absolute),
        ) as ReadableStream<Uint8Array>,
    });
  }
  const published = await binding.publish({ workspaceId, entry, files });
```

</details>

**依据 5 · 作者声明**：[packages/deepseek-design/README.md:25-29](https://github.com/Devin-AXIS/deepseek-design/blob/85660cb3c5198de86efd5e4fa4ad9bd19cf4ea54/packages/deepseek-design/README.md#L25-L29)

作者陈述同链接更新。

```text
Text documents use a Browse / Text switch. The Text view edits main headings, paragraphs, lists and table-cell text without formatting controls; headings retain their visual hierarchy, while navigation, footer, badges and decorative copy stay out of this view. Use `data-ipw-text="decoration"` for auxiliary copy or `data-ipw-text="content"` for an explicit content block; source tags, links, styles and scripts stay in the HTML. Add `<meta name="ipw-document-type" content="document">` to identify generated articles and reports; semantic `<article>` pages are detected automatically. Text blocks grow and shrink with their contents and recalculate their height when the editor width or loaded fonts change. The editor retains the reading size and complete text; webpage preview continues to follow the original HTML layout constraints. Saves use the existing revision checks.

Publishing a Design file again updates its existing public URL. A complete revision is staged before replacing the live file set, so a failed upload leaves the previous page available. The native iPolloWork publishing service requires its publication-update release.

Design does not bundle HyperFrames, video enhancement models, Transformers, ONNX, or Puppeteer. Video generation and rendering actions belong to Video Studio. Design keeps Playwright Core for HTML template screenshots; it does not download a browser during installation.
```

#### 缺口

- 没有服务端实际版号、撤回条款和计费
  **影响**：不能确定发布成功、失败恢复和退出
  **进一步探讨**：实际发布需另按授权用无敏项目核对文件范围和链接

<a id="research-q06"></a>

<a id="detail-section-16"></a>

### Q06 · 哪些团队有理由试用，怎样证伪节省返工？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

已有 DSH、经常改固定 HTML 演示模板且可先用副本的团队，可用同一页数、图片和短文本分别手改及用此插件写入。记录选区定位、逐页校对时间、文本溢出、模板改动及冲突的可恢复性。另试旧修订与新改动同时出现，以及预览旧版、明确恢复、禁用后的数据结果。假设是固定修订的文本槽位和原生面板可减少来回以及版式返工，若输出不可编辑、必需页面不保真或修订冲突无法定位，应停止并退回确认过的 HTML 或原有 PowerPoint 工具。首次需合适的宿主与模板备份，持续使用涉及模型消耗及人工校样，恢复另需空间和时间。未记录真实金额及工时。

#### 证据与依据

**依据 1 · 源码核查**：[packages/deepseek-design/package.json:7-14](https://github.com/Devin-AXIS/deepseek-design/blob/85660cb3c5198de86efd5e4fa4ad9bd19cf4ea54/packages/deepseek-design/package.json#L7-L14)

宿主与 Node 版本声明。

```text
  "engines": {
    "node": ">=24.9.0",
    "dsh": ">=0.2.2-rc.3 <0.2.3-0"
  },
  "exports": {
    ".": "./lib/index.js",
    "./client": "./lib/client.js",
    "./package.json": "./package.json"
```

**依据 2 · 源码核查**：[packages/studio-core/src/design-edit-text.ts:208-238](https://github.com/Devin-AXIS/deepseek-design/blob/85660cb3c5198de86efd5e4fa4ad9bd19cf4ea54/packages/studio-core/src/design-edit-text.ts#L208-L238)

可观察修订冲突和保存结果。

<details>
<summary>查看原文（31行）</summary>

```text
              let html = file.content;
              if (args.replacements) {
                if (!args.revision)
                  throw new StudioError(
                    "DESIGN_STALE_TEXT",
                    "Read design_edit_text and supply its revision before editing.",
                    409,
                  );
                html = replaceDesignText(
                  html,
                  args.revision,
                  args.replacements,
                );
                exec.signal.throwIfAborted();
                await writeStudioText({
                  root: workspace.path,
                  requested: current.entry,
                  prefix: current.entry,
                  studioTitle: "Design",
                  maxBytes: 20 * 1024 * 1024,
                  content: html,
                  baseUpdatedAt: file.updatedAt,
                });
                await documents.refresh(workspace.path, session.id);
              }
              const slots = designTextSlots(html);
              const page = slots.slice(args.offset, args.offset + args.limit);
              return {
                file: current.entry,
                revision: designTextRevision(html),
                total: slots.length,
```

</details>

**依据 3 · 源码核查**：[packages/studio-core/src/design-history.ts:323-355](https://github.com/Devin-AXIS/deepseek-design/blob/85660cb3c5198de86efd5e4fa4ad9bd19cf4ea54/packages/studio-core/src/design-history.ts#L323-L355)

可独立确认历史恢复。

<details>
<summary>查看原文（33行）</summary>

```text
  async resume(root: string, sessionId: string, entry?: string): Promise<void> {
    const target = await this.target(root, sessionId, entry);
    if (!target) return;
    await this.queue(target.key, async () => {
      const selected = this.selections.get(target.selectionKey) ?? "current";
      if (selected === "current") return;
      await this.captureTarget(root, target);
      const current = await readStudioText({
        root,
        requested: target.entry,
        prefix: target.entry,
        studioTitle: "Design",
        maxBytes: this.maxBytes,
      });
      const source = await readStudioText({
        root,
        requested: selected,
        prefix: target.prefix,
        studioTitle: "Design history",
        maxBytes: this.maxBytes,
      });
      await writeStudioText({
        root,
        requested: target.entry,
        prefix: target.entry,
        studioTitle: "Design",
        maxBytes: this.maxBytes,
        content: source.content,
        baseUpdatedAt: current.updatedAt,
      });
      this.selectPath(target.selectionKey, "current");
    });
  }
```

</details>

#### 缺口

- 没有真实使用对照和导出测量
  **影响**：只支持范围明确的试用
  **进一步探讨**：记录同一模板两条修改流程，并逐页核对同一交付要求

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
