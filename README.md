# 快乐拼豆 2.3 · Happy Fuse Beads

一款离线运行的拼豆（拼拼豆豆 / perler beads）图纸设计工具，同时也能当作轻量级像素图像分析软件使用。
安卓手机、Windows 电脑、浏览器三端同一套功能，**零权限、不联网、不收集任何数据**，界面内置 **中文 / English 一键切换**。

An offline perler-bead pattern designer that doubles as a lightweight pixel-image analysis tool.
One code base for Android, Windows and the browser — **no permissions, no network, no data collection** — with a built-in **Chinese / English** switch.

- 在线试用 / 下载页 · Site: <https://songcp.github.io/happy-beads/>
- 网页版直接开 · Web app: <https://songcp.github.io/happy-beads/app.html>
- 隐私政策 · Privacy: <https://songcp.github.io/happy-beads/privacy.html>
- 版本发布页 · Releases: <https://github.com/songcp/happy-beads/releases>

## 下载 · Download

| 平台 Platform | 文件 File | 说明 Notes |
| --- | --- | --- |
| Android | [HappyBeads-2.3.apk](https://github.com/songcp/happy-beads/releases/download/v2.3/HappyBeads-2.3.apk) | 65 KB，最低 Android 8.0，未声明任何权限 · min Android 8.0, no permissions declared |
| Windows | [HappyBeads-2.3.exe](https://github.com/songcp/happy-beads/releases/download/v2.3/HappyBeads-2.3.exe) | 63 MB，免安装单文件，双击即用（无需管理员） · portable single file, no install, no admin rights |
| 浏览器 Browser | [app.html](app.html) | 单文件网页版，可下载后离线双击打开 · single-file web app, works offline |

> 同一个安装包内已包含中文与英文，进入软件后点右上角 **EN / 中文** 即时切换，无需另外下载语言版本。
> Each build ships **both languages**; use the **EN / 中文** button in the top bar to switch at runtime.

## 主要功能 · Features

- 方格 / 圆形两种图纸，最大 **10000 × 10000** 格，圆形直径可调
  Square or circle charts up to **10000 × 10000** cells, adjustable circle diameter
- 画笔、橡皮（边长 1 格起任意输入）、吸管、直线、矩形、油漆桶、镜像画笔，共八种工具
  Eight tools: brush, eraser (any side length), eyedropper, line, rectangle, bucket fill, mirror brush, measure
- 最多 8 层图层，单层不透明度可调；圆形外区域透明并允许图层穿透
  Up to 8 layers with per-layer opacity; the area outside a circle is transparent and lets layers show through
- 色卡三档：32 / 128 / 256 色；灰度三档：8 / 16 / 32 级，导入图片时可选择彩色或科研灰度
  Palette in 32 / 128 / 256 colors; grayscale in 8 / 16 / 32 levels — choose color or research grayscale when importing
- 导入图片自动降采样为图纸，导出 PNG（带比例尺）/ CSV / 打印图纸（带计数表）
  Import images with automatic downsampling; export PNG with scale bar, CSV, or print a chart with a bead list
- 同色选中：一次选中全部同色格，统一替换或删除；按颗数筛选杂色并清理
  Select-same-color: grab every cell of one color and recolor or delete them at once; filter stray colors by bead count
- Ctrl + 滚轮以鼠标位置为中心缩放；手机上双指缩放只影响图纸，操作界面不动
  Ctrl + wheel zooms around the cursor; on phones pinch only zooms the chart, not the UI

### 2.3 新增 · What's new in 2.3

| 功能 Feature | 说明 Notes |
| --- | --- |
| 中英双语 · Bilingual UI | 右上角 EN / 中文 即时切换，界面、提示、导出图与 CSV 表头同步切换；语言偏好本地记忆 · one-click switch for UI, tooltips, exported charts and CSV headers; preference remembered locally |
| 全新图标 · New icon | 美团黄底 (#FFC300) + 白珠边 + 粉珠芯 (#EC5A88) 的心形拼豆图标，窗口与安装包图标同步 · heart-shaped bead icon on yellow, applied to window and packages |

### 2.2 · 对标 ImageJ 的科研工具 · ImageJ-class tools

| 功能 Feature | 说明 Notes |
| --- | --- |
| 选区测量 · ROI measurement | 尺子工具（T）拖框，得到格数、颗数、填充率、面积（mm / cm²）、周长、主色 · cells, beads, fill ratio, area, perimeter, main colors |
| 直方图 · Histogram | 灰度按级分布 + 阈值区间可视化，点击柱子设阈值上下限 · gray-level histogram with threshold band, click a bar to set bounds |
| 八种自动阈值 · 8 auto thresholds | Default、Otsu、Triangle、Li、IsoData、MaxEntropy、MinError、Mean · same names as ImageJ |
| 颗粒分析 · Particle analysis | 四邻域连通域，输出数量、面积、周长、圆形度、质心，可过滤并导出 CSV · 4-connected components with area, perimeter, circularity, centroid; filter and export CSV |
| 标尺校准 · Scale calibration | 设定「1 颗 = N mm」，统计与导出图自动带物理单位与比例尺 · set mm per bead; stats and exports switch to physical units |

## 运行环境 · Requirements

- Android 8.0 及以上 · Android 8.0+
- Windows 10 / 11 x64（单文件自带运行时，免安装） · Windows 10/11 x64, portable single file
- 现代浏览器 Chrome / Edge / Safari · any modern browser

## 隐私 · Privacy

应用不申请网络、存储、相机等任何权限，全部计算在本机完成，不上传任何数据。
The app requests no network, storage or camera permission; all computation happens on-device and nothing is uploaded.
详见 · See [privacy.html](privacy.html).

## 作者 · Authors

宋昌平（九三学社社员）、宋昕祎 · Song Changping (Jiusan Society member), Song Xinyi

版本 2.3 · 2026 年 12 月 · Version 2.3, December 2026
