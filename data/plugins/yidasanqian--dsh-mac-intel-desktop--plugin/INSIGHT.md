# Mac Intel Desktop Update

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[a10d618](https://github.com/yidasanqian/dsh-mac-intel-desktop/tree/a10d61889efe70c83aa794718dc94e8b626319a3/plugin)

<!-- BEGIN META -->
[![GitHub ★ 41](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=41&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/yidasanqian/dsh-mac-intel-desktop)
<!-- END META -->

> **功能**：在 Intel 版桌面应用内检查并校验更新，授权后替换应用。

> **亮点**：应用内保留渠道和下载进度状态。[Q01](#research-q01)

> **主要限制**：摘要与安装包同源时怎样核准分发者？[Q02](#research-q02)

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
  - [Q01 · 从哪取得更新？](#detail-section-11)
  - [Q02 · 下载异常能否阻止安装？](#detail-section-12)
  - [Q03 · 替换需要什么？](#detail-section-13)
  - [Q04 · 自动重开失败怎样计入效果？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：维护 Intel Mac 上的 DSH 桌面发行版。[Q01](#research-q01)

手动查找发行页和安装包。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 更新管理 | 分阶段维护 | 替换需管理员批准 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| macOS x64 进程 | 是 | 更新 | 拒绝安装 |
| 发布附件和摘要 | 是 | 核验 | 下载失败 |
| 管理员批准 | 是 | 替换应用 | 安装中止 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 管理员核准来源并备份 | 原版可恢复 |
| 下载 | 用户核对候选版本和摘要 | 未就绪则停止 |
| 安装 | 管理员批准后检查回执 | 核对版本和重开 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 备用机 | 核准来源 | 兼容性待测 |
| 持续使用 | 下载及磁盘 | 授权并停机 | 时间未知 |
| 失败恢复 | 旧版副本 | 人工恢复 | 时长待测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 完整性 | 摘要校验 | 分发者可信度 |
| 重开 | 独立失败提示 | 成功率 |

> **思考**：摘要与安装包同源时怎样核准分发者？[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：应用内保留渠道和下载进度状态。[Q01](#research-q01)

区分未写入和已更新但无法重开。

<a id="detail-section-5"></a>

### 1.4 主要限制

摘要与安装包同源时怎样核准分发者？[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

限备用机且先确认恢复路径。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码可见更新链，未实机升级。

- 已检查：作者 README、包清单、源码路径 plugin/client.js、plugin/index.js、plugin/installer.sh 及固定范围 inventory；组件：plugin。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：Intel 更新路径
- 下一步：未安装或授权

**分析版本**

- **仓库**：[yidasanqian/dsh-mac-intel-desktop](https://github.com/yidasanqian/dsh-mac-intel-desktop)
- **版本号**：0.2.2（[固定提交 a10d618](https://github.com/yidasanqian/dsh-mac-intel-desktop/tree/a10d61889efe70c83aa794718dc94e8b626319a3)）
- **版本日期**：2026-12-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

以首个可用窗口为终点，检验维护时长是否下降。[Q04](#research-q04)

未安装或授权

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 2 | 1456 | 1152 | 222 | — |
| .md | source | 1 | 44 | — | — | 836 |
| .mjs | test | 2 | 329 | 258 | 62 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/yidasanqian/dsh-mac-intel-desktop/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=2&color=737b86&logo=github)](https://github.com/yidasanqian/dsh-mac-intel-desktop/issues?q=is%3Aissue+created%3A2026-11-17T12%3A21%3A53.800Z..2026-12-17T12%3A21%3A53.800Z) [![近30天关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/yidasanqian/dsh-mac-intel-desktop/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T12%3A21%3A53.800Z..2026-12-17T12%3A21%3A53.800Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断 Intel 桌面更新能否减少手动操作。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 从哪取得更新？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

用户在应用里依次检查、下载和安装，宿主从发布记录筛选 Intel 标签并查找校验文件。与自己浏览发行页相比，版本和下载状态能在重启后恢复。

#### 证据与依据

**依据 1 · 源码核查**：[plugin/client.js:155-157](https://github.com/yidasanqian/dsh-mac-intel-desktop/blob/a10d61889efe70c83aa794718dc94e8b626319a3/plugin/client.js#L155-L157)

三个独立请求

```text
    const runCheck = () => request(`${ROUTE}/check?refresh=1`, { method: 'POST' })
    const startDownload = version => request(`${ROUTE}/download?version=${encodeURIComponent(version)}`, { method: 'POST' })
    const startInstall = version => request(`${ROUTE}/install?version=${encodeURIComponent(version)}`, { method: 'POST' })
```

**依据 2 · 源码核查**：[plugin/index.js:481-496](https://github.com/yidasanqian/dsh-mac-intel-desktop/blob/a10d61889efe70c83aa794718dc94e8b626319a3/plugin/index.js#L481-L496)

筛选标签和附件

<details>
<summary>查看原文（16行）</summary>

```text
function releaseFromApi(release) {
  if (release === null || typeof release !== 'object') return null
  const tag = String(release.tag_name ?? '')
  if (!tag.startsWith(RELEASE_VERSION_PREFIX) || release.draft === true) return null
  const version = tag.slice(RELEASE_VERSION_PREFIX.length)
  if (version === '') return null
  const assets = Array.isArray(release.assets) ? release.assets : []
  const dmg = assets.find(asset => asset?.name === DMG_NAME)
  if (dmg === undefined || typeof dmg.browser_download_url !== 'string') return null
  const sums = assets.find(asset => asset?.name === 'SHA256SUMS.txt')
  return {
    version,
    tag,
    publishedAt: typeof release.published_at === 'string' ? release.published_at : null,
    url: typeof release.html_url === 'string' ? release.html_url : `https://github.com/${REPO}/releases/tag/${tag}`,
    assetUrl: dmg.browser_download_url,
```

</details>

**依据 3 · 源码核查**：[plugin/index.js:895-903](https://github.com/yidasanqian/dsh-mac-intel-desktop/blob/a10d61889efe70c83aa794718dc94e8b626319a3/plugin/index.js#L895-L903)

读取状态缓存

```text
export function apply(ctx) {
  // 渠道选择和上次检查结果都落盘，重启后先显示缓存，再按需刷新。
  Promise.all([readJson(CONFIG_FILE), readJson(CACHE_FILE), readJson(DOWNLOAD_STATE_FILE)]).then(([saved, cached, savedDownload]) => {
    if (saved !== null && typeof saved.channel === 'string' && CHANNELS.has(saved.channel)) settings = { ...settings, channel: saved.channel }
    void restoreDownload(savedDownload)
    if (cached === null) return
    const restored = { ...EMPTY_CHECK, ...cached }
    if (restored.channel !== settings.channel) return
    if (typeof restored.version === 'string' && restored.version !== '') check = { ...restored, checking: false, error: null }
```

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 下载异常能否阻止安装？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

缺摘要时中断，摘要不一致最终报错。安装须处于就绪状态且版本更新。摘要来自同一发布渠道，仍需独立确认分发者可信。

#### 证据与依据

**依据 1 · 源码核查**：[plugin/index.js:693-718](https://github.com/yidasanqian/dsh-mac-intel-desktop/blob/a10d61889efe70c83aa794718dc94e8b626319a3/plugin/index.js#L693-L718)

哈希核对及失败清理

<details>
<summary>查看原文（26行）</summary>

```text
        if (expected === null) throw new Error('远端没有可用的 SHA256SUMS.txt')
        const actual = await sha256File(tmp)
        if (actual === expected) {
          await fsp.rename(tmp, dest)
          await logDownload(`verified ${actual} after ${attempts} attempt(s)`)
          // 只保留这一版安装包，历史下载和断点残留一起清掉。
          try {
            const entries = await fsp.readdir(DOWNLOAD_DIR)
            await Promise.all(entries
              .filter(name => (name.endsWith('.dmg') || name.endsWith('.part')) && join(DOWNLOAD_DIR, name) !== dest)
              .map(name => fsp.rm(join(DOWNLOAD_DIR, name), { force: true }).catch(() => {})))
          } catch {
            /* 清理失败不影响本次下载 */
          }
          download = { phase: 'ready', version: state.version, percent: 100, receivedBytes: result.bytes, totalBytes: download.totalBytes, path: dest, sha256: actual, error: null }
          // 落盘，宿主重启后还能认回这份包，不用重下 290 MB。
          await writeJson(DOWNLOAD_STATE_FILE, download).catch(() => {})
          return
        }
        // 续传过的文件可能拼错，整份丢掉再下一轮（只给一次机会）。
        await logDownload(`sha mismatch (round ${round}): got ${actual}`)
        await fsp.rm(tmp, { force: true }).catch(() => {})
        if (round === 2) break
        download = { ...download, phase: 'downloading', percent: 0, receivedBytes: 0, totalBytes: state.size ?? 0 }
      }
      throw new Error('SHA256 校验不通过，已删除残缺的安装包')
```

</details>

**依据 2 · 源码核查**：[plugin/index.js:783-788](https://github.com/yidasanqian/dsh-mac-intel-desktop/blob/a10d61889efe70c83aa794718dc94e8b626319a3/plugin/index.js#L783-L788)

检查安装资格

```text
  if (process.platform !== 'darwin' || process.arch !== 'x64') throw new RouteError(409, '仅 macOS Intel 可用')
  const appInstalled = readInstalledVersion()
  if (appInstalled === null) throw new RouteError(409, `未检测到 ${APP_PATH}`)
  if (download.phase !== 'ready' || download.path === null || download.version === null) throw new RouteError(409, '更新包尚未下载并校验完成')
  if (compareVersions(download.version, appInstalled) <= 0) throw new RouteError(409, '当前已是最新版本')
  if (install.phase === 'scheduled') throw new RouteError(409, '安装已经在进行')
```

#### 缺口

- 发布物来源未独立核验
  **影响**：不适合无人值守更新
  **进一步探讨**：由管理员核准分发者与签名

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 替换需要什么？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断

#### 完整回答

运行进程须为 macOS x64，安装路径须存在。宿主使用管理员授权启动独立脚本，脚本核验写入版本。安排停机并保留旧安装包。

#### 证据与依据

**依据 1 · 源码核查**：[plugin/index.js:783-788](https://github.com/yidasanqian/dsh-mac-intel-desktop/blob/a10d61889efe70c83aa794718dc94e8b626319a3/plugin/index.js#L783-L788)

平台和安装条件

```text
  if (process.platform !== 'darwin' || process.arch !== 'x64') throw new RouteError(409, '仅 macOS Intel 可用')
  const appInstalled = readInstalledVersion()
  if (appInstalled === null) throw new RouteError(409, `未检测到 ${APP_PATH}`)
  if (download.phase !== 'ready' || download.path === null || download.version === null) throw new RouteError(409, '更新包尚未下载并校验完成')
  if (compareVersions(download.version, appInstalled) <= 0) throw new RouteError(409, '当前已是最新版本')
  if (install.phase === 'scheduled') throw new RouteError(409, '安装已经在进行')
```

**依据 2 · 源码核查**：[plugin/index.js:805-818](https://github.com/yidasanqian/dsh-mac-intel-desktop/blob/a10d61889efe70c83aa794718dc94e8b626319a3/plugin/index.js#L805-L818)

授权与取消处理

<details>
<summary>查看原文（14行）</summary>

```text
  const script = `do shell script "${appleScriptQuote(command)}" with administrator privileges`
  let child
  try {
    child = spawn('/usr/bin/osascript', ['-e', script], { detached: true, stdio: ['ignore', 'ignore', 'pipe'] })
  } catch (error) {
    install = { phase: 'error', version: download.version, startedAt: null, error: messageOf(error) }
    throw error
  }
  let stderr = ''
  child.stderr?.on('data', (chunk) => { stderr += String(chunk) })
  child.on('exit', (code) => {
    if (code === 0) return
    // 走到这里说明应用还活着：管理员授权被取消或 osascript 失败。
    install = { phase: 'error', version: download.version, startedAt: null, error: stderr.trim() !== '' ? messageOf(stderr.trim()) : '管理员授权被取消' }
```

</details>

**依据 3 · 源码核查**：[plugin/installer.sh:60-72](https://github.com/yidasanqian/dsh-mac-intel-desktop/blob/a10d61889efe70c83aa794718dc94e8b626319a3/plugin/installer.sh#L60-L72)

写入后读版本

<details>
<summary>查看原文（13行）</summary>

```text
/bin/rm -rf "$APP"
if ! /usr/bin/ditto "$MNT/DeepSeek Harness.app" "$APP"; then
  finish false "写入 /Applications 失败"
  exit 1
fi
/usr/bin/xattr -dr com.apple.quarantine "$APP" >/dev/null 2>&1 || true
/usr/bin/hdiutil detach "$MNT" -quiet -force >/dev/null 2>&1 || true

NEW="$(/usr/bin/defaults read "$APP/Contents/Info" CFBundleShortVersionString 2>/dev/null)"
echo "new version: $NEW expected: $EXPECT"
if [ "$NEW" != "$EXPECT" ]; then
  finish false "写入后版本是 $NEW，期望 $EXPECT"
  exit 1
```

</details>

#### 缺口

- 替换失败后的恢复耗时未知
  **影响**：可能中断工作
  **进一步探讨**：备用机验证旧版恢复

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 自动重开失败怎样计入效果？

**研究主题**：新假设与验证

#### 完整回答

将文件写入和恢复工作分开验收。同版手动更新作对照，从检查计时到首个可用窗口，若重开失败后人工处理耗尽节省时间则价值有限。

#### 证据与依据

**依据 1 · 源码核查**：[plugin/installer.sh:103-108](https://github.com/yidasanqian/dsh-mac-intel-desktop/blob/a10d61889efe70c83aa794718dc94e8b626319a3/plugin/installer.sh#L103-L108)

等待实际重启

```text
relaunch || RELAUNCH_ERR="open 调用失败，详见 install.log"

# 等它真起来。以前这里直接报「已更新」，重启失败用户从日志里也看不出来。
# Electron 冷启动在 Intel 上可能要十几秒，给到 30 秒；中途还没进程就再启一次，
# 避免一次竞态就判死。重试用同一个 relaunch，不要用 root 直接 open。
i=0
```

**依据 2 · 源码核查**：[plugin/installer.sh:128-132](https://github.com/yidasanqian/dsh-mac-intel-desktop/blob/a10d61889efe70c83aa794718dc94e8b626319a3/plugin/installer.sh#L128-L132)

更新后重启失败另报

```text
elif [ -n "$RELAUNCH_ERR" ]; then
  finish false "已更新到 $NEW，但自动重启失败（$RELAUNCH_ERR）"
else
  finish false "已更新到 $NEW，但自动重启失败，请手动打开应用"
fi
```

#### 缺口

- 真实重启率未知
  **影响**：无法推断停机缩短
  **进一步探讨**：按机器记录重开及人工干预时长

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
