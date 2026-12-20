# K8s 当前计划

当前已完成集群修复及历史验收，学习导航更新于2026-12-21。本次学习已结束：第五章Pod控制器P22–P32书面9／9项4级；第六章Service的S1–S6已完成，S1／S4／S5／S6书面通过，S2／S3辅导后通过，无遗留待答，实操及Service正式等级另核。视频观看登记仍P33《Service概念原理1》，最新书面练习对应P38外部流量策略的部分，不能视为后续分P逐集已看完。下次优先P36约24:15起的internalTrafficPolicy，按v1.22必要前提继续一次一道书面题。实际学习时长未知；完整进展见[学习进度](docs/learning/PROGRESS.md)及[PENDING.md](docs/learning/PENDING.md)4.170。

2026-12-14历史实操验收：RB0–RB3回滚巩固及清理已收尾，用户完成操作，助手结合history、录制日志和当时实时状态核对实验Namespace k8s-lab-rollback-20261213已NotFound，master清单APP_VERSION=v1及统一日志保留，default原nginx／Service正常、NodePort实测HTTP200。健康v1／修订6及IP仅为历史，不是当前集群状态；默认回滚分支未覆盖、助手补查和代操作边界保留，不推定独立等级。master/root的history及手动lab-record已配置并验证，实际实验前提醒确认录制，只给必要参数和验收标准，用户组织命令；旧lab-web故障另记。Windows结束或明确同步时本地checkpoint后交专用会话上传，不将派单视作GitHub已收到。

## 1 已完成的工作

- [x] 建立 vm01、node1、node2 三个 SSH MCP 连接别名。
- [x] 检查 Kubernetes、kubelet、containerd、证书和网络状态。
- [x] 续签过期控制平面证书，恢复 API Server 和 etcd 之间的 TLS 通信。
- [x] 恢复 node1、node2 的 kubelet 客户端凭据和证书自动轮换。
- [x] 修正 containerd 默认 bridge CNI 与 Flannel 的配置冲突。
- [x] 补齐 Flannel CNI 初始化步骤，将 /run 挂载收窄到 /run/flannel。
- [x] 清除失效的 containerd 代理配置，调整启动等待时间。
- [x] 修复 Nginx 和 Dashboard 的镜像启动问题。
- [x] 完成验收并清理临时测试 Pod。
- [x] 生成中文 Debug 日志和原始修复记录。

## 2 修复验收标准与结果

| 验收项 | 结果 |
| --- | --- |
| 1 Master + 2 Worker | 全部 Ready |
| etcd 与 API Server | endpoint health 和 readyz 通过 |
| Flannel、kube-proxy | 分别 3/3 Ready |
| CoreDNS | 2/2 Ready |
| 跨节点 Pod 网络 | 6 个通信方向均通过，测试包无丢失 |
| 集群 DNS | 三个节点上的测试 Pod 均能解析集群服务 |
| Service HTTP | 三处测试均获得 Nginx 页面 |
| NodePort | 三个节点的 30255 端口均返回 HTTP 200 |
| Dashboard | 页面探测返回 HTTP 200 |
| 测试资源清理 | 临时命名空间已删除 |

完整证据见 [Debug 日志](logs/k8s-debug-20261028.log)。

## 3 后续学习建议

以下保留修复交接时的阶段目标，并补入截至 2026-10-30 的学习证据。P1–P12 按用户确认记为已学；用户随后已报告学习 P14、P15。课程位置与逐项掌握情况以 [学习进度](docs/learning/PROGRESS.md) 为准，不能把助手的环境修复或预习计入用户独立能力。后续仍在独立实验命名空间内操作，并清理当次创建的资源。

| 阶段 | 学习内容 | 当前证据 | 完成标志 |
| --- | --- | --- | --- |
| 1 基础对象 | Node、Namespace、Pod、Deployment、标签与选择器；查看现有 Nginx | 基础查询、归属与运行位置有实操证据；清单、标签查询、logs／describe／explain 有书面证据；Service 与完整排障待验证 | 能解释 Deployment、Pod、Service 之间的关系，并用 get、describe、logs 排查状态 |
| 2 部署与扩缩容 | 创建实验 Deployment，调整副本，观察调度、自愈和滚动更新 | 已按指导创建、扩为 2 副本、删除单个 Pod 后观察补建并清理；缩容、滚动更新、回滚及脱离提示独立复现待验证 | 能完成一次部署、扩缩容和更新，并说明 Pod 的变化 |
| 3 网络访问 | Pod IP、ClusterIP、NodePort、DNS；观察两个 Worker 之间的通信 | 端口声明不改变真实监听已书面通过；Service 端口关系已讲解未验证，暂无本阶段用户独立访问实验记录 | 能验证 Pod、Service、NodePort 三种访问路径，并解释差别 |
| 4 配置与维护 | ConfigMap、Secret 基本使用、资源请求与限制、事件、日志和证书检查 | 有相关概念补充和历史助手维护，未计作用户独立完成配置或排障 | 能定位一次实验故障，并写出故障现象、证据、原因和处理结果 |

P19–P21 的 Q1–Q5 场景题已书面收尾；用户现报告观看至 P33，T1–T7 是控制循环与选择器的书面练习，D1–D3 是 Deployment 更新／回滚的书面练习。P30–P32 的 T8 DaemonSet、J1 Job／CronJob 入门书面检查已收尾，接续 P33 的 S1 Service 场景；相关证据和未验证项见 [学习进度](docs/learning/PROGRESS.md)；本轮未连接或修改集群。

部署、观察、暴露服务、扩缩容和更新也是 Kubernetes 官方入门教程的主要练习顺序，可参考 [Learn Kubernetes Basics](https://kubernetes.io/docs/tutorials/kubernetes-basics/)。当前集群为 v1.22.2，使用文档示例前需要核对对应版本支持的 API 和字段。

## 4 维护事项

- [ ] 下次使用前重新检查节点、Pod、运行时和网络状态。
- [ ] 在需要升级时单独制定版本迁移计划，不在基础练习中顺带升级整个集群。
- [ ] 控制平面证书到期前检查并续签；本次新证书到期约为北京时间 2027-10-28。
- [ ] 如需长期运行，再规划备份、整机重启验收和资源扩容。

kubelet 自动轮换已恢复，控制平面证书的维护仍需单独安排。相关机制见 [kubeadm 证书管理](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-certs/)。本项目没有配置新的定时任务。

## 5 本次范围

本次修复依据用户要求跳过了 etcd 和配置备份，没有重建集群或升级 Kubernetes。该选择属于本次测试环境修复记录；后续实验和维护按当次需求确定范围。
