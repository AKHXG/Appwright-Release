# 版本记录

- v0.7.0-checker：资源检查器接进 COMPILE（错误挡构建、警告进日志），自检改走 LiteBuildService 全流程

- v0.6.0-install：端到端闭环落地（PackageInstaller 会话、失败结果翻译、主界面「自检」一键打包+安装）；主应用补品牌图标

- v0.5.0-adaptive-icon：自适应图标落地（安全区前景 + 边缘主色背景），默认品牌标改矢量重绘
- v0.4.0-icon：图标替换（10 个 mipmap 密度），零资源表改动
- v0.3.0-lite：壳容器 R8 瘦身、用户密钥库签名、安装前置检查
- v0.2.0-lite：LITE 打包链跑通（AXML 改写 + ZIP 重建 + v2 签名）
- v0.1.0-alpha：模块骨架与编辑器界面
