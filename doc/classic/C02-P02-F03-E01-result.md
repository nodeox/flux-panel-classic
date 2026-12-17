# C02-P02-F03-E01 — 独立 A-F03 候选实施验证

2026-12-17；维护者接受 F03 LIMITED_STATIC_RESEARCH，批准独立 E01。恢复 main 9d9ca0d64c48b769490b0a9f3bb3e85dcc8bfe60 / 5ae5af57b88252abf036ab0784fd52416d94b75e。E01 BLOCKED / F-BASE / REVIEW_PENDING。严格按 F03-V01–06：V01–02 PASS，V03 FAIL，V04–06 NOT_RUN。任何失败立即 STOP。原 P02、F01-E01、F02-E01 阻塞不改写。

## 1. 环境与候选隔离（V01 PASS）

SentinelX host_0d66b1f157dc996d / amd64-workspace / us-workspace，x86_64 Linux 6.8.0-48-generic；host_7a177368a029109d / arm64-dev-a / ubuntu，aarch64 Linux 7.3.0-1008-oracle；agent 0.23.64，均在线 operational。可用磁盘约996.48GB / 56.12GB，MemAvailable 15601624 / 23575516 kB；两机独立公开 API 核验恢复 Commit/Tree 一致。Go version 实际 go1.23.4 linux/amd64、linux/arm64。固定归档 SHA-256 重算：AMD64 6924efde5de86fe277676e929dc9917d466efa02fb934197bc2eba35d5680971、ARM64 16e5017863a7f6071363782b1b8042eb12c6ca4f4cd71528b2123f0a1275b13e。A0/A-F01/A-F02 每台809×3字节、Git Blob、模式及文件集合一致（双机4854），历史失败与模块日志摘要一致；A-F03 原先不存在。新建 /srv/sentinelx-workspace/projects/flux-panel-classic/C02-P02-F03/A-F03/source，cp -a --reflink=auto 独立复制 A-F02 与原P01/A/modcache (452M)，专属缓存与空探针缓存；新副本非原文件同 inode，复制后809/809核验。不覆盖历史目录。

## 2. 固定候选及独立原生校验（V02 PASS）

仅相对 A-F02 修改 go-gost/x/go.mod +2 indirect、go-gost/x/go.sum +4，保留原两行日志候选及 gopsutil 单条补录。固定三文件：

|文件|Git Blob|SHA-256|
|---|---|---|
|go-gost/main.go|a41a9a25559172f4456eb0dc62cffc00cf3d96e9|a264e74060cc12f7ab5cb93866b6ec1a2a30503dd2e46d1242cc637609473304|
|go-gost/x/go.mod (5764 B)|c4b9523a751d6449f69a188189a7fd05f5adbb04|538520681874b996beee107e4b6a2b7e2911af479eceb73019712b17ac50a21b|
|go-gost/x/go.sum (38430 B, 412行)|6ec24402ef399ef23203bd4443622bb5587c4a99|1b9177f7bc48fd88b28622929129947d480f745dd95a6ac8cef13a4d60806d8d|

双机内存构造先核验固定摘要，再写候选；806其他文件与 A0 一致，双机 candidate.diff SHA-256 f1ed427e4aaa637fc2ffe899cd1e5281621a2abb16c4ddc0c7a6c249d96c54ce。实际命令（固定 Go binary，工作目录 A-F03/probe）：go mod download -json github.com/tklauser/go-sysconf@v0.3.12 github.com/tklauser/numcpus@v0.6.1；两机均退出0，空探针缓存，正常 GOSUMDB。两个模块的 Sum/GoModSum、ZIP/.mod SHA-256 均与 F03 归档一致，SumDB lookup 文件实际存在。1898字节日志 SHA-256 54c154bcbe73e5a7700a81636ac66c3716e9754cd0c71f0b16792c26ea273984。Go 原生校验 PASS；未独立手工验证签名/包含证明，不宣称独立透明日志审计。探针与候选模块缓存分离。

环境：清除继承 GO*（含外部 toolchain 设置）与 CGO_ENABLED，GOENV=off、GOTOOLCHAIN=local、GOWORK=off、GOFLAGS=-mod=readonly、CGO_ENABLED=0、GOPROXY=https://proxy.golang.org、GOSUMDB=sum.golang.org、GONOSUMDB/GOPRIVATE/GONOPROXY 空；专属 GOPATH/GOMODCACHE/GOCACHE/GOTMPDIR；无 -vet=off。每命令 stdout/stderr 分开落盘，真实退出码及上下文 JSON，外层超时300s（探针180s）。

## 3. V03 原生图及包解析（FAIL）

按双机成对门禁先根再 x。根三条命令全部实际退出0，无 stderr。根 go list -m -json all 244对象，按 Path、Version、Main、Replace.Path/Version 与各自历史逐项对比，增删/版本或 replace 选择变化均0；模块图1144唯一原生边，双机一致；go list -deps -test -json ./... 两机各771对象/771唯一导入路径，188标准库、98模块（97带版本）、0 ForTest 变体，无 Error/DepsErrors/Incomplete。包解析不是编译或运行验证。

