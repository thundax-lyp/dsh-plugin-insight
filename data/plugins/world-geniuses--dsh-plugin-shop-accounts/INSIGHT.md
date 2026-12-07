# 店铺账号管理

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)

源码版本：[de7cd39](https://github.com/world-geniuses/dsh-plugin-shop-accounts/tree/de7cd395627270facb1bcaab3e813a84464012cb)

<!-- BEGIN META -->
[![GitHub ★ 40](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=40&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/world-geniuses/dsh-plugin-shop-accounts) [![npm 30d 1,069](https://img.shields.io/static/v1?label=npm+30d&message=1%2C069&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-shop-accounts) [![最新发布 2026-11-12](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-12&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-shop-accounts)
<!-- END META -->

> **功能**：管理本地店铺档案，按经营域与日期检查报表缺口，并将取得的日报归档供查询。

> **亮点**：[Q01](#research-q01) 以店铺、经营域和日期维护可回读的补采范围。

> **主要限制**：[Q02](#research-q02) 写入覆盖和指标合格是两个判据，报告失败时须回看来源。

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
  - [Q01 · 运营日报从店铺档案怎样得到待收集日期？](#detail-section-11)
  - [Q02 · 覆盖和实际取得的指标怎样独立核实？](#detail-section-12)
  - [Q03 · 部署承担哪些浏览器与本地存储责任？](#detail-section-13)
  - [Q04 · 怎样决定从手动日报切换到店铺采集？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已有授权卖家后台的运营日报。

运营人员每天使用卖家网站逐店导出经营数据，手工维护表格和日期台账。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 日报台账 | 查看覆盖与导入 | 需保留原表验证 |
| 排程 | 在宿主检查时间 | 需要授权且自行处理登录 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| 兼容 DSH 与本地浏览器 | 必要 | 界面和卖家工作区 | 继续手动导出 |
| 卖家报表授权 | 必要 | 经营数据读取 | 不要开启日报 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 限定范围 | 运营确认授权与日期 | 单店可回查 |
| 验收 | 对照人工导出核对数字 | 失败保留人工数据 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 初次 | 宿主和浏览器环境 | 核对授权与平台 | 平台变动未知 |
| 持续 | 本地文件与排程资源 | 复查差异和异常 | 实测节省未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 补采定位 | 按域查覆盖缺口 | 现场采集准确性 |

> **思考**：[Q02](#research-q02) 写入覆盖和指标合格是两个判据，报告失败时须回看来源。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 以店铺、经营域和日期维护可回读的补采范围。

[Q02](#research-q02) 合法空结果与遗漏数据需要明确区分。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 写入覆盖和指标合格是两个判据，报告失败时须回看来源。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 用单店单日报和手工导出核对字段、覆盖、错误。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码证实本地档案、补采计划与回写记录，平台实时兼容未验证。

- 已检查：作者 README、包清单、源码路径 README.md、cordis.patch.yml、lib/datastore.mjs、lib/index.js、lib/vault.mjs、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包的本地报表归档、覆盖台账和密钥依赖。使用经授权的卖家报表场景，未连接账号、浏览器或平台。
- 下一步：从台账和最终经营工作簿独立复核，不以单一状态验收。

**分析版本**

- **仓库**：[world-geniuses/dsh-plugin-shop-accounts](https://github.com/world-geniuses/dsh-plugin-shop-accounts)
- **版本号**：0.21.5（[固定提交 de7cd39](https://github.com/world-geniuses/dsh-plugin-shop-accounts/tree/de7cd395627270facb1bcaab3e813a84464012cb)）
- **版本日期**：2026-12-03（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 验证在工作簿并列展示覆盖与来源能否减少重复导出。

从台账和最终经营工作簿独立复核，不以单一状态验收。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 3 | 3041 | — | — | 64601 |
| .mjs | source | 62 | 17443 | 13612 | 3064 | — |
| .js | source | 2 | 2638 | 2215 | 306 | — |
| .mjs | test | 86 | 17166 | 14048 | 1449 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/world-geniuses/dsh-plugin-shop-accounts/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/world-geniuses/dsh-plugin-shop-accounts/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)

暂未获取：近30天关闭。

统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：已授权的运营人员怎样从本地已登录卖家工作区取得经营日报，并查清哪些日期已覆盖？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 运营日报从店铺档案怎样得到待收集日期？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

一个店铺由本地档案表示。该店按日期查询某经营域时，台账先规范化日期并筛出未覆盖区间；已覆盖的日期不会列作必要采集。作者描述采集工作簿按店和日期归档，方便下游只读使用。与每晨手工下载相比，界面和台账帮助运营知道补哪天哪类报表。常规任务限于已授权的卖家经营数据。

#### 证据与依据

**依据 1 · 源码核查**：[lib/datastore.mjs:390-416](https://github.com/world-geniuses/dsh-plugin-shop-accounts/blob/de7cd395627270facb1bcaab3e813a84464012cb/lib/datastore.mjs#L390-L416)

按本地店铺和经营域计划覆盖缺口。

<details>
<summary>查看原文（27行）</summary>

```text
export function planCollection({ accountId, platform = '', domains, start, end } = {}) {
  const id = requireAccountId(accountId);
  const win = normalizeWindow(start, end);
  let list = Array.isArray(domains) && domains.length ? domains.map((d) => String(d || '').trim()) : COLLECTION_DOMAINS.slice();
  list = [...new Set(list)];
  const bad = list.filter((d) => !isKnownDomain(d));
  if (bad.length) throw new Error(`未知采集域：${bad.join('、')}`);

  const targets = [];
  for (const domain of list) {
    const missing = coverageGaps(id, domain, fmtDay(win.start), fmtDay(win.end));
    if (!missing.length) continue;
    const missingDays = missing.reduce((n, r) => n + daySpan(parseDay(r.start), parseDay(r.end)), 0);
    targets.push({
      domain,
      label: COLLECTION_LABELS[domain] || domain,
      // domain_id 固定形状 `<platform>-scheduler-<域>`，同一个 skill 在哪都用同一套 id
      domainId: collectDomainId(platform, domain),
      missing,
      missingDays,
    });
  }
  return {
    status: targets.length ? 'COLLECTION_REQUIRED' : 'NO_COLLECTION_REQUIRED',
    requested: { start: fmtDay(win.start), end: fmtDay(win.end), days: win.days, domains: list },
    awaitCollect: targets,
  };
```

</details>

**依据 2 · 作者声明**：[README.md:75-77](https://github.com/world-geniuses/dsh-plugin-shop-accounts/blob/de7cd395627270facb1bcaab3e813a84464012cb/README.md#L75-L77)

作者说明数据层用途。

```text
| 采集域与指标目录 | 内置「平台 → 采集域 → 指标」目录（3045 条指标），建号时勾选采集域，插件按日期区间规划任务 |
| 声明式采集配方 | 采集动作由配方（DSL）描述并编译为操作序列，内置配方覆盖经营总览、流量、交易、收支等常用报表；也可通过 `SHOP_ACCOUNTS_DSL_DIR` 指向外部配方库 |
| 数据层 | 采集结果按店铺落盘为 JSONL，带覆盖台账、导入记录与缺口规划；支持查询、导入、导出 CSV |
```

**依据 3 · 作者声明**：[README.md:88-90](https://github.com/world-geniuses/dsh-plugin-shop-accounts/blob/de7cd395627270facb1bcaab3e813a84464012cb/README.md#L88-L90)

作者说明店铺日工作簿。

```text
| 拼多多 | `pdd_shop_overview`、`pdd_ads_goods_report`（商品级推广花费）、`pdd_activity_records`（活动报名记录） |

每次采集按域生成一份成品工作簿（`采集数据_<时间>_<店名>.xlsx`），同一店铺同一天的多次采集会并进同一本。工作簿是只读的交付物：配套插件 [dsh-plugin-shop-dashboard](https://github.com/monagisa/dsh-plugin-shop-dashboard) 直接读它出经营看板，不重复采集、不写回数据。
```

#### 缺口

- 未实测卖家后台。
  **影响**：不能确认字段统一和下载稳定性。
  **进一步探讨**：比对本人授权的手工经营导出与台账。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 覆盖和实际取得的指标怎样独立核实？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

导入把指标记录、覆盖范围、重复与拒绝计数分开。合法空结果有业务意义，实际指标写入和覆盖均需回读验证。如果平台改版、文件缺失、采集超时或出现拒绝记录，应将日报视为待复核，避免把失败或未知解释为零。使用一次手工导出确认日期和常用经营字段。

#### 证据与依据

**依据 1 · 源码核查**：[lib/datastore.mjs:421-429](https://github.com/world-geniuses/dsh-plugin-shop-accounts/blob/de7cd395627270facb1bcaab3e813a84464012cb/lib/datastore.mjs#L421-L429)

声明允许空记录和独立覆盖时间窗。

```text
/**
 * 导入采集结果。
 * @param {object} opts
 * @param {string} opts.accountId
 * @param {string} opts.platform
 * @param {string} opts.domain       采集域（白名单内）
 * @param {Array}  opts.items        记录数组；**允许为空**（合法空结果 == 那天确实没数据）
 * @param {string} [opts.coverageStart] 本次已采范围（含头），与 coverageEnd 成对
 * @param {string} [opts.coverageEnd]
```

**依据 2 · 源码核查**：[lib/datastore.mjs:465-507](https://github.com/world-geniuses/dsh-plugin-shop-accounts/blob/de7cd395627270facb1bcaab3e813a84464012cb/lib/datastore.mjs#L465-L507)

实现校验、去重、独立覆盖及导入回执。

<details>
<summary>查看原文（43行）</summary>

```text
    } catch (err) {
      rejected.push({ index: i, reason: String((err && err.message) || err) });
      continue;
    }
    if (index.set.has(rec.hash)) { duplicates += 1; continue; }
    index.set.add(rec.hash);
    lines.push(JSON.stringify(rec));
  }

  if (lines.length) appendRecords(id, lines);
  const coverageRanges = win ? recordCoverage(id, {
    domain, start: fmtDay(win.start), end: fmtDay(win.end), by, importId: batchId,
  }) : null;

  // 全被拒、又没有覆盖区间：什么都别记，直接报错（别让调用方以为自己采成功了）
  if (!lines.length && !win && rejected.length) {
    return {
      ok: false,
      error: `所有记录都没通过校验（${rejected.length} 条），也没有给出覆盖区间`,
      imported: 0, duplicates, rejected, coverageRecorded: false, batchId,
    };
  }

  const batch = {
    id: batchId,
    at: now,
    domain,
    imported: lines.length,
    duplicates,
    rejected: rejected.length,
    coverage: win ? { start: fmtDay(win.start), end: fmtDay(win.end) } : null,
    by: String(by || 'agent').slice(0, 80),
    note: String(note || '').slice(0, 300),
  };
  appendImportLog(id, batch);
  return {
    ok: true,
    batchId,
    imported: lines.length,
    duplicates,
    rejected,
    coverageRecorded: Boolean(win),
    coverage: coverageRanges,
```

</details>

#### 缺口

- 未验证部分导入、崩溃后的台账对齐。
  **影响**：覆盖标记无法证明报表全部有效。
  **进一步探讨**：用合成日报制造缺字段与空集合并人工回读。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 部署承担哪些浏览器与本地存储责任？

**研究主题**：依赖、兼容与流程、效果与总成本

#### 完整回答

需要 DSH webServer，开户应由授权人使用合规的真实会话。配置允许定时检查，但页面变化和登录过期仍需要运营人员处理。密码库写入依赖系统密钥，密钥不可用时拒绝写入；不要把账号信息放进模型提示或外部共享。作者说明 Windows 与 macOS 有各自系统密钥后端，初次部署应验证本地安全和可见范围。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:131-160](https://github.com/world-geniuses/dsh-plugin-shop-accounts/blob/de7cd395627270facb1bcaab3e813a84464012cb/lib/index.js#L131-L160)

宿主服务缺失时不挂载，正常部署才启用周期。

<details>
<summary>查看原文（30行）</summary>

```text
export function apply(ctx) {
  const log = makeLog(ctx);
  ensureDir(dataDir());

  // v0.16.0：先把老数据的采集开关并到排期上（幂等，只在需要时写一次）
  try { migrateCollectionSchedule(log); } catch { /* 迁移失败不影响挂载 */ }

  const webServer = ctx.webServer;
  if (!webServer || typeof webServer.register !== 'function') {
    log.warn('宿主没有 webServer 服务，插件未挂载任何路由');
    return () => {};
  }

  const disposeRoute = webServer.register({
    kind: 'prefix',
    path: BASE,
    handler: (req, res) => {
      handleRequest(req, res).catch((err) => {
        try { sendJson(res, 500, { ok: false, error: String(err && err.message ? err.message : err) }); } catch { /* 已经回过了 */ }
      });
    },
  });

  const disposers = [typeof disposeRoute === 'function' ? disposeRoute : () => {}];

  // 定时检测的"心跳"：每 20 秒看一次排期有没有到点（到位精度远小于一次静默检测的耗时）。
  // 关着排期时空转也只是一次 readConfig，可以忽略；unref 保证它不会拖住宿主退出。
  const schedTimer = setInterval(() => { schedTick(log); }, 20000);
  if (typeof schedTimer.unref === 'function') schedTimer.unref();
  disposers.push(() => clearInterval(schedTimer));
```

</details>

**依据 2 · 源码核查**：[lib/vault.mjs:70-77](https://github.com/world-geniuses/dsh-plugin-shop-accounts/blob/de7cd395627270facb1bcaab3e813a84464012cb/lib/vault.mjs#L70-L77)

缺少主密钥时不保存明文。

```text
function writeVault(vault) {
  const key = sessionKey(dataDir());
  if (!key) throw new Error('VAULT_UNAVAILABLE: 本机 DPAPI 不可用，密码库已禁用（不会退化成明文保存）');
  const payload = { version: 1, updatedAt: new Date().toISOString(), entries: vault.entries || {} };
  const { sealed } = sealJson(payload, key);
  atomicWriteJson(vaultPath(), sealed);
  return payload;
}
```

**依据 3 · 作者声明**：[README.md:104-107](https://github.com/world-geniuses/dsh-plugin-shop-accounts/blob/de7cd395627270facb1bcaab3e813a84464012cb/README.md#L104-L107)

作者声明平台与系统密钥差异。

```text
### 跨平台

Windows 与 macOS 共用同一套代码，平台差异集中在 `lib/platform/`（主密钥保护、浏览器可执行文件探测、按 `--user-data-dir` 匹配进程、终止进程树、在文件管理器中显示、ego 路径）。密钥后端在 Windows 使用 DPAPI，在 macOS 使用登录钥匙串；缺少密钥后端的平台会禁用密码库并给出明确提示，不保存明文。

```

#### 缺口

- 无跨系统安装与本地权限实测。
  **影响**：无法声称真实部署的账户和报表都受到隔离。
  **进一步探讨**：以粗粒度经营样本检查权限和重启后的文件读回。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样决定从手动日报切换到店铺采集？

**研究主题**：采用判断、新假设与验证

#### 完整回答

先限定一个本人管理的店铺和一日经营总览，人工导出保存对照。逐项核对店铺、指标单位、日期、行数和空值，然后测量多次补采、失败和恢复的人工时间。对照不通过或当日账号状态异常则继续人工取数。可验证在工作簿中显示覆盖更新时间和来源，是否减少重复导出。

#### 证据与依据

**依据 1 · 源码核查**：[lib/datastore.mjs:398-415](https://github.com/world-geniuses/dsh-plugin-shop-accounts/blob/de7cd395627270facb1bcaab3e813a84464012cb/lib/datastore.mjs#L398-L415)

可检查域和日期缺口。

<details>
<summary>查看原文（18行）</summary>

```text
  const targets = [];
  for (const domain of list) {
    const missing = coverageGaps(id, domain, fmtDay(win.start), fmtDay(win.end));
    if (!missing.length) continue;
    const missingDays = missing.reduce((n, r) => n + daySpan(parseDay(r.start), parseDay(r.end)), 0);
    targets.push({
      domain,
      label: COLLECTION_LABELS[domain] || domain,
      // domain_id 固定形状 `<platform>-scheduler-<域>`，同一个 skill 在哪都用同一套 id
      domainId: collectDomainId(platform, domain),
      missing,
      missingDays,
    });
  }
  return {
    status: targets.length ? 'COLLECTION_REQUIRED' : 'NO_COLLECTION_REQUIRED',
    requested: { start: fmtDay(win.start), end: fmtDay(win.end), days: win.days, domains: list },
    awaitCollect: targets,
```

</details>

**依据 2 · 源码核查**：[lib/datastore.mjs:488-507](https://github.com/world-geniuses/dsh-plugin-shop-accounts/blob/de7cd395627270facb1bcaab3e813a84464012cb/lib/datastore.mjs#L488-L507)

导入回执可作为对照材料。

<details>
<summary>查看原文（20行）</summary>

```text
  const batch = {
    id: batchId,
    at: now,
    domain,
    imported: lines.length,
    duplicates,
    rejected: rejected.length,
    coverage: win ? { start: fmtDay(win.start), end: fmtDay(win.end) } : null,
    by: String(by || 'agent').slice(0, 80),
    note: String(note || '').slice(0, 300),
  };
  appendImportLog(id, batch);
  return {
    ok: true,
    batchId,
    imported: lines.length,
    duplicates,
    rejected,
    coverageRecorded: Boolean(win),
    coverage: coverageRanges,
```

</details>

#### 缺口

- 没有真实连续多日结果及人时。
  **影响**：采用限于有授权的小范围试验。
  **进一步探讨**：记录真实经营报表差异和应急切换用时。

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)
