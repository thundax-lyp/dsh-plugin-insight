# DSH-Spicy

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[c7505df](https://github.com/kingcharleslzy-ai/DSH-Spicy/tree/c7505df04c042eff60e54d035242b3719f46c094)

<!-- BEGIN META -->
[![GitHub ★ 929](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=929&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/kingcharleslzy-ai/DSH-Spicy) [![npm 30d 614](https://img.shields.io/static/v1?label=npm+30d&message=614&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-qwen-studio) [![最新发布 2026-12-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-qwen-studio)
<!-- END META -->

> **功能**：在 DSH 中连接图像、单镜视频和多镜头制作，提供任务回查、素材图库与剪辑审片流程。

> **亮点**：在 DSH 内给图片、短镜和长片各保留任务标识与产物记录，视频同 ID 回查时校验文件，逐镜审片绑定具体素材。[Q01](#research-q01) [Q03](#research-q03) [Q04](#research-q04)

> **主要限制**：本地取消或有完成文件，分别不足以证明远端已停止、会话已收到或母版已审片，应核对对应任务与验收记录。[Q02](#research-q02) [Q04](#research-q04)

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
  - [Q01 · 改名后图片、单镜和长片怎样挂载？](#detail-section-11)
  - [Q02 · 图片任务失败后如何知道是否已经提交？](#detail-section-12)
  - [Q03 · 单镜如何按任务 ID 取回并验证文件？](#detail-section-13)
  - [Q04 · 母版文件与审片通过有何区别？](#detail-section-14)
  - [Q05 · 哪些环境可以试用，成本与退出怎样核对？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已有适配推理后端的 DSH 创作者可提交配图或短镜，通过会话与图库取回同一任务的产物。

手工启停外部引擎时，需要另处回查进度、下载确认并传回会话，多镜头还要人工保存版本与验收记录。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 图片生成 | 会话交付配图 | 可用 Qwen 线路 |
| 单镜取回 | 按任务取回 MP4 | 可用 H3 后端与图库 |
| 长片项目 | 逐镜处理、剪辑和审片 | POSIX＋FFmpeg，实际视听另核 |
| 状态回查 | 核对任务、结果和已保存的媒体 | 本地与远端状态分别核对 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 匹配 DSH 与 Node | 宿主必需 | 工具与附件 | 核对版本和配置 |
| Qwen 推理后端并有权重 | 图像必需 | 执行生成 | 图像任务不能产出 |
| H3 推理与可读写图库 | 单镜必需 | 生成与校验 MP4 | 仅能回查可见任务 |
| POSIX、Python、FFmpeg | 长片需要 | 桥接与剪辑 | 单镜不表示可剪长片 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 操作者确认版本、后端与独立图库 | 受支持的单一路线可用 |
| 提交 | 以非敏感素材创作单张图或短镜 | 取得任务 ID |
| 取回 | 核对实际附件或校验后的 MP4 | 保留同 ID 核对失败 |
| 人审 | 看完整媒体和母版回执 | 技术与内容均合格才交付 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 权重、环境、显存与存储 | 测试账户、图库和安装 | 取决于已有后端 |
| 持续 | 推理、电力、传输与项目盘 | 查图、听检、剪辑审看 | 未测单次时间或费用 |
| 恢复 | 可同时占据后端与工作区 | 原 ID 对账和人工补片 | 取消回执不一定可得 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 图像交付 | 任务 ID、本地 PNG 和附件接线 | 基准画质和耗时 |
| 单镜取回 | 大小与 SHA-256 对账 | 音轨和视听效果 |
| 审片 | 逐镜与母版签记 | 人审是否实际完成 |

> **思考**：本地取消或有完成文件，分别不足以证明远端已停止、会话已收到或母版已审片，应核对对应任务与验收记录。[Q02](#research-q02) [Q04](#research-q04)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：在 DSH 内给图片、短镜和长片各保留任务标识与产物记录，视频同 ID 回查时校验文件，逐镜审片绑定具体素材。[Q01](#research-q01) [Q03](#research-q03) [Q04](#research-q04)

视频下载先校验再替换文件。长片把审片锁在素材与母版哈希上，防止把旧回执套入新产物；图像本地状态与远端终态仍需区分。[Q02](#research-q02) [Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-5"></a>

### 1.4 主要限制

本地取消或有完成文件，分别不足以证明远端已停止、会话已收到或母版已审片，应核对对应任务与验收记录。[Q02](#research-q02) [Q04](#research-q04)

<a id="detail-section-6"></a>

### 1.5 使用建议

仅在已有受支持后端时先做单张配图或短镜，按原 ID 对照两端和实际文件。长片应另做独立视听验证。[Q05](#research-q05)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持实际图像、视频和剪辑接线。媒体质量、显存适配、远端取消与当前宿主运行未独立验证。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、src/index.ts、src/client/index.tsx、CHANGELOG.md、src/tools.ts、src/remote-protocol.ts、src/remote.ts、video/index.js、film/index.js、film/bridge.py、docs/H3-SETUP.md、docs/WINDOWS-LOCAL.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根组件、图像与新增代表性视频链路的源码研究，未运行、部署、审查生成内容或测性能。
- 下一步：在隔离图库以一个短作业核对实际附件、用量和同 ID 的两端状态，另对两镜头母版做人工视听验收。

**分析版本**

- **仓库**：[kingcharleslzy-ai/DSH-Spicy](https://github.com/kingcharleslzy-ai/DSH-Spicy)
- **版本号**：3.1.3（[固定提交 c7505df](https://github.com/kingcharleslzy-ai/DSH-Spicy/tree/c7505df04c042eff60e54d035242b3719f46c094)）
- **版本日期**：2026-11-14（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

按同一任务同时展示后端接收、媒体完整性、附件和审片结果，可能减少重投及误认完成。若短任务对照没有减少误认或人工核对时间，则收益假设不成立。[Q05](#research-q05)

在隔离图库以一个短作业核对实际附件、用量和同 ID 的两端状态，另对两镜头母版做人工视听验收。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 19 | 1605 | — | — | 40051 |
| .mjs | source | 12 | 215 | 206 | 16 | — |
| .js | source | 8 | 912 | 871 | 14 | — |
| .ts | source | 38 | 4692 | 4586 | 69 | — |
| .tsx | source | 13 | 3523 | 3516 | 5 | — |
| .ts | test | 24 | 2225 | 2164 | 32 | — |
| .tsx | test | 2 | 224 | 223 | 1 | — |

</details>

**活跃度**

[![Issue 未关闭 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=4&color=737b86&logo=github)](https://github.com/kingcharleslzy-ai/DSH-Spicy/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=3&color=737b86&logo=github)](https://github.com/kingcharleslzy-ai/DSH-Spicy/issues?q=is%3Aissue+created%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/kingcharleslzy-ai/DSH-Spicy/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：已有受支持后端的 DSH 创作者，用同一包时如何区分图片任务、单镜任务和需要审片的母版交付？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 改名后图片、单镜和长片怎样挂载？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

根包在 DSH 的包名仍是 dsh-qwen-studio，使用同一个补丁行与稳定仓库身份。新版根模块启动图像 worker，注册图像、状态和图库工具，并按当前 profile 已选择的独立视频、长片包决定是否挂载新版的同类模块。旧独立包已选中时仍由旧模块拥有对应工具，避免同名注册；这不是数据迁移已通过的证明。浏览器端注册实际任务进展和结果事件。适合已经在 DSH 里使用可调用模型且手头有对应推理端的创作者，以同一个会话组织配图和取得镜头。和手动切换客户端、下文件再上传相比，宿主内按任务回看让交付有一个关联点；多镜头仍有各自工作记录、剪辑环境和审看责任。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:2-30](https://github.com/kingcharleslzy-ai/DSH-Spicy/blob/c7505df04c042eff60e54d035242b3719f46c094/package.json#L2-L30)

明确保留包名，并输出宿主、客户端与视频/长片子入口。

<details>
<summary>查看原文（29行）</summary>

```text
  "name": "dsh-qwen-studio",
  "version": "3.1.3",
  "description": "完美适配 purge 的 nsfw content creation 插件",
  "type": "module",
  "author": "kingcharleslzy-ai",
  "repository": {
    "type": "git",
    "url": "git+https://github.com/kingcharleslzy-ai/DSH-Spicy.git"
  },
  "bugs": {
    "url": "https://github.com/kingcharleslzy-ai/DSH-Spicy/issues"
  },
  "homepage": "https://github.com/kingcharleslzy-ai/DSH-Spicy#readme",
  "main": "lib/index.js",
  "types": "lib/types/index.d.ts",
  "exports": {
    ".": {
      "types": "./lib/types/index.d.ts",
      "default": "./lib/index.js"
    },
    "./client": {
      "types": "./lib/types/client/index.d.ts",
      "default": "./lib/client.js"
    },
    "./package.json": "./package.json",
    "./video-host": "./video/index.js",
    "./film-host": "./film/index.js",
    "./video-client": "./video/client.js",
    "./locale/*.json": "./locale/*.json"
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:1-4](https://github.com/kingcharleslzy-ai/DSH-Spicy/blob/c7505df04c042eff60e54d035242b3719f46c094/cordis.patch.yml#L1-L4)

DSH 实际挂载根插件包。

```text
- insert:
    - id: qwen-studio
      name: dsh-qwen-studio
      config: {}
```

**依据 3 · 源码核查**：[src/index.ts:39-50](https://github.com/kingcharleslzy-ai/DSH-Spicy/blob/c7505df04c042eff60e54d035242b3719f46c094/src/index.ts#L39-L50)

宿主按已配置的旧独立 bundle 判断分工和注入。

<details>
<summary>查看原文（12行）</summary>

```text
// A selected standalone bundle owns its original tools until the user migrates.
function selectedLegacyBundles() {
  let profile: string;
  try { profile = installedPaths().profile; }
  catch { return { video: false, film: false }; }
  const manifest = JSON.parse(readFileSync(join(profile, "package.json"), "utf8"));
  const selected: string[] = manifest.dsh?.profile?.bundles ?? [];
  return { video: selected.includes("dsh-h3-video"), film: selected.includes("dsh-h3-film-local") };
}
export { Config };
export const name = "qwen-studio";
export const inject = ["webServer", "tools", "attachments"];
```

</details>

**依据 4 · 源码核查**：[src/index.ts:85-103](https://github.com/kingcharleslzy-ai/DSH-Spicy/blob/c7505df04c042eff60e54d035242b3719f46c094/src/index.ts#L85-L103)

真正挂载各模块和技能。

<details>
<summary>查看原文（19行）</summary>

```text
  const legacy = selectedLegacyBundles();
  if (!legacy.video) applyVideo(ctx);
  if (!legacy.film) applyFilm(ctx);
  registerTools(ctx, worker);
  (ctx.inject as unknown as (services: string[], callback: (owner: Context) => void) => void)(["settings"], (owner) => {
    registerConnectionTool(owner, worker, owner.get("settings") as ConnectionSettings);
  });
  (
    ctx.inject as unknown as (
      services: string[],
      callback: (owner: Context) => void,
    ) => void
  )(["skills"], (owner) => {
    const skills = owner.get("skills") as {
      register(skill: object): () => void;
    };
    for (const name of ["qwen-image", "studio-model-setup", "studio-creation", ...(!legacy.video ? ["h3-video"] : []), ...(!legacy.film ? ["h3-long-film"] : [])]) {
      owner.effect(() => skills.register(bundledSkill(name)), name);
    }
```

</details>

**依据 5 · 源码核查**：[src/client/index.tsx:59-69](https://github.com/kingcharleslzy-ai/DSH-Spicy/blob/c7505df04c042eff60e54d035242b3719f46c094/src/client/index.tsx#L59-L69)

浏览器接入实际任务进展和结果。

<details>
<summary>查看原文（11行）</summary>

```text
    const conversation = owner.get("uiConversation") as {
      events: { register(definition: unknown): () => void };
    };
    owner.effect(
      () => conversation.events.register(progressDefinition),
      "image progress",
    );
    owner.effect(
      () => conversation.events.register(resultDefinition),
      "image result",
    );
```

</details>

**依据 6 · 作者声明**：[CHANGELOG.md:20-32](https://github.com/kingcharleslzy-ai/DSH-Spicy/blob/c7505df04c042eff60e54d035242b3719f46c094/CHANGELOG.md#L20-L32)

作者分别说明仓库改名、包名保留与媒体合并。

<details>
<summary>查看原文（13行）</summary>

```text
## 3.0.2 — 2026-11-13

- GitHub 仓库更名为 DSH-Spicy，更新器、安装指南和插件市场使用新地址。3.0.1 及以前的用户可通过新市场索引或 Release 安装包升级。

## 3.0.1 — 2026-11-13

- 插件更名为 DSH-Spicy。DSH 侧栏、插件列表、市场与安装文档使用新名称；安装包仍为 `dsh-qwen-studio`，原安装可直接更新。

## 3.0.0 — 2026-11-13

- 将 Qwen Image 2.1、MiniMax H3 单镜和长片剪辑合为一个创作插件，保留已有任务 ID、连接和作品目录。
- 提供一个图像 / 视频工作区及五项 DSH 技能，覆盖模型安装、图转视频、角色卡、逐镜审片和母版交付。
- 内置独立运行的长片桥接与 H3 节点、权重检查脚本。平台支持及迁移见 AGENTS.md 和 docs/H3-SETUP.md。
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 图片任务失败后如何知道是否已经提交？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

宿主先生成任务 ID，记录工具调用与该 ID，再经 worker 提交。提交异常会记录原因并向用户返回原 ID 和未确认提示，不能直接推断后端没有接受。已开始等待以后，取消对话或本地轮询超时，也仍保留该任务。图像工具只在读到完成态、取出本地 PNG 并通过宿主附件保存后才向会话返回成图，因此远端计算结束与聊天附件可见是两个节点。扩展远端轮询遇到网络中断会以同一 ID 续查，不发送第二份生成。用户取消等待时扩展模式可尝试发远端取消请求；如果请求回执没收到或线路不支持，仍需核查远端。适合在两端按原 ID 对账后，再决定取回结果还是交代失败。

#### 证据与依据

**依据 1 · 源码核查**：[src/tools.ts:79-124](https://github.com/kingcharleslzy-ai/DSH-Spicy/blob/c7505df04c042eff60e54d035242b3719f46c094/src/tools.ts#L79-L124)

记录 ID、请求、等待、读取 PNG 及宿主附件的实际顺序。

<details>
<summary>查看原文（46行）</summary>

```text
      async execute(args, exec) {
        validateGeneration(args);
        const id = newJobId(),
          dir = worker.directory();
        await recordInvocation(
          dir,
          exec.callId,
          args.prompt,
          id,
          undefined,
          exec.agent?.id ?? "",
        );
        try {
          await worker.post("/v1/jobs", generationPayload(args, id), true);
        } catch (error) {
          await recordInvocation(
            dir,
            exec.callId,
            args.prompt,
            id,
            error instanceof Error ? error.message : String(error),
            exec.agent?.id ?? "",
          );
          throw Error(`提交任务 ${id} 未确认：${error instanceof Error ? error.message : String(error)}。先用 qwen_image_status 查询该 ID，勿自动重试或运行脚本。`);
        }
        const started = Date.now();
        while (Date.now() - started < 20 * 60 * 1000) {
          if (exec.signal.aborted)
            throw Error(`等待已取消，任务 ${id} 仍保留；用 qwen_image_status 查询或在图像中取消。`);
          const job = await readJob(dir, id);
          if (job && !active(job)) {
            if (job.status !== "complete")
              throw Error(`任务 ${id}：${job.error ?? job.status}。可用 qwen_image_status 查看，勿自动换脚本或重复提交。`);
            const data = await readFile(await imagePath(dir, id));
            const attachment = await ctx.attachments.saveImage({
              data,
              mediaType: "image/png",
              name: `qwen-${id.slice(0, 8)}.png`,
            });
            return { id, attachment };
          }
          try { await wait(1000, undefined, { signal: exec.signal }); }
          catch { throw Error(`等待已取消，任务 ${id} 仍保留；用 qwen_image_status 查询或在图像中取消。`); }
        }
        throw Error(
          `等待超时，任务 ${id} 仍保留；用 qwen_image_status 查询，不要重复提交或改跑脚本。`,
```

</details>

**依据 2 · 源码核查**：[src/remote-protocol.ts:114-137](https://github.com/kingcharleslzy-ai/DSH-Spicy/blob/c7505df04c042eff60e54d035242b3719f46c094/src/remote-protocol.ts#L114-L137)

先标记可能已接受，轮询重连仍用原 ID，完成前本地先进入保存。

<details>
<summary>查看原文（24行）</summary>

```text
  signal.throwIfAborted();
  accepted(); // Submission may be accepted even if its response is lost.
  await responseJSON(await fetch(base + "/qwen/jobs", { method: "POST", headers, body: JSON.stringify(body), signal, redirect: "error" }));
  const started = Date.now();
  while (true) {
    signal.throwIfAborted();
    let response: Response;
    try {
      response = await fetch(base + "/qwen/jobs/" + job.id, { headers, signal, redirect: "error" });
      if ([502, 503, 504].includes(response.status)) throw Error("Remote temporarily unavailable");
    } catch (error) {
      signal.throwIfAborted();
      await patch({ phase: "连接中断，正在重连；不会重新提交" });
      if (reconnect) await reconnect().catch(() => {});
      await wait(1500, undefined, { signal });
      continue;
    }
    const remote = await responseJSON(response);
    const status = ["queued", "loading", "running", "saving", "cancelling", "complete", "cancelled", "failed"].includes(remote.status) ? remote.status : "running";
    // Publish completion only after the PNG has been saved locally.
    await patch({ status: status === "complete" ? "saving" : status, phase: String(remote.phase || ""), step: Number(remote.step) || 0, sampling_steps: Number(remote.sampling_steps) || job.steps, progress_supported: true, elapsed_seconds: (Date.now() - started) / 1000 });
    if (status === "failed") throw Error(remote.error || "远程生成失败");
    if (status === "cancelled") throw Error("远程任务已取消");
    if (status === "complete") {
```

</details>

**依据 3 · 源码核查**：[src/remote.ts:237-249](https://github.com/kingcharleslzy-ai/DSH-Spicy/blob/c7505df04c042eff60e54d035242b3719f46c094/src/remote.ts#L237-L249)

取消请求与独立的本地终态。

<details>
<summary>查看原文（13行）</summary>

```text
    } catch (e) {
      if (controller.signal.aborted && extended && extendedAccepted) {
        try {
          await fetch(remoteURL(config) + "/qwen/jobs/" + job.id + "/cancel", { method: "POST", headers: headers(config), redirect: "error", signal: AbortSignal.timeout(5000) });
        } catch { /* The local cancellation still records that remote acknowledgement was lost. */ }
      }
      await patch({
        status: controller.signal.aborted ? "cancelled" : "failed",
        error: controller.signal.aborted
          ? extended ? "已停止等待并请求取消远程任务；连接中断时请检查远程状态" : "已停止等待；远程服务可能仍在计算"
          : e instanceof Error
            ? e.message
            : String(e),
```

</details>

#### 缺口

- 同版本远端断开与取消未实际演练
  **影响**：无法从本地状态单独保证停止算力或计费
  **进一步探讨**：在自用低成本测试服务上按任务 ID 对照最终记录

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 单镜如何按任务 ID 取回并验证文件？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

单镜工具有稳定执行身份时从代理及调用 ID 派生任务 ID，否则使用随机 ID，提交后在限定时间内尝试读取。状态工具使用原 ID 独立收取，无需生成新镜头。收取方法先等待后端成功状态，再核字节长度和 SHA-256；同名本地缓存通过校验就复用，否则下载到临时文件、校验并改名，避免把不完整传输当成可播放结果。这个哈希证实客户端取得的是后端这次报告的文件，媒体内容是否符合构图、音轨和许可仍靠用户检查。单镜结果在会话里可以用播放入口回看，独立媒体交接相较手工传输多了完整性回执。

#### 证据与依据

**依据 1 · 源码核查**：[video/index.js:47-71](https://github.com/kingcharleslzy-ai/DSH-Spicy/blob/c7505df04c042eff60e54d035242b3719f46c094/video/index.js#L47-L71)

同 ID 查状态、下载、哈希与大小复核、原子换名。

<details>
<summary>查看原文（25行）</summary>

```text
async function collect(id, signal, waitMs) {
  if (!uuid.test(id)) throw Error('请输入 H3 返回的完整任务 ID。');
  const until = Date.now() + waitMs;
  let result;
  do {
    result = await remote({ op: 'status', id }, signal);
    if (!['running', 'queued'].includes(result.status) || Date.now() >= until) break;
    await sleep(3500, undefined, { signal });
  } while (true);
  if (result.status !== 'complete') return result;
  await mkdir(videos, { recursive: true });
  const path = join(videos, id + '.mp4');
  const verified = bytes => bytes.length === result.bytes && createHash('sha256').update(bytes).digest('hex') === result.sha256;
  const cached = await readFile(path).catch(e => { if (e.code !== 'ENOENT') throw e; });
  if (!cached || !verified(cached)) {
    const data = await remote({ op: 'download', id }, signal);
    if (!verified(data)) throw Error('视频传输校验失败，请用同一任务 ID 重试。');
    const tmp = path + '.' + randomUUID() + '.part';
    try {
      await writeFile(tmp, data, { flag: 'wx', mode: 0o600 });
      await rename(tmp, path);
    } finally { await rm(tmp, { force: true }); }
  }
  const { file, sha256, ...receipt } = result;
  return { ...receipt, path, playback_markdown: '[播放视频](/api/h3-video/video?id='+id+')' };
```

</details>

**依据 2 · 源码核查**：[video/index.js:131-150](https://github.com/kingcharleslzy-ai/DSH-Spicy/blob/c7505df04c042eff60e54d035242b3719f46c094/video/index.js#L131-L150)

生成、查询与释放显存三个工具实际注册。

<details>
<summary>查看原文（20行）</summary>

```text
export function apply(ctx) {
  ctx.inject(['webServer','attachments'], owner => registerStudio(owner, {
    videos, uuid, submitVideo, collect, release: () => remote({op:'release'}),
  }));
  ctx.tools.register(tool('h3_generate_video',
    '用 MiniMax H3 生成一个有声镜头。480p Turbo 预览用 turbo480，768p 质量档用 quality768。duration_seconds 指定 1–15 秒，默认 5 秒。按返回的任务 ID 继续查询，完成后将 playback_markdown 原样写入最终回复。',
    { reference_images:{type:'array',items:{type:'string'},description:'按 <Picture N> 顺序排列的 DSH 图片附件 ID；默认 quality480。'}, prompt: {type:'string'}, duration_seconds: {type:'number',description:'单镜请求时长（秒），1–15，默认 5。'}, preset: {type:'string',enum:presets}, aspect:{type:'string',enum:['landscape','portrait','square']}, steps:{type:'integer',minimum:4,maximum:50,description:'仅质量档可覆盖采样步数。'}, seed: {type:'integer', description:'0 到 2147483647，可复现同档位的随机输入。'} },
    ['prompt'], async (args, exec = {}) => {
      const id = exec.agent?.id && exec.callId ? stableId(exec.agent.id, exec.callId) : randomUUID();
      try {
        await submitVideo(args, id, exec.signal);
        return await collect(id, exec.signal, 65000);
      } catch (err) { throw Error('H3 任务 ' + id + '：' + err.message); }
    }));
  ctx.tools.register(tool('h3_video_status',
    '用生成时返回的 ID 查询同一个任务，完成后校验并取回 MP4。可以在稍后的对话中继续取片。',
    {id:{type:'string'}}, ['id'], ({ id }, exec = {}) => collect(id, exec.signal, 40000)));
  ctx.tools.register(tool('h3_release_gpu',
    '视频处理结束后，释放由本插件启动的空闲工作台，以便 DSH Qwen 生图。外部工作台继续由其原入口管理。',
    {}, [], (_args, exec = {}) => remote({ op:'release' }, exec.signal)));
```

</details>

#### 缺口

- 真实传输延迟、缓存完整性与音轨效果未验收
  **影响**：不能承诺现场时长或所有后端的稳定性
  **进一步探讨**：对同一个短镜头核对前后端文件及本地播放

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 母版文件与审片通过有何区别？

**研究主题**：功能与机制、缺陷与关键质疑、贡献与相对优势

#### 完整回答

长片桥在本地维护项目记录。继续同一项目时，有已知生成任务便取状态，否则交由已挂载的 H3 工具生成；项目 ID 和分镜 take 绑定调用标识，使换会话对接同一镜头有依据。逐镜接受要求当前状态、对应审片令牌和素材与当时的哈希匹配，有技术检查错误的镜头不能直接通过。剪辑得到 MP4 后，仍应观看和听检；终审动作核对当前母版 SHA-256 和技术检查，再保存审片记录。终审字段是流程签记，源码不能证明有人实际看完或主观质量合格。对比手工拼接，这提供了逐镜证据与交接，但新增 Python、剪辑工具和有明确责任人的审片工作。

#### 证据与依据

**依据 1 · 源码核查**：[film/index.js:66-87](https://github.com/kingcharleslzy-ai/DSH-Spicy/blob/c7505df04c042eff60e54d035242b3719f46c094/film/index.js#L66-L87)

继续、状态、旁白、终审、逐镜审查实际绑定。

<details>
<summary>查看原文（22行）</summary>

```text
  register('h3_film_next','继续同一个长片项目，从持久记录逐镜执行。返回当前片段供模型审片，全部通过后剪辑导出完整 MP4。',
    {id:string},['id'],async ({id},exec)=>{
      const next=await local('next',{id},exec.signal);
      if(next.status!=='generate')return present(next);
      const toolName=next.job_id?'h3_video_status':'h3_generate_video';
      const tool=ctx.tools.get(toolName,exec.agent,exec.toolSet);
      if(!tool)throw Error('当前会话需要启用视频工具 '+toolName);
      const args=next.job_id?{id:next.job_id}:next.generation;
      // The H3 tool keys submissions on agent ID and call ID. Both must remain
      // stable when a film is resumed in a different chat or device session.
      const result=await tool.execute(args,{...exec,agent:{id:'h3-film-'+id},callId:next.take});
      return present(await local('receipt',{id,take:next.take,receipt:result},exec.signal));
    });
  register('h3_film_status','查询项目当前状态、审片素材或完整母版，无生成开销。',
    {id:string},['id'],async (args,exec)=>present(await local('status',args,exec.signal)));
  register('h3_film_narration','修改指定分镜的本地配音文案，例如缩短超时旁白。空字符串留白。',
    {id:string,shot_number:integer,narration:string},['id','shot_number','narration'],(args,exec)=>local('narration',args,exec.signal));
  register('h3_film_finish_review','完整观看并听检母版后，按母版 SHA-256 登记最终审片结论。未观看时保留待审状态。',
    {id:string,sha256:string,notes:string},['id','sha256','notes'],async (args,exec)=>present(await local('finish_review',args,exec.signal)));
  register('h3_film_review','记录当前镜头的实际审片结果。reject 时可修订提示词重生成；accept 后继续 h3_film_next。',
    {id:string,review_token:string,decision:{type:'string',enum:['accept','reject']},reason:string,replacement_prompt:string},
    ['id','review_token','decision','reason'],(args,exec)=>local('review',args,exec.signal));
```

</details>

**依据 2 · 源码核查**：[film/bridge.py:470-503](https://github.com/kingcharleslzy-ai/DSH-Spicy/blob/c7505df04c042eff60e54d035242b3719f46c094/film/bridge.py#L470-L503)

旧回执幂等返回、版本校验和技术错误限制。

<details>
<summary>查看原文（34行）</summary>

```text
        elif op == "review":
            token = a["review_token"]
            if token == s.get("last_review_token"):
                return result(s)
            shot, sid, take = assigned(s)
            failed = s["status"] == "shot_failed"
            if failed and a["decision"] == "accept":
                raise ValueError("失败的镜头无法接受")
            if not failed and s["status"] != "review_shot":
                raise ValueError("当前没有待审镜头")
            review = s.get("review", {})
            if token != (take if failed else review["review_token"]):
                raise ValueError("审片版本已变化")
            reason = text(a.get("reason"), "审片依据")
            accept = a["decision"] == "accept"
            if a["decision"] not in ("reject", "accept"):
                raise ValueError("无效审片决定")
            if accept and review["technical_errors"]:
                raise ValueError("该镜技术检查未通过，请重做")
            p = load_video_project(root)
            row = p.shot_map[sid]
            if not failed:
                clip = Path(review["clip_path"])
                if token != take + "-" + sha256_file(clip)[:16]:
                    raise ValueError("素材已变化，请重新生成或审片")
                record_shot_decision(
                    root,
                    run_id=key,
                    shot_id=sid,
                    decision="accepted" if accept else "rejected",
                    source=clip,
                    reason=reason,
                )
            if accept:
```

</details>

**依据 3 · 源码核查**：[film/bridge.py:519-551](https://github.com/kingcharleslzy-ai/DSH-Spicy/blob/c7505df04c042eff60e54d035242b3719f46c094/film/bridge.py#L519-L551)

母版哈希、技术质检和审片记录。

<details>
<summary>查看原文（33行）</summary>

```text
        elif op == "finish_review":
            if s["status"] != "master_ready" or a["sha256"] != s["master"]["sha256"]:
                raise ValueError("请先查看最终版并核对母版哈希")
            if sha256_file(Path(s["master"]["path"])) != a["sha256"]:
                raise ValueError("母版已变化，请重新检查")
            project = load_video_project(root)
            notes = text(a.get("notes"), "终审意见")
            checks = qa_video_project(project)
            if any(
                c.status == "ERROR" and c.name != "agent_final_review" for c in checks
            ):
                raise ValueError("技术质检仍有错误")
            put(
                root / "工程/agent_review.json",
                {
                    "schema_version": 1,
                    "project_id": project.project_id,
                    "status": "approved",
                    "reviewer": "agent",
                    "reviewed_at": datetime.now().isoformat(timespec="seconds"),
                    "notes": notes,
                    "master_sha256": a["sha256"],
                },
            )
            from video_pipeline.qa import agent_review_check

            write_video_report(
                project,
                [c for c in checks if c.name != "agent_final_review"]
                + [agent_review_check(project)],
            )
            write_production_plan(project)
            s["master"]["final_review"] = "已按母版哈希登记"
```

</details>

**依据 4 · 作者声明**：[docs/H3-SETUP.md:48-51](https://github.com/kingcharleslzy-ai/DSH-Spicy/blob/c7505df04c042eff60e54d035242b3719f46c094/docs/H3-SETUP.md#L48-L51)

作者明确长片桥的宿主平台、媒体工具和单镜差异。

```text
## 长片剪辑与旁白

单镜可由 Windows GPU 生成。内置长片桥接在运行 DSH 的 POSIX 主机执行，使用 Python 3.11+、FFmpeg（含 libx264 和 AAC 编码器）、ffprobe、Pillow、PyYAML。macOS 支持系统 say 旁白；Windows 原生 DSH 的单镜可用，内置长片桥接使用 fcntl，不支持 Windows 原生剪辑。使用 Windows GPU 时可让 Mac 运行 DSH 和长片剪辑。Linux 无旁白路径需要在目标机验收。

```

#### 缺口

- 真实多镜头连续性、音轨和人审未运行
  **影响**：不能以回执或文件存在推定作品合格
  **进一步探讨**：用两镜头合成对照独立的完整视听验收

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 哪些环境可以试用，成本与退出怎样核对？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断、新假设与验证

#### 完整回答

建议从已经能运行一条所需推理线路的 DSH 环境开始。根包声明 Node 和 DSH 最低版本，图片所需权重与硬件取决于本地或自托管配置，视频要有 H3 后端；长片桥另需 POSIX 主机和可用剪辑工具。作者记录普通账户在 Windows 的特定 GPU 环境完成两份样例并核对权重与 MP4，记录是作者报告，本次没有重放。基础双模型下载规模、环境配置、运行缓存和后续显存争用都足以影响首次试用，即使已有权重也要重新核对该档媒体产物可读。

先选无敏感素材的单张图或短镜，以可播放、画幅正确和原任务可取回作为成功条件。出图拒绝、结果只是本地终态或同 ID 两端无法对账时停下，回已知后端查询原任务，再择是否人工继续。可检验假设是以同一个任务视图并列后端已接收、文件已校验、附件已保存及审片状态，减少传输中断后的重投或误报完成。与分开核查两个入口的小任务比较误认率和回查时间；若没有减少或导致更频繁等待，则不支持使用这一呈现来简化恢复。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:98-101](https://github.com/kingcharleslzy-ai/DSH-Spicy/blob/c7505df04c042eff60e54d035242b3719f46c094/package.json#L98-L101)

声明最低宿主与 Node 约束。

```text
  "engines": {
    "node": "^22.19.0 || >=24.0.0",
    "dsh": ">=0.2.2-rc.1"
  },
```

**依据 2 · 作者声明**：[docs/WINDOWS-LOCAL.md:5-11](https://github.com/kingcharleslzy-ai/DSH-Spicy/blob/c7505df04c042eff60e54d035242b3719f46c094/docs/WINDOWS-LOCAL.md#L5-L11)

作者明确基础权重规模、额外空间与普通账户目录。

```text
## 1. 确认设备，安装 DSH

运行 `nvidia-smi`、`py -0p`、`Get-PSDrive -PSProvider FileSystem`。记录显卡、驱动、显存、Python 和剩余空间。按实际模型仓库的文件大小计算预算。基础质量档图像和纯文字质量档视频共七个权重，约 57.4 GB，另留环境、缓存、临时文件和输出空间。Turbo、参考图视频和 ControlNet 需要额外权重。

**选择部署位置。** 先检查当前工作区以及 `$env:DSH_HOME` 所在的卷。工作区空间足够时在其中新建专用目录。若系统盘空间紧张而 DSH 数据卷充足，优先在用户管理的 DSH 数据目录下新建 `models-runtime`，将 ComfyUI、venv、权重和下载缓存放在同一卷。可用 PowerShell 的 `Get-Item env:DSH_HOME` 和 `Get-PSDrive -PSProvider FileSystem` 定位，实际创建、写入并删除一个小文件验证权限。宿主对工作区外写入弹出确认时，只申请本次所需目录。已有模型目录无法读取或无法写入时，跳过该目录，改用上述专用子目录。已有安装先核对内容，缺少可用目录、空间不足或会改动其他人的文件时再请用户选择。

用户同时要求生图和视频时，默认先装 Qwen 并生成一张图，再装 H3 并生成一段带声视频。使用同一块 GPU 串行验收。在工具回执中记录生成文件和任务 ID。除非用户要求特定模型或下载预算，两个阶段可沿用同一个安装决定。
```

**依据 3 · 作者声明**：[docs/WINDOWS-LOCAL.md:100-100](https://github.com/kingcharleslzy-ai/DSH-Spicy/blob/c7505df04c042eff60e54d035242b3719f46c094/docs/WINDOWS-LOCAL.md#L100-L100)

作者的实际环境、样例结果和人工权限确认边界。

```text
**只发仓库链接的 Windows 验收（2026-11-14）。** 在独立普通账户中隔离原有权重、插件包和服务。使用可调用工具的对话模型、大容量数据盘上的空工作区及标准 DSH 审批。会话唯一的用户输入是首页的安装请求和仓库链接。Agent 安装 3.1.3，加载部署技能，自行下载七个权重（总计 53.42 GiB），完成 CUDA 检查，用独立端口部署 Qwen 和 H3。七个文件的 SHA-256 均与发布者 LFS 摘要一致。DSH 生成了 512×512 陶杯图和 864×480、24 fps、73 帧、AAC 音轨的短片，聊天附件与生成器输出的 MP4 哈希相同。测试中人工确认了宿主权限弹窗，没有在聊天中提供路径、命令或额外提示。
```

**依据 4 · 作者声明**：[docs/H3-SETUP.md:48-51](https://github.com/kingcharleslzy-ai/DSH-Spicy/blob/c7505df04c042eff60e54d035242b3719f46c094/docs/H3-SETUP.md#L48-L51)

Windows 单镜与 POSIX 长片的不同条件。

```text
## 长片剪辑与旁白

单镜可由 Windows GPU 生成。内置长片桥接在运行 DSH 的 POSIX 主机执行，使用 Python 3.11+、FFmpeg（含 libx264 和 AAC 编码器）、ffprobe、Pillow、PyYAML。macOS 支持系统 say 旁白；Windows 原生 DSH 的单镜可用，内置长片桥接使用 fcntl，不支持 Windows 原生剪辑。使用 Windows GPU 时可让 Mac 运行 DSH 和长片剪辑。Linux 无旁白路径需要在目标机验收。

```

**依据 5 · 源码核查**：[src/tools.ts:104-124](https://github.com/kingcharleslzy-ai/DSH-Spicy/blob/c7505df04c042eff60e54d035242b3719f46c094/src/tools.ts#L104-L124)

附件完成与等待中止的实际分支。

<details>
<summary>查看原文（21行）</summary>

```text
        const started = Date.now();
        while (Date.now() - started < 20 * 60 * 1000) {
          if (exec.signal.aborted)
            throw Error(`等待已取消，任务 ${id} 仍保留；用 qwen_image_status 查询或在图像中取消。`);
          const job = await readJob(dir, id);
          if (job && !active(job)) {
            if (job.status !== "complete")
              throw Error(`任务 ${id}：${job.error ?? job.status}。可用 qwen_image_status 查看，勿自动换脚本或重复提交。`);
            const data = await readFile(await imagePath(dir, id));
            const attachment = await ctx.attachments.saveImage({
              data,
              mediaType: "image/png",
              name: `qwen-${id.slice(0, 8)}.png`,
            });
            return { id, attachment };
          }
          try { await wait(1000, undefined, { signal: exec.signal }); }
          catch { throw Error(`等待已取消，任务 ${id} 仍保留；用 qwen_image_status 查询或在图像中取消。`); }
        }
        throw Error(
          `等待超时，任务 ${id} 仍保留；用 qwen_image_status 查询，不要重复提交或改跑脚本。`,
```

</details>

**依据 6 · 源码核查**：[video/index.js:47-71](https://github.com/kingcharleslzy-ai/DSH-Spicy/blob/c7505df04c042eff60e54d035242b3719f46c094/video/index.js#L47-L71)

可从同一任务读取已校验的 MP4。

<details>
<summary>查看原文（25行）</summary>

```text
async function collect(id, signal, waitMs) {
  if (!uuid.test(id)) throw Error('请输入 H3 返回的完整任务 ID。');
  const until = Date.now() + waitMs;
  let result;
  do {
    result = await remote({ op: 'status', id }, signal);
    if (!['running', 'queued'].includes(result.status) || Date.now() >= until) break;
    await sleep(3500, undefined, { signal });
  } while (true);
  if (result.status !== 'complete') return result;
  await mkdir(videos, { recursive: true });
  const path = join(videos, id + '.mp4');
  const verified = bytes => bytes.length === result.bytes && createHash('sha256').update(bytes).digest('hex') === result.sha256;
  const cached = await readFile(path).catch(e => { if (e.code !== 'ENOENT') throw e; });
  if (!cached || !verified(cached)) {
    const data = await remote({ op: 'download', id }, signal);
    if (!verified(data)) throw Error('视频传输校验失败，请用同一任务 ID 重试。');
    const tmp = path + '.' + randomUUID() + '.part';
    try {
      await writeFile(tmp, data, { flag: 'wx', mode: 0o600 });
      await rename(tmp, path);
    } finally { await rm(tmp, { force: true }); }
  }
  const { file, sha256, ...receipt } = result;
  return { ...receipt, path, playback_markdown: '[播放视频](/api/h3-video/video?id='+id+')' };
```

</details>

#### 缺口

- 不同设备上的耗时、缓存和部署成本没有独立复测
  **影响**：不能估算适用设备或媒体质量
  **进一步探讨**：用项目允许的账户和一个短作业在目标设备核对资源与结果

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
