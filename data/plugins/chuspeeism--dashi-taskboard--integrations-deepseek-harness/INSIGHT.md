# DSH Codex Taskboard Integration

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[74ef777](https://github.com/chuspeeism/dashi-taskboard/tree/74ef777fb5975371814e60d2345f15332fdface5/integrations/deepseek-harness)

<!-- BEGIN META -->
[![GitHub ★ 3,546](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3%2C546&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/chuspeeism/dashi-taskboard)
<!-- END META -->

> **功能**：在 DSH 侧栏打开已运行的 Taskboard，通过运行描述符选择当前实例。

> **亮点**：[Q01](#research-q01) 会话侧栏和动态目标解析。

> **主要限制**：[Q02](#research-q02) 目标可达和 iframe 策略如何分别核？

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
  - [Q01 · 在 DSH 工作中，子包给看板使用者怎样的入口？](#detail-section-11)
  - [Q02 · 为什么动态地址与实际嵌入仍须分别核对？](#detail-section-12)
  - [Q03 · 采用时以什么证据验实际价值和退出？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 日常在 DSH 中回看既有看板任务。

在独立浏览器打开同一看板。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 打开看板 | 查看任务 | 要求有效实例及允许嵌入 |
| 刷新 | 重新解析地址 | 外链由宿主环境决定 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 侧栏及 Web Server | 是 | 装配宿主入口 | 独立页面 |
| 已有 Taskboard 与描述符 | 是 | 读取当前实例 | 显示 503 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 核实例 | 在两个入口查同一条测试任务 | 视图一致 |
| 退出 | 关闭面板回独立网页 | 继续原会话 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 已有进程和浏览器 | 核对路径、实例和嵌入 | 无实测 |
| 退出 | 独立看板仍需维护 | 检查显示及外链 | 宿主版本待验 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 入口 | 侧栏集成 | 实际切换时间 |
| 地址 | 动态重定向 | 真实嵌入可靠性 |

> **思考**：[Q02](#research-q02) 目标可达和 iframe 策略如何分别核？

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 会话侧栏和动态目标解析。

子包读端、父仓写端、浏览器嵌入分别核对。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 目标可达和 iframe 策略如何分别核？

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 同机已存在看板时观察。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查，嵌入、下载和退出未验。

- 已检查：作者 README、包清单、源码路径 integrations/deepseek-harness/client.js、integrations/deepseek-harness/index.js、integrations/deepseek-harness/package.json、scripts/codex-injector.mjs 及固定范围 inventory；组件：integrations/deepseek-harness。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅独立子包与动态地址直接依赖。
- 下一步：仅固定源码静读。

**分析版本**

- **仓库**：[chuspeeism/dashi-taskboard](https://github.com/chuspeeism/dashi-taskboard)
- **版本号**：1.0.0（[固定提交 74ef777](https://github.com/chuspeeism/dashi-taskboard/tree/74ef777fb5975371814e60d2345f15332fdface5)）
- **版本日期**：2026-11-27（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 区分描述符与嵌入失败可能减少定位时间。

仅固定源码静读。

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

[![Issue 未关闭 21](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=21&color=737b86&logo=github)](https://github.com/chuspeeism/dashi-taskboard/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=3&color=737b86&logo=github)](https://github.com/chuspeeism/dashi-taskboard/issues?q=is%3Aissue+created%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z) [![近30天关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/chuspeeism/dashi-taskboard/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：固定目录对照旧正式 bdf7698f6c3f3737a65377814dbb9db7ce81ea38 Q01–Q04 与 74ef777fb5975371814e60d2345f15332fdface5。两次固定提交的子包树内容一致，检查共享启动描述符及现行显示边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 在 DSH 工作中，子包给看板使用者怎样的入口？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

同机已有看板的人可从 DSH 左侧栏拉起 iframe 并查看原看板，打开时由宿主读运行描述符转向当前地址。相较浏览器固定收藏，它少切换页面并在地址变化时重新解析；任务数据和任务操作仍属独立看板。父仓库外部变化不归本子包能力。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/deepseek-harness/package.json:6-26](https://github.com/chuspeeism/dashi-taskboard/blob/74ef777fb5975371814e60d2345f15332fdface5/integrations/deepseek-harness/package.json#L6-L26)

独立宿主与浏览器入口

<details>
<summary>查看原文（21行）</summary>

```text
  "main": "./index.js",
  "exports": {
    ".": "./index.js",
    "./client": "./client.js",
    "./package.json": "./package.json"
  },
  "files": [
    "index.js",
    "client.js",
    "cordis.patch.yml"
  ],
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "inject": [
        "@deepseek-ai/dsh-client-ui-sidebar"
      ]
    }
```

</details>

**依据 2 · 源码核查**：[integrations/deepseek-harness/client.js:141-155](https://github.com/chuspeeism/dashi-taskboard/blob/74ef777fb5975371814e60d2345f15332fdface5/integrations/deepseek-harness/client.js#L141-L155)

注册侧栏入口及移除样式

<details>
<summary>查看原文（15行）</summary>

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
```

</details>

**依据 3 · 源码核查**：[integrations/deepseek-harness/client.js:102-112](https://github.com/chuspeeism/dashi-taskboard/blob/74ef777fb5975371814e60d2345f15332fdface5/integrations/deepseek-harness/client.js#L102-L112)

按代重载 iframe

<details>
<summary>查看原文（11行）</summary>

```text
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

**依据 4 · 源码核查**：[integrations/deepseek-harness/index.js:12-43](https://github.com/chuspeeism/dashi-taskboard/blob/74ef777fb5975371814e60d2345f15332fdface5/integrations/deepseek-harness/index.js#L12-L43)

动态读描述符与重定向

<details>
<summary>查看原文（32行）</summary>

```text
async function activeTaskboardUrl() {
  const descriptor = JSON.parse(await readFile(RUNTIME_FILE, "utf8"));
  if (descriptor?.version !== 1 || typeof descriptor.url !== "string") {
    throw new Error("The active Codex Taskboard runtime is invalid");
  }
  const url = new URL(`${descriptor.url.replace(/\/$/, "")}/`);
  url.searchParams.set("host", "deepseek-harness");
  return url.href;
}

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
```

</details>

#### 缺口

- 无真实浏览器加载和旧任务核对
  **影响**：不能把跳转理解为完成任务
  **进一步探讨**：用同机公开样本对照独立和嵌入页面

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 为什么动态地址与实际嵌入仍须分别核对？

**研究主题**：工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

启动器以版本、进程和地址写私有描述符，读端只核版本、地址类型与可解析性便做跳转，未证目标仍在运行或允许嵌入。读文件异常统一 503，已跳转后加载失败依浏览器。旧稿定位的外链父窗口处理仍不在固定子包，布局也依赖宿主中心区，外链和视窗受阻时回独立看板。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/deepseek-harness/index.js:12-43](https://github.com/chuspeeism/dashi-taskboard/blob/74ef777fb5975371814e60d2345f15332fdface5/integrations/deepseek-harness/index.js#L12-L43)

动态读描述符与重定向

<details>
<summary>查看原文（32行）</summary>

```text
async function activeTaskboardUrl() {
  const descriptor = JSON.parse(await readFile(RUNTIME_FILE, "utf8"));
  if (descriptor?.version !== 1 || typeof descriptor.url !== "string") {
    throw new Error("The active Codex Taskboard runtime is invalid");
  }
  const url = new URL(`${descriptor.url.replace(/\/$/, "")}/`);
  url.searchParams.set("host", "deepseek-harness");
  return url.href;
}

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
```

</details>

**依据 2 · 源码核查**：[integrations/deepseek-harness/client.js:102-112](https://github.com/chuspeeism/dashi-taskboard/blob/74ef777fb5975371814e60d2345f15332fdface5/integrations/deepseek-harness/client.js#L102-L112)

按代重载 iframe

<details>
<summary>查看原文（11行）</summary>

```text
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

**依据 3 · 源码核查**：[integrations/deepseek-harness/client.js:22-49](https://github.com/chuspeeism/dashi-taskboard/blob/74ef777fb5975371814e60d2345f15332fdface5/integrations/deepseek-harness/client.js#L22-L49)

寻找中心区布局

<details>
<summary>查看原文（28行）</summary>

```text
.dsh-codex-taskboard-frame{flex:1;min-height:0;border:0;background:#fff}
`;

    function centerColumnBox() {
      for (const element of document.querySelectorAll("*")) {
        for (const className of element.classList) {
          if (!className.endsWith("_centerCol")) continue;
          const rect = element.getBoundingClientRect();
          return {
            left: rect.left,
            top: rect.top,
            right: window.innerWidth - rect.right,
            bottom: window.innerHeight - rect.bottom,
          };
        }
      }
      return { left: 0, top: 0, right: 0, bottom: 0 };
    }

    function useCenterColumnBox() {
      const [box, setBox] = useState(centerColumnBox);
      useEffect(() => {
        const measure = () => setBox(centerColumnBox());
        const observer = new ResizeObserver(measure);
        const column = [...document.querySelectorAll("*")].find((element) =>
          [...element.classList].some((className) => className.endsWith("_centerCol")),
        );
        if (column) observer.observe(column);
```

</details>

**依据 4 · 源码核查**：[scripts/codex-injector.mjs:280-300](https://github.com/chuspeeism/dashi-taskboard/blob/74ef777fb5975371814e60d2345f15332fdface5/scripts/codex-injector.mjs#L280-L300)

上游描述符写入和幂等清理

<details>
<summary>查看原文（21行）</summary>

```text
  if (!taskboardRuntimeFile) return;
  const temporaryPath = `${taskboardRuntimeFile}.${process.pid}.tmp`;
  await mkdir(path.dirname(taskboardRuntimeFile), { recursive: true });
  await writeFile(
    temporaryPath,
    `${JSON.stringify({ version: 1, pid: process.pid, url: taskboardBaseUrl })}\n`,
    { mode: 0o600 },
  );
  await chmod(temporaryPath, 0o600);
  await rename(temporaryPath, taskboardRuntimeFile);
  await chmod(taskboardRuntimeFile, 0o600);
}

async function removeTaskboardRuntime() {
  if (!taskboardRuntimeFile) return;
  try {
    const descriptor = JSON.parse(await readFile(taskboardRuntimeFile, "utf8"));
    if (descriptor.pid === process.pid && descriptor.url === taskboardBaseUrl) {
      await unlink(taskboardRuntimeFile);
    }
  } catch (error) {
```

</details>

#### 缺口

- 没有验证实际平台、外链或进程退出
  **影响**：描述符存在与结果正确可能不一致
  **进一步探讨**：分别观察描述符、重定向、浏览器和外链

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 采用时以什么证据验实际价值和退出？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

已有同机看板且经常随 DSH 查看任务的用户可比较同一测试任务。相较独立固定地址，它在会话侧栏打开并动态解析实例。若 503、空白、错实例或外链不工作，关闭插件面板并回独立页面，记录失败发生在哪一层。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/deepseek-harness/index.js:12-43](https://github.com/chuspeeism/dashi-taskboard/blob/74ef777fb5975371814e60d2345f15332fdface5/integrations/deepseek-harness/index.js#L12-L43)

动态读描述符与重定向

<details>
<summary>查看原文（32行）</summary>

```text
async function activeTaskboardUrl() {
  const descriptor = JSON.parse(await readFile(RUNTIME_FILE, "utf8"));
  if (descriptor?.version !== 1 || typeof descriptor.url !== "string") {
    throw new Error("The active Codex Taskboard runtime is invalid");
  }
  const url = new URL(`${descriptor.url.replace(/\/$/, "")}/`);
  url.searchParams.set("host", "deepseek-harness");
  return url.href;
}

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
```

</details>

**依据 2 · 源码核查**：[integrations/deepseek-harness/client.js:141-155](https://github.com/chuspeeism/dashi-taskboard/blob/74ef777fb5975371814e60d2345f15332fdface5/integrations/deepseek-harness/client.js#L141-L155)

注册侧栏入口及移除样式

<details>
<summary>查看原文（15行）</summary>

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
```

</details>

**依据 3 · 源码核查**：[integrations/deepseek-harness/client.js:102-112](https://github.com/chuspeeism/dashi-taskboard/blob/74ef777fb5975371814e60d2345f15332fdface5/integrations/deepseek-harness/client.js#L102-L112)

按代重载 iframe

<details>
<summary>查看原文（11行）</summary>

```text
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

**依据 4 · 源码核查**：[scripts/codex-injector.mjs:280-300](https://github.com/chuspeeism/dashi-taskboard/blob/74ef777fb5975371814e60d2345f15332fdface5/scripts/codex-injector.mjs#L280-L300)

上游描述符写入和幂等清理

<details>
<summary>查看原文（21行）</summary>

```text
  if (!taskboardRuntimeFile) return;
  const temporaryPath = `${taskboardRuntimeFile}.${process.pid}.tmp`;
  await mkdir(path.dirname(taskboardRuntimeFile), { recursive: true });
  await writeFile(
    temporaryPath,
    `${JSON.stringify({ version: 1, pid: process.pid, url: taskboardBaseUrl })}\n`,
    { mode: 0o600 },
  );
  await chmod(temporaryPath, 0o600);
  await rename(temporaryPath, taskboardRuntimeFile);
  await chmod(taskboardRuntimeFile, 0o600);
}

async function removeTaskboardRuntime() {
  if (!taskboardRuntimeFile) return;
  try {
    const descriptor = JSON.parse(await readFile(taskboardRuntimeFile, "utf8"));
    if (descriptor.pid === process.pid && descriptor.url === taskboardBaseUrl) {
      await unlink(taskboardRuntimeFile);
    }
  } catch (error) {
```

</details>

#### 缺口

- 真实耗时、宿主兼容和退出未验
  **影响**：无法量化节时收益
  **进一步探讨**：看板重启后查同一任务和来源

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
