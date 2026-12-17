# C01-F01 — GOST 三方定制差异研究

状态 DRAFT / LIMITED_STATIC_RESEARCH / REVIEW_PENDING；2026-12-16。原始 beta 761db1844d2ff6ea14cadc01a813966f9e857542，Tree 2b7add9e002b4304f24397b34cfd570115b5d74b；父归档 b271c43d505b42be580be351969cd53be421e295。旧官方 x 69a0aa8853a3f8802364b02e0326e743a08f98aa (v0.5.3)，目标 x 006b432a7d0472d49ec3ca77a37a133c71e8c0f3 (v0.28.1)，目标 GOST 3d514c57230bfa524aa89087da5580b314f1cd36 (v3.3.3)，core 832db16afd24ee3fa78e75c170ffcc8953446ba3 (v0.6.1)。Go 1.27.5 仍为已固定候选，非运行结论。

## 证据方法
SentinelX 使用 gh API 读取3个未截断树及28项对应 Blob；Python 解码全文，按行进行 SequenceMatcher 对照，记录旧/本地/目标行数、旧到本地差异块数量、函数及选定行。GitHub 读取关键函数范围补证。三方内容检索覆盖28/28；不等于逐函数证明等价。以下行数采用 splitlines()，无末尾空行；差异块是算法 opcodes，不等于 git hunk。缺失路径记0。路径相对 go-gost/x。可按固定 SHA 独立复现。敏感安全相关行为仅作防御性兼容摘要。

|ID|路径|旧/本地/目标行数|差异块|静态事实与候选处置（待审查）|关联门禁|
|---|---|---:|---:|---|---|
|X01|api/api.go|124/133/172|2|Register 28，65-72新增服务状态、批量与暂停恢复；保留原路由语义，适配新注册结构|V04,V06,V07,V15|
|X02|api/config_service.go|201/1097/296|13|43/93/207/266单个与批量操作；大幅本地扩展，目标新增查询，必须合并服务生命周期语义，不能整体覆盖|V04,V06,V07|
|X03|api/middleware.go|47/93/47|2|51、74本地中间件及认证判断；目标仅旧基础函数。保留授权边界，单独防御性审查，不公布具体安全缺陷|V15,V22|
|X04|chain/router.go|223/223/288|1|63行 UDP 判定调整；目标 Dial 新增可变参数并新增 Close，保留 UDP 路径兼容并适配新接口|V11,V12,V21|
|X05|config/parsing/service/parse.go|432/460/666|7|116-159统计默认及周期/元数据，349-369 observer选择；目标 parseForwarder 额外返回 io.Closer，需适配资源生命周期|V04,V08,V11|
|X06|config/parsing/tls.go|149/267/235|12|默认 TLS 配置、证书生命周期存在定制；目标增加持久配置加载。验证原配置、信任与重启兼容，不移植不必要安全敏感逻辑|V04,V22|
|X07|go.mod|129/133/143|1|增加 gopsutil/v3 v3.24.5，用于节点指标；依赖图按目标组收敛并验证实际调用|V02,V04,V05|
|X08|go.sum|406/407/420|1|对应 gopsutil 模块摘要增量；保留完整校验，不手工拼接新依赖摘要|V02|
|X09|handler/forward/local/handler.go|269/236/291|12|104 UDP 判定；旧日志及 recorder 路径有删减；目标新增 getHop。保留原转发语义，明确诊断/计量责任及新版资源释放|V08,V11,V21|
|X10|handler/forward/remote/handler.go|305/305/237|1|115 UDP 判定调整；目标 getHop 与处理结构变化，需 TCP/UDP 对照验证|V11,V21|
|X11|internal/util/tls/tls.go|461/579/491|7|本地 TLS 配置/证书处理定制；目标同名加载接口仍在，验证配置、信任与生命周期|V04,V22|
|X12|internal/util/tun/config.go|17/18/18|1|17 DNS 字段；本地与目标完全相同 Blob 9763be7941359a87b55d40309cd53547f93314e6，候选直接接受目标等价文件；仅此文件静态等价|V04,V11|
|X13|listener/tls/listener.go|101/143/112|2|71、104-143 TLS listener 定制；目标无同名定制 wrapper。验证握手失败、取消、释放及合法连接行为，安全敏感细节不公开|V11,V21,V22|
|X14|listener/tun/metadata.go|110/106/144|7|26-62旧/带前缀元数据别名，87-92 DNS 解析；保留输入兼容|V11,V12|
|X15|listener/tun/tun_linux.go|68/85/92|2|49-63 DNS 配置适配，Linux createTun 与 addRoutes 生命周期仍需验证|V03,V11|
|X16|listener/tun/tun_windows.go|74/85/154|1|43-53 DNS 配置；目标路由删除接口变化。保留源码兼容，Windows实际运行尚未授权|V04,V11|
|X17|observer/stats/stats.go|102/101/148|3|60/62统计读不自动清零，69-72 ResetTraffic；目标无同名方法。联合X19/X22验证累计、确认与并发不丢计量|V08,V21|
|X18|registry/observer.go|39/40/56|1|38-39赋值再返回，与旧直接返回语义相同；目标增加 Close，候选采用目标生命周期|V04,V21|
|X19|service/service.go|383/591/554|14|56协议策略设置，390-421计量与 observer；410交全局累计，414更新剩余计数。保留原策略/计量契约，审查并发和资源释放|V06,V07,V08,V21|
|X20|internal/util/crypto/aes.go|0/124/0|1|19、35、71、113、118兼容加解密接口；旧及目标无同路径。保留消息互操作，密码学安全单独评审|V05,V15,V22|
|X21|internal/util/port/port.go|0/58/0|1|11端口清理辅助；应验证只影响所属服务及异常回滚，不能将所有占用端口视为可清理资源|V06,V10,V22|
|X22|service/global_traffic_manager.go|0/206/0|1|49累计、89快照/发送、157确认扣减、183停止；发送失败不扣除。验证并发、重复、退出与失败恢复|V08,V21|
|X23|service/traffic_reporter.go|0/288/0|1|23报告项、45批量、117配置、193周期、246快照；保留字段/周期语义并核对面板接收端|V05,V08,V15|
|X24|socket/chain.go|0/111/0|1|13/42/76链创建更新删除；与后端链DTO和配置持久化共同验证|V06,V11|
|X25|socket/config.go|0/25/0|1|9保存配置入口；需验证写入失败、重启及文件持久化|V06,V19|
|X26|socket/limiter.go|0/102/0|1|11/36/67限速创建更新删除；B02/B03重启/替换后的状态恢复|V05,V09|
|X27|socket/service.go|0/525/0|1|16/84/150增改删；207暂停、318恢复，443/480回滚；301持久暂停标记、421移除标记。验证部分失败、配置/registry/监听一致|V06,V07,V10|
|X28|socket/websocket_reporter.go|0/1257/0|1|106/132/137/146/186/254/313/364/400/490生命周期与消息分派；保持面板/节点版本、状态和命令回应兼容|V05,V13,V15,V22|

