# 学习暂存

状态：2026-12-26，视频已看到 P50《volume 2》。本轮 Service 的 S1–S9 书面练习已收尾。S9-R1 在讲解后通过，字段开关的首答误解与纠正记录见 4.181–4.182。

2026-10-28 进行了学习方式和笔记机制配置，未将其计作课程学习；学习时长未知。

当前起点：[查看进展总览、掌握清单和拓展顺序，再按用户后续疑问或实际课程位置继续](PROGRESS.md)。

## 1 2026-10-30 配置补充：Markdown 大纲编号

- 用户通过 Typora 大纲截图提出：已有及后续 Markdown 文档的标题都增加数字标签；随后确认总标题不编号，正文采用 1、2、3，子标题采用 2.1、2.2，更深层采用 2.1.1。
- 已统一整理项目 Markdown 的正文标题，并将后续维护规则写入项目 AGENTS.md、同步到学习者画像；学习记录模板一并采用相同编号。
- 日期、课程 P 编号、原题号、代码与学习证据保留；本次为文档格式配置，不计入学习时长，不改变学习进度或知识验证状态。

## 2 2026-10-29 配置补充：考核回答模板

- 用户要求：考核知识掌握情况时，特别是多个知识点、多道题一起考核时，在最后提供方便填写答案的模板。
- 已写入项目 `AGENTS.md` 并同步到 [学习者画像](PROFILE.md)，适用于本项目所有学习会话。模板须可复制填写，与题号和小问对应，不预填答案；实操题按需留出命令、实际输出和解释的位置。
- 后续续接已布置的第一轮考核时，同样提供对应模板。本次仅调整学习机制，不计入学习时长，不改变既有考核和学习进度的验证状态。

## 3 2026-10-28 既往进度补记

- 用户确认：P13 之前，即 **P1–P12，均按学习完成记录**。
- 已取得并阅读这些章节的字幕，保存 [已学内容回顾](video-notes/P001-P012-已学内容回顾.md)，作为后续讲解的前置背景。
- 实际学习日期、耗时及逐项实验结果未提供，不补造；本次读取资料的等待时间不计入用户学习时长。
- P13 状态不变；没有新增用户报告的卡点。

已准备 [P13 课程笔记初稿](video-notes/P013-什么是资源.md)，基于已校验字幕整理，等待后续学习时追加实际问答与实践证据；它不是已完成的学习记录。

## 4 学习中的问题与解答

### 4.1 2026-10-28：Namespace、Node 与“元数据型资源”的关系

- 来源：本项目学习会话。用户正在学习 P13，未提供精确观看时间；问题对应字幕约 05:21–11:08。课程为 [BV1PbeueyE8V，P13](https://www.bilibili.com/video/BV1PbeueyE8V/?p=13)，CID 为 `500001651183323`。
- 原始问题：希望从命名空间级别、集群级别、元数据型资源理解 K8s 架构。当前理解为集群包含 Namespace 和 Node，每个 Node 内可能有自己的 Namespace，Pod、ConfigMap 在其中运行，元数据资源依附于其他资源。
- 课程内容：复用已校验的 255 条中文 AI 字幕；课程区分命名空间级别、集群级别和“元数据型资源”，后者举到 HPA、Pod 模板、资源限制。没有重新查看课件或核对音频，不能将字幕措辞当作精确原话。
- 助手补充解释：
  - 集群是整体系统；“集群级别”表示 API 资源不属于某个 Namespace，不表示它是所有其他资源的父对象。Node、Namespace 本身都是集群作用域资源。
  - Namespace 是逻辑管理与命名范围，Node 是 Pod 的运行位置。一个 Namespace 的不同 Pod 可以运行在不同 Node；同一 Node 可以运行来自不同 Namespace 的 Pod。单个 Pod 调度到一台 Node，其中的容器运行在该 Node 上。
  - ConfigMap 是独立的配置数据对象，不是运行在 Node 上的进程。Pod 可以通过环境变量或挂载文件使用同 Namespace 的 ConfigMap。
  - API 作用域分为 namespaced 与 cluster-scoped。“元数据型资源”是课程的教学分类，不是第三种 API 作用域，也不能直接等同于 YAML 的 `metadata`。
  - `metadata` 是对象字段，包含名称、标签等，命名空间对象的归属可由 `metadata.namespace` 表示。HPA 自身是独立的命名空间级 API 对象，引用目标工作负载来调整 Pod 副本数，不负责增加 Node。Deployment 中的 Pod 模板以及容器 requests/limits 则是嵌入配置，不能一概认为都属于独立 API 对象。
  - 组件与资源对象也需区分：API Server 接收对象操作，etcd 保存对象数据，控制器协调状态，Scheduler 为 Pod 选 Node，Node 上的 kubelet 与 containerd 负责落实运行。
- 官方核对：[Namespaces](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/)、[ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/)、[集群组件](https://kubernetes.io/docs/concepts/overview/components/)、[v1.22 官方 HPA 文档源码](https://github.com/kubernetes/website/blob/release-1.22/content/en/docs/tasks/run-application/horizontal-pod-autoscale.md)。实验版本依据既有 v1.22.2 快照，未连接服务器刷新实时状态。
- 用户掌握证据：首次提问暴露了 Namespace 与 Node 的层级混淆，以及“元数据型资源”与对象字段的混淆。随后对“dev 的两个 Pod 分别在 node1、node2，共几个 dev Namespace”回答：“1个，namespace跟pod和node无关，namespace的数量需要命令创建”。数量判断正确，但“与 Pod 无关”的理由不准确。
- 复盘补充（助手解释）：Pod 属于某个 Namespace，同时可以被分配到某台 Node；Namespace 不隶属于 Node，其数量不会随 Pod 或 Node 的数量自动增加。Namespace 的数量取决于集群中实际存在的 Namespace 对象；可以通过命令、提交 YAML 或其他 API 客户端创建，集群也有预置命名空间，并非全部需要用户手动创建。
- 验证与状态：**部分口头验证，仍有待巩固点**。已验证本例数量判断；上述理由纠正尚无用户再次复述，metadata／HPA 区别仍未验证。没有执行集群命令；示意分布不代表当前集群实际状态。
- 学习时长：未知；保持草稿，不生成达到半小时的正式记录。
- 下一步：巩固“Pod 属于 Namespace、运行在 Node”的双重关系；随后可由用户在 master 执行 `kubectl get pods -A -o wide`，对照 NAMESPACE 与 NODE 列。不能预先保证现有 Pod 恰好覆盖所有示例组合。

### 4.2 2026-10-28 临时会话补充：Pod 创建、调度与配置读取

- 来源：用户在临时会话中的两次追问，并明确要求将内容补入学习笔记；完整解释、流程图、只读命令及逐问解答已追加到 [P13 笔记](video-notes/P013-什么是资源.md)。原有问答保留。
- 问题一：先创建 Pod 还是先选择 Node？Pod 未运行会怎样，调度是否依据 Deployment 配置？答：先创建 API 对象，再选择和绑定 Node，最后启动容器；Pending 既可能是未调度，也可能是已调度但尚未完成启动准备。调度依据生成后的 Pod 配置及集群情况，先筛选再评分。
- 问题二：生成后的 Pod 配置在哪里，是否是 RC 生成的配置文件？答：Deployment 使用 RS；控制器通过 API Server 创建 Pod 对象，数据由 etcd 保存。调度器经由 API Server 获取和监听对象；`kubectl get pod ... -o yaml` 是读取对象并格式化输出，不是查找生成的磁盘文件。
- 资料分类：本次为助手补充与真实用户问答，已查阅官方资料；没有新增视频字幕、关键帧或课程时间戳。
- 掌握证据：用户表示讨论有意义并要求记录；尚无独立复述和实操输出。两问均标记 **已解释未验证**。
- 实际学习时长：未知；保持暂存状态，不据此生成半小时正式记录，也不标为正式归档。
- 后续验证：由用户在 master 查看 Pod 列表及某个 Pod 的 YAML，区分对象存在、节点绑定和容器运行，并辨认 `metadata`、`spec`、`status`。本次只更新学习文档，未执行集群命令。

### 4.3 2026-10-28：P14 提到的微服务是什么？

- 来源与原始问题：用户报告正在学习第 14 集，其中提到“微服务”，希望简单解释其含义。课程沿用 [BV1PbeueyE8V，P14](https://www.bilibili.com/video/BV1PbeueyE8V/?p=14)；未提供播放时间，本次未读取 P14 字幕或关键帧，标题、CID、时长尚未核对，不复用 P13 CID。
- 资料分类：这是助手围绕真实提问补充的通用概念解释，不是 P14 课程内容摘要。定义参考 [AWS 微服务说明](https://aws.amazon.com/microservices/)。
- 助手解答：微服务是一种按业务能力将应用拆成多个职责明确、可独立部署的服务的架构；服务通过网络接口或消息协作。以电商为例，用户、商品、订单、支付可以由一个整体应用提供，也可以拆为分别运行和发布的服务。拆分后可单独更新或扩容某个服务，代价是增加网络调用、故障排查和数据一致性处理的复杂度，服务并非拆得越小越好。
- 运维与 K8s 衔接：Docker 可以打包运行这些服务，K8s 可以管理其部署、副本与故障恢复；微服务不要求必须使用 Docker 或 K8s。一个订单服务运行 3 个 Pod，通常表示同一个微服务的 3 个副本，不能仅凭 Pod 数量判断微服务数量。
- 用户掌握证据与状态：用户主动询问定义；**已解释未验证**，没有用户复述或实操结果。转入 P14 不代表 P13 的全部卡点已验证解决。
- 实际学习时长：未知，保持暂存，不生成正式记录。
- 下一步：沿 P14 继续，按需用“3 个订单服务副本与用户／订单／支付 3 个不同服务”复盘业务拆分与副本数量的区别。

### 4.4 2026-10-29：kubectl 命令入门与小测试考核

- 用户请求：准备运行虚拟机集群进行 K8s 小测试，希望提供考核；自述尚不熟悉 K8s 命令，要求先介绍命令。
- 范围与操作分工：用户亲手启动虚拟机、登录 master 并执行；助手讲解、出题和根据输出反馈，本次未连接服务器或执行集群操作。沿用 P13／P14 概念作为练习背景，不声称这些题目来自 P14 视频。
- 环境依据：历史快照为 Kubernetes v1.22.2，master、node1、node2；本次第一步读取实时版本和状态，不能把 2026-10-28 验收状态当作重启后的结果。
- 助手讲解：kubectl 经由 API Server 管理集群；资源操作常用结构为 `kubectl 动作 资源类型 [名称] [选项]`。get 查看列表／对象，describe 查看详情与相关事件，logs 查看容器日志，create／apply／scale／delete 用于后续对象变更。强调 `-n` 指定 Namespace，`-A` 查询所有 Namespace，`-o wide` 增加表格列，`-o yaml` 以 YAML 显示；不指定 Namespace 时使用当前上下文的命名空间，未配置则通常为 default。
- 四轮安排：①只读观察并解释 Node／Namespace／Pod 的关系；②确认环境后，在新建专用命名空间 `k8s-lab-20261029` 创建一个 Nginx Deployment；③扩为 2 个副本并比较 Deployment、ReplicaSet、Pod，不要求副本一定分散到两台 Node；④只删除实验中受控的单个 Pod，验证控制器补建，并在核对归属后清理当次实验资源。命名空间若已存在需先核对，不直接覆盖或删除。后面三轮暂未下发具体变更命令，待第一轮结果后逐轮教学。
- 第一轮执行位置：master（历史 IP `192.168.169.3`）的 Linux 终端。命令：`kubectl version -o yaml`、`kubectl get nodes -o wide`、`kubectl get namespaces`、`kubectl get pods -A -o wide`。讲解示例另用 `kubectl get pods -n default -o wide`。
- 预期观察：version 输出 clientVersion／serverVersion 的 gitVersion；节点表观察名称、STATUS、INTERNAL-IP，历史预期为三台 Ready；Namespace 表列出实际命名空间；Pod 表观察 NAMESPACE、NAME、READY、STATUS、NODE，未调度 Pod 的 NODE 可为 `<none>`。这些是观察目标，不是运行结果，也不是完整集群健康验收。
- 第一轮考题（助手布置，不冒充用户提问）：有几个 Node、是否 Ready；找出一个 Pod 的名称、Namespace 与 Node；解释 READY 的 `1/1`；自行写出只看 kube-system 中 Pod 并显示运行节点的命令。允许查询帮助，按命令、输出与解释评估。
- 官方核对：[kubectl 命令结构](https://kubernetes.io/docs/reference/kubectl/)、[查询速查表](https://kubernetes.io/docs/reference/kubectl/quick-reference/)、[v1.22.2 对应 kubectl version 实现](https://github.com/kubernetes/kubectl/blob/v0.22.2/pkg/cmd/version/version.go)。version 的 YAML 输出已核对旧版支持；实际客户端／服务端版本仍待用户输出。
- 证据与状态：**已讲解、已布置，未执行／未验证**。没有虚构输出，没有据此记为用户掌握；学习时长未知，保持暂存。
- 下一步：接收四条基础查询输出与四个考题的回答。若出现连接失败、NotReady 或异常 Pod，保留原始错误并收集证据后排障，再决定后续创建实验。

### 4.5 2026-10-29：第一轮提交与 READY 纠正

- 来源：用户提交第一轮 4 道考题的命令、输出与解读；这是实际操作证据，不是助手代操作或模拟输出。记录时保留核心事实，不用 AGE、RESTARTS 的时间推算学习时长。
- 第 1 题：用户执行 `kubectl get nodes`，输出 master、node1、node2 均 Ready，VERSION 均为 v1.22.2；回答“3 个 node，都 ready”。**正确**。VERSION 列代表节点 kubelet 版本，尚未收到此前布置的客户端／API Server 版本查询。
- 第 2 题：用户从全局 Pod 表识别 `etcd-master` 属于 `kube-system`、运行在 `master`。**正确**，提供了 Namespace 归属与 Node 运行位置的读表证据。所贴全局表共 15 个 Pod，均 Running、READY 1/1；其中 default/nginx-5d54fb6d7f-bfdwt 在 node2、IP 10.244.2.2。全局查询粘贴命令是 `kubectl get pods -A`，但输出含 IP／NODE 等 wide 列，存在记录不一致，原因未确认；不擅自补成用户已输入 `-o wide`。
- 第 3 题原回答：认为 READY 前一个 1 是 ready 的 Pod 个数，后一个 1 是这个 Node、Namespace 中同名 etcd-master Pod 的总数。**错误，待纠正后复盘**。
- 助手补充：在当前 v1.22 的 `kubectl get pods` 表中，一行表示一个 Pod；READY 的分子是该 Pod 内已就绪的普通容器数，分母是该 Pod 配置的普通容器总数。etcd-master 的 1/1 表示这个 Pod 中 1 个普通容器、该容器已就绪。0/1、1/2、2/2 同理；不要与应用副本数或 Node 上的 Pod 数量混淆。容器 Running 与 Ready 不是同一个判断。
- 第 4 题：用户独立组合并执行 `kubectl get pods -n kube-system -o wide`，所贴输出共 12 个 kube-system Pod，含 NODE 列。**正确**。表中同一个 kube-system Namespace 的 Pod 分布在 master、node1、node2，能用于复盘命名空间与运行节点的交叉关系。
- 状态汇总：**4 题中 3 题正确；第 3 题已解释未验证**。已验证查询与读表的具体能力，不据此认定掌握所有 kubectl 命令，也不将列表正常记为完整网络验收。version 和 namespaces 两条原定查询的输出尚未提供，执行情况未知。
- 只读补充练习：在 master 执行 `kubectl describe pod etcd-master -n kube-system`，用途是查看该 Pod 内的容器详情；预期可在 `Containers:` 中看到容器名、State、Ready 等字段。命令尚未执行，不预填实际输出。依据 [官方 Pod 排查说明](https://kubernetes.io/docs/tasks/debug/debug-application/debug-running-pod/)。
- 助手补充考题：①假设有 3 个 Pod，每个含 2 个普通容器且全部就绪，列表有多少行（不含表头）、每行 READY 是什么；②其中一个 Pod 有一个容器未就绪，它的 READY 是什么；③执行上述 describe，提供 Containers 中容器名称与 Ready 的相关原文。按项目新约定在消息末尾附空白作答模板，不替用户填写。
- 下一步：接收这次 READY 复盘与容器详情，随后继续第二轮创建实验。实际学习时长仍未知，不形成正式归档。

### 4.6 2026-10-29：READY 复盘通过，多容器 describe 问答与第二轮布置

- 用户真实问题：一个 Pod 里有多个容器时，`kubectl describe pods` 的 Containers 下是否分别有多个容器的描述？助手解答：指定 Pod 名称后，Containers 下按普通容器名称分别列出 Image、State、Ready 等信息；`pod` 和 `pods` 均可用。不指定 Pod 名称时会描述查询范围内的多个 Pod，应区分 Pod 之间的分段与单个 Pod 内的容器分段。
- 复盘证据：用户解释 3 个 Pod 各有 2 个容器且全部就绪时，输出 3 行、每行 READY 为 2/2；其中一个 Pod 只有一个容器就绪时为 1/2。两题均正确，原先把 READY 当 Pod 数量的误解已通过这次复述纠正。
- 实操证据：用户实际贴出 `kubectl describe pods etcd-master -n kube-system | grep -Ei 'namespace|Ready'`，输出为 Namespace kube-system、缩进的 `Ready: True`、条件行 `Ready True` 与 `ContainersReady True`。填写的“执行命令”一栏写成 `-n kubesystem`，实际终端命令为正确的 `-n kube-system`；不把未展示的错误命令推定为已运行失败。
- 助手解释：缩进的 `Ready:` 是 Containers 中的单个容器状态；Conditions 中 ContainersReady 汇总容器就绪情况，Ready 表示 Pod 整体的就绪条件（还可能受 readiness gates 等因素影响）。过滤结果丢失 Containers／Conditions 标题及容器名称，所以不能把三个 True 当作三个容器。当前证据验证了 describe 查询成功，但未保留容器名称，不能替用户补造。
- 第一轮状态：核心考点已通过；容器名原文未提供，容器与 Pod 条件的区分属于本次新补充、未独立验证。学习时长未知，保留草稿。
- 第二轮目标与边界：由用户在 master 新建专用 Namespace `k8s-lab-20261029`，创建名为 `web` 的 Nginx Deployment，期望 1 个副本；观察 Deployment → ReplicaSet → Pod。沿用交接中验证过的镜像 `registry.aliyuncs.com/k8sxio/nginx@sha256:f49a843c290594dcf4d193535d1f4ba8af7d56cea2cf79d1e9554f077f1e7aaa`；不能保证目标调度节点已有缓存或此刻镜像仓库可达。第二轮不做扩缩容、对外暴露或清理，保留对象用于后续练习。
- 本轮命令（已布置、未执行）：先补 `kubectl version -o yaml`、`kubectl get namespaces`；新命名空间不存在时执行 `kubectl create namespace k8s-lab-20261029`，再执行 `kubectl create deployment web --image=registry.aliyuncs.com/k8sxio/nginx@sha256:f49a843c290594dcf4d193535d1f4ba8af7d56cea2cf79d1e9554f077f1e7aaa --replicas=1 -n k8s-lab-20261029`；查询 `kubectl get deployments,replicasets,pods -n k8s-lab-20261029 -o wide`。若 Namespace 已存在，先提供输出核对来源，不直接复用、覆盖或删除。前置查询失败或版本与记录不符时先贴输出核对。
- 预期结果：新 Namespace 与 Deployment 创建成功；正常情况下控制器建立 1 个 ReplicaSet、1 个 Pod，Pod 最终 Running、READY 1/1。创建成功仅表示 API 接受对象，不保证容器已运行。Deployment 表的 READY 表示就绪 Pod 副本数／期望副本数，Pod 表的 READY 表示就绪容器数／容器总数。若未就绪，查看对应实验 Pod 的 describe 与 Events 后分析，不根据状态名称直接断定根因。
- 第二轮考题：①贴前置版本、Namespace 查询及两条创建命令的输出；②贴组合查询的完整输出，记录三类对象的数量及 Pod 的名称、Namespace、Node、READY；③说明自己直接创建的工作负载对象，以及其余对象由谁创建。消息末尾按顺序提供空白作答模板。
- 官方参考：[describe 排查说明](https://kubernetes.io/docs/tasks/debug/debug-application/debug-running-pod/)、[create deployment 参数](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_create/kubectl_create_deployment/)。只使用旧版已有的基础命令；实时客户端／API Server 版本仍待前置查询提供。
- 后续起点：评阅第二轮真实输出和用户解释，再推进扩容测试；本次助手没有连接服务器或代执行任何实验。

### 4.7 2026-10-29：三台虚拟机自动校时与 K8s 时间依赖

- 用户真实请求：发现虚拟机关机/开机后时间不对，明确要求助手连接三台机器配置开机和挂起恢复自动校时，并解释对 K8s 的影响。
- 分类：助手代操作的环境维护与补充问答，不是视频课程摘要，也不是用户独立实操证据；实际学习时长未知，保留暂存。
- 变更前：三台 chronyd 已启用、NTP 来源可达，但 System time 仍慢约 82534–82543 秒；原 makestep 1.0 3 限制了后续大偏差的直接修正；三台没有 open-vm-tools。时区本来已是 Asia/Shanghai。
- 已实施：保留现有 NTP 来源，将轮询设为约 64 秒、makestep 1.0 -1；新增 root 管理的 /usr/local/sbin/k8s-time-sync 和开机启用的 k8s-time-sync.service。开机脚本等待实际同步后写 UTC RTC；挂起恢复由持续运行的 Chrony 自动校正。网络离线时不能保证立即同步。
- 验证：三台时间已恢复，NTP synchronized=yes，helper 成功、两服务 enabled；重新启动时间服务时出现的 DNS 初始化 503 已修复并在三台重测通过。三个节点 Ready，最终 16 个 Pod Running/1/1，API readyz、Nginx 和 Dashboard 检查通过。助手实查客户端/API Server 均 v1.22.2，这不替代用户自己的版本查询证据。
- 边界：未实际重启整机、挂起恢复或断网演练。检查时观察到 k8s-lab-20261029 的 web Pod，非本会话创建，未修改该实验资源。第二轮学习评阅继续依据用户提交的输出。
- 问答解答：大时间偏差可影响 TLS 证书有效期、带期限 Token、CronJob 调度、日志/事件/AGE、监控与业务容器内的时间逻辑；认证中断可能间接造成节点状态异常。不能认为有时差就必定 NotReady 或 etcd 数据损坏。容器通常共享 Node 时钟；NTP 同步和时区显示是不同问题。
- 状态：服务层面修复已验证；真实挂起恢复待下次操作后验证；概念已解释、用户理解未考核。
- 细节、脚本、真实输出、备份与回滚：[自动校时维护说明](../operations/TIME_SYNC.md)、[原始验收输出](../../logs/time-sync-20261029.json)。
- 本问题下次起点：实际恢复三台虚拟机后分别查 date、chronyc tracking、timedatectl status，再查集群；原 P14/第二轮学习起点保留。

### 4.8 2026-10-29：第二轮提交——查询范围与对象类型纠正

- 用户实操证据：`kubectl version -o yaml` 中 clientVersion.gitVersion 与 serverVersion.gitVersion 均为 v1.22.2。Namespace 列表为 default、kube-flannel、kube-node-lease、kube-public、kube-system、kubernetes-dashboard，6 个均 Active；未显示实验 Namespace。该列表可能来自创建前，不能据此推断当前实验 Namespace 不存在。
- 用户组合查询：`kubectl get pod,deployment,rs -o wide`，未指定 `-n`。显示 Pod nginx-5d54fb6d7f-bfdwt（Running，1/1，node2，IP 10.244.2.2）、Deployment nginx（READY 1/1）及两个 RS：nginx-5d54fb6d7f 为 DESIRED/CURRENT/READY=1/1/1，nginx-847bc9794 为 0/0/0。用户计数 1 Deployment、2 RS、1 Pod，及对 Pod READY 的解释均正确。
- 关键范围问题：本次表格是已有 nginx，没有显示本轮目标 web。没有 `-n` 时使用当前上下文的 Namespace，未配置时通常为 default；前一条 create 命令的 `-n k8s-lab-20261029` 不会改变后一条查询的范围。结合此前用户全局表，同名 nginx Pod 属于 default，但本次表格本身没有 Namespace 列，应显式查询确认目标作用域。
- 资源身份问题：用户将 `pod/nginx-5d54fb6d7f-bfdwt` 填入“所属 Namespace”，Pod 名称栏留空。助手纠正：`pod/` 是混合资源查询中的类型前缀，名称是 nginx-5d54fb6d7f-bfdwt，整段不是 Namespace。
- 用户创建命令：贴出了 `kubectl create deployment web --image=registry.aliyuncs.com/k8sxio/nginx@sha256:f49a843c290594dcf4d193535d1f4ba8af7d56cea2cf79d1e9554f077f1e7aaa --replicas=1 -n k8s-lab-20261029`，但未贴 Namespace／Deployment 创建回显。用户认为直接创建的对象是“web 的 pod”；助手纠正为名称为 web 的 Deployment。create 后的 deployment 指定对象类型，web 指定该对象的名称。
- 创建关系回答：用户回答控制器创建 RS、RS 控制创建 Pod 并保证 replicas 数量，方向基本正确。精确表述为 Deployment 控制器根据 Deployment 创建／管理 RS，ReplicaSet 控制器根据 RS 创建／维护 Pod，操作通过 API Server 完成；RS 对象本身不是执行代码的进程。
- 两个 RS 的补充解释：对象数量与副本数不同；输出中一个 RS 期望并拥有 1 个 Pod，另一个期望与当前均为 0，因此不要求有两个 Pod。两个 RS 使用不同镜像，这与更新后保留旧 RS 的现象一致；Deployment 可保留旧 RS 供回滚，不把“新实验预期 1 个 RS”推广成任何 Deployment 永远只有 1 个 RS。具体归属和更新历史需 ownerReferences／describe／rollout history 进一步证实，不仅凭名称断言。
- 跨记录证据边界：上方自动校时维护记录曾观察到 k8s-lab-20261029 中的 web Pod，这是另一会话的历史代操作检查证据；不替代本轮用户查询，也不据此断定此刻状态。优先只读核查，不重复创建或删除现有对象。
- 本次反馈状态：版本、既有资源计数、Pod READY 已验证；第二轮 web 创建与运行的本轮证据待补充；Namespace／对象类型纠正已解释未验证。学习时长未知，不依据 AGE 或时间校正推算。
- 后续命令：由用户在 master 执行 `kubectl get namespace k8s-lab-20261029` 与 `kubectl get deployment,rs,pods -n k8s-lab-20261029 -o wide`。用途为确认实验 Namespace 是否存在及其中真实对象；有 NotFound 或 No resources found 也保留原始输出，先判断状态再决定创建或修复。
- 补充考核：①贴上述两条查询原始输出；②根据实验结果填写 Deployment 名称、Pod 名称、Namespace、Node（没有则写未找到）；③复述 create deployment web 直接创建的对象类型，以及 -n 是否会自动影响下一条查询。末尾提供与题目对应的空白作答模板。
- 官方参考：[Deployment 的更新与旧 ReplicaSet 保留](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)、[ReplicaSet 控制机制](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)。属于助手补充，不冒充视频课程内容。

### 4.9 2026-10-29：第二轮通过，-A／默认 Namespace 补充与第三轮布置

- 用户实际查询：`kubectl get namespace k8s-lab-20261029` 返回 Active；`kubectl get deployment,rs,pods -n k8s-lab-20261029 -o wide` 返回 Deployment web（READY 1/1，UP-TO-DATE 1，AVAILABLE 1）、RS web-5dcdf98765（DESIRED/CURRENT/READY 均 1）和 Pod web-5dcdf98765-d2pld（Running，READY 1/1，RESTARTS 0，IP 10.244.1.4，NODE node1）。这些是用户提交的实操证据，原创建回显仍未提供，但后续查询已验证对象存在和运行。
- 用户回答：Deployment 名称 web、Pod 名称 web-5dcdf98765-d2pld、Namespace k8s-lab-20261029、Node node1，均正确；明确 create deployment web 直接创建 deployment，且 -n 不影响下一条命令，均正确。第二轮核心考点通过。
- 用户额外命令：`kubectl get pods -n k8s-lab-20261029 -A -o wide | awk 'NR == 1 || tolower($0) ~ /k8s-lab-20261029|web/'`，过滤后显示上述实验 Pod。
- 助手补充：`-A` 表示跨所有 Namespace 查询，会忽略 `-n` 指定的范围；随后 awk 只是本地筛选已返回的行。全行正则匹配 web 也会匹配其他 Namespace 中包含该词的对象，不能等同于精确指定 Namespace。本实验直接使用 `-n k8s-lab-20261029` 即可。
- 默认 Namespace 纠正：用户说“不加 -n 默认用 default”，需要补充为“使用当前上下文配置的 Namespace，未设置时才回退为 default”。这一细节和参数优先级已解释，尚未独立复述验证。
- 第三轮范围：继续由用户在 master 操作同一个实验 Deployment web，把期望副本从 1 改为 2；不修改 Pod 模板、不增加 Namespace，不操作 default 的 nginx。命令为 `kubectl scale deployment web --replicas=2 -n k8s-lab-20261029`，然后 `kubectl get deployment,rs,pods -n k8s-lab-20261029 -o wide`。
- 预期（不是实际结果）：scale 回显 deployment.apps/web scaled 仅表示期望副本数更新成功；控制器协调完成后，1 个 Deployment、原来的 1 个 RS、2 个 Pod。Deployment READY 2/2，RS DESIRED/CURRENT/READY 均为 2，每个 Pod 内仍为 1 个容器、各自 READY 1/1。扩容复制 Pod 模板，不是给原 Pod 增加容器；没有显式分散约束，不要求两个 Pod 必须位于不同 Node。
- 如需观察变化：在 master 执行 `kubectl get pods -n k8s-lab-20261029 -o wide -w`，-w 持续观察，Ctrl+C 仅退出观察；此命令为可选辅助，未执行。
- 第三轮考题：①贴 scale 回显和组合查询完整输出；②根据实际输出填写 Deployment／RS／Pod 数量，以及每个 Pod 的名称、Namespace、Node；③解释 Deployment 的 READY 与各 Pod 的 READY 分别统计什么，扩容改变的是 Pod 数量还是原 Pod 内容器数量。按顺序提供空白模板，允许写不确定或未执行。
- 官方核对：[get 的 -A 参数](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_get/)、[scale 命令](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_scale/)。基础命令适用于已由用户确认的 v1.22.2。
- 状态与边界：第二轮已验证；第三轮已讲解、已布置、未执行验证；实际学习时长未知，保持暂存。助手未连接服务器或代操作。

### 4.10 2026-10-29：kubectl 的 Tab 自动补全

- 用户真实问题：在三台虚拟机使用 kubectl 时，输入 Namespace 名称的唯一前缀仍无法按 Tab 补全，希望了解可用工具。
- 助手解释：使用 bash-completion 与 kubectl 自带的 Bash 补全脚本；Shell 通过脚本理解子命令、参数，资源名称补全还依赖当前用户的 kubeconfig、API 可达性和查询权限。唯一前缀也需要先加载补全功能。
- 环境依据：本会话此前实际核对 CentOS 7、kubectl/服务端 v1.22.2。此次没有重新连接服务器，未检查三台当前交互式 Shell、bash-completion 安装情况或用户 kubeconfig，不将缺少软件包直接断言为已证实根因。
- 提供的亲手操作步骤：先在 master 的 Bash/root 会话执行 yum install -y bash-completion；用 vim ~/.bashrc，在保留原内容的前提下追加 source /usr/share/bash-completion/bash_completion 和 source <(kubectl completion bash)；执行 source ~/.bashrc 后试按 Tab。其他机器/登录用户需分别配置，使用本机 kubectl 生成匹配版本的脚本。
- 示例：kubectl get namespace k8s- 后按 Tab；若只有 k8s-lab-20261029 匹配且查询正常，预期补全该名称。-n 后的 Namespace 和指定 Namespace 中的 Pod 名也可补全；多个候选通常连按两次 Tab 查看。示例是预期行为，未实际验证。
- 排查入口：type _init_completion、complete -p kubectl、kubectl get namespaces；区分补全框架未加载、kubectl 规则未注册和集群资源查询失败。worker 节点角色不等于当前用户已配置 kubectl 管理访问。
- 官方参考：[Linux kubectl 自动补全说明](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/#enable-shell-autocompletion)。版本标签源码网页抓取失败，本机 HTTP 获取也受网络限制；不声称已读取该版本实现。采用已有 Bash completion 方法并让目标机的已安装 kubectl 生成脚本，不下载新版补全文件或升级 kubectl。
- 状态：已说明配置方法，用户未提交执行结果，未代安装或修改虚拟机；学习时长未知，保留草稿，原第三轮扩容学习起点不变。

### 4.11 2026-10-29：逐段理解当前 .bashrc

- 用户真实问题：贴出 .bashrc，包含 rm/cp/mv 的 -i 别名、条件加载 /etc/bashrc、M2_HOME 与 PATH、bash-completion 与 kubectl completion 两行，希望解释各项含义。
- 证据边界：用户提供的是文件内容；未标明来自哪一台机器，也未提交加载结果或 Tab 成功演示。确认所贴文本包含补全配置，但不推定三台均已配置或安装、加载成功。
- 助手解释：# 开头是注释；alias 在交互式 Bash 中为命令提供替代写法，rm -i 删除前确认，cp -i/mv -i 覆盖目标前确认；别名不会修改这些程序本身，非交互脚本默认不展开别名。
- 条件加载：if [ -f /etc/bashrc ] 检查是否存在该普通文件，then 分支用 . /etc/bashrc 在当前 Shell 读取执行，fi 结束判断；点命令与 source 同义。CentOS 的 /etc/bashrc 提供系统公共 Bash 配置，~/.bashrc 属于当前用户。
- 环境变量：M2_HOME 记录 Maven 安装目录；export 让之后启动的子进程继承变量，不代表立即影响其他用户/已运行进程。PATH 是冒号分隔的外部命令搜索目录列表；原 PATH 后追加 $M2_HOME/bin，使 mvn 可通过名称找到，原有目录优先。赋值本身不安装 Maven，也未验证该目录实际存在。
- 补全：第一条 source 加载 Bash 补全框架；kubectl completion bash 生成补全代码，<(...) 是进程替换，将命令输出暴露为可读取的文件路径，外层 source 在当前 Shell 执行这些定义以注册补全。与直接 bash 执行配置的子进程作用域不同。
- 生效方式：交互式非登录 Bash 读取 ~/.bashrc，登录会话通常通过 ~/.bash_profile 间接加载；不能理解成所有 Shell 脚本或 systemd 服务都自动加载。保存文件后可在对应 Bash 终端 source ~/.bashrc 让当前会话生效；编辑沿用 vim。
- 资料：[Bash 启动文件](https://www.gnu.org/software/bash/manual/html_node/Bash-Startup-Files)、[Bash 进程替换](https://www.gnu.org/s/bash/manual/html_node/Process-Substitution.html)、[Bash 手册](https://www.gnu.org/s/bash/manual/bash.html)、前条 Kubernetes 官方补全说明。
- 状态：助手补充讲解，未执行虚拟机命令、未修改其 .bashrc；用户理解未考核，学习时长未知，保留暂存，原学习起点不变。

### 4.12 2026-10-29：第三轮扩容成功，Deployment READY 待巩固

- 用户实际执行：`kubectl scale deployment web --replicas=2 -n k8s-lab-20261029`，回显 `deployment.apps/web scaled`；随后组合查询确认 Deployment web 的 READY 2/2、UP-TO-DATE 2、AVAILABLE 2，原 RS web-5dcdf98765 的 DESIRED/CURRENT/READY 均为 2。
- Pod 证据：web-5dcdf98765-d2pld（10.244.1.4）与新增的 web-5dcdf98765-dpxbr（10.244.1.5）均位于 node1，Namespace 为 k8s-lab-20261029，均 Running、READY 1/1、RESTARTS 0。同一 Node 承载两个副本符合本轮要求，不据此判为调度失败。
- 用户回答与评价：Deployment 数量 1、Pod 数量 2 正确；主动区分“RS 自己的数量 1”和“RS 维护的 Pod 数量 2”，正确。两个 Pod 的名称、Namespace、Node 均正确。各 Pod READY 表示一个容器、一个就绪，以及扩容增加 Pod 数量的回答均正确。
- 用户明确卡点：对“Deployment 的 READY 及其含义”填写“不会”。助手补充：Deployment READY = 已就绪的 Pod 副本数／期望的 Pod 副本数。当前 2/2 中，后一个 2 对应 scale 设置的期望数量，前一个 2 是就绪副本数；Pod 表的 1/1 统计单个 Pod 内容器，两个表的统计单位不同。
- 期望数边界：Deployment READY 的分母不是当前已存在 Pod 的总数；例如 1/3 说明期望 3 个、就绪 1 个，仅凭这一列不能判断另外两个 Pod 是否已创建。当前实际 Pod 数量应结合 Pod 列表或其他状态字段判断。
- 官方核对：[Deployment 列表字段说明](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)。属于助手针对真实卡点的补充，不是视频内容摘要。
- 状态：**第三轮实操成功；Deployment READY 概念已解释未验证**。不因命令成功把用户明确不会的部分记为已掌握。实际学习时长未知，不根据对象 AGE=44m 认定学习满半小时。
- 本次仅补一道口头题：假设某个 Deployment 的 READY 为 1/3，前一个 1 和后一个 3 各表示什么；末尾提供空白模板。本轮不新增集群变更命令，第四轮自愈及清理尚未开始，用户准备继续时再推进。

### 4.13 2026-10-29：第三轮复盘通过与第四轮自愈练习布置

- 用户真实回答：Deployment READY 为 1/3 时，前一个 1 表示目前已有一个副本 ready，后一个 3 表示 Deployment 期望三个副本就绪。评价：正确；这里的副本单位是 Pod。第三轮实操和核心概念均通过。
- 第四轮目标：由用户删除专用实验 Namespace 中一个由 RS 管理的 Pod，观察期望副本数保持 2 时，ReplicaSet 控制器创建新的 Pod 来补足数量。本轮仍保留 Deployment、RS 和 Namespace，收集结果后再指导收尾清理。
- 操作位置：两个终端都登录 master。终端 A 执行 `kubectl get pods -n k8s-lab-20261029 -o wide -w`，初始应能看到上次已验证的两个 Pod。指定删除目标为用户此前实际输出中的 web-5dcdf98765-dpxbr；若当前找不到该目标，先贴最新列表，不猜新名称或扩大删除范围。
- 终端 B 的实验命令（已布置、未执行）：`kubectl delete pod web-5dcdf98765-dpxbr -n k8s-lab-20261029`，仅删除这个实验 Pod；随后用 `kubectl get deployment,rs,pods -n k8s-lab-20261029 -o wide` 取得最终快照。所有操作由用户亲手完成，助手未代操作。
- 观察与预期：旧 Pod 终止，新 Pod 按同一模板被创建，最终通常为 Deployment READY 2/2、原 RS 维持 2 副本、两个 Pod 各 1/1；这是预期而非实际结果。新对象有新身份，不能解释成原 Pod 复活；IP／Node 不要求与旧 Pod 相同。删除与补建可以重叠，不要求一定观察到仅剩一行的瞬间。
- watch 使用边界：-w 会随变化重复打印状态，不能按累计输出行数统计当前 Pod 数量；最终数量以不带 -w 的查询快照为准。Ctrl+C 退出观察，不停止 Pod。该补建能力来自 RS 的管理关系，不适用于所有独立 Pod。
- 第四轮考题：①提供删除回显与最终组合查询输出；②记录新 Pod 名称、Node、最终 Pod 数量和 Deployment READY；③说明删除单个 Pod 是否改变期望副本数、哪个控制器负责补建。末尾提供一一对应的空白模板。
- 官方依据：[ReplicaSet 的工作机制](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)。使用已确认 v1.22.2 支持的基础行为；不引入新版专属功能。
- 状态：第三轮已验证通过；第四轮已说明／已布置、未执行／未验证。学习时长仍未知，不形成正式记录。

### 4.14 2026-10-29：第四轮补建验证通过，布置实验清理

- 用户实际执行：`kubectl delete pod web-5dcdf98765-dpxbr -n k8s-lab-20261029`，回显 `pod "web-5dcdf98765-dpxbr" deleted`；随后提交不带 -w 的组合查询最终快照。
- 实际结果：Deployment web 为 READY 2/2、UP-TO-DATE 2、AVAILABLE 2；同一 RS web-5dcdf98765 的 DESIRED/CURRENT/READY 均为 2。原 Pod web-5dcdf98765-d2pld（10.244.1.4）保留，补建 Pod 为 web-5dcdf98765-p5sgv（10.244.1.6）；两者均在 node1，Running、READY 1/1、RESTARTS 0。新 Pod 名称与 IP 不同，表明创建了新 Pod；未提供 watch 过程，不能声称用户实际观察到了特定中间状态。
- 用户回答与评价：新 Pod 名称、Node、最终数量 2、Deployment READY 2/2 均正确；“删除单个 Pod 不改变期望副本数”正确。关于控制器，用户描述 controller 根据 Deployment 定义的副本数通过 RS 维护 Pod，整体方向正确。
- 助手补充：Deployment 控制器管理 RS，ReplicaSet 控制器根据 RS 的期望副本数直接补建 Pod。第四轮实操和基本原理通过；精确控制器名称为本次补充，不冒充用户已自行准确命名。
- 清理步骤（仅布置、未执行）：在 master 执行 `kubectl delete deployment web -n k8s-lab-20261029`，随后 `kubectl get deployment,rs,pods -n k8s-lab-20261029`；预期所属 RS 和 Pod 经默认级联删除后不再列出。若短暂出现 Terminating，等待后再查询。此查询只核对指定的三类资源，不表示 Namespace 已不存在。
- 再执行 `kubectl delete namespace k8s-lab-20261029` 清理本次专用 Namespace 及其中剩余资源，用 `kubectl get namespace k8s-lab-20261029` 验证；预期返回 NotFound。所有输出均为预期，待用户回传实际证据；本次助手未连接集群或代操作。
- 原理补充：删除单个受控 Pod 时，RS 的期望数仍为 2，因此会补建；默认删除 Deployment 会连带删除它拥有的 RS 和 Pod，最终不再维持这组副本。依据：[ReplicaSet 工作机制](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)、[官方级联删除说明](https://kubernetes.io/docs/tasks/administer-cluster/use-cascading-deletion/)。沿用已确认 v1.22.2 支持的基础命令。
- 本次收尾提交项：Deployment 删除回显与后续组合查询输出；Namespace 删除回显与后续查询输出。末尾提供对应空白模板，不新增未经提问的用户问题。
- 状态：第四轮通过，清理待验证；实际学习时长仍未知，不将 Pod AGE=66m 或新 Pod AGE=87s 作为学习时长，不形成正式记录。

### 4.15 2026-10-29：实验资源清理验证完成

- 用户实际执行：`kubectl delete deployment web -n k8s-lab-20261029`，回显 `deployment.apps "web" deleted`；随后执行 `kubectl get deployment,rs,pods -n k8s-lab-20261029`，实际输出 `No resources found in k8s-lab-20261029 namespace.`。据此确认该 Namespace 中这三类实验资源已不再列出，不将这个查询单独解释为 Namespace 已删除。
- 用户随后执行：`kubectl delete namespace k8s-lab-20261029`，回显 `namespace "k8s-lab-20261029" deleted`；再执行 `kubectl get namespace k8s-lab-20261029`，实际输出 `Error from server (NotFound): namespaces "k8s-lab-20261029" not found`。这是删除后按名称查询的预期结果，确认专用 Namespace 已不存在。
- 评价：收尾清理通过，本次四轮基础实验完成。用户亲手按指导完成了查询、创建、扩容、删除受控 Pod 后观察补建及清理；不能据此推定已能脱离指导完成全部操作，或把此前未验证概念改记为已掌握。
- 助手本次仅核对用户输出并更新本地记录，没有连接集群、执行清理或额外检查全局健康。下一步回到用户当前 P14 视频学习主线，不自动开始新一轮集群变更。
- 状态：本次实验没有待执行的收尾命令；学习时长仍未知，用户尚未表达本次学习结束，继续保留暂存，不形成正式记录。此前“清理待验证”等条目为历史状态，以本条和顶部状态为准。

### 4.16 2026-10-29：Pod 的定义与“对象已存在、容器未启动”的区别

- 用户真实问题：选中 P13 笔记的对象创建与调度流程后，指出 Pod 先经过 RS 创建、Scheduler 调度到 Node，之后 kubelet 还需配合运行时落实容器，因此询问“Pod 实际上不是正在运行的容器，对吧，那 Pod 应该怎么定义”。
- 用户已有理解证据：正确区分对象创建与应用容器启动，并复述本例的创建、调度、运行顺序；没有提交额外的集群状态或容器运行证据。
- 助手解答：Pod 是 Kubernetes 中最小的可部署、可调度单位，将一个或多个紧密关联的容器作为整体管理，定义运行要求与共享环境。同一 Pod 的容器安排到同一 Node，共享网络环境，也可以按配置共享存储卷；并非自动共享整个根文件系统。
- 两个层面：API 对象记录 metadata、spec、status；Node 上的 kubelet 配合容器运行时落实环境并启动容器。对象在启动前后都可存在，启动后继续记录状态；不是对象消失后转换成容器。任务单类比仅帮助理解需求记录、执行与回报，不替代 Pod 的完整定义。
- 官方依据：[Pod 定义](https://kubernetes.io/docs/concepts/workloads/pods/)、[Pod 生命周期](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)。本次核对官方基础概念，沿用已确认 v1.22.2 环境，不涉及新版专属字段。
- 笔记同步：已在 [P13 笔记](video-notes/P013-什么是资源.md) 的对象创建流程前增加定义，并追加独立问答条目，保留原流程和问答。属于助手补充，不冒充视频内容；未读取新字幕或画面，观看位置仍为 P14。
- 状态：部分理解已有用户主动推导证据；完整定义和共享资源边界已解释未验证。本次无考题、无新增实验、无服务器连接；学习时长未知，继续暂存。

### 4.17 2026-10-29：已分配节点后的启动失败与 Ready 含义

- 用户真实问题：Pod 分配到 Node 后，实际容器是否可能运行不起来；Ready 表示已经分配节点，还是容器已经正常运行。
- 助手解答：可能启动失败，镜像拉取、存储／网络准备、应用启动配置均可能出问题。PodScheduled 表示已调度，Running 是运行阶段且不保证全部容器就绪，Pod Ready 表示按规则判断可接收请求。READY 列统计就绪容器数／配置容器数；Pod Ready 条件另外考虑已配置的 readinessGates。
- 就绪判定：readinessProbe 用于检查是否准备好接收请求；未配置时通常启动完成即可判定容器就绪，不能推定 K8s 自动验证所有业务。假设的单容器 Pod 可以已在 node1 上运行，却显示 Running、READY 0/1；具体不就绪原因需进一步收集证据，不能根据例子认定用户集群故障。
- 来源与版本：已阅读 [v1.22 官方文档源码](https://github.com/kubernetes/website/blob/release-1.22/content/en/docs/concepts/workloads/pods/pod-lifecycle.md) 并核对 [就绪探针说明](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/#define-readiness-probes)，不引入新版本专属字段。定义与问答已同步到 [P13 笔记](video-notes/P013-什么是资源.md)。
- 状态：已解释未验证；本次没有实验、服务器操作或新考题，故障及状态示例均为助手补充。此前 READY 数字计数的正确作答证据仍有效；实际学习时长未知，暂存未归档。

### 4.18 2026-10-29：严格核对用户对部署全过程的复述

- 用户真实复述：controller 根据 Deployment 要求指挥 RS 创建 Pod，Pod 信息写入 etcd 完成创建，再将信息分配给 Scheduler，Scheduler 调度至合适 Node，Node 使用 kubelet 和节点上的“容器”创建实际容器；要求严格检查理解。
- 评价与已有证据：主流程顺序正确，已经区分对象创建和容器进程运行；知道 etcd 存储对象、Scheduler 选择节点、kubelet 参与节点执行。但尚不能将组件分工与通信机制整体记为已掌握。
- 四处校正：①Deployment 控制器管理 RS 对象，RS 控制器创建 Pod 对象，RS 对象不是执行程序；②控制器经 API Server 创建对象，由 API Server 持久化到 etcd，控制器不直接写 etcd；③Scheduler 通过 API Server 获取／监听已存在但尚未绑定 Node 的 Pod，完成选节点并经 API Server 提交绑定，不是被派发“待创建 Pod 的数据”；④kubelet 获取本节点 Pod 后调用容器运行时 containerd 创建和启动容器，不是用现有应用容器创建新容器。
- 助手补全：kubelet 回报 Pod／容器状态到 API Server；对象与状态保存在 etcd，各组件持续观察并协调。完整流程称部署或创建到运行流程；调度只指其中的选择节点与绑定环节。本次仅讨论 Deployment 管理的普通 Pod。
- 来源与同步：已核对 [RS](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)、[API](https://kubernetes.io/docs/concepts/overview/kubernetes-api/)、[Scheduler](https://kubernetes.io/docs/concepts/scheduling-eviction/kube-scheduler/)、[kubelet](https://kubernetes.io/docs/reference/node/kubelet-sync-loop/) 的官方基础职责说明，沿用已确认的 v1.22.2／containerd 环境；完整问答追加到 [P13 笔记](video-notes/P013-什么是资源.md)，不标为视频原文。
- 状态：本次为对用户主动复述的反馈，没有额外出题或新增实验；四处校正与状态回报未获用户修正后复述，Ready 的此前待验证状态保留。本次没有服务器操作，学习时长未知，继续暂存。

### 4.19 2026-10-29：提前精读 P14–P25，准备后续答疑

- 用户真实请求：希望助手先 review 后续章节，便于用户学习后马上提问；在范围确认中选择“先精读 P14–P25，跟随我的学习进度再继续”。
- 已完成：通过已验证的 B 站登录与 yt-dlp 流程取得并完整阅读 12 节共 6,268 条中文 AI 字幕，逐 P 核对官方标题、CID、时长与主题；实际逐张查看每节一张、共 12 张 1920×1080 关键画面。视频合计 4:45:38 为源材料长度，不是用户实际学习时长。
- 资料入口：[统一索引](video-notes/P014-P025-预习索引.md)、[P14–P17](video-notes/P014-P017-预习精读.md)、[P18–P21](video-notes/P018-P021-预习精读.md)、[P22–P25](video-notes/P022-P025-预习精读.md)、[关键画面](video-notes/P014-P025-关键画面核对.md)。各组记录时间戳、课程主线、助手补充、与 Linux/Docker 经验的联系、v1.22.2 适配和独立问答章节。
- 助手核对重点：PID 共享配置、普通 init 的失败重试、readiness 持续检查、startup 成功/失败阈值、RS 的选择器及归属、apply 的历史声明与省略字段、普通 replace 和 force 重建的区别。部分课件处于错误演示或编辑中，已注明不可直接照抄；具体官方来源和读取限制保留在笔记。
- 状态：**助手资料准备完成，用户掌握状态不变**。这是字幕精读和关键画面抽查，未完整听看全部视频，未逐字符核验全部 YAML，未复现课程实验或连接三台服务器。预备的易问点不是已发生的用户提问。
- 续接：当前课程仍为 P14；根据真实提问或实验输出继续。后续章节在后续学习会话中随进度准备，本次未读取 P26 以后。实际学习时长未知，继续暂存，不生成正式学习记录。

### 4.20 2026-10-29：P14–P15 学习进度更新与场景考核

- 用户真实请求：已学习 P14、P15，主要内容是资源清单编写；希望通过实际工作场景或面试问题检验掌握，因命令不熟悉希望有适量提示。
- 资料核对：读取 bilibili-obsidian-notes 技能和 VIDEO_WORKFLOW.md，复用既有精读笔记与经校验字幕缓存／来源元数据。P14 CID `500001651184251`，P15 CID `500001651187296`；原链接与读取限制见 [精读笔记](video-notes/P014-P017-预习精读.md)。本轮未重新下载视频或查看新画面，不声称完整听看视频。
- 考核为助手根据课程范围编制的模拟场景，并非用户真实故障或视频原题。按已确认的 v1.22.2／containerd 环境，结合官方对象说明、kubectl 参考和 v1.22 Pod 生命周期说明校对；本轮不连接服务器、不创建资源。
- 第 1 题：同事拟给 Pod 写 `apiVersion: v1.29` 并通过 `status.phase: Running` 保证启动，分别解释 API 版本及 spec/status。
- 第 2 题：在假设已存在的独立 Namespace `k8s-lab-manifest-20261029` 中编写 `lab-web` Pod；标签 `app: web`、`env: study`，容器 web 使用 `nginx:1.22`，helper 使用 `busybox:1.36` 执行 `/bin/sh -c 'sleep 3600'`；给出 YAML、提交命令并解释 created 的边界。镜像仅用于模拟，不声称当前网络可拉取。
- 第 3 题：指定 Namespace 按 `app=web` 查询 Pod 并显示 IP／Node；判断 `kubectl get nodes -n ...` 是否只查该 Namespace 的节点。
- 第 4 题：分别查 containers 字段说明与实际 Pod 详情／事件；读取 web 日志；进入 helper 的 `/bin/sh`，要求定位 Namespace、Pod 和容器。
- 第 5 题：假设同 Pod 两个 Nginx 都监听 TCP `0.0.0.0:80`，模拟 READY 1/2、CrashLoopBackOff 及 bind 地址占用日志；解释 READY、冲突原因，并判断只改 containerPort 能否解决及实际修复方向。
- 第 6 题：无控制器管理的普通 Pod，restartPolicy=Always；分别判断 sleep 正常结束与直接删除 Pod 后的行为，关联此前 RS 补建实验。
- 教学安排：允许查帮助，先书写作答，可分批先答 1–3；每题附适量提示，末尾模板逐项覆盖小问、不预填答案。状态为已布置／未作答，不把观看完成记为掌握。用户实际学习时长未知，不生成正式记录。

### 4.21 2026-10-29：P14–P15 首轮六题提交与逐题反馈

- 用户提交全部六题答案；实际终端证据为在 master 上执行未带 `-n` 的 `kubectl describe pod lab-web` 返回 `Error from server (NotFound): pods "lab-web" not found`。用户认为与没有可拉取镜像有关，但没有提供创建回显、目标 Namespace 查询或镜像拉取事件，因此该归因未获支持。
- 第 1 题：将 apiVersion 理解成定义在 Deployment 中的 Pod 运行版本，概念错误；第 2 题 YAML 中实际写对了 `v1`。已解释 Pod 使用核心组 v1，Deployment 使用 apps/v1，接口组／版本用于解释 API 对象结构，与 Kubernetes 软件版本、容器镜像标签分开。微服务只是课程类比，API 分组不等于每组独立部署微服务。spec/status 的期望／实际方向正确，但适用于所描述的对象，不专属于 Deployment；status 记录观测状态，填写 Running 不能启动进程。
- 第 2 题：按消息所呈现的 YAML 内容，名称、Namespace、标签、双容器列表和 command 数组均符合要求；create -f 与同值 -n 正确，-n 在此重复但不冲突。用户正确解释 created 只证明对象创建成功，容器运行还需调度与 kubelet／运行时落实；补充经 API Server 持久化到 etcd。不把作答命令视为真实执行或创建成功，消息里的转义字符不据此认定为实际文件错误。
- 第 3 题：`kubectl get pod -n k8s-lab-manifest-20261029 -l app=web -o wide` 正确；Node 不隶属 Namespace 的结论正确。精确补充 Node 与 Namespace 对象本身是集群作用域，Pod 是命名空间作用域。
- 第 4 题：explain 查询资源字段格式，不依赖某个 Pod 实例或镜像已启动，但需访问 API 说明；describe 查看实际对象。未给 -n 时使用当前 context 的 Namespace，未配置时才是 default。NotFound 仅说明该请求范围中未找到对象，不能推定镜像故障；拉取失败通常保留 Pod 对象，可查看 ErrImagePull／ImagePullBackOff 与事件。给出只读定位命令 `kubectl get pods -A --field-selector metadata.name=lab-web`，预期查到同名 Pod 及 Namespace 或空列表，实际输出待提供。
- 第 4 题容器操作：用户将 web/helper 容器名放到 Pod 参数位置；正确形式为 `kubectl logs lab-web -n k8s-lab-manifest-20261029 -c web` 与 `kubectl exec -it lab-web -n k8s-lab-manifest-20261029 -c helper -- /bin/sh`。当前对象是否存在仍未知，不承诺运行成功。
- 第 5 题：将 READY 解释为运行／期望运行不够准确，已纠正为 1 个应用容器就绪／共配置 2 个应用容器；运行不保证就绪。共享网络造成本例同地址 TCP 80 冲突的原因正确。用户明确猜测仅改 containerPort 不能解决、但不知原因，未提供修复方案；已解释声明不会改变 Nginx 的真实监听，可将第二个 Nginx 配置改为 listen 8080，并相应更新声明；或按应用设计拆为独立 Pod。本轮为解释，未实际修改配置。
- 第 6 题：Always 下正常退出仍重启、无控制器普通 Pod 删除后不补建，两个结论正确。需要修正“此前额外配置了 RS”：此前由 Deployment 控制器自动创建／管理 RS，再由 RS 控制器维护 Pod 数量。restartPolicy 是 kubelet 对现有 Pod 内容器退出的处理规则，不是独立运行的 Pod 重建控制器。
- 官方依据：[API 组与版本](https://kubernetes.io/docs/reference/using-api/)、[explain](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_explain/)、[logs](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_logs/)、[exec](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_exec/)、[v1.22 生命周期](https://raw.githubusercontent.com/kubernetes/website/release-1.22/content/en/docs/concepts/workloads/pods/pod-lifecycle.md)、[v1.22.2 ContainerPort 定义](https://raw.githubusercontent.com/kubernetes/api/v0.22.2/core/v1/types.go)、[Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)。基础语义按已确认 v1.22.2 环境解释。
- 下一轮只复盘三题：①仅将 nginx:1.22 改为 nginx:1.23 是否需要改 Pod apiVersion，解释原因；②假设 Namespace 为 training、Pod 为 api-demo、容器为 worker，写查看该容器日志的命令；③两个应用进程都运行但只有一个就绪时的 READY，以及应用仍监听 80 而 containerPort 写 8080 时实际端口。附一一对应空白模板；均待作答。
- 状态：本轮已有书面回答与一次 NotFound 查询证据；纠正内容尚未复述验证。学习时长未知，继续暂存。助手未连接服务器或修改集群，未将用户猜测记成真实镜像故障。

### 4.22 2026-10-29：Deployment 端口声明、RS 创建与维护范围

- 用户真实问题：选中“containerPort 不会修改 Nginx listen”和“Deployment 控制器自动创建 RS”两段，要求详细解释 Deployment YAML 中端口声明与真实容器端口的关系；确认能否通过 Deployment 创建 RS、RS 如何创建、如何维护 Pod 数量及数量之外的能力。
- 端口说明：准确字段路径是 `spec.template.spec.containers[].ports[].containerPort`。该信息随 Deployment 的 Pod 模板进入 RS／Pod；它声明端口，不代替应用配置或启动参数设置监听，不等同 Docker 的 `-p`。真实监听由应用进程根据配置、参数或其支持的环境变量建立。示例假设 Nginx 监听 80，声明改 8080 不会使其改听 8080；省略声明也不自动关闭真实端口，能否访问另受地址、网络与策略影响。
- 声明用途与补充：端口可命名，例如 http→80；Service 的数字 targetPort 直接选择 Pod 目标端口，命名 targetPort 按 Pod 的端口名解析；Service port 是客户端入口端口。用 Service port 8080、targetPort http 与 Pod http:80 演示入口与后端端口不同。若仅把声明 http 改为 8080 而应用仍听 80，依赖此命名的 Service 将指向错误端口。Service 是助手为解释关联补充，不计作用户已学完整 Service 章节。
- 变更边界：正常未暂停的 Deployment 更新 Pod 模板中的 containerPort 会触发发布，通常对应新的 RS／替换 Pod；即使新容器重建，应用仍按未改变的 listen 配置监听。要改变应用端口需修改实际配置／受支持参数等，并同步声明与引用。
- 创建链路：用户提交 Deployment 对象，Deployment 控制器经 API Server 创建／管理 RS，RS 控制器经 API Server 按模板创建 Pod，Scheduler 绑定节点，kubelet／运行时落实容器；对象与状态经 API Server 持久化，控制器不直接操作 etcd。Deployment、RS 是资源对象，执行协调的是控制器。可以直接编写 kind: ReplicaSet 清单，但已有 Deployment 时通常由它管理 RS。
- 副本数：replicas=3 表示 3 个 Pod；若模板有两个应用容器，每个 Pod 都有这两个容器。选择器与模板标签确定匹配范围，ownerReferences 记录归属；RS 不靠名称前缀识别归属。正常稳定场景下缺少则按模板补建，多出则缩减；仅改 replicas 不改变 Pod 模板，不因此触发新的发布。Pending／不就绪 Pod 可能已计入副本，不能把目标 3 推定为 3 个健康实例；滚动更新／终止期间实际数量可能暂时不同。
- 网络关联：普通 Pod 各有网络环境，多个副本可在各自 Pod IP 上监听 80；同一 Pod 的两个容器则共享端口空间，若争用同地址同协议端口会冲突。此处不讨论 hostNetwork／hostPort。
- 数量之外的分工：RS 保存用于新建 Pod 的模板并报告状态，不逐项把现存 Pod 改回模板、不提供滚动升级；Deployment 维护模板版本、协调新旧 RS 的滚动更新、扩缩容及保留历史供回滚，默认不因失败自动回滚。kubelet 依据 restartPolicy／探针重启容器和判定就绪，Scheduler 负责选节点，Service 提供访问入口与流量分配，HPA 需另配才会按指标调整 replicas。副本重建不复制原容器内存或临时文件，也不自动修正错误应用配置。
- 来源：已核对 [v1.22.2 API 类型](https://raw.githubusercontent.com/kubernetes/api/v0.22.2/core/v1/types.go)、[Nginx listen](https://nginx.org/en/docs/http/ngx_http_core_module.html#listen)、[v1.22 Deployment](https://raw.githubusercontent.com/kubernetes/website/release-1.22/content/en/docs/concepts/workloads/controllers/deployment.md)、[ReplicaSet](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)、[v1.22 Service](https://raw.githubusercontent.com/kubernetes/website/release-1.22/content/en/docs/concepts/services-networking/service.md) 与 [Pod 生命周期](https://raw.githubusercontent.com/kubernetes/website/release-1.22/content/en/docs/concepts/workloads/pods/pod-lifecycle.md)。
- 状态：本轮为概念解答及示意 YAML／关系图，无新实验、服务器操作或新考题；尚未验证理解，原 3 个复盘问题保持待答。实际学习时长未知，继续暂存。

### 4.23 2026-10-30：三个针对性复盘提交与反馈

- 用户实际作答：①仅更新镜像标签不需修改 apiVersion，认为其指 Pod 所属 API 分组、与镜像版本无关；②`kubectl logs api-demo -n training -c worker`；③两个进程运行但只有一个就绪时 READY 为 1/2，声明 containerPort 8080 不会改变 Nginx 按配置监听 80。
- 第 1 题：不需要修改的结论和接口／镜像区分方向正确。精确补充 apiVersion 标识 API 组及版本，核心组省略组名，Pod 的 v1 是核心组 v1 版本；Deployment 的 apps/v1 中 apps 为组、v1 为版本。镜像写在具体容器的 image 字段，并非必须通过 Deployment：独立 Pod 路径为 spec.containers[].image，Deployment 模板路径为 spec.template.spec.containers[].image。字段拼写为 apiVersion。
- 第 2 题：命令完全正确，Namespace／Pod／容器三层定位的书面迁移验证通过。没有实际执行输出，不记为已验证日志获取成功；exec 不因 logs 正确而自动记为通过。
- 第 3 题：READY 1/2 判断和 Running 不保证 Ready 的解释正确；提醒分母是配置的应用容器总数。真实端口 80 以及应用自己建立监听的原因解释正确，containerPort 与 Nginx listen 区别取得复述证据。本例没有真实监听检查，不扩展为完整网络或 Service 验证。
- 反馈安排：不重做已答的三题；新增最后两个短题核实此前未验证点。第 1 题 a 查询 pod.spec.containers 字段说明，b 假设 training/api-demo 存在，查询其详情与事件；第 2 题 a Deployment replicas=2 且每个 Pod 两个应用容器，在稳定运行时分别有多少 Pod／应用容器，b 删除其中一个 Pod 后负责补建的控制器及理由。均为书面模拟，无需运行命令，附逐项空白模板。
- 来源：复用本会话已核对的 v1.22 基础行为和官方命令说明；再次核对 [API 组与版本](https://kubernetes.io/docs/reference/using-api/#api-groups) 及 [镜像说明](https://kubernetes.io/docs/concepts/containers/images/)。没有读取新视频或连接服务器。
- 状态：核心结论正确且有书面证据；apiVersion 的组加版本精确措辞为本轮补充，字段查询与 RS 补建机制仍待作答。实际学习时长未知，跨日期不自动计时或归档，保留此前全部来源与状态。

### 4.24 2026-10-30：字段查询与副本数量补题反馈

- 用户实际作答：查询字段写 `kubectl explain spec.containers`，查询实例写 `kubectl describe pod api-demo -n training`；对于 replicas=2 且模板中两个应用容器，回答 1 个 Pod／2 个容器，附“在 deployment 中目前只看到一个 pod”；补建回答 RS，依据 Deployment 配置 replicas:2。
- 第 1 题：选 explain 的方向正确，缺少资源类型前缀，准确命令为 `kubectl explain pod.spec.containers`，先定位 Pod 资源再沿字段路径查说明。describe 命令完全正确，取得指定 Namespace 查询实际对象的书面证据；未提供运行输出。
- 第 2 题数量：原题明确稳定运行、无发布更新，答案应为 2 个 Pod、4 个应用容器。一份 spec.template 是每个 Pod 的模板，replicas=2 决定生成两份 Pod 实例，每个都有两个应用容器。用两个 Pod 各含 web/helper 的示意说明；不把模板条目数作为实际 Pod 个数。
- 对“目前只看到一个 Pod”的处理：可能指清单中的一份模板，也可能指真实查询，但用户未提供命令／输出，不能判断实际数量或认定集群异常；明确原题为假定稳定场景，实际问题需按输出核实。
- 第 2 题补建：RS 方向正确，准确执行主体为 ReplicaSet 控制器。Deployment 的 replicas 是上层目标，稳定无更新场景下由 Deployment 控制器将对应数量设置到 RS.spec.replicas；RS 控制器直接比较这个目标与其管理的 Pod 数量，发现缺少后按 RS 模板补建。控制器经 API Server 创建对象。
- 官方依据：[explain 语法](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_explain/)、[RS 的模板与副本数](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)，沿用已核对 v1.22.2 基础语义，无集群变更。
- 后续两个微复盘：①写查询 Deployment.spec.replicas 字段说明的命令；②仍是一份包含两个应用容器的模板，仅将 replicas 改为 3，稳定运行时的 Pod／应用容器总数，并解释一份模板为何可以创建多份 Pod。末尾附完整空白模板；不要求实操。
- 状态：describe 书面验证通过；explain 完整路径、模板／实例数量区分及 RS 直接依据为已纠正待复述。本轮未收到新的实际输出，学习时长未知，继续暂存，不连接或修改集群。

### 4.25 2026-10-30：explain 完整路径与模板／副本数量复盘通过

- 用户真实答案：`kubectl explain deployment.spec.replicas`；一份双容器模板、replicas=3 时有 3 个 Pod、6 个应用容器；解释 spec.template 定义 Pod 模板，在 RS 控制器按副本要求维护下可以创建多个 Pod。
- 评价：两题均正确。explain 已明确资源类型和字段路径，并迁移到 Deployment；模板份数与实例数量已正确区分，应用容器总数计算正确，明确提到执行维护的是 RS 控制器。此处记录为书面验证通过。
- 解释重点：spec.template 定义每个 Pod 的结构，replicas 定义期望 Pod 数量，RS 控制器按模板创建／维护实例；不把“使用副本”解释为另一个独立执行组件。无需重做这两题或新增考题。
- 边界：没有新的命令实际输出、运行状态、服务器连接或集群变更。完整 Deployment／RS 通信机制、exec、NotFound 归因及 Service 关联等此前未验证项不自动视为已掌握。
- 状态：本轮已布置题目均已有作答，没有待答题。学习时长仍未知，用户未表达结束，不形成正式记录、不归档；前日及本日历史作答与修正链保留。

### 4.26 2026-10-30：按用户要求更新学习进展总览

- 用户真实请求：将当前学习进展、可以拓展的知识、掌握情况等更新到文档。
- 汇总来源：本项目 2026-10-28 至 2026-10-30 的暂存、当前进度、P13 问答和 P14–P17 真实作答记录。保留原日期和原问题，不把本次整理日期改成全部知识的实际学习日期。
- 当前进度：P1–P12 按用户确认记为已学，用户已报告学习 P14、P15；P13 精确观看终点仍未单独确认；P16 及后续章节没有新的用户观看报告。助手已准备 P14–P25，不计作用户进度。
- 已验证证据：四轮基础实验及清理有用户亲手操作输出；截至本日，explain 完整路径、模板与副本／应用容器数量、logs／describe 定位、Running 与 Ready 区别、containerPort 与真实监听等已有正确书面回答。不把这些最新通过项恢复成历史的“待答”。
- 边界与卡点：完整组件协同、Pod 完整定义、探针判定机制、exec、NotFound 归因、默认查询范围、Service 端口关系等仍按各自证据保留；镜像故障和“只看到一个 Pod”均未获实际定位证据。书面正确、指导下亲手完成、脱离提示独立完成三者分别记录。
- 文档变更：重整 [PROGRESS.md](PROGRESS.md) 的概览与掌握清单，新增分优先级拓展方向、资料入口和后续验证目标，并整理下次起点；同步 [项目计划](../../PLAN.md) 的当前学习位置与各阶段实际完成范围。既有课程来源、实验历史、问答、维护资料继续保留。
- 后续方向：优先巩固对象与控制器／API Server 协同及按证据定位问题；随后随课程衔接 Pod 生命周期与探针、Service、更新回滚和声明式管理，配置与资源调度再按需要展开。这些是规划，没有新增考题或待执行命令。
- 状态：本次只更新学习文档，没有连接服务器、读取新视频或宣称完成新实验。实际学习时长仍未知，未推算时长，也未将暂存标成已归档；未来整理正式记录时继续保留原始来源和纠正链。

### 4.27 2026-11-02：P16–P18 学习报告与 Pod 生命周期场景考核

- 用户真实请求：已学习 P16、P17、P18，内容主要是 Pod 生命周期；很多地方尚不理解实际工作与面试会用到哪些点，希望通过出题、自己解释来验证掌握情况。
- 课程来源：复用已验证 AI 字幕与精读笔记。[P16：Pod的生命周期1](https://www.bilibili.com/video/BV1PbeueyE8V/?p=16)，CID `500001651190464`，27:28；[P17：Pod的生命周期2](https://www.bilibili.com/video/BV1PbeueyE8V/?p=17)，CID `500001651192877`，23:10；[P18：Pod的生命周期3](https://www.bilibili.com/video/BV1PbeueyE8V/?p=18)，CID `500001651195252`，27:25。各标题前缀为“第四章.k8s资源清单-”。
- 读取限制：本轮读取既有精读笔记、分 P/CID 索引并抽查缓存字幕，未重新下载、完整播放或听写课程，未查看新关键帧。详见 [视频流程](VIDEO_WORKFLOW.md)、[P14–P17 精读](video-notes/P014-P017-预习精读.md)、[P18–P21 精读](video-notes/P018-P021-预习精读.md)。
- 课程定位：P16 03:23–11:08 普通 init、11:08–21:23 钩子、21:24–27:27 就绪与存活；P17 00:00–04:48 startup、05:01–16:24 init/DNS 等待、16:24–23:03 退出码；P18 00:27–06:58 探测方式与用途、07:03–14:49 Service/就绪与参数。
- 助手核对：以最近确认的 v1.22.2 为基线，查阅 [v1.22 生命周期](https://raw.githubusercontent.com/kubernetes/website/release-1.22/content/en/docs/concepts/workloads/pods/pod-lifecycle.md)、[v1.22 探针](https://raw.githubusercontent.com/kubernetes/website/release-1.22/content/en/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes.md)、[普通 init](https://kubernetes.io/docs/concepts/workloads/pods/init-containers/)、[容器钩子](https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks/) 和 [v1.22 Service](https://raw.githubusercontent.com/kubernetes/website/release-1.22/content/en/docs/concepts/services-networking/service.md)。后续按官方行为判题，不沿用课程中 init 失败必全体重跑、没有 liveness 就不管进程退出等不准确表述。
- 六道题目（全部为假设场景，不是真实运行结果）：
  1. 普通 init 按 init-config、init-db 顺序，1 个 app，restartPolicy=Always；第一个成功，第二个 exit 1。a）app 能否启动；b）通常重试哪个 init、第一个是否必重跑；c）改为 Never 时第二个失败的结果。排除节点／sandbox 重建。
  2. a）应用启动必需配置写到 postStart 是否可靠，应放哪里；b）单应用容器正常删除，宽限期 30 秒、preStop 用 20 秒，收到 SIGTERM 后是否还有完整 30 秒，超时如何处理。忽略额外调度耗时。
  3. 应用需约 90 秒启动，liveness 在启动完成前反复终止它。a）三类探针如何分别处理慢启动、临时不能服务、进程活着但卡死；b）谁执行探针，startup 成功前另外两种是否检查，成功是否保证 Ready。
  4. a）init 中 nslookup mydb 成功能否证明数据库可登录查询，还需什么证据；b）TCP 8080 连通但业务接口持续 500，TCP 探针会怎样，如何改进检查内容。
  5. 同 Namespace 的普通 Service selector=app:web；A 标签 app=web,version=v1 且 Ready；B 标签 app=web 且 NotReady；C 标签 app=api 且 Ready。a）稳定后哪些接该 Service 新流量；b）仅 A 的 readiness 连续失败达阈值、主进程与 liveness 正常时，会否因此重启、后端如何变化、恢复后能否重新接流量。publishNotReadyAddresses=false，网络与端口正常，不讨论既有长连接。
  6. k8s-lab-lifecycle/api-demo 的应用容器 api，restartPolicy=Always，无 liveness；主进程反复 exit 1，显示 CrashLoopBackOff。a）为何还能重启、退避是否永久停止；b）写查看事件/退出原因、上一次实例日志的命令及希望取得的证据；c）用什么字段区分同 Pod 容器重启与 Pod 对象被替换。命令只书面作答；若执行应在配好 kubeconfig 的 master 上，题目对象未创建。
- 作答与状态：题末附覆盖全部小问的空白模板，允许先答 1–3 题或填写不确定／不会。只新增用户学习报告，尚无本轮答案或实验输出，六题均待答；不计为已掌握或答错。后续逐题解释工作用途、面试表达和待实验验证项。没有连接服务器或修改集群，学习时长未知，不正式归档。

### 4.28 2026-11-02：生命周期六题提交、逐题反馈与三题复盘

- 来源：用户在本会话提交 4.27 全部六题及各小问，部分明确写不确定；下表区分原答案、助手解释和验证状态。不确定不伪装成已验证，也不将本次讲解计为用户已掌握。

| 原题 | 用户实际作答与疑问 | 助手反馈与工作联系 | 当前状态 |
| --- | --- | --- | --- |
| 1a–c 普通 init | a：全部 init 按顺序成功后 app 才能启动；b：认为有上下游依赖，失败后 init-config 到 init-db 整条链重跑；c：不确定策略范围，猜 Never 只管 app、init 一直重试 | a 正确；本题通常只重试失败的 init-db，已成功的 init-config 不必重跑。Kubernetes 不分析业务依赖后决定从头执行。普通 init 受 Pod 重启策略影响，Never 下失败使 Pod Failed，app 不启动；Always 下成功的普通 init 不反复运行。排查应定位当前失败 init 的日志、状态和条件 | 顺序阻塞书面通过；重试范围和 Never 已纠正待复述 |
| 2a–b 钩子 | a：不可靠，无钩子先完成的保证，建议 init，但不确定工作实践；b：退出时间不确定 | a 核心正确。现成非敏感配置可挂载 ConfigMap；启动前动态生成可用 init 并经共享卷交给 app，不能假定文件系统自动共享；也可在同容器入口脚本先准备成功再 exec 应用。preStop 与收到 SIGTERM 后的退出共享宽限期，本题约剩 10 秒，到期仍未退出被强制结束；通常由运行时发送 SIGKILL。正常单容器例子不展开特殊延期 | postStart 无先后保证及 init 方向书面通过；配置交接和宽限期已讲解未验证 |
| 3a–b 探针 | 三种用途分别答 startup、readiness、liveness；执行组件首答 kubelet，解释时误写 kubenet，并提出节点分摊工作与低延迟；不确定 startup 成功前是否执行另外两种；认为 startup 成功不保证 Ready | 用途、kubelet、startup 不保证 Ready 的核心判断正确；统一拼写为 kubelet，不能写成 kubenet。startup 成功前 liveness/readiness 不执行，成功后放行；不是固定等够时间自动成功，需检查通过且失败容忍时间覆盖慢启动。readiness 改就绪和接流量资格，liveness 达阈值后终止目标容器，再依 restartPolicy 处理。上述分工由配置定义，不是 kubelet推断故障是否能靠重启解决 | 核心用途和组件书面通过；门控、阈值和动作边界已讲解待复述 |
| 4a–b 检查深度 | a：解析证明 mydb DNS 映射，建议简单 SELECT 或 mysql ping 验证；b：TCP 结果与改进不确定 | DNS 与业务可用边界及 SELECT 思路正确。若指 mysqladmin ping，它仅检测服务存活，Access denied 也可退出 0，不能证明应用账户能查询。TCP 连接可建立则本题 TCP 检查成功，不检查 HTTP 500；可用有实际意义的 HTTP 健康端点／exec 校验，分别设计就绪与存活条件。不要把外部数据库短暂异常无差别用于 liveness 重启所有应用 | DNS 与查询验证思路通过；ping 限制、TCP 与 HTTP 边界已讲解未验证 |
| 5a–b Service | A 可以，B 不 Ready，C 标签不匹配；认为 A 不重启，因为 liveness 通过，可能依赖延迟重启无用；不知道后端变化与恢复后是否接流量 | A/B/C 静态判断正确，额外 version 标签不影响匹配。A 不因 readiness 失败重启的结论正确，但根本原因是 readiness 不直接触发重启，不是系统推断重启无益。状态同步后 A 不再是就绪后端，B/C 仍不合格，所以本题可用后端为 0；Pod 与 Service 对象仍存在。持续探测达到恢复条件、Pod Ready 后，A 可重新接新流量，不需重建；不保证所有连接当刻中断或固定 HTTP 错误码 | 静态选择与不重启结论通过；准确因果和动态恢复已讲解待复述 |
| 6a–c 重启排障 | a：退出由 Always 触发恢复，CrashLoopBackOff 为间隔延长；b-1：`kubectl get pod api-demo -n k8s-lab-lifecycle -o wide`、`kubectl describe pod api -n k8s-lab-lifecycle`；b-2：`kubectl logs pod api-demo -n k8s-lab-lifecycle -c api --previous --timestamps`，想查上一次终止实例日志；c：字段不确定 | a 核心正确，是主进程退出，非永久停试；v1.22 默认退避有上限。get wide 正确但不包含完整事件/退出原因；describe 的对象应为 Pod api-demo，api 是容器名。logs 参数应为 POD 或 TYPE/NAME，删除独立的 pod 参数或用 pod/api-demo；--previous/--timestamps 意图正确。退出码主要查 Last State/Reason/Exit Code，不保证日志内打印；日志用于关联应用错误。以 metadata.uid 区分 Pod 身份，同 UID 下结合 api 的 containerID 变化及 restartCount 判断容器重启；新 UID 是新 Pod，同名也可能不同对象 | 重启/退避与 previous 概念通过；命令定位、语法与身份字段已纠正待验证 |

- 正确命令示例（只讲解，未执行）：在配好 kubeconfig 的 master 上，`kubectl describe pod api-demo -n k8s-lab-lifecycle` 查看容器 State/Last State、Reason、Exit Code、Restart Count 及 Events；`kubectl logs api-demo -n k8s-lab-lifecycle -c api --previous --timestamps` 获取尚可用的上一次实例日志；`kubectl get pod api-demo -n k8s-lab-lifecycle -o yaml` 查看 metadata.uid 与 status.containerStatuses 中 api 的 containerID/restartCount。题目对象未确认存在，不伪造输出。
- 官方核对：沿用 4.27 的 init、钩子和 v1.22 生命周期／探针来源，新增 [kubectl logs 参数](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_logs/)、[ConfigMap 文件挂载](https://kubernetes.io/docs/concepts/configuration/configmap/)、[MySQL mysqladmin ping 的边界](https://dev.mysql.com/doc/refman/8.4/en/mysqladmin.html)。本轮为作答反馈与助手补充，不冒充新的课程原话或视频实验。
- 针对性复盘（R1–R3，均待答；末尾附空白模板）：R1：普通 init-a 成功、init-b exit 1；a）Always 下重试谁、app 能否启动；b）Never 下结果。R2：a）startup 未成功时另外两类是否探测；b）启动后 readiness 失败、liveness 正常，是否因此重启及是否继续接普通 Service 新流量；c）就绪恢复后能否重新接流量。R3：假设 Namespace=training-life、Pod=order-api-0、容器=server；a）写 describe 事件/退出状态命令；b）写上一次 server 实例日志命令；c）说出识别 Pod 是否被替换的关键字段。命令只书面作答，不要求实操。
- 后续边界：退出宽限期、TCP 检查、配置共享及 MySQL ping 等本轮补充仍标已讲解未验证，不因未纳入三题复盘而自动通过。保留既往命令正确证据，同时记录本轮新场景迁移错误。无集群连接或新实验，学习时长未知，未正式归档。

### 4.29 2026-11-04：确认阅读反馈，接续 R1–R3 书面复盘

- 用户报告：“已经阅读完成上轮反馈，请继续”。确认阅读的是上轮反馈，不据此将纠正内容标为掌握，也不推进至 P19。
- 本轮接续 4.28 已布置的三题，未新增考核范围：R1 为 init-a 已成功、init-b exit 1 时，Always 下的重试对象、init-a 是否重跑与 app 能否启动，以及 Never 下是否重试和 Pod／app 的结果；排除节点与 sandbox 重建。R2 为 startup 未成功时另外两类探针是否执行，以及 startup 成功后 readiness 失败达阈值、liveness 正常时的重启与普通 Service 新流量变化、就绪恢复后是否需要重建。R3 沿用 Namespace=training-life、Pod=order-api-0、容器=server，书写查看事件／退出状态、上一实例日志的命令，并指出区分 Pod 替换的关键字段。
- 题目均为假设场景；R2 假设单应用容器、无额外 readinessGate、Service 标签与网络端口正常、publishNotReadyAddresses=false，不讨论已有长连接；R3 假设容器已有重启且上一实例日志仍可用。题末提供与全部小问对应的空白模板，允许回答不确定／不会；Mac 仅书面作答，不要求执行或实际输出。
- 核对来源：复用项目笔记，并重新查阅 [v1.22 探针文档](https://raw.githubusercontent.com/kubernetes/website/release-1.22/content/en/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes.md)、[v1.22 Pod 生命周期](https://raw.githubusercontent.com/kubernetes/website/release-1.22/content/en/docs/concepts/workloads/pods/pod-lifecycle.md)、[普通 init](https://kubernetes.io/docs/concepts/workloads/pods/init-containers/) 和 [kubectl logs 参数](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_logs/)。没有重新下载视频、读取新字幕或查看新关键帧。
- 当前状态：R1–R3 尚无本轮作答，既有正确证据与未验证项均保留；无集群连接、实验或新掌握证据。实际学习时长未知，继续暂存，不形成正式记录。

### 4.30 2026-11-04：R1–R3 完整作答与两个收尾点

- 来源：用户先发送未完成的 R3，随后补发完整 R1–R3；本轮以最新完整版本为准。原三题均已作答，不再记为待答；不因先前消息的空白或截断扣除后续补全的正确证据。

| 小问 | 用户实际回答 | 核对与反馈 | 当前状态 |
| --- | --- | --- | --- |
| R1a | init-a 不重跑，只重跑 init-b；app 不能启动，因为 init 尚未按顺序全部运行完 | 本题排除节点／sandbox 重建，通常只重试失败的 init-b，app 仍被阻塞。规范表述为“所有普通 init 按顺序成功结束”，仅仅运行过不够 | 重试范围与 app 阻塞书面通过 |
| R1b | Never 不重试，重启策略同样作用于 init；认为 Pod 和 app 未运行 | 不重试及策略作用范围正确；app 未启动正确。Pod 已有初始化执行过程，最终 phase 为 Failed，不能只称“Pod 未运行”或理解为一直等待；Pod 对象与 app 进程需区分 | 不重试与 app 结果通过；Failed 状态已纠正待 C1 确认 |
| R2a | startup 成功前另外两类不执行 | 在已配置 startup 的本题中正确 | startup 门控书面通过 |
| R2b | readiness 失败不直接触发重启；连续失败后 Pod 未就绪、不接流量，流量变为 0 | 本题达到失败阈值后，该 Pod 不再接收普通 Service 新流量，核心与因果正确。“0”需限定为该 Pod 的这条接流量路径；未提供其他后端情况，不能推断整个 Service 无流量，也不表示 Pod IP 被封锁或已有连接立即断开 | 核心书面通过；流量范围已补充，Service 总体无后端未获证据 |
| R2c | 不需要重建，Pod 标记 Ready 即可 | 就绪检查满足恢复条件、Pod Ready 后，随状态同步重新获得接收新流量资格；不需重建的判断正确 | 书面通过；无真实访问实验 |
| R3a | kubectl describe pod order-api-0 -n training-life | Pod 名、Namespace 和语法正确；目标为 Events 与对应容器 State／Last State、Reason、Exit Code | 新名称迁移书面通过，未执行 |
| R3b | kubectl logs order-api-0 -n training-life -c server --previous --timestamps | 以最新完整提交为准，容器选择、上一实例与时间戳参数均正确 | 新名称迁移书面通过，未执行 |
| R3c | 想用上述 describe 与 logs 检查 UID 变化，认为 UID 改变即 Pod 被重新创建 | 比较 Pod UID 的身份原则正确；标准 kubectl describe pod 输出不打印 metadata.uid，logs 是应用日志，不能据两者保证读取对象 UID。应使用 get pod -o yaml／json，或 JSONPath 读取 metadata.uid，再与此前同一 Namespace／名称的 UID 记录比较；只有当前 UID 不能凭空判定历史变化 | 身份原则通过；读取 UID 的命令已纠正待 C2 确认 |

- 命令补充（仅书面说明，未执行）：`kubectl get pod order-api-0 -n training-life -o yaml` 可查看 `metadata.uid`；也可使用 `kubectl get pod order-api-0 -n training-life -o jsonpath='{.metadata.uid}'` 直接输出该字段。Pod 身份变化与同 Pod 的容器重启分别取证，不将 restartCount 单独当作 Pod 替换依据。
- 核对来源：重新查阅 [官方普通 init](https://kubernetes.io/docs/concepts/workloads/pods/init-containers/)、[v1.22 探针文档](https://raw.githubusercontent.com/kubernetes/website/release-1.22/content/en/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes.md)、[kubectl v0.22.2 describePod 实现](https://raw.githubusercontent.com/kubernetes/kubectl/v0.22.2/pkg/describe/describe.go)、[kubectl logs](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_logs/)、[对象名称与 UID](https://kubernetes.io/docs/concepts/overview/working-with-objects/names/) 及 [JSONPath](https://kubernetes.io/docs/reference/kubectl/jsonpath/)。以现有 v1.22.2 的普通 init 与基础探针为范围，没有引入新版原生 sidecar。
- 两个收尾小问（C1–C2，均待答）：C1 复述本题 Never 下普通 init 失败后的 Pod phase 与 app 是否启动；C2 写出读取 training-life/order-api-0 的 Pod UID 的命令，并说明需要与什么记录比较。题末附对应空白模板，仅书面作答，不要求实际输出。
- 课程位置仍为 P18；无集群连接、真实命令执行或新增实验。退出宽限期、TCP／HTTP 检查边界、配置交接等未被本轮覆盖的内容不自动通过。实际学习时长未知，继续暂存，不正式归档。

### 4.31 2026-11-04：C1–C2 书面通过与 Mac GitHub 认证诊断

- 用户实际作答：C1 的 Pod phase 为 `Failed`，app 未启动；C2 为 `kubectl get pod order-api-0 -n training-life -o jsonpath='{.metadata.uid}'`，与此前保存的 UID 比较以判断对象是否更换。
- 核对结论：C1–C2 均书面通过。Never 下 Pod 最终状态、读取 metadata.uid 的命令及前后证据比较已补齐；R1–R3 和收尾题均已有完整回答，没有待答考题。不据此认定实际查询过题目对象，未新增真实输出，也不把其余未覆盖知识点自动标为掌握。
- 用户另外询问：Mac 缺少 GitHub 登录凭据是怎么回事。仅诊断该仓库命令行 Git 的认证链路，不读取或打印 Token、私钥或密码。
- 本机证据：Git 为 Apple Git 2.50.1，origin 为指定仓库的 HTTPS 地址；Git 已配置 `osxkeychain` 凭据助手；当前终端找不到 `gh` 与 `brew`，常见 Homebrew 路径也未检测到 brew。提交姓名和邮箱已有配置，但它们是提交署名，不是 GitHub 登录认证。
- 推送验证：对该仓库执行非交互 `git push --dry-run`，退出码为 128，报 `fatal: could not read Username for 'https://github.com': terminal prompts disabled`；本次未写入远端。这证明当前 Git 未取得可用推送身份，不能据此推断其他应用是否已经登录 GitHub。
- 原因与处理：公开仓库可匿名下载／拉取，推送需要有写权限的认证。同步脚本明确设置 GIT_TERMINAL_PROMPT=0、GCM_INTERACTIVE=never，避免自动同步等待输入；当前没有可用凭据时会直接失败。建议安装 GitHub CLI 后，由用户本人完成浏览器授权，再配置 Git 使用该认证并执行同步 push；具体命令见 [Mac 配置说明](../MAC_SETUP.md) 2.1。本轮未安装工具或更改 Git／钥匙串认证配置。
- 来源与范围：沿用本轮已核对的普通 init、UID 与 JSONPath 官方资料；认证说明另核对 [GitHub 凭据缓存](https://docs.github.com/en/get-started/git-basics/caching-your-github-credentials-in-git)、[Git 用户名与署名](https://docs.github.com/en/get-started/git-basics/setting-your-username-in-git)、[gh auth login](https://cli.github.com/manual/gh_auth_login) 和 [gh auth setup-git](https://cli.github.com/manual/gh_auth_setup-git)。无集群连接或新视频读取。
- 下一步：课程位置仍为 P18；可继续 P19 的 readiness／liveness 对照阅读，Mac 只做阅读与书面分析。实际学习时长未知，认证诊断与同步耗时不计入学习时长，继续暂存。

### 4.32 2026-11-04：按用户要求开展 B1–B5 综合书面复习

- 用户真实请求：“进一步帮我复习测试一下之前学过的内容”。本轮覆盖已学 P1–P18 中已讨论但尚缺完整验证的内容；不推进至 P19，不重考刚通过的 init 重试／Never、startup 门控、readiness 失败恢复和 UID 读取题。
- 出题依据：同步后读取学习画像、当前进度、历史问答与项目环境，聚焦完整组件协同、NotFound 证据边界、exec、init 配置交接、TCP／HTTP 检查深度和 preStop 宽限期。此前正确书面回答与指导下实操证据保持原状态。
- 题目均为假设场景，仅书面作答；命令未执行，不要求提供真实集群输出。若以后实际执行，应在 Windows 实验环境、配好 kubeconfig 的 master 上操作，Mac 不连接集群。允许回答不确定／不会，可以先提交部分题目。

| 题号 | 场景与问题 | 当前状态 |
| --- | --- | --- |
| B1 部署完整流程 | 假设提交一个 Deployment，随后应用容器正常运行。按步骤解释对象如何保存、ReplicaSet 和 Pod 如何产生、谁选节点、谁启动容器以及谁回报状态；串起 API Server、etcd、Deployment 控制器、RS 控制器、Scheduler、kubelet、containerd，并说明对象信息如何交换 | 待答；不预填流程或认定完整掌握 |
| B2 对象定位与 exec | 已知 review/checkout-0 存在、容器 api 与 metrics 运行正常，api 中有 cat 和 /etc/app/config.yaml；当前 context 的 Namespace 为 default。a）不带 -n 执行 kubectl get pod checkout-0 返回 NotFound，能否判定镜像拉取失败？说明理由并写查询正确对象的命令。b）写在该 Pod 的 api 容器中查看 /etc/app/config.yaml 的 exec 命令 | 待答；只写命令，无实际输出 |
| B3 init 配置交接 | 普通 init-config 已在自己的 /work/config.ini 写入配置并成功退出，app 从自己的同名路径读取却报文件不存在，两个容器均未配置 volumeMounts。a）同 Pod、同路径是否意味着自动共享文件，为什么？b）提出让 app 读到 init 生成配置的改造思路，不要求完整 YAML | 待答；不将 init 已成功误当文件已交接 |
| B4 健康检查深度 | 8080 端口 TCP 握手正常，但 HTTP 业务接口持续返回 500；当前 readiness 采用该端口的 TCP 探测。a）探测会成功还是失败，为什么？b）为了识别 HTTP 服务不可用，应改用什么检查方式，并确认应用的哪些信息 | 待答；测试检查深度，不重考 readiness 失败后的动作 |
| B5 优雅退出预算 | 单应用容器正常删除，Pod 级 terminationGracePeriodSeconds=30；preStop 用 20 秒结束，应用收到 SIGTERM 后需 15 秒才能退出，忽略额外开销和特殊延期。a）收到 SIGTERM 后约剩多少时间？b）能否按应用需要的时间正常完成退出，超时如何处理 | 待答；不要求真实删除资源 |

- 官方核对：查阅 [组件职责](https://kubernetes.io/docs/concepts/overview/components/)、[kubectl exec](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_exec/)、[同 Pod 通过共享卷交接文件](https://kubernetes.io/docs/tasks/access-application-cluster/communicate-containers-same-pod-shared-volume/)、[v1.22 Pod 生命周期与终止](https://raw.githubusercontent.com/kubernetes/website/release-1.22/content/en/docs/concepts/workloads/pods/pod-lifecycle.md) 和 [v1.22 探针](https://raw.githubusercontent.com/kubernetes/website/release-1.22/content/en/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes.md)。按现有 v1.22.2 普通容器、普通 init 和基础探针判题，不引入新版 sidecar 或探针级终止配置。
- 题末提供与 B1、B2a–b、B3a–b、B4a–b、B5a–b 一一对应的空白模板，B2a 分别留判断／理由和查询命令，B2b 留 exec 命令；其余保留我的回答，不预填标准答案。
- 本轮只新增复习安排与待答状态，尚无新答案，不评分或增加掌握程度。没有读取新视频、连接集群、运行题目命令或新增实践证据；实际学习时长仍未知，继续暂存，不正式归档。

### 4.33 2026-11-04：B1、B2 部分提交与逐项反馈

- 用户本轮实际填写 B1 和 B2a–b；B3–B5 的模板留空，继续按未提交处理，不计作答错或擅自归类为不会。没有提供执行输出，本轮均为书面证据。

| 小问 | 用户实际回答 | 核对与反馈 | 当前状态 |
| --- | --- | --- | --- |
| B1 部署流程 | kubectl 提交 Deployment 到 API Server，由 etcd 保存；认为 Deployment 控制器使用 RS 维护 Pod；Scheduler 根据配置与 Node 情况调度；kubelet 使用运行时“运行具体的 containerd”并向 master 上报 Pod 状态 | 提交／保存、先调度再运行、kubelet 与运行时及上报状态的主线正确。需明确 Deployment 控制器创建／管理 RS，RS 控制器创建／维护 Pod，两者经 API Server 读写对象；Scheduler 关注未绑定节点的 Pod，读取 Pod spec 的要求及 Node 条件，将 Pod 绑定到 Node。containerd 本身就是已运行的容器运行时，kubelet 经 CRI 请求它创建／启动应用容器；Pod 状态上报的具体入口是 API Server。原文“调度到具体的 pod”按本题规范为 Node，不将疑似笔误放大为整题错误 | 部分书面正确；三处职责与对象关系已补正，尚未获修正后的完整复述 |
| B2a NotFound | 不能判定镜像失败，因为没指定 Namespace，本题查询 default，找不到 review 的 Pod；写出 kubectl get pod checkout-0 -n review | 本题 context 已设 default，判断与命令正确。一般规则是不带 -n 使用当前 context 的 Namespace，未设置时才用 default，不能概括所有环境一律查询 default；NotFound 不等于对象已存在但拉取镜像失败 | 本题书面通过；不推定真实 lab-web 的历史故障已验证 |
| B2b exec | kubectl exec -it checkout-0 -n review -c api -- /bin/bash；进入后再 cat /etc/app/config.yaml | Pod、Namespace、容器和 -- 参数均正确。若 api 镜像含 /bin/bash，先进入再 cat 的方案可行；本题只保证 cat 与文件存在，不能保证 Bash 可用。可直接使用 kubectl exec checkout-0 -n review -c api -- cat /etc/app/config.yaml，减少对 shell 的依赖；-it 用于交互会话，本题直接输出文件不需要它 | exec 定位与基本语法书面通过；Bash 方案注明条件，直接 cat 为助手补充，未获新复述或执行证据 |
| B3–B5 | 模板空白，未提交答案 | 保留 4.32 的场景、问题和空白作答模板，按用户后续回答逐项反馈；不提前给标准答案或新增考题 | 待答 |

- 官方核对：复核 [组件职责](https://kubernetes.io/docs/concepts/overview/components/)、[Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)、[ReplicaSet](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)、[节点与控制平面通信](https://kubernetes.io/docs/concepts/architecture/control-plane-node-communication/)、[Namespace 请求范围](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/) 与 [kubectl exec](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_exec/)。本轮仅涉及现有 v1.22.2 已有的基础职责和命令，不引入新版特性。
- 命令位置与用途：上述为书面示例，若以后在 Windows 配好 kubeconfig 的 master 执行，get 用于确认 review/checkout-0 对象，exec 用于取得 api 容器内指定文件内容；本轮未执行、没有输出，不证明真实对象或文件存在。
- 后续先接收原题 B3–B5，必要时再确认 B1 的修正及 B2b 的直接 exec 写法，不重复考已通过的 B2a。仍在 P18，无新观看位置、集群连接或实践证据；实际学习时长未知，继续暂存。

### 4.34 2026-11-04：B3–B5 提交与正常退出／强制结束答疑

- 用户已补交 B3a–b、B4a–b 和 B5a–b；至此原 B1–B5 均已有回答，不再列作未答。下表保留正确部分、原有误解和助手新解释，不将讲解直接计为掌握。

| 小问 | 用户实际回答 | 核对与反馈 | 当前状态 |
| --- | --- | --- | --- |
| B3a 文件共享 | 认为不一定自动共享，原因是文件安全问题，需要额外配置 | 不自动共享的方向正确，但直接根因是两个容器默认有各自的根文件系统；同一个 Pod、相同路径名不会自动将文件合并，不能只归结为安全策略拒绝访问 | 方向部分正确；文件系统边界已补正待 F1 |
| B3b 配置交接 | 提到 Volume 挂载、容器外修改配置，以及 ConfigMap 可在运行前提供配置 | 共享卷方向正确，需明确让 init 与 app 挂载同一个卷，如 emptyDir：init 写入后，app 从对应挂载路径读取。ConfigMap 可以向 app 注入预先已有配置；本题由 init 运行时生成的文件不会自动变成 ConfigMap 数据，可用共享卷交接。若 init 需要处理 ConfigMap 模板，可从只读配置源读取，再向共享可写卷输出最终文件，不要求本轮完整实现 | 共享卷与配置来源已有部分正确认识；同卷挂载和生成文件交接已补充待 F1 |
| B4a TCP 与 HTTP 状态码 | 认为 TCP 探测正常，只检查连接成功／失败；随后说有 HTTP 500 返回所以 TCP 成功、返回 200 | 本题建连正常，因此 TCP 探测成功；但该探测不发 HTTP 请求，也不读取或返回 HTTP 200。业务接口返回 500 与 TCP 建连成功可同时发生，TCP 成功不能转换为 HTTP 成功 | TCP 检查连接的主线正确；HTTP 状态码混用已纠正待 F2 |
| B4b 检查方式和用途 | 提出 HTTP 探测、liveness；想核对 HTTP 返回码和 Pod 存活／就绪状态 | HTTP 检查方向及检查返回码正确。HTTP／TCP 是检查方式，readiness／liveness 是用途；本题可将 readiness 改为 HTTP 检查，无需因此改成 liveness。应核对实际监听端口、HTTP／HTTPS、健康路径及其成功／失败含义；Pod 就绪状态不能代替这些输入信息。普通 HTTP 探测中 200–399 成功，500 失败。是否触发重启应另按 liveness 的明确判据设计，不能只凭业务接口 500 一概决定 | 部分书面正确；方式／用途及判定标准已补正待 F2 |
| B5a 剩余时间 | 10s | 本题 30 秒总预算减去 preStop 的 20 秒，收到 SIGTERM 后约剩 10 秒，正确 | 书面通过 |
| B5b 退出结果 | 不能完成 15 秒退出，超时会被强制结束；追加询问“正常结束是怎么结束的，异常又是怎么结束的？” | 本题 15 秒需求超过约 10 秒剩余预算，超时强制结束的结论正确。终止机制的新问题见下方独立问答，不把已正确的时间计算恢复为未答 | 结论书面通过；信号与应用收尾机制已讲解未验证 |

- 用户实际问题：正常结束具体如何发生，异常／强制结束又如何发生？
- 解答（按本题单应用容器、SIGTERM、排除特殊延期）：终止预算从开始终止时计时，先执行 preStop；约第 20 秒完成钩子后，kubelet 请求容器运行时向容器主进程发送 SIGTERM。应用若实现终止信号处理，可停止接收新工作、完成进行中的请求、刷新缓冲／关闭连接，然后主动退出；SIGTERM 本身不保证应用已实现优雅收尾。如果进程在预算内退出，不需要再强杀。约第 30 秒预算耗尽时仍有进程存活，则运行时发送 SIGKILL，进程无法捕获、忽略或阻塞它，也无法依靠自己的退出处理器继续收尾。这里解释的是删除 Pod 时的优雅退出与超时强制结束；程序崩溃等属于其他退出原因，不把所有异常都称为同一种 SIGKILL 场景。
- 官方核对：查阅 [卷与各容器文件系统视图](https://kubernetes.io/docs/concepts/storage/volumes/#how-volumes-work)、[同 Pod 共享卷示例](https://kubernetes.io/docs/tasks/access-application-cluster/communicate-containers-same-pod-shared-volume/)、[ConfigMap 配置注入](https://kubernetes.io/docs/concepts/configuration/configmap/)、[v1.22 探针](https://raw.githubusercontent.com/kubernetes/website/release-1.22/content/en/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes.md)、[v1.22 Pod 终止流程](https://raw.githubusercontent.com/kubernetes/website/release-1.22/content/en/docs/concepts/workloads/pods/pod-lifecycle.md)、[preStop 与宽限期](https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks/) 和 [Linux signal(7)](https://man7.org/linux/man-pages/man7/signal.7.html)。只讲现有 v1.22.2 支持的普通 init、共享卷、基础 HTTP／TCP 探测和题设终止流程，不引入新版停止信号字段。
- 两个短复盘（F1–F2，均待答）：F1 假设同一个 emptyDir 在 init 挂载 /work、在 app 挂载 /etc/app，init 写 /work/config.ini；询问 app 读取哪个路径，以及为什么挂载路径不同仍能共享。F2 假设配置 readinessProbe.httpGet，端点本次返回 503；分别回答探针用途、检查方式、本次成功／失败，并说明 TCP 探测成功是否意味着得到 HTTP 200。题末附与全部小问对应的空白模板，仅书面作答。
- 本轮 B5 已通过，不追加同类计算题；原 B1 角色细节、B2b 直接 exec 写法仍是已补充未验证，后续按需要巩固，不把全套题重考一次。无集群连接、新视频读取、题目命令执行或实践输出；课程仍为 P18，实际学习时长未知，继续暂存。

### 4.35 2026-11-04：F1–F2 提交，同卷原理与探针区分通过

- 用户已填写 F1a–b、F2a–b；两题均已提交，不继续列整题为待答。本轮只保留 F1a 完整文件路径的小项补填，不新增题目。

| 小问 | 用户实际回答 | 核对与反馈 | 当前状态 |
| --- | --- | --- | --- |
| F1a app 文件路径 | /etc/app | 这是 app 的卷挂载目录；init 写入的文件相对卷根为 config.ini，因此 app 应读取完整路径 /etc/app/config.ini。目录定位方向正确，尚缺文件名 | 完整路径已纠正，原 F1a 小项待补填 |
| F1b 不同路径为何共享 | 使用 emptyDir 挂载，让 app 和 init 都挂载这个卷 | 明确说到两个容器挂载同一个卷，原理正确；各自 mountPath 是该卷在各容器文件系统内的入口，路径名称不同不妨碍访问卷内同一文件 | 同卷共享原理书面通过；无实际卷挂载实验 |
| F2a 用途、方式、结果 | readiness 检测是否 Ready；用 HTTP 检查 web/api 返回码；503 表示服务器侧服务不可用 | 用途和检查方式正确区分，503 不可用的含义正确。规范到本题应明确为“本次 HTTP 探测失败”；readiness 配置在容器上，检查结果参与就绪判断，不将一次失败等同于已确定整 Pod 状态变化，也不要求重考已验证的流量机制 | 核心理解书面通过；单次失败的标准表述由助手补充，未要求另题复述 |
| F2b TCP 是否意味着 HTTP 200 | 否，TCP 只检查连接成功／失败，HTTP 状态码需要 HTTP 探测 | 正确；此前将 TCP 成功说成返回 HTTP 200 的混用已有修正证据 | 书面通过，不再列作当前待答 |

- 官方核对：复核 [同 Pod 共享卷与不同挂载路径示例](https://kubernetes.io/docs/tasks/access-application-cluster/communicate-containers-same-pod-shared-volume/) 和 [v1.22 HTTP／TCP 探针](https://raw.githubusercontent.com/kubernetes/website/release-1.22/content/en/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes.md)，仍按现有 v1.22.2 的基础行为解释。
- 本轮反馈仅保留原 F1a 的完整文件路径补填，题末附单项空白模板；不重复布置已通过的 F1b、F2 或 B5。B1 完整职责复述、B2b 直接 exec 写法、SIGTERM／SIGKILL 与应用收尾等既有边界保留，未因这次小项通过而自动认定掌握。
- 没有连接集群、执行命令、挂载卷或提供真实探测结果，课程仍为 P18；实际学习时长未知，继续暂存，不正式归档。

### 4.36 2026-11-04：F1a 完整路径补填通过，短复盘收尾

- 来源：用户此前要求完整题目背景，助手重新说明同一 Pod、同一个 emptyDir、init 挂载 /work、app 挂载 /etc/app，以及 init 写入 config.ini 的假设。用户本轮将 `/etc/app` 与 `/config.ini` 分段填写，已给出正确的挂载目录和文件名。
- 核对结论：规范连写为 `/etc/app/config.ini`，不在路径中间保留排版空格；F1a 书面通过。不将 Markdown 分段排版误判为新的容器机制错误，也不要求再重复填写同一答案。
- 当前状态：F1 同卷原理与文件路径、F2 用途／检查方式与 TCP 不等于 HTTP 200 均有书面通过证据，本轮短复盘收尾，没有待答考题。此前 B1 的完整角色复述、B2b 的工具依赖、ConfigMap 与动态配置来源、应用信号收尾等仍按原有边界保留，不据此自动通过。
- 下一步可继续 P19 的 readiness／liveness 对照阅读，用户尚未报告已学 P19，课程位置仍为 P18。Mac 只阅读与书面分析，无集群连接、挂载、命令执行或实践输出；实际学习时长未知，继续暂存，不正式归档。

### 4.37 2026-11-05：P19–P21 观看报告与 Q1–Q5 场景考核

- 用户真实请求：“已看完 P19、P20、P21，请帮我检查学习成果”。按用户报告更新观看位置至 P21，不把观看完成写成已掌握或已执行课程实验。
- 读取来源：复用 [P18–P21 精读笔记](video-notes/P018-P021-预习精读.md) 与 [分 P／CID 索引](video-notes/P014-P025-预习索引.md)，核对以下课程来源；未重新下载、播放视频、抽取新字幕或查看新关键帧。课程演示 v1.29，判题沿用最近确认的实验基线 v1.22.2。

| 分 P | 已核对标题／CID | 本轮考核对应范围 |
| --- | --- | --- |
| P19 | 第四章.k8s资源清单-Pod的生命周期4；500001651198150 | 05:43–09:27 readiness 持续检查；17:01–24:59 liveness、重启与容器可写层 |
| P20 | 第四章.k8s资源清单-Pod的生命周期5；500001651201097 | 00:33–05:38 startup 参数与启动预算；09:49–17:31 钩子；21:16–30:24 综合故障定位 |
| P21 | 第四章.k8s资源清单-Pod如何被调度运行1；500001651203545 | 00:24–03:45 镜像与资源存储、调度／节点执行职责及 Scheduler 故障边界 |

- 出题原则：在既有探针用途、readiness 失败／恢复、TCP／HTTP 区分、共享卷路径和退出预算证据上推进，测试连续计数、配置审阅、容器重启后的不同存储、钩子失败与调度故障；不将原已通过题重新列为未答。Q5 接续此前尚缺完整验证的组件职责，不据已讲解自动认定掌握。
- 全部为假设场景，仅 Mac 书面作答；未创建题目对象、未执行故障注入、命令或集群连接。允许先答 Q1–Q2，或标记不确定／不会；没有本轮答案时不评分。

| 题号 | 场景与问题 | 状态 |
| --- | --- | --- |
| Q1 readiness 连续计数 | 单应用容器原已 Ready，startup 已完成，无额外就绪条件；readiness 的 failureThreshold=3、successThreshold=2。实际检查结果按序号为 1失败、2成功、3失败、4失败、5失败、6成功、7成功。忽略状态传播延迟。a）第几次后按阈值变为未就绪，说明计数理由；b）第几次后恢复就绪，说明理由 | 待答 |
| Q2 startup 配置审阅 | Pod 的 restartPolicy=Always；应用容器 startupProbe 的 httpGet 为 /startup、8080，periodSeconds=10、failureThreshold=30、successThreshold=3，其余必要配置正常。a）指出不合法字段及修正值；b）修正后估算连续失败容忍窗口，并说明启动检查始终不通过、达到失败阈值后的处理。不要求精确秒表时刻 | 待答 |
| Q3 重启身份与文件 | 镜像原有 /app/index.html，仅在容器可写层将它改名；另在挂载的 emptyDir 中写入 /data/cache.txt。随后 liveness 失败达阈值，Always；Pod 未删除、节点未故障。后续观测为 Pod UID 未变、containerID 改变、restartCount 加 1。a）判断 Pod 对象／容器实例哪个变化；b）新实例中原 /app/index.html 是否恢复、/data/cache.txt 是否还在，分别解释 | 待答 |
| Q4 postStart 失败排查 | 普通 init 均已成功，镜像与应用命令正常，应用容器的 HTTP postStart 调用外部回调服务；事件出现 FailedPostStartHook、目标连接被拒绝，restartPolicy=Always。a）失败属于哪个机制，是否可能导致该容器被终止并按策略重启；b）下一步优先核对哪些回调配置、服务或连接证据 | 待答 |
| Q5 Scheduler 故障与职责 | 仅默认 Scheduler 停止，API Server、etcd、节点 kubelet 和 containerd 正常；已有应用 Pod 正在运行，新普通 Pod 未手工指定 nodeName，也没有其他调度器接管。a）分别说明已有 Pod 与新 Pod 受影响的环节；b）恢复后新 Pod 绑定 node1，说明 kubelet、containerd、镜像仓库和 etcd 的分工 | 待答 |

- Q2 配置为故意含错误的审阅片段，不是可直接部署的示例；不能因课程口头说法不同就把非法字段当作正确行为。问答反馈时再解释依据，不在空白模板预填答案。
- 官方核对：已读取 [v1.22 探针说明](https://raw.githubusercontent.com/kubernetes/website/release-1.22/content/en/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes.md) 与 [v1.22.2 连续计数实现](https://raw.githubusercontent.com/kubernetes/kubernetes/v1.22.2/pkg/kubelet/prober/worker.go)，并核对 [官方钩子说明](https://v1-32.docs.kubernetes.io/docs/concepts/containers/container-lifecycle-hooks/)、[卷与容器重启](https://kubernetes.io/docs/concepts/storage/volumes/)、[Scheduler 职责](https://kubernetes.io/docs/concepts/scheduling-eviction/kube-scheduler/)。旧版运行时代码的直接抓取未成功，本轮依据已有课程核对记录及官方普通 postStart 行为出题，不声称已重新读取该旧版源码；不引入新版 sidecar、停止信号或卷权限特性。
- 题末提供 Q1–Q5、每题 a／b 一一对应的空白模板；所有命令与状态只作书面场景，不预填实际输出。实际学习时长未知，不以三段视频时长推算，本轮先暂存、不正式归档。

### 4.38 2026-11-10：Q1–Q3 书面作答与反馈

- 来源：用户在本项目继续提交 Q1–Q3 答案，并明确要求核对 Q3 的容器可写层理解；Q4–Q5 本次未提交。未连接集群或执行实验，实际学习时长未知。
- Q1a／b：用户分别答第 5 次后未就绪、第 7 次后恢复就绪，并正确以第 3–5 次连续失败、第 6–7 次连续成功解释。**书面通过**。题设忽略状态传播延迟，未据此推断真实 Service 流量。
- Q2a：用户误判 `failureThreshold=30` 不合法，修正值不确定。反馈：v1.22 的 `startupProbe.successThreshold` 必须为 1，题中 3 不合法；`failureThreshold=30` 合法。**本小问待复盘**。
- Q2b：用户答“将 Pod 标记为未就绪状态，notready”。反馈：`30 × 10` 约为 300 秒连续失败容忍窗口；startup 始终不通过并达到阈值时，kubelet 终止该容器，`restartPolicy=Always` 下重新启动。未就绪是启动检查未通过期间的状态表现，不能代替阈值后的处理。**本小问待复盘**。
- Q3a：用户依据 Pod UID 未变、containerID 改变、restartCount 加 1 判断 Pod 对象未变、容器实例重建。**书面通过**。
- Q3b：用户答镜像中的 `/app/index.html` 恢复，因新容器有新的可写层；`/data/cache.txt` 保留。**结论与可写层机制书面通过**。补正：文件保留的关键是 `emptyDir` 卷归属于仍存在于同一节点的 Pod，容器重启不会清除该卷；不是因为它仅仅挂在“另外的目录”。Pod 被移除后 emptyDir 数据不保留，未在真实集群验证。
- 官方依据：[v1.22 探针说明](https://raw.githubusercontent.com/kubernetes/website/release-1.22/content/en/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes.md)明确 startup 的 `successThreshold` 必须为 1，并以 `failureThreshold=30`、`periodSeconds=10` 给出约 300 秒和失败后重启示例；[v1.22 卷说明](https://raw.githubusercontent.com/kubernetes/website/release-1.22/content/en/docs/concepts/storage/volumes.md)说明容器重启后的文件与卷生命周期、emptyDir 的 Pod 作用域。
- 下次起点：先请用户用自己的话修正 Q2a／b；Q4–Q5 保持待答，可在其后继续。Q1 与 Q3 已通过的部分不重复布置。保留书面与实操的证据边界，未知学习时长继续暂存。

### 4.39 2026-11-10：Q2a／b 复盘通过

- 用户 Q2a 答：startup 探针的 `successThreshold` 不合法，应改为 1；一次成功即可判定应用启动检查通过。**书面通过**。补充边界：此处表示应用通过 startup 检查，不等于 Pod 已通过 readiness 并可接收流量。
- 用户 Q2b 答：`periodSeconds=10`、`failureThreshold=30`，估算约 `30 × 10 = 300` 秒；若持续失败达到阈值，容器被终止并重新启动。**书面通过**。题设 `restartPolicy=Always`，时间为近似窗口，不要求推断精确触发时刻。
- 依据：[v1.22 探针说明](https://raw.githubusercontent.com/kubernetes/website/release-1.22/content/en/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes.md)中 startup 的参数约束、300 秒示例及失败后按重启策略处理。没有本轮集群命令或实际输出，实际学习时长未知，保持暂存。
- 下次起点：Q1–Q3 均已书面收尾；按用户节奏接收尚未提交的 Q4 postStart 故障与 Q5 Scheduler 分工答案，不重复考已通过部分。

### 4.40 2026-11-19：Q4 首答反馈，postStart 失败与连接拒绝排查

- 接续来源：本会话恢复学习时已成功执行同步 pull，核对最新记录为 P21、Q1–Q3 已通过、Q4–Q5 待答；没有沿用本聊天早期 P18／R1–R3 待答的过期状态。本轮普通题目续答，不是第 10 节章末评估，不建立等级或整体百分比。
- 原题背景：Kubernetes v1.22.2，普通 init 均已成功、应用镜像与主命令正常；应用容器 HTTP postStart 请求外部回调服务，事件为 FailedPostStartHook 和 connection refused，Pod restartPolicy=Always。全部为教学假设，没有真实集群日志或操作。
- 用户首答：Q4a 将问题归为“容器生命周期管理机制”，识别方向正确；随后答“不会”终止并重启，理由是 Always 应只针对容器自身的重启，而钩子失败并非容器本身出错。Q4b 第一、第二步均答“不知道”，其他检查留空。保留帮助前答案，不能把后续提示后正确计为首次独立正确。
- 助手纠正：HTTP postStart 请求失败，使生命周期钩子失败；kubelet 会触发终止对应应用容器，即使主进程本身正常；容器终止后按 Always 再启动。钩子定义启动阶段必须成功的动作，restartPolicy 决定终止后是否恢复，两者职责相接，不能把 Always 限定为只处理应用自行崩溃。正常情况下这是同一 Pod 内的容器恢复；原有身份判断通过证据不重考。
- 助手解释排查：先核对实际生效的 lifecycle.postStart.httpGet 的 host／port／scheme／path 与事件中的目标；再在回调服务器核对进程、实际监听端口、监听地址及启动日志，进程存在不等于目标端口在监听；再从 Pod 所在节点验证同一地址和端口的访问及 HTTP 响应，因为本题 HTTP 钩子由 kubelet 发起。连接被拒绝优先考虑错端口、无监听、仅本机监听或主动拒绝等，不能仅凭该短语确定唯一原因。连接阶段失败时优先核对地址／端口／监听，不把它当作已建立 HTTP 连接后的 404／500；路径仍需核对，但不是本题首要归因。
- 原理与工作联系：可类比应用已启动但规定的启动步骤失败，管理器仍结束本次启动；Kubernetes 不判断根因是否“在应用内部”才执行钩子失败处理。持续错误会使新容器的 postStart 再次失败，因此需要修正回调链路，而非仅反复手动重启。
- 官方依据：[生命周期钩子失败与执行主体](https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks/)、[v1.22 容器重启策略](https://raw.githubusercontent.com/kubernetes/website/release-1.22/content/en/docs/concepts/workloads/pods/pod-lifecycle.md)、[Linux connect 的 ECONNREFUSED](https://man7.org/linux/man-pages/man2/connect.2.html)。本轮未抓取视频或声称实测；教程与基线中本题基础钩子行为一致，不引入新版特性。
- Q4a／b 针对性复盘（讲解后，待答）：保留原版本、init／镜像／主命令正常、HTTP postStart 和 Always 前提，补充明确的假设证据：钩子请求 http://192.0.2.40:8080/notify，出现 FailedPostStartHook / connection refused；回调服务实际监听 0.0.0.0:9090，8080 无监听；从 Pod 所在节点请求 http://192.0.2.40:9090/notify 返回 200。a）用自己的话串起钩子失败、容器终止、Always 的处理；b）指出哪个配置与监听不一致、如何修正，并说出如何确认修复有效。地址及结果全为新补充的教学假设，不要求用户实际访问，题末附覆盖两小问的空白模板。
- 状态：Q4 机制归类正确，失败后处理及排查已解释未验证；Q5 仍待答，Q1–Q3 保持已通过。没有布置或执行真实集群操作，无新增技能等级；学习时长未知，不正式归档，按规则同步学习 Markdown。

### 4.41 2026-11-19：Q4 因果链与端口修正通过，补充验收证据

- 用户真实回答：Q4a 为“当钩子失败以后，kubelet 会让容器终止，此时触发重启策略”；Q4b 引用回调服务监听 9090、8080 无监听的题设证据，提出把钩子请求端口改成 9090。验证部分表示不确定，建议再用钩子请求相关地址并检查回调服务器结果。
- 评价：结合原题 Always 前提，Q4a 因果链正确，属于讲解后书面复盘通过；Q4b 定位与修正正确。引用的 diff 只是题设摘录，不当作实际修改。验证思路方向正确，但尚未区分手动请求与真实钩子执行，也未说明容器恢复证据；不再重考已通过的因果链和端口选择。
- 助手补充：postStart 随容器创建触发，不是定时探针或手动调用钩子的接口。修正配置需让后续启动的容器实际使用；从 Pod 所在节点手动请求目标返回 200，只证明该次手动访问成功。验收需结合新容器启动时间、可区分来源的回调日志与响应、该次启动后的新 FailedPostStartHook 事件、容器运行和重启趋势。历史失败事件仍存在不代表修复失败；同一 Pod 的 restartCount 看是否继续增长，不要求历史计数清零。
- 证据边界：回调日志要区分手动测试与钩子请求；无新失败、容器持续运行、重启数稳定共同支持恢复，不承诺未来不会失败或推定整个业务已 Ready。依据 [官方钩子触发与排障说明](https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks/)，本轮无新视频读取或真实集群检查。
- 仅续问 Q4b（验收证据，待答）：完整假设为 v1.22.2、普通 init 成功、镜像和主命令正常、HTTP postStart、restartPolicy=Always；原请求 http://192.0.2.40:8080/notify，接收端仅监听 9090。现假设修正配置已生效，后续容器按该配置启动；从 Pod 所在节点手动请求 http://192.0.2.40:9090/notify 返回 200，但尚未检查该次钩子执行与容器恢复。问能否仅凭手动 200 确认修复完成，以及还需哪些证据；只书面作答，附对应空白模板。
- 后续：补齐 Q4b 验收证据后接续 Q5；保留首答、帮助和修正链，不冒充首次独立正确，不新增等级。无实操，学习时长未知，保存同步，不正式归档。

### 4.42 2026-11-19：Q4b 验收复盘通过，接续 Q5

- 用户真实回答：仅手动请求 9090 返回 200 不能确认修复，因为即使未修正钩子里的错误端口，直接请求正确地址也可能成功；只能证明该次访问成功，不能保证钩子执行正常。提出继续查看回调服务器日志、Pod 事件和后续容器启动状态。
- 评价：正确区分手动验证与实际配置／执行，三类证据选择正确，Q4b 验收思路在讲解后书面通过。结合 4.41 的因果链与端口修正，Q4 全题书面收尾，不重复考。用户写“在 pod 上请求”及“pod 节点”，按原题规范为 Pod 所在 Node；HTTP 钩子由 kubelet 发起，容器内请求不能自动替代节点侧验证。
- 助手补充验收标准：回调日志应关联本次容器启动并区分真实钩子与手动测试，确认该次回调成功；观察修正后没有新增 FailedPostStartHook；容器持续运行、restartCount 不再增长。旧失败事件或非零重启计数可以保留。用户已选对证据来源，上述具体判读为反馈补充，不冒充用户逐条独立说出，也不推定实际修复或业务已就绪。
- Q5 接续背景：沿用 4.37 的 v1.22.2 书面假设，仅默认 Scheduler 停止，API Server、etcd、节点 kubelet 与 containerd 正常；已有应用 Pod 正在运行，新建普通 Pod 未手工指定 nodeName，也无其他调度器接管。为聚焦职责，补充假设节点资源充足、镜像与应用正常，无其他故障。a）分别解释已有 Pod 与新 Pod 的情况及阻塞环节；b）Scheduler 恢复并将新 Pod 绑定 node1 后，说明 kubelet、containerd、镜像仓库、etcd 的分工，区分镜像内容与资源状态。题末提供完整对应模板，Q5 尚未作答，无实操要求。
- 官方依据：[容器生命周期钩子](https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks/)、[调度器职责](https://kubernetes.io/docs/concepts/scheduling-eviction/kube-scheduler/)、[集群组件](https://kubernetes.io/docs/concepts/architecture/)。采用 v1.22.2 与课程 v1.29 共通的基础行为，不引入新版特性。
- 记录边界：保留 Q4 首答错误和帮助后的纠正过程，不记作首次独立正确，不新增等级；Q1–Q3 状态不变。观看位置 P21，学习时长未知，继续暂存，不形成正式学习记录。
- 日期说明：本次作答按 11 月 19 日保留，记录整理及 Q5 续接跨入 11 月 20 日；不以跨日或消息间隔推算学习时长。

### 4.43 2026-11-22：Q5a 通过，补正 Q5b 通信入口与镜像拉取主体

- 接续与背景：本轮 pull 经暂时网络失败及重试后成功，HEAD 为 5388a63，与此前学习记录一致。沿用 v1.22.2、containerd 的书面题：仅默认 Scheduler 停止，API Server、etcd、kubelet、containerd 正常；已有 Pod 正在运行，新普通 Pod 未指定 nodeName、无其他调度器，节点资源与镜像／应用正常。恢复后新 Pod 绑定 node1。无真实集群操作。
- 用户 Q5a 首答：已有 Pod 不会停止，因为 Scheduler 只为尚未分配节点的 Pod 分配节点；新 Pod 不能完成启动，会卡在调度环节。两项正确，书面通过，不重复考；助手补充新 Pod 对象仍可由 API Server 接收创建，本题会停留 Pending，尚未进入节点执行阶段，不能把所有 Pending 一概归因于 Scheduler。
- 用户 Q5b 首答：kubelet 在 node1 上与 containerd 协作创建 Pod、监控其行为，“和 kubectl 之间进行信息交换”；containerd 是“pod 里面容器的实际运行时”，负责实际创建、运行和生命周期管理；镜像仓库存储管理镜像，“容器可以从这镜像仓库里面拉取需要的镜像”；etcd 被称为配置管理组件，保存 Pod 信息。按原意保留，未将助手补充写成用户独立说出。
- 评价：kubelet 的节点管理方向、containerd 的容器运行管理、仓库存储镜像、etcd 保存 Pod 信息均有正确证据。主要错误是 kubelet 的通信对象写成 kubectl；“容器拉取镜像”须补正执行主体。Q5b 部分正确，暂不记整题通过。etcd 的分类与持久化路径进一步规范说明，不将已有正确方向判为全错。
- 助手纠正：kubectl 是客户端，请求 API Server；本题 kubelet 通过 API Server 获取分配给本节点的 Pod 配置并上报状态，不通过 kubectl，也不直接读写 etcd。此时 Pod API 对象已存在，kubelet 负责落实节点上的运行环境和容器。etcd 是分布式键值存储，API Server 将资源对象配置和状态持久化其中；对象中可以有镜像引用字符串，但镜像层／镜像文件保存在仓库及节点缓存。
- 助手纠正：本题 containerd 是运行在 node1 上的运行时服务；kubelet 通过 CRI 请求它拉取所需镜像并创建、启动容器。实际从仓库下载镜像的是 containerd，不能把首次拉取归给尚未启动的应用容器。保留用户对生命周期管理的正确理解，不展开 runc 等非必要细节。可类比 docker CLI 与 dockerd 区分客户端和常驻服务，但 K8s 多了 API Server 等组件，不能逐一等同。
- 仅续问 Q5b（讲解后，待答）：v1.22.2、containerd；Scheduler 已恢复并把普通 Pod 绑定 node1，API Server／etcd／节点组件正常。为明确镜像拉取路径，新增假设 node1 没有所需应用镜像，仓库可达、镜像有效。1）kubelet 向谁获取 Pod 配置、向谁上报状态，kubectl 在其中是什么角色；2）由谁请求拉取、由谁实际从哪里拉取镜像。只补这两个点，提供对应空白模板，不重考 Q5a 或其他已答对的基础职责。
- 官方依据：[组件职责](https://kubernetes.io/docs/concepts/overview/components/)、[节点与控制平面通信](https://kubernetes.io/docs/concepts/architecture/control-plane-node-communication/)、[containerd CRI 架构](https://github.com/containerd/containerd/blob/main/docs/cri/architecture.md)。本项目版本来自现有集群资料，讨论 v1.22.2 与课程 v1.29 共通的基础职责；本轮未实查集群，也不引入新版 CRI API 要求。
- 状态与边界：Q1–Q4、Q5a 已书面通过；Q5b 通信与拉取主体已解释未验证。没有章末技能等级、实操证据或新观看报告；观看位置仍 P21，学习时长未知，继续暂存。同步等待和进程处理不计入学习时长。

### 4.44 2026-11-22：Q5b 拉取主线正确，继续区分客户端与节点服务

- 用户续答原意：1）kubelet 通过 API Server 访问 etcd 获取 Pod 配置状态，“上报对象也是通过 API server 上报给 kubectl”，句末角色为“监视和控制节点上的 pod”；2）kubelet 在创建 Pod 时可能需要拉镜像，会请求“pod 里面的 containerd”，由 containerd 按需从镜像仓库或其他来源拉取并创建。保留讲解后的本次表现，不覆盖 4.43 首答。
- 评价：通过 API Server 获取 Pod 信息的方向正确；kubelet 请求 containerd、由 containerd 拉取镜像的主线已在帮助后正确复述，不再整条重考。仍将 kubectl 作为状态上报终点，并明确将 containerd 放在 Pod 内，Q5b 尚未整题通过。句末“角色”指代不够明确，未擅自把它当作用户已正确界定 kubectl。
- 助手再次解释通信：本题 kubelet 从 API Server 获取分配到 node1 的 Pod 配置，向 API Server 上报 Pod 状态；持久化由 API Server 与 etcd 交互。kubectl 是用户运行的命令行客户端，通过 API Server 提交管理请求、查询或观察状态。状态的上报与用户稍后查询是两次不同交互，不能把 kubectl 写成 kubelet 的上报目标；关闭用户的 kubectl 不会停止 kubelet 的常驻管理和状态上报。此处“配置”指 Pod 配置，不把 kubelet 自身配置文件来源混入。
- 助手再次解释位置：本题 containerd 与 kubelet 同在 node1，作为节点上的运行时服务管理 Pod 中的容器；应用容器尚未启动时，它已经可以接收 kubelet 的 CRI 请求并拉取镜像。不是每个普通应用 Pod 内各放一个 containerd；本题镜像来源已明确为可访问的镜像仓库，无需扩展到其他来源或展开底层 runc。
- 讲解方式：用组件关系图把 kubectl、API Server、etcd 与 node1 内的 kubelet／containerd／应用 Pod 放在各自位置，分别标出获取配置、状态上报、状态查询、CRI 请求与拉取镜像，避免再次要求原段逐字背诵。官方核对：[节点与控制平面通信](https://kubernetes.io/docs/concepts/architecture/control-plane-node-communication/)、[containerd CRI 架构](https://github.com/containerd/containerd/blob/main/docs/cri/architecture.md)。沿用 v1.22.2 与课程 v1.29 共通基础行为，无新版本 API 要求。
- 仅续问 Q5b 两个薄弱点（讲解后，待答）：背景为 v1.22.2、containerd，普通 Pod 已绑定 node1，API Server／etcd／kubelet／containerd 正常，node1 没有所需应用镜像且仓库可访问。新增书面观察情境：用户关闭自己电脑上的全部 kubectl，稍后再查询 Pod；应用容器当前尚未启动。1）关闭 kubectl 是否影响 kubelet 管理／状态上报，并写出状态上报与稍后查询的两条路径；2）此时 containerd 位于哪里，为何应用容器没启动时仍能拉取镜像。提供两小问对应空白模板，不重考 Q5a、etcd／仓库基础职责或已正确复述的请求主体。
- 状态边界：Q1–Q4、Q5a 保留通过；Q5b 部分正确，通信关系与运行时位置已解释未验证。无真实命令输出、集群连接、新观看报告或章末技能等级；观看位置 P21，学习时长未知，继续暂存并同步。

### 4.45 2026-11-22：Q5b 上报与运行时位置通过，仅补人工查询路径

- 用户再续答：关闭 kubectl 不会影响管理和上报，因为 Pod 由各自节点上的 kubelet 管理；首句写作“不会影响 kubectl 对 pod 的管理和上报”，结合后半句按第二个 kubectl 应为 kubelet 的措辞笔误处理，不据此另判核心结论错误。给出上报路径 kubelet→API Server→etcd；给出查询路径 kubelet↔API Server↔etcd。containerd 位于节点，“不依赖于 pod 或者 kubelet”，可以在容器未启动时和镜像仓库通信。
- 评价：关闭客户端不影响 kubelet 管理、状态上报与持久化路径、containerd 节点位置及先于应用容器运行均在讲解后书面通过；保留 4.44 已正确复述的拉取主线，不重复考。唯一未补齐的是原题“用户稍后运行 kubectl 查询 Pod”的查询发起者；用户所写 kubelet 路径适合讨论节点获取配置，不能替代本轮人工查询的客户端路径。
- 助手澄清：这里的不依赖按 containerd 服务进程可以独立运行理解是正确的，不把它曲解为自动拉取所有 Pod 镜像；在本题 Kubernetes 流程中仍由 kubelet 通过 CRI 请求 containerd 拉取镜像并管理容器。无需再考 containerd 位置或服务独立性。
- 助手讲解人工查询：运行 kubectl get pods 时，由管理电脑上的 kubectl 向 API Server 发起请求，API Server 返回 Pod 数据给 kubectl，再显示给用户。etcd 由 API Server 访问，kubectl 不直接读 etcd；该查询无需临时唤起 kubelet 为 kubectl 直接返回一份状态。持续状态上报与人发起一次查询是两条交互，不把每次查询固定描述为必须绕过 API Server 缓存直接访问 etcd。
- 仅续问 Q5b 第 1 小问的查询部分（讲解后，待答）：书面背景为 Kubernetes v1.22.2，普通 Pod 已绑定 node1，API Server、etcd、节点 kubelet／containerd 正常；用户在管理电脑重新运行 kubectl get pods 查询 Pod 列表。问由哪个客户端向哪个服务端发出请求，查询结果返回给谁，用箭头写出请求与返回。未引入新故障或实际执行要求，不重考第 2 小问及第 1 小问已通过部分；题末附单项空白模板。
- 记录边界：Q1–Q4、Q5a 通过与 Q5b 帮助后正确证据保留，Q5b 整题仍待人工查询路径补齐，不新增章末等级或实操证据。观看位置 P21，学习时长未知；上轮未同步的三份学习 Markdown 保留并一并尝试同步，不覆盖无关文件。

### 4.46 2026-11-22：Q5b 人工查询路径通过，Q1–Q5 书面收尾

- 用户补答：人工查询是使用命令行 kubectl 查询 Pod 状态，因此路径为 kubectl↔API Server↔etcd。正确指出本次人工查询的发起者，并用双向箭头表达请求和返回，Q5b 剩余查询部分在讲解后书面通过。
- 反馈规范：该图可作为资源访问关系简图；请求由 kubectl 发给 API Server，查询结果经 API Server 返回 kubectl，etcd 由 API Server 访问。保留 4.45 的缓存边界，不额外要求用户背诵每次请求都直读 etcd，也不因已补齐正确路径继续机械追问。
- 本轮结论：结合 4.43–4.45，Q5a 调度故障影响及 Q5b 通信、镜像拉取、运行时位置、仓库／资源数据存储职责均已有正确书面证据，Q5 全题收尾；Q1–Q5 已全部书面完成。保留 Q2、Q4、Q5b 的首答、帮助和修正过程，不冒充首次独立正确，不新增章末技能等级，不代表实际停止过 Scheduler 或完成真实故障验收。
- 下一步仅为建议：按已核对课程索引进入 P22《第五章.k8sPod控制器-控制器1》，再顺序推进控制器专题。可联系用户已有扩容、删除受控 Pod 后补建的实操，阅读时关注期望状态、实际状态与控制循环；本轮不追加新题，不替用户宣布主题学完或自动启动第 10 节章末评估。P22 以后无用户观看报告，助手预习不计为用户学习完成。
- 保存边界：实际学习时长未知，继续暂存而非正式归档；没有集群连接或新实操。上两轮未同步的三份学习 Markdown 均为本会话授权记录，保留后与本次结果一并尝试同步；先前网络重试已耗尽，本轮一次限时 GitHub 请求恢复 200 后再恢复同步，不无限叠加失败重试。

### 4.47 2026-11-22：接续 P22 控制器入门，布置理解检查

- 用户询问当前阶段、下一步，并要求继续测试和讲解。Windows 本地同步 `status` 显示工作树干净、相对缓存远端无领先或落后；`remote_checked=false`，本轮仅依据本地学习记录，未核对 GitHub 实时状态。
- 课程观看位置仍为 P21；Q1–Q5 已书面收尾。结合已完成的 Deployment 扩为 2 副本、删除受控 Pod 后出现替代 Pod 的历史实操，讲解 P22 的期望状态、实际状态与控制循环，以及 RS 补建、Scheduler 选节点、kubelet／containerd 启动容器的职责边界。该讲解属于 P22 预习衔接，尚无用户报告观看 P22，也不等于章末评估或独立掌握。
- 布置一题假设场景的书面理解检查：Kubernetes v1.22.2，Deployment `web` 期望 3 个副本，所管 RS 曾有 3 个 Running／Ready Pod；其中一个 Pod 被删除，后续新 Pod 因节点资源不足处于 Pending。要求说明谁负责补足 Pod 对象、谁选 Node、谁在节点上启动容器，以及为何对象数恢复到 3 不等于 3 个 Ready。题末提供独立作答模板；目前待用户回答，无新实操或学习时长证据。
- 未进入集群实操，未连接服务器；历史清理后的 `k8s-lab-20261029` 不当成当前仍存在。单题布置不触发 Windows 主题收尾提交／上传。

### 4.48 2026-11-23：T1 作答，补正期望副本与就绪状态的来源

- 用户 T1a 首答：RS 创建替代 Pod；当前 3 个 Pod 对象、其中 2 个 Ready。按题设正确，书面通过。T1b 首答：Scheduler 为替代 Pod 选 Node，绑定后节点上的 kubelet 和 containerd 配合启动容器；`containd` 按 containerd 拼写笔误处理。职责判断正确，书面通过。
- 用户 T1c 首答：对象存在后还须调度、启动，正常运行后才可能 Ready；正确指出 3 个 Pod 对象不代表 3 个 Ready，核心判断通过。首句称“Deployment 会通过 API Server 向 etcd 提交当前副本的对象数，Pod 对象数由此确定”，混合了期望、副本控制结果和状态存储；不能据此认定已分清 `spec.replicas` 与实际／就绪数。末句把“正常运行”与 Ready 接近等同，也需保留 readiness 条件边界。
- 助手讲解：用户／客户端通过 API Server 提交 Deployment 的 `spec.replicas` 等期望配置；Deployment 控制器协调 RS，RS 控制器依据期望与实际创建／删除 Pod 对象；状态随各组件的观察和上报更新，API Server 管理对象并将数据持久化到 etcd。etcd 不因保存了期望值就自动决定当下实际 Pod 数。Pod Ready 还取决于容器就绪及 Pod 就绪条件；Running 本身不是 Ready 的充分条件。题设 Pending 的替代 Pod 尚未 Ready。
- 仅追问 T1c 的数据来源与状态边界，保留 T1a／b 通过结论；复盘题为假设场景，不要求实时集群输出。课程观看位置仍 P21，P22 为概念衔接；无新实操、章末等级或已确认学习时长。Windows 本轮只保存本地学习文档，不因单题触发同步。

### 4.49 2026-11-23：T1c 复盘，保留期望与实际数量的措辞边界

- 用户 T1c-1 回答：`spec.replicas: 3` 是声明式期望，不代表当前已有 3 个 Ready；这一区分正确。将字段表述成“期望有三个就绪 Pod”较接近部署目标，但字段本身表示期望的 Pod 副本数，不是 Ready 数字段。
- 用户 T1c-2 回答：2 个 Ready 是实际只有两个 Pod 满足就绪条件，正确；但把题设“当前有 3 个 Pod 对象”解释为“副本中定义的是三个 Pod 对象／期望达到的数量”，仍把当前观察值和声明的期望值混在一起。保留 T1a 先前已正确数出当前 3 个对象的证据，不因此撤销 T1a。
- 助手针对性说明：`spec.replicas` 是期望数；本题“3 个 Pod 对象”是观察时实际存在数，恰好与期望相同；“2 个 Ready”是当前满足就绪条件的数量。三者可相同，也可不同。控制器根据期望与实际的偏差调整对象数量，不能保证新对象立即 Ready。仅将 T1c 标为核心理解正确、术语精度待巩固；不把本次讲解计为用户无提示通过。
- 接续 P22 控制循环的新假设场景 T2：Deployment `web` 期望 4 个副本，观察时实际有 3 个 Pod 对象，其中 2 个 Ready、1 个 Pending；要求对应指出三个数字的含义、RS 下一步的数量动作及其为何不保证立即 4 Ready。本题为讲解后练习，待用户回答。观看位置仍 P21，无集群操作或已确认学习时长；本地继续暂存，不触发主题收尾同步。

### 4.50 2026-11-23：T2 讲解后练习通过，进入标签选择器衔接

- 用户 T2a 正确给出 `spec.replicas` 期望 4、实际 Pod 对象 3、Ready 2，已将三个数字分开；T2b 正确判断 RS 接下来再创建 1 个 Pod 对象，且创建不保证立即变成 4 个 Ready，因为新 Pod 仍需满足就绪条件。本题为紧接讲解的练习，书面通过但不计作未提示、间隔后的独立检查；不改写 T1c 首答与复盘过程。
- P22 控制循环的初步理解已有 T1、T2 书面证据，尚未收到用户观看 P22 的报告，亦未开展章末评估或新实操。下一步衔接 P23 中 RS 的 `replicas`、`selector.matchLabels`、`template.metadata.labels`：期望数针对控制器选择／管理的 Pod，不等于命名空间中所有 Pod 的行数；此处只作入门讲解，不把 P23 标为已观看。
- 布置新场景 T3（待答）：v1.22.2，同一实验命名空间里 RS `web` 的 `replicas: 3`、选择器 `app: web`、Pod 模板标签 `app: web`；目前 RS 管理的 2 个 `app: web` Pod 与另一工作负载的 1 个 `app: api` Pod 均存在且未删除，没有其他匹配 Pod。问 RS 会补几个 Pod，稳定补建后该命名空间共有几个 Pod、RS 管理几个，并解释为何 `app: api` 不计入。书面推演，无真实集群操作或输出。
- 用户实际学习时长仍未知，本轮继续本地暂存；章节／知识主题尚未收尾，不触发 Windows checkpoint 与专用会话上传。

### 4.51 2026-11-23：T3 标签选择器场景通过，衔接控制器归属

- 用户 T3a 首答：RS 补建 1 个 `web` Pod，之后命名空间共有 4 个 Pod，RS `web` 管理 3 个；T3b 首答：`app: api` 不匹配 `app: web` 选择器，因而不计入。按题设均正确，书面通过；这是紧接选择器讲解的练习，不据此赋予章末技能等级或实操能力。
- 助手补充边界：标签用于筛选可收养的 Pod，`metadata.ownerReferences` 表示控制器归属；匹配选择器但已有其他控制器 owner 的 Pod 不会被本 RS 收养，匹配且无 controller owner 的 Pod 可以被收养。该边界与用户原答案不冲突，T3 已通过部分不重考。依据 Kubernetes 官方 ReplicaSet 文档的 Pod acquisition 与 ownerReferences 说明；本题不涉及实际集群操作。
- 新书面练习 T4 待答：v1.22.2，RS `web` 选择器 `app: web`、期望 2，目前拥有 1 个匹配 Pod；同命名空间的 Pod A 标签 `app: web`、无 controller owner，Pod B 也有 `app: web` 但 controller owner 是另一个 RS。假设观察期间这些对象不被其他控制器改变。问 `web` 可收养哪一个、不能收养哪一个，以及收养后是否还需按模板另建 Pod。题末附空白模板；这是讲解后练习，不算间隔独立检查。
- 课程观看位置仍 P21；P22／P23 仅概念衔接，尚无用户观看报告、章末评估、真实集群操作或确认学习时长。Windows 继续本地保存，主题尚未收尾，不触发提交／上传。

### 4.52 2026-11-23：T4 收养判断正确，补正 RS 计数与 Ready 的边界

- 用户 T4a 首答：Pod A 标签匹配且无控制器 owner，因此可由 RS `web` 收养；按题设正确，书面通过。T4b 首答：若收养后的 Pod 已 Ready 就不需另建。回答把是否另建系于 Ready；题设期望 2、原本管理 1、收养 A 后管理 2，即使 A 尚未 Ready，单凭未就绪也不触发 RS 再建第 3 个 Pod。T4b 需纠正，保留首答。
- 助手解释：RS 以期望副本数和当前管理／匹配的 Pod 数比较并调节数量；Ready 是另一个观测指标。该题收养后可写为 DESIRED 2、CURRENT 2，若 A 未就绪则 READY 可能为 1；不因 READY 1/2 自动创建第 3 个 Pod。若受控 Pod 后来删除或脱离选择器，数量才出现相应偏差并触发调整。T4a 的归属判断不重考。
- 仅续问 T4b 讲解后复盘：Kubernetes v1.22.2，RS `web` 的 `replicas: 2`、选择器 `app: web`；原有 1 个 Ready Pod，刚收养标签匹配且无原控制器 owner 的 Pod A，A 当前 Pending。无删除、标签变化或其他匹配 Pod。问当前受控 Pod 数与 Ready 数、是否仅因 A Pending 就再建第 3 个 Pod及理由。提供独立作答模板；这是讲解后验证，不算间隔独立检查。
- 观看位置仍 P21，P22／P23 讲解不算用户看完视频；无新实操、章末等级或确认学习时长。Windows 本地暂存，主题未收尾，不触发提交／上传。

### 4.53 2026-11-23：T4b 讲解后复盘通过，转入标签变化场景

- 用户 T4b-1 正确答出收养 A 后 RS 管理 2 个 Pod、其中 Ready 1 个；T4b-2 正确答出不会仅因 A Pending 再创建第 3 个，理由为实际受控副本数已达到 `replicas: 2`。两项讲解后复盘通过；保留 4.52 的首答错误，不记作首次独立正确或章末等级。
- 助手衔接：Pod 标签若从匹配 RS 选择器改为不匹配，原 Pod 对象不因标签修改自动消失；RS 不再将其计入匹配副本并会补建符合模板标签的 Pod。真实结果仍受异步协调、其他控制器、删除与调度等影响，以下只按题设假设推演。依据 Kubernetes 官方 ReplicaSet 文档的 Isolating Pods from a ReplicaSet。
- 新书面场景 T5 待答：Kubernetes v1.22.2，RS `web` 期望 2、选择器和模板标签均为 `app: web`，原管理 A、B 两个 Ready Pod；现将 B 的标签改为 `app: api`，B 本身不删除，也没有其他控制器收养它；待 RS 完成协调并创建所需替代 Pod 后，问 RS 管理几个 Pod、命名空间有几个 Pod、B 是否仍存在及理由。假设无其他 Pod、无其他变化；书面推演，无集群操作。
- 课程观看位置仍 P21；P22／P23 仅概念衔接，不代表用户看完、独立掌握或完成章末评估。实际学习时长未知，Windows 本地暂存；主题尚未收尾，不触发提交／上传。

### 4.54 2026-11-23：用户结束当次学习并要求同步

- 用户表示今天暂时到此，并要求把学习记录推送远端。T5 尚未作答，保留为下次书面起点；不将 P22／P23 概念讲解记为用户已观看视频或完成主题评估。
- 本轮 T1–T4 的首答、讲解后复盘和 T5 题目均已保存在本地 PENDING／PROGRESS；没有新的集群实验。实际学习时长未提供，标记未知并继续保留草稿，不以消息间隔推算或生成满半小时正式记录。
- 本次属于用户明确结束／要求同步触发节点；按 Windows 规则对学习文档作本地 checkpoint，再向已注册的“GitHub 同步”专用会话交接固定提交 SHA。交接与远端收到分开报告，不把尚未取得的上传结果写成成功。

### 4.55 2026-11-23：T5 首答，区分标签变化后的中间与收敛状态

- 用户恢复学习并提交 T5。T5a 首答为“RS 管理数 1、命名空间总数 2”；这符合 B 标签刚改、不再匹配，但 RS 尚未补建时的中间观察，而原题明确要求 RS 完成协调并创建替代 Pod 后的状态，故目标时点数量尚未答对。T5b 首答正确指出 B 仍存在、其标签不匹配 RS 因而需要补建；主线书面通过，不重考 B 是否存在及补建原因。用户称“B 的标签模板”需规范为 B 当前 `metadata.labels`；模板 `spec.template.metadata.labels` 属于 RS 创建新 Pod 时所用配置。
- 助手反馈将时间点分开：最初 A、B 均匹配，RS 管理 2、命名空间总数 2；B 改为 `app: api` 而替代 Pod 尚未出现时，匹配／受控数暂为 1、命名空间总数仍为 2；随后 RS 依模板创建新 Pod C，B 按题设仍在。仅追问 T5a 补建完成后的对象名称与数量，不机械重考 T5b。该题为 v1.22.2 书面假设，无真实命令输出。
- 本轮只保存本地学习文档；课程观看位置仍 P21，P22／P23 为概念衔接，尚无章末评估或新实操。实际学习时长未知，尚未到用户结束或主题收尾触发点，不重复提交／派单。

### 4.56 2026-11-23：T5a 补建后数量复盘通过，进入模板标签审阅

- 用户 T5a 复盘答出 RS `web` 管理 A、C 两个 Pod，命名空间 A、B、C 共 3 个；与题设补建完成后的状态一致，讲解后书面通过。保留 4.55 首答对应中间状态及 T5b 先前正确证据，不冒充首次无提示正确。T5 全题书面收尾，无真实集群实验。
- 下一知识点衔接 P23／P24 的 RS 选择器与 Pod 模板：`spec.selector.matchLabels` 指出要匹配的 Pod 标签条件，`spec.template.metadata.labels` 是 RS 新建 Pod 时赋予的标签；在 `apps/v1` ReplicaSet 中，模板标签必须满足选择器，允许附加未被选择器限定的标签。若模板标签与选择器冲突，清单校验失败；此说明不代表用户已观看 P23／P24。
- 新书面审阅 T6 待答：Kubernetes v1.22.2、`apps/v1` ReplicaSet，A 的选择器 `app: web`、模板标签 `app: web, env: test`；B 的选择器 `app: web`、模板标签 `app: api, env: test`。两组均只给出相关字段，问各组是否满足 RS 的选择器／模板标签约束及原因；不要求执行 `kubectl apply` 或给实际输出。题末附空白作答模板；这是紧接讲解的理解练习，不算间隔独立检查。
- 课程观看位置仍 P21，P22–P24 为概念衔接而非观看报告；无章末评估、新实操或确认学习时长。Windows 继续本地保存，主题尚未收尾，不触发 checkpoint／派单。

### 4.57 2026-11-24：T6 选择器与模板标签审阅通过，衔接集合选择器

- 用户 T6a 判断 A 合法，因为模板的 `app: web` 匹配 `matchLabels`；正确，额外 `env: test` 不冲突。T6b 判断 B 不合法，因为模板的 `app: api` 不匹配要求的 `app: web`；正确。两小问书面通过，属紧接讲解后的练习，不计为间隔无提示检查。助手补充不合法清单会在 API 校验时拒绝，不会先创建 RS 再静默失去 Pod。
- 接续 P24 的标签选择器概念：`matchLabels` 指定键值相等；`matchExpressions` 的 `In` 要求键值属于所列候选值；同一选择器里的条件按逻辑“且”组合，`In` 的候选值之间按“或”组合。此为预习衔接，用户尚未报告观看 P22–P24。
- 新书面 T7 待答：Kubernetes v1.22.2，仅判断标签是否匹配，不推演收养或副本数。选择器要求 `app: web` 且 `env In [test, staging]`；四个 Pod 标签分别 A=`app:web, env:test`、B=`app:web, env:prod`、C=`app:api, env:test`、D=`app:web`（无 env）。问哪些匹配，以及各不匹配 Pod 的原因；全部为假设对象，无实时集群输出。
- Windows 继续本地保存；课程观看位置 P21，无章末评估、新实操或确认学习时长。知识主题尚未收尾，不触发 checkpoint／派单。

### 4.58 2026-11-24：T7 书面通过，用户报告已学到 P29，衔接 P30

- 用户 T7 首答：仅 A 匹配 `app: web` 且 `env In [test, staging]`；B 因 `env: prod` 不匹配，C 因 `app: api` 不匹配，D 缺少 `env` 键而不满足 `In`。四项判断均正确，书面通过；本题紧接讲解，不作为间隔后的独立检查，也没有实际集群输出。
- 用户明确报告课程已学到 P29，故观看位置从 P21 更新为 P29。报告本身只证明用户自述观看进度，不据此将 P22–P29 的每个知识点、滚动更新／回滚或真实操作标为已掌握。T1–T7 的已有书面证据分别保留。
- 依指定 `bilibili-obsidian-notes` skill 与 [视频流程](VIDEO_WORKFLOW.md)，使用本机已验证登录态经 B 站元数据接口核对 P26–P30 的分 P、CID、标题、时长，再用 yt-dlp 登录态提取器及 skill 的 SRT 解析器分别缓存中文 AI 字幕到忽略版本控制的 `.local/bilibili/BV1PbeueyE8V/P026/` 至 `P030/`。[P29](https://www.bilibili.com/video/BV1PbeueyE8V/?p=29) 为《第五章.k8sPod控制器-Pod控制器7》，CID `500001651217794`、23:30、546 条字幕；[P30](https://www.bilibili.com/video/BV1PbeueyE8V/?p=30) 为《第五章.k8sPod控制器-Pod控制器8》，CID `500001651219984`、24:44、547 条字幕。P29 [22:33](https://www.bilibili.com/video/BV1PbeueyE8V/?p=29&t=1353) 起收束 Deployment 更新／回滚；P30 [00:13](https://www.bilibili.com/video/BV1PbeueyE8V/?p=30&t=13) 起引出 DaemonSet，[22:47](https://www.bilibili.com/video/BV1PbeueyE8V/?p=30&t=1367) 起引出 Job。已抽查相应字幕片段；尚未完整听看视频、逐帧检查画面或复现课程 YAML，不能把 ASR 片段当作完整视频实录。
- P30 入门讲解依据课程字幕及 Kubernetes 官方 DaemonSet／污点与容忍文档：Deployment 的固定 `replicas` 只控制副本总数，不自动保证每个节点一个；DaemonSet 按符合选择、污点容忍等条件的节点维持节点级 Pod，新增符合条件的节点也会得到对应 Pod。不能无条件说所有节点都一定运行，或把历史 Flannel 3/3 快照当作当前实时状态。
- 新书面题 T8 待答：Kubernetes v1.22.2，假设 `master`、`node1`、`node2` 均 Ready 且资源足够；`master` 有 `node-role.kubernetes.io/master:NoSchedule` 污点，工作节点无该污点，目标 DaemonSet 没有匹配的容忍和额外 nodeSelector 限制。比较 Deployment `replicas: 2` 能否保证每个工作节点正好一个，以及此 DaemonSet 在哪些节点创建 Pod；若加入无污点、资源足够的 `node3`，说明 DaemonSet 如何变化。仅书面推演，不连接集群或要求实际输出。
- 实际学习时长仍未知；本轮只更新本地学习文档，P30 的讲解与题目不计作用户已观看 P30。知识主题尚未收尾，不触发 Windows checkpoint／派单。

### 4.59 2026-11-24：优先检查已观看的 Deployment 更新，暂缓 P30 入门题

- 按用户“已看到 P29，请根据目前进展继续检验和辅导”的请求，先检查 P26–P29 已观看范围中尚缺作答证据的 Deployment 滚动更新／回滚；4.58 准备的 P30 DaemonSet T8 仅为未发出的后续备选题，暂缓，不记作用户未答或考核失败。观看位置仍 P29，未收到 P30 观看报告。
- 复用本机已按 `bilibili-obsidian-notes` skill 和 VIDEO_WORKFLOW.md 获得的登录态字幕缓存，核对各分 P 的 `source.json`： [P26《Pod控制器4》](https://www.bilibili.com/video/BV1PbeueyE8V/?p=26) CID `500001651210778`、581 条字幕；[P27《Pod控制器5》](https://www.bilibili.com/video/BV1PbeueyE8V/?p=27) CID `500001651213308`、527 条；[P28《Pod控制器6》](https://www.bilibili.com/video/BV1PbeueyE8V/?p=28) CID `500001651215436`、657 条；[P29《Pod控制器7》](https://www.bilibili.com/video/BV1PbeueyE8V/?p=29) CID `500001651217794`、546 条。[P27 03:27](https://www.bilibili.com/video/BV1PbeueyE8V/?p=27&t=207) 起演示改镜像触发更新，[P28 05:28](https://www.bilibili.com/video/BV1PbeueyE8V/?p=28&t=328) 起讨论新 RS 与回滚，[P29 22:33](https://www.bilibili.com/video/BV1PbeueyE8V/?p=29&t=1353) 总结 Deployment 支持滚动更新与回滚。以上为登录态 yt-dlp 提取的中文 AI 字幕抽查，尚未逐帧核对画面或复现演示 YAML；不把课程口述中的 ASR 拼写当成准确命令。
- [Kubernetes v1.22 官方 Deployment 文档](https://github.com/kubernetes/website/blob/release-1.22/content/en/docs/concepts/workloads/controllers/deployment.md)核对：Pod 模板变化（如镜像）产生新的 RS／修订，Deployment 以受控速度从旧 RS 迁至新 RS；单纯调整 `spec.replicas` 不产生新修订。正式章末评估未启动，本次只是针对已观看内容的新场景书面检查。
- 新题 D1 待答：假设 v1.22.2、命名空间 `review-rollout` 中 Deployment `web` 使用 RollingUpdate、`replicas: 3`、镜像 `example/web:v1`，旧 RS 的 3 个 Pod 均 Ready。两个变更各自从该初始状态独立出发：A 只将副本数调为 4，Pod 模板不变；B 只将模板镜像改为可运行且可 Ready 的 `example/web:v2`，副本数保持 3。分别问是否产生新 RS／修订、Pod 如何变化，且 B 是否立刻删除全部旧 Pod。仅书面推演，不要求真实集群输出。
- 实际学习时长仍未知，Windows 本轮只保存本地学习文档；主题未收尾，不触发 checkpoint／派单。

### 4.60 2026-11-24：D1 更新主线通过，补充滚动参数与删除顺序边界

- 用户 D1a 首答：仅把 `spec.replicas` 从 3 调到 4，不会新建 RS／Deployment，对现有工作负载再建 1 个 Pod；按本题“Pod 模板不变、无其他变化”的前提，核心判断正确。助手规范为仍是同一个 Deployment、同一 Pod 模板对应的 RS，扩容不产生新的 Deployment 修订；实际 Pod 创建与 Ready 仍是异步过程。
- 用户 D1b 首答：模板镜像改为 v2 会出现新 RS，先有新的 Pod Ready，再逐步删除旧 Pod；更新主线正确，也没有误判为立即删光旧 Pod。首答额外断言“旧 Pod 按创建时间从存在短到存在长的顺序删除”，该顺序不由题设保证，不将其记为通过证据。用户未明确写“新修订”，由助手补充：Pod 模板变化产生新修订。
- [v1.22 官方 Deployment 文档](https://github.com/kubernetes/website/blob/release-1.22/content/en/docs/concepts/workloads/controllers/deployment.md)核对：`RollingUpdate` 默认 `maxSurge: 25%` 向上取整、`maxUnavailable: 25%` 向下取整；本题 3 副本对应可额外创建 1 个、允许不可用数 0，默认 `minReadySeconds: 0`。因此在所给初始 3 个 Ready、更新后镜像能 Ready 的条件下，用户概括的先让新 Pod 可用再缩旧 RS 符合可用性约束，但不能推广为所有滚动更新配置都严格一换一，也不能保证旧 Pod 按创建时间排序删除。具体旧 Pod 选择还取决于 RS 缩容策略与实时状态。
- D1 书面主线收尾，保留删除顺序的纠正为已解释未单独验证。接续 D2 更新失败与回滚书面题：Kubernetes v1.22.2、命名空间 `review-rollout`，Deployment `web` `replicas: 3`，最初 v1 修订的 3 个 Pod 均 Ready；只把 Pod 模板镜像改至 v2 后，新 RS 有 1 个 Pod `ImagePullBackOff`、不 Ready，旧 RS 仍有 3 个 Ready。假设仅有 v1／v2 两个修订、旧修订保留且无其他修改。问如何区分“变更请求被接受”与“滚动更新完成”、写出只读检查与回滚上一修订的命令及验证方式、回滚是否自动把副本数改成别的值。仅书面推演，不连接集群。
- 观看位置仍 P29，本轮无用户集群实操或确认学习时长；Windows 继续本地保存，尚未触发主题收尾 checkpoint／派单。

### 4.61 2026-11-24：D2 更新失败判断与回滚方向通过，修正命令拼写

- 用户 D2a 回答不能把更新命令成功当作滚动更新完成，给出 `kubectl get pod -n review-rollout` 查看 Pod；结论正确，该命令可发现本题新 Pod 的 `ImagePullBackOff`，但单独的 Pod 列表不足以确认整个 Deployment 的 rollout 是否完成。用户在 D2b 另写了 `kubectl rollout status ...`，可复用作整体发布检查，不机械重问 D2a；还可按需比较新旧 RS 及事件。
- 用户 D2b 正确选择 `kubectl rollout undo` 回到上一修订，并以 `kubectl rollout status` 检查；两处把资源类型写为 `depolyment`，这是可导致命令执行失败的拼写错误。规范写法为 `deployment/web`；命名空间 `review-rollout` 正确。保留用户对命令用途的正确理解，但不把原样命令认作可直接运行。用户 D2c 正确指出回滚只恢复 Pod 模板修订，不改变当前 `replicas: 3`，书面通过。
- 助手反馈依据 [v1.22 官方 Deployment 文档](https://github.com/kubernetes/website/blob/release-1.22/content/en/docs/concepts/workloads/controllers/deployment.md)：`kubectl rollout status deployment/web -n review-rollout` 用于观察发布完成或卡住；`kubectl rollout undo deployment/web -n review-rollout` 请求回上一修订；本题 v2 Pod 拉镜像失败是当前发布未完成的证据，回滚命令返回并不等于替代 Pod 已就绪，仍需状态与对象核验。本轮无命令实际执行或输出。
- D2 概念主线书面收尾，保留命令拼写需注意的边界。接续 D3 多修订新场景（待答）：v1.22.2、命名空间 `review-rollout` 的 Deployment `web` 当前为修订 3／镜像 v3，历史修订 1／v1 稳定、2／v2 稳定、3／v3 不稳定，均保留；用户明确要回到修订 1。问无 `--to-revision` 的 undo 会选择哪个目标，写出查看修订历史及指定回到修订 1 的命令，并给出回滚后完成状态的检查命令。仅书面推演，不连接集群；不重考已通过的副本数边界。
- 观看位置仍 P29，无新实操、章末等级或确认学习时长；Windows 仅保存本地记录，主题尚未收尾，不触发 checkpoint／派单。

### 4.62 2026-11-24：D3 修订目标判断通过，命令资源名拼写待复盘

- 用户 D3a 首答：不带 `--to-revision` 的回滚会回到上一修订 2／v2，不能满足返回修订 1 的目标；按题设正确，书面通过，不重考。
- 用户 D3b 正确选 `kubectl rollout history` 查看历史及 `kubectl rollout undo ... --to-revision=1` 定向回滚，D3c 正确选 `kubectl rollout status` 检查完成；但三条命令均将资源类型写为 `depolyment/web`，重复了 D2 的同一拼写错误。命令意图和参数结构正确，原样不可执行；不把命令书写标为已通过。命名空间参数 `-n review-rollout` 与目标修订正确，内联反引号视为 Markdown 格式，不当成 shell 字符。
- 助手规范原题命令：`kubectl rollout history deployment/web -n review-rollout`；`kubectl rollout undo deployment/web --to-revision=1 -n review-rollout`；`kubectl rollout status deployment/web -n review-rollout`。三条分别用于读历史、请求指定回滚、检查回滚完成；命令写在 master 的 Linux 终端上执行，但本轮仅为书面演练，无实际输出。依据 [v1.22 官方 Deployment 文档](https://github.com/kubernetes/website/blob/release-1.22/content/en/docs/concepts/workloads/controllers/deployment.md)。
- 仅续问 D3b／c 的可执行命令写法，明确变更题目对象：Kubernetes v1.22.2，命名空间 `training-release`，Deployment `store-api` 当前修订 4 不稳定，修订 2 已确认稳定且仍在历史中，目标是指定回到修订 2；要求写出 history、undo 指定修订、status 三条命令。D3a 的默认回滚目标已通过，不重复。复盘紧接讲解，后续正确只记有帮助的命令书写证据。
- 观看位置仍 P29，无真实集群操作、章末等级或确认学习时长；Windows 仅保存本地记录，主题尚未收尾，不触发 checkpoint／派单。

### 4.63 2026-11-24：D3 命令动作正确，资源类型／对象名位置待巩固

- 用户在 D3b／c 讲解后迁移题中正确选 `rollout history`、`rollout undo --to-revision=2` 与 `rollout status`，命名空间 `training-release`、目标修订 2 也正确；三条命令却都写成 `store-api/web`。此写法把 Deployment 对象名 `store-api` 放到资源类型位置，并继续使用旧题对象名 `web`，不能指向题设的 Deployment；原样命令不可执行。保留动作与修订选择的正确证据，不把资源定位标为通过。
- 助手解释 kubectl 的目标参数结构为 `资源类型/对象名`：本题应为 `deployment/store-api`；`-n training-release` 独立指定命名空间。规范三条命令分别为 `kubectl rollout history deployment/store-api -n training-release`、`kubectl rollout undo deployment/store-api --to-revision=2 -n training-release`、`kubectl rollout status deployment/store-api -n training-release`。仅书面示例，无实际执行或结果。
- 只复盘 D3b／c 共同的资源参数，不重考 D3a 或已正确的子命令／修订号。新假设：Kubernetes v1.22.2，命名空间 `orders-lab` 中的 Deployment 对象名为 `checkout`；要查看这个 Deployment 的 rollout 状态。问正确的 `资源类型/对象名` 参数及完整 `kubectl rollout status` 命令。题末附空白模板，仍不连接集群。
- 课程观看位置 P29，无新实操、章末等级或确认学习时长；Windows 仅本地保存，主题尚未收尾，不触发 checkpoint／派单。

### 4.64 2026-11-24：D3 资源定位复盘通过，接续 P30 DaemonSet 入门

- 用户在改变对象的 D3b／c 资源定位复盘中正确写出资源类型 `deployment`、对象名 `checkout`，并给出完整 `kubectl rollout status deployment/checkout -n orders-lab`。本轮书面命令写法正确，讲解后迁移通过；保留 4.62–4.63 的两轮原样命令错误，不改写为首次独立正确，也无实际执行输出。
- D1–D3 的 Deployment 扩容／模板更新／滚动状态／默认与指定修订回滚主线已有书面练习和纠正记录；旧 Pod 精确删除顺序仅经助手解释，尚无用户独立复述，真实滚动更新／回滚仍未由用户在集群操作。当前不启动章末评估或赋等级；沿课程衔接 P30，观看位置仍为用户报告的 P29。
- 启用此前 4.58 已准备但未发出的 T8：先讲 Deployment `replicas` 只规定总数，DaemonSet 按符合条件的节点维持节点级 Pod；节点可因污点、容忍和选择约束而不符合。T8 的 master 污点和无匹配容忍均为书面假设，不当作 VMware 集群实时状态；用户尚未报告观看 P30。依据已核对的 P30 登录态 AI 字幕 [00:13](https://www.bilibili.com/video/BV1PbeueyE8V/?p=30&t=13)–[02:19](https://www.bilibili.com/video/BV1PbeueyE8V/?p=30&t=139) 及 [Kubernetes DaemonSet 官方文档](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/)。
- T8 待答：v1.22.2 假设 `master`、`node1`、`node2` 均 Ready 且资源足够；仅 master 有 `node-role.kubernetes.io/master:NoSchedule` 污点，目标 DaemonSet 无匹配容忍、无额外节点选择限制，其他条件均满足。比较 Deployment `replicas: 2` 是否保证两个工作节点各一个 Pod；此 DaemonSet 对哪些节点维持 Pod；无污点且资源足够的 `node3` 加入后如何变化。只做书面推演，不连接集群。
- 实际学习时长未知；Windows 本轮本地保存，控制器主题及课程仍继续，不触发主题收尾 checkpoint／派单。

### 4.65 2026-12-12：观看至 P33，接续 DaemonSet、Job／CronJob 与 Service 书面检查

- 用户报告已观看至 P33，并要求继续检验和考核。观看位置从 P29 更新到 P33；P30–P32 属第五章 Pod 控制器，P33 为第六章 Service 概念原理 1。仅据观看报告更新位置，不把新范围记为已掌握、已实操或第五章正式评估通过。
- 按指定 `bilibili-obsidian-notes` skill 与 [视频读取流程](VIDEO_WORKFLOW.md) 复用 P30 缓存，使用本机有效登录态核对新分 P 元数据及字幕：[P31《第五章.k8sPod控制器-Pod控制器9》](https://www.bilibili.com/video/BV1PbeueyE8V/?p=31) CID `500001651222002`、1444 秒、543 条 AI 字幕，[19:24](https://www.bilibili.com/video/BV1PbeueyE8V/?p=31&t=1164)–23:10 主要涉及 Job 的成功次数 `completions` 与并行数 `parallelism`；[P32《第五章.k8sPod控制器-Pod控制器10》](https://www.bilibili.com/video/BV1PbeueyE8V/?p=32) CID `500001651223749`、1495 秒、587 条 AI 字幕，[07:22](https://www.bilibili.com/video/BV1PbeueyE8V/?p=32&t=442)–09:29 主要涉及 CronJob 周期创建 Job 及并发策略；[P33《第六章.k8s Service-Service概念原理1》](https://www.bilibili.com/video/BV1PbeueyE8V/?p=33) CID `500001651225294`、1588 秒、584 条 AI 字幕，[12:43](https://www.bilibili.com/video/BV1PbeueyE8V/?p=33&t=763)–14:46 主要涉及 Service 通过标签选择及就绪状态接续变化的 Pod。各分 P 单独缓存于忽略版本控制的 `.local/bilibili/BV1PbeueyE8V/P031/` 至 `P033/`，已核对标题、CID、时长和相关字幕片段；未完整播放视频或逐帧核对画面，字幕中的命令与 ASR 拼写不直接当作准确 YAML。
- 书面题依据 Kubernetes v1.22 版 [Job](https://github.com/kubernetes/website/blob/release-1.22/content/en/docs/concepts/workloads/controllers/job.md)、[CronJob](https://github.com/kubernetes/website/blob/release-1.22/content/en/docs/concepts/workloads/controllers/cron-jobs.md)、[Service](https://github.com/kubernetes/website/blob/release-1.22/content/en/docs/concepts/services-networking/service.md) 及 [DaemonSet](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/) 官方资料。使用现有 VMware v1.22.2 作为书面版本背景；课程 v1.29 的新特性不纳入本题，节点和对象均是假设，不反映实时集群状态。
- T8 保留 4.64 原题号：假设 master／node1／node2 Ready 且资源足够，仅 master 有 `node-role.kubernetes.io/master:NoSchedule` 污点，目标 DaemonSet 无匹配容忍及额外节点限制；比较 Deployment `replicas: 2` 是否保证两个工作节点各一个，列出 DaemonSet 当前目标节点及无污点 node3 加入后的变化。J1 新场景：`batch-lab` 中 Job `completions: 3`、`parallelism: 2`，当前 succeeded 1、active 1、failed 1，失败预算未耗尽；问 Job 是否完成、至少还需几次成功、parallelism 的意义；同命名空间 CronJob 每分钟调度且 `concurrencyPolicy: Forbid`，上一次 Job 仍活跃时问下一次是否创建及是否终止旧 Job。S1 新场景：`service-lab` 中 ClusterIP Service selector `app: web`，默认不发布未就绪地址，A(web,Ready)、B(web,NotReady)、C(api,Ready)；问普通新请求的后端，A 被 D(web,Ready) 替换后后端与 Service 地址是否需要随 Pod IP 改动。各题仅书面作答，题末有逐项空白模板。
- 首答尚未提交，不评分或赋技能等级；没有本轮集群连接、用户实操输出或经确认的实际学习时长。Windows 在主题仍进行中时只保存本地记录，暂不触发 checkpoint／派单。

### 4.66 2026-12-12：T8 首答区分 Deployment 副本与 DaemonSet 节点目标

- 用户仅提交 T8a–c；J1、S1 仍未答。T8a 判断 Deployment `replicas: 2` 不能保证 `node1`、`node2` 各一个 Pod，结论正确；理由中称 DaemonSet 也没有逐节点分布机制不准确。T8a 的 Deployment 部分通过，DaemonSet 部分纳入 T8b／c 纠正，不重复测试已正确的结论。
- T8b 回答“两个 Pod 可能全在 node1、全在 node2 或分开”，将 DaemonSet 误作固定两个自由放置的副本。原场景中 DaemonSet 的目标是每个符合条件的节点一份；`node1`、`node2` 无该污点且资源足够，分别为目标节点；`master` 有 `node-role.kubernetes.io/master:NoSchedule` 且目标 Pod 无匹配容忍，不在本题可调度节点内。T8b 首答未通过。
- T8c 回答不清楚，并以 Deployment 的 `replicas: 2` 推断新增节点后必有节点无 Pod。该数值只作用于 Deployment，不限制独立 DaemonSet；题设的无污点、Ready、资源足够 `node3` 加入后，DaemonSet 将为其维持一份 Pod，目标总数由 2 变 3。T8c 首答未通过。上述为书面假设的预期，不是 VMware 实时 Pod 状态或已经观察到 Ready。
- 助手根据 [Kubernetes DaemonSet 官方文档](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/) 解释按符合条件节点维持 Pod、节点加入时增加 Pod，及 master 污点需匹配容忍的边界。仅续问 T8b／c，重贴原题 v1.22.2 场景：master、node1、node2 均 Ready 且资源足够，仅 master 有上述 `NoSchedule` 污点；DaemonSet 无匹配容忍和额外节点限制；独立 Deployment `replicas: 2`。T8b 要求写 DaemonSet 当前目标节点和数量；T8c 要求写无污点 node3 加入后的目标节点、数量及 Deployment 副本数是否限制 DaemonSet。复盘紧接讲解，后续正确只记讲解后证据。
- 观看位置仍 P33，无新集群实操或确认学习时长；Windows 仅保存本地记录，主题未收尾，不触发 checkpoint／派单。

### 4.67 2026-12-12：T8 DaemonSet 讲解后复盘通过，接续 J1

- 用户 T8b 复盘正确列出加入 `node3` 前 DaemonSet 的目标节点为 `node1`、`node2`，目标 Pod 共 2 个且各节点一份。T8c 正确说明 `node3` 符合条件后 DaemonSet 为它增加一份 Pod，并明确 Deployment 的副本数不限制 DaemonSet。结合 4.66 的 T8a 正确结论，T8 书面主线讲解后收尾；保留首次将 DaemonSet 误作固定副本的错误，不当作首次独立正确或间隔无提示检查。
- 题设只是 v1.22.2 书面推演；“目标 Pod 数”不是实际对象已创建、容器已运行或 Pod 已 Ready 的证据。无本轮真实集群操作，未启动章末评估或赋技能等级。
- 本次仅接续尚未答的 J1，场景条件不变：`batch-lab` 中 Job `completions: 3`、`parallelism: 2`，当前 `succeeded: 1`、`active: 1`、`failed: 1`，失败重试预算未耗尽；独立 CronJob 每分钟调度、`concurrencyPolicy: Forbid`，10:00 创建的 Job 在 10:01 仍活跃。J1a 问完成与否、至少尚需几次成功及失败 Pod 是否计入成功；J1b 问并行数的含义与是否保证任意时刻恰好 2 个运行；J1c 问 10:01 是否创建新 Job 及旧 Job 是否终止。S1 Service 场景仍保留待答，不记作用户放弃或失败。
- 观看位置 P33，学习时长未知；Windows 仅保存本地记录，控制器与 Service 检查继续，暂不触发 checkpoint／派单。

### 4.68 2026-12-12：J1 Job 计数与并行正确，Forbid 已解释待复盘

- 用户 J1a 首答为“完成状态1，尚需成功次数2，失败不计数”。已成功 1 次、还需 2 次成功和失败不计成功均正确；“完成状态1”可能只是当前成功计数，没有明确回答 Job 整体是否已完成，不替用户推定。题设 `completions: 3`、`succeeded: 1`，Job 尚未达到完成条件；只复盘这一整体完成判断。
- 用户 J1b 正确说 `parallelism` 表示并行运行的数量，且不保证恰好两个运行中。核心书面通过；助手补充它是期望并行规模，实际同时活跃数可能因控制器协调、失败与资源等因素偏离，不把“恰好”或硬保证加到用户答案。
- 用户 J1c 明确表示不清楚、没见过 `concurrencyPolicy: Forbid`；首答无掌握证据。依据 Kubernetes [v1.22 CronJob 官方文档](https://github.com/kubernetes/website/blob/release-1.22/content/en/docs/concepts/workloads/controllers/cron-jobs.md)讲解：同一 CronJob 的前一次 Job 尚活跃时，`Forbid` 跳过当前调度点的新 Job，不终止旧 Job；它不同于 `Replace`，也不表示将本次运行排队。该策略只约束同一 CronJob 所创建的 Jobs。讲解后仅复盘 J1c。
- 续问保留原 J1a／c 题号和 v1.22.2 书面背景：`batch-lab` 中 Job `completions: 3`、`parallelism: 2`，当前 `succeeded: 1`、`active: 1`、`failed: 1`，失败预算未耗尽；另有每分钟调度、`concurrencyPolicy: Forbid` 的独立 CronJob，其 10:00 Job 到 10:01 仍活跃。J1a 只问前一个 Job 整体是否完成及一句理由；J1c 只问 10:01 是否创建新 Job、旧 Job 是否继续运行。J1b 已通过不重考，S1 Service 保留待答。
- 本轮没有集群实操、正式章末等级或确认的学习时长；观看位置 P33，Windows 仅保存本地记录，主题仍继续。

### 4.69 2026-12-12：J1 讲解后复盘通过，P30–P32 入门书面主题收尾

- 用户 J1a 复盘明确写出 Job 整体未完成，理由是 `completions: 3` 而当前只成功 1 次；整体完成状态与 4.68 首答已正确的剩余 2 次、失败不计成功相符。J1a 讲解后书面通过，保留首答“完成状态1”的原始模糊表达。
- 用户 J1c 复盘正确判断 `Forbid` 下 10:01 不创建新 Job，10:00 的旧 Job 继续运行；“新job的任务会被pass”按上下文理解为跳过该调度点，助手精确补充为“本轮新 Job 未创建”，不是一个已创建的 Job 被终止。J1c 讲解后书面通过，保留首答“不清楚、没见过配置”。J1b 首答已正确，不重复考。
- P30–P32 当前安排的 T8 DaemonSet 与 J1 Job／CronJob 入门书面题及复盘均完成，主题本轮书面检查收尾；不是第五章正式章末评估，没有技能等级，也没有用户在集群独立运行 DaemonSet、Job 或 CronJob 的实践证据。此收尾满足本项目 Windows 按知识主题本地 checkpoint／专用会话上传交接触发条件；同步状态按实际操作分别记录，不将交接等同于远端已收到。
- 接续已布置但未答的 S1，仍为 Kubernetes v1.22.2 书面场景：`service-lab` 中 `ClusterIP` Service selector 为 `app: web`，未开启发布未就绪地址；A(web,Ready)、B(web,NotReady)、C(api,Ready)。S1a 问普通新请求可用后端及各原因；S1b 问 A 删除后由 D(web,Ready) 替代且变化完成时，客户端是否需要改用 D 的 Pod IP、Service 的 ClusterIP 是否改变。无本轮真实集群连接或用户实践输出，观看位置 P33，学习时长未知。

### 4.70 2026-12-12：用户选择开始 Deployment 更新／回滚实操，L1 初检待执行

- 用户明确表示现在可以开始实操，接续上一轮提出的 Deployment 更新与回滚建议。当前为 Windows 学习会话，本地 status 显示工作树干净、相对缓存远端无领先／落后，remote_checked=false；依据本地记录准备，不进行网络同步等待。
- 范围与分工：用户在 VMware 集群亲手执行，助手提供命令、核对实际输出并按证据排障；本次未连接 SSH 或代操作。计划按集群初检、建立独立实验基线、正常更新与观察新旧 RS／Pod、模拟失败后回滚验收、清理推进。除初检外均为后续计划，不计为已执行；现阶段不改动现有工作负载。
- 版本依据：交接快照为 Kubernetes v1.22.2、containerd 1.5.5，三节点 master／node1／node2；课程为 v1.29。先让用户重新读取客户端／API Server 版本和实时节点／Pod 状态，不把 10 月健康快照当作当前结果，也不顺带升级。
- L1 执行位置与前提：启动三台 VMware 虚拟机后，在 master 的 Linux 终端操作。依次运行 kubectl version -o yaml、kubectl get nodes -o wide、kubectl get pods -A -o wide、kubectl get namespace k8s-lab-rollout-20261212。前两条分别读取实际版本、确认三节点状态；第三条读取全命名空间 Pod 的 STATUS／READY／运行节点；第四条核对拟用独立实验命名空间是否已存在。
- 预期与边界：版本信息可读，节点预期 master／node1／node2 Ready，常驻系统 Pod 正常运行且就绪，任务 Pod 按其完成状态判断；命名空间若尚未创建，NotFound 是本步可接受结果。若已存在，后续先核对资源归属；报错保留原文。以上都是检查目标，没有虚构任何真实输出，集群是否满足实验条件须等待用户结果。
- 本轮只布置 L1，末尾提供四条命令各自输出的空白模板。尚未选定应用镜像、生成或应用 YAML；初检之后再按实际网络与已有镜像情况准备，用 vim 编辑 Linux 文件。既有扩容／补建能力不机械重考，S1 仍未答且保留，未因进入实操标为通过或放弃。
- 官方核对：[v1.22 Deployment 更新与回滚](https://raw.githubusercontent.com/kubernetes/website/release-1.22/content/en/docs/concepts/workloads/controllers/deployment.md)、[v1.22.2 kubectl version 的 YAML 输出实现](https://raw.githubusercontent.com/kubernetes/kubernetes/v1.22.2/staging/src/k8s.io/kubectl/pkg/cmd/version/version.go)、[kubectl 命令说明](https://kubernetes.io/docs/reference/kubectl/)。本项目使用 v1.22.2 支持的基础查询，后续配置也按实际版本核对。
- 记录状态：学习时长未知；只保存本地学习文档，主题刚开始，未触发章节／主题收尾 checkpoint 或上传派单。没有新增实操等级或完成度；观看进度仍 P33。

### 4.71 2026-12-12：L1 实际初检完成，确认旧镜像故障，准备 L2

- 用户实际执行位置为 master 的 root Linux 终端，提交了 kubectl version -o yaml、kubectl get node -o wide、kubectl get pod -A -o wide，以及目标 Namespace 查询。get node／get pod 单数是有效资源别名，不因与示例复数不同判错。
- 实际版本：clientVersion.gitVersion、serverVersion.gitVersion 均为 v1.22.2；master、node1、node2 三节点 Ready，地址分别为 192.168.169.3／.4／.5，容器运行时均为 containerd://1.5.5。与交接基线一致，不升级。
- 实际 Pod：CoreDNS、etcd、API Server、Controller Manager、Scheduler、Flannel、kube-proxy 在本次输出中均 Running 且 READY 满额；Dashboard 相关 Pod 与 default/nginx-5d54fb6d7f-bfdwt 也为 Running、1/1。default Nginx 位于 node2，Pod IP 10.244.2.2。该列表支持继续准备实验，但不等于完成跨节点网络、DNS 或业务访问验收。
- 新补齐旧实验事实：k8s-lab-manifest-20261029/lab-web 当前确实存在，位于 node1、Pod IP 10.244.1.7、READY 0/2、STATUS ImagePullBackOff。此前资料中“对象是否存在未知”现在获得实际证据；不能把这项和已确认删除的 k8s-lab-20261029 混为同一命名空间。状态支持至少有镜像拉取环节失败，尚无 describe 事件，不能确定网络、镜像地址、认证等具体根因，也不能据此认定所有节点或仓库都不可用。不自动删除或修改旧对象，不强制先修旧题才开始本轮实验。
- 用户实际查询 kubectl get namespace k8s-lab-rollout-20261212 返回服务器 NotFound，确认本轮目标命名空间当前不存在。用户补充之前为避免影响移除了命名空间；按用户说明记录其清场意图，没有提供本次删除命令／输出，不能补记为此轮已执行删除，也不能推定其指哪个旧命名空间。
- 助手反馈：L1 查询任务已实际完成，版本、节点及常驻系统 Pod 的初检支持继续准备独立实验；旧 lab-web 镜像故障单独登记。使用新专用 Namespace 的目的是划分本轮资源并明确命令作用范围；具体命名空间内的配置可能影响工作负载，不能笼统说 Namespace 本身导致或修复 ImagePullBackOff。
- L2 已布置、待执行：仍在 master，创建 k8s-lab-rollout-20261212，再查询确认 Active；随后以 jsonpath 读取 default/nginx-5d54fb6d7f-bfdwt 中各容器的 name、image、imagePullPolicy。使用输出中已确认存在的实际 Pod 名，不猜测镜像或沿用历史标签。新 Namespace 创建成功是预期，不冒充已经执行；已有 Nginx 在 node2 运行并不证明 node1 缓存同一镜像或当前仓库可达。
- 镜像选择边界：先收集正常运行实例的实际镜像引用与拉取策略，再准备 Deployment YAML。固定摘要的历史镜像见集群交接，但本次尚未确认其仍是现用镜像，后续以实际输出为准；启动与镜像拉取问题按事件定位。官方依据：[v1.22 命名空间作用范围](https://raw.githubusercontent.com/kubernetes/website/release-1.22/content/en/docs/concepts/overview/working-with-objects/namespaces.md)、[v1.22 镜像、缓存策略与 ImagePullBackOff](https://raw.githubusercontent.com/kubernetes/website/release-1.22/content/en/docs/concepts/containers/images.md)。
- 记录边界：本轮新增的是用户初检的真实操作证据；没有新 Namespace／Deployment 创建回显或镜像更新、回滚证据。L2 末尾附对应实际输出模板，S1 继续待答且暂缓，观看位置 P33，学习时长未知。Windows 只保存本地文档，实操主题仍进行中，不触发 checkpoint／同步派单。

### 4.72 2026-12-12：L2 命名空间和镜像信息通过，L3 Deployment 基线待创建

后续状态：本节保留首次提供的 YAML 原文。4.74 确认 exec nginx -g 'daemon off;' 与镜像已有配置冲突；4.78 又确认页面路径应为 /var/www/html/index.html。此原始 YAML 含两处镜像适配问题，不再直接复用；最终实测修复基线见 4.78（revision 6）。

- 用户实际执行 kubectl create namespace k8s-lab-rollout-20261212，返回 namespace/k8s-lab-rollout-20261212 created；随后查询显示 Active。用户已亲手完成本轮独立 Namespace 创建，不再记作尚未创建。
- 用户实际 JSONPath 查询返回容器 nginx、镜像 registry.aliyuncs.com/k8sxio/nginx@sha256:f49a843c290594dcf4d193535d1f4ba8af7d56cea2cf79d1e9554f077f1e7aaa、拉取策略 IfNotPresent；与历史交接摘要相同。本次以用户真实输出确认，L2 完成。该正常 Pod 位于 node2，不推定其他节点已缓存镜像或当前镜像仓库可达。
- L3 小范围目标：在已确认 Active 的独立 Namespace 中创建 apps/v1 Deployment web，期望 2 副本，标签与选择器均 app: rollout-web，使用上述固定镜像和 IfNotPresent，HTTP readiness 检查 /:80。资源 requests 为 50m／64Mi、limits 为 200m／128Mi；RollingUpdate 的 maxSurge=1、maxUnavailable=0。数值是本轮实验配置，不作为生产容量建议。
- 演示设计已说明：首先用同一已确认镜像中的 Nginx 提供页面，由 APP_VERSION=v1 控制启动脚本写入 demo version=v1；后续修改为 v2 是 Pod 模板／应用配置变更，可触发真实滚动更新，但不是 Nginx 镜像版本升级。这样先验证发布与回滚机制，再视实际情况安排镜像变更或失败演示；不把缓存镜像视为全节点必定可用。
- 用户执行位置仍为 master 的 Linux 终端，创建目录 ~/k8s-labs/rollout-20261212，使用 vim 编辑 web-deployment.yaml；以下是本轮完整基线。当前只提供给用户，助手未在服务器创建文件、执行 apply 或代部署。

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: k8s-lab-rollout-20261212
spec:
  replicas: 2
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: rollout-web
  template:
    metadata:
      labels:
        app: rollout-web
    spec:
      containers:
        - name: nginx
          image: registry.aliyuncs.com/k8sxio/nginx@sha256:f49a843c290594dcf4d193535d1f4ba8af7d56cea2cf79d1e9554f077f1e7aaa
          imagePullPolicy: IfNotPresent
          env:
            - name: APP_VERSION
              value: "v1"
          command: ["/bin/sh", "-c"]
          args:
            - |
              set -e
              printf 'demo version=%s\n' "$APP_VERSION" > /usr/share/nginx/html/index.html
              exec nginx -g 'daemon off;'
          ports:
            - containerPort: 80
          readinessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 2
            periodSeconds: 3
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              cpu: 200m
              memory: 128Mi
```

- L3 待执行命令：kubectl apply -f ~/k8s-labs/rollout-20261212/web-deployment.yaml；kubectl rollout status deployment/web -n k8s-lab-rollout-20261212 --timeout=120s；kubectl get deployment,rs,pods -n k8s-lab-rollout-20261212 -o wide。预期为创建回显、rollout 完成、Deployment READY 2/2、一个活跃 RS 及 2 个 Running／Ready Pod；均为预期而非已观测结果，不能要求两个 Pod 必须分处不同节点。超时后保留错误并继续查询，按实际事件排障。
- 启动脚本用 set -e 使页面写入失败时停止，并以 exec 启动前台 Nginx，页面在应用启动前写入，不借 postStart 处理必需配置；readiness 检查 HTTP 可用性。尚未创建 Service，L3 对象就绪后再检查页面内容、进行 v2 更新与回滚，不把定义 YAML 或 apply 请求成功当作发布完成。
- 官方核对：[v1.22 Deployment 模板变更与滚动更新](https://raw.githubusercontent.com/kubernetes/website/release-1.22/content/en/docs/concepts/workloads/controllers/deployment.md)、[v1.22 HTTP readiness](https://raw.githubusercontent.com/kubernetes/website/release-1.22/content/en/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes.md)、[v1.22 资源请求与限制](https://raw.githubusercontent.com/kubernetes/website/release-1.22/content/en/docs/concepts/configuration/manage-resources-containers.md)。YAML 针对用户实测 v1.22.2。
- 状态：L1、L2 有用户实际操作证据，L3 仅已布置、待执行，题末提供 apply、rollout status、资源查询的对应输出模板。旧 manifest Namespace 的 lab-web 镜像故障仍未排查，S1 保留待答且暂缓，观看位置 P33，学习时长未知。Windows 保存本地文件，主题进行中不触发 checkpoint／同步派单。


### 4.73 2026-12-12：L3 对象已创建但容器反复退出，收集真实日志与退出原因

- 用户在 master 实际执行 kubectl rollout status deployment/web -n k8s-lab-rollout-20261212 --timeout=120s，先显示 0 of 2 updated replicas are available，随后 timed out waiting for the condition。这是等待发布超时，不等于删除、停止 Deployment 或找到了根因。
- 用户实际资源列表：Deployment web 的 READY 0/2、UP-TO-DATE 2、AVAILABLE 0；RS web-65bd89cf69 的 DESIRED 2、CURRENT 2、READY 0，镜像引用与所给基线一致。两个 Pod 为 web-65bd89cf69-4k7xf（10.244.2.6）及 web-65bd89cf69-nhd9c（10.244.2.5），均在 node2、READY 0/1、CrashLoopBackOff、RESTARTS 5。用户未单独贴 apply 回显，但本轮对象已存在由实际查询证实；尚未核对生效的全部 command／args，不假定用户文件与给定 YAML 逐字一致。
- 评价与边界：本轮已完成对象创建和发布状态查询的真实操作，应用启动／就绪验收未通过。两个新 Pod 已完成节点分配，当前显示的是启动／终止后的重启退避，不是无节点可调度或旧 lab-web 的 ImagePullBackOff；不能由此断定容器进程具体报错、OOM、退出码或根因。UP-TO-DATE 2 是当前模板副本数量，不代表 Ready 2。
- 助手应按证据修正自己提供的实验脚本：先检查上一实例的 stderr／stdout，以及 describe 中 State、Last State、Reason、Exit Code 和 Events；没有日志前不要求换镜像、改探针、删 Pod 或反复重启，也不把真实失败算作用户概念答错。按原提供 YAML 只有 readinessProbe，其失败本身不会触发容器重启；仍须根据实际事件与生效配置定位。
- L3 故障排查已布置、待执行：在 master 对 web-65bd89cf69-4k7xf 运行 kubectl logs -n k8s-lab-rollout-20261212 -c nginx --previous --timestamps --tail=80（Pod 名放在 logs 后），再运行 kubectl describe pod web-65bd89cf69-4k7xf -n k8s-lab-rollout-20261212。第一条取得上一次已终止容器实例的日志；第二条确认退出原因／退出码／事件及实际启动配置。先分析一个副本，必要时再与另一个副本交叉核对。
- 续接消息应给齐 v1.22.2、Namespace、Deployment／Pod 名、两个容器反复退出这一背景；提供两条完整查询命令及对应空白输出模板。允许命令报错原样返回，不虚构日志或预填根因；收集证据后才给针对性修复，再复查 rollout、Pod 状态及页面。
- 官方依据：[v1.22 Pod 容器状态与退避重启](https://raw.githubusercontent.com/kubernetes/website/release-1.22/content/en/docs/concepts/workloads/pods/pod-lifecycle.md)。本轮没有助手连接集群或代操作；只有用户上报的真实结果。S1 保留待答，观看位置 P33，学习时长未知，Windows 继续本地保存，实验未收尾不触发 checkpoint／派单。

### 4.74 2026-12-12：真实日志确认 Nginx daemon 重复，核对配置值后最小修正

- 用户实际执行指定 Pod 的 logs --previous --timestamps --tail=80，返回 nginx: [emerg] "daemon" directive is duplicate in /etc/nginx/nginx.conf:87。用户主动提出进入容器查看配置的诊断方向，方向正确。
- 用户 describe 的真实证据：web-65bd89cf69-4k7xf 容器 State=Waiting／CrashLoopBackOff，Last State=Terminated／Error、Exit Code=1，开始和结束均为 19:47:21，Restart Count=6、Ready=False。command 为 /bin/sh -c，args 与助手给定启动脚本一致，末行为 exec nginx -g 'daemon off;'，APP_VERSION=v1；原镜像摘要一致，Events 明确显示 image already present on machine、Created、Started、BackOff。PodScheduled／Initialized=True，而 Ready／ContainersReady=False。
- 已确认根因范围：所查副本在 Nginx 配置解析时因 daemon 重复而立即退出，触发默认 Always 下的退避重启；助手给的 -g 添加全局 daemon off，而配置文件第 87 行再次声明 daemon。日志与退出原因支持此配置冲突，不是镜像拉取失败或内存不足的证据。另一副本同 RS 且也曾 CrashLoop，但未独立读取其日志，修复后需一并验收。
- 助手承担示例修正：首次启动命令未先核对这份镜像的已有 daemon 设置，导致冲突；用户实际 args 与示例吻合，不归责于用户照抄或概念错误。本节只定位冲突，尚未看到配置行具体为 daemon off 还是 daemon on，不能直接宣称去掉 -g 后一定能前台运行。
- 下一步只读检查：当前新容器反复退出，交互 exec 可能难以进入；使用之前已确认同镜像且正常运行的 default/nginx-5d54fb6d7f-bfdwt 作为配置检查入口。在 master 运行 kubectl exec nginx-5d54fb6d7f-bfdwt -n default -c nginx -- grep -n '^[[:space:]]*daemon' /etc/nginx/nginx.conf，读取实际 daemon 行及行号。此命令直接在容器执行 grep，无需交互 shell，不修改健康工作负载；所得为该容器文件内容，如有配置覆盖或启动改写须结合实际核对，不冒充已读取故障容器文件。
- 修复候选明确标注条件：确认镜像对应配置已为 daemon off 时，将本轮 master 文件 ~/k8s-labs/rollout-20261212/web-deployment.yaml 中 exec nginx -g 'daemon off;' 改为 exec nginx，保留前台运行且消除重复；若配置为 on，则还需统一为前台运行，不能无条件只删参数。通过 vim 修改 Deployment 的源 YAML，apply 产生新模板，再验收两副本，而不是编辑旧正常 Pod 的运行中文件。当前尚未让用户执行修复 apply，不虚构恢复结果。
- 官方核对：[Nginx -g 添加全局配置](https://nginx.org/en/docs/switches.html)、[daemon on／off 行为](https://nginx.org/en/docs/ngx_core_module.html#daemon)。Nginx 具体版本未另行查询，不假称已验证版本；本次只使用日志已证实的重复指令与长期支持的 daemon 配置语义。
- 实践证据新增：用户已按指导成功运行前一实例日志查询及 describe，能由真实输出提出配置检查方向；基线应用仍未就绪，不新增独立排障等级、成功发布或回滚结论。下一条反馈重贴 v1.22.2、对象和关键错误，提供完整只读检查命令及单项输出模板。Windows 仅保存本地学习文件，实操主题未收尾，不提交／派单；S1 暂缓、观看 P33、学习时长未知。

### 4.75 2026-12-12：实际 daemon off 已确认，L3 最小修复与页面验收待执行

后续状态：本节只修正 daemon 重复；其中页面写入 /usr/share/nginx/html/index.html 的路径后来在 4.78 被实测证明不适配该镜像。后续以 4.78 的 /var/www/html/index.html 和 revision 6 为已验收基线，原过程保留。

- 用户实际执行 default/nginx-5d54fb6d7f-bfdwt 中 nginx 容器的 grep，返回 87:daemon off;。这是同镜像正常容器中配置内容的真实证据；结合故障容器日志及生效 args，确认按 4.74 的最小修复候选推进。记录用户已实际使用 exec 读取配置，不把它写成已编辑故障容器或已修好应用。
- L3 修复步骤：仍在 master 的 Linux 终端，用 vim 编辑 ~/k8s-labs/rollout-20261212/web-deployment.yaml，将原 exec nginx -g 'daemon off;' 改为 exec nginx，保留启动前写入 demo version=v1 的脚本。配置文件中的 daemon off 已要求前台运行，去除重复的全局参数不应使 Nginx 转为后台。原始失败示例留在 4.72，下面记录本轮修正片段；尚未确认用户实际保存／提交。

```yaml
          args:
            - |
              set -e
              printf 'demo version=%s\n' "$APP_VERSION" > /usr/share/nginx/html/index.html
              exec nginx
```

- 待执行部署与状态检查：kubectl apply -f ~/k8s-labs/rollout-20261212/web-deployment.yaml；kubectl rollout status deployment/web -n k8s-lab-rollout-20261212 --timeout=120s；kubectl get deployment,rs,pods -n k8s-lab-rollout-20261212 -o wide。预期最终 Deployment READY 2/2、两个新 Pod Running／1/1；如超时或失败保留实际结果，不继续改 v2。
- 预期对象变化说明：args 属于 Pod 模板，修改会触发新 RS／新 Pod；旧 web-65bd89cf69 可能以 0 副本保留作修订历史，不能把 RS 列表不止一个当作修复失败，也不要求手工删除旧 RS。所有新对象名称和成功状态均待实际输出，不能预编哈希或宣称已恢复。
- L3 页面验收待执行：在 rollout 成功，且查询中仅剩两个新 Running／1/1 Pod 后，再在 master 用 kubectl get pods -n k8s-lab-rollout-20261212 -l app=rollout-web -o jsonpath='{.items[*].status.podIP}' 获取当前两个 Pod IP，逐个 curl --noproxy '*' -fsS --connect-timeout 3 --max-time 5 http://IP/，预期每个返回 demo version=v1。回复中提供完整 for 循环，无需用户手填 IP；若仍有旧 Terminating Pod，等待其退出后再运行循环，避免把旧地址当成新副本验收。
- 验收证据必须覆盖：修正已提交、rollout 完成、两副本 Ready，以及两个页面内容均为 v1。用户只读出 daemon off 尚不满足这些条件。题末提供 apply、rollout、对象查询、HTTP 访问四项实际输出模板；步骤有条件未执行时如实填写，不预填成功结果。
- 官方依据沿用已核对资料：[Nginx daemon 配置](https://nginx.org/en/docs/ngx_core_module.html#daemon)、[v1.22 Deployment 模板更新与 RS 历史](https://raw.githubusercontent.com/kubernetes/website/release-1.22/content/en/docs/concepts/workloads/controllers/deployment.md)。不引入新版本 API，不编辑旧正常 Pod 的运行中文件，助手未代操作服务器。
- 学习记录边界：本轮新增的是配置检查实际证据和待执行修复计划，不是成功发布、回滚或独立排障达标。旧 lab-web 的 ImagePullBackOff 另记，S1 暂缓，观看 P33，学习时长未知；Windows 保存本地记录，主题仍进行中，不 checkpoint／派单。

### 4.76 2026-12-12：用户报告 L3 修复及 v1 验收通过，L4 v2 更新待执行

- 用户报告修改后两个 Pod 均 Running／READY 1/1，访问均返回 demo version=v1，并明确要求继续做 v2 滚动更新。按用户结果报告记 L3 修复与页面验收通过；没有新原始输出，不能编造 Pod／RS 哈希、IP、实际修订号或 rollout 回显，也不能写成助手远程复验。原始 daemon 冲突及助手示例修正过程保留。
- L4 背景：Kubernetes v1.22.2、Namespace k8s-lab-rollout-20261212、Deployment web、2 个健康 v1 副本（用户报告）。继续原镜像、修正后的 exec nginx、RollingUpdate maxSurge=1／maxUnavailable=0，只改 Pod 模板环境变量 APP_VERSION 的 v1 为 v2；这是应用配置／页面演示版本变化，不是 Nginx 镜像升级。
- 先在 master 记录健康 v1 的实际修订号，命令为 kubectl get deployment web -n k8s-lab-rollout-20261212 -o jsonpath='{.metadata.annotations.deployment\.kubernetes\.io/revision}{"\n"}'。此前修复 args 也产生过模板变更，不能将页面 v1 等同于 revision 1，也不预设当前值为 2；此值用于后续正确回滚。
- 观察终端和操作终端都连接 master。先在观察终端运行 kubectl get pods -n k8s-lab-rollout-20261212 -l app=rollout-web -o wide -w 并保持；操作终端用 vim ~/k8s-labs/rollout-20261212/web-deployment.yaml 将 APP_VERSION 改为 v2，启动行继续 exec nginx。记录新 Pod 出现、就绪变化、旧 Pod 退出的关键行；未捕获则如实记未捕获，不伪造精确顺序。结束时 Ctrl+C 只退出客户端观察。
- 操作终端依次提交并检查：kubectl apply -f ~/k8s-labs/rollout-20261212/web-deployment.yaml；kubectl rollout status deployment/web -n k8s-lab-rollout-20261212 --timeout=120s；kubectl get deployment,rs,pods -n k8s-lab-rollout-20261212 -o wide；kubectl rollout history deployment/web -n k8s-lab-rollout-20261212。预期新 RS 管理 2 个就绪副本，旧 RS 可缩至 0 保留历史；演示 v2 不等于 Deployment revision 2，所有实际对象与修订值待输出。
- rollout 成功且列表只剩两个新 Running／1/1 Pod 后，再用前轮同范围 JSONPath 获取 Pod IP 的 for 循环，逐个 curl --noproxy '*' -fsS --connect-timeout 3 --max-time 5；预期两次均返回 demo version=v2。若仍有旧 Terminating Pod，等退出再访问；发布失败则保留报错和状态，先排障，不将混合版本视为最终验收。
- 本轮提供五项实际输出模板：更新前健康 v1 修订、Pod 观察关键行、apply／rollout、更新后资源与 history、两个 HTTP 响应。L4 均为待执行指导，不能据命令已给出记作更新完成；无新等级或章末评估。
- 官方依据：[v1.22 Deployment 模板变更、新 RS 与滚动更新](https://raw.githubusercontent.com/kubernetes/website/release-1.22/content/en/docs/concepts/workloads/controllers/deployment.md)。基线恢复仅是整个实操的一步，失败演示、回滚与清理尚未完成；S1 暂缓、旧 lab-web 镜像故障另记，观看 P33，时长未知。Windows 保存本地文件，主题未收尾不 checkpoint／派单。

### 4.77 2026-12-12：用户报告 L4 v2 成功，L5 指定健康 v1 回滚待执行

- 用户报告 v2 已更新成功，两个 Pod 均 Running／READY 1/1，访问均返回 demo version=v2，并明确要求继续回滚 v1。按用户结果报告记 L4 发布结果与页面验收通过；未提交修订号、RS／Pod 名、watch 关键行或原始 rollout 输出，不能补造完整滚动过程、独立能力等级或助手远程复验。
- L5 背景：沿用 v1.22.2、Namespace k8s-lab-rollout-20261212、Deployment web，当前为用户报告的健康 v2。目标是修复 daemon 冲突后的健康 v1，而不是首次失败的初始 v1。用户未贴 L4 更新前记录的健康 v1 实际修订号，因此不得直接填写 1 或 2；页面版本号与 Deployment revision 不等同。
- 在 master 同一操作终端先执行 kubectl rollout history deployment/web -n k8s-lab-rollout-20261212。使用 read -r -p '输入上轮记录的健康 v1 修订号：' V1_REVISION 接收用户实际记录的数字，再执行 kubectl rollout history deployment/web -n k8s-lab-rollout-20261212 --revision="$V1_REVISION" 核对模板：APP_VERSION=v1，启动脚本末行为 exec nginx，无初始重复的 -g daemon 参数。若未记录或无法确认目标，先回传历史／模板信息，暂不执行后续 undo；这是必要目标事实核对，不另设权限审批。
- 仅目标模板核对无误后，在同一终端执行 kubectl rollout undo deployment/web -n k8s-lab-rollout-20261212 --to-revision="$V1_REVISION"；kubectl rollout status deployment/web -n k8s-lab-rollout-20261212 --timeout=120s；kubectl get deployment,rs,pods -n k8s-lab-rollout-20261212 -o wide；kubectl rollout history deployment/web -n k8s-lab-rollout-20261212。回滚恢复目标 Pod 模板，本题 replicas 仍为 2；RS 可复用已有历史模板，修订号通常继续增加而非退回旧数字。所有实际结果待用户输出。
- HTTP 验收沿用完整的 Pod IP for 循环，范围仅本 Namespace、标签 app=rollout-web，curl --noproxy '*' -fsS --connect-timeout 3 --max-time 5。仅当 rollout 成功，且只剩两个 Running／1/1 的新 Pod 后执行，预期两个响应均为 demo version=v1；旧 Terminating Pod 先等退出，回滚未完成时不把混合版本当最终结果。
- 源文件一致性：rollout undo 修改集群对象，不会改 master 上的 ~/k8s-labs/rollout-20261212/web-deployment.yaml。回滚验收成功后用 vim 将该文件 APP_VERSION 的 value 改回 v1，保留 exec nginx 修复；这一步同步本地期望，不要求再 apply 一次来代替 undo 验收。后续不应拿仍写 v2 的旧文件当 v1 期望。
- 本轮模板覆盖目标 v1 修订号与详情、undo／rollout、资源与 history、两个 HTTP 响应、源 YAML 同步情况。L5 均为待执行计划，不因已给命令记作回滚完成。用户选择从健康 v2 直接回滚，尊重当前范围，不强制先模拟另一个错误镜像；失败演示可后续选择，回滚后实验清理仍待处理。
- 官方依据：[v1.22 Deployment 历史查询、指定修订回滚及仅恢复模板](https://raw.githubusercontent.com/kubernetes/website/release-1.22/content/en/docs/concepts/workloads/controllers/deployment.md)。无助手集群代操作，S1 暂缓、旧 lab-web 故障另记、观看 P33、时长未知；整个更新／回滚及清理主题仍进行中，Windows 只保存本地文档，不 checkpoint／派单。

### 4.78 2026-12-13：授权登录 master，修复回滚后默认欢迎页并完成实测

后续状态：4.80 已由用户实际完成本轮 Namespace 清理。本节 Pod IP、RS 和 revision 6 均是清理前的验收快照，不能当作当前仍存在；master 上修正后的源 YAML 保留，重建部署时需重新记录修订历史。

- 用户反馈：引用上一轮“预期两个地址均返回 demo version=v1”的验收要求，说明回滚后实际访问显示 Nginx 默认欢迎页，并明确要求助手登录 master 检查排查。授权范围据此扩展为本次实验故障的远程诊断及必要的小范围可逆修复，不能扩展为清理其他工作负载、升级集群或公开暴露新服务。
- Windows 启动本地 status 显示有上次遗留的三份学习 Markdown、无暂存、相对缓存远端无领先／落后；未核对 GitHub 实时状态。已按新会话补传规则本地 checkpoint 为 41b63b1740ccfeecbbc5af794e40adb859652920，并向注册的“GitHub 同步”会话交接该固定 SHA。派单工具返回成功，未等待或验证远端上传，不能把交接写成 GitHub 已收到。本次新排障记录不在该旧提交内。
- 连接证据：使用已配置 SSH 别名 vm01，hostname 实际返回 master；客户端与 API Server 版本均 v1.22.2。所有后续 kubectl／curl／exec 在 master 执行，非用户亲手操作，明确分类为助手代查／代修。
- 修复前状态：Deployment web（k8s-lab-rollout-20261212）READY 2/2、UP-TO-DATE 2、AVAILABLE 2，当前 revision=5、APP_VERSION=v1，启动脚本已为 exec nginx。活动 RS 为 web-6567ff47b5；Pod web-6567ff47b5-4jpzf 在 node1／10.244.1.11、web-6567ff47b5-x64zq 在 node2／10.244.2.9，均 Running／1/1、RESTARTS 0。历史修订实际为 1、2、4、5；不倒推用户具体用了哪个 --to-revision 数字。
- 复现与定位：直接 curl 两个本轮 Pod IP 均 HTTP 200，但正文为 Welcome to nginx on Debian!；两个容器的 /usr/share/nginx/html/index.html 中均已经是 demo version=v1。这说明回滚后的环境变量／生成文件与 HTTP 实际提供内容不一致，不能只凭 200、Ready 或文件中有 v1 判断业务内容验收通过。
- 实际镜像内容：nginx -v 返回 nginx/1.6.2；nginx.conf 第 61／62 行分别 include conf.d 和 sites-enabled，实际 /etc/nginx/sites-enabled/default 链接到 sites-available/default，其中 root /var/www/html，index 顺序为 index.html、index.htm、index.nginx-debian.html。/var/www/html/index.html 当时不存在；助手示例写到另一个目录，Nginx 继续提供既有欢迎页。根因是助手先前按常见镜像目录作了未核对的假设，记录并承担示例修正，不归责于用户回滚动作。
- 同时发现源文件漂移：master 的 /root/k8s-labs/rollout-20261212/web-deployment.yaml 仍为 APP_VERSION=v2，而集群已回到 v1；这符合 rollout undo 不自动修改本地文件的行为。用户是否按上一轮指导编辑过文件未另行推断，本次以实际文件为准。
- 安全边界与修复：修改前确认文件中旧路径及 value: "v2" 各一次、集群仍为 revision 5，备份为 /root/k8s-labs/rollout-20261212/web-deployment.yaml.before-root-fix-20261213-104621。使用 vim 非交互模式仅将页面路径换为 /var/www/html/index.html，并将源文件环境变量同步为 v1；保留 exec nginx。diff 已核对两处变更，kubectl apply --dry-run=server 成功后才提交本轮 Deployment，未改 default/nginx 或其他命名空间。

```diff
-              value: "v2"
+              value: "v1"
-              printf 'demo version=%s\n' "$APP_VERSION" > /usr/share/nginx/html/index.html
+              printf 'demo version=%s\n' "$APP_VERSION" > /var/www/html/index.html
```

- 实际发布：apply 返回 deployment.apps/web configured；rollout status 在 40 秒超时上限内实际成功。当前 revision=6、APP_VERSION=v1，args 写入 /var/www/html/index.html；新 RS web-5894d864c7 的 DESIRED／CURRENT／READY 均为 2，其他历史 RS 为 0。末次检查只剩下列两个新 Pod，均 Running／READY 1/1／RESTARTS 0：

| Pod | Node | Pod IP | master 实测 HTTP | 正文 |
| --- | --- | --- | --- | --- |
| web-5894d864c7-87rmv | node2 | 10.244.2.10 | 200 | demo version=v1 |
| web-5894d864c7-9qjj5 | node1 | 10.244.1.12 | 200 | demo version=v1 |

- 一致性验收：最终 Deployment READY／UP-TO-DATE／AVAILABLE 均为 2；两次 curl 使用 --noproxy '*'、连接／总超时限制，对上述新 Pod 地址独立实测；kubectl diff -f 源 YAML 无输出、退出码 0，证明当前源文件和集群期望一致。没有将预期结果冒充执行输出，修复提交的修订 6 才是本次由助手实测 HTTP 正确的 v1 基线。
- 入口边界：实验 Namespace 本次没有 Service 条目；master:30255 属于 default/nginx NodePort，selector 为 app=nginx，实测仍是原来的默认欢迎页。它不选择本轮 app=rollout-web 的 Pod；本次未新增／改动 NodePort。验证本轮应用使用 master 上可达的当前 Pod IP，不能把 Windows 浏览器对 Pod 网段可达性或旧 NodePort 页面算作本轮 HTTP 证据。
- 教学与进度边界：此前 L3／L4 的页面成功是用户报告，原记录与来源保留；本次发现的是回滚后 revision 5 的真实内容不符，不倒推未提供原始输出的全部历史访问，也不据此赋予／撤销技能等级。回滚后的 v1 模板已由远程读取证实，HTTP 路径问题本次由助手代修并验收，不能计为用户已能独立排查或独立完成该修复。若继续练习，应从修复后的源文件再发 v2，并把 revision 6 作为当前健康 v1 参考，避免回到旧错误路径模板；这只是后续建议，未执行。
- 资料依据：[Nginx root 指令](https://nginx.org/en/docs/http/ngx_http_core_module.html#root)、[index 查找顺序](https://nginx.org/en/docs/http/ngx_http_index_module.html#index)，实际目录和版本来自服务器原始输出。主题级 Deployment 实验清理尚未进行，资源保留供用户继续学习；旧 lab-web 的 ImagePullBackOff 未纳入本次修复，S1 暂缓，观看 P33，学习时长未知。新记录仅保存本地，未因单次回复额外提交／派单，不声称会话关闭后后台补记。

### 4.79 2026-12-13：用户选择清理本轮实验，L6 删除专用 Namespace 待执行

- 用户确认当前 v1 已验证正常，要求继续带做本次实验资源清理。按默认教学分工由用户在 master 亲手删除并回传验收，助手先只读检查，不将上次远程修复授权扩成无提示代删。本次未执行任何删除命令。
- 助手只读现状：k8s-lab-rollout-20261212 仍 Active；Deployment web READY 2/2；共有 5 个 RS，活动 web-5894d864c7 为 2/2，其他 4 个为 0；两个 Pod web-5894d864c7-87rmv、web-5894d864c7-9qjj5 均 Running／1/1。查询的 Service、Job、CronJob、DaemonSet、StatefulSet、PVC 未列出对象，另有 Namespace 默认生成的 kube-root-ca ConfigMap 与 ServiceAccount token Secret。只查对象列表，没有读取凭据内容。
- 清理范围：只删除本轮独立 Namespace k8s-lab-rollout-20261212 及其中资源；不包含 default/nginx、旧 manifest Namespace 的 lab-web 或系统命名空间。master 上实验目录里有源 YAML 与 before-root-fix 备份，本轮作为学习复盘资料保留，不删除该目录或共享镜像缓存。
- L6-1 待用户执行：master 的 Linux 终端运行 kubectl delete namespace k8s-lab-rollout-20261212 --wait=true --timeout=120s。该命令清理整个实验命名空间，包括 Deployment、历史 RS、Pod 和其中的默认对象，不需逐个删除 Pod；等待删除完成再返回，预期有 namespace deleted 回显。
- L6-2 待用户执行：kubectl get namespace k8s-lab-rollout-20261212。预期服务器返回该名称 NotFound，作为 Namespace 已消失的证据；不把这种预期 NotFound 当作新故障。若超时或仍 Terminating，保留实际错误／状态，后续根据证据处理，不先记为清理成功。
- L6-3 待用户执行：kubectl get deployment,svc -n default，用于核对原有 nginx Deployment 与 nginx Service 仍在；这是本轮范围核验，不等同于全局集群健康检查。不会以资源 AGE 推算本次学习时长。
- 官方核对：[删除 Namespace 连同其中资源及异步删除过程](https://kubernetes.io/docs/tasks/administer-cluster/namespaces/#deleting-a-namespace)、[v1.22.2 kubectl delete 的 wait／timeout 参数](https://raw.githubusercontent.com/kubernetes/kubernetes/v1.22.2/staging/src/k8s.io/kubectl/pkg/cmd/delete/delete_flags.go)。当前实际 Kubernetes 为 v1.22.2，上述使用基础删除和查询，不引入新版特性。
- 本轮回复附删除、按名称查询、default 资源核对三项空白输出模板，所有成功结果只是预期。待取得清理实际输出后再为整个实验收尾、保存学习总结及按 Windows 规则 checkpoint／派单；当前不提前完成主题或赋独立能力等级。原有用户报告与助手代修证据保留，S1 暂缓、观看 P33、实际学习时长未知，继续本地暂存。

### 4.80 2026-12-13：L6 用户亲手清理验收通过，本轮实操主题收尾

- 用户在 master 实际执行 kubectl delete namespace k8s-lab-rollout-20261212，返回 namespace "k8s-lab-rollout-20261212" deleted；随后执行 kubectl get namespaces k8s-lab-rollout-20261212，服务器返回该 Namespace NotFound。删除回显与按名称确认共同支持本轮命名空间及其中资源已清理。用户没有显式附 wait／timeout 参数，但已有最终 NotFound 证据，不因命令与示例少两个可选参数判为未完成。
- 用户实际核对 default：nginx Deployment READY 1/1、UP-TO-DATE 1、AVAILABLE 1；kubernetes Service ClusterIP 10.96.0.1、nginx Service NodePort 10.109.7.172、80:30255/TCP 均保留。本次范围核验通过，不扩大为全局网络／DNS 健康检查，也不声称已处理其他旧实验。
- L6 完成：目标 Namespace 的 web Deployment、实验 RS／Pod 和 Namespace 默认对象随之清理。master 上 ~/k8s-labs/rollout-20261212/web-deployment.yaml 及故障前备份按约保留为复盘材料；本轮未删除源目录、共享镜像缓存、default/nginx 或旧 manifest Namespace 的 lab-web。
- 本轮可按主题收尾：已完成初检、独立 Namespace 准备、Deployment 创建、启动失败取证、按方案修正、v1／v2 配置更新结果检查、回滚后的模板及页面问题诊断／修复，最终用户亲手清理并验证。当前计划内步骤均已完成或明确保留，暂无阻碍本实验资源清场的卡点；这不是正式第五章章末评估，也不产生技能等级或整体掌握百分比。
- 用户亲手且有原始输出：L1 版本／节点／Pod 初检，L2 Namespace 创建和镜像读取，L3 对象与发布状态查询、logs --previous／describe／exec grep 取证，L6 Namespace 删除及 default 范围核验。用户报告结果：按方案消除 daemon 重复后的两副本就绪／页面 v1，以及 v2 发布后的两副本／页面结果。回滚后的 v1 模板由助手远程读取证实，但用户实际使用的目标修订号与完整滚动观察输出未提供，不补造。
- 助手代操作且有远程实测：12-13 获明确授权后发现 Nginx 1.6.2 的 root=/var/www/html，原示例却写 /usr/share/nginx/html；备份并修正源 YAML、同步 APP_VERSION=v1，发布修订 6，两副本 HTTP 均 200、demo version=v1，源文件 diff 为空。该修复不能算用户独立完成；原始示例错误、用户首答、报告与取证过程保留，不因最后成功覆盖帮助链。
- 本轮关键复盘：CrashLoopBackOff 的具体根因须结合上一实例日志、退出码及事件；命令行 -g 与镜像内 daemon 指令重复会使本例 Nginx 配置解析失败；HTTP 200／Pod Ready 只说明检查端点满足条件，不保证页面内容符合演示版本；Pod 模板回滚与 master 源 YAML 的同步是两件事。本轮 v1／v2 是 APP_VERSION 控制的页面配置演示，不是 Nginx 镜像版本升级。
- 当前环境与重练边界：实验 Namespace 已删除，之前修复后的 revision 6、RS 和 Pod IP 只作历史证据，不能再对已删除的 Deployment 使用 --to-revision=6。保留的正式源 YAML 使用 exec nginx、/var/www/html/index.html、APP_VERSION=v1；故障前备份仍含旧错误路径，仅用于复盘。若以后重建，须新建 Namespace、核对实时状态，并重新读取新 Deployment 的修订号。
- 下次学习方向：课程观看仍为 P33，第六章 Service，S1 首答尚未提交，待用户选择继续时接回；不因本轮实验结束自动恢复新考试或将 Service 记为已掌握。旧 lab-web 镜像故障不属本次清理，仍单独保留待处理边界。
- 记录与同步：实际学习时长未知，未将 VM／Pod AGE、跨日或助手等待计作学习时长，继续暂存、不创建满半小时正式记录。此次资源验收与主题记录完成后满足 Windows 主题收尾 checkpoint／固定 SHA 专用会话派单条件；本地保存、本地提交、请求交接、远端上传按工具实际结果区分，不等待专用会话网络，也不承诺关闭后补记。

### 4.81 2026-12-13：用户选择补习 Deployment 回滚基础命令

- 用户原意：“继续给我一些关于回滚的基础命令，我对这一块还是不够熟悉”。这是已完成实操后的主动巩固请求，不将既有证据取消，也不认定已掌握熟练操作。
- 依据本地记录接续；本地 status 为 clean、ahead_cached=0、behind_cached=0、remote_checked=false，未在本轮核对远端。没有遗留待交接变化，不重复派单。本轮仅保存新讲解记录，不因一次答疑触发 checkpoint／网络上传。
- 版本与边界：针对实际 Kubernetes／kubectl v1.22.2，已核对官方 release-1.22 Deployment 文档及命令参考。上次 Namespace 已删除，本轮不连接节点、不重建实验、不执行回滚。以下统一设为书面示例：master 上 kubectl 操作假设存在的 rollback-lab/web，容器名 nginx，副本数 2；修订 1 须经 history 详情查证为目标健康模板，不能认定历史真实实验的 v1 就是修订 1。
- 核心顺序：列出保留修订 → 查看目标模板 → 选择回滚方式 → 等待发布完成 → 查看对象并核对业务响应。示例命令如下（非实际执行记录）：

```bash
# 只读：查看保留修订；CHANGE-CAUSE 为 <none> 不代表没有历史
kubectl rollout history deployment/web -n rollback-lab

# 只读：查看修订 1 的 Pod 模板，核对镜像、环境变量、启动参数
kubectl rollout history deployment/web -n rollback-lab --revision=1

# 变更：回到上一个修订，不自动挑选最后一个健康修订
kubectl rollout undo deployment/web -n rollback-lab

# 变更：明确指定目标修订；与上一条是两种选择，勿当成连续步骤执行
kubectl rollout undo deployment/web -n rollback-lab --to-revision=1

# 只读等待：回滚请求返回 rolled back 不等于 Pod 发布已完成
kubectl rollout status deployment/web -n rollback-lab --timeout=120s

# 只读：查看 Deployment、RS、Pod 的实际状态及当前 Pod IP
kubectl get deployment,rs,pods -n rollback-lab -o wide
```

- 参数拆解：deployment 是资源类型、web 是对象名、-n 指 Namespace。history 的 --revision 用来查看，undo 的 --to-revision 用来回滚；不混用。若目标模板为 APP_VERSION=v1，需在 history 详情核对，回滚后还须访问当前两 Pod 的页面验证 demo version=v1，不能仅凭 Ready／HTTP 200 判断演示版本。
- 常见边界：回滚恢复 .spec.template，不恢复副本数、独立 Service／ConfigMap 内容或数据库；回滚后修订号通常继续递增，业务回 v1 不等于修订号回 1。undo 不修改 master 源 YAML，后续 apply 仍以该文件为准，需要同步期望模板；--timeout 是结束客户端等待，不是取消回滚或自动恢复。历史依赖保留的 RS，删除实验后无法直接使用旧修订。
- 官方来源：[v1.22 Deployment 文档](https://raw.githubusercontent.com/kubernetes/website/release-1.22/content/en/docs/concepts/workloads/controllers/deployment.md)、[history 命令参考](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_rollout/kubectl_rollout_history/)、[status 命令参考](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_rollout/kubectl_rollout_status/)。仅使用已核对的基础命令，未引入新版专有参数。
- 状态：已讲解、待用户反馈或后续练习；没有布置考试，不生成作答模板，不记实操通过或新增技能等级。观看仍 P33，S1 Service 继续待答、暂缓；实际学习时长未知，不生成正式记录。

### 4.82 2026-12-13：用户进入回滚巩固实操，布置 RB0 健康基线

- 用户原意：希望获得操作场景并在自己集群实操，明确目前 Windows 集群已启动。属于本轮用户亲手实验授权；助手不因此代连 SSH 或执行集群变更。集群“已启动”为用户报告，实际版本、节点与新对象状态仍需原始输出。
- 依据本地学习记录及已核对的官方 release-1.22 Deployment 文档接续，远端本轮未核对。status 为 dirty、未暂存，改动是本会话上一轮 4.81 的学习记录，不属于新会话遗留；不重复 checkpoint／派单，也不做网络同步。
- 目标与分批安排：RB0 创建健康的两副本 v1，记录修订及两个页面；RB1 通过 APP_VERSION=bad 模拟启动配置错误，收集日志、RS／Pod 和发布状态，再由用户练习默认 undo 及验收；RB2 在健康 v1 基础上依次发布 v2、v3，再查 history 选择 v1 对应修订，练习显式 --to-revision。RB1／RB2 目前仅说明场景，尚未发故障注入步骤，不计作待答考试或已执行。
- 本轮只布置 RB0，执行位置 master。先 kubectl version --short、kubectl get nodes -o wide、kubectl get namespace k8s-lab-rollback-20261213。版本预期仍 v1.22.2、三节点 Ready、新 Namespace 应 NotFound；版本变化、节点异常或目标 Namespace 已存在时保留输出并先反馈，不覆盖已有实验。满足前提后创建该 Namespace。
- 在 master 新建目录 /root/k8s-labs/rollback-20261213，以 vim 创建 web-deployment.yaml；不改上轮已保留的源文件或 default 资源。Deployment 为 apps/v1、web、Namespace=k8s-lab-rollback-20261213、replicas=2、revisionHistoryLimit=10、selector／Pod label app=rollback-web；RollingUpdate 使用 maxSurge=1、maxUnavailable=0。
- 容器名 nginx，沿用已实测镜像 registry.aliyuncs.com/k8sxio/nginx@sha256:f49a843c290594dcf4d193535d1f4ba8af7d56cea2cf79d1e9554f077f1e7aaa、IfNotPresent。env APP_VERSION=v1；command=[/bin/sh,-c]，args 依次 set -eu；若 APP_VERSION=bad 则向 stderr 输出 Invalid APP_VERSION=bad 并 exit 1；否则 printf 'demo version=%s\n' "$APP_VERSION" > /var/www/html/index.html；exec nginx。bad 分支是本轮显式加入的故障模拟；沿用已验证的服务目录和前台设置，避免重复旧示例错误。
- readinessProbe 使用 httpGet path=/ port=80、initialDelaySeconds=2、periodSeconds=3；containerPort=80；requests cpu=50m/memory=64Mi、limits cpu=200m/memory=128Mi。无新 Service，通过实时 Pod IP 从 master 访问页面。不会借 default NodePort 30255 验证此实验。
- RB0b 创建与查询：kubectl apply --dry-run=server -f web-deployment.yaml 通过后再 apply；kubectl rollout status deployment/web -n k8s-lab-rollback-20261213 --timeout=120s；kubectl get deployment,rs,pods -n k8s-lab-rollback-20261213 -o wide；kubectl rollout history deployment/web -n k8s-lab-rollback-20261213。期望 Deployment 2/2 且两 Pod 各 1/1，实际修订以输出为准，不预设为上轮 revision 6。出现失败或超时保留现象和日志，不删除重建或重复 apply 掩盖取证。
- RB0c 业务验收：给出 master Bash for 循环，用 kubectl get pods -l app=rollback-web 的实时 status.podIP 逐个 curl -fsS --connect-timeout 3 --max-time 5 http://$pod_ip/；期望各返回 demo version=v1。用户回填 RB0a 前置输出、RB0b 发布／对象／历史输出、RB0c 两个页面结果的空白模板。
- 状态：全部待执行／待证据，仅为指导实验，不是正式章末评估，不新增熟练度／等级。观看仍 P33，S1 Service 暂缓；上轮实操帮助边界和实际清理证据保留。实际学习时长未知，不生成正式记录。
- 来源：[v1.22 Deployment 官方文档](https://raw.githubusercontent.com/kubernetes/website/release-1.22/content/en/docs/concepts/workloads/controllers/deployment.md)，已核对模板修订、RollingUpdate 参数与回滚机制；本轮未升级集群。

### 4.83 2026-12-13：用户确认实操默认只给必要信息和要求

- 用户原意：“在我进行实操的时候，只需要提供必要的信息和要求给我即可，具体的命令可以不提供给我，方便我自己去操作这些命令进行熟悉”。已更新 AGENTS.md 第 2 节与 PROFILE.md，作为长期实操教学偏好。
- 后续默认给完整且必要的场景、适用版本、对象／参数、目标和验收要求；具体命令由用户自行组织，不主动给待练操作的命令或脚本。用户需要提示时按需给思路，明确需要具体命令时再提供；必要起始配置可作题设，不提前提供待练步骤的解法。已有考核的完整背景、题号与空白模板约定保留。
- 本次仅确认教学方式，不追加题目、不考核、不要求立即提交额外输出。RB0 仍待用户实际结果，前轮提供命令／YAML 的历史保留；之后即使执行成功，也不将这些已获示例的步骤标为完全无提示独立完成。RB1／RB2 尚未布置具体操作。
- 课程仍 P33、S1 暂缓、实际学习时长未知；本地保存，不因偏好确认单独触发提交／上传，不生成正式学习记录或能力等级。

### 4.84 2026-12-13：按新偏好重布 RB0，仅提供必要参数和验收标准

- 用户明确要求按只给必要参数、要求和验收标准的方式重新布置 RB0，自行组织命令。本轮重述完整题设，不给操作命令、完整 YAML、启动脚本或循环；不借用“提示”提前给出解法，不引入新故障或考题。
- RB0 目标和参数沿用 4.82：master 执行，实际版本参考 v1.22.2；独立 Namespace=k8s-lab-rollback-20261213；Deployment=web、2 副本、app=rollback-web、容器=nginx，固定摘要镜像和 IfNotPresent 不变。APP_VERSION=v1，监听 80；RollingUpdate maxSurge=1／maxUnavailable=0；revisionHistoryLimit=10；HTTP readiness /:80、初始延迟 2 秒／周期 3 秒；requests=50m／64Mi、limits=200m／128Mi。源清单路径 /root/k8s-labs/rollback-20261213/web-deployment.yaml。
- 启动行为仅用文字定义：APP_VERSION=bad 时打印 Invalid APP_VERSION=bad 并退出码 1；正常值生成 /var/www/html/index.html，内容 demo version=<APP_VERSION>，然后 Nginx 持续前台运行，兼容镜像已有前台配置。当前只运行 v1，不注入 bad、不发布 v2；这段需求是后续 RB1 故障模拟的前置条件，启动脚本由用户自己组织。
- RB0a 核实实际客户端／服务端版本、master／node1／node2 的 Ready 状态和目标 Namespace 是否存在。若已按上轮开始创建，直接核对并验收，不删除重来；异常或同名对象用途冲突时先回传证据。范围限本轮独立实验对象，不把上轮旧修订当成当前修订。
- RB0b 验收：配置校验通过，发布完成；Deployment 的 READY=2/2、UP-TO-DATE=2、AVAILABLE=2；当前运行的两 Pod 各 Running／1/1；记录当前 v1 对应的实际修订号，不预填 1；保留 RS／Pod 的实际状态。提交使用的清单、组织的命令及输出，便于核查启动行为和参数。
- RB0c 验收：从 master 直接访问当前两个 Pod 各自 IP 的 80 端口根路径，两者均 HTTP 200 且响应体 demo version=v1；不以欢迎页或单个 Pod 成功代替双副本页面证据。保留两 Pod 名／IP 与各自访问结果。
- 消息末尾按 RB0a／b／c 顺序附空白回填模板，含必要的命令、实际输出、v1 实际修订及两页面结果，不预填答案。仍待用户实际操作，不记新通过、独立能力或等级；4.82 早先已给过示例的帮助历史保留。观看 P33、S1 暂缓、时长未知；本轮本地保存，不触发提交／网络同步。

### 4.85 2026-12-13：用户授权只读检查，RB0 健康基线验收通过

- 用户明确说“你可以访问集群进行检查”。助手通过已配置 vm01（master）SSH 只读查看实际版本、节点、指定 Namespace／Deployment／RS／Pod／Service、源清单、发布状态及历史，并从 master HTTP GET 两个 Pod；未代建、改文件、apply、回滚或注入 bad。只读验收授权不扩为代操作后续实验。
- RB0a 通过：客户端／服务端实际均 v1.22.2，master／node1／node2 均 Ready，运行时 containerd 1.5.5；目标 Namespace=k8s-lab-rollback-20261213 为 Active。只确认本次范围，不扩大为全局 DNS／网络或其他旧实验健康。
- RB0b 通过：apps/v1 Deployment web，UID=3bf139a5-b425-4455-9850-246f0357a889，generation=observedGeneration=1，实际 revision=1；replicas／updatedReplicas／readyReplicas／availableReplicas 均 2，发布状态成功。history 当前仅修订 1，CHANGE-CAUSE=<none>，这是当前新实验的健康 v1 修订，不是上轮已删除 Deployment 的旧修订。
- 实际 RS=web-74b5c8759b，DESIRED／CURRENT／READY 均 2。Pod web-74b5c8759b-224g8（UID=81462adc-b60d-48ce-bf58-a47c5bb82bdc，10.244.2.12）及 web-74b5c8759b-z66zc（UID=3bd8483e-3690-4223-a941-ee05d5b71ed8，10.244.2.11）均在 node2，Running／1/1、restartCount=0，ownerReferences 指向该 RS；本轮无逐节点分散要求，不因同节点判失败。
- 已核对集群 Pod 模板及 /root/k8s-labs/rollback-20261213/web-deployment.yaml：容器 nginx、固定摘要镜像 registry.aliyuncs.com/k8sxio/nginx@sha256:f49a843c290594dcf4d193535d1f4ba8af7d56cea2cf79d1e9554f077f1e7aaa、IfNotPresent；APP_VERSION=v1、selector／Pod label app=rollback-web、80 端口、RollingUpdate maxSurge=1／maxUnavailable=0、historyLimit=10、HTTP readiness /:80／delay 2 秒／period 3 秒、requests=50m／64Mi、limits=200m／128Mi 均符合题设。
- 启动行为核对：shell 脚本使用 set -e，bad 时输出 Invalid APP_VERSION=bad 到 stderr 后 exit 1；正常时创建 /var/www/html、按变量生成 index.html，exec nginx。增加 mkdir 不影响题设，未将与早期示例 set -eu 的形式差异判错。bad 分支只检查了配置，没有实际触发，因此不能记 RB1 故障注入或恢复已完成。
- RB0c 通过：master 分别访问 http://10.244.2.12/ 与 http://10.244.2.11/，两次 curl 均 exit 0、HTTP 200、响应体 demo version=v1。页面内容与 env 一致，不是上轮的默认欢迎页。当前没有实验 Service，未用 default NodePort 30255 替代验收。
- 检查中一条 get 请求把资源参数误写成 web,pods，出现该错误对象名的 NotFound；助手已更正为 deployments,pods 并成功读取实际对象。这是助手只读查询语法错误，不是 web 缺失，不应记录为集群故障或要求用户修复。
- 证据边界：确认用户准备后的实际配置和运行结果符合 RB0；部署本身不是本轮助手代做。用户亲手执行的完整命令／创建过程未提供，不能据助手检查推定用户已独立熟练查询或部署；此前已提供示例的帮助历史保留，不新增章末等级。
- 后续优先 RB1：当前健康目标修订=1；后续可用 APP_VERSION=bad 形成失败更新，先取证再练习回滚及验收，按用户偏好只给必要题设和要求。本轮仅报告 RB0 检查结果，不追加新题／故障操作；RB1、RB2 均未开始。资源保留，旧 lab-web 故障不属本次检查。
- 记录：观看仍 P33，S1 Service 暂缓；实际学习时长未知，暂存而不形成满半小时正式记录。RB0 是本轮回滚巩固的基线检查，RB1／RB2 未完成，不据一次基线通过判整个主题收尾；本轮仅保存本地，不提交／派单。

### 4.86 2026-12-13：授权 history 辅助复核，解释 curl Pod_IP 的适用范围

- 用户原意：后续检查其实际操作时，可以通过 history 看具体命令并指出不规范之处；自述刚刚用 curl pod_ip 访问 Nginx，询问这样是否不规范。已保存到 AGENTS.md 第 2 节与 PROFILE.md，属于明确的实验相关历史只读查看授权，不扩为代操作或无关历史检查。
- 助手只读检查 master：curl 实际版本 7.29.0；/root/.bash_history 可读，mtime=2026-12-13 11:29:41 +0800。服务器无 rg，使用 awk 筛选最近 300 行，仅匹配本次 Namespace／目录或两个已知 Pod IP，结果为空。没有输出其他无关历史，没有修改 history、Shell 配置或用户活动终端，也没有尝试读取其他进程内存。
- 证据限制：新的独立 SSH 会话不能直接读取用户活动 Shell 尚未落盘的内存历史；本次空匹配只能说明这段已保存历史中未见匹配项，不能证明用户没有执行，也不能据此对完整操作过程作具体评价。不凭文件 mtime 推算学习时长。后续在可见时结合相关历史、对象和输出复核；历史本身不记录 HTTP 响应、退出码或是否独立完成。
- curl 答疑：在本次 IPv4、HTTP、80 端口、根路径的前提下，省略协议的 curl Pod_IP 是合法常见的快速查看方式，curl 会使用 HTTP，HTTP 默认端口 80、路径 /。正式记录可显式写出 URL 的 http:// 与根路径以提升清晰度，80 是默认端口，不必为了规范强制补写。
- 验收完整性：裸 curl 主要展示响应体，不直接展示 HTTP 状态；默认 HTTP 4xx／5xx 也不一定使 curl 返回非零。因此“页面有输出”或“退出状态为 0”不能单独证明 HTTP 200。正式验收应同时保留状态码和预期内容，重复／脚本探测可增加连接与总耗时限制、合适的 HTTP 失败判定。不将这些增强选项当成手工临时访问的强制规范，不批评正常简写。
- 范围边界：用当前 Pod IP 逐个验证副本符合 RB0，但只证明相应 Pod 的响应；Pod 更换后需核对新 IP，也不能凭此认定 Service 入口链路已验收。未布置额外 Service 考核。
- 本轮只评述用户描述的 curl 形式，未声称已从 history 看到实际 curl 行；不主动提供下一道实操的现成命令。可给访问 URL 的说明，具体实验命令仍由用户组织。上一轮助手实测的两个 HTTP 200／v1 仍有效，RB0 通过结论不撤回，RB1／RB2 尚未执行。
- 官方依据：[curl 手册](https://curl.se/docs/manpage.html) 的无协议 URL、HTTP 错误处理说明；[GNU Bash 手册](https://www.gnu.org/software/bash/manual/bash.pdf) 的历史持久化说明。实际学习时长未知，本地保存，不创建正式记录或新增等级，也不因本次答疑提交／派单。

### 4.87 2026-12-13：询问及时共享历史的方法，提供当前终端自动追加方案

- 用户引用 4.86 中“新命令可能尚在当前终端内存、SSH 不共享该历史”的说明，询问能否方便助手及时看到操作内容。回答对应批注 id=22145645-2414-4f60-aedd-313fee606a64。
- 已只读核对 master：Bash 4.2.46；/root/.bashrc 读取 /etc/bashrc，/root/.bash_profile 读取 ~/.bashrc；/etc/bashrc 的交互分支已开启 histappend，初始化时执行一次 history -a，PROMPT_COMMAND 按终端类型负责标题／提示符逻辑。/etc/profile 设 HISTSIZE=1000、HISTCONTROL=ignoredups 或 ignoreboth。没有修改这些文件；配置文件检查不等于读取了用户活动终端当前的所有变量。
- 推荐先在用户正在操作的 master 终端临时启用：开启 histappend，保留原 PROMPT_COMMAND 并以换行分隔追加 history -a，再主动 history -a 一次追加已有新记录。使用 Bash 4.2 支持的字符串形式，不用新版数组型提示符钩子，不直接覆盖已有提示符设置。
- 提供的当前终端设置为以下三行（是历史可见性设置，不是 RB1／RB2 的操作解答；助手未在用户活动 Shell 代执行）：

```bash
shopt -s histappend
PROMPT_COMMAND="${PROMPT_COMMAND-}"$'\n''history -a'
history -a
```

- 预期效果：用户在该 Shell 回到下一个主提示符时，新增且未被历史过滤的命令追加到历史文件（默认 /root/.bash_history）；用户请助手检查时，独立 SSH 可只读查看相关片段，无需每次退出 SSH。长命令尚未返回提示符时不是逐键实时记录；历史仍不包含输出、完整退出状态或 vim 内编辑内容，验收继续结合日志、源文件和实际对象。
- 生效范围明确为当前 Shell；其他已打开终端不自动继承，重连后也不自动保留。本轮没有修改 ~/.bashrc 或安装守护／监控任务，没有声称实时主动监视。长期持久化可另按用户需要处理，尚未实施或认定完成。
- 验证待证：用户在当前终端设置后再执行本实验相关操作，届时可检查历史文件中是否出现该片段。当前不声称共享已启用、旧操作已可见或已复核具体命令；history 未记录的命令也不能判为没执行。
- 依据：[GNU Bash 手册](https://www.gnu.org/software/bash/manual/bash.pdf) 的 PROMPT_COMMAND、histappend 和 history -a 说明，并核对 master 本机 help history。RB0 通过保持，RB1／RB2 尚未开始，观看 P33、S1 暂缓；实际时长未知，本地暂存，不触发提交／派单。

### 4.88 2026-12-13：历史已可读，获授权永久配置 master/root 自动保存

- 用户明确要求检查当前是否可读其命令，并代为永久配置 master 的 history 自动保存，重连后生效、保留原提示符。本轮授权限 master/root 的历史设置，不扩为代操作 RB1／RB2 或修改其他节点。
- 当前可读证据：/root/.bash_history 的 mtime=2026-12-13 16:15:01 +0800；本轮相关筛选可见 Namespace 创建、实验目录操作、Pod／Deployment 查询、curl 10.244.2.12 和上一轮临时自动保存三行设置。历史现已可读，不再是 4.86 的空匹配；历史没有输出／退出码，不推定每条成功或用户已亲自验收两个 Pod。
- 相关片段也有相似实验目录的 rm／rm -rf，缺少当时工作目录及输出，本轮不臆测其绝对目标、是否成功或造成损害，不据此判操作事故。后续可在确认上下文后复盘空目录清理习惯。
- 变更基线：/root/.bashrc 原 338 字节、root:root／0644，SHA-256=4fb1e69f2cb4463e8a1f86bfe583c014fe5cf67d3bc94451b01ab449caa508a4；含既有别名、系统 bashrc、Maven PATH 与命令补全。/root/.bash_profile 已读取 ~/.bashrc；系统 histappend 和终端类型对应的 PROMPT_COMMAND 原样保留。
- 实际备份：/root/.bashrc.before-history-autosave-20261213.LsStEv，保留原权限及内容。再次核对原文件哈希后，用无插件、无交换文件、不写 viminfo 的 vim Ex 模式只在末尾追加以下配置，临时片段已删除：

```bash
# BEGIN k8s-lab history autosave
# Append new interactive commands before each prompt; keep existing prompt hooks.
if [[ $- == *i* ]]; then
    shopt -s histappend
    case $'\n'"${PROMPT_COMMAND-}"$'\n' in
        *$'\n''history -a'$'\n'*) ;;
        *) PROMPT_COMMAND="${PROMPT_COMMAND-}"$'\n''history -a' ;;
    esac
fi
# END k8s-lab history autosave
```

- 配置只在交互式 Bash 启用追加，在原 PROMPT_COMMAND 后追加独立 history -a 行，已有该行则不重复添加；不改 PS1、不清空或覆盖历史，不改原 HISTSIZE／HISTCONTROL，不强行把其他会话历史读入当前内存。
- 修改后 .bashrc 为 693 字节、root:root／0644，SHA-256=107423ea061094e2846cd6bff963b4f079e3a50341ddcefb5d0f3c6e53b73c8e；原内容逐字节保留为前缀。.bash_profile 哈希仍为 173704a195292bed3d32ebaff5ace8810f7d02e986c43c0cb514d173dc4b2d5c；系统 /etc/bashrc、/etc/profile 未修改。
- 实际验证均通过：bash -n；原内容与标记唯一性；独立交互 Shell 中保留原 PROMPT_COMMAND／PS1，保留自定义带注释钩子，重复加载不重复追加；新建带 PTY 的交互登录 Bash，走现有登录加载链路，执行独特测试命令后，在该 Shell 尚未退出时从历史文件读到该命令。
- 验证隔离：提示符检查使用 HISTFILE=/dev/null，登录测试使用独立临时 HISTFILE；测试命令未混入真实历史，测试 Shell 已退出，临时历史已删除。验证的是新交互登录 Shell，不冒称用户已手动断开重连实测。
- 生效范围：master 的 root 用户新建／重连的交互 Bash。永久配置不远程改写其他运行中 Shell 的变量；用户此前临时设置仍可用于当前会话。后续在用户要求检查时读取本实验相关历史，不是常驻监视，不记录输出、退出码或 vim 编辑内容，也不绕过原历史过滤。
- 回退：可用 vim 删除 BEGIN／END k8s-lab history autosave 追加段，保留其他后续修改；确认此后无新变更时也可恢复所列备份。文件恢复影响后续加载，新开会话恢复旧设置；本轮未回退。
- 这是助手获授权完成的环境配置，不计用户独立 K8s 实操或学习时长；未改工作负载。RB0 保持通过，RB1／RB2 未开始，P33／S1 状态不变。主题仍在进行，本轮仅本地保存、不 checkpoint／派单；时长未知，不生成正式记录。原理参考 GNU Bash 官方手册的启动文件、PROMPT_COMMAND 和 history -a，并以实际 Bash 4.2 验证。

### 4.89 2026-12-13：布置 RB1 错误配置更新后的回滚，待用户实操

- 用户明确要求继续布置 RB1，只给必要参数和验收标准，命令自己组织，完成后再结合 history 与集群状态检查。遵守新版 AGENTS.md；本轮不连集群、不读取其未完成操作、不注入故障或代回滚。所述健康状态仅引用 4.85 验收快照，用户需操作前核对。
- 完整题设：master 操作，Kubernetes v1.22.2；Namespace=k8s-lab-rollback-20261213，Deployment=web，容器=nginx，标签 app=rollback-web，replicas=2；RollingUpdate maxSurge=1／maxUnavailable=0，HTTP 80 根路径。上次健康 APP_VERSION=v1、实际修订 1，两个 Pod 页面正确。已有脚本在变量为 bad 时输出 Invalid APP_VERSION=bad 到 stderr 并 exit 1；镜像、脚本、探针、策略和副本数保持题设配置。
- RB1a 发布错误配置：先核实健康基线并记录 Deployment UID 与 v1 实际修订，再仅将容器 APP_VERSION 从 v1 改为 bad 并发布一次配置变更。不要求具体命令或提供 YAML；若现状与基线不符先反馈。记录失败版本的实际修订号。
- RB1b 先取证：保存发布状态、新旧 RS／Pod、故障容器退出原因和退出码、相关日志；明确故障日志应匹配 Invalid APP_VERSION=bad、退出码 1。发布等待上限 60 秒，预期不能完成，不将客户端超时当成已取消更新或自动回滚。记录旧 v1 Pod 是否仍能提供页面；不要求某个瞬态 STATUS 字符串必须一直显示 CrashLoopBackOff，也不能只凭 Deployment READY=2/2 判更新完成。
- 故障期证据需在回滚前保留：history 记录命令但不记录输出，回滚后故障 Pod 可能已消失，助手不能仅凭最终健康状态补造故障链。该要求用于后续真实复核，不是让用户重复抄写全部正常输出。
- RB1c 通过版本回滚机制恢复上一个健康修订，本题不指定目标修订号，为 RB2 指定修订练习留出区别。保留同一 Deployment UID 和历史；恢复动作不能仅以手改变量或删除重建替代。
- 最终验收：Pod 模板 APP_VERSION=v1；发布完成，Deployment READY=2/2、UP-TO-DATE=2、AVAILABLE=2；健康 RS 目标 2、失败 RS 目标 0，最终两个运行 Pod 均 Running／1/1；从 master 分别访问当前两 Pod 的 HTTP 80 根路径，均 200 且 demo version=v1；记录回滚后的实际当前修订，不预填或要求仍为 1，也不要求 Pod 必须重建。
- 源清单一致性：若修改 /root/k8s-labs/rollback-20261213/web-deployment.yaml 制造故障，结束时把文件期望版本同步回 v1，并核对其与恢复后模板的关键配置，避免后续再次发布 bad；不以重新发布文件代替本题回滚，不要求无意义重复发布。保留实验资源，RB2 仍需使用。
- 消息末附 RB1a／b／c 空白回填模板，覆盖基线 UID／健康修订、错误修订、故障期证据和仍可服务情况、恢复状态／当前修订／两页面／源文件状态。用户可说明“已完成，请检查”，但关键故障输出仍需保留；完成后助手按授权只读结合相关 history 和实时状态复核。
- 来源：已核对官方 release-1.22 Deployment 文档的模板变更、RollingUpdate 和回滚机制。当前仅布置实操，尚无本轮执行或成功证据，不赋等级，不据已教过命令记为首次无提示独立表现。观看 P33、S1 暂缓，时长未知，本轮仅本地暂存，不 checkpoint／派单。

### 4.90 2026-12-13：解释 CHANGE-CAUSE 与发布规范，RB1 可选说明

- 用户询问“规范的操作里面是否需要写 CHANGE-CAUSE”。本轮为 RB1 进行前的直接答疑，不自动加考或改变原有实操完成度；未连接或修改集群。
- 已核对 Kubernetes 官方 release-1.22 Deployment 文档和现行官方发布教程：CHANGE-CAUSE 是历史列表的变更说明，来自 Deployment 的 kubernetes.io/change-cause 注解，不是必填字段；显示 <none> 不代表没有历史，也不阻止滚动更新或回滚。
- 工作建议与平台要求分开：发布时建议记录改了什么、为什么，以及适用的工单／Git 提交或发布标识；是否强制取决于团队规范／流水线约束。该可修改说明只作辅助线索，不替代具体模板检查或可靠的发布记录。
- 位置与操作边界：使用 Deployment 顶层 metadata.annotations 中的 kubernetes.io/change-cause；若通过源清单发布，建议与模板变更在同一次提交中一并记录。不为了补说明去修改 spec.template.metadata.annotations；后者属于 Pod 模板变化，会触发额外发布／修订，影响本题对回滚历史的观察。
- RB1 补充明确为可选：允许在顶层新增变更说明，例如“RB1 模拟错误配置：APP_VERSION 从 v1 改为 bad”；不是新增必做项，不因现有 <none> 要求重建或重做基线。其余故障注入、先取证和版本回滚验收要求保持，不把说明文字当成成功证据。没有提供命令／脚本。
- 来源：[v1.22 Deployment 文档](https://raw.githubusercontent.com/kubernetes/website/release-1.22/content/en/docs/concepts/workloads/controllers/deployment.md)、[官方更新教程](https://kubernetes.io/docs/tasks/run-application/update-deployment-rolling/)。知识点状态：已解释、未单独验证用户理解；RB1 仍无完成报告，P33／S1 不变、时长未知，本地保存，不 checkpoint／派单。

### 4.91 2026-12-13：RB1 错误版本已发布，回滚前故障现场核对通过

- 用户报告已 apply 新 Deployment，要求检查是否满足回滚前要求。助手仅通过 master/vm01 只读查看指定 Namespace 的 Deployment／RS／Pod JSON、源清单、history、发布状态、故障日志／事件及两个旧 Pod 页面；未修改对象或代回滚。
- 范围与身份：k8s-lab-rollback-20261213/web，Deployment UID 仍为 3bf139a5-b425-4455-9850-246f0357a889，与 RB0 相同；generation=observedGeneration=2，当前实际修订 2，replicas=2。源文件 /root/k8s-labs/rollback-20261213/web-deployment.yaml 中 APP_VERSION=bad，与当前模板一致。
- 变更核查：比较健康 RS 与失败 RS 的 Pod 模板并排除控制器生成的 pod-template-hash，唯一差异为 spec.containers.0.env.0.value 从 v1 改为 bad；镜像、脚本、readiness、资源、更新策略等保持。顶层 CHANGE-CAUSE 尚为空，history 显示 1／2 均 <none>；4.90 已明确可选，不据此判失败或要求补发。
- 健康 RS：web-74b5c8759b，UID=bed75f20-af4e-48b5-9877-244a8ccb722e，修订 1、APP_VERSION=v1、目标／当前／Ready=2。旧 Pod web-74b5c8759b-224g8（10.244.2.12）及 web-74b5c8759b-z66zc（10.244.2.11）UID 均与 RB0 相同，Running／1/1、重启 0，位于 node2。
- 失败 RS：web-5fcdb4bcbb，UID=8792a7c0-3134-4a5b-b202-6f0e674daea2，修订 2、APP_VERSION=bad，目标／当前=1、Ready=0。故障 Pod web-5fcdb4bcbb-cwtp5，UID=a4b7a8cb-2a28-4665-9f11-d9d847dfd6d7，10.244.2.13，node2；API phase=Running，但容器 waiting.reason=CrashLoopBackOff、Ready=False，快照 restartCount=6。不能把 Pod phase Running 当作容器可服务。
- 故障容器 lastState.terminated.reason=Error、exitCode=1。上一次实例日志原文：

```text
2026-12-13T16:48:24.599034242+08:00 Invalid APP_VERSION=bad
```

- 事件包含镜像已在节点、Created／Started 和 Warning BackOff，没有把本例误归类为拉镜像失败；脚本的 bad 分支实际触发，符合题设故障机制。
- 发布未完成：Deployment 状态 actual replicas=3、updatedReplicas=1、readyReplicas=2、availableReplicas=2、unavailableReplicas=1；当时 Progressing=True／ReplicaSetUpdated，仅表示进行中，不是发布完成。助手设置 5 秒的只读 rollout status 等待，输出 1 out of 2 new replicas have been updated，随后 timeout、exit 1；这是助手检查的 5 秒等待，不冒称用户执行过题设 60 秒等待，也不是自动取消或回滚。
- 旧副本业务检查：master 分别 HTTP GET 10.244.2.12／10.244.2.11，两者均 exit 0、HTTP 200、demo version=v1。maxUnavailable=0、maxSurge=1 下观察到两个旧健康副本加一个新故障副本；因此 Deployment READY=2/2 仍不足以证明本次新模板更新完成。
- 用户可见命令链：编辑清单，发布前查看 history，apply，发布后查看 history，查询 Pod／Deployment／RS，并 describe 该 Namespace 的 Pod。Namespace 指定正确，多资源查询有效；describe 未限定对象名会查看该 Namespace 的全部 Pod，合法但定位单个故障时可更聚焦。相对路径 apply 也合法，本次源文件与实际变更吻合，不把简写或相对路径自动判不规范。
- 帮助与证据边界：本轮相关历史暂未见新 Namespace 的 logs 或限时 rollout status；仅旧已删除实验有 status 历史，不能混用。不能据历史缺失断言未做，但用户独立取得这些证据尚无完整证明。故障日志／退出码／发布等待及双旧副本 HTTP 由助手补查，已在本节保存，不能记为用户独立完成全套取证。
- 结论：当前集群故障现场符合 RB1 回滚前场景，变更发布结果可核验；完整 RB1 尚未通过，等待用户执行 RB1c。健康可恢复模板为前一修订 1；后续仍由用户使用版本回滚，不指定编号，保留 UID／历史；恢复后验收两副本、失败 RS 缩至 0、两个页面及实际新修订。源清单目前 bad，结束时须同步回 v1，不能用重新发布清单代替回滚。
- 本轮仅状态复核与反馈，不追加概念考核或提前提供回滚命令。RB2 后续开展，P33／S1 状态不变，实际学习时长未知；本地暂存、不 checkpoint／派单，不因预检通过判主题收尾。

### 4.92 2026-12-13：解释新 Pod CrashLoopBackOff 是 RB1 预期故障

- 用户贴出 web-5fcdb4bcbb-cwtp5 为 0/1、CrashLoopBackOff、重启 7 的列表，询问 apply 后是否出现未正常运行的 Pod，要求查看。助手只读复查对象状态、故障 Pod JSON 和上次实例日志，没有改配置、删 Pod 或回滚。
- 实际复查：故障 Pod 仍 APP_VERSION=bad，容器 waiting.reason=CrashLoopBackOff、ready=false、restartCount=7；上次退出 Error／exitCode=1，日志为 2026-12-13T16:53:33.593586763+08:00 Invalid APP_VERSION=bad。没有发现新的不同故障机制。
- 当时 Deployment READY=2/2、UP-TO-DATE=1、AVAILABLE=2；失败 RS web-5fcdb4bcbb 目标／当前 1、Ready 0；健康 RS web-74b5c8759b 目标／当前／Ready 2，原两个 Pod 仍 Running／1/1、重启 0。本轮没有重复 HTTP 检查；上一轮两旧 Pod 的 HTTP 200／v1 证据见 4.91，不冒称本轮再次访问。
- 解释：用户观察到新版本未就绪是正确的；这是 RB1 有意发布 APP_VERSION=bad 的预期效果，不据此判 apply 命令写错。apply 更新原 Deployment 的期望模板，控制器据新模板创建 RS／Pod；配置提交成功不等于新容器能正常启动或滚动发布完成。
- 故障链：bad 环境变量触发已有启动脚本的错误分支，打印日志后主动 exit 1；在 Deployment Pod 的 Always 重启策略下由 kubelet 重启容器，连续失败进入退避。CrashLoopBackOff 描述重启等待状态，不把本例说成容器从未创建或镜像拉取失败。
- 两旧健康副本与一个新失败副本并存符合 maxSurge=1／maxUnavailable=0；更新未完成时旧副本仍保留。这不是要求用户修复实验脚本的新问题，下一步仍为原定 RB1c 版本回滚，助手不代执行或主动给命令。
- 仅答疑与现场复查，尚无用户独立复述或回滚结果；保留历史已答对的重启／退避证据，不因提问推定遗忘、降级或重开测试。观看 P33，S1 暂缓，实际学习时长未知，本地暂存、不提交／派单。

### 4.93 2026-12-13：用户已回滚成功，源清单待同步；补充更新故障排查流程

- 用户要求检查当前回滚操作和状态是否正确，并询问以后更新 Deployment 后 Pod 运行异常如何排查。助手只读查看 live Deployment／RS／Pod、history、源文件、发布状态与两个当前页面，未代回滚、编辑源文件或变更资源。
- 用户可见命令链：故障期查看发布状态、对象和历史；使用 rollout undo 并显式 --to-revision=1；随后 rollout status 带 --timeout=30s，并查询 Pod／RS／Deployment。Namespace 指定正确，回滚目标为已核对的健康模板，操作有效；该记录可与实时恢复结果互证，不仅凭 history 判成功。
- 题设覆盖如实区分：4.89 的 RB1c 原要求默认回到上一修订而不指定编号，实际使用的是指定修订回滚。这个写法本身正确，不判命令不规范，但默认分支尚未覆盖；可留后续新场景练习，不为形式要求立刻对当前健康对象再执行回滚。当前上一修订 2 是 bad，不能把第二次默认回滚当成无害的重复验收；RB2 的多次更新／目标选择场景也不因这一条命令就算全部完成。
- 集群结果通过：Namespace=k8s-lab-rollback-20261213，Deployment=web，UID 仍 3bf139a5-b425-4455-9850-246f0357a889；generation=observedGeneration=3、当前 revision=3、模板 APP_VERSION=v1。replicas／updatedReplicas／readyReplicas／availableReplicas 均 2；Progressing=True／NewReplicaSetAvailable，rollout status 成功。
- RS：健康 web-74b5c8759b 的 UID 不变、被复用并标为修订 3，目标／当前／Ready=2；失败 web-5fcdb4bcbb 保留修订 2，目标／当前=0，故障 Pod 已不存在。history 当前显示 2／3、CHANGE-CAUSE 均 <none>。应用恢复 v1 不等于当前修订号回 1，旧 RS 被复用时历史编号更新属本例实际行为，不能据此判回滚失败。
- 当前两 Pod 仍为 web-74b5c8759b-224g8（10.244.2.12）和 web-74b5c8759b-z66zc（10.244.2.11），UID／容器实例未变、Running／1/1、重启 0。原健康 Pod 无需为这次恢复强制重建。master 分别 GET 两地址，均 HTTP 200、demo version=v1，发布与业务结果一致。
- 未完成收尾：/root/k8s-labs/rollback-20261213/web-deployment.yaml 仍 APP_VERSION=bad。用户需以 vim 将文件中的期望变量值同步回 v1 并保存；无需为了同步文件再发布一次模板变更。再次原样 apply 当前坏源文件会把 bad 重新部署，故不能记为完整收尾。助手仅指出，不代改；RB1 尚有此待办，整个回滚巩固主题未收尾，不触发同步。
- 排查流程补充（仅讲解，未新增考核）：先确认 Namespace、Deployment、新旧 RS 及实际业务影响；按异常出现阶段定位；再交叉看 Events、容器 State／Last State／Reason／退出码、当前与上次实例日志；对比新旧实际模板的镜像、command／args、env、配置／卷、探针与资源；依据证据修复或在确认旧模板可用时回滚，最后同时验收发布状态、Pod 就绪、HTTP 状态／业务内容和源清单一致。
- 分类要点：Pending 先分是否已调度，未调度看 FailedScheduling、资源／约束／存储绑定；ImagePullBackOff 看镜像地址与版本、鉴权和仓库连通；ContainerCreating／CreateContainerConfigError 从事件查配置引用、卷挂载、容器网络等；CrashLoopBackOff 看容器为何反复退出或被终止，优先上一次实例日志；OOMKilled 时查内存使用与限制；容器持续运行但不 Ready 看 startup／readiness、真实监听与依赖。状态只是入口，不能仅凭名称认定单一根因。
- 本例复盘链：更新只把 APP_VERSION=v1 改为 bad → 新容器日志 Invalid APP_VERSION=bad／exit 1 → kubelet 按策略重启并退避 → 旧健康双副本保留 → 用户回滚恢复模板。业务受影响时先保留最少关键证据并优先恢复；节点／存储／网络故障不保证回滚应用模板即可解决。清理或回滚前保留关键故障证据，不能只留最终健康截图。
- 命令偏好继续：本轮只点评用户已执行参数和给排查思路，不主动贴排查命令清单／脚本，不引入新版 kubectl debug 等 v1.22 差异功能。对 logs、Events、退出原因的完整独立操作仍无充分用户证据，前轮助手补查历史保留；本轮回滚动作与状态有实际证据，但不据一次操作赋独立等级。
- 官方依据：[v1.22 Deployment](https://raw.githubusercontent.com/kubernetes/website/release-1.22/content/en/docs/concepts/workloads/controllers/deployment.md)、[Debug Pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-pods/)、[Debug Running Pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-running-pod/)，仅采用适用于实际 v1.22 的基础状态／事件／日志方法。实际学习时长未知，P33／S1 不变，RB2 后续；本地保存、不提交／派单、不创建正式学习记录。

### 4.94 2026-12-13：RB1 源文件同步验收通过，布置 RB2 多版本指定回滚

- 用户报告已将 web-deployment.yaml 的 APP_VERSION 改回 v1 并保存，要求检查后继续布置 RB2，仅给必要参数和验收标准、命令自己组织。助手仅只读检查源文件、对象、历史、发布和两个页面，未代改源文件或发布版本。
- 源文件 /root/k8s-labs/rollback-20261213/web-deployment.yaml 实际已保存 APP_VERSION=v1，启动脚本、镜像、策略、readiness、资源等题设配置保留；与线上模板的环境变量一致。此前 4.93 的源文件 bad 待办已解决，不能下次仍要求重复修正。
- 当前基线实测：k8s-lab-rollback-20261213/web，UID=3bf139a5-b425-4455-9850-246f0357a889，实际修订仍 3、模板 v1；Deployment replicas／updated／ready／available 均 2，rollout status 成功；history 现有 bad 修订 2、健康 v1 修订 3。坏 RS web-5fcdb4bcbb=0，健康 RS web-74b5c8759b=2。
- 两个当前 Pod web-74b5c8759b-224g8（10.244.2.12）及 web-74b5c8759b-z66zc（10.244.2.11）均 Running／1/1、重启 0；master 再次分别访问，均 HTTP 200、demo version=v1。本次不只是沿用旧页面快照。
- RB1 分阶段结论：错误配置发布、实际指定修订回滚及源文件同步的结果已核验，故障期部分证据由助手补查；原定不指定编号的默认回滚分支未覆盖，保留帮助和题设差异，不把有效的指定回滚判错，也不要求立刻对当前健康对象再次回滚。整体巩固实验仍在进行，尚未主题收尾，不触发 checkpoint／派单。
- RB2 场景：当前健康 v1，依次发布 v2、v3，二者都应健康；业务随后要求从 v3 精确恢复 v1。练习目标是从历史模板确认目标，使用指定修订回滚到所需版本，而不是仅恢复上一个 v2。RB1 用过指定参数不等于此多版本场景已完成。
- 必要参数：master 操作、Kubernetes v1.22.2；Namespace=k8s-lab-rollback-20261213，Deployment=web，容器=nginx、标签 app=rollback-web、replicas=2；RollingUpdate maxSurge=1／maxUnavailable=0；HTTP 80 根路径；镜像及其他模板配置保留，只依次改变 APP_VERSION=v2、v3；CHANGE-CAUSE 继续可选，仅顶层说明。本轮 v1／v2／v3 是环境变量控制的页面版本，不是 Nginx 镜像版本升级。
- RB2a：操作前记录当前 UID 与 v1 的实际修订映射（此时实测为 3）。先发布 v2，等待完成并验证两个页面 v2，保存实际修订与阶段证据后再发布 v3；v3 同样完成双副本／双页面验证。各次等待上限 120 秒，有失败则保留输出先反馈，不跨过未完成阶段连续发布。
- 阶段共同标准：Deployment READY=2/2、UP-TO-DATE=2、AVAILABLE=2，两个当前 Pod 均 Running／1/1；master 分别访问各自当前 IP 的 HTTP 80 根路径，状态均 200，内容分别符合该阶段 demo version=v2／v3。保存各阶段实际修订和业务结果，history 不含这些输出。
- RB2b：处于健康 v3 后，根据保留的修订详情核对 v1 模板的 APP_VERSION 等关键配置，选择实际目标修订并执行指定修订回滚，保留 Deployment UID 与历史。恢复不能用重建对象或直接改变量重新发布代替；不预填后续 v2／v3 或回滚后的修订号，不硬编码套用最早 revision 1。
- RB2c：回滚发布完成、模板恢复 v1、Deployment 三项副本指标均 2、两 Pod Running／1/1、两个页面均 HTTP 200／demo version=v1；当前健康 v1 RS 目标 2，其余旧 RS 目标 0；记录回滚后的实际修订。用 vim 同步源清单的期望环境变量为 v1 并保存，保持文件和线上目标一致，不要求无意义重复发布；保留资源待后续验收／清理安排。
- 回填模板按 RB2a／b／c 留空，覆盖 UID、各版本修订／阶段证据或保存路径、选定的 v1 修订与依据、恢复实际修订／发布／页面／源文件状态。完成后由助手结合实验相关 history、阶段证据和实时状态复核；不主动给命令、YAML 或脚本，本轮未执行 RB2。
- 官方依据：已核对 release-1.22 Deployment 文档的模板修订、滚动更新及指定回滚。当前仅完成源文件收尾验收和布置新场景，RB2 全部待证，不新增技能等级。观看 P33、S1 暂缓，实际学习时长未知，继续本地草稿、不生成正式记录。

### 4.95 2026-12-13：RB2 实际已回滚至 v1／修订 6，分阶段证据区分保存

- 用户报告已依次发布 v2／v3，要求结合 history 与集群状态检查，确认后再指定回滚。助手只读实查发现其已先完成指定修订回滚，并在 commentary 及时说明实际状态；没有把状态恢复到 v3 以重做题目，也不要求再回滚。
- 实际 history 顺序：记录 UID／基线修订；编辑并 apply v2，限时 120 秒等待、查询对象、分别访问 10.244.1.13／10.244.1.14 并查看响应头；编辑并 apply v3，同样限时等待、对象查询，访问 10.244.1.15／10.244.1.16；查看 UID／当前修订与 history，使用 --to-revision=3 指定回滚；查看新修订、对象和两个恢复后页面，最后编辑清单。没有将历史中早期的 kubectl kubectl 重复输入当作成功命令，后续紧跟已修正的 UID 查询。
- 实际修订映射：坏版本 bad=2；v2=4，对应 RS web-f977fd557、UID=4223dca8-fe79-410d-a3e6-cb102dc573be；v3=5，对应 RS web-6fb6955cfd、UID=294513b9-15bb-44b0-91cb-61e17c6fc3db；健康 v1 的原 RS web-74b5c8759b（UID=bed75f20-af4e-48b5-9877-244a8ccb722e）被复用，原修订 3 现标为 6。history 当前显示 2／4／5／6，不应继续硬用已更新的修订 3 再回滚。
- 比较 RS 模板并剔除控制器 pod-template-hash 后，v1→v2、v2→v3 均仅 APP_VERSION 值变化，其他镜像／脚本／readiness／资源保持。新版本记录存在、更新顺序和指定目标可核对；不是误回到上一个 v2。
- 当前 Deployment web UID 仍 3bf139a5-b425-4455-9850-246f0357a889，generation=observedGeneration=6，revision=6、模板 APP_VERSION=v1，replicas／updated／ready／available 均 2，rollout status 成功，Progressing=True／NewReplicaSetAvailable。健康 RS 目标／当前／Ready=2，bad／v2／v3 三个旧 RS 目标／当前均 0。
- 当前两个 Pod 已是 web-74b5c8759b-2dhqx（10.244.2.15，UID=b1657c05-1a5f-4206-a1ce-d21d21136d0f）、web-74b5c8759b-sr9ld（10.244.2.14，UID=77b6d7d0-76a6-4c28-a779-f7200fe4d38f），均 node2、Running／1/1、重启 0；不能继续沿用上一轮 10.244.2.11／12 的 Pod 快照。助手分别 GET 两当前地址，均 HTTP 200、demo version=v1。
- 源文件 /root/k8s-labs/rollback-20261213/web-deployment.yaml 已保存为 APP_VERSION=v1，其他配置符合题设；本次实验目录当时仅列到该清单，没有已告知的阶段输出文件。源文件与最终线上目标一致，不再列作 bad 待办。
- 阶段证据边界：原 v2／v3 Pod 已删除，history 只有命令而无响应；旧 RS 的模板和现状不能独立证明各阶段两个页面的历史响应。助手通过异步问题询问两个阶段是否均 HTTP 200 且为对应版本；用户回复“是的，能看到”，随后追问能否看到命令返回。按用户对阶段结果的确认保存，不补造具体响应行／截图，不称为助手对过去页面的实测，也不要求为补录立即重做。
- 复核结论：指定回滚操作、修订目标和当前最终状态及源清单均符合 RB2；v2／v3 阶段完成情况结合实际模板／操作链和用户确认记录。未据一次实验赋独立技能等级；RB1 默认回滚分支尚未覆盖的历史保留，排查取证中助手补查的帮助边界保留。
- 原检查回合因用户转问终端返回结果而中断，未在中断后声称后台继续；本节在恢复后实际保存。资源仍保留，整体实验尚有后续清理安排，不自动追加考试或代清理，不据资料整理耗时计学习时长，P33／S1 不变。

### 4.96 2026-12-13：询问能否读取命令返回，提供按需 script 终端录制方案

- 用户在阶段证据问题后询问：“你这边有办法能看到我输完命令以后的返回结果吗”。这是终端输出可见性的方法咨询，不视为已授权全局永久录屏、接管其终端或自动启动守护程序。
- 已只读核对 master：script 来自 util-linux 2.23.2，本机帮助支持 -a（追加）、-f（每次写入后刷新）、-q（静默），可用旧版兼容方式保存终端屏幕输出。不使用新版 --log-in／--log-io 等选项，尤其不额外启用原始输入记录。
- 推荐由用户在自己正在操作的 master 终端启动：

```bash
script -q -f -a /root/k8s-labs/rollback-20261213/terminal.log
```

- 作用与边界：在该录制子 Shell 中继续实验，终端回显的命令和屏幕返回（含标准输出／错误）及时追加到该 master 本地文件；助手在用户要求检查时可只读查看相关片段。历史与屏幕日志相互补充，screen log 不是每条命令退出码的完整审计，不等于助手常驻自动观看。
- 必须在用户现有实验终端启动才能记录其后续操作；助手在独立 SSH 执行 script 只会录到助手自己的新会话，不能借此补录用户其他终端。用户执行 exit 可结束录制子 Shell、回到原 Shell；退出／重连后不自动录制。本轮没有实际启动录制、创建 terminal.log 或改 .bashrc／提示符，启用与日志可读性仍待用户反馈或后续验证。
- 只能记录启用后的输出，无法补回此前未保存的 v2／v3 原始响应；全屏编辑器可能带终端控制符，清单内容仍以源文件读取为准。建议仅录实验会话，屏幕显示的 Token／密码等也可能进入日志，避免把此类内容输出到录制会话；录制文件不写入项目 Git 仓库。
- 来源：[script 手册](https://man7.org/linux/man-pages/man1/script.1.html)，并以本机旧版本 --help 核对。该示例是用户主动询问的会话记录方法，不是提前泄露下一实操题的命令；K8s 实操仍只给必要参数与验收标准。
- 状态：方法已解释、未启用／未验证实际用户会话录制。RB2 结果与证据边界见 4.95，资源保留；实际学习时长未知，本轮只保存本地文件，不 checkpoint／派单、不生成正式记录。

### 4.97 2026-12-13：用户提出实验输出长期集中保存，说明持久化与录制的区别

- 用户批注上一条 script 录制到单次实验目录的命令（id=beaa765b-3097-496b-857a-283081f37f49），询问为何不放持久化位置，并指出后续实验仍希望助手看输出。回答该批注，保存长期留存需求至 PROFILE；用户当前为方案讨论，不擅自解释为已授权全局永久录制所有登录。
- 说明原 /root/k8s-labs/rollback-20261213/terminal.log 本身是 master 磁盘文件，关闭终端不会自动删除，删除 Kubernetes Namespace／Pod 也不直接删除该主机文件。应改进的是与单次实验目录解耦及启动录制的便利性，不能把手动启动录制等同日志不持久化。
- 本轮只读实际检查：/root/k8s-learning-logs 尚未创建，原 /root/k8s-labs/rollback-20261213/terminal.log 也未创建；.bashrc 仍仅有既有 history autosave 配置，没有 script 自动启动。未读无关日志，未创建目录、迁移文件、修改 Shell 配置或启动录制。
- 建议的长期结构：独立固定目录 /root/k8s-learning-logs/terminal/，按日期分目录、每个录制会话独立文件，例如 2026-12-13/session-001.log；避免多会话混写一个大文件，并与实验清理分离。该目录仍是虚拟机本地磁盘；若要覆盖虚拟机回退／损坏风险，需要另行备份，不把本地持久保存冒称异机备份。
- 使用方案建议：为实验提供固定的短入口，每次开始实验时启动一次录制，后续操作与返回自动写入该会话文件、及时刷新；保留原提示符与已配置的 history 功能。只录用户主动启动的实验会话，检查时按授权只读相关日志并结合实际状态；不推荐在意见咨询时直接接管或默认录制全部运维登录。
- 记录边界：普通命令回显及屏幕输出可留存，不能补回启用前的返回，也不是每条命令退出码的完整审计。原始日志留 master 且限制访问、不上传 Git；长期可迁移的复盘结论／必要脱敏证据写项目学习文档。不得把日志路径示例当作已存在文件。
- 状态：已给具体推荐目录、文件组织和使用范围，尚未实施统一入口、自动录制、清理／归档策略或额外备份。script 的追加／刷新行为参考其手册并已核对本机 util-linux 2.23.2；没有为了方案咨询配置 logrotate 或自动删除日志。
- RB2 结果与帮助边界保持，资源保留，后续仍需清理安排。P33、S1 暂缓，实际学习时长未知，普通答疑仅本地保存，不 checkpoint／派单、不生成正式记录或新等级。

### 4.98 2026-12-13：获授权配置 lab-record 统一录制入口，实际验证通过

- 用户明确要求按长期方案在 master 配置统一目录和简短录制入口，每次实验启动一次，按日期／会话保存命令及返回，保留原提示符和 history，并代为验证。助手完成该范围配置，没有修改 K8s 对象、其他节点或自动录制所有登录。
- 使用 project-baseline-audit 与 security-review 做限定范围基线及日志安全复核，完整需求、基线表、源函数、验证、安全控制和回退保存到 [终端日志维护说明](../operations/TERMINAL_RECORDING.md)。本次为远程 Bash 配置，无应用 UI／API／构建流水线变更。
- 实查环境 Bash 4.2.46、script=util-linux 2.23.2；现有 history 配置正常、无同名入口。先核对 .bashrc 哈希，再备份为 /root/.bashrc.before-lab-record-20261213.feuiKv。原 .bashrc 所有内容逐字节保留为前缀，仅末尾新增交互式 source 加载段；.bash_profile 未改。
- 函数实际路径 /root/.config/k8s-lab/recording.bash，root:root／0600；配置目录、/root/k8s-learning-logs、terminal 和日期子目录均 0700，日志 0600。目标文件用 vim Ex 模式写入；临时源片段已清理。新交互登录可调用 lab-record，支持可选标签；当前已打开的用户终端先 source ~/.bashrc 一次或重连，之后每次实验仅手动启动入口。
- 输出组织：/root/k8s-learning-logs/terminal/YYYY-MM-DD/session-HHMMSS-master-root-label.随机后缀.log，日期显式使用 Asia/Shanghai；mktemp 创建独立文件，避免覆盖或多会话混写。入口打印日志绝对路径，录制 Shell 的 K8S_LAB_SESSION_LOG 也指向当前文件。
- 录制仅在用户调用后开始，通过兼容本机版本的 script -q -f -e 实现；导出既有提示符／history 值给本次子 Shell，父 Shell 环境不变。退出录制后回到原 Shell，传回录制 Shell 的最终退出状态；不冒称自动记录每条命令退出码。
- 功能测试实际通过：新建带 PTY 的交互登录自动加载入口；两次同标签会话生成不同日志；录制尚未结束时文件中已能读取独立 stdout／stderr 标记；另一次 SSH 又读回这两份日志，确认助手可获取返回。自定义 PS1、PROMPT_COMMAND、HISTFILE／HISTCONTROL、histappend 和父 Shell umask 保持，history 自动追加仍正常。
- 边界测试实际通过：exit 返回原 Shell，最终状态 7／0 正确；嵌套录制、路径越界标签、非交互调用被拒绝；没有残留测试录制进程。测试使用独立临时 HISTFILE 并清理，未混入用户实际命令历史。两份完整验证日志带 selftest 标签，路径见维护说明，不计用户实验或技能证据。
- 验证工具最初有 Python 2 unicode repr 和终端控制字符匹配问题，修正测试脚本后整套检查通过；录制函数实现未因此改动。早期 selftest 调试日志可能保留，不能据其内容推定用户操作。
- 配置最终 SHA-256：.bashrc=0be8c6943542454c564690ef1530561a33c8d02a5162cf5a3fd1ad0b9bd3ba52；recording.bash=638e4b3c4e000fac4452667f7d88caa823844d8412c6a51ca40e27150efda228；.bash_profile 保持 173704a195292bed3d32ebaff5ace8810f7d02e986c43c0cb514d173dc4b2d5c。Bash 语法、原内容与加载段唯一性均复核通过。
- 安全复核：固定私有目录、参数校验并引用、无 eval／任意命令拼接；仅主动实验会话、不增常驻任务，不清空 history。屏幕显示的秘密也可能进入私有原始日志，原始日志不写 Git；维护文档仅含配置及测试标记。未配置自动删除／轮换或额外备份，主机本地日志不等于异机备份。
- 性质与后续：这是助手获授权的辅助工具配置，不计用户独立 K8s 实操、学习时长或新等级。用户实际终端启用录制仍需其手动启动；以后检查相关日志加 history 和实时状态。RB2 状态与证据边界不变，资源仍保留待后续清理，P33／S1 不变，时长未知；本轮保存本地文档，不因辅助配置单独判整个学习主题收尾或触发派单。

### 4.99 2026-12-13：用户实际录制会话可读，说明 Vim 编辑记录边界

- 用户报告已启动 lab-record 并执行查询，要求确认命令及返回是否可见，同时询问 Vim 文件修改能否收集。助手只读检查新日志目录、相关录制进程、明确的用户日志及该实验源清单；未停止录制、修改配置／文件或变更集群。
- 实际用户日志为 /root/k8s-learning-logs/terminal/2026-12-13/session-212513-master-root-lab.7Oon1Q.log，5428 字节、root:root／0600；与先前三份 selftest 文件区分。检查时 script 仍在运行，同一路径可见两个相关进程是该工具的进程结构，不据此当作两个独立录制会话。
- 明确可见的实际查询与输出：curl -I 10.244.2.15，响应包含 HTTP/1.1 200 OK、Server: nginx/1.6.2、Content-Length: 16 等响应头。只能据此确认这次 HEAD 请求及状态，不能把响应头当作页面正文或补证旧 v2／v3 历史响应；没有声称用户提及的每条查询都已逐条验收。
- 明确可见两次 vim web-deployment.yaml，画面包含 YAML、APP_VERSION、插入模式、:wq 和两次“67L, 1455C 已写入”提示。第一次打开画面显示 v1，下一次打开显示 v2，存在编辑和保存痕迹；不只凭重绘文本推断每次按键或完整差异。
- 直接读取 /root/k8s-labs/rollback-20261213/web-deployment.yaml：1455 字节，mtime=2026-12-13 21:25:44 +0800，第 33–34 行 APP_VERSION 的 value 已保存为 v1。本轮没有读取新的 live Deployment 或执行 apply，不从文件编辑推定线上发生新发布。
- 日志中含 552 段 CSI 控制序列，属于 Vim／终端画面定位、擦除和重绘等正常显示数据。只去掉控制序列会把不同时刻屏幕内容拼接，不能作为可靠的最终 YAML 或逐行 diff。方向键切换历史和退格也留下过显示痕迹，不能把每段可见字符串都当作已经执行的命令；继续结合 history 和实际输出。
- 答复边界：lab-record 可以保存 Vim 的终端显示过程、部分编辑痕迹及保存提示，但不是原始按键日志、文件备份或版本管理系统；准确审核修改需要直接读保存后的文件，必要时对比修改前副本／Git 差异。本轮不自行启用输入键盘记录、Vim undo 持久化、自动备份钩子或改 Vim 配置。
- 日志读取时只在读取结果中处理显示控制符并过滤敏感外观行，原始文件保持不变。首轮 Python 2 输出 UTF-8 的编码处理已修正后读取成功，该临时读取错误不是日志损坏或用户命令失败。
- 更新 [终端日志说明](../operations/TERMINAL_RECORDING.md) 的真实用户验证与 Vim 问答，官方机制依据 script 手册关于全屏编辑器控制字符的说明。此项验证的是辅助工具实际使用，不新增 K8s 能力等级或新试题。资源保留，P33／S1 不变、时长未知，本地保存，不 checkpoint／派单。

### 4.100 2026-12-13：确认文件改动可直接追问，实操前提醒录制

- 用户原意：文件修改上助手拿不准时可以直接询问用户确认；以后在机器上实操，希望提醒使用 lab-record 记录操作。已将两项约定保存到 AGENTS.md 第 2 节及 PROFILE.md，跨会话通过项目文件接续。
- 文件复核方式：先核对保存后文件、可用的修改前副本／版本差异与相关日志；证据仍不足时，只针对不确定的关键差异询问用户，不凭 Vim 屏幕重绘猜测，也不对已确认部分反复追问。该偏好不是每次编辑都新增审批，更不授权助手擅自修改文件。
- 录制提醒方式：在学习会话开始／恢复真实机器实操，或切换机器／终端、SSH 重连时，简短提醒确认已启动 lab-record；同一终端明确仍在录制时不重复要求。入口现仅部署于 master/root，其他机器按实际确认；不改变 Mac 只做书面学习的限制。
- 提醒由会话中的实操引导触发，不设定时任务、常驻监控或自动录制，不因此自动连接服务器。本轮只保存偏好，没有新的服务器检查／配置、实验或考核，不改变已验证状态与技能等级。
- 最新实际录制检查仍为 4.99，不能把这次偏好确认当作再次验证录制进程仍在运行；后续按实际状态判断。RB2 及待清理资源、P33／S1、实际学习时长未知均保持，本地保存，不 checkpoint／派单或生成正式记录。

### 4.101 2026-12-14：布置 RB3 实验资源清理，保留清单与统一录制日志

- 用户明确要求接续清理本次回滚实验，保留清单和录制日志；只提供必要参数和验收标准，由用户组织命令，完成后助手再检查。本轮不连服务器、不代删除；不把上次健康快照当作今天实时检查结果。
- Windows 本地 status 显示 HEAD=1649218c03c97c8a3265d9621236e95f68429d55、dirty=true、未暂存、相对缓存 ahead／behind=0；remote_checked=false。本地改动为本会话进行中学习记录与录制配置文档，继续以本地记录接续，未声称远端最新；尚未清理验收／主题收尾，本轮不因回复或日期变化单独提交／派单。
- 已按 4.100 提醒：当前 master 终端先确认 lab-record 已启用，若同一会话仍在录制直接继续；新终端／重连则启动新的实验录制。没有再次假设旧会话仍运行，也不自动启动录制。
- RB3a 清理前：在 master 核对 Namespace=k8s-lab-rollback-20261213 的资源归属，保存 Deployment／RS／Pod 列表及当前修订历史到本次会话日志，便于删除后复核。既有环境版本为 v1.22.2；最后的健康 v1／修订 6 是前次实测，当前对象由用户核对。对 default 原有 nginx Deployment 和 kubernetes／nginx Service 留清理前后对照。
- RB3b 清理范围：整个上述独立 Namespace，包含其 web Deployment、该实验全部 RS／Pod 及命名空间内其他本实验对象。最终按名称查询 Namespace 返回 NotFound，不以 delete 回显或暂时 Terminating 当作完成；等待上限建议 120 秒，未完成保留现状及报错反馈。只给目标和标准，不提供删除命令或脚本。
- RB3c 保留与验收：/root/k8s-labs/rollback-20261213/web-deployment.yaml 仍在原路径、可读、期望 APP_VERSION=v1；实验清单目录／备份保留；/root/k8s-learning-logs/terminal/ 中既有各日期／会话日志仍在，本次清理输出也已记录；lab-record 及 history 既有配置保持。default 原有 nginx Deployment、kubernetes／nginx Service 与清理前对照无意外变化，其他旧实验不属本次清理；不删除共享镜像缓存或主机目录。
- 命名空间内对象随删除清理，master 主机上的清单和日志不是 Namespace 内资源，两者保留不矛盾。原始日志继续留服务器、不进入 Git；本轮未授权删除录制日志、工具配置或归档资料。
- 消息末以 RB3a／b／c 提供简短空白模板，可填实际输出或会话日志路径，不要求重抄已录制的全部命令。用户完成后按授权只读结合相关 history、终端日志、Namespace 与 default 状态、保留文件路径复核；异常则先取证，不据一句“已删除”补造结果。
- 进度状态：清理待执行、待证据，不标实验收尾或新增能力。清理最终通过后再整理本主题记录，按 Windows 主题收尾规则 checkpoint 并交固定 SHA 专用会话上传，不在学习会话阻塞推送。实际学习时长未知，不生成满半小时正式记录；默认回滚分支未覆盖及助手补查帮助链保留。P33／S1 仍待后续选择。
- 官方依据：[Namespaces 管理说明](https://kubernetes.io/docs/tasks/administer-cluster/namespaces/) 中删除命名空间的范围及异步 Terminating 行为；采用适用于既有 v1.22.2 的基础 Namespace 行为，不引入新 API／参数。原先尝试的归档 walkthrough 地址不可读，未声称读到该页内容。

### 4.102 2026-12-14：RB3 清理验收通过，回滚巩固实操主题收尾

- 用户报告已完成清理，并明确要求结合 history、录制日志和集群状态检查。助手仅在 Windows 通过 vm01/master 执行本次相关的只读检查，没有代删除、重建资源或停止录制。
- 删除证据：相关已保存 history 中存在 `kubectl delete namespaces k8s-lab-rollback-20261213`；当前实验录制文件保留该命令的终端显示及 `namespace "k8s-lab-rollback-20261213" deleted` 回显。命令显示中夹有补全提示音 BEL，不能用未经清理的原文子串未命中断言未执行；history、日志回显与当前状态相互核对。实时按完整名称查询 Namespace 返回 NotFound／退出码 1，符合删除验收，未停留在 Terminating。
- 清理前资源／修订记录沿用 4.92–4.99 已取得证据；本次日志未显示另行完整重做清理前快照，不补造该步骤，也不把历史命令当作全部独立排障能力。该 Namespace 中原 web Deployment、RS／Pod 随命名空间清理；修订 6、原 UID 和 Pod 地址均仅供历史复盘，不再作为现存目标。
- 清单保留：/root/k8s-labs/rollback-20261213/web-deployment.yaml 仍存在且可读，1455 字节，root:root、0644，APP_VERSION=v1；主机实验目录未随 Namespace 删除。
- 日志保留：/root/k8s-learning-logs/terminal/2026-12-13/ 的既有四份会话文件均在，包含三份工具自测文件与用户实验文件 session-212513-master-root-lab.7Oon1Q.log。实验日志当前 5610 字节，较前次增加 182 字节并收录本次删除结果；文件 0600、日志目录 0700。自测日志不计作用户实操证据。当前仍为 12 月 13 日启动的同一录制会话，script 进程仍在，跨日期不要求另开文件，助手未结束录制。
- 工具配置保留：/root/.config/k8s-lab/recording.bash（2416 字节，0600）仍在；其 SHA-256 为 638e4b3c4e000fac4452667f7d88caa823844d8412c6a51ca40e27150efda228，/root/.bashrc 为 0be8c6943542454c564690ef1530561a33c8d02a5162cf5a3fd1ad0b9bd3ba52，与安装验收一致，history 自动保存和录制入口配置未改动。原始日志继续留 master，不进入 Git。
- default 验收：原 nginx Deployment UID=0acee406-399e-4bce-85b4-aea58fec2936，期望／实际／更新／就绪／可用副本均为 1；原 Pod nginx-5d54fb6d7f-bfdwt（UID=19ce4c57-e4b8-422f-9c8c-422e5e13369e）仍 Running、1/1、重启 0，位于 node2、10.244.2.2。kubernetes Service 仍为 ClusterIP 10.96.0.1:443，nginx Service 仍为 10.109.7.172:80、NodePort 30255，Endpoints 分别指向 192.168.169.3:6443 与原 nginx Pod 10.244.2.2:80。master 请求 http://192.168.169.3:30255/ 实测 HTTP 200，返回原 nginx 默认欢迎页，符合 default 原应用预期。未据此扩大为全局网络／DNS 或其他旧实验健康结论。
- 验收结论：RB3 清理通过；本轮 RB0–RB3 回滚巩固实操主题已收尾。已覆盖基础准备、故障版本与指定修订回滚、源文件同步、多版本修订辨识、录制取证及实验清理；默认 undo 分支未覆盖按历史约定延期，不为补齐形式重建实验。RB1 故障期助手补查、RB2 v2／v3 历史响应按用户确认等证据边界继续保留，不据主题收尾授予技能等级。
- 按 Windows 主题收尾规则整理本地记录、checkpoint 后将固定完整 SHA 交注册的 GitHub 同步专用会话；学习会话不执行网络 push／pull，也不等待上传，派单与远端完成分开说明。实际学习时长未知，仍为草稿，不生成满半小时正式记录。观看位置 P33、S1 暂缓，后续由用户选择接续 Service；本次不自动追加考核。

### 4.103 2026-12-14：核对第五章学习进度，提出章末评估范围待确认

- 用户在 RB3 清理验收后请求“再看下我对本章的学习进度，评估一下”。依上下文暂按第五章 Pod 控制器 P22–P32 理解，明确 P33 已是第六章 Service；仍允许用户将本次范围缩小为 Deployment 更新／回滚，不擅自将整章考试视为已确认。
- Windows 本地 status：HEAD=3496abf04407e4138eed9674b2a74ed0328773c5、dirty=false、staged=false、相对缓存 ahead／behind=0、remote_checked=false。没有遗留未提交记录，无需重复 checkpoint／派单；本轮依据本地资料复核，未核对远端、未连接服务器，也未开始新实操。
- 已读 README、PLAN、CLUSTER_CONTEXT、PROFILE、PROGRESS、PENDING 相关原始事件、P22–P25 既有课程笔记及章节评估流程／模板。assessments 目录目前只有说明文件，尚无实际章末报告。课程来源复用先前已核对记录，不声称本轮重新获取／观看字幕。
- 阶段判断：Deployment 的操作证据最充分，已从首次按完整命令引导，推进到用户按参数自行组织发布、指定修订回滚、源文件同步与清理；这仍不足以推定全部操作均无帮助、全部故障均可独立诊断。T1–T7、D1–D3、T8、J1 的首答与讲解后通过分别保留，旧通过不恢复为未答，不把讲解后正确批量换算等级。
- 拟定范围如下，前置知识为已有 Pod 生命周期、基本 YAML／Namespace／kubectl 查询；前置只作衔接，不另设 Pod 生命周期全章复考。PC01–PC09 是本次拟定的子技能编号，T／D／J／RB 原题号继续用于追溯证据，并非重命名或覆盖历史题目。

| 子技能 | 课程位置／可验证能力 | 已有书面及实操证据 | 拟复用／补测／抽查 |
| --- | --- | --- | --- |
| PC01 | P22–P25：控制循环及 RC／RS／Deployment、节点组件的分工与归属 | T1–T2 有纠正后证据，基础实验有 Deployment→RS→Pod 对象关系；完整无提示解释尚待核定 | 复用原始证据，以新场景检查职责和期望／实际／Ready 的区别；后续实操适用，可核对实际归属 |
| PC02 | P23–P24：选择器、模板标签、Pod 管理归属 | T3–T7 有首答正确与讲解后复盘两类证据；本主题未取得用户独立标签变更实操 | 复用已答部分，换标签／归属场景抽查；实操适用，待明确进入实验后安排 |
| PC03 | P23–P25：扩缩容与受控 Pod 补建 | 历史扩为两副本、删除后新 Pod 补建有原始输出；缩容及完整 watch 过程未取得独立证据 | 复用扩容／补建结果，补测数量与 Ready 边界；缩容实操适用但未验证，不强迫重做已覆盖实验 |
| PC04 | P25–P29：滚动更新与新旧 RS、可用性约束 | D1 主线书面通过，旧 Pod 固定删除顺序为已解释未独立验证；RB 中新版本失败而旧副本保留有真实证据 | 复用操作证据，抽查新场景中更新过程与参数约束；实操适用，不只据最终两个 Ready 推定完整理解 |
| PC05 | P26–P29：修订识别、默认／指定回滚及源清单同步 | D2–D3 和 RB1／RB2 有证据；两次实际均指定修订，默认 undo 分支未覆盖；源清单 v1 已核对 | 复用指定回滚，补测默认目标及修订与应用版本、源文件的区别；实操适用，默认分支仅列待补证，不擅自重建 |
| PC06 | P26–P29 延伸的实验排障：取证、发布等待与业务验收 | 首轮曾按指导查上一实例日志／describe；RB1 部分故障证据由助手补查，页面路径曾由助手代修；RB3 清理有 history／日志／实时状态交叉证据 | 复用已有结果，换故障场景判断证据与下一步；完整独立排障实操仍待补证，不把代修算用户能力 |
| PC07 | P30：DaemonSet 的适用节点与节点变化 | T8a Deployment 部分首答正确，T8b／c 讲解后复盘通过；无用户 DaemonSet 集群实操 | 复用旧结论并做间隔新场景书面抽查；实操适用，未验证 |
| PC08 | P30–P31：Job 成功计数、并行与完成判断 | J1b 首答正确，J1a 完成判断经澄清／讲解后通过；无用户 Job 集群实操 | 复用原始回答，换计数场景补无提示证据；实操适用，未验证 |
| PC09 | P32：CronJob 创建 Job 与并发策略 | J1c Forbid 首答不清楚、讲解后复盘通过；无用户 CronJob 集群实操 | 复用帮助后证据，换调度重叠场景书面抽查；不擅自扩展未讲高级参数，实操适用，未验证 |

- 目标建议：上述各项书面与适用实操均以 4 级独立运用为常规目标，当前一律不据这张范围表赋级。建议先书面首测，一次一道，首轮结束集中反馈，再按缺口与用户选择补实操；旧实操可复用，不要求整套重做。无提示检查与历史证据的独立性按流程核对，不能把同一操作链拆成多次独立检查。
- 优先缺口归为三组：未覆盖操作分支（默认 undo／缩容）、发布失败的独立取证与验收、DaemonSet／Job／CronJob 的间隔无提示应用及真实操作。它们是待补证，不是本轮判错或历史通过被撤销。P33 Service／S1、StatefulSet／HPA 等仅预告内容的深入考核不纳入本次拟定范围。
- 记录一致性复核：PROGRESS 中“扩容”一行误写缩容／调度分散均已完成，“补建”一行误写已观察完整 watch 或所有 Pod 自动补建，均与原始证据 4.14 及现存历史快照不符；按有输出的扩容／受控 Pod 补建证据收窄，未知不记完成。同时更新 P22–P29 和独立交付的过时摘要、T8／J1 的旧待答文字及第 9 节旧 Q4–Q5 待答摘要，保留带日期的原始问答。此为记录纠偏，不是用户新失误或技能降级。
- 按 [章节评估流程](CHAPTER_ASSESSMENT.md)第 2 节“确认范围前不出第一题”，本轮只展示范围，等待用户确认第五章全章／缩小范围，以及先书面安排；尚不创建实际评估报告，不出首题。确认后按模板建报告并逐题，实操须用户明确启动，届时提醒 lab-record，当前不要求机器输出。
- 时长未知，继续草稿；未完成范围确认／评估收尾，不单独提交上传。上一主题的“本地已提交并交接”状态保留，未声称专用会话已上传成功。

### 4.104 2026-12-14：确认第五章九项范围，启动书面首测 PC-Q1

- 用户明确确认按 PC01–PC09 评估第五章、先书面、一次一道。此次无需再请求范围确认；已按[评估模板](ASSESSMENT_TEMPLATE.md)创建[第五章评估报告](assessments/2026-12-14-第五章Pod控制器.md)，更新报告索引和 PROGRESS 入口。
- 书面与适用实操目标均为 4 级，历史书面通过与操作证据复用、提示／代操作界限沿用 4.103；报告初始图以待补证／未评估表示，未将旧记录直接赋级。首轮先记录独立表现、结束集中反馈；用户需要提示／解释时随时尊重并如实记帮助程度。
- 本次新题用 PC-Q1 编号，与旧 Pod 生命周期 Q1 区分。属于已确认的章末新场景复测，覆盖 PC01，关联 PC03 数量边界；保留 T1–T2、T4 等历史通过事实。本轮无标准答案讲解，不据布置题目记通过。
- PC-Q1 完整题设／小问／空白模板已保存到报告第 4.1 节：Kubernetes v1.22.2 假设的 assessment-lab，Deployment billing-api 与其 RS 均期望 3 个 Pod；受控 A、B 为 Running／1/1，C 为 CrashLoopBackOff／0/1、应用自行退出、对象存在且未删除，每 Pod 单容器、Always、无存活探针；节点／控制平面正常，无 HPA、发布或并发数量变更。a 问三个数量和是否仅因未 Ready 补第 4 个；b 问容器重启职责／配置／运行时协作及 Pod UID；c 明确改为删除 C 且对象已消失，问补建、调度、节点启动及 Deployment 分工。全为假设，不是实时输出，不要求集群操作。
- 已读取 v1.22 官方 Deployment 与 Pod 生命周期文档核对基础行为；ReplicaSet 归档页本轮工具不可读，如实记入报告，不声称读取成功。未引入新 API 或升级集群。
- 当前待用户首答 PC-Q1a／b／c，未评分，不把一个场景的三个小问算作三次独立检查；PC02、PC04–PC09 后续逐题。实际学习时长未知，评估报告不等于正式半小时 session 记录。
- git status 显示上一轮仅本地学习记录修改，修改前已核对；本轮只继续保存 Markdown，不连接服务器、不 checkpoint／派单、不以首题布置视为评估收尾。远端未核实，旧 Namespace 已删除、日志和清单保留，P33／S1 暂缓。

### 4.105 2026-12-14：保存 PC-Q1 首答，解释组件术语并继续 PC-Q2

- 用户完整提交 PC-Q1a／b／c，并在 b 主动询问“什么是组件”。原文、首答判读和帮助顺序保存到[评估报告](assessments/2026-12-14-第五章Pod控制器.md)第 4.1–4.2 节，不复制另一份独立成绩账本。
- 首答证据：a 期望／现有受控／Ready 三个数字 3／3／2 正确，但认为应因不足 3 个运行中再补第 4 个；b 正确指出 Always、运行时／kubelet 参与及 UID 不变，但将重启主责归 RS；c 创建／调度／节点执行的组件链主要正确，Deployment 的“作为一个声明式的副本对pod进行规划”尚不足以确认完整职责。仅作为首测待集中反馈证据，不直接给等级、降低历史通过或要求立刻重答。
- 首答前无助手答案提示，未报告自行查资料；答后只解释用户所问的“组件”：承担一部分系统职责的程序／模块，以 sshd 和 K8s 软件为例，运行形式不限定必须独占一个 Pod。未提前讲 Ready／补建或容器重启主责的标准答案；术语帮助不反填首答，后续相关独立检查考虑其影响。
- 依“一次一道、首轮集中反馈”继续 PC-Q2，检查 PC02，完整背景／关键 YAML／表格／空白模板见报告第 4.3 节。v1.22.2 假设中准备创建独立 apps/v1 RS report-worker，期望 2，selector=app:report 且 tier In(worker,batch)，模板标签 app:report、tier:batch、env:lab；四个现存 Pod 标签与有效控制器归属分别给出。a 问逐项标签匹配；b 问现有收养资格；c 问原模板及只改 tier:api 的模板匹配校验。本轮不问具体并发创建顺序，不要求操作集群。
- 官方核对：本轮 v1.22 的三个 raw 归档链接不可读，如实保留；已读取当前官方组件、RS、标签说明，结合已读 release-1.22 Deployment 与既有 P23–P24 笔记，使用两版本共有的基础字段／行为，不冒称读取归档成功或引入新特性。对用户只给组件术语解释及下一题，不披露下一题答案。
- 当前 PC-Q2 待答，PC-Q1 的小问仍只算一个场景观察；首轮继续，具体错点待集中反馈，用户若请求即时讲解则尊重并标记帮助。本轮仅本地保存，不 checkpoint／派单，未连接服务器，无新实操或时长确认；P33／S1、旧实验清理状态均不变。

### 4.106 2026-12-14：记录 PC-Q2 首答，接续 PC-Q3 扩缩容与源清单

- 用户提交 PC-Q2a／b／c，首答原意与判读保存到[评估报告](assessments/2026-12-14-第五章Pod控制器.md)第 4.3 节：四个标签匹配结论正确但未逐项解释；收养对象答 Q、理由只考虑标签，需集中反馈归属边界；模板两结论正确，“key要求”尚需澄清键／值措辞，不直接扩大为所有匹配规则未懂。
- 本题作答前无规则／答案提示，未报告查资料；本轮不提前解释收养答案、不要求立即重做，沿用一次一道、首轮结束集中反馈。首答部分正确，不新赋级或降级，历史 T3–T7 通过与帮助记录保留。
- 已布置 PC-Q3，主查 PC03，关联 PC04／PC05；完整题设／空白模板在报告第 4.4 节。v1.22.2 假设的 assessment-lab/store-api，初始线上与源清单 replicas=2、APP_VERSION=v1、修订 7、一个活跃 RS。只把线上扩为 5 且全 Ready、模板和源文件未改，a 问是否新 RS／新修订；b 问只删两 Pod 的稳定数量以及正确缩为 3 的目标对象／字段；c 独立假设已正确缩为 3、源文件仍 2，再原样应用后的数量及是否自动回写源文件。无 HPA、并发修改或其他故障，不要求实际命令／集群输出。
- 已读取 release-1.22 Deployment 官方文档核对基础行为；额外配置管理搜索被中断、没有返回，不声称读到。此前仅有读取，没有服务器或文件变更型工具在中断时运行；本轮后续仅更新本地学习 Markdown。
- 当前 PC-Q3 待答，Q1／Q2 的具体错点留待首轮集中反馈；不虚算多次独立检查。Windows 只本地保存，不逐题 checkpoint／派单，不连接集群，时长未知，P33／S1 与旧清理状态保持。

### 4.107 2026-12-14：保存 PC-Q3 首答，继续 PC-Q4 滚动更新约束

- 用户提交 PC-Q3a／b／c，原意及逐点判读写入[评估报告](assessments/2026-12-14-第五章Pod控制器.md)第 4.4 节。无新答案提示、未报告查资料；首轮继续，不立即纠错或追加复盘。
- 首答边界：只扩缩容不新建 RS 正确，但误认为 Deployment 内容改变就增加修订；只删两 Pod 后稳定 5 和修改 Deployment／scale 至 3 的方向正确，明确忘记详细字段，不替其记为已回忆。题目不要求完整命令，不因 scale 简写判命令错误。重新 apply 源文件回 2、线上操作不自动修改文件的结论正确，后者理由明确不知道；“running 的期望数”措辞留待联系 Q1 澄清，不否定本题无故障条件下的数量结论。
- 已布置 PC-Q4，主查 PC04、关联 PC06，完整背景／模板见报告第 4.5 节：v1.22.2 假设的 catalog-api，replicas=5、RollingUpdate、maxSurge=25%、maxUnavailable=25%、minReadySeconds=0；旧 RS 5 个 Running／Ready／Available，新 RS 2 个 Running 但未 Ready／Available；无 Terminating、资源不足、HPA 或额外故障。a 问百分比取整与总量／可用下限；b 分别判断下一步增一个新 Pod、缩一个旧 Ready Pod；c 问全部 Running 是否足够判发布完成及还需核对什么。不给取整规则、动作答案或实际命令。
- 已核对 release-1.22 官方 Deployment 文档的滚动参数、可用条件和完成条件；归档正文用 rounding down／up 而非 rounded，find 的两个未命中不当作文档无此规则，已从同页返回的完整相关段落核实。
- 当前 PC-Q4 待首答，前题错点／缺理由待首轮结束集中反馈，不机械重考已通过部分、不据一次失误降级；本轮只本地 Markdown 保存，不连接集群、不逐题 checkpoint／派单，未确认实际时长，P33／S1 不变。

### 4.108 2026-12-14：记录 PC-Q4 首答，继续 PC-Q5 回滚目标与结果

- 用户提交PC-Q4a／b／c，原意及判读保存于[评估报告](assessments/2026-12-14-第五章Pod控制器.md)第4.5节。Surge折算2、总上限7正确；Unavailable先变负数并取-2、可用下限3错误。两个下一步动作结论正确，缩旧理由只提总量未说明可用预算；未完成结论正确，提到新版5个／v2／Running，但Ready／Available及旧版退出条件未独立答出。缺失不替补，也不扩大为用户明确否认那些条件。
- 本题作答前无取整／预算答案提示，未报告查资料；继续首测，不即时教负数取整或验收答案，不撤销D1及RB历史通过，不新赋级。
- 已布置PC-Q5，PC05新场景复测，完整背景／模板见报告第4.6节：v1.22.2假设的assessment-lab/inventory-api，当前修订8、5副本Ready，保留修订6=v1、7=v2、8=v3，差别仅APP_VERSION；另知修订6发布时期望2副本。a问默认回滚目标／版本；b请用户自己写指定恢复v1的回滚命令；c在只执行b且成功后问版本、副本与修订号。a与b／c独立从初始8推演，无并发操作，不提供命令骨架或答案，不重复Q3已问的源文件自动回写题。
- 已读取release-1.22 Deployment文档的回滚、修订与示例；kubectl v1.22.2源码链接工具不可读，未声称取得。本题用连续修订，不扩大到历史缺号等未核对边界。本轮仍为书面，无服务器操作。
- 当前PC-Q5待首答，PC-Q1–PC-Q4待首轮后集中反馈。只本地保存Markdown，不逐题checkpoint／派单；时长未知，P33／S1、旧清理与帮助边界不变。

### 4.109 2026-12-14：保存 PC-Q5 首答，继续 PC-Q6 排障与验收

- 用户提交PC-Q5a／b／c，原文与判读保存到[评估报告](assessments/2026-12-14-第五章Pod控制器.md)第4.6节。默认7／v2、指定目标6、回滚后v1与新修订9正确；副本数答2，回滚范围待补证。保留旧D2中“不改replicas”的正确证据，本轮不直接降级或撤销。
- 回滚命令的动作、资源类型、对象、Namespace、目标参数选择正确；对象／Namespace两处反引号可能是排版，也可能是字面输入，待首轮后澄清，不立即当作Bash命令真实执行失败，更不擅自执行。当前仅书面首答，无新增操作证据。
- 首轮继续，不立即纠正副本数。已布置PC-Q6，完整背景／模板见报告第4.7节：v1.22.2假设的assessment-lab/orders-api，3副本、maxSurge1／maxUnavailable0，镜像v1→v2；提交configured、发布等待120秒超时；旧3Pod均Ready，新Pod orders-api-7b8d9c6f5d-k2mnp／容器api为CrashLoopBackOff、重启6、未Ready，日志／终止详情／事件尚未取到。a问可确认事实和根因证据边界；b由用户按序写2～3条命令与证据目的；c假设修复继续v2，列发布与业务响应验收。业务约定HTTP8080/version返回v2，不给排查命令、根因或答案，不要求真实操作。
- 归档Debug链接不可读；已查当前官方排查基础日志用法，结合既有v1.22真实取证与release-1.22 Deployment文档，不引用新版本专属debug特性。本轮只本地保存Markdown，不连接集群、不逐题checkpoint／派单；时长未知，P33／S1、旧清理与帮助边界不变。

### 4.110 2026-12-15：保存 PC-Q6 首答，接续 PC-Q7 DaemonSet

- 用户跨日期提交PC-Q6a／b／c，继续2026-12-14开始的[第五章评估报告](assessments/2026-12-14-第五章Pod控制器.md)，不新建重复报告，不从消息间隔推算学习时长。题设日期14日、首答15日分别保留。
- 首答与判读见报告第4.7节：a区分提交成功与发布失败、承认根因未知并需日志，主线正确。b选择describe与logs，describe多了不支持的-o wide；logs缺显式Namespace、未明确上一实例，取证目的较笼统。只记当前命令的可执行性与证据覆盖缺口，不假定真实执行失败或当前日志完全不可读；可选第3条空白不另扣。反引号仍待澄清排版／字面输入。
- c提出发布等待成功、3个Pod Running且Ready，以及逐Pod8080/version返回v2，发布与业务两层验收主线正确。没有逐字枚举Available／旧RS为0，不因此否定rollout status成功已涵盖的发布检查；访问命令按方法接受，本小问原本不要求可执行命令或假IP。HTTP状态码可后续规范补充，不把未明说扩大成整个验收失败。
- 已布置PC-Q7，完整题设／模板在报告第4.8节：v1.22.2假设的日志DaemonSet，nodeSelector logging=enabled、无匹配dedicated=infra:NoSchedule容忍，初始worker-a开启无污点、b开启有上述污点、c关闭无污点；a判断目标；b新增d开启／e关闭、均无污点后判断分布；c接续移除b污点，判断变化和是否手改期望副本数。数量按正常协调后的目标分布，不要求实操，不提供答案。
- 已读取当前官方DaemonSet基础节点筛选／容忍及kubectl describe参数说明，v1.22归档DaemonSet链接不可读如实保留；只用已在该版本存在的基础行为，不引入新参数。先保存首答，不提前纠错，首轮后集中反馈；当前PC-Q7待答。
- 本轮仅本地Markdown记录，未连接集群、未逐题提交或派单；日期变化不是新主题收尾／同步触发，不重复上传上一提交。旧实验清理、P33／S1与帮助边界不变，时长未知。

### 4.111 2026-12-15：记录 PC-Q7 首答，继续 PC-Q8 Job

- 用户提交PC-Q7a／b／c，原意与判读保存到[评估报告](assessments/2026-12-14-第五章Pod控制器.md)第4.8节。初始a／1、新增后a+d／2、移除b污点后a+b+d／3及无需手动调整均正确，标签／污点与自动协调的理由主线完整。c的“指定数量”按a中每节点1份的上下文理解，不擅自扩大成每节点任意副本的错误断言。
- 作答前无答案提示，未报告查资料；新增一次支持独立书面应用的间隔检查，不把三个连续小问算三次，不把旧T8讲解后通过改成首次独立正确，也不立即授级。首轮继续，暂不集中判题或立即重考。
- 已布置PC-Q8，完整题设／模板见报告第4.9节：v1.22.2假设的固定成功次数Job report-batch，completions5、parallelism3、restartPolicy Never，首快照succeeded4／active1／failed2，重试预算未耗尽、无其他失败条件；a问完成／剩余成功／失败计数，b问此刻是否必须再建两个来凑3并行；c接续唯一active成功后succeeded5／active0／failed2，问结果与是否再补运行Pod。只给配置与快照，不给规则答案或命令。
- 已核对release-1.22 Job官方文档的固定成功次数与并行控制，不涉及索引模式或新失败策略；当前PC-Q8待答，其后还有CronJob首测。无集群操作、无时长确认，本轮只本地Markdown保存，不逐题checkpoint／派单，P33／S1与旧清理状态不变。

### 4.112 2026-12-16：保存 PC-Q8b／c 首答，仅补问 PC-Q8a 漏项

- 用户提交PC-Q8模板，a三项均留空，b答不必再建两个、parallelism为“最多可以有3个pod并行被创建”；c答成功数5符合completions、Job完成，不需再补三个，“只有在还不满足completions时才需要启用这个参数”。原意、判读与顺序保存于[评估报告](assessments/2026-12-14-第五章Pod控制器.md)第4.9节。
- a按未填写记录，原因未知，不因c能判断完成就替填a，也不把空白认定不会／判错。b／c当前结论主线正确，“并行被创建”“启用”仅标待规范化表述，不推定其认为有累计3个限制或手动开关；不要求重写已答b／c，仍留待首轮集中反馈。
- 本轮只重贴PC-Q8a必要背景：v1.22.2假设的assessment-lab/report-batch，completions5，快照一succeeded4／active1／failed2，唯一active仍Running，失败预算未耗尽、无其他失败条件；问是否成功完成、尚需成功次数、Failed是否计入成功目标及理由。明确不用c的后续5／0／2快照，不给答案，模板仅保留a，允许不确定／不会。该补填不算另一独立检查；a补答后再接CronJob。
- 用户环境日期更新为16日，并通过Codex客户端时间工具确认currentDate=2026-12-16、Etc/GMT-8，等同Asia/Shanghai的UTC+8；记录按客户端日期，跨日期继续原报告，不新建正式session或推算学习时长。
- 修改前已核对git status，仍仅本会话学习文件；本轮无服务器连接或实操，不浏览重复版本资料、不给新题答案，只本地Markdown保存，不逐题checkpoint／派单。旧清理、P33／S1与帮助边界不变，远端未核实。

### 4.113 2026-12-16：补齐 PC-Q8a，布置首轮最后一题 PC-Q9

- 用户补答PC-Q8a：未完成，因成功4未达completions5；还需成功1次；Failed不计成功。三项核心判断正确，“Failed不是completions”按失败不是成功完成理解，可后续规范表述，不扩大成错误概念。补问只重贴背景未讲答案，保留首次漏填与本次有效填写，不重问b／c，不把补答算独立新题。详见[评估报告](assessments/2026-12-14-第五章Pod控制器.md)第4.9节。
- PC-Q1–PC-Q8已齐，已布置首轮最后一题PC-Q9，完整背景／模板见报告第4.10节：v1.22.2假设的assessment-lab/report-export，schedule=*/5 * * * *、Forbid，10:00的Job在10:05仍活跃；同Namespace另一独立audit-summary同配置、到10:05自身无活跃Job。a问频率和CronJob／Job／Pod分工，b问该时刻同CronJob是否新建／终止旧任务，c问另一CronJob是否受阻及策略范围。其他调度条件正常，时间同一控制器时区，不涉及换算／后续补跑，不给答案。
- 已读取release-1.22 CronJob概念文档，结合当前官方并发策略说明核对基础行为；归档任务链接不可读如实保留。不引入timeZone、startingDeadlineSeconds等未确认字段，不把本次跳过泛化成后续永不补跑，也不创建真实定时任务。
- 当前PC-Q9待首答，尚未集中反馈／赋级。答完后先展示首轮技能图、正确证据和缺口，再按已确认流程及用户选择补弱与综合检查；首轮结束不自动等于全部两次独立证据齐备或评估收尾。只本地Markdown保存，不连接集群、不逐题提交／派单，实际时长未知，P33／S1与旧清理状态不变。

### 4.114 2026-12-16：完成九题首轮，集中反馈技能图与缺口

- 用户提交PC-Q9a／b／c，九题全部答齐。a频率每5分钟正确，但把CronJob主要对象答为“job的pod”、Pod创建管理者归CronJob，漏Job中间控制层；b跳本次新Job、旧Job继续及理由正确；c另一CronJob不受阻且按自身活跃状态判断合理，集中反馈只规范作用于同一CronJob名下Jobs，不把用词不全直接判为范围结论错。原答见[评估报告](assessments/2026-12-14-第五章Pod控制器.md)第4.10节。
- 已完成首轮集中反馈：按报告第5.1节逐项保留正确点并说明职责／Ready计数、收养归属、spec.replicas与修订、滚动正数预算、模板回滚范围、describe与logs参数、CronJob→Job→Pod等纠错。PC-Q7／Q8主线正确，不机械重讲；Q8漏项补答不判错、不另计独立题，Q5／Q6反引号按排版／字面待澄清，不当真实执行证据。本轮反馈后的答案应记已解释未复测，不能反填首答。
- 已核对T8／J1原始帮助记录及D／RB证据边界，保留报告第2节初始图并在第7节新增首轮图。书面九项待补证、目标4；实操PC01／PC03–PC06待补证，PC02／PC07–PC09未评估。正式已确认4级书面0／9、实操0／9是证据统计，不是正确率或九项零分；当前未给或降低数值等级。Q7／Q8各有一次完整间隔应用，旧帮助后表现不能造为第二次独立通过，其他已正确评分点复用，后续只补缺口。
- 无未答首测题。建议先补控制器职责与副本／Ready计数，再补模板／修订／回滚／预算及命令精度，用户可选择先补或继续P33 Service，当前不自动新出复盘题或阻断下一章；命令排版另作文本确认。收到选择后按已确认范围继续，完整重贴题设，紧接讲解不算独立无提示检查。
- 本次已查release-1.22 Deployment仅Pod模板回滚、CronJob／Job分工和当前官方RS归属；GNU Bash某手册页工具不可读，不声称读到。无新集群连接／修改或实操。首轮结束不等于整个评估收尾，不为同步强行结束；只本地Markdown保存，用户结束／明确同步或评估收尾时再checkpoint／派单。实际时长未知，未生成正式session记录，P33／S1与旧清理状态不变。

### 4.115 2026-12-16：选择补职责与计数，排版疑点解决，布置 PC-Q1a-R1

- 用户明确选择“先补职责与副本计数”，并确认PC-Q5b／PC-Q6b反引号“仅聊天排版”。排版点已解决，不按Bash实际反引号输入判错；PC-Q5b的动作／资源定位／修订参数书面正确。PC-Q6b的具体参数与取证覆盖按原答另评，排版确认不证明真实执行或其他错点已改正，也不推广为所有未来命令的排版假设。
- 已进入[评估报告](assessments/2026-12-14-第五章Pod控制器.md)第5.3节辅导练习PC-Q1a-R1，针对原PC-Q1a的Ready不足补第4个误判，关联PC01／PC03。相较原题明确改为期望4；快照A现有4个非终止受控Pod、Ready2；快照B独立判断D已彻底删除后现有3个、Ready仍2，RS尚未调整。只问各快照是否创建、几个以及比较哪两个数量，不重算已正确识别的计数或重复完整首测。
- 完整版本／对象／状态／归属／并发边界及空白模板已保存报告，发题时完整重贴。当前待答；因首轮反馈已讲原理，按PC-T01辅导后练习记录，不算新的无提示首测、不将两个快照算两次独立检查，不据练习布置提高等级。收到后再逐步衔接容器重启与Pod补建职责，不一次重做整套九题。
- 修改前核对git status；客户端时间工具确认2026-12-16、UTC+8。本轮仅本地Markdown保存，不连接集群、不新设实验，不逐题checkpoint／派单；评估未收尾、实际时长未知，P33／S1和旧实验清理状态保持。

### 4.116 2026-12-16：R1数量判断正确，解释Failed补建边界并布置职责R2

- 用户R1答A不补、B补1，已能用现有RS受控活跃数量说明，动作判断正确。A中“后续可能Ready所以暂时不补”的因果需规范为当前活跃数量已达目标；即使一直未Ready也不按Ready缺口追加。共同依据写Deployment.spec.replicas与RS活跃数，在本题同为4的场景数值对应成立，但更精确是RS自身spec.replicas与活跃Pod数，Deployment控制器负责协调各RS目标。原答与反馈保存于[评估报告](assessments/2026-12-14-第五章Pod控制器.md)第5.3节，不把精确化解释补成用户已独立回答。
- 用户另问“如果rs控制下的pod已经无法拉起，failed了，rs是否会补建pod”。已解释Pod整体phase=Failed会被排除活跃计数，若低于该RS目标则尝试补建新Pod；旧Failed对象即使还在API中也不计活跃，补建不是复活旧对象。容器CrashLoopBackOff不自动等于Pod整体Failed，Pending／Running未Ready仍可能计活跃；补建不保证错误模板导致的问题消失。问答见报告第5.4节，状态为已解释未独立验证。
- 本轮实际读到v1.22.2核心源码：RS先FilterActivePods，再以len(filteredPods)与rs.Spec.Replicas比较；IsPodActive排除Succeeded／Failed／标记删除。并核对v1.22 Pod生命周期，源码来源写入报告。不把实现阅读当作真实集群输出，没有连接服务器。
- 已接续PC-Q1b-R2（PC-T02），完整背景／模板在报告第5.5节：v1.22.2假设的已绑定api-a、单容器api、Always、退出1，Pod对象仍在且未整体Failed；Deployment／RS控制循环暂不工作，但API Server、节点kubelet／containerd正常。只问是否尝试容器重启、组织者／依据／运行时，以及控制器暂停的影响；不给答案，不重考已答对UID或整条补建调度链。当前待答。
- 用户已选补弱，R1和R2均记辅导后练习／迁移，不作为独立首测或立即晋级；先前正确／帮助记录保留。客户端确认2026-12-16 UTC+8，时长未知；只本地Markdown保存，不新设实验、不逐题checkpoint／派单，P33／S1、旧清理状态不变。

### 4.117 2026-12-16：R2容器恢复职责正确，接续R3分层副本目标

- 用户PC-Q1b-R2答仍会重启，依据Always，由节点kubelet组织、容器运行时执行；以Pod未删除／未Failed和节点侧按策略工作说明不需RS直接处理此次容器恢复。主线正确，“不会影响RS控制器”按上下文规范为“RS控制器暂停不会阻断已有Pod内部这次重启”，不作为新概念错误或要求重写，也不扩张成认为单个Pod活跃即可证明整个RS数量达标。原答与反馈见[评估报告](assessments/2026-12-14-第五章Pod控制器.md)第5.5节。
- 已布置PC-Q1c-R3／PC-T03，完整假设／模板见报告第5.6节：v1.22.2的assessment-lab/billing-api，Deployment目标4、滚动过程允许暂时多1；旧RS自身目标3、活跃3、Ready3，新RS自身目标2、活跃1、Ready0。固定表中目标先判断各RS本轮补建数量，再问后续由谁协调哪些对象的哪个字段。不提前给0／1或组件／字段答案，不计算滚动预算或重考已正确的节点恢复职责。
- R1和R2辅导后正确均为有效进步证据，RS自身目标来源与Failed边界的讲解／练习状态分别保存；不把欠缺独立核验说成没有理解，也不据单题即时晋级。首轮原答、初始／首轮图、旧实操与帮助边界保留。
- 修改前核对git status，客户端日期确认16日UTC+8。无服务器连接、无真实发布／停止操作，本轮沿用已核对的v1.22官方资料，未声称重新浏览；只本地Markdown保存，不逐题checkpoint／派单，评估未收尾、时长未知，P33／S1与旧清理保持。

### 4.118 2026-12-16：R3计数正确，澄清字段读写与分工并给具体续练

- 用户R3旧RS补0、新RS补1及理由正确。对后两问明确“不理解后续／调整对象字段”，分别给出补建候选RS、滚动更新候选DaemonSet，并都把字段题理解为读取Deployment.spec.replicas；保留这些原答及疑问，不仅按错词机械判整题失败。详见[评估报告](assessments/2026-12-14-第五章Pod控制器.md)第5.6节。
- 助手承认原题把RS执行目标和父控制器改目标连问、表述抽象，直接澄清读取与写入：Deployment控制器读Deployment.spec.replicas和策略，改写下属RS各自spec.replicas；RS控制器再读自身目标、创建／删除Pod对象。DaemonSet控制器处理DaemonSet资源，节点kubelet／运行时的执行层已在R2正确，不重复考。依据本轮读取v1.22.2 deployment/sync.go的RS更新实现与既有官方资料，未执行集群更新。
- 已安排同编号PC-Q1c-R3续练／PC-T03b，完整背景在报告第5.7节，条件明确改为更新收尾：Deployment目标仍4，新RS目标4且4Pod均Ready／Available，旧RS目标1且现1Pod，总量5允许。只问“谁向API Server发起旧RS.spec.replicas从1改0的更新请求”“谁见目标0后发起旧Pod对象删除请求”及先后关系，区别于节点实际停止容器，不让用户猜抽象问法或重答已通过的数量。
- 当前续练待答；本轮已经直接讲解正确分工，后续答对记辅导后，不反填原答案或虚算独立检查，不即时授级。客户端日期确认16日UTC+8，时长未知；无服务器连接或实操，仅本地Markdown保存，不逐题checkpoint／派单，P33／S1与旧清理状态不变。

### 4.119 2026-12-16：R3具体动作对应正确，接续终态与副本计数

- 用户PC-Q1c-R3具体动作续练答：旧RS.spec.replicas从1改0由deployment发起，目标变0后的Pod删除由RS控制器发起；先后关系写为Deployment.spec.replicas是上层输入，传给RS.spec.replicas，再由RS控制器具体更新。完整回答与帮助顺序见[评估报告](assessments/2026-12-14-第五章Pod控制器.md)第5.7节。
- 两个控制器对应正确，“deployment”按题意理解为Deployment控制器；最后“具体更新动作”略泛，不据此判全部错误。助手规范为Deployment控制器先改旧RS目标1→0，RS控制器再观察目标0／活跃1并请求删除旧Pod，Deployment目标始终4。精确先后由助手补充，不改写为用户独立回答，不再要求同题复述；记PC-T03b辅导后正确对应，无正式等级变化。
- 已布置PC-Q1a-R4／PC-T04，完整背景与空白模板见报告第5.8节：v1.22.2假设、assessment-lab/billing-api稳定非滚动、单RS自身目标3；A整体Running且Ready，B整体Running但容器CrashLoopBackOff且Always，C整体Failed且旧对象保留，全部受该RS控制、未标记删除，控制器和创建条件正常。问计入的活跃数、补建数与理由，以及C对象保留是否阻止补建；不预填答案、不要求集群输出。
- 当前R4待答，Failed边界曾在用户追问时解释，保留辅导帮助，不将本题当无提示原始首测或即时定级。原答／首轮图／实操历史保留；只本地Markdown保存，未连接服务器、未逐题提交上传，评估未收尾，实际学习时长未知，P33／S1保持。

### 4.120 2026-12-16：R4终态计数三项正确，接续定时任务职责分层

- 用户PC-Q1a-R4答活跃2、补1，并解释目标3与活跃受控数差1；C整体Failed不活跃，旧对象保留不阻止补建。三项及核心依据正确；B的CrashLoopBackOff不改变题设整体Running。完整答案见[评估报告](assessments/2026-12-14-第五章Pod控制器.md)5.8节，记PC-T04辅导后应用通过。
- 先前Failed追问已有这次书面应用支持，不再作为当前仅解释未验证卡点；保留历史当时状态。无新实操，不拆小问凑独立次数或即时授级，R1–R3正确点不重问。
- 已布置PC-Q9a-R5／PC-T05，完整题设与模板见报告5.9节：v1.22.2、assessment-lab、CronJob export-report在10:00已生成Job J，J目标成功1／并行1／backoffLimit3／Pod Never。首次Pod Failed，J仍可重试；仅假设CronJob控制循环暂停，Job控制器、API Server、调度及节点正常，对象保留。问创建J、管理其Pod的两个控制器及是否必须等上层恢复才可补建；不预填答案、不重问频率／Forbid。
- 本轮已核对release-1.22官方CronJob与Job说明。纯书面假设，无服务器连接或真实控制器暂停，继续保留辅导后帮助边界。Windows仅本地保存，无逐题checkpoint／派单，评估未收尾；旧清理、P33／S1及实际时长未知保持。

### 4.121 2026-12-16：R5首项正确，补Job职责与Never作用范围

- 用户PC-Q9a-R5答创建Job为cronjob（正确），创建和管理Pod为kubelet与运行时，且认为Never意味着不再重试、必须等CronJob控制器恢复后重建（后两项未通过）。原答与帮助顺序见[评估报告](assessments/2026-12-14-第五章Pod控制器.md)5.9节。
- 用户识别Never阻止本地自动重启的方向有正确部分，但混用了Pod／容器，并遗漏Job控制器；助手直接说明CronJob创建Job、Job控制器管理Pod API对象、kubelet组织运行时执行节点容器启动。Never不阻止Job创建新Pod；原题Job仍可重试且Job控制器正常，无需等CronJob恢复。已核对官方v1.22失败与重试说明。
- 已布置同编号PC-Q9a-R5针对性续练／PC-T05b，完整背景与模板见5.10节：v1.22.2、assessment-lab、export-report每10分钟，10:00已有J，成功目标1／并行1／backoffLimit3／Pod Never，首次P1 Failed、J仍可重试。现在10:01未到下次触发，改为仅Job控制循环暂停，CronJob和其他组件正常，对象保留且无人干预，问J能否自动补建、kubelet是否重启原容器。第一问已正确不重问；讲解后的续练不算独立首测。
- 当前续练待答。新暴露边界不抹去R1–R4、Q8成功计数或Q9并发规则的正确证据，不因单次失误即时降级；尚无已确认正式等级。无集群连接／真实控制器暂停，Windows仅本地保存，不逐题checkpoint／派单，评估未收尾；P33／S1、旧清理与未知时长保持。

### 4.122 2026-12-16：R5续练两项正确，接续收养归属与副本数量

- 用户PC-Q9a-R5针对性续练答：Job控制器暂停，所以J不能补建；Job控制器才是按规则“定时补建pod”的控制器。kubelet不重启原P1内退出容器，因为Never。两项结论和核心依据正确，详见[评估报告](assessments/2026-12-14-第五章Pod控制器.md)5.10节，记PC-T05b讲解后应用通过。
- “定时补建”规范为按任务目标与重试策略创建Pod，CronJob负责按时间创建Job；不只凭此词判整体仍混淆，不要求同题重写。R5原答及帮助顺序保留，不回填首测、不即时授级，R1–R4及Q8正确点继续有效。
- 已布置PC-Q2b-R6／PC-T06，完整背景及空白模板见报告5.11节：v1.22.2、assessment-lab、独立RS audit-worker目标2，selector app:audit，X／Y／Z均标签匹配且Running／Ready、未删除；X属audit-worker，Y无控制器，Z属仍存在的legacy-worker，引用有效且不被人为修改。问Y／Z收养资格及正常收养后还需新建几个Pod，不重考已正确的标签匹配、不预填答案。
- 本轮已读v1.22.2 RS的claimPods先于manageReplicas实现，并以官方ReplicaSet文档核对基础归属规则；归档页及controller_ref_manager.go的raw／GitHub入口工具不可读，不声称已读。只书面假设，无SSH或实操，Windows仅本地保存，不逐题checkpoint／派单；评估未收尾、实际时长未知，P33／S1和旧清理保持。

### 4.123 2026-12-16：R6归属与数量三项正确，接续扩缩容与修订

- 用户PC-Q2b-R6答Y可收养（无控制器ownerReference），Z不可（已有legacy-worker控制）；收养Y后加原X已有2个活跃受控Pod，满足audit-worker.spec.replicas:2，无需新建。三项及核心理由均正确，完整原答见[评估报告](assessments/2026-12-14-第五章Pod控制器.md)5.11节，记PC-T06辅导后迁移通过；原题已给所有标签匹配，不要求机械重写。
- R6不再待答，原Q2b错误和首轮帮助保留；不拆同题三小问凑独立检查或直接授级，R1–R5进步及其他首测正确点继续有效。
- 已布置PC-Q3a-R7／PC-T07，完整背景与模板见报告5.12节：v1.22.2、assessment-lab/checkout-api，初始spec.replicas2、当前及历史最大修订12、APP_VERSION v1，历史未发v2。A仅扩为4且模板不变并稳定；B承接A，仅改Pod模板内api容器APP_VERSION v1→v2，副本保持4，发布成功。问两步是否产生新修订、当前编号及理由，不重问原已正确的扩容不建新RS；不预填答案。首轮已解释模板边界，按辅导后迁移记录。
- 本轮已核对release-1.22 Deployment文档的修订触发相关段落。纯书面假设，无SSH／集群操作，Windows仅本地保存，不逐题checkpoint／派单，评估未收尾；P33／S1、旧清理及实际时长未知保持。

### 4.124 2026-12-16：R7修订边界两项正确，接续回滚范围综合复测

- 用户PC-Q3a-R7答A不产生新修订、仍12，因为只改spec.replicas未改Pod模板；B产生13，因为修改spec.template中api容器APP_VERSION v1→v2。两项结论、编号及理由正确；文字“生产”按上下文视为“产生”，不作为概念错误。完整原答见[评估报告](assessments/2026-12-14-第五章Pod控制器.md)5.12节，记PC-T07辅导后应用通过。
- 原Q3a任何Deployment变更都会增修订的首答保留，R7不再待答；不把同题连续两步当两次独立检查或立即授级。R1–R6及其他历史正确证据继续有效。
- 已布置PC-Q5c-R8／PC-T08，完整背景及模板见报告5.13节：v1.22.2、assessment-lab/checkout-api，当前和历史最大修订13、APP_VERSION v2、spec.replicas4且4Ready；保留12=v1、13=v2，模板只差环境变量。发布记录显示12最初为2副本，后扩至4再发布13。现在仅指定回滚至12且成功，无额外扩缩容／apply／HPA／并发，问恢复后的版本、副本、当前修订及理由，不预填标准值、不要求命令。原Q5版本恢复及新修订判断正确证据保留，本次为综合复测，重点副本边界。
- 回滚规则沿用已核对的release-1.22官方资料，本轮未重新浏览或连接集群。纯书面，Windows仅本地保存，无逐题checkpoint／派单，评估未收尾、时长未知；P33／S1及旧清理状态保持。

### 4.125 2026-12-16：R8修订数字笔误已确认，接续滚动更新预算

- 用户PC-Q5c-R8首答v1／副本4／修订15，理由包含默认回到上一修订及模板变化会增修订；版本和副本数首答正确，模板触发修订的方向正确。助手指出一次指定回滚应从最大13增加一次至14后，用户立即说明“修订号更新为14，刚刚打字打错了”。按用户确认记录笔误已更正，不继续追问或把15判为已确认概念误解，不抹去历史正确证据；原答和澄清顺序见[评估报告](assessments/2026-12-14-第五章Pod控制器.md)5.13节。
- R8三项结果v1／4／14正确，记PC-T08辅导后应用与数字笔误更正，不算两次独立检查或立即授级。题设是指定回滚12，原理由中的默认回滚措辞已规范；本例两种目标恰好相同，不仅凭措辞推断其不会指定目标，不重问已正确的命令。原计划修订号短续问因用户已澄清而取消，未新增待答。
- 已布置PC-Q4a／Q4b-R9／PC-T09，完整题设及模板见报告5.14节：v1.22.2、assessment-lab/catalog-api，目标7、RollingUpdate、maxSurge绝对数2、maxUnavailable25%；旧RS活跃7且Available7，新RS活跃2且Available0，均未删除，判断期间无其他状态变化。问百分比计算／取整值／方法、可用下限及能否缩2个旧Available Pod、最多几个和理由。直接给Surge绝对数，不重复已正确的Surge取整；不预填答案。
- 沿用已读release-1.22官方预算规则，本轮未重新浏览、连接集群或执行回滚；纯书面，Windows仅本地保存，不逐题checkpoint／派单，评估未收尾，时长未知；P33／S1与旧清理保持。

### 4.126 2026-12-16：R9预算与动作全部正确，接续命令取证

- 用户PC-Q4a-R9答7乘25%=1.75，最大不可用数向下取整1，可用下限7-1=6；Q4b-R9答当前可用7、下限6，缩2不满足，最多缩1。两部分全部计算、结论和理由正确，已依据可用预算判断缩容，不再只看总Pod数。原答见[评估报告](assessments/2026-12-14-第五章Pod控制器.md)5.14节，记PC-T09辅导后迁移通过；仅限题设不变快照，不扩张为整个更新永远最多缩1。
- R9不再待答，原Q4首答及帮助历史保留；同题小问不凑多次独立检查，不即时定级，R8数字笔误确认等既有证据不撤销。
- 已布置PC-Q6b-R10／PC-T10，完整背景及模板见报告5.15节：kubectl与Kubernetes v1.22.2书面假设，当前默认namespace为default且不修改context，故障Pod位于assessment-lab，名payment-api-6bc7f8d9b6-m4qrs。两个容器api／metrics，metrics正常，api CrashLoopBackOff且重启6次，上一实例日志仍可获取。写两条命令及证据目的，先取api上次终止原因／退出码与Pod事件，再只取api上次已终止实例日志；不预填命令、不要求执行。原Q6诊断与两层验收正确，不重考。
- 本轮v1.22.2 kubectl固定标签源码入口工具不可读，未声称取得；已读官方logs／describe参数参考，仅采用旧版本已使用的基础定位与上一实例日志功能，不引入新参数。无SSH／集群操作，Windows只本地保存，无逐题checkpoint／派单；评估未收尾，P33／S1、旧清理与实际时长未知保持。

### 4.127 2026-12-16：R10取证主线正确，仅日志参数拼写待更正

- 用户PC-Q6b-R10首条为describe目标Pod并指定assessment-lab，正确；Pod名反引号按聊天排版处理，不重新询问或推断已执行。第一条证据目的为退出状态码和事件，助手规范为api上次Terminated的Reason／Exit Code与Pod Events，保持正确主线，不补成用户逐字独立给出的字段。
- 第二条logs已准确定位Namespace／Pod／api，并使用意图指向上一实例的参数，但把--previous拼为--pervious，原样参数无效；用户证据目的为api终止实例前的日志。取证意图正确、命令拼写待改，助手已直接给出正确拼写，不按整个概念不会或真实执行失败处理。完整原命令与反馈见[评估报告](assessments/2026-12-14-第五章Pod控制器.md)5.15节。
- 已给同编号PC-Q6b-R10参数更正续答／PC-T10b，完整背景／空白模板见报告5.16节：v1.22.2、默认default且不改context，目标assessment-lab/payment-api-6bc7f8d9b6-m4qrs，有api和metrics，仅写读取api上一已终止实例日志的修正命令。上一实例日志仍可获取；不重做第一条、不重复已正确证据目的、不要求执行。已给答案拼写后的更正不算新独立检查。
- 本轮沿用已读官方logs／describe参考，未重新浏览、SSH或执行用户命令。R1–R9、原Q6诊断／验收及R8笔误确认继续保留，不即时改等级；Windows仅本地保存，无逐题checkpoint／派单，评估未收尾，P33／S1、旧清理与实际时长未知保持。

### 4.128 2026-12-16：R10更正通过，补弱阶段完成并进入综合书面核验

- 用户已写出正确日志命令：kubectl logs payment-api-6bc7f8d9b6-m4qrs -n assessment-lab -c api --previous。Namespace／Pod／容器／上一实例选择正确，日志参数拼写已解决，不再待答；完整记录见[评估报告](assessments/2026-12-14-第五章Pod控制器.md)5.16节。记PC-T10b已直接给拼写后的更正，不算新独立检查或真实执行，不反填原答。
- R1–R10及续答均已完成，新增补弱阶段小结5.17与现状7.3节，保留各题原答、R8笔误确认、提示与正确应用证据。阶段完成不等于所有知识点已独立验证、整章评估收尾或实操达标；源清单原理等继续进入综合核验，不为凑流程重做原题。
- 已按既有确认范围布置PC-C1新场景综合复测，覆盖PC01／PC02／PC03，完整题设／模板见6.2节：v1.22.2、assessment-review/invoice-api，Deployment与唯一RS目标3、选择器app=invoice，表中A／B／C由本RS控制（A Running Ready，B Running未Ready，C整体Failed），D无控制器、E归其他仍存RS，全部标签匹配且未删除，第一轮阶段不变。B的单个api容器反复退出、Pod Always；之后原样apply磁盘副本2且其他字段一致的清单。问收养与数量、节点容器恢复、apply目标及线上／文件独立原理，不预填答案。
- 本阶段逐项核对独立性，复用合格历史证据，不因过去有教学就永久排除隔开内容后的独立表现；同题小问仍不能虚算多次。当前综合C1待答，无服务器连接、新实操或实际输出。沿用已核对的v1.22基础行为，实际学习时长未知；整体评估未收尾，Windows只本地保存，不逐题checkpoint／派单，P33／S1及旧清理保持。

### 4.129 2026-12-16：PC-C1部分作答，先分批补齐C1a

- 用户提交PC-C1完整模板，但只在“可收养候选Pod及理由”栏填“D，D”，未给理由，其他所有栏为空。保存原文并理解为只提供D的选择，不把重复D计作两个Pod，不猜测误发或不会，不将空白判错。详见[评估报告](assessments/2026-12-14-第五章Pod控制器.md)6.2节。
- 当前未形成C1a完整判断证据，未调整等级或撤销旧通过。助手将本轮组织缩至C1a，仅请补选择D的理由与E判断、正常协调后受控活跃Pod名单／数量、新建数及理由；C1b／c保留待答，不擅自取消或记失败。
- 续答重贴v1.22.2、assessment-review/invoice-api、Deployment和当前RS目标3及A–E表，条件不变，明确后续apply尚未发生。没有确认D正误、讲解收养／活跃规则或提供计算答案；分批续答属于原PC-C1，不虚算新独立检查。后两小问稍后发问时仍需重贴其必要背景。
- 仅本地保存，未浏览、连接集群或执行命令；R1–R10已完成、原答／帮助及R8笔误确认保留。评估继续而非收尾，无新实操和等级变更，P33／S1、旧清理及未知时长保持，不逐题checkpoint／派单。

### 4.130 2026-12-16：C1计数与源目标正确，容器恢复组织者需巩固

- 用户补交C1三个小问：a候选仍为“D，D”，活跃A／B／D共3、不新建的数量和理由正确；D选择对但未展开D／E收养理由。b为RS组织重启、kubelet和运行时执行、Always，组织者错误而策略及运行时参与方向正确。c为apply目标2及线上改动不影响磁盘文件，两项主结论正确、原理表述概括。原答与分批无新增解法提示的过程见[评估报告](assessments/2026-12-14-第五章Pod控制器.md)6.2节；不因“不需要新建吧”否定正确计数。
- 助手直接规范D标签匹配且无控制器、E已有他属控制器；kubelet按restartPolicy组织Pod内容器恢复，运行时执行，RS负责活跃副本数量缺口；线上API资源与磁盘清单独立，线上操作不自动回写文件。这些补充不反填为用户独立解释。已重读v1.22官方Pod生命周期重启策略段，无集群连接。
- C1b新场景再次混淆，不抹去R2曾正确的证据、不立即调等级。当前只布置PC-C1b-R1辅助对照，完整题设／模板见6.3节：v1.22.2、assessment-review/invoice-api，Deployment／RS目标3，收养后A／B／D活跃，B单容器api、Pod Always，后续apply未发生。两个独立分支：甲仅api退出且B仍Running未删除，乙B已删除且余A／D；问甲是否新建及组织／执行组件、乙是否新建／数量及理由。分工已给，记辅助应用，不算新独立检查，不重做C1全部小问。
- 仅本地学习文档保存，无真实重启／删除／apply或实操输出，整体评估未收尾、时长未知；R1–R10原答、R8笔误确认与历史正确保留，Windows不逐题checkpoint／派单，P33／S1及旧清理保持。

### 4.131 2026-12-17：C1b对照练习正确，接续C2a更新预算综合复测

- 用户甲答不新建，因为B仍Running、属受控活跃，A／B／D仍满足目标3，kubelet组织容器恢复、运行时执行；乙答补1，因为B删除后仅余A／D，距目标3差1。两分支结论、组件与数量理由均正确，详见[评估报告](assessments/2026-12-14-第五章Pod控制器.md)6.3节，辅助对照通过，不再待答。
- 分工已在12月16日讲解，17日续答仍按该辅助题记录，不凭日期变化算新独立检查，不反填原C1b错误或抹去R2正确。跨日沿用12月14日报告，当前等级未变，实际学习时长未知，不推算为一天或半小时。
- 已布置PC-C2a新场景综合复测，当前只发该小问，完整背景／模板见6.4节：v1.22.2、assessment-review/report-api，目标6、v2更新v3、Surge30%／Unavailable30%；旧RS活跃6且可用6，新RS活跃2且可用0，均未删除，无其他活跃副本、HPA或并发，判断期间状态不变。问两预算计算／取整、总量上限／可用下限及能否新增1、缩旧1与理由，不预填规则或答案。R9与本题之间已有取证、C1等内容，独立性按实际帮助核对，不预判通过；未出的后续部分不算待答。
- 沿用已核对的v1.22官方基础规则，无重新浏览、SSH或实验执行；只本地文档保存，未因跨日或单题完成checkpoint／派单。整体评估未收尾，P33／S1、原答帮助与旧清理状态保持。

### 4.132 2026-12-17：C2a通过并确认PC04书面4，接续指定回滚综合复测

- 用户C2a答6×30%=1.8，Surge向上取2、Unavailable向下取1，上限8／下限5；不能再增新1，可以减旧Available1，结论和计算正确。理由在题设上下文中成立，助手精确化为总6+2=8、可用6-1=5；不把“已有2个新Pod”简写自动判成永久新Pod上限的概念错误。原答及反馈见[评估报告](assessments/2026-12-14-第五章Pod控制器.md)6.4节。
- 经范围与独立性审查，R9已隔开先前教学及其他内容，发题未给算法或结果，正确完成新场景预算与可用性动作；C2a又隔开命令／C1，亦无该题额外解法提示且正确。每题只计一次，不拆小问；旧D1b主线支持新旧RS更新关系。故PC04书面从待补证确认4，依据与当前九项技能图见7.4节；不能因阶段叫“辅导后迁移”永久排除后续延迟无提示表现。实操仍待补证，其余八项不自动赋级，无机械降级，当前书面确认1／9而非百分比。
- 已布置PC-C2b，完整题设／空白模板见6.5节：v1.22.2、assessment-review/report-api，仍取C2a原快照，未实际增减Pod。当前和历史最大22、APP_VERSION v3、目标6，旧v2有6可用／新v3有2不可用；补充保留历史19=v1、21=v2、22=v3，模板只差环境变量且均可恢复，发布19时曾目标2。现在仅指定回滚19并假设成功，无其他模板／副本／apply／HPA或并发改动，问版本／目标副本／当前修订与理由，不提供解法、不重问已正确的命令。
- 沿用已核对的v1.22官方Deployment基础行为，本轮无重新浏览、SSH或实操。PC04单项书面确认不代表整章／知识主题收尾，Windows仅本地保存，不逐题checkpoint／派单；整体评估继续，P33／S1、旧清理、R2／R8／R10等原证据和实际时长未知保持。

### 4.133 2026-12-17：C2b指定回滚结果正确，接续源清单与故障取证

- 用户C2b答APP_VERSION=v1、Deployment.spec.replicas=6、当前修订23，并解释指定19恢复对应版本、回滚不改当前副本、Pod模板环境变量改变使修订增加。三项及理由完整正确，见[评估报告](assessments/2026-12-14-第五章Pod控制器.md)6.5节。给定非相邻目标与最大22，发题无额外解法提示，记相关回滚点一次独立新场景应用；同题不拆次数、不反填原Q5首答。
- C2b不再待答，PC05回滚结果支持增强，但整项仍要结合源清单同步等确认范围；不只凭这道题自动定级。PC04书面4保持，实操与其余整项待补证，无新等级变更。
- 已布置PC-C2c，覆盖PC05源清单同步及PC06取证，完整题设／模板见6.6节：v1.22.2、assessment-review/report-api回滚成功后v1／目标6／修订23，磁盘report-deployment.yaml仍副本6、api模板APP_VERSION=v3，其余合法且与线上相同。同事原样普通apply被API接受，随后新Pod report-api-7d8f6c9b5f-k2mnp的api重启5次CrashLoopBackOff，metrics正常，上一终止日志仍可获取；默认Namespace为default且不改context。问期望版本、保持v1时文件同步项及值、详情和api上一日志两条命令；不预填解法，不要求执行／输出。
- 本轮归档声明式配置页不可读，已用官方当前文档核对普通客户端apply比较显式文件值与线上值的旧有机制，不引入SSA新专题；logs／describe沿用已核对基础参数。未SSH或修改实验文件，当前故障是新一次假设apply后的状态，不否定C2b回滚成功。整体评估未收尾，Windows只本地保存、不逐题checkpoint／派单；P33／S1、旧清理和实际时长未知保持。

### 4.134 2026-12-17：C2c通过，确认PC03／PC05书面4并接续证据定位

- 用户C2c答apply后期望v3，因源清单模板为v3；保持v1应改report-deployment.yaml中的APP_VERSION为v1。describe与logs两条命令均正确定位assessment-review/report-api-7d8f6c9b5f-k2mnp，日志明确-c api --previous。证据目的“pod状态码／重启消息”主线正确，助手精确为api上次Reason／Exit Code与Pod Events；不把措辞规范当概念错误，也不反填为原文。完整答复见[评估报告](assessments/2026-12-14-第五章Pod控制器.md)6.6节，C2c通过，不再待答、不重写命令。
- 完成证据审查：PC03由R4与C1a两个不同场景的延迟无额外提示活跃计数／补建判断，结合旧Q3扩缩容／源文件覆盖、R3自身目标及R7字段证据，书面确认4；不能把C1b的组件混淆扩散到PC03或因C1a未展开D／E理由抹去完整数量解释。PC05由原Q5默认／指定、延迟R7／R8对应评分点、C1文件判断及C2b完整回滚＋C2c源同步覆盖核齐，书面确认4；C2b／c同一故事合一次检查，R8笔误不新增次数，不凭一问直接定级。PC04书面4保持，当前书面确认3／9，非百分比；实操均不自动升级，完整依据及技能图见7.4节。
- 已布置PC-C3a独立证据定位／修复场景，覆盖PC06并联系模板／恢复，完整题设及模板见6.7节：v1.22.2、assessment-review/orders-api目标3，旧v1正常、新v2容器api崩溃；题设应用自定义APP_PORT要求整数8080，Deployment模板却abc。提供假设退出Error／Exit1、BackOff及fatal端口类型日志，问直接原因与证据、修复对象／配置位置／值、仅删故障Pod能否根治。不给解法，不要命令或实操输出，尚未发出的后续小问不记待答。
- 本轮仅本地阅读／保存，沿用已核对v1.22基础行为，无浏览、SSH、实际实验或清单修改；等级确认不代表整章或知识主题收尾，Windows不逐题checkpoint／派单。P33／S1、旧清理、原答／帮助与实际时长未知保持，整体评估继续。

### 4.135 2026-12-17：C3a根因与修复核心正确，接续恢复职责及验收

- 用户C3a依据FATAL端口日志指出APP_PORT=abc无法转整数，选择改Deployment orders-api中的该环境变量至8080，认为只删Pod会继承错误配置而继续失败。三问核心结论、对象位置和目标正确，见[评估报告](assessments/2026-12-14-第五章Pod控制器.md)6.7节；不因“不完整YAML未写引号”推翻本来只要求目标值的正确回答，不扩张其“新Pod一直更新”为确定的持续重建错误理解。
- 补充实际YAML应为value字符串"8080"，应用从字符串再解析整数；本轮已直接读取k8s.io/api v0.22.2 core/v1/types.go的EnvVar.Value string，核对应版本。格式补充记助手说明，不反填用户原文或要求重答／执行apply；未在此轮透露下一小问的容器恢复组织者。
- 已布置PC-C3b，完整背景／空白模板见6.8节：同一v1.22.2、assessment-review/orders-api目标3，阶段一未修复时api因abc退出1重试，Pod仍Running未删除、Always且无钩子或探针终止干预，问组织／实际执行组件和配置依据；阶段二已改Deployment模板APP_PORT为字符串8080并提交v2发布，尚未验收，业务HTTP8080/version目标v2，问发布状态与业务响应证据及期望。不预填主体／完整验收答案、不要求命令或真实输出；C3a／b同一综合场景，不拆多次独立检查。
- PC03／04／05书面4保持，PC06当前命令与证据修复核心通过、验收继续核齐，其他点与实操仍分别处理；无新实操或等级变化。Windows只本地保存、不逐题checkpoint／派单，整体评估未收尾，P33／S1、旧清理、原答帮助及实际时长未知保持。

### 4.136 2026-12-17：用户结束学习，保存阶段进展并请求GitHub同步

- 用户明确表示先到这里、准备睡觉，并要求提交到GitHub和查看当前进展。本次停止出题，PC-C3b未作答，暂停保留、不计错；不是第五章评估完成或知识主题已达标。
- 本阶段已完成9项首测、R1–R10补弱及续练、综合C1、C2a／b／c和C3a；原答、纠正过程、实际帮助与独立性证据保存在[第五章评估报告](assessments/2026-12-14-第五章Pod控制器.md)。PC03扩缩容与受控活跃Pod计数、PC04滚动更新、PC05修订／回滚／源清单同步已确认书面4级，共3／9项；不换算整体掌握百分比。
- 最新C2c取证命令正确，C3a能依据APP_PORT=abc的应用日志定位配置错误、选择Deployment模板修复至8080并说明只删Pod不能根治；实际env.value应为字符串"8080"的格式由助手补充。PC06整项仍等恢复后的发布／业务验收证据，不能只凭该小问晋级。
- 下次优先续PC-C3b，重贴6.8节的完整必要背景，核容器恢复职责与修复后的发布／业务两层验收；不重答已通过C3a或已规范的日志命令。后续再核选择器归属、DaemonSet／Job／CronJob的新场景独立证据；其余六项待补证不等于不会。
- 观看位置仍P33，Service／S1暂缓；没有新增真实集群操作，旧滚动更新／回滚和清理证据保留，实操独立等级另核。未连接服务器或把旧清理快照当实时检查。
- 实际学习时长未知，按结束草稿和评估报告保存，不根据消息跨度推算时长，不新建满半小时正式记录。无新答案或等级调整。
- 用户已授权本次GitHub同步：保存后运行本地checkpoint，使用完整提交SHA交注册的“GitHub 同步”专用会话publish；不在学习会话等待网络上传。当前尚无本次远端成功回执，本地保存／本地提交／请求交接／远端收到分别说明；不承诺关机或休眠后仍执行。

### 4.137 2026-12-18：Mac恢复评估，PC-C3b容器恢复职责通过，验收待补

- 用户要求继续书面评估并询问4级含义。按评估流程3.1–3.2说明单项的独立解释、应用与核对标准，以及至少两次独立证据的要求；举已达标的滚动更新预算为例。恢复PC-C3b时未提示当前题的组件分工或验收答案。
- 首答正确写出由kubelet按`restartPolicy: Always`组织重启、节点容器运行时实际执行。作为PC01恢复职责的间隔后独立应用证据；控制循环和Deployment／RS职责仍按范围核齐。发布检查选对`kubectl rollout status deployment orders-api -n assessment-review`，业务检查选对新版Pod的HTTP 8080 `/version`并核对`v2`。待补发布完成判据及业务检查的覆盖范围和完整成功响应条件，详见[第五章评估报告](assessments/2026-12-14-第五章Pod控制器.md)6.8节。
- 只续PC-C3b第2问，沿用同一修复后假设场景，重贴必要上下文和空白模板。PC03／04／05书面4保持，C3a与C3b合计同一综合检查，无新实操或等级变化。P33、Service／S1暂缓与实际学习时长未知保持。

### 4.138 2026-12-18：PC-C3b通过，PC06书面4，明确书面验收题的作答范围

- 用户续答指出`deployment "orders-api" successfully rolled out`是发布完成提示，业务覆盖滚动更新后的所有新版Pod，逐个请求HTTP 8080的`/version`并判断正常返回`v2`。发布结果、检查覆盖面和响应内容均符合题设；题面未约定固定HTTP状态码，未填写具体值不扣项。答后补充接口若约定200，应验收HTTP 200及响应体`v2`。
- PC06结合PC-Q6a／c与C3a／b两个不同场景的独立判断与验收，以及C2c准确的取证命令，确认书面4。C3a／b和续答合一个检查，新增书面达标总数4／9，无新实操。见[评估报告](assessments/2026-12-14-第五章Pod控制器.md)6.8、7.4节。
- 用户建议书面验收提问具体一点，相关题应明确提示状态码、返回内容／关键字等必要条件。已记入[学习画像](PROFILE.md)；题设给出应用约定，填写栏点明所需内容，反馈补充题面未要求的规范。
- 下一题PC-C4核对扩容时Deployment与ReplicaSet的具体分工，完整题设和空白模板在评估报告6.9节。P33／S1暂缓，实际学习时长未知。

### 4.139 2026-12-18：PC-C4通过，PC01书面4

- PC-C4首答正确：Deployment控制器把RS的`spec.replicas`从2改为3；RS控制器发起创建1个Pod的请求。按题意接受资源名简称，两小问属同一次无当前题答案提示的独立应用。
- PC01结合C3b与C4两个不同场景中的独立表现，并复用Q1c的创建／调度／节点执行链及C1a的受控数量判断，确认书面4。此前两项首答错误和直接讲解后的练习均保留。书面达标共5／9，实操等级无变化，见[评估报告](assessments/2026-12-14-第五章Pod控制器.md)7.4节。
- 下一题PC-C5检查Pod标签改动、控制器归属和新清单的模板校验，完整题设见报告6.10节。P33／S1暂缓，实际学习时长未知。

### 4.140 2026-12-18：PC-C5归属判断通过，讲解模板标签校验

- A的`lane`改为`off`后不再匹配RS；B仍有其他控制器的有效引用，不能被该RS收养。用户两项判断及依据正确，保存为PC02独立应用证据。
- 模板校验答“不知道”，并询问改的是`lane`的值还是键。明确原题是`lane: "day"`改为`lane: "off"`，键不变。RS创建时，API Server检查模板标签能否满足RS选择器的所有条件；此处`off`不属于`[day, night]`，校验不通过。已核对v1.22.2源码，作为答后讲解，后续隔开其他场景再补一次模板校验。见[评估报告](assessments/2026-12-14-第五章Pod控制器.md)6.10节。
- 下一题PC-C6检查DaemonSet面对现有节点标签变化时删除、保留或创建Pod的分布，完整题设和模板见报告6.11节。PC01／03／04／05／06书面4保持，无新实操；P33／S1暂缓，实际时长未知。

### 4.141 2026-12-18：PC-C6通过，PC07确认书面4

- 用户独立答出`worker-a`删除、`worker-b`保留、`worker-c`新建，分别给出节点标签依据，最终总数2。与Q7的新增节点及污点场景相互补充，确认DaemonSet书面4。书面达标6／9项，暂无新实操，见[评估报告](assessments/2026-12-14-第五章Pod控制器.md)6.11、7.4节。
- 下一题PC-C7核对Job出现失败Pod后的并行与补建，题设和空白模板见报告6.12节。PC-C5模板校验待间隔后验证。P33／S1暂缓，实际时长未知。

### 4.142 2026-12-18：PC-C7计数和重启策略通过，Job职责待复测

- PC-C7正确答出还需2次成功、已有1个运行Pod所以补1、A内的容器按`Never`不重启。把创建Pod对象归给节点kubelet。答后讲解由Job控制器向API Server创建Pod对象，kubelet仅处理调度到其节点的Pod的容器启动等动作。正确证据保留，PC08暂待补证，见[评估报告](assessments/2026-12-14-第五章Pod控制器.md)6.12节。
- 下一题PC-C8间隔复测C5模板匹配，比较含额外标签与缺少必选标签的两套模板，见6.13节。书面达标仍为6／9项，无新实操，P33／S1暂缓，实际时长未知。

### 4.143 2026-12-18：PC-C8模板校验结论正确，B的理由待澄清

- A通过及`app=export`、`run-mode=batch`的理由正确。B判不通过正确，理由写“`run-mode`不知道”，尚不能判断指键不存在还是值不符，仅澄清这句话。见[评估报告](assessments/2026-12-14-第五章Pod控制器.md)6.13节。
- 续答沿用原题，只问B的理由；未提供判据答案，不另计独立检查。书面达标仍为6／9项，无新实操，实际时长未知。

### 4.144 2026-12-18：PC-C8通过，PC02书面4

- 用户澄清B未提供`run-mode`的键和值，不满足选择器；理由正确。C8的首答和续答算一次检查。结合C5独立答对的标签失配和收养资格、Q2的标签匹配证据，PC02确认书面4，合计7／9项。无新实操，详见[评估报告](assessments/2026-12-14-第五章Pod控制器.md)6.13、7.4节。
- 下一题PC-C9结合Job补建与CronJob的定时触发和`Forbid`，题目见评估报告6.14节。P33／S1暂缓，实际时长未知。

### 4.145 2026-12-18：PC-C9部分正确，讲解两个控制循环

- 14:06正确归给Job控制器，但误以为需要等14:10；14:10正确判定不新建Job，理由把Forbid混成保留旧Pod和跳过新Pod；14:20未识别定时触发创建Job，答Job经kubelet创建Pod。保留正确点及不确定表达。已讲解独立补建、Forbid约束同一CronJob的Job并发，以及CronJob创建Job、Job创建Pod和节点启动容器三个动作。见[评估报告](assessments/2026-12-14-第五章Pod控制器.md)6.14节。
- PC-C9-R1用两个不同的控制循环暂停场景做讲解后练习，见报告6.15节。书面达标仍为7／9项，PC08／09待补证，无新实操，P33／S1暂缓，实际时长未知。

### 4.146 2026-12-18：PC-C9-R1辅导后通过

- A正确指出CronJob循环暂停时仍可为既有J补建Pod；B正确指出可先创建新的Job对象，Job控制器暂停期间该Job不能自动创建Pod。前两项资源简称按语境理解为相应控制器，反馈将对象与发起者名称写清。按讲解后练习记录，PC08／09等待间隔无提示应用，见[评估报告](assessments/2026-12-14-第五章Pod控制器.md)6.15节。
- 下一题PC-C10用同标签的手工Job核对Forbid作用范围。书面达标仍为7／9项，无新实操，P33／S1暂缓，实际时长未知。

### 4.147 2026-12-18：PC-C10通过，续PC-C11复查创建职责

- 用户答不会因`report-manual`活跃而跳过11:10，其控制器归属不指向`daily-report`。结论和理由均正确，作为PC09并发范围独立证据，见[评估报告](assessments/2026-12-14-第五章Pod控制器.md)6.16节。
- 下一题PC-C11检查同一分钟旧Job补建和两个CronJob的调度，完整题设及模板见报告6.17节。未改变实操或等级，P33／S1暂缓，时长未知。

### 4.148 2026-12-18：PC08确认书面4，PC-C11仅待澄清首条创建请求的类型

- C11第1问正确判断既有J可补1个Pod，指向J的Job控制器。结合Q8／C7正确的成功计数、并行与`Never`，确认PC08书面4。第2问认出J活跃且`report-main`本次跳过，反馈明确J的补建继续进行。第3问发起者写CronJob，类型写“创建一个Job的pod”，只请明确首条请求中的`kind`。首答保留，不提前给该答。见[评估报告](assessments/2026-12-14-第五章Pod控制器.md)6.17、7.4节。
- 当前书面达标8／9项，PC09待澄清，无新实操。P33／S1暂缓，实际时长未知。

### 4.149 2026-12-18：PC-C11对象类型补正确，答疑Job与Pod的关系

- 用户把`report-audit`首条创建类型补为`job`，概念正确，清单拼写为`Job`；追问“Job是否是一种pod？”。讲解Job定义任务目标与Pod模板，Pod是独立API对象和容器运行单位，同一Job可通过Job控制器创建多个Pod。记录为答后说明，正确类型证据保留，PC09对象关系仍待验证，见[评估报告](assessments/2026-12-14-第五章Pod控制器.md)6.17–6.18节。
- 下一题PC-C11-R1把一次失败和一次成功的Pod放在同一Job下，核对API对象数量与直接归属。书面4共8／9项，无新实操，P33／S1暂缓，实际学习时长未知。

### 4.150 2026-12-18：PC-C11-R1通过，第五章书面评估收尾

- 用户正确答出一次触发、一轮任务留下1个Job和2个Pod，Pod的直接控制器归属类型为`Job`。失败和重试成功对应两个未清理的Pod，但由同一Job控制。记讲解后验证通过，见[评估报告](assessments/2026-12-14-第五章Pod控制器.md)6.18节。
- PC09定级依据：Q9并发和频率的正确点、C10手工Job范围的独立应用、C11定时创建类型和发起者的间隔检查及未提供答案时的续答。C11-R1不计独立检查。PC01至PC09书面4共9／9项，实操PC01与PC03–PC06待补证，PC02与PC07–PC09未评估，见报告7.4节。
- 第五章书面部分已收尾，暂无未答书面题。观看位置P33，后续由用户选择接Service／S1，或回Windows后补实操。实际学习时长未知，按评估报告及暂存保存，本次没有生成正式时长记录。

### 4.151 2026-12-18：恢复P33的S1 Service书面检验

- 用户明确选择开始Service检验，接回4.65、4.69的S1，范围为选择后端及Pod替换后访问入口的变化。沿用当时按Kubernetes v1.22资料核对的v1.22.2书面假设，`service-lab`中的ClusterIP Service，`selector: {app: web}`且不发布未就绪地址。A为`web`且Ready，B为`web`但未Ready，C为`api`且Ready。S1a判各Pod能否接收发给Service的普通新请求及原因；S1b在A替换成新IP、`web`且Ready的D且完成协调后，判断新后端、原ClusterIP是否改变与客户端是否需要改用Pod IP。
- 只收S1首答，题末附对应空白模板，尚无新作答、实操或等级。课程位置仍P33，第五章书面4级的9／9项证据保留，实际时长未知。

### 4.152 2026-12-19：用户请求预习P33后续Service分集

- 用户报告正在学习P33及后续内容，请助手提前准备讲解和提问，没有报告已经完成的最新分P。按当前主题核对B站分集，Service第六章范围P33–P40，P41开始存储；八集CID及读取状态见[Service预习索引](video-notes/P033-P040-Service-预习索引.md)。
- 本机未找到Windows的字幕缓存。已读指定skill的公开源文件及项目工作流；P33–P40匿名接口均返回成功和空字幕轨道，P33另明确需要登录。P33复用4.65中历史核实的AI字幕片段时间，P34–P40保留为目录证据。已查阅v1.22官方Service、DNS、EndpointSlice和v0.22.2 API定义，预备后端、端口、转发、端点与就绪的问题。无本轮原字幕精读、关键帧观察或集群操作。
- S1仍待用户准备好后提交首答。没有新的等级、已看完分P或实际时长证据。

### 4.153 2026-12-19：已登录并完成P33–P40字幕预习

- 用户确认完成登录。已从登录后的B站WBI索引取得P33–P40简体中文AI字幕，共4,101条；普通接口返回的错配正文或空链接已排除。逐集核对分P、CID、视频时长、字幕末条时间与主题，按时间顺序预读讲解与关键实验段落；八集正文校验值互不相同。未查看课程关键帧或核对音频，不记录未经确认的实验命令或输出。
- 已更新[Service预习索引](video-notes/P033-P040-Service-预习索引.md)，包含每集时间点、访问入口、转发模式、端口、流量策略、端点及就绪发布。核对v1.22的`internalTrafficPolicy`为beta，区分`externalTrafficPolicy`与课程中v1.26稳定状态；补记WBI工作流。
- 这是助手预习证据，用户未另行报告已看完分P或提交S1首答，未产生新的实操和等级。实际学习时长未知。

### 4.154 2026-12-20：按一次一道题恢复S1a Service书面检验

- 用户要求重新提供完整题目背景与作答模板，并继续一次一道题。本轮只问S1a，不同时布置S1b；保持原题号及原先A／B／C的标签和就绪条件。没有新答案或等级判断。
- 题设为Kubernetes v1.22.2纯书面假设，Namespace `service-lab`，一个`ClusterIP` Service，相关配置为`selector: {app: web}`、`publishNotReadyAddresses: false`。配置片段仅用于说明题设，其他Service／应用端口配置和网络均正常，后端与转发信息已完成协调；Pod均在同一命名空间，未处于删除状态。集群内客户端通过此Service发起普通新请求，不考虑旧连接。
- Pod快照：A标签`app=web`、Ready=True；B标签`app=web`、Ready=False；C标签`app=api`、Ready=True。S1a仅问分别能否成为接收该Service普通新请求的可用后端，以及各自原因；不给判定规则或答案，不要求命令、集群实操或输出。
- 可复制模板逐项留空：`S1a Service后端选择／我的回答／Pod A能否接收及理由／Pod B能否接收及理由／Pod C能否接收及理由`。作答后再按用户要求反馈与接续；S1b关于替换后的D及入口变化保留原背景，到下一问时重贴。
- 版本与来源边界：沿用4.151及Service预习索引已按v1.22官方资料核对的基础行为。本轮尝试读取release-1.22的原始／GitHub归档页未成功，已打开现行官方Service页面作补充，不声称重新读取到旧版原文；未连接实际集群或引入新版行为。
- 当前是Windows学习会话，工作树开始时干净，依据本地记录接续，未联网检查GitHub；本轮只保存学习记录，不逐题checkpoint／派单。P33及后续Service的用户观看位置未进一步确认，助手预习到P40不计用户完成。第五章书面已收尾、实操待补及未知时长保持。

### 4.155 2026-12-21：S1a三项首答正确，接续S1b Pod替换后的访问入口

- 用户S1a原答：A可用，因为app标签符合selector且已经Ready；B不可用，因为不是Ready；C不可用，因为app标签不符合selector。三项判断及理由均正确，本题未提示判定答案，记Service静态后端选择书面通过，不据单题赋正式技能等级或实操等级。
- 适用背景保持4.154：Kubernetes v1.22.2纯书面假设，Namespace `service-lab`，ClusterIP Service、`selector: {app: web}`、`publishNotReadyAddresses: false`；Pod同命名空间且不在删除中，端口／网络等配置正确，协调已完成。结论限发给此Service的普通新请求。
- 只续S1b，不重考S1a：原A（app=web且Ready）已被删除，替代Pod D具有不同Pod IP、app=web且Ready=True；B仍app=web／Ready=False，C仍app=api／Ready=True。原Service对象保留、未删除重建，Service配置未改变，相关端口和网络正常，后端信息与转发规则已完成更新。客户端此前在集群内通过该Service的ClusterIP和端口发起普通新请求。
- 本轮问题：此时可用后端是哪几个Pod及理由？该Service原ClusterIP是否因这次Pod替换改变及理由？客户端是否需要改用D的Pod IP及理由？完整重贴Service相关spec片段、B／C／D表和前提，只给本题参数、不提前解释入口结论；不要求命令、实操或真实输出。
- S1b模板逐项留空：`S1b Pod替换后的访问入口／我的回答／当前可用后端及理由／Service的ClusterIP是否改变及理由／客户端是否需要改用D的Pod IP及理由`。保留一次一道题，收到S1b后再反馈。
- 本次仅更新本地PENDING和PROGRESS，未连接集群、未运行实验、未新增已看完分P；既有v1.22官方核对及P33课程背景沿用。第五章书面4级9／9项与实操待补状态保持，实际学习时长未知；S1尚有待答，不因单题通过触发主题收尾、checkpoint或派单。

### 4.156 2026-12-21：S1b入口判断正确，S1书面检验完成

- 用户S1b原答：当前可用后端为D；Service ClusterIP“不需要”改变，理由为Pod IP改变不影响Service ClusterIP；客户端不需要改用D的Pod IP，认为Service会按规则选用可用Pod作为后端。按“是否改变”的题意理解第二栏为“不会改变”，不把回答习惯误判成概念错误。
- 三项结论正确，入口及后端更新主线正确。当前原Service对象保留且配置未变，Pod替换后仍通过原Service ClusterIP和端口访问。D栏只写D、未单独展开理由；S1a刚刚已独立正确说明同一选择器下标签匹配和Ready两项条件，结合D相同条件复用该证据，反馈补齐D的理由，不机械要求重复作答。S1b首答原文不补写成用户已再次完整解释。
- 当前完整假设仍为v1.22.2、service-lab、ClusterIP、selector app=web、publishNotReadyAddresses=false；A删除，D为新IP且web／Ready，B为web／NotReady，C为api／Ready，原Service对象未重建、网络／端口正确、后端及转发更新已完成。结论限普通新请求，不据本题保证任意删除重建Service后的地址不变。
- S1a与S1b整组书面检验完成，暂无未答S1题；这是同一入门场景的两部分，不拆成两次独立检查，不据此赋Service正式技能等级或实操等级。未完成整个Service主题评估，也不将单题完成作为主题收尾同步触发点。
- 后续优先学习／检验Service端口关系，辨认客户端访问端口、Service后端端口与应用真实监听端口，按用户一次一道题、题设明确和空白模板的偏好继续；本轮只给方向，尚未布置新题，不将建议记成完成或待答。
- 本轮仅本地保存学习反馈，无SSH、实验或新观看分P；沿用已有v1.22核对与P33背景。第五章书面9／9项4级及实操待补状态不变，实际时长未知，不逐题checkpoint或交上传任务。

### 4.157 2026-12-21：布置S2 Service端口关系书面题

- 用户明确要求继续一道Service端口关系的书面题，提供完整背景和空白模板、一次一道题。沿用S2新题号，S1a／b通过证据保留，不重新问Pod筛选，不引入真实实验。
- 原始题设为Kubernetes v1.22.2纯书面假设，Namespace `service-lab`，一个ClusterIP Service（10.96.120.10）选择app=web，TCP port=80，数字targetPort=8080。只有一个匹配且Ready的Pod，容器名api、containerPort=8080；应用由自己的启动参数设置，在0.0.0.0:8080监听HTTP，正常GET /version应返回HTTP 200、响应体v1。客户端在集群内、网络及其他配置正常、后端与规则协调完成，三类端口均为本题给定值，不要求运行命令或构造清单。
- S2只问同一场景的端口对应：当前通过Service访问/version的完整URL；Service转到Pod的哪个端口；若后续只把Pod模板containerPort由8080改为9090，应用启动参数和Service都未改，是否会让应用改听9090、是否会因此使原Service请求失败，分别说明理由。变更后发布已结束、新Pod Ready且Service后端已更新，不考过渡期或Pod IP变化。
- 用户可复制模板对应四个空栏：`S2 Service端口关系／我的回答／通过Service访问的完整URL／Service转发到Pod的端口／仅改containerPort后，应用是否改听9090及理由／仅改containerPort后，原Service请求是否因此失败及理由`。题设提供Pod端口与Service相关YAML片段，均标为片段；不提前解释字段语义或填写答案。
- 版本核对沿用此前已核对的v1.22 Service资料与[Service预习索引](video-notes/P033-P040-Service-预习索引.md)3.2节，仅数字targetPort和基础监听语义，不声称重新检查实际集群。S2首答待提交，不据出题确认掌握或等级，不将同一题的子栏拆成多次独立检查。
- 本轮仅本地记录，无新SSH、实际输出、观看分P或实操等级。第五章书面9／9项4级及实操待补不变，实际时长未知；Service主题继续，不逐题checkpoint／交同步任务。

### 4.158 2026-12-21：S2转发端口正确，讲解URL及containerPort与实际监听

- S2用户首答保留：访问URL写`10.96.120.10/version`并明确“不确定，帮忙再讲解下”；Service转发到Pod端口答8080；认为仅改containerPort为9090会让应用改听9090，因Service未同步改动而无法接收请求，故判断原Service请求会失败。后两栏属于同一端口声明／应用监听概念误区，不扩大成其S1后端选择或第五章整体能力失效。
- 分项判断：后端8080独立正确，原URL的IP／路径正确但完整HTTP URL缺协议，规范为`http://10.96.120.10:80/version`，也可省略默认80写`http://10.96.120.10/version`。不把未显式写:80另判成错误，也不将主动请求讲解当作已独立掌握完整格式。
- 已讲解：本题Service的port80决定客户端入口端口，数字targetPort8080决定目标Pod端口；containerPort是端口声明，不会替应用修改启动参数／配置或让进程自动监听。实际监听由应用决定，题设仍为0.0.0.0:8080。只把声明改9090、其他条件不变且新Pod已Ready／后端协调完成，仍走Service:80到Pod:8080，故原题并不会仅因此失败。建议声明与真实监听保持一致；本题结论明确限数字targetPort，不扩张成该字段在所有引用方式下无作用。
- 来源核对：现行官方[Service端口定义](https://kubernetes.io/docs/concepts/services-networking/service/#port-definitions)、[Pod API的ports字段](https://kubernetes.io/docs/reference/kubernetes-api/core/pod-v1/#Container)，及[RFC 9110第4.2.1节](https://www.rfc-editor.org/rfc/rfc9110.html#section-4.2.1)。已实际读到Service数字映射示例、Pod API关于未声明端口不阻止监听端口访问的说明、HTTP省略端口默认80的规定。版本v0.22.2的pkg.go.dev链接本轮未取回，沿用项目已有v1.22核对，只用基础字段语义，不声称本轮重新获取旧版API原文或实时检查集群。
- S2尚未书面通过，给一题S2-R1讲解后复盘，不重复独立考已答对的原题8080。明确更换参数：v1.22.2、service-lab，Service web-svc的ClusterIP仍10.96.120.10、TCP port8088、数字targetPort9090；唯一标签匹配且Ready的Pod，containerPort9090，而应用仍实际监听HTTP 0.0.0.0:8080，GET /version约定200和v1。集群内客户端，Pod不在删除中，其他网络／配置正常、后端与规则更新完成，只有8080有此应用监听。
- S2-R1完整问题及模板四栏：通过Service访问/version的完整URL；当前能否返回HTTP 200和v1及理由；仅把containerPort改成8080能否修好及理由；保持Service入口8088和应用监听8080不变，应修改的对象／字段／目标值。题面给必要配置，答案留空，一次一道场景题，无命令、实操或假造输出。答案仍待提交，后续即使正确也记讲解后应用，原始错误保留，不与原题子问凑多次独立证据。
- 本轮仅本地保存，未连接集群、无新实操或观看分P。S1整题通过、第五章书面9／9项4级及实操待补保持，实际学习时长未知。Service主题继续，不逐题checkpoint或交上传任务。

### 4.159 2026-12-21：S2-R1正确，Service端口关系辅导后复盘通过

- 用户复盘答出完整URL `http://10.96.120.10:8088/version`；当前不能得到HTTP 200与v1，因为Service targetPort为9090、实际应用监听8080；仅将containerPort改成8080不能修通，指出声明不改变应用监听或本题Service转发；修改Service的targetPort为8080，并主动建议把后端容器containerPort也由9090同步为8080方便维护。四项结论及应用／转发分工正确。
- 用户把containerPort称为“声明pod的监控端口的信息”，上下文已明确其不会改变进程监听，按术语规范补充“容器端口声明”，不把措辞扩大为仍不懂整体端口关系或要求重复作答。具体监控／健康探测另有探针配置，本题没有重新评估旧探针知识。
- 技术范围仍限v1.22.2题设：Service web-svc的入口8088保持不变，数字targetPort由9090改8080，应用实际8080不变；targetPort修改是恢复该转发路径的关键，containerPort同步是维护一致性。用户“修改声明不影响Service转发”的判断接受于本题数字targetPort前提，不扩张成所有命名引用场景的结论。
- S2端口关系记讲解后复盘通过，无遗留S2待答。保留4.158的首次URL不确定和声明／监听误区及直接讲解帮助；复盘各小问合一次辅导后应用，不冒充首次无提示正确，不直接确认Service整项4级。此前S1a／b的独立正确证据保持，不重新出同题。
- 下一步可学习／检验Service名称与DNS访问，将已理解的Service IP入口连接到名称入口；本轮仅作建议，未布置新题或记待答，仍按用户一次一道题、完整背景及空白模板的方式接续。
- 本轮仅本地保存，无新集群连接、命令、运行结果、已看完分P或实操等级；沿用4.158的官方基础语义核对。第五章书面9／9项4级与实操待补不变，实际学习时长未知。端口单题完成不代表整个Service主题收尾，不触发逐题checkpoint／派单。

### 4.160 2026-12-21：布置S3 Service名称与DNS访问书面题

- 用户明确要求一道Service名称与DNS访问的书面题，完整背景和空白模板，一次一道题。本轮只出S3场景，S1后端／入口与S2-R1端口关系通过及帮助程度保留，不重做已通过题。
- 题设为Kubernetes v1.22.2纯书面假设，集群域名cluster.local；普通ClusterIP Service web-svc在service-lab，ClusterIP=10.96.120.10，TCP port8088、数字targetPort8080。后端匹配且Ready，应用HTTP监听0.0.0.0:8080，GET /version正常应返回HTTP 200与响应体v1，后端及转发更新完成。
- 两个客户端都是集群内普通Linux Pod：client-a在service-lab，client-b在client-lab；使用dnsPolicy ClusterFirst及默认DNS搜索配置，DNS组件、网络和应用正常。client-lab没有同名web-svc Service，无自定义hosts或额外DNS别名；命名空间之间允许本题网络访问。两者都尝试URL `http://web-svc:8088/version`，不提供命名空间展开规则或完整DNS名称标准答案。
- 只问同一场景：client-a与client-b分别能否通过该短名称URL访问目标Service并得到200／v1，各说明理由；为client-b写一个包含集群域名的完整Service DNS名称URL；该完整DNS名称的IPv4地址解析结果是什么。前两项分列四栏模板，最后不追加DNS成功能否保证业务等新场景。
- 可复制四栏模板：`S3 Service名称与DNS访问／我的回答／client-a使用短名称能否访问及理由／client-b使用短名称能否访问及理由／client-b使用完整Service DNS名称的URL／该完整DNS名称解析到的IPv4地址`。题设给出必要参数与客户端命名空间表；不提供待练命令或真实运行输出，允许不确定。
- 来源：本轮已读取现行[官方DNS for Services and Pods](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)，核对Namespaces of Services、A/AAAA records和默认搜索配置；版本基础同时复用项目已有v1.22 Service／DNS核对，不引入Headless、ExternalName、SRV或平台差异行为。未声称本轮重新取回release-1.22原文或检查真实集群。最终题面仅列假设和问题，不提前给答案。
- S3首答待提交，不因出题确认掌握或正式等级；本轮只本地保存，无SSH、实操、新观看分P或时长证据，沿用一次一道题偏好。第五章书面9／9项4级及实操待补不变，不逐题checkpoint／交同步任务。

### 4.161 2026-12-21：S3部分正确，讲解DNS命名空间范围、完整名称及请求方向

- 用户首答保留：client-a能用短名称访问，理由有同命名空间，但写成请求“被service转发到client-a中”；client-b不能用短名访问，因为client-lab无web-svc，也无hosts／DNS别名，并追问与Service命名空间不一致是否也是原因；完整DNS URL答不知道、猜与cluster.local有关；IPv4地址答10.96.120.10。
- 判断：两客户端短名访问结果及DNS对应ClusterIP的结果正确。client-a同命名空间依据正确，但请求方向表述需修正；完整名称是新缺口，不据不确定判已掌握。S3暂未整题书面通过，不推翻S1与S2已有通过或调整第五章等级。
- 用户问题与解答：默认短名web-svc按客户端所在命名空间查找；client-b在client-lab，此处无同名Service，所以此短名不能定位service-lab中的目标。命名空间不同会影响短名解析，但不自动阻止网络通信；题设允许跨命名空间访问，使用带目标命名空间或完整Service DNS名称即可。完整格式为Service名.命名空间.svc.集群域名；原题URL为`http://web-svc.service-lab.svc.cluster.local:8088/version`，跨命名空间还可用较短的web-svc.service-lab形式。普通ClusterIP Service的DNS A记录指向10.96.120.10，用户该项本来已答对，不另重考。
- 请求方向补充：client-a是发起请求的客户端，按题设路径为client-a到Service入口10.96.120.10:8088，再到后端Pod的8080，并非把请求转回client-a。原答中的角色表述保留，后续核清，不扩大为其所有控制器或Service关系不懂。
- 来源：沿用项目已核对v1.22的基础DNS行为，本轮重新打开[官方DNS for Services and Pods](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)，对应Namespaces of Services及A/AAAA records；不声称重新取得旧版归档或连接真实集群。以上明确为直接讲解，不能反填为用户首次独立解释。
- 只布置S3-R1讲解后复盘并明确参数更换：v1.22.2、cluster.local；Service orders-api在backend命名空间，普通ClusterIP=10.96.130.20、port8088、targetPort8080。唯一匹配Ready后端Pod名orders-api-p1，应用HTTP8080/version正常返回200及v1。客户端client-x是frontend中的普通Linux Pod，ClusterFirst默认搜索，frontend无orders-api Service，无自定义hosts／别名，DNS／网络正常、允许跨命名空间访问、后端协调已完成。
- S3-R1只问完整Service DNS URL、名称中命名空间取自哪个对象及理由、用client-x／Service orders-api／后端orders-api-p1写请求方向。三栏空白模板题号保持S3-R1，不再问已正确的DNS IPv4结果，不要求命令、实际输出或新服务类型。答案待提交；讲解后即使正确也不算首次无提示正确，整个场景仅计一次辅导应用。
- 本轮只本地保存，无SSH、实操、新观看分P或实际时长证据。S1书面通过、S2辅导后通过、第五章书面9／9项4级与实操待补保持；Service主题继续，不逐题checkpoint／派单。

### 4.162 2026-12-21：S3-R1正确，完整DNS名称及客户端方向复盘通过

- 用户明确澄清，原先把客户端写成后端是审题不仔细。本次复盘完整URL为`http://orders-api.backend.svc.cluster.local:8088/version`；命名空间取Service的backend，理由是客户端默认先按自己的命名空间解析，需明确目标Service命名空间；请求方向写client-x到orders-api Service到后端Pod orders-api-p1。三项核心正确，完整DNS名称与客户端／后端角色已讲解后验证，不保留为当前未解决卡点。
- 对“先找客户端命名空间内的DNS”的措辞作规范：默认搜索配置将短名称按客户端所在命名空间补全，再向集群DNS查询；完整名称明确目标Service所在命名空间。接受其正确意图，不凭该用语推断用户认为每个命名空间都运行独立DNS服务器，不因此要求重答。URL中的聊天转义和方向符号按意图接受，不当作真实命令语法错误。
- S3记讲解后复盘通过，无遗留S3待答；保留4.161原首答正确的短名结果及ClusterIP、不会完整URL和直接讲解帮助，复盘各栏合一次辅导后应用，不冒充首次无提示正确，不直接确认Service正式独立等级。用户已澄清的审题／角色问题不再机械重测，先前S1与S2通过事实继续有效。
- 后续可用DNS能解析但HTTP访问失败的Service综合场景连接运维排障；本轮仅建议，未布置新题、不记待答。用户选择继续时仍一次一道题，明确完整版本、对象、配置、已有证据、验收要求和空白模板，不提供待练操作命令。
- 本轮只本地保存，无新浏览、SSH、集群实操、观看完成分P或实际时长；基础DNS语义沿用4.161核对。第五章书面9／9项4级与实操待补保持，Service主题未整章评估或收尾，不逐题checkpoint／交同步任务。

### 4.163 2026-12-21：布置S4 DNS能解析但HTTP访问失败的Service综合书面题

- 用户明确要求继续一道综合排障书面题，完整背景和空白模板、一次一道题。本轮只出S4，不重考S1–S3原题，不开始真实集群实验；首答待提交，不预判根因或等级。
- 完整题设为v1.22.2纯书面假设、cluster.local，客户端为frontend中的Linux Pod client-x。Service inventory-api在backend，普通ClusterIP=10.96.140.30、TCP port8088、数字targetPort8080、selector app=inventory-api、publishNotReadyAddresses=false。相关配置以YAML提供，客户端使用完整名称URL `http://inventory-api.backend.svc.cluster.local:8088/version`。
- 唯一业务Pod为backend中的inventory-api-p1，实际标签app=inventory，Pod IP10.244.1.60，Ready=True，应用HTTP监听0.0.0.0:8080，正常GET /version应返回HTTP 200、响应体v1。题设要求保持Pod标签、应用监听和客户端URL不变后给修复方案。
- 同一客户端同一稳定时段的已收集证据：完整DNS名称的IPv4解析为10.96.140.30；经完整DNS URL或经`http://10.96.140.30:8088/version`均连接失败、未收到HTTP响应；直接访问`http://10.244.1.60:8080/version`返回200／v1；该Service当前实际可用后端地址列表为空。用“可用后端IP:端口清单”解释题设证据，不要求记忆尚未确认学完的Endpoints／EndpointSlice资源名或命令。
- 其他前提：无发布过渡、Pod不在删除中，集群DNS及Pod间网络正常、无网络策略／防火墙阻断，控制器与Service转发组件正常，相关状态和规则已完成更新，没有额外隐藏故障。所有数据均为题设，不是实查结果。
- 问题仅此场景四项：DNS成功确认什么及不足以确认什么；直接故障根因及至少两条支持证据；保持Pod标签／监听／客户端URL不变时应改的对象字段及目标值；修复后对Service可用后端清单、原DNS URL的HTTP状态码及响应体如何验收。五栏模板依次为空：DNS证据边界、根因及证据、修改对象字段值、后端清单预期、HTTP状态码及响应体预期。不提前给出修复字段／值，不要求命令或真实输出。
- 来源核对：本轮读取[官方Debug Services](https://kubernetes.io/docs/tasks/debug/debug-application/debug-service/)的Service配置、后端集合与标签选择检查段，以及[Service定义](https://kubernetes.io/docs/concepts/services-networking/service/#defining-a-service)。基础行为沿用项目已有v1.22核对，使用通用可用后端清单而非新版专属字段，不声称本轮重新取得旧版原文；不假定具体kube-proxy模式，不把无后端固定描述成某种唯一HTTP码或连接错误文本。
- 本轮仅本地保存，无SSH、实际命令、运行结果、新观看分P或时长证据。S1书面通过、S2／S3讲解后复盘通过和原答帮助保留；第五章书面9／9项4级及实操待补不变。Service主题继续，不逐题checkpoint／派单。

### 4.164 2026-12-21：S4诊断与修复正确，仅补后端清单验收

- 用户首答指出完整Service DNS解析正常，直连Pod的HTTP 200／v1表明该应用路径工作，但不能由此证明经Service的HTTP业务可用；结合Service可用后端为空及直连ClusterIP失败，把问题范围定位在Service到后端的关联／转发环节。随后在修复栏明确Service selector的app=inventory-api与Pod app=inventory不匹配，应把Service selector.app改为inventory。根因及至少两条支持证据已体现在不同栏和补充段落中，合并阅读接受，不因未单列“故障根因”标题判未答。
- 用户在“修复后Service可用后端预期”栏粘贴完整修正Service YAML：backend/inventory-api，ClusterIP10.96.140.30、selector app=inventory、publishNotReadyAddresses=false、TCP port8088／targetPort8080，其余正确保留。该配置修正本身正确，但此栏尚未给出预期的实际可用后端IP:端口。原DNS URL的HTTP验收已正确写HTTP 200及响应体v1，不重新要求该项。
- 本轮反馈保留已通过的DNS证据边界、选择器根因／证据、配置修复及HTTP验收。只解释“后端清单验收”应填写选中的后端地址与端口，未提前给出具体IP:端口组合；不把未填写验收结果扩大为根因不懂、修复失败或实操未执行。
- 仅续S4第4问的后端清单，完整重贴修复后假设：Kubernetes v1.22.2，Service inventory-api在backend，ClusterIP10.96.140.30、port8088、数字targetPort8080、selector已为app=inventory、publishNotReadyAddresses=false；唯一业务Pod inventory-api-p1同在backend，标签app=inventory、IP10.244.1.60、Ready=True、未处于删除中，应用监听0.0.0.0:8080。无其他匹配Pod、网络正常，相关后端与转发更新已完成。
- 续问只收一项：此时该Service的可用后端清单应出现哪一条IP:端口？空白模板为“S4第4问续答：后端清单验收／我的回答／修复后Service可用后端（IP:端口）”。不重贴整道诊断题或要求重答其他已正确项；此为同一S4的窄范围澄清，不另计独立检查，也不冒充已明确写出后端结果。S4整题暂未确认通过，只有此一待答。
- 本轮沿用4.163已核对的基础Service语义，无新浏览、SSH、实际配置应用或运行结果；用户所写YAML是书面方案，不认定真实集群已修好。S1书面通过、S2／S3辅导后通过、第五章书面9／9项4级及实操待补保持。无新观看分P，实际学习时长未知，只本地保存、不逐题checkpoint／派单。

### 4.165 2026-12-21：S4后端验收续答正确，综合书面题通过

- 用户仅补S4第4问后端清单：`10.244.1.60:8080`，正确对应题设唯一匹配Ready Pod的IP和Service数字targetPort。此次已给出后端验收预期，不再列作待答，不要求重复整题。
- S4完成情况：首答已正确说明DNS解析成功的证据边界，结合Pod直连正常、Service无后端及selector／Pod标签错配定位根因，修正Service selector.app=inventory，给出原DNS URL的HTTP200／v1验收；本次补齐修复后可用后端IP:端口。S4综合书面题通过，没有真实集群操作或实际修复验收结果。
- 帮助和独立性：首答误把正确修正YAML填进后端预期栏的事实保留。4.164仅重述必要背景、澄清栏位应填IP:端口，未提供具体组合；当前续答不另算第二次独立检查，整个S4仍只算同一场景。S2／S3直接讲解后的正确仍按辅导后通过保存，不据本题升级整个Service正式等级。
- 下一步可比较ClusterIP与NodePort访问入口，把现有集群内访问理解连接到集群外访问；本轮仅作建议，未出新题或记待答。用户选择继续时仍一次一道题，给完整版本／配置／网络可达性前提及空白模板，不主动提供待练操作命令。
- 本轮仅本地保存，沿用已核对v1.22基础语义，无新浏览、SSH、实操或观看完成分P，实际学习时长未知。S1及S2／S3通过事实、第五章书面9／9项4级与实操待补保持；S4单场景完成不是整个Service主题收尾，不触发逐题checkpoint／派单。

### 4.166 2026-12-21：布置S5 ClusterIP与NodePort访问入口比较

- 用户明确要求一道比较ClusterIP与NodePort入口的书面题，完整背景和空白模板，一次一道题。本轮只出S5同一应用场景；首答待提交，不预判新类型掌握、正式等级或实操达标。
- 书面假设Kubernetes v1.22.2，Namespace service-lab，两Service同时存在、选择同一组app=web Pod：web-internal类型ClusterIP，ClusterIP10.96.150.10、TCP port8088／targetPort8080；web-nodeport类型NodePort，ClusterIP10.96.150.20、TCP port8088／targetPort8080、nodePort30088、externalTrafficPolicy=Cluster。配置以表格给出，NodePort字段在ClusterIP类型中为未配置，不将“无”当有效YAML值。
- 唯一业务Pod web-p1在node1，标签匹配且Ready，HTTP实际监听0.0.0.0:8080，正常GET /version应返回HTTP200和v1。node1地址192.168.169.4、node2地址192.168.169.5，两节点Ready；NodePort转发规则覆盖这两个地址且已更新，不要求解释底层规则或本地套接字监听，不声称真实节点当前状态。
- 客户端client-in为集群内普通Pod，可访问Service和Pod网络；client-out为集群外Windows电脑，可到达两个Node IP且TCP30088放行，但没有到Service网段10.96.0.0/12或Pod网段10.244.0.0/16的路由。无额外代理／VPN／端口转发入口；相关Service、后端及转发组件正常、配置已收敛，无隐藏故障。题设显式区分外部网络可达性，不泛化成任何外部主机都绝对不能访问ClusterIP。
- S5只问三个比较点，模板分四栏：client-in分别能否通过web-internal和web-nodeport各自的ClusterIP访问/version，能则写完整URL、不能则说明原因；client-out能否直接使用这两个ClusterIP及8088端口访问并说明理由；client-out经NodePort访问应选哪个Service并写一个可用URL，说明地址／端口依据。外部NodePort URL任取一个题设可达节点，不强迫额外作答无本地Pod节点的策略细节。
- 空白模板为“S5 ClusterIP与NodePort访问入口／我的回答／集群内访问web-internal的判断与URL或理由／集群内访问web-nodeport的判断与URL或理由／集群外直接访问两个ClusterIP能否成功及理由／集群外经NodePort访问的Service、URL及依据”。不提供标准URL或端口映射答案，不要求命令、实际操作或虚构输出。
- 本轮已核对现行[官方Service类型](https://kubernetes.io/docs/concepts/services-networking/service/#publishing-services-service-types)、[NodePort](https://kubernetes.io/docs/concepts/services-networking/service/#type-nodeport)的基础入口行为；v1.22基础结合项目既有版本核对。只使用固定有效nodePort及显式地址／路由／Cluster策略条件，不套用新版NodePort端口分段、nftables或localhost默认行为；未声称本轮重新读取旧版归档或实际检查集群。
- 本轮仅本地保存，无SSH、新实操、观看完成分P或实际时长证据。S1与S4书面通过、S2／S3辅导后通过的原答与帮助保留；第五章书面9／9项4级及实操待补不变，Service主题继续，不逐题checkpoint／派单。

### 4.167 2026-12-21：S5入口判断及URL首答正确，规范路由和三类端口表述

- 用户首答：client-in可用`http://10.96.150.10:8088/version`访问web-internal，也可用`http://10.96.150.20:8088/version`访问web-nodeport；client-out不能直连两个ClusterIP，指出其没有到Service／Pod网段的路由；外部应选web-nodeport，因为配置了nodePort，给出`http://192.168.169.4:30088/version`，认为请求通过节点NodePort转发到后端Pod。四项结论、三个URL及主要依据均正确，S5书面通过，不要求重答。
- 路由措辞补充：用户先写“Pod网段与集群外网段不一致”，随后已明确缺少Service／Pod网段路由。接受正确的路由依据，不将笼统前句扩大为确信其认为一切跨网段必然不通；说明能否跨网段访问取决于路由与访问条件。就直连ClusterIP而言，本题缺到10.96.0.0/12的路由是关键，缺Pod网段路由属于另一个给定事实，不混为ClusterIP所在网段。
- 端口称谓补充：用户写“该NodePort的service的30088端口”按Service配置的nodePort理解。更清楚写为nodePort30088是Node IP上的访问入口、Service port仍8088、数字targetPort及应用监听为8080；本题外部路径可表述为client-out到192.168.169.4:30088再到匹配Ready Pod的8080。答后补充不反填为用户原文已完整区分字段，也不因简写否定其正确入口与URL。
- 本题按原条件v1.22.2、service-lab、两个Service、externalTrafficPolicy=Cluster及NodePort规则覆盖节点地址判断。此为同一S5场景的四栏，不拆多次独立检查，不因单题通过确认整个Service正式4级。NodePort有ClusterIP且集群内仍能访问的结论保留，未要求额外回答node2或不存在本地后端时的策略分支。
- 下一步可学习／比较NodePort的externalTrafficPolicy Cluster与Local，联系访问节点有无本地可用后端时的转发；本轮仅建议，尚未布置新题、不记待答。继续时按用户一次一道题，给完整版本、节点分布、网络前提及空白模板，不主动提供待练命令。
- 本轮仅本地保存，沿用4.166已核对基础Service语义，无新浏览、SSH、实际运行结果、实操等级或观看完成分P；实际学习时长未知。S1／S4通过、S2／S3辅导后通过及第五章书面9／9项4级、实操待补保持。Service主题继续，不逐题checkpoint／派单。

### 4.168 2026-12-21：布置S6 NodePort的Cluster与Local外部流量策略比较

- 用户明确选择一道externalTrafficPolicy Cluster／Local比较题，要求完整背景和空白模板，一次一道题。S6为同一Service先后两个稳定策略状态，不同时创建使用相同nodePort的两Service；仅出此场景，不预判首答或正式等级。
- 完整题设为Kubernetes v1.22.2纯书面假设，Namespace service-lab，Service web-nodeport类型NodePort、ClusterIP10.96.150.20、selector app=web、TCP port8088／数字targetPort8080／nodePort30088。阶段A externalTrafficPolicy=Cluster；阶段B只改为Local，其余配置及Pod分布不变，分别在更新收敛后分析。
- 节点node1地址192.168.169.4、node2地址192.168.169.5，均Ready且未删除。该Service全群只有一个匹配且Ready的业务后端Pod web-p1，在node1，Pod IP10.244.1.70，应用HTTP实际监听0.0.0.0:8080，GET /version正常返回HTTP200与响应体v1。node2没有该Service的任何后端；无Pod终止、迁移、发布过渡或其他隐藏端点。
- 外部Windows客户端client-out可直接到达两Node IP，TCP30088均放行，NodePort地址范围包含两节点IP；节点间／Pod网络和应用均正常，控制器及转发组件正常，各阶段相关规则已更新。没有前置负载均衡或代理替换访问节点，也没有故障／状态过渡。只分析来自集群外、直接发往节点地址的普通新HTTP请求。
- 每阶段都分别请求`http://192.168.169.4:30088/version`和`http://192.168.169.5:30088/version`。问四种情况能否得到HTTP200／v1及理由，成功时写实际处理请求的Pod；Local访问node2时额外明确是否会转到node1的web-p1，合在该栏，不另出一道题。题面不给Cluster／Local作用范围的标准定义或结果，不考具体错误码、源IP或内部流量策略。
- 四栏空白模板为“S6 NodePort外部流量策略／我的回答／Cluster访问node1的结果、处理Pod及理由／Cluster访问node2的结果、处理Pod及理由／Local访问node1的结果、处理Pod及理由／Local访问node2的结果、是否转到node1及理由”。成功判据明确200及v1，失败不强填不存在的处理Pod或特定HTTP状态，不要求命令／实操输出。
- 本轮已读取[官方External traffic policy](https://kubernetes.io/docs/reference/networking/virtual-ips/#external-traffic-policy)与[Using Source IP](https://kubernetes.io/docs/tutorials/services/source-ip/)，核对外部NodePort的基础Cluster／Local后端选择及无本地端点行为。基础版本结合项目已有v1.22核对，明确无终止后端、避免新版ProxyTerminatingEndpoints等分支，不套用internalTrafficPolicy或trafficDistribution，不声称重读旧版归档或实际检查集群。
- 首答待提交，仅本地记录，无SSH、实操、新观看分P或时长证据；S1／S4／S5书面通过、S2／S3辅导后通过及第五章书面9／9项4级、实操待补保持。Service主题继续，不逐题checkpoint／派单。

### 4.169 2026-12-21：S6四种结果及理由首答正确，外部流量策略书面通过

- 用户首答：Cluster访问node1返回HTTP200／v1，因为本节点有web-p1；Cluster访问node2也返回200／v1，由web-p1处理，因为Cluster允许跨节点转到node1的可用Pod；Local访问node1返回200／v1，因为有本地web-p1；Local访问node2不能成功，因为本节点无可用后端，Local限制只能在本地节点处理、不再转向node1。四项结论和关键理由正确，S6书面通过，不要求重答。
- 成功处理者按题设唯一后端均为web-p1，用户在node1两栏已明确提及该Pod。其Cluster/node1的本地后端理由适用于唯一后端场景，不凭此推断其认为Cluster一定优先本地；本轮未出多后端场景或要求该额外断言。
- 核心已验证：Cluster可选择跨节点的可用后端；Local下收到外部NodePort请求的节点没有本地可用后端时，不会退回Cluster范围寻找远端Pod。反馈补充“本地”以接收该请求的节点为准，题设无终止后端／过渡状态；不混同Windows客户端本机或internalTrafficPolicy，不新增源IP等未考结论。
- 独立性边界：S6为已知基础上的未给当前题答案的新场景首答，四栏属于同一比较题，不拆四次独立检查。沿用S1／S4／S5书面通过、S2／S3辅导后通过与原始帮助记录，不据单题确认Service整项正式4级或实操达标。
- 后续可学习internalTrafficPolicy，连接集群内流量的后端选择；本轮仅建议，尚未布置新题或记待答。若用户选择继续，再按实际v1.22版本说明字段阶段和必要前提，给完整场景及空白模板、一次一道题，不提供待练操作命令。
- 本轮仅本地保存，沿用4.168官方基础语义核对，无新浏览、SSH、实操、运行结果、观看完成分P或实际时长证据。第五章书面9／9项4级及实操待补不变，Service主题继续，不逐题checkpoint／派单。

### 4.170 2026-12-21：用户结束学习，核对具体课程位置并请求GitHub更新

- 用户表示稍后睡觉，要求查看当前学习进展、明确对应哪一集，并把当前项目提交到GitHub。本次停止出题，保存结束草稿，无遗留待答；不据学习会话结束判断整个Service主题已完成或正式达标。
- 课程位置核对：最后明确登记的观看位置是P33《Service概念原理1》，12月19日只补充正在学习P33及后续Service、未确认新的已看完分P。最新S6书面题是NodePort externalTrafficPolicy Cluster／Local，对应P38《Service工作原理及使用4》中约04:46起的内容。因此区分“视频观看登记P33”和“书面知识练习已涉及P38部分”，不能把助手P33–P40预读或某知识点通过记为P34–P38逐集观看／掌握。
- 本阶段书面证据：S1后端选择与Pod替换后入口通过；S2端口关系及S3 Service DNS经讲解后复盘通过；S4利用DNS／直连Pod／Service后端证据定位selector错配、给出修复并补齐后端与HTTP验收；S5正确区分ClusterIP／NodePort及路由条件；S6正确判断外部Cluster／Local的四种结果。具体首答、纠正、帮助和窄范围续答见4.154–4.169，不把辅导后正确当首次独立正确，也不把同一故事多个填写栏凑次数。
- 当前第五章Pod控制器P22–P32书面仍为9／9项4级（12月18日报告7.4节），实操等级继续单独补证／未评估；本轮没有新增集群操作或实操验收，不把假设YAML与输出当真实运行结果。Service尚未进行正式整章评估，不因六题完成赋整体等级。
- 下次优先接internalTrafficPolicy，课程对应P36《Service工作原理及使用2》约24:15起，与已通过的外部策略连接；这部分尚未出题／验证。按v1.22实际版本说明beta阶段与必要前提，继续完整背景、空白模板、一次一道题。后续可间隔抽查此前辅导过的端口／DNS应用；待用户选择再出题，不恢复已通过题为未答。
- 实际学习时长未知，不用消息间隔或课程时长推算；按PENDING收尾草稿和PROGRESS保存，本次不新建推定达到半小时的正式记录。没有新观看完成分P、答案或等级变化。
- 一致性维护：评估目录README仍停留12月17日3／9与C3b待答的旧摘要，与12月18日最终报告不一致，已按报告7.4节更正为书面9／9项4级；PLAN当前入口中12月14日的S1暂缓已过时，更新当前学习起点并保留旧回滚／清理的历史事实。仅修正索引／导航，不更改报告历史首答或重新定级。
- GitHub请求按Windows既有授权执行：保存及检查后本地checkpoint，以完整提交SHA派给注册“GitHub 同步”会话publish，最多5次网络尝试，不在学习会话等待网络。不把本地保存／提交／交接当作远端上传完成；当前尚无本次远端成功回执，不承诺休眠或关机后继续。

### 4.171 2026-12-21：观看位置到P41，回查就绪探针并接S7

- 用户报告当前已看到P41《第七章.k8s存储-存储分类》，同意继续上一轮建议的Service检验。只更新观看位置，不推定P41已看完或存储已通过。P41分集标题按B站已核对的分集元数据记录。
- 用户问以前是否考过就绪探针。查得11月4日R2b／c辅导后书面通过：readiness失败达阈值不直接重启，停止接该Service的普通新流量，恢复Ready后可重新接流量；11月10日Q1a／b正确推演连续失败与成功阈值；12月21日S1a首答正确排除标签匹配但未就绪的后端。见4.30、4.38和4.155。历史正确证据保留，无本轮探针实验证据；如以后复习，可换新场景。
- S7是P36约24:15起的内部流量策略书面题。Kubernetes v1.22.2，`internalTrafficPolicy`为beta，题设明确`ServiceInternalTrafficPolicy`已启用。`service-lab`中的ClusterIP Service `web-internal` 为 `10.96.160.20:8088`，目标端口8080，选择`app=web`，`publishNotReadyAddresses: false`。唯一两个匹配Pod为node1的Ready `web-p1`及node2的未就绪 `web-p2`，应用的正常`GET /version`为HTTP 200和v1。客户端`client-1`在node1，`client-2`在node2，均从集群内向 `http://10.96.160.20:8088/version`发起普通新请求。网络、组件、端口正常，Pod位置与状态不变，规则和端点已收敛，无其他后端或终止中的Pod。
- 比较同一Service先后设置`internalTrafficPolicy: Cluster`和`Local`两种状态。针对每个客户端分别写能否收到HTTP 200及v1、成功时的处理Pod、以及理由，四栏空白模板。只给题设，首答待提交。v1.22 beta及策略规则沿用已核对的[v1.22 Service说明](https://github.com/kubernetes/website/blob/release-1.22/content/en/docs/concepts/services-networking/service.md#internal-traffic-policy)与[v0.22.2 Service API](https://github.com/kubernetes/api/blob/v0.22.2/core/v1/types.go)。无新实操或等级变化，时长未知。

### 4.172 2026-12-22 命令行 dry run

- 用户问命令行里的 `--dry run` 是什么意思，有什么应用场景。常见拼写为 `--dry-run`，由具体工具定义，通常用于预演变更。例：`rsync -av --dry-run ./src/ ./backup/` 预览将同步的文件，目标内容保持原样。已查本机 `rsync` 手册。
- `kubectl create deployment web --image=nginx:1.27 --dry-run=client -o yaml` 生成并打印 Deployment YAML。`kubectl apply -f deployment.yaml --dry-run=server` 把试运行请求交给 API Server，走权限、默认值填充、准入及校验，资源变更止于持久化之前。`client` 模式省略写请求，部分子命令仍可能读取集群；`server` 模式通过只能说明当时 API Server 接受该请求，镜像拉取、容器启动和探针需在实际发布后验证。12月13日回滚修复记录中已有发布前 `server` 试运行的例子，见4.78。
- 已核对课程 v1.29 和集群记录 v1.22.2 均支持 `--dry-run=client`／`--dry-run=server`。参考 [v1.22.2 kubectl 参数源码](https://github.com/kubernetes/kubernetes/blob/v1.22.2/staging/src/k8s.io/kubectl/pkg/cmd/util/helpers.go#L425)、[v1.29.0 kubectl 参数源码](https://github.com/kubernetes/kubernetes/blob/v1.29.0/staging/src/k8s.io/kubectl/pkg/cmd/util/helpers.go)和 [Kubernetes API dry run](https://kubernetes.io/docs/reference/using-api/api-concepts/#dry-run)。
- 状态为助手书面讲解，未连集群执行，用户理解未考核，实际学习时长未知。

### 4.173 2026-12-22：S7内部流量策略首答通过

- 用户在要求重贴S7完整背景后首次作答。`Cluster` 下两个集群内客户端都能收到HTTP 200和`v1`，由`web-p1`处理；`Local` 下只有node1的client-1能收到该结果，node2的client-2缺少可用的本地后端，`web-p2`未就绪。四项判断和关键理由均正确。
- 反馈：`Cluster` 的候选是整个Service的就绪端点，题中唯一可用后端是`web-p1`，因此两节点都由它处理；不将client-1的本节点理由推成其主张Cluster优先本地。`Local`把范围限制到客户端所在节点；node2虽有匹配Pod，仍缺本地就绪端点，不能退回跨节点选择。沿用4.171的v1.22.2题设、已启用特性、未发布未就绪地址及稳定状态，仅判断新请求，未观察实际失败形式。
- 记录为同一道S7场景的书面首答通过，重贴原题时未给判定提示。S1–S7均已作答，S2／S3辅导后通过的记录保留；Service整体等级与实操仍待核。观看位置仍P41，时长未知，无新增实操。下一步建议P39端点关联，对照Service总体端点与单节点可用后端；尚未布置新题。

### 4.174 2026-12-22：观看位置到P50，接S8手工端点关联

- 用户报告视频已看到第七章P50《volume 2》，同意续Service书面检验。记录观看位置，尚无存储书面作答或实操证据。S1–S7既有正确表现及帮助记录保留。
- S8对应P39手工Endpoints片段，EndpointSlice是同版本官方补充。v1.22.2书面假设：`service-lab`中的ClusterIP Service `legacy-web`省略selector，ClusterIP `10.96.170.20`，TCP端口名`http`，`port: 8088`、`targetPort: 8080`。集群内客户端访问`http://10.96.170.20:8088/version`，集群可达的外部HTTP后端为`192.0.2.40:8080`，正常响应HTTP 200和`legacy-v1`。题设中的EndpointSlice及镜像控制器启用并工作正常，配置已收敛。
- 分两个独立场景。A只有`v1` Endpoints `default/legacy-web`，地址在`subsets.addresses`，端口名`http`。B只有`discovery.k8s.io/v1` EndpointSlice `service-lab/legacy-web-v4`，`addressType: IPv4`，标签`kubernetes.io/service-name: legacy-web`，端点`ready: true`，同一地址及端口名。分别判断能否得到HTTP 200／`legacy-v1`并解释关联条件；A若不能则写正确的Endpoints名称／命名空间。题末逐项附空白模板，不要求操作或实测结果。
- 依据：[P39回查点](video-notes/P033-P040-Service-预习索引.md)及已核对的[v1.22 Service](https://github.com/kubernetes/website/blob/release-1.22/content/en/docs/concepts/services-networking/service.md#services-without-selectors)和[v1.22 EndpointSlice](https://github.com/kubernetes/website/blob/release-1.22/content/en/docs/concepts/services-networking/endpoint-slices.md#ownership)。S8待首答，Service整章等级、实操和实际时长尚无新增证据。

### 4.175 2026-12-22：S8 手工端点关联书面通过

- 用户首答A不通，原理由写“名称和命名空间都不一样”，修正表给出`metadata.name: legacy-web`、`metadata.namespace: service-lab`，并加了`kubernetes.io/service-name: legacy-web`。B判可通，正确指出`metadata.namespace`对应Service命名空间、`kubernetes.io/service-name`对应Service名称。
- 依据4.174的v1.22.2题设核对：A的原名已经同为`legacy-web`，差异只在命名空间。正确修复为在`service-lab`创建同名Endpoints，关联不要求额外的`kubernetes.io/service-name`标签。B同命名空间且标签指向`legacy-web`，EndpointSlice对象名可以是`legacy-web-v4`，HTTP 200及`legacy-v1`是题设预期。
- A结果、修正后的名称和命名空间，以及B的结果和关联字段均正确，A解释中的读表错误保留并澄清，S8记书面通过。未运行命令、连接集群或取得真实HTTP结果，不据此赋整个Service正式等级。视频仍P50，S1–S8无遗留待答；下次可接P40的`publishNotReadyAddresses`，未布置新题，实际学习时长未知。

### 4.176 2026-12-22：答疑 EndpointSlice 如何关联 Service

- 用户追问EndpointSlice对象名可为`legacy-web-v4`时怎样找到Service。答复：用`metadata.namespace`和`metadata.labels["kubernetes.io/service-name"]`组成目标Service的标识；切片自身名称只标识该切片。所以`service-lab`里标签值为`legacy-web`的切片归到`service-lab/legacy-web`，同一Service的不同切片可以有不同的对象名。
- 已核对[v1.22.2 kube-proxy源码](https://github.com/kubernetes/kubernetes/blob/v1.22.2/pkg/proxy/endpointslicecache.go#L374)，缓存的Service键确由切片命名空间和Service名称标签组成。与传统Endpoints的同名同命名空间关系分开记录，见[Service预习索引](video-notes/P033-P040-Service-预习索引.md)5.1节。本次为答疑，未另行考核或操作集群，S8原结论及P50观看位置保持。

### 4.177 2026-12-22：答疑为什么 EndpointSlice 用标签关联

- 用户追问设计理由。传统Endpoints将Service后端集中在一个对象，局部变化也会更新大对象。拆成较小的EndpointSlice后，通常只更新受影响的切片，API Server订阅者少接收和处理无关端点数据。切片名给每份对象独立身份，同命名空间下共享Service名称标签使一份Service可以关联多份切片。
- 已核对v1.22 EndpointSlice设计动机、分布和订阅更新说明，详见[Service预习索引](video-notes/P033-P040-Service-预习索引.md)5.2节。无新考核、实操、观看进度或时长证据。

### 4.178 2026-12-22：图示传统 Endpoints 与 EndpointSlice 更新

- 用户希望用图理解两种端点 API 如何更新后端。沿用v1.22.2书面假设，以同一Service的四个匹配Pod为例，只有B从Ready变为NotReady，未开启发布未就绪地址。图示kubelet上报、两个端点控制器各自更新、kube-proxy通过Watch收到整份Endpoints或受影响的EndpointSlice，以及相同的最终可用后端和ClusterIP。
- 图与适用前提见[Service预习索引](video-notes/P033-P040-Service-预习索引.md)5.3节。本次为答疑，不改变S8、P50观看位置或实操证据。

### 4.179 2026-12-22：复述确认端点更新的接收者

- 用户复述传统Endpoints的同名同命名空间关联、一份对象内存多个地址及EndpointSlice的一对多和标签关联，主线正确。将“传给Service”规范为端点控制器更新API Server里的端点对象，kube-proxy经Watch接收后更新节点转发规则。Service对象本身及ClusterIP可保持原状。
- 图中的单次就绪变化只影响一份切片；实际按发生改变的切片为单位更新，可能影响多份，并非任意Pod状态字段变化都会改端点。见[Service预习索引](video-notes/P033-P040-Service-预习索引.md)5.4节。本次是讲解后的复述确认，不增加独立考核、实操或观看进度证据。

### 4.180 2026-12-26 S9 未就绪端点发布待首答

- 用户确认继续 Service 书面检验。基于 P40 的 `publishNotReadyAddresses` 布置 S9。观看位置仍为用户此前报告的 P50，S1–S8 的结果沿用已有记录。
- 题设为 Kubernetes v1.22.2。`service-lab` 中的 ClusterIP Service `web` 为 `10.96.180.20:8088`，TCP `targetPort: 8080`，选择 `app: web`。唯一匹配的 Pod `web-p1` 同命名空间，已有 IP，未处于终止中。其唯一容器就绪探针请求 `8080/readyz`，持续收到 HTTP 503 并已达到失败阈值。应用仍在 `0.0.0.0:8080` 监听，`/version` 若收到请求则返回 HTTP 200，响应体为 `v1`。网络正常，kube-proxy 使用自动生成的 EndpointSlice。
- 场景 A 设置 `spec.publishNotReadyAddresses: false`，场景 B 只把此字段改为 `true`。每个场景都在端点和转发规则更新后，从集群内发起一次新的 `GET http://10.96.180.20:8088/version`。分别判断 Pod 的 `Ready`、EndpointSlice 中该端点的 `conditions.ready`、能否收到 HTTP 200 和 `v1`，并说明访问结果的依据。题末提供逐项对应的空白模板。
- 已核对 [v0.22.2 ServiceSpec](https://github.com/kubernetes/api/blob/v0.22.2/core/v1/types.go) 和 [v1.22.2 EndpointSlice 控制器](https://github.com/kubernetes/kubernetes/blob/v1.22.2/pkg/controller/endpointslice/utils.go)。当前待首答，Service 整章等级、实操和实际学习时长暂无新增证据。

### 4.181 2026-12-26 S9 首答反馈与 S9-R1

- 首答原意：A（`publishNotReadyAddresses: false`）判断 Pod `Ready=False`、端点 `ready=true`，客户端收到 HTTP 200 和 `v1`。B（`true`）判断 Pod `Ready=False`、端点 `ready=false`，理由是 `/readyz` 持续返回 HTTP 503 并达到失败阈值，因此 `web-p1` 不会接到流量。
- 核对结果：两组 Pod `Ready=False` 均正确。A 端点 `ready=false`，没有其他可用后端，客户端收不到题设的 HTTP 200 和 `v1`。B 端点 `ready=true`，可接收 Service 流量，按题设返回 HTTP 200 和 `v1`。`spec.publishNotReadyAddresses: true` 让自动生成的端点按就绪处理，Pod 的 Ready 仍由探针结果决定。依据 [v1.22.2 EndpointSlice 控制器](https://github.com/kubernetes/kubernetes/blob/v1.22.2/pkg/controller/endpointslice/utils.go)。
- S9-R1 为讲解后短复盘。沿用 4.180 的 v1.22.2 单 Pod 场景及场景 B 的 `true`，只把业务 `/version` 的预设响应改为 HTTP 503、响应体 `warming up`。给定 Pod `Ready=False`、网络正常、端点与转发更新已完成，要求判断 EndpointSlice 的 `conditions.ready`、新请求能否到达 `web-p1`，以及 HTTP 状态码与响应体。S9-R1 待答，无新增实操、独立复测、章末等级或学习时长证据。

### 4.182 2026-12-26 S9-R1 讲解后复盘通过

- 用户指出 S9 首答的原因是误解了 `publishNotReadyAddresses` 的开启和关闭含义。S9-R1 作答为端点 `conditions.ready=true`，因为 `publishNotReadyAddresses: true`，未就绪的 `web-p1` 可以接收 Service 请求。客户端收到 HTTP 503，响应体为 `warming up`。
- 三项均符合 4.181 的 v1.22.2 题设。Pod 保持 `Ready=False`，自动生成的 EndpointSlice 将该端点标为就绪，`/version` 的 HTTP 503 来自应用。S9-R1 记为讲解后书面复盘通过，首答保留在 4.181。本轮 S1–S9 书面练习收尾。Service 整章等级、独立复测和实操证据待补，实际学习时长未知。

### 4.183 2026-12-26 复习 Service 发布开关与两种就绪状态

- 用户要求再讲一遍 `publishNotReadyAddresses`、Pod `Ready` 和 EndpointSlice `conditions.ready` 的含义与关联。沿用 S9 的 v1.22.2 场景，Service 带选择器，EndpointSlice 自动生成，Pod 匹配且未终止。
- Pod 的 `Ready` 描述自身就绪状态；Service 的 `spec.publishNotReadyAddresses` 决定端点控制器如何处理未就绪的匹配 Pod。默认 `false` 时，端点 `conditions.ready` 跟随 Pod 就绪状态；设置 `true` 时，即使 Pod `Ready=False`，对应端点也会标为 `ready=true`。kube-proxy 根据端点条件决定端点能否接收普通 Service 新流量。S9-R1 中 `web-p1` 可接到请求，HTTP 503 和 `warming up` 来自应用。这次为复习，无新增作答或实操证据。

### 4.184 2026-12-26 答疑 发布地址与接收流量的区别

- 用户追问 `publishNotReadyAddresses` 和 `conditions.ready` 的区别，以及 Pod 后端、发布未就绪地址和接收 Service 新流量分别指什么。沿用 S9 的 v1.22.2 假设，示例中客户端访问 Service `10.96.180.20:8088`，唯一匹配的 Pod `web-p1` 假设使用 `10.244.1.23:8080`，并且 `Ready=False`、未处于终止中。
- Pod 后端是实际处理请求的 Pod，其访问目标为 Pod IP 和后端端口。`publishNotReadyAddresses` 是 Service 的配置，控制器据此写入每个端点的 `conditions.ready`。本例中即使设置为 `false`，Pod IP 也可记录在 EndpointSlice，端点标为 `ready=false`；设置为 `true` 时，端点标为 `ready=true`，这就是本例中按就绪发布的含义。
- 接收 Service 新流量指 kube-proxy 根据端点信息配置节点的转发规则后，客户端通过 Service 发起的新连接能被转发至该 Pod。本次仅作概念讲解，示例地址和结果不作为实操或新增考核证据。

### 4.185 2026-12-26 答疑 Kubernetes 配置怎样落实为行为

- 用户问，其他 Service 或组件配置是否也像 S9 一样，落实成类似 EndpointSlice 的标记。讲解时按字段的读取者和执行动作追踪。S9 中 EndpointSlice 控制器将后端就绪条件写入 API 对象，kube-proxy 读取后更新转发。PC-C4 扩容中 Deployment 控制器修改唯一活跃 ReplicaSet 的 `spec.replicas`，ReplicaSet 控制器据此创建 Pod。
- S7 的 `internalTrafficPolicy: Local` 由 kube-proxy 读取 Service 并结合已有端点信息，选择本节点上的后端，效果落实为节点的转发配置。v1.22.2 题设原先明确特性启用，本次补充 IPVS 模式前提。已核对 [IPVS ClusterIP 路径](https://github.com/kubernetes/kubernetes/blob/v1.22.2/pkg/proxy/ipvs/proxier.go#L1224)、[iptables ClusterIP 路径](https://github.com/kubernetes/kubernetes/blob/v1.22.2/pkg/proxy/iptables/proxier.go#L1049) 和 [Deployment 更新 ReplicaSet](https://github.com/kubernetes/kubernetes/blob/v1.22.2/pkg/controller/deployment/sync.go#L411)。实际集群的 kube-proxy 模式本次未检查，无新增考核或实操证据。

## 5 下次续接

视频位置为 P50，本轮 Service 的 S1–S9 书面练习已收尾，S9-R1 复盘结果见 4.182。存储章节的书面检验与实操尚未开展。相关材料见 [PROGRESS.md](PROGRESS.md) 和 [Service 预习索引](video-notes/P033-P040-Service-预习索引.md)。第五章书面 9／9 项 4 级，实操待补。

对应 P14–P25 的问题可直接查阅 [预习索引](video-notes/P014-P025-预习索引.md)；助手预习完成不覆盖上述未验证概念和历史实验状态。

## 6 归档记录

暂无。合并后记录原日期与正式笔记链接，避免重复计时或遗失未解决问题。

## 7 2026-11-03 配置补充：Mac 迁移与会话自动同步

- 用户要求：将项目上传到指定 GitHub 仓库，在公司 Mac 接续使用；已确认采用会话开始自动拉取、每次保存学习记录后自动提交推送。会话之外不运行后台定时同步。
- 平台约束：实际集群仅安装在 Windows VMware；Mac 不连接、探测或操作集群，也不向用户布置或追问需要集群实时输出的实操。可进行概念解释、命令书面推演和考核，未执行内容继续标为未验证。
- 新增 [Mac 配置与上下文](../MAC_SETUP.md)、[同步说明](../SYNC_WORKFLOW.md) 和跨平台脚本，并同步项目规则及学习画像。GitHub 登录、全局 skills、MCP、Cookie、私钥和 `.local/` 缓存不由 Git 迁移。
- 当前学习位置仍为已报告学习 P18；2026-11-02 原六题已提交，新复盘 R1–R3 待答。本次修正进度文档中残留的“六题待答”旧句，没有新增掌握证据、实验或学习时长。
- 上传验证：2026-11-03 首次提交 `5d743b9` 已推送到指定仓库 main，Windows 的真实拉取和推送验证成功，本地 13 项同步测试通过。Mac 端仍需首次配置工具和 GitHub 登录；本条是项目迁移记录，不计为 K8s 学习实操。
- 用户追问：Windows 项目的五个 Codex 会话是否会随 GitHub 克隆出现在 Mac。已明确：当前 Git 方案仅同步项目文件及其中记录的上下文，不复制会话列表与完整消息历史；Mac 新会话读取文档接续。已补入 Mac 说明 3.1，未启用或承诺原始会话迁移。

## 8 2026-11-03 配置补充：学习导航与复习方向

- 用户要求：打开项目并在会话中询问接下来学什么、有什么学习／复习方向时，自动提示目前进度与方向。
- 已在 AGENTS.md 第 9 节保存导航规则，并同步学习画像、README 和 Mac 使用说明。触发点为开始／恢复学习或询问学习安排；仅打开目录不会发消息，不创建后台提醒。
- 导航依据最新学习文件，简短给出当前位置、掌握证据、最多三个优先复习点及一个建议下一步，并按当前设备适配；Mac 不要求集群实操。没有新增作答或实验，当前仍为已报告学到 P18、新复盘 R1–R3 待答；配置耗时不计入学习时长。

## 9 2026-11-04 配置补充：安装 GitHub CLI

- 用户明确要求安装 GitHub CLI。已从 cli/cli 官方发布接口确认稳定版 v2.103.3，下载并校验 macOS arm64 ZIP 与官方 SHA-256 清单。
- 安装到 `/Users/zifeng.deng/.local/bin/gh`，原 PATH 已覆盖该目录；许可证保存在用户目录，不将可执行文件或下载缓存加入仓库。未安装 Homebrew，也未修改 shell 配置。
- `gh --version` 实际返回 2.103.3；安装前后可执行文件 SHA-256 一致。`gh auth status --hostname github.com` 确认尚未登录；下一步需要用户完成浏览器授权，然后配置 Git 使用该认证并补传本地提交，具体见 [Mac 配置说明](../MAC_SETUP.md) 2.2。
- 本次为工具安装，不改变 P18 的课程位置、已有书面验证或待验证项，也不计入实际学习时长。没有连接或修改集群。

## 10 2026-11-04 配置补充：Mac GitHub 授权与补推成功

- 用户确认已配置 GitHub 授权，并明确要求再次尝试推送。已在具备网络和钥匙串访问权限的环境验证 `gh auth status --hostname github.com`：活动账户为 Terrencezifeng，认证保存在系统 keyring，Git 使用 HTTPS。未记录 Token 内容。
- `python3 scripts/learning_sync.py push` 退出码为 0，返回 `Push complete; 6f5ec7d`，此前保留的 4 个提交已补推至指定仓库 main。
- 补推后独立读取远端 `refs/heads/main`，其 SHA 与本地 HEAD、origin/main 均为 `6f5ec7d75ae7073a62dfe90959896b257b136646`；当时工作树干净，无待推送提交。该 SHA 是本次补推验收点，后续记录提交会继续推进 main。
- 先前认证失败的阻塞已解除；后续学习记录按既有规则自动同步。授权与同步过程不计为 K8s 实操或学习时长，课程仍为 P18。

## 11 2026-11-05 配置核查：GitHub 同步与 macOS 检查恢复

- 用户实际请求：检查刚同步的 GitHub 项目，怀疑同步失败。已核对认证、远端 main、学习文件 Git blob、同步脚本和 Actions 运行，不将本次排查计作 K8s 学习或实操。
- 诊断起点：本地和远端 main 均为 efbcaf1，工作树干净；PROGRESS.md 与 PENDING.md 的远端文件哈希和本地提交一致，包含 F1a 通过与本轮短复盘收尾。文件同步实际成功。
- 实际失败点：最新 run 41863078249 初次运行的 Windows／Ubuntu 测试通过，macOS 未分配到托管 Runner，执行步骤为空，约 15 分钟后取消；GitHub 注释明确提示 macOS arm64 容量不足与 Runner 分配失败。前一次 run 41861645703 同样仅 macOS 失败。
- 验证与处理：本机 13 项同步集成测试全部通过，实际脚本 pull 成功；仅重跑最新运行中被取消的 macOS job 后，attempt 2 整体成功，三平台均通过。未修改同步脚本、测试或工作流配置。
- 完整证据与后续核查方法见 [同步说明](../SYNC_WORKFLOW.md) 第 7 节。此前学习通过结论、P18 课程位置与未知学习时长保持原状态，不新增考题；后续保存本节诊断会新增正常同步提交。

## 12 2026-11-10 配置补充：追问附完整题目背景

- 用户要求：针对已经回答的问题继续追问时，在新的追问消息中提供完整背景，避免需要向上翻找原题。
- 已写入 [项目规则](../../AGENTS.md) 第 3 节及 [学习者画像](PROFILE.md)：新消息包含独立作答所需的场景、对象、版本、前提和相关参数／片段，完整列出本轮问题、保留原题号，并在末尾提供对应的空白回答模板。原条件改变时明确说明，链接不替代题目背景。
- 本次只调整追问方式，不新增考题或掌握证据。用户引用的旧反馈用于说明格式问题，不据此把已有后续通过记录的 Q2 恢复为待答；学习进度以最新学习记录为准，配置耗时不计入学习时长。

## 13 2026-11-16 配置补充：章节评估与技能图

- 用户请求：参考 [Jane Street Socratic Tutor](https://github.com/janestreet/agent_skills/blob/master/socratic-tutor/SKILL.md)，在基础命令、控制器等完整知识主题学完后做教学评估。通过 grilling 逐轮确认范围、流程、目标及复习规则后，用户明确同意写入并要求开始。
- 已确认：按知识主题、评估前集中确认范围；先逐题首测再补弱项；技能图分列书面和实操 0–5 级，常规目标 4 级、5 级为进阶；无证据不记 0，旧记录不批量赋级，不计算整体掌握百分比。可靠历史证据可以复用，允许新场景／综合题考察已通过内容，提示后的正确不冒充独立掌握。
- 已确认：后续学习会话建议 1–2 项跨章节复习，由用户选择；一次失误先待复核，独立检查后再调整当前等级并保留历史。未达标时说明弱项对后续的影响，由用户决定继续或先补，不强制阻断课程；Mac 只做书面评估，Windows 实操仍须明确启动。
- 已写入 [项目规则](../../AGENTS.md)第 10 节、[学习画像](PROFILE.md)、[章节评估流程](CHAPTER_ASSESSMENT.md)、[评估模板](ASSESSMENT_TEMPLATE.md)及[报告目录入口](assessments/README.md)，并补齐 README、正式记录模板和 PROGRESS 的入口。详细技能图保存在实际评估报告中，PENDING 记事件与链接，PROGRESS 链接各主题最新报告，沿用 Markdown 自动同步。
- 来源边界：原技能包含持续导师循环；本项目按用户选择适配为章末评估和经确认的间隔复习。原文没有整体百分比公式，也没有可直接用于本课程的技能依赖图结构，不把本项目适配规则冒充原文要求。
- 一致性修正：依据 PENDING 4.38–4.39，修正 PROGRESS 中 containerID／restartCount 仍未验证、P19–P20 本轮全待答及 Q1–Q5 全待答的三处过时摘要。保留原日期问答和最新通过事实，无新增作答或评分。
- 本轮仅建立机制，尚未启动任何主题评估、实操或跨章节复习；最新学习证据仍为 2026-11-10，观看位置 P21，Q1–Q3 书面通过、Q4–Q5 待答，实际学习时长未知。配置耗时不计入学习时长。
- 文档验证：本次 9 份 Markdown 的 120 个标题编号、104 个本地链接、代码围栏及现有同步范围／内容检查通过，差异无空白错误。此验证针对文档接入，不代表已实际进行章节评估。

## 14 2026-11-19 配置补充：VPN 卡顿时有限重试同步

- 用户说明 Windows VPN 偶发卡顿，推送可能超时，允许多次尝试。
- 实现默认每个 fetch／push 最多尝试 5 次（首次加 4 次重试），间隔 5、10、20、30 秒；只重试暂时网络错误，同一提交重复推送不会生成额外提交。认证、权限、远端拒绝及未知错误立即停止，重试耗尽保留本地记录与提交并报告。
- 项目规则、学习画像和 [同步说明](../SYNC_WORKFLOW.md) 已同步约定。重试只在当前调用期间执行，不增加会话外后台同步，不修改 VPN、集群或学习进度；本次配置耗时不计入学习时长。
- 本机验证：Windows 的 20 项同步测试全部通过，涵盖临时失败恢复、5 次上限、永久错误立即停止、日志不泄漏远端内容、推送成功但响应丢失时不重复提交，以及耗尽后保留提交并能补推。原有学习安全检查继续通过。

## 15 2026-11-22 配置补充：Windows 按主题提交，专用会话上传

- 用户反馈 Windows VPN 重试占用学习等待，Q1–Q9 确认：Windows 每次问答只保存本地笔记，章节／知识主题收尾、明确结束／同步或切换设备，以及新会话发现遗留记录时，本地提交并交接上传；Mac 保持开始拉取、每次实质记录后推送。
- 收尾由用户或助手依据目标覆盖、题目／复盘已完成或明确延期、记录齐备、无影响收尾卡点判断。Q5 已确认；单题回答、视频观看和助手讲解结束不自动代表主题收尾。Q6 改为把重试留在独立会话，用户可新开下一章；Q7 继续最多 5 次尝试。
- Q8 明确授权创建本项目本地“GitHub 同步”会话，并授权本项目 Windows 学习会话自动向它派送指定提交请求；Q9 确认新会话补传也不等待网络，可按本地记录继续并说明远端未核对。没有后台计时或永久目录监视，切换设备前确认上传成功。
- 新增本地 status／checkpoint 和固定 SHA 的 publish；上传只 fetch 到跟踪引用及推送指定提交，不暂存／提交新章节笔记，不合并主工作树。独立上传锁允许网络等待期间继续本地提交，原白名单、凭据检查及 Mac pull／push 保留。
- 本机 29 项测试全部通过，其中新增 9 项覆盖不联网本地提交、上传期间保留新编辑／暂存、重试固定提交并允许下一章提交、旧请求不回退、远端领先不合并、分叉保留、历史凭据拦截、SHA／目标限制与耗尽恢复。规则及操作入口见 [同步流程第 9 节](../SYNC_WORKFLOW.md#9-2026-11-22-windows-按主题提交与专用会话上传)和[专用会话说明](../WINDOWS_SYNC_WORKER.md)。
- 本次为同步配置，不新增 K8s 作答、实操、观看进度或学习时长。本地保存、本地提交、任务交接和远端上传分别记录，不因建立会话就声称 GitHub 已收到更新；本机会话注册放在忽略版本控制的 `.local/learning-sync/thread.json`。
