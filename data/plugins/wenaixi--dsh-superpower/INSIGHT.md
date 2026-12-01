# dsh-superpower

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[bf201f1](https://github.com/Wenaixi/dsh-superpower/tree/bf201f1576a195332fd0b823ab984cf580d65823)

<!-- BEGIN META -->
[![GitHub ★ 31](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=31&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Wenaixi/dsh-superpower) [![npm 30d 4,867](https://img.shields.io/static/v1?label=npm+30d&message=4%2C867&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@wenaixi/dsh-superpower) [![最新发布 2026-11-25](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-25&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@wenaixi/dsh-superpower)
<!-- END META -->

> **功能**：为 DeepSeek Harness 接入 Superpowers 工程技能，支持单项开关和中英技能描述。

> **亮点**：[Q01](#research-q01) 把可复用工程提示纳入宿主选择入口。[Q02](#research-q02) 在列表与读取阶段一致应用单技能开关。

> **主要限制**：[Q03](#research-q03) 规则仍是提示，不能保证审批或脱敏。提高优先级也可能覆盖团队已有同名规则。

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
  - [Q01 · 重复开发流程怎样进入 DSH 的技能目录？](#detail-section-11)
  - [Q02 · 修改开关或语言，目录和直接调用会同时收敛吗？](#detail-section-12)
  - [Q03 · 工程技能会执行什么，处理历史会话时需要谁批准？](#detail-section-13)
  - [Q04 · 怎样衡量它比现有团队规则多带来什么？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：团队希望在 DSH 保持重复工程任务的流程一致，并确认真正执行过验证。

人工说明、项目自带技能或 DSH 已有工程检查用法。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 技能 provider | 选择工程指南 | 确认同名规则归属 |
| 开关 | 调整调用资格 | 已进入上下文的内容未验证 |
| 双语描述 | 便于识别技能 | 正文仍为上游语言与适配内容 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| DSH skills 服务 | 必需 | 加载 provider | 使用原有项目规则 |
| Web 配置服务 | 面板所需 | 修改开关 | 由宿主配置处理 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 准备 | 用户清点同名技能 | 生效来源可解释 |
| 对照 | 用户观察同一小修复 | 有真实验证结果 |
| 退出 | 用户关闭冲突技能 | 原规则可恢复 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次 | DSH 宿主 | 检查现有目录和冲突 | 工时未知 |
| 持续 | 提示长度与模型调用 | 阅读、确认及复核 | 单任务增量未知 |
| 恢复 | 原有技能 | 关开关并重查目录 | 耗时未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 一致流程 | 统一技能分发与调用资格 | 模型遵循与真实质量 |
| 切换 | 配置失效与回退入口 | 宿主实际生效时间 |

> **思考**：[Q03](#research-q03) 规则仍是提示，不能保证审批或脱敏。提高优先级也可能覆盖团队已有同名规则。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 把可复用工程提示纳入宿主选择入口。[Q02](#research-q02) 在列表与读取阶段一致应用单技能开关。

开关同时应用到候选和详情，宿主与局部缓存双份失效，Web 面板按服务显示。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 规则仍是提示，不能保证审批或脱敏。提高优先级也可能覆盖团队已有同名规则。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先在无敏感资料项目试两个现有流程，核对生效与验证结果。若覆盖团队规则或引入额外步骤则关闭。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持技能注册及开关，真实模型遵守、隐私与收益未验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、lib/superpowers.js、README.md、lib/catalog.js、lib/switches.js、src/client.js、skills/verification-before-completion/SKILL.md、skills/diagnosing-superpowers/SKILL.md、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定主包、技能 provider、客户端面板与两条代表技能。未执行所查技能。
- 下一步：只读固定代码和技能文本，未启动 DSH 或执行诊断。

**分析版本**

- **仓库**：[Wenaixi/dsh-superpower](https://github.com/Wenaixi/dsh-superpower)
- **版本号**：8.1.3（[固定提交 bf201f1](https://github.com/Wenaixi/dsh-superpower/tree/bf201f1576a195332fd0b823ab984cf580d65823)）
- **版本日期**：2026-11-25（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 以小修复比较未验证完成声明、词元和人工开销。

只读固定代码和技能文本，未启动 DSH 或执行诊断。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 58 | 8414 | — | — | 60759 |
| .js | source | 7 | 2839 | 2276 | 428 | — |
| .mjs | source | 16 | 2751 | 1946 | 537 | — |
| .mjs | test | 5 | 727 | 577 | 63 | — |
| .ts | source | 5 | 1648 | 1144 | 337 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Wenaixi/dsh-superpower/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=3&color=737b86&logo=github)](https://github.com/Wenaixi/dsh-superpower/issues?q=is%3Aissue+created%3A2026-11-01T04%3A48%3A20.777Z..2026-12-01T04%3A48%3A20.777Z) [![近30天关闭 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=3&color=737b86&logo=github)](https://github.com/Wenaixi/dsh-superpower/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T04%3A48%3A20.777Z..2026-12-01T04%3A48%3A20.777Z)



统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查工程技能如何接入 DSH，开关和语言如何影响实际调用，判断试用代价与会话资料边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 重复开发流程怎样进入 DSH 的技能目录？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

团队希望在排障、计划、实现和验收交接时复用同一套工程检查。根 bundle 加载 Host，Host 在 effect 中注册技能 provider，以文件目录提供每项技能。相较手工提醒，增量是通过宿主的技能选择和调用统一分发；技能正文继承自上游并针对 DSH 适配。Provider 用较小 rank 参与同名排序，旧有同名技能可能被该版本遮住。合格结果是用户能识别实际生效的规则和当前宿主覆盖。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:1-3](https://github.com/Wenaixi/dsh-superpower/blob/bf201f1576a195332fd0b823ab984cf580d65823/cordis.patch.yml#L1-L3)

宿主挂载。

```text
- insert:
    - id: superpowers
      name: "@wenaixi/dsh-superpower"
```

**依据 2 · 源码核查**：[lib/superpowers.js:52-64](https://github.com/Wenaixi/dsh-superpower/blob/bf201f1576a195332fd0b823ab984cf580d65823/lib/superpowers.js#L52-L64)

宿主服务和 provider rank。

<details>
<summary>查看原文（13行）</summary>

```text
export const name = 'superpowers';
export const inject = ['skills'];
// ---------------------------------------------------------------------------
// 常量与校验
// ---------------------------------------------------------------------------
// 本插件技能优先级最高：rank 值越小优先级越高（官方注册表升序裁决），
// 10 低于 filesystem 项目/用户根(100–500) 与官方 bundled(600)。
const SUPERPOWERS_RANK = 10;
const RUNTIME_PROVIDER = 'runtime';
function assertNotRuntimeProvider(providerName) {
    if (providerName === RUNTIME_PROVIDER) {
        throw new Error(`[superpowers] providerName "${RUNTIME_PROVIDER}" 为保留名，不可用`);
    }
```

</details>

**依据 3 · 源码核查**：[lib/superpowers.js:169-184](https://github.com/Wenaixi/dsh-superpower/blob/bf201f1576a195332fd0b823ab984cf580d65823/lib/superpowers.js#L169-L184)

创建并注册实际 provider。

<details>
<summary>查看原文（16行）</summary>

```text
export function apply(ctx, config) {
    assertNotRuntimeProvider(config.providerName);
    ctx.logger.info(`[superpowers] registering provider "${config.providerName}"`);
    // 将 provider 注册与事件监听放入同一个 effect，保证卸载时的清理顺序可控
    ctx.effect(() => {
        let activeProvider;
        const disposeProvider = ctx.skills.registerProvider((control) => {
            activeProvider = new SuperpowersProvider(ctx, control, config);
            return activeProvider;
        });
        // skills/change 为 emit 模式，感知外部变更并精准失效内存快照
        const disposeListener = ctx.on('skills/change', () => {
            ctx.logger.debug('[superpowers] skills catalog changed, invalidating snapshot');
            activeProvider?.catalog.invalidate();
        });
        // 技能开关是 volatile 配置字段，改动不重挂载插件但会派发此事件。
```

</details>

**依据 4 · 作者声明**：[README.md:54-58](https://github.com/Wenaixi/dsh-superpower/blob/bf201f1576a195332fd0b823ab984cf580d65823/README.md#L54-L58)

作者说明上游正文及 DSH 适配。

```text
## What it is

A prescriptive engineering methodology: design first, slice the plan into verifiable steps, drive with tests, find the root cause before fixing, and run verification commands before claiming completion. It ships as a `dsh.bundle`, writes nothing into your home directory, uninstalls cleanly, and rebuilds itself through HMR.

Skill bodies are the upstream English originals (DSH-adapted: symbols, platform references, DSH-only sections). Each `SKILL.md` declares both an English `description` and a Chinese `description_zh`; the panel's language switch picks which one the model sees, without changing the body.
```

#### 缺口

- 真实宿主下同名技能与指令优先级未测
  **影响**：可能改变团队已经在用的规则
  **进一步探讨**：用两个无敏感技能名核对当前选择和清退后选择

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 修改开关或语言，目录和直接调用会同时收敛吗？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

Provider 在列目录与获取定义时都重读配置。目录缓存按语言及来源更新，开关覆盖 invocation 的模型和用户两种资格；它是禁用标志而不是删除文件。配置变动清除宿主和局部缓存，语言偏好另有配置重载监听。客户端只有在所需配置服务挂载时才出现控制面板。源码给出事件路径，运行中的模型上下文会怎样处理旧目录需现场核对。

#### 证据与依据

**依据 1 · 源码核查**：[lib/superpowers.js:137-163](https://github.com/Wenaixi/dsh-superpower/blob/bf201f1576a195332fd0b823ab984cf580d65823/lib/superpowers.js#L137-L163)

两端缓存与配置读取。

<details>
<summary>查看原文（27行）</summary>

```text
    /**
     * 让宿主注册表丢弃本 provider 的编目缓存并广播 skills/change，
     * 同时让本包自己的候选快照重算。缺任一方都会导致开关显示已更新而模型侧目录不变。
     */
    invalidate() {
        this.control.invalidate();
        this.catalog.invalidate();
        this.hostLanguageCache = undefined;
        this.hostLanguageResolved = false;
    }
    async list(options) {
        const switches = this.currentSwitches();
        return this.catalog.listCandidates(this.name, SUPERPOWERS_RANK, {
            signal: options.signal,
            logger: this.ctx.logger,
            language: switches.language ?? this.hostLanguage(),
            switches,
        });
    }
    async get(candidate, options) {
        const switches = this.currentSwitches();
        return this.catalog.getDefinition(candidate, this.name, {
            signal: options.signal,
            logger: this.ctx.logger,
            language: switches.language ?? this.hostLanguage(),
            switches,
        });
```

</details>

**依据 2 · 源码核查**：[lib/catalog.js:219-257](https://github.com/Wenaixi/dsh-superpower/blob/bf201f1576a195332fd0b823ab984cf580d65823/lib/catalog.js#L219-L257)

目录候选与定义均应用开关。

<details>
<summary>查看原文（39行）</summary>

```text
    async listCandidates(providerName, rank, options) {
        options?.signal?.throwIfAborted();
        const language = options?.language === 'en' ? 'en' : 'zh';
        const needsRebuild = this.lastScanLanguage !== language;
        const needsDiskScan = options?.forceScan ||
            this.cachedCandidates === null ||
            this.lastScanProviderName !== providerName ||
            this.lastScanRank !== rank ||
            (await this.isDirModified(options?.signal));
        if (needsDiskScan) {
            await this.scan(options);
        }
        if (needsDiskScan || needsRebuild) {
            const list = [];
            for (const entry of this.entriesByName.values()) {
                list.push(entry.document.toCandidate(providerName, rank, language));
            }
            this.cachedCandidates = Object.freeze(list);
            this.lastScanProviderName = providerName;
            this.lastScanRank = rank;
            this.lastScanLanguage = language;
        }
        const candidates = this.cachedCandidates;
        return options?.switches ? candidates.map((candidate) => applySwitches(candidate, options.switches)) : candidates;
    }
    /**
     * 根据候选技能的 locator 与名称解析出完整 SkillDefinition。
     * 优先命中内存缓存；若发生热重读，自动自愈更新回内存映射，消除状态撕裂缝隙。
     */
    async getDefinition(candidate, providerName, options) {
        options?.signal?.throwIfAborted();
        const language = options?.language === 'en' ? 'en' : 'zh';
        const locator = candidate.locator;
        if (!locator?.path)
            return undefined;
        const returnDefinition = (def) => {
            if (def === undefined || !options?.switches)
                return def;
            return applySwitches(def, options.switches);
```

</details>

**依据 3 · 源码核查**：[lib/switches.js:129-141](https://github.com/Wenaixi/dsh-superpower/blob/bf201f1576a195332fd0b823ab984cf580d65823/lib/switches.js#L129-L141)

将禁用映射成两种调用资格。

<details>
<summary>查看原文（13行）</summary>

```text
export function readSwitches(config) {
    return extractCleanSwitches(config);
}
/**
 * 用禁言表覆盖一个技能条目的 invocation 策略，返回新对象且不修改入参。
 */
export function applySwitches(entry, switches) {
    if (switches.disabled[entry.name] !== true)
        return { ...entry };
    return {
        ...entry,
        invocation: { modelInvocable: false, userInvocable: false },
    };
```

</details>

**依据 4 · 源码核查**：[lib/superpowers.js:184-205](https://github.com/Wenaixi/dsh-superpower/blob/bf201f1576a195332fd0b823ab984cf580d65823/lib/superpowers.js#L184-L205)

配置重载和清理处理。

<details>
<summary>查看原文（22行）</summary>

```text
        // 技能开关是 volatile 配置字段，改动不重挂载插件但会派发此事件。
        // 借它让宿主注册表丢弃编目缓存并广播 skills/change，模型侧下一轮即可拿到新目录。
        const disposeVolatile = ctx.on('loader/volatile-update', () => {
            ctx.logger.debug('[superpowers] skill switches updated, invalidating catalog');
            activeProvider?.invalidate();
        });
        // 宿主语言变更的收敛点：locale.preference 属另一个 profile 条目，它的 loader/volatile-update
        // 只在那条插件自己的 fiber 上广播，本插件收不到。宿主每次应用补丁后广播
        // app-boot/config-reload，在此让技能目录失效并清空 hostLanguageCache：
        // 未配置语言的用户切换宿主语言后，模型侧目录与斜杠菜单才跟着换语言。
        const disposeReload = ctx.on('app-boot/config-reload', () => {
            ctx.logger.debug('[superpowers] host config reloaded, invalidating catalog (host language may have changed)');
            activeProvider?.invalidate();
        });
        return () => {
            // 逆序释放：先摘监听，再注销 provider，最后清理自身快照
            disposeReload();
            disposeVolatile();
            disposeListener();
            disposeProvider();
            activeProvider?.catalog.invalidate();
        };
```

</details>

**依据 5 · 源码核查**：[src/client.js:651-670](https://github.com/Wenaixi/dsh-superpower/blob/bf201f1576a195332fd0b823ab984cf580d65823/src/client.js#L651-L670)

面板以提供配置服务为前提。

<details>
<summary>查看原文（20行）</summary>

```text
      ctx.effect(() =>
        ctx.configForms.whileServed([SETTINGS_NAMESPACE, 'locale'], () => {
          var localeForm = ctx.configForms.get('locale');
          return ctx.slots.inject('plugins.bundle.config', () =>
            ctx.slots.register(
              {
                name: 'plugins.bundle.config',
                key: PACKAGE_NAME,
                locale: NS,
                inject: () => ({ hooks: { switches: form, localeActive: localeForm }, actions: { form } }),
              },
              SkillSwitchPanel,
            ),
          );
        }),
      );
    }

    exports.apply = apply;
    exports.inject = ['slots', 'configForms', 'locale'];
```

</details>

#### 缺口

- 模型已加载的技能内容何时消失未运行
  **影响**：影响团队可预测切换规则
  **进一步探讨**：分别用下一回合、手工调用和斜杠入口确认状态

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 工程技能会执行什么，处理历史会话时需要谁批准？

**研究主题**：缺陷与关键质疑、工程质量与复用、效果与总成本

#### 完整回答

检查完成技能使用提示约束要求先拿证据并回读，不会在 provider 挂载时替用户执行测试。诊断技能说明会读取选定会话记录、把问题分给分析者并写本地报告；外发前还有用户批准及脱敏审核。它扩大了实际采用的资料和人工核查成本，而技能文本的约束不是系统级权限控制。启用诊断时仍需限定查阅范围及实际授权，普通验证技能则可独立试用。

#### 证据与依据

**依据 1 · 源码核查**：[lib/superpowers.js:169-188](https://github.com/Wenaixi/dsh-superpower/blob/bf201f1576a195332fd0b823ab984cf580d65823/lib/superpowers.js#L169-L188)

挂载限注册和事件。

<details>
<summary>查看原文（20行）</summary>

```text
export function apply(ctx, config) {
    assertNotRuntimeProvider(config.providerName);
    ctx.logger.info(`[superpowers] registering provider "${config.providerName}"`);
    // 将 provider 注册与事件监听放入同一个 effect，保证卸载时的清理顺序可控
    ctx.effect(() => {
        let activeProvider;
        const disposeProvider = ctx.skills.registerProvider((control) => {
            activeProvider = new SuperpowersProvider(ctx, control, config);
            return activeProvider;
        });
        // skills/change 为 emit 模式，感知外部变更并精准失效内存快照
        const disposeListener = ctx.on('skills/change', () => {
            ctx.logger.debug('[superpowers] skills catalog changed, invalidating snapshot');
            activeProvider?.catalog.invalidate();
        });
        // 技能开关是 volatile 配置字段，改动不重挂载插件但会派发此事件。
        // 借它让宿主注册表丢弃编目缓存并广播 skills/change，模型侧下一轮即可拿到新目录。
        const disposeVolatile = ctx.on('loader/volatile-update', () => {
            ctx.logger.debug('[superpowers] skill switches updated, invalidating catalog');
            activeProvider?.invalidate();
```

</details>

**依据 2 · 源码核查**：[skills/verification-before-completion/SKILL.md:24-35](https://github.com/Wenaixi/dsh-superpower/blob/bf201f1576a195332fd0b823ab984cf580d65823/skills/verification-before-completion/SKILL.md#L24-L35)

验证技能的提示工作流。

<details>
<summary>查看原文（12行）</summary>

````text
## The Gate Function

```
BEFORE claiming any status or expressing satisfaction:

1. IDENTIFY: What command proves this claim?
2. RUN: Execute the FULL command (fresh, complete)
3. READ: Full output, check exit code, count failures
4. VERIFY: Does output confirm the claim?
   - If NO: State actual status with evidence
   - If YES: State claim WITH evidence
5. ONLY THEN: Make the claim
````

</details>

**依据 3 · 源码核查**：[skills/diagnosing-superpowers/SKILL.md:23-64](https://github.com/Wenaixi/dsh-superpower/blob/bf201f1576a195332fd0b823ab984cf580d65823/skills/diagnosing-superpowers/SKILL.md#L23-L64)

诊断、报告与用户批准路径。

<details>
<summary>查看原文（42行）</summary>

```text
Create a todo per step. Steps 5–7 run only on their stated condition.

1. **Problem intake.** Ask one question at a time until you can write a
   statement naming the session(s), the turn range if known, what your
   partner expected, what happened, and the observable they care about
   (wall-clock, tokens, repeated actions, one specific action). "It took
   too long" is a complaint, not a problem statement. Note whether the
   goal is a superpowers bug report.
2. **Locate.** Resolve each session to verified absolute filesystem paths using
   `references/session-discovery.md`. Confirm a past session by quoting its
   first prompt and timestamp, and list every candidate you rejected with the
   reason, or "none". Enumerate subagent transcripts. Create
   `~/.superpowers/diagnosing-superpowers/<session-id>/`, tell your
   partner the path, and fill `templates/case.md` there, following its
   provenance rules for environment and skill observations.
3. **Triage.** Read the region around the reported problem yourself. Then
   dispatch one analyst subagent per dimension in parallel, each given the
   case file path, `prompts/analyst-common.md`, and one dimension file from
   `prompts/`: `skill-timeline.md`,
   `plan-adherence.md`, `repeated-work.md`, `stumbles.md`,
   `quality-evidence.md`, `request-conflicts.md`, `cost-and-time.md`.
   Split a dimension by turn range when the transcript is long. Discard
   any returned finding without `path:line`.
4. **Report.** Fill every section of `templates/report.md` in order, write
   it to the workspace, show it, and give the path. Check what cited content
   actually proves and preserve the supporting case; a symlink alias is not a
   redundant copy.
5. **GitHub issues** — when report §7 says possible or likely, or your
   partner asks. Search open and closed issues for the symptoms per
   `references/github-issues.md`. Show matches and suggest adding the
   report to the closest. If none match, fill `templates/issue.md`, write
   it to the workspace, show the exact text, and create the issue only
   after approval. `gh` cannot attach files; if a bundle exists, give
   your partner its path to attach in the browser.
6. **Export** — only when your partner asks for a bundle; never build one
   unprompted. If the intake goal was a bug report, say once that a
   scrubbed bundle is available on request, then wait. Ask the redaction
   level, stating what each includes: skeleton (no tool-result bodies),
   evidence (bodies only for cited events), full. Build the bundle per
   `templates/bundle-README.md`, dispatch `prompts/scrub.md`, then
   `prompts/scrub-audit.md`, repeating both until the audit returns CLEAN.
   Complete the bundle template's evidence check and reconciliation before
```

</details>

#### 缺口

- 模型是否遵守声明、脱敏误漏与文档成本未知
  **影响**：规定存在不能证明敏感资料处理可靠
  **进一步探讨**：先只用无敏感材料测验证技能，另录授权和核对开销

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样衡量它比现有团队规则多带来什么？

**研究主题**：新假设与验证、采用判断、效果与总成本

#### 完整回答

以相同小修复比较现有项目规则和只启用验证、排障两种技能。比较真实检查次数、未验证交付判断和多余往返，记录词元、人工和时间。待验证假设是统一的检查提示可减少提前声称完成；如果覆盖已有规则、产生多余流程或没有改善证据质量，就关闭相关技能并退回团队原规则。

#### 证据与依据

**依据 1 · 源码核查**：[skills/verification-before-completion/SKILL.md:24-49](https://github.com/Wenaixi/dsh-superpower/blob/bf201f1576a195332fd0b823ab984cf580d65823/skills/verification-before-completion/SKILL.md#L24-L49)

提供可对照的完成证据标准。

<details>
<summary>查看原文（26行）</summary>

````text
## The Gate Function

```
BEFORE claiming any status or expressing satisfaction:

1. IDENTIFY: What command proves this claim?
2. RUN: Execute the FULL command (fresh, complete)
3. READ: Full output, check exit code, count failures
4. VERIFY: Does output confirm the claim?
   - If NO: State actual status with evidence
   - If YES: State claim WITH evidence
5. ONLY THEN: Make the claim

Skip any step = lying, not verifying
```

## Common Failures

| Claim | Requires | Not Sufficient |
|-------|----------|----------------|
| Tests pass | Test command output: 0 failures | Previous run, "should pass" |
| Linter clean | Linter output: 0 errors | Partial check, extrapolation |
| Build succeeds | Build command: exit 0 | Linter passing, logs look good |
| Bug fixed | Test original symptom: passes | Code changed, assumed fixed |
| Regression test works | Red-green cycle verified | Test passes once |
| Agent completed | VCS diff shows changes | Agent reports "success" |
````

</details>

**依据 2 · 源码核查**：[lib/switches.js:135-141](https://github.com/Wenaixi/dsh-superpower/blob/bf201f1576a195332fd0b823ab984cf580d65823/lib/switches.js#L135-L141)

可以单项退回。

```text
export function applySwitches(entry, switches) {
    if (switches.disabled[entry.name] !== true)
        return { ...entry };
    return {
        ...entry,
        invocation: { modelInvocable: false, userInvocable: false },
    };
```

**依据 3 · 源码核查**：[package.json:46-51](https://github.com/Wenaixi/dsh-superpower/blob/bf201f1576a195332fd0b823ab984cf580d65823/package.json#L46-L51)

真实宿主 peer 要求。

```text
  "peerDependencies": {
    "@deepseek-ai/cordis": ">=4.1.0 <5.0.0",
    "@deepseek-ai/dsh-skill": ">=0.2.2-rc.1",
    "@deepseek-ai/schemastery": ">=3.19.0 <4.0.0",
    "react": "^18.2.0"
  },
```

#### 缺口

- 没有同任务人工、质量和成本对照
  **影响**：不能宣称普遍节省或提升准确率
  **进一步探讨**：按同一改动记录关键验证和人工开销

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
