# C01-F03 — 跨端与持久化静态补证

日期2026-12-16；DRAFT / LIMITED_STATIC_SUPPLEMENT / REVIEW_PENDING。原始beta 761db1844d2ff6ea14cadc01a813966f9e857542 / 2b7add9e002b4304f24397b34cfd570115b5d74b；父归档 351a51f87d0209e8e589a0309d949174e3f638a6。仅补证K01-K04/A01，沿用F01/F02证据。SentinelX读取固定树及Blob，提取调用、字段及映射；不构建、不执行SQL、不读取生产数据。

## K01 前端调用到业务实现
读取 vite-frontend/src/pages 下11个TSX页面，提取直接await业务调用，再定向读取主要表单提交和后端方法。非所有动态调用均被提取。以下路径行号为固定原版、splitlines计数。
|页面|前端锚点|后端对应锚点与静态语义|
|---|---|---|
|forward.tsx|521-551表单规范化、创建更新；483删除；588-590恢复暂停；630诊断；968创建；1083排序|ForwardServiceImpl:150/172创建校验隧道及端口，224/246/256更新沿用现有隧道并更新目标、端口；592/647状态变更；原版前端更新含tunnelId，后端读取已存在转发的隧道，不能据此扩大更新契约。|
|tunnel.tsx|355-379过滤占位节点、构造提交对象、创建更新；257删除；404诊断|TunnelServiceImpl:59/66/78/91校验和入口/链/出口列表；328-329更新流量模式与倍率；保持原创建/更新边界。|
|node.tsx|113列表；424-440名称/地址/端口校验；458-471编辑预填监听、网卡等；490删除；513安装|F02 NodeDto/NodeUpdateDto及NodeServiceImpl证据保持。前端预填不等于数据库默认值，不能统一覆盖历史配置。|
|limit.tsx|165删除；189-192更新或去除id创建|SpeedLimitServiceImpl:76/82/111/134规则创建、失败清理、更新、删除；保持速度单位与节点状态。|
|user.tsx|185/206/217/229列表；287删除；310-318用户提交；357-364授权；402-408授权更新；436移除；463/494流量重置|UserDto/UserUpdateDto/UserTunnelDto/UserTunnelUpdateDto；时间转换使用getTime的毫秒值，保留配额、状态、可选限速关联。|
|dashboard.tsx|181 getUserPackageInfo|F02 UserPackageDto及Mapper聚合；保留配额和计量单位。|
|config.tsx|153/208/225配置读取更新|F02配置API与公共响应契约。|
|change-password.tsx / index.tsx / profile.tsx / settings.tsx|已读取，所用直接await正则未产生匹配|不能解释为无API使用或完整证明；延续F02证据。|
A01延续KEEP_UNCHANGED / DEFER_RUNTIME_CONFIRMATION，既不删除未见直接调用的封装，也不新增路由。移动端WebView、动态调用、全字段序列化、错误码和真实交互仍需验证。K01仍PARTIAL。

## K02 业务消息调用补证
F02的7个直接字面调用匹配结果不重复计数。本轮进一步定位动态方法参数的业务调用链：GostUtil.java:140/181服务新增更新、198/204暂停恢复；ForwardServiceImpl:189/273创建更新、592/647状态切换、726诊断；TunnelServiceImpl:145/149/173/189链创建、159/183/199失败清理、364/367删除、624诊断；SpeedLimitServiceImpl:76/82/111/134限速生命周期；FlowController:318限额暂停。保护原有业务动作、失败反馈与回滚语义，不改变消息接口；不发布敏感消息构造细节。动态调用链获得定向证据但非全部payload/响应、会话和版本互操作证明。K02仍PARTIAL。

## K03 92列与实体字段名对照
读取10个实体与BaseEntity，提取private字段（包括基类字段），驼峰转下划线，和原始schema列名集合比较。只证明字段名称，不证明ORM注解、类型、默认、约束或SQL执行语义。
|表|DDL列|实体字段（含继承）|差异|
|---|---:|---:|---|
|forward|13|13|无|
|forward_port|4|4|无|
|node|15|15|无|
|speed_limit|8|8|无|
|statistics_flow|6|6|无|
|tunnel|10|9|DDL protocol无同名实体字段|
|chain_tunnel|8|8|无|
|user|13|13|无|
|user_tunnel|11|11|无|
|vite_config|4|4|无|
总计92列、91匹配字段、1原始Schema额外列、无实体独有字段。F03-D01：保持原tunnel.protocol及默认，不凭静态差异删列或改实体；链节点协议为单独字段，需结合业务和真实库证明，不能混同。F03-D02：ChainTunnel.chainType为Integer而DDL chain_type为VARCHAR，需保留原转换行为并验证实际映射；UserTunnel.speedId:46-47显式更新策略需保留可空关联；UserTunnelWithDetailDto的flow类型与实体/套餐DTO宽度不同，须验证边界值。候选差异不认定为缺陷、不修改schema。
Mapper定向语义：ForwardMapper.xml:6-29/32-59 forward到tunnel左连接与结果DTO、排序；UserMapper.xml:6-27授权/隧道/限速左连接，30-44用户转发、49起管理员聚合；UserTunnelMapper.xml:6-31授权详情及左连接。保留关联、空值、排序、用户范围、结果字段。无运行验证、无真实旧库，K03仍PARTIAL。

## K04 业务/持久化关联
编辑转发端口的分配输入（ForwardServiceImpl:256）、状态切换（592/647）及隧道变更范围需要与节点配置和服务状态保持一致。旧端口回收、数据库写入与节点结果、批量部分失败及恢复都是联合验收而非静态PASS。保持F02原版启停/持久化证据和L01-L08；K04仍PARTIAL，V01-V22 NOT_RUN。
