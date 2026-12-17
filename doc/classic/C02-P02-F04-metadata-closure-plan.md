# C02-P02-F04 — 全版本模块图元数据校验闭包及最小方案

2026-12-17；维护者接受 F03-E01 限定验证成果，授权 F04 静态研究和只读补证。父 main 2cf8bde1f1cc6f1c9b5e400dbce0a900b2ea6bc0 / 0fba20d47664cf824f9cbabef1de6cc9126e4bad。状态 LIMITED_STATIC_RESEARCH / MINIMAL_METADATA_FIX_PLAN / REVIEW_PENDING / EXECUTION_NOT_AUTHORIZED。F03-E01 BLOCKED / F-BASE 保留；V03 FAIL，V04–06 NOT_RUN。未运行 Go 命令，不构建、不测试、不修改业务源码、go.mod、go.sum、不升级、不启动 B/C03、不部署、不发布。GitHub App Only，不启用 gh 持久登录或 PAT，不扩大权限；独立 App 认证 NOT_RUN；连接器归档与独立公开 API 读回对象区别。

## 1. 恢复与源码依据

双机稳定 host ID host_0d66b1f157dc996d（amd64-workspace / us-workspace，x86_64 Linux 6.8.0-48-generic）和 host_7a177368a029109d（arm64-dev-a / ubuntu，aarch64 Linux 7.3.0-1008-oracle），在线 agent0.23.64。父 ref/tree 双机独立公开 API 匹配；四个历史工作树各809文件字节/Blob/模式/集合，双机6472/6472，前后全一致。F03-E01 原 stderr 159字节 SHA-256 5ccd8074692be82cec2febcf7eec569dc92ad636dd2255e73194a1fbace74e7b，保留全部历史模块、下载、根及 x 失败日志；F03 log stdout/stderr 均匹配原记录；A-F03 artifacts 空，F04 工作树未创建。以 P01 固定 Go1.23.4 源码读取：

- cmd/go/internal/modload/buildlist.go 29–60、282–287、312–435、488–519（SHA256 c6e07ff0ed2adfa385316ccb489f2d8be963674eb73f576d0c5cfc629d98e856）：显式根全部加载，按 (module.Version, pruning) 去重；老 Go 版本声明缺剪枝契约则递归加载，已展开的每条 require 边参与选择，即使目标不是最终选择。工作区/显式 unprune 不属于本轮 GOWORK=off、默认图。
- modload/modfile.go 107–115、535–585、649–724（da8f657c25044487e9d8c328cc897915c9f8794815bcbd0939712667eee8c8c5）：go1.17 前或缺 go 指令 unpruned；readonly 在读取外部版本 .mod 前检查版本精确的 /go.mod h1；本地替换免此检查；go1.21 起合成 go 边，go/toolchain 非公开模块 ZIP。
- modload/import.go 377–479、772–783：若根导入识别失败则全图路径前缀查找；候选模块 ZIP 检查与提供包实际 .mod 检查不同，为排除歧义也可能需要其他前缀模块，不能把 ZIP 筛查等同实际加载。
- modload/init.go 1957–2059（a8884e2cdd7ebb890c4aa03517bf455487dd6d5e2d4a438385da2d29ae2b540e）：keepSums 保留参与图构造的全部展开版本 .mod，非仅最终版本；包前缀/源 ZIP 需求由实际加载决定。
- modfetch/fetch.go 544–、656–：HaveSum 及 go.mod hash 检查；cmd/go/internal/gover/version.go 37、55：ExplicitIndirectVersion=1.17，GoStrictVersion=1.21；mvs/graph.go 52–87：可达版本节点参与选择、主模块优先；modcmd/graph.go 71–94：原生图按节点遍历输出边。
- cmd/vendor/golang.org/x/mod/sumdb/dirhash/hash.go 44–65、115–135：Hash1/HashZip 的排序、逐文件SHA256及汇总h1算法。

## 2. 双机全版本图模型与校准

只读 Python 静态解析固定 go.mod 文本并按 Go 源码展开版本节点（详细模型见 [复现记录](C02-P02-F04-static-model.md)）。不以最终 MVS 选中版本替代 require 指向的历史版本；采用版本节点、pruned/unpruned 工作队列；固定根的 ./x 本地替换、主模块优先、go/toolchain 合成节点单独处理。A-F02、A-F03 x 原声明均 go1.22.0，根 go1.23.0，均 toolchain go1.23.4。Go 图模式仅限 GOWORK=off、默认 pruning，legacy子图递归展开；未将所有叶节点假设为完全 unpruned，也不研究全版本互联网 universe。若另行要求强制全非剪枝模式，则是不同范围，未经验证。

|项目|根 A-F03|x A-F02|x A-F03|
|---|---:|---:|---:|
|图节点（含合成/主/替换）|526|483|484|
|边|1144|947|952|
|版本化外部节点|517|477|478|
|展开外部声明节点|296|256|260|
|非剪枝递归外部节点（含递归重访根）|181|151|154|
|未展开叶|221|221|218|
|历史选中外部版本节点|242|228|228|
|较低或其他非选中外部节点|275|249|250|
|缺必需声明摘要|0|0|2|
|缺元数据缓存|0|0|0|

