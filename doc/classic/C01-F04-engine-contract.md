# C01-F04 — 目标接口、计量及资源所有权定向研究

日期2026-12-16；DRAFT / FINAL_TARGETED_STATIC_SUPPLEMENT / REVIEW_PENDING。父归档 bef46984cee65ce2bb735cd09651d01a542c7814；原始beta 761db1844d2ff6ea14cadc01a813966f9e857542 / 2b7add9e002b4304f24397b34cfd570115b5d74b。目标 core v0.6.1 832db16afd24ee3fa78e75c170ffcc8953446ba3、x v0.28.1 006b432a7d0472d49ec3ca77a37a133c71e8c0f3、GOST v3.3.3 3d514c57230bfa524aa89087da5580b314f1cd36；Go1.27.5保持候选。SentinelX固定Blob读取及GitHub选定范围读回，非编译器调用图，不重复F01全量三方差异、F03测试统计。以下定位相对固定版本源码。

## 接口与调用点
|补充编号|原版定位（go-gost/x/）|目标定位（x或core）|候选约束|
|---|---|---|---|
|F04-I01|chain/router.go:45 Dial无可变参数，147 Bind已有BindOption|core chain/router.go:125-127；x chain/router.go:71/207|Router实现须满足新Dial签名，原调用可省略可变参数不等于旧实现满足新接口。|
|F04-I02|handler/forward/local/handler.go:74/78/142/206；remote/handler.go:77/81/168/243|x local:155/161/171；remote:149/155/165|保留Forward/Handle及合法转发行为；目标getHop与处理组织需最小适配，完整调用图未证明。|
|F04-I03|config/parsing/service/parse.go:334-338/377|x parse.go:431-436/476；473-475所有权注释|原parseForwarder两返回值变为hop、closer、error；按资源归属接收closer，不改变原模块布局。|
|F04-I04|parse.go:186/316/360创建router及service|x parse.go:211-230/409/448-464|保留目标初始化失败清理与成功移交职责。|
|F04-I05|socket/chain.go:25/30/52/57/59/83解析、注册、注销|x registry/registry.go:90-103；chain.go:21-37|注销可调用底层Close，替换与删除须核对资源归属及失败语义。|
|F04-I06|observer/stats/stats.go:20/49-84；service/service.go:410/414|x stats.go:42/83-128；core observer/stats/stats.go:23-32|不直接用目标Get/Reset替代原版计量契约，保留新增统计项并验证。|
F04-I01-I06是研究标签，不是修改任务或PASS。现有定制X01-X28/R01-R07保留，完整调用点与编译兼容仍未证明。

## 流量计量
固定原版 parse.go:116-117默认启用统计、5秒观察周期；136-142可显式覆盖；154-162构造统计，resetTraffic参数默认true。但原版Get:60/62不自动清零（F03已证实），因此不能将原参数名解释为目标行为。目标 parse.go:143-154/170-173仅在相应metadata开启时创建统计，并从metadata取周期和resetTraffic选项。目标stats.go:95/100在自动重置模式采用读取后清零，另有新增LAN统计项69-77/106-110。区别为静态事实，不公布针对实际系统的滥用场景。

候选F04-M01：保留Classic原版统计启用/周期与用户显式配置语义，先区分未提供、明确关闭和明确开启。
F04-M02：独立区分当前采集值、待上报累计和已确认计量；不能将目标Get自动清零直接当成原版上报确认。
F04-M03：计量设计须有明确所有者，保证并发采集、确认、失败重试和结束时的计量一致；未知结果不标记为已确认。仅记录不变量，不提供可滥用的故障触发步骤。
F04-M04：保留目标其他统计类型及原版面板单位、上下行方向、配额、单/双向行为；不得用通用重置丢弃其他统计。
F04-M05：独立验证统计开关、观察周期、上报失败、重复/部分完成、关闭及并发边界；不得仅执行上游测试就宣称Classic计量兼容。
上述为适配语义候选，未批准具体算法、未实现、未执行测试。关联X05/X17/X19/X22/X23、L07、V08/V21。

## 所有权
目标 x parse.go:205-230 defer在构建失败时关闭已创建router及forwarder closer；成功后448-464将自有closers交服务；473-500/543-548区分命名hop和内联hop。目标 registry/chain.go:21-37 与 hop.go:20-37 Get返回按名称委托的包装器；具体包装器关闭职责需区分。registry/registry.go:90-103注销调用可关闭对象，错误记录但不阻止删除；service/service.go:398-425聚合关闭错误，二者返回语义不同。F02 observer wrapper会委托底层Close，F03单对象测试不能证明共享情形。
|候选|所有权责任|
|---|---|
|F04-O01|内联hop与服务自有router随服务终止；命名hop由注册表负责。|
|F04-O02|构造失败时回收已取得且确实拥有的对象；成功时明确移交。|
|F04-O03|服务更新/删除、注册表注销分别核对关闭责任，不假定重复关闭无害。|
|F04-O04|共享observer、chain、hop必须保持其他服务所需资源，验证引用归属与重载。|
|F04-O05|关闭错误与业务结果保持可区分；保留错误处理、回滚和恢复验证。|
仍为候选约束，非已实现保证。L01-L08、S01-S06不变，K04/K05 PARTIAL，K06 DESIGN_ONLY，V01-V22全部NOT_RUN。381个声明及13个断言历史原样保留，不重新计数或运行。
