# 安装与更新

默认使用 `main`。首次使用与对话示例见 [README](../README.md#快速开始)。如需复现已发布的版本，请使用下方的固定标签。

## 安装主线

在一个新目录中获取仓库，保留原来的检出目录。

```bash
git clone --branch main --single-branch https://github.com/NextVariable/offer-selection-skill.git
cd offer-selection-skill
```

接着按[运行安装器](#运行安装器)操作。

## 安装 v2.0.1

打开终端，在一个尚无同名目录的位置下载正式标签：

```bash
git clone --branch v2.0.1 --single-branch https://github.com/NextVariable/offer-selection-skill.git
cd offer-selection-skill
```

## 安装 v2.0.0

如需复现旧版验收，将上方命令中的标签替换为 `v2.0.0`。

## 运行安装器

在 macOS / Linux 上运行 `bash maintenance/install.sh --platform codex`。
在 Windows 上安装 PowerShell 7 后运行 `pwsh -File ./maintenance/install.ps1 -Platform codex`。
安装器默认放到用户的 `.agents/skills/offer-selection-skill`。

开启一个新的 Codex 会话，输入「请使用 $offer-selection-skill，帮我比较硕士
Offer，先给 Quick Decision」。完整流程需要联网研究以及本地 Python 3.10+ 执行权限。
核对本次会话读取的技能路径。主线与固定标签可能显示相同的版本号。安装前可在仓库目录执行 `git rev-parse HEAD` 记录对应提交，详见[版本与使用范围](RELEASE_STATUS.md)。

只想检查程序报告时，可从检出目录[离线试跑](../README.md#试跑一个案例)，无需安装到宿主。

安装器会同时安装 `scripts/decision.py` 和 `scripts/harness.py`。v2 的 Harness 是可选执行层；无法运行本地 Python 时，仍按 v1 文本契约使用，并注明程序校验未执行。

## 从默认分支安装

Codex CLI 为正式支持宿主。其他宿主的安装和验收范围见[兼容性](COMPATIBILITY.md)。

需要 [Node.js LTS](https://nodejs.org/) 和 [Git](https://git-scm.com/downloads)，已安装可跳过。打开电脑终端（macOS“终端”或 Windows PowerShell），执行：

```bash
npx skills add NextVariable/offer-selection-skill --skill offer-selection-skill -g
```

按提示选择使用的 AI Agent。刚安装 Node.js 或 Git 时，请先关闭并重新打开终端。

## WorkBuddy 界面导入

在 [GitHub 仓库](https://github.com/NextVariable/offer-selection-skill) 先选定版本标签或分支，再选择 **Code → Download ZIP** 并解压。

打开 WorkBuddy 的“专家·技能·连接器 → 技能 → 添加技能 → 上传技能”，导入解压后的 `skills/offer-selection-skill` 文件夹，不要只上传单个 `SKILL.md`。

## 脚本安装（可选）

已按上方步骤进入仓库目录的用户可直接选择宿主，不必再次下载。也可以从 GitHub 选择 Code → Download ZIP，解压后在终端进入仓库目录。

| 宿主 | macOS / Linux | Windows (PowerShell 7) |
|---|---|---|
| Codex CLI | `bash maintenance/install.sh --platform codex` | `pwsh -File ./maintenance/install.ps1 -Platform codex` |
| Claude Code | `bash maintenance/install.sh --platform claude-code` | `pwsh -File ./maintenance/install.ps1 -Platform claude-code` |
| WorkBuddy | `bash maintenance/install.sh --platform workbuddy` | `pwsh -File ./maintenance/install.ps1 -Platform workbuddy` |

安装后开启新会话，按 [README 中的示例](../README.md#使用示例) 调用。要确认本地命令可用，可在技能目录运行 `python3 scripts/decision.py --help`，Windows 用 `py -3` 替换 `python3`。

## 更新与卸载

已有个人修改时先备份，并沿用原安装方式更新或卸载。

通过对话安装的用户，可让 AI Agent 按原方式更新或卸载；通过 WorkBuddy 界面导入的用户，可在技能管理中移除旧副本后导入新版。

通过 npx 安装：

```bash
npx skills update offer-selection-skill -g
npx skills remove offer-selection-skill -g
```

分别用于更新和卸载。通过仓库脚本安装：获取最新仓库后重新执行原安装命令；卸载时先确认实际安装位置并备份个人修改，再移除对应的 `offer-selection-skill` 文件夹。

## 安装遇到问题

找不到 `npx` 或 `git`：安装 Node.js LTS 或 Git 后重新打开终端。下载失败：检查网络能否访问 npm 和 GitHub。找不到 `pwsh`：安装 PowerShell 7，而不是使用旧版 Windows PowerShell。

AI Agent 找不到技能：确认安装时选择了正确的 AI Agent，开启新会话，必要时重启。npx 用户可用 `npx skills list -g` 查看安装记录；文件安装完成不代表 AI Agent 已加载技能。

提示目录已存在或拒绝覆盖：先确认旧副本的安装方式，备份个人修改，再用原工具更新或卸载。仓库脚本不会覆盖不属于它管理的目录。

仍有问题，请在 Issue 中提供系统、AI Agent 版本、安装命令和去除私人信息的错误提示。
