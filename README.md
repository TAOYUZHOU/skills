> **Note:** This repository contains Anthropic's implementation of skills for Claude. For information about the Agent Skills standard, see [agentskills.io](http://agentskills.io).

# Skills
Skills are folders of instructions, scripts, and resources that Claude loads dynamically to improve performance on specialized tasks. Skills teach Claude how to complete specific tasks in a repeatable way, whether that's creating documents with your company's brand guidelines, analyzing data using your organization's specific workflows, or automating personal tasks.

For more information, check out:
- [What are skills?](https://support.claude.com/en/articles/12512176-what-are-skills)
- [Using skills in Claude](https://support.claude.com/en/articles/12512180-using-skills-in-claude)
- [How to create custom skills](https://support.claude.com/en/articles/12512198-creating-custom-skills)
- [Equipping agents for the real world with Agent Skills](https://anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills)

## Agent 成本节约

[agent-cost-control](skills/agent-cost-control/SKILL.md) 约束长任务的模型轮询与子代理浪费：禁止 Astra 子代理、两次状态无变化后退出模型轮询、每个作业唯一监控者、执行层定时检查、可靠恢复回执，以及有明确边界的独立审查。

在 Codex 中请求“从 `TAOYUZHOU/skills` 安装 `skills/agent-cost-control`”，安装后在后续轮次使用 `$agent-cost-control`。也可复制该目录到 `~/.codex/skills/agent-cost-control/`。如需个人默认，在现有全局协作入口引用其正文；仅安装不保证每个对话自动加载。技能不自动修改模型配置或安装后台服务，也不宣称具备硬拦截能力。

示例：“使用 `$agent-cost-control` 执行本次长实验；未完成时由执行器等待，合格、失败或超时再返回主代理。”

## 面向新听众的技术分享

[plain-language-tech-share](skills/plain-language-tech-share/SKILL.md) 用于跨团队技术分享、阶段汇报和研究结果解读。先用一个能复述的结果和例子建立上下文，再用简明图表解释技术决策。保留基线、适用范围和证据链接。

示例：“用 `$plain-language-tech-share` 将这组研究结果写成给第一次听说项目的同事看的分享。”

## HARP 长时行为轨迹分析

[harp-run-atlas](skills/harp-run-atlas/SKILL.md) 用于**总结和分析 agent 的长时行为轨迹**。它将 HARP 的计划依赖（Plan DAG）、计划内策略尝试（Strategy Tree）与审阅、交付证据整理成离线交互图谱。读者可以逐步展开，了解 agent 为什么改换方法、一次重试解决了什么、哪些结果仍然待定。适用于 DOE、CV 等研究工作区的运行复盘与跨案例比较。

在配置好 `WORK_DIR` 的 HARP 引擎目录运行 `bash skill/scripts/harp_skills.sh install TAOYUZHOU/skills --skill harp-run-atlas -y`，可为指定工作区安装。Codex 用户级安装可将本目录复制到 `~/.codex/skills/harp-run-atlas/`。技能目录内含只读采集和离线 HTML 渲染脚本。示例请求：“用 harp-run-atlas 复盘这两个 DOE 工作区，展开每次失败、修正和最终验收的证据。”

# About This Repository

This repository contains skills that demonstrate what's possible with Claude's skills system. These skills range from creative applications (art, music, design) to technical tasks (testing web apps, MCP server generation) to enterprise workflows (communications, branding, etc.).

Each skill is self-contained in its own folder with a `SKILL.md` file containing the instructions and metadata that Claude uses. Browse through these skills to get inspiration for your own skills or to understand different patterns and approaches.

Many skills in this repo are open source (Apache 2.0). We've also included the document creation & editing skills that power [Claude's document capabilities](https://www.anthropic.com/news/create-files) under the hood in the [`skills/docx`](./skills/docx), [`skills/pdf`](./skills/pdf), [`skills/pptx`](./skills/pptx), and [`skills/xlsx`](./skills/xlsx) subfolders. These are source-available, not open source, but we wanted to share these with developers as a reference for more complex skills that are actively used in a production AI application.

## Disclaimer

**These skills are provided for demonstration and educational purposes only.** While some of these capabilities may be available in Claude, the implementations and behaviors you receive from Claude may differ from what is shown in these skills. These skills are meant to illustrate patterns and possibilities. Always test skills thoroughly in your own environment before relying on them for critical tasks.

# Skill Sets
- [./skills](./skills): Skill examples for Creative & Design, Development & Technical, Enterprise & Communication, and Document Skills
- [./spec](./spec): The Agent Skills specification
- [./template](./template): Skill template

## Blog 文档 Skills

| Skill | 用途 | 文档链接 |
|---|---|---|
| [retro-progress-blog](./skills/retro-progress-blog/SKILL.md) | 编写与维护 Retro Engine 技术博客，按站点的变更日志与词表约定更新正文和历史页。 | [Retro Progress 技术博客](http://161.189.194.243/retro-progress/) · [当前数字与变更日志](http://161.189.194.243/retro-progress/history/changelog.html#current) · [词表](http://161.189.194.243/retro-progress/history/glossary.html) · [历史索引](http://161.189.194.243/retro-progress/history/index.html) |
| [write-technical-blog](./skills/write-technical-blog/SKILL.md) | 从代码、实验、论文或报告编写通用技术博客与 HTML 文章。 | [写作规范与资源](./skills/write-technical-blog/SKILL.md) |

维护 `/retro-progress/` 时使用 `retro-progress-blog`；通用技术文章使用 `write-technical-blog`。`retro-progress-blog` 已登记在 [插件索引](./.claude-plugin/marketplace.json) 中。

# Try in Claude Code, Claude.ai, and the API

## Claude Code
You can register this repository as a Claude Code Plugin marketplace by running the following command in Claude Code:
```
/plugin marketplace add anthropics/skills
```

Then, to install a specific set of skills:
1. Select `Browse and install plugins`
2. Select `anthropic-agent-skills`
3. Select `document-skills` or `example-skills`
4. Select `Install now`

Alternatively, directly install either Plugin via:
```
/plugin install document-skills@anthropic-agent-skills
/plugin install example-skills@anthropic-agent-skills
```

After installing the plugin, you can use the skill by just mentioning it. For instance, if you install the `document-skills` plugin from the marketplace, you can ask Claude Code to do something like: "Use the PDF skill to extract the form fields from `path/to/some-file.pdf`"

## Claude.ai

These example skills are all already available to paid plans in Claude.ai. 

To use any skill from this repository or upload custom skills, follow the instructions in [Using skills in Claude](https://support.claude.com/en/articles/12512180-using-skills-in-claude#h_a4222fa77b).

## Claude API

You can use Anthropic's pre-built skills, and upload custom skills, via the Claude API. See the [Skills API Quickstart](https://docs.claude.com/en/api/skills-guide#creating-a-skill) for more.

# Creating a Basic Skill

Skills are simple to create - just a folder with a `SKILL.md` file containing YAML frontmatter and instructions. You can use the **template-skill** in this repository as a starting point:

```markdown
---
name: my-skill-name
description: A clear description of what this skill does and when to use it
---

# My Skill Name

[Add your instructions here that Claude will follow when this skill is active]

## Examples
- Example usage 1
- Example usage 2

## Guidelines
- Guideline 1
- Guideline 2
```

The frontmatter requires only two fields:
- `name` - A unique identifier for your skill (lowercase, hyphens for spaces)
- `description` - A complete description of what the skill does and when to use it

The markdown content below contains the instructions, examples, and guidelines that Claude will follow. For more details, see [How to create custom skills](https://support.claude.com/en/articles/12512198-creating-custom-skills).

# Partner Skills

Skills are a great way to teach Claude how to get better at using specific pieces of software. As we see awesome example skills from partners, we may highlight some of them here:

- **Notion** - [Notion Skills for Claude](https://www.notion.so/notiondevs/Notion-Skills-for-Claude-28da4445d27180c7af1df7d8615723d0)
