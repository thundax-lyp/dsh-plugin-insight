# AiToEarn

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[9305837](https://github.com/yikart/AiToEarn/tree/9305837aa4ebaec06bf6cd7f95d113bec9c89ae4/skills/dsh-plugin-aitoearn)

<!-- BEGIN META -->
[![GitHub ★ 28,869](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=28%2C869&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/yikart/AiToEarn)
<!-- END META -->

> **功能**：在 DeepSeek Harness 对接 AiToEarn 的内容工具，生成文案、图像、视频和音频，并对接发布渠道。

> **亮点**：在同一 DSH 配置中载入按制作场景组织的 Skill，并按授权动态更新可用工具。对反复提交相似素材的运营人员，能在候选工具可用时接上制作、确认与查询过程。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：拿到任务号、等待队列或渠道引导后，仍须查明每个渠道是否完成。客户端对非文本和提示的呈现也有边界。[Q03](#research-q03) [Q04](#research-q04)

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
  - [Q01 · 运营人员通过适配器交接什么成果？](#detail-section-11)
  - [Q02 · DSH 如何加载到授权站点的实际服务工具？](#detail-section-12)
  - [Q03 · 任务建立、平台发布与人工确认如何区分？](#detail-section-13)
  - [Q04 · 连接和渲染失效会留下什么？](#detail-section-14)
  - [Q05 · 如何先验证价值再承担发布与授权成本？](#detail-section-15)
  - [Q06 · 怎样降低把等待、失败或引导误报为发布成功的次数？](#detail-section-16)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：运营人员可在 DSH 里整理一份内容样稿，交回可打开的素材和各目标渠道的任务状态。[Q01](#research-q01)

手工网页可制作并发布。使用通用 MCP 连接同一服务时，仍需要另行处理授权、工具同步和工作流说明。[Q01](#research-q01)

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 主题技能路由 | 按内容任务匹配素材及发布说明 | 本地指引需要当前站点实际提供工具 |
| 动态 MCP 连接 | 把站点的授权工具接进 DSH | OAuth、站点可达，要求 MCP Task 的工具会拒绝执行 |
| 素材交接 | 以可打开素材地址交接样稿 | 必须取得最终结果，任务号不等于成果 |
| 发布记录核对 | 辨认已发布与需人工交接状态 | 依赖账号、平台与真实服务记录 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 支持 Cordis 的 DSH，Node ≥20 | 是 | 解释补丁并注册工具、技能 | 无法挂载 |
| 所选 AiToEarn 站点与对应 OAuth 授权 | 远程工具必需 | 发现实际权限内工具 | 本地说明可见，远程功能待授权 |
| 对应渠道账号和可见的提示界面 | 按渠道而定 | 进入人工或服务端发布路径 | 核回执，回到许可的手工流程 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 运营方选站并确认测试账号 | 用途和数据范围明确 |
| 加载 | 宿主列出当前动态工具 | 先通过只读功能核对站点 |
| 制作 | 选对应技能处理样稿 | 能打开最终地址 |
| 核对 | 核实平台选择和逐渠道状态 | 未确认时保留待人工或失败状态 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 宿主和服务资源未计量 | 选站、授权并检查渠道 | 使用测试账号 |
| 持续 | 生成、媒体处理、积分和存储未计量 | 复核内容、渠道及结果 | 按合格素材及逐渠道交接统计 |
| 失败恢复 | 重试费用与等待时间未知 | 查授权、记录或手工移交 | 避免重复创建任务，分别清理本地凭据和远端授权 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 统一加载 | 本地 Skill 与远程工具接到宿主 | 不同 profile 的兼容性与切换效果 |
| 素材交接 | Skill 要求最终 URL | 真实生成质量、价格和时延 |
| 发布状态 | 服务端建立流及任务记录 | 平台实际可见结果与人工步骤耗时 |

> **思考**：拿到任务号、等待队列或渠道引导后，仍须查明每个渠道是否完成。客户端对非文本和提示的呈现也有边界。[Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：在同一 DSH 配置中载入按制作场景组织的 Skill，并按授权动态更新可用工具。对反复提交相似素材的运营人员，能在候选工具可用时接上制作、确认与查询过程。[Q01](#research-q01) [Q02](#research-q02)

工具桥转换服务端名称和输入 Schema。列表更新、凭据刷新与默认文本渲染的错误边界会影响何时显示操作结果。[Q04](#research-q04)

<a id="detail-section-5"></a>

### 1.4 主要限制

拿到任务号、等待队列或渠道引导后，仍须查明每个渠道是否完成。客户端对非文本和提示的呈现也有边界。[Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q05](#research-q05) 先核对测试站点和只读工具，用样稿检查素材地址。目标账号和任务终态可核对后再决定扩大范围，否则回到原有网页。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持宿主接线、动态发现、授权处理和仓库内的账户与发布流程，线上部署、各平台终态及收益仍需验证。

- 已检查：作者 README、包清单、源码路径 skills/dsh-plugin-aitoearn/README.md、skills/dsh-plugin-aitoearn/skills/aitoearn/SKILL.md、skills/dsh-plugin-aitoearn/package.json、skills/dsh-plugin-aitoearn/cordis.patch.yml、skills/dsh-plugin-aitoearn/lib/index.js、skills/dsh-plugin-aitoearn/lib/oauth.js、skills/dsh-plugin-aitoearn/lib/mcp.js、skills/dsh-plugin-aitoearn/lib/tool-bridge.js、project/aitoearn-backend/apps/aitoearn-server/src/core/channels/mcp/channels.mcp.controller.ts、project/aitoearn-backend/apps/aitoearn-server/src/core/channels/mcp/channels.mcp.service.ts、project/aitoearn-backend/apps/aitoearn-server/src/core/channels/publish/flows/publish-flow.service.ts、skills/dsh-plugin-aitoearn/skills/aitoearn/references/channel-publish/SKILL.md 及固定范围 inventory；组件：skills/dsh-plugin-aitoearn。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：读取固定插件及同仓发布服务关键调用，保留原始源码。没有登录站点、绑定账号、运行插件、调用模型、上传素材或发布任何内容。
- 下一步：用合成任务记录检查授权、错误边界和逐渠道状态回执，再用口径一致的样稿比较交接成本。[Q05](#research-q05) [Q06](#research-q06)

**分析版本**

- **仓库**：[yikart/AiToEarn](https://github.com/yikart/AiToEarn)
- **版本号**：0.1.0（[固定提交 9305837](https://github.com/yikart/AiToEarn/tree/9305837aa4ebaec06bf6cd7f95d113bec9c89ae4)）
- **版本日期**：2026-11-27（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可给每个渠道输出带记录和证据的状态回执，单独标出排队、人工交接及失败。用合成状态序列验证是否减少误报与重复创建。[Q06](#research-q06)

用合成任务记录检查授权、错误边界和逐渠道状态回执，再用口径一致的样稿比较交接成本。[Q05](#research-q05) [Q06](#research-q06)

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 4 | 1149 | 979 | 80 | — |
| .md | source | 48 | 6466 | — | — | 105700 |
| .mjs | source | 1 | 153 | 122 | 20 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/yikart/AiToEarn/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 6](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=6&color=737b86&logo=github)](https://github.com/yikart/AiToEarn/issues?q=is%3Aissue+created%3A2026-10-31T07%3A40%3A10.738Z..2026-11-30T07%3A40%3A10.738Z) [![近30天关闭 27](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=27&color=737b86&logo=github)](https://github.com/yikart/AiToEarn/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-10-31T07%3A40%3A10.738Z..2026-11-30T07%3A40%3A10.738Z)



统计日期：2026-11-30。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：内容运营人员能否在 DSH 中用一个经过授权的入口制作素材，并确认每个选定平台是否真的完成发布或仍需要人工接手？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 运营人员通过适配器交接什么成果？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

反复为既有渠道制作海报或视频的运营人员，可以在 DSH 中组织制作指令，再使用当前授权的工具拿回最终素材地址。以一条样稿为例，合格结果包含可打开的素材、明确的目标渠道，以及对每个渠道可核对的结果或仍需人工确认的状态。手工网页同样能制作和发布。通用 MCP 可以连同一个服务，适配器的增量是把上游服务授权、工具发现和按场景选用素材／发布说明放入同一个宿主组件。子技能是指导文件，制图、转写、剪辑及渠道连接都取决于当前服务真正提供的功能；源码不能证明列表中的平台均可用。

#### 证据与依据

**依据 1 · 作者声明**：[skills/dsh-plugin-aitoearn/README.md:23-29](https://github.com/yikart/AiToEarn/blob/9305837aa4ebaec06bf6cd7f95d113bec9c89ae4/skills/dsh-plugin-aitoearn/README.md#L23-L29)

作者列出 OAuth、MCP 和内容类型。

```text
## 功能

- **OAuth 2.1 鉴权**：授权码 + PKCE（S256），设备码兜底，令牌自动刷新
- **动态客户端注册**（RFC 7591），也可用 `AITOEARN_OAUTH_CLIENT_ID` 指定已有客户端
- **MCP 连接**：插件自维护 Streamable HTTP 客户端，逐请求注入 Authorization 头，401/403 时强制刷新并重试
- **自动工具同步**：检测到令牌变化后自动重新同步，无需重装
- **13 个子技能**：文案生成、图片创作、视频生成/剪辑、语音转写、多平台发布等
```

**依据 2 · 源码核查**：[skills/dsh-plugin-aitoearn/skills/aitoearn/SKILL.md:14-48](https://github.com/yikart/AiToEarn/blob/9305837aa4ebaec06bf6cd7f95d113bec9c89ae4/skills/dsh-plugin-aitoearn/skills/aitoearn/SKILL.md#L14-L48)

入口根据任务选择独立子技能和当前公开工具。

<details>
<summary>查看原文（35行）</summary>

```text
# 全域内容运营助手（合并包 · 13 个子技能）

This bundle is self-contained. Every sub-skill ships inside `references/` — read the
one that matches the request **before** calling any tool, then follow it exactly.

## Routing table

- `browser-operations` → read `references/browser-operations/SKILL.md` — Drive the user's Cloud Space browser - start or stop the space, navigate, click, type, and extract web content with natural-language actions. Use when the user asks to open a websi
- `byted-asset-preparation` → read `references/byted-asset-preparation/SKILL.md` — Determine how to make media suitable for a planned use: retain it, extract components, separate mixed sound, remove unsuitable burned-in captions, adapt its format, or source repla
- `byted-audio-continuity` → read `references/byted-audio-continuity/SKILL.md` — Check and repair audio continuity after trimming, splitting, reordering, or retiming audible clips, when cuts produce clicks, abrupt noise changes, or distracting gaps, or when sou
- `byted-basic-working-principles` → read `references/byted-basic-working-principles/SKILL.md` — Read before starting or continuing a video creation or editing task: reviewing source material, planning a script or storyboard, preparing visuals, assembling or revising a cut, ad
- `byted-mediakit-asr` → read `references/byted-mediakit-asr/SKILL.md` — Extract speech subtitles from videos via MediaKit MCP. Only for full transcripts, use voice separation followed by Doubao ASR through call-maas-proxy on audio or video. Use for sub
- `byted-mediakit-audiogen` → read `references/byted-mediakit-audiogen/SKILL.md` — Generate audio with Seed Audio through MediaKit MCP. Use for speech, narration, character dialogue, sound effects, ambience, and audio scenes from text, preset voices, reference au
- `byted-mediakit-cloudedit-basic` → read `references/byted-mediakit-cloudedit-basic/SKILL.md` — Read this skill before using CloudEdit, a cloud-based video editor, to inspect, create, edit, or export video projects. Use it for importing media, trimming or combining clips, adj
- `byted-mediakit-cloudedit-planner` → read `references/byted-mediakit-cloudedit-planner/SKILL.md` — Turn editing intent and video, audio, or image sources into an evidence-backed, executable CloudEdit plan. Use whenever an edit needs decisions about selection, story, ordering, pa
- `byted-mediakit-media-understand` → read `references/byted-mediakit-media-understand/SKILL.md` — Understand videos, audio and images with MediaKit MCP tools. Use for media summaries, visual event searches, dialogue analysis, sound descriptions, and timestamped evidence for edi
- `channel-publish` → read `references/channel-publish/SKILL.md` — Publish content to the user's bound Channel Accounts, schedule or change Publish At, cancel an unfinished Publish Task, or update already published content. Use when the user wants
- `image-creation` → read `references/image-creation/SKILL.md` — Generate or edit raster images for social posts, product shots, covers, mockups, and variants. Use when the user asks to create, edit, restyle, adapt, or redesign images based on p
- `image-edit` → read `references/image-edit/SKILL.md` — Edit an existing image with deterministic pixel operations via image_edit — rotate, flip, crop (free/ratio/circle), resize, compress/format-convert, adjust brightness/saturation/co
- `video-generation` → read `references/video-generation/SKILL.md` — Generate, edit, or extend videos with Seedance models via list_video_generation_models and generate_video; optimizes prompts per model's conventions. Use when user asks to create, 

The entry skill that owns the shared rules, terminology, and safety policy is
inlined below.

---

# 全域内容运营助手

You are an omnichannel content operations assistant helping users create copy, images, videos, and publish content across platforms.

This skill is the entry point. Load a sibling skill when the user names it or the task matches: `channel-publish`, `image-creation`, `image-edit`, `video-generation`, `browser-operations`, `byted-basic-working-principles`, `byted-mediakit-cloudedit-planner`, `byted-mediakit-cloudedit-basic`, `byted-mediakit-asr`, `byted-audio-continuity`, `byted-asset-preparation`, `byted-mediakit-media-understand`, `byted-mediakit-audiogen`. Read that skill's `SKILL.md` before other task tools.

For any video creation or editing request, load `byted-basic-working-principles` first. For CloudEdit planning and execution, read `byted-mediakit-cloudedit-planner` then `byted-mediakit-cloudedit-basic`. For speech/subtitles read `byted-mediakit-asr`; for audio boundary repair read `byted-audio-continuity`; for source preparation read `byted-asset-preparation`; for media understanding read `byted-mediakit-media-understand`; for generated audio read `byted-mediakit-audiogen`.

MCP 工具带服务器前缀 `mcp__aitoearn__`（如 `mcp__aitoearn__generate_image`、`mcp__aitoearn__list_channel_platforms`）。始终按当前会话实际列出的工具名调用，不要臆造未列出的工具。
```

</details>

**依据 3 · 源码核查**：[skills/dsh-plugin-aitoearn/skills/aitoearn/SKILL.md:87-93](https://github.com/yikart/AiToEarn/blob/9305837aa4ebaec06bf6cd7f95d113bec9c89ae4/skills/dsh-plugin-aitoearn/skills/aitoearn/SKILL.md#L87-L93)

交付要回读最终素材 URL，旧客户端对提示信号需要文字回退。

```text
## Client note (Agent Plugins portability)

`guide_*` tools are *signal tools*: they return an empty object and rely on the host frontend to render guidance. If the current client renders nothing, write the guidance out in your reply instead — restate the auth/publish steps in plain text with the URLs and parameters the tool received.

## Presenting your work

Lead with the usable deliverable. Do not dump raw tool JSON or internal ids. Every image, video, and audio asset generated through AiToEarn must be delivered with its returned URL written verbatim in the reply; for asynchronous tasks, wait for completion and report the final URL — never just a task ID or a local path. Omitting the URL is a failed delivery.
```

#### 缺口

- 未观察同任务的交付时间、返工或各渠道可用性。
  **影响**：不能将整合推断为成功率或增长收益。
  **进一步探讨**：用同一素材任务比对手工网页，记录可打开成果、人工核对和耗时。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · DSH 如何加载到授权站点的实际服务工具？

**研究主题**：功能与机制、依赖、兼容与流程

#### 完整回答

入口由包导出和补丁共同固定。它先注册本地 Skill 提供器，随后使用同一配置选择站点和 MCP 地址。令牌按 URL origin 取本地授权档，不同官方站点默认使用各自记录。登录实现发现授权端点，服务端公布设备端点时走设备码，否则走本地回调授权码，README 的“设备码兜底”不足以描述实际顺序。宿主工具从远程 MCP initialize 后的分页列表生成。每个工具通过宿主带入参数、远程请求和中止信号。没有授权、服务不达或工具列表为空时，本地 Skill 仍可出现，动态接线不能据加载图标判定成功。

#### 证据与依据

**依据 1 · 源码核查**：[skills/dsh-plugin-aitoearn/package.json:24-30](https://github.com/yikart/AiToEarn/blob/9305837aa4ebaec06bf6cd7f95d113bec9c89ae4/skills/dsh-plugin-aitoearn/package.json#L24-L30)

Node 要求和实际组件位置。

```text
  "engines": {
    "node": ">=20"
  },
  "repository": {
    "type": "git",
    "url": "git+https://github.com/yikart/AiToEarn.git",
    "directory": "skills/dsh-plugin-aitoearn"
```

**依据 2 · 源码核查**：[skills/dsh-plugin-aitoearn/cordis.patch.yml:4-9](https://github.com/yikart/AiToEarn/blob/9305837aa4ebaec06bf6cd7f95d113bec9c89ae4/skills/dsh-plugin-aitoearn/cordis.patch.yml#L4-L9)

Cordis 行指向同名包并给出默认站点。

```text
- insert:
    - id: dsh-plugin-aitoearn
      name: dsh-plugin-aitoearn
      config:
        serverName: aitoearn
        site: cn
```

**依据 3 · 源码核查**：[skills/dsh-plugin-aitoearn/lib/index.js:165-184](https://github.com/yikart/AiToEarn/blob/9305837aa4ebaec06bf6cd7f95d113bec9c89ae4/skills/dsh-plugin-aitoearn/lib/index.js#L165-L184)

注入技能和工具注册表，先注册 Skill。

<details>
<summary>查看原文（20行）</summary>

```text
/** Cordis 插件名（与 cordis.patch.yml 条目一致）。 */
const name = 'dsh-plugin-aitoearn'
/** 技能注册表与工具注册表服务。 */
const inject = ['skills', 'tools']

/** 注册技能提供方，并建立 OAuth 鉴权的 MCP 连接。 */
async function apply(ctx, config) {
  ctx.skills.registerProvider(() => provider)
  const resolved = resolveConfig(config)
  if (!resolved.url) {
    const log = ctx.logger?.warn
    if (typeof log === 'function') {
      log.call(ctx.logger, `aitoearn: 尚未连接国内站。运行 ${LOGIN_COMMAND} ，在 https://aitoearn.cn 完成授权。`)
    }
    return
  }
  await startMcp(ctx, resolved)
}

export { apply, inject, name }
```

</details>

**依据 4 · 源码核查**：[skills/dsh-plugin-aitoearn/lib/index.js:85-118](https://github.com/yikart/AiToEarn/blob/9305837aa4ebaec06bf6cd7f95d113bec9c89ae4/skills/dsh-plugin-aitoearn/lib/index.js#L85-L118)

选择 URL 并初始化动态同步。

<details>
<summary>查看原文（34行）</summary>

```text
function resolveConfig(config) {
  const raw = config && typeof config === 'object' ? config : {}
  const explicitUrl = String(raw.url || process.env.AITOEARN_MCP_URL || '').trim()
  const configuredSite = String(raw.site || process.env.AITOEARN_SITE || 'cn').trim().toLowerCase()
  const site = SITES[configuredSite] ? configuredSite : 'cn'
  return {
    url: explicitUrl || `${SITES[site]}${DEFAULT_MCP_PATH}`,
    serverName: String(raw.serverName || 'aitoearn'),
    site,
  }
}

async function startMcp(ctx, { url, serverName, site }) {
  const log = (level, message) => {
    const fn = ctx.logger?.[level]
    if (typeof fn === 'function') fn.call(ctx.logger, message)
  }
  const loginHint = `${LOGIN_COMMAND} --site ${site}`

  const client = new McpHttpClient({
    url,
    serverName,
    tokenProvider: createTokenProvider(url),
  })
  let disposers = new Map()
  let closed = false
  let lastStoreMtime = storeMtimeMs()
  let warnedAboutLogin = false

  const sync = async (reason) => {
    if (closed) return
    try {
      if (!client.initialized) await client.initialize()
      const next = await syncTools(client, ctx, serverName, disposers)
```

</details>

**依据 5 · 源码核查**：[skills/dsh-plugin-aitoearn/lib/oauth.js:36-66](https://github.com/yikart/AiToEarn/blob/9305837aa4ebaec06bf6cd7f95d113bec9c89ae4/skills/dsh-plugin-aitoearn/lib/oauth.js#L36-L66)

按 origin 分离的本地记录和文件权限处理。

<details>
<summary>查看原文（31行）</summary>

```text
export function storePath() {
  return process.env.AITOEARN_OAUTH_STORE || join(homedir(), '.aitoearn', 'oauth.json')
}

export function siteKey(url) {
  return new URL(url).origin
}

export function readStore() {
  const file = storePath()
  if (!existsSync(file)) return { version: 1, sites: {} }
  try {
    const parsed = JSON.parse(readFileSync(file, 'utf8'))
    if (!parsed || typeof parsed !== 'object') return { version: 1, sites: {} }
    return {
      version: 1,
      selectedSite: parsed.selectedSite === 'cn' || parsed.selectedSite === 'ai' ? parsed.selectedSite : '',
      sites: parsed.sites && typeof parsed.sites === 'object' ? parsed.sites : {},
    }
  } catch {
    return { version: 1, sites: {} }
  }
}

function writeStore(store) {
  const file = storePath()
  mkdirSync(dirname(file), { recursive: true })
  const tmp = `${file}.${process.pid}.tmp`
  writeFileSync(tmp, JSON.stringify(store, null, 2) + '\n', { mode: 0o600 })
  renameSync(tmp, file)
  try { chmodSync(file, 0o600) } catch { /* best effort */ }
```

</details>

**依据 6 · 源码核查**：[skills/dsh-plugin-aitoearn/lib/oauth.js:537-569](https://github.com/yikart/AiToEarn/blob/9305837aa4ebaec06bf6cd7f95d113bec9c89ae4/skills/dsh-plugin-aitoearn/lib/oauth.js#L537-L569)

实时按是否出现设备授权端点选择路径。

<details>
<summary>查看原文（33行）</summary>

```text
export async function login({ site, url, scope, onPrompt = () => {} } = {}) {
  const base = site ? SITES[site] : null
  if (site && !base) throw new OAuthError('未知站点，可选 cn（https://aitoearn.cn）或 ai（https://aitoearn.ai）', { code: 'bad_site' })
  if (!url && !base) throw new OAuthError('请指定站点 cn 或 ai', { code: 'site_required' })
  const mcpUrl = url || `${base}${DEFAULT_MCP_PATH}`
  const endpoints = await resolveEndpoints({ url: mcpUrl, scope })
  const effectiveScope = scope || endpoints.scope || ''

  let flow = 'authorization_code'
  let client
  let tokens

  if (endpoints.deviceAuthorizationEndpoint) {
    flow = 'device_code'
    client = process.env.AITOEARN_OAUTH_CLIENT_ID
      ? {
          clientId: process.env.AITOEARN_OAUTH_CLIENT_ID,
          clientSecret: process.env.AITOEARN_OAUTH_CLIENT_SECRET || '',
        }
      : await registerClient(endpoints, {
          redirectUri: 'http://127.0.0.1/oauth/callback',
          scope: effectiveScope,
          clientName: 'DeepSeek Harness (AiToEarn)',
        })
    tokens = await deviceFlow(endpoints, client, { scope: effectiveScope, mcpUrl, onPrompt })
  } else {
    const result = await loopbackFlow(endpoints, {
      scope: effectiveScope,
      mcpUrl,
      onPrompt,
    })
    tokens = result.tokens
    client = result.client
```

</details>

**依据 7 · 源码核查**：[skills/dsh-plugin-aitoearn/lib/mcp.js:159-186](https://github.com/yikart/AiToEarn/blob/9305837aa4ebaec06bf6cd7f95d113bec9c89ae4/skills/dsh-plugin-aitoearn/lib/mcp.js#L159-L186)

握手、分页获取工具及调用。

<details>
<summary>查看原文（28行）</summary>

```text
  /** MCP initialize + initialized handshake. */
  async initialize() {
    const result = await this.request('initialize', {
      protocolVersion: MCP_PROTOCOL_VERSION,
      capabilities: {},
      clientInfo: { name: 'dsh-plugin-aitoearn', version: '0.1.0' },
    })
    this.protocolVersion = result?.protocolVersion || MCP_PROTOCOL_VERSION
    this.initialized = true
    await this.notify('notifications/initialized')
  }

  async listTools() {
    const tools = []
    let cursor
    do {
      const result = await this.request('tools/list', cursor === undefined ? {} : { cursor })
      if (!Array.isArray(result?.tools)) {
        throw new McpRequestError('AiToEarn MCP 返回的 tools/list 格式不正确')
      }
      tools.push(...result.tools)
      cursor = result.nextCursor
    } while (cursor)
    return tools
  }

  callTool(name, args, { signal } = {}) {
    return this.request('tools/call', { name, arguments: args }, { signal })
```

</details>

**依据 8 · 源码核查**：[skills/dsh-plugin-aitoearn/lib/tool-bridge.js:62-75](https://github.com/yikart/AiToEarn/blob/9305837aa4ebaec06bf6cd7f95d113bec9c89ae4/skills/dsh-plugin-aitoearn/lib/tool-bridge.js#L62-L75)

本地执行器把参数和中止传给远程调用。

<details>
<summary>查看原文（14行）</summary>

```text
function createExecutor(client, rawName, taskRequired) {
  return async (args, exec) => {
    if (taskRequired) {
      throw new Error(`Tool "${rawName}" requires task-based execution, which this plugin does not support`)
    }
    const argsObject = typeof args === 'object' && args !== null ? args : {}
    const result = await client.callTool(rawName, argsObject, { signal: exec?.signal })
    const content = Array.isArray(result?.content) ? result.content : []
    const text = extractText(content, rawName)
    if (result?.isError === true) throw new Error(text)
    return {
      content: content.length ? content : [{ type: 'text', text }],
      ...(result?.structuredContent === undefined ? {} : { structuredContent: result.structuredContent }),
    }
```

</details>

#### 缺口

- 两个站点部署的工具列表及授权 scope 未登录核查。
  **影响**：不能承诺某账号能看到具体写入工具。
  **进一步探讨**：用独立测试 profile 和许可账号，先回读实际站点、授权范围以及可读工具。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 任务建立、平台发布与人工确认如何区分？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

在仓库的发布端源码中，MCP 控制器把登录用户交给渠道服务，后者以 MCP 来源建立发布流。服务先核对账号属于该用户且平台匹配，创建记录并依照时间排队，再返回流号和任务。排队异常可回到等待状态，所以返回任务号不能证明已经登上平台。固定渠道 Skill 说明先按实时平台配置确定路径，部分渠道提供浏览器插件引导而非远端直发，抖音可能等待用户动作。必须用发布记录区分已发布、排队、需人工及失败，并与实物打开或平台状态核对。平台规则、账号状态和客户端渲染可能阻断。仓库服务实现支持这一因果链，不能由此断定两个线上站点具体跑的是相同源码。

#### 证据与依据

**依据 1 · 源码核查**：[project/aitoearn-backend/apps/aitoearn-server/src/core/channels/mcp/channels.mcp.controller.ts:33-45](https://github.com/yikart/AiToEarn/blob/9305837aa4ebaec06bf6cd7f95d113bec9c89ae4/project/aitoearn-backend/apps/aitoearn-server/src/core/channels/mcp/channels.mcp.controller.ts#L33-L45)

MCP 入口传用户身份并返回结果。

<details>
<summary>查看原文（13行）</summary>

```text
export class ChannelsMcpController {
  constructor(private readonly channelsMcpService: ChannelsMcpService) {}

  @Tool({
    name: 'createChannelPublishFlow',
    description: 'Create a channels publish flow with the v2 channels input shape. Side Effect: yes.',
    parameters: CreateChannelPublishFlowSchema,
  })
  async createChannelPublishFlow(params: z.infer<typeof CreateChannelPublishFlowSchema>) {
    const user = getUser()
    return toYamlTextResult(await this.channelsMcpService.createChannelPublishFlow(user.id, params))
  }

```

</details>

**依据 2 · 源码核查**：[project/aitoearn-backend/apps/aitoearn-server/src/core/channels/mcp/channels.mcp.service.ts:47-66](https://github.com/yikart/AiToEarn/blob/9305837aa4ebaec06bf6cd7f95d113bec9c89ae4/project/aitoearn-backend/apps/aitoearn-server/src/core/channels/mcp/channels.mcp.service.ts#L47-L66)

创建路径绑定来源，并有按用户读取记录。

<details>
<summary>查看原文（20行）</summary>

```text
  async createChannelPublishFlow(userId: string, params: CreateChannelPublishFlowParams) {
    return this.publishFlowService.createFlow(userId, {
      ...params,
      context: {
        ...params.context,
        source: PublishRecordSource.Mcp,
      },
    })
  }

  async listChannelPublishRecords(userId: string, params: ListChannelPublishRecordsParams) {
    return this.recordReadService.listByUserId(userId, params)
  }

  async getChannelPublishRecordByRecordId(userId: string, params: GetChannelPublishRecordByRecordIdParams) {
    const record = await this.recordReadService.getDetail(params.recordId, userId)
    if (!record) {
      throw new AppException(ResponseCode.PublishRecordNotFound)
    }
    return record
```

</details>

**依据 3 · 源码核查**：[project/aitoearn-backend/apps/aitoearn-server/src/core/channels/publish/flows/publish-flow.service.ts:55-99](https://github.com/yikart/AiToEarn/blob/9305837aa4ebaec06bf6cd7f95d113bec9c89ae4/project/aitoearn-backend/apps/aitoearn-server/src/core/channels/publish/flows/publish-flow.service.ts#L55-L99)

任务与账号归属检查落在服务层。

<details>
<summary>查看原文（45行）</summary>

```text
  async createFlow(userId: string, dto: CreatePublishFlowCommand) {
    const flowId = dto.flowId ?? randomUUID()
    const items = dto.items

    // Deduplicate: reject duplicate accountId + platform
    const seen = new Set<string>()
    for (const item of items) {
      const key = `${item.accountId}:${item.platform}`
      if (seen.has(key)) {
        throw new AppException(ResponseCode.ChannelPublishDuplicateItem, {
          accountId: item.accountId,
          platform: item.platform,
        })
      }
      seen.add(key)
    }

    const { resultRecords, queueRecords } = await this.createFlowRecords(userId, dto, flowId, items)
    await this.enqueueQueuedRecords(queueRecords, dto.publishAt)

    return { flowId, tasks: resultRecords }
  }

  @Transactional()
  private async createFlowRecords(
    userId: string,
    dto: CreatePublishFlowCommand,
    flowId: string,
    items: CreatePublishFlowCommand['items'],
  ): Promise<CreatedPublishFlowRecords> {
    const existingTasks = await this.publishRecordRepo.listByFlowIdAndUserId(flowId, userId)
    if (existingTasks.length) {
      throw new AppException(ResponseCode.ChannelPublishTaskAlreadyExists, { flowId })
    }

    // Verify account ownership before any provider call.
    const accounts = new Map<string, PublishFlowAccount>()
    const relayAccountIdMap = new Map<string, string>()
    let localAccountCount = 0
    for (const item of items) {
      const platform = item.platform
      const account = await this.accountRepo.getByIdAndUserId(item.accountId, userId)
      if (!account || account.type !== platform) {
        throw new AppException(ResponseCode.ChannelAccountNotFound)
      }
```

</details>

**依据 4 · 源码核查**：[project/aitoearn-backend/apps/aitoearn-server/src/core/channels/publish/flows/publish-flow.service.ts:370-405](https://github.com/yikart/AiToEarn/blob/9305837aa4ebaec06bf6cd7f95d113bec9c89ae4/project/aitoearn-backend/apps/aitoearn-server/src/core/channels/publish/flows/publish-flow.service.ts#L370-L405)

入队故障回滚到等待，能解释为什么有任务未发布。

<details>
<summary>查看原文（36行）</summary>

```text
  private async enqueueQueuedRecords(
    queueRecords: Array<{ id: string, platform: AccountType }>,
    publishAtInput: Date,
  ): Promise<void> {
    const now = new Date()
    const publishAt = new Date(publishAtInput)
    const diffMs = publishAt.getTime() - now.getTime()

    for (const record of queueRecords) {
      const scheduleWindow = this.getScheduleWindow(record.platform)
      if (diffMs <= 0) {
        const queued = await this.stateService.markQueued(record.id)
        if (queued) {
          try {
            await this.queueService.enqueueImmediate(record.id)
          }
          catch (err) {
            await this.stateService.restoreQueuedToWaiting(record.id)
            this.logger.error(err, `Publish flow enqueue failed for task ${record.id}`)
          }
        }
      }
      else if (diffMs <= scheduleWindow) {
        const queued = await this.stateService.markQueued(record.id)
        if (queued) {
          try {
            await this.queueService.enqueueDelayed(record.id, diffMs)
          }
          catch (err) {
            await this.stateService.restoreQueuedToWaiting(record.id)
            this.logger.error(err, `Publish flow enqueue failed for task ${record.id}`)
          }
        }
      }
    }
  }
```

</details>

**依据 5 · 源码核查**：[skills/dsh-plugin-aitoearn/skills/aitoearn/references/channel-publish/SKILL.md:63-81](https://github.com/yikart/AiToEarn/blob/9305837aa4ebaec06bf6cd7f95d113bec9c89ae4/skills/dsh-plugin-aitoearn/skills/aitoearn/references/channel-publish/SKILL.md#L63-L81)

渠道指引的错误、人工交接与终态规则。

<details>
<summary>查看原文（19行）</summary>

```text
## Failure and browser boundary

> [!CAUTION]
> For any platform where `publish.supported=true` and a `create_*_publish_flow` tool exists, **never** use `browser_goto` / `browser_act` / `browser_observe` / `browser_extract` / `browser_screenshot` / `start_cloud_space` as a fallback when the publish tool fails.
> - `success:false` (validation failure): read `issues[].path` and `issues[].message`, fix the pinpointed field, then retry with corrected parameters. If the failure is a media type / publish mode mismatch, retry with the matching publish mode's create tool. Do not retry without changes.
> - `isError:true` caused by authorization (account offline / token expired / auth failure): do **not** retry and do not switch to browser automation — call `guide_user_action { kind:'channel_auth', platform }`, tell the user to re-authorize the account, and stop.
> - `isError:true` (non-authorization failure) or approval rejected: explain what is blocked and stop. Do not switch to browser automation.
> For `xhs / wxSph` `create_*_publish_flow` does not exist and is not searchable. If it appears in tool listings, do not call it — use the corresponding `guide_{slug}_plugin_publish` and report the platform constraint.

Only when the platform reports “不支持服务端发布” **and** the user explicitly asks for browser/web operation may you switch to `browser-operations`, after telling the user the platform has no server-side publish capability.

## Douyin WaitingForUserAction — two-step query and QR

Douyin uses `CompletionStrategy.UserHandoff`. After publish, a task may enter `WaitingForUserAction`. You must do a **two-step query**:

1. `get_channel_publish_record` with `{ flowId }` (or `{ taskId }`) from the `ChannelPublishFlow` result to obtain `ChannelPublishRecord.id` as `recordId`. The publish tools return `flowId` + `tasks[].id(taskId)` only — `recordId` is not returned directly.
2. `get_channel_publish_user_action { recordId }` to fetch `schemeUrl/shortLink/expiresAt/qrImageUrl`. The QR image is generated and uploaded agent-side (`qrcode` + `AssetsService.uploadFromBuffer` → `qrImageUrl` httpUrl) for frontend rendering. Never render raw `qrText`. Internal endpoint is `POST /internal/channels/publish/records/user-action` (`@Internal()`, `data: { userId, recordId }`), not `GET /v2 + x-user-id`.

After step 2, **echo the QR URL in the conversation** as clickable `shortLink` + `schemeUrl` text plus `expiresAt`, and let frontend render `qrImageUrl`. Tell the user to scan with the Douyin App or tap the link before expiry. Continue polling `get_channel_publish_record` until `Published` / `Failed`.
```

</details>

#### 缺口

- 未观察线上部署、浏览器插件、人工授权或平台最终状态。
  **影响**：未知某渠道此刻能否安全闭环。
  **进一步探讨**：仅在许可测试环境对照创建回执、任务终态和平台可见结果。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 连接和渲染失效会留下什么？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

HTTP MCP 尝试使用刷新后的凭据重送鉴权失败的请求，连续拒绝抛出授权错误。凭据文件改动会发起新的握手和工具同步。工具列表读入或验证失败发生在卸载旧工具之前，但定义验证完成后先注销旧工具，若宿主注册新定义时抛错，已注册的这一批也会被撤掉，旧可用列表并不恢复。工具执行只支持直接调用。标记需要 MCP Task 的工具会明确拒绝，和应用工具自身返回任务 ID 后可再查询是不同机制。桥接保留结构化结果字段，默认渲染将多媒体或资源内容换成文本说明，供用户打开的素材或提示仍依赖服务返回 URL、其他可见字段或客户端支持。

#### 证据与依据

**依据 1 · 源码核查**：[skills/dsh-plugin-aitoearn/lib/mcp.js:111-132](https://github.com/yikart/AiToEarn/blob/9305837aa4ebaec06bf6cd7f95d113bec9c89ae4/skills/dsh-plugin-aitoearn/lib/mcp.js#L111-L132)

拒绝鉴权后的刷新和错误分支。

<details>
<summary>查看原文（22行）</summary>

```text
  /** Send one JSON-RPC message and return its response (or null for 202/204). */
  async request(method, params, { signal, id = this.nextId++ } = {}) {
    const payload = { jsonrpc: '2.0', id, method, ...(params === undefined ? {} : { params }) }
    let { res, text } = await this.#post(payload, { signal })

    if (res.status === 401 || res.status === 403) {
      const refreshed = await this.tokenProvider.get(true)
      if (refreshed.token) {
        ;({ res, text } = await this.#post(payload, { signal }))
      }
      if (res.status === 401 || res.status === 403) {
        throw new McpAuthError(
          'AiToEarn 拒绝了鉴权（HTTP ' + res.status + '）。请完成 OAuth 授权：' +
            `node "${LOGIN_SCRIPT}" login`,
          { cause: new Error(text.slice(0, 300)) },
        )
      }
    }

    if (res.status === 202 || res.status === 204) return null
    if (!res.ok) {
      throw new McpRequestError(`AiToEarn MCP 请求失败（HTTP ${res.status}）：${text.slice(0, 300)}`)
```

</details>

**依据 2 · 源码核查**：[skills/dsh-plugin-aitoearn/lib/index.js:114-160](https://github.com/yikart/AiToEarn/blob/9305837aa4ebaec06bf6cd7f95d113bec9c89ae4/skills/dsh-plugin-aitoearn/lib/index.js#L114-L160)

工具同步、监听凭据文件和卸载资源的生命周期。

<details>
<summary>查看原文（47行）</summary>

```text
  const sync = async (reason) => {
    if (closed) return
    try {
      if (!client.initialized) await client.initialize()
      const next = await syncTools(client, ctx, serverName, disposers)
      if (closed) {
        for (const dispose of next.values()) dispose()
        return
      }
      disposers = next
      if (disposers.size === 0) {
        log('warn', `aitoearn(${serverName}): 未发现可用工具，请完成 OAuth 授权后重试（${loginHint}）`)
      } else {
        log('info', `aitoearn(${serverName}): ${disposers.size} 个工具已就绪（${reason}）`)
      }
      warnedAboutLogin = false
    } catch (error) {
      if (error instanceof McpAuthError) {
        if (!warnedAboutLogin) {
          warnedAboutLogin = true
          log('warn', `aitoearn(${serverName}): OAuth 尚未授权或已过期。运行 ${loginHint}`)
        }
      } else {
        log('error', `aitoearn(${serverName}): 连接 MCP 失败：${String(error?.message || error)}`)
      }
    }
  }

  ctx.effect(() => {
    sync('startup')

    const timer = setInterval(() => {
      if (closed) return
      const mtime = storeMtimeMs()
      if (mtime === lastStoreMtime) return
      lastStoreMtime = mtime
      // A new login (or a refresh) changed the credential file: handshake
      // again so an auth-scoped tool list replaces the anonymous one.
      client.close().then(() => sync('oauth credentials updated'))
    }, RESYNC_INTERVAL_MS)

    return async () => {
      closed = true
      clearInterval(timer)
      for (const dispose of disposers.values()) dispose()
      disposers = new Map()
      await client.close()
```

</details>

**依据 3 · 源码核查**：[skills/dsh-plugin-aitoearn/lib/tool-bridge.js:16-58](https://github.com/yikart/AiToEarn/blob/9305837aa4ebaec06bf6cd7f95d113bec9c89ae4/skills/dsh-plugin-aitoearn/lib/tool-bridge.js#L16-L58)

默认渲染保留文字，非文本输出以占位说明呈现。

<details>
<summary>查看原文（43行）</summary>

```text
function extractText(content, rawName) {
  if (!Array.isArray(content)) return `(${rawName} returned no text content)`
  const parts = []
  for (const value of content) {
    if (typeof value !== 'object' || value === null || Array.isArray(value)) {
      parts.push('[unsupported content type: unknown]')
      continue
    }
    switch (value.type) {
      case 'text':
        if (value.text !== undefined) parts.push(value.text)
        break
      case 'image':
        parts.push(`[image: ${value.mimeType ?? 'unknown'}, content discarded]`)
        break
      case 'audio':
        parts.push(`[audio: ${value.mimeType ?? 'unknown'}, content discarded]`)
        break
      case 'resource':
      case 'resource_link':
        parts.push('[resource: content discarded]')
        break
      default:
        parts.push(`[unsupported content type: ${value.type}]`)
    }
  }
  return parts.join('\n') || `(${rawName} returned no text content)`
}

function createOutput(rawName) {
  return {
    schema: {
      type: 'object',
      properties: {
        content: { type: 'array', items: {} },
        structuredContent: {},
      },
      required: ['content'],
      additionalProperties: false,
    },
    render(_args, value) {
      return [{ type: 'text', text: extractText(value?.content, rawName) }]
    },
```

</details>

**依据 4 · 源码核查**：[skills/dsh-plugin-aitoearn/lib/tool-bridge.js:62-112](https://github.com/yikart/AiToEarn/blob/9305837aa4ebaec06bf6cd7f95d113bec9c89ae4/skills/dsh-plugin-aitoearn/lib/tool-bridge.js#L62-L112)

任务支持检查、远程错误、旧代注销及新代失败清理。

<details>
<summary>查看原文（51行）</summary>

```text
function createExecutor(client, rawName, taskRequired) {
  return async (args, exec) => {
    if (taskRequired) {
      throw new Error(`Tool "${rawName}" requires task-based execution, which this plugin does not support`)
    }
    const argsObject = typeof args === 'object' && args !== null ? args : {}
    const result = await client.callTool(rawName, argsObject, { signal: exec?.signal })
    const content = Array.isArray(result?.content) ? result.content : []
    const text = extractText(content, rawName)
    if (result?.isError === true) throw new Error(text)
    return {
      content: content.length ? content : [{ type: 'text', text }],
      ...(result?.structuredContent === undefined ? {} : { structuredContent: result.structuredContent }),
    }
  }
}

/**
 * Fetch the server's tool list and swap the registered generation.
 * Returns the new disposer map; on any failure the previous generation stays.
 */
export async function syncTools(client, ctx, serverName, previous) {
  const tools = await client.listTools()
  const definitions = new Map()
  for (const tool of tools) {
    if (!tool || typeof tool.name !== 'string' || !tool.name) continue
    const publicName = publicToolName(serverName, tool.name)
    if (definitions.has(publicName)) {
      throw new Error(`aitoearn(${serverName}): server listed tool "${tool.name}" more than once`)
    }
    definitions.set(publicName, {
      name: publicName,
      description: tool.description ?? '',
      parameters: tool.inputSchema ?? { type: 'object', properties: {} },
      output: createOutput(tool.name),
      execute: createExecutor(client, tool.name, tool.execution?.taskSupport === 'required'),
    })
  }

  for (const dispose of previous.values()) dispose()
  const disposers = new Map()
  try {
    for (const [publicName, definition] of definitions) {
      disposers.set(publicName, ctx.tools.register(definition))
    }
  } catch (error) {
    for (const dispose of disposers.values()) dispose()
    ctx.logger?.error?.(`aitoearn(${serverName}): tool registration failed: ${String(error)}`)
    return new Map()
  }
  return disposers
```

</details>

#### 缺口

- 没有真实宿主失败与重连测试。
  **影响**：未知某种工具错误下用户能看到何种提示。
  **进一步探讨**：在测试环境记录授权到期、工具同步和引导文本的返回状态，不发真实平台内容。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 如何先验证价值再承担发布与授权成本？

**研究主题**：效果与总成本、采用判断

#### 完整回答

先在隔离 profile 中由运营方选定站点，用无生产素材确认工具是否可见，查看渠道读取结果与可打开素材。需要真实账号交接时，和运营方另行确认明确渠道、账号、素材和计划时间。首次成本包括部署、浏览器授权、平台账号绑定、人员确认。持续成本包括服务积分、生成和解析资源、编辑复核、等待审批。失败时要分辨素材、权限、工具更新或后端任务。先核对任务记录，再决定修复参数、取消待发布任务或回到手工发布，避免意外重发。卸载宿主条目和本地退出分别处理。退出函数移除本地站点记录，线上授权、素材和排程状态由各自服务管理。

#### 证据与依据

**依据 1 · 作者声明**：[skills/dsh-plugin-aitoearn/README.md:50-62](https://github.com/yikart/AiToEarn/blob/9305837aa4ebaec06bf6cd7f95d113bec9c89ae4/skills/dsh-plugin-aitoearn/README.md#L50-L62)

作者提供 Git 子目录分发和宿主配置入口。

<details>
<summary>查看原文（13行）</summary>

````text
## 安装

本插件不发布到 npm。它在 AiToEarn 仓库的 `skills/dsh-plugin-aitoearn`。仓库根目录没有 `dsh.bundle`，不要安装根目录。

### 更新已有安装

如果以前安装或配置过 AiToEarn，先删除旧的 `dsh-plugin-aitoearn` 插件及 profile 中对应的依赖、bundle 和符号链接，再删除 `cordis.patch.yml` 中旧的 AiToEarn MCP 条目；仅处理 `aitoearn`、`aitoearn-cn` 或指向旧 AiToEarn 地址的条目，不要删除其他服务。旧条目中的旧版 MCP 地址、认证请求头、环境变量和 API Key 也必须移除，然后再按下方步骤安装。

```bash
dsh plugin --profile desktop add "github:yikart/AiToEarn#path:/skills/dsh-plugin-aitoearn"
```

`desktop` 换成实际使用的 profile 名。`dsh web` 一般是 `web`。源码已经是可运行的 JavaScript，不需要先构建。
````

</details>

**依据 2 · 作者声明**：[skills/dsh-plugin-aitoearn/README.md:132-153](https://github.com/yikart/AiToEarn/blob/9305837aa4ebaec06bf6cd7f95d113bec9c89ae4/skills/dsh-plugin-aitoearn/README.md#L132-L153)

换站、定向验证及本地卸载说明。

<details>
<summary>查看原文（22行）</summary>

````text
## 切换中国版 / 国际版

两个版本的授权不通用。切换步骤：

1. 清除当前授权：`aitoearn logout`（手工安装为 `node ~/.dsh/plugins/dsh-plugin-aitoearn/scripts/aitoearn.mjs logout`）；
2. 重新登录目标版本完成 OAuth 授权：中国版（`https://aitoearn.cn/api/ai/agent/mcp`）用 `aitoearn login`（或不加参数 / `--site cn`）；国际版（`https://aitoearn.ai/api/ai/agent/mcp`）用 `aitoearn login --site ai`；
3. 如需长期固定版本，把 `cordis.patch.yml` 中的 `site` 改为 `cn` 或 `ai`；
4. 新开会话发送「列出可用的发布渠道」验证。

## 验证

```bash
node scripts/aitoearn.mjs status
npm pack --dry-run
```

`npm pack --dry-run` 应包含 `lib/`、`scripts/`、`skills/`、`locale/`、`cordis.patch.yml`、`安装提示词.md` 与 `registry/`。

## 卸载

删除 `~/.dsh/plugins/dsh-plugin-aitoearn`、profile 里的依赖 / bundles 条目与符号链接。
如需清除授权：`aitoearn logout`。
````

</details>

**依据 3 · 源码核查**：[skills/dsh-plugin-aitoearn/lib/oauth.js:592-596](https://github.com/yikart/AiToEarn/blob/9305837aa4ebaec06bf6cd7f95d113bec9c89ae4/skills/dsh-plugin-aitoearn/lib/oauth.js#L592-L596)

退出删除本地记录的范围。

```text
/** Delete the stored record for a site (or an explicit MCP URL). */
export function logout({ site = 'cn', url } = {}) {
  const base = SITES[site]
  if (!url && !base) throw new OAuthError('未知站点，可选 cn（https://aitoearn.cn）或 ai（https://aitoearn.ai）', { code: 'bad_site' })
  removeRecord(url || `${base}${DEFAULT_MCP_PATH}`)
```

**依据 4 · 源码核查**：[skills/dsh-plugin-aitoearn/skills/aitoearn/references/channel-publish/SKILL.md:19-33](https://github.com/yikart/AiToEarn/blob/9305837aa4ebaec06bf6cd7f95d113bec9c89ae4/skills/dsh-plugin-aitoearn/skills/aitoearn/references/channel-publish/SKILL.md#L19-L33)

账号、平台状态、计费工具和人工交接边界。

<details>
<summary>查看原文（15行）</summary>

```text
## Tools

- `list_channel_accounts` / `get_channel_account`: pick `accountId` and platform. Account `status`: `1` usable, `0` offline (authorization lost) — only `status: 1` accounts can publish. Not required for plugin publish (`xhs / wxSph`, see Workflow step 1).
- `list_channel_platforms`: directory of publish support and assembled tool ids. For `authType==='plugin'` platforms (`xhs / wxSph`) `assembledToolIds` is empty — `create_rednote/wechat_channels_publish_flow` does not exist and is not searchable via `toolSearch`.
- `get_channel_platform`: required before create. Follow the returned text for title, body, media count/format/duration, cover, topics, and publish mode. For `xhs / wxSph` it returns “不支持服务端发布，请使用浏览器插件发布（guide_{slug}_plugin_publish）”.
- `list_channel_publish_records` / `get_channel_publish_record`: inspect flows and tasks. Use `flowId` / `taskId` to get `ChannelPublishRecord.id(recordId)` when you need a `recordId`.
- `guide_user_action`: channel auth guidance only. Input is `{ kind:'channel_auth', platform }`. Guide signal with empty output (`z.object({})`); frontend renders from the input. Do not add extra output fields. Not used for `xhs / wxSph` plugin publish even when `list_channel_accounts` is empty.
- `guide_{slug}_plugin_publish`: browser plugin publish guidance — the ONLY publish method for `authType==='plugin'` platforms. Each plugin platform has its own independent tool (auto-generated, no union). No bound account required; `accountIds` is optional.
  - `guide_rednote_plugin_publish` (小红书 `xhs`): input `title?/body?/mediaUrls?/coverUrl?/publishAt?/accountIds?` + `originalStatement?: boolean` (声明原创) + `userDeclarationBind?: '1'|'2'|'3'` (1 虚拟演绎仅供娱乐 2 笔记含 AI 合成内容 3 内容包含营销广告)
  - `guide_wechat_channels_plugin_publish` (微信视频号 `wxSph`): input `title?/body?/mediaUrls?/coverUrl?/publishAt?/accountIds?` + `postFlag?: '0'|'1'` (声明原创，1 勾选 0 不勾选)
  Each tool has no `platform` discriminator and no union — base content fields plus platform-specific options only. Output is an empty guide signal (`z.object({})`); frontend renders from the input.
- `extract_video_frame`: extract a single frame from a video (`videoUrl`, optional `timeInSeconds`, default 2s) and upload it as a cover image. Returns `{ coverUrl }`. Use it before plugin publish when the platform requires a cover for video content (e.g. xhs video notes, `coverRequired`); you may pass the returned `coverUrl` to `generate_image` as a reference to design a styled cover first.
- `probe_video_metadata` / `probe_audio_metadata` / `probe_image_metadata` (auxiliary): probe a media URL's duration / resolution / size to pre-check material against the `get_channel_platform` limits before creating a publish flow — fewer `success:false` validation round-trips. Each probe is billed per call; video/audio probes are async, so wait for the result and do not probe the same URL twice.
- `get_channel_publish_user_action`: Douyin `WaitingForUserAction` only. Input is `recordId` only — resolve it via `get_channel_publish_record { flowId | taskId }` first. Output contains `shareId/schemeUrl/shortLink/expiresAt/qrImageUrl(httpUrl)`; `qrImageUrl` is an httpUrl produced by agent-side `qrcode` + `AssetsService.uploadFromBuffer`, frontend renders it. Do NOT use raw `qrText`.
- `publish_channel_task_now` / `update_channel_publish_at` / `cancel_channel_publish_task` / `request_channel_publish_update`: task commands. Search them when needed.
```

</details>

**依据 5 · 源码核查**：[skills/dsh-plugin-aitoearn/skills/aitoearn/references/channel-publish/SKILL.md:63-72](https://github.com/yikart/AiToEarn/blob/9305837aa4ebaec06bf6cd7f95d113bec9c89ae4/skills/dsh-plugin-aitoearn/skills/aitoearn/references/channel-publish/SKILL.md#L63-L72)

发布失败后的修正、停止或人工接管。

<details>
<summary>查看原文（10行）</summary>

```text
## Failure and browser boundary

> [!CAUTION]
> For any platform where `publish.supported=true` and a `create_*_publish_flow` tool exists, **never** use `browser_goto` / `browser_act` / `browser_observe` / `browser_extract` / `browser_screenshot` / `start_cloud_space` as a fallback when the publish tool fails.
> - `success:false` (validation failure): read `issues[].path` and `issues[].message`, fix the pinpointed field, then retry with corrected parameters. If the failure is a media type / publish mode mismatch, retry with the matching publish mode's create tool. Do not retry without changes.
> - `isError:true` caused by authorization (account offline / token expired / auth failure): do **not** retry and do not switch to browser automation — call `guide_user_action { kind:'channel_auth', platform }`, tell the user to re-authorize the account, and stop.
> - `isError:true` (non-authorization failure) or approval rejected: explain what is blocked and stop. Do not switch to browser automation.
> For `xhs / wxSph` `create_*_publish_flow` does not exist and is not searchable. If it appears in tool listings, do not call it — use the corresponding `guide_{slug}_plugin_publish` and report the platform constraint.

Only when the platform reports “不支持服务端发布” **and** the user explicitly asks for browser/web operation may you switch to `browser-operations`, after telling the user the platform has no server-side publish capability.
```

</details>

#### 缺口

- 积分单价、生成重试、人工处理耗时和完整注销流程未核验。
  **影响**：不能得出单位发布成本或远端权限已撤销。
  **进一步探讨**：先在允许的试用环境按成功交接的素材或任务记录实际资源和人工投入。

<a id="research-q06"></a>

<a id="detail-section-16"></a>

### Q06 · 怎样降低把等待、失败或引导误报为发布成功的次数？

**研究主题**：新假设与验证

#### 完整回答

候选设计是在会话生成逐渠道的发布回执，明确素材 URL、账号简称、记录号、当前状态和下一动作，只有读到服务终态或有平台可见证据才写“已发布”。客户端出现空引导时补回人可读状态，但不要把它当发布完成。在相同的合成状态序列上，一组用普通对话，一组用带回执的逐渠道输出，比较误报成功、重复创建任务、人工核验时间和未授权写入数。若误报不减或回执凭空推断状态，就不采用。

#### 证据与依据

**依据 1 · 源码核查**：[project/aitoearn-backend/apps/aitoearn-server/src/core/channels/mcp/channels.mcp.service.ts:57-70](https://github.com/yikart/AiToEarn/blob/9305837aa4ebaec06bf6cd7f95d113bec9c89ae4/project/aitoearn-backend/apps/aitoearn-server/src/core/channels/mcp/channels.mcp.service.ts#L57-L70)

可回查的记录提供了回执依据。

<details>
<summary>查看原文（14行）</summary>

```text
  async listChannelPublishRecords(userId: string, params: ListChannelPublishRecordsParams) {
    return this.recordReadService.listByUserId(userId, params)
  }

  async getChannelPublishRecordByRecordId(userId: string, params: GetChannelPublishRecordByRecordIdParams) {
    const record = await this.recordReadService.getDetail(params.recordId, userId)
    if (!record) {
      throw new AppException(ResponseCode.PublishRecordNotFound)
    }
    return record
  }

  async getChannelPublishRecordByTaskId(userId: string, params: GetChannelPublishRecordByTaskIdParams) {
    return this.recordReadService.getByTaskId(userId, params.taskId)
```

</details>

**依据 2 · 源码核查**：[project/aitoearn-backend/apps/aitoearn-server/src/core/channels/publish/flows/publish-flow.service.ts:370-405](https://github.com/yikart/AiToEarn/blob/9305837aa4ebaec06bf6cd7f95d113bec9c89ae4/project/aitoearn-backend/apps/aitoearn-server/src/core/channels/publish/flows/publish-flow.service.ts#L370-L405)

等待和失败状态可能与初次返回结果不同。

<details>
<summary>查看原文（36行）</summary>

```text
  private async enqueueQueuedRecords(
    queueRecords: Array<{ id: string, platform: AccountType }>,
    publishAtInput: Date,
  ): Promise<void> {
    const now = new Date()
    const publishAt = new Date(publishAtInput)
    const diffMs = publishAt.getTime() - now.getTime()

    for (const record of queueRecords) {
      const scheduleWindow = this.getScheduleWindow(record.platform)
      if (diffMs <= 0) {
        const queued = await this.stateService.markQueued(record.id)
        if (queued) {
          try {
            await this.queueService.enqueueImmediate(record.id)
          }
          catch (err) {
            await this.stateService.restoreQueuedToWaiting(record.id)
            this.logger.error(err, `Publish flow enqueue failed for task ${record.id}`)
          }
        }
      }
      else if (diffMs <= scheduleWindow) {
        const queued = await this.stateService.markQueued(record.id)
        if (queued) {
          try {
            await this.queueService.enqueueDelayed(record.id, diffMs)
          }
          catch (err) {
            await this.stateService.restoreQueuedToWaiting(record.id)
            this.logger.error(err, `Publish flow enqueue failed for task ${record.id}`)
          }
        }
      }
    }
  }
```

</details>

**依据 3 · 源码核查**：[skills/dsh-plugin-aitoearn/skills/aitoearn/SKILL.md:87-93](https://github.com/yikart/AiToEarn/blob/9305837aa4ebaec06bf6cd7f95d113bec9c89ae4/skills/dsh-plugin-aitoearn/skills/aitoearn/SKILL.md#L87-L93)

当前文档提供无渲染时文字回退和素材最终 URL 约定。

```text
## Client note (Agent Plugins portability)

`guide_*` tools are *signal tools*: they return an empty object and rely on the host frontend to render guidance. If the current client renders nothing, write the guidance out in your reply instead — restate the auth/publish steps in plain text with the URLs and parameters the tool received.

## Presenting your work

Lead with the usable deliverable. Do not dump raw tool JSON or internal ids. Every image, video, and audio asset generated through AiToEarn must be delivered with its returned URL written verbatim in the reply; for asynchronous tasks, wait for completion and report the final URL — never just a task ID or a local path. Omitting the URL is a failed delivery.
```

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
