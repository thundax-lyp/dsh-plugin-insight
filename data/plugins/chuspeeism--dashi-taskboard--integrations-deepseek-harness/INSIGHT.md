# DSH Codex Taskboard

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[7ac7601](https://github.com/chuspeeism/dashi-taskboard/tree/7ac760164be7737669f58017efe4b494f153393c/integrations/deepseek-harness)

<!-- BEGIN META -->
[![GitHub ★ 3,584](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3%2C584&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/chuspeeism/dashi-taskboard)
<!-- END META -->

> **功能**：在 DSH 侧栏打开正在运行的 Codex Taskboard 面板。

> **亮点**：为既有看板增加 DSH 内的入口并按当前 runtime 描述定位。[Q01](#research-q01)

> **主要限制**：跳转、iframe 显示以及实际 launcher 运行是不同验证点。[Q02](#research-q02)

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
  - [Q01 · 侧栏面板和看板进程如何分工？](#detail-section-11)
  - [Q02 · 面板在何时退化，宿主能知道什么？](#detail-section-12)
  - [Q03 · 什么试验能衡量查看任务的便利？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：日常在 DSH 和本机 Codex Taskboard 切换的人可从侧栏查看看板。[Q01](#research-q01)

直接在浏览器打开正在运行的看板。[Q03](#research-q03)

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

| 能力 | 用途 | 边界 |
| --- | --- | --- |
| 面板 | 查看已有任务 | 独立服务 |
| 路由 | 定位看板 | 依赖描述文件 |
| 刷新 | 重读 iframe | 不启动服务 |

**流程与依赖**

| 条件 | 是否需要 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| DSH Web 插槽 | 是 | 打开入口 | 找不到按钮 |
| 看板 runtime | 是 | 实际内容 | 503 或无法连接 |

| 阶段 | 动作 | 判据 |
| --- | --- | --- |
| 启动 | 用户打开既有看板 | 能从独立入口查看 |
| 面板 | 从侧栏打开并刷新 | 看到同一任务 |
| 退出 | 关闭面板 | 独立看板状态不被混淆 |

**效果与成本**

| 阶段 | 资源 | 人工 | 未知 |
| --- | --- | --- | --- |
| 首次 | 已有本机服务 | 核查定位 | 安装时长未测 |
| 持续 | 保留服务 | 处理重启 | 恢复时长未测 |
| 退出 | 原入口 | 关闭面板 | 无终止服务声明 |

| 效果 | 已有 | 待验 |
| --- | --- | --- |
| 访问 | 导航接线 | 真实打开 |
| 地址更新 | 每次读描述 | 重启与陈旧文件 |
| 退出 | 关闭 iframe | 服务状态 |

> **思考**：跳转、iframe 显示以及实际 launcher 运行是不同验证点。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：为既有看板增加 DSH 内的入口并按当前 runtime 描述定位。[Q01](#research-q01)

区分导航、路由、launcher、真实看板与浏览器策略。[Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

跳转、iframe 显示以及实际 launcher 运行是不同验证点。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

检查同一任务和服务重启再考虑保留侧栏；独立看板继续可用。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码证明挂载、导航和地址解析，未执行看板。

- 已检查：作者 README、包清单、源码路径 integrations/deepseek-harness/client.js、integrations/deepseek-harness/index.js、shared/codex-executable.mjs 及固定范围 inventory；组件：integrations/deepseek-harness。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 DSH 子包及同仓 launcher 变更对入口边界的影响。
- 下一步：只读静态检查与固定树对照。

**分析版本**

- **仓库**：[chuspeeism/dashi-taskboard](https://github.com/chuspeeism/dashi-taskboard)
- **版本号**：1.0.0（[固定提交 7ac7601](https://github.com/chuspeeism/dashi-taskboard/tree/7ac760164be7737669f58017efe4b494f153393c)）
- **版本日期**：2026-12-03（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

已有看板时嵌入能减少浏览器切换，若重启导致频繁失效则不成立。[Q03](#research-q03)

只读静态检查与固定树对照。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 2 | 207 | 193 | 0 | — |
| .md | source | 1 | 11 | — | — | 76 |

</details>

**活跃度**

[![Issue 未关闭 23](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=23&color=737b86&logo=github)](https://github.com/chuspeeism/dashi-taskboard/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 6](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=6&color=737b86&logo=github)](https://github.com/chuspeeism/dashi-taskboard/issues?q=is%3Aissue+created%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z) [![近30天关闭 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=3&color=737b86&logo=github)](https://github.com/chuspeeism/dashi-taskboard/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：DSH 侧栏能否稳定打开当前看板并清楚退出？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 侧栏面板和看板进程如何分工？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

已经在运行 Codex Taskboard 并常在 DSH 工作的人，可通过侧栏面板查看任务，而不用在两个浏览器窗口反复切换。子包提供导航、同宿主固定路由和 iframe；看板本身仍是单独服务。刷新用新 iframe key 重新读入口，关闭只收起界面，源码没有将 DSH 对话同步为看板任务的路径。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/deepseek-harness/client.js:89-112](https://github.com/chuspeeism/dashi-taskboard/blob/7ac760164be7737669f58017efe4b494f153393c/integrations/deepseek-harness/client.js#L89-L112)

刷新与 iframe 源

<details>
<summary>查看原文（24行）</summary>

```text
            "div",
            { className: "dsh-codex-taskboard-actions" },
            React.createElement(
              "button",
              {
                type: "button",
                className: "dsh-codex-taskboard-action",
                onClick: () => setGeneration((value) => value + 1),
              },
              "刷新",
            ),
            React.createElement(
              "button",
              { type: "button", className: "dsh-codex-taskboard-action", onClick: onClose },
              "关闭",
            ),
          ),
        ),
        React.createElement("iframe", {
          key: generation,
          className: "dsh-codex-taskboard-frame",
          src: `${ROUTE}?refresh=${generation}`,
          title: "Codex Taskboard",
        }),
```

</details>

**依据 2 · 源码核查**：[integrations/deepseek-harness/client.js:141-158](https://github.com/chuspeeism/dashi-taskboard/blob/7ac760164be7737669f58017efe4b494f153393c/integrations/deepseek-harness/client.js#L141-L158)

真实 sidebar 注册

<details>
<summary>查看原文（18行）</summary>

```text
    function apply(ctx) {
      ctx.effect(() => {
        const style = document.createElement("style");
        style.id = STYLE_ID;
        style.dataset.plugin = "dsh-codex-taskboard";
        style.textContent = CSS;
        document.head.appendChild(style);
        return () => style.remove();
      }, "codex-taskboard: styles");

      ctx.slots.inject("sidebar.footer.action", () => ctx.slots.register({
        name: "sidebar.footer.action",
        id: "codex-taskboard",
        order: 0,
      }, TaskboardEntry));
    }

    exports.apply = apply;
```

</details>

**依据 3 · 源码核查**：[integrations/deepseek-harness/index.js:22-42](https://github.com/chuspeeism/dashi-taskboard/blob/7ac760164be7737669f58017efe4b494f153393c/integrations/deepseek-harness/index.js#L22-L42)

Host 提供定位路由

<details>
<summary>查看原文（21行）</summary>

```text
export function apply(ctx) {
  ctx.effect(
    () => ctx.webServer.register({
      kind: "exact",
      path: ROUTE,
      handler: async (_request, response) => {
        try {
          response.writeHead(307, {
            location: await activeTaskboardUrl(),
            "cache-control": "no-store",
          });
          response.end();
        } catch {
          response.writeHead(503, {
            "content-type": "text/plain; charset=utf-8",
            "cache-control": "no-store",
          });
          response.end("Codex Taskboard is not running.");
        }
      },
    }),
```

</details>

#### 缺口

- 目标 DSH 与看板组合是否渲染。
  **影响**：侧栏存在不代表真实打开。
  **进一步探讨**：经现有看板创建一个可丢任务，核对同一任务。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 面板在何时退化，宿主能知道什么？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、工程质量与复用

#### 完整回答

Host 读取 launcher 写入的 runtime 文件，要求 v1 和 URL 字符串，再加来源参数、以 307 非缓存跳转。文件缺、解析或 URL 构造失败回 503；子包本身不验证目标进程存活或验证 iframe 的显示策略，所以陈旧文件仍可能产生可解析跳转。两次 Git 树比较仅发现根的 Codex 可执行文件定位等变化，子包字节一致，根修复不能算作 DSH 支持范围的增量。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/deepseek-harness/index.js:8-19](https://github.com/chuspeeism/dashi-taskboard/blob/7ac760164be7737669f58017efe4b494f153393c/integrations/deepseek-harness/index.js#L8-L19)

runtime 描述的读取和有限验证

<details>
<summary>查看原文（12行）</summary>

```text
const ROUTE = "/integrations/codex-taskboard";
const RUNTIME_FILE = process.env.CODEX_TASKBOARD_RUNTIME_FILE
  ?? path.join(os.homedir(), "Library/Application Support/Codex Taskboard/launcher-runtime.json");

async function activeTaskboardUrl() {
  const descriptor = JSON.parse(await readFile(RUNTIME_FILE, "utf8"));
  if (descriptor?.version !== 1 || typeof descriptor.url !== "string") {
    throw new Error("The active Codex Taskboard runtime is invalid");
  }
  const url = new URL(`${descriptor.url.replace(/\/$/, "")}/`);
  url.searchParams.set("host", "deepseek-harness");
  return url.href;
```

</details>

**依据 2 · 源码核查**：[integrations/deepseek-harness/index.js:22-44](https://github.com/chuspeeism/dashi-taskboard/blob/7ac760164be7737669f58017efe4b494f153393c/integrations/deepseek-harness/index.js#L22-L44)

307 与 503 闭环

<details>
<summary>查看原文（23行）</summary>

```text
export function apply(ctx) {
  ctx.effect(
    () => ctx.webServer.register({
      kind: "exact",
      path: ROUTE,
      handler: async (_request, response) => {
        try {
          response.writeHead(307, {
            location: await activeTaskboardUrl(),
            "cache-control": "no-store",
          });
          response.end();
        } catch {
          response.writeHead(503, {
            "content-type": "text/plain; charset=utf-8",
            "cache-control": "no-store",
          });
          response.end("Codex Taskboard is not running.");
        }
      },
    }),
    "codex-taskboard: active runtime route",
  );
```

</details>

**依据 3 · 源码核查**：[shared/codex-executable.mjs:68-98](https://github.com/chuspeeism/dashi-taskboard/blob/7ac760164be7737669f58017efe4b494f153393c/shared/codex-executable.mjs#L68-L98)

本仓库上游二进制解析，与 DSH route 是不同职责

<details>
<summary>查看原文（31行）</summary>

```text
export function resolveCodexExecutable({
  explicit = process.env.CODEX_EXECUTABLE,
  appPath,
  env = process.env,
  platform = process.platform,
  homeDirectory = os.homedir(),
} = {}) {
  if (typeof explicit === "string" && explicit.trim()) return explicit.trim();

  if (appPath) {
    const bundled = executableFile(codexExecutableInApp(appPath, platform));
    if (bundled) return bundled;
    if (platform === "darwin") {
      const deepBundled = executableFile(DARWIN_APP_BUNDLED_CLI_CANDIDATES(appPath)[1]);
      if (deepBundled) return deepBundled;
    }
  }

  const installedCli = executableOnPath(env, platform);
  if (installedCli) return installedCli;

  if (platform === "darwin") {
    for (const applicationDirectory of ["/Applications", path.join(homeDirectory, "Applications")]) {
      for (const applicationName of ["ChatGPT.app", "Codex.app"]) {
        const appPath = path.join(applicationDirectory, applicationName);
        for (const candidate of DARWIN_APP_BUNDLED_CLI_CANDIDATES(appPath)) {
          const bundled = executableFile(candidate);
          if (bundled) return bundled;
        }
      }
    }
```

</details>

#### 缺口

- 真实新旧 launcher、嵌入策略与平台覆盖未测。
  **影响**：故障时可能要单独定位看板，而非反复刷新 DSH。
  **进一步探讨**：对照运行中、退出后、重启换地址三个阶段。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 什么试验能衡量查看任务的便利？

**研究主题**：效果与总成本、新假设与验证、采用判断

#### 完整回答

同一位已安装看板的用户用独立窗口与 DSH 面板分别查看三项任务，记录到达时间、同状态更新和退出行为。假设嵌入可少切换且任务一致；若 iframe 被阻止或重启后地址不可恢复，退回独立看板。配套服务已有时接入资源较轻，但当前没有实际恢复和跨平台证据。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/deepseek-harness/client.js:89-112](https://github.com/chuspeeism/dashi-taskboard/blob/7ac760164be7737669f58017efe4b494f153393c/integrations/deepseek-harness/client.js#L89-L112)

可测试刷新、关闭

<details>
<summary>查看原文（24行）</summary>

```text
            "div",
            { className: "dsh-codex-taskboard-actions" },
            React.createElement(
              "button",
              {
                type: "button",
                className: "dsh-codex-taskboard-action",
                onClick: () => setGeneration((value) => value + 1),
              },
              "刷新",
            ),
            React.createElement(
              "button",
              { type: "button", className: "dsh-codex-taskboard-action", onClick: onClose },
              "关闭",
            ),
          ),
        ),
        React.createElement("iframe", {
          key: generation,
          className: "dsh-codex-taskboard-frame",
          src: `${ROUTE}?refresh=${generation}`,
          title: "Codex Taskboard",
        }),
```

</details>

**依据 2 · 源码核查**：[integrations/deepseek-harness/index.js:22-42](https://github.com/chuspeeism/dashi-taskboard/blob/7ac760164be7737669f58017efe4b494f153393c/integrations/deepseek-harness/index.js#L22-L42)

可观测服务缺失

<details>
<summary>查看原文（21行）</summary>

```text
export function apply(ctx) {
  ctx.effect(
    () => ctx.webServer.register({
      kind: "exact",
      path: ROUTE,
      handler: async (_request, response) => {
        try {
          response.writeHead(307, {
            location: await activeTaskboardUrl(),
            "cache-control": "no-store",
          });
          response.end();
        } catch {
          response.writeHead(503, {
            "content-type": "text/plain; charset=utf-8",
            "cache-control": "no-store",
          });
          response.end("Codex Taskboard is not running.");
        }
      },
    }),
```

</details>

#### 缺口

- 真实任务时效和退出开销未测。
  **影响**：限定已有看板的人试验。
  **进一步探讨**：对照两种入口查看同一可丢任务的三条更新。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
