# 合衫操盘台 · 移动端封装工程（Android / iOS）

本工程使用 **Capacitor** 将 `https://qc-qc.fanrensuyi.online` 封装为原生手机端壳，并附带 **GitHub Actions** 云端自动打包脚本。

## 如何使用云端自动打包（无需本地装 Android Studio / Xcode）

1. 在 GitHub 上新建一个仓库，将本目录（`hs-workbench-mobile`）内的所有文件推送到该仓库的 `main` 分支。
2. 打开仓库页面的 **Actions** 标签页，等待 `Build Mobile Apps (Android APK & iOS)` 运行完成（约 3~5 分钟）。
3. 在构建结果的 **Artifacts** 中下载：
   - `hs-workbench-android-apk`：解压后即可直接安装到安卓手机。
   - `hs-workbench-ios-unsigned`：未签名的 `.ipa`（需用 Apple 开发者证书签名、TestFlight 或自签工具安装到 iPhone）。

## 本地编译（若本机已安装 Android Studio / Xcode）

```bash
npm install
npx cap add android
npx cap add ios
npx cap sync
npx cap open android   # 在 Android Studio 中打包 APK
npx cap open ios       # 在 Xcode 中签名并打包 IPA
```
