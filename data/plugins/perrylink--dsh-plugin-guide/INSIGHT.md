# dsh-plugin-guide

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[db20b97](https://github.com/PerryLink/dsh-plugin-guide/tree/db20b9783552cd7a60f741492814b94479bd79de)

<!-- BEGIN META -->
[![GitHub ★ 74](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=74&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/PerryLink/dsh-plugin-guide) [![npm 30d 19,549](https://img.shields.io/static/v1?label=npm+30d&message=19%2C549&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-guide) [![最新发布 2026-11-23](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-23&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-guide)
<!-- END META -->

> **功能**：为 DSH 插件提供入口、用户流程与 Cordis 实践指南，引导作者找到相应检查与搭建工具。

> **亮点**：将兼容入口、用户旅程与工程实践分开取证，明确把执行结论交给实际检查器和旅程记录。[Q01](#research-q01)

> **主要限制**：指南能解释何时需要运行证据，外部命令未固定版本，且新版宿主走廊与文档基线不同。[Q03](#research-q03)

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
  - [Q01 · 三层分流如何改变作者的发布准备？](#detail-section-11)
  - [Q02 · 从 profile 装配到按需技能可见以及卸载，实际链路怎样工作？](#detail-section-12)
  - [Q03 · 新版安全与流程指引扩展后，哪些运行结论仍不能推出？](#detail-section-13)
  - [Q04 · 什么情况下值得为固定项目启用指南，它的采用和退出负担是什么？](#detail-section-14)
  - [Q05 · 什么验证能判断版本绑定的检查交接卡是否值得维护？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：适用于反复设计和评审 DSH 插件的维护者，需要为发布准备可复核的分层证据。[Q01](#research-q01)

一次性查证可直接读固定手册。已有团队发布清单时，采用增量主要是把待核问题和材料指引放入评审上下文。[Q01](#research-q01)

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 按需技能 | 在插件评审对话中读取三层证据指南 | 依赖宿主 skills 服务 |
| 目录型资料引用 | 从技能定位包内详细规则和发行清单 | 依赖发包附带资料与宿主解析 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| 含 skills 服务的 DSH profile | 启用时必需 | 应用 Cordis 补丁和按需加载 | 无法注册技能 |
| 包内 SKILL.md 与 docs | 必需 | 加载正文和引用 | 正文丢失时读文件失败，文档缺失时引用无法解析 |
| 固定版本 dsh-standards | 需要判定时 | 执行独立检查并记录结果 | 仅能形成评审待核清单 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 1 | 维护者在对应 profile 安装固定版本并启用 | 能在技能索引找到该名称时继续 |
| 2 | 评审者按任务读取分层指南 | 每项结论有可定位原件或明确未运行状态 |
| 3 | 维护者独立运行必要检查并存档 | 分开保存环境、结果和流程边界 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次 | 未量化 | 确认宿主版本与包内技能 | 需要 skills 服务 |
| 持续 | 外部运行成本未知 | 分别记录工具、宿主和证据 | 工具版本更新会带来复核 |
| 失败恢复 | 未量化 | 核对包内文件或移除 profile 条目 | 宿主运行未验证 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 组织评审 | 正文明确证据轨道、交接与措辞口径 | 对团队交付速度及误报的作用 |
| 注入按需资料 | 入口注册正文与目录 | 不同宿主版本对资源解析的表现 |

> **思考**：指南能解释何时需要运行证据，外部命令未固定版本，且新版宿主走廊与文档基线不同。[Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：将兼容入口、用户旅程与工程实践分开取证，明确把执行结论交给实际检查器和旅程记录。[Q01](#research-q01)

入口和文本分离，doc 可独立演进；目录资源把就近引用留在发包边界里。运行期同步读文件使丢包问题显式抛出，暂无显式错误恢复。简单 frontmatter 解析只识别单行 description，适合该固定正文，不是通用 YAML 解析器。[Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

指南能解释何时需要运行证据，外部命令未固定版本，且新版宿主走廊与文档基线不同。[Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先用一个固定版本插件做一次分层自查，另保存检查器版本与输出。已有同等发布流程时可直接查手册。若技能未加载、外部工具身份不清或证据互相矛盾，暂停依赖该结论并核对原件。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持技能注册和证据路由。评审质量、外部工具表现及兼容性有条件，交接卡为未验证假设。

- 已检查：作者 README、包清单、源码路径 README.md、package.json、cordis.patch.yml、index.js、SKILL.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定包源码与作者声明，未独立确认外部工具真实行为或新版宿主的安装可用性。
- 下一步：固定宿主与 checker 版本，在样例中分别核对加载、证据路由、未运行状态和卸载结果。再以盲评核查交接卡的归因能力。

**分析版本**

- **仓库**：[PerryLink/dsh-plugin-guide](https://github.com/PerryLink/dsh-plugin-guide)
- **版本号**：0.5.12（[固定提交 db20b97](https://github.com/PerryLink/dsh-plugin-guide/tree/db20b9783552cd7a60f741492814b94479bd79de)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

版本绑定的交接卡或可帮助评审者定位结论变化来源，需用同一插件的跨版本盲评检验，尚未实现。[Q05](#research-q05)

固定宿主与 checker 版本，在样例中分别核对加载、证据路由、未运行状态和卸载结果。再以盲评核查交接卡的归因能力。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 24 | 4969 | — | — | 51440 |
| .js | source | 1 | 56 | 32 | 20 | — |
| .mjs | test | 1 | 109 | 96 | 0 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/PerryLink/dsh-plugin-guide/issues?q=is%3Aissue+is%3Aopen)

暂未获取：近30天新建、近30天关闭。

统计日期：2026-12-03。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：插件作者用这份按需指南准备真实发布证据时，哪些检查能由指南引导，哪些仍依赖外部工具或人工运行？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 三层分流如何改变作者的发布准备？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

作者可把发布自查拆成兼容入口、用户旅程和具体工程实践三个证据产物。ENTRY 先问清识别、安装、启动分别有何记录；FLOW 回到有实际环境的用户旅程；BOOST 逐项解释工程实践，无插件总分。与只由维护者阅读一个通用发布清单相比，按需技能把待核问题和对应工具一起带入评审对话，并要求提供命令、产物、环境与日期。可见增量是交接与措辞约束。如果团队已有一份按同样口径落地的固定清单，启用技能主要减少查找步骤；文档本身不能约束模型按规则生成。

#### 证据与依据

**依据 1 · 源码核查**：[SKILL.md:13-38](https://github.com/PerryLink/dsh-plugin-guide/blob/db20b9783552cd7a60f741492814b94479bd79de/SKILL.md#L13-L38)

先读发布清单，三轨对结果适用不同要求。

<details>
<summary>查看原文（26行）</summary>

```text
Read `docs/levels.md` before answering a “which level / is this good?” question.
Before a plugin is published, walk `docs/release-checklist.md`.
It defines the three layers and the difference between a check and advice.
The current host baseline is DSH `0.2.2-rc.3`; the rc.1-line host notes that
still apply (bundle updates, `Session.append` overloads, window regions) are in
`docs/rc3-notes.md`.

## The three layers

1. **ENTRY — can it be recognized, installed, and started?**
   - Checkable compatibility gate.
   - Use `dsh-standards`; do not infer a pass from the manifest alone.
   - `recognized` is not the same as `runtime`; `static` is not a pass.

2. **FLOW — can a user install, configure, use, upgrade, and remove it without
   fighting it?**
   - J1–J8 user journeys.
   - Runtime evidence is required for a runtime claim; `not-run` is not a pass.
   - The flow harness is still a draft; report its limits honestly.

3. **BOOST — does it use Cordis well?**
   - LEV-1–8 practices: effects, inject/get, volatile config, event modes,
     seams, stable prompt prefixes, bounded parallel/jobs, composition.
   - This is a **practice library**, not a grade. It has evidence cards, not a
     plugin-level pass/fail.
   - Never turn BOOST into a certification or a score.
```

</details>

**依据 2 · 源码核查**：[SKILL.md:40-55](https://github.com/PerryLink/dsh-plugin-guide/blob/db20b9783552cd7a60f741492814b94479bd79de/SKILL.md#L40-L55)

交接到外部检查工具并规定 PASS 证据。

<details>
<summary>查看原文（16行）</summary>

```text
## Route the work

- **Run a check:** `npx dsh-standards <plugin-dir> --scope entry --entry-claim static`
  for recognition; add a host/runtime when claiming runtime.
- **Three-layer self-check:** `npx -p dsh-standards dsh-levels <plugin-dir> --format json`.
- **Build or scaffold a plugin:** use the `dsh-primer` skill/CLI. The old
  `dsh-plugin-dev` command belongs to `dsh-primer`, not to this guide.
- **Read the rules:** `dsh-plugin-spec`; **read the guide:** this package;
  **run the checks:** `dsh-standards`.

## Evidence rules

- `static` ≠ `runtime`; `recognized` ≠ `pass`; `not-run` ≠ `pass`.
- A PASS needs a command, artifact, environment, and date.
- BOOST evidence is per practice, not per plugin.
- If evidence is missing, write `not-run`, `not-measured`, or `incomplete`.
```

</details>

#### 缺口

- 缺少同一发布任务对照
  **影响**：未能判断真实降低误报或节省时间的幅度
  **进一步探讨**：用一批带静态成功、运行未开始和有明确运行记录的样例做盲评。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 从 profile 装配到按需技能可见以及卸载，实际链路怎样工作？

**研究主题**：功能与机制、依赖、兼容与流程、工程质量与复用

#### 完整回答

包清单将入口映射到 index.js，Cordis 补丁插入同名模块。入口通过 skills 注入读取包内 SKILL.md，frontmatter 有一行 description 时提取它，缺失或不完整时按完整正文处理，并由 effect 绑定 ctx.skills.register 返回的 disposer。目录型 resourceBase 给宿主处理包内相对引用。Node 可选 peer 只表示 npm 层无须强制安装，实际生效依赖宿主注入。文件丢失时同步读取会抛出，入口没有捕获或下载回退。卸载清理由宿主执行 effect 的约定决定。发布清单包含正文、文档和补丁，清单没有提供本次安装或回滚结果。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:5-19](https://github.com/PerryLink/dsh-plugin-guide/blob/db20b9783552cd7a60f741492814b94479bd79de/package.json#L5-L19)

实际发包声明包含入口、技能正文、文档和补丁。

<details>
<summary>查看原文（15行）</summary>

```text
  "type": "module",
  "main": "index.js",
  "exports": {
    ".": "./index.js",
    "./package.json": "./package.json",
    "./locale/*.json": "./locale/*.json"
  },
  "files": [
    "index.js",
    "SKILL.md",
    "docs",
    "locale/*.json",
    "icon.svg",
    "cordis.patch.yml",
    "README.md",
```

</details>

**依据 2 · 源码核查**：[package.json:59-71](https://github.com/PerryLink/dsh-plugin-guide/blob/db20b9783552cd7a60f741492814b94479bd79de/package.json#L59-L71)

可选 peer 与 dsh.bundle 路由。

<details>
<summary>查看原文（13行）</summary>

```text
  "peerDependencies": {
    "@deepseek-ai/dsh": ">=0.2.2-0 <0.3.0 || >=0.2.3-0 <0.3.0-0"
  },
  "peerDependenciesMeta": {
    "@deepseek-ai/dsh": {
      "optional": true
    }
  },
  "dsh": {
    "manifestVersion": 1,
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
```

</details>

**依据 3 · 源码核查**：[cordis.patch.yml:5-9](https://github.com/PerryLink/dsh-plugin-guide/blob/db20b9783552cd7a60f741492814b94479bd79de/cordis.patch.yml#L5-L9)

Loader 通过模块名解析入口。

```text
- insert:
    # `id`: stable row identifier used by later layers to override this row.
    - id: dsh-plugin-guide
      # `name`: the module the loader imports; resolves to this package's entry (package.json#main → index.js).
      name: dsh-plugin-guide
```

**依据 4 · 源码核查**：[index.js:12-34](https://github.com/PerryLink/dsh-plugin-guide/blob/db20b9783552cd7a60f741492814b94479bd79de/index.js#L12-L34)

skills 依赖与 frontmatter 回退。

<details>
<summary>查看原文（23行）</summary>

```text
export const name = 'dsh-plugin-guide'
export const inject = ['skills']

const packageRoot = dirname(fileURLToPath(import.meta.url))

/**
 * Strip the YAML frontmatter block from SKILL.md and return the description
 * plus the instruction body. A malformed or missing block falls back to the
 * full text as the body.
 *
 * @param text - raw SKILL.md content.
 * @returns parsed description (when the frontmatter carries one) and body.
 */
export function splitFrontmatter(text) {
  const open = /^---\r?\n/.exec(text)
  if (!open) return { description: undefined, body: text }
  const rest = text.slice(open[0].length)
  const close = /\r?\n---[ \t]*(?:\r?\n|$)/.exec(rest)
  if (!close) return { description: undefined, body: text }
  const meta = rest.slice(0, close.index)
  const body = rest.slice(close.index + close[0].length).replace(/^(?:[ \t]*\r?\n)+/, '')
  const match = /^description:[ \t]*(.+?)[ \t]*$/m.exec(meta)
  return { description: match?.[1]?.trim(), body }
```

</details>

**依据 5 · 源码核查**：[index.js:37-56](https://github.com/PerryLink/dsh-plugin-guide/blob/db20b9783552cd7a60f741492814b94479bd79de/index.js#L37-L56)

同步读取、作用域注册、目录资源和 disposer。

<details>
<summary>查看原文（20行）</summary>

```text
/**
 * Register the guide skill. Registration is an effect: the disposer returned
 * by `ctx.skills.register()` removes the contribution on unload.
 * @param ctx - Cordis context with the injected `skills` service.
 */
export function apply(ctx) {
  const skillPath = join(packageRoot, 'SKILL.md')
  const { description, body } = splitFrontmatter(readFileSync(skillPath, 'utf8'))
  ctx.effect(() =>
    ctx.skills.register({
      name: 'dsh-plugin-guide',
      source: 'bundled',
      description:
        description
        ?? 'DSH plugin quality guide: ENTRY, FLOW, and BOOST layers, with check routing and evidence rules.',
      content: body,
      resourceBase: { kind: 'directory', path: packageRoot },
    }),
  )
}
```

</details>

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 新版安全与流程指引扩展后，哪些运行结论仍不能推出？

**研究主题**：缺陷与关键质疑

#### 完整回答

安全指引扩大了静态排查清单，指南仍只把问题交给 dsh-standards；SKILL 给出的命令未锁具体外部检查器版本，外部工具升级可能让同一输入产生不同范围或状态。发布包的 dsh.standards 把三层标成 not-run 或 not-measured，证据全为 null。兼容声明纳入 0.2.3 预发布版本走廊，但技能文本的解释仍以 0.2.2-rc.3 为基线，Workshop 清单也只列该基线；范围差异不能解读成新宿主已验证。作者说明 FLOW 部分旅程尚无运行覆盖，故实际发布仍需单独保存对应旅程结果。

#### 证据与依据

**依据 1 · 源码核查**：[SKILL.md:40-68](https://github.com/PerryLink/dsh-plugin-guide/blob/db20b9783552cd7a60f741492814b94479bd79de/SKILL.md#L40-L68)

外部命令、静态状态以及安全范围声明。

<details>
<summary>查看原文（29行）</summary>

```text
## Route the work

- **Run a check:** `npx dsh-standards <plugin-dir> --scope entry --entry-claim static`
  for recognition; add a host/runtime when claiming runtime.
- **Three-layer self-check:** `npx -p dsh-standards dsh-levels <plugin-dir> --format json`.
- **Build or scaffold a plugin:** use the `dsh-primer` skill/CLI. The old
  `dsh-plugin-dev` command belongs to `dsh-primer`, not to this guide.
- **Read the rules:** `dsh-plugin-spec`; **read the guide:** this package;
  **run the checks:** `dsh-standards`.

## Evidence rules

- `static` ≠ `runtime`; `recognized` ≠ `pass`; `not-run` ≠ `pass`.
- A PASS needs a command, artifact, environment, and date.
- BOOST evidence is per practice, not per plugin.
- If evidence is missing, write `not-run`, `not-measured`, or `incomplete`.
- Do not say “official”, “certified”, “secure”, “recommended”, or “ranked”.

## Boundary

This project is non-official and has no certification, accreditation, security
audit, or market gate. It does not score or rank plugins. When in doubt, link to
the source document and state what was not run.

For plugin security — capabilities, credentials, egress, install scripts, and
supply chain — read `docs/security.md`. The security scope is static and shipped
in `dsh-standards` 1.6.0+; `DSC-15`/`DSC-16`/`DSC-17` can block only under
`--scope security`, `DSC-21` is WARN-only, and runtime security needs a sandbox,
not a checker.
```

</details>

**依据 2 · 源码核查**：[SKILL.md:13-18](https://github.com/PerryLink/dsh-plugin-guide/blob/db20b9783552cd7a60f741492814b94479bd79de/SKILL.md#L13-L18)

技能文本保留 rc.3 基线。

```text
Read `docs/levels.md` before answering a “which level / is this good?” question.
Before a plugin is published, walk `docs/release-checklist.md`.
It defines the three layers and the difference between a check and advice.
The current host baseline is DSH `0.2.2-rc.3`; the rc.1-line host notes that
still apply (bundle updates, `Session.append` overloads, window regions) are in
`docs/rc3-notes.md`.
```

**依据 3 · 源码核查**：[package.json:35-38](https://github.com/PerryLink/dsh-plugin-guide/blob/db20b9783552cd7a60f741492814b94479bd79de/package.json#L35-L38)

engines 声明覆盖部分新预发布版本。

```text
  "engines": {
    "node": ">=24.9.0",
    "dsh": ">=0.2.2-0 <0.3.0 || >=0.2.3-0 <0.3.0-0"
  },
```

**依据 4 · 源码核查**：[package.json:72-85](https://github.com/PerryLink/dsh-plugin-guide/blob/db20b9783552cd7a60f741492814b94479bd79de/package.json#L72-L85)

三层证据均为空。

<details>
<summary>查看原文（14行）</summary>

```text
    "standards": {
      "schema": "dsh-levels/1",
      "entry": {
        "status": "not-run",
        "evidence": null
      },
      "flow": {
        "status": "not-run",
        "evidence": null
      },
      "boost": {
        "status": "not-measured",
        "evidence": null
      }
```

</details>

**依据 5 · 源码核查**：[package.json:105-124](https://github.com/PerryLink/dsh-plugin-guide/blob/db20b9783552cd7a60f741492814b94479bd79de/package.json#L105-L124)

Workshop 独立兼容列表与空生命周期证据。

<details>
<summary>查看原文（20行）</summary>

```text
    "permissions": [
      "filesystem:read"
    ],
    "compatibility": {
      "dshVersions": [
        "0.2.2-rc.3"
      ]
    },
    "capability": {
      "id": "dsh-plugin-guide",
      "kind": "service",
      "invocation": "ctx.skills.get('dsh-plugin-guide') resolves a complete SkillDefinition",
      "expected": "session skill catalog lists dsh-plugin-guide and the loaded body points at docs/levels.md"
    },
    "evidence": {
      "install": null,
      "failureIsolation": null,
      "hotReload": null,
      "remove": null
    }
```

</details>

**依据 6 · 作者声明**：[README.md:213-220](https://github.com/PerryLink/dsh-plugin-guide/blob/db20b9783552cd7a60f741492814b94479bd79de/README.md#L213-L220)

作者披露 FLOW 覆盖不足。

```text
## 已知限制

- **指南不产生判定。** 本包没有 judge 能力：既不能把插件标成 pass，也不能把它标成 fail；判定只来自 `dsh-standards` 实际跑出的结果。
- **FLOW 运行时仍是草案。** `dsh-flow-collect` 生成 `dsh-flow-evidence/2` 证据，运行时覆盖 J1/J2/J4/J6；J3/J5/J7/J8 仍是 static/blocked（部分只到 fixture 级），浏览器渲染没有探针——所以「只跑了几个 journey」必须写成 `not-run`（见 [docs/flow.md](docs/flow.md)）。
- **BOOST 的实测样例是 fixture / 合成采集，另有一条真实 provider 复测。** 都不是生产基线；LEV-3、LEV-6、LEV-7 证据最强，其中 LEV-6 于 2026-11-07 在真实 DeepSeek API 上复测前缀缓存（90.7% vs 0%，构造臂、单包/单模型/单宿主），其余只有 loader/context 级 fixture；没有证据就是 `not-measured`（见 [docs/boost.md](docs/boost.md)）。
- **规则随宿主演进。** 基线是 2026-11-14 的 DSH `0.2.2-rc.3`（npm `next`；`latest` 仍是 `0.2.2-rc.1`）/ Cordis `4.1.0` / Node `>=24.9.0`；历史基线 2026-11-04 为 DSH `0.2.2-alpha.3` / Cordis `4.0.6-alpha.2`，`ctx.menus` 在 `0.2.2-alpha.3` 已移除；`engines.dsh` 自 `0.2.1-alpha.4` 起单独决定版本走廊（见 [docs/levels.md](docs/levels.md)）。
- **`dsh.standards` 占位不是成绩。** `package.json` 里 entry/flow = `not-run`、boost = `not-measured`、`evidence: null`，它只是占位。
- **0.3.x 停在旧形态。** 0.3.x 是 deprecated 的旧产品线；构建/脚手架能力现在在 `dsh-primer`，本包不再提供 CLI。
```

#### 缺口

- 外部 checker 与新版宿主未独立核查
  **影响**：不能将指南覆盖或安装声明升级为实际运行结果
  **进一步探讨**：固定检查器与宿主版本，按旅程分别记录输出。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么情况下值得为固定项目启用指南，它的采用和退出负担是什么？

**研究主题**：效果与总成本、采用判断

#### 完整回答

反复在同一宿主做插件发布评审、团队尚未建立证据口径时，可以在单个固定版本试用。合格产物是作者能交付分层清单和外部检查原件。首次搭建需要选 profile 并核对技能是否出现；后续每次应校对宿主兼容走廊与外部工具版本。仅查一次规则时读包内文档即可免去 profile 变更。退出可移除 profile 中的包，宿主自身保存的历史记录独立于注册撤销。没有时间测量、现金开销或作者实际运维量数据。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:60-93](https://github.com/PerryLink/dsh-plugin-guide/blob/db20b9783552cd7a60f741492814b94479bd79de/README.md#L60-L93)

作者说明安装、确认与移除流程。

<details>
<summary>查看原文（34行）</summary>

````text
## 三步上手

![dsh-plugin-guide 真实终端运行](https://raw.githubusercontent.com/PerryLink/dsh-plugin-guide/main/docs/assets/dsh-plugin-guide-demo.gif)

*本仓库真实运行的动图回放（2026-11-21）。*

1. **安装**（三选一）：

   ```sh
   # git 通道（最新 main）
   dsh plugin --profile web add github:PerryLink/dsh-plugin-guide
   # npm 通道（已发布版本）
   dsh plugin --profile web add dsh-plugin-guide
   # tarball 通道：本仓库 npm pack 后
   dsh plugin --profile web add ./dsh-plugin-guide-<version>.tgz
   ```

   无构建步骤：`index.js` 即发布产物，`SKILL.md` 与 `docs/` 就是技能正文。

2. **让 agent 用一次技能**（技能按需加载，不常驻上下文）：

   ```text
   > 用 dsh-plugin-guide 审一下 ./my-plugin：先给 ENTRY 结论，再说明哪些层是 not-run。
   ```

3. **验证已生效**：

   ```sh
   dsh --profile web --dump-config | grep -A2 'id: dsh-plugin-guide'
   ```

   会话技能目录里应出现 `dsh-plugin-guide`，且技能正文指向 `docs/levels.md`（`package.json#dshWorkshop.capability.expected` 记录的验收形态）。

**卸载**：`dsh plugin --profile web remove dsh-plugin-guide`（或从 profile patch 删掉该行）。注册是 Cordis effect，卸载即撤销，不留残留。
````

</details>

**依据 2 · 作者声明**：[README.md:207-220](https://github.com/PerryLink/dsh-plugin-guide/blob/db20b9783552cd7a60f741492814b94479bd79de/README.md#L207-L220)

作者区分插件退出和宿主数据以及限制。

<details>
<summary>查看原文（14行）</summary>

```text
## 权限与数据

- **权限**：`package.json#dshWorkshop.permissions` 只声明 `filesystem:read`。插件在 `apply()` 时读取包内 `SKILL.md`，技能正文的相对引用通过目录型 `resourceBase` 解析到包内 `docs/`。
- **数据**：不写 workspace、不写 profile 之外的位置；不装遥测、分析、广告或托管账号，也不向 PerryLink 发送任何数据（见 [PRIVACY.md](PRIVACY.md)）。宿主自己的会话/日志存储由宿主控制其保留策略。
- **卸载**：移除包只删代码，不删宿主日志、workspace 文件或你已经产出的文档。

## 已知限制

- **指南不产生判定。** 本包没有 judge 能力：既不能把插件标成 pass，也不能把它标成 fail；判定只来自 `dsh-standards` 实际跑出的结果。
- **FLOW 运行时仍是草案。** `dsh-flow-collect` 生成 `dsh-flow-evidence/2` 证据，运行时覆盖 J1/J2/J4/J6；J3/J5/J7/J8 仍是 static/blocked（部分只到 fixture 级），浏览器渲染没有探针——所以「只跑了几个 journey」必须写成 `not-run`（见 [docs/flow.md](docs/flow.md)）。
- **BOOST 的实测样例是 fixture / 合成采集，另有一条真实 provider 复测。** 都不是生产基线；LEV-3、LEV-6、LEV-7 证据最强，其中 LEV-6 于 2026-11-07 在真实 DeepSeek API 上复测前缀缓存（90.7% vs 0%，构造臂、单包/单模型/单宿主），其余只有 loader/context 级 fixture；没有证据就是 `not-measured`（见 [docs/boost.md](docs/boost.md)）。
- **规则随宿主演进。** 基线是 2026-11-14 的 DSH `0.2.2-rc.3`（npm `next`；`latest` 仍是 `0.2.2-rc.1`）/ Cordis `4.1.0` / Node `>=24.9.0`；历史基线 2026-11-04 为 DSH `0.2.2-alpha.3` / Cordis `4.0.6-alpha.2`，`ctx.menus` 在 `0.2.2-alpha.3` 已移除；`engines.dsh` 自 `0.2.1-alpha.4` 起单独决定版本走廊（见 [docs/levels.md](docs/levels.md)）。
- **`dsh.standards` 占位不是成绩。** `package.json` 里 entry/flow = `not-run`、boost = `not-measured`、`evidence: null`，它只是占位。
- **0.3.x 停在旧形态。** 0.3.x 是 deprecated 的旧产品线；构建/脚手架能力现在在 `dsh-primer`，本包不再提供 CLI。
```

</details>

**依据 3 · 源码核查**：[index.js:37-55](https://github.com/PerryLink/dsh-plugin-guide/blob/db20b9783552cd7a60f741492814b94479bd79de/index.js#L37-L55)

技能条目由 effect 管理，代码范围不删除会话。

<details>
<summary>查看原文（19行）</summary>

```text
/**
 * Register the guide skill. Registration is an effect: the disposer returned
 * by `ctx.skills.register()` removes the contribution on unload.
 * @param ctx - Cordis context with the injected `skills` service.
 */
export function apply(ctx) {
  const skillPath = join(packageRoot, 'SKILL.md')
  const { description, body } = splitFrontmatter(readFileSync(skillPath, 'utf8'))
  ctx.effect(() =>
    ctx.skills.register({
      name: 'dsh-plugin-guide',
      source: 'bundled',
      description:
        description
        ?? 'DSH plugin quality guide: ENTRY, FLOW, and BOOST layers, with check routing and evidence rules.',
      content: body,
      resourceBase: { kind: 'directory', path: packageRoot },
    }),
  )
```

</details>

#### 缺口

- 实际部署和日常维护工时未知
  **影响**：很难判断低频团队是否需要接入
  **进一步探讨**：用同一审批任务比较读固定手册和启用技能的耗时及回退操作。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 什么验证能判断版本绑定的检查交接卡是否值得维护？

**研究主题**：新假设与验证

#### 完整回答

可验证的设计是为每次评审保存一张版本绑定卡，联合记录指南提交、规则版本、检查器版本、宿主版本和各层证据原件，让复核者能指出差异来自规则、宿主还是执行范围。现有技能描述证据组成，清单里的证据占位和外部无版本命令并未完成这种联结。取同一插件的两套宿主配置并故意改变一个外部规则版本，比较普通说明与交接卡在盲评中的结论变更归因准确度、缺证据误报率和人工维护分钟数。若归因无改善或维护抵消收益，应继续保存原有资料，不加新卡片。

#### 证据与依据

**依据 1 · 源码核查**：[SKILL.md:40-55](https://github.com/PerryLink/dsh-plugin-guide/blob/db20b9783552cd7a60f741492814b94479bd79de/SKILL.md#L40-L55)

当前路径给出证据要素但无跨工具共同版本约束。

<details>
<summary>查看原文（16行）</summary>

```text
## Route the work

- **Run a check:** `npx dsh-standards <plugin-dir> --scope entry --entry-claim static`
  for recognition; add a host/runtime when claiming runtime.
- **Three-layer self-check:** `npx -p dsh-standards dsh-levels <plugin-dir> --format json`.
- **Build or scaffold a plugin:** use the `dsh-primer` skill/CLI. The old
  `dsh-plugin-dev` command belongs to `dsh-primer`, not to this guide.
- **Read the rules:** `dsh-plugin-spec`; **read the guide:** this package;
  **run the checks:** `dsh-standards`.

## Evidence rules

- `static` ≠ `runtime`; `recognized` ≠ `pass`; `not-run` ≠ `pass`.
- A PASS needs a command, artifact, environment, and date.
- BOOST evidence is per practice, not per plugin.
- If evidence is missing, write `not-run`, `not-measured`, or `incomplete`.
```

</details>

**依据 2 · 源码核查**：[package.json:119-124](https://github.com/PerryLink/dsh-plugin-guide/blob/db20b9783552cd7a60f741492814b94479bd79de/package.json#L119-L124)

生命周期证据位为空，未实现交接卡。

```text
    "evidence": {
      "install": null,
      "failureIsolation": null,
      "hotReload": null,
      "remove": null
    }
```

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
