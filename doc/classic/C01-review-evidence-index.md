# C01 — 综合证据索引及历史编号追踪

日期2026-12-16；DRAFT / REVIEW_PENDING。所有EV条目以父归档 fca07d74f5827db77195746cabea36466c475455 为固定版本；不使用浮动main判断历史内容。链接根：https://github.com/nodeox/flux-panel-classic/tree/fca07d74f5827db77195746cabea36466c475455 。SentinelX对15个研究/治理文档远端读取字节、验证Git Blob SHA-1、计算SHA-256；本索引是父版本快照，EV01治理文件在本轮有意更新，其他14文档须不变。仅索引已有资料，不重新进行源码研究。

|证据ID|父归档路径|Git Blob SHA-1|SHA-256|
|---|---|---|---|
|EV01|PROJECT_CONTEXT.md|b5b48558a1f2f0a834460729bbc0ace3a6faed42|470162d7cbc04da7e8ec057fdbf03347a380a0c4cec4ce2cf9250888be2c2944|
|EV02|doc/classic/C01-source-study.md|d4b477b2eb3b370bd84e53512e67ceebbc54c538|acaad2fb8a30e1aeeae154a590077282f4fd354eb27b61c9c920462147ccbafc|
|EV03|doc/classic/C01-upgrade-validation.md|635ee59edd030619f32027ceb09c732e6558085e|8d25c48d987a7314f99a299d2f822a42abc8afd3f23618540bde68f496014729|
|EV04|doc/classic/C01-F01-contracts.md|4ff04e12859d34c64faba2d0a78a7d41fe9d6fb7|49da92b5b4ec958af4494b23a773c51a9553ed794889173ab27bf5a4db064620|
|EV05|doc/classic/C01-F01-gost-delta.md|f5310fe7c9a87628bedf82f3bf7f6d46c3b15841|2d9148d0d4c561e9746a22206ca0e8ec3e1351a04acf50c4855ac4726397c7d8|
|EV06|doc/classic/C01-F01-history-gates.md|8307371e901d92f51a18428e2dfc299162d66fc0|b578ea4182a778d0342a73052460091549a010fff5368751053f66a6b8f32c3f|
|EV07|doc/classic/C01-F02-contract-closure.md|80162a3d90f6124daaae5b68c8f1192ba6664b9d|0ebbe4c00d59da2d4f96bffdbb53c96eefaff195e417f21adeda3ee56b8a40ef|
|EV08|doc/classic/C01-F02-lifecycle.md|c8a6eb1809ffe8af5a1f0a34106be5a82412535a|aab4eed7d19c24e170e87b85d51b9f47f82017fa42aaa8baf35e9032b22091a5|
|EV09|doc/classic/C01-F02-exit-review.md|576fa56ff195dbffad322674de220dc50d8234ba|e4ddd0536852602740c38ae2d2c97ab8b9f3c3465220729cd1a9e5174c7138df|
|EV10|doc/classic/C01-F03-cross-layer.md|89138e4475be67fc6e5d45ed1f1df1b030cc2c1e|6a9dba2fafd19a793ecf1a23de80d43bfabafdb5f5c7525387e5b270d3221282|
|EV11|doc/classic/C01-F03-open-items.md|af25b637629c00a99e5a3c8b5a1cd0a0fe5554bd|ab18d07ca590a195f796fc9fe98bf345fa3ae4960ff2a78fde63bddc788d7ebf|
|EV12|doc/classic/C01-F03-upstream-tests.md|044713e2305de453754044ee2aaefcbed462840b|dd626a8ed84ac876d06921d3d80f95f5fd3e2f8295623a224067a3f0ad34b163|
|EV13|doc/classic/C01-F04-trace-review.md|76d0c35978bb2144be13f691177f94e474136078|27b5a3ace6ffc6db366b14ae35086e9c425bc738efba6d46b66b5add20099484|
|EV14|doc/classic/C01-F04-engine-contract.md|409a1d0988634b691a566e33dd05c0de1b372266|85f201c88c5891d91576dae9a1c180acaaf9c02b5388074b03d786cd3b832750|
|EV15|doc/classic/C01-F04-type-contract.md|a5f7fd46e7cfdbf7a7a8c1c6f42d74c270b28b92|2238d84a9f85dff9106ad4b16de413d25b06fb464521dd27d7c5717cb704c1b2|

## 原始编号导航
X01-X28独立编号（以下路径和原关联门禁来自EV05，具体研究以原文为准）：
|ID|相对go-gost/x路径|原门禁|证据|
|---|---|---|---|
|X01|api/api.go|V04,V06,V07,V15|EV05；EV14（适用时）|
|X02|api/config_service.go|V04,V06,V07|EV05；EV14（适用时）|
|X03|api/middleware.go|V15,V22|EV05；EV14（适用时）|
|X04|chain/router.go|V11,V12,V21|EV05；EV14（适用时）|
|X05|config/parsing/service/parse.go|V04,V08,V11|EV05；EV14（适用时）|
|X06|config/parsing/tls.go|V04,V22|EV05；EV14（适用时）|
|X07|go.mod|V02,V04,V05|EV05；EV14（适用时）|
|X08|go.sum|V02|EV05；EV14（适用时）|
|X09|handler/forward/local/handler.go|V08,V11,V21|EV05；EV14（适用时）|
|X10|handler/forward/remote/handler.go|V11,V21|EV05；EV14（适用时）|
|X11|internal/util/tls/tls.go|V04,V22|EV05；EV14（适用时）|
|X12|internal/util/tun/config.go|V04,V11|EV05；EV14（适用时）|
|X13|listener/tls/listener.go|V11,V21,V22|EV05；EV14（适用时）|
|X14|listener/tun/metadata.go|V11,V12|EV05；EV14（适用时）|
|X15|listener/tun/tun_linux.go|V03,V11|EV05；EV14（适用时）|
|X16|listener/tun/tun_windows.go|V04,V11|EV05；EV14（适用时）|
|X17|observer/stats/stats.go|V08,V21|EV05；EV14（适用时）|
|X18|registry/observer.go|V04,V21|EV05；EV14（适用时）|
|X19|service/service.go|V06,V07,V08,V21|EV05；EV14（适用时）|
|X20|internal/util/crypto/aes.go|V05,V15,V22|EV05；EV14（适用时）|
|X21|internal/util/port/port.go|V06,V10,V22|EV05；EV14（适用时）|
|X22|service/global_traffic_manager.go|V08,V21|EV05；EV14（适用时）|
|X23|service/traffic_reporter.go|V05,V08,V15|EV05；EV14（适用时）|
|X24|socket/chain.go|V06,V11|EV05；EV14（适用时）|
|X25|socket/config.go|V06,V19|EV05；EV14（适用时）|
|X26|socket/limiter.go|V05,V09|EV05；EV14（适用时）|
|X27|socket/service.go|V06,V07,V10|EV05；EV14（适用时）|
|X28|socket/websocket_reporter.go|V05,V13,V15,V22|EV05；EV14（适用时）|

