# dsh-convenient-window · 便捷窗口

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[8241d51](https://github.com/ximizhou/convenient_window_free/tree/8241d51c74ce45b6fb3cb2b6102e2468cf0b5223/apps/dsh-plugin)

<!-- BEGIN META -->
[![GitHub ★ 202](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=202&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ximizhou/convenient_window_free) [![npm 30d 435](https://img.shields.io/static/v1?label=npm+30d&message=435&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-convenient-window) [![最新发布 2026-11-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-convenient-window)
<!-- END META -->

> **功能**：在 DSH 侧栏管理 Windows 窗口贴边、触发角、鼠标手势和布局，并提供截图与识别入口。

> **亮点**：[Q01](#research-q01) 显示固定产品将既有桌面设置、窗口控制和诊断纳入 DSH profile。[Q02](#research-q02) 和 [Q03](#research-q03) 让用户区分助手就绪、设置保存及应用回执。

> **主要限制**：[Q02](#research-q02) 的制品身份和就绪检查无法代替真实 Windows 兼容。[Q03](#research-q03) 中设置写入与运行应用分步，出现异常时须核对实际窗口和助手。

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
  - [Q01 · 什么桌面任务适用，DSH 集成具体增加哪一步？](#detail-section-11)
  - [Q02 · Windows 助手如何启动，如何分辨准备失败？](#detail-section-12)
  - [Q03 · 页面保存、引擎应用和运行权限能否分别核对？](#detail-section-13)
  - [Q04 · 关闭页签、停用与卸载各自需要核对什么？](#detail-section-14)
  - [Q05 · 把布局回读和终止状态一并显示能否降低退出错误？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：适合在同一 Windows DSH 桌面反复整理普通窗口、且需要集中管理贴边和布局的使用者。

系统贴靠、手工调整或独立窗口工具能完成常见任务。插件提供集中设置，与独立工具相比其引擎主要复用。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 侧栏设置 | 集中配置贴边、触发角和手势 | 使用兼容 Windows DSH 与助手 |
| 窗口布局 | 保存和请求恢复常用布局 | 需核对实际窗口和显示器 |
| 助手控制 | 查看运行诊断及退出 | 界面状态需与原生进程一致 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| 兼容的 Windows x64 与 DSH 版本 | 必需 | 挂载面板和本机助手 | 不适用或无法启动 |
| 固定助手及原生服务制品 | 必需 | 真正执行窗口操作 | 校验失败后保持停止 |
| 本机 profile 与宿主连接服务 | 必需 | 保存设置并约束访问 | 拒绝或无法加载控制器 |
| 额外系统授权 | 特定功能需要 | 操作相应本机窗口或启动项 | 保持普通权限并避开该功能 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 检查 | 用户核对版本、profile 和制品 | 没有其他助手占用 |
| 设置 | 用户在兼容宿主观察一个普通窗口 | 保存、应用和布局分别可核对 |
| 退出 | 用户停用并检查后台与窗口 | 异常时回到系统手工方案 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次 | 打包助手及本机资源 | 核对宿主、权限和旧配置 | 时间未测 |
| 持续 | 后台助手、布局和快捷键 | 核查冲突及显示器变化 | 节省操作时间未知 |
| 故障及退出 | 软件回退与配置备份 | 分别核对界面、窗口和进程 | 恢复与退出耗时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 集中设置 | DSH 主视图和侧栏挂载 | 实际可用性及节时 |
| 布局 | 受限请求交给助手 | 多屏与窗口状态的正确性 |
| 进程退出 | 宿主作用域关闭所属小程序 | 真实桌面恢复和跨宿主竞争 |

> **思考**：[Q02](#research-q02) 的制品身份和就绪检查无法代替真实 Windows 兼容。[Q03](#research-q03) 中设置写入与运行应用分步，出现异常时须核对实际窗口和助手。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 显示固定产品将既有桌面设置、窗口控制和诊断纳入 DSH profile。[Q02](#research-q02) 和 [Q03](#research-q03) 让用户区分助手就绪、设置保存及应用回执。

[Q02](#research-q02) 通过固定清单和就绪回执区分可加载与可用，[Q03](#research-q03) 的版本核对可借鉴，但需把落盘与实际应用分开核验。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的制品身份和就绪检查无法代替真实 Windows 兼容。[Q03](#research-q03) 中设置写入与运行应用分步，出现异常时须核对实际窗口和助手。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 建议先在兼容 Windows 测试面观察一个普通窗口。版本或助手情况不明，或无法核对停用后状态时，用系统工具继续整理。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核对固定宿主、Web 面板、打包映射和助手控制流程。未执行 Windows、下载发布包或确认桌面任务效果。

- 已检查：作者 README、包清单、源码路径 apps/dsh-plugin/package.json、apps/dsh-plugin/src/client.js、apps/dsh-plugin/scripts/build.mjs、apps/dsh-plugin/host/panel-controller.js、apps/dsh-plugin/host/helper.js、apps/dsh-plugin/host/assets.js、apps/dsh-plugin/host/native-service.js、apps/dsh-plugin/README.md、apps/dsh-plugin/host/index.js、apps/dsh-plugin/host/settings.js 及固定范围 inventory；组件：apps/dsh-plugin。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：只核对固定 apps/dsh-plugin、其共享组件构建映射及发布清单。未执行 Rust 助手、Windows、宿主、原生命令或外部服务。
- 下一步：在可以恢复的独立 Windows 配置核对一个普通窗口的布局、运行诊断、停用和退出。通过标准由用户观察实际状态。

**分析版本**

- **仓库**：[ximizhou/convenient_window_free](https://github.com/ximizhou/convenient_window_free)
- **版本号**：0.2.0-beta.3（[固定提交 8241d51](https://github.com/ximizhou/convenient_window_free/tree/8241d51c74ce45b6fb3cb2b6102e2468cf0b5223)）
- **版本日期**：2026-11-29（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 推导布局及停止回读作为用户检查入口，效果和人工开销仍待验证。

在可以恢复的独立 Windows 配置核对一个普通窗口的布局、运行诊断、停用和退出。通过标准由用户观察实际状态。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 8 | 1392 | 1375 | 15 | — |
| .md | source | 1 | 172 | — | — | 3337 |
| .mjs | source | 7 | 1182 | 1168 | 16 | — |
| .ts | source | 4 | 219 | 216 | 2 | — |
| .mjs | test | 1 | 448 | 443 | 1 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/ximizhou/convenient_window_free/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/ximizhou/convenient_window_free/issues?q=is%3Aissue+created%3A2026-10-31T07%3A40%3A10.738Z..2026-11-30T07%3A40%3A10.738Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/ximizhou/convenient_window_free/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-10-31T07%3A40%3A10.738Z..2026-11-30T07%3A40%3A10.738Z)



统计日期：2026-11-30。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在兼容的 Windows DSH 桌面上，集中配置窗口功能能否改善重复布局任务，同时让使用者核对实际应用和退出？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 什么桌面任务适用，DSH 集成具体增加哪一步？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

用户在同一 Windows 桌面里同时使用 DSH、浏览器和终端，要重复暂收小窗口并恢复常用布局时，可以在 DSH 侧栏集中调整。合格结果应是窗口出现在预期显示器和大小、重启或切换页签后的状态符合预期，且能退回人工摆放。Windows 自带贴靠和独立窗口管理器可以解决部分同类任务。此包的差异主要是把已有桌面设置、布局和助手的状态放在 DSH profile 中。

子包通过 Cordis 补丁加载宿主，客户端注册主视图及侧栏。构建分别生成 DSH 客户端和浏览器面板，面板输入包含桌面共享组件。控制器会检查恢复数组及数量后交给助手。立即应答只说明已接受请求，实际窗口位置需结合助手后续事件以及用户观察。

#### 证据与依据

**依据 1 · 源码核查**：[apps/dsh-plugin/package.json:25-44](https://github.com/ximizhou/convenient_window_free/blob/8241d51c74ce45b6fb3cb2b6102e2468cf0b5223/apps/dsh-plugin/package.json#L25-L44)

实际导出宿主和客户端，并限定 Windows bundle。

<details>
<summary>查看原文（20行）</summary>

```text
  "exports": {
    ".": "./host/index.js",
    "./client": "./lib/client.js",
    "./package.json": "./package.json"
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml",
      "platforms": [
        "win32"
      ]
    },
    "client": {
      "platform": "web",
      "inject": [
        "@deepseek-ai/dsh-client-ui-layout",
        "@deepseek-ai/dsh-client-ui-sidebar",
        "@deepseek-ai/dsh-client-locale"
      ]
    }
```

</details>

**依据 2 · 源码核查**：[apps/dsh-plugin/src/client.js:39-57](https://github.com/ximizhou/convenient_window_free/blob/8241d51c74ce45b6fb3cb2b6102e2468cf0b5223/apps/dsh-plugin/src/client.js#L39-L57)

语言、主视图及侧栏面板注册。

<details>
<summary>查看原文（19行）</summary>

```text
export function apply(ctx) {
  const ns = 'convenient-window-panel';
  ctx.effect(() =>
    ctx.locale.register(ns, {
      en: { language: 'en-US' },
      zh: { language: 'zh-CN' },
    }),
  );
  const t = ctx.locale.bind(ns);
  ctx.slots.inject('main', () =>
    ctx.slots.register({ name: 'main', key: ID, locale: ns }, () =>
      React.createElement(Shell, { language: t('language') }),
    ),
  );
  ctx.slots.inject('sidebar.panellist', () =>
    ctx.slots.register(
      {
        name: 'sidebar.panellist',
        id: ID,
```

</details>

**依据 3 · 源码核查**：[apps/dsh-plugin/scripts/build.mjs:52-69](https://github.com/ximizhou/convenient_window_free/blob/8241d51c74ce45b6fb3cb2b6102e2468cf0b5223/apps/dsh-plugin/scripts/build.mjs#L52-L69)

构建将客户端和独立面板映射至 lib。

<details>
<summary>查看原文（18行）</summary>

```text
const client = await build({
  ...base,
  entryPoints: ['src/client.js'],
  outfile: 'lib/client.js',
  format: 'cjs',
  minify: true,
  external: ['react'],
  banner: {
    js: `window.__ModuleLoader__.load({id:${JSON.stringify(metadata.name)},factory:(require)=>{var module={exports:{}};var exports=module.exports;`,
  },
  footer: { js: 'return module.exports;}});' },
});
const panel = await build({
  ...base,
  entryPoints: ['src/panel.ts'],
  outfile: 'lib/panel.js',
  platform: 'browser',
  format: 'iife',
```

</details>

**依据 4 · 源码核查**：[apps/dsh-plugin/scripts/build.mjs:105-113](https://github.com/ximizhou/convenient_window_free/blob/8241d51c74ce45b6fb3cb2b6102e2468cf0b5223/apps/dsh-plugin/scripts/build.mjs#L105-L113)

构建检查共享桌面组件与客户端。

```text
const inputs = Object.keys(panel.metafile.inputs);
for (const file of [
  'App.svelte',
  'styles.css',
  'WindowLayouts.svelte',
  'StartupManager.svelte',
  'TaskbarAppearance.svelte',
  'helper-client.ts',
  'i18n.ts',
```

**依据 5 · 源码核查**：[apps/dsh-plugin/host/panel-controller.js:466-483](https://github.com/ximizhou/convenient_window_free/blob/8241d51c74ce45b6fb3cb2b6102e2468cf0b5223/apps/dsh-plugin/host/panel-controller.js#L466-L483)

布局请求先检查形状，再交助手。

<details>
<summary>查看原文（18行）</summary>

```text
        case 'window.layout.restore':
          if (
            !Array.isArray(d.windows) ||
            d.windows.length > 64 ||
            d.windows.some(
              (w) =>
                !plain(w) ||
                typeof w.processName !== 'string' ||
                !plain(w.rect),
            )
          )
            throw Error('invalid-command');
          this.send(b.type, { windows: d.windows }, b.id);
          break;
        default:
          throw Error('invalid-command');
      }
      return { ok: true };
```

</details>

#### 缺口

- 窗口实际摆放和人机操作流未知
  **影响**：不能证明布局恢复的质量或手势节省
  **进一步探讨**：在有兼容宿主的隔离 Windows 测试机核对普通窗口范围与实际位置

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · Windows 助手如何启动，如何分辨准备失败？

**研究主题**：依赖、兼容与流程、功能与机制、工程质量与复用

#### 完整回答

适配清单绑定 DSH 0.2.2-rc.5 和 Windows x64。助手启动前检查平台与文件清单，大小和摘要要与提交内的清单一致，再检查可用监听者，写惰性配置后才进入原生启动流程。原生小程序用自己独立的构建身份验证，并以管道管理连接。助手收到匹配的就绪信息才算连接成功；启动时占用、平台错误、文件缺失、身份不匹配或断连可以分别显现。清单和校验是工件完整性设计，无法独立证明发布文件的来源受信任或目标机器已运行通过。

作者报告 Windows 11 x64 配特定宿主验收，不能将该报告冒充本次实测。助手由本组件的 profile 管理，桌面版、uTools 与 DSH 可能因同一引擎单实例产生竞争，需要确认原宿主退出，再决定启用哪一个。

#### 证据与依据

**依据 1 · 源码核查**：[apps/dsh-plugin/package.json:22-24](https://github.com/ximizhou/convenient_window_free/blob/8241d51c74ce45b6fb3cb2b6102e2468cf0b5223/apps/dsh-plugin/package.json#L22-L24)

声明精确宿主版本。

```text
  "engines": {
    "dsh": "0.2.2-rc.5"
  },
```

**依据 2 · 源码核查**：[apps/dsh-plugin/host/helper.js:87-99](https://github.com/ximizhou/convenient_window_free/blob/8241d51c74ce45b6fb3cb2b6102e2468cf0b5223/apps/dsh-plugin/host/helper.js#L87-L99)

平台、制品与运行准备的源码检查。

<details>
<summary>查看原文（13行）</summary>

```text
  async start() {
    if (this.running) return { alreadyRunning: true, elevated: this.elevated };
    if (process.platform !== 'win32' || process.arch !== 'x64')
      throw Error('unsupported-platform');
    await verifyPayload().catch(() => {
      throw Error('payload-invalid');
    });
    await checkListener(null);
    const inert = await runtimeConfig(initial());
    inert.enabled = false;
    await atomicJSON(this.dir, 'config.json', inert);
    return this.launch('start', null);
  }
```

</details>

**依据 3 · 源码核查**：[apps/dsh-plugin/host/assets.js:13-32](https://github.com/ximizhou/convenient_window_free/blob/8241d51c74ce45b6fb3cb2b6102e2468cf0b5223/apps/dsh-plugin/host/assets.js#L13-L32)

固定文件清单、大小与摘要校验。

<details>
<summary>查看原文（20行）</summary>

```text
// The release manifest is a pinned build input, not a remotely refreshable download policy.
export async function verifyPayload(dir = join(root, 'payload'), exact = true) {
  const names = assets.files.map((f) => f.name).sort();
  if (
    exact &&
    JSON.stringify((await readdir(dir)).sort()) !== JSON.stringify(names)
  )
    throw Error('payload-invalid');
  for (const f of assets.files) {
    const file = join(dir, f.name),
      stat = await lstat(file);
    if (
      !stat.isFile() ||
      stat.size !== f.bytes ||
      createHash('sha256')
        .update(await readFile(file))
        .digest('hex') !== f.sha256
    )
      throw Error('payload-invalid');
  }
```

</details>

**依据 4 · 源码核查**：[apps/dsh-plugin/host/native-service.js:10-29](https://github.com/ximizhou/convenient_window_free/blob/8241d51c74ce45b6fb3cb2b6102e2468cf0b5223/apps/dsh-plugin/host/native-service.js#L10-L29)

验证原生小程序自己的构建身份。

<details>
<summary>查看原文（20行）</summary>

```text
export async function verifyNative(dir = lib) {
  try {
    const identity = JSON.parse(
      await readFile(join(dir, 'native-identity.json'), 'utf8'),
    );
    const path = join(dir, file);
    const info = await lstat(path);
    if (
      identity.name === file &&
      info.isFile() &&
      info.size === identity.bytes &&
      createHash('sha256')
        .update(await readFile(path))
        .digest('hex') === identity.sha256
    )
      return identity;
  } catch {
    /* Missing or truncated bytes are treated alike. */
  }
  throw Error('payload-invalid');
```

</details>

**依据 5 · 源码核查**：[apps/dsh-plugin/host/helper.js:144-155](https://github.com/ximizhou/convenient_window_free/blob/8241d51c74ce45b6fb3cb2b6102e2468cf0b5223/apps/dsh-plugin/host/helper.js#L144-L155)

就绪信息匹配后进入运行态。

<details>
<summary>查看原文（12行）</summary>

```text
          if (!this.ready && m.type === 'helper.ready') {
            if (!matchesReady(m.data, info.pid, info.elevated)) {
              clearTimeout(timer);
              no(Error('incompatible-helper'));
              return;
            }
            clearTimeout(timer);
            this.ready = true;
            this.onFrame?.(m);
            ok();
            return;
          }
```

</details>

**依据 6 · 作者声明**：[apps/dsh-plugin/README.md:23-27](https://github.com/ximizhou/convenient_window_free/blob/8241d51c74ce45b6fb3cb2b6102e2468cf0b5223/apps/dsh-plugin/README.md#L23-L27)

作者报告的验收范围。

```text
设置页直接复用独立桌面版，Windows 助手已装在插件包里，无需再下载一次。

| 插件 | 内置窗口引擎 | 已验收环境 |
| --- | --- | --- |
| **0.2.0-beta.3** | **0.6.11** | Windows 11 x64、DSH **0.2.2-rc.5** |
```

#### 缺口

- 未下载或执行发布制品，也未核对真实平台
  **影响**：未验证作者验收及不同宿主版本
  **进一步探讨**：对照合格制品、支持版本及助手状态

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 页面保存、引擎应用和运行权限能否分别核对？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

控制路由接受本机且经过宿主连接判断的请求，写入分支还限制请求形态。控制器把多个请求串行执行，对过期会话或设置版本拒绝。新增自定义命令需本机确认才可写进面板设置。启动或切换权限是桌面用户的决定，普通权限与额外授权应分别核对，不能从 Web 插件列表推断权限已获批准。

设置保存以临时文件重命名落地，运行配置仍需助手回复确认，超时或失败由控制器处理。写盘成功与助手实际采用是不同判据。应用失败会停止助手，但可能留下已保存的设置，下一次启动需重新核对。如果停止、诊断或原生窗口状态不一致，应保留普通权限并停止试用。

#### 证据与依据

**依据 1 · 源码核查**：[apps/dsh-plugin/host/index.js:96-112](https://github.com/ximizhou/convenient_window_free/blob/8241d51c74ce45b6fb3cb2b6102e2468cf0b5223/apps/dsh-plugin/host/index.js#L96-L112)

宿主控制器及连接参数被实际接线。

<details>
<summary>查看原文（17行）</summary>

```text
export function apply(ctx) {
  const ctl = new PanelController(dataDir(ctx.profileContext));
  ctx.effect(() => {
    void ctl
      .activate(process.env.CW_DSH_LOGIN_DIR, process.env.CW_DSH_LOGIN_ADMIN)
      .catch((error) => {
        ctl.helper.fault = error.message;
      });
    return () => ctl.dispose();
  });
  ctx.effect(() =>
    ctx.webServer.register({
      kind: 'exact',
      path: ROUTE,
      handler: handler(ctl, ctx.connection),
    }),
  );
```

</details>

**依据 2 · 源码核查**：[apps/dsh-plugin/host/panel-controller.js:300-329](https://github.com/ximizhou/convenient_window_free/blob/8241d51c74ce45b6fb3cb2b6102e2468cf0b5223/apps/dsh-plugin/host/panel-controller.js#L300-L329)

串行、设置版本核对及本机确认后保存。

<details>
<summary>查看原文（30行）</summary>

```text
  request(b, signal) {
    if (b?.action === 'observe') return this.observe(b, signal);
    return this.serial(async () => {
      if (this.disposed) throw Error('unloaded');
      await this.load();
      if (b === null) return this.snapshot();
      if (!plain(b) || b.session !== this.session) throw Error('stale');
      if (b.action === 'stop') {
        await this.helper.stop();
        return { ok: true };
      }
      if (b.action === 'save') {
        if (b.rev !== this.v.rev) throw Error('stale');
        const settings = cleanConfig(b.settings);
        const previous = new Set(configuredCommands(this.v.settings));
        const added = configuredCommands(settings).filter(
          (x) => !previous.has(x),
        );
        if (
          added.length &&
          !(await this.helper.native.call('confirm-commands', added))
        )
          throw Error('cancelled');
        const next = { rev: this.v.rev + 1, settings };
        await atomicJSON(this.dir, 'panel-settings.json', {
          format: 2,
          ...next,
        });
        this.v = next;
        return { rev: next.rev };
```

</details>

**依据 3 · 源码核查**：[apps/dsh-plugin/host/settings.js:55-63](https://github.com/ximizhou/convenient_window_free/blob/8241d51c74ce45b6fb3cb2b6102e2468cf0b5223/apps/dsh-plugin/host/settings.js#L55-L63)

临时写入与重命名。

```text
export async function atomicJSON(dir, filename, value) {
  await mkdir(dir, { recursive: true });
  const tmp = join(dir, `.${filename}-${randomUUID()}.tmp`);
  try {
    await writeFile(tmp, JSON.stringify(value), { flag: 'wx', mode: 0o600 });
    await rename(tmp, join(dir, filename));
  } finally {
    await rm(tmp, { force: true }).catch(() => {});
  }
```

**依据 4 · 源码核查**：[apps/dsh-plugin/host/panel-controller.js:426-448](https://github.com/ximizhou/convenient_window_free/blob/8241d51c74ce45b6fb3cb2b6102e2468cf0b5223/apps/dsh-plugin/host/panel-controller.js#L426-L448)

引擎应用成功和停止后失败的分支。

<details>
<summary>查看原文（23行）</summary>

```text
        case 'config.update': {
          if (
            b.rev !== this.v.rev ||
            !Number.isSafeInteger(d.revision) ||
            d.revision < 0
          )
            throw Error('stale');
          const cfg = settingsForHelper(this.v.settings);
          const lang =
            this.view['convenient-window-language'] === 'en-US'
              ? 'en-US'
              : 'zh-CN';
          try {
            await this.helper.apply(
              cfg,
              d.revision,
              gestureLabels(cfg.mouseGestures.gestures, translator(lang)),
            );
          } catch (e) {
            await this.helper.stop();
            throw e;
          }
          return { applied: d.revision };
```

</details>

**依据 5 · 源码核查**：[apps/dsh-plugin/host/helper.js:177-199](https://github.com/ximizhou/convenient_window_free/blob/8241d51c74ce45b6fb3cb2b6102e2468cf0b5223/apps/dsh-plugin/host/helper.js#L177-L199)

等待带身份和版本的助手确认或超时。

<details>
<summary>查看原文（23行）</summary>

```text
        if (this.pending?.id !== id) return;
        clearTimeout(timer);
        this.pending = null;
        code ? reject(Error(code)) : resolve();
      };
      const timer = setTimeout(() => finish('helper-timeout'), 5500);
      this.pending = { id, rev, ok: () => finish(), fail: finish };
      try {
        this.ws.send(
          JSON.stringify({
            id,
            type: 'config.update',
            time: Date.now(),
            data: {
              protocolVersion: 7,
              revision: rev,
              config,
              gestureLabels: labels,
            },
          }),
        );
      } catch {
        finish('helper-disconnected');
```

</details>

#### 缺口

- 运行时安全和机器状态未执行验证
  **影响**：无法确认所有变化均按界面体现
  **进一步探讨**：用普通权限和无敏感内容的测试桌面对照保存、应用和实际状态

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 关闭页签、停用与卸载各自需要核对什么？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断

#### 完整回答

启用的 profile 可以在未打开设置页时启动助手。停用时宿主调用控制器的清理，控制器通知观察者并关闭原生会话。原生层关闭时拒绝未完成请求，并等待子进程退出。作者说明移除包后仍有 profile 设置，若曾启用登录启动，应先在原管理流程停用，再检查退出后没有残留窗口助手或全局快捷键。回退依赖已知兼容版本与设置格式。

适合已有特定 Windows 宿主、确认没有同一工具的并发助手、确需频繁布局切换的用户先观察。首次需要核对制品、权限和旧设置，持续维护涉及个人快捷键和显示器，失败恢复包括检查助手退出与移除不合预期的设置。耗时、资源以及布局恢复可靠性未量化，普通窗口操作可以继续用系统自带功能。

#### 证据与依据

**依据 1 · 源码核查**：[apps/dsh-plugin/host/panel-controller.js:270-297](https://github.com/ximizhou/convenient_window_free/blob/8241d51c74ce45b6fb3cb2b6102e2468cf0b5223/apps/dsh-plugin/host/panel-controller.js#L270-L297)

配置已启用时，宿主无需打开页签即可启动并应用。

<details>
<summary>查看原文（28行）</summary>

```text
  activate(loginDir, requestAdmin) {
    return this.serial(async () => {
      await this.load();
      if (this.disposed || !this.v.settings.enabled || this.helper.running)
        return;
      try {
        // Restore the saved master switch even when the settings tab is never opened.
        await this.helper.start();
        if (
          loginDir &&
          resolve(loginDir).toLowerCase() === resolve(this.dir).toLowerCase() &&
          requestAdmin === '1'
        ) {
          const login = await this.helper.native.call('login');
          if (login.enabled && login.admin) await this.helper.elevation(true);
        }
        const cfg = settingsForHelper(this.v.settings);
        const lang = this.helper.native.lang;
        await this.helper.apply(
          cfg,
          this.v.rev,
          gestureLabels(cfg.mouseGestures.gestures, translator(lang)),
        );
        this.syncHotkeys();
      } catch (e) {
        await this.helper.stop().catch(() => {});
        this.helper.fault = e.message;
      }
```

</details>

**依据 2 · 源码核查**：[apps/dsh-plugin/host/panel-controller.js:486-492](https://github.com/ximizhou/convenient_window_free/blob/8241d51c74ce45b6fb3cb2b6102e2468cf0b5223/apps/dsh-plugin/host/panel-controller.js#L486-L492)

退订并处理助手生命周期。

```text
  dispose() {
    this.disposed = true;
    this.notify();
    return this.helper.dispose
      ? this.helper.dispose()
      : this.serial(() => this.helper.stop());
  }
```

**依据 3 · 源码核查**：[apps/dsh-plugin/host/native-service.js:140-153](https://github.com/ximizhou/convenient_window_free/blob/8241d51c74ce45b6fb3cb2b6102e2468cf0b5223/apps/dsh-plugin/host/native-service.js#L140-L153)

关闭请求管道并等待所属子进程。

<details>
<summary>查看原文（14行）</summary>

```text
  async close() {
    this.closed = true;
    const s = this.session;
    if (!s) return;
    for (const p of s.pending.values()) p.reject(Error('unloaded'));
    s.pending.clear();
    s.child.stdin.end();
    const timer = setTimeout(() => {
      if (this.session === s) s.child.kill();
    }, 6000);
    try {
      await s.done;
    } finally {
      clearTimeout(timer);
```

</details>

**依据 4 · 作者声明**：[apps/dsh-plugin/README.md:93-102](https://github.com/ximizhou/convenient_window_free/blob/8241d51c74ce45b6fb3cb2b6102e2468cf0b5223/apps/dsh-plugin/README.md#L93-L102)

作者说明设置保留、版本限制及共享助手。

<details>
<summary>查看原文（10行）</summary>

```text
卸载保留 profile 中的设置。回退到保存的旧版包时，先移除当前包，再安装旧包；旧版本未必能读取将来的配置格式，不把回退当成无条件兼容。

## 常见问题

- **安装成功但没有页签：** 确认安装到正在使用的 `desktop` profile，并从托盘完全退出后重开 DSH。
- **助手被占用：** 桌面版、uTools 和 DSH 共用单实例窗口引擎。先在原宿主正常关闭助手，再启用这里的总开关。
- **DSH 升级后不兼容：** 本版只声明已验收的 `0.2.2-rc.5`。记录两边版本并反馈，不要通过删除兼容限制强行启用。
- **部分功能入口没显示：** 在右上角齿轮里的功能入口设置中调整。底部空间有限，并非功能被删除。
- **切页后还能工作吗：** 开启后，切换页签和最小化不停止助手；退出 DSH 会停止本插件拥有的进程。
- **能和桌面版互相同步吗：** 两边配置独立保存，不自动同步。
```

</details>

#### 缺口

- 实际 UAC、全局快捷键和卸载留存未运行
  **影响**：无法保证所有原生状态都已恢复
  **进一步探讨**：只在独立测试面核对停用前后状态，必要时使用系统手工整理

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 把布局回读和终止状态一并显示能否降低退出错误？

**研究主题**：新假设与验证、贡献与相对优势

#### 完整回答

在现有助手诊断基础上，可以增加按显示器列出的恢复对象与停止后回读，帮助人区分请求已接受、窗口已迁移和运行已停止。选择相同的普通无敏感窗口，在同一显示器配置对比系统手工操作、现有面板和带回读的面板，记录错窗口比例、退出后仍受快捷键影响的次数以及合格布局的人工耗时。若面板不能更准确识别错误或复核耗时大幅增加，继续保留系统工具或独立桌面版。该改进是从本版存在的诊断与请求答复推导，尚未实现验证。

#### 证据与依据

**依据 1 · 源码核查**：[apps/dsh-plugin/host/panel-controller.js:401-414](https://github.com/ximizhou/convenient_window_free/blob/8241d51c74ce45b6fb3cb2b6102e2468cf0b5223/apps/dsh-plugin/host/panel-controller.js#L401-L414)

诊断显示助手、安装与部分错误状态。

<details>
<summary>查看原文（14行）</summary>

```text
      if (b.action === 'diagnostics') {
        const native = this.helper.native?.session
          ? await this.helper.native.call('status').catch(() => null)
          : null;
        return {
          installed: this.payloadValid,
          development: false,
          helperRunning: !!this.helper.running,
          lastExitCode: native?.lastExitCode ?? null,
          hudTitle: native?.hudTitle ?? null,
          loginTargetValid: native?.loginTargetValid ?? false,
          installedProfile: native?.installedProfile ?? false,
          lastError: this.helper.fault ?? null,
        };
```

</details>

**依据 2 · 源码核查**：[apps/dsh-plugin/host/panel-controller.js:466-483](https://github.com/ximizhou/convenient_window_free/blob/8241d51c74ce45b6fb3cb2b6102e2468cf0b5223/apps/dsh-plugin/host/panel-controller.js#L466-L483)

恢复请求与实际结果是不同事件。

<details>
<summary>查看原文（18行）</summary>

```text
        case 'window.layout.restore':
          if (
            !Array.isArray(d.windows) ||
            d.windows.length > 64 ||
            d.windows.some(
              (w) =>
                !plain(w) ||
                typeof w.processName !== 'string' ||
                !plain(w.rect),
            )
          )
            throw Error('invalid-command');
          this.send(b.type, { windows: d.windows }, b.id);
          break;
        default:
          throw Error('invalid-command');
      }
      return { ok: true };
```

</details>

#### 缺口

- 没有同版 Windows 对照和退出记录
  **影响**：不能推断实际节省操作时间
  **进一步探讨**：通过固定无敏感应用布局比较人工核查与复核开销

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
