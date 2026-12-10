# Changelog

本文件记录 AGW 面向用户的发布变更。格式参考 Keep a Changelog，版本号与
`VERSION` 保持一致；正式镜像标签和 digest 以 GitHub Release 与
`release-manifest.json` 为准。

## [Unreleased]

### Fixed
- Refresh the expiring openEuler, Ubuntu, and Node base image pins and use the
  official Docker Hub openEuler mirror so historical digests remain pullable.
- Stop validating operating-system image SHA256s in CI; the pinned digests remain
  immutable Docker build inputs.
- Pin the APISIX Dashboard source to the last verified commit so upstream
  `master` changes cannot break dashboard patches on every build.
- Apply Ubuntu package upgrades in the final stage so fixed runtime packages
  such as `libc6` do not fail the blocking Trivy gate.

## [3.21.0-agw.4] - 2026-11-25

### Added
- Dashboard SSL 列表新增证书到期日期，浏览器直接解析证书 `notAfter`，无需变更 Admin API。

### Changed
- 刷新 openEuler、Ubuntu 与 Node 基础镜像 digest，并让 Dockerfile 与
  `scripts/baseline.env` 使用同一固定值。

## [3.21.0-agw.1] - 2026-11-20

### Changed
- 上游基线升级到 Apache APISIX `3.21.0`。
- API7 runtime 构建口径升级到 `1.4.3`，`apisix-nginx-module` 升级到 `1.20.4`；
  在 OpenResty `1.31.8.1` 内将 NGINX 核心升级到 `1.31.9`，纳入 2026-11-18
  发布的十项 NGINX 安全修复。补丁后 `openresty -v` 显示
  `openresty/1.31.9.1`。
- 继续保留 AGW 的 Tongsuo TLCP/NTLS、SM2 双证书、可配置 `Server` 头和品牌化
  Dashboard。
- 继承上游 3.21.0 的兼容性变更，包括 Admin API key 必须声明 `admin` 或
  `viewer` 角色、加密字段新增 `$ENC$v1$` 标记，以及敏感配置日志清理。

## [3.20.0-agw.1] - 2026-11-17

### Changed
- 上游基线升级到 Apache APISIX `3.20.0`。
- 继续沿用上游 3.20.0 使用的 API7 runtime `1.4.2` 模块与构建口径，同时保留
  AGW 的 Tongsuo TLCP/NTLS、SM2 双证书、可配置 `Server` 头和品牌化 Dashboard。
- Ubuntu 24.04 与 Node 22 Alpine 基础镜像 digest 刷新到当前上游快照。
- 打包文档时移除示例私钥，避免 Trivy secret 扫描阻断发布。
- 继承上游 3.20.0 的兼容性变更，包括移除 `mcp-bridge`、调整 `wolf-rbac` 的
  `header_prefix`、`oas-validator` 默认校验 `spec_url` 证书、Prometheus Stream
  指标新增标签，以及 `apisix start` 不再吞掉 OpenResty 标准输出。

## [3.19.0-agw.16] - 2026-11-10

### Added
- 新增 AGW Secure Gateway SVG 品牌资产，覆盖深浅色 Logo、透明图标与 GitHub 社交预览。
- 新增 SVG favicon 和包含 16/32/48/64/128/256 像素图像的多分辨率 `favicon.ico`。

### Changed
- Dashboard header、内置文档侧边栏与文档首页统一使用新的 AGW 品牌图标。
- README 和镜像内品牌校验改用新资产，并增加 SVG、PNG 与 ICO 结构校验。

## [3.19.0-agw.15] - 2026-11-10

### Changed
- 中文文档侧边栏使用文档中文标题，插件名和 API 术语等专有名词保持原文。
- 移除 Docusaurus 的 Tabs/TabItem 导入和组件标签，保留全部示例内容。

## [3.19.0-agw.14] - 2026-11-09

### Changed
- 移除文档开头的 API7.ai 教程署名，覆盖全部中英文文档。
- 移除 `getting-started/README` 页面及其导航入口，相关链接改为首个入门教程或安装指南。

## [3.19.0-agw.13] - 2026-11-09

### Fixed
- 兼容旧版生成的缺失语言和版本前缀的文档 URL，自动跳转到当前语言的正确路径。

## [3.19.0-agw.12] - 2026-11-09

### Fixed
- 文档目录中的缺失静态文件返回 `404`，不再错误回退到 Dashboard 首页。
- 嵌套文档页面始终加载所属语言的根侧边栏，避免导航栏消失。

