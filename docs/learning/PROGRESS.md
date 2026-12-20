# 当前学习进度

更新时间：2026-12-21（Asia/Shanghai）。

2026-12-18在Mac完成第五章Pod控制器书面评估（P22–P32），PC01至PC09共9／9项书面达标，实操评估尚未完成。12月21日本次学习结束：Service的S1–S6全部完成、无遗留待答，其中S1／S4／S5／S6书面通过，S2／S3辅导后复盘通过，首答与帮助程度保留，不据此确认Service正式整章等级。观看登记仍为P33，最新S6对应P38外部流量策略的部分；不把知识练习或助手预读计作逐集观看完成。下次优先P36后半internalTrafficPolicy，尚未布置／验证，详见PENDING.md 4.170及[Service预习索引](video-notes/P033-P040-Service-预习索引.md)。无新实操，实际学习时长未知，保存结束草稿；本次按用户要求本地checkpoint交专用会话上传，GitHub成功以回执为准。

## 1 当前进度概览

2026-11-02 用户报告已学习 P16–P18，并提交全部六道 Pod 生命周期场景题。当轮三类探针用途、Service 静态后端选择、退出按 Always 恢复与退避等有新增书面正确证据，并布置 R1–R3 复盘；后续作答与当前状态见下文。原始日期、回答、输出和纠正过程保留在 [PENDING.md](PENDING.md)。

2026-11-04 用户已完整提交 R1–R3 及收尾 C1–C2。init 失败重试范围、Never 不重试与 Pod Failed／app 未启动、startup 门控、readiness 失败不直接重启及就绪恢复、describe／上一实例日志命令、JSONPath 读取 UID 并与历史记录比较均有书面通过证据，该轮题目已收尾。R2 中“流量为 0”已限定为该 Pod 不再接收普通 Service 新流量，不能推断整个 Service 无流量。课程位置仍为 P18，无新实操，详见 PENDING.md 4.30–4.31。

2026-11-04 综合 B1–B5 与短复盘 F1–F2 均已提交，F1a 最后补填已通过，该轮没有遗留待答题。NotFound／Namespace 查询、退出预算／超时结论、同卷原理与文件路径、HTTP／TCP 和用途区分等书面证据保留，反馈见 PENDING.md 4.36；没有新增实操。

2026-11-05 用户报告已看完 P19、P20、P21，观看位置更新为 P21。复用已校验课程笔记，按请求布置 Q1–Q5：readiness 连续阈值、startup 配置审阅、重启身份与文件持久性、postStart 失败、Scheduler 故障与节点执行。五题均待答，尚无本轮答案、评分或新实操；观看完成不等于掌握，详见 PENDING.md 4.37。此前未验证细节不自动通过，实际学习时长仍未知。

2026-11-10 用户提交 Q1–Q3：Q1 连续计数书面通过；Q3 Pod／容器身份、可写层和 emptyDir 结果书面通过，emptyDir 保留原因已补正；Q2 的非法字段及阈值后处理答错或不确定，待复盘。Q4–Q5 仍待答，无新实操，详见 [PENDING.md](PENDING.md) 4.38。

同日用户完成 Q2a／b 复盘，正确指出 startup 的 `successThreshold` 必须改为 1，并说明约 300 秒连续失败窗口及容器按 Always 重启。Q2 书面通过，Q1–Q3 已书面收尾；Q4–Q5 仍待答，见 [PENDING.md](PENDING.md) 4.39。

2026-11-19 用户提交 Q4：生命周期钩子机制识别正确，误认为外部钩子失败不导致容器重启，排查答不知道。已解释 postStart 失败触发容器终止、Always 下恢复，以及配置／接收端监听／节点访问的排查链；Q4a／b 讲解后复盘待答，Q5 尚未提交，详见 PENDING.md 4.40。无新观看报告、实操或等级评估。

同日 Q4 复盘：用户正确解释钩子失败后由 kubelet 终止容器、再按策略处理，并提出将请求端口改为 9090；两部分讲解后书面通过。验收提出再次请求并检查回调结果，方向正确但证据不足，现仅补 Q4b 的真实钩子执行与容器恢复证据，见 PENDING.md 4.41；Q5 未提交。

同日 Q4b 验收续答：用户指出未修正钩子也能手动访问正确端口，因此手动 200 不能证明钩子成功，并选择回调日志、Pod 事件及后续容器状态作为验收证据。验收思路讲解后书面通过，助手补充各证据的具体成功标准；Q4 全题收尾，接续未答的 Q5，见 [PENDING.md](PENDING.md) 4.42。保留首答和帮助情况，无本轮实操或新增等级。

2026-11-22 用户提交 Q5：Q5a 正确解释已有 Pod 不因 Scheduler 停止而停止、新 Pod 卡在调度环节，书面通过；Q5b 的节点管理、运行时、镜像仓库及 etcd 保存 Pod 信息方向正确，但将 kubelet 通信对象写成 kubectl、拉取主体写成容器。已补正 API Server 入口及 kubelet 请求 containerd 拉取的链路，仅这两个点待复述，见 [PENDING.md](PENDING.md) 4.43。无新观看、实操或等级评估。

同日 Q5b 续答：通过 API Server 获取 Pod 信息方向正确，已在帮助后正确串联 kubelet 请求 containerd 拉取镜像；仍说状态经 API Server 上报给 kubectl、containerd 位于 Pod 内。已用组件位置与通信图再次区分状态上报、客户端查询和节点运行时，现仅这两处待复盘，见 [PENDING.md](PENDING.md) 4.44。保留进步及首答，不将 Q5b 整题记为通过。

同日 Q5b 再续答：正确解释关闭 kubectl 不影响节点 kubelet 管理，写对状态上报路径，并确认 containerd 位于节点、可先于应用容器运行；上述部分讲解后书面通过。“不依赖 kubelet”按服务进程可独立运行理解正确，助手保留 K8s 中仍由 kubelet 请求拉取的边界。查询路径仍用 kubelet 起头，现仅补人工运行 kubectl 查询时的请求／返回路径，见 [PENDING.md](PENDING.md) 4.45。首句第二个 kubectl 结合理由按 kubelet 笔误处理，无新增实操。

同日用户补齐人工查询：明确由命令行 kubectl 查询 Pod 状态，写出 kubectl↔API Server↔etcd，剩余查询部分讲解后书面通过。Q5 全题及本轮 Q1–Q5 均收尾，无遗留待答题；首答与帮助过程保留，详见 [PENDING.md](PENDING.md) 4.46。建议后续沿课程进入 P22 控制器，未记作用户已观看、已掌握或已开始章末评估；本轮无实操，学习时长仍未知。

同日新会话按本地记录接续：已给出 P22 控制器的入门讲解，并布置一题新场景书面理解检查，尚待用户作答。课程观看位置仍为 P21；讲解与出题不等于 P22 已观看或掌握，也未启动章末评估。远端 GitHub 本轮尚未实时核对，见 [PENDING.md](PENDING.md) 4.47。

2026-11-23 用户完成 T1：T1a 的 RS 补建及 3 个 Pod／2 个 Ready、T1b 的 Scheduler 与节点 kubelet／containerd 分工均首次书面答对；T1c 正确指出对象数不等于 Ready 数，但把 Deployment、API Server、etcd 与“当前副本对象数”的关系混在一起，并将正常运行近似等同于 Ready。核心判断通过，仅数据来源与就绪条件待讲解后复盘，见 [PENDING.md](PENDING.md) 4.48。无观看 P22 的报告、实操或章末等级。

同日 T1c 讲解后复盘：能明确 `spec.replicas` 是声明式期望、不代表当前 Ready 数，并正确说明 2 个 Ready 是当前就绪状态；仍将题设实际存在的 3 个 Pod 对象表述成定义／期望数量。已补清期望、实际对象数、Ready 数三个独立观察点；T1a 的正确计数保留，新场景 T2 待答，见 [PENDING.md](PENDING.md) 4.49。不记作无提示独立通过或 P22 已观看。

同日 T2 讲解后练习：正确写出题设的期望 4、实际 Pod 3、Ready 2，并判断 RS 会补 1 个 Pod、补建不保证立即就绪；书面练习通过，因紧接讲解不记作间隔后的独立检查。已衔接标签选择器与模板标签，布置新场景 T3 待答；课程观看位置仍 P21，见 [PENDING.md](PENDING.md) 4.50。

