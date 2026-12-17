# C02-P01 — 双架构环境准备限定成果

日期：2026-12-17（维护者当地日期）。状态 LIMITED_PASS / REVIEW_PENDING。仅P01获准执行；其余C02执行NOT_AUTHORIZED，C03-C09未启动。父归档 5001a66d845cca321eb61c31aa3d23056a2621c9 / 01e570def6322bdc09023c4b2e442c31ed9db3e4；C01 LIMITED_ACCEPT_STATIC_REVIEW；原始beta 761db1844d2ff6ea14cadc01a813966f9e857542 / 2b7add9e002b4304f24397b34cfd570115b5d74b。历史文档不改写；本报告仅覆盖实测环境子项。

## 1. 治理及权限
维护者正式采用GitHub App Only：gh未登录不是故障；不恢复CLI持久登录、不使用个人PAT、不扩大权限。新AMD64工作区原生rw此前尚未开放，后由维护者确认恢复并提供12/12验收；本轮不重复该套验收。重新读取两机SentinelX能力，均仅有项目工作区/srv/sentinelx-workspace的rw授权（file_ops范围）；新AMD64旧机器不再使用。新AMD64及ARM64专属路径均原先不存在，非root运行、umask 077、专属目录权限0700且属主一致，单个探针文件创建/读回/删除通过。未改变权限策略、sudo、挂载、Swap或共享目录。归档使用现有GitHub已授权连接器，独立读回使用公开API；真实独立App认证未执行，不能据此宣称App安装权限或认证实测通过。

## 2. 工具链实际文件
官方元数据继承C02-environment-evidence.md。两台机器各从https://go.dev/dl/下载对应Linux归档，实际字节及SHA-256与已固定官方值相同。校验后安全解压到专属toolchains路径，不覆盖系统Go。
|架构|版本|实际字节|实际SHA-256|go version|结果|
|---|---|---:|---|---|---|
|amd64|1.23.4|73645095|6924efde5de86fe277676e929dc9917d466efa02fb934197bc2eba35d5680971|go version go1.23.4 linux/amd64|PASS|
|amd64|1.27.5|70771336|174b28eaedab04ef98bf14ee72d24122d14f66fcde618c76028b61d9f88fff91|go version go1.27.5 linux/amd64|PASS|
|arm64|1.23.4|70271474|16e5017863a7f6071363782b1b8042eb12c6ca4f4cd71528b2123f0a1275b13e|go version go1.23.4 linux/arm64|PASS|
|arm64|1.27.5|67208130|6646f0fca41f88090aef3ebbfc2b93a80b33c329f16f8a140302809eea0ebbdb|go version go1.27.5 linux/arm64|PASS|
实际4/4；两个平台的GOROOT位于专属目录，GOHOSTOS linux、GOHOSTARCH匹配、GOTOOLCHAIN local、GOWORK off、GOMOD /dev/null。PATH不含系统Go（检查结果），未安装全局工具链。历史Go1.23.4仅对照用途。

## 3. 隔离与网络
两机相同专属相对布局：/srv/sentinelx-workspace/projects/flux-panel-classic/C02-P01/{downloads,toolchains,logs,probe,A,B,C}。A/B/C各自modcache/buildcache/gopath/tmp，目录属主及实际解析路径核验6/6组通过。A/B分别用对应工具链执行一次固定公共模块下载（github.com/go-gost/core@v0.3.1），不是项目依赖图解析或构建。GOPROXY=https://proxy.golang.org、GOSUMDB=sum.golang.org、GONOSUMDB/GOPRIVATE/GONOPROXY为空、GOENV环境设off，不自动切换工具链；go env显示GOENV空值，不视为环境设置失败。4/4样本下载，模块Sum h1:Fo1WvyUTlxSF36d31aRC2LE9UPBDQ4hTMv8oQWoP2wE=、GoModSum h1:WGI43jOka7FAsSAwi/fSMaqxdR+E339ycb4NBGlFr6A=，无Error；与校验数据库返回值一致。probe无go.mod/go.sum。每机logs/go1.23.4.json、go1.27.5.json保留原结果。仅样本验证，完整两模块依赖图、原版MVS、go mod verify、项目测试及构建未执行。
|资源|AMD64|ARM64|
|---|---|---|
|准备后工作区可用GiB|931.66|54.62|
|可用内存GiB|14.92|22.49|
|服务cgroup cpu.max|max 100000|max 100000|
|服务cgroup memory.max|max|max|
|服务cgroup pids.max|19103|28797|
|初始20GiB/8GiB候选门槛|满足|满足|
仅为当时资源快照，服务cgroup并非完整祖先限制或用户配额证据；执行前仍需复核配额/资源与完整依赖网络。无项目源码检出、构建或运行。

## 4. C02候选门禁状态覆盖（原文不修改）
|门禁|当前状态|证据/限制|
|---|---|---|
|G02-01|NOT_RUN|尚未隔离检出原版工作树|
|G02-02|PARTIAL|双机架构、目录权限、隔离、初始资源及样本网络已实测；完整资格待确认|
|G02-03|PASS|4/4官方下载、实际字节和摘要、原生go version一致|
|G02-04至G02-16|NOT_RUN|全部13项未执行，原验收定义不变|
总计1 PASS、1 PARTIAL、14 NOT_RUN。PASS仅工具链，不代表构建、运行、部署或安全验收。原V01-V22仍22 NOT_RUN；RK01-RK12仍OPEN；所有C01历史证据、PARTIAL、U01-U12、EV01-EV15、23 F04、381声明及13断言保留。C02-P01仅限定成果待维护者审查；后续A组原版验证须独立授权，不自动执行P2、C03。

## 5. 归档与核验规则
只追加PROJECT_CONTEXT及本报告；业务源文件、原治理门禁及历史文档不变。GitHub已授权接口原子提交[skip ci]，SentinelX独立公开API读回；预提交文档摘要与读回字节比较，重算新/更新Git Blob及完整Git Tree对象，保留完整路径/mode/SHA对象清单、覆盖率；历史原版Blob字节未重复下载，仅以原始固定树路径/mode/对象ID比较。若出现工具限额则分批、分页、断点核验，不降低标准。独立App认证与连接器授权独立记录。本轮无CLI登录、PAT、权限扩大、系统Go替换、共享清理、业务源码修改、项目构建、部署或发布。
