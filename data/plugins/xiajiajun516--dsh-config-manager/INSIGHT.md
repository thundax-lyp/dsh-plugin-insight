# DSH Config Manager

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[cf199c1](https://github.com/xiajiajun516/dsh-config-manager/tree/cf199c1cab729e6df6f05e88e499804a3eda2370)

<!-- BEGIN META -->
[![GitHub ★ 413](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=413&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/xiajiajun516/dsh-config-manager) [![npm 30d 29,232](https://img.shields.io/static/v1?label=npm+30d&message=29%2C232&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-config-manager) [![最新发布 2026-11-22](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-22&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-config-manager)
<!-- END META -->

> **功能**：为 DSH 提供配置与会话备份、迁移、回滚及跨设备同步，并支持从其他助手导入会话。

> **亮点**：将跨机对账、文件和会话迁移纳入同一回读流程，对被扣下的分区可用远端副本保留，并为可用分区记录实际落地。[Q01](#research-q01) [Q03](#research-q03)

> **主要限制**：无摘要报告可能同时显示结构未变及内容未知。路径过滤仅能阻止已识别的敏感形态，远端索引失败也不必然阻止后续推送。[Q01](#research-q01) [Q03](#research-q03)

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

> **用途**：适合更换开发设备、迁移 DSH 或从其它助手导入非敏感历史的用户。合格结果是目标可用并有逐项回读。

手工复制明确的配置和项目原件，分别导出历史并用摘要与实际运行状态核对。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 审查与对比 | 看迁移范围及结构和内容变化 | 缺摘要时不能确认内容一致 |
| 配置和第三方会话迁移 | 按声明和适配器导入 | 需权限与兼容来源，保留独立备份 |
| 跨设备同步 | 选择分区并回查落地 | 远端不全及附件支持按实际渠道验证 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH profile 与可写目标服务 | 宿主启动与恢复 | 读、备份并修改目标分区 | 先用只读审查或离线备份 |
| 可读源、匹配格式及临时空间 | Trae 或大包 | 识别并解析源材料 | 按具体错误拒绝或回退人工 |
| 可核远端及必要密码 | 联机按需 | 快照跨设备持久化 | 不能确认则保持离线 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 1 | 用户在两端和临时目录准备合成副本 | 记录范围、缺口和摘要 |
| 2 | 用户阅读导入确认并先验本地 | 分区、附件及实际目标可回读 |
| 3 | 用户比对失败回滚再考虑同步 | 远端缺口不允许盲推 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 独立副本、临时盘与本地运行 | 审查路径、敏感字段、声明范围 | 环境占用时长未知 |
| 持续 | 远端与网络、可选加密 | 回查未落地和字节摘要 | 流量未核 |
| 失败恢复 | 同时保存比较两端及快照 | 看回执、手动恢复并复测 | 部分写入和取消需实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 对账 | 区别分类及内容未知 | 两端比较是否覆盖全部数据 |
| 恢复与同步 | 快照、分区结算及最新可读远端副本 | 实际恢复质量及异常耗时 |

> **思考**：无摘要报告可能同时显示结构未变及内容未知。路径过滤仅能阻止已识别的敏感形态，远端索引失败也不必然阻止后续推送。[Q01](#research-q01) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：将跨机对账、文件和会话迁移纳入同一回读流程，对被扣下的分区可用远端副本保留，并为可用分区记录实际落地。[Q01](#research-q01) [Q03](#research-q03)

稳定分区身份与路径白名单分开，导入分析不替代写入时重新核对。同步先记应用状态，基线从实际本地导出重新建立。[Q01](#research-q01) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

无摘要报告可能同时显示结构未变及内容未知。路径过滤仅能阻止已识别的敏感形态，远端索引失败也不必然阻止后续推送。[Q01](#research-q01) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先对照本地少量不含机密的材料和目标快照，再测试附件及失败回滚。远端读取有疑问时保持离线。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

当前源码确认分区审核、大条目流式导入及远端状态分支；真实环境迁移和大包资源开销未测。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、src/cli/index.ts、src/cli/audit-compare.ts、src/adapters/plugin-data.ts、src/foreign/trae-sqlcipher.ts、src/core/analyzer-integrity.ts、src/sync/sync-engine.ts、src/sync/push-precheck.ts、src/index.ts、src/client/index.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码覆盖代表性的 Trae、审查、插件数据、大包读入与同步结算。未核其它所有格式及远端后端的实际行为。
- 下一步：用同尺寸异内容、假凭据、附件缺失、远端不可读及某分区失败组成对照。[Q04](#research-q04)

**分析版本**

- **仓库**：[xiajiajun516/dsh-config-manager](https://github.com/xiajiajun516/dsh-config-manager)
- **版本号**：0.13.0（[固定提交 cf199c1](https://github.com/xiajiajun516/dsh-config-manager/tree/cf199c1cab729e6df6f05e88e499804a3eda2370)）
- **版本日期**：2026-12-03（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

并列文件阻止、内容未知、目标已校验及远端沿用证据，可能减少将部分落地当作完成的误判。[Q04](#research-q04)

用同尺寸异内容、假凭据、附件缺失、远端不可读及某分区失败组成对照。[Q04](#research-q04)

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 221 | 35240 | — | — | 884398 |
| .mjs | source | 41 | 3624 | 2870 | 539 | — |
| .js | source | 2 | 16 | 16 | 0 | — |
| .mjs | test | 5 | 455 | 400 | 13 | — |
| .ts | test | 619 | 173174 | 139740 | 19036 | — |
| .ts | source | 552 | 180822 | 118470 | 51990 | — |
| .tsx | source | 88 | 27788 | 20944 | 6406 | — |
| .md | example | 26 | 181 | — | — | 2065 |
| .md | test | 1 | 379 | — | — | 6214 |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-03），可前往 [GitHub Issues](https://github.com/xiajiajun516/dsh-config-manager/issues) 查看。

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

#### 证据与依据

**依据 1 · 源码核查**：[src/cli/index.ts:985-991](https://github.com/xiajiajun516/dsh-config-manager/blob/cf199c1cab729e6df6f05e88e499804a3eda2370/src/cli/index.ts#L985-L991)

命令实际路由。

```text
  // verify / backup 全程只读或只写导出目录：不碰 $DSH_HOME 配置、不需要环境锁
  if (options.command === 'verify') {
    return runVerify(options, io, env);
  }
  // audit：只读体检 / 报告对比（除 --out），不需要环境锁 —— 与 verify/backup 一样在锁之前分派
  if (options.command === 'audit') return runAuditCommand(options, io, env);
  if (options.command === 'backup') {
```

**依据 2 · 源码核查**：[src/cli/audit-compare.ts:130-169](https://github.com/xiajiajun516/dsh-config-manager/blob/cf199c1cab729e6df6f05e88e499804a3eda2370/src/cli/audit-compare.ts#L130-L169)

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

**依据 3 · 源码核查**：[src/adapters/plugin-data.ts:598-607](https://github.com/xiajiajun516/dsh-config-manager/blob/cf199c1cab729e6df6f05e88e499804a3eda2370/src/adapters/plugin-data.ts#L598-L607)

声明稳定 ID 映射到选择单元。

<details>
<summary>查看原文（10行）</summary>

```text
  protected override unitIdOf(relativePath: string): string {
    const entries = this.scope.getStore()?.entries ?? areasForSection(this.builtin, this.id);
    const decoded = splitRootRef(relativePath);
    if (decoded === null) return normalizePath(relativePath);
    const hit = areaOfPath(entries, decoded.root, decoded.rel);
    if (hit === null) return relativePath;
    // 声明方给了稳定 id 就用它（目录改名不换单元身份）；否则回退到根 + 相对路径
    const id = hit.area.areaId !== undefined ? 'id:' + hit.area.areaId : areaKey(hit.area.root, hit.area.relPath);
    return id === null ? relativePath : id;
  }
```

</details>

**依据 4 · 源码核查**：[src/adapters/plugin-data.ts:734-755](https://github.com/xiajiajun516/dsh-config-manager/blob/cf199c1cab729e6df6f05e88e499804a3eda2370/src/adapters/plugin-data.ts#L734-L755)

分析重查路径、权限与实际收录范围。

<details>
<summary>查看原文（22行）</summary>

```text
        const decoded = splitRootRef(ref);
        if (decoded === null) {
          out.push(fail(engineMsg('adapter.pluginDataPathNotAllowed', { path: ref })));
          continue;
        }
        const facade = this.facadeOf(target, decoded.root);
        // 旧宿主没有系统 home 门面：osHome 目标一律拒绝并说明（dshHome 走 ctx.fs，不受影响）
        if (facade === undefined) {
          out.push(fail(engineMsg('adapter.pluginDataNoOsHome')));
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

**依据 5 · 源码核查**：[src/adapters/plugin-data.ts:847-861](https://github.com/xiajiajun516/dsh-config-manager/blob/cf199c1cab729e6df6f05e88e499804a3eda2370/src/adapters/plugin-data.ts#L847-L861)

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

#### 缺口

- 缺通过不同设备的实际覆盖对照
  **影响**：无法确认声明范围完整或可迁移
  **进一步探讨**：选带稳定 ID、路径变化和普通文件内模拟凭据的示例，核双端报告与归档原件

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 旧助手历史与大备份会留下哪些临时落地，在失败时如何判断？

**研究主题**：依赖、兼容与流程、功能与机制、效果与总成本

#### 完整回答

旧稿的 Trae 读库风险仍适用。源码先区分明文与需转换的库，只为后者创建临时目录和明文副本，交 SQLite 只读解析，错误返回诊断并关闭 DB，最终删除临时目录但吞掉删除失败。由此可以支持导入端存在尝试清理的路径，不支持“从不留下”或跨版本任意源格式可读。只在隔离本地环境用有权读取的非敏感样本对照来源和导入结果。

面向大配置包，新分析器对划到外置存储的条目按流写临时文件，并记录实际字节数和 SHA-256，内存对象用空 data 和索引代替正文。其他必须驻留的条目仍原地或收集为 Buffer，且不是所有 ZIP 后端都能提供相同的文件落地路径。开销由内存部分转到磁盘，空间不足和本地权限会影响运行；项目发布说明的性能数字属于作者材料，源码不能独立支持峰值和实际清理成功率。保留源备份、解包核摘要、回读真实目标，是替代直接信赖导入成功提示的方法。

#### 证据与依据

**依据 1 · 源码核查**：[src/foreign/trae-sqlcipher.ts:525-552](https://github.com/xiajiajun516/dsh-config-manager/blob/cf199c1cab729e6df6f05e88e499804a3eda2370/src/foreign/trae-sqlcipher.ts#L525-L552)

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

**依据 2 · 源码核查**：[src/core/analyzer-integrity.ts:369-390](https://github.com/xiajiajun516/dsh-config-manager/blob/cf199c1cab729e6df6f05e88e499804a3eda2370/src/core/analyzer-integrity.ts#L369-L390)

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

**依据 3 · 源码核查**：[src/core/analyzer-integrity.ts:391-409](https://github.com/xiajiajun516/dsh-config-manager/blob/cf199c1cab729e6df6f05e88e499804a3eda2370/src/core/analyzer-integrity.ts#L391-L409)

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

#### 缺口

- 缺临时盘故障、加密来源与大包极限的运行证据
  **影响**：无法判断失败后的残留数据和基准时长
  **进一步探讨**：以非敏感样本对照正确与错误输入、临时盘满、取消和清理失败

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 部分落地、远端阻塞和附件条件会如何影响同步结果？

**研究主题**：功能与机制、缺陷与关键质疑

#### 完整回答

合并先建目标快照，再写明将执行哪些分区，失败会保留可用于下轮判断的盘面信息。选择整体回滚时，执行失败后回滚并报告 rollbackFull，只有被证明完整才清除本轮写入标记；关闭时按实际执行结果结算哪些分区已落地，部分落地及回读不全不前移完整基线。由于干净分区与扣下分区可不同，下一步要分别验收。

推送先判断本机状态能否读取，再尝试取得远端索引。列表失败仍可能仅附警告并继续到下一守卫，历史盲推风险未由新增保留逻辑全面消除。对被扣下或导出失败的分区，若可获得最新远端副本，流程尝试用其填回待上传负载，保留逻辑也可能拒绝上传。强制路径的决策另行指出；销毁或覆盖任何不清楚的最新副本都应留到确定范围后。同步把显式会话范围派生到伴随附件，用实际 adapter 实现，附件与远端传输是否存在要分别查。独立密钥导出仅在加密且有密码时可选，这不令所有其它分区的值都自动剥离。

#### 证据与依据

**依据 1 · 源码核查**：[src/sync/sync-engine.ts:2002-2028](https://github.com/xiajiajun516/dsh-config-manager/blob/cf199c1cab729e6df6f05e88e499804a3eda2370/src/sync/sync-engine.ts#L2002-L2028)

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

**依据 2 · 源码核查**：[src/sync/sync-engine.ts:2044-2058](https://github.com/xiajiajun516/dsh-config-manager/blob/cf199c1cab729e6df6f05e88e499804a3eda2370/src/sync/sync-engine.ts#L2044-L2058)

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

**依据 3 · 源码核查**：[src/sync/sync-engine.ts:884-911](https://github.com/xiajiajun516/dsh-config-manager/blob/cf199c1cab729e6df6f05e88e499804a3eda2370/src/sync/sync-engine.ts#L884-L911)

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

**依据 4 · 源码核查**：[src/sync/push-precheck.ts:46-56](https://github.com/xiajiajun516/dsh-config-manager/blob/cf199c1cab729e6df6f05e88e499804a3eda2370/src/sync/push-precheck.ts#L46-L56)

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

**依据 5 · 源码核查**：[src/sync/sync-engine.ts:980-1000](https://github.com/xiajiajun516/dsh-config-manager/blob/cf199c1cab729e6df6f05e88e499804a3eda2370/src/sync/sync-engine.ts#L980-L1000)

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

**依据 6 · 源码核查**：[src/sync/sync-engine.ts:739-753](https://github.com/xiajiajun516/dsh-config-manager/blob/cf199c1cab729e6df6f05e88e499804a3eda2370/src/sync/sync-engine.ts#L739-L753)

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

#### 缺口

- 未用双机并发、缺附件及失败分区做真实回读
  **影响**：不能承诺各传输后端和启停方式行为一致
  **进一步探讨**：模拟其中一分区写入失败和远端索引读取失败，观察上传实际成员及本地基线

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么验收顺序适合换机，哪些回执值得进一步改进？

**研究主题**：采用判断、新假设与验证

#### 完整回答

先选合成的本地环境副本，在两端跑只读对账，逐条区分结构未变和摘要确实一致。导出少量普通配置、特定会话和附件，仍须查看包内正文与关键值，导入后对照有效配置和会话/附件可访问性。回滚以前要保留独立原件，重点验证目标快照与恢复后的实际盘面。确认本地通过后才考虑远端；发现未落地状态没有可信解释、实际附件无法打开，或索引不明时仍触发上传，应停止同步改为离线保留并逐文件恢复。

可以在预览和结果中并列每分区的“按规则阻止文件”“内容尚未检查”“目标已按摘要核对”和“继承远端副本”证据。现有比较与推送分支各记录一部分，下一步可对同一失败场景比较带或不带联合回执时用户是否能发现误迁和错误上传。若没有明显降低误判或审阅成本高于手工核证，放弃这项设计。

#### 证据与依据

**依据 1 · 源码核查**：[src/cli/audit-compare.ts:139-169](https://github.com/xiajiajun516/dsh-config-manager/blob/cf199c1cab729e6df6f05e88e499804a3eda2370/src/cli/audit-compare.ts#L139-L169)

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

**依据 2 · 源码核查**：[src/adapters/plugin-data.ts:580-588](https://github.com/xiajiajun516/dsh-config-manager/blob/cf199c1cab729e6df6f05e88e499804a3eda2370/src/adapters/plugin-data.ts#L580-L588)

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

**依据 3 · 源码核查**：[src/sync/sync-engine.ts:980-989](https://github.com/xiajiajun516/dsh-config-manager/blob/cf199c1cab729e6df6f05e88e499804a3eda2370/src/sync/sync-engine.ts#L980-L989)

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

#### 缺口

- 未做联合回执的人因对照
  **影响**：不能据此声称降低误共享
  **进一步探讨**：设计混有假密钥与同尺寸异文件的对照，记录操作结果和错误接受率

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
