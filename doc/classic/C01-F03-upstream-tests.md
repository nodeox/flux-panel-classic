# C01-F03 — 上游测试声明、选定断言与生命周期补证

日期2026-12-16；DRAFT / REVIEW_PENDING。目标x v0.28.1固定commit 006b432a7d0472d49ec3ca77a37a133c71e8c0f3；core v0.6.1、GOST v3.3.3与Go1.27.5候选不变。原始beta 761db1844d2ff6ea14cadc01a813966f9e857542。只读取F02已经定位的24个测试文件，提取测试声明并定向读取13个测试的断言范围；不运行任何测试。计数采用行首func Test名称正则，不含辅助函数、子测试、基准或覆盖率。

|目录及文件|Test声明数|
|---|---:|
|chain/chain_test.go|115|
|chain/node_test.go|6|
|chain/route_test.go|13|
|handler/forward/local/forward_test.go|7|
|handler/forward/local/handler_test.go|12|
|handler/forward/local/helpers_test.go|0|
|handler/forward/local/metadata_test.go|4|
|handler/forward/local/sniffing_test.go|7|
|handler/forward/local/util_test.go|10|
|handler/forward/remote/forward_test.go|9|
|handler/forward/remote/handler_test.go|12|
|handler/forward/remote/helpers_test.go|0|
|handler/forward/remote/metadata_test.go|4|
|handler/forward/remote/sniffing_test.go|7|
|handler/forward/remote/util_test.go|11|
|observer/plugin/grpc_test.go|12|
|observer/plugin/http_test.go|11|
|observer/stats/stats_test.go|10|
|observer/stats/wrapper/conn_test.go|28|
|observer/stats/wrapper/io_test.go|4|
|observer/stats/wrapper/listener_test.go|3|
|registry/registry_test.go|58|
|service/service_test.go|28|
|service/status_test.go|10|
合计24文件、381 Test声明。两helper文件不含Test声明。测试存在不代表通过、也不代表Classic定制覆盖。

## 选定断言证据（13项）
|文件|测试及范围|静态观察|
|---|---|---|
|observer/stats/stats_test.go|TestStats_Get_ResetTraffic:98-131|自动清零模式下首次Get读出累计值，第二次为0；上下行均检查。|
|同上|TestStats_Reset:132-164|Reset清除各计数和updated标记。|
|registry/registry_test.go|TestRegistry_UnregisterCloses:149-164|注销调用底层Closer。|
|同上|TestObserverRegistry_WrapperClose:770-783|包装器关闭委托底层observer。|
|service/service_test.go|TestServeReturnsOnListenerClose:301-318|监听关闭后Serve退出及Closed状态。|
|同上|TestCloseClosesListener:584-595|关闭监听。|
|同上|TestCloseClosesHandler:596-608|关闭handler。|
|同上|TestCloseClosesObserver:609-621|关闭observer。|
|同上|TestCloseJoinsErrors:622-654|至少断言关闭错误非空且包含handler错误；其余断言未完整提取。|
|同上|TestCloseClosesClosers:655-669|关闭注册的closers。|
|同上|TestServeDoesNotLogAClosedListenerAsAnError:748-774|正常关闭错误分类与日志级别。|
|同上|TestServeRetriesAClosedPipeQuietly:775-799|有限重试退出及日志级别。|
|chain/node_test.go|TestNodeProbeClose:98-147|关闭后探测标记不继续变化。|
上述仅选定断言摘录，不宣称全部381测试已逐行审核。目标版本的服务/注册表单对象关闭测试不能替代Classic共享资源多服务场景测试。

## F03-L01 流量统计契约差异（关联X17/X19/X22/L07）
原版observer/stats/stats.go:49-72的Get不自动清零，ResetTraffic为独立方法；service/service.go:410/414把统计交给全局累计并更新剩余计数。目标TestStats_Get_ResetTraffic要求启用自动重置时Get后清零。此为确定的静态语义差异，而非运行故障证据。后续应保护Classic的计量与确认契约，同时保留目标需要的其他统计行为；不直接以目标自动清零替换原版统计，不取消上报失败及并发计量验证。V08/V21 NOT_RUN。

## F03-L02 关闭与所有权（关联L01-L06）
F02已证实内联hop与命名hop所有权区别；本轮上游测试支持单对象关闭、注销释放、监听退出、错误传播、探测停止等基础意图。共享observer的引用范围、双服务独立停止、重载旧代次、部分初始化失败、重复Close及回滚均不能从单对象测试断言推出。后续候选验收须独立验证，仍不改变原服务结构。
K05 PARTIAL：本轮补齐测试入口与关键断言证据，但全部调用点、资源所有权在Classic组合中是否成立及编译兼容仍未证明。
K06 DESIGN_ONLY：保持S01-S06防御性设计、公开最小披露，不执行扫描、利用或攻击测试。V01-V22全NOT_RUN。
