# MM8BDM Skills

[English](README.md) | **简体中文**

跨项目 Agent Skills：Zandronum 正确写法 + MM8BDM 官方模组文档快照。

| Skill | 用途 |
|-------|------|
| [zandronum-modding](zandronum-modding/) | DECORATE/ACS 引擎陷阱、lump 命名、无 ZScript |
| [mm8bdm-modding](mm8bdm-modding/) | `core_*`、ClassBase、DTADD/BARLIB、wiki 教程 + `v6c-delta.md` 增量覆盖（打在 `references/`） |

符合 [Agent Skills](https://agentskills.io/specification)：**知识跟 skill 走**，运行时不依赖本机 wiki 仓库路径。

## 安装

### 推荐：skills CLI

使用 [skills CLI](https://github.com/vercel-labs/skills) 将技能安装至你的 AI 编程助手（兼容 Cursor、Claude Code、Windsurf 等符合 Agent Skills 规范的工具）：

```bash
npx skills add masuexe/mm8bdm-skills --skill mm8bdm-modding --skill zandronum-modding -g
```

> **提示**：可通过 `-a <agent>` 直接指定特定客户端（如 `-a cursor`、`-a claude-code`）。

或者从本地克隆路径安装（用于本地开发或调试）：

```powershell
npx skills add "D:\path\to\mm8bdm-skills" --skill mm8bdm-modding --skill zandronum-modding -g
```

把上面的路径换成你机器上的 clone 路径（不要写死盘符进 skill 正文）。

### 备选：手动软链接 / Junction

也可将 skill 目录直接链接至你所用 AI 助手的 skills 配置目录：

**Windows（PowerShell Junction）：**
```powershell
# 示例：链接至助手的 skills 目录
$src = "<path-to-cloned-mm8bdm-skills>"
$dst = "<path-to-your-agent-skills-dir>"
New-Item -ItemType Directory -Force -Path $dst | Out-Null
cmd /c mklink /J "$dst\zandronum-modding" "$src\zandronum-modding"
cmd /c mklink /J "$dst\mm8bdm-modding" "$src\mm8bdm-modding"
```

**Linux / macOS（软链接）：**
```bash
ln -s "/path/to/mm8bdm-skills/zandronum-modding" "/path/to/your/agent/skills/zandronum-modding"
ln -s "/path/to/mm8bdm-skills/mm8bdm-modding" "/path/to/your/agent/skills/mm8bdm-modding"
```

换机：重新 `npx skills add` 或重新链接。wiki 快照已在 `mm8bdm-modding/references/`，**不必**再带 exporter。

## 维护：更新 wiki 快照

从本机英文 wiki 导出同步模组分区（不含玩家向页、不含 `assets/`）：

```bash
node mm8bdm-modding/scripts/sync-wiki.mjs [wiki-output-root]
```

省略参数时，脚本用特征文件在附近目录搜索英文导出（不依赖 `MM8BDM-Wiki-Exporter` 等目录名）。也可设环境变量 `MM8BDM_WIKI`。同步后提交 `references/` 变更。

> **关于 v6c 覆盖说明**：`sync-wiki.mjs` 仅覆写 6 个 Notion 导出分区目录，不会改动 `references/` 顶层的手写文件（如 `v6c-delta.md`、`rage-rune-psprite.md`、`weapon-release-checklist.md`）。在官方 Wiki 尚未完全补齐 v6c 文档前，`v6c-delta.md` 作为基于源码的增量覆盖层置于 v6b 基线快照之上；待后续 Wiki 同步补全后按需精简即可。

## 与各模组 AGENTS.md 的关系

- **Skill**：跨仓库复用的引擎陷阱 + MM8BDM API/教程。
- **AGENTS.md**：留在具体仓库（身份、目录、UH 命名、`ref/` 等项目私有内容）。

写 DECORATE/ACS 时两套 skill 会按 description 自动参与；引擎细节见 `zandronum-modding`，MM8BDM API 见 `mm8bdm-modding`。

## 致谢与来源声明（Credits & Attribution）

本项目凝聚了 MM8BDM 与 Zandronum 模组社区多年积累的集体智慧：

- **MM8BDM 官方 Wiki**：`mm8bdm-modding/references/` 中的文档快照来自 [MM8BDM 官方 Notion Wiki](https://mm8bdm.notion.site/)，由 Trillster 及社区贡献者编撰。
- **武器发布核查清单（Checklist）**：参考并改编自 **StardustMotion** 的 [Ultimate New Weapon Checklist (v6b)](https://gist.github.com/StardustMotion/278531046b736b84f637fbfeaba830e6)。
- **Zandronum 引擎陷阱与网络同步模式**：`zandronum-modding/` 中的引擎与网络预测细节基于 Zandronum 源码验证与 [MM8BDM 官方 Wiki 的网络防不同步教程](https://mm8bdm.notion.site/DECORATE-the-World-57ad77562c6b489f8217f4e6255e4cf3#37a09dfba2d6405b9e5fa02fa6f24f4b)，并结合了社区讨论如 [Zandronum Quirks 讨论帖](https://mm8bdm.net/forum/thread/zandronum-quirks-thread-191) 与 [Trillster 的澄清分析（Post #799）](https://mm8bdm.net/forum/post/799) 进行了纠偏与时效性整理。
- **Mega Man 8-Bit Deathmatch**：由 CutmanMike 及 MM8BDM 开发团队制作。

## 免责声明（Disclaimer）

- 《洛克人》（Mega Man / Rockman）及其相关角色、名称、音画资源之版权均归属于 Capcom（卡普空）所有。
- 《Mega Man 8-Bit Deathmatch》是一款非商业性质的同人游戏。
- 本仓库为面向 AI 辅助编程与模组开发的非官方社区工具，与 Capcom 以及 MM8BDM 官方团队无任何商业关联或官方背书。
