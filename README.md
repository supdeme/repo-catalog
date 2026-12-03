# 账号仓库总览

`supdeme` 名下全部仓库的索引与分类。分两类：**自建**（原创项目）与 **Fork**（上游镜像，每日自动同步）。

- 自建：4 个
- Fork：10 个
- 所有 Fork 均配置了每北京 11:17 自动与上游同步，并把上游 Release 安装包镜像到本仓库

---

## 一、Windows 桌面效率

| 仓库 | 类型 | 说明 | 许可 |
|---|---|---|---|
| [PowerToys](https://github.com/supdeme/PowerToys) | Fork · `microsoft/PowerToys` | 微软官方效率工具集（FancyZones、PowerRename、Awake 等） | MIT |
| [auto-clicker](https://github.com/supdeme/auto-clicker) | 自建 | Windows 桌面连点器，固定坐标自动点击，纯 Python 标准库 + ctypes，无需 pywin32/pynput | 非商业 |
| [Filee](https://github.com/supdeme/Filee) | Fork · `KnifeLemon/Filee` | 离线文件格式转换器，拖拽转换 263 种格式（图片/PDF/Office/HWP/音视频/电子书/压缩包），不上传云端、不依赖 Office | MIT |
| [GeZi-downloader](https://github.com/supdeme/GeZi-downloader) | Fork · `huaotem-bot/GeZi-downloader` | 鸽子下载：Windows 四网盘下载器（夸克/UC/阿里云盘/迅雷云盘），分享链接解析、免转存直链、多连接并发、边下边播、断点续传 | AGPL-3.0 |

## 二、远程控制

| 仓库 | 类型 | 说明 | 许可 |
|---|---|---|---|
| [crossdesk](https://github.com/supdeme/crossdesk) | Fork · `kunkundi/crossdesk` | 轻量跨平台远程桌面，支持 Web 客户端访问；MiniRTC 内核，覆盖 Windows / macOS / Linux / 移动端 | 非商业 |

## 三、AI 与 Agent

| 仓库 | 类型 | 说明 | 许可 |
|---|---|---|---|
| [agent-desktop](https://github.com/supdeme/agent-desktop) | Fork · `vercel-labs/agent-desktop` | 给 AI Agent 用的"电脑操作"CLI（Rust） | Apache-2.0 |
| [github-fork-autosync](https://github.com/supdeme/github-fork-autosync) | 自建 | GitHub 仓库克隆/Fork + 每日自动同步的技能包：AI 可读 `SKILL.md` + 给人看的逐步指南 | 非商业 |
| [emilkowalski-skills](https://github.com/supdeme/emilkowalski-skills) | Fork · `emilkowalski/skills` | 给设计师与工程师的 AI Skills 集合 | MIT |
| [mattpocock-skills](https://github.com/supdeme/mattpocock-skills) | Fork · `mattpocock/skills` | 给工程师的 AI Skills 集合，来自作者 `.agents` 目录 | MIT |

> 两个 skills 仓库名字带前缀，是因为上游都叫 `skills`，同一账号下不能重名。

## 四、设计 / 视觉特效

| 仓库 | 类型 | 说明 | 许可 |
|---|---|---|---|
| [ui-moments](https://github.com/supdeme/ui-moments) | Fork · `guanmo-ai/ui-moments` | 交互与动效案例集，可在线预览、可抄源码（Astryx 构建） | MIT |
| [LiquidMorphFree](https://github.com/supdeme/LiquidMorphFree) | Fork · `gugeyutou-hash/LiquidMorphFree` | Windows 版 PowerPoint 的液态玻璃特效插件：玻璃材质、边光调节、动画导出、拖动后自动重渲染 | MIT |

## 五、算法实践

| 仓库 | 类型 | 说明 | 许可 |
|---|---|---|---|
| [rubik-kociemba](https://github.com/supdeme/rubik-kociemba) | 自建 | 三阶魔方最速求解器：Kociemba 两阶段 + IDA* + 自建剪枝表，C++17 单文件零依赖，1000 例实测平均 20.31 步 / 3.47 ms，无任何公式库 | 非商业 |

## 六、硬件

| 仓库 | 类型 | 说明 | 许可 |
|---|---|---|---|
| [multi-rail-power-board](https://github.com/supdeme/multi-rail-power-board) | 自建 | 多路电源板：USB-C / Micro-USB / 电池输入，输出 +12V / -12V / +5V / -5V / +3.3V，立创EDA专业版工程 | CC BY-NC-SA 4.0 |

## 七、macOS 系统工具

| 仓库 | 类型 | 说明 | 许可 |
|---|---|---|---|
| [macos-sysdata](https://github.com/supdeme/macos-sysdata) | Fork · `Jarvis322/macos-sysdata` | 菜单栏小工具：拆解 macOS"系统数据"占用，逐项解释并给出删除命令，执行前先展示命令 | 上游专有 |

---

## 许可约定

- **自建项目**：源码公开、可自由修改、可再开源，**但禁止商用**（含修改后的版本）
- **Fork 项目**：许可保持上游原样，不做改动。其中 `macos-sysdata` 上游已转为专有许可，使用需谨慎

## 维护说明

- 新增仓库后请同步更新本文件对应分类
- Fork 的同步工作流位于各仓库 `.github/workflows/sync-upstream.yml`，采用 `merge-upstream` 服务端合并，避免 `GITHUB_TOKEN` 因缺少 workflow 权限导致推送失败
