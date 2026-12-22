# 千星奇域模拟器

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[2f88c2a](https://github.com/duduk233/miliastra-beyond-simulator/tree/2f88c2a5872d46fda3a48b924a037601d9fc2d7b)

<!-- BEGIN META -->
[![GitHub ★ 118](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=118&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/duduk233/miliastra-beyond-simulator)
<!-- END META -->

> **功能**：在 DSH 会话中编辑 UI 和 Lua 工程、切换教学示例并查看试玩截图。

> **亮点**：同一会话保留教学和原工程两份状态，工具随当前副本切换，减少手工交接。[Q01](#research-q01)

> **主要限制**：内存状态可能清退，截图也依赖附件服务。可切回不等于已经保存。[Q03](#research-q03)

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
  - [Q01 · 同一会话保留两份工程能改善哪次交接？](#detail-section-11)
  - [Q02 · 根目录能直接成为 DSH 插件吗？](#detail-section-12)
  - [Q03 · 返回原工程和看到截图能保证什么？](#detail-section-13)
  - [Q04 · 什么情况下值得做一轮试验？](#detail-section-14)
  - [Q05 · 把副本来源附到截图是否能减少误判？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：创作者在同一会话往返示例与原工程，核对控件和试玩画面。

在独立网页编辑，再手工交接存档与截图。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 工程切换 | 保留教学副本并返回 | 未存盘状态可能丢失 |
| 试玩截图 | 经附件交接画面 | 需附件服务 |
| 制作指南 | 技能和预设 | 需核对旧预设 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| 兼容宿主与 Node | 是 | 加载产物 | 退回独立网页 |
| 附件服务 | 截图需要 | 保存图片 | 无法返回图片 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 创作者记录测试工程标记 | 确认备份 |
| 切换 | 仅在示例改控件 | 对照截图 |
| 返回 | 核对原工程 | 来源不明停止 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 构建空间 | 查版本 | 时间未知 |
| 持续 | 模型与附件 | 核对来源 | 费用未测 |
| 恢复 | 重载副本 | 核对存档和预设 | 未保存内容有风险 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 示例交接 | 活动控制器切换 | 实际误改率 |
| 试玩回查 | 可附控件树 | 真机结果 |

> **思考**：内存状态可能清退，截图也依赖附件服务。可切回不等于已经保存。[Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：同一会话保留教学和原工程两份状态，工具随当前副本切换，减少手工交接。[Q01](#research-q01)

活动控制器可供两端复用。移植时还要处理挂起请求、释放顺序和存档持久化。[Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

内存状态可能清退，截图也依赖附件服务。可切回不等于已经保存。[Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

用独立测试工程先核对原标记，再改一处教学控件。返回后若来源不清，停下并核对备份。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

确认源码中的挂载和切换机制，未验证真实保存、试玩或设备兼容。

- 已检查：作者 README、包清单、源码路径 dsh-plugin/README.md、dsh-plugin/lib/client.js、dsh-plugin/lib/index.js、package.json、scripts/build.mjs、dsh-plugin/cordis.patch.yml、dsh-plugin/lib/skill.js、dsh-plugin/lib/preset.js、dsh-plugin/lib/workspace-archives.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核查根包、构建入口、示例切换与截图。没有安装、制作游戏、实际试玩或上传。
- 下一步：分别比较来源识别正确率和耗时。[Q05](#research-q05)

**分析版本**

- **仓库**：[duduk233/miliastra-beyond-simulator](https://github.com/duduk233/miliastra-beyond-simulator)
- **版本号**：3.1.0（[固定提交 2f88c2a](https://github.com/duduk233/miliastra-beyond-simulator/tree/2f88c2a5872d46fda3a48b924a037601d9fc2d7b)）
- **版本日期**：2026-12-20（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

把副本归属加到截图说明或能减少串图，需配对对照。[Q05](#research-q05)

分别比较来源识别正确率和耗时。[Q05](#research-q05)

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 41 | 4957 | — | — | 120572 |
| .js | source | 162 | 35808 | 32800 | 1291 | — |
| .mjs | test | 112 | 24949 | 23472 | 360 | — |
| .mjs | source | 19 | 1380 | 1283 | 59 | — |
| .js | example | 5 | 96 | 86 | 20 | — |
| .mjs | example | 5 | 227 | 203 | 14 | — |
| .cjs | example | 1 | 54 | 51 | 4 | — |

</details>

**活跃度**

[![Issue 未关闭 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=3&color=737b86&logo=github)](https://github.com/duduk233/miliastra-beyond-simulator/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 6](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=6&color=737b86&logo=github)](https://github.com/duduk233/miliastra-beyond-simulator/issues?q=is%3Aissue+created%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z) [![近30天关闭 10](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=10&color=737b86&logo=github)](https://github.com/duduk233/miliastra-beyond-simulator/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z)



统计日期：2026-12-22。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：能否在同一 DSH 会话切换教学与原工程，并留下可核对的试玩证据？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 同一会话保留两份工程能改善哪次交接？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

需要边学示例边复查自己工程的创作者，使用独立网页和模型时要把当前存档和画面交代给另一端。这里可在同一对话切换教学和原工程，工具从当前控制器读取数据，减少手工对齐。合格结果是教学改动只出现在副本，返回后还能核对原控件与存档，并知道截图属于哪次试玩。只需独立编辑时网页已够用。模拟画面不能替代目标设备结果。

#### 证据与依据

**依据 1 · 作者声明**：[dsh-plugin/README.md:28-33](https://github.com/duduk233/miliastra-beyond-simulator/blob/2f88c2a5872d46fda3a48b924a037601d9fc2d7b/dsh-plugin/README.md#L28-L33)

作者说明共享编辑器和工具。

```text
- [共用编辑器](../editor-ui/README.md)：UI、Lua、服务端逻辑、主题、语言、字体与试玩窗口。
- [Studio专题](../studio/README.md#专题树)：图片/音频/动效缓存、输入、部分导出、索引与脚本同步。

DSH 通过当前会话使用[共享工具](../web/README.md#webmcp)中的工程打开与保存、控件与 Lua、导入导出、脚本同步、服务端逻辑、试玩和截图。独立预览 `qxqy_preview_status` 和 `qxqy_preview_open` 由 WebMCP 和 MCP 提供。DSH 截图以 PNG 附件返回，无需可见标签页。动效视频帧的省略提示见[动效边界](../studio/docs/ui-vfx-playback.md#截图与-gia-边界)。

工作区绑定DSH会话原始工程根。存档发现复用Studio，支持大于8MiB的存档，选最近50项并返回`discovery`限制/诊断；指定工作区内路径不受列表筛选限制。加载成功记住相对路径，省略保存路径时写回；未绑定时返回`{ bound:false, archives:[] }`。手动保存见[顶栏「保存」](../docs/user-guide.md#files)。
```

**依据 2 · 源码核查**：[dsh-plugin/lib/client.js:30-59](https://github.com/duduk233/miliastra-beyond-simulator/blob/2f88c2a5872d46fda3a48b924a037601d9fc2d7b/dsh-plugin/lib/client.js#L30-L59)

客户端按当前会话和教学状态渲染。

<details>
<summary>查看原文（30行）</summary>

```text
        setError('')
        Promise.all([api(sessionId, 'get'), api(sessionId, 'quick-start-info')]).then(([snapshot, info]) => {
          if (active) setState({ sessionId, info, lesson: Boolean(snapshot.quickStart) })
        }, reason => { if (active) setError(reason?.message || String(reason)) })
        return () => { active = false }
      }, [sessionId, attempt])
      const info = state?.sessionId === sessionId ? state.info : null
      const scoped = React.useMemo(() => createEditor(React, {
        ...options,
        // The conversation identity stays real. Only the local progress key
        // distinguishes the lesson; HTTP, AI tools and play share its active copy.
        api: (_id, action, body) => api(sessionId, action, body),
        playUrl: () => options.playUrl(sessionId),
        quickStart: info?.enabled ? {
          ...info,
          async open() {
            await api(sessionId, 'quick-start-open')
            setState(previous => previous?.sessionId === sessionId ? { ...previous, lesson: true } : previous)
          },
          async back() {
            await api(sessionId, 'quick-start-back')
            setState(previous => previous?.sessionId === sessionId ? { ...previous, lesson: false } : previous)
          },
        } : null,
      }), [sessionId, info])
      if (!info) return React.createElement('div', { className: 'qxsim' }, error
        ? React.createElement('button', { onClick: () => setAttempt(n => n + 1) }, error + ' / ' + t('重试'))
        : t('正在载入千星沙箱…'))
      const id = sessionId + (state.lesson ? ':quick-start' : '')
      return React.createElement(scoped.SimulatorView, { key: id, sessionId: id })
```

</details>

**依据 3 · 源码核查**：[dsh-plugin/lib/index.js:174-194](https://github.com/duduk233/miliastra-beyond-simulator/blob/2f88c2a5872d46fda3a48b924a037601d9fc2d7b/dsh-plugin/lib/index.js#L174-L194)

每个会话路由到当前控制器。

<details>
<summary>查看原文（21行）</summary>

```text
  function getRow(sessionId, workspacePath = '') {
    if (disposed) throw new Error('simulator plugin has been disposed')
    const id = sessionIdOf(sessionId)
    let row = sessions.get(id)
    if (!row) {
      prune()
      row = { original: new SimulatorController(workspacePath), lesson: null, active: 'original' }
      sessions.set(id, row)
    } else if (workspacePath) {
      for (const controller of controllersOf(row)) controller.studio.setWorkspace(workspacePath)
    }
    row.touchedAt = Date.now()
    return row
  }
  return {
    get(sessionId, workspacePath = '') {
      const row = getRow(sessionId, workspacePath)
      const controller = row[row.active]
      controller.touch()
      return controller
    },
```

</details>

**依据 4 · 源码核查**：[dsh-plugin/lib/index.js:390-403](https://github.com/duduk233/miliastra-beyond-simulator/blob/2f88c2a5872d46fda3a48b924a037601d9fc2d7b/dsh-plugin/lib/index.js#L390-L403)

工具从注册表取得活动工程。

<details>
<summary>查看原文（14行）</summary>

```text
      timeoutMs: 10_000,
      isConcurrencySafe: () => false,
      async execute(input, exec) {
        const controller = registry.get(toolSessionId(exec), sessionWorkspace(exec))
        const normalized = { ...input }
        for (const key of ['op', 'args', 'changes', 'annotations']) {
          if (key in input) normalized[key] = jsonParam(input[key])
        }
        const value = await controller.exclusive(() => runProjectTool(controller, name, normalized, exec.signal, 'dsh'))
        if (name === 'qxqy_studio_play_annotate' && input.action === 'show') {
          value.url = `/qxqy-simulator/play?review=1#${value.reviewId}/${encodeURIComponent(toolSessionId(exec))}`
        }
        return value
      },
```

</details>

#### 缺口

- 没有实测两个入口的交接耗时。
  **影响**：不能认定减少返工。
  **进一步探讨**：同一份测试工程核对切换前后控件和来源。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 根目录能直接成为 DSH 插件吗？

**研究主题**：功能与机制、依赖、兼容与流程

#### 完整回答

根包虽然标为私有，但它自身声明 bundle，导出子目录构建后的主入口、技能、预设与客户端。构建脚本生成补丁、打包对应模块并复制技能与预设。宿主依赖 tools 和 webServer，注册工具、编辑接口和试玩资源。客户端在会话视图挂载编辑器。技能另需 skills 和正文文件。旧式预设入口见到已有目标会直接跳过，失败只记日志；官方预设行还有模块存在条件。因此编辑器能打开不代表用户预设已经升级。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:1-25](https://github.com/duduk233/miliastra-beyond-simulator/blob/2f88c2a5872d46fda3a48b924a037601d9fc2d7b/package.json#L1-L25)

根包身份和入口。

<details>
<summary>查看原文（25行）</summary>

```text
{
  "name": "dsh-plugin-beyond-simulator",
  "version": "3.1.0",
  "description": "千星奇域客户端 UI 编辑与试玩模拟器 for DeepSeek Harness",
  "private": true,
  "type": "module",
  "packageManager": "pnpm@10.15.0",
  "engines": {
    "node": ">=22"
  },
  "main": "dsh-plugin/dist/index.js",
  "exports": {
    ".": "./dsh-plugin/dist/index.js",
    "./skill": "./dsh-plugin/dist/skill.js",
    "./preset": "./dsh-plugin/dist/preset.js",
    "./client": "./dsh-plugin/dist/client.js",
    "./cordis.patch.yml": "./dsh-plugin/cordis.patch.yml",
    "./package.json": "./package.json"
  },
  "files": [
    "dsh-plugin/dist",
    "dsh-plugin/lib/play.html",
    "dsh-plugin/skill.md",
    "dsh-plugin/presets",
    "dsh-plugin/cordis.patch.yml",
```

</details>

**依据 2 · 源码核查**：[package.json:33-47](https://github.com/duduk233/miliastra-beyond-simulator/blob/2f88c2a5872d46fda3a48b924a037601d9fc2d7b/package.json#L33-L47)

声明补丁和构建准备。

<details>
<summary>查看原文（15行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": "./dsh-plugin/cordis.patch.yml"
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-client-ui-slots",
        "@deepseek-ai/dsh-client-ui-conversation"
      ],
      "platform": "web"
    }
  },
  "scripts": {
    "prepare": "node scripts/build.mjs dsh-plugin",
    "build": "node scripts/build.mjs",
```

</details>

**依据 3 · 源码核查**：[scripts/build.mjs:72-81](https://github.com/duduk233/miliastra-beyond-simulator/blob/2f88c2a5872d46fda3a48b924a037601d9fc2d7b/scripts/build.mjs#L72-L81)

按模块构建和复制。

<details>
<summary>查看原文（10行）</summary>

```text
    await writeFile(join(root, 'dsh-plugin/cordis.patch.yml'), patch)
    for (const name of ['index', 'worker', 'skill', 'preset']) {
      await bundle(`dsh-plugin/lib/${name}.js`, join(output, `${name}.js`), false, dshExternal)
    }
    await bundle('dsh-plugin/lib/play-renderer.js', join(output, 'play-renderer.js'), true)
    await build({ absWorkingDir: root, entryPoints: ['dsh-plugin/lib/client.js'], outfile: join(output, 'client.js'), bundle: true, format: 'iife', minify: true, platform: 'browser', target: 'es2022' })
    await copyFile(join(root, 'skill/SKILL.md'), join(root, 'dsh-plugin/skill.md'))
    const presets = join(root, 'dsh-plugin/presets')
    await cleanGenerated(presets, join(root, 'dsh-plugin'))
    await cp(join(root, 'agent/wonderland-lua-builder'), join(presets, 'wonderland-lua-builder'), { recursive: true, filter: distributable })
```

</details>

**依据 4 · 源码核查**：[dsh-plugin/cordis.patch.yml:1-14](https://github.com/duduk233/miliastra-beyond-simulator/blob/2f88c2a5872d46fda3a48b924a037601d9fc2d7b/dsh-plugin/cordis.patch.yml#L1-L14)

挂载根包和预设路径。

<details>
<summary>查看原文（14行）</summary>

```text
- insert:
    - id: qxqy-simulator
      name: dsh-plugin-beyond-simulator
    - id: qxqy-simulator-skill
      name: dsh-plugin-beyond-simulator/skill
    - id: qxqy-simulator-preset-legacy
      name: dsh-plugin-beyond-simulator/preset
    - id: qxqy-simulator-preset
      name: '@deepseek-ai/dsh-agent-preset'
      disabled: !!js "(()=>{try{const m=process.getBuiltinModule('node:module'),a=typeof baseUrl!=='undefined'?baseUrl:(process.argv[1]||process.cwd()+'/package.json');m.createRequire(a).resolve('@deepseek-ai/dsh-agent-preset');return false}catch{return true}})()"
      config:
        id: wonderland-lua-builder
        name: "千星 2D+Lua 游戏制作"
        description: "按策划案、HTML 效果展示、TDD 测试用例、千星美术素材、Lua 实现、测试、真机试玩与修复七步制作 2D+Lua 游戏。"
```

</details>

**依据 5 · 源码核查**：[dsh-plugin/lib/index.js:19-19](https://github.com/duduk233/miliastra-beyond-simulator/blob/2f88c2a5872d46fda3a48b924a037601d9fc2d7b/dsh-plugin/lib/index.js#L19-L19)

必需服务。

```text
export const inject = ['tools', 'webServer']
```

**依据 6 · 源码核查**：[dsh-plugin/lib/index.js:559-571](https://github.com/duduk233/miliastra-beyond-simulator/blob/2f88c2a5872d46fda3a48b924a037601d9fc2d7b/dsh-plugin/lib/index.js#L559-L571)

宿主注册。

<details>
<summary>查看原文（13行）</summary>

```text
export function apply(ctx) {
  localFont()
  const registry = createRegistry()
  // Install cleanup before registration can throw, and let Cordis await workers.
  ctx.effect(() => () => registry.dispose(), 'qxqy-simulator: dispose sessions')
  registerTools(ctx, registry)
  registerApi(ctx, registry, createUpdateChecker({ packageName: manifest.name, currentVersion: manifest.version }))
  registerPlayPage(ctx)
  registerPlayRenderer(ctx)
  registerRoute(ctx, { kind: 'prefix', path: '/qxqy-assets', handler: (request, response) => serveImageAsset(request, response) })
  registerRoute(ctx, { kind: 'prefix', path: '/qxqy-audio', handler: (request, response) => serveAudioAsset(request, response) })
  registerRoute(ctx, { kind: 'prefix', path: '/qxqy-vfx', handler: (request, response) => serveUIVfxAsset(request, response) })
  registerRoute(ctx, { kind: 'prefix', path: '/qxqy-font', handler: serveLocalFont })
```

</details>

**依据 7 · 源码核查**：[dsh-plugin/lib/client.js:61-87](https://github.com/duduk233/miliastra-beyond-simulator/blob/2f88c2a5872d46fda3a48b924a037601d9fc2d7b/dsh-plugin/lib/client.js#L61-L87)

客户端槽位。

<details>
<summary>查看原文（27行）</summary>

```text
    exports.inject = ['slots']
    exports.apply = ctx => {
      editor.ensureStyle()
      ctx.effect(() => editor.removeStyle, 'qxqy-simulator: style cleanup')
      let title = () => t('模拟器')
      // Harness caches tab labels and refreshes them on its locale registry's
      // revision. Publish the plugin's selected language through that registry
      // without changing the host preference or re-registering the editor slot.
      // Optional injection keeps hosts without a locale service usable.
      ctx.inject(['locale'], scope => {
        let removeDictionary, previous
        const translate = scope.locale.bind('qxqy-simulator')
        title = () => translate('title')
        const publish = () => {
          const value = t('模拟器')
          if (value === previous) return
          previous = value
          removeDictionary?.()
          removeDictionary = scope.locale.register('qxqy-simulator', { en: { title: value }, zh: { title: value } })
        }
        scope.effect(() => {
          publish()
          const unsubscribe = subscribeLocale(publish)
          return () => { unsubscribe(); title = () => t('模拟器'); removeDictionary?.() }
        }, 'qxqy-simulator: tab language')
      })
      ctx.slots.inject('conversation.view', () => ctx.slots.register({ name: 'conversation.view', id: 'qxqy-simulator', order: 20, label: () => title() }, SimulatorSession))
```

</details>

**依据 8 · 源码核查**：[dsh-plugin/lib/skill.js:4-26](https://github.com/duduk233/miliastra-beyond-simulator/blob/2f88c2a5872d46fda3a48b924a037601d9fc2d7b/dsh-plugin/lib/skill.js#L4-L26)

正文缺失报错。

<details>
<summary>查看原文（23行）</summary>

```text
export const inject = ['skills']

export const SKILL_NAME = 'qxqy-simulator'
export const SKILL_DESCRIPTION = '使用千星沙箱 UI 模拟器编辑工程、配置服务端逻辑、导入导出 GIA、试玩、截图和回放。操作 /editor 的 WebMCP、DeepSeek Harness 的“模拟器”标签或独立 MCP 的 qxqy_studio_*、qxqy_server_logic_* 工具时使用。'

function loadSkillContent() {
  const candidates = [
    new URL('../skill.md', import.meta.url),
    new URL('../../skill/SKILL.md', import.meta.url),
  ]
  const hit = candidates.find((url) => existsSync(url))
  if (!hit) throw new Error('simulator skill body is missing')
  return readFileSync(hit, 'utf8')
}

export function apply(ctx) {
  ctx.skills.register({
    name: SKILL_NAME,
    description: SKILL_DESCRIPTION,
    source: 'runtime',
    content: loadSkillContent(),
  })
}
```

</details>

**依据 9 · 源码核查**：[dsh-plugin/lib/preset.js:48-66](https://github.com/duduk233/miliastra-beyond-simulator/blob/2f88c2a5872d46fda3a48b924a037601d9fc2d7b/dsh-plugin/lib/preset.js#L48-L66)

旧预设存在时跳过。

<details>
<summary>查看原文（19行）</summary>

```text
export function apply(ctx) {
  void (async () => {
    const source = resolvePresetSource()
    const home = resolveDshHome()
    const target = join(home, PRESET_ROOT_NAME, PRESET_ID)
    try {
      if (!source) throw new Error(`bundled agent preset "${PRESET_ID}" is missing from the package`)
      if (existsSync(target)) {
        log(ctx, 'info', `[qxqy-simulator-preset] agent preset "${PRESET_ID}" already installed at ${target}; skipping (delete it to reinstall)`)
        return
      }
      await mkdir(join(home, PRESET_ROOT_NAME), { recursive: true })
      await cp(source, target, { recursive: true })
      log(ctx, 'info', `[qxqy-simulator-preset] agent preset "${PRESET_ID}" installed → ${target}`)
    } catch (error) {
      // 安装失败只损失预设，主插件与技能正文不受牵连。
      log(ctx, 'error', `[qxqy-simulator-preset] failed to install preset "${PRESET_ID}": ${error instanceof Error ? error.message : String(error)}`)
    }
  })()
```

</details>

#### 缺口

- 没有构建或检查实际安装文件。
  **影响**：不能确认特定版本宿主加载组合。
  **进一步探讨**：在测试配置分别核对三类入口和旧预设内容。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 返回原工程和看到截图能保证什么？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

HTTP 入口以会话标识找到工作区，打开示例时从源读取数据并建立独立控制器，生成 tutorials 目录下的建议路径。先停当前试玩才切换，取消或失败时释放未接管的新副本。返回要等待未完成的打开动作，再停试玩并指回原控制器。按活动指针路由便于共用工具，但注册表容量不足时能清退无工作进程、无挂起请求的旧会话，不能依赖内存长期保留。截图工具请求画面后还要用附件服务保存，缺服务会报错，素材警告也会单独显示。应同时核查控件树和素材，不能仅凭一张图宣布完整。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-plugin/lib/index.js:517-526](https://github.com/duduk233/miliastra-beyond-simulator/blob/2f88c2a5872d46fda3a48b924a037601d9fc2d7b/dsh-plugin/lib/index.js#L517-L526)

HTTP 分派。

<details>
<summary>查看原文（10行）</summary>

```text
        const workspacePath = await lookupSessionWorkspace(body.sessionId, {
          sessions: ctx.get?.('sessions'),
          sessionPersistence: ctx.get?.('sessionPersistence'),
        })
        if (action === 'quick-start-info' || action === 'quick-start-open' || action === 'quick-start-back') {
          const value = action === 'quick-start-info' ? registry.quickStartInfo
            : action === 'quick-start-open' ? await registry.openQuickStart(body.sessionId, workspacePath, abort.signal)
              : await registry.backQuickStart(body.sessionId, workspacePath)
          sendJson(response, 200, { ok: true, value, error: null })
          return
```

</details>

**依据 2 · 源码核查**：[dsh-plugin/lib/index.js:201-232](https://github.com/duduk233/miliastra-beyond-simulator/blob/2f88c2a5872d46fda3a48b924a037601d9fc2d7b/dsh-plugin/lib/index.js#L201-L232)

切换与取消路径。

<details>
<summary>查看原文（32行）</summary>

```text
        let lesson = row.lesson
        if (lesson && !lesson.quickStart) throw new Error('教学副本已用于其他工程，请先保存并重新启动宿主')
        if (!lesson) {
          const data = await source.load(AbortSignal.any([shutdown.signal, ...(signal ? [signal] : [])]))
          if (disposed) throw new Error('simulator plugin has been disposed')
          lesson = new SimulatorController(row.original.activeWorkspacePath())
          try {
            lesson.importData('json', data, 'flappy-fish.save.json')
            lesson.quickStart = { ...source.info, originalId: id,
              savePath: `tutorials/flappy-fish-${createHash('sha256').update(id).digest('hex').slice(0, 8)}.save.json` }
          } catch (error) { await lesson.dispose(); throw error }
        }
        try {
          await row[row.active].play('stop')
          if (disposed || signal?.aborted) throw new Error('示例打开已取消')
        } catch (error) { if (lesson !== row.lesson) await lesson.dispose(); throw error }
        row.lesson = lesson
        row.active = 'lesson'
        row.touchedAt = Date.now()
        return lesson.get()
      })().finally(() => pending.delete(id))
      pending.set(id, task)
      return task
    },
    async backQuickStart(sessionId, workspacePath) {
      const id = sessionIdOf(sessionId), row = getRow(id, workspacePath)
      await pending.get(id)
      await row[row.active].play('stop')
      if (disposed) throw new Error('simulator plugin has been disposed')
      row.active = 'original'
      row.touchedAt = Date.now()
      return row.original.get()
```

</details>

**依据 3 · 源码核查**：[dsh-plugin/lib/index.js:159-173](https://github.com/duduk233/miliastra-beyond-simulator/blob/2f88c2a5872d46fda3a48b924a037601d9fc2d7b/dsh-plugin/lib/index.js#L159-L173)

按使用时间清退。

<details>
<summary>查看原文（15行）</summary>

```text
  const sessions = new Map()
  const source = createQuickStartSource()
  const pending = new Map()
  const shutdown = new AbortController()
  let disposed = false
  const controllersOf = row => [row.original, row.lesson].filter(Boolean)
  function prune() {
    if (sessions.size < MAX_SESSIONS) return
    const oldest = [...sessions.entries()].filter(([id, row]) => !pending.has(id) && !controllersOf(row).some(c => c.worker || c.pending.size))
      .sort((a, b) => a[1].touchedAt - b[1].touchedAt)[0]
    if (oldest) {
      sessions.delete(oldest[0])
      void Promise.all(controllersOf(oldest[1]).map(c => c.dispose()))
    }
  }
```

</details>

**依据 4 · 源码核查**：[dsh-plugin/lib/index.js:407-435](https://github.com/duduk233/miliastra-beyond-simulator/blob/2f88c2a5872d46fda3a48b924a037601d9fc2d7b/dsh-plugin/lib/index.js#L407-L435)

截图、素材警告和附件服务依赖。

<details>
<summary>查看原文（29行）</summary>

```text
  ctx.tools.register(defineTool({
    name: 'qxqy_studio_play_screenshot',
    description: '获取当前试玩 Runtime 画面的 PNG。Host 与独立试玩页共用 Runtime scene 树（同级先出现的子节点在上）再画成 PNG，不需要打开试玩页或切换标签。传 inspect:true 时同时返回运行控件树。仅在需要观察运行时画面、动画或交互结果时调用；若要看编辑器舞台，请改用 qxqy_studio_ui_screenshot。不会步进时间，也不替代 get {inspect:true} 的结构化断言。',
    parameters: {
      inspect: { type: 'boolean', description: '同时返回运行控件树与用于 qxqy_studio_play_annotate 的 captureId' },
    },
    output: {
      schema: { type: 'json' },
      render: (_args, value) => {
        const text = `试玩截图：${value.canvasId || 'unknown'}，Frame ${value.frame ?? 0}，${value.width || 0}×${value.height || 0}`
          + (value.assetWarnings?.length ? `\n素材加载失败（画面中为占位框）：${JSON.stringify(value.assetWarnings)}` : '')
        const content = [{ type: 'text', text }]
        if (value.image) content.push({ type: 'image', attachment: value.image })
        if (value.tree) content.push({ type: 'text', text: JSON.stringify({ captureId: value.captureId, tree: value.tree }, null, 2) })
        return content
      },
    },
    timeoutMs: SCREENSHOT_TIMEOUT_MS + 1_000,
    isConcurrencySafe: () => false,
    async execute(args, exec) {
      const controller = registry.get(toolSessionId(exec), sessionWorkspace(exec))
      const captured = await controller.requestScreenshot({ inspect: args?.inspect === true }, exec.signal)
      const attachments = ctx.get?.('attachments')
      if (!attachments?.saveImage) throw new Error('Harness attachment service is unavailable; cannot return screenshot to AI')
      const ref = await attachments.saveImage({
        data: captured.data,
        mediaType: 'image/png',
        name: `qxqy-play-${captured.canvasId || 'canvas'}-f${captured.frame}.png`,
      })
```

</details>

#### 缺口

- 未实测会话清退及截图渲染。
  **影响**：未保存修改和画面一致性没有保证。
  **进一步探讨**：用可丢弃副本检查切换、清退、重载及附件缺失。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么情况下值得做一轮试验？

**研究主题**：效果与总成本、采用判断

#### 完整回答

建议已有 DSH 的创作者先用空白工程，记录原标记，再进示例只改一处控件，截图并返回核对。需要保留时另存到明确的测试路径并重新打开。无工作区、截图缺失或副本无法辨认时停止编辑，回到独立网页和已知备份。首次成本包括核对宿主与 Node、构建和准备样本；持续有模型、附件和本机运行负担；退出要核对本地存档和已复制预设。每次有效往返分别记人工分钟和实际调用费用。

#### 证据与依据

**依据 1 · 作者声明**：[dsh-plugin/README.md:7-7](https://github.com/duduk233/miliastra-beyond-simulator/blob/2f88c2a5872d46fda3a48b924a037601d9fc2d7b/dsh-plugin/README.md#L7-L7)

插件和宿主版本需分别核验。

```text
插件需要 Node.js 22+。CLI 还要满足宿主要求，Harness 0.2.2 需要 Node.js 24.9+，[0.3.0-rc.1](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.3.0-rc.1) 和 0.3.0-rc.2 要求 `^24.22.3 || >=26.13.1`。GitHub 源码安装另需 Git。以下为 CLI Web 安装示例，Desktop 内置命令与 profile 操作见[恢复指引](docs/session-recovery.md#用户恢复步骤)。任选一种：
```

**依据 2 · 作者声明**：[dsh-plugin/README.md:39-39](https://github.com/duduk233/miliastra-beyond-simulator/blob/2f88c2a5872d46fda3a48b924a037601d9fc2d7b/dsh-plugin/README.md#L39-L39)

作者说明重启的影响。

```text
每个真实 DSH 对话保留原工程和独立教学副本。打开示例不写盘、不覆盖原存档，清除发布者的脚本同步路径；首次保存使用独立的 `tutorials/` 建议路径。切换前停止旧试玩，HTTP、AI 工具及新试玩共同操作当前副本；「返回原工程」恢复原编辑与保存关联，再次打开示例复用已有修改。刷新或重开模拟器页恢复宿主内当前副本及各自浏览器引导进度，不创建虚假的 Harness 对话。宿主重启会丢失未保存副本，重启前须保存。
```

**依据 3 · 源码核查**：[dsh-plugin/lib/workspace-archives.js:20-25](https://github.com/duduk233/miliastra-beyond-simulator/blob/2f88c2a5872d46fda3a48b924a037601d9fc2d7b/dsh-plugin/lib/workspace-archives.js#L20-L25)

工作区无效时返回未绑定。

```text
export function listWorkspaceArchives(workspacePath) {
  if (!workspacePath) return { bound: false, archives: [] }
  const root = resolve(workspacePath)
  if (!existsSync(root)) return { bound: false, archives: [] }
  return listSharedWorkspaceArchives(root)
}
```

**依据 4 · 源码核查**：[dsh-plugin/lib/preset.js:55-61](https://github.com/duduk233/miliastra-beyond-simulator/blob/2f88c2a5872d46fda3a48b924a037601d9fc2d7b/dsh-plugin/lib/preset.js#L55-L61)

可能写入持久预设。

```text
      if (existsSync(target)) {
        log(ctx, 'info', `[qxqy-simulator-preset] agent preset "${PRESET_ID}" already installed at ${target}; skipping (delete it to reinstall)`)
        return
      }
      await mkdir(join(home, PRESET_ROOT_NAME), { recursive: true })
      await cp(source, target, { recursive: true })
      log(ctx, 'info', `[qxqy-simulator-preset] agent preset "${PRESET_ID}" installed → ${target}`)
```

#### 缺口

- 实际资源消耗与恢复时间未知。
  **影响**：不能建议直接迁移正式工程。
  **进一步探讨**：单独记录往返、保存和重载开销。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 把副本来源附到截图是否能减少误判？

**研究主题**：新假设与验证

#### 完整回答

未验证的办法是把当前副本类型和存档标识附到截图说明，与现有画布和帧号一起出现。用两份同名画布但控件不同的测试工程交替截图，对照现有说明与增加来源的说明。若归属错误率不降或核查时间上升，则不增加标识。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-plugin/lib/index.js:415-421](https://github.com/duduk233/miliastra-beyond-simulator/blob/2f88c2a5872d46fda3a48b924a037601d9fc2d7b/dsh-plugin/lib/index.js#L415-L421)

当前呈现强调画布和帧。

```text
      render: (_args, value) => {
        const text = `试玩截图：${value.canvasId || 'unknown'}，Frame ${value.frame ?? 0}，${value.width || 0}×${value.height || 0}`
          + (value.assetWarnings?.length ? `\n素材加载失败（画面中为占位框）：${JSON.stringify(value.assetWarnings)}` : '')
        const content = [{ type: 'text', text }]
        if (value.image) content.push({ type: 'image', attachment: value.image })
        if (value.tree) content.push({ type: 'text', text: JSON.stringify({ captureId: value.captureId, tree: value.tree }, null, 2) })
        return content
```

**依据 2 · 源码核查**：[dsh-plugin/lib/index.js:189-194](https://github.com/duduk233/miliastra-beyond-simulator/blob/2f88c2a5872d46fda3a48b924a037601d9fc2d7b/dsh-plugin/lib/index.js#L189-L194)

活动控制器决定数据来源。

```text
    get(sessionId, workspacePath = '') {
      const row = getRow(sessionId, workspacePath)
      const controller = row[row.active]
      controller.touch()
      return controller
    },
```

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
