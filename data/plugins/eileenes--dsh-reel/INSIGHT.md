# DSH Reel

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[b49efd5](https://github.com/Eileenes/dsh-reel/tree/b49efd54dd60e74ce22be8e136c8d9e339ad130d)

<!-- BEGIN META -->
[![GitHub ★ 27](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=27&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Eileenes/dsh-reel) [![npm 30d 2,784](https://img.shields.io/static/v1?label=npm+30d&message=2%2C784&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-reel-studio) [![最新发布 2026-11-12](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-12&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-reel-studio)
<!-- END META -->

> **功能**：Reel Studio 把扫描、分镜与渲染包装成 DSH 工具和任务面板，产物以本地输出路径交付。

> **亮点**：对同一个演示案例用授权或自制截图，先核脚本和分镜，再运行本地渲染任务。[Q01](#research-q01)

> **主要限制**：Studio 两类渲染共用单工队列，运行所需浏览器与 Node 等条件在作者范围表分述。[Q02](#research-q02)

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
  - [Q01 · 正式发布前，工具交付什么可验收的内部预览？](#detail-section-11)
  - [Q02 · 效果与模板适用范围受哪些条件限制？](#detail-section-12)
  - [Q03 · 多次发布复用分镜和渲染队列是否省时？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：插件维护的发布人员每次功能发布都要重新挑选截图、制作演示并由同事走查。

过去手工选获准截图并在图片或视频编辑器中排版，最终按发布清单核对。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 模型工具 | 准备并生成本地预览 | 可用浏览器和授权素材 |
| Host 路由 | 案例、任务和输出 | Host 连接 |
| 界面 | 任务及进度 | 兼容 DSH Web |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| 目标版本 DSH 与插件入口 | 是 | Reel Studio 把扫描、分镜与渲染包装成 DSH 工具和任务面板，产物以本地输出路径交付。 | 用原路径 |
| 隔离测试资料 | 验证需要 | 约束观察与变更范围 | 保持观察结论为待证 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 确定基准 | 过去手工选获准截图并在图片或视频编辑器中排版，最终按发布清单核对。 | 确认原状态 |
| 检查代表路径 | 重复做 DSH 更新预览的维护者可先用自有截图试做一张简单预览。 | 工具区分终态并返回路径。 |
| 对照和恢复 | 用两份自制同长度样本对照人工与模板预览，记录回看缺项。 | 没有证据说明批量渲染或片子质量更优。 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | Node、浏览器及样本 | 核环境和素材 | 时间未测 |
| 持续 | 截图、渲染资源 | 更新模板和权限记录 | 耗时未测 |
| 恢复 | 保留原素材 | 退回图文预览 | 恢复成功率未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 现有能力 | 对同一个演示案例用授权或自制截图，先核脚本和分镜，再运行本地渲染任务。 | 没有证据说明批量渲染或片子质量更优。 |
| 假设目标 | 未验证假设：同类型演示可复用任务流程，减少格式和重复导出时间。 | 没有可用的首次部署、持续模板改造和失败恢复实测。 |

> **思考**：Studio 两类渲染共用单工队列，运行所需浏览器与 Node 等条件在作者范围表分述。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：对同一个演示案例用授权或自制截图，先核脚本和分镜，再运行本地渲染任务。[Q01](#research-q01)

队列单次运行与初态。 Studio 两类渲染共用单工队列，运行所需浏览器与 Node 等条件在作者范围表分述。

<a id="detail-section-5"></a>

### 1.4 主要限制

Studio 两类渲染共用单工队列，运行所需浏览器与 Node 等条件在作者范围表分述。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

重复做 DSH 更新预览的维护者可先用自有截图试做一张简单预览。相比手工导出，任务面板能联系状态与本地产物。若画面或权限清单不合，回原图文流程。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已确认固定源码中的接线、处理条件和范围，实际运行及采用效果未验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、lib/index.js、lib/client.js、lib/server.js、README.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 Host 和 Web 源码。没有生成、播放和对外发布任何素材。
- 下一步：用两份自制同长度样本对照人工与模板预览，记录回看缺项。

**分析版本**

- **仓库**：[Eileenes/dsh-reel](https://github.com/Eileenes/dsh-reel)
- **版本号**：0.5.3（[固定提交 b49efd5](https://github.com/Eileenes/dsh-reel/tree/b49efd54dd60e74ce22be8e136c8d9e339ad130d)）
- **版本日期**：2026-11-12（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

未验证假设：同类型演示可复用任务流程，减少格式和重复导出时间。[Q03](#research-q03)

用两份自制同长度样本对照人工与模板预览，记录回看缺项。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 19 | 2161 | — | — | 28597 |
| .mjs | source | 6 | 1695 | 1405 | 186 | — |
| .js | source | 31 | 7463 | 6986 | 270 | — |
| .ts | source | 31 | 1873 | 1523 | 240 | — |
| .tsx | source | 53 | 16744 | 14720 | 1203 | — |
| .mjs | test | 5 | 632 | 570 | 15 | — |
| .cjs | source | 1 | 67 | 58 | 7 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Eileenes/dsh-reel/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=1&color=737b86&logo=github)](https://github.com/Eileenes/dsh-reel/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/Eileenes/dsh-reel/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：插件维护者能否用获准素材重复生成可审的宣传预览，并可靠地区分已完成、失败和待修订？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 正式发布前，工具交付什么可验收的内部预览？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

对同一个演示案例用授权或自制截图，先核脚本和分镜，再运行本地渲染任务。Host 工具等待任务结束，只有 done 才返回视频、封面或图片、任务号。合格验收是输出文件可打开，动作与真实插件截图匹配，并能对照作者素材授权记录。未执行真实 Host，不能把工具成功推断为发布已完成。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:1-4](https://github.com/Eileenes/dsh-reel/blob/b49efd54dd60e74ce22be8e136c8d9e339ad130d/cordis.patch.yml#L1-L4)

Cordis 挂载 studio Host。

```text
- insert:
    - id: dsh-reel
      name: dsh-reel-studio
      config: {}
```

**依据 2 · 源码核查**：[lib/index.js:165-187](https://github.com/Eileenes/dsh-reel/blob/b49efd54dd60e74ce22be8e136c8d9e339ad130d/lib/index.js#L165-L187)

实际注册模型工具和受 Host 检查的 API。

<details>
<summary>查看原文（23行）</summary>

```text
export const name = 'dsh-reel-studio';
export const inject = ['tools', 'webServer', 'connection'];

export function apply(ctx) {
  ctx.effect(() => {
    const studio = createStudio({root});
    const disposers = createTools(studio).map((tool) => ctx.tools.register(tool));

    const disconnect = ctx.webServer.register({
      kind: 'prefix',
      path: API_PREFIX,
      handler: (req, res) => {
        const connection = ctx.get('connection');
        if (connection && typeof connection.requestRejection === 'function') {
          const rejected = connection.requestRejection({headers: req.headers});
          if (rejected) {
            res.writeHead(rejected, {'content-type': 'application/json; charset=utf-8'});
            res.end(JSON.stringify({error: 'unauthorized'}));
            return;
          }
        }
        studio.handle(req, res);
      },
```

</details>

**依据 3 · 源码核查**：[lib/client.js:1695-1703](https://github.com/Eileenes/dsh-reel/blob/b49efd54dd60e74ce22be8e136c8d9e339ad130d/lib/client.js#L1695-L1703)

侧栏及主面板真实挂载。

```text
      inject: ['slots'],
      apply(ctx) {
        const label = () => translator(ctx)('panelTitle');
        ctx.slots.inject('sidebar.panellist', () =>
          ctx.slots.register({name: 'sidebar.panellist', id: PANEL, order: 30, label}, ReelIcon),
        );
        ctx.slots.inject('main', () => ctx.slots.register({name: 'main', key: PANEL}, () => h(App, {ctx})));
      },
    };
```

**依据 4 · 源码核查**：[lib/index.js:138-158](https://github.com/Eileenes/dsh-reel/blob/b49efd54dd60e74ce22be8e136c8d9e339ad130d/lib/index.js#L138-L158)

工具区分终态并返回路径。

<details>
<summary>查看原文（21行）</summary>

```text
    timeoutMs: 900000,
    async execute({caseFile, mode, posterFrame}) {
      let job;
      try {
        job = studio.startRender({casePath: resolve(caseFile), mode, posterFrame});
      } catch (err) {
        throw new Error('cannot start the render: ' + (err?.message ?? err));
      }
      const finished = await studio.wait(job.id);
      if (!finished) throw new Error('render job ' + job.id + ' disappeared');
      if (finished.state !== 'done') {
        const detail = finished.error || finished.state;
        throw new Error('render ' + finished.state + ': ' + detail + (finished.log.length ? '\n' + finished.log.slice(-12).join('\n') : ''));
      }
      const output = (path) => (path ? studio.displayPath(path) : '');
      return {
        video: output(finished.outputs.video),
        poster: output(finished.outputs.poster),
        image: output(finished.outputs.image),
        jobId: finished.id,
      };
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 效果与模板适用范围受哪些条件限制？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

Studio 两类渲染共用单工队列，运行所需浏览器与 Node 等条件在作者范围表分述。样片镜头布局和平台比例有固定模板；换插件仍需检查实际镜头、文案与素材。渲染等待与宿主接口各有错误处理；连接拒绝和插件释放都能从固定入口追溯。

#### 证据与依据

**依据 1 · 源码核查**：[lib/server.js:552-583](https://github.com/Eileenes/dsh-reel/blob/b49efd54dd60e74ce22be8e136c8d9e339ad130d/lib/server.js#L552-L583)

队列单次运行与初态。

<details>
<summary>查看原文（32行）</summary>

```text
    running = next;
    next.state = 'running';
    next.startedAt = Date.now();
    startChild(next);
  }

  /**
   * Put one job on the queue. The studio renders one job at a time, so films and
   * v1 template renders share the same queue/runner.
   */
  function enqueue(fields) {
    const job = {
      type: 'render',
      title: '',
      casePath: undefined,
      mode: undefined,
      posterFrame: undefined,
      filmPython: undefined,
      browserExecutable: undefined,
      ...fields,
      id: randomUUID(),
      state: 'queued',
      phase: 'queued',
      progress: null,
      outputs: {},
      shots: [],
      log: [],
      startedAt: null,
      endedAt: null,
      error: undefined,
      child: undefined,
      resolve: undefined,
```

</details>

**依据 2 · 源码核查**：[lib/index.js:175-195](https://github.com/Eileenes/dsh-reel/blob/b49efd54dd60e74ce22be8e136c8d9e339ad130d/lib/index.js#L175-L195)

路由拒绝和卸载释放。

<details>
<summary>查看原文（21行）</summary>

```text
      path: API_PREFIX,
      handler: (req, res) => {
        const connection = ctx.get('connection');
        if (connection && typeof connection.requestRejection === 'function') {
          const rejected = connection.requestRejection({headers: req.headers});
          if (rejected) {
            res.writeHead(rejected, {'content-type': 'application/json; charset=utf-8'});
            res.end(JSON.stringify({error: 'unauthorized'}));
            return;
          }
        }
        studio.handle(req, res);
      },
    });

    return () => {
      for (const dispose of disposers) dispose();
      disconnect();
      studio.dispose();
    };
  }, 'dsh-reel: studio tools and panel API');
```

</details>

**依据 3 · 作者声明**：[README.md:268-277](https://github.com/Eileenes/dsh-reel/blob/b49efd54dd60e74ce22be8e136c8d9e339ad130d/README.md#L268-L277)

作者声明环境与模板范围。

<details>
<summary>查看原文（10行）</summary>

```text
| 场景 | 需要什么 | 当前状态 |
| --- | --- | --- |
| 渲染 2026 campaign | Node.js 22+、Chrome／Chromium | 24 秒片由 `studio/src/v2/entry.tsx` 渲染；海报/封面由 `design/build.sh` 生成；均已实测 |
| 渲染 v1 案例 | Node.js 22+、pnpm、Chrome／Chromium | 用 `scripts/reel.mjs --mode both` 在本地生成，仓库不再内置旧的 Better Sidebar 样片 |
| 换成其他插件 | 已核实的信息、可使用的截图、JSON 与 TSX 修改 | v1 模板仍含 Better Sidebar 固定内容；v2 尚未参数化 |
| 调整画幅或时长 | 修改 Composition、布局、镜头时间线和配乐 | v2 目前 24s / 16:9 + 3:4 + 1:1；无通用竖屏预设 |
| 重新生成配乐/音效 | Python 3（纯标准库） | `make_music_v2.py` 合成 120BPM 卡点 BGM；`make_sfx_v2.py --music ...` 叠 15 类音效并铺 24s 混音 |
| 旁白与宿主自动化 | 额外实现与验证 | 当前没有旁白生成；宿主流程仍未完成真实环境验收 |

campaign 片为 H.264 / yuv420p / AAC 48kHz 双声道，24.0s（720 帧 @30fps）；配乐为本地合成的 120BPM 卡点 BGM（A 小调、Am–F–C–G，8 个 cut 各带 impact）+ 事件驱动音效，无第三方版权音乐。仓库有 `npm test`（10 个 node:test 用例，覆盖任务队列、进度解析、Range、路径越权与面板注册）；`--dry-run` 只检查参数路径，完整的渲染和画面验收仍需人工检查。
```

</details>

#### 缺口

- 真实插件镜头核对、任务取消及放置路径未执行。
  **影响**：固定模板不能直接保证新插件可出同级样片。
  **进一步探讨**：先用自有合成截图和固定短脚本复核预览、失败与取消。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 多次发布复用分镜和渲染队列是否省时？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

未验证假设：同类型演示可复用任务流程，减少格式和重复导出时间。首次安装兼容 Node、渲染器与本地浏览器；持续更新截图、镜头与授权；失败时保留素材，用原图文预览回退。记录从素材就绪到可审预览时间、渲染资源和修改次数，未测试实际结果。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:138-158](https://github.com/Eileenes/dsh-reel/blob/b49efd54dd60e74ce22be8e136c8d9e339ad130d/lib/index.js#L138-L158)

工具输出与等待失败回执。

<details>
<summary>查看原文（21行）</summary>

```text
    timeoutMs: 900000,
    async execute({caseFile, mode, posterFrame}) {
      let job;
      try {
        job = studio.startRender({casePath: resolve(caseFile), mode, posterFrame});
      } catch (err) {
        throw new Error('cannot start the render: ' + (err?.message ?? err));
      }
      const finished = await studio.wait(job.id);
      if (!finished) throw new Error('render job ' + job.id + ' disappeared');
      if (finished.state !== 'done') {
        const detail = finished.error || finished.state;
        throw new Error('render ' + finished.state + ': ' + detail + (finished.log.length ? '\n' + finished.log.slice(-12).join('\n') : ''));
      }
      const output = (path) => (path ? studio.displayPath(path) : '');
      return {
        video: output(finished.outputs.video),
        poster: output(finished.outputs.poster),
        image: output(finished.outputs.image),
        jobId: finished.id,
      };
```

</details>

**依据 2 · 作者声明**：[README.md:268-275](https://github.com/Eileenes/dsh-reel/blob/b49efd54dd60e74ce22be8e136c8d9e339ad130d/README.md#L268-L275)

作者列浏览器、尺寸和人工改造。

```text
| 场景 | 需要什么 | 当前状态 |
| --- | --- | --- |
| 渲染 2026 campaign | Node.js 22+、Chrome／Chromium | 24 秒片由 `studio/src/v2/entry.tsx` 渲染；海报/封面由 `design/build.sh` 生成；均已实测 |
| 渲染 v1 案例 | Node.js 22+、pnpm、Chrome／Chromium | 用 `scripts/reel.mjs --mode both` 在本地生成，仓库不再内置旧的 Better Sidebar 样片 |
| 换成其他插件 | 已核实的信息、可使用的截图、JSON 与 TSX 修改 | v1 模板仍含 Better Sidebar 固定内容；v2 尚未参数化 |
| 调整画幅或时长 | 修改 Composition、布局、镜头时间线和配乐 | v2 目前 24s / 16:9 + 3:4 + 1:1；无通用竖屏预设 |
| 重新生成配乐/音效 | Python 3（纯标准库） | `make_music_v2.py` 合成 120BPM 卡点 BGM；`make_sfx_v2.py --music ...` 叠 15 类音效并铺 24s 混音 |
| 旁白与宿主自动化 | 额外实现与验证 | 当前没有旁白生成；宿主流程仍未完成真实环境验收 |
```

#### 缺口

- 没有可用的首次部署、持续模板改造和失败恢复实测。
  **影响**：没有证据说明批量渲染或片子质量更优。
  **进一步探讨**：用两份自制同长度样本对照人工与模板预览，记录回看缺项。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
