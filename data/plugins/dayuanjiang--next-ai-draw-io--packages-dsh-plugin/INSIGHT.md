# Next AI Draw.io

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[de622ac](https://github.com/DayuanJiang/next-ai-draw-io/tree/de622acf32337e7310ad6c5503300d78efd125f1/packages/dsh-plugin)

<!-- BEGIN META -->
[![GitHub ★ 37,610](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=37%2C610&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/DayuanJiang/next-ai-draw-io) [![npm 30d 6,178](https://img.shields.io/static/v1?label=npm+30d&message=6%2C178&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@next-ai-drawio/dsh) [![最新发布 2026-11-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@next-ai-drawio/dsh)
<!-- END META -->

> **功能**：在 DSH 侧栏展示实时绘图画布，支持在对话中绘图和人工编辑。

> **亮点**：侧栏按会话识别画布，新事件可以刷新旧链接，减少手工切换。[Q01](#research-q01)

> **主要限制**：链接存在不能证明图稿已保存，服务版本也可能与同仓快照不同。[Q02](#research-q02)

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
  - [Q01 · 侧栏怎样对应会话？](#detail-section-11)
  - [Q02 · 链接失效是否丢稿？](#detail-section-12)
  - [Q03 · 本地使用承担什么？](#detail-section-13)
  - [Q04 · 如何检验交接？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：团队反复改图时需要定位当前会话的图稿。[Q01](#research-q01)

单独使用绘图工具需自行传递链接。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 画布显示 | 人工复核图稿 | 需同机侧栏和服务 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 作者要求 Node ≥18 与 npx | 首次使用 | 启动服务 | 无法取得画布 |
| 同机 DSH 和投影 | 侧栏必需 | 显示 | 可能只见提示 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 选非敏感图稿 | 备份可读 |
| 打开 | 核对会话和画布 | 链接失效先恢复 |
| 验收 | 导出重开 | 对照最终修改 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 下载 | 检查服务 | 流量未知 |
| 持续使用 | 模型与存储 | 人工改图 | 金额未知 |
| 失败恢复 | 副本空间 | 重开核对 | 耗时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 定位 | 会话关联 | 展示准确度 |
| 保存 | 同仓有写入 | 当前服务结果 |

> **思考**：链接存在不能证明图稿已保存，服务版本也可能与同仓快照不同。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：侧栏按会话识别画布，新事件可以刷新旧链接，减少手工切换。[Q01](#research-q01)

投影跳过继承事件，避免直接沿用原会话链接。

<a id="detail-section-5"></a>

### 1.4 主要限制

链接存在不能证明图稿已保存，服务版本也可能与同仓快照不同。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

在同机用副本试画，若最后修改无法找回就改用独立文件交接。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已查插件和同仓服务，未核对动态下载版本。

- 已检查：作者 README、包清单、源码路径 packages/dsh-plugin/cordis.patch.yml、packages/dsh-plugin/index.js、packages/dsh-plugin/client.js、packages/dsh-plugin/README.md、packages/mcp-server/src/persistence.ts 及固定范围 inventory；组件：packages/dsh-plugin。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：不含实际编辑或保存验收。
- 下一步：对照多个会话的导出及恢复内容。

**分析版本**

- **仓库**：[DayuanJiang/next-ai-draw-io](https://github.com/DayuanJiang/next-ai-draw-io)
- **版本号**：0.1.1（[固定提交 de622ac](https://github.com/DayuanJiang/next-ai-draw-io/tree/de622acf32337e7310ad6c5503300d78efd125f1)）
- **版本日期**：2026-12-12（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可把画面和重开结果分别核对，检验交接是否更可靠。[Q04](#research-q04)

对照多个会话的导出及恢复内容。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 2 | 361 | 333 | 15 | — |
| .md | source | 1 | 49 | — | — | 451 |
| .mjs | test | 1 | 304 | 295 | 11 | — |

</details>

**活跃度**

[![Issue 未关闭 19](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=19&color=737b86&logo=github)](https://github.com/DayuanJiang/next-ai-draw-io/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 8](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=8&color=737b86&logo=github)](https://github.com/DayuanJiang/next-ai-draw-io/issues?q=is%3Aissue+created%3A2026-11-17T12%3A21%3A53.800Z..2026-12-17T12%3A21%3A53.800Z) [![近30天关闭 15](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=15&color=737b86&logo=github)](https://github.com/DayuanJiang/next-ai-draw-io/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T12%3A21%3A53.800Z..2026-12-17T12%3A21%3A53.800Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断图稿能否从 DSH 会话交给人工修改并在重启后找回。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 侧栏怎样对应会话？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

在同一对话反复修订流程图的团队可以按会话找回画布，减少手贴外部链接时的混淆。补丁同时装入宿主投影和独立 MCP 服务。投影忽略分支继承的早期事件，成功结果还须解析出可用地址才更新画布。回合结束清空待处理状态并收起自动显示标志，不会在这个分支删除已有地址。客户端读取投影，以事件序号作为框架标识，新的成功事件能重新加载。绘图和实际编辑由外部画布承担。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-plugin/cordis.patch.yml:10-20](https://github.com/DayuanJiang/next-ai-draw-io/blob/de622acf32337e7310ad6c5503300d78efd125f1/packages/dsh-plugin/cordis.patch.yml#L10-L20)

双组件接线。

<details>
<summary>查看原文（11行）</summary>

```text
- insert:
    - id: drawio-live-canvas
      name: '@next-ai-drawio/dsh'
      config: {}
    - id: mcp-drawio
      name: '@deepseek-ai/dsh-mcp-client'
      config:
        serverName: drawio
        transport: stdio
        command: npx
        args: ['-y', '@next-ai-drawio/mcp-server@latest']
```

</details>

**依据 2 · 源码核查**：[packages/dsh-plugin/index.js:90-99](https://github.com/DayuanJiang/next-ai-draw-io/blob/de622acf32337e7310ad6c5503300d78efd125f1/packages/dsh-plugin/index.js#L90-L99)

更新条件与继承限制。

<details>
<summary>查看原文（10行）</summary>

```text
function acceptPreview(state, event, content) {
    const url = previewUrl(content)
    return url === null
        ? state
        : { ...state, canvas: { url, seq: event.seq, reveal: true } }
}

function fold(state, event) {
    // The inherited transcript of a fork may refer to the original canvas.
    if (event.seq < state.firstOwnSeq) return state
```

</details>

**依据 3 · 源码核查**：[packages/dsh-plugin/index.js:115-129](https://github.com/DayuanJiang/next-ai-draw-io/blob/de622acf32337e7310ad6c5503300d78efd125f1/packages/dsh-plugin/index.js#L115-L129)

成功和终止分支。

<details>
<summary>查看原文（15行）</summary>

```text
            return message.isError || data.error
                ? next
                : acceptPreview(next, event, message.content)
        }
        case "tool/ptc-dispatch":
            return data.name === startTool && !data.isError && !data.error
                ? acceptPreview(state, event, data.content)
                : state
        case "turn/end":
            if (!state.pending.length && !state.canvas?.reveal) return state
            return {
                ...state,
                pending: [],
                canvas: state.canvas && { ...state.canvas, reveal: false },
            }
```

</details>

**依据 4 · 源码核查**：[packages/dsh-plugin/index.js:135-149](https://github.com/DayuanJiang/next-ai-draw-io/blob/de622acf32337e7310ad6c5503300d78efd125f1/packages/dsh-plugin/index.js#L135-L149)

注册投影。

<details>
<summary>查看原文（15行）</summary>

```text
export const inject = ["sessionProjections"]

export async function apply(ctx) {
    await ctx.sessionProjections.register({
        key: projectionKey,
        stateVersion: 1,
        stateSchema,
        init: (_header, inheritedEventCount) => ({
            firstOwnSeq: inheritedEventCount,
            pending: [],
            canvas: null,
        }),
        apply: fold,
        wire: {
            viewSchema: canvasSchema,
```

</details>

**依据 5 · 源码核查**：[packages/dsh-plugin/client.js:75-86](https://github.com/DayuanJiang/next-ai-draw-io/blob/de622acf32337e7310ad6c5503300d78efd125f1/packages/dsh-plugin/client.js#L75-L86)

画布与重新加载。

<details>
<summary>查看原文（12行）</summary>

```text
        function Canvas({ t, useProjection }) {
            const canvas = useProjection?.(projectionKey)
            if (!canvas) return h("div", { style: emptyStyle }, t("empty"))
            const url = new URL(canvas.url)
            if (!canEmbed(url))
                return h("div", { style: emptyStyle }, t("localOnly"))
            return h("iframe", {
                // Each start_session result has a new seq: load the frame
                // again. A tab restored while the MCP server was down then
                // shows the canvas once the agent resumes the session.
                key: canvas.seq,
                src: url.href,
```

</details>

#### 缺口

- 多会话切换时实际选中哪份图稿未实测。
  **影响**：不能仅凭页签判断交接正确。
  **进一步探讨**：在两个会话分别放不同标记，核对窗口和分支。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 链接失效是否丢稿？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

链接失效只能证明原地址暂不可用。作者建议请求恢复。同仓 MCP 实现延迟写文件，用临时文件重命名分别保存图稿和历史；两个写入过程分开，不能据此认定它们总是一起恢复。补丁请求动态 latest，实际运行的服务未必与同仓快照相同。交付时应独立导出，再重新打开核对最后修改和历史版本。

#### 证据与依据

**依据 1 · 作者声明**：[packages/dsh-plugin/README.md:15-15](https://github.com/DayuanJiang/next-ai-draw-io/blob/de622acf32337e7310ad6c5503300d78efd125f1/packages/dsh-plugin/README.md#L15-L15)

作者恢复说明。

```text
Ask, for example, "Read this repo and draw its architecture". On a local DSH Web or Desktop client with the sidebar and session projection APIs (available in Desktop `0.2.2-rc.5`), the **Draw.io** tab opens when the agent starts or resumes the live canvas. You can return to it from the right-sidebar guide. Each conversation keeps its own canvas link. After restarting the MCP server, ask the agent to resume the saved diagram if the old canvas link stops responding.
```

**依据 2 · 源码核查**：[packages/mcp-server/src/persistence.ts:193-197](https://github.com/DayuanJiang/next-ai-draw-io/blob/de622acf32337e7310ad6c5503300d78efd125f1/packages/mcp-server/src/persistence.ts#L193-L197)

延迟落盘。

```text
        const previous = this.pending.get(sessionId)
        if (previous) clearTimeout(previous.timer)
        const timer = setTimeout(() => this.write(sessionId), this.delayMs)
        timer.unref()
        this.pending.set(sessionId, { xml, timer })
```

**依据 3 · 源码核查**：[packages/mcp-server/src/persistence.ts:234-241](https://github.com/DayuanJiang/next-ai-draw-io/blob/de622acf32337e7310ad6c5503300d78efd125f1/packages/mcp-server/src/persistence.ts#L234-L241)

主稿写入。

```text
            mkdirSync(this.dir, { recursive: true })
            // Write to a temporary file first so a crash never leaves half a file
            writeFileSync(`${path}.tmp`, entry.xml, "utf-8")
            renameSync(`${path}.tmp`, path)
            this.writeHistory(sessionId)
            if (isNew) this.removeOldest()
        } catch (error) {
            log.warn(`Auto-save failed for ${path}: ${error}`)
```

**依据 4 · 源码核查**：[packages/mcp-server/src/persistence.ts:265-271](https://github.com/DayuanJiang/next-ai-draw-io/blob/de622acf32337e7310ad6c5503300d78efd125f1/packages/mcp-server/src/persistence.ts#L265-L271)

历史写入。

```text
            }))
            const json = JSON.stringify(saved)
            writeFileSync(`${path}.tmp`, json, "utf-8")
            renameSync(`${path}.tmp`, path)
            this.historyKeys.set(sessionId, key)
        } catch (error) {
            log.warn(`Saving the History failed for ${path}: ${error}`)
```

**依据 5 · 源码核查**：[packages/dsh-plugin/cordis.patch.yml:17-20](https://github.com/DayuanJiang/next-ai-draw-io/blob/de622acf32337e7310ad6c5503300d78efd125f1/packages/dsh-plugin/cordis.patch.yml#L17-L20)

动态服务版本。

```text
        serverName: drawio
        transport: stdio
        command: npx
        args: ['-y', '@next-ai-drawio/mcp-server@latest']
```

#### 缺口

- 实际下载版本和中断时的最后写入未知。
  **影响**：无法保证最后一笔已保存。
  **进一步探讨**：记录实际服务版本，在副本上对照重启前后内容。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 本地使用承担什么？

**研究主题**：依赖、兼容与流程、采用判断、效果与总成本

#### 完整回答

仅建议同机 DSH 用户用非敏感副本试绘。客户端要求页面主机名属于本地名单且与画布不同源，远程访问可能只见提示。还需匹配投影和侧栏接口，首次使用可能下载服务。按一份人工修改后能重新打开的图计量，分记下载存储、模型调用与重画工时。单次查阅直接打开现成文件更简单。退出前导出并复读，再停用插件。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-plugin/client.js:13-13](https://github.com/DayuanJiang/next-ai-draw-io/blob/de622acf32337e7310ad6c5503300d78efd125f1/packages/dsh-plugin/client.js#L13-L13)

本地主机集合。

```text
        const loopback = new Set(["localhost", "127.0.0.1"])
```

**依据 2 · 源码核查**：[packages/dsh-plugin/client.js:67-81](https://github.com/DayuanJiang/next-ai-draw-io/blob/de622acf32337e7310ad6c5503300d78efd125f1/packages/dsh-plugin/client.js#L67-L81)

嵌入检查。

<details>
<summary>查看原文（15行）</summary>

```text
        function canEmbed(url) {
            // A loopback URL in a remote browser would reach a different computer.
            return (
                loopback.has(window.location.hostname) &&
                url.origin !== window.location.origin
            )
        }

        function Canvas({ t, useProjection }) {
            const canvas = useProjection?.(projectionKey)
            if (!canvas) return h("div", { style: emptyStyle }, t("empty"))
            const url = new URL(canvas.url)
            if (!canEmbed(url))
                return h("div", { style: emptyStyle }, t("localOnly"))
            return h("iframe", {
```

</details>

**依据 3 · 作者声明**：[packages/dsh-plugin/README.md:11-15](https://github.com/DayuanJiang/next-ai-draw-io/blob/de622acf32337e7310ad6c5503300d78efd125f1/packages/dsh-plugin/README.md#L11-L15)

运行条件和停用。

```text
Use the profile you start DSH with (`web` for `dsh web`). You need Node.js 18 or later; `npx` downloads the MCP server on first use. After installing, the plugin shows up under **Plugins** in the DSH web UI, where you can turn it off.

## Use

Ask, for example, "Read this repo and draw its architecture". On a local DSH Web or Desktop client with the sidebar and session projection APIs (available in Desktop `0.2.2-rc.5`), the **Draw.io** tab opens when the agent starts or resumes the live canvas. You can return to it from the right-sidebar guide. Each conversation keeps its own canvas link. After restarting the MCP server, ask the agent to resume the saved diagram if the old canvas link stops responding.
```

#### 缺口

- 网络与模型费用没有对照。
  **影响**：不承诺降低成本。
  **进一步探讨**：比较同一张图手工交接和会话交接所需时间及账单。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何检验交接？

**研究主题**：新假设与验证

#### 完整回答

可在交接表中分开记录会话地址、当前画面和重新打开的版本，避免把地址出现当成持久化成功。已经每次导出的团队可能无需额外字段。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-plugin/index.js:90-95](https://github.com/DayuanJiang/next-ai-draw-io/blob/de622acf32337e7310ad6c5503300d78efd125f1/packages/dsh-plugin/index.js#L90-L95)

地址更新没有保存确认。

```text
function acceptPreview(state, event, content) {
    const url = previewUrl(content)
    return url === null
        ? state
        : { ...state, canvas: { url, seq: event.seq, reveal: true } }
}
```

**依据 2 · 源码核查**：[packages/mcp-server/src/persistence.ts:234-241](https://github.com/DayuanJiang/next-ai-draw-io/blob/de622acf32337e7310ad6c5503300d78efd125f1/packages/mcp-server/src/persistence.ts#L234-L241)

持久化由独立过程负责。

```text
            mkdirSync(this.dir, { recursive: true })
            // Write to a temporary file first so a crash never leaves half a file
            writeFileSync(`${path}.tmp`, entry.xml, "utf-8")
            renameSync(`${path}.tmp`, path)
            this.writeHistory(sessionId)
            if (isNew) this.removeOldest()
        } catch (error) {
            log.warn(`Auto-save failed for ${path}: ${error}`)
```

#### 缺口

- 对减少误交付的帮助未测。
  **影响**：不算现有能力。
  **进一步探讨**：在断开、恢复与正常样例上比较误判率，不降即放弃。

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
