# C02 — Go 1.27.5 工具链升级实施方案（仅设计）

日期2026-12-16（维护者当地日期）。状态 DRAFT / IMPLEMENTATION_PLAN / REVIEW_PENDING / EXECUTION_NOT_AUTHORIZED。授权仅方案设计。C01 LIMITED_ACCEPT_STATIC_REVIEW，父归档 4508f6be609e158803ee806985febe7319c334cc / a23b13b263cfdd26ff247da214739fecca8a3cf4，唯一原版源码 761db1844d2ff6ea14cadc01a813966f9e857542 / 2b7add9e002b4304f24397b34cfd570115b5d74b。C03-C09未启动。所有C01历史状态、编号、U01-U12、RK01-RK12 OPEN、EV01-EV15、F04 23候选、381声明/13断言、V01-V22全NOT_RUN保留。

## 1. 原版证据与目标
固定beta根模块go-gost/go.mod Blob 153a546f25575e4749c9de2ef2e99f86b42043f7：3 go1.23.0、5 toolchain go1.23.4、8-9 core0.3.1/x0.5.3、149 replace github.com/go-gost/x => ./x。x/go.mod Blob 1d0e18b1a5c1063bc05afaa27a08bd79579f95be：3 go1.22.0、5 toolchain go1.23.4、16 core0.3.1。CI .github/workflows/docker-build.yml Blob abf3fb687a9ad3a86d0d03fa6f9492e9dd644c9c：72-74 setup-go v4/1.21；94-101 root目录、CGO_ENABLED=0、Linux amd64/arm64、-ldflags="-s -w"；104-109 UPX；255-256/303-304发行上传。CI 1.21为配置值，不证明实际编译器是1.21：Go toolchain自动选择可能改变实际版本。原版对照使用两个模块共同声明的go1.23.4，额外记录历史CI配置差异，不将旧版本作为生产推荐。C02目标Go1.27.5，官方发行元数据见环境文档，真实运行尚未验证。

## 2. 单变量分组与执行顺序（未来授权后）
|组|固定输入|唯一差异|目的|
|---|---|---|---|
|A 原版对照|固定beta、原mod/sum、原replace|精确Go1.23.4|建立两模块原版构建/测试基线|
|B 工具链隔离|与A完全相同字节、依赖选择与参数|精确Go1.27.5|判断新编译器能否使用原版模块|
|C 最小声明候选|B通过后单独工作树|两模块toolchain声明及未来CI setup-go版本|验证声明和实际版本一致|
|D 必要例外|仅C或B存在可证明阻塞|经另行审查的一项必要最小变更|隔离原因；未经批准不实施|
A/B是必须的单变量比较，C为候选，D不是自动授权。保留原Go语言版本声明作为首选，因为toolchain版本不等于语言最低版本；只有工具链/模块规则确有必要才提出提高go指令，并记录语言语义影响。两个模块分别处理，不统一改写go指令。若保留旧go指令无法满足实际模块规则，先STOP并提交变更理由；不得静默运行tidy使声明或依赖改变。
未来分离源码工作树、每组缓存与输出目录，固定PATH/GOROOT，GOTOOLCHAIN=local避免自动下载/切换，GOWORK=off避免共享workspace影响；显式记录GOFLAGS、GOOS、GOARCH、CGO_ENABLED和实际go version/go env。按原CI使用CGO_ENABLED=0、Linux原生目标和原链接参数；UPX压缩和发行不属于C02执行默认范围。测试与构建只在隔离验证环境，不连接生产节点、不用实际用户数据库、不运行安装脚本。不能将跨编译替代ARM64真实运行，运行需另行授权范围明确。

## 3. 双模块依赖规则
根与x单独解析、校验、测试；根保留replace ./x，不因x单独测试通过即认定根兼容。原根/x的quic-go0.48.2、smux1.5.31、core0.3.1、x/net0.33.0；gopsutil/v3 3.24.5；x/crypto分别0.38.0/0.31.0，x/sys分别0.33.0/0.28.0（声明值，不代表实际MVS选择）。维持原声明与各组实际选定图，比较每模块的选定版本和本地替换；不得将两个独立module的依赖列表强行统一。GOST3.1.0以及本地x0.5.3不升级；目标GOST3.3.3/core0.6.1/x0.28.1仍为C03研究候选。
未来获批执行时依赖来源走明确授权的可信代理与校验数据库，保留GOSUMDB校验和原go.sum，不使用禁用校验的变通方式。原版对照/目标组分别记录模块清单、依赖图、下载校验与go mod verify、两模块测试及构建日志，优先readonly；若工具要求修改mod/sum，隔离记录候选diff并暂停。不得使用go get -u或自动升级传递依赖。历史依赖安全问题需独立防御性审查；不以历史Go版本对照为生产上线依据。

## 4. 最小变更白名单（拟议，不执行）
一级候选仅go-gost/go.mod、go-gost/x/go.mod中的toolchain行；原go指令、模块名、replace及require列表保持。未来CI版本一致性候选仅.github/workflows/docker-build.yml setup-go版本，保留触发/发布等原契约，不在C02自动触发有发行权限的现有工作流。初始试验A/B要求源码零变更；C只在隔离工作树，CI差异可作为待审查提案，不先推main。go.sum变化、go指令变化、依赖版本、任何Go业务源码、Java/前端/App、数据库、Docker/安装脚本、工作流其他行均非默认允许，必要性必须另行批准。不要为通过构建而删除原功能或测试。

## 5. 分阶段门禁
P0 恢复固定基线与两台机器资格；P1 官方归档及SHA-256校验；P2 A组两模块基线；P3 B组同输入单变量对照；P4 C候选最小声明评审；P5 回归/证据及回退审查。任一组失败、缺失可比证据或越界变更，停止后续并保留日志，不自动推进C03；如A本身失败则不能给B作可比PASS。详见验收文档。P0-P5仅设计标签，不替代V门禁。
