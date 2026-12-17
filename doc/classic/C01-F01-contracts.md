# C01-F01 — 原版业务与部署兼容契约

状态 DRAFT；2026-12-16；固定 beta 761db1844d2ff6ea14cadc01a813966f9e857542。仅静态证据，未编译、未启动服务。所有定位相对固定源码；不得据此主张运行兼容性。

## API 路由与前端
读取全部 controller Java 文件，提取字面量路由注解；vite-frontend/src/api/index.ts 提取 Network.post/get/put/delete 字面量。network.ts:31-32 默认 /api/v1/，14-15支持配置地址。提取结果：43条前端字面调用，48条后端方法级注解（包含非前端使用的路由）；41/43 同方法同路径匹配。仅字面匹配，不代表权限、DTO、响应、代理或动态调用等价。
|族|前端位置|契约锚点|
|---|---|---|
|用户|index.ts:20-24,76,79|UserController:23-76 用户管理、套餐、密码；登录单独保持|
|节点|27-34|NodeController:24-59 新建、列表、更新、删除、安装|
|隧道|38-50|TunnelController:30-134 CRUD、授权、诊断|
|转发|53-67|ForwardController:25-95 CRUD、强制删除、暂停/恢复、诊断、排序|
|限速|70-73|SpeedLimitController:25-66 CRUD、隧道|
|配置|82-85|ViteConfigController:21-62 配置读取、更新|
|验证码|89,91|CaptchaController:32-64 检查及验证|
A01 两处未匹配字面路由：index.ts:32-34 checkNodeStatus、40 getTunnelById。对 vite-frontend/src 全部 TS/TSX 进行标识符检索，仅在定义位置找到，未见直接使用；可能是遗留封装，不认定为用户可见故障。需继续核对动态调用、移动端和运行路由，候选保留/清理须单独批准。不得以此为理由新增 API 或改变前端。
原前端页面及 Android/iOS 保持原样；移动端尚未逐接口追踪。API DTO 字段、状态码及授权/错误语义仍需详细映射，不更换框架。

## 面板业务与节点
- ForwardServiceImpl:147 create,212 update,281 delete,335/340 pause/resume,538-539排序事务，528-532诊断；V06/V07/V10/V13。
- NodeServiceImpl:46 create,70 update,105 delete,126安装入口历史锚点；V05/V18。
- TunnelServiceImpl:55 create,322 update,350 delete,546-550诊断；UserTunnelServiceImpl:78授权更新；V11/V15。
- GostUtil:17-41限速增改删、44起链配置，连接 X24/X26/X27 的命令路径。原有成功/失败及重复请求语义需要端到端验证，不改变面板与节点结构。
- WebSocketConfig:29节点/面板消息入口；WebSocketInterceptor:51-64会话属性，WebSocketServer:68消息处理、216起建立连接、298/315后续生命周期、280-282状态事件。对应 X28:106-490。保留节点、用户、会话及命令响应的既有边界；安全细节不公开。
- FlowController:107配置、130健康检查、143-164流量接收、222-239流量计算、256及282/314限额暂停路径；对应 X17/X19/X22/X23/X27。统计读写、累计确认及超限暂停必须联合验证，不能只测单个模块。跨请求重复/丢失及计数边界仍NOT_RUN。

## SQLite
schema.sql Blob 318af772407a4f35d501566cda439cc5cb7baaba；126行，10张 CREATE TABLE IF NOT EXISTS，未找到显式 CREATE INDEX（不等于不存在主键/唯一约束生成索引）。
|表|定义起始行|保护范围|
|---|---:|---|
|forward|4|转发记录|
|forward_port|20|端口关联|
|node|27|节点|
|speed_limit|45|限速|
|statistics_flow|56|流量统计|
|tunnel|65|隧道|
|chain_tunnel|78|链节点|
|user|90|用户|
|user_tunnel|106|用户授权|
|vite_config|120|面板配置|
data.sql Blob 7d738556d4132d196f4ee0d6a8fbaa64288c5bff；application.yml Blob 4f5af551c31d86c530787bf159fc314239e594ae，13-17 SQL初始化always且continue-on-error false。SQLiteConfig.java:36-41 WAL、同步/缓存/超时/checkpoint；59/76 周期与退出checkpoint。必须保护已有库与卷、初始化重复运行、WAL恢复、备份还原和异常关机；不能仅依据建表语句推定旧库可平滑升级。未实际读取用户数据库、未执行SQL或数据迁移。原C01部署契约保持：SQLite与原数据目录、Compose v4/v6、原安装操作；只在将来批准发行时调整资产归属。V14/V17/V18/V19均NOT_RUN。

## 未闭合契约
K01 全量 DTO/响应与移动端映射；K02 节点命令、状态码及版本互操作的完整双端对照；K03 SQL列/约束/Mapper、历史库版本与备份语义；K04 启动停止与持久化、异常恢复；K05 完整目标core接口及构建；K06 安全回归与公开研究披露边界。均 OPEN，不冻结。