同日 T3 讲解后练习：正确算出 RS 按 `app: web` 选择器补 1 个后管理 3 个 Pod、命名空间共有 4 个，并指出 `app: api` 不匹配。T3 书面通过；已补充标签筛选与 `ownerReferences` 归属的边界，T4 待答，见 [PENDING.md](PENDING.md) 4.51。观看位置仍 P21，无新实操。

同日 T4 首答：正确指出标签匹配且无控制器 owner 的 Pod A 可被 RS `web` 收养，T4a 通过；T4b 将是否另建 Pod 系于被收养 Pod 是否 Ready。已解释 RS 依据期望与受控 Pod 数调整，Ready 不直接决定补建，T4b 仅这一点待讲解后复盘，见 [PENDING.md](PENDING.md) 4.52。无新实操或章末等级。

同日 T4b 讲解后复盘：正确答出收养后受控 Pod 2 个、Ready 1 个，且 A Pending 不会单独导致 RS 创建第 3 个；保留首答与帮助情况，T4 收尾。已引入 Pod 标签变化导致脱离选择器的假设场景 T5，待答，见 [PENDING.md](PENDING.md) 4.53。课程观看位置仍 P21。

同日用户表示暂时结束并要求同步；T5 尚未作答，保留为下次起点。本次学习时长未知，继续暂存，不生成满半小时正式记录；Windows 本地提交及专用会话上传按项目同步规则另行执行，不能将派单视为远端已收到，见 [PENDING.md](PENDING.md) 4.54。

同日恢复学习后的 T5 首答：T5b 正确指出 B 对象仍存在、因标签脱离 RS 选择器而补建；T5a 的“RS 管理 1、命名空间 2”对应补建前中间状态，未答原题要求的补建后结果。已区分时间点，仅 T5a 最终对象名称与数量待复盘，见 [PENDING.md](PENDING.md) 4.55。观看位置仍 P21，无新实操。

同日 T5a 复盘正确答出 RS 管理 A、C 共 2 个，命名空间 A、B、C 共 3 个；讲解后通过，T5 全题书面收尾。已衔接 RS 选择器与 Pod 模板标签关系，T6 书面审阅待答，见 [PENDING.md](PENDING.md) 4.56。无观看 P22–P24 的新报告或实操。

2026-11-24 用户完成 T6：正确判断选择器 `app: web` 与模板 `app: web, env: test` 可匹配，模板 `app: api, env: test` 不匹配；两小问讲解后书面通过。已讲解 `matchLabels` 与 `matchExpressions In` 的组合规则，T7 标签匹配题待答，见 [PENDING.md](PENDING.md) 4.57。课程观看位置仍 P21，无新实操或章末等级。

同日用户完成 T7：正确选出唯一匹配的 A，并分别指出 B 的 `env` 值、C 的 `app` 值、D 缺少 `env` 键；书面通过，无实际操作。用户随后报告已学到 P29，观看位置更新为 P29；此前未单独报告的 P22–P28 不据此逐项认定掌握或实操。P30 已依据核对的字幕开始 DaemonSet 概念衔接，T8 待答，见 [PENDING.md](PENDING.md) 4.58。

同日依据用户要求优先检验已观看的 P26–P29：复用核对过分 P／CID 的本地字幕并查 v1.22 官方 Deployment 文档，布置 D1 对照“只扩容”与“改 Pod 模板镜像”的书面场景，待答；原准备的 P30 DaemonSet T8 未发出、暂缓，不算用户未答。观看位置仍 P29，见 [PENDING.md](PENDING.md) 4.59。

同日 D1 作答：正确区分仅扩容不建新 RS／修订，与改模板镜像会产生新 RS 并逐步替换旧 Pod；未把 RollingUpdate 误认为立即删除全部旧 Pod。D1b 中“旧 Pod 按创建时间从新到旧删除”无题设保证，已结合 v1.22 默认滚动参数纠正；更新主线书面通过，精确删除顺序已解释未验证。D2 更新失败与回滚题待答，见 [PENDING.md](PENDING.md) 4.60。无真实集群操作。

同日 D2 作答：正确指出镜像更新请求成功不等于发布完成，能用 Pod 列表发现新 Pod 故障，并在另一小问写出 rollout status 作整体检查；回滚方向与“只恢复模板、不改变 replicas”均正确。原样 `depolyment` 拼写会导致命令失败，已补为 `deployment`；不推定已在集群执行或验证回滚。D3 指定修订回滚书面题待答，见 [PENDING.md](PENDING.md) 4.61。

同日 D3 作答：正确指出默认 undo 会回修订 2 而非所需的修订 1，选择 history、`undo --to-revision=1`、status 的命令类型与参数；但三条原样命令均重复 `depolyment` 拼写，不可直接执行。D3a 概念通过，D3b／c 可执行写法待讲解后迁移复盘，见 [PENDING.md](PENDING.md) 4.62；无真实集群操作。

同日 D3b／c 迁移复盘：history、undo 指定修订 2、status 及命名空间正确，但三条目标参数均写为 `store-api/web`，混淆资源类型与对象名且保留旧对象名。已解释 `deployment/store-api` 的结构，现仅问新对象的 `资源类型/对象名` 与一条 status 命令，见 [PENDING.md](PENDING.md) 4.63；仍无真实命令执行。

同日 D3 资源定位复盘：正确写出 `deployment/checkout` 与 `kubectl rollout status deployment/checkout -n orders-lab`，讲解后书面通过。D1–D3 的 Deployment 更新／回滚书面主线暂告一段落，保留原始命令错误与帮助情况；旧 Pod 精确删除顺序尚无用户独立复述，真实更新／回滚无实操证据。接续 P30 DaemonSet 入门 T8，用户观看位置仍 P29，见 [PENDING.md](PENDING.md) 4.64。

2026-12-12 用户报告已观看至 P33，观看位置更新为第六章 Service 概念原理 1；P30–P32 是第五章 Pod 控制器的 DaemonSet、Job、CronJob 内容。依据已校验的 P30 字幕、此次新核对的 P31–P33 分 P／CID 和 AI 字幕，以及 Kubernetes v1.22 对应官方资料，接续 T8 并布置 J1、S1 书面场景。三题尚待作答，不据观看报告认定第五章已掌握或已完成实操，也未启动正式章末技能图评估。见 [PENDING.md](PENDING.md) 4.65。

同日用户提交 T8a–c 首答：T8a 正确判断 Deployment 的 `replicas: 2` 不保证两个工作节点各一个 Pod；其理由将 DaemonSet 也说成没有逐节点机制，需纠正。T8b 将 DaemonSet 的目标误当成两个自由调度的副本；T8c 明确说不清新节点变化，并把 Deployment 的 `replicas: 2` 套到 DaemonSet。已解释 DaemonSet 按符合条件的节点维持 Pod、master 的题设污点无容忍时不纳入目标、新增无污点节点会增加该 DaemonSet 的 Pod。T8b／c 讲解后复盘待答；J1、S1 尚未提交。保留首答与帮助情况，见 [PENDING.md](PENDING.md) 4.66。

同日 T8b／c 讲解后复盘：用户正确列出原有目标节点 `node1`、`node2`，各一份、目标共 2 个；`node3` 符合条件加入后再增加一份，且 Deployment 的 `replicas: 2` 与 DaemonSet 的 Pod 数独立。T8 书面主线收尾，但这是紧接纠正的复盘，不能记作首次独立正确或间隔后的无提示检查；没有集群实操。下一步接收未答的 J1 Job／CronJob，S1 Service 保留待答，见 [PENDING.md](PENDING.md) 4.67。

同日 J1 首答：J1a 正确写出已成功 1 次、还需 2 次成功且失败 Pod 不计入成功，但“完成状态1”未明确说明整个 Job 是否完成；仅此判断待澄清。J1b 正确指出 `parallelism` 是并行运行目标且不保证任意时刻恰好 2 个运行中，书面通过。J1c 明确表示未见过 `concurrencyPolicy: Forbid`、不清楚，未计掌握；已讲解同一 CronJob 的前一次 Job 尚活跃时跳过本次新 Job，旧 Job 继续运行。下一步仅复盘 J1a 完成状态与 J1c；S1 仍待答，见 [PENDING.md](PENDING.md) 4.68。

同日 J1a／c 复盘：用户明确说明 `succeeded: 1` 未达到 `completions: 3`，因此 Job 整体未完成；正确判断 `Forbid` 下 10:01 跳过本次新 Job 创建，10:00 的旧 Job 继续运行。`pass` 一词已精确解释为跳过本次调度点，不是已有新 Job 被执行后停止。J1a／c 为讲解后书面通过，保留 J1c 首答“不清楚”；J1b 首答已通过。P30–P32 当前安排的 DaemonSet、Job／CronJob 入门书面检查收尾，不等于第五章正式评估或真实集群技能达标；下一步接续 P33 的 S1 Service，见 [PENDING.md](PENDING.md) 4.69。

