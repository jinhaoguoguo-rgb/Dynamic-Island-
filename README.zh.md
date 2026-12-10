<p align="center">
<a href="README.md"><img src="docs/lang/ru-off.svg" height="46" alt="Русский"></a>&nbsp;&nbsp;<a href="README.en.md"><img src="docs/lang/en-off.svg" height="46" alt="English"></a>&nbsp;&nbsp;<a href="README.zh.md"><img src="docs/lang/zh-on.svg" height="46" alt="简体中文"></a>
</p>

<div align="center">

# 🏝️ 安卓灵动岛

**在任意安卓手机相机周围显示 iPhone 风格的灵动岛**

可回复的通知 · 导航 · 支付 · 带歌词的音乐 · 通话 · 计时器 · 下载 · 充电 · 手电筒 · 系统事件

[![版本 1.7.4](https://img.shields.io/badge/version-1.7.4-C6C3F7?style=for-the-badge&labelColor=1C1B22)](https://github.com/Arusaky/Dynamic-Island-/releases/latest)
[![下载量](https://img.shields.io/github/downloads/Akira9021/Dynamic-Island-/total?style=for-the-badge&label=downloads&color=34C759&labelColor=1C1B22)](https://github.com/Akira9021/Dynamic-Island-/releases)
[![构建](https://img.shields.io/github/actions/workflow/status/Akira9021/Dynamic-Island-/android.yml?style=for-the-badge&label=build&labelColor=1C1B22)](https://github.com/Akira9021/Dynamic-Island-/actions)
<br>
![Android 8+](https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=flat-square&logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-2.1-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white)
![无广告](https://img.shields.io/badge/ads-0-black?style=flat-square)

<img src="app/src/main/res/drawable-nodpi/release174_player.webp" width="820" alt="Waves 播放器与黑胶封面">

### [⬇️ 下载最新版本](https://github.com/Akira9021/Dynamic-Island-/releases/latest)

[新功能](#-174-新功能) · [功能](#-功能) · [安装](#-安装) · [手势](#-手势) · [设置](#️-设置) · [实现原理](#-实现原理)

</div>

> [!NOTE]
> 从 1.6.1 起，应用和岛屿支持英语和俄语；从当前版本起还支持简体中文——在“功能 → 通用 → 语言”中切换。括号中的俄语标签适用于旧版本。

---

## ✨ 1.7.4 新功能

- 首次启动时授予权限、选择岛屿材质并挑选活动。现在从设置向导到应用各处都支持简体中文。
- 可选择磨砂质感，并以 0.1 dp 的精度调整胶囊大小和位置。在支持的设备上，应用会使用安卓系统调色板。
- 试试 Waves 播放器样式和黑胶封面。在播放器上拖动可移动封面光晕。播放器向安卓提供保存操作时，可以保存 Spotify 曲目。
- 实验性均衡器无需访问音频，即可使用曲目的节拍数据。没有节拍数据时，会播放熟悉的动画。
- 展开岛屿中，天气与计时器、秒表、手电筒一同显示。Wi-Fi、耳机和 USB 各自有一个开关，用于连接和断开事件。

<img src="app/src/main/res/drawable-nodpi/release174_appearance.webp" width="820" alt="浅色与深色系统主题">

[完整更新日志](CHANGELOG.zh.md)

> [!IMPORTANT]
> 1.6.1–1.6.5 的更新使用兼容的签名证书，无需卸载。安卓可能要求你允许受限设置并重新开启无障碍。真机上的最终升级流程仍待验证。

---

## 📱 功能

<div align="center">
<img src="docs/preview-1.6.1.en.png" width="820" alt="岛屿：靠近读卡器支付、带金额的已支付、闹钟与睡眠环、已发送、新版本卡片、带百分比的下载与已更新">
</div>

<table>
<tr><th>卡片</th><th>胶囊中</th><th>点开后</th></tr>
<tr><td>🎵 <b>音乐</b></td><td>相机左侧显示封面，右侧是封面颜色的声波</td><td>封面、标题、同步歌词、进度拖动、⏪ ⏸ ⏩、音频输出</td></tr>
<tr><td>📞 <b>通话</b></td><td>来电时直接显示头像、姓名和按钮；通话中显示话筒、时长和波动</td><td>姓名、时长、挂断</td></tr>
<tr><td>⏳ <b>计时器</b></td><td>沙漏和倒计时，最后 10 秒变红</td><td>暂停按钮外的剩余时间环、取消；结束时响铃并振动</td></tr>
<tr><td>⏱️ <b>秒表</b></td><td>时间</td><td>暂停、重置、停止</td></tr>
<tr><td>⏰ <b>时钟</b></td><td>时钟的计时器或秒表——来自通知，或在通知关闭时从时钟界面读取；录屏时显示红色</td><td>大号时间、暂停状态、打开应用</td></tr>
<tr><td>🌙 <b>闹钟</b></td><td>响铃前 12 小时：月亮和起床时间；设置闹钟时显示“7:30 起床 · 睡眠 8 小时 15 分钟”横幅</td><td>iPhone 风格睡眠环：从现在到闹钟的弧线、闹钟时间和剩余睡眠</td></tr>
<tr><td>⬇️ <b>下载</b></td><td>应用图标和进度环（Google Play、Telegram…）</td><td>名称、进度条和百分比</td></tr>
<tr><td>🔦 <b>手电筒</b></td><td>黄色图标</td><td>类似 iOS 18 的光束卡片：滑动调亮度（Android 13+），点击关闭</td></tr>
<tr><td>🔔 <b>通知</b></td><td>大横幅：带头像和应用角标、名称、正文，以及“回复 / 标为已读”按钮</td><td>直接在岛内回复；点击打开应用，上滑忽略</td></tr>
<tr><td>🧭 <b>导航、打车、外卖</b></td><td>转向箭头和距离，打车与外卖显示到达时间</td><td>往哪转、到达时间、行程时长、打开</td></tr>
<tr><td>⚡ <b>充电</b></td><td>闪电、百分比和电池</td><td>充电进度条</td></tr>
<tr><td>🕐 <b>空闲岛屿</b></td><td>相机上方的小胶囊</td><td>时钟、日期、电池、1–99 分钟计时器、秒表、手电筒</td></tr>
</table>

如果有两个活动——比如音乐和计时器——第二个会移到岛屿旁的圆形**气泡**中。点击气泡可展开它。

### 🔔 事件

胶囊中的短提示，每一项都可以单独开启：

| | | |
| --- | --- | --- |
| ⚡ 开始 / 停止充电 | 🪫 电量低（5%） | 📶 Wi-Fi 连接 / 断开 |
| 🎧 耳机连接 / 断开（含电量） | ✈️ 飞行模式 | 🔕 响铃 / 振动 / 静音 |
| 🔆 自适应亮度 | 🔌 USB 设备 | 🔓 解锁 |
| 🌙 勿扰模式 | 💳 靠近读卡器 | ✅ 已支付 |

## 📥 安装

1. 在[最新版本](https://github.com/Akira9021/Dynamic-Island-/releases/latest)页面下载 **`DynamicIsland.apk`** 并安装。
2. 打开应用——在主屏幕点**打开无障碍**，开启“Dynamic Island”。
   > 在 Android 13+ 上会看到“受限设置”：关闭它，打开**应用信息 → ⋮ → 允许受限设置**，然后重复第 2 步。“⋮”菜单项只在第一次尝试后才会出现。
3. 主屏幕 → **权限**：开启**通知访问权限**——没有它就没有音乐、下载和时钟计时器。
4. 在同一页面点**通话**，允许访问电话、通话记录和联系人——之后岛屿会用任何拨号应用显示来电。
5. 在 Android 12+ 上允许**蓝牙**权限，才能显示耳机名称。
6. **外观 → 位置和大小**——岛屿会变红：移动它直到红色正好盖住相机，并选择宽度和高度。水滴屏请开启**像刘海**。

> [!TIP]
> 如果岛屿消失（小米与 HyperOS、OPPO、realme、三星、Infinix…）：**权限 → 保持岛屿运行**——电池无限制、自启动，并在最近任务中锁定。

### 如果装不上

| 手机提示 | 该怎么做 |
| --- | --- |
| **“为保护你的设备，已阻止此应用”** / “可能有害的应用”（Play Protect） | 这是 Google 对所有非 Play 商店、且申请无障碍权限的应用的处理方式。代码是开源的，你可以自行查看。Play 商店 → 个人头像 → **Play Protect** → ⚙️ → 暂时关闭“扫描应用”，安装岛屿后再打开 |
| **“解析软件包时出现问题”** | 文件没有下载完整，或被错误的程序打开。请用 **Chrome** 从发布页下载 `DynamicIsland.apk`，并从 Chrome 下载记录或 **Files by Google** 中打开，不要用抖音、Telegram 或视频下载工具 |
| 覆盖安装旧版本时提示**“应用未安装”** | 从 1.6.0 或更早版本升级：需要先卸载一次旧版本，1.6.1+ 换了新的签名密钥 |
| 开启服务时提示**“受限设置”** / “已拒绝访问” | 见第 2 步：**应用信息 → ⋮ → 允许受限设置** |
| **安装成功但没有岛屿**（小米、MIUI、HyperOS） | 在无障碍中开启服务（第 2 步）。然后**应用信息 → 自启动**——开启；**省电策略**（“活动控制”）→ **无限制**；**其他权限 → “后台弹出界面”**——允许。并在最近任务中锁定岛屿：把它的卡片下拉 |

新版本可直接覆盖安装，设置会保留（1.6.0 及更早版本需重装一次，见上）。

> [!TIP]
> 你可以直接在岛屿内更新，也可以用 [Obtainium](https://github.com/ImranR98/Obtainium)：添加 `https://github.com/Akira9021/Dynamic-Island-`——发布页里的 APK 始终叫 `DynamicIsland.apk`。

## 👆 手势

| 操作 | 结果 |
| --- | --- |
| 点击 | 展开（可改为：打开应用、暂停、下一首、无操作） |
| 双击 / 长按 | 可配置，长按默认打开应用 |
| 下拉 | 展开——胶囊跟随手指 |
| 上滑、点击或触摸外部 | 收起 |
| 向左 / 向右推 | 下一首 / 上一首 |
| 点击响铃的计时器 | 停止闹钟 |

## ⚙️ 设置

四个标签页：

- **主屏幕**——实时预览、岛屿开关、**权限**和**试一试**：所有岛屿演示都集中在一个界面。
- **功能**——岛屿显示什么、你如何操作：
  - **动态卡片**、**通知**和**事件**——都可以单独关闭；通知还可以设置回复按钮、文字行数和按钮颜色：薰衣草、系统、取头像或自定义。
  - **歌词**——显示在展开的播放器中。
  - **手势**和**行为**——何时显示与收起岛屿、第二个活动圆点、触感反馈、来电时点亮屏幕。
  - **系统横幅**——跳转到安卓设置，关闭拨号、时钟和电池的弹窗，让这些事件只由岛屿显示。
  - **语言**——应用和岛屿同时切换语言，中文、英语、俄语等（通用 → 语言）。
- **外观**——岛屿长什么样：
  - **位置和大小**——水平偏移、顶部偏移、宽度、高度和“像刘海”；胶囊会在屏幕上立即更新。
  - **有活动时的大小**——带活动的胶囊比空闲时厚多少、宽多少，带实时预览。
  - **胶囊颜色**——颜色、描边（颜色、粗细、取封面颜色）和阴影。
  - **液态玻璃** *（实验性）*——玻璃质感的岛屿与卡片、玻璃密度。
  - **岛屿展开**——样式（“像水果”带果冻效果、“弹簧”、“平滑”、“无动画”）、时长、弹性、减少特效。
  - **效果**——模糊、动态均衡器、抖动、支付波纹、封面光晕和省电。
- **关于**——版本与更新（每 3 小时自动检查、立即检查、新功能）、使用说明、导航诊断，以及跳转到本页的 GitHub 按钮。

## 🧩 实现原理

<details>
<summary>给开发者</summary>

<br>

Kotlin、Jetpack Compose、Material 3。需要 JDK 17 和 Android SDK 35。

```bash
./gradlew assembleDebug     # app/build/outputs/apk/debug/app-debug.apk — 给自己手机用
./gradlew assembleRelease   # app-release-unsigned.apk — CI 会加上发布签名
```

每次 push 都会在 [GitHub Actions](https://github.com/Akira9021/Dynamic-Island-/actions) 中构建 APK。发布新版本时，提升 `app/build.gradle.kts` 中的 `versionName` 和 `versionCode`，以及两个 README 顶部的版本徽标，并在 [CHANGELOG.md](CHANGELOG.md) 和 [CHANGELOG.en.md](CHANGELOG.en.md) 中添加 `## [x.y.z]` 段落——向默认分支 push 后，会自动创建带 APK 和双语说明的发布。打 `v*` 标签同样可行。

| 文件 | 负责内容 |
| --- | --- |
| `service/IslandService.kt` | 无障碍服务与两个窗口：绘制窗口（满宽，触摸穿透）与触摸窗口（不可见，正好覆盖岛屿） |
| `service/NotifListener.kt` | 通知访问：通话、下载、来自通知的计时器 |
| `service/MediaMonitor.kt` | 任意播放器的媒体会话、封面及其颜色、歌词 |
| `service/SystemEvents.kt` | 充电、Wi-Fi、耳机、飞行模式、声音、亮度、USB、解锁 |
| `lyrics/LyricsRepo.kt` | 歌词：[LRCLIB](https://lrclib.net)，然后是网易云音乐 |
| `service/CallMonitor.kt` | 从电话状态识别来电，从联系人取姓名和照片 |
| `island/IslandOverlay.kt` | 选择主活动与气泡、形状、弹簧动画、手势 |
| `island/Compact.kt`、`Expanded.kt` | 收起与展开的卡片视图 |
| `ui/` | 设置应用 |

为什么用两个窗口：如果窗口在动画过程中改变尺寸，安卓会在一帧里在新位置显示旧画面——岛屿就会抖动。所以绘制窗口的宽度始终不变，而不可见的触摸窗口跟随岛屿并转发触摸事件。

签名密钥不存放在仓库中：Gradle 构建未签名的 APK，CI 用 GitHub Secrets 中的密钥（`KEYSTORE_BASE64`、`KEYSTORE_PASSWORD`）签名，并校验证书指纹。本地 debug 构建使用常见的 debug 密钥签名。

</details>

## 💜 致谢

思路和行为来自 [Dynamic Island for Windows](https://github.com/mihailkotovski/DynamicIsland)（mihailkotovski）：弹簧动画、点击打开播放器、横向推入切歌、环形计时器、来自 LRCLIB 的歌词。歌词——[LRCLIB](https://lrclib.net)。

<div align="center">
<sub>字体 <a href="https://github.com/rsms/inter">Inter</a> — SIL OFL 1.1 · 图标 <a href="https://ionic.io/ionicons">Ionicons</a> — MIT · 使用 <a href="https://claude.ai/code">Claude Code</a> 制作</sub>
</div>