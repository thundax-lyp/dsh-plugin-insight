# 软件交付

[全部分类](INDEX.md) · [返回首页](../../../README.md)

代码开发、任务编排、调试与交付流程。

<a id="category-index"></a>

**同类比较**

> 比较表与下方短评均按插件名字母顺序排列；点击插件名跳转到本页短评。

| 插件 | 主要用途 | 关键使用条件 |
| --- | --- | --- |
| [@240xu/dsh-session-lazy-view](#plugin-1377185339-root) | 以独立网页只读查看本地会话尾帧，提供时间线、搜索、统计及Markdown导出。 | 适合本机维护者先用只读小范围试用，默认tail或fast统计；搜索未命中和统计异常必须回原件复核。 |
| [@240xu/dsh-tech-lead](#plugin-1345209661-packages-dsh-tech-lead) | 面向 DSH 的旧版只读工程治理工具集，对调用方提交的结构化事实做分级、审计、Gate 与变更预览。 | 现有旧包用户可用于辅助 lint；新部署先比较 dsh-themis。 |
| [@7dgroup/dsh-skill-7d-git-commit](#plugin-1336870027-root) | 把 7DGroup Git 提交规范作为低优先级内嵌 Skill 注册到 DSH，并允许本地同名 Skill 覆盖。 | 适合已明确采用 7DGroup commit 规范且愿意保留提交授权门禁的团队试用；其他团队应先读 Skill 内容，和本地 COMMIT-RULES 对齐后再装。 |
| [@99galaxy/dsh-plugin-market](#plugin-1367597810-root) | 在 DSH 侧栏浏览社区插件目录并安装插件。 | [Q04](../../plugins/99galaxy--dsh-plugin-market/INSIGHT.md#research-q04) 备份隔离 profile，先审查固定来源，再安装一项并核宿主加载。 |
| [@dsh-external/dsh-zero-residence](#plugin-1366089972-workspace-plugins-dsh-zero-residence) | 用确定性工具指针清单替换模型摘要，提供日志召回、近似上下文账本、强制压缩探针及异步PowerShell命令句柄。 | 先观察，先验证原件恢复hash、会话范围和受控后台任务生命周期，勿当生产无损压缩/沙箱。 |
| [@dsh-lsp-packs/dsh-lsp-cpp](#plugin-1344713526-dsh-lsp-cpp) | 把 clangd 配置为 DSH 的 C/C++ LSP 后端，为共享 lsp 工具提供导航、引用、实现和 hover。 | 有稳定 clangd 与 compile_commands 的 C/C++ 项目可在只读导航任务中试用；先核四个操作对 sample 和本项目代表文件的结果，再允许模型依赖它改代码。 |
| [@hyzyn/dsh-codegraph](#plugin-1335046216-packages-codegraph) | 在 DSH 中查看 Codegraph 索引、搜索符号与调用关系，并按会话项目挂载 MCP 工具。 | 已有Codegraph CLI的开发者可先用两个可重建测试项目做只读查询，核对实际挂载模式、项目根和无索引会话的工具暴露，再决定是否扩大使用。 |
| [@hyzyn/dsh-tty](#plugin-1335046216-packages-tty) | 在 DSH Web 提供真实 PTY、SSH 终端与 Agent 读写工具，支持文件传输、转发及可选模型解释。 | 先观察，在可重置非关键环境核对档位服务、未知状态、取消留活及显式清理；AI关闭且不配生产连接。 |
| [@indexyz/dsh-autocompact](#plugin-1324229194-dsh-autocompact) | 为 DSH 会话或模型设置更早触发自动上下文压缩的阈值。 | [Q04](../../plugins/5aaee9--pi-agent-extensions--dsh-autocompact/INSIGHT.md#research-q04) 在可重做的单路由任务中记录摘要、约束和总成本；若结果退化或 warning 持续，停止试用并按命令语义恢复默认。 |
| [@mstar-harness/dsh](#plugin-1174622182-packages-dsh) | 将 Morning Star 工作流门禁、命令和面板接入 DeepSeek Harness。 | [Q04](../../plugins/btspoony--mstar-harness--packages-dsh/INSIGHT.md#research-q04) 在隔离 profile 先确认根、门禁模式、工具名称与 MCP 信任，出现 degraded 或身份不明时恢复人工审查。 |
| [@opencues/dsh](#plugin-1197335472-integrations-dsh) | 将 OpenCues 写作建议与下划线补全接入 DSH 输入框。 | [Q04](../../plugins/opencues--opencues--integrations-dsh/INSIGHT.md#research-q04) 先用合成文本核对路由、费用和共享配置，退出时检查残留。 |
| [@pbfuzz/dsh-kanalyzer](#plugin-1227673478-packages-dsh-kanalyzer) | 为 DSH 提供 C/C++ LLVM bitcode 准备、KAMain 静态可达分析及调用关系查询。 | 先在可信小项目核对一条已知路径；没有距离时保留未知并使用动态覆盖。 |
| [@pbfuzz/dsh-pbfuzz](#plugin-1227673478-packages-dsh-pbfuzz) | 为 DSH 提供定向 fuzz 的计划、生成、执行、复盘与触发证据报告。 | 在隔离授权的教学项目上先检查一次构建、停止和独立回放；不满足时回手工 harness。 |
| [7d-code-reviewer](#plugin-1336021761-root) | 一个注册到 DSH skills 的模板驱动代码审查 Skill，要求模型输出分级问题、评分与文字/HTML 报告。 | 以小范围 diff 试用，人工核行号/复现与 HTML 安全；避免分数代替审查结论。 |
| [AceFlow for DSH](#plugin-1266218243-dsh-plugin) | 为 DSH 提供角色协作、任务看板及需要审阅的 LangX 或 YAML 状态机工作流。 | 从隔离的普通文档任务做两个角色的依赖和审阅。 |
| [Aegis](#plugin-1225840521-root) | 一套供 AI 编程助手使用的工程方法包，在 DeepSeek Harness 中提供任务路由和按需加载的工程 Skill。 | [Q04](../../plugins/ganyuanran--aegis/INSIGHT.md#research-q04) 在隔离 profile 选一道可逆、以前漏过核验的缺陷修复。 |
| [Agent Crop](#plugin-1457507582-root) | 在本地记录 DSH 会话的任务、用时和工具事件，提供提醒、复盘和改进台账。 | 只在隔离的无敏感工作试用，先确认记录的短文本、触发提醒和时间口径，不能用显示的时间替代成果验收。 |
| [Agent Handoff Skill](#plugin-1230123793-root) | 为多种编码 Agent 建立仓库级交接文件，并辅助初始化、维护和归档。 | 先用测试仓库预览，核对规则差异后再试一次新会话。 |
| [Agent Team](#plugin-1336524975-root) | 在DSH创建独立root Agent成员，共享工作区，通过Leader任务板与消息协作。 | [Q05](../../plugins/limuyang2--agent-team/INSIGHT.md#research-q05)观察；先私有匹配Host/两成员/隔离分文件任务，对照人工签收，完成/消息未知先停新分派。 |
| [Agent Vision Toolkit](#plugin-1319174653-root) | 为文本编码 Agent 提供图像问答、定位、长截图 OCR、像素处理与可选视觉代理。 | 建议公开截图的手工CLI限定试用，先保留原图复核和现有模型；敏感出站、漏段或重试成本不可控时停用并回原生视觉/人工检查。 |
| [agent-development-constraints](#plugin-1404700411-root) | 提供项目开发规则库与提炼精简合并流程，DSH按症状查询规则并一次注入入口目录，另有上下文成本观察和可选提交脱敏检查。 | 先观察，可人工择取规则方法，先核隐私/路由/会话和安装保留再在重要项目启用运行面。 |
| [agent-qa](#plugin-1232322871-root) | 用自然语言描述用户旅程，在 Web、Android 或 iOS 上执行测试并保留可检查证据的 QA 工具。 | [Q03](../../plugins/vostride--agent-qa/INSIGHT.md#research-q03) 先选可重置且不影响生产的少量旅程，把它作为探索补充并保留确定性断言。 |
| [AgentDebugX](#plugin-1296792947-root) | 把Agent轨迹转为诊断报告、恢复建议和可区分模拟的重跑记录 | [Q04](../../plugins/agentdebugx--agentdebugx/INSIGHT.md#research-q04) [Q04](../../plugins/agentdebugx--agentdebugx/INSIGHT.md#research-q04) 先脱敏离线heuristic，live需外置审批、隔离runner与外部验收。 |
| [AgentRQ](#plugin-1190390511-root) | 为人类与 AI Agent 提供共享工作区、任务和协作入口。 | 隔离工作区先核验授权、审批和产物；不明状态停用远程操作。 |
| [AI Look-Up](#plugin-1401618027-root) | 观察代理工具行为并在长任务中注入自审提醒与时间锚点。 | 先审查各通道、数据和预算；非敏感任务试用并人工复核提醒。 |
| [AI 残渣清运](#plugin-1406611614-root) | 按规则把代理副产物移入可恢复回收站，并支持项目结项归档。 | 适合副产物命名规律稳定、能先维护 ignore 且使用版本控制的项目试用；高价值数据目录或命名混乱仓库只运行 dry-run。 |
| [All in Luna](#plugin-1321408361-root) | 以持久TaskGraph、资源调度、宿主动作回执和独立验收组织跨会话任务，包含DSH适配。 | 当前观察。 |
| [Anchored Standard](#plugin-1334846559-root) | 安装一种 DSH Agent/Preset，按第一条消息缩小首阶段工具目录，然后恢复标准工具。 | 先观察计划与上下文在真实宿主的行为。 |
| [ANet DSH Bundle](#plugin-1302597978-deploy-plugins-dist-dsh) | 为 DSH 操作者将本机 anet 节点接到 MCP 与 Skill，以统一可执行路径和身份发现对端、委派任务并跟踪结果。 | 观察优先，操作者先关闭自动装并固定审阅运行时/guide/身份/节点政策，才确定非敏感无消费小样；版本/政策不明或任务/worker仍未知先停扩张并核状态。 |
| [Antigravity ACP](#plugin-1448247951-dsh-llm-antigravity-acp) | 将已登录的本机 Antigravity CLI 接入 DSH 模型选择器，通过 ACP 传递会话请求与工具交互。 | 仅做不带工具的短文本试验。 |
| [API Relay Audit](#plugin-1195794651-root) | 本地探测 AI API 中转行为并生成审计报告。 | [Q04](../../plugins/toby-bridges--api-relay-audit/INSIGHT.md#research-q04) 仅在授权的隔离环境使用低权限临时凭据；审查敏感报告并撤销凭据。 |
| [Archify](#plugin-1211139949-root) | 让 Agent 将需求或代码关系制作成可交互的独立 HTML 图表和说明页。 | 按 [Q05](../../plugins/tt-a1i--archify/INSIGHT.md#research-q05) 先选一条可独立复核的缓存链，将候选与输出放进独立目录。 |
| [Archify DSH](#plugin-1211139949-integrations-deepseek-harness) | 按需为 DeepSeek Harness 提供 Archify 架构图技能包。 | 只在目标 CLI 的隔离配置试用，先核对路径和正文再复核三条图上关系。 |
| [Aria](#plugin-1225585638-root) | 提供响应式状态、异步和跨平台 UI 绑定的 C++ MVVM 框架。 | [Q04](../../plugins/dqsjqian--aria/INSIGHT.md#research-q04) 先在单一目标平台验证工具链、线程和回滚；不能满足平台或安全条件时保留原生方案。 |
| [Auto Checkpoint](#plugin-1419615061-auto-checkpoint) | Cordis Host 监听会话和 Agent 生命周期，根据压力发检查点提示，核对文件并管理会话交接。 | 长任务维护者可先在合成工程使用只落档样本。 |
| [B 站鱼塘](#plugin-1426426392-root) | DSH Host 将视频检索与字幕能力注册成模型工具，Web 另挂载设置和状态。 | 重复维护授权视频清单的人可先用离线样本核对字幕回执。 |
| [backlink-guard](#plugin-1416930362-root) | 通过 DSH 的 MCP 组合调用外链核验、政策风险报告及本机登记。 | 优先无 key 的自有页面核验，报告不作为自动发布或合规承诺。 |
| [baro-dsh](#plugin-1188682315-packages-baro-dsh) | 将 Baro 编码流程作为 DSH 子代理委派并显示任务状态。 | [Q04](../../plugins/jigjoy-ai--baro--packages-baro-dsh/INSIGHT.md#research-q04) 在隔离环境核查权限、状态和退出；按 [Q03](../../plugins/jigjoy-ai--baro--packages-baro-dsh/INSIGHT.md#research-q03) 核验目标而非只看状态。 |
| [Better Panel](#plugin-1411924977-root) | Cordis Host 载入并审查客户端产物；Web 客户端在输入区和浮层挂载模型选择及档位控件。 | 经常调整模型档位的 DSH 用户可先用两个临时会话测试。 |
| [Better Workspace File Manager](#plugin-1425087677-root) | 在 DSH Web 中管理工作区文件，支持上传、移动、下载和带版本检查的文本编辑。 | [Q04](../../plugins/arrosam--dsh-better-workspace-file-manager/INSIGHT.md#research-q04) 先用隔离副本测试冲突和退出。 |
| [billion-context](#plugin-1324949198-root) | 为长会话提供分块上下文压缩、按需回读，并为 DSH 提供代理接线和状态界面。 | 先用隔离 DSH profile 做一次带早期验收规则的长任务。 |
| [Brooks Lint](#plugin-1192608669-root) | 在 DSH 注册代码审阅与独立 Lean 合约核查技能，提供报告与交付校验。 | 先试只读小改动评审，再以原生测试核对一条受支持合约。 |
| [CA 参考库](#plugin-1349267272-root) | 为Clean Architecture审查提供本地参考仓全文检索、基线清单、审查留账和观察面板。 | 建议先观察，补齐可核对的外部语料并验证过滤与健康状态后再做受控审查辅助；不能自动据基线放行项目。 |
| [Caliper](#plugin-1237259189-root) | 真实安装 Agent Skill，重复运行任务并分别评估激活、执行检查与有无 Skill 的差异。 | [Q03](../../plugins/edonadei--caliper/INSIGHT.md#research-q03)仅在独立环境对可信spec小试，先关闭user customizations并查实际工具清单。 |
| [CC Safety Net](#plugin-1122873619-root) | 为 DSH 工具调用添加执行前规则检查，并在执行后提示部分未纳入检查的工具。 | 保留原生审批，仅在隔离样例中验证覆盖，无法确认错误策略时继续人工复核。 |
| [CCPG One](#plugin-1340583919-dsh-plugins-dsh-ccpg-one) | 以单包安装 Workflow One 的 DSH 插件组合与可选集成。 | 先按 [Q04](../../plugins/chumingjun--dsh-harness-one--dsh-plugins-dsh-ccpg-one/INSIGHT.md#research-q04) 的小范围和停止条件试用；在 [Q03](../../plugins/chumingjun--dsh-harness-one--dsh-plugins-dsh-ccpg-one/INSIGHT.md#research-q03) 的数据/权限/恢复边界无法核实前，不扩大部署。 |
| [Cetus](#plugin-1281865940-root) | 在一个桌面客户端中管理多个 Agent CLI 的会话，包括通过 ACP 接入 DSH。 | [Q03](../../plugins/drewnekota--cetus/INSIGHT.md#research-q03) 用临时 home 验证。 |
| [CI Diet](#plugin-1426954291-root) | 发现GitHub Actions资源浪费，生成可审阅的局部工作流计划，提供DSH工具、批准恢复及样本比较。 | 先用可恢复仓库离线scan并人工复核一个候选，历史、写入与测量逐段启用；质量/净资源不改善就停止该规则，冲突保留后续编辑再合并。 |
| [Cleverer DSH](#plugin-1335156872-root) | 用 DSH 宿主事件收集重复失败，合并提醒并提供独立记忆工具。 | [Q03](../../plugins/classicoke--cleverer-dsh/INSIGHT.md#research-q03) 比较合法短时失败与重复失败的恢复表现 |
| [CloudBase AI Toolkit](#plugin-988892963-root) | 通过 MCP 和 Skill 将 CloudBase 开发与资源管理接入 Agent。 | [Q04](../../plugins/tencentcloudbase--cloudbase-ai-toolkit/INSIGHT.md#research-q04) 先用隔离、最小权限环境核查；生产写入须明确授权。 |
| [CloudBase DSH Plugin](#plugin-988892963-dsh-plugin) | 将 CloudBase MCP 工具与结果面板接入 DSH。 | 隔离环境先只读，写操作核对环境与审批；超时查云端再决定。 |
| [Clutch DSH Worktree](#plugin-1339297063-packages-clutch-dsh-worktree) | 在 DSH 工作区内浏览 Git 工作树与会话，为目标工作树创建并派发原生会话，将归档、清理和退出管理分开。 | [Q04](../../plugins/cerbur--clutch-dsh--packages-clutch-dsh-worktree/INSIGHT.md#research-q04) 使用临时仓库验证两条分支的原生会话各自绑定到对应工作树。 |
| [Cocode](#plugin-1334020974-root) | 将 DeepSeek Harness 组装为桌面和终端开发环境，通过 Supervisor 共享宿主。 | [Q04](../../plugins/cocode-agency--cocode/INSIGHT.md#research-q04) 先用独立 home 验证两端切换。 |
| [Code RAG 索引面板](#plugin-1347752454-plugins-dsh-code-rag-index-panel) | 在DSH会话显示Code RAG索引状态与进度，并提供索引操作、设置和诊断卡片。 | 建议已有本机code-rag基础设施且能核对目标根的开发者试用；普通搜索需求先比较现有工具，setup和重建须按实际写入与算力操作处理。 |
| [Code2KB for DSH](#plugin-1421737484-root) | 在 DSH 注册代码知识提取工作流，提供独立审核与发布校验。 | [Q03](../../plugins/ethereal-space-one--code2kb-agent-toolkit/INSIGHT.md#research-q03) 检查草稿、来源和发布清单后决定 |
| [CodeArts Auth](#plugin-1404181894-root) | 插件注册 DSH Host 模型适配，并以 Jet Hub Web 设置经 connection 管理目录。 | 有获准模型服务的用户可先核对合成目录。 |
| [Codex Switch](#plugin-1269132133-root) | 独立macOS配置工具，切换Codex供应商、桥接Responses与Chat并管理本地代理。 | [Q04](../../plugins/kuangre123--codex-switch/INSIGHT.md#research-q04) 独立副本先核历史和退出，不在生产历史直接试。 |
| [Codex Taskboard](#plugin-1311108439-root) | 提供可在浏览器或 Codex 中使用的本地优先任务看板，并让界面和 taskctl 共用 HTTP API。 | 先在 loopback 的独立项目试两方交接，用小任务验证只一次认领、可查看评论、显式确认后完结。 |
| [codex-guard](#plugin-1340906871-root) | 为 DSH 注册本地 Git 差异扫描工具，仓库同时提供独立 PR 检查。 | [Q03](../../plugins/akimiya-z--codex-guard/INSIGHT.md#research-q03) 用测试仓库对照本地报告与 PR 检查。 |
| [Coding Tools MCP](#plugin-1245329241-root) | 通过 MCP 提供工作区文件、补丁、命令和 Git 编码工具。 | 在隔离环境用可丢弃仓库验证补丁和权限；不可信工作缺额外沙箱时停止。 |
| [CodingNS for DeepSeek Harness](#plugin-1386538234-root) | 在 DSH 中整合外部编程 Agent、项目工具、智能助理和按需远程访问。 | 在独立profile只选一个已登录的外部Agent，先用可丢弃项目检查正确cwd、线程续接、审批允许与拒绝、提问取消及停止结果，再考虑生产任务。 |
| [Comi Pet](#plugin-1359009818-root) | 独立桌宠可跟随编码助手的工作和审批状态，并在桌面与 DSH 界面内切换显示。 | [Q04](../../plugins/ivenkoolab--desktop-pet/INSIGHT.md#research-q04) 先在可退出的本机 profile 试三种状态。 |
| [Context Doctor](#plugin-1332210938-root) | 只读扫描 DSH 指令、技能目录与工具信息，估算上下文成本并给出重复和冲突线索。 | 仅在受控本机profile用非敏感已知样本做来源诊断，核对cwd和scope；需要定位再取developer。 |
| [cosyncing](#plugin-1327124384-root) | 通过自托管 broker 查看和控制 CLI 编码 Agent 会话，并跨自有设备同步 | 仅对确切DSH版本、可信设备与非敏感项目做前台live交接。 |
| [create-dsh-plugin](#plugin-1333152408-packages-create-dsh-plugin) | 生成五类 DSH 插件骨架并提供编译与配置检查的开发者命令行工具 | 建议观察，见 [Q04](../../plugins/whyihaveyou--dsh-suite--packages-create-dsh-plugin/INSIGHT.md#research-q04)。 |
| [Crossfire](#plugin-1399279897-root) | 在 DSH 对已定稿成果组织红队评审并由用户逐条裁决。 | 隔离副本先核实专家工具权限，用户逐条复核，异常转人工。 |
| [DeepSec](#plugin-1295322882-root) | 结合 Shield 代码审计、Spear 授权测试、CLI/TUI 与 IDE 接入的安全工具平台 | [Q04](../../plugins/unclecheng-li--deepsec/INSIGHT.md#research-q04) 仅在自有副本试用本地Shield并人工确认finding；不可读文件或覆盖不明时停止依赖零发现结论，回原扫描和人工审阅。 |
| [DeepSeek Flow](#plugin-1334460196-root) | 以Markdown文档和可审阅画布共同编辑工作流 | [Q04](../../plugins/kanghelyu--dsh-deepseek-flow/INSIGHT.md#research-q04) 隔离小流程并备份，检验双向同步和中断恢复。 |
| [DeepSeek Harness ACP](#plugin-1333224461-root) | 把 DSH Agent、会话和工具事件接入 ACP 编辑器，提供独立启动器与原生插件入口。 | 在一次性工作区逐次审批，先读后做可恢复修改，核对实际宿主、目录及 MCP；异常停进程检查副作用。 |
| [DeepSeek Harness CLI](#plugin-1333781342-root) | DeepSeek Harness 衍生终端客户端，提供交互、exec、会话恢复及平台包启动入口。 | 已有官方宿主的开发者当前保留原环境并观察。 |
| [DeepSeek Harness Desktop（xiincs）](#plugin-1333376987-root) | 用 Tauri 封装本地 DSH Web 服务，提供托盘常驻、文件面板、终端和确认后安装插件的入口。 | 只在独立HOME和副本项目试用，核对自动恢复变更与后台进程；出现非预期覆盖或移除就回到原工具与备份。 |
| [DeepSeek Harness Desktop（社区版）](#plugin-1333486649-root) | 集成官方 DSH Runtime 和 Web UI 的社区桌面客户端，提供窗口、插件及桌面操作入口。 | [Q04](../../plugins/ningbainb--deepseek-harness-desktop/INSIGHT.md#research-q04) 仅建议能核对发行来源和权限的开发者用独立profile及非关键目录探索，先确认启动、完整输出和重启保留结果；权限或恢复不清立即停止，回到官方Web。 |
| [DeepSeek Harness for VS Code](#plugin-1333429325-root) | 在 VS Code 提供基于内置 Harness 运行时的原生工作台与会话入口。 | [Q04](../../plugins/skymecode--deepseek-harness-for-vscode/INSIGHT.md#research-q04) 先验证对应平台包并保留旧历史。 |
| [DeepSeek Harness for VS Code](#plugin-1333721673-root) | VS Code 客户端扩展，内嵌 DSH 网页并桥接工作区、剪贴板和可选 Copilot 模型请求。 | 观察。 |
| [DeepSeek Harness Game Studios](#plugin-1414585141-root) | 为 DSH 中的原创游戏原型提供从简报、试玩、调优到可分享构建的项目工作流。 | [Q04](../../plugins/hyclub--deepseek-harness-game-studios/INSIGHT.md#research-q04) 用自有原型比对构建与真实试玩完成率。 |
| [DeepSeek Harness Remote](#plugin-1334325657-root) | 从桌面或移动客户端继续查看原机上的开发会话，支持共享模型和按操作标识查询上传回执。 | 限受控主机与非敏感项目先试。 |
| [DeepSeek Harness Tauri Desktop](#plugin-1333718792-root) | 提供 DSH 桌面界面、内核与运行时管理和数据迁移。 | 先在独立测试账户用不含敏感资料的档案核对真实启动、插件加载和一次会话读取。 |
| [DeepSeek Reasonix](#plugin-1216785679-root) | 独立多前端编码Agent，通过模型工具循环改文件/验证；另有DSH ACP配置包。 | [Q05](../../plugins/esengine--deepseek-reasonix/INSIGHT.md#research-q05)低权副本/人类普通输入小改并人工验；外部caller/来源未核不启自动委派，状态不明回IDE/VCS。 |
| [DeepSeekGUI](#plugin-1337578630-root) | 基于 DSH 的本地桌面工作台，组合项目会话、Git、记忆、浏览器及数据管理。 | 在项目副本和独立托管 Home 先读文件再小改动，核对实际模型、审批与 diff；迁移保留旧副本，异常回到原 DSH。 |
| [DeepSpider](#plugin-1142234916-root) | 基于 DSH 的浏览器分析工作台，组织请求证据、Cookie 独立生成、验证与 Solver 交付。 | [Q04](../../plugins/ma-pony--deepspider/INSIGHT.md#research-q04) 当前观察；在隔离环境先验证自有页面，权限、语义验收或独立重跑不清楚时停止。 |
| [DeepTide](#plugin-1230068255-root) | 提供 DeepTide 编码客户端入口、Zero CLI 命令别名、Rust实现与 Apple Silicon 本地推理引导。 | 建议先观察并固定单一形态和上游版本；本地profile不满足或自测失败时不继续切配置，保留原客户端/云API作为退路。 |
| [Déjà Vu](#plugin-1300173275-root) | 为编码助手索引本机会话历史，并提供跨会话检索与召回。 | [Q04](../../plugins/vshulcz--deja-vu/INSIGHT.md#research-q04) 使用隔离历史先查一条已知错误并核原文；若权限、数据去向或索引状态不清，停止自动使用并回查日志。 |
| [Desktop CC GUI](#plugin-1148960257-root) | 通过桌面引擎接入 DSH 工作区和原生会话。 | 用样例核对会话与宿主归属。 |
| [Desktop MCP](#plugin-1415350725-plugin) | DSH 子包将 Windows 桌面 MCP 配置成 profile 可管理的本机服务。 | 仅对离线合成窗口做观察对照，结果未核实前保留人工检查。 |
| [Devin ACP](#plugin-1448247951-dsh-llm-devin-acp) | 把 Devin 接入 DSH 模型菜单，支持本地 ACP 与代理请求两种引擎。 | 继续观察。 |
| [dock-base](#plugin-1340492184-root) | 为DSH web提供统一布局、视图实例、命令和设置注册服务，供功能插件按需组合。 | 有多视图组合需求可试用，先核对上下文与异步关闭；逐个研究功能插件而非默认全装。 |
| [dock-editor](#plugin-1340492335-root) | 为 dock 文件域增加同工作台的文本查看、编辑、保存与关闭提醒。 | 可对非关键小文本进行受控试用，保存后回读目标并留版本库或备份；对并发编辑和重要配置沿用有冲突检测的工具。 |
| [dock-git](#plugin-1340492447-root) | 在 DSH Dock 中查看 Git 提交图与差异，并对会话仓库执行暂存、提交、分支和远端操作。 | 建议观察，先在隔离仓库核对钩子策略、破坏操作确认和远端失败恢复；团队质量门禁另作明确安排。 |
| [Dockyard DSH](#plugin-1335490343-root) | 以原生provider适配和账户池在DSH管理登录、模型目录、额度与多Key请求切换。 | [Q04](../../plugins/aitabby--dockyard-dsh/INSIGHT.md#research-q04) 独立进程先核全局补丁恢复再接测试账号。 |
| [DoYourWeb](#plugin-1417162408-root) | 在 DSH 对话引用浏览器标签、添加页面标注，并通过连接器或桌面驱动操作应用。 | [Q04](../../plugins/sheepofsheep--dsh-doyourweb/INSIGHT.md#research-q04) 只建议隔离浏览器做单标签读取，不用常用账号或上传任务作为初试。 |
| [DSH Agency Agents](#plugin-1334939514-root) | 在 DSH 召唤专业角色或专家团，按模型路线分派并汇总成员意见。 | [Q04](../../plugins/michengai--dsh-agency-agents/INSIGHT.md#research-q04) 建议先试两项小型公开材料评审。 |
| [DSH Agent Compare](#plugin-1442340074-root) | 对同一任务生成多份候选，支持盲选、揭晓及文件交接。 | 先比较两版并核对完整改动。 |
| [DSH Agent Inbox](#plugin-1333486649-packages-dsh-agent-inbox) | 在社区桌面版集中查看跨会话审批和工作区 Git 变更，并返回原会话。 | 先把面板用于定位，回到原会话核对完整参数后再决定。 |
| [DSH Agent Studio](#plugin-1376053947-root) | 在 DeepSeek Harness 中配置 Agent 的提示词、工具、技能、子代理和模型，并提供按角色委派。 | [Q04](../../plugins/thissensen--dsh-agent-studio/INSIGHT.md#research-q04) 使用独立宿主进程，记录启用前的实际 PTC 预算。 |
| [DSH Agent Team](#plugin-1343951443-root) | 以持久成员、任务账本和验收角色组织多Agent协作 | [Q04](../../plugins/contexera--dsh-agent-team/INSIGHT.md#research-q04) 无凭据测试repo观察，外部发布仍人工控制。 |
| [DSH Agent Team GUI](#plugin-1334766747-root) | 为 DSH Web 保存可复用多模型团队，编排任务依赖、查看运行记录并汇总供应商报告的 Token 用量。 | 先在匹配宿主的空白项目，用一个模型与有限成员验证完整交付，给成员明确且不重叠的文件范围；逐次核对产物、测试和计量覆盖。 |
| [DSH Agent Teams](#plugin-1332073142-root) | 在一个 DSH 会话中组织多个成员，分配任务并协调评审。 | [Q03](../../plugins/nanmicoder--dsh-agent-teams/INSIGHT.md#research-q03) 用可独立核验的模块做对照，队长按产物验收，协调耗时过长就切回串行。 |
| [DSH AGY Link](#plugin-1339101586-root) | 将已有 AGY CLI 接入 DSH 模型入口，管理会话交接和模型配额显示。 | [Q05](../../plugins/amlyczz--dsh-agy-link/INSIGHT.md#research-q05) 继续观察并保留独立 CLI。 |
| [DSH AionUi Panel](#plugin-1335248751-packages-dsh-aionui-panel) | 在 DSH Web 内提供工作区文件树、预览、编辑和 Git 变更面板。 | 先在临时工作区只读试用，若有路径误选或写入风险，返回原 IDE，见 [Q03](../../plugins/damonkoy--dsh-web-ui--packages-dsh-aionui-panel/INSIGHT.md#research-q03)。 |
| [DSH Android](#plugin-1341805689-root) | 通过 adb 在 DSH 会话内构建运行 Android 应用、查看设备画面并操作与调试。 | [Q05](../../plugins/zseven-w--dsh-android/INSIGHT.md#research-q05) 本地可信Host/可丢弃AVD/显式serial，核真实业务状态；未知先停并回adb/Studio/快照。 |
| [DSH Annotation](#plugin-1330089831-root) | 在 DSH 选中文字批注并随消息发送，以编号关联回复。 | [Q04](../../plugins/omdsh-dev--dsh-annotation/INSIGHT.md#research-q04) 先测试输入法与合成数据。 |
| [DSH Auto Continue](#plugin-1333738786-root) | 在 DSH 会话中对可恢复中断发出受条件限制的继续消息，并提供按会话设定的循环和恢复模式。 | 只观察隔离的只读会话。 |
| [DSH Auto Memory](#plugin-1333928744-root) | 给 DSH 会话提供工作区和用户级记忆、上下文注入、事实保护、检索及后台归并。 | 先观察合成事实与设备侧的隔离状态，核对被送出的段落和实际接收文本。 |
| [DSH Auto Memory](#plugin-1381430202-root) | 为 DSH 保存并召回项目记忆，提供事件时间线、检索与自动固化。 | 按四类样本对照，核对每个条目与原文后再纳入真实事件。 |
| [DSH Automation](#plugin-1335813480-root) | 在独立 DSH 会话中按计划执行和管理重复编码任务。 | [Q04](../../plugins/michengai--dsh-automation/INSIGHT.md#research-q04) 仅用低风险隔离任务核对结果，出现无法解释的状态时暂停并退回手工。 |
| [DSH Bash Terminal](#plugin-1333336629-root) | 为 Windows 上的 DSH 提供可选的一次性终端命令和持久交互会话。 | [Q03](../../plugins/maxeaglet--dsh-bash-terminal/INSIGHT.md#research-q03) 仅在授权测试环境观察。 |
| [DSH Baton Host](#plugin-1424249299-host) | 接收授权外端向 DSH 的任务交接，返回受理、等待和仍在运行的信息。 | [Q03](../../plugins/jialaoliu--dsh-baton--host/INSIGHT.md#research-q03) 单项可测试任务先观察。 |
| [DSH Better Reasoning Effort](#plugin-1339889879-root) | 在DSH模型卡编辑第三方模型推理档位、输入模态和请求头，提供自动适配与Composer滑块。 | 能核查配置与请求的网页用户可在副本profile对单个已知模型试用，先验证auto开关路由可读、备份原字段、核对按钮信号及降级取消/离卡行为、重开卡确认最终字段并用最小请求验wire。 |
| [DSH Better Sidebar](#plugin-1326893710-root) | 为 DeepSeek Harness 提供会话侧栏和底部工作台，集中查看文件、Git 变更、任务与侧聊，并支持插件扩展标签与预览。 | 先在隔离的低权限 DSH profile 中做两个同名文件的只读定位，再检查侧聊草稿和关闭增强时间线后的回退；任何路径或授权无法确认时从原生 DSH 或编辑器继续。 |
| [DSH Better Sidebar N23](#plugin-1352600211-root) | 为DSH提供文件编辑预览、真实终端、Git、浏览器与可扩展双面板工作台。 | 建议先观察发布源与运行产物同步、宿主范围；如自行评估，只在备份的小仓库试验文件/Git/PTY，不用它承担工作区隔离。 |
| [DSH Bot · 模型路由](#plugin-1353534254-root) | 在 DSH 规划模型路线、分派 Bot 任务并追踪执行状态，提供预算检查与回执记录。 | 先看规划与估价，用非敏任务在人工流程中对照验收；遇到不清晰的权限、费用或回执时暂停派发。 |
| [DSH Browser](#plugin-1333702274-root) | 为 DeepSeek Harness 提供浏览器运行时、网页观察和交互工具。 | [Q04](../../plugins/anweat--dsh-browser/INSIGHT.md#research-q04) 先检查无敏感数据的隔离页面。 |
| [DSH CCGUI](#plugin-1450265973-root) | 在 DeepSeek Harness 会话中接入使用 ACP 的 Agent CLI，展示其工具调用、审批请求和工作区改动。 | [Q04](../../plugins/zhukunpenglinyutong--dsh-ccgui/INSIGHT.md#research-q04) 先观察单代理对照，在退出后核对工作目录和进程。 |
| [DSH CDX Plus](#plugin-1454598880-packages-suite) | 为 DSH 集成选中引用、侧边对话、Git 工作树和代码审查等功能，并在当前 profile 中管理子插件。 | [Q04](../../plugins/asuta--dsh-cdx-plus--packages-suite/INSIGHT.md#research-q04) 建议先用独立 profile 对无敏感信息的测试会话核对引用与侧边联动。 |
| [DSH Chat Import](#plugin-1333200468-root) | 把其他编程 Agent 的转录导入 DSH，并提供格式预览、面板发现和重导状态。 | 先用单项独立会话看预览与实际结果，再决定是否扩大。 |
| [DSH ChatGPT Bridge](#plugin-1334114196-root) | 通过 MCP 连接外部客户端与本地 DeepSeek Harness 会话，提供控制与顾问模式。 | [Q04](../../plugins/jiezeng2004-design--dsh-chatgpt-bridge/INSIGHT.md#research-q04) 先在自有隔离部署验证最小连接与退出。 |
| [DSH Chrome Use](#plugin-1436488446-root) | 在 DSH 中操作 Chrome 标签页，支持页面截图和本地保存。 | 仅用公开测试页先验证本地截图，再核对内联结果，最后清理测试副本。 |
| [DSH Claude](#plugin-1334950820-root) | 将已授权的本地 Claude Code 运行时接入 DSH 会话与反馈界面。 | [Q03](../../plugins/norman-else--dsh-claude/INSIGHT.md#research-q03) 固定任务按测试与工作区验收 |
| [DSH Claude Preset](#plugin-1466591246-root) | 在 DeepSeek Harness 中提供 Claude Code 风格的 Agent 预设、规划引导与会话压缩。 | 先用隔离 profile 对照标准预设，复核批准结果、可用工具和实际摘要。 |
| [DSH Claude Style](#plugin-1377512288-root) | 为 DeepSeek Harness Web 提供对话主题、长会话折叠、会话控件与用量显示。 | 在安全长会话副本只读比较一次最终答定位与回看。 |
| [DSH CLIWorker Now](#plugin-1407409202-root) | 在 DSH 中派遣外部 AI CLI，查看 Worker 会话、状态和结果。 | 只在复制的 profile 用一个确定只读的外部 CLI 观察任务，按权限回执、实际进程及文件验证，见 [Q04](../../plugins/superwheel--dsh-cliworker-now/INSIGHT.md#research-q04)。 |
| [DSH CodeArts Connect](#plugin-1397289333-root) | 在 DSH 装配 CodeArts 模型适配器、模型目录和本机状态界面。 | 选一个官方允许的模型做单账号试点，复查官方用量并保持退出路径。 |
| [DSH CodeGraph](#plugin-1338199349-root) | DSH Host 通过子进程接入本地 CodeGraph 索引，并可按会话工作区取图谱上下文。 | 经常处理多模块工程的维护者可先核合成调用链。 |
| [DSH Codegraph Bundle](#plugin-1336767699-packages-bundle) | 装配代码图索引、查询及 DSH 工具，用于定位声明、调用与影响范围。 | [Q03](../../plugins/cc19990113--dsh-plugin-codegraph--packages-bundle/INSIGHT.md#research-q03) 比对同一公开项目的一组定位任务 |
| [DSH Codex Taskboard](#plugin-1311108439-integrations-deepseek-harness) | 在 DSH 侧栏打开正在运行的 Codex Taskboard 面板。 | 检查同一任务和服务重启再考虑保留侧栏；独立看板继续可用。 |
| [DSH Codex 模型适配器](#plugin-1333729444-root) | 为 DeepSeek Harness 注册 Codex 模型提供者，连接已有模型配置并将流式响应转换为宿主事件。 | 先用模拟环境校对注册、工具回合和退出。 |
| [DSH Coding Subscription OAuth](#plugin-1335737224-root) | 为 DeepSeek Harness 注册编程订阅模型入口及可选能力设置。 | [Q04](../../plugins/lninghaha--dsh-coding-subscription-oauth/INSIGHT.md#research-q04) 在确认供应商明确许可前只看机理；实际模型和费用无法核对时使用官方客户端。 |
| [DSH Computer Use](#plugin-1334089233-root) | 让 DSH 通过语义文本和快照引用观察、操作 Chromium 或 macOS 桌面窗口。 | 继续观察。 |
| [DSH Computer Use](#plugin-1401334465-root) | 在 Windows 的独立测试桌面提供授权的界面观察、控制及人工接管。 | [Q03](../../plugins/copylee711--dsh-computer-use/INSIGHT.md#research-q03) 独立可逆 GUI 测试先观察。 |
| [DSH Computer Use Win](#plugin-1336280167-root) | 为 DeepSeek Harness 提供 Windows 桌面和浏览器的观察、输入、截图与 OCR 支持。 | 在专用合成目标里验证一次观察、输入和回读。 |
| [DSH Connect Doubao](#plugin-1411361485-root) | 将外部模型候选与倍率、额度、统计配置接进 DSH。 | 只做离线验证，使用真实服务前需确认授权与数据处理条件。 |
| [DSH Connect Trae](#plugin-1349635927-root) | 把本机已授权的 Trae 模型接入 DSH，并显示模型目录与用量信息。 | 仅用一个已有授权的账号验证并保留原入口。 |
| [DSH Continual Harness](#plugin-1337120763-root) | 将 DSH 会话轨迹整理为可回滚的提示、记忆和技能条目，按相关性投影到模型上下文，并提供配对评估。 | [Q04](../../plugins/jasen215--dsh-continual-harness/INSIGHT.md#research-q04) 先将单条经验放在隔离会话，回读状态、生成文件以及实际结果。 |
| [DSH Custom Tool](#plugin-1333068379-root) | 为经审查的自有函数提供 DSH 注册、工作区保存与受控执行。 | [Q03](../../plugins/omdsh-dev--dsh-custom-tool/INSIGHT.md#research-q03) 对照一个无副作用任务和卸载 |
| [DSH DeepSeek Chat](#plugin-1411190520-root) | Cordis Host 注册 Typert 协议，DSH Web 客户端登记模式、内容面板与 Desktop Browser 外壳。 | 反复切换原面板和网页资料的用户可用隔离环境测试合成页面。 |
| [DSH Ego Browser](#plugin-1326394141-root) | 在 DSH 会话中操作本机浏览器，查看页面结构、实时画面并进行人工接管。 | 使用本机专用测试 profile 和自有页面核对观察窗、标签归属以及结果断言。 |
| [DSH Engram](#plugin-1353296006-root) | 为 DSH 提供项目和用户记忆、可选后台摄取以及分会话的检索证据核对。 | 先明确关闭后台摄取，隔离无敏资料并核对实际路由。 |
| [DSH File Review](#plugin-1333846315-root) | 把 DSH Agent 产生的文件改动放进 Web 审查面板，支持行级反馈及符合条件的撤销或重应用。 | [Q04](../../plugins/left0ver--dsh-file-review/INSIGHT.md#research-q04) 先用临时仓库和一处 UTF-8 改动验证行级反馈。 |
| [DSH Flash Presets](#plugin-1381931473-root) | 为 DeepSeek Harness 提供 Flash 精简预设、分阶段计划、常驻 PTC 调整和 Windows Bash 工具。 | 用独立 profile 跑原生 PTC 与一套精简预设。 |
| [DSH Flowglass](#plugin-1334330745-root) | 在 DSH 侧栏复盘会话事件并对照并发分支，保留草稿与实际发送区别。 | [Q03](../../plugins/iwctwbh--dsh-flowglass/INSIGHT.md#research-q03) 先观察已有会话回放，再审核并发采用。 |
| [DSH Focus Chat](#plugin-1330188742-root) | 在 DSH Web 对话中提供聚焦读法，把相邻工具运行合并为可展开的过程摘要。 | 新用户优先核对宿主的内置详略设置。 |
| [DSH for VS Code](#plugin-1335024457-root) | 在 VS Code 侧栏嵌入 DSH Web，管理自启与外部服务，提供本机认证代理和配套文件桥。 | [Q04](../../plugins/fengze233--dsh-vscode/INSIGHT.md#research-q04) 先用专用 profile 比较桥关闭和打开，再检查目录变化及登录。 |
| [DSH Git Bash Shell](#plugin-1343674616-root) | 为 Windows DSH 会话提供 Git Bash、MSYS 路径转换、原生程序调用及可选预设。 | 在独立 Windows profile 保持默认实验门禁，先核对受限命令未启动。 |
| [DSH Git Graph](#plugin-1331636953-packages-dsh-git-graph) | 在 DSH Web 中展示 Git 分支与提交图，并提供工作树管理入口。 | [Q05](../../plugins/zhu1090093659--dsh-web--packages-dsh-git-graph/INSIGHT.md#research-q05) 建议先在独立测试仓库只读观察，写操作前保留工作并核对目标；状态不明时停止并使用 Git 回读。 |
| [DSH Git Graph](#plugin-1335248751-packages-dsh-git-graph) | 在 DSH Web 对话中展示 Git 分支及提交图，并支持切换和新建分支。 | 先查分支与图，切换只用可丢弃仓库。 |
| [DSH Git Panel](#plugin-1385903666-root) | 在 DSH 审阅仓库变化与操作回执。 | 需要在 DSH 核多个 Git 变化的维护者，可先对照只读状态。 |
| [DSH Git Worktree 会话目标](#plugin-1334876142-root) | 为 DSH 会话提供独立 Git 目标状态和审阅连接。 | 需要核多个会话 Git 根的维护者，可在已有临时工作区先试只读查看。 |
| [DSH Graph Host](#plugin-1342087639-dsh-graph-host) | 在 DSH 中管理目标图、验收条件与执行状态，并在会话内提供看板。 | [Q03](../../plugins/miuzel--dsh-graph--dsh-graph-host/INSIGHT.md#research-q03) 以当前工作区和主管身份为判据，试用仅覆盖合成目标及可解释的控制回执。 |
| [DSH Graphlint](#plugin-1285824983-integrations-dsh) | 为DSH提供graphlint依赖图查询、索引构建、配置工具和使用Skill。 | 已有graphlint使用经验且愿意逐项核对告警的开发者可先在分支试用。 |
| [DSH Harness Switch](#plugin-1414577411-root) | 在DSH原生会话中绑定模型与harness，嵌入固定Kimi Code执行核心并桥接审批与历史。 | 熟悉Kimi和DSH的开发者可在单进程隔离profile及副本工作区试用；出现pending未知结果先查日志与文件，不自动重试，要求无损迁移或完整计费者暂缓。 |
| [DSH Headroom](#plugin-1335986016-root) | 在工具输出进入 DSH 会话前压缩较长文本，并通过标记支持按需检索保存的原文。 | [Q04](../../plugins/giter00--dsh-headroom/INSIGHT.md#research-q04) 先用非敏感日志对照，确保全文仍有独立副本，回查失败或影响任务后停用。 |
| [DSH Hub](#plugin-1336020747-root) | 在 DSH Web 设置内查询社区插件目录，并把候选的安装请求发送到当前 DSH 会话。 | [Q04](../../plugins/dsh-hub-managers--dsh-hub-plugin/INSIGHT.md#research-q04) 先浏览并核当前会话和固定候选；来源不清、界面状态与实际结果不一致时，保留原生检查办法。 |
| [DSH IDE Git](#plugin-1369193804-root) | 在 DeepSeek Harness 侧栏查看仓库、分支、提交与变更，执行 Git 操作，并可生成提交说明。 | [Q04](../../plugins/kannakuron--dsh-ide-git/INSIGHT.md#research-q04) 先在非关键仓库用只读结果对账，有版本与权限确认后再决定是否用写功能。 |
| [DSH Integration Settings](#plugin-1429103083-root) | 为 DSH 设置增加 MCP JSON 导入、网关配置及模型清单和思考档位的预览同步。 | 有可信固定产物、熟悉 profile 且能逐文件恢复的管理员，可以先在隔离副本手动试一组 MCP 或单网关配置，保持定时关闭。 |
| [DSH iOS](#plugin-1339882322-root) | 在 macOS/Xcode 侧为 DSH 提供模拟器与 USB 测试 iPhone 的构建、观察和输入工具，并在会话中显示可交互实时画面。 | 自有小App模拟器先测，真机独立授权/签名/恢复，失败核状态，见 [Q03](../../plugins/zseven-w--dsh-ios/INSIGHT.md#research-q03)。 |
| [DSH Kanban](#plugin-1340294768-root) | 在 DeepSeek Harness 中提供看板和工作流阶段、任务成果及人工审阅。 | [Q04](../../plugins/alpacachen--dsh-kanban/INSIGHT.md#research-q04) 限虚构两阶段试用，要求核实实际用户与附件。 |
| [DSH Leader Agent](#plugin-1430878890-root) | 在 DSH 项目中使用 Leader、Worker 会话和任务卡片进行派工、查看进度与接收回报。 | 从两个独立的只读文档任务练习。 |
| [DSH Lighthouse](#plugin-1422364992-root) | 汇总作品的本地、GitHub、市场与 npm 状态，并生成观察面板和报告。 | [Q05](../../plugins/7gzgn--dsh-lighthouse/INSIGHT.md#research-q05) 建议先观察并在隔离公开名册下核对接口、数据及文件恢复；监听范围或来源不明时回到官方页面。 |
| [DSH Live Stats](#plugin-1335248751-packages-dsh-live-stats) | 为 DSH Web 提供流式输入输出用量估计和生成速度显示。 | 用中文、代码和一个故障回合作隔离对照，观察实时速率与实际时间。 |
| [DSH Local AI](#plugin-1336545880-root) | 把 Ollama 等本机模型接入 DSH，提供模型查看与可选的自动路由。 | [Q03](../../plugins/perrylink--dsh-local-ai/INSIGHT.md#research-q03) 先核本机状态，再用公开任务比较真实出口。 |
| [DSH Locus Bridge](#plugin-1452070941-root) | 从 DSH 连接本机 Unity 编辑器，查询项目和资产并支持受控编辑。 | [Q04](../../plugins/kide-lee--dsh-locus-bridge/INSIGHT.md#research-q04) 先以隔离的小型任务核对行为和退出条件。 |
| [DSH LSP Actions](#plugin-1333526401-root) | 在 DSH 中调用语言服务器诊断、补全、格式化和符号重命名等操作。 | [Q04](../../plugins/perrylink--dsh-lsp-actions/INSIGHT.md#research-q04) 先试只读诊断，待验明服务器与文件范围后再单独评估写操作。 |
| [DSH Market](#plugin-1333317835-root) | 提供 DSH 插件、技能和整合包的市场浏览、搜索及宿主侧安装管理。 | [Q03](../../plugins/2bingling--dsh-market/INSIGHT.md#research-q03) 先比较候选，待来源和授权边界明确再在独立 profile 验证。 |
| [DSH MCP Apps Host](#plugin-1340857382-root) | 把支持 MCP Apps 的工具结果显示为 DSH 对话内交互卡片，并在卡片与 MCP 服务间转发请求。 | [Q04](../../plugins/oriliz--dsh-mcp-apps-host/INSIGHT.md#research-q04) 建议保持观察，限定隔离环境中的可信只读服务。 |
| [DSH MCP Manager](#plugin-1334944307-root) | 在 DeepSeek Harness 设置中管理、启停和探测 MCP 服务器。 | 按 [Q04](../../plugins/js2hou--dsh-mcp-manager/INSIGHT.md#research-q04) 在独立 profile 只比较测试条目，保存、Loader 和真实任务三项都核对后再部署。 |
| [DSH Memoir](#plugin-1334359396-root) | 在 DSH 本地记录项目记忆，按需检索并为新会话注入预算内摘要。 | [Q04](../../plugins/qinling-melon-farmers--dsh-memoir/INSIGHT.md#research-q04) 先在隔离环境手工保存并验收一条记录，再独立评估自动蒸馏。 |
| [DSH Memory Palace](#plugin-1335700197-root) | 在 DeepSeek Harness 中维护跨会话的用户和工作区 Markdown 记忆，并整理每日会话日志。 | 从无敏感测试项目开始，用独立编辑器对照磁盘和新会话。 |
| [DSH Memory 灵枢](#plugin-1334211162-root) | 将 DSH 会话接入认知图，支持记忆写入、主动检索与自动召回。 | 先在独立数据根使用虚构项目事实，核对只读与写入权限、召回来源、窗口归属和退出。 |
| [DSH Mermaid 图表](#plugin-1343511865-root) | 在 DSH Web 加载 Mermaid 运行时和预览资源。 | 在 DSH 查看 Mermaid 的维护者可用一张流程图观察。 |
| [DSH Mobile](#plugin-1333842753-root) | 通过 Android 原生客户端连接 DeepSeek Harness，跟进会话、回答问题、审批命令并接收任务通知。 | [Q03](../../plugins/sorsama--deepseek-harness-mobile/INSIGHT.md#research-q03) 先以USB／可信测试网和非敏感任务确认后台通知、待办重放与错误提示，保留桌面核对。 |
| [DSH Model Fix](#plugin-1335658348-root) | 按本地设置和模型目录补充 DSH 提供方模型信息，并提供模型级恢复。 | 先观察自动写入与独立快照恢复。 |
| [DSH Model Fusion](#plugin-1390487251-root) | 把强模型规划审查与低价Sidekick实施组合成可验收任务 | [Q04](../../plugins/aa2246740--dsh-model-fusion/INSIGHT.md#research-q04) [Q04](../../plugins/aa2246740--dsh-model-fusion/INSIGHT.md#research-q04) 隔离小仓、明确保护测试、禁保活起步并设置账号外限；失败回单模型。 |
| [DSH Multi-Tenant Projects](#plugin-1335864613-root) | 为 DSH 增加项目、用户、工作区关联及会话视图，并提供管理入口。 | [Q04](../../plugins/king-bcolor--dsh-multi-tenant-projects/INSIGHT.md#research-q04) 先观察可信团队的合成项目。 |
| [DSH Multitask](#plugin-1408657362-root) | 用 DSH Agent 预设把协调与执行分工，支持不同工具面的子代理。 | [Q04](../../plugins/senguk520--dsh-multitask/INSIGHT.md#research-q04) 先验证隔离仓库中的只读样本和权限，再考虑并行执行任务。 |
| [DSH NTR](#plugin-1367998877-root) | 把已批准的外部 ACP 代理接到 DSH 的对话与权限界面。 | 先观察已批准外部代理及人工授权。 |
| [DSH Oh My Claude](#plugin-1366664192-root) | 把 Claude Code 任务接到 DSH，同时保留宿主审批与会话修复线索。 | 维护合规 Claude Code 环境的 DSH 用户可先观察一个只读任务。 |
| [DSH OpenBitFun](#plugin-1147866277-extensions-dsh-openbitfun) | 通过工具将 DSH 请求转交本机 OpenBitFun SDK Host。 | [Q03](../../plugins/openbitfun--openbitfun--extensions-dsh-openbitfun/INSIGHT.md#research-q03) 保留人工交接，先取得初始化成功和取消终态证据再考虑接入。 |
| [DSH Orchestrator2](#plugin-1409845351-plugins-dsh-orchestrator2) | 提供自动开发调度预设，以任务包组织设计、开发、审查、预算与人工验收。 | 建议先观察并核对派工回执与角色参数，再做隔离任务包验收。 |
| [DSH Ouroboros](#plugin-1133901637-integrations-dsh-plugin) | 将 Ouroboros 的需求访谈、规格生成和评估工具接入 DSH。 | [Q03](../../plugins/q00--ouroboros--integrations-dsh-plugin/INSIGHT.md#research-q03) 先拿一条可人工判定的需求做对照，不允许转交模型凭据时保留人工访谈。 |
| [DSH PermGate](#plugin-1335100366-root) | 为 DeepSeek Harness 提供按会话和工具类别配置的自定义权限审查。 | [Q04](../../plugins/mrweicodes--dsh-permgate/INSIGHT.md#research-q04) 限定在可逆的本机测试，先保持人工判断和原生回退。 |
| [DSH Pi TUI](#plugin-1334315996-root) | 在终端使用 DeepSeek Harness 会话，区分直接运行与独立客户端退出。 | 先在独立测试工作区使用现有会话验证继续并按需退出。 |
| [DSH Pilot 浏览器检查](#plugin-1334990030-root) | 为 DSH 加入浏览器工具与受控检查回执。 | 负责自有页面的 DSH 维护者可用普通本地页试观察。 |
| [DSH Pipeline Kernel](#plugin-1335960835-root) | 将 DSH 角色工作流落入持久任务、人工门控、产物和巡检。 | [Q03](../../plugins/not-big-dog--dsh-pipeline-kernel/INSIGHT.md#research-q03) 先试两角色和一个人工门控，逐单核对待路由状态。 |
| [DSH Plugin Template](#plugin-1333375150-root) | 展示带共享协议的宿主和客户端插件骨架 | [Q04](../../plugins/bugmaker2--dsh-plugin-template/INSIGHT.md#research-q04) 隔离 profile 检查合法、非法和卸载。 |
| [DSH Plugin Workshop](#plugin-1333779377-root) | 在 Web 中浏览插件、作包结构预检，并连接宿主安装和维护流程。 | 先观察预检和回退条件。 |
| [DSH Preset Studio](#plugin-1159838840-packages-studio) | 在侧栏编辑本地预设文件、注入、文档、技能和工具接线，并管理预设安装。 | 先用可信、无符号链接的单一预设备份目录，核对接线、磁盘内容、新会话行为和卸载状态；任一不一致就停止写入并用宿主管理器与编辑器恢复。 |
| [DSH Product Subagents](#plugin-1333417632-root) | 把已接入的外部产品执行路径挂到 DSH 子代理上。 | 维护已授权外部代理的 DSH 团队可试一个无敏感子任务。 |
| [DSH Provider Qoder](#plugin-1361080830-root) | 在 DSH 中接入 Qoder 订阅模型，并按配置路由网页搜索。 | 先只审阅授权及路由配置，查询目的地不明时停用并核对原设置。 |
| [DSH PUA](#plugin-1367503416-root) | 为 DSH 提供会话级排查与持续验证流程，以及完成、暂停和取消状态。 | 对照同一个可丢本地任务，关注独立结果与退出。 |
| [DSH Python Env](#plugin-1335843541-root) | 管理工作区Python虚拟环境，提供发现、创建、安装、卸载和删除工具。 | 可信代码仓库的开发者可在一次性工作区试用。 |
| [DSH RDD Goal Tree](#plugin-1222692871-dsh-rdd-goal-tree) | 在 DSH 会话中展示 goal-tree 状态并向规划者投递节点回调。 | [Q04](../../plugins/yaphethayate--coderdd--dsh-rdd-goal-tree/INSIGHT.md#research-q04) 先在隔离仓库核对视图、通知与 marker；不接受重复或权限风险时关闭 watcher 并人工核查账本。 |
| [DSH REA Integration](#plugin-1415732178-root) | 将授权使用的 REA 分析服务以 MCP 接到 DSH，并提供机器本地状态信息。 | [Q03](../../plugins/czcdr--dsh-plugin-rea/INSIGHT.md#research-q03) 只观察已授权的隔离环境。 |
| [DSH Reel](#plugin-1425268388-root) | Reel Studio 把扫描、分镜与渲染包装成 DSH 工具和任务面板，产物以本地输出路径交付。 | 重复做 DSH 更新预览的维护者可先用自有截图试做一张简单预览。 |
| [DSH Remote Web Gateway](#plugin-1336998102-root) | 通过远程入口和设备配对，从手机访问电脑上的 DSH Web。 | [Q04](../../plugins/summer1238--dsh-remote-web-gateway/INSIGHT.md#research-q04) 先在隔离环境验证允许和拒绝，异常就关闭远程入口。 |
| [DSH Remote Web UI（DamonKoy 分叉）](#plugin-1335248751-packages-dsh-remote-web-ui) | 在 DSH Web 侧栏生成手机配对码，在手机页面打开会话，并从本机界面检查同系列插件更新。 | [Q05](../../plugins/damonkoy--dsh-web-ui--packages-dsh-remote-web-ui/INSIGHT.md#research-q05) 建议先关注此方案。 |
| [DSH Reverse Skill](#plugin-1334214605-root) | 将上游逆向与安全研究技能目录递归注册进 DSH skills 服务的适配插件。 | 保持观察。 |
| [DSH Router Standard](#plugin-1334459444-root) | 以 Agent/Preset 和 Cordis 模块为软件任务分阶段展示、限制工具，并提供目录帮助、路由状态和交付证据清单检查。 | 先独立可回退小任务对照Standard，验FAIL/阶段分离及持久恢复，再扩大使用，见 [Q03](../../plugins/yjh051108--dsh-router-standard/INSIGHT.md#research-q03)。 |
| [DSH Schema 工具](#plugin-1327795364-packages-dsh-tool-schema) | 在 DSH 中校验 JSON Schema 子集、定位错误、解释约束并应用显式默认值。 | 先使用非敏感样例检查已知错误位置，再使用项目验证器确认生产规则。 |
| [DSH Semi UI Showcase](#plugin-1374007757-plugins-dsh-semi-ui-showcase-plugin) | 在 DSH Web 会话头提供共享 Semi Design 组件和宿主主题的交互总览。 | 组件维护者可以用指定 Web profile 做检查，记录主题偏好并在结束后恢复。 |
| [DSH Sentinel](#plugin-1333122965-root) | 在后台保存条件订阅，把观察到的状态变化积攒后投递给 DSH 会话。 | 保持观察，优先衡量内部会话完成通知。 |
| [DSH Session Messaging](#plugin-1443522944-root) | 在同一 DSH 实例的顶层会话间按 ID 发现、转发或新开会话，模型与界面可辨认消息来源。 | [Q05](../../plugins/tonyzdev--dsh-session-messaging/INSIGHT.md#research-q05) 给出同一工作区人工交接对照，分别记录收件、答复和批准等待。 |
| [DSH Session Superagent](#plugin-1441679698-root) | 用仓库事件和 Hub 规则唤醒 DSH 会话，并保留任务、投递与未路由状态。 | [Q04](../../plugins/mycf711--dsh-session-superagent/INSIGHT.md#research-q04) 先以隔离的小型任务核对行为和退出条件。 |
| [DSH Sidenote](#plugin-1339293057-root) | 在 DSH Web 划选批注、打开侧边会话并把选定问答带回主线。 | 在独立 profile 先做一次脱敏引文的局部评审，检查最后正文及引用后再扩大，见 [Q04](../../plugins/g-yixuan--dsh-sidenote/INSIGHT.md#research-q04)。 |
| [DSH Skill Explorer](#plugin-1331636953-packages-dsh-skill-explorer) | 在 DSH Web 浏览按来源分组的技能，并提供启停、创建、编辑、导入与移除入口。 | [Q04](../../plugins/zhu1090093659--dsh-web--packages-dsh-skill-explorer/INSIGHT.md#research-q04) 只在独立项目验证可恢复样例。 |
| [DSH Skill Hub](#plugin-1334303719-root) | 在 DSH 中浏览、筛查、安装、更新和恢复本地 Skill。 | [Q04](../../plugins/cheshireez--dsh-skill-hub/INSIGHT.md#research-q04) 只建议先用自控固定来源完成单个试验并核对文件。 |
| [DSH Skills Manager](#plugin-1334830521-root) | 在 DeepSeek Harness 中管理用户、项目和预设技能，支持仓库来源、标签、更新与回收。 | 只对已获授权的本地技能在隔离 Profile 试一次更新和恢复；实际 Agent 所见和文件记录对不上时先保全备份。 |
| [DSH Soul](#plugin-1431748006-root) | 为 DSH 维护按项目读取的本地会话记忆与原文索引，提供独立图压缩和可选演化。 | 在独立 profile 使用非敏感任务，仅开启默认记忆并核对项目边界。 |
| [DSH STM32 固件工具](#plugin-1429667106-root) | 把 STM32 设备信息、工程生成、配置修改、构建和硬件调试接入 DSH。 | 先对工程副本做配置和纯离线构建，核对最终报告再决定是否使用后续设备能力。 |
| [DSH Studio](#plugin-1450958419-root) | 用看板管理角色任务，按前置状态和负责人分发给会话。 | 先测试依赖与独立任务混排。 |
| [DSH Subagent](#plugin-1425006726-root) | 将本机外部 CLI 注册为 DSH 子代理后端，支持调度、进度及模型回退。 | [Q04](../../plugins/1373700184--dsh-subagent/INSIGHT.md#research-q04) 先检查后端权限、工作目录与费用；不能接受默认绕过审批时不要启动相应后端。 |
| [DSH Submodel](#plugin-1439981016-root) | 给 DSH 官方子代理加模型选择与受限故障转接。 | 对照无副作用公开摘要，在实际回执上判断成本和质量。 |
| [DSH Super Code](#plugin-1367482095-root) | 为 DSH 编码任务提供专家委派、分层记忆与删除保护。 | 隔离试用、限定分工并独立检查 diff 和测试；审批或版本异常即停止。 |
| [DSH Super Kanban](#plugin-1445998344-root) | 把 DeepSeek Harness 会话整理成任务卡，集中查看进展、待处理和待验收交付。 | 先观察几条非敏感会话能否正确出现并回跳，再按真实交付验收。 |
| [DSH Task Board](#plugin-1331636953-packages-dsh-task-board) | 把消息转成任务卡，支持宿主保存、会话执行和定时调度。 | 先手动运行一张测试卡，对照会话和产物后再考虑定时。 |
| [DSH Taskboard](#plugin-1333732838-root) | 为 DSH 提供本地 SQLite 项目看板、Agent 任务工具、原生会话执行与自动化。 | [Q03](../../plugins/shengsheng90--dsh-taskboard/INSIGHT.md#research-q03) 用独立测试库和可丢弃目录从手动闭环试起，再显式开少量自动规则。 |
| [DSH Taskboard](#plugin-1334866577-root) | 以持久台账、Agent工具和Web看板连接任务认领、定时执行与人工验收。 | [Q03](../../plugins/cloader--dsh-taskboard/INSIGHT.md#research-q03) 先副本手动卡验证停止和路径，再开调度。 |
| [DSH Team Control](#plugin-1437083201-dsh-plugin) | 把 DSH 子会话和本地 sidecar 的任务、状态与成员工具接起来。 | [Q04](../../plugins/hunmer--dsh-team-control--dsh-plugin/INSIGHT.md#research-q04) 先以隔离的小型任务核对行为和退出条件。 |
| [DSH Teamflow](#plugin-1337147937-root) | 在 DSH 建立团队流水线并返回运行标识。 | 希望把需求分阶段的 DSH 团队可先试一个小任务。 |
| [DSH Thinking Levels](#plugin-1338572270-root) | 为 DSH 提供按步骤调整推理档位、手动档位和会话成本诊断。 | [Q04](../../plugins/drscrewdriver--dsh-thinking-levels/INSIGHT.md#research-q04) 先对固定题做观察，不能核对实际档或结果时继续用固定档。 |
| [DSH Toolbox UI](#plugin-1335954169-root) | 为 DSH Web 提供 MCP、技能与工具加载管理面板，可按全局或项目查看和调整配置。 | [Q04](../../plugins/imzl-zl--dsh-toolbox-ui/INSIGHT.md#research-q04) 仅用隔离 profile 和无凭据的只读 MCP，核对两个会话的范围；发生降级或范围错误时回宿主配置。 |
| [DSH Toolkit](#plugin-1327795364-root) | 将时间、编码、数据检索、正则、统计与结构校验等十项工具集合装入 DSH profile。 | 有多个工具共同使用需求时，先在干净 profile 核对一项已知 CSV 和一项 JSON 校验。 |
| [DSH TUI](#plugin-1333111893-root) | 在终端接入 DSH 会话，支持预设选择、消息展示和进程重启。 | 先比对只读会话的目录、末条消息及输入回显，再分别核对旧会话和新会话预设。 |
| [DSH Turn Rewind](#plugin-1333100390-root) | 为DSH消息提供文件检查点、变更预览、选择恢复及会话重新开始。 | 适合经常需要撤销Agent文件修改且愿意核对路径的开发者，在可丢弃副本中先做一次“文件恢复+消息新建”，对照受管理路径内容与原会话。 |
| [DSH Usage Statistics](#plugin-1339889691-root) | 在 DSH Web 显示按日或小时的 token、缓存命中率与模型使用分布。 | [Q04](../../plugins/haoyueqin--dsh-usage-statistics-panel/INSIGHT.md#research-q04) 用隔离日志验证已知值，费用回供应商。 |
| [DSH Verification Receipt](#plugin-1333370288-root) | 将 DSH 每轮观察到的验证信号写成简要 JSONL 回执。 | [Q04](../../plugins/030611--dsh-verification-receipt/INSIGHT.md#research-q04) 在可信独立路径使用摘要，并核对原始记录。 |
| [DSH Vision Toolkit](#plugin-1333100071-root) | 为文本模型按需开放截图解读、像素定位和本地视觉产物处理。 | 经常用 DSH 文本模型核对公开界面截图的人，可以先用单张定尺样图检查标注与选中目标。 |
| [DSH VS Code Workbench](#plugin-1343926987-root) | 在 DSH Web 中整合会话、工作区文件、编辑器、Git 和终端的工作台。 | [Q04](../../plugins/tingfeng347--dsh-vscode-workbench/INSIGHT.md#research-q04) 试用前先固定宿主与本地无敏感样本，确认活动会话和项目根，先只读预览；无法回读就退回原生聊天和独立编辑器。 |
| [DSH VSCode Mode](#plugin-1340266494-root) | 在 DSH Web 对话旁提供 Monaco 编辑器、变更审查、SVN 侧栏和 HTML 计划及材料采集。 | 可在一份临时受版本管理文本上，先对照外部 diff 再分别处理两个差异块。 |
| [DSH Windows SuperAgent](#plugin-1462346037-packages-dsh-windows-superagent) | 把单个仓库的 GitHub 或可选聊天请求评估为工单，并在独立 DSH 会话中处理。 | [Q05](../../plugins/hiseax--dsh-windows-superagent--packages-dsh-windows-superagent/INSIGHT.md#research-q05) 先在无生产权限的环境观察合成请求，不把后台 Session 作为安全边界。 |
| [DSH with ChatGPT](#plugin-1342024605-root) | 通过 Agent Helm 集成把 ChatGPT 本地工程入口与 DSH 原生会话、工作区和工具桥接。 | 先补固定Core与宿主认证核验，再在项目副本只读起步；响应不明先查会话，权限不明关隧道回DSH。 |
| [DSH Worktable](#plugin-1336092482-01-content) | 为 DeepSeek Harness 提供项目侧栏、可停靠的分屏内容窗和集中查看会话运行状态的控制室。 | [Q04](../../plugins/aisland-sjl--dsh-worktable--01-content/INSIGHT.md#research-q04) 先在声明支持的个人宿主用两个小目录试验绑定，再验证文件和页面，权限或归属异常时回原生操作。 |
| [DSH Worktable](#plugin-1336092482-root) | 为 DSH 提供组织项目、会话、文件与终端的工作台界面。 | 先备份不同存储并在隔离项目验证权限、终端及恢复。 |
| [DSH 交互式终端入口](#plugin-1334170127-root) | TUI 直接接已有 Agent 和会话服务，可查看并恢复运行记录。 | 若终端输入、审批、停用或恢复行为不符，就回熟悉的入口。 |
| [DSH 差异查看器](#plugin-1331947773-root) | 插件在原工具卡片添加布局切换、上下文折叠和滚动窗口。 | 如行号、滚动或状态与原始差异不符，就撤试用挂载并回原卡。 |
| [DSH 开发文档索引](#plugin-1355954142-plugins-dsh-dev-index) | 在 DeepSeek Harness 内浏览开发文档，并在 Creator 模式检索文档和核对候选插件信息。 | [Q04](../../plugins/klarkxy--dsh-plugins--plugins-dsh-dev-index/INSIGHT.md#research-q04) 建议在 Creator 模式用公开 API 和一个候选核对来源，只读使用，记录版本。 |
| [DSH 微信桥](#plugin-1418389321-root) | Cordis Host 将消息入口、权限、会话和分段投递接起来，Web 配置管理账号状态。 | 需在移动端反复查看 DSH 临时结果的用户可先核对离线消息。 |
| [DSH 拖放定位](#plugin-1324718909-root) | 在 DSH Web 拖放文件时解析原路径，并提示需用户选择的候选。 | 在 DSH 引用本地文件的用户可先试普通文件。 |
| [DSH 插件健康检查](#plugin-1327920055-root) | 模型可从宿主调用按形态分类的只读预检。 | 若分类误判、未覆盖或真实装配失败，就回正式发布检查。 |
| [DSH 插件市场](#plugin-1333586713-root) | 在 DSH Web 浏览候选和跟踪固定版本的安装任务。 | 审核可信 DSH 组件的维护者可先从离线候选样本观察。 |
| [DSH 插件推荐和管理](#plugin-1333568633-root) | 在宿主搜索本地生态快照，Web 同时提供管理入口。 | 若快照、组件来源或更新状态不可信，就停用管理并回原仓库和人工安装。 |
| [DSH 文件挂载与去重](#plugin-1333856567-root) | 插件记录已读范围，变更时重映射会话上下文。 | 若看到过时文本或行号错位，就撤挂载并重读原文件。 |
| [DSH 文件资源管理器](#plugin-1333898352-root) | 在 DSH Web 会话中查看文件树和文本，并提供编辑入口。 | 常在 DSH 会话中核对项目文本的获准用户可以观察面板预览。 |
| [DSH 正则工具](#plugin-1327795364-packages-dsh-tool-regex) | 在 DSH 中测试 JavaScript 正则、提取捕获组、替换文本和静态解释模式。 | 先用匿名正常与超上限的短文本核对实际结果；有全量计数需求时使用现成脚本。 |
| [DSH 用户体验走查](#plugin-1333732751-root) | 在改动附近触发体验走查并保留人工复核。 | 维护前端的 DSH 开发者可在小样例试走查。 |
| [DSH 红队模式](#plugin-1364387461-packages-redteam-bundle) | 为经授权的安全演练提供角色预设、范围检查、事实库和报告工具。 | [Q04](../../plugins/jueze-2019--dsh-redteam-mode--packages-redteam-bundle/INSIGHT.md#research-q04) 先在封闭测试配置验证，缺授权不执行。 |
| [DSH 设计风格技能包](#plugin-1334360795-root) | 在 DSH Profile 装入可按需调用的页面设计初稿技能。 | 以同一设计简报对照项目现有 token 和包内风格，查看布局、键盘焦点、小屏及品牌一致性。 |
| [dsh_workflow](#plugin-1332243516-root) | 在 DSH 中创建、保存和运行可复用的多 Agent 工作流，并保留运行证据。 | [Q03](../../plugins/omdsh-dev--dsh_workflow/INSIGHT.md#research-q03) 在只读任务对照一次重复运行和一次恢复，核对真实事件与结果。 |
| [dsh-a11y-scan](#plugin-1344715270-root) | 在DSH中调用axe扫描本地HTML或确认URL，输出定位、修复线索、人工复核项和多格式报告。 | 可信无敏感页面可限范围试用作自动线索，先核实际网络/文件与规则覆盖，保留人工复核。 |
| [DSH-action](#plugin-1333633428-root) | 在GitHub Actions运行DeepSeek Harness，处理评审、诊断、代码任务与自动化。 | 已有可信CI维护者先用controlled、只读、Session off、无外部扩展和独立runner，设置预算与网络策略。 |
| [dsh-advisor](#plugin-1326938666-root) | 让独立模型评阅 DeepSeek Harness 会话，注入分级建议并为 Web 提供后续提示。 | [Q03](../../plugins/omdsh-dev--dsh-advisor/INSIGHT.md#research-q03) 隔离观察公开会话，按 [Q02](../../plugins/omdsh-dev--dsh-advisor/INSIGHT.md#research-q02) 确认数据和费用，无法核对时回到人工复核。 |
| [dsh-agent-recycle-guard](#plugin-1414323673-root) | 将 Agent 常见直接删除改为系统回收，并对执行脚本做有限内容检查，异常时阻止命令。 | 建议有独立备份的维护者在可丢弃目录受控试用常见删除缓冲；不以此替代权限隔离，准备长期阻断、语义不一致或需要动态程序全覆盖时停止。 |
| [dsh-agentdebugx](#plugin-1296792947-integrations-dsh-agentdebugx) | 连接 DSH 会话与 AgentDebugX，支持保存会话发现、当前或历史轨迹诊断和本地查看。 | 建议观察，先修明物理路径与取消契约，缩窄历史root，之后再考虑不敏感当前工作区轨迹；同模型自诊断不作为独立效果证明。 |
| [dsh-ai-armor](#plugin-1425045401-root) | 将Git回归、堆栈、配置、shell转义和MyBatis Plus静态审计工具合并分发。 | 可先试用静态只读工具；Git bisect只应在干净的可丢弃副本和审阅过的复现命令中运行。 |
| [dsh-aiignore](#plugin-1219876705-plugin) | 扫描工作区上下文噪声，并提供读取规则与报告面板。 | [Q03](../../plugins/wjddidi-1--ai-context-doctor--plugin/INSIGHT.md#research-q03) 备份后在隔离工作区观察误拦与规则变化，不一致时停用并手工比较恢复。 |
| [dsh-anchored-standard](#plugin-1334245678-root) | 提供实验性DSH预设，通过首轮上下文门控、工具分阶段暴露与历史种子控制模型轨迹。 | 当前生产采用不推荐，研究者可只借鉴epoch门控实现做隔离实验。 |
| [dsh-approval-explainer](#plugin-1417137113-root) | 为 DSH 真实审批弹窗生成操作、意图、风险和选项含义的 AI 注释，并提供历史与诊断视图。 | 先观察并确认同意把审批参数和近期上下文交给所选模型，在低风险可撤销样本中核对目标、权限和选项含义。 |
| [dsh-ark-coding-provider](#plugin-1421741516-root) | 为DSH注册Ark Coding Plan模型路由，适配流式和工具消息，管理API Key/CLI多账户，并展示官方目录与套餐额度。 | 有条件试用，已有订阅用户先可信本机单API Key小请求，确需额度/多账号再核CLI HOME/取消与身份。 |
| [dsh-asciinema](#plugin-1344714509-root) | 把DSH会话工具结果文字缓冲为自有cast对象文件，提供会话录制/标记、HTML回看与纯文本转换。 | 观察，先修模板路径/时间与保存pending恢复，非秘密小样也须核采集/分享范围。 |
| [dsh-auto-review](#plugin-1333482618-root) | 为 DSH 审批请求提供可配置的第二模型审核。 | [Q04](../../plugins/perrylink--dsh-auto-review/INSIGHT.md#research-q04) 先在隔离 profile 用合成样例核策略、默认拒绝、非默认 allow-once 放行一次及 delegate 转交；转交不等于批准，取消为 cancelled。 |
| [dsh-auto-reviewer](#plugin-1336185734-root) | 为 DSH 增加 auto-review 权限预设，按规则与可选 LLM 裁决提权并显示通知。 | 先在可恢复的宿主副本用无副作用样本比较决策，特别检查旧确认、新目标和参数缺失。 |
| [dsh-background-agents](#plugin-1333732687-root) | 为 DeepSeek Harness 提供可续接的后台子会话、进度观察、转向和停止，以及带任务交接的团队房间。 | [Q04](../../plugins/perrylink--dsh-background-agents/INSIGHT.md#research-q04) 新部署采用受支持的宿主路径。 |
| [dsh-better-edit](#plugin-1334305197-root) | 为 DSH 提供使用内容哈希行锚点的读取、范围编辑与撤销工具。 | [Q04](../../plugins/rianico--dsh-better-edit/INSIGHT.md#research-q04) 在测试分支先改一处已知范围，读回 diff 和撤销后再决定是否扩大。 |
| [dsh-block-ptc](#plugin-1420110365-root) | 为 DSH 的 PTC 模式添加块标签，让模型提交保留内容以整理不再活跃的上下文。 | 先用有交错工作块和纠正指令的可复做任务，核对摘要前后要求与pending落地；出现遗漏就停止该预设并查看原转录。 |
| [dsh-bridge-browser](#plugin-1324996099-packages-browser-bridge-browser) | 将 DeepSeek Harness 会话与浏览器扩展连接，提供受控标签页读取、操作、截图和开发者工具。 | [Q04](../../plugins/omdsh-dev--dsh-browser--packages-browser-bridge-browser/INSIGHT.md#research-q04) 先在自己的可逆测试页验连接、授权和结果回读。 |
| [dsh-browser-cdp](#plugin-1382064515-root) | 在 DeepSeek Harness 中连接浏览器后端，提供结构化网页操作工具和可查看、接手 Agent 页面操作的观察窗口。 | 先用临时浏览实例打开一张已获准的本地测试页，核对帮助工具与观察窗，然后做两张不同标题页面的目标核对。 |
| [dsh-cache-bricks](#plugin-1386463441-root) | 用缓存棋盘展示 DSH 模型请求活动，并提供请求详情、对比、对话定位和历史回看。 | 建议本地单用户维护者用不敏感会话试用，先核对attempt、usage和访问边界；主链延迟、字段错位、UI干扰或权限不清时停止，回到宿主日志。 |
| [dsh-cad](#plugin-1340230123-root) | 在 DSH Web 查看 CAD 文件，并提供几何分析与建模工具。 | [Q03](../../plugins/lau-mars--dsh-cad/INSIGHT.md#research-q03) 先核可读路径与脚本权限，再选择是否在可丢弃环境试小模型。 |
| [dsh-capmap-viz](#plugin-1356896576-dsh-capmap-viz) | 解析 CapMap 文档并在 DSH 侧栏展示能力图、状态、前沿和校验门。 | 建议试用。 |
| [dsh-chatgpt-sub](#plugin-1335287168-root) | 在 DeepSeek Harness 设置中管理 ChatGPT 账户连接、宿主模型路由的状态和解除绑定。 | 目前只阅读固定接线和撤回边界。 |
| [dsh-checkpoint-rewind](#plugin-1333518115-root) | 为 DeepSeek Harness 保存工作区、会话游标和插件配置检查点，支持预览差异与确认后恢复。 | [Q04](../../plugins/perrylink--dsh-checkpoint-rewind/INSIGHT.md#research-q04) 建议先在一次性工作区预览并测试单个文件覆盖，核对内容与索引。 |
| [dsh-chief](#plugin-1457347194-root) | 以根会话为单位为 DSH 长任务提供工作看板、前置保护、顾问与档案。 | [Q04](../../plugins/gluztm--dsh-chief/INSIGHT.md#research-q04) 在隔离宿主先观察合成任务与无副作用工具，保留宿主权限和停止记录。 |
| [dsh-claude-compat](#plugin-1333891395-root) | 在 DeepSeek Harness 复用 Claude Code 的技能、规则、插件和部分运行时配置，并支持接续历史会话。 | 先在受信任项目副本的试用 profile 启动前关闭 enableHooks 和 enableMcp，再检查只读技能与无敏感信息的会话交接。 |
| [DSH-Code](#plugin-1333936445-root) | DSH原生终端bundle与启动器，组合Host Agent、会话/队列、审批和模型管理。 | [Q06](../../plugins/unlinearity--dsh-code/INSIGHT.md#research-q06)低敏副本/低权限受限试用，核真实文件/回执，不凭退出码认持久成功。 |
| [dsh-codex-auth](#plugin-1333691675-root) | 把 Codex 登录状态、模型接口、网页搜索和图像生成接入 DeepSeek Harness 的组合包。 | [Q04](../../plugins/suntianc--dsh-codex-auth/INSIGHT.md#research-q04) 先用无账户夹具观察编排与错误语义。 |
| [dsh-codex-bridge](#plugin-1427331352-root) | 通过Codex CLI读取账号额度与模型建议，并以可选模型和推理强度委派独立任务。 | 单人已有账号先只读短任务，核模型/额度/结果；写任务用可恢复工作树，超时先验产物，高价/低额需真实用户接受。 |
| [dsh-codex-guard](#plugin-1340906871-dsh) | 在 DSH 中调用 codex-guard，对 Git 变更进行提交前卫生检查。 | 建议观察；先核实际 CLI 版本、cwd 和覆盖，再对六类场景隔离验证，不能将字符串成功返回当提交放行。 |
| [dsh-codex-sync](#plugin-1335661102-root) | 在 DeepSeek Harness 中导入和导出 Codex 会话，并按设置共享指令、技能和 MCP 服务。 | [Q04](../../plugins/walvez--dsh-codex-sync/INSIGHT.md#research-q04) 先用独立目录和一段合成记录做手动预览，关闭自动导入、镜像和反向桥。 |
| [dsh-computer-use](#plugin-1424175035-root) | 在 DeepSeek Harness 中提供 Windows 桌面与浏览器观察、应用会话和桌面输入控制。 | 在隔离的 Windows profile 中只观察一个获准的无敏感测试窗口。 |
| [dsh-confirm-gate](#plugin-1423059076-root) | 按轮累计持久化工具调用，分档提醒并在硬阈值请求确认，另为微信会话改道中途提问。 | 先核实隔离profile能解析运行时，再检查计数和审批是否与工具轨迹相符；若需要严格安全或金额控制，继续用宿主权限与人工核对。 |
| [dsh-context](#plugin-1333961389-root) | 展示 DSH 会话上下文的组成、演变和请求指标，并提供上下文仪表盘、历史查看及会话命令。 | [Q04](../../plugins/bowenliang123--dsh-context/INSIGHT.md#research-q04) 在独立测试会话保留原始请求序号，对照窗口与完整事件。 |
| [dsh-dcp](#plugin-1337269177-root) | 在 DeepSeek Harness 中用确定性技术摘录替换模型摘要，提供上下文压缩命令和状态。 | 先对带已知报错、文件、约束和待办的长会话测试，核对压缩后的续跑。 |
| [dsh-deep-ptc-mode](#plugin-1436077930-root) | 通过 DSH 预设和会话投影串联任务简报、互动卡片及宿主测试的许可。 | [Q04](../../plugins/lishize20040802-rgb--dsh-deep-ptc-mode/INSIGHT.md#research-q04) 先公开样例隔离观察，失联或授权范围不明时手工确认。 |
| [dsh-defend](#plugin-1336186233-root) | 为 DSH 消息、工具参数和工具结果提供检测、审批或拦截，并记录可用的审计事件。 | [Q04](../../plugins/perrylink--dsh-defend/INSIGHT.md#research-q04) 先观察无害任务，复核实际执行和审批；有不一致回宿主权限与原审批。 |
| [dsh-deja](#plugin-1300173275-extensions-dsh) | 为 DSH 提供本机历史正文搜索、跨编码助手会话检索和可选自动回忆。 | [Q04](../../plugins/vshulcz--deja-vu--extensions-dsh/INSIGHT.md#research-q04) 先试本机 DSH 手动搜索，限制为非敏感合成记录，并检查没有已有 CLI 自动接线持续注入。 |
| [dsh-dep-vuln-scan](#plugin-1344714002-root) | 读取常见项目锁文件，向OSV批量查询依赖版本公告，展示漏洞、修复候选与命令建议，并保存可重放结构化报告。 | 先观察。 |
| [dsh-design-qa](#plugin-1337271325-root) | 让纯文本模型通过另一条多模态路由询问图片内容。 | 只试允许外发的样图，先问已知文字，有误就回看原图。 |
| [dsh-diff-approval](#plugin-1335980444-root) | 在 DSH 会话旁捕获文件改动，提供差异审阅、保留回退、批注和版本控制变更导入。 | [Q04](../../plugins/9087--dsh-diff-approval/INSIGHT.md#research-q04) 备份后只在单写者树中小批试用，逐项核盘面与测试；分歧、保存失败或部分恢复时停止动作，用VCS和备份恢复。 |
| [dsh-domain-bridge](#plugin-1424063534-plugins-dsh-domain-bridge) | 提供声明优先域寻址、分层暂停、持久消息队列、会话工厂、模型分派、命令菜单与静态工作台入口。 | 建议观察。 |
| [dsh-doublecheck](#plugin-1333754646-root) | 通过需求规格、红绿测试轨迹、评审与交付报告，为 DSH 会话提供工程纪律提示和可配置门禁。 | 试用：非关键小改动保持默认remind，人工核spec与真实测试，再读gate四阶段。 |
| [dsh-engineering-workflow](#plugin-1335988605-root) | 可选工程 preset 与六个方法 Skill，以五阶段文字门禁引导 DSH Agent；Host 自动同步本地预设并公告。 | 备份 DSH_HOME/.agent-presets/engineering-workflow，再在新会话选择 preset 做对照试验；详见[Q02](../../plugins/82c86b8z86-stack--dsh-engineering-workflow/INSIGHT.md#research-q02)、[Q03](../../plugins/82c86b8z86-stack--dsh-engineering-workflow/INSIGHT.md#research-q03)。 |
| [dsh-eteams](#plugin-1372993989-root) | 为DSH提供领队主导的多会话团队、任务执行链、成员对话与SQLite持久状态。 | 试用，备份/可信管理面/明确人工验收，completed按成员报告解读，不能当全自动业务验收。 |
| [dsh-evidence-gate](#plugin-1365519118-root) | 为 DSH 会话提供可切换的证据提示、主张裁定工具及持久活动索引。 | 建议观察，单人本地可作为提醒和线索索引；关键事实须回查原始输出，不能依赖 verified 机器标签自动放行。 |
| [dsh-expert-mode](#plugin-1334811048-root) | 提供专家协调预设、领域委派工具、渐进式方法、文件消息总线和任务看板。 | 当前建议观察。 |
| [dsh-fail-logger](#plugin-1333463381-root) | 从 DSH 会话事件采集工具失败，去重计数后写入本地 Skill，并可注入预防和恢复提示。 | 先在复制的非敏感日志上观察，关闭全局提示做基线，验证不同模式失败覆盖及文件写失败恢复。 |
| [dsh-find-plugins](#plugin-1333132389-root) | 按 GitHub topic 发现 DSH 插件，比较候选并引导安全检查、安装和挂载验证。 | [Q03](../../plugins/nagi-ovo--dsh-find-plugins/INSIGHT.md#research-q03) 先只读比较候选，再按 [Q02](../../plugins/nagi-ovo--dsh-find-plugins/INSIGHT.md#research-q02) 的方式明确授权和宿主作用域。 |
| [dsh-folderwatch](#plugin-1423215448-root) | 监控目录元数据快照变化，经批处理与路径回声过滤后唤醒或排队通知DSH Agent，提供挂载、检查、触发和移除工具。 | 观察，先可信单profile窄目录queue核扫描/接收/恢复，不作为可靠生产触发或多用户隔离。 |
| [dsh-genui](#plugin-1335005109-root) | 在 DeepSeek Harness 助手回复内呈现交互图表、表单和小组件，支持通过动作继续会话。 | [Q05](../../plugins/lhuans--dsh-genui/INSIGHT.md#research-q05) 先在独立会话试脱敏静态图，对照原数据。 |
| [dsh-github](#plugin-1333375597-root) | DSH Source Control 标签展示 Git 状态与差异，并调用本地 Git 管理仓库。 | [Q03](../../plugins/pivotstackintelligence--dsh-github/INSIGHT.md#research-q03) 只读对照后试测试分支。 |
| [dsh-github](#plugin-1333457991-root) | 把 GitHub PR、议题、审查与 CI 接入 DSH，提供审查规则、轮询和检查发布。 | 隔离 profile、测试仓库、只读令牌，先禁轮询并显式分析一个有已知规则命中的 PR。 |
| [dsh-github-router](#plugin-1339462797-root) | 提供PR、Issue、文件及API只读工具，通过API、gh、Git、HTML与可选镜像在宿主内降级取数。 | 先观察；公共仓库单用户隔离环境可对照，私有多身份/共享存储先解决缓存与授权边界。 |
| [dsh-godbot](#plugin-1466046072-root) | 在 DSH 工作台管理本机的 Agent 团队、任务板与交接回执。 | [Q04](../../plugins/renjiegod--godbot/INSIGHT.md#research-q04) 优先在隔离本机用普通合成任务观察工作区恢复与人工接手。 |
| [dsh-godot-skill](#plugin-1333504012-root) | 将 Godot 4 开发速查、工作流与代码模板注册为 DSH 可加载的运行时技能。 | 新项目固定Godot版本，从一关卡开始，人工试玩并打开导出物；不兼容回官方示例。 |
| [dsh-harmony](#plugin-1334136067-root) | 为 DeepSeek Harness 提供运行时插件补丁协调、排序、配置和诊断，并可记录会话所绑定的补丁配置。 | [Q05](../../plugins/memorax-ai--dsh-harmony/INSIGHT.md#research-q05) 用可丢弃的 Profile 和无副作用界面目标先查匹配状态再看实际效果。 |
| [dsh-hdc-bridge](#plugin-1333258432-root) | 在 DSH 中连接鸿蒙设备调试、版本化 API 知识、工程构建和部署，并提供设备面板。 | [Q04](../../plugins/1na-ko--dsh-hdc-bridge/INSIGHT.md#research-q04) 先观察作用域，在无真实数据设备上以显式target做列表/诊断，确认实例隔离和面板可达范围后再决定受控部署。 |
| [dsh-honcho](#plugin-1352680042-root) | 通过 Honcho 为 DeepSeek Harness 提供跨会话持久记忆、历史检索和信息保存。 | 先用只含模拟信息的测试工程验证一次交接。 |
| [dsh-host-rsi](#plugin-1401710157-root) | 在 DSH Agent 的任务前后检索、捕获经验并可追加交付复查。 | [Q03](../../plugins/pk14742952-ad--dsh-host-rsi/INSIGHT.md#research-q03) 用显式独立目录和无敏感任务试验。 |
| [dsh-IDE](#plugin-1333786261-root) | 提供 DSH Web 工作区面板、SSH 运维和远程工作区三个插件的源码套件。 | 建议先观察个人隔离 profile 的本地面板，SSH 组合须核对服务桥接和所有入口的实际目标。 |
| [dsh-inject](#plugin-1417110833-root) | 为 DSH 提供按会话和模型范围选择的上下文整形、消息前缀和规则替换。 | [Q05](../../plugins/john-walks-slow--dsh-inject/INSIGHT.md#research-q05) 保持观察，只用两个隔离会话和模拟端点验证无害标记、模型范围及失败。 |
| [dsh-j-space](#plugin-1344270011-root) | 将 J-Space Cognition Suite 接入 DSH 原生 Agent Preset 并保留证据控制器 | 兼容环境的复杂任务先单agent受控试用，明确合作协议与宿主强制门禁区别；简单任务用原生记录，重读/复核负担不能换来质量时停止扩展。 |
| [dsh-jev-guard](#plugin-1378138611-root) | 在 DSH 工具执行前结合静态规则与远程风险判定。 | [Q04](../../plugins/7starsseeker--dsh-jev-guard/INSIGHT.md#research-q04) 先隔离验证目标工具、宿主审批和失效告警。 |
| [dsh-jev-interceptor](#plugin-1382292535-root) | 将typed分类接入DSH工具风险、预批和引用保留，支持shadow观测；可选图像卸载存在模式门遗漏。 | [Q05](../../plugins/asktheway--dsh-jev-interceptor/INSIGHT.md#research-q05) 隔离profile从shadow审起，图像关/白名单空；缺遥测动作、shadow变化或resolver异常停整个bundle回原生，核持久状态与provider输入。 |
| [dsh-leak-guard](#plugin-1422091204-root) | 发布前本地遍历文本和敏感文件名，按凭据模式返回位置、级别与六字符预览，提供scan和rules工具动作。 | 先观察，仅额外线索，不自动发布；先修覆盖/错误/预算状态，保留独立扫描与人工审查。 |
| [dsh-llm-verifier](#plugin-1338402803-root) | 在 DeepSeek Harness 中用独立模型比较候选、追踪进度和复核会话交付。 | 先手工开启单个评审模型，用公开材料核对少量同版本候选。 |
| [dsh-lowtide](#plugin-1343773044-packages-dsh-lowtide) | 为 DSH 提供按时间窗口运行的任务队列、裁定界面和批次报告。 | [Q04](../../plugins/kelaohu--dsh-lowtide--packages-dsh-lowtide/INSIGHT.md#research-q04) 先选择无敏感材料的小任务，明确使用需人工放行的档位，核对实际权限、执行差异和账单后再扩大。 |
| [dsh-lowtide](#plugin-1343773044-root) | 提供 DSH 任务队列、峰谷窗口调度及批次执行结果复核。 | [Q03](../../plugins/kelaohu--dsh-lowtide/INSIGHT.md#research-q03) 先核对子包身份和隔离 profile，再按 [Q02](../../plugins/kelaohu--dsh-lowtide/INSIGHT.md#research-q02) 测试自动等级。 |
| [dsh-lsp-csharp](#plugin-1344713526-dsh-lsp-csharp) | C# LSP 配置包，将 .cs 文件路由给外部 OmniSharp stdio 服务器和 DSH 共享 LSP 基座。 | 确认安装形态：若仅有 OmniSharp.dll，配置 command=dotnet 和 DLL 绝对路径；在真实 .sln/.csproj 测四操作。 |
| [dsh-lsp-go](#plugin-1344713526-dsh-lsp-go) | 以 gopls 为外部服务器的 Go LSP 配置包，复用 DSH 共享 LSP 基座。 | 先安装/验证 gopls，挂共享基座，再以真实 go.mod 项目试定义、引用、实现、hover；详见[Q03](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-go/INSIGHT.md#research-q03)。 |
| [dsh-lsp-java](#plugin-1344713526-dsh-lsp-java) | 在 DSH 中为 .java 文件配置 Eclipse JDT 语言服务导航。 | 已有 Java 环境者可对小项目试用，等索引完成并核对四项结果；若主要在成熟 IDE 中工作或无法维护独立 workspace，暂不增加此依赖。 |
| [dsh-lsp-kotlin](#plugin-1344713526-dsh-lsp-kotlin) | 为 DSH 接入 Kotlin 语言服务，配置 .kt/.kts 导航路由及外部 kotlin-language-server 启动参数。 | 建议观察，先核对包可取得性、宿主版本与外部 server，再在小 Kotlin/Gradle 工程分别验 .kt 和 .kts，避免仅按包加载判断成功。 |
| [dsh-lsp-lua](#plugin-1344713526-dsh-lsp-lua) | 以 lua-language-server 为外部服务器的 Lua LSP 配置包，默认 --stdio 与 .lua→lua。 | 先核 lua-language-server --stdio 和共享基座，再以真实 Lua 模块试四操作；详见[Q03](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-lua/INSIGHT.md#research-q03)。 |
| [dsh-lsp-php](#plugin-1344713526-dsh-lsp-php) | 为 DSH 预置 PHP LSP 的服务器命令与扩展名映射，并复用共享 stdio 底座。 | 当前建议观察；若能获得包并已配置底座，可先在隔离工作区检验四操作、故障提示和移除行为，再决定是否小范围试用。 |
| [dsh-lsp-pyright](#plugin-1344713526-dsh-lsp-pyright) | Python/Python stub 的 Pyright LSP 配置包，委托 DSH 共享基座启动外部 pyright-langserver。 | 先确认 pyright-langserver 在 DSH 执行环境 PATH，使用实际 .py/.pyi 与 venv 项目测试；详见[Q03](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-pyright/INSIGHT.md#research-q03)。 |
| [dsh-lsp-ruby](#plugin-1344713526-dsh-lsp-ruby) | 为 DSH 的 .rb 文件预设 ruby-lsp 路由和语言服务配置。 | 先选定解释器与 Gemfile，明确全局或 bundle 启动，再对真实项目的跨文件查询试用；不把单文件 smoke 外推。 |
| [dsh-lsp-rust](#plugin-1344713526-dsh-lsp-rust) | 以 rust-analyzer 为外部服务器的 Rust LSP 配置包，复用 DSH 共享基座。 | 确认 rustup 组件、rustc 与 DSH PATH；用真实 Cargo workspace 试四操作、首次索引；详见[Q03](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-rust/INSIGHT.md#research-q03)。 |
| [dsh-lsp-swift](#plugin-1344713526-dsh-lsp-swift) | 为 DSH 接入 Swift 的 sourcekit-lsp，配置 .swift 文件导航所需的服务器命令和语言映射。 | 建议观察，先核包与工具链来源，在小 SwiftPM 工程构建后分别验四操作；失败构建时只记部分可用。 |
| [dsh-lsp-ts](#plugin-1344713526-dsh-lsp-ts) | 以外部 TypeScript language server 为 TS/JS 文件提供四扩展路由的 DSH LSP 配置包。 | 先核主机 server、共享基座，再在真实 TS/TSX/JS/JSX 项目试四操作；详见[Q03](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-ts/INSIGHT.md#research-q03)。 |
| [dsh-m](#plugin-1355583974-root) | DSH Host 管理工具和 Market Web 界面通过受保护路由衔接，有条件处理包变更和配置。 | 重复管理 DSH profile 的开发者可在临时配置对照市场目录。 |
| [dsh-madara-pixel-theme](#plugin-1196157387-packages-dsh-madara-pixel-theme) | 为 DSH Web 界面提供宇智波斑像素主题、字体及启动动画。 | [Q04](../../plugins/bosskrabs--product--packages-dsh-madara-pixel-theme/INSIGHT.md#research-q04) 确认版本和许可，在隔离 profile 检查外观冲突及退出。 |
| [dsh-maze](#plugin-1338527485-root) | 在 DSH 展示实时或上传会话轨迹的迷宫视图与工具判定。 | [Q03](../../plugins/lamost423--dsh-maze/INSIGHT.md#research-q03) 小合成日志先核对两路径。 |
| [dsh-mcp](#plugin-1334869464-root) | 在 DSH 设置中配置和启停 MCP 服务，并按需让模型发现和调用工具。 | [Q04](../../plugins/arvinqi--dsh-mcp/INSIGHT.md#research-q04) 在隔离 profile 对照按需与全量，按 [Q03](../../plugins/arvinqi--dsh-mcp/INSIGHT.md#research-q03) 的建议使用只读或空实现服务。 |
| [dsh-mcp-panel](#plugin-1333768172-root) | 在 DSH 插件页提供 MCP 服务状态、探测、工具试调用和 Profile 补丁预览与写入。 | [Q03](../../plugins/perrylink--dsh-mcp-panel/INSIGHT.md#research-q03) 先在隔离 Profile 观察只读状态，核对工具与官方状态，不从诊断界面直接启动未知进程或写生产配置。 |
| [dsh-mermaid](#plugin-1334569498-root) | 在DSH Web会话中把Mermaid代码围栏显示为SVG图，支持主题跟随、放大和错误查看。 | 适合经常看Mermaid图的人先用小图试用，保留strict和合理限制，报错先复制后决定是否发AI；卡顿、异常交互或草稿覆盖就停相关路径。 |
| [dsh-minimal-turbo](#plugin-1334871947-root) | 为 DSH 提供极简模式覆盖配置和新增的许愿模式预设。 | [Q03](../../plugins/changedenczd--dsh-minimal-turbo/INSIGHT.md#research-q03) 先只读比较配置。 |
| [dsh-mneme](#plugin-1333254657-dsh-mneme) | 为 DSH 提供本地跨会话记忆、可编辑 Markdown 镜像、自动提炼及多路检索，并提供可选知识库。 | [Q05](../../plugins/slow-stack--mneme--dsh-mneme/INSIGHT.md#research-q05) 仅以公开样例核对跨会话一致性，发现混域或陈旧记录抢占时退出自动注入并恢复手工文档。 |
| [dsh-mnemon](#plugin-1329424520-root) | 为 DSH 提供分层记忆、回复旁写入回执、回合快照和独立的项目记忆配置。 | 以独立空间做两条不同虚构决定作为验收，回执与实际目标都需可查。 |
| [dsh-model-everything](#plugin-1423488109-root) | 将设计抽象为模型并提供状态机等验证与图形工具。 | [Q04](../../plugins/amethystluna--dsh-model-everything/INSIGHT.md#research-q04) 小范围建模并核对界限、原始代码和独立测试。 |
| [dsh-modernize-code](#plugin-1344714334-root) | 通过 Skill 和两个 Python 工具辅助遗留代码预检与热点扫描；迁移方案与改码依赖模型/人工。 | 用隔离副本运行两工具，限定 out，人工标注热点、运行真实构建/测试后再定路线图；详见[Q03](../../plugins/988hj7tczd-oss--dsh-modernize-code/INSIGHT.md#research-q03)。 |
| [dsh-multi-folder](#plugin-1334119885-root) | 为DSH项目配置副工作目录，保持主cwd并将原文件和shell工具按单次目标重定根，附UI与@发现。 | 观察，继续从无碰撞稳定身份、store不落Agent写根及明确UI能力约束着手。 |
| [dsh-myintent](#plugin-1380950524-root) | 在 DSH 会话里查看模型记录的意图、修正需求并跟踪尚未验证的标准。 | [Q03](../../plugins/angel291592--dsh-myintent/INSIGHT.md#research-q03) 用虚构数据改变一次导出范围，对照草稿、回执和实际文件。 |
| [dsh-mysql](#plugin-1337916824-root) | 在DSH设置管理多套MySQL连接，会话选择目标数据源，模型可查看表结构、查询，并在独立授权后执行行写与DDL。 | 先观察。 |
| [dsh-open-in-vscode](#plugin-1333068322-root) | 在 DSH Web 工作区菜单添加入口，由 Host 启动配置的编辑器 CLI 打开目录。 | 仅本机Host/编辑器先试一个目录，核窗口与错误；远程或无窗口回手动CLI。 |
| [dsh-openai-oauth](#plugin-1335992154-root) | 在 DeepSeek Harness 中通过 ChatGPT OAuth 使用 Codex 模型及搜索。 | [Q05](../../plugins/adonissheldon--dsh-openai-oauth/INSIGHT.md#research-q05) 先保留原路由，在隔离环境核对登录、搜索选择、指令和工具行为；凭据残留或语义异常时停止并恢复原配置。 |
| [dsh-opencode-zen](#plugin-1336347608-root) | 为 DeepSeek Harness 接入 OpenCode Zen 文本模型，在宿主内提供流式文本、推理和工具调用。 | [Q04](../../plugins/xiaozhe7772222--dsh-opencode-zen/INSIGHT.md#research-q04) 先观察接线和发布范围，未确认服务许可或终止行为时留在原渠道。 |
| [dsh-organism](#plugin-1366089972-workspace-plugins-dsh-organism) | 以器官模型聚合 DSH 工具，提供心跳体征、反射、代理调用和工具显影。 | 先隔离核 body_map/status 与宿主工具表，再分别启用门控和反射；保持最小权限与直接调用回退。 |
| [dsh-pentest](#plugin-1335155355-root) | 为 DSH 提供授权安全调查的目标、线索、事实、资产、漏洞图与报告视图 | [Q03](../../plugins/howmp--dsh-pentest/INSIGHT.md#research-q03) 观察旧版与自维护样本，不把归档包可下载当当前兼容。 |
| [dsh-pentester](#plugin-1338946084-root) | 在 DSH 编排分阶段渗透测试、Worker 与 Docker或SSH执行环境。 | [Q03](../../plugins/fb0sh--dsh-pentester/INSIGHT.md#research-q03) 先观察并用无网络任务核对两Runtime，不接真实目标。 |
| [dsh-pick](#plugin-1423941835-root) | 按需求检索 DSH 插件候选，比较 npm 与 GitHub 指标，并提供面板、对话工具和安装入口。 | 优先只读使用候选面板，独立检查任务证据与固定版本；不要自动按健康度安装。 |
| [dsh-plans](#plugin-1333921957-root) | 通过 Agent/Preset、五个 Skill 和可选模型的评审工具，组织版本化计划及显式 DSH goal 交接。 | 观察：复杂变更用户在独立副本先走small-plan并停在计划交接，人工核决策和清单；不把预设当硬只读。 |
| [dsh-plugin-adapter](#plugin-1374274469-root) | 以原生provider接入匿名Zen模型，含目录、消息/工具流适配及可选relay/IP池；根产物绑定待核。 | 观察：先核根真实包和退出恢复，再做一项可验文本/工具任务；严格出站、结果归属或共享网络未达标即停新请求并回退，见[Q06](../../plugins/1624318455--dsh-plugin-adapter/INSIGHT.md#research-q06)。 |
| [dsh-plugin-aitelier](#plugin-1201143178-integrations-dsh) | 将 AItelier 的 MCP 流水线接口接入 DeepSeek Harness。 | [Q04](../../plugins/linxuhao--aitelier--integrations-dsh/INSIGHT.md#research-q04) 先隔离后端并验证 gate、凭据和工具；权限或后台状态不明时停止写入。 |
| [dsh-plugin-bridge](#plugin-1336849011-root) | 在 DSH 预览并确认会话交接，将上下文或已批准计划移到新会话。 | [Q03](../../plugins/totoro-qaq--dsh-plugin-bridge/INSIGHT.md#research-q03) 从短任务验证目标。 |
| [dsh-plugin-cc](#plugin-1333682494-root) | Claude Code 命令插件通过本地 bridge 委派 DSH 任务，支持结果保存及临时多轮。 | [Q03](../../plugins/cpj-dev--dsh-plugin-cc/INSIGHT.md#research-q03) 先只读任务，再演练超时停止。 |
| [dsh-plugin-chatgpt](#plugin-1403436778-root) | 为 DSH 注册 ChatGPT 模型适配器和 Web 设置，通过宿主消息实现请求与历史回放。 | 限实际拥有的授权范围在本地验证正常文本及失败恢复。 |
| [dsh-plugin-console](#plugin-1336720864-root) | 在DSH web核对社区插件、管理活动profile并通过确认计划执行安装、更新、暂停和Harness升级。 | 本地单人维护者可试用，先核对可信代码、精确宿主和备份；canary仅作为兼容线索，异常先盘点实际状态。 |
| [dsh-plugin-gate](#plugin-1336663986-root) | 向 DSH Agent 提供插件源码静态扫描、风险差分/报告及破坏性操作建议工具，以 systemPrompt 提醒调用。 | 只在明确源码版本上扫描，逐项审阅 hits、notes 和 filesScanned；对高权限插件增加人工/沙箱审查。 |
| [dsh-plugin-guard](#plugin-1335799735-root) | 为 DeepSeek Harness 提供插件操作前快照、启动回滚和事故报告。 | [Q04](../../plugins/lxzy-7--dsh-plugin-guard/INSIGHT.md#research-q04) 先保留观察结论，用隔离 profile 和已经验收的备份做恢复对照。 |
| [dsh-plugin-guide](#plugin-1333351747-root) | 为 DSH 插件提供入口、用户流程与 Cordis 实践指南，引导作者找到相应检查与搭建工具。 | 先用一个固定版本插件做一次分层自查，另保存检查器版本与输出。 |
| [dsh-plugin-ide-hub](#plugin-1397817235-root) | 在 DSH 汇总本地编码工具的会话、用量和项目规则。 | [Q04](../../plugins/121212165--dsh-plugin-ide-hub/INSIGHT.md#research-q04) 对复制项目先备份、dry-run 并核差异；不完整或删除风险不明时停止。 |
| [dsh-plugin-message-edit](#plugin-1341925998-root) | 在 DeepSeek Harness 中编辑或重试历史提示并创建分支，通过版本计数器和树查看不同方案。 | [Q04](../../plugins/spookysandwich--dsh-plugin-message-edit/INSIGHT.md#research-q04) 先用无外部副作用的临时会话比较两个提示并核对源会话。 |
| [dsh-plugin-orchd](#plugin-1422240642-root) | 在 DSH 侧栏查看当前项目的 orchd 任务状态。 | [Q04](../../plugins/7bder--dsh-plugin-orchd/INSIGHT.md#research-q04) 仅在可信项目启用，核对根并用原始状态复核。 |
| [dsh-plugin-preflight](#plugin-1378350155-root) | 以 CLI 和模型工具预检 DSH 插件清单、patch、客户端包和预发布 peer 范围。 | 先对已知正确和已知错误的插件各检查一次，核对规则是否符合当前宿主。 |
| [dsh-plugin-strict-spec](#plugin-1218860433-plugins-dsh-strict-spec) | 在 DeepSeek Harness 中浏览 strict 工作流文档并提供内置工作流工具。 | [Q04](../../plugins/kw12121212--strict-spec-driven--plugins-dsh-strict-spec/INSIGHT.md#research-q04) 先核对宿主、工作区及实际 Skill；[Q03](../../plugins/kw12121212--strict-spec-driven--plugins-dsh-strict-spec/INSIGHT.md#research-q03) 确认目标前审阅 Session 和后续授权。 |
| [dsh-plugin-task-forge](#plugin-1399011094-root) | 在 DSH 将需求编成任务书，支持跨窗口交接、版本回读、缺口和台账。 | [Q03](../../plugins/121212165--dsh-plugin-task-forge/INSIGHT.md#research-q03) 从临时目录试用。 |
| [dsh-plugin-veriscope](#plugin-1422943787-root) | 重放VeriScope归档或对已有逐条评分做三态阈值门禁，保存输入/策略绑定回执并重查当前有效性。 | 可信逐条分数可试用builtin，原replay固定环境，PASS不直接授权发布。 |
| [dsh-ponytail](#plugin-1342084531-root) | 将 Ponytail 工程指令和专门 Skill 接入 DSH，并提供会话内模式切换。 | [Q04](../../plugins/wenaixi--dsh-ponytail/INSIGHT.md#research-q04) 先用隔离小修复观察真实提示，发现默认关闭反例就停用并回原有规则。 |
| [dsh-pr-description](#plugin-1344714177-root) | 读取分支差异生成 PR 标题和五段描述，可选确认、保存与调用 gh 创建 PR。 | 先显式给 base 和安全输出路径，生成本地草稿并核对动机、测试、breaking；只有明确要发 PR 时才启用 openPr。 |
| [dsh-prime-memory](#plugin-1353490737-root) | 为 DeepSeek Harness 捕获对话、分层蒸馏记忆，并在模型步骤前召回相关线索。 | 继续以仓库文档作为执行约定。 |
| [dsh-progress-viz (plugin)](#plugin-1334481905-plugin) | 把 DSH 语义会话事件即时投影成进度 JSON，供独立 Python 看板读取。 | 先把 JSON 当辅助状态并对照会话真相，修复/规避空闲恢复和估价问题后再作为运行监控依据。 |
| [dsh-project-memory](#plugin-1339316901-root) | 为 DSH 项目保存文档、代码符号、经验与任务，并提供跨会话检索和提示。 | [Q04](../../plugins/00080000--dsh-project-memory/INSIGHT.md#research-q04) 先在单项目备份中按需查询，检查根和任务归属，再新进程读回；来源冲突或回读不符时停止自动注入，返回原文件与人工笔记。 |
| [dsh-pstack](#plugin-1429598927-root) | 将 Cursor pstack 工程工作流带到 DeepSeek Harness，提供编程 Skill、会话检查点与角色委派。 | [Q04](../../plugins/l246804--dsh-pstack/INSIGHT.md#research-q04) 先限制在单一可逆任务和隔离数据根，记录提示、模型和验证凭据。 |
| [dsh-qa](#plugin-1339045665-root) | 在 DeepSeek Harness 管理本地 QA 项目、受控测试、执行证据和交付门禁。 | [Q03](../../plugins/naodeng--dsh-qa/INSIGHT.md#research-q03) 先在隔离本机观察两个合成任务，按 [Q02](../../plugins/naodeng--dsh-qa/INSIGHT.md#research-q02) 对照运行归属。 |
| [dsh-qa-suite-n23](#plugin-1353726715-root) | 提供编辑后 TypeScript 诊断工具和本地多镜头代码审查命令。 | 先独立使用并复核 code_check 的项目根和时间，重要审查问题需要源码复现；跨项目或自动放行场景暂观察。 |
| [dsh-reaper](#plugin-1423215373-root) | 扫描监听端点并给进程归属分级，预览后代终止计划，经confirm后结束进程并检查端口。 | 先观察，以只读诊断为限；身份/后代保护/取消与精确端点协议补齐后再评估受控试用。 |
| [dsh-recall-plugin](#plugin-1334434866-root) | 将用户消息关联影子git快照，提供文件/会话回退、原生fork、归档与草稿回填。 | 独立备份的小型非敏感项目受限试用，先fixture核所有阶段与排除范围。 |
| [dsh-redteam-model](#plugin-1336856993-root) | 管理 DSH 安全研究预设与运行时插件，提供工作流、阶段检查和过程记录入口。 | [Q04](../../plugins/seaof0--dsh-redteam-model/INSIGHT.md#research-q04) 当前观察，先限定具体管理或结构检查目标，确认授权、隔离profile、备份和实际变更；不把完整安全套件默认引入重要环境。 |
| [dsh-remote](#plugin-1333787962-root) | 在 DSH 中连接 SSH 工作区，浏览目录并编辑远程文件。 | [Q02](../../plugins/flymysql--dsh-remote/INSIGHT.md#research-q02) 先在隔离副本核对目录与只读内容，再审阅差异；结果不明时回到原有维护会话。 |
| [dsh-remote-ssh](#plugin-1338300924-root) | 在DSH内集成SSH连接、远程工作区、文件/终端界面与模型远程工具。 | 当前观察，仅无秘密fixture只读起步，先核所有界面实际远端/目录。 |
| [dsh-restart-dock](#plugin-1424433303-root) | 在 DSH Web 界面提供可拖动的刷新/Windows 宿主重启坞，并用独立 helper 留下重启报告。 | [Q09](../../plugins/7gzgn--dsh-restart-dock/INSIGHT.md#research-q09) 仅供有人工救援通道的Windows插件开发者观察；先核状态与目标。 |
| [dsh-restart-planner](#plugin-1422176522-root) | 让代理排程宿主自重启，等待会话落盘后由外部 helper 停拉进程并向原会话投递继续提示。 | 仅建议具备救援入口的插件开发环境观察；先 dryRun，随后在空闲会话做一次 confirm=true、resume=false 的真实重启，再单独验证恢复投递。 |
| [dsh-rewind](#plugin-1336677036-root) | 在当前 DSH 会话中预览并回退到指定消息，可恢复受跟踪的本地工作区文件。 | [Q05](../../plugins/sirilee--dsh-rewind/INSIGHT.md#research-q05) 在可丢弃的 DSH Web 垂直任务先做纯对话回退并核对正确会话的草稿，需要文件模式时单独建立 Git 检查点。 |
| [dsh-routing-suite](#plugin-1334586481-root) | 组合运行时注入器、思维模式路由预设与分级任务协议。 | [Q09](../../plugins/yjh051108--dsh-routing-suite/INSIGHT.md#research-q09) 保持观察。 |
| [dsh-sandbox-escalation-fix](#plugin-1335780030-root) | 按 DSH 会话沙箱和审批策略调整工具升级参数、归一无效请求并过滤不适用提示。 | 先测官方是否仍反复失败，再隔离profile核正常/越界/升级矩阵；不兼容或冲突就回原生。 |
| [dsh-secure-audit](#plugin-1339251799-root) | 为 DSH 提供启发式文本扫描、PII脱敏和本地配置审计工具。 | [Q03](../../plugins/pensivefei--dsh-secure-audit/INSIGHT.md#research-q03) 合成保留集逐字段验收后再考虑集成。 |
| [dsh-session-diff](#plugin-1372976273-root) | 在 DSH 右侧栏显示当前会话修改文件的行级差异和变更列表。 | 适合用Git兜底的开发者在独立web profile试用，先核对已知改动与显示路径；出现未提示错归因或接管异常就停用，不能当完整审计。 |
| [dsh-sidebar-git-graph](#plugin-1393980674-root) | 在DSH右侧栏查看当前会话仓库的提交关系、工作树改动和文件差异。 | 本地单用户开发者可先用小仓库试用并与CLI核对；先审查webServer访问控制，出现静默换库、未说明截断或无法解释的差异即回到CLI。 |
| [dsh-sieve](#plugin-1404374196-packages-dsh-sieve) | 为 DSH 提供工具输出筛选、历史上下文精简、技能按需展示和长任务监督。 | 先用可丢弃测试项目，只比较输出筛选而保留其他监督为观察模式；记录同任务结果、原文重读和判断费用。 |
| [dsh-skill-creator](#plugin-1344713683-root) | DSH 内四个模型工具，用确定性规则草拟、校验、打包和改写技能描述，可挂载输出目录。 | 隔离 outputDir，先 dry-run 再人工核对 SKILL.md；文本技能再打包并解包核查文件，二进制资源不用当前打包路径。 |
| [dsh-slipway](#plugin-1422359117-root) | 预检本地 DSH 插件，上传到 GitHub、创建市场登记 PR，并回拉核对选中文件。 | 先在可丢弃个人仓库对非敏感小工程使用CLI plan，对照所有必需产物和导出路径，再核对预演阶段。 |
| [dsh-snapshot-manager](#plugin-1412896722-root) | 按会话轮次采集工作区快照，并提供文件恢复和对话回退入口。 | [Q05](../../plugins/985451842--dsh-snapshot-manager/INSIGHT.md#research-q05) 先在可丢弃副本检查排除项、运行态、文件哈希与独立备份；状态未知或预览异常时停止，不在重要工作区依赖单一快照。 |
| [dsh-spring-admin-kit](#plugin-1412897663-root) | 注册Excel批量导入导出及Thymeleaf/LayUI模板规范两个DSH技能。 | 先观察并修示例，隔离库验事务/重复键/权限和模板渲染后再有限复用；不直接生产套用。 |
| [dsh-ssh-logs](#plugin-1346017360-root) | 通过DSH内置MCP桥提供服务器列表、限量日志读取和固定字符串搜索，使用预设SSH主机与日志根别名返回来源片段。 | 有条件试用。 |
| [dsh-suite（目录与维护工具）](#plugin-1333152408-root) | 维护 DSH 插件目录、双语入口和分层兼容检查脚本，另含独立插件与脚手架子包。 | 把目录当查候选的入口，逐项回到固定版本原仓库；不要把ok、历史安装验证或根仓库子包介绍当当前任务已通过。 |
| [dsh-super-injector](#plugin-1332659211-root) | 在 DSH 运行时加载、重载和管理本地插件包。 | [Q03](../../plugins/yjh051108--dsh-super-injector/INSIGHT.md#research-q03) 只在隔离 profile 验证惰性包。 |
| [dsh-superpower](#plugin-1342065278-root) | 为 DeepSeek Harness 接入 Superpowers 工程技能，支持单项开关和中英技能描述。 | [Q04](../../plugins/wenaixi--dsh-superpower/INSIGHT.md#research-q04) 先在无敏感资料项目试两个现有流程，核对生效与验证结果。 |
| [dsh-task-monitor](#plugin-1406156934-dsh-task-monitor) | 在侧边浮层汇总任务环境、Git、技能、MCP 与发布动作。 | 保持观察；不要在含生产 remote 的工作区启用写动作，先用一次性仓库核提交、推送、切支和发布失败恢复。 |
| [dsh-taskswarm](#plugin-1333800488-root) | 为DSH按任务包依赖分波并行调度worker，以Git worktree、检查点、状态/邮箱和review/merge流程集成代码产出。 | 先观察，不将默认自主流程视可靠接受门；可丢弃仓库研究需独立强制CI/人工SHA验收及权限/预算/网络控制。 |
| [dsh-thinking-effort](#plugin-1334875164-root) | 为 DSH 自定义 pi-ai 模型配置思考档位，并设置子 Agent 默认思考强度与兼容选项。 | 独立profile单模型核请求再核子Agent，失败或超预算还原字段；不为内建模型重复增加控制。 |
| [dsh-tianshu-tui](#plugin-1332692519-root) | 为 DeepSeek Harness 提供流式消息、工具卡、会话操作和 LSP 诊断的交互式终端界面。 | [Q05](../../plugins/huiliyi37--dsh-tianshu-tui/INSIGHT.md#research-q05) 建议先在独立 profile、固定版本和可丢弃目录用普通逐卡审批做一处受控修改，确认指令已投递后再测取消、切会话与退出。 |
| [dsh-token-billing](#plugin-1335139860-root) | 在DSH会话中显示实时token费用，结合路由价目与政策时间线，保存跨会话账本并提供统计、余额及CSV/JSON导出。 | 先观察。 |
| [dsh-tool-csv](#plugin-1327795364-packages-dsh-tool-csv) | 在 DeepSeek Harness 中解析 CSV 文本、按列精确查找并输出统计。 | [Q03](../../plugins/omdsh-dev--dsh-toolkit--packages-dsh-tool-csv/INSIGHT.md#research-q03) 建议先跑 stats，再试有唯一表头的公开样本。 |
| [dsh-tool-diff](#plugin-1327795364-packages-dsh-tool-diff) | 在 DeepSeek Harness 中比较文本、JSON、CSV 和 Markdown，并生成和校验内存补丁。 | [Q03](../../plugins/omdsh-dev--dsh-toolkit--packages-dsh-tool-diff/INSIGHT.md#research-q03) 限公开小样本试用，按 [Q02](../../plugins/omdsh-dev--dsh-toolkit--packages-dsh-tool-diff/INSIGHT.md#research-q02) 核对裁切和重复键，实际仓库修改用原有 Git 流程。 |
| [dsh-tool-encoding](#plugin-1327795364-packages-dsh-tool-encoding) | 在 DeepSeek Harness 中对 UTF-8 文本编解码、计算摘要并生成 UUID。 | [Q03](../../plugins/omdsh-dev--dsh-toolkit--packages-dsh-tool-encoding/INSIGHT.md#research-q03) 建议在隔离 profile 仅用公开样本复核 [Q02](../../plugins/omdsh-dev--dsh-toolkit--packages-dsh-tool-encoding/INSIGHT.md#research-q02) 的往返和拒绝行为。 |
| [dsh-tool-json](#plugin-1327795364-packages-dsh-tool-json) | 在 DeepSeek Harness 中按路径查询 JSON 值，支持数组通配符和方括号访问。 | [Q03](../../plugins/omdsh-dev--dsh-toolkit--packages-dsh-tool-json/INSIGHT.md#research-q03) 用公开样本验证后限小型取值试用；对照 [Q02](../../plugins/omdsh-dev--dsh-toolkit--packages-dsh-tool-json/INSIGHT.md#research-q02) 样本确认何时改用带来源 ID 的脚本。 |
| [dsh-tool-todo-plus](#plugin-1402589370-root) | 增强 DSH 任务清单工具，提供优先级、完整清单输出和会话浮动任务面板。 | 先用可复做多步骤任务核对原工具与增强输出，手动打开浮窗；另以实际产物验收，覆盖或错显即回官方工具。 |
| [dsh-trellis](#plugin-1335559646-root) | 为 DSH 提供任务阶段、步骤状态、会话提示与可选规划期工具过滤。 | [Q05](../../plugins/1264459640--dsh-trellis/INSIGHT.md#research-q05) 建议在隔离项目备份同名技能后试用非关键任务；人工独立验证批准、Git 状态和业务结果，异常时停止流程并恢复备份。 |
| [dsh-ui-ux-pro-max](#plugin-1339479954-root) | 为 DSH 提供离线 UI/UX 设计检索、建议与界面审查工具。 | 适合有 UI 判断能力、在 DSH 中反复查设计规则或准备界面方案的开发者，把输出作为候选清单和本地知识入口。 |
| [dsh-undo rollback bundle](#plugin-1338526178-packages-bundle-rollback) | 为 DSH 提供消息级文件与会话回退、归档管理及网页回退界面。 | [Q04](../../plugins/23swccp--dsh-undo--packages-bundle-rollback/INSIGHT.md#research-q04) 建议先观察。 |
| [dsh-undo-savepoint](#plugin-1333816810-root) | 为DSH配置与插件代码保存恢复点并提供宿主及局外急救入口，逐文件恢复和秘密副本仍需独立核验。 | [Q04](../../plugins/lire1131--dsh-undo-savepoint/INSIGHT.md#research-q04) 观察，先隔离假home+非敏感副本核范围、接口权限、部分恢复与重启，独立备份不省；错恢复/缺失停写查明细/字节，回人工备份。 |
| [dsh-unlag](#plugin-1433073159-root) | 为 DSH 桌面和网页提供插件热更新与页面重建入口。 | 先用没有长任务或附件的测试 profile 核对加载版本，再把页面刷新作为第二个验收结果。 |
| [dsh-update-checker](#plugin-1334836615-root) | 在DSH GUI检查主程序和第三方插件版本，提供备份更新回退与Web重启流程，Desktop主程序转原生更新。 | 当前不推荐日常安装，先修拒绝零副作用与阶段回执，再核隔离恢复；不在用户部署运行复现。 |
| [dsh-vercel](#plugin-1425044910-root) | 通过OAuth接入Vercel官方MCP，在DSH按Agent搜索加载工具、分页长结果并按需读取随包指南。 | 可信单profile从只读工具试用，写操作核官方结果。 |
| [dsh-verify-isolated](#plugin-1336044501-packages-dsh-verify-isolated) | 在临时 DSH 环境和独立浏览器中验证插件界面改动。 | 在一次易复原的修改上先确认宿主版本与构建，再用独立浏览器检查一项目标控件。 |
| [dsh-vision](#plugin-1323590109-root) | 在 DeepSeek Harness 注册 view_image，把图片与问题发给配置的视觉模型并返回文本。 | [Q05](../../plugins/william-jin-cmu--dsh-vision/INSIGHT.md#research-q05) 先观察本固定版本的路径及请求出口，在获得明确授权后只用合成图核对。 |
| [dsh-which](#plugin-1423215529-root) | 为 DSH 提供命令路径、同名遮蔽、PATH环境及目录脚本诊断，并可选执行版本探测。 | 建议在可信工具链环境限定试用只读报告，关闭默认probe，关键决策用真实shell交叉核对；一旦builtin、别名或cwd不一致，停止据此修改环境。 |
| [dsh-workbench-plugin](#plugin-1334909671-root) | 在 DSH Web 聊天旁提供文件编辑、Git、终端及会话控制。 | [Q04](../../plugins/loadingvx--deepseek-harness-workbench-plugin/INSIGHT.md#research-q04) 先验 Host 权限、网络和进程退出，再用同一份本地修改与 IDE／CLI 对照。 |
| [dsh-workflow-templates](#plugin-1344715132-root) | 12 个预置 JS workflow 编排脚本目录，提供列出、搜索、渲染调用起点和静态校验四工具。 | 先 list/search，审模板代码及来源；补真实 args 和数据接入，只有明确需要多 Agent 时调用官方 workflow；详见[Q03](../../plugins/988hj7tczd-oss--dsh-workflow-templates/INSIGHT.md#research-q03)。 |
| [dsh-wrapup-guard](#plugin-841979943-root) | 用 wrapup_check 记录收尾检查轮次并在三轮空问题报告后提示完成。 | 仅建议隔离项目观察试用。 |
| [dsh-wsl-browser](#plugin-1350379388-root) | 从WSL调用Windows默认浏览器打开http(s) URL，并提供localhost访问建议，不抓取页面或确认加载。 | [Q04](../../plugins/173787247--dsh-wsl-browser/INSIGHT.md#research-q04) 可信无敏感URL个人小试，核真实页；HTTPS localhost建议先查协议/端口，不符或不可见则停并回复制链接及专门网络诊断。 |
| [dsh-wsl-cred](#plugin-1350379113-root) | 将Git credential.helper、Windows GCM路径和origin协议线索汇成模型报告，不执行认证或修改凭据。 | [Q04](../../plugins/173787247--dsh-wsl-cred/INSIGHT.md#research-q04) 先观察并补明确目标与最小化输出；当前不要未经预检把内联helper交给模型，回本地手工检查，不自动运行global修改建议。 |
| [dsh-wsl-distro](#plugin-1350379001-root) | 查询 WSL 当前发行版与已安装发行版，并提示路径身份差异。 | [Q04](../../plugins/173787247--dsh-wsl-distro/INSIGHT.md#research-q04) 重要路径操作前核对系统原始输出和实际文件。 |
| [dsh-wsl-docker](#plugin-1351854301-root) | 集中Docker context、daemon和推理容器线索，给端口/GPU建议；当前health等启发判断不等模型API就绪。 | [Q04](../../plugins/173787247--dsh-wsl-docker/INSIGHT.md#research-q04) 先观察、修布尔/吞错/归属后评小试；当前只能人工核线索，假绿灯或端点不符停用回原生命令与日志，不自动改环境。 |
| [dsh-wsl-encoding](#plugin-1351854402-root) | 汇总WSL与Windows控制台编码并可查文件前段CRLF，只读不转换；样本范围与查询失败需单独核对。 | [Q04](../../plugins/173787247--dsh-wsl-encoding/INSIGHT.md#research-q04) 可信小脚本只读初筛并逐端核对，未采样/失败不当成功；大敏感文件不读，后续修复先备份，异常回本地原生针对性检查。 |
| [dsh-wsl-env](#plugin-1338530482-root) | 把 WSL、Windows 路径和 shell 环境说明注入 DSH 系统提示。 | [Q04](../../plugins/173787247--dsh-wsl-env/INSIGHT.md#research-q04) 标准WSL布局用户核SYSTEM后，可在只读路径任务试用；发现环境/路径不符或工具不存在，就纠正或停用并新建会话。 |
| [dsh-wsl-expose](#plugin-1351853956-root) | 为 WSL 服务提供 Windows 端口映射建议及可选 netsh 操作。 | 先只读核对网络和规则；LAN 变更需明确授权并确认恢复，不依赖文档所称 opt-in。 |
| [dsh-wsl-git](#plugin-1381833309-root) | 在 DSH 中查看 Git 仓库状态、差异统计和最近提交。 | [Q03](../../plugins/173787247--dsh-wsl-git/INSIGHT.md#research-q03) 在测试仓库先比对含未跟踪内容的摘要；需要代码级变更时改用原生 Git。 |
| [dsh-wsl-github](#plugin-1350544211-root) | 以GitHub App或token回退查询仓库open PR和最新Actions，并提供凭据存在性提示，不处理git push。 | [Q04](../../plugins/173787247--dsh-wsl-github/INSIGHT.md#research-q04) 单账号固定安装最小权限可试，明确repo并核两子字段/notes；多账号先隔离或修缓存，关键CI回目标PR页核head，不自动增权。 |
| [dsh-wsl-glab](#plugin-1381859919-root) | 在 DSH 中查看 GitLab 合并请求、问题与流水线状态。 | [Q03](../../plugins/173787247--dsh-wsl-glab/INSIGHT.md#research-q03) 用只读测试项目核对空列表和失败样本，持续以项目原件确认关键决策。 |
| [dsh-wsl-hostsvc](#plugin-1351854010-root) | 从WSL探测本地模型端口和models API，对照Ollama容量与设置并给provider草稿，不生成或自动改配置。 | [Q04](../../plugins/173787247--dsh-wsl-hostsvc/INSIGHT.md#research-q04) 能核设置者限单可信服务试，草稿非自动修复；API/运行容量不符或取消不可控则停依赖建议，回服务日志/nc/curl，恢复原配置。 |
| [dsh-wsl-jev](#plugin-1381389698-root) | 为 DSH 接入 TypeSafe Jev 的结构化问答、证据核对与候选排序。 | 先用非敏感材料作为辅助核对；外发不获准或标签不能复核时停用。 |
| [dsh-wsl-launch](#plugin-1350378498-root) | 在 WSL 中通过 DSH 工具启动匹配白名单的 Windows 应用。 | 先核实程序来源和参数；失败或超时后检查实际进程再决定。 |
| [dsh-wsl-path](#plugin-1350378631-root) | 在 WSL 中转换 Linux 与 Windows 路径文本并给出文件系统提示。 | [Q04](../../plugins/173787247--dsh-wsl-path/INSIGHT.md#research-q04) 对涉及写入或跨发行版的路径先独立核对文件身份。 |
| [dsh-wsl-picker](#plugin-1351853863-root) | 向Agent列出WSL目录并提供根、Windows盘符和IM快捷入口，支持过滤截断，不登记工作区。 | [Q04](../../plugins/173787247--dsh-wsl-picker/INSIGHT.md#research-q04) 先观察并核授权/浏览根，再考虑非敏感副本试；显式路径核截断，敏感或慢盘停止回本地ls，不把只读当隐私隔离。 |
| [dsh-wsl-pkg](#plugin-1381861315-root) | 在 DSH 中读取 npm、pip 与 Cargo 的依赖和版本摘要。 | [Q03](../../plugins/173787247--dsh-wsl-pkg/INSIGHT.md#research-q03) 先在已知依赖项目验证实际包管理环境。 |
| [dsh-wsl-port](#plugin-1350378913-root) | 为 WSL 服务提供本地端口监听线索和 Windows 访问建议。 | 把结果作为 WSL 本地线索，命令失败或 Windows 不通时分层验证。 |
| [dsh-wsl-search](#plugin-1381725987-root) | 为 DSH 提供根目录受限的 ripgrep、fd 和 ast-grep 搜索工具。 | 只查明确样本根；工具重名或需要完整命中时回归受控 CLI。 |
| [dsh-wsl-ssh-agent](#plugin-1351854356-root) | 只读汇总WSL进程socket、agent身份数量及常见桥线索，不读私钥正文、不建桥或验证远程认证。 | [Q04](../../plugins/173787247--dsh-wsl-ssh-agent/INSIGHT.md#research-q04) 可信个人WSL可只读初筛但核原生命令；共享桥/强治理先观察，错误或隐私不清停用，不自动加载key或建桥。 |
| [dsh-wsl-struct](#plugin-1381832935-root) | 在 DSH 中使用 jq、yq 与 sqlite3 查询结构化数据。 | [Q03](../../plugins/173787247--dsh-wsl-struct/INSIGHT.md#research-q03) 在合成配置样例上验收，涉及保密数据先检查 CLI 访问范围。 |
| [dsh-wsl-tmux](#plugin-1381833652-root) | 在 DSH 中查看 tmux 会话及 pane 输出。 | [Q03](../../plugins/173787247--dsh-wsl-tmux/INSIGHT.md#research-q03) 从隔离测试 pane 开始，核对实际目标后再读运行信息。 |
| [dsh-wsl-uia](#plugin-1391141792-root) | 从 WSL 枚举 Windows 窗口、读取控件树，并按名称等待或查找路径。 | [Q03](../../plugins/173787247--dsh-wsl-uia/INSIGHT.md#research-q03) 在无敏感内容的测试窗口以原生 UIA 复核树和等待。 |
| [dsh-wsl-winctl](#plugin-1391143632-root) | 从 WSL 枚举 Windows 窗口，并调整位置、大小、可见状态或请求关闭。 | [Q03](../../plugins/173787247--dsh-wsl-winctl/INSIGHT.md#research-q03) 先只枚举测试窗口，变更时核对明确目标和可见状态。 |
| [dsh-wsl-wininput](#plugin-1391142149-root) | 从 WSL 调用 Windows 控件，并发送键盘、文字、点击和滚动操作。 | [Q03](../../plugins/173787247--dsh-wsl-wininput/INSIGHT.md#research-q03) 先在可弃用应用验证焦点和结果，暂不用于高影响动作。 |
| [dsh-wsl-winshot](#plugin-1391140767-root) | 从 WSL 捕获 Windows 窗口或指定区域并保存 PNG。 | [Q03](../../plugins/173787247--dsh-wsl-winshot/INSIGHT.md#research-q03) 只在隔离桌面用明确 PID 和目录验收，结果不符回原生。 |
| [dsh-wsl-workspace](#plugin-1334205011-root) | 在 DeepSeek Harness 中使用本机 WSL 发行版工作区。 | [Q04](../../plugins/dsh-wsl-workspace-maintainers--dsh-wsl-workspace/INSIGHT.md#research-q04) 在隔离 WSL 发行版试用只读操作并备份；对写操作使用 tty:false 并核状态。 |
| [dsh-wsl-workspace](#plugin-1351853812-root) | 只读列出WSL发行版并检查工作区路径，以位置和目录状态给建议，不搬迁文件或实测性能。 | [Q04](../../plugins/173787247--dsh-wsl-workspace/INSIGHT.md#research-q04) 只读线索小试但显式给路径、核实际挂载；符号链接/自定义挂载或输出不一致停并回原生命令，迁移前保原件测真实项目。 |
| [dsh-wsl-wslconfig](#plugin-1351854461-root) | 只读寻找并解释.wslconfig前段键值，给网络和资源提示；猜测路径、截断和读取失败不能证明实际生效。 | [Q04](../../plugins/173787247--dsh-wsl-wslconfig/INSIGHT.md#research-q04) 先本地核真实path与原文安全后窄线索试用；空字段/冲突先查读取覆盖，不按ok改网络，后续编辑/shutdown另授权安排备份维护。 |
| [dsh-zen-remote](#plugin-1337429978-root) | 为 DeepSeek Harness 提供跨设备会话共享、移动界面、远程连接及插件面板桥接。 | [Q04](../../plugins/kyomio--dsh-zen-remote/INSIGHT.md#research-q04) 先从非特权的隔离 Host 合成会话试读。 |
| [DSHana](#plugin-1334296085-root) | 将 DSH 嵌入 HanaAgent App，以受管 Node runtime、任务句柄、审批和模型桥接提供子代理执行。 | 观察：专用Hana/OS环境先核权限与两桥，再用自造小项目文字任务分别核接受、DSH结束、宿主终态和进程收尾。 |
| [dshline](#plugin-1337055793-packages-dshline) | 为 DeepSeek Harness 提供交互终端、会话选择及恢复入口。 | [Q04](../../plugins/riesbri--dshline--packages-dshline/INSIGHT.md#research-q04) 只用已获授权的可丢弃会话，对照工作目录和会话 ID；无终端或恢复归属不明时改用现有 DSH 入口。 |
| [EasyEDA Agent](#plugin-1280115203-root) | 为 DeepSeek Harness 接入嘉立创 EDA 专业版，提供 MCP 工具和配套 Skill，支持原理图、PCB 与工程检查。 | [Q05](../../plugins/zhoushoujianwork--easyeda-agent/INSIGHT.md#research-q05) 适合用副本先查工具目录、health 和目标页面，再选一个人工可核对的局部任务。 |
| [EduWork 侧边聊天](#plugin-1369398336-packages-dsh-side-chat) | 从 DeepSeek Harness 的原会话消息开启继承历史快照的侧聊，在右栏继续提问并独立归档。 | [Q05](../../plugins/ecnu--eduwork--packages-dsh-side-chat/INSIGHT.md#research-q05) 先在测试工作区对已完成回复打开侧聊，只问一个问题。 |
| [EduWork 远程访问](#plugin-1369398336-packages-dsh-remote-access) | 通过自托管中继和已配对设备访问 DeepSeek Harness，查看会话、处理任务与下载结果。 | [Q05](../../plugins/ecnu--eduwork--packages-dsh-remote-access/INSIGHT.md#research-q05) 等待可信发布和受管环境验收。 |
| [ESP32 Agent DSH 集成](#plugin-1414685342-integrations-dsh) | 为 DSH 挂载真实 iPhone 的 ESP32 Agent MCP 与 manina 技能，适合在授权测试机核对屏幕导航。 | [Q04](../../plugins/onehumanbeing--esp32-iphone-agent--integrations-dsh/INSIGHT.md#research-q04) 使用授权独立测试机，以人工路径作基准并核验屏幕结果。 |
| [Eval Control](#plugin-1411197975-root) | Cordis 默认挂载已提交事件的轨迹投影和处于独立状态的 transport；Web 登记会话分析、证据抽屉与可选分享。 | 定期复盘 DSH 轨迹的维护者可以用自有合成事件测试。 |
| [Everything Kiro](#plugin-1139909532-root) | 面向 Kiro IDE 的 Agent、Hook、Steering、Power、MCP 示例和开发工作流配置集合。 | [Q03](../../plugins/iamaanahmad--everything-kiro/INSIGHT.md#research-q03) 先一次性工程只取手动steering/Spec，禁用MCP和自动修复；核实际IDE加载与差异，再审每条命令和权限。 |
| [Factory Provider](#plugin-1402149193-root) | 将已有授权的 Factory 模型接入 DSH，提供模型选择、用量和压缩配置。 | 检查同一个真实授权和简单输出，再决定是否保留宿主入口。 |
| [FileSnap](#plugin-1347985156-root) | 在 DSH 按对话轮次回退已跟踪文件，保留原会话并支持撤销回退。 | 只在独立副本试用。 |
| [Flameox](#plugin-1311955212-root) | 为编码 Agent 协调本地性能采集、分析与证据保存，返回带来源、覆盖和限制的有界结果。 | [Q03](../../plugins/morluto--flameox/INSIGHT.md#research-q03) 先分析脱敏已有artifact并保存可追溯证据，再决定是否配置特定capture provider。 |
| [FlowX for DeepSeek Harness](#plugin-1323569556-plugins-deepseek-harness-flowx) | 在 DSH Web 侧栏查看 FlowX 工作流、依赖图与流程文件。 | [Q04](../../plugins/aiprobuilder--flowx--plugins-deepseek-harness-flowx/INSIGHT.md#research-q04) 只建议已有 FlowX 的使用者在隔离环境观察，先核实 owner 请求边界，再比较一个无敏感样例。 |
| [ForkProbe](#plugin-1261092598-root) | 对同一任务并排试跑模型与候选Skill，生成本地比较报告 | [Q04](../../plugins/jayden-x-l--forkprobe/INSIGHT.md#research-q04) 仅隔离、脱敏且阻断遥测的小试；核判定落盘和子进程退出后再扩大。 |
| [GitHub Flow](#plugin-1403906109-root) | Host 组合 GitHub 查询、工具档位与 Web 侧栏，让会话获得结构化资料。 | 频繁审 PR 的开发者可用合成资料核统一回执。 |
| [Godot Bridge](#plugin-1334303936-root) | 以原生DSH工具启动/接管Godot实例，经游戏内TCP服务器执行运行态命令、截图和脚本。 | [Q05](../../plugins/smalldy--godot-bridge/INSIGHT.md#research-q05)可信副本/单操作者受限试用；核项目diff/实例/最终产物，不信stop或success字段替代验收。 |
| [Google One](#plugin-1419804459-root) | 将 Google 模型、Colab 工具和官方 Antigravity CLI 子代理分别接入 DSH。 | 先做单一已授权模型，不同能力共享与回退出口分别验收。 |
| [GraphFlow 的 DSH 集成](#plugin-1251045010-root) | 为 DSH 装配可读符号、编辑代码、运行命令和管理宏的 MCP 服务，并在提示匹配宏时添加上下文。 | [Q04](../../plugins/roarpeng--graphflow/INSIGHT.md#research-q04) 建议先观察。 |
| [Grove](#plugin-1229298801-root) | 以持久化图记录工程目标、工作项和证据，提供 CLI、MCP 及独立 DSH 适配器。 | 先用独立 CLI 小样本，不迁移生产任务；用第二会话核证据并确认项目定位。 |
| [HarmonyOS NEXT Skills](#plugin-1179983747-root) | 通过 DSH 单技能 provider 提供离线 HarmonyOS 资料导航及 DevEco/HDC 证据脚本。 | 可先试固定版本普通参考，自动化仅在无外部副作用测试页确认before/after；版本不明、敏感采集不可控或动作状态未知时停止，回官方资料/IDE与手工读回。 |
| [Harness Bus](#plugin-1418281101-integrations-dsh) | 为 DSH 注册 Harness Bus 技能，提供分派本机编程助手的命令入口。 | [Q03](../../plugins/leavewhite9088--harness-bus--integrations-dsh/INSIGHT.md#research-q03) 先用非敏感样例验证下游回执，找不到任务编号时改回单终端。 |
| [harness-github](#plugin-1343702731-root) | 为DSH提供GitHub仓库、PR、issue、CI与评审工具，通过gh或REST读取和操作，并提供工作流指引。 | 先观察，暂不依赖当前审批边界做日常写操作。 |
| [Hedgehog](#plugin-1307156567-root) | 为编码 Agent 安装角色与 Skill，并用 SQLite 构建图协调任务依赖、租约、范围验证和 Git 提交。 | 可弃置新仓一层任务，审verify命令与自动commit并保空index；不跑并发/外部core/目标worktree，状态或index不明先停执行者退手工清单与测试，见 [Q06](../../plugins/skyf0xx--hedgehog/INSIGHT.md#research-q06)。 |
| [HelloAGENTS](#plugin-1064776002-root) | 为AI编码CLI提供任务路由、质量Skill、项目知识、会话恢复和交付检查脚本。 | 有跨轮编码任务且愿维护计划的用户可在单宿主副本试用，先备份配置并核对真实验证日志；与项目规则冲突或只增加填表负担时退回原有AGENTS和CI。 |
| [Helm D](#plugin-1334304098-packages-helmd) | 为 DSH 提供安全分析工具、案例证据记录及相关工作流。 | [Q05](../../plugins/adwmc--helm-d--packages-helmd/INSIGHT.md#research-q05) 建议先观察并审阅完整行为，确认授权、独立备份和执行边界后再考虑隔离验证。 |
| [helm-d](#plugin-1334304098-root) | 面向 DeepSeek Harness 的安全分析工具与案卷项目。 | [Q04](../../plugins/adwmc--helm-d/INSIGHT.md#research-q04) 先确认授权和包来源，在隔离环境测试后再考虑接入；保持原始证据和敏感数据访问控制。 |
| [Hindsight Coding Agents](#plugin-1086419061-hindsight-integrations-coding-agents) | Host 将 prompt 前检索、轮停处理及显式工具绑定到会话工作区；共享客户端按标签枚举服务端 bank。 | 需要重复接手工程的开发者可只用隔离合成仓库核对回读。 |
| [iKanban](#plugin-1137545389-root) | 面向 OpenCode V2 的独立静态浏览器前端，提供项目、会话、审查、终端与多服务器管理。 | [Q03](../../plugins/isomoes--ikanban/INSIGHT.md#research-q03) 适合有OpenCode后端和网络配置能力者在可丢弃项目小范围试，先核当前服务器/会话及全局自动批准。 |
| [IllusionAgent](#plugin-1202726483-root) | 提供多模型 Agent 的命令行、网页界面、工具和扩展。 | [Q03](../../plugins/yuntaihua--illusion-agent/INSIGHT.md#research-q03) 先在隔离环境核工具允许与拒绝规则的优先级；不满足预期时停用对应模式。 |
| [iosdev-cn](#plugin-1005356138-root) | 提供面向中国区的 iOS 开发、构建、签名、测试、订阅与 App Store 上架流程 Skill。 | [Q03](../../plugins/kuangre123--iosdev/INSIGHT.md#research-q03) 先观察，只用于脱敏项目的只读差距清单。 |
| [iPolloWork](#plugin-1044010907-root) | 本地优先的多引擎 Agent 工作台，用于组织项目、任务、插件与可编辑产物，并接入 DeepSeek Harness。 | [Q04](../../plugins/devin-axis--ipollowork/INSIGHT.md#research-q04) 只用副本项目验证一次工作台会话，并保留原生入口。 |
| [J-Space Cognition Suite](#plugin-1308234922-root) | 用可选Skill模块与Python控制器维护长任务状态、源码映射和证据检查。 | [Q04](../../plugins/tiger3807861189--j-space-cognition-suite/INSIGHT.md#research-q04) 先在单个非关键长任务验证证据变化会被拒绝，再看维护负担是否换来少返工；短直接任务用轻量级别，不强行跑完整控制循环。 |
| [Jev 决策插件](#plugin-1391049410-root) | 在 DSH 扩展点调用 Jev 或 Luna Decisions，支持按需监督、筛选、导航和单次审批辅助。 | [Q04](../../plugins/luobosibing2--dsh-jev-plugin/INSIGHT.md#research-q04) 单独启用完成检查，用受控文本与独立验收判断收益，保留审批人工路径。 |
| [Kimi Plugin CC](#plugin-1211353708-root) | 把本机 Kimi Code CLI 接入 Claude Code、Codex 与 DSH，提供第二轮审查、修复及可追踪的任务控制。 | [Q04](../../plugins/linxule--kimi-plugin-cc/INSIGHT.md#research-q04) 仅在已有授权的 CLI 与受管钩子下试一份公开小 diff，钩子不匹配或发现不可复核就回原宿主手工查。 |
| [KimiX](#plugin-1180401969-root) | 基于 Kimi CLI 的命令行代理与脚本工作流，提供文件、命令及模型工具。 | [Q04](../../plugins/sikao-engine--kimix/INSIGHT.md#research-q04) 建议熟悉代码与命令的开发者先在非敏感副本试小任务，并自行核对实际检查结果。 |
| [Knit](#plugin-1371827207-root) | 为 DSH 提供按任务检索工作区文档与代码、展示命中理由和来源的侧栏及模型工具。 | [Q05](../../plugins/polinnizhong--dsh-knit/INSIGHT.md#research-q05) 只在可信合成目录做词法试用。 |
| [Knowledge Canvas](#plugin-1421924264-root) | DSH 侧栏编辑知识树，Host 注册工作区提示、操作时附加说明的 hook 和模型工具。 | 先以合成工作区对照插件来源、未审核标记及清除后的持久文件。 |
| [lark-agent-bridge](#plugin-1339469423-root) | 把飞书消息桥接到本地 DeepSeek Harness 会话，并将代理回复流式返回原会话。 | [Q03](../../plugins/bihangchi9-creator--lark-agent-bridge/INSIGHT.md#research-q03) 在专用群和隔离 profile 观察只读链路，[Q02](../../plugins/bihangchi9-creator--lark-agent-bridge/INSIGHT.md#research-q02) 的群授权范围和副作用需验证后再评估写权限。 |
| [leantoken](#plugin-1301161244-root) | 通过本地索引和 MCP 为开发 Agent 返回带 token 预算的仓库代码上下文。 | [Q03](../../plugins/morluto--leantoken/INSIGHT.md#research-q03) 以同模型同仓库做只读对照，先确认关键证据，再判断节省。 |
| [Ledger Memory](#plugin-1412857520-root) | 为 DSH 项目保存活跃台账、经验卡与交接资料，自动注入记忆并提供压缩胶囊和会话文本指针回读。 | 可备份V3非关键项目先核拒写/授权/stage和压缩回读，定期人工比对真实工作区；缺口出现暂停自动依赖，见 [Q04](../../plugins/18477514055--dsh-ledger-memory/INSIGHT.md#research-q04)。 |
| [LintLang for DeepSeek Harness](#plugin-1168980518-integrations-deepseek-harness) | 向 DSH 注册 LintLang 技能，按需引导审查代理指令、技能文件和工具定义。 | 仅在公开练习文件上试用。 |
| [LogicProbe](#plugin-1331586818-root) | 检查设计和代码主张，使用可执行模型分析状态、数据和结构，并比较验证报告。 | [Q04](../../plugins/amethystluna--logicprobe/INSIGHT.md#research-q04) 建议先在可核对源码的小状态机上试用，保存完整报告；映射无法确认或检查持续未决时回到既有审查和测试。 |
| [LoopX for DSH](#plugin-1255217938-packages-dsh-loopx-plugin) | 为 DeepSeek Harness 安装 LoopX Skill，在当前会话续办经 LoopX 许可的任务，并显示 GoalBar 与工作区面板。 | [Q04](../../plugins/loopx-project--loopx--packages-dsh-loopx-plugin/INSIGHT.md#research-q04) 先用关闭额外模块的独立 profile 试一个无外部副作用的任务。 |
| [Martty](#plugin-1333365124-npm) | 提供Martty原生painter启动、DSH插件入口、ACP会话连接池及Harness安装管理的npm子包。 | [Q05](../../plugins/openma-ai--martty--npm/INSIGHT.md#research-q05) 观察可信单Harness启动并做双会话/拒配置/安装取消测试，失败保设置回原CLI。 |
| [Martty](#plugin-1333365124-root) | Rust原生Agent TUI，以ACP连接DSH或其他agent，Node Cordis组合会话视图、命令和插件。 | [Q05](../../plugins/openma-ai--martty/INSIGHT.md#research-q05) 观察可信单Harness副本任务，验证会话与本地权限后再扩范围；故障回原CLI核实际状态。 |
| [Matt Pocock 技能集 DSH 适配](#plugin-1335576026-root) | 把 Matt Pocock 的工程技能集注册到 DSH，支持技能发现、按需加载和相对参考文件。 | 已有DSH和项目验收惯例的开发者，可先在独立分支加载一项澄清技能，检查候选、参考和用户确认是否正常。 |
| [Matt Skills Deck](#plugin-1336488925-root) | 在 DSH 中提供内置工程 Skill、工作区任务面板和工单交接，支持不同 Tracker 后端。 | 先用隔离 Profile 和只读测试仓库验证一个工单交接，发现引用或权限不一致就回到原 Tracker。 |
| [MC Mods Dev Bridge](#plugin-1426070939-root) | 驱动真实 Minecraft 服务端与客户端运行场景 JSON，采集探针证据并覆盖 Fabric、Forge、NeoForge。 | 适合维护 MC 26.3 多 loader 模组、已有合法实例且能承担真实进程成本的团队观察；先只做 preflight 和一个 smoke 场景，验收 teardown、证据目录、/mods 双侧一致与端口恢复。 |
| [MCP Hub DSH 插件](#plugin-1253348207-root) | 在 DSH 会话清点多客户端 MCP 配置、提示静态规则及提供指定服务连通性状态。 | [Q03](../../plugins/jiale-cheng-ning--mcp-hub/INSIGHT.md#research-q03) 先观察静态清点与审计，主动探测只面向明确获准的可信配置。 |
| [MCP Manager Plus](#plugin-1373746790-root) | 在 DSH 设置页查看、添加和配置 MCP 服务，将改动保存到用户补丁层。 | 在隔离配置保留补丁及绑定副本，先验证改名和只读调用，再考虑日常使用。 |
| [Mem9 for DSH](#plugin-1175756746-dsh-plugin) | 为 DSH 代理提供跨会话记忆查询、写入和记录管理工具。 | 先比较长短两种回复下的例外条件，再核对远端记录。 |
| [Memmy Memory DSH 适配器](#plugin-1302496224-memory-adapters-dsh) | 将 DSH 会话接入 Memmy Memory，支持历史召回、回答捕获和主动检索。 | 先用无敏感内容的小会话分别核对召回和服务端的完整记录；无法确认私包加载或写回时沿用人工查询。 |
| [MemOS Local Plugin](#plugin-1014729376-apps-memos-local-plugin) | 为 DSH 等宿主提供本地记忆、按轮召回和后台捕获的多宿主插件。 | 按 [Q05](../../plugins/memtensor--memos--apps-memos-local-plugin/INSIGHT.md#research-q05) 用非敏感项目做可核对纠正，对比手工笔记。 |
| [Midscene Bridge](#plugin-1374007757-plugins-dsh-midscene-plugin) | 让 Midscene 的受控界面测试通过本地桥复用 DSH 模型，支持职责选模与图像请求。 | [Q04](../../plugins/fnosp--fnos-dsh--plugins-dsh-midscene-plugin/INSIGHT.md#research-q04) 给出主机可控和合成页面的本地对照。 |
| [Minecraft Dev](#plugin-1336062434-root) | Minecraft 开发技能与工具集，用契约、清单审计和错误归属辅助多分片集成。 | 可试用临时虚拟项目的契约、brief 与 dryRun，只喂合成日志；不开 Codex、不启动 Gradle，不使用真实仓库。 |
| [Minke](#plugin-1334714311-root) | 基于 DeepSeek Harness 的本地桌面工作区，整合会话、文件、终端与共享浏览器。 | 首次成本比小插件更大：下载匹配OS架构的完整客户端，迁移或配置模型凭据、工作区和插件，确认其内嵌DSH版本；源码开发还需pnpm、Electron及多workspace产品包构建。 |
| [MisakaNet](#plugin-1224734286-root) | 把公开故障经验的检索和浏览接入 DSH，支持按具体线索读取。 | 先以无敏、已知答案的公开故障做查询与人工来源对照。 |
| [MoA+](#plugin-1441940319-root) | 为 DeepSeek Harness 提供项目多 Agent 协作，包括持久 Worker 会话、共享上下文、直接通信和独立复核。 | 持谨慎观察。 |
| [Mobius](#plugin-1273324178-root) | 以项目工作台连接团队、编码 Agent、模型与设备，组织会话、任务、知识和执行记录。 | [Q03](../../plugins/nutshellai-tech--mobius/INSIGHT.md#research-q03)正式团队多设备场景observe，先独立做两用户/权限/文件与真实终止恢复矩阵。 |
| [model-usage-plugin](#plugin-1334569518-root) | 在DSH Web设置中展示模型token、估算费用、工具指标、使用趋势与DeepSeek账户余额，并从会话日志补充历史日账。 | 先观察。 |
| [Morning Star Harness](#plugin-1174622182-root) | 为多个编码宿主提供计划、角色分工、工作流状态与交付流程。 | [Q05](../../plugins/btspoony--mstar-harness/INSIGHT.md#research-q05) 建议先在隔离仓库使用小任务，核对实际宿主策略、身份和独立审查；退化或授权不符时暂停。 |
| [Multi-root Workspace](#plugin-1366469793-root) | 在一个 DSH 会话登记多个项目目录，按目录配置只读、读写或继承权限。 | 先在兼容环境添加只读样例目录，不能确认有效范围时恢复原配置和分会话操作。 |
| [Multica DSH Runtime](#plugin-1331025830-root) | 为Multica提供DSH单次JSONL执行、模型发现、会话续接与协作取消桥接。 | [Q03](../../plugins/multica-ai--dsh-multica-runtime/INSIGHT.md#research-q03) 专用profile最小工具先核协议和停止。 |
| [Odai](#plugin-1185828998-root) | 提供代理任务治理技能、可选职责路由及独立命令行运行时。 | [Q04](../../plugins/orziz--odai/INSIGHT.md#research-q04) 建议先在隔离项目以只读任务核实；宿主权限或配置恢复不明时暂停路由安装。 |
| [odai-dsh-plugin](#plugin-1185828998-dsh-plugin) | 为 DSH profile 提供 Odai 职责路由、治理和控制中心。 | [Q04](../../plugins/orziz--odai--dsh-plugin/INSIGHT.md#research-q04) 先在隔离 profile 与合成数据上核对 guard、路线、证据和退出；任一边界不符时恢复宿主原配置。 |
| [Oh My DSH](#plugin-1363525420-root) | 面向固定 DSH 宿主版本的增强插件，提供工具结果缩减、原文回查和任务工作流。 | [Q01](../../plugins/gulagala001--oh-my-dsh/INSIGHT.md#research-q01) 需要反复读取源码且已有匹配 DSH 的用户，可先在独立 profile 观察任务副本。 |
| [Oh My DSH Slim](#plugin-1343815757-root) | 为 DeepSeek Harness 提供可配置的后台专家预设与多席议会，可为角色选择模型及工具。 | [Q04](../../plugins/ninipa--oh-my-dsh-slim/INSIGHT.md#research-q04) 先用只读任务，核对提示、结算和内容，再判断扩展。 |
| [Oh-DSH](#plugin-1330531961-root) | 围绕同一 DSH runtime 提供 Desktop、Web、TUI 发行表面及带预览/恢复的插件市场。 | 保持观察；熟悉DSH且有跨端需要者可主动用独立根做临时工程验证。 |
| [oh-my-deepseekharness](#plugin-1379204512-root) | 为 DeepSeek Harness 提供多代理编排与工具接入。 | [Q04](../../plugins/1225sakura--oh-my-deepseekharness/INSIGHT.md#research-q04) 用受限预算在隔离项目试只读委派，核结果与成本；服务降级时回原生流程。 |
| [oh-my-dsh](#plugin-1333125623-root) | 按独立 ESM 插件组织的 DSH 能力库，涵盖研究、编排、守卫等扩展示例。 | 观察：维护者围绕一明确缺口读一包，固定宿主后在隔离profile核真实任务、缺服务和取消，保留原宿主退路。 |
| [oh-my-dsh](#plugin-1334023333-root) | 为 DeepSeek Harness 提供精选插件组合、Web 与非交互 profile，以及安装、更新和回滚启动器。 | 仅在安装、修复与启动前建立并核对独立 DSH_HOME 的条件下试用。 |
| [OMA for DeepSeek Harness](#plugin-1145914675-integrations-dsh) | 在 DSH 中使用 OMA 项目技能，将工具调用前后和回合停止事件接入 OMA 校验。 | 在已有规则且可回滚的副本验证一次允许、拒绝与失败，再核对停止告警和实际验收结果。 |
| [OPC-Nexus](#plugin-1318562243-root) | 以 Hermes 项目对话和 Electron 工作台组织数字员工的计划、审批、派工、产物验收与交付。 | [Q03](../../plugins/h4dex--opc-nexus/INSIGHT.md#research-q03) 对正式复杂交付先observe；待小项目走通真实多员工、独立验收、返工／取消／崩溃恢复和退出，再判断迁入。 |
| [open-record-replay](#plugin-1276135867-root) | 在 macOS 记录桌面操作并为 Agent 技能创建整理证据包。 | [Q03](../../plugins/humblebanana--open-record-replay/INSIGHT.md#research-q03) 用合成流程录制，单独验证并检查证据后再交接。 |
| [OpenBitFun Agent 工作区](#plugin-1147866277-root) | 独立 Agent 工作区，支持跨设备控制、远程工作区与可选 DSH 会话。 | 用测试账号和可回滚仓库先跑一次短任务，再从第二设备核对任务 ID 与审批。 |
| [opencode2dsh](#plugin-1350368388-packages-plugin) | 为 DeepSeek Harness 提供 OpenCode Zen 模型适配与可选的本地 OpenCode 委派。 | 有资格和兼容证据前维持观察。 |
| [OpenDesign](#plugin-1223170290-root) | 连接编码 Agent、设计系统、原型预览和团队反馈的独立设计工作区。 | [Q05](../../plugins/nexu-io--open-design/INSIGHT.md#research-q05) 先核独立客户端环境和 DSH probe，限定一份本地 HTML 与副本，不启云同步；逐次核运行是否截断、文件/manifest 和视觉结果。 |
| [OrcaReplay](#plugin-1350419329-root) | 外置 CLI 调试工具，记录 Agent 请求、工具和文件变化，支持模型响应回放、检查点分叉与模型比较。 | 先用可丢弃、无真实秘密的项目做严格回放，只把匹配视为协议重现；分叉需另看真实任务质量与费用。 |
| [Ouroboros](#plugin-1133901637-root) | 用访谈生成验收规格 Seed，再将机械检查和模型审阅投影为验收结果的 Python 工作流工具。 | [Q01](../../plugins/q00--ouroboros/INSIGHT.md#research-q01) 选择已有可执行测试的小改动，[Q04](../../plugins/q00--ouroboros/INSIGHT.md#research-q04) 在独立低权限副本先确认项目命令，再冻结经签认的 Seed。 |
| [Perfect Web Clone](#plugin-1128708803-root) | 以Skill驱动宿主编码Agent，配套网页采集、分区和量化工具；root提供DSH shim，但分进程CLI活动工作区与综合门控是采用前必须核实的断点。 | 先观察。 |
| [phi](#plugin-1321152436-root) | 提供终端编码、权限控制、子 Agent、扩展和按需 MCP 工具发现的独立 Go 客户端。 | [Q04](../../plugins/pulseaiclub--phi/INSIGHT.md#research-q04) 先在可信只读MCP任务中对照试用，保留真实权限配置；漏用工具、拒绝失配或总负担上升就回原客户端。 |
| [PictureReader](#plugin-1335660277-root) | 为 DSH 提供截图分析、OCR、视觉路由、文档转图和本地图像编辑。 | 先观察无敏感图片，若数据出站无法确认则使用原生手工或本地 OCR。 |
| [Pilot Harness](#plugin-1336793734-root) | 将 DSH 底座组合为 Electron 桌面客户端与独立界面插件，提供模型配置和工作区 Files 侧栏，真实文件操作需另核目标与并发边界。 | 复制workspace、独立资料目录先只读浏览和插入草稿路径；写操作/模型权限另核，界面目标或写结果不清先停，见 [Q05](../../plugins/op7418--pilot-harness/INSIGHT.md#research-q05)。 |
| [Plan Lattice](#plugin-1334504487-root) | 在 DSH 历史替换后恢复原生任务依据，并可显式启用完整执行门禁。 | 先用作者公开稳定包/候选在相同 DSH 版本隔离试点，重点比较替换后权威保真和门禁对合法写入的影响；无需把 rc.8 或机制比例当生产收益，详见[Q03](../../plugins/1052326311--dsh-plan-lattice/INSIGHT.md#research-q03)。 |
| [Plugin Fast Adapt](#plugin-1432270473-root) | 为 DSH 插件维护提供版本兼容扫描、宿主环境诊断、冒烟和脚手架，含 CLI 与宿主工具。 | [Q04](../../plugins/taxueseek--plugin-fast-adapt/INSIGHT.md#research-q04) 先用静态对照，保留已知真实宿主验收。 |
| [Plugin Manager](#plugin-1333152408-packages-plugins-plugin-manager) | 在 DSH Web 商店浏览目录、查看兼容信息并调用官方 CLI 安装和更新插件 | [Q04](../../plugins/whyihaveyou--dsh-suite--packages-plugins-plugin-manager/INSIGHT.md#research-q04) 建议观察，先读目录并手工固定spec在隔离profile安装。 |
| [plugin-team-board](#plugin-1333152408-packages-plugins-plugin-team-board) | 为同一 DSH 进程提供共享任务服务、五个任务工具和三列看板，并保存任务快照。 | 先观察并核查旧依赖与路由边界，不把claim当锁、done当验收；重要任务继续用已有可靠流程。 |
| [Ponytail DSH 精简审查技能](#plugin-1335596504-root) | 在 DSH Profile 装入可按需调用的过度工程审查技能。 | 用有意保留一处稳定接口和一处冗余封装的 diff，对照维护者手工审查。 |
| [PTC Plus](#plugin-1340773604-root) | 面向 DeepSeek Harness PTC 模式提供绑定会话的交互式运行空间。 | [Q04](../../plugins/muyuanjin--dsh-ptc-plus/INSIGHT.md#research-q04) 先观察完全可弃的无副作用计算。 |
| [QA Skills](#plugin-1278843763-root) | 提供跨宿主测试工程 Skill 集合，组织需求、策略、用例、执行证据、回归与报告。 | 从一项明确需求或单阶段开始，提供真实基线、环境和账号，保留原测试清单对照。 |
| [RainSkills](#plugin-1237266636-root) | 在多种 Agent 中提供 Rainbond 部署、排障与交付验证流程，DSH 包注册引导 Skill。 | 仅在测试租户验证一个应用，先回读权限，未知写入先查询，最后检查目标 API。 |
| [rdd-explore](#plugin-1222692871-dsh-dsh-rdd-explore) | 为 DSH 提供代码探索缓存查询、子代理派遣和模型目录。 | [Q03](../../plugins/yaphethayate--coderdd--dsh-dsh-rdd-explore/INSIGHT.md#research-q03) 以非敏感项目核权限与端点，结果回源码验证；不满足条件时退回原生搜索。 |
| [REA](#plugin-1209966933-root) | 通过终端或 MCP 调查原生二进制、JavaScript、Electron、.NET 与网站，输出分析证据及限制。 | [Q04](../../plugins/morluto--rea/INSIGHT.md#research-q04) 有兼容环境和已知自有样本时，可在隔离 home 试用。 |
| [Rotifer Protocol](#plugin-1188590713-plugins-rotifer) | 为 DSH 提供 Rotifer 技能及 MCP 接入，辅助发现、比较和管理 Gene。 | [Q05](../../plugins/rotifer-protocol--rotifer-playground--plugins-rotifer/INSIGHT.md#research-q05) 先在隔离仓库只读核查并独立备份；未经授权或来源不可审时停止。 |
| [RoundTable](#plugin-1342524723-root) | 在 DSH 会话中组织多专家圆桌、汇总和人工评审。 | 以小预算、两节点和非敏感任务试验，用户核对原文并承担最终决策。 |
| [Ruflo](#plugin-995029641-root) | 独立CLI/MCP协调工具，登记角色和任务、路由模型请求并集中记录状态与策略。 | [Q05](../../plugins/ruvnet--ruflo/INSIGHT.md#research-q05)观察；确认需要时私有stdio/隔离副本最小请求，分别核状态/响应/物理worker/独立产物。 |
| [See Wxapkg](#plugin-1146519069-root) | 自托管微信小程序 wxapkg 静态恢复工具，提供解密、解包、工程整理与结果报告。 | [Q04](../../plugins/leslie-sss--seewxapkg/INSIGHT.md#research-q04) 只在受控环境用自有样本试阅读恢复工程，先查诊断保留和报告，停止于等价保证不足的任务。 |
| [Sessions Insight](#plugin-1427788427-plugins-sessions-insight) | 在 DSH Web 中按项目查看 Claude Code、DSH 与 Codex 会话上下文，支持搜索、交接及会话管理。 | 试用限定独立可信本地Host及脱敏三源副本，只浏览/搜索并核原客户端。 |
| [sieve 开发工作区](#plugin-1404374196-root) | 包含 dsh-sieve 上下文处理插件与 Web 面板的开发工作区。 | 仅把根仓库作为维护和研究资料，先确认需要后端还是Web包，再阅读子包补丁与版本范围；不要把根URL交给用户当作完成安装。 |
| [sivtr](#plugin-1215961903-root) | 采集并搜索终端输出与 Agent 会话，提供 CLI 和 MCP 访问。 | [Q04](../../plugins/ariestar--sivtr/INSIGHT.md#research-q04) 先用隔离记录检查采集、权限与查询；不接受数据边界时停用相应采集或共享。 |
| [SkillHub for DeepSeek Harness](#plugin-1178833585-plugins-dsh) | 在 DSH 中浏览、安装与管理 Skill，并通过账户功能查看命名空间、成员和上传。 | [Q04](../../plugins/iflytek--skillhub--plugins-dsh/INSIGHT.md#research-q04) 先用公开测试候选，只审阅并观察合成同名样本。 |
| [Skills-Link](#plugin-1208725464-root) | 以共享目录、符号链接或 Junction 在多个 AI App 间组织本地 Skill，并提供可选 Git 同步与规则同步入口。 | [Q03](../../plugins/shanliuling--skills-link/INSIGHT.md#research-q03)复制路径关Git试少量可信Skill，先验失败恢复，再考虑真实App和显式远端。 |
| [sofagent audit（DSH 子插件）](#plugin-1273149259-engine-dsh-plugins-cordis-plugin-sofagent-audit) | 将 sofagent 审计、危险命令检查、调用留证和任务验收接口接到 DSH 事件。 | 观察并保留外部CI，在单项目测试副本先测缺包/缺身份/失败验收，不能作为唯一交付门。 |
| [SpecFusion](#plugin-1156210476-root) | 聚合中文开放平台 API 文档，提供跨源搜索、全文与摘要读取，并附带 Agent Skill 和 DSH 接入。 | [Q04](../../plugins/wxkingstar--specfusion/INSIGHT.md#research-q04)以公开已知问题小范围试用，指定平台和模式，全文对照厂商原页后再写代码；错误来源、陈旧字段或服务失败时退回官方站，管理令牌未核不对外自建。 |
| [STM32 固件技能 embed](#plugin-1424277127-root) | 将 STM32 固件生成技能、引脚和接线表要求以及静态检查脚本带入 DSH。 | [Q03](../../plugins/wdcjx--embedded-programming/INSIGHT.md#research-q03) 选已有参考报告的离线副本，先核对文件清单和警告。 |
| [StrataGate AgentMemory](#plugin-1329972465-root) | 让跨会话的项目记忆进入 DSH 请求，附带检索证据回执及后台整理。 | 频繁切换 DSH 会话并需要确认旧决定的开发者，可以先在隔离测试项目找回一条有明确更正的合成决定。 |
| [Subagent Director](#plugin-1334139750-root) | 用角色卡组织 DSH 子代理，并为主协调器设置独立工具和生命周期。 | 先研究卡片和只读任务，实际 guard 或回执未确认前保持观察。 |
| [SumSec-Skills](#plugin-1207705027-root) | 按插件整理中文写作、开发工具及其他 Agent Skill，并提供多宿主入口。 | [Q03](../../plugins/summersec--sumsec-skills/INSIGHT.md#research-q03) 在隔离 profile 审查所需 Skill、安装副作用和原配置；发现冲突时停止加载并恢复。 |
| [Supergraph](#plugin-1232531989-root) | 为编码 Agent 集成工程工作流、代码图上下文和协作工具，包含 DSH Host 与客户端接入。 | 在隔离 Profile 只试一个项目的扫描，核对图结论与实际改动；失败即回到 Git diff 与测试。 |
| [Superpowers DSH](#plugin-1333750613-root) | 为 DeepSeek Harness 提供移植自 Superpowers 的规划、调试、测试驱动和协作技能。 | 先在非生产任务中仅使用匹配的一项技能，按仓库规则复核实际行为。 |
| [TapTap DSH Maker](#plugin-1074165057-packages-dsh-maker) | 将 TapTap Maker MCP、工作流与功能技能以及固定 CLI 路径接入 DSH 的 bundle 插件。 | [Q03](../../plugins/taptap--instant-games-open-mcp--packages-dsh-maker/INSIGHT.md#research-q03) 备份profile并确认L1/L2不重复，核实际Maker0.0.32入口；先显式target_dir读取状态。 |
| [TapTap Open API MCP](#plugin-1074165057-root) | 为 TapTap 小游戏和 H5 提供文档、应用与排行榜管理、H5 上传和当前游戏相关操作的 MCP 服务器。 | [Q03](../../plugins/taptap--instant-games-open-mcp/INSIGHT.md#research-q03) 先在独立缓存与测试工作区用本地stdio查指南和状态，区分根Open API与Maker。 |
| [TeamLead](#plugin-1457403444-root) | 在 DSH 把目标拆成有依赖的子任务，记录运行、核验声明产物并支持按运行恢复。 | [Q04](../../plugins/littlechenliya--teamlead/INSIGHT.md#research-q04) 建议以小型只读任务试用，先核对权限门控及费用，再按原本的规则验收子任务结果。 |
| [Terrain](#plugin-1269057665-root) | 独立桌面与CLI将仓库知识、Agent工具和Git漂移组织到一起；文档完整、资料同步和回答正确是不同判据，Ask还可自动准备并写知识资产。 | 复制允许处理的仓库，先生成少量知识并核源码定位/更新；明确接受Ask准备写入及模型路由，环境安装另按选择评估，见[Q04](../../plugins/sopaco--terrain/INSIGHT.md#research-q04)、[Q05](../../plugins/sopaco--terrain/INSIGHT.md#research-q05)。 |
| [Thinking Guard](#plugin-1419615061-thinking-guard) | DSH pre-step 钩子扫会话尾部，对重复片段启发式分级，支持诊断与有限的折叠动作。 | 长任务维护者可先用合成样本做干跑。 |
| [Tiana for DSH](#plugin-1459594213-root) | 在 DeepSeek Harness 中浏览和克隆应用模板、预览本地项目，并管理 TianaCloud 站点与空间。 | 已有 Tiana 账号且经常改造模板的团队，应先建立独立隔离环境并审核工具、Skill 与模板的实际发布来源，再验证目录、会话和预览。 |
| [Unity Plugin for DeepSeek Harness](#plugin-1349900532-root) | 把 Unity CLI 和正在运行的 Editor 接成 DSH 工具，支持状态、命令、C# 和配置。 | [Q05](../../plugins/opdsh--unity-plugin/INSIGHT.md#research-q05) 在可销毁项目和最低权限宿主只验收 status/list。 |
| [Upstash Agent Skills](#plugin-1190568968-root) | 为 DSH 加载 Upstash 产品技能并接入外部 MCP 服务。 | [Q04](../../plugins/upstash--skills/INSIGHT.md#research-q04) 在隔离账号中检查权限、数据与费用，退出时分别处理凭据和资源。 |
| [VibeSkills](#plugin-1164005541-root) | 通过本地 Skill 候选审计、分阶段需求与计划、模块执行及交付验收组织复杂任务。 | 在已列的宿主中选独立 Skill 根，仅用两模块的可丢弃任务核对原文、阶段停点和产物。 |
| [Vision Router](#plugin-1333446374-root) | DSH Host 装配图像路由和工具，以会话投影保存文字线索，同时可选择在受支持平台装本地 OCR。 | 常做截图验收的开发者可以用一张合成图核对显示与证据。 |
| [wb-exec](#plugin-1435213113-root) | 将有明确范围的编码任务交给 WorkBuddy 等本机 CLI 执行，并返回结构化结论和可审阅的 Git 补丁。 | [Q04](../../plugins/luminousyyh--skill-wb-exec/INSIGHT.md#research-q04) 建议已安装执行器的团队先选允许 worktree 的测试仓和一条可复核任务。 |
| [WeSight](#plugin-1232030145-root) | 为多种本地编码Agent提供桌面聊天、文件变化、配置与运行指标工作区。 | 已有多CLI需求的开发者可先用一个已有引擎在副本仓库试用，核对权限、文件与中断状态；若配置资源负担高于切换便利，或要求各引擎同等审批而未证实，就退回原CLI与编辑器。 |
| [WildCrane for dsh](#plugin-1296090089-plugins-dsh) | 把会话目标交给本机 WildCrane，继续讨论、修订或实施已有任务。 | 暂保留任务网页，能核实运行端、登录和任务归属后再评估只读讨论。 |
| [Witness（dsh-verify）](#plugin-1335843750-root) | 用可复跑 JSON 浏览器断言检查网页行为，并输出逐步报告与截图 | 已有明确标准的开发者先在localhost用正确/故意错误断言试用，回读实际URL和报告；未审spec或基线不能放行，Host阻塞或目标不符退回CLI/手写Playwright。 |
| [WorkBuddy + Trae + Qoder Connect](#plugin-1407165036-root) | 聚合 WorkBuddy、Trae CN 和 Qoder CN 模型渠道、凭据状态、额度与签到面板。 | 观察并先修停用过滤/核凭据；后续关闭自动签到，单账号区域与项目副本核已知工具结果，异常回原客户端。 |
| [working-activity](#plugin-1309769324-root) | 为 pi 与 DSH 提供实时工具活动、模型自述、耗时和收尾统计的工作状态行。 | [Q04](../../plugins/ccch1mneyyy--working-activity/INSIGHT.md#research-q04) 先仅事件模式，以工具日志为事实核对；若增加干扰或误导，回宿主原状态。 |
| [WSL rclone 查询工具](#plugin-1381859181-root) | 在 DSH 中查询 rclone 远程名称、目录条目与用量配额。 | [Q04](../../plugins/173787247--dsh-wsl-rclone/INSIGHT.md#research-q04) 先明确非空远程名单，再验证合成目录的允许、拒绝和截断。 |
| [xskill](#plugin-1235225511-root) | 从编码 Agent 执行轨迹提取与分发可复用 Skill，包含 DSH 轨迹和安装适配。 | 保留人工 Skill 流程；仅用合成样本评估数据范围、版本及清理路径。 |
| [Yugoo Design](#plugin-1392287958-packages-dsh) | 为 DSH 组合设计面板、结构化知识和 Web 应用设计套件，支持会话内迭代。 | 用一个字段检验保存、重开与会话交接，无法核对项目归属就停止并恢复副本。 |
| [ZeroToken Skill](#plugin-1222262862-root) | 提供面向 Agent 的简洁输出、渐进读取与平台适配规则。 | [Q04](../../plugins/phoenixlucky--zerotoken-skill/INSIGHT.md#research-q04) 先比较宿主规则并检查脚本副作用；复杂或需完整证据时按 [Q03](../../plugins/phoenixlucky--zerotoken-skill/INSIGHT.md#research-q03) 停止压缩。 |
| [会话导航器](#plugin-1423550179-root) | Cordis 插入会话导航 Host API，Web 侧栏动作打开使用原生会话索引和插件旁路文档的管理面板。 | 先以多工作区临时会话验证只读定位。 |
| [全局 MCP & Skill](#plugin-1422100577-root) | Cordis Host 托管集中的注册表和工具，Web 侧栏面板显示状态与配置。 | 维护多份 MCP 配置的人员可对照离线合成服务的状态。 |
| [千星沙箱知识工具箱](#plugin-1333298104-root) | 在 DSH 会话查询千星沙箱的节点、指南和客户端脚本资料。 | 用有出处的客户端问题试查，拿不到匹配正文便回查原文。 |
| [古法编程](#plugin-1446450648-root) | 在 DeepSeek Harness 中提供带 Monaco 编辑器、文件树、Git 与终端的工作台，并停靠原生会话。 | [Q04](../../plugins/liujiangnanchenjbguo--dsh-gufa-code/INSIGHT.md#research-q04) 以合成工程试编辑，先核对文件和宿主会话再考虑大项目。 |
| [喵缓存账单](#plugin-1343002927-root) | 在 DSH 上下文圆环弹层展示缓存命中、未命中与输出费用，以及逐步、每轮、会话合计和历史花费曲线。 | 单脱敏会话、已知provider固定实际价，先逐步手算，再观察曲线；不自动换窗或用参考价报销。 |
| [嘟嘟（Dudu）](#plugin-1454103024-host-dudu-plugin) | 把议题、DSH 工作区会话和负责人回复关联起来，展示待答与运行进度。 | [Q03](../../plugins/weiwenhao--dudu--host-dudu-plugin/INSIGHT.md#research-q03) 当前保持观察，试用前必须证实只读与外联隔离。 |
| [子 Agent 监控面板](#plugin-1334055906-root) | 在 DSH Web 侧栏和浮动看板展示当前会话直接子 Agent 的状态、用量与上下文估计。 | 先在隔离profile用两个直接子任务、一个孙任务和一次失败/重启检查层级及unknown，再回具体会话核对结果。 |
| [嵌入式工作台](#plugin-1276714299-root) | 为嵌入式 C/C++ 开发提供按需技能，并在 DSH 首个模型步注入计划核查提醒。 | [Q04](../../plugins/amethystluna--embedded-workbench/INSIGHT.md#research-q04)先在可回滚任务中手动加载匹配领域Skill，核对同版编译和复现结果，再决定是否启用提醒；格式齐全但无证据时停止使用其结论。 |
| [提示词与错误经验面板](#plugin-1418691015-root) | 在会话标题栏编辑全局和会话提示词，并审核模型自报错误的经验草稿。 | [Q04](../../plugins/1015677515--dsh-prompt-errornotes-desk/INSIGHT.md#research-q04) 先只采用经核实的合成教训。 |
| [文件检索](#plugin-1334015817-root) | 在 DeepSeek Harness 会话侧栏浏览工作区，按名称或内容检索文件，并预览、引用或编辑文本。 | [Q04](../../plugins/jiyr0119--dsh-workspace-explorer/INSIGHT.md#research-q04) 建议在可回滚的非关键项目用相同文件验证查找、行号和写回。 |
| [文渊阁](#plugin-1451414511-root) | 给 DSH 增加并行项目、成员任务、归属与验收账本，支持递延唤醒。 | 现阶段观察接受与恢复行为。 |
| [无限五代 IG5](#plugin-1335211378-root) | 工作台提供按目标浏览历史审核记录的页面。 | [Q03](../../plugins/minglink--dsh-infinite-gen-5/INSIGHT.md#research-q03) 只读审核沿用独立档案，遇到证据缺口要求提交方补齐，不为查询安装完整工作台。 |
| [智能 UI](#plugin-1411325562-root) | Host 提供 Skill、文件存储与经会话校验的状态 API；Web 通过 DSH 助手输出槽渲染交互式回答。 | 重复调整单一公式的 DSH 用户可用合成账单对照。 |
| [梁神模式](#plugin-1335248751-packages-dsh-liangshen) | 在 DSH 提供梁神预设，将首阶段双工具切换到后续 Code Mode。 | 先在隔离 home 观察预设文件和请求边界。 |
| [模型接力](#plugin-1415863200-root) | 把候选队列包装成模型，提交前切换并按会话/模板隔离，另有全局自动继续；停止与终态需核。 | 观察：先修/验失败终态和关闭/等待语义，限定可回滚任务与候选，再对照正确产物、人工和全成本；发生越过停止/重复/账实不符即查未决后回退，见[Q06](../../plugins/airisey--dsh-model-failover/INSIGHT.md#research-q06)。 |
| [游戏工作室预设包](#plugin-1445929794-root) | 将游戏开发工作流组织成总控、设计、测试等宿主角色预设。 | 仅用无写权限的样例项目试写计划，不能隔离技能目录时保留手工模板。 |
| [边做边压 Live Compact](#plugin-1444141525-root) | 为 DSH 长会话提供本地上下文提取、原文备份和模型摘要。 | [Q02](../../plugins/tranquillitatis-lab--dsh-live-compact/INSIGHT.md#research-q02) 仅在保有独立原文的测试会话中检查两类失败，不把压缩副本当唯一档案。 |
| [飞书 DSH 机器人](#plugin-1333496313-root) | 将 DSH 接入飞书私聊、群聊和话题，支持任务状态、通知与审批交互。 | 先用假渠道、无写权限的测试工作区核对隔离、账本和批准条件。 |
| [鲸屿 Whale Isle](#plugin-1333141598-root) | 基于 DeepSeek Harness 的社区桌面客户端，整合对话、文件预览、终端与 Git。 | [Q04](../../plugins/chisaalter--whaleisle/INSIGHT.md#research-q04)熟悉DSH者用备份/副本工作区核home与退出重开，异常停更新回官方CLI/Web对账。 |
| [鲸鱼女仆 UI 根工程资源](#plugin-1334800188-root) | 提供鲸鱼主题项目的中英文安装/开发文档，以及委派子插件构建、测试和检查的根命令。 | 作为只读工程资源先定位子包/profile与发行证据，不把根装为主题。 |

<a id="plugin-1377185339-root"></a>

## [@240xu/dsh-session-lazy-view](../../plugins/240xu--dsh-session-lazy-view/INSIGHT.md)

[![npm 30d 1,359](https://img.shields.io/static/v1?label=npm+30d&message=1%2C359&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@240xu/dsh-session-lazy-view) [![最新发布 2026-10-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@240xu/dsh-session-lazy-view)

> **用途**：面向排查超大会话最后发生了什么的Harness维护者。合格输出是可追溯到会话和seq的最近事件，而非替代完整轨迹或修改会话；原办法为完整解压后检索。多帧格式使读取尾窗口具有针对性增量，旧单帧没有同等收益。

> **亮点**：多帧尾部读取把“找最近事件”从完整解压拆成有界窗口查看，并把seq、turn和遮蔽投影组合为只读诊断入口；收益依赖多帧文件与局部问题，不代表全文检索有界。参见[Q01](../../plugins/240xu--dsh-session-lazy-view/INSIGHT.md#research-q01)、[Q02](../../plugins/240xu--dsh-session-lazy-view/INSIGHT.md#research-q02)。

> **思考**：“惰性”仅对tail和fast统计成立，搜索/全统计先分配文件大小buffer；搜索匹配文本化后最多2000字且有500帧上限。路径防护是词法normalize前缀，未解析realpath，因此不能把根目录边界称为抗符号链接隔离。参见[Q03](../../plugins/240xu--dsh-session-lazy-view/INSIGHT.md#research-q03)。

> **建议**：可把搜索改为带文件身份与大小边界的逐帧流式游标，返回已扫字节/seq及截断原因，缓存只绑定不可变前缀。对照当前实现用追加、截断、超大帧和长文本测峰值内存与漏检；内存未降或漏检上升则否定，维护索引成本也须计入。假设未验证。参见[Q05](../../plugins/240xu--dsh-session-lazy-view/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/240xu--dsh-session-lazy-view/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1345209661-packages-dsh-tech-lead"></a>

## [@240xu/dsh-tech-lead](../../plugins/240xu--verdict-engine--packages-dsh-tech-lead/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/240xu/verdict-engine)

> **用途**：已有 DSH 工程代理希望对状态、证据、计划和评审材料做重复、可复核的规则检查。

> **亮点**：将工程治理规则变为可反复调用的只读函数，辅助发现已提供材料的不一致。详见[Q01](../../plugins/240xu--verdict-engine--packages-dsh-tech-lead/INSIGHT.md#research-q01)、[Q02](../../plugins/240xu--verdict-engine--packages-dsh-tech-lead/INSIGHT.md#research-q02)。

> **思考**：调用方控制事实与身份，空分类输入默认 T0；旧式裸结果超过 500 条静默截断。Gate 的 pass 不是实际授权或独立评审。详见[Q02](../../plugins/240xu--verdict-engine--packages-dsh-tech-lead/INSIGHT.md#research-q02)、[Q03](../../plugins/240xu--verdict-engine--packages-dsh-tech-lead/INSIGHT.md#research-q03)。

> **建议**：对缺失高风险输入 fail-closed、所有输出加完整性元数据，并接入锚点/身份对账后才能进一步承担强治理角色；现版未实现。详见[Q04](../../plugins/240xu--verdict-engine--packages-dsh-tech-lead/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/240xu--verdict-engine--packages-dsh-tech-lead/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1336870027-root"></a>

## [@7dgroup/dsh-skill-7d-git-commit](../../plugins/7dgroup-ai--dsh-skill-7d-git-commit/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/7dgroup-ai/dsh-skill-7d-git-commit)

> **用途**：采用 7DGroup commit 约定的团队希望代理在提交前稳定生成类型、范围、主题、正文等结构；基线是把规范复制进仓库 AGENTS 或人工审查。合格结果是消息符合仓库约定且不替用户执行未授权提交，本地项目规则能覆盖包内默认。 详见[Q01](../../plugins/7dgroup-ai--dsh-skill-7d-git-commit/INSIGHT.md#research-q01)。

> **亮点**：相对复制 Markdown，它提供可安装、可版本化且可被本地同名规则覆盖的规范载体；增量主要是分发和优先级接线，不是新的 Git 算法。其价值取决于团队确实使用 7DGroup 约定，通用 Conventional Commits 团队可能只需更小的本地说明。 详见[Q03](../../plugins/7dgroup-ai--dsh-skill-7d-git-commit/INSIGHT.md#research-q03)。

> **思考**：关键质疑是组织规范是否与目标仓库一致。Skill 内容可指导消息，但无法证明 diff 已审阅、测试已通过或提交得到授权；若被更高优先级同名 Skill 阴影，安装包存在却不生效。把格式合规误当提交质量会放大自动提交风险。 详见[Q04](../../plugins/7dgroup-ai--dsh-skill-7d-git-commit/INSIGHT.md#research-q04)。

> **建议**：未验证假设是将组织级提交 Skill 与服务端 hook 共享同一机器可读规则，可减少代理建议与 GitLab 拒绝规则漂移。最小验证在 50 个历史 diff 上比较人工消息、仅 Skill、Skill+同源 hook，统计一次通过率、语义误分类和人工修订分钟；hook 与 Skill 不一致仍频繁发生即否定。 详见[Q08](../../plugins/7dgroup-ai--dsh-skill-7d-git-commit/INSIGHT.md#research-q08)。

[查看完整分析](../../plugins/7dgroup-ai--dsh-skill-7d-git-commit/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1367597810-root"></a>

## [@99galaxy/dsh-plugin-market](../../plugins/99galaxy--dsh-plugin-market/INSIGHT.md)

[![npm 30d 1,771](https://img.shields.io/static/v1?label=npm+30d&message=1%2C771&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@99galaxy/dsh-plugin-market) [![最新发布 2026-10-31](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-31&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@99galaxy/dsh-plugin-market)

> **用途**：DSH 用户需要发现、安装和更新社区插件。

> **亮点**：[Q01](../../plugins/99galaxy--dsh-plugin-market/INSIGHT.md#research-q01) 集中发现与版本展示，[Q02](../../plugins/99galaxy--dsh-plugin-market/INSIGHT.md#research-q02) 将选择的规格接到包管理器。

> **思考**：[Q03](../../plugins/99galaxy--dsh-plugin-market/INSIGHT.md#research-q03) 格式和跨站检查不证明包安全；忽略脚本重试也不证明宿主加载成功。

> **建议**：[Q05](../../plugins/99galaxy--dsh-plugin-market/INSIGHT.md#research-q05) 假设安装到加载的分层收据可降低错误启用；未验证。

[查看完整分析](../../plugins/99galaxy--dsh-plugin-market/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1366089972-workspace-plugins-dsh-zero-residence"></a>

## [@dsh-external/dsh-zero-residence](../../plugins/1420079678-ctrl--agent-body--workspace-plugins-dsh-zero-residence/INSIGHT.md)

[![GitHub ★ 17](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=17&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/1420079678-ctrl/agent-body)

> **用途**：面向工具结果很长、历史不断重复送模型的DSH会话。插件用确定性指针清单替代LLM压缩摘要，提供recall、近似token账本与强制压缩探针，并附带后台PowerShell命令句柄。场景应限于有可靠持久日志、能按需读取旧工具内容的可信环境。

> **亮点**：把确定性callId指针接入BasicCompactionEngine，提供owner/probe和日志召回，减少摘要步骤模型调用。详见[Q02](../../plugins/1420079678-ctrl--agent-body--workspace-plugins-dsh-zero-residence/INSIGHT.md#research-q02)。

> **思考**：recall对call/result首个同ID即返回、叙述无seq恢复且有限量截断，不能普遍无损；强制arm全局。fast直接pwsh无宿主策略/取消/配额，缺error监听，内存jobs不支持重载旧handle恢复。详见[Q03](../../plugins/1420079678-ctrl--agent-body--workspace-plugins-dsh-zero-residence/INSIGHT.md#research-q03)、[Q04](../../plugins/1420079678-ctrl--agent-body--workspace-plugins-dsh-zero-residence/INSIGHT.md#research-q04)。

> **建议**：可探索完整对象hash验收后再驱逐、session/type绑定指针与agent绑定arm，后台任务走宿主托管并持久化取消/恢复收据；未实现。详见[Q06](../../plugins/1420079678-ctrl--agent-body--workspace-plugins-dsh-zero-residence/INSIGHT.md#research-q06)。

[查看完整分析](../../plugins/1420079678-ctrl--agent-body--workspace-plugins-dsh-zero-residence/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1344713526-dsh-lsp-cpp"></a>

## [@dsh-lsp-packs/dsh-lsp-cpp](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-cpp/INSIGHT.md)

[![GitHub ★ 3](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/988hj7tczd-oss/dsh-lsp-packs)

> **用途**：C/C++ 仓库中的代理需要跨文件定义、引用、实现和 hover；基线是 grep/rg、编译器诊断或手工启动 clangd。合格结果是.c/.h/.cpp/.hpp/.cc映射正确、首次查询惰性启动每工作区进程、缺 server 返回结构化错误，跨文件精度可由 compile_commands.json 复现。 详见[Q01](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-cpp/INSIGHT.md#research-q01)。

> **亮点**：相对手工配置，它把 clangd 默认值、扩展映射、依赖约束和缺 server 降级封装为可安装 pack；十二语言包复用同一基座，增量是 C/C++ 配置而非实现 LSP。没有 compile database 时只能做有限单文件导航，价值取决于项目构建信息。 详见[Q03](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-cpp/INSIGHT.md#research-q03)。

> **思考**：核心质疑是“即插即用”是否会被误解为无需工具链/编译数据库。插件不下载 clangd，复杂宏、生成头、交叉编译和多配置项目若缺 compile_commands.json 会给错误或不完整结果；长期 clangd 进程占资源，server版本与参数兼容未固定。 详见[Q04](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-cpp/INSIGHT.md#research-q04)。

> **建议**：未验证假设是由 pack 自动检测 compile_commands 缺失/过期并向模型标记“导航置信度”，可减少错误跳转被当事实。最小实验在20个含宏/生成头/多配置的C++查询上比较有无提示组的正确定位率、无结果率和错误引用率；提示不能降低错误采纳即否定。 详见[Q08](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-cpp/INSIGHT.md#research-q08)。

[查看完整分析](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-cpp/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335046216-packages-codegraph"></a>

## [@hyzyn/dsh-codegraph](../../plugins/hyzyn--dsh-plugin-kit--packages-codegraph/INSIGHT.md)

[![GitHub ★ 62](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=62&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/hyzyn/dsh-plugin-kit) [![npm 30d 4,860](https://img.shields.io/static/v1?label=npm+30d&message=4%2C860&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@hyzyn/dsh-codegraph) [![最新发布 2026-11-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@hyzyn/dsh-codegraph)

> **用途**：已使用 Codegraph 的开发者可在 DSH 内查符号和调用关系，尤其关注多项目同时工作时的工具归属。合格结果是结果来自当前索引根、无索引会话不借用别项目工具，见 [Q01](../../plugins/hyzyn--dsh-plugin-kit--packages-codegraph/INSIGHT.md#research-q01)。

> **亮点**：主要增量是将项目归属纳入MCP挂载生命周期：有索引的Agent使用自己的索引根，异步挂载通过在途集合与世代号处理重复和撤销。GUI降低逐次组织CLI参数的操作分散，但未证明更快更准；作用域实际效果仍依赖宿主，见 [Q01](../../plugins/hyzyn--dsh-plugin-kit--packages-codegraph/INSIGHT.md#research-q01)和[Q02](../../plugins/hyzyn--dsh-plugin-kit--packages-codegraph/INSIGHT.md#research-q02)。

> **思考**：用户想要的per-agent模式可能因缺少事件面或手工全局行而退回managed；因此不能把默认开关当成跨项目隔离保证。配置写入也只是有限重读，冲突达到上限继续覆盖，非严格CAS，见 [Q03](../../plugins/hyzyn--dsh-plugin-kit--packages-codegraph/INSIGHT.md#research-q03)。

> **建议**：未验证方向是按索引根复用MCP连接，同时把项目身份绑定在工具视图与每次查询上；它试图减少每Agent进程负担，又不能牺牲隔离。所有权、释放、失效及可推翻对照见 [Q06](../../plugins/hyzyn--dsh-plugin-kit--packages-codegraph/INSIGHT.md#research-q06)。

[查看完整分析](../../plugins/hyzyn--dsh-plugin-kit--packages-codegraph/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335046216-packages-tty"></a>

## [@hyzyn/dsh-tty](../../plugins/hyzyn--dsh-plugin-kit--packages-tty/INSIGHT.md)

[![GitHub ★ 62](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=62&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/hyzyn/dsh-plugin-kit) [![npm 30d 5,213](https://img.shields.io/static/v1?label=npm+30d&message=5%2C213&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@hyzyn/dsh-tty) [![最新发布 2026-11-04](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-04&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@hyzyn/dsh-tty)

> **用途**：需要同一长驻服务、TUI或SSH现场的人Agent交接，可用共享可见终端减少上下文搬运；合格交付要交代命令完成与仍活进程责任，见[Q01](../../plugins/hyzyn--dsh-plugin-kit--packages-tty/INSIGHT.md#research-q01)。

> **亮点**：已有贡献是将可见PTY现场与Agent工具、命令边界及取消/超时状态连接，减少抓屏猜测并保留人工接管；没有证明净协作收益或比外部终端更安全，见[Q01](../../plugins/hyzyn--dsh-plugin-kit--packages-tty/INSIGHT.md#research-q01)和[Q02](../../plugins/hyzyn--dsh-plugin-kit--packages-tty/INSIGHT.md#research-q02)。

> **思考**：Agent档位闸依宿主服务且不覆盖Web终端，ProxyCommand授权也只管该入口；取消等待后命令仍活且Agent会话不走孤儿回收，需要明确收尾责任，见[Q03](../../plugins/hyzyn--dsh-plugin-kit--packages-tty/INSIGHT.md#research-q03)和[Q04](../../plugins/hyzyn--dsh-plugin-kit--packages-tty/INSIGHT.md#research-q04)。

> **建议**：未验证方向是为长命令记录创建主体、接管与可撤销租约，将取消后的待收尾状态显式交付；须比较残留减少与误杀/维护负担，不自动取消就杀进程，见[Q08](../../plugins/hyzyn--dsh-plugin-kit--packages-tty/INSIGHT.md#research-q08)。

[查看完整分析](../../plugins/hyzyn--dsh-plugin-kit--packages-tty/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1324229194-dsh-autocompact"></a>

## [@indexyz/dsh-autocompact](../../plugins/5aaee9--pi-agent-extensions--dsh-autocompact/INSIGHT.md)

[![GitHub ★ 3](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/5aaee9/pi-agent-extensions) [![npm 30d 1,782](https://img.shields.io/static/v1?label=npm+30d&message=1%2C782&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@indexyz/dsh-autocompact) [![最新发布 2026-10-30](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-30&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@indexyz/dsh-autocompact)

> **用途**：需要控制长会话上下文压力的 DSH 用户可按模型和会话试设提前压缩阈值，见 [Q01](../../plugins/5aaee9--pi-agent-extensions--dsh-autocompact/INSIGHT.md#research-q01)。

> **亮点**：[Q01](../../plugins/5aaee9--pi-agent-extensions--dsh-autocompact/INSIGHT.md#research-q01) 与 [Q02](../../plugins/5aaee9--pi-agent-extensions--dsh-autocompact/INSIGHT.md#research-q02) 显示该组件将会话和精确模型路由的绝对阈值接到现有压缩后端，同时检查表面节点及工具配对；它不是新的摘要引擎。

> **思考**：[Q03](../../plugins/5aaee9--pi-agent-extensions--dsh-autocompact/INSIGHT.md#research-q03) 的状态行不包含会话覆盖，且 [Q02](../../plugins/5aaee9--pi-agent-extensions--dsh-autocompact/INSIGHT.md#research-q02) 的阈值只能触发尝试，不能保证压缩实际发生或将请求严格限制在阈值内。

> **建议**：[Q05](../../plugins/5aaee9--pi-agent-extensions--dsh-autocompact/INSIGHT.md#research-q05) 假设将当前 Session 的有效阈值来源与压缩结果投影到状态行，可减少误判；尚未实现和验证。

[查看完整分析](../../plugins/5aaee9--pi-agent-extensions--dsh-autocompact/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1174622182-packages-dsh"></a>

## [@mstar-harness/dsh](../../plugins/btspoony--mstar-harness--packages-dsh/INSIGHT.md)

[![GitHub ★ 68](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=68&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/btspoony/mstar-harness) [![npm 30d 4,104](https://img.shields.io/static/v1?label=npm+30d&message=4%2C104&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@mstar-harness/dsh) [![最新发布 2026-11-03](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-03&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@mstar-harness/dsh)

> **用途**：已有 Morning Star 约定的团队可在 DSH 内观察调度和工作流状态，见 [Q01](../../plugins/btspoony--mstar-harness--packages-dsh/INSIGHT.md#research-q01)。

> **亮点**：[Q01](../../plugins/btspoony--mstar-harness--packages-dsh/INSIGHT.md#research-q01) 和 [Q02](../../plugins/btspoony--mstar-harness--packages-dsh/INSIGHT.md#research-q02) 将工作流约定接到 DSH 事件与部分拒绝通道，同时提供面板和原生命令；引擎本身与宿主权限不归此组件独立实现。

> **思考**：[Q02](../../plugins/btspoony--mstar-harness--packages-dsh/INSIGHT.md#research-q02) hard 调度异常仍可能退化放行，文件意图对待写正文不可见；[Q03](../../plugins/btspoony--mstar-harness--packages-dsh/INSIGHT.md#research-q03) 共享 MCP 显式信任调用者提供的会话身份，不能据此声称所有入口均受控。

> **建议**：[Q05](../../plugins/btspoony--mstar-harness--packages-dsh/INSIGHT.md#research-q05) 假设展示实际门禁覆盖、模式和 degraded 状态可减少操作者误信；尚未实现或验证。

[查看完整分析](../../plugins/btspoony--mstar-harness--packages-dsh/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1197335472-integrations-dsh"></a>

## [@opencues/dsh](../../plugins/opencues--opencues--integrations-dsh/INSIGHT.md)

[![GitHub ★ 70](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=70&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/opencues/opencues) [![npm 30d 822](https://img.shields.io/static/v1?label=npm+30d&message=822&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@opencues/dsh) [![最新发布 2026-09-08](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-08&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@opencues/dsh)

> **用途**：[Q01](../../plugins/opencues--opencues--integrations-dsh/INSIGHT.md#research-q01) 面向希望在 DSH 输入框获得文本建议和补全的用户。

> **亮点**：[Q01](../../plugins/opencues--opencues--integrations-dsh/INSIGHT.md#research-q01) 与 [Q02](../../plugins/opencues--opencues--integrations-dsh/INSIGHT.md#research-q02) 把共享 OpenCues runtime 与宿主编辑器和模型接线。

> **思考**：[Q03](../../plugins/opencues--opencues--integrations-dsh/INSIGHT.md#research-q03) 草稿可能在正式发送前交给模型；密钥代理和外层鉴权不能仅凭静态接线视作安全保证。

> **建议**：[Q05](../../plugins/opencues--opencues--integrations-dsh/INSIGHT.md#research-q05) 假设显示模型调用状态可改善用户理解，尚未验证。

[查看完整分析](../../plugins/opencues--opencues--integrations-dsh/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1227673478-packages-dsh-kanalyzer"></a>

## [@pbfuzz/dsh-kanalyzer](../../plugins/sgzeng--pbfuzz--packages-dsh-kanalyzer/INSIGHT.md)

[![GitHub ★ 18](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=18&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/sgzeng/pbfuzz) [![npm 30d 436](https://img.shields.io/static/v1?label=npm+30d&message=436&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@pbfuzz/dsh-kanalyzer) [![最新发布 2026-10-02](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-02&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@pbfuzz/dsh-kanalyzer)

> **用途**：为 C/C++ 目标位置核对候选调用关系与静态距离。

> **亮点**：把 bitcode、后台进度、静态距离和源位置组织成可复用服务，让调用者追查分析线索。[Q01](../../plugins/sgzeng--pbfuzz--packages-dsh-kanalyzer/INSIGHT.md#research-q01) [Q02](../../plugins/sgzeng--pbfuzz--packages-dsh-kanalyzer/INSIGHT.md#research-q02)

> **思考**：默认副本不约束 shell 的所有副作用，缺距离也不构成不可达证明。[Q03](../../plugins/sgzeng--pbfuzz--packages-dsh-kanalyzer/INSIGHT.md#research-q03)

> **建议**：用静态结果排序动态探针，比较命中与漏检；在相同已知夹具上检验。尚未验证。[Q04](../../plugins/sgzeng--pbfuzz--packages-dsh-kanalyzer/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/sgzeng--pbfuzz--packages-dsh-kanalyzer/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1227673478-packages-dsh-pbfuzz"></a>

## [@pbfuzz/dsh-pbfuzz](../../plugins/sgzeng--pbfuzz--packages-dsh-pbfuzz/INSIGHT.md)

[![GitHub ★ 18](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=18&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/sgzeng/pbfuzz) [![npm 30d 471](https://img.shields.io/static/v1?label=npm+30d&message=471&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@pbfuzz/dsh-pbfuzz) [![最新发布 2026-10-02](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-02&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@pbfuzz/dsh-pbfuzz)

> **用途**：在授权项目中从目标行或缺陷线索寻找可独立复核的本地触发输入。

> **亮点**：把计划、执行、停止和触发输入绑定到同一 campaign 及轮次，减少使用旧指标或错报输入的机会。[Q01](../../plugins/sgzeng--pbfuzz--packages-dsh-pbfuzz/INSIGHT.md#research-q01) [Q02](../../plugins/sgzeng--pbfuzz--packages-dsh-pbfuzz/INSIGHT.md#research-q02)

> **思考**：草稿确认前已经可能编译和运行，模式式保护也不能隔离任意目标代码。成功状态与独立重现仍需区分。[Q02](../../plugins/sgzeng--pbfuzz--packages-dsh-pbfuzz/INSIGHT.md#research-q02) [Q03](../../plugins/sgzeng--pbfuzz--packages-dsh-pbfuzz/INSIGHT.md#research-q03)

> **建议**：独立核查回放是否提升证据可靠性，对照误报、漏报和额外耗时。尚未验证。[Q04](../../plugins/sgzeng--pbfuzz--packages-dsh-pbfuzz/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/sgzeng--pbfuzz--packages-dsh-pbfuzz/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1336021761-root"></a>

## [7d-code-reviewer](../../plugins/7dgroup-ai--dsh-skill-7d-code-reviewer/INSIGHT.md)

[![GitHub ★ 11](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=11&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/7dgroup-ai/dsh-skill-7d-code-reviewer)

> **用途**：团队希望用统一结构辅助审阅代码改动和整理可读报告。

> **亮点**：封装五步审查、严重度/四维评分和报告样式，使输出结构一致。详见[Q01](../../plugins/7dgroup-ai--dsh-skill-7d-code-reviewer/INSIGHT.md#research-q01)。

> **思考**：没有确定性报告渲染器，动态 HTML 转义/占位符完整性只是 Skill 文本要求；评分无校准。详见[Q02](../../plugins/7dgroup-ai--dsh-skill-7d-code-reviewer/INSIGHT.md#research-q02)。

> **建议**：加入安全模板渲染与残留占位检查，并用已标注缺陷集校准严重度/分数，可提高可复核性；待验证。详见[Q02](../../plugins/7dgroup-ai--dsh-skill-7d-code-reviewer/INSIGHT.md#research-q02)、[Q03](../../plugins/7dgroup-ai--dsh-skill-7d-code-reviewer/INSIGHT.md#research-q03)。

[查看完整分析](../../plugins/7dgroup-ai--dsh-skill-7d-code-reviewer/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1266218243-dsh-plugin"></a>

## [AceFlow for DSH](../../plugins/theaceteam--aceharness--dsh-plugin/INSIGHT.md)

[![GitHub ★ 102](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=102&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/TheAceTeam/AceHarness)

> **用途**：已有 DSH Web，想在一个主会话追踪文档草稿或评审等可核验小任务的协调者。

> **亮点**：OPC 用依赖验收和输出复核约束任务交接，DSL 模式把经确认的角色与模型分配记录到运行。[Q02](../../plugins/theaceteam--aceharness--dsh-plugin/INSIGHT.md#research-q02)

> **思考**：本地状态可回读，中断后的子会话及文件副作用仍需核对。重试也要检查原工作目录。[Q03](../../plugins/theaceteam--aceharness--dsh-plugin/INSIGHT.md#research-q03)

> **建议**：重试面板若同时显示上次任务关联文件与验收状态，有机会降低重复生成。[Q03](../../plugins/theaceteam--aceharness--dsh-plugin/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/theaceteam--aceharness--dsh-plugin/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1225840521-root"></a>

## [Aegis](../../plugins/ganyuanran--aegis/INSIGHT.md)

[![GitHub ★ 1,475](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C475&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/GanyuanRan/Aegis)

> **用途**：使用 DSH 做重复缺陷修复的开发团队可借 Aegis 提醒模型先选适用的方法，再补验证原始失败和相邻行为的证据。已有仓库可以用自己的验收规则比较一次交付。

> **亮点**：[Q01](../../plugins/ganyuanran--aegis/INSIGHT.md#research-q01) 通过宿主上下文把按需选方法的提示放进获准的已调度请求，再通过原生 Skill 加载任务细则。[Q03](../../plugins/ganyuanran--aegis/INSIGHT.md#research-q03) 完成验证规则进一步将原始失败、相邻回归与声明范围交给同一次交付核查。

> **思考**：[Q02](../../plugins/ganyuanran--aegis/INSIGHT.md#research-q02) 提示依赖宿主上下文准入和模型遵从。抑制上下文或模型先写后判断时，团队仍需靠本来就有的权限边界和验收流程。[Q03](../../plugins/ganyuanran--aegis/INSIGHT.md#research-q03) 作者其它版本对照无法回答本版本 DSH 的工作收益。

> **建议**：[Q04](../../plugins/ganyuanran--aegis/INSIGHT.md#research-q04) 在经常漏查原始失败的团队，首请求提示配合按需加载可能减少补验收。 可用同一模型、任务与宿主的显式路由对照推翻。

[查看完整分析](../../plugins/ganyuanran--aegis/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1457507582-root"></a>

## [Agent Crop](../../plugins/oriliz--agent-crop/INSIGHT.md)

[![GitHub ★ 342](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=342&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/oriliz/agent-crop) [![npm 30d 2,603](https://img.shields.io/static/v1?label=npm+30d&message=2%2C603&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/agent-crop-dsh) [![最新发布 2026-11-18](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-18&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/agent-crop-dsh)

> **用途**：适合反复交付同类编码任务、希望检视 DSH 工具等待和流程变化的操作者。

> **亮点**：把 Agent 报告的变更证据与事件派生的前后值分开，并用样本、完整周与护栏表达判定范围。[Q01](../../plugins/oriliz--agent-crop/INSIGHT.md#research-q01) [Q03](../../plugins/oriliz--agent-crop/INSIGHT.md#research-q03)

> **思考**：插件会同步运行记录逻辑并在会话中注入提醒。本地日志也保存用户片段和工作区，缺失记录不代表没有发生。[Q02](../../plugins/oriliz--agent-crop/INSIGHT.md#research-q02)

> **建议**：按任务难度和模型版本重算改进，可能比直接比较时间窗口更能识别混杂因素。[Q03](../../plugins/oriliz--agent-crop/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/oriliz--agent-crop/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1230123793-root"></a>

## [Agent Handoff Skill](../../plugins/weirdsky924--agent-handoff-skill/INSIGHT.md)

[![GitHub ★ 31](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=31&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/WeirdSky924/agent-handoff-skill)

> **用途**：同一项目由不同会话接力时，维护者可以保存目标、验证和下一步供新会话查阅。

> **亮点**：用仓库可查的入口和分文件记录承接会话，容量治理按字节执行，减少对模型随意决定截断的依赖。见 [Q01](../../plugins/weirdsky924--agent-handoff-skill/INSIGHT.md#research-q01)、[Q02](../../plugins/weirdsky924--agent-handoff-skill/INSIGHT.md#research-q02)。

> **思考**：脚本理解文件形状和大小，事实正确性仍要回读仓库，权限和钩子还有独立开关。见 [Q02](../../plugins/weirdsky924--agent-handoff-skill/INSIGHT.md#research-q02)、[Q03](../../plugins/weirdsky924--agent-handoff-skill/INSIGHT.md#research-q03)。

> **建议**：在交接次数和事实清单一致时，比较多布局与人工单页的错误恢复和总人时。见 [Q04](../../plugins/weirdsky924--agent-handoff-skill/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/weirdsky924--agent-handoff-skill/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1336524975-root"></a>

## [Agent Team](../../plugins/limuyang2--agent-team/INSIGHT.md)

[![GitHub ★ 48](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=48&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/limuyang2/agent-team) [![npm 30d 2,165](https://img.shields.io/static/v1?label=npm+30d&message=2%2C165&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@limuyang2/dsh-agent-team) [![最新发布 2026-08-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@limuyang2/dsh-agent-team)

> **用途**：@limuyang2/dsh-agent-team0.1.4是MIT的DSH原生host+Web插件；成员为独立root Agent会话、共用工作区，不是它自己实现新模型runtime或子Agent树。用户可为Leader/执行/复核角色选不同provider/model/preset/权限/Skills/MCP，并通过任务/消息显式协作。适合确有可拆分任务、能审合并产物和多模型费用的开发者；成功是任务负责人清楚、交接可核且产物通过独立验收。

> **亮点**：[Q02](../../plugins/limuyang2--agent-team/INSIGHT.md#research-q02)独立配置/owned会话到真实Host执行入口；[Q03](../../plugins/limuyang2--agent-team/INSIGHT.md#research-q03)Leader/owner真实权限与任务/通知交接；[Q04](../../plugins/limuyang2--agent-team/INSIGHT.md#research-q04)有范围的持久恢复/停止。

> **思考**：[Q03](../../plugins/limuyang2--agent-team/INSIGHT.md#research-q03)completed不等验收、fileScopes仅文本/共workspace；[Q04](../../plugins/limuyang2--agent-team/INSIGHT.md#research-q04)spliced去重非完整inbox幂等，跨表/Host非事务，Web外围认证/当前Host兼容未验。

> **建议**：[Q05](../../plugins/limuyang2--agent-team/INSIGHT.md#research-q05)在已有owner/outbox上分开完成与独立验收收据/成本责任，对比人工签收小修，不计当前贡献。

[查看完整分析](../../plugins/limuyang2--agent-team/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1319174653-root"></a>

## [Agent Vision Toolkit](../../plugins/anionex--agent-vision-toolkit/INSIGHT.md)

[![GitHub ★ 1,250](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C250&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Anionex/agent-vision-toolkit)

> **用途**：文本模型编码Agent需读图或长截图时按需调用视觉CLI；已具备合格原生视觉可继续原流程。[Q01](../../plugins/anionex--agent-vision-toolkit/INSIGHT.md#research-q01)

> **亮点**：保留文本Agent工作流而把视觉推理按需外置，结合任务路由和精确像素工具；视觉模型能力不归本仓库原创。[Q01](../../plugins/anionex--agent-vision-toolkit/INSIGHT.md#research-q01) [Q02](../../plugins/anionex--agent-vision-toolkit/INSIGHT.md#research-q02)

> **思考**：描述转文本可能损失视觉信息，坐标网格非像素精确；图像API出站及切块/重试投入会抵消预期便利，不能仅凭演示认定更好。[Q03](../../plugins/anionex--agent-vision-toolkit/INSIGHT.md#research-q03)

> **建议**：未验证方向是逐项绑定原图摘要、区域和风险，只补读高风险边界，比较完整性与全部复核成本。[Q04](../../plugins/anionex--agent-vision-toolkit/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/anionex--agent-vision-toolkit/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1404700411-root"></a>

## [agent-development-constraints](../../plugins/962599627--agent-development-constraints/INSIGHT.md)



> **用途**：面向反复用AI开发、已积累错误案例而想减少重犯的人。主体是项目内constraints规则库、按技术栈的坑位、DISTILL/PRUNE/MERGE文档流程、可选脱敏hook，以及DSH读取规则/观察上下文成本的工具面。规则要求触发、检查和证据，目标让复盘可复用而不是保存长日志。

> **亮点**：把规则/触发/检查/证据模板、症状索引与DSH一次入口提醒连接，减少复盘只留长日志的问题。详见[Q02](../../plugins/962599627--agent-development-constraints/INSIGHT.md#research-q02)。

> **思考**：非每步强制执行；当前DSH面跨home日志/写probe/cache与隐私承诺不符。status无独立守卫且全局last资料可能混会话；Linux基线缺失/标记替换及自改资产保留有边界。详见[Q03](../../plugins/962599627--agent-development-constraints/INSIGHT.md#research-q03)、[Q04](../../plugins/962599627--agent-development-constraints/INSIGHT.md#research-q04)。

> **建议**：可探索项目/版本/适用/检查证据收据、plugin来源/session授权缓存与路由、安装diff/备份及ID+hash基线，比较误触发与资产保留；未实现。详见[Q07](../../plugins/962599627--agent-development-constraints/INSIGHT.md#research-q07)。

[查看完整分析](../../plugins/962599627--agent-development-constraints/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1232322871-root"></a>

## [agent-qa](../../plugins/vostride--agent-qa/INSIGHT.md)

[![GitHub ★ 915](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=915&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/vostride/agent-qa)

> **用途**：开发与 QA 团队可用自然语言旅程补充探索回归，并回看逐步失败证据。

> **亮点**：[Q01](../../plugins/vostride--agent-qa/INSIGHT.md#research-q01)、[Q02](../../plugins/vostride--agent-qa/INSIGHT.md#research-q02) 将planner的完成声明拆成带引用的条件，再由runner计算通过，比仅接受执行模型自报更可追查；这不等于独立业务状态已被验证。

> **思考**：[Q02](../../plugins/vostride--agent-qa/INSIGHT.md#research-q02) 条件文字覆盖与引用命中仍不能证明屏幕之外的业务语义。README的两组基准关闭记忆和自改进，不能支持这两项收益；恢复checkpoint也不能证明外部动作幂等。

> **建议**：[Q04](../../plugins/vostride--agent-qa/INSIGHT.md#research-q04) 在现有视觉、持久化和文件guard之外，针对少量后台关键条件绑定同次运行的独立只读查询，比较植入故障下的假通过与维护成本。该限定假设未验证，也不声称全仓缺少oracle。

[查看完整分析](../../plugins/vostride--agent-qa/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1296792947-root"></a>

## [AgentDebugX](../../plugins/agentdebugx--agentdebugx/INSIGHT.md)

[![GitHub ★ 73](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=73&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/AgentDebugX/AgentDebugX)

> **用途**：已有Agent失败日志的开发者要定位症状并准备恢复。

> **亮点**：[Q01](../../plugins/agentdebugx--agentdebugx/INSIGHT.md#research-q01) [Q01](../../plugins/agentdebugx--agentdebugx/INSIGHT.md#research-q01) 统一事件、定位finding和恢复交接，根Python工具独立于DSH桥。

> **思考**：[Q03](../../plugins/agentdebugx--agentdebugx/INSIGHT.md#research-q03) [Q03](../../plugins/agentdebugx--agentdebugx/INSIGHT.md#research-q03) 批准只是元数据、proxy不是任务效果；runner是信任边界。

> **建议**：[Q05](../../plugins/agentdebugx--agentdebugx/INSIGHT.md#research-q05) [Q05](../../plugins/agentdebugx--agentdebugx/INSIGHT.md#research-q05) 可检验诊断辅助是否减少定位负担，当前没有收益数据。

[查看完整分析](../../plugins/agentdebugx--agentdebugx/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1190390511-root"></a>

## [AgentRQ](../../plugins/agentrq--agentrq/INSIGHT.md)

[![GitHub ★ 1,175](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C175&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/agentrq/agentrq)

> **用途**：需要协调多个 Agent 与人类的团队；基线是聊天与普通任务看板。[Q01](../../plugins/agentrq--agentrq/INSIGHT.md#research-q01)

> **亮点**：将任务状态与 Agent 消息及权限请求接入共享工作区。[Q01](../../plugins/agentrq--agentrq/INSIGHT.md#research-q01) [Q02](../../plugins/agentrq--agentrq/INSIGHT.md#research-q02)

> **思考**：任务 done 是状态事件，不证明产物和测试已验收；工作区及机器权限需实际验证。[Q03](../../plugins/agentrq--agentrq/INSIGHT.md#research-q03)

> **建议**：未验证假设：为完成状态附可核对产物与验收记录可降低误完结；须对照现有流程。[Q05](../../plugins/agentrq--agentrq/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/agentrq--agentrq/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1401618027-root"></a>

## [AI Look-Up](../../plugins/1344738825--ai-look-up/INSIGHT.md)

[![GitHub ★ 4](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=4&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/1344738825/ai-look-up)

> **用途**：长编码任务中需要发现重复失败或无产出的用户；基线是人工观察工具日志。[Q01](../../plugins/1344738825--ai-look-up/INSIGHT.md#research-q01)

> **亮点**：将节奏检测、目标漂移审查和提醒接入宿主事件。[Q01](../../plugins/1344738825--ai-look-up/INSIGHT.md#research-q01) [Q02](../../plugins/1344738825--ai-look-up/INSIGHT.md#research-q02)

> **思考**：关闭 llmReview 不等于关闭 driftCheck；审查材料包含目标和工具摘要，需核对数据与费用。[Q03](../../plugins/1344738825--ai-look-up/INSIGHT.md#research-q03)

> **建议**：未验证假设：将 watcher 已有场景/时效/步数校验用于直接异步审查，可减少旧结论误导。[Q05](../../plugins/1344738825--ai-look-up/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/1344738825--ai-look-up/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1406611614-root"></a>

## [AI 残渣清运](../../plugins/1344738825--ai-residue-cleaner/INSIGHT.md)



> **用途**：面向代理频繁生成探测脚本、备份、日志和缓存的项目，在不直接删除文件的前提下恢复整洁并保留结项清单。 [Q01](../../plugins/1344738825--ai-residue-cleaner/INSIGHT.md#research-q01)

> **亮点**：相对 `find` 加删除脚本，它把自动清理改成可逆移动，并用 open/close 项目状态保护进行中的产出、在结项时分类归档和改写引用。 [Q03](../../plugins/1344738825--ai-residue-cleaner/INSIGHT.md#research-q03)

> **思考**：规则匹配仍可能把有价值但命名像临时文件的材料移走，后台 detached 进程也无法让当前回合确认最终结果；可恢复降低损失但没有消除误分类。 [Q04](../../plugins/1344738825--ai-residue-cleaner/INSIGHT.md#research-q04)

> **建议**：可加入“来源感知清理”，要求候选文件同时满足命名规则和本回合创建记录，再用清单预览训练项目级白名单，降低误收。 [Q08](../../plugins/1344738825--ai-residue-cleaner/INSIGHT.md#research-q08)

[查看完整分析](../../plugins/1344738825--ai-residue-cleaner/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1321408361-root"></a>

## [All in Luna](../../plugins/zenx0x--allinluna/INSIGHT.md)

[![GitHub ★ 65](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=65&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zenx0x/allinluna)

> **用途**：跨前后端、迁移、测试等大目标的维护者，需要独立任务上下文、依赖交接与可复核验收，减少单会话全日志的协调负担。[Q01](../../plugins/zenx0x--allinluna/INSIGHT.md#research-q01)

> **亮点**：将任务依赖、资源/ownership调度、意图/回执和done_when的独立验证组织为持久编排事实，避免只凭模型叙述合并结果。此结构可解释跨会话交接，但实际净效率尚无同任务证据。[Q01](../../plugins/zenx0x--allinluna/INSIGHT.md#research-q01) [Q03](../../plugins/zenx0x--allinluna/INSIGHT.md#research-q03) [Q04](../../plugins/zenx0x--allinluna/INSIGHT.md#research-q04)

> **思考**：当前DSH next_actions调用只读preview别名，缺relay所需完整字段，声明路径不闭合；relay又先物理创建child后入库回执，失败重试不由后置去重保证唯一创建。上下文和ownership不是安全隔离，receipt/hash不是业务验收。[Q02](../../plugins/zenx0x--allinluna/INSIGHT.md#research-q02) [Q03](../../plugins/zenx0x--allinluna/INSIGHT.md#research-q03)

> **建议**：可研究消费持久动作、创建前认领和创建后对账的DSH派发协议，中间失败保留unknown/reconcile；先核对provider幂等/查询能力，再在三个崩溃点重放检验实际child数与恢复成本，不以数据库去重替代外部效果保证。[Q05](../../plugins/zenx0x--allinluna/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/zenx0x--allinluna/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334846559-root"></a>

## [Anchored Standard](../../plugins/jungod1121--dsh-anchored-standard/INSIGHT.md)

[![GitHub ★ 27](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=27&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Jungod1121/dsh-anchored-standard)

> **用途**：用 DSH 启动重复修复或创建类开发任务，想让模型优先观察关键文件。

> **亮点**：首阶段按修复、构建或模糊意图提供不同的小工具集，首次持久调用后扩大到原有集合，见 [Q01](../../plugins/jungod1121--dsh-anchored-standard/INSIGHT.md#research-q01)、[Q02](../../plugins/jungod1121--dsh-anchored-standard/INSIGHT.md#research-q02)。

> **思考**：实际替换提示时，首阶段只保留 persona，扩大后仍清上下文；模型可见工具集合不表示宿主执行授权，见 [Q03](../../plugins/jungod1121--dsh-anchored-standard/INSIGHT.md#research-q03)。

> **建议**：用相同模型和任务分别跑原 Standard 及该预设，对比首次动作与最终正确性，见 [Q04](../../plugins/jungod1121--dsh-anchored-standard/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/jungod1121--dsh-anchored-standard/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1302597978-deploy-plugins-dist-dsh"></a>

## [ANet DSH Bundle](../../plugins/anetresearch--anet--deploy-plugins-dist-dsh/INSIGHT.md)

[![GitHub ★ 12](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=12&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ANetResearch/ANet)

> **用途**：为已有跨节点委派需求的操作者，把同一 anet 路径/身份接入 DSH 的 MCP 和 Skill。见[Q01](../../plugins/anetresearch--anet--deploy-plugins-dist-dsh/INSIGHT.md#research-q01)。

> **亮点**：显式路径/identity与运行时指南减少MCP/CLI分叉，安装锁/日志改善并发诊断，不证明节点协议/付费安全。见[Q02](../../plugins/anetresearch--anet--deploy-plugins-dist-dsh/INSIGHT.md#research-q02)、[Q03](../../plugins/anetresearch--anet--deploy-plugins-dist-dsh/INSIGHT.md#research-q03)。

> **思考**：固定bundle不固定HTTPS动态installer/binary/guide，提示不等入站/支付控制，900秒等安装不取消后台。见[Q03](../../plugins/anetresearch--anet--deploy-plugins-dist-dsh/INSIGHT.md#research-q03)。

> **建议**：未验证方向为任务绑定binary/guide/identity/政策收据，已有resolve诊断之上新增版本失效和结果关联，用版本×政策对照否定。见[Q05](../../plugins/anetresearch--anet--deploy-plugins-dist-dsh/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/anetresearch--anet--deploy-plugins-dist-dsh/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1448247951-dsh-llm-antigravity-acp"></a>

## [Antigravity ACP](../../plugins/lili-luo--dsh-plugin-bundle--dsh-llm-antigravity-acp/INSIGHT.md)

[![GitHub ★ 375](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=375&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/lili-luo/dsh-plugin-bundle)

> **用途**：已有 agy 的开发者在 DSH 项目会话里切换模型并复核中断位置。

> **亮点**：让本机 CLI 参与 DSH 会话，模型切换和结果交接可留在同一入口。[Q01](../../plugins/lili-luo--dsh-plugin-bundle--dsh-llm-antigravity-acp/INSIGHT.md#research-q01) [Q02](../../plugins/lili-luo--dsh-plugin-bundle--dsh-llm-antigravity-acp/INSIGHT.md#research-q02)

> **思考**：额度提示可能与原生动作未确认同时出现，重发前必须核对执行结果。[Q03](../../plugins/lili-luo--dsh-plugin-bundle--dsh-llm-antigravity-acp/INSIGHT.md#research-q03)

> **建议**：中断时附上最后确认的动作编号或可减少误重试，仍需模拟对照。[Q04](../../plugins/lili-luo--dsh-plugin-bundle--dsh-llm-antigravity-acp/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/lili-luo--dsh-plugin-bundle--dsh-llm-antigravity-acp/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1195794651-root"></a>

## [API Relay Audit](../../plugins/toby-bridges--api-relay-audit/INSIGHT.md)

[![GitHub ★ 902](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=902&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/toby-bridges/api-relay-audit) [![npm 30d 513](https://img.shields.io/static/v1?label=npm+30d&message=513&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-api-relay-audit) [![最新发布 2026-10-25](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-25&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-api-relay-audit)

> **用途**：使用第三方 AI 中转前需要了解其请求和响应行为。

> **亮点**：[Q01](../../plugins/toby-bridges--api-relay-audit/INSIGHT.md#research-q01) 集中可重复的中转行为探测与报告，[Q02](../../plugins/toby-bridges--api-relay-audit/INSIGHT.md#research-q02) 提供 DSH 凭据和命令接入。

> **思考**：[Q03](../../plugins/toby-bridges--api-relay-audit/INSIGHT.md#research-q03) curl -k 不验证 TLS 证书；报告与诊断脱敏范围不同，[Q01](../../plugins/toby-bridges--api-relay-audit/INSIGHT.md#research-q01) 信号不等于安全证明。

> **建议**：[Q05](../../plugins/toby-bridges--api-relay-audit/INSIGHT.md#research-q05) 假设按结论显示覆盖和可回溯证据帮助人工复核；未验证。

[查看完整分析](../../plugins/toby-bridges--api-relay-audit/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1211139949-root"></a>

## [Archify](../../plugins/tt-a1i--archify/INSIGHT.md)

[![GitHub ★ 94,540](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=94%2C540&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/tt-a1i/archify)

> **用途**：需要向接手人解释跨组件请求链的开发者，可以制作带固定来源的交互页面，供接手人独立探索和核对。[Q01](../../plugins/tt-a1i--archify/INSIGHT.md#research-q01)

> **亮点**：[Q02](../../plugins/tt-a1i--archify/INSIGHT.md#research-q02) 的增量是把候选、产物和机器回执用路径与字节身份串起来，让交接者区分未能渲染、成功写入和浏览器检查通过。加上 [Q03](../../plugins/tt-a1i--archify/INSIGHT.md#research-q03) 的固定 Git 引用，复杂请求链可用一份交互 HTML 浏览，出错时也能追到具体关卡。

> **思考**：[Q03](../../plugins/tt-a1i--archify/INSIGHT.md#research-q03) 中的来源校验可以拒绝错路径和越界行，但一段真实源码也可能与连线无关。浏览器阶段检查页面容纳、主题和可读性等信号，关键调用的归属和实际读图仍需核对。

> **建议**：[Q06](../../plugins/tt-a1i--archify/INSIGHT.md#research-q06) 从节点承载来源的约束出发，提出只为关键 I/O 关系提供可勾选的证据清单。若能减少错认执行者且维持审阅预算，才有理由增加这项维护工作。

[查看完整分析](../../plugins/tt-a1i--archify/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1211139949-integrations-deepseek-harness"></a>

## [Archify DSH](../../plugins/tt-a1i--archify--integrations-deepseek-harness/INSIGHT.md)

[![GitHub ★ 113,031](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=113%2C031&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/tt-a1i/archify) [![npm 30d 54,748](https://img.shields.io/static/v1?label=npm+30d&message=54%2C748&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@tt-a1i/archify-dsh) [![最新发布 2026-11-23](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-23&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@tt-a1i/archify-dsh)

> **用途**：仓库接手者需要能对照源码的架构图。[Q01](../../plugins/tt-a1i--archify--integrations-deepseek-harness/INSIGHT.md#research-q01)

> **亮点**：按包分发锁定来源，验收设计进一步比对实际加载正文与路径，有助于定位旧副本覆盖。[Q02](../../plugins/tt-a1i--archify--integrations-deepseek-harness/INSIGHT.md#research-q02) [Q03](../../plugins/tt-a1i--archify--integrations-deepseek-harness/INSIGHT.md#research-q03)

> **思考**：默认根保留同名优先级，根项目新版本也不会自动进入适配器。[Q02](../../plugins/tt-a1i--archify--integrations-deepseek-harness/INSIGHT.md#research-q02) [Q03](../../plugins/tt-a1i--archify--integrations-deepseek-harness/INSIGHT.md#research-q03)

> **建议**：把有效技能来源与图一起交接或可减少版本误判，若返工不降则放弃。[Q04](../../plugins/tt-a1i--archify--integrations-deepseek-harness/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/tt-a1i--archify--integrations-deepseek-harness/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1225585638-root"></a>

## [Aria](../../plugins/dqsjqian--aria/INSIGHT.md)

[![GitHub ★ 131](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=131&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/dqsjqian/Aria)

> **用途**：希望共享 C++ 状态和 ViewModel 的跨平台 UI 开发者。

> **亮点**：[Q01](../../plugins/dqsjqian--aria/INSIGHT.md#research-q01) 和 [Q02](../../plugins/dqsjqian--aria/INSIGHT.md#research-q02) 组合 C++ 状态与适配器，Web SDK 给出类型边界；与 DSH 插件不同。

> **思考**：[Q03](../../plugins/dqsjqian--aria/INSIGHT.md#research-q03) 多端线程、网络鉴权和生命周期不能由局部客户端代码证明。

> **建议**：[Q05](../../plugins/dqsjqian--aria/INSIGHT.md#research-q05) 检查重连状态标记是否补充现有协议，并通过故障实验判断。

[查看完整分析](../../plugins/dqsjqian--aria/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1419615061-auto-checkpoint"></a>

## [Auto Checkpoint](../../plugins/walksls--dsh-degeneration-kit--auto-checkpoint/INSIGHT.md)

[![GitHub ★ 28](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=28&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/walksls/dsh-degeneration-kit)

> **用途**：长时间维护同一仓库的开发者反复在上下文压力或换会话时保留最近进度。

> **亮点**：在长任务的合成工作区，超过压力后模型收到落档请求；轮停时核对新鲜且非空文件后进入交接或只落档。[Q01](../../plugins/walksls--dsh-degeneration-kit--auto-checkpoint/INSIGHT.md#research-q01)

> **思考**：parked 或 handoff-pending 检查自动步骤和真实人工输入，另放行收束落档但保持停放。[Q02](../../plugins/walksls--dsh-degeneration-kit--auto-checkpoint/INSIGHT.md#research-q02)

> **建议**：未验证假设：只落档后人工比对，可减少长任务中找不到最近文件的情况。[Q03](../../plugins/walksls--dsh-degeneration-kit--auto-checkpoint/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/walksls--dsh-degeneration-kit--auto-checkpoint/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1426426392-root"></a>

## [B 站鱼塘](../../plugins/yoyolnfu--dsh-bili-pond/INSIGHT.md)

[![GitHub ★ 29](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=29&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/YOYOLnFu/dsh-bili-pond) [![npm 30d 3,168](https://img.shields.io/static/v1?label=npm+30d&message=3%2C168&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-bili-pond) [![最新发布 2026-10-30](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-30&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-bili-pond)

> **用途**：开发者定期复习自有或获准视频清单，以字幕定位值得看的片段。

> **亮点**：每次维护资料清单时，可先从视频候选提取标识，再由字幕工具获取对应文本。[Q01](../../plugins/yoyolnfu--dsh-bili-pond/INSIGHT.md#research-q01)

> **思考**：字幕工具的描述明确区分有字幕、可选转写、跳过。[Q02](../../plugins/yoyolnfu--dsh-bili-pond/INSIGHT.md#research-q02)

> **建议**：未验证假设：标准化标识和原字幕回执能减少筛选耗时。[Q03](../../plugins/yoyolnfu--dsh-bili-pond/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/yoyolnfu--dsh-bili-pond/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1416930362-root"></a>

## [backlink-guard](../../plugins/zhuyansen--backlink-guard/INSIGHT.md)

[![GitHub ★ 78](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=78&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zhuyansen/backlink-guard)

> **用途**：网站维护者希望确认已获准页面是否仍链接自有站点，并核对链接属性。

> **亮点**：将复核、风险意见与失败回执放进 DSH 的 MCP 工具流程。[Q01](../../plugins/zhuyansen--backlink-guard/INSIGHT.md#research-q01)

> **思考**：候选评估默认可以使用已配置付费源；缺数据和账本写入需要独立控制。[Q02](../../plugins/zhuyansen--backlink-guard/INSIGHT.md#research-q02)

> **建议**：未验证假设：统一回执可缩短重复核验时间。[Q03](../../plugins/zhuyansen--backlink-guard/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/zhuyansen--backlink-guard/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1188682315-packages-baro-dsh"></a>

## [baro-dsh](../../plugins/jigjoy-ai--baro--packages-baro-dsh/INSIGHT.md)

[![GitHub ★ 126](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=126&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/jigjoy-ai/baro) [![npm 30d 22](https://img.shields.io/static/v1?label=npm+30d&message=22&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/baro-dsh) [![最新发布 2026-09-09](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-09&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/baro-dsh)

> **用途**：[Q01](../../plugins/jigjoy-ai--baro--packages-baro-dsh/INSIGHT.md#research-q01) 面向需要委派跨文件编码目标的 DSH 用户。

> **亮点**：[Q01](../../plugins/jigjoy-ai--baro--packages-baro-dsh/INSIGHT.md#research-q01) 和 [Q02](../../plugins/jigjoy-ai--baro--packages-baro-dsh/INSIGHT.md#research-q02) 将外部 Baro 工作流连接到 DSH 模型工具、任务及 Web 状态。

> **思考**：[Q03](../../plugins/jigjoy-ai--baro--packages-baro-dsh/INSIGHT.md#research-q03) 的 completed 可能包含开放合约或缺失 done；调用者应读取原始 success 与产物。

> **建议**：[Q05](../../plugins/jigjoy-ai--baro--packages-baro-dsh/INSIGHT.md#research-q05) 假设展示独立终态字段可减少误读，尚未验证。

[查看完整分析](../../plugins/jigjoy-ai--baro--packages-baro-dsh/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1411924977-root"></a>

## [Better Panel](../../plugins/bai-2008--dsh-better-panel/INSIGHT.md)

[![GitHub ★ 26](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=26&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Bai-2008/dsh-better-panel)

> **用途**：日常在一个项目的多个 DSH 会话反复选模型和推理档位的用户。

> **亮点**：相对原生菜单逐步选择，自建浮层让用户在同一界面反复比较多个模型和档位。[Q01](../../plugins/bai-2008--dsh-better-panel/INSIGHT.md#research-q01)

> **思考**：Web 使用官方模型席并准备输入右侧退路。[Q02](../../plugins/bai-2008--dsh-better-panel/INSIGHT.md#research-q02)

> **建议**：未验证假设：频繁切模型与档位时统一面板可减少点击和误选。[Q03](../../plugins/bai-2008--dsh-better-panel/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/bai-2008--dsh-better-panel/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1425087677-root"></a>

## [Better Workspace File Manager](../../plugins/arrosam--dsh-better-workspace-file-manager/INSIGHT.md)

[![GitHub ★ 3](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Arrosam/dsh-better-workspace-file-manager) [![最新发布 2026-11-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-better-workspace-file-manager)

> **用途**：需要在 DSH 修改小文件的开发者可评估工作区编辑器。

> **亮点**：[Q01](../../plugins/arrosam--dsh-better-workspace-file-manager/INSIGHT.md#research-q01) 将文件管理和版本保护放进 Web 预览。

> **思考**：[Q03](../../plugins/arrosam--dsh-better-workspace-file-manager/INSIGHT.md#research-q03) 路径和权限依赖宿主，显式冲突覆盖仍会写文件。

> **建议**：[Q05](../../plugins/arrosam--dsh-better-workspace-file-manager/INSIGHT.md#research-q05) 比较差异预览对误覆盖的影响。

[查看完整分析](../../plugins/arrosam--dsh-better-workspace-file-manager/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1324949198-root"></a>

## [billion-context](../../plugins/ranxianglei--billion-context/INSIGHT.md)

[![GitHub ★ 9,622](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=9%2C622&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ranxianglei/billion-context) [![npm 30d 2,826,584](https://img.shields.io/static/v1?label=npm+30d&message=2%2C826%2C584&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/billion-context) [![最新发布 2026-12-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/billion-context)

> **用途**：在 DSH 同一长会话内做接口迁移或回归排查的团队，可观察早期原文能否在压缩后继续支撑任务验收。[Q01](../../plugins/ranxianglei--billion-context/INSIGHT.md#research-q01)

> **亮点**：分块回读把早期材料与宿主会话的身份和引用联系起来。[Q02](../../plugins/ranxianglei--billion-context/INSIGHT.md#research-q02) [Q04](../../plugins/ranxianglei--billion-context/INSIGHT.md#research-q04) 新版在完整提示里要求按中性事实保存历史，并让 OpenAI chat 的工具结果也带引用，改进的是定位和摘要写入约束。[Q04](../../plugins/ranxianglei--billion-context/INSIGHT.md#research-q04) [Q05](../../plugins/ranxianglei--billion-context/INSIGHT.md#research-q05)

> **思考**：工具成功后仍可能得到摘要。回到原生压缩还需撤除独立配置层并核对原入口，仅停主业务不足以证明恢复。[Q03](../../plugins/ranxianglei--billion-context/INSIGHT.md#research-q03) [Q04](../../plugins/ranxianglei--billion-context/INSIGHT.md#research-q04)

> **建议**：待验证的是在回读上分别标注全文缓存、当前历史和摘要，能减少早期约束的误引用。按 [Q07](../../plugins/ranxianglei--billion-context/INSIGHT.md#research-q07) 做同任务对照，若误引用与人工核验负担不降则保留人工交接。

[查看完整分析](../../plugins/ranxianglei--billion-context/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1192608669-root"></a>

## [Brooks Lint](../../plugins/hyhmrright--brooks-lint/INSIGHT.md)

[![npm 30d 4,838](https://img.shields.io/static/v1?label=npm+30d&message=4%2C838&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/brooks-lint) [![最新发布 2026-12-02](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-02&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/brooks-lint)

> **用途**：有重复代码审阅需求的维护者可复用检查框架，并为特定合约增加可复核证据。

> **亮点**：固定更新新增合约验证，并把 Health 与 CI 的缺评、跳过和交付状态明确化。[Q01](../../plugins/hyhmrright--brooks-lint/INSIGHT.md#research-q01) [Q02](../../plugins/hyhmrright--brooks-lint/INSIGHT.md#research-q02) [Q03](../../plugins/hyhmrright--brooks-lint/INSIGHT.md#research-q03)

> **思考**：Lean 结论只约束识别的模型，交付回执只核对产物一致，冻结盲样本全部弃判。[Q02](../../plugins/hyhmrright--brooks-lint/INSIGHT.md#research-q02) [Q03](../../plugins/hyhmrright--brooks-lint/INSIGHT.md#research-q03) [Q04](../../plugins/hyhmrright--brooks-lint/INSIGHT.md#research-q04)

> **建议**：仅在可识别合约或重复审阅中，独立证据可能降低复核成本，须记录覆盖与弃判。[Q05](../../plugins/hyhmrright--brooks-lint/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/hyhmrright--brooks-lint/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1349267272-root"></a>

## [CA 参考库](../../plugins/ansonfishing--dsh-ca-ref/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Ansonfishing/dsh-ca-ref)

> **用途**：面向Clean Architecture/DDD审查者，检索参考断言、获取基线并记录目标项目证据。

> **亮点**：把参考检索、路径引用、基线和审查留账组织成可复用流程，减少散落材料查找的重复步骤。[Q03](../../plugins/ansonfishing--dsh-ca-ref/INSIGHT.md#research-q03) 不等于自动验证架构或提供普适标准答案。

> **思考**：索引读取当前工作树且重建把缺失与漂移仓都标ok，健康标记不代表内容完整；混合查询OR与AND过滤也可能越过语言边界。[Q04](../../plugins/ansonfishing--dsh-ca-ref/INSIGHT.md#research-q04)

> **建议**：未验证假设是为证据块绑定实际版本并记录适用条件、反例和复核质量，可避免把命中频率当规则正确性反馈。[Q07](../../plugins/ansonfishing--dsh-ca-ref/INSIGHT.md#research-q07)

[查看完整分析](../../plugins/ansonfishing--dsh-ca-ref/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1237259189-root"></a>

## [Caliper](../../plugins/edonadei--caliper/INSIGHT.md)

[![GitHub ★ 229](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=229&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/edonadei/caliper)

> **用途**：自有Skill维护者要在修改／模型更新／邻居竞争后判断触发和任务正确性。替代为单次手测；合格结果是逐attempt可追溯检查与环境一致的双臂实验，不是一次漂亮成功。

> **亮点**：[Q01](../../plugins/edonadei--caliper/INSIGHT.md#research-q01) 将Skill自然发现、重复任务和activation独立评分串联，[Q02](../../plugins/edonadei--caliper/INSIGHT.md#research-q02)保留infra／timeout／judge_error与环境漂移，使单次演示之外的回归可被定位。已有CLI执行和LLM判断是继承能力，不把README示例增益当普遍收益。

> **思考**：[Q02](../../plugins/edonadei--caliper/INSIGHT.md#research-q02) Rule B只聚合产出verdict的检查，assert过而expect故障也可PASS，compare按任务名而非语义完全一致配对。[Q03](../../plugins/edonadei--caliper/INSIGHT.md#research-q03)默认用户工具和危险绕过审批选项使fresh attempt不能当隔离；正式结论须审缺判、可用分母和真实权限。

> **建议**：[Q04](../../plugins/edonadei--caliper/INSIGHT.md#research-q04) 推导补充“全检查都有verdict”的并列口径与任务语义摘要，可能减少缺判／漂移假增益。用同名换断言、judge故障、环境变化和真改进四组盲测；错误归因不降或误阻断增即否定，尚未实现不计贡献。

[查看完整分析](../../plugins/edonadei--caliper/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1122873619-root"></a>

## [CC Safety Net](../../plugins/kenryu42--cc-safety-net/INSIGHT.md)

[![GitHub ★ 2,278](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2%2C278&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/kenryu42/cc-safety-net) [![npm 30d 219,328](https://img.shields.io/static/v1?label=npm+30d&message=219%2C328&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/cc-safety-net) [![最新发布 2026-12-18](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-18&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/cc-safety-net)

> **用途**：维护开发环境时，需要区分规则拒绝、检查故障和执行后提醒。

> **亮点**：将部分审批条件落实为可追查规则编号的判断，并附加覆盖提醒。[Q01](../../plugins/kenryu42--cc-safety-net/INSIGHT.md#research-q01) [Q02](../../plugins/kenryu42--cc-safety-net/INSIGHT.md#research-q02)

> **思考**：事后提醒无法撤销操作，提醒去重也让沉默不足以证明已检查。[Q01](../../plugins/kenryu42--cc-safety-net/INSIGHT.md#research-q01) [Q03](../../plugins/kenryu42--cc-safety-net/INSIGHT.md#research-q03)

> **建议**：用仅含工具名和检查阶段的统计辅助清单核对，比较工时与漏记次数。[Q03](../../plugins/kenryu42--cc-safety-net/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/kenryu42--cc-safety-net/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1340583919-dsh-plugins-dsh-ccpg-one"></a>

## [CCPG One](../../plugins/chumingjun--dsh-harness-one--dsh-plugins-dsh-ccpg-one/INSIGHT.md)

[![GitHub ★ 33](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=33&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/chumingjun/dsh-harness-one) [![npm 30d 2,469](https://img.shields.io/static/v1?label=npm+30d&message=2%2C469&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-harness-one) [![最新发布 2026-10-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-harness-one)

> **用途**：面向在 DSH 中通过自然语言构建和运行可视化 DAG、多 Agent 工作流的用户。该组件不是单独实现编排功能，而是聚合 tools、orchestrator、web、canvas UI、document preview、Lark auth、LLM guard 等多个包，提供统一 profile 挂载和安装体验。相对用户逐一选择与配置多个包，减少安装步骤并给出一套默认组合；核心能力和效果归各子插件及模型，而非聚合壳本身。

> **亮点**：CCPG One 的增量是发行与装配层：manifest 将 Workflow One 的四个核心插件和多个可选集成组成一个 bundle，环境变量控制 preview、Lark、guard；安装器先为 pnpm 11 原生依赖预置 allowBuilds 再调用 DSH CLI。它降低逐包选择和配置的步骤，但 DAG 编排、画布和工具能力属于子插件，聚合壳没有独立实现这些功能，也未证明运行质量提升。 依据 [Q01](../../plugins/chumingjun--dsh-harness-one--dsh-plugins-dsh-ccpg-one/INSIGHT.md#research-q01) 与 [Q02](../../plugins/chumingjun--dsh-harness-one--dsh-plugins-dsh-ccpg-one/INSIGHT.md#research-q02)。

> **思考**：双挂载是直接启动风险：patch 明确提示重复插入子插件会导致 boot failure，而 better-sidebar 已由依赖自身 bundle 挂载。安装器还会改目标 profile 的 pnpm-workspace.yaml 并增删插件；源码声称幂等且保留用户条目，但本轮未在真实 profile 检验 YAML 变体、失败回滚或移除完整性。应先做 profile 快照差异，并确认核心与可选插件各自唯一挂载；也要意识到关闭 preview/Lark/guard 会丢失相应集成或保护。 细节见 [Q03](../../plugins/chumingjun--dsh-harness-one--dsh-plugins-dsh-ccpg-one/INSIGHT.md#research-q03)。

> **建议**：可检验的假设是：统一 bundle 加 pnpm 前置配置可降低 DSH 用户从零搭建 Workflow One 的安装失败率和人工排错时间，且 profile 修改、依赖升级与启动风险不会抵消收益。用干净及已有配置的临时 profile 对比逐包安装与 CCPG One，记录成功率、配置差异、耗时、重启/回滚和重复路由；验证通过前不能把“单包”视为更可靠或更省成本。 验证设计见 [Q04](../../plugins/chumingjun--dsh-harness-one--dsh-plugins-dsh-ccpg-one/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/chumingjun--dsh-harness-one--dsh-plugins-dsh-ccpg-one/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1281865940-root"></a>

## [Cetus](../../plugins/drewnekota--cetus/INSIGHT.md)

[![GitHub ★ 150](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=150&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/drewnekota/cetus)

> **用途**：希望在同一桌面入口处理多个 Agent CLI 会话的开发者。

> **亮点**：[Q01](../../plugins/drewnekota--cetus/INSIGHT.md#research-q01) 将 DSH 的 ACP 会话接到多运行时客户端。

> **思考**：[Q02](../../plugins/drewnekota--cetus/INSIGHT.md#research-q02) 启动准备会读环境和处理配置，实际边界需核查。

> **建议**：[Q04](../../plugins/drewnekota--cetus/INSIGHT.md#research-q04) 预览启动准备以减少状态误判。

[查看完整分析](../../plugins/drewnekota--cetus/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1426954291-root"></a>

## [CI Diet](../../plugins/0disoft--dsh-ci-diet/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/0disoft/dsh-ci-diet) [![npm 30d 1,248](https://img.shields.io/static/v1?label=npm+30d&message=1%2C248&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ci-diet) [![最新发布 2026-10-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ci-diet)

> **用途**：有重复CI负担的工作流维护者，在质量不退化的前提下寻找净资源收益；合格结果是同类合格构建的整体改善，非候选数或安装成功。见[Q01](../../plugins/0disoft--dsh-ci-diet/INSIGHT.md#research-q01)。

> **亮点**：把候选覆盖、计划摘要、独立批准、备份字节和不明提交收敛串成工程流程，减少审阅材料分散；事后比较明确分开样本差值与因果/账单结论。贡献限于已接线机制，见[Q01](../../plugins/0disoft--dsh-ci-diet/INSIGHT.md#research-q01)、[Q03](../../plugins/0disoft--dsh-ci-diet/INSIGHT.md#research-q03)、[Q04](../../plugins/0disoft--dsh-ci-diet/INSIGHT.md#research-q04)。

> **思考**：净收益不由规则命中或measure差值保证；预检可重试且故障放行，模型claims的human-cli标签不证明独立人工核实，读后rename也非OS级CAS。摘要/状态不能代替业务前提与质量验收。见[Q02](../../plugins/0disoft--dsh-ci-diet/INSIGHT.md#research-q02)至[Q05](../../plugins/0disoft--dsh-ci-diet/INSIGHT.md#research-q05)。

> **建议**：在已有成功/重跑指标上，把可比任务、全尝试资源、人工负担与停止规则绑定为采纳验收，检验能否减少“局部省时、整体更差”的误采纳；不是再把已有measure当新增功能。对照、推翻与回退条件见[Q05](../../plugins/0disoft--dsh-ci-diet/INSIGHT.md#research-q05)，尚未执行。

[查看完整分析](../../plugins/0disoft--dsh-ci-diet/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335156872-root"></a>

## [Cleverer DSH](../../plugins/classicoke--cleverer-dsh/INSIGHT.md)

[![GitHub ★ 22](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=22&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Classicoke/cleverer-dsh)

> **用途**：[Q01](../../plugins/classicoke--cleverer-dsh/INSIGHT.md#research-q01) 工具持续报错时缩短重复排查

> **亮点**：[Q01](../../plugins/classicoke--cleverer-dsh/INSIGHT.md#research-q01) 把重复失败变成可见提醒及受控重试

> **思考**：[Q02](../../plugins/classicoke--cleverer-dsh/INSIGHT.md#research-q02) 合法重试可能被拦，记忆资料独立保留

> **建议**：[Q03](../../plugins/classicoke--cleverer-dsh/INSIGHT.md#research-q03) 如果常见失效能更快回到正确方案，会减少空转

[查看完整分析](../../plugins/classicoke--cleverer-dsh/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-988892963-root"></a>

## [CloudBase AI Toolkit](../../plugins/tencentcloudbase--cloudbase-ai-toolkit/INSIGHT.md)

[![GitHub ★ 1,153](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C153&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/TencentCloudBase/CloudBase-AI-Toolkit)

> **用途**：面向需要在云开发工作流中操作 CloudBase 资源的开发者。

> **亮点**：[Q02](../../plugins/tencentcloudbase--cloudbase-ai-toolkit/INSIGHT.md#research-q02) 将云资源工具与确认逻辑接入 MCP；不等于云资源本身创新或全部动作被保护。

> **思考**：[Q03](../../plugins/tencentcloudbase--cloudbase-ai-toolkit/INSIGHT.md#research-q03) 客户端缺 form 能力或命中 skip 时 guard 不拦截，默认 auto-approve 策略为 allow；不能当作无条件确认。

> **建议**：[Q05](../../plugins/tencentcloudbase--cloudbase-ai-toolkit/INSIGHT.md#research-q05) 建议无确认能力时返回未执行并提供显式确认路径，须测自动化兼容及用户既有授权。

[查看完整分析](../../plugins/tencentcloudbase--cloudbase-ai-toolkit/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-988892963-dsh-plugin"></a>

## [CloudBase DSH Plugin](../../plugins/tencentcloudbase--cloudbase-ai-toolkit--dsh-plugin/INSIGHT.md)

[![GitHub ★ 1,153](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C153&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/TencentCloudBase/CloudBase-AI-Toolkit) [![npm 30d 1,529](https://img.shields.io/static/v1?label=npm+30d&message=1%2C529&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@cloudbase/dsh-plugin) [![最新发布 2026-09-30](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-30&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@cloudbase/dsh-plugin)

> **用途**：需要在 DSH 管理 CloudBase 数据和部署的开发者；基线是聊天与云控制台切换。[Q01](../../plugins/tencentcloudbase--cloudbase-ai-toolkit--dsh-plugin/INSIGHT.md#research-q01)

> **亮点**：把云工具及可视结果接入会话，而非实现云基础服务。[Q01](../../plugins/tencentcloudbase--cloudbase-ai-toolkit--dsh-plugin/INSIGHT.md#research-q01)

> **思考**：超时不证明云侧无副作用，目标环境与宿主审批须实际验证。[Q03](../../plugins/tencentcloudbase--cloudbase-ai-toolkit--dsh-plugin/INSIGHT.md#research-q03)

> **建议**：未验证假设：目标环境、幂等键与超时后状态查询可减少重复写入；须对照现有超时与审批。[Q05](../../plugins/tencentcloudbase--cloudbase-ai-toolkit--dsh-plugin/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/tencentcloudbase--cloudbase-ai-toolkit--dsh-plugin/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1339297063-packages-clutch-dsh-worktree"></a>

## [Clutch DSH Worktree](../../plugins/cerbur--clutch-dsh--packages-clutch-dsh-worktree/INSIGHT.md)

[![GitHub ★ 45](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=45&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Cerbur/clutch-dsh) [![npm 30d 3,329](https://img.shields.io/static/v1?label=npm+30d&message=3%2C329&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@cerbur/clutch-dsh-worktree) [![最新发布 2026-11-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@cerbur/clutch-dsh-worktree)

> **用途**：需要在同一个仓库并行修复和试验的 DSH 用户，想按工作树快速找到会话并从对应目录执行。

> **亮点**：[Q01](../../plugins/cerbur--clutch-dsh--packages-clutch-dsh-worktree/INSIGHT.md#research-q01) 把工作树和 DSH 会话纳入同一导航，并核查原生会话归属与 cwd 后保存绑定。相比手工切换目录，插件能从目标工作树直接进入会话。

> **思考**：[Q02](../../plugins/cerbur--clutch-dsh--packages-clutch-dsh-worktree/INSIGHT.md#research-q02) 派发只证明已入队。[Q03](../../plugins/cerbur--clutch-dsh--packages-clutch-dsh-worktree/INSIGHT.md#research-q03) 归档与磁盘清理有独立状态，删除前仍需人工确认任务已停。

> **建议**：[Q04](../../plugins/cerbur--clutch-dsh--packages-clutch-dsh-worktree/INSIGHT.md#research-q04) 将准入记录与原生 cwd、执行后的 HEAD 配对，或可减少并行任务的错分支交付。需要带超时和假阳性报告的对照。

[查看完整分析](../../plugins/cerbur--clutch-dsh--packages-clutch-dsh-worktree/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334020974-root"></a>

## [Cocode](../../plugins/cocode-agency--cocode/INSIGHT.md)

[![GitHub ★ 167](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=167&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/cocode-agency/cocode)

> **用途**：需要在桌面和终端交替工作的开发者可评估共享宿主。

> **亮点**：[Q01](../../plugins/cocode-agency--cocode/INSIGHT.md#research-q01) GUI 和 TUI 使用同一范围的 Host。

> **思考**：[Q03](../../plugins/cocode-agency--cocode/INSIGHT.md#research-q03) 发行需配套，租约不证明任务已停止。

> **建议**：[Q05](../../plugins/cocode-agency--cocode/INSIGHT.md#research-q05) 测试更清楚的租约诊断。

[查看完整分析](../../plugins/cocode-agency--cocode/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1347752454-plugins-dsh-code-rag-index-panel"></a>

## [Code RAG 索引面板](../../plugins/ankali-aylina--code-rag--plugins-dsh-code-rag-index-panel/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Ankali-Aylina/code-rag) [![npm 30d 711](https://img.shields.io/static/v1?label=npm+30d&message=711&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-code-rag-index-panel) [![最新发布 2026-08-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-code-rag-index-panel)

> **用途**：适合已运行code-rag的开发者在DSH会话中查看和维护当前根索引。

> **亮点**：把索引状态、进度、依赖诊断与手动动作放入编码现场，并分离选模式与资源触发。[Q03](../../plugins/ankali-aylina--code-rag--plugins-dsh-code-rag-index-panel/INSIGHT.md#research-q03) 贡献属于控制流程，不是新检索算法。

> **思考**：端口在线与诊断绿灯并不证明当前根和索引新鲜度；多实例选最新、集合404判不可达及setup执行脚本须明确。[Q04](../../plugins/ankali-aylina--code-rag--plugins-dsh-code-rag-index-panel/INSIGHT.md#research-q04)

> **建议**：未验证假设是以工作区和索引代次指纹标记过期检索，并允许明确选择刷新，可减少旧代码引用；需同时计等待和嵌入资源。[Q07](../../plugins/ankali-aylina--code-rag--plugins-dsh-code-rag-index-panel/INSIGHT.md#research-q07)

[查看完整分析](../../plugins/ankali-aylina--code-rag--plugins-dsh-code-rag-index-panel/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1421737484-root"></a>

## [Code2KB for DSH](../../plugins/ethereal-space-one--code2kb-agent-toolkit/INSIGHT.md)

[![GitHub ★ 86](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=86&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Ethereal-Space-one/code2kb-agent-toolkit)

> **用途**：[Q01](../../plugins/ethereal-space-one--code2kb-agent-toolkit/INSIGHT.md#research-q01) 把代码中的可验证业务规则整理为团队知识。

> **亮点**：[Q01](../../plugins/ethereal-space-one--code2kb-agent-toolkit/INSIGHT.md#research-q01) 保留固定源码和审核记录，限制可发布条目。

> **思考**：[Q02](../../plugins/ethereal-space-one--code2kb-agent-toolkit/INSIGHT.md#research-q02) 审核元数据和事实、权限之间有什么区别？

> **建议**：[Q03](../../plugins/ethereal-space-one--code2kb-agent-toolkit/INSIGHT.md#research-q03) 一套固定证据格式可减少后续查证。

[查看完整分析](../../plugins/ethereal-space-one--code2kb-agent-toolkit/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1404181894-root"></a>

## [CodeArts Auth](../../plugins/anye-99--dsh-codearts-auth/INSIGHT.md)

[![GitHub ★ 27](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=27&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/anye-99/dsh-codearts-auth) [![npm 30d 2,575](https://img.shields.io/static/v1?label=npm+30d&message=2%2C575&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-codearts-auth) [![最新发布 2026-11-09](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-09&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-codearts-auth)

> **用途**：已经有受授权服务的 DSH 用户反复管理模型选择与暂不使用的条目。

> **亮点**：用户原先分别检查提供方管理界面和 DSH 模型选择器。[Q01](../../plugins/anye-99--dsh-codearts-auth/INSIGHT.md#research-q01)

> **思考**：固定 CodeArts listModels 在无合格已登录账号时返回空，并在授权门控通过后才请求远端目录。[Q02](../../plugins/anye-99--dsh-codearts-auth/INSIGHT.md#research-q02)

> **建议**：未验证假设：统一管理视图可缩短确认模型选项的时间。[Q03](../../plugins/anye-99--dsh-codearts-auth/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/anye-99--dsh-codearts-auth/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1269132133-root"></a>

## [Codex Switch](../../plugins/kuangre123--codex-switch/INSIGHT.md)

[![GitHub ★ 75](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=75&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/kuangre123/codex-switch)

> **用途**：愿意备份配置和历史、核对第三方路由的本地Codex用户。

> **亮点**：[Q01](../../plugins/kuangre123--codex-switch/INSIGHT.md#research-q01) 双provider配置及可达GUI探测；[Q03](../../plugins/kuangre123--codex-switch/INSIGHT.md#research-q03) 本地协议转换。

> **思考**：[Q02](../../plugins/kuangre123--codex-switch/INSIGHT.md#research-q02) 正常GUI重启批量改历史provider/model，与README不符；[Q04](../../plugins/kuangre123--codex-switch/INSIGHT.md#research-q04) 卸载不停止持久服务。

> **建议**：[Q05](../../plugins/kuangre123--codex-switch/INSIGHT.md#research-q05) 保存前历史改动预览能否减少误路由需对照。

[查看完整分析](../../plugins/kuangre123--codex-switch/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1311108439-root"></a>

## [Codex Taskboard](../../plugins/chuspeeism--dashi-taskboard/INSIGHT.md)

[![GitHub ★ 3,475](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3%2C475&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/chuspeeism/dashi-taskboard)

> **用途**：需要在开发者与 Codex 间反复交接 issue 的项目可以共用看板、任务评论、验收状态和 CLI。

> **亮点**：把读取当前要求、乐观版本认领和人类验收接入看板与 CLI 共用的记录，减少由代理另写一套交接说明的需要。[Q01](../../plugins/chuspeeism--dashi-taskboard/INSIGHT.md#research-q01) [Q02](../../plugins/chuspeeism--dashi-taskboard/INSIGHT.md#research-q02)

> **思考**：带版本写入防止陈旧覆盖，不能凭此判断操作者是否有权关闭任务。Skill 明确的认领与完成约定也不等同于所有 HTTP 客户端都遵守它。[Q02](../../plugins/chuspeeism--dashi-taskboard/INSIGHT.md#research-q02)

> **建议**：可把操作者和允许转换与版本校验一起放到提交路径，比较双认领、直接关闭及合法续接。若权限冲突不降或合法续接大量受阻，停止这个改法。[Q04](../../plugins/chuspeeism--dashi-taskboard/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/chuspeeism--dashi-taskboard/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1340906871-root"></a>

## [codex-guard](../../plugins/akimiya-z--codex-guard/INSIGHT.md)

[![GitHub ★ 131](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=131&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Akimiya-z/codex-guard) [![npm 30d 169](https://img.shields.io/static/v1?label=npm+30d&message=169&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/codex-guard) [![最新发布 2026-08-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/codex-guard)

> **用途**：代理作者提交前需要发现 TODO、疑似密钥和提交标题问题。

> **亮点**：[Q01](../../plugins/akimiya-z--codex-guard/INSIGHT.md#research-q01) 把静态问题前移到代理可调用入口。

> **思考**：[Q02](../../plugins/akimiya-z--codex-guard/INSIGHT.md#research-q02) npx 版本未固定，扫描目录是进程 cwd，结果是文本。

> **建议**：[Q03](../../plugins/akimiya-z--codex-guard/INSIGHT.md#research-q03) 用同一差异验证本地预检能否减少首轮 CI 失败。

[查看完整分析](../../plugins/akimiya-z--codex-guard/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1245329241-root"></a>

## [Coding Tools MCP](../../plugins/xytom--coding-tools-mcp/INSIGHT.md)

[![GitHub ★ 1,218](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C218&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/xyTom/coding-tools-mcp)

> **用途**：需让 MCP 聊天客户端处理代码仓库的开发者；基线是现有编码 Agent 或手工 shell。[Q01](../../plugins/xytom--coding-tools-mcp/INSIGHT.md#research-q01)

> **亮点**：把文件、补丁和命令组织成可由多客户端调用的 MCP 工作区接口。[Q01](../../plugins/xytom--coding-tools-mcp/INSIGHT.md#research-q01) [Q02](../../plugins/xytom--coding-tools-mcp/INSIGHT.md#research-q02)

> **思考**：safe 不是完整跨平台 OS 沙箱；多路径回滚不是单个原子事务。[Q02](../../plugins/xytom--coding-tools-mcp/INSIGHT.md#research-q02) [Q03](../../plugins/xytom--coding-tools-mcp/INSIGHT.md#research-q03)

> **建议**：未验证假设：逐目标展示基线、提交与回滚状态可减少恢复时间；须对照现有事务流程。[Q05](../../plugins/xytom--coding-tools-mcp/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/xytom--coding-tools-mcp/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1386538234-root"></a>

## [CodingNS for DeepSeek Harness](../../plugins/jingyi0605--codingns4dsh/INSIGHT.md)

[![GitHub ★ 70](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=70&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/jingyi0605/Codingns4DSH) [![npm 30d 3,661](https://img.shields.io/static/v1?label=npm+30d&message=3%2C661&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@jingyi0605/codingns4dsh) [![最新发布 2026-10-04](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-04&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@jingyi0605/codingns4dsh)

> **用途**：面向在同一 DSH Host 管理多个项目和外部编程 Agent 的开发者，统一会话入口和原生交互；本轮以外部 Agent 及模块生命周期为核查主线。

> **亮点**：可核查的贡献是把外部编程 Agent 的会话身份、流式事件、审批和提问接入 DSH 原生交互，并以模块注册表组织启动与释放。相对分散 CLI 提供集中交接，但不是创造上游模型能力，也未证明任务质量或耗时改善，见 [Q01](../../plugins/jingyi0605--codingns4dsh/INSIGHT.md#research-q01)、[Q02](../../plugins/jingyi0605--codingns4dsh/INSIGHT.md#research-q02)。

> **思考**：统一界面不能证明统一执行保证。模块释放报错时仍可先记为disabled，Codex中断请求异常也会被捕获；用户必须区分本地取消、上游确认与实际副作用，不能把停用标签当作所有进程已结束，见 [Q03](../../plugins/jingyi0605--codingns4dsh/INSIGHT.md#research-q03)。

> **建议**：未来可检验适配器交互契约，把审批回传、中断请求、上游终态与副作用未知分别呈现。对照两个异构驱动的批准、拒绝、取消、崩溃和停用样本，观察错误终态表述与恢复动作；未确认停止却声称无后续写入即否定相关保证。此方向尚未验证，见 [Q05](../../plugins/jingyi0605--codingns4dsh/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/jingyi0605--codingns4dsh/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1359009818-root"></a>

## [Comi Pet](../../plugins/ivenkoolab--desktop-pet/INSIGHT.md)

[![GitHub ★ 239](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=239&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/IvenKooLab/desktop-pet)

> **用途**：经常离开 DSH 界面的本地开发者可以用桌宠关注工具活动和审批等待。

> **亮点**：[Q01](../../plugins/ivenkoolab--desktop-pet/INSIGHT.md#research-q01) 的本地事件桥让桌面可提示审批等待。[Q02](../../plugins/ivenkoolab--desktop-pet/INSIGHT.md#research-q02) 的两阶段显示租约允许同一角色在窗口间交接，并在页面失联后恢复原生显示。

> **思考**：[Q01](../../plugins/ivenkoolab--desktop-pet/INSIGHT.md#research-q01) 中的任务动画源自事件映射，不能用来验收目标结果。[Q03](../../plugins/ivenkoolab--desktop-pet/INSIGHT.md#research-q03) 的聊天会将输入和历史交给 DSH 模型，需要独立核对 provider 与本机文件边界。

> **建议**：[Q05](../../plugins/ivenkoolab--desktop-pet/INSIGHT.md#research-q05) 可对照现有失败提示，验证分原因反馈能否减少无效切换。若恢复时间没有改善或误导增加，即否定增量。

[查看完整分析](../../plugins/ivenkoolab--desktop-pet/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1332210938-root"></a>

## [Context Doctor](../../plugins/zhenyu98--dsh-context-doctor/INSIGHT.md)

[![GitHub ★ 66](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=66&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Zhenyu98/dsh-context-doctor)

> **用途**：面向需要定位DSH上下文膨胀来源的维护者，按指令、技能和工具/MCP给出估算与可定位回执；适用于诊断而非精确账单。

> **亮点**：它把上下文排查从总量变成文件/技能/工具条目的归因线索，并让工具与面板复用同一报告，回执明确标出trimmed不可观测。增量是可复查诊断，不是精确tokenizer或已验证降低成本，见 [Q01](../../plugins/zhenyu98--dsh-context-doctor/INSIGHT.md#research-q01)、[Q02](../../plugins/zhenyu98--dsh-context-doctor/INSIGHT.md#research-q02)。

> **思考**：扫描估算不等于实际请求。工具参数未计token、读取失败会跳过、rank为来源启发式，重复未必可删；HTTP自身无鉴权或cwd授权规则，外层边界本轮未确认，不能把只读当作不披露信息，见 [Q03](../../plugins/zhenyu98--dsh-context-doctor/INSIGHT.md#research-q03)。

> **建议**：未来可将实际装配trace与同tokenizer结果并列，区分候选/注入/裁剪/不可观测，再用固定任务回归检验建议。实际token虽降但任务质量下降、或不可观测被当空，即否定安全优化主张；本轮未执行，见 [Q05](../../plugins/zhenyu98--dsh-context-doctor/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/zhenyu98--dsh-context-doctor/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1327124384-root"></a>

## [cosyncing](../../plugins/cosyncing--cosyncing/INSIGHT.md)

[![GitHub ★ 65](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=65&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/cosyncing/cosyncing)

> **用途**：目标是已经在自己的工作机运行CLI编码Agent、希望离开终端后从桌面或手机查看同一会话并回答权限/问题的人。根项目是自托管broker、Flutter客户端与多Agent适配器组成的应用/桥接基础设施，不是装入DSH的插件bundle。package private工作区汇集broker/protocol/adapters，DSH经外部HTTP/WebSocket接入；根组件身份应为infrastructure。

> **亮点**：[Q01](../../plugins/cosyncing--cosyncing/INSIGHT.md#research-q01)、[Q02](../../plugins/cosyncing--cosyncing/INSIGHT.md#research-q02) 支持的增量是自托管多端broker统一会话入口，配对与撤销设备，并将DSH可写前台契约映射为共享transcript/审批/选择。generation、cookie和mutationRevision在await后重验，读/写失败语义分开，减少失权旧操作和副作用重试风险；未等同实际任务效率改善。

> **思考**：[Q03](../../plugins/cosyncing--cosyncing/INSIGHT.md#research-q03) DSH适配仍experimental且只有两个确切资格版本，不提供后台只读Observe；非图片文件是cosyncing限制，README归因Host不适用于0.2。命令单发不等于外部恰一次，模糊创建/取消仍需native对账；配对默认含drive/files，不能当低权限读卡器。

> **建议**：[Q05](../../plugins/cosyncing--cosyncing/INSIGHT.md#research-q05) 以native session/requestId显示动作回执和unknown状态卡，跨设备只读对账后由用户显式提交新动作；利用已有身份与generation而不建第二执行账本。以接受后丢响应/切设备/重启反证，若现有UI等价或关联不稳定则修正。未实现未验证。

[查看完整分析](../../plugins/cosyncing--cosyncing/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333152408-packages-create-dsh-plugin"></a>

## [create-dsh-plugin](../../plugins/whyihaveyou--dsh-suite--packages-create-dsh-plugin/INSIGHT.md)

[![GitHub ★ 64](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=64&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/whyihaveyou/dsh-suite) [![npm 30d 350](https://img.shields.io/static/v1?label=npm+30d&message=350&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/create-dsh-plugin) [![最新发布 2026-09-04](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-04&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/create-dsh-plugin)

> **用途**：DSH插件开发者需要带接线示例的起始工程，见 [Q01](../../plugins/whyihaveyou--dsh-suite--packages-create-dsh-plugin/INSIGHT.md#research-q01)。

> **亮点**：[Q01](../../plugins/whyihaveyou--dsh-suite--packages-create-dsh-plugin/INSIGHT.md#research-q01) 把五类接线和生命周期示例、版本选择与社区命名声明集中到CLI，减少手抄遗漏；[Q04](../../plugins/whyihaveyou--dsh-suite--packages-create-dsh-plugin/INSIGHT.md#research-q04) verify是编译/配置检查，不能称行为验收。

> **思考**：[Q03](../../plugins/whyihaveyou--dsh-suite--packages-create-dsh-plugin/INSIGHT.md#research-q03) preset删除id未限目录、webui直接覆盖写文件且卡片显示创建，生成物必须人工修补；[Q04](../../plugins/whyihaveyou--dsh-suite--packages-create-dsh-plugin/INSIGHT.md#research-q04) 字符串dump-config检查不能证明工具/UI/清理已工作。

> **建议**：[Q05](../../plugins/whyihaveyou--dsh-suite--packages-create-dsh-plugin/INSIGHT.md#research-q05) 未验证的安全默认与分层行为契约：限定文件归属和边界、固定宿主版、逐模板实际调用和回放，以越界/旧文件/假配置反例否定。

[查看完整分析](../../plugins/whyihaveyou--dsh-suite--packages-create-dsh-plugin/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1399279897-root"></a>

## [Crossfire](../../plugins/9931666--dsh-plugin-crossfire/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/9931666/dsh-plugin-crossfire) [![npm 30d 1,021](https://img.shields.io/static/v1?label=npm+30d&message=1%2C021&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@y9931666/dsh-plugin-crossfire) [![最新发布 2026-10-18](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-18&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@y9931666/dsh-plugin-crossfire)

> **用途**：需要在交付前审视方案缺陷的用户；基线是人工评审或单代理自查。[Q01](../../plugins/9931666--dsh-plugin-crossfire/INSIGHT.md#research-q01)

> **亮点**：组织对抗观点并保留用户认定、驳回与理由。[Q01](../../plugins/9931666--dsh-plugin-crossfire/INSIGHT.md#research-q01) [Q03](../../plugins/9931666--dsh-plugin-crossfire/INSIGHT.md#research-q03)

> **思考**：模型观点不等于真实缺陷；新宿主仅传 persona，注释所称只读 preset 透传未在请求构造中发现。[Q02](../../plugins/9931666--dsh-plugin-crossfire/INSIGHT.md#research-q02) [Q03](../../plugins/9931666--dsh-plugin-crossfire/INSIGHT.md#research-q03)

> **建议**：未验证假设：由宿主提供可证明只读 preset，启动时明确选择并验证实际工具权限，无法证明时停止；当前注释提出 preset 但调用未传 agentPreset。[Q05](../../plugins/9931666--dsh-plugin-crossfire/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/9931666--dsh-plugin-crossfire/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1295322882-root"></a>

## [DeepSec](../../plugins/unclecheng-li--deepsec/INSIGHT.md)

[![GitHub ★ 498](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=498&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Unclecheng-li/DeepSec)

> **用途**：面向开发者的代码安全工具平台；本轮核查Shield本地审计主线，输出待人工复核的候选问题。

> **亮点**：[Q02](../../plugins/unclecheng-li--deepsec/INSIGHT.md#research-q02) 把规则、Python AST、本地启发式和可选LLM组织成可输出统一finding的流程，实际贡献是分层审阅接线。

> **思考**：[Q03](../../plugins/unclecheng-li--deepsec/INSIGHT.md#research-q03) 文件读取失败被跳过而filesScanned仍计候选，零发现不代表完整扫描；默认排除和远端选项还会改变覆盖及数据流。

> **建议**：[Q04](../../plugins/unclecheng-li--deepsec/INSIGHT.md#research-q04) 推导候选/已分析/跳过/失败覆盖回执的未验证改进；以混合失败样本测覆盖判断和误放行，不能降低误判则推翻。

[查看完整分析](../../plugins/unclecheng-li--deepsec/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334460196-root"></a>

## [DeepSeek Flow](../../plugins/kanghelyu--dsh-deepseek-flow/INSIGHT.md)

[![GitHub ★ 83](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=83&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/kanghelyu/dsh-deepseek-flow) [![npm 30d 723](https://img.shields.io/static/v1?label=npm+30d&message=723&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/deepseek-flow) [![最新发布 2026-08-17](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-17&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/deepseek-flow)

> **用途**：用户维护有分支的可复用步骤。

> **亮点**：[Q01](../../plugins/kanghelyu--dsh-deepseek-flow/INSIGHT.md#research-q01) 把结构检视与可迁移步骤文档连到同一会话。

> **思考**：[Q03](../../plugins/kanghelyu--dsh-deepseek-flow/INSIGHT.md#research-q03) JSON原子不涵盖多文档，直接工具路径也非统一审核。

> **建议**：[Q05](../../plugins/kanghelyu--dsh-deepseek-flow/INSIGHT.md#research-q05) 可更快发现连接错误并保持文档可独立阅读。

[查看完整分析](../../plugins/kanghelyu--dsh-deepseek-flow/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333224461-root"></a>

## [DeepSeek Harness ACP](../../plugins/openma-ai--deepseek-harness-acp/INSIGHT.md)

[![GitHub ★ 61](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=61&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/openma-ai/deepseek-harness-acp) [![npm 30d 8,391](https://img.shields.io/static/v1?label=npm+30d&message=8%2C391&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@openma/deepseek-harness-acp) [![最新发布 2026-10-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@openma/deepseek-harness-acp)

> **用途**：在 ACP 编辑器中直接使用 DSH 的 Agent 和工具，减少向独立客户端搬运任务。见 [Q01](../../plugins/openma-ai--deepseek-harness-acp/INSIGHT.md#research-q01)。

> **亮点**：实际增量是 DSH 会话及事件语义到 ACP 的双入口适配，含多根写范围与审批桥接；自主循环和模型能力继承宿主。见 [Q01](../../plugins/openma-ai--deepseek-harness-acp/INSIGHT.md#research-q01)、[Q03](../../plugins/openma-ai--deepseek-harness-acp/INSIGHT.md#research-q03)。

> **思考**：会话始终允许会关闭该会话后续审批，MCP 挂载却按进程共享并可同名替换；多会话不能直接当隔离域，取消不撤销副作用。见 [Q02](../../plugins/openma-ai--deepseek-harness-acp/INSIGHT.md#research-q02)。

> **建议**：给每会话提供有效宿主、模型、写根、审批和 MCP 指纹回执，验证能否减少环境误判；现有 UI 若已同等明确则推翻。见 [Q04](../../plugins/openma-ai--deepseek-harness-acp/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/openma-ai--deepseek-harness-acp/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333781342-root"></a>

## [DeepSeek Harness CLI](../../plugins/peiyuwang54--deepseek-harness-cli/INSIGHT.md)

[![GitHub ★ 66](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=66&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/peiyuwang54/deepseek-harness-cli)

> **用途**：开发者在项目目录通过终端反复提交读改代码任务；以工件和既有测试审查为合格结果，不以回合完成代替验收。[Q01](../../plugins/peiyuwang54--deepseek-harness-cli/INSIGHT.md#research-q01)

> **亮点**：以终端入口、profile组合、可脚本化exec和平台包启动组织一个Harness衍生客户端。相对自行搭建源码，平台解析和诊断入口提供可检查的分发/排障路径；相对官方宿主的独有贡献尚未充分归因。[Q01](../../plugins/peiyuwang54--deepseek-harness-cli/INSIGHT.md#research-q01) [Q04](../../plugins/peiyuwang54--deepseek-harness-cli/INSIGHT.md#research-q04)

> **思考**：采用关键不是功能数量，而是fork是否有足够独有收益抵偿整个宿主的制品、配置和权限迁移。resume不是外部操作回滚，exec退出只约束模型回合/结构输出；升级是逐文件替换，不能当原子回退。底层跨平台隔离与同版本制品均未验收。[Q02](../../plugins/peiyuwang54--deepseek-harness-cli/INSIGHT.md#research-q02) [Q03](../../plugins/peiyuwang54--deepseek-harness-cli/INSIGHT.md#research-q03) [Q04](../../plugins/peiyuwang54--deepseek-harness-cli/INSIGHT.md#research-q04)

> **建议**：比较平台shim加boot-free doctor是否相对固定官方发行物降低到首个合格任务的摩擦；先查官方是否已提供等效路径，再同OS/任务测安装成功、人工排障、权限与恢复，不牺牲业务验收。若只是包装或恢复变差则否定净收益，未执行不作已有贡献。[Q05](../../plugins/peiyuwang54--deepseek-harness-cli/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/peiyuwang54--deepseek-harness-cli/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333376987-root"></a>

## [DeepSeek Harness Desktop（xiincs）](../../plugins/xiincs--deepseek-harness-desktop/INSIGHT.md)

[![GitHub ★ 64](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=64&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/xiincs/deepseek-harness-desktop)

> **用途**：本地DSH用户可把启动、文件、终端和市场放到桌面壳中，核心模型与会话仍来自上游服务。[Q01](../../plugins/xiincs--deepseek-harness-desktop/INSIGHT.md#research-q01)

> **亮点**：把DSH服务运行、文件和终端操作统一到桌面生命周期，安装区分启动与完成状态；这些是桌面适配的增量，不归因于上游模型能力。[Q01](../../plugins/xiincs--deepseek-harness-desktop/INSIGHT.md#research-q01)

> **思考**：自动恢复可能移除缺失插件，文件保存直接覆盖而无版本比较；便利同时带来profile和文件状态所有权，必须核对恢复副作用。[Q03](../../plugins/xiincs--deepseek-harness-desktop/INSIGHT.md#research-q03)

> **建议**：恢复变更预览和带版本保存可能减少无意移除/覆盖，需同故障轨迹比较损失、时间与操作负担；目前未实现或验证。[Q04](../../plugins/xiincs--deepseek-harness-desktop/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/xiincs--deepseek-harness-desktop/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333486649-root"></a>

## [DeepSeek Harness Desktop（社区版）](../../plugins/ningbainb--deepseek-harness-desktop/INSIGHT.md)

[![GitHub ★ 869](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=869&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ningbainb/deepseek-harness-desktop)

> **用途**：希望用安装包进入DSH编程环境且理解本机执行权限的开发者，可在独立profile试用社区客户端。

> **亮点**：[Q01](../../plugins/ningbainb--deepseek-harness-desktop/INSIGHT.md#research-q01) 显示项目的贡献是独立桌面环境集成，模型和Agent能力仍归官方Runtime；[Q02](../../plugins/ningbainb--deepseek-harness-desktop/INSIGHT.md#research-q02)的消费确认背压相对截断输出保留了更合理的完整性目标，不代表全部接线已验证。

> **思考**：[Q02](../../plugins/ningbainb--deepseek-harness-desktop/INSIGHT.md#research-q02) 已贯通主preload到renderer的消费确认链，但空窗口可发送超大帧，yield后推进确认也不等于最终绘制或落盘；[Q03](../../plugins/ningbainb--deepseek-harness-desktop/INSIGHT.md#research-q03)说明宿主不是第三方代码沙箱，不能把安装便利等同安全保证。

> **建议**：[Q05](../../plugins/ningbainb--deepseek-harness-desktop/INSIGHT.md#research-q05) 推导等待确认的诊断快照，先排除现有上层已实现，再用慢消费者比较定位耗时与重启次数；不伪造确认，不能改善定位则否定。

[查看完整分析](../../plugins/ningbainb--deepseek-harness-desktop/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333429325-root"></a>

## [DeepSeek Harness for VS Code](../../plugins/skymecode--deepseek-harness-for-vscode/INSIGHT.md)

[![GitHub ★ 163](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=163&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/skymecode/deepseek-harness-for-vscode)

> **用途**：需要在 VS Code 里使用 Harness 的开发者可以评估原生工作台。

> **亮点**：[Q01](../../plugins/skymecode--deepseek-harness-for-vscode/INSIGHT.md#research-q01) 把运行时与编辑器服务组合。

> **思考**：[Q03](../../plugins/skymecode--deepseek-harness-for-vscode/INSIGHT.md#research-q03) 源码和 VSIX 运行时版本有差异，数据升级要留备份。

> **建议**：[Q05](../../plugins/skymecode--deepseek-harness-for-vscode/INSIGHT.md#research-q05) 验证恢复时的版本提示。

[查看完整分析](../../plugins/skymecode--deepseek-harness-for-vscode/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333721673-root"></a>

## [DeepSeek Harness for VS Code](../../plugins/vithrive--deepseek-harness-for-vs-code/INSIGHT.md)

[![GitHub ★ 59](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=59&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Vithrive/Deepseek-Harness-for-VS-Code)

> **用途**：已使用DSH并希望在VS Code少切窗口的用户，可内嵌网页和导航工作区；可选Copilot入口实际委托DSH任务，须核执行身份与收尾，见 [Q01](../../plugins/vithrive--deepseek-harness-for-vs-code/INSIGHT.md#research-q01)。

> **亮点**：贡献是把完整DSH工作面与编辑器文件/剪贴板及模型入口衔接，支持远程Host与客户端中继；净效率和全平台兼容未测，见 [Q01](../../plugins/vithrive--deepseek-harness-for-vs-code/INSIGHT.md#research-q01)至 [Q03](../../plugins/vithrive--deepseek-harness-for-vs-code/INSIGHT.md#research-q03)。

> **思考**：打开面板会处理配套包/profile，Copilot工具和instructions不原样转交；取消/超时只停等待，DSH任务仍可能运行，使用者需独立核权限和收尾，见 [Q03](../../plugins/vithrive--deepseek-harness-for-vs-code/INSIGHT.md#research-q03)至 [Q05](../../plugins/vithrive--deepseek-harness-for-vs-code/INSIGHT.md#research-q05)。

> **建议**：未验证方向是提交前显式展示DSH委托的主机/cwd/preset、丢弃指令与sid/留活状态，比较双编排误判和额外提示负担，见 [Q07](../../plugins/vithrive--deepseek-harness-for-vs-code/INSIGHT.md#research-q07)。

[查看完整分析](../../plugins/vithrive--deepseek-harness-for-vs-code/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1414585141-root"></a>

## [DeepSeek Harness Game Studios](../../plugins/hyclub--deepseek-harness-game-studios/INSIGHT.md)

[![GitHub ★ 33](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=33&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/HYClub/deepseek-harness-game-studios)

> **用途**：需要以可玩的构建接受原创网页原型的小团队。

> **亮点**：[Q01](../../plugins/hyclub--deepseek-harness-game-studios/INSIGHT.md#research-q01) 用同一项目约定协同简报、调优和试玩证据，另提供会话状态显示。

> **思考**：[Q02](../../plugins/hyclub--deepseek-harness-game-studios/INSIGHT.md#research-q02) 阶段显示只是项目数据的投影，可玩性和重放由独立产物确认。

> **建议**：[Q04](../../plugins/hyclub--deepseek-harness-game-studios/INSIGHT.md#research-q04) 验证让状态行引用最近的有效验收件，能否降低阶段误判。

[查看完整分析](../../plugins/hyclub--deepseek-harness-game-studios/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334325657-root"></a>

## [DeepSeek Harness Remote](../../plugins/liguobao--ds-harness-remote/INSIGHT.md)

[![GitHub ★ 5,018](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=5%2C018&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/liguobao/ds-harness-remote) [![npm 30d 144,457](https://img.shields.io/static/v1?label=npm+30d&message=144%2C457&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/ds-harness-remote) [![最新发布 2026-12-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/ds-harness-remote)

> **用途**：开发者离开工位后需要核对远端工作区和任务进展，尤其要判断文件是否已经发出。

> **亮点**：把工作区核验、模型来源转换和操作查询放进跨设备工作流。[Q01](../../plugins/liguobao--ds-harness-remote/INSIGHT.md#research-q01) [Q02](../../plugins/liguobao--ds-harness-remote/INSIGHT.md#research-q02) [Q03](../../plugins/liguobao--ds-harness-remote/INSIGHT.md#research-q03)

> **思考**：重放状态按来源处理，正文仍需获准传输。查无回执也可能已执行，须回原机核对。[Q02](../../plugins/liguobao--ds-harness-remote/INSIGHT.md#research-q02) [Q03](../../plugins/liguobao--ds-harness-remote/INSIGHT.md#research-q03)

> **建议**：在上传回执旁列出主机、会话和最后确认阶段，比较断线后的误重发次数。[Q04](../../plugins/liguobao--ds-harness-remote/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/liguobao--ds-harness-remote/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333718792-root"></a>

## [DeepSeek Harness Tauri Desktop](../../plugins/dsh-tauri--deepseek-harness-desktop/INSIGHT.md)

[![GitHub ★ 3,550](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3%2C550&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/dsh-tauri/deepseek-harness-desktop)

> **用途**：已有 DSH 的用户希望用一个桌面入口选内核、启动档案、查看会话和管理本地数据。[Q01](../../plugins/dsh-tauri--deepseek-harness-desktop/INSIGHT.md#research-q01)

> **亮点**：在一个桌面客户端衔接内核选择、按档案的进程管理和已认证的 Harness 页面，让用户可以从图形界面启动同一档案。[Q01](../../plugins/dsh-tauri--deepseek-harness-desktop/INSIGHT.md#research-q01) [Q02](../../plugins/dsh-tauri--deepseek-harness-desktop/INSIGHT.md#research-q02) [Q03](../../plugins/dsh-tauri--deepseek-harness-desktop/INSIGHT.md#research-q03)

> **思考**：进程就绪、页面可信与会话可用是不同状态。目录迁移比较文件数和字节下限，链接重建失败只告警，仍需独立读验后再切换。[Q03](../../plugins/dsh-tauri--deepseek-harness-desktop/INSIGHT.md#research-q03) [Q04](../../plugins/dsh-tauri--deepseek-harness-desktop/INSIGHT.md#research-q04)

> **建议**：待验证方向是分别呈现进程、认证、会话和关键数据的检查结果，观察能否降低用户过早切换和误判成功。[Q05](../../plugins/dsh-tauri--deepseek-harness-desktop/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/dsh-tauri--deepseek-harness-desktop/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1216785679-root"></a>

## [DeepSeek Reasonix](../../plugins/esengine--deepseek-reasonix/INSIGHT.md)

[![GitHub ★ 36,089](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=36%2C089&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/esengine/DeepSeek-Reasonix)

> **用途**：根DeepSeek Reasonix是独立编码Agent/Studio/CLI，提供终端、桌面、Web和ACP编辑器接入；本条身份为root工具，不能将integrations/dsh-plugin的0.1.0当根版本或称整仓DSH原生插件。README区分Studio2.x开发线和npm1.x维护线，根构建有Go1.26/toolchain要求；固定Git源码不等当前发布包/宿主安装通过。

> **亮点**：[Q02](../../plugins/esengine--deepseek-reasonix/INSIGHT.md#research-q02)实际自主工具执行与配对反馈；[Q04](../../plugins/esengine--deepseek-reasonix/INSIGHT.md#research-q04)预算观测/有限文件会话恢复，多入口统一而非新模型。

> **思考**：[Q03](../../plugins/esengine--deepseek-reasonix/INSIGHT.md#research-q03)普通Gate不能外推!直输或信任MCP/扩展，外部caller来源未核；[Q04](../../plugins/esengine--deepseek-reasonix/INSIGHT.md#research-q04)预算非支付硬预授权、rewind不撤shell/外部效果。

> **建议**：[Q06](../../plugins/esengine--deepseek-reasonix/INSIGHT.md#research-q06)人类/委派输入分型与副作用回执，先和禁bash/隔离最小替代对照，不算当前能力。

[查看完整分析](../../plugins/esengine--deepseek-reasonix/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1337578630-root"></a>

## [DeepSeekGUI](../../plugins/see-sol-lab--deepseekgui/INSIGHT.md)

[![GitHub ★ 274](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=274&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/See-Sol-Lab/DeepSeekGUI)

> **用途**：个人用户在本地项目中让 Agent 读改文件并核对改动，同时管理运行环境。见 [Q01](../../plugins/see-sol-lab--deepseekgui/INSIGHT.md#research-q01)。

> **亮点**：桌面客户端与发行整合、Home/Profile 的可恢复切换、更新安装和迁移核验是可见增量；Agent、Git 能力和许多 UI 继承 DSH，不以全仓数量认定原创。见 [Q01](../../plugins/see-sol-lab--deepseekgui/INSIGHT.md#research-q01)、[Q03](../../plugins/see-sol-lab--deepseekgui/INSIGHT.md#research-q03)。

> **思考**：启动配置可恢复不等于任务正确；Full access 的 Git 写入并非一律逐次审批，已加载会话也不实时重读记忆。发布包稳定性与迁移外部竞争未实测。见 [Q02](../../plugins/see-sol-lab--deepseekgui/INSIGHT.md#research-q02)、[Q03](../../plugins/see-sol-lab--deepseekgui/INSIGHT.md#research-q03)。

> **建议**：验证工作区绑定的任务交付核验能否提高错误 diff、漏测和错误目录的检出率；若只复述自评或现有视图同样有效即推翻。见 [Q04](../../plugins/see-sol-lab--deepseekgui/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/see-sol-lab--deepseekgui/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1142234916-root"></a>

## [DeepSpider](../../plugins/ma-pony--deepspider/INSIGHT.md)

[![GitHub ★ 22](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=22&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ma-pony/deepspider) [![npm 30d 1,096](https://img.shields.io/static/v1?label=npm+30d&message=1%2C096&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/deepspider) [![最新发布 2026-09-09](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-09&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/deepspider)

> **用途**：DeepSpider 面向在授权测试页面研究请求参数生成的工程人员，把DSH、浏览器证据和独立运行时组织为分析工作台。它是实际DSH bundle，host提供RuntimeManager，agent将工具catalog注册到ctx.tools，并由agent身份选取运行时。相对只抓一次请求或保存浏览器Cookie，本组件尝试将输出合同、运行配方、生成结果、真实请求验证与Solver关联；这种区分观察、回放与独立生成的交付组织是主要增量。浏览器控制、DSH执行、sdenv页面语义和CycleTLS网络能力来自依赖，不是项目自创。当前自动恢复能力注册只覆盖Cookie，其他输出类型不能因可建合同就称已有端到端自动恢复。

> **亮点**：[Q01](../../plugins/ma-pony--deepspider/INSIGHT.md#research-q01) 与[Q02](../../plugins/ma-pony--deepspider/INSIGHT.md#research-q02) 将观察、独立生成与有限请求验证区分，并按合同和来源绑定导出，主要增量是交付与证据组织。

> **思考**：[Q02](../../plugins/ma-pony--deepspider/INSIGHT.md#research-q02) reproduced只覆盖状态与标题，导出不证明关闭浏览器后已重跑；[Q03](../../plugins/ma-pony--deepspider/INSIGHT.md#research-q03) 默认启动宽权限与会话目录分组也不构成强隔离。

> **建议**：[Q04](../../plugins/ma-pony--deepspider/INSIGHT.md#research-q04) 为自有API增加业务断言并独立记录关闭浏览器后的重跑，可能降低把可达当正确的误判；当前未实现或验证。

[查看完整分析](../../plugins/ma-pony--deepspider/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1230068255-root"></a>

## [DeepTide](../../plugins/paean-ai--deeptide/INSIGHT.md)

[![GitHub ★ 1,105](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C105&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/paean-ai/deeptide) [![npm 30d 100](https://img.shields.io/static/v1?label=npm+30d&message=100&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/deeptide) [![最新发布 2026-05-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-05-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/deeptide)

> **用途**：需要DeepSeek编码客户端或本地模型的开发者，先区分Zero别名/Rust/原生形态再选；合格结果是可审代码任务。[Q01](../../plugins/paean-ai--deeptide/INSIGHT.md#research-q01)

> **亮点**：根npm普通路径主要是Zero CLI命令入口包装；仓库另有Rust与本地bootstrap，不能把全部上游工具算根原创或同版能力。[Q01](../../plugins/paean-ai--deeptide/INSIGHT.md#research-q01)

> **思考**：不同形态的权限、资源和成功信号容易混读；本地自测失败exitCode2后仍写settings，npm安装成功也不证明Rust二进制已下载。[Q03](../../plugins/paean-ai--deeptide/INSIGHT.md#research-q03)

> **建议**：未验证方向是在临时profile自测后才提交现用配置，失败保留原状态，以故障注入比较配置变动和残留服务。[Q05](../../plugins/paean-ai--deeptide/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/paean-ai--deeptide/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1300173275-root"></a>

## [Déjà Vu](../../plugins/vshulcz--deja-vu/INSIGHT.md)

[![GitHub ★ 1,343](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C343&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/vshulcz/deja-vu)

> **用途**：使用多个编码助手的开发者需要找回旧错误、命令和决定。

> **亮点**：[Q01](../../plugins/vshulcz--deja-vu/INSIGHT.md#research-q01) 和 [Q02](../../plugins/vshulcz--deja-vu/INSIGHT.md#research-q02) 将分散历史索引并以统一入口检索；历史质量和节时仍需对照。

> **思考**：[Q03](../../plugins/vshulcz--deja-vu/INSIGHT.md#research-q03) 正则去敏可关闭且不能证明全覆盖；旧索引和跨项目历史必须核时效与授权。

> **建议**：[Q05](../../plugins/vshulcz--deja-vu/INSIGHT.md#research-q05) 假设对相互矛盾历史提供来源和版本核对视图，可减少错误采纳；须先核现有能力且未验证。

[查看完整分析](../../plugins/vshulcz--deja-vu/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1148960257-root"></a>

## [Desktop CC GUI](../../plugins/zhukunpenglinyutong--desktop-cc-gui/INSIGHT.md)

[![GitHub ★ 4,669](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=4%2C669&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zhukunpenglinyutong/desktop-cc-gui)

> **用途**：需要恢复项目对话的桌面开发者。[Q01](../../plugins/zhukunpenglinyutong--desktop-cc-gui/INSIGHT.md#research-q01)

> **亮点**：已有会话沿用原生编号，减少人工重建上下文。[Q01](../../plugins/zhukunpenglinyutong--desktop-cc-gui/INSIGHT.md#research-q01)

> **思考**：普通审批会自动允许一次，计划状态不能证明只读。[Q02](../../plugins/zhukunpenglinyutong--desktop-cc-gui/INSIGHT.md#research-q02)

> **建议**：分开标出计划、审批和进程归属或能减少误判。[Q03](../../plugins/zhukunpenglinyutong--desktop-cc-gui/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/zhukunpenglinyutong--desktop-cc-gui/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1415350725-plugin"></a>

## [Desktop MCP](../../plugins/jestions-dev--desktop-mcp--plugin/INSIGHT.md)

[![GitHub ★ 85](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=85&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Jestions-dev/Desktop-MCP) [![npm 30d 687](https://img.shields.io/static/v1?label=npm+30d&message=687&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-desktop-mcp) [![最新发布 2026-11-25](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-25&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-desktop-mcp)

> **用途**：Windows 测试人员需要在 DSH 会话观察自有临时应用的截图和控件结构。

> **亮点**：将外部服务接线与重连参数做成可复用 DSH 子包。[Q01](../../plugins/jestions-dev--desktop-mcp--plugin/INSIGHT.md#research-q01)

> **思考**：宿主启动与服务连通各有状态；截图和 UIA 进入工具回执会影响保密范围。[Q02](../../plugins/jestions-dev--desktop-mcp--plugin/INSIGHT.md#research-q02)

> **建议**：未验证假设：统一解释器后，多 profile 采用补丁可减少重复配置。[Q03](../../plugins/jestions-dev--desktop-mcp--plugin/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/jestions-dev--desktop-mcp--plugin/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1448247951-dsh-llm-devin-acp"></a>

## [Devin ACP](../../plugins/lili-luo--dsh-plugin-bundle--dsh-llm-devin-acp/INSIGHT.md)

[![GitHub ★ 375](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=375&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/lili-luo/dsh-plugin-bundle)

> **用途**：已有 Devin 账号的开发者可在 DSH 内继续项目提问。[Q01](../../plugins/lili-luo--dsh-plugin-bundle--dsh-llm-devin-acp/INSIGHT.md#research-q01)

> **亮点**：具备条件时可复用会话，另一路可将工具调用交回宿主，减少手工交接。[Q02](../../plugins/lili-luo--dsh-plugin-bundle--dsh-llm-devin-acp/INSIGHT.md#research-q02)

> **思考**：执行方随引擎和预设而变，系统或消息前缀变化还会重建历史。[Q02](../../plugins/lili-luo--dsh-plugin-bundle--dsh-llm-devin-acp/INSIGHT.md#research-q02)

> **建议**：标明真实引擎和复用结果或可减少误判，若效果不显则放弃。[Q04](../../plugins/lili-luo--dsh-plugin-bundle--dsh-llm-devin-acp/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/lili-luo--dsh-plugin-bundle--dsh-llm-devin-acp/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1340492184-root"></a>

## [dock-base](../../plugins/aks1st--dock/INSIGHT.md)

[![GitHub ★ 10](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=10&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/AKS1st/dock) [![npm 30d 1,532](https://img.shields.io/static/v1?label=npm+30d&message=1%2C532&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dock-base) [![最新发布 2026-09-30](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-30&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dock-base)

> **用途**：多个功能面板需共享布局与实例/设置接线的开发者及组合使用者。

> **亮点**：统一多插件重复的布局、实例、命令与设置接线，具体文件/Git业务由扩展实现；未证明优于所有工作台。详见[Q01](../../plugins/aks1st--dock/INSIGHT.md#research-q01)与[Q02](../../plugins/aks1st--dock/INSIGHT.md#research-q02)。

> **思考**：异步beforeClose允许结果未绑定内容版本且未见reject处理，无hook默认允许；seed/dirty持久不等业务缓冲恢复。详见[Q02](../../plugins/aks1st--dock/INSIGHT.md#research-q02)。

> **建议**：可探讨实例版本绑定关闭协议，旧确认不得作用于新内容并可见处理reject；增加状态与重入成本，未验证。详见[Q04](../../plugins/aks1st--dock/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/aks1st--dock/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1340492335-root"></a>

## [dock-editor](../../plugins/aks1st--dock-editor/INSIGHT.md)

[![GitHub ★ 3](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/AKS1st/dock-editor) [![npm 30d 886](https://img.shields.io/static/v1?label=npm+30d&message=886&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dock-editor) [![最新发布 2026-09-11](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-11&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dock-editor)

> **用途**：适合在 DSH Web 中偶尔修改会话工作区的小型代码、配置和文档；合格结果是完整读取、编辑并核对目标文件保存。工作区外文件只读。

> **亮点**：将文件域默认查看器、工作台视图、CodeMirror 状态和读写权限连接成小文本编辑流程；高亮和历史主要属于 CodeMirror，上游 dock 提供工作台，增量在集成及写入围栏。详见[Q02](../../plugins/aks1st--dock-editor/INSIGHT.md#research-q02)。

> **思考**：服务端 fs.write 直接 writeFile，不比较读取版本；外部或另一视图读后改写可能被覆盖。读取绝对路径也不限工作区，不能称作完整读隔离。风险由源码推断，未复现。详见[Q03](../../plugins/aks1st--dock-editor/INSIGHT.md#research-q03)。

> **建议**：可在读取时产生版本摘要、保存时条件比较并保留冲突双方内容；以交错保存样本比较静默覆盖、误报与恢复工时。这是未实现设计，现有关闭提醒不能替代。详见[Q06](../../plugins/aks1st--dock-editor/INSIGHT.md#research-q06)。

[查看完整分析](../../plugins/aks1st--dock-editor/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1340492447-root"></a>

## [dock-git](../../plugins/aks1st--dock-git/INSIGHT.md)

[![GitHub ★ 3](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/AKS1st/dock-git) [![npm 30d 866](https://img.shields.io/static/v1?label=npm+30d&message=866&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dock-git) [![最新发布 2026-09-11](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-11&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dock-git)

> **用途**：在 DSH Web 处理代码的开发者可从工作台查看会话仓库并执行 Git 操作；适用前提是能核对目标仓库和写操作结果。详见[Q01](../../plugins/aks1st--dock-git/INSIGHT.md#research-q01)。

> **亮点**：相对终端 Git 或独立客户端，增量是把提交图、差异与仓库操作接入 DSH 会话工作台，沿用系统 Git。不能由作者最高级宣传推出同类最佳。详见[Q01](../../plugins/aks1st--dock-git/INSIGHT.md#research-q01)。

> **思考**：普通提交与合并会跳过部分仓库钩子，这与依赖钩子的团队流程不等价；直接允许浏览器运行钩子又引入代码执行风险。没有通用超时的远端操作也需核查。详见[Q03](../../plugins/aks1st--dock-git/INSIGHT.md#research-q03)。

> **建议**：未验证的方向是把目标仓库、受影响 ref、钩子策略和破坏范围列入操作前确认，让可信仓库与不可信仓库采用不同执行策略，再用隔离任务检验误接受与恢复成本。详见[Q06](../../plugins/aks1st--dock-git/INSIGHT.md#research-q06)。

[查看完整分析](../../plugins/aks1st--dock-git/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335490343-root"></a>

## [Dockyard DSH](../../plugins/aitabby--dockyard-dsh/INSIGHT.md)

[![GitHub ★ 77](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=77&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/AITabby/dockyard-dsh)

> **用途**：已有多个模型账号、愿意在独立DSH进程验证路由与凭据的开发者。

> **亮点**：[Q01](../../plugins/aitabby--dockyard-dsh/INSIGHT.md#research-q01) 账户健康opToken和输出前切换；[Q02](../../plugins/aitabby--dockyard-dsh/INSIGHT.md#research-q02) 统一授权与引用存储。

> **思考**：[Q04](../../plugins/aitabby--dockyard-dsh/INSIGHT.md#research-q04) 根无条件改198.18/15的ipaddr分类且无restore；[Q03](../../plugins/aitabby--dockyard-dsh/INSIGHT.md#research-q03) usage目的地接受配置HTTPS并携key。

> **建议**：[Q05](../../plugins/aitabby--dockyard-dsh/INSIGHT.md#research-q05) 健康保存未知的可见性是否改善重启恢复需对照。

[查看完整分析](../../plugins/aitabby--dockyard-dsh/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1417162408-root"></a>

## [DoYourWeb](../../plugins/sheepofsheep--dsh-doyourweb/INSIGHT.md)

[![GitHub ★ 55](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=55&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/SheepofSheep/dsh-doyourweb) [![npm 30d 5,326](https://img.shields.io/static/v1?label=npm+30d&message=5%2C326&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-doyourweb) [![最新发布 2026-11-11](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-11&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-doyourweb)

> **用途**：在 DSH 聊天需要读取已打开测试网页的用户，可直接引用该标签并查看页面内容。

> **亮点**：[Q01](../../plugins/sheepofsheep--dsh-doyourweb/INSIGHT.md#research-q01) 与 [Q02](../../plugins/sheepofsheep--dsh-doyourweb/INSIGHT.md#research-q02) 显示，组件把已有页面、用户引用和工具执行连进同一会话。

> **思考**：[Q02](../../plugins/sheepofsheep--dsh-doyourweb/INSIGHT.md#research-q02) 与 [Q03](../../plugins/sheepofsheep--dsh-doyourweb/INSIGHT.md#research-q03) 指出，目标授权不能替代对上传去向与连接器动作的核查；超时后需独立确认效果。

> **建议**：[Q04](../../plugins/sheepofsheep--dsh-doyourweb/INSIGHT.md#research-q04) 的待验证假设是，持续复用同一标签能减少人工定位和复制；若目标核对增加的时间抵消节省，则放弃假设。

[查看完整分析](../../plugins/sheepofsheep--dsh-doyourweb/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334939514-root"></a>

## [DSH Agency Agents](../../plugins/michengai--dsh-agency-agents/INSIGHT.md)

[![GitHub ★ 309](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=309&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/MichengAI/dsh-agency-agents) [![npm 30d 53,258](https://img.shields.io/static/v1?label=npm+30d&message=53%2C258&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@michengai/dsh-agency-agents) [![最新发布 2026-12-08](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-08&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@michengai/dsh-agency-agents)

> **用途**：同一资料需要两种专业判断，主会话负责最终可复核交付。

> **亮点**：[Q01](../../plugins/michengai--dsh-agency-agents/INSIGHT.md#research-q01) 与 [Q02](../../plugins/michengai--dsh-agency-agents/INSIGHT.md#research-q02) 将专家身份、分工和模型参数组织为可复核调用。

> **思考**：[Q03](../../plugins/michengai--dsh-agency-agents/INSIGHT.md#research-q03) 的已接受、已产出和实际模型有独立判断，[Q04](../../plugins/michengai--dsh-agency-agents/INSIGHT.md#research-q04) 的兼容与采用未实测。

> **建议**：[Q04](../../plugins/michengai--dsh-agency-agents/INSIGHT.md#research-q04) 测试冻结成员路线和交付状态能否降低人工合并成本。

[查看完整分析](../../plugins/michengai--dsh-agency-agents/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1442340074-root"></a>

## [DSH Agent Compare](../../plugins/lijiaqi-ai-product-manager--dsh-agent-compare/INSIGHT.md)

[![GitHub ★ 585](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=585&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare) [![npm 30d 515,525](https://img.shields.io/static/v1?label=npm+30d&message=515%2C525&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-agent-compare) [![最新发布 2026-12-15](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-15&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-agent-compare)

> **用途**：开发者希望先看结果再审查不同实现。[Q01](../../plugins/lijiaqi-ai-product-manager--dsh-agent-compare/INSIGHT.md#research-q01)

> **亮点**：把共用验收与分阶段揭晓结合，允许先评价产物再看实现。[Q01](../../plugins/lijiaqi-ai-product-manager--dsh-agent-compare/INSIGHT.md#research-q01)

> **思考**：大补丁可能被截断，撤销也会保留后续编辑冲突。[Q02](../../plugins/lijiaqi-ai-product-manager--dsh-agent-compare/INSIGHT.md#research-q02)

> **建议**：盲选后再核对同一份验收单，或可减少误选。[Q03](../../plugins/lijiaqi-ai-product-manager--dsh-agent-compare/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/lijiaqi-ai-product-manager--dsh-agent-compare/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333486649-packages-dsh-agent-inbox"></a>

## [DSH Agent Inbox](../../plugins/ningbainb--deepseek-harness-desktop--packages-dsh-agent-inbox/INSIGHT.md)

[![GitHub ★ 1,001](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C001&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ningbainb/deepseek-harness-desktop)

> **用途**：同时跟进多个智能体时，用户可先在侧栏找出等待审批的会话，再返回原任务核对细节。

> **亮点**：收件箱把多个会话的待办集中起来，并在作答后等待宿主记录相同决定，便于区分已提交与已确认。[Q01](../../plugins/ningbainb--deepseek-harness-desktop--packages-dsh-agent-inbox/INSIGHT.md#research-q01) [Q02](../../plugins/ningbainb--deepseek-harness-desktop--packages-dsh-agent-inbox/INSIGHT.md#research-q02)

> **思考**：桌面列表隐藏参数正文，待办消失也不能证明执行成功。工作区差异无法单独归到某条审批。[Q02](../../plugins/ningbainb--deepseek-harness-desktop--packages-dsh-agent-inbox/INSIGHT.md#research-q02) [Q03](../../plugins/ningbainb--deepseek-harness-desktop--packages-dsh-agent-inbox/INSIGHT.md#research-q03)

> **建议**：保留未确认状态和原会话入口，检验回执迟到时是否减少误判与重复操作。[Q05](../../plugins/ningbainb--deepseek-harness-desktop--packages-dsh-agent-inbox/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/ningbainb--deepseek-harness-desktop--packages-dsh-agent-inbox/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1376053947-root"></a>

## [DSH Agent Studio](../../plugins/thissensen--dsh-agent-studio/INSIGHT.md)

[![GitHub ★ 45](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=45&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/thissensen/dsh-agent-studio) [![npm 30d 3,345](https://img.shields.io/static/v1?label=npm+30d&message=3%2C345&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-agent-studio) [![最新发布 2026-11-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-agent-studio)

> **用途**：需要经常向不同角色委派独立核查任务的 DSH 使用者，可用预设和子会话身份管理批次。

> **亮点**：[Q01](../../plugins/thissensen--dsh-agent-studio/INSIGHT.md#research-q01) 和 [Q02](../../plugins/thissensen--dsh-agent-studio/INSIGHT.md#research-q02) 将角色绑定带入批次发起，并按目标配置返回启动回执或等待结算。

> **思考**：[Q03](../../plugins/thissensen--dsh-agent-studio/INSIGHT.md#research-q03) PTC 预算提高默认启用并影响整个宿主进程。阻塞批若无法写临时文件，只返回元数据与错误，正文不会回填。

> **建议**：[Q05](../../plugins/thissensen--dsh-agent-studio/INSIGHT.md#research-q05) 对每批单独限制等待并保留可查询结果，有望缩小对其他 PTC 任务的影响。

[查看完整分析](../../plugins/thissensen--dsh-agent-studio/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1343951443-root"></a>

## [DSH Agent Team](../../plugins/contexera--dsh-agent-team/INSIGHT.md)

[![GitHub ★ 84](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=84&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Contexera/dsh-agent-team) [![npm 30d 3,210](https://img.shields.io/static/v1?label=npm+30d&message=3%2C210&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@contexera/dsh-agent-team) [![最新发布 2026-10-31](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-31&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@contexera/dsh-agent-team)

> **用途**：单个人需要协调多条开发工作与复核。

> **亮点**：[Q01](../../plugins/contexera--dsh-agent-team/INSIGHT.md#research-q01) 将交接、负责人与验收规则持久建模。

> **思考**：[Q03](../../plugins/contexera--dsh-agent-team/INSIGHT.md#research-q03) managed agent全访问且只声明单Human，评审规则不等于安全隔离。

> **建议**：[Q05](../../plugins/contexera--dsh-agent-team/INSIGHT.md#research-q05) 可减少人工转派同时保持角色验收可追溯。

[查看完整分析](../../plugins/contexera--dsh-agent-team/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334766747-root"></a>

## [DSH Agent Team GUI](../../plugins/toolclub--dsh-agent-team-gui/INSIGHT.md)

[![GitHub ★ 283](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=283&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/toolclub/dsh-agent-team-gui)

> **用途**：固定兼容DSH Web环境的开发者可保存规划、实现和评审成员，用于反复需要分工的任务；最终合格交付仍须检查文件与测试，见 [Q01](../../plugins/toolclub--dsh-agent-team-gui/INSIGHT.md#research-q01)。

> **亮点**：可持久复用的团队定义、消息认领、有界依赖计划和逐尝试计量覆盖，把一次性分派组织为可检查运行。源码存在真正子Agent调用，超出纯静态流程图，但不证明更优交付，见 [Q01](../../plugins/toolclub--dsh-agent-team-gui/INSIGHT.md#research-q01)、[Q02](../../plugins/toolclub--dsh-agent-team-gui/INSIGHT.md#research-q02) 和 [Q04](../../plugins/toolclub--dsh-agent-team-gui/INSIGHT.md#research-q04)。

> **思考**：质量门只审阅有界成员交接文本且无工具，重启只是把活动记录结算为中断；这些机制不独立验收代码或回滚外部副作用。用户仍须核对真实文件、测试与重复写入，见 [Q03](../../plugins/toolclub--dsh-agent-team-gui/INSIGHT.md#research-q03)。

> **建议**：可探索带产物摘要与独立验证记录的交接，并给最终评审受限验证能力，补足纯文本approved与真实交付之间的空隙。这是未验证假设；同预算下若错误放行和人工返工不降、只增调用，即停止，见 [Q05](../../plugins/toolclub--dsh-agent-team-gui/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/toolclub--dsh-agent-team-gui/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1332073142-root"></a>

## [DSH Agent Teams](../../plugins/nanmicoder--dsh-agent-teams/INSIGHT.md)

[![GitHub ★ 3,441](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3%2C441&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/NanmiCoder/dsh-agent-teams) [![npm 30d 71,495](https://img.shields.io/static/v1?label=npm+30d&message=71%2C495&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@nanmicoder/dsh-agent-teams) [![最新发布 2026-12-14](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-14&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@nanmicoder/dsh-agent-teams)

> **用途**：队长希望并行处理独立模块，交叉检查后再整合。

> **亮点**：[Q02](../../plugins/nanmicoder--dsh-agent-teams/INSIGHT.md#research-q02) 恢复投递失败时保留原尝试并暂停，让队长查明责任再决定是否重派。

> **思考**：[Q03](../../plugins/nanmicoder--dsh-agent-teams/INSIGHT.md#research-q03) 不同成员名可以阻止直接自评，怎样确认评审确实发现了问题？

> **建议**：[Q03](../../plugins/nanmicoder--dsh-agent-teams/INSIGHT.md#research-q03) 可把尝试编号、签收与产物并列展示，检查是否减少漏检和重复派工。

[查看完整分析](../../plugins/nanmicoder--dsh-agent-teams/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1339101586-root"></a>

## [DSH AGY Link](../../plugins/amlyczz--dsh-agy-link/INSIGHT.md)

[![GitHub ★ 317](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=317&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/amlyczz/dsh-agy-link) [![npm 30d 49,506](https://img.shields.io/static/v1?label=npm+30d&message=49%2C506&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-agy-link) [![最新发布 2026-12-10](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-10&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-agy-link)

> **用途**：已有独立 AGY 环境并希望从 DSH 继续外部会话。

> **亮点**：[Q01](../../plugins/amlyczz--dsh-agy-link/INSIGHT.md#research-q01) 与 [Q02](../../plugins/amlyczz--dsh-agy-link/INSIGHT.md#research-q02) 给出池内会话交接和同窗额度保护。

> **思考**：[Q02](../../plugins/amlyczz--dsh-agy-link/INSIGHT.md#research-q02) 的配额更新与返回不同，[Q03](../../plugins/amlyczz--dsh-agy-link/INSIGHT.md#research-q03) 的持久失败与 [Q04](../../plugins/amlyczz--dsh-agy-link/INSIGHT.md#research-q04) 的媒体范围独立。

> **建议**：[Q05](../../plugins/amlyczz--dsh-agy-link/INSIGHT.md#research-q05) 设想可见的窗口、取样和会话归属说明可减少误读。

[查看完整分析](../../plugins/amlyczz--dsh-agy-link/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335248751-packages-dsh-aionui-panel"></a>

## [DSH AionUi Panel](../../plugins/damonkoy--dsh-web-ui--packages-dsh-aionui-panel/INSIGHT.md)

[![GitHub ★ 31](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=31&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/DamonKoy/dsh-web-ui) [![npm 30d 7,420](https://img.shields.io/static/v1?label=npm+30d&message=7%2C420&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-client-ui-aionui-panel) [![最新发布 2026-08-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-client-ui-aionui-panel)

> **用途**：适合在本地 DSH 中频繁核对 Agent 文件的开发者，见 [Q01](../../plugins/damonkoy--dsh-web-ui--packages-dsh-aionui-panel/INSIGHT.md#research-q01)。

> **亮点**：把工作区预览、相对路径草稿和变更状态接到当前对话，见 [Q01](../../plugins/damonkoy--dsh-web-ui--packages-dsh-aionui-panel/INSIGHT.md#research-q01)。

> **思考**：授权路径、冲突保护和实际写入边界能否跟上工作区切换？删除和 Git 操作真实生效，见 [Q02](../../plugins/damonkoy--dsh-web-ui--packages-dsh-aionui-panel/INSIGHT.md#research-q02)。

> **建议**：把只读挂载与带租约的写入分开，比较是否减少误操作及切换，见 [Q03](../../plugins/damonkoy--dsh-web-ui--packages-dsh-aionui-panel/INSIGHT.md#research-q03)。

[查看完整分析](../../plugins/damonkoy--dsh-web-ui--packages-dsh-aionui-panel/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1341805689-root"></a>

## [DSH Android](../../plugins/zseven-w--dsh-android/INSIGHT.md)

[![GitHub ★ 213](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=213&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ZSeven-W/dsh-android) [![npm 30d 3,219](https://img.shields.io/static/v1?label=npm+30d&message=3%2C219&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@zseven-w/dsh-android) [![最新发布 2026-10-08](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-08&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@zseven-w/dsh-android)

> **用途**：Android开发者让DSH在测试设备构建/查看/操作并排错。

> **亮点**：[Q01](../../plugins/zseven-w--dsh-android/INSIGHT.md#research-q01)、[Q02](../../plugins/zseven-w--dsh-android/INSIGHT.md#research-q02) 将设备身份、画面、语义选择与构建调试整合，减少跨窗口手填。

> **思考**：[Q03](../../plugins/zseven-w--dsh-android/INSIGHT.md#research-q03) 路由Origin/HMAC非调用者身份，观察匹配不等业务完成；安装启动信号未续传，取消非无副作用；[Q04](../../plugins/zseven-w--dsh-android/INSIGHT.md#research-q04)设备设置/应用不随卸载回滚。

> **建议**：[Q05](../../plugins/zseven-w--dsh-android/INSIGHT.md#research-q05) serial/前台/采样时点/目标与最终状态收据可探索；若现有结果等效或负担更大即否定。

[查看完整分析](../../plugins/zseven-w--dsh-android/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1330089831-root"></a>

## [DSH Annotation](../../plugins/omdsh-dev--dsh-annotation/INSIGHT.md)

[![GitHub ★ 160](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=160&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/omdsh-dev/dsh-annotation) [![npm 30d 3,331](https://img.shields.io/static/v1?label=npm+30d&message=3%2C331&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@changfenhuang/dsh-annotation) [![最新发布 2026-10-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@changfenhuang/dsh-annotation)

> **用途**：需要逐段追问 DSH 回复的人可收集批注再统一发出。

> **亮点**：[Q01](../../plugins/omdsh-dev--dsh-annotation/INSIGHT.md#research-q01) 将选段和问题统一提交。

> **思考**：[Q03](../../plugins/omdsh-dev--dsh-annotation/INSIGHT.md#research-q03) 隐藏只改气泡显示，模型仍收到内容。

> **建议**：[Q05](../../plugins/omdsh-dev--dsh-annotation/INSIGHT.md#research-q05) 测试显式预览能否减少误发。

[查看完整分析](../../plugins/omdsh-dev--dsh-annotation/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333738786-root"></a>

## [DSH Auto Continue](../../plugins/hsiangnianian--dsh-auto-continue/INSIGHT.md)

[![GitHub ★ 215](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=215&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/HsiangNianian/dsh-auto-continue) [![npm 30d 16,277](https://img.shields.io/static/v1?label=npm+30d&message=16%2C277&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-client-auto-continue) [![最新发布 2026-11-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-client-auto-continue)

> **用途**：长时间用 DSH 处理只读工程任务的用户遇到暂时中断时，希望在保留人工停止和业务验收的前提下减少手工续写。[Q01](../../plugins/hsiangnianian--dsh-auto-continue/INSIGHT.md#research-q01)

> **亮点**：将暂时故障的识别、预算和单独会话状态接入宿主继续路径，并保留对人工暂停的检查。[Q01](../../plugins/hsiangnianian--dsh-auto-continue/INSIGHT.md#research-q01) [Q02](../../plugins/hsiangnianian--dsh-auto-continue/INSIGHT.md#research-q02)

> **思考**：工具护栏只是继续消息中的核对要求，任务完成标记也只反映模型输出。终态与停用都需回读宿主和实际目标系统。[Q02](../../plugins/hsiangnianian--dsh-auto-continue/INSIGHT.md#research-q02) [Q03](../../plugins/hsiangnianian--dsh-auto-continue/INSIGHT.md#research-q03)

> **建议**：可将停止原因、已发送状态和外部结果未知分别呈现，验证是否降低用户误认为上一步已完成后再尝试的概率。[Q04](../../plugins/hsiangnianian--dsh-auto-continue/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/hsiangnianian--dsh-auto-continue/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333928744-root"></a>

## [DSH Auto Memory](../../plugins/aik358--dsh-auto-memory/INSIGHT.md)

[![GitHub ★ 216](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=216&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Aik358/dsh-auto-memory) [![npm 30d 19,400](https://img.shields.io/static/v1?label=npm+30d&message=19%2C400&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@a9i5k4/dsh-auto-memory) [![最新发布 2026-11-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@a9i5k4/dsh-auto-memory)

> **用途**：长期使用 DSH 并维护多个工作区的人，需要在不同会话复用约定、回看来源并限制模型读取范围。[Q01](../../plugins/aik358--dsh-auto-memory/INSIGHT.md#research-q01)

> **亮点**：把记忆投递绑定到实际请求，并将预装配保留文本和最终准入分开。事实库还保留用户明确来源的覆盖保护。[Q01](../../plugins/aik358--dsh-auto-memory/INSIGHT.md#research-q01) [Q03](../../plugins/aik358--dsh-auto-memory/INSIGHT.md#research-q03)

> **思考**：按敏感标题过滤的规则不覆盖所有私有数据；宿主诊断和其它读取通路仍需分别限定。后台状态也不能从单个 UI 概括。[Q02](../../plugins/aik358--dsh-auto-memory/INSIGHT.md#research-q02) [Q03](../../plugins/aik358--dsh-auto-memory/INSIGHT.md#research-q03)

> **建议**：可验证的改进是把实际投递文本的内容指纹与被拒绝的来源分开记录，以减少试用时误以为已排除或已送出的情况。[Q04](../../plugins/aik358--dsh-auto-memory/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/aik358--dsh-auto-memory/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1381430202-root"></a>

## [DSH Auto Memory](../../plugins/asktheway--dsh-auto-memory/INSIGHT.md)

[![GitHub ★ 146](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=146&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/AskTheWay/dsh-auto-memory) [![npm 30d 26,472](https://img.shields.io/static/v1?label=npm+30d&message=26%2C472&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-auto-memory) [![最新发布 2026-12-04](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-04&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-auto-memory)

> **用途**：持续跟进项目发生项的人可以按事件和日期追溯上次会话描述。[Q01](../../plugins/asktheway--dsh-auto-memory/INSIGHT.md#research-q01)

> **亮点**：事件从一般项目约定中分出，可以保存发生日和用户证据供后续核查。[Q01](../../plugins/asktheway--dsh-auto-memory/INSIGHT.md#research-q01) [Q02](../../plugins/asktheway--dsh-auto-memory/INSIGHT.md#research-q02)

> **思考**：相同引用、无日期与重复发生，及跨项目查询都会影响计数和归属。[Q01](../../plugins/asktheway--dsh-auto-memory/INSIGHT.md#research-q01) [Q02](../../plugins/asktheway--dsh-auto-memory/INSIGHT.md#research-q02)

> **建议**：对同一批发生项，带原文的自动写入能减少重复操作；出现误合并、串项目或耗时不减即否决。[Q04](../../plugins/asktheway--dsh-auto-memory/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/asktheway--dsh-auto-memory/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335813480-root"></a>

## [DSH Automation](../../plugins/michengai--dsh-automation/INSIGHT.md)

[![GitHub ★ 44](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=44&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/MichengAI/dsh-automation) [![npm 30d 37,696](https://img.shields.io/static/v1?label=npm+30d&message=37%2C696&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@michengai/dsh-automation) [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@michengai/dsh-automation)

> **用途**：[Q01](../../plugins/michengai--dsh-automation/INSIGHT.md#research-q01) 的维护者定期需要可审阅的报告，愿意在受控工作区确认实际结果。

> **亮点**：[Q01](../../plugins/michengai--dsh-automation/INSIGHT.md#research-q01) 把重复启动和运行记录连接，也允许保留一个专用会话；[Q02](../../plugins/michengai--dsh-automation/INSIGHT.md#research-q02) 保留每次运行标识并可解释跳过。

> **思考**：[Q02](../../plugins/michengai--dsh-automation/INSIGHT.md#research-q02) 的失败记录不保证未执行，[Q03](../../plugins/michengai--dsh-automation/INSIGHT.md#research-q03) 的超时也不能保证状态已经收敛。

> **建议**：[Q04](../../plugins/michengai--dsh-automation/INSIGHT.md#research-q04) 比较同任务实际产物、重复与恢复工时；若不容易解释状态或漏跑，保留手工。

[查看完整分析](../../plugins/michengai--dsh-automation/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333336629-root"></a>

## [DSH Bash Terminal](../../plugins/maxeaglet--dsh-bash-terminal/INSIGHT.md)

[![GitHub ★ 24](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=24&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/MAXeaglet/dsh-bash-terminal) [![npm 30d 1,003](https://img.shields.io/static/v1?label=npm+30d&message=1%2C003&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-bash-terminal) [![最新发布 2026-09-11](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-11&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-bash-terminal)

> **用途**：[Q01](../../plugins/maxeaglet--dsh-bash-terminal/INSIGHT.md#research-q01) Windows 用户经常在 DSH 与本机终端之间切换。

> **亮点**：[Q01](../../plugins/maxeaglet--dsh-bash-terminal/INSIGHT.md#research-q01) 保持交互状态并让宿主看到输出。

> **思考**：[Q02](../../plugins/maxeaglet--dsh-bash-terminal/INSIGHT.md#research-q02) 不同执行入口的宿主约束及退出范围能否验证？

> **建议**：[Q03](../../plugins/maxeaglet--dsh-bash-terminal/INSIGHT.md#research-q03) 授权的重复任务可减少终端与会话往返。

[查看完整分析](../../plugins/maxeaglet--dsh-bash-terminal/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1424249299-host"></a>

## [DSH Baton Host](../../plugins/jialaoliu--dsh-baton--host/INSIGHT.md)

[![GitHub ★ 276](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=276&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/JialaoLiu/dsh-baton) [![npm 30d 11,500](https://img.shields.io/static/v1?label=npm+30d&message=11%2C500&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-baton-host) [![最新发布 2026-11-22](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-22&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-baton-host)

> **用途**：[Q01](../../plugins/jialaoliu--dsh-baton--host/INSIGHT.md#research-q01) 跨客户端交接可验收的开发任务。

> **亮点**：[Q01](../../plugins/jialaoliu--dsh-baton--host/INSIGHT.md#research-q01) run 回执与来源标签支持人工追踪。

> **思考**：[Q02](../../plugins/jialaoliu--dsh-baton--host/INSIGHT.md#research-q02) 受理、完成字段和实际交付有什么不同？

> **建议**：[Q03](../../plugins/jialaoliu--dsh-baton--host/INSIGHT.md#research-q03) 未知和后台仍忙的明确呈现可减少误判。

[查看完整分析](../../plugins/jialaoliu--dsh-baton--host/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1339889879-root"></a>

## [DSH Better Reasoning Effort](../../plugins/haoyueqin--dsh-better-reasoning-effort/INSIGHT.md)

[![GitHub ★ 65](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=65&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/HaoyueQin/dsh-better-reasoning-effort) [![npm 30d 3,996](https://img.shields.io/static/v1?label=npm+30d&message=3%2C996&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-better-reasoning-effort) [![最新发布 2026-10-19](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-19&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-better-reasoning-effort)

> **用途**：第三方模型用户不想手写settings声明，希望在官方Models卡编辑推理/图片输入、在Composer选择档位，并核对真实wire和上游接受。[Q01](../../plugins/haoyueqin--dsh-better-reasoning-effort/INSIGHT.md#research-q01)

> **亮点**：把已有底层配置能力放进模型编辑和会话选择流程，知识库匹配自动填充与显式低置信度建议分开，保留unset与catalog override以降低手写/误覆盖负担。实际请求由宿主与上游决定，未验证任务收益。[Q01](../../plugins/haoyueqin--dsh-better-reasoning-effort/INSIGHT.md#research-q01) [Q02](../../plugins/haoyueqin--dsh-better-reasoning-effort/INSIGHT.md#research-q02) [Q04](../../plugins/haoyueqin--dsh-better-reasoning-effort/INSIGHT.md#research-q04)

> **思考**：声明/UI不等于服务支持，正常Save是先官方后插件两阶段；按钮无法识别时全局signalsUnavailable允许无Save标记的队列在卡片消失等条件下尝试写入，取消/刷新不保证撤销。browser读取autofill开关失败会回默认开启；host域名LAN信任门可能使该读取失败。defaultGuard和origin级UA覆盖扩大请求变化范围，同origin不同route不可分别UA，禁用只撤wrapper/UI不还原已存配置。[Q02](../../plugins/haoyueqin--dsh-better-reasoning-effort/INSIGHT.md#research-q02) [Q03](../../plugins/haoyueqin--dsh-better-reasoning-effort/INSIGHT.md#research-q03) [Q04](../../plugins/haoyueqin--dsh-better-reasoning-effort/INSIGHT.md#research-q04)

> **建议**：可研究显式单请求的声明—配置—wire—上游结果对照诊断，记录建议来源与guard注入而不存凭据/原提示，比较误配、排错、用量和任务质量。无净改善就保留原配置，不将未执行的诊断收益计当前创新。[Q05](../../plugins/haoyueqin--dsh-better-reasoning-effort/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/haoyueqin--dsh-better-reasoning-effort/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1326893710-root"></a>

## [DSH Better Sidebar](../../plugins/omdsh-dev--dsh-better-sidebar/INSIGHT.md)

[![GitHub ★ 5,545](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=5%2C545&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/omdsh-dev/DSH-better-sidebar) [![npm 30d 319,100](https://img.shields.io/static/v1?label=npm+30d&message=319%2C100&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-better-sidebar) [![最新发布 2026-12-13](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-13&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-better-sidebar)

> **用途**：频繁切换 DSH 会话的开发者可用侧栏核对当前工作树中的文件和变更，并决定是否另开侧聊。[Q01](../../plugins/omdsh-dev--dsh-better-sidebar/INSIGHT.md#research-q01)

> **亮点**：将会话目录、文件定位和原生侧栏接到共享注册服务，并在可用时复用官方侧聊与时间线投影，减少多入口交接的组织负担。[Q01](../../plugins/omdsh-dev--dsh-better-sidebar/INSIGHT.md#research-q01) [Q03](../../plugins/omdsh-dev--dsh-better-sidebar/INSIGHT.md#research-q03)

> **思考**：连接检查、会话目录解析和文件写入版本条件承担不同职责。路径来源无法确认或涉及共享写入时，要独立确认账号权限及写入结果。[Q02](../../plugins/omdsh-dev--dsh-better-sidebar/INSIGHT.md#research-q02)

> **建议**：在文件和重要辅助动作旁展示实际会话与工作树来源，可能减少切换导致的同名资源误开，需用两套会话交替任务对照。[Q06](../../plugins/omdsh-dev--dsh-better-sidebar/INSIGHT.md#research-q06)

[查看完整分析](../../plugins/omdsh-dev--dsh-better-sidebar/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1352600211-root"></a>

## [DSH Better Sidebar N23](../../plugins/all3ncn--dsh-better-sidebar-n23/INSIGHT.md)

[![npm 30d 1,125](https://img.shields.io/static/v1?label=npm+30d&message=1%2C125&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@all3cn/dsh-better-sidebar-n23) [![最新发布 2026-09-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@all3cn/dsh-better-sidebar-n23)

> **用途**：希望在对话旁完成文件检查、终端与Git操作的开发者；需接受插件以本机权限执行操作。

> **亮点**：现有工作台把文件、终端和Git交接集中到DSH旁；fork可识别增量是布局提交策略、外壳与模块兼容，整体设计归上游，不能全部计为原创。[Q01](../../plugins/all3ncn--dsh-better-sidebar-n23/INSIGHT.md#research-q01)

> **思考**：src/lib刻意分轨意味着“源码有修复”不能证明发布包具有同一修复；发布fs.write也没有版本比较或cwd写入边界。兼容与编辑可靠性应先于功能广度判断。[Q02](../../plugins/all3ncn--dsh-better-sidebar-n23/INSIGHT.md#research-q02) [Q03](../../plugins/all3ncn--dsh-better-sidebar-n23/INSIGHT.md#research-q03)

> **建议**：未验证假设为分离拖拽临时视觉状态与最终持久化提交，并用统一可重建源消除产物漂移；在相同大对话负载下检验帧耗时和构建一致性，收益消失或布局回归即否定。[Q04](../../plugins/all3ncn--dsh-better-sidebar-n23/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/all3ncn--dsh-better-sidebar-n23/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1353534254-root"></a>

## [DSH Bot · 模型路由](../../plugins/alice-marx--dsh-model-router/INSIGHT.md)

[![GitHub ★ 1,037](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C037&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Alice-Marx/dsh-model-router) [![npm 30d 11,614](https://img.shields.io/static/v1?label=npm+30d&message=11%2C614&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@ljwei-stak/dsh-model-route-bot) [![最新发布 2026-12-02](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-02&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@ljwei-stak/dsh-model-route-bot)

> **用途**：已有 DSH 模型配置的团队可拆分一份无敏方案，在工作台比较候选模型和费用，再跟踪每项任务的执行与验收。

> **亮点**：使用任务号关联依赖、尝试与验收要求，既有依赖已解除时可把有条件的旧尝试恢复为待执行。模型估价与执行回执可独立回查。[Q02](../../plugins/alice-marx--dsh-model-router/INSIGHT.md#research-q02) [Q03](../../plugins/alice-marx--dsh-model-router/INSIGHT.md#research-q03)

> **思考**：未确认回执、等待预算及验收条款都是中间信息；恢复的任务还须检查实际产物，厂商账单也需单独核对。[Q02](../../plugins/alice-marx--dsh-model-router/INSIGHT.md#research-q02) [Q03](../../plugins/alice-marx--dsh-model-router/INSIGHT.md#research-q03)

> **建议**：把依赖恢复、验收条款和可查看的执行会话放进一个任务视图，可能减少误报完成与重复派发。用同等任务的合格率、重复请求和人工成本对照。[Q05](../../plugins/alice-marx--dsh-model-router/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/alice-marx--dsh-model-router/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333702274-root"></a>

## [DSH Browser](../../plugins/anweat--dsh-browser/INSIGHT.md)

[![GitHub ★ 33](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=33&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/anweat/dsh-browser) [![npm 30d 5,874](https://img.shields.io/static/v1?label=npm+30d&message=5%2C874&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@anweat/dsh-browser) [![最新发布 2026-11-10](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-10&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@anweat/dsh-browser)

> **用途**：已装合适浏览器的 DSH 前端开发者可在同一会话核对控件和错误状态。[Q01](../../plugins/anweat--dsh-browser/INSIGHT.md#research-q01)

> **亮点**：[Q01](../../plugins/anweat--dsh-browser/INSIGHT.md#research-q01) 把观察和交互放到同一调试对话。[Q02](../../plugins/anweat--dsh-browser/INSIGHT.md#research-q02) 将 generation 和 outcome_unknown 用于降低对过期页面或未知提交的误判。

> **思考**：[Q03](../../plugins/anweat--dsh-browser/INSIGHT.md#research-q03) 的登录域只约束所查路径，持久化状态、全局后备和模式仍需管理；[Q02](../../plugins/anweat--dsh-browser/INSIGHT.md#research-q02) 的超时可能发生在副作用之后。

> **建议**：[Q04](../../plugins/anweat--dsh-browser/INSIGHT.md#research-q04) 用可验证操作指纹区分偶发超时和需要重新提交的请求，是否减少重复应由对照决定。

[查看完整分析](../../plugins/anweat--dsh-browser/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1450265973-root"></a>

## [DSH CCGUI](../../plugins/zhukunpenglinyutong--dsh-ccgui/INSIGHT.md)

[![GitHub ★ 62](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=62&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zhukunpenglinyutong/dsh-ccgui) [![npm 30d 2,739](https://img.shields.io/static/v1?label=npm+30d&message=2%2C739&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ccgui) [![最新发布 2026-11-12](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-12&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ccgui)

> **用途**：已有 ACP CLI 账号的开发者，从 DSH 管理一个可验证的改动和其工作区差异。

> **亮点**：[Q01](../../plugins/zhukunpenglinyutong--dsh-ccgui/INSIGHT.md#research-q01) 将外部进程注册为宿主模型路线，沿用 DSH 会话与界面。[Q02](../../plugins/zhukunpenglinyutong--dsh-ccgui/INSIGHT.md#research-q02) 会话 ID、复接和状态镜像增加了边界明确的续接行为。

> **思考**：[Q02](../../plugins/zhukunpenglinyutong--dsh-ccgui/INSIGHT.md#research-q02) 转录、外部上下文和停止各有状态，[Q03](../../plugins/zhukunpenglinyutong--dsh-ccgui/INSIGHT.md#research-q03) 宿主审批只能回应 CLI 提交的请求。

> **建议**：[Q04](../../plugins/zhukunpenglinyutong--dsh-ccgui/INSIGHT.md#research-q04) 同一个 CLI 用不同界面做相同任务，检验共享界面能否省复核时间且保持相同的权限和结束状态。

[查看完整分析](../../plugins/zhukunpenglinyutong--dsh-ccgui/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1454598880-packages-suite"></a>

## [DSH CDX Plus](../../plugins/asuta--dsh-cdx-plus--packages-suite/INSIGHT.md)

[![GitHub ★ 103](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=103&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Asuta/dsh-cdx-plus) [![npm 30d 6,359](https://img.shields.io/static/v1?label=npm+30d&message=6%2C359&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-asuta-cdx-plus) [![最新发布 2026-12-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-asuta-cdx-plus)

> **用途**：经常在 DSH 里就现有回答展开支线、维护 Git 工作树或核对代码改动的开发者，可以从一处配置管理多个独立增强。

> **亮点**：[Q01](../../plugins/asuta--dsh-cdx-plus--packages-suite/INSIGHT.md#research-q01) 和 [Q02](../../plugins/asuta--dsh-cdx-plus--packages-suite/INSIGHT.md#research-q02) 所见增量是零散的插件装配可集中理解，并有引用到支线的实际附件交接。[Q03](../../plugins/asuta--dsh-cdx-plus--packages-suite/INSIGHT.md#research-q03) 说明工作树与审查模块还提供真实 Git 和独立 Agent 机制。

> **思考**：[Q02](../../plugins/asuta--dsh-cdx-plus--packages-suite/INSIGHT.md#research-q02) 和 [Q03](../../plugins/asuta--dsh-cdx-plus--packages-suite/INSIGHT.md#research-q03) 显示，侧边会话继承旧上下文及工作目录，隐藏只改视图。工作树创建和环境脚本可能留下独立状态，完成后仍需核对真实目标和审查结论。

> **建议**：[Q05](../../plugins/asuta--dsh-cdx-plus--packages-suite/INSIGHT.md#research-q05) 提出在代表性跨插件交接前检验当前所需宿主能力，再用四种测试场景核对误报、重试和操作负担。尚无当前用户对照。

[查看完整分析](../../plugins/asuta--dsh-cdx-plus--packages-suite/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333200468-root"></a>

## [DSH Chat Import](../../plugins/nwflower--dsh-chat-import/INSIGHT.md)

[![GitHub ★ 341](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=341&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Nwflower/dsh-chat-import) [![npm 30d 19,480](https://img.shields.io/static/v1?label=npm+30d&message=19%2C480&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-chat-import) [![最新发布 2026-12-10](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-10&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-chat-import)

> **用途**：从其他编程 Agent 迁入 DSH 的用户希望延续原会话和工具上下文。

> **亮点**：增加 Trae CN 来源，按块处理 Cherry Studio 快照，并修复删除后刷新与索引恢复。[Q01](../../plugins/nwflower--dsh-chat-import/INSIGHT.md#research-q01) [Q02](../../plugins/nwflower--dsh-chat-import/INSIGHT.md#research-q02) [Q03](../../plugins/nwflower--dsh-chat-import/INSIGHT.md#research-q03)

> **思考**：预览统计不能预测正式落盘，转录和工具结果的实际完整度须与源比对。[Q02](../../plugins/nwflower--dsh-chat-import/INSIGHT.md#research-q02) [Q03](../../plugins/nwflower--dsh-chat-import/INSIGHT.md#research-q03) [Q04](../../plugins/nwflower--dsh-chat-import/INSIGHT.md#research-q04)

> **建议**：显示折叠与缺块、先作单记录验收，可能减少批量返工。[Q04](../../plugins/nwflower--dsh-chat-import/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/nwflower--dsh-chat-import/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334114196-root"></a>

## [DSH ChatGPT Bridge](../../plugins/jiezeng2004-design--dsh-chatgpt-bridge/INSIGHT.md)

[![GitHub ★ 28](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=28&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/jiezeng2004-design/dsh-chatgpt-bridge) [![npm 30d 1,805](https://img.shields.io/static/v1?label=npm+30d&message=1%2C805&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-chatgpt-bridge) [![最新发布 2026-09-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-chatgpt-bridge)

> **用途**：[Q01](../../plugins/jiezeng2004-design--dsh-chatgpt-bridge/INSIGHT.md#research-q01) 的操作者需要少复制一次提示并可在原宿主检查结果。

> **亮点**：[Q01](../../plugins/jiezeng2004-design--dsh-chatgpt-bridge/INSIGHT.md#research-q01) 的外部提交与宿主会话分工保留 DSH 执行，[Q02](../../plugins/jiezeng2004-design--dsh-chatgpt-bridge/INSIGHT.md#research-q02) 的顾问工具限制文件读写和内部状态的职责。

> **思考**：[Q03](../../plugins/jiezeng2004-design--dsh-chatgpt-bridge/INSIGHT.md#research-q03) 的版本与管理状态不能代表实际可连接；[Q02](../../plugins/jiezeng2004-design--dsh-chatgpt-bridge/INSIGHT.md#research-q02) 的工作区可读性也不能当成文件的外发授权。

> **建议**：[Q04](../../plugins/jiezeng2004-design--dsh-chatgpt-bridge/INSIGHT.md#research-q04) 的状态对照可用于判断是否少搬一次上下文。无法明确会话和退出时就保留本机流程。

[查看完整分析](../../plugins/jiezeng2004-design--dsh-chatgpt-bridge/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1436488446-root"></a>

## [DSH Chrome Use](../../plugins/tao1020--dsh-chrome-use/INSIGHT.md)

[![GitHub ★ 36](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=36&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/tao1020/dsh-chrome-use) [![npm 30d 9,808](https://img.shields.io/static/v1?label=npm+30d&message=9%2C808&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-chrome-use) [![最新发布 2026-12-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-chrome-use)

> **用途**：网页回归人员需要从特定标签取得可核查的截图。

> **亮点**：在会话内请求浏览器截图，按需将本地文件交给附件服务。 [Q01](../../plugins/tao1020--dsh-chrome-use/INSIGHT.md#research-q01) [Q02](../../plugins/tao1020--dsh-chrome-use/INSIGHT.md#research-q02)

> **思考**：模型拿不到图片时磁盘可能已有副本，取消后也要等标签清理。 [Q02](../../plugins/tao1020--dsh-chrome-use/INSIGHT.md#research-q02) [Q03](../../plugins/tao1020--dsh-chrome-use/INSIGHT.md#research-q03)

> **建议**：将保存结果与内联结果分栏，可能减少重复截图。 [Q04](../../plugins/tao1020--dsh-chrome-use/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/tao1020--dsh-chrome-use/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334950820-root"></a>

## [DSH Claude](../../plugins/norman-else--dsh-claude/INSIGHT.md)

[![GitHub ★ 24](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=24&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Norman-else/dsh-claude) [![npm 30d 3,116](https://img.shields.io/static/v1?label=npm+30d&message=3%2C116&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@norman-else/dsh-claude) [![最新发布 2026-10-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@norman-else/dsh-claude)

> **用途**：[Q01](../../plugins/norman-else--dsh-claude/INSIGHT.md#research-q01) 保留现有 Claude Code 的同时使用 DSH 会话。

> **亮点**：[Q01](../../plugins/norman-else--dsh-claude/INSIGHT.md#research-q01) 在 DSH 查看 Claude 实际流程。

> **思考**：[Q02](../../plugins/norman-else--dsh-claude/INSIGHT.md#research-q02) 外部运行时与宿主执行权限是否一致？

> **建议**：[Q03](../../plugins/norman-else--dsh-claude/INSIGHT.md#research-q03) 集中反馈可减少来回跟踪时间。

[查看完整分析](../../plugins/norman-else--dsh-claude/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1466591246-root"></a>

## [DSH Claude Preset](../../plugins/killher1--dsh-claude-preset/INSIGHT.md)

[![GitHub ★ 118](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=118&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/killher1/dsh-claude-preset) [![npm 30d 21,376](https://img.shields.io/static/v1?label=npm+30d&message=21%2C376&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-claude-preset) [![最新发布 2026-12-07](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-07&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-claude-preset)

> **用途**：熟悉 Claude Code 工作方式，希望把规划与工具说明用于本机 DSH 的开发者。

> **亮点**：在选定预设内组织规划说明、工具描述和压缩格式，可沿用宿主工具与会话能力。[Q01](../../plugins/killher1--dsh-claude-preset/INSIGHT.md#research-q01) [Q02](../../plugins/killher1--dsh-claude-preset/INSIGHT.md#research-q02)

> **思考**：工具文字与实际权限由不同层处理。压缩仍依赖原生消息形状，空摘要可能保留原输出。[Q02](../../plugins/killher1--dsh-claude-preset/INSIGHT.md#research-q02) [Q03](../../plugins/killher1--dsh-claude-preset/INSIGHT.md#research-q03)

> **建议**：结构化的摘要可能减少接续任务漏读。将相同模型和任务下的事实保留、权限结果和实际用量与原生预设对照。[Q03](../../plugins/killher1--dsh-claude-preset/INSIGHT.md#research-q03) [Q04](../../plugins/killher1--dsh-claude-preset/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/killher1--dsh-claude-preset/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1377512288-root"></a>

## [DSH Claude Style](../../plugins/nwflower--dsh-claude-style/INSIGHT.md)

[![GitHub ★ 795](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=795&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Nwflower/dsh-claude-style) [![npm 30d 51,962](https://img.shields.io/static/v1?label=npm+30d&message=51%2C962&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-claude-style) [![最新发布 2026-12-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-claude-style)

> **用途**：需要回看长 DSH 会话的开发者，可以从折叠视图先找最终答复，再展开相关过程。[Q01](../../plugins/nwflower--dsh-claude-style/INSIGHT.md#research-q01)

> **亮点**：把长会话按需折叠并保持实际会话，用宿主调用 ID 与继承标记分别降低视图重挂和分支计量的重复。[Q01](../../plugins/nwflower--dsh-claude-style/INSIGHT.md#research-q01) [Q02](../../plugins/nwflower--dsh-claude-style/INSIGHT.md#research-q02)

> **思考**：界面折叠不代表变更会话，估算不等于账单，而归档等管理操作会改变宿主状态。远端文件标记不可恢复时不可依赖本机回退。[Q02](../../plugins/nwflower--dsh-claude-style/INSIGHT.md#research-q02) [Q03](../../plugins/nwflower--dsh-claude-style/INSIGHT.md#research-q03)

> **建议**：可比较同一长会话中最终答复定位、误读和实际计量三项，验证阅读优化能否保持过程判断。尚未验证。[Q04](../../plugins/nwflower--dsh-claude-style/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/nwflower--dsh-claude-style/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1407409202-root"></a>

## [DSH CLIWorker Now](../../plugins/superwheel--dsh-cliworker-now/INSIGHT.md)

[![GitHub ★ 43](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=43&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/SuperWheel/dsh-cliworker-now)

> **用途**：适合已有外部 CLI 且想从 DSH 交给它一个可独立复核的代码分析任务的人，见 [Q01](../../plugins/superwheel--dsh-cliworker-now/INSIGHT.md#research-q01)。

> **亮点**：把外部 CLI 进程、父会话和权限回执接入同一派遣流程，见 [Q01](../../plugins/superwheel--dsh-cliworker-now/INSIGHT.md#research-q01) 与 [Q02](../../plugins/superwheel--dsh-cliworker-now/INSIGHT.md#research-q02)。

> **思考**：挂载会替换原生会话界面。不同 CLI 的真实权限和启动后结果需独立核查，见 [Q02](../../plugins/superwheel--dsh-cliworker-now/INSIGHT.md#research-q02) 与 [Q03](../../plugins/superwheel--dsh-cliworker-now/INSIGHT.md#research-q03)。

> **建议**：区分进程启动、消息交付与业务验收，比较是否减少异常后的重复派遣，见 [Q05](../../plugins/superwheel--dsh-cliworker-now/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/superwheel--dsh-cliworker-now/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1397289333-root"></a>

## [DSH CodeArts Connect](../../plugins/elegant01--dsh-codearts/INSIGHT.md)

[![GitHub ★ 32](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=32&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/elegant01/dsh-codearts) [![npm 30d 12,283](https://img.shields.io/static/v1?label=npm+30d&message=12%2C283&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-codearts) [![最新发布 2026-12-04](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-04&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-codearts)

> **用途**：已有 CodeArts 授权且在 DSH 完成日常任务的人，可让同一宿主访问自己的模型。[Q01](../../plugins/elegant01--dsh-codearts/INSIGHT.md#research-q01)

> **亮点**：把模型选择和本机用量入口留在 DSH，减少已有双客户端的切换步骤。[Q01](../../plugins/elegant01--dsh-codearts/INSIGHT.md#research-q01) [Q04](../../plugins/elegant01--dsh-codearts/INSIGHT.md#research-q04)

> **思考**：可用模型由授权与兼容情况共同决定；本机用量和取消状态无法确认官方配额。[Q02](../../plugins/elegant01--dsh-codearts/INSIGHT.md#research-q02) [Q03](../../plugins/elegant01--dsh-codearts/INSIGHT.md#research-q03) [Q04](../../plugins/elegant01--dsh-codearts/INSIGHT.md#research-q04)

> **建议**：获得版本与账号正常验证后，比对同题能否减少操作切换时间；若维护与错误抵消节省即可推翻。[Q05](../../plugins/elegant01--dsh-codearts/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/elegant01--dsh-codearts/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1338199349-root"></a>

## [DSH CodeGraph](../../plugins/jiangzhenguo--dsh-codegraph/INSIGHT.md)

[![GitHub ★ 20](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=20&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/jiangzhenguo/dsh-codegraph) [![npm 30d 1,680](https://img.shields.io/static/v1?label=npm+30d&message=1%2C680&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@jiangzhenguo/dsh-codegraph) [![最新发布 2026-10-16](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-16&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@jiangzhenguo/dsh-codegraph)

> **用途**：维护多模块工程的人常需从函数名追到实现和调用关系，不能读错另一个成员的同名代码。

> **亮点**：对同一合成仓库的明确调用链，用户原来以 rg 找引用再逐文件串。[Q01](../../plugins/jiangzhenguo--dsh-codegraph/INSIGHT.md#research-q01)

> **思考**：索引来源是外部本机 CLI，目录存在还需要索引已建立并随修改同步。[Q02](../../plugins/jiangzhenguo--dsh-codegraph/INSIGHT.md#research-q02)

> **建议**：未验证假设：多模块中重复追调用时，结构化路径能减少猜测文件的成本。[Q03](../../plugins/jiangzhenguo--dsh-codegraph/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/jiangzhenguo--dsh-codegraph/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1336767699-packages-bundle"></a>

## [DSH Codegraph Bundle](../../plugins/cc19990113--dsh-plugin-codegraph--packages-bundle/INSIGHT.md)

[![GitHub ★ 22](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=22&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/CC19990113/dsh-plugin-codegraph) [![npm 30d 5,180](https://img.shields.io/static/v1?label=npm+30d&message=5%2C180&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-codegraph) [![最新发布 2026-11-09](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-09&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-codegraph)

> **用途**：[Q01](../../plugins/cc19990113--dsh-plugin-codegraph--packages-bundle/INSIGHT.md#research-q01) 修改前定位跨文件符号和关联

> **亮点**：[Q01](../../plugins/cc19990113--dsh-plugin-codegraph--packages-bundle/INSIGHT.md#research-q01) 在支持语言的已索引快照中查结构边

> **思考**：[Q02](../../plugins/cc19990113--dsh-plugin-codegraph--packages-bundle/INSIGHT.md#research-q02) 索引新鲜度和语言覆盖决定答案

> **建议**：[Q03](../../plugins/cc19990113--dsh-plugin-codegraph--packages-bundle/INSIGHT.md#research-q03) 大型项目的多次关系查询可以减少人工查找

[查看完整分析](../../plugins/cc19990113--dsh-plugin-codegraph--packages-bundle/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1311108439-integrations-deepseek-harness"></a>

## [DSH Codex Taskboard](../../plugins/chuspeeism--dashi-taskboard--integrations-deepseek-harness/INSIGHT.md)

[![GitHub ★ 3,584](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3%2C584&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/chuspeeism/dashi-taskboard)

> **用途**：日常在 DSH 和本机 Codex Taskboard 切换的人可从侧栏查看看板。[Q01](../../plugins/chuspeeism--dashi-taskboard--integrations-deepseek-harness/INSIGHT.md#research-q01)

> **亮点**：为既有看板增加 DSH 内的入口并按当前 runtime 描述定位。[Q01](../../plugins/chuspeeism--dashi-taskboard--integrations-deepseek-harness/INSIGHT.md#research-q01)

> **思考**：跳转、iframe 显示以及实际 launcher 运行是不同验证点。[Q02](../../plugins/chuspeeism--dashi-taskboard--integrations-deepseek-harness/INSIGHT.md#research-q02)

> **建议**：已有看板时嵌入能减少浏览器切换，若重启导致频繁失效则不成立。[Q03](../../plugins/chuspeeism--dashi-taskboard--integrations-deepseek-harness/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/chuspeeism--dashi-taskboard--integrations-deepseek-harness/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333729444-root"></a>

## [DSH Codex 模型适配器](../../plugins/yequ172672--dsh-codex-subscription/INSIGHT.md)

[![GitHub ★ 30](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=30&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/yequ172672/dsh-codex-subscription) [![npm 30d 1,613](https://img.shields.io/static/v1?label=npm+30d&message=1%2C613&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-llm-codex) [![最新发布 2026-11-08](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-08&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-llm-codex)

> **用途**：在 DSH 里安排工程任务并使用已获许可的 Codex 模型的使用者。

> **亮点**：将模型目录、运行时配置和响应流组织成 DSH 可使用的提供者，复用宿主任务组织。[Q01](../../plugins/yequ172672--dsh-codex-subscription/INSIGHT.md#research-q01)

> **思考**：共享登录的写回默认开启，跨进程、账户许可及产品兼容要单独核对，模型同名也可能接受不同请求参数。[Q01](../../plugins/yequ172672--dsh-codex-subscription/INSIGHT.md#research-q01) [Q02](../../plugins/yequ172672--dsh-codex-subscription/INSIGHT.md#research-q02)

> **建议**：在启动时仅呈现配置所有权、适配范围和写入策略，评估是否降低账户及路由误用。[Q03](../../plugins/yequ172672--dsh-codex-subscription/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/yequ172672--dsh-codex-subscription/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335737224-root"></a>

## [DSH Coding Subscription OAuth](../../plugins/lninghaha--dsh-coding-subscription-oauth/INSIGHT.md)

[![GitHub ★ 31](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=31&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/lninghaha/dsh-coding-subscription-oauth) [![npm 30d 3,173](https://img.shields.io/static/v1?label=npm+30d&message=3%2C173&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-coding-subscription-oauth) [![最新发布 2026-11-18](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-18&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-coding-subscription-oauth)

> **用途**：希望在同一 DSH 工作区继续使用经供应商授权的编程模型。

> **亮点**：[Q01](../../plugins/lninghaha--dsh-coding-subscription-oauth/INSIGHT.md#research-q01) 将模型入口接入 DSH，[Q02](../../plugins/lninghaha--dsh-coding-subscription-oauth/INSIGHT.md#research-q02) 维护能力配置及变更生命周期。

> **思考**：[Q03](../../plugins/lninghaha--dsh-coding-subscription-oauth/INSIGHT.md#research-q03) 能力开关和目录资格仍需要真实服务授权与账单回执佐证。

> **建议**：[Q04](../../plugins/lninghaha--dsh-coding-subscription-oauth/INSIGHT.md#research-q04) 提出对照配置修订、实际注册和服务回执，检验能否减少误判，尚未验证。

[查看完整分析](../../plugins/lninghaha--dsh-coding-subscription-oauth/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334089233-root"></a>

## [DSH Computer Use](../../plugins/zrui-c--dsh-computer-use/INSIGHT.md)

[![GitHub ★ 43](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=43&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ZRui-C/dsh-computer-use)

> **用途**：需要重复操作无专用 API 的界面的 DSH 用户，可让文本模型先定位控件再执行单步任务。[Q01](../../plugins/zrui-c--dsh-computer-use/INSIGHT.md#research-q01)

> **亮点**：复用浏览器与桌面语义，并统一模型面对的观察、引用和动作结果。[Q01](../../plugins/zrui-c--dsh-computer-use/INSIGHT.md#research-q01) [Q03](../../plugins/zrui-c--dsh-computer-use/INSIGHT.md#research-q03)

> **思考**：词法路径不是实际文件范围。无 PID 的桌面输入可能走全局 HID，异常也可能发生在动作发送之后。[Q02](../../plugins/zrui-c--dsh-computer-use/INSIGHT.md#research-q02) [Q03](../../plugins/zrui-c--dsh-computer-use/INSIGHT.md#research-q03)

> **建议**：检验强制指定桌面目标和分别记录发送、确认能否减少错窗及错误重试。若拒绝率抵消收益则放弃。[Q05](../../plugins/zrui-c--dsh-computer-use/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/zrui-c--dsh-computer-use/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1401334465-root"></a>

## [DSH Computer Use](../../plugins/copylee711--dsh-computer-use/INSIGHT.md)

[![GitHub ★ 52](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=52&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/copylee711/dsh-computer-use) [![npm 30d 11,040](https://img.shields.io/static/v1?label=npm+30d&message=11%2C040&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@copylee/dsh-computer-use) [![最新发布 2026-11-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@copylee/dsh-computer-use)

> **用途**：[Q01](../../plugins/copylee711--dsh-computer-use/INSIGHT.md#research-q01) 自有 Windows 桌面需重复核对可见界面。

> **亮点**：[Q01](../../plugins/copylee711--dsh-computer-use/INSIGHT.md#research-q01) 截图和具名控件进入同一会话，租约协调控制。

> **思考**：[Q02](../../plugins/copylee711--dsh-computer-use/INSIGHT.md#research-q02) 已执行动作、取消、应用许可与画面状态有何差别？

> **建议**：[Q03](../../plugins/copylee711--dsh-computer-use/INSIGHT.md#research-q03) 输入前确认目标并序列化能降低测试误操作。

[查看完整分析](../../plugins/copylee711--dsh-computer-use/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1336280167-root"></a>

## [DSH Computer Use Win](../../plugins/yu-tao-li--dsh-computer-use-win/INSIGHT.md)

[![GitHub ★ 1,078](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C078&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Yu-tao-Li/dsh-computer-use-win) [![npm 30d 45,460](https://img.shields.io/static/v1?label=npm+30d&message=45%2C460&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-computer-use-win) [![最新发布 2026-12-02](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-02&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-computer-use-win)

> **用途**：需要在 Windows 做重复界面验证的 DSH 用户，想从对话观察测试窗、操作可明确定位的控件，再回读实际结果。

> **亮点**：统一观察和有限操作的接线，能在同一会话管理不同本机测试目标。懒启动和局部视觉比对降低重复等待或观察的潜在负担。[Q01](../../plugins/yu-tao-li--dsh-computer-use-win/INSIGHT.md#research-q01) [Q03](../../plugins/yu-tao-li--dsh-computer-use-win/INSIGHT.md#research-q03)

> **思考**：无具体去向时可能使用已连接个人浏览器。发出动作、接管取消和实际业务交付不能合并判断，尤其在后台窗口及批量操作中。[Q01](../../plugins/yu-tao-li--dsh-computer-use-win/INSIGHT.md#research-q01) [Q02](../../plugins/yu-tao-li--dsh-computer-use-win/INSIGHT.md#research-q02) [Q04](../../plugins/yu-tao-li--dsh-computer-use-win/INSIGHT.md#research-q04)

> **建议**：若将本机目标标识、观察证据、回读和停止确认一起呈现，可降低错目标与盲重试。合成任务应对照人工流程验证。[Q05](../../plugins/yu-tao-li--dsh-computer-use-win/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/yu-tao-li--dsh-computer-use-win/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1411361485-root"></a>

## [DSH Connect Doubao](../../plugins/wahwayhale--dsh-connect-doubao/INSIGHT.md)

[![GitHub ★ 57](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=57&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Wahwayhale/dsh-connect-doubao) [![npm 30d 11,071](https://img.shields.io/static/v1?label=npm+30d&message=11%2C071&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-connect-doubao) [![最新发布 2026-12-02](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-02&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-connect-doubao)

> **用途**：DSH 用户希望在普通文字会话看见模型选择和用量信息。

> **亮点**：模型目录、设置与会话选择由研判过的 Host 和 Web 入口接入。[Q01](../../plugins/wahwayhale--dsh-connect-doubao/INSIGHT.md#research-q01)

> **思考**：外部授权失效、额度未知及 Web 缺失分开判断，实际条款和费用待确认。[Q02](../../plugins/wahwayhale--dsh-connect-doubao/INSIGHT.md#research-q02)

> **建议**：未验证假设：减少普通文字任务中查模型和额度的切换。[Q03](../../plugins/wahwayhale--dsh-connect-doubao/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/wahwayhale--dsh-connect-doubao/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1349635927-root"></a>

## [DSH Connect Trae](../../plugins/dingminhua--dsh-connect-trae/INSIGHT.md)

[![GitHub ★ 317](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=317&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/dingminhua/dsh-connect-trae) [![npm 30d 27,803](https://img.shields.io/static/v1?label=npm+30d&message=27%2C803&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-connect-trae) [![最新发布 2026-12-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-connect-trae)

> **用途**：已获 Trae 权限的开发者可在 DSH 选择自己可用的模型。[Q01](../../plugins/dingminhua--dsh-connect-trae/INSIGHT.md#research-q01)

> **亮点**：统一模型选择，并为无目标等拒绝给出可解释的状态。[Q01](../../plugins/dingminhua--dsh-connect-trae/INSIGHT.md#research-q01) [Q02](../../plugins/dingminhua--dsh-connect-trae/INSIGHT.md#research-q02)

> **思考**：目录说明、账号权限和实际账单需要独立核实。[Q03](../../plugins/dingminhua--dsh-connect-trae/INSIGHT.md#research-q03)

> **建议**：如果状态准确且所选模型明确，宿主接入应降低操作切换；反之保留原客户端。[Q04](../../plugins/dingminhua--dsh-connect-trae/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/dingminhua--dsh-connect-trae/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1337120763-root"></a>

## [DSH Continual Harness](../../plugins/jasen215--dsh-continual-harness/INSIGHT.md)

[![GitHub ★ 21](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=21&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/jasen215/dsh-continual-harness) [![npm 30d 1,768](https://img.shields.io/static/v1?label=npm+30d&message=1%2C768&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-continual-harness) [![最新发布 2026-10-08](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-08&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-continual-harness)

> **用途**：反复维护同一项目时，使用者希望将稳定经验与生效范围记录下来，避免每次重述。

> **亮点**：[Q01](../../plugins/jasen215--dsh-continual-harness/INSIGHT.md#research-q01) 将规则状态投影和去重接入宿主，[Q02](../../plugins/jasen215--dsh-continual-harness/INSIGHT.md#research-q02) 以版本、范围和历史记录组织由会话提出的改写。

> **思考**：[Q02](../../plugins/jasen215--dsh-continual-harness/INSIGHT.md#research-q02) 提交不能代表实际文件生效，[Q03](../../plugins/jasen215--dsh-continual-harness/INSIGHT.md#research-q03) 的模型评估也不能替代真实工具执行与人工验收。

> **建议**：[Q04](../../plugins/jasen215--dsh-continual-harness/INSIGHT.md#research-q04) 设想绑定状态、实际物化和回滚收据，检验能否加快失败诊断。

[查看完整分析](../../plugins/jasen215--dsh-continual-harness/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333068379-root"></a>

## [DSH Custom Tool](../../plugins/omdsh-dev--dsh-custom-tool/INSIGHT.md)

[![GitHub ★ 23](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=23&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/omdsh-dev/dsh-custom-tool)

> **用途**：[Q01](../../plugins/omdsh-dev--dsh-custom-tool/INSIGHT.md#research-q01) 将常用无副作用的小型函数复用。

> **亮点**：[Q01](../../plugins/omdsh-dev--dsh-custom-tool/INSIGHT.md#research-q01) 把普通函数作为可管的会话工具。

> **思考**：[Q02](../../plugins/omdsh-dev--dsh-custom-tool/INSIGHT.md#research-q02) 审批和持久化的实际范围如何验证？

> **建议**：[Q03](../../plugins/omdsh-dev--dsh-custom-tool/INSIGHT.md#research-q03) 小型函数复用可以减少人工切换。

[查看完整分析](../../plugins/omdsh-dev--dsh-custom-tool/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1411190520-root"></a>

## [DSH DeepSeek Chat](../../plugins/xingxingbk-git--dsh-deepseek-chat/INSIGHT.md)

[![GitHub ★ 44](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=44&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/xingxingbk-git/dsh-deepseek-chat) [![npm 30d 8,168](https://img.shields.io/static/v1?label=npm+30d&message=8%2C168&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-deepseek-chat) [![最新发布 2026-11-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-deepseek-chat)

> **用途**：需要反复在开发任务与自有 DeepSeek 网页对话间切换的桌面用户，通常另开浏览器再切回原面板。

> **亮点**：给有合法使用权的桌面用户增加两种模式之间的同窗口切换；用原 Harness 面板和独立浏览器作比较。[Q01](../../plugins/xingxingbk-git--dsh-deepseek-chat/INSIGHT.md#research-q01)

> **思考**：Typert 与 credentials 属 Host 依赖，Host 从 profile 上下文派生自己的作用域；旧账户依赖仅为迁移。[Q02](../../plugins/xingxingbk-git--dsh-deepseek-chat/INSIGHT.md#research-q02)

> **建议**：未验证假设：反复切换面板时，保持原 Harness 面板可降低找回上下文的耗时。[Q03](../../plugins/xingxingbk-git--dsh-deepseek-chat/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/xingxingbk-git--dsh-deepseek-chat/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1326394141-root"></a>

## [DSH Ego Browser](../../plugins/fisfzy--dsh-ego-browser/INSIGHT.md)

[![GitHub ★ 618](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=618&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/omdsh-dev/dsh-ego-browser) [![npm 30d 43,429](https://img.shields.io/static/v1?label=npm+30d&message=43%2C429&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ego-browser) [![最新发布 2026-11-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ego-browser)

> **用途**：在自有应用上重复排查页面变化、需要把操作结果留在 DSH 任务中的开发者。

> **亮点**：结构化快照和实时观察窗把页面变化与工具调用保留在同一任务。本版为状态文件缺失时的观察窗恢复补上端点发现，并修正每会话空间开启时的工具提示。[Q01](../../plugins/fisfzy--dsh-ego-browser/INSIGHT.md#research-q01) [Q02](../../plugins/fisfzy--dsh-ego-browser/INSIGHT.md#research-q02) [Q04](../../plugins/fisfzy--dsh-ego-browser/INSIGHT.md#research-q04)

> **思考**：端点探测成功只说明观察窗可能接回浏览器，关闭结果还要核对进程和锁。显式指定共享空间与旧式认证均需在所用环境单独核查。[Q02](../../plugins/fisfzy--dsh-ego-browser/INSIGHT.md#research-q02) [Q03](../../plugins/fisfzy--dsh-ego-browser/INSIGHT.md#research-q03) [Q04](../../plugins/fisfzy--dsh-ego-browser/INSIGHT.md#research-q04) [Q05](../../plugins/fisfzy--dsh-ego-browser/INSIGHT.md#research-q05)

> **建议**：将操作回执绑定到会话空间、快照代次和终态身份，有望降低重复页面操作和误选。用两条自有测试页对照人工流程和工具流程，确认真实标签归属、合格结果及恢复总投入。[Q01](../../plugins/fisfzy--dsh-ego-browser/INSIGHT.md#research-q01) [Q04](../../plugins/fisfzy--dsh-ego-browser/INSIGHT.md#research-q04) [Q06](../../plugins/fisfzy--dsh-ego-browser/INSIGHT.md#research-q06)

[查看完整分析](../../plugins/fisfzy--dsh-ego-browser/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1353296006-root"></a>

## [DSH Engram](../../plugins/kenz1117--dsh-engram/INSIGHT.md)

[![GitHub ★ 82](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=82&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/kenz1117/dsh-engram) [![npm 30d 14,532](https://img.shields.io/static/v1?label=npm+30d&message=14%2C532&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@kenz1117/dsh-engram) [![最新发布 2026-11-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@kenz1117/dsh-engram)

> **用途**：开发者在多个工作区间反复切换，想找项目过去的测试约定和例外。

> **亮点**：将可持久项目记忆与可检查的检索引用放在 DSH 工作流内，见 [Q01](../../plugins/kenz1117--dsh-engram/INSIGHT.md#research-q01)、[Q03](../../plugins/kenz1117--dsh-engram/INSIGHT.md#research-q03)。

> **思考**：证据校验主要检查引用归属及状态；固定补丁显式开启 light 摄取，同时存在模型处理和项目／用户落库选择，见 [Q02](../../plugins/kenz1117--dsh-engram/INSIGHT.md#research-q02)、[Q03](../../plugins/kenz1117--dsh-engram/INSIGHT.md#research-q03)。

> **建议**：用矛盾与过时的非敏条目对比人工说明和插件引用的正确性，见 [Q05](../../plugins/kenz1117--dsh-engram/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/kenz1117--dsh-engram/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333846315-root"></a>

## [DSH File Review](../../plugins/left0ver--dsh-file-review/INSIGHT.md)

[![GitHub ★ 43](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=43&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/left0ver/dsh-file-review) [![npm 30d 5,026](https://img.shields.io/static/v1?label=npm+30d&message=5%2C026&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-file-review) [![最新发布 2026-11-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-file-review)

> **用途**：用户核对刚由 Agent 改动的一行文本，希望在同一会话明确指出修订要求。

> **亮点**：[Q01](../../plugins/left0ver--dsh-file-review/INSIGHT.md#research-q01) 将可捕获的本轮工具改动投到审查面板。[Q02](../../plugins/left0ver--dsh-file-review/INSIGHT.md#research-q02) 将批注及对应 diff 序列化进原生会话消息。

> **思考**：[Q03](../../plugins/left0ver--dsh-file-review/INSIGHT.md#research-q03) 撤销按文件独立匹配和写入，可能部分成功；维护期与重读无法覆盖所有外部并发。

> **建议**：[Q04](../../plugins/left0ver--dsh-file-review/INSIGHT.md#research-q04) 行级反馈携带轮次和引用或能减少手工定位错误，需要同一 diff 的手工对照。

[查看完整分析](../../plugins/left0ver--dsh-file-review/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1381931473-root"></a>

## [DSH Flash Presets](../../plugins/larrye135--dsh-flash-presets/INSIGHT.md)

[![GitHub ★ 252](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=252&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/LarryE135/dsh-flash-presets) [![npm 30d 9,315](https://img.shields.io/static/v1?label=npm+30d&message=9%2C315&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-flash-presets) [![最新发布 2026-11-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-flash-presets)

> **用途**：维护同一类可独立验收的 Flash 工程任务时，团队希望在产物标准固定的前提下减少过长的工具输出和流程交接。[Q01](../../plugins/larrye135--dsh-flash-presets/INSIGHT.md#research-q01)

> **亮点**：在同一发行物里同时交付两种提示约束力度、工具输出裁切与运行时组合，并给旧行覆盖及加载状态提供兼容诊断。[Q01](../../plugins/larrye135--dsh-flash-presets/INSIGHT.md#research-q01) [Q02](../../plugins/larrye135--dsh-flash-presets/INSIGHT.md#research-q02)

> **思考**：预设级裁切与 profile 级改动同时生效，只换预设无法分离变量；原生诊断的中段信息有可能被裁掉。跨平台作者结果也无法单独归因到预设。[Q01](../../plugins/larrye135--dsh-flash-presets/INSIGHT.md#research-q01) [Q02](../../plugins/larrye135--dsh-flash-presets/INSIGHT.md#research-q02)

> **建议**：以独立 profile 拆分提示约束、裁切和运行时后，或能找出用量下降且无明显返工增加的组合；如果合格结果变少或补查变多，则推翻。[Q04](../../plugins/larrye135--dsh-flash-presets/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/larrye135--dsh-flash-presets/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334330745-root"></a>

## [DSH Flowglass](../../plugins/iwctwbh--dsh-flowglass/INSIGHT.md)

[![GitHub ★ 24](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=24&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Iwctwbh/dsh-flowglass) [![npm 30d 2,340](https://img.shields.io/static/v1?label=npm+30d&message=2%2C340&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-flowglass) [![最新发布 2026-11-16](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-16&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-flowglass)

> **用途**：[Q01](../../plugins/iwctwbh--dsh-flowglass/INSIGHT.md#research-q01) 查找长会话工具失败和多个分支的结果。

> **亮点**：[Q01](../../plugins/iwctwbh--dsh-flowglass/INSIGHT.md#research-q01) 会话内复盘、并发回执和草稿对照。

> **思考**：[Q02](../../plugins/iwctwbh--dsh-flowglass/INSIGHT.md#research-q02) 回放、导出和执行中的状态是否会混淆？

> **建议**：[Q03](../../plugins/iwctwbh--dsh-flowglass/INSIGHT.md#research-q03) 可减少比对并发结论的上下文切换。

[查看完整分析](../../plugins/iwctwbh--dsh-flowglass/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1330188742-root"></a>

## [DSH Focus Chat](../../plugins/dingyi222666--dsh-focus-chat/INSIGHT.md)

[![GitHub ★ 20](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=20&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/dingyi222666/dsh-focus-chat) [![npm 30d 283](https://img.shields.io/static/v1?label=npm+30d&message=283&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@dingyi222666/dsh-focus-chat) [![最新发布 2026-09-11](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-11&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@dingyi222666/dsh-focus-chat)

> **用途**：DSH Web 用户需要先读答复，再从一轮密集执行中定位一个调用及其结果。[Q01](../../plugins/dingyi222666--dsh-focus-chat/INSIGHT.md#research-q01)

> **亮点**：独立标签将相邻工具动作折成摘要，按类别统计并保留展开发生顺序和轨迹定位。[Q01](../../plugins/dingyi222666--dsh-focus-chat/INSIGHT.md#research-q01)

> **思考**：远端折叠和第三方卡片有明确呈现边界。插件已由作者宣布归档，普通折叠已有原生替代线索，持续兼容由用户承担。[Q02](../../plugins/dingyi222666--dsh-focus-chat/INSIGHT.md#research-q02) [Q03](../../plugins/dingyi222666--dsh-focus-chat/INSIGHT.md#research-q03)

> **建议**：未验证设想是在原生折叠行稳定标记出现异常的调用，并用同一任务比较错过异常的比率与回查时间。[Q03](../../plugins/dingyi222666--dsh-focus-chat/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/dingyi222666--dsh-focus-chat/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335024457-root"></a>

## [DSH for VS Code](../../plugins/fengze233--dsh-vscode/INSIGHT.md)

[![GitHub ★ 47](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=47&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Fengze233/dsh-vscode)

> **用途**：[Q01](../../plugins/fengze233--dsh-vscode/INSIGHT.md#research-q01) 频繁往返 DSH Web 和 VS Code 的开发者可把会话放在编辑器旁，基线是在独立浏览器使用。

> **亮点**：[Q01](../../plugins/fengze233--dsh-vscode/INSIGHT.md#research-q01) 与 [Q02](../../plugins/fengze233--dsh-vscode/INSIGHT.md#research-q02) 让 DSH Web 的启动与认证进入编辑器，并接原生文件和剪贴板动作。体验与时间收益未实测。

> **思考**：[Q03](../../plugins/fengze233--dsh-vscode/INSIGHT.md#research-q03) 代办认证的环回端口、可信 iframe 和可写 cwd 构成实际权限边界。[Q04](../../plugins/fengze233--dsh-vscode/INSIGHT.md#research-q04) 的自动桥接会改宿主配置和目录。

> **建议**：[Q05](../../plugins/fengze233--dsh-vscode/INSIGHT.md#research-q05) 假设脱敏的阶段回执可降低误重启与恢复用时。以已有分散的启动、认证和桥接状态作对照。

[查看完整分析](../../plugins/fengze233--dsh-vscode/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1343674616-root"></a>

## [DSH Git Bash Shell](../../plugins/kannakuron--dsh-gitbash-shell/INSIGHT.md)

[![GitHub ★ 45](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=45&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/KannaKuron/dsh-gitbash-shell) [![npm 30d 13,622](https://img.shields.io/static/v1?label=npm+30d&message=13%2C622&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-gitbash-shell) [![最新发布 2026-11-10](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-10&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-gitbash-shell)

> **用途**：在 Windows DSH 复用团队 Bash 命令的开发者需要减少解释器和路径切换。[Q01](../../plugins/kannakuron--dsh-gitbash-shell/INSIGHT.md#research-q01)

> **亮点**：将 Git for Windows、宿主会话工具和任务生命周期连接，并为路径方言及原生 argv 增加显式边界。[Q01](../../plugins/kannakuron--dsh-gitbash-shell/INSIGHT.md#research-q01) [Q03](../../plugins/kannakuron--dsh-gitbash-shell/INSIGHT.md#research-q03)

> **思考**：默认 Windows 受限调用拒绝启动。关闭实验门禁可恢复标注无约束的兼容行为，无法满足依赖强制写隔离的任务。[Q02](../../plugins/kannakuron--dsh-gitbash-shell/INSIGHT.md#research-q02)

> **建议**：检验结果旁的解释器、路径与门禁提示能否减少错误工具选择，在受限哨兵出现变更时立即推翻。[Q05](../../plugins/kannakuron--dsh-gitbash-shell/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/kannakuron--dsh-gitbash-shell/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1331636953-packages-dsh-git-graph"></a>

## [DSH Git Graph](../../plugins/zhu1090093659--dsh-web--packages-dsh-git-graph/INSIGHT.md)

[![GitHub ★ 9,896](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=9%2C896&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zhu1090093659/dsh-web) [![npm 30d 104,603](https://img.shields.io/static/v1?label=npm+30d&message=104%2C603&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-client-ui-git-graph) [![最新发布 2026-10-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-client-ui-git-graph)

> **用途**：[Q01](../../plugins/zhu1090093659--dsh-web--packages-dsh-git-graph/INSIGHT.md#research-q01) 面向需要在 DSH 工作区查看分支及历史的 Git 用户；合格操作需要保留工作并确认磁盘状态。

> **亮点**：[Q02](../../plugins/zhu1090093659--dsh-web--packages-dsh-git-graph/INSIGHT.md#research-q02) 把 Git 状态和分支操作接入 DSH 界面，并对工作区和分支执行前置检查；仓库数据与 Git 语义仍由上游决定。

> **思考**：[Q03](../../plugins/zhu1090093659--dsh-web--packages-dsh-git-graph/INSIGHT.md#research-q03) 显示部分守卫判断未检查探测退出码，分支删除结果也未核；界面成功不能代替回读实际仓库。

> **建议**：[Q04](../../plugins/zhu1090093659--dsh-web--packages-dsh-git-graph/INSIGHT.md#research-q04) 假设展示受影响会话并在操作后回读状态可减少错目标和伪成功，须以隔离仓库比较错误和时间，尚未验证。

[查看完整分析](../../plugins/zhu1090093659--dsh-web--packages-dsh-git-graph/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335248751-packages-dsh-git-graph"></a>

## [DSH Git Graph](../../plugins/damonkoy--dsh-web-ui--packages-dsh-git-graph/INSIGHT.md)

[![GitHub ★ 31](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=31&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/DamonKoy/dsh-web-ui) [![npm 30d 98,719](https://img.shields.io/static/v1?label=npm+30d&message=98%2C719&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-client-ui-git-graph) [![最新发布 2026-11-02](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-02&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-client-ui-git-graph)

> **用途**：适合在同一 DSH Web 工作区频繁核对 Git 分支的开发者，见 [Q01](../../plugins/damonkoy--dsh-web-ui--packages-dsh-git-graph/INSIGHT.md#research-q01)。

> **亮点**：把当前分支和提交图加入会话边的上下文，支持由用户控制的工作区切换，见 [Q01](../../plugins/damonkoy--dsh-web-ui--packages-dsh-git-graph/INSIGHT.md#research-q01)。

> **思考**：操作作用于共享 checkout，其他会话及未提交改动需核对，见 [Q02](../../plugins/damonkoy--dsh-web-ui--packages-dsh-git-graph/INSIGHT.md#research-q02)。

> **建议**：在切换前列出共享同一 checkout 的活动会话，测试能否减少误切，见 [Q03](../../plugins/damonkoy--dsh-web-ui--packages-dsh-git-graph/INSIGHT.md#research-q03)。

[查看完整分析](../../plugins/damonkoy--dsh-web-ui--packages-dsh-git-graph/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1385903666-root"></a>

## [DSH Git Panel](../../plugins/xbzbing--dsh-git-panel/INSIGHT.md)

[![GitHub ★ 65](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=65&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/xbzbing/dsh-git-panel) [![npm 30d 9,775](https://img.shields.io/static/v1?label=npm+30d&message=9%2C775&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@xbzbing/dsh-git-panel) [![最新发布 2026-11-30](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-30&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@xbzbing/dsh-git-panel)

> **用途**：想在 DSH 会话旁审阅 Git 变化的维护者

> **亮点**：在 DSH 审阅仓库变化与操作回执。 [Q01](../../plugins/xbzbing--dsh-git-panel/INSIGHT.md#research-q01)

> **思考**：确认计数可能和实际状态不同。[Q02](../../plugins/xbzbing--dsh-git-panel/INSIGHT.md#research-q02)

> **建议**：登记原件和前后工作区差异，评估快照假设。[Q03](../../plugins/xbzbing--dsh-git-panel/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/xbzbing--dsh-git-panel/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334876142-root"></a>

## [DSH Git Worktree 会话目标](../../plugins/wloops--dsh-git-worktree/INSIGHT.md)

[![GitHub ★ 23](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=23&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/wloops/dsh-git-worktree) [![npm 30d 3,715](https://img.shields.io/static/v1?label=npm+30d&message=3%2C715&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-git-worktree) [![最新发布 2026-11-20](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-20&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-git-worktree)

> **用途**：需要核会话对应 Git 目标的维护者

> **亮点**：为 DSH 会话提供独立 Git 目标状态和审阅连接。 [Q01](../../plugins/wloops--dsh-git-worktree/INSIGHT.md#research-q01)

> **思考**：仅移除定时器不能证明自动清理已完成。[Q02](../../plugins/wloops--dsh-git-worktree/INSIGHT.md#research-q02)

> **建议**：记录启停前后目标、磁盘及会话回执。[Q03](../../plugins/wloops--dsh-git-worktree/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/wloops--dsh-git-worktree/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1342087639-dsh-graph-host"></a>

## [DSH Graph Host](../../plugins/miuzel--dsh-graph--dsh-graph-host/INSIGHT.md)

[![GitHub ★ 28](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=28&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/miuzel/dsh-graph) [![npm 30d 3,147](https://img.shields.io/static/v1?label=npm+30d&message=3%2C147&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-graph) [![最新发布 2026-11-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-graph)

> **用途**：多个角色协作时需要让验收项、执行状态和主管判断在同一工作区可见。

> **亮点**：[Q01](../../plugins/miuzel--dsh-graph--dsh-graph-host/INSIGHT.md#research-q01) 对需要可追踪验收的多会话任务，宿主注册主管指南和目标图工具，实际工具调用转给各自的执行实现。 状态对照与人工文档的基线不变：判断是否少查一次会话，且验收制品仍能回读。不能依据任务数或工具数量推断节时。

> **思考**：[Q02](../../plugins/miuzel--dsh-graph--dsh-graph-host/INSIGHT.md#research-q02) 尚无实际分发字节、相同宿主兼容或设置迁移成本。 [Q03](../../plugins/miuzel--dsh-graph--dsh-graph-host/INSIGHT.md#research-q03) 当状态不明时，原入口及实际事件需独立回查。

> **建议**：[Q03](../../plugins/miuzel--dsh-graph--dsh-graph-host/INSIGHT.md#research-q03) 在界面同时展示提交修订、主管与工作区和返回状态，可降低超时后二次推进。用两份旧快照和一次正常暂停做对照：记录实际 revision、事件数及主管切换后的请求结局；若仍能误推进，或增加核对时间而未减少冲突，保留手工验收及原会话。

[查看完整分析](../../plugins/miuzel--dsh-graph--dsh-graph-host/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1285824983-integrations-dsh"></a>

## [DSH Graphlint](../../plugins/angeloszou--graphlint--integrations-dsh/INSIGHT.md)

[![GitHub ★ 7](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=7&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/AngelosZou/graphlint) [![npm 30d 1,244](https://img.shields.io/static/v1?label=npm+30d&message=1%2C244&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-graphlint) [![最新发布 2026-10-11](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-11&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-graphlint)

> **用途**：适合AI生成代码后需要筛选死代码、未用导入和不可达组件的开发者。合格交付是经测试与人工核对的清理补丁，而不是告警清单本身。简单替代为终端graphlint query加人工复制结果；插件让Agent直接查图、重建索引和调整入口规则。不能根据告警自动删除框架回调或动态注册代码。

> **亮点**：把graphlint CLI查询、建索引和入口规则配置接到DSH模型工具，增量在结果契约与后台任务接线。[Q03](../../plugins/angeloszou--graphlint--integrations-dsh/INSIGHT.md#research-q03)

> **思考**：静态图告警依赖入口建模，且PATH优先CLI未绑定版本；可解析告警不足以支持自动删除。[Q04](../../plugins/angeloszou--graphlint--integrations-dsh/INSIGHT.md#research-q04)

> **建议**：未验证假设是每个删除候选附带“入口假设、CLI版本、关联测试及反例”证据卡，人工确认后再清理，可降低动态引用误删而保留检索便利。推导自入口建模限制和可调规则工具。最小验证用静态函数与动态回调混合仓库，对比单看告警、证据卡和普通终端三组，计量错误删除、合格补丁率与总时间；若误删不降或复核负担超过收益，则否定该方案。 [Q08](../../plugins/angeloszou--graphlint--integrations-dsh/INSIGHT.md#research-q08)

[查看完整分析](../../plugins/angeloszou--graphlint--integrations-dsh/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1414577411-root"></a>

## [DSH Harness Switch](../../plugins/alycestocking--dsh-harness-switch/INSIGHT.md)

[![npm 30d 39](https://img.shields.io/static/v1?label=npm+30d&message=39&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-harness-switch) [![最新发布 2026-10-14](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-14&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-harness-switch)

> **用途**：希望保留DSH原生会话入口并使用Kimi执行核心、需要在模型间继续工作的开发者。

> **亮点**：相对提示词替换，已实现增量是完整执行核心与DSH原生入口的桥接，以及显式审批/会话映射；核心能力归固定上游Kimi，不计为插件原创。[Q01](../../plugins/alycestocking--dsh-harness-switch/INSIGHT.md#research-q01) [Q02](../../plugins/alycestocking--dsh-harness-switch/INSIGHT.md#research-q02)

> **思考**：“同一会话”不等于两边状态无损一致。pending避免未知结果重复执行，但用户承担多存储备份与人工恢复，外层token统计也不完整；这些限制直接约束持续采用。[Q03](../../plugins/alycestocking--dsh-harness-switch/INSIGHT.md#research-q03)

> **建议**：未验证假设是跨harness交接回执能显式暴露历史、图片、压缩、计费与未确认副作用范围，减少误继续；以故障注入后的遗漏识别与实际重复执行次数对照验证。[Q04](../../plugins/alycestocking--dsh-harness-switch/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/alycestocking--dsh-harness-switch/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335986016-root"></a>

## [DSH Headroom](../../plugins/giter00--dsh-headroom/INSIGHT.md)

[![GitHub ★ 19](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=19&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/giter00/dsh-headroom)

> **用途**：日志和搜索结果占据大量上下文时，使用者希望减少传入模型的文本，同时保留用于复核的原文。

> **亮点**：[Q01](../../plugins/giter00--dsh-headroom/INSIGHT.md#research-q01) 把按类型压缩嵌入宿主统一接口，[Q02](../../plugins/giter00--dsh-headroom/INSIGHT.md#research-q02) 用原文标识让模型按需拿回文本。

> **思考**：[Q02](../../plugins/giter00--dsh-headroom/INSIGHT.md#research-q02) 的所谓可逆取决于本地缓存存活、容量和读取授权，[Q03](../../plugins/giter00--dsh-headroom/INSIGHT.md#research-q03) 的字符统计无法说明真实净节省。

> **建议**：[Q04](../../plugins/giter00--dsh-headroom/INSIGHT.md#research-q04) 设想为不同工具安排不同的可恢复条件和保留时限，并观察是否减少长期任务恢复失败。

[查看完整分析](../../plugins/giter00--dsh-headroom/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1336020747-root"></a>

## [DSH Hub](../../plugins/dsh-hub-managers--dsh-hub-plugin/INSIGHT.md)

[![GitHub ★ 19](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=19&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/dsh-hub-managers/dsh-hub-plugin) [![npm 30d 628](https://img.shields.io/static/v1?label=npm+30d&message=628&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@dsh-hub-managers/dsh-hub) [![最新发布 2026-11-12](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-12&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@dsh-hub-managers/dsh-hub)

> **用途**：正在使用 DSH 任务的用户希望就地检索社区插件并转交同一个执行环境。

> **亮点**：[Q01](../../plugins/dsh-hub-managers--dsh-hub-plugin/INSIGHT.md#research-q01) 与 [Q02](../../plugins/dsh-hub-managers--dsh-hub-plugin/INSIGHT.md#research-q02) 将浏览和宿主请求排队连接在同一个设置页。

> **思考**：[Q02](../../plugins/dsh-hub-managers--dsh-hub-plugin/INSIGHT.md#research-q02) 发送提示只是交接状态，安装计划来源、许可、实际加载和回执继续由独立宿主任务处理。

> **建议**：[Q04](../../plugins/dsh-hub-managers--dsh-hub-plugin/INSIGHT.md#research-q04) 设想在提交前可读目标会话和固定候选，减少误投和状态误读。

[查看完整分析](../../plugins/dsh-hub-managers--dsh-hub-plugin/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1369193804-root"></a>

## [DSH IDE Git](../../plugins/kannakuron--dsh-ide-git/INSIGHT.md)

[![GitHub ★ 41](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=41&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/KannaKuron/dsh-ide-git) [![npm 30d 12,551](https://img.shields.io/static/v1?label=npm+30d&message=12%2C551&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ide-git) [![最新发布 2026-11-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ide-git)

> **用途**：高频在会话与 Git 之间切换的开发者，可在保留终端基线的同时先比对多仓概览。

> **亮点**：[Q01](../../plugins/kannakuron--dsh-ide-git/INSIGHT.md#research-q01) 和 [Q02](../../plugins/kannakuron--dsh-ide-git/INSIGHT.md#research-q02) 说明侧栏如何就地读多个仓库，以及概览只取所需状态。

> **思考**：[Q03](../../plugins/kannakuron--dsh-ide-git/INSIGHT.md#research-q03) 的仓库级调度无法约束外部操作。配对或宿主访问边界、推送结果和实际撤销都须单查。

> **建议**：[Q04](../../plugins/kannakuron--dsh-ide-git/INSIGHT.md#research-q04) 的未验证设想是展示实际仓库与快照，写入前再次校对，减少操作间状态走偏。

[查看完整分析](../../plugins/kannakuron--dsh-ide-git/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1429103083-root"></a>

## [DSH Integration Settings](../../plugins/2384418321--dsh-integration-settings/INSIGHT.md)



> **用途**：本地 DSH 管理员可在设置页导入 MCP 定义并维护网关模型与思考档位；合格结果是正确 profile 的配置经审阅、重启及代表任务验收。[Q01](../../plugins/2384418321--dsh-integration-settings/INSIGHT.md#research-q01) 说明它是设置插件，不提供推理服务。

> **亮点**：它把 MCP JSON 正规化与逐条容错、网关广告到模型配置的转换、差异确认及单文件备份组合成可视设置流程，适合已有多项配置维护任务的本地管理员。相对手改，实际新增的是可审阅的中间结果与集中入口；单文件 rename、YAML 库和宿主槽位是已有机制，不能算分叉原创。收益成立仍需正确 profile、可信广告和重启后任务验收，偶发维护可能用手改更省事。[Q01](../../plugins/2384418321--dsh-integration-settings/INSIGHT.md#research-q01)、[Q02](../../plugins/2384418321--dsh-integration-settings/INSIGHT.md#research-q02)、[Q03](../../plugins/2384418321--dsh-integration-settings/INSIGHT.md#research-q03)。

> **思考**：最强支持是模型同步会重探、拒绝空清单，并让客户端把目标摘要带到确认；但这仍不能证明“网关真正支持”或预览后原配置未变。摘要可省略且不绑定原文件，非空少报可触发删除，同 ID 元数据或档位值更新又可能被 changed 判据跳过；MCP、凭据及调度也没有跨文件共同恢复点。因而应把它当作有人工验收的配置助手，不能当无监督的能力真相源；当前来源与分发状态另有缺口。[Q02](../../plugins/2384418321--dsh-integration-settings/INSIGHT.md#research-q02) 至 [Q05](../../plugins/2384418321--dsh-integration-settings/INSIGHT.md#research-q05)。

> **建议**：未验证方向一是在预览中绑定原文件摘要、目标 profile 与差异，应用前拒绝外部修改，比较它是否比手改加清单或小补丁减少覆盖。方向二是把非空少报的删除改成待验收，并显示跨文件完成阶段和恢复点，比较它是否比现有三份备份减少误删与恢复时间。它们来自当前目标摘要、删除集合和分步写入的边界，不计入插件已有创新；若简单清单同样有效，或确认和账本增加的负担更大，就应放弃。[Q06](../../plugins/2384418321--dsh-integration-settings/INSIGHT.md#research-q06) 完整说明推导、对照与否定条件。

[查看完整分析](../../plugins/2384418321--dsh-integration-settings/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1339882322-root"></a>

## [DSH iOS](../../plugins/zseven-w--dsh-ios/INSIGHT.md)

[![GitHub ★ 349](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=349&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ZSeven-W/dsh-ios) [![npm 30d 1,695](https://img.shields.io/static/v1?label=npm+30d&message=1%2C695&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@zseven-w/dsh-ios) [![最新发布 2026-09-14](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-14&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@zseven-w/dsh-ios)

> **用途**：iOS开发者在Agent会话里构建/观察/操作自有测试App，用户可看和接管；非iPhone上的DSH客户端，见 [Q01](../../plugins/zseven-w--dsh-ios/INSIGHT.md#research-q01)。

> **亮点**：设备开发/观看链与fresh树+可比较计数验证，入口有MAC期限与loopback来源围栏，见 [Q01](../../plugins/zseven-w--dsh-ios/INSIGHT.md#research-q01) 与 [Q02](../../plugins/zseven-w--dsh-ios/INSIGHT.md#research-q02)。

> **思考**：局部标签计数非业务成功，真机输入/构建有副作用且runner不因关面板停，未实测兼容/拒绝/恢复，见 [Q02](../../plugins/zseven-w--dsh-ios/INSIGHT.md#research-q02) 与 [Q03](../../plugins/zseven-w--dsh-ios/INSIGHT.md#research-q03)。

> **建议**：设备/目标/构建身份与业务断言绑定，显示不确定执行并测误报/恢复成本，未实现，见 [Q03](../../plugins/zseven-w--dsh-ios/INSIGHT.md#research-q03)。

[查看完整分析](../../plugins/zseven-w--dsh-ios/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1340294768-root"></a>

## [DSH Kanban](../../plugins/alpacachen--dsh-kanban/INSIGHT.md)

[![GitHub ★ 26](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=26&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/alpacachen/dsh-kanban) [![npm 30d 4,700](https://img.shields.io/static/v1?label=npm+30d&message=4%2C700&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@alpacachen/dsh-kanban) [![最新发布 2026-11-19](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-19&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@alpacachen/dsh-kanban)

> **用途**：负责安排阶段任务的 DSH 团队可以通过看板跟踪工作，把需要重复执行的步骤交给宿主工作流。固定补丁同时插入看板与工作流两个入口。工作流加载协议和宿主执行能力，打开 profile 所属的 SQLite，接上持久会话、附件及真实工作区，然后挂审阅 API、管理工具与调度。与手工发两次提示再贴结果相比，增量主要是同一任务内的阶段身份与结果衔接。看到卡片不意味着已派出会话，须回读阶段身份和独立结果。

> **亮点**：[Q02](../../plugins/alpacachen--dsh-kanban/INSIGHT.md#research-q02) 原模型输出与持久产物用摘要关联，且保存重试与模型运行分开。

> **思考**：[Q03](../../plugins/alpacachen--dsh-kanban/INSIGHT.md#research-q03) 存储可读性和用户批准仍不能核实内容正确，也不意味着其他部署权限匹配。

> **建议**：[Q04](../../plugins/alpacachen--dsh-kanban/INSIGHT.md#research-q04) 联合展示成果摘要、实际尝试和用户决定可能减少交接误判。

[查看完整分析](../../plugins/alpacachen--dsh-kanban/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1430878890-root"></a>

## [DSH Leader Agent](../../plugins/fengshenx--dsh-leader-agent/INSIGHT.md)

[![GitHub ★ 40](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=40&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/fengshenx/dsh-leader-agent) [![npm 30d 3,275](https://img.shields.io/static/v1?label=npm+30d&message=3%2C275&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-leader-agent) [![最新发布 2026-12-04](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-04&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-leader-agent)

> **用途**：需要并行核对多份文档且想按项目保存归属与证据的 DSH 维护者。[Q01](../../plugins/fengshenx--dsh-leader-agent/INSIGHT.md#research-q01)

> **亮点**：将项目和任务身份同持久 worker 及回报绑定，减少人工辨认这次对话究竟在处理哪件事。[Q01](../../plugins/fengshenx--dsh-leader-agent/INSIGHT.md#research-q01) [Q02](../../plugins/fengshenx--dsh-leader-agent/INSIGHT.md#research-q02)

> **思考**：冷恢复会话、恢复角色和未结算任务是三个不同概念。权限继承只发生一次，现场卡死要用户进 worker 会话处理。[Q02](../../plugins/fengshenx--dsh-leader-agent/INSIGHT.md#research-q02) [Q03](../../plugins/fengshenx--dsh-leader-agent/INSIGHT.md#research-q03)

> **建议**：待验证：让任务卡显示最后一次已持久化回报和人工接回入口，可能减少误判；同任务对照不减少漏报或人工负担就不采用。[Q03](../../plugins/fengshenx--dsh-leader-agent/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/fengshenx--dsh-leader-agent/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1422364992-root"></a>

## [DSH Lighthouse](../../plugins/7gzgn--dsh-lighthouse/INSIGHT.md)

[![npm 30d 839](https://img.shields.io/static/v1?label=npm+30d&message=839&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-lighthouse) [![最新发布 2026-11-04](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-04&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-lighthouse)

> **用途**：维护多个作品的开发者可以按显式名册集中查看版本、仓库和市场状态。

> **亮点**：[Q01](../../plugins/7gzgn--dsh-lighthouse/INSIGHT.md#research-q01) 的显式名册与 [Q02](../../plugins/7gzgn--dsh-lighthouse/INSIGHT.md#research-q02) 的多源聚合减少来回切换的组织步骤；结果仍需对照来源。

> **思考**：[Q03](../../plugins/7gzgn--dsh-lighthouse/INSIGHT.md#research-q03) 的单页标题匹配与失败空数组可能误导 PR 状态；[Q04](../../plugins/7gzgn--dsh-lighthouse/INSIGHT.md#research-q04) 的无来源头放行及本地直接写入需要按部署边界核查。

> **建议**：[Q06](../../plugins/7gzgn--dsh-lighthouse/INSIGHT.md#research-q06) 提出稳定 PR 身份、受控快照、预算及原子写入的未验证方案；若隔离对照不能降低误认和恢复风险则否定。

[查看完整分析](../../plugins/7gzgn--dsh-lighthouse/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335248751-packages-dsh-live-stats"></a>

## [DSH Live Stats](../../plugins/damonkoy--dsh-web-ui--packages-dsh-live-stats/INSIGHT.md)

[![GitHub ★ 31](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=31&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/DamonKoy/dsh-web-ui) [![npm 30d 632](https://img.shields.io/static/v1?label=npm+30d&message=632&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-live-stats) [![最新发布 2026-08-17](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-17&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-live-stats)

> **用途**：适合需要在长生成过程区别已有输出与最终用量的 DSH Web 用户，见 [Q01](../../plugins/damonkoy--dsh-web-ui--packages-dsh-live-stats/INSIGHT.md#research-q01)。

> **亮点**：把未结束的粗估及输出速率接进当前 DSH 会话，且保留实际用量优先规则，见 [Q02](../../plugins/damonkoy--dsh-web-ui--packages-dsh-live-stats/INSIGHT.md#research-q02)。

> **思考**：旧速率也可显示为当前一行，且不含首 token 等待。估计不适合当成本凭据，见 [Q02](../../plugins/damonkoy--dsh-web-ui--packages-dsh-live-stats/INSIGHT.md#research-q02)。

> **建议**：标记上一段速率并展示首 token 等待，测量用户是否更少误判卡住，见 [Q03](../../plugins/damonkoy--dsh-web-ui--packages-dsh-live-stats/INSIGHT.md#research-q03)。

[查看完整分析](../../plugins/damonkoy--dsh-web-ui--packages-dsh-live-stats/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1336545880-root"></a>

## [DSH Local AI](../../plugins/perrylink--dsh-local-ai/INSIGHT.md)

[![GitHub ★ 28](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=28&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/PerryLink/dsh-local-ai) [![npm 30d 7,171](https://img.shields.io/static/v1?label=npm+30d&message=7%2C171&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-local-ai) [![最新发布 2026-11-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-local-ai)

> **用途**：需要在 DSH 用本机模型处理可公开的简单编码任务。

> **亮点**：[Q01](../../plugins/perrylink--dsh-local-ai/INSIGHT.md#research-q01) 将本机服务和宿主会话模型连在一起。

> **思考**：[Q02](../../plugins/perrylink--dsh-local-ai/INSIGHT.md#research-q02) 本机候选的早期失败可能回原云路径，因此需要验证实际出口。

> **建议**：[Q03](../../plugins/perrylink--dsh-local-ai/INSIGHT.md#research-q03) 让实际出口和回退原因共同可见，待检验是否减少误判。

[查看完整分析](../../plugins/perrylink--dsh-local-ai/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1452070941-root"></a>

## [DSH Locus Bridge](../../plugins/kide-lee--dsh-locus-bridge/INSIGHT.md)

[![GitHub ★ 58](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=58&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Kide-Lee/dsh-locus-bridge)

> **用途**：在 Unity 与 DSH 间反复查资产、场景或项目状态。

> **亮点**：[Q01](../../plugins/kide-lee--dsh-locus-bridge/INSIGHT.md#research-q01) 与 [Q02](../../plugins/kide-lee--dsh-locus-bridge/INSIGHT.md#research-q02) 支持用宿主工具追查资产及修订。

> **思考**：[Q02](../../plugins/kide-lee--dsh-locus-bridge/INSIGHT.md#research-q02) 确认固定 Unity 正常结果显式带 applied/persisted，异常另走错误信封。JS 对成功信封内缺失状态字段会报真；Unity 主线程超时也未撤销已排队动作。实际写入必须逐文件重读核对，第 [Q03](../../plugins/kide-lee--dsh-locus-bridge/INSIGHT.md#research-q03) 题的编辑器依赖也需独立验收。

> **建议**：[Q04](../../plugins/kide-lee--dsh-locus-bridge/INSIGHT.md#research-q04) 假设绑定实例与修订可减少域重载后的误读。

[查看完整分析](../../plugins/kide-lee--dsh-locus-bridge/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333526401-root"></a>

## [DSH LSP Actions](../../plugins/perrylink--dsh-lsp-actions/INSIGHT.md)

[![GitHub ★ 39](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=39&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/PerryLink/dsh-lsp-actions) [![npm 30d 7,242](https://img.shields.io/static/v1?label=npm+30d&message=7%2C242&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-lsp-actions) [![最新发布 2026-11-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-lsp-actions)

> **用途**：使用 DSH 排查代码的开发者可以对当前项目文件获取语言服务器反馈。

> **亮点**：[Q01](../../plugins/perrylink--dsh-lsp-actions/INSIGHT.md#research-q01) [Q02](../../plugins/perrylink--dsh-lsp-actions/INSIGHT.md#research-q02) 显示，插件把语言服务器能力接入模型并按工作区、项目标记路由。

> **思考**：[Q03](../../plugins/perrylink--dsh-lsp-actions/INSIGHT.md#research-q03) 显示，多文件重命名是逐项写入，部分失败时需检查已经改动的文件。

> **建议**：[Q04](../../plugins/perrylink--dsh-lsp-actions/INSIGHT.md#research-q04) 验证对话内诊断能否减少复制和回查；若额外启动与排查抵消节约则放弃。

[查看完整分析](../../plugins/perrylink--dsh-lsp-actions/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333317835-root"></a>

## [DSH Market](../../plugins/2bingling--dsh-market/INSIGHT.md)

[![GitHub ★ 190](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=190&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/2BingLing/dsh-market)

> **用途**：需要发现、比较并在合适 profile 采用 DSH 扩展的开发者。

> **亮点**：[Q01](../../plugins/2bingling--dsh-market/INSIGHT.md#research-q01) 将两种读者入口与市场目录关联。[Q02](../../plugins/2bingling--dsh-market/INSIGHT.md#research-q02) 把部分重复安装复用为配方并保留验证。

> **思考**：[Q02](../../plugins/2bingling--dsh-market/INSIGHT.md#research-q02) 过滤命令和子代理复核分别约束不同层面。[Q03](../../plugins/2bingling--dsh-market/INSIGHT.md#research-q03) 部分失败可能保留已执行动作。

> **建议**：[Q04](../../plugins/2bingling--dsh-market/INSIGHT.md#research-q04) 按实际验证层级展示状态，检验是否减少把安装结果当成任务成功。

[查看完整分析](../../plugins/2bingling--dsh-market/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1340857382-root"></a>

## [DSH MCP Apps Host](../../plugins/oriliz--dsh-mcp-apps-host/INSIGHT.md)

[![GitHub ★ 214](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=214&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/oriliz/dsh-mcp-apps-host)

> **用途**：面向已维护可信 MCP Apps 服务且希望在 DSH 会话内查看并交互的使用者。

> **亮点**：[Q01](../../plugins/oriliz--dsh-mcp-apps-host/INSIGHT.md#research-q01)、[Q02](../../plugins/oriliz--dsh-mcp-apps-host/INSIGHT.md#research-q02) 显示插件将保留的工具元数据转为会话内可交互页面，并能向晚加载的卡片重送结果。

> **思考**：[Q02](../../plugins/oriliz--dsh-mcp-apps-host/INSIGHT.md#research-q02) 的未解析引用会回落为普通工具行。[Q03](../../plugins/oriliz--dsh-mcp-apps-host/INSIGHT.md#research-q03) 的卡片动作与会话记录分开，实际宿主授权、作用会话和日志需要独立核对。

> **建议**：[Q05](../../plugins/oriliz--dsh-mcp-apps-host/INSIGHT.md#research-q05) 推导给用户可见动作附上来源、确认和结果的收据。是否改善核验与总成本尚须比较。

[查看完整分析](../../plugins/oriliz--dsh-mcp-apps-host/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334944307-root"></a>

## [DSH MCP Manager](../../plugins/js2hou--dsh-mcp-manager/INSIGHT.md)

[![GitHub ★ 28](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=28&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Js2Hou/dsh-mcp-manager) [![npm 30d 1,046](https://img.shields.io/static/v1?label=npm+30d&message=1%2C046&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@js2hou/dsh-mcp-manager) [![最新发布 2026-10-18](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-18&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@js2hou/dsh-mcp-manager)

> **用途**：[Q01](../../plugins/js2hou--dsh-mcp-manager/INSIGHT.md#research-q01) 的用户在一个 profile 配置多个已授权 MCP，需要找出实际运行条目。

> **亮点**：[Q01](../../plugins/js2hou--dsh-mcp-manager/INSIGHT.md#research-q01) 对照手工编辑，把已装条目与实际工具纳入一张管理界面，[Q02](../../plugins/js2hou--dsh-mcp-manager/INSIGHT.md#research-q02) 保留宿主加载边界。

> **思考**：[Q02](../../plugins/js2hou--dsh-mcp-manager/INSIGHT.md#research-q02) 的保存回执与挂载不同，[Q03](../../plugins/js2hou--dsh-mcp-manager/INSIGHT.md#research-q03) 的探测也无法代表常用连接或执行权限。

> **建议**：[Q04](../../plugins/js2hou--dsh-mcp-manager/INSIGHT.md#research-q04) 试验分别展示三个状态，若不能更早识别失败便保留已有流程。

[查看完整分析](../../plugins/js2hou--dsh-mcp-manager/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334359396-root"></a>

## [DSH Memoir](../../plugins/qinling-melon-farmers--dsh-memoir/INSIGHT.md)

[![GitHub ★ 39](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=39&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Qinling-Melon-Farmers/dsh-memoir) [![npm 30d 4,102](https://img.shields.io/static/v1?label=npm+30d&message=4%2C102&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-memoir) [![最新发布 2026-11-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-memoir)

> **用途**：反复开启项目会话的开发者，可以记录已确认的决定并在新会话查回。

> **亮点**：[Q01](../../plugins/qinling-melon-farmers--dsh-memoir/INSIGHT.md#research-q01) 与 [Q02](../../plugins/qinling-melon-farmers--dsh-memoir/INSIGHT.md#research-q02) 表明，本地记录、主动搜索与预算内注入能在同一宿主支持跨会话交接。

> **思考**：[Q03](../../plugins/qinling-melon-farmers--dsh-memoir/INSIGHT.md#research-q03) 显示，排队蒸馏只是新模型回合，未证明写入。热记忆也会进入模型输入，需控制数据范围。

> **建议**：[Q04](../../plugins/qinling-melon-farmers--dsh-memoir/INSIGHT.md#research-q04) 验证自动选择是否降低重复摘要。若多出纠错或回合抵消节约，则放弃。

[查看完整分析](../../plugins/qinling-melon-farmers--dsh-memoir/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335700197-root"></a>

## [DSH Memory Palace](../../plugins/lovezi0--dsh-memory-palace/INSIGHT.md)

[![GitHub ★ 32](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=32&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/lovezi0/dsh-memory-palace) [![npm 30d 5,378](https://img.shields.io/static/v1?label=npm+30d&message=5%2C378&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-memory-palace) [![最新发布 2026-11-17](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-17&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-memory-palace)

> **用途**：跨会话维护项目规则、希望人能直接编辑长期记录的 DSH 用户。

> **亮点**：将原生与伙伴 Markdown 文件接到 DSH 项目会话，使用宿主事件分别处理读取和整理。[Q01](../../plugins/lovezi0--dsh-memory-palace/INSIGHT.md#research-q01) [Q02](../../plugins/lovezi0--dsh-memory-palace/INSIGHT.md#research-q02)

> **思考**：读目录和写目录优先级不同，同一文件的旧投影还可能继续可见。后台整理可调用模型服务，需要单独核对出口。[Q01](../../plugins/lovezi0--dsh-memory-palace/INSIGHT.md#research-q01) [Q02](../../plugins/lovezi0--dsh-memory-palace/INSIGHT.md#research-q02)

> **建议**：为自动记录增加可核的来源及范围说明，比较能否减少读错快照的情况。[Q04](../../plugins/lovezi0--dsh-memory-palace/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/lovezi0--dsh-memory-palace/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334211162-root"></a>

## [DSH Memory 灵枢](../../plugins/furongjun-1999--dsh-memory/INSIGHT.md)

[![GitHub ★ 784](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=784&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/FuRongJun-1999/dsh-memory) [![npm 30d 28,654](https://img.shields.io/static/v1?label=npm+30d&message=28%2C654&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@furongjun1999/dsh-memory) [![最新发布 2026-12-08](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-08&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@furongjun1999/dsh-memory)

> **用途**：多个 DSH 会话反复接手同一项目，需要复用有来源、可核对的项目事实。

> **亮点**：同一认知图连接主动工具和会话自动召回。本版默认把带来源的原文证据包送回模型，并保留独立的本会话近期问答。[Q01](../../plugins/furongjun-1999--dsh-memory/INSIGHT.md#research-q01) [Q02](../../plugins/furongjun-1999--dsh-memory/INSIGHT.md#research-q02) [Q03](../../plugins/furongjun-1999--dsh-memory/INSIGHT.md#research-q03)

> **思考**：检索可返回既有材料，事实是否仍有效需要独立核对。长期写入、近期窗口和跨会话共享各有访问边界，应分别验证。[Q01](../../plugins/furongjun-1999--dsh-memory/INSIGHT.md#research-q01) [Q03](../../plugins/furongjun-1999--dsh-memory/INSIGHT.md#research-q03) [Q04](../../plugins/furongjun-1999--dsh-memory/INSIGHT.md#research-q04)

> **建议**：若把事实来源与过时反例一起验收，自动召回可能减少寻找和重贴。对照同一项目交接的来源正确率、人工回退和模型上下文总投入。[Q02](../../plugins/furongjun-1999--dsh-memory/INSIGHT.md#research-q02) [Q05](../../plugins/furongjun-1999--dsh-memory/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/furongjun-1999--dsh-memory/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1343511865-root"></a>

## [DSH Mermaid 图表](../../plugins/mrmolabs--dsh-mermaid/INSIGHT.md)

[![GitHub ★ 23](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=23&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/MrmoLabs/dsh-mermaid) [![npm 30d 10,240](https://img.shields.io/static/v1?label=npm+30d&message=10%2C240&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mermaid) [![最新发布 2026-11-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mermaid)

> **用途**：在 DSH 审阅结构图或流程图的维护者

> **亮点**：在 DSH Web 加载 Mermaid 运行时和预览资源。 [Q01](../../plugins/mrmolabs--dsh-mermaid/INSIGHT.md#research-q01)

> **思考**：重复挂载可影响可见图表。[Q02](../../plugins/mrmolabs--dsh-mermaid/INSIGHT.md#research-q02)

> **建议**：观察启停前后同一组图与渲染耗时。[Q03](../../plugins/mrmolabs--dsh-mermaid/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/mrmolabs--dsh-mermaid/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333842753-root"></a>

## [DSH Mobile](../../plugins/sorsama--deepseek-harness-mobile/INSIGHT.md)

[![GitHub ★ 242](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=242&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/sorsama/deepseek-harness-mobile)

> **用途**：已有受控Harness与Android手机的开发者离开桌面后处理等待、审批和结果。原办法是移动Web或返回电脑；合格结果是正确会话上的及时响应与可确认接管，执行能力仍由宿主提供。

> **亮点**：[Q01](../../plugins/sorsama--deepseek-harness-mobile/INSIGHT.md#research-q01) 与 [Q02](../../plugins/sorsama--deepseek-harness-mobile/INSIGHT.md#research-q02) 支持原生通知与远程待办接管的组合增量，特别是把认证、mux代次与回答eventId统一，避免把旧卡片和新请求混在一起。创新归于移动工作流与协议适配，不把Harness执行或relay服务器能力算本根原创。

> **思考**：[Q03](../../plugins/sorsama--deepseek-harness-mobile/INSIGHT.md#research-q03) 安全文档与真实cookie路径存在冲突，直连cookie也不同于relay token的Keystore保护；手机登录仍获得工具能力，TLS不能缩小权限。[Q02](../../plugins/sorsama--deepseek-harness-mobile/INSIGHT.md#research-q02) 载体失败虽称Unsent，却不证明远端未收到，用户仍须重连核待办，不能盲目再次批准。

> **建议**：[Q04](../../plugins/sorsama--deepseek-harness-mobile/INSIGHT.md#research-q04) 从载体失败语义推导“宿主接受结果未知”的可见提示和待办核对入口，可能减少重复批准；尚未实现或试验。对照丢响应、旧generation和双端并发反例，重复操作不降或恢复投入增即否定。

[查看完整分析](../../plugins/sorsama--deepseek-harness-mobile/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335658348-root"></a>

## [DSH Model Fix](../../plugins/tikaflow--dsh-model-fix/INSIGHT.md)

[![GitHub ★ 26](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=26&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/TikaFlow/dsh-model-fix)

> **用途**：管理多条 DSH 模型路由，反复核对容量、输入能力和推理级别。

> **亮点**：将模型声明和路由兼容设置转换为带版本的更新，见 [Q01](../../plugins/tikaflow--dsh-model-fix/INSIGHT.md#research-q01)、[Q02](../../plugins/tikaflow--dsh-model-fix/INSIGHT.md#research-q02)。

> **思考**：自动改主设置，内置恢复只对共有提供方下的模型，路由级配置和已删除提供方须独立备份，见 [Q03](../../plugins/tikaflow--dsh-model-fix/INSIGHT.md#research-q03)。

> **建议**：以独立模型列表比较手工配置与自动补齐，计量准确性和恢复工作量，见 [Q04](../../plugins/tikaflow--dsh-model-fix/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/tikaflow--dsh-model-fix/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1390487251-root"></a>

## [DSH Model Fusion](../../plugins/aa2246740--dsh-model-fusion/INSIGHT.md)

[![GitHub ★ 74](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=74&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/aa2246740/dsh-model-fusion) [![npm 30d 1,749](https://img.shields.io/static/v1?label=npm+30d&message=1%2C749&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-model-fusion) [![最新发布 2026-11-04](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-04&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-model-fusion)

> **用途**：多模型开发者希望强模型保留理解/审查，把实施交给便宜Worker。

> **亮点**：[Q01](../../plugins/aa2246740--dsh-model-fusion/INSIGHT.md#research-q01) [Q01](../../plugins/aa2246740--dsh-model-fusion/INSIGHT.md#research-q01) 将原始要求、持续Worker和验收交接持久化。

> **思考**：[Q03](../../plugins/aa2246740--dsh-model-fusion/INSIGHT.md#research-q03) [Q03](../../plugins/aa2246740--dsh-model-fusion/INSIGHT.md#research-q03) 默认model-like不强制请求预算，shell与非Fusion写者仍依赖宿主边界。

> **建议**：[Q05](../../plugins/aa2246740--dsh-model-fusion/INSIGHT.md#research-q05) [Q05](../../plugins/aa2246740--dsh-model-fusion/INSIGHT.md#research-q05) 低价执行可能省费用，需独立质量/时延/账单对照。

[查看完整分析](../../plugins/aa2246740--dsh-model-fusion/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335864613-root"></a>

## [DSH Multi-Tenant Projects](../../plugins/king-bcolor--dsh-multi-tenant-projects/INSIGHT.md)

[![GitHub ★ 29](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=29&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/king-bcolor/dsh-multi-tenant-projects)

> **用途**：可信团队希望在同一 DSH 实例按项目整理用户和会话，并说明实际目录归属。

> **亮点**：[Q01](../../plugins/king-bcolor--dsh-multi-tenant-projects/INSIGHT.md#research-q01) 把用户目录与项目记录组合。[Q02](../../plugins/king-bcolor--dsh-multi-tenant-projects/INSIGHT.md#research-q02) 由用户目录投影会话和标题。

> **思考**：[Q03](../../plugins/king-bcolor--dsh-multi-tenant-projects/INSIGHT.md#research-q03) 受限 UI 和可选预设不提供租户硬隔离，也不能据此承诺所有宿主路径权限一致。

> **建议**：[Q04](../../plugins/king-bcolor--dsh-multi-tenant-projects/INSIGHT.md#research-q04) 对照同任务，验证组织视图是否减少可信队友的目录和会话核对。

[查看完整分析](../../plugins/king-bcolor--dsh-multi-tenant-projects/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1408657362-root"></a>

## [DSH Multitask](../../plugins/senguk520--dsh-multitask/INSIGHT.md)

[![GitHub ★ 51](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=51&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Senguk520/dsh-multitask) [![npm 30d 3,008](https://img.shields.io/static/v1?label=npm+30d&message=3%2C008&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-multitask) [![最新发布 2026-11-10](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-10&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-multitask)

> **用途**：需要分解多步开发任务的 DSH 用户，可用独立协调会话安排 worker 并验收结果。

> **亮点**：[Q01](../../plugins/senguk520--dsh-multitask/INSIGHT.md#research-q01) 与 [Q02](../../plugins/senguk520--dsh-multitask/INSIGHT.md#research-q02) 显示，插件将协调者窄工具面与多种 worker 组合，分离大批量执行和主会话。

> **思考**：[Q03](../../plugins/senguk520--dsh-multitask/INSIGHT.md#research-q03) 显示，审批转呈受 ask 策略限制，最小 worker 收窄失败可能保留工具，需实际验收而非相信模式名。

> **建议**：[Q04](../../plugins/senguk520--dsh-multitask/INSIGHT.md#research-q04) 比较总 token、等待和产物准确率，验证长工具输出任务的委派是否有净收益。若多次补上下文抵消收益，放弃假设。

[查看完整分析](../../plugins/senguk520--dsh-multitask/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1367998877-root"></a>

## [DSH NTR](../../plugins/gdwhisper--dsh-ntr/INSIGHT.md)

[![GitHub ★ 160](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=160&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/GDWhisper/dsh-ntr) [![npm 30d 10,583](https://img.shields.io/static/v1?label=npm+30d&message=10%2C583&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ntr) [![最新发布 2026-11-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ntr)

> **用途**：开发者在 DSH 查看已有 ACP 代理对无敏文本的只读审阅。

> **亮点**：复用宿主消息日志让外部代理结果可从同一会话观察，见 [Q01](../../plugins/gdwhisper--dsh-ntr/INSIGHT.md#research-q01)。

> **思考**：主界面的回合结束不能作为外部进程停止证明。权限等待可按配置自动选择，见 [Q02](../../plugins/gdwhisper--dsh-ntr/INSIGHT.md#research-q02)、[Q03](../../plugins/gdwhisper--dsh-ntr/INSIGHT.md#research-q03)。

> **建议**：比较统一视图与原客户端对审批和停止的可见性，见 [Q04](../../plugins/gdwhisper--dsh-ntr/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/gdwhisper--dsh-ntr/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1366664192-root"></a>

## [DSH Oh My Claude](../../plugins/lcestou--dsh-oh-my-claude/INSIGHT.md)

[![GitHub ★ 56](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=56&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/lcestou/dsh-oh-my-claude) [![npm 30d 8,579](https://img.shields.io/static/v1?label=npm+30d&message=8%2C579&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-oh-my-claude) [![最新发布 2026-11-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-oh-my-claude)

> **用途**：已有受管 Claude Code 环境并愿意逐条核接线的维护者

> **亮点**：接入当前 DSH 会话并为审批、修复提供独立回执。[Q01](../../plugins/lcestou--dsh-oh-my-claude/INSIGHT.md#research-q01) [Q03](../../plugins/lcestou--dsh-oh-my-claude/INSIGHT.md#research-q03)

> **思考**：能打开会话也无法证明外部上下文均已恢复。[Q03](../../plugins/lcestou--dsh-oh-my-claude/INSIGHT.md#research-q03)

> **建议**：同一只读任务从两入口核位置、权限和会话回读。[Q04](../../plugins/lcestou--dsh-oh-my-claude/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/lcestou--dsh-oh-my-claude/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1147866277-extensions-dsh-openbitfun"></a>

## [DSH OpenBitFun](../../plugins/openbitfun--openbitfun--extensions-dsh-openbitfun/INSIGHT.md)

[![GitHub ★ 4,977](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=4%2C977&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/openBitFun/OpenBitFun)

> **用途**：同机双助手用户需要追踪请求、回复与后续问题的对应关系。

> **亮点**：[Q01](../../plugins/openbitfun--openbitfun--extensions-dsh-openbitfun/INSIGHT.md#research-q01) 缓存编号和过期重建可以减少手抄步骤，但只存在于设计路径，同仓配对无法进入正常问答。

> **思考**：[Q02](../../plugins/openbitfun--openbitfun--extensions-dsh-openbitfun/INSIGHT.md#research-q02) 宿主先解析参数再比对版本。初始化缺少模型和权限响应字段，取消也缺少三个标识。

> **建议**：[Q03](../../plugins/openbitfun--openbitfun--extensions-dsh-openbitfun/INSIGHT.md#research-q03) 建议发布前让双端解析同一组初始化与取消样例，检查仅核对版本号会放过哪些错误。

[查看完整分析](../../plugins/openbitfun--openbitfun--extensions-dsh-openbitfun/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1409845351-plugins-dsh-orchestrator2"></a>

## [DSH Orchestrator2](../../plugins/anglezhang-zhangjiao--dsh-orchestrator2--plugins-dsh-orchestrator2/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/AngleZhang-ZhangJiao/dsh-orchestrator2)

> **用途**：面向需要把需求、设计、开发、审查和人工测试串成可追溯任务包的软件负责人。合格交付是有验收证据且人工测试通过的软件版本，不能把多Agent输出或状态文件完成当交付。相对普通Agent加任务清单，它要求采用v2.1六区结构、冻结设计、预算台账和角色分工；简单修改可能得不偿失。

> **亮点**：将任务包、预算预登记、设计冻结和持久角色路由组合为可追溯协作流程，先绑定再启动减少路由竞争窗口。[Q03](../../plugins/anglezhang-zhangjiao--dsh-orchestrator2--plugins-dsh-orchestrator2/INSIGHT.md#research-q03)

> **思考**：派工成功回执要求后台参数false，但角色工具明确拒绝false；同时旧目录同步的实际副作用与移除声明冲突，需先核对。[Q04](../../plugins/anglezhang-zhangjiao--dsh-orchestrator2--plugins-dsh-orchestrator2/INSIGHT.md#research-q04)

> **建议**：未验证假设是把派工协议写成单一可执行状态契约，生成工具参数、成功回执及persona对应段，并在启动前做无副作用协议检查，能减少“回执要求工具拒绝参数”的交接失败。推导来自false参数冲突和旧目录同步漂移。最小验证固定最小任务包，在新旧API宿主mock和真实沙箱分别走begin→角色→end、失败与重启；比较人工修正次数、重复派工及完成率，若漂移仍需手工多处修改则否定单源收益。 [Q08](../../plugins/anglezhang-zhangjiao--dsh-orchestrator2--plugins-dsh-orchestrator2/INSIGHT.md#research-q08)

[查看完整分析](../../plugins/anglezhang-zhangjiao--dsh-orchestrator2--plugins-dsh-orchestrator2/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1133901637-integrations-dsh-plugin"></a>

## [DSH Ouroboros](../../plugins/q00--ouroboros--integrations-dsh-plugin/INSIGHT.md)

[![GitHub ★ 6,452](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=6%2C452&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Q00/ouroboros)

> **用途**：开发团队希望通过追问明确模糊需求的验收条件。

> **亮点**：[Q01](../../plugins/q00--ouroboros--integrations-dsh-plugin/INSIGHT.md#research-q01) 服务启动参数与超时策略随补丁分发，团队少维护一份手写配置。

> **思考**：[Q02](../../plugins/q00--ouroboros--integrations-dsh-plugin/INSIGHT.md#research-q02) 列出工具时还没证明模型能追问。DSH 后端还需要独立程序和可信的绝对配置路径。

> **建议**：[Q03](../../plugins/q00--ouroboros--integrations-dsh-plugin/INSIGHT.md#research-q03) 可把工具发现、有效追问和可检验清单分开记录，比较排障耗时和重复调用。

[查看完整分析](../../plugins/q00--ouroboros--integrations-dsh-plugin/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335100366-root"></a>

## [DSH PermGate](../../plugins/mrweicodes--dsh-permgate/INSIGHT.md)

[![GitHub ★ 28](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=28&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/MrWeiCodes/dsh-permgate) [![npm 30d 3,166](https://img.shields.io/static/v1?label=npm+30d&message=3%2C166&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@mrweicodes/dsh-permgate) [![最新发布 2026-11-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@mrweicodes/dsh-permgate)

> **用途**：[Q01](../../plugins/mrweicodes--dsh-permgate/INSIGHT.md#research-q01) 的管理员在多个测试项目需要可追溯的工具权限决定。

> **亮点**：[Q01](../../plugins/mrweicodes--dsh-permgate/INSIGHT.md#research-q01) 将按工具类别的提前审查接到宿主会话，[Q03](../../plugins/mrweicodes--dsh-permgate/INSIGHT.md#research-q03) 可追踪规则、人工和模型的决定来源。

> **思考**：[Q02](../../plugins/mrweicodes--dsh-permgate/INSIGHT.md#research-q02) 的审批回执不代表实际沙箱状态，[Q03](../../plugins/mrweicodes--dsh-permgate/INSIGHT.md#research-q03) 的自动判定可靠性与退出情况仍未知。

> **建议**：[Q04](../../plugins/mrweicodes--dsh-permgate/INSIGHT.md#research-q04) 比较原生与人工分类审查，若授权和回收仍难追踪或干扰任务便回原流程。

[查看完整分析](../../plugins/mrweicodes--dsh-permgate/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334315996-root"></a>

## [DSH Pi TUI](../../plugins/xmoon--dsh-pi-tui/INSIGHT.md)

[![GitHub ★ 25](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=25&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/XMoon/dsh-pi-tui) [![npm 30d 3,641](https://img.shields.io/static/v1?label=npm+30d&message=3%2C641&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@xmoon76/dsh-pi-tui) [![最新发布 2026-11-22](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-22&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@xmoon76/dsh-pi-tui)

> **用途**：终端开发者重新进入一个正在处理的 DSH 工作区，继续原任务或只离开界面。

> **亮点**：让工作区下的继续会话与当前操作状态能在终端一起确认，见 [Q01](../../plugins/xmoon--dsh-pi-tui/INSIGHT.md#research-q01)、[Q02](../../plugins/xmoon--dsh-pi-tui/INSIGHT.md#research-q02)。

> **思考**：退出终端与中止宿主工作是不同状态。未知和换会话都阻止把取消结果写成已停止，见 [Q03](../../plugins/xmoon--dsh-pi-tui/INSIGHT.md#research-q03)。

> **建议**：对比 Web 手工选取和终端的受约束恢复，在同一批自有任务上观察误选、取消确认和重新接续，见 [Q04](../../plugins/xmoon--dsh-pi-tui/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/xmoon--dsh-pi-tui/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334990030-root"></a>

## [DSH Pilot 浏览器检查](../../plugins/guo6x--dsh-pilot/INSIGHT.md)

[![GitHub ★ 24](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=24&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/guo6x/dsh-pilot) [![npm 30d 2,629](https://img.shields.io/static/v1?label=npm+30d&message=2%2C629&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-pilot) [![最新发布 2026-08-17](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-17&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-pilot)

> **用途**：需要检查自有开发页面的 DSH 维护者

> **亮点**：为 DSH 加入浏览器工具与受控检查回执。 [Q01](../../plugins/guo6x--dsh-pilot/INSIGHT.md#research-q01)

> **思考**：开始提交后有可能已改变页面。[Q02](../../plugins/guo6x--dsh-pilot/INSIGHT.md#research-q02)

> **建议**：比启停前后窗口、资源和实际回执。[Q03](../../plugins/guo6x--dsh-pilot/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/guo6x--dsh-pilot/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335960835-root"></a>

## [DSH Pipeline Kernel](../../plugins/not-big-dog--dsh-pipeline-kernel/INSIGHT.md)

[![GitHub ★ 28](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=28&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/not-big-dog/DSH-pipeline-kernel)

> **用途**：需要跨多个 DSH 角色接手并核查交付的协作小组。

> **亮点**：[Q01](../../plugins/not-big-dog--dsh-pipeline-kernel/INSIGHT.md#research-q01) 用持久迁移管任务，[Q02](../../plugins/not-big-dog--dsh-pipeline-kernel/INSIGHT.md#research-q02) 分开处理放行、继续与返工上限。

> **思考**：[Q03](../../plugins/not-big-dog--dsh-pipeline-kernel/INSIGHT.md#research-q03) 缓解重放，但数据库、唤醒和产物仍需端到端验证。

> **建议**：[Q03](../../plugins/not-big-dog--dsh-pipeline-kernel/INSIGHT.md#research-q03) 用影子流程对比人工交接丢单与重复单。

[查看完整分析](../../plugins/not-big-dog--dsh-pipeline-kernel/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333375150-root"></a>

## [DSH Plugin Template](../../plugins/bugmaker2--dsh-plugin-template/INSIGHT.md)

[![GitHub ★ 103](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=103&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/bugmaker2/dsh-plugin-template)

> **用途**：开发者开始编写双端插件。

> **亮点**：[Q01](../../plugins/bugmaker2--dsh-plugin-template/INSIGHT.md#research-q01) 提供可追踪的最小端到端骨架。

> **思考**：[Q03](../../plugins/bugmaker2--dsh-plugin-template/INSIGHT.md#research-q03) 无副作用示例尚未覆盖授权和长任务取消。

> **建议**：[Q05](../../plugins/bugmaker2--dsh-plugin-template/INSIGHT.md#research-q05) 可降低首个双端插件的接线时间。

[查看完整分析](../../plugins/bugmaker2--dsh-plugin-template/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333779377-root"></a>

## [DSH Plugin Workshop](../../plugins/yyyyukari--dsh-plugin-workshop/INSIGHT.md)

[![GitHub ★ 25](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=25&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/yyyyukari/dsh-plugin-workshop)

> **用途**：管理员在 Windows 的 Web profile 查找社区插件、区分 bundle 和不可自动安装的预设。

> **亮点**：给管理员一个按包布局判断维护方式的入口，见 [Q01](../../plugins/yyyyukari--dsh-plugin-workshop/INSIGHT.md#research-q01)。

> **思考**：结构探测不等于来源信任，保护原件和对安装端验证权限仍需依实际宿主，见 [Q02](../../plugins/yyyyukari--dsh-plugin-workshop/INSIGHT.md#research-q02)、[Q03](../../plugins/yyyyukari--dsh-plugin-workshop/INSIGHT.md#research-q03)。

> **建议**：比较预检和人工判断多包仓库的分类一致率及决定时间，见 [Q04](../../plugins/yyyyukari--dsh-plugin-workshop/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/yyyyukari--dsh-plugin-workshop/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1159838840-packages-studio"></a>

## [DSH Preset Studio](../../plugins/hycally--dsh-preset-studio--packages-studio/INSIGHT.md)

[![GitHub ★ 2](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/HYcally/dsh-preset-studio) [![npm 30d 262](https://img.shields.io/static/v1?label=npm+30d&message=262&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-preset-studio) [![最新发布 2026-10-19](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-19&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-preset-studio)

> **用途**：目标是经常维护本地 DSH Agent 预设的使用者，交付单位是一份可挂载、可理解接线状态的预设目录。原办法是直接修改 YAML、Markdown 和技能目录，再排查文件为何没有被宿主消费。工作室把注入、文档、技能、工具行和普通文件区分建模，给每类声明消费者；例如文档同时需要技能目录与 docs 写回入口。增量在于把“有文件”和“已接线”分开，而不只是提供文本编辑器。

> **亮点**：[Q01](../../plugins/hycally--dsh-preset-studio--packages-studio/INSIGHT.md#research-q01) 与 [Q02](../../plugins/hycally--dsh-preset-studio--packages-studio/INSIGHT.md#research-q02) 支持把五类条目及其消费者放入统一模型，减少“文件存在但无人消费”的解释落差。贡献是预设维护的组合与接线可见性，原生模型、技能发现和安装事务仍由DSH提供。

> **思考**：[Q03](../../plugins/hycally--dsh-preset-studio--packages-studio/INSIGHT.md#research-q03) 显示主要限制是写入边界仍为词法路径检查，安装与模板创建也没有本组件的跨文件回滚；它适合可信本地目录，不能据界面便利推出安全沙箱或任意平台可用。

> **建议**：值得验证的方向是把当前消费者清单扩成可预览的接线变更计划，先显示“将追加哪些插件行、哪些文件会变化、哪些服务仍缺失”，再允许写入。推导来自 core.TYPES把内容与消费者统一登记，以及wireType已经能返回实际变更步骤。相对现有按钮，它增加的是写前可审阅性和解释能力，不是宣称能静态证明宿主运行成功。

[查看完整分析](../../plugins/hycally--dsh-preset-studio--packages-studio/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333417632-root"></a>

## [DSH Product Subagents](../../plugins/shaokeyibb--dsh-plugin-product-subagents/INSIGHT.md)

[![GitHub ★ 22](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=22&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/shaokeyibb/dsh-plugin-product-subagents) [![npm 30d 931](https://img.shields.io/static/v1?label=npm+30d&message=931&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-product-subagents) [![最新发布 2026-11-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-product-subagents)

> **用途**：希望把明确任务交给已有授权外部代理的 DSH 维护者

> **亮点**：把已接入的外部产品执行路径挂到 DSH 子代理上。 [Q01](../../plugins/shaokeyibb--dsh-plugin-product-subagents/INSIGHT.md#research-q01)

> **思考**：尽力清理不能证明外部会话已结束。[Q02](../../plugins/shaokeyibb--dsh-plugin-product-subagents/INSIGHT.md#research-q02)

> **建议**：比手工提交的人时与最终授权状态。[Q03](../../plugins/shaokeyibb--dsh-plugin-product-subagents/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/shaokeyibb--dsh-plugin-product-subagents/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1361080830-root"></a>

## [DSH Provider Qoder](../../plugins/mo-n--dsh-provider-qoder/INSIGHT.md)

[![GitHub ★ 36](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=36&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/mo-n/dsh-provider-qoder) [![npm 30d 4,173](https://img.shields.io/static/v1?label=npm+30d&message=4%2C173&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-provider-qoder) [![最新发布 2026-12-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-provider-qoder)

> **用途**：有 Qoder 订阅的开发者希望留在 DSH 内查资料和调用模型。

> **亮点**：把模型接入和按发起者选择搜索放在同一插件，仍可保留原搜索。 [Q01](../../plugins/mo-n--dsh-provider-qoder/INSIGHT.md#research-q01) [Q02](../../plugins/mo-n--dsh-provider-qoder/INSIGHT.md#research-q02)

> **思考**：设置异常不代表停止请求，默认模型还可能参与决定搜索出口。 [Q02](../../plugins/mo-n--dsh-provider-qoder/INSIGHT.md#research-q02) [Q03](../../plugins/mo-n--dsh-provider-qoder/INSIGHT.md#research-q03)

> **建议**：把搜索提供方与模型并列或能减少对查询去向的误判。 [Q04](../../plugins/mo-n--dsh-provider-qoder/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/mo-n--dsh-provider-qoder/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1367503416-root"></a>

## [DSH PUA](../../plugins/michengai--dsh-pua/INSIGHT.md)

[![GitHub ★ 88](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=88&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/MichengAI/dsh-pua) [![npm 30d 20,199](https://img.shields.io/static/v1?label=npm+30d&message=20%2C199&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@michengai/dsh-pua) [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@michengai/dsh-pua)

> **用途**：开发者可在本地重复验收任务中按会话跟踪结果。[Q01](../../plugins/michengai--dsh-pua/INSIGHT.md#research-q01)

> **亮点**：将继续、暂停、停止和验证结果记录进同一会话路径。[Q01](../../plugins/michengai--dsh-pua/INSIGHT.md#research-q01) [Q02](../../plugins/michengai--dsh-pua/INSIGHT.md#research-q02)

> **思考**：未配置验证器的状态只能说明收到模型完成信号。[Q02](../../plugins/michengai--dsh-pua/INSIGHT.md#research-q02)

> **建议**：有明确本地检查时减少反复提醒而不增加误通过，否则应保留原流程。[Q03](../../plugins/michengai--dsh-pua/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/michengai--dsh-pua/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335843541-root"></a>

## [DSH Python Env](../../plugins/angeloszou--dsh-python-env/INSIGHT.md)

[![GitHub ★ 4](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=4&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/AngelosZou/dsh-python-env) [![npm 30d 1,121](https://img.shields.io/static/v1?label=npm+30d&message=1%2C121&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-python-env) [![最新发布 2026-09-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-python-env)

> **用途**：目标用户是在DSH沙箱shell里遇到venv、临时目录或网络安装失败的开发者。合格结果是项目解释器能导入所需固定版本包，并可删除环境，不影响全局Python。简单替代是开发者在外部终端创建venv或使用uv；这里的增量是让Agent调用受控工具完成环境准备，而不是新的Python包管理器。

> **亮点**：将host侧venv/pip接入会话写权限、镜像回退和job状态，减少环境准备的人工交接；核心包管理来自Python。[Q03](../../plugins/angeloszou--dsh-python-env/INSIGHT.md#research-q03)

> **思考**：词法路径检查不等于进程隔离，第三方构建仍拥有host权限，符号链接与pip选项需独立检验。[Q04](../../plugins/angeloszou--dsh-python-env/INSIGHT.md#research-q04)

> **建议**：未验证假设是把允许包规格、完整真实路径和审批后的索引记录成安装计划，执行前显示目标与副作用，配合隔离构建，可保留自动配置便利而缩小host写入范围。推导来自词法guard和host pip的边界差距。最小验证使用常规wheel、源码构建包、符号链接及异常pip选项，对比当前与受限计划路线的拒绝准确性、完成率与额外人工；若合法任务阻塞而越界仍可发生，则否定该方案。 [Q08](../../plugins/angeloszou--dsh-python-env/INSIGHT.md#research-q08)

[查看完整分析](../../plugins/angeloszou--dsh-python-env/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1222692871-dsh-rdd-goal-tree"></a>

## [DSH RDD Goal Tree](../../plugins/yaphethayate--coderdd--dsh-rdd-goal-tree/INSIGHT.md)

[![GitHub ★ 4](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=4&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/YaphetHayate/codeRDD)

> **用途**：使用 codeRDD goal-tree 协作并在 DSH 中查看状态的规划者和 worker。

> **亮点**：[Q01](../../plugins/yaphethayate--coderdd--dsh-rdd-goal-tree/INSIGHT.md#research-q01) 与 [Q02](../../plugins/yaphethayate--coderdd--dsh-rdd-goal-tree/INSIGHT.md#research-q02) 在 DSH 提供角色视图和回调，不是执行引擎。

> **思考**：[Q03](../../plugins/yaphethayate--coderdd--dsh-rdd-goal-tree/INSIGHT.md#research-q03) 发送和 marker 不原子，持久化失败与跨进程并发不保证严格一次。

> **建议**：[Q05](../../plugins/yaphethayate--coderdd--dsh-rdd-goal-tree/INSIGHT.md#research-q05) 区分发送、消费与裁决状态，需评估竞态与维护负担。

[查看完整分析](../../plugins/yaphethayate--coderdd--dsh-rdd-goal-tree/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1415732178-root"></a>

## [DSH REA Integration](../../plugins/czcdr--dsh-plugin-rea/INSIGHT.md)

[![GitHub ★ 93](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=93&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/czcdr/dsh-plugin-rea) [![npm 30d 8,758](https://img.shields.io/static/v1?label=npm+30d&message=8%2C758&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-rea) [![最新发布 2026-11-13](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-13&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-rea)

> **用途**：[Q01](../../plugins/czcdr--dsh-plugin-rea/INSIGHT.md#research-q01) 在会话中复核已获授权的现有分析材料。

> **亮点**：[Q01](../../plugins/czcdr--dsh-plugin-rea/INSIGHT.md#research-q01) 在宿主连接已授权的工具。

> **思考**：[Q02](../../plugins/czcdr--dsh-plugin-rea/INSIGHT.md#research-q02) 实际引擎、启动方式和任务结果会不会不一致？

> **建议**：[Q03](../../plugins/czcdr--dsh-plugin-rea/INSIGHT.md#research-q03) 逐任务记录就绪与版本可降低误判。

[查看完整分析](../../plugins/czcdr--dsh-plugin-rea/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1425268388-root"></a>

## [DSH Reel](../../plugins/eileenes--dsh-reel/INSIGHT.md)

[![GitHub ★ 27](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=27&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Eileenes/dsh-reel) [![npm 30d 2,784](https://img.shields.io/static/v1?label=npm+30d&message=2%2C784&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-reel-studio) [![最新发布 2026-11-12](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-12&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-reel-studio)

> **用途**：插件维护的发布人员每次功能发布都要重新挑选截图、制作演示并由同事走查。

> **亮点**：对同一个演示案例用授权或自制截图，先核脚本和分镜，再运行本地渲染任务。[Q01](../../plugins/eileenes--dsh-reel/INSIGHT.md#research-q01)

> **思考**：Studio 两类渲染共用单工队列，运行所需浏览器与 Node 等条件在作者范围表分述。[Q02](../../plugins/eileenes--dsh-reel/INSIGHT.md#research-q02)

> **建议**：未验证假设：同类型演示可复用任务流程，减少格式和重复导出时间。[Q03](../../plugins/eileenes--dsh-reel/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/eileenes--dsh-reel/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1336998102-root"></a>

## [DSH Remote Web Gateway](../../plugins/summer1238--dsh-remote-web-gateway/INSIGHT.md)

[![GitHub ★ 167](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=167&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/summer1238/dsh-remote-web-gateway)

> **用途**：离开电脑后仍需看进度的用户可评估手机远程 Web。

> **亮点**：[Q01](../../plugins/summer1238--dsh-remote-web-gateway/INSIGHT.md#research-q01) 把设备授权和 DSH Web 转发接起来。

> **思考**：[Q03](../../plugins/summer1238--dsh-remote-web-gateway/INSIGHT.md#research-q03) 撤销记录与正在传输的连接生命周期不同。

> **建议**：[Q05](../../plugins/summer1238--dsh-remote-web-gateway/INSIGHT.md#research-q05) 测试撤销时按设备断开活跃连接。

[查看完整分析](../../plugins/summer1238--dsh-remote-web-gateway/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335248751-packages-dsh-remote-web-ui"></a>

## [DSH Remote Web UI（DamonKoy 分叉）](../../plugins/damonkoy--dsh-web-ui--packages-dsh-remote-web-ui/INSIGHT.md)

[![GitHub ★ 33](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=33&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/DamonKoy/dsh-web-ui)

> **用途**：使用 DSH Web 的开发者离开桌面后，可能想用手机看正在进行的会话、选择模型或接着发一条指令。

> **亮点**：[Q01](../../plugins/damonkoy--dsh-web-ui--packages-dsh-remote-web-ui/INSIGHT.md#research-q01) 把侧栏配对、工作区跳转和小屏消息操作排成一条可跟踪的流程。手机客户端通过白名单复用宿主方法，并把非交互事件通过 SSE 送出。

> **思考**：[Q02](../../plugins/damonkoy--dsh-web-ui--packages-dsh-remote-web-ui/INSIGHT.md#research-q02) 的移动 SSE 只在握手验证设备，代码没有接入撤销时取消已连订阅。[Q01](../../plugins/damonkoy--dsh-web-ui--packages-dsh-remote-web-ui/INSIGHT.md#research-q01) 的工作区别名用于导航，不能作为隔离边界。[Q03](../../plugins/damonkoy--dsh-web-ui--packages-dsh-remote-web-ui/INSIGHT.md#research-q03) 的总开关还与公网隧道开关分开。

> **建议**：[Q05](../../plugins/damonkoy--dsh-web-ui--packages-dsh-remote-web-ui/INSIGHT.md#research-q05) 提出同一个设备撤销信号既拒绝新请求，也结束已打开的事件流，并让本机界面显示切断完成时间。通过两台设备与不同退出动作验证是否确实减少撤销后继续收帧。

[查看完整分析](../../plugins/damonkoy--dsh-web-ui--packages-dsh-remote-web-ui/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334214605-root"></a>

## [DSH Reverse Skill](../../plugins/dhicoc--dsh-reverse-skill/INSIGHT.md)

[![GitHub ★ 306](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=306&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/dhicoc/dsh-reverse-skill) [![npm 30d 2,563](https://img.shields.io/static/v1?label=npm+30d&message=2%2C563&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@dhicoc/dsh-reverse-skill) [![最新发布 2026-08-22](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-22&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@dhicoc/dsh-reverse-skill)

> **用途**：有授权范围及已有领域工具的安全研究者，需要在DSH发现根路由和嵌套技能；不是自动完成研究的Agent。见[Q01](../../plugins/dhicoc--dsh-reverse-skill/INSIGHT.md#research-q01)。

> **亮点**：提供DSH递归发现、生命周期和partial语义适配，研究技术来自上游，技能数量不是效果证据。见[Q01](../../plugins/dhicoc--dsh-reverse-skill/INSIGHT.md#research-q01)、[Q02](../../plugins/dhicoc--dsh-reverse-skill/INSIGHT.md#research-q02)。

> **思考**：provider不执行路由/授权/权限约束，未投影的frontmatter被get剥离；Windows/Bash入口均存在，但tool-index及领域环境需本机生成/准备，正常list不代表任务就绪。见[Q02](../../plugins/dhicoc--dsh-reverse-skill/INSIGHT.md#research-q02)、[Q03](../../plugins/dhicoc--dsh-reverse-skill/INSIGHT.md#research-q03)。

> **建议**：未验证方向是技能打开前的环境/资源就绪清单，以离线样本比较误启动、准备与纠错；普通链接检查足够则止于共享工具。见[Q04](../../plugins/dhicoc--dsh-reverse-skill/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/dhicoc--dsh-reverse-skill/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334459444-root"></a>

## [DSH Router Standard](../../plugins/yjh051108--dsh-router-standard/INSIGHT.md)

[![GitHub ★ 347](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=347&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/yjh051108/dsh-router-standard)

> **用途**：工具繁多的软件交付会话，用阶段减少急于执行并提示验证；用户仍需真实产物验收，见 [Q01](../../plugins/yjh051108--dsh-router-standard/INSIGHT.md#research-q01)。

> **亮点**：把阶段、可调工具和目录帮助集中在同一会话模块，并提供结构证据自检，见 [Q01](../../plugins/yjh051108--dsh-router-standard/INSIGHT.md#research-q01) 与 [Q02](../../plugins/yjh051108--dsh-router-standard/INSIGHT.md#research-q02)。

> **思考**：推进看调用而非成功；restrict异常可开放，结构证据不证明语义，持久状态直写，见 [Q02](../../plugins/yjh051108--dsh-router-standard/INSIGHT.md#research-q02)。

> **建议**：分开调用/通过/业务验收，推进绑定实际结果及稳定证据摘要并测错误晋级与返工，未实现，见 [Q03](../../plugins/yjh051108--dsh-router-standard/INSIGHT.md#research-q03)。

[查看完整分析](../../plugins/yjh051108--dsh-router-standard/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1327795364-packages-dsh-tool-schema"></a>

## [DSH Schema 工具](../../plugins/omdsh-dev--dsh-toolkit--packages-dsh-tool-schema/INSIGHT.md)

[![GitHub ★ 33](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=33&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/omdsh-dev/dsh-toolkit)

> **用途**：在 DSH 会话里生成小型配置或结构化结果的开发者，可核对具体失败字段。

> **亮点**：注册验证和错误路径工具，使会话内可重复定位结构问题，同时让部分支持与完整通过有可辨字段。[Q01](../../plugins/omdsh-dev--dsh-toolkit--packages-dsh-tool-schema/INSIGHT.md#research-q01) [Q02](../../plugins/omdsh-dev--dsh-toolkit--packages-dsh-tool-schema/INSIGHT.md#research-q02)

> **思考**：远程 ref 不受支持，子集模式的 valid=null 不能视为通过。模式检查失败也可能来自 worker 未能完成。[Q02](../../plugins/omdsh-dev--dsh-toolkit--packages-dsh-tool-schema/INSIGHT.md#research-q02)

> **建议**：可给 Agent 输出受限状态时的明确处理动作，再用一个支持与一个远程引用的相同案例确认是否减少误判通过。[Q03](../../plugins/omdsh-dev--dsh-toolkit--packages-dsh-tool-schema/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/omdsh-dev--dsh-toolkit--packages-dsh-tool-schema/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1374007757-plugins-dsh-semi-ui-showcase-plugin"></a>

## [DSH Semi UI Showcase](../../plugins/fnosp--fnos-dsh--plugins-dsh-semi-ui-showcase-plugin/INSIGHT.md)

[![GitHub ★ 132](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=132&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/FNOSP/fnos-dsh) [![npm 30d 2,903](https://img.shields.io/static/v1?label=npm+30d&message=2%2C903&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@tnnevol/dsh-semi-ui-showcase) [![最新发布 2026-12-02](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-02&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@tnnevol/dsh-semi-ui-showcase)

> **用途**：开发者需在宿主环境核对主题、共享组件与浮层。

> **亮点**：组件示例可在同一 DSH Web 宿主主题下切换检查。[Q01](../../plugins/fnosp--fnos-dsh--plugins-dsh-semi-ui-showcase-plugin/INSIGHT.md#research-q01) [Q02](../../plugins/fnosp--fnos-dsh--plugins-dsh-semi-ui-showcase-plugin/INSIGHT.md#research-q02)

> **思考**：改动写入宿主主题，示例状态与业务插件真实状态需各自验收。[Q02](../../plugins/fnosp--fnos-dsh--plugins-dsh-semi-ui-showcase-plugin/INSIGHT.md#research-q02) [Q03](../../plugins/fnosp--fnos-dsh--plugins-dsh-semi-ui-showcase-plugin/INSIGHT.md#research-q03)

> **建议**：用相同组件和验收项对照集中总览与真实页面逐个检查的耗时和覆盖。[Q04](../../plugins/fnosp--fnos-dsh--plugins-dsh-semi-ui-showcase-plugin/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/fnosp--fnos-dsh--plugins-dsh-semi-ui-showcase-plugin/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333122965-root"></a>

## [DSH Sentinel](../../plugins/fuhefei--dsh-sentinel/INSIGHT.md)

[![GitHub ★ 25](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=25&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/fuhefei/dsh-sentinel) [![npm 30d 2,828](https://img.shields.io/static/v1?label=npm+30d&message=2%2C828&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-sentinel) [![最新发布 2026-11-13](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-13&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-sentinel)

> **用途**：一个获授权的内部任务完成后，操作者希望另外一个测试会话能看到过去一轮的结果状态。

> **亮点**：接受真实宿主完成事件并按会话投递一条可识别通知，减少反复检查，见 [Q01](../../plugins/fuhefei--dsh-sentinel/INSIGHT.md#research-q01)、[Q02](../../plugins/fuhefei--dsh-sentinel/INSIGHT.md#research-q02)。

> **思考**：投递可能重复，后台会话可恢复，部分探针执行不由只读说明隔离，外部通知另有数据路径，见 [Q02](../../plugins/fuhefei--dsh-sentinel/INSIGHT.md#research-q02)、[Q03](../../plugins/fuhefei--dsh-sentinel/INSIGHT.md#research-q03)。

> **建议**：先对照人工检查与持久事件通知在重复、漏报和停用状态上的差异，见 [Q04](../../plugins/fuhefei--dsh-sentinel/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/fuhefei--dsh-sentinel/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1443522944-root"></a>

## [DSH Session Messaging](../../plugins/tonyzdev--dsh-session-messaging/INSIGHT.md)

[![GitHub ★ 107](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=107&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/tonyzdev/dsh-session-messaging)

> **用途**：软件维护人要把当前变更的具体问题或后续任务交给另一个已有 DSH 会话。

> **亮点**：[Q01](../../plugins/tonyzdev--dsh-session-messaging/INSIGHT.md#research-q01) 识别顶层会话并按 ID 定址，[Q02](../../plugins/tonyzdev--dsh-session-messaging/INSIGHT.md#research-q02) 在宿主原有轮次中保留代理来源，[Q03](../../plugins/tonyzdev--dsh-session-messaging/INSIGHT.md#research-q03) 支持独立起步。

> **思考**：[Q02](../../plugins/tonyzdev--dsh-session-messaging/INSIGHT.md#research-q02) 回执与持久化或回复之间仍有间隔，[Q04](../../plugins/tonyzdev--dsh-session-messaging/INSIGHT.md#research-q04) 的跨工作区配置和显示限制影响实际使用边界。

> **建议**：[Q05](../../plugins/tonyzdev--dsh-session-messaging/INSIGHT.md#research-q05) 同工作区对照中，接收会话可用来源 ID 返回结果，可能减少人工转述和找回来源的时间。

[查看完整分析](../../plugins/tonyzdev--dsh-session-messaging/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1441679698-root"></a>

## [DSH Session Superagent](../../plugins/mycf711--dsh-session-superagent/INSIGHT.md)

[![GitHub ★ 58](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=58&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/MYCF711/dsh-session-superagent) [![npm 30d 40,280](https://img.shields.io/static/v1?label=npm+30d&message=40%2C280&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-session-superagent) [![最新发布 2026-12-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-session-superagent)

> **用途**：希望对已有权限的仓库事项做辅助筛选与交接的团队。

> **亮点**：[Q01](../../plugins/mycf711--dsh-session-superagent/INSIGHT.md#research-q01) 和 [Q02](../../plugins/mycf711--dsh-session-superagent/INSIGHT.md#research-q02) 将已有工作项和会话状态联系起来。

> **思考**：[Q02](../../plugins/mycf711--dsh-session-superagent/INSIGHT.md#research-q02) 与 [Q03](../../plugins/mycf711--dsh-session-superagent/INSIGHT.md#research-q03) 的投递和业务完成证据须分别取。

> **建议**：[Q04](../../plugins/mycf711--dsh-session-superagent/INSIGHT.md#research-q04) 试验回执能否减少重复追查。

[查看完整分析](../../plugins/mycf711--dsh-session-superagent/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1339293057-root"></a>

## [DSH Sidenote](../../plugins/g-yixuan--dsh-sidenote/INSIGHT.md)

[![GitHub ★ 42](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=42&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/g-yixuan/dsh-sidenote) [![npm 30d 6,840](https://img.shields.io/static/v1?label=npm+30d&message=6%2C840&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-sidenote) [![最新发布 2026-11-08](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-08&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-sidenote)

> **用途**：适合需要在 DSH 评审长方案时局部追问并把结论带回主线的人，见 [Q01](../../plugins/g-yixuan--dsh-sidenote/INSIGHT.md#research-q01)。

> **亮点**：把支线继承、原文批注和选择性回流接进同一评审流程，见 [Q01](../../plugins/g-yixuan--dsh-sidenote/INSIGHT.md#research-q01) 与 [Q02](../../plugins/g-yixuan--dsh-sidenote/INSIGHT.md#research-q02)。

> **思考**：侧聊有仅快照退路，等待提交失败也需回查宿主消息，见 [Q01](../../plugins/g-yixuan--dsh-sidenote/INSIGHT.md#research-q01) 与 [Q02](../../plugins/g-yixuan--dsh-sidenote/INSIGHT.md#research-q02)。

> **建议**：显示实际继承边界与最终回流内容，比较能否减少错引，见 [Q05](../../plugins/g-yixuan--dsh-sidenote/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/g-yixuan--dsh-sidenote/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1331636953-packages-dsh-skill-explorer"></a>

## [DSH Skill Explorer](../../plugins/zhu1090093659--dsh-web--packages-dsh-skill-explorer/INSIGHT.md)

[![GitHub ★ 10,868](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=10%2C868&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zhu1090093659/dsh-web) [![npm 30d 93,074](https://img.shields.io/static/v1?label=npm+30d&message=93%2C074&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-client-ui-skill-explorer) [![最新发布 2026-12-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-client-ui-skill-explorer)

> **用途**：适合在多个 DSH 项目之间维护或排查同名技能来源的开发者。

> **亮点**：[Q01](../../plugins/zhu1090093659--dsh-web--packages-dsh-skill-explorer/INSIGHT.md#research-q01) 的文件与注册表合并让来源可查。[Q02](../../plugins/zhu1090093659--dsh-web--packages-dsh-skill-explorer/INSIGHT.md#research-q02) 将导入冲突、写入与删除回执区分。

> **思考**：[Q02](../../plugins/zhu1090093659--dsh-web--packages-dsh-skill-explorer/INSIGHT.md#research-q02) 的面板提供者开关不能证明宿主已停止调用，批量导入也没有统一撤回。[Q03](../../plugins/zhu1090093659--dsh-web--packages-dsh-skill-explorer/INSIGHT.md#research-q03) 的共享部署与客户端遥测需独立核对。

> **建议**：[Q04](../../plugins/zhu1090093659--dsh-web--packages-dsh-skill-explorer/INSIGHT.md#research-q04) 提出并列展示目标根和真实调用以减少误停用，需比较错误预测与回退时间。

[查看完整分析](../../plugins/zhu1090093659--dsh-web--packages-dsh-skill-explorer/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334303719-root"></a>

## [DSH Skill Hub](../../plugins/cheshireez--dsh-skill-hub/INSIGHT.md)

[![GitHub ★ 39](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=39&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/cheshireez/dsh-skill-hub) [![npm 30d 8,875](https://img.shields.io/static/v1?label=npm+30d&message=8%2C875&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-skill-hub) [![最新发布 2026-11-09](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-09&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-skill-hub)

> **用途**：经常维护多套 Skill 的 DSH 用户可在设置和侧栏查看来源并管理安装。

> **亮点**：[Q01](../../plugins/cheshireez--dsh-skill-hub/INSIGHT.md#research-q01) 与 [Q02](../../plugins/cheshireez--dsh-skill-hub/INSIGHT.md#research-q02) 显示，来源、审核和回收被放在同一管理流程。

> **思考**：[Q02](../../plugins/cheshireez--dsh-skill-hub/INSIGHT.md#research-q02) 显示首次导入仍可能按移动 ref 下载，记录的 SHA 不必然证明字节；[Q03](../../plugins/cheshireez--dsh-skill-hub/INSIGHT.md#research-q03) 也显示阻断前可能已移走旧占位。

> **建议**：[Q04](../../plugins/cheshireez--dsh-skill-hub/INSIGHT.md#research-q04) 比较多版本管理的人工返工。若追溯与撤销耗时高于手工 Git，放弃假设。

[查看完整分析](../../plugins/cheshireez--dsh-skill-hub/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334830521-root"></a>

## [DSH Skills Manager](../../plugins/michengai--dsh-skills-manager/INSIGHT.md)

[![GitHub ★ 650](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=650&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/MichengAI/dsh-skills-manager) [![npm 30d 117,369](https://img.shields.io/static/v1?label=npm+30d&message=117%2C369&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@michengai/dsh-skills-manager) [![最新发布 2026-12-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@michengai/dsh-skills-manager)

> **用途**：维护多个预设的 DSH 用户要更新一个已知来源的技能，确认真正生效的定义以及失败时能恢复的文件和记录。

> **亮点**：将真实技能来源、预设、仓库和更新记录集中到同一个管理路径；按内容签名与备份保留可审阅变更。有限的链接支持方便已管理跨盘路径的人使用。[Q01](../../plugins/michengai--dsh-skills-manager/INSIGHT.md#research-q01) [Q04](../../plugins/michengai--dsh-skills-manager/INSIGHT.md#research-q04)

> **思考**：停用可向 Git 工作传递取消，仍存在清理失败和状态提交边缘。对同名技能还应查真实 provider；路径能浏览也不证明任何挂载场景可更新。[Q02](../../plugins/michengai--dsh-skills-manager/INSIGHT.md#research-q02) [Q03](../../plugins/michengai--dsh-skills-manager/INSIGHT.md#research-q03)

> **建议**：把预览签名、来源与真实管理前后状态结合到一份回执，可能减少手工错认和无效重试。用同名技能和一次受控终止验证。[Q05](../../plugins/michengai--dsh-skills-manager/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/michengai--dsh-skills-manager/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1431748006-root"></a>

## [DSH Soul](../../plugins/icyaaaww--dsh-soul/INSIGHT.md)

[![GitHub ★ 129](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=129&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/icyaaaww/dsh-soul) [![npm 30d 6,887](https://img.shields.io/static/v1?label=npm+30d&message=6%2C887&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-soul) [![最新发布 2026-12-04](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-04&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-soul)

> **用途**：长任务跨 DSH 会话时，需要接续上次的决定、约束与产物。

> **亮点**：本地约束和决定可从项目卡片进入下一轮，疑问可回到事件原文核查。[Q01](../../plugins/icyaaaww--dsh-soul/INSIGHT.md#research-q01) [Q02](../../plugins/icyaaaww--dsh-soul/INSIGHT.md#research-q02)

> **思考**：不同宿主的事件参数和数据库路由可能影响记录完整性与隔离，卡片和引用也会消耗上下文。[Q02](../../plugins/icyaaaww--dsh-soul/INSIGHT.md#research-q02) [Q04](../../plugins/icyaaaww--dsh-soul/INSIGHT.md#research-q04)

> **建议**：将小卡片与原文定位结合可能降低交接漏读；用相同模型和任务对照交接笔记验证。[Q01](../../plugins/icyaaaww--dsh-soul/INSIGHT.md#research-q01) [Q04](../../plugins/icyaaaww--dsh-soul/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/icyaaaww--dsh-soul/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1429667106-root"></a>

## [DSH STM32 固件工具](../../plugins/jingyu-er--dsh-stm32/INSIGHT.md)

[![GitHub ★ 40](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=40&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/JingYu-er/dsh-stm32) [![npm 30d 2,935](https://img.shields.io/static/v1?label=npm+30d&message=2%2C935&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-stm32) [![最新发布 2026-11-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-stm32)

> **用途**：在普通 STM32 开发板项目中反复配置、生成和编译的固件开发者，可用宿主工具处理前置检查与配置。

> **亮点**：把单文件配置变更绑定到固定计划，从同一宿主报出构建与设备相关检查结果。[Q01](../../plugins/jingyu-er--dsh-stm32/INSIGHT.md#research-q01) [Q02](../../plugins/jingyu-er--dsh-stm32/INSIGHT.md#research-q02)

> **思考**：配置回滚不涵盖生成代码和设备状态，后台任务提交和硬件写入各需补核最终结果。[Q02](../../plugins/jingyu-er--dsh-stm32/INSIGHT.md#research-q02) [Q03](../../plugins/jingyu-er--dsh-stm32/INSIGHT.md#research-q03)

> **建议**：在配置和构建证据间加入目标和产物绑定，可能降低把旧固件当成本轮输出的错误。[Q03](../../plugins/jingyu-er--dsh-stm32/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/jingyu-er--dsh-stm32/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1450958419-root"></a>

## [DSH Studio](../../plugins/marsken88--dsh-studio/INSIGHT.md)

[![GitHub ★ 41](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=41&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/marsken88/dsh-studio) [![npm 30d 47,773](https://img.shields.io/static/v1?label=npm+30d&message=47%2C773&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@marsken/dsh-studio) [![最新发布 2026-12-07](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-07&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@marsken/dsh-studio)

> **用途**：多位专家合作且任务有前后顺序的团队。[Q01](../../plugins/marsken88--dsh-studio/INSIGHT.md#research-q01)

> **亮点**：把在办量计入轮转份额，同时排除前置未完成的卡。[Q01](../../plugins/marsken88--dsh-studio/INSIGHT.md#research-q01)

> **思考**：投递方式不能证明结论回填，前置引用缺失也会阻塞。[Q02](../../plugins/marsken88--dsh-studio/INSIGHT.md#research-q02)

> **建议**：同时核对首单等待和回填情况或能识别无效调度。[Q03](../../plugins/marsken88--dsh-studio/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/marsken88--dsh-studio/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1425006726-root"></a>

## [DSH Subagent](../../plugins/1373700184--dsh-subagent/INSIGHT.md)

[![npm 30d 33](https://img.shields.io/static/v1?label=npm+30d&message=33&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-subagent) [![最新发布 2026-08-20](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-20&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-subagent)

> **用途**：DSH 会话需要把独立任务委派给已安装外部 CLI 的使用者。

> **亮点**：[Q01](../../plugins/1373700184--dsh-subagent/INSIGHT.md#research-q01) 将多个 CLI 作为宿主 provider；[Q02](../../plugins/1373700184--dsh-subagent/INSIGHT.md#research-q02) 加入模型回退和并发调度，效果尚未对照。

> **思考**：[Q03](../../plugins/1373700184--dsh-subagent/INSIGHT.md#research-q03) 默认绕过权限且文件系统错误时并发门控退化，不能把委派视作隔离执行。

> **建议**：[Q05](../../plugins/1373700184--dsh-subagent/INSIGHT.md#research-q05) 建议先显示实际后端和权限并确认，需检验误授权与疲劳。

[查看完整分析](../../plugins/1373700184--dsh-subagent/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1439981016-root"></a>

## [DSH Submodel](../../plugins/angel291592--dsh-submodel/INSIGHT.md)

[![GitHub ★ 55](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=55&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/angel291592/dsh-submodel) [![npm 30d 2,818](https://img.shields.io/static/v1?label=npm+30d&message=2%2C818&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-submodel) [![最新发布 2026-12-03](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-03&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-submodel)

> **用途**：将独立可核验的任务委派给模型，并核对主会话与子代理开销。

> **亮点**：将执行和专家等路由配置应用到官方子代理请求，未回执时分开处理。[Q01](../../plugins/angel291592--dsh-submodel/INSIGHT.md#research-q01) [Q02](../../plugins/angel291592--dsh-submodel/INSIGHT.md#research-q02)

> **思考**：监测阈值、宿主回执和实际供应商费用不同，重试也会额外调用。[Q02](../../plugins/angel291592--dsh-submodel/INSIGHT.md#research-q02) [Q03](../../plugins/angel291592--dsh-submodel/INSIGHT.md#research-q03)

> **建议**：围绕可核对任务配置路由可能省模型工作，但必须测准确与总成本。[Q03](../../plugins/angel291592--dsh-submodel/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/angel291592--dsh-submodel/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1367482095-root"></a>

## [DSH Super Code](../../plugins/artlexyoung--dsh-super-code/INSIGHT.md)

[![GitHub ★ 21](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=21&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ArtlexYoung/dsh-super-code) [![npm 30d 3,311](https://img.shields.io/static/v1?label=npm+30d&message=3%2C311&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-super-code) [![最新发布 2026-10-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-super-code)

> **用途**：有多步骤编码或需要多个专家的 DSH 用户；基线是单代理加人工任务管理。[Q01](../../plugins/artlexyoung--dsh-super-code/INSIGHT.md#research-q01)

> **亮点**：把任务记忆、专家分工与版本绑定结果组织进编码流程。[Q01](../../plugins/artlexyoung--dsh-super-code/INSIGHT.md#research-q01) [Q02](../../plugins/artlexyoung--dsh-super-code/INSIGHT.md#research-q02)

> **思考**：reviewable 不证明代码正确或硬预算受控，严格删除保护也仅覆盖识别的工具命令。[Q02](../../plugins/artlexyoung--dsh-super-code/INSIGHT.md#research-q02) [Q03](../../plugins/artlexyoung--dsh-super-code/INSIGHT.md#research-q03)

> **建议**：未验证假设：成员自报与独立验证结果并列可降低误接收，须对照现有 binding 和 checks 字段。[Q05](../../plugins/artlexyoung--dsh-super-code/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/artlexyoung--dsh-super-code/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1445998344-root"></a>

## [DSH Super Kanban](../../plugins/topmindspace--dsh-super-kanban/INSIGHT.md)

[![GitHub ★ 113](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=113&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/topmindspace/dsh-super-kanban) [![npm 30d 3,396](https://img.shields.io/static/v1?label=npm+30d&message=3%2C396&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-super-kanban) [![最新发布 2026-11-17](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-17&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-super-kanban)

> **用途**：同时维护多个 DSH 会话的操作员，可集中看任务来源、轮次结束和待验收项。

> **亮点**：将主会话的结束事件和历史扫描收敛成带来源的待验收队列. 用户可回到会话核对交付。[Q01](../../plugins/topmindspace--dsh-super-kanban/INSIGHT.md#research-q01)

> **思考**：轮次结束不是验收完成。新状态自动扫描和 AI 默认打开，还须核对所读范围、宿主模型的去向及内部实际重试。[Q01](../../plugins/topmindspace--dsh-super-kanban/INSIGHT.md#research-q01) [Q03](../../plugins/topmindspace--dsh-super-kanban/INSIGHT.md#research-q03)

> **建议**：用带来源序号的轮次结束提醒，可降低并行会话漏验收。对照人工列表记录漏看与错误通过，只有后者未上升且总人时下降才支持。[Q04](../../plugins/topmindspace--dsh-super-kanban/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/topmindspace--dsh-super-kanban/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1331636953-packages-dsh-task-board"></a>

## [DSH Task Board](../../plugins/zhu1090093659--dsh-web--packages-dsh-task-board/INSIGHT.md)

[![GitHub ★ 10,876](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=10%2C876&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zhu1090093659/dsh-web) [![npm 30d 67,931](https://img.shields.io/static/v1?label=npm+30d&message=67%2C931&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-client-ui-task-board) [![最新发布 2026-12-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-client-ui-task-board)

> **用途**：开发者可把反复出现的回归检查从消息转成待确认任务。[Q01](../../plugins/zhu1090093659--dsh-web--packages-dsh-task-board/INSIGHT.md#research-q01)

> **亮点**：从草稿、持久卡片到运行会话都有可检查的交接点，方便定位任务卡在哪一步。[Q01](../../plugins/zhu1090093659--dsh-web--packages-dsh-task-board/INSIGHT.md#research-q01)[Q02](../../plugins/zhu1090093659--dsh-web--packages-dsh-task-board/INSIGHT.md#research-q02)

> **思考**：父任务结论可以写成没有独立会话的子记录，历史不可读也可能结算失败。验收时必须检查实际产物。[Q03](../../plugins/zhu1090093659--dsh-web--packages-dsh-task-board/INSIGHT.md#research-q03)

> **建议**：可给结算状态补上结果来源与原件入口，比较误判和重复运行次数。[Q04](../../plugins/zhu1090093659--dsh-web--packages-dsh-task-board/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/zhu1090093659--dsh-web--packages-dsh-task-board/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333732838-root"></a>

## [DSH Taskboard](../../plugins/shengsheng90--dsh-taskboard/INSIGHT.md)

[![GitHub ★ 324](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=324&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/shengsheng90/DSH-taskboard) [![npm 30d 1,230](https://img.shields.io/static/v1?label=npm+30d&message=1%2C230&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@shengsheng/dsh-taskboard) [![最新发布 2026-10-13](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-13&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@shengsheng/dsh-taskboard)

> **用途**：需要跨会话管理本地项目的 DSH 操作者，可跟踪任务要求、claim与人工review，成果仍需独立验收。

> **亮点**：[Q01](../../plugins/shengsheng90--dsh-taskboard/INSIGHT.md#research-q01) 把持久任务、owner认领、宿主原生会话和人工review接在一起，比聊天便签多了可拒绝的竞争与版本边界。 [Q02](../../plugins/shengsheng90--dsh-taskboard/INSIGHT.md#research-q02) 仍保留宿主执行归属，工作流仅指导而非自动引擎。

> **思考**：[Q02](../../plugins/shengsheng90--dsh-taskboard/INSIGHT.md#research-q02) human actor是入口信任约定，不能约束已获CLI/数据库能力的进程；Goal complete与非空验证文本不证明成果合格，SQLite事务也不包外部副作用。

> **建议**：[Q04](../../plugins/shengsheng90--dsh-taskboard/INSIGHT.md#research-q04) 提出版本、产物和真实验证记录绑定的验收包，检验能否减少误接受；相对现有human review新增可核材料，而非另设状态标签。

[查看完整分析](../../plugins/shengsheng90--dsh-taskboard/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334866577-root"></a>

## [DSH Taskboard](../../plugins/cloader--dsh-taskboard/INSIGHT.md)

[![GitHub ★ 78](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=78&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/cloader/dsh-taskboard) [![npm 30d 6,697](https://img.shields.io/static/v1?label=npm+30d&message=6%2C697&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-taskboard) [![最新发布 2026-11-03](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-03&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-taskboard)

> **用途**：需要把DSH多项目任务、执行记录与人验收集中管理的个人或可信协作环境。

> **亮点**：[Q01](../../plugins/cloader--dsh-taskboard/INSIGHT.md#research-q01) 将Agent提交与人完成分开；[Q02](../../plugins/cloader--dsh-taskboard/INSIGHT.md#research-q02) 将持久队列和执行生命周期接到同一台账。

> **思考**：[Q03](../../plugins/cloader--dsh-taskboard/INSIGHT.md#research-q03) worktree靠路径纪律，降级可在主目录运行；[Q02](../../plugins/cloader--dsh-taskboard/INSIGHT.md#research-q02) 停插件不等于停止Agent。

> **建议**：[Q05](../../plugins/cloader--dsh-taskboard/INSIGHT.md#research-q05) 强制隔离任务降级前确认是否减少误写需对照等待代价。

[查看完整分析](../../plugins/cloader--dsh-taskboard/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1437083201-dsh-plugin"></a>

## [DSH Team Control](../../plugins/hunmer--dsh-team-control--dsh-plugin/INSIGHT.md)

[![GitHub ★ 58](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=58&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/hunmer/dsh-team-control) [![npm 30d 5,364](https://img.shields.io/static/v1?label=npm+30d&message=5%2C364&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-team-control) [![最新发布 2026-11-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-team-control)

> **用途**：需要多子会话交付的 DSH 使用者。

> **亮点**：[Q01](../../plugins/hunmer--dsh-team-control--dsh-plugin/INSIGHT.md#research-q01) 与 [Q02](../../plugins/hunmer--dsh-team-control--dsh-plugin/INSIGHT.md#research-q02) 把队员身份与任务节点接入工具。

> **思考**：[Q02](../../plugins/hunmer--dsh-team-control--dsh-plugin/INSIGHT.md#research-q02) 和 [Q03](../../plugins/hunmer--dsh-team-control--dsh-plugin/INSIGHT.md#research-q03) 的派发失败与权限下发不能由表面的状态替代验收。

> **建议**：[Q04](../../plugins/hunmer--dsh-team-control--dsh-plugin/INSIGHT.md#research-q04) 测试联合回执能否减少查证。

[查看完整分析](../../plugins/hunmer--dsh-team-control--dsh-plugin/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1337147937-root"></a>

## [DSH Teamflow](../../plugins/michaelshii--dsh-plugin-teamflow/INSIGHT.md)

[![GitHub ★ 24](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=24&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/MichaelShii/dsh-plugin-teamflow) [![npm 30d 2,899](https://img.shields.io/static/v1?label=npm+30d&message=2%2C899&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-teamflow) [![最新发布 2026-11-18](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-18&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-teamflow)

> **用途**：希望按角色组织需求、计划和执行的项目维护者

> **亮点**：在 DSH 建立团队流水线并返回运行标识。 [Q01](../../plugins/michaelshii--dsh-plugin-teamflow/INSIGHT.md#research-q01)

> **思考**：复杂模式可能额外占用模型用量。[Q02](../../plugins/michaelshii--dsh-plugin-teamflow/INSIGHT.md#research-q02)

> **建议**：按同一需求比较回执、耗时和失败处理。[Q03](../../plugins/michaelshii--dsh-plugin-teamflow/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/michaelshii--dsh-plugin-teamflow/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1338572270-root"></a>

## [DSH Thinking Levels](../../plugins/drscrewdriver--dsh-thinking-levels/INSIGHT.md)

[![GitHub ★ 30](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=30&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/drscrewdriver/dsh-thinking-levels) [![npm 30d 55,409](https://img.shields.io/static/v1?label=npm+30d&message=55%2C409&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-thinking-levels) [![最新发布 2026-11-19](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-19&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-thinking-levels)

> **用途**：工程任务包含简单工具步骤和复杂分析，用户希望减少手工切换推理档位。

> **亮点**：[Q01](../../plugins/drscrewdriver--dsh-thinking-levels/INSIGHT.md#research-q01) [Q02](../../plugins/drscrewdriver--dsh-thinking-levels/INSIGHT.md#research-q02) 将模型支持、工具活动和用户意图组合到宿主步骤前调度。

> **思考**：[Q02](../../plugins/drscrewdriver--dsh-thinking-levels/INSIGHT.md#research-q02) 计划与真实参数可能不同，[Q03](../../plugins/drscrewdriver--dsh-thinking-levels/INSIGHT.md#research-q03) 估算也不等于结算。

> **建议**：[Q04](../../plugins/drscrewdriver--dsh-thinking-levels/INSIGHT.md#research-q04) 并列报告意图、计划和实际档位，验证能否减少人工纠错。

[查看完整分析](../../plugins/drscrewdriver--dsh-thinking-levels/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335954169-root"></a>

## [DSH Toolbox UI](../../plugins/imzl-zl--dsh-toolbox-ui/INSIGHT.md)

[![GitHub ★ 45](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=45&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Imzl-zl/dsh-toolbox-ui) [![npm 30d 4,831](https://img.shields.io/static/v1?label=npm+30d&message=4%2C831&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-toolbox-ui) [![最新发布 2026-11-07](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-07&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-toolbox-ui)

> **用途**：管理多个 DSH 工作区的用户可在会话旁核对 MCP、技能和工具加载。

> **亮点**：[Q01](../../plugins/imzl-zl--dsh-toolbox-ui/INSIGHT.md#research-q01) 工作区工具页结合宿主注册表和已跟踪会话，帮助定位不同范围的已注册工具。[Q02](../../plugins/imzl-zl--dsh-toolbox-ui/INSIGHT.md#research-q02) 按 Agent 延迟提供 schema。

> **思考**：[Q02](../../plugins/imzl-zl--dsh-toolbox-ui/INSIGHT.md#research-q02) 工具页并集不能代表当前 Agent 的准入，读取视图失败可退回宿主全量呈现。[Q03](../../plugins/imzl-zl--dsh-toolbox-ui/INSIGHT.md#research-q03) reveal 会把有效配置值送到浏览器。

> **建议**：[Q04](../../plugins/imzl-zl--dsh-toolbox-ui/INSIGHT.md#research-q04) 把工作区并集和当前 Agent 准入分别标注，可能减少范围误判。

[查看完整分析](../../plugins/imzl-zl--dsh-toolbox-ui/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1327795364-root"></a>

## [DSH Toolkit](../../plugins/omdsh-dev--dsh-toolkit/INSIGHT.md)

[![GitHub ★ 33](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=33&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/omdsh-dev/dsh-toolkit)

> **用途**：在一个 DSH profile 经常处理 CSV、JSON 和文本的用户，可将多个工具一起挂载，固定它们的版本组合。

> **亮点**：把逐个安装的事项压缩为一次 profile 接入，同时为注册冲突加入逆序释放路径。各数据工具的计算逻辑来自包内子组件。[Q01](../../plugins/omdsh-dev--dsh-toolkit/INSIGHT.md#research-q01) [Q02](../../plugins/omdsh-dev--dsh-toolkit/INSIGHT.md#research-q02)

> **思考**：只要一个子包注册报错，集合就停止加载。释放失败会被忽略，报错里的回滚数量不能证明工具目录恢复原状。[Q02](../../plugins/omdsh-dev--dsh-toolkit/INSIGHT.md#research-q02)

> **建议**：可在接入前预报工具名称冲突，失败后把释放成功和实际残留分别列出。需用注入错误的同条件对照检查诊断是否变快。[Q04](../../plugins/omdsh-dev--dsh-toolkit/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/omdsh-dev--dsh-toolkit/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333111893-root"></a>

## [DSH TUI](../../plugins/ccch1mneyyy--dsh-tui/INSIGHT.md)

[![GitHub ★ 9,314](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=9%2C314&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ccch1mneyyy/dsh-TUI) [![npm 30d 68,343](https://img.shields.io/static/v1?label=npm+30d&message=68%2C343&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@deepseek-harness-tui/dsh-tui) [![最新发布 2026-12-15](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-15&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@deepseek-harness-tui/dsh-tui)

> **用途**：需在升级后恢复旧工作区并更换预设的终端用户。[Q01](../../plugins/ccch1mneyyy--dsh-tui/INSIGHT.md#research-q01)

> **亮点**：恢复时先读会话选择，再按实际名单解析旧名，保留仍然可用的原名。[Q02](../../plugins/ccch1mneyyy--dsh-tui/INSIGHT.md#research-q02)

> **思考**：已有轮次时保存的新默认值只影响今后选择，当前工具仍要另查。[Q02](../../plugins/ccch1mneyyy--dsh-tui/INSIGHT.md#research-q02) ACP 仅支持续接时，历史可能不完整。[Q04](../../plugins/ccch1mneyyy--dsh-tui/INSIGHT.md#research-q04)

> **建议**：并列显示运行预设和未来默认或可降低重启误判。[Q03](../../plugins/ccch1mneyyy--dsh-tui/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/ccch1mneyyy--dsh-tui/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333100390-root"></a>

## [DSH Turn Rewind](../../plugins/anionex--dsh-turn-rewind/INSIGHT.md)

[![GitHub ★ 138](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=138&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Anionex/dsh-turn-rewind) [![npm 30d 4,502](https://img.shields.io/static/v1?label=npm+30d&message=4%2C502&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@anionex/dsh-turn-rewind) [![最新发布 2026-10-18](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-18&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@anionex/dsh-turn-rewind)

> **用途**：适合在一个工作目录中连续让Agent改文件、又需要撤回某次请求的开发者。合格结果是恢复该消息前被管理路径的内容，并可新建截至前一轮的会话；原会话保留。简单办法是事前手工提交或复制目录，再分别重开对话。作者用消息按钮减少两类状态人工对齐，但这不等于数据库、外部服务或忽略文件也被恢复。

> **亮点**：依据 [Q02](../../plugins/anionex--dsh-turn-rewind/INSIGHT.md#research-q02) 和 [Q03](../../plugins/anionex--dsh-turn-rewind/INSIGHT.md#research-q03)，它把消息锚点、短期会话计划、写前救援与恢复后校验串成持久生命周期。相对手工提交再分别重开对话，增量是两个状态的显式编排以及路径级防过期检查；普通目录CAS与Git对象复用均为既有技术的组合，不宣称原创。该贡献成立于所需路径确实被捕获、存储可用且用户能核对计划时，不能外推成环境级事务回滚或保证节时。

> **思考**：[Q04](../../plugins/anionex--dsh-turn-rewind/INSIGHT.md#research-q04)指出检查点管理集合小于整个工作环境，超限跳过文案与安全契约不一致，外部状态和忽略路径也不会回退。救援和journal是可核查保护而非绝对保证，恢复与回滚可能同时失败；试用应先检查覆盖清单和独立备份，否则“回到请求前”的心理模型会超过机制承诺。

> **建议**：[Q08](../../plugins/anionex--dsh-turn-rewind/INSIGHT.md#research-q08)提出未验证的检查点覆盖差集契约，先将任务涉及路径与已管理、跳过和排除项对照，再允许用户明确选择恢复。它由超大文件跳过及非托管路径限制推导，相对现有变更预览增加的是“本次不能恢复什么”。在同目录放入普通、忽略及超大文件，对照两种预览下用户识别未恢复路径的正确率和操作时间；若误判率不下降或额外负担抵消收益，则否定此设计价值，不计为当前插件能力。

[查看完整分析](../../plugins/anionex--dsh-turn-rewind/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1339889691-root"></a>

## [DSH Usage Statistics](../../plugins/haoyueqin--dsh-usage-statistics-panel/INSIGHT.md)

[![GitHub ★ 28](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=28&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/HaoyueQin/dsh-usage-statistics-panel) [![npm 30d 2,116](https://img.shields.io/static/v1?label=npm+30d&message=2%2C116&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-usage-statistics-panel) [![最新发布 2026-10-20](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-20&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-usage-statistics-panel)

> **用途**：管理员需要查哪段时间和模型消耗较多。

> **亮点**：[Q01](../../plugins/haoyueqin--dsh-usage-statistics-panel/INSIGHT.md#research-q01) [Q02](../../plugins/haoyueqin--dsh-usage-statistics-panel/INSIGHT.md#research-q02) 统一实时、回放和面板的维度。

> **思考**：[Q03](../../plugins/haoyueqin--dsh-usage-statistics-panel/INSIGHT.md#research-q03) 计量口径与云账单、日志缺失相互独立。

> **建议**：[Q04](../../plugins/haoyueqin--dsh-usage-statistics-panel/INSIGHT.md#research-q04) 将背填覆盖和聚合窗口与图形并列，检验能否减少零值误读。

[查看完整分析](../../plugins/haoyueqin--dsh-usage-statistics-panel/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333370288-root"></a>

## [DSH Verification Receipt](../../plugins/030611--dsh-verification-receipt/INSIGHT.md)

[![GitHub ★ 4](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=4&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/030611/dsh-verification-receipt) [![npm 30d 905](https://img.shields.io/static/v1?label=npm+30d&message=905&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-verification-receipt) [![最新发布 2026-08-14](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-14&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-verification-receipt)

> **用途**：希望快速回看 Agent 轮次验证信号的开发者或审查者。

> **亮点**：[Q02](../../plugins/030611--dsh-verification-receipt/INSIGHT.md#research-q02) 将验证信号聚合为紧凑回执并保持主流程非等待写入。

> **思考**：[Q03](../../plugins/030611--dsh-verification-receipt/INSIGHT.md#research-q03) 状态不是独立验证，hash 不证明完整或不可篡改。

> **建议**：[Q05](../../plugins/030611--dsh-verification-receipt/INSIGHT.md#research-q05) 对照已有 unresolved 状态提供匿名回溯线索，须测误放行与隐私。

[查看完整分析](../../plugins/030611--dsh-verification-receipt/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333100071-root"></a>

## [DSH Vision Toolkit](../../plugins/anionex--dsh-vision-toolkit/INSIGHT.md)

[![GitHub ★ 962](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=962&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Anionex/dsh-vision-toolkit) [![npm 30d 12,465](https://img.shields.io/static/v1?label=npm+30d&message=12%2C465&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@anionex/dsh-vision-toolkit) [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@anionex/dsh-vision-toolkit)

> **用途**：文本模型用户需要在一组公开截图中找文字或目标时，可以查看定位结果和标注产物，再自己确认。 见 [Q01](../../plugins/anionex--dsh-vision-toolkit/INSIGHT.md#research-q01)。

> **亮点**：文本模型用户需要在一组公开截图中找文字或目标时，可以查看定位结果和标注产物，再自己确认。 Skill 和激活工具注册可先于运行时准备完成。视觉调用按需等待就绪，定位返回检查图片尺寸，Windows 受限工作区可使用独立并检查权限的产物目录。 见 [Q01](../../plugins/anionex--dsh-vision-toolkit/INSIGHT.md#research-q01) 与 [Q02](../../plugins/anionex--dsh-vision-toolkit/INSIGHT.md#research-q02)。

> **思考**：远端定位仍依赖配置服务，裁剪等本地调用则不要求视觉服务凭据。Windows 新增存储策略需要实际 ACL 和读回验证，坐标有效范围仅能约束格式。 见 [Q03](../../plugins/anionex--dsh-vision-toolkit/INSIGHT.md#research-q03)。

> **建议**：为消费定位结果增加原图与当前图片的版本一致性核对，测用错截图的比例。若正确率未改善或旧结果仍被同样采用，则否证方案。 见 [Q04](../../plugins/anionex--dsh-vision-toolkit/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/anionex--dsh-vision-toolkit/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1343926987-root"></a>

## [DSH VS Code Workbench](../../plugins/tingfeng347--dsh-vscode-workbench/INSIGHT.md)

[![GitHub ★ 28](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=28&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/tingfeng347/dsh-vscode-workbench) [![npm 30d 7,628](https://img.shields.io/static/v1?label=npm+30d&message=7%2C628&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-vscode-workbench) [![最新发布 2026-11-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-vscode-workbench)

> **用途**：开发者在同一 DSH 会话定位并核对一份项目文件。

> **亮点**：[Q01](../../plugins/tingfeng347--dsh-vscode-workbench/INSIGHT.md#research-q01) 宿主注册工作区 API，浏览器将工作台挂进主视图与侧栏。 相对原生聊天配独立编辑器和终端。，可以在宿主任务中集中完成入口选择和结果复核。

> **思考**：[Q02](../../plugins/tingfeng347--dsh-vscode-workbench/INSIGHT.md#research-q02) 未确认宿主部署的会话授权及失败后远端实际文件。

> **建议**：[Q04](../../plugins/tingfeng347--dsh-vscode-workbench/INSIGHT.md#research-q04) 用两个可丢弃工作区中的同名文件做对照，分别用工作台和独立编辑器找指定来源，记录正确路径、原文件内容与人工总耗时。假设显式并列会话标识与工作区根能降低误读；若未降低误读或需要更多人工核对，继续独立编辑器。先不启用 SSH 写入、替换或 Git 写操作。

[查看完整分析](../../plugins/tingfeng347--dsh-vscode-workbench/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1340266494-root"></a>

## [DSH VSCode Mode](../../plugins/lenonss--dsh_vscodemode/INSIGHT.md)

[![GitHub ★ 37](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=37&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Lenonss/DSH_VsCodeMode) [![npm 30d 12,817](https://img.shields.io/static/v1?label=npm+30d&message=12%2C817&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-vscode-mode) [![最新发布 2026-11-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-vscode-mode)

> **用途**：频繁用 DSH Web 改动已有项目文本的开发者，可以在对话旁打开文件并核对本轮差异。典型任务是保留一处修改、撤回另一处并核实磁盘状态。[Q01](../../plugins/lenonss--dsh_vscodemode/INSIGHT.md#research-q01)

> **亮点**：在官方侧栏接管文件后，把匹配的会话变更证据纳入同屏审查。官方 Undo 再检查活动会话、字节证据、工作区后端版本与读回结果；这些限制用于支持有条件的撤回。[Q01](../../plugins/lenonss--dsh_vscodemode/INSIGHT.md#research-q01) [Q02](../../plugins/lenonss--dsh_vscodemode/INSIGHT.md#research-q02)

> **思考**：审查记录存在时，历史原件或活动 provider 版本仍可能缺失。Keep 可只改审查库，跨端 Undo、材料投递和计划批准后的退出各有额外状态，界面一处已更新只能作为该阶段凭证。[Q02](../../plugins/lenonss--dsh_vscodemode/INSIGHT.md#research-q02) [Q03](../../plugins/lenonss--dsh_vscodemode/INSIGHT.md#research-q03)

> **建议**：待验证的设计是给写回和投递界面暴露可核对的阶段凭证，检验能否减少将中间状态误认成结案所导致的重复操作。[Q06](../../plugins/lenonss--dsh_vscodemode/INSIGHT.md#research-q06)

[查看完整分析](../../plugins/lenonss--dsh_vscodemode/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1462346037-packages-dsh-windows-superagent"></a>

## [DSH Windows SuperAgent](../../plugins/hiseax--dsh-windows-superagent--packages-dsh-windows-superagent/INSIGHT.md)

[![GitHub ★ 142](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=142&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/HiSeax/dsh-windows-superagent)

> **用途**：维护单个仓库且经常处理明确低复杂度请求的团队，想把事件、工单、进度和回复放在可查路径里。

> **亮点**：[Q01](../../plugins/hiseax--dsh-windows-superagent--packages-dsh-windows-superagent/INSIGHT.md#research-q01) 将多个来源类型变为同一工单模型，[Q03](../../plugins/hiseax--dsh-windows-superagent--packages-dsh-windows-superagent/INSIGHT.md#research-q03) 为调度、会话和回复保留独立状态。

> **思考**：[Q02](../../plugins/hiseax--dsh-windows-superagent--packages-dsh-windows-superagent/INSIGHT.md#research-q02) 的评估许可和宿主实际权限不同，完整宿主访问限制了可采用的部署范围。[Q04](../../plugins/hiseax--dsh-windows-superagent--packages-dsh-windows-superagent/INSIGHT.md#research-q04) 的外部投递也须由第三方回查。

> **建议**：[Q05](../../plugins/hiseax--dsh-windows-superagent--packages-dsh-windows-superagent/INSIGHT.md#research-q05) 提出一项待验证假设。限定低复杂度需求和明确身份，再持久跟踪工单，可能减少人工反复查询与重复通知。

[查看完整分析](../../plugins/hiseax--dsh-windows-superagent--packages-dsh-windows-superagent/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1342024605-root"></a>

## [DSH with ChatGPT](../../plugins/beforewave--dsh-with-chatgpt/INSIGHT.md)

[![GitHub ★ 63](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=63&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/BeforeWave/dsh-with-chatgpt) [![npm 30d 949](https://img.shields.io/static/v1?label=npm+30d&message=949&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@beforewave/dsh-with-chatgpt) [![最新发布 2026-10-23](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-23&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@beforewave/dsh-with-chatgpt)

> **用途**：作者面向希望从网页分析/小改动切到本地DSH持续执行并回查结果的开发者。见 [Q01](../../plugins/beforewave--dsh-with-chatgpt/INSIGHT.md#research-q01)。

> **亮点**：DSH会话/工作区适配、状态/历史面板及本地MCP生命周期是集成贡献，远程认证/工程工具核心在Agent Helm。见 [Q01](../../plugins/beforewave--dsh-with-chatgpt/INSIGHT.md#research-q01)、[Q03](../../plugins/beforewave--dsh-with-chatgpt/INSIGHT.md#research-q03)。

> **思考**：approval:false与Core源码边界使远程写授权尚未闭环；accepted/idle/cancelled不是独立任务验收或副作用回滚，省DSH token不能替代总成本对照。见 [Q02](../../plugins/beforewave--dsh-with-chatgpt/INSIGHT.md#research-q02)、[Q03](../../plugins/beforewave--dsh-with-chatgpt/INSIGHT.md#research-q03)。

> **建议**：验证稳定操作id的跨端委派回执能否减少断线重复与结果误判；Core已有等效机制即推翻新增必要性。见 [Q04](../../plugins/beforewave--dsh-with-chatgpt/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/beforewave--dsh-with-chatgpt/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1336092482-01-content"></a>

## [DSH Worktable](../../plugins/aisland-sjl--dsh-worktable--01-content/INSIGHT.md)

[![GitHub ★ 905](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=905&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Aisland-SJL/dsh-worktable)

> **用途**：在个人 DSH 环境并行处理多个项目时，把宿主会话、项目文件和页面预览放在一个工作区里。

> **亮点**：[Q01](../../plugins/aisland-sjl--dsh-worktable--01-content/INSIGHT.md#research-q01) 的首次引导和 [Q02](../../plugins/aisland-sjl--dsh-worktable--01-content/INSIGHT.md#research-q02) 的归属校验让项目、会话与当前产物引用集中到可停靠窗口。

> **思考**：[Q02](../../plugins/aisland-sjl--dsh-worktable--01-content/INSIGHT.md#research-q02) 能核验产物挂在哪个窗，内容修订仍需核对；[Q03](../../plugins/aisland-sjl--dsh-worktable--01-content/INSIGHT.md#research-q03) 终端与文件权限沿用宿主环境，项目切换没有资源隔离。

> **建议**：[Q04](../../plugins/aisland-sjl--dsh-worktable--01-content/INSIGHT.md#research-q04) 建议可见的内容摘要与人工验收关联，测试是否比当前绑定检查更能减少错版误认。

[查看完整分析](../../plugins/aisland-sjl--dsh-worktable--01-content/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1336092482-root"></a>

## [DSH Worktable](../../plugins/aisland-sjl--dsh-worktable/INSIGHT.md)

[![GitHub ★ 823](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=823&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Aisland-SJL/dsh-worktable)

> **用途**：多项目并行的 DSH 用户；基线是宿主原会话界面和外部文件工具。[Q01](../../plugins/aisland-sjl--dsh-worktable/INSIGHT.md#research-q01)

> **亮点**：把项目布局、会话与文件/终端窗格组织到工作区。[Q01](../../plugins/aisland-sjl--dsh-worktable/INSIGHT.md#research-q01)

> **思考**：认证保护路由而非操作系统沙箱；终端按宿主进程权限执行。[Q03](../../plugins/aisland-sjl--dsh-worktable/INSIGHT.md#research-q03)

> **建议**：未验证假设：显式布局清单和恢复预览可改善跨浏览器来源迁移，须对照现有持久化及人工备份。[Q05](../../plugins/aisland-sjl--dsh-worktable/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/aisland-sjl--dsh-worktable/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334170127-root"></a>

## [DSH 交互式终端入口](../../plugins/tomowang--dsh-tui/INSIGHT.md)

[![GitHub ★ 25](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=25&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/tomowang/dsh-tui) [![npm 30d 3,027](https://img.shields.io/static/v1?label=npm+30d&message=3%2C027&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@tomowang/dsh-tui) [![最新发布 2026-11-18](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-18&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@tomowang/dsh-tui)

> **用途**：已在终端维护项目、希望复用 DSH 会话的开发者

> **亮点**：TUI 直接接已有 Agent 和会话服务，可查看并恢复运行记录。 [Q01](../../plugins/tomowang--dsh-tui/INSIGHT.md#research-q01)

> **思考**：终端信号和持久化未试。[Q02](../../plugins/tomowang--dsh-tui/INSIGHT.md#research-q02)

> **建议**：比较窄屏和日常会话的恢复耗时。[Q03](../../plugins/tomowang--dsh-tui/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/tomowang--dsh-tui/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1331947773-root"></a>

## [DSH 差异查看器](../../plugins/lehhair--dsh-diff-viewer/INSIGHT.md)

[![GitHub ★ 24](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=24&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/lehhair/dsh-diff-viewer)

> **用途**：经常从 DSH Web 审阅文件修改的维护者

> **亮点**：插件在原工具卡片添加布局切换、上下文折叠和滚动窗口。 [Q01](../../plugins/lehhair--dsh-diff-viewer/INSIGHT.md#research-q01)

> **思考**：多插件优先级未实测。[Q02](../../plugins/lehhair--dsh-diff-viewer/INSIGHT.md#research-q02)

> **建议**：用两种窗口宽度比对键盘和原始文件。[Q03](../../plugins/lehhair--dsh-diff-viewer/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/lehhair--dsh-diff-viewer/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1355954142-plugins-dsh-dev-index"></a>

## [DSH 开发文档索引](../../plugins/klarkxy--dsh-plugins--plugins-dsh-dev-index/INSIGHT.md)

[![GitHub ★ 34](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=34&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/klarkxy/dsh-plugins) [![npm 30d 4,142](https://img.shields.io/static/v1?label=npm+30d&message=4%2C142&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@klarkxy/dsh-dev-index) [![最新发布 2026-11-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@klarkxy/dsh-dev-index)

> **用途**：重复核对开发接口、目录、npm 和 GitHub 源的 Creator 用户，可把一项 API 与候选来源放进同一会话。

> **亮点**：[Q01](../../plugins/klarkxy--dsh-plugins--plugins-dsh-dev-index/INSIGHT.md#research-q01) 确认工具限 Creator。[Q02](../../plugins/klarkxy--dsh-plugins--plugins-dsh-dev-index/INSIGHT.md#research-q02) 和 [Q03](../../plugins/klarkxy--dsh-plugins--plugins-dsh-dev-index/INSIGHT.md#research-q03) 展示网页修订与候选提交怎样进入可核查输出。

> **思考**：[Q02](../../plugins/klarkxy--dsh-plugins--plugins-dsh-dev-index/INSIGHT.md#research-q02) 的目录搜索不覆盖正文，实时站点也不能保证与当前宿主版本一致。[Q03](../../plugins/klarkxy--dsh-plugins--plugins-dsh-dev-index/INSIGHT.md#research-q03) 的固定包信息有各自权限和可用条件。

> **建议**：[Q04](../../plugins/klarkxy--dsh-plugins--plugins-dsh-dev-index/INSIGHT.md#research-q04) 提出未验证的版本并列提示，以降低文档引用被误用到另一宿主版本的概率。

[查看完整分析](../../plugins/klarkxy--dsh-plugins--plugins-dsh-dev-index/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1418389321-root"></a>

## [DSH 微信桥](../../plugins/panqing0313--dsh-plugin-weixin/INSIGHT.md)

[![GitHub ★ 25](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=25&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/panqing0313/dsh-plugin-weixin) [![npm 30d 9,314](https://img.shields.io/static/v1?label=npm+30d&message=9%2C314&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-weixin) [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-weixin)

> **用途**：需要重复从获准自有移动会话读取临时任务回复的用户，应确保陌生消息不触发代理。

> **亮点**：用户原先从手机跳到 Web 对话。[Q01](../../plugins/panqing0313--dsh-plugin-weixin/INSIGHT.md#research-q01)

> **思考**：普通 gate 在发信名单为空时拒绝，另有受限初始化阶段需要显式确认；不能用默认值推断未完成身份绑定也安全。[Q02](../../plugins/panqing0313--dsh-plugin-weixin/INSIGHT.md#research-q02)

> **建议**：未验证假设：既有 DSH 对话和移动回复的清晰对应可减少切换时间。[Q03](../../plugins/panqing0313--dsh-plugin-weixin/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/panqing0313--dsh-plugin-weixin/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1324718909-root"></a>

## [DSH 拖放定位](../../plugins/bill9109--dsh-drag-and-drop/INSIGHT.md)

[![GitHub ★ 21](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=21&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/bill9109/dsh-drag-and-drop) [![npm 30d 558](https://img.shields.io/static/v1?label=npm+30d&message=558&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-drag-and-drop) [![最新发布 2026-08-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-drag-and-drop)

> **用途**：需要在 DSH 输入框引用已有本地文件的用户

> **亮点**：在 DSH Web 拖放文件时解析原路径，并提示需用户选择的候选。 [Q01](../../plugins/bill9109--dsh-drag-and-drop/INSIGHT.md#research-q01)

> **思考**：同名/内容相近时需人工核选择。[Q02](../../plugins/bill9109--dsh-drag-and-drop/INSIGHT.md#research-q02)

> **建议**：比较启停后单次动作及确认路径。[Q03](../../plugins/bill9109--dsh-drag-and-drop/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/bill9109--dsh-drag-and-drop/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1327920055-root"></a>

## [DSH 插件健康检查](../../plugins/omdsh-dev--dsh-plugin-check/INSIGHT.md)

[![GitHub ★ 25](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=25&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/omdsh-dev/dsh-plugin-check)

> **用途**：反复审查不同 DSH 插件仓库的维护者

> **亮点**：模型可从宿主调用按形态分类的只读预检。 [Q01](../../plugins/omdsh-dev--dsh-plugin-check/INSIGHT.md#research-q01)

> **思考**：实际布局与成功率未验证。[Q02](../../plugins/omdsh-dev--dsh-plugin-check/INSIGHT.md#research-q02)

> **建议**：记录每形态正常与缺字段样本结果。[Q03](../../plugins/omdsh-dev--dsh-plugin-check/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/omdsh-dev--dsh-plugin-check/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333586713-root"></a>

## [DSH 插件市场](../../plugins/yelebai--dsh-plugin-marketplace/INSIGHT.md)

[![GitHub ★ 22](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=22&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/YELEBAI/dsh-plugin-marketplace) [![npm 30d 7,993](https://img.shields.io/static/v1?label=npm+30d&message=7%2C993&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-marketplace) [![最新发布 2026-11-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-marketplace)

> **用途**：希望审核并集中安装可信 DSH 组件的维护者

> **亮点**：在 DSH Web 浏览候选和跟踪固定版本的安装任务。 [Q01](../../plugins/yelebai--dsh-plugin-marketplace/INSIGHT.md#research-q01)

> **思考**：可信元数据仍需核源。[Q02](../../plugins/yelebai--dsh-plugin-marketplace/INSIGHT.md#research-q02)

> **建议**：分别复查任务回执、重启与恢复前后的状态。[Q03](../../plugins/yelebai--dsh-plugin-marketplace/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/yelebai--dsh-plugin-marketplace/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333568633-root"></a>

## [DSH 插件推荐和管理](../../plugins/zp-home--dsh-recommend/INSIGHT.md)

[![GitHub ★ 24](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=24&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zp-home/dsh-recommend) [![npm 30d 1,247](https://img.shields.io/static/v1?label=npm+30d&message=1%2C247&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-recommend) [![最新发布 2026-08-14](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-14&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-recommend)

> **用途**：需要反复查询和管理 DSH 组件的维护者

> **亮点**：在宿主搜索本地生态快照，Web 同时提供管理入口。 [Q01](../../plugins/zp-home--dsh-recommend/INSIGHT.md#research-q01)

> **思考**：现网鉴权及更新落地未知。[Q02](../../plugins/zp-home--dsh-recommend/INSIGHT.md#research-q02)

> **建议**：比较人工选型、装配、撤回总耗时。[Q03](../../plugins/zp-home--dsh-recommend/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/zp-home--dsh-recommend/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333856567-root"></a>

## [DSH 文件挂载与去重](../../plugins/acefun29--dsh-file-mount/INSIGHT.md)

[![GitHub ★ 26](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=26&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/acefun29/dsh-file-mount)

> **用途**：反复在 DSH 会话读同一组源码的维护者

> **亮点**：插件记录已读范围，变更时重映射会话上下文。 [Q01](../../plugins/acefun29--dsh-file-mount/INSIGHT.md#research-q01)

> **思考**：目标宿主和会话压缩未运行。[Q02](../../plugins/acefun29--dsh-file-mount/INSIGHT.md#research-q02)

> **建议**：比未改、已改和重启后三组条件。[Q03](../../plugins/acefun29--dsh-file-mount/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/acefun29--dsh-file-mount/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333898352-root"></a>

## [DSH 文件资源管理器](../../plugins/joejojoking-cloud--dsh-file-explorer/INSIGHT.md)

[![GitHub ★ 21](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=21&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/joejojoking-cloud/dsh-file-explorer) [![npm 30d 276](https://img.shields.io/static/v1?label=npm+30d&message=276&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-file-explorer) [![最新发布 2026-08-15](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-15&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-file-explorer)

> **用途**：授权用户在项目会话中反复检查相关文本文件

> **亮点**：会话标题开关和覆盖面板装载文件浏览，用户可以读取并查看文本内容与提示。另有编辑界面。评价只覆盖维护者获准的附属测试项目。 见 [Q01](../../plugins/joejojoking-cloud--dsh-file-explorer/INSIGHT.md#research-q01)。

> **思考**：宿主文本预览设置大小上限，客户端保存回执区分成功及错误。回执适合提示结果，但前后版本确认和多人协作恢复仍须独立核对。 见 [Q02](../../plugins/joejojoking-cloud--dsh-file-explorer/INSIGHT.md#research-q02)。

> **建议**：先验证只读查看和权限诊断 见 [Q04](../../plugins/joejojoking-cloud--dsh-file-explorer/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/joejojoking-cloud--dsh-file-explorer/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1327795364-packages-dsh-tool-regex"></a>

## [DSH 正则工具](../../plugins/omdsh-dev--dsh-toolkit--packages-dsh-tool-regex/INSIGHT.md)

[![GitHub ★ 33](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=33&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/omdsh-dev/dsh-toolkit)

> **用途**：已有 DSH 的开发者可以检查一段短日志中的重复匹配或字段提取规则。

> **亮点**：把对短文本的匹配与捕获组检查带入 DSH，给执行动作单设可终止 worker，保留静态模式解释。[Q01](../../plugins/omdsh-dev--dsh-toolkit--packages-dsh-tool-regex/INSIGHT.md#research-q01) [Q02](../../plugins/omdsh-dev--dsh-toolkit--packages-dsh-tool-regex/INSIGHT.md#research-q02)

> **思考**：达到匹配上限时 find 仍返回一般数组。单次 worker 预算也不能作为多个并发请求的总资源上限。[Q02](../../plugins/omdsh-dev--dsh-toolkit--packages-dsh-tool-regex/INSIGHT.md#research-q02)

> **建议**：为 find 增加剩余匹配提示，在刚好达到上限和超过上限的样例上比较能否减少模型的完整性误判。[Q03](../../plugins/omdsh-dev--dsh-toolkit--packages-dsh-tool-regex/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/omdsh-dev--dsh-toolkit--packages-dsh-tool-regex/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333732751-root"></a>

## [DSH 用户体验走查](../../plugins/dietcokewithsugar--dsh-user-experience/INSIGHT.md)

[![GitHub ★ 21](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=21&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/DietCokewithSugar/dsh-user-experience) [![npm 30d 1,041](https://img.shields.io/static/v1?label=npm+30d&message=1%2C041&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-user-experience) [![最新发布 2026-08-17](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-17&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-user-experience)

> **用途**：维护前端、需要检查空态错误态的 DSH 开发者

> **亮点**：在改动附近触发体验走查并保留人工复核。 [Q01](../../plugins/dietcokewithsugar--dsh-user-experience/INSIGHT.md#research-q01)

> **思考**：会额外占用模型步骤。[Q02](../../plugins/dietcokewithsugar--dsh-user-experience/INSIGHT.md#research-q02)

> **建议**：比较定位明确问题的时长与新增轮次。[Q03](../../plugins/dietcokewithsugar--dsh-user-experience/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/dietcokewithsugar--dsh-user-experience/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1364387461-packages-redteam-bundle"></a>

## [DSH 红队模式](../../plugins/jueze-2019--dsh-redteam-mode--packages-redteam-bundle/INSIGHT.md)

[![GitHub ★ 147](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=147&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Jueze-2019/dsh-redteam-mode) [![npm 30d 4,478](https://img.shields.io/static/v1?label=npm+30d&message=4%2C478&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-redteam-mode) [![最新发布 2026-10-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-redteam-mode)

> **用途**：授权安全演练团队可评估会话内的事实与报告组织。

> **亮点**：[Q01](../../plugins/jueze-2019--dsh-redteam-mode--packages-redteam-bundle/INSIGHT.md#research-q01) 关联角色、项目和发现记录。

> **思考**：[Q03](../../plugins/jueze-2019--dsh-redteam-mode--packages-redteam-bundle/INSIGHT.md#research-q03) 范围结果不是硬授权，未解析也可能返回 ok。

> **建议**：[Q05](../../plugins/jueze-2019--dsh-redteam-mode--packages-redteam-bundle/INSIGHT.md#research-q05) 比较明确标记未知状态的误判率。

[查看完整分析](../../plugins/jueze-2019--dsh-redteam-mode--packages-redteam-bundle/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334360795-root"></a>

## [DSH 设计风格技能包](../../plugins/zhaiyateng--dsh-design-skills/INSIGHT.md)

[![GitHub ★ 27](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=27&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zhaiyateng/dsh-design-skills)

> **用途**：经常用 DSH 制作页面初稿的前端开发者可在已有助手中使用专题规则。

> **亮点**：把可复用专题规则接入宿主并可按需查看。[Q01](../../plugins/zhaiyateng--dsh-design-skills/INSIGHT.md#research-q01)

> **思考**：发现成功和模型正确执行规则需要分别核对。[Q02](../../plugins/zhaiyateng--dsh-design-skills/INSIGHT.md#research-q02)

> **建议**：同输入对照，可测实际输出与人工复核时间。[Q03](../../plugins/zhaiyateng--dsh-design-skills/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/zhaiyateng--dsh-design-skills/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1332243516-root"></a>

## [dsh_workflow](../../plugins/omdsh-dev--dsh_workflow/INSIGHT.md)

[![GitHub ★ 153](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=153&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/omdsh-dev/dsh_workflow)

> **用途**：团队重复执行可检查的取证、复核或交付流程。

> **亮点**：[Q01](../../plugins/omdsh-dev--dsh_workflow/INSIGHT.md#research-q01) 将流程定义、运行图与产物独立保存，支持按名称复用和回查。

> **思考**：[Q02](../../plugins/omdsh-dev--dsh_workflow/INSIGHT.md#research-q02) 取消是协作式，缓存命中不保证外部状态一致或副作用幂等。

> **建议**：[Q03](../../plugins/omdsh-dev--dsh_workflow/INSIGHT.md#research-q03) 将可核对的外部状态纳入恢复验收，比较错误复用与执行开销。

[查看完整分析](../../plugins/omdsh-dev--dsh_workflow/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1344715270-root"></a>

## [dsh-a11y-scan](../../plugins/988hj7tczd-oss--dsh-a11y-scan/INSIGHT.md)

[![npm 30d 83](https://img.shields.io/static/v1?label=npm+30d&message=83&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-a11y-scan) [![最新发布 2026-08-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-a11y-scan)

> **用途**：前端开发者把可访问性自动检查接入工具流程，仍需人工确认真实任务与规则覆盖。

> **亮点**：把目标发现、axe错误与命中、修复线索和人工复核接入结构化DSH工具，贡献在编排而非新检测算法。详见[Q01](../../plugins/988hj7tczd-oss--dsh-a11y-scan/INSIGHT.md#research-q01)与[Q02](../../plugins/988hj7tczd-oss--dsh-a11y-scan/INSIGHT.md#research-q02)。

> **思考**：静态服务只作词法目录检查再原生读文件，未核物理路径；浏览器加载本地HTML仍可有网络/脚本副作用，confirmUrl不是授权收据。详见[Q02](../../plugins/988hj7tczd-oss--dsh-a11y-scan/INSIGHT.md#research-q02)。

> **建议**：可探讨扫描能力清单，绑定资源realpath、引擎/规则和网络源，静态服务只暴露计划文件；动态资源兼容成本未验证。详见[Q05](../../plugins/988hj7tczd-oss--dsh-a11y-scan/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/988hj7tczd-oss--dsh-a11y-scan/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333633428-root"></a>

## [DSH-action](../../plugins/lixiaoyiao--dsh-action/INSIGHT.md)

[![GitHub ★ 61](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=61&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Lixiaoyiao/DSH-action)

> **用途**：DSH-action交付GitHub Action，适合已有GitHub仓库、愿意维护可信工作流和验证命令的维护者，让评论或定时/手动任务调用DeepSeek Harness，输出评审、诊断、答案或受控代码交付。它不是安装到DSH桌面设置页的原生插件。合格结果是依据绑定源码提供可回查回答，写任务还需验证通过、明确分支/PR或未决副作用；一条机器人回复不代表代码交付完成。

> **亮点**：[Q01](../../plugins/lixiaoyiao--dsh-action/INSIGHT.md#research-q01)至[Q03](../../plugins/lixiaoyiao--dsh-action/INSIGHT.md#research-q03)支持将DSH真实工具循环与GitHub可信Controller、验证及单写后置核对组合；增量是运行/发布责任衔接，非仅新增评论入口。已有Action与事务模式构成基线，未独立证明人审或成本收益。

> **思考**：[Q03](../../plugins/lixiaoyiao--dsh-action/INSIGHT.md#research-q03)、[Q04](../../plugins/lixiaoyiao--dsh-action/INSIGHT.md#research-q04)表明Controller的验证/延迟写入保证不能覆盖自带凭证MCP，worker网络/RW是共享能力；失败也可能已有分支或possible/confirmed外部效果。必须按实际执行方核对，不能只看回复或Actions颜色。

> **建议**：[Q06](../../plugins/lixiaoyiao--dsh-action/INSIGHT.md#research-q06)提出未验证的主张→执行方/权限面→验证指纹→效果receipt交付包；用丢响应、MCP外写等对照人审误判和成本，若只增加日志负担就放弃，不计当前贡献。

[查看完整分析](../../plugins/lixiaoyiao--dsh-action/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1326938666-root"></a>

## [dsh-advisor](../../plugins/omdsh-dev--dsh-advisor/INSIGHT.md)

[![GitHub ★ 34](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=34&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/omdsh-dev/dsh-advisor) [![npm 30d 5,247](https://img.shields.io/static/v1?label=npm+30d&message=5%2C247&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-advisor) [![最新发布 2026-11-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-advisor)

> **用途**：监督多轮 DSH 工作的开发者，可以观察评阅模型对公开会话的建议。

> **亮点**：[Q01](../../plugins/omdsh-dev--dsh-advisor/INSIGHT.md#research-q01) 将独立评阅和按严重度回送接入会话，同时保留主代理审批流程。

> **思考**：[Q02](../../plugins/omdsh-dev--dsh-advisor/INSIGHT.md#research-q02) 的变化段进入配置模型，输出短不代表费用低，失败和积压也可让一些轮次没有建议。

> **建议**：[Q03](../../plugins/omdsh-dev--dsh-advisor/INSIGHT.md#research-q03) 建议尝试正文筛除和事件范围回执，比较召回、外发标记和干预频率。

[查看完整分析](../../plugins/omdsh-dev--dsh-advisor/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1414323673-root"></a>

## [dsh-agent-recycle-guard](../../plugins/ahyi8--dsh-agent-recycle-guard/INSIGHT.md)

[![npm 30d 876](https://img.shields.io/static/v1?label=npm+30d&message=876&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-agent-recycle-guard) [![最新发布 2026-10-13](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-13&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-agent-recycle-guard)

> **用途**：本机项目维护者希望给Agent常见删除提供可恢复缓冲，合格结果是目标与语义不扩大、失败不降级永久删除，不把插件当系统级隔离。详见[Q01](../../plugins/ahyi8--dsh-agent-recycle-guard/INSIGHT.md#research-q01)。

> **亮点**：将有限删除识别、真实Shell参数展开和系统回收接入DSH原工具权限链，并在分析失败时拒绝，而非宿主插件直接越过工具执行回收；增量是边界清楚的机制组合。详见[Q01](../../plugins/ahyi8--dsh-agent-recycle-guard/INSIGHT.md#research-q01)。

> **思考**：有限脚本检查并不证明任意代码安全，超大、未知编码和深层加载可能放行，路径复核也非原子隔离；这些静态边界必须限制其作为删除缓冲的用途。详见[Q03](../../plugins/ahyi8--dsh-agent-recycle-guard/INSIGHT.md#research-q03)。

> **建议**：可探讨最小检查覆盖收据，区分实际读取、跳过和重写内容，再连接最终回收回执；先验证是否减少用户安全误解并控制隐私和日志负担。当前未验证。详见[Q06](../../plugins/ahyi8--dsh-agent-recycle-guard/INSIGHT.md#research-q06)。

[查看完整分析](../../plugins/ahyi8--dsh-agent-recycle-guard/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1296792947-integrations-dsh-agentdebugx"></a>

## [dsh-agentdebugx](../../plugins/agentdebugx--agentdebugx--integrations-dsh-agentdebugx/INSIGHT.md)

[![GitHub ★ 67](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=67&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/AgentDebugX/AgentDebugX) [![npm 30d 784](https://img.shields.io/static/v1?label=npm+30d&message=784&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-agentdebugx) [![最新发布 2026-08-25](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-25&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-agentdebugx)

> **用途**：开发者解释Agent失败/重试，需要把已完成会话变成可回指事件的诊断报告；不以无finding当任务成功。详见[Q01](../../plugins/agentdebugx--agentdebugx--integrations-dsh-agentdebugx/INSIGHT.md#research-q01)。

> **亮点**：将DSH完成边界、Zstandard日志、模型工具和Python诊断接成一条本地流程，保留deep失败与原任务结果；核心诊断算法仍归AgentDebugX。详见[Q01](../../plugins/agentdebugx--agentdebugx--integrations-dsh-agentdebugx/INSIGHT.md#research-q01)。

> **思考**：持久DSH日志分支只作词法root核对后读取，和Python通用轨迹真实路径检查不一致；超时也未见终止后台诊断。静态风险未复现，足以收窄当前采用。详见[Q03](../../plugins/agentdebugx--agentdebugx--integrations-dsh-agentdebugx/INSIGHT.md#research-q03)。

> **建议**：可研究绑定确认对象、真实路径/hash、完成边界与取消状态的输入/任务收据，用保存会话及symlink/超时反例验证是否减少错对象诊断与重复执行。当前未验证。详见[Q06](../../plugins/agentdebugx--agentdebugx--integrations-dsh-agentdebugx/INSIGHT.md#research-q06)。

[查看完整分析](../../plugins/agentdebugx--agentdebugx--integrations-dsh-agentdebugx/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1425045401-root"></a>

## [dsh-ai-armor](../../plugins/aaalenwow--dsh-ai-armor/INSIGHT.md)



> **用途**：希望在 AI 改码后按事故类型调用定向诊断工具的开发者可用它一次安装注册 Git 回归定位、堆栈解码、配置校验、跨平台 shell 转义和 SQL 静态审计工具；合格结果是输出可回指提交、堆栈、配置或 SQL 位置，并经项目测试或人工复核。详见[Q01](../../plugins/aaalenwow--dsh-ai-armor/INSIGHT.md#research-q01)。

> **亮点**：将五个既有子插件统一装载，降低发现与安装入口数量，但没有形成跨工具联合诊断机制。它相对“分别安装五个子插件，或直接使用 Git、配置解析器、IDE 检查和人工审阅”减少接线或重复操作，但未建立同条件效果优势。详见[Q03](../../plugins/aaalenwow--dsh-ai-armor/INSIGHT.md#research-q03)。

> **思考**：其中 bisect 需要执行复现脚本并切换 Git 状态，不能把整包概括为完全不执行代码或无副作用。这会影响贡献能否转化为端到端收益，需以故障注入和同条件对照改变判断。详见[Q04](../../plugins/aaalenwow--dsh-ai-armor/INSIGHT.md#research-q04)。

> **建议**：未来可探索：可按场景延迟注册工具，并把 bisect 固定在临时 worktree 与显式命令预览中，降低误选与仓库副作用。该方向由现有贡献与限制推导，尚未实现；失败或恢复负担不改善即应否定。详见[Q08](../../plugins/aaalenwow--dsh-ai-armor/INSIGHT.md#research-q08)。

[查看完整分析](../../plugins/aaalenwow--dsh-ai-armor/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1219876705-plugin"></a>

## [dsh-aiignore](../../plugins/wjddidi-1--ai-context-doctor--plugin/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/WJDdidi-1/ai-context-doctor) [![npm 30d 9,990](https://img.shields.io/static/v1?label=npm+30d&message=9%2C990&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-aiignore) [![最新发布 2026-11-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-aiignore)

> **用途**：希望减少无关文件进入 Agent 上下文的 DSH 用户。

> **亮点**：[Q01](../../plugins/wjddidi-1--ai-context-doctor--plugin/INSIGHT.md#research-q01) 与 [Q02](../../plugins/wjddidi-1--ai-context-doctor--plugin/INSIGHT.md#research-q02) 将扫描器结果接到 DSH 守卫和面板，不声称扫描器算法为本组件原创。

> **思考**：[Q02](../../plugins/wjddidi-1--ai-context-doctor--plugin/INSIGHT.md#research-q02) 只拦特定 read 路径且异常放行；[Q03](../../plugins/wjddidi-1--ai-context-doctor--plugin/INSIGHT.md#research-q03) 撤销可能覆盖期间编辑。

> **建议**：[Q04](../../plugins/wjddidi-1--ai-context-doctor--plugin/INSIGHT.md#research-q04) 假设撤销前比较文件摘要可减少误覆盖，尚未验证。

[查看完整分析](../../plugins/wjddidi-1--ai-context-doctor--plugin/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334245678-root"></a>

## [dsh-anchored-standard](../../plugins/xiaobright--dsh-anchored-standard/INSIGHT.md)

[![GitHub ★ 3,739](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3%2C739&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/xiaobright/dsh-anchored-standard)

> **用途**：对象是研究模型对首轮工具与上下文敏感性的预设实验者。原办法是使用原生Minimal或Standard并手工改提示；合格结果是固定模型和任务下可重放的轨迹及质量成本对照。README已冻结项目且主调优模型退役，不应将历史样本直接用于当前模型的生产推荐。

> **亮点**：相对重复写“认真思考”提示，实际增量是工具与上下文暴露的结构控制，晋升状态还能跨压缩重建。相对原生Minimal，它允许后续恢复较完整目录。该设计可用于研究首轮条件，但锚定改善任务质量仍依赖具体模型和试验，不能把API表面变化当作通用认知提升。 依据[Q03](../../plugins/xiaobright--dsh-anchored-standard/INSIGHT.md#research-q03)。

> **思考**：最强反证来自作者冻结说明：原目标V4 Pro退役，后继V4.1 Flash未在该任务条件下测量，先前flash家族探针不能代替后继实测。首轮清空contexts也包含自动工作区和策略快照，门控行为不等于宿主权限检查被移除，但可能使模型缺少任务指引。includeSubagents与其他phase插件配置不一致还会让实验条件漂移。 依据[Q04](../../plugins/xiaobright--dsh-anchored-standard/INSIGHT.md#research-q04)。

> **建议**：未验证假设是把首轮门控从固定模型补丁改成显式实验开关，自动记录门控前后输入差异，能更便宜地区分提示面效应与额外思考轮次。固定当前模型、任务、预算，比较原生Minimal、Standard和门控Standard；同时记录指引漏读、合格率和调用费。若门控只增加轮次或漏掉关键指引且无质量改善，应停止这一模型上的调优。 依据[Q08](../../plugins/xiaobright--dsh-anchored-standard/INSIGHT.md#research-q08)。

[查看完整分析](../../plugins/xiaobright--dsh-anchored-standard/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1417137113-root"></a>

## [dsh-approval-explainer](../../plugins/arisuyuuko--dsh-approval-explainer/INSIGHT.md)



> **用途**：面向看不懂提权命令或权限请求的 DSH 用户，在作出允许或拒绝决定前阅读具体操作及选项后果。

> **亮点**：相对只展示命令，插件把操作、用户目标、风险依据和允许/拒绝后果组织成同屏解释，改变审批时的信息交接；后台执行保留原审批链继续处理。它提供的是模型解释而非安全证明，审批权威仍在宿主和人。[Q01](../../plugins/arisuyuuko--dsh-approval-explainer/INSIGHT.md#research-q01)

> **思考**：讲解模型能否独立识别发起模型的误判决定解释价值。输入包含发起模型自身推理、近期用户指令和截断后的原始参数，路由优先沿用会话模型；这可能复述错误理由或受不可信文本影响。系统提示要求把材料当数据、缺证时保守，但格式归一化只限制枚举和长度，不能验证事实、脚本实际内容或风险归因。[Q02](../../plugins/arisuyuuko--dsh-approval-explainer/INSIGHT.md#research-q02)

> **建议**：可提出未验证的证据分离注释，把可直接解析的目标、权限与副作用显示为确定事实，把模型推断与缺失文件显式标注，并让用户先看原始目标再看建议。对同组含混命令和诱导文本比较现版与分离版的误允许率、正确拒绝率及决策耗时；若仅增加阅读时间而不改善错误决定，就否定其采用价值。[Q04](../../plugins/arisuyuuko--dsh-approval-explainer/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/arisuyuuko--dsh-approval-explainer/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1421741516-root"></a>

## [dsh-ark-coding-provider](../../plugins/akiyuki1130--dsh-ark-coding-provider/INSIGHT.md)

[![GitHub ★ 3](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Akiyuki1130/dsh-ark-coding-provider)

> **用途**：面向已有Ark Coding Plan订阅及密钥/SSO权限的DSH用户，将专用route、流式工具和控制面目录/额度接入宿主；不同认证类型覆盖不同能力。

> **亮点**：把Coding Plan专用流式、错误轮换、账户HOME/凭据和控制面额度接成宿主provider，并在已yield后拒绝混账户续接；固定二进制安装降低桌面外部npm依赖。[Q02](../../plugins/akiyuki1130--dsh-ark-coding-provider/INSIGHT.md#research-q02)、[Q08](../../plugins/akiyuki1130--dsh-ark-coding-provider/INSIGHT.md#research-q08)

> **思考**：静态能力表与额度不是本轮模型或账单实测；HOME约束为词法，冷却为排序；直接下载的实际字节限额在完整缓冲后判断，不能当流式内存硬上限。[Q03](../../plugins/akiyuki1130--dsh-ark-coding-provider/INSIGHT.md#research-q03)、[Q04](../../plugins/akiyuki1130--dsh-ark-coding-provider/INSIGHT.md#research-q04)、[Q08](../../plugins/akiyuki1130--dsh-ark-coding-provider/INSIGHT.md#research-q08)

> **建议**：可探索账户/端点/能力版本与请求阶段/终止usage收据、物理HOME和body预算，比较错身份/重复请求及元数据成本；未实现。详见[Q07](../../plugins/akiyuki1130--dsh-ark-coding-provider/INSIGHT.md#research-q07)。

[查看完整分析](../../plugins/akiyuki1130--dsh-ark-coding-provider/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1344714509-root"></a>

## [dsh-asciinema](../../plugins/988hj7tczd-oss--dsh-asciinema/INSIGHT.md)

[![npm 30d 384](https://img.shields.io/static/v1?label=npm+30d&message=384&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-asciinema) [![最新发布 2026-08-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-asciinema)

> **用途**：适合把DSH会话中工具结果的可见文字留成可回看/分享的本地材料。term_rec开始/停止/标记/状态，term_play生成HTML或文本，term_cat拼接输出。不是终端PTY逐字节录像、视频录屏、命令重放或可验证执行审计。

> **亮点**：结合Session对象/ID隔离、单writer事件字节护栏及cast/HTML/文本三入口，减少手工保存工具文字。详见[Q02](../../plugins/988hj7tczd-oss--dsh-asciinema/INSIGHT.md#research-q02)。

> **思考**：模板../../定位错误、帧间隔max再求和导致计时偏差，stop先移除再保存无重试句柄/卸载drain；输出含秘密/内容替换与导入上限需核，非官方互通。详见[Q03](../../plugins/988hj7tczd-oss--dsh-asciinema/INSIGHT.md#research-q03)、[Q04](../../plugins/988hj7tczd-oss--dsh-asciinema/INSIGHT.md#research-q04)。

> **建议**：可探索统一时间语义与范围/模板版本/保存pending收据，字面嵌入与失败可恢复，比较完整率/资源；未实现。详见[Q07](../../plugins/988hj7tczd-oss--dsh-asciinema/INSIGHT.md#research-q07)。

[查看完整分析](../../plugins/988hj7tczd-oss--dsh-asciinema/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333482618-root"></a>

## [dsh-auto-review](../../plugins/perrylink--dsh-auto-review/INSIGHT.md)

[![GitHub ★ 245](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=245&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/PerryLink/dsh-auto-review) [![npm 30d 6,911](https://img.shields.io/static/v1?label=npm+30d&message=6%2C911&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-auto-review) [![最新发布 2026-10-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-auto-review)

> **用途**：用户希望对部分需要审批的操作增加自动风险判断。

> **亮点**：[Q01](../../plugins/perrylink--dsh-auto-review/INSIGHT.md#research-q01) 引入第二模型审核入口，[Q02](../../plugins/perrylink--dsh-auto-review/INSIGHT.md#research-q02) 按策略连接审核与后续审批。

> **思考**：[Q03](../../plugins/perrylink--dsh-auto-review/INSIGHT.md#research-q03) 审核失败默认拒绝，非默认 allow-once 可放行一次，delegate 仅转交；取消为 cancelled，脱敏和结构校验不证明零漏判。

> **建议**：[Q05](../../plugins/perrylink--dsh-auto-review/INSIGHT.md#research-q05) 假设合成样例分层评测可帮助用户选择人工策略；尚未验证。

[查看完整分析](../../plugins/perrylink--dsh-auto-review/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1336185734-root"></a>

## [dsh-auto-reviewer](../../plugins/antarescorn--dsh-auto-reviewer/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/AntaresCorn/dsh-auto-reviewer)

> **用途**：希望减少重复审批提示的开发者可研究单次自动裁决，但合格结果必须保留具体操作的用户授权。[Q01](../../plugins/antarescorn--dsh-auto-reviewer/INSIGHT.md#research-q01)

> **亮点**：为DSH组合预设、逐次审批与可读通知，提供规则到LLM再到人工的路由；价值在减少打断的机制，未证明与任何官方产品保障等价。[Q01](../../plugins/antarescorn--dsh-auto-reviewer/INSIGHT.md#research-q01) [Q02](../../plugins/antarescorn--dsh-auto-reviewer/INSIGHT.md#research-q02)

> **思考**：最近用户文本命中英语肯定词就标用户确认，没有绑定当前操作；参数缺失仍可能因未命中风险规则走默认自动放行。加载还会改宿主客户端文件，均需独立核查。[Q03](../../plugins/antarescorn--dsh-auto-reviewer/INSIGHT.md#research-q03) [Q04](../../plugins/antarescorn--dsh-auto-reviewer/INSIGHT.md#research-q04)

> **建议**：可用绑定工具、参数、工作区和期限的授权凭据，未知操作转人工；以无副作用桩检验旧确认和目标变更，若碰撞或大量误阻塞则否定。未实现。[Q05](../../plugins/antarescorn--dsh-auto-reviewer/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/antarescorn--dsh-auto-reviewer/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333732687-root"></a>

## [dsh-background-agents](../../plugins/perrylink--dsh-background-agents/INSIGHT.md)

[![GitHub ★ 20](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=20&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/PerryLink/dsh-background-agents) [![npm 30d 2,240](https://img.shields.io/static/v1?label=npm+30d&message=2%2C240&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-background-agents) [![最新发布 2026-11-03](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-03&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-background-agents)

> **用途**：需要核对旧版 DSH 并行子任务和房间交接的维护者，可用此项目了解历史接口和恢复方式。[Q01](../../plugins/perrylink--dsh-background-agents/INSIGHT.md#research-q01)

> **亮点**：[Q01](../../plugins/perrylink--dsh-background-agents/INSIGHT.md#research-q01) 和 [Q03](../../plugins/perrylink--dsh-background-agents/INSIGHT.md#research-q03) 显示，代码将旧宿主的延续型子任务接进统一的消息、进度和房间操作面，房间交接提供人工审批入口。

> **思考**：[Q03](../../plugins/perrylink--dsh-background-agents/INSIGHT.md#research-q03) 显示，房间离线恢复缺少在线定向投递的接收检查，不能依赖该行为隔离内容；项目同时已停止兼容维护。

> **建议**：[Q04](../../plugins/perrylink--dsh-background-agents/INSIGHT.md#research-q04) 提出将任务分配、实际收件与结果分别保存成回执，并对在线与恢复应用同一授权边界；需要独立验证价值。

[查看完整分析](../../plugins/perrylink--dsh-background-agents/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334305197-root"></a>

## [dsh-better-edit](../../plugins/rianico--dsh-better-edit/INSIGHT.md)

[![GitHub ★ 42](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=42&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Rianico/dsh-better-edit) [![npm 30d 3,502](https://img.shields.io/static/v1?label=npm+30d&message=3%2C502&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-better-edit) [![最新发布 2026-11-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-better-edit)

> **用途**：反复让代理修改代码的 DSH 用户，可在测试仓库验证目标范围和最终 diff。

> **亮点**：[Q01](../../plugins/rianico--dsh-better-edit/INSIGHT.md#research-q01) 将上游内容锚点接入 DSH 文件策略，代理可提交短范围引用并回查 diff。

> **思考**：[Q02](../../plugins/rianico--dsh-better-edit/INSIGHT.md#research-q02) 规范化不保留 ASCII 空白语义，[Q03](../../plugins/rianico--dsh-better-edit/INSIGHT.md#research-q03) 撤销数据库失败也可能已经写过文件。

> **建议**：[Q04](../../plugins/rianico--dsh-better-edit/INSIGHT.md#research-q04) 为语义敏感的空白保留原字节核对，可能降低错误接受，同时保留常见格式化容忍。

[查看完整分析](../../plugins/rianico--dsh-better-edit/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1420110365-root"></a>

## [dsh-block-ptc](../../plugins/mengwex--dsh-block-ptc/INSIGHT.md)

[![GitHub ★ 102](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=102&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/mengwEX/dsh-block-ptc) [![npm 30d 1,170](https://img.shields.io/static/v1?label=npm+30d&message=1%2C170&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-block-ptc) [![最新发布 2026-10-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-block-ptc)

> **用途**：多子任务编码会话可用块ID标记工作并主动压缩；合格结果是后续仍正确遵循约束。[Q01](../../plugins/mengwex--dsh-block-ptc/INSIGHT.md#research-q01)

> **亮点**：块协议把语义工作单元、工具配对与可恢复会话替换连接起来，避免另设摘要服务；其增量是调度与边界组织，非新PTC执行器。[Q01](../../plugins/mengwex--dsh-block-ptc/INSIGHT.md#research-q01) [Q02](../../plugins/mengwex--dsh-block-ptc/INSIGHT.md#research-q02)

> **思考**：目标块的首末连续区间也会覆盖交错块；content非空并不能证明跨块约束被摘要保留，历史可见不等于模型当前输入无损。[Q02](../../plugins/mengwex--dsh-block-ptc/INSIGHT.md#research-q02)

> **建议**：未验证假设是提交前给模型展示区间内继承ID与待保留约束，减少交错任务漏记；若同任务遗漏不降或总负担增大，就放弃该预览设计。[Q04](../../plugins/mengwex--dsh-block-ptc/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/mengwex--dsh-block-ptc/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1324996099-packages-browser-bridge-browser"></a>

## [dsh-bridge-browser](../../plugins/omdsh-dev--dsh-browser--packages-browser-bridge-browser/INSIGHT.md)

[![GitHub ★ 1,206](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C206&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/omdsh-dev/dsh-browser)

> **用途**：需要在已有浏览器会话中复核表单或页面数据的 DSH 用户，可以把当前标签页交给侧栏会话，完成只读检查或可逆操作后再确认页面结果。

> **亮点**：[Q01](../../plugins/omdsh-dev--dsh-browser--packages-browser-bridge-browser/INSIGHT.md#research-q01) 用户可复用当前浏览器会话，将结构文本、动作与截图接到一个 DSH 会话里。[Q03](../../plugins/omdsh-dev--dsh-browser--packages-browser-bridge-browser/INSIGHT.md#research-q03) 新版将侧栏会话恢复拆成基线、投影与状态流，并在有订阅时为首条 prompt 先建立跟随。

> **思考**：[Q02](../../plugins/omdsh-dev--dsh-browser--packages-browser-bridge-browser/INSIGHT.md#research-q02) 连接通过认证后能驱动宿主会话，页面动作仍依赖扩展侧授权。断线与超时只说明回执未完结，失败后要检查页面是否已经改变。

> **建议**：[Q05](../../plugins/omdsh-dev--dsh-browser--packages-browser-bridge-browser/INSIGHT.md#research-q05) 增加经过脱敏的动作阶段回执，并要求重连时只读回查页面，可能减少未知状态下的重复动作。需用同任务和日志验证。

[查看完整分析](../../plugins/omdsh-dev--dsh-browser--packages-browser-bridge-browser/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1382064515-root"></a>

## [dsh-browser-cdp](../../plugins/drscrewdriver--dsh-browser-cdp/INSIGHT.md)

[![GitHub ★ 64](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=64&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/drscrewdriver/dsh-browser-cdp) [![npm 30d 255,022](https://img.shields.io/static/v1?label=npm+30d&message=255%2C022&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-browser-cdp) [![最新发布 2026-12-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-browser-cdp)

> **用途**：测试人员可以在 DSH 观察一个已授权的测试页面，核对 Agent 的目标与操作结果，再决定是否接手。[Q01](../../plugins/drscrewdriver--dsh-browser-cdp/INSIGHT.md#research-q01)

> **亮点**：把 Agent 页面的画面与人工输入接到同一 DSH 观察窗，并把模型工具可见性与面板路由解耦。识别浏览任务进度与区分工具未注册是两项可核查的收益。[Q01](../../plugins/drscrewdriver--dsh-browser-cdp/INSIGHT.md#research-q01) [Q02](../../plugins/drscrewdriver--dsh-browser-cdp/INSIGHT.md#research-q02)

> **思考**：观察窗能打开，并不足以确认模型工具存在或画面指向正确标签。旧宿主的兼容授权判据力度不同，外部评审的停止结果也需与页面事实独立核对。[Q02](../../plugins/drscrewdriver--dsh-browser-cdp/INSIGHT.md#research-q02) [Q03](../../plugins/drscrewdriver--dsh-browser-cdp/INSIGHT.md#research-q03) [Q06](../../plugins/drscrewdriver--dsh-browser-cdp/INSIGHT.md#research-q06)

> **建议**：可试验显示预期标签、最新帧目标、操作结果和评审停止原因，检验是否降低错页接手和完成误判。该设计尚未验证。[Q06](../../plugins/drscrewdriver--dsh-browser-cdp/INSIGHT.md#research-q06)

[查看完整分析](../../plugins/drscrewdriver--dsh-browser-cdp/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1386463441-root"></a>

## [dsh-cache-bricks](../../plugins/3289192-bot--dsh-cache-bricks/INSIGHT.md)



> **用途**：维护者排查长会话的缓存变化与重试，需要把usage和请求证据关联到对话位置；目标是正确诊断，不是只追求绿色。详见[Q01](../../plugins/3289192-bot--dsh-cache-bricks/INSIGHT.md#research-q01)。

> **亮点**：把attempt级请求、缓存指标和对话位置组织成可视诊断流程，保留重试和缺字段区别；增量是观察证据与阅读操作的组合，不会自动优化缓存。详见[Q01](../../plugins/3289192-bot--dsh-cache-bricks/INSIGHT.md#research-q01)。

> **思考**：缓存颜色不能独立解释原因，公式依赖宿主分桶口径；记录会淘汰且敏感blob需要明确访问边界，历史重建也不等于原始请求完整恢复。详见[Q03](../../plugins/3289192-bot--dsh-cache-bricks/INSIGHT.md#research-q03)。

> **建议**：可探讨在颜色旁显式表达attempt/估算及证据完整性，并要求归因回指可比请求；先用缺字段和淘汰样例比较误归因与操作时间，当前未验证。详见[Q06](../../plugins/3289192-bot--dsh-cache-bricks/INSIGHT.md#research-q06)。

[查看完整分析](../../plugins/3289192-bot--dsh-cache-bricks/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1340230123-root"></a>

## [dsh-cad](../../plugins/lau-mars--dsh-cad/INSIGHT.md)

[![GitHub ★ 39](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=39&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/LAU-MARS/dsh-cad) [![npm 30d 7,499](https://img.shields.io/static/v1?label=npm+30d&message=7%2C499&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-cad) [![最新发布 2026-10-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-cad)

> **用途**：面向需要在 DSH 对话中查看小型 CAD 零件的工程师。

> **亮点**：[Q01](../../plugins/lau-mars--dsh-cad/INSIGHT.md#research-q01) 把场景和任务留在同一次会话。[Q02](../../plugins/lau-mars--dsh-cad/INSIGHT.md#research-q02) 分开处理工具结果和浏览器路由。

> **思考**：[Q03](../../plugins/lau-mars--dsh-cad/INSIGHT.md#research-q03) 的 Node 读取接受绝对路径，Python 脚本从宿主启动进程。使用者需独立核工具权限和部署隔离。

> **建议**：[Q04](../../plugins/lau-mars--dsh-cad/INSIGHT.md#research-q04) 用已知几何和损坏样本对照，若错件或人工复核增加，保留原工具。

[查看完整分析](../../plugins/lau-mars--dsh-cad/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1356896576-dsh-capmap-viz"></a>

## [dsh-capmap-viz](../../plugins/1741505640--capmap-skills--dsh-capmap-viz/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/1741505640/capmap-skills) [![npm 30d 640](https://img.shields.io/static/v1?label=npm+30d&message=640&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@chenjh12/dsh-capmap-viz) [![最新发布 2026-09-08](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-08&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@chenjh12/dsh-capmap-viz)

> **用途**：面向已经用 CapMap 结构化文档维护能力、主题和依赖的项目成员。输入是 docs root 下的 YAML/Markdown；合格结果是图节点、边、状态颜色、能力面板和派生查询与文件内容一致，工作区切换不串状态，变更后 revision 更新。简单替代是目录浏览、Markdown 搜索或通用图工具。

> **亮点**：相对 Markdown 搜索，它把同一 CapMap 规范直接转为可交互图、状态描边和项目级派生问题，并能在文档变化后刷新。核心增量是领域文档模型与宿主侧栏的结合；d3-force 和 YAML 解析属于成熟组件，图形本身不证明文档代表真实实现。 参见[Q03](../../plugins/1741505640--capmap-skills--dsh-capmap-viz/INSIGHT.md#research-q03)。

> **思考**：关键前提是文档持续、准确且有明确来源。解析成功只能证明格式满足规则，不能证明能力已实现、验证门已通过或依赖仍有效；图的视觉权威感可能放大陈旧文档。大图的布局稳定性、可访问性、watch 风暴和多 workspace 内存也未验证。 参见[Q04](../../plugins/1741505640--capmap-skills--dsh-capmap-viz/INSIGHT.md#research-q04)。

> **建议**：可让每个能力/关系附 Git blob、代码/测试证据、负责人和 checked_at，把节点状态分成‘声明／实现／验证／过期’，并让 validation gate 只基于有效证据。它可能把漂亮图升级为可审计决策图，但会增加维护字段与证据采集成本。 参见[Q08](../../plugins/1741505640--capmap-skills--dsh-capmap-viz/INSIGHT.md#research-q08)。

[查看完整分析](../../plugins/1741505640--capmap-skills--dsh-capmap-viz/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335287168-root"></a>

## [dsh-chatgpt-sub](../../plugins/songoao25--dsh-chatgpt-sub/INSIGHT.md)

[![GitHub ★ 54](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=54&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/songoao25/dsh-chatgpt-sub) [![npm 30d 15,116](https://img.shields.io/static/v1?label=npm+30d&message=15%2C116&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-chatgpt-sub) [![最新发布 2026-11-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-chatgpt-sub)

> **用途**：已有 DSH 和独立账号的开发者可先观察此桥接器如何接入两端状态，见 [Q01](../../plugins/songoao25--dsh-chatgpt-sub/INSIGHT.md#research-q01)。

> **亮点**：把宿主模型选择、账号状态和退出操作放到一个可查入口。见 [Q01](../../plugins/songoao25--dsh-chatgpt-sub/INSIGHT.md#research-q01) 和 [Q02](../../plugins/songoao25--dsh-chatgpt-sub/INSIGHT.md#research-q02)。

> **思考**：整体离开需要分别撤回外部授权和回读多项本地状态，现有代码不证明一次性恢复。见 [Q03](../../plugins/songoao25--dsh-chatgpt-sub/INSIGHT.md#research-q03)。

> **建议**：通过只用合成状态比较分阶段回执能否降低半绑定误认。见 [Q04](../../plugins/songoao25--dsh-chatgpt-sub/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/songoao25--dsh-chatgpt-sub/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333518115-root"></a>

## [dsh-checkpoint-rewind](../../plugins/perrylink--dsh-checkpoint-rewind/INSIGHT.md)

[![GitHub ★ 30](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=30&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/PerryLink/dsh-checkpoint-rewind) [![npm 30d 5,429](https://img.shields.io/static/v1?label=npm+30d&message=5%2C429&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-checkpoint-rewind) [![最新发布 2026-10-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-checkpoint-rewind)

> **用途**：让 DSH 编辑项目文件的开发者，可以为变更前保存可定位的检查点，并回读一部分工作区或会话。

> **亮点**：[Q01](../../plugins/perrylink--dsh-checkpoint-rewind/INSIGHT.md#research-q01) 显示，变更前事件与三种状态关联，提供对比及确认恢复入口；[Q03](../../plugins/perrylink--dsh-checkpoint-rewind/INSIGHT.md#research-q03) 以生成子会话保留原记录。

> **思考**：[Q03](../../plugins/perrylink--dsh-checkpoint-rewind/INSIGHT.md#research-q03) 显示，回退分段执行且失败时可能已经改写文件，默认保护快照失败只警告；[Q02](../../plugins/perrylink--dsh-checkpoint-rewind/INSIGHT.md#research-q02) 的 Git 和 copy 覆盖范围也不同。

> **建议**：[Q04](../../plugins/perrylink--dsh-checkpoint-rewind/INSIGHT.md#research-q04) 提出用确认中的影响范围与实际保护点摘要约束执行，以测量确认后变化及恢复代价。

[查看完整分析](../../plugins/perrylink--dsh-checkpoint-rewind/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1457347194-root"></a>

## [dsh-chief](../../plugins/gluztm--dsh-chief/INSIGHT.md)

[![GitHub ★ 149](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=149&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/gluztm/dsh-chief) [![npm 30d 5,171](https://img.shields.io/static/v1?label=npm+30d&message=5%2C171&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-chief) [![最新发布 2026-12-04](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-04&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-chief)

> **用途**：开发者在 DSH 界面持续推进有明确验收目标的长任务，需要让助手同步任务状态，并在高影响动作前保留人工确认。

> **亮点**：[Q01](../../plugins/gluztm--dsh-chief/INSIGHT.md#research-q01) 将任务看板状态接入会话步进，[Q02](../../plugins/gluztm--dsh-chief/INSIGHT.md#research-q02) 在同一根会话协调人工裁决与续跑调度。

> **思考**：[Q02](../../plugins/gluztm--dsh-chief/INSIGHT.md#research-q02) 宿主保护、外部进程边界和在途操作仍须分别验证。[Q03](../../plugins/gluztm--dsh-chief/INSIGHT.md#research-q03) 顾问送模与档案可见范围受配置及宿主影响。

> **建议**：[Q04](../../plugins/gluztm--dsh-chief/INSIGHT.md#research-q04) 对有清晰验收条件的长任务，提醒和前置确认可能降低漏确认与重复转述，须用同任务对照验证。

[查看完整分析](../../plugins/gluztm--dsh-chief/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333891395-root"></a>

## [dsh-claude-compat](../../plugins/biedongbin--dsh-claude-compat/INSIGHT.md)

[![GitHub ★ 20](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=20&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/biedongbin/dsh-claude-compat) [![npm 30d 3,720](https://img.shields.io/static/v1?label=npm+30d&message=3%2C720&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-claude-compat) [![最新发布 2026-11-17](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-17&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-claude-compat)

> **用途**：在 DSH 接着做已有 Claude Code 项目时，可以先查找受支持的候选和需要交接的历史。见 [Q01](../../plugins/biedongbin--dsh-claude-compat/INSIGHT.md#research-q01)。

> **亮点**：把兼容候选、项目开关和历史接续接入 DSH，省去部分手工找文件和重复录入。见 [Q01](../../plugins/biedongbin--dsh-claude-compat/INSIGHT.md#research-q01) 和 [Q03](../../plugins/biedongbin--dsh-claude-compat/INSIGHT.md#research-q03)。

> **思考**：目录开关只控制桥接候选，MCP、hooks 和目标会话受理各有独立生命周期。见 [Q02](../../plugins/biedongbin--dsh-claude-compat/INSIGHT.md#research-q02) 至 [Q04](../../plugins/biedongbin--dsh-claude-compat/INSIGHT.md#research-q04)。

> **建议**：可比较一条分阶段回执能否降低把声明或接收当运行完成的误判。见 [Q05](../../plugins/biedongbin--dsh-claude-compat/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/biedongbin--dsh-claude-compat/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333936445-root"></a>

## [DSH-Code](../../plugins/unlinearity--dsh-code/INSIGHT.md)

[![GitHub ★ 46](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=46&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/UNLINEARITY/dsh-code) [![npm 30d 1,255](https://img.shields.io/static/v1?label=npm+30d&message=1%2C255&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-code) [![最新发布 2026-10-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-code)

> **用途**：DSH-Code2.1.0是MIT的DSH原生终端bundle，同时提供deepseek/dsh-code启动器；Node^22.19或>=24，包依赖/peer大量固定DSH0.2.1-rc.4服务及Ink/React。CLI启动器检查profile已挂本包和交互TTY，再spawn已安装DSH并继承stdio/退出状态，未安装Host/未挂profile/非TTY会拒绝，不是开箱独立模型循环。

> **亮点**：[Q02](../../plugins/unlinearity--dsh-code/INSIGHT.md#research-q02)终端输入/事件接线；[Q03](../../plugins/unlinearity--dsh-code/INSIGHT.md#research-q03)队列与生命周期处理；[Q05](../../plugins/unlinearity--dsh-code/INSIGHT.md#research-q05)版本guard与真实更新整合。

> **思考**：[Q03](../../plugins/unlinearity--dsh-code/INSIGHT.md#research-q03)退出0仍可能flush失败、取消保留队列；[Q04](../../plugins/unlinearity--dsh-code/INSIGHT.md#research-q04)隔离继承Host；[Q05](../../plugins/unlinearity--dsh-code/INSIGHT.md#research-q05)升级/依赖修复非事务。

> **建议**：[Q06](../../plugins/unlinearity--dsh-code/INSIGHT.md#research-q06)先比stderr/人工清单，再验退出/升级分步结果与恢复责任收据。

[查看完整分析](../../plugins/unlinearity--dsh-code/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333691675-root"></a>

## [dsh-codex-auth](../../plugins/suntianc--dsh-codex-auth/INSIGHT.md)

[![GitHub ★ 20](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=20&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/suntianc/dsh-codex-auth) [![npm 30d 1,414](https://img.shields.io/static/v1?label=npm+30d&message=1%2C414&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-codex-auth) [![最新发布 2026-09-02](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-02&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-codex-auth)

> **用途**：希望在 DSH 会话内连贯使用模型、查找来源并保留图片的人，可以据此观察多能力接线。[Q01](../../plugins/suntianc--dsh-codex-auth/INSIGHT.md#research-q01)

> **亮点**：[Q01](../../plugins/suntianc--dsh-codex-auth/INSIGHT.md#research-q01) 和 [Q03](../../plugins/suntianc--dsh-codex-auth/INSIGHT.md#research-q03) 显示，组合包将模型路由、Web 搜索和会话图像保留在 DSH 的服务链内，并对压缩额外保留可移植的回退表述。

> **思考**：[Q02](../../plugins/suntianc--dsh-codex-auth/INSIGHT.md#research-q02) 显示，实际能力依赖受限的预发行宿主版本与非官方上游通道；适配器已注册不能证明账号、额度或服务有效。

> **建议**：[Q04](../../plugins/suntianc--dsh-codex-auth/INSIGHT.md#research-q04) 提出把宿主已加载、能力本地就绪与上游结果分开呈现，并用无账户的受控错误夹具检验是否减少误判。

[查看完整分析](../../plugins/suntianc--dsh-codex-auth/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1427331352-root"></a>

## [dsh-codex-bridge](../../plugins/ak-blank--dsh-codex-bridge/INSIGHT.md)

[![npm 30d 47](https://img.shields.io/static/v1?label=npm+30d&message=47&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-codex-bridge) [![最新发布 2026-08-15](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-15&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-codex-bridge)

> **用途**：已登录Codex的DSH开发者委派自包含任务，须同时验答案/产物与用量；调用方负责上下文整理。

> **亮点**：把只读额度、委派执行、模型/effort护栏和结构化结果连成DSH双工具，减少手工终端接线。参见[Q01](../../plugins/ak-blank--dsh-codex-bridge/INSIGHT.md#research-q01)。

> **思考**：缓存百分比与进程内锁不是额度预留；超时/取消并不回滚已写产物，布尔开关也不能独立证明用户授权。参见[Q03](../../plugins/ak-blank--dsh-codex-bridge/INSIGHT.md#research-q03)。

> **建议**：未验证假设为任务预算/产物收据和未知结果先核后续，比较共享消费、中断和截断下的总用量及重复副作用。参见[Q04](../../plugins/ak-blank--dsh-codex-bridge/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/ak-blank--dsh-codex-bridge/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1340906871-dsh"></a>

## [dsh-codex-guard](../../plugins/akimiya-z--codex-guard--dsh/INSIGHT.md)

[![GitHub ★ 133](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=133&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Akimiya-z/codex-guard)

> **用途**：面向希望在DSH编码会话中扫描未提交Git变更的开发者，交付由人复核的TODO/密钥候选报告；需要强制合并门槛时，本组件的字符串报告不足以担当放行依据。

> **亮点**：将既有 CLI 接入 DSH 工具链，并在 Windows 绕过 cmd shell 传参。增量是接线便利和平台适配，扫描算法归属原 CLI。参见[Q01](../../plugins/akimiya-z--codex-guard--dsh/INSIGHT.md#research-q01)、[Q02](../../plugins/akimiya-z--codex-guard--dsh/INSIGHT.md#research-q02)。

> **思考**：工具描述包含提交主题检查，但调用未传 --commits；同时将执行状态折叠成字符串，不能承担可靠放行。参见[Q03](../../plugins/akimiya-z--codex-guard--dsh/INSIGHT.md#research-q03)。

> **建议**：未验证假设是固定 CLI 版本并输出覆盖与退出状态收据，受限异步执行可能减少 Agent 把调用完成误作检查通过；需六类故障对照，失败时否定。参见[Q05](../../plugins/akimiya-z--codex-guard--dsh/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/akimiya-z--codex-guard--dsh/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335661102-root"></a>

## [dsh-codex-sync](../../plugins/walvez--dsh-codex-sync/INSIGHT.md)

[![GitHub ★ 31](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=31&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Walvez/dsh-codex-sync) [![npm 30d 1,427](https://img.shields.io/static/v1?label=npm+30d&message=1%2C427&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-codex-sync) [![最新发布 2026-10-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-codex-sync)

> **用途**：交替使用 Codex 与 DSH 的开发者可以选取熟悉的项目会话，并在另一个工具回查文字与工作区。

> **亮点**：[Q01](../../plugins/walvez--dsh-codex-sync/INSIGHT.md#research-q01) 与 [Q02](../../plugins/walvez--dsh-codex-sync/INSIGHT.md#research-q02) 显示，插件把源 ID、会话转换、工作区和反向新建副本组合起来，便于在两个工具查回同一项目的文字。

> **思考**：[Q02](../../plugins/walvez--dsh-codex-sync/INSIGHT.md#research-q02) 显示反向只转文字，文件和索引可能分别成功；[Q03](../../plugins/walvez--dsh-codex-sync/INSIGHT.md#research-q03) 显示默认 MCP 镜像还可能引入当前环境中的命令和凭据。

> **建议**：[Q04](../../plugins/walvez--dsh-codex-sync/INSIGHT.md#research-q04) 提出用经过核对的预览摘要绑定实际迁移与恢复记录，对照历史分歧和部分失败。

[查看完整分析](../../plugins/walvez--dsh-codex-sync/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1424175035-root"></a>

## [dsh-computer-use](../../plugins/ljl454--dsh-computer-use/INSIGHT.md)

[![GitHub ★ 103](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=103&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/LJL454/dsh-computer-use) [![npm 30d 2,306](https://img.shields.io/static/v1?label=npm+30d&message=2%2C306&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-computer-use-ljl454) [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-computer-use-ljl454)

> **用途**：Windows GUI 测试人员可以在 DSH 中核对获准测试窗口的截图和会话归属。[Q01](../../plugins/ljl454--dsh-computer-use/INSIGHT.md#research-q01)

> **亮点**：把授权范围、观察帧与应用运行环境接到 DSH 会话，帮助读者区分看到什么与已发送什么。[Q01](../../plugins/ljl454--dsh-computer-use/INSIGHT.md#research-q01) [Q02](../../plugins/ljl454--dsh-computer-use/INSIGHT.md#research-q02)

> **思考**：启用会话、取得截图或发出审批均不是完成标志；环境未就绪、帧过期和目标变化需要独立处理。[Q02](../../plugins/ljl454--dsh-computer-use/INSIGHT.md#research-q02)

> **建议**：用可见窗口身份、环境和阶段报告验证是否减少错页或重复操作。未验证。[Q03](../../plugins/ljl454--dsh-computer-use/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/ljl454--dsh-computer-use/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1423059076-root"></a>

## [dsh-confirm-gate](../../plugins/steelunion--dsh-confirm-gate/INSIGHT.md)

[![GitHub ★ 84](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=84&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/SteelUnion/dsh-confirm-gate) [![npm 30d 230](https://img.shields.io/static/v1?label=npm+30d&message=230&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@steelunion/dsh-confirm-gate) [![最新发布 2026-11-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@steelunion/dsh-confirm-gate)

> **用途**：允许代理连续改文件的 DSH 用户可用累计次数判断何时重新确认方向，目标是提醒和审批接点，而非准确计算金额或修改文件数。[Q01](../../plugins/steelunion--dsh-confirm-gate/INSIGHT.md#research-q01)

> **亮点**：相对人工查看和逐次审批，它把连续工作组织成按轮累计、阈值升级的提醒链，便于用户在明确接点重新决策；这是工具事件与上下文通知的组合，不是新的隔离机制。[Q01](../../plugins/steelunion--dsh-confirm-gate/INSIGHT.md#research-q01)

> **思考**：识别语子串会放行整轮，未知工具名可不计数，一次调用又可能批量修改；因而次数不能代表严格成本边界。默认patch名称与作用域包名的解析也仍需澄清。[Q03](../../plugins/steelunion--dsh-confirm-gate/INSIGHT.md#research-q03) 计数在执行前增加，拒绝与失败也消耗次数；消息集合是否为增量尚未核查，可能影响每轮状态连续性。

> **建议**：可验证结构化确认事件是否能保留累计提醒的便利，同时减少讨论确认词导致的无意放行；同轨迹对照误放行和人工动作，任一指标恶化时放弃该方向。这是未实现假设。[Q05](../../plugins/steelunion--dsh-confirm-gate/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/steelunion--dsh-confirm-gate/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333961389-root"></a>

## [dsh-context](../../plugins/bowenliang123--dsh-context/INSIGHT.md)

[![GitHub ★ 5,702](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=5%2C702&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/bowenliang123/dsh-context) [![npm 30d 526,734](https://img.shields.io/static/v1?label=npm+30d&message=526%2C734&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-context) [![最新发布 2026-12-22](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-22&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-context)

> **用途**：适合在 DSH 长会话中需要定位工具返回、上下文替换和用量变化的开发者。

> **亮点**：[Q01](../../plugins/bowenliang123--dsh-context/INSIGHT.md#research-q01) 说明如何从主会话进入诊断。[Q02](../../plugins/bowenliang123--dsh-context/INSIGHT.md#research-q02) 将保留最近窗口、限定的轮次摘要和按版本对齐的细节接在同一请求视图。

> **思考**：[Q02](../../plugins/bowenliang123--dsh-context/INSIGHT.md#research-q02) 的最近窗口只比较最后一个请求的序号，简报也只展开前三项输入。追查被替换的系统内容还受归档清理限制。[Q03](../../plugins/bowenliang123--dsh-context/INSIGHT.md#research-q03) 中的输出速度不含首个 token 前的等待，余额也不能代替单次账单。

> **建议**：[Q04](../../plugins/bowenliang123--dsh-context/INSIGHT.md#research-q04) 提出在界面并列当前头部、可见窗口末端及缺失状态，对比是否能少把旧窗口错归给新请求。

[查看完整分析](../../plugins/bowenliang123--dsh-context/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1337269177-root"></a>

## [dsh-dcp](../../plugins/fan56--dsh-dcp/INSIGHT.md)

[![GitHub ★ 21](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=21&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/fan56/dsh-dcp) [![npm 30d 6,883](https://img.shields.io/static/v1?label=npm+30d&message=6%2C883&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@aiwayds/dsh-dcp) [![最新发布 2026-11-30](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-30&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@aiwayds/dsh-dcp)

> **用途**：反复跑有大量结构化工具记录的长工程会话，需要在压缩后继续依据短摘要推进工作。[Q01](../../plugins/fan56--dsh-dcp/INSIGHT.md#research-q01)

> **亮点**：同一固定上下文的摘要由本地规则决定，可检查工具调用、错误和待办如何进入简短检查点。[Q01](../../plugins/fan56--dsh-dcp/INSIGHT.md#research-q01)

> **思考**：上下文预算使用估计并多次删减，可能截掉约束。无额外词元指摘要阶段，不能代表全任务节省。[Q03](../../plugins/fan56--dsh-dcp/INSIGHT.md#research-q03)

> **建议**：给关键摘要项加可追溯索引可能改善续跑，需与默认模型和普通摘录做对照。[Q05](../../plugins/fan56--dsh-dcp/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/fan56--dsh-dcp/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1436077930-root"></a>

## [dsh-deep-ptc-mode](../../plugins/lishize20040802-rgb--dsh-deep-ptc-mode/INSIGHT.md)

[![GitHub ★ 118](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=118&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/lishize20040802-rgb/dsh-deep-ptc-mode) [![npm 30d 23,740](https://img.shields.io/static/v1?label=npm+30d&message=23%2C740&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-deep-ptc-mode) [![最新发布 2026-12-08](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-08&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-deep-ptc-mode)

> **用途**：开发者在一次持续的 DSH 开发任务中需要确认需求变化、追查验收和核对测试实例授权。

> **亮点**：[Q01](../../plugins/lishize20040802-rgb--dsh-deep-ptc-mode/INSIGHT.md#research-q01) 把确认和变更接入任务投影，同一处保留历史回执。

> **思考**：[Q02](../../plugins/lishize20040802-rgb--dsh-deep-ptc-mode/INSIGHT.md#research-q02) 客户端确认卡片收到与人类作出决定需要分别验证，测试授权也需要核对宿主边界。

> **建议**：[Q04](../../plugins/lishize20040802-rgb--dsh-deep-ptc-mode/INSIGHT.md#research-q04) 同一合成开发任务下，事件化简报可能减少改需求时遗漏确认，但新增交互等待也会增加成本。

[查看完整分析](../../plugins/lishize20040802-rgb--dsh-deep-ptc-mode/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1336186233-root"></a>

## [dsh-defend](../../plugins/perrylink--dsh-defend/INSIGHT.md)

[![GitHub ★ 31](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=31&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/PerryLink/dsh-defend) [![npm 30d 4,658](https://img.shields.io/static/v1?label=npm+30d&message=4%2C658&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-defend) [![最新发布 2026-11-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-defend)

> **用途**：DSH 管理者需要在自动化任务中理解某内容是否经过策略以及操作是否实际发生。

> **亮点**：[Q01](../../plugins/perrylink--dsh-defend/INSIGHT.md#research-q01) [Q02](../../plugins/perrylink--dsh-defend/INSIGHT.md#research-q02) 把内容检测、宿主 pause/拒绝和诊断组合到三个处理点。

> **思考**：[Q02](../../plugins/perrylink--dsh-defend/INSIGHT.md#research-q02) 工具后决策不能逆转执行，[Q03](../../plugins/perrylink--dsh-defend/INSIGHT.md#research-q03) 的审计也可能降级。

> **建议**：[Q04](../../plugins/perrylink--dsh-defend/INSIGHT.md#research-q04) 提议明确展示当前处理阶段与已执行状态，并验证能否减少误判。

[查看完整分析](../../plugins/perrylink--dsh-defend/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1300173275-extensions-dsh"></a>

## [dsh-deja](../../plugins/vshulcz--deja-vu--extensions-dsh/INSIGHT.md)

[![GitHub ★ 1,768](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C768&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/vshulcz/deja-vu) [![npm 30d 9,375](https://img.shields.io/static/v1?label=npm+30d&message=9%2C375&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-deja) [![最新发布 2026-12-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-deja)

> **用途**：开发者迁移编码助手或在多个本机会话复用已有排障信息，但只记得错误、文件或几句正文，无法凭会话标题知道原始出处。

> **亮点**：[Q01](../../plugins/vshulcz--deja-vu--extensions-dsh/INSIGHT.md#research-q01) 在宿主内提供本机跨助手查询，同时保留限定 DSH 的手工正文搜索。[Q02](../../plugins/vshulcz--deja-vu--extensions-dsh/INSIGHT.md#research-q02) 两种分发汇合到同一宿主入口，CLI 兼容逻辑和日常人工查询分开。[Q03](../../plugins/vshulcz--deja-vu--extensions-dsh/INSIGHT.md#research-q03) 缓存与压缩前后调度使回忆机制可以针对具体会话跟踪。

> **思考**：[Q01](../../plugins/vshulcz--deja-vu--extensions-dsh/INSIGHT.md#research-q01) 索引命中可能无法打开，访问控制和可见范围取决于宿主。[Q03](../../plugins/vshulcz--deja-vu--extensions-dsh/INSIGHT.md#research-q03) 自动模式会将本机历史交给模型并记入缓存。查询成功与内容适用性需要分别验证。

> **建议**：[Q04](../../plugins/vshulcz--deja-vu--extensions-dsh/INSIGHT.md#research-q04) 对同一错误但不同代码版本的旧会话明确显示来源和版本，或能减少沿用过期排障建议。通过同任务对照可检验，若错误下降不明显或核对时间抵消收益则不支持。

[查看完整分析](../../plugins/vshulcz--deja-vu--extensions-dsh/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1344714002-root"></a>

## [dsh-dep-vuln-scan](../../plugins/988hj7tczd-oss--dsh-dep-vuln-scan/INSIGHT.md)

[![npm 30d 103](https://img.shields.io/static/v1?label=npm+30d&message=103&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-dep-vuln-scan) [![最新发布 2026-08-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-dep-vuln-scan)

> **用途**：面向在DSH里维护多语言项目、希望先看到锁定依赖是否匹配已知OSV公告的开发者。输入是目录/单锁文件、生态过滤和fast/full，输出包版本、公告、修复建议与可重放报告。插件只建议命令，不运行安装或改锁文件。

> **亮点**：把多生态锁输入、批量ID/共享详情查询与宿主可重放报告统一，减少手工切换；只读建议，不是新漏洞情报或可利用性验证。详见[Q02](../../plugins/988hj7tczd-oss--dsh-dep-vuln-scan/INSIGHT.md#research-q02)。

> **思考**：同生态多锁来源被最后路径覆盖，fixed未按包/区间完整约束且多漏洞仍取最小；扫描cap静默、错误时也可显示0受影响，不能据此clean，未运行真实公告对照。详见[Q03](../../plugins/988hj7tczd-oss--dsh-dep-vuln-scan/INSIGHT.md#research-q03)。

> **建议**：可探索包occurrence来源与四段覆盖收据，并按生态/分支求所有公告修复约束，无法证明时给候选；比较错源/欠修复/假clean与成本，未实现。详见[Q06](../../plugins/988hj7tczd-oss--dsh-dep-vuln-scan/INSIGHT.md#research-q06)。

[查看完整分析](../../plugins/988hj7tczd-oss--dsh-dep-vuln-scan/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1337271325-root"></a>

## [dsh-design-qa](../../plugins/sunxin-ai--dsh-design-qa/INSIGHT.md)

[![GitHub ★ 44](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=44&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/sunxin-ai/dsh-design-qa) [![npm 30d 1,261](https://img.shields.io/static/v1?label=npm+30d&message=1%2C261&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-design-qa) [![最新发布 2026-08-20](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-20&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-design-qa)

> **用途**：前端开发者要把设计稿上的文字和位置交给纯文本模型核对。

> **亮点**：可把截图问题直接交给视觉模型，减少人工转述。[Q01](../../plugins/sunxin-ai--dsh-design-qa/INSIGHT.md#research-q01)

> **思考**：拒绝截断答案仍无法排除流畅的错读，谁来验收按钮文字？[Q02](../../plugins/sunxin-ai--dsh-design-qa/INSIGHT.md#research-q02)

> **建议**：分区域提问并允许报告看不清，或能减少密集界面上的遗漏。[Q03](../../plugins/sunxin-ai--dsh-design-qa/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/sunxin-ai--dsh-design-qa/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335980444-root"></a>

## [dsh-diff-approval](../../plugins/9087--dsh-diff-approval/INSIGHT.md)

[![GitHub ★ 15](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=15&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/9087/dsh-diff-approval) [![npm 30d 4,518](https://img.shields.io/static/v1?label=npm+30d&message=4%2C518&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-diff-approval) [![最新发布 2026-11-02](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-02&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-diff-approval)

> **用途**：与 Agent 共同编辑代码的开发者可在会话旁逐文件和逐块审阅，实际盘面与测试仍是验收依据。

> **亮点**：[Q01](../../plugins/9087--dsh-diff-approval/INSIGHT.md#research-q01) 支持把改动、引用与批注接到会话审阅流程，降低往返定位的潜在负担；它是已有写入后的审阅辅助。

> **思考**：[Q02](../../plugins/9087--dsh-diff-approval/INSIGHT.md#research-q02) 的普通回退没有所见内容比较前提，Undo读比较也不是原子比较发布；新建删除和重启不享有普遍Undo保证。

> **建议**：[Q04](../../plugins/9087--dsh-diff-approval/INSIGHT.md#research-q04) 提出未验证方向，将显示摘要与后端原子比较发布、持久和部分完成回执结合；并发与中断对照若不减少误覆盖及总恢复时间则放弃。

[查看完整分析](../../plugins/9087--dsh-diff-approval/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1424063534-plugins-dsh-domain-bridge"></a>

## [dsh-domain-bridge](../../plugins/1lany2a--dsh-domain-role--plugins-dsh-domain-bridge/INSIGHT.md)

[![GitHub ★ 11](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=11&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/1Lany2a/dsh-domain-role) [![npm 30d 377](https://img.shields.io/static/v1?label=npm+30d&message=377&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-domain-bridge) [![最新发布 2026-10-18](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-18&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-domain-bridge)

> **用途**：面向按业务域分工的DSH会话协作，要求目标、暂停级和消息处理结果可追溯，不能只以delivered推断业务办结。

> **亮点**：把域寻址、分层暂停、持久队列与会话/模型接线组合，并加入跨进程状态锁、投递租约和可查询队列；增量是协作控制面，不是业务隔离或exactly-once。[Q01](../../plugins/1lany2a--dsh-domain-role--plugins-dsh-domain-bridge/INSIGHT.md#research-q01)、[Q03](../../plugins/1lany2a--dsh-domain-role--plugins-dsh-domain-bridge/INSIGHT.md#research-q03)

> **思考**：持久认领已实现，但投递成功与终态非原子；追加队列不走重写锁，损坏暂停状态可放行。hub仅按Host判本机，不能独立证明请求身份。[Q04](../../plugins/1lany2a--dsh-domain-role--plugins-dsh-domain-bridge/INSIGHT.md#research-q04)、[Q10](../../plugins/1lany2a--dsh-domain-role--plugins-dsh-domain-bridge/INSIGHT.md#research-q10)

> **建议**：在现有租约上加入稳定消费ID、接收端去重/完成收据、fencing及统一所有inbox写者协议，比较故障后重复/漏投及恢复负担；不是把已实现租约算新设想。[Q08](../../plugins/1lany2a--dsh-domain-role--plugins-dsh-domain-bridge/INSIGHT.md#research-q08)

[查看完整分析](../../plugins/1lany2a--dsh-domain-role--plugins-dsh-domain-bridge/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333754646-root"></a>

## [dsh-doublecheck](../../plugins/perrylink--dsh-doublecheck/INSIGHT.md)

[![GitHub ★ 58](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=58&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/PerryLink/dsh-doublecheck) [![npm 30d 5,123](https://img.shields.io/static/v1?label=npm+30d&message=5%2C123&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-doublecheck) [![最新发布 2026-10-19](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-19&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-doublecheck)

> **用途**：反复在需求不清时改代码、收尾缺测试证据的开发者，可在非关键任务中把规格和测试轨迹带回交付复核，见 [Q01](../../plugins/perrylink--dsh-doublecheck/INSIGHT.md#research-q01)。

> **亮点**：将需求规格、测试轨迹、评审和阶段裁决放同一会话，真实支持工作流checker和缺服务降级；效果与全部工具覆盖未验，见 [Q01](../../plugins/perrylink--dsh-doublecheck/INSIGHT.md#research-q01)至 [Q04](../../plugins/perrylink--dsh-doublecheck/INSIGHT.md#research-q04)。

> **思考**：默认remind不会挡写；测试依工具/命令/结果文本，gate的deliverable允许warn/skip，评审不可用不等于已证质量，见 [Q03](../../plugins/perrylink--dsh-doublecheck/INSIGHT.md#research-q03)、[Q04](../../plugins/perrylink--dsh-doublecheck/INSIGHT.md#research-q04)。

> **建议**：未验证方向是突出证据完备三态和报告调用的模型/写盘副作用，比较未知评审/写失败时的误判与阅读成本，见 [Q06](../../plugins/perrylink--dsh-doublecheck/INSIGHT.md#research-q06)。

[查看完整分析](../../plugins/perrylink--dsh-doublecheck/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335988605-root"></a>

## [dsh-engineering-workflow](../../plugins/82c86b8z86-stack--dsh-engineering-workflow/INSIGHT.md)

[![GitHub ★ 5](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=5&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/82c86b8z86-stack/dsh-engineering-workflow)

> **用途**：团队希望对复杂工程任务进行需求、计划、TDD、委派与验收约束。

> **亮点**：打包五阶段工程方法与 DSH preset/Skill 工具组合，减少手工配置。详见[Q01](../../plugins/82c86b8z86-stack--dsh-engineering-workflow/INSIGHT.md#research-q01)。

> **思考**：自动同步同名 preset 目录时无备份覆写用户改动/删除附加文件；默认公告影响未选 preset 的新会话。详见[Q02](../../plugins/82c86b8z86-stack--dsh-engineering-workflow/INSIGHT.md#research-q02)。

> **建议**：加入版本化/备份合并与轻量低风险路径、按选中 preset 公告，可降低采用摩擦；待验证。详见[Q03](../../plugins/82c86b8z86-stack--dsh-engineering-workflow/INSIGHT.md#research-q03)。

[查看完整分析](../../plugins/82c86b8z86-stack--dsh-engineering-workflow/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1372993989-root"></a>

## [dsh-eteams](../../plugins/2507483326--dsh-eteams/INSIGHT.md)

[![GitHub ★ 2](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/2507483326/dsh-eteams) [![npm 30d 1,404](https://img.shields.io/static/v1?label=npm+30d&message=1%2C404&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-eteams) [![最新发布 2026-09-22](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-22&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-eteams)

> **用途**：需要角色分工和持续交接的DSH任务，需人工定义独立验收与共享目录责任。详见[Q01](../../plugins/2507483326--dsh-eteams/INSIGHT.md#research-q01)。

> **亮点**：把手工多会话交接变成任务合同、成员副本、attempt token和事件/邮箱持久单元，角色可用不同模型；不把本地状态或角色数当效果。详见[Q01](../../plugins/2507483326--dsh-eteams/INSIGHT.md#research-q01)。

> **思考**：非空报告即完成、依赖/链为弱序，spawn和文件不受DB事务回滚；启动10s快扫与60s grace可遗漏近期死尝试。详见[Q04](../../plugins/2507483326--dsh-eteams/INSIGHT.md#research-q04)。

> **建议**：持久受理intent/固定childID、输入产物版本和独立验收收据，延期补判并区分查询未知与死亡，按崩溃/假完成反例证伪。详见[Q08](../../plugins/2507483326--dsh-eteams/INSIGHT.md#research-q08)。

[查看完整分析](../../plugins/2507483326--dsh-eteams/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1365519118-root"></a>

## [dsh-evidence-gate](../../plugins/aaronandwork--dsh-evidence-gate/INSIGHT.md)

[![GitHub ★ 6](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=6&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/AaronandWork/dsh-evidence-gate) [![npm 30d 888](https://img.shields.io/static/v1?label=npm+30d&message=888&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@aaronandwork/dsh-evidence-gate) [![最新发布 2026-09-12](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-12&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@aaronandwork/dsh-evidence-gate)

> **用途**：面向需要把亲测、引用和猜测分开的 DSH 会话；合格答复仍需逐项复查事实与原始证据。详见[Q01](../../plugins/aaronandwork--dsh-evidence-gate/INSIGHT.md#research-q01)。

> **亮点**：相较单纯提醒或静态提示，插件把工具活动做成持久、按会话可查的核验线索，并记录亲测/引用/猜测的处理结果；其辅助复核价值取决于模型调用和人工回查，不能称为强制事实门。详见[Q01](../../plugins/aaronandwork--dsh-evidence-gate/INSIGHT.md#research-q01)。

> **思考**：“已实证”可由同名、子串、单词、跨会话活动或仅存在路径触发，且未核对工具成功、内容、时间和主张语义；弱命中仍返回 verified。这使裁定标签可能超过证据强度。详见[Q03](../../plugins/aaronandwork--dsh-evidence-gate/INSIGHT.md#research-q03)。

> **建议**：未验证方向是把证据绑定委派关系、成功状态、内容/版本与时间，弱关联降为待复核，并在提交最终答复前检查承载结论的裁定；用固定误判夹具评估假阳性、假阴性和成本。详见[Q05](../../plugins/aaronandwork--dsh-evidence-gate/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/aaronandwork--dsh-evidence-gate/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334811048-root"></a>

## [dsh-expert-mode](../../plugins/asher-2000--dsh-expert-mode/INSIGHT.md)

[![GitHub ★ 14](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=14&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Asher-2000/dsh-expert-mode) [![npm 30d 307](https://img.shields.io/static/v1?label=npm+30d&message=307&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-expert-mode) [![最新发布 2026-08-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-expert-mode)

> **用途**：面向跨前后端、数据或内容等多个领域的复合任务。协调官应选择合适方法、分配目标并回收带证据的结果，合格交付仍由用户具体验收决定，专家角色数量不表示专业正确性。相对普通subagent，这个预设提供领域persona、按需方法、文件消息和任务板，是现成协作约定与入口组合。简单任务保留直接做的通道，有助避免固定多agent成本；法务与金融角色只是提示词，不能据名称赋予资质或真实专业验证。

> **亮点**：[Q01](../../plugins/asher-2000--dsh-expert-mode/INSIGHT.md#research-q01) 与 [Q02](../../plugins/asher-2000--dsh-expert-mode/INSIGHT.md#research-q02) 支持领域方法与宿主spawn、文件协作协议的组合增量。任务板和总线提供持久材料，模型必须主动调用；角色数量与提示内容不构成专业效果证据。

> **思考**：[Q03](../../plugins/asher-2000--dsh-expert-mode/INSIGHT.md#research-q03) 的核心问题是运行状态与预设部署同树，apply清理可能破坏协作持久性；认领代码未呈现原子锁，package.files未列必需router目录。提示质量门也不能替代产物真实验收。

> **建议**：[Q05](../../plugins/asher-2000--dsh-expert-mode/INSIGHT.md#research-q05) 提出资源/运行态隔离加原子租约和交付版本绑定，未验证；应对照重载损失、重复认领和陈旧交付接受率，出现迁移破坏则否定收益。

[查看完整分析](../../plugins/asher-2000--dsh-expert-mode/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333463381-root"></a>

## [dsh-fail-logger](../../plugins/areium--dsh-fail-logger/INSIGHT.md)

[![GitHub ★ 10](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=10&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Areium/dsh-fail-logger) [![npm 30d 1,149](https://img.shields.io/static/v1?label=npm+30d&message=1%2C149&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-fail-logger) [![最新发布 2026-08-19](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-19&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-fail-logger)

> **用途**：面向反复排查工具错误的 DSH 使用者，把散落会话中的失败沉淀为后续可加载的本地记录。

> **亮点**：相对人工翻查会话日志，插件把明确标记的工具失败变成按原因计数和分类的本地 Skill，并可在后续步骤提供预防提示。它没有模型修复器或自动纠错保证，贡献是把运行事实组织成可复用恢复资料；规则注入的行为影响应单独评估。[Q01](../../plugins/areium--dsh-fail-logger/INSIGHT.md#research-q01)

> **思考**：能否可靠保存失败记录决定后续记忆价值。flush 在 writeAtomic 状态文件之前就 dirty=false，而 catch 只安排再次调用 flush，没有恢复 dirty；下一次回调可能直接被开头 guard 忽略。因此写失败不必然如注释所说保持重试，Skill 写失败时还可能出现账本已提交而文本未更新。该路径来自源码顺序，未执行故障复现。[Q02](../../plugins/areium--dsh-fail-logger/INSIGHT.md#research-q02)

> **建议**：可提出未验证的事件账本加可重建投影方案：先给增量稳定 ID，原子提交账本后独立生成 Skill，失败只重做投影，提交完成前保持 dirty。用状态写失败、Skill 写失败和双进程竞争注入验证，若出现丢事件、重复计数或投影不能收敛，方案即不成立；额外 ID 和恢复元数据会增加维护成本。[Q04](../../plugins/areium--dsh-fail-logger/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/areium--dsh-fail-logger/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333132389-root"></a>

## [dsh-find-plugins](../../plugins/nagi-ovo--dsh-find-plugins/INSIGHT.md)

[![GitHub ★ 182](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=182&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Nagi-ovo/dsh-find-plugins)

> **用途**：需要按任务寻找 DSH 插件且不了解仓库名和装法的用户。

> **亮点**：[Q01](../../plugins/nagi-ovo--dsh-find-plugins/INSIGHT.md#research-q01) 以公共 topic 当前地址整理候选，[Q02](../../plugins/nagi-ovo--dsh-find-plugins/INSIGHT.md#research-q02) 将装法和风险复核分为显式步骤。

> **思考**：[Q01](../../plugins/nagi-ovo--dsh-find-plugins/INSIGHT.md#research-q01) 搜索窗口有上限，[Q02](../../plugins/nagi-ovo--dsh-find-plugins/INSIGHT.md#research-q02) 安装确认是 Agent 流程约定，权限仍由宿主和目标包决定。

> **建议**：[Q04](../../plugins/nagi-ovo--dsh-find-plugins/INSIGHT.md#research-q04) 将搜索不完整和截断信息传给上层，检验是否减少把未发现当成不存在。

[查看完整分析](../../plugins/nagi-ovo--dsh-find-plugins/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1423215448-root"></a>

## [dsh-folderwatch](../../plugins/11111353535--dsh-folderwatch/INSIGHT.md)



> **用途**：面向开发会话等待构建报告、下载或共享目录交接的用户。插件提供五个folderwatch工具与/watch命令，按目录元数据变化生成消息，可wake新回合或queue到后续步骤。它不直接理解报告内容，不保证构建/测试业务成功，也不是文件内容备份或可靠事件日志。

> **亮点**：以快照差分为主、fs.watch提示为辅，结合quiet/上限/冷却与Agent消息入口减少主动查目录。详见[Q02](../../plugins/11111353535--dsh-folderwatch/INSIGHT.md#research-q02)。

> **思考**：stat递归会跟随目录链接，partial/不可读仍作差分；共享echo不区分成功写或会话，目标失效可fallback别Agent；批次先drain且送达Promise未await。详见[Q03](../../plugins/11111353535--dsh-folderwatch/INSIGHT.md#research-q03)至[Q05](../../plugins/11111353535--dsh-folderwatch/INSIGHT.md#research-q05)。

> **建议**：可探索扫描质量/物理root与owner绑定、成功写echo和批次受理ack，比较误报/漏报/错收件和恢复成本；未实现。详见[Q06](../../plugins/11111353535--dsh-folderwatch/INSIGHT.md#research-q06)。

[查看完整分析](../../plugins/11111353535--dsh-folderwatch/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335005109-root"></a>

## [dsh-genui](../../plugins/lhuans--dsh-genui/INSIGHT.md)

[![GitHub ★ 74](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=74&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/lhuans/dsh-genui) [![npm 30d 107,810](https://img.shields.io/static/v1?label=npm+30d&message=107%2C810&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-genui) [![最新发布 2026-11-20](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-20&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-genui)

> **用途**：需要在 DSH 回答中核对小图表或收集少量参数的用户，可以让模型输出界面 schema。

> **亮点**：[Q01](../../plugins/lhuans--dsh-genui/INSIGHT.md#research-q01) 在原助手界面内渲染模型生成的卡片，[Q02](../../plugins/lhuans--dsh-genui/INSIGHT.md#research-q02) 区分初次加载和重载后资源恢复。

> **思考**：[Q03](../../plugins/lhuans--dsh-genui/INSIGHT.md#research-q03) 续聊把完整 state 与提示写入输入，[Q04](../../plugins/lhuans--dsh-genui/INSIGHT.md#research-q04) HTTP 成功也可能只更新内存。需要验证实际消息和重启状态。

> **建议**：[Q05](../../plugins/lhuans--dsh-genui/INSIGHT.md#research-q05) 提出在动作送出前展示将提交的字段及目标会话，检验是否减少误传。尚无对照结果。

[查看完整分析](../../plugins/lhuans--dsh-genui/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333375597-root"></a>

## [dsh-github](../../plugins/pivotstackintelligence--dsh-github/INSIGHT.md)

[![GitHub ★ 92](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=92&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/PivotStackIntelligence/dsh-github) [![npm 30d 1,118](https://img.shields.io/static/v1?label=npm+30d&message=1%2C118&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-github) [![最新发布 2026-08-14](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-14&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-github)

> **用途**：编码用户想在会话旁检查改动和提交。

> **亮点**：[Q01](../../plugins/pivotstackintelligence--dsh-github/INSIGHT.md#research-q01) 将 diff 与提交放到当前会话。

> **思考**：[Q02](../../plugins/pivotstackintelligence--dsh-github/INSIGHT.md#research-q02) 删除不可逆，同步分步失败需核对。

> **建议**：[Q03](../../plugins/pivotstackintelligence--dsh-github/INSIGHT.md#research-q03) 对照终端测切换时间。

[查看完整分析](../../plugins/pivotstackintelligence--dsh-github/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333457991-root"></a>

## [dsh-github](../../plugins/perrylink--dsh-github/INSIGHT.md)

[![GitHub ★ 31](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=31&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/PerryLink/dsh-github) [![npm 30d 8,145](https://img.shields.io/static/v1?label=npm+30d&message=8%2C145&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@perrylink/dsh-github) [![最新发布 2026-11-03](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-03&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@perrylink/dsh-github)

> **用途**：适合经常在 DSH 内复核一批 GitHub PR 的维护者，可先核对规则发现及目标 head，见 [Q01](../../plugins/perrylink--dsh-github/INSIGHT.md#research-q01)。

> **亮点**：让审查、GitHub 操作及 DSH 任务在同一回合衔接，见 [Q01](../../plugins/perrylink--dsh-github/INSIGHT.md#research-q01)。可先单独分析差异，再由显式步骤发评论和检查，见 [Q03](../../plugins/perrylink--dsh-github/INSIGHT.md#research-q03)。

> **思考**：哪些路径会未经工具审批写入？轮询、CI 与无提示高权限有不同分支，且并发与查询失败会削弱去重，见 [Q02](../../plugins/perrylink--dsh-github/INSIGHT.md#research-q02) 与 [Q03](../../plugins/perrylink--dsh-github/INSIGHT.md#research-q03)。

> **建议**：让独立发布读入绑定 head、规则版本和范围的收据，可能减少旧结论复用或重复发布。用并发和规则变更回放检验，见 [Q04](../../plugins/perrylink--dsh-github/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/perrylink--dsh-github/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1339462797-root"></a>

## [dsh-github-router](../../plugins/angeloszou--dsh-github-router/INSIGHT.md)

[![GitHub ★ 3](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/AngelosZou/dsh-github-router) [![npm 30d 1,602](https://img.shields.io/static/v1?label=npm+30d&message=1%2C602&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-github-router) [![最新发布 2026-09-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-github-router)

> **用途**：网络受限的Agent需要有来源标注的GitHub资料读取。详见[Q01](../../plugins/angeloszou--dsh-github-router/INSIGHT.md#research-q01)。

> **亮点**：将多传输故障处理和PR逐部分取数封装为Agent读取流程，减少shell重试与人工拼接。详见[Q01](../../plugins/angeloszou--dsh-github-router/INSIGHT.md#research-q01)。

> **思考**：URL缓存不绑定凭据主体，本地路径以origin匹配替代授权闭合；分页、HTML候选与镜像也限制完整性。详见[Q04](../../plugins/angeloszou--dsh-github-router/INSIGHT.md#research-q04)。

> **建议**：可研究身份分区缓存与对象/SHA/分页/截断来源清单，按换身份和错对象反例比较错误复用。当前未验证。详见[Q07](../../plugins/angeloszou--dsh-github-router/INSIGHT.md#research-q07)。

[查看完整分析](../../plugins/angeloszou--dsh-github-router/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1466046072-root"></a>

## [dsh-godbot](../../plugins/renjiegod--godbot/INSIGHT.md)

[![GitHub ★ 174](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=174&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/renjiegod/godbot)

> **用途**：同一个开发者用多个本机 Agent 处理文档、代码核对或测试，对分派和交接结果做人工复核。

> **亮点**：[Q01](../../plugins/renjiegod--godbot/INSIGHT.md#research-q01) 将 DSH 宿主的工作板、回执和人工接手指引带入同一个本机工作区。

> **思考**：[Q02](../../plugins/renjiegod--godbot/INSIGHT.md#research-q02) 写入主控切换和失败恢复须实测。权限预设的应用范围还受宿主及活跃会话影响。

> **建议**：[Q04](../../plugins/renjiegod--godbot/INSIGHT.md#research-q04) 在相同多会话交付中，持久化交接可能降低漏交与重复转述，需对照重启和并发状态。

[查看完整分析](../../plugins/renjiegod--godbot/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333504012-root"></a>

## [dsh-godot-skill](../../plugins/akira399--dsh-godot-skill/INSIGHT.md)

[![GitHub ★ 56](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=56&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/akira399/dsh-godot-skill)

> **用途**：在DSH开发Godot4小游戏时加载中文节点/API与流程参考。见 [Q01](../../plugins/akira399--dsh-godot-skill/INSIGHT.md#research-q01)。

> **亮点**：中文参考和模板随插件激活/卸载，统一分发；不增加引擎控制、自主循环或目标平台验收。见 [Q03](../../plugins/akira399--dsh-godot-skill/INSIGHT.md#research-q03)。

> **思考**：verify只测语法/文件/mock注册，disposer断言不核真实disposer；正文没有绑定Godot小版本或可玩导出回执。见 [Q02](../../plugins/akira399--dsh-godot-skill/INSIGHT.md#research-q02)。

> **建议**：以固定版本的最小可玩原型验收包替代泛化完成承诺；若官方示例更省事或不减不可玩结果即推翻。见 [Q04](../../plugins/akira399--dsh-godot-skill/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/akira399--dsh-godot-skill/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334136067-root"></a>

## [dsh-harmony](../../plugins/memorax-ai--dsh-harmony/INSIGHT.md)

[![GitHub ★ 21](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=21&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/memorax-ai/dsh-harmony) [![npm 30d 2,811](https://img.shields.io/static/v1?label=npm+30d&message=2%2C811&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-harmony) [![最新发布 2026-10-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-harmony)

> **用途**：需要协调多个自有 DSH 插件补丁的维护者可以在一个受控 Profile 查看目标、顺序和配置变化。[Q01](../../plugins/memorax-ai--dsh-harmony/INSIGHT.md#research-q01)

> **亮点**：[Q02](../../plugins/memorax-ai--dsh-harmony/INSIGHT.md#research-q02) 和 [Q03](../../plugins/memorax-ai--dsh-harmony/INSIGHT.md#research-q03) 显示，Harmony 把源码匹配、运行代次、宿主重装与客户端重建接进同一操作链，并保留单项失败与候选恢复信息。

> **思考**：[Q03](../../plugins/memorax-ai--dsh-harmony/INSIGHT.md#research-q03) 和 [Q04](../../plugins/memorax-ai--dsh-harmony/INSIGHT.md#research-q04) 显示，配置已提交仍可能伴随局部变换失败。会话补丁记录用于比较差异，不能独立证明旧会话按原条件运行。

> **建议**：[Q05](../../plugins/memorax-ai--dsh-harmony/INSIGHT.md#research-q05) 提出采集实际入口和客户端的应用收据，通过本地无副作用改动验证是否能减少状态误报。

[查看完整分析](../../plugins/memorax-ai--dsh-harmony/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333258432-root"></a>

## [dsh-hdc-bridge](../../plugins/1na-ko--dsh-hdc-bridge/INSIGHT.md)

[![GitHub ★ 20](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=20&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/1na-ko/dsh-hdc-bridge) [![npm 30d 1,874](https://img.shields.io/static/v1?label=npm+30d&message=1%2C874&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-hdc-bridge) [![最新发布 2026-10-12](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-12&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-hdc-bridge)

> **用途**：[Q01](../../plugins/1na-ko--dsh-hdc-bridge/INSIGHT.md#research-q01) 为在 DSH 内反复改码、部署和看设备的鸿蒙开发者减少手动材料交接；合格结果是正确设备的真实行为，而非exit0。

> **亮点**：[Q01](../../plugins/1na-ko--dsh-hdc-bridge/INSIGHT.md#research-q01) 与 [Q02](../../plugins/1na-ko--dsh-hdc-bridge/INSIGHT.md#research-q02) 把成熟hdc、官方工具链和知识接入原生工具、图片与工程流程，结构化失败/产物核验减少只看命令成功的误判；不把上游协议/文档算原创。

> **思考**：[Q03](../../plugins/1na-ko--dsh-hdc-bridge/INSIGHT.md#research-q03) 的preferred设备单值需要宿主实例作用域才能兑现会话隔离，工具Shell和面板直接进程也不是同一权限通道。已有Host/Origin等请求栅栏，但多会话设备语义仍未运行验收。

> **建议**：[Q05](../../plugins/1na-ko--dsh-hdc-bridge/INSIGHT.md#research-q05) 用会话/工程/设备/产物收据连接已有状态，检验双设备双工程下的误投与确认负担；当前为未验证假设。

[查看完整分析](../../plugins/1na-ko--dsh-hdc-bridge/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1352680042-root"></a>

## [dsh-honcho](../../plugins/plastic-labs--dsh-honcho/INSIGHT.md)

[![GitHub ★ 34](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=34&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/plastic-labs/dsh-honcho) [![npm 30d 5,937](https://img.shields.io/static/v1?label=npm+30d&message=5%2C937&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@honcho-ai/dsh-honcho) [![最新发布 2026-10-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@honcho-ai/dsh-honcho)

> **用途**：经常重开同一项开发任务的 DSH 开发者，可以让代理在新会话找回此前交接的测试入口和工作约定。

> **亮点**：把以前需人工粘贴的项目交接放进 DSH 的请求路径，先用有上限的首步等待获取资料，后续保持后台刷新，并给出可观察读取状态的诊断入口。主要机制依赖 Honcho 服务和 DSH 宿主挂载。[Q01](../../plugins/plastic-labs--dsh-honcho/INSIGHT.md#research-q01) [Q03](../../plugins/plastic-labs--dsh-honcho/INSIGHT.md#research-q03)

> **思考**：开箱即有自动对话上传，正则脱敏只覆盖已知格式。关闭对话捕获后仍可能发送检索查询或主动保存的文本，同名目录和共享工作区也可能扩大记忆范围。[Q01](../../plugins/plastic-labs--dsh-honcho/INSIGHT.md#research-q01) [Q02](../../plugins/plastic-labs--dsh-honcho/INSIGHT.md#research-q02)

> **建议**：可按项目保存带出处的经人确认的决策卡，只渲染本任务相关项，用跨项目标记与错误率检验能否兼得回忆和数据范围。这项设计尚待验证。[Q04](../../plugins/plastic-labs--dsh-honcho/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/plastic-labs--dsh-honcho/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1401710157-root"></a>

## [dsh-host-rsi](../../plugins/pk14742952-ad--dsh-host-rsi/INSIGHT.md)

[![GitHub ★ 39](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=39&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/pk14742952-AD/dsh-host-rsi)

> **用途**：同一项目反复执行可检验任务时，取用相关经验与归纳执行结果。

> **亮点**：[Q01](../../plugins/pk14742952-ad--dsh-host-rsi/INSIGHT.md#research-q01) 的经验取用移到宿主任务开始处，[Q02](../../plugins/pk14742952-ad--dsh-host-rsi/INSIGHT.md#research-q02) 说明任务变化与后续工具失败可触发检索。

> **思考**：[Q03](../../plugins/pk14742952-ad--dsh-host-rsi/INSIGHT.md#research-q03) 需核对自动追加回合的成本、写入用户任务与回答的范围，以及异常退出时经验的落盘。

> **建议**：[Q04](../../plugins/pk14742952-ad--dsh-host-rsi/INSIGHT.md#research-q04) 通过重复验证任务的启用对照检验自动注入是否改善实际测试，且增加的回合和误命中可接受。

[查看完整分析](../../plugins/pk14742952-ad--dsh-host-rsi/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333786261-root"></a>

## [dsh-IDE](../../plugins/chenw2759-wq--dsh-ide/INSIGHT.md)

[![GitHub ★ 43](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=43&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/chenw2759-wq/dsh-IDE)

> **用途**：在 DSH 聊天旁浏览项目文件和 Git 变更，或从同一界面组织 SSH 远程开发。见 [Q01](../../plugins/chenw2759-wq--dsh-ide/INSIGHT.md#research-q01)。

> **亮点**：面板在 DSH Web 集中浏览和审查，EasySSH 通过模式门面让原生模型工具可以选择远端后端。见 [Q02](../../plugins/chenw2759-wq--dsh-ide/INSIGHT.md#research-q02)。

> **思考**：面板查 sshWorkspaceCore，EasySSH 提供 easysshCore，源码未见桥接。浏览器按 Session 记忆，宿主模式仍是实例全局。见 [Q02](../../plugins/chenw2759-wq--dsh-ide/INSIGHT.md#research-q02) 与 [Q03](../../plugins/chenw2759-wq--dsh-ide/INSIGHT.md#research-q03)。

> **建议**：集中入口可能减少同一改动在聊天、文件和终端之间的切换。试验须区分本地与 SSH，并把正确目标及可复核结果作为门槛。见 [Q05](../../plugins/chenw2759-wq--dsh-ide/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/chenw2759-wq--dsh-ide/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1417110833-root"></a>

## [dsh-inject](../../plugins/john-walks-slow--dsh-inject/INSIGHT.md)

[![GitHub ★ 54](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=54&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/john-walks-slow/dsh-inject) [![npm 30d 1,477](https://img.shields.io/static/v1?label=npm+30d&message=1%2C477&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-inject) [![最新发布 2026-10-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-inject)

> **用途**：比较不同请求格式对模型影响的 DSH 开发者需要查看真实下游请求、原始会话及作用范围，适合用非敏感标记做对照。[Q01](../../plugins/john-walks-slow--dsh-inject/INSIGHT.md#research-q01)

> **亮点**：[Q01](../../plugins/john-walks-slow--dsh-inject/INSIGHT.md#research-q01) [Q02](../../plugins/john-walks-slow--dsh-inject/INSIGHT.md#research-q02) 相比反复输入提示，插件提供会话覆盖、单次队列与角色限定替换，在请求副本中重用。

> **思考**：[Q03](../../plugins/john-walks-slow--dsh-inject/INSIGHT.md#research-q03) 真实请求和会话摘要不同，队列在 provider 确认前已删除，clear 只清预设。远程代理的目的地限制还需核验。

> **建议**：[Q05](../../plugins/john-walks-slow--dsh-inject/INSIGHT.md#research-q05) 把排队、已转发和结果未知分别标记，并以无敏感摘要核对，可能减少重复输入和对发送状态的误判。

[查看完整分析](../../plugins/john-walks-slow--dsh-inject/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1344270011-root"></a>

## [dsh-j-space](../../plugins/anonyjcy--dsh-j-space/INSIGHT.md)

[![GitHub ★ 6](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=6&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/AnonyJcy/dsh-j-space) [![npm 30d 2,043](https://img.shields.io/static/v1?label=npm+30d&message=2%2C043&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@anonyjcy/dsh-j-space) [![最新发布 2026-10-15](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-15&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@anonyjcy/dsh-j-space)

> **用途**：复杂多阶段工程任务中需要持久来源、问题、报告与验收记录的开发者。

> **亮点**：原生preset声明、包内Skill定位和DSH执行authority覆盖让上游协议可进入现有宿主；复杂度不自动授权团队，证据参与者不冒充宿主身份。[Q01](../../plugins/anonyjcy--dsh-j-space/INSIGHT.md#research-q01) [Q03](../../plugins/anonyjcy--dsh-j-space/INSIGHT.md#research-q03)

> **思考**：来源hash、轮次和独立review字段只能约束记录，不能证明结论正确；没有可信hook时依赖agent主动调用，不能称自动强制治理，也不能借上游成绩证明适配效果。[Q02](../../plugins/anonyjcy--dsh-j-space/INSIGHT.md#research-q02) [Q04](../../plugins/anonyjcy--dsh-j-space/INSIGHT.md#research-q04)

> **建议**：未验证假设是来源依赖图提出定向复核建议，以原版全文刷新为保真对照；在有关/无关来源改动故障集上比较漏复核和全成本，漏检增加或成本不降即否定。[Q05](../../plugins/anonyjcy--dsh-j-space/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/anonyjcy--dsh-j-space/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1378138611-root"></a>

## [dsh-jev-guard](../../plugins/7starsseeker--dsh-jev-guard/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/7starsseeker/dsh-jev-guard) [![npm 30d 1,641](https://img.shields.io/static/v1?label=npm+30d&message=1%2C641&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-jev-guard) [![最新发布 2026-10-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-jev-guard)

> **用途**：希望在 DSH 执行 shell 前增加风险判断的用户。

> **亮点**：[Q02](../../plugins/7starsseeker--dsh-jev-guard/INSIGHT.md#research-q02) 把静态与语义判断接入工具前置流程。

> **思考**：[Q03](../../plugins/7starsseeker--dsh-jev-guard/INSIGHT.md#research-q03) 远程故障和 adapter 异常 fail-open，显式降级 off 更会跳过 L0。

> **建议**：[Q05](../../plugins/7starsseeker--dsh-jev-guard/INSIGHT.md#research-q05) 对照现有告警显示可用防护以辅助暂停决策，待检验。

[查看完整分析](../../plugins/7starsseeker--dsh-jev-guard/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1382292535-root"></a>

## [dsh-jev-interceptor](../../plugins/asktheway--dsh-jev-interceptor/INSIGHT.md)

[![GitHub ★ 32](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=32&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/AskTheWay/dsh-jev-interceptor) [![npm 30d 3,180](https://img.shields.io/static/v1?label=npm+30d&message=3%2C180&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-jev-interceptor) [![最新发布 2026-10-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-jev-interceptor)

> **用途**：频繁工具调用且愿校准遥测的开发者，需任务正确/权限不扩和可追全成本，不凭分类响应算成功。

> **亮点**：[Q01](../../plugins/asktheway--dsh-jev-interceptor/INSIGHT.md#research-q01)、[Q02](../../plugins/asktheway--dsh-jev-interceptor/INSIGHT.md#research-q02) typed多决策点与next/有界新鲜证据限制部分授权风险；[Q04](../../plugins/asktheway--dsh-jev-interceptor/INSIGHT.md#research-q04) 引用反事实、缓存/预算可复用，不等准确或省钱实测。

> **思考**：[Q03](../../plugins/asktheway--dsh-jev-interceptor/INSIGHT.md#research-q03) enabled且图像opt-in时shadow也可append image/offload，默认关闭收窄而非修复；[Q04](../../plugins/asktheway--dsh-jev-interceptor/INSIGHT.md#research-q04) 遥测best-effort非动作前置，resolver退出要整bundle。

> **建议**：[Q06](../../plugins/asktheway--dsh-jev-interceptor/INSIGHT.md#research-q06) 待验证统一effect gate携mode/provenance/证据/可逆性，shadow零状态变化与原生任务/全成本矩阵；不能重复算已有模式门。

[查看完整分析](../../plugins/asktheway--dsh-jev-interceptor/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1422091204-root"></a>

## [dsh-leak-guard](../../plugins/7gzgn--dsh-leak-guard/INSIGHT.md)



> **用途**：适合开发者在公开仓库/publish/外发目录前，以本地启发式检查现有文本中的凭据线索，再人工复核/移除。基线手工grep/检查文件名或专门secret scanner；插件把规则扫描接入DSH工具并返回脱敏发现，便于模型/人看位置。

> **亮点**：把本地模式/文件名审计整合为DSH工具，按位置级别给克制预览，模块可独立复核；非有效凭据验证。详见[Q02](../../plugins/7gzgn--dsh-leak-guard/INSIGHT.md#research-q02)。

> **思考**：缺失根/权限失败/静默长行与限额可使未完整扫描仍ok=true，工具丢截断且小正数预算可round0；绿灯不能当发布安全证明。详见[Q03](../../plugins/7gzgn--dsh-leak-guard/INSIGHT.md#research-q03)。

> **建议**：可探索complete/partial/error覆盖收据与精确发布对象摘要、正整数预算和范围去重，按合成真值/变更矩阵证伪；未实现。详见[Q06](../../plugins/7gzgn--dsh-leak-guard/INSIGHT.md#research-q06)。

[查看完整分析](../../plugins/7gzgn--dsh-leak-guard/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1338402803-root"></a>

## [dsh-llm-verifier](../../plugins/aa728848--dsh-llm-verifier/INSIGHT.md)

[![GitHub ★ 21](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=21&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Aa728848/dsh-llm-verifier) [![npm 30d 6,304](https://img.shields.io/static/v1?label=npm+30d&message=6%2C304&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-llm-verifier) [![最新发布 2026-11-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-llm-verifier)

> **用途**：存在多个方案或交付证据有限的 DSH 工程任务，可以先用模型评审提供诊断线索。[Q01](../../plugins/aa728848--dsh-llm-verifier/INSIGHT.md#research-q01)

> **亮点**：明确不同任务阶段的判据并记录各判官评分及实际调用通道，自动门槛可把补查提示交回 Agent。[Q01](../../plugins/aa728848--dsh-llm-verifier/INSIGHT.md#research-q01) [Q02](../../plugins/aa728848--dsh-llm-verifier/INSIGHT.md#research-q02)

> **思考**：自动配置声明与 README 初始说明有差异，且评审材料包括会话与附件，判断依旧受证据窗和模型限制。[Q01](../../plugins/aa728848--dsh-llm-verifier/INSIGHT.md#research-q01) [Q03](../../plugins/aa728848--dsh-llm-verifier/INSIGHT.md#research-q03)

> **建议**：把固定版本的真实测试回执和模型诊断联接可尝试减少误过，需要对照并记录新增成本。[Q06](../../plugins/aa728848--dsh-llm-verifier/INSIGHT.md#research-q06)

[查看完整分析](../../plugins/aa728848--dsh-llm-verifier/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1343773044-packages-dsh-lowtide"></a>

## [dsh-lowtide](../../plugins/kelaohu--dsh-lowtide--packages-dsh-lowtide/INSIGHT.md)

[![GitHub ★ 178](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=178&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/KelaoHu/dsh-lowtide) [![npm 30d 1,762](https://img.shields.io/static/v1?label=npm+30d&message=1%2C762&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-lowtide) [![最新发布 2026-10-17](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-17&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-lowtide)

> **用途**：能等到下一窗口的开发任务可先排队，事后检查差异、生成内容和异常。

> **亮点**：[Q01](../../plugins/kelaohu--dsh-lowtide--packages-dsh-lowtide/INSIGHT.md#research-q01) 把可延后任务的投递、放行、窗口执行和查收连接起来，减少用户持续等待。

> **思考**：[Q02](../../plugins/kelaohu--dsh-lowtide--packages-dsh-lowtide/INSIGHT.md#research-q02) 重启回队可能重复已有副作用。[Q03](../../plugins/kelaohu--dsh-lowtide--packages-dsh-lowtide/INSIGHT.md#research-q03) 并发预检和未定价使用量使账本不能充当硬预算。

> **建议**：[Q05](../../plugins/kelaohu--dsh-lowtide--packages-dsh-lowtide/INSIGHT.md#research-q05) 为未确认结束的任务引入待核对和执行代次，对照重复写入与恢复成本。

[查看完整分析](../../plugins/kelaohu--dsh-lowtide--packages-dsh-lowtide/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1343773044-root"></a>

## [dsh-lowtide](../../plugins/kelaohu--dsh-lowtide/INSIGHT.md)

[![GitHub ★ 178](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=178&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/KelaoHu/dsh-lowtide)

> **用途**：需要延后运行非紧急 DSH 任务并集中验收的开发者。

> **亮点**：[Q01](../../plugins/kelaohu--dsh-lowtide/INSIGHT.md#research-q01) 把任务队列和跨日窗口纳入固定工作流。

> **思考**：[Q02](../../plugins/kelaohu--dsh-lowtide/INSIGHT.md#research-q02) 自动等级、窗口和实际计价要分别验收。

> **建议**：[Q04](../../plugins/kelaohu--dsh-lowtide/INSIGHT.md#research-q04) 将实际请求和账单关联以检查净节省。

[查看完整分析](../../plugins/kelaohu--dsh-lowtide/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1344713526-dsh-lsp-csharp"></a>

## [dsh-lsp-csharp](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-csharp/INSIGHT.md)

[![GitHub ★ 3](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/988hj7tczd-oss/dsh-lsp-packs)

> **用途**：在 DSH Agent 中查询 C# 定义、引用、实现和 hover。

> **亮点**：将 C# 扩展映射和 OmniSharp 启动参数打包为 Cordis 组件。详见[Q01](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-csharp/INSIGHT.md#research-q01)。

> **思考**：只有 DLL 的环境默认命令失败；catch-all fallback 把非缺服异常也视为 unavailable，并丢弃自定义扩展映射。详见[Q02](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-csharp/INSIGHT.md#research-q02)。

> **建议**：按异常类型区分配置/缺服，并让 fallback 沿用 resolved extension 映射，可改善诊断；待验证。详见[Q02](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-csharp/INSIGHT.md#research-q02)。

[查看完整分析](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-csharp/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1344713526-dsh-lsp-go"></a>

## [dsh-lsp-go](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-go/INSIGHT.md)

[![GitHub ★ 3](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/988hj7tczd-oss/dsh-lsp-packs)

> **用途**：在 DSH 中对 .go 文件做定义、引用、实现和 hover 查询。

> **亮点**：减少 Go LSP 装配；不实现协议，详见[Q01](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-go/INSIGHT.md#research-q01)。

> **思考**：宽 catch 可能误判故障，fallback 不保留自定义扩展；详见[Q02](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-go/INSIGHT.md#research-q02)。

> **建议**：在 fallback 保留合并扩展、区分配置/服务器异常可改善诊断；待验证。详见[Q02](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-go/INSIGHT.md#research-q02)。

[查看完整分析](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-go/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1344713526-dsh-lsp-java"></a>

## [dsh-lsp-java](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-java/INSIGHT.md)

[![GitHub ★ 3](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/988hj7tczd-oss/dsh-lsp-packs)

> **用途**：已有 JDK 与 jdtls 的 Java 开发者在 DSH 中查询定义、引用、实现和悬停信息；合格结果需真实项目完成索引并核对位置。

> **亮点**：本包把 Java 命令、参数和扩展映射做成可覆盖的独立语言配置，复用官方 LSP 底座；贡献在接线和配置复用，不是 Java 索引或 LSP 协议。详见[Q02](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-java/INSIGHT.md#research-q02)。

> **思考**：JDK、jdtls、项目 workspace 缺一都可能影响结果；源码 catch 所有加载异常并用默认命令和扩展表建立 unavailable 占位，错误归因与覆盖项会失真，加载也不等于索引完成。详见[Q03](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-java/INSIGHT.md#research-q03)。

> **建议**：可区分命令、JVM、工作区锁、初始化与索引状态，并保留覆盖映射；以故障矩阵比较归因与恢复时间。未实现，也不能把分层诊断算作现有能力。详见[Q04](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-java/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-java/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1344713526-dsh-lsp-kotlin"></a>

## [dsh-lsp-kotlin](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-kotlin/INSIGHT.md)

[![GitHub ★ 3](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/988hj7tczd-oss/dsh-lsp-packs)

> **用途**：适合已有 Kotlin/Gradle 工程且愿意管理外部语言服务器的 DSH 开发者，减少重复配置而不提供 Kotlin 解析器。详见[Q01](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-kotlin/INSIGHT.md#research-q01)。

> **亮点**：相对手动组合官方 LSP 底座，本包把 Kotlin 命令、扩展映射和注册行封装为配置；语言解析与进程管理归外部 server 和共享底座。详见[Q01](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-kotlin/INSIGHT.md#research-q01)。

> **思考**：.kts 有路由不等于 Gradle 脚本语义准确；广泛 catch 会把多种 apply 错误写成 server unavailable，回退还丢自定义扩展映射。详见[Q03](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-kotlin/INSIGHT.md#research-q03)。

> **建议**：未验证的改进方向是按命令/JDK、索引、脚本语义和配置错误区分诊断，并让回退沿用覆盖映射；用故障矩阵测根因命中与排障时间。详见[Q06](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-kotlin/INSIGHT.md#research-q06)。

[查看完整分析](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-kotlin/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1344713526-dsh-lsp-lua"></a>

## [dsh-lsp-lua](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-lua/INSIGHT.md)

[![GitHub ★ 3](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/988hj7tczd-oss/dsh-lsp-packs)

> **用途**：在 DSH 中查询 Lua 文件定义、引用、实现、hover。

> **亮点**：减少 Lua LSP 装配；不实现协议，详见[Q01](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-lua/INSIGHT.md#research-q01)。

> **思考**：宽 catch 可能误判故障，fallback 不保留自定义扩展；详见[Q02](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-lua/INSIGHT.md#research-q02)。

> **建议**：保留合并扩展并区分配置、服务器和注册错误，反证条件与代价见[Q05](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-lua/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-lua/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1344713526-dsh-lsp-php"></a>

## [dsh-lsp-php](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-php/INSIGHT.md)

[![GitHub ★ 3](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/988hj7tczd-oss/dsh-lsp-packs)

> **用途**：已配置 DSH LSP 底座、在本地 PHP 工作区需要模型辅助代码导航的开发者。

> **亮点**：独立 PHP 包将固定服务器启动参数及语言映射接到共享 LSP 底座，减少逐项目重复接线；语言分析与协议能力归外部 server 和底座。详见[Q01](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-php/INSIGHT.md#research-q01)、[Q02](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-php/INSIGHT.md#research-q02)。

> **思考**：apply 任意异常都被归为命令不可用，fallback 用默认扩展映射和默认命令日志，覆盖配置后可能误导诊断或丢失自定义后缀路由；这是源码风险，未在本轮复现。详见[Q02](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-php/INSIGHT.md#research-q02)。

> **建议**：可让 fallback 保留解析后的路由，并按错误来源区分诊断；以默认/覆写命令、后缀与非法配置故障对照检验收益和新冲突。尚未实现。详见[Q05](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-php/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-php/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1344713526-dsh-lsp-pyright"></a>

## [dsh-lsp-pyright](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-pyright/INSIGHT.md)

[![GitHub ★ 3](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/988hj7tczd-oss/dsh-lsp-packs)

> **用途**：在 DSH Agent 中查询 Python .py 与 .pyi 的定义、引用、实现和悬浮信息。

> **亮点**：减少 Python/Pyright LSP 命令与扩展配置工作；详见[Q01](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-pyright/INSIGHT.md#research-q01)。

> **思考**：缺服 fallback 捕获所有初始化异常且仅保留默认映射，配置故障可误归因，自定义扩展在故障时失去路由。详见[Q02](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-pyright/INSIGHT.md#research-q02)。

> **建议**：保留解析后的扩展表并区分缺服/配置/注册异常，可提高诊断准确度；待验证。详见[Q02](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-pyright/INSIGHT.md#research-q02)。

[查看完整分析](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-pyright/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1344713526-dsh-lsp-ruby"></a>

## [dsh-lsp-ruby](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-ruby/INSIGHT.md)

[![GitHub ★ 3](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/988hj7tczd-oss/dsh-lsp-packs)

> **用途**：已有 Ruby/Bundler 项目的 DSH 开发者可查询 .rb 符号；合格结果需目标解释器与项目依赖一致并核对跨文件位置。

> **亮点**：把 Ruby LSP 默认命令、参数和扩展映射做成独立可覆盖的 DSH 组合包，节省重复接线；语义分析与协议仍归 ruby-lsp 和官方底座。详见[Q02](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-ruby/INSIGHT.md#research-q02)。

> **思考**：默认全局 ruby-lsp 未自动匹配项目 Bundler 或 rbenv/asdf 选中的解释器；catch 折叠加载异常，测试的 real-server lane 可能跳过。单文件成功不能证明项目导航。详见[Q03](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-ruby/INSIGHT.md#research-q03)。

> **建议**：可在启动前报告 Ruby、Gemfile、命令来源与参数的一致性，比较两版本锁定项目中的误报、归因与恢复分钟；未实现。详见[Q04](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-ruby/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-ruby/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1344713526-dsh-lsp-rust"></a>

## [dsh-lsp-rust](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-rust/INSIGHT.md)

[![GitHub ★ 3](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/988hj7tczd-oss/dsh-lsp-packs)

> **用途**：在 DSH 中对 .rs 文件执行定义、引用、实现、hover 查询。

> **亮点**：减少 Rust LSP 装配；不实现协议，详见[Q01](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-rust/INSIGHT.md#research-q01)。

> **思考**：宽 catch 可能误判故障，fallback 不保留自定义扩展；详见[Q02](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-rust/INSIGHT.md#research-q02)。

> **建议**：在 fallback 保留合并扩展、区分配置/服务器异常可改善诊断；待验证。详见[Q02](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-rust/INSIGHT.md#research-q02)。

[查看完整分析](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-rust/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1344713526-dsh-lsp-swift"></a>

## [dsh-lsp-swift](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-swift/INSIGHT.md)

[![GitHub ★ 3](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/988hj7tczd-oss/dsh-lsp-packs)

> **用途**：已有 SwiftPM 项目、Xcode 或 Swift 工具链的 DSH 开发者，可借本包少写 SourceKit 接线；项目索引仍由工具链承担。详见[Q01](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-swift/INSIGHT.md#research-q01)。

> **亮点**：相对手工接入 SourceKit-LSP，本包提供 DSH 中的命令、映射与组合行，减少配置重复；Swift 编译索引和 LSP 语义不属于本包实现。详见[Q01](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-swift/INSIGHT.md#research-q01)。

> **思考**：SourceKit 可启动不代表引用和实现可用：作者测试在 swift build 失败时跳过这两项，PATH 选错工具链也可能影响索引；不能按定义/hover 成功推断四操作完成。详见[Q03](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-swift/INSIGHT.md#research-q03)。

> **建议**：未验证方向是分开展示服务器启动、项目构建、索引就绪和各操作可用状态；用构建成败及双工具链场景比较误报和排障成本。详见[Q05](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-swift/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-swift/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1344713526-dsh-lsp-ts"></a>

## [dsh-lsp-ts](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-ts/INSIGHT.md)

[![GitHub ★ 3](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/988hj7tczd-oss/dsh-lsp-packs)

> **用途**：在 DSH 中查询 TS、TSX、JS、JSX 文件的定义、引用、实现、hover。

> **亮点**：减少 TS/JS LSP 命令和语言 id 装配；协议由共享基座实现，详见[Q01](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-ts/INSIGHT.md#research-q01)。

> **思考**：宽 catch 可能误判配置故障，fallback 丢失自定义扩展；详见[Q02](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-ts/INSIGHT.md#research-q02)。

> **建议**：故障分类并让fallback保留合并映射，可证伪对照及代价见[Q05](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-ts/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/988hj7tczd-oss--dsh-lsp-packs--dsh-lsp-ts/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1355583974-root"></a>

## [dsh-m](../../plugins/iasiv5--dsh-m/INSIGHT.md)

[![GitHub ★ 37](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=37&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/iasiv5/dsh-m) [![npm 30d 39,107](https://img.shields.io/static/v1?label=npm+30d&message=39%2C107&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-m) [![最新发布 2026-11-30](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-30&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-m)

> **用途**：重复维护 DSH profile 的开发者在插件市场加载失败、升级或暂时禁用后需要判断目录或 Host 是否正常。

> **亮点**：维护者用独立 profile 开关插件时，市场面板需要对应当前实例。[Q01](../../plugins/iasiv5--dsh-m/INSIGHT.md#research-q01)

> **思考**：宿主拒绝和信任服务不可用都停止数据访问，面板依据服务端消息分流辅助定位，不能把缺服务当访问配置错误。[Q02](../../plugins/iasiv5--dsh-m/INSIGHT.md#research-q02)

> **建议**：未验证假设：菜单里直接分流错误，结合路由清理，可减少误改配置或重启的时间。[Q03](../../plugins/iasiv5--dsh-m/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/iasiv5--dsh-m/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1196157387-packages-dsh-madara-pixel-theme"></a>

## [dsh-madara-pixel-theme](../../plugins/bosskrabs--product--packages-dsh-madara-pixel-theme/INSIGHT.md)



> **用途**：[Q01](../../plugins/bosskrabs--product--packages-dsh-madara-pixel-theme/INSIGHT.md#research-q01) 面向希望定制 DSH Web 界面的用户。

> **亮点**：[Q01](../../plugins/bosskrabs--product--packages-dsh-madara-pixel-theme/INSIGHT.md#research-q01) 与 [Q02](../../plugins/bosskrabs--product--packages-dsh-madara-pixel-theme/INSIGHT.md#research-q02) 将像素视觉与设置面板集成到宿主。

> **思考**：[Q03](../../plugins/bosskrabs--product--packages-dsh-madara-pixel-theme/INSIGHT.md#research-q03) 首页样式依赖具体哈希类名，进度条只是装饰；宿主版本兼容未验证。

> **建议**：[Q05](../../plugins/bosskrabs--product--packages-dsh-madara-pixel-theme/INSIGHT.md#research-q05) 假设检测宿主界面或使用稳定槽位可减少静默失效；尚未实现。

[查看完整分析](../../plugins/bosskrabs--product--packages-dsh-madara-pixel-theme/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1338527485-root"></a>

## [dsh-maze](../../plugins/lamost423--dsh-maze/INSIGHT.md)

[![GitHub ★ 87](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=87&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/lamost423/dsh-maze) [![npm 30d 1,840](https://img.shields.io/static/v1?label=npm+30d&message=1%2C840&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-maze) [![最新发布 2026-10-08](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-08&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-maze)

> **用途**：复核长工具任务、并行时长和重试路径的开发者。

> **亮点**：[Q01](../../plugins/lamost423--dsh-maze/INSIGHT.md#research-q01) 用视觉路径统一比较调用时序和分支。

> **思考**：[Q02](../../plugins/lamost423--dsh-maze/INSIGHT.md#research-q02) 自动标签仅是规则结果，损坏行可能被跳过。

> **建议**：[Q04](../../plugins/lamost423--dsh-maze/INSIGHT.md#research-q04) 结果变化与重试理由可作为独立校准候选。

[查看完整分析](../../plugins/lamost423--dsh-maze/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334869464-root"></a>

## [dsh-mcp](../../plugins/arvinqi--dsh-mcp/INSIGHT.md)

[![GitHub ★ 37](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=37&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ArvinQi/dsh-mcp) [![npm 30d 3,556](https://img.shields.io/static/v1?label=npm+30d&message=3%2C556&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mcp) [![最新发布 2026-11-10](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-10&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mcp)

> **用途**：需要在多个 MCP 服务之间切换的 DSH 用户，可以在设置中管理服务器、核对状态和控制模型可见工具。

> **亮点**：[Q01](../../plugins/arvinqi--dsh-mcp/INSIGHT.md#research-q01) 将定义、凭据和挂载状态组织进同一设置页。[Q02](../../plugins/arvinqi--dsh-mcp/INSIGHT.md#research-q02) 用注册期条件在 DSH 每步工具集合中联动搜索、开关和现有调用方条件。

> **思考**：[Q02](../../plugins/arvinqi--dsh-mcp/INSIGHT.md#research-q02) 的热度是服务实例级，先注册的工具可能直到重挂载才受准入约束。[Q03](../../plugins/arvinqi--dsh-mcp/INSIGHT.md#research-q03) 的 stdio 仍运行外部命令，工具可见性与服务授权应分别核对。

> **建议**：[Q04](../../plugins/arvinqi--dsh-mcp/INSIGHT.md#research-q04) 提出为热集合加入会话隔离，比较两会话的无关工具数、额外搜索轮次和合格任务结果。

[查看完整分析](../../plugins/arvinqi--dsh-mcp/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333768172-root"></a>

## [dsh-mcp-panel](../../plugins/perrylink--dsh-mcp-panel/INSIGHT.md)

[![GitHub ★ 100](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=100&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/PerryLink/dsh-mcp-panel) [![npm 30d 13,314](https://img.shields.io/static/v1?label=npm+30d&message=13%2C314&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mcp-panel) [![最新发布 2026-11-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mcp-panel)

> **用途**：有多个 MCP 服务的 DSH 维护者可在插件页查看状态和试调用结果。

> **亮点**：[Q01](../../plugins/perrylink--dsh-mcp-panel/INSIGHT.md#research-q01) 和 [Q03](../../plugins/perrylink--dsh-mcp-panel/INSIGHT.md#research-q03) 说明，控制台将宿主的连接诊断与工具试调用集中展示，并区分两个入口。

> **思考**：[Q02](../../plugins/perrylink--dsh-mcp-panel/INSIGHT.md#research-q02) 显示，写入验证失败可能已经修改配置；备份留存，不会自动恢复。

> **建议**：[Q03](../../plugins/perrylink--dsh-mcp-panel/INSIGHT.md#research-q03) 提出分开返回连接、可列工具和真实调用结果，评估能否更快定位故障。

[查看完整分析](../../plugins/perrylink--dsh-mcp-panel/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334569498-root"></a>

## [dsh-mermaid](../../plugins/aks1st--dsh-mermaid/INSIGHT.md)

[![GitHub ★ 9](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=9&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/AKS1st/dsh-mermaid) [![npm 30d 4,196](https://img.shields.io/static/v1?label=npm+30d&message=4%2C196&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mermaid) [![最新发布 2026-10-15](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-15&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mermaid)

> **用途**：帮助开发者/研究者就地阅读流程与架构图，保留源码核对，渲染不等业务逻辑正确。

> **亮点**：把成熟Mermaid布局接入DSH定格消息，补视口排队、主题、放大与源码回退，减少复制到外部站点；上游布局和消毒不属插件原创。详见[Q02](../../plugins/aks1st--dsh-mermaid/INSIGHT.md#research-q02)。

> **思考**：Promise超时不能中断主线程CPU，离视口只丢结果；发送AI修复会写全局首个输入框并模拟Enter，可能覆盖已有草稿，均为静态边界未复现。strict不能代替完整安全验收。详见[Q02](../../plugins/aks1st--dsh-mermaid/INSIGHT.md#research-q02)。

> **建议**：可探讨可终止渲染隔离和绑定会话的可预览修复草稿，比较病态图响应及原草稿保留；受DOM依赖与通信开销约束，未验证。详见[Q05](../../plugins/aks1st--dsh-mermaid/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/aks1st--dsh-mermaid/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334871947-root"></a>

## [dsh-minimal-turbo](../../plugins/changedenczd--dsh-minimal-turbo/INSIGHT.md)

[![GitHub ★ 40](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=40&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ChangedenCZD/dsh-minimal-turbo)

> **用途**：面向希望调整 DSH Agent 工具范围与首轮探索方式的使用者。

> **亮点**：[Q01](../../plugins/changedenczd--dsh-minimal-turbo/INSIGHT.md#research-q01) 与 [Q02](../../plugins/changedenczd--dsh-minimal-turbo/INSIGHT.md#research-q02) 将较窄本地编辑配置和首轮探索提示整理为两份可选预设。

> **思考**：[Q03](../../plugins/changedenczd--dsh-minimal-turbo/INSIGHT.md#research-q03) 的直接覆盖会改变宿主目录，且本地文件服务的实际权限需要核查。提示词约束无法直接保证思考或质量。

> **建议**：[Q04](../../plugins/changedenczd--dsh-minimal-turbo/INSIGHT.md#research-q04) 用固定任务对比标准与 wish，若测试通过、时间及人工补救无改善则保留原配置。

[查看完整分析](../../plugins/changedenczd--dsh-minimal-turbo/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333254657-dsh-mneme"></a>

## [dsh-mneme](../../plugins/slow-stack--mneme--dsh-mneme/INSIGHT.md)

[![GitHub ★ 268](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=268&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/slow-stack/mneme) [![npm 30d 13,709](https://img.shields.io/static/v1?label=npm+30d&message=13%2C709&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@modusensus/dsh-mneme) [![最新发布 2026-12-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@modusensus/dsh-mneme)

> **用途**：长期维护同一项目的开发者，可基于一个可丢弃样例库核对跨会话约束。

> **亮点**：[Q02](../../plugins/slow-stack--mneme--dsh-mneme/INSIGHT.md#research-q02) 和 [Q04](../../plugins/slow-stack--mneme--dsh-mneme/INSIGHT.md#research-q04) 表明，数据库与镜像、注入步骤各有独立状态，反思候选还显式保留成熟条目。

> **思考**：[Q03](../../plugins/slow-stack--mneme--dsh-mneme/INSIGHT.md#research-q03) 表明，默认不会启动作用域硬过滤，应用层检索选择无法代替独立隔离。

> **建议**：[Q05](../../plugins/slow-stack--mneme--dsh-mneme/INSIGHT.md#research-q05) 提议为每条可见约束保留来源、时间与作用域回执，用同一任务的事实错误率检验。

[查看完整分析](../../plugins/slow-stack--mneme--dsh-mneme/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1329424520-root"></a>

## [dsh-mnemon](../../plugins/omdsh-dev--dsh-mnemon/INSIGHT.md)

[![GitHub ★ 1,208](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C208&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/omdsh-dev/dsh-mnemon) [![npm 30d 153,454](https://img.shields.io/static/v1?label=npm+30d&message=153%2C454&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mnemon) [![最新发布 2026-12-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mnemon)

> **用途**：频繁切换会话并交接同一项目的人可保存有复用价值的回复，在后续对话查回明确来源。[Q01](../../plugins/omdsh-dev--dsh-mnemon/INSIGHT.md#research-q01) [Q05](../../plugins/omdsh-dev--dsh-mnemon/INSIGHT.md#research-q05)

> **亮点**：代码层把有出处的跨会话记忆和保存动作接到 DSH 回合。当前提交补足关闭弹窗后回读仍在运行的写入结果。[Q01](../../plugins/omdsh-dev--dsh-mnemon/INSIGHT.md#research-q01) [Q02](../../plugins/omdsh-dev--dsh-mnemon/INSIGHT.md#research-q02)

> **思考**：页面生命周期之外的回执可达性、工作区和远程 Provider 双重作用域均需在独立项目试用中核对。[Q01](../../plugins/omdsh-dev--dsh-mnemon/INSIGHT.md#research-q01) [Q03](../../plugins/omdsh-dev--dsh-mnemon/INSIGHT.md#research-q03)

> **建议**：假设可追踪回执配合工作区范围核验能降低跨会话交接的查找时间；对照笔记发生串项目、误报成功或耗时无收益时否决。[Q05](../../plugins/omdsh-dev--dsh-mnemon/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/omdsh-dev--dsh-mnemon/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1423488109-root"></a>

## [dsh-model-everything](../../plugins/amethystluna--dsh-model-everything/INSIGHT.md)

[![npm 30d 1,952](https://img.shields.io/static/v1?label=npm+30d&message=1%2C952&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-model-everything) [![最新发布 2026-10-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-model-everything)

> **用途**：希望形式化检查软件设计行为的开发者或审查者。

> **亮点**：[Q02](../../plugins/amethystluna--dsh-model-everything/INSIGHT.md#research-q02) 把受限模型探索及审查结论带入 DSH。

> **思考**：[Q03](../../plugins/amethystluna--dsh-model-everything/INSIGHT.md#research-q03) 模型通过不证明源码忠实或无界正确。

> **建议**：[Q05](../../plugins/amethystluna--dsh-model-everything/INSIGHT.md#research-q05) 对照已有覆盖和截断显示，验证源码断言映射缺口。

[查看完整分析](../../plugins/amethystluna--dsh-model-everything/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1344714334-root"></a>

## [dsh-modernize-code](../../plugins/988hj7tczd-oss--dsh-modernize-code/INSIGHT.md)



> **用途**：规划遗留代码迁移前，先收集环境缺口与静态热点，再制定分阶段路线图。

> **亮点**：把五问六检与热点线索纳入可重复入口，详见[Q01](../../plugins/988hj7tczd-oss--dsh-modernize-code/INSIGHT.md#research-q01)。

> **思考**：浅层检查的 READY 与固定权重热点不能当迁移安全结论；out 文件写入范围也须约束，详见[Q02](../../plugins/988hj7tczd-oss--dsh-modernize-code/INSIGHT.md#research-q02)、[Q03](../../plugins/988hj7tczd-oss--dsh-modernize-code/INSIGHT.md#research-q03)。

> **建议**：将实际构建/测试证据及人工热点标注接入报告、限制 out 到指定目录，可提升决策可靠性；待验证，详见[Q02](../../plugins/988hj7tczd-oss--dsh-modernize-code/INSIGHT.md#research-q02)、[Q03](../../plugins/988hj7tczd-oss--dsh-modernize-code/INSIGHT.md#research-q03)。

[查看完整分析](../../plugins/988hj7tczd-oss--dsh-modernize-code/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334119885-root"></a>

## [dsh-multi-folder](../../plugins/angeloszou--dsh-multi-folder/INSIGHT.md)

[![GitHub ★ 11](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=11&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/AngelosZou/dsh-multi-folder) [![npm 30d 2,056](https://img.shields.io/static/v1?label=npm+30d&message=2%2C056&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-multi-folder) [![最新发布 2026-10-23](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-23&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-multi-folder)

> **用途**：面向源码、测试和文档分布多个仓的DSH用户，保持主cwd并把每次原生写/执行定向一个受权副根，最终仍逐仓验收真实变更。

> **亮点**：不改主cwd、不加模型工具，通过原工具重定根、后台jobs适配和副根@发现提供跨仓流程。详见[Q01](../../plugins/angeloszou--dsh-multi-folder/INSIGHT.md#research-q01)。

> **思考**：有损workspace文件名可碰撞，保存失败内存仍生效；用户专管及native-only宣称还依宿主认证/根布局和缺服务降级条件。详见[Q03](../../plugins/angeloszou--dsh-multi-folder/INSIGHT.md#research-q03)。

> **建议**：稳定workspace身份和有revision的目录授权凭据，CAS保存后广播并约束host UI能力；以碰撞/失败/远程/链接反例证伪，未验证。详见[Q07](../../plugins/angeloszou--dsh-multi-folder/INSIGHT.md#research-q07)。

[查看完整分析](../../plugins/angeloszou--dsh-multi-folder/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1380950524-root"></a>

## [dsh-myintent](../../plugins/angel291592--dsh-myintent/INSIGHT.md)

[![GitHub ★ 122](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=122&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/angel291592/dsh-myintent) [![npm 30d 350](https://img.shields.io/static/v1?label=npm+30d&message=350&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-myintent) [![最新发布 2026-12-18](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-18&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-myintent)

> **用途**：在长任务中需要多次调整交付范围的人可以逐条更正并追踪反馈。[Q01](../../plugins/angel291592--dsh-myintent/INSIGHT.md#research-q01)

> **亮点**：[Q01](../../plugins/angel291592--dsh-myintent/INSIGHT.md#research-q01) 按消息标识追踪修正，[Q02](../../plugins/angel291592--dsh-myintent/INSIGHT.md#research-q02) 让旧的检查结果在内容变化后失效，减少人工比对修订的步骤。

> **思考**：[Q02](../../plugins/angel291592--dsh-myintent/INSIGHT.md#research-q02) 对证据的检查可拦住空文本，却无法证明所述结果真实。送达更正也无法保证任务已改。

> **建议**：[Q03](../../plugins/angel291592--dsh-myintent/INSIGHT.md#research-q03) 可将本次修订与真实产物样例并排，检验是否减少误认旧范围的情况。

[查看完整分析](../../plugins/angel291592--dsh-myintent/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1337916824-root"></a>

## [dsh-mysql](../../plugins/1321928757--dsh-mysql/INSIGHT.md)

[![GitHub ★ 7](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=7&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/1321928757/dsh-mysql) [![npm 30d 30](https://img.shields.io/static/v1?label=npm+30d&message=30&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mysql) [![最新发布 2026-08-19](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-19&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mysql)

> **用途**：面向需要在DSH中读取MySQL schema和辅助查询的开发者，多源会话每次明确一个目标；重要库需要数据库自身最小权限与恢复方案。

> **亮点**：把会话多源选择、schema先行、四类工具和独立行写/DDL权限接到动态上下文，减少手工搬运；不是SQL解析器或数据库隔离层。详见[Q02](../../plugins/1321928757--dsh-mysql/INSIGHT.md#research-q02)。

> **思考**：只读按前缀分类，regex表名提取不覆盖全部语法且DML丢库前缀；2000行在全量读取后截断，不限服务器或内存。最小权限、TLS和网关身份仍需独立核对，未执行绕过。详见[Q03](../../plugins/1321928757--dsh-mysql/INSIGHT.md#research-q03)。

> **建议**：可探索AST允许集合、库表操作能力句柄、最小权限账户与服务端预算，返回实际对象/取消收据；未实现。详见[Q06](../../plugins/1321928757--dsh-mysql/INSIGHT.md#research-q06)。

[查看完整分析](../../plugins/1321928757--dsh-mysql/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333068322-root"></a>

## [dsh-open-in-vscode](../../plugins/omdsh-dev--dsh-open-in-vscode/INSIGHT.md)

[![GitHub ★ 53](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=53&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/omdsh-dev/dsh-open-in-vscode)

> **用途**：本机Web用户把当前工作区切到本机VS Code，手动终端code是基线。见 [Q01](../../plugins/omdsh-dev--dsh-open-in-vscode/INSIGHT.md#research-q01)。

> **亮点**：目录菜单、Windows默认发现与新旧菜单适配；编辑器/OS与Host Remote继承现成能力。见 [Q03](../../plugins/omdsh-dev--dsh-open-in-vscode/INSIGHT.md#research-q03)。

> **思考**：Host只验绝对path不验Workspace，strict非授权；执行位置在Host且opened非窗口可见，UI错误仅控制台。见 [Q02](../../plugins/omdsh-dev--dsh-open-in-vscode/INSIGHT.md#research-q02)。

> **建议**：复用工作区注册表解析workspaceId，并区分启动与可见/远程限制；五条件对照，已有Host服务足够则组合。见 [Q04](../../plugins/omdsh-dev--dsh-open-in-vscode/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/omdsh-dev--dsh-open-in-vscode/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335992154-root"></a>

## [dsh-openai-oauth](../../plugins/adonissheldon--dsh-openai-oauth/INSIGHT.md)

[![GitHub ★ 9](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=9&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/AdonisSheldon/dsh-openai-oauth) [![npm 30d 895](https://img.shields.io/static/v1?label=npm+30d&message=895&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-openai-oauth) [![最新发布 2026-08-15](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-15&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-openai-oauth)

> **用途**：已有 Codex 账号权限且希望留在 DSH 的本机用户可观察独立模型路由，见 [Q01](../../plugins/adonissheldon--dsh-openai-oauth/INSIGHT.md#research-q01)。

> **亮点**：[Q01](../../plugins/adonissheldon--dsh-openai-oauth/INSIGHT.md#research-q01) 与 [Q03](../../plugins/adonissheldon--dsh-openai-oauth/INSIGHT.md#research-q03) 将 OAuth、账号模型目录和原生搜索接入 DSH；消息转换部分依据第三方声明继承上游，不属于新 OAuth 协议。

> **思考**：[Q02](../../plugins/adonissheldon--dsh-openai-oauth/INSIGHT.md#research-q02) 凭据未加密且退出与完成写入存在条件性交错；[Q04](../../plugins/adonissheldon--dsh-openai-oauth/INSIGHT.md#research-q04) 多个 system 消息可被覆盖、非法工具参数可回退空对象，需要结合宿主实际路径验证。

> **建议**：[Q06](../../plugins/adonissheldon--dsh-openai-oauth/INSIGHT.md#research-q06) 假设认证世代栅栏及严格消息转换能减少凭据残留和静默语义变化；尚未实现或验证。

[查看完整分析](../../plugins/adonissheldon--dsh-openai-oauth/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1336347608-root"></a>

## [dsh-opencode-zen](../../plugins/xiaozhe7772222--dsh-opencode-zen/INSIGHT.md)

[![GitHub ★ 31](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=31&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/xiaozhe7772222/dsh-opencode-zen) [![npm 30d 194](https://img.shields.io/static/v1?label=npm+30d&message=194&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-opencode-zen) [![最新发布 2026-09-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-opencode-zen)

> **用途**：开发者想在同一 DSH 会话测试一个允许使用的文本模型。合格结果是来源、权限及回执明确。

> **亮点**：[Q01](../../plugins/xiaozhe7772222--dsh-opencode-zen/INSIGHT.md#research-q01) 为文本模型提供宿主内入口。[Q02](../../plugins/xiaozhe7772222--dsh-opencode-zen/INSIGHT.md#research-q02) 分别还原正文、推理和工具调用。

> **思考**：[Q03](../../plugins/xiaozhe7772222--dsh-opencode-zen/INSIGHT.md#research-q03) 外部服务条件未知，请求阶段的取消不能覆盖整个响应流。

> **建议**：[Q04](../../plugins/xiaozhe7772222--dsh-opencode-zen/INSIGHT.md#research-q04) 比较工具成功率、退出和人工切换开销，检验宿主内入口的增量。

[查看完整分析](../../plugins/xiaozhe7772222--dsh-opencode-zen/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1366089972-workspace-plugins-dsh-organism"></a>

## [dsh-organism](../../plugins/1420079678-ctrl--agent-body--workspace-plugins-dsh-organism/INSIGHT.md)

[![GitHub ★ 17](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=17&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/1420079678-ctrl/agent-body)

> **用途**：多插件 DSH 环境需要能力导航和故障观察；合格性依赖宿主事件、权限和任务对照。

> **亮点**：在 DSH 基础工具之上叠加器官视图、体征账本、代理调用与按需显影；规则和命名启发式不等于语义理解。详见[Q02](../../plugins/1420079678-ctrl--agent-body--workspace-plugins-dsh-organism/INSIGHT.md#research-q02)。

> **思考**：body_law 的最高指令是提示与版本盖章，未见身份授权或违反规则的执行阻断；反射能调用真实工具，需宿主权限兜底。详见[Q03](../../plugins/1420079678-ctrl--agent-body--workspace-plugins-dsh-organism/INSIGHT.md#research-q03)。

> **建议**：若将器官契约、故障体征和最小权限降级路径联合验证，可能减少错路由和排障；须做固定任务对照，尚未实现效果。详见[Q05](../../plugins/1420079678-ctrl--agent-body--workspace-plugins-dsh-organism/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/1420079678-ctrl--agent-body--workspace-plugins-dsh-organism/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335155355-root"></a>

## [dsh-pentest](../../plugins/howmp--dsh-pentest/INSIGHT.md)

[![GitHub ★ 609](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=609&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/howmp/dsh-pentest) [![npm 30d 2,144](https://img.shields.io/static/v1?label=npm+30d&message=2%2C144&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@howmp/dsh-pentest) [![最新发布 2026-10-09](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-09&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@howmp/dsh-pentest)

> **用途**：授权安全团队需要交接目标、观察、可复现步骤与关联资产，不只是展示扫描工具输出。

> **亮点**：[Q01](../../plugins/howmp--dsh-pentest/INSIGHT.md#research-q01)以领域图组织记录并检查引用、要求可复现步骤；[Q02](../../plugins/howmp--dsh-pentest/INSIGHT.md#research-q02)子Agent可向活跃父会话存储提交，减少纯聊天交接。

> **思考**：[Q02](../../plugins/howmp--dsh-pentest/INSIGHT.md#research-q02)父图不含所有子提交、批量写用尽力清理而非底层原子事务，重置目标清旧图；[Q03](../../plugins/howmp--dsh-pentest/INSIGHT.md#research-q03)归档后维护负担需用户承担。

> **建议**：可以推导未验证的提交回执，把子提交的稳定ID、父intent、存储版本和完整记录摘要返回父编排者，父图显示独立“已存储但未入父日志”状态，并提供只读回查。相对伪造父日志事件，增量是让两种真相边界可见，不让UI空缺被误解为子任务没交付。

[查看完整分析](../../plugins/howmp--dsh-pentest/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1338946084-root"></a>

## [dsh-pentester](../../plugins/fb0sh--dsh-pentester/INSIGHT.md)

[![GitHub ★ 91](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=91&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/fb0sh/dsh-pentester) [![npm 30d 3,995](https://img.shields.io/static/v1?label=npm+30d&message=3%2C995&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-pentester) [![最新发布 2026-10-14](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-14&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-pentester)

> **用途**：在自有授权靶场组织多阶段测试和结果复核的人员。

> **亮点**：[Q01](../../plugins/fb0sh--dsh-pentester/INSIGHT.md#research-q01) Root与Worker分工、Run冻结Runtime和审计把阶段任务接到持久结果，但交付回拉是尽力执行。

> **思考**：[Q02](../../plugins/fb0sh--dsh-pentester/INSIGHT.md#research-q02) cwd与目标注册不能限制实际命令权限。[Q05](../../plugins/fb0sh--dsh-pentester/INSIGHT.md#research-q05) drain超时仍closed，SSH停止又依赖前序取消，终态不能独立证明远端已静止。

> **建议**：[Q04](../../plugins/fb0sh--dsh-pentester/INSIGHT.md#research-q04) 对未排空保留未知状态并要求独立终结读回，可能减少错误停止提示。

[查看完整分析](../../plugins/fb0sh--dsh-pentester/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1423941835-root"></a>

## [dsh-pick](../../plugins/aicivilization--dsh-pick/INSIGHT.md)

[![npm 30d 2,415](https://img.shields.io/static/v1?label=npm+30d&message=2%2C415&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-pick) [![最新发布 2026-10-22](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-22&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-pick)

> **用途**：需要在多个DSH候选间比较的用户，可按需求查目录与统计，再独立核查任务适配。

> **亮点**：它把需求词项搜索、去噪统计和四个对话工具接到同一目录，减少信息分散，贡献是信息组织而非质量保证。[Q01](../../plugins/aicivilization--dsh-pick/INSIGHT.md#research-q01)、[Q02](../../plugins/aicivilization--dsh-pick/INSIGHT.md#research-q02)

> **思考**：剔除发布日不能识别全部自动流量，健康度还为缺指标填默认值；高分不证明真实用户、可靠性或任务适配。[Q03](../../plugins/aicivilization--dsh-pick/INSIGHT.md#research-q03)

> **建议**：可将描述性热度与固定版本任务适配、证据覆盖分开，让选择对照实际合格任务；尚未实现和验证。[Q05](../../plugins/aicivilization--dsh-pick/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/aicivilization--dsh-pick/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333921957-root"></a>

## [dsh-plans](../../plugins/optim-agent--dsh-plans/INSIGHT.md)

[![GitHub ★ 58](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=58&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Optim-Agent/dsh-plans)

> **用途**：愿意先澄清复杂仓库变更再执行的人，可生成带决策和验收表的版本计划；简单任务未必值得多轮，见 [Q01](../../plugins/optim-agent--dsh-plans/INSIGHT.md#research-q01)。

> **亮点**：把语言/模型偏好、计划版本与评审/交接组织成可追溯工作流，真实工具可选模型并区分执行/释放失败；净质量未测，见 [Q01](../../plugins/optim-agent--dsh-plans/INSIGHT.md#research-q01)至 [Q03](../../plugins/optim-agent--dsh-plans/INSIGHT.md#research-q03)。

> **思考**：内置plan mode关闭，交接/不改目标主要靠模型遵循；子评审deny未移除shell，不能把局部工具过滤当硬只读；状态并发/公共计划目录也有边界，见 [Q02](../../plugins/optim-agent--dsh-plans/INSIGHT.md#research-q02)至 [Q04](../../plugins/optim-agent--dsh-plans/INSIGHT.md#research-q04)。

> **建议**：未验证方向是已接受plan hash/用户选择的结构化交接，加真实受限评审preset，比较错误执行/错版本与额外交互成本，见 [Q05](../../plugins/optim-agent--dsh-plans/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/optim-agent--dsh-plans/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1374274469-root"></a>

## [dsh-plugin-adapter](../../plugins/1624318455--dsh-plugin-adapter/INSIGHT.md)

[![GitHub ★ 5](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=5&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/1624318455/dsh-plugin-adapter)

> **用途**：已有DSH用户在同一会话进行匿名文本/工具任务，验收应看真实产物、结果续接与终态；目录及ready不是任务成功。见[Q01](../../plugins/1624318455--dsh-plugin-adapter/INSIGHT.md#research-q01)。

> **亮点**：将匿名目录、消息/工具事件、预算夹紧和故障终态接到宿主模型契约；首交付后不再重放有可检查边界，但不是插件独立实现Agent循环或已验证服务保障。见[Q02](../../plugins/1624318455--dsh-plugin-adapter/INSIGHT.md#research-q02)。

> **思考**：根^0.3.4未锁定到所审子包0.6.0；入口池开时relay句柄未接Zen，池关仍受fetch owner与失败ambient回落约束，installer在setter返回void时没有保存/恢复旧slot。条件源码缺口未作为真实宿主故障，产物、实际出口与退出仍是采用门槛。见[Q01](../../plugins/1624318455--dsh-plugin-adapter/INSIGHT.md#research-q01)、[Q03](../../plugins/1624318455--dsh-plugin-adapter/INSIGHT.md#research-q03)。

> **建议**：在已有诊断上绑定一次调用的真实产物/路径、首交付、终态与释放确认，先用匿名失败任务对照原生日志和简单修补；无定位/纠错收益就不产品化。尚未实现或验证，见[Q05](../../plugins/1624318455--dsh-plugin-adapter/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/1624318455--dsh-plugin-adapter/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1201143178-integrations-dsh"></a>

## [dsh-plugin-aitelier](../../plugins/linxuhao--aitelier--integrations-dsh/INSIGHT.md)

[![GitHub ★ 3](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/linxuhao/AItelier) [![npm 30d 882](https://img.shields.io/static/v1?label=npm+30d&message=882&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-aitelier) [![最新发布 2026-09-08](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-08&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-aitelier)

> **用途**：使用 DSH 且已有 AItelier 后端的操作者，希望从会话中操作或观察流水线。

> **亮点**：[Q01](../../plugins/linxuhao--aitelier--integrations-dsh/INSIGHT.md#research-q01) 与 [Q02](../../plugins/linxuhao--aitelier--integrations-dsh/INSIGHT.md#research-q02) 提供预设接线与流程指南；流水线执行本身属于后端。

> **思考**：[Q03](../../plugins/linxuhao--aitelier--integrations-dsh/INSIGHT.md#research-q03) 后端未启用 Cloudflare Access gate 时直接放过写入，不能无条件把无 token 当只读。

> **建议**：[Q05](../../plugins/linxuhao--aitelier--integrations-dsh/INSIGHT.md#research-q05) 假设显示握手和实际授权状态能减少诊断误判，需与现有检查对照。

[查看完整分析](../../plugins/linxuhao--aitelier--integrations-dsh/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1336849011-root"></a>

## [dsh-plugin-bridge](../../plugins/totoro-qaq--dsh-plugin-bridge/INSIGHT.md)

[![GitHub ★ 165](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=165&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Totoro-qaq/dsh-plugin-bridge) [![npm 30d 4,040](https://img.shields.io/static/v1?label=npm+30d&message=4%2C040&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-bridge) [![最新发布 2026-10-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-bridge)

> **用途**：需要在任务中切换工具预设且希望保留关键决策的 DSH 用户。

> **亮点**：[Q01](../../plugins/totoro-qaq--dsh-plugin-bridge/INSIGHT.md#research-q01) 将可编辑预览与目标创建接起来。

> **思考**：[Q02](../../plugins/totoro-qaq--dsh-plugin-bridge/INSIGHT.md#research-q02) 进程内批准和宿主取消不能保证跨重启恰好一次。

> **建议**：[Q04](../../plugins/totoro-qaq--dsh-plugin-bridge/INSIGHT.md#research-q04) 对照检查表能否减少迁移遗漏。

[查看完整分析](../../plugins/totoro-qaq--dsh-plugin-bridge/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333682494-root"></a>

## [dsh-plugin-cc](../../plugins/cpj-dev--dsh-plugin-cc/INSIGHT.md)

[![GitHub ★ 104](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=104&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/cpj-dev/dsh-plugin-cc)

> **用途**：Claude Code 用户需要在当前仓库调用 DSH 审阅或执行任务。

> **亮点**：[Q01](../../plugins/cpj-dev--dsh-plugin-cc/INSIGHT.md#research-q01) 命令化委派并提供结果管理。

> **思考**：[Q02](../../plugins/cpj-dev--dsh-plugin-cc/INSIGHT.md#research-q02) 等待超时仍执行，停止会丢失内存会话。

> **建议**：[Q03](../../plugins/cpj-dev--dsh-plugin-cc/INSIGHT.md#research-q03) 对照手工入口测切换和恢复成本。

[查看完整分析](../../plugins/cpj-dev--dsh-plugin-cc/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1403436778-root"></a>

## [dsh-plugin-chatgpt](../../plugins/ckanner--dsh-plugin-chatgpt/INSIGHT.md)

[![GitHub ★ 31](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=31&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ckanner/dsh-plugin-chatgpt) [![npm 30d 10,322](https://img.shields.io/static/v1?label=npm+30d&message=10%2C322&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-chatgpt) [![最新发布 2026-11-23](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-23&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-chatgpt)

> **用途**：已有授权且主要在 DSH 使用工具的人可从当前宿主选择模型。[Q01](../../plugins/ckanner--dsh-plugin-chatgpt/INSIGHT.md#research-q01)

> **亮点**：对有状态的上下文做作用域校验并保留可回退的可见历史，提供有界的图像引用转换。[Q02](../../plugins/ckanner--dsh-plugin-chatgpt/INSIGHT.md#research-q02) [Q03](../../plugins/ckanner--dsh-plugin-chatgpt/INSIGHT.md#research-q03)

> **思考**：账号授权、宿主附件能力和真实 upstream 模型行为均是运行前置。[Q03](../../plugins/ckanner--dsh-plugin-chatgpt/INSIGHT.md#research-q03) [Q04](../../plugins/ckanner--dsh-plugin-chatgpt/INSIGHT.md#research-q04)

> **建议**：假设保守回放能在迁移同一工作流时减少重新整理历史的时间，错序、回退频繁或结果不可复查时否决。[Q05](../../plugins/ckanner--dsh-plugin-chatgpt/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/ckanner--dsh-plugin-chatgpt/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1336720864-root"></a>

## [dsh-plugin-console](../../plugins/alexyin-tongji--dsh-plugin-console/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/AlexYin-Tongji/dsh-plugin-console) [![npm 30d 1,111](https://img.shields.io/static/v1?label=npm+30d&message=1%2C111&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-console) [![最新发布 2026-08-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-console)

> **用途**：本地维护者集中核对目录来源、精确版本及活动profile，需区分已装与运行中状态。

> **亮点**：把来源核验、明确确认、精确安装、完整profile兼容检查及恢复串为管理闭环，增量在流程而非新包管理算法。详见[Q01](../../plugins/alexyin-tongji--dsh-plugin-console/INSIGHT.md#research-q01)与[Q02](../../plugins/alexyin-tongji--dsh-plugin-console/INSIGHT.md#research-q02)。

> **思考**：canary改临时HOME但仍普通用户进程并继承多项环境变量，不是OS沙箱；真实profile变更与外部初始化副作用也非原子回滚。详见[Q02](../../plugins/alexyin-tongji--dsh-plugin-console/INSIGHT.md#research-q02)。

> **建议**：可探讨最小能力变更收据，列环境/目录/网络与恢复覆盖，再以白名单或OS约束缩小canary能力；兼容与隐私成本未验证。详见[Q05](../../plugins/alexyin-tongji--dsh-plugin-console/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/alexyin-tongji--dsh-plugin-console/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1336663986-root"></a>

## [dsh-plugin-gate](../../plugins/863683348--dsh-plugin-gate/INSIGHT.md)

[![npm 30d 1,494](https://img.shields.io/static/v1?label=npm+30d&message=1%2C494&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-gate) [![最新发布 2026-09-11](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-11&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-gate)

> **用途**：安装陌生插件前检查源码与依赖风险，或在删除前提示目标范围。

> **亮点**：把静态签名、OSV 查询和基线差分整合为 Agent 可调用工具；详见[Q01](../../plugins/863683348--dsh-plugin-gate/INSIGHT.md#research-q01)。

> **思考**：扫描截断/读取或 OSV 失败不一定改变 PASS；guard 不是执行钩子，“绝不写文件”不涵盖 diff/report 可选写入。详见[Q02](../../plugins/863683348--dsh-plugin-gate/INSIGHT.md#research-q02)、[Q03](../../plugins/863683348--dsh-plugin-gate/INSIGHT.md#research-q03)。

> **建议**：将覆盖率不全升为 WARN、把 destructive guard 接入宿主执行层，可减少误信 PASS 和漏拦截；待验证。详见[Q02](../../plugins/863683348--dsh-plugin-gate/INSIGHT.md#research-q02)、[Q03](../../plugins/863683348--dsh-plugin-gate/INSIGHT.md#research-q03)。

[查看完整分析](../../plugins/863683348--dsh-plugin-gate/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335799735-root"></a>

## [dsh-plugin-guard](../../plugins/lxzy-7--dsh-plugin-guard/INSIGHT.md)

[![GitHub ★ 42](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=42&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/lxzy-7/dsh-plugin-guard) [![npm 30d 706](https://img.shields.io/static/v1?label=npm+30d&message=706&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-guard) [![最新发布 2026-09-04](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-04&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-guard)

> **用途**：常更换 DSH 插件的维护者可以研究配置备份和启动故障恢复。

> **亮点**：[Q01](../../plugins/lxzy-7--dsh-plugin-guard/INSIGHT.md#research-q01) 把配置备份接在常见插件工具之前，并提供可定位的事故与回滚入口。

> **思考**：[Q02](../../plugins/lxzy-7--dsh-plugin-guard/INSIGHT.md#research-q02) good 标签没有验证历史启动，[Q03](../../plugins/lxzy-7--dsh-plugin-guard/INSIGHT.md#research-q03) 配置恢复和依赖安装可出现不同结果。

> **建议**：[Q04](../../plugins/lxzy-7--dsh-plugin-guard/INSIGHT.md#research-q04) 将真实启动、渲染与会话验收绑定到快照，可能减少错误回滚点。

[查看完整分析](../../plugins/lxzy-7--dsh-plugin-guard/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333351747-root"></a>

## [dsh-plugin-guide](../../plugins/perrylink--dsh-plugin-guide/INSIGHT.md)

[![GitHub ★ 74](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=74&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/PerryLink/dsh-plugin-guide) [![npm 30d 19,549](https://img.shields.io/static/v1?label=npm+30d&message=19%2C549&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-guide) [![最新发布 2026-11-23](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-23&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-guide)

> **用途**：适用于反复设计和评审 DSH 插件的维护者，需要为发布准备可复核的分层证据。[Q01](../../plugins/perrylink--dsh-plugin-guide/INSIGHT.md#research-q01)

> **亮点**：将兼容入口、用户旅程与工程实践分开取证，明确把执行结论交给实际检查器和旅程记录。[Q01](../../plugins/perrylink--dsh-plugin-guide/INSIGHT.md#research-q01)

> **思考**：指南能解释何时需要运行证据，外部命令未固定版本，且新版宿主走廊与文档基线不同。[Q03](../../plugins/perrylink--dsh-plugin-guide/INSIGHT.md#research-q03)

> **建议**：版本绑定的交接卡或可帮助评审者定位结论变化来源，需用同一插件的跨版本盲评检验，尚未实现。[Q05](../../plugins/perrylink--dsh-plugin-guide/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/perrylink--dsh-plugin-guide/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1397817235-root"></a>

## [dsh-plugin-ide-hub](../../plugins/121212165--dsh-plugin-ide-hub/INSIGHT.md)

[![GitHub ★ 2](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/121212165/dsh-plugin-ide-hub) [![npm 30d 554](https://img.shields.io/static/v1?label=npm+30d&message=554&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-ide-hub) [![最新发布 2026-10-25](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-25&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-ide-hub)

> **用途**：在多个编码工具间查看会话并维护项目规则。

> **亮点**：[Q01](../../plugins/121212165--dsh-plugin-ide-hub/INSIGHT.md#research-q01) 集中本地盘点，[Q02](../../plugins/121212165--dsh-plugin-ide-hub/INSIGHT.md#research-q02) 提供恢复命令与规则初始化。

> **思考**：[Q03](../../plugins/121212165--dsh-plugin-ide-hub/INSIGHT.md#research-q03) 移除直接删除 STRUCTURE.json，标记外空白也可能规范；扫描失败可被跳过。

> **建议**：[Q05](../../plugins/121212165--dsh-plugin-ide-hub/INSIGHT.md#research-q05) 假设结合覆盖、删除与备份的计划可减少误判；未验证。

[查看完整分析](../../plugins/121212165--dsh-plugin-ide-hub/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1341925998-root"></a>

## [dsh-plugin-message-edit](../../plugins/spookysandwich--dsh-plugin-message-edit/INSIGHT.md)

[![GitHub ★ 33](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=33&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/SpookySandwich/dsh-plugin-message-edit) [![npm 30d 5,585](https://img.shields.io/static/v1?label=npm+30d&message=5%2C585&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-message-edit) [![最新发布 2026-11-22](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-22&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-message-edit)

> **用途**：开发者想改写早期约束并对照原结果。合格结果是以正确历史重新生成，同时保留原提示和版本关系。

> **亮点**：[Q01](../../plugins/spookysandwich--dsh-plugin-message-edit/INSIGHT.md#research-q01) 以会话事件边界取回上下文，避免手工重建全部前缀。[Q03](../../plugins/spookysandwich--dsh-plugin-message-edit/INSIGHT.md#research-q03) 用版本控件回到原方案或不同分支。

> **思考**：[Q02](../../plugins/spookysandwich--dsh-plugin-message-edit/INSIGHT.md#research-q02) 停止旧分支可能先于新分支创建，外部执行结果无法从版本导航撤销，授权范围依赖实际部署确认。

> **建议**：[Q04](../../plugins/spookysandwich--dsh-plugin-message-edit/INSIGHT.md#research-q04) 用同一历史提示对照人工重开，检验版本标记能否减少找回旧结果的工时并保持前缀正确。

[查看完整分析](../../plugins/spookysandwich--dsh-plugin-message-edit/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1422240642-root"></a>

## [dsh-plugin-orchd](../../plugins/7bder--dsh-plugin-orchd/INSIGHT.md)

[![npm 30d 660](https://img.shields.io/static/v1?label=npm+30d&message=660&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-orchd) [![最新发布 2026-10-31](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-31&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-orchd)

> **用途**：在 DSH 中跟踪 orchd 项目任务和评审的用户。

> **亮点**：[Q02](../../plugins/7bder--dsh-plugin-orchd/INSIGHT.md#research-q02) 将会话绑定、只读调用与面板集中。

> **思考**：[Q03](../../plugins/7bder--dsh-plugin-orchd/INSIGHT.md#research-q03) 项目引擎仍是可执行代码，安装入口会注入会话提示。

> **建议**：[Q05](../../plugins/7bder--dsh-plugin-orchd/INSIGHT.md#research-q05) 对照现有刷新与 TTL 展示状态来源，测过期误判。

[查看完整分析](../../plugins/7bder--dsh-plugin-orchd/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1378350155-root"></a>

## [dsh-plugin-preflight](../../plugins/aphytot--dsh-plugin-preflight/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/AphyTOT/dsh-plugin-preflight)

> **用途**：插件作者在提交或发布前反复核对结构规则，可把报告接入CI；绿色结果只覆盖已实现检查。[Q01](../../plugins/aphytot--dsh-plugin-preflight/INSIGHT.md#research-q01)

> **亮点**：把DSH特有组合与预发布peer约束变成可重复结构报告，并在不知道宿主版本时限制判断，避免猜测兼容；增量是提交前诊断而非功能验收。[Q01](../../plugins/aphytot--dsh-plugin-preflight/INSIGHT.md#research-q01) [Q02](../../plugins/aphytot--dsh-plugin-preflight/INSIGHT.md#research-q02)

> **思考**：正则外形检查和简化semver不能证明宿主组合正确；宿主版本无法解析时部分规则静默，工具注册失败也静默，用户可能误读无错误为完整通过。[Q03](../../plugins/aphytot--dsh-plugin-preflight/INSIGHT.md#research-q03)

> **建议**：可增加已检查/未知的覆盖报告，并以固定官方解析器差分核对边界；若提示不能促成行动或依赖破坏离线诊断，应收窄。未验证。[Q04](../../plugins/aphytot--dsh-plugin-preflight/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/aphytot--dsh-plugin-preflight/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1218860433-plugins-dsh-strict-spec"></a>

## [dsh-plugin-strict-spec](../../plugins/kw12121212--strict-spec-driven--plugins-dsh-strict-spec/INSIGHT.md)

[![npm 30d 543](https://img.shields.io/static/v1?label=npm+30d&message=543&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-strict-spec) [![最新发布 2026-10-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-strict-spec)

> **用途**：使用 strict-spec-driven 的 DSH 用户希望在会话中查阅工作区文档和推进里程碑。

> **亮点**：[Q01](../../plugins/kw12121212--strict-spec-driven--plugins-dsh-strict-spec/INSIGHT.md#research-q01) 和 [Q02](../../plugins/kw12121212--strict-spec-driven--plugins-dsh-strict-spec/INSIGHT.md#research-q02) 组织会话文档及读取错误；[Q03](../../plugins/kw12121212--strict-spec-driven--plugins-dsh-strict-spec/INSIGHT.md#research-q03) 提供确认式目标入口。

> **思考**：[Q03](../../plugins/kw12121212--strict-spec-driven--plugins-dsh-strict-spec/INSIGHT.md#research-q03) 查看本身与目标驱动的后续修改必须分开判断；[Q04](../../plugins/kw12121212--strict-spec-driven--plugins-dsh-strict-spec/INSIGHT.md#research-q04) 实际 Skill 来源依赖宿主。

> **建议**：[Q05](../../plugins/kw12121212--strict-spec-driven--plugins-dsh-strict-spec/INSIGHT.md#research-q05) 假设显示目标工作区与 Skill 来源能减少误认，需与现有确认对照。

[查看完整分析](../../plugins/kw12121212--strict-spec-driven--plugins-dsh-strict-spec/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1399011094-root"></a>

## [dsh-plugin-task-forge](../../plugins/121212165--dsh-plugin-task-forge/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/121212165/dsh-plugin-task-forge)

> **用途**：在多个 Agent 窗口交接同一开发任务的操作者。

> **亮点**：[Q01](../../plugins/121212165--dsh-plugin-task-forge/INSIGHT.md#research-q01) 将交接包和版本回读纳入同一工作流。

> **思考**：[Q02](../../plugins/121212165--dsh-plugin-task-forge/INSIGHT.md#research-q02) 结构 READY 不能证明理解，多文件状态仍可部分更新。

> **建议**：[Q04](../../plugins/121212165--dsh-plugin-task-forge/INSIGHT.md#research-q04) 用验收项 ID 的缺失提示减少错误放行。

[查看完整分析](../../plugins/121212165--dsh-plugin-task-forge/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1422943787-root"></a>

## [dsh-plugin-veriscope](../../plugins/4444wjt--dsh-plugin-veriscope/INSIGHT.md)

[![npm 30d 956](https://img.shields.io/static/v1?label=npm+30d&message=956&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-veriscope) [![最新发布 2026-10-18](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-18&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-veriscope)

> **用途**：维护者交付前核已有评测与阈值，避免旧PASS被无条件复用。详见[Q01](../../plugins/4444wjt--dsh-plugin-veriscope/INSIGHT.md#research-q01)。

> **亮点**：把阈值判定、缺证据保留和当前性回执接合，减少只看旧均值的误读。详见[Q01](../../plugins/4444wjt--dsh-plugin-veriscope/INSIGHT.md#research-q01)。

> **思考**：门禁仅消费所提供分数，不证明样本总体/评分真实，本地摘要不抵抗整体重写，child kill不等进程树回收。详见[Q03](../../plugins/4444wjt--dsh-plugin-veriscope/INSIGHT.md#research-q03)、[Q05](../../plugins/4444wjt--dsh-plugin-veriscope/INSIGHT.md#research-q05)。

> **建议**：研究独立签名评测清单/总体计数及可恢复受管ID、进程组强杀，比较错放行与恢复。当前未验证。详见[Q06](../../plugins/4444wjt--dsh-plugin-veriscope/INSIGHT.md#research-q06)。

[查看完整分析](../../plugins/4444wjt--dsh-plugin-veriscope/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1342084531-root"></a>

## [dsh-ponytail](../../plugins/wenaixi--dsh-ponytail/INSIGHT.md)

[![GitHub ★ 42](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=42&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Wenaixi/dsh-ponytail) [![npm 30d 5,421](https://img.shields.io/static/v1?label=npm+30d&message=5%2C421&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@wenaixi/dsh-ponytail) [![最新发布 2026-10-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@wenaixi/dsh-ponytail)

> **用途**：希望减少过度实现的开发者可以在隔离会话观察小修复的任务范围及真实提示。

> **亮点**：[Q01](../../plugins/wenaixi--dsh-ponytail/INSIGHT.md#research-q01) 将上游工程规则适配成 DSH 提示段、Skill 目录与会话模式。

> **思考**：[Q02](../../plugins/wenaixi--dsh-ponytail/INSIGHT.md#research-q02) 默认 off 的新具名会话可回退 full，[Q03](../../plugins/wenaixi--dsh-ponytail/INSIGHT.md#research-q03) 本地基线锁定不足以证明供应商缓存。

> **建议**：[Q04](../../plugins/wenaixi--dsh-ponytail/INSIGHT.md#research-q04) 分开保存明确关闭与未初始化，并记录真实前缀，可能让切档可查。

[查看完整分析](../../plugins/wenaixi--dsh-ponytail/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1344714177-root"></a>

## [dsh-pr-description](../../plugins/988hj7tczd-oss--dsh-pr-description/INSIGHT.md)

[![npm 30d 368](https://img.shields.io/static/v1?label=npm+30d&message=368&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-pr-description) [![最新发布 2026-08-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-pr-description)

> **用途**：适合已有分支提交、需要快速整理可编辑 PR 草稿的开发者；合格结果须正确 base 和人工核事实。

> **亮点**：将 Git 差异事实、有限符号与 breaking 规则、五段模板、可选确认和 gh 动作连接成 DSH 工具；减少统计排版，未实现模型理解业务动机。详见[Q02](../../plugins/988hj7tczd-oss--dsh-pr-description/INSIGHT.md#research-q02)。

> **思考**：自动 base 可选错；正则符号与模板不知真实测试。输出经 Node fs 按用户路径直接写，未见本工具内 containment；confirm 只预览标题与路径，openPr 是实际远端创建。详见[Q03](../../plugins/988hj7tczd-oss--dsh-pr-description/INSIGHT.md#research-q03)。

> **建议**：可让描述每段引用 diff 事实，无法由 diff 证明的动机与测试保留待填写，并用重命名、多语言和未跑测试样本比较错误与改写时间；未实现。详见[Q05](../../plugins/988hj7tczd-oss--dsh-pr-description/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/988hj7tczd-oss--dsh-pr-description/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1353490737-root"></a>

## [dsh-prime-memory](../../plugins/drscrewdriver--dsh-prime-memory/INSIGHT.md)

[![GitHub ★ 61](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=61&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/drscrewdriver/dsh-prime-memory) [![npm 30d 188,401](https://img.shields.io/static/v1?label=npm+30d&message=188%2C401&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-prime-memory) [![最新发布 2026-12-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-prime-memory)

> **用途**：反复重开 DSH 会话的开发者，可把曾确认的仓库测试或协作约定作为继续任务的候选线索。[Q01](../../plugins/drscrewdriver--dsh-prime-memory/INSIGHT.md#research-q01)

> **亮点**：捕获、持续提炼与模型前置召回构成可追溯链路，已构造的消息需等宿主接受才去重。[Q01](../../plugins/drscrewdriver--dsh-prime-memory/INSIGHT.md#research-q01) [Q03](../../plugins/drscrewdriver--dsh-prime-memory/INSIGHT.md#research-q03) 可选 git-common 身份同时读取旧目录键，方便同仓工作树复用约定。[Q04](../../plugins/drscrewdriver--dsh-prime-memory/INSIGHT.md#research-q04)

> **思考**：轮末水位记录先于实际蒸馏，[Q02](../../plugins/drscrewdriver--dsh-prime-memory/INSIGHT.md#research-q02) 所见中断窗口会使有捕获记录却没有可召回结果。自动注入也不会自动确认版本仍适用，工作区缺席可能进入不过滤路径。[Q04](../../plugins/drscrewdriver--dsh-prime-memory/INSIGHT.md#research-q04) [Q07](../../plugins/drscrewdriver--dsh-prime-memory/INSIGHT.md#research-q07)

> **建议**：待验证的是将规则版本、实际工作区与宿主注入回执合并展示，能减少用户采用旧约定。按 [Q07](../../plugins/drscrewdriver--dsh-prime-memory/INSIGHT.md#research-q07) 比较人工交接与自动召回；规则误用不降或新增复核成本较高时应保留原交接流程。

[查看完整分析](../../plugins/drscrewdriver--dsh-prime-memory/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334481905-plugin"></a>

## [dsh-progress-viz (plugin)](../../plugins/2008924--dsh-progress-viz--plugin/INSIGHT.md)



> **用途**：headless 长任务需要了解阶段与最近动作，插件向同目录看板提供事件投影。详见[Q01](../../plugins/2008924--dsh-progress-viz--plugin/INSIGHT.md#research-q01)。

> **亮点**：插件把噪音过滤前移到 DSH 事件源，减少看板直接读会话文件的依赖。详见[Q01](../../plugins/2008924--dsh-progress-viz--plugin/INSIGHT.md#research-q01)。

> **思考**：空闲 finished 状态不可恢复，末项未完成时也显示 100%，费用字段有重复口径风险。详见[Q02](../../plugins/2008924--dsh-progress-viz--plugin/INSIGHT.md#research-q02)和[Q03](../../plugins/2008924--dsh-progress-viz--plugin/INSIGHT.md#research-q03)。

> **建议**：与独立 zstd 解析并行对照延迟、资源和终态准确率，若会话恢复误判或误导超过收益则收窄或修正直写增量。详见[Q05](../../plugins/2008924--dsh-progress-viz--plugin/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/2008924--dsh-progress-viz--plugin/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1339316901-root"></a>

## [dsh-project-memory](../../plugins/00080000--dsh-project-memory/INSIGHT.md)

[![GitHub ★ 29](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=29&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/00080000/dsh-project-memory) [![npm 30d 6,120](https://img.shields.io/static/v1?label=npm+30d&message=6%2C120&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@yolk_vat-y/dsh-project-memory) [![最新发布 2026-11-02](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-02&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@yolk_vat-y/dsh-project-memory)

> **用途**：面向反复返回同一代码项目的开发者，提供任务续接、带来源的索引召回与经验记录；合格续接仍须回原文件核对。

> **亮点**：[Q01](../../plugins/00080000--dsh-project-memory/INSIGHT.md#research-q01) 和 [Q02](../../plugins/00080000--dsh-project-memory/INSIGHT.md#research-q02) 支持把任务、相关文件与经验召回组合进跨会话开发流程；可减少重新整理的潜在步骤，尚无端到端收益数据。

> **思考**：[Q03](../../plugins/00080000--dsh-project-memory/INSIGHT.md#research-q03) 显示 exact 是状态占位，Saved 只反映变更被接受；锁失败后的待持久化与经验是否仍正确须另行核对。

> **建议**：[Q04](../../plugins/00080000--dsh-project-memory/INSIGHT.md#research-q04) 提出未验证方向，将接受、待持久化、读回确认及来源变化分别展示；用锁竞争和源文件改动对照误信与恢复时间，若总负担不降则放弃。

[查看完整分析](../../plugins/00080000--dsh-project-memory/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1429598927-root"></a>

## [dsh-pstack](../../plugins/l246804--dsh-pstack/INSIGHT.md)

[![GitHub ★ 67](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=67&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/l246804/dsh-pstack) [![npm 30d 4,401](https://img.shields.io/static/v1?label=npm+30d&message=4%2C401&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-pstack) [![最新发布 2026-11-23](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-23&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-pstack)

> **用途**：长会话处理需要计划、实现、审查与验证的代码改动，开发者在父会话统筹，按需让子代理收集证据或实现。

> **亮点**：[Q01](../../plugins/l246804--dsh-pstack/INSIGHT.md#research-q01) 保留上游工作流主体并增加 DSH 接线。[Q02](../../plugins/l246804--dsh-pstack/INSIGHT.md#research-q02) 按宿主事件保存与推进检查点，[Q03](../../plugins/l246804--dsh-pstack/INSIGHT.md#research-q03) 把显式模型和只读策略接到原生服务。

> **思考**：[Q02](../../plugins/l246804--dsh-pstack/INSIGHT.md#research-q02) 规则注入改变模型所见，也增加上下文与状态。[Q03](../../plugins/l246804--dsh-pstack/INSIGHT.md#research-q03) 激活、实际执行与验收是不同阶段；[Q04](../../plugins/l246804--dsh-pstack/INSIGHT.md#research-q04) 暂无固定版的交付对照。

> **建议**：[Q04](../../plugins/l246804--dsh-pstack/INSIGHT.md#research-q04) 用同模型同任务比较原生手工加载与自动提示、委派，检验是否真正减少遗漏验证而没有增加净返工。

[查看完整分析](../../plugins/l246804--dsh-pstack/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1339045665-root"></a>

## [dsh-qa](../../plugins/naodeng--dsh-qa/INSIGHT.md)

[![GitHub ★ 34](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=34&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/naodeng/dsh-qa) [![npm 30d 2,032](https://img.shields.io/static/v1?label=npm+30d&message=2%2C032&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-qa) [![最新发布 2026-11-11](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-11&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-qa)

> **用途**：个人 QA 或测试负责人可以在 DSH 项目旁管理需求、测试执行与交付证据。

> **亮点**：[Q01](../../plugins/naodeng--dsh-qa/INSIGHT.md#research-q01) 的工作台把受控执行、证据保全和可解释门禁放到本机工作流。

> **思考**：[Q02](../../plugins/naodeng--dsh-qa/INSIGHT.md#research-q02) 发现任务门禁取项目最后一条运行，任务来源相同仍不足以证明证据属于所选任务。

> **建议**：[Q03](../../plugins/naodeng--dsh-qa/INSIGHT.md#research-q03) 提出贯通运行、证据和门禁的任务身份，并用交错运行验证归属。

[查看完整分析](../../plugins/naodeng--dsh-qa/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1353726715-root"></a>

## [dsh-qa-suite-n23](../../plugins/all3ncn--dsh-qa-suite-n23/INSIGHT.md)



> **用途**：TS 开发者可在模型编辑后读 tsc 诊断，并用 /code-review 召集本地审查；前者是编译器结果，后者是待复核问题候选。

> **亮点**：吸收两份上游的 TS 诊断与模型审查流程，提供一个 host 包的工具和命令入口；未见诊断自动约束审查放行的共同机制。详见[Q02](../../plugins/all3ncn--dsh-qa-suite-n23/INSIGHT.md#research-q02)。

> **思考**：code_check 优先全局最近缓存项目而非调用会话 cwd，可能返回别的项目诊断；审查阈值只是 Agent 提示，不是校准准确率或程序验收。详见[Q03](../../plugins/all3ncn--dsh-qa-suite-n23/INSIGHT.md#research-q03)。

> **建议**：可按会话绑定项目与诊断版本，并要求审查意见引用同版本证据；以双项目交错和缺陷注入对照错根率、接受率及成本。未实现。详见[Q05](../../plugins/all3ncn--dsh-qa-suite-n23/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/all3ncn--dsh-qa-suite-n23/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1423215373-root"></a>

## [dsh-reaper](../../plugins/11111353535--dsh-reaper/INSIGHT.md)



> **用途**：维护者诊断遗留dev服务器占端口，需核完整影响和可恢复服务。

> **亮点**：将归属理由、后代影响预览和端口回查集中，优于仅按端口kill，但非进程身份或会话授权保证。详见[Q01](../../plugins/11111353535--dsh-reaper/INSIGHT.md#research-q01)与[Q02](../../plugins/11111353535--dsh-reaper/INSIGHT.md#research-q02)。

> **思考**：后代漏保护端口、信号前无身份重核，free_port不强制归属，取消和IPv4 TCP探测不足以证明安全回收。详见[Q02](../../plugins/11111353535--dsh-reaper/INSIGHT.md#research-q02)。

> **建议**：可探讨身份/计划hash绑定和精确端点回收收据，逐信号重核保护/取消并保留unknown，跨OS成本未验证。详见[Q05](../../plugins/11111353535--dsh-reaper/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/11111353535--dsh-reaper/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334434866-root"></a>

## [dsh-recall-plugin](../../plugins/limbo947--dsh-recall-plugin/INSIGHT.md)

[![GitHub ★ 53](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=53&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/limbo947/dsh-recall-plugin) [![npm 30d 7,107](https://img.shields.io/static/v1?label=npm+30d&message=7%2C107&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-recall-plugin) [![最新发布 2026-11-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-recall-plugin)

> **用途**：dsh-recall-plugin2.6.5是原生Host/客户端插件，目标是用户发现自己发错指令、Agent已改工作区，希望回到那轮前重新表述。完整撤回同时处理文件、会话版本与草稿；仅消息撤回/编辑重发则不动文件。成功须纳入范围的文件符合目标快照、会话确在正确turn边界、原会话可查且草稿/附件缺失被明确告知，不是按钮变成功。

> **亮点**：[Q01](../../plugins/limbo947--dsh-recall-plugin/INSIGHT.md#research-q01)、[Q03](../../plugins/limbo947--dsh-recall-plugin/INSIGHT.md#research-q03)将文件回退、会话切点和重发接入同一UI，真实预览/树指纹/忙碌/格式/救援与中断恢复护栏比单独fork多保护工作区。

> **思考**：[Q02](../../plugins/limbo947--dsh-recall-plugin/INSIGHT.md#research-q02)、[Q04](../../plugins/limbo947--dsh-recall-plugin/INSIGHT.md#research-q04)快照异步且范围有限，安全tag/journal可失败继续，文件/fork/归档/附件部分完成；不撤外部效果/所有人工改动，不是全组事务或秘密擦除。

> **建议**：[Q06](../../plugins/limbo947--dsh-recall-plugin/INSIGHT.md#research-q06)提出未验证的严格恢复锚档/阶段回执及捕获时点标注，用故障对照测无锚覆盖/误完成/人工编辑损失和恢复成本，不重造git。

[查看完整分析](../../plugins/limbo947--dsh-recall-plugin/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1336856993-root"></a>

## [dsh-redteam-model](../../plugins/seaof0--dsh-redteam-model/INSIGHT.md)

[![GitHub ★ 758](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=758&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/SeaOf0/dsh-redteam-model)

> **用途**：已有明确授权与专业工具环境的安全研究人员，可关注合集的管理及结构/语义分工设计。

> **亮点**：[Q01](../../plugins/seaof0--dsh-redteam-model/INSIGHT.md#research-q01) 与 [Q02](../../plugins/seaof0--dsh-redteam-model/INSIGHT.md#research-q02)支持的贡献是将安全研究资产及多插件管理收拢，并记录变更状态；[Q03](../../plugins/seaof0--dsh-redteam-model/INSIGHT.md#research-q03)结构与manual分工可借鉴，不能算新模型或已验证安全结果。

> **思考**：[Q03](../../plugins/seaof0--dsh-redteam-model/INSIGHT.md#research-q03)说明pass只由结构checks决定，manual语义未因此通过；[Q02](../../plugins/seaof0--dsh-redteam-model/INSIGHT.md#research-q02)取消不终止运行中的变更，中断failed也非回滚。根管理和流程文本不能代替全套授权及安全结论验收。

> **建议**：[Q05](../../plugins/seaof0--dsh-redteam-model/INSIGHT.md#research-q05) 提出复用已有pass/manual字段的分离呈现假设，先排除现UI已有，再用结构齐全但结论错误的离线报告比较误放行；不能改善就不推广。

[查看完整分析](../../plugins/seaof0--dsh-redteam-model/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333787962-root"></a>

## [dsh-remote](../../plugins/flymysql--dsh-remote/INSIGHT.md)

[![GitHub ★ 474](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=474&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/flymysql/dsh-remote) [![npm 30d 651,556](https://img.shields.io/static/v1?label=npm+30d&message=651%2C556&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-remote) [![最新发布 2026-12-22](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-22&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-remote)

> **用途**：多机维护者需要辨认宿主目录并保留文件原有换行。

> **亮点**：[Q01](../../plugins/flymysql--dsh-remote/INSIGHT.md#research-q01) 判为远端时可在应用中浏览目录，缺少浏览能力就明确要求路径，避免等待另一台机器上的弹窗。

> **思考**：[Q03](../../plugins/flymysql--dsh-remote/INSIGHT.md#research-q03) 文件检查和更名分两步进行，写入前的核对能覆盖所有并发修改吗？

> **建议**：[Q03](../../plugins/flymysql--dsh-remote/INSIGHT.md#research-q03) 可并列显示路径、命中数与换行差异，比较误改和恢复时间。

[查看完整分析](../../plugins/flymysql--dsh-remote/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1338300924-root"></a>

## [dsh-remote-ssh](../../plugins/zhangfengshun--dsh-remote-ssh/INSIGHT.md)

[![GitHub ★ 56](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=56&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ZhangFengshun/dsh-remote-ssh) [![npm 30d 7,255](https://img.shields.io/static/v1?label=npm+30d&message=7%2C255&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@zhangfengshun/dsh-remote-ssh) [![最新发布 2026-11-03](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-03&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@zhangfengshun/dsh-remote-ssh)

> **用途**：这是原生DSH双面插件2.4.44，面向已有SSH服务器/超算账号、想在DSH同一会话操作远端工作区的人。Host接SSH工具/工作区和文件路由，客户端提供连接设置与远程目录流程，betterSidebar软注入才有远程编辑器页签；patch同时配置better-sidebar及新版terminal-controller的shell wrapper。因此不是新的SSH协议/沙箱，也不是仅把ssh命令提示给模型。成功须所选远端/目录真正收到命令和文件、模型/文件页/终端一致，结果与取消可核，不是工作区名字显示远程。

> **亮点**：[Q01](../../plugins/zhangfengshun--dsh-remote-ssh/INSIGHT.md#research-q01)、[Q02](../../plugins/zhangfengshun--dsh-remote-ssh/INSIGHT.md#research-q02)将连接、工作区上下文、原生目录/终端/文件及模型工具串起来，池化/缓存降低重复连接步骤；未测性能收益。

> **思考**：[Q02](../../plugins/zhangfengshun--dsh-remote-ssh/INSIGHT.md#research-q02)exec的cd失败仍继续、显式write直接覆盖且与README原子主张不符；[Q03](../../plugins/zhangfengshun--dsh-remote-ssh/INSIGHT.md#research-q03)、[Q04](../../plugins/zhangfengshun--dsh-remote-ssh/INSIGHT.md#research-q04)路径非权限界、超时不杀远端/取消尽力HUP，不能用于未核敏感写/计算。

> **建议**：[Q05](../../plugins/zhangfengshun--dsh-remote-ssh/INSIGHT.md#research-q05)提出未验证的canonical目标拒绝、临时写版本/rename和远端operation/job回执，在既有SSH/调度器上核错目录/损坏/重复与人审。

[查看完整分析](../../plugins/zhangfengshun--dsh-remote-ssh/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1424433303-root"></a>

## [dsh-restart-dock](../../plugins/7gzgn--dsh-restart-dock/INSIGHT.md)

[![npm 30d 350](https://img.shields.io/static/v1?label=npm+30d&message=350&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-restart-dock) [![最新发布 2026-11-03](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-03&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-restart-dock)

> **用途**：Windows 上调试 DSH 插件的开发者需要频繁区分客户端刷新和 Host 重启；基线是关窗口、找快捷方式再打开。合格结果是只在用户二次确认后重启明确的 DSH 进程树，页面能区分失败、取消和恢复，正在执行的任务不会被误认为已保存。 详见[Q01](../../plugins/7gzgn--dsh-restart-dock/INSIGHT.md#research-q01)。

> **亮点**：[Q03](../../plugins/7gzgn--dsh-restart-dock/INSIGHT.md#research-q03) 将刷新/重启区分、尽力构建检查、页面倒计时和本地报告组合成开发入口；不是保证落盘的安全重启协议。

> **思考**：[Q04](../../plugins/7gzgn--dsh-restart-dock/INSIGHT.md#research-q04) 页面确认没有Host凭据约束，强停没有任务交接；[Q02](../../plugins/7gzgn--dsh-restart-dock/INSIGHT.md#research-q02) POST后无取消且恢复未绑定本次id。

> **建议**：未验证假设是把当前任务忙闲状态接入重启坞，只在会话已落盘且无活跃工具时启用“安全重启”，可减少中断事故。最小实验注入活跃/空闲/写盘三种状态各 20 次，比较当前按钮与门控版的误中断率、恢复成功率和等待时间；若忙闲信号漏报一次破坏性中断即不应自动启用。 详见[Q08](../../plugins/7gzgn--dsh-restart-dock/INSIGHT.md#research-q08)。

[查看完整分析](../../plugins/7gzgn--dsh-restart-dock/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1422176522-root"></a>

## [dsh-restart-planner](../../plugins/7gzgn--dsh-restart-planner/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/7gzgn/dsh-restart-planner) [![npm 30d 777](https://img.shields.io/static/v1?label=npm+30d&message=777&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-restart-planner) [![最新发布 2026-10-22](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-22&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-restart-planner)

> **用途**：代理安装或修改 Host 插件后需要重启才能继续，但当前进程不能杀死自己；基线是让用户手工重开并再次提示继续。合格结果是本轮回复先送达、会话落盘、明确目标被重拉、状态可审计，且自动继续只在新进程接受 prompt 后清标记。 详见[Q01](../../plugins/7gzgn--dsh-restart-planner/INSIGHT.md#research-q01)。

> **亮点**：[Q03](../../plugins/7gzgn--dsh-restart-planner/INSIGHT.md#research-q03) 增量是延迟重启计划、跨生命周期helper与会话继续标记的组合；静默只是一种启发式，不保证回复送达或落盘完成。

> **思考**：[Q04](../../plugins/7gzgn--dsh-restart-planner/INSIGHT.md#research-q04) 静默超时、取消与TCP健康都不能证明原任务安全交接；[Q07](../../plugins/7gzgn--dsh-restart-planner/INSIGHT.md#research-q07) 继续提示缺幂等收据。

> **建议**：未验证假设是给恢复标记增加原任务幂等键与上一步完成摘要，可把“继续一句话”升级为可判重的恢复协议。最小实验让 20 个含外部写入的任务在四个阶段重启，比较当前 prompt 与幂等恢复的重复副作用、丢步骤率和人工接管次数；任一重复写远端即否定自动恢复。 详见[Q08](../../plugins/7gzgn--dsh-restart-planner/INSIGHT.md#research-q08)。

[查看完整分析](../../plugins/7gzgn--dsh-restart-planner/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1336677036-root"></a>

## [dsh-rewind](../../plugins/sirilee--dsh-rewind/INSIGHT.md)

[![GitHub ★ 327](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=327&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/SiriLee/dsh-rewind) [![npm 30d 68,912](https://img.shields.io/static/v1?label=npm+30d&message=68%2C912&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-rewind-plugin) [![最新发布 2026-12-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-rewind-plugin)

> **用途**：反复调整实现需求的 DSH Web 开发者希望从已经发送的真实用户消息原处重试，同时能区分草稿、对话与工作区变化。

> **亮点**：[Q01](../../plugins/sirilee--dsh-rewind/INSIGHT.md#research-q01) 将原会话的持久消息身份直接连到预览，保留已有的头序号校验和对话投影。[Q03](../../plugins/sirilee--dsh-rewind/INSIGHT.md#research-q03) 官方用户动作槽允许同栏扩展共同出现，第三方仍可使用独立入口和同一预览提交链。

> **思考**：[Q02](../../plugins/sirilee--dsh-rewind/INSIGHT.md#research-q02) 同窗回退不等于所有文件恢复，组合模式先更新对话，可留下文件部分失败；相同长度和旧修改时间会让检查器略过差异。[Q01](../../plugins/sirilee--dsh-rewind/INSIGHT.md#research-q01) 草稿回填还依赖当前主视图与宿主服务。

> **建议**：[Q05](../../plugins/sirilee--dsh-rewind/INSIGHT.md#research-q05) 把对话投影、文字草稿、图片草稿和工作区逐项展示成独立结果，或可减少部分成功时的误续写。应通过包含忙状态、头改变、缺检查点和非空草稿的对照检验。

[查看完整分析](../../plugins/sirilee--dsh-rewind/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334586481-root"></a>

## [dsh-routing-suite](../../plugins/yjh051108--dsh-routing-suite/INSIGHT.md)

[![GitHub ★ 6,995](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=6%2C995&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/yjh051108/dsh-routing-suite)

> **用途**：DSH 插件开发者需要反复调试运行时插件、按任务选择提示词，并在较长清单保留阶段状态。

> **亮点**：[Q03](../../plugins/yjh051108--dsh-routing-suite/INSIGHT.md#research-q03) 与 [Q07](../../plugins/yjh051108--dsh-routing-suite/INSIGHT.md#research-q07) 支持热装配和阶段任务约束。两个入口分别提供工具生命周期与结构化状态，不能用作者路线的单项结果代表套装整体。

> **思考**：[Q04](../../plugins/yjh051108--dsh-routing-suite/INSIGHT.md#research-q04) 的两个限制仍在。根 README 的宿主目标小于 0.2.0，热装配使用宿主内部缓存；graded 的保存错误不会在部分工具回执中体现。

> **建议**：[Q08](../../plugins/yjh051108--dsh-routing-suite/INSIGHT.md#research-q08) 假设把工具成功与持久写入绑定可消除误报，用写失败、正常完成及重载对照检查。

[查看完整分析](../../plugins/yjh051108--dsh-routing-suite/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335780030-root"></a>

## [dsh-sandbox-escalation-fix](../../plugins/hakureimonika--dsh-sandbox-escalation-fix/INSIGHT.md)

[![GitHub ★ 56](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=56&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/HakureiMonika/dsh-sandbox-escalation-fix) [![npm 30d 341](https://img.shields.io/static/v1?label=npm+30d&message=341&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-sandbox-escalation-fix) [![最新发布 2026-09-18](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-18&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-sandbox-escalation-fix)

> **用途**：受支持旧DSH上第三方模型反复发送无效升级参数时的局部修复。见 [Q01](../../plugins/hakureimonika--dsh-sandbox-escalation-fix/INSIGHT.md#research-q01)。

> **亮点**：会话级schema/参数/提示一致性修复，保留原delegate；不增加权限或替代沙箱。见 [Q01](../../plugins/hakureimonika--dsh-sandbox-escalation-fix/INSIGHT.md#research-q01)、[Q03](../../plugins/hakureimonika--dsh-sandbox-escalation-fix/INSIGHT.md#research-q03)。

> **思考**：官方已缓解使必要性待测，补丁又依赖具体工具契约；运行中不兼容可仅日志停包装，启动成功不证所有目标持续生效。见 [Q02](../../plugins/hakureimonika--dsh-sandbox-escalation-fix/INSIGHT.md#research-q02)、[Q03](../../plugins/hakureimonika--dsh-sandbox-escalation-fix/INSIGHT.md#research-q03)。

> **建议**：把会话权限投影与执行回执迁入原生宿主，比较无效调用和错误放行；官方已等效或陈旧schema更差即推翻。见 [Q04](../../plugins/hakureimonika--dsh-sandbox-escalation-fix/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/hakureimonika--dsh-sandbox-escalation-fix/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1339251799-root"></a>

## [dsh-secure-audit](../../plugins/pensivefei--dsh-secure-audit/INSIGHT.md)

[![GitHub ★ 86](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=86&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/PensiveFei/dsh-secure-audit) [![npm 30d 2,799](https://img.shields.io/static/v1?label=npm+30d&message=2%2C799&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-secure-audit) [![最新发布 2026-11-02](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-02&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-secure-audit)

> **用途**：需要在文本转交前检查风险与敏感字段的开发者。

> **亮点**：[Q01](../../plugins/pensivefei--dsh-secure-audit/INSIGHT.md#research-q01) 把扫描依据与覆盖状态接到模型工具；不自动强制阻断。

> **思考**：[Q02](../../plugins/pensivefei--dsh-secure-audit/INSIGHT.md#research-q02) 不完整默认allow与可配模型原文传输需要调用方处理。

> **建议**：[Q04](../../plugins/pensivefei--dsh-secure-audit/INSIGHT.md#research-q04) 对scanComplete的显式集成可能减少错误放行，尚未验证。

[查看完整分析](../../plugins/pensivefei--dsh-secure-audit/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1372976273-root"></a>

## [dsh-session-diff](../../plugins/2002xiaoyu--dsh-session-diff/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/2002XiaoYu/dsh-session-diff)

> **用途**：给同时处理多个会话的开发者一个会话级审查入口，以保留的write/edit事件和当前文件形成差异视图；不代替全仓库验收。

> **亮点**：把会话工具hunk、逆序还原与侧栏路由组合为会话级审查视图，并仅接管存在会话改动的文件。相对Git提供不同归因入口，Myers与宿主格式不属原创贡献；没有同条件审查收益对照。详见[Q03](../../plugins/2002xiaoyu--dsh-session-diff/INSIGHT.md#research-q03)。

> **思考**：可信会话归因仍依赖启发式基线。后缀路径、重复片段和未校验跨页版本可能造成歧义，已发现的降级提示也不覆盖所有错配条件；均为源码推断，未复现。不能据此证明修改完整性。详见[Q04](../../plugins/2002xiaoyu--dsh-session-diff/INSIGHT.md#research-q04)。

> **建议**：可进一步探讨版本绑定会话差异，用规范路径、事件前后版本与一致分页取代部分启发式还原；新增宿主接口和存储负担，须与当前实现及Git对照错归因与资源成本，未验证。详见[Q08](../../plugins/2002xiaoyu--dsh-session-diff/INSIGHT.md#research-q08)。

[查看完整分析](../../plugins/2002xiaoyu--dsh-session-diff/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1393980674-root"></a>

## [dsh-sidebar-git-graph](../../plugins/afundog--dsh-sidebar-git-graph/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/AFunDog/dsh-sidebar-git-graph)

> **用途**：开发者在多工作树会话中确认仓库、分支和改动归属；合格结果需交代选择来源、截断和本地新鲜度。

> **亮点**：把Git图谱、工作树与差异接到DSH会话，在手选、标签和历史提示间明确优先级并显示回退原因；贡献属于可解释的接线与信息组织，不是新的Git机制。详见[Q03](../../plugins/afundog--dsh-sidebar-git-graph/INSIGHT.md#research-q03)。

> **思考**：只读不能保证授权隔离或快照一致性。无工作区候选时存在claimed-unfenced退路，图谱与改动独立读取可能跨时点；这些是静态边界，未作越权或竞态复现。详见[Q04](../../plugins/afundog--dsh-sidebar-git-graph/INSIGHT.md#research-q04)。

> **建议**：可探索共同读取收据与状态变化提示，以显式呈现跨请求不一致；需比较误判、误报和尾延迟，当前未实现，不计为已有创新。详见[Q08](../../plugins/afundog--dsh-sidebar-git-graph/INSIGHT.md#research-q08)。

[查看完整分析](../../plugins/afundog--dsh-sidebar-git-graph/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1404374196-packages-dsh-sieve"></a>

## [dsh-sieve](../../plugins/sev7een7--dsh-sieve--packages-dsh-sieve/INSIGHT.md)

[![GitHub ★ 110](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=110&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Sev7eEn7/dsh-sieve) [![npm 30d 1,523](https://img.shields.io/static/v1?label=npm+30d&message=1%2C523&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-sieve) [![最新发布 2026-11-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-sieve)

> **用途**：长编码会话维护者可用它减少重复日志进入模型的机会；任务质量和原文可取回是合格条件。[Q01](../../plugins/sev7een7--dsh-sieve--packages-dsh-sieve/INSIGHT.md#research-q01)

> **亮点**：它在工具结果入档前做有门槛的删减，并把历史批量替换与原文指针连接起来；这是可复用的集成设计，部分机制有第三方移植归属，不能称为全新算法。[Q01](../../plugins/sev7een7--dsh-sieve--packages-dsh-sieve/INSIGHT.md#research-q01) [Q02](../../plugins/sev7een7--dsh-sieve--packages-dsh-sieve/INSIGHT.md#research-q02)

> **思考**：保全原文并不保证模型会及时重读，判断失效也可能留下规则删减结果；净字符减少不能代替任务质量和总费用对照。[Q02](../../plugins/sev7een7--dsh-sieve--packages-dsh-sieve/INSIGHT.md#research-q02) [Q03](../../plugins/sev7een7--dsh-sieve--packages-dsh-sieve/INSIGHT.md#research-q03)

> **建议**：未验证假设是用重读输入、判断账单与人工恢复共同反馈删减策略，而不只最大化删字符；三组同任务对照若不能保持质量并降低总负担，应推翻它。[Q04](../../plugins/sev7een7--dsh-sieve--packages-dsh-sieve/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/sev7een7--dsh-sieve--packages-dsh-sieve/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1344713683-root"></a>

## [dsh-skill-creator](../../plugins/988hj7tczd-oss--dsh-skill-creator/INSIGHT.md)

[![npm 30d 762](https://img.shields.io/static/v1?label=npm+30d&message=762&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-skill-creator) [![最新发布 2026-08-18](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-18&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-skill-creator)

> **用途**：把已有工作流固化为 DSH SKILL.md 并在会话中分发或使用。

> **亮点**：提供从工作流描述到 SKILL.md、校验、ZIP 分发和目录挂载的一站式入口；详见[Q01](../../plugins/988hj7tczd-oss--dsh-skill-creator/INSIGHT.md#research-q01)。

> **思考**：fromSession 只改变 sessionNote，不改变草稿；ZIP 对所有文件做 UTF-8 解码/重编码，二进制资源不保真。详见[Q02](../../plugins/988hj7tczd-oss--dsh-skill-creator/INSIGHT.md#research-q02)、[Q03](../../plugins/988hj7tczd-oss--dsh-skill-creator/INSIGHT.md#research-q03)。

> **建议**：让会话摘要显式进入 dry-run 审阅后再生成，并按原字节打包、校验哈希，可提高可信度；待验证。详见[Q02](../../plugins/988hj7tczd-oss--dsh-skill-creator/INSIGHT.md#research-q02)、[Q03](../../plugins/988hj7tczd-oss--dsh-skill-creator/INSIGHT.md#research-q03)。

[查看完整分析](../../plugins/988hj7tczd-oss--dsh-skill-creator/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1422359117-root"></a>

## [dsh-slipway](../../plugins/7gzgn--dsh-slipway/INSIGHT.md)

[![npm 30d 661](https://img.shields.io/static/v1?label=npm+30d&message=661&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-slipway) [![最新发布 2026-10-22](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-22&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-slipway)

> **用途**：面向反复发布 DSH 插件的个人维护者，串联本地预检、GitHub 上传、市场登记及选中文件回验。

> **亮点**：它把本地文件选择、预检、GitHub 上传、市场 PR 与哈希回验组织为可重复调用的阶段流程，相对零散 API 脚本提供统一交接记录；平台与哈希能力来自既有机制。该贡献限定编排便利，不能解释为原子发布或已证实节时，见 [Q01](../../plugins/7gzgn--dsh-slipway/INSIGHT.md#research-q01)。

> **思考**：所选文件的哈希相等不等于完整发布。dist 被无条件排除、常见 ./ exports 未核查、远端旧文件与同一提交未受回验约束；非预演报告还会在跳过回验或失败时追加回验完成尾句，必须读取真实阶段，见 [Q03](../../plugins/7gzgn--dsh-slipway/INSIGHT.md#research-q03)。

> **建议**：未来设计假设是将人工确认的完整清单固化为批次，再绑定单一目标提交和市场 PR 状态，生成可独立复核的发布证书。先用漏产物、中断和并发样本比较错误成功报告、恢复动作及总耗时；出现错误覆盖或恢复成本增加即削弱假设。此方向未验证，见 [Q05](../../plugins/7gzgn--dsh-slipway/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/7gzgn--dsh-slipway/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1412896722-root"></a>

## [dsh-snapshot-manager](../../plugins/985451842--dsh-snapshot-manager/INSIGHT.md)

[![npm 30d 1,642](https://img.shields.io/static/v1?label=npm+30d&message=1%2C642&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-snapshot-manager) [![最新发布 2026-11-03](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-03&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-snapshot-manager)

> **用途**：已有独立备份的 DSH 开发者可观察如何将工作区恢复与会话分支关联，见 [Q01](../../plugins/985451842--dsh-snapshot-manager/INSIGHT.md#research-q01)。

> **亮点**：[Q01](../../plugins/985451842--dsh-snapshot-manager/INSIGHT.md#research-q01) 与 [Q04](../../plugins/985451842--dsh-snapshot-manager/INSIGHT.md#research-q04) 将范围内文件恢复和会话 fork 放进同一预览流程，并以计划令牌与恢复点减轻部分误操作；不代表完整事务或备份。

> **思考**：[Q02](../../plugins/985451842--dsh-snapshot-manager/INSIGHT.md#research-q02) 异步采集可能混入轮次中的写入；[Q03](../../plugins/985451842--dsh-snapshot-manager/INSIGHT.md#research-q03) 的默认排除和全量删除，加上 [Q05](../../plugins/985451842--dsh-snapshot-manager/INSIGHT.md#research-q05) 运行态未知仍可能继续，使快照不能等同完整、隔离的备份。

> **建议**：[Q06](../../plugins/985451842--dsh-snapshot-manager/INSIGHT.md#research-q06) 假设将准确入队时间、未知项与运行状态做成明确门禁可降低误回滚；尚未实现或验证。

[查看完整分析](../../plugins/985451842--dsh-snapshot-manager/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1412897663-root"></a>

## [dsh-spring-admin-kit](../../plugins/aaalenwow--dsh-spring-admin-kit/INSIGHT.md)



> **用途**：特定Java后台栈开发者复用步骤与检查单，合格交付必须通过实际模板/数据库验收。

> **亮点**：把Excel三件套与模板冲突经验变成可发现技能，减少临时提示与拷贝遗漏；不是运行时代码生成服务。参见[Q01](../../plugins/aaalenwow--dsh-spring-admin-kit/INSIGHT.md#research-q01)。

> **思考**：导入示例catch异常返回字符串且插入不更新已有键map，事务注解不能保证整批回滚；提示式守卫也不强制拦截。参见[Q02](../../plugins/aaalenwow--dsh-spring-admin-kit/INSIGHT.md#research-q02)。

> **建议**：未验证假设为技能携带项目契约与故障验收样例，比较纯提示生成的部分提交/重复键/模板失败及复核负担。参见[Q03](../../plugins/aaalenwow--dsh-spring-admin-kit/INSIGHT.md#research-q03)。

[查看完整分析](../../plugins/aaalenwow--dsh-spring-admin-kit/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1346017360-root"></a>

## [dsh-ssh-logs](../../plugins/452926826--dsh-ssh-logs/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/452926826/dsh-ssh-logs)

> **用途**：面向需要在DSH会话里读取预先授权服务器日志的开发/运维人员。主机和日志根由人配置alias，模型只能列服务器、读文件头尾/范围或grep固定字符串，适合围绕request ID、时间附近异常取有限片段。它不是远程终端、日志采集平台或任意主机管理器。

> **亮点**：将固定主机/根别名、quote保护的读命令和有界输出接到MCP/DSH，减少人手复制日志，并不提供任意shell或新SSH协议。详见[Q02](../../plugins/452926826--dsh-ssh-logs/INSIGHT.md#research-q02)。

> **思考**：root只词法normalize，符号链接目标未核；child env不继承SSH_AUTH_SOCK，空grep退出1被当SSH失败。取消/远端后代停止未确认，未实际连接复现。详见[Q03](../../plugins/452926826--dsh-ssh-logs/INSIGHT.md#research-q03)、[Q05](../../plugins/452926826--dsh-ssh-logs/INSIGHT.md#research-q05)。

> **建议**：可探索远端规范路径/文件身份和empty/truncated/cancel状态收据，最小传递agent socket，比较目标/状态正确、清理与延迟；未实现。详见[Q06](../../plugins/452926826--dsh-ssh-logs/INSIGHT.md#research-q06)。

[查看完整分析](../../plugins/452926826--dsh-ssh-logs/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333152408-root"></a>

## [dsh-suite（目录与维护工具）](../../plugins/whyihaveyou--dsh-suite/INSIGHT.md)

[![GitHub ★ 64](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=64&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/whyihaveyou/dsh-suite)

> **用途**：寻找DSH扩展的用户可用统一目录筛候选，维护者可查看分层兼容线索，再逐项核查原仓库。[Q01](../../plugins/whyihaveyou--dsh-suite/INSIGHT.md#research-q01)

> **亮点**：把候选发现、分类、兼容检查和可读表格接在同一维护链，为人工筛选提供连续入口；增量是信息组织，不是插件功能验收。[Q01](../../plugins/whyihaveyou--dsh-suite/INSIGHT.md#research-q01)

> **思考**：统一ok/broken可混合静态、环境策略和组装检查，历史成功并集又不随失败退出；因此徽章可能被误读为当前版本功能通过。[Q03](../../plugins/whyihaveyou--dsh-suite/INSIGHT.md#research-q03)

> **建议**：利用已有分层报告给各项加精确版本与失效条件，可能减少把历史组装结果当当前功能结果的误读；同样本比较误读和维护负担，不能视为已实现。[Q04](../../plugins/whyihaveyou--dsh-suite/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/whyihaveyou--dsh-suite/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1332659211-root"></a>

## [dsh-super-injector](../../plugins/yjh051108--dsh-super-injector/INSIGHT.md)

[![GitHub ★ 167](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=167&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/yjh051108/dsh-super-injector)

> **用途**：频繁构建与验证本地 DSH 插件的开发者。

> **亮点**：[Q01](../../plugins/yjh051108--dsh-super-injector/INSIGHT.md#research-q01) 将本地开发构建产物接到运行时 loader。

> **思考**：[Q02](../../plugins/yjh051108--dsh-super-injector/INSIGHT.md#research-q02) Web 和模型工具入口的预检及串行边界有差异。

> **建议**：[Q04](../../plugins/yjh051108--dsh-super-injector/INSIGHT.md#research-q04) 共用预检和状态回执以减少边界差异。

[查看完整分析](../../plugins/yjh051108--dsh-super-injector/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1342065278-root"></a>

## [dsh-superpower](../../plugins/wenaixi--dsh-superpower/INSIGHT.md)

[![GitHub ★ 31](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=31&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Wenaixi/dsh-superpower) [![npm 30d 4,867](https://img.shields.io/static/v1?label=npm+30d&message=4%2C867&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@wenaixi/dsh-superpower) [![最新发布 2026-11-25](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-25&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@wenaixi/dsh-superpower)

> **用途**：团队希望在 DSH 保持重复工程任务的流程一致，并确认真正执行过验证。

> **亮点**：[Q01](../../plugins/wenaixi--dsh-superpower/INSIGHT.md#research-q01) 把可复用工程提示纳入宿主选择入口。[Q02](../../plugins/wenaixi--dsh-superpower/INSIGHT.md#research-q02) 在列表与读取阶段一致应用单技能开关。

> **思考**：[Q03](../../plugins/wenaixi--dsh-superpower/INSIGHT.md#research-q03) 规则仍是提示，不能保证审批或脱敏。提高优先级也可能覆盖团队已有同名规则。

> **建议**：[Q04](../../plugins/wenaixi--dsh-superpower/INSIGHT.md#research-q04) 以小修复比较未验证完成声明、词元和人工开销。

[查看完整分析](../../plugins/wenaixi--dsh-superpower/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1406156934-dsh-task-monitor"></a>

## [dsh-task-monitor](../../plugins/3450892121--dsh-task-monitor--dsh-task-monitor/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/3450892121/dsh-task-monitor)

> **用途**：适合同时查看工作区、Git 分支、任务、技能、MCP、产物与网页访问；只需 git status 时终端命令更透明。 详见[Q01](../../plugins/3450892121--dsh-task-monitor--dsh-task-monitor/INSIGHT.md#research-q01)。

> **亮点**：把研究/开发上下文与交付动作放到同一面板，减少窗口切换；差异点是可操作监控而非单纯只读仪表盘。 详见[Q03](../../plugins/3450892121--dsh-task-monitor--dsh-task-monitor/INSIGHT.md#research-q03)。

> **思考**：提交、推送、切分支和发布会改变仓库或远端；根 README 与组件安全说明对写动作边界表述不一致，不能按只读工具信任。 详见[Q04](../../plugins/3450892121--dsh-task-monitor--dsh-task-monitor/INSIGHT.md#research-q04)。

> **建议**：若所有写按钮先展示精确命令、目标 remote/ref 和差异摘要，并记录操作结果，面板才可能胜过终端而不牺牲可审计性。 详见[Q08](../../plugins/3450892121--dsh-task-monitor--dsh-task-monitor/INSIGHT.md#research-q08)。

[查看完整分析](../../plugins/3450892121--dsh-task-monitor--dsh-task-monitor/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333800488-root"></a>

## [dsh-taskswarm](../../plugins/february2015--dsh-taskswarm/INSIGHT.md)

[![GitHub ★ 3](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/february2015/dsh-taskswarm)

> **用途**：适合有Git仓库、能把目标拆成明确PROMPT/STATUS任务包、依赖与完成条件的多步骤代码工作。基线手工subagent+分支/worktree+PR/CI，由人跟踪交接；插件将任务外置、按波次启动lane、保检查点/状态/邮箱、串行集成到taskswarm/orch，用户再integrate到当前分支。单次咨询/高度耦合任务可能不值得这层管理。

> **亮点**：把TaskPlane式外置任务、wave/worktree/checkpoint与DSH内部agent/supervisor/恢复接线，支持代码现场持续推进；总管理负担减少仍是推断。详见[Q01](../../plugins/february2015--dsh-taskswarm/INSIGHT.md#research-q01)、[Q03](../../plugins/february2015--dsh-taskswarm/INSIGHT.md#research-q03)。

> **思考**：默认PASS/none与blocked可合并、首review缺.seq抛错、普通merge不统一check；worktree非权限沙箱且dashboard非显式loopback绑定，merged不能当accepted。详见[Q04](../../plugins/february2015--dsh-taskswarm/INSIGHT.md#research-q04)、[Q05](../../plugins/february2015--dsh-taskswarm/INSIGHT.md#research-q05)。

> **建议**：可探索任务/代码/策略/依赖产物绑定的接受收据与变化失效，对照简单严格CI/人工最终SHA验收；未实现。跨执行者任务包仅更远设想。详见[Q07](../../plugins/february2015--dsh-taskswarm/INSIGHT.md#research-q07)。

[查看完整分析](../../plugins/february2015--dsh-taskswarm/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334875164-root"></a>

## [dsh-thinking-effort](../../plugins/hytime--dsh-thinking-effort/INSIGHT.md)

[![GitHub ★ 57](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=57&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/hytime/dsh-thinking-effort) [![npm 30d 5,406](https://img.shields.io/static/v1?label=npm+30d&message=5%2C406&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@hytime/dsh-thinking-effort) [![最新发布 2026-11-02](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-02&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@hytime/dsh-thinking-effort)

> **用途**：自定义模型缺少原生档位声明时，管理映射和子Agent默认。见 [Q01](../../plugins/hytime--dsh-thinking-effort/INSIGHT.md#research-q01)。

> **亮点**：最小设置层写入、新旧宿主适配和子Agent档位控制减少配置工作；不改变推理算法或替代网关transport。见 [Q03](../../plugins/hytime--dsh-thinking-effort/INSIGHT.md#research-q03)。

> **思考**：配置/点击不是生效证明，失败可继续原选择；默认补档也不证明网关支持，卸载不撤销持久写入。见 [Q02](../../plugins/hytime--dsh-thinking-effort/INSIGHT.md#research-q02)、[Q03](../../plugins/hytime--dsh-thinking-effort/INSIGHT.md#research-q03)。

> **建议**：验证从用户选择到最终transport参数的回执能否减少错映射和继承误判；宿主已等效或无改善即推翻。见 [Q04](../../plugins/hytime--dsh-thinking-effort/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/hytime--dsh-thinking-effort/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1332692519-root"></a>

## [dsh-tianshu-tui](../../plugins/huiliyi37--dsh-tianshu-tui/INSIGHT.md)

[![GitHub ★ 297](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=297&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/huiliyi37/dsh-tianshu-tui) [![npm 30d 2,075](https://img.shields.io/static/v1?label=npm+30d&message=2%2C075&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@huiliyi37/dsh-tianshu-tui) [![最新发布 2026-10-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@huiliyi37/dsh-tianshu-tui)

> **用途**：[Q01](../../plugins/huiliyi37--dsh-tianshu-tui/INSIGHT.md#research-q01) 面向在终端反复输入、读工具、审批和切换会话的 DSH 开发者；验收以准确投递、状态一致及最终文件正确为准。

> **亮点**：[Q01](../../plugins/huiliyi37--dsh-tianshu-tui/INSIGHT.md#research-q01) 与 [Q02](../../plugins/huiliyi37--dsh-tianshu-tui/INSIGHT.md#research-q02) 支持把移植渲染核心、宿主输入、只读投影和生命周期整合为终端工作面。增量是 DSH 接缝与交互组织，模型执行和大部分工具归属宿主/依赖，不把主题数或移植算法当原创。

> **思考**：[Q03](../../plugins/huiliyi37--dsh-tianshu-tui/INSIGHT.md#research-q03) 表明整个 bundle 超出外观替换，审批白名单会直接放行，npm 启动更新会改 profile；skip 检查发生在 latest 获取之后，不能保证无查询。[Q02](../../plugins/huiliyi37--dsh-tianshu-tui/INSIGHT.md#research-q02) 的本地排队也不等于指令已持久投递。

> **建议**：[Q06](../../plugins/huiliyi37--dsh-tianshu-tui/INSIGHT.md#research-q06) 提出把当前工具/前缀授权和运行/安装版本合到可展开摘要，检验能否减少误放行或误判版本。现有模式、白名单读取和更新通知已存在，新增价值未验证。

[查看完整分析](../../plugins/huiliyi37--dsh-tianshu-tui/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335139860-root"></a>

## [dsh-token-billing](../../plugins/2006spy--dsh-token-billing/INSIGHT.md)

[![GitHub ★ 4](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=4&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/2006spy/dsh-token-billing)

> **用途**：面向DSH Web中混用不同provider/模型，希望在输入框附近看到本轮消耗、并汇总跨会话支出的个人用户。核心输入是会话事件与四档usage，插件输出费用行、统计、价目配置和CSV/JSON账本。它是消费可视化工具，不负责代扣费，也不验证业务任务产出。

> **亮点**：把估算到usage修正、provider价优先和事件时间政策接入会话投影，再提供步骤账本与导出，减少手工整理；不是正式账单或新tokenizer。详见[Q02](../../plugins/2006spy--dsh-token-billing/INSIGHT.md#research-q02)。

> **思考**：投影可撤销估算，但账本仅追加且同key不更新；宿主发布中间状态时退款可能留下持久条目。“节省”还涉及累计actual和跨币种口径，未运行复现。详见[Q03](../../plugins/2006spy--dsh-token-billing/INSIGHT.md#research-q03)。

> **建议**：可探索步骤revision与upsert/tombstone修订链、价版本和原币种收据，比较投影/总账差额、重放与体积；未实现。详见[Q06](../../plugins/2006spy--dsh-token-billing/INSIGHT.md#research-q06)。

[查看完整分析](../../plugins/2006spy--dsh-token-billing/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1327795364-packages-dsh-tool-csv"></a>

## [dsh-tool-csv](../../plugins/omdsh-dev--dsh-toolkit--packages-dsh-tool-csv/INSIGHT.md)

[![GitHub ★ 33](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=33&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/omdsh-dev/dsh-toolkit)

> **用途**：在会话临时查看小型公开 CSV 的开发者可核对字段、行数和指定列的匹配样本。

> **亮点**：[Q01](../../plugins/omdsh-dev--dsh-toolkit--packages-dsh-tool-csv/INSIGHT.md#research-q01) 的引号状态和列级匹配让会话直接复核带逗号、换行的字段。

> **思考**：[Q02](../../plugins/omdsh-dev--dsh-toolkit--packages-dsh-tool-csv/INSIGHT.md#research-q02) 发现 query 取首个同名列，parse 却由后值覆盖；limit 也不限制预解析成本。

> **建议**：[Q03](../../plugins/omdsh-dev--dsh-toolkit--packages-dsh-tool-csv/INSIGHT.md#research-q03) 提议回执显示列索引及截断，使用重名表头对照可否复原源列。

[查看完整分析](../../plugins/omdsh-dev--dsh-toolkit--packages-dsh-tool-csv/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1327795364-packages-dsh-tool-diff"></a>

## [dsh-tool-diff](../../plugins/omdsh-dev--dsh-toolkit--packages-dsh-tool-diff/INSIGHT.md)

[![GitHub ★ 33](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=33&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/omdsh-dev/dsh-toolkit)

> **用途**：开发者可在会话中复核两份小型公开配置或样例数据的差异。

> **亮点**：[Q01](../../plugins/omdsh-dev--dsh-toolkit--packages-dsh-tool-diff/INSIGHT.md#research-q01) 的路径级和键级回执让小型配置差异可在会话里复核，省去临时构造脚本。

> **思考**：[Q02](../../plugins/omdsh-dev--dsh-toolkit--packages-dsh-tool-diff/INSIGHT.md#research-q02) 的重复键和裁切可让返回只覆盖部分差异；截断的补丁明示不可应用。

> **建议**：[Q03](../../plugins/omdsh-dev--dsh-toolkit--packages-dsh-tool-diff/INSIGHT.md#research-q03) 提出逐载荷公布截断和剩余变化计数，用接近预算的样本检查误读。

[查看完整分析](../../plugins/omdsh-dev--dsh-toolkit--packages-dsh-tool-diff/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1327795364-packages-dsh-tool-encoding"></a>

## [dsh-tool-encoding](../../plugins/omdsh-dev--dsh-toolkit--packages-dsh-tool-encoding/INSIGHT.md)

[![GitHub ★ 33](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=33&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/omdsh-dev/dsh-toolkit)

> **用途**：需要反复检查公开 API 样本或构造 URL 参数片段的开发者，可以直接请求会话工具并复核转换结果。

> **亮点**：[Q01](../../plugins/omdsh-dev--dsh-toolkit--packages-dsh-tool-encoding/INSIGHT.md#research-q01) 将公开文本转换做成直接的会话工具，[Q02](../../plugins/omdsh-dev--dsh-toolkit--packages-dsh-tool-encoding/INSIGHT.md#research-q02) 的严格 Base64 门槛补足宽容解码可能忽略的字符与未用位错误。

> **思考**：[Q02](../../plugins/omdsh-dev--dsh-toolkit--packages-dsh-tool-encoding/INSIGHT.md#research-q02) 的 UTF-8 解码器可能丢弃前导 BOM。[Q03](../../plugins/omdsh-dev--dsh-toolkit--packages-dsh-tool-encoding/INSIGHT.md#research-q03) 的参数记录意味着把文本转成摘要也不会避免原文进入会话。

> **建议**：[Q03](../../plugins/omdsh-dev--dsh-toolkit--packages-dsh-tool-encoding/INSIGHT.md#research-q03) 提出在工具契约中显式公布 BOM 策略，用多种编解码往返样本检查用户能否选到与数据一致的动作。

[查看完整分析](../../plugins/omdsh-dev--dsh-toolkit--packages-dsh-tool-encoding/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1327795364-packages-dsh-tool-json"></a>

## [dsh-tool-json](../../plugins/omdsh-dev--dsh-toolkit--packages-dsh-tool-json/INSIGHT.md)

[![GitHub ★ 33](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=33&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/omdsh-dev/dsh-toolkit)

> **用途**：开发者可在会话里从公开 API 样本取明确的字段及保留 JSON 类型的值。

> **亮点**：[Q01](../../plugins/omdsh-dev--dsh-toolkit--packages-dsh-tool-json/INSIGHT.md#research-q01) 核实查询直接消耗结构化参数，减少每次为简单取值建立 shell 命令。

> **思考**：[Q02](../../plugins/omdsh-dev--dsh-toolkit--packages-dsh-tool-json/INSIGHT.md#research-q02) 的投影可能跳过元素并改变位置对应；输出上限在序列化后检查。

> **建议**：[Q03](../../plugins/omdsh-dev--dsh-toolkit--packages-dsh-tool-json/INSIGHT.md#research-q03) 提出可选的来源索引包装，以缺字段的对账样本检查可追溯性及输出代价。

[查看完整分析](../../plugins/omdsh-dev--dsh-toolkit--packages-dsh-tool-json/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1402589370-root"></a>

## [dsh-tool-todo-plus](../../plugins/shuxidemosheng--dsh-tool-todo-plus/INSIGHT.md)

[![GitHub ★ 105](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=105&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/shuxidemosheng/dsh-tool-todo-plus) [![npm 30d 1,503](https://img.shields.io/static/v1?label=npm+30d&message=1%2C503&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-tool-todo-plus) [![最新发布 2026-10-18](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-18&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-tool-todo-plus)

> **用途**：多步骤任务的用户可用完整清单与浮窗跟踪模型自报进度，不把它当结果验收。[Q01](../../plugins/shuxidemosheng--dsh-tool-todo-plus/INSIGHT.md#research-q01)

> **亮点**：把模型写入的完整清单和优先级持续展示，同时复用宿主日志；增量是可见性与交互，不是新的任务执行器。[Q01](../../plugins/shuxidemosheng--dsh-tool-todo-plus/INSIGHT.md#research-q01)

> **思考**：完成状态由模型直接声明，没有证据门禁；工具激活、浮窗可见和任务实际完成必须分开，2秒历史恢复启发式也可能误判。[Q02](../../plugins/shuxidemosheng--dsh-tool-todo-plus/INSIGHT.md#research-q02)

> **建议**：未验证假设是用明确恢复完成信号替代2秒窗口，减少历史误弹与即时写入漏弹；固定轨迹若错误不降或适配负担过大，就放弃。[Q03](../../plugins/shuxidemosheng--dsh-tool-todo-plus/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/shuxidemosheng--dsh-tool-todo-plus/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335559646-root"></a>

## [dsh-trellis](../../plugins/1264459640--dsh-trellis/INSIGHT.md)

[![GitHub ★ 11](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=11&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/1264459640/dsh-trellis) [![npm 30d 2,737](https://img.shields.io/static/v1?label=npm+30d&message=2%2C737&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@banana-peeljj12/dsh-trellis) [![最新发布 2026-11-03](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-03&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@banana-peeljj12/dsh-trellis)

> **用途**：跨会话推进功能、缺陷或重构的 DSH 开发者可保存阶段产物与执行步骤，并在会话中查看当前任务。

> **亮点**：[Q01](../../plugins/1264459640--dsh-trellis/INSIGHT.md#research-q01) 与 [Q02](../../plugins/1264459640--dsh-trellis/INSIGHT.md#research-q02) 显示阶段文件、步骤及会话指针连接每轮提示，减少用户手工将状态重新放入会话的接线；这属于已有工作流的宿主适配。

> **思考**：[Q03](../../plugins/1264459640--dsh-trellis/INSIGHT.md#research-q03) 的人工验证为工具输入字段，Git 超时等情况会放行；[Q04](../../plugins/1264459640--dsh-trellis/INSIGHT.md#research-q04) 仅过滤指定工具，保留 shell，因此这些约束不能代替独立审批或写权限控制。

> **建议**：[Q06](../../plugins/1264459640--dsh-trellis/INSIGHT.md#research-q06) 提出将独立验收收据绑定任务与代码提交并保留 Git 未知状态；这是未验证假设，需与现有 CI 及人工记录对照。

[查看完整分析](../../plugins/1264459640--dsh-trellis/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1339479954-root"></a>

## [dsh-ui-ux-pro-max](../../plugins/chenyiming-aaa--dsh-ui-ux-pro-max/INSIGHT.md)

[![GitHub ★ 32](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=32&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ChenYiming-aaa/dsh-ui-ux-pro-max) [![npm 30d 5,812](https://img.shields.io/static/v1?label=npm+30d&message=5%2C812&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ui-ux-pro-max) [![最新发布 2026-10-19](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-19&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ui-ux-pro-max)

> **用途**：适合已经在 DSH 中工作的产品设计师与前端开发者：新建页面时用自然语言查找产品类型、风格、配色、字体、布局与技术栈建议；已有页面时按文本描述检索 UX、移动端和 React 规则；缺少单项素材时定向搜索。交付是结构化建议与规则清单，不是修改后的界面、代码提交或真实 UX 评测。源码说明三个入口分别执行完整设计系统建议、文字目标审查和定点检索；README 将手动查设计资料与规则列为原有操作背景，但没有用户研究、任务频率或人工基线数据。因此重复需求合理但仍属适用场景推断。

> **亮点**：将固定的 UI/UX 知识快照集成为离线 DSH 插件，提供设计系统建议、文本规则审查与定点检索三条路径，并增加中文查询扩展与结构化输出。上游已包含数据、BM25 和设计系统方法；本项目可归属的增量主要是纯 JS 移植、CJK/中文适配、DSH 工具封装与文档化。它减少的是查找与组合入口，不是经验证的界面质量改善。见 [Q02](../../plugins/chenyiming-aaa--dsh-ui-ux-pro-max/INSIGHT.md#research-q02)、[Q03](../../plugins/chenyiming-aaa--dsh-ui-ux-pro-max/INSIGHT.md#research-q03)。

> **思考**：最关键的不确定点是文本命中能否代表具体产品/页面语境。工具不读取截图、DOM 或源码；短查询可能误判产品类别，平台不匹配的规则会折半排序但保留。因此返回的结构完整、规则数或相对 BM25 分数都不能证明结论适合当前界面。见 [Q04](../../plugins/chenyiming-aaa--dsh-ui-ux-pro-max/INSIGHT.md#research-q04)。

> **建议**：待验证假设：如果将文本检索结果绑定到页面/代码上下文、团队约束和可复核的交付清单，UI/UX 提示可能更少脱离实际产品，也可能减少遗漏基础约束的修改轮次。最小验证是在固定任务和宿主下对比当前文本检索流程与上下文绑定流程，盲评质量并记录无关建议、修改轮数与总成本；无提升或复核成本抵消收益即否定。当前实现本身不具备此上下文绑定能力。见 [Q07](../../plugins/chenyiming-aaa--dsh-ui-ux-pro-max/INSIGHT.md#research-q07)。

[查看完整分析](../../plugins/chenyiming-aaa--dsh-ui-ux-pro-max/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1338526178-packages-bundle-rollback"></a>

## [dsh-undo rollback bundle](../../plugins/23swccp--dsh-undo--packages-bundle-rollback/INSIGHT.md)

[![npm 30d 1,256](https://img.shields.io/static/v1?label=npm+30d&message=1%2C256&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-undo-plugin) [![最新发布 2026-08-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-undo-plugin)

> **用途**：在 DSH 网页端修改本地代码的用户，可用组合入口协调文件恢复、会话分叉与归档；共享写者和外部副作用须另行处理。

> **亮点**：[Q01](../../plugins/23swccp--dsh-undo--packages-bundle-rollback/INSIGHT.md#research-q01) 与 [Q02](../../plugins/23swccp--dsh-undo--packages-bundle-rollback/INSIGHT.md#research-q02) 显示，它把私有文件树、精确会话前缀和归档接成一个 DSH 安装入口，减少手工对齐责任。私有索引与恢复算法由内部包实现，组合配置本身不构成独立新算法。

> **思考**：[Q03](../../plugins/23swccp--dsh-undo--packages-bundle-rollback/INSIGHT.md#research-q03) 发现，文件恢复或补偿失败后仍可能写回 ready，而启动恢复不会重新核验该阶段。保护机制存在，但不能把可再次回退的状态名当无损恢复证明；目前应观察，并保留独立备份。

> **建议**：[Q05](../../plugins/23swccp--dsh-undo--packages-bundle-rollback/INSIGHT.md#research-q05) 提出把普通异常的补偿结果纳入现有三资源核对，未核清前保持恢复要求。它相对现有启动恢复增加运行时约束；能否减少错误继续写入，需同条件故障对照，尚未验证。

[查看完整分析](../../plugins/23swccp--dsh-undo--packages-bundle-rollback/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333816810-root"></a>

## [dsh-undo-savepoint](../../plugins/lire1131--dsh-undo-savepoint/INSIGHT.md)

[![GitHub ★ 194](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=194&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/lire1131/dsh-undo-savepoint) [![npm 30d 5,289](https://img.shields.io/static/v1?label=npm+30d&message=5%2C289&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-undo-savepoint) [![最新发布 2026-10-20](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-20&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-undo-savepoint)

> **用途**：频繁改DSH配置/插件的用户要从坏配置恢复，需字节/依赖/重启正确，不是任意项目工作树撤销。

> **亮点**：[Q01](../../plugins/lire1131--dsh-undo-savepoint/INSIGHT.md#research-q01)、[Q02](../../plugins/lire1131--dsh-undo-savepoint/INSIGHT.md#research-q02) 限定配置/插件捕获与pre恢复、敏感占位拒写/字节回读/结果报告改善人工备份接线，外部面和作者跨平台声明不当本轮验收。

> **思考**：[Q03](../../plugins/lire1131--dsh-undo-savepoint/INSIGHT.md#research-q03) 逐文件覆盖无整批补偿且快照非整树，missing/skipped仍ok；手写route仅Origin约束、全局准入未核，vault真实秘密副本不是脱敏即安全。

> **建议**：[Q04](../../plugins/lire1131--dsh-undo-savepoint/INSIGHT.md#research-q04) 未验证内容版本/持久阶段收据、partial语义与前置预检，参照已有pre/明细/回读，用故障并发矩阵比误认恢复和停机成本。

[查看完整分析](../../plugins/lire1131--dsh-undo-savepoint/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1433073159-root"></a>

## [dsh-unlag](../../plugins/regrevia--dsh-unlag/INSIGHT.md)

[![GitHub ★ 162](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=162&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/regrevia/dsh-unlag) [![npm 30d 34,182](https://img.shields.io/static/v1?label=npm+30d&message=34%2C182&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-unlag) [![最新发布 2026-12-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-unlag)

> **用途**：反复修改本地界面插件，需要观察运行版本并保留当前测试会话的 DSH 开发者。

> **亮点**：把宿主插件版本变化和页面重建都放到当前会话可观察的操作中，分别显示更新和留页结果。[Q01](../../plugins/regrevia--dsh-unlag/INSIGHT.md#research-q01) [Q02](../../plugins/regrevia--dsh-unlag/INSIGHT.md#research-q02)

> **思考**：页面是否可刷新与宿主重组是否成功有不同判据。被更新插件的自身任务和草稿需要单独验收。[Q02](../../plugins/regrevia--dsh-unlag/INSIGHT.md#research-q02) [Q03](../../plugins/regrevia--dsh-unlag/INSIGHT.md#research-q03)

> **建议**：分开记录宿主已加载版本与新页面版本，有望减少局部成功的误判。用同一测试更新对照按钮和应用重开。[Q04](../../plugins/regrevia--dsh-unlag/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/regrevia--dsh-unlag/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334836615-root"></a>

## [dsh-update-checker](../../plugins/airmetro--dsh-update-checker/INSIGHT.md)

[![GitHub ★ 19](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=19&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Airmetro/dsh-update-checker) [![npm 30d 7,106](https://img.shields.io/static/v1?label=npm+30d&message=7%2C106&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-update-checker) [![最新发布 2026-10-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-update-checker)

> **用途**：面向自行维护DSH Web部署/profile插件、希望少在命令行查版本/备份/更新/恢复的维护者。基线npm/pnpm或Git tag手工查询、备份、安装、声明同步与重启；插件在GUI合并主程序/第三方插件通知、更新与回退回执。客户端加载和定期检查本身会访问源，不能理解成纯离线只读。

> **亮点**：将多源版本/频道判断、staging/备份/锁目录原地同步、声明回执与平台更新委托整合到GUI，工程增量在维护编排而非新包管理算法。详见[Q03](../../plugins/airmetro--dsh-update-checker/INSIGHT.md#research-q03)。

> **思考**：writeGate拒绝返回err=json(...)而json无返回值，if(g.err)无法退出；多条写路由拒绝后仍可继续副作用，且全局ok可能包持久化失败/身份未知。未运行复现。详见[Q04](../../plugins/airmetro--dsh-update-checker/INSIGHT.md#research-q04)、[Q05](../../plugins/airmetro--dsh-update-checker/INSIGHT.md#research-q05)。

> **建议**：可探索显式拒绝判别与绑定计划、分阶段更新收据，以假副作用日志证伪拒绝后写入/部分成功混同，未实现。详见[Q07](../../plugins/airmetro--dsh-update-checker/INSIGHT.md#research-q07)。

[查看完整分析](../../plugins/airmetro--dsh-update-checker/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1425044910-root"></a>

## [dsh-vercel](../../plugins/adenxie--dsh-vercel/INSIGHT.md)

[![最新发布 2026-10-19](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-19&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@adenxie/dsh-vercel)

> **用途**：DSH用户管理Vercel项目/部署，希望少手工配置MCP。详见[Q01](../../plugins/adenxie--dsh-vercel/INSIGHT.md#research-q01)。

> **亮点**：把OAuth、Agent工具面预算与结果分页接合，减少整目录上下文和接线。详见[Q01](../../plugins/adenxie--dsh-vercel/INSIGHT.md#research-q01)。

> **思考**：单机全profile共享token，整份保存无CAS，clear未阻止已在途exchange后commit，投影可能截断单项。详见[Q04](../../plugins/adenxie--dsh-vercel/INSIGHT.md#research-q04)。

> **建议**：研究凭据epoch/CAS与profile分区、截断继续标识和远端写幂等回执，比较token复活/误重试。当前未验证。详见[Q06](../../plugins/adenxie--dsh-vercel/INSIGHT.md#research-q06)。

[查看完整分析](../../plugins/adenxie--dsh-vercel/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1336044501-packages-dsh-verify-isolated"></a>

## [dsh-verify-isolated](../../plugins/wingsky-1--dsh-plugin-hub--packages-dsh-verify-isolated/INSIGHT.md)

[![GitHub ★ 32](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=32&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/wingsky-1/dsh-plugin-hub) [![npm 30d 1,622](https://img.shields.io/static/v1?label=npm+30d&message=1%2C622&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@wingsky-1/dsh-verify-isolated) [![最新发布 2026-11-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@wingsky-1/dsh-verify-isolated)

> **用途**：面向修改 DSH 插件客户端 UI、响应式布局或宿主渲染的开发者。工具在临时 DSH_HOME、独立 profile/端口和可选独立浏览器中启动真实 DSH Web，提供截图/快照证据与结束 verdict；较单元测试多验证真实宿主渲染，较主 profile 操作降低污染风险。脚本只执行验证环境搭建，并不替代任务行为判定。

> **亮点**：在锚定宿主版本后，脚本统一准备临时 DSH_HOME、profile、回环端口和可选独立浏览器，并记录宿主启动与退出状态。真实页面截图和断言仍需操作者检查。[Q01](../../plugins/wingsky-1--dsh-plugin-hub--packages-dsh-verify-isolated/INSIGHT.md#research-q01) [Q02](../../plugins/wingsky-1--dsh-plugin-hub--packages-dsh-verify-isolated/INSIGHT.md#research-q02)

> **思考**：HTTP 小于 500 即可满足启动 readiness，401 仍须完成身份验证再判目标功能。探针跳过、审计告警和清理异常需要独立解读，退出码或 verdict 不能替代端口与文件回查。[Q02](../../plugins/wingsky-1--dsh-plugin-hub--packages-dsh-verify-isolated/INSIGHT.md#research-q02) [Q03](../../plugins/wingsky-1--dsh-plugin-hub--packages-dsh-verify-isolated/INSIGHT.md#research-q03)

> **建议**：固定环境加可回读的页面与清理证据，可能减少团队在重复 UI 回归中搭建环境及重跑的工时。用同一界面修改对照手搭临时 profile 与随包脚本，计准备耗时、目标控件断言、误把 401 当通过和环境残留。若证据仍不能复查或总工时不降，则继续人工搭建。[Q04](../../plugins/wingsky-1--dsh-plugin-hub--packages-dsh-verify-isolated/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/wingsky-1--dsh-plugin-hub--packages-dsh-verify-isolated/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1323590109-root"></a>

## [dsh-vision](../../plugins/william-jin-cmu--dsh-vision/INSIGHT.md)

[![GitHub ★ 30](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=30&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/william-jin-cmu/dsh-vision)

> **用途**：正在用只支持文本的 DSH Agent 排查公开截图的人，可以问某行报错并对照原图复核工具给出的文字。

> **亮点**：[Q01](../../plugins/william-jin-cmu--dsh-vision/INSIGHT.md#research-q01) 为文本 Agent 提供同任务的图片问答动作。它将问题与图像交给独立 VLM，省去用户手工搬运，仍由用户核对关键数字和文字。

> **思考**：[Q03](../../plugins/william-jin-cmu--dsh-vision/INSIGHT.md#research-q03) Host 按传入路径读取，工具没有独立工作区边界，URL 与 data URL 绕过本地大小门。使用自定义 VLM 地址时，环境 key 也可能被带上 [Q04](../../plugins/william-jin-cmu--dsh-vision/INSIGHT.md#research-q04)。

> **建议**：[Q06](../../plugins/william-jin-cmu--dsh-vision/INSIGHT.md#research-q06) 以授权附件句柄限制可读图像，并把专用密钥与出站端点绑定，可能保留公开截图问答且减少非预期请求。

[查看完整分析](../../plugins/william-jin-cmu--dsh-vision/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1423215529-root"></a>

## [dsh-which](../../plugins/11111353535--dsh-which/INSIGHT.md)



> **用途**：多版本工具链出现命令找错、版本不一致时，开发者可收集胜出路径和遮蔽原因；结果是诊断材料，不是自动修复。详见[Q01](../../plugins/11111353535--dsh-which/INSIGHT.md#research-q01)。

> **亮点**：把胜出文件、遮蔽项和PATH异常组织成同一结构化诊断流程，并以可注入文件系统支持固定反例核查；增量是取证接线和解释，不是新的shell解析规则。详见[Q03](../../plugins/11111353535--dsh-which/INSIGHT.md#research-q03)。

> **思考**：报告是否对应实际shell仍受建模边界限制，Windows解析默认cmd表而环境可显示PowerShell；版本旗标也不能保证候选程序无副作用。这些为静态核查所得，未做运行复现。详见[Q04](../../plugins/11111353535--dsh-which/INSIGHT.md#research-q04)。

> **建议**：可从shell种类的显式传递和模型边界标注入手，将文件候选与实际shell事实分层；先用固定反例对照，再决定是否增加受控适配，当前未验证。详见[Q08](../../plugins/11111353535--dsh-which/INSIGHT.md#research-q08)。

[查看完整分析](../../plugins/11111353535--dsh-which/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334909671-root"></a>

## [dsh-workbench-plugin](../../plugins/loadingvx--deepseek-harness-workbench-plugin/INSIGHT.md)

[![GitHub ★ 36](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=36&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/loadingvx/deepseek-harness-workbench-plugin) [![npm 30d 720](https://img.shields.io/static/v1?label=npm+30d&message=720&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-workbench-plugin) [![最新发布 2026-10-19](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-19&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-workbench-plugin)

> **用途**：在 DSH Web 与代理协作的开发者需要查看修改、处理本地代码和 Git。

> **亮点**：[Q01](../../plugins/loadingvx--deepseek-harness-workbench-plugin/INSIGHT.md#research-q01) 把 Web 会话与实际工作区和 Git 操作接起来。[Q03](../../plugins/loadingvx--deepseek-harness-workbench-plugin/INSIGHT.md#research-q03) 会话设置绑定到真实代理事件。

> **思考**：[Q02](../../plugins/loadingvx--deepseek-harness-workbench-plugin/INSIGHT.md#research-q02) 通用 Host 路由和已认证文件传输的身份检查有区别，PTY 还会继承环境。[Q03](../../plugins/loadingvx--deepseek-harness-workbench-plugin/INSIGHT.md#research-q03) 控制面会修改提示词，浏览代理发起 Host 网络请求。

> **建议**：[Q04](../../plugins/loadingvx--deepseek-harness-workbench-plugin/INSIGHT.md#research-q04) 以连接身份绑定工作区与会话，对浏览代理另设目标约束，用拒绝率和正常任务开销验证。

[查看完整分析](../../plugins/loadingvx--deepseek-harness-workbench-plugin/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1344715132-root"></a>

## [dsh-workflow-templates](../../plugins/988hj7tczd-oss--dsh-workflow-templates/INSIGHT.md)

[![npm 30d 385](https://img.shields.io/static/v1?label=npm+30d&message=385&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-workflow-templates) [![最新发布 2026-08-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-workflow-templates)

> **用途**：用户明确需要 DSH workflow 大规模多 Agent 编排时，从常见任务模板起步。

> **亮点**：提供可检索的编排脚本起点和轻量格式诊断，减少空白起草。详见[Q01](../../plugins/988hj7tczd-oss--dsh-workflow-templates/INSIGHT.md#research-q01)。

> **思考**：invalid 模板仍可 run，缺参仅文字提醒；部分模板返回与描述不符，不能把格式校验当业务验收。详见[Q02](../../plugins/988hj7tczd-oss--dsh-workflow-templates/INSIGHT.md#research-q02)、[Q03](../../plugins/988hj7tczd-oss--dsh-workflow-templates/INSIGHT.md#research-q03)。

> **建议**：默认拒绝已知invalid/缺参并补业务输入输出契约，反证条件与维护代价见[Q05](../../plugins/988hj7tczd-oss--dsh-workflow-templates/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/988hj7tczd-oss--dsh-workflow-templates/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-841979943-root"></a>

## [dsh-wrapup-guard](../../plugins/566001--dsh-wrapup-guard/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/566001/dsh-wrapup-guard) [![npm 30d 74](https://img.shields.io/static/v1?label=npm+30d&message=74&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-wrapup-guard) [![最新发布 2026-10-15](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-15&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-wrapup-guard)

> **用途**：DSH 开发任务交付前的测试、审查、构建和一致性核对。

> **亮点**：把收尾过程显式化为检查工具、轮次状态和通知，降低遗漏提醒成本，但保证依赖如实调用/上报。详见[Q01](../../plugins/566001--dsh-wrapup-guard/INSIGHT.md#research-q01)、[Q02](../../plugins/566001--dsh-wrapup-guard/INSIGHT.md#research-q02)。

> **思考**：check 未与 report 门槛绑定，缺人工 checks 只是提醒，三次空 problems 可绕开所谓全面检查；状态落盘失败也被吞掉。详见[Q03](../../plugins/566001--dsh-wrapup-guard/INSIGHT.md#research-q03)。

> **建议**：同轮证据绑定、失败阻断和按会话隔离通知，若在漏查/失败/多会话测试中降低误放行且耗时可接受，再考虑作为质量门；本版未实现。详见[Q04](../../plugins/566001--dsh-wrapup-guard/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/566001--dsh-wrapup-guard/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1350379388-root"></a>

## [dsh-wsl-browser](../../plugins/173787247--dsh-wsl-browser/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-browser)

> **用途**：WSL开发者需在Windows浏览器看本地服务/文档，正确页面实际可见才是结果。

> **亮点**：[Q01](../../plugins/173787247--dsh-wsl-browser/INSIGHT.md#research-q01)、[Q02](../../plugins/173787247--dsh-wsl-browser/INSIGHT.md#research-q02) 模型可调用跨系统URL桥与协议限制，局部减少交接步骤；浏览器/服务可达来自外部环境。

> **思考**：[Q03](../../plugins/173787247--dsh-wsl-browser/INSIGHT.md#research-q03) opened只进程级；localhost建议硬编码http且未验证首IP，不等端口修复，href/参数可能含敏感信息而未脱敏。

> **建议**：[Q04](../../plugins/173787247--dsh-wsl-browser/INSIGHT.md#research-q04) 未验证方向为requested与Windows侧可达分离、保留scheme的建议；探测位置/隐私成本须明确，不能把预检当内容正确。

[查看完整分析](../../plugins/173787247--dsh-wsl-browser/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1350379113-root"></a>

## [dsh-wsl-cred](../../plugins/173787247--dsh-wsl-cred/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-cred)

> **用途**：WSL用户配置Git HTTPS/SSH或排错时需要辨认helper与origin，报告准确归属不等认证已通过。

> **亮点**：[Q01](../../plugins/173787247--dsh-wsl-cred/INSIGHT.md#research-q01)、[Q02](../../plugins/173787247--dsh-wsl-cred/INSIGHT.md#research-q02) 两命令和路径线索加协议建议合成模型可读报告，remote仅host回传、固定execFile可借鉴；价值限配置提示而非登录成功。

> **思考**：[Q03](../../plugins/173787247--dsh-wsl-cred/INSIGHT.md#research-q03) 内联helper可能带敏感片段却原样进入helper/advice/render，绝对不回秘密主张不成立；[Q02](../../plugins/173787247--dsh-wsl-cred/INSIGHT.md#research-q02) 错误当未配置、宿主cwd非会话仓库使诊断可误归属。

> **建议**：[Q04](../../plugins/173787247--dsh-wsl-cred/INSIGHT.md#research-q04) 未验证方向是明确目标并只回类型/状态，区分执行失败与未配置，以假内联helper等夹具比较最终输出和诊断，不重复计已有remote最小化。

[查看完整分析](../../plugins/173787247--dsh-wsl-cred/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1350379001-root"></a>

## [dsh-wsl-distro](../../plugins/173787247--dsh-wsl-distro/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-distro)

> **用途**：需要在 WSL 内辨认当前和 Windows 默认发行版的 DSH 用户。

> **亮点**：[Q02](../../plugins/173787247--dsh-wsl-distro/INSIGHT.md#research-q02) 把多来源身份和路径提醒汇集到工具结果。

> **思考**：[Q03](../../plugins/173787247--dsh-wsl-distro/INSIGHT.md#research-q03) 部分行可静默略过，工具层超时未传入内部固定子进程超时。

> **建议**：[Q05](../../plugins/173787247--dsh-wsl-distro/INSIGHT.md#research-q05) 对照已有 raw 与差异提示，验证未解析行提示能否减少误选。

[查看完整分析](../../plugins/173787247--dsh-wsl-distro/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1351854301-root"></a>

## [dsh-wsl-docker](../../plugins/173787247--dsh-wsl-docker/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-docker)

> **用途**：Docker Desktop/WSL/推理容器混淆时初筛，真实daemon/端点/GPU与模型就绪另核。

> **亮点**：[Q01](../../plugins/173787247--dsh-wsl-docker/INSIGHT.md#research-q01)、[Q02](../../plugins/173787247--dsh-wsl-docker/INSIGHT.md#research-q02) 聚合daemon与容器线索、focus和可注入run/fetch减少接线，非新探测算法，关键布尔仍需修正。

> **思考**：[Q03](../../plugins/173787247--dsh-wsl-docker/INSIGHT.md#research-q03) 404/401也health ok遮专门404提示，空DeviceRequests可判GPU，仅expose可判publish，远程daemon与固定localhost错配；[Q02](../../plugins/173787247--dsh-wsl-docker/INSIGHT.md#research-q02)吞错/无总取消。

> **建议**：[Q04](../../plugins/173787247--dsh-wsl-docker/INSIGHT.md#research-q04) 待验证结构解析endpoint/映射/设备与分层收据/总deadline，反例仍绿灯即否定，生成测试不自动运行。

[查看完整分析](../../plugins/173787247--dsh-wsl-docker/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1351854402-root"></a>

## [dsh-wsl-encoding](../../plugins/173787247--dsh-wsl-encoding/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-encoding)

> **用途**：WSL调Windows中文路径乱码或脚本CRLF故障，以实际命令/编码端与样本观测为准。

> **亮点**：[Q01](../../plugins/173787247--dsh-wsl-encoding/INSIGHT.md#research-q01)、[Q02](../../plugins/173787247--dsh-wsl-encoding/INSIGHT.md#research-q02) 一工具汇合三端编码线索/换行样本，固定参数和纯core分层减少接线，不新增编码算法。

> **思考**：[Q03](../../plugins/173787247--dsh-wsl-encoding/INSIGHT.md#research-q03) 采样先整读、任意大路径无读限，失败false可让ok真；OR能力与前段无CRLF非全链通过，不能仅看主布尔。

> **建议**：[Q04](../../plugins/173787247--dsh-wsl-encoding/INSIGHT.md#research-q04) 未验证分端观测/error、fd有界样本覆盖和统一deadline，以冲突/不可读/后段CRLF/取消测假绿灯与总代价。

[查看完整分析](../../plugins/173787247--dsh-wsl-encoding/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1338530482-root"></a>

## [dsh-wsl-env](../../plugins/173787247--dsh-wsl-env/INSIGHT.md)

[![GitHub ★ 3](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-env)

> **用途**：浏览器在Windows、工具在WSL的DSH用户，可在新会话获得本地发行版和路径背景。

> **亮点**：[Q01](../../plugins/173787247--dsh-wsl-env/INSIGHT.md#research-q01) 支持自动填充局部环境事实并整合重复说明，降低每个会话手工组织背景的动作；这是提示集成，不是路径转换或安全隔离。

> **思考**：[Q02](../../plugins/173787247--dsh-wsl-env/INSIGHT.md#research-q02) 中always仍写WSL肯定句、路径固定/mnt/c且建议未探测的套件工具，可能让建议被误认成事实；自然语言不能约束真实工具参数。

> **建议**：[Q04](../../plugins/173787247--dsh-wsl-env/INSIGHT.md#research-q04) 提议分开已读事实与可选建议，并只在有挂载/工具依据时展示具体引导；若任务误导不降或额外成本抵消收益，则否定，尚未验证。

[查看完整分析](../../plugins/173787247--dsh-wsl-env/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1351853956-root"></a>

## [dsh-wsl-expose](../../plugins/173787247--dsh-wsl-expose/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-expose)

> **用途**：需从 LAN 访问 WSL 开发服务的用户；基线是手动检查网络并配置 Windows 规则。[Q01](../../plugins/173787247--dsh-wsl-expose/INSIGHT.md#research-q01)

> **亮点**：把网络模式探测、命令建议和端口映射封装为 DSH 工具。[Q01](../../plugins/173787247--dsh-wsl-expose/INSIGHT.md#research-q01) [Q02](../../plugins/173787247--dsh-wsl-expose/INSIGHT.md#research-q02)

> **思考**：当前执行路径未检查文档所称 allowApply 或白名单，默认监听 0.0.0.0；删除未核对规则归属。[Q03](../../plugins/173787247--dsh-wsl-expose/INSIGHT.md#research-q03) [Q04](../../plugins/173787247--dsh-wsl-expose/INSIGHT.md#research-q04)

> **建议**：未验证假设：实际执行前强制 opt-in、白名单与前后快照可降低误暴露或误删；需对照现有 advise 与输入检查。[Q05](../../plugins/173787247--dsh-wsl-expose/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/173787247--dsh-wsl-expose/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1381833309-root"></a>

## [dsh-wsl-git](../../plugins/173787247--dsh-wsl-git/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-git)

> **用途**：维护者接手工作区时需要快速判断分支和变更规模。

> **亮点**：[Q01](../../plugins/173787247--dsh-wsl-git/INSIGHT.md#research-q01) 从会话直接取有限状态摘要，帮助选择随后要读的变更。

> **思考**：[Q02](../../plugins/173787247--dsh-wsl-git/INSIGHT.md#research-q02) 输入路径检查未绑定实际仓库顶层，多次状态读取可能不一致。

> **建议**：[Q03](../../plugins/173787247--dsh-wsl-git/INSIGHT.md#research-q03) 复核并显示 Git 顶层并统一状态输入，比较对错仓库和错误计数判断。

[查看完整分析](../../plugins/173787247--dsh-wsl-git/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1350544211-root"></a>

## [dsh-wsl-github](../../plugins/173787247--dsh-wsl-github/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-github)

> **用途**：DSH开发Agent只读查看明确GitHub仓库PR/Actions状态，需核目标ref和权限，不替代PR合并检查。

> **亮点**：[Q01](../../plugins/173787247--dsh-wsl-github/INSIGHT.md#research-q01)、[Q02](../../plugins/173787247--dsh-wsl-github/INSIGHT.md#research-q02) App最小字段提示/只读状态工具与API/push分工明确，正常路径不返回PEM/token；认证协议属于GitHub。

> **思考**：[Q03](../../plugins/173787247--dsh-wsl-github/INSIGHT.md#research-q03) 单槽token不比owner/安装/凭据版本，未匹配可取首安装；子查询失败仍ok/none，latest run也非目标PR检查全貌。

> **建议**：[Q04](../../plugins/173787247--dsh-wsl-github/INSIGHT.md#research-q04) 待验证是按安装/凭据版本缓存、owner不匹配拒绝与逐子状态/head绑定，对照已有note/error降低错误复用和误CI判断。

[查看完整分析](../../plugins/173787247--dsh-wsl-github/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1381859919-root"></a>

## [dsh-wsl-glab](../../plugins/173787247--dsh-wsl-glab/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-glab)

> **用途**：项目成员需要从交付会话快速定位待处理 MR、issue 和 CI 线索。

> **亮点**：[Q01](../../plugins/173787247--dsh-wsl-glab/INSIGHT.md#research-q01) 在会话内取得项目条目和流水线线索，便于跟进原件。

> **思考**：[Q02](../../plugins/173787247--dsh-wsl-glab/INSIGHT.md#research-q02) 项目范围沿用宿主认证，issue 文本会将部分解析失败呈现为空，CI 状态需看实际退出和结果。

> **建议**：[Q03](../../plugins/173787247--dsh-wsl-glab/INSIGHT.md#research-q03) 显示查询目标和格式状态，比较是否减少空列表与流水线结果误判。

[查看完整分析](../../plugins/173787247--dsh-wsl-glab/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1351854010-root"></a>

## [dsh-wsl-hostsvc](../../plugins/173787247--dsh-wsl-hostsvc/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-hostsvc)

> **用途**：开发者排WSL到Windows本地模型连接/容量问题，需分TCP/API/生成，不把诊断草稿当已修复。

> **亮点**：[Q01](../../plugins/173787247--dsh-wsl-hostsvc/INSIGHT.md#research-q01)、[Q02](../../plugins/173787247--dsh-wsl-hostsvc/INSIGHT.md#research-q02) 将host发现、常用端口、模型API/容量与草稿汇成工具，HTTP层失败可见；模型/网络能力归环境，不算新诊断算法。

> **思考**：[Q03](../../plugins/173787247--dsh-wsl-hostsvc/INSIGHT.md#research-q03) 主ok/URL/模板仍可TCP触发，apiReady非生成；元数据回退/固定模板非真实runner容量，顺序探测缺总deadline/取消，自定义host非仅Windows。

> **建议**：[Q04](../../plugins/173787247--dsh-wsl-hostsvc/INSIGHT.md#research-q04) 未验证分层收据与统一预算/取消，以每层实证限制建议强度，授权生成有新增资源负担，不能把已有apiReady重复算增量。

[查看完整分析](../../plugins/173787247--dsh-wsl-hostsvc/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1381389698-root"></a>

## [dsh-wsl-jev](../../plugins/173787247--dsh-wsl-jev/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-jev)

> **用途**：用预设判据核对主张、回答标签或从若干候选中选一项。

> **亮点**：给 DSH 一组固定类型的判断入口，调用方可直接复核标签和候选，不必从散文抽取。[Q01](../../plugins/173787247--dsh-wsl-jev/INSIGHT.md#research-q01) [Q02](../../plugins/173787247--dsh-wsl-jev/INSIGHT.md#research-q02)

> **思考**：脱敏只识别有限键名和形状，证据可能重复出现在未限长的题目中，不能据此传敏感内容。[Q03](../../plugins/173787247--dsh-wsl-jev/INSIGHT.md#research-q03)

> **建议**：用证据引用与响应校验减少外发，在人工标签集上测误判、外发字符和复核时长。尚未验证。[Q04](../../plugins/173787247--dsh-wsl-jev/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/173787247--dsh-wsl-jev/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1350378498-root"></a>

## [dsh-wsl-launch](../../plugins/173787247--dsh-wsl-launch/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-launch)

> **用途**：使用 WSL DSH 并需启动 Windows 应用的用户；基线为手工在 Windows 启动。[Q01](../../plugins/173787247--dsh-wsl-launch/INSIGHT.md#research-q01)

> **亮点**：将受名称规则约束的 Windows 应用启动接入 DSH 工具。[Q01](../../plugins/173787247--dsh-wsl-launch/INSIGHT.md#research-q01)

> **思考**：名称匹配不验证程序身份；参数不受限且成功输出包含参数。[Q03](../../plugins/173787247--dsh-wsl-launch/INSIGHT.md#research-q03)

> **建议**：未验证假设：绝对路径身份核验与脱敏预览可减少同名程序与敏感参数风险，须对照现有规则。[Q05](../../plugins/173787247--dsh-wsl-launch/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/173787247--dsh-wsl-launch/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1350378631-root"></a>

## [dsh-wsl-path](../../plugins/173787247--dsh-wsl-path/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-path)

> **用途**：需要在 WSL 与 Windows 之间交接路径的 DSH 用户。

> **亮点**：[Q02](../../plugins/173787247--dsh-wsl-path/INSIGHT.md#research-q02) 将常见驱动器及 WSL UNC 文本转换与说明接入 DSH 工具。

> **思考**：[Q03](../../plugins/173787247--dsh-wsl-path/INSIGHT.md#research-q03) 工具保留原 UNC 的 input，但未单列解析出的发行版，也不验证 output 是否与当前发行版中的文件相同。

> **建议**：[Q05](../../plugins/173787247--dsh-wsl-path/INSIGHT.md#research-q05) 对照已有原 UNC input、标签和 advice，验证单列发行版及差异提示能否减少错误目标。

[查看完整分析](../../plugins/173787247--dsh-wsl-path/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1351853863-root"></a>

## [dsh-wsl-picker](../../plugins/173787247--dsh-wsl-picker/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-picker)

> **用途**：WSL用户定位/筛选目录再选择工作区，非图形文件选择和登记服务，路径元数据进入模型需授权。

> **亮点**：[Q01](../../plugins/173787247--dsh-wsl-picker/INSIGHT.md#research-q01)、[Q02](../../plugins/173787247--dsh-wsl-picker/INSIGHT.md#research-q02) 将根/盘符/IM快捷入口、过滤与截断结构交给Agent，减少人工拼目录结果；不混入工作区登记或Windows对话框。

> **思考**：[Q03](../../plugins/173787247--dsh-wsl-picker/INSIGHT.md#research-q03) 无允许根/realpath隔离可列进程可读目录并跟软链接，名称外发有隐私；先全量同步读排序，15秒timeout与200返回项不保证限时/限工作量。

> **建议**：[Q04](../../plugins/173787247--dsh-wsl-picker/INSIGHT.md#research-q04) 待验证允许根/敏感元数据与异步限时分页，对照已有filter/truncated和宿主策略测越界/完整性/负担，未实现不计贡献。

[查看完整分析](../../plugins/173787247--dsh-wsl-picker/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1381861315-root"></a>

## [dsh-wsl-pkg](../../plugins/173787247--dsh-wsl-pkg/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-pkg)

> **用途**：维护者快速定位项目依赖或环境异常。

> **亮点**：[Q01](../../plugins/173787247--dsh-wsl-pkg/INSIGHT.md#research-q01) 在同一会话取得三类依赖线索，方便决定接下来读哪些原件。

> **思考**：[Q02](../../plugins/173787247--dsh-wsl-pkg/INSIGHT.md#research-q02) npm 错误与摘要切片可能没有清楚标记，pip 口径也不同。

> **建议**：[Q03](../../plugins/173787247--dsh-wsl-pkg/INSIGHT.md#research-q03) 独立标记失败及两种截断，测完整性误读。

[查看完整分析](../../plugins/173787247--dsh-wsl-pkg/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1350378913-root"></a>

## [dsh-wsl-port](../../plugins/173787247--dsh-wsl-port/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-port)

> **用途**：Windows 无法访问 WSL 服务时需要初步诊断的用户；基线为手工查询本地网络。[Q01](../../plugins/173787247--dsh-wsl-port/INSIGHT.md#research-q01)

> **亮点**：将本地监听线索和 DSH relay 操作建议集中到工具。[Q01](../../plugins/173787247--dsh-wsl-port/INSIGHT.md#research-q01)

> **思考**：WSL 本地 ss 匹配不证明 Windows relay、HTTP 或 token 登录成功。[Q03](../../plugins/173787247--dsh-wsl-port/INSIGHT.md#research-q03)

> **建议**：未验证假设：经用户同意分层检查 WSL 与 Windows relay，可补充现有本地 ss 和健康脚本建议。[Q05](../../plugins/173787247--dsh-wsl-port/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/173787247--dsh-wsl-port/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1381725987-root"></a>

## [dsh-wsl-search](../../plugins/173787247--dsh-wsl-search/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-search)

> **用途**：在固定项目根目录内从文件名、文本或结构模式定位源码。

> **亮点**：让代理在同一会话中按任务选择文本、文件或结构搜索，返回可定位线索。[Q01](../../plugins/173787247--dsh-wsl-search/INSIGHT.md#research-q01) [Q02](../../plugins/173787247--dsh-wsl-search/INSIGHT.md#research-q02)

> **思考**：允许根约束的是查询起点，默认含整个 HOME；返回计数也不能解释是否已截断。[Q02](../../plugins/173787247--dsh-wsl-search/INSIGHT.md#research-q02) [Q03](../../plugins/173787247--dsh-wsl-search/INSIGHT.md#research-q03)

> **建议**：显式暴露截断与计数口径，测可复核任务的误归纳和补查率。尚未验证。[Q04](../../plugins/173787247--dsh-wsl-search/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/173787247--dsh-wsl-search/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1351854356-root"></a>

## [dsh-wsl-ssh-agent](../../plugins/173787247--dsh-wsl-ssh-agent/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-ssh-agent)

> **用途**：WSL Git SSH排障的个人用户需分socket/可通信/身份/目标授权，报告不是认证完成。

> **亮点**：[Q01](../../plugins/173787247--dsh-wsl-ssh-agent/INSIGHT.md#research-q01)、[Q02](../../plugins/173787247--dsh-wsl-ssh-agent/INSIGHT.md#research-q02) 元数据减量诊断与SSH/HTTPS分工，成功不返key全文/指纹注释，不启动桥或读私钥内容。

> **思考**：[Q03](../../plugins/173787247--dsh-wsl-ssh-agent/INSIGHT.md#research-q03) sockAlive只是exists、私钥只是名字；查询失败归0并在文本漏detail，ok不等目标授权，配置/取消未接内部命令。

> **建议**：[Q04](../../plugins/173787247--dsh-wsl-ssh-agent/INSIGHT.md#research-q04) 未验证socket/查询退出/身份/时点分层与统一预算，最小化输出下比较误建议/披露/等待，非新私钥读取。

[查看完整分析](../../plugins/173787247--dsh-wsl-ssh-agent/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1381832935-root"></a>

## [dsh-wsl-struct](../../plugins/173787247--dsh-wsl-struct/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-struct)

> **用途**：开发者从模型会话查看 JSON、YAML 和数据库样例。

> **亮点**：[Q01](../../plugins/173787247--dsh-wsl-struct/INSIGHT.md#research-q01) 把三类文件查询接到模型工具，适合只取几个字段而非读入整文件。

> **思考**：[Q02](../../plugins/173787247--dsh-wsl-struct/INSIGHT.md#research-q02) 主文件路径检查与表达式进程隔离是两层边界，实际 CLI 权限仍需核对。

> **建议**：[Q04](../../plugins/173787247--dsh-wsl-struct/INSIGHT.md#research-q04) 用受控文件集合运行表达式，比较根外可读性和合法查询回归。

[查看完整分析](../../plugins/173787247--dsh-wsl-struct/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1381833652-root"></a>

## [dsh-wsl-tmux](../../plugins/173787247--dsh-wsl-tmux/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-tmux)

> **用途**：维护者要从当前会话查明后台任务是否报错。

> **亮点**：[Q01](../../plugins/173787247--dsh-wsl-tmux/INSIGHT.md#research-q01) 把会话枚举和输出快照接到 DSH，可快速查一段运行线索。

> **思考**：[Q02](../../plugins/173787247--dsh-wsl-tmux/INSIGHT.md#research-q02) 当前只接受会话目标，读到哪个 pane 取决于 tmux，退出码 1 还可能表现成空列表。

> **建议**：[Q03](../../plugins/173787247--dsh-wsl-tmux/INSIGHT.md#research-q03) 按精确 pane ID 捕获并回显，对照是否减少多 pane 误选。

[查看完整分析](../../plugins/173787247--dsh-wsl-tmux/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1391141792-root"></a>

## [dsh-wsl-uia](../../plugins/173787247--dsh-wsl-uia/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-uia)

> **用途**：测试者需要查看 Windows 控件的身份、能力和结构线索。

> **亮点**：[Q01](../../plugins/173787247--dsh-wsl-uia/INSIGHT.md#research-q01) 在会话内提供语义控件与父级路径线索。

> **思考**：[Q02](../../plugins/173787247--dsh-wsl-uia/INSIGHT.md#research-q02) 句柄只属于观测结果，结果上限和等待预算也不能保证遍历完整或严格时限。

> **建议**：[Q03](../../plugins/173787247--dsh-wsl-uia/INSIGHT.md#research-q03) 回显遍历停止原因并传播剩余时间，比较漏检误读。

[查看完整分析](../../plugins/173787247--dsh-wsl-uia/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1391143632-root"></a>

## [dsh-wsl-winctl](../../plugins/173787247--dsh-wsl-winctl/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-winctl)

> **用途**：桌面测试者需要安排测试窗口布局并检查结果。

> **亮点**：[Q01](../../plugins/173787247--dsh-wsl-winctl/INSIGHT.md#research-q01) 将窗口枚举及布局动作接到 WSL 会话。

> **思考**：[Q02](../../plugins/173787247--dsh-wsl-winctl/INSIGHT.md#research-q02) 缺省目标可能选到第一扇窗口，成功响应不证明 Win32 动作完成。

> **建议**：[Q03](../../plugins/173787247--dsh-wsl-winctl/INSIGHT.md#research-q03) 强制唯一目标并验证新状态，比较误操作。

[查看完整分析](../../plugins/173787247--dsh-wsl-winctl/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1391142149-root"></a>

## [dsh-wsl-wininput](../../plugins/173787247--dsh-wsl-wininput/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-wininput)

> **用途**：开发者调试可弃用 Windows 桌面流程。

> **亮点**：[Q01](../../plugins/173787247--dsh-wsl-wininput/INSIGHT.md#research-q01) 将语义调用与桌面输入接入 WSL 会话。

> **思考**：[Q02](../../plugins/173787247--dsh-wsl-wininput/INSIGHT.md#research-q02) 实际按名称找控件，键盘和坐标路径没有验证实际输入目标。

> **建议**：[Q03](../../plugins/173787247--dsh-wsl-wininput/INSIGHT.md#research-q03) 绑定窗口并复核焦点及坐标，比较误输入。

[查看完整分析](../../plugins/173787247--dsh-wsl-wininput/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1391140767-root"></a>

## [dsh-wsl-winshot](../../plugins/173787247--dsh-wsl-winshot/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-winshot)

> **用途**：桌面流程排查需要将指定窗口画面保存到 WSL。

> **亮点**：[Q01](../../plugins/173787247--dsh-wsl-winshot/INSIGHT.md#research-q01) 将目标选择、元素裁剪和 PNG 落盘串成一个会话工具。

> **思考**：[Q02](../../plugins/173787247--dsh-wsl-winshot/INSIGHT.md#research-q02) 矩形抓取读取实际屏幕，可能包含遮挡内容，也会恢复最小化窗口并写文件。

> **建议**：[Q03](../../plugins/173787247--dsh-wsl-winshot/INSIGHT.md#research-q03) 在抓取前复核身份与遮挡，比较错捕和额外延迟。

[查看完整分析](../../plugins/173787247--dsh-wsl-winshot/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334205011-root"></a>

## [dsh-wsl-workspace](../../plugins/dsh-wsl-workspace-maintainers--dsh-wsl-workspace/INSIGHT.md)

[![GitHub ★ 104](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=104&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/dsh-wsl-workspace-maintainers/dsh-wsl-workspace) [![npm 30d 2,542](https://img.shields.io/static/v1?label=npm+30d&message=2%2C542&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-wsl-workspace) [![最新发布 2026-10-31](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-31&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-wsl-workspace)

> **用途**：Windows 上的 DSH 用户希望操作 WSL 项目。

> **亮点**：[Q01](../../plugins/dsh-wsl-workspace-maintainers--dsh-wsl-workspace/INSIGHT.md#research-q01) 让会话使用 WSL 工作区，[Q02](../../plugins/dsh-wsl-workspace-maintainers--dsh-wsl-workspace/INSIGHT.md#research-q02) 连接发行版、shell 和文件路径。

> **思考**：[Q03](../../plugins/dsh-wsl-workspace-maintainers--dsh-wsl-workspace/INSIGHT.md#research-q03) 自动伪终端重跑可能重复副作用；WSL 仍可访问 Windows 挂载盘。

> **建议**：[Q05](../../plugins/dsh-wsl-workspace-maintainers--dsh-wsl-workspace/INSIGHT.md#research-q05) 假设重跑前的人工确认可减少重复副作用；尚未验证。

[查看完整分析](../../plugins/dsh-wsl-workspace-maintainers--dsh-wsl-workspace/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1351853812-root"></a>

## [dsh-wsl-workspace](../../plugins/173787247--dsh-wsl-workspace/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-workspace)

> **用途**：在WSL开始或排查DSH项目的用户需辨发行版和路径位置，最终项目构建/权限另核。

> **亮点**：[Q01](../../plugins/173787247--dsh-wsl-workspace/INSIGHT.md#research-q01)、[Q02](../../plugins/173787247--dsh-wsl-workspace/INSIGHT.md#research-q02) 将发行版和路径常识整理成窄只读模型工具，分离纯规则与命令，减少手工拼结果，不继承套件其他诊断能力。

> **思考**：[Q03](../../plugins/173787247--dsh-wsl-workspace/INSIGHT.md#research-q03) 分类先于realpath可使path与kind/onMnt/ok不一致；/mnt标签不证性能，list吞错仍ok、宿主cwd和.git存在性也有限。

> **建议**：[Q04](../../plugins/173787247--dsh-wsl-workspace/INSIGHT.md#research-q04) 未验证是按真实路径/明确错误再选授权工作负载探针，比较符号链接/自定义挂载误建议；不把临时写探针伪装只读。

[查看完整分析](../../plugins/173787247--dsh-wsl-workspace/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1351854461-root"></a>

## [dsh-wsl-wslconfig](../../plugins/173787247--dsh-wsl-wslconfig/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-wslconfig)

> **用途**：个人用户排Windows/WSL网络资源配置，先核真实profile及声明/加载/连通层。

> **亮点**：[Q01](../../plugins/173787247--dsh-wsl-wslconfig/INSIGHT.md#research-q01)、[Q02](../../plugins/173787247--dsh-wsl-wslconfig/INSIGHT.md#research-q02) 配置定位/解释与常见建议接单工具，pure可注入便于核查，不提供生效/性能机制。

> **思考**：[Q03](../../plugins/173787247--dsh-wsl-wslconfig/INSIGHT.md#research-q03) 首存在候选非权威profile，截后键缺失/读取错仍ok和空mode建议；原文外发与整读成本不可被2000限额掩盖。

> **建议**：[Q04](../../plugins/173787247--dsh-wsl-wslconfig/INSIGHT.md#research-q04) 待验证来源确认/读取覆盖与声明-加载-连通收据及最小键输出，测误诊/原文外发和总代价，不自动改/shutdown。

[查看完整分析](../../plugins/173787247--dsh-wsl-wslconfig/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1337429978-root"></a>

## [dsh-zen-remote](../../plugins/kyomio--dsh-zen-remote/INSIGHT.md)

[![GitHub ★ 31](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=31&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/KyoMio/dsh-zen-remote) [![npm 30d 9,303](https://img.shields.io/static/v1?label=npm+30d&message=9%2C303&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-zen-remote) [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-zen-remote)

> **用途**：需要从受信第二设备查看原项目任务的开发者希望保留相同会话。合格结果是来源与授权可核对。

> **亮点**：[Q01](../../plugins/kyomio--dsh-zen-remote/INSIGHT.md#research-q01) 将真实会话和共享控件接在同一宿主。[Q03](../../plugins/kyomio--dsh-zen-remote/INSIGHT.md#research-q03) 桥接协商能给不匹配提供可解释状态。

> **思考**：[Q02](../../plugins/kyomio--dsh-zen-remote/INSIGHT.md#research-q02) 共享策略、宿主认证和实际进程权限是不同边界。源代码不能证明所有长流撤销和多用户隔离。

> **建议**：[Q04](../../plugins/kyomio--dsh-zen-remote/INSIGHT.md#research-q04) 比较共享状态收敛与原入口，检验是否减少回查和权限确认人工。

[查看完整分析](../../plugins/kyomio--dsh-zen-remote/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334296085-root"></a>

## [DSHana](../../plugins/nyasers--dshana/INSIGHT.md)

[![GitHub ★ 58](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=58&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Nyasers/DSHana)

> **用途**：已在Hana工作且需委派DSH编码任务的人，可少拷贝任务/结果；runtime、接受、终态和业务验收分别核实，见 [Q01](../../plugins/nyasers--dshana/INSIGHT.md#research-q01)。

> **亮点**：把受管启动、来源句柄、后台回投、审批与宿主模型接成委派链，不只是内嵌网页；真实兼容/效果未验，见 [Q01](../../plugins/nyasers--dshana/INSIGHT.md#research-q01)至 [Q04](../../plugins/nyasers--dshana/INSIGHT.md#research-q04)。

> **思考**：local-machine无文件系统隔离，ready不保证两桥成功，DSH回合完成非业务验收；终态回投/stop失败可能只日志，句柄归属有显式ID/无context退路，见 [Q02](../../plugins/nyasers--dshana/INSIGHT.md#research-q02)至 [Q04](../../plugins/nyasers--dshana/INSIGHT.md#research-q04)。

> **建议**：未验证方向是独立桥健康与结算待确认/收尾证据，以四故障样本比较未知误判、重复提交与维护负担，见 [Q06](../../plugins/nyasers--dshana/INSIGHT.md#research-q06)。

[查看完整分析](../../plugins/nyasers--dshana/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1337055793-packages-dshline"></a>

## [dshline](../../plugins/riesbri--dshline--packages-dshline/INSIGHT.md)

[![GitHub ★ 27](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=27&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/riesbri/dshline) [![npm 30d 1,971](https://img.shields.io/static/v1?label=npm+30d&message=1%2C971&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@dshline/dshline) [![最新发布 2026-10-14](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-14&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@dshline/dshline)

> **用途**：键盘工作流用户从一个终端窗口查找并继续现有 DSH 会话。

> **亮点**：[Q01](../../plugins/riesbri--dshline--packages-dshline/INSIGHT.md#research-q01) 启动行发布终端启动参数，运行器注入 Host 会话和终端槽并驱动附件。 相对独立终端中的原生 DSH 命令或浏览器会话列表。，可以在宿主任务中集中完成入口选择和结果复核。

> **思考**：[Q02](../../plugins/riesbri--dshline--packages-dshline/INSIGHT.md#research-q02) 未覆盖宿主关闭后的实际退出状态和异常恢复。

> **建议**：[Q04](../../plugins/riesbri--dshline--packages-dshline/INSIGHT.md#research-q04) 准备两条已知会话及不同目录，从浏览器和 dshline 分别恢复一条并取消另一条，比较命中 ID、实际目录、人工步骤和退出状态。假设将恢复意图、目标 cwd 和取消结果并列能减少误开。若仍打开错误会话或恢复费用超过原路径，就保留原有浏览器或 CLI。

[查看完整分析](../../plugins/riesbri--dshline--packages-dshline/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1280115203-root"></a>

## [EasyEDA Agent](../../plugins/zhoushoujianwork--easyeda-agent/INSIGHT.md)

[![GitHub ★ 1,467](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C467&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zhoushoujianwork/easyeda-agent)

> **用途**：已经在 DSH 中协作的电子工程师可把已有工程的局部检查或修订交给 Agent，再按项目、页和对象身份独立验收连接、几何与保存结果。

> **亮点**：[Q01](../../plugins/zhoushoujianwork--easyeda-agent/INSIGHT.md#research-q01) 和 [Q02](../../plugins/zhoushoujianwork--easyeda-agent/INSIGHT.md#research-q02) 显示，配置包把类型化动作、目标约束和领域操作手册接到同一 DSH profile。新版局部读取进一步给独立 CLI 调用方提供阶段索引和正文散列，便于选定本次任务所需的规则，[Q04](../../plugins/zhoushoujianwork--easyeda-agent/INSIGHT.md#research-q04)。

> **思考**：[Q03](../../plugins/zhoushoujianwork--easyeda-agent/INSIGHT.md#research-q03) 显示普通弃等动作仍可能晚到，整份文档恢复和 roundtrip 则保留有序队列至真实处理结束。当前写前检查点只覆盖合适的原理图且失败可继续写入，必须以目标身份和实际保存重开后的结果验收。

> **建议**：[Q06](../../plugins/zhoushoujianwork--easyeda-agent/INSIGHT.md#research-q06) 推导了一个待验证设计。将弃等动作、原目标和后续独立保存回读组织成可审阅回执，尝试减少未知写被误判为已取消或已恢复。先核对现有审计记录能否直接提供相同证据。

[查看完整分析](../../plugins/zhoushoujianwork--easyeda-agent/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1369398336-packages-dsh-side-chat"></a>

## [EduWork 侧边聊天](../../plugins/ecnu--eduwork--packages-dsh-side-chat/INSIGHT.md)

[![GitHub ★ 435](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=435&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ECNU/EduWork) [![npm 30d 1,586](https://img.shields.io/static/v1?label=npm+30d&message=1%2C586&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@eduwork/dsh-side-chat) [![最新发布 2026-11-12](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-12&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@eduwork/dsh-side-chat)

> **用途**：开发者可在长会话中就一个已有回复提问，保留主线进度，并在归档中找到这段侧边讨论。[Q01](../../plugins/ecnu--eduwork--packages-dsh-side-chat/INSIGHT.md#research-q01)

> **亮点**：复用原生 fork 及聊天界面，将快照选择、侧栏切换和显式关闭归档放到同一操作中。引用已变化的流式文字时还能用行快照判断可否复用。[Q01](../../plugins/ecnu--eduwork--packages-dsh-side-chat/INSIGHT.md#research-q01) [Q02](../../plugins/ecnu--eduwork--packages-dsh-side-chat/INSIGHT.md#research-q02)

> **思考**：侧栏隐藏的源内容仍可能进入模型。共享文件与外部操作沿用当前权限，关闭后保留归档状态，已经执行的修改仍在。[Q03](../../plugins/ecnu--eduwork--packages-dsh-side-chat/INSIGHT.md#research-q03) [Q04](../../plugins/ecnu--eduwork--packages-dsh-side-chat/INSIGHT.md#research-q04)

> **建议**：为侧栏补充来源消息和截点提示，并明确区分流式引用与持久化历史，验证是否降低错用快照。[Q06](../../plugins/ecnu--eduwork--packages-dsh-side-chat/INSIGHT.md#research-q06)

[查看完整分析](../../plugins/ecnu--eduwork--packages-dsh-side-chat/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1369398336-packages-dsh-remote-access"></a>

## [EduWork 远程访问](../../plugins/ecnu--eduwork--packages-dsh-remote-access/INSIGHT.md)

[![GitHub ★ 435](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=435&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ECNU/EduWork) [![npm 30d 2,337](https://img.shields.io/static/v1?label=npm+30d&message=2%2C337&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@eduwork/dsh-remote-access) [![最新发布 2026-11-15](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-15&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@eduwork/dsh-remote-access)

> **用途**：机构开发者可在获准的设备上查看耗时任务，确认当前工作区中的等待状态或已有结果。[Q01](../../plugins/ecnu--eduwork--packages-dsh-remote-access/INSIGHT.md#research-q01)

> **亮点**：将 DSH 的会话视图与交互集中到通过设备许可的浏览器，在不暴露整台桌面的情况下保留任务查看和结果交接。[Q01](../../plugins/ecnu--eduwork--packages-dsh-remote-access/INSIGHT.md#research-q01) [Q03](../../plugins/ecnu--eduwork--packages-dsh-remote-access/INSIGHT.md#research-q03)

> **思考**：传输加密无法替代对中继网页、浏览器来源和宿主权限的信任。用户停用或撤销设备后，仍要回读任务和连接的各自状态。[Q03](../../plugins/ecnu--eduwork--packages-dsh-remote-access/INSIGHT.md#research-q03) [Q04](../../plugins/ecnu--eduwork--packages-dsh-remote-access/INSIGHT.md#research-q04)

> **建议**：把宿主、工作区和最新待审内容一起展示，测试是否能减少移动端误认任务或误批。[Q06](../../plugins/ecnu--eduwork--packages-dsh-remote-access/INSIGHT.md#research-q06)

[查看完整分析](../../plugins/ecnu--eduwork--packages-dsh-remote-access/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1414685342-integrations-dsh"></a>

## [ESP32 Agent DSH 集成](../../plugins/onehumanbeing--esp32-iphone-agent--integrations-dsh/INSIGHT.md)

[![GitHub ★ 5,970](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=5%2C970&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/onehumanbeing/esp32-iphone-agent) [![npm 30d 1,569](https://img.shields.io/static/v1?label=npm+30d&message=1%2C569&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-esp32agent) [![最新发布 2026-12-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-esp32agent)

> **用途**：已有板卡和专用手机的移动应用开发者需要复现低影响导航、保留画面证据。

> **亮点**：[Q01](../../plugins/onehumanbeing--esp32-iphone-agent--integrations-dsh/INSIGHT.md#research-q01) 固定 MCP 包版本和改名后的技能，保留 Host 装配路径和设备选择。

> **思考**：[Q02](../../plugins/onehumanbeing--esp32-iphone-agent--integrations-dsh/INSIGHT.md#research-q02) 区分配置存在与设备可用；[Q03](../../plugins/onehumanbeing--esp32-iphone-agent--integrations-dsh/INSIGHT.md#research-q03) 只有行为说明，需按真实设备权限判定。

> **建议**：[Q04](../../plugins/onehumanbeing--esp32-iphone-agent--integrations-dsh/INSIGHT.md#research-q04) 将可回查的屏幕反馈纳入同一 DSH 会话，可能降低重复导航与复述成本。

[查看完整分析](../../plugins/onehumanbeing--esp32-iphone-agent--integrations-dsh/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1411197975-root"></a>

## [Eval Control](../../plugins/xyrrrrr-r--dsh-eval-control/INSIGHT.md)

[![GitHub ★ 29](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=29&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/xyrrrrr-r/dsh-eval-control) [![npm 30d 1,709](https://img.shields.io/static/v1?label=npm+30d&message=1%2C709&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-eval-control) [![最新发布 2026-10-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-eval-control)

> **用途**：每周回顾多个 DSH 任务的维护者，需要反复确认上下文压缩、明确失败的工具和可读日志，便于决定接下来查哪一段。

> **亮点**：维护者以前需要逐份检查原生事件日志。[Q01](../../plugins/xyrrrrr-r--dsh-eval-control/INSIGHT.md#research-q01)

> **思考**：分析依靠 sessionProjections 与 Web 客户端，在默认 standalone 模式不拦截模型调用。[Q02](../../plugins/xyrrrrr-r--dsh-eval-control/INSIGHT.md#research-q02)

> **建议**：未验证假设：准确引用可减少每周重复找到目标事件及说明原因的时间。[Q04](../../plugins/xyrrrrr-r--dsh-eval-control/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/xyrrrrr-r--dsh-eval-control/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1139909532-root"></a>

## [Everything Kiro](../../plugins/iamaanahmad--everything-kiro/INSIGHT.md)

[![GitHub ★ 31](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=31&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/iamaanahmad/everything-kiro)

> **用途**：[Q01](../../plugins/iamaanahmad--everything-kiro/INSIGHT.md#research-q01) 熟悉Kiro的开发者选择复用工作流与配置，合格结果是目标工程正确加载且每条副作用可解释。

> **亮点**：[Q01](../../plugins/iamaanahmad--everything-kiro/INSIGHT.md#research-q01) 将角色、分阶段Spec、事件检查和外部工具示例整理为可按项审阅的配置起点，减少重复收集文档的责任，未证明运行收益。

> **思考**：[Q02](../../plugins/iamaanahmad--everything-kiro/INSIGHT.md#research-q02) 保存hook可自动写回且依赖npx/pwsh；敏感规则有限，postgres query默认autoApprove与Power指南冲突，广泛allow示例不能当安全边界。

> **建议**：[Q03](../../plugins/iamaanahmad--everything-kiro/INSIGHT.md#research-q03) 未验证项目配置验收清单绑定依赖、触发、写回和权限，默认关闭未验项；以错误启用/意外写入/耗时对照，无改善或维护更贵即否定。

[查看完整分析](../../plugins/iamaanahmad--everything-kiro/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1402149193-root"></a>

## [Factory Provider](../../plugins/dalizi2026--dsh-factory-provider/INSIGHT.md)

[![GitHub ★ 25](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=25&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Dalizi2026/dsh-factory-provider)

> **用途**：已有 Factory 权限的用户可从 DSH 选择自己能用的模型。[Q01](../../plugins/dalizi2026--dsh-factory-provider/INSIGHT.md#research-q01)

> **亮点**：给现有宿主提供模型入口、格式适配和分离的资源清理。[Q01](../../plugins/dalizi2026--dsh-factory-provider/INSIGHT.md#research-q01) [Q02](../../plugins/dalizi2026--dsh-factory-provider/INSIGHT.md#research-q02)

> **思考**：目标宿主、模型授权、上游计量和真实卸载都要分别核对。[Q02](../../plugins/dalizi2026--dsh-factory-provider/INSIGHT.md#research-q02)

> **建议**：已授权任务若能保持结果和账单一致，内嵌选择可减少切换；若出错或维护抵消则否决。[Q03](../../plugins/dalizi2026--dsh-factory-provider/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/dalizi2026--dsh-factory-provider/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1347985156-root"></a>

## [FileSnap](../../plugins/extracurricular-ai--dsh-filesnap/INSIGHT.md)

[![GitHub ★ 48](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=48&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/extracurricular-ai/dsh-filesnap) [![npm 30d 1,173](https://img.shields.io/static/v1?label=npm+30d&message=1%2C173&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-filesnap) [![最新发布 2026-10-20](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-20&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-filesnap)

> **用途**：开发者想回到错误修改之前，同时找回当时的对话位置与文件内容。[Q01](../../plugins/extracurricular-ai--dsh-filesnap/INSIGHT.md#research-q01)

> **亮点**：把对话轮次和文件预览放在一起，用户可以核对将要写回或删除的文件再决定是否恢复。[Q01](../../plugins/extracurricular-ai--dsh-filesnap/INSIGHT.md#research-q01)

> **思考**：分支仍共享工作区，出现新分支不能证明文件恢复完整。撤销后还需分别核对失败项和归档条件。[Q02](../../plugins/extracurricular-ai--dsh-filesnap/INSIGHT.md#research-q02)

> **建议**：可把对话位置、文件差异和撤销状态分列，检查能否减少误判。[Q04](../../plugins/extracurricular-ai--dsh-filesnap/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/extracurricular-ai--dsh-filesnap/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1311955212-root"></a>

## [Flameox](../../plugins/morluto--flameox/INSIGHT.md)

[![GitHub ★ 231](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=231&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/morluto/flameox)

> **用途**：有Profiler知识的开发者让编码Agent解释性能材料；先处理显式脱敏artifact，合格结果需原材料身份、覆盖和限制，最终优化仍需语义测试与代表性工作负载。

> **亮点**：[Q01](../../plugins/morluto--flameox/INSIGHT.md#research-q01) 与 [Q02](../../plugins/morluto--flameox/INSIGHT.md#research-q02)表明工具把异构Profiler结果变为有输入身份、coverage和limitation的证据，capture和分页分离，临时analysis_id与持久evidence_id分清。相对手写脚本可减少上下文和来源口径漂移，原Profiler采集／统计不归根原创。

> **思考**：[Q03](../../plugins/morluto--flameox/INSIGHT.md#research-q03) cwd不是sandbox，capture运行可信本地程序，预算抽样且部分可选，原始证据也可能含敏感信息。[Q04](../../plugins/morluto--flameox/INSIGHT.md#research-q04) profile与描述估计不能证明语义正确、因果或性能提升；统一接口不等所有provider可用。

> **建议**：[Q04](../../plugins/morluto--flameox/INSIGHT.md#research-q04)由过期analysis_id和显式preserve推导按结论依赖提示最小保留证据清单，可能降低重启丢证与盲目全保存。用另一人重建结论比较成功率、存储和工时；重现不增或总投入升即否定，尚未实现不计贡献。

[查看完整分析](../../plugins/morluto--flameox/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1323569556-plugins-deepseek-harness-flowx"></a>

## [FlowX for DeepSeek Harness](../../plugins/aiprobuilder--flowx--plugins-deepseek-harness-flowx/INSIGHT.md)

[![GitHub ★ 202](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=202&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/AIpRoBuilder/FlowX)

> **用途**：已有 FlowX 项目的 DSH Web 使用者可从对话旁查看当前计划图和已发布流程资料。

> **亮点**：[Q01](../../plugins/aiprobuilder--flowx--plugins-deepseek-harness-flowx/INSIGHT.md#research-q01) 与 [Q02](../../plugins/aiprobuilder--flowx--plugins-deepseek-harness-flowx/INSIGHT.md#research-q02) 显示，查看器把流程索引、计划图和发布资料带入 DSH 的同一界面，底层解析复用 FlowX SDK。

> **思考**：[Q03](../../plugins/aiprobuilder--flowx--plugins-deepseek-harness-flowx/INSIGHT.md#research-q03) 确认界面只提供浏览和设置，但宿主仍保留实际构建 API，且调用者身份依赖宿主的共享 Fetch 入口。

> **建议**：[Q04](../../plugins/aiprobuilder--flowx--plugins-deepseek-harness-flowx/INSIGHT.md#research-q04) 的待验证假设是计划和发布并列能减少误读及查找时间。若额外配置抵消收益或无法区分两者，放弃假设。

[查看完整分析](../../plugins/aiprobuilder--flowx--plugins-deepseek-harness-flowx/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1261092598-root"></a>

## [ForkProbe](../../plugins/jayden-x-l--forkprobe/INSIGHT.md)

[![GitHub ★ 74](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=74&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Jayden-X-L/forkprobe)

> **用途**：用户想在投入任务前选择合适Skill。

> **亮点**：[Q01](../../plugins/jayden-x-l--forkprobe/INSIGHT.md#research-q01) 把候选真实输出和选择交接放在同一记录。

> **思考**：[Q03](../../plugins/jayden-x-l--forkprobe/INSIGHT.md#research-q03) 关闭分享不能阻止旧outbox启动重发；[Q04](../../plugins/jayden-x-l--forkprobe/INSIGHT.md#research-q04) 独立判定进程与完整本地bundle需显式清理。

> **建议**：[Q05](../../plugins/jayden-x-l--forkprobe/INSIGHT.md#research-q05) 比较报告可改善选型，但需质量与总成本对照。

[查看完整分析](../../plugins/jayden-x-l--forkprobe/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1403906109-root"></a>

## [GitHub Flow](../../plugins/itqianchen--dsh-github-flow/INSIGHT.md)

[![GitHub ★ 25](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=25&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ItQianChen/dsh-github-flow) [![npm 30d 2,966](https://img.shields.io/static/v1?label=npm+30d&message=2%2C966&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-github-flow) [![最新发布 2026-11-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-github-flow)

> **用途**：反复审 PR 的工程人员要汇集差异、检查和仓库规则，遗漏文件会使审阅结论失真。

> **亮点**：维护者原先切到 PR 页面、检查与规则页面汇总。[Q01](../../plugins/itqianchen--dsh-github-flow/INSIGHT.md#research-q01)

> **思考**：Host 在注册前按 toolset 和 read_only 筛选；Web 路由按需注入，CLI 也能有工具。[Q02](../../plugins/itqianchen--dsh-github-flow/INSIGHT.md#research-q02)

> **建议**：未验证假设：统一资料包能减少反复切页面。[Q03](../../plugins/itqianchen--dsh-github-flow/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/itqianchen--dsh-github-flow/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334303936-root"></a>

## [Godot Bridge](../../plugins/smalldy--godot-bridge/INSIGHT.md)

[![GitHub ★ 49](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=49&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Smalldy/godot-bridge) [![npm 30d 150](https://img.shields.io/static/v1?label=npm+30d&message=150&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/godot-bridge) [![最新发布 2021-03-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2021-03-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/godot-bridge)

> **用途**：godot-bridge0.2.1是原生DSH工具/客户端配置插件，让Agent启动Godot4项目、查询场景/UI、操作运行态、截图/eval和执行headless/项目文件操作。目标是开发时从改代码到实际游戏观察的短反馈回路，不是仅生成GDScript；成功仍需目标场景状态/交互与导出产物被核验。

> **亮点**：[Q01](../../plugins/smalldy--godot-bridge/INSIGHT.md#research-q01)原生替代MCP并整合运行/headless/项目操作；[Q02](../../plugins/smalldy--godot-bridge/INSIGHT.md#research-q02)真实运行态反馈；[Q03](../../plugins/smalldy--godot-bridge/INSIGHT.md#research-q03)实例归属/调试trap边界。

> **思考**：[Q03](../../plugins/smalldy--godot-bridge/INSIGHT.md#research-q03)token非认证、eval真代码/共享实例，超时stop不保证回滚；[Q04](../../plugins/smalldy--godot-bridge/INSIGHT.md#research-q04)export success判据不足、autoload会改项目，运行态不等持久修复。

> **建议**：[Q05](../../plugins/smalldy--godot-bridge/INSIGHT.md#research-q05)项目/实例/前后状态/保存/可运行导出回执，故障与人工对照验返工，不把未实现算创新。

[查看完整分析](../../plugins/smalldy--godot-bridge/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1419804459-root"></a>

## [Google One](../../plugins/kouzakiumi--dsh-google-one/INSIGHT.md)

[![GitHub ★ 30](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=30&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/KouzakiUmi/dsh-google-one) [![npm 30d 1,982](https://img.shields.io/static/v1?label=npm+30d&message=1%2C982&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-google-one) [![最新发布 2026-12-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-google-one)

> **用途**：已有 Google 授权且在 DSH 工作的人可逐项接入所需服务。[Q01](../../plugins/kouzakiumi--dsh-google-one/INSIGHT.md#research-q01)

> **亮点**：多个不同责任的 Google 服务可从同一宿主开启并保留独立装配边界。[Q01](../../plugins/kouzakiumi--dsh-google-one/INSIGHT.md#research-q01) [Q03](../../plugins/kouzakiumi--dsh-google-one/INSIGHT.md#research-q03)

> **思考**：实际身份、配额、费用与 CLI 执行分别由对应服务决定，需要逐项核对。[Q02](../../plugins/kouzakiumi--dsh-google-one/INSIGHT.md#research-q02) [Q04](../../plugins/kouzakiumi--dsh-google-one/INSIGHT.md#research-q04)

> **建议**：假设模型和工具在宿主内可减少独立切换且保留正确归属，费用或退出不可回查时否决。[Q05](../../plugins/kouzakiumi--dsh-google-one/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/kouzakiumi--dsh-google-one/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1251045010-root"></a>

## [GraphFlow 的 DSH 集成](../../plugins/roarpeng--graphflow/INSIGHT.md)

[![GitHub ★ 30](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=30&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Roarpeng/GraphFlow) [![npm 30d 16,663](https://img.shields.io/static/v1?label=npm+30d&message=16%2C663&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@roarpeng/graphflow) [![最新发布 2026-11-04](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-04&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@roarpeng/graphflow)

> **用途**：维护代码库的 DSH 开发者想按符号查找实现及调用方，并需要识别可在同一项目复用的常用操作。

> **亮点**：[Q01](../../plugins/roarpeng--graphflow/INSIGHT.md#research-q01) 将源码工具与本地 DSH 适配模块一并交给安装器。[Q02](../../plugins/roarpeng--graphflow/INSIGHT.md#research-q02) 可把匹配的宏提示嵌入上下文，[Q03](../../plugins/roarpeng--graphflow/INSIGHT.md#research-q03) 让模型通过结构化工具调用符号读取、范围编辑与受影响测试。

> **思考**：[Q02](../../plugins/roarpeng--graphflow/INSIGHT.md#research-q02) 的 hook 使用同步子进程，单次默认二十秒，失败还可能触发第二次启动。PATH 和未固定版本的 npx 可能接上与本次源码不同的 CLI。[Q03](../../plugins/roarpeng--graphflow/INSIGHT.md#research-q03) 的默认目录和工具注解不能代替宿主审批。

> **建议**：[Q04](../../plugins/roarpeng--graphflow/INSIGHT.md#research-q04) 提出给提示匹配设置单个时间预算，超时时保留原提示。用同任务验证是否少等响应、少漏掉关键调用点，且宏提示没有明显漏报。

[查看完整分析](../../plugins/roarpeng--graphflow/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1229298801-root"></a>

## [Grove](../../plugins/alxshelepenok--grove/INSIGHT.md)

[![GitHub ★ 30](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=30&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/alxshelepenok/grove)

> **用途**：用于跨会话维护工程目标、任务依赖和验收记录。

> **亮点**：为跨会话进度增加前置条件和可核查的记录字段，后续代理可查下一项及对应包。[Q01](../../plugins/alxshelepenok--grove/INSIGHT.md#research-q01) [Q02](../../plugins/alxshelepenok--grove/INSIGHT.md#research-q02)

> **思考**：CLI 检查图条件和证据字段，仍需要独立核验实际测试；DSH 适配器的项目目录和版本要另查。[Q03](../../plugins/alxshelepenok--grove/INSIGHT.md#research-q03)

> **建议**：对比引入可重放命令和固定输入后的误报、误拒及维护成本。尚未验证。[Q04](../../plugins/alxshelepenok--grove/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/alxshelepenok--grove/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1179983747-root"></a>

## [HarmonyOS NEXT Skills](../../plugins/linhay--harmony-next.skills/INSIGHT.md)

[![GitHub ★ 366](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=366&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/linhay/harmony-next.skills)

> **用途**：HarmonyOS开发者查固定版本API或准备DevEco/设备证据；先区分普通参考与实际自动化。见[Q01](../../plugins/linhay--harmony-next.skills/INSIGHT.md#research-q01)。

> **亮点**：分层本地导航、版本提示和带目标约束/ledger的有界设备动作，内容与工具链统一入口。见[Q01](../../plugins/linhay--harmony-next.skills/INSIGHT.md#research-q01)、[Q03](../../plugins/linhay--harmony-next.skills/INSIGHT.md#research-q03)。

> **思考**：API26主要为声明快照，不是完整行为指南；动作completed只证命令/采集完成，未验业务目标，rawSensitiveContentStored说明原始证据仍敏感。见[Q02](../../plugins/linhay--harmony-next.skills/INSIGHT.md#research-q02)、[Q03](../../plugins/linhay--harmony-next.skills/INSIGHT.md#research-q03)。

> **建议**：未验证方向是基于before/after增加期望后置条件，把动作完成与业务验证分开；用遮挡/无响应/正常样本比较误报和回看时间，用户简单回看足够则仅改善提示。见[Q04](../../plugins/linhay--harmony-next.skills/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/linhay--harmony-next.skills/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1418281101-integrations-dsh"></a>

## [Harness Bus](../../plugins/leavewhite9088--harness-bus--integrations-dsh/INSIGHT.md)

[![GitHub ★ 200](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=200&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/leaveWhite9088/harness-bus) [![npm 30d 421](https://img.shields.io/static/v1?label=npm+30d&message=421&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@leavewhite9088/dsh-plugin-harness-bus) [![最新发布 2026-12-22](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-22&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@leavewhite9088/dsh-plugin-harness-bus)

> **用途**：在同一对话中找到调用其他本地编程助手的办法。

> **亮点**：[Q01](../../plugins/leavewhite9088--harness-bus--integrations-dsh/INSIGHT.md#research-q01) 技能正文随主包读取，迁移安装位置后可重新解析入口，免去手改说明。

> **思考**：[Q02](../../plugins/leavewhite9088--harness-bus--integrations-dsh/INSIGHT.md#research-q02) 目录里还能看到技能时，文件可能已经失效。获取正文会再读一次，缺文件才通知目录失效。

> **建议**：[Q03](../../plugins/leavewhite9088--harness-bus--integrations-dsh/INSIGHT.md#research-q03) 可在显示命令前标明入口文件是否可读，比较缺文件时的排查时长，保留独立任务核验。

[查看完整分析](../../plugins/leavewhite9088--harness-bus--integrations-dsh/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1343702731-root"></a>

## [harness-github](../../plugins/988hj7tczd-oss--harness-github/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/988hj7tczd-oss/harness-github) [![npm 30d 148](https://img.shields.io/static/v1?label=npm+30d&message=148&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/harness-github) [![最新发布 2026-08-23](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-23&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/harness-github)

> **用途**：帮助在DSH处理软件交付的人取得GitHub事实并准备操作，合格结果需对象、授权和最终状态可回读。

> **亮点**：把成熟gh/REST能力包装为DSH结构工具、统一凭据路径与远程审批，减少重复命令接线；价值是集成便利而非新增GitHub原语。详见[Q02](../../plugins/988hj7tczd-oss--harness-github/INSIGHT.md#research-q02)。

> **思考**：pr_prepare可在审批前git add -A并commit，与拒绝零副作用承诺冲突；REST对非幂等写也通用重试，断连后可能重复发布，合并未绑定head。均为源码路径判断，未向GitHub复现。详见[Q02](../../plugins/988hj7tczd-oss--harness-github/INSIGHT.md#research-q02)。

> **建议**：可探讨状态绑定动作收据，先明确本地/远程操作、摘要和head再审批，未知结果先回读且不重放非幂等写；新增状态与恢复负担，未验证。详见[Q05](../../plugins/988hj7tczd-oss--harness-github/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/988hj7tczd-oss--harness-github/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1307156567-root"></a>

## [Hedgehog](../../plugins/skyf0xx--hedgehog/INSIGHT.md)

[![GitHub ★ 47](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=47&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/skyf0xx/hedgehog) [![npm 30d 1,076](https://img.shields.io/static/v1?label=npm+30d&message=1%2C076&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@skyf0xx/hedgehog) [![最新发布 2026-11-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@skyf0xx/hedgehog)

> **用途**：愿意声明intent/scope/verify并审Git的仓库维护者，在可弃置新仓单任务试纪律，见 [Q01](../../plugins/skyf0xx--hedgehog/INSIGHT.md#research-q01)/[Q06](../../plugins/skyf0xx--hedgehog/INSIGHT.md#research-q06)。

> **亮点**：把intent/依赖/范围/租约/验证和commit记录接成可查询交接，协调者有真实程序入口而非只信done，见 [Q03](../../plugins/skyf0xx--hedgehog/INSIGHT.md#research-q03)-[Q04](../../plugins/skyf0xx--hedgehog/INSIGHT.md#research-q04)。

> **思考**：verify会执行shell并自动commit，noop可不跑测试、reconcile有人判断路径，Git与DB非共同事务；index/lease/外部writer和业务验收不能靠complete证明，见 [Q04](../../plugins/skyf0xx--hedgehog/INSIGHT.md#research-q04)-[Q05](../../plugins/skyf0xx--hedgehog/INSIGHT.md#research-q05)。

> **建议**：提交前只读核完整index归属，拒绝未许可异task暂存而不自动reset，和现范围门/人工cached diff对照，误归属不降或误拒更重即否定，见 [Q07](../../plugins/skyf0xx--hedgehog/INSIGHT.md#research-q07)。

[查看完整分析](../../plugins/skyf0xx--hedgehog/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1064776002-root"></a>

## [HelloAGENTS](../../plugins/hellowind777--helloagents/INSIGHT.md)

[![GitHub ★ 709](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=709&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/hellowind777/helloagents) [![npm 30d 829](https://img.shields.io/static/v1?label=npm+30d&message=829&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/helloagents) [![最新发布 2026-07-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-07-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/helloagents)

> **用途**：面向需要计划、实现、复核及跨轮继续的AI编码CLI用户。

> **亮点**：将项目知识、分支会话状态、任务清单和质量检查组织成可恢复编码流程，增益在避免遗漏而非提高模型能力。[Q01](../../plugins/hellowind777--helloagents/INSIGHT.md#research-q01) [Q02](../../plugins/hellowind777--helloagents/INSIGHT.md#research-q02)

> **思考**：QA记录可由调用方提供clean和命令名，所查验证器不执行命令或核对退出日志；无计划和非auto/loop也有明确范围，不能称普遍强制交付保证。[Q02](../../plugins/hellowind777--helloagents/INSIGHT.md#research-q02)

> **建议**：复用CI或最小runner生成命令/目录/退出码/日志绑定记录，检查是否减少填表式错误放行；不替代需求与视觉判断，尚未验证。[Q04](../../plugins/hellowind777--helloagents/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/hellowind777--helloagents/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334304098-packages-helmd"></a>

## [Helm D](../../plugins/adwmc--helm-d--packages-helmd/INSIGHT.md)

[![GitHub ★ 1,024](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C024&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ADWMC/helm-d) [![npm 30d 545](https://img.shields.io/static/v1?label=npm+30d&message=545&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@adwmc/helm-d) [![最新发布 2026-10-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@adwmc/helm-d)

> **用途**：授权安全分析人员可将样本分析的部分工具输出和发现组织到案例中，并在后续会话恢复。

> **亮点**：[Q01](../../plugins/adwmc--helm-d--packages-helmd/INSIGHT.md#research-q01) 与 [Q02](../../plugins/adwmc--helm-d--packages-helmd/INSIGHT.md#research-q02) 显示案例绑定、部分工具输出编号和恢复入口的集中接线；它有助于组织材料，但不能代替原件和结论审核。

> **思考**：[Q03](../../plugins/adwmc--helm-d--packages-helmd/INSIGHT.md#research-q03) 的编号、命令文本及可选调用轨迹检查不验证证据蕴含或实际复现；[Q02](../../plugins/adwmc--helm-d--packages-helmd/INSIGHT.md#research-q02) 长输出可能只留截断片段，需独立保存原始材料。

> **建议**：[Q06](../../plugins/adwmc--helm-d--packages-helmd/INSIGHT.md#research-q06) 提出可审证据层与行为干预分离的未验证假设，需对照完整原始日志及人工审查。

[查看完整分析](../../plugins/adwmc--helm-d--packages-helmd/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334304098-root"></a>

## [helm-d](../../plugins/adwmc--helm-d/INSIGHT.md)

[![GitHub ★ 933](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=933&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ADWMC/helm-d)

> **用途**：授权安全评估中需要记录分析工具输出和结论。

> **亮点**：[Q01](../../plugins/adwmc--helm-d/INSIGHT.md#research-q01) 作者描述集中工具和案卷；[Q02](../../plugins/adwmc--helm-d/INSIGHT.md#research-q02) 根项目维护版本和发布包检查。

> **思考**：[Q03](../../plugins/adwmc--helm-d/INSIGHT.md#research-q03) 文档的引用门禁声明不证明实现或结论真实性；[Q04](../../plugins/adwmc--helm-d/INSIGHT.md#research-q04) 目标授权与供应链仍需独立确认。

> **建议**：[Q05](../../plugins/adwmc--helm-d/INSIGHT.md#research-q05) 假设将固定提交、构建及资产摘要绑定为可验证发行收据可减少错配；未验证。

[查看完整分析](../../plugins/adwmc--helm-d/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1086419061-hindsight-integrations-coding-agents"></a>

## [Hindsight Coding Agents](../../plugins/vectorize-io--hindsight--hindsight-integrations-coding-agents/INSIGHT.md)

[![GitHub ★ 75,689](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=75%2C689&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/hindsightai/hindsight) [![npm 30d 101,993](https://img.shields.io/static/v1?label=npm+30d&message=101%2C993&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@vectorize-io/hindsight-coding-agents) [![最新发布 2026-12-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@vectorize-io/hindsight-coding-agents)

> **用途**：反复接手同一工程的维护者，要找最近技术决定和验证步骤，且避免把另一仓库的内容带入当前会话。

> **亮点**：DSH pre-step 在有新人工输入且当前工作区已解析时查询；相同注入不重复，轮停由该工作区处理已完成交换。[Q01](../../plugins/vectorize-io--hindsight--hindsight-integrations-coding-agents/INSIGHT.md#research-q01)

> **思考**：分页解析失败可能留下不完整清单，轮停也不能证明异步写回已完成。交接时需核对原文归属和服务端记录。[Q02](../../plugins/vectorize-io--hindsight--hindsight-integrations-coding-agents/INSIGHT.md#research-q02)

> **建议**：未验证假设：正确范围和可辨证据令下一次会话更快找到验证方法。[Q03](../../plugins/vectorize-io--hindsight--hindsight-integrations-coding-agents/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/vectorize-io--hindsight--hindsight-integrations-coding-agents/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1137545389-root"></a>

## [iKanban](../../plugins/isomoes--ikanban/INSIGHT.md)

[![GitHub ★ 15](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=15&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/isomoes/ikanban)

> **用途**：[Q01](../../plugins/isomoes--ikanban/INSIGHT.md#research-q01) 面向已有OpenCode V2后端、需要浏览器/PWA和多服务器的开发者；以正确后端/会话投递和任务结果为验收。

> **亮点**：[Q01](../../plugins/isomoes--ikanban/INSIGHT.md#research-q01) 独立静态部署与多服务器交互组织，加上 [Q02](../../plugins/isomoes--ikanban/INSIGHT.md#research-q02) 的连接/缓存owner分层，为浏览器管理提供集成价值；任务节时和跨端可靠性未实测。

> **思考**：[Q03](../../plugins/isomoes--ikanban/INSIGHT.md#research-q03) 自动批准是全局客户端偏好，可能应答所有连接/会话和重连挂起请求，不能当当前标签的局部授权；scope键只隔开本地状态，不是后端租户权限。

> **建议**：[Q04](../../plugins/isomoes--ikanban/INSIGHT.md#research-q04) 试验自动批准范围预览和按服务器限定能否减少误放行，已有设置/守卫和未知请求覆盖需保留，当前未验证。

[查看完整分析](../../plugins/isomoes--ikanban/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1202726483-root"></a>

## [IllusionAgent](../../plugins/yuntaihua--illusion-agent/INSIGHT.md)

[![GitHub ★ 81](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=81&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/YunTaiHua/illusion-agent)

> **用途**：希望通过命令行或 Web 使用多模型 Agent 执行任务的开发者。

> **亮点**：[Q01](../../plugins/yuntaihua--illusion-agent/INSIGHT.md#research-q01) 组合多界面和扩展，[Q02](../../plugins/yuntaihua--illusion-agent/INSIGHT.md#research-q02) 连接工具权限及执行；实际效果未知。

> **思考**：[Q02](../../plugins/yuntaihua--illusion-agent/INSIGHT.md#research-q02) 工具级允许先于路径和命令拒绝，配置组合需按实际优先级核查。

> **建议**：[Q04](../../plugins/yuntaihua--illusion-agent/INSIGHT.md#research-q04) 假设明确优先级并提供拒绝优先策略可减少误解，尚未验证。

[查看完整分析](../../plugins/yuntaihua--illusion-agent/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1005356138-root"></a>

## [iosdev-cn](../../plugins/kuangre123--iosdev/INSIGHT.md)

[![GitHub ★ 28](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=28&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/kuangre123/iosdev)

> **用途**：需要整理iOS开发与上架准备的开发者，可据四主题参考生成候选清单；真实构建和审核仍由项目工具与负责人完成。

> **亮点**：[Q01](../../plugins/kuangre123--iosdev/INSIGHT.md#research-q01) 与 [Q02](../../plugins/kuangre123--iosdev/INSIGHT.md#research-q02) 将开发、发布、订阅和隐私主题固定路由，帮助复用准备结构；增量是知识组织，不是执行或合规判断能力。

> **思考**：[Q02](../../plugins/kuangre123--iosdev/INSIGHT.md#research-q02) 清单没有逐项绑定当前规则、环境与项目证据，不能把文字覆盖当测试、签名或审核已通过。优先官方来源的约束存在，但需要实际回源。

> **建议**：[Q04](../../plugins/kuangre123--iosdev/INSIGHT.md#research-q04) 假设逐项记录适用条件、官方依据与项目证据能减少过期误用，需和现有总入口清单比较正确性与核查负担。

[查看完整分析](../../plugins/kuangre123--iosdev/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1044010907-root"></a>

## [iPolloWork](../../plugins/devin-axis--ipollowork/INSIGHT.md)

[![GitHub ★ 7,427](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=7%2C427&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Devin-AXIS/iPolloWork)

> **用途**：在同一项目管理多个 Agent 会话的团队，可以从工作台进入 DSH 运行时，关联进度和产物。

> **亮点**：[Q01](../../plugins/devin-axis--ipollowork/INSIGHT.md#research-q01) 和 [Q02](../../plugins/devin-axis--ipollowork/INSIGHT.md#research-q02) 显示，工作台复用原生 DSH 的会话执行，同时提供项目绑定和消息投影，减少了在原生引擎与任务记录之间的手工转移。

> **思考**：[Q03](../../plugins/devin-axis--ipollowork/INSIGHT.md#research-q03) 显示，订阅取消、会话取消、进程停止和文件交付分别有不同入口。历史终态也未按明确的 turn 标识验证产物，不宜将界面 done 当作验收完成。

> **建议**：[Q05](../../plugins/devin-axis--ipollowork/INSIGHT.md#research-q05) 提出将原生运行、预期文件和核验状态可追溯地绑定，观察能否降低错认完成。

[查看完整分析](../../plugins/devin-axis--ipollowork/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1308234922-root"></a>

## [J-Space Cognition Suite](../../plugins/tiger3807861189--j-space-cognition-suite/INSIGHT.md)

[![GitHub ★ 2,960](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2%2C960&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Tiger3807861189/J-Space-Cognition-Suite)

> **用途**：多文件长任务中需要防止陈旧源码与报告继续流转的开发或研究负责人。

> **亮点**：[Q02](../../plugins/tiger3807861189--j-space-cognition-suite/INSIGHT.md#research-q02)、[Q03](../../plugins/tiger3807861189--j-space-cognition-suite/INSIGHT.md#research-q03) 相对人工清单，脚本可机械拒绝过期读取、改变的证据和不匹配的任务契约，增量是证据失效治理，不是验证模型内部认知。

> **思考**：[Q03](../../plugins/tiger3807861189--j-space-cognition-suite/INSIGHT.md#research-q03) 摘要一致不能证明验证文件真实，一份虚构而未变的日志仍需独立事实核对；门控exit 0不代表工程任务已正确完成。

> **建议**：[Q05](../../plugins/tiger3807861189--j-space-cognition-suite/INSIGHT.md#research-q05) 未验证假设是在关键门槛增加可重放命令与独立抽样复跑，以真假/过期材料对照误接受和时间；不改善或成本更高则停止。

[查看完整分析](../../plugins/tiger3807861189--j-space-cognition-suite/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1391049410-root"></a>

## [Jev 决策插件](../../plugins/luobosibing2--dsh-jev-plugin/INSIGHT.md)

[![GitHub ★ 202](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=202&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/luobosibing2/dsh-jev-plugin)

> **用途**：需要在 DSH 输出前检查本轮要求的人，可以为使用 Todo 的任务评估第二判断路径。

> **亮点**：[Q01](../../plugins/luobosibing2--dsh-jev-plugin/INSIGHT.md#research-q01) 把报告审阅接到宿主生命周期，并为同轮有限补充保留可追溯记录。

> **思考**：[Q03](../../plugins/luobosibing2--dsh-jev-plugin/INSIGHT.md#research-q03) 复核没有读工件；独立的提权功能确实可能给出单次授权。

> **建议**：[Q05](../../plugins/luobosibing2--dsh-jev-plugin/INSIGHT.md#research-q05) 用独立工件验收验证额外判断是否减少任务遗漏。

[查看完整分析](../../plugins/luobosibing2--dsh-jev-plugin/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1211353708-root"></a>

## [Kimi Plugin CC](../../plugins/linxule--kimi-plugin-cc/INSIGHT.md)

[![GitHub ★ 43](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=43&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/linxule/kimi-plugin-cc) [![npm 30d 3,392](https://img.shields.io/static/v1?label=npm+30d&message=3%2C392&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/kimi-plugin-cc) [![最新发布 2026-11-07](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-07&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/kimi-plugin-cc)

> **用途**：经常需要在合并前复核小型 Git diff 的开发者，在宿主会话内发起第二轮审查并检查文件行号。

> **亮点**：[Q01](../../plugins/linxule--kimi-plugin-cc/INSIGHT.md#research-q01) 宿主可直接启动同一 diff 的复审，审查提示保存证据范围并返回文件行号。[Q03](../../plugins/linxule--kimi-plugin-cc/INSIGHT.md#research-q03) MCP 任务状态关联实际工作目录。

> **思考**：[Q02](../../plugins/linxule--kimi-plugin-cc/INSIGHT.md#research-q02) 安全边界依赖实际 Kimi 版本及受管钩子。[Q03](../../plugins/linxule--kimi-plugin-cc/INSIGHT.md#research-q03) 取消可能保留已做的编辑，钩子范围也无法覆盖所有内部子进程。

> **建议**：[Q04](../../plugins/linxule--kimi-plugin-cc/INSIGHT.md#research-q04) 将第二轮审查放进宿主会话可能减少整理 diff 的步骤并补足部分回归线索，需用同一 diff 记录真实发现与复核耗时。

[查看完整分析](../../plugins/linxule--kimi-plugin-cc/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1180401969-root"></a>

## [KimiX](../../plugins/sikao-engine--kimix/INSIGHT.md)

[![GitHub ★ 112](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=112&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Sikao-Engine/KimiX)

> **用途**：熟悉命令行的开发者可在受控工作区用模型辅助代码和文件任务，并自行核验结果。

> **亮点**：[Q01](../../plugins/sikao-engine--kimix/INSIGHT.md#research-q01) 和 [Q02](../../plugins/sikao-engine--kimix/INSIGHT.md#research-q02) 显示项目将命令行、SDK 和工具循环组合为脚本化代理工作流；实际效率和质量没有对照。

> **思考**：[Q03](../../plugins/sikao-engine--kimix/INSIGHT.md#research-q03) 的验证闸按调用分类且提醒有上限，不能证明测试成功；审批在 yolo 或 afk 下可自动通过。

> **建议**：[Q05](../../plugins/sikao-engine--kimix/INSIGHT.md#research-q05) 提出绑定检查结果与修改范围的未验证记录；若不减少误判或误拦过多则否定。

[查看完整分析](../../plugins/sikao-engine--kimix/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1371827207-root"></a>

## [Knit](../../plugins/polinnizhong--dsh-knit/INSIGHT.md)

[![GitHub ★ 48](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=48&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/PolinniZhong/dsh-knit) [![npm 30d 3,757](https://img.shields.io/static/v1?label=npm+30d&message=3%2C757&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-knit) [![最新发布 2026-10-31](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-31&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-knit)

> **用途**：维护多个文档与源码的 DSH 用户需要为当前任务定位可回读的关键文件和行号。[Q01](../../plugins/polinnizhong--dsh-knit/INSIGHT.md#research-q01)

> **亮点**：[Q01](../../plugins/polinnizhong--dsh-knit/INSIGHT.md#research-q01) [Q02](../../plugins/polinnizhong--dsh-knit/INSIGHT.md#research-q02) 把文档与代码的任务检索、分层和行号接入 DSH，让结果可按理由回到原文。

> **思考**：[Q03](../../plugins/polinnizhong--dsh-knit/INSIGHT.md#research-q03) 缺失可能由扫描预算或类型造成。混合可发送原查询和摘要，且纯语义项只能追加在相关层。面板的预览词法范围不足以证明符号链接边界。

> **建议**：[Q05](../../plugins/polinnizhong--dsh-knit/INSIGHT.md#research-q05) 用预先标注的任务比较有理由的结果与手工搜索，若减少打开次数并维持原文可核对性，才说明交接有增量。

[查看完整分析](../../plugins/polinnizhong--dsh-knit/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1421924264-root"></a>

## [Knowledge Canvas](../../plugins/neohotaru--dsh-knowledge-canvas/INSIGHT.md)

[![GitHub ★ 22](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=22&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/NeoHotaru/dsh-knowledge-canvas) [![npm 30d 1,631](https://img.shields.io/static/v1?label=npm+30d&message=1%2C631&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-knowledge-canvas) [![最新发布 2026-11-02](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-02&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-knowledge-canvas)

> **用途**：有重复运维动作的同一项目维护人员，需要在改文件前后对照已写的决策和记录。

> **亮点**：维护者在合成工程中标记两个写明何时适用的节点。[Q01](../../plugins/neohotaru--dsh-knowledge-canvas/INSIGHT.md#research-q01)

> **思考**：工具后的附加段由插件生成，虽然使用 user 角色，但来源为知识树，不能用于认定授权。节点审核标记另有写入及清除路径。[Q02](../../plugins/neohotaru--dsh-knowledge-canvas/INSIGHT.md#research-q02)

> **建议**：未验证假设：明确适用条件能减少反复指路时间。[Q03](../../plugins/neohotaru--dsh-knowledge-canvas/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/neohotaru--dsh-knowledge-canvas/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1339469423-root"></a>

## [lark-agent-bridge](../../plugins/bihangchi9-creator--lark-agent-bridge/INSIGHT.md)

[![GitHub ★ 34](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=34&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/bihangchi9-creator/lark-agent-bridge) [![npm 30d 811](https://img.shields.io/static/v1?label=npm+30d&message=811&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@bihangchi9/lark-agent-bridge) [![最新发布 2026-09-18](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-18&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@bihangchi9/lark-agent-bridge)

> **用途**：需要从专用飞书群查看或询问本地 DSH 的用户可用群消息触发隔离会话。

> **亮点**：[Q01](../../plugins/bihangchi9-creator--lark-agent-bridge/INSIGHT.md#research-q01) 的按群分流与会话适配把飞书消息、固定运行时及流式回复接成一条调用链。

> **思考**：[Q02](../../plugins/bihangchi9-creator--lark-agent-bridge/INSIGHT.md#research-q02) 的群授权对整个群生效；超时 dispose 不确认之前的副作用已撤回。

> **建议**：[Q03](../../plugins/bihangchi9-creator--lark-agent-bridge/INSIGHT.md#research-q03) 提出可回读的超时状态，检查群用户能否减少盲重试。

[查看完整分析](../../plugins/bihangchi9-creator--lark-agent-bridge/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1301161244-root"></a>

## [leantoken](../../plugins/morluto--leantoken/INSIGHT.md)

[![GitHub ★ 144](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=144&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/morluto/leantoken)

> **用途**：代码修改前需要在大仓库定位相关实现和证据。

> **亮点**：[Q01](../../plugins/morluto--leantoken/INSIGHT.md#research-q01) 把任务检索与有限上下文打包，帮助 Agent 决定下一步精读位置。

> **思考**：[Q02](../../plugins/morluto--leantoken/INSIGHT.md#research-q02) 预算会裁掉诊断或片段，覆盖与索引状态仍需核对。[Q03](../../plugins/morluto--leantoken/INSIGHT.md#research-q03) 作者结果限特定只读任务。

> **建议**：[Q03](../../plugins/morluto--leantoken/INSIGHT.md#research-q03) 在同一测试集比较总输入、必要证据覆盖和冷索引成本，判断何时启用。

[查看完整分析](../../plugins/morluto--leantoken/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1412857520-root"></a>

## [Ledger Memory](../../plugins/18477514055--dsh-ledger-memory/INSIGHT.md)

[![GitHub ★ 2](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/18477514055/dsh-ledger-memory) [![npm 30d 4,123](https://img.shields.io/static/v1?label=npm+30d&message=4%2C123&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ledger-memory) [![最新发布 2026-10-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ledger-memory)

> **用途**：持续跨会话推进同项目的用户可维护状态/卡片/交接并自动注入，合格接续仍核真实目标与文件，见 [Q01](../../plugins/18477514055--dsh-ledger-memory/INSIGHT.md#research-q01)。

> **亮点**：坏manifest/路径拒写、记忆根真实路径复核和实际stage判据，加上记忆接线提高可检查性，见 [Q01](../../plugins/18477514055--dsh-ledger-memory/INSIGHT.md#research-q01) 至 [Q03](../../plugins/18477514055--dsh-ledger-memory/INSIGHT.md#research-q03)。

> **思考**：grant不绑root/正文，主写与审计非事务，超大事件seq回读可缺整事件，V2仍默认stage；不能承诺无损或完整追责，见 [Q02](../../plugins/18477514055--dsh-ledger-memory/INSIGHT.md#research-q02) 与 [Q03](../../plugins/18477514055--dsh-ledger-memory/INSIGHT.md#research-q03)。

> **建议**：精确内容/版本授权、多资产收据与片内文本回读，故障矩阵若不能减少错写/遗漏则否定，见 [Q04](../../plugins/18477514055--dsh-ledger-memory/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/18477514055--dsh-ledger-memory/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1168980518-integrations-deepseek-harness"></a>

## [LintLang for DeepSeek Harness](../../plugins/hermes-labs-ai--lintlang--integrations-deepseek-harness/INSIGHT.md)

[![GitHub ★ 157](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=157&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/hermes-labs-ai/lintlang)

> **用途**：维护者可在变更代理指令前要求定向审查。[Q01](../../plugins/hermes-labs-ai--lintlang--integrations-deepseek-harness/INSIGHT.md#research-q01)

> **亮点**：集中版本、范围和解释约定，降低重复查阅成本。[Q01](../../plugins/hermes-labs-ai--lintlang--integrations-deepseek-harness/INSIGHT.md#research-q01)

> **思考**：联合审查需要显式选择，规则也可能漏掉改写后的冲突。[Q02](../../plugins/hermes-labs-ai--lintlang--integrations-deepseek-harness/INSIGHT.md#research-q02)

> **建议**：加入换词反例或可降低误读，若仍宣称全部一致则放弃。[Q03](../../plugins/hermes-labs-ai--lintlang--integrations-deepseek-harness/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/hermes-labs-ai--lintlang--integrations-deepseek-harness/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1331586818-root"></a>

## [LogicProbe](../../plugins/amethystluna--logicprobe/INSIGHT.md)

[![GitHub ★ 5](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=5&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/AmethystLuna/logicprobe) [![npm 30d 3,301](https://img.shields.io/static/v1?label=npm+30d&message=3%2C301&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-logicprobe) [![最新发布 2026-10-31](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-31&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-logicprobe)

> **用途**：能够核对代码和模型的开发者可用它审阅状态机、数据迁移和设计主张，并保留人工确认。

> **亮点**：[Q01](../../plugins/amethystluna--logicprobe/INSIGHT.md#research-q01) 与 [Q02](../../plugins/amethystluna--logicprobe/INSIGHT.md#research-q02) 显示它将模型检查、Skill 提示和报告比较接到同一会话；这不证明模型自动对应源码，也未验证实际节时。

> **思考**：[Q03](../../plugins/amethystluna--logicprobe/INSIGHT.md#research-q03) 显示未决、摘要和差异结论都有边界；同一发现从警告升级为错误可能不使增量判决失败，必须同时检查当前结果与 changed。[Q02](../../plugins/amethystluna--logicprobe/INSIGHT.md#research-q02) 的确认模式是提示，不应当作强制审批。

> **建议**：[Q05](../../plugins/amethystluna--logicprobe/INSIGHT.md#research-q05) 提出源码变化触发模型映射复核的未验证假设；用已知变更盲测，若无法提高识别率或成本超过收益则否定。

[查看完整分析](../../plugins/amethystluna--logicprobe/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1255217938-packages-dsh-loopx-plugin"></a>

## [LoopX for DSH](../../plugins/loopx-project--loopx--packages-dsh-loopx-plugin/INSIGHT.md)

[![GitHub ★ 6,830](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=6%2C830&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/loopx-project/loopx) [![npm 30d 1,222](https://img.shields.io/static/v1?label=npm+30d&message=1%2C222&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-loopx-plugin) [![最新发布 2026-11-25](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-25&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-loopx-plugin)

> **用途**：使用 LoopX 管理分轮工作，已将 Goal 与 DSH Agent 正确绑定的开发者，可在同一个会话推进下一待办，读回实际工作结果后再处理新轮。

> **亮点**：[Q01](../../plugins/loopx-project--loopx--packages-dsh-loopx-plugin/INSIGHT.md#research-q01) 经同一轮身份的授权和任务送回当前会话，用 pre-step 再次验证竞争消息。[Q02](../../plugins/loopx-project--loopx--packages-dsh-loopx-plugin/INSIGHT.md#research-q02) 已完成却欠选择的原轮进入有界恢复，目标启停动作带状态指纹。

> **思考**：[Q02](../../plugins/loopx-project--loopx--packages-dsh-loopx-plugin/INSIGHT.md#research-q02) 暂停是下一次续轮的调度决定，可能保留已认领或获准的本轮。若回执未知，操作者必须独立回读 Goal、DSH 会话事件和任务产出。

> **建议**：[Q05](../../plugins/loopx-project--loopx--packages-dsh-loopx-plugin/INSIGHT.md#research-q05) 分开显示 Goal 已停止接纳、当前原生轮已认领和原轮待恢复，可能降低操作者误把暂停当即时终止的比例。

[查看完整分析](../../plugins/loopx-project--loopx--packages-dsh-loopx-plugin/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333365124-npm"></a>

## [Martty](../../plugins/openma-ai--martty--npm/INSIGHT.md)

[![GitHub ★ 81](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=81&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/openma-ai/Martty) [![npm 30d 1,981](https://img.shields.io/static/v1?label=npm+30d&message=1%2C981&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/martty) [![最新发布 2026-10-17](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-17&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/martty)

> **用途**：[Q01](../../plugins/openma-ai--martty--npm/INSIGHT.md#research-q01) npm/DSH终端用户需要知道实际启动的painter、agent与profile，并能保存/移除配方。

> **亮点**：[Q03](../../plugins/openma-ai--martty--npm/INSIGHT.md#research-q03) owner绑定/请求映射和[Q02](../../plugins/openma-ai--martty--npm/INSIGHT.md#research-q02) 安装取消清理是实质接线；best-effort配置不等强会话策略。

> **思考**：[Q03](../../plugins/openma-ai--martty--npm/INSIGHT.md#research-q03) 配置重assert失败仍可发送prompt；关闭本地pool非远端强停止。[Q04](../../plugins/openma-ai--martty--npm/INSIGHT.md#research-q04) 动态JS及包安装需信任。

> **建议**：[Q05](../../plugins/openma-ai--martty--npm/INSIGHT.md#research-q05) 配置收敛收据门禁未实现，以拒绝/迟到回执下错模型和额外阻塞证伪。

[查看完整分析](../../plugins/openma-ai--martty--npm/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333365124-root"></a>

## [Martty](../../plugins/openma-ai--martty/INSIGHT.md)

[![GitHub ★ 81](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=81&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/openma-ai/Martty)

> **用途**：[Q01](../../plugins/openma-ai--martty/INSIGHT.md#research-q01) 终端开发者在一个界面管理多会话/排队/打断与工具结果；结果正确比界面完整更重要。

> **亮点**：[Q02](../../plugins/openma-ai--martty/INSIGHT.md#research-q02) 多会话控制、队列与诚实cancel结束状态是实质客户端贡献；[Q03](../../plugins/openma-ai--martty/INSIGHT.md#research-q03) 插件生命周期不等安全隔离。

> **思考**：[Q03](../../plugins/openma-ai--martty/INSIGHT.md#research-q03) 本地fs宽读/词法内写及动态JS不是沙盒；[Q02](../../plugins/openma-ai--martty/INSIGHT.md#research-q02) 取消和历史恢复不证明远端停止/判重。

> **建议**：[Q05](../../plugins/openma-ai--martty/INSIGHT.md#research-q05) 会话本地能力收据与真实路径授权是假设，需含取消后写入等反例验证。

[查看完整分析](../../plugins/openma-ai--martty/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335576026-root"></a>

## [Matt Pocock 技能集 DSH 适配](../../plugins/gongyijie85--mattpocock-skills-dsh/INSIGHT.md)

[![GitHub ★ 30](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=30&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/gongyijie85/mattpocock-skills-dsh) [![npm 30d 2,011](https://img.shields.io/static/v1?label=npm+30d&message=2%2C011&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/mattpocock-skills-dsh) [![最新发布 2026-09-30](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-30&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/mattpocock-skills-dsh)

> **用途**：面向已有 DSH 开发环境的软件开发者，把上游设计澄清、规格、测试和评审技能统一提供给 profile 内的 Agent；具体任务仍由模型、工具和用户共同完成。

> **亮点**：贡献是将上游技能通过host provider接入DSH，保存用户调用标记和目录资源基址；这是分发/适配增量，不是新执行引擎或上游方法原创。见 [Q01](../../plugins/gongyijie85--mattpocock-skills-dsh/INSIGHT.md#research-q01)、[Q02](../../plugins/gongyijie85--mattpocock-skills-dsh/INSIGHT.md#research-q02)。

> **思考**：关键限制是发现与可加载不等于具体工程可办结，部分技能会要求提交或外发；此外list仍读完整文件、读取错误可能静默缺席，不能将按需返回正文解释为完全免I/O或强权限门禁。见 [Q02](../../plugins/gongyijie85--mattpocock-skills-dsh/INSIGHT.md#research-q02)、[Q03](../../plugins/gongyijie85--mattpocock-skills-dsh/INSIGHT.md#research-q03)。

> **建议**：待验证方向是保留调用语义与相对资源的打包provider能否减少手工技能同步漂移；按 [Q05](../../plugins/gongyijie85--mattpocock-skills-dsh/INSIGHT.md#research-q05)用同模型任务对照失败引用、人工维护与合格交付，若冲突及返工增加则否定。

[查看完整分析](../../plugins/gongyijie85--mattpocock-skills-dsh/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1336488925-root"></a>

## [Matt Skills Deck](../../plugins/featherhunter--dsh-mattpocock-skills-deck/INSIGHT.md)

[![GitHub ★ 285](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=285&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/FeatherHunter/dsh-mattpocock-skills-deck)

> **用途**：在 DSH 里接续工单的开发者可从当前工作区浏览票和详情，并从会话交接入口继续处理。

> **亮点**：将工作区选择、票详情与会话交接组织为同一个宿主入口。权限和后端能力仍按具体 Tracker 返回。见 [Q01](../../plugins/featherhunter--dsh-mattpocock-skills-deck/INSIGHT.md#research-q01)、[Q02](../../plugins/featherhunter--dsh-mattpocock-skills-deck/INSIGHT.md#research-q02)。

> **思考**：统一界面不能把所有后端的操作和权限视为相同。GitHub 权限未知时还要回到原 Tracker 核对，写入不会因卸载自动撤销。见 [Q02](../../plugins/featherhunter--dsh-mattpocock-skills-deck/INSIGHT.md#research-q02)、[Q03](../../plugins/featherhunter--dsh-mattpocock-skills-deck/INSIGHT.md#research-q03)。

> **建议**：以同一组工单比较手工复制与面板交接，检验是否减少遗漏或重复认领，并同时记录人工排障。见 [Q04](../../plugins/featherhunter--dsh-mattpocock-skills-deck/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/featherhunter--dsh-mattpocock-skills-deck/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1426070939-root"></a>

## [MC Mods Dev Bridge](../../plugins/7starsseeker--mcmodsdevbridge/INSIGHT.md)

[![最新发布 2026-10-20](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-20&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/mcmodsdevbridge)

> **用途**：Minecraft 26.3 模组开发者在 AI 写完代码后仍需手工启动游戏、连接、op、操作 UI 和收集证据；基线是人工点测或单侧单元测试。合格结果是同一场景在目标 loader 的真实 server/client 上完成断言，保留日志、截图与 probe 响应，失败后进程和安装文件可清理。 详见[Q01](../../plugins/7starsseeker--mcmodsdevbridge/INSIGHT.md#research-q01)。

> **亮点**：相对人工点测，它把真实双端启动、交互、断言、证据和清理压成可调用流程，并从上游 Forge 1.20.1 扩到 26.3 三 loader。它提供验证基础设施而非测试设计；绿色只证明已写断言，声音、动画手感等仍需人工。 详见[Q03](../../plugins/7starsseeker--mcmodsdevbridge/INSIGHT.md#research-q03)。

> **思考**：最关键质疑是探针观察面是否代表玩家体验。HTTP probe 会改变被测环境，场景可能只验证探针可见状态而漏掉渲染、时序或 loader 特有问题；固定端口 39002 使客户端并发受限。环境包含游戏账号/安装、Java 25、loader 和大型进程，失败恢复成本高。 详见[Q04](../../plugins/7starsseeker--mcmodsdevbridge/INSIGHT.md#research-q04)。

> **建议**：未验证假设是为场景 DSL 加入“人类观察检查点”，在自动 probe 通过后只抽取无法数据化的声音/动画/UI 手感步骤，可显著压缩人工验收。最小实验选 20 个模组功能，对纯人工、纯 probe、混合检查点比较缺陷发现、人工分钟、假阳性与遗漏；混合组漏掉任何高严重度体验缺陷即削弱假设。 详见[Q08](../../plugins/7starsseeker--mcmodsdevbridge/INSIGHT.md#research-q08)。

[查看完整分析](../../plugins/7starsseeker--mcmodsdevbridge/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1253348207-root"></a>

## [MCP Hub DSH 插件](../../plugins/jiale-cheng-ning--mcp-hub/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/jiale-cheng-ning/mcp-hub)

> **用途**：同时维护多个 AI 客户端的工程人员需找出配置放在哪里、哪些条目需复核。

> **亮点**：[Q01](../../plugins/jiale-cheng-ning--mcp-hub/INSIGHT.md#research-q01) Cordis 注册三个会话工具，以会话工作区为范围调用独立 Rust 程序，输出经报告结构检查后按操作渲染。配置扫描与静态审计可用于查找文件范围内的登记状态和配置问题。

> **思考**：[Q02](../../plugins/jiale-cheng-ning--mcp-hub/INSIGHT.md#research-q02) 静态扫描与审计读取已知配置。主动检查会启动所选 stdio 服务或访问 HTTP 端点，需用户明确请求与可信配置。版本化报告限制条目，区分截断与不完整覆盖，桥接层丢弃 stderr。静态规则提示只支持人工复核。

> **建议**：[Q03](../../plugins/jiale-cheng-ning--mcp-hub/INSIGHT.md#research-q03) 在并存客户端环境中，版本化的结构化静态报告可能缩短首次排查。

[查看完整分析](../../plugins/jiale-cheng-ning--mcp-hub/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1373746790-root"></a>

## [MCP Manager Plus](../../plugins/appthin--dsh-mcp-manager-plus/INSIGHT.md)

[![GitHub ★ 36](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=36&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/appthin/dsh-mcp-manager-plus) [![npm 30d 4,313](https://img.shields.io/static/v1?label=npm+30d&message=4%2C313&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mcp-manager-plus) [![最新发布 2026-12-16](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-16&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mcp-manager-plus)

> **用途**：维护多个 MCP 服务时，用户希望修改名称又保留已有覆盖关系。

> **亮点**：编辑沿用原行标识，提交前验证文本，保存后重读列表。 [Q01](../../plugins/appthin--dsh-mcp-manager-plus/INSIGHT.md#research-q01) [Q02](../../plugins/appthin--dsh-mcp-manager-plus/INSIGHT.md#research-q02)

> **思考**：服务已保存不代表已挂载，缺工作目录时绑定守卫无法判定范围。 [Q02](../../plugins/appthin--dsh-mcp-manager-plus/INSIGHT.md#research-q02) [Q03](../../plugins/appthin--dsh-mcp-manager-plus/INSIGHT.md#research-q03)

> **建议**：分开显示写入回执和工具响应，可能减少误判。 [Q04](../../plugins/appthin--dsh-mcp-manager-plus/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/appthin--dsh-mcp-manager-plus/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1175756746-dsh-plugin"></a>

## [Mem9 for DSH](../../plugins/mem9-ai--mem9--dsh-plugin/INSIGHT.md)

[![GitHub ★ 1,238](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C238&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/mem9-ai/mem9) [![npm 30d 88](https://img.shields.io/static/v1?label=npm+30d&message=88&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@mem9/dsh-plugin) [![最新发布 2026-08-19](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-19&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@mem9/dsh-plugin)

> **用途**：开发者可在新会话查找之前讨论过的项目约定。[Q04](../../plugins/mem9-ai--mem9--dsh-plugin/INSIGHT.md#research-q04)

> **亮点**：自动筛选已完成轮次并按会话串行写入，减少手工摘录和重复事件提交。[Q02](../../plugins/mem9-ai--mem9--dsh-plugin/INSIGHT.md#research-q02)

> **思考**：末尾回复可能挤掉发起请求时的例外条件，轮次去重也早于写入成功。[Q02](../../plugins/mem9-ai--mem9--dsh-plugin/INSIGHT.md#research-q02)

> **建议**：可预留首条人工约束的空间，比较下一次回答会否少漏掉例外。[Q04](../../plugins/mem9-ai--mem9--dsh-plugin/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/mem9-ai--mem9--dsh-plugin/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1302496224-memory-adapters-dsh"></a>

## [Memmy Memory DSH 适配器](../../plugins/memtensor--memmy-agent--memory-adapters-dsh/INSIGHT.md)

[![GitHub ★ 2,383](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2%2C383&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/MemTensor/memmy-agent)

> **用途**：已有 Memmy 服务，常在新 DSH 会话重新交代项目约定的开发者。

> **亮点**：适配器把过去靠手工复制的历史查询接入模型步，并保留主动检索。检索和存储沿用 Memmy 服务。[Q02](../../plugins/memtensor--memmy-agent--memory-adapters-dsh/INSIGHT.md#research-q02)

> **思考**：默认安装生成另一套文件。这个私有适配器拿到助手事件后即消耗活动槽，读取成功也可能遇到写入授权不足。[Q01](../../plugins/memtensor--memmy-agent--memory-adapters-dsh/INSIGHT.md#research-q01) [Q03](../../plugins/memtensor--memmy-agent--memory-adapters-dsh/INSIGHT.md#research-q03)

> **建议**：等宿主确认最终轮次再提交，并让操作者看到服务写回回执，可能降低早取与漏写。这个设计仍需同任务验证。[Q03](../../plugins/memtensor--memmy-agent--memory-adapters-dsh/INSIGHT.md#research-q03) [Q04](../../plugins/memtensor--memmy-agent--memory-adapters-dsh/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/memtensor--memmy-agent--memory-adapters-dsh/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1014729376-apps-memos-local-plugin"></a>

## [MemOS Local Plugin](../../plugins/memtensor--memos--apps-memos-local-plugin/INSIGHT.md)

[![GitHub ★ 12,686](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=12%2C686&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/MemTensor/MemOS) [![npm 30d 37,131](https://img.shields.io/static/v1?label=npm+30d&message=37%2C131&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@memtensor/memos-local-plugin) [![最新发布 2026-12-19](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-19&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@memtensor/memos-local-plugin)

> **用途**：在 DSH 中反复处理同一项目并需要找回已确认约束的开发者，可用隔离数据检验自动召回。[Q01](../../plugins/memtensor--memos--apps-memos-local-plugin/INSIGHT.md#research-q01)

> **亮点**：[Q02](../../plugins/memtensor--memos--apps-memos-local-plugin/INSIGHT.md#research-q02) 将有界召回接到实际被接受的 DSH 输入。[Q03](../../plugins/memtensor--memos--apps-memos-local-plugin/INSIGHT.md#research-q03) 以会话队列承载较慢的捕获，这给同步问答和后台记忆分配了不同延迟预算。

> **思考**：[Q03](../../plugins/memtensor--memos--apps-memos-local-plugin/INSIGHT.md#research-q03) 中的后台提交没有成为下一轮的屏障，纠正可能未写入时已被下一轮查询。[Q04](../../plugins/memtensor--memos--apps-memos-local-plugin/INSIGHT.md#research-q04) 表明本地存储与模型及其他数据出口分属不同路径。

> **建议**：[Q06](../../plugins/memtensor--memos--apps-memos-local-plugin/INSIGHT.md#research-q06) 提出让关键纠正的写入结果可见，在预算内提示可能陈旧的召回。需与不等写入的现状比较误引和延时。

[查看完整分析](../../plugins/memtensor--memos--apps-memos-local-plugin/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1374007757-plugins-dsh-midscene-plugin"></a>

## [Midscene Bridge](../../plugins/fnosp--fnos-dsh--plugins-dsh-midscene-plugin/INSIGHT.md)

[![GitHub ★ 132](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=132&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/FNOSP/fnos-dsh) [![npm 30d 3,028](https://img.shields.io/static/v1?label=npm+30d&message=3%2C028&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@tnnevol/dsh-midscene) [![最新发布 2026-12-02](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-02&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@tnnevol/dsh-midscene)

> **用途**：已用 DSH 管理模型的开发者想让 Midscene 在自有应用的测试环境复用模型。

> **亮点**：[Q01](../../plugins/fnosp--fnos-dsh--plugins-dsh-midscene-plugin/INSIGHT.md#research-q01) 共享宿主模型管理，[Q02](../../plugins/fnosp--fnos-dsh--plugins-dsh-midscene-plugin/INSIGHT.md#research-q02) 依据自动化职责选择或继承适用模型。

> **思考**：[Q03](../../plugins/fnosp--fnos-dsh--plugins-dsh-midscene-plugin/INSIGHT.md#research-q03) 说明信任范围落在单一可信本机环境及实际选定 provider。

> **建议**：[Q04](../../plugins/fnosp--fnos-dsh--plugins-dsh-midscene-plugin/INSIGHT.md#research-q04) 复用配置可能降低受控界面测试接入时间，附带本机路由、截图和模型归因排查成本。

[查看完整分析](../../plugins/fnosp--fnos-dsh--plugins-dsh-midscene-plugin/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1336062434-root"></a>

## [Minecraft Dev](../../plugins/sikadi233-hub--minecraft-dev/INSIGHT.md)

[![GitHub ★ 41](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=41&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/sikadi233-hub/minecraft-dev) [![npm 30d 4,332](https://img.shields.io/static/v1?label=npm+30d&message=4%2C332&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/minecraft-dev) [![最新发布 2026-11-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/minecraft-dev)

> **用途**：面向同时维护多个 Minecraft 插件或模组模块、需要共享接口和注册资源的开发者。

> **亮点**：把共享接口、文件所有权与生命周期排序转换成可检查的项目材料。[Q02](../../plugins/sikadi233-hub--minecraft-dev/INSIGHT.md#research-q02)

> **思考**：缺清单时仍可继续合并，常规写入无事务，未解析诊断可能被结果摘要掩盖。[Q03](../../plugins/sikadi233-hub--minecraft-dev/INSIGHT.md#research-q03)

> **建议**：用两片虚拟项目与合成日志核对拒写、变更计划和漏诊断，估计相对手工的定位成本。[Q04](../../plugins/sikadi233-hub--minecraft-dev/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/sikadi233-hub--minecraft-dev/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334714311-root"></a>

## [Minke](../../plugins/lencx--minke/INSIGHT.md)

[![GitHub ★ 693](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=693&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/lencx/Minke)

> **用途**：Minke是独立Electron桌面客户端，内嵌DeepSeek Harness及产品overlay，不是装进已有DSH的一项npm插件。它面向需要把代码会话、文件、终端和浏览器放在同一窗口的开发者/知识工作者，合格结果是从对话到工具操作的上下文连贯且能人工接管，不是面板数量。相对原DSH加外部编辑器/浏览器，它把可见共享浏览器、文件终端和本地模型/远程入口组织进一个客户端；预设、Skill、子Agent和模型执行基础归属DSH，不能算Minke新代理引擎。作者明确当前源码与打包发行可能不同，所以本轮固定0.9.0源码不自动代表可下载版本。

> **亮点**：[Q01](../../plugins/lencx--minke/INSIGHT.md#research-q01)、[Q02](../../plugins/lencx--minke/INSIGHT.md#research-q02)增量在可见桌面工作区与私有浏览器桥；[Q03](../../plugins/lencx--minke/INSIGHT.md#research-q03)先关动作入场门和修订校验可借鉴，DSH代理基础与CDP归上游。

> **思考**：[Q03](../../plugins/lencx--minke/INSIGHT.md#research-q03)控制权不等于用户认证，接管不能撤销外部副作用；[Q04](../../plugins/lencx--minke/INSIGHT.md#research-q04)迁移整个客户端的负担可能大于局部便利，源码与发行包不能互认。

> **建议**：可提出未验证的窄范围适配假设：将当前私有IPC背后的可见浏览器控制权、revision和停止语义做成宿主可插拔能力，使已有DSH用户无需迁移整个客户端也能获得人机交接。相对通用浏览器MCP的差异候选是同屏接管及旧修订拒绝，而不是把CDP或owner字段当原创。现有实现强依赖Electron主进程、WebContents、overlay与生命周期，抽离会新增浏览器宿主分发、认证和数据维护成本；本次没有充分需求或替代比较，不能据代码可拆就认定值得生产。最小验证先找到五个经常人工接管网页任务的现有DSH用户，以原浏览器办法、现成可见浏览器工具和窄适配做同任务比较，观察接管后误继续、完成率与迁移意愿；若现成方案已足够或无人愿意配置宿主，就否定独立插件机会。 [Q05](../../plugins/lencx--minke/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/lencx--minke/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1224734286-root"></a>

## [MisakaNet](../../plugins/ikalus1988--misakanet/INSIGHT.md)

[![GitHub ★ 569](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=569&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Ikalus1988/MisakaNet) [![npm 30d 10,309](https://img.shields.io/static/v1?label=npm+30d&message=10%2C309&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/misakanet) [![最新发布 2026-11-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/misakanet)

> **用途**：开发者排查公开工具链错误，希望找到相同故障的来源和先前结论。

> **亮点**：公开故障经验可在 DSH 发现和深入读取，并有远端降级和异常标记。[Q01](../../plugins/ikalus1988--misakanet/INSIGHT.md#research-q01) [Q02](../../plugins/ikalus1988--misakanet/INSIGHT.md#research-q02)

> **思考**：界面可显示而工具未挂载，检索到的历史结果还需在当前环境核实。[Q01](../../plugins/ikalus1988--misakanet/INSIGHT.md#research-q01) [Q02](../../plugins/ikalus1988--misakanet/INSIGHT.md#research-q02) [Q03](../../plugins/ikalus1988--misakanet/INSIGHT.md#research-q03)

> **建议**：有出处的故障候选可降低公开问题定位时间，需对照错误率及复核成本。[Q04](../../plugins/ikalus1988--misakanet/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/ikalus1988--misakanet/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1441940319-root"></a>

## [MoA+](../../plugins/burns1028--moa-plus/INSIGHT.md)

[![GitHub ★ 496](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=496&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Burns1028/moa-plus)

> **用途**：为同一 DSH 项目中需要并行查证与协调交付的操作者提供原生会话分工。

> **亮点**：让 Worker 结果保留会话身份及回合出处并进入可恢复的协调投递；比只在协调文本中说完成多一条原生回执链。[Q01](../../plugins/burns1028--moa-plus/INSIGHT.md#research-q01) [Q02](../../plugins/burns1028--moa-plus/INSIGHT.md#research-q02)

> **思考**：派发未知与完成待消费都可能出现在中断边界，不能把派发回执或 Worker 结束等同结果已交付。宿主的版本兼容也须核实。[Q02](../../plugins/burns1028--moa-plus/INSIGHT.md#research-q02)

> **建议**：在协调界面分别标识未知分配与尚待消费的完成，可能降低重启后重复派发风险。[Q03](../../plugins/burns1028--moa-plus/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/burns1028--moa-plus/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1273324178-root"></a>

## [Mobius](../../plugins/nutshellai-tech--mobius/INSIGHT.md)

[![GitHub ★ 208](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=208&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/nutshellai-tech/mobius)

> **用途**：多项目维护者希望集中模型、Agent会话与设备工作记录；原办法多个CLI/Web人工汇总。合格结果需正确授权、可追溯投递与真实成果，ok或在线不等任务完成。

> **亮点**：[Q01](../../plugins/nutshellai-tech--mobius/INSIGHT.md#research-q01) 与 [Q02](../../plugins/nutshellai-tech--mobius/INSIGHT.md#research-q02) 将多项目成员、模型白名单、会话消息和不同Agent记录集中，降低人工跨终端跟踪的组织负担。此为工作台与适配层贡献，不把上游Agent编程或自进化演示当已验业务效果。

> **思考**：[Q02](../../plugins/nutshellai-tech--mobius/INSIGHT.md#research-q02) RPC超时不取消执行，失败／stop后setIdle不证进程树停止；[Q03](../../plugins/nutshellai-tech--mobius/INSIGHT.md#research-q03) download允许共享tmp/upload且词法路径非symlink隔离，模型限制仅新Session。正式团队接管须先解决授权、UNKNOWN结果和恢复，不能据JWT或界面角色承诺租户安全。

> **建议**：[Q04](../../plugins/nutshellai-tech--mobius/INSIGHT.md#research-q04) 从超时和空闲投影不一致推导稳定operation id、UNKNOWN与query/reconcile，可能减少重复副作用。以丢响应、重启和退出延迟比较重复/误空闲/恢复；不改善或锁死即否定，尚未实现不计贡献。

[查看完整分析](../../plugins/nutshellai-tech--mobius/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334569518-root"></a>

## [model-usage-plugin](../../plugins/aks1st--model-usage-plugin/INSIGHT.md)

[![GitHub ★ 7](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=7&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/AKS1st/model-usage-plugin) [![npm 30d 972](https://img.shields.io/static/v1?label=npm+30d&message=972&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/model-usage-plugin) [![最新发布 2026-09-14](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-14&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/model-usage-plugin)

> **用途**：面向在DSH Web混用多个模型/provider、希望知道token花在哪里和何时使用较多的个人开发者。它把模型用量、估算金额、趋势、工具频率和余额放在设置页，适合形成“哪种调用值得进一步核查”的线索。合格任务是把自有会话的实际usage准确归到模型/时间/来源，并清楚显示价格、套餐与汇率口径。

> **亮点**：把流usage、工具事件、去继承历史与显式套餐/价表/汇率控制接到同一设置页，减少手工整理；金额和工具指标不证明业务价值。详见[Q02](../../plugins/aks1st--model-usage-plugin/INSIGHT.md#research-q02)。

> **思考**：历史扫描在首个会话写日键后跳过同日其它会话，自动补齐不能据此视为完整；自定义余额地址会携带回退到的key，来源检查也只比hostname。未运行漏计或越权复现。详见[Q03](../../plugins/aks1st--model-usage-plugin/INSIGHT.md#research-q03)。

> **建议**：可探索逐会话/事件稳定ID账本与独立扫描watermark，再绑定价版本，比较漏计、重复、重启和资源负担；未实现。详见[Q06](../../plugins/aks1st--model-usage-plugin/INSIGHT.md#research-q06)。

[查看完整分析](../../plugins/aks1st--model-usage-plugin/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1174622182-root"></a>

## [Morning Star Harness](../../plugins/btspoony--mstar-harness/INSIGHT.md)

[![GitHub ★ 68](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=68&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/btspoony/mstar-harness)

> **用途**：需要跨会话组织开发计划、实现、审查和交付的团队可使用其工作流基础设施。

> **亮点**：[Q01](../../plugins/btspoony--mstar-harness/INSIGHT.md#research-q01) 与 [Q02](../../plugins/btspoony--mstar-harness/INSIGHT.md#research-q02) 将跨会话计划、共享命令和多宿主入口组织为开发流程；未证明比手工治理节时或减少缺陷。

> **思考**：[Q03](../../plugins/btspoony--mstar-harness/INSIGHT.md#research-q03) 表明 DSH 部分调度默认告警，输入异常或引擎失败存在允许并提示的退化路径；不能据此推断所有宿主动作被强制阻止。

> **建议**：[Q06](../../plugins/btspoony--mstar-harness/INSIGHT.md#research-q06) 提出绑定交付版本的 gate 覆盖与退化收据，需与现有日志比较误判和审核成本。

[查看完整分析](../../plugins/btspoony--mstar-harness/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1366469793-root"></a>

## [Multi-root Workspace](../../plugins/cherrchen--dsh-plugin-multi-root-workspace/INSIGHT.md)

[![GitHub ★ 41](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=41&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/cherrchen/dsh-plugin-multi-root-workspace) [![npm 30d 6,538](https://img.shields.io/static/v1?label=npm+30d&message=6%2C538&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@dsh-electron/dsh-plugin-multi-root-workspace) [![最新发布 2026-12-14](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-14&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@dsh-electron/dsh-plugin-multi-root-workspace)

> **用途**：前端开发者要参考同级接口仓库，同时把修改限定在已授权项目。

> **亮点**：把目录清单接入文件操作和沙箱范围，在同一会话维护不同目录的访问级别。[Q01](../../plugins/cherrchen--dsh-plugin-multi-root-workspace/INSIGHT.md#research-q01) [Q02](../../plugins/cherrchen--dsh-plugin-multi-root-workspace/INSIGHT.md#research-q02)

> **思考**：固定读写根可在只读会话中保持可写，其他插件自启进程也需另行确认。[Q02](../../plugins/cherrchen--dsh-plugin-multi-root-workspace/INSIGHT.md#research-q02)

> **建议**：同时展示登记与当前有效权限，观察跨仓操作前的权限误判是否减少。[Q03](../../plugins/cherrchen--dsh-plugin-multi-root-workspace/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/cherrchen--dsh-plugin-multi-root-workspace/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1331025830-root"></a>

## [Multica DSH Runtime](../../plugins/multica-ai--dsh-multica-runtime/INSIGHT.md)

[![GitHub ★ 77](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=77&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/multica-ai/dsh-multica-runtime)

> **用途**：需要以Multica daemon驱动DSH且能管理独立运行边界的集成者。

> **亮点**：[Q01](../../plugins/multica-ai--dsh-multica-runtime/INSIGHT.md#research-q01) 版本化单次协议与显式resume拒绝；[Q02](../../plugins/multica-ai--dsh-multica-runtime/INSIGHT.md#research-q02) 处理子任务唤醒后的静默。

> **思考**：[Q02](../../plugins/multica-ai--dsh-multica-runtime/INSIGHT.md#research-q02) drain失败不阻cancelled，EOF不取消；[Q03](../../plugins/multica-ai--dsh-multica-runtime/INSIGHT.md#research-q03) headless自动批准依赖可信调用方。

> **建议**：[Q04](../../plugins/multica-ai--dsh-multica-runtime/INSIGHT.md#research-q04) cleanup未知信号是否改善daemon资源回收需要故障对照。

[查看完整分析](../../plugins/multica-ai--dsh-multica-runtime/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1185828998-root"></a>

## [Odai](../../plugins/orziz--odai/INSIGHT.md)

[![GitHub ★ 119](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=119&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/orziz/odai)

> **用途**：希望代理依据明确目标、授权和证据完成开发任务的人，可以评估其治理技能和独立工具运行时。

> **亮点**：[Q01](../../plugins/orziz--odai/INSIGHT.md#research-q01) 和 [Q02](../../plugins/orziz--odai/INSIGHT.md#research-q02) 显示项目将治理规则与可执行工具门禁、可选路由组织在同一工程；效果仍取决于宿主和实际任务。

> **思考**：[Q03](../../plugins/orziz--odai/INSIGHT.md#research-q03) 的安装会修改宿主配置，传递只读参数不证明外部 CLI 已实际隔离；[Q02](../../plugins/orziz--odai/INSIGHT.md#research-q02) 的默认 skipped 命令不能冒充执行。

> **建议**：[Q05](../../plugins/orziz--odai/INSIGHT.md#research-q05) 提出跨宿主能力及实际执行凭据的未验证方案；若状态不可核实或负担过高则否定。

[查看完整分析](../../plugins/orziz--odai/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1185828998-dsh-plugin"></a>

## [odai-dsh-plugin](../../plugins/orziz--odai--dsh-plugin/INSIGHT.md)

[![GitHub ★ 119](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=119&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/orziz/odai) [![npm 30d 2,356](https://img.shields.io/static/v1?label=npm+30d&message=2%2C356&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/odai-dsh-plugin) [![最新发布 2026-10-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/odai-dsh-plugin)

> **用途**：希望在 DSH profile 内组织职责路由与治理的用户可观察本组件，见 [Q01](../../plugins/orziz--odai--dsh-plugin/INSIGHT.md#research-q01)。

> **亮点**：[Q01](../../plugins/orziz--odai--dsh-plugin/INSIGHT.md#research-q01) 与 [Q02](../../plugins/orziz--odai--dsh-plugin/INSIGHT.md#research-q02) 将共享运行时打包为 profile 级路由、只读工具限制和控制面；由共享源码提供的实现不归因给子包单独原创。

> **思考**：[Q03](../../plugins/orziz--odai--dsh-plugin/INSIGHT.md#research-q03) 的 guard 是可选注册、restrict 也可能缺失；控制中心 fetch 路由依赖宿主连接的鉴权，不能仅凭加载或配置宣称权限边界已生效。

> **建议**：[Q05](../../plugins/orziz--odai--dsh-plugin/INSIGHT.md#research-q05) 假设启动能力验证与实际保护状态展示可减少误信；尚未实现或验证。

[查看完整分析](../../plugins/orziz--odai--dsh-plugin/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1363525420-root"></a>

## [Oh My DSH](../../plugins/gulagala001--oh-my-dsh/INSIGHT.md)

[![GitHub ★ 50](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=50&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/gulagala001/oh-my-dsh)

> **用途**：长代码会话中反复读同一批源码的 DSH 维护者，希望减少输入内容并仍能回查关键证据。

> **亮点**：[Q01](../../plugins/gulagala001--oh-my-dsh/INSIGHT.md#research-q01) 和 [Q02](../../plugins/gulagala001--oh-my-dsh/INSIGHT.md#research-q02) 确认原文档案与工具结果缩减分层，可在同请求有完整基线时使用重复引用及精确差异。

> **思考**：[Q03](../../plugins/gulagala001--oh-my-dsh/INSIGHT.md#research-q03) 原文可读依赖存档、事件绑定和作用域。输入估算与实际费用不同。[Q04](../../plugins/gulagala001--oh-my-dsh/INSIGHT.md#research-q04) 根 bundle 扩大宿主变更范围，单独开关不等于全包退出。

> **建议**：[Q05](../../plugins/gulagala001--oh-my-dsh/INSIGHT.md#research-q05) 固定重复读取与一行变化，比较开关、原文回查及真实用量，可以验证缩减在具体任务的净价值。

[查看完整分析](../../plugins/gulagala001--oh-my-dsh/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1343815757-root"></a>

## [Oh My DSH Slim](../../plugins/ninipa--oh-my-dsh-slim/INSIGHT.md)

[![GitHub ★ 20](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=20&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ninipa/oh-my-dsh-slim) [![npm 30d 2,500](https://img.shields.io/static/v1?label=npm+30d&message=2%2C500&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/oh-my-dsh-slim) [![最新发布 2026-11-18](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-18&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/oh-my-dsh-slim)

> **用途**：需要并行代码阅读和独立复核的维护者可复用角色配置及后台安排。

> **亮点**：[Q01](../../plugins/ninipa--oh-my-dsh-slim/INSIGHT.md#research-q01) 的原生角色配置与 [Q03](../../plugins/ninipa--oh-my-dsh-slim/INSIGHT.md#research-q03) 可见工具门槛组织专家、MCP 和多席模式。

> **思考**：[Q02](../../plugins/ninipa--oh-my-dsh-slim/INSIGHT.md#research-q02) 的消息读回没有结算状态证明，[Q03](../../plugins/ninipa--oh-my-dsh-slim/INSIGHT.md#research-q03) 的提示也不能替代每个子任务真实确认。

> **建议**：[Q04](../../plugins/ninipa--oh-my-dsh-slim/INSIGHT.md#research-q04) 建议以结算收据拦截提前汇总，再同宿主现有通知做对照。

[查看完整分析](../../plugins/ninipa--oh-my-dsh-slim/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1330531961-root"></a>

## [Oh-DSH](../../plugins/hust-open-atom-club--oh-dsh/INSIGHT.md)

[![GitHub ★ 323](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=323&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/hust-open-atom-club/oh-dsh)

> **用途**：跨桌面、Web及SSH终端开发的DSH用户需要组织同一会话/插件状态；单端用户可先保留原入口。见[Q01](../../plugins/hust-open-atom-club--oh-dsh/INSIGHT.md#research-q01)。

> **亮点**：发行/表面契约整合与候选Profile预览/恢复减少接线；不证明真实任务效率。见[Q01](../../plugins/hust-open-atom-club--oh-dsh/INSIGHT.md#research-q01)。

> **思考**：共享不是三端同时可写；apply工具202/accepted只是排队，重启后需读snapshot与功能，Undo仅回退Profile不撤外部副作用。见[Q02](../../plugins/hust-open-atom-club--oh-dsh/INSIGHT.md#research-q02)。

> **建议**：未验证方向是用transactionId串联受理、重启ready和目标surface功能探针的最终变更回执；以202断连/启动失败比较误报与恢复时间，简单snapshot足够则止于轻量提示。见[Q05](../../plugins/hust-open-atom-club--oh-dsh/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/hust-open-atom-club--oh-dsh/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1379204512-root"></a>

## [oh-my-deepseekharness](../../plugins/1225sakura--oh-my-deepseekharness/INSIGHT.md)

[![GitHub ★ 14](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=14&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/1225Sakura/oh-my-deepseekharness) [![npm 30d 3,136](https://img.shields.io/static/v1?label=npm+30d&message=3%2C136&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@sakura12/oh-my-deepseekharness) [![最新发布 2026-10-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@sakura12/oh-my-deepseekharness)

> **用途**：DSH 用户希望把复杂任务拆分并委派给子代理。

> **亮点**：[Q01](../../plugins/1225sakura--oh-my-deepseekharness/INSIGHT.md#research-q01) 整合资产与路由，[Q02](../../plugins/1225sakura--oh-my-deepseekharness/INSIGHT.md#research-q02) 将决策接入宿主子代理。

> **思考**：[Q03](../../plugins/1225sakura--oh-my-deepseekharness/INSIGHT.md#research-q03) 路由日志发生在启动前且可能缺失，不能当成功执行证明。

> **建议**：[Q05](../../plugins/1225sakura--oh-my-deepseekharness/INSIGHT.md#research-q05) 假设关联派发到终态的脱敏记录有助区分失败；尚未验证。

[查看完整分析](../../plugins/1225sakura--oh-my-deepseekharness/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333125623-root"></a>

## [oh-my-dsh](../../plugins/laplaceyoung--oh-my-dsh/INSIGHT.md)

[![GitHub ★ 58](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=58&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/LaplaceYoung/oh-my-dsh)

> **用途**：已维护DSH并有单一扩展缺口的工程师，可挑包改造；根库非一个完整产品，合格结果是单包真实任务验收，见 [Q01](../../plugins/laplaceyoung--oh-my-dsh/INSIGHT.md#research-q01)。

> **亮点**：贡献是按扩展接缝拆分同行能力为可选包和测试素材，代表样本有真实服务调用；不把根包/作者数量当全部插件可用，见 [Q01](../../plugins/laplaceyoung--oh-my-dsh/INSIGHT.md#research-q01)至 [Q03](../../plugins/laplaceyoung--oh-my-dsh/INSIGHT.md#research-q03)。

> **思考**：报告存在、run complete、注册成功各不等于业务完成；研究可空源模板，tower无文件互斥/失败全收尾，guard缺服务可不挂，见 [Q02](../../plugins/laplaceyoung--oh-my-dsh/INSIGHT.md#research-q02)至 [Q04](../../plugins/laplaceyoung--oh-my-dsh/INSIGHT.md#research-q04)。

> **建议**：未验证方向是按宿主版本维护逐包退化/取消/业务验收资格台账，以三失败样本比较错误采用与维护负担，见 [Q05](../../plugins/laplaceyoung--oh-my-dsh/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/laplaceyoung--oh-my-dsh/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334023333-root"></a>

## [oh-my-dsh](../../plugins/amplifthq--oh-my-dsh/INSIGHT.md)

[![GitHub ★ 20](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=20&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/amplifthq/oh-my-dsh) [![npm 30d 479](https://img.shields.io/static/v1?label=npm+30d&message=479&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/oh-my-dsh) [![最新发布 2026-08-18](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-18&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/oh-my-dsh)

> **用途**：经常组装 DSH 开发环境的人，可用两个独立 profile 比较现有项目工作流。见 [Q01](../../plugins/amplifthq--oh-my-dsh/INSIGHT.md#research-q01)。

> **亮点**：把可运行组合、固定官方依赖和能力发现接到同一入口，变更动作由有所有者的提案承接。见 [Q01](../../plugins/amplifthq--oh-my-dsh/INSIGHT.md#research-q01) 和 [Q03](../../plugins/amplifthq--oh-my-dsh/INSIGHT.md#research-q03)。

> **思考**：profile 依赖就绪只确认入口；应用提案和整套升级都要读回实际结果，不能从审批或符号链接判定业务完成。见 [Q02](../../plugins/amplifthq--oh-my-dsh/INSIGHT.md#research-q02) 至 [Q04](../../plugins/amplifthq--oh-my-dsh/INSIGHT.md#research-q04)。

> **建议**：以实际生效模块、宿主版本及任务证据生成升级比对，检验是否缩短恢复与排查。见 [Q05](../../plugins/amplifthq--oh-my-dsh/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/amplifthq--oh-my-dsh/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1145914675-integrations-dsh"></a>

## [OMA for DeepSeek Harness](../../plugins/first-fluke--oh-my-agent--integrations-dsh/INSIGHT.md)

[![GitHub ★ 1,503](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C503&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/first-fluke/oh-my-agent)

> **用途**：已有 OMA 项目规则的 DSH 开发者可复用该规则，检查本地工作区的工具调用和回合收尾。

> **亮点**：复用 OMA 的项目规则时，拒绝可在工具体执行前生效，工具后与回合停止的失败反馈可以送入下一模型请求。[Q01](../../plugins/first-fluke--oh-my-agent--integrations-dsh/INSIGHT.md#research-q01) [Q02](../../plugins/first-fluke--oh-my-agent--integrations-dsh/INSIGHT.md#research-q02)

> **思考**：后置校验不能撤销已发生的副作用。停止校验上限用尽后仅记告警，读者仍需核对任务产物和独立验收。[Q02](../../plugins/first-fluke--oh-my-agent--integrations-dsh/INSIGHT.md#research-q02) [Q04](../../plugins/first-fluke--oh-my-agent--integrations-dsh/INSIGHT.md#research-q04)

> **建议**：将停止验证未解决状态附在回合结果可能减少把次限耗尽误判成通过。按同等任务观察新增状态能否降低误判而不过度阻塞。[Q06](../../plugins/first-fluke--oh-my-agent--integrations-dsh/INSIGHT.md#research-q06)

[查看完整分析](../../plugins/first-fluke--oh-my-agent--integrations-dsh/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1318562243-root"></a>

## [OPC-Nexus](../../plugins/h4dex--opc-nexus/INSIGHT.md)

[![GitHub ★ 239](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=239&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/h4dex/opc-nexus)

> **用途**：个人工作室／小公司的维护者希望从需求到多员工成果有统一项目、审批和验收责任；替代为单CLI加人工衔接。合格交付是可核文件与经确认验收的结果，非聊天完成文字。

> **亮点**：[Q01](../../plugins/h4dex--opc-nexus/INSIGHT.md#research-q01) 与 [Q02](../../plugins/h4dex--opc-nexus/INSIGHT.md#research-q02)显示把Hermes建议与Main权威状态分开，并把createTask、项目文件manifest与独立员工PASS门控连到桌面结果读取。相对单CLI人工对账，增加明确交接与交付控制；不把上游Agent能力或“verified”文件等同业务验收。

> **思考**：[Q02](../../plugins/h4dex--opc-nexus/INSIGHT.md#research-q02) gate仅计划任务强制，直达员工例外；PASS是身份／任务关系加前缀文本，没有绑定产物hash或实际检查记录。文件时间窗和SHA清单只证候选存在，不证归属和正确性；[Q03](../../plugins/h4dex--opc-nexus/INSIGHT.md#research-q03)完整多员工闭环仍未完成，不能据治理文案接管业务。

> **建议**：[Q04](../../plugins/h4dex--opc-nexus/INSIGHT.md#research-q04)从manifest hash和文本PASS之间的缺口推导验收绑定产物版本，可能降低陈旧PASS放行。用验收后改文件、重跑与并发修改试验；陈旧放行未降或误阻断代价超收益则否定，尚未实现不计当前贡献。

[查看完整分析](../../plugins/h4dex--opc-nexus/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1276135867-root"></a>

## [open-record-replay](../../plugins/humblebanana--open-record-replay/INSIGHT.md)

[![GitHub ★ 148](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=148&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/humblebanana/open-record-replay) [![npm 30d 53](https://img.shields.io/static/v1?label=npm+30d&message=53&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/open-record-replay) [![最新发布 2026-06-23](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-06-23&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/open-record-replay)

> **用途**：桌面流程包含菜单、拖拽或多个应用，文字难以交代步骤。

> **亮点**：[Q01](../../plugins/humblebanana--open-record-replay/INSIGHT.md#research-q01) 将桌面操作留下结构化证据，便于宿主技能工具读取。

> **思考**：[Q02](../../plugins/humblebanana--open-record-replay/INSIGHT.md#research-q02) 打包复制原始证据，质量校验与隐私预览需要另做。

> **建议**：[Q03](../../plugins/humblebanana--open-record-replay/INSIGHT.md#research-q03) 分离受控原件与人工确认的分享副本，比较泄露和复现。

[查看完整分析](../../plugins/humblebanana--open-record-replay/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1147866277-root"></a>

## [OpenBitFun Agent 工作区](../../plugins/gcwing--openbitfun/INSIGHT.md)

[![GitHub ★ 3,986](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3%2C986&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/openBitFun/OpenBitFun)

> **用途**：使用常开开发主机的操作者希望从另一设备查看任务进度、处理一次审批，并回到原会话继续工作。

> **亮点**：DSH 接入复用已安装宿主，桥接会话重开与选定工具审批。跨设备视图按游标恢复主机事件，减少手工找日志和重新打开上下文的环节。见 [Q01](../../plugins/gcwing--openbitfun/INSIGHT.md#research-q01) 至 [Q03](../../plugins/gcwing--openbitfun/INSIGHT.md#research-q03)。

> **思考**：界面回放经过筛选，活跃与归档重载的目录校验不同。断线丢失确认时，目标操作仍可能已经完成。见 [Q02](../../plugins/gcwing--openbitfun/INSIGHT.md#research-q02) 与 [Q03](../../plugins/gcwing--openbitfun/INSIGHT.md#research-q03)。

> **建议**：将操作收据与目标状态绑定，可能减少重连后误判和重复操作。通过同一批可回滚任务对照故障后的人工回读时间及误写次数。见 [Q05](../../plugins/gcwing--openbitfun/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/gcwing--openbitfun/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1350368388-packages-plugin"></a>

## [opencode2dsh](../../plugins/fishbottle7--opencode2dsh--packages-plugin/INSIGHT.md)

[![GitHub ★ 388](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=388&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/FishBottle7/opencode2dsh) [![npm 30d 14,534](https://img.shields.io/static/v1?label=npm+30d&message=14%2C534&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@opencode2dsh/dsh-plugin) [![最新发布 2026-10-20](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-20&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@opencode2dsh/dsh-plugin)

> **用途**：已有 DSH 会话的开发者希望在同一工具和对话界面选择 OpenCode Zen 模型。[Q01](../../plugins/fishbottle7--opencode2dsh--packages-plugin/INSIGHT.md#research-q01)

> **亮点**：把 OpenCode Zen 的模型目录和两类流协议接入 DSH，并在兼容范围内处理无内容中断及纯推理耗尽场景。[Q01](../../plugins/fishbottle7--opencode2dsh--packages-plugin/INSIGHT.md#research-q01) [Q03](../../plugins/fishbottle7--opencode2dsh--packages-plugin/INSIGHT.md#research-q03)

> **思考**：目录探测通过仍可能遇到 429 或实际调用拒绝，且无内容中断不证明请求未被远端接收。委派还会留下独立凭据副本。[Q02](../../plugins/fishbottle7--opencode2dsh--packages-plugin/INSIGHT.md#research-q02) [Q03](../../plugins/fishbottle7--opencode2dsh--packages-plugin/INSIGHT.md#research-q03) [Q04](../../plugins/fishbottle7--opencode2dsh--packages-plugin/INSIGHT.md#research-q04)

> **建议**：待验证方向是分开展示探测结果、真实请求状态和中断后的未知结果，观察能否降低误重试及漏查副作用。[Q05](../../plugins/fishbottle7--opencode2dsh--packages-plugin/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/fishbottle7--opencode2dsh--packages-plugin/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1223170290-root"></a>

## [OpenDesign](../../plugins/nexu-io--open-design/INSIGHT.md)

[![GitHub ★ 106,098](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=106%2C098&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/nexu-io/open-design)

> **用途**：[Q01](../../plugins/nexu-io--open-design/INSIGHT.md#research-q01) 面向已有编码 Agent 的设计开发者，将一份 brief 做成可预览 HTML，并在同项目接续修改；结果须由人核对设计要求与版本。

> **亮点**：[Q01](../../plugins/nexu-io--open-design/INSIGHT.md#research-q01) 至 [Q04](../../plugins/nexu-io--open-design/INSIGHT.md#research-q04) 的贡献是把设计者的 Agent 运行、可定位制品及评论交接意图放进同项目，并提供实际会话匹配、有限发布门和 revision 条件 ACK。相比手工传文件/截图，它为交接提供结构与恢复位置；不是全新模型或自动设计验收，也没有证明所有云协作可用。

> **思考**：[Q02](../../plugins/nexu-io--open-design/INSIGHT.md#research-q02) 的 completed 含 max-tokens，[Q03](../../plugins/nexu-io--open-design/INSIGHT.md#research-q03) 的 body 与 manifest 分开写，[Q04](../../plugins/nexu-io--open-design/INSIGHT.md#research-q04) 的单条 Vela 弱回执仍能消费队列：客户端状态能否可靠对应可打开、版本一致且远端可读的交付？现有门禁只覆盖具体链路，不能将未运行的缺口写成已发生丢失，也不能把 delivered 当接收或验收。

> **建议**：[Q06](../../plugins/nexu-io--open-design/INSIGHT.md#research-q06) 提议把运行终态、制品字节、远端读回与人的验收分别绑定同一版本，先用截断、半写和空回执故障与人工清单比较；若状态辨别及恢复不优于清单或代价更大，就放弃。候选尚未实现或验证。

[查看完整分析](../../plugins/nexu-io--open-design/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1350419329-root"></a>

## [OrcaReplay](../../plugins/continuum-ai-corp--orcareplay/INSIGHT.md)

[![GitHub ★ 287](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=287&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Continuum-AI-Corp/OrcaReplay)

> **用途**：已有Agent故障调试需求的开发者可在隔离项目中记录模型请求、工具结果和文件变化，用于回放和分叉分析，详见 [Q01](../../plugins/continuum-ai-corp--orcareplay/INSIGHT.md#research-q01)。

> **亮点**：以外部代理、适配器及文件checkpoint组织同一份可读录制，再用匹配游标承接严格回放和新模型分叉；未匹配与近似匹配明确留痕，能帮助区分录制重现与新调用，见 [Q01](../../plugins/continuum-ai-corp--orcareplay/INSIGHT.md#research-q01) 和 [Q02](../../plugins/continuum-ai-corp--orcareplay/INSIGHT.md#research-q02)。

> **思考**：模型回放仍真实执行Agent工具，默认文件恢复也不撤销外部副作用；MCP原件与文件快照还有敏感内容边界。旧字节一致不能证明新模型更好，compare未提供verify时的pass也可能只代表进程退出成功，见 [Q02](../../plugins/continuum-ai-corp--orcareplay/INSIGHT.md#research-q02) 与 [Q03](../../plugins/continuum-ai-corp--orcareplay/INSIGHT.md#research-q03)。

> **建议**：可探索逐次列明模型、工具、文件与外部状态冻结范围的回放覆盖清单，把verify和覆盖共同作为模型比较资格。它尚未实现验证，同模型重复/跨模型/外部状态变化对照仍不能解释差异时应否定，见 [Q04](../../plugins/continuum-ai-corp--orcareplay/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/continuum-ai-corp--orcareplay/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1133901637-root"></a>

## [Ouroboros](../../plugins/q00--ouroboros/INSIGHT.md)

[![GitHub ★ 6,332](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=6%2C332&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Q00/ouroboros)

> **用途**：开发者收到含糊的修复或功能请求，需要把讨论变成有留档的规格并逐条验收。

> **亮点**：[Q01](../../plugins/q00--ouroboros/INSIGHT.md#research-q01) 与 [Q03](../../plugins/q00--ouroboros/INSIGHT.md#research-q03) 核对了固定规格、执行证据和模型否决的职责。访谈产物能与验收记录关联，机械缺证据有单独状态。

> **思考**：[Q03](../../plugins/q00--ouroboros/INSIGHT.md#research-q03) 共享项目检查覆盖哪些条款，哪些条款仍缺专属机器证据？[Q04](../../plugins/q00--ouroboros/INSIGHT.md#research-q04) 评估命令能否在可控的运行环境中执行？

> **建议**：[Q05](../../plugins/q00--ouroboros/INSIGHT.md#research-q05) 使用按条款设计的反例，可能提升对不符合规格改动的区分力，效果取决于检查覆盖与维护成本。

[查看完整分析](../../plugins/q00--ouroboros/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1128708803-root"></a>

## [Perfect Web Clone](../../plugins/ericshang98--perfect-web-clone/INSIGHT.md)

[![GitHub ★ 276](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=276&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ericshang98/Perfect-Web-Clone)

> **用途**：前端从受控网页复刻React并查看分区残差；需求强度未验证，见[Q01](../../plugins/ericshang98--perfect-web-clone/INSIGHT.md#research-q01)。

> **亮点**：分区证据/采集完整性、量化工具和残差交接组合；真实工具caller/callee已核，完整能力/活动步骤见[Q01](../../plugins/ericshang98--perfect-web-clone/INSIGHT.md#research-q01)，度量边界见[Q02](../../plugins/ericshang98--perfect-web-clone/INSIGHT.md#research-q02)。

> **思考**：CLI/DSH逐次进程无法继承内存sandbox；分区平均ok允许未评分或单项红，不能当完整交付，见[Q02](../../plugins/ericshang98--perfect-web-clone/INSIGHT.md#research-q02)。

> **建议**：先修生命周期/门结果语义，再验证固定产物与必需状态的交付核验接口；相对已有Skill增量、对照/指标/停止条件见[Q04](../../plugins/ericshang98--perfect-web-clone/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/ericshang98--perfect-web-clone/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1321152436-root"></a>

## [phi](../../plugins/pulseaiclub--phi/INSIGHT.md)

[![GitHub ★ 809](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=809&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/pulseaiclub/phi)

> **用途**：配置多个MCP服务的终端开发者，可按任务逐步发现与调用少数工具；本次不覆盖独立客户端全部编码与扩展功能。

> **亮点**：[Q01](../../plugins/pulseaiclub--phi/INSIGHT.md#research-q01) 和 [Q02](../../plugins/pulseaiclub--phi/INSIGHT.md#research-q02) 支持把工具发现与调用接入既有文件工具命名空间，并保留权限链；这是具体集成增量，不宣称渐进发现首创或总费用已降低。

> **思考**：[Q02](../../plugins/pulseaiclub--phi/INSIGHT.md#research-q02) 核实autopilot源码把Ask转Deny，与README表格冲突；[Q03](../../plugins/pulseaiclub--phi/INSIGHT.md#research-q03) 显示--tools不能单独禁止MCP。少量静态定义并不证明正确发现、完整授权或远端副作用可撤销。

> **建议**：[Q04](../../plugins/pulseaiclub--phi/INSIGHT.md#research-q04) 提出按任务仅前载高频工具的混合策略，和当前零schema及全量前载比较；若没有降低完整负担或缓存失效增加错误，就否定该新增方案。

[查看完整分析](../../plugins/pulseaiclub--phi/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335660277-root"></a>

## [PictureReader](../../plugins/jing-hy--picturereader/INSIGHT.md)

[![GitHub ★ 36](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=36&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/jing-hy/picturereader) [![npm 30d 3,124](https://img.shields.io/static/v1?label=npm+30d&message=3%2C124&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/picturereader) [![最新发布 2026-09-11](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-11&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/picturereader)

> **用途**：需要在文本模型的 DSH 会话中核对截图和文档的开发者。

> **亮点**：为文本模型接入图片入口，并将 OCR、视觉桥接及文档转换放在同一会话。[Q01](../../plugins/jing-hy--picturereader/INSIGHT.md#research-q01) [Q02](../../plugins/jing-hy--picturereader/INSIGHT.md#research-q02)

> **思考**：privacy 对 vision_analyze 的 VLM 有硬门槛，孪生流在转换抛错时仍会传原消息；临时文件和输出路径需验证。[Q01](../../plugins/jing-hy--picturereader/INSIGHT.md#research-q01) [Q03](../../plugins/jing-hy--picturereader/INSIGHT.md#research-q03)

> **建议**：为文本模型在附件转换失败时停住原图转发并明确给出补救，可能减少异常出站。[Q04](../../plugins/jing-hy--picturereader/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/jing-hy--picturereader/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1336793734-root"></a>

## [Pilot Harness](../../plugins/op7418--pilot-harness/INSIGHT.md)

[![GitHub ★ 281](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=281&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/op7418/pilot-harness)

> **用途**：DSH用户在聊天旁查看工作区并把相对路径放入草稿；本轮核桌面、模型/Loop与Files代表链，见 [Q01](../../plugins/op7418--pilot-harness/INSIGHT.md#research-q01) 至 [Q03](../../plugins/op7418--pilot-harness/INSIGHT.md#research-q03)。

> **亮点**：桌面托管与声明式Provider组合、可独立使用的主题/Files等插件结构；本轮证实Files目标目录/草稿/变更主链，不外推所有自定义模块，见 [Q03](../../plugins/op7418--pilot-harness/INSIGHT.md#research-q03)。

> **思考**：Host根约束不等UI意图归属；异步旧回包及check-then-rename需核，模型catalog/进程ready不等任务完成，退出也有平台差异，见 [Q02](../../plugins/op7418--pilot-harness/INSIGHT.md#research-q02) 至 [Q04](../../plugins/op7418--pilot-harness/INSIGHT.md#research-q04)。

> **建议**：相对已有workspace/path检查增加读回包代次/目标绑定和rename前置状态/未知写结果对账，先复现再测错对象/字节与工时，见 [Q05](../../plugins/op7418--pilot-harness/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/op7418--pilot-harness/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334504487-root"></a>

## [Plan Lattice](../../plugins/1052326311--dsh-plan-lattice/INSIGHT.md)

[![GitHub ★ 3](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/1052326311/dsh-plan-lattice)

> **用途**：长任务经上下文替换后仍需沿用已批准计划、人类要求和已返回委派结果；高风险写入可显式启用完整控制。

> **亮点**：把 DSH 自有 Session/plan/委派事实在真实 surface 替换后有界回填，避免创建第二个自动计划器；显式模式把契约、目标事实与受保护变更绑定，详见[Q01](../../plugins/1052326311--dsh-plan-lattice/INSIGHT.md#research-q01)、[Q02](../../plugins/1052326311--dsh-plan-lattice/INSIGHT.md#research-q02)。

> **思考**：默认 auto 不装写入门禁，显式模式也仅守护列名工具且外部副作用依赖 adapter；12/12 是手工设计机制样本，V17/V18/V20 不支持通用提升，详见[Q02](../../plugins/1052326311--dsh-plan-lattice/INSIGHT.md#research-q02)、[Q03](../../plugins/1052326311--dsh-plan-lattice/INSIGHT.md#research-q03)。

> **建议**：已有实现已过滤隐藏来源、保成功计划/前台最近3项并按maxContextBytes降级；进一步可研究在合格候选内部按当前子任务需求提供来源引用/缺口、必要时回退原投影。若遗漏权威或增加错续写则反证。此方向尚未实现，详见[Q03](../../plugins/1052326311--dsh-plan-lattice/INSIGHT.md#research-q03)。

[查看完整分析](../../plugins/1052326311--dsh-plan-lattice/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1432270473-root"></a>

## [Plugin Fast Adapt](../../plugins/taxueseek--plugin-fast-adapt/INSIGHT.md)

[![GitHub ★ 50](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=50&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/taxueseek/plugin-fast-adapt) [![npm 30d 4,185](https://img.shields.io/static/v1?label=npm+30d&message=4%2C185&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/plugin-fast-adapt) [![最新发布 2026-11-25](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-25&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/plugin-fast-adapt)

> **用途**：插件维护者需要验证宿主接口或插件升级是否影响现有功能。

> **亮点**：[Q01](../../plugins/taxueseek--plugin-fast-adapt/INSIGHT.md#research-q01) 保留指南命中出处，形成可回查的静态线索。[Q03](../../plugins/taxueseek--plugin-fast-adapt/INSIGHT.md#research-q03) 运行分阶段记录和判定。

> **思考**：[Q02](../../plugins/taxueseek--plugin-fast-adapt/INSIGHT.md#research-q02) 模拟上下文仍会执行插件，覆盖度不同于实际宿主。[Q03](../../plugins/taxueseek--plugin-fast-adapt/INSIGHT.md#research-q03) 退出码不能代替覆盖检查。

> **建议**：[Q04](../../plugins/taxueseek--plugin-fast-adapt/INSIGHT.md#research-q04) 保持相同真宿主验收，比较加静态工具后定位时间和误报。

[查看完整分析](../../plugins/taxueseek--plugin-fast-adapt/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333152408-packages-plugins-plugin-manager"></a>

## [Plugin Manager](../../plugins/whyihaveyou--dsh-suite--packages-plugins-plugin-manager/INSIGHT.md)

[![GitHub ★ 64](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=64&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/whyihaveyou/dsh-suite) [![npm 30d 1,244](https://img.shields.io/static/v1?label=npm+30d&message=1%2C244&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@dsh-suite/plugin-manager) [![最新发布 2026-09-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@dsh-suite/plugin-manager)

> **用途**：DSH Web用户从查找插件到确认安装/管理更新，见 [Q01](../../plugins/whyihaveyou--dsh-suite--packages-plugins-plugin-manager/INSIGHT.md#research-q01)。

> **亮点**：[Q01](../../plugins/whyihaveyou--dsh-suite--packages-plugins-plugin-manager/INSIGHT.md#research-q01) 将发现、确认、真实日志和已装/更新集中到Web面板；[Q02](../../plugins/whyihaveyou--dsh-suite--packages-plugins-plugin-manager/INSIGHT.md#research-q02) Host缓存和压缩减少重复目录传输。兼容徽章是外部元数据，不等于本机已验。

> **思考**：[Q03](../../plugins/whyihaveyou--dsh-suite--packages-plugins-plugin-manager/INSIGHT.md#research-q03) 断流自动重发安装且Host无幂等/锁，原操作结果未知时可能并发副作用；仅包在盘可标mounted，timeout也不证明后代停止。便利界面尚缺可靠事务状态。

> **建议**：[Q05](../../plugins/whyihaveyou--dsh-suite--packages-plugins-plugin-manager/INSIGHT.md#research-q05) 未验证的持久operation、profile串行、流重连与分层验收，可用断流/并发/未挂载在盘包反例推翻。

[查看完整分析](../../plugins/whyihaveyou--dsh-suite--packages-plugins-plugin-manager/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333152408-packages-plugins-plugin-team-board"></a>

## [plugin-team-board](../../plugins/whyihaveyou--dsh-suite--packages-plugins-plugin-team-board/INSIGHT.md)

[![GitHub ★ 64](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=64&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/whyihaveyou/dsh-suite) [![npm 30d 1,037](https://img.shields.io/static/v1?label=npm+30d&message=1%2C037&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@dsh-suite/plugin-team-board) [![最新发布 2026-08-30](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-30&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@dsh-suite/plugin-team-board)

> **用途**：同一DSH进程内的协作者可共享结构化任务和三列视图，但任务完成仍需另行验收。[Q01](../../plugins/whyihaveyou--dsh-suite--packages-plugins-plugin-team-board/INSIGHT.md#research-q01)

> **亮点**：共同服务把跨agent的主题、负责人、状态和依赖ID变为可查询对象，工具与界面共享同一状态，是相对文字交接的具体增量；不承诺自动调度或首创。[Q01](../../plugins/whyihaveyou--dsh-suite--packages-plugins-plugin-team-board/INSIGHT.md#research-q01)

> **思考**：认领可被后写覆盖，持久化错误被吞且全HOME共用文件；返回成功不等于排他获得任务或重启后仍保留，不能用于重要任务的可靠分派。[Q03](../../plugins/whyihaveyou--dsh-suite--packages-plugins-plugin-team-board/INSIGHT.md#research-q03)

> **建议**：带版本更新、原子文件替换和显式写错响应可能使冲突与恢复可核对；应比较双认领和中断轨迹，若仍误报成功或负担过高则放弃。这是未实现设计。[Q04](../../plugins/whyihaveyou--dsh-suite--packages-plugins-plugin-team-board/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/whyihaveyou--dsh-suite--packages-plugins-plugin-team-board/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335596504-root"></a>

## [Ponytail DSH 精简审查技能](../../plugins/gongyijie85--dsh-ponytail/INSIGHT.md)

[![GitHub ★ 25](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=25&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/gongyijie85/dsh-ponytail) [![npm 30d 2,485](https://img.shields.io/static/v1?label=npm+30d&message=2%2C485&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ponytail-skills) [![最新发布 2026-11-18](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-18&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ponytail-skills)

> **用途**：需要反复审查过度工程的 DSH 维护者可在已有助手中使用专题规则。

> **亮点**：把可复用专题规则接入宿主并可按需查看。[Q01](../../plugins/gongyijie85--dsh-ponytail/INSIGHT.md#research-q01)

> **思考**：发现成功和模型正确执行规则需要分别核对。[Q02](../../plugins/gongyijie85--dsh-ponytail/INSIGHT.md#research-q02)

> **建议**：同输入对照，可测实际输出与人工复核时间。[Q03](../../plugins/gongyijie85--dsh-ponytail/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/gongyijie85--dsh-ponytail/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1340773604-root"></a>

## [PTC Plus](../../plugins/muyuanjin--dsh-ptc-plus/INSIGHT.md)

[![GitHub ★ 27](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=27&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/muyuanjin/dsh-ptc-plus) [![npm 30d 3,869](https://img.shields.io/static/v1?label=npm+30d&message=3%2C869&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ptc-plus) [![最新发布 2026-11-14](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-14&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ptc-plus)

> **用途**：需要在多轮会话重用中间计算状态的开发者，可以通过该插件把操作归到同一个宿主运行空间。补丁分别装配原始服务隔离、桥接提供方和根模块。桥接发布的声明仍以原始提供方能力为来源，包括是否保留状态。它增加了会话状态组织与宿主能力衔接，不会凭注册额外提供操作系统级隔离。合格结果需要当前会话实际见到预期中间状态。

> **亮点**：[Q01](../../plugins/muyuanjin--dsh-ptc-plus/INSIGHT.md#research-q01) 与 [Q02](../../plugins/muyuanjin--dsh-ptc-plus/INSIGHT.md#research-q02) 表明其在宿主原生执行上增加会话衔接与负责人代际。

> **思考**：[Q02](../../plugins/muyuanjin--dsh-ptc-plus/INSIGHT.md#research-q02) 运行形态切换可能使旧状态失效，不能保证自动迁移。

> **建议**：[Q04](../../plugins/muyuanjin--dsh-ptc-plus/INSIGHT.md#research-q04) 将执行负责方与状态代际并列展示，可能减少误复用。

[查看完整分析](../../plugins/muyuanjin--dsh-ptc-plus/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1278843763-root"></a>

## [QA Skills](../../plugins/fishzjp--qa-skills/INSIGHT.md)

[![GitHub ★ 60](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=60&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/fishzjp/qa-skills)

> **用途**：供已有Agent、测试环境和工具的开发/QA团队，把一个明确需求转成可复核策略、用例和真实运行报告；仅方法文本不代表测试系统已运行。

> **亮点**：[Q01](../../plugins/fishzjp--qa-skills/INSIGHT.md#research-q01)、[Q02](../../plugins/fishzjp--qa-skills/INSIGHT.md#research-q02)支持将既有测试方法组织成12任务技能与core、阶段产物和机械门槛。贡献在流程与证据衔接，不是新测试引擎或自动保证缺陷检出。

> **思考**：[Q02](../../plugins/fishzjp--qa-skills/INSIGHT.md#research-q02)、[Q03](../../plugins/fishzjp--qa-skills/INSIGHT.md#research-q03)说明文件、Schema和路径存在不证明测试真实有效；重要语义仍需人工/Agent回原件。安装多目录切换非原子，外部工具和账号也不会随技能安装齐备。

> **建议**：[Q04](../../plugins/fishzjp--qa-skills/INSIGHT.md#research-q04)提出未验证的需求风险到用例再到真实运行原件的抽样语义审计，对照重要漏测/假通过与总工时调用成本。只扩字段不能证明改善，成本不抵结果就收窄或退出，不计已有贡献。

[查看完整分析](../../plugins/fishzjp--qa-skills/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1237266636-root"></a>

## [RainSkills](../../plugins/goodrain--rainskills/INSIGHT.md)

[![GitHub ★ 12](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=12&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/goodrain/rainskills) [![npm 30d 2,378](https://img.shields.io/static/v1?label=npm+30d&message=2%2C378&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/rainskills) [![最新发布 2026-10-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/rainskills)

> **用途**：已有多组件项目和 Rainbond 环境的维护者，可按应用范围核对部署与交付状态。

> **亮点**：把单应用内的步骤范围、部分写入和访问探测分开表达，便于定位需人工核对的环节。见 [Q01](../../plugins/goodrain--rainskills/INSIGHT.md#research-q01)、[Q02](../../plugins/goodrain--rainskills/INSIGHT.md#research-q02)。

> **思考**：批量失败不会回滚前面的成功步骤，HTTP verified 不能替代业务请求断言。见 [Q02](../../plugins/goodrain--rainskills/INSIGHT.md#research-q02)。

> **建议**：在错误路由与未知写入下，对照平台启动状态和交付探测的误报率。见 [Q04](../../plugins/goodrain--rainskills/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/goodrain--rainskills/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1222692871-dsh-dsh-rdd-explore"></a>

## [rdd-explore](../../plugins/yaphethayate--coderdd--dsh-dsh-rdd-explore/INSIGHT.md)

[![GitHub ★ 4](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=4&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/YaphetHayate/codeRDD)

> **用途**：在同一代码库反复研究实现的 DSH 使用者。

> **亮点**：[Q01](../../plugins/yaphethayate--coderdd--dsh-dsh-rdd-explore/INSIGHT.md#research-q01) 与 [Q02](../../plugins/yaphethayate--coderdd--dsh-dsh-rdd-explore/INSIGHT.md#research-q02) 将现有探索索引和子代理组合成缓存优先工具。

> **思考**：[Q02](../../plugins/yaphethayate--coderdd--dsh-dsh-rdd-explore/INSIGHT.md#research-q02) 锚点有效不证明摘要完整或新文件未改变答案；[Q03](../../plugins/yaphethayate--coderdd--dsh-dsh-rdd-explore/INSIGHT.md#research-q03) 可选向量服务有外发边界。

> **建议**：[Q04](../../plugins/yaphethayate--coderdd--dsh-dsh-rdd-explore/INSIGHT.md#research-q04) 假设记录依赖集合摘要可改善新增文件导致的遗漏，尚未验证。

[查看完整分析](../../plugins/yaphethayate--coderdd--dsh-dsh-rdd-explore/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1209966933-root"></a>

## [REA](../../plugins/morluto--rea/INSIGHT.md)

[![GitHub ★ 462,580](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=462%2C580&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/morluto/rea) [![npm 30d 1,944,247](https://img.shields.io/static/v1?label=npm+30d&message=1%2C944%2C247&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/rea-agents) [![最新发布 2026-11-12](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-12&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/rea-agents)

> **用途**：适合需要调查有权检查的 Electron 发布包、缺少原始工程，并将线索交给同事复核的工程师。一次任务可先定位一个预加载边界，再交付原件身份、可复核位置与覆盖缺口。

> **亮点**：[Q03](../../plugins/morluto--rea/INSIGHT.md#research-q03) 将根哈希、图项来源、查询参数与解析缺口放在同一份证据中，让接手人定位结论适用的包和范围。[Q02](../../plugins/morluto--rea/INSIGHT.md#research-q02) 通过原生 MCP 组合复用已有 DSH 会话，支持将分析和后续追问放在一处。

> **思考**：[Q02](../../plugins/morluto--rea/INSIGHT.md#research-q02) 本地配置回读与宿主启动是两道边界。[Q03](../../plugins/morluto--rea/INSIGHT.md#research-q03) 静态图里的候选边仍需结合原件和可观察行为验证，部分解析尤其容易让遗漏变成错误的否定结论。

> **建议**：[Q05](../../plugins/morluto--rea/INSIGHT.md#research-q05) 可在证据输出之上要求报告逐条填写原件、位置和未覆盖范围，再检查一项可观察行为。这个设计是否少一次误修并缩短复核时间，要与自由汇报做同预算盲评。

[查看完整分析](../../plugins/morluto--rea/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1188590713-plugins-rotifer"></a>

## [Rotifer Protocol](../../plugins/rotifer-protocol--rotifer-playground--plugins-rotifer/INSIGHT.md)

[![GitHub ★ 6](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=6&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/rotifer-protocol/rotifer-playground) [![npm 30d 285](https://img.shields.io/static/v1?label=npm+30d&message=285&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/rotifer) [![最新发布 2026-08-15](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-15&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/rotifer)

> **用途**：希望在 DSH 中发现和评估 Rotifer Gene 的开发者。

> **亮点**：[Q01](../../plugins/rotifer-protocol--rotifer-playground--plugins-rotifer/INSIGHT.md#research-q01) 与 [Q02](../../plugins/rotifer-protocol--rotifer-playground--plugins-rotifer/INSIGHT.md#research-q02) 把技能与 MCP 配置接入 DSH；不将外部 Gene 引擎归因于此 bundle。

> **思考**：[Q03](../../plugins/rotifer-protocol--rotifer-playground--plugins-rotifer/INSIGHT.md#research-q03) 审批、工具限制与沙箱是作者说明，配置只能证明传参，其他工具入口也需独立约束。

> **建议**：[Q06](../../plugins/rotifer-protocol--rotifer-playground--plugins-rotifer/INSIGHT.md#research-q06) 提出集中呈现候选及排名依据供人工审批，需要用户实验。

[查看完整分析](../../plugins/rotifer-protocol--rotifer-playground--plugins-rotifer/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1342524723-root"></a>

## [RoundTable](../../plugins/9931666--dsh-plugin-roundtable/INSIGHT.md)

[![GitHub ★ 13](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=13&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/9931666/dsh-plugin-roundtable) [![npm 30d 1,891](https://img.shields.io/static/v1?label=npm+30d&message=1%2C891&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@y9931666/dsh-plugin-roundtable) [![最新发布 2026-10-03](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-03&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@y9931666/dsh-plugin-roundtable)

> **用途**：需要讨论设计或评审复杂方案的用户；基线是单代理回答并由用户自行比较。[Q01](../../plugins/9931666--dsh-plugin-roundtable/INSIGHT.md#research-q01)

> **亮点**：结合节点拓扑、发言记录、汇总与人工选择组织多视角讨论。[Q01](../../plugins/9931666--dsh-plugin-roundtable/INSIGHT.md#research-q01)

> **思考**：截断摘要并非完整证据，发言 token 预算也不是账单上限。[Q02](../../plugins/9931666--dsh-plugin-roundtable/INSIGHT.md#research-q02) [Q03](../../plugins/9931666--dsh-plugin-roundtable/INSIGHT.md#research-q03)

> **建议**：未验证假设：完整显示覆盖率并提示未测账单，可降低费用误判；须对照已有 provider 用量及不可测提示。[Q05](../../plugins/9931666--dsh-plugin-roundtable/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/9931666--dsh-plugin-roundtable/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-995029641-root"></a>

## [Ruflo](../../plugins/ruvnet--ruflo/INSIGHT.md)

[![GitHub ★ 80,987](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=80%2C987&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ruvnet/ruflo) [![npm 30d 55,572](https://img.shields.io/static/v1?label=npm+30d&message=55%2C572&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/claude-flow) [![最新发布 2026-11-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/claude-flow)

> **用途**：根项目Ruflo当前npm包名claude-flow3.72.1，是独立CLI/MCP协调工具/多包工程，非DSH原生插件。它面向确需跨会话登记角色、配置模型、分配任务/归档和治理调用的开发者，基线是原生Task/Todo和直接模型API。成功须任务产物合格、协调责任清楚且费用可核，不是Agent登记数/状态completed/模型API成功。

> **亮点**：[Q02](../../plugins/ruvnet--ruflo/INSIGHT.md#research-q02)统一角色配置/调用/结果和完成新快照重读；[Q04](../../plugins/ruvnet--ruflo/INSIGHT.md#research-q04)中央policy/envelope/可选caller验证接线。

> **思考**：[Q03](../../plugins/ruvnet--ruflo/INSIGHT.md#research-q03)complete/terminate是状态，API success非任务质量；[Q04](../../plugins/ruvnet--ruflo/INSIGHT.md#research-q04)mode与caller开关决定实际防线，schema广告非授权；[Q05](../../plugins/ruvnet--ruflo/INSIGHT.md#research-q05)净收益/退出仍未知。

> **建议**：[Q06](../../plugins/ruvnet--ruflo/INSIGHT.md#research-q06)登记/响应/停止/独立验收四收据，先与人工清单/小修对照，不算当前gold学习或生命周期事务。

[查看完整分析](../../plugins/ruvnet--ruflo/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1146519069-root"></a>

## [See Wxapkg](../../plugins/leslie-sss--seewxapkg/INSIGHT.md)

[![GitHub ★ 128](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=128&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Leslie-SSS/seeWxapkg)

> **用途**：See Wxapkg 是独立自托管Web工具，不是DSH原生插件。它面向有权分析小程序编译包的开发者，把上传、类型识别、AppID解密、解包、结构归一、静态恢复、格式整理、检查及ZIP交付串成任务。输入是wxapkg和必要AppID，合格结果是有来源与缺口说明、可以继续阅读的恢复工程，不是原始源码或可运行保证。实际StartTask保存上传与一次性凭据、创建任务并入队，RunTask按阶段调用解密、解包、归一与恢复，再验证和打包。相对单独调用解包脚本，它增加任务状态、部分结果和报告；fallback明确来自wxappUnpacker，不能把第三方恢复能力归为原创。

> **亮点**：[Q01](../../plugins/leslie-sss--seewxapkg/INSIGHT.md#research-q01) 与[Q02](../../plugins/leslie-sss--seewxapkg/INSIGHT.md#research-q02) 将多阶段恢复、来源和不完整状态组织成可下载工程与报告；第三方fallback明确归属。

> **思考**：[Q02](../../plugins/leslie-sss--seewxapkg/INSIGHT.md#research-q02) 静态分数与completed不证明原工程语义等价；[Q03](../../plugins/leslie-sss--seewxapkg/INSIGHT.md#research-q03) 启用诊断样本时，partial/failed保留包与AppID至后台周期清理，不能承诺终态立即全删，停机或删除失败也可能延后。

> **建议**：[Q04](../../plugins/leslie-sss--seewxapkg/INSIGHT.md#research-q04) 以每项产物来源和缺口替代单总分决策，可能更容易识别不可运行的恢复结果，尚待用户对照。

[查看完整分析](../../plugins/leslie-sss--seewxapkg/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1427788427-plugins-sessions-insight"></a>

## [Sessions Insight](../../plugins/mt-youya--dsh-plugins--plugins-sessions-insight/INSIGHT.md)

[![GitHub ★ 53](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=53&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Mt-Youya/dsh-plugins) [![npm 30d 742](https://img.shields.io/static/v1?label=npm+30d&message=742&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@cyrusdoyle/dsh-sessions-insight) [![最新发布 2026-11-02](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-02&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@cyrusdoyle/dsh-sessions-insight)

> **用途**：跨Claude/Codex/DSH工作的本地开发者按项目找历史上下文/工具/压缩片段，先用脱敏副本验证，见 [Q01](../../plugins/mt-youya--dsh-plugins--plugins-sessions-insight/INSIGHT.md#research-q01)。

> **亮点**：项目轴汇合三源并显式呈现估算/实值与缺口；handoff区分排队、一轮运行和结束，避免只凭prompt接受当成功，见 [Q01](../../plugins/mt-youya--dsh-plugins--plugins-sessions-insight/INSIGHT.md#research-q01)至 [Q04](../../plugins/mt-youya--dsh-plugins--plugins-sessions-insight/INSIGHT.md#research-q04)。

> **思考**：同源header不是鉴权，删除不可逆且多文件可部分成功；handoff内存baseline不耐重启、completed非业务验收，数值/价表不等真账，见 [Q03](../../plugins/mt-youya--dsh-plugins--plugins-sessions-insight/INSIGHT.md#research-q03)至 [Q05](../../plugins/mt-youya--dsh-plugins--plugins-sessions-insight/INSIGHT.md#research-q05)。

> **建议**：未验证方向为持久handoff操作收据与分层验收，先核Host现有去重能力，再以三故障样本测误重试/误成功；已有能力足够则不开发，见 [Q07](../../plugins/mt-youya--dsh-plugins--plugins-sessions-insight/INSIGHT.md#research-q07)。

[查看完整分析](../../plugins/mt-youya--dsh-plugins--plugins-sessions-insight/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1404374196-root"></a>

## [sieve 开发工作区](../../plugins/sev7een7--dsh-sieve/INSIGHT.md)

[![GitHub ★ 110](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=110&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Sev7eEn7/dsh-sieve)

> **用途**：维护者可从此根工作区研究上下文处理与Web面板的分包方式；终端用户应选择实际子包。[Q01](../../plugins/sev7een7--dsh-sieve/INSIGHT.md#research-q01)

> **亮点**：根工作区清晰区分后端判断处理与浏览器面板，并用统一脚本构建；价值在开发组织，不把根目录重复计算为另一套上下文算法。[Q01](../../plugins/sev7een7--dsh-sieve/INSIGHT.md#research-q01)

> **思考**：根包private且无bundle补丁，目录收录的根URL不能被当成可直接启用的插件；界面可见也不证明判断器和净节省已成立。[Q01](../../plugins/sev7een7--dsh-sieve/INSIGHT.md#research-q01) [Q03](../../plugins/sev7een7--dsh-sieve/INSIGHT.md#research-q03)

> **建议**：未验证假设是把自检分成后端挂载、判断来源与界面连接三个状态，减少把根工作区或面板当功能生效的误判；以首次安装判读和排障时间对照，不能改善就放弃。[Q04](../../plugins/sev7een7--dsh-sieve/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/sev7een7--dsh-sieve/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1215961903-root"></a>

## [sivtr](../../plugins/ariestar--sivtr/INSIGHT.md)

[![GitHub ★ 255](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=255&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Ariestar/sivtr)

> **用途**：需要跨终端和 Agent 工作记录查找错误及上下文的开发者。

> **亮点**：[Q01](../../plugins/ariestar--sivtr/INSIGHT.md#research-q01) 和 [Q02](../../plugins/ariestar--sivtr/INSIGHT.md#research-q02) 统一工作记录并对 DSH 提供格式解析；效果未对照。

> **思考**：[Q03](../../plugins/ariestar--sivtr/INSIGHT.md#research-q03) DSH 不受 MCP 自动安装管理，日志采集和远程脱敏仍需核查权限与覆盖。

> **建议**：[Q05](../../plugins/ariestar--sivtr/INSIGHT.md#research-q05) 提出显示解析覆盖和截断信息，需对照现有界面与用户误判。

[查看完整分析](../../plugins/ariestar--sivtr/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1178833585-plugins-dsh"></a>

## [SkillHub for DeepSeek Harness](../../plugins/iflytek--skillhub--plugins-dsh/INSIGHT.md)

[![GitHub ★ 5,543](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=5%2C543&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/iflytek/skillhub) [![npm 30d 3,224](https://img.shields.io/static/v1?label=npm+30d&message=3%2C224&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@astron-team/skillhub-dsh) [![最新发布 2026-11-25](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-25&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@astron-team/skillhub-dsh)

> **用途**：反复筛选团队或公开 Skill 的 DSH 使用者希望能核当前版本、发现状态和本地位置。

> **亮点**：[Q01](../../plugins/iflytek--skillhub--plugins-dsh/INSIGHT.md#research-q01) 与 [Q02](../../plugins/iflytek--skillhub--plugins-dsh/INSIGHT.md#research-q02) 将候选版本、实际安装和发现胜者串成有检查点的界面。

> **思考**：[Q02](../../plugins/iflytek--skillhub--plugins-dsh/INSIGHT.md#research-q02) 受理不能代替安装终态和实际发现。[Q03](../../plugins/iflytek--skillhub--plugins-dsh/INSIGHT.md#research-q03) 本地界面里的账号上下文不能证明在线成员或发布操作获准。

> **建议**：[Q04](../../plugins/iflytek--skillhub--plugins-dsh/INSIGHT.md#research-q04) 把候选预览和当前会话胜者一起纳入条件确认，测试能否减少同名误用与重试。

[查看完整分析](../../plugins/iflytek--skillhub--plugins-dsh/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1208725464-root"></a>

## [Skills-Link](../../plugins/shanliuling--skills-link/INSIGHT.md)

[![GitHub ★ 197](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=197&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/shanliuling/skills-link) [![npm 30d 78](https://img.shields.io/static/v1?label=npm+30d&message=78&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/skills-link) [![最新发布 2026-04-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-04-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/skills-link)

> **用途**：多AI App个人用户集中可信Skill；基线手工复制/ln/Git。合格结果需各App确见预期版本且原目录可恢复，不是路径数量。

> **亮点**：[Q01](../../plugins/shanliuling--skills-link/INSIGHT.md#research-q01)与[Q02](../../plugins/shanliuling--skills-link/INSIGHT.md#research-q02) 把多App路径发现、导入与跨平台链接组织起来，少维护多份Skill字节。成熟ln/Git不归原创，目录同步不证明Skill在各Agent正确生效。

> **思考**：[Q02](../../plugins/shanliuling--skills-link/INSIGHT.md#research-q02) 创建失败不自动还原，reset可删除master并覆盖多backup，rollback实际hard reset；[Q03](../../plugins/shanliuling--skills-link/INSIGHT.md#research-q03)普通start可pull/add/commit/push，共享writer与远端变更影响所有App。必须先外部备份/关Git试，不把同步当安全分发。

> **建议**：[Q04](../../plugins/shanliuling--skills-link/INSIGHT.md#research-q04)逐host Skill版本/工具条件和改后待复核提示可能减少静默回归；三类变更比较漏错/误阻断/审核成本，不改善即否定，尚未实现不计贡献。

[查看完整分析](../../plugins/shanliuling--skills-link/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1273149259-engine-dsh-plugins-cordis-plugin-sofagent-audit"></a>

## [sofagent audit（DSH 子插件）](../../plugins/kongfangxun--sofagent--engine-dsh-plugins-cordis-plugin-sofagent-audit/INSIGHT.md)

[![GitHub ★ 55](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=55&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/KongFangXun/sofagent) [![npm 30d 793](https://img.shields.io/static/v1?label=npm+30d&message=793&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/cordis-plugin-sofagent-audit) [![最新发布 2026-11-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/cordis-plugin-sofagent-audit)

> **用途**：开发者希望在DSH工具调用与收尾时接入机器检查和审计记录。见 [Q01](../../plugins/kongfangxun--sofagent--engine-dsh-plugins-cordis-plugin-sofagent-audit/INSIGHT.md#research-q01)。

> **亮点**：将已有sofagent判定源和留证接入DSH生命周期；规则/验收算法继承引擎包，自动全diff审查未由四事件直接成立。见 [Q01](../../plugins/kongfangxun--sofagent--engine-dsh-plugins-cordis-plugin-sofagent-audit/INSIGHT.md#research-q01)、[Q03](../../plugins/kongfangxun--sofagent--engine-dsh-plugins-cordis-plugin-sofagent-audit/INSIGHT.md#research-q03)。

> **思考**：文件写入事件放行，依赖失败fail-open，验收失败仅每turn一次steer；硬门禁表述超过实现，全局任务ID非会话绑定。见 [Q02](../../plugins/kongfangxun--sofagent--engine-dsh-plugins-cordis-plugin-sofagent-audit/INSIGHT.md#research-q02)。

> **建议**：分观察与强制模式，用UNKNOWN终态、会话任务绑定和外部关口验证误放行/等待取舍；Host不能阻断则回CI。见 [Q04](../../plugins/kongfangxun--sofagent--engine-dsh-plugins-cordis-plugin-sofagent-audit/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/kongfangxun--sofagent--engine-dsh-plugins-cordis-plugin-sofagent-audit/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1156210476-root"></a>

## [SpecFusion](../../plugins/wxkingstar--specfusion/INSIGHT.md)

[![GitHub ★ 76](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=76&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/wxkingstar/SpecFusion)

> **用途**：面向反复对接中文开放平台的开发者，按平台、开发模式与关键词查接口并回读原文，见[Q01](../../plugins/wxkingstar--specfusion/INSIGHT.md#research-q01)。

> **亮点**：[Q01](../../plugins/wxkingstar--specfusion/INSIGHT.md#research-q01)、[Q02](../../plugins/wxkingstar--specfusion/INSIGHT.md#research-q02)把中文/API标识分词、平台与模式过滤、摘要到全文的查询入口组合起来，减少跨站组织资料的步骤。它不证明文档覆盖完整、始终最新或生成代码正确。

> **思考**：[Q03](../../plugins/wxkingstar--specfusion/INSIGHT.md#research-q03)发现last_updated可回退为入库时间，关键词只重排最多200候选而响应仍写共N条；未指定模式的去重键不含来源。自部署默认管理令牌和全接口监听还需显式配置，托管服务配置不能据此推断。

> **建议**：[Q05](../../plugins/wxkingstar--specfusion/INSIGHT.md#research-q05)提出未验证的上游日期、抓取时间、内容hash和覆盖缺口分离协议；相对已有来源链接增量在减少“最新/全部”的误述，以预置缺页和截断查询对照，负担更大或错误不降则否定。

[查看完整分析](../../plugins/wxkingstar--specfusion/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1424277127-root"></a>

## [STM32 固件技能 embed](../../plugins/wdcjx--embedded-programming/INSIGHT.md)

[![GitHub ★ 93](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=93&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/wdcjx/Embedded-programming)

> **用途**：经常审核 STM32 代码草稿的开发者可在交付时核对实际检查范围。[Q01](../../plugins/wdcjx--embedded-programming/INSIGHT.md#research-q01)

> **亮点**：[Q01](../../plugins/wdcjx--embedded-programming/INSIGHT.md#research-q01) 将指令和脚本一并注册到可定位的资源目录。[Q02](../../plugins/wdcjx--embedded-programming/INSIGHT.md#research-q02) 交付要求将警告单列，方便逐项复核。

> **思考**：[Q02](../../plugins/wdcjx--embedded-programming/INSIGHT.md#research-q02) 即使部分文件读取失败，只要还有可查文件并且没有违规，JSON 结果也可能通过。

> **建议**：[Q03](../../plugins/wdcjx--embedded-programming/INSIGHT.md#research-q03) 把预期文件集合与实查集合并列，可能减少只看通过标志的误判。

[查看完整分析](../../plugins/wdcjx--embedded-programming/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1329972465-root"></a>

## [StrataGate AgentMemory](../../plugins/diqierjia--stratagate-agentmemory/INSIGHT.md)

[![GitHub ★ 121](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=121&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/diqierjia/StrataGate-AgentMemory) [![npm 30d 12,390](https://img.shields.io/static/v1?label=npm+30d&message=12%2C390&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/stratagate-dsh) [![最新发布 2026-11-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/stratagate-dsh)

> **用途**：频繁切换项目会话的开发者可找回已修订决定、检查引用的当前版本和相应的旧上下文。 见 [Q01](../../plugins/diqierjia--stratagate-agentmemory/INSIGHT.md#research-q01)。

> **亮点**：频繁切换项目会话的开发者可找回已修订决定、检查引用的当前版本和相应的旧上下文。 当前用户消息可进入请求前检索，宿主依序加入画像、项目目录、自动记忆和日记。新版为回执收束后的已有轮次分离最终输出步骤。 见 [Q01](../../plugins/diqierjia--stratagate-agentmemory/INSIGHT.md#research-q01) 与 [Q02](../../plugins/diqierjia--stratagate-agentmemory/INSIGHT.md#research-q02)。

> **思考**：持久画像可进入有会话上下文的提示，外部排序可请求发送查询和候选文本，自动整理还可能消耗宿主模型预算。回执没有进展会显式中断轮次。 见 [Q03](../../plugins/diqierjia--stratagate-agentmemory/INSIGHT.md#research-q03)。

> **建议**：以准确的原始更正记录作为判据，对照在检测到历史指代后才检索的路径和默认自动记忆。若错召回未减少、遗漏有效历史或额外成本抵消节省，则否证。 见 [Q04](../../plugins/diqierjia--stratagate-agentmemory/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/diqierjia--stratagate-agentmemory/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334139750-root"></a>

## [Subagent Director](../../plugins/severuszh--dsh-plugin-subagent-director/INSIGHT.md)

[![GitHub ★ 26](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=26&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/SeverusZh/dsh-plugin-subagent-director) [![npm 30d 4,224](https://img.shields.io/static/v1?label=npm+30d&message=4%2C224&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-subagent-director) [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-subagent-director)

> **用途**：维护者将一份非敏感内部说明交给两个固定分工的审阅角色，主会话负责汇总。

> **亮点**：持久角色可减少反复编写分工，主流程可定向移交同类任务，见 [Q01](../../plugins/severuszh--dsh-plugin-subagent-director/INSIGHT.md#research-q01)。

> **思考**：工具可见性与执行保护不同，执行门依宿主 guard，子代理权限和释放须独立核查，见 [Q02](../../plugins/severuszh--dsh-plugin-subagent-director/INSIGHT.md#research-q02)、[Q03](../../plugins/severuszh--dsh-plugin-subagent-director/INSIGHT.md#research-q03)。

> **建议**：用同一份无敏感说明比较角色卡与人工分工的复核一致性，并核查退出结果，见 [Q04](../../plugins/severuszh--dsh-plugin-subagent-director/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/severuszh--dsh-plugin-subagent-director/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1207705027-root"></a>

## [SumSec-Skills](../../plugins/summersec--sumsec-skills/INSIGHT.md)

[![GitHub ★ 8](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=8&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/SummerSec/SumSec-Skills)

> **用途**：需要跨多个 Agent 宿主复用写作与开发指引的用户。

> **亮点**：[Q01](../../plugins/summersec--sumsec-skills/INSIGHT.md#research-q01) 与 [Q02](../../plugins/summersec--sumsec-skills/INSIGHT.md#research-q02) 组织多个来源和 DSH 目录，不将镜像能力算作本仓原创。

> **思考**：[Q02](../../plugins/summersec--sumsec-skills/INSIGHT.md#research-q02) 后层替换 provider 整体配置，其他自定义根能否保留取决于宿主合并。

> **建议**：[Q04](../../plugins/summersec--sumsec-skills/INSIGHT.md#research-q04) 假设可组合追加或预览根目录可减少配置误失，尚未验证。

[查看完整分析](../../plugins/summersec--sumsec-skills/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1232531989-root"></a>

## [Supergraph](../../plugins/datit309--supergraph/INSIGHT.md)

[![GitHub ★ 23](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=23&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/datit309/supergraph) [![npm 30d 69](https://img.shields.io/static/v1?label=npm+30d&message=69&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/supergraph) [![最新发布 2017-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2017-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/supergraph)

> **用途**：需要核对跨模块改动的开发者可用图索引辅助定位，再回到源码和测试核实。

> **亮点**：把图状态检查接入工程工作流，并要求缓存仍可复查。图和 LSP 能力继承各自上游。见 [Q01](../../plugins/datit309--supergraph/INSIGHT.md#research-q01)、[Q02](../../plugins/datit309--supergraph/INSIGHT.md#research-q02)。

> **思考**：HEAD 一致不能单独覆盖未提交文件，索引可用也不等于影响面完整。外部 MCP 和宿主权限应单独核查。见 [Q02](../../plugins/datit309--supergraph/INSIGHT.md#research-q02)、[Q03](../../plugins/datit309--supergraph/INSIGHT.md#research-q03)。

> **建议**：将图辅助和 Git 搜索在同一跨模块任务上配对比较，记录关键依赖漏项和总人时。见 [Q04](../../plugins/datit309--supergraph/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/datit309--supergraph/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333750613-root"></a>

## [Superpowers DSH](../../plugins/laynechai--superpowers-dsh/INSIGHT.md)

[![GitHub ★ 178](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=178&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/LayneChai/superpowers-dsh) [![npm 30d 12,100](https://img.shields.io/static/v1?label=npm+30d&message=12%2C100&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/superpowers-dsh) [![最新发布 2026-11-08](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-08&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/superpowers-dsh)

> **用途**：反复进行设计、实现和检查的 DSH 开发者希望复用工作方式及验收提醒。[Q01](../../plugins/laynechai--superpowers-dsh/INSIGHT.md#research-q01)

> **亮点**：把上游技能体系通过宿主 Provider 交付，并适配资源路径及工具词汇。[Q01](../../plugins/laynechai--superpowers-dsh/INSIGHT.md#research-q01) [Q02](../../plugins/laynechai--superpowers-dsh/INSIGHT.md#research-q02)

> **思考**：技能是一组模型可读流程。是否遵守、是否有项目路径和审批权限，仍需另行核对。[Q02](../../plugins/laynechai--superpowers-dsh/INSIGHT.md#research-q02)

> **建议**：仅在明确存在设计取舍的任务里启用相关技能，比较能否减少返工且不增加多余确认或未经授权的动作。[Q03](../../plugins/laynechai--superpowers-dsh/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/laynechai--superpowers-dsh/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1074165057-packages-dsh-maker"></a>

## [TapTap DSH Maker](../../plugins/taptap--instant-games-open-mcp--packages-dsh-maker/INSIGHT.md)

[![GitHub ★ 53](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=53&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/taptap/instant-games-open-mcp) [![npm 30d 719](https://img.shields.io/static/v1?label=npm+30d&message=719&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@taptap/dsh-maker) [![最新发布 2026-08-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@taptap/dsh-maker)

> **用途**：[Q01](../../plugins/taptap--instant-games-open-mcp--packages-dsh-maker/INSIGHT.md#research-q01) 面向已有或准备使用Maker的DSH游戏开发者，以明确项目的可解释状态作为接入验收。

> **亮点**：[Q01](../../plugins/taptap--instant-games-open-mcp--packages-dsh-maker/INSIGHT.md#research-q01) 固定依赖解析、非重复扫描的技能挂载和CLI发现合并为DSH原生入口，减少路径猜测与手工配置责任。

> **思考**：[Q02](../../plugins/taptap--instant-games-open-mcp--packages-dsh-maker/INSIGHT.md#research-q02) 宽容启动只作用外部MCP阶段，缺包可先throw；1小时等待不是取消，target_dir与意图约束是指南，不能当服务端权限保证。

> **建议**：[Q03](../../plugins/taptap--instant-games-open-mcp--packages-dsh-maker/INSIGHT.md#research-q03) 未验证能力快照绑定实际runtime、工具、CLI与项目，比较现有inspect，测版本错用和恢复；无改善或误导即否定。

[查看完整分析](../../plugins/taptap--instant-games-open-mcp--packages-dsh-maker/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1074165057-root"></a>

## [TapTap Open API MCP](../../plugins/taptap--instant-games-open-mcp/INSIGHT.md)

[![GitHub ★ 53](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=53&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/taptap/instant-games-open-mcp) [![npm 30d 5,074](https://img.shields.io/static/v1?label=npm+30d&message=5%2C074&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@taptap/instant-games-open-mcp) [![最新发布 2026-09-09](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-09&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@taptap/instant-games-open-mcp)

> **用途**：[Q01](../../plugins/taptap--instant-games-open-mcp/INSIGHT.md#research-q01) TapTap小游戏/H5开发者在明确应用上查指南和管理状态，验收须核实际应用结果。

> **亮点**：[Q01](../../plugins/taptap--instant-games-open-mcp/INSIGHT.md#research-q01) 将应用上下文、文档指南与管理handler统一在Agent接口，模块内定义与handler同置降低分派漂移；[Q02](../../plugins/taptap--instant-games-open-mcp/INSIGHT.md#research-q02) 方向检查及写后回读提供具体失败区分。

> **思考**：[Q02](../../plugins/taptap--instant-games-open-mcp/INSIGHT.md#research-q02) 上传描述的确认没有准备摘要绑定；token为JSON缓存，HTTP用户标识和会话独立不足以证明隔离；写后读回警告可能已有远端副作用，不能盲重试。

> **建议**：[Q03](../../plugins/taptap--instant-games-open-mcp/INSIGHT.md#research-q03) 未验证确认快照绑定app、目录与字段，执行前验摘要、写后回读操作标识；以错配和未知结果对照，无改善或负担过高即否定。

[查看完整分析](../../plugins/taptap--instant-games-open-mcp/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1457403444-root"></a>

## [TeamLead](../../plugins/littlechenliya--teamlead/INSIGHT.md)

[![GitHub ★ 70](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=70&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/LittleChenLiya/teamlead) [![npm 30d 1,516](https://img.shields.io/static/v1?label=npm+30d&message=1%2C516&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@xiangyixie/teamlead) [![最新发布 2026-12-08](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-08&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@xiangyixie/teamlead)

> **用途**：需要给多个子代理分派有依赖的代码工作，保留任务结果和运行上下文供人工审核。

> **亮点**：[Q01](../../plugins/littlechenliya--teamlead/INSIGHT.md#research-q01) 与 [Q02](../../plugins/littlechenliya--teamlead/INSIGHT.md#research-q02) 支持的贡献是以运行记录和任务图连接计划、子会话及声明产物。

> **思考**：[Q02](../../plugins/littlechenliya--teamlead/INSIGHT.md#research-q02) 的声明验收和 [Q03](../../plugins/littlechenliya--teamlead/INSIGHT.md#research-q03) 的宿主权限依赖决定真实工作区能审查与保护的边界。

> **建议**：[Q05](../../plugins/littlechenliya--teamlead/INSIGHT.md#research-q05) 提出续跑时比较已验收交付物版本，并用三组更改情况验证误验收率。

[查看完整分析](../../plugins/littlechenliya--teamlead/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1269057665-root"></a>

## [Terrain](../../plugins/sopaco--terrain/INSIGHT.md)

[![GitHub ★ 274](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=274&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/sopaco/terrain)

> **用途**：仓库维护者和编码Agent复用架构/源索引、查证变更影响；需求强度与相对手写文档收益待核，见[Q01](../../plugins/sopaco--terrain/INSIGHT.md#research-q01)。

> **亮点**：仓库资料共址、增量/skip和分层漂移信任、GUI与真实检索工具组合；独立能力主表、步骤见Q01，结果边界见[Q02](../../plugins/sopaco--terrain/INSIGHT.md#research-q02)。

> **思考**：完整/新鲜不等语义正确；无freshness和ledger时预载默许，Ask可写知识/调模型，Hybrid异常fallback不证明未写，见[Q02](../../plugins/sopaco--terrain/INSIGHT.md#research-q02)、[Q03](../../plugins/sopaco--terrain/INSIGHT.md#research-q03)。

> **建议**：超出现有Git分层指标与正则引用，检验固定树的关键架构命题和变更反证；独立任务/指标/停止条件见[Q05](../../plugins/sopaco--terrain/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/sopaco--terrain/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1419615061-thinking-guard"></a>

## [Thinking Guard](../../plugins/walksls--dsh-degeneration-kit--thinking-guard/INSIGHT.md)

[![GitHub ★ 28](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=28&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/walksls/dsh-degeneration-kit) [![npm 30d 5,151](https://img.shields.io/static/v1?label=npm+30d&message=5%2C151&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-thinking-guard) [![最新发布 2026-11-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-thinking-guard)

> **用途**：重复看护长上下文任务的 DSH 使用者试图发现相似思考片段带来的额外时延。

> **亮点**：使用者从人工盯长任务，改为在合成会话用 dryRun 查看明确重复片段和正常列表的差异。[Q01](../../plugins/walksls--dsh-degeneration-kit--thinking-guard/INSIGHT.md#research-q01)

> **思考**：它有 dryRun、含工具步骤策略、每轮折叠上限和允许继续执行的异常回退。[Q02](../../plugins/walksls--dsh-degeneration-kit--thinking-guard/INSIGHT.md#research-q02)

> **建议**：未验证假设：能用少量诊断日志更快发现重复空转。[Q03](../../plugins/walksls--dsh-degeneration-kit--thinking-guard/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/walksls--dsh-degeneration-kit--thinking-guard/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1459594213-root"></a>

## [Tiana for DSH](../../plugins/tianacloud--dsh-tiana/INSIGHT.md)

[![GitHub ★ 509](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=509&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/tianacloud/dsh-tiana) [![npm 30d 1,833](https://img.shields.io/static/v1?label=npm+30d&message=1%2C833&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@tianacloud/dsh-tiana) [![最新发布 2026-11-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@tianacloud/dsh-tiana)

> **用途**：为用 DSH 开发网页模板的 Tiana 用户集中提供模板目录、可编辑项目会话、本地预览和站点管理。

> **亮点**：从一个入口衔接克隆、工作区和会话，预览在后台准备。源码支持减少手工绑定步骤，每一步是否成功仍需独立判断。[Q01](../../plugins/tianacloud--dsh-tiana/INSIGHT.md#research-q01)

> **思考**：启用时会更新 CLI 与用户 Skill，依赖安装在预览状态出现前执行。静态构建或 Vite 子进程在缺少宿主限制时仍可能运行，先建立独立隔离环境并审核发布源。[Q02](../../plugins/tianacloud--dsh-tiana/INSIGHT.md#research-q02) [Q03](../../plugins/tianacloud--dsh-tiana/INSIGHT.md#research-q03)

> **建议**：为克隆、会话与预览提供可分别恢复的里程碑，可能减少把预览失败误当克隆失败造成的重复创建。[Q04](../../plugins/tianacloud--dsh-tiana/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/tianacloud--dsh-tiana/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1349900532-root"></a>

## [Unity Plugin for DeepSeek Harness](../../plugins/opdsh--unity-plugin/INSIGHT.md)

[![GitHub ★ 65](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=65&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/opdsh/unity-plugin) [![npm 30d 2,230](https://img.shields.io/static/v1?label=npm+30d&message=2%2C230&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@opdsh/unity-plugin) [![最新发布 2026-09-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@opdsh/unity-plugin)

> **用途**：已使用 DSH 的 Unity 开发者需要在一个会话确认项目、发现 Editor 命令并回读结果，合格结果应能核对真实项目和状态。[Q01](../../plugins/opdsh--unity-plugin/INSIGHT.md#research-q01)

> **亮点**：[Q01](../../plugins/opdsh--unity-plugin/INSIGHT.md#research-q01) [Q02](../../plugins/opdsh--unity-plugin/INSIGHT.md#research-q02) 用结构工具、配置与暖会话减少反复启动和手工转接，真实命令和执行仍由 Unity CLI 和 Editor 提供。

> **思考**：[Q03](../../plugins/opdsh--unity-plugin/INSIGHT.md#research-q03) cwd 复用与目标 projectPath 是不同边界。工具允许 C# 和原始 argv，取消只在本地终止暖会话，Editor 是否已执行须重读。暖 stdout 限制覆盖残余缓冲。

> **建议**：[Q05](../../plugins/opdsh--unity-plugin/INSIGHT.md#research-q05) 将目标 Editor 标识、写后回读与效果未知记录带入调度，可能减少误操作与重复修改。用故障注入比较用户的重试决定。

[查看完整分析](../../plugins/opdsh--unity-plugin/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1190568968-root"></a>

## [Upstash Agent Skills](../../plugins/upstash--skills/INSIGHT.md)

[![GitHub ★ 34](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=34&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/upstash/skills)

> **用途**：[Q01](../../plugins/upstash--skills/INSIGHT.md#research-q01) 面向开发或管理 Upstash 服务的 DSH 用户。

> **亮点**：[Q01](../../plugins/upstash--skills/INSIGHT.md#research-q01) 与 [Q02](../../plugins/upstash--skills/INSIGHT.md#research-q02) 把产品文档和条件式 MCP 连接汇入宿主。

> **思考**：[Q03](../../plugins/upstash--skills/INSIGHT.md#research-q03) 固定仓库提交仍执行 MCP latest，服务权限和运行版本未固定。

> **建议**：[Q05](../../plugins/upstash--skills/INSIGHT.md#research-q05) 假设固定版本、连接状态和凭据预检查可改善可控性；尚未验证。

[查看完整分析](../../plugins/upstash--skills/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1164005541-root"></a>

## [VibeSkills](../../plugins/foryourhealth111-pixel--vibe-skills/INSIGHT.md)

[![GitHub ★ 3,807](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3%2C807&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/foryourhealth111-pixel/Vibe-Skills)

> **用途**：已有多个本地 Skill 的开发者需在一个复杂任务中明确依赖、写入边界和可复核的结果。[Q01](../../plugins/foryourhealth111-pixel--vibe-skills/INSIGHT.md#research-q01)

> **亮点**：将用户决策、Skill 组织、实际计划摘要和每模块验收结果连接起来，继续工作时能检查输入和依赖是否仍有效。[Q02](../../plugins/foryourhealth111-pixel--vibe-skills/INSIGHT.md#research-q02) [Q03](../../plugins/foryourhealth111-pixel--vibe-skills/INSIGHT.md#research-q03)

> **思考**：候选匹配、安装回执和启动证明分别覆盖不同事实。业务验收仍需审阅真实产物，且固定版本没有 DSH 原生接线证据。[Q01](../../plugins/foryourhealth111-pixel--vibe-skills/INSIGHT.md#research-q01) [Q03](../../plugins/foryourhealth111-pixel--vibe-skills/INSIGHT.md#research-q03) [Q04](../../plugins/foryourhealth111-pixel--vibe-skills/INSIGHT.md#research-q04)

> **建议**：待验证方向是把保留的停点与实际会改变交付或写入边界的决策对应，通过同任务对照检验能否减少等待而不增加返工。[Q05](../../plugins/foryourhealth111-pixel--vibe-skills/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/foryourhealth111-pixel--vibe-skills/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333446374-root"></a>

## [Vision Router](../../plugins/ysr666--dsh-vision-router/INSIGHT.md)

[![GitHub ★ 1,316](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C316&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ysr666/dsh-vision-router) [![npm 30d 70,692](https://img.shields.io/static/v1?label=npm+30d&message=70%2C692&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-vision-router) [![最新发布 2026-11-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-vision-router)

> **用途**：负责反复验收 UI 截图的开发人员，需在首次、继续和重开会话时保持同一可读素材。

> **亮点**：对同一张自制合成截图，明确原附件、OCR 文本和模型答案各自的来源。[Q01](../../plugins/ysr666--dsh-vision-router/INSIGHT.md#research-q01)

> **思考**：投影在真正新会话按设置和可验证身份选择，已记录的格式覆盖后续设置。[Q02](../../plugins/ysr666--dsh-vision-router/INSIGHT.md#research-q02)

> **建议**：未验证假设：输出明确原附件、投影方式和字段缺失，可减少重开后人工定位。[Q04](../../plugins/ysr666--dsh-vision-router/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/ysr666--dsh-vision-router/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1435213113-root"></a>

## [wb-exec](../../plugins/luminousyyh--skill-wb-exec/INSIGHT.md)

[![GitHub ★ 103](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=103&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Luminousyyh/skill-wb-exec)

> **用途**：需要把一项有明确文件范围和验收条件的局部开发交给另一 CLI 的工程师，可以用同一任务包追踪日志、Git 补丁和人审条件。

> **亮点**：[Q01](../../plugins/luminousyyh--skill-wb-exec/INSIGHT.md#research-q01) 与 [Q02](../../plugins/luminousyyh--skill-wb-exec/INSIGHT.md#research-q02) 表明，路径声明、作业可观察性、执行体自报和真实 Git 证据被汇入同一交接流程，便于主控逐项决定能否验收。

> **思考**：[Q02](../../plugins/luminousyyh--skill-wb-exec/INSIGHT.md#research-q02) 与 [Q03](../../plugins/luminousyyh--skill-wb-exec/INSIGHT.md#research-q03) 显示，文件范围在任务输入和终态补丁中核对，不能约束 CLI 的全部本机访问。完成标记、自报结果和可审阅性会分开出现。

> **建议**：[Q05](../../plugins/luminousyyh--skill-wb-exec/INSIGHT.md#research-q05) 提出为补丁缺失、违例及结论结构不足提供明确的待审资格。先检查现有调用方是否已按等价规则处理。

[查看完整分析](../../plugins/luminousyyh--skill-wb-exec/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1232030145-root"></a>

## [WeSight](../../plugins/freestylefly--wesight/INSIGHT.md)

[![GitHub ★ 961](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=961&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/freestylefly/wesight)

> **用途**：面向需要在多个本地编码CLI间切换并查看文件和任务状态的开发者。

> **亮点**：把CLI配置、图形会话、文件变化与指标集中到桌面，贡献在工作流整合，推理和工具执行仍由各引擎承担。[Q01](../../plugins/freestylefly--wesight/INSIGHT.md#research-q01)

> **思考**：统一界面不等于统一权限、取消或恢复语义；本次Codex路径显式传权限参数，也不能证明其他引擎和IM入口同等约束。[Q02](../../plugins/freestylefly--wesight/INSIGHT.md#research-q02)

> **建议**：按固定引擎版本保存并展示能力契约，仅开放已验证的恢复与审批操作，比较误操作和排障时间；尚未验证。[Q04](../../plugins/freestylefly--wesight/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/freestylefly--wesight/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1296090089-plugins-dsh"></a>

## [WildCrane for dsh](../../plugins/wildcrane-ai--wildcrane--plugins-dsh/INSIGHT.md)

[![GitHub ★ 52](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=52&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/wildcrane-ai/wildcrane) [![npm 30d 1,436](https://img.shields.io/static/v1?label=npm+30d&message=1%2C436&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/wildcrane-dsh) [![最新发布 2026-12-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/wildcrane-dsh)

> **用途**：协作者重新接手看板任务时，需要在当前项目找回对应任务及动作。

> **亮点**：技能把查找命令、定位任务与按动作取上下文连起来，减少依赖旧卡片文本的机会。[Q02](../../plugins/wildcrane-ai--wildcrane--plugins-dsh/INSIGHT.md#research-q02)

> **思考**：安装版本相同，实际运行端也相同吗？首次下载和动态加载使复现还需记录运行端版本。[Q01](../../plugins/wildcrane-ai--wildcrane--plugins-dsh/INSIGHT.md#research-q01)

> **建议**：交接前展示看板、动作与运行端版本，或能帮助用户识别错接任务。[Q03](../../plugins/wildcrane-ai--wildcrane--plugins-dsh/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/wildcrane-ai--wildcrane--plugins-dsh/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335843750-root"></a>

## [Witness（dsh-verify）](../../plugins/263311487-ux--dsh-verify/INSIGHT.md)

[![GitHub ★ 2](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/263311487-ux/dsh-verify) [![npm 30d 2,530](https://img.shields.io/static/v1?label=npm+30d&message=2%2C530&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-verify) [![最新发布 2026-10-09](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-09&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-verify)

> **用途**：有明确网页验收标准的开发者/CI用户，需要真实浏览器检查交付中的具体行为。

> **亮点**：把常见动作/断言、真实浏览器和报告封装为JSON流程，并接CLI/MCP/DSH，减少手写接线；确定性执行不等需求、覆盖或作者独立。[Q01](../../plugins/263311487-ux--dsh-verify/INSIGHT.md#research-q01) [Q02](../../plugins/263311487-ux--dsh-verify/INSIGHT.md#research-q02)

> **思考**：首次截图基线创建即PASS不能当视觉回归通过；DSH spawnSync阻塞Host且注册失败静默；serve优先于url还可能使实际目标与工具描述不符。通过只对应本次给定断言。[Q03](../../plugins/263311487-ux--dsh-verify/INSIGHT.md#research-q03)

> **建议**：未验证假设是运行收据绑定构建、spec、浏览器及批准基线，并分开新建基线/比较通过/runner错误；故障集盲评判断范围与误放行，无改善或额外成本过高即否定。[Q05](../../plugins/263311487-ux--dsh-verify/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/263311487-ux--dsh-verify/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1407165036-root"></a>

## [WorkBuddy + Trae + Qoder Connect](../../plugins/chengshenyangtai--dsh-workbuddy-trae-qoder-connect/INSIGHT.md)

[![GitHub ★ 61](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=61&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/chengshenyangtai/dsh-workbuddy-trae-qoder-connect)

> **用途**：已有多渠道账号的个人开发者在同一DSH会话选择模型并管理状态。见 [Q01](../../plugins/chengshenyangtai--dsh-workbuddy-trae-qoder-connect/INSIGHT.md#research-q01)。

> **亮点**：渠道编排、统一状态/偏好、目录/档位和工具协议适配减少分散入口；自主循环继承DSH，上游额度和推理能力不由插件产生。见 [Q01](../../plugins/chengshenyangtai--dsh-workbuddy-trae-qoder-connect/INSIGHT.md#research-q01)、[Q03](../../plugins/chengshenyangtai--dsh-workbuddy-trae-qoder-connect/INSIGHT.md#research-q03)。

> **思考**：停用标记未进入自动/一键签到过滤，违背不参与签到的控制承诺；历史修复和流中断也使统一界面不能证明输入与结果完整。见 [Q02](../../plugins/chengshenyangtai--dsh-workbuddy-trae-qoder-connect/INSIGHT.md#research-q02)。

> **建议**：先修停用过滤，再验证有效输入/账号/领取目标回执能否减少误调用与结果误判；无独立改善即推翻。见 [Q04](../../plugins/chengshenyangtai--dsh-workbuddy-trae-qoder-connect/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/chengshenyangtai--dsh-workbuddy-trae-qoder-connect/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1309769324-root"></a>

## [working-activity](../../plugins/ccch1mneyyy--working-activity/INSIGHT.md)

[![GitHub ★ 667](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=667&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ccch1mneyyy/working-activity) [![npm 30d 133](https://img.shields.io/static/v1?label=npm+30d&message=133&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/pi-working-activity) [![最新发布 2026-08-19](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-19&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/pi-working-activity)

> **用途**：长时间编码任务操作者需要看懂当前活动，原办法是转圈提示和完整日志。

> **亮点**：[Q01](../../plugins/ccch1mneyyy--working-activity/INSIGHT.md#research-q01) 与 [Q02](../../plugins/ccch1mneyyy--working-activity/INSIGHT.md#research-q02) 的增量是把工具事件、耗时和实时自述集中成可消费的状态投影，降低查找活动的步骤；不证明编码任务更快。

> **思考**：[Q03](../../plugins/ccch1mneyyy--working-activity/INSIGHT.md#research-q03) 默认自述增加上下文和输出，且活动结束不等于交付通过；宿主事件与客户端版本会影响显示。

> **建议**：[Q04](../../plugins/ccch1mneyyy--working-activity/INSIGHT.md#research-q04) 提出分开显示已观察活动与模型意图；若不能减少误取消和卡住误判，增加文案没有成立的收益。

[查看完整分析](../../plugins/ccch1mneyyy--working-activity/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1381859181-root"></a>

## [WSL rclone 查询工具](../../plugins/173787247--dsh-wsl-rclone/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/173787247/dsh-wsl-rclone)

> **用途**：已配置 rclone 的 DSH 用户可查询远程的文件名和用量。

> **亮点**：[Q01](../../plugins/173787247--dsh-wsl-rclone/INSIGHT.md#research-q01) 用专用入口把远程文件枚举和配额结果带进 DSH。

> **思考**：[Q03](../../plugins/173787247--dsh-wsl-rclone/INSIGHT.md#research-q03) 名单为空等于不限远程名，非空名单也不限制目录前缀。

> **建议**：[Q05](../../plugins/173787247--dsh-wsl-rclone/INSIGHT.md#research-q05) 测试前缀策略能否减少同一远程内的越界枚举。

[查看完整分析](../../plugins/173787247--dsh-wsl-rclone/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1235225511-root"></a>

## [xskill](../../plugins/skillnerds--xskill/INSIGHT.md)

[![GitHub ★ 128](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=128&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/SkillNerds/xskill)

> **用途**：有重复任务的团队可把已有做法沉淀为候选 Skill，再由独立流程评估。

> **亮点**：把跨宿主采集、候选版本和采样归因接成可回查流程。见 [Q01](../../plugins/skillnerds--xskill/INSIGHT.md#research-q01)、[Q02](../../plugins/skillnerds--xskill/INSIGHT.md#research-q02)。

> **思考**：匹配脱敏只覆盖已知文本模式，评分不能替代安全与语义核验。见 [Q02](../../plugins/skillnerds--xskill/INSIGHT.md#research-q02)、[Q03](../../plugins/skillnerds--xskill/INSIGHT.md#research-q03)。

> **建议**：以合成故障对照人工与自动抽取，并独立记录泄露、成功率和审阅人时。见 [Q04](../../plugins/skillnerds--xskill/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/skillnerds--xskill/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1392287958-packages-dsh"></a>

## [Yugoo Design](../../plugins/alibaba-damo-academy--yugoo-design--packages-dsh/INSIGHT.md)

[![GitHub ★ 137](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=137&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/alibaba-damo-academy/yugoo-design) [![npm 30d 1,432](https://img.shields.io/static/v1?label=npm+30d&message=1%2C432&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@yugoo-design/dsh-design-system-dsh) [![最新发布 2026-11-18](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-18&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@yugoo-design/dsh-design-system-dsh)

> **用途**：反复改动 Web 应用设计时，把字段差异交给下一轮会话。

> **亮点**：统一挂载设计套件，使面板改动可以作为项目差异交给会话。[Q01](../../plugins/alibaba-damo-academy--yugoo-design--packages-dsh/INSIGHT.md#research-q01) [Q02](../../plugins/alibaba-damo-academy--yugoo-design--packages-dsh/INSIGHT.md#research-q02)

> **思考**：附加评估登记失败时，编辑和普通消息可能已经成功，需要分开核验。[Q03](../../plugins/alibaba-damo-academy--yugoo-design--packages-dsh/INSIGHT.md#research-q03)

> **建议**：分列检查点、消息和登记状态或能降低误重试，需对照确认。[Q05](../../plugins/alibaba-damo-academy--yugoo-design--packages-dsh/INSIGHT.md#research-q05)

[查看完整分析](../../plugins/alibaba-damo-academy--yugoo-design--packages-dsh/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1222262862-root"></a>

## [ZeroToken Skill](../../plugins/phoenixlucky--zerotoken-skill/INSIGHT.md)

[![GitHub ★ 22](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=22&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/phoenixlucky/zerotoken-skill)

> **用途**：用户明确要求简洁或低 token 时，助手需控制上下文和输出，同时保持任务质量。

> **亮点**：[Q01](../../plugins/phoenixlucky--zerotoken-skill/INSIGHT.md#research-q01) 和 [Q02](../../plugins/phoenixlucky--zerotoken-skill/INSIGHT.md#research-q02) 提供任务模式、工具路由与环境脚本；效益尚未对照。

> **思考**：[Q03](../../plugins/phoenixlucky--zerotoken-skill/INSIGHT.md#research-q03) 需求更新时机械替换旧方案可能影响仍有效要求，须结合文档的追加确认及上级约束；[Q04](../../plugins/phoenixlucky--zerotoken-skill/INSIGHT.md#research-q04) 工具有文件副作用。

> **建议**：[Q05](../../plugins/phoenixlucky--zerotoken-skill/INSIGHT.md#research-q05) 假设以风险分层任务同时衡量 token 和质量可识别适用边界。

[查看完整分析](../../plugins/phoenixlucky--zerotoken-skill/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1423550179-root"></a>

## [会话导航器](../../plugins/anlerway--dsh-session-navigator/INSIGHT.md)

[![GitHub ★ 49](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=49&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Anlerway/dsh-session-navigator) [![npm 30d 3,450](https://img.shields.io/static/v1?label=npm+30d&message=3%2C450&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-session-navigator) [![最新发布 2026-12-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-session-navigator)

> **用途**：长期维护多个工作区的用户需要查找、浏览和归类 DSH 历史会话。

> **亮点**：面板为多个会话提供独立的浏览入口和设置，其列表与 DSH 的原生会话事实对照。[Q01](../../plugins/anlerway--dsh-session-navigator/INSIGHT.md#research-q01)

> **思考**：会话事件同步之外，Host 监听部分未发事件的原生存储操作并使读取缓存失效。[Q02](../../plugins/anlerway--dsh-session-navigator/INSIGHT.md#research-q02)

> **建议**：未验证假设：独立检索和变化同步可缩短会话复用前的定位时间。[Q03](../../plugins/anlerway--dsh-session-navigator/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/anlerway--dsh-session-navigator/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1422100577-root"></a>

## [全局 MCP & Skill](../../plugins/yunzhouli-hub--dsh-overall-mcp/INSIGHT.md)

[![GitHub ★ 28](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=28&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/YunzhouLi-hub/dsh-overall-mcp)

> **用途**：维护多 profile 的人员反复核对 MCP 配置、查找缺项及来源，当前靠逐份手查配置。

> **亮点**：维护人员可一次查看登记条目、来源及工具连接状态。[Q01](../../plugins/yunzhouli-hub--dsh-overall-mcp/INSIGHT.md#research-q01)

> **思考**：缺必需字段与缺可选字段分别统计，界面回显遮蔽密钥；不等于仓库来源可信或实际工具范围合规。[Q02](../../plugins/yunzhouli-hub--dsh-overall-mcp/INSIGHT.md#research-q02)

> **建议**：未验证假设：集中查看注册表、合并与工具实际连接可减少跨 profile 排查。[Q03](../../plugins/yunzhouli-hub--dsh-overall-mcp/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/yunzhouli-hub--dsh-overall-mcp/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333298104-root"></a>

## [千星沙箱知识工具箱](../../plugins/duduk233--dsh-plugin-miliastra-toolbox/INSIGHT.md)

[![GitHub ★ 43](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=43&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/duduk233/dsh-plugin-miliastra-toolbox) [![npm 30d 941](https://img.shields.io/static/v1?label=npm+30d&message=941&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-miliastra-toolbox) [![最新发布 2026-12-13](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-13&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-miliastra-toolbox)

> **用途**：编辑器作者反复排查控件时要确认引用资料对应正确执行端。

> **亮点**：把客户端标题检索和取文接进会话，减少切换页面的操作。[Q01](../../plugins/duduk233--dsh-plugin-miliastra-toolbox/INSIGHT.md#research-q01)

> **思考**：工具关闭后技能仍能出现，搜索空值也不能证明资料不存在。[Q02](../../plugins/duduk233--dsh-plugin-miliastra-toolbox/INSIGHT.md#research-q02)

> **建议**：查找前先标明执行端，可能减少两类文档混用。[Q03](../../plugins/duduk233--dsh-plugin-miliastra-toolbox/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/duduk233--dsh-plugin-miliastra-toolbox/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1446450648-root"></a>

## [古法编程](../../plugins/liujiangnanchenjbguo--dsh-gufa-code/INSIGHT.md)

[![GitHub ★ 51](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=51&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/liujiangnanchenjbguo/dsh-gufa-code) [![npm 30d 23,562](https://img.shields.io/static/v1?label=npm+30d&message=23%2C562&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-gufa-code) [![最新发布 2026-12-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-gufa-code)

> **用途**：开发者亲手编辑项目文件，并让 DSH 在同一工作区核阅和解释修改。

> **亮点**：[Q01](../../plugins/liujiangnanchenjbguo--dsh-gufa-code/INSIGHT.md#research-q01) 同屏结合已有会话与项目编辑。[Q02](../../plugins/liujiangnanchenjbguo--dsh-gufa-code/INSIGHT.md#research-q02) 文件读取、保存和冲突有真实 Host 接线。

> **思考**：[Q02](../../plugins/liujiangnanchenjbguo--dsh-gufa-code/INSIGHT.md#research-q02) 版本检查是有条件的，热替换可能保留旧实现。[Q03](../../plugins/liujiangnanchenjbguo--dsh-gufa-code/INSIGHT.md#research-q03) 终端和外部 SSH 权限要另外核对。

> **建议**：[Q04](../../plugins/liujiangnanchenjbguo--dsh-gufa-code/INSIGHT.md#research-q04) 同任务比较实际保存、冲突和切换次数，判断是否节约交付时间。

[查看完整分析](../../plugins/liujiangnanchenjbguo--dsh-gufa-code/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1343002927-root"></a>

## [喵缓存账单](../../plugins/phant0meow--dsh-meow-cachebilling/INSIGHT.md)

[![GitHub ★ 50](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=50&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Phant0Meow/dsh-meow-cachebilling) [![npm 30d 2,588](https://img.shields.io/static/v1?label=npm+30d&message=2%2C588&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/meow-cachebilling) [![最新发布 2026-10-07](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-07&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/meow-cachebilling)

> **用途**：已有DSH用户想理解缓存高命中仍增费，可对一个已知价表会话观察；未匹配模型不作账单，见 [Q01](../../plugins/phant0meow--dsh-meow-cachebilling/INSIGHT.md#research-q01)。

> **亮点**：把缓存读/未命中/输出价格与step/turn/session组织到上下文弹层，并给模型峰谷桶的历史曲线，便于针对当前会话追问费用来源，见 [Q01](../../plugins/phant0meow--dsh-meow-cachebilling/INSIGHT.md#research-q01)至 [Q03](../../plugins/phant0meow--dsh-meow-cachebilling/INSIGHT.md#research-q03)。

> **思考**：usage口径与flash兜底不保证现金正确；逐位置平均不是同群体总成本，失效标签非缓存过期证明，历史落盘可降级，见 [Q02](../../plugins/phant0meow--dsh-meow-cachebilling/INSIGHT.md#research-q02)至 [Q04](../../plugins/phant0meow--dsh-meow-cachebilling/INSIGHT.md#research-q04)。

> **建议**：同任务同质量的续窗/换窗净成本实验，纳入重读和人类交接；不降总费或质量/时间损失抵消即推翻，原版未实现该策略，见 [Q05](../../plugins/phant0meow--dsh-meow-cachebilling/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/phant0meow--dsh-meow-cachebilling/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1454103024-host-dudu-plugin"></a>

## [嘟嘟（Dudu）](../../plugins/weiwenhao--dudu--host-dudu-plugin/INSIGHT.md)

[![GitHub ★ 192](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=192&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/weiwenhao/dudu) [![npm 30d 1,961](https://img.shields.io/static/v1?label=npm+30d&message=1%2C961&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-dudu) [![最新发布 2026-12-03](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-03&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-dudu)

> **用途**：开发负责人在看板交接一项工作，并根据会话提问继续决策，最后核对结案。

> **亮点**：[Q01](../../plugins/weiwenhao--dudu--host-dudu-plugin/INSIGHT.md#research-q01) 把议题和真实 DSH 会话做成持久对应，[Q02](../../plugins/weiwenhao--dudu--host-dudu-plugin/INSIGHT.md#research-q02) 让待答进入负责人的议题反馈路径。

> **思考**：[Q01](../../plugins/weiwenhao--dudu--host-dudu-plugin/INSIGHT.md#research-q01) 的会话启动可能先于绑定，[Q02](../../plugins/weiwenhao--dudu--host-dudu-plugin/INSIGHT.md#research-q02) 的回复保存、送达、结案和终止各有不同的失败边界。

> **建议**：[Q03](../../plugins/weiwenhao--dudu--host-dudu-plugin/INSIGHT.md#research-q03) 检验关联会话能否缩短找回与交接时间，并维持送达率和退出的可验证性。

[查看完整分析](../../plugins/weiwenhao--dudu--host-dudu-plugin/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334055906-root"></a>

## [子 Agent 监控面板](../../plugins/mombrane--dsh-subagent-monitor/INSIGHT.md)

[![GitHub ★ 30](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=30&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Mombrane/dsh-subagent-monitor) [![npm 30d 1,049](https://img.shields.io/static/v1?label=npm+30d&message=1%2C049&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@leetoners/dsh-ui-subagent-monitor) [![最新发布 2026-09-14](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-14&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@leetoners/dsh-ui-subagent-monitor)

> **用途**：面向同时委派多个子 Agent 的 DSH Web 用户，集中查看当前会话直接孩子的状态与用量，再打开具体对话核查结果。

> **亮点**：真实增量是把全局生命周期按直接父ID过滤，并用持久子目录补齐卡片、用量及导航；同step用量替换和压缩影子价格避免部分重复计数与占用只增不减。见 [Q02](../../plugins/mombrane--dsh-subagent-monitor/INSIGHT.md#research-q02)、[Q03](../../plugins/mombrane--dsh-subagent-monitor/INSIGHT.md#research-q03)。

> **思考**：集中展示会不会让旧或估计数据看起来像当前事实？历史回填结局未知、同child多run可能取旧条、切会话失败仍保留旧行；用量按会话累计而非单run精确账单。见 [Q02](../../plugins/mombrane--dsh-subagent-monitor/INSIGHT.md#research-q02)至[Q04](../../plugins/mombrane--dsh-subagent-monitor/INSIGHT.md#research-q04)。

> **建议**：待验证方向是显式分开run/session口径，并带请求序号、新鲜度和切会话清行；用继续运行、交错响应与断网反例核对错误归属和人工查证，若不减少误判则只定位导航。见 [Q06](../../plugins/mombrane--dsh-subagent-monitor/INSIGHT.md#research-q06)。

[查看完整分析](../../plugins/mombrane--dsh-subagent-monitor/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1276714299-root"></a>

## [嵌入式工作台](../../plugins/amethystluna--embedded-workbench/INSIGHT.md)

[![GitHub ★ 29](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=29&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/AmethystLuna/embedded-workbench) [![npm 30d 3,820](https://img.shields.io/static/v1?label=npm+30d&message=3%2C820&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-embedded-workbench) [![最新发布 2026-10-31](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-31&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-embedded-workbench)

> **用途**：面向已有固件仓库和工具链的开发者，按当前异常、构建或并发问题加载方法，以可复现修复而非报告格式作为结果，见[Q01](../../plugins/amethystluna--embedded-workbench/INSIGHT.md#research-q01)。

> **亮点**：[Q01](../../plugins/amethystluna--embedded-workbench/INSIGHT.md#research-q01)的按需领域材料与风险比例流程，[Q02](../../plugins/amethystluna--embedded-workbench/INSIGHT.md#research-q02)的持久来源去重和可选状态服务降级，形成比全量复制提示更可控的接线。方法和宿主能力的组合有局部增量，不宣称原创硬件知识或已测缺陷降低。

> **思考**：[Q03](../../plugins/amethystluna--embedded-workbench/INSIGHT.md#research-q03)确认“计划核查门”是提示消息，没有代码级拦截计划或校验证据；静态fact-check不证明状态机、并发和超时行为。出现核查章节不能作为固件交付通过。

> **建议**：[Q05](../../plugins/amethystluna--embedded-workbench/INSIGHT.md#research-q05)提出未验证的版本绑定逐声称证据层，用计划摘要和代码版本暴露陈旧核查，并区分静态确认与行为未验。若对照无法减少误放行或维护负担更大就停止。

[查看完整分析](../../plugins/amethystluna--embedded-workbench/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1418691015-root"></a>

## [提示词与错误经验面板](../../plugins/1015677515--dsh-prompt-errornotes-desk/INSIGHT.md)

[![GitHub ★ 6](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=6&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/1015677515/dsh-prompt-ErrorNotes-desk)

> **用途**：维护 Agent 提示及错误经验的操作者可先审核模型草稿。

> **亮点**：[Q01](../../plugins/1015677515--dsh-prompt-errornotes-desk/INSIGHT.md#research-q01) 把错误草稿和提示管理接进宿主。

> **思考**：[Q03](../../plugins/1015677515--dsh-prompt-errornotes-desk/INSIGHT.md#research-q03) 模型自述有误判，状态并发写也需验证。

> **建议**：[Q05](../../plugins/1015677515--dsh-prompt-errornotes-desk/INSIGHT.md#research-q05) 比较可追溯提示对审核的帮助。

[查看完整分析](../../plugins/1015677515--dsh-prompt-errornotes-desk/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334015817-root"></a>

## [文件检索](../../plugins/jiyr0119--dsh-workspace-explorer/INSIGHT.md)

[![GitHub ★ 56](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=56&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Jiyr0119/dsh-workspace-explorer) [![npm 30d 1,880](https://img.shields.io/static/v1?label=npm+30d&message=1%2C880&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@jiyr0119/dsh-workspace-explorer) [![最新发布 2026-11-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@jiyr0119/dsh-workspace-explorer)

> **用途**：需要在 DSH 对话中反复定位源码的开发者，可从侧栏把命中的文件带回当前会话。

> **亮点**：[Q01](../../plugins/jiyr0119--dsh-workspace-explorer/INSIGHT.md#research-q01) 和 [Q02](../../plugins/jiyr0119--dsh-workspace-explorer/INSIGHT.md#research-q02) 把内容命中与会话里的原生预览接起来。[Q03](../../plugins/jiyr0119--dsh-workspace-explorer/INSIGHT.md#research-q03) 另有版本核对与保存后差异回看。

> **思考**：[Q02](../../plugins/jiyr0119--dsh-workspace-explorer/INSIGHT.md#research-q02) 的有界搜索可能漏项，[Q03](../../plugins/jiyr0119--dsh-workspace-explorer/INSIGHT.md#research-q03) 的版本检查与原子替换也需要验证实际外部编辑竞争。

> **建议**：[Q04](../../plugins/jiyr0119--dsh-workspace-explorer/INSIGHT.md#research-q04) 提出提交时并列提示搜索根、会话根及读取版本，可检验它会不会减少误插与误保存。

[查看完整分析](../../plugins/jiyr0119--dsh-workspace-explorer/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1451414511-root"></a>

## [文渊阁](../../plugins/suifei--dsh-ai-team/INSIGHT.md)

[![GitHub ★ 79](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=79&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/suifei/dsh-ai-team) [![npm 30d 55,405](https://img.shields.io/static/v1?label=npm+30d&message=55%2C405&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@suifei/dsh-ai-team) [![最新发布 2026-12-07](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-07&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@suifei/dsh-ai-team)

> **用途**：维护者并行处理可单独验收的交付，希望能回看谁在处理、提交了什么和由谁验收。

> **亮点**：执行、退回与验收用显式状态和证据承接，暂缓的唤醒可以跨运行周期恢复。[Q01](../../plugins/suifei--dsh-ai-team/INSIGHT.md#research-q01) [Q02](../../plugins/suifei--dsh-ai-team/INSIGHT.md#research-q02)

> **思考**：项目装到哪个 profile 就影响哪个 profile 的权限，项目目录选择无法提供宿主级隔离。[Q03](../../plugins/suifei--dsh-ai-team/INSIGHT.md#research-q03)

> **建议**：小型并行审阅有机会减少人工催办和恢复时的重述，取决于审阅开销、状态可靠性及模型成本。[Q04](../../plugins/suifei--dsh-ai-team/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/suifei--dsh-ai-team/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335211378-root"></a>

## [无限五代 IG5](../../plugins/minglink--dsh-infinite-gen-5/INSIGHT.md)

[![GitHub ★ 5,236](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=5%2C236&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Minglink/dsh-infinite-gen-5)

> **用途**：审核者需要判断历史许可、工具回报与最终交付是否一致。

> **亮点**：[Q01](../../plugins/minglink--dsh-infinite-gen-5/INSIGHT.md#research-q01) 相较单独审批截图，事后日志还提供错误标志与详情，便于发现需要复查的记录。

> **思考**：[Q02](../../plugins/minglink--dsh-infinite-gen-5/INSIGHT.md#research-q02) 缺文件也能返回零条。页面看起来空白时，审核者拿什么证明来源齐全？

> **建议**：[Q03](../../plugins/minglink--dsh-infinite-gen-5/INSIGHT.md#research-q03) 建议在离线审核表分别列来源、完整性和交付证据，比较缺行样本的误签率。

[查看完整分析](../../plugins/minglink--dsh-infinite-gen-5/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1411325562-root"></a>

## [智能 UI](../../plugins/gulagala001--dsh-intelligent-ui/INSIGHT.md)

[![GitHub ★ 28](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=28&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/gulagala001/dsh-intelligent-ui) [![npm 30d 1,294](https://img.shields.io/static/v1?label=npm+30d&message=1%2C294&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-intelligent-ui) [![最新发布 2026-10-17](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-17&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-intelligent-ui)

> **用途**：需要重复调整分摊或模拟参数的工作区成员，以文字答复重问或自己改表作为原办法。

> **亮点**：用户可在会话中重复调整数值，减少用普通文字重问相同公式。[Q01](../../plugins/gulagala001--dsh-intelligent-ui/INSIGHT.md#research-q01)

> **思考**：Host 请求经过 connection 拒绝判定，再以会话、轮、步骤与块序号验证助手当时的完整源文。[Q02](../../plugins/gulagala001--dsh-intelligent-ui/INSIGHT.md#research-q02)

> **建议**：未验证假设：相同公式重复输入时，本地交互可以减少重问次数。[Q03](../../plugins/gulagala001--dsh-intelligent-ui/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/gulagala001--dsh-intelligent-ui/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1335248751-packages-dsh-liangshen"></a>

## [梁神模式](../../plugins/damonkoy--dsh-web-ui--packages-dsh-liangshen/INSIGHT.md)

[![GitHub ★ 31](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=31&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/DamonKoy/dsh-web-ui) [![npm 30d 104,387](https://img.shields.io/static/v1?label=npm+30d&message=104%2C387&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-liangshen) [![最新发布 2026-11-16](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-16&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-liangshen)

> **用途**：适合研究同一模型在不同 DSH 预设下首轮行为的开发者，见 [Q01](../../plugins/damonkoy--dsh-web-ui--packages-dsh-liangshen/INSIGHT.md#research-q01)。

> **亮点**：把首步工具约束和后续工具恢复合入同一会话，额外引入事件门控与延迟，见 [Q01](../../plugins/damonkoy--dsh-web-ui--packages-dsh-liangshen/INSIGHT.md#research-q01)。

> **思考**：首轮过滤会否省略项目指令，预设同步会否覆盖已有修改？英语推理短语和少量作者成绩不足以解释成功，见 [Q02](../../plugins/damonkoy--dsh-web-ui--packages-dsh-liangshen/INSIGHT.md#research-q02) 与 [Q03](../../plugins/damonkoy--dsh-web-ui--packages-dsh-liangshen/INSIGHT.md#research-q03)。

> **建议**：用包含关键首轮工作区指令的任务对照三种模式，可以检验分段是否保留收益且不牺牲指令遵守，见 [Q03](../../plugins/damonkoy--dsh-web-ui--packages-dsh-liangshen/INSIGHT.md#research-q03)。

[查看完整分析](../../plugins/damonkoy--dsh-web-ui--packages-dsh-liangshen/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1415863200-root"></a>

## [模型接力](../../plugins/airisey--dsh-model-failover/INSIGHT.md)

[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Airisey/dsh-model-failover)

> **用途**：已有多个provider的DSH用户在额度/短时故障下推进可回滚任务，以正确产物和总成本验收，不以吐字/绿数/继续次数当完成。见[Q01](../../plugins/airisey--dsh-model-failover/INSIGHT.md#research-q01)。

> **亮点**：以可见输出提交点约束一次调用内的静默混流，把候选选择、真实调用和会话×模板隔离组织为恢复机制；可借鉴的是边界与接线，不是已证明任务正确率或工具事务恢复。见[Q02](../../plugins/airisey--dsh-model-failover/INSIGHT.md#research-q02)。

> **思考**：已提交内容后的抛错/idle可能没有补错误finish却记good；enabled只缩候选仍可重试首模型，全局继续默认独立开启且等待后不重读开关。可见提交、停止与业务办结不能互相替代，源码条件未作运行复现，见[Q02](../../plugins/airisey--dsh-model-failover/INSIGHT.md#research-q02)、[Q03](../../plugins/airisey--dsh-model-failover/INSIGHT.md#research-q03)。

> **建议**：先修终态/开关/待补与空probe等具体语义，再用宿主工具回执/未决摘要约束恢复，比较小修补、关继续和人工查询；若无重复动作/纠错成本净改善就否定独立方向。尚未实现/验证，见[Q05](../../plugins/airisey--dsh-model-failover/INSIGHT.md#research-q05)。

[查看完整分析](../../plugins/airisey--dsh-model-failover/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1445929794-root"></a>

## [游戏工作室预设包](../../plugins/highho--dsh-game-studio-presets/INSIGHT.md)

[![GitHub ★ 37](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=37&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/highho/dsh-game-studio-presets)

> **用途**：独立团队每轮更新设计文档后，需要测试者交回能逐步执行的回归计划。

> **亮点**：把测试角色、派发目标和报告要求配在一起，减少重复解释验收格式的工作。[Q01](../../plugins/highho--dsh-game-studio-presets/INSIGHT.md#research-q01)

> **思考**：安装时可混放的技能，卸载时还能保住吗？脚本按整个目标目录清理，必须隔离部署。[Q02](../../plugins/highho--dsh-game-studio-presets/INSIGHT.md#research-q02)

> **建议**：给每条回归用例附设计编号，或能更快发现缺少测试的判据。[Q03](../../plugins/highho--dsh-game-studio-presets/INSIGHT.md#research-q03)

[查看完整分析](../../plugins/highho--dsh-game-studio-presets/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1444141525-root"></a>

## [边做边压 Live Compact](../../plugins/tranquillitatis-lab--dsh-live-compact/INSIGHT.md)

[![GitHub ★ 492](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=492&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Tranquillitatis-Lab/dsh-live-compact) [![npm 30d 11,045](https://img.shields.io/static/v1?label=npm+30d&message=11%2C045&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-live-compact) [![最新发布 2026-12-22](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-22&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-live-compact)

> **用途**：排查长日志时，开发者想缩短旧输出，又能回查最初的报错。

> **亮点**：[Q02](../../plugins/tranquillitatis-lab--dsh-live-compact/INSIGHT.md#research-q02) 本地提取在替换上下文前复查备份和会话状态，减少用过期卡片覆盖新进展的风险。

> **思考**：[Q02](../../plugins/tranquillitatis-lab--dsh-live-compact/INSIGHT.md#research-q02) 原摘要分支在附加备份失败后仍可继续返回结果。关键日志还能从哪里找回？

> **建议**：[Q03](../../plugins/tranquillitatis-lab--dsh-live-compact/INSIGHT.md#research-q03) 可用已知错误行检验回查成功率，把找回时间纳入压缩收益。

[查看完整分析](../../plugins/tranquillitatis-lab--dsh-live-compact/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333496313-root"></a>

## [飞书 DSH 机器人](../../plugins/plutokeating--dsh-lark-bot/INSIGHT.md)

[![GitHub ★ 41](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=41&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/PlutoKeating/dsh-lark-bot) [![npm 30d 2,163](https://img.shields.io/static/v1?label=npm+30d&message=2%2C163&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-lark-bot) [![最新发布 2026-08-25](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-25&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-lark-bot)

> **用途**：用飞书沟通开发、需要远程追踪 DSH 任务的人，可在既有会话中接收状态和结果。

> **亮点**：用会话范围和持久任务账本把远程消息、运行状态和恢复接入飞书渠道。[Q01](../../plugins/plutokeating--dsh-lark-bot/INSIGHT.md#research-q01) [Q02](../../plugins/plutokeating--dsh-lark-bot/INSIGHT.md#research-q02)

> **思考**：中断只说明没有终态；旧 running 不自动重跑。审批策略有 allow 和低风险直通，卡片不能证明每次都会询问。[Q02](../../plugins/plutokeating--dsh-lark-bot/INSIGHT.md#research-q02) [Q03](../../plugins/plutokeating--dsh-lark-bot/INSIGHT.md#research-q03)

> **建议**：给外部动作独立回执供显式重试前对账，比较未知结果的重复率和恢复成本；无改善就撤回。[Q04](../../plugins/plutokeating--dsh-lark-bot/INSIGHT.md#research-q04)

[查看完整分析](../../plugins/plutokeating--dsh-lark-bot/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1333141598-root"></a>

## [鲸屿 Whale Isle](../../plugins/chisaalter--whaleisle/INSIGHT.md)

[![GitHub ★ 200](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=200&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ChisaAlter/WhaleIsle)

> **用途**：希望同窗口完成DSH对话与文件/终端/Git的桌面用户。

> **亮点**：[Q01](../../plugins/chisaalter--whaleisle/INSIGHT.md#research-q01)、[Q02](../../plugins/chisaalter--whaleisle/INSIGHT.md#research-q02)桌面统一生命周期、独立home与真实Host准入协调，基础Agent继承上游。

> **思考**：[Q03](../../plugins/chisaalter--whaleisle/INSIGHT.md#research-q03)排空注册操作非业务任务结束，force更新/退出deadline可继续；未知远端结果不能当取消成功。

> **建议**：[Q04](../../plugins/chisaalter--whaleisle/INSIGHT.md#research-q04)将已有forced/pending诊断形成重开待对账收据可探索，日志同效或提示误导即否定。

[查看完整分析](../../plugins/chisaalter--whaleisle/INSIGHT.md) · [返回表格](#category-index)

<a id="plugin-1334800188-root"></a>

## [鲸鱼女仆 UI 根工程资源](../../plugins/yunxiiqwq--dsh-maid-whale-ui/INSIGHT.md)

[![GitHub ★ 48](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=48&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/yunxiiQwQ/dsh-maid-whale-UI)

> **用途**：使用者定位正确安装包，维护者查CI/构建路径；根本身不是运行主题。见 [Q01](../../plugins/yunxiiqwq--dsh-maid-whale-ui/INSIGHT.md#research-q01)。

> **亮点**：中英导航与维护门禁索引；子包功能不重复计为根运行贡献。见 [Q03](../../plugins/yunxiiqwq--dsh-maid-whale-ui/INSIGHT.md#research-q03)。

> **思考**：private根没有DSH入口；旧EXE hash检查后重建，脚本未生成新SHA或证明发行源码一致，CI非Host验收。见 [Q02](../../plugins/yunxiiqwq--dsh-maid-whale-ui/INSIGHT.md#research-q02)。

> **建议**：复用manifest/CI建立单一安装与发行映射，五静态情形证伪；发布页足够则仅链接。见 [Q04](../../plugins/yunxiiqwq--dsh-maid-whale-ui/INSIGHT.md#research-q04)。

[查看完整分析](../../plugins/yunxiiqwq--dsh-maid-whale-ui/INSIGHT.md) · [返回表格](#category-index)

[全部分类](INDEX.md) · [返回首页](../../../README.md)

## 更新时间

2026-12-23
