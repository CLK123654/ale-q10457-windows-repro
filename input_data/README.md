# 画像服务规则灰度发布

release/release_plan.json提供变更窗口、两个轨道、分片上限、稳定轨道HPA和回滚观察条件。

catalog/rule_catalog.csv按业务确认顺序记录规则目录、源字节、启用状态和维护团队。停用规则用于审查范围，不进入工作负载挂载。

observability/probe_slo.json定义三类探针的最大触发时间与计算口径。values/profile-prod.json保存镜像仓库、服务端口和探针参数。

starter/chart/profile-service是待完成Chart。完成deployment.yaml和configmap-shards.yaml后，在input_data执行npm run process。入口读取全部业务输入，生成分片values，再调用Helm严格lint与离线template。输出写入同级output。
