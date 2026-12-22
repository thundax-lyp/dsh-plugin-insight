# Antigravity ACP

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[c1dbc68](https://github.com/lili-luo/dsh-plugin-bundle/tree/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-antigravity-acp)

<!-- BEGIN META -->
[![GitHub ★ 375](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=375&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/lili-luo/dsh-plugin-bundle)
<!-- END META -->

> **功能**：将已登录的本机 Antigravity CLI 接入 DSH 模型选择器，通过 ACP 传递会话请求与工具交互。

> **亮点**：让本机 CLI 参与 DSH 会话，模型切换和结果交接可留在同一入口。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：额度提示可能与原生动作未确认同时出现，重发前必须核对执行结果。[Q03](#research-q03)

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
  - [Q01 · 独立 CLI 已能问答，接入 DSH 的增量在哪里？](#detail-section-11)
  - [Q02 · 请求怎样到达本机进程并回到会话？](#detail-section-12)
  - [Q03 · 中断后能否直接重发？](#detail-section-13)
  - [Q04 · 如何判断继续使用是否值得？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已有 agy 的开发者在 DSH 项目会话里切换模型并复核中断位置。

单独开 CLI，手工传递上下文和完成记录。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 模型接入 | 从选择器切换本机 CLI | 登录状态和目录需核对 |
| 工具交接 | 按运行模式路由或镜像步骤 | 镜像依赖宿主接口 |
| 中断处理 | 对照工具完成记录 | 仅覆盖特定错误 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| llm 和 subprocess | 是 | 注册并拉起进程 | 不能正常对话 |
| 已登录 agy | 是 | 提供模型 | 回到官方 CLI 核查 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 开发者核对版本与账号 | 不修改现用配置 |
| 验证 | 发一条无工具的短消息 | 核对会话和终态 |
| 中断 | 对照已有记录 | 不明时停止 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 本地进程与账号 | 核对版本 | 费用未测 |
| 持续 | 额度和进程资源 | 等待与确认 | 重试成本未知 |
| 恢复 | 额外调用风险 | 回查动作 | 耗时未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 会话切换 | 提供模型路由 | 上下文一致性 |
| 中断保护 | 部分异常暂停 | 实际重复率 |

> **思考**：额度提示可能与原生动作未确认同时出现，重发前必须核对执行结果。[Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：让本机 CLI 参与 DSH 会话，模型切换和结果交接可留在同一入口。[Q01](#research-q01) [Q02](#research-q02)

按动作记录决定是否暂停具有复用价值，但需维护两端事件对应关系。[Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

额度提示可能与原生动作未确认同时出现，重发前必须核对执行结果。[Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

仅做不带工具的短文本试验。遇到不明动作先停下核对实际结果，再决定是否从原会话继续。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查进程与中断处理源码，未实测模型可用性和恢复效果。

- 已检查：作者 README、包清单、源码路径 dsh-llm-antigravity-acp/README.md、dsh-llm-antigravity-acp/lib/adapter.js、dsh-llm-antigravity-acp/lib/index.js、dsh-llm-antigravity-acp/package.json、dsh-llm-antigravity-acp/cordis.patch.yml、dsh-llm-antigravity-acp/scripts/build.mjs、dsh-llm-antigravity-acp/lib/client.js、dsh-llm-antigravity-acp/lib/runtime.js、dsh-llm-antigravity-acp/lib/acp-process.js、dsh-llm-antigravity-acp/lib/mcp-bridge.js 及固定范围 inventory；组件：dsh-llm-antigravity-acp。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：检查固定子包双入口、进程、消息和部分工具分支。未运行 CLI、登录或执行本机操作。
- 下一步：用合成中断对照恢复判断和核查时间。[Q04](#research-q04)

**分析版本**

- **仓库**：[lili-luo/dsh-plugin-bundle](https://github.com/lili-luo/dsh-plugin-bundle)
- **版本号**：0.4.9（[固定提交 c1dbc68](https://github.com/lili-luo/dsh-plugin-bundle/tree/c1dbc682119c197376c06dfa3d08a822e7de94ad)）
- **版本日期**：2026-12-21（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

中断时附上最后确认的动作编号或可减少误重试，仍需模拟对照。[Q04](#research-q04)

用合成中断对照恢复判断和核查时间。[Q04](#research-q04)

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 33 | 22803 | 18752 | 3779 | — |
| .md | source | 1 | 232 | — | — | 8239 |
| .mjs | source | 1 | 132 | 102 | 21 | — |
| .ts | source | 30 | 17505 | 13023 | 3535 | — |
| .mjs | test | 26 | 16272 | 14341 | 737 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/lili-luo/dsh-plugin-bundle/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 10](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=10&color=737b86&logo=github)](https://github.com/lili-luo/dsh-plugin-bundle/issues?q=is%3Aissue+created%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z) [![近30天关闭 10](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=10&color=737b86&logo=github)](https://github.com/lili-luo/dsh-plugin-bundle/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z)



统计日期：2026-12-22。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：本机 Antigravity 对话发生中断时，DSH 用户如何决定继续还是停下？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 独立 CLI 已能问答，接入 DSH 的增量在哪里？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

已有本地 agy 登录且常在 DSH 项目会话工作的开发者，可以从同一模型选择器进入 Antigravity，减少在终端重述项目上下文的步骤。插件按目录构造模型列表，只有附件支持存在才声明图片输入。相比直接使用 CLI，新增的是会话接线与工具结果交接，模型本身仍由 CLI 提供。偶尔问一句时单独开终端更简单。合格结果是一轮能归属到目标会话和模型的完整回复，出现型号只说明目录可见。

#### 证据与依据

**依据 1 · 作者声明**：[dsh-llm-antigravity-acp/README.md:3-5](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-antigravity-acp/README.md#L3-L5)

作者说明两端各自压缩上下文。

```text
把本机已登录的 Google Antigravity CLI（`agy`）作为 DeepSeek Harness 的一级模型 provider 接入。模型出现在输入框右下角的模型选择器里，与 DeepSeek、GLM 等直连 provider 同级使用。DSH 和 CLI 分别管理自己的上下文压缩。

**0.4.9**：修复 `agy` 将模型额度耗尽和登录过期提示作为普通回复发出时不切号的问题。换号时保留已有的 DSH 工具结果；原生命令缺少确认记录时暂停，避免自动重复操作。
```

**依据 2 · 源码核查**：[dsh-llm-antigravity-acp/lib/adapter.js:43-51](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-antigravity-acp/lib/adapter.js#L43-L51)

按目录生成可选项。

```text
    listModels(provider) {
        return Promise.resolve(this.runtime.catalog.list().map(model => ({
            provider,
            id: model.id,
            name: this.runtime.modelDisplayName?.(model.id, model.name) ?? model.name,
            description: 'Antigravity via the official ACP server',
            inputModalities: this.imageInput() ? ['text', 'image'] : ['text'],
        })));
    }
```

**依据 3 · 源码核查**：[dsh-llm-antigravity-acp/lib/index.js:241-254](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-antigravity-acp/lib/index.js#L241-L254)

向宿主注册供应商和适配器。

<details>
<summary>查看原文（14行）</summary>

```text
        const offConfigurable = ctx.llm.registerConfigurableProviders([
            {
                provider: config.provider,
                displayName: runtime.displayName(),
                settingsNs,
                settingsPath: [],
                nativeAuth: { env: [], oauth: true },
            },
        ]);
        if (typeof offConfigurable === 'function')
            yield offConfigurable;
        const offAdapter = ctx.llm.registerAdapter([config.provider], adapter);
        if (typeof offAdapter === 'function')
            yield offAdapter;
```

</details>

#### 缺口

- 没有对照工作记录。
  **影响**：不能承诺上下文完全一致。
  **进一步探讨**：用同一无敏感材料比较独立终端和 DSH 回答。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 请求怎样到达本机进程并回到会话？

**研究主题**：功能与机制、依赖、兼容与流程

#### 完整回答

补丁按包名加载 lib/index.js，Web 客户端补充设置和输入框入口。宿主需 llm 与 subprocess，子进程缺少标准流会报错。运行时按账号布局选取进程，使用 CLI 的 ACP 接口，创建会话并将提示交给该会话。上层逐片返回回答，卸载时释放运行时及注册项。桥接路径把单独的工具请求交给带会话标识的路由，原生模式的步骤镜像则依赖额外的 tools 接口与开关。不能从镜像出现推断外部动作已经核实。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-llm-antigravity-acp/package.json:23-47](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-antigravity-acp/package.json#L23-L47)

入口、客户端依赖与版本范围。

<details>
<summary>查看原文（25行）</summary>

```text
  "main": "lib/index.js",
  "exports": {
    ".": "./lib/index.js",
    "./client": "./lib/client.js",
    "./package.json": "./package.json",
    "./locale/*.json": "./locale/*.json"
  },
  "engines": {
    "node": ">=22.19",
    "dsh": ">=0.2.0-rc.1 <0.3.0-0 || >=0.3.0-rc.3 <0.4.0-0"
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "inject": [
        "@deepseek-ai/dsh-client-ui-slots",
        "@deepseek-ai/dsh-client-ui-settings",
        "@deepseek-ai/dsh-client-ui-model-selection",
        "@deepseek-ai/dsh-client-ui-chat",
        "@deepseek-ai/dsh-client-ui-workspace",
        "@deepseek-ai/dsh-api-session-controller",
        "@deepseek-ai/dsh-api-remotes"
```

</details>

**依据 2 · 源码核查**：[dsh-llm-antigravity-acp/cordis.patch.yml:5-7](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-antigravity-acp/cordis.patch.yml#L5-L7)

按包名插入。

```text
- insert:
    - id: llm-antigravity-acp
      name: dsh-llm-antigravity-acp
```

**依据 3 · 源码核查**：[dsh-llm-antigravity-acp/scripts/build.mjs:113-120](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-antigravity-acp/scripts/build.mjs#L113-L120)

生成客户端文件。

```text
  const clientComposed = existsSync(modelSelectionSource)
    ? `${readFileSync(modelSelectionSource, 'utf8')}\n${readFileSync(join(root, 'src', 'client.js'), 'utf8')}`
    : readFileSync(join(root, 'src', 'client.js'), 'utf8')
  return `;(() => {\n${clientComposed}\n})();\n`
}

const clientTarget = join(root, 'lib', 'client.js')
writeFileSync(clientTarget, composeClientBundle())
```

**依据 4 · 源码核查**：[dsh-llm-antigravity-acp/lib/client.js:3549-3569](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-antigravity-acp/lib/client.js#L3549-L3569)

设置与输入槽位。

<details>
<summary>查看原文（21行）</summary>

```text
        ctx.effect(() => ctx.slots.inject('settings.section', () => ctx.slots.register({
          name: 'settings.section',
          id: 'antigravity-acp',
          order: 41,
          label: () => 'Antigravity',
          inject: () => ({ client, settingsStore }),
        }, SettingsCard)), 'antigravity-acp: settings section')
        // Second entry point: the Models page's Antigravity card. Both write
        // `visibleModels` through one remote.
        ctx.effect(() => ctx.slots.inject('settings.models.provider-card', () => ctx.slots.register({
          name: 'settings.models.provider-card',
          key: 'llm-antigravity-acp',
          inject: () => ({ adapter: antigravityModelAdapter(client) }),
        }, MS.ModelSelectionBlock)), 'antigravity-acp: model catalog card')
        ctx.inject(['slots', 'modelDirectories'], (scope) => {
          scope.effect(() => scope.slots.inject('conversation.input.right', () => scope.slots.register({
            name: 'conversation.input.right',
            id: 'antigravity-acp-quota',
            order: 1001,
            inject: (sessionId) => ({ store: scope.modelDirectories.directoryFor(sessionId).store, client, sessionId, settingsStore }),
          }, QuotaPill)), 'antigravity-acp: quota pill')
```

</details>

**依据 5 · 源码核查**：[dsh-llm-antigravity-acp/lib/index.js:23-23](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-antigravity-acp/lib/index.js#L23-L23)

命名注入。

```text
export const inject = ['llm', 'subprocess'];
```

**依据 6 · 源码核查**：[dsh-llm-antigravity-acp/lib/index.js:140-154](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-antigravity-acp/lib/index.js#L140-L154)

进程管道要求。

<details>
<summary>查看原文（15行）</summary>

```text
    const spawnAcp = (argv, cwd, env) => {
        const handle = subprocess.spawn({
            argv,
            cwd,
            stdio: { stdin: 'pipe', stdout: 'pipe', stderr: { maxBytes: 64 * 1024 } },
            graceMs: 5_000,
            env: cliEnv(env),
        });
        if (handle.stdin === undefined || handle.stdout === undefined)
            throw new Error('antigravity-acp: ACP process has no stdio pipes');
        return {
            stdin: handle.stdin,
            stdout: handle.stdout,
            exited: handle.done.then(outcome => ({ code: outcome.exitCode, signal: outcome.signal }), (error) => ({ code: null, signal: error instanceof Error ? error.message : String(error) })),
            terminate: () => handle.terminate(),
```

</details>

**依据 7 · 源码核查**：[dsh-llm-antigravity-acp/lib/index.js:227-254](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-antigravity-acp/lib/index.js#L227-L254)

注册与卸载。

<details>
<summary>查看原文（28行）</summary>

```text
    const adapter = new AntigravityAdapter(runtime, runtime.displayName(), () => attachments() !== undefined);
    let disposed = false;
    let warmupTask;
    registerRemote(ctx);
    ctx.effect(function* () {
        yield async () => {
            disposed = true;
            await runtime.dispose();
            if (warmupTask !== undefined)
                await warmupTask;
        };
        const remoteFiber = ctx.plugin(AntigravityRemote, { runtime, settingsNs });
        if (typeof remoteFiber?.dispose === 'function')
            yield remoteFiber.dispose;
        const offConfigurable = ctx.llm.registerConfigurableProviders([
            {
                provider: config.provider,
                displayName: runtime.displayName(),
                settingsNs,
                settingsPath: [],
                nativeAuth: { env: [], oauth: true },
            },
        ]);
        if (typeof offConfigurable === 'function')
            yield offConfigurable;
        const offAdapter = ctx.llm.registerAdapter([config.provider], adapter);
        if (typeof offAdapter === 'function')
            yield offAdapter;
```

</details>

**依据 8 · 源码核查**：[dsh-llm-antigravity-acp/lib/index.js:279-286](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-antigravity-acp/lib/index.js#L279-L286)

可选镜像注册。

```text
    ctx.inject(['tools'], (toolsCtx) => {
        const tools = toolsCtx.get('tools');
        if (typeof tools?.include !== 'function')
            return;
        const mirrorTool = createNativeMirrorTool((callId, args, signal, sessionId) => runtime.executeNativeMirrorTool(callId, args, signal, sessionId));
        const mirrorRegistry = createNativeMirrorRegistry(config.provider, mirrorTool, () => runtime.engineMode() === 'native' && runtime.mirrorNativeSteps());
        toolsCtx.effect(() => tools.include(mirrorRegistry), 'antigravity-acp: native mirror tool');
    });
```

**依据 9 · 源码核查**：[dsh-llm-antigravity-acp/lib/adapter.js:76-78](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-antigravity-acp/lib/adapter.js#L76-L78)

流委托运行时。

```text
    stream(options) {
        return this.runtime.stream(options);
    }
```

**依据 10 · 源码核查**：[dsh-llm-antigravity-acp/lib/runtime.js:3063-3078](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-antigravity-acp/lib/runtime.js#L3063-L3078)

建立进程对象。

<details>
<summary>查看原文（16行）</summary>

```text
            proc = new AcpProcess({
                argv,
                cwd: frontCwd,
                spawn: this.host.spawnAcp,
                env,
                clientName: engineMode === 'native' ? NATIVE_ACP_CLIENT_NAME : ACP_CLIENT_NAME,
                clientVersion: engineMode === 'native' ? this.fingerprints.pluginVersion() : acpClientVersion(preflight.version),
                log: message => this.host.log.warn(message),
            });
            this.frontWindows.set(proc, { version: preflight.version, binary: preflight.binary, limit, login });
            proc.onExit(error => this.onProcessExit(proc, error));
            await proc.start(120_000);
            if (this.disposed) {
                await proc.stop();
                throw new LlmError(labeled('TRANSPORT', 'Antigravity provider was disposed'), 'TRANSPORT');
            }
```

</details>

**依据 11 · 源码核查**：[dsh-llm-antigravity-acp/lib/runtime.js:3223-3234](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-antigravity-acp/lib/runtime.js#L3223-L3234)

创建会话。

<details>
<summary>查看原文（12行）</summary>

```text
            const result = await proc.newSession({
                cwd: effectiveCwd,
                mcpServers: mount.mcpServers,
                _meta: { antigravity: { systemPrompt: { append: mount.systemAppend } } },
            }, mount.listener, 120_000);
            conv.sessionId = result.sessionId;
            conv.process = proc;
            conv.engineMode = engineMode;
            conv.promptCloak = promptCloak;
            conv.sessionCwd = effectiveCwd;
            conv.configOptions = result.configOptions ?? [];
            conv.model = undefined;
```

</details>

**依据 12 · 源码核查**：[dsh-llm-antigravity-acp/lib/runtime.js:3348-3355](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-antigravity-acp/lib/runtime.js#L3348-L3355)

发送提示并接收完成或错误。

```text
        const generation = ++conv.promptGen;
        turn.promptGen = generation;
        turn.promptEnded = false;
        const p = proc.prompt(conv.sessionId, blocks).then(result => this.settlePromptSuccess(conv, turn, generation, result), (error) => this.settlePromptError(conv, turn, generation, error));
        conv.promptSettled = p.then(() => undefined, () => undefined);
    }
    waitForNativeToolsOrEscape(turn, prevSettled, timeoutMs = 30_000) {
        if (turn.abandoned || turn.inFlightNativeTools.size === 0)
```

**依据 13 · 源码核查**：[dsh-llm-antigravity-acp/lib/acp-process.js:132-139](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-antigravity-acp/lib/acp-process.js#L132-L139)

发出会话请求。

```text
     * @param sessionId - ACP session.
     * @param prompt - prompt content blocks.
     * @returns the prompt result.
     */
    prompt(sessionId, prompt) {
        return this.link().request('session/prompt', { sessionId, prompt });
    }
    /**
```

**依据 14 · 源码核查**：[dsh-llm-antigravity-acp/lib/mcp-bridge.js:232-244](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-antigravity-acp/lib/mcp-bridge.js#L232-L244)

将工具请求交给路由。

<details>
<summary>查看原文（13行）</summary>

```text
            ticks++;
            res.write(': keepalive\n\n');
            if ((typeof progressToken === 'string' || typeof progressToken === 'number')) {
                writeEvent(res, { jsonrpc: '2.0', method: 'notifications/progress', params: { progressToken, progress: ticks, message: 'DeepSeek Harness is running the tool' } });
            }
        }, this.options.keepAliveMs);
        let result;
        try {
            result = await this.router.callTool({ tenantKey, conversationId, name, arguments: args, signal: controller.signal });
        }
        catch (error) {
            result = { content: [{ type: 'text', text: error instanceof Error ? error.message : String(error) }], isError: true };
        }
```

</details>

**依据 15 · 源码核查**：[dsh-llm-antigravity-acp/lib/runtime.js:2128-2139](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-antigravity-acp/lib/runtime.js#L2128-L2139)

按账号槽位逐片返回。

<details>
<summary>查看原文（12行）</summary>

```text
                    throw this.poolExhausted(family, attempted, options.model, cooldownKey);
                }
                if (prevSticky !== undefined && prevSticky !== layout.id && !attempted.has(prevSticky)) {
                    this.host.log.info(`antigravity-acp: proactively rotating ${conv.key} on ${options.model} from "${prevSticky}" to "${layout.id}"`);
                }
                const slot = this.slotFor(layout.id);
                try {
                    for await (const chunk of this.attempt(conv, slot, options)) {
                        emitted = true;
                        yield chunk;
                    }
                    return;
```

</details>

#### 缺口

- 没有实测 CLI 和宿主组合。
  **影响**：会话恢复及工具结果显示未确认。
  **进一步探讨**：在独立配置检查普通文本及取消路径。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 中断后能否直接重发？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

不宜把切换账号视作自动恢复。流已经输出时，上层会记录失败并交由宿主判断后续重试。原生模式遇到额度、限速或认证错误时，还会把本轮记录的动作及存在重放风险的工具调用与成功工具消息的 ID 对照。缺少确认会使运行时忘记会话映射并抛出中断，外层可能显示动作未确认，也可能在额度耗尽时保留额度错误。需先核对实际结果。该方案可借鉴之处是按已确认动作而非只按网络状态决定恢复，但它依赖事件完整、标识匹配和错误分类，不能保证所有异常下仅执行一次。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-llm-antigravity-acp/lib/runtime.js:65-84](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-antigravity-acp/lib/runtime.js#L65-L84)

由动作集合及非错误消息核对。

<details>
<summary>查看原文（20行）</summary>

```text
function nativeActionUnconfirmed(conv, turn, messages) {
    const actions = new Set(turn.nativeActions);
    for (const [id, call] of conv.reportedToolCalls) {
        if (nativeReplayRisk(call))
            actions.add(id);
    }
    if (actions.size === 0)
        return false;
    const recorded = new Set();
    for (const message of messages) {
        if (message.role === 'tool' && !message.isError)
            recorded.add(message.toolCallId);
    }
    for (const id of actions) {
        const mirrorId = turn.completedMirrors.get(id);
        if (mirrorId === undefined || !recorded.has(mirrorId))
            return true;
    }
    return false;
}
```

</details>

**依据 2 · 源码核查**：[dsh-llm-antigravity-acp/lib/runtime.js:3681-3695](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-antigravity-acp/lib/runtime.js#L3681-L3695)

限定模式和失败类型并清除映射。

<details>
<summary>查看原文（15行）</summary>

```text
            const failure = mapError(error);
            const code = failureCode(failure);
            const unsafe = conv.engineMode === 'native' && (code === 'QUOTA' || code === 'RATE_LIMIT' || code === 'AUTH')
                && nativeActionUnconfirmed(conv, turn, options.messages);
            this.clearSteerState(conv, 'The active step failed.');
            conv.backgroundSubagentActive = false;
            conv.reportedToolCalls.clear();
            if (conv.turn === turn)
                conv.turn = undefined;
            conv.dirty = true;
            this.sessions.forget(conv.dshSessionId);
            if (unsafe)
                throw new InterruptedNativeAction(failure);
            throw failure;
        }
```

</details>

**依据 3 · 源码核查**：[dsh-llm-antigravity-acp/lib/runtime.js:2141-2158](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-antigravity-acp/lib/runtime.js#L2141-L2158)

原生未确认与普通已输出路径分开。

<details>
<summary>查看原文（18行）</summary>

```text
                catch (error) {
                    if (error instanceof InterruptedNativeAction) {
                        const retry = await this.recordPostEmitFailure(conv, slot, options.model, family, cooldownKey, attempted, error.failure);
                        // Preserve a terminal quota diagnostic when the pool cannot retry anyway.
                        const terminalQuota = retry === undefined && failureCode(error.failure) === 'QUOTA';
                        throw LlmError.fromFailure({
                            code: terminalQuota ? 'QUOTA' : 'NATIVE_ACTION_UNCERTAIN',
                            message: `Antigravity (${layout.id}, ${options.model}): ${error.message} 原生工具可能已执行，为避免重复操作，未自动重放。请核对执行结果后说明从哪里继续，系统将重新选择可用账号。`,
                        });
                    }
                    if (emitted) {
                        // Chunks were already delivered to the caller so we cannot replay this step
                        // inline, but we still record the account failure and release stickiness.
                        // When another healthy account can serve right now, return a fast retryable
                        // failure so the harness retry layer immediately re-runs this step on it.
                        const retryable = await this.recordPostEmitFailure(conv, slot, options.model, family, cooldownKey, attempted, error);
                        throw retryable ?? error;
                    }
```

</details>

#### 缺口

- 未重放丢失工具结果和同时中断场景。
  **影响**：不能证明实际无重复操作。
  **进一步探讨**：用不产生副作用的模拟事件核查停止理由。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何判断继续使用是否值得？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

建议只让已有账号且版本匹配的人，在独立配置先做一轮不带工具的文本任务。首次核对 Node 22.19 起的运行环境、DSH 分段版本和登录状态。持续记录每个合格回答的额度消耗、进程占用与人工等待时间。若中断后状态不明，先停止并核对宿主与 CLI 记录，切回原供应商，另查本机授权和历史。未验证的设想是把最后确认的动作编号与会话位置一起展示。针对额度用尽与动作未确认并存的合成样本，对照当前错误文本和附带编号的展示，若重复操作意向不降或核验更慢则放弃。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-llm-antigravity-acp/package.json:30-33](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-antigravity-acp/package.json#L30-L33)

运行环境。

```text
  "engines": {
    "node": ">=22.19",
    "dsh": ">=0.2.0-rc.1 <0.3.0-0 || >=0.3.0-rc.3 <0.4.0-0"
  },
```

**依据 2 · 作者声明**：[dsh-llm-antigravity-acp/README.md:13-15](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-antigravity-acp/README.md#L13-L15)

作者说明登录与本地凭据依赖。

```text
**宿主依赖 / Host requirements**：`llm`、`subprocess`。0.4.4 起只在宿主入口的 `inject` 命名导出声明这两个必需服务；补丁负责挂载原有入口。需要本地 `agy` 和账号，可能读取该账号凭据查询额度，并启动 CLI。The provider launches the signed-in CLI and can read local credentials to load plan and quota information. Native mode delegates tool execution to the CLI; the optional bridge uses DSH tools and can rewrite prompt text.

从 0.4.3 起，发行包不再内置第三方 OAuth 客户端密钥。可选的 Cloud Code 查询遇到凭据过期时，插件只在已登录账号的环境中请求官方 CLI 刷新，并重新读取该账号凭据。若 CLI 不可用或未刷新，请在官方 CLI 重新登录。此变更不要求迁移 DSH 配置。
```

**依据 3 · 源码核查**：[dsh-llm-antigravity-acp/lib/index.js:231-254](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-antigravity-acp/lib/index.js#L231-L254)

工具卸载释放路径。

<details>
<summary>查看原文（24行）</summary>

```text
    ctx.effect(function* () {
        yield async () => {
            disposed = true;
            await runtime.dispose();
            if (warmupTask !== undefined)
                await warmupTask;
        };
        const remoteFiber = ctx.plugin(AntigravityRemote, { runtime, settingsNs });
        if (typeof remoteFiber?.dispose === 'function')
            yield remoteFiber.dispose;
        const offConfigurable = ctx.llm.registerConfigurableProviders([
            {
                provider: config.provider,
                displayName: runtime.displayName(),
                settingsNs,
                settingsPath: [],
                nativeAuth: { env: [], oauth: true },
            },
        ]);
        if (typeof offConfigurable === 'function')
            yield offConfigurable;
        const offAdapter = ctx.llm.registerAdapter([config.provider], adapter);
        if (typeof offAdapter === 'function')
            yield offAdapter;
```

</details>

**依据 4 · 源码核查**：[dsh-llm-antigravity-acp/lib/runtime.js:2142-2150](https://github.com/lili-luo/dsh-plugin-bundle/blob/c1dbc682119c197376c06dfa3d08a822e7de94ad/dsh-llm-antigravity-acp/lib/runtime.js#L2142-L2150)

终态可能保留额度提示。

```text
                    if (error instanceof InterruptedNativeAction) {
                        const retry = await this.recordPostEmitFailure(conv, slot, options.model, family, cooldownKey, attempted, error.failure);
                        // Preserve a terminal quota diagnostic when the pool cannot retry anyway.
                        const terminalQuota = retry === undefined && failureCode(error.failure) === 'QUOTA';
                        throw LlmError.fromFailure({
                            code: terminalQuota ? 'QUOTA' : 'NATIVE_ACTION_UNCERTAIN',
                            message: `Antigravity (${layout.id}, ${options.model}): ${error.message} 原生工具可能已执行，为避免重复操作，未自动重放。请核对执行结果后说明从哪里继续，系统将重新选择可用账号。`,
                        });
                    }
```

#### 缺口

- 账号费用、恢复耗时及凭据清理未量化。
  **影响**：不能据此建议迁移工作账号。
  **进一步探讨**：先用模拟事件核对恢复判断，获授权后再计量单轮。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
