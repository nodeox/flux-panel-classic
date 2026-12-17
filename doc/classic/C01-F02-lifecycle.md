# C01-F02 — 目标 core/x 接口与资源生命周期（K05/K06）

日期2026-12-16；DRAFT / REVIEW_PENDING。目标core v0.6.1 commit 832db16afd24ee3fa78e75c170ffcc8953446ba3；x v0.28.1 commit 006b432a7d0472d49ec3ca77a37a133c71e8c0f3；GOST v3.3.3 commit 3d514c57230bfa524aa89087da5580b314f1cd36；Go1.27.5保持候选。原版 761db1844d2ff6ea14cadc01a813966f9e857542。不重复F01三方比对。

## 目标core接口 12文件
|路径|定位|升级时保持的契约|
|---|---|---|
|chain/router.go|120-128|Dial带可变DialOption，Bind带BindOption；返回连接/监听|
|chain/route.go|14-22|Dial/Bind/Nodes|
|chain/chain.go|28-32|Route可无可用路由|
|chain/transport.go|66-81|Dial、Handshake、Connect、Bind、Multiplex、Options、Copy|
|service/service.go|13-21|Serve阻塞，Addr，Close负责释放|
|handler/handler.go|17-23,29-31|Init/Handle/Forward，连接生命周期|
|listener/listener.go|21-30|Init/Accept/Addr/Close|
|observer/observer.go|17-20,34-36|Observe、Event.Type|
|observer/stats/stats.go|23-32|Add/Get/IsUpdated/Reset，接口未含本地ResetTraffic|
|registry/registry.go|10-23|Register/Unregister/IsRegistered/Get/GetAll|
|hop/hop.go|120-130|Select可无结果，NodeList|
|limiter/traffic/limiter.go|13-31|Wait可部分授予，Limit/Set；In/Out|
这些是目标声明静态提取，不代表全部旧调用点已经适配。X04/X05/X09/X10/X17/X18/X19/X24/X26/X27须交叉映射。

## 资源所有权（目标x）
直接读取目标文件：
- config/parsing/service/parse.go:448-464 把listener router、handler router与可选forwarder closer交给服务；473-500注释与实现区分自有内联/组hop与注册表命名hop；543-548内联hop返回其closer。命名hop由注册表管理，服务不能额外承担其所有权。
- chain/router.go:56-64 Close向可关闭chain传播；71 Dial采用新参数，207 Bind。
- service/service.go:129-132 ClosersOption；398-425 Close依次处理可关闭handler、observer、自有closers、listener，聚合错误；不能忽略关闭结果。是否在共享引用情形下重复关闭尚未证明。
- registry/observer.go:47-55 wrapper Close可委托底层observer；需要确认共享observer生命周期，不能仅凭wrapper存在假定每服务独占。
- observer/stats/stats.go:83 Get、115 Reset；保留X17/X19/X22原版累计语义，不能直接用目标Reset代替确认扣减。
- 本地/远程forward handler目标Init分别121/115；F01确认getHop接口变化。目标路由、hop与新旧关闭职责需统一。
候选L01 自有资源仅由所有者释放；L02 共享资源不因单服务停止而提前关闭；L03 构建/初始化失败逆向收尾；L04 重复Close与错误聚合；L05 reload旧代次退出、连接与后台任务回收；L06 暂停恢复及批量回滚；L07 流量报告与计数生命周期；L08 部分限速授予/取消语义。全部为待验证约束，不是已实现事实。

## 目标测试入口
树中找到相关测试路径（chain 3；forward/local 6；forward/remote 6；observer 6；registry 1；service 2，合计24），精确清单如下，共24个：chain/{chain,node,route}_test.go；handler/forward/local/{forward,handler,helpers,metadata,sniffing,util}_test.go；handler/forward/remote/{forward,handler,helpers,metadata,sniffing,util}_test.go；observer/plugin/{grpc,http}_test.go；observer/stats/stats_test.go；observer/stats/wrapper/{conn,io,listener}_test.go；registry/registry_test.go；service/{service,status}_test.go。仅路径定位，未执行、未审查测试断言，不当作覆盖证明。
## K06 防御性安全回归
以既有身份/授权、消息保护、依赖来源、配置权限、日志最小披露、资源限制、错误处理与恢复为边界；不得公开可被用于滥用实际服务的验证步骤、凭据或敏感配置。候选S01认证授权一致；S02节点消息兼容及拒绝无效输入；S03密钥与配置保护；S04依赖来源与校验；S05资源有界与异常退出；S06安装资产归属和完整性。仅设计验收范围，未进行安全扫描、利用或攻击测试，V22 NOT_RUN。发现需要安全修复时单独授权、私密处理并采用最小修复，公开研究保持概括。K05/K06为静态收敛候选，编译/资源回归与安全审查仍开放。
