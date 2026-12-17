# C01-F02 — 历史补丁定向语义与有限退出评估

日期2026-12-16；状态 DRAFT / LIMITED_EXIT_CANDIDATE / REVIEW_PENDING。原始beta 761db1844d2ff6ea14cadc01a813966f9e857542，父归档 f07b5feec288d3fb2dfa65cf8b1ea1866f16805b。不重编号或删除历史记录。

## 历史归属
重新读取相关Issue元数据、正文和可返回评论，并提取版本线索；#42经SentinelX分页与GitHub fetch_issue_comments均只返回1条评论，而元数据仍为2，故PARTIAL保留。不得把IP样式误作版本号。#40正文明确beta但未给精确发行号；#32正文明确2.0.6-beta；#42评论有v1.4.3，不能直接归到2.0.7-beta；#33标题指v2.0.3及1.x配置；#53/#49无版本且晚于2.0.7-beta发行；#43为升级咨询。#46/#45保持新增功能OUT_OF_SCOPE。#31/#30/#24/#23/#36/#26/#47无可靠精确版本证据，保留历史回归候选。其余历史issue按F01保留，未全量逐一语义审查。
B01-B04均为候选而非确证已复现，B05文档需求。不得用关闭状态或发表日期证明修复版本。

## 11个补丁定向补证
沿用F01固定完整SHA链接。本轮读取API patch并提取与兼容相关的变更语句，非逐行全量语义审查；敏感安全行为只作防御摘要。
|Commit前缀|本轮具体证据|回归候选|
|---|---|---|
|761db184|HeroUI system/theme 2.4.24降至2.4.19，另Dockerfile变更|前端依赖稳定性，非业务暂停修复证据|
|ca76cc29|HeroUI system/theme 2.4.19升至2.4.24|同上，后续提交反向变化|
|c20a78a1|FlowController增加ChainTunnelService等，启用链节点暂停调用|V07，保持超限暂停及链节点范围|
|31290137|reporter及main变化，诊断补丁存在；本轮提取未完成DNS语义证明|V13 PARTIAL静态|
|4a23f3b4|诊断DNS计时与解析后地址构造变更|V13，核对DNS耗时定义|
|0b297472|GostUtil AddChains将完整地址与端口交给格式化函数|V12|
|43aebdf8|ForwardServiceImpl编辑分配传入当前forward ID，端口查询排除当前记录；另reporter版本/配置变化|V05/V10，验证原端口复用及实际释放|
|37ea338a|SQLiteConfig加入周期与退出checkpoint、autocheckpoint；F01确认Compose与更新脚本变更|V14/V19，真实WAL恢复|
|f6dd3ad6|GostUtil网卡放置调整、ForwardServiceImpl去重与端口列表、TunnelServiceImpl端口选择变化|V10/V11/V12|
|4fef8eeb|Forward DTO与服务加入指定入口端口，TunnelServiceImpl匹配可用端口；F01确认ARM构建变化|V03/V10/V11|
|9146eb03|F01安装脚本diff头，F02过滤未取得进一步有效语义|V18，保留PARTIAL|
保留前两次标题与实际补丁不一致的结论。历史Issue与补丁之间尚无全部可确认一对一修复关系；不自动合并、不追加业务修复。

## 限定退出评估
|项|静态收敛状态|未闭合条件|
|---|---|---|
|K01|PARTIAL|31 DTO文件字段锚点、响应及WebView结构；全字段跨端序列化/动态调用待验|
|K02|PARTIAL|7个直接字面调用匹配；动态命令、完整payload/响应及版本互操作待验|
|K03|PARTIAL|10表92列、8 XML/6查询、约束与WAL；真实旧库/Mapper执行及恢复待验|
|K04|PARTIAL|原版启停、保存、周期任务与安装入口；并发和异常恢复待验|
|K05|PARTIAL|目标12接口文件、关键资源所有权、24测试路径；完整调用点和编译待验|
|K06|DESIGN_ONLY|防御性安全回归方案，未扫描/执行|
|A01|STATIC_LIMITED|未见直接调用，建议保持现状；动态路由待验|
|历史|PARTIAL|11补丁定向语义、版本归属及评论缺失；未证明每项修复|
原版X01-X28、根R01-R07、V01-V22及F01全部历史保留。22项运行验收全部NOT_RUN，0运行PASS。L01-L08、S01-S06为研究候选，不替代V编号、不声称通过。

结论：可以作为限定静态研究退出候选提交维护者审查，因为主要升级边界、版本候选、原版契约及验收门禁已可定位；不可声称全面研究完结或正式退出。未闭合的具体语义映射、历史信息缺口与真实验证条件必须明确保留。C02 NOT_AUTHORIZED。若维护者选择有限退出，另行批准C02实施范围与环境门禁；若需完整静态证明，则只补齐上述缺口。未构建、部署、发布或修改业务代码。

## 归档环境与范围
SentinelX读取父main及tree一致；工作机磁盘91%、约5.4GB可用，本轮未清理、未完整检出。GitHub原子提交仅更新PROJECT_CONTEXT并新增3个F02 Markdown，保留原809文件和所有历史研究文件。提交使用[skip ci]，以独立远端核验确认内容、父链、原始Blob与工作流运行状态。
