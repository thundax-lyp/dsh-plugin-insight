# DSH Skills Manager

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[813f535](https://github.com/MichengAI/dsh-skills-manager/tree/813f5354dbf968ad79f58fab376e82a4f541b9d2)

<!-- BEGIN META -->
[![GitHub ★ 650](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=650&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/MichengAI/dsh-skills-manager) [![npm 30d 117,369](https://img.shields.io/static/v1?label=npm+30d&message=117%2C369&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@michengai/dsh-skills-manager) [![最新发布 2026-12-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@michengai/dsh-skills-manager)
<!-- END META -->

> **功能**：在 DeepSeek Harness 中管理用户、项目和预设技能，支持仓库来源、标签、更新与回收。

> **亮点**：将真实技能来源、预设、仓库和更新记录集中到同一个管理路径；按内容签名与备份保留可审阅变更。有限的链接支持方便已管理跨盘路径的人使用。[Q01](#research-q01) [Q04](#research-q04)

> **主要限制**：停用可向 Git 工作传递取消，仍存在清理失败和状态提交边缘。对同名技能还应查真实 provider；路径能浏览也不证明任何挂载场景可更新。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 管理页同名条目怎样映射到选定 Agent？](#detail-section-11)
  - [Q02 · 两类宿主入口与新可接受链接的变更边界是什么？](#detail-section-12)
  - [Q03 · 关闭插件能否停止正在下载的仓库？](#detail-section-13)
  - [Q04 · 单技能更新失败可以回到何种状态？](#detail-section-14)
  - [Q05 · 谁适合有限试用，如何衡量回执质量？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：维护多个预设的 DSH 用户要更新一个已知来源的技能，确认真正生效的定义以及失败时能恢复的文件和记录。

手工用 Git 下载和复制技能，另查宿主真实 Provider、目录及上下文，再为回滚维护独立历史。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 按来源查看技能 | 区分预设、用户与项目 | 实际可见性受宿主 provider 影响 |
| 仓库更新与回退 | 预览变更并保留旧版备份 | 需确认真实目录与签名，跨卷有失败可能 |
| 停止联网操作 | 卸载时传递生命周期停止信号 | 需复查进程、缓存和仓库状态 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 已验证宿主 | 必需 | 加载设置入口与 provider | 界面或实际技能来源不可确认 |
| 可用 Git | 使用仓库时需 | 获取远程与刷新阶段目录 | 不能添加或刷新远程来源 |
| 可管理的数据卷与备份 | 更新时需 | 替换文件与回退 | 跨卷、权限或锁可能使更新终止 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 维护者确认真实根与预设 | 路径与目标 Agent 一致 |
| 预览更新 | 比较内容和来源后许可替换 | 看到可复查的文件与签名 |
| 复核收尾 | 回读已安装技能和备份 | Agent 所见、来源和文件一致，失败保全备份 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | Git 下载和测试空间 | 识别真实技能根及 provider | 金额和工时未知 |
| 持续 | 缓存、更新及备份文件占用 | 跟踪来源与同名冲突 | 变化频次未测 |
| 失败恢复 | 重复下载或使用备份占用 | 核查旧版文件、回执及真实进程 | 跨卷恢复未实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 集中管理 | 局部作用域和仓库来源 | 实际宿主中的结果一致性 |
| 复查更新 | 内容签名与上一版记录 | 减少多少返工 |
| 停用 | 信号可传入下载与探测 | 所有进程与阶段目录是否关闭 |

> **思考**：停用可向 Git 工作传递取消，仍存在清理失败和状态提交边缘。对同名技能还应查真实 provider；路径能浏览也不证明任何挂载场景可更新。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：将真实技能来源、预设、仓库和更新记录集中到同一个管理路径；按内容签名与备份保留可审阅变更。有限的链接支持方便已管理跨盘路径的人使用。[Q01](#research-q01) [Q04](#research-q04)

范围与来源绑定、原件内容签名和可恢复备份提供具体回查点。Git 停止尽力传递，仍应按实际进程和磁盘状态验收。

<a id="detail-section-5"></a>

### 1.4 主要限制

停用可向 Git 工作传递取消，仍存在清理失败和状态提交边缘。对同名技能还应查真实 provider；路径能浏览也不证明任何挂载场景可更新。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

只对已获授权的本地技能在隔离 Profile 试一次更新和恢复；实际 Agent 所见和文件记录对不上时先保全备份。[Q05](#research-q05)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持当前实际入口、取消传播与更新备份，跨卷、宿主矩阵与目标任务效果未执行验证。

- 已检查：作者 README、包清单、源码路径 CHANGELOG.zh-CN.md、src/core.ts、src/index.ts、src/repositories.ts、src/repository-git.ts、src/repository-updates.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核对用户根链接、路由与 provider、仓库刷新中止、更新和备份源码。未执行目标、测试、宿主管理和 Git 下载。
- 下一步：隔离 Profile 做一个已知技能的预览、更新和回退，并在模拟下载中停用插件，记录同名候选、进程和仓库状态。

**分析版本**

- **仓库**：[MichengAI/dsh-skills-manager](https://github.com/MichengAI/dsh-skills-manager)
- **版本号**：1.5.8（[固定提交 813f535](https://github.com/MichengAI/dsh-skills-manager/tree/813f5354dbf968ad79f58fab376e82a4f541b9d2)）
- **版本日期**：2026-12-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

把预览签名、来源与真实管理前后状态结合到一份回执，可能减少手工错认和无效重试。用同名技能和一次受控终止验证。[Q05](#research-q05)

隔离 Profile 做一个已知技能的预览、更新和回退，并在模拟下载中停用插件，记录同名候选、进程和仓库状态。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 11 | 3100 | — | — | 43398 |
| .js | source | 14 | 8781 | 8755 | 120 | — |
| .mjs | source | 9 | 1003 | 945 | 29 | — |
| .ts | source | 26 | 14812 | 13553 | 722 | — |
| .mjs | test | 61 | 20722 | 18928 | 739 | — |
| .mjs | example | 2 | 141 | 137 | 2 | — |
| .ts | test | 2 | 89 | 76 | 9 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/MichengAI/dsh-skills-manager/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 21](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=21&color=737b86&logo=github)](https://github.com/MichengAI/dsh-skills-manager/issues?q=is%3Aissue+created%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z) [![近30天关闭 22](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=22&color=737b86&logo=github)](https://github.com/MichengAI/dsh-skills-manager/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z)



统计日期：2026-12-08。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：Skills Manager 能否安全更新一个已使用的技能，并验证宿主可见性与收尾？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 管理页同名条目怎样映射到选定 Agent？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

维护多个 Agent 预设的 DSH 使用者要区分用户级、本项目及实际预设目录中的同名技能。插件注册全局和 Agent 作用域技能 provider；当前工作区的外部文件可加入相对应的候选集合，同时原生、预设的实际技能由宿主 provider 提供。相同名称按真实路径、作用域、来源优先级及启用状态形成候选和管理页回退提示，不能只根据名称判定本次协作用的是哪份文档。相对人工整理目录，此集成增加按同一工作区预览和更新的 UI，最后的可见性仍应从实际 Agent 的 provider 读取。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:511-515](https://github.com/MichengAI/dsh-skills-manager/blob/813f5354dbf968ad79f58fab376e82a4f541b9d2/src/index.ts#L511-L515)

同时配置全局和 Agent 作用域 provider。

```text
  ctx.effect(() => ctx.skills.registerProvider((control) => externalSkillProvider(control, providerInvalidators)), "skills-manager global external skills provider");
  ctx.effect(() => registerAgentSkillProviders(ctx, providerInvalidators), "skills-manager agent-scoped external skills providers");

  if (ctx.tools && typeof ctx.tools.register === "function") {
    ctx.effect(() => ctx.tools!.register({
```

**依据 2 · 源码核查**：[src/core.ts:4543-4568](https://github.com/MichengAI/dsh-skills-manager/blob/813f5354dbf968ad79f58fab376e82a4f541b9d2/src/core.ts#L4543-L4568)

原生与预设交给宿主，并保留停用覆盖层。

<details>
<summary>查看原文（26行）</summary>

```text
    const project = root.scope === "project";
    // Shared Agent 继续由 manager 提供递归发现与链接副本，不因开放文件管理而丢失调用候选。
    const policyOnly = (root.mutable && root.key !== "agents") || root.key === "dsh-office";
    // 回退副本也必须覆盖组内更高优先级的原生条目，防止宿主重新选中已停用副本。
    const overlayRank = group.length > 1
      ? Math.min(...group.map((item) => Math.min(item.root.rank, item.entry.providerRank ?? item.root.rank))) - 1
      : undefined;
    // 原生根与预设根由宿主自己的 provider 提供；来源停用或单技能停用必须发布覆盖层，否则停用不生效。
    const needsOverlay =
      !policyOnly ||
      group.length > 1 ||
      policy.override !== undefined ||
      !entry.invocationPolicyValid ||
      policyResult.writable === false ||
      !policy.sourceEnabled;
    if (!needsOverlay) continue;
    const candidateName = canonicalSkillName({ root, entry, policy });
    if (!KEBAB_RE.test(candidateName)) continue;
    candidates.push({
      name: candidateName,
      description: entry.description,
      invocation: {
        modelInvocable: policy.modelInvocable,
        userInvocable: policy.userInvocable,
      },
      provider: "dsh-skills-manager-external",
```

</details>

**依据 3 · 源码核查**：[src/core.ts:4675-4687](https://github.com/MichengAI/dsh-skills-manager/blob/813f5354dbf968ad79f58fab376e82a4f541b9d2/src/core.ts#L4675-L4687)

按真实路径去重再进行作用域排序。

<details>
<summary>查看原文（13行）</summary>

```text
/** 真实路径去重后按声明名分组；管理页与当前工作区 provider 共用来源优先级。 */
function groupLoadableSkillsByName<T extends SkillItem>(items: T[]): Map<string, T[]> {
  const groups = new Map<string, T[]>();
  // 同分时明确优先项目作用域，再按来源与条目标识决胜，不依赖调用方插入顺序。
  const compareText = (a: string, b: string) => a < b ? -1 : a > b ? 1 : 0;
  for (const item of [...items].sort((a, b) =>
    a.root.rank - b.root.rank ||
    Number(b.root.scope === "project") - Number(a.root.scope === "project") ||
    compareText(a.root.key, b.root.key) ||
    compareText(a.entry.name, b.entry.name),
  )) {
    if (!item.entry.loadable) continue;
    const name = canonicalSkillName(item);
```

</details>

#### 缺口

- 未读目标宿主运行中的 provider 合并结果
  **影响**：不能保证所有 DSH 构建与设置页显示一致
  **进一步探讨**：用合成同名技能比对实际预设和工作区的候选来源

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 两类宿主入口与新可接受链接的变更边界是什么？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

标准 connection.fetch 优先注册。如果未有连接，则走 WebServer 回退，后到的官方连接就绪后切换入口；不能从源码宣称任意反代前缀、Web 与桌面均通过安装测试。固定更新日志主张 0.2.3-alpha.4 兼容，当前材料支持作者声明等级。

文件端有新的合法用户目录链接处理。根检查对确认的 DSH 用户根和预设使用 stat 核对真实目录，其他目录仍要求非链接的目录。选择器可显示符号链接和 Windows Junction 指向的真实目录；后续导入还会检查断链、循环和非常规文件。文件权限仍属于使用者和宿主。管理员应确认链接实际落点及挂载卷，先在专用测试目录比对读取与写入的文件范围，再转到日常环境。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:1036-1056](https://github.com/MichengAI/dsh-skills-manager/blob/813f5354dbf968ad79f58fab376e82a4f541b9d2/src/index.ts#L1036-L1056)

优先连接注册并注销回退路由。

<details>
<summary>查看原文（21行）</summary>

```text
  // 方案 A：优先官方标准 connection.fetch.register
  const registerConnectionRoutes = (connCtx: HostContext) => {
    if (!hasConnectionFetch(connCtx)) return () => {};
    const connection = safeGetService<HostContext["connection"]>(connCtx, "connection")!;

    // 官方 connection 服务一旦就绪，立即彻底注销 webServer 回退路由，消除 longest-prefix 压制
    unregisterFallback();

    const doRegister = () => {
      const disposers = routes.map((route) =>
        connection.fetch!.register({
          path: route.path,
          methods: route.methods,
          requestBody: route.requestBody ?? "buffered",
          fetch: route.fetch,
        })
      );
      return () => {
        for (const disposer of disposers) {
          try {
            disposer();
```

</details>

**依据 2 · 源码核查**：[src/index.ts:1311-1333](https://github.com/MichengAI/dsh-skills-manager/blob/813f5354dbf968ad79f58fab376e82a4f541b9d2/src/index.ts#L1311-L1333)

服务缺失时选择 WebServer 并监听连接晚到。

<details>
<summary>查看原文（23行）</summary>

```text
  if (hasConnectionFetch(ctx)) {
    // 官方 connection 服务已就绪：同步在当前上下文注册，错误立即向当前 plugin fiber 冒泡
    connectionDisposer = registerConnectionRoutes(ctx);
  } else {
    // connection 尚不可用：挂载轻量宿主（dsh-go 等）webServer 回退路由
    const hostInject = safeGetMethod(ctx, "inject");
    if (hostInject) {
      hostInject(["webServer"], (webScope: HostContext) => {
        webServerDisposer = registerWebServerFallback(webScope);
      });
      // 监听晚到的 connection 服务（消除启动顺序竞态）：一旦就绪立即注销 webServer 回退并接管
      hostInject(["connection"], (connScope: HostContext) => {
        if (hasConnectionFetch(connScope)) {
          connectionDisposer = registerConnectionRoutes(connScope);
        }
      });
    } else {
      if (safeGetService(ctx, "webServer")) {
        webServerDisposer = registerWebServerFallback(ctx);
      } else {
        ctx.logger?.warn?.("Skills Manager routes require authenticated connection.fetch or webServer");
      }
    }
```

</details>

**依据 3 · 源码核查**：[src/core.ts:1765-1779](https://github.com/MichengAI/dsh-skills-manager/blob/813f5354dbf968ad79f58fab376e82a4f541b9d2/src/core.ts#L1765-L1779)

决定哪种根路径检查允许跟进链接。

<details>
<summary>查看原文（15行）</summary>

```text
function allowsLinkedUserRoot(root: RootInput, definition: SkillRoot | null, directory: string) {
  if (definition?.key === "dsh" || definition?.kind === "preset") return true;
  if (typeof root === "string" && resolve(directory) === resolve(dshRootPath())) return true;
  return false;
}

async function isAccessibleSkillRootDirectory(root: RootInput, definition: SkillRoot | null, directory: string) {
  const rootPath = resolve(directory);
  if (allowsLinkedUserRoot(root, definition, directory)) {
    const st = await statOrNull(rootPath);
    return !!(st && st.isDirectory());
  }
  const rootStat = await lstatOrNull(rootPath);
  return !!(rootStat && rootStat.isDirectory() && !rootStat.isSymbolicLink());
}
```

</details>

**依据 4 · 源码核查**：[src/core.ts:3749-3789](https://github.com/MichengAI/dsh-skills-manager/blob/813f5354dbf968ad79f58fab376e82a4f541b9d2/src/core.ts#L3749-L3789)

实际递归导入校验文件类型、深度、真实路径及循环。

<details>
<summary>查看原文（41行）</summary>

```text
/** 允许指向真实目录/文件的来源软链，但拒绝断链、循环引用、非常规文件与超深目录。 */
async function validateImportSourceTree(source: string) {
  const pending: { path: string; depth: number; ancestors: Set<string> }[] = [
    { path: source, depth: 0, ancestors: new Set<string>() },
  ];
  while (pending.length) {
    const current = pending.pop()!;
    let st;
    try {
      st = await fs.stat(current.path);
    } catch {
      const lst = await lstatOrNull(current.path);
      if (lst?.isSymbolicLink()) {
        throw codedError(
          `技能来源包含无效或循环符号链接: ${current.path}`,
          "error.source.symlink",
          { path: current.path },
        );
      }
      throw codedError(
        `路径不存在或不可读: ${current.path}`,
        "error.source.notFound",
        { path: current.path },
      );
    }
    if (st.isFile()) continue;
    if (!st.isDirectory()) {
      throw codedError(
        `技能来源包含无效或循环符号链接: ${current.path}`,
        "error.source.symlink",
        { path: current.path },
      );
    }
    if (current.depth > MAX_SOURCE_DEPTH)
      throw codedError(
        `skill 来源目录层级超过 ${MAX_SOURCE_DEPTH} 层: ${source}`,
        "error.source.tooDeep",
        { depth: MAX_SOURCE_DEPTH, path: source },
      );
    const realDir = pathIdentity(await fs.realpath(current.path));
    if (current.ancestors.has(realDir)) {
```

</details>

**依据 5 · 作者声明**：[CHANGELOG.zh-CN.md:3-11](https://github.com/MichengAI/dsh-skills-manager/blob/813f5354dbf968ad79f58fab376e82a4f541b9d2/CHANGELOG.zh-CN.md#L3-L11)

作者声明新宿主兼容与停用行为。

```text
## [1.5.8] - 2026-12-07

### DeepSeek Harness 0.2.3-alpha.4 官方宿主兼容

- **支持 DeepSeek Harness 0.2.3-alpha.4 官方宿主**：完成对最新官方宿主 `0.2.3-alpha.4` 的适配与兼容性验证（兼容 `0.2.2-rc.1` 至 `0.2.3-alpha.4`），确保在最新 Web 与桌面端宿主下稳定管理技能。

### 停用插件时及时中止进行中的 Git 仓库拉取

- **停用插件立即停止后台 Git 操作**：当停用或卸载 Skills Manager 时，正在进行的远程仓库连通性校验与 Git 拉取会立即被中止，并清理临时下载目录，不再继续在后台运行或向本机仓库缓存与状态文件写入内容，同时展示明确的中文与英文中止提示（#106）。
```

#### 缺口

- 未做官方和轻量宿主矩阵、反代和挂载卷测试
  **影响**：兼容范围及链接实际写入落点尚未在目标部署确认
  **进一步探讨**：按授权的临时 Profile 逐一对照受控路径和生产反代前缀

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 关闭插件能否停止正在下载的仓库？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

当前入口创建插件生命周期信号，将其交给仓库管理器，在关闭路由时触发中止。新增路径让添加仓库的连通探测与刷新的下载有停止信号。Git 执行器收到中止后停止检查并尝试结束子进程树，正常等到退出与清理信号后返回，也有约两秒的中止回退期限，因此“收到中止响应”与“所有子进程已经消失”分开。刷新在阶段目录扫描后和实际写入前复查，尝试清理临时目录。

若停用发生在缓存目录重命名或状态写入边缘，前置检查与磁盘变更之间仍有异步窗口，清理也采用允许错误降级的逻辑。故可以确认停止传播与若干写入保护，不能保证任意时序都完全无副作用。应从中止结果、进程和实际缓存及仓库状态三处验收。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:475-491](https://github.com/MichengAI/dsh-skills-manager/blob/813f5354dbf968ad79f58fab376e82a4f541b9d2/src/index.ts#L475-L491)

从插件生命周期派发中止信号。

<details>
<summary>查看原文（17行）</summary>

```text
function apply(ctx: HostContext, config?: PluginConfig) {
  const log = makeLog();
  const lifetime = new AbortController();
  const abortLifetime = () => {
    if (!lifetime.signal.aborted) lifetime.abort();
  };
  if (typeof ctx.effect === "function") {
    ctx.effect(() => abortLifetime, "skills-manager lifetime abort");
  }
  const repositories = createRepositoryManager({
    log,
    maxRepositoryBytes: config?.maxRepositoryBytes,
    maxTransientBytes: config?.maxTransientBytes,
    gitTimeoutMs: config?.gitTimeoutMs,
    registeredWorkspaces: () => registeredWorkspacePaths(ctx),
    getPresetRoots: () => getPresetRootsCached(ctx),
    signal: lifetime.signal,
```

</details>

**依据 2 · 源码核查**：[src/index.ts:1336-1341](https://github.com/MichengAI/dsh-skills-manager/blob/813f5354dbf968ad79f58fab376e82a4f541b9d2/src/index.ts#L1336-L1341)

卸载返回函数实际触发中止和路由退出。

```text
  return () => {
    abortLifetime();
    try { connectionDisposer?.(); } catch {}
    try { webServerDisposer?.(); } catch {}
    unregisterFallback();
  };
```

**依据 3 · 源码核查**：[src/repository-git.ts:363-398](https://github.com/MichengAI/dsh-skills-manager/blob/813f5354dbf968ad79f58fab376e82a4f541b9d2/src/repository-git.ts#L363-L398)

进程树停止、退出确认和中止期限。

<details>
<summary>查看原文（36行）</summary>

```text
    const maybeFinishAbort = () => {
      if (aborted && childClosed && treeKilled) {
        finishReject(abortedRepoFailure());
      }
    };
    const onAbort = () => {
      if (settled || aborted) return;
      aborted = true;
      killed = true;
      clearTimeout(timer);
      stopWatchdog();
      // 同步等待子进程关闭与 taskkill 树清理结束，防止紧随的临时目录删除在 Windows 上撞 EBUSY。
      abortTimer = setTimeout(() => finishReject(abortedRepoFailure()), 2000);
      abortTimer.unref?.();
      killProcessTree(child, () => {
        treeKilled = true;
        maybeFinishAbort();
      });
    };

    child.stdout.on("data", (chunk) => {
      stdout += chunk;
    });
    child.stderr.on("data", (chunk) => {
      stderr += chunk;
    });

    const timer = setTimeout(() => {
      if (settled || aborted) return;
      killed = true;
      killProcessTree(child);
      finishReject(failure("Git 请求超时，请检查网络后重试", "error.repo.network"));
    }, timeoutMs);

    options.signal?.addEventListener("abort", onAbort, { once: true });
    if (options.signal?.aborted) onAbort();
```

</details>

**依据 4 · 源码核查**：[src/repositories.ts:715-731](https://github.com/MichengAI/dsh-skills-manager/blob/813f5354dbf968ad79f58fab376e82a4f541b9d2/src/repositories.ts#L715-L731)

添加仓库探测及写入前使用信号。

<details>
<summary>查看原文（17行）</summary>

```text
    add: async (input: RepositoryInput) => {
      if (isAborted()) throw abortedRepoFailure();
      const source = parseRepositoryInput(input);
      const shouldProbe = !gitFetch && defaultProbe && input.skipProbe !== true && process.env.DSH_SKILLS_MANAGER_SKIP_PROBE !== "1";
      if (shouldProbe) {
        // 所有来源都走 Git：添加阶段就校验连通性，缺 Git 会直接提示安装。
        await probeGitRemote(source.url || `https://github.com/${source.owner}/${source.name}.git`, signal ? { signal } : {});
      }
      if (isAborted()) throw abortedRepoFailure();
      return serialize(async () => {
        const data = await read();
        if (isAborted()) throw abortedRepoFailure();
        const id = createHash("sha256").update(JSON.stringify(source)).digest("hex").slice(0, 24);
        if (data.repositories.some((r) => r.id === id)) throw failure("该仓库已添加");
        if (data.repositories.length >= 30) throw failure("最多添加 30 个仓库");
        const repo: Repository = { ...source, id, skills: [], commit: null, refreshedAt: null, error: null };
        data.repositories.push(repo); await write(data); return repo;
```

</details>

**依据 5 · 源码核查**：[src/repositories.ts:762-790](https://github.com/MichengAI/dsh-skills-manager/blob/813f5354dbf968ad79f58fab376e82a4f541b9d2/src/repositories.ts#L762-L790)

下载使用临时目录，停止时尝试清理。

<details>
<summary>查看原文（29行）</summary>

```text
      let skills: RepositorySkill[] = [];
      let scanError: Repository["error"] = null;
      const dir = await cacheDirectory();
      const stageDir = join(dir, `.stage-${repo.id}-${randomUUID()}`);
      const removeStage = () => fs.rm(stageDir, { recursive: true, force: true, maxRetries: 10, retryDelay: 50 }).catch(() => undefined);
      try {
        const fetchOptions = { maxBytes: maxRepositoryBytes, maxTransientBytes, timeoutMs: gitTimeoutMs, ...(signal ? { signal } : {}) };
        const res = gitFetch
          ? await gitFetch(repo, stageDir, fetchOptions)
          : await fetchGitRepository(repo, stageDir, fetchOptions);
        if (isAborted()) throw abortedRepoFailure();
        commit = res.commit;
        skills = await scanSkillsFromDirectory(stageDir, repo.subdirectory, repo.name);
        if (isAborted()) throw abortedRepoFailure();
      } catch (caught) {
        const error = caught as CodedError;
        if (isAborted() || error?.code === "error.repo.aborted") {
          await removeStage();
          throw abortedRepoFailure();
        }
        scanError = { code: error.code || "error.repo.invalid", error: error.message };
      }
      return serialize(async () => {
        const abortIfDisposed = async () => {
          if (!isAborted()) return;
          await removeStage();
          throw abortedRepoFailure();
        };
        const data = await read(), current = repository(data, id);
```

</details>

**依据 6 · 源码核查**：[src/repositories.ts:784-815](https://github.com/MichengAI/dsh-skills-manager/blob/813f5354dbf968ad79f58fab376e82a4f541b9d2/src/repositories.ts#L784-L815)

刷新状态与缓存分别有写入动作及中止检查。

<details>
<summary>查看原文（32行）</summary>

```text
      return serialize(async () => {
        const abortIfDisposed = async () => {
          if (!isAborted()) return;
          await removeStage();
          throw abortedRepoFailure();
        };
        const data = await read(), current = repository(data, id);
        await abortIfDisposed();
        if (refreshVersions.get(id) !== version) {
          await removeStage();
          return current;
        }
        if (["owner", "name", "ref", "subdirectory", "url"].some(key => current[key as keyof Repository] !== repo[key as keyof Repository])) {
          await removeStage();
          throw failure("仓库来源已变化，请重新刷新");
        }
        if (scanError) {
          await removeStage();
          if (isAborted()) throw abortedRepoFailure();
          current.error = scanError;
        } else {
          const hasStage = await fs.stat(stageDir).then(() => true, () => false);
          await abortIfDisposed();
          if (hasStage) {
            const targetDir = join(dir, `${current.id}-${commit}`);
            await fs.rm(targetDir, { recursive: true, force: true }).catch(() => undefined);
            await fs.rename(stageDir, targetDir);
          }
          if (isAborted()) throw abortedRepoFailure();
          Object.assign(current, { skills, commit, refreshedAt: new Date().toISOString(), error: null });
        }
        await write(data);
```

</details>

#### 缺口

- 没有真实 Windows 进程树退出与忙目录 cleanup 结果
  **影响**：不宜将停止信号视为全局事务取消
  **进一步探讨**：在隔离目录向下载任务发停止并核对进程、临时目录和仓库账本

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 单技能更新失败可以回到何种状态？

**研究主题**：工程质量与复用、缺陷与关键质疑、效果与总成本

#### 完整回答

备份更新前先绑定预览签名。若本地已有编辑则要求显式确认，写入临时树后再检查当前内容未变化，再把原路径移到备份、把新文件移到目标并更新来源记录。恢复校验备份内容与旧记录，替换失败会尝试回移；自动恢复失败时异常要求保留备份，不宜重复触发写入。在跨磁盘根或文件锁场景，重命名仍可能失败，代码不降级为覆盖复制。

因此这比手工复制整仓进技能目录多了可审阅差异、上一版与来源记录。维护者仍要确认安装目标和来源生效是同一项，并复查备份、记录及 Agent 可见状态，尤其在跨卷与同名场景。

#### 证据与依据

**依据 1 · 源码核查**：[src/repository-updates.ts:130-146](https://github.com/MichengAI/dsh-skills-manager/blob/813f5354dbf968ad79f58fab376e82a4f541b9d2/src/repository-updates.ts#L130-L146)

回退验证备份签名，更新对照预览内容。

<details>
<summary>查看原文（17行）</summary>

```text
      const backup = record.backup!;
      if (!/^[a-f0-9-]{36}$/.test(backup?.key || "") || backup.record?.name !== record.name || backup.record?.id !== id || backup.record?.path !== path || (backup.record.root || "dsh") !== (record.root || "dsh") || (backup.record.workspace ?? "") !== (record.workspace ?? "") || !/^(?:[a-f0-9]{40}|[a-f0-9]{64})$/.test(backup.record?.commit || "") || !Array.isArray(backup.record?.files)) throw failure("没有有效的上一版备份");
      entries = await readSkillTree(join(managerHomePath(), "repository-backups", backup.key)); next = fileIndex(entries);
      if (signature(next) !== backup.fingerprint) throw failure("备份内容已变化，拒绝回退");
      commit = backup.record.commit;
    } else {
      const repo = repository(data, id), skill = repo.skills.find(s => s.path === path);
      if (repo.error || !skill?.valid || skill.name !== record.name || !skill.files) throw failure("请先成功检查更新；技能改名或已移除时不能直接替换");
      next = skill.files; commit = repo.commit;
      if (includeArchive) {
        const archive = await download(repo, path), prefix = path ? path + "/" : "";
        entries = Object.fromEntries(Object.entries(archive).filter(([p]) => p.startsWith(prefix)).map(([p, bytes]) => [p.slice(prefix.length), bytes]));
        if (signature(fileIndex(entries)) !== signature(next)) throw failure("下载内容与预览版本不同，请重新检查更新");
      }
    }
    const token = hash(JSON.stringify({ id, path, root: record.root || "dsh", workspace: record.workspace ?? null, commit, current, next, rollback: input.rollback === true }));
    return { data, record, target, entries, next, current, token, commit, localModified: signature(current) !== signature(record.files), changes: changesBetween(current, next) };
```

</details>

**依据 2 · 源码核查**：[src/repository-updates.ts:150-183](https://github.com/MichengAI/dsh-skills-manager/blob/813f5354dbf968ad79f58fab376e82a4f541b9d2/src/repository-updates.ts#L150-L183)

导入预览、暂存、旧版备份及失败恢复。

<details>
<summary>查看原文（34行）</summary>

```text
    if (typeof input.token !== "string" || input.token !== plan.token) throw failure("文件或版本已变化，请重新预览");
    if (plan.localModified && input.overwrite !== true) throw failure("存在本地修改，请确认备份后替换", "error.repo.modified");
    const { data, record, target, entries } = plan;
    const backupRoot = join(managerHomePath(), "repository-backups");
    await fs.mkdir(backupRoot, { recursive: true }); await safeDirectory(backupRoot, true);
    const key = randomUUID(), backup = join(backupRoot, key), stage = join(backupRoot, randomUUID());
    await fs.mkdir(stage);
    let moved = false, replaced = false, recoveryFailed = false;
    try {
      for (const [path, bytes] of Object.entries(entries!)) {
        safePath(path); const file = join(stage, ...path.split("/"));
        await fs.mkdir(dirname(file), { recursive: true }); await fs.writeFile(file, bytes, { flag: "wx" });
      }
      // 下载期间仍可能编辑文件，替换前复验，避免覆盖预览之后的修改。
      if (signature(fileIndex(await readSkillTree(target))) !== signature(plan.current)) throw failure("本地文件已变化，请重新预览");
      const previous = { ...record }; delete previous.backup;
      const nextRecord = rollback ? { ...record.backup!.record } : { ...previous, commit: plan.commit, files: plan.next };
      nextRecord.backup = { key, fingerprint: signature(plan.current), record: previous };
      // 跨卷或文件锁导致重命名失败时直接终止，不降级为覆盖复制。
      await renameWithRetry(target, backup); moved = true;
      await renameWithRetry(stage, target); replaced = true;
      data.installs[data.installs.indexOf(record)] = nextRecord;
      await write(data);
    } catch (caught) { const error = caught as CodedError;
      const index = data.installs.findIndex(item => item === record || (item.id === record.id && item.path === record.path && item.name === record.name && item.root === record.root && item.workspace === record.workspace));
      if (index !== -1) data.installs[index] = record;
      if (moved) {
        try {
          if (replaced) await renameWithRetry(target, stage);
          await renameWithRetry(backup, target);
        } catch { recoveryFailed = true; throw failure("自动恢复失败，原文件保留在备份目录，请勿重复操作", "error.repo.state"); }
      }
      throw error;
    } finally { if (!recoveryFailed) await fs.rm(stage, { recursive: true, force: true }); }
```

</details>

#### 缺口

- 跨卷与文件锁下的恢复未运行验证
  **影响**：不能确认所有出错分支只留下可恢复状态
  **进一步探讨**：在隔离数据验证一次失败替换，核对旧文件、备份、来源记录和 Agent 可见性

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 谁适合有限试用，如何衡量回执质量？

**研究主题**：采用判断、新假设与验证

#### 完整回答

已经用 DSH 管理技能且熟悉真实存储卷的维护者，可以在一次性用户预设对一个自有技能做目录预览、已授权替换和恢复。首次核对宿主入口、真实目录与 Git，后续核对版本与备份大小。大量仓库、多个挂载卷或已有多人共享状态增加排查成本。停止条件是回读状态不一致、旧文件无法恢复或 Agent 仍取用错误来源。退出时单独保全已有备份，改用人工 Git 对照和宿主原有入口。

待验证的改进是把预览签名、来源记录、实际 provider 所见和退出状态放入同一份任务回执。用一个有同名技能的合成项目比较现有页面与回执两种方式，分别记录确认生效的时间、错认次数和失败返工。不新增实际权限或业务数据；若快照与真实 provider 不一致或判错增加，回执带来的便利尚不成立。

#### 证据与依据

**依据 1 · 源码核查**：[src/core.ts:4675-4687](https://github.com/MichengAI/dsh-skills-manager/blob/813f5354dbf968ad79f58fab376e82a4f541b9d2/src/core.ts#L4675-L4687)

界定按路径去重与来源优先级。

<details>
<summary>查看原文（13行）</summary>

```text
/** 真实路径去重后按声明名分组；管理页与当前工作区 provider 共用来源优先级。 */
function groupLoadableSkillsByName<T extends SkillItem>(items: T[]): Map<string, T[]> {
  const groups = new Map<string, T[]>();
  // 同分时明确优先项目作用域，再按来源与条目标识决胜，不依赖调用方插入顺序。
  const compareText = (a: string, b: string) => a < b ? -1 : a > b ? 1 : 0;
  for (const item of [...items].sort((a, b) =>
    a.root.rank - b.root.rank ||
    Number(b.root.scope === "project") - Number(a.root.scope === "project") ||
    compareText(a.root.key, b.root.key) ||
    compareText(a.entry.name, b.entry.name),
  )) {
    if (!item.entry.loadable) continue;
    const name = canonicalSkillName(item);
```

</details>

**依据 2 · 源码核查**：[src/repository-updates.ts:164-180](https://github.com/MichengAI/dsh-skills-manager/blob/813f5354dbf968ad79f58fab376e82a4f541b9d2/src/repository-updates.ts#L164-L180)

对照文件交换与账本写入、失败恢复。

<details>
<summary>查看原文（17行）</summary>

```text
      if (signature(fileIndex(await readSkillTree(target))) !== signature(plan.current)) throw failure("本地文件已变化，请重新预览");
      const previous = { ...record }; delete previous.backup;
      const nextRecord = rollback ? { ...record.backup!.record } : { ...previous, commit: plan.commit, files: plan.next };
      nextRecord.backup = { key, fingerprint: signature(plan.current), record: previous };
      // 跨卷或文件锁导致重命名失败时直接终止，不降级为覆盖复制。
      await renameWithRetry(target, backup); moved = true;
      await renameWithRetry(stage, target); replaced = true;
      data.installs[data.installs.indexOf(record)] = nextRecord;
      await write(data);
    } catch (caught) { const error = caught as CodedError;
      const index = data.installs.findIndex(item => item === record || (item.id === record.id && item.path === record.path && item.name === record.name && item.root === record.root && item.workspace === record.workspace));
      if (index !== -1) data.installs[index] = record;
      if (moved) {
        try {
          if (replaced) await renameWithRetry(target, stage);
          await renameWithRetry(backup, target);
        } catch { recoveryFailed = true; throw failure("自动恢复失败，原文件保留在备份目录，请勿重复操作", "error.repo.state"); }
```

</details>

**依据 3 · 源码核查**：[src/repositories.ts:784-815](https://github.com/MichengAI/dsh-skills-manager/blob/813f5354dbf968ad79f58fab376e82a4f541b9d2/src/repositories.ts#L784-L815)

下载停止后账本和缓存仍须独立回读。

<details>
<summary>查看原文（32行）</summary>

```text
      return serialize(async () => {
        const abortIfDisposed = async () => {
          if (!isAborted()) return;
          await removeStage();
          throw abortedRepoFailure();
        };
        const data = await read(), current = repository(data, id);
        await abortIfDisposed();
        if (refreshVersions.get(id) !== version) {
          await removeStage();
          return current;
        }
        if (["owner", "name", "ref", "subdirectory", "url"].some(key => current[key as keyof Repository] !== repo[key as keyof Repository])) {
          await removeStage();
          throw failure("仓库来源已变化，请重新刷新");
        }
        if (scanError) {
          await removeStage();
          if (isAborted()) throw abortedRepoFailure();
          current.error = scanError;
        } else {
          const hasStage = await fs.stat(stageDir).then(() => true, () => false);
          await abortIfDisposed();
          if (hasStage) {
            const targetDir = join(dir, `${current.id}-${commit}`);
            await fs.rm(targetDir, { recursive: true, force: true }).catch(() => undefined);
            await fs.rename(stageDir, targetDir);
          }
          if (isAborted()) throw abortedRepoFailure();
          Object.assign(current, { skills, commit, refreshedAt: new Date().toISOString(), error: null });
        }
        await write(data);
```

</details>

#### 缺口

- 没有时间、失败频率与真实采用数据
  **影响**：不能确认新回执或现有面板的投入回报
  **进一步探讨**：用同一个技能和同一初始 Profile 记录合格更新的人工、失败及资源情况

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
