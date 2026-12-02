# DSH Codex 模型适配器

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[606d758](https://github.com/yequ172672/dsh-codex-subscription/tree/606d758ac01abc096d91155b57b6dd9361d9a3f0)

<!-- BEGIN META -->
[![GitHub ★ 30](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=30&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/yequ172672/dsh-codex-subscription) [![npm 30d 1,613](https://img.shields.io/static/v1?label=npm+30d&message=1%2C613&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-llm-codex) [![最新发布 2026-11-08](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-08&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-llm-codex)
<!-- END META -->

> **功能**：为 DeepSeek Harness 注册 Codex 模型提供者，连接已有模型配置并将流式响应转换为宿主事件。

> **亮点**：将模型目录、运行时配置和响应流组织成 DSH 可使用的提供者，复用宿主任务组织。[Q01](#research-q01)

> **主要限制**：共享登录的写回默认开启，跨进程、账户许可及产品兼容要单独核对，模型同名也可能接受不同请求参数。[Q01](#research-q01) [Q02](#research-q02)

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
  - [Q01 · 原本需要在两个工具之间切换的人获得了什么实际宿主能力？](#detail-section-11)
  - [Q02 · 共享本地登录状态会带来什么复核和恢复负担？](#detail-section-12)
  - [Q03 · 作者报告能支持哪种采用判断，怎样比较校对和退出成本？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在 DSH 里安排工程任务并使用已获许可的 Codex 模型的使用者。

分别使用原生客户端、服务商明确支持的模型入口或 DSH 现有 provider。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 模型提供者 | 在 DSH 提供模型路由 | 依赖宿主、服务许可和配置 |
| 响应适配 | 转换服务端文本及工具事件 | 请求语义存在模式差异 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH LLM 服务 | 必需 | 注册提供者 | 宿主可能拒绝加载 |
| 有明确许可的服务接入 | 远端使用必需 | 模型目录及调用 | 保留服务商原生方式 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 隔离 | 维护者先设模拟环境 | 发现并校对 host provider |
| 运行 | 模拟同一请求和工具结果 | 对照流与失败边界 |
| 退出 | 检查配置和本地状态 | 移除试用配置并恢复原入口 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 模型访问条件因服务而异 | 核对宿主和许可 | 实际价格未知 |
| 持续 | 远端使用量及本地状态 | 维护兼容和配置 | 频率和费用未测 |
| 失败恢复 | 保留原客户端 | 切回并检查运行状态 | 真实轮换未验证 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 模型统一入口 | 宿主注册和流翻译 | 不同账号的许可及实效 |
| 错误提示 | 部分错误区分与状态检查 | 隔离环境外的真实结果 |

> **思考**：共享登录的写回默认开启，跨进程、账户许可及产品兼容要单独核对，模型同名也可能接受不同请求参数。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：将模型目录、运行时配置和响应流组织成 DSH 可使用的提供者，复用宿主任务组织。[Q01](#research-q01)

运行时保留最后有效配置，单进程内合并刷新并观测状态变化。它仍需依赖服务端契约与宿主稳定性。

<a id="detail-section-5"></a>

### 1.4 主要限制

共享登录的写回默认开启，跨进程、账户许可及产品兼容要单独核对，模型同名也可能接受不同请求参数。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

先用模拟环境校对注册、工具回合和退出。涉及真实模型时以独立核对的许可和账户条件为准。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

核查固定源码接线与作者分层验收材料。未独立运行宿主、账号与远端。

- 已检查：作者 README、包清单、源码路径 README.md、package.json、cordis.bundle.yml、lib/index.js、lib/adapter.js、lib/auth.js、docs/verification-0.2.1.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅查固定源和作者验收记录，不读取真实凭据，不执行插件。
- 下一步：在 mock 中复核流中断和登录状态变化，检查退出再判断兼容。

**分析版本**

- **仓库**：[yequ172672/dsh-codex-subscription](https://github.com/yequ172672/dsh-codex-subscription)
- **版本号**：0.2.1（[固定提交 606d758](https://github.com/yequ172672/dsh-codex-subscription/tree/606d758ac01abc096d91155b57b6dd9361d9a3f0)）
- **版本日期**：2026-11-08（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

在启动时仅呈现配置所有权、适配范围和写入策略，评估是否降低账户及路由误用。[Q03](#research-q03)

在 mock 中复核流中断和登录状态变化，检查退出再判断兼容。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 3 | 336 | — | — | 4678 |
| .js | source | 9 | 1450 | 1107 | 220 | — |
| .mjs | test | 11 | 1009 | 876 | 54 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/yequ172672/dsh-codex-subscription/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/yequ172672/dsh-codex-subscription/issues?q=is%3Aissue+created%3A2026-11-02T02%3A09%3A25.610Z..2026-12-02T02%3A09%3A25.610Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/yequ172672/dsh-codex-subscription/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T02%3A09%3A25.610Z..2026-12-02T02%3A09%3A25.610Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：DSH 使用者能否让已有授权的模型访问接入宿主 LLM，并控制适配器对本地登录状态与请求语义的影响？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 原本需要在两个工具之间切换的人获得了什么实际宿主能力？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

已获模型访问许可的用户若需要集中使用一个 DSH 界面，可将该包作为一个宿主 LLM 路由。入口注入 llm，创建适配器和凭据对象，注册 provider 和设置表单，通过懒取配置吸收可变字段。适配器把宿主请求送往服务端，将事件流解析并翻译为宿主结果。不同凭据模式的请求语义不完全相同，订阅分支主动清掉一些普通参数；因此迁移到同名模型不能推导输出、行为和调用参数完全等价。相对原生客户端，增量是把模型响应与 DSH 工具语义组织为同一个入口。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:99-116](https://github.com/yequ172672/dsh-codex-subscription/blob/606d758ac01abc096d91155b57b6dd9361d9a3f0/lib/index.js#L99-L116)

配置更新和错误后保留有效配置。

<details>
<summary>查看原文（18行）</summary>

```text
export function apply(ctx, config) {
  let lastGood;

  const options = () => {
    try {
      const next = resolveOptions(plainConfig(config));
      lastGood = next;
      return next;
    } catch (error) {
      if (lastGood === undefined) throw error;
      ctx.logger?.error?.('llm-codex: 配置无效,保留最后一次有效配置');
      ctx.logger?.error?.(error);
      return lastGood;
    }
  };

  // 先求值一次:配置非法时在装载期立刻失败(loud fail)
  options();
```

</details>

**依据 2 · 源码核查**：[lib/index.js:128-148](https://github.com/yequ172672/dsh-codex-subscription/blob/606d758ac01abc096d91155b57b6dd9361d9a3f0/lib/index.js#L128-L148)

注册绑定。

<details>
<summary>查看原文（21行）</summary>

```text
  const credentials = new CodexCredentials(() => ({
    ...options(),
    fetch: (url, init) => getTransport().then((transport) => transport.fetch(url, init)),
  }));
  const adapter = new CodexAdapter({ options, credentials, transport: getTransport });

  // 0.2.0:设置文档的命名空间就是 loader entry id,表单由 Config 投影而来
  const settingsNs = ctx.fiber?.entry?.options?.id ?? DEFAULT_SETTINGS_NS;

  ctx.llm.registerConfigurableProviders([
    {
      provider: PROVIDER,
      displayName: 'Codex (ChatGPT 订阅)',
      settingsNs,
      settingsPath: [],
    },
  ]);

  // 路由集合恒定(单 provider),注册一次即可;volatile 配置由每次请求重新
  // 求值的 options() 吸收,无需在 loader/volatile-update 上重注册。
  ctx.llm.registerAdapter([PROVIDER], adapter);
```

</details>

**依据 3 · 源码核查**：[lib/adapter.js:213-225](https://github.com/yequ172672/dsh-codex-subscription/blob/606d758ac01abc096d91155b57b6dd9361d9a3f0/lib/adapter.js#L213-L225)

模式之间存在参数差别。

<details>
<summary>查看原文（13行）</summary>

```text
      // 订阅模式一律剥离,改用后端默认;官方 API key 模式不受影响。
      if (creds.mode === 'chatgpt') {
        delete body.max_output_tokens;
        delete body.temperature;
        delete body.stop;
      }
      const payload = JSON.stringify(body);
      const headers = {
        authorization: `Bearer ${creds.mode === 'apikey' ? creds.apiKey : creds.accessToken}`,
        'content-type': 'application/json',
        accept: 'text/event-stream',
        ...attributionHeaders(),
      };
```

</details>

**依据 4 · 源码核查**：[lib/adapter.js:268-286](https://github.com/yequ172672/dsh-codex-subscription/blob/606d758ac01abc096d91155b57b6dd9361d9a3f0/lib/adapter.js#L268-L286)

失败分类、一次重试与事件流翻译。

<details>
<summary>查看原文（19行）</summary>

```text
        const delay = providerRetryAfterMs(response.headers.get('retry-after'));
        const id = requestId(response.headers);

        if (response.status === 401 && creds.mode === 'chatgpt' && !retried) {
          retried = true;
          await this.credentials.refresh(); // current() 复用内存刷新结果并重新检查换号/登出
          continue;
        }

        throw new LlmError(message, httpErrorCode(response.status, providerError), {
          status: response.status,
          ...(delay === undefined ? {} : { providerRetryAfterMs: delay }),
          ...(id === undefined ? {} : { requestId: id }),
        });
      }

      if (!response.body) throw new LlmError('Codex API 返回了空响应体', 'EMPTY_RESPONSE');
      yield* translate(parseSse(response.body, onComment));
      return;
```

</details>

#### 缺口

- 未复现完整宿主请求、工具和产品访问范围
  **影响**：不能证明日常账户在当前环境可用
  **进一步探讨**：先使用模拟适配器对照普通请求和工具回合。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 共享本地登录状态会带来什么复核和恢复负担？

**研究主题**：工程质量与复用、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

组件配置默认写回。凭据对象按当前配置读文件，在需要刷新时合并同一进程的并发，并检查刷新期间路径和身份文件是否发生变化。请求未认证且符合条件时最多重试一次；写回失败本轮可能仍使用内存结果，随后重启状态不保证持久。同一用户多进程使用时不要由本进程内的去重推导全局协调；本轮不读取或接触真实账号。管理员须独立核实使用条款、授权和出站代理，系统凭据模式是否兼容要用实际平台辨认。对没有独立授权的环境，保留服务商允许的原生入口。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:38-49](https://github.com/yequ172672/dsh-codex-subscription/blob/606d758ac01abc096d91155b57b6dd9361d9a3f0/lib/index.js#L38-L49)

可变配置包含默认写回与代理。

<details>
<summary>查看原文（12行）</summary>

```text
export const Config = z.object({
  clientVersion: z.string().default(DEFAULT_CODEX_CLIENT_VERSION).volatile(),
  writeBack: z.boolean().default(true).volatile(),
  streamIdleTimeoutMs: z
    .number()
    .min(Number.MIN_VALUE)
    .max(MAX_TIMER_DELAY_MS)
    .default(DEFAULT_STREAM_IDLE_TIMEOUT_MS)
    .volatile(),
  proxy: z.string().volatile(),
  authFile: z.string().volatile(),
  modelsCacheFile: z.string().volatile(),
```

</details>

**依据 2 · 源码核查**：[lib/auth.js:223-236](https://github.com/yequ172672/dsh-codex-subscription/blob/606d758ac01abc096d91155b57b6dd9361d9a3f0/lib/auth.js#L223-L236)

重新读取和进程内刷新合并。

<details>
<summary>查看原文（14行）</summary>

```text
  /** 解析当前凭证;文件不变时复用 writeBack:false 的内存刷新结果。 */
  async current() {
    const authFile = defaultAuthFile(this.#options().authFile);
    const auth = await readAuthFile(authFile);
    return this.#resolveCurrent(authFile, auth);
  }

  /** 刷新 ChatGPT 订阅令牌;失败抛 AUTH。并发调用共享同一次刷新。 */
  refresh() {
    if (this._refreshing !== undefined) return this._refreshing;
    this._refreshing = this.#doRefresh().finally(() => {
      this._refreshing = undefined;
    });
    return this._refreshing;
```

</details>

**依据 3 · 源码核查**：[lib/auth.js:247-266](https://github.com/yequ172672/dsh-codex-subscription/blob/606d758ac01abc096d91155b57b6dd9361d9a3f0/lib/auth.js#L247-L266)

状态漂移判定、原文件更新与降级。

<details>
<summary>查看原文（20行）</summary>

```text
    const refreshed = await refreshChatgptTokens(creds.refreshToken, this.fetchImpl);
    // 网络刷新期间用户可能换号、换路径或登出;不能覆盖或继续使用旧账号。
    if (defaultAuthFile(this.#options().authFile) !== authFile) {
      throw new LlmError('Codex 凭证路径在刷新期间发生变化,请重试。', 'AUTH_CHANGED');
    }
    const latest = await readAuthFile(authFile);
    if (authFingerprint(latest) !== authFingerprint(auth)) {
      throw new LlmError('Codex 凭证在刷新期间发生变化,请重试。', 'AUTH_CHANGED');
    }
    if (config.writeBack !== false) {
      try {
        await writeBackTokens(authFile, auth, refreshed);
      } catch (error) {
        // 写回失败不致命:本次请求继续用内存中的新令牌,下次重启会重新刷新
        console.error(`[dsh-llm-codex] 写回 ${authFile} 失败:`, error?.message ?? error);
      }
    }
    const next = { ...creds, accessToken: refreshed.accessToken, refreshToken: refreshed.refreshToken };
    this._refreshed = { authFile, fingerprint: authFingerprint(auth), creds: next };
    return next;
```

</details>

**依据 4 · 作者声明**：[docs/verification-0.2.1.md:22-34](https://github.com/yequ172672/dsh-codex-subscription/blob/606d758ac01abc096d91155b57b6dd9361d9a3f0/docs/verification-0.2.1.md#L22-L34)

作者明确真实刷新、完整 UI 和 keyring 证据缺口。

<details>
<summary>查看原文（13行）</summary>

```text
## 安全与测试范围

- 在线验收使用已存在的 Codex 文件登录。只发送固定测试输入，不读取私人会话，不打印 token、账号 ID 或凭据内容。
- 不写入 auth.json，不进行真实令牌刷新，避免轮换用户保存的刷新令牌。真实刷新失败和并发切换行为通过假凭据测试覆盖。
- 全程启用 TLS 校验；通过实际已配置的系统代理连接。未修改永久代理、TLS 或系统设置。
- 测试安装位于独立目录，未改动用户日常 DSH profile 或停止已有服务。

## 未覆盖与已知限制

- 完整桌面 UI、TUI、原生子进程功能未验收；部分 host 依赖安装脚本未运行，不将最小集成测试等同完整桌面安装验收。
- 新宿主可能出现插件旧 Cordis peer 范围警告，实际 Loader 与模型调用测试已通过；未据此宣称所有未来 DSH 版本兼容。
- 图片和系统 keyring / ephemeral 凭据不支持。
- GitHub Actions 已配置 Windows/Linux × Node.js 20/22/24 离线矩阵；每次提交的运行状态以 Actions 页面为准，CI 不使用真实账号。
```

</details>

#### 缺口

- 平台、多进程刷新和实际账户约束未验证
  **影响**：不应将另一工具的登录可用性转写为该插件支持
  **进一步探讨**：使用假凭据和模拟服务做并发与换号隔离，再单独由使用者核查明确许可。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 作者报告能支持哪种采用判断，怎样比较校对和退出成本？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

作者记录区分真实宿主消费模拟 SSE 与已安装 adapter 调远端测试。它给出了小工具回合样例，但也是作者提交的说明；未验证完整桌面、真实轮换和其他账号，不能把这份记录作为独立实测。试用价值需要覆盖启动、流中断后的结果可见性与正常退出。相对仍用原客户端，插件共享登录会新增审计和维护责任。一个尚未验证的设计是启动时仅展示配置所有权、凭据来源类别、适配范围与预计写入策略，不呈现凭据，比较能否减少误用账户和错误期望；若净收益不明确，保留原生入口。

#### 证据与依据

**依据 1 · 作者声明**：[docs/verification-0.2.1.md:11-25](https://github.com/yequ172672/dsh-codex-subscription/blob/606d758ac01abc096d91155b57b6dd9361d9a3f0/docs/verification-0.2.1.md#L11-L25)

作者说明的实际宿主、模拟和远端覆盖。

<details>
<summary>查看原文（15行）</summary>

```text
## 已通过

1. `npm test`：60 项离线测试及旧宿主装载契约全部通过。
2. 对 lib/*.js、test/*.mjs 运行 `node --check`；`git diff --check` 无错误。
3. 发行 tgz 安装到独立 DSH_HOME / codex-test profile。官方 `dsh plugin add` 成功，bundle 自动加入 profile；`--dump-config` 包含 llm-codex。
4. 真实 Cordis Loader 按安装后的 profile 解析插件，LlmRuntime 注册 provider / 设置目录成功；prepareCall 正确解析模型上下文和默认参数。
5. prepared.stream 经真实宿主和已安装 adapter 消费模拟 SSE，正文、usage 和 stop 状态正确。
6. 真实 ChatGPT 后端模型目录返回 8 个可见模型，包括 GPT-6.1 Terra；GPT-6.1 Sol / Terra 当前目录上下文为 500,000。静态兜底使用该样本，不代表所有账号权益。
7. GPT-6.1 Sol 最小流式文本测试：返回“你好”，finish 为 stop，usage 正常。
8. 完整工具回合：模型请求 add_numbers(2, 3)，本地返回 5，回放工具结果后模型回答 5。

## 安全与测试范围

- 在线验收使用已存在的 Codex 文件登录。只发送固定测试输入，不读取私人会话，不打印 token、账号 ID 或凭据内容。
- 不写入 auth.json，不进行真实令牌刷新，避免轮换用户保存的刷新令牌。真实刷新失败和并发切换行为通过假凭据测试覆盖。
```

</details>

**依据 2 · 作者声明**：[docs/verification-0.2.1.md:29-35](https://github.com/yequ172672/dsh-codex-subscription/blob/606d758ac01abc096d91155b57b6dd9361d9a3f0/docs/verification-0.2.1.md#L29-L35)

明确当前未覆盖的功能和渠道。

```text
## 未覆盖与已知限制

- 完整桌面 UI、TUI、原生子进程功能未验收；部分 host 依赖安装脚本未运行，不将最小集成测试等同完整桌面安装验收。
- 新宿主可能出现插件旧 Cordis peer 范围警告，实际 Loader 与模型调用测试已通过；未据此宣称所有未来 DSH 版本兼容。
- 图片和系统 keyring / ephemeral 凭据不支持。
- GitHub Actions 已配置 Windows/Linux × Node.js 20/22/24 离线矩阵；每次提交的运行状态以 Actions 页面为准，CI 不使用真实账号。
- 本次发行只发布 GitHub Release，不发布 npm。
```

**依据 3 · 源码核查**：[lib/auth.js:249-265](https://github.com/yequ172672/dsh-codex-subscription/blob/606d758ac01abc096d91155b57b6dd9361d9a3f0/lib/auth.js#L249-L265)

退出和刷新相互影响的源码依据。

<details>
<summary>查看原文（17行）</summary>

```text
    if (defaultAuthFile(this.#options().authFile) !== authFile) {
      throw new LlmError('Codex 凭证路径在刷新期间发生变化,请重试。', 'AUTH_CHANGED');
    }
    const latest = await readAuthFile(authFile);
    if (authFingerprint(latest) !== authFingerprint(auth)) {
      throw new LlmError('Codex 凭证在刷新期间发生变化,请重试。', 'AUTH_CHANGED');
    }
    if (config.writeBack !== false) {
      try {
        await writeBackTokens(authFile, auth, refreshed);
      } catch (error) {
        // 写回失败不致命:本次请求继续用内存中的新令牌,下次重启会重新刷新
        console.error(`[dsh-llm-codex] 写回 ${authFile} 失败:`, error?.message ?? error);
      }
    }
    const next = { ...creds, accessToken: refreshed.accessToken, refreshToken: refreshed.refreshToken };
    this._refreshed = { authFile, fingerprint: authFingerprint(auth), creds: next };
```

</details>

#### 缺口

- 无独立复现、账号使用成本及真实故障恢复耗时
  **影响**：采用结论宜保持观察
  **进一步探讨**：比较 mock 配置错误和换号后的用户诊断时间。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
