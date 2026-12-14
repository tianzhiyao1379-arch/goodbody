# TZY 安卓 APP 打包与安装指南

本压缩包包含你刚刚定制完成的 **TZY 动作视频姿态与准确度分析** 完整代码，提供 3 种装到安卓手机的方法：

## 方法一：免装开发环境，GitHub 云端自动生成 `.apk`（最推荐）
1. 在 GitHub 新建一个仓库（公开或私有均可），将本压缩包解压后的全部文件上传到仓库根目录。
2. 打开仓库顶部的 **Actions** 页面，点击 **Build Android APK** -> **Run workflow**（首次 push 也会自动触发）。
3. 等待约 2 分钟编译完成，在页面底部 **Artifacts** 点击下载 `TZY-Android-APK`，解压出 `app-debug.apk` 发到安卓手机点击即可安装。

## 方法二：用 Android Studio 本地一键出包 `.apk`
1. 解压本压缩包，用 Android Studio 选择 **Open** 打开根目录。
2. 等待 Gradle 自动同步完成。
3. 顶部菜单点击 **Build -> Build Bundle(s) / APK(s) -> Build APK(s)**，生成的安装包位于 `app/build/outputs/apk/debug/app-debug.apk`。

## 方法三：30 秒免编译安装到手机桌面（PWA）
1. 将压缩包内的 `pwa_web/` 文件夹直接拖到 **Netlify Drop**（https://app.netlify.com/drop）或部署到 Cloudflare Pages / Vercel。
2. 用安卓 Chrome 打开生成的 HTTPS 网址，点右上角菜单 -> **添加到主屏幕**，即可像原生 APP 一样全屏运行。
