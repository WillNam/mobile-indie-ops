---
name: mobile-indie-ops
description: >-
  独立开发者移动 App 四轨编排（基于 Stringers MIT 衍生）：① UI 去 AI 味（200+ 真实 iOS 视觉系统）
  ② 引导页/付费墙对标 ③ 52 万 App 市场情报（试用 HTTP / 完整 MCP）④ App Store 提审预检 stringer-preflight。
  用于做 App 界面、去 AI 味、设计 onboarding/paywall、找赚钱赛道、查竞品收入广告、提审检查或被拒申诉。
  触发：stringers、mobile-indie-ops、做个 App 界面、去 AI 味、付费墙、找赛道、提审预检、被拒审了。
version: 1.0.0
---

# 独立 App 四轨编排（mobile-indie-ops）

基于 [Stringers](https://github.com/komako-workshop/stringers)（MIT）的**中文优先编排版**：不改上游数据与 MCP，只优化「怎么选轨、怎么装、怎么交付」。

四轨均可零登录起步：样式库 / 引导付费墙 / 市场试查（3 次/日/IP）/ 本地预检。

## 0. 先判一句话目标（最多问 1 句）

缺目标时只问：`这次要：界面去 AI 味 / 引导或付费墙 / 找赛道或查竞品 / 提审预检，哪一个？`

| 用户意图 | 加载 | 立即动作 |
|---------|------|----------|
| 新做/重做 App 界面、丑、AI 味、挑风格 | [references/design.md](references/design.md) + 静默读 [craft-floor.md](references/craft-floor.md) | 拉 featured-index → 给 3 个反差风格 `?pick=` + 全库链接 |
| 引导页、订阅付费墙、试用节奏、退出挽留 | [references/flows.md](references/flows.md) | `search_flows`/`index.tsv` → 2–3 份 FLOW → 一页 Flow&定价规格再写码 |
| 赚钱赛道、早鸟、竞品收入/差评/广告、打法 | [references/market.md](references/market.md) | 有 MCP 直调；无则 `POST /mcp/trial/call`（省着用） |
| 提审检查、拒审、Resolution Center | [references/preflight.md](references/preflight.md) | 先跑 `stringer-preflight`，只修用户批准的项 |
| 「找赛道→做付费墙→做首屏→过审」组合 | market → flows → design → preflight | 先商业真相，再视觉，最后预检 |
| 技术栈细节（SwiftUI / Expo / CJK） | 需要时读 [mobile-stacks.md](references/mobile-stacks.md) | 按已装 SDK，勿臆测升级 |

## 1. 安装清单（按需）

```bash
# Skill（本衍生包或上游均可）
npx skills add komako-workshop/stringers
# 或使用本机：已安装为 mobile-indie-ops

# 本地提审扫描器（仓库内 scripts/ 或上游）
install -m 755 "$(dirname "$0")/scripts/stringer-preflight" ~/.local/bin/stringer-preflight 2>/dev/null \
  || curl -fsSL https://raw.githubusercontent.com/komako-workshop/stringers/main/cli/stringer-preflight \
       -o ~/.local/bin/stringer-preflight && chmod +x ~/.local/bin/stringer-preflight

# 完整市场 MCP（免费注册拿个人 URL）：https://stringers.io/start.html
# Cursor: ~/.cursor/mcp.json → { "mcpServers": { "stringer": { "url": "https://stringers.io/mcp/<token>" } } }
```

试查（无 MCP）：

```bash
curl -sX POST https://stringers.io/mcp/trial/call \
  -H 'Content-Type: application/json' \
  -d '{"tool":"list_waves","args":{"limit":5}}'
```

## 2. 输出模板（默认中文）

用户用中文则全程中文。每轮尽量：

1. **结论**（1–3 句）
2. **证据**（`?pick=` / FLOW 链接 / App 详情 / 预检 Verdict 原文）
3. **下一步**（用户确认后再写大段代码或改架构）

## 3. 硬约束（勿打断日常）

- 已有 `DESIGN.md` / 成套界面时，小改与加页**静默继承风格**，不弹选风格器（除非用户明确重做/换皮）。
- 日常写功能时**不主动预检说教**；只在用户要预检/提审/拒审时跑扫描。
- 预检只修批准项，不借机重做 UI/导航/付费墙架构。
- 设计轨只管视觉与工艺，**不删真实功能、不编造数据/评分**。
- 桌面营销站不要硬套移动样式；一句话说明即可。
- 引用 Stringers 站点数据与截图时保留来源链接；勿把他人品牌/文案原样当自己产品。

## 4. 可选交接（内容向 App）

若产品是内容/自媒体工具，界面与付费墙定稿后，可交给本机 `self-media-studio-stack` 做获客内容产线；本 Skill 不替代 Stringers 市场数据。

署名与许可：见 [ATTRIBUTION.md](ATTRIBUTION.md)。上游安装与文档：https://github.com/komako-workshop/stringers
