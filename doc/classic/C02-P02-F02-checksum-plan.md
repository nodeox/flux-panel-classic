# C02-P02-F02 — 独立 x 模块依赖校验完整性限定研究与最小修复方案

日期：2026-12-17。维护者正式接受 C02-P02-F01-E01 限定结果，批准 F02 仅固定版本校验补证与方案设计。
恢复父提交 c4939cbf16cd29dbf20385149a0d60c3c6e93b2a / Tree 424fc34bd5b8a8393b815df966a7ab38cf066ab5。
状态：F02 DRAFT / MINIMAL_CHECKSUM_FIX_PLAN / REVIEW_PENDING / EXECUTION_NOT_AUTHORIZED；P02/E01 原 BLOCKED / F-BASE 结论保持。C01 LIMITED_ACCEPT_STATIC_REVIEW。GitHub App Only，不恢复 CLI 持久登录、不使用 PAT、不扩大权限；独立 App 认证 NOT_RUN（连接器授权、SentinelX 公开 API 读回与认证不可混同）。

## 1. 固定基线与证据
SentinelX amd64-workspace 独立公开 API 核对 main 与指定 Commit/Tree；父完整递归树非截断、325/325 个目录树对象按 Git tree 序列化规则重算匹配（含根）、836 个 blob 引用、0 gitlink、1160 递归条目。树对象核验不等于逐个下载并重算所有历史 blob 的 SHA-256。本轮保留历史记录，不重跑历史动态验证。
四个固定原版模块文件经远端字节 SHA-256/Git Blob 重算，与 E01 四个 SHA-256 一致：

|文件|字节|Git Blob|SHA-256|
|---|---:|---|---|
|go-gost/go.mod|7155|153a546f25575e4749c9de2ef2e99f86b42043f7|513d860b92be0f969cede9c915bde95e477d55f8da3c9fc9382e707d8b5911e7|
|go-gost/go.sum|44150|3e8c09813f1ea907a43771f12a91c6f6ee7862bc|bc33d292fb087697fee4e0ed162f3a02304617f43ee6c26439f0fecd3649902c|
|go-gost/x/go.mod|5664|1d0e18b1a5c1063bc05afaa27a08bd79579f95be|930d478e38cf8000de2d9476f9d27fdeb19533bf68cd35d3088ccdb20ea2003a|
|go-gost/x/go.sum|37990|1c3081cb9e8e330b9f32bd709da59d74f5351be9|6cdd4dea183c61c9294bf6d4b83d99dce5ae45b0b483daf0401cb6efec17c8e5|

来源：固定父提交四个文件及 [E01 原报告](C02-P02-F01-E01-result.md)。x 明确 require github.com/shirou/gopsutil/v3 v3.24.5，根为同版本 indirect。原根 sum 两条均有，x 只有 go.mod 摘要。E01 双机 x 默认 vet 测试退出1、无实际测试事件，未执行 go get。

## 2. 固定版本独立内容核对
来源：https://sum.golang.org/lookup/github.com/shirou/gopsutil/v3@v3.24.5 （记录26490429）；https://proxy.golang.org/github.com/shirou/gopsutil/v3/@v/v3.24.5.zip 及同版本 .mod。
两个 SentinelX 节点 amd64-workspace / arm64-dev-a 分别通过 HTTPS 读取固定版本 ZIP 与 .mod，全部只在内存处理，不写模块缓存或源码、不执行模块代码。ZIP 321010 字节、295 非目录成员，成员名称唯一且均在固定 module@version 前缀下。按 Go dirhash Hash1 形式，按文件名排序，对每个文件字节 SHA-256，汇总十六进制摘要、双空格、完整文件名、换行，再对汇总 SHA-256 并 Base64；.mod 以文件名 go.mod 计算；归档内部 go.mod 与 .mod 字节相同。
双机一致：
- ZIP SHA-256 95ae6f59bf23d3400d96bdd3b8c84117effbd59cfab6ab37bd667d4b0ed79518
- .mod 657 字节，SHA-256 23405ede1d051c01c95cf934627c30ff41849a6b59131057cc31aed88d1c9b2b
- 模块内容 h1:i0t8kL+kQTvpAYToeuiVk3TgDeKOFioZO3Ztz/iZ9pI=
- go.mod h1:bsoOS1aStSs9ErQ1WWfxllSeS1K5D+U30r2NfcubMVk=
与根 sum、公开 SumDB 两条记录均一致，x 原有 go.mod 记录一致。SumDB 响应仅文本比对，未独立验证签名/包含证明/一致性证明；完整 Go 校验数据库验证留给授权执行阶段。以上非供应链全量安全审计。

