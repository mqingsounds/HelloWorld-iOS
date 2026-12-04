# Hello World（iOS）

一个最小的 SwiftUI Hello World 应用，走「云端编译 + Windows 免费侧载」路线，**全程 0 元**。

## 需要准备的东西（都免费）

1. **GitHub 账号** —— 用来放代码并触发云端编译。
2. **Apple ID** —— 免费即可，签名用（建议单独用一个，别用主力 Apple ID 更稳妥）。
3. **Windows 电脑** 上装：
   - [Sideloadly](https://sideloadly.io/)（签名 + 安装工具）
   - **苹果官网**的 [iTunes](https://www.apple.com/itunes/) 和 [iCloud](https://support.apple.com/en-us/103232)（提供驱动，**不要用微软商店版**）
4. iPhone + 一条**能传数据**的线（充电线可能不行）。

## 第一步：把代码推到 GitHub 触发云端编译

1. 在 GitHub 网页上新建一个仓库，名字随意（如 `HelloWorld-iOS`），选 **Public**，不要勾选初始化 README。
2. 把本文件夹（`HelloWorld-iOS` 里的所有内容）推上去：

```bash
cd C:\Users\13242\HelloWorld-iOS
git init
git add .
git commit -m "hello world ios"
git branch -M main
git remote add origin https://github.com/<你的用户名>/HelloWorld-iOS.git
git push -u origin main
```

3. 推上去后，GitHub 会自动跑 `.github/workflows/build-unsigned.yml`（首次可在仓库的 **Actions** 页手动点 **Run workflow**）。
4. 等构建跑完（约几分钟），进 **Actions → 这次运行 → 页面底部 Artifacts**，下载 `HelloWorld-unsigned`（解压得到 `HelloWorld-unsigned.ipa`）。

> 想改显示文字：编辑 `HelloWorld/ContentView.swift` 里的 `"Hello, World!"`，push 后重新构建即可。

## 第二步：用 Sideloadly 签名并安装到 iPhone

1. 装好 **Sideloadly** 和苹果官网的 **iTunes + iCloud**。
2. iPhone 用数据线连电脑，解锁，手机上点 **“信任此电脑”**。
3. 打开 Sideloadly，把 `HelloWorld-unsigned.ipa` 拖进去。
4. 设备列表里选你的 iPhone，填入 Apple ID（会要一次性短信/验证码），点 **Start**。
5. 装完后在 iPhone 上：
   - **设置 → 通用 → VPN 与设备管理** → 点你的 Apple ID → **信任**
   - **设置 → 隐私与安全性 → 开发者模式** → 打开（首次装才会出现）

App 图标会出现在主屏，点开就是 “Hello, World!”。

## 重要限制（免费 Apple ID）

- **7 天过期**：免费签名 7 天后失效，需重新用 Sideloadly 装一次（它支持 Wi-Fi 自动刷新）。
- **最多 3 个**侧载应用同时存在。
- 这是**个人使用**的方式；想长期开发/上架 App Store，需注册 Apple 开发者计划（$99/年），走 TestFlight。

## 关于“调试”

云端编译 + 侧载只能做到**安装并运行**。真正的断点调试（Xcode 调试器）只能在 macOS 上用 Xcode 做，Windows 上无法实现。Hello World 本身不需要调试。

## 常见问题

- **构建报 `scheme HelloWorld not found`**：进 Actions 日志确认 `xcodegen generate` 成功；若失败，到仓库页面点 **Re-run jobs** 再试。
- **手机识别不到**：换数据线；确认装的是**苹果官网** iTunes/iCloud；重启电脑上的 `Apple Mobile Device Service` 服务。
- **“未受信任的开发者”**：按上面第二步第 5 条去信任即可。