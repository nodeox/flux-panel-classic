# Flux Panel Classic — 项目治理

日期：2026-12-16。状态：C01 DRAFT / LIMITED_STATIC_RESEARCH，待维护者审查；未授权业务代码修改、构建、部署或发布。

## 唯一源码基线
- 仓库：nodeox/flux-panel-classic，Public，Apache-2.0；唯一开发主线 main。
- 上游：https://github.com/bqlpfy/flux-panel/tree/beta
- 2.0.7-beta：Commit 761db1844d2ff6ea14cadc01a813966f9e857542，Tree 2b7add9e002b4304f24397b34cfd570115b5d74b。
- 旧 main 不作为合并或开发依据；不引入其他重构项目代码。
- 本文档提交后 main 可以增加纯研究文档，但上述源码基线保持固定。

## 不变量
保留原目录、前端与移动端、Spring Boot 后端、SQLite 数据、API/DTO、节点通讯与转发语义、安装入口、Compose IPv4/IPv6、服务与持久卷。只允许经过证据支持的 Go/GOST/必要依赖升级和最小 Bug 修复；不重构、不增加产品功能、不改变部署操作。发布资产仓库与镜像归属必须在单独批准的发布阶段调整，保持使用方式；不得向原作者镜像命名空间发布。保留原许可证及归属。

## 路线与门禁
C00 完成；C01 静态研究进行中；C02 Go 工具链；C03 GOST 三方适配；C04 依赖；C05 缺陷；C06 双架构；C07 业务兼容；C08 部署升级回退；C09 发行。C01 未接受之前不启动 C02。每阶段固定版本、记录证据与未验证项、维护者审查、文档提交、远端读回。PASS 仅适用于实际验证项；NOT_RUN 不可视为成功。禁止用动态测试结果的推测代替实际执行。

## 研究索引
- [C01 源码与依赖研究](doc/classic/C01-source-study.md)
- [C01 缺陷与升级验收矩阵](doc/classic/C01-upgrade-validation.md)


## 2026-12-16 C01-F01 更新（优先于前述状态）
维护者已接受 C01 限定静态成果，恢复基线 b271c43d505b42be580be351969cd53be421e295 / 87f34e7292ab74593d9a7c68c680566961ae9e68。C01-F01 本轮研究归档，状态 DRAFT / LIMITED_STATIC_RESEARCH / REVIEW_PENDING，不等于 C01 退出或 C02 授权。原始 beta 761db1844d2ff6ea14cadc01a813966f9e857542 不变。X01-X28 全部三方文本/Blob 对照，根模块7项映射，API/SQLite/节点契约和11个历史补丁补证；22项V01-V22全部NOT_RUN。工作机系统盘100%，仅远端只读研究，不清盘。研究归档跳过CI；不构建、不部署、不发布。公开文档仅记录防御性兼容性摘要，不公开具体可利用缺陷细节。下一步由维护者审查未闭合项，不自动启动C02。

- [C01-F01 定制差异矩阵](doc/classic/C01-F01-gost-delta.md)
- [C01-F01 业务兼容契约](doc/classic/C01-F01-contracts.md)
- [C01-F01 历史缺陷与退出门禁](doc/classic/C01-F01-history-gates.md)


## 2026-12-16 C01-F02 更新（当前状态优先）
维护者接受 F01，父归档 f07b5feec288d3fb2dfa65cf8b1ea1866f16805b / bd0ac03e86d453638d64168fdd89243ef875b60f。F02 仅补证 K01-K06、A01、历史归属与关键补丁，保留 X01-X28/R01-R07/V01-V22。状态 DRAFT / LIMITED_EXIT_CANDIDATE / REVIEW_PENDING，有限静态研究可提交维护者审查，不代表完全退出或授权C02。V01-V22 全部 NOT_RUN。原始 beta 761db1844d2ff6ea14cadc01a813966f9e857542 保持；不改变业务代码、架构、部署、发行。工作机91%、约5.4GB可用，仅远端读取，无清理。公开研究仅防御性摘要。若维护者接受有限退出，仍需单独批准 C02，并在执行前完成真实构建环境与验证门禁；否则仅定向补证未闭合项。

