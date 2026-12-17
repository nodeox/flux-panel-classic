# C02-P02 — A组固定beta原版对照结果

日期2026-12-17。状态 BLOCKED / F-BASE / REVIEW_PENDING。父归档 445fee67100963a5028f9303aba789ee92e776fd / 80c746343f1f3f2f9345c9dbb954638f8e8c7ef8。维护者已接受P01限定成果并授权A组原版对照；C01 LIMITED_ACCEPT_STATIC_REVIEW，C02 B组/最小声明组、C03及后续均未启动。GitHub App Only，不恢复CLI持久登录、不使用PAT、不扩大权限。现有GitHub连接器授权与独立App认证不同：后者本轮NOT_RUN，公开API仅独立对象读回。

## 1. 原版恢复与环境资格
两台已授权工作机项目专属C02-P02/A/source，由公开HTTPS固定commit浅fetch及detached checkout恢复；无凭证操作。原版Commit 761db1844d2ff6ea14cadc01a813966f9e857542，Tree 2b7add9e002b4304f24397b34cfd570115b5d74b；两机各809/809实际工作树文件字节重算Git Blob匹配，完整path/mode/SHA-1/SHA-256清单保存在各自C02-P02/logs/source-manifest.json，SHA-256均6c9c3b0b76989b72f84fbf6b868b72c55d2f1f79907c3c46f0522e5183f720b2。测试后重新核对809/809 SHA-256及git status，均无差异。未修改源码、mod/sum。
|项目|AMD64|ARM64|
|---|---|---|
|Go|go1.23.4 linux/amd64|go1.23.4 linux/arm64|
|工作区rw及A缓存可写|PASS|PASS|
|工作区可用GiB|931.65|54.62|
|可用内存GiB|14.91|22.49|
|CPU affinity|12|4|
|NOFILE soft/hard|1024/524288|1024/524288|
|NPROC|63678|95992|
|AS/FSIZE|unlimited|unlimited|
|服务cgroup CPU/memory|max/max|max/max|
|服务cgroup pids.max|19103|28797|
system.slice CPU/memory/pids均max，根未暴露对应文件；未证明全部文件系统用户/项目配额。因此G02-02仍PARTIAL（已补证祖先、实际完整依赖下载，未证明全部资源资格）。沿用P01工具链与A缓存，不重复下载4份已校验工具链，未使用B/C缓存。GOTOOLCHAIN=local、GOWORK=off、GOENV=off、GOPROXY=https://proxy.golang.org、GOSUMDB=sum.golang.org、GOFLAGS=-mod=readonly、CGO_ENABLED=0。无全局环境改变。

## 2. 双模块依赖（12/12操作成功）
两机分别运行每模块go list -m -json all、go mod download -json、go mod verify；每步退出0并检查工作树clean。root选定244条（含主模块与本地replace），下载记录135；x选定229条，下载记录119；下载记录Error=0（AMD64解析日志，ARM64对应日志字节摘要完全一致）。根模块github.com/go-gost/x v0.5.3 => ./x保持，x独立解析。不得将记录数解读为不同外部依赖的唯一数量。
|日志（两机相同）|SHA-256|
|---|---|
|root-modules.log|7012de940ca571e7b1a1850cbba417b678a96162c6ae3b96b6281429c87a0bbc|
|root-download.log|ec4a920a498280909a6741b7d776ed392cb1fd1331ec4fe1a5efe2d9903311bd|
|root-verify.log|b4537ed75f533f993f371954de47e42a793b8e5b0587577de7e27fb3e50696bd|
|x-modules.log|b13d572733dd14afb99d828cc77782c0cb21ce50934b5936ca697e52a73eb53e|
|x-download.log|de05e0a308671232c0155da217cb02e786ddbb7abf43696d8421a06004115a97|
|x-verify.log|b4537ed75f533f993f371954de47e42a793b8e5b0587577de7e27fb3e50696bd|
各机原始日志保留于C02-P02/logs。G02-04、05 PASS，不等于编译/业务通过。

## 3. 原版测试阻塞（F-BASE，STOP）
原版根模块0个_test.go，x模块1个测试文件/1个Test声明（routing/rules/parser_test.go）；这是原版，不与目标上游381声明混淆。双机并行启动根模块 go test -p 4 -count=1 -timeout=90s -json ./...（每机外层300s超时），不关闭默认vet。ARM64返回退出1，36.35秒，日志537字节；AMD64工具外层未返回退出码或耗时，随后直接读取完整落盘537字节日志，明确包fail事件与相同诊断。不能编造AMD64实际退出码。两机均为原版测试FAIL。
```text
# github.com/go-gost/gost
./main.go:112:3: fmt.Println call has possible Printf formatting directive %v
./main.go:117:2: fmt.Println call has possible Printf formatting directive %s
FAIL    github.com/go-gost/gost [build failed]
```
|架构|结果|root-test.log SHA-256|
|---|---|---|
|AMD64|FAIL（落盘JSON包fail事件；退出码未取得）|dcad39cfe4b5c42b9f2b4693ab09676b197f7cabf8a207c360f6932a0d18f303|
|ARM64|FAIL（退出1）|659b6a510f6cc3b934a9b08b79e9cb3c2088563490548dbbb1b99bafc6774453|
该诊断是Go1.23.4原版go test默认vet检查阻塞，不能推断单独go build失败，不能归因Go1.27.5或新版GOST。根测试流程未通过；x测试未运行，两机无x-test.log，artifacts为空。未执行独立go build、未执行-vet=off、未改源码、未自动修复、未启动B组。原版测试可能进行内部编译，但未形成正式构建交付物。按原停止规则暂停。后续若维护者批准，先针对原版阻塞制定最小修复及保留原始失败的独立对照方案；或独立批准补充诊断，不将其视作原测试通过。不得静默跳过vet或把原版失败掩盖。

## 4. 状态覆盖（原文保持）
|门禁|状态|依据|
|---|---|---|
|G02-01|PASS|两机固定原版809/809字节、清单一致|
|G02-02|PARTIAL|环境与依赖实证补齐，配额未完整证明|
|G02-03|PASS|继承P01 4/4工具链|
|G02-04|PASS|A根依赖解析、下载、verify双机通过|
|G02-05|PASS|Ax依赖解析、下载、verify双机通过|
|G02-06|FAIL|原版根测试双机失败，x未运行|
|G02-07~G02-16|NOT_RUN|10项未运行|
4 PASS、1 PARTIAL、1 FAIL、10 NOT_RUN。原V01-V22仍22 NOT_RUN（V01要求原版完整双模块构建，未执行正式构建；此处记录前置测试失败，不隐匿）；RK01-RK12仍OPEN。全部历史证据、U01-U12、EV01-EV15、F04 23候选、381声明/13断言、P01 974/974 Tree、4/4工具链、4/4样本依赖及历史PARTIAL完整保留。P02不具备退出条件；待独立批准处置F-BASE。

## 5. 归档核验
仅新增本报告并追加PROJECT_CONTEXT。GitHub连接器原子提交[skip ci]；SentinelX独立公开API校验预提交摘要、Git Blob及新完整Tree对象，复用此前已验证的原版与父树清单（按固定SHA-256检查），不重复已通过对象研究；保留完整对象清单和覆盖率。独立App认证NOT_RUN。不修改原版源码、不升级依赖、不部署、不发布。