同日用户明确选择开始实操，接续 Deployment 更新与回滚。已布置 L1：在 master 查询实际版本、三节点状态、全命名空间 Pod 及拟用独立命名空间 k8s-lab-rollout-20261212；等待用户执行和回传输出，尚无本轮实际结果。S1 Service 书面题保留待答、暂缓继续；观看位置 P33，既有实操证据不变，详见 [PENDING.md](PENDING.md) 4.70。

同日 L1 实际输出已提交：客户端／API Server 均为 v1.22.2，三节点 Ready、containerd 1.5.5，常驻系统 Pod Running／Ready；本轮目标 Namespace 查询 NotFound。另确认 k8s-lab-manifest-20261029/lab-web 存在且为 0/2、ImagePullBackOff，根因未查；此前对象存在性未知已由本次证据补齐。L1 初检操作完成，接续 L2 新建独立 Namespace、读取现有正常 Nginx 的实际镜像及拉取策略，待用户执行；尚未创建本轮应用。详见 [PENDING.md](PENDING.md) 4.71。

同日 L2 用户实际完成本轮 Namespace 创建并查询 Active；从正常 Nginx Pod 读出与交接一致的固定摘要镜像及 IfNotPresent。L2 通过，已提供 L3 的两副本 Deployment YAML、vim 编辑路径及 apply／rollout／对象查询命令，待用户执行。后续 v1／v2 是 APP_VERSION 控制的演示页面版本，属于 Pod 模板配置变更，不冒充 Nginx 镜像升级；尚无本轮应用创建或更新／回滚成功证据，见 [PENDING.md](PENDING.md) 4.72。

同日 L3 实际资源已创建：Deployment web、RS web-65bd89cf69 及两个 Pod 存在；两个 Pod 均在 node2，CrashLoopBackOff、各重启 5 次，Deployment READY 0/2、UP-TO-DATE 2、AVAILABLE 0，rollout status 在 120 秒超时。基线尚未可用，已布置 --previous 日志与 describe 收集真实报错、退出原因和事件，根因待查；不把它混为旧 lab-web 的镜像拉取故障，也不计作用户理论考核失败。见 [PENDING.md](PENDING.md) 4.73。

同日用户提供 L3 的上一实例日志与 describe，并提出查看容器配置：Nginx 报 daemon directive is duplicate in /etc/nginx/nginx.conf:87，Last State 为 Error、Exit Code 1，事件显示镜像已在节点、容器启动后退出。所查副本已定位为助手提供的 -g daemon 设置与配置文件冲突；daemon 的具体 on／off 值未读、尚未修复。下一步从同镜像正常 Pod 读取设置，再修正源 YAML，见 [PENDING.md](PENDING.md) 4.74。用户已新增实际 logs／describe 取证证据，应用尚未恢复。

同日用户通过 exec 读取同镜像正常容器，实际返回 87:daemon off;。已确认最小修复条件，指导用 vim 将本轮 Deployment 启动行改为 exec nginx，再 apply、检查 rollout／两个新副本及页面 v1；这些修复与验收操作尚待执行，不记为基线已恢复。见 [PENDING.md](PENDING.md) 4.75，原失败配置及退出证据保留。

同日用户报告修正后两个 Pod 均 Running／READY 1/1，访问均返回 demo version=v1，据此记 L3 基线验收通过；修复后无新原始输出，不编造 Pod 名、IP、实际修订或远程复验。用户要求继续 v2，已布置 L4：先记健康 v1 修订、打开观察窗口，仅改 APP_VERSION 并发布，再查对象／history 和两个页面 v2，尚待执行。见 [PENDING.md](PENDING.md) 4.76，真实回滚与清理尚未完成。

同日用户报告 v2 更新成功、两个 Pod 均 Running／READY 1/1、两个页面均为 demo version=v2，据此记 L4 结果通过；实际修订、RS／Pod 名和滚动过程原始输出未提交。用户要求直接回滚健康 v1，已布置 L5 的目标历史模板核对、指定修订 undo、rollout／对象／页面验收及本地 YAML 同步；健康 v1 实际修订号尚未取得，回滚尚待执行，见 [PENDING.md](PENDING.md) 4.77。

2026-12-13 用户反馈回滚后显示默认欢迎页并授权助手登录 master。远程实测回滚后的 revision 5 模板已为 v1、两副本 Ready，生成文件也有 v1，但 Nginx 1.6.2 实际 root=/var/www/html，助手示例却写入 /usr/share/nginx/html；源 YAML 还停留在 v2。助手已备份，用 vim 修正路径并同步源文件为 v1，server dry-run 后发布 revision 6；两新副本均 Running／1/1，master 分别访问 10.244.2.10、10.244.1.12 均 HTTP 200、demo version=v1，kubectl diff 为空。这是明确授权的助手代查／代修，不计为用户独立实操；此前用户报告及首答过程保留，见 [PENDING.md](PENDING.md) 4.78。

同日用户选择清理本轮实验。助手只读确认目标 Namespace 仍 Active，web Deployment、5 个 RS 和 2 个就绪 Pod 尚在；已提供 L6 由用户在 master 删除 k8s-lab-rollout-20261212、确认 NotFound 并核对 default 原有资源的命令，待实际执行，清理尚未完成。源 YAML 与备份保留作复盘资料，见 [PENDING.md](PENDING.md) 4.79。

同日用户亲手完成 L6：删除本轮 Namespace 返回 deleted，随后按名称查询 NotFound；default/nginx Deployment 仍 READY 1/1，原 kubernetes／nginx Service 均保留。清理验收通过，本轮 Deployment 配置更新／回滚及排障实操主题收尾，用户操作与助手代修分别保留，无正式章末等级。master 上 YAML 和备份保留；实验修订 6／Pod IP 随资源删除成为历史快照，不能再直接回滚。下次可按用户选择接回 P33 Service 的 S1，见 [PENDING.md](PENDING.md) 4.80，时长未知不正式归档。

同日用户表示回滚基础命令仍不熟悉，选择先继续巩固。已按 v1.22 文档讲解 history 列表／详情、undo 默认／指定修订、status 等待与对象／业务验收，区分 --revision 与 --to-revision、应用版本与修订号、集群模板与源 YAML。统一使用假设存在的 rollback-lab/web，未连接集群、重建或执行命令；讲解待反馈，既有实操证据保留且不据讲解确认熟练。观看仍 P33，S1 暂缓，见 [PENDING.md](PENDING.md) 4.81。

同日用户明确选择在 Windows 运行中的集群练习回滚。已安排 RB1 失败更新后回滚、RB2 指定修订两个场景，本轮先布置 RB0：检查实际版本／节点和独立 Namespace，再用修正后的 Nginx 路径创建两副本 v1，核对发布状态、历史和两个页面。新 Namespace 为 k8s-lab-rollback-20261213，源目录为 /root/k8s-labs/rollback-20261213；后续用 APP_VERSION=bad 模拟配置错误，暂未注入。全部待用户实际输出，助手未连接或代建；S1 继续暂缓，见 [PENDING.md](PENDING.md) 4.82。

同日用户明确实操希望只获取必要信息及要求、由自己组织命令。已将此偏好保存至项目规则和画像；后续默认不贴待练命令或脚本，提示与具体命令按需提供。RB0 状态仍待执行／待回传，无新增能力证据或考试，见 [PENDING.md](PENDING.md) 4.83。

同日按用户要求重发 RB0 必要题设、参数和验收标准，保留 RB0a／b／c 及空白回填模板，不提供操作命令、YAML 或脚本。要求核实版本／节点，建立两副本 v1 基线、记录实际修订，并从 master 验证两个 Pod 的页面。当前全部待实际结果，已开始创建者直接核对、不要求重建；见 [PENDING.md](PENDING.md) 4.84。

同日用户授权访问集群检查，助手仅只读验收：实际客户端／服务端 v1.22.2、三节点 Ready；k8s-lab-rollback-20261213/web 已存在，模板及源清单符合 RB0、Deployment 2/2／updated=2／available=2、发布成功，实际健康 v1 修订=1。RS web-74b5c8759b 的两个 Pod 均 Running／1/1、重启 0；master 分别访问 10.244.2.12、10.244.2.11 均 HTTP 200、demo version=v1。RB0 结果验收通过；助手未创建、修改或注入 bad，用户实际命令过程未提交，不推定熟练度。下一步 RB1，RB2 未开始，见 [PENDING.md](PENDING.md) 4.85。

