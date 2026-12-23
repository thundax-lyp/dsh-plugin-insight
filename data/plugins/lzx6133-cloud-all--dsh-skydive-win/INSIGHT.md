# DSH SkyDive Panel

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[3d1b3c1](https://github.com/lzx6133-cloud-all/dsh-skydive-win/tree/3d1b3c1e35b10fd4b9d1139740f5b798dd29741e)

<!-- BEGIN META -->
[![GitHub ★ 59](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=59&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/lzx6133-cloud-all/dsh-skydive-win) [![npm 30d 2,725](https://img.shields.io/static/v1?label=npm+30d&message=2%2C725&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-skydive-win) [![最新发布 2026-12-23](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-23&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-skydive-win)
<!-- END META -->

> **功能**：在 Windows 浮窗使用独立会话、提出问题并回复授权请求。

> **亮点**：把批准问题送进独立浮窗，按令牌把回答交还原请求。[Q01](#research-q01)

> **主要限制**：浮窗消失后任务仍可能预热，不能据窗口状态判断控制已经交还。[Q02](#research-q02)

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
  - [Q01 · 浮窗如何发送指令并处理批准？](#detail-section-11)
  - [Q02 · 关窗、接管和停止有何差别？](#detail-section-12)
  - [Q03 · 有必要替代主界面吗？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：处理桌面任务的人希望留在当前窗口完成对话与批准。

切回主会话查找待答请求。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力|主要用途|使用条件与边界 |
| ---|---|--- |
| 授权回复|在面板处理当前请求|仅一次决定 |
| 任务接管|请求停止并准备恢复|不撤销既有动作 |

#### 启动与依赖

| 依赖或条件|是否必需|用途|缺失或不满足时 |
| ---|---|---|--- |
| Windows 与面板文件|必需|显示浮窗|校验失败拒绝启动 |
| 网页侧栏与连接服务|启动需要|传递控制|无法通过侧栏打开 |
| 会话协议|交互需要|发送提问与批准|不能确认送达 |

#### 启动步骤

| 步骤|执行者与动作|成功判据或失败处理 |
| ---|---|--- |
| 准备|用户核对面板清单|使用隔离桌面 |
| 加载|从侧栏显示面板|失败检查清单 |
| 交互|用无副作用任务检查回答|核对授权目标 |
| 退出|观察停止与退出后任务状态|不明则回主界面 |

#### 成本

| 阶段|现金与资源成本|人工与时间投入|已知条件与未知项 |
| ---|---|---|--- |
| 首次使用|原生进程及模型费用未知|准备隔离桌面|时间未知 |
| 持续使用|预热与会话资源|核对请求|单位成本未知 |
| 失败恢复|残留任务资源未知|检查目标窗口|已执行动作未必可逆 |

#### 效果

| 效果项|当前证据支持|尚不能确定 |
| ---|---|--- |
| 请求交接|按令牌匹配授权回复|真实误操作率未知 |

> **思考**：浮窗消失后任务仍可能预热，不能据窗口状态判断控制已经交还。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把批准问题送进独立浮窗，按令牌把回答交还原请求。[Q01](#research-q01)

按运行标识筛选接管请求，可降低旧消息干扰，但停止不是撤销。

<a id="detail-section-5"></a>

### 1.4 主要限制

浮窗消失后任务仍可能预热，不能据窗口状态判断控制已经交还。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

暂用主界面，待隔离环境确认接管和退出效果后再考虑浮窗。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

消息路径可核，真实接管效果与提示方案未测。

- 已检查：作者 README、包清单、源码路径 README.md、package.json、cordis.patch.yml、client.js、index.js、panel.cs、desktop.mjs、.github/workflows/publish.yml 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：聚焦消息和进程管理，未检查语音效果或实际桌面执行。
- 下一步：对照窗口可见性、进程与会话状态并记录接管时间。

**分析版本**

- **仓库**：[lzx6133-cloud-all/dsh-skydive-win](https://github.com/lzx6133-cloud-all/dsh-skydive-win)
- **版本号**：3.1.7（[固定提交 3d1b3c1](https://github.com/lzx6133-cloud-all/dsh-skydive-win/tree/3d1b3c1e35b10fd4b9d1139740f5b798dd29741e)）
- **版本日期**：2026-12-23（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

分别显示窗口与任务状态，或能减少把隐藏误作停止的情况。[Q03](#research-q03)

对照窗口可见性、进程与会话状态并记录接管时间。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 12 | 2534 | 2232 | 188 | — |
| .js | source | 2 | 458 | 425 | 33 | — |
| .md | source | 6 | 511 | — | — | 11989 |
| .mjs | test | 25 | 3080 | 2716 | 154 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/lzx6133-cloud-all/dsh-skydive-win/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/lzx6133-cloud-all/dsh-skydive-win/issues?q=is%3Aissue+created%3A2026-11-23T02%3A56%3A04.089Z..2026-12-23T02%3A56%3A04.089Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/lzx6133-cloud-all/dsh-skydive-win/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-23T02%3A56%3A04.089Z..2026-12-23T02%3A56%3A04.089Z)



统计日期：2026-12-23。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：Windows 用户能否在不离开当前工作窗口时处理独立任务并可靠收回控制？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 浮窗如何发送指令并处理批准？

**研究主题**：场景与需求、贡献与相对优势、功能与机制、依赖、兼容与流程

#### 完整回答

Windows 用户可以由网页侧栏请求显示面板。宿主先检查清单与文件摘要，不通过就拒绝启动。通过后用管道连接原生进程，把输入交给桌面任务并通过会话协议发出。批准请求转为浮窗问题，答复按令牌配对，只有明确许可才回传一次允许。相比切回主会话，减少了寻找待答请求的操作，但没有证明窗口始终在前台或授权后动作成功。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:1-3](https://github.com/lzx6133-cloud-all/dsh-skydive-win/blob/3d1b3c1e35b10fd4b9d1139740f5b798dd29741e/README.md#L1-L3)

作者场景。

```text
# DSH SkyDive Panel（Windows 桌面浮窗）

把 DeepSeek Harness 放进一个常驻的 Windows 小窗：**独立会话**里提问、让它操作当前窗口、在浮窗里直接回答它的提问和授权请求。主对话不被占用，随时叫出来、随时收起。
```

**依据 2 · 源码核查**：[package.json:31-36](https://github.com/lzx6133-cloud-all/dsh-skydive-win/blob/3d1b3c1e35b10fd4b9d1139740f5b798dd29741e/package.json#L31-L36)

双入口。

```text
  "exports": {
    ".": "./index.js",
    "./client": "./client.js",
    "./speech-to-text": "./speech-to-text.mjs",
    "./speech-to-text-deepseek": "./speech-to-text-deepseek.mjs",
    "./package.json": "./package.json"
```

**依据 3 · 源码核查**：[package.json:73-82](https://github.com/lzx6133-cloud-all/dsh-skydive-win/blob/3d1b3c1e35b10fd4b9d1139740f5b798dd29741e/package.json#L73-L82)

网页依赖。

<details>
<summary>查看原文（10行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "inject": [
        "@deepseek-ai/dsh-client-ui-sidebar",
        "@deepseek-ai/dsh-client-ui-renderer",
        "@deepseek-ai/dsh-client-connection",
```

</details>

**依据 4 · 源码核查**：[cordis.patch.yml:1-3](https://github.com/lzx6133-cloud-all/dsh-skydive-win/blob/3d1b3c1e35b10fd4b9d1139740f5b798dd29741e/cordis.patch.yml#L1-L3)

主挂载。

```text
- insert:
    - id: skydive-panel
      name: dsh-skydive-win
```

**依据 5 · 源码核查**：[client.js:120-123](https://github.com/lzx6133-cloud-all/dsh-skydive-win/blob/3d1b3c1e35b10fd4b9d1139740f5b798dd29741e/client.js#L120-L123)

侧栏。

```text
          phase==='off'?item('show','打开浮窗','M12 4v16M4 12h16'):phase==='hidden'?item('show','显示浮窗','M2 12Q12 -3 22 12Q12 27 2 12Z M15 12a3 3 0 1 1 -6 0a3 3 0 1 1 6 0'):item('hide','隐藏浮窗','M4 12h16'),
          phase!=='off'&&item('exit','退出电脑助手','M12 2v10 M6 5a9 9 0 1 0 12 0')))
    }
    ctx.slots.inject('sidebar.footer.action',()=>ctx.slots.register({name:'sidebar.footer.action',id:'skydive-panel',order:100,label:'电脑助手'},props=>h(Sidebar,{wide:props.wide})))
```

**依据 6 · 源码核查**：[client.js:26-26](https://github.com/lzx6133-cloud-all/dsh-skydive-win/blob/3d1b3c1e35b10fd4b9d1139740f5b798dd29741e/client.js#L26-L26)

连接调用。

```text
      const result=await conn.rpc.call('/skydive',method,payload,abort.signal)
```

**依据 7 · 源码核查**：[index.js:323-326](https://github.com/lzx6133-cloud-all/dsh-skydive-win/blob/3d1b3c1e35b10fd4b9d1139740f5b798dd29741e/index.js#L323-L326)

显示命令入口。

```text
    if(['show','hide','exit'].includes(p.op))control(p.op)
    return ok({...snapshot(),active:!!panel&&owner===p.client})
  }
  ctx.effect(()=>ctx.connection.rpc.handle('/skydive',handler),'skydive rpc')
```

**依据 8 · 源码核查**：[index.js:114-125](https://github.com/lzx6133-cloud-all/dsh-skydive-win/blob/3d1b3c1e35b10fd4b9d1139740f5b798dd29741e/index.js#L114-L125)

校验后启动。

<details>
<summary>查看原文（12行）</summary>

```text
 function control(op){
  if(closed)return
  if(op==='exit')closing=true
  if(op==='show'&&!panel){open();return}
  post({kind:'control',op})
 }
 function open(){
  const check=verifyPanel()
  if(!check.ok){lastError=check.error;log('integrity-reject');return}
  lastError=''
  const p=spawn(join(dir,'HarnessPanel.exe'),['--plugin'],{cwd:dir,windowsHide:true,stdio:['pipe','pipe','ignore']})
  panel=p;visible=true;log('panel-open')
```

</details>

**依据 9 · 源码核查**：[index.js:21-28](https://github.com/lzx6133-cloud-all/dsh-skydive-win/blob/3d1b3c1e35b10fd4b9d1139740f5b798dd29741e/index.js#L21-L28)

摘要检查。

```text
 if(!entries.length)return {ok:false,error:'缺少面板摘要'}
 for(const [name,digest] of entries){
  if(typeof digest!=='string'||!/^([a-f0-9]{64})$/.test(digest))return {ok:false,error:'发布清单里 '+name+' 的摘要无效'}
  let got
  try{got=createHash('sha256').update(readFileSync(join(base,name))).digest('hex')}
  catch(e){return {ok:false,error:'面板校验失败：读不到 '+name+'（'+e.message+'），已拒绝启动。'}}
  if(got!==digest)return {ok:false,error:'面板校验失败：'+name+' 与发布清单不符（'+got.slice(0,12)+'… ≠ '+digest.slice(0,12)+'…），已拒绝启动。'}
 }
```

**依据 10 · 源码核查**：[panel.cs:260-260](https://github.com/lzx6133-cloud-all/dsh-skydive-win/blob/3d1b3c1e35b10fd4b9d1139740f5b798dd29741e/panel.cs#L260-L260)

发送。

```text
   try{output.WriteLine(json.Serialize(new{kind=op,sid,key,app=appName,note,fast=Fast,text=op=="send"?submitted:""}));}
```

**依据 11 · 源码核查**：[index.js:241-241](https://github.com/lzx6133-cloud-all/dsh-skydive-win/blob/3d1b3c1e35b10fd4b9d1139740f5b798dd29741e/index.js#L241-L241)

交给任务。

```text
         task.send(preference+cmd.text,quickChoice(model,cmd.text,cmd.fast),cmd.replacing===true)
```

**依据 12 · 源码核查**：[desktop.mjs:349-349](https://github.com/lzx6133-cloud-all/dsh-skydive-win/blob/3d1b3c1e35b10fd4b9d1139740f5b798dd29741e/desktop.mjs#L349-L349)

发给会话。

```text
  this.rpc('prompt','session/prompt',{sessionId:this.sid,contentBlocks:[{type:'text',text:policy+check+'\n用户指令：'+this.text}]})
```

**依据 13 · 源码核查**：[desktop.mjs:357-359](https://github.com/lzx6133-cloud-all/dsh-skydive-win/blob/3d1b3c1e35b10fd4b9d1139740f5b798dd29741e/desktop.mjs#L357-L359)

批准入队。

```text
  if(method==='user-question/ask'||method==='approval/request'){
   const approval=method==='approval/request'
   this.questions.push({id,approval,requestId:p.requestId,items:approval?[{question:p.toolName,detail:p.reason}]:p.questions,answers:[]})
```

**依据 14 · 源码核查**：[desktop.mjs:400-404](https://github.com/lzx6133-cloud-all/dsh-skydive-win/blob/3d1b3c1e35b10fd4b9d1139740f5b798dd29741e/desktop.mjs#L400-L404)

构造问题。

```text
  const title=notice?'操控电脑说明':app&&name?'允许控制「'+name+'」吗？':system?'允许使用系统鼠标和键盘吗？':req.approval?'允许调用 '+q.question+' 吗？':q.question
  const detail=notice?'助手会在访问应用前请求授权，优先在后台操作。可随时点停止按钮中断。':app?'本次会话中可启动、读取、截图和操作该应用。屏幕内容可能发送给当前模型。':intent?.display?.detail?.zh||q.detail||''
  this.state(secure?'需要你确认':'需要你回答')
  const icon=app&&typeof intent.subject?.icon==='string'&&intent.subject.icon.length<150000&&intent.subject.icon.startsWith('data:image/png;base64,')?intent.subject.icon:undefined
  this.post({kind:'question',appName:app?name:undefined,icon,token:req.token,title,detail,secure,options:secure?[]:(q.options||[]).map(o=>o.label),multi:!!q.multiSelect,yes:notice?'知道了':req.approval?'允许一次':'本次会话允许',no:notice?'取消':'拒绝'})
```

**依据 15 · 源码核查**：[panel.cs:134-134](https://github.com/lzx6133-cloud-all/dsh-skydive-win/blob/3d1b3c1e35b10fd4b9d1139740f5b798dd29741e/panel.cs#L134-L134)

写回答。

```text
   try{output.WriteLine(json.Serialize(new{kind="answer",token,allow=yes,cancel=!secure&&!yes,selected,custom}));}
```

**依据 16 · 源码核查**：[index.js:163-163](https://github.com/lzx6133-cloud-all/dsh-skydive-win/blob/3d1b3c1e35b10fd4b9d1139740f5b798dd29741e/index.js#L163-L163)

转交回答。

```text
     if(cmd.kind==='answer'){task.answer(cmd);return}
```

**依据 17 · 源码核查**：[desktop.mjs:408-413](https://github.com/lzx6133-cloud-all/dsh-skydive-win/blob/3d1b3c1e35b10fd4b9d1139740f5b798dd29741e/desktop.mjs#L408-L413)

匹配令牌与许可决定。

```text
  if(!req||req.token!==m.token)return
  this.arm()
  const q=req.items[req.answers.length]
  let result
  if(req.approval)result={outcome:m.allow===true?'allowed-once':'rejected'}
  else if(m.cancel||(req.notice&&!m.allow))result={cancelled:true}
```

**依据 18 · 源码核查**：[desktop.mjs:425-427](https://github.com/lzx6133-cloud-all/dsh-skydive-win/blob/3d1b3c1e35b10fd4b9d1139740f5b798dd29741e/desktop.mjs#L425-L427)

回写结果。

```text
  this.post({kind:'dismiss'})
  if(result){this.write({id:req.id,result});this.questions.shift()}
  this.ask()
```

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 关窗、接管和停止有何差别？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

隐藏只是控制可见性，退出会设置关闭标记，面板进程结束时若未显式退出则可能预热任务。接管先核对会话与运行标识，再请求立即停止并预热。停止保留恢复意图，下次可尝试按原会话恢复。发出停止指令无法证明系统动作都已撤销，用户应检查目标窗口实际状态。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:114-118](https://github.com/lzx6133-cloud-all/dsh-skydive-win/blob/3d1b3c1e35b10fd4b9d1139740f5b798dd29741e/index.js#L114-L118)

退出标记。

```text
 function control(op){
  if(closed)return
  if(op==='exit')closing=true
  if(op==='show'&&!panel){open();return}
  post({kind:'control',op})
```

**依据 2 · 源码核查**：[index.js:127-132](https://github.com/lzx6133-cloud-all/dsh-skydive-win/blob/3d1b3c1e35b10fd4b9d1139740f5b798dd29741e/index.js#L127-L132)

清理分支。

```text
  function cleanup(){
   if(panel!==p)return
   panel=null;guide?.abort();guide=null;release();visible=false;log('panel-exited')
   // 面板关掉不等于会话结束：留住任务并预热，下次开口不用再等 8 秒冷启动。
   if(closing){task?.close();task=null}
   else task?.prewarm()
```

**依据 3 · 源码核查**：[index.js:154-160](https://github.com/lzx6133-cloud-all/dsh-skydive-win/blob/3d1b3c1e35b10fd4b9d1139740f5b798dd29741e/index.js#L154-L160)

接管匹配。

```text
     if(cmd.kind==='takeover'){
       // A preference change can rotate the session while the send ACK is in flight.
       const matchingSend=cmd.key&&cmd.key===lastSend?.key&&cmd.sid===lastSend.sid&&task===lastSend.task&&task.runId===lastSend.runId
       if(!matchingSend&&(cmd.sid!==task.sid||(cmd.runId&&cmd.runId!==task.runId)))return
       guide?.abort();guide=null
       settle(null,'已取消发送')
  task.stop(true);task.state('已接管 · 自动操作已停止');task.prewarm()
```

**依据 4 · 源码核查**：[desktop.mjs:173-178](https://github.com/lzx6133-cloud-all/dsh-skydive-win/blob/3d1b3c1e35b10fd4b9d1139740f5b798dd29741e/desktop.mjs#L173-L178)

保留恢复状态。

```text
  /** 用户点“停止”：只结束子进程，保留会话 id，下次发送时 session/resume 接回同一段对话。 */
 stop(immediate=false){
  const child=this.child
  this.clearWatch();this.resume=this.prompted;this.shutdown(true)
  if(immediate&&child?.exitCode===null)try{child.kill()}catch{}
 }
```

**依据 5 · 源码核查**：[desktop.mjs:282-299](https://github.com/lzx6133-cloud-all/dsh-skydive-win/blob/3d1b3c1e35b10fd4b9d1139740f5b798dd29741e/desktop.mjs#L282-L299)

恢复等待。

<details>
<summary>查看原文（18行）</summary>

```text
     // 停止/接管后的预热子进程也必须接回原会话：只把进程拉起来却不 resume，
     // 下一句话会拿旧 sid 去 session/prompt，服务端按新建处理而报 session already exists。
     if(this.resume){
      this.resumePending=true
      if(this.busy)this.arm()
      this.rpc('resume','session/resume',{sessionId:this.sid})
      return
     }
     // 安静预热结束就停在这里等指令；用户抢先开口（busy）或普通初始化才真正发 prompt。
     if(warmed&&!this.busy)return
     this.prompt()
     return
    }
     if(label==='resume'){
      this.resume=false;this.resumePending=false
      // 静默预热只为把会话接回来，不主动发提示；有等待中的回合（接管/纠正）才立刻继续。
      if(this.busy)this.prompt()
      return
```

</details>

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 有必要替代主界面吗？

**研究主题**：新假设与验证、采用判断、效果与总成本

#### 完整回答

先观察。原生进程、桌面权限和后台预热引入额外负担。建议把窗口可见性和任务是否仍运行分开提示，用无敏感内容的样例比较主界面、原面板和双状态提示，若用户仍将隐藏当停止或接管更慢，就保留主界面。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:127-132](https://github.com/lzx6133-cloud-all/dsh-skydive-win/blob/3d1b3c1e35b10fd4b9d1139740f5b798dd29741e/index.js#L127-L132)

进程与任务分离。

```text
  function cleanup(){
   if(panel!==p)return
   panel=null;guide?.abort();guide=null;release();visible=false;log('panel-exited')
   // 面板关掉不等于会话结束：留住任务并预热，下次开口不用再等 8 秒冷启动。
   if(closing){task?.close();task=null}
   else task?.prewarm()
```

**依据 2 · 源码核查**：[.github/workflows/publish.yml:47-58](https://github.com/lzx6133-cloud-all/dsh-skydive-win/blob/3d1b3c1e35b10fd4b9d1139740f5b798dd29741e/.github/workflows/publish.yml#L47-L58)

发布时还需处理重建及摘要一致性。

<details>
<summary>查看原文（12行）</summary>

```text
      # checkout 出来的 HarnessPanel.exe / *.xaml 与发布清单的哈希可能因换行规范化而不同，
      # 面板完整性门禁会拒绝启动，guide IPC 测试就收不到第一条状态消息。先像 ci.yml 那样重建面板并校验清单。
      - name: Rebuild panel and verify integrity manifest
        shell: pwsh
        run: |
          pwsh -NoProfile -File ./build.ps1
          if ($LASTEXITCODE -ne 0) { throw "build.ps1 failed" }
          $manifest = Get-Content ./integrity.json -Raw | ConvertFrom-Json
          $actual = (Get-FileHash -Algorithm SHA256 ./HarnessPanel.exe).Hash.ToLowerInvariant()
          if ($manifest.'HarnessPanel.exe' -ne $actual) {
            throw "integrity.json does not match the freshly built HarnessPanel.exe"
          }
```

</details>

#### 缺口

- 未验证 Windows 上的进程退出与界面反馈
  **影响**：无法确认接管时延和误操作范围
  **进一步探讨**：记录隐藏、退出、接管后的进程、任务和目标窗口状态。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