- [F02 API/节点/SQLite](doc/classic/C01-F02-contract-closure.md)
- [F02 目标接口与资源生命周期](doc/classic/C01-F02-lifecycle.md)
- [F02 历史与有限退出评估](doc/classic/C01-F02-exit-review.md)


## 2026-12-16 C01-F03 更新（当前决策优先）
维护者要求保留F02现状，暂不退出C01；F02父归档 351a51f87d0209e8e589a0309d949174e3f638a6 / a9d6264edf1aa2db1c98c3dfff9e4c7a3f44ced8。F03仅定向静态补证，不重做X01-X28/R01-R07。C01仍DRAFT，F02 LIMITED_EXIT_CANDIDATE历史保留但未接受退出；F03 LIMITED_STATIC_SUPPLEMENT / REVIEW_PENDING。原始beta 761db1844d2ff6ea14cadc01a813966f9e857542 不变。V01-V22全部NOT_RUN，C02 NOT_AUTHORIZED。不修改业务源码、不清理服务器、不构建、不部署、不发布。工作机86%、约8.1GB可用，采用远端只读研究。新增前端调用/实体字段对照、381个上游测试声明与13个选定断言范围、两个历史补丁补证；未证明全量语义等价。公开文档仅防御性摘要，不公开可利用缺陷细节。待维护者审查，不自动退出或启动下一阶段。

- [F03 跨端与持久化静态补证](doc/classic/C01-F03-cross-layer.md)
- [F03 上游测试与生命周期契约](doc/classic/C01-F03-upstream-tests.md)
- [F03 历史补丁与开放项](doc/classic/C01-F03-open-items.md)


## 2026-12-16 C01-F04 更新（当前状态优先）
维护者接受F03限定成果，父归档 bef46984cee65ce2bb735cd09651d01a542c7814 / ba6cc124b269eec92f0e6d593be2c40046c1d9bd。F04最终定向静态补证，状态 DRAFT / FINAL_TARGETED_STATIC_SUPPLEMENT / REVIEW_PENDING；不自动退出C01，C02 NOT_AUTHORIZED。保留原始beta 761db1844d2ff6ea14cadc01a813966f9e857542、全部历史编号、381测试声明、13断言证据、V01-V22全NOT_RUN。新增目标接口调用锚点、统计初始化差异、类型与查询投影、资源归属及历史祖先链证据；无构建、部署、发布、清盘或业务源码修改。工作机78%、约13GB可用，仍远端只读研究。只归档防御性兼容设计，不披露可利用缺陷细节。静态研究未替代运行验证，等待维护者决定后续阶段。

- [F04 接口、计量与资源归属](doc/classic/C01-F04-engine-contract.md)
- [F04 DTO/ORM 类型契约](doc/classic/C01-F04-type-contract.md)
- [F04 历史追踪与开放项](doc/classic/C01-F04-trace-review.md)


## 2026-12-16 C01 综合审查（当前状态优先）
维护者接受F04限定研究成果，父归档 fca07d74f5827db77195746cabea36466c475455 / bae77e7305dfa0a4c53b7004560445912c20e93a。本轮仅综合已有研究文档，不新增业务源码研究。状态 C01 DRAFT / CONSOLIDATED_STATIC_REVIEW / REVIEW_PENDING；有限退出仅建议，未批准，C02 NOT_AUTHORIZED。原始beta 761db1844d2ff6ea14cadc01a813966f9e857542 / 2b7add9e002b4304f24397b34cfd570115b5d74b 为唯一源码基线。保留X01-X28、R01-R07、K01-K06、A01、L01-L08、S01-S06、B01-B05、E01-E02、F03全部标签、23项F04候选、381声明、13断言、V01-V22全NOT_RUN。新增12条统一约束U、12项风险RK、15个历史证据索引EV及完整V门禁追踪；均为研究整理，不冻结实施方案。原始809文件、全部14历史研究Markdown不变，仅更新治理及新增4文档；不清盘、不构建、不部署、不发布、不修改业务代码、不启动C02。工作机78%、13GB可用，不代表具备执行资格。等待维护者对有限退出和下一阶段分别授权。