根排除两个本地 x replace 图节点及虚拟/主节点；x 老版本自引用（plugin v0.2.0 -> x v0.0.0-20231029022713-e8d5e719a434）列入版本图但主模块优先，并非多选出一个 x。双机根模型1144边集合与 F03 原生 root graph 1144/1144 一致，0新增/0缺失；三图静态选择与各自历史 root243（包括本地 x replace）/x228 版本化列表一致，无新增、删除或版本变动。x A-F03 原生命令仍失败，不能将静态选择视作实际 MVS 通过。根/x合并外部节点518（公共477、根独有40、x独有1），展开的外部版本305（公共251、根独有45、x独有9），两图边交集817、根独有327、x独有135。305/305缓存 .mod 逐一重算 Go Hash1，与现有根或x校验锚点匹配；无新网络读取用于图展开、无未锚定元数据、无缓存缺失。A-F02 x 模型使用原 sum，必要声明摘要0缺失，不意味着当时 package 测试已通过。

A-F03 比 A-F02 多两条显式根及三条递归边：x→go-sysconf、x→numcpus、go-sysconf→numcpus、go-sysconf→x/sys@v0.11.0、numcpus→x/sys@v0.8.0；无移除。v0.11.0 是新节点；v0.8.0 原在图内但未展开（wincred v1.2.0 原声明指向它）。所以 F03-E01 的错误从 wincred 边诊断低版本，不意味着需要变更 Windows 依赖或平台。新增4个展开节点 go-sysconf、numcpus、x/sys v0.8.0、v0.11.0。两个前者 A-F03 已有双摘要；后两者均必须具备 .mod h1，即使最终 x/sys 依旧 v0.28.0。A-F03 root/x 合并矩阵逐版518项 [1](C02-P02-F04-version-matrix-1.md) / [2](C02-P02-F04-version-matrix-2.md)，双机紧凑JSON指纹 267d577b1ecc8c6792874f7571286f38c21ede10c7b7f4d8388c252380bfd3a3。

## 3. 完整校验差异与内容证据

|类别|根|x A-F03|
|---|---:|---:|
|全部 sum|471|412|
|go.mod 行|315|274|
|内容 ZIP 行|156|138|
|已选版本缺声明|73|79|
|已选版本缺 ZIP|86|90|
|全部展开版本缺声明/ZIP|0/159|2/138|
|未展开叶缺声明/ZIP|202/202|202/202|
|全部版本图缺声明/ZIP|202/361|204/340|
|显式外部根缺声明/ZIP|0/0|0/0|

根与 x 397相同、0冲突，根独有74，x独有15；全量89记录差异及146个 ZIP 实际摘要 [矩阵](C02-P02-F04-sum-and-zip-matrix.md)。根135/x121外部显式版本，去重146，双机对146 ZIP实际文件内容独立重算 Hash1，17464条目、98856092字节，146/146匹配且无缺失；manifest SHA-256 1d8c505e69e7ff5a246d7d18c45364b9921d4493c900979f9b1aaaca756ae017。不重新解压、不运行 go mod verify、不声称供应链签名审计。全部显式 roots 都具备两类摘要；F03 静态 Linux 导入扫描的98模块已在 A-F03 explicit root（历史限定证据，未重新执行 package loader）。因此在 root-only 查找足够的条件下，所有候选前缀均具有摘要。全图 fallback 的风险另外记：针对 F03-E01 已保存根原生包对象583非标准导入路径，对历史 x 选中版本作全部路径前缀检查，96个版本候选中只有 google.golang.org/genproto@v0.0.0-20240213162025-012b6fc9bca9 缺双摘要；这是假定全图查找的条件筛查，不是独立x实际包图，且根原生包解析曾成功。未证明需展开该非根前缀，亦不证明 x 全图 fallback 永不发生；不把90个选中版本或340个图节点的 ZIP 缺失统统视作必需，不纳入猜测性补写。实际 package loader/歧义、其他 GOOS/CGO/标签/外部测试/生成代码仍 NOT_RUN。此次全闭包限定为当前固定 Go MVS 默认读取路径，非完整任意平台包闭包。

## 4. 两条必要声明补证

|版本|实际 .mod 字节|SHA-256|SumDB 文本记录ID|
|---|---:|---|---|
|golang.org/x/sys v0.8.0|33|f033333096fe198f3151deed93f2deba74e50bbfe7739134045bc3b7ce4a5024|17357202|
|golang.org/x/sys v0.11.0|33|f033333096fe198f3151deed93f2deba74e50bbfe7739134045bc3b7ce4a5024|18876659|

