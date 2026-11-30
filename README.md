# SRW2Editor — FC《第二次超级机器人大战》全功能现代化 ROM 修改器

<p align="center">
  <strong>现代化双皮肤修改器 · 完整支持 512KB 原版 / 768KB 钢铁之魂扩容版 / 1280KB 新DC上1.0 / 民间改版 ROM</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-v4.0.5-0EA5E9?style=flat-square" alt="Version">
  <img src="https://img.shields.io/badge/Platform-Windows_10%2F11_x64-3776AB?style=flat-square" alt="Platform">
  <img src="https://img.shields.io/badge/ROM-512K_%2F_768K_%2F_1280K-41CD52?style=flat-square" alt="ROM Support">
</p>

---

## 快速下载（Windows 免安装直接运行）

- **国内直连下载（夸克网盘，永久有效，无需提取码）**：[https://pan.quark.cn/s/102105132f3d](https://pan.quark.cn/s/102105132f3d)
- **GitHub 最新版发布页**：[https://github.com/maxjoyshinshoji-dotcom/SRW2Editor/releases/latest](https://github.com/maxjoyshinshoji-dotcom/SRW2Editor/releases/latest)

### 发布包说明
1. **`SRW2Editor_v4.0.5.exe`（单文件绿色版，内置运行库）**：双击直接打开，将你的 `.nes` ROM 文件拖入窗口即可开始编辑；支持 `Ctrl+S` 默认安全保存到修改器同目录并自动生成日期时间戳备份。
2. **`SRW2Editor_v4.0.5.zip`（纯净压缩包）**：内含独立 `SRW2修改器_v4.0.5.exe` 与中文《更新日志.txt》，解压即用。
3. **`Win10_Runtime_Fix_Kit.zip`（Win10 运行环境修复包）**：若部分精简版 Win10 电脑双击无反应或提示缺少运行库，运行其中的 `Win10环境一键检测与修复.bat` 或安装 `VC_redist.x64.exe` 即可一键解决。

---

## 界面预览

### 机甲深色（Mecha Dark）战场地图与主控台
![SRW2Editor 战场地图界面](docs/images/preview_map_dark.png)

### 机体拼图与碎片联动编辑（彻底消除双重显示）
![机体拼图碎片联动编辑](docs/images/preview_form08_puzzle.png)

---

## v4.0.5 核心特性一览

- **多版本 ROM 自动识别**：原生支持 **512KB 原版**、**768KB 扩容版（如《钢铁之魂》《时空战争》）**、**1280KB 扩容版（如《新DC上1.0》）** 及 **`7100968.nes`** 等民间改版 ROM（支持 191 台机体武器、隐藏关卡读取与只读防误改保护）。
- **双皮肤与高分屏自适应**：提供沉稳**机甲深色**与清爽**工作室浅色**双主题，支持任意窗口大小拖拽缩放且无文字遮挡。
- **战场地图全可视化编辑**：左右键双地形画笔、双击图块调整防/避/机动补正、三栏 16×16 单位图标编排、右键复制粘贴与**一键跨页直达机体库/机师库/商店/地图事件**。
- **数据库全面改版能力**：
  - **机体与拼图**：支持 `.bmp` / `.png` / `.srw2unit` 拖拽自动量化三色盘导入，支持叠加碎片参考与联动平移/镜像。
  - **人物、等级与精神**：完整 24 项精神编辑、成长详情查看、支持 **2～99 级等级上限自由调整**与最高 **99,999 经验值**完整显示编辑（自动寻址并支持一步撤销）。
  - **武器、动画与商店**：光束与物理动画规律“初始坐标 / 下一张坐标”拆分填数预览、武器全属性及升级经验表与商店编辑。
- **剧情事件与中文字库**：事件列表与对话全中文直观语义展示、支持关键词模糊搜人选开关、12×12 中文字库点阵画板与标题/大地图拼图。
- **安全与实机联调**：无限步 `Ctrl+Z` / `Ctrl+Y` 撤销重做、`Ctrl+S` 同目录安全保存与自动备份，支持一键调用模拟器实机验货。

---

## 免责与使用声明

- 本发布页面及 Releases 下载包 **仅包含修改器可执行程序与使用说明，不包含任何受版权保护的游戏 ROM 文件（`.nes`）或第三方模拟器程序**。
- 请玩家自行使用合法获取的《第二次超级机器人大战》ROM 文件配合本工具进行学习研究或个人同人改版创作。
