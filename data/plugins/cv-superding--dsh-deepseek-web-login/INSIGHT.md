# DSH DeepSeek Web 模型适配

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[bda16cd](https://github.com/cv-superding/dsh-deepseek-web-login/tree/bda16cd9fc3eb18c4a93f174573086983fac79fe)

<!-- BEGIN META -->
[![GitHub ★ 384](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=384&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/cv-superding/dsh-deepseek-web-login) [![npm 30d 9,088](https://img.shields.io/static/v1?label=npm+30d&message=9%2C088&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-deepseek-web-login) [![最新发布 2026-11-15](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-15&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-deepseek-web-login)
<!-- END META -->

> **功能**：将网页模型适配入口挂到 DSH。

> **亮点**：将网页模型适配入口挂到 DSH。 [Q01](#research-q01)

> **主要限制**：账务和部分输出不能由错误分类推断。[Q02](#research-q02)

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
  - [Q01 · 网页模型适配何时有价值？](#detail-section-11)
  - [Q02 · 如何识别响应错误与资源边界？](#detail-section-12)
  - [Q03 · 如何限定接入并验证退出？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要在 DSH 使用已授权模型的维护者

用提供方正式入口核模型结果。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 模型适配 | 装入 DSH 可选模型 | 仅用授权服务 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 和提供方允许的模型 | 必需 | 加载固定接线 | 回原工作流 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 隔离输入与宿主配置 | 对照目标与结果 |
| 退出 | 撤试用配置 | 核回原流程 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | DSH 和提供方允许的模型 | 宿主、操作及恢复复核 | 未实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 增量 | 将网页模型适配入口挂到 DSH。 | 实际收益未测 |

> **思考**：账务和部分输出不能由错误分类推断。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：将网页模型适配入口挂到 DSH。 [Q01](#research-q01)

取消归类与普通传输错误分开。附件处理与文本协议是两条边界，输入可以受服务缺失和恢复逻辑影响。旧稿讨论的媒体和上下文恢复，本轮不作真实会话试验，也不从模型普通响应推断图文完整。

<a id="detail-section-5"></a>

### 1.4 主要限制

账务和部分输出不能由错误分类推断。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

具备官方认可访问条件的维护者可先在离线替身观察。相比切出 Web 页面，固定入口朝同一 DSH 适配器提供模型和附件回执。若授权、输入完整性或清理不清楚，就维持原官方入口。 [Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定版本源码核查。现场运行、耗时、服务和成本未验证。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、src/index.ts、src/adapter.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅研究固定组件与已引证的直接依赖。
- 下一步：在仅用官方允许接口或离线替身时，可观察普通请求、取消和退出并回原服务。关插件尝试关闭浏览器传输，并安排远端会话清理；清理是异步尽力而为，不能作为删除完成的回执。若权限、数据处理或删留政策不确定，维持原官方入口。

**分析版本**

- **仓库**：[cv-superding/dsh-deepseek-web-login](https://github.com/cv-superding/dsh-deepseek-web-login)
- **版本号**：2.4.1（[固定提交 bda16cd](https://github.com/cv-superding/dsh-deepseek-web-login/tree/bda16cd9fc3eb18c4a93f174573086983fac79fe)）
- **版本日期**：2026-11-15（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

用模拟资源观测停止，按官方账务与留存核对。[Q03](#research-q03)

在仅用官方允许接口或离线替身时，可观察普通请求、取消和退出并回原服务。关插件尝试关闭浏览器传输，并安排远端会话清理；清理是异步尽力而为，不能作为删除完成的回执。若权限、数据处理或删留政策不确定，维持原官方入口。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 5 | 8048 | — | — | 126434 |
| .mjs | source | 41 | 3927 | 3034 | 626 | — |
| .js | source | 2 | 18582 | 13924 | 4757 | — |
| .ts | source | 34 | 24992 | 15635 | 8130 | — |
| .mjs | test | 88 | 24356 | 18668 | 3615 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-02），可前往 [GitHub Issues](https://github.com/cv-superding/dsh-deepseek-web-login/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：将网页模型适配入口挂到 DSH。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 网页模型适配何时有价值？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

已有授权的用户可以在 DSH 模型列表使用适配器，减少页面切换。宿主挂载不证明提供方允许该调用方式，服务状态和授权需独立确认。附件可选；缺附件服务时报出明确错误，而是否退化由调用层决定。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:3-6](https://github.com/cv-superding/dsh-deepseek-web-login/blob/bda16cd9fc3eb18c4a93f174573086983fac79fe/cordis.patch.yml#L3-L6)

挂载根适配器。

```text
- insert:
    - id: dsh-deepseek-web-login
      name: dsh-deepseek-web-login
      config: {}
```

**依据 2 · 源码核查**：[src/index.ts:915-930](https://github.com/cv-superding/dsh-deepseek-web-login/blob/bda16cd9fc3eb18c4a93f174573086983fac79fe/src/index.ts#L915-L930)

附件依赖与真实适配器注册。

<details>
<summary>查看原文（16行）</summary>

```text
    readImage: async (ref: any, signal?: AbortSignal) => {
      const attachments = ctx.get?.('attachments')
      if (!attachments || typeof attachments.readImage !== 'function') {
        throw new Error('attachment service unavailable (ctx.attachments)')
      }
      const stored = await attachments.readImage(ref, signal)
      return {
        data: stored.data,
        ...(stored.ref?.mediaType ? { mediaType: String(stored.ref.mediaType) } : {}),
        ...(stored.ref?.name ? { name: String(stored.ref.name) } : {}),
      }
    },
  })

  // 1) LLM 适配器：registerAdapter 内部走 ctx.effect（traceable 代理把副作用绑到本 fiber）
  ctx.llm.registerAdapter([PROVIDER], adapter)
```

</details>

#### 缺口

- 授权范围和实际可用性未核
  **影响**：同一模型名可能不代表提供方长期支持
  **进一步探讨**：用官方允许的普通替身核注册和可用性

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 如何识别响应错误与资源边界？

**研究主题**：功能与机制、缺陷与关键质疑、依赖、兼容与流程、工程质量与复用

#### 完整回答

取消归类与普通传输错误分开。附件处理与文本协议是两条边界，输入可以受服务缺失和恢复逻辑影响。旧稿讨论的媒体和上下文恢复，本轮不作真实会话试验，也不从模型普通响应推断图文完整。

#### 证据与依据

**依据 1 · 源码核查**：[src/adapter.ts:1696-1701](https://github.com/cv-superding/dsh-deepseek-web-login/blob/bda16cd9fc3eb18c4a93f174573086983fac79fe/src/adapter.ts#L1696-L1701)

固定代码区分取消与传输失败。

```text
      }
    } catch (error: any) {
      if (error instanceof AdapterLlmError) throw error
      if (options?.signal?.aborted) throw new AdapterLlmError('deepseek-web 请求被调用方取消', 'ABORTED', { cause: error })
      throw new AdapterLlmError(`deepseek-web 流失败：${error?.message ?? error}`, 'TRANSPORT', { cause: error })
    }
```

**依据 2 · 源码核查**：[src/index.ts:915-925](https://github.com/cv-superding/dsh-deepseek-web-login/blob/bda16cd9fc3eb18c4a93f174573086983fac79fe/src/index.ts#L915-L925)

附件服务读取需要宿主。

<details>
<summary>查看原文（11行）</summary>

```text
    readImage: async (ref: any, signal?: AbortSignal) => {
      const attachments = ctx.get?.('attachments')
      if (!attachments || typeof attachments.readImage !== 'function') {
        throw new Error('attachment service unavailable (ctx.attachments)')
      }
      const stored = await attachments.readImage(ref, signal)
      return {
        data: stored.data,
        ...(stored.ref?.mediaType ? { mediaType: String(stored.ref.mediaType) } : {}),
        ...(stored.ref?.name ? { name: String(stored.ref.name) } : {}),
      }
```

</details>

#### 缺口

- 重试后媒体或上下文是否完整未测
  **影响**：账务和部分输出不能由错误分类推断
  **进一步探讨**：脱离真实账户测试丢失附件、取消和不完整回复

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 如何限定接入并验证退出？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

在仅用官方允许接口或离线替身时，可观察普通请求、取消和退出并回原服务。关插件尝试关闭浏览器传输，并安排远端会话清理；清理是异步尽力而为，不能作为删除完成的回执。若权限、数据处理或删留政策不确定，维持原官方入口。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:2083-2085](https://github.com/cv-superding/dsh-deepseek-web-login/blob/bda16cd9fc3eb18c4a93f174573086983fac79fe/src/index.ts#L2083-L2085)

退出关闭登录窗口。

```text
    try {
      if (isLoginWindowOpen()) closeLoginWindow()
    } catch {}
```

**依据 2 · 源码核查**：[src/index.ts:2093-2102](https://github.com/cv-superding/dsh-deepseek-web-login/blob/bda16cd9fc3eb18c4a93f174573086983fac79fe/src/index.ts#L2093-L2102)

退出清理及传输关闭。

<details>
<summary>查看原文（10行）</summary>

```text
    try {
      disposeSessionReuse()
    } catch {}
    try {
      void sessionCleaner.flush()
    } catch {}
    try {
      void shutdownBrowserTransport()
    } catch {}
  }, 'dsh-deepseek-web-login: teardown')
```

</details>

#### 缺口

- 关闭资源、独立会话留存和来源费用未测
  **影响**：插件停用仍需核原服务记录
  **进一步探讨**：用模拟资源观测停止，按官方账务与留存核对

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
