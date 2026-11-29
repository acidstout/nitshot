# Nitshot 中文版

基于 [acidstout/nitshot](https://github.com/acidstout/nitshot) 0.8.6.10 的简体中文版本。
原版由 **Rekow IT** 开发，以 **GNU GPL v3** 发布；本仓库是它的分支，只增加中文语言文件
和中文文档，程序本体不做改动。

Nitshot 是 Windows「截图工具」的替代品：一个常驻托盘的原生程序，约 473 KB，没有任何
运行时依赖，接管 `Win+Shift+S` 和 `PrtScn`，冻结并压暗桌面，让你框选；截图同时进入
剪贴板和 `Pictures\Nitshot`。在 HDR 显示器上，它以浮点方式截取并保存真正的 HDR 文件。

## 中文版和原版的区别

- 新增 `src/langs/zh.ini`：106 条界面字符串全部译为简体中文，键名与占位符与原版
  `en.ini` 一一对应。
- 新增 `docs/UserGuide.zh-CN.md`：完整的中文用户手册。
- 新增本文件 `README.zh-CN.md`。
- **程序代码（`src/*.c`）、exe 和版本号完全未改动。**

因为原版的设计就是「拷一个 .ini 就能加语言」，所以中文版不需要重新编译：语言文件放好
后，设置里的「语言」列表会自己出现「中文 (zh)」，切换即时生效，不用重启程序。

## 功能

| | |
|---|---|
| 截图 | 矩形、自由绘制、窗口、整个屏幕——在冻结并压暗的桌面上操作 |
| HDR 截图 | fp16 抓取，保存 JPEG XR，旁边附一份色调映射后的 PNG |
| 录制 | MP4，可录任意播放或录制设备的声音，可选无损 WAV |
| HDR 录制 | 10 位 BT.2020 PQ，HEVC Main10，编码器自动探测 |
| 输出 | 一步同时进剪贴板和磁盘 |
| 界面 | 托盘图标、设置窗口、明暗主题、英语 / 德语 / 简体中文 |

## 安装

1. 从本仓库的 **Releases** 下载中文版压缩包（或在原版基础上加语言文件，见下）。
2. 解压到任意文件夹，直接运行 `Nitshot.exe`，无需安装。
3. 程序出现在右下角托盘里。按 `Win+Shift+S` 或 `PrtScn` 即可截图。
4. 想随系统启动，勾选托盘菜单或设置里的「随 Windows 启动」。

删除文件夹即可卸载；退出程序后，`Win+Shift+S` 会自动回到 Windows 自己的截图工具。

### 只给已有原版加中文

如果已经装了原版 Nitshot：

1. 把 [`src/langs/zh.ini`](src/langs/zh.ini) 复制到 `Nitshot.exe` 同级的 `langs` 文件夹；
2. 若该文件夹不可写，改放到 `%APPDATA%\Nitshot\langs\`（这个位置优先）；
3. 打开设置 → 常规 → 语言，选「中文 (zh)」。

文件必须保存为 UTF-8。想恢复英文，删掉 `zh.ini` 即可。

## 构建

需要 Visual Studio 2022 的 C 工具链（或 MinGW-w64）：

```bat
cd src
build.bat
```

详见原版 README 的构建与依赖说明。中文语言文件是纯数据，构建时会随 `langs` 文件夹
一起分发，不参与编译。

## 许可

本项目沿用原版的 **GNU GPL v3**。程序本体版权归 © 2026 Rekow IT；中文语言文件与中文
文档同样以 GPL v3 发布。分发二进制时请同时提供对应源码，并保留原始版权声明与许可全文
（见 [LICENSE](LICENSE)）。

## 致谢

- 原作者：Rekow IT — <https://nitshot.rekow.ch>
- 上游仓库：<https://github.com/acidstout/nitshot>
- 中文翻译与文档：Jumfie
