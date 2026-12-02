# DSH 插件市场

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[f468f76](https://github.com/YELEBAI/dsh-plugin-marketplace/tree/f468f76689fcae7e384a67f6c4116413c7212316)

<!-- BEGIN META -->
[![GitHub ★ 22](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=22&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/YELEBAI/dsh-plugin-marketplace) [![npm 30d 7,993](https://img.shields.io/static/v1?label=npm+30d&message=7%2C993&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-marketplace) [![最新发布 2026-11-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-marketplace)
<!-- END META -->

> **功能**：在 DSH Web 浏览候选和跟踪固定版本的安装任务。

> **亮点**：在 DSH Web 浏览候选和跟踪固定版本的安装任务。 [Q01](#research-q01)

> **主要限制**：可信元数据仍需核源。[Q02](#research-q02)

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
  - [Q01 · 插件市场给用户的候选和任务状态是什么？](#detail-section-11)
  - [Q02 · 自动安装对来源与目标做哪些检查？](#detail-section-12)
  - [Q03 · 如何确认完成和保留退路？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：希望审核并集中安装可信 DSH 组件的维护者

逐项读取仓库与公开安装说明。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 插件市场 | 查 Registry 与管理 Profile | 来源和管理授权需核 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 可信 Registry、DSH Web 与可撤试用 Profile | 必需 | 加载固定接线 | 回原工作流 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 隔离输入与宿主配置 | 对照目标与结果 |
| 退出 | 撤试用配置 | 核回原流程 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 可信 Registry、DSH Web 与可撤试用 Profile | 宿主、操作及恢复复核 | 未实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 增量 | 在 DSH Web 浏览候选和跟踪固定版本的安装任务。 | 实际收益未测 |

> **思考**：可信元数据仍需核源。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：在 DSH Web 浏览候选和跟踪固定版本的安装任务。 [Q01](#research-q01)

安装工作先核实际包名和 Patch 是否与 Registry 标识一致，按允许的安装模式与 Profile 进入串行写入段。自动模式严格比对已验证的 Git 提交或 npm 版本，未知来源不执行。版本钉住不代表依赖安全或有足够权限。

<a id="detail-section-5"></a>

### 1.4 主要限制

可信元数据仍需核源。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

审核可信 DSH 组件的维护者可先从离线候选样本观察。相比逐个读说明书，市场能保存已验证的固定来源和安装任务身份。若来源、重启结果或回滚不符，就暂停自动安装并回人工核配置。 [Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定版本源码核查。现场运行、耗时、服务和成本未验证。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、src/host/index.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅研究固定组件与已引证的直接依赖。
- 下一步：仅在独立试用 Profile 比对安装前后的任务记录、主清单、实际可用插件及重启要求。回滚也可能失败，遇到工作目录变化时先暂停，回人工核配置和依赖。

**分析版本**

- **仓库**：[YELEBAI/dsh-plugin-marketplace](https://github.com/YELEBAI/dsh-plugin-marketplace)
- **版本号**：0.9.5（[固定提交 f468f76](https://github.com/YELEBAI/dsh-plugin-marketplace/tree/f468f76689fcae7e384a67f6c4116413c7212316)）
- **版本日期**：2026-11-13（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

分别复查任务回执、重启与恢复前后的状态。[Q03](#research-q03)

仅在独立试用 Profile 比对安装前后的任务记录、主清单、实际可用插件及重启要求。回滚也可能失败，遇到工作目录变化时先暂停，回人工核配置和依赖。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 8 | 1848 | — | — | 22950 |
| .js | source | 5 | 54488 | 53408 | 1443 | — |
| .ts | source | 44 | 7744 | 6760 | 479 | — |
| .mjs | source | 26 | 4869 | 4445 | 153 | — |
| .tsx | source | 3 | 1948 | 1839 | 38 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/YELEBAI/dsh-plugin-marketplace/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/YELEBAI/dsh-plugin-marketplace/issues?q=is%3Aissue+created%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/YELEBAI/dsh-plugin-marketplace/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在 DSH Web 浏览候选和跟踪固定版本的安装任务。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 插件市场给用户的候选和任务状态是什么？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

维护者可从 DSH Web 设置查看候选，发起安装或更新后收到 jobId。任务开始了也要等最终宿主回执，来源、身份和兼容独立验证。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:1-8](https://github.com/YELEBAI/dsh-plugin-marketplace/blob/f468f76689fcae7e384a67f6c4116413c7212316/cordis.patch.yml#L1-L8)

远端服务与设置页挂在同一包。

```text
# dsh-plugin-marketplace bundle patch: one dual-face row.
# The host half (package main export) provides the 'marketplace' Remote
# service (GitHub search, pnpm-backed install jobs, profile reconciliation);
# the client half (the ./client export, discovered via the dsh.client
# manifest) registers the 'Plugin marketplace' tab in Web Settings.
- insert:
    - id: plugin-marketplace
      name: dsh-plugin-marketplace
```

**依据 2 · 源码核查**：[src/host/index.ts:752-757](https://github.com/YELEBAI/dsh-plugin-marketplace/blob/f468f76689fcae7e384a67f6c4116413c7212316/src/host/index.ts#L752-L757)

只返回安装任务身份。

```text
      return ok({ jobId: job.jobId })
    } catch (error) {
      return toFailure(error)
    } finally {
      this.pendingInstallResolution -= 1
    }
```

#### 缺口

- 目录真实覆盖和被安装包未运行
  **影响**：登记项不代表可用
  **进一步探讨**：选择已知可信候选，以离线 Registry 样本对照

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 自动安装对来源与目标做哪些检查？

**研究主题**：功能与机制、依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

安装工作先核实际包名和 Patch 是否与 Registry 标识一致，按允许的安装模式与 Profile 进入串行写入段。自动模式严格比对已验证的 Git 提交或 npm 版本，未知来源不执行。版本钉住不代表依赖安全或有足够权限。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/index.ts:760-776](https://github.com/YELEBAI/dsh-plugin-marketplace/blob/f468f76689fcae7e384a67f6c4116413c7212316/src/host/index.ts#L760-L776)

核对身份、可安装模式和锁。

<details>
<summary>查看原文（17行）</summary>

```text
  private async runInstallJob(job: JobRecord, kind: 'install' | 'update', source: InstallSource): Promise<void> {
    const { registered, details } = source
    const manifest = details.manifest
    if (manifest === null || manifest.bundlePatch === null || details.patch === null) {
      throw new Error(details.repo + ' no longer provides the Registry-verified DSH bundle files.')
    }
    if (manifest.name !== registered.packageName || manifest.bundlePatch !== registered.bundlePatch) {
      throw new Error(details.repo + ' no longer matches its verified Registry identity.')
    }
    const packageName = manifest.name
    const profile = installLocation(this.ctx, this.config)
    ensureProfile(profile.dir, profile.name)
    await this.withMutationLock(profile.dir, async () => {
      if (registered.install.mode !== 'automatic'
        || !registered.install.profiles.includes(profile.name)
        || registered.install.spec === '') {
        throw new Error("This plugin needs its author's guided installation steps.")
```

</details>

**依据 2 · 源码核查**：[src/host/index.ts:1103-1122](https://github.com/YELEBAI/dsh-plugin-marketplace/blob/f468f76689fcae7e384a67f6c4116413c7212316/src/host/index.ts#L1103-L1122)

固定来源约束。

<details>
<summary>查看原文（20行）</summary>

```text
function executableSpec(plugin: MarketplaceRegistryPlugin | SelfUpdateTarget): string {
  if (plugin.install.source === 'github') {
    const expected = 'github:' + plugin.fullName + '#' + plugin.verifiedCommit
    if (plugin.install.spec.toLocaleLowerCase() !== expected.toLocaleLowerCase()) {
      throw new RegistryError('Registry GitHub install spec does not match the verified repository commit.', {
        repository: plugin.fullName,
      })
    }
    return githubArchiveSpec(plugin.fullName, plugin.verifiedCommit)
  }
  if (plugin.install.source === 'npm') {
    const expected = plugin.packageName + '@' + plugin.version
    if (plugin.install.spec !== expected) {
      throw new RegistryError('Registry npm install spec does not match the verified package version.', {
        repository: plugin.fullName,
      })
    }
    return expected
  }
  throw new RegistryError('Only Registry entries pinned to an exact GitHub commit or verified npm release can be installed automatically.')
```

</details>

#### 缺口

- Registry 主体、发布依赖和宿主认证未验证
  **影响**：可信元数据仍需核源
  **进一步探讨**：用模拟目录测提交不符、配置变更和独立任务失败

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 如何确认完成和保留退路？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

仅在独立试用 Profile 比对安装前后的任务记录、主清单、实际可用插件及重启要求。回滚也可能失败，遇到工作目录变化时先暂停，回人工核配置和依赖。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/index.ts:1098-1100](https://github.com/YELEBAI/dsh-plugin-marketplace/blob/f468f76689fcae7e384a67f6c4116413c7212316/src/host/index.ts#L1098-L1100)

自动回滚失败会记警告。

```text
    const rollbackCode = await runProfilePnpmJob(job, args, profile.dir, this.jobs, profile.storeDir)
    if (rollbackCode !== 0) this.jobs.append(job, 'Warning: automatic Profile rollback did not complete.\n')
  }
```

**依据 2 · 源码核查**：[src/host/index.ts:760-776](https://github.com/YELEBAI/dsh-plugin-marketplace/blob/f468f76689fcae7e384a67f6c4116413c7212316/src/host/index.ts#L760-L776)

任务绑定独立 Profile。

<details>
<summary>查看原文（17行）</summary>

```text
  private async runInstallJob(job: JobRecord, kind: 'install' | 'update', source: InstallSource): Promise<void> {
    const { registered, details } = source
    const manifest = details.manifest
    if (manifest === null || manifest.bundlePatch === null || details.patch === null) {
      throw new Error(details.repo + ' no longer provides the Registry-verified DSH bundle files.')
    }
    if (manifest.name !== registered.packageName || manifest.bundlePatch !== registered.bundlePatch) {
      throw new Error(details.repo + ' no longer matches its verified Registry identity.')
    }
    const packageName = manifest.name
    const profile = installLocation(this.ctx, this.config)
    ensureProfile(profile.dir, profile.name)
    await this.withMutationLock(profile.dir, async () => {
      if (registered.install.mode !== 'automatic'
        || !registered.install.profiles.includes(profile.name)
        || registered.install.spec === '') {
        throw new Error("This plugin needs its author's guided installation steps.")
```

</details>

#### 缺口

- 实际回滚与重启未执行
  **影响**：清单、依赖和宿主活动版本可能不同
  **进一步探讨**：分别复查任务回执、重启与恢复前后的状态

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
