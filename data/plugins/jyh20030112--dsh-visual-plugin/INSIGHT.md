# DSH Visual Plugin

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[f4f9e8f](https://github.com/jyh20030112/dsh-visual-plugin/tree/f4f9e8fd54e135e01d44518e9ee0b00ce0e22685)

<!-- BEGIN META -->
[![GitHub ★ 23](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=23&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/jyh20030112/dsh-visual-plugin) [![npm 30d 652](https://img.shields.io/static/v1?label=npm+30d&message=652&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-visual-plugin) [![最新发布 2026-10-07](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-07&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-visual-plugin)
<!-- END META -->

> **功能**：为 DSH 接入视觉设置和图像视频历史。

> **亮点**：为 DSH 接入视觉设置和图像视频历史。 [Q01](#research-q01)

> **主要限制**：报错后图像和视频可能不同步。[Q02](#research-q02)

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
  - [Q01 · 视觉工作流新增哪些可见入口？](#detail-section-11)
  - [Q02 · 配置与历史变更怎样保护冲突？](#detail-section-12)
  - [Q03 · 怎样核用量和退出？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：希望集中管理模型视觉输出的 DSH 制作人员

分别使用外部界面并人工汇总生成结果。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 视觉记录 | 读取附件和生成结果 | 需 DSH 及合法模型 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Web 与已授权生成服务 | 必需 | 加载固定接线 | 回原工作流 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 隔离输入与宿主配置 | 对照目标与结果 |
| 退出 | 撤试用配置 | 核回原流程 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | DSH Web 与已授权生成服务 | 宿主、操作及恢复复核 | 未实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 增量 | 为 DSH 接入视觉设置和图像视频历史。 | 实际收益未测 |

> **思考**：报错后图像和视频可能不同步。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：为 DSH 接入视觉设置和图像视频历史。 [Q01](#research-q01)

设置写入检查来源与版本，冲突会给 409。历史与缓存清理属于独立操作，错误回执不证明此前子操作未发生。部署管理员需额外验证宿主认证和原文件保留。

<a id="detail-section-5"></a>

### 1.4 主要限制

报错后图像和视频可能不同步。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

在 DSH 处理公开视觉素材的制作人员可先试一条。相比另开多个视觉工具，宿主把设置和附件历史带进会话。若真实产物或用量无法回查，就回原生成工具。 [Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定版本源码核查。现场运行、耗时、服务和成本未验证。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、src/index.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅研究固定组件与已引证的直接依赖。
- 下一步：用一条可公开素材核当前模型、附件与历史，记录设置冲突及最小重试。保留原素材及原生成路径，若记录、费用或缓存回退不符就暂停并由原渠道复查。

**分析版本**

- **仓库**：[jyh20030112/dsh-visual-plugin](https://github.com/jyh20030112/dsh-visual-plugin)
- **版本号**：0.4.1（[固定提交 f4f9e8f](https://github.com/jyh20030112/dsh-visual-plugin/tree/f4f9e8fd54e135e01d44518e9ee0b00ce0e22685)）
- **版本日期**：2026-10-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

同一素材对照实际账单与产物。[Q03](#research-q03)

用一条可公开素材核当前模型、附件与历史，记录设置冲突及最小重试。保留原素材及原生成路径，若记录、费用或缓存回退不符就暂停并由原渠道复查。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 4 | 531 | — | — | 5551 |
| .js | source | 3 | 5927 | 5787 | 332 | — |
| .tsx | source | 5 | 792 | 711 | 27 | — |
| .ts | source | 24 | 3416 | 3020 | 163 | — |
| .mjs | test | 15 | 1446 | 1316 | 11 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-02），可前往 [GitHub Issues](https://github.com/jyh20030112/dsh-visual-plugin/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：为 DSH 接入视觉设置和图像视频历史。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 视觉工作流新增哪些可见入口？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

用户可在同一宿主设置和回看视觉结果。配置和历史引用使用不同路由，历史入口要求会话与附件身份。附件归属、实际模型与最终视觉品质仍需用户核。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:334-366](https://github.com/jyh20030112/dsh-visual-plugin/blob/f4f9e8fd54e135e01d44518e9ee0b00ce0e22685/src/index.ts#L334-L366)

历史入口和会话、附件定位。

<details>
<summary>查看原文（33行）</summary>

```text
    ctx.effect(() => ws.register({
      kind: 'exact',
      path: '/vision-bridge/recent',
      async handler(req, res) {
        const url = new URL(req.url ?? '/vision-bridge/recent', 'http://localhost')
        const sessionId = url.searchParams.get('sessionId') ?? ''
        if (req.method === 'GET') {
          writeJson(res, {
            entries: sessionId.length === 0 ? [] : (await imageHistory).list(sessionId),
          })
          return
        }
        if (req.method !== 'DELETE') {
          writeJson(res, { ok: false, error: { code: 'HTTP', message: 'method not allowed' } }, 405)
          return
        }
        if (!sameOrigin(req)) {
          writeJson(res, { ok: false, error: { code: 'ORIGIN', message: 'same-origin request required' } }, 403)
          return
        }
        const attachmentId = url.searchParams.get('attachmentId') ?? ''
        if (sessionId.length === 0 || attachmentId.length === 0) {
          writeJson(res, { ok: false, error: { code: 'HISTORY', message: 'sessionId and attachmentId are required' } }, 400)
          return
        }
        try {
          await (await imageHistory).remove(sessionId, attachmentId)
          res.writeHead(204)
          res.end()
        } catch (error) {
          writeJson(res, {
            ok: false,
            error: { code: 'HISTORY', message: error instanceof Error ? error.message : String(error) },
```

</details>

#### 缺口

- 界面显示与历史命中未测
  **影响**：有附件标识不一定可完整回读
  **进一步探讨**：用公开样本检查当前会话与旧结果

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 配置与历史变更怎样保护冲突？

**研究主题**：功能与机制、工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

设置写入检查来源与版本，冲突会给 409。历史与缓存清理属于独立操作，错误回执不证明此前子操作未发生。部署管理员需额外验证宿主认证和原文件保留。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:302-329](https://github.com/jyh20030112/dsh-visual-plugin/blob/f4f9e8fd54e135e01d44518e9ee0b00ce0e22685/src/index.ts#L302-L329)

配置检查、版本和 409。

<details>
<summary>查看原文（28行）</summary>

```text
    ctx.effect(() => ws.register({
      kind: 'exact',
      path: '/vision-bridge/config',
      async handler(req, res) {
        if (req.method === 'GET') {
          writeJson(res, configEnvelope())
          return
        }
        if (req.method !== 'POST') {
          writeJson(res, { ok: false, error: { code: 'HTTP', message: 'method not allowed' } }, 405)
          return
        }
        if (!sameOrigin(req)) {
          writeJson(res, { ok: false, error: { code: 'ORIGIN', message: 'same-origin request required' } }, 403)
          return
        }
        try {
          const body = await readJson(req)
          if (typeof body.revision !== 'number' || !Number.isSafeInteger(body.revision) || body.revision < 0) {
            throw new Error('revision must be a non-negative integer; reload settings before saving')
          }
          await settings.replace(namespace, configFromBody(body), body.revision)
          writeJson(res, configEnvelope())
        } catch (error) {
          writeJson(res, {
            ok: false,
            error: { code: error instanceof SettingsConflictError ? 'CONFLICT' : 'CONFIG', message: error instanceof Error ? error.message : String(error) },
          }, error instanceof SettingsConflictError ? 409 : 400)
```

</details>

**依据 2 · 源码核查**：[src/index.ts:372-394](https://github.com/jyh20030112/dsh-visual-plugin/blob/f4f9e8fd54e135e01d44518e9ee0b00ce0e22685/src/index.ts#L372-L394)

先后清理与失败路径。

<details>
<summary>查看原文（23行）</summary>

```text
    ctx.effect(() => ws.register({
      kind: 'exact',
      path: '/vision-bridge/cache',
      async handler(req, res) {
        if (req.method !== 'DELETE') {
          writeJson(res, { ok: false, error: { code: 'HTTP', message: 'method not allowed' } }, 405)
          return
        }
        if (!sameOrigin(req)) {
          writeJson(res, { ok: false, error: { code: 'ORIGIN', message: 'same-origin request required' } }, 403)
          return
        }
        try {
          const videos = await (await videoCoordinator).clearAll()
          const images = await (await imageHistory).clear()
          writeJson(res, { ok: true, cleared: { images, videos: videos.videos, bytes: videos.bytes } })
        } catch (error) {
          const conflict = (error as { code?: unknown } | null)?.code === 'invalid_video_state'
          writeJson(res, {
            ok: false,
            error: { code: 'CACHE', message: error instanceof Error ? error.message : String(error) },
          }, conflict ? 409 : 500)
        }
```

</details>

#### 缺口

- 并发、缓存清理与宿主认证未执行
  **影响**：报错后图像和视频可能不同步
  **进一步探讨**：用离线数据比两次设置更新与一次清理失败

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样核用量和退出？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

用一条可公开素材核当前模型、附件与历史，记录设置冲突及最小重试。保留原素材及原生成路径，若记录、费用或缓存回退不符就暂停并由原渠道复查。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:319-329](https://github.com/jyh20030112/dsh-visual-plugin/blob/f4f9e8fd54e135e01d44518e9ee0b00ce0e22685/src/index.ts#L319-L329)

设置快照版本及冲突。

<details>
<summary>查看原文（11行）</summary>

```text
          const body = await readJson(req)
          if (typeof body.revision !== 'number' || !Number.isSafeInteger(body.revision) || body.revision < 0) {
            throw new Error('revision must be a non-negative integer; reload settings before saving')
          }
          await settings.replace(namespace, configFromBody(body), body.revision)
          writeJson(res, configEnvelope())
        } catch (error) {
          writeJson(res, {
            ok: false,
            error: { code: error instanceof SettingsConflictError ? 'CONFLICT' : 'CONFIG', message: error instanceof Error ? error.message : String(error) },
          }, error instanceof SettingsConflictError ? 409 : 400)
```

</details>

**依据 2 · 源码核查**：[src/index.ts:385-394](https://github.com/jyh20030112/dsh-visual-plugin/blob/f4f9e8fd54e135e01d44518e9ee0b00ce0e22685/src/index.ts#L385-L394)

缓存变化的回执。

<details>
<summary>查看原文（10行）</summary>

```text
          const videos = await (await videoCoordinator).clearAll()
          const images = await (await imageHistory).clear()
          writeJson(res, { ok: true, cleared: { images, videos: videos.videos, bytes: videos.bytes } })
        } catch (error) {
          const conflict = (error as { code?: unknown } | null)?.code === 'invalid_video_state'
          writeJson(res, {
            ok: false,
            error: { code: 'CACHE', message: error instanceof Error ? error.message : String(error) },
          }, conflict ? 409 : 500)
        }
```

</details>

#### 缺口

- 真实模型费用与旧附件留存未测
  **影响**：清理可能不可恢复
  **进一步探讨**：同一素材对照实际账单与产物

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
