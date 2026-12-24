# 补丁分支说明与许可范围

本仓库是 [moli-xia/fishwallpaper](https://github.com/moli-xia/fishwallpaper)（碧池观鱼）的 fork。
`main` 分支与上游保持一致，未做任何修改。本说明只适用于分支
`feat/macos-occlusion-pause-draggable-card`。

## 分支内容

基于上游 **v1.2.1**（commit `be1c764`），叠加六个提交：

| 提交 | 内容 | 涉及文件 |
|---|---|---|
| 遮挡暂停 | macOS：壁纸被其他应用窗口遮住时自动停止绘制，露出即恢复 | `native/macos/main.swift`、`app.js` |
| 可拖动卡片 | 右上角天气/时间卡片可拖动并记住位置，双击复位 | `app.js`、`style.css` |
| 桌面轻点投喂 | macOS：在桌面空白处轻点即可投喂；只旁听、不拦截点击 | `native/macos/main.swift`、`README.md` |
| 遮挡判定加固 | macOS：底栏或天气卡还露着时不判为被遮挡 | `native/macos/main.swift` |
| 去掉标题牌 | 左上角「碧池观鱼」标题牌不显示 | `style.css` |
| 显示桌面投喂 | macOS：显示桌面时点水面也能投喂；屏幕休眠/唤醒的重复通知只重建一次 | `native/macos/main.swift`、`README.md` |

上游 `main` 在 v1.2.1 之后又有 4 个提交（`app.js` / `audio.js` 的声音同步、Windows 宿主修复）。
本分支**尚未**变基到其上，也没有在其上测试。

### 行为细节

- 宿主每秒采样一次 16×10 网格；某块屏 92% 以上被其他应用的不透明普通窗口盖住时暂停该屏，
  任意一部分重新露出即恢复。画质、分辨率、帧率设置不变。
- 暂停时网页取消动画帧请求，渲染循环彻底停下；恢复时重新调度。
- 面板打开时、自检模式（`BICHI_SELFTEST`）、`BICHI_DEBUG_LEVEL=1` 下不生效。
- 卡片位置写入 `localStorage['bichi-weather-card-pos']`，在壁纸与交互窗口之间共用。
- 桌面轻点投喂：宿主旁听落在桌面上的左键点击，不拦截（点击照常到桌面、图标和小组件）。同时满足以下条件才投喂：
  按下到抬起没有拖动（≤5 点）、按下时未按 ⌃/⌥/⌘、点击点在菜单栏和程序坞之外、鼠标下最上层窗口是访达的
  桌面图标层（即落在空白桌面）。投喂点就是点击点，遵守「投喂」开关（关闭时只起涟漪、惊走鱼）；
  面板打开、⌘P 暂停、屏幕睡眠时不响应。点桌面图标时也会顺带投喂一次（不申请辅助功能权限就无法区分图标与空白水面）。
  「显示桌面」（F11、调度中心热角、触控板张开）时系统会在最上层盖一层 `WindowManager` 的
  `ShowDesktopOverlay`，判定时把它当作桌面的一部分跳过（按进程识别，不依赖窗口标题——应用不申请屏幕录制权限，
  读不到窗口名）。
- 重建去抖：显示器休眠/唤醒时 `didChangeScreenParametersNotification` 会连发几十次（实测一秒多内 17–41 次），
  重建壁纸合并为通知停息 0.5 秒后执行一次，避免一口气创建几十个网页进程。
- 遮挡判定加固：判为被遮挡还要求底栏、天气卡（页面最近上报的位置）的采样点全部被普通窗口盖住，
  避免网格在屏幕底边漏掉几像素时把还露着的控件判成被遮住。
- 左上角标题牌（`header.masthead`）用一行 CSS 隐藏，桌面壁纸与交互窗口都不再显示。

### 实测

macOS 27.3，Apple Silicon，单屏 2056×1329 pt，画质「细腻 · 60 帧」：

| 状态 | 4 个进程合计 CPU | 内存 |
|---|---|---|
| 被遮挡（空闲） | ≈0.2–0.4% | ≈135 MB（宿主 66 + GPU 22 + 网页 44 + 网络 3） |
| 被遮挡（有人操作鼠标时） | 1–2%（事件分发 + 每次点击约 1.2 ms 的窗口判定） | 同上 |
| 可见、动画中 | ≈33%（上游原版 32.3%） | 网页进程 ≈330 MB |
| 显示桌面下投喂（F11 实测） | 点击上方 (1028,300) 与下方 (1028,1000) 均成功，鱼食落在点击处 | 截图 `verify/desktop_tap/fixed_click_{top,bottom}.png` |

上游内置自检（`BICHI_SELFTEST`，25 项）全部通过（0 失败）。本分支另加了 3 项桌面轻点检查：
需要屏幕上有一块露出的桌面才会执行，桌面被窗口完全盖住时记 INFO 并跳过。

## 构建

需要 Xcode 或 Command Line Tools（`swiftc`）：

```sh
git clone https://github.com/wangwenming-github/fishwallpaper.git
cd fishwallpaper
git switch feat/macos-occlusion-pause-draggable-card
scripts/build-macos.sh
# 产物：dist/碧池观鱼.app
```

## 版权与许可

- **上游代码与素材**（包括 `assets/` 下的图片）版权归上游作者 moli-xia 所有。
  上游仓库未附许可证，即作者保留全部权利。本 fork 依据 GitHub 服务条款对公开仓库的
  fork 许可存在，**不代表**获得了再授权。
- **本分支新增的修改**（即本分支相对 `be1c764` 的差异中由本分支作者贡献的部分）
  以 MIT 许可发布，Copyright (c) 2026 wangwenming-github。MIT 只覆盖这些修改，
  **不覆盖上游代码**：上游代码不带许可证，使用完整的构建结果前请自行确认。
- 本 fork **不提供**任何构建产物、安装包或 Release。
- 本 fork 与上游作者无关联，未获其背书。

## MIT License（仅适用于本分支新增的修改）

Copyright (c) 2026 wangwenming-github

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
