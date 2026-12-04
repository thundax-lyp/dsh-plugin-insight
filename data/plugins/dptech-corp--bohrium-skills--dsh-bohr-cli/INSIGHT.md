# Bohrium CLI for DSH

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[9c05536](https://github.com/dptech-corp/bohrium-skills/tree/9c055367e908a97e1dc7ed2286faad2fdcacf849/dsh/bohr-cli)

<!-- BEGIN META -->
[![GitHub ★ 13](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=13&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/dptech-corp/bohrium-skills)
<!-- END META -->

> **功能**：为 DeepSeek Harness 的 profile 提供固定版本的 Bohrium 命令行启动器，并注册读取内置指南的 Skill。

> **亮点**：用平台对应的固定 CLI 依赖配置宿主 shellEnv，并同时注册一个阅读本地 CLI 指引的 Skill。 见 [Q01](#research-q01) 与 [Q02](#research-q02)。

> **主要限制**：定位到平台依赖清单不保证实际原生二进制能加载；登录、联网计算、计费和任务终态均仍由 CLI 与平台负责。 见 [Q03](#research-q03)。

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
  - [Q01 · 哪些用户需要 profile 自己的 Bohrium CLI？](#detail-section-11)
  - [Q02 · 二进制如何定位并进入宿主工具？](#detail-section-12)
  - [Q03 · 何时试用才不发生真实业务操作？](#detail-section-13)
  - [Q04 · 展示二进制及指南版本是否减少环境漂移？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已有 Bohrium 工作流的研究人员可在 DSH 里先读该 profile 自己的 CLI 帮助和指引。 见 [Q01](#research-q01)。

基线是系统单独装 Bohrium CLI 和 Agent 技能，依靠全局 PATH 与同步更新。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| Skill | 指引宿主从 profile 命令行读取内置指南 | 依赖目标宿主和相应外部环境 |
| 后台 | 为 DSH shell 提供实际的本机启动器路径 | 依赖目标宿主和相应外部环境 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH shellEnv 与 skills 服务 | 是 | 宿主入口和调用链 | 不加载或只保留原始工具 |
| 对应架构和版本的原生 Bohrium CLI | 按实际任务 | 外部主体接入 | 按失败状态回到原方案 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 隔离 profile 和固定源码 | 核对目标环境与范围 |
| 小样 | 只试最低权限路径 | 记录外部工具真实结果 |
| 退出 | 停用桥接并回原工具 | 核对宿主无附带执行 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 宿主与外部工具环境 | 校对边界 | 耗时未测 |
| 持续使用 | 外部主体的资源或账号 | 检查环境和结果 | 真实费用未测 |
| 失败恢复 | 已知原环境 | 对照状态并恢复 | 用时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 宿主内入口 | 固定源码可追实际接线 | 兼容范围和长期开销 |
| 外部操作 | 基础调用分支可查 | 实际效果和生产可用性 |

> **思考**：定位到平台依赖清单不保证实际原生二进制能加载；登录、联网计算、计费和任务终态均仍由 CLI 与平台负责。 见 [Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：用平台对应的固定 CLI 依赖配置宿主 shellEnv，并同时注册一个阅读本地 CLI 指引的 Skill。 见 [Q01](#research-q01) 与 [Q02](#research-q02)。

适配器与目标工具职责分开，宿主侧路径和失败处理见 [Q02](#research-q02) 与 [Q03](#research-q03)。

<a id="detail-section-5"></a>

### 1.4 主要限制

定位到平台依赖清单不保证实际原生二进制能加载；登录、联网计算、计费和任务终态均仍由 CLI 与平台负责。 见 [Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

在隔离 profile 只读核对本地版本和内嵌指南，不登录或运行科研任务。无法定位或版本不符时退出并返回已验证的系统 CLI。见 [Q03](#research-q03)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持固定子包的宿主接线与边界，目标运行时及实际效果本轮未验。

- 已检查：作者 README、包清单、源码路径 dsh/bohr-cli/package.json、dsh/bohr-cli/index.mjs 及固定范围 inventory；组件：dsh/bohr-cli。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：只核对固定 DSH 子包及直接调用边界，不把上游业务或目标服务交付作为已验收。
- 下一步：在隔离宿主对照原入口，执行最小公开样件并核对真实状态，禁止将测试计划作为本轮已执行证据。

**分析版本**

- **仓库**：[dptech-corp/bohrium-skills](https://github.com/dptech-corp/bohrium-skills)
- **版本号**：0.2.2（[固定提交 9c05536](https://github.com/dptech-corp/bohrium-skills/tree/9c055367e908a97e1dc7ed2286faad2fdcacf849)）
- **版本日期**：2026-12-02（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可以把二进制版本和指南实际版本放在同一回执，检验是否减少 profile 漂移。 见 [Q04](#research-q04)。

在隔离宿主对照原入口，执行最小公开样件并核对真实状态，禁止将测试计划作为本轮已执行证据。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 1 | 64 | 45 | 15 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/dptech-corp/bohrium-skills/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/dptech-corp/bohrium-skills/issues?q=is%3Aissue+created%3A2026-11-04T03%3A19%3A25.364Z..2026-12-04T03%3A19%3A25.364Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/dptech-corp/bohrium-skills/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-04T03%3A19%3A25.364Z..2026-12-04T03%3A19%3A25.364Z)



统计日期：2026-12-04。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：这个子包怎样让 DSH 调用 profile 的本地 Bohrium CLI，安装、权限和业务验证各在哪一层？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 哪些用户需要 profile 自己的 Bohrium CLI？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

已有 Bohrium 流程并希望固定本团队 DSH 配置的研究人员，可以从与该配置同版本的命令行指引读取真实支持范围。相对全局 PATH，增量在于依赖解析从插件包起步，因此多个配置更容易知道命令由哪一安装提供。仓库原有业务技能和此包注册的一个指南 Skill 是不同交付；该子包没有收录业务技能包内的每个文件。

#### 证据与依据

**依据 1 · 源码核查**：[dsh/bohr-cli/package.json:20-42](https://github.com/dptech-corp/bohrium-skills/blob/9c055367e908a97e1dc7ed2286faad2fdcacf849/dsh/bohr-cli/package.json#L20-L42)

仅发入口、补丁与固定版本平台依赖。

<details>
<summary>查看原文（23行）</summary>

```text
  "exports": {
    ".": "./index.mjs",
    "./package.json": "./package.json"
  },
  "files": [
    "index.mjs",
    "cordis.patch.yml"
  ],
  "engines": {
    "node": ">=22"
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    }
  },
  "optionalDependencies": {
    "@dptech-corp/bohr-cli-darwin-amd64": "2.9.68",
    "@dptech-corp/bohr-cli-darwin-arm64": "2.9.68",
    "@dptech-corp/bohr-cli-linux-amd64": "2.9.68",
    "@dptech-corp/bohr-cli-linux-arm64": "2.9.68",
    "@dptech-corp/bohr-cli-windows-amd64": "2.9.68",
    "@dptech-corp/bohr-cli-windows-arm64": "2.9.68"
```

</details>

**依据 2 · 源码核查**：[dsh/bohr-cli/index.mjs:16-26](https://github.com/dptech-corp/bohrium-skills/blob/9c055367e908a97e1dc7ed2286faad2fdcacf849/dsh/bohr-cli/index.mjs#L16-L26)

注册的指南说明如何借用实际二进制。

<details>
<summary>查看原文（11行）</summary>

```text
export const name = 'bohr-cli';
export const inject = ['shellEnv', 'skills'];

const PLATFORMS = { darwin: 'darwin', linux: 'linux', win32: 'windows' };
const ARCHITECTURES = { x64: 'amd64', arm64: 'arm64' };
const invoke = '"$DSH_BOHR_CLI"';
const content = [
  `The Bohrium CLI installed in this profile is \`bohr\`. Run it through the shell tool as \`${invoke} <command>\`.`,
  `Find its embedded guides with \`${invoke} guide list -o json\`, read one with \`${invoke} guide read <name> -o json\`, and a file it references with \`${invoke} guide read <name> <relative-path> -o json\`.`,
  'This bundle installs the CLI binary and its guides only. Companion programs are optional and stay with the CLI: install one with `bohr extension install <tool>` (macOS Lobster Web: `bohr agents local install`) when a workflow asks for it.',
].join('\n\n');
```

</details>

#### 缺口

- 没有真实实验室维护工时
  **影响**：不能判断全局安装和 profile 固定的相对收益
  **进一步探讨**：用普通无账号任务对照系统与 profile 指引版本

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 二进制如何定位并进入宿主工具？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

用 process 平台与架构映射包名，从插件本身查目标 npm 清单，再拼出该包 bin 下的系统可执行文件。成功时把路径交给 shellEnv，并注册一个 bundled Skill；该插件没有注册直接执行的模型工具，没有安装后脚本。用户请求仍通过 DSH 原生 shell 和审批。二进制没有随 JS 代码执行或自检，清单成功解析不证明程序本身可运行。找不到匹配架构或依赖时，仅日志告警后不注册，profile 可继续加载。

#### 证据与依据

**依据 1 · 源码核查**：[dsh/bohr-cli/package.json:20-42](https://github.com/dptech-corp/bohrium-skills/blob/9c055367e908a97e1dc7ed2286faad2fdcacf849/dsh/bohr-cli/package.json#L20-L42)

组件导出、node 约束与六个平台可选依赖。

<details>
<summary>查看原文（23行）</summary>

```text
  "exports": {
    ".": "./index.mjs",
    "./package.json": "./package.json"
  },
  "files": [
    "index.mjs",
    "cordis.patch.yml"
  ],
  "engines": {
    "node": ">=22"
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    }
  },
  "optionalDependencies": {
    "@dptech-corp/bohr-cli-darwin-amd64": "2.9.68",
    "@dptech-corp/bohr-cli-darwin-arm64": "2.9.68",
    "@dptech-corp/bohr-cli-linux-amd64": "2.9.68",
    "@dptech-corp/bohr-cli-linux-arm64": "2.9.68",
    "@dptech-corp/bohr-cli-windows-amd64": "2.9.68",
    "@dptech-corp/bohr-cli-windows-arm64": "2.9.68"
```

</details>

**依据 2 · 源码核查**：[dsh/bohr-cli/index.mjs:28-48](https://github.com/dptech-corp/bohrium-skills/blob/9c055367e908a97e1dc7ed2286faad2fdcacf849/dsh/bohr-cli/index.mjs#L28-L48)

固定平台映射和不支持时软退出。

<details>
<summary>查看原文（21行）</summary>

```text
/** Absolute path of the native launcher installed for this host. */
function launcher() {
  const platform = PLATFORMS[process.platform];
  const arch = ARCHITECTURES[process.arch];
  if (platform === undefined || arch === undefined) {
    throw new Error(`no Bohrium CLI binary for ${process.platform}-${process.arch}`);
  }
  const manifest = createRequire(import.meta.url)
    .resolve(`@dptech-corp/bohr-cli-${platform}-${arch}/package.json`);
  return join(dirname(manifest), 'bin', process.platform === 'win32' ? 'bohr.exe' : 'bohr');
}

export function apply(ctx) {
  let cli;
  try {
    cli = launcher();
  } catch (error) {
    // A host without a matching platform package must not take the whole
    // profile down with it.
    ctx.logger?.warn?.(`[bohr-cli] ${String(error)}`);
    return;
```

</details>

**依据 3 · 源码核查**：[dsh/bohr-cli/index.mjs:50-63](https://github.com/dptech-corp/bohrium-skills/blob/9c055367e908a97e1dc7ed2286faad2fdcacf849/dsh/bohr-cli/index.mjs#L50-L63)

注入变量和实际注册一个 Skill。

<details>
<summary>查看原文（14行）</summary>

```text
  ctx.shellEnv.register({
    name,
    variables: {
      DSH_BOHR_CLI: { description: 'Absolute path of the native bohr binary this bundle installed for the current host.' },
    },
    resolve: () => ({ DSH_BOHR_CLI: cli }),
  });
  ctx.skills.register({
    name,
    description: 'Run the Bohrium CLI installed in this profile; the guides it carries hold the platform workflows.',
    content,
    source: 'bundled',
    provider: name,
  });
```

</details>

#### 缺口

- 未下载或运行固定原生依赖
  **影响**：不能报告六平台均可启动
  **进一步探讨**：授权后在相同版本目标平台验证启动器本身和一个帮助调用

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 何时试用才不发生真实业务操作？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、效果与总成本、采用判断

#### 完整回答

在隔离 profile 使用固定平台版本，只验证本地 CLI 帮助或内嵌指引。真账户登录、试算、付费和远端任务不属于这个工作单元。首次需准备相应架构依赖和宿主 shell，持续需配置真实凭证时要另行确认；不匹配依赖会不注册，自身故障尽力保持 profile 可用。若路径或帮助的版本和预期不一致，停止试用并回到已确认的系统 CLI。不以帮助打印成功推导任务提交或计算成功。

#### 证据与依据

**依据 1 · 源码核查**：[dsh/bohr-cli/index.mjs:1-11](https://github.com/dptech-corp/bohrium-skills/blob/9c055367e908a97e1dc7ed2286faad2fdcacf849/dsh/bohr-cli/index.mjs#L1-L11)

适配器说明执行仍经过宿主 shell。

<details>
<summary>查看原文（11行）</summary>

```text
/**
 * Public DSH adapter for the Bohrium CLI, carrying no install scripts.
 *
 * It depends on the six published platform packages — the same binaries the
 * `@dptech-corp/bohr-cli` launcher runs — so a profile install pulls exactly
 * one native `bohr` binary for the current host and nothing that pnpm's build
 * policy has to approve. Guides stay inside the binary and are read through
 * `bohr guide`; no Bohrium documentation is copied here.
 *
 * Registers no tool: every command keeps running through the host's own shell
 * tool and its approval flow.
```

</details>

**依据 2 · 源码核查**：[dsh/bohr-cli/index.mjs:40-63](https://github.com/dptech-corp/bohrium-skills/blob/9c055367e908a97e1dc7ed2286faad2fdcacf849/dsh/bohr-cli/index.mjs#L40-L63)

缺包故障和实际注册的对照。

<details>
<summary>查看原文（24行）</summary>

```text
export function apply(ctx) {
  let cli;
  try {
    cli = launcher();
  } catch (error) {
    // A host without a matching platform package must not take the whole
    // profile down with it.
    ctx.logger?.warn?.(`[bohr-cli] ${String(error)}`);
    return;
  }
  ctx.shellEnv.register({
    name,
    variables: {
      DSH_BOHR_CLI: { description: 'Absolute path of the native bohr binary this bundle installed for the current host.' },
    },
    resolve: () => ({ DSH_BOHR_CLI: cli }),
  });
  ctx.skills.register({
    name,
    description: 'Run the Bohrium CLI installed in this profile; the guides it carries hold the platform workflows.',
    content,
    source: 'bundled',
    provider: name,
  });
```

</details>

**依据 3 · 源码核查**：[dsh/bohr-cli/package.json:28-42](https://github.com/dptech-corp/bohrium-skills/blob/9c055367e908a97e1dc7ed2286faad2fdcacf849/dsh/bohr-cli/package.json#L28-L42)

Node 限制与准确的二进制声明版本。

<details>
<summary>查看原文（15行）</summary>

```text
  "engines": {
    "node": ">=22"
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    }
  },
  "optionalDependencies": {
    "@dptech-corp/bohr-cli-darwin-amd64": "2.9.68",
    "@dptech-corp/bohr-cli-darwin-arm64": "2.9.68",
    "@dptech-corp/bohr-cli-linux-amd64": "2.9.68",
    "@dptech-corp/bohr-cli-linux-arm64": "2.9.68",
    "@dptech-corp/bohr-cli-windows-amd64": "2.9.68",
    "@dptech-corp/bohr-cli-windows-arm64": "2.9.68"
```

</details>

#### 缺口

- 没有真实网络、账号或费用数据
  **影响**：不能建议持续计算或保证 SLA
  **进一步探讨**：授权后只读核对内嵌指南及本机版本提示

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 展示二进制及指南版本是否减少环境漂移？

**研究主题**：新假设与验证

#### 完整回答

可在准备检查报告所选平台、安装位置和帮助指南的版本，使用户容易辨别另一个环境是否误用了系统 PATH。对照现有告警与新报告，比较主动模拟两种 CLI 版本的误判和定位时间。无法取得真实版本或把包版本误当二进制版本时，不接受。

#### 证据与依据

**依据 1 · 源码核查**：[dsh/bohr-cli/package.json:36-42](https://github.com/dptech-corp/bohrium-skills/blob/9c055367e908a97e1dc7ed2286faad2fdcacf849/dsh/bohr-cli/package.json#L36-L42)

声明的 CLI 发布版本是有效期有限的固定依据。

```text
  "optionalDependencies": {
    "@dptech-corp/bohr-cli-darwin-amd64": "2.9.68",
    "@dptech-corp/bohr-cli-darwin-arm64": "2.9.68",
    "@dptech-corp/bohr-cli-linux-amd64": "2.9.68",
    "@dptech-corp/bohr-cli-linux-arm64": "2.9.68",
    "@dptech-corp/bohr-cli-windows-amd64": "2.9.68",
    "@dptech-corp/bohr-cli-windows-arm64": "2.9.68"
```

**依据 2 · 源码核查**：[dsh/bohr-cli/index.mjs:29-37](https://github.com/dptech-corp/bohrium-skills/blob/9c055367e908a97e1dc7ed2286faad2fdcacf849/dsh/bohr-cli/index.mjs#L29-L37)

实际二进制位置由平台依赖决定。

```text
function launcher() {
  const platform = PLATFORMS[process.platform];
  const arch = ARCHITECTURES[process.arch];
  if (platform === undefined || arch === undefined) {
    throw new Error(`no Bohrium CLI binary for ${process.platform}-${process.arch}`);
  }
  const manifest = createRequire(import.meta.url)
    .resolve(`@dptech-corp/bohr-cli-${platform}-${arch}/package.json`);
  return join(dirname(manifest), 'bin', process.platform === 'win32' ? 'bohr.exe' : 'bohr');
```

#### 缺口

- 统一回执尚未实现或受控验证
  **影响**：不能代表已实现的插件能力
  **进一步探讨**：在两种隔离环境比较报告所示与 CLI 所见版本

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
