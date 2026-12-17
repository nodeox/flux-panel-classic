# Flux Panel Classic — C01 正式限定退出决定

日期：2026-12-16（维护者当地日期）。
决策来源：维护者明确批准 C01 LIMITED_ACCEPT_STATIC_REVIEW，仅归档审查决定，不启动C02。
仓库：nodeox/flux-panel-classic（公开），main。
批准依据：[C01综合审查固定归档](https://github.com/nodeox/flux-panel-classic/tree/3b6aed98dd1634fad72e6b25b66ba455e7b65c95)。
- Commit: 3b6aed98dd1634fad72e6b25b66ba455e7b65c95
- Tree: 54cbe8566de790e26000ed6b873e353b79991f5d
- 唯一业务源码基线：2.0.7-beta Commit 761db1844d2ff6ea14cadc01a813966f9e857542，Tree 2b7add9e002b4304f24397b34cfd570115b5d74b。

## 1. 正式状态

|对象|批准前|批准后|
|---|---|---|
|C01|DRAFT / CONSOLIDATED_STATIC_REVIEW / REVIEW_PENDING|LIMITED_ACCEPT_STATIC_REVIEW|
|C01限定静态退出|待批准|AUTHORIZED / ACCEPTED|
|实现方案冻结|未批准|未批准|
|C02方案设计及实际执行|NOT_AUTHORIZED|NOT_AUTHORIZED|
|C03-C09|未启动|未启动|
|运行验收V01-V22|22 NOT_RUN|22 NOT_RUN|
|风险RK01-RK12|12 OPEN|12 OPEN|

本决定接受限定静态研究作为后续独立授权的升级方案输入，不能解释为全面静态证明、实际兼容、代码升级许可、安全通过或发布许可。历史文件中的DRAFT/REVIEW_PENDING保留原貌，不逐份改写；本决定与PROJECT_CONTEXT最新段落共同确定当前阶段状态。

## 2. 接受范围及固定证据

- [统一升级约束](https://github.com/nodeox/flux-panel-classic/blob/3b6aed98dd1634fad72e6b25b66ba455e7b65c95/doc/classic/C01-review-constraints.md)：U01-U12全部接受为后续约束；U01继承维护者硬约束；其余不得据此视为具体算法或实现冻结。
- [风险与验收矩阵](https://github.com/nodeox/flux-panel-classic/blob/3b6aed98dd1634fad72e6b25b66ba455e7b65c95/doc/classic/C01-review-risk-matrix.md)：RK01-RK12全部接受并保持OPEN，原定性分类10高、2中高；V01-V22对象、通过条件、NOT_RUN保持原样，0运行PASS。
- [证据索引](https://github.com/nodeox/flux-panel-classic/blob/3b6aed98dd1634fad72e6b25b66ba455e7b65c95/doc/classic/C01-review-evidence-index.md)：EV01-EV15保留固定父版本路径、Git Blob及SHA-256，不改写历史摘要。
- [综合退出报告](https://github.com/nodeox/flux-panel-classic/blob/3b6aed98dd1634fad72e6b25b66ba455e7b65c95/doc/classic/C01-review-exit-report.md)：限定退出建议现已获批准；其余限制全部保留。

## 3. 不可丢失的历史研究

X01-X28（28）、R01-R07（7）、K01-K06（6）、A01、L01-L08（8）、S01-S06（6）、B01-B05（5）、E01-E02（2）、F03-D01/D02、F03-L01/L02、F04-I01-I06/M01-M05/O01-O05/T01-T07（23）、U01-U12（12）、RK01-RK12（12）、EV01-EV15（15）、V01-V22（22）全部保留。
保留24个上游测试文件、381个Test声明、13个选定断言证据，均非Classic运行通过或完整覆盖证明；11个历史提交与2个发行标签证据保留。保留原809文件、28个定制差异、7个根模块、10表92列与91字段名称匹配等静态成果。

|开放项|原状态|当前状态|
|---|---|---|
|K01 跨端DTO/API/App|PARTIAL|PARTIAL|
|K02 节点消息及版本|PARTIAL|PARTIAL|
|K03 SQLite/ORM/恢复|PARTIAL|PARTIAL|
|K04 生命周期与持久化|PARTIAL|PARTIAL|
|K05 目标接口及资源所有权|PARTIAL|PARTIAL|
|K06 防御性安全验证|DESIGN_ONLY|DESIGN_ONLY|
|A01 遗留API|STATIC_LIMITED|STATIC_LIMITED|
|历史缺陷版本与语义|PARTIAL|PARTIAL|
|B01-B04|待复现候选|待复现候选|
|B05|文档需求|文档需求|
|E01-E02|OUT_OF_SCOPE|OUT_OF_SCOPE|

其他历史PARTIAL及未闭合条件不因本决定关闭；风险不豁免，动态验证不跳过。C01限定退出不批准F05或其他新增研究。

## 4. 后续授权边界

C02仍NOT_AUTHORIZED；须另行明确批准C02方案设计，确定原版对照、双模块、工具链、依赖、环境、变更及回退验收；实际执行须独立批准。沿用既有版本候选Go1.27.5、GOST3.3.3/core0.6.1/x0.28.1，本轮未重新核验最新版本、未冻结实施版本。保持原版架构、前端、后端、App、SQLite、原部署及安装方式；不引入私有V2、旧主线代码或新产品功能。

## 5. 本轮归档范围

仅追加PROJECT_CONTEXT治理决定与本Markdown；不重做研究、不清理服务器、不修改业务源码、不构建、不部署、不发布、不启动C02。使用GitHub原子提交且[skip ci]；由SentinelX独立核验父链、原809文件、父18个研究Markdown、父19个治理/研究文档历史摘要、新增/更新文档Blob及SHA-256、原始验收定义和CI。归档完整性PASS不等同软件验收PASS。
