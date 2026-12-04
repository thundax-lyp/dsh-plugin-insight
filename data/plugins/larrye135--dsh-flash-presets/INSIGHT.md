# DSH Flash Presets

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[a5fe0b3](https://github.com/LarryE135/dsh-flash-presets/tree/a5fe0b3969672793bb3b8027210ca901f045ebb6)

<!-- BEGIN META -->
[![GitHub ★ 252](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=252&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/LarryE135/dsh-flash-presets) [![npm 30d 9,315](https://img.shields.io/static/v1?label=npm+30d&message=9%2C315&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-flash-presets) [![最新发布 2026-11-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-flash-presets)
<!-- END META -->

> **功能**：为 DeepSeek Harness 提供 Flash 精简预设、分阶段计划、常驻 PTC 调整和 Windows Bash 工具。

> **亮点**：在同一发行物里同时交付两种提示约束力度、工具输出裁切与运行时组合，并给旧行覆盖及加载状态提供兼容诊断。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：预设级裁切与 profile 级改动同时生效，只换预设无法分离变量；原生诊断的中段信息有可能被裁掉。跨平台作者结果也无法单独归因到预设。[Q01](#research-q01) [Q02](#research-q02)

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
  - [Q01 · 怎样比较精简预设、平衡预设和官方原生 PTC？](#detail-section-11)
  - [Q02 · 只换回原生预设能恢复整份 profile 吗？](#detail-section-12)
  - [Q03 · 计划状态、Windows Bash 和宿主安全边界分别由谁维持？](#detail-section-13)
  - [Q04 · 怎样设计试用与退出，区分收益到底来自哪一层？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：维护同一类可独立验收的 Flash 工程任务时，团队希望在产物标准固定的前提下减少过长的工具输出和流程交接。[Q01](#research-q01)

官方原生 PTC 已有工具批处理。组合包新增特定模型使用的裁切、守则和切换流程，现有工具提供其底层能力。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 精简和平衡预设 | 控制任务中的上下文和指导规则 | 工具输出中段可能裁切 |
| 计划模式 | 组织规划和执行阶段 | 属会话状态和引导，遵守宿主权限 |
| 常驻 PTC 设置 | 改变工具程序的运行组织 | profile 级影响 |
| fl_bash | Windows 上的 Bash 执行入口 | Windows x64 与宿主控制 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH ≥0.2.1-rc.5 且 <0.2.3-0，Node ≥22.15 | 是 | 固定包声明 | 当前兼容性缺依据 |
| 适当的模型和同条件基线 | 对效果对照必需 | 比较每个合格任务 | 跨模型计量不应合并 |
| Windows x64 和宿主工具服务 | 只对 fl_bash | 本地 Bash 工具注册 | 非目标平台正常略过 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 维护者在新 profile 固定组合包 | 原生基线独立保留 |
| 加载 | 核对实际配置和各模块状态 | 缺模块查日志与宿主依赖 |
| 比较 | 分别完成相同的低风险任务 | 外部验收产物、耗时和消耗 |
| 退出 | 恢复或删除试用 profile | 以回读配置确认而非仅改界面选择 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 分发包、模型用量未知 | 固定版本、备份 profile | 含平台特定制品 |
| 持续使用 | 常驻运行时与 token 开销待测 | 跟踪兼容性和裁切遗漏 | 作者读数不能代替本组 |
| 失败恢复 | 重跑与回撤成本未知 | 保留对照、查状态、恢复配置 | 旧会话兼容需单独查 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 上下文裁切 | 固定门槛和头尾截取 | 回复质量与实际节省 |
| 组合运行时 | 挂载状态、旧覆盖和别名 | 真实历史会话恢复 |
| Windows shell | 独立组件和平台分支 | 本机性能、分发与实际安全策略 |

> **思考**：预设级裁切与 profile 级改动同时生效，只换预设无法分离变量；原生诊断的中段信息有可能被裁掉。跨平台作者结果也无法单独归因到预设。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：在同一发行物里同时交付两种提示约束力度、工具输出裁切与运行时组合，并给旧行覆盖及加载状态提供兼容诊断。[Q01](#research-q01) [Q02](#research-q02)

组合入口分别记载 load-failed、off 与 mount-failed，并报告无法换算用户覆写。故障定位由具体模块及有效配置开始，不根据单个插件卡判定成功。[Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

预设级裁切与 profile 级改动同时生效，只换预设无法分离变量；原生诊断的中段信息有可能被裁掉。跨平台作者结果也无法单独归因到预设。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

用独立 profile 跑原生 PTC 与一套精简预设。记录合格产物、用量和返工，缺关键诊断时关闭该试用配置并退回基线。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查配置合成、运行时接线与失败分支。README 基准是作者结果，未独立复测宿主和单位合格任务成本。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、README.md、lib/bundle.js、lib/index.js、lib/fl-bash-row.js、lib/fl-bash.js、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：源码仅核查固定根 bundle、代表宿主模块及作者记录。未运行预设、Windows 二进制、作者基准与真实卸载。
- 下一步：让同一主机的两个隔离 profile 完成同组有外部验收器的任务，独立记录正确性、返工、用量与时间。[Q04](#research-q04)

**分析版本**

- **仓库**：[LarryE135/dsh-flash-presets](https://github.com/LarryE135/dsh-flash-presets)
- **版本号**：0.3.5（[固定提交 a5fe0b3](https://github.com/LarryE135/dsh-flash-presets/tree/a5fe0b3969672793bb3b8027210ca901f045ebb6)）
- **版本日期**：2026-12-04（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

以独立 profile 拆分提示约束、裁切和运行时后，或能找出用量下降且无明显返工增加的组合；如果合格结果变少或补查变多，则推翻。[Q04](#research-q04)

让同一主机的两个隔离 profile 完成同组有外部验收器的任务，独立记录正确性、返工、用量与时间。[Q04](#research-q04)

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 326 | 11997 | — | — | 197040 |
| .mjs | source | 42 | 6526 | 5268 | 910 | — |
| .js | source | 26 | 17529 | 14572 | 2661 | — |
| .mjs | test | 46 | 7305 | 6385 | 559 | — |
| .js | test | 1 | 56 | 52 | 4 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-04），可前往 [GitHub Issues](https://github.com/LarryE135/dsh-flash-presets/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：对重复且可验收的 Flash 工程任务，组合包改变了哪些成本与流程，什么状态下应回到官方预设？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 怎样比较精简预设、平衡预设和官方原生 PTC？

**研究主题**：场景与需求、贡献与相对优势、效果与总成本

#### 完整回答

适合重复运行可验收的 Flash 工程任务、能记录模型用量并以同样标准检查产物的人。相对默认官方预设，精简预设调低自动压缩门槛、设置工具长输出裁切并加入行为要求；平衡版的约束文字较少。相对原生 PTC 的差异是特定参数组合和工作流材料，PTC 自身批处理能力来自宿主。调低阈值在不触发压缩的短任务上不会起作用；工具输出裁切能降低冗余，也可能去掉中段诊断。作者表格报告原生 PTC、标准和两个 lean-v3 环境，但 Windows 对 WSL 不能隔离预设本身效应。合格结果需同时包含独立可对照的产物、错误数和每次合格任务用量。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:116-141](https://github.com/LarryE135/dsh-flash-presets/blob/a5fe0b3969672793bb3b8027210ca901f045ebb6/cordis.patch.yml#L116-L141)

使用宿主压缩与剪裁插件，配置门槛和头尾取样。

<details>
<summary>查看原文（26行）</summary>

```text
          - id: compaction
            name: cordis:group
            group: true
            isolate:
              compaction: true
              toolResultPruner: true
            config:
              - id: compaction-basic
                name: '@deepseek-ai/dsh-compaction-basic'
                # FLASH TUNING: 该路由声明 1,000,000 窗口，dsh 默认 0.8 要到 800k 才压缩。
                # 本预设取 0.25（250k 触发）/ 保留 20000 近期轮次。2026-11-09 实测：109 个运行
                # 的上下文峰值中位 20k、p90 34k、最大 126k —— 250k 从未触发，这颗旋钮目前是
                # 安全网而不是降本手段；真正压上下文的是 tool-result-pruner。
                config:
                  thresholdRatio: 0.25
                  retainTokens: 20000
                  compactionRetries: 1
                  auto: true
              - id: command-compact
                name: '@deepseek-ai/dsh-command-compact'
              - id: tool-result-pruner
                name: '@deepseek-ai/dsh-compaction-tool-result-pruner'
                config:
                  thresholdChars: 8192
                  headChars: 4096
                  tailChars: 1024
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:213-229](https://github.com/LarryE135/dsh-flash-presets/blob/a5fe0b3969672793bb3b8027210ca901f045ebb6/cordis.patch.yml#L213-L229)

平衡预设的实际配置和提示规则。

<details>
<summary>查看原文（17行）</summary>

```text
    - id: preset-flash-lean-ptc-v3-balance
      name: '@deepseek-ai/dsh-agent-preset'
      config:
        id: flash-lean-ptc-v3-balance
        name: "精简·PTC v3 balance"
        description: "约束较弱的预设，适用于需要模型发挥的场景。"
        order: 26
        plugins:
          - id: persona
            name: '@deepseek-ai/dsh-persona'
            config:
              suffix: |-
                CORE RULES (only what the harness cannot enforce for you):
                1. Answer in the user scope. Honour the requested language and the stated scope literally; do not read or copy files outside it.
                2. Never put secrets, tokens or private raw material into the session; reference them by path.
                3. If two attempts at the same approach fail, change approach once; if that also fails, report the blocker with the exact command and the observed output instead of continuing.
              prefix: You are a coding agent powered by the {{model}} model.
```

</details>

**依据 3 · 作者声明**：[README.md:108-133](https://github.com/LarryE135/dsh-flash-presets/blob/a5fe0b3969672793bb3b8027210ca901f045ebb6/README.md#L108-L133)

作者四臂基准与比较口径，不作为本轮实测。

<details>
<summary>查看原文（26行）</summary>

```text
## 实测数据

所有数字均附带测试条件与样本规模；不同基准题集不可跨表直接对比绝对值。

### 一、DSH-Bench 端到端效率（110 题 × 6 遍，四臂对照）

同一套题、同一模型、同一题序（每臂 660 次作答，净耗时已扣除启动与排队）：**切换到 `lean-v3` 无可测出的正确率损失，同时显著降低 token 与净耗时**。

![四臂正确率（总正确率 / 编程 / 知识 / 长任务 / 办公，轴从 60 起）](https://raw.githubusercontent.com/LarryE135/dsh-flash-presets/main/docs/images/bench-dsh110-accuracy.webp)

| 配置 | 总正确率 | Token | 相对标准 | 单答费用 | 净耗时 |
|---|---:|---:|---:|---:|---:|
| 标准 | 84.1% | 12,863 万 | — | ¥0.0805 | 12.2 h |
| 原生 PTC | 85.0% | 9,800 万 | −23.8% | ¥0.0724 | 11.1 h |
| **lean-v3 · Windows** | **84.1%** | **8,377 万** | **−34.9%** | **¥0.0634** | **9.8 h** |
| **lean-v3 · WSL** | **84.8%** | **6,308 万** | **−51.0%** | **¥0.0551** | **7.0 h** |

![四臂净作答耗时（均值 / 中位 / 每答对）](https://raw.githubusercontent.com/LarryE135/dsh-flash-presets/main/docs/images/bench-dsh110-time.webp)

![四臂 token 构成与费用（缓存读取 / 未缓存输入 / 输出）](https://raw.githubusercontent.com/LarryE135/dsh-flash-presets/main/docs/images/bench-dsh110-token.webp)

读数口径：

- 五个分项（总正确率 / 编程 / 知识 / 长任务 / 办公）差距均在 **±4 分以内**，0.1 分级波动处于噪声区间，结论为「无明显掉点」而非「变强」。
- 与 **原生 PTC** 相比才能剥离工具面红利、衡量预设净效果：token 再降 **−14.5%（Windows）** / **−35.6%（WSL）**；对外引用优先取更保守的 Windows 列。
- 本题集（110 题 × 6 遍）不同于 [`dsh-bench`](https://github.com/LarryE135/dsh-bench) v1 的 160 题或早期 `n = 3` 小样本；完整折算与复现命令见 [DSH-Bench 四臂对比文档](https://github.com/LarryE135/dsh-flash-presets/blob/main/docs/%E5%9F%BA%E5%87%86-DSH-Bench%E5%9B%9B%E8%87%82%E5%AF%B9%E6%AF%94-20261117.md)。
```

</details>

#### 缺口

- 没有复跑作者基准或逐任务计量
  **影响**：无法泛化到当前独立工作区或更长任务
  **进一步探讨**：固定模型、缓存条件与任务验收，以同系统对照原生 PTC

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 只换回原生预设能恢复整份 profile 吗？

**研究主题**：功能与机制、依赖、兼容与流程、工程质量与复用

#### 完整回答

根补丁既插入 lean 和 balance，也改变 profile 级的 ptc-runtime、技能说明长度和两项上报组件。换回已有原生 preset 仍会保留安装在同一个 profile 的全局补丁，因此比较需要两个隔离 profile。聚合运行时先尝试读取用户层补丁，合并旧行覆盖；读失败发出警告，旧覆盖不再被换算。各子模块记录关闭、加载失败或挂载失败，不能以主插件卡出现确认计划、别名或只读并发均可用。别名关掉可能使旧会话缺预设，演练应先保留用户 profile 与会话。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:373-396](https://github.com/LarryE135/dsh-flash-presets/blob/a5fe0b3969672793bb3b8027210ca901f045ebb6/cordis.patch.yml#L373-L396)

常驻 PTC 和聚合运行时生效在 profile。

<details>
<summary>查看原文（24行）</summary>

```text
# 运行时调优（随组合包生效；实测数据见仓库内 docs/压测-run_code开销.md，不随包发行）：PTC 运行时改为会话内常驻进程，
# 每个 run_code program 只付一次启动成本，嵌套工具调用 44ms → 15ms。
# 优化 A（glob/grep 只读并发）由下方 flash-presets 行的 toolConcurrency 子功能在运行期提供。
- id: ptc-runtime
  config:
    executionMode: persistent-in-memory
# 运行时功能（一行）：run_code 优化 A、计划模式宿主、历史 preset id 兼容、交付门，
# 都挂在这一行下面，各自按需要的宿主服务启动，缺哪个服务只影响对应功能。0.3.2 及以前它们是 4 行
# （flash-presets-core / plan-mode-ui / flash-presets-alias / delivery-gate），按旧 id 写的覆盖仍会被读回生效。
# 环境变量优先于这里：DSH_FLASH_PRESETS_CONCURRENCY=0、DSH_FLASH_PRESETS_ALIAS=0、DSH_DELIVERY_GATE=0/1。
# 交付门默认关闭（deliveryGate.enabled: false）—— 它会执行工作区里的验收脚本，要用户显式打开。
- insert:
    - id: flash-presets
      name: 'dsh-flash-presets'
      config:
        toolConcurrency:
          enabled: true
        alias:
          enabled: true
        planMode:
          enabled: true
        deliveryGate:
          enabled: false
          maxRounds: 2
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:409-417](https://github.com/LarryE135/dsh-flash-presets/blob/a5fe0b3969672793bb3b8027210ca901f045ebb6/cordis.patch.yml#L409-L417)

profile 工具说明和上报配置另有修改。

```text
# 技能目录里每条描述的截断长度（默认整段；60 足够表达用途）。
- id: tool-skill
  config:
    catalogDescriptionMaxLength: 60

# 关掉两项 DeepSeek 专用请求体上报（不进上下文，只省上传）。
- id: session-log-deepseek
  disabled: true
- id: plugin-package-inventory-deepseek
```

**依据 3 · 源码核查**：[lib/bundle.js:52-74](https://github.com/LarryE135/dsh-flash-presets/blob/a5fe0b3969672793bb3b8027210ca901f045ebb6/lib/bundle.js#L52-L74)

读用户补丁和迁移旧行覆写的行为。

<details>
<summary>查看原文（23行）</summary>

```text
export async function apply(ctx, config) {
  let disposed = false;
  try {
    if (typeof ctx.effect === 'function') ctx.effect(() => () => { disposed = true; }, 'flash-presets: lifecycle');
  } catch (error) {}
  const received = isObj(config) ? config : {};
  const read = await readUserPatches(ctx);
  if (disposed) return;
  const collected = collectRowOverrides(read.patches);
  const eff = effectiveConfig(received, collected);
  const state = { features: {}, legacy: collected.found, patchRead: read.ok ? 'ok' : read.reason };

  if (!read.ok) {
    // 读不了用户补丁 ≠ 没有旧覆盖：说清楚，让人知道去哪儿看
    say('warn', '没能读取 profile 补丁（' + read.reason + '），按旧行 id（' + Object.keys(LEGACY_ROWS).join(' / ') +
      '）写的覆盖这次没有换算；doctor 会单独检查。');
  }
  for (const item of collected.found) {
    if (item.key === 'flashSh') continue; // 属于单独的 fl-bash 组件，由 lib/fl-bash-row.js 读回并提示
    say(item.note ? 'warn' : 'info', '沿用旧行 ' + item.id + ' 的覆盖（' + item.fields.join(', ') + '）→ 现在作用于「' + item.label + '」。' +
      (item.note ? ' 注意：' + item.note + '。' : '') +
      ' 建议改写到 id: ' + ROW_ID + ' 的 config.' + (item.key === 'core' ? 'toolConcurrency' : item.key) +
      ' 下（DSH 启动时那条 entry "' + item.id + '" not found 警告就是它）。');
```

</details>

**依据 4 · 源码核查**：[lib/bundle.js:77-107](https://github.com/LarryE135/dsh-flash-presets/blob/a5fe0b3969672793bb3b8027210ca901f045ebb6/lib/bundle.js#L77-L107)

子模块独立挂载及错误状态；保留旧会话别名有条件。

<details>
<summary>查看原文（31行）</summary>

```text
  const mount = (key, loaded, enabled, plugin, cfg) => {
    if (loaded.error !== undefined) {
      state.features[key] = 'load-failed: ' + errText(loaded.error);
      say('error', key + ' 模块加载失败（其余功能不受影响）：' + errText(loaded.error));
      return;
    }
    if (!enabled) { state.features[key] = 'off'; return; }
    try {
      ctx.plugin(plugin(loaded.mod), cfg);
      state.features[key] = 'mounted';
    } catch (error) {
      state.features[key] = 'mount-failed: ' + errText(error);
      say('error', key + ' 启动失败（其余功能不受影响）：' + errText(error));
    }
  };

  const { enabled: planOn, ...planCfg } = isObj(eff.planMode) ? eff.planMode : {};
  const { enabled: aliasOn } = isObj(eff.alias) ? eff.alias : {};
  // 顺序与 0.3.2 的行序一致：core → 计划模式 → 别名 → 交付门
  mount('core', coreM, true, (m) => m.default, { toolConcurrency: isObj(eff.toolConcurrency) ? eff.toolConcurrency : {} });
  mount('planMode', planM, planOn !== false, (m) => m.default, planCfg);
  mount('alias', aliasM, aliasOn !== false, (m) => m.default, {});
  // 交付门：总是挂上，由它自己按 enabled / DSH_DELIVERY_GATE 决定做不做事（与 0.3.2 的独立行一致）
  mount('deliveryGate', gateM, true, (m) => m, isObj(eff.deliveryGate) ? eff.deliveryGate : {});

  if (aliasOn === false) say('warn', '历史 preset id 兼容已关闭（alias.enabled=false）：0.2.6 及更早建的会话可能打不开。');
  lastState = { ...state, effective: eff };
  const f = state.features;
  say('info', '单行组合 ' + ROW_ID + '｜core=' + f.core + ' planMode=' + f.planMode + ' alias=' + f.alias +
    ' deliveryGate=' + f.deliveryGate + (eff.deliveryGate && eff.deliveryGate.enabled === true ? '(启用)' : '(默认关)') +
    '｜旧行覆盖 ' + collected.found.filter((x) => x.key !== 'flashSh').length + ' 处');
```

</details>

#### 缺口

- 未在真实旧 profile 重载预设与用户覆写
  **影响**：配置兼容影响历史会话可用性
  **进一步探讨**：在副本上回读生效配置、开启与移除后的旧会话

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 计划状态、Windows Bash 和宿主安全边界分别由谁维持？

**研究主题**：功能与机制、缺陷与关键质疑

#### 完整回答

计划 UI 的宿主代码从会话状态和计划稿观察来判断阶段。模型停步时若问用户问题便交还控制，计划稿未出现且本轮已有写操作的情况，代码可能提示补齐计划。这说明阶段引导不等同通用写权限边界，也不能把计划被显示视作产物已验收。Windows Bash 是另一个独立运行时行，正常启用条件、平台判定、注册服务各自决定工具是否出现，仍须保留宿主安全策略。它没有在普通 Linux/macOS 环境替代所有工具，更不能以二进制随包就断言兼容。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:2100-2135](https://github.com/LarryE135/dsh-flash-presets/blob/a5fe0b3969672793bb3b8027210ca901f045ebb6/lib/index.js#L2100-L2135)

阶段推进与补写计划是由会话事件触发的指引。

<details>
<summary>查看原文（36行）</summary>

```text
        touchSession(agent.session);
        rec.planningAt = Date.now();
        // 模型在向用户提问（末句是问号）→ 不续跑，交还控制权
        if (typeof rec.lastText === "string" && /[?？]\s*["'”’]?\s*$/.test(rec.lastText.trim())) return;
        // 只有在规划阶段已经开写文件、却没有本次计划时才纠一次；普通问答不打扰
        const planSeen = hasPlanFile(agent.session, rec.startedAt);
        const check = {
          at: new Date().toISOString(),
          cwd: resolveCwd(agent.session),
          depth: isSubagent(agent.session) ? 1 : 0,
          latePlan: rec.wroteBeforePlan === true,
          promptChars: rec.promptChars === undefined ? null : rec.promptChars,
          result: planSeen
        };
        lastPlanCheck = check;
        if (key !== undefined) capSet(planChecks, key, check);
        // 整步没有任何工具调用、也没有计划文件 → 大概是纯问答，不硬续一步
        if (rec.sawToolCall !== true && planSeen !== true) return;
        // 计划交付后它没有停步、一直在跑工具：执行早就开始了，这里再注入 PHASE 2
        // 只会变成“事后催办”（实测会把同一份交付汇报两遍）。静默转入执行阶段即可。
        if (planSeen === true && runningAfterPlan(rec)) {
          rec.phase = "executing";
          rec.resumedByWork = true;
          const t0 = rec.turn !== undefined ? rec.turn : payload?.turn;
          if (t0 !== undefined) rec.steeredTurn = t0;
          return;
        }
        if (planSeen === false && rec.wroteDuringPlan === true && rec.corrected !== true && rec.nudged !== true) {
          rec.corrected = true;
          try {
            agent.steer(createUserMessage({ content: [{ type: "text", text: PHASE_PLAN_MISSING }], source: { kind: "user" } }));
          } catch (error) {
            console.error("[plan-mode-ui] steer failed:", error);
          }
          return;
        }
```

</details>

**依据 2 · 源码核查**：[lib/fl-bash-row.js:99-113](https://github.com/LarryE135/dsh-flash-presets/blob/a5fe0b3969672793bb3b8027210ca901f045ebb6/lib/fl-bash-row.js#L99-L113)

非目标平台正常跳过。

<details>
<summary>查看原文（15行）</summary>

```text
 * 默认值（true）由 effective() 的 ROW_DEFAULTS 与本行的 Config 补上，这里不再补。
 * @returns {{ load: boolean, state: string, log?: string }}
 */
export function plan(cfg, env = process.env, platform = process.platform, arch = process.arch) {
  const c = isObj(cfg) ? cfg : {};
  const flag = envFlag(env);
  const on = flag === '1' ? true : flag === '0' ? false : c.enabled === true;
  if (!on) return { load: false, state: 'off' };
  const winx64 = platform === 'win32' && arch === 'x64';
  const devMode = c.allowNonWindows === true || envFlag(env, '_ANY_PLATFORM') === '1';
  if (!winx64 && !devMode) {
    return { load: false, state: 'skipped: ' + platform + '-' + arch, log: 'fl-bash 已启用，但 fl_bash 只在 Windows x64 上可用（本机 ' + platform + '-' + arch + '）；跳过，不加载 fl-bash。' };
  }
  return { load: true, state: 'loading' };
}
```

</details>

**依据 3 · 源码核查**：[lib/fl-bash.js:3571-3589](https://github.com/LarryE135/dsh-flash-presets/blob/a5fe0b3969672793bb3b8027210ca901f045ebb6/lib/fl-bash.js#L3571-L3589)

加载决策与可注册的宿主工具服务分别核对。

<details>
<summary>查看原文（19行）</summary>

```text
    if (!d.register) {
      log("info", "fl_bash not registered: " + d.reason);
      if (isPresets) setPresetsIntent("none");
      return;
    }
    if (cfg.binSource === "env") log("info", "binPath taken from the environment variable DSH_FL_BASH_BIN / DSH_FLASH_SH_BIN=" + cfg.binPath);
    if (d.custom) {
      let digest = "(unreadable)";
      try { digest = sha256File(d.bin); } catch (error) {}
      log("warn", "using a non-bundled flash-sh executable: " + d.bin + " sha256=" + digest + " — make sure you trust it");
    }
    try {
      const removed = cleanupStaleSpills();
      if (removed.length) log("info", "removed " + removed.length + " stale spill director" + (removed.length === 1 ? "y" : "ies") + " older than 24h");
    } catch (error) {}
    const registry = typeof ctx.get === "function" ? ctx.get("tools") : undefined;
    if (registry === undefined || typeof registry.register !== "function") {
      log("warn", "no tool registry; fl_bash not registered");
      if (isPresets) setPresetsIntent("none");
```

</details>

**依据 4 · 源码核查**：[cordis.patch.yml:398-407](https://github.com/LarryE135/dsh-flash-presets/blob/a5fe0b3969672793bb3b8027210ca901f045ebb6/cordis.patch.yml#L398-L407)

Windows 组件单独作为活动行挂载。

<details>
<summary>查看原文（10行）</summary>

```text
# Bash 工具（单独一个组件）：fl-bash —— Windows x64 上的 Bash 兼容 shell 工具 fl_bash，内置单文件解释器，
# 不需要 Git Bash / WSL / MSYS2。默认开启（enabled: true）；非「完全访问」会话里执行命令前按类别请求审批。
#   不想要：在插件页关掉这一行，或在 profile 的 cordis.patch.yml 里写 `- id: fl-bash` + `config: { enabled: false }`，
#   或设置用户环境变量 DSH_FL_BASH=0（旧名 DSH_FLASH_SH 仍认）。配置项见 fl-bash 的 README。
# 实现与 flash-sh.exe（约 1.7 MB）随本包发行，从 npm 装好就能打开；只在 Windows x64 上注册工具。
- insert:
    - id: fl-bash
      name: 'dsh-flash-presets/fl-bash'
      config:
        enabled: true
```

</details>

#### 缺口

- 未运行 Windows 实例、审批或目标应用
  **影响**：不能对二进制出错或平台权限实际行为背书
  **进一步探讨**：在隔离 Windows 测试工作区记录宿主默认策略、只读任务及工具注册失败

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样设计试用与退出，区分收益到底来自哪一层？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

建议有复现基线的维护者先在临时 profile 比较同系统下原生 PTC 与一套 lean 配置，样本选可用外部检查器核验的只读日志或固定文本修改。先观察 profile 差异、加载与退出，再比较通过率、每个合格任务模型用量、人工补查时间和实际耗时。现金、机器与核对工作都没有本轮独立数据。脚本的托管补丁与完整包不是等价物；若准备追踪收益来自哪一层，可用同样样本按顺序拆出裁切和运行时配置，并保留官方环境，避免 profile 共用把运行时效果算给预设。当输出缺关键诊断、旧会话打不开或无法恢复 profile 时，停止并回原生配置。若耗时或返工未改良，推翻可节约有效任务成本的假设。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:22-33](https://github.com/LarryE135/dsh-flash-presets/blob/a5fe0b3969672793bb3b8027210ca901f045ebb6/package.json#L22-L33)

固定 Node/DSH 版本和检查脚本声明。

<details>
<summary>查看原文（12行）</summary>

```text
  "homepage": "https://github.com/LarryE135/dsh-flash-presets",
  "bugs": {
    "url": "https://github.com/LarryE135/dsh-flash-presets/issues"
  },
  "engines": {
    "dsh": ">=0.2.1-rc.5 <0.2.3-0",
    "node": ">=22.15"
  },
  "scripts": {
    "build": "node scripts/compose-bundle-patch.mjs",
    "check": "node scripts/compose-bundle-patch.mjs --check",
    "verify": "node scripts/sync-lib.mjs --check && node scripts/sync-fl-bash.mjs --check && node scripts/verify-core.mjs && node scripts/verify-session-compat.mjs && node scripts/verify-yaml.mjs && node scripts/verify-presets.mjs --repo-only && node scripts/lint-presets.mjs && node scripts/guard-bench-leak.mjs && node scripts/verify-versions.mjs && node scripts/check-preset-compat.mjs && node scripts/render-bench-table.mjs --check && node scripts/check-bash32-cjk.mjs && node scripts/check-ps1.mjs",
```

</details>

**依据 2 · 作者声明**：[README.md:66-94](https://github.com/LarryE135/dsh-flash-presets/blob/a5fe0b3969672793bb3b8027210ca901f045ebb6/README.md#L66-L94)

作者分列 profile 生效、脚本改写和诊断方式。

<details>
<summary>查看原文（29行）</summary>

````text
- `--profile` 通常为 `web` 或 `desktop`（在桌面端 GUI 的「插件 → 添加插件」输入相同包名或 GitHub 地址即可；`headless` 下预设不激活，`acp` 未验证）。
- 想体验合入 `main` 但尚未切 tag 的最新修复，可把 `#v0.3.5` 替换为 `#main`。
- **生效方式**：`web` profile 刷新页面即生效；`desktop` profile 需**完全退出并重启桌面端**（补丁层仅在启动时读取）。

### 方式二：离线或脚本安装（仅预设行）

从 [Releases](https://github.com/LarryE135/dsh-flash-presets/releases) 下载压缩包或克隆 tag（DSH 0.1.7 起采用插件行补丁层；更早的 `< 0.1.7` 目录式布局已于 0.2.6 移除）：

```bash
git clone --depth 1 -b v0.3.5 https://github.com/LarryE135/dsh-flash-presets.git
cd dsh-flash-presets
bash scripts/install.sh --profile web            # Windows：scripts\install.ps1 -Profile web
```

- 脚本只向 `cordis.patch.yml` 写入一个托管块（两行预设），写入前自动备份并清理历史备份；附加 `--with-runtime`（PowerShell 为 `-WithRuntime`）可一并写入 profile 级 `ptc-runtime: persistent-in-memory`。
- 计划模式、旧 ID 兼容层、`glob`/`grep` 并发与 `fl-bash` 仅随插件卡提供。
- **两条路径二选一**：已用脚本安装过又想换插件卡，请先 `--uninstall`（否则同预设会出现两张卡；脚本检测到已装插件卡会默认以 `exit 4` 拒绝叠加）。

### 验证安装

```bash
dsh --profile web --dump-config | grep -c 'id: preset-'           # 期望 6（内置 4 + 本包 2）
dsh --profile web --dump-config | grep -c 'persistent-in-memory'  # 期望 1
dsh --profile web --dump-config | grep -c '^- id: flash-presets$' # 期望 1
dsh --profile web --dump-config | grep -c '^- id: fl-bash$'       # 期望 1
node scripts/doctor.mjs --profile web                             # 版本 / 重复行 / !!js / YAML / 完整性一站式体检
```

> 使用插件管理器安装时，体检脚本位于 profile 内：`node ~/.dsh/profiles/web/node_modules/dsh-flash-presets/scripts/doctor.mjs --profile web`。
````

</details>

**依据 3 · 作者声明**：[README.md:96-104](https://github.com/LarryE135/dsh-flash-presets/blob/a5fe0b3969672793bb3b8027210ca901f045ebb6/README.md#L96-L104)

不同安装路径有不同退出入口。

````text
### 更新与卸载

- **更新**：使用精确版本号安装后，`dsh plugin update` 不会自动跨版本漂移；升级时直接再次执行 `dsh plugin --profile web add dsh-flash-presets@<新版本>` 即可。
- **卸载**：

```console
dsh plugin --profile web remove dsh-flash-presets   # 插件管理器安装
bash scripts/install.sh --uninstall --profile web   # 脚本安装（Windows：scripts\install.ps1 -Uninstall）
```
````

**依据 4 · 源码核查**：[cordis.patch.yml:373-396](https://github.com/LarryE135/dsh-flash-presets/blob/a5fe0b3969672793bb3b8027210ca901f045ebb6/cordis.patch.yml#L373-L396)

试验要避免同 profile 的常驻运行时混入对照。

<details>
<summary>查看原文（24行）</summary>

```text
# 运行时调优（随组合包生效；实测数据见仓库内 docs/压测-run_code开销.md，不随包发行）：PTC 运行时改为会话内常驻进程，
# 每个 run_code program 只付一次启动成本，嵌套工具调用 44ms → 15ms。
# 优化 A（glob/grep 只读并发）由下方 flash-presets 行的 toolConcurrency 子功能在运行期提供。
- id: ptc-runtime
  config:
    executionMode: persistent-in-memory
# 运行时功能（一行）：run_code 优化 A、计划模式宿主、历史 preset id 兼容、交付门，
# 都挂在这一行下面，各自按需要的宿主服务启动，缺哪个服务只影响对应功能。0.3.2 及以前它们是 4 行
# （flash-presets-core / plan-mode-ui / flash-presets-alias / delivery-gate），按旧 id 写的覆盖仍会被读回生效。
# 环境变量优先于这里：DSH_FLASH_PRESETS_CONCURRENCY=0、DSH_FLASH_PRESETS_ALIAS=0、DSH_DELIVERY_GATE=0/1。
# 交付门默认关闭（deliveryGate.enabled: false）—— 它会执行工作区里的验收脚本，要用户显式打开。
- insert:
    - id: flash-presets
      name: 'dsh-flash-presets'
      config:
        toolConcurrency:
          enabled: true
        alias:
          enabled: true
        planMode:
          enabled: true
        deliveryGate:
          enabled: false
          maxRounds: 2
```

</details>

#### 缺口

- 未验证真实卸载回读与单位合格成本
  **影响**：仅支持低依赖的短程对照试用
  **进一步探讨**：对同一份可复查数据记录两份配置快照与效果，并比较人工补查

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
