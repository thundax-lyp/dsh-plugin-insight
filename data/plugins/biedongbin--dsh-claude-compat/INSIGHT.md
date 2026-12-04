# dsh-claude-compat

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[81f43d6](https://github.com/biedongbin/dsh-claude-compat/tree/81f43d66c137ded65a94f70ce45cfb22abbe5530)

<!-- BEGIN META -->
[![GitHub ★ 20](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=20&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/biedongbin/dsh-claude-compat) [![npm 30d 3,720](https://img.shields.io/static/v1?label=npm+30d&message=3%2C720&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-claude-compat) [![最新发布 2026-11-17](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-17&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-claude-compat)
<!-- END META -->

> **功能**：在 DeepSeek Harness 复用 Claude Code 的技能、规则、插件和部分运行时配置，并支持接续历史会话。

> **亮点**：把兼容候选、项目开关和历史接续接入 DSH，省去部分手工找文件和重复录入。见 [Q01](#research-q01) 和 [Q03](#research-q03)。

> **主要限制**：目录开关只控制桥接候选，MCP、hooks 和目标会话受理各有独立生命周期。见 [Q02](#research-q02) 至 [Q04](#research-q04)。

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
  - [Q01 · 对已有 Claude Code 配置的项目，桥接省去了什么迁移步骤？](#detail-section-11)
  - [Q02 · 项目开关、插件操作和目录刷新分别改变什么？](#detail-section-12)
  - [Q03 · 从历史对话接续时，何时已经提交、何时完成？](#detail-section-13)
  - [Q04 · 已有 hooks 和 MCP 配置为何不能照单全开？](#detail-section-14)
  - [Q05 · 单点接续和可回读状态是否会减少迁移误判？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在 DSH 接着做已有 Claude Code 项目时，可以先查找受支持的候选和需要交接的历史。见 [Q01](#research-q01)。

可以手动复制少量技能、保留原 Claude Code 或自行整理旧对话确认边界。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 技能桥接 | 读取并列举旧项目能力 | 受排名、开关、名称和宿主约束 |
| 项目管理 | 查看来源与处理支持的操作 | 浏览侧与项目状态分开 |
| 历史接续 | 把文件引用递交给普通 DSH 会话 | 受理后仍需读取与人工核实 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 及明确 peer 版本 | 是 | Skill、连接和会话服务 | 相关接线无法工作 |
| 可信 Claude 配置 | 按任务 | 候选发现与运行来源 | 只保留经核查文件 |
| 先关闭 enableHooks 和 enableMcp | 只读试用必需 | 避免启动时桥接外部运行时 | 无法先关闭时只静态观察 |
| 原生会话与工作区控制器 | 接续时 | 普通 DSH 会话受理 | 接续会报错 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 启动前 | 在隔离 profile 关闭 enableHooks 和 enableMcp | 无法先关闭时仅静态观察 |
| 试接续 | 提交无敏感历史小样 | 区分入队和真的读到文件 |
| 回退 | 核对实际 profile 后重启 | 读回运行时状态，确认两类接线已退出 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 现有双工具与环境 | 审阅配置和版本 | 耗时未知 |
| 持续使用 | 若启用模型或外部服务存在请求资源 | 核对同名冲突及重启 | 维护成本未测 |
| 失败恢复 | 原配置和文件备份 | 按宿主作用域退出 | 恢复时长未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 候选发现 | 可按来源与禁用状态列举 | 实际挂载和长期价值 |
| 历史接续 | 能递交文件引用而不复制整份历史 | 摘要准确度和完成进度 |
| 管理诊断 | 返回动作结果并刷新技能 | 跨进程和失败恢复 |

> **思考**：目录开关只控制桥接候选，MCP、hooks 和目标会话受理各有独立生命周期。见 [Q02](#research-q02) 至 [Q04](#research-q04)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把兼容候选、项目开关和历史接续接入 DSH，省去部分手工找文件和重复录入。见 [Q01](#research-q01) 和 [Q03](#research-q03)。

按真实项目根序列化候选状态更新；历史接续另按操作 ID 维护限量回执，两个阶段具有不同失败边界。

<a id="detail-section-5"></a>

### 1.4 主要限制

目录开关只控制桥接候选，MCP、hooks 和目标会话受理各有独立生命周期。见 [Q02](#research-q02) 至 [Q04](#research-q04)。

<a id="detail-section-6"></a>

### 1.5 使用建议

先在受信任项目副本的试用 profile 启动前关闭 enableHooks 和 enableMcp，再检查只读技能与无敏感信息的会话交接。无法先关闭两项时只做静态观察。遇到不一致时回到原工具，核对实际 profile、重启并检查运行时状态。见 [Q04](#research-q04) 和 [Q05](#research-q05)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

确认宿主接线、候选过滤、外部运行条件和接续的受理边界。未执行宿主或目标配置。

- 已检查：作者 README、包清单、源码路径 package.json、src/index.js、src/client.js、README.zh-CN.md、src/inventory.js、src/compat-service.js、src/session-handoff.js、src/hooks.js、src/mcp.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：源码级核对固定根包、管理、项目过滤、进程级配置及历史接续，没有执行任何目标 hooks、MCP 或模型任务。
- 下一步：先核对已关闭 hooks 和 MCP 的隔离 profile 在重启后确实没有加载两类运行时，再用同一个无敏感样例比较手工迁移与只读桥接，记录摘要完整性和退出。

**分析版本**

- **仓库**：[biedongbin/dsh-claude-compat](https://github.com/biedongbin/dsh-claude-compat)
- **版本号**：2.0.0（[固定提交 81f43d6](https://github.com/biedongbin/dsh-claude-compat/tree/81f43d66c137ded65a94f70ce45cfb22abbe5530)）
- **版本日期**：2026-12-03（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可比较一条分阶段回执能否降低把声明或接收当运行完成的误判。见 [Q05](#research-q05)。

先核对已关闭 hooks 和 MCP 的隔离 profile 在重启后确实没有加载两类运行时，再用同一个无敏感样例比较手工迁移与只读桥接，记录摘要完整性和退出。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 33 | 2711 | — | — | 44707 |
| .md | example | 1 | 16 | — | — | 153 |
| .mjs | source | 11 | 946 | 763 | 126 | — |
| .js | source | 41 | 9780 | 7762 | 1493 | — |
| .js | test | 56 | 13307 | 11794 | 484 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-04），可前往 [GitHub Issues](https://github.com/biedongbin/dsh-claude-compat/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：已有 Claude Code 项目如何在 DSH 复用可迁移配置并接续历史，哪些生命周期与权限边界不能沿用？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 对已有 Claude Code 配置的项目，桥接省去了什么迁移步骤？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

已有受信任 Claude Code 配置、又需要在 DSH 执行同一项目任务的开发者，可用桥接定位技能、命令和规则，而不是每项手工复制。成果是同一项目内能找到明确来源的受支持候选，并知道哪些被同名项覆盖。项目技能、宿主原有技能、用户级 Claude 技能与插件来源有不同排序，源码给出 50、700 和 750 的默认分档及命名限制。浏览器的列表、独立侧栏与工作区面板能查看候选，但发现一项只说明目录有声明，需要独立核对运行时。新项目只需少量规则时，手动挑选文件更可控。桥接的增量是在一套本地配置上做差异迁移，不能推广为所有功能原样重现。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.js:80-123](https://github.com/biedongbin/dsh-claude-compat/blob/81f43d66c137ded65a94f70ce45cfb22abbe5530/src/index.js#L80-L123)

默认排名、别名与插件来源的独立处理。

<details>
<summary>查看原文（44行）</summary>

```text
export const Config = z.object({
  projectRootMarkers: z.array(z.string()).default(['.git']),
  // DSH dedupes by rank ascending (lower wins). 50 beats the DSH-native
  // project roots (100/200) and the bundled root (600) — project .claude wins
  // every collision. 700 loses to bundled 600 — DSH native wins over
  // ~/.claude. Final priority: project .claude > DSH native > ~/.claude.
  skillRank: z.number().default(50),
  skillSource: z.string().default('project-claude'),
  userSkillRank: z.number().default(700),
  userSkillSource: z.string().default('user-claude'),
  // Unset by default so CLAUDE_CONFIG_DIR can apply (see resolveUserClaudeDir).
  userClaudeDir: z.string(),
  rulesMaxBytes: z.number().default(65536),
  userRulesMaxBytes: z.number().default(65536),
  enableRules: z.boolean().default(true),
  enableSkills: z.boolean().default(true),
  enableMcp: z.boolean().default(true),
  mcpFailOnStartupError: z.boolean().default(false),
  // A project .mcp.json is not the user's own file: its headersHelper runs, and its ${VAR}
  // reads credential variables, only when this is true.
  mcpTrustProjectConfig: z.boolean().default(false),
  enableHooks: z.boolean().default(true),
  // Node delays above 2147483647 ms fire after 1 ms, so a larger value kills hooks at once.
  hooksTimeoutMs: z.number().step(1).min(1).max(2147483647).default(60000),
  enableAgents: z.boolean().default(true),
  // Non-ASCII (e.g. Chinese) skill/command/agent names can never satisfy DSH's
  // kebab-case grammar, so they are dropped by the registry. `skillAliases`
  // maps the original name to an ASCII slug the registry accepts —
  // { "三脑": "san-nao" } — and the original name is kept at the front of the
  // description so the catalog still reads "san-nao: 三脑 — …". Aliased entries
  // keep their provider rank, so dedupe against DSH-native and ~/.agents names
  // behaves exactly like any other collision.
  skillAliases: z.dict(z.string()).default({}),
  aliasDescriptionPrefix: z.boolean().default(true),
  // Claude Code plugin-marketplace installs (~/.claude/plugins). Skills,
  // commands and agents surface at pluginSkillRank (750: the long tail —
  // everything else wins collisions). Plugin MCP servers are opt-in via
  // enablePluginMcp (mounting third-party MCP is a bigger trust step).
  enablePlugins: z.boolean().default(true),
  pluginSkillRank: z.number().default(750),
  pluginSkillSource: z.string().default('claude-plugin'),
  // Unset by default so CLAUDE_CODE_PLUGIN_CACHE_DIR can apply.
  pluginsRoot: z.string(),
  enablePluginMcp: z.boolean().default(false),
```

</details>

**依据 2 · 源码核查**：[src/index.js:169-196](https://github.com/biedongbin/dsh-claude-compat/blob/81f43d66c137ded65a94f70ce45cfb22abbe5530/src/index.js#L169-L196)

实际 Skill、管理、规则、hooks、MCP 接线分别处理。

<details>
<summary>查看原文（28行）</summary>

```text
  let provider;
  if (config.enableSkills !== false) {
    ctx.skills.registerProvider((control) => {
      provider = new ClaudeCompatSkillProvider(ctx, control, config);
      return provider;
    });
  }
  // Management remains available when only the skill bridge is switched off.
  if (config.enablePluginManager !== false) {
    const invalidate = () => provider?.control?.invalidate();
    const manager = registerCompatibilityService(ctx, config, invalidate);
    registerManagerCommands(ctx, config, () => provider, manager);
  }
  // The rules section registers first, and the hooks after it, so the order of their
  // pre-step listeners stays as it was. The rules section reports its files to the hooks.
  let hooks;
  if (config.enableRules !== false) {
    registerRulesSection(ctx, config, (agent, files) => hooks?.instructionsLoaded(agent, files));
  }
  if (config.enableHooks !== false) {
    hooks = registerHooks(ctx, config);
  }
  if (config.enableMcp !== false) {
    // Process-lifetime mount — deliberately NOT session-scoped (see src/mcp.js).
    mountMcp(ctx, config).catch((error) => {
      console.warn('dsh-claude-compat: MCP setup failed, so no MCP server from this step is mounted:', error?.message ?? error);
    });
  }
```

</details>

**依据 3 · 源码核查**：[src/client.js:1497-1513](https://github.com/biedongbin/dsh-claude-compat/blob/81f43d66c137ded65a94f70ce45cfb22abbe5530/src/client.js#L1497-L1513)

客户端注册插件与独立入口。

<details>
<summary>查看原文（17行）</summary>

```text
        ctx.slots.inject('plugins.tab', () => ctx.slots.register({ name: 'plugins.tab', id: 'claude-compat', order: 20,
          label: () => t('title'), locale: 'claudeCompat' }, wrapped(Manager)));
        // Dedicated sidebar entry + central page (three-pane inventory). The
        // sidebar row id and the main panel key share one id, so the host wires
        // the row click to selectPanel — the same contract dshmarket uses.
        // Plain register, NOT slots.inject: `main` is a shadows-shipped-ui
        // slot and injecting into it throws at load, killing the whole package.
        ctx.slots.register({ name: 'main', key: 'claude-compat', locale: 'claudeCompat' },
          wrapped((props) => h(Inventory, { sessionId: props?.sessionId })));
        ctx.slots.register({
          name: 'sidebar.panellist', id: 'claude-compat', order: 20,
          label: () => t('bridge'), locale: 'claudeCompat',
        }, (owner = {}) => h('svg', { width: owner.size ?? 18, height: owner.size ?? 18, viewBox: '0 0 24 24',
          fill: 'none', stroke: 'currentColor', strokeWidth: 2, strokeLinecap: 'round', strokeLinejoin: 'round', 'aria-hidden': 'true' },
          h('path', { d: 'M10 13a5 5 0 0 0 7 .5l3-3a5 5 0 0 0-7-7l-1.7 1.7M14 11a5 5 0 0 0-7-.5l-3 3a5 5 0 0 0 7 7l1.7-1.7' })));
        ctx.slots.inject('plugins.bundle.config', () => ctx.slots.register({ name: 'plugins.bundle.config', key: 'dsh-claude-compat',
          locale: 'claudeCompat' }, wrapped(() => h(Manager, { initialMode: 'status' }))));
```

</details>

**依据 4 · 作者声明**：[README.zh-CN.md:75-81](https://github.com/biedongbin/dsh-claude-compat/blob/81f43d66c137ded65a94f70ce45cfb22abbe5530/README.zh-CN.md#L75-L81)

作者区分总览所发现的声明与实际挂载。

```text
| [故障排查](docs/readme/zh-cn/troubleshooting.md) | 技能缺失、CLI 错误、启动和归档问题 |

## 2.0.0 更新亮点

**总览页将发现条目、阅读文件与翻译集中到一处。** 浏览技能、命令、Agents、规则、Hooks、MCP 声明及插件，按插件查看能力，并检查同名候选；Claude 侧已禁用的插件仍然可见。计数表示发现的清单，不是运行时挂载快照。MCP 清单只读解析，不执行 `headersHelper`；插件 Hooks 与规则仅展示声明，本桥接不会注入它们。

- **DSH 开关：** 按项目从桥接技能目录中过滤技能、命令和 Agents；插件开关只批量控制这三类。状态保存在 `.dsh/claude-compat-state.json`，与 Claude Code 侧启用状态分开。规则、Hooks 与 MCP 条目仅供查看，关闭插件不会卸载其 MCP 或 Hooks。
```

#### 缺口

- 没有真实迁移计时或候选冲突用量
  **影响**：无法判断复用是否抵消同时维护两种宿主的负担
  **进一步探讨**：在同一受信任测试库对照手工导入和桥接发现的有效及重复条目

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 项目开关、插件操作和目录刷新分别改变什么？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

按项目保存的禁用项位于 .dsh/claude-compat-state.json。内容不能解析时恢复空禁用集，项目内候选可能重新可见。状态写入用新临时文件改名，另按真实项目根把本进程内的修改排队。过滤操作按候选身份和所属插件处理，管理入口不会被筛掉。宿主操作还可修改 Claude 侧安装和市场，成功后让技能目录重新发现，这与 DSH 项目过滤有独立作用域。Web 管理经宿主连接服务挂载并解析请求，工具也进入同一操作面。关闭桥接目录中的某插件，实际能挡的是技能、命令和代理候选；进程生命周期的 MCP 和项目钩子要另外核对。

#### 证据与依据

**依据 1 · 源码核查**：[src/inventory.js:31-78](https://github.com/biedongbin/dsh-claude-compat/blob/81f43d66c137ded65a94f70ce45cfb22abbe5530/src/inventory.js#L31-L78)

开关的路径、损坏回退与磁盘写入实现。

<details>
<summary>查看原文（48行）</summary>

```text
export function compatStatePath(projectRoot) {
  return join(projectRoot, '.dsh', 'claude-compat-state.json');
}

// { version, disabled: { [id]: true } } → { version, disabled: Set<string> }.
// Unreadable or malformed → empty state (everything enabled), never a throw:
// a broken state file must not take down the skill catalog.
export function readCompatState(projectRoot) {
  if (projectRoot === undefined) return { version: COMPAT_STATE_VERSION, disabled: new Set() };
  let raw;
  try { raw = readFileSync(compatStatePath(projectRoot), 'utf8'); } catch { raw = undefined; }
  if (raw === undefined) return { version: COMPAT_STATE_VERSION, disabled: new Set() };
  try {
    const parsed = JSON.parse(raw);
    const disabled = new Set();
    if (isObject(parsed) && isObject(parsed.disabled)) {
      for (const [id, value] of Object.entries(parsed.disabled)) {
        if (value === true && typeof id === 'string' && id.length <= 512) disabled.add(id);
      }
    }
    return { version: COMPAT_STATE_VERSION, disabled };
  } catch {
    console.warn('dsh-claude-compat: cannot parse .dsh/claude-compat-state.json; every bridge item stays enabled');
    return { version: COMPAT_STATE_VERSION, disabled: new Set() };
  }
}

// Atomic write (temp + rename) so a crash never leaves a half-written state.
// `disabled` is an id→true map: hand-editable, and toggling one id never
// rewrites the others' entries.
export async function writeCompatState(projectRoot, disabled) {
  const path = compatStatePath(projectRoot);
  await mkdir(join(projectRoot, '.dsh'), { recursive: true });
  const body = JSON.stringify({
    version: COMPAT_STATE_VERSION,
    disabled: Object.fromEntries([...disabled].sort().map((id) => [id, true])),
  }, null, 2) + '\n';
  await atomicWrite(path, body);
}

async function atomicWrite(path, body) {
  const temp = `${path}.tmp-${randomUUID()}`;
  try {
    await writeFile(temp, body, { encoding: 'utf8', flag: 'wx' });
    await rename(temp, path);
  } finally {
    await unlink(temp).catch((error) => { if (error.code !== 'ENOENT') throw error; });
  }
```

</details>

**依据 2 · 源码核查**：[src/inventory.js:81-90](https://github.com/biedongbin/dsh-claude-compat/blob/81f43d66c137ded65a94f70ce45cfb22abbe5530/src/inventory.js#L81-L90)

按真实项目根排队。

<details>
<summary>查看原文（10行）</summary>

```text
// One project state and trash manifest are shared by every item mutation.
const mutationQueues = new Map();
async function withProjectMutation(args, action) {
  const root = findProjectRootSync(args.cwd, args.config.projectRootMarkers);
  if (root === undefined) return Promise.reject(new Error('The project directory could not be resolved'));
  const key = realpathSync(root);
  const previous = mutationQueues.get(key) ?? Promise.resolve();
  const pending = previous.catch(() => {}).then(() => action(args));
  mutationQueues.set(key, pending);
  return pending.finally(() => { if (mutationQueues.get(key) === pending) mutationQueues.delete(key); });
```

</details>

**依据 3 · 源码核查**：[src/inventory.js:141-154](https://github.com/biedongbin/dsh-claude-compat/blob/81f43d66c137ded65a94f70ce45cfb22abbe5530/src/inventory.js#L141-L154)

候选过滤仅按目录身份和所有者。

<details>
<summary>查看原文（14行）</summary>

```text
export function filterCandidatesByState(candidates, cwd, config, plugins) {
  if (cwd === undefined || cwd === null || cwd === '') return candidates;
  const projectRoot = findProjectRootSync(cwd, config.projectRootMarkers);
  const { disabled } = readCompatState(projectRoot);
  if (disabled.size === 0) return candidates;
  const installed = plugins ?? readInstalledClaudePlugins(config.pluginsRoot, config.userClaudeDir);
  const index = pluginPathIndex(installed);
  const offPlugins = new Set(installed.filter((plugin) => disabled.has(`plugin:${plugin.key}`)).map((plugin) => plugin.key));
  return candidates.filter((candidate) => {
    if (candidate.source === 'claude-compat-manager') return true;
    const owner = ownerOfPath(index, candidate.path);
    if (owner !== undefined && offPlugins.has(owner.key)) return false;
    return !disabled.has(candidateId(candidate, owner?.key, candidate.compatKind ?? kindOfPath(candidate.path)));
  });
```

</details>

**依据 4 · 源码核查**：[src/compat-service.js:291-306](https://github.com/biedongbin/dsh-claude-compat/blob/81f43d66c137ded65a94f70ce45cfb22abbe5530/src/compat-service.js#L291-L306)

管理动作完成后重新发现候选。

<details>
<summary>查看原文（16行）</summary>

```text
    const action = request.action.slice(8);
    const { limit, offset, query, ...operation } = request;
    const result = await pluginOperation({ ...operation, action, ...(action === 'search' ? { query: query ?? '' } : {}) }, { config, signal, onProgress });
    if (result.ok && Array.isArray(result.items)) {
      const pageSize = limit ?? 10, startAt = offset ?? 0;
      if (!Number.isInteger(pageSize) || pageSize < 1 || pageSize > 100 || !Number.isInteger(startAt) || startAt < 0) throw new Error('Invalid plugin page range');
      const needle = (query ?? '').toLocaleLowerCase();
      const items = needle ? result.items.filter((item) => `${item.name} ${item.description ?? ''} ${item.marketplace ?? ''}`.toLocaleLowerCase().includes(needle)) : result.items;
      const { text: _fullListing, ...page } = result;
      return { ...page, items: items.slice(startAt, startAt + pageSize), total: items.length,
        hasMore: startAt + pageSize < items.length, offset: startAt };
    }
    if (result.ok && !PLUGIN_READS.has(action)) {
      invalidate();
      return { ...result, catalogRefreshed: true };
    }
```

</details>

**依据 5 · 源码核查**：[src/compat-service.js:453-481](https://github.com/biedongbin/dsh-claude-compat/blob/81f43d66c137ded65a94f70ce45cfb22abbe5530/src/compat-service.js#L453-L481)

管理请求通过连接服务并检验输入。

<details>
<summary>查看原文（29行）</summary>

```text
export function registerCompatibilityService(ctx, config, invalidate) {
  const service = createCompatibilityService(ctx, config, invalidate);
  ctx.effect?.(() => () => service.dispose());
  // Gateway owns /api's singleton RPC interceptor. Exact Fetch routes coexist
  // with it, and are also forwarded by the Desktop carrier. Connection performs
  // authentication, Host/Origin checks and owner-only admission before fetch.
  ctx.inject?.(['connection'], (wireCtx) => {
    wireCtx.connection.fetch.register({
      path: '/api/claude-compat', methods: ['POST'], requestBody: 'buffered',
      async fetch(request) {
        if (request.headers.get('content-type')?.split(';', 1)[0].trim().toLowerCase() !== 'application/json') {
          return new Response('content type must be application/json', { status: 415 });
        }
        let body;
        try { body = await request.json(); }
        catch { return new Response('body is not JSON', { status: 400 }); }
        // Both supported releases export clientRequestSchema. If the module is
        // unavailable, the fallback still checks the RPC method name.
        const schema = await loadClientRequestSchema();
        const parsed = schema === undefined ? undefined : schema.safeParse(body);
        const envelope = parsed === undefined ? body : parsed.data;
        const rpcId = typeof body?.rpcId === 'string' ? body.rpcId : 'invalid-request';
        const reply = (result) => Response.json({ type: 'server-response', rpcId, result });
        if ((parsed !== undefined && !parsed.success) || envelope?.method !== 'claude-compat') {
          return reply({ ok: false, error: { code: 'gateway/bad-request', message: 'Invalid Claude compatibility RPC envelope.', details: {} } });
        }
        try { return reply({ ok: true, value: await service.call(envelope.payload, request.signal) }); }
        catch (error) {
          return reply({ ok: false, error: { code: 'claude-compat/operation-failed', message: error.message, details: {} } });
```

</details>

**依据 6 · 作者声明**：[README.zh-CN.md:78-83](https://github.com/biedongbin/dsh-claude-compat/blob/81f43d66c137ded65a94f70ce45cfb22abbe5530/README.zh-CN.md#L78-L83)

说明 DSH 开关与 Claude 状态分开，MCP 与钩子不随目录开关卸载。

```text

**总览页将发现条目、阅读文件与翻译集中到一处。** 浏览技能、命令、Agents、规则、Hooks、MCP 声明及插件，按插件查看能力，并检查同名候选；Claude 侧已禁用的插件仍然可见。计数表示发现的清单，不是运行时挂载快照。MCP 清单只读解析，不执行 `headersHelper`；插件 Hooks 与规则仅展示声明，本桥接不会注入它们。

- **DSH 开关：** 按项目从桥接技能目录中过滤技能、命令和 Agents；插件开关只批量控制这三类。状态保存在 `.dsh/claude-compat-state.json`，与 Claude Code 侧启用状态分开。规则、Hooks 与 MCP 条目仅供查看，关闭插件不会卸载其 MCP 或 Hooks。
- **阅读与管理文件：** 在查看器打开有文件的条目、复制路径，并将受支持的项目文件移入项目回收站；恢复时不会覆盖已有文件。
- **仅供查看的翻译：** 将正文译为当前 DSH 界面语言，原文与译文并排显示。原文件不变；围栏代码块原样保留，不发送给翻译提供方。结果按原文内容与目标语言缓存到磁盘；命中缓存不发起提供方调用，**重新翻译**会请求新译文。优先使用 DSH 翻译服务；未挂载该服务时，使用配置的默认模型逐段翻译，消耗模型 token，并可能产生费用。大文件可能需要多次调用。关闭并重新打开查看器可恢复进度；失败、取消或截断的输出不会作为成功译文保存。
```

#### 缺口

- 未并发实际运行多个宿主
  **影响**：只有本进程队列有直接证据，不能假设跨进程互斥
  **进一步探讨**：用隔离项目同时翻转两个候选，再读本地禁用集和宿主运行状态

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 从历史对话接续时，何时已经提交、何时完成？

**研究主题**：功能与机制、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

操作先定位绝对源文件和项目路径，再取现有 DSH 会话或在源项目创建正常 DSH 会话。交接提交一段包含文件引用、阅读要求和背景范围的提示，不把历史正文写入该提交。宿主有 sessionController 且接受提示才报告 accepted；后续文件能否读取、摘要是否准确，由实际目标会话决定。创建会话失败、提示被拒绝和已获取受理但尚无摘要属于不同阶段。服务以内存保留有限请求收据，同请求 ID 的重复可复用结果，不能由此保证重启后的自动恢复。真正导入历史另走归档操作，成功导入与链接工作区也有不同结果。

#### 证据与依据

**依据 1 · 源码核查**：[src/session-handoff.js:35-58](https://github.com/biedongbin/dsh-claude-compat/blob/81f43d66c137ded65a94f70ce45cfb22abbe5530/src/session-handoff.js#L35-L58)

交接只提交源文件位置和指示，先校验源地址。

<details>
<summary>查看原文（24行）</summary>

```text
function contextPrompt(source, request) {
  const range = request.limitTurns ? `，重点关注最近 ${request.limitTurns} 轮用户对话` : '';
  return `请阅读并理解 Claude Code 会话文件 ${JSON.stringify(source.sourcePath)}${range}，简述背景、当前任务状态和下一步计划。文件较大时请分段读取或按需检索。\n来源项目：${JSON.stringify(source.cwd)}`;
}

export function createSessionHandoffService(ctx, _config, prepareHandoff) {
  if (typeof prepareHandoff !== 'function') throw new Error('A read-only prepareHandoff function is required');
  const receipts = new Map(), completed = [];

  async function perform(record, request, signal, onProgress) {
    check(signal);
    progress(onProgress, 'Locating the Claude Code conversation file');
    const source = await prepareHandoff(request, signal);
    check(signal);
    if (!source || typeof source !== 'object') throw new Error('Claude conversation file could not be located');
    textField(source.cwd, 'Source project', true);
    textField(source.id, 'Source sessionId', true);
    textField(source.sourcePath, 'Source path', true);
    if (!isAbsolute(source.cwd) || !isAbsolute(source.sourcePath)) throw new Error('Prepared source project and path must be absolute');
    record.metadata = { ...record.metadata, sourceCwd: source.cwd, sourceSessionId: source.id,
      sourcePath: source.sourcePath, title: String(source.title || source.id).slice(0, 240),
      warnings: Array.isArray(source.warnings) ? source.warnings.filter((warning) => typeof warning === 'string').slice(0, 20) : [],
      ...(Number.isSafeInteger(source.sizeBytes) && source.sizeBytes >= 0 ? { sizeBytes: source.sizeBytes } : {}),
    };
```

</details>

**依据 2 · 源码核查**：[src/session-handoff.js:59-96](https://github.com/biedongbin/dsh-claude-compat/blob/81f43d66c137ded65a94f70ce45cfb22abbe5530/src/session-handoff.js#L59-L96)

按目的地选择、会话创建、队列受理边界。

<details>
<summary>查看原文（38行）</summary>

```text
    record.failedAt = 'services';
    const controller = serviceOf(ctx, 'sessionController');
    if (!controller || typeof controller.prompt !== 'function'
      || (record.metadata.destination === 'new' && typeof controller.create !== 'function')) {
      throw new Error('Native DSH sessionController is unavailable for conversation handoff');
    }
    if (record.metadata.destination === 'new') {
      const registry = serviceOf(ctx, 'workspaceRegistry');
      if (!registry || typeof registry.create !== 'function') throw new Error('Native DSH workspaceRegistry is unavailable for conversation handoff');
      record.failedAt = 'workspace';
      progress(onProgress, 'Opening the source project workspace');
      check(signal);
      const workspace = await registry.create(source.cwd);
      textField(workspace?.id, 'Created workspaceId', true);
      record.metadata.workspaceId = workspace.id;
      record.metadata.cwd = workspace.path || source.cwd;
      record.failedAt = 'create-session';
      progress(onProgress, 'Creating an ordinary DSH conversation');
      check(signal);
      const created = await controller.create({ workspaceId: workspace.id });
      textField(created?.sessionId, 'Created sessionId', true);
      record.metadata.sessionId = created.sessionId;
      record.createdSession = true;
    }
    const text = contextPrompt(source, request);
    record.failedAt = 'prompt';
    progress(onProgress, 'Asking DSH to read the conversation file and summarize');
    check(signal);
    record.promptStarted = true;
    const acknowledgement = await controller.prompt({ requestId: record.id,
      sessionId: record.metadata.sessionId, mode: 'queue', content: [{ type: 'text', text }],
    }, signal);
    if (acknowledgement?.accepted === false) record.delivery = 'not-accepted';
    if (acknowledgement?.accepted !== true) throw new Error('DSH did not acknowledge the handoff prompt');
    // Admission transfers ownership to the ordinary Session. Later cancellation
    // must not turn the accepted handoff into a failure or stop the target Agent.
    progress(onProgress, 'DSH accepted the conversation handoff');
    return { ...record.metadata, ok: true, accepted: true, delivery: 'accepted' };
```

</details>

**依据 3 · 源码核查**：[src/session-handoff.js:99-139](https://github.com/biedongbin/dsh-claude-compat/blob/81f43d66c137ded65a94f70ce45cfb22abbe5530/src/session-handoff.js#L99-L139)

请求绑定和有限收据，失败可辨是否留下部分操作。

<details>
<summary>查看原文（41行）</summary>

```text
  async function resume(input, signal = new AbortController().signal, onProgress, requestId = randomUUID()) {
    textField(requestId, 'requestId', true);
    if (requestId.length > 256) throw new Error('requestId must be at most 256 characters');
    const request = snapshotRequest(input), signature = JSON.stringify(request);
    let record = receipts.get(requestId);
    if (record) {
      if (record.signature !== signature) throw new Error('Handoff requestId is already associated with different parameters');
    } else {
      record = { id: requestId, signature, createdSession: false, failedAt: 'prepare', promptStarted: false,
        metadata: { destination: request.targetSessionId ? 'current' : 'new',
          ...(request.targetSessionId ? { sessionId: request.targetSessionId } : {}), warnings: [] } };
      receipts.set(requestId, record);
      // Record the Promise before invoking adapters, including reentrant observers.
      record.promise = Promise.resolve().then(() => perform(record, request, signal, onProgress)).catch((error) => {
        const code = typeof error?.code === 'string' ? error.code : undefined;
        if (record.failedAt === 'create-session') {
          // Native create can persist the Session before workspace attachment fails.
          for (const field of ['workspaceId', 'sessionId']) {
            const value = error?.details?.[field];
            if (typeof value === 'string' && value.trim() && value.length <= 8192 && !/[\x00-\x1f\x7f]/.test(value)) record.metadata[field] = value;
          }
          if (record.metadata.sessionId) record.createdSession = true;
        }
        const unknown = record.promptStarted && record.delivery !== 'not-accepted'
          && !['session/not-found', 'gateway/bad-request'].includes(code);
        const message = error instanceof Error ? error.message : String(error);
        return { ...record.metadata, ok: false, failedAt: record.failedAt,
          ...(code ? { code } : {}),
          ...(unknown ? { delivery: 'not-confirmed', unknown: true,
            error: `${message}. Handoff delivery could not be confirmed; check target DSH conversation ${record.metadata.sessionId} before submitting again.` }
            : { accepted: false, delivery: 'not-accepted', error: message }),
          ...(signal.aborted ? { cancelled: true } : {}),
          ...(record.createdSession || record.metadata.workspaceId ? { partial: true } : {}),
        };
      }).finally(() => {
        completed.push(requestId);
        while (completed.length > RECEIPT_HISTORY) receipts.delete(completed.shift());
      });
    }
    // Callers receive detached metadata; a UI cannot corrupt a cached receipt.
    return structuredClone(await record.promise);
```

</details>

**依据 4 · 源码核查**：[src/compat-service.js:273-289](https://github.com/biedongbin/dsh-claude-compat/blob/81f43d66c137ded65a94f70ce45cfb22abbe5530/src/compat-service.js#L273-L289)

真正归档另走 sessions.import，链接失败会告警。

<details>
<summary>查看原文（17行）</summary>

```text
    if (request.action === 'sessions.resume') return handoffs.resume(request, signal, onProgress, operationId);
    if (SESSION_ACTIONS.has(request.action)) {
      onProgress('Reading Claude Code history');
      const result = await (await sessions())[SESSION_ACTIONS.get(request.action)](request, signal);
      if (request.action === 'sessions.import') {
        const registry = serviceOf(ctx, 'workspaceRegistry');
        if (registry && result.cwd) {
          try {
            const workspace = await registry.create(result.cwd);
            await workspace.attachSession(result.sessionId);
          } catch (error) {
            return { ...result, ok: true, warnings: [...(result.warnings ?? []),
              `History was imported, but the workspace could not be linked: ${error.message}`] };
          }
        }
      }
      return { ...result, ok: true };
```

</details>

#### 缺口

- 目标宿主和读取权限未复现
  **影响**：accepted 只能证明提交被宿主接收，不能视为读毕
  **进一步探讨**：用无敏感信息的模拟旧会话观察已接收、权限失败和成功摘要三种情形

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 已有 hooks 和 MCP 配置为何不能照单全开？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、效果与总成本

#### 完整回答

源码默认打开桥接的 hooks 和 MCP，但项目凭据/外部辅助程序的信任与插件自带 MCP 分别有开关，后者默认关闭。钩子配置源按启动时项目读取，并非切换项目后自动重建。托管 MCP 策略损坏时走全关，个别条目错误会跳过并警告。挂载需要宿主 MCP 客户端依赖，刷新技能目录不会刷新这些运行时线路。较稳妥的首次试用范围是实际受信任的项目副本，先核对只读候选、日志和引用，另审任何将执行或出站的资源。首次有系统依赖和兼容核对，持续需处理重名、宿主版本与重启，失败需检查 Claude 和 DSH 两套作用域。当前 peer 约束列出两个 RC 组合，不能按作者兼容路线推广到其他宿主。

只读试用有一个生效前提。在启动试用 profile 前，把 enableHooks 和 enableMcp 都设为 false，避免默认在进程启动接入。如不能先确认两项开关，停留在静态观察。退出时核对实际启动的 profile，重启宿主并回读运行时状态，确认桥接 hooks 和 MCP 未挂载或已退出。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:56-64](https://github.com/biedongbin/dsh-claude-compat/blob/81f43d66c137ded65a94f70ce45cfb22abbe5530/package.json#L56-L64)

部分宿主 peer 明确约束两个 RC。

```text
  "peerDependencies": {
    "@deepseek-ai/cordis": "*",
    "@deepseek-ai/dsh-skill": "*",
    "@deepseek-ai/dsh-llm": "*",
    "@deepseek-ai/dsh-session": "0.2.1-rc.2 || 0.2.2-rc.1",
    "@deepseek-ai/dsh-sandbox": "0.2.1-rc.2 || 0.2.2-rc.1",
    "@deepseek-ai/dsh-client-connection": "0.2.1-rc.2 || 0.2.2-rc.1",
    "@deepseek-ai/schemastery": "*"
  },
```

**依据 2 · 源码核查**：[src/index.js:92-104](https://github.com/biedongbin/dsh-claude-compat/blob/81f43d66c137ded65a94f70ce45cfb22abbe5530/src/index.js#L92-L104)

独立的启用与项目信任默认值。

<details>
<summary>查看原文（13行）</summary>

```text
  rulesMaxBytes: z.number().default(65536),
  userRulesMaxBytes: z.number().default(65536),
  enableRules: z.boolean().default(true),
  enableSkills: z.boolean().default(true),
  enableMcp: z.boolean().default(true),
  mcpFailOnStartupError: z.boolean().default(false),
  // A project .mcp.json is not the user's own file: its headersHelper runs, and its ${VAR}
  // reads credential variables, only when this is true.
  mcpTrustProjectConfig: z.boolean().default(false),
  enableHooks: z.boolean().default(true),
  // Node delays above 2147483647 ms fire after 1 ms, so a larger value kills hooks at once.
  hooksTimeoutMs: z.number().step(1).min(1).max(2147483647).default(60000),
  enableAgents: z.boolean().default(true),
```

</details>

**依据 3 · 源码核查**：[src/index.js:191-214](https://github.com/biedongbin/dsh-claude-compat/blob/81f43d66c137ded65a94f70ce45cfb22abbe5530/src/index.js#L191-L214)

MCP 在进程生命周期启动与插件 opt-in。

<details>
<summary>查看原文（24行）</summary>

```text
  if (config.enableMcp !== false) {
    // Process-lifetime mount — deliberately NOT session-scoped (see src/mcp.js).
    mountMcp(ctx, config).catch((error) => {
      console.warn('dsh-claude-compat: MCP setup failed, so no MCP server from this step is mounted:', error?.message ?? error);
    });
  }
}

// Load the project, user and managed servers, then the opt-in plugin servers,
// and mount them together. A plugin server whose URL a higher source already
// uses is dropped, and managed-mcp.json turns plugin servers off.
async function mountMcp(ctx, config) {
  const loaded = await loadMcpServers(config);
  let extra = [];
  try {
    const pluginOn = config.enablePlugins !== false && config.enablePluginMcp === true && !loaded.exclusive;
    const plugin = pluginOn ? await pluginMcpServers(config, loaded.warns) : { servers: [], names: [] };
    extra = extraServers(loaded, plugin);
  } catch (error) {
    // The servers of the user still mount. Only the plugin servers are lost.
    loaded.warns.push(`plugin MCP servers are not mounted: ${error?.message ?? error}`);
  }
  loaded.warns.forEach((w) => console.warn(`dsh-claude-compat: MCP: ${w}`));
  await mountMcpConfigs(ctx, [...loaded.servers, ...extra]);
```

</details>

**依据 4 · 源码核查**：[src/hooks.js:45-61](https://github.com/biedongbin/dsh-claude-compat/blob/81f43d66c137ded65a94f70ce45cfb22abbe5530/src/hooks.js#L45-L61)

钩子配置读取与进程启动项目关联。

<details>
<summary>查看原文（17行）</summary>

```text
export function settingsFiles(config) {
  const files = [{ path: join(resolveUserClaudeDir(config.userClaudeDir), 'settings.json'), source: 'user_settings' }];
  const root = findProjectRootSync(process.cwd(), config.projectRootMarkers);
  if (root !== undefined) {
    files.push({ path: join(root, '.claude', 'settings.json'), source: 'project_settings' });
    files.push({ path: join(root, '.claude', 'settings.local.json'), source: 'local_settings' });
  }
  return files;
}

// Combined hooks map. A later file wins same (event, matcher, handler) keys. The project is the one
// that DSH started in: hooks load once at startup, before any session has a directory.
export function loadHookSettings(config) {
  const combined = {};
  const projectDir = findProjectRootSync(process.cwd(), config.projectRootMarkers) ?? process.cwd();
  for (const { path } of settingsFiles(config)) applySettingsFile(combined, path, projectDir);
  return combined;
```

</details>

**依据 5 · 源码核查**：[src/mcp.js:322-350](https://github.com/biedongbin/dsh-claude-compat/blob/81f43d66c137ded65a94f70ce45cfb22abbe5530/src/mcp.js#L322-L350)

托管策略异常全关及单条失败告警。

<details>
<summary>查看原文（29行）</summary>

```text
export async function loadMcpServers(config, { cwd = process.cwd(), managedDir } = {}) {
  const projectRoot = findProjectRootSync(cwd, config.projectRootMarkers);
  const projectDir = projectRoot ?? cwd;
  const docs = await readSourceDocs({ config, cwd, projectRoot, managedDir });
  const selected = selectEntries(docs);
  const vars = { ...process.env, CLAUDE_PROJECT_DIR: projectDir };
  const policy = buildPolicy(docs, vars);
  if (policy.failClosed) {
    const warns = [...selected.warns, ...policy.warns, 'Managed policy is malformed, so every MCP server is off.'];
    return { servers: [], exclusive: true, warns, policy };
  }
  const state = {
    options: {
      vars,
      failOnStartupError: config.mcpFailOnStartupError ?? false,
      projectDir,
      trustProject: config.mcpTrustProjectConfig === true,
    },
    policy,
    out: { servers: [], warns: [...selected.warns, ...policy.warns] },
  };
  for (const entry of selected.entries) {
    try {
      await loadOne(entry, state);
    } catch (error) {
      state.out.warns.push(`${entry.name}: unexpected error, skipped (${error?.message ?? error})`);
    }
  }
  return { servers: state.out.servers, exclusive: selected.exclusive, warns: state.out.warns, policy };
```

</details>

**依据 6 · 源码核查**：[src/mcp.js:385-405](https://github.com/biedongbin/dsh-claude-compat/blob/81f43d66c137ded65a94f70ce45cfb22abbe5530/src/mcp.js#L385-L405)

宿主 MCP 依赖缺失和冲突造成不同跳过。

<details>
<summary>查看原文（21行）</summary>

```text
export async function mountMcpConfigs(ctx, servers) {
  if (servers.length === 0) return;
  let mcpClientModule;
  try {
    mcpClientModule = await import('@deepseek-ai/dsh-mcp-client');
  } catch (error) {
    console.warn(
      `dsh-claude-compat: cannot import @deepseek-ai/dsh-mcp-client (${error?.code ?? error?.message ?? error}), `
      + `so ${servers.length} MCP server(s) are not mounted`,
    );
    return;
  }
  const mcpClient = mcpClientModule.default ?? mcpClientModule;
  const mounted = new Set();
  for (const server of servers) {
    if (mounted.has(server.serverName)) {
      console.warn(`dsh-claude-compat: MCP server "${server.serverName}" has the same name as an earlier server after sanitizing, so it is skipped`);
      continue;
    }
    mounted.add(server.serverName);
    mountOne(ctx, mcpClient, server);
```

</details>

#### 缺口

- 无本轮正式宿主兼容实测、维护工时未知
  **影响**：只能建议受控试用而非全面迁移
  **进一步探讨**：保留原工具与用户配置，分别核对目录、运行时启动和退出

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 单点接续和可回读状态是否会减少迁移误判？

**研究主题**：新假设与验证、采用判断

#### 完整回答

可以先用只读范围比较两条路线，同一个不含敏感内容的历史样例分别由原 Claude 工具手动整理，或由桥接在新 DSH 会话读并摘要。记录找对文件、路由到目标会话、摘要覆盖和原工具回退耗时。可进一步设计一条只含操作 ID、工作区和分阶段结果的收据，使用户知道当前只发现声明、或仅提交接续提示、或已被目标实际读取。既有收据能确定入队确认，无法单独证明摘要正确。若补充回执增加负担却不能减少误认，或需要持久复制敏感历史，就不推广。

#### 证据与依据

**依据 1 · 源码核查**：[src/session-handoff.js:83-96](https://github.com/biedongbin/dsh-claude-compat/blob/81f43d66c137ded65a94f70ce45cfb22abbe5530/src/session-handoff.js#L83-L96)

明确定义接续确认与实际任务的边界。

<details>
<summary>查看原文（14行）</summary>

```text
    const text = contextPrompt(source, request);
    record.failedAt = 'prompt';
    progress(onProgress, 'Asking DSH to read the conversation file and summarize');
    check(signal);
    record.promptStarted = true;
    const acknowledgement = await controller.prompt({ requestId: record.id,
      sessionId: record.metadata.sessionId, mode: 'queue', content: [{ type: 'text', text }],
    }, signal);
    if (acknowledgement?.accepted === false) record.delivery = 'not-accepted';
    if (acknowledgement?.accepted !== true) throw new Error('DSH did not acknowledge the handoff prompt');
    // Admission transfers ownership to the ordinary Session. Later cancellation
    // must not turn the accepted handoff into a failure or stop the target Agent.
    progress(onProgress, 'DSH accepted the conversation handoff');
    return { ...record.metadata, ok: true, accepted: true, delivery: 'accepted' };
```

</details>

**依据 2 · 源码核查**：[src/session-handoff.js:130-139](https://github.com/biedongbin/dsh-claude-compat/blob/81f43d66c137ded65a94f70ce45cfb22abbe5530/src/session-handoff.js#L130-L139)

回执限量且独立于目标会话。

<details>
<summary>查看原文（10行）</summary>

```text
          ...(signal.aborted ? { cancelled: true } : {}),
          ...(record.createdSession || record.metadata.workspaceId ? { partial: true } : {}),
        };
      }).finally(() => {
        completed.push(requestId);
        while (completed.length > RECEIPT_HISTORY) receipts.delete(completed.shift());
      });
    }
    // Callers receive detached metadata; a UI cannot corrupt a cached receipt.
    return structuredClone(await record.promise);
```

</details>

**依据 3 · 作者声明**：[README.zh-CN.md:78-83](https://github.com/biedongbin/dsh-claude-compat/blob/81f43d66c137ded65a94f70ce45cfb22abbe5530/README.zh-CN.md#L78-L83)

作者已有声明与实际启用的区分。

```text

**总览页将发现条目、阅读文件与翻译集中到一处。** 浏览技能、命令、Agents、规则、Hooks、MCP 声明及插件，按插件查看能力，并检查同名候选；Claude 侧已禁用的插件仍然可见。计数表示发现的清单，不是运行时挂载快照。MCP 清单只读解析，不执行 `headersHelper`；插件 Hooks 与规则仅展示声明，本桥接不会注入它们。

- **DSH 开关：** 按项目从桥接技能目录中过滤技能、命令和 Agents；插件开关只批量控制这三类。状态保存在 `.dsh/claude-compat-state.json`，与 Claude Code 侧启用状态分开。规则、Hooks 与 MCP 条目仅供查看，关闭插件不会卸载其 MCP 或 Hooks。
- **阅读与管理文件：** 在查看器打开有文件的条目、复制路径，并将受支持的项目文件移入项目回收站；恢复时不会覆盖已有文件。
- **仅供查看的翻译：** 将正文译为当前 DSH 界面语言，原文与译文并排显示。原文件不变；围栏代码块原样保留，不发送给翻译提供方。结果按原文内容与目标语言缓存到磁盘；命中缓存不发起提供方调用，**重新翻译**会请求新译文。优先使用 DSH 翻译服务；未挂载该服务时，使用配置的默认模型逐段翻译，消耗模型 token，并可能产生费用。大文件可能需要多次调用。关闭并重新打开查看器可恢复进度；失败、取消或截断的输出不会作为成功译文保存。
```

#### 缺口

- 回执扩展与对照尚未实现
  **影响**：不计入当前创新和采用效果
  **进一步探讨**：试验区分空白会话、提示受理和真实读取结果，独立记录用户判断

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
