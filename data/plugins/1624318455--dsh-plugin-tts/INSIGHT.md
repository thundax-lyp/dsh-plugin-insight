# dsh-plugin-tts

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[fc3687f](https://github.com/1624318455/dsh-plugin-tts/tree/fc3687f70304e406e2fc4e7892bf2e56a1a90c89)

<!-- BEGIN META -->
[![GitHub ★ 66](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=66&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/1624318455/dsh-plugin-tts) [![npm 30d 13,226](https://img.shields.io/static/v1?label=npm+30d&message=13%2C226&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@memef1f1y/dsh-plugin-tts) [![最新发布 2026-11-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@memef1f1y/dsh-plugin-tts)
<!-- END META -->

> **功能**：为 DSH Web 消息和选区提供朗读，支持多个本地与在线引擎、长文分段播放和配置面板。

> **亮点**：[Q01](#research-q01) 和 [Q02](#research-q02) 表明，同一对话可选择文本并持续按段播放，不必复制到另一工具。

> **主要限制**：[Q02](#research-q02) 和 [Q03](#research-q03) 表明，朗读可靠性、文本去向与后端状态必须按实际引擎和输出确认。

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
  - [Q01 · 连续读 DSH 回复比系统朗读增加什么？](#detail-section-11)
  - [Q02 · 长文本在宿主和浏览器怎样保持顺序？](#detail-section-12)
  - [Q03 · 切换后端为何会改变配置、数据和恢复成本？](#detail-section-13)
  - [Q04 · 如何把试听成功与长期值得使用区分开？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要用耳听复核公开 DSH 回复的操作者，可以从同一会话启动朗读。

系统朗读和单一引擎足以覆盖部分任务，尤其是无意配置额外服务时。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 消息朗读 | 在会话内阅读回复 | 浏览器音频可用 |
| 分段播放 | 续读长回复 | 可能跳过失败段 |
| 选择引擎 | 接入已配置语音服务 | 确认文本及音频去向 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Web 和适用 Node | 是 | Host 路由和浏览器 slots | 使用系统朗读 |
| 语音服务 | 是，依所选后端 | 处理会话文本 | 停用或更换 |
| 本机模型 | 本地后端时 | 本地合成 | 核对是否已准备 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 操作者选普通合成声和公开样例 | 确认流向 |
| 试听 | 测试短段与长段 | 核对顺序 |
| 退出 | 停止播放并返回文本 | 验证无后续音频 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 本机设备或远端服务 | 了解引擎 | 不量化价格 |
| 持续 | 请求、模型和音频缓存 | 核对失序 | 实际开销未知 |
| 失败恢复 | 重新合成或磁盘维护 | 回系统朗读 | 未测时长 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 在会话听取 | 固定客户端有手动入口 | 任务完成改善 |
| 分段播放 | 宿主按索引交付 | 实际设备连贯性 |
| 配置后端 | 支持切换和诊断接线 | 外部可靠性 |

> **思考**：[Q02](#research-q02) 和 [Q03](#research-q03) 表明，朗读可靠性、文本去向与后端状态必须按实际引擎和输出确认。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 和 [Q02](#research-q02) 表明，同一对话可选择文本并持续按段播放，不必复制到另一工具。

宿主按分段索引交付，浏览器以代次作废过期请求，可分别追踪。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 和 [Q03](#research-q03) 表明，朗读可靠性、文本去向与后端状态必须按实际引擎和输出确认。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先用普通音色和公开短文本试播放。若顺序不符、不能停播或文本去向不明确，使用系统朗读。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持宿主语音路由、分段交付与 Web 界面；无跨设备播放实测。

- 已检查：作者 README、包清单、源码路径 README.md、package.json、cordis.patch.yml、lib/client.js、lib/index.mjs、CHANGELOG.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定提交源码，未运行真实服务、音色样本或第三方请求。
- 下一步：分别核对首段、后续段、停止和资源释放。

**分析版本**

- **仓库**：[1624318455/dsh-plugin-tts](https://github.com/1624318455/dsh-plugin-tts)
- **版本号**：0.11.0（[固定提交 fc3687f](https://github.com/1624318455/dsh-plugin-tts/tree/fc3687f70304e406e2fc4e7892bf2e56a1a90c89)）
- **版本日期**：2026-11-28（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 提议用音频段终态和客户端代次作为可观察的回执，检验是否可减少空等和重复播放。

分别核对首段、后续段、停止和资源释放。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 24 | 4972 | — | — | 71951 |
| .js | source | 1 | 13935 | 10481 | 3501 | — |
| .mjs | source | 3 | 7551 | 6592 | 839 | — |
| .mjs | test | 24 | 7249 | 5972 | 958 | — |
| .md | test | 1 | 49 | — | — | 835 |

</details>

**活跃度**

[![Issue 未关闭 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=3&color=737b86&logo=github)](https://github.com/1624318455/dsh-plugin-tts/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 6](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=6&color=737b86&logo=github)](https://github.com/1624318455/dsh-plugin-tts/issues?q=is%3Aissue+created%3A2026-11-04T03%3A19%3A25.364Z..2026-12-04T03%3A19%3A25.364Z) [![近30天关闭 6](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=6&color=737b86&logo=github)](https://github.com/1624318455/dsh-plugin-tts/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-04T03%3A19%3A25.364Z..2026-12-04T03%3A19%3A25.364Z)



统计日期：2026-12-04。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：已在 DSH Web 的用户如何核对朗读顺序、后端去向与实际退出？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 连续读 DSH 回复比系统朗读增加什么？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

经常以耳听复核 DSH 输出的操作者，可在同一界面对某条回复或选区发起朗读，结束时能停播并返回原对话。系统朗读可覆盖文本，无需新增服务；插件的增量在宿主会话中的设置、消息 UI 和多个合成后端，而不是音质或识别能力。源代码只看该版本的发起与失败分支，合格任务要求一条公开长回复按原序播放并能停下来。选用本地模型的条件随引擎变化，尚不能以 README 音色表推断效果。

#### 证据与依据

**依据 1 · 源码核查**：[lib/client.js:6950-6969](https://github.com/1624318455/dsh-plugin-tts/blob/fc3687f70304e406e2fc4e7892bf2e56a1a90c89/lib/client.js#L6950-L6969)

对选中文本实际发起手动朗读，某些失败给 Edge 用户退路。

<details>
<summary>查看原文（20行）</summary>

```text
              // anchored node, so follow re-finds it by text, not by reference.
              try {
                const bt = ((best.innerText || best.textContent) || "").trim().replace(/\s+/g, " ");
                shared.readingMsgKey = { head: bt.slice(0, 40), len: bt.length };
              } catch (e) {}
            }
          } catch (e) {}
          speakText(target, "manual", msg => {
            // In RVC/Index/Cloud mode offer one-click "read with Edge instead" —
            // always available, independent of the opt-in auto-fallback toggle.
            const action =
              shared.provider === "rvc" || shared.provider === "index-tts2" || shared.provider === "cosyvoice" || shared.provider === "breeze-tts2" || shared.provider === "google-cloud-tts" || shared.provider === "gpt-sovits"
                ? {
                    label: t("toast.useEdge"),
                    onClick: () =>
                      speakText(target, "manual", null, { provider: "edge-tts", sessionId }),
                  }
                : null;
            showToast(t("synthFail") + msg, "error", action);
          }, { sessionId });
```

</details>

**依据 2 · 源码核查**：[package.json:48-63](https://github.com/1624318455/dsh-plugin-tts/blob/fc3687f70304e406e2fc4e7892bf2e56a1a90c89/package.json#L48-L63)

客户端依赖 DSH Web slots，并声明宿主组合。

<details>
<summary>查看原文（16行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "inject": [
        "@deepseek-ai/dsh-client-ui-slots"
      ]
    }
  },
  "peerDependencies": {
    "@deepseek-ai/cordis": "^4.0.1",
    "@deepseek-ai/dsh-web": ">=0.1.0-rc.6",
    "react": "^18.2.0"
  },
```

</details>

#### 缺口

- 无与系统朗读的同任务比较
  **影响**：不能量化人工操作节约
  **进一步探讨**：用一条相同长回复和选区分别记录操作、次序与停止

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 长文本在宿主和浏览器怎样保持顺序？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

浏览器把文本和选定引擎交给宿主 speak 路由，由宿主分段合成。相邻分段有自己的作业发件索引，只有各段决议时才向客户端交付其位置或失败；浏览器则在异步动作前取得当前播放代次，避免旧链路选中同一播放器。加载首个音频不等于剩余分段成功，失败的段落可能跳过并提示。停止需要验证播放器实际静音、无后续段继续以及后端有时间回收，不能把请求取消推断成任意外部服务必然停止。宿主还订阅审批事件供语音提醒，不参与审批裁决。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.mjs:4603-4617](https://github.com/1624318455/dsh-plugin-tts/blob/fc3687f70304e406e2fc4e7892bf2e56a1a90c89/lib/index.mjs#L4603-L4617)

宿主订阅会话事件并有简化降级。

<details>
<summary>查看原文（15行）</summary>

```text
export function apply(ctx) {
  const webServer = ctx.get('webServer');
  if (!webServer) return;

  // Approval voice alerts: subscribe to the session/event firehose (the
  // sandbox exposes ctx.on; feature-detect so the smoke fake-ctx still works).
  if (typeof ctx.on === 'function') {
    ctx.effect(
      () =>
        ctx.on('session/event', (_session, event) => {
          try {
            ingestSessionEvent(event);
          } catch (e) { /* observer failures are logged-and-contained by design */ }
        }),
      'dsh-plugin-tts: session events (approval alerts)',
```

</details>

**依据 2 · 源码核查**：[lib/index.mjs:4733-4773](https://github.com/1624318455/dsh-plugin-tts/blob/fc3687f70304e406e2fc4e7892bf2e56a1a90c89/lib/index.mjs#L4733-L4773)

宿主按作业索引响应与进入下一段。

<details>
<summary>查看原文（41行）</summary>

```text
  // Never synthesizes serveIdx+1 before serveIdx resolves, so the client —
  // which fills queue[want] in request order — always gets parts in order.
  async function nextJobChunk(jobId) {
    const job = jobs.get(jobId);
    if (!job) return { done: true, gone: true };
    if (job.done) return { done: true };
    const idx = job.serveIdx;
    if (idx >= job.parts.length) {
      job.finishedAt = job.finishedAt || Date.now();
      noteJobDone(job, 'drained');
      return { done: true };
    }
    const known = job.urls[idx];
    if (typeof known === 'string' || known === false) {
      job.serveIdx++;
      const more = job.serveIdx < job.parts.length;
      if (!more) {
        job.finishedAt = job.finishedAt || Date.now();
        noteJobDone(job, 'drained');
      }
      if (known === false) {
        return { skipped: idx + 1, error: job.skipErrors ? job.skipErrors[idx] || '' : '', more, index: idx };
      }
      return { url: known, more, index: idx };
    }
    const r = await synthChunkAt(job, idx);
    if (!jobs.get(jobId) || job.done) return { done: true };
    // synthChunkAt stored urls[idx]; serve it now (skip entries included).
    if (job.serveIdx !== idx) {
      // A cancel/retry moved the cursor while we awaited; re-enter once.
      return nextJobChunk(jobId);
    }
    job.serveIdx++;
    const more = job.serveIdx < job.parts.length;
    if (!more) {
      job.finishedAt = job.finishedAt || Date.now();
      noteJobDone(job, 'drained');
    }
    if (r && r.url) return { url: r.url, more, index: idx };
    if (r && r.skipped) return { skipped: idx + 1, error: r.error || '', more, index: idx };
    return { done: true };
```

</details>

**依据 3 · 源码核查**：[lib/client.js:3751-3777](https://github.com/1624318455/dsh-plugin-tts/blob/fc3687f70304e406e2fc4e7892bf2e56a1a90c89/lib/client.js#L3751-L3777)

浏览器制订独立代次以确认当前播放。

<details>
<summary>查看原文（27行）</summary>

```text
      // schedules the sources back-to-back on the sample clock
      // (start(prevEnd) — sample-accurate, gapless by construction). The server
      // already trims per-chunk edge silence; decoding stays 2 buffers ahead so
      // the chain never falls behind.
      async function playChunks(jobId, initialUrls, total, token, onError) {
        // Capture the generation SYNCHRONOUSLY at entry: anything below may
        // await (ctx.resume), during which stopSpeaking()+speakText can bump
        // playSeq. Capturing after the await would adopt the NEW utterance's
        // generation and blind the seq guard below (stale chain overlapping
        // the fresh one on long chunked reads).
        const mySeq = shared.playSeq || 0;
        const stale = () => token !== shared.speakToken || shared.playSeq !== mySeq;
        const AC = window.AudioContext || window.webkitAudioContext;
        if (!AC) return playChunksAudio(jobId, initialUrls, total, token, onError);
        if (stale()) return;
        let ctx = shared.audioCtx;
        if (!ctx) {
          try {
            ctx = shared.audioCtx = new AC();
          } catch (e) {
            return playChunksAudio(jobId, initialUrls, total, token, onError);
          }
        }
        if (stale()) return;
        // Resume unconditionally, not only when state already reads
        // "suspended": an idle-release suspend() may still be in flight, in
        // which case state is still "running" and skipping the resume would let
```

</details>

#### 缺口

- 没有听取样例、暂停与跨会话设备实测
  **影响**：不能证实所有后端按序和取消
  **进一步探讨**：用同一公开长文本模拟第二段失败、暂停及切会话

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 切换后端为何会改变配置、数据和恢复成本？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、效果与总成本

#### 完整回答

当前包集成多类本地或远端后端。面板试播可明确指定所选引擎，fresh 的试听路径用于避免听到旧缓存；个别本机后端的服务目录和权重状态需独立核对。作者变更记录显示增加 Breeze 拓展及可配对语音样例、文字稿库和本机服务启动，但不能据此假设模型已安装、会自动回收或所有样例都可合法使用。面板由扫描候选填入具体引擎的配置，也会改客户端所选 Provider；实际服务可用性应再确认。首次投入包含本地服务、模型、磁盘及音频权限；持续投入含可选外网端点及软件维护，现金与人工时间均未测。涉及公共环境时，只使用普通合成声处理公开文字，且根据实际选择明确文本会不会送到远端，不将本地 UI 误视为离线。

#### 证据与依据

**依据 1 · 源码核查**：[lib/client.js:3629-3655](https://github.com/1624318455/dsh-plugin-tts/blob/fc3687f70304e406e2fc4e7892bf2e56a1a90c89/lib/client.js#L3629-L3655)

前端有显式 provider、fresh 或共享配置。

<details>
<summary>查看原文（27行）</summary>

```text
      async function rpcSpeak(text, voice, provider, opts) {
        // `provider` defaults to the active provider; an explicit override is
        // used by the RVC->Edge fallback (auto or one-click) so a failed RVC
        // read can be re-synthesized with plain Edge TTS without flipping the
        // persisted provider. `fresh` lets the settings preview bypass the
        // short-text URL cache so a just-changed setting is actually heard.
        const useProvider = provider || shared.provider;
        const payload = { text, voice, provider: useProvider };
        if (opts && opts.fresh) payload.fresh = true;
        const pct = v =>
          v === 0 ? "default" : (v > 0 ? "+" : "") + v + "%";
        if (useProvider === "rvc") {
          const r = shared.rvc;
          const custom = Object.assign({}, r, {
            baseRate: pct(r.baseRate),
            basePitch: pct(r.basePitch),
            baseVolume: pct(r.baseVolume),
          });
          payload.custom = custom;
        } else if (useProvider === "index-tts2") {
          // Index-TTS2: timbre comes from the reference audio (shared.index.voice);
          // the `voice` slot is only a fallback when nothing is chosen yet.
          // cleanText: the global "read raw Markdown symbols" switch wins — the
          // engine must not strip the symbols the user explicitly asked to hear,
          // so engine-side cleaning is force-disabled in raw mode.
          payload.custom = Object.assign({}, shared.index, {
            voice: shared.index.voice || voice,
```

</details>

**依据 2 · 源码核查**：[lib/client.js:7307-7350](https://github.com/1624318455/dsh-plugin-tts/blob/fc3687f70304e406e2fc4e7892bf2e56a1a90c89/lib/client.js#L7307-L7350)

扫描发现按引擎改变服务及目录配置。

<details>
<summary>查看原文（44行）</summary>

```text
              const url = defaults[cand.provider];
              if (url) {
                if (cand.provider === "index-tts2") {
                  shared.index.baseUrl = url;
                  pushHostIndex({ baseUrl: url });
                } else if (cand.provider === "cosyvoice") {
                  shared.cosy.baseUrl = url;
                  pushHostCosy({ baseUrl: url });
                } else if (cand.provider === "gpt-sovits") {
                  shared.gsv.baseUrl = url;
                  pushHostGsv({ baseUrl: url });
                } else if (cand.provider === "breeze-tts-2") {
                  shared.breeze.baseUrl = url;
                  pushHostBreeze({ baseUrl: url });
                }
                applied = true;
              }
            }
            // Standard layout: a discovered Index/Cosy install implies the
            // conventional voice folder next to it. Only fills an empty field —
            // never overrides a directory the user already chose.
            {
              const root = cand.paths && (cand.paths.dir || cand.paths.root || "");
              if (root && (cand.provider === "index-tts2" || cand.provider === "cosyvoice")) {
                const suffix = cand.provider === "index-tts2" ? "/api/ckyp" : "/prompts";
                const dir = String(root).replace(/[\\/]+$/, "") + suffix;
                const key = cand.provider === "index-tts2" ? "index" : "cosy";
                if (!shared[key].voicesDir) {
                  shared[key].voicesDir = dir;
                  if (cand.provider === "index-tts2") pushHostIndex({ voicesDir: dir });
                  else pushHostCosy({ voicesDir: dir });
                }
              }
              if (root && cand.provider === "gpt-sovits" && !shared.gsv.modelDir) {
                shared.gsv.modelDir = String(root);
                pushHostGsv({ modelDir: String(root) });
              }
              if (cand.provider === "breeze-tts-2" && cand.meta && cand.meta.modelDir) {
                shared.breeze.modelDir = String(cand.meta.modelDir);
                pushHostBreeze({ modelDir: String(cand.meta.modelDir) });
              }
            }
            if (cand.provider === "google-cloud-tts") {
              if (cand.meta && cand.meta.projectId) {
```

</details>

**依据 3 · 作者声明**：[CHANGELOG.md:11-16](https://github.com/1624318455/dsh-plugin-tts/blob/fc3687f70304e406e2fc4e7892bf2e56a1a90c89/CHANGELOG.md#L11-L16)

作者对新后端、声音资产及诊断变更的说明。

```text
- **Breeze 参考音频库**：设置页可选本机参考音频目录（扫描 / 上传 / 切换最近路径），服务地址与目录写入 Host 配置文件，文字稿、声音描述、CFG、种子留在浏览器。
- **成对音色库（音频 + 文字稿）**：需要同时提供参考音频和文字稿的引擎（Breeze 克隆、CosyVoice 提示克隆）现在把配对直接做进音频下拉（GSV 形态）：每项显示 `缺文本` 或语言，选中即同时填入音频与文字稿，修改文字稿自动写回；文件多时可搜索文件名。条目存 Host 配置 `voicePairs`（绝对路径 + 文字稿），Breeze / CosyVoice 共用。新的 `tests/voice-pairs.mjs` 覆盖保存 / 去重 / 校验 / 删除与跨引擎接线。
- **诊断与测试**：一键诊断新增 `breeze-server`（`/health` 在线 / 模型加载中）与 `breeze-ref`（参考音频目录）两项；新增 `tests/breeze-contract.mjs`（WAV 头、配置、路由与客户端接线断言）。文档新增 `docs/BREEZE-GUIDE.md`。
- **文字稿输入框 2–3 行自适应**：原先多行 textarea 被统一输入框的 `height:32px` 压成一行。现在参考音频文字稿（Breeze / CosyVoice）与「声音描述」默认显示两行，输入变长时最多长到三行，之后内部滚动；根据行高、内边距和边框计算，不依赖固定 DOM 高度。
- **Index-TTS2 高级参数补全**：把一直按默认值发送、但面板看不到的 6 个参数补进「高级参数」：Top-K、启用采样（do_sample）、Beam 数量、长度惩罚、重复惩罚、最大音频 token；重置与「已改动项」计数一并覆盖。
- **Breeze 本机服务启动 + 模型扫描**：Breeze 复用统一的服务启动面板（命令 / 工作目录 / 端口，默认 7860），新增「模型目录」用于生成启动命令；模型扫描新增 Breeze 代码目录（`breeze_infer/api.py`）与检查点（`config.json` + `audio_tokenizer` + 权重）识别，扫描结果可一键填入模型目录并生成 `<python> -m breeze_infer.api "<模型目录>" --host 127.0.0.1 --port 7860`；端口扫描新增 7860 的 `/health` 探测。
```

**依据 4 · 作者声明**：[README.md:345-351](https://github.com/1624318455/dsh-plugin-tts/blob/fc3687f70304e406e2fc4e7892bf2e56a1a90c89/README.md#L345-L351)

作者说明硬件与本地或远端处理范围。

```text
  Index-TTS2 / CosyVoice / GPT-SoVITS run on CPU; Apple Silicon MPS or an NVIDIA
  GPU (Windows, needs the CUDA torch build) just makes them faster.
- **Privacy?** RVC / Index-TTS2 / Breeze TTS 2 / CosyVoice / GPT-SoVITS convert
  locally — audio never leaves the machine. Edge TTS and Cloud TTS send the text
  to their online endpoints for synthesis.
- **Intel Macs?** The macOS build is arm64 (M1–M5); Intel would need a separate
  x86_64 build.
```

#### 缺口

- 未对服务选项逐一运行、也未测模型费用
  **影响**：不能保证关闭界面即销毁服务，也不能估算价格
  **进一步探讨**：仅在授权的普通语音条件下检查服务边界、断网、缓存与资源

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何把试听成功与长期值得使用区分开？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

已有 DSH Web profile、频繁用耳听的人可以在独立环境用一个已知声线试听短消息及长消息。比较系统朗读和插件，分别记录首音、顺序、跳过提示、关闭后机器是否仍忙，出现乱序、音量过高或外部路由不符合预期时回到系统朗读。假设每次为音频段保留预期序号、来源后端、终态和本地代次，可让用户确认是在等待、只丢一段还是整条取消。若明确状态不能降低误重放与等待，或引入更多负担，则应保留现有轻量显示。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.mjs:4733-4770](https://github.com/1624318455/dsh-plugin-tts/blob/fc3687f70304e406e2fc4e7892bf2e56a1a90c89/lib/index.mjs#L4733-L4770)

发件索引与段落失败可独立观察。

<details>
<summary>查看原文（38行）</summary>

```text
  // Never synthesizes serveIdx+1 before serveIdx resolves, so the client —
  // which fills queue[want] in request order — always gets parts in order.
  async function nextJobChunk(jobId) {
    const job = jobs.get(jobId);
    if (!job) return { done: true, gone: true };
    if (job.done) return { done: true };
    const idx = job.serveIdx;
    if (idx >= job.parts.length) {
      job.finishedAt = job.finishedAt || Date.now();
      noteJobDone(job, 'drained');
      return { done: true };
    }
    const known = job.urls[idx];
    if (typeof known === 'string' || known === false) {
      job.serveIdx++;
      const more = job.serveIdx < job.parts.length;
      if (!more) {
        job.finishedAt = job.finishedAt || Date.now();
        noteJobDone(job, 'drained');
      }
      if (known === false) {
        return { skipped: idx + 1, error: job.skipErrors ? job.skipErrors[idx] || '' : '', more, index: idx };
      }
      return { url: known, more, index: idx };
    }
    const r = await synthChunkAt(job, idx);
    if (!jobs.get(jobId) || job.done) return { done: true };
    // synthChunkAt stored urls[idx]; serve it now (skip entries included).
    if (job.serveIdx !== idx) {
      // A cancel/retry moved the cursor while we awaited; re-enter once.
      return nextJobChunk(jobId);
    }
    job.serveIdx++;
    const more = job.serveIdx < job.parts.length;
    if (!more) {
      job.finishedAt = job.finishedAt || Date.now();
      noteJobDone(job, 'drained');
    }
```

</details>

**依据 2 · 源码核查**：[lib/client.js:3693-3725](https://github.com/1624318455/dsh-plugin-tts/blob/fc3687f70304e406e2fc4e7892bf2e56a1a90c89/lib/client.js#L3693-L3725)

浏览器对部分远端路径设定等待边界。

<details>
<summary>查看原文（33行）</summary>

```text
        // Edge-only backstop: the Host caps an Edge synthesis at 45s, so abort
        // above that instead of hanging forever on a blackholed endpoint.
        // Other providers (rvc/index/cosy/cloud) can legitimately take minutes
        // on first model load — never abort those here.
        const edgeOnly = useProvider === "edge-tts";
        const ctrl = edgeOnly ? new AbortController() : null;
        const timer = edgeOnly
          ? setTimeout(() => { try { ctrl.abort(); } catch (e) {} }, 55000)
          : null;
        const t0 = Date.now();
        const logSpeak = (ok, error, extra) => logDiag(Object.assign({
          kind: "speak",
          provider: useProvider,
          voice,
          textLen: String(text).length,
          ms: Date.now() - t0,
          ok: !!ok,
          error: String(error || "").slice(0, 200),
        }, extra || {}));
        try {
          const response = await fetch("/dsh-tts-api/speak", {
            method: "POST",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify(payload),
            ...(edgeOnly ? { signal: ctrl.signal } : {}),
          });
          const result = await response.json();
          logSpeak(!(result && result.error), result && result.error, { cached: !!(result && result.cached) });
          return result;
        } catch (e) {
          if (edgeOnly && e && e.name === "AbortError") {
            logSpeak(false, "abort-timeout-55s");
            throw new Error(t("err.synthTimeout"));
```

</details>

#### 缺口

- 缺少端到端质量和时延对照
  **影响**：仅能指引受控试用
  **进一步探讨**：固定设备和公开文本记录有效播放及人工切换次数

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
