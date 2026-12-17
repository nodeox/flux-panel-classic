# C01-F02 — API、节点、SQLite 定向契约收敛

日期 2026-12-16；状态 DRAFT / REVIEW_PENDING。原始 beta 761db1844d2ff6ea14cadc01a813966f9e857542 / 2b7add9e002b4304f24397b34cfd570115b5d74b；F01 父归档 f07b5feec288d3fb2dfa65cf8b1ea1866f16805b。本轮只补证 K01-K04/A01，不重复X01-X28三方Blob。证据由SentinelX gh API和GitHub固定SHA读取取得；所有行号相对原始beta，采用splitlines。无运行证据。

## K01 DTO与移动端
递归树定位 common/dto 下31个Java文件并进行字段/校验锚点提取；不记录凭证值。以下为分族静态锚点，不是完整序列化契约证明。
|族|固定路径 common/dto/（行）|必须保护的契约|
|---|---|---|
|转发|ForwardDto:14-25；ForwardUpdateDto:14-28；ForwardWithTunnelDto:19-89；ForwardPortDto:8-9|名称、隧道关联、远程地址、策略、可选入口端口；更新ID及用户归属；列表端口/流量/状态|
|节点|NodeDto:13-26；NodeUpdateDto:11-30|名称、服务器地址、端口范围、网卡、TCP/UDP监听、更新协议策略|
|隧道|TunnelDto:15-35；TunnelUpdateDto:19-32；TunnelDetailDto:16-41；ChainNodesItems:11-13|入口/链/出口的列表形态、类型、流量倍率及模式；保持创建和更新差异|
|限速|SpeedLimitDto:11-22；SpeedLimitUpdateDto:11-19|规则、速度大于0、隧道关联|
|用户授权|UserDto:12-32；UserUpdateDto:12-34；UserTunnelDto:10-39；UserTunnelUpdateDto:10-39；UserTunnelQueryDto:10-11|配额非负、到期与重置、状态、限速关联；保留可选字段|
|用户套餐|UserPackageDto:17-89；UserTunnelWithDetailDto:19-86|用户/授权/转发/统计聚合；配额GB与用量字节保持，核对整数宽度与时间单位|
|登录及验证码|LoginDto:11-17；CaptchaVerifyDto:14-16；ChangePasswordDto:10-19|现有校验与响应边界，不公开敏感值|
|流量/配置/诊断|FlowDto:9-15；GostConfigDto:11-15；GostDto:7-11；SystemInfoDto:16-52；DiagnosisResult:7-20|现有字段及数据类型、节点状态、诊断结果|
其他DTO按原文件保留，详细字段序列化、所有校验注解及响应对应关系仍需逐端验收。

公共响应 R.java:9-12 默认code=0、msg、data；16-42成功/错误构造；vite-frontend/src/api/network.ts:40-42相同三字段，88/125读取response.data，99/136将网络错误转换为业务响应。保持HTTP与业务错误区别，不能仅凭HTTP成功判定业务成功。

Android MainActivity.kt:18-34 WebView初始化，63-130 JS bridge及地址配置，137-139本地index.html；iOS ContentView.swift:5-55 WKWebView与本地页面加载，193-202 JS回调，213使用index；network.ts:14,20-32使用WebView面板地址或原Web API路径。移动端为原前端容器，非独立重写API客户端。原生桥、打包页面、地址选择、实际App回归仍NOT_RUN。

## A01
沿用F01的41/43字面路由匹配以及前端全部TS/TSX检索。两处未匹配封装只见定义，无直接调用证据；本轮移动端入口确认WebView形态，未发现独立客户端必须使用这两处封装的证据。处置建议 KEEP_UNCHANGED / DEFER_RUNTIME_CONFIRMATION，不新增、不删除接口。仅静态限定收敛，不宣称路由运行不存在。

## K02 节点消息兼容
原版 GostUtil.java 7个可直接提取的字面命令调用与Go reporter分派均匹配；动态传入命令、所有payload字段、请求关联、状态码与超时仍待全量端到端映射。WebSocketServer.java:214建立连接、313关闭、439发送调用；go-gost/x/socket/websocket_reporter.go 的生命周期与消息分派保留；FlowDto、GostDto、GostConfigDto、SystemInfoDto与X20/X23/X28共同构成兼容面。维持原版本与节点配置格式；禁止把未知执行结果等同失败或成功。兼容安全测试只在受控环境执行，不提供攻击步骤。V05/V08/V15/V22 NOT_RUN。

## K03 SQLite列与约束
schema.sql固定Blob 318af772407a4f35d501566cda439cc5cb7baaba。10表92列；以下列数和约束按DDL文本计数，主键隐含非空、自动索引不计入显式NOT NULL或CREATE INDEX。
|表（起始行）|列数|显式NOT NULL|DEFAULT|主键|UNIQUE|主要列族|
|---|---:|---:|---:|---:|---:|---|
|forward (4)|13|12|4|1|0|用户、隧道、目标、策略、流量、时间、状态、排序|
|forward_port (20)|4|3|0|1|0|转发、节点、端口关联|
|node (27)|15|11|5|1|0|节点身份、地址、端口、网卡、版本、策略、监听、状态|
|speed_limit (45)|8|6|0|1|0|规则、速度、隧道、时间、状态|
|statistics_flow (56)|6|5|0|1|0|用户、用量、总量、时间|
|tunnel (65)|10|8|2|1|0|名称、倍率、类型、协议、计量模式、入口|
|chain_tunnel (78)|8|3|0|1|0|隧道、链类型、节点、端口、策略、排序、协议|
|user (90)|13|11|2|1|0|身份、角色、配额、时间、状态|
|user_tunnel (106)|11|9|2|1|0|用户、隧道、限速、配额、计量及时间|
|vite_config (120)|4|3|0|1|1|名称、值、时间|
每表id INTEGER PRIMARY KEY AUTOINCREMENT；vite_config.name显式UNIQUE；未见显式FOREIGN KEY/REFERENCES/CHECK/CREATE INDEX。不得据此改变应用侧约束或认为孤立关联一定有效。关键默认包括forward策略/计量/排序、node协议策略与监听、tunnel倍率/协议、user/user_tunnel计量。SQL全文保持原Blob，不引入迁移。
8个Mapper XML均读取：ForwardMapper 6/32两条查询、UserMapper 6/30/49三条查询、UserTunnelMapper 6一条查询，共6显式select；其他5个无显式CRUD SQL（不代表无MyBatis-Plus生成SQL）。映射关联、实体类型与完整真实数据库样本尚未验证。保持现有92列、约束、默认、查询结果，不增加DB schema变更。
application.yml:13-17 初始化always且continue-on-error false；SQLiteConfig.java:36-41 WAL、54周期300000ms、59周期checkpoint、69 PreDestroy、76退出checkpoint。现有库和WAL一致性必须由真实升级/恢复验证，不能靠DDL推断；未访问用户库，未执行SQL。

## K04 原版生命周期补证
program.go:50 Start、77-85配置上报启动、177-196 Stop取消并关闭服务/API/metrics/profiling、222 reloadConfig。X25 saveConfig:9-17 文件写入/关闭；X22全局累计单例与Stop:183-188；X23周期上报取消:228；X28 reporter Start/Stop及ctx退出路径。候选约束：启动失败不遗留资源、配置写入结果可判定、暂停/恢复/重启状态一致、关闭与上报收尾明确，原子持久化与异常恢复设计需后续验证；不认定现有实现已经满足这些候选。panel_install.sh:184/221安装/升级、install.sh:157/248节点安装/升级入口保持。V05-V08,V14,V17-V19,V21 NOT_RUN。