同日用户授权后续结合本实验 history 检查命令，并询问 curl Pod_IP 的规范性。助手只读确认 master 的 curl=7.29.0，但最近已落盘历史未匹配到本轮命令，完整操作尚不能复原；不据记录缺失判未执行。已解释该简写适合临时看页面，正式验收需状态码与业务内容，脚本探测可补充超时和 HTTP 失败判定；未出新题或认定已掌握。长期偏好已保存，RB0 通过结论及后续 RB1／RB2 安排不变，见 [PENDING.md](PENDING.md) 4.86。

同日用户询问如何让助手及时读到操作内容。已只读核对 master 的 Bash 4.2／系统提示符和历史配置，提供当前用户终端临时按提示符追加 history 的设置，保留原 PROMPT_COMMAND，并立即追加已有新记录；用户尚未回报启用或验证。服务器启动文件未修改，非实时监视，也不记录输出；长期持久化未实施。RB0 及 RB1／RB2 状态不变，见 [PENDING.md](PENDING.md) 4.87。

同日用户明确授权永久配置。助手已从落盘历史读到本轮 Namespace 创建、对象查询、curl 10.244.2.12 和临时设置；随后备份并用 vim 只在 master/root 的 .bashrc 追加交互式自动保存配置。原提示符／钩子保留，重复加载不重复追加；语法、内容保留及新交互登录在退出前自动保存均验证通过，测试使用隔离历史。备份及哈希见 [PENDING.md](PENDING.md) 4.88；这是助手环境配置，不计用户独立能力。RB0 通过保持，RB1／RB2 未开始。

同日用户要求继续 RB1，已按偏好仅布置题设、参数和验收标准：核对健康基线，单独发布 APP_VERSION=bad，保留失败时发布／RS／Pod／退出和日志证据，再通过回滚机制恢复上一个健康修订并验证两副本页面；保留 UID 和历史、同步源清单。没有提供操作命令或脚本，本轮未连接／变更集群，全部待用户操作结果；完成后结合相关 history 和集群状态检查，见 [PENDING.md](PENDING.md) 4.89。RB2 后续开展。

同日用户询问发布规范是否需要 CHANGE-CAUSE。已解释 Kubernetes 不强制，生产发布建议有变更说明，是否必填取决于团队；该列来自 Deployment 顶层 kubernetes.io/change-cause 注解。RB1 可选添加说明，避免为说明额外改 Pod 模板触发修订，不因 <none> 判失败或要求重做。仅答疑、未验证新掌握或操作，RB1 仍待结果，见 [PENDING.md](PENDING.md) 4.90。

同日用户报告已 apply 并要求回滚前检查。助手只读确认 Deployment UID 不变、修订 2，Pod 模板唯一变更为 APP_VERSION=v1→bad；旧修订 1 的两个 Pod 仍 Running／1/1 且 HTTP 200／v1，新修订 2 的单个 Pod 为 CrashLoopBackOff、退出码 1、日志 Invalid APP_VERSION=bad，发布停在 1/2 新副本更新。用户 history 可见编辑、发布前后 history、apply、对象查询和 describe，暂未见本轮日志／限时 status；助手补查证据已保存，不能计用户独立完成。现场符合 RB1 回滚前条件，尚待用户回滚和最终验收，源清单仍 bad，见 [PENDING.md](PENDING.md) 4.91。

同日用户贴出新 Pod CrashLoopBackOff 并询问 apply 后是否异常。助手只读复查仍为 bad 分支 exit 1／重启 7、两个旧 Pod 健康；解释这是 RB1 故意制造的故障，apply 提交配置不等于容器启动或发布完成，kubelet 连续重启失败进入退避。没有新修复、回滚或知识考核，不因用户提问撤回既有理解证据；仍等待 RB1c，见 [PENDING.md](PENDING.md) 4.92。

同日用户要求检查回滚并询问一般排查方法。history 可见指定 --to-revision=1 回滚、限时 status 和对象查询；只读实测 UID 保留、模板 v1／当前修订 3、发布完成，两副本及两个 HTTP 200／v1 页面正常，失败 RS=0。回滚动作与集群结果正确；默认回滚分支本次未覆盖，不为形式要求立即重做。源清单仍 bad，待用户用 vim 同步回 v1，故收尾未完成。已讲解按阶段看状态、Events、退出信息／上次日志及新旧模板差异的排查顺序，未新增知识验证；见 [PENDING.md](PENDING.md) 4.93。

同日用户报告源文件已恢复 v1 并要求接续 RB2。助手只读确认文件保存为 v1、线上仍健康 v1／修订 3、两副本和两个页面均符合要求，源文件待办已解决。已按用户偏好只布置 RB2 参数与验收：依次完成健康 v2、v3，保存实际修订与阶段业务证据，再核对历史模板并指定修订恢复 v1、同步源清单。RB2 尚未执行，RB1 默认分支未覆盖及故障期助手补查的历史保留，见 [PENDING.md](PENDING.md) 4.94。

同日用户要求检查 v2／v3 发布，实查已先指定原修订 3 回滚：RS 记录 v2=4、v3=5，v1 被复用后当前为修订 6；Deployment UID 保留、双副本健康，助手 GET 当前 10.244.2.15／14 均 HTTP 200／v1，源清单也 v1。history 包含两次发布／限时等待／两 Pod 访问及指定回滚，过去两阶段原始响应未保存到已知位置；用户对阶段结果询问回复“是的，能看到”，按用户确认记录，不能称助手历史实测。RB2 操作链与最终结果已核对，证据及帮助边界见 [PENDING.md](PENDING.md) 4.95，资源仍保留待后续清理。

同日用户追问能否看到命令返回。已核对 master 的 script=util-linux 2.23.2，提供在其当前终端按需启动追加、及时刷新的会话日志方案；只记录之后显示的内容，不能补录过去输出。未替用户启动或永久配置，日志可读性待启用后验证；见 [PENDING.md](PENDING.md) 4.96。不改变后续实操只给必要参数的偏好或技能等级。

同日用户希望未来实验输出长期集中保存。已说明原主机日志路径本身会落盘，长期更适合独立 /root/k8s-learning-logs/terminal/、按日期／会话拆分并提供固定实验录制入口。只读确认统一目录及原 terminal.log 均未创建，未启用或永久配置输出录制；保存的是长期需求，不推定全局登录录制授权。RB2 状态不变，详见 [PENDING.md](PENDING.md) 4.97。

同日用户明确授权配置并验证。助手已在 master/root 安装手动入口 lab-record，日志独立保存在 /root/k8s-learning-logs/terminal/，按日期和随机唯一会话文件分开；保留原提示符、PROMPT_COMMAND 与 history。新交互登录、运行中 stdout／stderr 可读、两次独立日志、退出返回及防嵌套／参数边界均验证通过；测试隔离 history，不计用户实操。原配置备份及源码／测试见 [维护说明](../operations/TERMINAL_RECORDING.md) 和 [PENDING.md](PENDING.md) 4.98；用户自己的终端仍需首次加载或重连后手动启动，非全局自动录制。K8s 实验进度不变，资源待后续清理。

同日用户已实际启动 lab-record 并要求检查。助手在录制仍运行时读到真实用户会话日志：curl -I 的 HTTP 200 响应头，以及两次 Vim 编辑和“已写入”提示；直接读取源文件当前 APP_VERSION=v1。说明 Vim 保存的是画面重绘而非精确逐键／逐行差异，准确复核继续结合保存文件和修改前证据；没有改 Vim 或录制配置。首次真实用户录制已验证，详情见 [PENDING.md](PENDING.md) 4.99，K8s 进度与资源状态边界保持。

同日用户确认长期偏好：文件关键改动证据不足时可直接询问确认；进入／恢复真实机器实操或换终端时提醒确认 lab-record，已在录制的同会话不重复。已更新项目规则和画像；仅随学习会话提示，不设后台任务、不自动连接或录制，无新实验／能力证据，见 [PENDING.md](PENDING.md) 4.100。

2026-12-14 用户选择清理回滚实验并保留清单／录制日志。已按偏好只布置 RB3 必要参数与验收：清理 k8s-lab-rollback-20261213 至 NotFound，保留 master 上源清单、统一会话日志和录制配置，并对照 default 原资源。已提醒确认 lab-record；未连接服务器或代删除，全部待用户执行及后续只读复核，见 [PENDING.md](PENDING.md) 4.101。依据本地记录接续，本轮未核对远端，观看位置仍 P33，S1 暂缓。

