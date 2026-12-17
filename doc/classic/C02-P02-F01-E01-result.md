# C02-P02-F01-E01 — 两行独立修复候选验证

日期2026-12-17；父归档 ce2910087be5cfb95ae61cf2a682e86d4ca99cb6 / 68fcd5a8e6caa64fcbd80139f47aaa61fe58540a。E01 BLOCKED / F-BASE / REVIEW_PENDING。仅授权A-F01候选两行修改与F01-V01~06；原A0及主线业务源码不变，B组/C03未启动。C01 LIMITED_ACCEPT_STATIC_REVIEW；GitHub App Only、不恢复CLI持久登录、不使用PAT、不扩大权限；独立App认证NOT_RUN，与连接器授权/公开API读回区分。

## 1. 环境连续性与隔离
两台SentinelX稳定host ID与P02一致、均有工作区rw；AMD64 hostname由localhost1165显示为us-workspace，ARM64标签由arm64-dev-b显示为arm64-dev-a。未修改标签或切换机器；以既有A0清单、根失败日志、模块解析日志与工具链存在确认连续性。使用现有Go1.23.4和A组依赖缓存，不重复已通过12项依赖验证、不升级依赖。候选专用路径C02-P02-F01/A-F01/{source,logs,artifacts,buildcache,tmp,probe}；复制原版隔离工作树，只有go-gost/main.go两行改变。GOENV=off、GOTOOLCHAIN=local、GOWORK=off、GOFLAGS=-mod=readonly、CGO_ENABLED=0、GOPROXY=https://proxy.golang.org、GOSUMDB=sum.golang.org；默认vet不关闭。

## 2. V01-V03实测
两机候选精确匹配F01固定Blob a41a9a25559172f4456eb0dc62cffc00cf3d96e9，SHA-256 a264e74060cc12f7ab5cb93866b6ec1a2a30503dd2e46d1242cc637609473304；808其他文件字节/模式保持，原A0各809/809不变；仅112/117行修改。candidate.diff双机SHA-256 6bd45144086d53868d21d3e8a4e3267f492f37168f90dd6aa13a054a9edcdc2c。V01 PASS。
V02在候选目录外的probe子目录，以两条实际候选调用及合成error/address构造独立fmt小程序，仅标准库；双机go run退出0、stderr空、stdout精确两行，每行一次换行，未启动GOST、未连接真实节点。stdout SHA-256 3d6ce80dace08d7fb3fb93542a326cf4d275559893e4a84b829d0b377b6dd9ec。V02 PASS。
V03双机根模块go test -p 4 -count=1 -timeout=90s -json ./...，外层300s，默认vet。AMD64外层返回缺详情，独立读回脚本保存的实际退出0及JSON；ARM64退出0。均一个包skip（no test files），无失败、无实际测试通过计数。V03 PASS仅命令及默认vet流程，不是业务测试通过。
|架构|退出码|秒|root-test.log SHA-256|
|---|---:|---:|---|
|amd64|0|57.97|60af562d07332c2e5df13990ac082fdbb710105680d4c7859defa07fc09249f4|
|arm64|0|33.18|2c8875bb8722282577c21fbfba80ebb18a166f49187e5945a03271f1d826cb16|

## 3. V04 新阻塞
仅在两机V03通过后执行x模块相同go test参数，两机退出1（AMD64 0.84s、ARM64 0.32s），均825字节日志，SHA-256 c36f8883e006759da83785a35907f540ea309d11cd6f819def4fdd3225cdf9a8。无包测试事件、无实际测试执行。诊断：socket/websocket_reporter.go:20-23 的github.com/shirou/gopsutil/v3/{cpu,host,mem,net}均missing go.sum entry。未执行错误提示的go get。
只读核对两机原始模块文件，根/x均声明v3.24.5，根go.sum有模块内容摘要 h1:i0t8kL+kQTvpAYToeuiVk3TgDeKOFioZO3Ztz/iZ9pI= 及go.mod摘要 h1:bsoOS1aStSs9ErQ1WWfxllSeS1K5D+U30r2NfcubMVk=；x/go.sum仅有后者，没有前者。四个文件与A0原始清单一致。P02依赖解析、下载、verify成功并不证明独立x模块全部实际导入包的sum记录完整。此为已观察的独立x原版模块完整性阻塞，不归因两行日志修复或Go1.27.5；是否仅需补一条内容摘要、是否还有其他缺失均待独立审查。未下载额外模块、不补写sum、不执行tidy、不升级依赖。
|原文件|SHA-256|
|---|---|
|go-gost/go.mod|513d860b92be0f969cede9c915bde95e477d55f8da3c9fc9382e707d8b5911e7|
|go-gost/go.sum|bc33d292fb087697fee4e0ed162f3a02304617f43ee6c26439f0fecd3649902c|
|go-gost/x/go.mod|930d478e38cf8000de2d9476f9d27fdeb19533bf68cd35d3088ccdb20ea2003a|
|go-gost/x/go.sum|6cdd4dea183c61c9294bf6d4b83d99dce5ae45b0b483daf0401cb6efec17c8e5|
V04 FAIL，STOP。V05正式构建未执行（artifacts空），V06完整候选验收/回退未执行。停止后只读证据保存及完整性核验不视为V06通过：两机A0 809/809、候选809/809预期字节，git status仅候选main.go变更，A0 clean；原失败日志摘要保持dcad39cfe4b5c42b9f2b4693ab09676b197f7cabf8a207c360f6932a0d18f303 / 659b6a510f6cc3b934a9b08b79e9cb3c2088563490548dbbb1b99bafc6774453。候选保留隔离，不回退或覆盖A0。

## 4. 状态
|门禁|结果|
|---|---|
|F01-V01|PASS|
|F01-V02|PASS|
|F01-V03|PASS|
|F01-V04|FAIL|
|F01-V05|NOT_RUN|
|F01-V06|NOT_RUN|
3 PASS、1 FAIL、2 NOT_RUN。G02原状态4 PASS、1 PARTIAL、1 FAIL（06）、10 NOT_RUN不改；原V01-V22全部NOT_RUN、RK01-RK12 OPEN、全部C01/P01/P02/F01历史、4/4工具链、4/4样本、12/12依赖、23 F04、381声明/13断言保留。历史Tree记录1624保留。不得将候选局部通过改写原A0失败。建议下一步仅对x/go.sum缺失制定最小校验记录补证方案，先核实固定版本内容摘要与既有校验记录，不自动补写；独立授权后才实施。主线不提交业务源码、不启动B组、不部署、不发布。

## 5. 归档
只新增本Markdown及追加PROJECT_CONTEXT；提交前独立SHA-256/Git Blob、GitHub原子提交[skip ci]、SentinelX公开API新完整Tree重算、复用固定历史清单及覆盖率。全部本地测试原始日志与候选diff保留在两机A-F01/logs；无真实独立App认证验证。未重复通过的依赖验证、未扩大修改范围。
