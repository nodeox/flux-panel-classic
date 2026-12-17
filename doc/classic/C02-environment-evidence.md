# C02 — 工具链发行与验证环境只读证据

日期2026-12-16（当地日期）；DRAFT / EXECUTION_NOT_AUTHORIZED。父归档 4508f6be609e158803ee806985febe7319c334cc。通过SentinelX新AMD64工作机只读查询Go官网JSON及公开GitHub API，未下载或安装工具链。机器标识在公开档案仅使用角色，不记录主机ID、IP、账号或凭证；不依赖已退役旧工作机。

## 1. 固定发行输入
来源 https://go.dev/dl/?mode=json&include=all ，本轮读取精确发行条目，两个版本均stable=true（历史版本的stable标记不表示仍受安全支持）。以下为官方元数据，不是本地文件实测摘要。
|版本|平台|官方归档文件|字节数|SHA-256|
|---|---|---|---:|---|
|1.23.4|linux/amd64|go1.23.4.linux-amd64.tar.gz|73645095|6924efde5de86fe277676e929dc9917d466efa02fb934197bc2eba35d5680971|
|1.23.4|linux/arm64|go1.23.4.linux-arm64.tar.gz|70271474|16e5017863a7f6071363782b1b8042eb12c6ca4f4cd71528b2123f0a1275b13e|
|1.27.5|linux/amd64|go1.27.5.linux-amd64.tar.gz|70771336|174b28eaedab04ef98bf14ee72d24122d14f66fcde618c76028b61d9f88fff91|
|1.27.5|linux/arm64|go1.27.5.linux-arm64.tar.gz|67208130|6646f0fca41f88090aef3ebbfc2b93a80b33c329f16f8a140302809eea0ebbdb|
未来实际下载须匹配平台、字节及摘要，再在项目隔离目录展开，记录实际版本；不覆盖共享系统Go、不自动下载其他版本。不从stable字段推断最新安全支持，不改变用户指定1.27.5候选。校验不符或来源不可用停止。旧工具链仅供隔离对照。

## 2. 实际环境快照（只读）
|项目|新AMD64工作机|ARM64验证机|
|---|---|---|
|连接|在线/operational|在线/operational|
|架构证据|/proc/version x86_64编译器及Intel CPU信息|/proc/version aarch64编译器及ARM CPU信息|
|可见CPU条目|12|4|
|内存|15GiB|23GiB|
|Swap|8GiB|0|
|根盘|117G，总可用105G，10%|98G，总可用56G，41%|
|工作区|/srv/sentinelx-workspace 绑定至/www数据盘，984G总、933G可用|/srv/sentinelx-workspace目录存在，实际工作区盘及写入配额仍需执行前确认|
|基础工具PATH|gh、git、python3、docker；未见go|git、python3、docker；未见gh/go|
|Github访问|gh未登录；公开API可读父main|未验证公开API/依赖访问|
两机uname命令被当前allowlist拒绝，改用已获准的/proc只读信息；未扩大权限、未绕过策略。不把CPU条目数当作调度配额。AMD64挂载证据df及/proc/self/mountinfo一致；旧工作机未被调用。新机Go常见/usr/local/go、/opt/go目录未见；仅PATH及这些路径的证据，不断言机器上绝对没有其他Go。ARM64无/www不构成故障。环境仅候选，不代表构建、依赖网络或真实运行已就绪。

## 3. 后续资格门禁（待批准）
- 分配项目专属工作区、两个工具链、独立A/B/C缓存、临时输出及日志；确认实际UID权限、挂载、剩余空间、配额、内核/CPU指令兼容、进程资源限制、网络和校验数据库可用。建议每机至少20GiB独立可用空间、8GiB可用内存作为初始执行前门槛（非实测需求）；动态测量不足时停止并重新审批。禁止自动清理共享机器或改变Swap/挂载。
- AMD64管理/对照与ARM64原生复核均使用固定GitHub源码；读公开仓库可使用HTTPS，写权限只经已连接的GitHub工具。不要为验证强行登录gh、获取凭据或提高SentinelX权限。需要额外命令权限时先申请，不通过其他执行方式规避。
- 依赖网络与实际模块校验需在获批后逐机确认；若需代理，仅使用明确批准的项目级代理并保留校验，不更改全局代理。环境中既有业务不停止、不迁移。
本轮仅验证公开API、文件与系统元数据，未下载归档、未调用Go、未构建、未运行测试、未部署。