两机从既有 A-F03 modcache 各自重算 .mod h1，与根现有 go.sum、公开 proxy 固定版本 .mod 字节、SumDB 精确版本文本记录匹配。两个声明文件字节相同（module golang.org/x/sys、go 1.17、无 require）；不同版本 key 即使 h1 相同也须单独记录。URL https://proxy.golang.org/golang.org/x/sys/@v/v0.8.0.mod 和 v0.11.0.mod；https://sum.golang.org/lookup/golang.org/x/sys@v0.8.0 及 v0.11.0。SumDB 文本记录数和内容匹配；签名、包含/一致性证明独立验证 NOT_RUN，未执行原生 Go SumDB 探针。

## 5. 最小修复候选（DESIGN_ONLY）

以固定 A-F03 副本（未来独立 A-F04）为基础，保留原两行 main.go、x/go.mod 两条 indirect、x/go.sum 中 F02/F03 的五条摘要，只在 x/go.sum v0.6.0/go.mod 与 v0.28.0 之间按 Go semver 顺序加入精确两条：

```text
golang.org/x/sys v0.8.0/go.mod h1:oPkhp1MJrh7nUepCBck5+mAzfO9JrbApNNgaTdGDITg=
golang.org/x/sys v0.11.0/go.mod h1:oPkhp1MJrh7nUepCBck5+mAzfO9JrbApNNgaTdGDITg=
```

仅内存构造（双机一致）；x/go.sum 38589字节、414行（A-F03 412），Git Blob eb32ccda9e3fdffaeaffaeb1c4b8030526c574be，SHA-256 72a26d7b8a8ccb61058760e6a229337b0711d97aef6a825f1b930d4e225b5608。x/go.mod 不变 Blob c4b9523a751d6449f69a188189a7fd05f5adbb04 / SHA256 538520681874b996beee107e4b6a2b7e2911af479eceb73019712b17ac50a21b；main.go 不变 Blob a41a9a25559172f4456eb0dc62cffc00cf3d96e9 / SHA256 a264e74060cc12f7ab5cb93866b6ec1a2a30503dd2e46d1242cc637609473304。根 mod/sum 与所有其余806文件相对 A0 不变。当前无新增 require，无需低版本源码ZIP摘要作为该图修复，不能自动写入或升级。候选不保证 package 闭包完全通过。禁止变更其他文件；任何后续额外缺失、版本漂移或图差异 STOP。

## 6. 独立 F04-E01 建议门禁（均 NOT_RUN / NOT_AUTHORIZED）

|门禁|要求|
|---|---|
|F04-V01|双机稳定ID、固定 Go1.23.4 归档及资源、四旧工作树 6472/6472 历史日志前置校验；新 A-F04 独立副本及缓存/日志/产物隔离，不覆盖历史。|
|F04-V02|仅写两个固定 /go.mod 行，四旧工作树不变，三候选文件及其他806文件按 Blob/SHA256/模式匹配；在独立空探针缓存正常 SumDB 以固定版本验证两声明记录（探针与真实候选缓存分离；如工具下载ZIP，仅为独立探针证据，禁止加入候选 sum），不得关闭校验或自动补其他记录。|
|F04-V03|两机成对先根再x：go list -m -json all、go mod graph、go list -deps -test -json ./...，固定 GOENV=off/GOTOOLCHAIN=local/GOWORK=off/GOFLAGS=-mod=readonly/CGO_ENABLED=0、正常 GOPROXY/GOSUMDB；专属缓存，真实退出码。根244/x229选择与历史完全一致；根图1144边，x图预计952边，按下述边集合指纹精确对照；任一图差异、额外摘要缺失或包加载错误 STOP；不猜测补写。|
|F04-V04|V03 全通过后双机根先于x，默认vet go test -p 4 -count=1 -timeout=90s -json ./...，外层300秒；真实包/断言/退出，no test files不算业务测试。|
|F04-V05|V04全通过且正式授权范围内，按原 C02 CI 的 Linux 原生、CGO=0、-ldflags="-s -w" 限定根/x build；不启动服务、不UPX、不部署发布。|
|F04-V06|完整综合前后源字节/Blob/模式、模块选择、图、真实测验、失败日志、产物身份以及隔离/恢复，维护者审查。任何前门禁失败则后门禁 NOT_RUN，STOP后可只读保全，不冒充V06。|

边规范：按 (源路径,源版本),(目标路径,目标版本) 字符串元组排序，name=path@version，主模块无@，每条源+空格+目标+LF。根1144边 canonical SHA-256 7462ef17bc12db850299e58f77e95655bc57098b815b48112a2c5802ffccc155；A-F02 x947边 642f67411304f2d8279fe72489e154f4391cfd0461aeb6fafb0ab0f6ad628977；A-F03 x952边 8af69c22a04ee185976c5fffa71700d3ca52bed8521456ba7ea2119523a7ff70；A-F04只加校验记录，预计相同 x 图；原生 x图 NOT_RUN，不改变历史 F03-V03 FAIL。不得把 Python 模型当 Go 原生执行，或将图的校验闭包直接等同所有包的内容需求。留存全部历史、22原 V NOT_RUN、12 RK OPEN、G02 4 PASS/1 PARTIAL/1 FAIL/10 NOT_RUN。仅 Markdown 原子归档，独立远端完整 Tree/文档 SHA-256/Blob 回读，等待维护者独立授权。
