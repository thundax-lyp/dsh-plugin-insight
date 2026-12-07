# DSH Bot

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)

源码版本：[5c7aeaa](https://github.com/MJ-CJM/DSH-Bot/tree/5c7aeaa583029807e3138a89230bd5f37a659287/packages/dsh-bot)

<!-- BEGIN META -->
[![GitHub ★ 142](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=142&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/MJ-CJM/DSH-Bot) [![npm 30d 3,052](https://img.shields.io/static/v1?label=npm+30d&message=3%2C052&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-botgroup) [![最新发布 2026-12-03](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-03&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-botgroup)
<!-- END META -->

> **功能**：在 DSH 中配置长期使用的 Bot，按成员和角色组成群组，并保存群会话与参考记忆。

> **亮点**：[Q01](#research-q01) 把角色、参与名单和群会话收在同一条可回查记录中。

> **主要限制**：[Q02](#research-q02) 成员变化和重启后的资料范围需要独立验证。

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
  - [Q01 · 群组怎样保存固定角色和当前参与者？](#detail-section-11)
  - [Q02 · 群资料授权和 Bot 参考记忆分别落在哪里？](#detail-section-12)
  - [Q03 · 安装后的启动依赖和失败边界是什么？](#detail-section-13)
  - [Q04 · 何时值得由两个会话改用 Bot 群？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：重复进行草稿起草与复核，且需要核对参与名单的 DSH 用户。

使用两个普通 DSH 会话，人工向复核者转交公开材料和前次草稿。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| Bot 群组 | 记录角色和会话 | 成稿独立验收 |
| 参考记忆 | 在 Bot 上维护资料 | 回读授权与版本 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| 兼容 DSH 与网页服务 | 必需 | 挂载 Bot 群 | 改用普通会话 |
| 可用 Bot 和模型 | 执行需要 | 分派起草和复核 | 继续人工转交 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 创建 | 用户指明两个角色 | 成员与角色对应 |
| 复核 | 用户检查稿件和收件 | 单独核对交付和来源 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 开始 | 兼容 profile | 校验成员和版本 | 无部署耗时 |
| 持续 | Bot 各自的模型消耗 | 检查产出和授权 | 无用量或节时测量 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 复核转交 | 持久群和成员身份 | 文档质量与效率 |
| 资料范围 | 批准时成员版本与记忆绑定 | 实际启停后的读取 |

> **思考**：[Q02](#research-q02) 成员变化和重启后的资料范围需要独立验证。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 把角色、参与名单和群会话收在同一条可回查记录中。

[Q01](#research-q01) 操作标识和摘要用于避免不确定创建被盲目重复。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 成员变化和重启后的资料范围需要独立验证。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 并行对照同一份公开稿件，比较成稿和转交成本。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持群管理与记忆绑定。未验证真实宿主运行、复核质量或资料授权恢复。

- 已检查：作者 README、包清单、源码路径 packages/dsh-bot/README.md、packages/dsh-bot/cordis.patch.yml、packages/dsh-bot/package.json、packages/dsh-bot/src/host/groups/members.ts、packages/dsh-bot/src/host/index.ts、packages/dsh-bot/src/host/reference-memory/service.ts、packages/dsh-bot/src/index.ts 及固定范围 inventory；组件：packages/dsh-bot。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 packages/dsh-bot 的发布、宿主、群创建和参考记忆。未运行。
- 下一步：核对独立 profile 的实际启动，再回读群成员、批准和参考记忆范围。

**分析版本**

- **仓库**：[MJ-CJM/DSH-Bot](https://github.com/MJ-CJM/DSH-Bot)
- **版本号**：0.7.8（[固定提交 5c7aeaa](https://github.com/MJ-CJM/DSH-Bot/tree/5c7aeaa583029807e3138a89230bd5f37a659287)）
- **版本日期**：2026-12-03（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 待验证资料范围旁可见的成员版本能否减少误发。

核对独立 profile 的实际启动，再回读群成员、批准和参考记忆范围。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 3 | 344 | — | — | 8146 |
| .ts | source | 380 | 57213 | 54732 | 1713 | — |
| .mjs | source | 9 | 1708 | 1621 | 82 | — |
| .tsx | source | 125 | 21442 | 20770 | 312 | — |
| .ts | test | 215 | 36875 | 35199 | 444 | — |
| .mjs | test | 135 | 19299 | 18803 | 268 | — |
| .tsx | test | 85 | 18598 | 17385 | 364 | — |
| .mts | test | 1 | 107 | 103 | 4 | — |
| .ts | example | 5 | 378 | 345 | 9 | — |
| .mjs | example | 3 | 712 | 665 | 32 | — |

</details>

**活跃度**

[![Issue 未关闭 9](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=9&color=737b86&logo=github)](https://github.com/MJ-CJM/DSH-Bot/issues?q=is%3Aissue+is%3Aopen) [![近30天关闭 11](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=11&color=737b86&logo=github)](https://github.com/MJ-CJM/DSH-Bot/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)

暂未获取：近30天新建。

统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在 DSH 中怎样组织固定角色的 Bot 群处理文档任务，并检查组成员、会话和资料范围？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 群组怎样保存固定角色和当前参与者？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

重复做稿件起草和复核时，用户可在 DSH 建立一组 Bot，使参与角色和会话处在同一个群组记录中。创建先校验角色与成员一致性，按操作 ID 持久存储创建意图，再建立底层会话关联。以相同操作重复请求会复用已有记录，相同 ID 对应不同内容会被拒绝。相比手工维护两个聊天与互相转发，它提供可定位的群会话和参与名单。群记录本身无法证明任一 Bot 已完成复核。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-bot/src/host/groups/members.ts:31-58](https://github.com/MJ-CJM/DSH-Bot/blob/5c7aeaa583029807e3138a89230bd5f37a659287/packages/dsh-bot/src/host/groups/members.ts#L31-L58)

校验角色，已有请求按摘要识别。

<details>
<summary>查看原文（28行）</summary>

```text
  async create(value: unknown, authority?: SupergroupAuthority) {
    const input = parse(groupCreateSchema, value);
    if (input.memberRoles?.some(row => !input.members.some(bot => sameBot(bot, row.bot))) ||
        new Set(input.memberRoles?.map(row => JSON.stringify(row.bot))).size !== (input.memberRoles?.length ?? 0)) throw new OperationError('invalid');
    return this.state.queue.run(async () => {
      this.state.check();
      const id = `group:${digest(input.operationId)}`,
        hash = digest(input);
      if (this.state.table('deletions').get(id)) throw new OperationError('conflict');
      const prior = this.state.table('groups').get(id);
      if (prior) {
        if (prior.createDigest !== hash) throw new OperationError('conflict');
        if (prior.supergroup && !authority || !prior.supergroup && authority) throw new OperationError('approval-denied');
        if (authority) { await validateSupergroupAuthority(this.state, authority, prior); this.state.supergroupAuthorities.set(prior.id, authority); }
        return prior;
      }
      if (authority) {
        if (input.autoAllowExport) throw new OperationError('approval-denied');
        await validateSupergroupAuthority(this.state, authority);
        if (input.members.some(key => !authority.readers.some(reader => sameBot(key, reader)))) throw new OperationError('approval-denied');
      }
      this.state.checkMemberLimit(input.members, Boolean(authority));
      await this.state.validateMembers(input.members);
      this.state.route();
      if (!normalizeSessionTitle(input.name, Number.MAX_SAFE_INTEGER)) throw new OperationError('invalid');
      const cwd = input.cwd ?? (await this.state.registry.ensureBotsWorkspace()).path;
      if (input.cwd)
        await validateDefaultCwd(cwd).catch(() => {
```

</details>

**依据 2 · 源码核查**：[packages/dsh-bot/src/host/groups/members.ts:61-99](https://github.com/MJ-CJM/DSH-Bot/blob/5c7aeaa583029807e3138a89230bd5f37a659287/packages/dsh-bot/src/host/groups/members.ts#L61-L99)

保存原生会话标识、成员版本和创建意图。

<details>
<summary>查看原文（39行）</summary>

```text
      const at = Date.now();
      const g: GroupRecord = {
        id,
        operationId: input.operationId,
        createDigest: hash,
        name: input.name,
        rootSessionId: `group-root-${randomUUID()}`,
        rootPresetId: GROUP_ROOT_PRESET,
        cwd,
        mode: input.mode,
        ...(input.onDemand !== undefined ? { onDemand: input.onDemand } : {}),
        ...(input.memberRoles ? { memberRoles: input.memberRoles } : {}),
        ...(input.townCardId !== undefined ? { townCardId: input.townCardId } : {}),
        ...(input.playbook !== undefined ? { playbook: input.playbook } : {}),
        ...(input.starterPrompt !== undefined ? { starterPrompt: input.starterPrompt } : {}),
        membershipRevision: 1,
        ...(input.autoAllowExport ? {
          exportApprovals: input.members.map(bot => ({
            bot,
            members: [...input.members],
            membershipRevision: 1,
            enabledAt: at,
          })),
        } : {}),
        revision: 1,
        archived: false,
        state: 'creating',
        createdAt: at,
        updatedAt: at,
        schemaVersion: 1,
        ...(authority ? { supergroup: supergroupMetadata(authority) } : {}),
      };
      // Durable create intent exists before the native side effect. No implicit retry of an uncertain create.
      await this.state.putGroup(g);
      if (authority) this.state.supergroupAuthorities.set(g.id, authority);
      try {
        for (const [order, key] of input.members.entries()) {
          const m: GroupMember = {
            id: `member:${randomUUID()}`,
```

</details>

#### 缺口

- 没有实装双角色写作。
  **影响**：不能确认转发顺序和复核质量。
  **进一步探讨**：核对群成员、每条消息与实际文档。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 群资料授权和 Bot 参考记忆分别落在哪里？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

普通群可为当时成员设定资料导出许可，存储时连同成员集合和版本保存。受额外授权的群校验读者范围，拒绝自动允许导出。参考记忆另由 Bot 的绑定记录与期望版本协调，调用先准备指定 Bot 的服务，写冲突则需重新回读。这些是不同层面的检查，正式导入稿件前仍应验收成员变动、撤回和重启后读取范围。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-bot/src/host/groups/members.ts:37-53](https://github.com/MJ-CJM/DSH-Bot/blob/5c7aeaa583029807e3138a89230bd5f37a659287/packages/dsh-bot/src/host/groups/members.ts#L37-L53)

区别普通与额外授权群。

<details>
<summary>查看原文（17行）</summary>

```text
      const id = `group:${digest(input.operationId)}`,
        hash = digest(input);
      if (this.state.table('deletions').get(id)) throw new OperationError('conflict');
      const prior = this.state.table('groups').get(id);
      if (prior) {
        if (prior.createDigest !== hash) throw new OperationError('conflict');
        if (prior.supergroup && !authority || !prior.supergroup && authority) throw new OperationError('approval-denied');
        if (authority) { await validateSupergroupAuthority(this.state, authority, prior); this.state.supergroupAuthorities.set(prior.id, authority); }
        return prior;
      }
      if (authority) {
        if (input.autoAllowExport) throw new OperationError('approval-denied');
        await validateSupergroupAuthority(this.state, authority);
        if (input.members.some(key => !authority.readers.some(reader => sameBot(key, reader)))) throw new OperationError('approval-denied');
      }
      this.state.checkMemberLimit(input.members, Boolean(authority));
      await this.state.validateMembers(input.members);
```

</details>

**依据 2 · 源码核查**：[packages/dsh-bot/src/host/groups/members.ts:74-91](https://github.com/MJ-CJM/DSH-Bot/blob/5c7aeaa583029807e3138a89230bd5f37a659287/packages/dsh-bot/src/host/groups/members.ts#L74-L91)

保存批准时的成员版本。

<details>
<summary>查看原文（18行）</summary>

```text
        ...(input.playbook !== undefined ? { playbook: input.playbook } : {}),
        ...(input.starterPrompt !== undefined ? { starterPrompt: input.starterPrompt } : {}),
        membershipRevision: 1,
        ...(input.autoAllowExport ? {
          exportApprovals: input.members.map(bot => ({
            bot,
            members: [...input.members],
            membershipRevision: 1,
            enabledAt: at,
          })),
        } : {}),
        revision: 1,
        archived: false,
        state: 'creating',
        createdAt: at,
        updatedAt: at,
        schemaVersion: 1,
        ...(authority ? { supergroup: supergroupMetadata(authority) } : {}),
```

</details>

**依据 3 · 源码核查**：[packages/dsh-bot/src/host/reference-memory/service.ts:70-100](https://github.com/MJ-CJM/DSH-Bot/blob/5c7aeaa583029807e3138a89230bd5f37a659287/packages/dsh-bot/src/host/reference-memory/service.ts#L70-L100)

参考记忆绑定、版本冲突与读取。

<details>
<summary>查看原文（31行）</summary>

```text
    }
    return this.control.run(async () => {
      await this.assertBot(r.bot);
      let graph: z.output<typeof graphSchema> | undefined, copy: CopyReceipt | undefined;
      if (r.action === 'configure') {
        const old = this.binding(r.bot);
        if ((old?.revision ?? 0) !== r.expectedRevision) throw new OperationError('conflict');
        await this.stop(r.bot);
        await this.domain.table('bindings').put(
          keyOf(r.bot),
          graphBindingSchema.parse({
            bot: r.bot,
            mode: r.mode,
            provider: 'mcp-reference',
            packageVersion: REFERENCE_VERSION,
            sourceCommit: REFERENCE_SOURCE,
            scope: 'main-only',
            revision: r.expectedRevision + 1,
            fileIdentity: old?.fileIdentity ?? digest([r.bot, 'initial']),
          }),
        );
        if (r.mode !== 'internal') await this.applyNow(r.bot);
      } else if (r.action === 'apply') await this.applyNow(r.bot);
      else if (r.action === 'tool') {
        if (hasCredential(JSON.stringify(r.call))) throw new OperationError('invalid');
        const l = await this.ready(r.bot);
        graph = await l.agent.runMaintenance(async (signal) => {
          const value = await this.call(l, r.call.tool, r.call.arguments, signal);
          if (r.call.tool === 'search_nodes' || r.call.tool === 'read_graph') return parse(graphSchema, value);
          return this.read(l, signal);
        });
```

</details>

#### 缺口

- 未运行成员替换和许可撤回测试。
  **影响**：不能把静态检查当部署后的资料隔离证明。
  **进一步探讨**：使用合成稿件测试批准、拒绝和成员替换。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 安装后的启动依赖和失败边界是什么？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、效果与总成本

#### 完整回答

DSH profile 装载发布入口，客户端与群组功能依靠声明里的宿主和网页能力。装载器在运行 Host 模块前校验组件清单版本与摘要，版本不一致时要求重启。摘要校验能发现发布目录内容错配，无法由此推断发行签名或真实打包来源。维护者应确认实际使用版本、当前 profile 和宿主启动结果，再导入工作数据。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-bot/package.json:35-68](https://github.com/MJ-CJM/DSH-Bot/blob/5c7aeaa583029807e3138a89230bd5f37a659287/packages/dsh-bot/package.json#L35-L68)

宿主依赖、发布目录和兼容区间。

<details>
<summary>查看原文（34行）</summary>

```text
  "files": [
    "lib",
    "cordis.patch.yml",
    "locale/*.json",
    "icon.svg",
    "assets/logo-1024.png",
    "/README.md",
    "/README.en.md",
    "LICENSE",
    "THIRD_PARTY_NOTICES.txt"
  ],
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "immediately": true,
      "inject": [
        "@deepseek-ai/dsh-client-ui-layout",
        "@deepseek-ai/dsh-client-ui-sidebar",
        "@deepseek-ai/dsh-client-ui-workspace",
        "@deepseek-ai/dsh-client-ui-conversation",
        "@deepseek-ai/dsh-client-ui-sidebar-right",
        "@deepseek-ai/dsh-client-ui-chat",
        "@deepseek-ai/dsh-client-ui-input-trigger"
      ]
    }
  },
  "engines": {
    "dsh": ">=0.2.1-rc.2 <0.3.0"
  },
  "scripts": {
    "build": "node build/clean.mjs && tsc -p tsconfig.build.json && node build/host-versions.mjs && node build/client.config.ts && node build/proactive-coordinator.mjs",
```

</details>

**依据 2 · 源码核查**：[packages/dsh-bot/src/index.ts:12-53](https://github.com/MJ-CJM/DSH-Bot/blob/5c7aeaa583029807e3138a89230bd5f37a659287/packages/dsh-bot/src/index.ts#L12-L53)

检查清单组件与运行时版本，再装载 Host。

<details>
<summary>查看原文（42行）</summary>

```text
function verifyInstallation() {
  const manifest = JSON.parse(readFileSync(new URL('./module-manifest.json', import.meta.url), 'utf8')) as {
    version: string; files: Record<string, string>;
  };
  if (manifest.version !== VERSION) throw new Error('Mixed installation');
  for (const [path, hash] of Object.entries(manifest.files)) {
    if (!/^(?:host|shared)\/[\w./-]+\.js$|^typert[\w.-]*\.js$/.test(path) || path.split('/').includes('..'))
      throw new Error('Invalid module manifest');
    const bytes = readFileSync(new URL(`./${path}`, import.meta.url));
    if (createHash('sha256').update(bytes).digest('hex') !== hash) throw new Error('Incomplete installation');
  }
  return manifest;
}
let runtime: typeof import('./host/index.js') | undefined;
try {
  const manifest = verifyInstallation();
  // Old releases load this exact URL. A retained namespace is the cache witness.
  const schema = await import('./shared/schema.js');
  if (!('DSH_BOT_MODULE_VERSION' in schema) || schema.DSH_BOT_MODULE_VERSION !== VERSION)
    throw new Error('Cached legacy schema');
  // Stable URLs retain public class/service identity. Verify all loaded namespaces before apply.
  for (const path of Object.keys(manifest.files)) {
    const url = new URL(`./${path}`, import.meta.url).href;
    const module = await import(/* @vite-ignore */ url);
    if (module.DSH_BOT_MODULE_VERSION !== VERSION) throw new Error('Cached module from another release');
  }
  const runtimeUrl = new URL('./host/index.js', import.meta.url).href;
  runtime = await import(/* @vite-ignore */ runtimeUrl);
} catch {
  // No registry apply, storage open or migrations have run. Never expose raw linker diagnostics.
}
export const inject = runtime?.inject ?? [];
export type Config = HostConfig;
export const Config: typeof import('./host/index.js').Config = runtime?.Config
  ?? Schema.transform(Schema.any(), () => { throw new Error(restart); }).default({}).volatile();
export type DshBotRegistry = import('./host/index.js').DshBotRegistry;
export const DshBotRegistry = runtime?.DshBotRegistry;
export function apply(ctx: Context, config: ReturnType<typeof Config>): void {
  // Even an already cached bootstrap must refuse a subsequently replaced installation.
  try { verifyInstallation(); } catch { throw new Error(restart); }
  if (!runtime) throw new Error(restart);
  runtime.apply(ctx, config);
```

</details>

**依据 3 · 源码核查**：[packages/dsh-bot/src/host/index.ts:45-102](https://github.com/MJ-CJM/DSH-Bot/blob/5c7aeaa583029807e3138a89230bd5f37a659287/packages/dsh-bot/src/host/index.ts#L45-L102)

Bot 注册和宿主服务。

<details>
<summary>查看原文（58行）</summary>

```text
export const inject = [
  'storageDomain',
  'agentPresets',
  'typert',
  'loader',
  'tools',
  'agents',
  'sessionController',
  'sessionPersistence',
  'sessions',
  'workspaceRegistry',
  'subagents',
];
export function apply(ctx: Context, config: ReturnType<typeof Config>): void {
  let automation: Awaited<ReturnType<typeof startAutomation>> | undefined;
  let status: AutomationStatus = { state: 'starting' };
  const snapshot = (): RegistryConfig => {
    const validated = config.get();
    if (!validated) throw new Error('DSH-Bot settings are missing');
    return structuredClone(validated) as RegistryConfig;
  };
  let applied = snapshot();
  let supergroup: Supergroup | undefined;
  const proactive = new ProactiveLifecycle(ctx, () => applied);
  proactive.install();
  ctx.effect(() => ctx.on('loader/volatile-update', () => {
    const next = snapshot();
    const hot = onlyProactiveChanged(applied, next);
    const supergroupHot = onlySupergroupChanged(applied, next);
    applied = next;
    if (supergroupHot) {
      registry.config.supergroup = structuredClone(next.supergroup);
      void supergroup?.configChanged().catch(error => ctx.logger.error('[dsh-bot] Supergroup settings update failed', {
        phase: 'supergroup-config-update', ...redactedErrorMetadata(error),
      }));
      ctx.emit('dsh-bot/supergroup-changed');
    } else if (hot) {
      void proactive.replace().catch(error => ctx.logger.error('[dsh-bot] proactive settings update failed', {
        phase: 'proactive-config-update', ...redactedErrorMetadata(error),
      }));
    } else {
      proactive.stopAdmission();
      void ctx.fiber.restart().catch(error => ctx.logger.error('[dsh-bot] settings restart failed', {
        phase: 'settings-restart', ...redactedErrorMetadata(error),
      }));
    }
  }), 'dsh-bot: native volatile settings');
  ctx.effect(() => ctx.typert.register(AUTOMATION_HOST), 'dsh-bot: native schedule contract');
  new AutomationStatusRemote(ctx, () => structuredClone(status));
  ctx.effect(() => ctx.typert.register(TYPERT), 'dsh-bot: Host Remote contract');
  const registry = new DshBotRegistry(ctx, structuredClone(applied), () => ctx.loader.await());
  new DshBotMemoryRemote(ctx);
  new DshBotActivityRemote(ctx);
  if (registry.config.enableBotManageInStandard) registerStandardBotManage(ctx);
  let integrations: { close(): Promise<void> } | undefined;
  let collaboration: Collaboration | undefined;
  let groups: Groups | undefined;
  let town: TownService | undefined;
```

</details>

#### 缺口

- 未安装 npm 制品或执行跨版本重启。
  **影响**：无法确认宿主集成和恢复。
  **进一步探讨**：在独立 profile 核对版本和启动，随后重启并回读。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 何时值得由两个会话改用 Bot 群？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

先比较人工转交与群组转交同一份公开材料的写作和复核结果，观察是否省掉材料搬运以及错发会话后的确认时间。保留人工验收与群成员复核，如果重启后角色或收件范围难以核对，退回两段人工会话。待验证的改进是，在每次可见资料范围变化时同步显示成员版本，检验能否帮助用户减少复核期间的误发。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-bot/src/host/groups/members.ts:61-99](https://github.com/MJ-CJM/DSH-Bot/blob/5c7aeaa583029807e3138a89230bd5f37a659287/packages/dsh-bot/src/host/groups/members.ts#L61-L99)

创建后可根据成员版本与根会话安排对照。

<details>
<summary>查看原文（39行）</summary>

```text
      const at = Date.now();
      const g: GroupRecord = {
        id,
        operationId: input.operationId,
        createDigest: hash,
        name: input.name,
        rootSessionId: `group-root-${randomUUID()}`,
        rootPresetId: GROUP_ROOT_PRESET,
        cwd,
        mode: input.mode,
        ...(input.onDemand !== undefined ? { onDemand: input.onDemand } : {}),
        ...(input.memberRoles ? { memberRoles: input.memberRoles } : {}),
        ...(input.townCardId !== undefined ? { townCardId: input.townCardId } : {}),
        ...(input.playbook !== undefined ? { playbook: input.playbook } : {}),
        ...(input.starterPrompt !== undefined ? { starterPrompt: input.starterPrompt } : {}),
        membershipRevision: 1,
        ...(input.autoAllowExport ? {
          exportApprovals: input.members.map(bot => ({
            bot,
            members: [...input.members],
            membershipRevision: 1,
            enabledAt: at,
          })),
        } : {}),
        revision: 1,
        archived: false,
        state: 'creating',
        createdAt: at,
        updatedAt: at,
        schemaVersion: 1,
        ...(authority ? { supergroup: supergroupMetadata(authority) } : {}),
      };
      // Durable create intent exists before the native side effect. No implicit retry of an uncertain create.
      await this.state.putGroup(g);
      if (authority) this.state.supergroupAuthorities.set(g.id, authority);
      try {
        for (const [order, key] of input.members.entries()) {
          const m: GroupMember = {
            id: `member:${randomUUID()}`,
```

</details>

#### 缺口

- 无真实任务节时或模型消耗数据。
  **影响**：采用结论限于小规模验证。
  **进一步探讨**：记录成稿、复核准确率、搬运和恢复用时。

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)
