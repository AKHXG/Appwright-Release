# Appwright · 发行版分发

**在安卓平板上做 App 的 App。** 不用电脑、不用 Android SDK、不用 Gradle：编辑、构建、签名、装到本机，全在设备上完成。

这个仓库只放**可直接安装的产物**和版本说明；源码在私有仓库 `AKHXG/Appwright`。

## 下载

最新版本就在本仓库的 Releases：[v0.7.0 · 检查器接入流水线](https://github.com/AKHXG/Appwright-Release/releases/latest)

| 产物 | 说明 |
| --- | --- |
| `appwright-ide-0.7.0-debug.apk` | **Appwright 本体**（9.7MB，debug 未开 R8）。装上点右下角「自检」：九阶段流水线 + 资源检查器 + 系统安装一次跑完 |
| `appwright-lite-sample.apk` | LITE 模式样例包，默认品牌图标（圆形/方圆遮罩自适应） |
| `appwright-lite-sample-custom-icon.apk` | 同一份样例换成自定义图标，用来对比替换效果 |

安装：

```bash
adb install -r appwright-ide-0.7.0-debug.apk
# 或在平板上直接点开安装（需允许「安装未知来源应用」）
```

装好后第一次点「自检」，系统会要求给 Appwright「安装未知应用」的授权，授权页会自己弹出来。

历史版本在源码仓库的 releases 里（v0.1.0 ~ v0.4.0）。

## 这些包是什么

不是 IDE 安装包，而是 **LITE 打包链的产物**：把一份网页（`index.html` + 资源）塞进一个只有 37KB 的壳容器，重签成可安装 APK。

所以样例包里打开就是一个演示页（「随手记」），用来验证三件事：装得上、打得开、桌面图标对。

## 能力现状

| 环节 | 状态 |
| --- | --- |
| 壳容器 | 37KB，R8 全开，classes.dex 3.1KB，release 构建类型 |
| 打包 | 二进制清单改写 + ZIP 重建（STORED 4 字节对齐）+ v2 签名，全程不依赖 aapt2/apksigner |
| 检查器 | BUILTIN 分级已接进 COMPILE：缺资源引用、绝对路径挡构建；缺 viewport、明文 http 只警告 |
| 签名 | 内置调试密钥库，或导入用户 PKCS12/JKS；`apksigner verify` 外部复核通过 |
| 安装 | `PackageInstaller` 会话 + 结果翻译（12 个已知失败码各自有建议）+ 安装前置检查；端到端自检已在主界面接通 |
| 图标 | 10 个 mipmap 密度 + 自适应图标（安全区前景、边缘主色背景），资源表零改动 |
| 编辑器界面 | Compose 三断点布局（单栏/双栏/三栏），骨架已通 |

## 为什么要自己写打包链

安卓上装不了 Android SDK，也就没有 aapt2 和 apksigner。整条链路只能自己实现：

1. **二进制清单改写**：`AndroidManifest.xml` 在 APK 里是 AXML 二进制格式，改包名/应用名要自己解析字符串池与属性表；
2. **ZIP 重建**：签名要求条目 STORED 且 4 字节对齐；
3. **APK Signature Scheme v2**：内容是分块摘要，网上流传的「三段各自 SHA-256 再合并」是错的，正确的是每块 `SHA-256(0xA5 ‖ 长度 ‖ 块内容)`、整体 `SHA-256(0x5A ‖ 块数 ‖ 各块摘要)`，否则 apksigner 一定报 `CHUNKED_SHA256 digest mismatch`。

细节写在源码仓库的 `docs/03-lite-build-chain.md`。

## 路线

- **EMBEDDED**：设备内编译 Kotlin 源码（需要自带编译器与 dex 生成）
- **ASSISTED**：远端构建，设备只负责编辑与签名
- 安装流程接入 `PackageInstaller` + `FileProvider`，去掉「手动找包」
- 检查器体系（`Checker` 四级）接入九阶段流水线

## 许可

产物仅供试用；源码仓库暂不公开。