- [C01 综合统一约束](doc/classic/C01-review-constraints.md)
- [C01 综合风险与验收矩阵](doc/classic/C01-review-risk-matrix.md)
- [C01 综合证据索引](doc/classic/C01-review-evidence-index.md)
- [C01 阶段退出审查](doc/classic/C01-review-exit-report.md)


## 2026-12-16 C01 正式限定退出决定（当前权威状态）
维护者已正式批准 C01 LIMITED_ACCEPT_STATIC_REVIEW；决策依据 main 3b6aed98dd1634fad72e6b25b66ba455e7b65c95 / 54cbe8566de790e26000ed6b873e353b79991f5d，原始源码仍为 761db1844d2ff6ea14cadc01a813966f9e857542 / 2b7add9e002b4304f24397b34cfd570115b5d74b。此决定仅结束C01限定静态研究审查，不代表产品兼容、实现冻结、风险关闭或运行验收。接受U01-U12、RK01-RK12（全部OPEN）、EV01-EV15（父归档固定索引）；保留全部历史编号、F04的23候选、24上游测试文件381声明、13选定断言及全部PARTIAL、DESIGN_ONLY、STATIC_LIMITED、OUT_OF_SCOPE和V01-V22全部NOT_RUN。C02 NOT_AUTHORIZED（包括方案设计及实际执行），C03-C09未启动；下一步需维护者独立授权。仅追加本治理段及正式决定Markdown，其他18历史研究文档和809原始文件保持，不修改业务源码、不构建、不部署、不发布。此前DRAFT和REVIEW_PENDING文字作为历史记录保留，阶段决策以本段为准。

- [C01 正式限定退出决定](doc/classic/C01-acceptance-decision.md)


## 2026-12-16 C02 方案设计（当前权威状态）
维护者接受C01正式决策归档 4508f6be609e158803ee806985febe7319c334cc / a23b13b263cfdd26ff247da214739fecca8a3cf4，独立批准C02 Go1.27.5工具链升级实施方案设计。C01保持LIMITED_ACCEPT_STATIC_REVIEW；C02 DRAFT / IMPLEMENTATION_PLAN / REVIEW_PENDING / EXECUTION_NOT_AUTHORIZED，C03-C09未启动。原始beta 761db1844d2ff6ea14cadc01a813966f9e857542 / 2b7add9e002b4304f24397b34cfd570115b5d74b 固定；全部历史证据、U01-U12、RK01-RK12 OPEN、EV01-EV15、F04 23候选、381声明/13断言、全部PARTIAL及V01-V22全NOT_RUN保留。C02只设计原版Go1.23.4对照及Go1.27.5单变量试验、双模块与本地replace、依赖完整性、双架构验证和失败/回退门禁，不提前升GOST/core/x或其他依赖。新AMD64工作区已接替旧机器；独立ARM64候选在线，两端Go PATH未发现，环境未获执行资格。只读环境/官方发行元数据核验，未安装、下载工具链归档、修改权限、构建、测试、部署、发布或修改业务源码；GitHub CLI未登录，使用公开API远端核验及GitHub连接工具归档。仅新增3份方案Markdown并追加本治理。实际执行必须另获明确授权。

- [C02 实施方案](doc/classic/C02-toolchain-plan.md)
- [C02 环境与工具链证据](doc/classic/C02-environment-evidence.md)
- [C02 验收及回退门禁](doc/classic/C02-validation-gates.md)


