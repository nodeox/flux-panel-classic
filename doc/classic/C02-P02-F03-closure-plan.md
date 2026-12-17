# C02-P02-F03 — 独立 x 模块传递依赖闭包研究与最小候选方案

日期 2026-12-17；父 aa05299d8921fdc7d4ad61c54a3e3f452abfd72a / f25742acf47bbb751848beb74156a9e0e846a03a。维护者接受 F02-E01 限定验证成果，授权 F03 静态研究及只读补证，不授权候选写入、Go 构建测试、依赖升级、B/C03 或部署发布。本轮结论 LIMITED_STATIC_RESEARCH / REVIEW_PENDING，执行 NOT_AUTHORIZED；F02-E01 BLOCKED / F-BASE 保留。GitHub App Only，不使用 PAT、不恢复 CLI 持久登录、不扩大权限；独立 App 认证 NOT_RUN，不将连接器及公开 API 读取混同。

## 1. 证据与历史 MVS 选择

SentinelX 双机 amd64-workspace、arm64-dev-a 恢复 P02 原始 root/x modules、download 日志，四个 SHA-256 双机一致：root-modules 7012de940ca571e7b1a1850cbba417b678a96162c6ae3b96b6281429c87a0bbc（244行对象）；x-modules b13d572733dd14afb99d828cc77782c0cb21ce50934b5936ca697e52a73eb53e（229对象）；root-download ec4a920a498280909a6741b7d776ed392cb1fd1331ec4fe1a5efe2d9903311bd（135对象）；x-download de05e0a308671232c0155da217cb02e786ddbb7abf43696d8421a06004115a97（119对象）。两个选择记录无 Error，去除 Main 后根243、x228，交集228、219同版本、9异版本。根独有15。详见 [完整矩阵](C02-P02-F03-module-matrix.md)。根的 9 个较高版本不是独立 x 的升级授权。

AMD64 读取全部228个选中版本 .mod 元数据：154缓存、74固定版本代理内存只读（无落盘），154既有根或x摘要锚定且重算匹配，74无既有锚定，仅作为声明图补证；0读取失败。原始 require 1436边，1231指向已有选中路径，205指向194未选路径。这是选中版本文件的原始声明关系，不是 Go 原生剪枝 MVS 图。固定 Go1.23.4 源码 cmd/go/internal/modload/buildlist.go:29–48 区分 pruned、unpruned、workspace；import.go:772–783 readonly 下要求包加载必要校验已存在；load.go:1418–1430 对主模块直接导入的非显式根给出错误；load.go:1449–1487 说明间接依赖提升为根可能引发版本变化/重新加载。init.go:674–677 表明 readonly 禁止必要 go.mod 更新。故单补 sum 不是完整声明修复设计，也不能保证加根后 MVS 选择不变，必须另行实测。

A-F02 x sum 407原记录+1已批准=408条；选中版本内容摘要缺92、go.mod摘要缺81，缺失并集92（均未显式 require）；根非 replace 选中版本内容缺86、mod缺73，亦均非显式 require。缺失计数不可解释为92个实际失败。原始选择图与 package 导入闭包须区分。

## 2. 固定 Linux 双架构静态闭包

在各自原 P01/A/modcache、A-F02 source、Go1.23.4 GOROOT/src 上用只读 Python 解析 Go package/import 及文件名 GOOS/GOARCH 后缀、go:build 与旧 +build 条件，按 linux、amd64/arm64、gc、unix、go1.1–1.23、默认 amd64.v1/arm64.v8.0、CGO=0，项目包含测试、外部依赖不含其测试；跳过 vendor、testdata、隐藏目录、嵌套模块，最长模块路径匹配并检查实际目录及活跃文件，遇多重候选列为未解析；标准库路径计入访问但不递归扫描标准库。结果：

|架构|项目入口目录|访问包路径|外部模块|Go文件|唯一导入边|未解析路径|标签解析异常|
|---|---:|---:|---:|---:|---:|---:|---:|
|AMD64|204|686|98|2389|5931|0|0|
|ARM64|204|686|98|2389|5934|0|0|

两架构外部模块集合一致；静态涉及的98模块中96在独立 x 有显式声明且相应版本两类摘要均已具备，仅 go-sysconf、numcpus 缺显式声明及两类摘要。旧 +build 处理计数59/60。主要限制：自建静态扫描而非 Go parser/build loader；未穷尽自定义标签、CGO、非 Linux、外部模块自身测试、编译期生成代码、标准库内部图、源代码语义或运行时。0未解析只适用于该扫描。未重新校验全部缓存源码的 ZIP 字节，仅针对新增候选两模块完成独立校验。原生包解析、实际版本不漂移、测试及构建均 NOT_RUN。

