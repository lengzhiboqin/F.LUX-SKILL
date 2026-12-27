# F.LUX-SKILL

F.LUX 品牌运营自动化技能包，当前仓库保留以下 4 项可复用 AI 技能。

## 技能清单

| 技能 | 用途与主要场景 |
|---|---|
| [agent-communication-digest](agent-communication-digest/SKILL.md) | 汇总多个 AI 助手的沟通记录，生成按 Agent 和日期归档的本地 Markdown，并同步到飞书多维表格；用于每日沟通记录整理与追溯。 |
| [douyin-daily-analysis](douyin-daily-analysis/SKILL.md) | 分析抖音创作者后台数据和近期热门视频，生成账号复盘、选题策划及分镜脚本；用于「帮主出发啦」账号日常运营。 |
| [flux-ui-design](flux-ui-design/SKILL.md) | 提供 F.LUX 前端设计规范，包括紫梅配色、明暗主题、毛玻璃、布局与动效；用于设计或改造页面、工作台和多步向导。 |
| [xhs-publisher](xhs-publisher/SKILL.md) | 调研并创作美妆即时零售主题的小红书笔记和封面，待用户确认后辅助填入发布页面；用于选题、内容制作与人工确认发布。 |

## 仓库结构

```text
F.LUX-SKILL/
├── agent-communication-digest/
├── douyin-daily-analysis/
├── flux-ui-design/
├── xhs-publisher/
├── sync_skills.sh
└── README.md
```

每个技能目录内的 `SKILL.md` 是对应技能的使用说明；其 `references/`、`scripts/` 等文件为技能资源。

## 同步脚本

`sync_skills.sh` 用于将配置的本地技能源同步到仓库，并按脚本规则推送变更。脚本会自动发现源目录中含有 `SKILL.md` 的技能目录；因此，若要保持本仓库仅包含上表四项，请先确保本地技能源也仅包含这些技能，再运行同步。