## 3. 静态覆盖与限定
双机独立枚举显式 require：根136（无重复）、x119（无重复）；根 sum 471 唯一键、x 407 唯一键，共同392、冲突0、根独有79、x独有15。根唯一缺内容与 go.mod 摘要的显式项为 github.com/go-gost/x v0.5.3，由根 replace github.com/go-gost/x => ./x 指向本地源码，不应机械补远程 sum。x 显式 require 唯一缺内容为 gopsutil/v3 v3.24.5，缺 go.mod 摘要0。仅显式 require / 文本键筛查，不等价于 MVS 完整传递闭包、所有构建标签/平台导入及测试包解析。潜在后续缺失仍 OPEN；不得一次性复制根 sum 或自动 tidy。

## 4. 最小候选（DESIGN_ONLY）
仅在未来单独授权的 A-F02 独立工作树中，基于已固定 A-F01 两行日志候选，保持两个 go.mod、根 go.sum、其余源码完全不变；在 x/go.sum 现有同版本 /go.mod 记录之前增加且仅增加一行 LF 结束的内容记录：
```text
github.com/shirou/gopsutil/v3 v3.24.5 h1:i0t8kL+kQTvpAYToeuiVk3TgDeKOFioZO3Ztz/iZ9pI=
```
原 x/go.sum 37990 字节；AMD64 内存构造候选 38076 字节（+86），Git Blob 2e088f654e3f4f6b5d495788f2bc3e8ba1bbd67f，SHA-256 608c5291880f10f6a1a42466606dcf7f37ff9f896c23588c737b60830159da9f。只计算未写入。预期408条唯一校验键。既有 main.go 候选 Blob a41a9a25559172f4456eb0dc62cffc00cf3d96e9 保持。原 A0 及 E01 A-F01 保留，不覆盖、不清理、不将候选业务源码提交 main。候选内容与固定版本不相符即 STOP。

## 5. 建议 F02-E01 独立执行门禁（全部 NOT_RUN / NOT_AUTHORIZED）
|编号|门禁与验收|
|---|---|
|F02-V01|确认两稳定 host ID、amd64/arm64 实际架构、工作区 rw/磁盘内存、Go1.23.4 固定校验、A0/A-F01 历史清单及原失败日志；新隔离 A-F02，不改变现有树、环境或权限；候选必须仅含前置两行与一条 sum。|
|F02-V02|核验两候选 Blob/SHA-256、逐文件字节/模式、根/x go.mod 及根 go.sum 不变、x 407→408 键、依赖版本与本地 replace 不变；在独立缓存/既有只读缓存证据下启用正常 GOSUMDB，验证固定版本内容与 go.mod，记录实际认证与退出码；禁止关闭或绕过校验。|
|F02-V03|Go1.23.4、GOENV=off、GOTOOLCHAIN=local、GOWORK=off、GOFLAGS=-mod=readonly、CGO_ENABLED=0、默认 vet，先运行根模块原 E01 同参数测试；记录 JSON/退出码/包数/真实测试数，no test files 不算业务通过。双机通过后方可继续。|
|F02-V04|独立 x 模块执行原 E01 同参数测试（go test -p 4 -count=1 -timeout=90s -json ./...，外层300s），两架构真实退出及测试计数、失败日志；任何新增缺失或失败立即 STOP，不自动补其他记录。|
|F02-V05|仅 V01–04 双机通过且授权范围含构建时，按 C02 原方案根/x 构建门禁执行固定参数，记录真实产物、格式/架构与摘要；不得启动服务或部署。|
|F02-V06|检查候选前后字节/模式、依赖选定版本及日志，原 A0/A-F01 原证据不变；回退仅弃用候选，保持原树；两架构全部证据独立归档，维护者审查。|
任何失败/超时/未知退出码、额外源码/模块变化、校验异常立即停止，保留日志并报告实际状态；不执行 go get/tidy、不关闭 vet、不降低校验、不扩大修复、不启动 B 或 C03。P02 原 G02-06 FAIL 永不被候选局部 PASS 覆盖。

## 6. 历史与授权边界
E01 3 PASS/1 FAIL/2 NOT_RUN；G02 4 PASS/1 PARTIAL/1 FAIL/10 NOT_RUN；V01–V22 全 NOT_RUN；RK01–RK12 OPEN；保留全部 C01/P01/P02/F01/E01 历史证据（U01–12、EV01–15、23 F04、381声明/13断言、双机809/809、12/12依赖、4/4工具链及4/4样本）。C03–C09 未启动。仅 Markdown 归档与治理追加，不修改业务源码、不补写 go.sum、不升级依赖、不执行 Go 构建/测试、不部署、不发布、不启动腾讯云实例。未来 E01 候选实施须独立批准。历史摘要及动态状态原样保留。
