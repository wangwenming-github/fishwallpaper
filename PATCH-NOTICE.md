# 补丁分支说明与许可范围

本仓库是 [moli-xia/fishwallpaper](https://github.com/moli-xia/fishwallpaper)（碧池观鱼）的 fork。
`main` 分支与上游保持一致，未做任何修改。本说明只适用于分支
`feat/macos-occlusion-pause-draggable-card`。

## 分支内容

基于上游 **v1.2.1**（commit `be1c764`），叠加两个提交：

| 提交 | 内容 | 涉及文件 |
|---|---|---|
| 遮挡暂停 | macOS：壁纸被其他应用窗口遮住时自动停止绘制，露出即恢复 | `native/macos/main.swift`、`app.js` |
| 可拖动卡片 | 右上角天气/时间卡片可拖动并记住位置，双击复位 | `app.js`、`style.css` |

上游 `main` 在 v1.2.1 之后又有 4 个提交（`app.js` / `audio.js` 的声音同步、Windows 宿主修复）。
本分支**尚未**变基到其上，也没有在其上测试。

### 行为细节

- 宿主每秒采样一次 16×10 网格；某块屏 92% 以上被其他应用的不透明普通窗口盖住时暂停该屏，
  任意一部分重新露出即恢复。画质、分辨率、帧率设置不变。
- 暂停时网页取消动画帧请求，渲染循环彻底停下；恢复时重新调度。
- 面板打开时、自检模式（`BICHI_SELFTEST`）、`BICHI_DEBUG_LEVEL=1` 下不生效。
- 卡片位置写入 `localStorage['bichi-weather-card-pos']`，在壁纸与交互窗口之间共用。

### 实测

macOS 27.3，Apple Silicon，单屏 2056×1329 pt，画质「细腻 · 60 帧」：

| 状态 | 4 个进程合计 CPU | 内存 |
|---|---|---|
| 被遮挡（稳态） | ≈0.2% | ≈157 MB |
| 可见、动画中 | ≈33%（上游原版 32.3%） | 网页进程 ≈330 MB |

上游内置自检（`BICHI_SELFTEST`，25 项）中 24 项通过。未通过的 1 项（`settings restored`）
是上游自检脚本在机器高负载时的时序抖动，在不带本补丁的版本上同样会出现。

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
