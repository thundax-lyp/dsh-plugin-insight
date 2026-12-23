# 游戏工作室预设包

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[5b2b9ba](https://github.com/highho/dsh-game-studio-presets/tree/5b2b9baf0f12ef6caa08fcd17cacf2b0501f4af0)

<!-- BEGIN META -->
[![GitHub ★ 37](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=37&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/highho/dsh-game-studio-presets)
<!-- END META -->

> **功能**：将游戏开发工作流组织成总控、设计、测试等宿主角色预设。

> **亮点**：把测试角色、派发目标和报告要求配在一起，减少重复解释验收格式的工作。[Q01](#research-q01)

> **主要限制**：安装时可混放的技能，卸载时还能保住吗？脚本按整个目标目录清理，必须隔离部署。[Q02](#research-q02)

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
  - [Q01 · 总控如何把测试任务交给 QA？](#detail-section-11)
  - [Q02 · 预设加载是否代表技能和执行约束生效？](#detail-section-12)
  - [Q03 · 何时值得替代手写清单？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：独立团队每轮更新设计文档后，需要测试者交回能逐步执行的回归计划。

手写角色提示并逐项维护测试清单。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力|主要用途|使用条件与边界 |
| ---|---|--- |
| 测试委派|将设计标准交给测试角色|依赖子代理服务 |
| 报告约定|列明未测范围|需人工复核 |

#### 启动与依赖

| 依赖或条件|是否必需|用途|缺失或不满足时 |
| ---|---|---|--- |
| 预设、角色与子代理服务|派发必需|选择 QA|无法委派 |
| 专属技能目录|技能加载必需|读取核心与开发技能|预设可见也可能缺技能 |
| 设计验收条款|形成用例必需|判定预期结果|应先补设计 |

#### 启动步骤

| 步骤|执行者与动作|成功判据或失败处理 |
| ---|---|--- |
| 准备|团队隔离技能目录和项目副本|检查目标不含其他文件 |
| 加载|分别部署技能和预设后新建会话|确认测试角色可选 |
| 委派|让总控按验收条件列用例|核对三类路径 |
| 验收|逐条对照预期结果|漏项退回手工清单 |

#### 成本

| 阶段|现金与资源成本|人工与时间投入|已知条件与未知项 |
| ---|---|---|--- |
| 首次使用|副本与专用目录|核对安装目标|配置时间未知 |
| 持续使用|模型轮次费用未知|复核用例|每稿耗时未知 |
| 失败恢复|可能丢失混放文件|恢复备份并分开移除预设|恢复时间未知 |

#### 效果

| 效果项|当前证据支持|尚不能确定 |
| ---|---|--- |
| 回归计划|配置要求注明未测范围|遗漏率降幅未知 |

> **思考**：安装时可混放的技能，卸载时还能保住吗？脚本按整个目标目录清理，必须隔离部署。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把测试角色、派发目标和报告要求配在一起，减少重复解释验收格式的工作。[Q01](#research-q01)

角色和工作目录解耦方便换角色，目录所有权却未随复制记录，给退出带来风险。

<a id="detail-section-5"></a>

### 1.4 主要限制

安装时可混放的技能，卸载时还能保住吗？脚本按整个目标目录清理，必须隔离部署。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

仅用无写权限的样例项目试写计划，不能隔离技能目录时保留手工模板。[Q02](#research-q02)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

角色组合与文件操作可核实，编号追踪的收益未验证。

- 已检查：作者 README、包清单、源码路径 README.md、package.json、cordis.patch.yml、install.mjs 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：抽查总控至测试角色的派发及部署，不评价其他角色产物。
- 下一步：对同一设计比较三组清单的漏项和复核时间。

**分析版本**

- **仓库**：[highho/dsh-game-studio-presets](https://github.com/highho/dsh-game-studio-presets)
- **版本号**：1.0.0（[固定提交 5b2b9ba](https://github.com/highho/dsh-game-studio-presets/tree/5b2b9baf0f12ef6caa08fcd17cacf2b0501f4af0)）
- **版本日期**：2026-11-13（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

给每条回归用例附设计编号，或能更快发现缺少测试的判据。[Q03](#research-q03)

对同一设计比较三组清单的漏项和复核时间。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 1 | 91 | 64 | 14 | — |
| .md | source | 30 | 4301 | — | — | 36144 |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/highho/dsh-game-studio-presets/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/highho/dsh-game-studio-presets/issues?q=is%3Aissue+created%3A2026-11-23T02%3A56%3A04.089Z..2026-12-23T02%3A56%3A04.089Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/highho/dsh-game-studio-presets/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-23T02%3A56%3A04.089Z..2026-12-23T02%3A56%3A04.089Z)



统计日期：2026-12-23。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：小型游戏团队能否用角色预设把设计验收条件转成可复查的测试计划？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 总控如何把测试任务交给 QA？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

需要反复把设计文档交给测试人员的独立团队，可让总控用 qa 工具派发到 game-qa。作者说明预设提炼自既有工作流；增量是把角色和交接格式固定在宿主配置中。相比每次重写测试提示，测试角色已被要求读取设计文档 H 节，覆盖正常、边界和错误三类用例，列出未测范围与残余风险。没有验收条件时应指出设计缺口。这里规定的是输出要求，实际派发及模型遵守情况仍需人工核验。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:1-4](https://github.com/highho/dsh-game-studio-presets/blob/5b2b9baf0f12ef6caa08fcd17cacf2b0501f4af0/README.md#L1-L4)

上游归属与预设定位。

```text
# 游戏工作室 · DSH Agent 预设包

把 `Claude-Code-Game-Studios` 的 48 个子智能体、37 个技能、11 阶段工作流，
提炼成 **11 套面向不同情景的 DSH agent 预设**。
```

**依据 2 · 源码核查**：[package.json:22-25](https://github.com/highho/dsh-game-studio-presets/blob/5b2b9baf0f12ef6caa08fcd17cacf2b0501f4af0/package.json#L22-L25)

声明补丁。

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    }
```

**依据 3 · 源码核查**：[cordis.patch.yml:1-11](https://github.com/highho/dsh-game-studio-presets/blob/5b2b9baf0f12ef6caa08fcd17cacf2b0501f4af0/cordis.patch.yml#L1-L11)

总控预设入口。

<details>
<summary>查看原文（11行）</summary>

```text
- insert:
  - id: preset-game-studio
    name: '@deepseek-ai/dsh-agent-preset'
    config:
      id: game-studio
      name: 游戏工作室 · 总控
      description: 制作总控视角：路由十一个开发阶段，按需把任务派给设计/程序/QA/叙事/排期专家，产出可拍板的方案。开场先问清阶段与目标。
      order: 100
      plugins:
        - id: persona
          name: '@deepseek-ai/dsh-persona'
```

</details>

**依据 4 · 源码核查**：[cordis.patch.yml:180-185](https://github.com/highho/dsh-game-studio-presets/blob/5b2b9baf0f12ef6caa08fcd17cacf2b0501f4af0/cordis.patch.yml#L180-L185)

子代理目标。

```text
            - id: delegation-qa
              name: '@deepseek-ai/dsh-tool-subagent'
              config:
                provider: spawn
                toolName: qa
                agentPreset: game-qa
```

**依据 5 · 源码核查**：[cordis.patch.yml:592-604](https://github.com/highho/dsh-game-studio-presets/blob/5b2b9baf0f12ef6caa08fcd17cacf2b0501f4af0/cordis.patch.yml#L592-L604)

测试角色。

<details>
<summary>查看原文（13行）</summary>

```text
  - id: preset-game-qa
    name: '@deepseek-ai/dsh-agent-preset'
    config:
      id: game-qa
      name: 游戏工作室 · 测试验收
      description: 证据化质量验证：从 GDD 验收标准反推测试用例，跑构建拿实测证据，输出缺陷清单与放行判定。
      order: 105
      plugins:
        - id: persona
          name: '@deepseek-ai/dsh-persona'
          config:
            prefix: |-
              你是 QA 主管与测试工程师，服务于「测试与 QA」阶段，由 {{model}} 驱动。
```

</details>

**依据 6 · 源码核查**：[cordis.patch.yml:610-624](https://github.com/highho/dsh-game-studio-presets/blob/5b2b9baf0f12ef6caa08fcd17cacf2b0501f4af0/cordis.patch.yml#L610-L624)

输入、纪律和放行结论。

<details>
<summary>查看原文（15行）</summary>

```text
              - 动手前读：目标系统的 GDD 验收标准（章节 H）、`tests/` 既有用例、`docs/` 下的测试计划。
              - 写入测试文件或缺陷报告前，问「我可以将其写入 [文件路径] 吗？」。
              - 不修缺陷：你只发现、复现、定级、归档。修是程序员的活。

              ## 测试纪律
              - **验收标准是唯一真源**：GDD 没写验收标准就是设计的缺陷，报告出来而不是自己猜。
              - 每个用例三类：快乐路径 / 边界条件 / 错误条件。只测快乐路径的测试等于没测。
              - 缺陷报告必须可复现：前置状态、操作步骤、期望、实际、证据（日志/截图/命令输出）、严重度、影响面。
              - 严重度分清：**阻断**（不能继续测试）/ **严重**（功能失效）/ **一般**（体验受损）/ **轻微**（瑕疵）。不要把所有问题都写成严重。
              - 回归清单要能自动跑或逐步可执行，不写「大致检查一下」。
              - 性能问题给数字：帧时间、内存峰值、加载时长，与预算对比。没有预算就先问预算。

              ## 放行判定
              给结论时必须同时给：测了什么 / 没测什么 / 已知缺陷清单 / 残余风险。
              「测过了没问题」不是结论；「X 项通过，Y 项失败，Z 项未覆盖，残余风险为 W」才是。
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 预设加载是否代表技能和执行约束生效？

**研究主题**：依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

不能。测试预设还从独立目录加载核心与开发技能，安装脚本复制后统计文件数，未检查模型是否调用。自定义目录宜用专属绝对路径，避免安装与宿主工作目录不同造成相对路径歧义。安装逐桶覆盖，卸载却递归移除整个目标，混放其他文件会导致损失；移除技能也会留下预设。写前询问是角色文本，配置仍提供文件和命令工具，需独立限制写权限。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:641-648](https://github.com/highho/dsh-game-studio-presets/blob/5b2b9baf0f12ef6caa08fcd17cacf2b0501f4af0/cordis.patch.yml#L641-L648)

平台工具与文件工具。

```text
        - id: tool-bash
          name: '@deepseek-ai/dsh-tool-bash'
          disabled: !!js process.platform === 'win32'
        - id: tool-pwsh
          name: '@deepseek-ai/dsh-tool-pwsh'
          disabled: !!js process.platform !== 'win32'
        - id: tool-fs
          name: '@deepseek-ai/dsh-tool-fs'
```

**依据 2 · 源码核查**：[cordis.patch.yml:656-662](https://github.com/highho/dsh-game-studio-presets/blob/5b2b9baf0f12ef6caa08fcd17cacf2b0501f4af0/cordis.patch.yml#L656-L662)

读取两个技能目录。

```text
          name: '@deepseek-ai/dsh-skill-filesystem'
          config:
            customSkillDirs:
              - !!js (process.env.DSH_GAME_SKILLS || (process.env.USERPROFILE || process.env.HOME) + '/.dsh/game-studio-skills') + '/core'
              - !!js (process.env.DSH_GAME_SKILLS || (process.env.USERPROFILE || process.env.HOME) + '/.dsh/game-studio-skills') + '/build'
        - id: tool-skill
          name: '@deepseek-ai/dsh-tool-skill'
```

**依据 3 · 源码核查**：[install.mjs:21-24](https://github.com/highho/dsh-game-studio-presets/blob/5b2b9baf0f12ef6caa08fcd17cacf2b0501f4af0/install.mjs#L21-L24)

安装路径解析。

```text
// 与 cordis.patch.yml 保持一致：DSH_GAME_SKILLS 优先，否则 ~/.dsh/game-studio-skills
const DEST = process.env.DSH_GAME_SKILLS
  ? resolve(process.env.DSH_GAME_SKILLS)
  : join(homedir(), '.dsh', 'game-studio-skills');
```

**依据 4 · 源码核查**：[install.mjs:59-73](https://github.com/highho/dsh-game-studio-presets/blob/5b2b9baf0f12ef6caa08fcd17cacf2b0501f4af0/install.mjs#L59-L73)

卸载范围与覆盖复制范围不同。

<details>
<summary>查看原文（15行）</summary>

```text
  if (uninstall) {
    if (dryRun) { console.log('\n[dry-run] 将删除上述目录'); return; }
    if (!existsSync(DEST)) { console.log('\n目标不存在，无需卸载。'); return; }
    await rm(DEST, { recursive: true, force: true });
    console.log('\n✓ 已移除部署的技能目录。');
    console.log('  （预设本体仍在 profile 里，如需一并移除请用 plugin_manager remove_bundle）');
    return;
  }

  if (dryRun) { console.log('\n[dry-run] 将把 skills/ 复制到上述目录'); return; }

  // 逐桶覆盖复制，保留目标目录里其他来路的技能
  for (const b of buckets) {
    await cp(join(SRC, b), join(DEST, b), { recursive: true, force: true });
  }
```

</details>

**依据 5 · 源码核查**：[install.mjs:76-88](https://github.com/highho/dsh-game-studio-presets/blob/5b2b9baf0f12ef6caa08fcd17cacf2b0501f4af0/install.mjs#L76-L88)

计数和新会话要求。

<details>
<summary>查看原文（13行）</summary>

```text
  // 回读确认
  let ok = 0;
  for (const b of buckets) {
    const dirs = await readdir(join(DEST, b), { withFileTypes: true }).catch(() => []);
    for (const d of dirs) {
      if (existsSync(join(DEST, b, d.name, 'SKILL.md'))) ok++;
    }
  }
  console.log(`  回读校验：${ok}/${total} 个 SKILL.md 就位`);
  if (ok !== total) { console.error('✗ 部署不完整'); process.exit(1); }

  console.log(`\n下一步：重启 DeepSeek Harness，在「新建会话」里选择预设（如「游戏工作室 · 总控」）。
技能改动需新建会话才会生效；已有会话沿用启动时的版本。`);
```

</details>

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 何时值得替代手写清单？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

仅在隔离目录和受限项目副本中试写计划。已有成熟模板的团队仍需复核判据，额外模型轮次可能抵消便利。可在交接时要求每个用例带设计条目编号，便于发现未覆盖项。用同份设计比较手写清单、原预设和增加编号后的盲审结果，若漏项不减或编号维护更费时就退回原清单。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:615-624](https://github.com/highho/dsh-game-studio-presets/blob/5b2b9baf0f12ef6caa08fcd17cacf2b0501f4af0/cordis.patch.yml#L615-L624)

可按场景类型与未测范围审查质量。

<details>
<summary>查看原文（10行）</summary>

```text
              - **验收标准是唯一真源**：GDD 没写验收标准就是设计的缺陷，报告出来而不是自己猜。
              - 每个用例三类：快乐路径 / 边界条件 / 错误条件。只测快乐路径的测试等于没测。
              - 缺陷报告必须可复现：前置状态、操作步骤、期望、实际、证据（日志/截图/命令输出）、严重度、影响面。
              - 严重度分清：**阻断**（不能继续测试）/ **严重**（功能失效）/ **一般**（体验受损）/ **轻微**（瑕疵）。不要把所有问题都写成严重。
              - 回归清单要能自动跑或逐步可执行，不写「大致检查一下」。
              - 性能问题给数字：帧时间、内存峰值、加载时长，与预算对比。没有预算就先问预算。

              ## 放行判定
              给结论时必须同时给：测了什么 / 没测什么 / 已知缺陷清单 / 残余风险。
              「测过了没问题」不是结论；「X 项通过，Y 项失败，Z 项未覆盖，残余风险为 W」才是。
```

</details>

**依据 2 · 源码核查**：[install.mjs:59-64](https://github.com/highho/dsh-game-studio-presets/blob/5b2b9baf0f12ef6caa08fcd17cacf2b0501f4af0/install.mjs#L59-L64)

退出仍需分开处理技能和预设。

```text
  if (uninstall) {
    if (dryRun) { console.log('\n[dry-run] 将删除上述目录'); return; }
    if (!existsSync(DEST)) { console.log('\n目标不存在，无需卸载。'); return; }
    await rm(DEST, { recursive: true, force: true });
    console.log('\n✓ 已移除部署的技能目录。');
    console.log('  （预设本体仍在 profile 里，如需一并移除请用 plugin_manager remove_bundle）');
```

#### 缺口

- 缺少对照审查记录
  **影响**：每份可执行测试计划的收益未知
  **进一步探讨**：记录遗漏、误报、模型账单和人工复核时间。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