## 2026-12-17 C02-P01 双架构环境准备与 GitHub App Only（当前状态优先）
维护者批准C02方案及P01限定环境准备，父归档 5001a66d845cca321eb61c31aa3d23056a2621c9 / 01e570def6322bdc09023c4b2e442c31ed9db3e4；正式采用GitHub App Only，不恢复gh持久登录、不使用个人PAT。连接器授权可用与真实独立App认证分开记录；本轮未独立验证App认证，不将公开API读取当作App认证。新AMD64工作区rw已恢复（维护者12/12验收，未重复）；两台机器现均确认rw。P01 LIMITED_PASS / REVIEW_PENDING，四归档实际SHA-256/版本4/4，隔离单依赖下载校验4/4；G02-03 PASS（仅工具链完整性），G02-02 PARTIAL（环境实证已取得，完整资格仍需后续确认），其余14 G02 NOT_RUN，22原V全NOT_RUN。C01 LIMITED_ACCEPT_STATIC_REVIEW，全部历史证据、U01-U12、RK01-RK12 OPEN、EV01-EV15、23 F04、381声明/13断言及全部PARTIAL保留；C02仅P01授权，项目构建测试、模块解析及源码/CI修改仍NOT_AUTHORIZED，C03-C09未启动。未覆盖系统Go、扩大权限、清理共享服务器、构建、部署或发布。详见[P01环境证据及状态覆盖表](doc/classic/C02-P01-environment-result.md)。归档使用已授权GitHub接口；SentinelX独立公开API核验，计算文档SHA-256/Git Blob及完整树对象，保留清单和覆盖率；工具上限采用分批/断点，不降验收。


## 2026-12-17 C02-P02 A组原版对照（当前状态优先）
维护者批准P02，接受P01 LIMITED_PASS，父归档 445fee67100963a5028f9303aba789ee92e776fd / 80c746343f1f3f2f9345c9dbb954638f8e8c7ef8。GitHub App Only，独立App认证NOT_RUN（不混同连接器及公开API）；两机Go1.23.4固定beta恢复、源码Blob字节809/809各自通过，根/x依赖解析、下载、verify共12/12通过；根模块244选定条目/x229，下载记录135/119，双机对应日志摘要一致。A组根模块go test在双机均因原版main.go:112/117的fmt.Println格式化检查失败；ARM64退出1，AMD64工具返回未提供退出码但落盘JSON fail及同诊断明确。按STOP门禁未运行x测试、未执行正式构建、未启动B或C03。P02 BLOCKED / F-BASE / REVIEW_PENDING，G02-01/03/04/05 PASS，G02-02 PARTIAL，G02-06 FAIL，G02-07~16 NOT_RUN；原22 V仍NOT_RUN，12 RK OPEN，全部历史编号及P01证据保留。源文件前后两机809/809 SHA-256一致，无改动或依赖升级；不自动修复、不关闭vet、不部署、不发布。后续必须独立审查原版失败处置。详见[C02-P02 原版对照结果](doc/classic/C02-P02-baseline-result.md)。


## 2026-12-17 C02-P02-F01 原版日志阻塞最小修复方案（当前状态优先）
维护者接受P02阻塞成果，批准F01仅静态方案研究；父归档 7ddb41e1410ccd42057235e72a7e1f4c57afb288 / fa8de80270eac2bb48aae398551e1390ce4811ed。F01 DRAFT / MINIMAL_FIX_PLAN / REVIEW_PENDING / EXECUTION_NOT_AUTHORIZED；P02仍BLOCKED / F-BASE。原版main.go固定Blob 2d0800c5f52c1455091d4c23130d395e4016092c，两机只读核对112/117及Go1.23.4 fmt语义，建议仅两处Println改Printf，117补换行。假设候选仅内存计算，未写入源码；具体实施、独立A-F01候选测试及构建须另行批准，不自动启动B/C/C03。保留双机809/809、12/12依赖、G02-06 FAIL、4 PASS/1 PARTIAL/1 FAIL/10 NOT_RUN、22原V NOT_RUN、12 RK OPEN及全部历史证据；P01 974/974、P02 325/325 Tree重算保留。GitHub App Only，独立App认证NOT_RUN，与连接器授权及公开API独立对象读回区分。不重复依赖验证、不关闭vet、不改源码、不构建、不部署、不发布。详见[C02-P02-F01 最小修复方案](doc/classic/C02-P02-F01-minimal-fix-plan.md)。


