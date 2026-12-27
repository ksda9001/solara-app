# Solara App — Android 客户端原型

[English](README.en.md)

Solara 的 Android 客户端原型，使用 Kotlin 与 Jetpack Compose 构建原生容器，并在 WebView 中加载网页播放器。相关网页项目：[Solara](https://github.com/ksda9001/Solara)。

## 当前实现

- Compose 界面与 WebView 集成。
- 网页导航、系统返回键与全屏网页内容处理。
- JavaScript、DOM 存储以及浏览器控制台日志支持。
- 应用图标和深浅色主题资源。

此项目本身不是独立音乐解码器；实际曲库、播放、授权及网络服务取决于加载的站点。

## 构建

使用支持项目 Gradle 配置的 Android Studio、JDK 17 或兼容版本和 Android SDK 35。Manifest/Gradle 声明最低 Android API 24，目标 API 35。

```sh
./gradlew assembleDebug
```

Windows 命令为 `gradlew.bat assembleDebug`。构建成功后通常可在 `app/build/outputs/apk/debug/` 找到调试 APK。未在本次文档核对中执行构建或安装。

## 安全注意事项

当前 WebView 原型包含继续处理 SSL 错误和允许混合内容的宽松设置，不适合在正式环境处理账户、敏感信息或不受信任网页。正式发布之前应恢复严格的 TLS 验证、限制内容来源和审查 WebView 安全配置。仅播放拥有相应使用权的音频内容。

## 结构

| 路径 | 作用 |
| --- | --- |
| [MainActivity.kt](app/src/main/java/com/nornsinteractive/solara/MainActivity.kt) | Compose 与 WebView 主入口 |
| [app/build.gradle.kts](app/build.gradle.kts) | 应用版本、SDK 与依赖 |
| [gradle/libs.versions.toml](gradle/libs.versions.toml) | 依赖版本管理 |
| [app/src/main/res](app/src/main/res) | 主题、图标与 Android 资源 |

## 许可证

仓库未提供独立许可证文件；网页端的单独许可不应自动推定适用于本项目。