## [3.19.0-agw.11] - 2026-11-09

### Fixed
- 修复内置文档的相对链接和图片路径丢失语言、版本或站点前缀的问题。
- 修复点击侧边栏或正文文档链接后显示空白的问题。
- 修复中文文档中的内部页面链接错误跳转到英文文档或静态 Markdown 文件的问题。

## [3.19.0-agw.10] - 2026-11-09

### Added
- 在 Dashboard 内置中英文 AGW 文档，默认中文，并提供本地 `/ui/docs/` 入口。
- 文档构建会过滤社区、用户案例、博客和上游品牌资源，并记录外部图片来源。

### Changed
- Dashboard header 恢复“文档”入口，指向本地文档并保留 Dashboard 当前操作状态。
- 移除镜像体积门禁，文档随基础镜像按构建结果发布。
- 更新 Node 文档/UI builder 基础镜像到当前 `22-alpine` digest。

### Fixed
- 修复 Admin UI 将 `/ui/docs/` 目录请求回退到 Dashboard 首页的问题。

## [3.19.0-agw.9] - 2026-11-05

### Added
- 新增面向发布的 CHANGELOG，并在构建校验和 GitHub Release 流程中检查当前版本条目。

### Changed
- 精简最终镜像层：在 builder 阶段清理 OpenResty 头文件、静态库、pkgconfig 和文档；
  复用已有 OpenResty 二进制，避免最终镜像重复打包。

### Fixed
- 更新 Ubuntu 最终镜像中的 apt 安全补丁，保持基础镜像 pin 不变。

## [3.19.0-agw.7] - 2026-11-05

### Changed
- Dashboard 改为基于上游最新源码的精确 commit 构建。
- 移除上游 Dashboard 文档链接、Logo 和翻译入口。

### Fixed
- zlib 源码下载增加备用源并继续校验 SHA256。
- Trivy 报告未修复漏洞，但仅对可修复漏洞阻断发布。

## [3.19.0-agw.6] - 2026-10-31

### Added
- 增加同 SNI 普通 TLS 与 TLCP/NTLS 双栈支持。
- 内置 AGW 品牌化的 Admin Dashboard，并支持 SSL 双证书展示。

### Fixed
- 修复 SSL 详情页在私钥字段被隐藏时的 Dashboard 错误。
- 修复 Admin UI 的 Server header 和缓存头行为。

## [3.19.0-agw.1] - 2026-10-31

### Added
- 首个 AGW 3.19.0 独立发行版，交付 openEuler 24.03 LTS SP4 和 Ubuntu 24.04
  两个镜像变体。
- 基于 Tongsuo 8.5.0 提供 NTLS/TLCP SM2 双证书支持。
- 支持可配置的 AGW `Server` 头。

[3.21.0-agw.4]: https://github.com/scott-wong/agw/releases/tag/v3.21.0-agw.4
[3.21.0-agw.1]: https://github.com/scott-wong/agw/releases/tag/v3.21.0-agw.1
[3.20.0-agw.1]: https://github.com/scott-wong/agw/releases/tag/v3.20.0-agw.1
[3.19.0-agw.16]: https://github.com/scott-wong/agw/releases/tag/v3.19.0-agw.16
[3.19.0-agw.15]: https://github.com/scott-wong/agw/releases/tag/v3.19.0-agw.15
[3.19.0-agw.14]: https://github.com/scott-wong/agw/releases/tag/v3.19.0-agw.14
[3.19.0-agw.13]: https://github.com/scott-wong/agw/releases/tag/v3.19.0-agw.13
[3.19.0-agw.12]: https://github.com/scott-wong/agw/releases/tag/v3.19.0-agw.12
[3.19.0-agw.11]: https://github.com/scott-wong/agw/releases/tag/v3.19.0-agw.11
[3.19.0-agw.10]: https://github.com/scott-wong/agw/releases/tag/v3.19.0-agw.10
[3.19.0-agw.9]: https://github.com/scott-wong/agw/releases/tag/v3.19.0-agw.9
[3.19.0-agw.7]: https://github.com/scott-wong/agw/releases/tag/v3.19.0-agw.7
[3.19.0-agw.6]: https://github.com/scott-wong/agw/releases/tag/v3.19.0-agw.6
[3.19.0-agw.1]: https://github.com/scott-wong/agw/releases/tag/v3.19.0-agw.1
