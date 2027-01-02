# supdeme · 公开仓库导航

按要做的事情找项目。下方收录 [supdeme](https://github.com/supdeme?tab=repositories) 的公开仓库，按用途区分 Skill、工具、示例和工程文件。仓库可访问不代表已安装。

## 按任务找入口

| 任务 | 首选入口 | 怎么选 |
|---|---|---|
| 设计页面、做原型、调整交互 | [设计技能](https://github.com/supdeme/emilkowalski-skills/tree/main/skills) | 样式查 [Galaxy](https://github.com/supdeme/galaxy)，手感查 [UI Moments](https://github.com/supdeme/ui-moments)。 |
| 画板、做 PCB 外壳、3D 打印 | [多路电源板工程](https://github.com/supdeme/multi-rail-power-board) · [Sculta](https://github.com/supdeme/sculta/blob/main/skills/sculta/SKILL.md) | 先确定实际板框、孔位、接口与限高，再按尺寸建模。 |
| 排查缺陷、写测试、审查代码 | [工程技能](https://github.com/supdeme/mattpocock-skills/tree/main/skills/engineering) | 先明确复现场景，再选排错、测试或评审。 |
| 克隆到 GitHub 并跟踪更新 | [Fork 自动同步](https://github.com/supdeme/github-fork-autosync/blob/main/skills/github-fork-autosync/SKILL.md) | 仅本地阅读用普通克隆；需要维护镜像时再看同步配置。 |
| 看额度、费用、会话 | [Agent HUD](https://github.com/supdeme/agent-hud-open) · [Codex Lens](https://github.com/supdeme/codex-lens) | 跨客户端看 HUD，Codex 费用与提醒看 Lens。 |
| 提取学术海报内容、转文件 | [Poster Workflow](https://github.com/supdeme/Poster-Workflow) · [Filee](https://github.com/supdeme/Filee) | 前者做 OCR 和论文整理，后者转换文件格式。 |
| 找文档、表格、演示、视频插件 | [AI 能力速查](https://github.com/supdeme/codex-plugin-inventory/blob/main/AI_SKILLS.md) | 按任务查名称，以当前会话的可用工具为准。 |

## 一、自建仓库

| 仓库 | 方向 | 说明 | 可见性 / 许可 |
|---|---|---|---|
| [github-fork-autosync](https://github.com/supdeme/github-fork-autosync) | GitHub 自动化 | Fork 创建、每日源码快照同步、Release 校验镜像、旧镜像迁移与版本巡检 Skill | 公开 · 非商业 |
| [codex-lens](https://github.com/supdeme/codex-lens) | macOS / Codex | Codex Mac 的费用、实时用时、完成提醒与 Apple Watch 推送伙伴 | 公开 · MIT |
| [codex-plugin-inventory](https://github.com/supdeme/codex-plugin-inventory) | Codex | 本机 Codex 插件与技能清单 | 公开 |
| [auto-clicker](https://github.com/supdeme/auto-clicker) | Windows 工具 | 固定坐标自动点击，纯 Python 标准库 + ctypes | 公开 · 非商业 |
| [rubik-kociemba](https://github.com/supdeme/rubik-kociemba) | 算法 | Kociemba 两阶段 + IDA* 三阶魔方求解器 | 公开 · 非商业 |
| [multi-rail-power-board](https://github.com/supdeme/multi-rail-power-board) | 开源硬件 | USB-C / Micro-USB / 电池输入的多路电源板工程 | 公开 · CC BY-NC-SA 4.0 |
| [supdeme](https://github.com/supdeme/supdeme) | 个人主页 | GitHub 个人资料 README 与项目导航 | 公开 |
| [repo-catalog](https://github.com/supdeme/repo-catalog) | 索引 | 公开项目与任务入口 | 公开 |

## 二、Fork：AI、设计与技能

| 仓库 | 上游 | 说明 |
|---|---|---|
| [SymHost](https://github.com/supdeme/SymHost) | `Mukicheung/SymHost` | 本地优先的个人 AI 系统、跨 Agent 工作台与 SQLite 记忆库 |
| [agent-desktop](https://github.com/supdeme/agent-desktop) | `vercel-labs/agent-desktop` | 给 AI Agent 使用的电脑操作 CLI |
| [agent-hud-open](https://github.com/supdeme/agent-hud-open) | `jazzenchen/agent-hud-open` | 显示多个编程助手的用量和会话 |
| [sculta](https://github.com/supdeme/sculta) | `wrong-nebula/sculta` | 供 Agent 使用的 3D 建模引擎，包含命令行与建模 Skill |
| [galaxy](https://github.com/supdeme/galaxy) | `uiverse-io/galaxy` | CSS 与 Tailwind 界面组件库 |
| [Cue](https://github.com/supdeme/Cue) | `Mukicheung/Cue` | 豆瓣想看同步、115/飞牛影视联动与磁力下载的私人观影系统 |
| [emilkowalski-skills](https://github.com/supdeme/emilkowalski-skills) | `emilkowalski/skills` | 面向设计师与工程师的 AI Skills 集合 |
| [mattpocock-skills](https://github.com/supdeme/mattpocock-skills) | `mattpocock/skills` | 面向工程师的 AI Skills 集合 |
| [ui-moments](https://github.com/supdeme/ui-moments) | `guanmo-ai/ui-moments` | 交互与动效案例集 |
| [LiquidMorphFree](https://github.com/supdeme/LiquidMorphFree) | `gugeyutou-hash/LiquidMorphFree` | Windows PowerPoint 液态玻璃特效插件 |
| [ds-control](https://github.com/supdeme/ds-control) | `Lunar13737/ds-control` | 把 PS5 DualSense 变成电脑遥控器、语音输入与 AI Agent 审批入口 |
| [Poster-Workflow](https://github.com/supdeme/Poster-Workflow) | `Lunar13737/Poster-Workflow` | macOS 学术海报批处理：本地 OCR、论文信息提取与中文 Markdown 报告 |

## 三、Fork：工具、下载与媒体

| 仓库 | 上游 | 说明 |
|---|---|---|
| [PowerToys](https://github.com/supdeme/PowerToys) | `microsoft/PowerToys` | 微软 Windows 效率工具集 |
| [Filee](https://github.com/supdeme/Filee) | `KnifeLemon/Filee` | 支持 263 种格式的离线文件转换器 |
| [GeZi-downloader](https://github.com/supdeme/GeZi-downloader) | `huaotem-bot/GeZi-downloader` | 鸽子下载：Windows 四网盘下载器 |
| [apple-music-downloader](https://github.com/supdeme/apple-music-downloader) | `AMDL-Web/apple-music-downloader` | Apple Music Hi-Res ALAC / Dolby Atmos 下载工具 |
| [letmedrive](https://github.com/supdeme/letmedrive) | `Mukicheung/letmedrive` | WebHID 通用网页键盘驱动与在线改键平台 |
| [epidemic-sound-zh](https://github.com/supdeme/epidemic-sound-zh) | `Mukicheung/epidemic-sound-zh` | Epidemic Sound 原位中文术语界面 |
| [um-cli](https://github.com/supdeme/um-cli) | `riyueGHB/um-cli` | Unlock Music CLI：批量转换加密音乐格式（跟随 GitHub 镜像） |

## 四、Fork：远程、系统、容器与网络

| 仓库 | 上游 | 说明 |
|---|---|---|
| [crossdesk](https://github.com/supdeme/crossdesk) | `kunkundi/crossdesk` | 支持 Web 客户端的轻量跨平台远程桌面 |
| [LiveContainer](https://github.com/supdeme/LiveContainer) | `LiveContainer/LiveContainer` | 无需实际安装即可运行 iOS 应用的容器 |
| [macos-sysdata](https://github.com/supdeme/macos-sysdata) | `Jarvis322/macos-sysdata` | 查看并逐项解释、清理 macOS「系统数据」的菜单栏工具 |
| [clash](https://github.com/supdeme/clash) | `Ieooo/clash` | 网络代理工具 |
| [FlClash](https://github.com/supdeme/FlClash) | `concord-net/FlClash` | 跨平台网络客户端 |
| Skypro | `tu95/Skypro` | macOS 电脑交互中间件，目录存档 |

## 许可说明

- 自建项目的许可以各仓库根目录 `LICENSE` 为准；`auto-clicker`、`github-fork-autosync`、`rubik-kociemba` 使用非商业许可，`multi-rail-power-board` 使用 CC BY-NC-SA 4.0。
- Fork 的代码与 Release 附件保持上游原许可，不在镜像中变更；使用或再分发前应查看对应上游仓库的 `LICENSE`。

## 维护说明

- 目录只列公开项目。新增、转移或归档仓库后，根据公开列表核对条目：`gh api --paginate 'users/supdeme/repos?type=owner&per_page=100' --jq '.[].name'`。
- 是否同步上游、是否镜像预发布版，以各 Fork 的 `.github/workflows/sync-upstream.yml` 与实际运行记录为准。版本巡检见 [github-fork-autosync](https://github.com/supdeme/github-fork-autosync)。
