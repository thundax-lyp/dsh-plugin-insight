# Harness Bus

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[2a16e2d](https://github.com/leaveWhite9088/harness-bus/tree/2a16e2d27f94644d191bb722c8f2f2b8bda90934/integrations/dsh)

<!-- BEGIN META -->
[![GitHub ★ 200](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=200&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/leaveWhite9088/harness-bus) [![npm 30d 421](https://img.shields.io/static/v1?label=npm+30d&message=421&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@leavewhite9088/dsh-plugin-harness-bus) [![最新发布 2026-12-22](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-22&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@leavewhite9088/dsh-plugin-harness-bus)
<!-- END META -->

> **功能**：为 DSH 注册 Harness Bus 技能，提供分派本机编程助手的命令入口。

> **亮点**：[Q01](#research-q01) 技能正文随主包读取，迁移安装位置后可重新解析入口，免去手改说明。

> **主要限制**：[Q02](#research-q02) 目录里还能看到技能时，文件可能已经失效。获取正文会再读一次，缺文件才通知目录失效。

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
  - [Q01 · 接入包比复制技能说明多做了什么？](#detail-section-11)
  - [Q02 · 文件失效后，技能目录和正文会怎样？](#detail-section-12)
  - [Q03 · 怎样减少把路径可见误当任务完成？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在同一对话中找到调用其他本地编程助手的办法。

手动复制技能或全局安装并在不同终端执行 hbus。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

|能力|主要用途|使用条件与边界|
|---|---|---|
|技能供应|从主包读取说明|依赖内部目录结构|
|环境变量|定位命令|需 shellEnv|

#### 启动与依赖

|依赖或条件|是否必需|用途|缺失或不满足时|
|---|---|---|---|
|Node 22.12 以上及匹配的 DSH|是|装载模块|版本不符可能失败|
|同版主包和 skills|是|解析技能|无法注册或列出|
|shellEnv|可选|提供变量|改用正文绝对路径|

#### 启动步骤

|步骤|执行者与动作|成功判据或失败处理|
|---|---|---|
|准备|开发者安装适配包及本地助手|核实登录|
|加载|在目标配置查找技能|缺失查首次警告|
|执行|发出可撤销示例评审|记录任务编号|
|验收|核对返回的文件与意见|缺失先查重|

#### 成本

|阶段|现金与资源成本|人工与时间投入|已知条件与未知项|
|---|---|---|---|
|首次使用|安装空间未测|配置助手|账号条件各异|
|持续使用|模型费用未知|核对评审|任务量未知|
|失败恢复|重派可能另计费|先核查旧任务|耗时未测|

#### 效果

|效果项|当前证据支持|尚不能确定|
|---|---|---|
|命令发现|正文带备用路径|实际可执行性|
|任务分派|说明引导使用主包|助手是否完成|

> **思考**：[Q02](#research-q02) 目录里还能看到技能时，文件可能已经失效。获取正文会再读一次，缺文件才通知目录失效。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 技能正文随主包读取，迁移安装位置后可重新解析入口，免去手改说明。

目录读取与正文加载分离，错误分类决定是否通知缓存失效。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 目录里还能看到技能时，文件可能已经失效。获取正文会再读一次，缺文件才通知目录失效。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 先用非敏感样例验证下游回执，找不到任务编号时改回单终端。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查技能供应器，入口预检尚属设想。

- 已检查：作者 README、包清单、源码路径 integrations/dsh/README.md、integrations/dsh/package.json、integrations/dsh/cordis.patch.yml、integrations/dsh/index.mjs、scripts/build-release.mjs 及固定范围 inventory；组件：integrations/dsh。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：未验证发布包字节、下游账户和守护进程。
- 下一步：移走测试副本的入口并检查技能提示能否区分文件缺失和账户失效。

**分析版本**

- **仓库**：[leaveWhite9088/harness-bus](https://github.com/leaveWhite9088/harness-bus)
- **版本号**：0.2.14（[固定提交 2a16e2d](https://github.com/leaveWhite9088/harness-bus/tree/2a16e2d27f94644d191bb722c8f2f2b8bda90934)）
- **版本日期**：2026-12-22（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 可在显示命令前标明入口文件是否可读，比较缺文件时的排查时长，保留独立任务核验。

移走测试副本的入口并检查技能提示能否区分文件缺失和账户失效。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 1 | 152 | 139 | 0 | — |
| .md | source | 1 | 102 | — | — | 774 |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/leaveWhite9088/harness-bus/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 14](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=14&color=737b86&logo=github)](https://github.com/leaveWhite9088/harness-bus/issues?q=is%3Aissue+created%3A2026-11-23T02%3A56%3A04.089Z..2026-12-23T02%3A56%3A04.089Z) [![近30天关闭 13](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=13&color=737b86&logo=github)](https://github.com/leaveWhite9088/harness-bus/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-23T02%3A56%3A04.089Z..2026-12-23T02%3A56%3A04.089Z)



统计日期：2026-12-23。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：没有全局安装 hbus 时，DSH 能否找到正确的分派命令并确认本地任务完成？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 接入包比复制技能说明多做了什么？

**研究主题**：场景与需求、贡献与相对优势、依赖、兼容与流程

#### 完整回答

经常在不同编程助手间分派评审的开发者获得的是同版本技能与程序位置。补丁装入 ESM 入口，插件按依赖的 package.json 定位技能和命令，免去手工复制说明后再维护绝对路径。主包无法解析会在注册前失败。已有全局 hbus 且固定使用单个终端时，连接便利有限；真正的分派和守护进程仍属于主包。

#### 证据与依据

**依据 1 · 作者声明**：[integrations/dsh/README.md:15-18](https://github.com/leaveWhite9088/harness-bus/blob/2a16e2d27f94644d191bb722c8f2f2b8bda90934/integrations/dsh/README.md#L15-L18)

作者声明复用本地守护进程。

```text
本包是 [Harness Bus](https://github.com/leaveWhite9088/harness-bus) 面向 **DeepSeek Harness (DSH)** 的官方极薄插件适配包（源码维护于主仓 `integrations/dsh/`）：

- **零重复业务**：通过正式 `dependencies` 直接拉取同版本主包 `@leavewhite9088/harness-bus`，复用同一套 `~/.harness-bus` 本地守护进程与数据目录。
- **装完即用**：自动向 DSH 注册官方 `harness-bus` 技能（不覆盖用户自定义技能），并向 DSH 终端工具注入主程序路径环境变量 `DSH_HARNESS_BUS_CLI`，即使未全局安装 `hbus` 也能直接使用。
```

**依据 2 · 源码核查**：[integrations/dsh/package.json:33-40](https://github.com/leaveWhite9088/harness-bus/blob/2a16e2d27f94644d191bb722c8f2f2b8bda90934/integrations/dsh/package.json#L33-L40)

运行版本和导出入口。

```text
  "engines": {
    "node": ">=22.12.0",
    "dsh": ">=0.2.0-rc.1 || >=0.2.1-rc.1 || >=0.2.2-rc.1 || >=0.2.3-alpha.1 || >=0.3.0-alpha.1"
  },
  "exports": {
    ".": "./index.mjs",
    "./package.json": "./package.json",
    "./cordis.patch.yml": "./cordis.patch.yml",
```

**依据 3 · 源码核查**：[integrations/dsh/package.json:53-59](https://github.com/leaveWhite9088/harness-bus/blob/2a16e2d27f94644d191bb722c8f2f2b8bda90934/integrations/dsh/package.json#L53-L59)

依赖精确版本及补丁。

```text
  "dependencies": {
    "@leavewhite9088/harness-bus": "0.2.14"
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    }
```

**依据 4 · 源码核查**：[integrations/dsh/cordis.patch.yml:1-3](https://github.com/leaveWhite9088/harness-bus/blob/2a16e2d27f94644d191bb722c8f2f2b8bda90934/integrations/dsh/cordis.patch.yml#L1-L3)

插入适配包。

```text
- insert:
    - id: harness-bus
      name: '@leavewhite9088/dsh-plugin-harness-bus'
```

**依据 5 · 源码核查**：[integrations/dsh/index.mjs:16-29](https://github.com/leaveWhite9088/harness-bus/blob/2a16e2d27f94644d191bb722c8f2f2b8bda90934/integrations/dsh/index.mjs#L16-L29)

解析依赖内部路径。

<details>
<summary>查看原文（14行）</summary>

```text
export const name = 'harness-bus';
export const inject = ['skills'];

export function resolveHarnessBusPaths(fromUrl = import.meta.url) {
  const require = createRequire(fromUrl);
  const pkgJsonPath = require.resolve(`${HARNESS_BUS_PACKAGE}/package.json`);
  const packageDir = dirname(pkgJsonPath);
  const skillDir = join(packageDir, 'packages', 'agentd', 'cli', 'skill');
  return {
    packageDir,
    cliEntry: join(packageDir, 'bin', 'hbus.mjs'),
    skillDir,
    skillFile: join(skillDir, 'SKILL.md'),
  };
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 文件失效后，技能目录和正文会怎样？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

目录列出不保证稍后仍能加载。供应器每次列举和获取都重读文件。列举阶段丢失文件会返回完整空集，其他读取错误返回不完整空集。获取阶段文件消失会使缓存失效并返回空，缺描述等非缺失错误则抛出；取消也会向上传播。区分暂时失败和资源退出可避免一概当作删除，但同文告警被去重，诊断持续故障要看首次日志。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/dsh/index.mjs:42-48](https://github.com/leaveWhite9088/harness-bus/blob/2a16e2d27f94644d191bb722c8f2f2b8bda90934/integrations/dsh/index.mjs#L42-L48)

缺描述抛错。

```text
    if (key !== 'description') continue;
    description = line.slice(idx + 1).trim().replace(/^(['"])(.*)\1$/u, '$2');
    break;
  }
  if (!description) {
    throw new Error(`harness-bus: ${filePath} is missing a description field`);
  }
```

**依据 2 · 源码核查**：[integrations/dsh/index.mjs:74-97](https://github.com/leaveWhite9088/harness-bus/blob/2a16e2d27f94644d191bb722c8f2f2b8bda90934/integrations/dsh/index.mjs#L74-L97)

缺失分类与取消处理。

<details>
<summary>查看原文（24行）</summary>

```text
function isMissingFileError(error) {
  const code = error && typeof error === 'object' ? error.code : undefined;
  return code === 'ENOENT' || code === 'ENOTDIR';
}

export function apply(ctx) {
  const paths = resolveHarnessBusPaths();
  let lastWarning = null;

  async function readBundledSkill(signal) {
    try {
      const raw = await readFile(paths.skillFile, { encoding: 'utf8', signal });
      const parsed = parseSkillMarkdown(raw, paths.skillFile);
      lastWarning = null;
      return { ok: true, ...parsed };
    } catch (error) {
      if (signal?.aborted) throw error;
      const message = String(error);
      if (lastWarning !== message) {
        lastWarning = message;
        ctx.logger?.warn?.(`harness-bus: skill unavailable: ${message}`);
      }
      return { ok: false, error, persistent: isMissingFileError(error) };
    }
```

</details>

**依据 3 · 源码核查**：[integrations/dsh/index.mjs:100-117](https://github.com/leaveWhite9088/harness-bus/blob/2a16e2d27f94644d191bb722c8f2f2b8bda90934/integrations/dsh/index.mjs#L100-L117)

目录与调用权限。

<details>
<summary>查看原文（18行）</summary>

```text
  ctx.skills.registerProvider((control) => ({
    name: PROVIDER_NAME,
    async list(options) {
      const read = await readBundledSkill(options?.signal);
      if (!read.ok) {
        return { candidates: [], complete: read.persistent };
      }
      return {
        candidates: [
          {
            name: SKILL_NAME,
            description: read.description,
            invocation: { modelInvocable: true, userInvocable: true },
            provider: PROVIDER_NAME,
            source: 'bundled',
            rank: BUNDLED_SKILL_RANK,
            resourceBase: { kind: 'directory', path: paths.skillDir.split(sep).join('/') },
            locator: paths.skillFile,
```

</details>

**依据 4 · 源码核查**：[integrations/dsh/index.mjs:123-135](https://github.com/leaveWhite9088/harness-bus/blob/2a16e2d27f94644d191bb722c8f2f2b8bda90934/integrations/dsh/index.mjs#L123-L135)

重读及失效通知。

<details>
<summary>查看原文（13行）</summary>

```text
    async get(candidate, options) {
      const { rank: _rank, locator: _locator, ...summary } = candidate;
      const read = await readBundledSkill(options?.signal);
      if (!read.ok) {
        if (!read.persistent) throw read.error;
        control.invalidate();
        return undefined;
      }
      return {
        ...summary,
        content: renderDshSkillBody(read.content, paths.cliEntry),
      };
    },
```

</details>

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样减少把路径可见误当任务完成？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

只有需要反复跨工具协作、能核对实际产物的人值得小范围尝试。shellEnv 可选，缺失时正文仍给出 Node 绝对路径用法；该入口由主包发布脚本生成，路径字符串本身不能证明程序存在。可在展示命令前做一次入口可读性检查，同时保留任务回执核对。用正常包、缺入口包和未登录下游三组比较无效派发与诊断时间；若仅增加检查耗时或误把可读当成登录成功，就不应据此放行。按一次可核查的评审计入登录、模型账单、等待和重派前查重成本，简单任务可回到单终端。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/dsh/index.mjs:55-71](https://github.com/leaveWhite9088/harness-bus/blob/2a16e2d27f94644d191bb722c8f2f2b8bda90934/integrations/dsh/index.mjs#L55-L71)

渲染平台指令与备用路径。

<details>
<summary>查看原文（17行）</summary>

```text
export function renderDshSkillBody(body, cliEntry) {
  const withSelfCheck = body.includes(HOST_SELF_CHECK_MARKER)
    ? body.replace(HOST_SELF_CHECK_MARKER, DSH_SELF_CHECK_NOTE)
    : body;

  const pluginNote = [
    '',
    '## DeepSeek Harness 插件运行入口',
    '',
    '- 若当前终端已全局安装 `hbus`，可直接执行 `hbus <子命令>`。',
    '- 若未全局安装，请直接调用本插件随附的主程序入口（无需再全局装包，复用同一套 `~/.harness-bus` 后台守护进程与数据目录）：',
    '  - Bash / macOS / Linux：`"$DSH_NODE_EXECUTABLE" "$DSH_HARNESS_BUS_CLI" <子命令>`',
    '  - PowerShell / Windows：`& $env:DSH_NODE_EXECUTABLE $env:DSH_HARNESS_BUS_CLI <子命令>`',
    `  - 兜底入口路径：\`node "${cliEntry}" <子命令>\``,
  ].join('\n');

  return `${withSelfCheck}\n${pluginNote}`;
```

</details>

**依据 2 · 源码核查**：[integrations/dsh/index.mjs:138-149](https://github.com/leaveWhite9088/harness-bus/blob/2a16e2d27f94644d191bb722c8f2f2b8bda90934/integrations/dsh/index.mjs#L138-L149)

有条件提供环境变量。

<details>
<summary>查看原文（12行）</summary>

```text
  if (typeof ctx.inject === 'function') {
    ctx.inject(['shellEnv'], (shellCtx) => {
      shellCtx.shellEnv.register({
        name: PROVIDER_NAME,
        variables: {
          DSH_HARNESS_BUS_CLI: {
            description:
              'Absolute path to the bundled @leavewhite9088/harness-bus CLI entry (use with $DSH_NODE_EXECUTABLE when hbus is not installed globally).',
          },
        },
        resolve: () => ({ DSH_HARNESS_BUS_CLI: paths.cliEntry }),
      });
```

</details>

**依据 3 · 源码核查**：[scripts/build-release.mjs:112-126](https://github.com/leaveWhite9088/harness-bus/blob/2a16e2d27f94644d191bb722c8f2f2b8bda90934/scripts/build-release.mjs#L112-L126)

发布过程生成转发程序。

<details>
<summary>查看原文（15行）</summary>

```text
const binEntry = join(OUT, 'bin', 'hbus.mjs');
writeFileSync(
  binEntry,
  [
    '#!/usr/bin/env node',
    "const [maj, min] = String(process.versions.node || '0.0').split('.').map(Number);",
    'if (maj < 22 || (maj === 22 && min < 12)) {',
    '  process.stderr.write(`Harness Bus 需要 Node.js 22.12+，当前为 v${process.versions.node}。请升级 Node.js 后重试。\\n`);',
    '  process.exit(1);',
    '}',
    "import('../packages/agentd/cli/hbus.mjs').catch((err) => {",
    '  process.stderr.write(`${err?.stack || err?.message || err}\\n`);',
    '  process.exit(1);',
    '});',
    '',
```

</details>

#### 缺口

- 实际安装包与下游登录状态未核实。
  **影响**：无法承诺命令可用和任务完成。
  **进一步探讨**：对照发布包入口并核验测试任务编号和产物。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
