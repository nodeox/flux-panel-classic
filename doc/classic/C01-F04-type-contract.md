# C01-F04 — DTO及ORM类型、默认与可空语义

日期2026-12-16；DRAFT / REVIEW_PENDING；原始beta 761db1844d2ff6ea14cadc01a813966f9e857542。基于F02/F03静态定位，定向读取选定文件范围；不执行SQL、不读取用户库、不改变任何列或实体。

|编号|静态证据|兼容候选|
|---|---|---|
|F04-T01|UserTunnel.java:36 flow为Long；UserTunnelWithDetailDto.java:34为Integer；UserPackageDto.java:63为Long；UserTunnelMapper.xml:6-11将ut.flow投影到详情DTO|确认同一配额字段具有不同Java宽度；保持原接口及数据存储，后续验证边界及序列化，不能未经批准统一类型。|
|F04-T02|UserTunnel.java:46-47 speedId为Integer且FieldStrategy.IGNORED；原schema.sql:110可空；UserTunnelMapper.xml:28左连接限速|未绑定/解除绑定的空值语义必须保留；不使用默认值替代null，不修改映射策略。|
|F04-T03|ChainTunnel.java:24 chainType为Integer，而schema.sql:81为VARCHAR(10)；实体29-39可选端口/策略/顺序/协议|保持历史库值和原映射行为；实际ORM转换及不符合预期的历史值处理未验证。|
|F04-T04|NodeDto.java:24/26默认0.0.0.0，原schema.sql:41-42默认[::]，F03节点编辑前端预填另有历史处理|区分API缺省、SQL缺省、显式用户输入、历史已存值；不能在Go升级时统一覆盖监听默认。|
|F04-T05|Tunnel实体无protocol（F03-D01）；UserTunnelMapper.xml:19-23仍查询tunnel的名称、流量模式、入口、类型、协议；详情DTO字段清单未见同名type/protocol|现有投影仍引用DDL列，不能删列；ORM对额外投影的实际处理待验，不认定为Bug。|
|F04-T06|UserPackageDto.java:62-68说明模式、GB配额、字节用量、时间；F03用户页面使用getTime|保持单位和整数宽度、时间戳与显示语义；不引入新账期或计量模型。|
|F04-T07|MybatisPlusConfig.java:14-29保留SQLite分页、BlockAttack拦截器、MapperScan与配置；application.yml:22-31优雅关闭及30秒阶段超时|保持原配置与DB/服务关闭顺序候选，真实SQLite锁、检查点、恢复与部署时间界限仍待验。|
全部为静态证据和保留候选，不等于证明运行异常或批准修复。F02 10表92列、F03 91/92字段名匹配、8 Mapper XML/6查询及全部旧记录保持；原始Schema及业务源码未改。K01/K03/K04仍PARTIAL，A01保持STATIC_LIMITED。V14/V15/V19等仍NOT_RUN。
