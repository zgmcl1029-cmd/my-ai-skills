# 本机 AI Skill 备份包

本仓库备份了本机已安装的 8 个开源 AI Agent Skill，每个目录均保留原项目许可证与出处说明。

本机安装目录：`C:\Users\Administrator\.workbuddy\skills\`

## Skill 清单

| 序号 | 目录 | 用途 | 官方仓库 | 原许可证 |
|---|---|---|---|---|
| 1 | `ppt-master` | 生成原生可编辑 PowerPoint | https://github.com/hugohe3/ppt-master | MIT |
| 2 | `openmontage` | 一句话走完调研、脚本、素材、配音、字幕、剪辑和渲染 | https://github.com/OpenMontageInc/OpenMontage | AGPL-3.0 |
| 3 | `awesome-gpt-image-2` | GPT-Image-2 / 2.5 生图提示词与案例库 | https://github.com/freestylefly/awesome-gpt-image-2 | MIT |
| 4 | `huashu-design` | 一整套可交付设计（原型、幻灯片、动画、信息图） | https://github.com/alchaincyf/huashu-design | MIT |
| 5 | `archify` | 把流程与系统做成能点、能展开的交互图 | https://github.com/tt-a1i/archify | Apache-2.0 |
| 7 | `guizang-social-card-skill` | 文章转小红书竖版图文与公众号封面 | https://github.com/op7418/guizang-social-card-skill | AGPL-3.0 |
| 8 | `genoffice` | 直接读写真实的 Word / Excel / PPT 文件 | https://github.com/genspark-ai/genoffice | Apache-2.0 |
| 10 | `agent-reach` | 读取小红书、B站、X 等需登录平台内容 | https://github.com/Panniantong/Agent-Reach | MIT |

## 安装说明

- 直接把对应目录复制到 WorkBuddy 用户技能目录 `~/.workbuddy/skills/` 即可识别（目录根需有 `SKILL.md`）。
- `awesome-gpt-image-2`、`genoffice`、`openmontage` 三个项目原仓库的 `SKILL.md` 位于子目录或隐藏目录中，为便于 WorkBuddy 识别，在其根目录额外补充了入口 `SKILL.md`（标明真实入口文件），原项目文件与 LICENSE 未改动。
- `agent-reach` 使用本机已安装的 1.6.2 版本，官方仓库为版本模板发布方式，故以本机可用版本为准。
- `ppt-master` 首次使用需在其目录执行 `pip install -r requirements.txt`；`openmontage` 需 Python 3.10+、FFmpeg、Node.js 18+ 并执行 `make setup`；`genoffice` 需安装 GenOffice 桌面应用或配置 CLI；`agent-reach` 需按原说明安装 `agent-reach` 命令。

## 完整压缩包（packages/）

因本机到 GitHub 的大批量小文件直传受限，仓库根目录仅放各 Skill 的 `SKILL.md` 与许可证供直接预览；**`packages/` 目录提供 8 个 Skill 的完整 zip 备份（含全部脚本、模板、案例、依赖与原许可证）**。超过 25MB 的包已按 `.001`、`.002`… 分卷，下载后合并解压即可：

Windows 命令提示符：
```
copy /b <名称>.zip.001 + <名称>.zip.002 + ... <名称>.zip
```

合并后解压到 `~/.workbuddy/skills/` 下对应目录名即可使用。

## 工具软件备份（tools/）

| 目录 | 软件 | 版本 | 说明 |
|---|---|---|---|
| `tools/HandBrake-1.12.0` | HandBrake（开源视频转码工具，GPL-2.0） | 1.12.0 | 官方 Windows x64 GUI 压缩包 + SHA-256 校验值；本机解压于 `D:\Tools\HandBrake\` |

## 版权

所有源码版权归各原作者所有，本仓库仅作本机安装备份，重新分发请遵守各目录内对应 LICENSE（AGPL-3.0 项目需保留源码与许可证）。
