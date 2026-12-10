# Study Mate

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[f281cbf](https://github.com/Miaotofu01/Study-Mate/tree/f281cbf78eb36ca769fee0d407ddc59aee9ffc9d)

<!-- BEGIN META -->
[![GitHub ★ 1,648](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C648&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Miaotofu01/Study-Mate) [![npm 30d 6,507](https://img.shields.io/static/v1?label=npm+30d&message=6%2C507&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@yunmiao/studymate) [![最新发布 2026-11-25](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-25&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@yunmiao/studymate)
<!-- END META -->

> **功能**：在 DSH 中组织自学课程、阅读课件、作答和答疑，并保存学习进度与笔记。

> **亮点**：把课程、作答和真实答疑会话接进同一学习流程。学习预设限定工具作用域，独立笔记保存时可观察到版本冲突。[Q01](#research-q01) [Q03](#research-q03)

> **主要限制**：直接目标有真实路径校验，按节点读取题库的派生文件未执行同等校验。只对受控学习目录采用该功能；实验需单独确认宿主隔离，课程导出也不能代替独立笔记备份。[Q02](#research-q02) [Q05](#research-q05)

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
  - [Q01 · 用户如何进入课程与答疑，少做哪一步？](#detail-section-11)
  - [Q02 · 工作区路径约束与实验执行边界是什么？](#detail-section-12)
  - [Q03 · 笔记冲突会发生什么，哪些记录不应混用？](#detail-section-13)
  - [Q04 · 阅读代码块空行修订增加什么？](#detail-section-14)
  - [Q05 · 怎样判断值得继续用，怎样保留成果退出？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：自学数学或计算机课程的人可在 DSH 学习预设中安排一课、阅读、作答，再用宿主会话追问。

人工计划需要分别打开资料、笔记和对话并传递上下文。该插件把这些阶段组织在学习工作区和 DSH 界面。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 学习预设 | 组织课程与课件 | 配置宿主和工作区 |
| 答疑会话 | 继续询问课程问题 | 需要宿主会话服务 |
| 独立笔记 | 保存资源与布局 | 版本冲突要单独处理 |
| 课件实验 | 按课程运行选定实验 | 需可信代码和受控运行环境 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| Node 24 与兼容 DSH Web | 宿主必需 | 加载预设与阅读端 | 核对 profile 和浏览器状态 |
| 配置好的学习工作区 | 文件任务必需 | 存放课程、课件和进度 | vault 无工作区时拒绝定位 |
| 可用宿主会话服务 | 答疑需要 | 创建真实答疑会话 | 继续使用课件并独立保存问题 |
| 可信课程程序与受控环境 | 实验需要 | 运行用户选定实验 | 只阅读与记录 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 配置 | 学习者确认工作区并选学习模式 | 课件可打开 |
| 学习 | 作答并用独立答疑会话追问 | 草稿、课程数据和对话各自可回读 |
| 复测 | 用未见题与人工学习对照 | 记录真实用量和结果 |
| 退出 | 保留课程副本并核对独立笔记 | 离开插件后仍能查已确认产物 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 本地运行及模型账号成本未知 | 核对宿主、资料和工作区 | 未测配置时长 |
| 持续 | 答疑与实验可能增加资源 | 复测、检查草稿和冲突 | 净学习收益未知 |
| 退出 | 保存副本所需存储 | 对照课件与笔记 | 恢复耗时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 课程答疑 | 独立宿主会话与预设 | 掌握量及复学频率 |
| 笔记管理 | 保存冲突可识别 | 关闭后草稿完整性 |
| 代码可读性 | 空行占位机制 | 各宿主视觉体验 |

> **思考**：直接目标有真实路径校验，按节点读取题库的派生文件未执行同等校验。只对受控学习目录采用该功能；实验需单独确认宿主隔离，课程导出也不能代替独立笔记备份。[Q02](#research-q02) [Q05](#research-q05)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把课程、作答和真实答疑会话接进同一学习流程。学习预设限定工具作用域，独立笔记保存时可观察到版本冲突。[Q01](#research-q01) [Q03](#research-q03)

vault 在直接取址与普通数据域上分层，但按节点读取题库仅可确认目录定位步骤有覆盖差异，最终文件未调用相同校验。笔记版本检查与代码行样式各自独立。[Q02](#research-q02) [Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-5"></a>

### 1.4 主要限制

直接目标有真实路径校验，按节点读取题库的派生文件未执行同等校验。只对受控学习目录采用该功能；实验需单独确认宿主隔离，课程导出也不能代替独立笔记备份。[Q02](#research-q02) [Q05](#research-q05)

<a id="detail-section-6"></a>

### 1.5 使用建议

先试读一课并核对笔记的实际保存状态，再用未见题检查收益。实验来源、费用或退出方式不清时，仅保留阅读和记录。[Q05](#research-q05)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码确认学习入口和笔记冲突路径。新版直接目标新增工作区地址判断，按节点读取的派生文件还缺同等校验。实际课程效果、文件系统覆盖与笔记恢复未验证。

- 已检查：作者 README、包清单、源码路径 README.md、bin/dsh-plugin.ts、lib/tools/index.ts、lib/host/vault.ts、lib/paths.ts、lib/lab/sandbox.ts、lib/notes/route.ts、client/notes/persistence.js、lib/client.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包与代表性源码，未执行插件、课程代码、浏览器测试或真实宿主验收。
- 下一步：在兼容宿主做课件阅读与未见题对照，并分开核对课程导出、笔记冲突和恢复。

**分析版本**

- **仓库**：[Miaotofu01/Study-Mate](https://github.com/Miaotofu01/Study-Mate)
- **版本号**：2.1.0（[固定提交 f281cbf](https://github.com/Miaotofu01/Study-Mate/tree/f281cbf78eb36ca769fee0d407ddc59aee9ffc9d)）
- **版本日期**：2026-12-05（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

材料与答疑原位连接可能减少切换并让复习更连续。用相同努力和未见题复测比较，若只增加答疑轮次或没有学习收益，则暂缓采用。[Q05](#research-q05)

在兼容宿主做课件阅读与未见题对照，并分开核对课程导出、笔记冲突和恢复。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 80 | 17081 | — | — | 344624 |
| .mjs | source | 24 | 4102 | 2982 | 889 | — |
| .ts | source | 88 | 26940 | 18621 | 6318 | — |
| .jsx | source | 20 | 4992 | 4394 | 355 | — |
| .js | source | 20 | 13710 | 10343 | 2584 | — |
| .mjs | test | 146 | 57937 | 46823 | 6917 | — |
| .js | example | 2 | 586 | 414 | 135 | — |
| .mjs | example | 16 | 2479 | 1816 | 511 | — |
| .md | test | 1 | 279 | — | — | 13391 |

</details>

**活跃度**

[![Issue 未关闭 17](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=17&color=737b86&logo=github)](https://github.com/Miaotofu01/Study-Mate/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 51](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=51&color=737b86&logo=github)](https://github.com/Miaotofu01/Study-Mate/issues?q=is%3Aissue+created%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z) [![近30天关闭 58](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=58&color=737b86&logo=github)](https://github.com/Miaotofu01/Study-Mate/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：自学者能怎样在 DSH 完成一节课并保留学习记录，本次工作区边界与阅读渲染变化具体改善了什么？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 用户如何进入课程与答疑，少做哪一步？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

固定插件安装在 DSH Web 后可注册学习与答疑模式。学习工具由预设作用域挂载，配置目录中的课程用于阅读和学习任务，普通对话不会因为装包就获得整套学习工具。浏览器端可以调用宿主答疑会话路由，宿主使用实际答疑预设建会话。文件中组织的课件、题目与课程进度形成下次学习的接续点，问答成为可追踪的宿主会话。相对于手工在笔记、题目和聊天之间传递上下文，主要增量是把课程组织、作答和答疑接进一个 DSH 工作流程。使用者仍需主动选择课程与预设；宿主资源不足、工作区未配置或预设注册失败都会妨碍完整流程。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:59-65](https://github.com/Miaotofu01/Study-Mate/blob/f281cbf78eb36ca769fee0d407ddc59aee9ffc9d/README.md#L59-L65)

作者描述学习工作区与阅读入口。

````text
dsh plugin --profile desktop update @yunmiao/studymate@latest
```
- **第一次学习**：新建会话时选「学习模式」，说一句「我想学 [某个科目]」。学习数据直接写进配置好的学习工作区（暂存模式已删，没有"收尾问落点再搬一次"这一步）。
- **还没想好学什么**：在学习对话里说「我不知道学什么，帮我选方向」，可选探索后再决定是否开课；已有明确科目或恢复学习直接走原流程。
- **学习工作区默认在 `~/StudyMate`，所有课件与记忆均存放在工作区**；已有配置会沿用。
- **阅读在 DSH 的阅读端**：装好后新建会话时选「学习模式」，从侧边栏切到阅读端就能读课件、作答、搜资料——页面由阅读端实时渲染，不再预生成 HTML。

````

**依据 2 · 源码核查**：[bin/dsh-plugin.ts:126-164](https://github.com/Miaotofu01/Study-Mate/blob/f281cbf78eb36ca769fee0d407ddc59aee9ffc9d/bin/dsh-plugin.ts#L126-L164)

学习与答疑预设注册，区分预设作用域与主宿主。

<details>
<summary>查看原文（39行）</summary>

```text
  if (!profile || !ctx.agentPresets?.register) {
    startupFailure = '当前 DSH 不支持原生插件接口（需要 0.1.7-alpha.1+）';
    console.warn(`StudyMate：${startupFailure}；已跳过原生加载。旧版请使用 npx -y @yunmiao/studymate@latest install。`);
  } else {
    try {
      // installPayload 在 bin/studymate.mjs（本次不迁）：TS 从 JS 里推断出「四个必填参数」，
      // 而 native 启动本来就只传这三个（其余由它自己探测/默认）。断言只影响类型，运行期一字未改。
      const { registration } = installPayload({
        native: true, profile: profile.name, dshHome: profile.home,
      } as Parameters<typeof installPayload>[0]);
      // `!`：ctx.effect 缺失时的 TypeError 由下面的 catch 兜住（与迁移前同一条路径）
      await ctx.effect!(() => ctx.agentPresets!.register(registration.config));
      // 「答疑模式」是第二条预设，自己的 effect、自己的 disposer。`installPayload` 一次产出
      // 两条（学习 + 答疑），这里各注册各的——缺了它（老包）只少一条预设，学习的照常。
      if (registration.qaConfig !== undefined) {
        await ctx.effect!(() => ctx.agentPresets!.register(registration.qaConfig));
      }
    } catch (error) {
      startupFailure = error instanceof Error ? error.message : String(error);
      // Startup may report a problem, but must not migrate profile ownership.
      console.warn(`StudyMate：已跳过原生加载。${startupFailure}`);
    }
  }

  // ── 宿主层（#138）──────────────────────────────────────────────────────
  // 导出的任务类型、任务域那条阅读端路由与销毁回执、实验域的任务类型与台账收尾、文件监听
  // ——这些是进程级的东西，注册在**插件所在的 profile 根**上。具体注册什么在
  // `lib/tools/index.ts` 的 `registerStudyMateHost` 里，这个文件不认识任何工具。
  //
  // **原生工具不在这里**：九个学习工具 + 五个 `studymate_task_*` + 一个 `studymate_lab_run`
  // 由「学习模式」预设那条插件行（`@yunmiao/studymate/learning-preset`）注册进**预设作用域**
  // ——落在 profile 根会让同一个 profile 里每个预设的会话都看见它们（#87 那条已知偏离）。
  //
  // 模块在这里 await 加载（不是丢一个浮动 Promise）：apply 返回时这些已经挂好；这个文件也可能
  // 被单独拷出去跑（那时 ctx 没有 inject），所以加载放在 inject 判断之后。
  if (typeof ctx.inject !== 'function') return;
  try {
    const { registerStudyMateHost } = await import('../lib/tools/index.ts');
    registerStudyMateHost(ctx as unknown as Parameters<typeof registerStudyMateHost>[0]);
```

</details>

**依据 3 · 源码核查**：[bin/dsh-plugin.ts:345-359](https://github.com/Miaotofu01/Study-Mate/blob/f281cbf78eb36ca769fee0d407ddc59aee9ffc9d/bin/dsh-plugin.ts#L345-L359)

作答、标注、实验与真实答疑宿主会话各自接线。

<details>
<summary>查看原文（15行）</summary>

```text
  import('../lib/attempts-route.ts').then((module) => module.registerAttemptRoutes(ctx), (error) => { console.warn(`StudyMate：作答数据路由没挂上。${error instanceof Error ? error.message : String(error)}`); });

  // 课件页标注（ADR-0021）：作答数据族的第二个文件，路径、方法、请求体、状态码映射都在
  // lib/annotations-route.ts 里，这里同样只挂一行（注释见那段文件头）。
  import('../lib/annotations-route.ts').then((module) => module.registerAnnotationRoutes(ctx), (error) => { console.warn(`StudyMate：课件标注路由没挂上。${error instanceof Error ? error.message : String(error)}`); });

  // 实验代跑（#77）：学生按「跑一次」→ POST /api/studymate/lab-run。计划与执行与原生工具
  // studymate_lab_run 共用一份实现，这里也只挂一行。
  import('../lib/lab/route.ts').then((module) => module.registerLabRoute(ctx), (error) => { console.warn(`StudyMate：实验代跑路由没挂上。${error instanceof Error ? error.message : String(error)}`); });

  // 答疑会话（#105）：POST /api/studymate/qa/session —— 阅读端请宿主半按「答疑模式」预设建一条
  // 真会话。问答域现在只有这一条路由：#107 把「面板自己调模型」那条旧路由（POST /api/studymate/ask）
  // 与它那份上下文组装一并退役了。具体实现在 lib/ask/**，这个文件不认识它的形状（与上面两条同一种姿势）。
  void import('../lib/ask/index.ts').then(({ registerAskSessionRoute }) => registerAskSessionRoute(ctx)).catch((error) => { console.warn(`StudyMate：答疑会话路由挂不上。${error instanceof Error ? error.message : String(error)}`); });

```

</details>

**依据 4 · 源码核查**：[lib/tools/index.ts:142-169](https://github.com/Miaotofu01/Study-Mate/blob/f281cbf78eb36ca769fee0d407ddc59aee9ffc9d/lib/tools/index.ts#L142-L169)

学习作用域注册具体工具。

<details>
<summary>查看原文（28行）</summary>

```text
export function registerStudyMateTools(ctx: StudyPluginContext): void {
  if (typeof ctx.tools?.register !== 'function') {
    throw new Error('当前宿主没有 ctx.tools：StudyMate 的原生工具注册不了'
      + '（需要带 tools 服务的 0.1.7-alpha.1+ 组合）');
  }
  // ↓↓↓ #69 / #70 / #73 / #74 往这里各加一行（各子系统在自己的目录里导出 registerXxx） ↓↓↓
  registerContextTools(ctx);
  registerValidatorTools(ctx);
  registerRewriteTools(ctx);
  registerExportTool(ctx);
  // #125 核验域：studymate_verify_sources 把「资源清单」里的链接探一遍（并发取、先定路由表、
  // 结果留缓存，再核只补增量）。同一个姿势：注册点把造工具能力递进去，核验域不 import 工具域。
  registerReachTools(ctx, { registerStudyTool });
  // #73 任务模型：五个 studymate_task_* 工具（阅读端那条进度路由是宿主层，见下面）。
  // 任务域不 import 工具域，所以把「造工具」这件事当参数递进去——域图上只有 tools → tasks
  // 一条边。别的子系统照这个姿势加：自己的目录里导出 registerXxx(ctx)。
  registerTaskToolSpecs(ctx, { registerStudyTool });
  // #77 判分三轨的第三轨：studymate_lab_run 把交付物题里声明的命令在 lab 目录里代跑一遍，
  // 真实输出原样进作答数据（长命令走上面那套任务模型）。同一个姿势：注册点注入造工具能力。
  registerLabToolSpecs(ctx, { registerStudyTool });
  // ↑↑↑ 加完为止：不要动 bin/dsh-plugin.ts，也不要在这里写具体工具 ↑↑↑
}

/**
 * **宿主层**：注册进插件所在的 **profile 根**——这些不是「某个会话的工具面」，是进程级的东西。
 *
 * 四件：导出的任务类型、任务域那条阅读端路由与销毁回执、实验域的任务类型与台账收尾、
 * 文件监听（工作区一变就往通知总线上发一条；推给打开的页面由 `bin/dsh-plugin.ts` 那条 SSE
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 工作区路径约束与实验执行边界是什么？

**研究主题**：依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

直接给出文件目标的读取会经 vault 的地址校验。它要求工作区已配置、归一化路径在根内，并再做真实路径包含判断。真实路径函数会逐级查找能解析的最近祖先，并补回其余路径，因此没有直接解析出叶子时，成功只说明祖先所处位置符合边界。普通存在目标的真实路径判断不能推广为每个派生文件都已逐一验证。

按节点读取题库有另一条流程。传入现有目录时，目录定位会调用统一校验；按科目标识定位时，使用科目目录辅助函数。找到课程目录后，派生出的题库文件直接交给通用读取函数，未在读这一叶子文件之前再次执行同一真实路径检查。相比只检查目录，新版有明确改进，但两个读取分支的最终文件校验覆盖不同。部署判断应保守，仅对受控、可审计的学习目录使用，不将该模块描述为完整文件访问边界。

实验另有宿主路由和运行环境。代码约束与试用目录权限是两层条件；课程程序不能据此视为具备操作系统级隔离。只需阅读、作答与笔记的人可以不启用实验。

#### 证据与依据

**依据 1 · 源码核查**：[lib/host/vault.ts:455-484](https://github.com/Miaotofu01/Study-Mate/blob/f281cbf78eb36ca769fee0d407ddc59aee9ffc9d/lib/host/vault.ts#L455-L484)

直接目标经配置、归一化和真实路径边界判断。

<details>
<summary>查看原文（30行）</summary>

```text
  const resolveTarget = (target: string): string => {
    const base = rejectIllegalTargetName(target);
    const workspace = facts().path;
    if (workspace === '') {
      throw new PathViolationError({
        basename: base,
        why: '还没有配置学习工作区，先跑一次 npx @yunmiao/studymate install',
      });
    }
    const resolved = path.isAbsolute(target)
      ? path.normalize(target)
      : path.resolve(workspace, target);
    if (!isWithin(workspace, resolved)) {
      throw new PathViolationError({
        basename: base,
        why: '解出来的路径不在学习工作区目录之内',
      });
    }
    if (realRootCache === undefined) {
      // `facts()` 在实例生命周期内只算一次（factsCache），workspace 不会变，真身根随之算一次即可；
      // 缓存挂在本闭包里、不进模块级全局状态——换一个 vault 实例就是一份新缓存。
      realRootCache = realPathOf(workspace);
    }
    if (!isWithinReal(realRootCache, resolved)) {
      throw new PathViolationError({
        basename: base,
        why: '真身（解掉链接 / 联接之后）跑出了学习工作区目录',
      });
    }
    return resolved;
```

</details>

**依据 2 · 源码核查**：[lib/paths.ts:47-60](https://github.com/Miaotofu01/Study-Mate/blob/f281cbf78eb36ca769fee0d407ddc59aee9ffc9d/lib/paths.ts#L47-L60)

直接解析失败时逐级查找，返回可解析的最近祖先加剩余路径。

<details>
<summary>查看原文（14行）</summary>

```text
export function realPathOf(target: string): string | null {
  let current = path.resolve(target);
  const tail: string[] = [];
  for (;;) {
    try {
      const real = fs.realpathSync(current);
      return tail.length === 0 ? real : path.join(real, ...tail);
    } catch {
      const parent = path.dirname(current);
      if (parent === current) return null; // 走到根都不存在
      tail.unshift(path.basename(current));
      current = parent;
    }
  }
```

</details>

**依据 3 · 源码核查**：[lib/host/vault.ts:291-302](https://github.com/Miaotofu01/Study-Mate/blob/f281cbf78eb36ca769fee0d407ddc59aee9ffc9d/lib/host/vault.ts#L291-L302)

科目标识经科目目录辅助函数定位。

<details>
<summary>查看原文（12行）</summary>

```text
function requireSubjectDir(subject: string): string {
  const workspace = resolveWorkspace();
  if (workspace === '') {
    throw new Error('读不了这个域：没找到学习工作区——`~/.dsh/studymate-config.yaml` 里没有 '
      + 'workspace。先跑一次 npx @yunmiao/studymate install。');
  }
  if (subject === '' || subject.includes('/') || subject.includes('\\') || subject.includes('..')) {
    throw new Error(`科目名「${subject}」不合法：它就是 subjects/ 下那个目录名，不能为空、不能带分隔符或 ..`);
  }
  const dir = path.join(workspace, '.learning', SUBJECT_DIR, subject);
  if (!isDirectory(dir)) throw new Error(`没有这个科目：${dir} 不是一个目录`);
  return dir;
```

</details>

**依据 4 · 源码核查**：[lib/host/vault.ts:313-321](https://github.com/Miaotofu01/Study-Mate/blob/f281cbf78eb36ca769fee0d407ddc59aee9ffc9d/lib/host/vault.ts#L313-L321)

已有目录位置先受 gate 校验；由标识查找使用另一辅助分支。

```text
function lessonDirOf(target: string, gate: (dir: string) => string): string | null {
  if (isDirectory(target)) {
    const dir = gate(target);
    return isDirectory(path.join(dir, 'lessons')) ? path.join(dir, 'lessons') : dir;
  }
  const dir = requireSubjectDir(target);
  if (isDirectory(path.join(dir, 'lessons'))) return path.join(dir, 'lessons');
  return isDirectory(dir) ? dir : null;
}
```

**依据 5 · 源码核查**：[lib/host/vault.ts:589-604](https://github.com/Miaotofu01/Study-Mate/blob/f281cbf78eb36ca769fee0d407ddc59aee9ffc9d/lib/host/vault.ts#L589-L604)

比较两条分支，按节点只对目录定位作判断，直接定位分支显式校验最终目标。

<details>
<summary>查看原文（16行）</summary>

```text
        const wantsNode = optionString(options, 'node');
        if (wantsNode !== '') {
          const dir = lessonDirOf(target, resolveTarget);
          if (dir === null) throw new Error(`定位不到科目「${target}」的 lessons/ 目录：题库与课件都在那一层`);
          const file = path.join(dir, `${lessonNumberOf(dir, wantsNode)}-${wantsNode}.quiz.json`);
          const view = readFileView(file);
          if (!view.present) return { ...view, value: null, error: null };
          try {
            return { ...view, value: JSON.parse(view.text), error: null };
          } catch (error) {
            return { ...view, value: null, error: error instanceof Error ? error : new Error(String(error)) };
          }
        }
        const file = resolveTarget(target);
        const view = readFileView(file);
        if (!view.present) return { ...view, value: null, error: null };
```

</details>

**依据 6 · 源码核查**：[lib/host/vault.ts:98-109](https://github.com/Miaotofu01/Study-Mate/blob/f281cbf78eb36ca769fee0d407ddc59aee9ffc9d/lib/host/vault.ts#L98-L109)

通用文件读取处理结果和 IO 错误，不含额外路径校验。

<details>
<summary>查看原文（12行）</summary>

```text
function readFileView(file: string): FileView {
  try {
    const raw = fs.readFileSync(file);
    return { file, present: true, text: raw.toString('utf8'), bytes: raw.byteLength };
  } catch (error) {
    // ENOENT / EISDIR 是「没有这份东西」，交给调用方决定怎么报；别的（EACCES 之类）是真故障
    const code = (error as NodeJS.ErrnoException).code;
    if (code === 'ENOENT' || code === 'EISDIR' || code === 'ENOTDIR') {
      return { file, present: false, text: '', bytes: 0 };
    }
    throw new Error(`读不了 ${file}：${(error as Error).message}`);
  }
```

</details>

**依据 7 · 源码核查**：[bin/dsh-plugin.ts:347-353](https://github.com/Miaotofu01/Study-Mate/blob/f281cbf78eb36ca769fee0d407ddc59aee9ffc9d/bin/dsh-plugin.ts#L347-L353)

实验为独立路由，与原生工具共享执行实现。

```text
  // 课件页标注（ADR-0021）：作答数据族的第二个文件，路径、方法、请求体、状态码映射都在
  // lib/annotations-route.ts 里，这里同样只挂一行（注释见那段文件头）。
  import('../lib/annotations-route.ts').then((module) => module.registerAnnotationRoutes(ctx), (error) => { console.warn(`StudyMate：课件标注路由没挂上。${error instanceof Error ? error.message : String(error)}`); });

  // 实验代跑（#77）：学生按「跑一次」→ POST /api/studymate/lab-run。计划与执行与原生工具
  // studymate_lab_run 共用一份实现，这里也只挂一行。
  import('../lib/lab/route.ts').then((module) => module.registerLabRoute(ctx), (error) => { console.warn(`StudyMate：实验代跑路由没挂上。${error instanceof Error ? error.message : String(error)}`); });
```

**依据 8 · 源码核查**：[lib/lab/sandbox.ts:152-156](https://github.com/Miaotofu01/Study-Mate/blob/f281cbf78eb36ca769fee0d407ddc59aee9ffc9d/lib/lab/sandbox.ts#L152-L156)

源码明确运行约束与操作系统强隔离的不同范围。

```text
     · `HOME` / `TMPDIR` 被指到本次运行专用的临时目录（`runner.ts`），孩子的 `~` 不是学生的 `~`；
     · 跑完把**真实退出码与真实输出原样**记进作答数据——越界的痕迹留在那里面，人看得见。

   真要做强隔离得靠 OS 机制（bubblewrap / sandbox-exec / Job Object），那是另一张票的事，
   不在这张的范围里。 */
```

#### 缺口

- 节点题库派生目标在不同宿主文件系统上的行为没有独立运行证据
  **影响**：不能承诺对最终文件实行与直接读取同等的真实路径核查
  **进一步探讨**：在受控工程目录内对派生文件接入统一校验，并由维护者作文件访问边界审查
- 实验运行环境及目标宿主隔离未验收
  **影响**：不能将静态参数和目录检查解释成强隔离
  **进一步探讨**：仅核对受支持宿主的运行边界与可信课程程序的最小验收

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 笔记冲突会发生什么，哪些记录不应混用？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

无界笔记具有独立的 DSH 数据写入路由，与课程工作区和资料文件各自保留。对画布布局和笔记资源都发送预期版本，浏览器保存时使用上次确认的版本；服务端冲突被保留为冲突状态，浏览器停止自动覆盖，界面可保留草稿及当前版本用于比较。这意味着同一用户多页编辑需要等待实际确认；课程里发生的变化也不能仅用笔记面板的保存状态判断。该结构优于毫无对账的信息覆盖，但不能从一个冲突分支推出任何浏览器关闭或崩溃情况下草稿都能取回。完成试用前应按使用方式检查最近一次可读的课程记录与笔记草稿。

#### 证据与依据

**依据 1 · 源码核查**：[bin/dsh-plugin.ts:365-367](https://github.com/Miaotofu01/Study-Mate/blob/f281cbf78eb36ca769fee0d407ddc59aee9ffc9d/bin/dsh-plugin.ts#L365-L367)

独立笔记数据域挂载。

```text
  // 无界笔记（#268）：独立 DSH 数据域，不复用学习工作区或 reference 的写入路径。
  // 自己注入 connection；源码缺失/服务不支持时只让笔记显示不可用，不拖垮学习预设。
  void import('../lib/notes/route.ts').then(({ registerNotesRoute }) => registerNotesRoute(ctx)).catch((error) => { console.warn(`StudyMate：无界笔记数据路由没挂上。${error instanceof Error ? error.message : String(error)}`); });
```

**依据 2 · 源码核查**：[lib/notes/route.ts:153-172](https://github.com/Miaotofu01/Study-Mate/blob/f281cbf78eb36ca769fee0d407ddc59aee9ffc9d/lib/notes/route.ts#L153-L172)

两类写入接收预期版本。

<details>
<summary>查看原文（20行）</summary>

```text
    const record = body as Record<string, unknown>;
    const operation = record.operation;
    if (operation === 'resource') {
      const result = writeNotesResource({
        home,
        resource: record.resource,
        expectedVersion: record.expectedVersion as string | null | undefined,
      });
      if (!result.ok) {
        return Response.json(errorBody(result.code, result.message, result.extra ?? {}), { status: result.status });
      }
      return Response.json({ ok: true, resource: result.value.resource, version: result.value.version }, { status: 200 });
    }
    if (operation === 'layout') {
      const result = writeNotesLayout({
        home,
        layout: record.layout,
        expectedVersion: record.expectedVersion as string | null | undefined,
      });
      if (!result.ok) {
```

</details>

**依据 3 · 源码核查**：[client/notes/persistence.js:686-705](https://github.com/Miaotofu01/Study-Mate/blob/f281cbf78eb36ca769fee0d407ddc59aee9ffc9d/client/notes/persistence.js#L686-L705)

保存链按该项目的基础版本提交。

<details>
<summary>查看原文（20行）</summary>

```text
    const expectedVersion = chain.baseVersion ?? null
    const gen = generation
    chain.saving = true
    chain.state = SaveState.SAVING
    chain.error = null
    chain.conflict = null
    emit()

    let request
    try {
      request = chain.key === LAYOUT_KEY
        ? transport.saveLayout(submitted, expectedVersion)
        : transport.saveResource(submitted, expectedVersion)
    } catch (error) {
      request = Promise.reject(error)
    }
    const tracked = Promise.resolve(request)
    chain.inFlight = { fingerprint: submittedFingerprint, promise: tracked }
    pendingRequests.add(tracked)

```

</details>

**依据 4 · 源码核查**：[client/notes/persistence.js:718-733](https://github.com/Miaotofu01/Study-Mate/blob/f281cbf78eb36ca769fee0d407ddc59aee9ffc9d/client/notes/persistence.js#L718-L733)

冲突时停止自动覆盖并保留冲突状态。

<details>
<summary>查看原文（16行）</summary>

```text
        schedule(chain)
      }
    } catch (error) {
      if (disposed || gen !== generation) return
      // 在途期间可能已有下一轮 debounce：失败即取消，草稿仍保留。
      clearTimer(chain)
      if (error && error.code === 'version-conflict') {
        chain.state = SaveState.CONFLICT
        chain.conflict = { current: error.current ?? null, version: error.version ?? null }
        chain.error = error
        // 冲突必须停下：不自动覆盖、不偷换 base。草稿保留。
      } else {
        chain.state = SaveState.ERROR
        chain.error = error
        // 失败保留草稿，可显式重试。
      }
```

</details>

#### 缺口

- 多客户端冲突和关闭恢复未验收
  **影响**：不能把浏览器草稿等同正式落盘或完全可回收
  **进一步探讨**：在自用副本核对两页并发保存和关闭后的最近草稿

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 阅读代码块空行修订增加什么？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

这次渲染增量属于代码示例的读法。每一行由一个单独的块元素显示，代码里的空行也需要占一行；固定样式为每个行元素设置由代码字号和行高导出的最小高度。序号会继续为每行编号，因此空占位可减少代码与行号错位。它不改变代码文本，也不修改执行内容、课程大纲或试题，读者可直接比较含空行的示例在不同字号下是否对齐。

#### 证据与依据

**依据 1 · 源码核查**：[lib/client.js:635-652](https://github.com/Miaotofu01/Study-Mate/blob/f281cbf78eb36ca769fee0d407ddc59aee9ffc9d/lib/client.js#L635-L652)

阅读 CSS 使用相同的字号和行高标记为代码行留高；命令、注释和输出只做样式分类。

<details>
<summary>查看原文（18行）</summary>

```text
  flex: 1 1 auto; min-width: 0; margin: 0; padding: 10px 14px; overflow-x: auto;
  padding-inline-start: calc(14px - var(--smb-code-marker-space));
  font-family: var(--smb-mono); font-size: var(--smb-fs-code); line-height: var(--smb-lh-code);
}
/* 三档行：命令比输出亮一档、垫一条极淡的命令带；注释比输出暗一档；其余是输出（默认档）。
   档位由渲染层按行首前缀判（> 命令 / # 注释 / 其余输出），**文本一字不动**，只加呈现。
   三档的颜色在 token 块里按「主文字色往页面底混」取（--smb-code-out / --smb-code-cmt），
   相邻两档的对比度差 ≥ 20%——挑现成档在亮色下会塌成同一支灰，见 token 块那段注释。
   整宽对齐正文列：块是普通块级 div，行不写 fit-content 之类贴合内容的宽度。 */
/* 空行也得占一行的高度：每一行是**独立的块级 span**，空行的 span 里没有字，块级空元素的高度
   就是 0——代码里的空行被压掉、不占位，而行号槽那边照常编号（号是纯文本，行行都有字），
   于是整列比代码长出一截，多出来的号挂在代码下方（实测 9 行的块里 3 个空行：屏幕上只看得到
   6 行代码，行号却排到 9）。给它一行的高度——字号 × 行高，与 pre 里那一行同一套 token——
   空行才与行号逐行对得上。 */
.smb-code__line { display: block; width: max-content; min-width: 100%; min-height: calc(var(--smb-fs-code) * var(--smb-lh-code)); }
.smb-code__line--cmd { color: var(--smb-text); background: var(--dsw-alias-markdown-code-segment-selected, transparent); }
.smb-code__line--cmt { color: var(--smb-code-cmt); }
.smb-code__line--out { color: var(--smb-code-out); }
```

</details>

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 怎样判断值得继续用，怎样保留成果退出？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

适合作为一课的组织工具观察。选择已有参考课件的数学或计算机主题，用相同时长分别做人工计划学习和 Study Mate 学习；不把同样例题的熟悉误作掌握，应保留新题与次日复测。记录有效学习时间、答疑轮次、素材转移次数、模型用量和能否单独取回草稿。该对照可测试「原位整理减少资料切换，并让复习更连续」这一假设。若未见题结果没有改善，或重复答疑耗时抵消操作减少，学习效果假设应暂缓。退出时保留一份已核对的课程工作区，并另行核对无界笔记；作者提供静态课件导出，但没有证据证明它涵盖所有独立笔记及未确认的草稿。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:59-65](https://github.com/Miaotofu01/Study-Mate/blob/f281cbf78eb36ca769fee0d407ddc59aee9ffc9d/README.md#L59-L65)

作者声明课程集中在学习工作区。

````text
dsh plugin --profile desktop update @yunmiao/studymate@latest
```
- **第一次学习**：新建会话时选「学习模式」，说一句「我想学 [某个科目]」。学习数据直接写进配置好的学习工作区（暂存模式已删，没有"收尾问落点再搬一次"这一步）。
- **还没想好学什么**：在学习对话里说「我不知道学什么，帮我选方向」，可选探索后再决定是否开课；已有明确科目或恢复学习直接走原流程。
- **学习工作区默认在 `~/StudyMate`，所有课件与记忆均存放在工作区**；已有配置会沿用。
- **阅读在 DSH 的阅读端**：装好后新建会话时选「学习模式」，从侧边栏切到阅读端就能读课件、作答、搜资料——页面由阅读端实时渲染，不再预生成 HTML。

````

**依据 2 · 作者声明**：[README.md:104-114](https://github.com/Miaotofu01/Study-Mate/blob/f281cbf78eb36ca769fee0d407ddc59aee9ffc9d/README.md#L104-L114)

作者给出阅读端运行和离线课件使用场景。

<details>
<summary>查看原文（11行）</summary>

```text
**课程总览与大纲路线图**：总览页列全部科目与当前节点，点进去是那门课的知识点路线图，按依赖分层排开、按状态着色，点节点原地展开课件子卡片。

<img src="docs/images/preview-index.png" width="640" alt="路线图示例">

**课件是学习的主载体**：经典教材的讲解风格，丰富的配图，定制化的题目与项目目标。

<img src="docs/images/preview-lesson.png" width="640" alt="课件示例">

阅读端就是产出本身：课件页由阅读端实时渲染，公式、配图、题目都在里面；需要一份能离线打开的副本时走导出（`npx -y @yunmiao/studymate export`，产物在 `<工作区>/export/`）。仓库里**不再入库示例工作区**——测试用的科目现造现弃（[ADR-0009](docs/adr/0009-示例与生成产物不再入库.md)），示例截图见上面的预览图。


```

</details>

**依据 3 · 源码核查**：[bin/dsh-plugin.ts:365-367](https://github.com/Miaotofu01/Study-Mate/blob/f281cbf78eb36ca769fee0d407ddc59aee9ffc9d/bin/dsh-plugin.ts#L365-L367)

掌握独立笔记存储的确立边界，避免把课程导出与笔记合并计入。

```text
  // 无界笔记（#268）：独立 DSH 数据域，不复用学习工作区或 reference 的写入路径。
  // 自己注入 connection；源码缺失/服务不支持时只让笔记显示不可用，不拖垮学习预设。
  void import('../lib/notes/route.ts').then(({ registerNotesRoute }) => registerNotesRoute(ctx)).catch((error) => { console.warn(`StudyMate：无界笔记数据路由没挂上。${error instanceof Error ? error.message : String(error)}`); });
```

**依据 4 · 源码核查**：[client/notes/persistence.js:718-733](https://github.com/Miaotofu01/Study-Mate/blob/f281cbf78eb36ca769fee0d407ddc59aee9ffc9d/client/notes/persistence.js#L718-L733)

保存冲突可阻塞自动覆盖，退出前须分辨状态。

<details>
<summary>查看原文（16行）</summary>

```text
        schedule(chain)
      }
    } catch (error) {
      if (disposed || gen !== generation) return
      // 在途期间可能已有下一轮 debounce：失败即取消，草稿仍保留。
      clearTimer(chain)
      if (error && error.code === 'version-conflict') {
        chain.state = SaveState.CONFLICT
        chain.conflict = { current: error.current ?? null, version: error.version ?? null }
        chain.error = error
        // 冲突必须停下：不自动覆盖、不偷换 base。草稿保留。
      } else {
        chain.state = SaveState.ERROR
        chain.error = error
        // 失败保留草稿，可显式重试。
      }
```

</details>

#### 缺口

- 同等学习时间下的未见题成绩和模型成本未知
  **影响**：不能把同界面操作便利解释为掌握率提高
  **进一步探讨**：按同题型、不重复题面做后测并保留实际用量

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
