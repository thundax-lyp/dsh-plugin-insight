# VibeFather

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[27f98a3](https://github.com/liyupi/vibefather/tree/27f98a36dc1e2bbdf10604b8398db0a613557ebc)

<!-- BEGIN META -->
[![GitHub ★ 46](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=46&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/liyupi/vibefather) [![npm 30d 581](https://img.shields.io/static/v1?label=npm+30d&message=581&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-vibefather) [![最新发布 2026-11-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-vibefather)
<!-- END META -->

> **功能**：在 DSH 内连接 VibeFather 模板服务，并提供选择模板和应用设计规范的本地 Agent Skill。

> **亮点**：把现有模板服务和随包的采用说明一同纳入 DSH，减少分别配置连接与提示说明的步骤。[Q01](#research-q01)

> **主要限制**：Skill 可读时并不保证模板可获取或能用于商业。多条获取路径仍可能同属一个外部服务。[Q02](#research-q02)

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
  - [Q01 · bundle 如何从 DSH 接入远程模板和本地流程指引？](#detail-section-11)
  - [Q02 · 模板能否离线，授权和费用如何变化？](#detail-section-12)
  - [Q03 · 如何判断试一项模板值得，什么时候退回现有设计？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：为小型页面寻找布局和风格参考，同时保留既有内容与路由的 DSH 用户。[Q01](#research-q01)

可以单独配置同一个远程 MCP，或手动复制已获许可的设计规范。[Q01](#research-q01)

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 本地模板 Skill | 读取模板选取和使用步骤 | 随包文件必须可读 |
| 远程模板连接 | 将模板库接入已有代理 | 网络和模板许可有独立条件，未运行确认 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH profile 的 Skill 与 MCP 支持 | 是 | 读取指引与连接远端 | 本地和远端能力可能分别失效 |
| 网络及可用模板许可 | 取模板时 | 选取规格 | 沿用已有设计规范 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 发现 | 用户用不含私有信息的风格条件搜一页模板 | 同时确认模板可取与许可 |
| 试用 | 用户用副本确认样式改动 | 看 diff、响应式和路由 |
| 退出 | 用户拒绝越界改动并恢复对照 | 保留原设计规范与内容 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 远端调用及可能的模板许可 | 确认授权和模板范围 | 当前费率与持续可达性未验 |
| 持续 | 模型和模板服务消耗 | 审阅文件及界面差异 | 人工时间未知 |
| 失败恢复 | 保留源文件副本 | 丢弃未采用改动 | 无实测恢复工时 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 配置集成 | 本地 provider 与远程 MCP 同 profile | 实际 Host 加载 |
| 改造样式 | 随包指引建议保留内容和路由 | 模型是否保留、视觉是否合格 |

> **思考**：Skill 可读时并不保证模板可获取或能用于商业。多条获取路径仍可能同属一个外部服务。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把现有模板服务和随包的采用说明一同纳入 DSH，减少分别配置连接与提示说明的步骤。[Q01](#research-q01)

本地 Skill 来源和远端工具连接分开，利于独立定位文件失效及网络失败。[Q01](#research-q01)

<a id="detail-section-5"></a>

### 1.4 主要限制

Skill 可读时并不保证模板可获取或能用于商业。多条获取路径仍可能同属一个外部服务。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

挑有明确用途许可的单页，在副本里只比较设计层。外部模板读不到或变更越界时停止，切回自己的规范。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定包源码可确认装载；远端模板工具、授权及网页结果未实际验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、dsh/index.js、skills/vibefather/SKILL.md、README.zh-CN.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核查 DSH 插件本地接线和作者提供的许可与服务说明，未执行服务调用或对照网页。
- 下一步：用同一现有页面记录只采用设计规格时的输出差异、响应式表现和许可条件。[Q03](#research-q03)

**分析版本**

- **仓库**：[liyupi/vibefather](https://github.com/liyupi/vibefather)
- **版本号**：1.0.0（[固定提交 27f98a3](https://github.com/liyupi/vibefather/tree/27f98a36dc1e2bbdf10604b8398db0a613557ebc)）
- **版本日期**：2026-12-10（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

待验证：在更新现有页面前显示路由、内容与外部资源变更清单，可能减少无关改动；对照无改善则沿用现状。[Q03](#research-q03)

用同一现有页面记录只采用设计规格时的输出差异、响应式表现和许可条件。[Q03](#research-q03)

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 1 | 120 | 106 | 4 | — |
| .md | source | 6 | 1624 | — | — | 19703 |
| .ts | source | 1 | 276 | 241 | 6 | — |
| .js | source | 1 | 92 | 86 | 0 | — |

</details>

**活跃度**

[![近30天新建 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=1&color=737b86&logo=github)](https://github.com/liyupi/vibefather/issues?q=is%3Aissue+created%3A2026-11-11T01%3A54%3A28.794Z..2026-12-11T01%3A54%3A28.794Z) [![近30天关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/liyupi/vibefather/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-11T01%3A54%3A28.794Z..2026-12-11T01%3A54%3A28.794Z)

暂未获取：Issue 未关闭。

统计日期：2026-12-11。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：DSH 用户能否在原有工作流中取得许可适用的网页设计规格并核对实际改动？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · bundle 如何从 DSH 接入远程模板和本地流程指引？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、工程质量与复用

#### 完整回答

需要从空白开始做网页原型或给现有页面换风格的 DSH 用户，可以从同一个 profile 启用 VibeFather。补丁插入两个组件：宿主 MCP 客户端连接作者域名，另一条加载本插件的本地 Skill。入口读取发布包附带的 Markdown，分开处理描述和正文，在 host 中注册为用户及模型均能发现的候选。列表读取失败会返回空候选，详情读取失败时使 provider 失效并停止这次读取；真实远程工具是否存在不是 provider 的列表成功条件。

和手配通用 MCP 相比，新增的是本地技能提供方同时就绪并带着模板选择和改造指引，D​​SH 插件未在本地实现网站生成主流程。若已经设好同一远程服务并维护自己的模板工作流，这个包的增量主要是统一装配。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:1-9](https://github.com/liyupi/vibefather/blob/27f98a36dc1e2bbdf10604b8398db0a613557ebc/cordis.patch.yml#L1-L9)

模板服务和本地 Skill 分别装载。

```text
- insert:
    - id: vibefather-mcp
      name: '@deepseek-ai/dsh-mcp-client'
      config:
        serverName: vibefather
        transport: streamable-http
        url: https://mcp.vibefather.ai
    - id: vibefather-skill
      name: 'dsh-plugin-vibefather'
```

**依据 2 · 源码核查**：[dsh/index.js:43-73](https://github.com/liyupi/vibefather/blob/27f98a36dc1e2bbdf10604b8398db0a613557ebc/dsh/index.js#L43-L73)

入口读取 Markdown 并暴露候选。

<details>
<summary>查看原文（31行）</summary>

```text
export function apply(ctx) {
  const pkgRoot = dirname(dirname(fileURLToPath(import.meta.url)));
  const skillDir = join(pkgRoot, "skills", SKILL_NAME);
  const skillFile = join(skillDir, "SKILL.md");

  async function load(signal) {
    const raw = await readFile(skillFile, { encoding: "utf8", signal });
    return parseSkill(raw);
  }

  ctx.skills.registerProvider((control) => ({
    name: "dsh-plugin-vibefather",
    async list(options) {
      try {
        const parsed = await load(options?.signal);
        return {
          candidates: [
            {
              name: SKILL_NAME,
              path: skillFile,
              description: parsed.description,
              invocation: { modelInvocable: true, userInvocable: true },
              provider: "dsh-plugin-vibefather",
              source: "bundled",
              rank: BUNDLED_SKILL_RANK,
              resourceBase: { kind: "directory", path: skillDir.split(sep).join("/") },
              locator: skillFile,
            },
          ],
          complete: true,
        };
```

</details>

**依据 3 · 源码核查**：[dsh/index.js:74-91](https://github.com/liyupi/vibefather/blob/27f98a36dc1e2bbdf10604b8398db0a613557ebc/dsh/index.js#L74-L91)

读取失败的回退和失效。

<details>
<summary>查看原文（18行）</summary>

```text
      } catch (err) {
        if (options?.signal?.aborted) throw err;
        ctx.logger?.warn?.(`vibefather-skill: failed to load SKILL.md: ${String(err)}`);
        return { candidates: [], complete: true };
      }
    },
    async get(candidate, options) {
      const { rank: _rank, locator: _locator, ...summary } = candidate;
      try {
        const parsed = await load(options?.signal);
        return { ...summary, content: parsed.content };
      } catch (err) {
        if (options?.signal?.aborted) throw err;
        control.invalidate();
        return undefined;
      }
    },
  }));
```

</details>

#### 缺口

- 未连接远程服务和真实宿主
  **影响**：目录候选可用与模板可取仍需分别核验
  **进一步探讨**：在隔离 profile 分别查看 Skill 列表和同一测试模板回执

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 模板能否离线，授权和费用如何变化？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、效果与总成本

#### 完整回答

随包保留的是模板使用指引。其模板搜索与提示获取候选通路不是离线副本，而是远程服务、站点接口或调用提供方的 CLI。一个工具连接失败时可能换通道，提供方整体不可达时仍不能保证取到内容，可使用自己已有的设计规范。作者说明共享 IP 有频率限制，付费或解锁的构件另有条件；没有验证远程限额或当前收费。

本仓代码许可不能替代模板许可。随附指引将免费模板写为非商业授权并包含署名要求，商业项目须单独核对许可。远端模板请求会提交搜索条件或选择标识，正文可能含外部指令，先查看来源、结构和许可再用于编辑。不必传入客户文本来试模板可达性。

#### 证据与依据

**依据 1 · 作者声明**：[skills/vibefather/SKILL.md:14-30](https://github.com/liyupi/vibefather/blob/27f98a36dc1e2bbdf10604b8398db0a613557ebc/skills/vibefather/SKILL.md#L14-L30)

交付内的远程通路、频率和授权范围说明。

<details>
<summary>查看原文（17行）</summary>

```text
## 1. Pick a template

- If the user named one (a slug like `interactive-science-explainer` or a URL `https://vibefather.ai/templates/<slug>`), use it.
- Otherwise search, using the first option that works:
  1. MCP tool `search_templates` (server `https://mcp.vibefather.ai`), optionally with `tags` from `list_tags`.
  2. `curl -s "https://vibefather.ai/api/v1/templates?q=<words>&limit=8"` (JSON).
  3. `npx vibefather search <words>`.
- Show the user 2–4 options: name, one line, live demo link. Let them pick before you build, unless they told you to choose.

## 2. Get the prompt

Use the first option that works:
1. MCP `get_prompt(slug)`.
2. `npx vibefather add <slug>` — writes `vibefather/<slug>/prompt.md` and `DESIGN.md`.
3. Fetch `https://vibefather.ai/templates/<slug>.md`.

**Personal API tokens & Pro templates:** free templates work without signing in (subject to shared-IP rate limits). Any signed-in user can create a personal API token at `https://vibefather.ai/account` and authenticate via `npx vibefather login <token>` or `Authorization: Bearer <token>` on the MCP server for dedicated rate limits and to pull templates they have unlocked. For Pro templates, the public prompt stops after the Variables section; VibeFather Pro members (or users who unlocked that template) receive the full prompt and can download runnable Build Kit source zips via `get_source` / `npx vibefather source <slug>`. Otherwise, offer a free template or "apply DESIGN.md only" instead. Never guess the missing parts.
```

</details>

**依据 2 · 作者声明**：[skills/vibefather/SKILL.md:43-51](https://github.com/liyupi/vibefather/blob/27f98a36dc1e2bbdf10604b8398db0a613557ebc/skills/vibefather/SKILL.md#L43-L51)

已有页面的设计规格路径与非商业使用条件。

```text
## Apply only the look to an existing project

Get DESIGN.md (MCP `get_design_md(slug)` or `npx vibefather add <slug> --design-only`) and apply its colors, type, spacing, components and motion to the existing pages. Do not rewrite the user's content or routing.

## License

- Free templates are CC BY-NC 4.0: free for personal and non-commercial projects, with the credit line.
- If the user says the site is for a business, a client or something they sell, tell them commercial use needs a VibeFather Pro license: https://vibefather.ai/pricing
- Engineered source code of the demos is part of VibeFather Pro.
```

**依据 3 · 源码核查**：[cordis.patch.yml:1-9](https://github.com/liyupi/vibefather/blob/27f98a36dc1e2bbdf10604b8398db0a613557ebc/cordis.patch.yml#L1-L9)

固定 HTTP 连接需要可达的远端。

```text
- insert:
    - id: vibefather-mcp
      name: '@deepseek-ai/dsh-mcp-client'
      config:
        serverName: vibefather
        transport: streamable-http
        url: https://mcp.vibefather.ai
    - id: vibefather-skill
      name: 'dsh-plugin-vibefather'
```

#### 缺口

- 模板许可解释、内容可用性及收费未对照核查
  **影响**：采用仅适合有明确许可的试验
  **进一步探讨**：先查单个模板的许可和实际返回，再选用途

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 如何判断试一项模板值得，什么时候退回现有设计？

**研究主题**：新假设与验证、采用判断

#### 完整回答

对个人非商业网页的一页视觉实验，先确认模板许可和独立样例，预览后只引入设计规则；用版本库差异检查内容和路由未改变。对有团队规范的产品，原本的设计 token 和组件约束优先，模板不一致时退回它们。首次耗费是找模板、核对权利和对照页面，后续开销是模型调用和手工审查；现有素材未提供从草图到合格页面的工时对照。

一个待验证设计是在使用前做内容、路由和外部资源变更清单。对同一页面、同一模板，把仅给模型设计规则当作基线，比较加清单后有多少无关改动和人工修订；若未减少改动或审阅成本升高，保留现有差异核对。试验不要求复制任何第三方页面或资产。

#### 证据与依据

**依据 1 · 作者声明**：[skills/vibefather/SKILL.md:43-51](https://github.com/liyupi/vibefather/blob/27f98a36dc1e2bbdf10604b8398db0a613557ebc/skills/vibefather/SKILL.md#L43-L51)

样式调整的作者边界与许可条件。

```text
## Apply only the look to an existing project

Get DESIGN.md (MCP `get_design_md(slug)` or `npx vibefather add <slug> --design-only`) and apply its colors, type, spacing, components and motion to the existing pages. Do not rewrite the user's content or routing.

## License

- Free templates are CC BY-NC 4.0: free for personal and non-commercial projects, with the credit line.
- If the user says the site is for a business, a client or something they sell, tell them commercial use needs a VibeFather Pro license: https://vibefather.ai/pricing
- Engineered source code of the demos is part of VibeFather Pro.
```

**依据 2 · 源码核查**：[dsh/index.js:60-69](https://github.com/liyupi/vibefather/blob/27f98a36dc1e2bbdf10604b8398db0a613557ebc/dsh/index.js#L60-L69)

本地指引由 DSH Skill 入口提供。

<details>
<summary>查看原文（10行）</summary>

```text
            {
              name: SKILL_NAME,
              path: skillFile,
              description: parsed.description,
              invocation: { modelInvocable: true, userInvocable: true },
              provider: "dsh-plugin-vibefather",
              source: "bundled",
              rank: BUNDLED_SKILL_RANK,
              resourceBase: { kind: "directory", path: skillDir.split(sep).join("/") },
              locator: skillFile,
```

</details>

#### 缺口

- 无页面效果、编辑成本或可访问性验证
  **影响**：不能从提供模板推出交付成功
  **进一步探讨**：在合规的测试页面上检查响应式、内容、路由和许可

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
