# C01-F01 — 历史 Issue、补丁与退出门禁

状态 DRAFT / REVIEW_PENDING；2026-12-16；beta 761db1844d2ff6ea14cadc01a813966f9e857542。原C01文档及V01-V22完整保留。

## 公开 Issue
读取7个C01 open issue正文、评论列表；另检索34条 closed issue 标题并对18个相关条目读取详情与评论返回。不要把其他版本报告直接归为beta缺陷。评论API数量不一致保留。
|ID|Issue|本轮新增证据|结论|
|---|---|---|---|
|B01|[#53](https://github.com/bqlpfy/flux-panel/issues/53)|正文为空，0评论|仅标题；版本不明，待复现|
|B02|[#49](https://github.com/bqlpfy/flux-panel/issues/49)|正文同标题，1评论无诊断|节点替换限速，版本不明|
|B03|[#42](https://github.com/bqlpfy/flux-panel/issues/42)|正文指出agent重启后规则失效；评论含v1.4.3版本线索及另一独立安全相关报告；元数据称2评论，实际分页返回1|版本归属不确定，独立安全回归候选，不公开复现细节；评论证据PARTIAL|
|B04|[#40](https://github.com/bqlpfy/flux-panel/issues/40)|正文明确beta更换端口后旧端口未释放，0评论|beta系列，精确版本待确认；V10优先|
|B05|[#43](https://github.com/bqlpfy/flux-panel/issues/43)|询问是否重装，0评论|升级文档需求|
|E01|[#46](https://github.com/bqlpfy/flux-panel/issues/46)|正文与1评论均为新功能需求|OUT_OF_SCOPE|
|E02|[#45](https://github.com/bqlpfy/flux-panel/issues/45)|正文新管理账号，0评论|OUT_OF_SCOPE|

Closed issue候选：#51资源、#47 Compose网段冲突、#36升级节点监控、#33旧配置共存、#32空入口端口、#31切换隧道、#30节点重装规则、#28面板迁移、#26 ARM64、#24 UDP与协议策略、#23流量数据、#22升级、#14文档、#13安装、#10多目标、#6节点连接、#5限速超时、#4历史安装依赖。API返回正文及评论数量，18项评论实际返回数量与元数据一致；输出仅审查部分评论摘要，未对全部正文作完整人工语义核验。#24/#23有上游修复或更新后恢复反馈，非beta运行证明；#33/#30/#26/#4含较旧版本线索，不能改变beta部署依赖。其余16个closed issue本轮只清点标题，尚未分类详情。所有历史问题保留回归候选。

## 历史补丁证据
经SentinelX读取以下11个固定commit的文件统计及patch hunk头（API返回的所有文件均有patch）；不以提交标题代替代码证据。
|Commit（前8位，固定上游链接）|实际补丁证据|影响|
|---|---|---|
|[761db184](https://github.com/bqlpfy/flux-panel/commit/761db1844d2ff6ea14cadc01a813966f9e857542)|2文件：前端Dockerfile、package.json；无流量业务代码|不能证明流量暂停修复|
|[ca76cc29](https://github.com/bqlpfy/flux-panel/commit/ca76cc29de7e545280a1ee000cdc0c7f7c173d06)|1文件：前端package.json|同上|
|[c20a78a1](https://github.com/bqlpfy/flux-panel/commit/c20a78a19635131924208628416cf6bce2329c30)|8文件，FlowController 3 hunks（含pauseSpecificForward附近）与版本变更|暂停与流量业务回归锚点，语义仍需完整patch验证|
|[31290137](https://github.com/bqlpfy/flux-panel/commit/31290137feefb61e447926aefd0623e040e2be63)|2文件，main与websocket_reporter，tcpPingHost hunk|诊断与节点版本|
|[4a23f3b4](https://github.com/bqlpfy/flux-panel/commit/4a23f3b45ab24e2d68337a30de2f1fff176961cb)|2文件，CI及tcpPingHost hunk|DNS诊断与发布|
|[0b297472](https://github.com/bqlpfy/flux-panel/commit/0b2974726c2b78cdf2ee66357bcec198441ed491)|8文件，GostUtil AddChains hunk|IPv6链配置|
|[43aebdf8](https://github.com/bqlpfy/flux-panel/commit/43aebdf8f49a3f30f6134dcf7c55ef265188cda5)|10文件，reporter、ForwardServiceImpl create/update/get_port/getNodePort|协议配置与原端口复用|
|[37ea338a](https://github.com/bqlpfy/flux-panel/commit/37ea338a35aba680ec7eba6abf72afd4f77e1f94)|10文件，SQLiteConfig新增41行、Compose停止配置、update_panel|WAL、持久化、升级|
|[f6dd3ad6](https://github.com/bqlpfy/flux-panel/commit/f6dd3ad6573c0bb88dce2cb5759dbc2950dd0020)|16文件，GostUtil、Forward/Tunnel/SpeedLimit等服务和node页面|IPv6/端口/网卡|
|[4fef8eeb](https://github.com/bqlpfy/flux-panel/commit/4fef8eeb325c30e8ac74a0a4e83fb295af521495)|14文件，工作流、DTO、Forward/Tunnel服务与对应页面|ARM、出口、自定义端口|
|[9146eb03](https://github.com/bqlpfy/flux-panel/commit/9146eb037588e0c4f6aaad19772c5e9c1a18a7ed)|7文件，install.sh hunk与版本变更|安装脚本|
11个补丁的完整文件列表/差异头已检索，尚未逐补丁逐行语义审查；保留此限制。前三个提交证明“修复流量暂停”标题并非足够证据，后续验证以实际业务行为为准。

## 阶段门禁与限制
- X01-X28 三方路径/全文机器读取、差异和候选处置已记录；R01-R07根映射已记录。并不宣称已移植或正式验收。
- A01/K01-K06未闭合。历史Issue精确版本、#42缺失评论、其他closed详情、历史补丁语义及安全回归仍需补证。
- 809/809原始blob在父归档完整，812总文件；磁盘100%，没有完整本地检出。不得自行清理共享机器。
- V01-V22 全部 NOT_RUN；沿用原C01矩阵，不重新编号。未构建、未部署、未发布，不修改业务源码。
- 归档只更新PROJECT_CONTEXT及新增3个Markdown，保留此前2个研究文件原样。使用[skip ci]且远端读回核验；本轮不修改工作流。
- C01-F01状态为限定静态研究待审查，不自动退出C01。建议维护者决定是否继续补证 K01-K06 和历史问题，或批准限定计划；不自动启动C02。
