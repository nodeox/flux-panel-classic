# C02-P02-F01 — 原版 fmt.Println 阻塞最小修复方案

日期2026-12-17。父归档 7ddb41e1410ccd42057235e72a7e1f4c57afb288 / fa8de80270eac2bb48aae398551e1390ce4811ed。F01 DRAFT / MINIMAL_FIX_PLAN / REVIEW_PENDING / EXECUTION_NOT_AUTHORIZED；P02 BLOCKED / F-BASE。维护者只批准静态审查112/117两处调用及独立候选验证方案。原版beta固定Commit 761db1844d2ff6ea14cadc01a813966f9e857542 / Tree 2b7add9e002b4304f24397b34cfd570115b5d74b。C01 LIMITED_ACCEPT_STATIC_REVIEW，C02 B/C组、C03及后续未启动。

## 1. 只读证据与原因
GitHub固定beta go-gost/main.go Blob 2d0800c5f52c1455091d4c23130d395e4016092c；SentinelX在两台原版A工作树读取该文件并重算一致，SHA-256 46b300c0e7f1fdb81e1d82ff6be8ee3595ead5d3bf94fc9b694f57e53cae396b。main.go:109-117为LoadConfig失败判断及成功日志；113提示、114 os.Exit(1)不变。config.go:11 Addr string，19 LoadConfig返回(*Config,error)，22/28/34/39错误返回。已准备的Go1.23.4 src/fmt/print.go:230-234 Printf调用Fprintf(os.Stdout,format,a...)；299-307/310-315 Println按默认参数格式、参数间空格、附加换行，委托Fprintln(os.Stdout,a...)。因此原日志直接输出格式占位符而非按意图替换；112字符串自身已有换行，Println还附加换行。该问题属于原版日志，P02 Go1.23.4默认vet已在两机报告112/117，非新版工具链引入；不能从测试失败推断独立go build失败。

已通过证据不重复执行：两机source-manifest.json SHA-256均6c9c3b0b76989b72f84fbf6b868b72c55d2f1f79907c3c46f0522e5183f720b2；根模块/ x模块解析日志摘要仍分别7012de940ca571e7b1a1850cbba417b678a96162c6ae3b96b6281429c87a0bbc / b13d572733dd14afb99d828cc77782c0cb21ce50934b5936ca697e52a73eb53e。双机原root-test.log摘要仍AMD64 dcad39cfe4b5c42b9f2b4693ab09676b197f7cabf8a207c360f6932a0d18f303、ARM64 659b6a510f6cc3b934a9b08b79e9cb3c2088563490548dbbb1b99bafc6774453；AMD64实际退出码仍未取得，ARM64退出1。P02报告及原证据保持。未重跑测试或依赖解析。

## 2. 唯一推荐候选（不执行）
以下仅Markdown展示未来获批的变更，不是已应用补丁。
```diff
-        fmt.Println("❌ 配置加载失败: %v\n", err)
+        fmt.Printf("❌ 配置加载失败: %v\n", err)
-    fmt.Println("✅ 配置加载成功 - addr: %s", config.Addr)
+    fmt.Printf("✅ 配置加载成功 - addr: %s\n", config.Addr)
```
选择Printf而不是删除占位符或改用另一日志库：保留原格式意图和stdout，117显式补换行；112保留单次显式换行，不保留原错误的占位符文本及多余换行。原业务错误返回、退出1、成功分支、日志顺序、原配置地址及提示保持；不改变错误处理、启动、认证、转发、服务及依赖。若有外部消费者依赖错误日志字面格式，需在后续审查，不宣称日志字节兼容。只接受这两行变更；不关闭vet、不全局格式化、不新增测试文件至源码、不改mod/sum/CI及其他文件。Printf返回值与原Println返回值均未使用，保持原处理。

SentinelX只读在内存构造假设候选字节，断言唯一替换各1次且仅112/117行变化，行数不变；原文件再次读回相同。假设候选3033字节，SHA-256 a264e74060cc12f7ab5cb93866b6ec1a2a30503dd2e46d1242cc637609473304，Git Blob a41a9a25559172f4456eb0dc62cffc00cf3d96e9。未生成实际Go文件、未提交补丁、未编译、未测试。摘要仅作未来精确候选核对，不是修复通过证据。