## 2026-12-17 C02-P02-F01-E01 独立候选验证（当前状态优先）
维护者批准E01两行候选实施，父归档 ce2910087be5cfb95ae61cf2a682e86d4ca99cb6 / 68fcd5a8e6caa64fcbd80139f47aaa61fe58540a。E01 BLOCKED / F-BASE / REVIEW_PENDING，F01-V01~03 PASS、V04 FAIL、V05~06 NOT_RUN；两机A-F01精确候选Blob a41a9a25559172f4456eb0dc62cffc00cf3d96e9，原版A0 809/809不变。根模块默认vet测试命令双机退出0（无测试文件）；独立x测试双机退出1，原x/go.sum缺gopsutil/v3 v3.24.5模块内容摘要，根sum有该记录；不执行go get、不补写sum、不构建、不关闭vet、不启动B/C03。原G02-06 FAIL，4 PASS/1 PARTIAL/1 FAIL/10 NOT_RUN及22原V NOT_RUN、12 RK OPEN、全部历史证据保持。两机稳定host ID与历史一致、主机显示名称/标签变化，通过原清单与失败日志确认连续性；不切换机器、不扩大权限。GitHub App Only，独立App认证NOT_RUN。仅提交Markdown，不提交候选业务源码。详见[E01结果](doc/classic/C02-P02-F01-E01-result.md)。


## 2026-12-17 C02-P02-F02 独立 x 模块依赖校验完整性专项（当前状态优先）
维护者正式接受 E01 限定成果，批准 F02 仅静态补证与最小方案设计；父归档 c4939cbf16cd29dbf20385149a0d60c3c6e93b2a / 424fc34bd5b8a8393b815df966a7ab38cf066ab5。F02 DRAFT / MINIMAL_CHECKSUM_FIX_PLAN / REVIEW_PENDING / EXECUTION_NOT_AUTHORIZED；P02/E01 原 BLOCKED / F-BASE 不变。SentinelX 两架构内存独立重算 gopsutil/v3 v3.24.5 ZIP 295 文件与 go.mod 的 h1 摘要一致，匹配根 sum 与 SumDB 文本记录（签名及包含证明 NOT_RUN）。显式 require 根136/x119、sum 471/407、共同392且0冲突；x 仅该固定版本缺内容摘要，完整传递闭包未证明。最小一条 sum 候选仅内存构造（Blob 2e088f654e3f4f6b5d495788f2bc3e8ba1bbd67f），不写入文件；F02-V01~06 全 NOT_RUN / NOT_AUTHORIZED。原 E01 3 PASS/1 FAIL/2 NOT_RUN、G02 4 PASS/1 PARTIAL/1 FAIL/10 NOT_RUN、22 原 V NOT_RUN、12 RK OPEN 及全部历史不变。GitHub App Only，独立 App 认证 NOT_RUN，不恢复 CLI 持久登录或 PAT；不修改源码、不补写 sum、不升级依赖、不执行构建测试、不启动 B/C03、不部署、不发布。父完整 Tree 325/325 重算，836 blob 引用；归档仅 Markdown。详见[F02 研究与最小修复方案](doc/classic/C02-P02-F02-checksum-plan.md)。