|命令（Go1.23.4）|AMD64退出|ARM64退出|stdout SHA-256|
|---|---:|---:|---|
|根 list -m -json all|0|0|6c7ac5f4bdf353da86c8a68335c809ec42bc3d4a1322bdf2409856589e30c6ba|
|根 mod graph|0|0|ff0bbc48694b7dd93c9a15e22d02e6cb70f68dfb9fdc0c7cecd873cc271ed609|
|根 list -deps -test -json ./...|0|0|AMD64 c4f758c78ccab2ef99c35aedd45c691e34fe734c564176f85ee258369f96c6cf / ARM64 9d9dd8677a3b305759ab20afa7966547e1e41b6078997b16a04dbae3b5e68ee4|
|独立 x list -m -json all|1|1|空|
|独立 x mod graph|NOT_RUN|NOT_RUN|—|
|独立 x list -deps -test -json ./...|NOT_RUN|NOT_RUN|—|

双机独立 x 第一条命令直接退出1，stdout 0，stderr 各159字节，SHA-256 5ccd8074692be82cec2febcf7eec569dc92ad636dd2255e73194a1fbace74e7b，原诊断：

```text
go: github.com/danieljoos/wincred@v1.2.0 requires
	golang.org/x/sys@v0.8.0: missing go.sum entry for go.mod file; to add it:
	go mod download golang.org/x/sys
```

不执行提示命令。根原 go.sum 有 v0.8.0/go.mod，独立 x 仅有 v0.28.0 的相关两条（针对这两个版本的检查），候选仍无 v0.8.0/go.mod。新缺失是较低历史版本的 .mod 记录；静态选中版本清单及 Linux 导入闭包不能代表原生模块图对各版本元数据的实际读取需求。不能据此断定只有这一条缺失；x 229对象的本轮实际选择集合未知，未证明选择不漂移；x 图、包加载、静态扫描对照均不可完成。保留历史 x229选择证据与 F03 静态研究限定，不将本轮失败推断为依赖升级必要性。

## 4. STOP、证据保全及决策

|门禁|AMD64|ARM64|
|---|---|---|
|F03-V01|PASS|PASS|
|F03-V02|PASS|PASS|
|F03-V03|FAIL|FAIL|
|F03-V04|NOT_RUN|NOT_RUN|
|F03-V05|NOT_RUN|NOT_RUN|
|F03-V06|NOT_RUN|NOT_RUN|

STOP 后仅为保全进行只读核验，不冒充完整 V06。四套工作树双机各809/809，合计6472/6472；A0 clean；A-F01仅 main.go；A-F02仅 main.go+x/go.sum；A-F03仅 main.go+x/go.mod+x/go.sum。A0 root失败 AMD64 dcad39cfe4b5c42b9f2b4693ab09676b197f7cabf8a207c360f6932a0d18f303、ARM64 659b6a510f6cc3b934a9b08b79e9cb3c2088563490548dbbb1b99bafc6774453；A-F01 x 双机 c36f8883e006759da83785a35907f540ea309d11cd6f819def4fdd3225cdf9a8；A-F02 x 双机 c7cff3e18d4aec5977f9bd28bdc37d0a81f0f7f81e26eea09b8faea472e64f60。历史 root/x modules 7012de940ca571e7b1a1850cbba417b678a96162c6ae3b96b6281429c87a0bbc / b13d572733dd14afb99d828cc77782c0cb21ce50934b5936ca697e52a73eb53e；download ec4a920a498280909a6741b7d776ed392cb1fd1331ec4fe1a5efe2d9903311bd / de05e0a308671232c0155da217cb02e786ddbb7abf43696d8421a06004115a97；均不变。新日志五命令的 stdout/stderr 字节数及 SHA-256 与记录一致；根 stdout 长度97406/84289/3316948(AMD64依赖)/3313218(ARM64依赖)，其他成功 stderr 空；x failure保留。双机 A-F03/artifacts 空；日志位置 A-F03/logs/{candidate.diff,V02-sumdb.*,V03-root-modules.*,V03-root-graph.*,V03-root-deps.*,V03-x-modules.*}。未运行测试/构建、未补摘要或 tidy/go get、未升级、未部署发布、不启动B/C03；候选源码不提交 main。

原 G02-06 FAIL、G02 4 PASS/1 PARTIAL/1 FAIL/10 NOT_RUN，原V01–22 NOT_RUN、RK01–12 OPEN、全部历史失败不变。F03-E01 2 PASS/1 FAIL/3 NOT_RUN，等待维护者审查。建议下一独立 F04 仅静态研究完整版本节点及原生 MVS 元数据校验闭包，区分已选版本、较低声明版本、剪枝边界、go.mod 校验需求与源 ZIP 需求；形成一次性证据矩阵与最小方案，不进行下一条试错；未授权任何实施。GitHub App Only，不启用 gh 持久登录、PAT 或扩权；连接器归档与 SentinelX 独立公开 API 完整 Tree 核验分开，独立 App 认证 NOT_RUN。