## 3. 独立候选验证方案（待另行授权）
保留P02/A/source原始失败组（A0）及日志，禁止覆盖。建议新建项目专属C02-P02-F01/A-F01/source，基于相同beta，使用同一Go1.23.4及原A依赖缓存；候选专用buildcache、tmp、日志和产物，原P02文件不动。只在获准后实施两行补丁，预先检查原Blob、候选Blob及SHA-256，独立两机核对808其他文件和1候选文件；原mod/sum/replace不变。复用已通过模块图与下载/verify证据，不重跑已通过工作；只读缓存证据、保持GOTOOLCHAIN=local、GOWORK=off、GOENV=off、GOFLAGS=-mod=readonly、CGO_ENABLED=0及原校验策略。若出现依赖缺失/漂移或缓存异常，STOP另审，不擅自下载升级或修复。原环境资格PARTIAL不自动关闭。
|候选编号|验证项目|通过条件|状态|
|---|---|---|---|
|F01-V01|原版与候选隔离|A0原始失败日志/源码清单不变；候选双机仅2行/1文件且与固定假设摘要一致|NOT_RUN / NOT_AUTHORIZED|
|F01-V02|格式化语义|用合成错误、地址值的隔离验证证明正常替换与单次换行；不连接实际节点、不启动服务；113/114和控制流静态不变|NOT_RUN / NOT_AUTHORIZED|
|F01-V03|根模块测试|两机原Go1.23.4，go test -p 4 -count=1 -timeout=90s -json ./...，外层300s，与P02一致，默认vet开启；退出0且无新失败；0原生测试文件不冒充功能测试|NOT_RUN / NOT_AUTHORIZED|
|F01-V04|x模块测试|仅当双机F01-V03通过，执行相同参数的独立x测试；记录原parser测试及包结果、退出码、跳过/失败|NOT_RUN / NOT_AUTHORIZED|
|F01-V05|原CI参数候选构建|仅当双机测试均通过，原生linux各架构CGO_ENABLED=0，原CI -ldflags="-s -w"，根模块go build输出到独立目录；记录架构/版本元数据、SHA-256、退出码，不UPX、不运行服务、不部署|NOT_RUN / NOT_AUTHORIZED|
|F01-V06|证据与回退|完整diff、原A0失败、候选测试/构建日志摘要、双方对象清单及mod/sum不变；异常停止并保留候选隔离，不覆盖原版、不推main|NOT_RUN / NOT_AUTHORIZED|
同一阶段双机并行前先确认授权；阶段屏障：任一机失败/缺失证据不进入下一阶段，保留日志及实际退出码（未取得则注明）；不关闭vet，不通过降低测试标准取得PASS。构建与运行不同，真实节点、业务、生产配置、安装或发布仍未授权。F01-V01~06是候选专用验证，不替代历史G02/V。A0始终保留G02-06 FAIL，G02-07原版构建NOT_RUN；候选通过后也只能单独审查其作为修正对照A-F01的资格，不能声称未经修正原版通过。若将来另行批准B组，应在相同修复候选源码及参数下仅改变Go版本，另保留A0失败；本轮不授权B组或改变原阶段治理。

## 4. 保留状态及归档边界
G02-01/03/04/05 PASS；02 PARTIAL；06 FAIL；07-16 NOT_RUN。4 PASS、1 PARTIAL、1 FAIL、10 NOT_RUN。22原V NOT_RUN、12 RK OPEN、12 U、15 EV、23 F04、381声明/13断言及全部历史PARTIAL/编号保留。P01 974/974 Tree记录、P02 325/325 Tree记录、两机809/809源码及12/12依赖操作保持。F01未解阻、未退出P02，待维护者独立批准候选实施及验证。GitHub App Only，不恢复CLI持久登录、不使用个人PAT、不扩大权限；现有连接器授权和真实独立App认证分开，后者本轮NOT_RUN，SentinelX公开API用于独立对象核验。仅追加PROJECT_CONTEXT与本Markdown，原文不改写；提交前计算文档摘要，GitHub原子提交[skip ci]，独立读回匹配SHA-256/Git Blob及新完整Tree重算，复用已核验原版/父归档对象清单，保留覆盖率。不修改源码、不构建、不测试、不部署、不发布。
