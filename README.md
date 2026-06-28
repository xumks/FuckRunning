# FuckRunning

> 一个基于 Android + Xposed 的学习研究项目，用于演示 Xposed Hook、Google Maps 定位展示、模拟位置权限与传感器数据拦截等实现方式。

More information is available in this article: <https://acgmiao.com/post/fuckrunning/>.

## 免责声明

本项目仅用于 Android 安全研究、Xposed 框架学习和本地实验。请勿将本项目用于绕过第三方应用规则、破坏服务条款、作弊或任何未授权场景。因不当使用产生的风险和责任由使用者自行承担。

## 功能概览

- Xposed 模块声明与入口配置，入口类为 `com.acgmiao.dev.fuckrunning.MainHook`。
- 对自身测试页面进行 Hook，用于验证 Xposed 模块是否生效。
- 针对目标包名 `com.zjwh.android_wh_physicalfitness` 的部分检测方法进行 Hook 演示。
- 拦截传感器事件，演示加速度传感器、计步器和步数检测器数据处理逻辑。
- 集成 Google Maps，展示当前位置、地图点击标记和定位权限申请流程。
- 包含 GPS 到 GCJ 坐标转换、距离计算、权限辅助等工具类。

## 技术栈

- Android Gradle Plugin `3.5.2`
- Java
- Android Support Library `25.4.0`
- ConstraintLayout `1.0.2`
- Google Play Services Maps `11.8.0`
- XposedBridge API `54`
- JUnit `4.12`

## 项目结构

```text
.
├── app/
│   ├── build.gradle
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml
│       │   ├── assets/xposed_init
│       │   ├── java/com/acgmiao/dev/fuckrunning/
│       │   │   ├── MainHook.java
│       │   │   ├── MyLocationApplication.java
│       │   │   ├── activity/
│       │   │   └── util/
│       │   └── res/
│       ├── debug/
│       └── release/
├── build.gradle
├── settings.gradle
├── gradlew
├── gradlew.bat
└── README.md
```

## 核心文件

- `app/src/main/java/com/acgmiao/dev/fuckrunning/MainHook.java`：Xposed Hook 入口，包含测试 Hook、目标应用 Hook 和传感器事件处理逻辑。
- `app/src/main/java/com/acgmiao/dev/fuckrunning/activity/MainActivity.java`：主页面，提供 Hook 测试按钮和地图入口。
- `app/src/main/java/com/acgmiao/dev/fuckrunning/activity/MapsActivity.java`：Google Maps 页面，处理定位权限、当前位置更新、地图点击标记等。
- `app/src/main/assets/xposed_init`：Xposed 模块入口声明。
- `app/src/main/AndroidManifest.xml`：应用权限、Xposed 元数据、Activity 与 Google Maps API Key 引用配置。

## 运行环境

- Android Studio 3.x 或兼容旧版 Gradle 插件的 Android Studio 版本
- JDK 8
- Android SDK Platform 25
- Android SDK Build Tools 26.0.2
- 可用的 Google Maps Android API Key
- 已安装 Xposed/LSPosed 环境的测试设备或模拟环境

## Google Maps API Key

项目的地图功能依赖 Google Maps Android API Key。出于安全考虑，不建议把真实 API Key 提交到 GitHub。

在本地运行前，请创建或编辑以下文件：

```text
app/src/debug/res/values/google_maps_api.xml
```

示例内容：

```xml
<resources>
    <string name="google_maps_key" templateMergeStrategy="preserve" translatable="false">YOUR_KEY_HERE</string>
</resources>
```

## 构建与运行

1. 使用 Android Studio 打开项目根目录。
2. 安装缺失的 Android SDK Platform 25 与 Build Tools 26.0.2。
3. 配置本地 `google_maps_api.xml`。
4. 将项目运行到测试设备。
5. 如需验证 Xposed 模块，在 Xposed/LSPosed 中启用模块并重启目标应用或设备。

Windows 命令行构建：

```powershell
.\gradlew.bat assembleDebug
```

macOS/Linux 命令行构建：

```bash
./gradlew assembleDebug
```

## 截图

当前仓库未包含应用截图。可以在运行后将截图放到 `docs/screenshots/`，再在 README 中引用。

## 注意事项

- `debug.keystore`、本地 Maps API Key、Gradle 构建产物和 IDE 本地配置不应提交到公开仓库。
- 项目使用较旧的 Android Support Library 与 Gradle 插件，如需长期维护建议升级到 AndroidX 与新版 Gradle。
- `jcenter()` 已停止维护，后续依赖解析可能需要迁移到 `mavenCentral()` 或其他可用仓库。
- Xposed Hook 逻辑依赖目标应用包名、类名和方法签名，目标应用更新后可能失效。

## License

本项目使用 LGPL-3.0 License，详见 `LICENSE`。