同日 RB3 已由用户完成、助手只读交叉验收通过，回滚巩固实操主题收尾，详见 4.102。随后用户要求评估本章学习进度；已提出第五章 Pod 控制器 P22–P32 的 PC01–PC09 范围和历史证据复用／补测／抽查安排，等待确认后先书面首测，尚未出题、创建正式报告或赋级，见 [PENDING.md](PENDING.md) 4.103。Deployment 操作证据最充分，默认 undo／缩容、独立完整排障及 DaemonSet／Job／CronJob 的独立应用仍有待补证；保留原已通过事实和帮助程度。当前依据本地记录，未核对远端。

| 项目 | 当前结论 | 证据与边界 |
| --- | --- | --- |
| 第一阶段目标 | 独立部署应用、理解资源关系、排查常见故障 | 目标尚未整体验收；已完成基础部署练习，完整排障与独立重做尚未验证 |
| P1–P12 | 按用户确认记为已学完成 | 2026-10-28 用户明确确认；不等于每个知识点都已逐项实操验收 |
| P13 | 已讨论资源作用域、Pod 定义和创建运行流程，并有部分实操／复述证据 | 精确观看终点未单独确认；不能据进入后续章节将所有概念标为掌握 |
| P14–P15 | 用户已报告学习“资源清单的编写 1、2”；已布置的章节题与微复盘均已作答 | 多项书面纠正已通过，具体能力见下表；没有未答题，不自动追加考核 |
| P16–P18 | 已报告学习；原六题、R1–R3、C1–C2、B1–B5 与 F1–F2 均已作答 | F1a 补填通过，本轮短复盘收尾；目前没有待答考题，其余未验证细节仍按证据保留，反馈见 PENDING.md 4.36，无本轮实验输出 |
| P19–P21 | 2026-11-05 用户报告已看完三节，观看位置为 P21 | 本轮 Q1–Q5 已全部书面收尾，Q2、Q4、Q5b 保留讲解后通过的帮助情况；无本轮实操，不推定已独立排障 |
| P22–P29 | 2026-11-24 用户报告已学到 P29，后续完成更新／回滚巩固实验 | T1–T7、D1–D3 书面首答与帮助后表现分别保留；RB0–RB3 有指定回滚、源文件同步及清理证据。拟纳入本次章末评估，未确认正式等级，不据观看或实验收尾推定全章达标 |
| P30–P32 | 2026-12-12 用户报告观看至 P33，故已越过本段 | T8 DaemonSet 与 J1 Job／CronJob 的本轮书面检查已收尾；T8b／c、J1a／c 有讲解后复盘通过证据，J1b 首答正确；无本段实操或正式章末等级 |
| P33 | 2026-12-12 用户报告已观看；第六章 Service 概念原理 1 | S1 Service 后端选择与 Pod 更替书面场景待答；尚无本段实操证据 |
| 基础实验 | 四轮基础实验和收尾清理完成 | 用户按指导亲手完成，有真实输出；不是助手代操作，也未据此认定已能脱离提示独立复现 |
| 旧实验清理与现存对象 | k8s-lab-20261029 有历史清理证据；2026-12-12 实际发现另一命名空间 k8s-lab-manifest-20261029 中的 lab-web | lab-web 位于 node1，0/2、ImagePullBackOff，镜像失败根因未查；两个命名空间不混为同一轮实验 |
| 本次 Deployment 实操 | L1–L3 有用户原始输出，v1／v2 有用户结果报告，12-13 助手代修并实测页面正确；用户最终亲手删除 Namespace、确认 NotFound 并核对 default 资源 | 本轮实操与清理已收尾，不等同于独立能力或章末等级。master 源 YAML／备份保留；旧修订和 Pod IP 是已删除实验的历史，不可直接使用 |
| 回滚巩固 RB0–RB3 | RB0、RB1／RB2 指定修订回滚及源文件同步已核对；最后健康快照为 v1／6。2026-12-14 用户完成 RB3，history／日志／实时状态交叉验收 Namespace 已删除，清单与日志保留，default 原资源与 NodePort 正常；主题收尾 | v2／v3 历史返回按用户确认记录，非助手当时实时验收；默认分支未覆盖和故障期助手补查历史保留，不赋独立等级；旧修订／Pod 地址已失效，详见 PENDING.md 4.102 |
| 实际学习时长 | 未知 | 不用视频时长、对象 AGE、聊天间隔或资料整理耗时推算；本次更新进展，不自动归档为一次满半小时学习 |

## 2 掌握情况与证据

**实操已验证**指用户亲手操作并提供实际输出；**书面验证通过**指能正确作答或迁移到新例子，不代表命令已运行；**部分掌握**指主线有正确证据、细节仍待纠正。没有使用主观百分比或把“已讲解”直接记为“已掌握”。

### 2.1 已有实际操作证据

| 能力 | 已验证的表现 | 尚不能推定的能力 |
| --- | --- | --- |
| 基础查询与读表 | 历史查询证据保留；2026-12-12 L1 再次亲手读出客户端／服务端 v1.22.2、3 台 Ready Node、containerd 1.5.5 及全局 Pod 状态 | 不推定全部 kubectl 命令熟练或全部网络路径健康；当前另有旧 lab-web 镜像故障待定位 |
| 创建与定位实验资源 | 历史用户原始输出保留；2026-12-13 回滚巩固的新 Namespace／Deployment 两副本 v1 已由助手只读验收可用 | 当前新基线结果符合题设，用户命令过程未提交，不推定已独立熟练；上轮 Nginx 路径问题已代修且清理，另一个旧 lab-web 镜像故障仍待处理 |
| 扩容 | 将 web 从 1 扩为 2；确认 Deployment 1 个、RS 1 个、Pod 2 个，两个 Pod 各 READY 1/1 | 扩容有原始证据；缩容和调度分散策略未取得独立验收证据，更新／回滚另见 RB0–RB3，不由此行推定完成 |
| 删除受控 Pod 后观察补建 | 删除 web-5dcdf98765-dpxbr，出现新 Pod web-5dcdf98765-p5sgv，最终恢复 2 个就绪副本 | 原始记录未提供 watch 过程，只确认最终补建结果；不推定观察过特定中间状态，也不推广为所有独立 Pod 删除后都会补建 |
| 清理与结果验证 | 10-29、12-13 历史清理证据保留；12-14 用户又完成 RB3，history／日志及实时 NotFound 相互核对，清单和日志保留，default 原资源与 NodePort HTTP 200 正常 | 本轮相关资源清理通过；不推广为全局集群、DNS 或其他旧实验健康检查 |
| 容器退出取证与修复 | 2026-12-12 按指导执行 logs --previous、describe、exec grep，取得 daemon 重复、退出码 1、镜像已在节点及已有 daemon off 的原始证据；用户报告按方案修正后副本与页面恢复 | 属于指导下的真实排障及用户结果报告；修复后无新原始输出，不推定已能脱离指导排查全部 CrashLoopBackOff |

### 2.2 已有正确书面回答或复述

