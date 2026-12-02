# DSH Pilot 浏览器检查

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[a1dc0b3](https://github.com/guo6x/dsh-pilot/tree/a1dc0b37b492a4243ac8e95dabdcda9958414ac0)

<!-- BEGIN META -->
[![GitHub ★ 24](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=24&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/guo6x/dsh-pilot) [![npm 30d 2,629](https://img.shields.io/static/v1?label=npm+30d&message=2%2C629&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-pilot) [![最新发布 2026-08-17](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-17&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-pilot)
<!-- END META -->

> **功能**：为 DSH 加入浏览器工具与受控检查回执。

> **亮点**：为 DSH 加入浏览器工具与受控检查回执。 [Q01](#research-q01)

> **主要限制**：开始提交后有可能已改变页面。[Q02](#research-q02)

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
  - [Q01 · 它给自有页面检查增加什么？](#detail-section-11)
  - [Q02 · 宿主工具取消与完成怎么认？](#detail-section-12)
  - [Q03 · 如何判定值得长期使用？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要检查自有开发页面的 DSH 维护者

直接用浏览器开发工具和截图。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 浏览器工具 | 查看状态和断言 | 仅对受控页面 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 与测试浏览器 | 必需 | 加载固定接线 | 回原工作流 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 隔离输入与宿主配置 | 对照目标与结果 |
| 退出 | 撤试用配置 | 核回原流程 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | DSH 与测试浏览器 | 宿主、操作及恢复复核 | 未实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 增量 | 为 DSH 加入浏览器工具与受控检查回执。 | 实际收益未测 |

> **思考**：开始提交后有可能已改变页面。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：为 DSH 加入浏览器工具与受控检查回执。 [Q01](#research-q01)

宿主统一检查预先取消的模型请求，活动动作如何取消则要看执行函数。固定回执有结构化对象及文本展示，不能以操作结束表示所有界面状态都正确。浏览器池在插件生命周期退出时释放。

<a id="detail-section-5"></a>

### 1.4 主要限制

开始提交后有可能已改变页面。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

负责自有页面的 DSH 维护者可用普通本地页试观察。相比手工点击再记录，插件能把断言和状态回送会话。若目标、取消或浏览器释放不能核对，就退回手工浏览。 [Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定版本源码核查。现场运行、耗时、服务和成本未验证。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、src/index.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅研究固定组件与已引证的直接依赖。
- 下一步：选无敏感的本地页面，先核观察和断言，再对照原浏览器。若临时配置或浏览器池未顺利释放就停止试用，回手工复核。

**分析版本**

- **仓库**：[guo6x/dsh-pilot](https://github.com/guo6x/dsh-pilot)
- **版本号**：0.7.3（[固定提交 a1dc0b3](https://github.com/guo6x/dsh-pilot/tree/a1dc0b37b492a4243ac8e95dabdcda9958414ac0)）
- **版本日期**：2026-10-05（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

比启停前后窗口、资源和实际回执。[Q03](#research-q03)

选无敏感的本地页面，先核观察和断言，再对照原浏览器。若临时配置或浏览器池未顺利释放就停止试用，回手工复核。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 3 | 303 | 240 | 40 | — |
| .md | source | 5 | 551 | — | — | 6276 |
| .js | source | 3 | 3130 | 2923 | 161 | — |
| .jsx | source | 1 | 214 | 195 | 7 | — |
| .mjs | test | 1 | 310 | 261 | 23 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-02），可前往 [GitHub Issues](https://github.com/guo6x/dsh-pilot/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：为 DSH 加入浏览器工具与受控检查回执。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 它给自有页面检查增加什么？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

用户可从 DSH 发普通页面检查并收到结构化结果。条件等待和断言有明确成功/失败呈现，可以与手工浏览对照。操作是否满足业务需求仍需比对原页面和用户预期。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.js:1394-1420](https://github.com/guo6x/dsh-pilot/blob/a1dc0b37b492a4243ac8e95dabdcda9958414ac0/src/index.js#L1394-L1420)

页面条件和断言的回执。

<details>
<summary>查看原文（27行）</summary>

```text
            timeoutMs: args.timeout_ms,
          }))
        },
        value => [{ type: 'text', text: value.ok ? `condition met after ${value.waited}ms: [${value.title}](${value.url})` : `wait failed after ${value.waited ?? 0}ms: ${value.error}` }],
      ),
      define(
        'pilot_assert',
        'Check immediately whether all supplied page conditions are true: visible body text, a visible CSS selector, or part of the URL. Use after pilot_wait_for or an action to verify the expected result.',
        obj({
          text: str('Optional visible page text that must be present.'),
          selector: str('Optional CSS selector that must exist and be visible.'),
          url_includes: str('Optional URL substring that must be present.'),
        }),
        async (args, exec) => {
          if (![args.text, args.selector, args.url_includes].some(value => typeof value === 'string' && value.length > 0)) {
            throw new Error('provide at least one of text, selector, or url_includes')
          }
          const pilot = pool.for(exec.agent?.session?.id ?? 'default')
          return pilot.withOp(() => pilot.assert({
            text: args.text,
            selector: args.selector,
            urlIncludes: args.url_includes,
          }))
        },
        value => [{ type: 'text', text: value.ok ? `assertion passed: [${value.title}](${value.url})` : `assertion failed: ${value.error}` }],
      ),
      define(
```

</details>

#### 缺口

- 不同浏览器和等待条件未执行
  **影响**：条件可达不等于业务状态正确
  **进一步探讨**：用自有静态页面对照两个清晰状态

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 宿主工具取消与完成怎么认？

**研究主题**：功能与机制、工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

宿主统一检查预先取消的模型请求，活动动作如何取消则要看执行函数。固定回执有结构化对象及文本展示，不能以操作结束表示所有界面状态都正确。浏览器池在插件生命周期退出时释放。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.js:1208-1221](https://github.com/guo6x/dsh-pilot/blob/a1dc0b37b492a4243ac8e95dabdcda9958414ac0/src/index.js#L1208-L1221)

通用超时和已取消请求检查。

<details>
<summary>查看原文（14行）</summary>

```text
      description,
      parameters,
      timeoutMs: 60000,
      output: {
        schema: { type: 'object' },
        render(_args, value) {
          const blocks = render(value)
          return blocks.length > 0 ? blocks : [{ type: 'text', text: JSON.stringify(value) }]
        },
      },
      async execute(args, exec) {
        if (exec?.signal?.aborted) throw new Error('aborted')
        return execute(args, exec)
      },
```

</details>

**依据 2 · 源码核查**：[src/index.js:1474-1480](https://github.com/guo6x/dsh-pilot/blob/a1dc0b37b492a4243ac8e95dabdcda9958414ac0/src/index.js#L1474-L1480)

工具与浏览器池的释放。

```text
    ]
    for (const def of defs) {
      ctx.effect(() => tools.register(def), 'dsh-pilot: tool ' + def.name)
    }
  }

  ctx.effect(() => () => pool.disposeAll(), 'dsh-pilot: browser pool cleanup')
```

#### 缺口

- 在途动作的实际中止未验证
  **影响**：开始提交后有可能已改变页面
  **进一步探讨**：仅在离线自有页面模拟早停和关闭

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 如何判定值得长期使用？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

选无敏感的本地页面，先核观察和断言，再对照原浏览器。若临时配置或浏览器池未顺利释放就停止试用，回手工复核。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.js:1474-1480](https://github.com/guo6x/dsh-pilot/blob/a1dc0b37b492a4243ac8e95dabdcda9958414ac0/src/index.js#L1474-L1480)

撤装工具与浏览器池。

```text
    ]
    for (const def of defs) {
      ctx.effect(() => tools.register(def), 'dsh-pilot: tool ' + def.name)
    }
  }

  ctx.effect(() => () => pool.disposeAll(), 'dsh-pilot: browser pool cleanup')
```

#### 缺口

- 关闭时的会话和浏览器资源未测
  **影响**：缓存可能增加数据留存
  **进一步探讨**：比启停前后窗口、资源和实际回执

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
