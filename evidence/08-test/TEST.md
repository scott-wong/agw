<!-- 由 `scripts/gen-evidence.py` 生成；不要手工修改。 -->
# 自动测试

## 静态与基线

- 校验 APISIX、OpenResty、Tongsuo、PCRE2、7 个运行时模块的 tag/commit 与归档哈希。
- 校验 etcd 测试镜像的 index digest；openEuler、Ubuntu、Node UI builder 按
  immutable digest 构建，不在 CI 中远程复核 SHA256 或 tag。
- 验证跟踪补丁可应用、Lua 语法、workflow YAML、shell 语法与去字符门禁。
- 以 `--check` 验证本目录生成文件与 `VERSION`/基线/补丁/模块事实一致。

## 镜像冒烟

- 最终镜像无 gcc、g++、make。
- 最终镜像不设置全局 `LD_LIBRARY_PATH`。
- OpenResty、APISIX CLI、捆绑 PCRE2/zlib 与 `lua-resty-limit-traffic` 可加载。
- Admin UI 由 Dashboard 源码构建，入口与 JavaScript/CSS 静态资源已打包；`/ui/`、
  静态资源和 SPA fallback 可通过 Admin API 端口访问。
- 页面 `<title>` 与动态标题为 `AGW Dashboard`；AGW Logo/favicon 随包交付，
  翻译 CTA 不进入构建产物；文档入口指向本地 `/ui/docs/`。
- 默认 `Server: agw`；自定义值生效；`false` 完全抑制；非法值被 schema 拒绝。
- Admin UI 的 SSL 详情页兼容 Admin API 隐藏私钥后缺失的 `keys` 字段。
- Playwright 在 APISIX 3.21.0 上验证桌面/移动 AGW 品牌与 Logo、无翻译 CTA、
  本地文档、路由详情和 SSL 详情页；文档默认中文并支持 English。
- 真实 APISIX 进程验证同 SNI 普通 TLS 与 TLCP 双栈。
- TLCP ECC 与 ECDHE strict 的 GCM/CBC 套件完成 NTLSv1.1 握手并通过证书链校验。
- Server Header 冒烟在容器内规范化夹具权限，并拒绝 worker 初始化错误。
- standalone 文件驱动可启动。
- 外置 etcd 下 Admin API 与数据面均可启动并返回配置后的 `Server` 头。

## 供应链

- Syft 生成 CycloneDX JSON。
- Trivy 执行阻断式 HIGH/CRITICAL 漏洞与 secret 扫描；无修复版本漏洞只进入证据报告。
- openEuler 额外采集非阻断 `dnf updateinfo --security`。
