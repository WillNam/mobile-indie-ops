# mobile-indie-ops 安装

## Agent Skill

```bash
# 推荐：同时保留上游官方 skill（数据/MCP 指引最新）
npx skills add komako-workshop/stringers

# 本衍生编排版（若已拷到本机）
ls ~/.codex/skills/mobile-indie-ops/SKILL.md
```

对 Agent 说：`按 mobile-indie-ops 帮我做 App 界面去 AI 味` 或 `用 stringers 查赚钱赛道`。

## Preflight CLI

```bash
cp ~/.codex/skills/mobile-indie-ops/scripts/stringer-preflight ~/.local/bin/
chmod +x ~/.local/bin/stringer-preflight
stringer-preflight /path/to/app
```

## 完整 MCP

1. 打开 https://stringers.io/start.html 登录拿个人 URL  
2. 写入 Cursor / Claude / Codex MCP 配置（见上游 README）

## 注意

- 市场试查 3 次/日/IP；深度 SQL/评论/广告库需完整 MCP  
- 样式与 FLOW 资源在 stringers.io，本包不镜像数据集
