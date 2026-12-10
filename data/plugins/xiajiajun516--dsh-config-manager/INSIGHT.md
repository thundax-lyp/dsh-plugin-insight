# DSH Config Manager

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[9079017](https://github.com/xiajiajun516/dsh-config-manager/tree/90790172cb4f5dec215679b18c4cff4a6173709c)

<!-- BEGIN META -->
[![GitHub ★ 433](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=433&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/xiajiajun516/dsh-config-manager) [![npm 30d 23,003](https://img.shields.io/static/v1?label=npm+30d&message=23%2C003&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-config-manager) [![最新发布 2026-11-30](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-30&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-config-manager)
<!-- END META -->

> **功能**：审查 DSH 配置和插件数据范围，导出、恢复或同步，并查看凭据与未落地分区的提示。

> **亮点**：[Q01](#research-q01) 与 [Q03](#research-q03) 支持的增量是从扫描、声明归属和独立选区到受守卫的恢复与同步，把原先分散的对账判断留在可追溯工具中。

> **主要限制**：[Q01](#research-q01) 表明声明认可和外部路径实际可达有分别，[Q02](#research-q02) 的扫描范围须人工抽查，[Q03](#research-q03) 的不可读保护不覆盖所有索引及强制场景。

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
  - [Q01 · 换机前能用什么核对哪些数据会进入备份，目标又会怎样限制恢复？](#detail-section-11)
  - [Q02 · 旧助手历史与大备份会留下哪些临时落地，在失败时如何判断？](#detail-section-12)
  - [Q03 · 部分落地、远端阻塞和附件条件会如何影响同步结果？](#detail-section-13)
  - [Q04 · 什么验收顺序适合换机，哪些回执值得进一步改进？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：换机或合并另一设备配置时，需要先核对会话、插件数据和普通配置，再保留可复核副本。

手工逐项对比并复制 DSH 配置、会话及插件数据，另做离线备份与回读。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

#### 可用能力

| 能力 | 用途 | 边界 |
| --- | --- | --- |
| 扫描和比较 | 核对两端覆盖与差异 | 无摘要同大小仍有未知 |
| 备份与恢复 | 保留配置和适配器数据 | 检查实际目录能力及回读 |
| 同步 | 可复用远端分区或拒绝 | 正常、强制与实验模式分别验收 |

**流程与依赖**

#### 启动与依赖

| 条件 | 作用 | 缺失时 |
| --- | --- | --- |
| DSH 与主目录能力 | 扫描、写入和快照 | 对应区域报告跳过 |
| 可写磁盘及空间 | 文件流、暂存和回退 | 大包故障或不能完成 |
| 远端读写及可用明文 | 替换或保留分区 | 保护分支可能按条件拒绝 |
| 凭据与加密密码 | 选择包含秘密的加密包 | 无法使用相应能力 |

#### 启动步骤

| 步骤 | 动作 | 验收 |
| --- | --- | --- |
| 离线对账 | 在隔离环境查两端文件清单 | 区分已摘要比对和未知 |
| 导出与恢复 | 查包内容、区域与计划再恢复 | 回读目标文件和附件 |
| 远端校验 | 给受控副本准备成功及故障样本 | 分别确认上传、拒绝或扣下 |

**效果与成本**

#### 成本

| 阶段 | 资源 | 人工与未知 |
| --- | --- | --- |
| 首次 | 本地临时目录与备份存储 | 核对定义、命名和目标路径 |
| 持续 | 备份磁盘、网络、复核与重试 | 检查敏感字段和远端分区 |
| 退出 | 保留原备份和安装清单 | 恢复后验盘或人工逐项迁移 |

#### 效果

| 结果 | 证据 | 未知 |
| --- | --- | --- |
| 范围可追溯 | 区域身份及声明报告 | 所选宿主实际门面 |
| 离线保护 | 脱敏、验证与回读路径 | 内容探测覆盖和实际恢复 |
| 同步守卫 | 可复用明文或显式拒绝 | 远端索引失败等异常 |

> **思考**：[Q01](#research-q01) 表明声明认可和外部路径实际可达有分别，[Q02](#research-q02) 的扫描范围须人工抽查，[Q03](#research-q03) 的不可读保护不覆盖所有索引及强制场景。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 与 [Q03](#research-q03) 支持的增量是从扫描、声明归属和独立选区到受守卫的恢复与同步，把原先分散的对账判断留在可追溯工具中。

[Q01](#research-q01) 的区域身份跟宿主文件能力不同层，[Q02](#research-q02) 与 [Q03](#research-q03) 的导出、快照、同步回执与显式条件可分别验证。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q01](#research-q01) 表明声明认可和外部路径实际可达有分别，[Q02](#research-q02) 的扫描范围须人工抽查，[Q03](#research-q03) 的不可读保护不覆盖所有索引及强制场景。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 仍建议只在隔离环境先试合成离线包。确认每分区、敏感字段、附件和实际盘面后，再考虑受控的远端同步。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

对照 0.14.0 所在固定头与上次评审，复核稳定 ID、文件内容过滤、同步拒绝和快照准入。部分能力为默认关或实验。未实测宿主、恢复、跨平台和远端。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、src/index.ts、package.json、src/cli/index.ts、src/cli/audit-compare.ts、src/adapters/plugin-data.ts、CHANGELOG.md、src/foreign/trae-sqlcipher.ts、src/core/analyzer-integrity.ts、src/core/exporter.ts、src/sync/v2/contracts.ts、src/sync/v2/security/sealed-blob.ts、src/sync/sync-engine.ts、src/sync/push-precheck.ts、src/core/restore.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定提交源码与基线 cf199c1cab729e6df6f05e88e499804a3eda2370 对照。未执行目标代码、导入、恢复、数据解密、远端同步或敏感文件处理。非全面安全审计。
- 下一步：对固定非敏感样本验收普通和加密包、已知分区不可读、快照旧格式与身份冲突，保留独立原始副本并对照目标结果。

**分析版本**

- **仓库**：[xiajiajun516/dsh-config-manager](https://github.com/xiajiajun516/dsh-config-manager)
- **版本号**：0.14.0（[固定提交 9079017](https://github.com/xiajiajun516/dsh-config-manager/tree/90790172cb4f5dec215679b18c4cff4a6173709c)）
- **版本日期**：2026-12-10（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 提议把每分区的覆盖、内容未知、盘面回读和远端继承关联到同一回执，以固定样本测试是否减少错迁。

对固定非敏感样本验收普通和加密包、已知分区不可读、快照旧格式与身份冲突，保留独立原始副本并对照目标结果。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .cjs | source | 1 | 112 | 90 | 22 | — |
| .md | source | 218 | 39681 | — | — | 932039 |
| .mjs | source | 43 | 3862 | 3051 | 585 | — |
| .js | source | 2 | 16 | 16 | 0 | — |
| .mjs | test | 5 | 455 | 400 | 13 | — |
| .ts | test | 721 | 196617 | 159152 | 20823 | — |
| .ts | source | 641 | 205137 | 135795 | 57248 | — |
| .tsx | source | 94 | 27948 | 20984 | 6517 | — |
| .md | example | 26 | 181 | — | — | 2065 |
| .md | test | 1 | 380 | — | — | 6253 |

</details>

**活跃度**

[![Issue 未关闭 9](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=9&color=737b86&logo=github)](https://github.com/xiajiajun516/dsh-config-manager/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 33](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=33&color=737b86&logo=github)](https://github.com/xiajiajun516/dsh-config-manager/issues?q=is%3Aissue+created%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z) [![近30天关闭 27](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=27&color=737b86&logo=github)](https://github.com/xiajiajun516/dsh-config-manager/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：换机或合并两套 DSH 环境时，怎样确定备份和恢复范围并管住部分落地、敏感数据及未知远端？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 换机前能用什么核对哪些数据会进入备份，目标又会怎样限制恢复？

**研究主题**：场景与需求、贡献与相对优势、工程质量与复用

#### 完整回答

需要迁移 DSH 配置、插件数据和会话的人，可以先在两端收集报告再决定选取范围。CLI 把 audit 调用导向审查命令，compare 读之前的两份文件，把路径加入、撤出、分区及分类变化分列，在两侧都有摘要时比内容。若文件仅证实同尺寸，代码会加上 no-hash 未知标记；外层 reasons 为空仍可进入 unchanged，所以必须结合 unknowns 解释，不能将 unchanged 计数当作逐项字节一致。相比手工看目录树，这让同一批文件的覆盖和来源问题可以复盘，仍要检查每端扫描条件。

插件数据适配器在固定声明存在稳定 areaId 时，用它做导出选项身份，否则退回实际根和相对路径。导入分析及目标写入都重新判断挂载目录、排除项、包含前缀、缓存洞、内部保留路径与敏感路径或文件名；没有系统 home 能力会有具体错误。相对逐文件复制，插件可集中呈现范围，并阻止部分明显不应写的东西。过滤规则不是内容脱敏，普通配置中的值仍需要在本地查看归档。

0.14.0 把共享 pluginData 分区的旧稳定 ID 进一步按包名限定，避免两个插件声明同一 ID 时共用勾选。独立的 stableIdentity 默认关，开启后才使用声明锚点的 DataIdentity。版本说明增加包含来源与改址的区域清单、结构化诊断及所有权收敛；物理目录去重、勾选身份、实际可读写范围是独立条件。尤其外置绝对路径即使声明获准，当前宿主适配器没有任意绝对根的文件门面，明确跳过。旧稿的审计未知标记与两端过滤仍适用于采用。

#### 证据与依据

**依据 1 · 源码核查**：[src/cli/index.ts:979-986](https://github.com/xiajiajun516/dsh-config-manager/blob/90790172cb4f5dec215679b18c4cff4a6173709c/src/cli/index.ts#L979-L986)

命令实际路由。

```text
  // verify / backup 全程只读或只写导出目录：不碰 $DSH_HOME 配置、不需要环境锁
  if (options.command === 'verify') {
    return runVerify(options, io, env);
  }
  // audit / doctor：只读体检，不需要环境锁 —— 与 verify 一样在锁之前分派
  if (options.command === 'audit') return runAuditCommand(options, io, env);
  if (options.command === 'doctor') return runDoctorCommand(options, io, env);
  if (options.command === 'backup') {
```

**依据 2 · 源码核查**：[src/cli/audit-compare.ts:130-169](https://github.com/xiajiajun516/dsh-config-manager/blob/90790172cb4f5dec215679b18c4cff4a6173709c/src/cli/audit-compare.ts#L130-L169)

分区与内容对账、摘要缺失与结构未变同时出现。

<details>
<summary>查看原文（40行）</summary>

```text
    const leftHash = hashOf(leftHashes, relPath);
    const rightHash = hashOf(rightHashes, relPath);
    const leftRow = rowOf(leftEntry, leftHash !== undefined);
    const rightRow = rowOf(rightEntry, rightHash !== undefined);

    const reasons = new Set<CompareChangeReason>();
    if (leftEntry.bucket !== rightEntry.bucket) reasons.add('bucket');
    if (leftEntry.sectionId !== rightEntry.sectionId) reasons.add('section');
    if (leftEntry.skipCode !== rightEntry.skipCode) reasons.add('skip');
    if (leftEntry.coverage !== rightEntry.coverage) reasons.add('coverage');

    // 内容档：只在「这一行是文件」时才有意义（目录 / 结构行 / 跳过行没有尺寸可比）。
    // 判据是「有尺寸或有摘要」而不是 bucket —— 未归属分区的真实文件同样要能判内容。
    const leftSize = leftEntry.sizeBytes;
    const rightSize = rightEntry.sizeBytes;
    const isFile = leftSize !== undefined || rightSize !== undefined || leftHash !== undefined || rightHash !== undefined;
    if (leftHash !== undefined && rightHash !== undefined) {
      if (leftHash !== rightHash) reasons.add('content');
    } else if (isFile) {
      if (leftSize !== undefined && rightSize !== undefined) {
        // 尺寸不同 = 字节不同（可证）；尺寸相同又没有摘要 = 判不了，进「未知」而不是冒充 changed。
        if (leftSize !== rightSize) reasons.add('size');
        else {
          unknowns.push({
            relPath,
            code: 'no-hash',
            note: '同尺寸但两侧都没有内容摘要（--deep 未开启或未导出侧车），无法判内容',
          });
        }
      } else if (leftSize !== undefined || rightSize !== undefined) {
        unknowns.push({ relPath, code: 'no-size', note: '至少一侧缺尺寸（结构行或读不出），无法比内容' });
      }
    }

    if (reasons.size === 0) {
      unchanged.push(relPath);
      continue;
    }
    const ordered = REASON_ORDER.filter((reason) => reasons.has(reason));
    changed.push({ relPath, reasons: ordered, left: leftRow, right: rightRow });
```

</details>

**依据 3 · 源码核查**：[src/adapters/plugin-data.ts:1257-1278](https://github.com/xiajiajun516/dsh-config-manager/blob/90790172cb4f5dec215679b18c4cff4a6173709c/src/adapters/plugin-data.ts#L1257-L1278)

声明稳定 ID 映射到选择单元。

<details>
<summary>查看原文（22行）</summary>

```text
  protected override unitIdOf(relativePath: string): string {
    const entries = this.scope.getStore()?.entries
      ?? areasForSection(this.builtin, this.id, { parentDeduction: this.ownerDeduction });
    const decoded = splitRootRef(relativePath);
    if (decoded === null) return normalizePath(relativePath);
    const hit = areaOfPath(entries, decoded.root, decoded.rel);
    if (hit === null) return relativePath;
    // `stableIdentity` 开：身份走 `DataIdentity`（锚在声明路径上，`resolve` 搬家不换身份）。
    // 关（缺省）：保持旧形态，一字不改 —— 旧 unitIdOf 并行留一版，迁移期不许有静默行为变化。
    if (this.stableIdentity) {
      const record = this.identityRecordFor(entries, hit.area);
      if (record !== null) return record.identity.key;
    }
    // 声明方给了稳定 id 就用它（目录改名不换单元身份）；否则回退到根 + 相对路径。
    // 自述来源的 id 必须带包名：section 是共享的，两个插件同写 `id: "runtime"` 时只写 areaId
    // 会算出同一个单元 id（A 的勾选管到 B 的数据）—— 与 selection-model 的树侧同一条规则
    const pkg = declaredPackageOf(hit.source);
    const id = hit.area.areaId !== undefined
      ? 'id:' + (pkg !== null ? pkg + '/' : '') + hit.area.areaId
      : areaKey(hit.area.root, hit.area.relPath);
    return id === null ? relativePath : id;
  }
```

</details>

**依据 4 · 源码核查**：[src/adapters/plugin-data.ts:1502-1525](https://github.com/xiajiajun516/dsh-config-manager/blob/90790172cb4f5dec215679b18c4cff4a6173709c/src/adapters/plugin-data.ts#L1502-L1525)

分析重查路径、权限与实际收录范围。

<details>
<summary>查看原文（24行）</summary>

```text
        const decoded = splitRootRef(ref);
        if (decoded === null) {
          out.push(fail(engineMsg('adapter.pluginDataPathNotAllowed', { path: ref })));
          continue;
        }
        const facade = this.facadeOf(target, decoded.root);
        // 旧宿主没有系统 home 门面：osHome 目标一律拒绝并说明（dshHome 走 ctx.fs，不受影响）
        if (facade === undefined) {
          out.push(fail(decoded.root === 'absolute'
            ? engineMsg('adapter.pluginDataAbsoluteUnsupported', { path: decoded.rel })
            : engineMsg('adapter.pluginDataNoOsHome')));
          continue;
        }
        const area = areaOfPath(entries, decoded.root, decoded.rel);
        if (
          area === null
          || isExcludedRel(area.area, decoded.rel)
          || !this.includeAllows(area.area, decoded.rel)
          || isUnderCacheHole(decoded.root, decoded.rel, holes)
          || this.isSensitiveRef(decoded.rel)
          || (decoded.root === 'dshHome' && isReservedInternalRel(normalizePath(decoded.rel)))
        ) {
          out.push(fail(engineMsg('adapter.pluginDataPathNotAllowed', { path: ref })));
          continue;
```

</details>

**依据 5 · 源码核查**：[src/adapters/plugin-data.ts:1622-1636](https://github.com/xiajiajun516/dsh-config-manager/blob/90790172cb4f5dec215679b18c4cff4a6173709c/src/adapters/plugin-data.ts#L1622-L1636)

实际写入重新按分区和敏感条件检查。

<details>
<summary>查看原文（15行）</summary>

```text
    const entries = await this.allowedEntries(ctx.target);
    const sources = await this.allSources(ctx.target);
    const area = areaOfPath(entries, decoded.root, decoded.rel);
    if (
      area === null
      || isExcludedRel(area.area, decoded.rel)
      || !this.includeAllows(area.area, decoded.rel)
      || isUnderCacheHole(decoded.root, decoded.rel, cacheHolesOf(sources))
      // AU-8：与 analyzeImport 同口径的纵深防御 —— dshHome 根的保留内部路径（sessions/ 等）
      // 由 DSH 自己维护，即便有人手工构造 plan 也不许经本分区写回。
      || (decoded.root === 'dshHome' && isReservedInternalRel(normalizePath(decoded.rel)))
      || this.isSensitiveRef(decoded.rel)
    ) {
      return { ok: false, message: engineMsg('adapter.pluginDataPathNotAllowed', { path: ref }) };
    }
```

</details>

**依据 6 · 源码核查**：[src/adapters/plugin-data.ts:1257-1277](https://github.com/xiajiajun516/dsh-config-manager/blob/90790172cb4f5dec215679b18c4cff4a6173709c/src/adapters/plugin-data.ts#L1257-L1277)

旧路径选择和打开新身份的分支。

<details>
<summary>查看原文（21行）</summary>

```text
  protected override unitIdOf(relativePath: string): string {
    const entries = this.scope.getStore()?.entries
      ?? areasForSection(this.builtin, this.id, { parentDeduction: this.ownerDeduction });
    const decoded = splitRootRef(relativePath);
    if (decoded === null) return normalizePath(relativePath);
    const hit = areaOfPath(entries, decoded.root, decoded.rel);
    if (hit === null) return relativePath;
    // `stableIdentity` 开：身份走 `DataIdentity`（锚在声明路径上，`resolve` 搬家不换身份）。
    // 关（缺省）：保持旧形态，一字不改 —— 旧 unitIdOf 并行留一版，迁移期不许有静默行为变化。
    if (this.stableIdentity) {
      const record = this.identityRecordFor(entries, hit.area);
      if (record !== null) return record.identity.key;
    }
    // 声明方给了稳定 id 就用它（目录改名不换单元身份）；否则回退到根 + 相对路径。
    // 自述来源的 id 必须带包名：section 是共享的，两个插件同写 `id: "runtime"` 时只写 areaId
    // 会算出同一个单元 id（A 的勾选管到 B 的数据）—— 与 selection-model 的树侧同一条规则
    const pkg = declaredPackageOf(hit.source);
    const id = hit.area.areaId !== undefined
      ? 'id:' + (pkg !== null ? pkg + '/' : '') + hit.area.areaId
      : areaKey(hit.area.root, hit.area.relPath);
    return id === null ? relativePath : id;
```

</details>

**依据 7 · 源码核查**：[src/adapters/plugin-data.ts:408-418](https://github.com/xiajiajun516/dsh-config-manager/blob/90790172cb4f5dec215679b18c4cff4a6173709c/src/adapters/plugin-data.ts#L408-L418)

绝对路径没有宿主读写门面。

<details>
<summary>查看原文（11行）</summary>

```text
   * 区域对应的门面：osHome = 系统主目录门面；dshHome = 宿主 $DSH_HOME 门面（恒存在）。
   *
   * absolute（`allowOutsideHome` 解析到主目录外）暂时返回 undefined：现有宿主只提供「$DSH_HOME」
   * 与「主目录」两个门面，没有「按任意绝对目录构造、栅栏收敛在该目录内」的工厂。调用方一律走
   * 「门面缺失 ⇒ 明确报码并跳过」，绝不退回 homeFs —— 那会把 `D:/x` 读成 `<主目录>/D:/x`，
   * 读错目录比读不到更糟。
   */
  private facadeOf(ctx: HostContext, root: PluginDataRoot): FileSystemFacade | undefined {
    if (root === 'absolute') return undefined;
    return root === 'dshHome' ? ctx.fs : ctx.homeFs;
  }
```

</details>

**依据 8 · 作者声明**：[CHANGELOG.md:41-52](https://github.com/xiajiajun516/dsh-config-manager/blob/90790172cb4f5dec215679b18c4cff4a6173709c/CHANGELOG.md#L41-L52)

作者声明的清单、诊断和默认设置。

<details>
<summary>查看原文（12行）</summary>

```text
- 数据目录现在支持按「身份」而非目录路径记忆备份勾选，打开该能力后目录改名或搬家不再丢失勾选，勾选界面也会先预览「有多少旧勾选跟着走、有多少无法映射」再决定是否导出（本版默认关闭，勾选标识与行为与上一版一致；开启后旧的路径勾选会自动映射到新身份）。
  Data directories can now retain backup selections by stable identity rather than folder path: once enabled, renaming or moving a directory no longer drops your selection and the export view previews how many saved selections move with the data or cannot be mapped before you run (off by default in this release, keeping existing selection keys and behavior unchanged; enabling it migrates saved path-based selections to the new identities).
- 备份包现在会附带插件数据区域的归属清单，导入前会自动核对本机是否装有对应插件、以及声明位置是否已经改变，并逐条提示未匹配项；没有这份清单的旧备份包照常兼容导入。
  Backup bundles now record the declared plugin-data areas they carry: before importing, the tool checks whether each plugin is installed locally and whether its declared path has changed, surfacing any mismatches clearly while still importing older bundles without that inventory as before.
- 恢复快照时现在会同步写出一份不含任何文件内容明文的恢复回退计划，误恢复后可一键还原回恢复前的状态；同时恢复还会一并保存并还原文件权限位与修改时间，旧快照继续正常通过完整性校验。
  Restoring a snapshot now also writes a machine-readable revert plan with no file contents in plaintext so a mistaken restore can be rolled back in one step, and snapshots now preserve and restore file permissions and modification times while keeping older snapshots passing integrity verification.
- 导出预览现在会在界面上直接列出三类「数据没进备份」的可动作提示：哪条规则写错了、哪个位置被环境变量改写、以及哪个主目录外位置还没授权，并点明怎么改配置即可生效。
  The export view now shows actionable hints whenever plugin data is left out of a backup — highlighting invalid declaration rules, locations overridden by environment variables, and unauthorized paths outside your home directory with the exact fix to make them take effect.
- 新增 `dcm doctor` 命令行体检与离线声明规范校验：插件作者发布前即可离线检查数据目录声明，逐条给出第几条、出错字段、稳定原因码与修改建议；同时对单包超过 100 条或跨包超过 500 条的超大规模区域声明增加截断保护与明确提示，避免超大规模声明拖慢界面。
  Added the `dcm doctor` CLI command and offline declaration validation: plugin authors can inspect data-directory declarations before release and get the entry index, offending field, reason code, and suggested fix for every issue; oversized declarations exceeding per-package (100) or total (500) scale caps are also truncated with an explicit warning so massive manifests cannot stall the UI.
- 导出报告现附带可按原因码检索的结构化诊断列表；导出期间遇到内存紧张会提前在读取单个分区的过程中中止而不等整块读完，目录扫描、导出与恢复链路也支持可选超时、取消及扫描续跑控制。
  Export reports now include structured machine-readable diagnostic codes alongside prose warnings; memory-budget checks now trigger mid-section during file reads rather than after buffering an entire section, and directory scanning, export, and restore support optional timeouts, cancellation, and resumable cursor scans.
```

</details>

#### 缺口

- 缺通过不同设备的实际覆盖对照
  **影响**：无法确认声明范围完整或可迁移
  **进一步探讨**：选带稳定 ID、路径变化和普通文件内模拟凭据的示例，核双端报告与归档原件
- 未运行固定新版、恢复或同步
  **影响**：新版边界已定位，但实际跨主机行为与成本未知
  **进一步探讨**：用合成非敏感样本及受控远端对照盘面、归属和回执

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 旧助手历史与大备份会留下哪些临时落地，在失败时如何判断？

**研究主题**：依赖、兼容与流程、功能与机制、效果与总成本

#### 完整回答

旧稿的 Trae 读库风险仍适用。源码先区分明文与需转换的库，只为后者创建临时目录和明文副本，交 SQLite 只读解析，错误返回诊断并关闭 DB，最终删除临时目录但吞掉删除失败。由此可以支持导入端存在尝试清理的路径，不支持“从不留下”或跨版本任意源格式可读。只在隔离本地环境用有权读取的非敏感样本对照来源和导入结果。

面向大配置包，新分析器对划到外置存储的条目按流写临时文件，并记录实际字节数和 SHA-256，内存对象用空 data 和索引代替正文。其他必须驻留的条目仍原地或收集为 Buffer，且不是所有 ZIP 后端都能提供相同的文件落地路径。开销由内存部分转到磁盘，空间不足和本地权限会影响运行；项目发布说明的性能数字属于作者材料，源码不能独立支持峰值和实际清理成功率。保留源备份、解包核摘要、回读真实目标，是替代直接信赖导入成功提示的方法。

旧稿的临时明文副本清理以及大包外置条目的磁盘代价未被一般性消除。新增文件分区导出时的内容处理，普通包使用脱敏结果和按路径警告，显式包含凭据的加密包保留文件字节，只用扫描结果报告。它覆盖已识别内容，仍需本地检查未识别和超预算条目，不能用文件过滤推断全包安全。实验 Sync 2.0 在加密前检查单对象 64 MiB，这是同步对象限额，别与旧压缩包总大小或外置文件阈值混为一谈。

#### 证据与依据

**依据 1 · 源码核查**：[src/foreign/trae-sqlcipher.ts:525-552](https://github.com/xiajiajun516/dsh-config-manager/blob/90790172cb4f5dec215679b18c4cff4a6173709c/src/foreign/trae-sqlcipher.ts#L525-L552)

必要时建立明文副本，只读打开，关闭并尽力清除。

<details>
<summary>查看原文（28行）</summary>

```text
  const plaintextSource = await isPlaintextSqlite(sourcePath);
  const dir = plaintextSource ? null : await fs.mkdtemp(path.join(os.tmpdir(), 'dcm-trae-db-'));
  try {
    let target = sourcePath;
    let pages: number | undefined;
    let mode: 'decrypted' | 'plaintext' = 'plaintext';
    if (dir !== null) {
      target = path.join(dir, 'database.plain.db');
      const decrypted = await decryptTraeDatabase(sourcePath, target, resolution.key);
      if (!decrypted.ok) return { sessions: [], problem: decrypted.problem };
      pages = decrypted.pages;
      mode = 'decrypted';
    }
    // 明文库是我们自己的临时副本（无 -wal/-shm）：上限与加密库同档，避免第二次复制撞全局 1 GiB
    const opened = await openSqliteReadOnlyEx(target, { maxCopyBytes: maxBytes });
    if (opened.db === null) {
      return { sessions: [], problem: { code: 'trae-db-schema-mismatch', detail: 'open-' + String(opened.problem ?? 'failed') } };
    }
    try {
      return { ...readSchema(opened.db, options), pages, mode };
    } finally {
      opened.db.close();
    }
  } catch {
    return { sessions: [], problem: { code: 'trae-db-decrypt-failed', detail: 'io-error' } };
  } finally {
    // 明文只在本次导入内存在：无论成败都删（失败也不留半截）
    if (dir !== null) await fs.rm(dir, { recursive: true, force: true }).catch(() => undefined);
```

</details>

**依据 2 · 源码核查**：[src/core/analyzer-integrity.ts:369-390](https://github.com/xiajiajun516/dsh-config-manager/blob/90790172cb4f5dec215679b18c4cff4a6173709c/src/core/analyzer-integrity.ts#L369-L390)

流读外置文件、索引与摘要写入。

<details>
<summary>查看原文（22行）</summary>

```text
  for (const meta of entries) {
    const name = meta.name;
    // 结构文件不参与正向校验（旧 scanArchiveIntegrity 的口径：manifest 与校验表自身不入表）
    if (name === MANIFEST_FILE || name === CHECKSUMS_FILE) continue;
    const target = plan.fileTargets.get(name);
    // 旁路消费者只对文件分区条目开口（与咨询侧原来的扫描面同一份判据）；json / digest-only
    // 条目不会被喂，所以这里不能放宽成「所有条目」。
    const tapSink = target !== undefined && input.tap != null ? input.tap.begin(name, meta.uncompressedSize) : null;
    if (target?.externalPath !== undefined) {
      const dest = target.externalPath;
      const written = await readOrRecord(name, () => archive.readEntryToFile(
        name, dest, STREAM_CHUNK_BYTES, tapSink === null ? undefined : (chunk) => { tapSink.push(chunk); },
      ));
      if (written !== undefined) {
        externalEntries.set(target.rel, { path: dest, size: written.size });
        externalSectionIds.add(target.section);
        resident.add(Math.min(written.size, EXTERNAL_ENTRY_THRESHOLD));
        pushFile(target.section, {
          relativePath: target.rel, data: new Uint8Array(0), contentHash: written.sha256,
        });
        if (verifying) digests.set(name, written.sha256);
      }
```

</details>

**依据 3 · 源码核查**：[src/core/analyzer-integrity.ts:391-409](https://github.com/xiajiajun516/dsh-config-manager/blob/90790172cb4f5dec215679b18c4cff4a6173709c/src/core/analyzer-integrity.ts#L391-L409)

仍存在内存数据路径。

<details>
<summary>查看原文（19行）</summary>

```text
    } else if (plan.buffered.has(name)) {
      // 小条目走同步 inflate（快 6 倍，见 `SYNC_INFLATE_MAX` 的实测），大条目走流式拼接；
      // 两条路径产出的 bytes 与 `sha256Hex(bytes)` 完全一致（`analyzer-integrity.test.ts` 有对照）。
      const sync = meta.uncompressedSize <= syncInflateMax;
      const bytes = await readOrRecord(name, () => (sync
        ? Promise.resolve(archive.readEntry(name))
        : collectEntry(archive, name, meta.uncompressedSize)));
      if (bytes !== undefined) {
        const sha = sha256Hex(bytes);
        if (verifying) digests.set(name, sha);
        if (plan.jsonTargets.has(name)) captured.set(name, bytes);
        if (target !== undefined) {
          resident.add(bytes.length);
          pushFile(target.section, { relativePath: target.rel, data: bytes, contentHash: sha });
          tapSink?.push(bytes);
        }
      }
      if (sync) syncBytes += meta.uncompressedSize;
    } else if (verifying) {
```

</details>

**依据 4 · 源码核查**：[src/core/exporter.ts:354-395](https://github.com/xiajiajun516/dsh-config-manager/blob/90790172cb4f5dec215679b18c4cff4a6173709c/src/core/exporter.ts#L354-L395)

结构化与文件分区的脱敏和报告。

<details>
<summary>查看原文（42行）</summary>

```text
      // 3. Secret 过滤：结构化数据逐一过 scanner（剥离值）；
      //    文件类分区（skills/agentPresets/agentInstructions/pluginFiles/sessions/self…）是用户的真实文件，
      //    #164 起：命中凭据的文本文件**先脱敏再落包**，凭据文件按路径默认排除，二进制保持原样跳过。
      let sanitized = section.data;
      if (!isFileSection(adapter.id)) {
        // issue #136 C：脱敏 + 归属标注走唯一入口（与同步侧五个出口同一份字节）。
        // 归属信息随载荷走（plugins 的 patch 行 `redactedPaths`），报告统计仍用全量命中。
        const scanned = sanitizeSectionData(adapter, this.scanner, section.data);
        redactedHits.push(...scanned.hits);
        sanitized = scanned.sanitized;
      } else {
        // 加密导出（includeSecrets=true）表示用户已用密码明确选择「带着秘密一起走」：文件类分区原样入包，
        // 不再做默认排除与脱敏（oauth.json / credentials*.json 也随之进包，不写脱敏清单）。
        // 但仍做一次**只读检测**，让报告里的 containsSecrets 与包里真实字节一致（以落包字节为准）。
        const outcome = redactFileSectionSecrets(this.scanner, section.data);
        if (includeSecrets) {
          if (outcome !== null && outcome.hits.length > 0) secretsHandledInFileSections = true;
        } else if (outcome !== null) {
          sanitized = outcome.data;
          // 报告统计只认**实际改写**的命中：未落包的命中不再计入 redactedHits。
          redactedHits.push(...outcome.hits);
          if (outcome.redactedPaths.length > 0 || outcome.excluded.length > 0) {
            secretsHandledInFileSections = true;
          }
          // 已脱敏：逐文件告警 + 截断汇总（同一文件多行命中只报一次）
          const warnedRedacted = outcome.redactedPaths.slice(0, MAX_FILE_SECTION_WARNINGS_PER_SECTION);
          for (const redactedPath of warnedRedacted) {
            warnings.push(this.msg('export.fileSectionSecretRedacted', { section: adapter.id, path: redactedPath }));
          }
          if (outcome.redactedPaths.length > warnedRedacted.length) {
            warnings.push(this.msg('export.fileSectionSecretRedactedTruncated', {
              section: adapter.id, count: outcome.redactedPaths.length - warnedRedacted.length,
            }));
          }
          // 已排除：路径 + 原因（只列路径，绝不含值）；与脱敏同一档位：
          // 每分区逐条列出的文件数 ≤ MAX_FILE_SECTION_WARNINGS_PER_SECTION，超出补一条汇总（截断不得静默）。
          const warnedExcluded = outcome.excluded.slice(0, MAX_FILE_SECTION_WARNINGS_PER_SECTION);
          for (const item of warnedExcluded) {
            warnings.push(this.msg('export.fileSectionSecretExcluded', {
              section: adapter.id,
              path: item.path,
              reason: this.msg(exclusionReasonMsgKey(item.reason)),
```

</details>

**依据 5 · 源码核查**：[src/sync/v2/contracts.ts:65-68](https://github.com/xiajiajun516/dsh-config-manager/blob/90790172cb4f5dec215679b18c4cff4a6173709c/src/sync/v2/contracts.ts#L65-L68)

实验同步单对象限制。

```text
 * 报 `object-too-large`，**绝不先加密再判**——一次可诊断的拒绝远优于宿主 OOM。
 * 真流式需要改 `read`/`write` 的全量字节签名（MAJOR 契约变更），留到 v2.1。
 */
export const SYNC_V2_MAX_OBJECT_BYTES = 64 * 1024 * 1024;
```

**依据 6 · 源码核查**：[src/sync/v2/security/sealed-blob.ts:52-65](https://github.com/xiajiajun516/dsh-config-manager/blob/90790172cb4f5dec215679b18c4cff4a6173709c/src/sync/v2/security/sealed-blob.ts#L52-L65)

加密前拒绝过大明文。

<details>
<summary>查看原文（14行）</summary>

```text
/**
 * 加密前的硬上限。
 *
 * 必须在 `cipher.update` **之前**判：一旦先加密再判，整份明文副本（以及 cipher 输出）
 * 已经分配出来了，拒绝也救不回内存峰值。detail 只放字节数与上限，便于报告定位。
 */
function assertSealInputWithinLimit(byteLength: number): void {
  if (byteLength > SYNC_V2_MAX_OBJECT_BYTES) {
    throw new SealedBlobError(
      'object-too-large',
      `bytes=${byteLength} limit=${SYNC_V2_MAX_OBJECT_BYTES}`,
    );
  }
}
```

</details>

#### 缺口

- 缺临时盘故障、加密来源与大包极限的运行证据
  **影响**：无法判断失败后的残留数据和基准时长
  **进一步探讨**：以非敏感样本对照正确与错误输入、临时盘满、取消和清理失败
- 未运行固定新版、恢复或同步
  **影响**：新版边界已定位，但实际跨主机行为与成本未知
  **进一步探讨**：用合成非敏感样本及受控远端对照盘面、归属和回执

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 部分落地、远端阻塞和附件条件会如何影响同步结果？

**研究主题**：功能与机制、缺陷与关键质疑

#### 完整回答

合并先建目标快照，再写明将执行哪些分区，失败会保留可用于下轮判断的盘面信息。选择整体回滚时，执行失败后回滚并报告 rollbackFull，只有被证明完整才清除本轮写入标记；关闭时按实际执行结果结算哪些分区已落地，部分落地及回读不全不前移完整基线。由于干净分区与扣下分区可不同，下一步要分别验收。

推送先判断本机状态能否读取，再尝试取得远端索引。列表失败仍可能仅附警告并继续到下一守卫，历史盲推风险未由新增保留逻辑全面消除。对被扣下或导出失败的分区，若可获得最新远端副本，流程尝试用其填回待上传负载，保留逻辑也可能拒绝上传。强制路径的决策另行指出；销毁或覆盖任何不清楚的最新副本都应留到确定范围后。同步把显式会话范围派生到伴随附件，用实际 adapter 实现，附件与远端传输是否存在要分别查。独立密钥导出仅在加密且有密码时可选，这不令所有其它分区的值都自动剥离。

新版巩固了已知远端分区但不能取得明文的保护。正常推送的未落地守卫发现不可读会返回失败和 conflict，不上传及推进基线；如果有明文，可在加密和上传前复用。显式 force 有旁路和警告，远端索引读取失败也不能据这些分支断言全面停止。旧的部分落地、附件和基线核对仍必要。恢复也新增磁盘重读的准入检查，快照根和符号链接有边界，旧无清单快照需显式确认，且恢复计划通过不代表分区提交及应用结果符合预期。

#### 证据与依据

**依据 1 · 源码核查**：[src/sync/sync-engine.ts:1930-1956](https://github.com/xiajiajun516/dsh-config-manager/blob/90790172cb4f5dec215679b18c4cff4a6173709c/src/sync/sync-engine.ts#L1930-L1956)

前置快照及标记、失败与回滚完整度。

<details>
<summary>查看原文（27行）</summary>

```text
      // 2) 兜底：先建快照（拿到 restoreId 给 UI 一键回滚用）
      const snap = await createMergeApplySnapshot({ ctx: this.ctx, plan, zipPath, storeDir: this.rollbackSnapshotsDir, adapters: this.adapters });
      if (!snap.ok) {
        const backupErr = snap.error;
        return withResidue(emptyApplyReport({ ok: false, warnings: [this.msg('sync.preApplySnapshotFailed', { err: backupErr instanceof Error ? backupErr.message : String(backupErr) })] }));
      }
      const { store, snapshot } = snap;
      // ADV-1：先记后写 —— 本轮要写的分区在动第一个字节前落盘（写盘失败即抛：窗口还在）
      const applyingAdded = await markApplyingSections({ stateDir: this.stateDir, fsx: this.fsx, msg: this.msg }, appliedIds);
      // 3) 真正执行：rollbackOnError 取单一缺省 → 任一失败整体回滚；自动同步无密码，恒不注入凭据。
      const result = await this.importer.executeImportPlan(zipPath, plan, {
        confirm: true,
        rollbackOnError,
        secretInputs: undefined,
        decryptedCredentials: undefined,
        // 审计 P0-23：把 journal 绑定面透传给引擎（自动同步路径由 autosync-scheduler 提供），
        // 使 fn 内部的整体回滚能经 recordRollback 上报 → 终态 ROLLED_BACK 而非 COMMITTED。
        snapshotBinding: opts.snapshotBinding,
      });
      if (!result.ok && rollbackOnError) {
        this.roundExportCache?.clear();
        // 兜底回滚：把「是否完整」与失败项一并回传（绝不吞掉，也绝不把部分回滚说成整体回滚）
        const rb = await rollbackForFailure(this.ctx, snapshot, store, this.adapters);
        // ADV-1：只有回滚被证明完整才摘**本轮新增**的标记；否则留作残留（宁可多扣，不让未知状态上行）
        if (rb.full) await clearApplyingSections({ stateDir: this.stateDir, fsx: this.fsx, msg: this.msg }, applyingAdded);
        // 失败路径不再写 review-queue（§7.4）；整体回滚后什么都不算落地，故不转述 result.ineffective（空数组由工厂给）。
        return withResidue(emptyApplyReport({ ok: false, restoreId: snapshot.id, rolledBack: true, rollbackFull: rb.full, warnings: [...(result.warnings ?? []), ...rb.warnings] }));
```

</details>

**依据 2 · 源码核查**：[src/sync/sync-engine.ts:1972-1986](https://github.com/xiajiajun516/dsh-config-manager/blob/90790172cb4f5dec215679b18c4cff4a6173709c/src/sync/sync-engine.ts#L1972-L1986)

按实际本地导出及部分结算决定基线。

<details>
<summary>查看原文（15行）</summary>

```text
      // 5) 全成功 → recordBaseline（更新祖先基线）。**基线必须以「实际落地的本地导出」为准（F-2，
      //    2026-10）**：写回时 adapter 会自增本机侧字段（如 settings.namespaces[*].revision），用 merged
      //    记录会带成远端值 → 下一轮 merge 判「本地与远端都改了」→ both-modified 冲突且每轮复现。
      // I 项：已写盘分区必须从本轮导出缓存失效，使后续基线重导出与推送读到最新状态；未写入分区继续复用。
      this.roundExportCache?.invalidate(pluginStep.removals.length > 0 ? [...appliedIds, 'plugins'] : appliedIds);
      // issue #155 / ADV-1 + 需求 2：先记未落地**再**摘标记，最后只重导出干净落地的分区；判定/结算/报告字段全在 partial-apply.ts
      const settled = await settleApplyOutcome({ deps: { stateDir: this.stateDir, fsx: this.fsx, msg: this.msg }, applied: appliedIds, plan, result, ineffective: projection.ineffective, partialEnabled: !rollbackOnError, exportApplied: (ids) => this.exportAppliedSections(ids) });
      if (settled.landed === null || settled.partial) {
        // 重新导出失败 = 证明不了「基线 == 本机现状」，或本轮部分落地/不可证 → **不推进基线**，绝不写半个基线
        return withResidue({
          ok: !settled.partial,
          applied: settled.applied,
          restoreId: snapshot.id,
          rolledBack: false,
          review: heldReview,
```

</details>

**依据 3 · 源码核查**：[src/sync/sync-engine.ts:798-825](https://github.com/xiajiajun516/dsh-config-manager/blob/90790172cb4f5dec215679b18c4cff4a6173709c/src/sync/sync-engine.ts#L798-L825)

本机和远端读取失败不一样，密钥需要显式加密。

<details>
<summary>查看原文（28行）</summary>

```text
    const includeSecrets = opts.includeSecrets ?? false;
    const encrypt = opts.encrypt ?? false;
    // 安全不变量：导出密钥必须加密；加密必须给密码（密码绝不落盘）
    if (includeSecrets && !encrypt) {
      throw new Error(this.msg('sync.includeSecretsRequiresEncryption'));
    }
    if (encrypt && (opts.password === undefined || opts.password === '')) {
      throw new Error(this.msg('sync.encryptRequiresPassword'));
    }
    const loadState = memoAsync(() => loadSyncState(this.stateDir, this.fsx, this.msg));
    const { targets, held, heldConflicted, heldUnlanded, stateReadFailed } = await this.pushTargets(opts, warnings, loadState, false);
    if (stateReadFailed) return pushStateReadFailure(this.msg); // ADV-5：结构化失败，零远端写入（与 previewPush 同码同文案）
    // SYN-02：本轮只列一次远端 index（推进检测 + 继承会话删除墓碑共用；墓碑累积在最新快照里）
    const remoteIndex = await listRemoteSnapshotIndex(this.transport);
    const remoteTombstones = remoteIndex.reason === undefined ? remoteTombstonesOf(remoteIndex.metas) : [];
    const latestMeta = remoteIndex.reason === undefined ? remoteIndex.metas[remoteIndex.metas.length - 1] : undefined;
    const stateBefore = await loadState();
    let carryOverFromRemoteId: string | null = null;
    let precheckConflicted = false;
    // 远端推进检测（判据与 0.4.1 自愈收养在 push-precheck.ts）：冲突时不抛错/不 upload/不记基线/不改 state；
    // G 项：显式 skipSections + 待裁决扣下分区 + 该快照已进 pendingMerge.remoteSnapshotId ⇒ 允许局部推送。
    if (opts.force !== true) {
      const pre = await resolvePushBase({
        stateDir: this.stateDir, fsx: this.fsx, localSnapshotsDir: this.localSnapshotsDir,
        index: remoteIndex, transport: { type: this.transport.type, ref: this.transportRef },
        msg: this.msg, warnings,
      });
      if (pre.ok) adopted = pre.adopted;
```

</details>

**依据 4 · 源码核查**：[src/sync/push-precheck.ts:46-56](https://github.com/xiajiajun516/dsh-config-manager/blob/90790172cb4f5dec215679b18c4cff4a6173709c/src/sync/push-precheck.ts#L46-L56)

远端索引缺失的告警分支。

<details>
<summary>查看原文（11行）</summary>

```text
export async function resolvePushBase(opts: PushBaseOptions): Promise<PushBaseOutcome> {
  const state = await loadSyncState(opts.stateDir, opts.fsx, opts.msg);
  const base = state.lastSnapshotId;
  if (base === '') return { ok: true, base };
  if (opts.index.reason !== undefined) {
    opts.warnings.push(opts.msg('sync.pushAdvanceCheckFailed', { reason: opts.index.reason }));
    return { ok: true, base };
  }
  const metas = opts.index.metas;
  if (metas.length === 0) return { ok: true, base };
  const latest = metas[metas.length - 1]!.id; // list 按 createdAt 升序 → 最新在末
```

</details>

**依据 5 · 源码核查**：[src/sync/sync-engine.ts:900-920](https://github.com/xiajiajun516/dsh-config-manager/blob/90790172cb4f5dec215679b18c4cff4a6173709c/src/sync/sync-engine.ts#L900-L920)

沿用远端副本、冲突阻断与整体加密。

<details>
<summary>查看原文（21行）</summary>

```text
    // ADV-15/ADV-16（计划 §11）：held ∪ failed 且远端带着明文副本 ⇒ 沿用远端副本（isolated 之后、加密与 upload 之前；至多 1 次 download，上一轮 merge 的同一份直接复用）。基线不动、不进 pushedSections。
    const preserve = await preserveRemoteSections({
      snapshotSections: snapshotPlainSections, candidates: [...heldUnlanded, ...failed], blocked: [...held, ...failed], guarded: [...unlandedGuard.soft, ...(exportGuard?.soft ?? [])], latestMeta,
      cached: this.lastMergedRemoteSnapshot, narrowed: opts.sections !== undefined, download: (id) => this.transport.download(id), msg: this.msg,
    });
    if (preserve.message !== undefined) return { ok: false, snapshotId: '', sections: [], warnings, conflict: true, message: preserve.message };
    snapshotPlainSections = preserve.sections; warnings.push(...preserve.warnings);
    // ADV-18/ADV-20（复验纵深项）：载荷里的 sessions 不是本机导出 ⇒ 台账扣下（见下方 ledger）；force 覆盖清单不可见的远端时明说风险
    const structural = pushStructuralFacts({ snapshotSections: snapshotPlainSections, localSections: pushedLocalSections, force: opts.force === true, latestMeta, msg: this.msg });
    warnings.push(...structural.warnings);

    // 加密：整个明文 sections 载荷加密为密文（manifest 只存非秘密参数）
    let sections: SyncSnapshot['sections'] = snapshotPlainSections;
    const encrypted = encrypt;
    if (encrypt) {
      sections = await encryptSectionsPayload(snapshotPlainSections, opts.password!);
    }
    // issue #38：勾选导出密钥 ⇒ .credentials.yaml 加密为独立载荷上行（includeSecrets ⇒ encrypt，恒密文；读不到只告警）
    const credentials = includeSecrets
      ? await this.buildCredentialsPayload(opts.password!, warnings)
      : undefined;
```

</details>

**依据 6 · 源码核查**：[src/sync/sync-engine.ts:653-667](https://github.com/xiajiajun516/dsh-config-manager/blob/90790172cb4f5dec215679b18c4cff4a6173709c/src/sync/sync-engine.ts#L653-L667)

伴随分区派生受实际提供 adapter 限制。

<details>
<summary>查看原文（15行）</summary>

```text
  private candidateAdapters(): ConfigAdapter[] {
    // 键盘入口：D1 —— 「会进载荷的分区」必须经 `withCompanions` 派生（sessions ⇒ attachments），
    // 否则 hasLocalChanges / pullSectionIds / pull / preview / merge 会各自漏掉伴随分区（六处接入之一）。
    const base = [...this.portableAdapters(), ...this.optInAdapters()];
    if (base.length === 0) return base;
    const byId = new Map(this.adapters.map((a) => [a.id, a] as const));
    const out: ConfigAdapter[] = [];
    const seen = new Set<SectionId>();
    for (const id of withCompanions(base.map((a) => a.id))) {
      const adapter = byId.get(id);
      if (adapter === undefined || seen.has(id)) continue;
      seen.add(id);
      out.push(adapter);
    }
    return out;
```

</details>

**依据 7 · 源码核查**：[src/sync/sync-engine.ts:807-834](https://github.com/xiajiajun516/dsh-config-manager/blob/90790172cb4f5dec215679b18c4cff4a6173709c/src/sync/sync-engine.ts#L807-L834)

远端列表和推进预检。

<details>
<summary>查看原文（28行）</summary>

```text
    const loadState = memoAsync(() => loadSyncState(this.stateDir, this.fsx, this.msg));
    const { targets, held, heldConflicted, heldUnlanded, stateReadFailed } = await this.pushTargets(opts, warnings, loadState, false);
    if (stateReadFailed) return pushStateReadFailure(this.msg); // ADV-5：结构化失败，零远端写入（与 previewPush 同码同文案）
    // SYN-02：本轮只列一次远端 index（推进检测 + 继承会话删除墓碑共用；墓碑累积在最新快照里）
    const remoteIndex = await listRemoteSnapshotIndex(this.transport);
    const remoteTombstones = remoteIndex.reason === undefined ? remoteTombstonesOf(remoteIndex.metas) : [];
    const latestMeta = remoteIndex.reason === undefined ? remoteIndex.metas[remoteIndex.metas.length - 1] : undefined;
    const stateBefore = await loadState();
    let carryOverFromRemoteId: string | null = null;
    let precheckConflicted = false;
    // 远端推进检测（判据与 0.4.1 自愈收养在 push-precheck.ts）：冲突时不抛错/不 upload/不记基线/不改 state；
    // G 项：显式 skipSections + 待裁决扣下分区 + 该快照已进 pendingMerge.remoteSnapshotId ⇒ 允许局部推送。
    if (opts.force !== true) {
      const pre = await resolvePushBase({
        stateDir: this.stateDir, fsx: this.fsx, localSnapshotsDir: this.localSnapshotsDir,
        index: remoteIndex, transport: { type: this.transport.type, ref: this.transportRef },
        msg: this.msg, warnings,
      });
      if (pre.ok) adopted = pre.adopted;
      else {
        // issue #155 AUD-S3-1：隔离只认冲突类 held；判据在 push-skip（预览吃同一份，否则预览说拦实推放行）
        precheckConflicted = true;
        const isolating = conflictsIntoIsolatingRound({
          precheckConflicted, narrowed: opts.skipSections !== undefined, encrypted: encrypt,
          heldConflicted, latestMeta, pendingMergeRemoteId: stateBefore.pendingMerge?.remoteSnapshotId,
        });
        if (!isolating || latestMeta === undefined) return { ok: false, snapshotId: '', sections: [], warnings, conflict: true, message: pre.message };
        carryOverFromRemoteId = latestMeta.id;
```

</details>

**依据 8 · 源码核查**：[src/sync/sync-engine.ts:846-860](https://github.com/xiajiajun516/dsh-config-manager/blob/90790172cb4f5dec215679b18c4cff4a6173709c/src/sync/sync-engine.ts#L846-L860)

已知不可读取明文拒绝和显式强制条件。

<details>
<summary>查看原文（15行）</summary>

```text
    // issue #155 AUD-S3-1④ / ADV-15：快照只装 targets ⇒ 远端带着未落地分区时上传会抹掉远端那份 —— 有明文副本可沿用的不再整轮拒绝（见下方 preserve），沿不了的才拒。
    const unlandedGuard = remoteDropGuard({ reason: 'unlanded', blocked: heldUnlanded, remoteHashes: latestMeta?.sections ?? {}, baseline: stateBefore.sections, latestMeta, msg: this.msg });
    // issue #158：拦之前先看两个出口 —— force 与沿用（守卫照旧求值，`soft` 还要拿去 preserve）。
    if (unlandedGuard.message !== undefined && !unlandedGuardExempt({ force: opts.force, carriedOver: carryOverFromRemoteId !== null })) {
      // ADV-15/ADV-16 文件头第 ② 条：远端清单写着有、却取不到明文（加密 / 密文载荷 / 清单被抹）⇒ 沿不了 ⇒ 整轮拒绝。
      // 这一档不得并入「按设计扣下」的 ok:true：那会让一份少了它的快照落进远端历史，事后又无从自证。
      // 形态与导出失败那一档对齐（ok:false + conflict + 零远端写入 + 基线不动）。
      if (unlandedGuard.unreadable.length > 0) {
        return { ok: false, snapshotId: '', sections: [], warnings, conflict: true, message: unlandedGuard.message };
      }
      // 按设计扣下（同类 all-unlanded）：ok:true + snapshotId:'' 是仓库口径，也让手动推送走终局回执而非「推送失败」
      return { ok: true, snapshotId: '', sections: [], warnings, message: unlandedGuard.message, skipped: 'unlanded-dropped' };
    }
    // 只有真的丢弃了才有损失可报（隔离轮里这些分区是被沿用上行的，写「丢弃」就是谎报）。
    if (unlandedGuard.message !== undefined && carryOverFromRemoteId === null) warnings.push(this.msg('sync.pushForceDroppedUnlanded', { sections: unlandedGuard.hard.join(', ') }));
```

</details>

**依据 9 · 源码核查**：[src/sync/sync-engine.ts:899-913](https://github.com/xiajiajun516/dsh-config-manager/blob/90790172cb4f5dec215679b18c4cff4a6173709c/src/sync/sync-engine.ts#L899-L913)

尝试保留分区再进入加密。

<details>
<summary>查看原文（15行）</summary>

```text

    // ADV-15/ADV-16（计划 §11）：held ∪ failed 且远端带着明文副本 ⇒ 沿用远端副本（isolated 之后、加密与 upload 之前；至多 1 次 download，上一轮 merge 的同一份直接复用）。基线不动、不进 pushedSections。
    const preserve = await preserveRemoteSections({
      snapshotSections: snapshotPlainSections, candidates: [...heldUnlanded, ...failed], blocked: [...held, ...failed], guarded: [...unlandedGuard.soft, ...(exportGuard?.soft ?? [])], latestMeta,
      cached: this.lastMergedRemoteSnapshot, narrowed: opts.sections !== undefined, download: (id) => this.transport.download(id), msg: this.msg,
    });
    if (preserve.message !== undefined) return { ok: false, snapshotId: '', sections: [], warnings, conflict: true, message: preserve.message };
    snapshotPlainSections = preserve.sections; warnings.push(...preserve.warnings);
    // ADV-18/ADV-20（复验纵深项）：载荷里的 sessions 不是本机导出 ⇒ 台账扣下（见下方 ledger）；force 覆盖清单不可见的远端时明说风险
    const structural = pushStructuralFacts({ snapshotSections: snapshotPlainSections, localSections: pushedLocalSections, force: opts.force === true, latestMeta, msg: this.msg });
    warnings.push(...structural.warnings);

    // 加密：整个明文 sections 载荷加密为密文（manifest 只存非秘密参数）
    let sections: SyncSnapshot['sections'] = snapshotPlainSections;
    const encrypted = encrypt;
```

</details>

**依据 10 · 源码核查**：[src/core/restore.ts:543-553](https://github.com/xiajiajun516/dsh-config-manager/blob/90790172cb4f5dec215679b18c4cff4a6173709c/src/core/restore.ts#L543-L553)

恢复快照位置与关键文件检查。

<details>
<summary>查看原文（11行）</summary>

```text
  // 目录边界：snapshotDir 必须紧邻 snapshotsRoot 下的一层
  const rel = path.relative(snapshotsRoot, snapshotDir).split(path.sep).join('/');
  if (rel === '' || rel.includes('/') || !isPathInside(snapshotDir, snapshotsRoot)) {
    return { verdict: 'INVALID', reason: engineMsg('core.restore.snapshotDirOutOfBounds') };
  }

  // 关键文件 symlink 检查（F25）
  for (const f of ['snapshot.json', 'manifest.json']) {
    const s = await assertNoSnapshotSymlink(snapshotDir, f);
    if (s !== null) return { verdict: 'UNSAFE_PATH', reason: s };
  }
```

</details>

**依据 11 · 源码核查**：[src/core/restore.ts:574-596](https://github.com/xiajiajun516/dsh-config-manager/blob/90790172cb4f5dec215679b18c4cff4a6173709c/src/core/restore.ts#L574-L596)

旧快照的确认及完整性和环境指纹。

<details>
<summary>查看原文（23行）</summary>

```text
  // 旧快照检测：无 manifest.json 且 snapshot.json 无 readiness → LEGACY（结构/路径校验已在上面通过，
  // verifySnapshot 需要 manifest → 旧快照不能走完整 verify，需显式确认后仅做基本一致校验）。
  const manifestExists = await fs.access(path.join(snapshotDir, 'manifest.json')).then(() => true).catch(() => false);
  let snapshot: Snapshot | null = null;
  try {
    snapshot = parseJsonSafe(await fs.readFile(path.join(snapshotDir, 'snapshot.json'), 'utf8')) as Snapshot;
  } catch {
    /* verifySnapshot 已报缺失 */
  }
  if (snapshot === null || typeof snapshot !== 'object') return { verdict: 'CORRUPT', reason: engineMsg('core.restore.snapshotJsonUnparsable') };
  if (!manifestExists && snapshot.readiness === undefined) {
    return { verdict: 'LEGACY_REQUIRES_CONFIRMATION', reason: engineMsg('core.restore.legacyNeedsConfirm') };
  }

  // 结构 + 完整性（磁盘重读，不信任内存）
  const v = await verifySnapshot(snapshotsRoot, id);
  if (!v.ok) return { verdict: 'CORRUPT', reason: v.reason };

  // 环境绑定（WRONG_ENVIRONMENT）
  if (env?.environmentFingerprint && snapshot.readiness === 'READY' && snapshot.environmentFingerprint
    && snapshot.environmentFingerprint !== env.environmentFingerprint) {
    return { verdict: 'WRONG_ENVIRONMENT', reason: engineMsg('core.restore.envFingerprintMismatch') };
  }
```

</details>

#### 缺口

- 未用双机并发、缺附件及失败分区做真实回读
  **影响**：不能承诺各传输后端和启停方式行为一致
  **进一步探讨**：模拟其中一分区写入失败和远端索引读取失败，观察上传实际成员及本地基线
- 未运行固定新版、恢复或同步
  **影响**：新版边界已定位，但实际跨主机行为与成本未知
  **进一步探讨**：用合成非敏感样本及受控远端对照盘面、归属和回执

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么验收顺序适合换机，哪些回执值得进一步改进？

**研究主题**：采用判断、新假设与验证

#### 完整回答

先选合成的本地环境副本，在两端跑只读对账，逐条区分结构未变和摘要确实一致。导出少量普通配置、特定会话和附件，仍须查看包内正文与关键值，导入后对照有效配置和会话/附件可访问性。回滚以前要保留独立原件，重点验证目标快照与恢复后的实际盘面。确认本地通过后才考虑远端；发现未落地状态没有可信解释、实际附件无法打开，或索引不明时仍触发上传，应停止同步改为离线保留并逐文件恢复。

可以在预览和结果中并列每分区的“按规则阻止文件”“内容尚未检查”“目标已按摘要核对”和“继承远端副本”证据。现有比较与推送分支各记录一部分，下一步可对同一失败场景比较带或不带联合回执时用户是否能发现误迁和错误上传。若没有明显降低误判或审阅成本高于手工核证，放弃这项设计。

维持隔离合成包试用。新版至少再测试一个同名区域 ID、一个外部目录缺门面、一个普通包的合成敏感字段与一个旧快照人工确认。常规同步先以离线复核结果作对照，再用受控加密远端检查确实阻止上传。实验 Sync 2.0 的进度、任务暂停与取消有独立界面与单对象限制；不算成熟通道验证，也不把作者提到的暂存回退当成默认开启。将各分区归属、未知字段、目标回读，及被扣下原因和是否实际推送并列的回执假设仍可验证。

#### 证据与依据

**依据 1 · 源码核查**：[src/cli/audit-compare.ts:139-169](https://github.com/xiajiajun516/dsh-config-manager/blob/90790172cb4f5dec215679b18c4cff4a6173709c/src/cli/audit-compare.ts#L139-L169)

当前比较会出现结构未变与内容未知。

<details>
<summary>查看原文（31行）</summary>

```text
    if (leftEntry.coverage !== rightEntry.coverage) reasons.add('coverage');

    // 内容档：只在「这一行是文件」时才有意义（目录 / 结构行 / 跳过行没有尺寸可比）。
    // 判据是「有尺寸或有摘要」而不是 bucket —— 未归属分区的真实文件同样要能判内容。
    const leftSize = leftEntry.sizeBytes;
    const rightSize = rightEntry.sizeBytes;
    const isFile = leftSize !== undefined || rightSize !== undefined || leftHash !== undefined || rightHash !== undefined;
    if (leftHash !== undefined && rightHash !== undefined) {
      if (leftHash !== rightHash) reasons.add('content');
    } else if (isFile) {
      if (leftSize !== undefined && rightSize !== undefined) {
        // 尺寸不同 = 字节不同（可证）；尺寸相同又没有摘要 = 判不了，进「未知」而不是冒充 changed。
        if (leftSize !== rightSize) reasons.add('size');
        else {
          unknowns.push({
            relPath,
            code: 'no-hash',
            note: '同尺寸但两侧都没有内容摘要（--deep 未开启或未导出侧车），无法判内容',
          });
        }
      } else if (leftSize !== undefined || rightSize !== undefined) {
        unknowns.push({ relPath, code: 'no-size', note: '至少一侧缺尺寸（结构行或读不出），无法比内容' });
      }
    }

    if (reasons.size === 0) {
      unchanged.push(relPath);
      continue;
    }
    const ordered = REASON_ORDER.filter((reason) => reasons.has(reason));
    changed.push({ relPath, reasons: ordered, left: leftRow, right: rightRow });
```

</details>

**依据 2 · 源码核查**：[src/adapters/plugin-data.ts:1239-1247](https://github.com/xiajiajun516/dsh-config-manager/blob/90790172cb4f5dec215679b18c4cff4a6173709c/src/adapters/plugin-data.ts#L1239-L1247)

敏感判据使用名称或路径形态。

```text
  /**
   * 敏感文件判据：路径形态（`.credentials.yaml` / `~/.ssh/...`）**或**文件名形态（`id_rsa`、
   * `secrets.json`、`*.pem`）。两道都必须有 —— 声明 `.dsh` 时靠前者，声明 `.ssh` / 某个包目录时
   * 靠后者（`<pkg>/id_rsa` 路径形态并不敏感）。
   */
  private isSensitiveRef(rel: string): boolean {
    if (isSensitiveHomeRel(rel) || isSensitiveFileName(rel)) return true;
    const base = rel.slice(rel.lastIndexOf('/') + 1).toLowerCase();
    return EXTRA_SENSITIVE_BASENAMES.includes(base);
```

**依据 3 · 源码核查**：[src/sync/sync-engine.ts:900-909](https://github.com/xiajiajun516/dsh-config-manager/blob/90790172cb4f5dec215679b18c4cff4a6173709c/src/sync/sync-engine.ts#L900-L909)

上传负载可能包含继承的远端旧副本。

<details>
<summary>查看原文（10行）</summary>

```text
    // ADV-15/ADV-16（计划 §11）：held ∪ failed 且远端带着明文副本 ⇒ 沿用远端副本（isolated 之后、加密与 upload 之前；至多 1 次 download，上一轮 merge 的同一份直接复用）。基线不动、不进 pushedSections。
    const preserve = await preserveRemoteSections({
      snapshotSections: snapshotPlainSections, candidates: [...heldUnlanded, ...failed], blocked: [...held, ...failed], guarded: [...unlandedGuard.soft, ...(exportGuard?.soft ?? [])], latestMeta,
      cached: this.lastMergedRemoteSnapshot, narrowed: opts.sections !== undefined, download: (id) => this.transport.download(id), msg: this.msg,
    });
    if (preserve.message !== undefined) return { ok: false, snapshotId: '', sections: [], warnings, conflict: true, message: preserve.message };
    snapshotPlainSections = preserve.sections; warnings.push(...preserve.warnings);
    // ADV-18/ADV-20（复验纵深项）：载荷里的 sessions 不是本机导出 ⇒ 台账扣下（见下方 ledger）；force 覆盖清单不可见的远端时明说风险
    const structural = pushStructuralFacts({ snapshotSections: snapshotPlainSections, localSections: pushedLocalSections, force: opts.force === true, latestMeta, msg: this.msg });
    warnings.push(...structural.warnings);
```

</details>

**依据 4 · 作者声明**：[CHANGELOG.md:37-42](https://github.com/xiajiajun516/dsh-config-manager/blob/90790172cb4f5dec215679b18c4cff4a6173709c/CHANGELOG.md#L37-L42)

实验界面和身份选项的状态。

```text
- 同步页底部多了一个默认收起的「Sync 2.0（实验）」区块：展开能看到任务进度、整体概览与设备状态，读不出的那一块会自己说明原因，不会显示成 0 或空表；排队中的同步任务可以直接在卡片上取消或暂停，点一下先确认再发。
  The sync page gains a collapsed "Sync 2.0 (experimental)" section: expand it to see task progress, an overview and device status; whatever it cannot read says so on its own card instead of showing a zero or an empty table. Queued sync tasks can be cancelled or paused right on the card, after one confirmation.
- Sync 2.0 的单个同步对象上限是 64 MiB：超出的文件不会被硬塞进内存，而是立刻报错并写明超了多少——一个超大附件不会再把整个后台拖到内存耗尽。
  Sync 2.0 caps a single synced object at 64 MiB: anything larger is refused right away with the actual size rather than being loaded into memory, so one oversized attachment can no longer drag the whole backend into running out of memory.
- 数据目录现在支持按「身份」而非目录路径记忆备份勾选，打开该能力后目录改名或搬家不再丢失勾选，勾选界面也会先预览「有多少旧勾选跟着走、有多少无法映射」再决定是否导出（本版默认关闭，勾选标识与行为与上一版一致；开启后旧的路径勾选会自动映射到新身份）。
  Data directories can now retain backup selections by stable identity rather than folder path: once enabled, renaming or moving a directory no longer drops your selection and the export view previews how many saved selections move with the data or cannot be mapped before you run (off by default in this release, keeping existing selection keys and behavior unchanged; enabling it migrates saved path-based selections to the new identities).
```

**依据 5 · 作者声明**：[CHANGELOG.md:71-79](https://github.com/xiajiajun516/dsh-config-manager/blob/90790172cb4f5dec215679b18c4cff4a6173709c/CHANGELOG.md#L71-L79)

声明、所有权与区域暂存的默认行为。

```text
  The backup report now says how many files are no longer duplicated because each file belongs to exactly one area: when the same data sits in both a parent and a child directory, it deserves a single copy. The deduction switch stays off by default in this release, so bundle size is unchanged and the explanation arrives first; once enabled, those duplicate copies stop being produced.
- 插件把数据放在主目录之外、又没在声明里打开开关时，那块数据不再被「按默认路径」悄悄打进包：本次跳过，并在报告里说明它未授权；从另一块盘收到的数据不会在恢复时被塞回默认目录。
  When a plugin keeps data outside your home directory without opting in, that data is no longer quietly packed from its default path: it is skipped this time and the report says it is unauthorized, so data living on another drive can no longer be restored into the default directory instead.
- 新增跨来源的插件数据归属收敛能力：同一物理目录被多条来源同时认领时，可按内置来源优先于自述声明、再优先于主目录外绝对路径的顺序自动去重，并在报告里点名胜出方（本版默认关闭，各来源行为与上一版一致；开启后重复认领的区域不再在界面与包里重复出现）。
  Added cross-source ownership convergence for plugin data: when multiple sources claim the same physical directory, built-in definitions take precedence over plugin declarations and outside-home absolute paths, naming the winning owner in the report (off by default in this release, leaving existing behavior unchanged; enabling it prevents duplicate entries across overlapping sources).
- 恢复过程新增区域级暂存与写后完整性复核模式：先在暂存区写完并校验每一块内容，提交时同一区域内一旦中途失败即整体回退，不留下「半新半旧」的混合状态（本版默认关闭，恢复路径与上一版一致；开启后恢复期间会临时多占一份待恢复数据的磁盘空间）。
  Added per-area staged recovery with post-write verification: payloads are staged and verified before commit, and any mid-area failure rolls that area back cleanly instead of leaving a half-updated directory (off by default in this release, keeping existing restore behavior unchanged; enabling it temporarily uses up to double disk space for the restored files).
- 插件数据报告不再静默吞掉漂移与配置读取异常：插件卸载后原声明目录仍留在磁盘上时，导出报告会点名提示「数据仍在但未纳入本次备份」；声明里写错的枚举值、拼错的字段名以及按插件配置文件解析目录时的七类读取失败，都会给出具体原因并安全回退到默认声明路径继续收集。
  Plugin-data reports no longer silently swallow drift or config-read failures: when an uninstalled plugin's data directory remains on disk, exports now warn that the data is still there and excluded; invalid declaration fields, misspelled unknown keys, and all seven failure causes when reading a plugin's dynamic path config now surface distinct warnings while falling back safely to the declared default path.
```

**依据 6 · 源码核查**：[src/sync/sync-engine.ts:847-860](https://github.com/xiajiajun516/dsh-config-manager/blob/90790172cb4f5dec215679b18c4cff4a6173709c/src/sync/sync-engine.ts#L847-L860)

区分扣下、拒绝和强制的真实回执。

<details>
<summary>查看原文（14行）</summary>

```text
    const unlandedGuard = remoteDropGuard({ reason: 'unlanded', blocked: heldUnlanded, remoteHashes: latestMeta?.sections ?? {}, baseline: stateBefore.sections, latestMeta, msg: this.msg });
    // issue #158：拦之前先看两个出口 —— force 与沿用（守卫照旧求值，`soft` 还要拿去 preserve）。
    if (unlandedGuard.message !== undefined && !unlandedGuardExempt({ force: opts.force, carriedOver: carryOverFromRemoteId !== null })) {
      // ADV-15/ADV-16 文件头第 ② 条：远端清单写着有、却取不到明文（加密 / 密文载荷 / 清单被抹）⇒ 沿不了 ⇒ 整轮拒绝。
      // 这一档不得并入「按设计扣下」的 ok:true：那会让一份少了它的快照落进远端历史，事后又无从自证。
      // 形态与导出失败那一档对齐（ok:false + conflict + 零远端写入 + 基线不动）。
      if (unlandedGuard.unreadable.length > 0) {
        return { ok: false, snapshotId: '', sections: [], warnings, conflict: true, message: unlandedGuard.message };
      }
      // 按设计扣下（同类 all-unlanded）：ok:true + snapshotId:'' 是仓库口径，也让手动推送走终局回执而非「推送失败」
      return { ok: true, snapshotId: '', sections: [], warnings, message: unlandedGuard.message, skipped: 'unlanded-dropped' };
    }
    // 只有真的丢弃了才有损失可报（隔离轮里这些分区是被沿用上行的，写「丢弃」就是谎报）。
    if (unlandedGuard.message !== undefined && carryOverFromRemoteId === null) warnings.push(this.msg('sync.pushForceDroppedUnlanded', { sections: unlandedGuard.hard.join(', ') }));
```

</details>

#### 缺口

- 未做联合回执的人因对照
  **影响**：不能据此声称降低误共享
  **进一步探讨**：设计混有假密钥与同尺寸异文件的对照，记录操作结果和错误接受率
- 未运行固定新版、恢复或同步
  **影响**：新版边界已定位，但实际跨主机行为与成本未知
  **进一步探讨**：用合成非敏感样本及受控远端对照盘面、归属和回执

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