| 知识／命令 | 正确证据 | 当前评价 |
| --- | --- | --- |
| Namespace 与 Node | 跨两个节点的 dev 仍只有 1 个；能从实际输出辨认归属与运行位置；章节题正确判断 Node 不隶属 Namespace | 具体关系已有证据；metadata／HPA 分类另列待巩固 |
| Pod READY 与 Deployment READY | Pod READY 统计就绪容器数／配置容器数；Deployment 1/3 解释为 1 个就绪 Pod 副本／3 个期望副本 | 纠正后通过；2026-10-30 又正确判断两进程运行、仅一容器就绪为 1/2，并指出 Running 不保证 Ready |
| 模板与副本数量 | 一份双容器模板、replicas=3，对应稳定情况下 3 个 Pod、6 个应用容器；明确提到 RS 控制器按模板维护多个 Pod | 最新纠正后书面通过，不再记为未答；不推定实际集群当前已有 3 个 Pod |
| 字段说明与对象详情 | explain 完整路径有正确证据；2026-11-04 正确写出 kubectl describe pod order-api-0 -n training-life | 新名称迁移书面通过，11-02 的 Pod／容器名混淆已修正；C2 的 get／JSONPath 读取 UID 也书面通过，无新执行输出 |
| 多容器日志定位 | 2026-11-04 正确写出 kubectl logs order-api-0 -n training-life -c server --previous --timestamps | 新名称、容器选择与完整语法书面通过，11-02 多写独立 pod 参数的问题已修正；未执行，exec 另行保留未验证 |
| NotFound 与 Namespace 查询 | B2a 正确指出本题查询 default 不能据 NotFound 判定镜像失败，并写出 kubectl get pod checkout-0 -n review | 本题书面通过；一般 context 范围已补充，不推定真实 lab-web 的历史状态已验证 |
| exec 对象与容器定位 | B2b 正确写出 kubectl exec -it checkout-0 -n review -c api -- /bin/bash，并计划进入后 cat 文件 | 定位参数与基本语法通过；方案需镜像含 Bash，直接 exec cat 的写法是助手补充未验证，无执行输出 |
| 同卷共享原理与路径映射 | F1b 正确说明两个容器挂载同一个 emptyDir；用户随后补齐 app 的挂载目录与 config.ini，规范完整路径为 /etc/app/config.ini | 同卷原理与完整文件路径书面通过，F1a 不再待补填；无实际挂载实验 |
| 资源清单与创建边界 | 场景题中的双容器 YAML、标签查询书面符合要求；能区分 spec 的期望、status 的观测，以及 created 与容器启动 | 本轮没有创建成功回显；不能将填写 status 当作控制运行状态 |
| API 与镜像版本 | 正确判断仅改镜像标签不需改变 apiVersion | 核心区别通过；“API 组及版本”的完整措辞是随后补充，尚未单独复述验证 |
| 端口声明与应用监听 | 能解释 containerPort=8080 不改变仍按配置监听 80 的 Nginx；同 Pod 同地址同协议端口冲突的原因回答正确 | 书面通过；没有真实改端口、监听检查或 Service 访问证据 |
| 容器重启与 Pod 补建 | 正确判断 Always 下正常退出仍重启、无控制器的普通 Pod 删除后不自动补建；受控 Pod 补建有前述实操证据 | 基本区别有证据；完整控制器、kubelet 职责边界仍需巩固 |
| 普通 init、postStart 与退出预算 | 顺序成功、postStart 无先后保证、失败 init 重试／Never 已有证据；B5 正确计算剩余 10 秒，判断 15 秒退出无法完成并会被强制结束 | 重试与最终状态、preStop 共用终止预算书面通过；配置交接细节与应用信号处理仍需巩固，无本轮实验 |
| 三类探针与执行组件 | 用途、kubelet、startup 门控及 readiness 恢复已有证据；F2 正确区分 readiness 用途、HTTP 方式，解释 503 服务不可用，并明确 TCP 成功不等于 HTTP 200 | 本轮核心区分书面通过，B4 的混用已有修正证据；助手将 503 规范为本次 HTTP 探测失败，不据此推定所有参数、端点设计和阈值细节均已掌握 |
| DNS 与 Service 基础选择及就绪恢复 | DNS 与查询边界、静态后端选择已有证据；2026-11-04 正确解释 readiness 失败不直接重启、撤回接流量资格、恢复 Ready 后不需重建 | 核心书面通过；“流量为 0”已收窄为该 Pod 的普通 Service 新流量，不推定整个 Service 无后端；mysqladmin ping、TCP 边界仍未验证 |
| 退出重启、退避与 Pod 身份 | 退出按 Always 恢复、退避已有证据；2026-11-04 答对 UID 身份原则，C2 正确写出 JSONPath 读取 metadata.uid 并与此前 UID 比较；2026-11-10 Q3 正确联合判读 UID、containerID 与 restartCount | UID 原则、读取与比较、Pod／容器身份联合判读均有书面通过证据；无本轮真实重启实验，见 PENDING.md 4.38 |
| postStart 失败与修复验收 | Q4 复盘正确串联钩子失败、kubelet 终止容器及重启策略，定位端口不匹配并修正；能说明手动 200 不代表真实钩子成功，选择回调日志、事件和容器状态作为证据 | 2026-11-19 讲解后书面通过，保留首答错误与帮助情况；具体成功标准由助手补充，无实际故障修复或验收输出，见 PENDING.md 4.40–4.42 |
| Scheduler 故障影响 | 2026-11-22 Q5a 正确说明已有 Pod 不因 Scheduler 停止而停止，新 Pod 因缺少节点分配卡在调度环节 | 在原题其余组件正常、无手工 nodeName 或替代调度器的前提下书面通过；未实际停止 Scheduler，不推定所有 Pending 都是调度器故障 |
| 节点执行、通信与存储分工 | Q5b 复盘正确区分 kubelet 上报、kubectl 人工查询、API Server 访问 etcd；containerd 位于节点，接收 kubelet 请求拉镜像并管理容器，镜像仓库保存镜像、etcd 保存资源数据 | 2026-11-22 讲解后书面通过，保留 4.43–4.46 首答和帮助；不将简图推定为每次查询都直读 etcd，无实操或首次独立正确结论 |

### 2.3 仍需巩固或补充验证

| 内容 | 当前理解与卡点 | 后续验证目标（已布置项见第 8 节） |
| --- | --- | --- |
| 完整组件协同的控制器部分 | Q5a、Q5b 已书面收尾，保留 B1 及全部帮助记录；Scheduler、节点执行、客户端／API Server 和存储分工已有正确证据 | 不重复考 Q5；Deployment／RS 完整职责仍按既有边界保留，可在后续控制器专题联系已完成的扩容和受控 Pod 补建现象，未启动新评估 |
| Pod 的完整定义 | 已理解对象存在不代表容器启动；最小部署／调度单位及共享环境为助手补充 | 能同时说明 API 对象与节点上的运行环境，且不将 Pod 等同于 YAML 文件或某个进程 |
| 就绪判断的机制 | R2 已书面验证 startup 门控、readiness 失败不直接重启及恢复接流量；流量范围已补充 | 不重复布置 R2；无真实访问实验，容器／Pod Ready 与额外条件完整关系仍待验证 |
| 探针参数与启动预算 | Q1 连续计数书面通过；Q2 首答误判后已复盘通过，能指出 startup 的 successThreshold 必须为 1，并估算约 300 秒窗口与阈值后容器重启 | Q1–Q2 已书面收尾；未在真实集群执行探针实验，后续不重复考已通过部分 |
| 容器重启后的文件与身份 | Q3 的 UID／containerID／restartCount 判读、镜像文件恢复和 emptyDir 文件保留均书面通过；emptyDir 保留原因已补正 | 保留书面证据边界，无本轮真实重启实验；后续按需验证卷随 Pod 移除的边界 |
| 配置来源边界 | 同卷共享原理和文件路径已通过；此前 ConfigMap 与 init 动态生成文件的来源边界已经解释 | ConfigMap 与动态配置的完整说明未单独复述，不据路径通过推定全面掌握，也不重考已通过的同卷原理 |
| 应用退出信号与收尾 | B5 的剩余时间和超时强制结束通过，用户进一步询问正常／异常结束如何发生 | 已讲解 SIGTERM 可由应用处理并主动收尾，SIGKILL 无法捕获、忽略或阻塞；这是新解答，未获用户复述，不重复考已通过计算 |
| exec 工具依赖与查询范围补充 | B2a 已书面通过，B2b 的定位参数正确；交互 Bash 方案需镜像含 Bash，直接 cat 命令已补充 | 不重考已通过的 Namespace 定位；直接执行容器内命令的写法可按需确认，-A 与 -n 的组合范围未纳入本题，保留原状态 |
| 实际对象数量 | 用户曾说“目前只看到一个 Pod”，没有提供对应查询；模板／副本计算后来已答对 | 若再讨论真实现象，取得命令和输出后判断；不把缺证据的现象升级为已确认故障 |
| Service 端口关系 | containerPort 与真实监听已通过；port、数字／命名 targetPort 的关联仅经助手补充 | 能解释入口端口如何对应后端监听；尚无 Service 实操证据 |
| 资源分类与微服务 | metadata、HPA 与 API 作用域的区别，以及微服务与多副本的区别已讲解，未验证 | 能区分对象字段、独立资源、业务服务和同一服务的多个实例 |
| 更完整的独立交付 | 初轮部署／取证有指导、页面路径由助手代修；后续 RB 中用户组织发布、指定回滚、同步清单与清理，结果已核对 | 进步有真实证据；默认 undo 分支、缩容与完整独立故障诊断仍待补证。拟按 4.103 范围评估，不把代操作或有帮助的成功直接算作独立等级 |