源路径锚点：项目 socket 包（原 reporter）导入 gopsutil/v3/{cpu,host,mem,net}；固定 gopsutil cpu/cpu_linux.go:14 引入 github.com/tklauser/go-sysconf，固定 go-sysconf sysconf_linux.go:15 引入 github.com/tklauser/numcpus。两架构同路径。F02-E01 go-sysconf 缺 sum 是真实双机失败；numcpus 现在是静态可达的后续依赖，不冒充已动态失败。

## 3. gopsutil 固定版本声明闭包

gopsutil/v3 v3.24.5 直接和间接 require 共13条。按历史 x 选中版本逐层只读递归读取所选模块声明，21路径、35原始 require 边，19已选路径元数据齐全，2个未选路径 github.com/creack/pty、github.com/shoenig/test（声明存在但不在历史 x 选择）；递归不等价于 MVS 剪枝执行，不将未选路径加入候选。主要区别：

|模块|gopsutil 声明|x 历史选择|Linux 修复|
|---|---|---|---|
|go-sysconf|v0.3.12|v0.3.12|加入间接声明及双摘要|
|numcpus|v0.6.1|v0.6.1|加入间接声明及双摘要|
|golang.org/x/sys|v0.20.0|v0.28.0|原选中版本及记录保留|
|google/go-cmp|v0.6.0|v0.6.0|有摘要，未在本扫描外部模块集合，不加|
|testify|v1.9.0|v1.9.0|不变|
|davecgh/go-spew|v1.1.1|v1.1.2-0.20180830191138-d8f796af33cc|不变|
|pmezard/go-difflib|v1.0.0|v1.0.1-0.20181226105442-5d4384ee4fb2|不变|
|yaml.v3|v3.0.1|v3.0.1|不变|
|lufia/plan9stats|v0.0.0-20211012122336-39d0f177ccd0|同|Plan9，不纳入|
|power-devops/perfstat|v0.0.0-20210106213030-5aafc221ea8c|同|AIX+cgo，不纳入|
|shoenig/go-m1cpu|v0.1.6|同|Darwin，不纳入|
|yusufpapurcu/wmi|v1.2.4|同|Windows，不纳入|
|go-ole/go-ole|v1.2.6|同|WMI 传递，不纳入|

另两模块 go.mod 均 go1.13：go-sysconf require numcpus v0.6.1、x/sys v0.11.0；numcpus require x/sys v0.8.0。x 原 v0.28.0 已高于三者最低要求。Go 源码锚点证明须保留原选择并动态检验，不能仅凭静态推断加根无变化。非 Linux 构建能力未被证明或变更；不得将 Linux 最小候选当作全平台 tidy 结果。

## 4. 双机固定模块补证

从原 A 只读缓存 ZIP/ .mod 独立重算 Go Hash1（文件内容 SHA-256、排序完整名称、双空格与LF、汇总 SHA-256+Base64），分别与根固定 sum、P02 下载日志两类摘要相符；AMD64 另核对解压源文件与 ZIP（73/73、18/18）并只读查询公开 SumDB 记录，签名与透明日志包含/一致性证明未单独验证。本阶段没有重新执行 Go 原生 SumDB，F02-E01 gopsutil 原生校验证据保留。

|模块|ZIP字节/文件|ZIP SHA-256|.mod SHA-256|SumDB 文本记录|
|---|---|---|---|---|
|go-sysconf v0.3.12|95497/73|95a4a24b6f5fc5af05d94bbab39ff847a220d30c5adb4fb0a09f9c7926a2ffe8|89e35c5f115cb8bde69b012808b43afebf5bb8d24151f9feff6e36de03149d18|18938137|
|numcpus v0.6.1|17011/18|267c7f91c5be3f1d091ee215825f91c315196f45e1fd6c4e8abb447f38549e03|39afb6f866792b08a170c0e7c1c3c83977427ce7db4b3d0eb377d54012be27c5|17739738|

来源：https://sum.golang.org/lookup/github.com/tklauser/go-sysconf@v0.3.12 及 https://sum.golang.org/lookup/github.com/tklauser/numcpus@v0.6.1 。

## 5. 建议 F03-E01 最小固定候选（DESIGN_ONLY）