## 2026-12-17 C02-P02-F02-E01 独立候选实施验证（当前状态优先）
维护者接受 F02 并批准 E01，父归档 b68aed264591d9ecc8cddc09f0c1064d06fc1a5b / e1c4c5b8055ea330f9e368b36ea2af46d6107c77。F02-E01 BLOCKED / F-BASE / REVIEW_PENDING；F02-V01~03 PASS、V04 FAIL、V05~06 NOT_RUN。双机 Go1.23.4 原生 SumDB 独立探针实际退出0，固定 gopsutil/v3 v3.24.5 内容与 go.mod 摘要匹配；新 A-F02 仅原两行日志候选及已批准一条 x/go.sum，两个固定 Blob 匹配，根测试退出0（各无测试文件），x 测试双机退出1（267字节同日志），新阻塞 go-sysconf 缺校验；固定 gopsutil go.mod 和根模块显示 go-sysconf v0.3.12、numcpus v0.6.1，x 原声明及校验均无，numcpus 仅潜在缺失。STOP 后双机 A0/A-F01/A-F02 各809/809完整性匹配，原失败日志不变，无构建产物；未执行 go get/tidy、未补其他摘要、未修改 go.mod、未升级依赖。原 G02-06 FAIL、G02 4 PASS/1 PARTIAL/1 FAIL/10 NOT_RUN、22原 V NOT_RUN、12 RK OPEN及全部历史保留。GitHub App Only，独立 App 认证 NOT_RUN；仅提交 Markdown，不提交业务源码、不启动 B/C03、不部署、不发布。建议下一阶段限定静态研究完整传递依赖闭包及最小声明/校验一致性方案，待维护者批准。详见[E01 实测结果](doc/classic/C02-P02-F02-E01-result.md)。


## 2026-12-17 C02-P02-F03 独立 x 传递依赖闭包限定研究（当前状态优先）
维护者接受 F02-E01 限定成果，批准 F03 只读静态研究，父 aa05299d8921fdc7d4ad61c54a3e3f452abfd72a / f25742acf47bbb751848beb74156a9e0e846a03a。F03 LIMITED_STATIC_RESEARCH / REVIEW_PENDING / EXECUTION_NOT_AUTHORIZED；F02-E01 BLOCKED / F-BASE 保留。历史 Go1.23.4 根243/x228版本化选择，共同228、9版本差异；228固定选中版本 .mod 读取（154有摘要锚定、74公开代理未锚定，仅声明证据），1436原始声明边非原生剪枝图。双机 Linux CGO=0 静态扫描各204项目入口、686访问包路径、98外部模块、2389文件、5931/5934导入边、0未解析；非原生 loader 或动态验证。仅实际扫描到 go-sysconf v0.3.12、numcpus v0.6.1 缺显式声明及双摘要；两模块双机缓存 ZIP/.mod 重算一致，AMD64 SumDB文本匹配，签名/包含证明独立验证 NOT_RUN。建议相对 A-F02 仅 x/go.mod +2 indirect、x/go.sum +4，内存候选 Blob c4b9523a751d6449f69a188189a7fd05f5adbb04 / 6ec24402ef399ef23203bd4443622bb5587c4a99，未写入。F03-V01–06 全 NOT_RUN/NOT_AUTHORIZED；完整原生 MVS、包加载、测试构建待授权。双机 A0/A-F01/A-F02 各809/809、历史失败摘要不变。原 G02-06 FAIL、22原V NOT_RUN、12 RK OPEN、全部历史保留；不升级、不启动 B/C03、不部署发布。详见[F03 方案](doc/classic/C02-P02-F03-closure-plan.md)及[完整模块矩阵](doc/classic/C02-P02-F03-module-matrix.md)。GitHub App Only，独立 App 认证 NOT_RUN。


## 2026-12-17 C02-P02-F03-E01 独立候选实施验证（当前状态优先）
维护者接受 F03 限定研究并批准 E01，父 9d9ca0d64c48b769490b0a9f3bb3e85dcc8bfe60 / 5ae5af57b88252abf036ab0784fd52416d94b75e。F03-E01 BLOCKED / F-BASE / REVIEW_PENDING；F03-V01–02 PASS、V03 FAIL、V04–06 NOT_RUN。双机 A-F03 固定三文件摘要匹配，go-sysconf v0.3.12、numcpus v0.6.1 独立新缓存正常 SumDB 原生探针退出0，两模块 ZIP/.mod 与 Go h1 匹配；根原生选择244/244 无漂移、1144图边、771包对象，双机均退出0。独立 x 首条 go list -m -json all 双机退出1，缺 golang.org/x/sys v0.8.0/go.mod 记录（wincred v1.2.0 依赖），159字节同 stderr SHA-256 5ccd8074692be82cec2febcf7eec569dc92ad636dd2255e73194a1fbace74e7b。STOP；x 当前229对象选择未能取得，完整模块图/包解析/测试构建未验证；不自动补写或运行提示命令。四套工作树双机6472/6472，历史失败不变；原 G02-06 FAIL、22原V NOT_RUN、12 RK OPEN、全部历史保留。仅提交 Markdown，不提交候选业务源码、不升级、不启动B/C03、不部署、不发布。建议下一阶段 F04 独立静态研究全版本节点及元数据校验闭包，等待授权。GitHub App Only，独立 App 认证 NOT_RUN。详见[E01 实测结果](doc/classic/C02-P02-F03-E01-result.md)。


