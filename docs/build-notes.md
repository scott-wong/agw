# 构建链路说明

## 总览

`packaging/docker/Dockerfile` 有五个主要 target：

```text
dashboard-builder   Node 22 Alpine 内从 Dashboard 源码构建 AGW Dashboard
openeuler-builder   openEuler 24.03 LTS SP4 内编译运行时与 APISIX
ubuntu-builder      Ubuntu 24.04 内独立编译运行时与 APISIX
openeuler-final     干净 openEuler 基础镜像 + 对应运行时 + Dashboard
ubuntu-final        干净 Ubuntu 基础镜像 + 对应运行时 + Dashboard
```

不存在跨发行版复制运行时目录。最终阶段不包含 gcc、g++、make、开发头文件、静态库
或包管理器构建缓存。

## 源码准备

`make fetch` 执行 `scripts/verify-baseline.sh`：

1. 用 `git ls-remote` 校验 APISIX、OpenResty、Tongsuo、build-tools、PCRE2 和
   7 个运行时模块的 tag commit。
2. 下载锁定归档到 `distfiles/`，逐个校验 SHA256。
3. 校验测试 etcd 镜像的 index digest；操作系统基础镜像仍按 digest 构建，但不再
   在 CI 中远程复核 SHA256 或 tag。
4. 把 APISIX 源码解压到 `build/src/`，供静态检查与自研比例统计使用。

Docker 构建只读取已经校验过的 `distfiles/`，不会在 Dockerfile 中执行未校验的
版本发现。

APISIX 源码发布包不包含已构建的 Admin UI。每次 workflow 开始时解析一次
`apache/apisix-dashboard` master HEAD，下载该精确 commit 的源码归档并记录
SHA256。`dashboard-builder` 在 Node `22-alpine` 中安装 pnpm `12.16.1`，执行
frozen install、lint、上游单测和生产构建；两个镜像变体共享同一 commit。

AGW 源码补丁把页面标题和动态 `document.title` 统一为 `AGW Dashboard`，用
AGW 深浅色图标替换上游 Logo/favicon，恢复指向本地 `/ui/docs/` 的入口，移除
翻译 CTA，并保留 SSL 详情页对隐藏私钥字段的兼容修复。

## 运行时

`scripts/build-apisix-runtime.sh` 在目标发行版内：

1. 从源码编译 PCRE2 `10.49` 到 `/usr/local/openresty/pcre`。
2. 从源码编译 zlib `1.3.2` 到 `/usr/local/openresty/zlib`。
3. 编译 Tongsuo `8.5.0` 到 `/usr/local/openresty/tongsuo`，参数包含
   `shared enable-ntls zlib`，并统一使用 `--libdir=lib`。
4. 运行模块自带的 `patch.sh`；`apisix-nginx-module 1.20.4` 将 OpenResty
   `1.31.8.1` 内的 NGINX 核心升级到 `1.31.9`，`ngx_multi_upstream_module 1.4.1`
   继续适配同一 OpenResty 基线。
   wasmtime C API `v0.38.1` 不再由模块脚本临时下载，而是从已校验归档解压。
5. 按 API7 runtime `1.4.3` 口径构建 OpenResty，链接 Tongsuo、PCRE2 与 zlib，
   并用 `ldd` 断言动态库来源。

应用 `nginx-1.31.9.patch` 后，`openresty -v` 输出为 `openresty/1.31.9.1`，这是
OpenResty 使用 `NGINX_VER="openresty/" NGINX_VERSION ".1"` 生成的组合字符串；
OpenResty 源码归档仍然是 `1.31.8.1`。

`nginx` 刻意不传 `--with-openssl=`。该选项会用 Nginx 自己的参数重新配置源码，
破坏 Tongsuo 的 `enable-ntls` 口径；AGW 通过 include、library path 和 rpath 链接
动态 Tongsuo。

## APISIX

`scripts/install-luarocks.sh` 用 OpenResty 的 LuaJIT 安装固定版本 LuaRocks。
`scripts/install-apisix.sh`：

1. 解压 APISIX `3.21.0`，按文件名顺序应用 `patches/apisix/*.patch`。
2. 用 LuaRocks 构建依赖和 APISIX CLI。
3. 注入 `-DXMLSEC_NO_RIPEMD160=1`，适配 Tongsuo 不再导出
   `EVP_ripemd160` 的现实。
