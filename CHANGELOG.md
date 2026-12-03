# Changelog

## Unreleased

- 修复监控插件卸载后仍显示“已安装”：插件列表改为读取现用 `appgroups.w7panel.com`。此前页面读取遗留 `appgroups.w7panel.w7.com`，新组对象卸载成功后仍会被旧对象误判为已安装。

- 为 Sysbox 恢复告警增加 Alertmanager 与企业微信机器人转发器，Webhook 从现有 Kubernetes Secret 读取。此前仅有规则评估和可选 Alertmanager 地址，218 无通知服务，恢复故障无法送达企业微信群。

- 修复监控插件“应用菜单”切走当前监控管理页后只能用浏览器返回的问题：在新标签页打开独立插件应用，保留原列表标签页供直接返回。

- 将 Chart 版本推进到 1.0.41，以便从包含新版前端的任务目录发布高于线上安装版 1.0.40 的制品；此前从旧 `dev-v1` 主目录执行 `make full` 将旧 UI 打包为 1.0.40，线上升级后仍显示旧页面。

- 监控插件列表对已安装应用调用面板的制品更新检测，出现新版本时提供更新说明和升级入口，便于直接升级独立插件应用。

- 从 Helm Chart 移除 `MicroApp` 模板；制品库发布时会追加该资源，避免重复定义及 Chart 版本与应用前端目录不一致。

- 监控插件页对齐网关插件列表的 20px 页面留白、白色列表容器与可折叠分类标题；监控大屏增加 Pod 状态、命名空间分布和节点详情，以便在同一页查看集群资源与工作负载情况。

- 监控插件列表沿用网关插件页的搜索、分组标题和无表头布局，并按制品市场 `监控插件` 标签展示应用。已安装应用实际使用 `helm` 类型 AppGroup，现按制品 `identify` 匹配状态，使卸载、应用菜单和卸载后的重新安装入口正确显示。

- 修复监控管理左侧菜单切换无效：监听宿主 Wujie `routeChange` 事件并切换前端路由，使监控大屏与监控插件菜单显示对应页面。

- 修复从旧版监控 release 使用 `--reuse-values` 升级时 Sysbox 告警模板空指针：旧 values 没有 `sysboxRecoveryAlerts`、`longhornMetrics` 或 `kubeletVolumeMetrics`，现在按未配置处理，避免模板空指针；配置这些功能后仍按原规则生成资源。

- 为 Sysbox 恢复失败与高频旧 FUSE FD 读取增加 VMAlert/VMRule；配置现有 Alertmanager 地址后启用评估与投递。此前只有指标入库，平台没有规则评估器，无法发出告警。VMAlert 单独禁用 AppArmor 限制，避免规则热重载时自发 SIGHUP 被拒绝而重启。

- 修复 vmagent 在启用 `cri-containerd.apparmor.d` 的节点收到配置重载后 CrashLoopBackOff：内核拒绝其向自身发送 SIGHUP，进程因 `cannot send SIGHUP to itself: permission denied` panic。仅将 vmagent 容器设为 AppArmor unconfined，使重载和指标入库恢复；其他监控容器仍沿用原策略。

- 默认启用 node-exporter textfile collector 读取宿主 `/run/sysbox-metrics`。Sysbox 的恢复指标 socket 位于 root-only 目录，非 root 采集器无法直接读取；独立只读 textfile 让每节点现有采集器抓取恢复成功率和延迟直方图，不增加 sidecar 或网络端口。

- 将 Higress `VMPodScrape`、Vector 访问日志及工作负载快照资源迁到 `metrics-plugins/metrics-traffic`，使流量监测独立安装；本 Chart 继续管理 VictoriaLogs 和原有 PVC，避免迁移时丢失历史日志。升级时须先停用旧采集再启用插件采集，避免重复入库。

- 统一 Make 发布目标并新增 `make full VERSION=x.y.z`，根据指定版本打包 Helm 和推送 ZPK；本项目没有 UI 或自有镜像，对应阶段跳过，避免继续依赖硬编码的旧 Helm 包名。