## 3 可以拓展的知识与顺序

以下是结合现有卡点和已准备课程资料整理的学习方向，不是新考题，也不代表用户已经观看、掌握或现在必须执行。后续仍以用户实际课程进度为主。

| 优先级 | 知识方向 | 为什么现在值得学 | 对应资料／完成标志 |
| --- | --- | --- | --- |
| 优先巩固 | API 对象、控制器与组件协同；spec／status、Pod 模板、标签和 ownerReferences | 把已完成的扩容与补建现象连到明确的对象归属和执行主体 | [P13 问答](video-notes/P013-什么是资源.md)、[P22–P25 预习](video-notes/P022-P025-预习精读.md)；能解释一条真实 Deployment→RS→Pod 关系与各组件分工 |
| 优先巩固 | 按证据定位对象和故障；explain／describe／logs／exec 的使用场景 | 避免将 Namespace 查询错误误判成镜像故障，将书面命令迁移到实际对象 | [P14–P17 笔记](video-notes/P014-P017-预习精读.md)；后续有真实命令、输出、原因和处理结果，而非只给猜测 |
| 随课程推进 | Pod 生命周期、init、readiness／liveness／startup、restartPolicy | 继续回答“已调度为什么启动不了”“Running 为什么仍未就绪” | [P14–P17 笔记](video-notes/P014-P017-预习精读.md)、[P18–P21 预习](video-notes/P018-P021-预习精读.md)；能区分等待、启动、就绪与重启的原因和证据 |
| 随需要衔接 | Service、port／targetPort、Pod IP、ClusterIP、NodePort 与 DNS | 把“应用容器启动”连接到“用户可以访问”，承接端口声明问题 | 现有端口问答和 [项目计划](../../PLAN.md)；能沿一次请求指出入口与后端并提供访问验证 |
| 后续控制器专题 | 缩容、滚动更新、回滚、新旧 RS、声明式 apply 与字段变化 | 扩展已完成的 scale 与补建练习，理解数量变化和模板变化的区别 | [P22–P25 预习](video-notes/P022-P025-预习精读.md)；能解释更新期间对象变化并完成一次有证据的更新或回滚 |
| 后续基础设施专题 | requests／limits、调度约束、ConfigMap／Secret、存储 | 将当前的资源分类、选节点与应用配置问题衔接到真实部署需求 | 按课程和实际问题逐项开展；不将所有未出现的专题都记成当前卡点 |

## 4 问答与证据入口

- [P13 笔记：资源、Pod 定义、调度与运行、严格流程复述](video-notes/P013-什么是资源.md)：保留用户原问题、助手纠正及验证状态。
- [P14–P17 笔记中的问答](video-notes/P014-P017-预习精读.md)：资源清单、端口、RS、2026-10-30 修正后的书面回答。
- [原始学习暂存](PENDING.md)：保留 2026-10-28 至 2026-10-30 的按日期记录，包括早期错误与随后纠正。旧条目的“待验证”是当时状态，当前结论以本文件和后续实际作答为准。
- 助手修复集群、校时、补全说明以及预习资料分别保留原分类；没有用户独立实践证据的内容不计作已掌握。

## 5 课程来源与工具状态

