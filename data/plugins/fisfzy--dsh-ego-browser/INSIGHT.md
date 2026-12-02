# DSH Ego Browser 观察工具

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[7802c58](https://github.com/omdsh-dev/dsh-ego-browser/tree/7802c586cb1067c1b721e01c2cdbe6b082900216)

<!-- BEGIN META -->
[![GitHub ★ 594](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=594&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/omdsh-dev/dsh-ego-browser) [![npm 30d 47,699](https://img.shields.io/static/v1?label=npm+30d&message=47%2C699&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ego-browser) [![最新发布 2026-11-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ego-browser)
<!-- END META -->

> **功能**：在 DSH 会话获取浏览器观察并对照变化。

> **亮点**：在 DSH 会话获取浏览器观察并对照变化。 [Q01](#research-q01)

> **主要限制**：错误快照或配置会影响目标选择和访问。[Q02](#research-q02)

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
  - [Q01 · 浏览器观察怎样留在当前会话？](#detail-section-11)
  - [Q02 · 快照差异和访问要求如何约束下一步？](#detail-section-12)
  - [Q03 · 怎样验证只读观察及退出？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：希望在自己的应用或测试页面核对 UI 的 DSH 开发者

手工打开页面并核截图和结构。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 浏览器观察 | 核截图与结构 | 需要支持的浏览器及授权 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH、受控浏览器与测试页面 | 必需 | 加载固定接线 | 回原工作流 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 隔离输入与宿主配置 | 对照目标与结果 |
| 退出 | 撤试用配置 | 核回原流程 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | DSH、受控浏览器与测试页面 | 宿主、操作及恢复复核 | 未实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 增量 | 在 DSH 会话获取浏览器观察并对照变化。 | 实际收益未测 |

> **思考**：错误快照或配置会影响目标选择和访问。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：在 DSH 会话获取浏览器观察并对照变化。 [Q01](#research-q01)

浏览器增量快照适合查看变化，交互应重新取完整结构后再判断目标。固定 Web 路由声明依赖宿主认证，但不同宿主是否向插件提供已放行对端仍需现场验证，不能从注册协议推断身份隔离。

<a id="detail-section-5"></a>

### 1.4 主要限制

错误快照或配置会影响目标选择和访问。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

用 DSH 调查自己应用显示的开发者可先在本地无敏感页面核观察。相比手工复制截图，工具保留结构和变化线索。若目标不清、授权拒绝或关闭状态无法核对，回手工浏览。 [Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定版本源码核查。现场运行、耗时、服务和成本未验证。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、src/index.ts、src/snapshot-diff.ts、src/route-auth.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅研究固定组件与已引证的直接依赖。
- 下一步：用纯本地样例比对浏览器截图与结构，观察重启、导航和关闭前后的状态。对照原浏览器界面，核日志或截图有无遗留。若无法区分目标或没有可核关闭状态，就停用并回手工浏览。

**分析版本**

- **仓库**：[omdsh-dev/dsh-ego-browser](https://github.com/omdsh-dev/dsh-ego-browser)
- **版本号**：0.15.3（[固定提交 7802c58](https://github.com/omdsh-dev/dsh-ego-browser/tree/7802c586cb1067c1b721e01c2cdbe6b082900216)）
- **版本日期**：2026-11-27（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

检查会话结束、浏览器关闭和旧观察数据。[Q03](#research-q03)

用纯本地样例比对浏览器截图与结构，观察重启、导航和关闭前后的状态。对照原浏览器界面，核日志或截图有无遗留。若无法区分目标或没有可核关闭状态，就停用并回手工浏览。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 20 | 12750 | 9341 | 3024 | — |
| .md | source | 23 | 3994 | — | — | 60939 |
| .js | source | 10 | 14039 | 13067 | 1033 | — |
| .ts | source | 45 | 17374 | 14274 | 2526 | — |
| .ts | test | 69 | 7024 | 5962 | 463 | — |
| .cjs | example | 1 | 36 | 26 | 10 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/omdsh-dev/dsh-ego-browser/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 22](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=22&color=737b86&logo=github)](https://github.com/omdsh-dev/dsh-ego-browser/issues?q=is%3Aissue+created%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z) [![近30天关闭 24](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=24&color=737b86&logo=github)](https://github.com/omdsh-dev/dsh-ego-browser/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在 DSH 会话获取浏览器观察并对照变化。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 浏览器观察怎样留在当前会话？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

需要解释当前页面状态的 DSH 用户，可从工具挂载读取浏览器观察或公开页面变化。新版注册通道把工具步骤与事件接上，Web 另可提供观察界面。用于自有测试页面，网页外观变化会影响可回查结果。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:2394-2405](https://github.com/omdsh-dev/dsh-ego-browser/blob/7802c586cb1067c1b721e01c2cdbe6b082900216/src/index.ts#L2394-L2405)

真实工具接入与释放。

<details>
<summary>查看原文（12行）</summary>

```text
      tool.execute = (args, exec) => observeEgoTool(cfg, tool.name, args as Record<string, unknown>, () => noted(args, exec))
    }
    const dispose = ctx.tools.register(tool) as unknown as () => void
    // Cordis lifecycle: unregister the tool when the plugin unmounts.
    ctx.effect?.(() => dispose)
  }
  registerEgoStatus(ctx, cfg, reg)
  registerAuthFlush(ctx, cfg, reg)
  registerLoginImport(ctx, cfg, reg)
  registerActionTools(ctx, cfg, reg)
  registerReplayTool(ctx, cfg, reg)
  registerHelpAndDoctor(ctx, cfg, reg)
```

</details>

**依据 2 · 源码核查**：[src/index.ts:2465-2472](https://github.com/omdsh-dev/dsh-ego-browser/blob/7802c586cb1067c1b721e01c2cdbe6b082900216/src/index.ts#L2465-L2472)

可选 Web 界面接入。

```text
    try {
      registerEgoBrowserGateway(wctx as EgoContext, bridge, ffmpegManager)
    } catch (err) {
      ctx.logger?.warn?.(
        `ego-browser: settings gateway init failed: ${(err as Error)?.message ?? err}`,
      )
    }
  })
```

#### 缺口

- 截图延迟和可访问性树准确率未测
  **影响**：部分页面可能不能识别
  **进一步探讨**：用公开测试页对照截图、树和实际状态

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 快照差异和访问要求如何约束下一步？

**研究主题**：功能与机制、依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

浏览器增量快照适合查看变化，交互应重新取完整结构后再判断目标。固定 Web 路由声明依赖宿主认证，但不同宿主是否向插件提供已放行对端仍需现场验证，不能从注册协议推断身份隔离。

#### 证据与依据

**依据 1 · 源码核查**：[src/snapshot-diff.ts:197-229](https://github.com/omdsh-dev/dsh-ego-browser/blob/7802c586cb1067c1b721e01c2cdbe6b082900216/src/snapshot-diff.ts#L197-L229)

状态基准与差异报告。

<details>
<summary>查看原文（33行）</summary>

```text
   * The first diff call has no baseline, so it returns the full tree with
   * `baseline: true` (mirroring ZCode's "first observation is always complete").
   */
  observe(key: string, text: string, opts: { diff: boolean; tries?: number }): SnapshotObserveResult {
    if (!opts.diff) {
      const snapshotId = this.nextId()
      this.set(key, text, snapshotId)
      return { ok: true, text, tries: opts.tries, snapshotId }
    }
    const previous = this.entries.get(key)
    if (previous === undefined) {
      const snapshotId = this.nextId()
      this.set(key, text, snapshotId)
      return {
        ok: true,
        baseline: true,
        changed: true,
        text,
        tries: opts.tries,
        snapshotId,
        summary: '首次快照（无上一份基线），返回完整树；下一次 diff 才能比较',
        note: diffNote(),
      }
    }
    const diff = diffSnapshots(previous.text, text)
    // A diff describes the same ref generation as its baseline. Do not advance
    // the generation here: only a full snapshot can make old refs stale.
    this.set(key, text, previous.id)
    return { ok: true, baseline: false, tries: opts.tries, snapshotId: previous.id, ...diff, note: diffNote() }
  }
}

function diffNote(): string {
```

</details>

**依据 2 · 源码核查**：[src/route-auth.ts:35-45](https://github.com/omdsh-dev/dsh-ego-browser/blob/7802c586cb1067c1b721e01c2cdbe6b082900216/src/route-auth.ts#L35-L45)

路由声明使用宿主认证。

<details>
<summary>查看原文（11行）</summary>

```text
export function registerAuthenticatedRoute(
  server: WebServerLike,
  route: RegisterRouteOptions,
  reject: (res: ServerResponse) => void,
): () => void {
  const register = server.register!.bind(server)
  return register({
    ...route,
    // Harmless on hosts that do not know the option; explicit on hosts that do
    // (their default is already `required`).
    auth: 'required',
```

</details>

#### 缺口

- 不同宿主认证和快照失效边界未测
  **影响**：错误快照或配置会影响目标选择和访问
  **进一步探讨**：以已授权测试账户核正确状态和拒绝回执

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样验证只读观察及退出？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

用纯本地样例比对浏览器截图与结构，观察重启、导航和关闭前后的状态。对照原浏览器界面，核日志或截图有无遗留。若无法区分目标或没有可核关闭状态，就停用并回手工浏览。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:2394-2398](https://github.com/omdsh-dev/dsh-ego-browser/blob/7802c586cb1067c1b721e01c2cdbe6b082900216/src/index.ts#L2394-L2398)

卸载工具生命周期。

```text
      tool.execute = (args, exec) => observeEgoTool(cfg, tool.name, args as Record<string, unknown>, () => noted(args, exec))
    }
    const dispose = ctx.tools.register(tool) as unknown as () => void
    // Cordis lifecycle: unregister the tool when the plugin unmounts.
    ctx.effect?.(() => dispose)
```

**依据 2 · 源码核查**：[src/snapshot-diff.ts:197-229](https://github.com/omdsh-dev/dsh-ego-browser/blob/7802c586cb1067c1b721e01c2cdbe6b082900216/src/snapshot-diff.ts#L197-L229)

只读快照的基线与变化。

<details>
<summary>查看原文（33行）</summary>

```text
   * The first diff call has no baseline, so it returns the full tree with
   * `baseline: true` (mirroring ZCode's "first observation is always complete").
   */
  observe(key: string, text: string, opts: { diff: boolean; tries?: number }): SnapshotObserveResult {
    if (!opts.diff) {
      const snapshotId = this.nextId()
      this.set(key, text, snapshotId)
      return { ok: true, text, tries: opts.tries, snapshotId }
    }
    const previous = this.entries.get(key)
    if (previous === undefined) {
      const snapshotId = this.nextId()
      this.set(key, text, snapshotId)
      return {
        ok: true,
        baseline: true,
        changed: true,
        text,
        tries: opts.tries,
        snapshotId,
        summary: '首次快照（无上一份基线），返回完整树；下一次 diff 才能比较',
        note: diffNote(),
      }
    }
    const diff = diffSnapshots(previous.text, text)
    // A diff describes the same ref generation as its baseline. Do not advance
    // the generation here: only a full snapshot can make old refs stale.
    this.set(key, text, previous.id)
    return { ok: true, baseline: false, tries: opts.tries, snapshotId: previous.id, ...diff, note: diffNote() }
  }
}

function diffNote(): string {
```

</details>

#### 缺口

- 浏览器资源释放和截图留存未实测
  **影响**：撤工具不代表缓存已清除
  **进一步探讨**：检查会话结束、浏览器关闭和旧观察数据

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
