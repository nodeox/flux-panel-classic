# Flux Panel Classic — 项目治理

日期：2026-12-16。状态：C01 DRAFT / LIMITED_STATIC_RESEARCH，待维护者审查；未授权业务代码修改、构建、部署或发布。

## 唯一源码基线
- 仓库：nodeox/flux-panel-classic，Public，Apache-2.0；唯一开发主线 main。
- 上游：https://github.com/bqlpfy/flux-panel/tree/beta
- 2.0.7-beta：Commit 761db1844d2ff6ea14cadc01a813966f9e857542，Tree 2b7add9e002b4304f24397b34cfd570115b5d74b。
- 旧 main 不作为合并或开发依据；不引入其他重构项目代码。
- 本文档提交后 main 可以增加纯研究文档，但上述源码基线保持固定。

## 不变量
保留原目录、前端与移动端、Spring Boot 后端、SQLite 数据、API/DTO、节点通讯与转发语义、安装入口、Compose IPv4/IPv6、服务与持久卷。只允许经过证据支持的 Go/GOST/必要依赖升级和最小 Bug 修复；不重构、不增加产品功能、不改变部署操作。发布资产仓库与镜像归属必须在单独批准的发布阶段调整，保持使用方式；不得向原作者镜像命名空间发布。保留原许可证及归属。

## 路线与门禁
C00 完成；C01 静态研究进行中；C02 Go 工具链；C03 GOST 三方适配；C04 依赖；C05 缺陷；C06 双架构；C07 业务兼容；C08 部署升级回退；C09 发行。C01 未接受之前不启动 C02。每阶段固定版本、记录证据与未验证项、维护者审查、文档提交、远端读回。PASS 仅适用于实际验证项；NOT_RUN 不可视为成功。禁止用动态测试结果的推测代替实际执行。

## 研究索引
- [C01 源码与依赖研究](doc/classic/C01-source-study.md)
- [C01 缺陷与升级验收矩阵](doc/classic/C01-upgrade-validation.md)