- 2026-12-12：用户报告观看至 P33。已通过 `bilibili-obsidian-notes` 流程核对 P31–P33 的标题、CID、时长及相关 AI 字幕片段：P31 Job（CID `500001651222002`）、P32 CronJob（CID `500001651223749`）、P33 Service（CID `500001651225294`）。来源链接、时间戳、限制和题目范围见 [PENDING.md](PENDING.md) 4.65；未完整播放或逐帧核对，新缓存和助手阅读不计作用户理解或实操。
- 2026-11-24：用户报告学到 P29。助手经本机有效登录态核对 P29《第五章.k8sPod控制器-Pod控制器7》（CID `500001651217794`）与 P30《第五章.k8sPod控制器-Pod控制器8》（CID `500001651219984`），并分别缓存字幕。P29 尾段为 Deployment 更新／回滚收束，P30 引入 DaemonSet 和 Job；仅抽查相关字幕片段，未完整听看视频或逐帧核对，细节和来源边界见 [PENDING.md](PENDING.md) 4.58。P30 属助手预习，不计用户观看。
- 2026-11-05：用户报告观看 P19–P21；复用既有精读笔记与 CID 索引，分别核对 500001651198150、500001651201097、500001651203545 的课程标题及相关时间段，未重新播放／下载视频、读取新字幕或查看新关键帧。本轮已读取 v1.22 探针文档、v1.22.2 probe worker 的连续计数实现，并参考官方钩子、卷与 Scheduler 职责；来源和旧版抓取限制见 PENDING.md 4.37。
- 2026-11-02 复用已校验资料核对 P16（CID `500001651190464`）、P17（CID `500001651192877`）、P18（CID `500001651195252`），标题分别为“第四章.k8s资源清单-Pod的生命周期1、2、3”。读取既有笔记并抽查缓存字幕，未重新下载或完整播放视频、未查看新关键帧；时间戳与考核范围见 PENDING.md 的 4.27。已查阅官方资料，本轮按最近确认的 v1.22.2 基线出题，不引入新版原生 sidecar。
- [P14：资源清单的编写1](https://www.bilibili.com/video/BV1PbeueyE8V/?p=14)：沿用已确认课程 BV1PbeueyE8V。2026-10-29 预习核对标题“第四章.k8s资源清单-资源清单的编写1”、CID `500001651184251`、时长 31:12，并完整读取 719 条字幕；此前问答中的“尚未核对”保留为当时的历史状态。
- [P15：资源清单的编写2](https://www.bilibili.com/video/BV1PbeueyE8V/?p=15)：CID `500001651187296`，时长 31:19，已校验 AI 字幕 645 条。2026-10-29 用户报告已学习 P14、P15；该轮考核复用已验证缓存和精读笔记出题，未重新下载或完整播放视频。
- 历史已核对章节：薪享宏福 Kubernetes v1.29，汪洋授课，共 105 P；P13 标题为“第四章.k8s资源清单-什么是资源1”，CID 为 `500001651183323`。该 CID 不适用于 P14。
- 2026-10-28 已通过官方元数据接口核对 P13 标题、CID、时长；内置浏览器标签显示对应章节标题。
- 同日匿名 player 接口请求成功，但字幕列表为空；这不证明登录后也没有字幕。
- `bilibili-obsidian-notes` 已按用户要求安装；经临时兼容处理，扫码登录已验证成功。
- 已通过 yt-dlp 取得与 P13 匹配的 255 条中文 AI 字幕，并用 skill 的解析函数转换保存；首次返回的不相关字幕已排除。方法和限制见 [VIDEO_WORKFLOW.md](VIDEO_WORKFLOW.md)。
- 已整理 [P13 课程笔记初稿](video-notes/P013-什么是资源.md)，含独立问答章节；未逐帧查看课件或核对音频。笔记准备工作不计作用户已完成学习。
- 此前已按用户要求取得并阅读 P1–P12 的 7,211 条中文 AI 字幕，逐节核对标题、分 P、时长与主题；P5 与 P1 的大纲内容高度重复，已比较差异。整理见 [前十二节已学内容回顾](video-notes/P001-P012-已学内容回顾.md)。本次进展汇总复用这些记录，没有重新读取视频。
- 2026-10-29 已按用户选择准备 [P14–P25 预习索引](video-notes/P014-P025-预习索引.md)、三组精读笔记及 [12 张关键画面核对](video-notes/P014-P025-关键画面核对.md)。共完整阅读 6,268 条 AI 字幕、逐张查看 12 张 1080p 帧；材料视频总长 4:45:38，不是用户学习时长。没有完整听看全部视频或复现课程实验；未连接服务器。之后在学习会话中按用户进度接续，不自动推进用户完成度。

## 6 已学范围与教学衔接

- P1、P5：课程大纲与整体路线。大纲预告的后续章节不因此自动记为学习完成。
- P2–P3：传统部署、虚拟机、容器化与集群管理的关系，IaaS/PaaS 背景及 K8s 的能力。
- P4：控制平面和工作节点，API Server、etcd、Scheduler、Controller Manager、kubelet、kube-proxy 的分工。
- P6–P7：Pod 与 pause 的概念、使用 Docker 模拟容器共享环境；Rocky Linux 与 Docker 的实验准备。
- P8–P9：Pod 网络模型、CNI/IPAM、覆盖与非覆盖网络、Calico 组件及 VXLAN、IP-in-IP、BGP 路由相关模式。
- P10–P12：实验网络拓扑、节点准备、Docker 与 cri-dockerd、kubeadm 初始化与加入节点、部署 Calico、证书与静态 Pod 启动流程。
- P19–P20：用户于 2026-11-05 报告已看完，内容包括探针实验、容器重启与文件变化、startup 参数、生命周期钩子及综合故障；截至 2026-11-19，Q1–Q4 已书面通过，Q4 为讲解后复盘通过；无本轮真实实验，不等于全部内容已掌握。
- P21：用户同日报告已看完，内容为 Pod 调度／节点执行、镜像与资源状态存储及 Scheduler 故障边界；2026-11-22 Q5 已书面收尾，Q5b 为讲解后复盘通过，无本轮实操。
- 截至 2026-12-12 用户报告观看位置 P33；此前原六题、R1–R3、C1–C2、B1–B5、F1–F2、Q1–Q5、T1–T7 和 D1–D3 的已答结论保留，不恢复为未答。T8、J1 已书面收尾，首答及讲解后通过边界保留；S1 Service 暂缓待答。观看不等于逐项掌握，后续 RB 实践及本次评估范围见 4.102–4.103。
- 用户此前的实际学习日期和耗时尚未提供；不以视频总时长填充学习时长。

## 7 实验环境

- 2026-12-13 master/root 已获授权配置 lab-record 手动录制入口，日志私有保存到 /root/k8s-learning-logs/terminal/，原提示符／history 保留；新登录、录制中返回可读、退出回原 Shell 已验证。使用、源配置、备份和回退见 [终端日志说明](../operations/TERMINAL_RECORDING.md)，不计用户独立技能。
- 2026-12-13 master/root 已获授权永久配置按提示符自动保存历史：.bashrc 仅交互式追加 history -a，保留原 PS1／PROMPT_COMMAND、重复加载不重复追加，新交互登录验证通过。备份 /root/.bashrc.before-history-autosave-20261213.LsStEv，配置和回退见 PENDING.md 4.88。作为实验复核便利，不是常驻监视或完整审计，不计用户独立实操。
- 2026-12-13 用户授权助手修复默认欢迎页，助手实测版本 v1.22.2、Nginx 1.6.2、root=/var/www/html，代修源 YAML 后发布 revision 6，两副本 HTTP 为 demo version=v1、源文件 diff 为空，证据见 PENDING.md 4.78。随后用户在 4.80 亲手删除整个实验 Namespace 并验收 NotFound；这些 Pod／RS／修订号现为清理前历史，master 源 YAML 和备份保留，default/nginx NodePort 30255 保留。代修不计用户独立能力，清理由用户亲手完成。
- 2026-10-29 自动校时维护（助手代操作）：三台原有约 23 小时偏差已校正，新增开机校时 helper，Chrony 持续处理挂起恢复后的偏差；服务重新启动与集群检查通过，整机重启/挂起恢复待实测。客户端和 API Server 实查为 v1.22.2。详见 [维护说明](../operations/TIME_SYNC.md)，不计为用户已独立掌握。
- [集群交接资料](../CLUSTER_CONTEXT.md)记载：VMware 三节点，1 Master + 2 Worker；Kubernetes v1.22.2、containerd 1.5.5、Flannel v0.15.0。
- 2026-10-28 修复验收时节点全部 Ready；这是历史快照，实时状态需按实际实验需求检查。
- 2026-10-29 用户贴回的新证据：master、node1、node2 均为 Ready，节点 VERSION 列均为 v1.22.2（kubelet 版本）；第一轮所贴 15 个 Pod 均为 Running、READY 1/1。default/nginx-5d54fb6d7f-bfdwt 位于 node2，IP 为 10.244.2.2。随后第二轮 `kubectl version -o yaml` 独立确认客户端与 API Server 均为 v1.22.2；列表正常不等于已验证全部网络路径。
- 第二轮用户验收：k8s-lab-20261029 中 Deployment web 为 1/1、AVAILABLE 1；RS web-5dcdf98765 的 DESIRED/CURRENT/READY 均为 1；Pod web-5dcdf98765-d2pld 位于 node1，IP 10.244.1.4，Running、READY 1/1、RESTARTS 0。当时保留用于后续扩容和自愈练习，现已完成下述清理。
- 第三轮用户验收：同一 Deployment web 扩为 2 副本，READY 2/2、UP-TO-DATE 2、AVAILABLE 2；RS 名称未变，DESIRED/CURRENT/READY 均为 2。新增 Pod web-5dcdf98765-dpxbr（node1，10.244.1.5），原 Pod 仍在；两个 Pod 均 Running、1/1。仅改变副本数，没有新增 RS 或 Namespace。
- 第四轮用户验收：删除 web-5dcdf98765-dpxbr 回显 deleted；最终快照保留 web-5dcdf98765-d2pld，新增 web-5dcdf98765-p5sgv（node1，10.244.1.6），两者均 Running、1/1、RESTARTS 0。Deployment 与 RS 名称未变，副本数恢复为 2。未提供 watch 过程，不推定观察到了特定中间状态；该快照为后续清理前的历史证据。
- 收尾清理用户验收：删除实验 Deployment web 回显 deleted；随后指定 k8s-lab-20261029 查询 deployment、rs、pods，返回 No resources found。删除该专用 Namespace 回显 deleted，随后按名称查询返回 NotFound。实验工作负载和专用 Namespace 的清理均已验证；未执行额外的全局集群健康检查。
- 环境已修复不代表用户已掌握修复涉及的全部知识。
- 教程 v1.29 与实验集群 v1.22.2 存在版本差异；使用示例前核对支持的 API、字段与命令，不在入门实验中自动升级。
- 已读安装章节演示 Rocky Linux 9.x、Kubernetes v1.29.2、Docker + cri-dockerd 与 Calico；本项目是 CentOS 7、containerd 与 Flannel VXLAN。运行时、网络、软件源及系统配置需按实际环境解释。

## 8 下次起点

1. Q1–Q5 已书面收尾，T1–T7 的首答与讲解后练习证据见 [PENDING.md](PENDING.md) 4.47–4.58；其中 T7 的 `matchLabels` 与 `In` 组合书面判断正确。不把讲解后正确记为间隔后的独立检查，没有新实操或章末评估结论。
2. 用户本次2026-12-21结束学习。视频观看登记仍P33《Service概念原理1》，未确认新的已看完分P；S1–S6已完成，最新S6对应P38《Service工作原理及使用4》的externalTrafficPolicy部分，不等于P34–P38逐集观看／掌握。S1／S4／S5／S6书面通过、S2／S3辅导后通过，无遗留待答，见[PENDING.md](PENDING.md)4.170。下次优先P36《Service工作原理及使用2》约24:15起的internalTrafficPolicy，尚未布置或验证；核v1.22 beta前提，再给完整场景及模板、一次一道题。Service正式等级未确认，实操待用户明确选择；实际时长未知，已按结束同步节点处理。回查见[Service预习索引](video-notes/P033-P040-Service-预习索引.md)。
3. 第五章书面部分已收尾，结果见[第五章评估报告](assessments/2026-12-14-第五章Pod控制器.md)7.4节。第五章实操证据留待Windows明确开启实验后补充。

## 9 章节评估与跨章节复习入口

- 已接入 [章节评估流程](CHAPTER_ASSESSMENT.md)及[评估模板](ASSESSMENT_TEMPLATE.md)，按用户 2026-11-16 确认的机制执行。用户明确要求整章或某主题正式评估后，先确认范围与证据复用／补测／抽查安排，不自动将观看至 P33 认定为第五章已通过。
- 最新章末评估报告：[2026-12-14开始的第五章Pod控制器评估](assessments/2026-12-14-第五章Pod控制器.md)。2026-12-18书面部分收尾，7.4节记录PC01至PC09确认书面4，共9／9项；PC01、PC03至PC06实操待补证，PC02、PC07至PC09实操未评估。初始图、原答、帮助和最终书面技能图均已保存。
- 历史证据继续有效，先引用后核对，不批量赋级；Q1–Q5、T1–T7、D1–D3、T8、J1 的最新书面通过事实与帮助程度均保留。经范围确认可使用新场景／综合问题抽查，但不把旧通过恢复为未答，也不把无实操证据记为失败。
- 跨章节复习安排：尚未建立具体技能的复习清单。后续根据实际报告及原始证据，在学习会话中建议 1–2 项并由用户选择；一次失误先标待复核，再按独立检查调整当前等级。
