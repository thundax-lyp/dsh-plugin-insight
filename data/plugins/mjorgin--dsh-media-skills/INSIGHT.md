# DSH Media Skills

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[5129bb4](https://github.com/MJorgin/dsh-media-skills/tree/5129bb463932c04da6e11b67d8858a63e4308305)

<!-- BEGIN META -->
[![GitHub ★ 29](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=29&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/MJorgin/dsh-media-skills) [![npm 30d 6,305](https://img.shields.io/static/v1?label=npm+30d&message=6%2C305&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-media-skills) [![最新发布 2026-11-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-media-skills)
<!-- END META -->

> **功能**：给 DeepSeek Harness 增加图像问答和生图技能，并提供可选择供应方的图像面板。

> **亮点**：把读图技能、共享生图实现和工作区产物纳入宿主，支持对提供方选择及结果的回查，见 [Q01](#research-q01)、[Q02](#research-q02)。

> **主要限制**：读图会随配置向外部供应方发送材料，凭据会落在两种本地配置文件，见 [Q02](#research-q02)、[Q03](#research-q03)。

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
  - [Q01 · 图像问答和生图从同一宿主如何接入？](#detail-section-11)
  - [Q02 · 图像与文本发送给哪个供应方，失败时会不会换？](#detail-section-12)
  - [Q03 · 凭据和文件状态分别由谁保存和清理？](#detail-section-13)
  - [Q04 · 怎样选一张无敏感素材判断是否值得使用？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：文档或内容制作时，用户希望在 DSH 会话内核对图像并生成可复查草图。

可直接访问模型服务或手工写一个脚本，能明确控制上传和密钥位置，但另外切换并整理输出。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | 图像问答 | 向指定模型理解素材 | 发送图片前核对提供方 | 
 | 草图生成 | 从面板或技能得到工作区图片 | 需要 Python 和可用厂商 | 
 | 结果管理 | 本地预览及删除 | 请求与本地文件分别处理，实际文件系统范围需核验 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | DSH skills 服务 | 是 | 读取插件技能 | 能力无法挂载 | 
 | Python、Pillow 与外部供应方 | 具体任务需要 | 处理并发送图像 | 无法读图或生成 | 
 | Web server 与客户端槽位 | 面板需要 | 图像 UI 和结果 | 无面板，仍可用技能 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 选定提供方 | 用户核对目的地 | 可用且条款适合 | 
 | 执行 | 用非敏感素材试做 | 确认实际结果及目标文件 | 
 | 退出 | 查看凭据、文件和供应方状态 | 发现异常时停止 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | 宿主与 Python 环境 | 配置供应方 | 时长和现金额未知 | 
 | 持续 | 模型调用、图片下载和存储 | 审核质量与目的地 | 用量和配额未知 | 
 | 失败 | 可能留下文件和请求 | 检查状态与清理 | 平台撤销未确认 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 宿主内读图和出图 | 有实际接入及调用链 | 质量、币种和成本 | 
 | 可切换供应方 | 读图与生图有明确分支 | 同任务成功率 |

> **思考**：读图会随配置向外部供应方发送材料，凭据会落在两种本地配置文件，见 [Q02](#research-q02)、[Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把读图技能、共享生图实现和工作区产物纳入宿主，支持对提供方选择及结果的回查，见 [Q01](#research-q01)、[Q02](#research-q02)。

共享 Python 生图实现减少面板与技能的分叉。输出、配置和秘密文件的生命周期需要单独核查。

<a id="detail-section-5"></a>

### 1.4 主要限制

读图会随配置向外部供应方发送材料，凭据会落在两种本地配置文件，见 [Q02](#research-q02)、[Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

用非敏感素材分别核对读图和生图，记录供应方与产物。若服务地址、账号或本地清理行为不符，停止并改用直接访问，见 [Q04](#research-q04)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持技能注册、面板、图像请求和本地持久化。供应方可用性及画质未验证。

- 已检查：作者 README、包清单、源码路径 client.js、cordis.patch.yml、index.js、package.json、skills/media-tools/scripts/generate.py、skills/vision-review/scripts/vision.py 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核查技能注册、Web 桥、供应地方向、凭据与文件管理，未发起供应商请求。
- 下一步：用一份非敏感材料在隔离工作区对照读图和生图，记录模型、位置及删除。

**分析版本**

- **仓库**：[MJorgin/dsh-media-skills](https://github.com/MJorgin/dsh-media-skills)
- **版本号**：0.7.1（[固定提交 5129bb4](https://github.com/MJorgin/dsh-media-skills/tree/5129bb463932c04da6e11b67d8858a63e4308305)）
- **版本日期**：2026-11-06（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

执行前展示供应方和发送范围，核对是否减少误配置及未预期的图片外发，见 [Q04](#research-q04)。

用一份非敏感材料在隔离工作区对照读图和生图，记录模型、位置及删除。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 2 | 1467 | 1278 | 117 | — |
| .md | source | 19 | 2205 | — | — | 23159 |
| .md | example | 1 | 35 | — | — | 600 |
| .mjs | source | 6 | 546 | 433 | 56 | — |

</details>

**活跃度**

[![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/MJorgin/dsh-media-skills/issues?q=is%3Aissue+created%3A2026-11-02T02%3A09%3A25.610Z..2026-12-02T02%3A09%3A25.610Z) [![近30天关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/MJorgin/dsh-media-skills/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T02%3A09%3A25.610Z..2026-12-02T02%3A09%3A25.610Z)

暂未获取：Issue 未关闭。

统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：怎样从宿主完成一次图像理解和生成，哪些材料会交给外部供应方？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 图像问答和生图从同一宿主如何接入？

**研究主题**：场景与需求、贡献与相对优势、功能与机制、依赖、兼容与流程

#### 完整回答

经常在 DSH 对素材做问答或为文档生成样图的人，可在会话用注册的 Skill，或在有 Web server 的组合使用侧栏画图面板。根模块将候选列表和读取正文方法交给宿主 Skills 服务；Web 组合再注册路由，headless 仍可加载技能。生图面板通过后台运行同一套 Python 生成脚本并输出到选定工作区的媒体目录。相较手工去各模型网站，可少搬运提示及产物；部署目标仍必须有 Python、可用的提供方及真实宿主接线。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:70-81](https://github.com/MJorgin/dsh-media-skills/blob/5129bb463932c04da6e11b67d8858a63e4308305/index.js#L70-L81)

已注册 Skill 候选和正文读取。

<details>
<summary>查看原文（12行）</summary>

```text
  return {
    name: PROVIDER_NAME,
    list: (_options) => Promise.resolve(candidates),
    async get(candidate, options = {}) {
      const selected = candidates.find((item) => (
        item.name === candidate?.name && item.provider === candidate?.provider
      ))
      if (!selected) return undefined
      const { rank: _rank, locator, ...summary } = selected
      const raw = await readFile(locator.body, { encoding: 'utf8', signal: options.signal })
      return { ...summary, content: raw.slice(locator.bodyStart).trim() }
    },
```

</details>

**依据 2 · 源码核查**：[index.js:86-113](https://github.com/MJorgin/dsh-media-skills/blob/5129bb463932c04da6e11b67d8858a63e4308305/index.js#L86-L113)

宿主挂载和可选 Web API。

<details>
<summary>查看原文（28行）</summary>

```text
export const name = PROVIDER_NAME
/** Service required by the bundled provider. */
export const inject = ['skills']

/**
 * Register bundled skills.
 *
 * The registration is tied to this plugin's fiber by DSH; toggling or
 * uninstalling the bundle removes the provider without extra global state.
 */
export function apply(ctx) {
  ctx.skills.registerProvider(createProvider)
  // Optional: only compositions with a web server get the media routes, so the
  // headless CLI keeps loading this bundle with skills alone. `inject` is
  // absent on the bare harness the package's own checks use.
  if (typeof ctx.inject !== 'function') return
  ctx.inject(['webServer'], (webCtx) => {
    webCtx.effect(() => {
      const handler = createMediaHandler({
        workspaceRoot: () => webCtx.get('workspace')?.root ?? process.cwd(),
      })
      const unregister = webCtx.webServer.register({
        kind: 'prefix',
        path: MEDIA_PREFIX,
        handler,
      })
      return () => unregister()
    }, 'dsh-media-skills: /media routes')
```

</details>

**依据 3 · 源码核查**：[index.js:397-410](https://github.com/MJorgin/dsh-media-skills/blob/5129bb463932c04da6e11b67d8858a63e4308305/index.js#L397-L410)

面板与 Skill 共用脚本。

<details>
<summary>查看原文（14行）</summary>

```text
export function runGenerate({ prompt, size, out, env = {}, timeoutMs = 180_000 }) {
  const script = fileURLToPath(new URL('./skills/media-tools/scripts/generate.py', import.meta.url))
  return new Promise((resolve) => {
    let stderr = ''
    const child = spawn('python3', [script, prompt, out, size], { cwd: dirname(script), env: { ...process.env, ...env } })
    const timer = setTimeout(() => child.kill('SIGTERM'), timeoutMs)
    child.stderr.on('data', (chunk) => { stderr += String(chunk) })
    child.on('error', (error) => { clearTimeout(timer); resolve({ ok: false, message: error.message }) })
    child.on('close', (code) => {
      clearTimeout(timer)
      if (code === 0) { resolve({ ok: true, file: out }); return }
      resolve({ ok: false, message: explainFailure(stderr, code) })
    })
  })
```

</details>

**依据 4 · 源码核查**：[index.js:469-495](https://github.com/MJorgin/dsh-media-skills/blob/5129bb463932c04da6e11b67d8858a63e4308305/index.js#L469-L495)

解析提示与模型并生成工作区文件。

<details>
<summary>查看原文（27行）</summary>

```text
    if (route === '/generate' && req.method === 'POST') {
      let body = ''
      for await (const chunk of req) body += String(chunk)
      let parsed = {}
      try { parsed = JSON.parse(body || '{}') } catch { parsed = {} }
      const prompt = String(parsed.prompt ?? '').trim()
      if (prompt === '') {
        res.writeHead(400, { 'content-type': 'application/json; charset=utf-8' })
        res.end(JSON.stringify({ ok: false, message: '提示词不能为空。' }))
        return
      }
      const size = String(parsed.size ?? '1024x1024')
      let provider
      try {
        provider = resolveProvider(String(parsed.provider ?? ''), String(parsed.model ?? ''))
      } catch (error) {
        res.writeHead(400, { 'content-type': 'application/json; charset=utf-8' })
        res.end(JSON.stringify({ ok: false, message: error.message }))
        return
      }
      const dir = join(root(), 'uploads', 'media')
      mkdirSync(dir, { recursive: true })
      const out = join(dir, `${Date.now()}.png`)
      const result = await runGenerate({ prompt, size, out, env: provider.env })
      if (result.ok) result.model = provider.modelLabel ?? provider.label
      res.writeHead(result.ok ? 200 : 502, { 'content-type': 'application/json; charset=utf-8' })
      res.end(JSON.stringify(result))
```

</details>

#### 缺口

- 不同宿主的面板与无界面技能分发未验证
  **影响**：不能声称适配每个桌面和 Web 版本
  **进一步探讨**：固定工作区检查技能列表、面板及生成位置

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 图像与文本发送给哪个供应方，失败时会不会换？

**研究主题**：功能与机制、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

读图脚本用 Pillow 将图片按限制转为 JPEG，把图像数据与提示一起送模型接口。活跃序列从主引擎与已有密钥备选组成，也可显式固定一项。读图链考虑失败回退，不应把本地文件路径理解为本地推理，轮中多个配置有可能接收到相同材料。生图面板先解析所选或默认可用供应方，再启动一次对应实现，后者看环境分派到特定 API，不能从读图能力推断生图在供应端也会同策略自动回退。

#### 证据与依据

**依据 1 · 源码核查**：[skills/vision-review/scripts/vision.py:154-181](https://github.com/MJorgin/dsh-media-skills/blob/5129bb463932c04da6e11b67d8858a63e4308305/skills/vision-review/scripts/vision.py#L154-L181)

配置的候选链和局部压缩处理。

<details>
<summary>查看原文（28行）</summary>

```text
def engines():
    """Active failover chain: only engines with a usable key join."""
    chain = [PRIMARY]
    if load_key("DEEPSEEK_API_KEY"):
        chain.append(deepseek_engine())
    if load_key("SILICONFLOW_API_KEY"):
        chain.append(siliconflow_engine())
    if load_key("SENSENOVA_API_KEY"):
        chain.append(sensenova_engine())
    if load_key("GEMINI_API_KEY"):
        chain.append(gemini_engine())
    chain.extend(load_fallbacks())
    return chain

def available_engines():
    """Every candidate engine, configured or not (for listing, pinning, doctor)."""
    chain = [PRIMARY, deepseek_engine(), siliconflow_engine(), sensenova_engine(), gemini_engine()]
    chain.extend(load_fallbacks())
    return chain

def b64_jpeg(path, max_side=1024, quality=85):
    from PIL import Image
    im = Image.open(path)
    if max(im.size) > max_side:
        im.thumbnail((max_side, max_side))
    buf = io.BytesIO()
    im.convert("RGB").save(buf, "JPEG", quality=quality)
    return base64.b64encode(buf.getvalue()).decode()
```

</details>

**依据 2 · 源码核查**：[skills/vision-review/scripts/vision.py:216-232](https://github.com/MJorgin/dsh-media-skills/blob/5129bb463932c04da6e11b67d8858a63e4308305/skills/vision-review/scripts/vision.py#L216-L232)

实际组装图像和提示并提交。

<details>
<summary>查看原文（17行）</summary>

```text
    key = load_key(eng["apiKeyEnv"])
    if not key:
        raise RuntimeError(f"缺少 {eng['apiKeyEnv']}（环境变量或 ~/.dsh/secrets/media-tools.env）")
    parts = [{"type": "image_url", "image_url": {"url": "data:image/jpeg;base64," + b}} for b in b64_images]
    parts.append({"type": "text", "text": prompt})
    body = {"model": eng["model"], "messages": [{"role": "user", "content": parts}],
            "max_tokens": eng["maxTokens"]}
    if structured and eng.get("jsonObject"):
        body["response_format"] = {"type": "json_object"}
    body.update(eng.get("extraBody", {}))
    opener = _opener(eng)

    def send(payload):
        req = urllib.request.Request(eng["baseUrl"] + "/chat/completions",
            data=json.dumps(payload).encode(),
            headers={"Content-Type": "application/json", "Authorization": "Bearer " + key}, method="POST")
        with _open(opener, req, 300) as r:
```

</details>

**依据 3 · 源码核查**：[skills/vision-review/scripts/vision.py:343-356](https://github.com/MJorgin/dsh-media-skills/blob/5129bb463932c04da6e11b67d8858a63e4308305/skills/vision-review/scripts/vision.py#L343-L356)

允许固定单一供应方。

<details>
<summary>查看原文（14行）</summary>

```text
    chain = engines()
    if pinned:
        candidates = {e["name"]: e for e in available_engines()}
        if pinned not in candidates:
            sys.exit(f"未知引擎 {pinned}；可用：{', '.join(e['name'] for e in available_engines())}")
        chain = [candidates[pinned]]
    attempts = []
    structured_results = []
    total = len(paths)
    last_model = chain[0]["model"]
    for start in range(0, total, MAX_IMAGES_PER_CALL):
        chunk_paths = paths[start:start + MAX_IMAGES_PER_CALL]
        n = len(chunk_paths)
        # 边长随本批张数自适应：GLM-4V-Flash 输入+输出共 16384 token，超过 5 张直接 400。
```

</details>

**依据 4 · 源码核查**：[index.js:349-367](https://github.com/MJorgin/dsh-media-skills/blob/5129bb463932c04da6e11b67d8858a63e4308305/index.js#L349-L367)

生图面板单选供应方。

<details>
<summary>查看原文（19行）</summary>

```text
export function resolveProvider(id, model) {
  const settings = readSettings()
  const status = mediaStatus()
  const candidates = status.providers.filter((provider) => provider.role.startsWith('生图'))
  const wanted = candidates.find((provider) => provider.id === id)
  const target = wanted ?? candidates.find((provider) => provider.configured)
  if (target === undefined) throw new Error('还没有可用的生图 Key，先去「生图 Key」配置一个。')
  if (!target.configured) throw new Error(`${target.label} 还没配置 Key。`)
  const models = Array.isArray(target.models) ? target.models : []
  const picked = models.find((item) => item.id === model) ?? models.find((item) => item.id === target.model) ?? null
  const chosen = picked?.id ?? target.model
  const modelLabel = picked?.label ?? target.label
  if (target.keyless === true && target.custom !== true) {
    // Keyless presets (Pollinations) take their own URL shape and never send a key.
    return {
      label: target.label,
      model: chosen,
      modelLabel,
      env: { MEDIA_API_URL: target.baseUrl, MEDIA_MODEL: chosen },
```

</details>

**依据 5 · 源码核查**：[skills/media-tools/scripts/generate.py:185-204](https://github.com/MJorgin/dsh-media-skills/blob/5129bb463932c04da6e11b67d8858a63e4308305/skills/media-tools/scripts/generate.py#L185-L204)

由环境决定生图脚本路径。

<details>
<summary>查看原文（20行）</summary>

```text
def main():
    if len(sys.argv) < 3:
        sys.exit("用法: generate.py <prompt> <out.png> [size=1024x1024]")
    prompt, out = sys.argv[1], sys.argv[2]
    size = sys.argv[3] if len(sys.argv) > 3 else "1024x1024"
    provider = os.environ.get("MEDIA_PROVIDER", "").strip()
    model = os.environ.get("MEDIA_MODEL", "").strip() or None

    if os.environ.get("MEDIA_API_URL"):
        generate_custom(prompt, out, size)
    elif provider == "siliconflow":
        generate_siliconflow(prompt, out, size, model)
    elif provider == "sensenova":
        generate_sensenova(prompt, out, size, model)
    elif get_key("SENSENOVA_API_KEY"):
        generate_sensenova(prompt, out, size, model)
    elif get_key("SILICONFLOW_API_KEY"):
        generate_siliconflow(prompt, out, size, model)
    else:
        sys.exit("缺少图片生成 Key：请配置 SENSENOVA_API_KEY 或 SILICONFLOW_API_KEY（环境变量或 ~/.dsh/secrets/media-tools.env）")
```

</details>

#### 缺口

- 外部服务地域、策略、配额及故障实测未知
  **影响**：不宜发送敏感图片或假定免费可用
  **进一步探讨**：用无敏感样图对照单供应方和备选配置的实际目的地与回执

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 凭据和文件状态分别由谁保存和清理？

**研究主题**：缺陷与关键质疑、工程质量与复用、效果与总成本

#### 完整回答

预设供应方凭据写入专用 env 文件，自定义项可把凭据保存在用户配置 JSON。两个文件以限制权限的本地明文写入，状态显示用掩码，不应将其视为系统凭据保险或自动撤销。Web 路由有同源判断，仍须依赖宿主连接暴露方式确认谁可调用；生成文件的回读和删除先将路径作词法归一，再检查工作区媒体目录的路径前缀。所引分支未见真实路径及既有产物身份复核，部署的文件系统隔离需独立确认。切换工作区后应分别检查原文件。父进程设定超时并区分子进程成功、出错，供应商后台任务是否停止仍未知。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:180-220](https://github.com/MJorgin/dsh-media-skills/blob/5129bb463932c04da6e11b67d8858a63e4308305/index.js#L180-L220)

配置与预设凭据写本地文件并掩码。

<details>
<summary>查看原文（41行）</summary>

```text
/** Where the panel keeps its own provider overrides (base URL, model, custom rows). */
function settingsPath() {
  const home = process.env.DSH_HOME ?? join(homedir(), '.dsh')
  return join(home, 'media-desk.json')
}

/** Read the panel's overrides; a missing or broken file reads as empty. */
export function readSettings() {
  try {
    const parsed = JSON.parse(readFileSync(settingsPath(), 'utf8'))
    return parsed !== null && typeof parsed === 'object' ? parsed : {}
  } catch {
    return {}
  }
}

/** Merge-persist the panel's overrides. */
function writeSettings(next) {
  const file = settingsPath()
  mkdirSync(dirname(file), { recursive: true })
  writeFileSync(file, `${JSON.stringify(next, null, 2)}\n`, { mode: 0o600 })
  try { chmodSync(file, 0o600) } catch { /* best effort on odd filesystems */ }
}

/** Write one `<ENV>=<value>` line into the media-tools secrets file, keeping the rest. */
function writeSecret(env, value) {
  const home = process.env.DSH_HOME ?? join(homedir(), '.dsh')
  const file = join(home, 'secrets', 'media-tools.env')
  mkdirSync(dirname(file), { recursive: true })
  let lines = []
  try { lines = readFileSync(file, 'utf8').split(/\r?\n/) } catch { lines = [] }
  const kept = lines.filter((line) => line.trim() !== '' && !line.startsWith(`${env}=`))
  if (value !== '') kept.push(`${env}=${value}`)
  writeFileSync(file, `${kept.join('\n')}\n`, { mode: 0o600 })
  try { chmodSync(file, 0o600) } catch { /* best effort */ }
}

/** Mask a key for display: keep the last four characters only. */
function maskKey(key) {
  if (typeof key !== 'string' || key === '') return ''
  return key.length <= 4 ? '••••' : `••••${key.slice(-4)}`
```

</details>

**依据 2 · 源码核查**：[index.js:280-314](https://github.com/MJorgin/dsh-media-skills/blob/5129bb463932c04da6e11b67d8858a63e4308305/index.js#L280-L314)

预设和自定义保存路径不同。

<details>
<summary>查看原文（35行）</summary>

```text
/** Apply one provider edit: preset keys go to the env file, custom rows to the panel file. */
export function saveProvider(input) {
  const id = String(input?.id ?? '')
  if (id === '') throw new Error('缺少提供方标识。')
  const preset = PROVIDERS.find((provider) => provider.id === id)
  const settings = readSettings()
  const providers = settings.providers ?? {}
  const baseUrl = String(input?.baseUrl ?? '').trim()
  const model = String(input?.model ?? '').trim()
  const key = typeof input?.key === 'string' ? input.key.trim() : ''

  if (preset !== undefined) {
    providers[id] = { ...(providers[id] ?? {}) }
    if (baseUrl !== '' && baseUrl !== preset.baseUrl) providers[id].baseUrl = baseUrl
    else delete providers[id].baseUrl
    if (model !== '' && model !== preset.model) providers[id].model = model
    else delete providers[id].model
    settings.providers = providers
    writeSettings(settings)
    if (key !== '' && preset.env !== '') writeSecret(preset.env, key)
    return { ok: true }
  }

  const custom = Array.isArray(settings.custom) ? settings.custom : []
  const index = custom.findIndex((row) => row.id === id)
  if (index === -1) throw new Error('找不到这个自定义提供方。')
  custom[index] = {
    ...custom[index],
    baseUrl: baseUrl === '' ? custom[index].baseUrl : baseUrl,
    model: model === '' ? custom[index].model : model,
    ...(key === '' ? {} : { key }),
  }
  settings.custom = custom
  writeSettings(settings)
  return { ok: true }
```

</details>

**依据 3 · 源码核查**：[index.js:335-345](https://github.com/MJorgin/dsh-media-skills/blob/5129bb463932c04da6e11b67d8858a63e4308305/index.js#L335-L345)

同源判断的实际保护层。

<details>
<summary>查看原文（11行）</summary>

```text
/** Reject cross-site callers: the panel is same-origin, a web page is not. */
export function originAllowed(req) {
  const host = req.headers.host
  if (typeof host !== 'string' || host === '') return false
  const origin = req.headers.origin ?? req.headers.referer
  if (origin === undefined) return true
  try {
    return new URL(origin).host === host
  } catch {
    return false
  }
```

</details>

**依据 4 · 源码核查**：[index.js:397-409](https://github.com/MJorgin/dsh-media-skills/blob/5129bb463932c04da6e11b67d8858a63e4308305/index.js#L397-L409)

本地进程退出与超时处理。

<details>
<summary>查看原文（13行）</summary>

```text
export function runGenerate({ prompt, size, out, env = {}, timeoutMs = 180_000 }) {
  const script = fileURLToPath(new URL('./skills/media-tools/scripts/generate.py', import.meta.url))
  return new Promise((resolve) => {
    let stderr = ''
    const child = spawn('python3', [script, prompt, out, size], { cwd: dirname(script), env: { ...process.env, ...env } })
    const timer = setTimeout(() => child.kill('SIGTERM'), timeoutMs)
    child.stderr.on('data', (chunk) => { stderr += String(chunk) })
    child.on('error', (error) => { clearTimeout(timer); resolve({ ok: false, message: error.message }) })
    child.on('close', (code) => {
      clearTimeout(timer)
      if (code === 0) { resolve({ ok: true, file: out }); return }
      resolve({ ok: false, message: explainFailure(stderr, code) })
    })
```

</details>

**依据 5 · 源码核查**：[index.js:499-539](https://github.com/MJorgin/dsh-media-skills/blob/5129bb463932c04da6e11b67d8858a63e4308305/index.js#L499-L539)

工作区媒体删除和读取均按 resolve 后前缀检查，部署的实际文件系统范围仍需核验。

<details>
<summary>查看原文（41行）</summary>

```text
    if (route === '/delete' && req.method === 'POST') {
      let body = ''
      for await (const chunk of req) body += String(chunk)
      let parsed = {}
      try { parsed = JSON.parse(body || '{}') } catch { parsed = {} }
      const base = resolve(join(root(), 'uploads', 'media'))
      const target = resolve(String(parsed.file ?? ''))
      // Same rule as /file: only files this plugin wrote may be removed, so a
      // crafted body cannot delete anything else on disk. Resolve first — a
      // string prefix test lets `media/../../elsewhere` walk out.
      if (target === '' || !target.startsWith(base + sep)) {
        res.writeHead(403, { 'content-type': 'application/json; charset=utf-8' })
        res.end(JSON.stringify({ ok: false, message: 'path outside the media directory' }))
        return
      }
      try {
        rmSync(target, { force: true })
      } catch (error) {
        res.writeHead(500, { 'content-type': 'application/json; charset=utf-8' })
        res.end(JSON.stringify({ ok: false, message: error.message }))
        return
      }
      res.writeHead(200, { 'content-type': 'application/json; charset=utf-8' })
      res.end(JSON.stringify({ ok: true }))
      return
    }

    if (route === '/file' && req.method === 'GET') {
      const raw = url.searchParams.get('p')
      const base = resolve(join(root(), 'uploads', 'media'))
      const target = raw === null ? '' : resolve(raw)
      // Only ever serve files this plugin wrote: resolved path must sit inside
      // the media directory, so a crafted `?p=` cannot read arbitrary files.
      if (target === '' || !target.startsWith(base + sep)) {
        res.writeHead(403, { 'content-type': 'application/json; charset=utf-8' })
        res.end(JSON.stringify({ ok: false, message: 'path outside the media directory' }))
        return
      }
      let size = 0
      try { size = statSync(target).size } catch {
        res.writeHead(404, { 'content-type': 'application/json; charset=utf-8' })
```

</details>

#### 缺口

- 宿主认证、存储权限和远程任务清退未运行
  **影响**：不能把 UI 的删除或掩码视为秘密及供应方数据已经销毁
  **进一步探讨**：仅本地隔离环境核对权限、输出和撤销

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样选一张无敏感素材判断是否值得使用？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

可先选择一个认可的供应方，分别用无敏感图试问答和用普通提示生成草图，记录真实模型名、产物和任务时间。首次成本有 Python/Pillow、宿主设置和帐号，持续取决于供应商配额及本机文件，失败需要检查凭据状态和部分产物。出现意外供应方或清理失败时停止。可在执行前展示实际将接收图像的供应方和保留策略，并对比当前自动选择时的错误配置率；若错误率未降、又导致人工重复确认，保留现有流程。

#### 证据与依据

**依据 1 · 源码核查**：[skills/vision-review/scripts/vision.py:343-356](https://github.com/MJorgin/dsh-media-skills/blob/5129bb463932c04da6e11b67d8858a63e4308305/skills/vision-review/scripts/vision.py#L343-L356)

可用固定提供方作实验对照。

<details>
<summary>查看原文（14行）</summary>

```text
    chain = engines()
    if pinned:
        candidates = {e["name"]: e for e in available_engines()}
        if pinned not in candidates:
            sys.exit(f"未知引擎 {pinned}；可用：{', '.join(e['name'] for e in available_engines())}")
        chain = [candidates[pinned]]
    attempts = []
    structured_results = []
    total = len(paths)
    last_model = chain[0]["model"]
    for start in range(0, total, MAX_IMAGES_PER_CALL):
        chunk_paths = paths[start:start + MAX_IMAGES_PER_CALL]
        n = len(chunk_paths)
        # 边长随本批张数自适应：GLM-4V-Flash 输入+输出共 16384 token，超过 5 张直接 400。
```

</details>

**依据 2 · 源码核查**：[index.js:489-495](https://github.com/MJorgin/dsh-media-skills/blob/5129bb463932c04da6e11b67d8858a63e4308305/index.js#L489-L495)

可观测实际产物与模型标签。

```text
      const dir = join(root(), 'uploads', 'media')
      mkdirSync(dir, { recursive: true })
      const out = join(dir, `${Date.now()}.png`)
      const result = await runGenerate({ prompt, size, out, env: provider.env })
      if (result.ok) result.model = provider.modelLabel ?? provider.label
      res.writeHead(result.ok ? 200 : 502, { 'content-type': 'application/json; charset=utf-8' })
      res.end(JSON.stringify(result))
```

**依据 3 · 源码核查**：[index.js:196-215](https://github.com/MJorgin/dsh-media-skills/blob/5129bb463932c04da6e11b67d8858a63e4308305/index.js#L196-L215)

退出需要额外检查用户文件。

<details>
<summary>查看原文（20行）</summary>

```text
/** Merge-persist the panel's overrides. */
function writeSettings(next) {
  const file = settingsPath()
  mkdirSync(dirname(file), { recursive: true })
  writeFileSync(file, `${JSON.stringify(next, null, 2)}\n`, { mode: 0o600 })
  try { chmodSync(file, 0o600) } catch { /* best effort on odd filesystems */ }
}

/** Write one `<ENV>=<value>` line into the media-tools secrets file, keeping the rest. */
function writeSecret(env, value) {
  const home = process.env.DSH_HOME ?? join(homedir(), '.dsh')
  const file = join(home, 'secrets', 'media-tools.env')
  mkdirSync(dirname(file), { recursive: true })
  let lines = []
  try { lines = readFileSync(file, 'utf8').split(/\r?\n/) } catch { lines = [] }
  const kept = lines.filter((line) => line.trim() !== '' && !line.startsWith(`${env}=`))
  if (value !== '') kept.push(`${env}=${value}`)
  writeFileSync(file, `${kept.join('\n')}\n`, { mode: 0o600 })
  try { chmodSync(file, 0o600) } catch { /* best effort */ }
}
```

</details>

#### 缺口

- 实际单任务费用、质量、指定供应方可用性未知
  **影响**：不把套餐营销或源码当效果记录
  **进一步探讨**：同样输入比较宿主技能与官方站，记录分类结果、计费和本地文件

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
