# DSH Whale Balance

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[f903fb8](https://github.com/enchangcui340-cloud/dsh-whale-balance/tree/f903fb849e2bc2b8ca32578d93798f1b5daaa5b1)

<!-- BEGIN META -->
[![GitHub ★ 23](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=23&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/enchangcui340-cloud/dsh-whale-balance) [![npm 30d 1,304](https://img.shields.io/static/v1?label=npm+30d&message=1%2C304&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-whale-balance) [![最新发布 2026-10-30](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-30&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-whale-balance)
<!-- END META -->

> **功能**：在 DSH 界面查询 Whale 渠道余额及错误状态。

> **亮点**：将一个渠道余额带进工作界面，省掉切换页面，见 [Q01](#research-q01)。

> **主要限制**：只展示第一条余额，负载与鉴权继承现场宿主，见 [Q02](#research-q02)、[Q03](#research-q03)。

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
  - [Q01 · 什么任务走真实界面路径？](#detail-section-11)
  - [Q02 · 显示值覆盖哪些账户余额？](#detail-section-12)
  - [Q03 · 宿主授权和可见范围哪里确定？](#detail-section-13)
  - [Q04 · 怎样判断比人工查看多做了有效工作？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：使用 Whale 模型的操作者反复检查是否仍有额度。

手工打开授权平台控制台核对。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | 查询 | 向 CLI 取余额 | 只显示首条 | 
 | 角标 | 定期显示状态 | 独立管理账号授权 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | 兼容 DSH profile | 必需 | 渲染并调用宿主 | 回控制台 | 
 | Whale CLI 与账户 | 必需 | 请求余额 | 缺失时呈现错误 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 准备 | 核对包、兼容性及账户归属 | 限定个人配置 | 
 | 对照 | 核对同币种首条余额 | 可解释差异 | 
 | 退出 | 移除挂载后核对角标 | 保留控制台路径 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | 需 CLI、宿主和授权账户 | 现场配置 | 时间未知 | 
 | 持续 | 周期查询 | 检查网络与数据暴露 | 调用成本未知 | 
 | 退出 | 停用挂载 | 确认界面消失并检查在途 | 回控制台 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 角标 | 余额随界面可见 | 结果新鲜度和准确率未知 |

> **思考**：只展示第一条余额，负载与鉴权继承现场宿主，见 [Q02](#research-q02)、[Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：将一个渠道余额带进工作界面，省掉切换页面，见 [Q01](#research-q01)。

确认专用账号、宿主访问控制与界面可见范围。

<a id="detail-section-5"></a>

### 1.4 主要限制

只展示第一条余额，负载与鉴权继承现场宿主，见 [Q02](#research-q02)、[Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

先观察，控制台为独立对照，见 [Q04](#research-q04)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核对固定根包、路由、轮询和首条投影。

- 已检查：作者 README、包清单、源码路径 README.md、lib/client.js、lib/index.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包，限个人余额显示。
- 下一步：用获准测试账户对照控制台余额、币种、错误、刷新间隔和退出行为。

**分析版本**

- **仓库**：[enchangcui340-cloud/dsh-whale-balance](https://github.com/enchangcui340-cloud/dsh-whale-balance)
- **版本号**：1.0.0（[固定提交 f903fb8](https://github.com/enchangcui340-cloud/dsh-whale-balance/tree/f903fb849e2bc2b8ca32578d93798f1b5daaa5b1)）
- **版本日期**：2026-08-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

观察与控制台读数的一致性及过期提示，见 [Q04](#research-q04)。

用获准测试账户对照控制台余额、币种、错误、刷新间隔和退出行为。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 2 | 406 | 362 | 26 | — |
| .md | source | 1 | 61 | — | — | 396 |
| .mjs | source | 1 | 47 | 36 | 7 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/enchangcui340-cloud/dsh-whale-balance/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/enchangcui340-cloud/dsh-whale-balance/issues?q=is%3Aissue+created%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/enchangcui340-cloud/dsh-whale-balance/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：单用户能否在工作中看到可核对的 Whale 余额？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 什么任务走真实界面路径？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

固定客户端在加载时发起一次请求，并每 60 秒再请求；组件销毁清理定时器。角标显示在 shell.overlay，重复查询节省切页。清理定时器并不证明已发出的请求已终止。

#### 证据与依据

**依据 1 · 源码核查**：[lib/client.js:106-128](https://github.com/enchangcui340-cloud/dsh-whale-balance/blob/f903fb849e2bc2b8ca32578d93798f1b5daaa5b1/lib/client.js#L106-L128)

定时、状态及清理。

<details>
<summary>查看原文（23行）</summary>

```text
    function WhaleWidget() {
      const [state, setState] = React.useState({ loading: true, balance: null, currency: "CNY", failed: false, imgError: false });
      const [pos, setPos] = React.useState(null);
      const [drag, setDrag] = React.useState(null);

      const load = () => {
        setState((prev) => ({ ...prev, loading: true }));
        fetch("/dsh-whale/balance")
          .then((r) => r.json())
          .then((res) => {
            if (res !== null && typeof res === "object" && res.ok === true) {
              setState((prev) => ({ loading: false, balance: String(res.balance), currency: res.currency || "CNY", failed: false, imgError: prev.imgError }));
            } else {
              setState((prev) => ({ ...prev, loading: false, failed: true }));
            }
          })
          .catch(() => setState((prev) => ({ ...prev, loading: false, failed: true })));
      };

      React.useEffect(() => {
        load();
        const id = setInterval(load, 60000);
        return () => clearInterval(id);
```

</details>

**依据 2 · 源码核查**：[lib/client.js:215-223](https://github.com/enchangcui340-cloud/dsh-whale-balance/blob/f903fb849e2bc2b8ca32578d93798f1b5daaa5b1/lib/client.js#L215-L223)

界面投影。

```text
    const inject = ["slots"];
    function apply(ctx) {
      ctx.slots.inject("shell.overlay", () => ctx.slots.register(
        { name: "shell.overlay", id: "whale-balance", order: 100 },
        () => React.createElement(WhaleWidget),
      ));
    }
    exports.inject = inject;
    exports.apply = apply;
```

#### 缺口

- 刷新负载未测
  **影响**：控制台仍可用
  **进一步探讨**：核对挂载和退出

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 显示值覆盖哪些账户余额？

**研究主题**：功能与机制、缺陷与关键质疑

#### 完整回答

宿主查询由已有 CLI 完成，代码解析结果只选择第一行余额作为显示值；不存在币种汇总的证据。CLI 找不到或结果异常时进入有区别的错误返回。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:42-61](https://github.com/enchangcui340-cloud/dsh-whale-balance/blob/f903fb849e2bc2b8ca32578d93798f1b5daaa5b1/lib/index.js#L42-L61)

本地程序和条件检查。

<details>
<summary>查看原文（20行）</summary>

```text
async function fetchBalance(ctx) {
  const credentials = ctx.get("credentials");
  if (credentials === undefined) {
    return { ok: false, error: "credentials service unavailable" };
  }
  const resolved = await credentials.resolve("DEEPSEEK_API_KEY");
  if (resolved === undefined || !resolved.value) {
    return { ok: false, error: "DEEPSEEK_API_KEY not configured" };
  }

  const subprocess = ctx.get("subprocess");
  if (subprocess === undefined) {
    return { ok: false, error: "subprocess service unavailable" };
  }

  let curl = "curl";
  try {
    const found = await subprocess.resolveExecutable("curl");
    if (typeof found === "string" && found.length > 0) curl = found;
  } catch (e) {
```

</details>

**依据 2 · 源码核查**：[lib/index.js:94-116](https://github.com/enchangcui340-cloud/dsh-whale-balance/blob/f903fb849e2bc2b8ca32578d93798f1b5daaa5b1/lib/index.js#L94-L116)

首条取值和错误。

<details>
<summary>查看原文（23行）</summary>

```text
  const out = handle.collected && handle.collected.stdout ? handle.collected.stdout.readFrom(0).text : "";
  if (outcome.exitCode !== 0) {
    return { ok: false, error: "curl exited " + String(outcome.exitCode), detail: out.slice(0, 300) };
  }
  let parsed;
  try {
    parsed = JSON.parse(out);
  } catch (e) {
    return { ok: false, error: "unexpected response", detail: out.slice(0, 300) };
  }
  const infos = Array.isArray(parsed.balance_infos) ? parsed.balance_infos : [];
  const first = infos[0];
  if (first === undefined || typeof first.total_balance !== "string") {
    const apiError = parsed && parsed.error;
    const msg = apiError && (apiError.message || apiError.msg);
    return { ok: false, error: msg ? String(msg) : "no balance info" };
  }
  return {
    ok: true,
    balance: first.total_balance,
    currency: typeof first.currency === "string" && first.currency.length > 0 ? first.currency : "CNY",
    isAvailable: parsed.is_available !== false,
  };
```

</details>

#### 缺口

- 真实 CLI 结果未知
  **影响**：必须核对账户币种
  **进一步探讨**：对照授权控制台

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 宿主授权和可见范围哪里确定？

**研究主题**：依赖、兼容与流程、工程质量与复用

#### 完整回答

宿主注册余额读路由并向客户端返回结果。此处未证实独立身份校验，DSH 诊断记录及本机访问控制仍需核对。服务需要本机 CLI 以及获得授权的账户配置；报告仅保留机制。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:42-61](https://github.com/enchangcui340-cloud/dsh-whale-balance/blob/f903fb849e2bc2b8ca32578d93798f1b5daaa5b1/lib/index.js#L42-L61)

程序存在性及配置分支。

<details>
<summary>查看原文（20行）</summary>

```text
async function fetchBalance(ctx) {
  const credentials = ctx.get("credentials");
  if (credentials === undefined) {
    return { ok: false, error: "credentials service unavailable" };
  }
  const resolved = await credentials.resolve("DEEPSEEK_API_KEY");
  if (resolved === undefined || !resolved.value) {
    return { ok: false, error: "DEEPSEEK_API_KEY not configured" };
  }

  const subprocess = ctx.get("subprocess");
  if (subprocess === undefined) {
    return { ok: false, error: "subprocess service unavailable" };
  }

  let curl = "curl";
  try {
    const found = await subprocess.resolveExecutable("curl");
    if (typeof found === "string" && found.length > 0) curl = found;
  } catch (e) {
```

</details>

**依据 2 · 源码核查**：[lib/index.js:164-177](https://github.com/enchangcui340-cloud/dsh-whale-balance/blob/f903fb849e2bc2b8ca32578d93798f1b5daaa5b1/lib/index.js#L164-L177)

路由注册及挂载生命周期。

<details>
<summary>查看原文（14行）</summary>

```text
  ctx.effect(() => ctx.webServer.register({
    kind: "exact",
    path: "/dsh-whale/balance",
    handler: async (req, res) => {
      let result;
      try {
        result = await fetchBalance(ctx);
      } catch (e) {
        result = { ok: false, error: String(e && e.message ? e.message : e) };
      }
      res.writeHead(200, { "Content-Type": "application/json; charset=utf-8", "Cache-Control": "no-store" });
      res.end(JSON.stringify(result));
    },
  }), "whale-balance: balance route");
```

</details>

#### 缺口

- 不明宿主策略与记录
  **影响**：限有权限的个人配置
  **进一步探讨**：人工比较账户和界面可见范围

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样判断比人工查看多做了有效工作？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

授权账户用角标和控制台同时核对首条余额及同币种，记录错误后是否可人工回退、定时停止后是否残留活动。依赖及重复请求成本未知，观察后再采用。

#### 证据与依据

**依据 1 · 源码核查**：[README.md:11-32](https://github.com/enchangcui340-cloud/dsh-whale-balance/blob/f903fb849e2bc2b8ca32578d93798f1b5daaa5b1/README.md#L11-L32)

手动挂载依赖。

<details>
<summary>查看原文（22行）</summary>

````text
想换成自己的图片？在 profile 的 `cordis.patch.yml` 里加 `imagePath` 配置：

```yaml
- insert:
    - id: whale-balance
      name: 'dsh-whale-balance'
      config:
        imagePath: 'C:\你的图片.png'   # 图片的绝对路径；不填/填错都自动用内置鲸鱼图
```

## 安装（三步）

1. 把 `dsh-whale-balance` 文件夹放进 `~/.dsh/profiles/web/node_modules/`；
2. 在 `~/.dsh/profiles/web/package.json` 的 `dependencies` 里加：

   ```json
   "dsh-whale-balance": "file:./node_modules/dsh-whale-balance"
   ```

3. 在 `~/.dsh/profiles/web/cordis.patch.yml` 里加上面的 insert 段——**这步是加载插件，必做**；只有里面的 `imagePath` 一行可选（不填就用内置鲸鱼图）。

重启 `dsh web`，完成。
````

</details>

**依据 2 · 源码核查**：[lib/client.js:106-128](https://github.com/enchangcui340-cloud/dsh-whale-balance/blob/f903fb849e2bc2b8ca32578d93798f1b5daaa5b1/lib/client.js#L106-L128)

既有周期及清理。

<details>
<summary>查看原文（23行）</summary>

```text
    function WhaleWidget() {
      const [state, setState] = React.useState({ loading: true, balance: null, currency: "CNY", failed: false, imgError: false });
      const [pos, setPos] = React.useState(null);
      const [drag, setDrag] = React.useState(null);

      const load = () => {
        setState((prev) => ({ ...prev, loading: true }));
        fetch("/dsh-whale/balance")
          .then((r) => r.json())
          .then((res) => {
            if (res !== null && typeof res === "object" && res.ok === true) {
              setState((prev) => ({ loading: false, balance: String(res.balance), currency: res.currency || "CNY", failed: false, imgError: prev.imgError }));
            } else {
              setState((prev) => ({ ...prev, loading: false, failed: true }));
            }
          })
          .catch(() => setState((prev) => ({ ...prev, loading: false, failed: true })));
      };

      React.useEffect(() => {
        load();
        const id = setInterval(load, 60000);
        return () => clearInterval(id);
```

</details>

**依据 3 · 源码核查**：[lib/index.js:94-116](https://github.com/enchangcui340-cloud/dsh-whale-balance/blob/f903fb849e2bc2b8ca32578d93798f1b5daaa5b1/lib/index.js#L94-L116)

读数语义。

<details>
<summary>查看原文（23行）</summary>

```text
  const out = handle.collected && handle.collected.stdout ? handle.collected.stdout.readFrom(0).text : "";
  if (outcome.exitCode !== 0) {
    return { ok: false, error: "curl exited " + String(outcome.exitCode), detail: out.slice(0, 300) };
  }
  let parsed;
  try {
    parsed = JSON.parse(out);
  } catch (e) {
    return { ok: false, error: "unexpected response", detail: out.slice(0, 300) };
  }
  const infos = Array.isArray(parsed.balance_infos) ? parsed.balance_infos : [];
  const first = infos[0];
  if (first === undefined || typeof first.total_balance !== "string") {
    const apiError = parsed && parsed.error;
    const msg = apiError && (apiError.message || apiError.msg);
    return { ok: false, error: msg ? String(msg) : "no balance info" };
  }
  return {
    ok: true,
    balance: first.total_balance,
    currency: typeof first.currency === "string" && first.currency.length > 0 ? first.currency : "CNY",
    isAvailable: parsed.is_available !== false,
  };
```

</details>

#### 缺口

- 无真实运行证据
  **影响**：观察
  **进一步探讨**：同时核对余额和退出

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
