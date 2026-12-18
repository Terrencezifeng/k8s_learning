# P33–P40 Service 预习索引

整理日期：2026-12-19（Asia/Shanghai）。课程为 [薪享宏福 Kubernetes v1.29](https://www.bilibili.com/video/BV1PbeueyE8V/?p=33)。实验项目的 Kubernetes 版本为 v1.22.2，本页技术补充按该版本核对。

## 1 课程目录与读取状态

本次核对 B 站课程页和分集接口，确认第六章 Service 为 P33–P40，P41 已进入第七章存储。P33 的时间点沿用 2026-12-12 在 Windows 上核对的 `ai-zh` 字幕，Mac 本次未重新取得原字幕。P34–P40 当前只有课程目录，尚无字幕或关键帧证据。

| 分 P | 课程标题 | CID | 时长 | 可用证据 |
| --- | --- | --- | --- | --- |
| [P33](https://www.bilibili.com/video/BV1PbeueyE8V/?p=33) | Service 概念原理 1 | `500001651225294` | 26:28 | 既有 AI 字幕核对记录，[12:43](https://www.bilibili.com/video/BV1PbeueyE8V/?p=33&t=763)–14:46 涉及标签选择、就绪状态和变动中的后端 |
| [P34](https://www.bilibili.com/video/BV1PbeueyE8V/?p=34) | Service 概念原理 2 | `500001651227313` | 09:55 | 目录已核对 |
| [P35](https://www.bilibili.com/video/BV1PbeueyE8V/?p=35) | Service 工作原理及使用 1 | `500001651228233` | 29:51 | 目录已核对 |
| [P36](https://www.bilibili.com/video/BV1PbeueyE8V/?p=36) | Service 工作原理及使用 2 | `28237957973` | 35:10 | 目录已核对 |
| [P37](https://www.bilibili.com/video/BV1PbeueyE8V/?p=37) | Service 工作原理及使用 3 | `500001651233244` | 27:27 | 目录已核对 |
| [P38](https://www.bilibili.com/video/BV1PbeueyE8V/?p=38) | Service 工作原理及使用 4 | `28237958279` | 29:19 | 目录已核对 |
| [P39](https://www.bilibili.com/video/BV1PbeueyE8V/?p=39) | Endpoints | `500001651237595` | 19:49 | 目录已核对 |
| [P40](https://www.bilibili.com/video/BV1PbeueyE8V/?p=40) | publish NotReadyAddresses | `500001651239086` | 09:01 | 目录已核对 |

本次读取了 [bilibili-obsidian-notes 的 SKILL.md](https://github.com/le876/bilibili-obsidian-notes/blob/main/SKILL.md) 和[项目的视频工作流](../VIDEO_WORKFLOW.md)。八集匿名字幕接口均正常响应，但轨道列表为空。P33 的接口还返回 `need_login_subtitle: true`，课程页也显示登录提示。逐集字幕和必要画面待取得可用的 B 站会话或字幕文件后继续核对。Windows 上的 P33 字幕来源和时间点详见 [PENDING.md](../PENDING.md) 4.65 节。

## 2 Kubernetes v1.22 官方补充

以下内容用于后续讲解和出题，依据官方资料和 API 定义。视频中具体的演示顺序、命令和输出仍待核对。

### 2.1 入口、候选后端与可用后端

- 普通 ClusterIP Service 给客户端提供一个集群内地址。Service 对象保留时，后端 Pod 被替换可以更新后端地址，客户端仍使用该 Service 的 ClusterIP 和端口。如果集群 DNS 可用，客户端也可以使用 Service 名称。
- 带选择器的 Service 依据同一命名空间中的 Pod 标签确定候选后端。标签匹配和端点就绪是两项判断。Pod 的 Deployment 或 ReplicaSet 归属可以用于排查对象关系，Service 的选择规则仍看标签。
- Service 与后端之间的关联由控制平面维护。节点上的 kube-proxy 在传统部署中根据 Service 和端点信息配置转发规则。遇到 `iptables` 或 IPVS 演示时，先识别题设中的模式。项目已有的 v1.22.2 快照只说明 kube-proxy 在运行，当前使用的模式尚无本轮证据。

来源：[v1.22 Service](https://github.com/kubernetes/website/blob/release-1.22/content/en/docs/concepts/services-networking/service.md)、[v1.22 集群 DNS](https://github.com/kubernetes/website/blob/release-1.22/content/en/docs/concepts/services-networking/dns-pod-service.md)。

### 2.2 端口和访问路径

| 字段或类型 | 看什么 |
| --- | --- |
| `port` | 客户端访问 Service 入口时使用的端口 |
| `targetPort` | 转到后端地址时使用的端口。可以写数字，也可以引用 Pod 中的端口名称。省略时默认与 `port` 相同 |
| `nodePort` | NodePort 在节点 IP 上提供的端口。是否能从集群外访问还要看节点地址可达性和端口放行 |
| `LoadBalancer` | 向环境中的负载均衡实现申请外部入口，查看 Service 的 `.status.loadBalancer` 能否看到结果 |
| `ExternalName` | 使用 DNS CNAME 指向外部名称 |
| `clusterIP: None` | Headless Service 不分配 ClusterIP。有选择器时，DNS 可解析到后端地址 |

排查端口时，先确认客户端实际访问的地址和端口，再确认 `targetPort` 指向哪一个后端端口，最后核对进程实际监听的端口。例如 Service 使用端口 `80` 转到 Pod 的 `8080` 时，应用需要确实在 Pod 的 `8080` 接受连接。Pod 清单里的 `containerPort` 可用于声明端口和提供端口名，实际监听由应用程序决定。

来源：[v1.22 Service 的定义与类型](https://github.com/kubernetes/website/blob/release-1.22/content/en/docs/concepts/services-networking/service.md)。

### 2.3 Endpoints、EndpointSlice 和就绪发布

- `Endpoints` 和 `EndpointSlice` 都能提供后端地址和端口的信息。传统 Endpoints 用 `subsets.addresses` 和 `subsets.notReadyAddresses` 表示就绪分类。EndpointSlice 将后端分组，通常用 `kubernetes.io/service-name` 标签与 Service 关联，并为每个端点记录 `conditions.ready`。`discovery.k8s.io/v1` 的 EndpointSlice 在 v1.21 已稳定，v1.22.2 可以使用。
- 创建带 `selector` 的 Service 后，控制平面按匹配的 Pod 自动维护端点。省略 `selector` 时，不能依赖自动选择 Pod，可以显式维护后端端点。诊断时要先看 Service 有没有选择器，再看实际端点如何生成。
- `publishNotReadyAddresses: true` 会让端点使用方忽略通常的就绪限制。Kubernetes 生成的 Endpoints 和 EndpointSlice 会把这些端点视作就绪，即使 Pod 自身仍未就绪。这个配置常用于 StatefulSet 的 Headless Service，让实例能够在就绪前互相发现。解释实验时分别看 Pod 的 Ready、端点条件和应用是否真的能响应。

来源：[v1.22 EndpointSlice](https://github.com/kubernetes/website/blob/release-1.22/content/en/docs/concepts/services-networking/endpoint-slices.md)、[v0.22.2 ServiceSpec 定义](https://github.com/kubernetes/api/blob/v0.22.2/core/v1/types.go)、[v0.22.2 EndpointSlice 定义](https://github.com/kubernetes/api/blob/v0.22.2/discovery/v1/types.go)。

## 3 后续讲解与检验范围

| 顺序 | 用例 | 检验时明确要回答的内容 |
| --- | --- | --- |
| 1 | 接续 P33 的 S1 | 后端选择理由、Pod 更替后的可用后端、ClusterIP 和客户端访问地址是否变化 |
| 2 | 读端口映射 | 客户端访问的目标、请求最终到达的 Pod 端口、应用实际需要监听的端口 |
| 3 | 找出不通的位置 | 题设给出标签、端点状态与端口，写出优先核对哪一项和判定依据 |
| 4 | 比较发布未就绪地址前后 | 同一 Pod 的 Ready 状态、端点发布状态，以及业务响应能否通过；涉及 HTTP 时在题面明确状态码与响应体的要求 |

## 4 学习中的问题与解答

本轮用户提出先预习 Service 及随后分集，便于后续提问和讲解。尚未提交 S1 首答或报告新的已看完分集。
