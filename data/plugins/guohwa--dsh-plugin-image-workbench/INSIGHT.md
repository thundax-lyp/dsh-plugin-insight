# Bluxe 生图工作台

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[3330304](https://github.com/guohwa/dsh-plugin-image-workbench/tree/333030438fa0d5e0a0e6318b43ff186e229b2dc4)

<!-- BEGIN META -->
[![GitHub ★ 42](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=42&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/guohwa/dsh-plugin-image-workbench) [![npm 30d 17,898](https://img.shields.io/static/v1?label=npm+30d&message=17%2C898&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-image-workbench) [![最新发布 2026-12-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-image-workbench)
<!-- END META -->

> **功能**：在 DSH 侧栏提供图像生成工作台，支持设置服务、排队生成及管理本地图片。

> **亮点**：把图像任务和启动诊断接入同一 DSH 界面，可少一次切换窗口并在本地继续核对历史。[Q01](#research-q01)

> **主要限制**：端口有响应只代表已监听，不能证明后端身份、模型可用或任务结束。失败时须以实际回执和文件确认。[Q02](#research-q02)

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
  - [Q01 · 侧栏到生成任务走哪条链？](#detail-section-11)
  - [Q02 · 自动启动和守护能验证什么？](#detail-section-12)
  - [Q03 · 怎样判断一次试用值得？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在 DSH 撰写文案、经常需要图片草稿并管理历史的内容作者。[Q01](#research-q01)

直接使用已获授权的现有图像 API 或独立图像客户端生成和保存图片。[Q03](#research-q03)

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 侧栏工作台 | 在 DSH 里查看图像状态 | 取决于宿主连接与侧栏能力 |
| 生成队列 | 分配并跟踪图片任务 | 已排队不代表成功 |
| 后端守护 | 在退出后尝试拉起本地后端 | 需要运行时并开启自动启动，不能保证恢复既有任务 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 支持侧栏及连接的 DSH 客户端 | 集成时是 | 显示本地工作台 | 维持原客户端 |
| Python 运行时及依赖 | 是 | 运行任务后端 | 核对初始化日志 |
| 授权上游图像接口 | 生成时是 | 实际产图 | 不反复提交未知状态 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户核对合法上游和无敏感测试素材 | 工作台和服务均可识别 |
| 生成 | 用户提交一项小请求并记录任务 ID | 返回图片并核对本地保存 |
| 退出 | 状态异常时停止新增并确认结果 | 改回原服务入口 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 运行环境下载与空间 | 准备服务和测试 | 不同平台耗时未核 |
| 持续 | 上游模型与图片存储 | 审核任务结果 | 费用和节时未知 |
| 失败恢复 | 诊断日志和已生成文件 | 清点任务后重试 | 可能需要人工重新出图 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 接入 | 实际侧栏与宿主逻辑 | 不同宿主加载是否完成 |
| 生成 | 受理与队列确认 | 模型产图质量与任务异常恢复 |

> **思考**：端口有响应只代表已监听，不能证明后端身份、模型可用或任务结束。失败时须以实际回执和文件确认。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把图像任务和启动诊断接入同一 DSH 界面，可少一次切换窗口并在本地继续核对历史。[Q01](#research-q01)

启动时区分已有监听、缺依赖和进程退出，守护避免紧密循环；端口探测仍弱于专门的应用级就绪回执。[Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

端口有响应只代表已监听，不能证明后端身份、模型可用或任务结束。失败时须以实际回执和文件确认。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

只向你授权的图像服务提交无敏感内容。对照任务回执和本机文件；失败未明确时不要批量重试，沿用原客户端。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持工作台接线和启动控制，所有运行、账户和模型效果仍待验证。

- 已检查：作者 README、包清单、源码路径 host.js、client.js、server/app.py、README.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定版本只核查桌面与主机接线、工作台排队和以授权自有图像服务为基线的设计。
- 下一步：用可丢弃数据比对后端端口、接口身份、生成回执与图片存在四步。[Q03](#research-q03)

**分析版本**

- **仓库**：[guohwa/dsh-plugin-image-workbench](https://github.com/guohwa/dsh-plugin-image-workbench)
- **版本号**：1.1.140（[固定提交 3330304](https://github.com/guohwa/dsh-plugin-image-workbench/tree/333030438fa0d5e0a0e6318b43ff186e229b2dc4)）
- **版本日期**：2026-12-05（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

待验证：按本机端口、API 识别和上游出图分开显示状态。若不降低误诊或误重试，保留现有信息设计。[Q03](#research-q03)

用可丢弃数据比对后端端口、接口身份、生成回执与图片存在四步。[Q03](#research-q03)

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 5 | 2304 | 1863 | 352 | — |
| .mjs | source | 6 | 1032 | 771 | 199 | — |
| .md | source | 2 | 593 | — | — | 8183 |

</details>

**活跃度**

[![Issue 未关闭 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=3&color=737b86&logo=github)](https://github.com/guohwa/dsh-plugin-image-workbench/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=3&color=737b86&logo=github)](https://github.com/guohwa/dsh-plugin-image-workbench/issues?q=is%3Aissue+created%3A2026-11-11T01%3A54%3A28.794Z..2026-12-11T01%3A54%3A28.794Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/guohwa/dsh-plugin-image-workbench/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-11T01%3A54%3A28.794Z..2026-12-11T01%3A54%3A28.794Z)



统计日期：2026-12-11。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：有授权图像服务的 DSH 内容作者能否做一张配图，同时辨认启动、提交和响应状态？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 侧栏到生成任务走哪条链？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

DSH 内容作者为一篇文案制作配图时，插件向侧栏和主界面同时注册工作台，可不另起工作台窗口。宿主连接注册本地路由，客户端用其状态信息提示准备、运行或失败。后端接到生成请求只接受预设的几种模式；引用指定本地参考图时先检查标识及文件，再将题目、方式、版式和其他选项归入逐任务对象，返回 job_id 和队列状态，获取任务成功不等同于已经可下载。

对比直接调用自己的图像 API，额外部件是 DSH 内的启动入口、参数和任务查询界面，以及本地历史。工作台可设兼容图像服务，但目标模型支持的尺寸、参考图和质量契约由服务决定，插件的参数不能兑现服务能力。

#### 证据与依据

**依据 1 · 源码核查**：[client.js:284-298](https://github.com/guohwa/dsh-plugin-image-workbench/blob/333030438fa0d5e0a0e6318b43ff186e229b2dc4/client.js#L284-L298)

DSH 侧栏和主界面的实际注册。

<details>
<summary>查看原文（15行）</summary>

```text
    function apply(ctx) {
      const slots = ctx?.slots;
      if (!slots?.inject) return;
      const register = () => {
        const disposers = [];
        disposers.push(slots.inject('sidebar.panellist', () => slots.register(
          { name: 'sidebar.panellist', id: PANEL, order: 73, label: () => 'Bluxe手绘工坊 · 生图工作台' },
          HeaderIcon)));
        disposers.push(slots.inject('main', () => slots.register(
          { name: 'main', key: PANEL },
          Workbench)));
        return () => { for (const fn of disposers.reverse()) if (typeof fn === 'function') fn(); };
      };
      if (typeof ctx.effect === 'function') ctx.effect(register, 'image-workbench: panel registrations');
      else register();
```

</details>

**依据 2 · 源码核查**：[host.js:970-975](https://github.com/guohwa/dsh-plugin-image-workbench/blob/333030438fa0d5e0a0e6318b43ff186e229b2dc4/host.js#L970-L975)

连接路由和状态桥。

```text
      }, { headers: { 'Cache-Control': 'no-store' } });
    },
  };
  if (typeof ctx.effect === 'function') ctx.effect(() => ctx.connection.fetch.register(route));
  else ctx.connection.fetch.register(route);
}
```

**依据 3 · 源码核查**：[server/app.py:4960-4975](https://github.com/guohwa/dsh-plugin-image-workbench/blob/333030438fa0d5e0a0e6318b43ff186e229b2dc4/server/app.py#L4960-L4975)

文本/参考图分支与本地文件验证。

<details>
<summary>查看原文（16行）</summary>

```text
    if req.mode == "text":
        prompt = build_text_prompt(req, await _text_facts(req))
    elif req.mode == "polish":
        prompt = build_polish_prompt(req)
    else:
        prompt = build_image_prompt(req)
    ref_path = ""
    if req.mode == "image" and req.ref_id:
        rid = req.ref_id.strip()
        # 只认我们自己生成的 hex id，避免路径穿越
        if not re.fullmatch(r"[0-9a-f]{4,32}", rid):
            raise HTTPException(400, "bad ref_id")
        p = REFS_DIR / f"{rid}.png"
        if not p.is_file():
            raise HTTPException(404, "reference image not found")
        ref_path = str(p)
```

</details>

**依据 4 · 源码核查**：[server/app.py:4976-5007](https://github.com/guohwa/dsh-plugin-image-workbench/blob/333030438fa0d5e0a0e6318b43ff186e229b2dc4/server/app.py#L4976-L5007)

创建任务对象提交并返回队列回执。

<details>
<summary>查看原文（32行）</summary>

```text
    job = {
        "id": uuid.uuid4().hex[:12],
        "task_id": (req.task_id or "").strip()[:40] or uuid.uuid4().hex[:10],
        "mode": req.mode,
        "topic": req.topic.strip(),
        "title": (req.title or req.topic).strip(),
        "body": (req.body or "").strip(),
        "doc_body": (req.doc_body or "").strip(),
        "seq": req.seq,
        "group": (req.group or "").strip(),
        "style_id": req.style_id,
        "layout_id": req.layout_id,
        "color_id": req.color_id,
        "ratio": req.ratio,
        "ref_id": (req.ref_id or "") if ref_path else "",
        "ref_path": ref_path,
        "ref_mode": (req.ref_mode or "style") if ref_path else "",
        # 小说推文叠字：worker 出完图调 novel_overlay 把旁白压到顶部，再落历史
        "novel_overlay": bool(req.novel_overlay),
        "overlay_text": (req.overlay_text or "").strip() if req.novel_overlay else "",
        "image_mode": (req.image_mode or "graphic-text"),
        "shoot_type": (req.shoot_type or ""),
        "replace_id": rid,
        "prompt": prompt,
        "prompt_zh": (req.prompt_zh or "").strip()[:4000],
        "source": (req.source or "").strip()[:24],
        "status": "queued",
        "created": int(time.time()),
        "account": "",
    }
    await POOL.submit(job)
    return {"job_id": job["id"], "status": job["status"]}
```

</details>

#### 缺口

- 未调用自有服务验证排队至落盘
  **影响**：无法承诺目标模型在工作台可用
  **进一步探讨**：固定同一自有后端进行一次无敏感请求并回读图片

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 自动启动和守护能验证什么？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

宿主判断工作台可用首先探测回环端口，若该端口已开就返回 running；这一步不检查对方是否真是应用，也不能代表图片服务或模型已就绪。找不到服务器目录、停用自动启动、依赖检查失败都在启动链有对应原因。如已找到可运行的 Python 环境，宿主直接拉起工作台进程并有限轮询端口，记录非正常退出；守护轮询串行并指数退避。

这降低重新打开面板的重复动作，不表明图片生成任务可在进程异常时自动恢复。客户端提供安装运行环境、日志和启动重试状态。部署依赖 Python、前端宿主与经授权的上游 API，同时需要把提示词、参考图片和服务凭据按实际数据去向管理；回环监听只说明宿主绑定地址，本地数据不会因此自动免于对上游服务的提交。

#### 证据与依据

**依据 1 · 源码核查**：[host.js:785-802](https://github.com/guohwa/dsh-plugin-image-workbench/blob/333030438fa0d5e0a0e6318b43ff186e229b2dc4/host.js#L785-L802)

本地端口优先及目录和依赖检查。

<details>
<summary>查看原文（18行）</summary>

```text
  /** 拉起生图工作台后端（8092）。 */
  async function ensureServer(force = false) {
    if (await probe(state.port)) return { running: true, started: false };
    if (!state.autoStart) return { running: false, started: false, reason: 'autoStart 已关闭' };
    if (!state.serverDir) return { running: false, started: false, reason: '未找到 image-local 工作台目录' };
    if (state.serverChild && !state.serverChild.killed) return { running: false, started: true, reason: '工作台正在启动中' };
    await ensureServerVenv(force);
    if (!venvState.ok) {
      // 环境没建好时只能用现成解释器兜底，但它必须真有 fastapi/uvicorn，
      // 否则 spawn 出来只会得到 "No module named uvicorn"，用户看不出根因。
      const ver = await pythonVersion(state.python);
      const pkg = ver ? await venvUsable(state.python, state.serverDir) : false;
      if (!pkg) {
        return { running: false, started: false,
                 reason: (venvState.message || '本机没有可用的 Python 3.10+') + '，后端无法启动' };
      }
      venvState.ok = true;
    }
```

</details>

**依据 2 · 源码核查**：[host.js:804-834](https://github.com/guohwa/dsh-plugin-image-workbench/blob/333030438fa0d5e0a0e6318b43ff186e229b2dc4/host.js#L804-L834)

后台进程、启动探测和错误记录。

<details>
<summary>查看原文（31行）</summary>

```text
    try {
      const fd = logFd('backend.log');
      const child = spawn(state.python, [
        '-m', 'uvicorn', 'app:app', '--host', '127.0.0.1',
        '--port', String(state.port), '--log-level', 'warning',
      ], {
        cwd: state.serverDir, windowsHide: true, stdio: ['ignore', fd, fd],
        // 强制 Python 用 UTF-8 写日志：Windows 默认按 GBK 写 stderr，
        // 后端用 utf8 读就成了满屏菱形问号，用户以为程序挂了。
        env: { ...process.env, PYTHONIOENCODING: 'utf-8', PYTHONUTF8: '1',
               DSH_IMAGE_POOL_PORT: String(poolPort), DSH_IMAGE_PLUGIN_DIR: PLUGIN_DIR,
               DSH_IMAGE_NODE: process.execPath },
      });
      state.serverChild = child;
      const forget = message => {
        if (state.serverChild !== child) return;
        state.lastServerStart = message; state.serverChild = null;
      };
      // code=0 是正常退出（升级重启、手动停止都会产生），不是故障，别写进 lastError
      // 让面板误判成「后端挂了」；只有非 0 退出和 spawn 异常才算真错误。
      child.once('exit', code => forget(code === 0 ? '' : '工作台进程退出 code=' + code));
      child.once('error', error => forget('工作台启动失败：' + error.message));
    } catch (error) {
      return { running: false, started: false, reason: '工作台启动失败：' + error.message };
    }
    for (let i = 0; i < 24; i++) {
      await sleep(500);
      if (await probe(state.port)) return { running: true, started: true };
      if (!state.serverChild) break;
    }
    return { running: false, started: true, reason: state.lastServerStart || '工作台启动超时，请看 ' + join(RUNTIME_DIR, 'backend.log') };
```

</details>

**依据 3 · 源码核查**：[host.js:841-860](https://github.com/guohwa/dsh-plugin-image-workbench/blob/333030438fa0d5e0a0e6318b43ff186e229b2dc4/host.js#L841-L860)

守护的互斥与退避。

<details>
<summary>查看原文（20行）</summary>

```text
  const watchdogTick = async () => {
    if (!watchdog.enabled || watchdog.busy || Date.now() < watchdog.nextAllowedAt) return;
    watchdog.busy = true;
    try {
      const r = await ensureServer();
      if (r.running) {
        watchdog.failures = 0; watchdog.nextAllowedAt = 0;
        if (r.started) { watchdog.restarts += 1; watchdog.lastRestart = new Date().toISOString();
          console.warn('[image-workbench] 守护已自动拉起掉线的工作台'); }
      } else {
        watchdog.failures += 1;
        const backoff = Math.min(watchdog.intervalMs * 2 ** Math.min(watchdog.failures - 1, 5), 300000);
        watchdog.nextAllowedAt = Date.now() + backoff;
        console.warn('[image-workbench] 守护拉起失败（第 ' + watchdog.failures + ' 次），'
          + Math.round(backoff / 1000) + ' 秒后重试：' + (r.reason || '未知原因'));
      }
    } finally { watchdog.busy = false; }
  };
  if (watchdog.enabled) {
    watchdog.timer = setInterval(() => { void watchdogTick(); }, watchdog.intervalMs);
```

</details>

**依据 4 · 源码核查**：[client.js:234-268](https://github.com/guohwa/dsh-plugin-image-workbench/blob/333030438fa0d5e0a0e6318b43ff186e229b2dc4/client.js#L234-L268)

前端区分下载运行环境、原因和重试。

<details>
<summary>查看原文（35行）</summary>

```text
              // 缺运行时优先展示下载卡片；真错误才用红框；启动/重启过渡态一律中性蓝框
              needRuntime
                ? h('div', { className: 'iw-runtime' },
                    h('b', null, '首次使用需下载运行环境'),
                    h('p', null, '工作台主体已经装好。运行环境约 12 MB，只下载一次；装好后会自动继续初始化，不用再管。'),
                    h('div', { className: 'iw-bar2' },
                      Button(busy === 'install-runtime'
                        ? '下载中 ' + (status?.runtime?.progress || 0) + '%'
                        : status?.runtime?.downloading ? '下载中…' : '下载并安装',
                        () => call('install-runtime'),
                        { primary: true, disabled: !!busy || Boolean(status?.runtime?.downloading) }),
                      h('span', null, '已有 Python 3.10+ 的机器不需要下载，会自动用系统环境。')),
                    status?.runtime?.error
                      ? h('div', { className: 'iw-err2' }, '上次下载失败：' + status.runtime.error)
                      : null)
                : failure
                ? h('div', { className: 'iw-why' },
                    h('div', null, '原因：' + failure),
                    status?.backendTail
                      ? h('details', { className: 'iw-log' },
                          h('summary', null, '展开启动日志（排障用）'),
                          h('pre', { className: 'iw-tail' }, status.backendTail))
                      : null)
                : booting
                  ? h('div', { className: 'iw-booting' },
                      h('span', { className: 'iw-spin' }),
                      status.venv?.tried && !status.venv?.ready
                        ? '正在初始化运行环境（首次启动约 1 分钟），装好后这里会自动刷新。'
                        : reallyStarting
                          ? '正在拉起工作台服务，稍等片刻即可自动进入。'
                          : '工作台准备就绪中，马上就好。')
                  : null,
              h('div', { style: { display: 'flex', gap: '8px', flexWrap: 'wrap', marginTop: '4px' } },
                Button(busy ? '正在处理' : '立即启动并重试', () => call('start'), { primary: true, disabled: !!busy }),
                Button('复制诊断信息', copyDiag),
```

</details>

#### 缺口

- 不同平台安装权限和端口冲突没有执行验证
  **影响**：无法确认守护在目标环境总能恢复
  **进一步探讨**：观察实际服务身份、配置与生成状态，端口占用时检查原有服务

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样判断一次试用值得？

**研究主题**：效果与总成本、新假设与验证、采用判断

#### 完整回答

有授权兼容图像 API、重视本地历史且已经在 DSH 写稿的个人作者，可以只用自有服务试一个不含客户信息的草稿，记录任务标识和图片文件，保留直接调用原服务的退路。首次要就绪 Python、检查监听服务和上游凭证；持续产生模型用量和图片文件，成本取决于实际模型与任务量。失败时不要将已排队的图当成功，查回执或停止后再回到原服务。

待验证：把本机端口已开、后端接口已识别、上游出图验证拆成独立状态，可能减少用户反复安装运行时。用可丢弃环境对照三种故障（缺运行时、后端开但服务返回错、结果未落盘），计数诊断错误和手工操作；若没有减少误判或导致假绿灯，放弃 UI 改动。

#### 证据与依据

**依据 1 · 源码核查**：[host.js:785-802](https://github.com/guohwa/dsh-plugin-image-workbench/blob/333030438fa0d5e0a0e6318b43ff186e229b2dc4/host.js#L785-L802)

实际启动判断仍是端口和运行时条件。

<details>
<summary>查看原文（18行）</summary>

```text
  /** 拉起生图工作台后端（8092）。 */
  async function ensureServer(force = false) {
    if (await probe(state.port)) return { running: true, started: false };
    if (!state.autoStart) return { running: false, started: false, reason: 'autoStart 已关闭' };
    if (!state.serverDir) return { running: false, started: false, reason: '未找到 image-local 工作台目录' };
    if (state.serverChild && !state.serverChild.killed) return { running: false, started: true, reason: '工作台正在启动中' };
    await ensureServerVenv(force);
    if (!venvState.ok) {
      // 环境没建好时只能用现成解释器兜底，但它必须真有 fastapi/uvicorn，
      // 否则 spawn 出来只会得到 "No module named uvicorn"，用户看不出根因。
      const ver = await pythonVersion(state.python);
      const pkg = ver ? await venvUsable(state.python, state.serverDir) : false;
      if (!pkg) {
        return { running: false, started: false,
                 reason: (venvState.message || '本机没有可用的 Python 3.10+') + '，后端无法启动' };
      }
      venvState.ok = true;
    }
```

</details>

**依据 2 · 源码核查**：[server/app.py:4976-5007](https://github.com/guohwa/dsh-plugin-image-workbench/blob/333030438fa0d5e0a0e6318b43ff186e229b2dc4/server/app.py#L4976-L5007)

生成回执只提供该任务当时状态。

<details>
<summary>查看原文（32行）</summary>

```text
    job = {
        "id": uuid.uuid4().hex[:12],
        "task_id": (req.task_id or "").strip()[:40] or uuid.uuid4().hex[:10],
        "mode": req.mode,
        "topic": req.topic.strip(),
        "title": (req.title or req.topic).strip(),
        "body": (req.body or "").strip(),
        "doc_body": (req.doc_body or "").strip(),
        "seq": req.seq,
        "group": (req.group or "").strip(),
        "style_id": req.style_id,
        "layout_id": req.layout_id,
        "color_id": req.color_id,
        "ratio": req.ratio,
        "ref_id": (req.ref_id or "") if ref_path else "",
        "ref_path": ref_path,
        "ref_mode": (req.ref_mode or "style") if ref_path else "",
        # 小说推文叠字：worker 出完图调 novel_overlay 把旁白压到顶部，再落历史
        "novel_overlay": bool(req.novel_overlay),
        "overlay_text": (req.overlay_text or "").strip() if req.novel_overlay else "",
        "image_mode": (req.image_mode or "graphic-text"),
        "shoot_type": (req.shoot_type or ""),
        "replace_id": rid,
        "prompt": prompt,
        "prompt_zh": (req.prompt_zh or "").strip()[:4000],
        "source": (req.source or "").strip()[:24],
        "status": "queued",
        "created": int(time.time()),
        "account": "",
    }
    await POOL.submit(job)
    return {"job_id": job["id"], "status": job["status"]}
```

</details>

**依据 3 · 作者声明**：[README.md:235-240](https://github.com/guohwa/dsh-plugin-image-workbench/blob/333030438fa0d5e0a0e6318b43ff186e229b2dc4/README.md#L235-L240)

作者描述本地文件与凭据存储范围。

```text
## 数据与隐私

- `.gitignore` 明确排除 `images/`、`refs/`、`thumbs/`、`workbench/`、`*.db`、`history.json`、`drafts.json`、`config.local.json`、`user-api-keys.json`、`admin-key`、`*.log` 及全部 `*.bak_*` 备份文件。
- 运行时产物均保留在本机：图片、历史与草稿位于 `server/` 下，账号与密钥位于账号池数据目录。
- 两个服务默认仅监听 `127.0.0.1`，后端鉴权层为本地版空实现。**请勿将 8092 或 38651 直接暴露至公网或共享网络**；如需远程访问，应自行配置反向代理与身份认证。
- 账号池会持有导入的账号凭据，不应同步其数据目录至任何公开位置。
```

#### 缺口

- 没有同任务的质量、成本和恢复数据
  **影响**：试用价值依赖个体工作流，不据代码量判断
  **进一步探讨**：与同一模型的原工作流分别记交付、时间与人工重试

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
