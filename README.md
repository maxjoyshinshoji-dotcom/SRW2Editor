# SRW2Editor — FC《第二次超级机器人大战》全功能现代化修改器

<p align="center">
  <strong>支持 512KB 原版 / 768KB 钢铁之魂扩容版 / 1280KB 新DC上1.0 · 免安装单文件直接运行</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-v4.0.3-0EA5E9?style=flat-square" alt="Version">
  <img src="https://img.shields.io/badge/Platform-Windows_x64-3776AB?style=flat-square" alt="Platform">
  <img src="https://img.shields.io/badge/ROM-512K%20%7C%20768K%20%7C%201280K-F59E0B?style=flat-square" alt="ROM Support">
</p>

---

## 软件下载（免安装直接运行）

> 👉 **[点击前往 Releases 下载最新版 SRW2Editor.exe](https://github.com/maxjoyshinshoji-dotcom/SRW2Editor/releases/latest)**  
> 下载 `SRW2Editor.exe` 后直接双击即可启动，支持将 `.nes` ROM 文件直接拖入窗口打开！

---

## 界面预览

### 沉稳深色控制台与战场地图编辑
![SRW2Editor 战场地图界面](docs/images/preview_map_dark.png)

### 机体拼图与碎片联动编辑（彻底消除双重显示）
![机体拼图碎片联动编辑](docs/images/preview_form08_puzzle.png)

---

## v4.0.3 核心亮点与功能一览

- **三版 ROM 原生全兼容**：自动识别 **512KB 原版**、**768KB 钢铁之魂扩容版**、**1280KB 新DC上1.0（Mapper 194，33 关 / 255 机体）**，支持拖放 `.nes` 即刻加载。
- **沉稳双皮肤响应式布局**：提供 **深色（Mecha Dark）** 与 **浅色（Studio Light）** 双主题，高分屏自适应缩放与全界面零文字遮挡排版。
- **事件列表 & 武器动画 1:1 语义解码**：
  - 完整解码三版事件脚本与跳转行号，精准区分 `bit7` 双语义，内联显示剧情台词与全部机师姓名；全新语义化指令弹窗按指令动态渲染专属控件；
  - 6502 指令级武器动画扫描，支持复合指令自动拆行、跳转行号自动换算与重定位地址重算；
  - 光束组图规律 / 物理图片红框坐标拆解与安全写回。
- **战场地图与核心数据库**：
  - 地形画笔、锐利黑底单位图标、初始配置与商店事件管理，**右键战场单位一键「修改属性」跨页直达数据库**；
  - 支持 `.bmp` / `.png` / `.srw2unit` 直接拖拽导入机体并自动量化三色盘，支持机体拼图与碎片联动平移/镜像，彻底消除双重显示；
  - 完整 **24 项精神列表无省略号**、成长曲线详情、升级经验总计/差值自动联动、12×12 中文字库点阵画板与大地图/标题拼图。
- **安全保存与实机联调**：
  - `Ctrl+S` 默认保存至**软件同目录**，自动备份生成在 `<软件目录>\自动备份\<日期>\`，绝不污染原版外部 ROM；
  - 全链路 **无限步 Undo / Redo（`Ctrl+Z` / `Ctrl+Y`）**；
  - 一键唤起 **VirtuaNES** 实机运行验证。

---

## 快速上手

1. 从 **[Releases 最新版](https://github.com/maxjoyshinshoji-dotcom/SRW2Editor/releases/latest)** 下载 `SRW2Editor.exe` 并放在单独文件夹中双击运行；
2. 将本地 `.nes` ROM 文件直接拖入主窗口（或点击菜单 `文件 → 打开`）；
3. 修改完成后按 `Ctrl+S` 保存（默认保存到软件同目录并自动备份），点击右上角 **「运行」** 即可用 VirtuaNES 实机验证。

详细更新记录请查看 [CHANGELOG.md](CHANGELOG.md)。

---

## 免责与版权声明

- 本发布页及发行程序 **不包含任何受版权保护的游戏 ROM 文件（`.nes`）或第三方模拟器程序**。
- 请用户自行使用合法获取的《第二次超级机器人大战》ROM 文件配合本工具进行学习、研究或同人改版创作。
