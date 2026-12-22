# P33–P40 Service 预习索引

整理日期：2026-12-19（Asia/Shanghai）。课程为 [薪享宏福 Kubernetes v1.29](https://www.bilibili.com/video/BV1PbeueyE8V/?p=33)。实验项目的 Kubernetes 版本为 v1.22.2，本页技术补充按该版本核对。

## 1 课程目录与读取状态

用 B 站分集接口确认第六章 Service 为 P33–P40，P41 进入第七章存储。用户在 Mac 完成登录后，取得八集 `ai-zh` 字幕正文，共 4,101 条。逐集校验分 P、CID、视频时长、字幕末条时间和课程主题，再按时间顺序预读讲解与关键实验段落。P33 的 584 条字幕与 2026-12-12 的 Windows 核对记录一致。八集字幕正文各不相同，未另行核对音频和视频画面。

| 分 P | 课程标题 | CID | 时长 | 已核对字幕 |
| --- | --- | --- | --- | --- |
| [P33](https://www.bilibili.com/video/BV1PbeueyE8V/?p=33) | Service 概念原理 1 | `500001651225294` | 26:28 | 584 条，末条 26:27 |
| [P34](https://www.bilibili.com/video/BV1PbeueyE8V/?p=34) | Service 概念原理 2 | `500001651227313` | 09:55 | 226 条，末条 09:49 |
| [P35](https://www.bilibili.com/video/BV1PbeueyE8V/?p=35) | Service 工作原理及使用 1 | `500001651228233` | 29:51 | 653 条，末条 29:50 |
| [P36](https://www.bilibili.com/video/BV1PbeueyE8V/?p=36) | Service 工作原理及使用 2 | `28237957973` | 35:10 | 779 条，末条 35:04 |
| [P37](https://www.bilibili.com/video/BV1PbeueyE8V/?p=37) | Service 工作原理及使用 3 | `500001651233244` | 27:27 | 596 条，末条 27:25 |
| [P38](https://www.bilibili.com/video/BV1PbeueyE8V/?p=38) | Service 工作原理及使用 4 | `28237958279` | 29:19 | 655 条，末条 29:13 |
| [P39](https://www.bilibili.com/video/BV1PbeueyE8V/?p=39) | Endpoints | `500001651237595` | 19:49 | 411 条，末条 19:43 |
| [P40](https://www.bilibili.com/video/BV1PbeueyE8V/?p=40) | publish NotReadyAddresses | `500001651239086` | 09:01 | 197 条，末条 08:54 |

读取遵循 [bilibili-obsidian-notes 的 SKILL.md](https://github.com/le876/bilibili-obsidian-notes/blob/main/SKILL.md) 和[项目的视频工作流](../VIDEO_WORKFLOW.md)。匿名访问的轨道列表为空。登录后普通字幕接口曾为 P33、P35 返回无关字幕，为 P34、P36 返回空链接，这些结果已排除。最终用课程 `aid` 与各分集的 `cid` 从登录后的 WBI 字幕索引取轨道，校验正文后才用于本页。各 P 的来源摘要留在 `.local/bilibili/BV1PbeueyE8V/P033/` 至 `P040/` 的 `source.json`。字幕只能证明讲解所述内容；口语识别错词按上下文与官方 API 核对，画面上的完整命令、IP 与输出未当作已确认数据。

## 2 逐集预习与回查点

### 2.1 P33–P34 入口、后端更新与转发模式

- **P33** [09:46](https://www.bilibili.com/video/BV1PbeueyE8V/?p=33&t=586) 起用 Nginx、Tomcat 展示为什么手工维护易变的 Pod IP 会增加改动；[12:43](https://www.bilibili.com/video/BV1PbeueyE8V/?p=33&t=763)–14:46 转到由 Service 提供入口，并按标签和就绪接续变动的后端。这个片段是 S1 的课程依据。讲解中的可用性示例有合格后端这一前提，处理故障时仍需确认实际端点。
- **P33** [14:57](https://www.bilibili.com/video/BV1PbeueyE8V/?p=33&t=897) 起区分 userspace、iptables 和 IPVS；[21:00](https://www.bilibili.com/video/BV1PbeueyE8V/?p=33&t=1260)–24:53 比较 kube-proxy 参与代理与主要负责写节点规则的区别。学习时抓住模式和职责，历史版本号以对应文档核对。
- **P34** [00:00](https://www.bilibili.com/video/BV1PbeueyE8V/?p=34)–04:50 先讲 `kubectl edit` 及服务端校验；[05:05](https://www.bilibili.com/video/BV1PbeueyE8V/?p=34&t=305)–09:18 演示编辑 `kube-system` 的 kube-proxy ConfigMap、让 Pod 重新加载配置，再对照 IPVS 的虚拟服务和后端地址。此段是课程集群的配置变更，适合先做书面观测链分析。

### 2.2 P35–P36 Service 类型、端口、DNS 与内部流量策略

- **P35** [01:06](https://www.bilibili.com/video/BV1PbeueyE8V/?p=35&t=66) 起讲 ClusterIP；[07:35](https://www.bilibili.com/video/BV1PbeueyE8V/?p=35&t=455) 起解释 NodePort，以及客户端只访问一个 Node IP 时的故障点；[14:38](https://www.bilibili.com/video/BV1PbeueyE8V/?p=35&t=878) 起引出外部负载均衡入口，[21:41](https://www.bilibili.com/video/BV1PbeueyE8V/?p=35&t=1301) 切到 ExternalName 的 DNS 别名。[26:30](https://www.bilibili.com/video/BV1PbeueyE8V/?p=35&t=1590)–29:38 用清单区分 Service 的入口端口和后端端口。
- **P36** [11:50](https://www.bilibili.com/video/BV1PbeueyE8V/?p=36&t=710)–15:30 通过 HTTP 就绪探测路径的文件有无，观察同标签 Pod 未就绪或就绪时，后端集合和业务访问的变化；[16:16](https://www.bilibili.com/video/BV1PbeueyE8V/?p=36&t=976)–24:15 对比直接访问 ClusterIP 与通过集群 DNS 解析 Service 名称。DNS 解析、TCP 连通、HTTP 业务响应是三项可分别观察的结果。
- **P36** [24:15](https://www.bilibili.com/video/BV1PbeueyE8V/?p=36&t=1455) 起进入 `internalTrafficPolicy`，[32:24](https://www.bilibili.com/video/BV1PbeueyE8V/?p=36&t=1944) 起演示 `Local` 下访问来源节点没有本地后端的情形。课程提到 v1.26 已稳定；项目 v1.22 文档把该字段标为 beta。

### 2.3 P37–P38 会话亲和、NodePort 与外部访问

- **P37** [05:26](https://www.bilibili.com/video/BV1PbeueyE8V/?p=37&t=326)–10:54 对比默认 `None` 和 `sessionAffinity: ClientIP`，从多次连接的后端主机名与 IPVS 信息查看是否保持亲和。[14:37](https://www.bilibili.com/video/BV1PbeueyE8V/?p=37&t=877) 起读 NodePort 清单，[24:57](https://www.bilibili.com/video/BV1PbeueyE8V/?p=37&t=1497) 起演示从节点地址访问。课程图里的端口与清单示例要分别核对，v1.22 默认 NodePort 分配范围为 `30000–32767`。
- **P38** [00:00](https://www.bilibili.com/video/BV1PbeueyE8V/?p=38) 先纠正上一段的策略口误，[04:46](https://www.bilibili.com/video/BV1PbeueyE8V/?p=38&t=286) 起演示 NodePort 对外访问时 `externalTrafficPolicy: Local`。`internalTrafficPolicy` 和 `externalTrafficPolicy` 都可取 `Cluster`、`Local`，判断时先确认流量从哪里来。
- **P38** [08:40](https://www.bilibili.com/video/BV1PbeueyE8V/?p=38&t=520) 起讨论外部地址和 LoadBalancer 提供方；[18:26](https://www.bilibili.com/video/BV1PbeueyE8V/?p=38&t=1106) 起用外部数据库解释 ExternalName，[21:41](https://www.bilibili.com/video/BV1PbeueyE8V/?p=38&t=1301) 进入 DNS 别名实验；[27:10](https://www.bilibili.com/video/BV1PbeueyE8V/?p=38&t=1630) 回看 ClientIP 亲和超时。云平台注解属于具体负载均衡实现的约定。

### 2.4 P39–P40 手工端点与未就绪地址

- **P39** [00:36](https://www.bilibili.com/video/BV1PbeueyE8V/?p=39&t=36)–05:24 区分带 selector 时自动维护端点、无 selector 时显式提供端点；[12:33](https://www.bilibili.com/video/BV1PbeueyE8V/?p=39&t=753)–16:15 演示同名同命名空间的手工 Endpoints，使用 `subsets` 配置后端地址和端口。这里的证据顺序是先查看 Service，再看端点是否具备目标地址，最后验证请求。
- **P40** [02:37](https://www.bilibili.com/video/BV1PbeueyE8V/?p=40&t=157) 起复用一个 HTTP 就绪探测案例；[04:32](https://www.bilibili.com/video/BV1PbeueyE8V/?p=40&t=272)–05:36 观察默认行为，[06:07](https://www.bilibili.com/video/BV1PbeueyE8V/?p=40&t=367)–07:29 启用 `publishNotReadyAddresses: true` 后重新访问。要分别判断 Pod 的 Ready、端点是否参与访问、HTTP 应用是否返回预期内容。

## 3 Kubernetes v1.22 官方补充

以下是按本项目版本核对的技术说明。课程实验中的具体命令、地址和完整输出仍需结合对应画面核对。

### 3.1 入口、候选后端与可用后端

- 普通 ClusterIP Service 给客户端提供一个集群内地址。Service 对象保留时，后端 Pod 被替换可以更新后端地址，客户端仍使用该 Service 的 ClusterIP 和端口。如果集群 DNS 可用，客户端也可以使用 Service 名称。
- 带选择器的 Service 依据同一命名空间中的 Pod 标签确定候选后端。标签匹配和端点就绪是两项判断。Pod 的 Deployment 或 ReplicaSet 归属可以用于排查对象关系，Service 的选择规则仍看标签。
- Service 与后端之间的关联由控制平面维护。节点上的 kube-proxy 在传统部署中根据 Service 和端点信息配置转发规则。遇到 `iptables` 或 IPVS 演示时，先识别题设中的模式。项目已有的 v1.22.2 快照只说明 kube-proxy 在运行，当前使用的模式尚无本轮证据。

来源：[v1.22 Service](https://github.com/kubernetes/website/blob/release-1.22/content/en/docs/concepts/services-networking/service.md)、[v1.22 集群 DNS](https://github.com/kubernetes/website/blob/release-1.22/content/en/docs/concepts/services-networking/dns-pod-service.md)。

### 3.2 端口和访问路径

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

### 3.3 Endpoints、EndpointSlice 和就绪发布

- `Endpoints` 和 `EndpointSlice` 都能提供后端地址和端口的信息。传统 Endpoints 用 `subsets.addresses` 和 `subsets.notReadyAddresses` 表示就绪分类。EndpointSlice 将后端分组，通常用 `kubernetes.io/service-name` 标签与 Service 关联，并为每个端点记录 `conditions.ready`。`discovery.k8s.io/v1` 的 EndpointSlice 在 v1.21 已稳定，v1.22.2 可以使用。
- 创建带 `selector` 的 Service 后，控制平面按匹配的 Pod 自动维护端点。省略 `selector` 时，不能依赖自动选择 Pod，可以显式维护后端端点。诊断时要先看 Service 有没有选择器，再看实际端点如何生成。
- `publishNotReadyAddresses: true` 会让端点使用方忽略通常的就绪限制。Kubernetes 生成的 Endpoints 和 EndpointSlice 会把这些端点视作就绪，即使 Pod 自身仍未就绪。这个配置常用于 StatefulSet 的 Headless Service，让实例能够在就绪前互相发现。解释实验时分别看 Pod 的 Ready、端点条件和应用是否真的能响应。

来源：[v1.22 EndpointSlice](https://github.com/kubernetes/website/blob/release-1.22/content/en/docs/concepts/services-networking/endpoint-slices.md)、[v0.22.2 ServiceSpec 定义](https://github.com/kubernetes/api/blob/v0.22.2/core/v1/types.go)、[v0.22.2 EndpointSlice 定义](https://github.com/kubernetes/api/blob/v0.22.2/discovery/v1/types.go)。

### 3.4 流量策略与会话亲和

- `internalTrafficPolicy` 约束集群内流量，在 v1.22 为 beta。`externalTrafficPolicy` 约束 NodePort、LoadBalancer 等外部入口的流量。对相应流量取 `Local` 时，通常只使用处理该流量的节点上的就绪端点；题目涉及终止中端点或特性开关时要另给前提。
- `sessionAffinity: ClientIP` 按来源 IP 保持亲和，默认关闭。`sessionAffinityConfig.clientIP.timeoutSeconds` 的默认值是 `10800` 秒。验证时分清新 TCP 连接、HTTP 连接复用和应用自己的会话状态，不能只凭一次请求下结论。

来源：[v1.22 Service 流量策略](https://github.com/kubernetes/website/blob/release-1.22/content/en/docs/concepts/services-networking/service.md#traffic-policies)、[v0.22.2 Service API 定义](https://github.com/kubernetes/api/blob/v0.22.2/core/v1/types.go)。

## 4 后续讲解与检验范围

| 顺序 | 用例 | 检验时明确要回答的内容 |
| --- | --- | --- |
| 1 | 接续 P33 的 S1 | 后端选择理由、Pod 更替后的可用后端、ClusterIP 和客户端访问地址是否变化 |
| 2 | 读端口映射 | 客户端访问的目标、请求最终到达的 Pod 端口、应用实际需要监听的端口 |
| 3 | 同一 Service 从不同位置访问 | 写清流量来自哪里、对应哪一个 TrafficPolicy、目标节点有没有可用后端 |
| 4 | 找出不通的位置 | 题设给出 selector、端点状态与端口，写出优先核对哪一项和判定依据 |
| 5 | 比较发布未就绪地址前后 | 同一 Pod 的 Ready 状态、端点发布状态，以及业务响应能否通过；涉及 HTTP 时在题面明确状态码与响应体的要求 |

## 5 学习中的问题与解答

2026-12-19 用户提出先预习 Service 及随后分集，并完成 B 站登录。当时尚未提交 S1 首答。

### 5.1 EndpointSlice 如何关联 Service

2026-12-22 用户在 S8 后追问：EndpointSlice 的对象名可以是 `legacy-web-v4`，怎样找到 Service `legacy-web`？

- 传统 Endpoints 用自己的 `metadata.namespace` 和 `metadata.name` 组成 Service 标识。
- EndpointSlice 用自己的 `metadata.namespace` 和标签 `metadata.labels["kubernetes.io/service-name"]` 的值组成 Service 标识。`service-lab` 中标签值为 `legacy-web` 的切片会归到 `service-lab/legacy-web`。切片自己的 `metadata.name` 标识这份切片；同一 Service 的多份切片有不同的对象名，并共享同一关联标签。
- 自动维护的 EndpointSlice 通常还有 `ownerReferences`，用来表达资源归属。v1.22.2 的 kube-proxy 按上述命名空间和标签识别目标 Service。

已核对 [v1.22.2 kube-proxy 的 EndpointSlice 查找键](https://github.com/kubernetes/kubernetes/blob/v1.22.2/pkg/proxy/endpointslicecache.go#L374)及 [v1.22 EndpointSlice 文档的 Ownership 小节](https://github.com/kubernetes/website/blob/release-1.22/content/en/docs/concepts/services-networking/endpoint-slices.md#ownership)。本条为答疑，无新考核结果或集群实操。

### 5.2 为什么 EndpointSlice 用标签关联

2026-12-22 用户追问这个设计的理由。传统 Endpoints 将一个 Service 的后端放在一个对象里。后端很多时，即使只有一个 Pod 地址或就绪状态改变，也要更新这一整个对象。API Server 的订阅者会收到更新后的对象，节点多时会放大网络流量和处理开销。

EndpointSlice 把后端分到多个较小的对象。单个端点变化时，通常只更新受影响的切片。一个命名空间内每个 EndpointSlice 需要有自己的对象名；归属同一 Service 的各切片，共用 `kubernetes.io/service-name` 标签。kube-proxy 把同一命名空间里标签值相同的有效切片归到同一个 Service。

依据 [v1.22 EndpointSlice 的设计动机与分布](https://github.com/kubernetes/website/blob/release-1.22/content/en/docs/concepts/services-networking/endpoint-slices.md#motivation)。本条为答疑，无新考核或实操。

### 5.3 同一次 Pod 变化在两种端点 API 中如何更新

2026-12-22 用户要求图示传统 Endpoints 与 EndpointSlice 的更新过程。书面示例：在 v1.22.2 中，ClusterIP Service `service-lab/legacy-web` 的 `selector: {app: web}` 匹配 A、B、C、D 四个 Pod，`publishNotReadyAddresses: false`。起初四个 Pod 就绪；后来只有 B 变为未就绪。图中比较两种端点数据路径，并假设这次不重新分配切片。

```mermaid
flowchart TB
    P["Pod B 从 Ready 变为 NotReady<br/>kubelet 向 API Server 上报 Pod 状态"]
    subgraph LEG["传统 Endpoints 路径"]
        direction TB
        E["Endpoints 控制器更新 legacy-web<br/>原来：A、B、C、D 都在 addresses<br/>现在：addresses 是 A、C、D<br/>notReadyAddresses 是 B"]
        EW["kube-proxy 的 Watch 收到<br/>更新后的整份 Endpoints 对象"]
        E --> EW
    end
    subgraph SLI["EndpointSlice 路径"]
        direction TB
        S["EndpointSlice 控制器更新 slice-a<br/>slice-a 包含 A、B，其中 B 变为 ready=false<br/>包含 C、D 的 slice-b 保持原样"]
        SW["kube-proxy 的 Watch 收到<br/>更新后的 slice-a 对象"]
        S --> SW
    end
    P --> E
    P --> S
    EW --> R["规则更新后，新请求可用后端都是 A、C、D<br/>Service 的 ClusterIP 保持原样"]
    SW --> R
```

`slice-a` 和 `slice-b` 均在 `service-lab`，并共享 `kubernetes.io/service-name: legacy-web`。本例相比传统 Endpoints，更新通过 Watch 传递的数据少了一份切片。实际 Pod 删除和补建的先后可能影响多个切片，需按对应对象的变化观察。依据 [v1.22 EndpointSlice 的就绪条件和切片分布](https://github.com/kubernetes/website/blob/release-1.22/content/en/docs/concepts/services-networking/endpoint-slices.md#conditions)及 [v0.22.2 Endpoints 字段](https://github.com/kubernetes/api/blob/v0.22.2/core/v1/types.go)。本条为书面示意，无集群操作或新考核证据。

### 5.4 复述确认：谁接收后端更新

2026-12-22 用户复述：传统 Endpoints 可在一个同名同命名空间的对象中记录多个后端地址，EndpointSlice 按命名空间和 Service 名标签归组，每个 Service 可以关联多份切片。关联规则和增量范围的主线正确。

精确表述：Pod 的变化影响端点信息时，端点控制器把受影响的 API 对象更新写入 API Server，kube-proxy 通过 Watch 接收并更新节点的转发规则。传统路径按一份 `Endpoints` 对象更新，切片路径按实际变化的 `EndpointSlice` 对象更新。图中 B 仅改变 Ready，只有一份切片受影响；删除、补建或切片重新分组可能涉及多份。这个过程中 Service 对象及其 ClusterIP 可保持原状。本条是答疑后的复述确认，无新独立考核或实操证据。