以 A-F02 副本为未来独立 A-F03 基底，保留原两行日志候选及 gopsutil 单条补录。仅在 x/go.mod 原 indirect require 块、twitchyliquid64/golang-asm 行之前加入以下两行（TAB、LF）；不改变任何原版本或其他声明：
```text
	github.com/tklauser/go-sysconf v0.3.12 // indirect
	github.com/tklauser/numcpus v0.6.1 // indirect
```
在 x/go.sum 现有排序位置增加四条（LF，不删除/修改既有408行）：
```text
github.com/tklauser/go-sysconf v0.3.12 h1:0QaGUFOdQaIVdPgfITYzaTegZvdCjmYO52cSFAEVmqU=
github.com/tklauser/go-sysconf v0.3.12/go.mod h1:Ho14jnntGE1fpdOqQEEaiKRpvIavV0hSfmBq8nJbHYI=
github.com/tklauser/numcpus v0.6.1 h1:ng9scYS7az0Bk4OZLvrNXNSAO2Pxr1XXRAPyjhIx+Fk=
github.com/tklauser/numcpus v0.6.1/go.mod h1:1XfjsgE2zo8GVw7POkMbHENHzVg3GzmoZ9fESEdAacY=
```
仅双机内存构造，未写入文件。相对 A0 为3个文件变更（main.go 两行原修复，x/go.mod +2声明，x/go.sum +5记录），相对 A-F02 2文件+2声明+4记录，相对 A0 806其他文件不变。固定候选：
|文件|字节|Git Blob|SHA-256|
|---|---:|---|---|
|x/go.mod|5764|c4b9523a751d6449f69a188189a7fd05f5adbb04|538520681874b996beee107e4b6a2b7e2911af479eceb73019712b17ac50a21b|
|x/go.sum|38430|6ec24402ef399ef23203bd4443622bb5587c4a99|1b9177f7bc48fd88b28622929129947d480f745dd95a6ac8cef13a4d60806d8d|

x 显式 require 119→121，sum408→412（A0 407→412）。根 go.mod/sum、原选中版本及本地 replace 保持不变。候选仅是 Linux 默认条件的最小显式闭包建议，非全平台或实际通过结论。若任何新缺失、模块图新增/减少/版本改变、readonly 要求其他更新，立即 STOP，另行研究；不自动补行、tidy、go get 或升级。

## 6. F03-E01 建议独立门禁（全部 NOT_RUN / NOT_AUTHORIZED）
|ID|验收|
|---|---|
|F03-V01|双稳定 host ID、工作区资源、固定 Go1.23.4、A0/A-F01/A-F02 全809字节/模式及历史日志；新独立 A-F03 不覆盖历史。|
|F03-V02|三文件固定 Blob/SHA-256、其余806文件不变；两新增 module 独立探针新缓存正常 GOSUMDB、readonly、固定版本校验通过；无版本升级/自动补写。|
|F03-V03|双机独立候选根/x 原生 go list -m -json all、go mod graph、go list -deps -test -json ./...（先根后x、双机成对门禁）；GOENV=off,GOTOOLCHAIN=local,GOWORK=off,GOFLAGS=-mod=readonly,CGO_ENABLED=0,正常 GOPROXY/GOSUMDB；专属缓存，记录退出码、实际模块选择和包图。根244/x229对象及版本选择必须与历史一致，任何额外差异 STOP 审查；包图与静态结果对照而非强制相等；原文件摘要不漂移。|
|F03-V04|V03双机通过后，根默认 vet go test -p 4 -count=1 -timeout=90s -json ./...（外层300s），根两机成功后 x 同参数；记录真实包/测试数、失败日志，no test files 不算业务通过。|
|F03-V05|V04双机全部通过并在实施授权范围内，按原 C02 CI 参数限定构建根/x，记录格式/架构/摘要，禁止启动服务或部署。|
|F03-V06|核验候选前后字节/模式、模块选择、历史失败日志、隔离与回退；仅弃用候选不删除共享资料；维护者审查。|

任一失败/超时/未知退出码或证据缺失立即停止后续门禁。F03 尚未实施任何门禁。建议后续单独授权 F03-E01。

## 7. 本轮边界与保全

双机只读重新核验 A0/A-F01/A-F02 各809/809，合计4854/4854；git status 各自 clean / main.go / main.go+x/go.sum，F03 A-F03 不存在。A0 root失败日志 AMD64 dcad39cfe4b5c42b9f2b4693ab09676b197f7cabf8a207c360f6932a0d18f303、ARM64 659b6a510f6cc3b934a9b08b79e9cb3c2088563490548dbbb1b99bafc6774453；A-F01 x 双机 c36f8883e006759da83785a35907f540ea309d11cd6f819def4fdd3225cdf9a8；A-F02 x 双机 c7cff3e18d4aec5977f9bd28bdc37d0a81f0f7f81e26eea09b8faea472e64f60；均不变。父 Commit/Tree 双机公开 API 一致。无 Go 构建/测试/模块命令，未修改源码/go.mod/go.sum、未部署发布。C01 LIMITED_ACCEPT_STATIC_REVIEW；F01-E01、F02-E01 各3 PASS/1 FAIL/2 NOT_RUN；原 G02 4 PASS/1 PARTIAL/1 FAIL/10 NOT_RUN、G02-06 FAIL、原V01–22 NOT_RUN、RK01–12 OPEN、全部历史及编号保持，B/C03–C09未启动。仅新增两份 Markdown、追加 PROJECT_CONTEXT，原子提交 [skip ci] 及独立远端 Tree/本轮文档摘要核验。
