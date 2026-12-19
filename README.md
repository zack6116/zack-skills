# zack-skills

> **Zack说AI 开源实用 Agent Skills 合集（持续更新）**  
> 开箱即用的 Agent `SKILL.md` 工作流沉淀，适配 Claude Code、Codex、Cursor 等支持 Skills 规范的智能体工具。

## 目录列表

| Skill 名称 | 中文名 | 路径 | 一句话说明 |
|---|---|---|---|
| `zack-hot-note-workflow` | 科学爆款工作流 | [`skills/zack-hot-note-workflow/`](skills/zack-hot-note-workflow/) | 把小红书/抖音内容创作与获客笔记拆成 6 步判断链路：定位 → 校准 → 选题 → 写作 → 发布前四查 → 发布后复盘 |

## 快速安装

使用 Skills CLI 一键安装单个 Skill：

```bash
npx skills add zack6116/zack-skills --skill zack-hot-note-workflow
```

或者直接下载对应目录下的 `SKILL.md`，放进你的 Agent 工具（如 Claude Code、Codex、Cursor）的 `skills/` 目录中即可触发；使用网页版或手机端 AI 时，也可以将 `SKILL.md` 正文粘贴到自定义智能体的系统规则中使用。

## 相关入口与开源互链

- **Skills 专题与完整拆解**：https://coderfather.com/skills/
- **开源配套底座（数字军团总控台）**：https://github.com/zack6116/agent-mission-control
- **交流与私教 / 顾问咨询**：微信 `zack6116`（备注来源与需求）

## License

本项目采用 [MIT License](LICENSE) 开源。各 Skill 内的来源与边界说明详见对应 `SKILL.md` 与 `README.md`。
