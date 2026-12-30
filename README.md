# 世界地球·隐私地图（Android / HarmonyOS 兼容尝试）

这是现有网页地图的 Android Studio 工程，使用原生 Android WebView 容器加载本地内置地图页面。

## 当前功能
- 内置 3D 地球网页界面、国家搜索和缩放控制。
- 最大放大范围由网页逻辑限制为约 1 km 横向跨度。
- 道路瓦片在线加载，按网页中配置的地图源顺序尝试备用源。
- 不申请 GPS/定位、通讯录、相册、电话或设备标识权限。
- 仅申请 `INTERNET` 权限；地图服务会看到网络请求 IP 和瓦片坐标。
- 地图 HTML 内置在 APK 中，首次打开不需要从网站下载页面本身。

## 在平板上云端编译 APK（推荐）
工程已附带 GitHub Actions 自动构建工作流：`.github/workflows/build-apk.yml`。

1. 在浏览器登录 GitHub，创建一个新的 **Private** 仓库（建议私有）。
2. 将本工程文件夹内的全部文件和文件夹上传到仓库根目录。不要只上传 ZIP 压缩包；需要先解压，再上传里面的内容。务必包含 `.github/workflows/build-apk.yml`。
3. 上传完成后，打开仓库的 **Actions** 页面，选择 **Build Android APK**。
4. 点 **Run workflow**（如果没有显示，先刷新页面；或者上传到 `main` 分支后会自动触发）。
5. 等待构建完成，进入该次运行页面，在 **Artifacts** 区域下载 `WorldPrivacyMap-debug-apk`。
6. 解压下载的 Artifact ZIP，得到 `app-debug.apk`，在平板上点开安装。

### 签名说明
该流程生成的是 **Debug APK**。Android Gradle Plugin 会自动用临时 debug keystore 签名，因此可用于个人测试和安装，无需自己创建密钥或输入密码。它不是正式发布签名；不要把它当作长期发布密钥。每次云端构建可能使用不同的 debug 密钥，更新安装时若签名不一致，可能需要先卸载旧版本再安装新版本（可能导致应用数据丢失）。

## 本地编译
1. 安装 Android Studio 和 Android SDK Platform 35。
2. 打开本目录，等待 Gradle Sync。
3. 选择 **Build → Build Bundle(s) / APK(s) → Build APK(s)**。
4. Debug APK 通常位于 `app/build/outputs/apk/debug/app-debug.apk`。

## 鸿蒙设备
本工程生成的是 Android APK，不是原生 HarmonyOS 应用。部分 HarmonyOS 设备/版本支持安装 Android APK，部分设备（尤其不提供 Android 兼容环境的版本）不支持。请以平板系统的安装提示为准。

## 隐私与网络
应用不调用 Android 定位 API。网页会访问公开 GeoJSON 数据源和在线地图瓦片服务，因此联网服务可看到 IP 及所请求资源。要完全避免第三方获知地图浏览区域，需要离线地图数据或自托管瓦片服务。
