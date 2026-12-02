# DSH REA Integration

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[82a13e5](https://github.com/czcdr/dsh-plugin-rea/tree/82a13e5cdb29685cd518a964f7552685a5c9e331)

<!-- BEGIN META -->
[![GitHub ★ 93](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=93&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/czcdr/dsh-plugin-rea) [![npm 30d 8,758](https://img.shields.io/static/v1?label=npm+30d&message=8%2C758&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-rea) [![最新发布 2026-11-13](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-13&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-rea)
<!-- END META -->

> **功能**：将授权使用的 REA 分析服务以 MCP 接到 DSH，并提供机器本地状态信息。

> **亮点**：[Q01](#research-q01) 在宿主连接已授权的工具。

> **主要限制**：[Q02](#research-q02) 实际引擎、启动方式和任务结果会不会不一致？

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
  - [Q01 · 插件把哪些授权分析环节带进 DSH？](#detail-section-11)
  - [Q02 · 供应环境成功能证明引擎支持实际任务吗？](#detail-section-12)
  - [Q03 · 怎样试用，何时回独立环境？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 在会话中复核已获授权的现有分析材料。

独立 REA 环境与手工给会话证据。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 接线 | 让宿主见 REA 工具 | 实际环境需验 |
| 诊断 | 检查运行状态 | 不代替任务证据 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH MCP 与 REA 环境 | 是 | 工具接入 | 单独使用原环境 |
| 授权样本 | 是 | 任务验收 | 停止试用 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 对照 | 用独立环境和接入读取相同的授权资料 | 实际证据一致 |
| 退出 | 停用并恢复原独立环境 | 记录版本和诊断 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 依赖和磁盘 | 核环境和任务 | 未测 |
| 维护 | 多个版本与引擎 | 更新及回退 | 耗时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 接入 | 真实 MCP 装配 | 日常节时 |
| 诊断 | 探针和独立 smoke | 目标就绪 |

> **思考**：[Q02](#research-q02) 实际引擎、启动方式和任务结果会不会不一致？

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 在宿主连接已授权的工具。

版本、诊断与运行选择按来源区分。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 实际引擎、启动方式和任务结果会不会不一致？

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 只观察已授权的隔离环境。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查，真实环境和分析验收未运行。

- 已检查：作者 README、包清单、源码路径 bin/rea-shim.mjs、client.js、cordis.patch.yml、index.mjs、package.json、scripts/setup.mjs 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定插件的防御性与正常授权工作。
- 下一步：仅固定源码静读。

**分析版本**

- **仓库**：[czcdr/dsh-plugin-rea](https://github.com/czcdr/dsh-plugin-rea)
- **版本号**：2.0.18（[固定提交 82a13e5](https://github.com/czcdr/dsh-plugin-rea/tree/82a13e5cdb29685cd518a964f7552685a5c9e331)）
- **版本日期**：2026-11-13（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 逐任务记录就绪与版本可降低误判。

仅固定源码静读。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 9 | 6410 | 3931 | 2160 | — |
| .md | source | 9 | 3780 | — | — | 58045 |
| .js | source | 1 | 400 | 342 | 27 | — |
| .mjs | test | 4 | 4012 | 3023 | 690 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-02），可前往 [GitHub Issues](https://github.com/czcdr/dsh-plugin-rea/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：正式旧 e27a3e8ac43da973816c99c5939824a7300f75cf Q01–Q04 对照固定 82a13e5cdb29685cd518a964f7552685a5c9e331，核对源证据、供给和任务级兼容。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 插件把哪些授权分析环节带进 DSH？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

配置由 DSH MCP 客户端连接独立 REA，引擎负责实际分析。相较切换独立程序，插件把宿主工具与机器本地环境接线集中。新版仅改组件供给部分，不能由 UI 状态推断分析的准确率。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:57-69](https://github.com/czcdr/dsh-plugin-rea/blob/82a13e5cdb29685cd518a964f7552685a5c9e331/package.json#L57-L69)

根 DSH 补丁和 Web 依赖

<details>
<summary>查看原文（13行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "inject": [
        "@deepseek-ai/dsh-client-connection",
        "@deepseek-ai/dsh-client-runtime",
        "@deepseek-ai/dsh-client-locale",
        "@deepseek-ai/dsh-client-ui-slots"
      ]
    }
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:35-42](https://github.com/czcdr/dsh-plugin-rea/blob/82a13e5cdb29685cd518a964f7552685a5c9e331/cordis.patch.yml#L35-L42)

实际装配 REA MCP 客户端

```text
- insert:
    - id: mcp-rea
      name: '@deepseek-ai/dsh-mcp-client'
      config:
        serverName: rea
        transport: stdio
        command: !!js process.execPath
        args:
```

**依据 3 · 源码核查**：[index.mjs:98-108](https://github.com/czcdr/dsh-plugin-rea/blob/82a13e5cdb29685cd518a964f7552685a5c9e331/index.mjs#L98-L108)

宿主指南入口

<details>
<summary>查看原文（11行）</summary>

```text
export function apply(ctx) {
  if (!ctx) return
  if (typeof ctx.inject === 'function') {
    try {
      ctx.inject(['webServer'], (host) => mountGuideRoute(host))
      return
    } catch {
      /* fall through to the direct check */
    }
  }
  if (ctx.webServer) mountGuideRoute(ctx)
```

</details>

**依据 4 · 源码核查**：[client.js:384-397](https://github.com/czcdr/dsh-plugin-rea/blob/82a13e5cdb29685cd518a964f7552685a5c9e331/client.js#L384-L397)

Web 安装提示装配

<details>
<summary>查看原文（14行）</summary>

```text
    function apply(ctx) {
      if (!ctx || !ctx.slots || typeof ctx.slots.register !== "function") return;
      const mount = () =>
        ctx.slots.register(
          { name: "shell.overlay", id: "rea-setup-guide", order: 70 },
          () => h(Guide),
        );
      if (typeof ctx.slots.inject === "function") ctx.slots.inject("shell.overlay", mount);
      else mount();
    }

    exports.name = name;
    exports.inject = inject;
    exports.apply = apply;
```

</details>

**依据 5 · 源码核查**：[scripts/setup.mjs:63-77](https://github.com/czcdr/dsh-plugin-rea/blob/82a13e5cdb29685cd518a964f7552685a5c9e331/scripts/setup.mjs#L63-L77)

新增规范化识别镜像路径

<details>
<summary>查看原文（15行）</summary>

```text
function canonicalPath(value) {
  const resolved = path.resolve(value);
  try {
    return realpathSync(resolved);
  } catch {
    // A path that does not exist yet (the bundle root on a first run) has no real
    // path to compare; the resolved spelling is still the best answer available.
    return resolved;
  }
}

/** Windows treats two spellings of one path as equal; the mirror checks must too. */
function samePath(left, right) {
  const a = canonicalPath(left);
  const b = canonicalPath(right);
```

</details>

#### 缺口

- 无真实授权样本和引擎结果
  **影响**：端到端语义未验
  **进一步探讨**：在隔离环境核同一授权、已知样本的定位结果

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 供应环境成功能证明引擎支持实际任务吗？

**研究主题**：工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

供给更准确识别符号链接的同一安装路径，本机依赖重建使用随包 Node。实际启动仍依据 shim 选择 bundle 或系统。版本探针能报告状态，JSON 可读也能含未满足项目；独立的 Ghidra smoke 可跳过、只覆盖随附小样本，因此仍须为目标引擎和授权样本单独验收。

#### 证据与依据

**依据 1 · 源码核查**：[scripts/setup.mjs:63-77](https://github.com/czcdr/dsh-plugin-rea/blob/82a13e5cdb29685cd518a964f7552685a5c9e331/scripts/setup.mjs#L63-L77)

新增规范化识别镜像路径

<details>
<summary>查看原文（15行）</summary>

```text
function canonicalPath(value) {
  const resolved = path.resolve(value);
  try {
    return realpathSync(resolved);
  } catch {
    // A path that does not exist yet (the bundle root on a first run) has no real
    // path to compare; the resolved spelling is still the best answer available.
    return resolved;
  }
}

/** Windows treats two spellings of one path as equal; the mirror checks must too. */
function samePath(left, right) {
  const a = canonicalPath(left);
  const b = canonicalPath(right);
```

</details>

**依据 2 · 源码核查**：[scripts/setup.mjs:2017-2029](https://github.com/czcdr/dsh-plugin-rea/blob/82a13e5cdb29685cd518a964f7552685a5c9e331/scripts/setup.mjs#L2017-L2029)

本机依赖重建使用随包 runtime

<details>
<summary>查看原文（13行）</summary>

```text
  const rebuild = spawnSync(
    nodeRuntime,
    [npmCli, "rebuild", "frida", "--prefix", installRoot, "--loglevel", "error"],
    {
      cwd: installRoot,
      encoding: "utf8",
      timeout: 1800000,
      env: { ...process.env, PATH: `${path.dirname(nodeRuntime)}${path.delimiter}${process.env.PATH ?? ""}` },
    },
  );

  // 2) Hash the result BEFORE importing it too — a rebuild can produce a binding
  //    that is present, loadable, and not the one this build was measured with.
```

</details>

**依据 3 · 源码核查**：[bin/rea-shim.mjs:1230-1239](https://github.com/czcdr/dsh-plugin-rea/blob/82a13e5cdb29685cd518a964f7552685a5c9e331/bin/rea-shim.mjs#L1230-L1239)

选择实际运行环境

<details>
<summary>查看原文（10行）</summary>

```text
  const bundleRea = loaded.ok ? resolveRea(loaded.config, root) : null;
  const bundleUsable = loaded.ok && bundleRea !== null && bundleRea.ok === true;
  const bundleVersion = bundleUsable ? (loaded.config.versions?.reaAgents ?? null) : null;
  const launch = await resolveLaunch({ root, bundleVersion, bundleProvisioned: loaded.ok, bundleUsable });
  if (launch.invalid !== null) {
    process.stderr.write(
      `rea-shim: REA_BUNDLE_LAUNCH="${launch.invalid}" is not one of ${LAUNCH_MODES.join("/")}; using auto.\n`,
    );
  }
  // Upstream can add a second row for the same serverName; the shim cannot stop
```

</details>

**依据 4 · 源码核查**：[scripts/setup.mjs:2790-2812](https://github.com/czcdr/dsh-plugin-rea/blob/82a13e5cdb29685cd518a964f7552685a5c9e331/scripts/setup.mjs#L2790-L2812)

doctor 的报告和诊断范围

<details>
<summary>查看原文（23行）</summary>

```text
    const doctor = spawnSync(nodePath, [reaEntry, "doctor", "--json"], { encoding: "utf8", timeout: 300000, env: reaEnv });
    const stdout = doctor.stdout ?? "";
    let parsed = null;
    try {
      parsed = JSON.parse(stdout);
    } catch {
      parsed = null;
    }
    if (parsed) {
      const unmet = (parsed.checks ?? []).filter((check) => !check.ok);
      const tools = parsed.identity?.catalog?.counts?.mcp_tools ?? "?";
      step("probe", "ok", `cli=${parsed.identity?.cli_package_version ?? "?"} healthy=${parsed.healthy} tools=${tools} unmet=${unmet.length}`);
      for (const check of unmet) log(`       unmet: ${check.name} — ${check.remediation ?? check.detail ?? ""}`);
    } else {
      step(
        "probe",
        "FAIL",
        `rea doctor produced no JSON (exit ${doctor.status}): ${`${stdout}${doctor.stderr ?? ""}`.trim().slice(0, 200)}`,
      );
    }
  } else {
    step("probe", "FAIL", "vendored REA CLI is missing; the MCP row will report unprovisioned");
  }
```

</details>

**依据 5 · 源码核查**：[scripts/setup.mjs:2828-2843](https://github.com/czcdr/dsh-plugin-rea/blob/82a13e5cdb29685cd518a964f7552685a5c9e331/scripts/setup.mjs#L2828-L2843)

可跳过的样本 smoke

<details>
<summary>查看原文（16行）</summary>

```text
  if (options.skipSmoke) {
    step("smoke", "skip", "disabled by --skip-smoke");
  } else if (!existsSync(reaEntry)) {
    step("smoke", "skip", "no vendored REA CLI to drive");
  } else if (!paths.ghidra || !paths.jdk) {
    step("smoke", "skip", "this run resolved no ghidra + jdk pair");
  } else {
    const smokeInput = path.join(paths.jdk, "bin", `java${EXE}`);
    if (!existsSync(smokeInput)) {
      step("smoke", "skip", `no small input at ${smokeInput}`);
    } else {
      const startedAt = Date.now();
      const smoke = spawnSync(nodePath, [reaEntry, "analyze", smokeInput, "--json"], {
        encoding: "utf8",
        timeout: 600000,
        env: reaEnv,
```

</details>

#### 缺口

- 无平台实际供给、引擎和恢复验证
  **影响**：无法保证任务级就绪
  **进一步探讨**：读启动诊断并对照受控样本

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样试用，何时回独立环境？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

拥有授权样本和现成隔离 REA 环境的人可观察 DSH 的工具接线。相较手工切换，会话内可调用并见状态，实际环境仍可能与插件版本不同。若运行模式不明、引擎不符或模型无法定位可查依据，停用回已有受控环境。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:35-42](https://github.com/czcdr/dsh-plugin-rea/blob/82a13e5cdb29685cd518a964f7552685a5c9e331/cordis.patch.yml#L35-L42)

实际装配 REA MCP 客户端

```text
- insert:
    - id: mcp-rea
      name: '@deepseek-ai/dsh-mcp-client'
      config:
        serverName: rea
        transport: stdio
        command: !!js process.execPath
        args:
```

**依据 2 · 源码核查**：[bin/rea-shim.mjs:1230-1239](https://github.com/czcdr/dsh-plugin-rea/blob/82a13e5cdb29685cd518a964f7552685a5c9e331/bin/rea-shim.mjs#L1230-L1239)

选择实际运行环境

<details>
<summary>查看原文（10行）</summary>

```text
  const bundleRea = loaded.ok ? resolveRea(loaded.config, root) : null;
  const bundleUsable = loaded.ok && bundleRea !== null && bundleRea.ok === true;
  const bundleVersion = bundleUsable ? (loaded.config.versions?.reaAgents ?? null) : null;
  const launch = await resolveLaunch({ root, bundleVersion, bundleProvisioned: loaded.ok, bundleUsable });
  if (launch.invalid !== null) {
    process.stderr.write(
      `rea-shim: REA_BUNDLE_LAUNCH="${launch.invalid}" is not one of ${LAUNCH_MODES.join("/")}; using auto.\n`,
    );
  }
  // Upstream can add a second row for the same serverName; the shim cannot stop
```

</details>

**依据 3 · 源码核查**：[scripts/setup.mjs:2790-2812](https://github.com/czcdr/dsh-plugin-rea/blob/82a13e5cdb29685cd518a964f7552685a5c9e331/scripts/setup.mjs#L2790-L2812)

doctor 的报告和诊断范围

<details>
<summary>查看原文（23行）</summary>

```text
    const doctor = spawnSync(nodePath, [reaEntry, "doctor", "--json"], { encoding: "utf8", timeout: 300000, env: reaEnv });
    const stdout = doctor.stdout ?? "";
    let parsed = null;
    try {
      parsed = JSON.parse(stdout);
    } catch {
      parsed = null;
    }
    if (parsed) {
      const unmet = (parsed.checks ?? []).filter((check) => !check.ok);
      const tools = parsed.identity?.catalog?.counts?.mcp_tools ?? "?";
      step("probe", "ok", `cli=${parsed.identity?.cli_package_version ?? "?"} healthy=${parsed.healthy} tools=${tools} unmet=${unmet.length}`);
      for (const check of unmet) log(`       unmet: ${check.name} — ${check.remediation ?? check.detail ?? ""}`);
    } else {
      step(
        "probe",
        "FAIL",
        `rea doctor produced no JSON (exit ${doctor.status}): ${`${stdout}${doctor.stderr ?? ""}`.trim().slice(0, 200)}`,
      );
    }
  } else {
    step("probe", "FAIL", "vendored REA CLI is missing; the MCP row will report unprovisioned");
  }
```

</details>

**依据 4 · 源码核查**：[scripts/setup.mjs:2828-2843](https://github.com/czcdr/dsh-plugin-rea/blob/82a13e5cdb29685cd518a964f7552685a5c9e331/scripts/setup.mjs#L2828-L2843)

可跳过的样本 smoke

<details>
<summary>查看原文（16行）</summary>

```text
  if (options.skipSmoke) {
    step("smoke", "skip", "disabled by --skip-smoke");
  } else if (!existsSync(reaEntry)) {
    step("smoke", "skip", "no vendored REA CLI to drive");
  } else if (!paths.ghidra || !paths.jdk) {
    step("smoke", "skip", "this run resolved no ghidra + jdk pair");
  } else {
    const smokeInput = path.join(paths.jdk, "bin", `java${EXE}`);
    if (!existsSync(smokeInput)) {
      step("smoke", "skip", `no small input at ${smokeInput}`);
    } else {
      const startedAt = Date.now();
      const smoke = spawnSync(nodePath, [reaEntry, "analyze", smokeInput, "--json"], {
        encoding: "utf8",
        timeout: 600000,
        env: reaEnv,
```

</details>

#### 缺口

- 未验实际环境恢复与人工耗时
  **影响**：没有定量采用收益
  **进一步探讨**：固定同一授权样本核任务结果与运行版本

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
