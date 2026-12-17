# C02-P02-F02-E01 — 独立校验候选实施验证

2026-12-17；维护者正式接受 F02 限定研究并批准 E01。父 b68aed264591d9ecc8cddc09f0c1064d06fc1a5b / e1c4c5b8055ea330f9e368b36ea2af46d6107c77。状态 BLOCKED / F-BASE / REVIEW_PENDING。仅两架构隔离 A-F02 候选，Go1.23.4，默认 vet，正常 GOSUMDB，readonly；A0/A-F01 与主线业务源码不变，B/C03–C09 未启动。GitHub App Only，不恢复 CLI 持久登录、不使用 PAT、不扩大权限；连接器与公开 API 读回不等于独立 App 认证，后者仍 NOT_RUN。

## V01 环境与历史恢复（PASS）
SentinelX 稳定 host ID：amd64-workspace host_0d66b1f157dc996d；arm64-dev-a host_7a177368a029109d。两机实际架构 amd64/arm64，工作区 rw，可用磁盘 997407440896 / 57295372288 字节，可用内存约15248 / 23045 MiB。初次只读命令组合因 uname 不在允许列表被拒，未执行；改用已允许的只读文件检查及 Python 原生 platform.machine()，未调整权限，实际门禁完整执行。父 main Commit/Tree 两机独立公开 API 确认。
Go1.23.4 归档分别 SHA-256 6924efde5de86fe277676e929dc9917d466efa02fb934197bc2eba35d5680971 / 16e5017863a7f6071363782b1b8042eb12c6ca4f4cd71528b2123f0a1275b13e，匹配 P01；已安装 go 可执行文件字节匹配对应归档成员，实际 go version 匹配。非整个已安装工具链重新逐文件哈希。
两机原 A0（C02-P02/A/source）与 A-F01（C02-P02-F01/A-F01/source）各809/809 跟踪文件 Git Blob、SHA-256、执行位与既有清单匹配；A0 clean，A-F01 仅 main.go 候选。原 A0 root fail 与 A-F01 x fail 日志摘要不变。新目录 C02-P02-F02/A-F02/{source,logs,artifacts,buildcache,tmp,gopath,modcache,probe,probe-cache,probe-gopath,probe-buildcache} 隔离创建；仅复制 A-F01 并增加批准的 x/go.sum 一条记录。

## V02 候选与真实校验（PASS）
两机候选809/809 文件、模式、两处批准差异匹配。main.go Blob a41a9a25559172f4456eb0dc62cffc00cf3d96e9 / SHA-256 a264e74060cc12f7ab5cb93866b6ec1a2a30503dd2e46d1242cc637609473304；x/go.sum Blob 2e088f654e3f4f6b5d495788f2bc3e8ba1bbd67f / SHA-256 608c5291880f10f6a1a42466606dcf7f37ff9f896c23588c737b60830159da9f，38076字节408唯一记录。两 go.mod、根 sum 及其余807文件不变。candidate.diff 1548字节，双机 SHA-256 6a8d08f5b5e3cd7a27f172ce04bf2dcb2b59754b7f8db81f3d4a63a196f45cf8。
在项目外独立探针 module、新空缓存中用 Go1.23.4 go mod download -json github.com/shirou/gopsutil/v3@v3.24.5；GOENV=off、GOTOOLCHAIN=local、GOWORK=off、GOFLAGS=-mod=readonly、CGO_ENABLED=0、GOPROXY=https://proxy.golang.org、GOSUMDB=sum.golang.org、GONOSUMDB/GOPRIVATE/GONOPROXY空，无绕过。双机退出0（0.41s/0.25s），SumDB lookup 缓存存在，原生 Go 校验实际成功；Sum h1:i0t8kL+kQTvpAYToeuiVk3TgDeKOFioZO3Ztz/iZ9pI=，GoModSum h1:bsoOS1aStSs9ErQ1WWfxllSeS1K5D+U30r2NfcubMVk=。探针日志双机952字节 SHA-256 4b885b3dbe1bcc5272e014921a0cf46da8bee05f31a915d16b3f99ffe5a9b5d4。该结果补充固定版本原生 Go 校验证据，不是独立实现透明日志验证，也不是全依赖闭包验证。原 P01 A/modcache 使用独立副本复制到新工作区，未覆盖共享缓存；根/x 同固定环境使用候选专属缓存。