|根模块ID|原文件|证据|
|---|---|---|
|R01|config.go (43行)|EV05；EV02|
|R02|main.go (133行)|EV05；EV02|
|R03|program.go (285行)|EV05；EV02|
|R04|register.go (109行)|EV05；EV02|
|R05|version.go (5行)|EV05；EV02|
|R06|go.mod (150行)|EV05；EV02|
|R07|go.sum (471行)|EV05；EV02|

|既有编号|证据|状态|
|---|---|---|
|K01|EV04,EV07,EV10,EV15|PARTIAL|
|K02|EV04,EV07,EV10|PARTIAL|
|K03|EV04,EV07,EV10,EV15|PARTIAL|
|K04|EV07,EV08,EV10,EV14|PARTIAL|
|K05|EV05,EV08,EV12,EV14|PARTIAL|
|K06|EV08,EV14|DESIGN_ONLY|
|A01|EV04,EV07,EV10|STATIC_LIMITED|
|L01-L08|EV08,EV12,EV14|候选，未运行|
|S01-S06|EV08|DESIGN_ONLY|
|F03-D01/D02|EV10,EV15|静态差异，实际ORM待验|
|F03-L01/L02|EV12,EV14|静态差异/生命周期候选|
|B01-B05、E01-E02|EV03,EV06,EV09,EV11,EV13|缺陷候选/文档需求/新功能排除|
|V01-V22|EV03及综合风险矩阵|全部NOT_RUN|

## F04的23项逐项追踪
|历史ID|统一约束|关联验收|证据|
|---|---|---|---|
|F04-I01|U03|V04,V11|EV14|
|F04-I02|U03,U07|V04,V11,V21|EV14|
|F04-I03|U03,U05|V04,V06,V21|EV14|
|F04-I04|U05|V06,V21|EV14|
|F04-I05|U05,U06|V05,V06,V21|EV14|
|F04-I06|U04|V08,V21|EV14|
|F04-M01|U04|V08|EV14|
|F04-M02|U04|V08|EV14|
|F04-M03|U04|V08,V21|EV14|
|F04-M04|U04,U09|V07,V08,V15|EV14|
|F04-M05|U04|V08,V21|EV14|
|F04-O01|U05|V06,V21|EV14|
|F04-O02|U05|V06,V21|EV14|
|F04-O03|U05|V06,V07,V21|EV14|
|F04-O04|U05|V05,V06,V21|EV14|
|F04-O05|U05|V06,V19,V21|EV14|
|F04-T01|U08,U09|V14,V15|EV15|
|F04-T02|U08,U09|V09,V14,V15|EV15|
|F04-T03|U09|V11,V14|EV15|
|F04-T04|U08,U09|V12,V14,V15|EV15|
|F04-T05|U09|V14,V15|EV15|
|F04-T06|U04,U08,U09|V08,V14,V15|EV15|
|F04-T07|U05,U09|V14,V19|EV15|
上述是建议追踪，不新设运行门禁。原文的F04-I/M/O/T条件保持。

## 历史缺陷及测试索引
|ID|原来源|当前分类|证据|
|---|---|---|---|
|B01|#53|待复现，版本不明|EV06,EV13|
|B02|#49|待复现，版本不明|EV06,EV13|
|B03|#42|待复现，存在旧版本线索；评论缺失PARTIAL|EV06,EV09|
|B04|#40|beta系列，精确版本未确认|EV06,EV13|
|B05|#43|文档需求|EV03,EV06|
|E01|#46|新增功能OUT_OF_SCOPE|EV06|
|E02|#45|新增功能OUT_OF_SCOPE|EV06|
34已关闭Issue标题及18相关条目详情历史证据按EV06保留；其余16未详审。#32 2.0.6-beta、#33旧配置相关，其他版本限制见EV09/EV13。11历史提交：761db184（HEAD自身）、ca76cc29、c20a78a1、31290137、4a23f3b4、0b297472、43aebdf8、37ea338a、f6dd3ad6、4fef8eeb、9146eb03。完整SHA、定向补丁及祖先链见EV06/EV09/EV11/EV13，未证明全部Issue已修复。

EV12保留24测试文件381声明与13选定断言的完整路径及定位；分类计数：chain/route 134、local forward 40、remote forward 43、observer 68、registry 58、service 38，合计381。仅声明及选定断言范围，未执行测试。本轮从原文表格重新统计数量，不重新读取测试源码。EV08的12 core接口文件和测试路径保留；EV14进一步定位但非完整编译器调用图。
