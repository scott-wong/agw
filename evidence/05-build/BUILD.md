<!-- 由 `scripts/gen-evidence.py` 生成；不要手工修改。 -->
# 构建链

`packaging/docker/Dockerfile` 有一个 documentation builder、一个 Admin UI builder、
两个发行版 builder 和两个 final stage：

```text
docs-builder       -> both final stages
dashboard-builder  -> both final stages
openeuler-builder -> openeuler-final
ubuntu-builder    -> ubuntu-final
```

每个 builder 在目标发行版内独立完成：

1. 安装构建依赖；
2. 从已校验归档构建 PCRE2 `10.49` 与 zlib `1.3.2`；
3. 构建 Tongsuo `8.5.0`，启用 `enable-ntls`；
4. 按 API7 runtime `apisix-runtime/1.4.3` 口径构建 OpenResty
   `1.31.8.1`，并由 `apisix-nginx-module
   1.20.4` 将 NGINX 核心升级到
   `1.31.9`；
5. 安装 LuaRocks `3.12.0`，构建 APISIX 依赖并安装
   APISIX `3.21.0`。

应用 `nginx-1.31.9.patch` 后，`openresty -v` 显示 `openresty/1.31.9.1`；
这是 OpenResty 的组合版本字符串，源码归档基线仍是 `1.31.8.1`。

APISIX 源码发布包不包含已构建的 Admin UI。CI 在每次 workflow 开始时只解析一次
`apache/apisix-dashboard` 的固定 commit，下载该 commit 的源码归档，并由
`dashboard-builder` 使用 Node `22-alpine`、pnpm
`12.16.1` 执行 lint、单测和生产构建。两个镜像变体共享同一
commit；上游 master 变化不会改变同版本的 Dashboard 源码。

AGW 源码补丁将页面标题和动态 `document.title` 统一为 `AGW Dashboard`，替换
APISIX Logo/favicon 为 AGW SVG 品牌资产，移除语言菜单翻译 CTA、恢复指向本地
`/ui/docs/` 的文档入口，并保留 SSL 详情页对隐藏私钥字段的兼容修复。文档由
`docs-builder` 从当前
APISIX `3.21.0` 源码归档构建，过滤非产品内容、完成 AGW 品牌替换，
并本地化可获取的外部图片。

final stage 只复制运行目录，不带编译器、头文件、静态库或包管理器缓存。私有库通过
RPATH 定位，不设置全局 `LD_LIBRARY_PATH`，避免污染 `dnf`、`git` 等系统工具使用的
OpenSSL ABI。

openEuler RPM 依赖优先从境外 XTOM 镜像获取，ACCUM 回退，官方源最后；RPM 仍启用
openEuler GPG 校验。GitHub Actions 使用 GHA BuildKit 缓存保存已验证的 builder
阶段，源码归档由 `actions/cache` 保存。