## V03 根模块实际测试（PASS，限定）
两机实际执行 go test -p 4 -count=1 -timeout=90s -json ./...（外层300s）；保留默认 vet，固定 readonly。AMD64 工具自动转同一运行后台，后续读取完成通知确认真实退出0，未重跑。ARM64 退出0。各1 package skip / no test files，真实测试0；不是业务测试通过。
|架构|退出码|秒|字节|SHA-256|
|---|---:|---:|---:|---|
|AMD64|0|67.84|357|1d3095b86f0973dbd0f55ca8d1c3fdcb8211fcdcbd467f1af58e739cb959af91|
|ARM64|0|36.87|357|670ee89683d58b6c1132a126bdf25ed72adf5b6e8e4a5862b85a85740295639d|

## V04 独立 x 模块实际测试（FAIL，STOP）
V03 两机通过后，x 同参数实测。AMD64退出1/0.87s，ARM64退出1/0.32s。双机267字节，SHA-256 c7cff3e18d4aec5977f9bd28bdc37d0a81f0f7f81e26eea09b8faea472e64f60；无包测试事件、实际测试0。新诊断为 gopsutil/v3@v3.24.5/cpu/cpu_linux.go:14:2 缺少 github.com/tklauser/go-sysconf 的 go.sum 记录。原 E01 825字节失败日志不变。不得将当前缺失消除视为完整 x 通过。未执行错误提示 go get、未补写任何第二条摘要、未改 go.mod、未升级依赖、未重试测试。
STOP 后只读记录：固定 gopsutil go.mod require go-sysconf v0.3.12，numcpus v0.6.1 indirect；根 go.mod 均有相同版本 indirect，根 sum 均有内容与 go.mod 两条记录，原 x go.mod、x go.sum 均无两项。go-sysconf 是实际阻塞；numcpus 为静态潜在后续缺失，不宣称已动态失败或已验证闭包。不自动复制根 sum、不执行 tidy。建议下一阶段只读研究固定版本完整传递依赖闭包、独立模块声明与最小一致性修复方案，待维护者授权。新修复不得自动执行。

## STOP 后证据保全
两机再次逐文件核对 A0、A-F01、A-F02 各809/809 Git Blob/SHA-256/执行位与预期匹配，状态分别 clean、仅 main.go、仅 main.go 与 x/go.sum；artifacts 均空。A0 根失败日志 SHA-256 AMD64 dcad39cfe4b5c42b9f2b4693ab09676b197f7cabf8a207c360f6932a0d18f303、ARM64 659b6a510f6cc3b934a9b08b79e9cb3c2088563490548dbbb1b99bafc6774453；A-F01 x 失败日志双机 c36f8883e006759da83785a35907f540ea309d11cd6f819def4fdd3225cdf9a8，均保持。A-F02 原始日志与 result JSON、diff 保留于其 logs；未删除候选。停止后只读核验不等于 V06 通过。V05/V06 NOT_RUN。
F02-E01 3 PASS/1 FAIL/2 NOT_RUN；原 F01-E01 3 PASS/1 FAIL/2 NOT_RUN；原 G02 4 PASS/1 PARTIAL/1 FAIL/10 NOT_RUN（原 G02-06 FAIL），V01–22 全 NOT_RUN，RK01–12 OPEN；C01 LIMITED_ACCEPT_STATIC_REVIEW，全部历史证据/编号、4/4工具链、4/4样本、12/12依赖、381声明/13断言、23 F04候选保留。父 F02 325/325 Tree、835/835 历史未改引用与文档摘要历史证据保留。仅新增结果 Markdown、追加 PROJECT_CONTEXT，原子提交 [skip ci] 并独立远端 Tree、文件引用及本轮文档 SHA-256/Git Blob 核验；不提交业务源码、不部署、不发布。