4. 组装 `/usr/local/apisix`、`/usr/local/bin/apisix` 与依赖树。

跟踪补丁做四件事：

- 增加 `apisix.server_header` 默认值 `agw`；
- 用 JSON Schema 拒绝空值、控制字符、首尾空白和超长值，并允许 `false`；
- 把 `gm` 加入默认插件表。
- 扩展 `gm.lua`，在 SM2 双证书之后安装同一 SNI 的普通 TLS 证书，实现普通
  HTTPS 与 TLCP 共用监听端口。

## 最终阶段

`scripts/install-runtime-deps.sh` 只安装运行库，并断言不存在 gcc/make。
运行时不设置全局 `LD_LIBRARY_PATH`；OpenResty、Tongsuo 与 APISIX 原生模块通过
RPATH 定位私有库，避免污染 `dnf`、`git` 等系统工具使用的 OpenSSL ABI。
`scripts/prepare-image.sh`：

- 清理 OpenResty 安装产生的头文件、静态库和 pkgconfig；
- 运行 `apisix init` 与 `openresty -t`；
- 断言 CLI 默认 `Server` 头为 `agw`，且默认插件表包含 `gm`；
- 从 `dashboard-builder` 复制 UI，并断言 AGW 标题、SVG Logo、SVG/ICO favicon、
  JavaScript/CSS 静态资源、Dashboard 来源文件和本地文档存在，且翻译 CTA 不进入
  镜像；
- 把 `logs` 与五个 `*_temp` 目录授予 `65534:65534`，对应 `nobody` worker；
- 写入镜像来源、运行用户与 Tongsuo CVE 对标状态。

最终镜像不设置 `USER`，继承基础镜像默认用户。当前 openEuler 与 Ubuntu 基础镜像
默认均为 root。

## CI

`build-openeuler.yml` 与 `build-ubuntu.yml` 是两个独立工作流，各自包含基线检查和
镜像门禁，不互相等待：

- openEuler 构建优先使用德国 XTOM 镜像、瑞典 ACCUM 镜像回退，RPM 仍由基础镜像
  内置的 openEuler GPG key 校验；`debuginfo`、`source` 与 `update-source` 仓库关闭；
- openEuler GHA BuildKit 缓存使用 `mode=max`，同时保存 builder 阶段，避免脚本或
  补丁未变化时重复编译 Tongsuo 与 OpenResty；
- `smoke-docker.sh`：运行时、默认/自定义/关闭 `Server` 头、无重复头、非法值拒绝、
  standalone 模式、SM2 双证书 TLCP 握手、普通 TLS/TLCP 同 SNI 双栈；
- `smoke-etcd.sh`：外置 etcd、Admin API、数据面、Dashboard 静态资源与回退；
- Playwright：Ubuntu 候选/最终镜像启动真实浏览器，校验标题、品牌、菜单、路由和
  SSL 详情页；该门禁阻断发布；
- Syft：两个变体各自生成 CycloneDX SBOM；
- Trivy：唯一阻断扫描器，`HIGH,CRITICAL` + secret；无上游修复版本的漏洞只进入
  完整文本报告，不阻断；
- openEuler 的 `dnf updateinfo --security`：仅非阻断证据。

`publish.yml` 仍按正式发布契约要求两个 candidate 都通过后再提升；日常构建阶段
则拆成两个独立流水线，先把单个变体跑通，不因另一个变体失败而阻塞。

## 证据生成

`scripts/gen-evidence.py` 从 `VERSION`、`scripts/baseline.env`、`patches/`、
`modules/` 与 `build/src/` 生成 `evidence/` 下的当前交付文档和自研比例 JSON。
修改基线、版本或补丁后执行 `make evidence`；`make verify` 会以只读模式检查生成
文件是否过期。单次 CI 的 digest、SBOM、SARIF 和扫描输出仍以 Actions artifact 为准。

## 版本不可变性

`VERSION` 是唯一事实源，当前为 `3.21.0-agw.4`。Git tag 必须是
`v<版本>`。正式镜像标签不得移动；重新发布必须 bump `VERSION`。