全部28项仍需目标构建与回归；X12是文件同一性证据，X18只证明局部返回语义，不代表整个目标文件等价。无运行PASS。

## 根模块 7/7
官方 v3.1.0 和 v3.3.3 的入口位于 cmd/gost/，本地在 go-gost/ 根。保留当前目录，不移动入口。
|ID|本地文件|旧官方映射|静态结论|
|---|---|---|---|
|R01|config.go (43行)|无同名|19 LoadConfig，原节点配置入口，保留|
|R02|main.go (133行)|cmd/gost/main.go 异Blob|109-125 加载节点配置、reporter生命周期、HTTP报告初始化；节点报告版本和GOST版本需独立跟踪|
|R03|program.go (285行)|cmd/gost/program.go 异Blob|77-85 延迟启动配置报告并受ctx取消控制，121 metrics配置变化；保留启动/停止/重载契约|
|R04|register.go (109行)|cmd/gost/register.go 同Blob|旧官方一致，目标变化；验证目标注册组件覆盖并保持原协议|
|R05|version.go (5行)|cmd/gost/version.go 同Blob|旧引擎3.1.0，目标版本与面板/节点协议版本不可混淆|
|R06|go.mod (150行)|go.mod 异Blob|根与x双模块、本地replace，目标依赖组和工具链单独验证|
|R07|go.sum (471行)|go.sum 异Blob|使用正式依赖解析生成，保持校验|
目标对应文件均不同（config.go无同路径）。本轮未执行 go mod tidy、编译、代码生成。目标 go-gost/x/go.mod 声明 go1.26.3，与 Go1.27.5候选的兼容性仍为NOT_RUN。

## 进一步门禁
- 对目标 core/x 的接口、所有本地调用点及目标测试作交叉映射，确认新增 Close/Closer 的所有权。
- 定制安全行为由独立授权的防御性审查确认，不以保持旧行为为理由保留安全缺陷。
- X01-X28 逐项具备候选处置，不视为最终冻结或已移植；保持所有V01-V22 NOT_RUN。