- 修复 Sysbox CKM 内 node-exporter 因根目录不是 shared/slave 挂载而无法生成容器规格的问题：根 Chart 默认不为 /host/root 请求挂载传播，使采集 Pod 能启动；此前该错误会让 node-exporter DaemonSet 持续不就绪。

- 新增仓库内 `w7panel-metrics-monitoring` Skill，汇总本 Chart 实际采集的指标、标签、PromQL/LogsQL 用法及采集排障路径，便于按统一口径查询监控数据。

- kubelet PVC 容量采集改为默认关闭，避免 kubelet 未暴露卷统计指标时产生不必要的全量 `/metrics` 抓取；需要时可通过 `kubeletVolumeMetrics.enabled=true` 开启。

- 新增 Longhorn 容量采集与 kubelet PVC 容量采集配置：采集卷申请容量、Longhorn 后端实际占用及 PVC 文件系统用量指标。kubelet 未暴露卷统计时不产生数据，待其开启后自动采集。

- 修复 upstream service fallback 的 VRL 可失败条件导致 Vector `normalize` 配置加载失败的问题。此前 higress-log DaemonSet 会进入 CrashLoopBackOff，新 HTTPS 访问无法写入 Apps 统计；现先安全转换 Service 字段再执行 fallback。

- 修复个别请求 enrichment lookup 未命中导致 Apps 完全无数据的问题。即使 Pod/Service 映射暂时缺失，只要访问日志包含有效 `upstream_service`，也会回退写入 Service workload 身份；映射命中时仍使用 `w7.cc.app/title` 中文名。

- 流量工作负载 enrichment 增加 `workload_title`。按 `w7.cc.app/title`、`title`、workload 原始名称的顺序持久化展示名，使 Apps 流量排行可显示应用中文名称，并在 Pod 重建或资源删除后保留当时名称。

- 修复工作负载 Service 映射 CSV 为空的问题；现在从已生成的 Pod-to-workload CSV 导出唯一的服务别名，确保无上游 IP 的请求能使用 Service fallback 归属 Apps。

- 修复上游连接未建立时 `upstream_ip` 为 `-` 导致 Apps 无数据的问题。现在按 `upstream_service` 和命名空间回退匹配工作负载，使 404、路由拒绝等访问也能归属到对应 App。

- 修复 Higress Log Vector 配置中 enrichment table 的 CSV `encoding` 层级错误。此前 `w7panel-metrics` 升级后 Vector 报 `missing field encoding in enrichment_tables.workloads` 并导致 higress-log DaemonSet 无法启动；现将编码配置放入 file table 定义内部，恢复采集器启动。

- 流量工作负载快照增加上游 Pod 名称并随日志持久化。Apps 抽屉可按当时的 Pod 名称列出和搜索流量，即使该 Pod 后续已销毁或 IP 被复用，也不会依赖查询时的 Pod IP 反查。

- Higress Access Log 现会在入库前按上游 Pod IP 写入顶层 Kubernetes 工作负载身份，支持 Deployment、StatefulSet、DaemonSet、Job 和 CronJob。此前流量排行只能依赖 Pod/IP，Pod 重建或销毁后会产生无法稳定归属的历史数据；现在由周期性 owner 快照供 Vector 丰富日志字段，供 Apps 聚合使用。

- 修复 Higress Access Log 采集对 Docker User-Agent 中 `\\(`、`\\)` 等非法 JSON 转义的兼容处理。此前 `docker pull` 的 Blob 下载日志会在 Vector `parse_json!` 阶段失败，并因 `drop_on_error` 被丢弃，导致统计分析的流量明显偏小；现在会仅移除非法转义的反斜杠，保留合法 JSON 转义，使 Blob 下行字节能够写入 VictoriaLogs 并参与统计。
- Higress Access Log 的 Vector DaemonSet 增加 Helm revision 注解。Vector 不会自动重载 ConfigMap；此前 Helm 已更新配置但旧 Pod 仍继续使用旧规则，现每次 Helm 发布都会滚动 Pod 并加载新配置。
## 2026-11-18 监控管理前端

- 新增监控大屏和监控插件 MicroApp 菜单及前端附件构建；复用面板集群指标、制品市场与应用安装卸载能力，便于集中查看和管理独立监控插件。验证：前端构建、插件筛选测试和 Helm 模板渲染通过。
