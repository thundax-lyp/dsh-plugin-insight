# DSH Infinite Canvas

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[4ca3b12](https://github.com/NINKCH/dsh-infinite_canvas/tree/4ca3b12dccf6c334ee253697437d3526d8199a31)

<!-- BEGIN META -->
[![GitHub ★ 129](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=129&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/NINKCH/dsh-infinite_canvas) [![npm 30d 9,997](https://img.shields.io/static/v1?label=npm+30d&message=9%2C997&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@ninkch/dsh-infinite-canvas) [![最新发布 2026-11-23](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-23&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@ninkch/dsh-infinite-canvas)
<!-- END META -->

> **功能**：组织短剧的剧本、分镜与生成节点，支持独立预算和供应商定义检查。

> **亮点**：[Q01](#research-q01) 在同一画布组织素材生成。

> **主要限制**：[Q02](#research-q02) 预算指纹与实发段是否一致？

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
  - [Q01 · 对短剧作者，工作台整合什么环节？](#detail-section-11)
  - [Q02 · 报价、生成与存储为什么仍须分开核对？](#detail-section-12)
  - [Q03 · 什么时候值得观察，如何保持可退出？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 反复管理多场分镜与素材。

手工文件与外部生成应用切换。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 分镜 | 组织上游素材 | 依宿主和独立文件 |
| 预算 | 估算已知工作 | 不视为实际费用上限 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Host、Web 和工具 | 是 | 挂画布和生成流程 | 回离线编辑 |
| 供应商 | 仅生成需要 | 生成媒体 | 先无付费观察 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 观察 | 用样本检查画布连边 | 可回查来源 |
| 退出 | 恢复原工作流并核状态 | 停止外部执行 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 本机画布与素材 | 核段顺序、预算 | 费用未知 |
| 退出 | 媒体与外部请求 | 核对实际产物 | 未验 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 管理 | 统一画布 | 实际交付提升 |
| 预算 | 有审批记录 | 真实上限 |

> **思考**：[Q02](#research-q02) 预算指纹与实发段是否一致？

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 在同一画布组织素材生成。

依固定入口、供应商定义、预算及执行分别验。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 预算指纹与实发段是否一致？

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 只观察无实际计费素材。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查，付费请求、持久状态和成片未验。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、index.js、package.json、production.js、provider-adapters.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根插件及其明确宿主配置。
- 下一步：仅固定源码静读。

**分析版本**

- **仓库**：[NINKCH/dsh-infinite_canvas](https://github.com/NINKCH/dsh-infinite_canvas)
- **版本号**：0.21.3（[固定提交 4ca3b12](https://github.com/NINKCH/dsh-infinite_canvas/tree/4ca3b12dccf6c334ee253697437d3526d8199a31)）
- **版本日期**：2026-11-23（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 用同一剩余工作清单可能缩小报价偏差。

仅固定源码静读。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 144 | 21728 | — | — | 412166 |
| .js | source | 13 | 44698 | 39345 | 5620 | — |
| .mjs | source | 111 | 24149 | 19807 | 3261 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/NINKCH/dsh-infinite_canvas/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 5](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=5&color=737b86&logo=github)](https://github.com/NINKCH/dsh-infinite_canvas/issues?q=is%3Aissue+created%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z) [![近30天关闭 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=4&color=737b86&logo=github)](https://github.com/NINKCH/dsh-infinite_canvas/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：对照正式旧 04e9fea11127d80ba76c7fb602f9277285d2b751 Q01–Q04 与固定 4ca3b12dccf6c334ee253697437d3526d8199a31，复核新增供应商结构、报价执行分离和退出。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 对短剧作者，工作台整合什么环节？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

短剧作者可将设定、分镜和生成节点集中到画布。新供应商的定义是 JavaScript。预检大小、内容和编码标记后，Host 在限制动态代码生成与同步运行时间的 VM 上下文执行定义，再对导出对象做结构归一。执行或校验异常返回失败；通过仅说明该次定义可读且结构合格，宿主隔离和第三方代码安全仍待独立审查。画布控制和创作语义仍由组件归纳。相比文件夹与生成站点切换，它可关联上下游；校验通过仍不足以证明素材质量、厂商兼容或后期交付。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:28-38](https://github.com/NINKCH/dsh-infinite_canvas/blob/4ca3b12dccf6c334ee253697437d3526d8199a31/package.json#L28-L38)

Host 标准导出及浏览器入口

<details>
<summary>查看原文（11行）</summary>

```text
  "type": "module",
  "icon": "./icon.svg",
  "exports": {
    ".": "./index.js",
    "./client": "./client.js",
    "./package.json": "./package.json",
    "./locale/*.json": "./locale/*.json",
    "./assets/director/*.js": "./assets/director/*.js",
    "./assets/canvas-director/*.js": "./assets/canvas-director/*.js",
    "./skills": "./skills.js"
  },
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:1-10](https://github.com/NINKCH/dsh-infinite_canvas/blob/4ca3b12dccf6c334ee253697437d3526d8199a31/cordis.patch.yml#L1-L10)

真实装配画布与预设

<details>
<summary>查看原文（10行）</summary>

```text
- insert:
    - id: infinite-canvas
      name: '@ninkch/dsh-infinite-canvas'
      config: {}
    - id: preset-media-studio
      name: '@deepseek-ai/dsh-agent-preset'
      config:
        id: media-studio
        name: 媒体创作
        description: 导演第一视角：无限画布（剧本/分镜/生成）+ ArtCraft 家族（剪辑/调色/混音/交付）端到端创作流水线
```

</details>

**依据 3 · 源码核查**：[index.js:5814-5819](https://github.com/NINKCH/dsh-infinite_canvas/blob/4ca3b12dccf6c334ee253697437d3526d8199a31/index.js#L5814-L5819)

工具实际登记

```text
                }
              } catch { /* 默认解析失败 → 原参数路径 */ }
              return stripUndefined(await inner(a, exec));
            };
            toolDisposers.push(ctx.tools.register(def));
          } catch { /* 单个工具失败不阻塞其余 */ }
```

**依据 4 · 源码核查**：[provider-adapters.js:188-204](https://github.com/NINKCH/dsh-infinite_canvas/blob/4ca3b12dccf6c334ee253697437d3526d8199a31/provider-adapters.js#L188-L204)

新增供应商字段验证

<details>
<summary>查看原文（17行）</summary>

```text
export function parseProviderSource(source) {
  const text = String(source == null ? '' : source);
  if (text.length > MAX_SOURCE_BYTES) fail('适配器源码不能超过 1 MB');
  if (!text.trim()) fail('适配器源码不能为空');
  if (/^\uFEFF/.test(text)) fail('适配器源码不能带 BOM');
  const definition = evalDefinition(text);
  return normalizeDefinition(definition, text);
}

export function validateProviderSource(source) {
  try {
    const parsed = parseProviderSource(source);
    return { ok: true, provider: parsed.metadata };
  } catch (e) {
    return { ok: false, error: String((e && e.message) || e) };
  }
}
```

</details>

**依据 5 · 源码核查**：[provider-adapters.js:172-186](https://github.com/NINKCH/dsh-infinite_canvas/blob/4ca3b12dccf6c334ee253697437d3526d8199a31/provider-adapters.js#L172-L186)

执行定义先于结构归一，VM 同步约束

<details>
<summary>查看原文（15行）</summary>

```text
function evalDefinition(source, extraGlobals) {
  const module = { exports: {} };
  const sandbox = {
    module, exports: module.exports,
    Buffer, atob, btoa, URL, URLSearchParams, TextEncoder, TextDecoder, Blob,
    AbortController, AbortSignal, crypto: webcrypto,
    setTimeout, clearTimeout, console,
    ...(extraGlobals || {}),
  };
  sandbox.globalThis = sandbox;
  const context = vm.createContext(sandbox, { codeGeneration: { strings: false, wasm: false } });
  const code = String(source || '').replace(/^\uFEFF/, '').replace(/\bexport\s+default\s+/, 'module.exports = ');
  vm.runInContext('"use strict";\n' + code, context, { timeout: 1500, filename: 'provider-adapter.js' });
  return module.exports;
}
```

</details>

#### 缺口

- 无真实生成与人工成片验收
  **影响**：不能推断节省重做
  **进一步探讨**：先观察公开无付费样本画布

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 报价、生成与存储为什么仍须分开核对？

**研究主题**：工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

报价将已有视频连边当整场已有产物，执行按段节点处理，遗漏段可以还有外部调用；指纹字段未纳入具体价格。故批准不能单独视为金额上限。持久化还要核 SQLite 与 JSON、媒体和宿主会话路径，独立代理生成可能出站。真实计费和恢复不能由当前代码推出。

#### 证据与依据

**依据 1 · 源码核查**：[production.js:256-293](https://github.com/NINKCH/dsh-infinite_canvas/blob/4ca3b12dccf6c334ee253697437d3526d8199a31/production.js#L256-L293)

报价以场连边和统计计算

<details>
<summary>查看原文（38行）</summary>

```text
    const scenes = sbs.map((n, i) => {
      const shots = n.data.shots || [];
      const secs = shots.reduce((a, s) => a + (Number(s && s.duration) || 0), 0);
      totalSeconds += secs;
      const hasVideo = videoNodes.some((v) => (doc.edges || []).some((e) => e.fromNode === n.id && e.toNode === v.id));
      const maxSeconds = Number(n.data.targetDuration) || 15;
      // 已有视频的表不产生新调用；待生成的表按切段算法数段（与客户端 expandStoryboard 同式同默认）
      let calls = 0;
      let refImages = 0;
      if (!hasVideo) {
        const plan = planShotSegments(shots, { maxSeconds });
        // 客户端兜底同款（L13884）：切段结果为空但表里有镜头时，客户端会整表按一段生成——估算按 1 次算
        calls = plan.segments.length ? plan.segments.length : 1;
        // T8 参考图行项：该场缺失参考资产的实体数（跨场共享只计一次）
        for (const ent of collectShotEntities(shots)) {
          if (claimed.has(ent.key)) continue;
          claimed.add(ent.key);
          if (!hasRefAssetName(assetNames, ent.kind, ent.name)) refImages++;
        }
      }
      refImagesTotal += refImages;
      return {
        scene: i + 1,
        storyboardId: n.id,
        name: String((n.data && n.data.label) || n.id),
        shots: shots.length,
        seconds: Math.round(secs * 10) / 10,
        hasVideo,
        maxSeconds,
        videoCalls: calls,
        refImages,
      };
    });
    const videoCalls = scenes.reduce((a, s) => a + s.videoCalls, 0);
    const price = Number(unitPricePerSecond);
    // 指纹吃切段结果与每场上限：段数/上限变了 → 旧批准自动失效 → 用户重新复核预算（预期行为，无兼容垫片）
    // T8：参考图行项一并进指纹——缺失实体集合变了（设定集/资产中途变化）同样要求重新复核
    const payload = { pid, cid: keyOf(cid), scenes: scenes.map((s) => [s.storyboardId, s.shots, s.seconds, s.videoCalls, s.maxSeconds, s.refImages]), pending: videoCalls, refImages: refImagesTotal };
```

</details>

**依据 2 · 源码核查**：[index.js:4717-4731](https://github.com/NINKCH/dsh-infinite_canvas/blob/4ca3b12dccf6c334ee253697437d3526d8199a31/index.js#L4717-L4731)

预算校验与执行入口

<details>
<summary>查看原文（15行）</summary>

```text
     *  0.20.2 T9（#9）：可选 scenes 选场执行——传入 1-based 场号数组时只跑选中场（boards[i] 场号 = i+1，
     * 与 quote scenes 序号一致）：未选中场零视频节点、实体收集也不跑（连参考图都不生成）；finalcut 仍连
     * 「最后一个完成的段节点」（本次执行范围内的）。批准令牌与指纹零改动：入口照旧按全量预算校验，
     * scenes 只是执行过滤器——不传 scenes 时行为逐字节不变。 */
    async function autoPaid(pid, cid, scenes) {
      const cfg = readIcConfig();
      const price = Number(cfg.production && cfg.production.videoUnitPricePerSecond);
      const ap = PROD.approvalOf(pid, cid, price);
      if (!ap || !ap.valid) return { ok: false, error: '没有有效的付费批准：先用 canvas_auto_budget 生成预算单，用户批准后重试' };
      const run = AUTO_RUNS.get(runKeyOf(pid, cid));
      if (!run || run.status !== 'done') return { ok: false, error: '免费段尚未完成（没有分镜与预算）' };
      if (run.paid === 'running') return { ok: false, error: '付费段已在运行' };
      run.paid = 'running';
      run.paidAbort = false;
      run.paidLog = [{ at: Date.now(), text: '付费段启动（已批准预算 ' + ap.quoteId + '）' }];
```

</details>

**依据 3 · 源码核查**：[index.js:4843-4866](https://github.com/NINKCH/dsh-infinite_canvas/blob/4ca3b12dccf6c334ee253697437d3526d8199a31/index.js#L4843-L4866)

按缺段建视频节点

<details>
<summary>查看原文（24行）</summary>

```text
            for (let k = 0; k < segCount; k++) {
              if (run.paidAbort) { abortNow(); return; }
              const seg = segs[k];
              const label = segLabelOf(k);
              if (boardVideos.some((v) => String((v.data && v.data.label) || '') === label)) continue;
              // G3 一表一视频的逃生舱只给「同场第 2 段起 / 续跑补建缺段」用；quote 引用用户批准过的预算单号（审计可查），
              // 绝不伪造用户原话。首段不传 override：G2 不过的场在这里照旧硬失败（分镜带病不下场）。
              const needOverride = boardVideos.length > 0 || k > 0;
              const segDuration = Math.max(1, Math.round(Number(seg.duration) || 0));
              const v = canvasCreateNode({ projectId: pid, canvasId: cid, type: 'video', name: label, connectFrom: sb.id, duration: segDuration,
                ...(needOverride ? { override: { by: 'user-explicit', quote: '付费段按预算切段执行（批准单 ' + ap.quoteId + '）：' + label } } : {}) });
              if (v && v.ok === false) throw new Error('[' + v.gate + '] ' + v.error);
              // ② 镜头区间元数据：prompt 通道（白名单内、画布可见；分镜表不在上游时它就是生成提示词）
              //    + data 段键（client.js videoSegmentOf/segMeta 消费——上游分镜表在 prompt 口时由它决定只取本段镜头）。
              const shotFrom = Number.isFinite(Number(seg.startIndex)) ? Number(seg.startIndex) : 0;
              const shotTo = Number.isFinite(Number(seg.endIndex)) ? Number(seg.endIndex) : shots.length - 1;
              canvasUpdateNode({ projectId: pid, canvasId: cid, nodeId: v.nodeId, patch: { prompt: '【本段 ' + (k + 1) + '/' + segCount + '】本段覆盖分镜第 ' + (shotFrom + 1) + '-' + (shotTo + 1) + ' 镜（共 ' + shots.length + ' 镜），时长约 ' + seg.duration + ' 秒；只生成本段内容，不要越界到其他段的镜头。' } });
              try {
                const d2 = readToolDoc({ projectId: pid, canvasId: cid });
                const n2 = d2.nodes[v.nodeId];
                if (n2) {
                  n2.data = { ...(n2.data || {}), segShotFrom: shotFrom, segShotTo: shotTo, segIndex: k, segCount, needsTailChain: seg.needsTailChain === true, seamRisk: String(seg.seamRisk || 'none') };
                  writeToolDoc({ projectId: pid, canvasId: cid }, d2);
                }
```

</details>

**依据 4 · 源码核查**：[index.js:347-358](https://github.com/NINKCH/dsh-infinite_canvas/blob/4ca3b12dccf6c334ee253697437d3526d8199a31/index.js#L347-L358)

SQLite 不可用时 JSON 回退

<details>
<summary>查看原文（12行）</summary>

```text
// 存储引擎 v2（0.18.0）：SQLite（node:sqlite）+ 项目文件夹落盘
//   <dataRoot>/canvas.db                元数据 + 项目文档 = 唯一事实源
//   <dataRoot>/projects/<项目>/<类型>/   媒体文件（0.18.5 起新上传一律落这里）
//   <dataRoot>/objects/<sha2>/<sha256>  历史 CAS 对象库：**只读保留**
//       ！0.18.0–0.18.4 上传的媒体在这里，删掉老用户的图/视频会 404
//       ！IC-08 已退役写路径：不再有 POST /api/object，新上传不再产生对象
//       ！删资产时仍按引用计数回收（gcObjectIfUnreferenced），避免只增不减
// node:sqlite 需要 Node ≥22.5（DSH 捆绑 Node 24 满足）；不可用时整站回退 v1 JSON 存储。
// ============================================================
const require_ = createRequire(import.meta.url);
const SQLITE = (() => { try { return require_('node:sqlite'); } catch { return null; } })();
let _db = null;       // DatabaseSync 实例（按 dataRoot 缓存）
```

</details>

**依据 5 · 源码核查**：[index.js:5804-5818](https://github.com/NINKCH/dsh-infinite_canvas/blob/4ca3b12dccf6c334ee253697437d3526d8199a31/index.js#L5804-L5818)

会话工具上下文路径

<details>
<summary>查看原文（15行）</summary>

```text
                        locked: true,
                        text: '本会话已绑定画布工作台「' + label + '」，代码级限制：' + what
                          + '。一个会话只允许操作自己绑定的那一张画布；如需操作其他画布/项目，请先在对话输入行的画布选择器里解绑。',
                      });
                    };
                    if (allowProject && a.projectId != null && String(a.projectId) !== wantPid) return deny('禁止跨项目操作');
                    if (allowCanvas && a.canvasId != null && String(a.canvasId) !== wantCid) return deny('禁止跨画布操作（含同项目其他画布与默认画布）');
                    if (allowProject && a.projectId == null && wantPid != null) a.projectId = b.projectId;
                    if (allowCanvas && a.canvasId == null && wantCid != null) a.canvasId = b.canvasId;
                  }
                }
              } catch { /* 默认解析失败 → 原参数路径 */ }
              return stripUndefined(await inner(a, exec));
            };
            toolDisposers.push(ctx.tools.register(def));
```

</details>

#### 缺口

- 没有真实费用、重复请求或持久状态验收
  **影响**：高成本任务须保留人工预算检查
  **进一步探讨**：使用无付费模拟样本对照段缺失、报价及恢复

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 什么时候值得观察，如何保持可退出？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

需要持续管理多场素材的作者先看一套公开样本，不启付费段。相比手工串联应用，画布在同一项目记录分镜和生成关系。发生选段与报价不符、实际素材与画布不一致或工作区边界不明时停用，回原媒体文件和编辑器。

#### 证据与依据

**依据 1 · 源码核查**：[provider-adapters.js:188-204](https://github.com/NINKCH/dsh-infinite_canvas/blob/4ca3b12dccf6c334ee253697437d3526d8199a31/provider-adapters.js#L188-L204)

新增供应商字段验证

<details>
<summary>查看原文（17行）</summary>

```text
export function parseProviderSource(source) {
  const text = String(source == null ? '' : source);
  if (text.length > MAX_SOURCE_BYTES) fail('适配器源码不能超过 1 MB');
  if (!text.trim()) fail('适配器源码不能为空');
  if (/^\uFEFF/.test(text)) fail('适配器源码不能带 BOM');
  const definition = evalDefinition(text);
  return normalizeDefinition(definition, text);
}

export function validateProviderSource(source) {
  try {
    const parsed = parseProviderSource(source);
    return { ok: true, provider: parsed.metadata };
  } catch (e) {
    return { ok: false, error: String((e && e.message) || e) };
  }
}
```

</details>

**依据 2 · 源码核查**：[production.js:256-293](https://github.com/NINKCH/dsh-infinite_canvas/blob/4ca3b12dccf6c334ee253697437d3526d8199a31/production.js#L256-L293)

报价以场连边和统计计算

<details>
<summary>查看原文（38行）</summary>

```text
    const scenes = sbs.map((n, i) => {
      const shots = n.data.shots || [];
      const secs = shots.reduce((a, s) => a + (Number(s && s.duration) || 0), 0);
      totalSeconds += secs;
      const hasVideo = videoNodes.some((v) => (doc.edges || []).some((e) => e.fromNode === n.id && e.toNode === v.id));
      const maxSeconds = Number(n.data.targetDuration) || 15;
      // 已有视频的表不产生新调用；待生成的表按切段算法数段（与客户端 expandStoryboard 同式同默认）
      let calls = 0;
      let refImages = 0;
      if (!hasVideo) {
        const plan = planShotSegments(shots, { maxSeconds });
        // 客户端兜底同款（L13884）：切段结果为空但表里有镜头时，客户端会整表按一段生成——估算按 1 次算
        calls = plan.segments.length ? plan.segments.length : 1;
        // T8 参考图行项：该场缺失参考资产的实体数（跨场共享只计一次）
        for (const ent of collectShotEntities(shots)) {
          if (claimed.has(ent.key)) continue;
          claimed.add(ent.key);
          if (!hasRefAssetName(assetNames, ent.kind, ent.name)) refImages++;
        }
      }
      refImagesTotal += refImages;
      return {
        scene: i + 1,
        storyboardId: n.id,
        name: String((n.data && n.data.label) || n.id),
        shots: shots.length,
        seconds: Math.round(secs * 10) / 10,
        hasVideo,
        maxSeconds,
        videoCalls: calls,
        refImages,
      };
    });
    const videoCalls = scenes.reduce((a, s) => a + s.videoCalls, 0);
    const price = Number(unitPricePerSecond);
    // 指纹吃切段结果与每场上限：段数/上限变了 → 旧批准自动失效 → 用户重新复核预算（预期行为，无兼容垫片）
    // T8：参考图行项一并进指纹——缺失实体集合变了（设定集/资产中途变化）同样要求重新复核
    const payload = { pid, cid: keyOf(cid), scenes: scenes.map((s) => [s.storyboardId, s.shots, s.seconds, s.videoCalls, s.maxSeconds, s.refImages]), pending: videoCalls, refImages: refImagesTotal };
```

</details>

**依据 3 · 源码核查**：[index.js:4717-4731](https://github.com/NINKCH/dsh-infinite_canvas/blob/4ca3b12dccf6c334ee253697437d3526d8199a31/index.js#L4717-L4731)

预算校验与执行入口

<details>
<summary>查看原文（15行）</summary>

```text
     *  0.20.2 T9（#9）：可选 scenes 选场执行——传入 1-based 场号数组时只跑选中场（boards[i] 场号 = i+1，
     * 与 quote scenes 序号一致）：未选中场零视频节点、实体收集也不跑（连参考图都不生成）；finalcut 仍连
     * 「最后一个完成的段节点」（本次执行范围内的）。批准令牌与指纹零改动：入口照旧按全量预算校验，
     * scenes 只是执行过滤器——不传 scenes 时行为逐字节不变。 */
    async function autoPaid(pid, cid, scenes) {
      const cfg = readIcConfig();
      const price = Number(cfg.production && cfg.production.videoUnitPricePerSecond);
      const ap = PROD.approvalOf(pid, cid, price);
      if (!ap || !ap.valid) return { ok: false, error: '没有有效的付费批准：先用 canvas_auto_budget 生成预算单，用户批准后重试' };
      const run = AUTO_RUNS.get(runKeyOf(pid, cid));
      if (!run || run.status !== 'done') return { ok: false, error: '免费段尚未完成（没有分镜与预算）' };
      if (run.paid === 'running') return { ok: false, error: '付费段已在运行' };
      run.paid = 'running';
      run.paidAbort = false;
      run.paidLog = [{ at: Date.now(), text: '付费段启动（已批准预算 ' + ap.quoteId + '）' }];
```

</details>

**依据 4 · 源码核查**：[index.js:4843-4866](https://github.com/NINKCH/dsh-infinite_canvas/blob/4ca3b12dccf6c334ee253697437d3526d8199a31/index.js#L4843-L4866)

按缺段建视频节点

<details>
<summary>查看原文（24行）</summary>

```text
            for (let k = 0; k < segCount; k++) {
              if (run.paidAbort) { abortNow(); return; }
              const seg = segs[k];
              const label = segLabelOf(k);
              if (boardVideos.some((v) => String((v.data && v.data.label) || '') === label)) continue;
              // G3 一表一视频的逃生舱只给「同场第 2 段起 / 续跑补建缺段」用；quote 引用用户批准过的预算单号（审计可查），
              // 绝不伪造用户原话。首段不传 override：G2 不过的场在这里照旧硬失败（分镜带病不下场）。
              const needOverride = boardVideos.length > 0 || k > 0;
              const segDuration = Math.max(1, Math.round(Number(seg.duration) || 0));
              const v = canvasCreateNode({ projectId: pid, canvasId: cid, type: 'video', name: label, connectFrom: sb.id, duration: segDuration,
                ...(needOverride ? { override: { by: 'user-explicit', quote: '付费段按预算切段执行（批准单 ' + ap.quoteId + '）：' + label } } : {}) });
              if (v && v.ok === false) throw new Error('[' + v.gate + '] ' + v.error);
              // ② 镜头区间元数据：prompt 通道（白名单内、画布可见；分镜表不在上游时它就是生成提示词）
              //    + data 段键（client.js videoSegmentOf/segMeta 消费——上游分镜表在 prompt 口时由它决定只取本段镜头）。
              const shotFrom = Number.isFinite(Number(seg.startIndex)) ? Number(seg.startIndex) : 0;
              const shotTo = Number.isFinite(Number(seg.endIndex)) ? Number(seg.endIndex) : shots.length - 1;
              canvasUpdateNode({ projectId: pid, canvasId: cid, nodeId: v.nodeId, patch: { prompt: '【本段 ' + (k + 1) + '/' + segCount + '】本段覆盖分镜第 ' + (shotFrom + 1) + '-' + (shotTo + 1) + ' 镜（共 ' + shots.length + ' 镜），时长约 ' + seg.duration + ' 秒；只生成本段内容，不要越界到其他段的镜头。' } });
              try {
                const d2 = readToolDoc({ projectId: pid, canvasId: cid });
                const n2 = d2.nodes[v.nodeId];
                if (n2) {
                  n2.data = { ...(n2.data || {}), segShotFrom: shotFrom, segShotTo: shotTo, segIndex: k, segCount, needsTailChain: seg.needsTailChain === true, seamRisk: String(seg.seamRisk || 'none') };
                  writeToolDoc({ projectId: pid, canvasId: cid }, d2);
                }
```

</details>

**依据 5 · 源码核查**：[index.js:347-358](https://github.com/NINKCH/dsh-infinite_canvas/blob/4ca3b12dccf6c334ee253697437d3526d8199a31/index.js#L347-L358)

SQLite 不可用时 JSON 回退

<details>
<summary>查看原文（12行）</summary>

```text
// 存储引擎 v2（0.18.0）：SQLite（node:sqlite）+ 项目文件夹落盘
//   <dataRoot>/canvas.db                元数据 + 项目文档 = 唯一事实源
//   <dataRoot>/projects/<项目>/<类型>/   媒体文件（0.18.5 起新上传一律落这里）
//   <dataRoot>/objects/<sha2>/<sha256>  历史 CAS 对象库：**只读保留**
//       ！0.18.0–0.18.4 上传的媒体在这里，删掉老用户的图/视频会 404
//       ！IC-08 已退役写路径：不再有 POST /api/object，新上传不再产生对象
//       ！删资产时仍按引用计数回收（gcObjectIfUnreferenced），避免只增不减
// node:sqlite 需要 Node ≥22.5（DSH 捆绑 Node 24 满足）；不可用时整站回退 v1 JSON 存储。
// ============================================================
const require_ = createRequire(import.meta.url);
const SQLITE = (() => { try { return require_('node:sqlite'); } catch { return null; } })();
let _db = null;       // DatabaseSync 实例（按 dataRoot 缓存）
```

</details>

#### 缺口

- 无实际工作流成本或回收数据
  **影响**：无法判断是否节约预算
  **进一步探讨**：用内置样本走拆场和退出

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
