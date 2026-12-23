---
name: openmontage
description: 开源 Agent 视频制作系统，一句话走完调研、脚本、素材生成、配音、字幕、剪辑和渲染。当用户要用 AI 组装完整视频、宣传片、解说视频或多平台视频内容时使用。
metadata:
  homepage: https://github.com/OpenMontageInc/OpenMontage
---

# OpenMontage

本目录是 `OpenMontageInc/OpenMontage` 完整仓库，包含 11 条制作流水线、49 个制作工具、400+ 制作知识/导演 Skill（位于 `.claude/skills/` 与 `.agents/skills/`）。

## 使用入口

1. 动手前先读 `AGENT_GUIDE.md`（项目强制要求，含路由规则），概览见 `PROJECT_CONTEXT.md`。
2. 环境与依赖：Python 3.10+、FFmpeg、Node.js 18+，执行 `make setup` 或按 `README_zh-CN.md` 手动安装。
3. 制作流程走 `pipeline_defs/` 与 `skills/pipelines/` 中的阶段导演 Skill，不要自行拼凑流程。
4. 常用中文说明见 `README_zh-CN.md`。

注意：生成视频需要配置对应模型/素材服务密钥（见 `.env.example`），本 Skill 只负责流程编排，不自带密钥。
