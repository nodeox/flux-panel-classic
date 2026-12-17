# C01 — 2.0.7-beta 静态源码与版本研究（第一轮）

状态：DRAFT / LIMITED_STATIC_RESEARCH；日期 2026-12-16。固定源码 Commit 761db1844d2ff6ea14cadc01a813966f9e857542 / Tree 2b7add9e002b4304f24397b34cfd570115b5d74b。所有下述原版路径均相对该 Commit：[固定源码](https://github.com/nodeox/flux-panel-classic/tree/761db1844d2ff6ea14cadc01a813966f9e857542)。不修改业务源码。

## 证据与边界
SentinelX 经 GitHub API 读回递归 Git Tree（未截断），共 808 blobs：go-gost 510、springboot-backend 174、vite-frontend 58、android-app 43、ios-app 13、其他 10。GitHub 读取关键文件及行范围；未逐行读完 808 个文件。工作机磁盘空间不足，未完整检出、未构建、未执行测试。路径/Blob 比较不是行为等价证明。

## 固定版本
|组件|原版|候选|证据|
|---|---|---|---|
|Go|go 1.23.0 / toolchain go1.23.4|1.27.5|go-gost/go.mod:1-9；官方 https://go.dev/dl/?mode=json 显示 stable=true|
|GOST|3.1.0|3.3.3|go-gost/version.go:4；https://github.com/go-gost/gost/releases/tag/v3.3.3 (2026-11-02)，commit 3d514c57230bfa524aa89087da5580b314f1cd36|
|core|0.3.1|0.6.1|目标 go.mod，commit 832db16afd24ee3fa78e75c170ffcc8953446ba3|
|x|0.5.3 本地修改|0.28.1 本地适配|原参照 commit 69a0aa8853a3f8802364b02e0326e743a08f98aa；目标 commit 006b432a7d0472d49ec3ca77a37a133c71e8c0f3|
|quic-go|0.48.2|0.63.0|两个版本的 go.mod|
|smux|1.5.31|1.5.57|同上|
|x/net|0.33.0|0.58.0|同上|
|x/crypto|根 0.38.0 / x 0.31.0|0.55.0|同上|
目标 GOST/x 声明 go 1.26.3；Go 1.27.5 是候选构建工具链，未证明可编译。不得把所有传递依赖无条件升级到各自最新。以目标上游依赖组为起点，保留 go.sum 校验，两个 Go 模块各自验证。原 go-gost/go.mod:149 replace github.com/go-gost/x => ./x 必须保留其本地适配语义。原 go-gost/x/go.mod:1-5 声明 go 1.22.0 / toolchain go1.23.4。CI .github/workflows/docker-build.yml:74 配置 Go 1.21，需统一但本轮不改。

## x 模块全量差异（路径 + Git Blob）
本地503，官方 x v0.5.3 共496，目标 x v0.28.1 共929；三份清单均未截断。相对 v0.5.3：475 同 SHA，19 同路径异 SHA，9 本地独有，2 上游独有 LICENSE、README.md。相对目标：491 同路径，其中106 同 SHA；385 同路径异 SHA，12 本地独有、438 目标独有。所有差异需语义审查，不等于 28 项全部是业务改动。
|ID|本地 x 相对路径|类别|研究责任|
|---|---|---|---|
|X01|api/api.go|改|API 契约|
|X02|api/config_service.go|改|服务配置|
|X03|api/middleware.go|改|中间件兼容|
|X04|chain/router.go|改|路由|
|X05|config/parsing/service/parse.go|改|服务解析|
|X06|config/parsing/tls.go|改|TLS 配置|
|X07|go.mod|改|依赖|
|X08|go.sum|改|校验|
|X09|handler/forward/local/handler.go|改|本地转发|
|X10|handler/forward/remote/handler.go|改|远程转发|
|X11|internal/util/tls/tls.go|改|TLS 工具|
|X12|internal/util/tun/config.go|改|TUN 配置|
|X13|listener/tls/listener.go|改|TLS 生命周期|
|X14|listener/tun/metadata.go|改|TUN 元数据|
|X15|listener/tun/tun_linux.go|改|Linux TUN|
|X16|listener/tun/tun_windows.go|改|Windows TUN|
|X17|observer/stats/stats.go|改|统计|
|X18|registry/observer.go|改|注册|
|X19|service/service.go|改|服务生命周期|
|X20|internal/util/crypto/aes.go|新增|原版兼容|
|X21|internal/util/port/port.go|新增|端口语义|
|X22|service/global_traffic_manager.go|新增|流量累计|
|X23|service/traffic_reporter.go|新增|流量和配置报告|
|X24|socket/chain.go|新增|链管理|
|X25|socket/config.go|新增|配置管理|
|X26|socket/limiter.go|新增|限速|
|X27|socket/service.go|新增|服务管理|
|X28|socket/websocket_reporter.go|新增|节点控制和状态|
每项状态均为 INVENTORIED / SEMANTIC_REVIEW_PENDING。根模块7文件 config.go, go.mod, go.sum, main.go, program.go, register.go, version.go；官方 v3.1.0 同路径比对仅确认 go.mod/go.sum 异 SHA，其余5路径未匹配，需定位上游迁移目录，不可判定为全部自研。正式升级采用三方对照：旧官方、固定 beta、本次目标官方，逐项记录保留/适配/由上游等价替代及理由，不直接覆盖 x。

## 关键静态契约定位
- go-gost/program.go:36,50,89,177,203,222：Init/Start/run/Stop/reload/reloadConfig；API/metrics 构建 240/268。
- x/socket/websocket_reporter.go:106,132,137,146,186,254,298,313,364,400,490：节点 reporter、连接/重连、消息和命令路径；保持版本与消息兼容；进行授权及可靠性设计审查，不在公开研究文档写入凭证或可利用细节。
- x/socket/service.go:16,84,150,207,318,443,480：增删改、暂停恢复与回滚。需验证部分失败及状态一致。
- x/service/global_traffic_manager.go:49,89-179：累计、快照、批量发送、成功后按已上报值扣减；失败保留数据。丢失、重复与并发语义需动态验证。
- x/service/traffic_reporter.go:23,29,45,117,193,246：流量报告、配置上报及周期行为。
- 后端锚点 springboot-backend/src/main/java/com/admin/：common/utils/WebSocketServer.java、config/WebSocketConfig.java、config/WebSocketInterceptor.java、controller/{Forward,Node,Tunnel}Controller.java、service/impl/{Forward,Node,Tunnel,UserTunnel}ServiceImpl.java。仅路径已确认，具体接口语义尚待逐项审查。
- springboot-backend/pom.xml:11,14 Java 21/Spring Boot 2.7.18；SQLite JDBC 3.45.0.0（74）。application.yml:3-4,26 SQLite DB 路径与服务端口。SQLiteConfig.java:33-45,56-62,71-79 WAL、周期及退出 checkpoint。不可替换数据库。
- vite-frontend/package.json；android-app、ios-app 路径保留；待 API/界面回归，不做 UI 重设计。

## 部署与交付契约
README.md:27-47 原 Compose 和脚本入口；install.sh:4-32 AMD64/ARM64、release 下载、/etc/flux_agent；panel_install.sh:11-29 选择 v4/v6，32-43 同时支持 docker-compose 和 docker compose。Compose v4/v6:3-38 两容器、外部端口变量、SQLite 持久化、backend healthcheck、frontend depends_on；40-55/57 sqlite_data/backend_logs、gost-network，v6 enable_ipv6。release 2.0.7-beta 实际资产：docker-compose-v4.yml、docker-compose-v6.yml、gost-amd64、gost-arm64、install.sh、panel_install.sh。现有下载指向 bqlpfy，镜像也使用其 namespace；后续发行必须仅使用维护者授权的资产/镜像，保持文件名与操作流程兼容。工作流 .github/workflows/docker-build.yml:7-11 对 main/beta push 触发，5 版本，74 Go，136 Node 20，168 Java21；不能在研究提交触发发布，文档提交使用 [skip ci]。实际发布门禁见下一文档。