## 2026-12-17 C02-P02-F04 全版本模块图元数据校验闭包（当前状态优先）
维护者接受 F03-E01 限定成果，批准 F04 仅静态研究，父 2cf8bde1f1cc6f1c9b5e400dbce0a900b2ea6bc0 / 0fba20d47664cf824f9cbabef1de6cc9126e4bad。F04 LIMITED_STATIC_RESEARCH / MINIMAL_METADATA_FIX_PLAN / REVIEW_PENDING / EXECUTION_NOT_AUTHORIZED。固定 Go1.23.4 源码静态模型根原生历史图1144/1144边完全一致；A-F02 x947边、A-F03 x952边、版本选择与历史对比无漂移（静态，不是原生x通过）。根517/x478外部版本节点，合并518；展开根296/x260，305缓存 .mod 双机全匹配现有摘要锚点；146去重显式外部根 ZIP/Hash1 双机146/146匹配、17464文件条目、98856092字节。完整89条根/x sum差异与图元数据矩阵归档；A-F03 x 必需声明仅缺 x/sys v0.8.0及v0.11.0/go.mod，两版本固定 .mod 和根摘要、公开 proxy、SumDB 文本记录双机匹配（签名/包含证明独立验证 NOT_RUN）。建议仅内存候选 x/go.sum +2，414行、38589B，Blob eb32ccda9e3fdffaeaffaeb1c4b8030526c574be / SHA256 72a26d7b8a8ccb61058760e6a229337b0711d97aef6a825f1b930d4e225b5608；x/go.mod/main.go 保留固定候选。F04-V01–06 全 NOT_RUN/NOT_AUTHORIZED；真实 x 原生图/包加载、全图回退路径前缀校验需求及测试构建未证明。四历史工作树双机6472/6472前后一致，F03-E01 2 PASS/1 FAIL/3 NOT_RUN、原G02-06 FAIL、22原NOT_RUN、12 RK OPEN及全部历史保留。无Go命令、不写源码/mod/sum、不升级、不启动B/C03、不部署、不发布。GitHub App Only，独立App认证NOT_RUN。见[F04 方案](doc/classic/C02-P02-F04-metadata-closure-plan.md)、[节点矩阵1](doc/classic/C02-P02-F04-version-matrix-1.md)、[节点矩阵2](doc/classic/C02-P02-F04-version-matrix-2.md)、[差异与ZIP证据](doc/classic/C02-P02-F04-sum-and-zip-matrix.md)、[静态模型](doc/classic/C02-P02-F04-static-model.md)。


## C02-P02-F04-E01 (2026-12-18)
V01–04 PASS; V05 FAIL (x library build command -o, no main packages); V06 NOT_RUN. BLOCKED / BUILD_COMMAND_ERROR / REVIEW_PENDING. Root native builds both PASS; x tests 22 pass events each; original failures retained. See [result](doc/classic/C02-P02-F04-E01-result.md). No business source commit, B/C03, deployment or release. Await separate approval for corrected x build command.


## C02-P02-F04-E02 (2026-12-18)
LIMITED_CANDIDATE_PASS / REVIEW_PENDING. Corrected x library build (removed -o) native AMD64/ARM64 exit0; integrated 8090 file checks and 20 key log hashes PASS. Combined A-F04 candidate gates satisfied, E01 V05 FAIL/V06 NOT_RUN retained. See [result](doc/classic/C02-P02-F04-E02-result.md). No source changes or B/C03 authorization. Await maintainer acceptance.
