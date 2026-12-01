# mobile-indie-ops

**Chinese-first orchestration Skill for indie mobile apps** — derived from [komako-workshop/stringers](https://github.com/komako-workshop/stringers) (MIT).

This repo does **not** fork Stringers’ datasets or MCP. It adds a clearer routing layer, install checklist, Chinese delivery templates, and an optional handoff to content/studio skills — while styles, flows, market data, and MCP still live on [stringers.io](https://stringers.io).

[SkillPay listing](https://skillpay.alipay.com/public/minnan-zimeiti) · [Upstream Stringers](https://github.com/komako-workshop/stringers) · [Attribution](ATTRIBUTION.md)

---

## Four tracks

| Track | What you get | Zero-login start |
|------|----------------|------------------|
| **Craft / Design** | Route away from generic “AI slop” UI toward real iOS visual systems (`DESIGN.md`, craft floor) | Browse styles + `?pick=` on stringers.io |
| **Flows** | Onboarding & paywall specs from real-device captures (`FLOW.md`) | Flow index / cards on stringers.io |
| **Market** | 520k-app niche, early-bird, revenue & playbook intel | 3 trial MCP calls / day / IP |
| **Preflight** | Local App Store rejection scanner (`stringer-preflight`) | Runs offline, no account |

Ask the agent for **one** job at a time when possible:

> UI de-AI · onboarding/paywall · niche/competitor research · App Store preflight

---

## Why this derivative?

Coding agents already write code. Indie apps still fail on **taste**, **monetization truth**, and **review surprises**.

`mobile-indie-ops` keeps Stringers as the source of truth for data and styles, and focuses on:

1. **Intent → track routing** (Chinese-first prompts and decision table)
2. **Install & MCP setup** in one place
3. **Output template**: conclusion → evidence links → next step (before large code dumps)
4. **Hard constraints**: don’t redesign on routine edits; don’t preach preflight unless asked; don’t invent ratings/data

If you only need the official English skill + MCP, use upstream directly. If you want a Chinese orchestration layer that still points at Stringers, use this package (ideally **alongside** upstream).

---

## Install

```bash
# Recommended: keep the official skill for latest data/MCP guidance
npx skills add komako-workshop/stringers

# This Chinese-first orchestration skill
npx skills add WillNam/mobile-indie-ops
```

### Preflight CLI (optional)

```bash
# From this repo after clone / skill install
install -m 755 scripts/stringer-preflight ~/.local/bin/stringer-preflight

# Or pull upstream scanner
curl -fsSL https://raw.githubusercontent.com/komako-workshop/stringers/main/cli/stringer-preflight \
  -o ~/.local/bin/stringer-preflight && chmod +x ~/.local/bin/stringer-preflight

stringer-preflight /path/to/your/app
```

### Full market MCP (free sign-in)

1. Open https://stringers.io/start.html and get your personal MCP URL  
2. Add it to Cursor / Claude Code / Codex MCP config (see upstream README)

Trial without login:

```bash
curl -sX POST https://stringers.io/mcp/trial/call \
  -H 'Content-Type: application/json' \
  -d '{"tool":"list_waves","args":{"limit":5}}'
```

---

## Prompt examples

```text
按 mobile-indie-ops 帮我做 App 界面去 AI 味
```

```text
Use mobile-indie-ops: redesign this screen and kill the AI-generic look
```

```text
用 mobile-indie-ops 查一个能赚钱的小众赛道，再给付费墙规格
```

```text
Run mobile-indie-ops preflight on this Expo app before App Store submit
```

---

## Repo layout

```text
SKILL.md                 # Agent skill (routing + constraints)
install.md               # Short install notes
references/
  design.md              # UI / craft track
  craft-floor.md         # Anti-AI-slop craft floor
  flows.md               # Onboarding / paywall track
  market.md              # Market intel track
  preflight.md           # Review / preflight track
  mobile-stacks.md       # SwiftUI / Expo / CJK notes
scripts/stringer-preflight
ATTRIBUTION.md
LICENSE.upstream         # Upstream MIT notice
```

---

## License & attribution

- **Upstream:** [komako-workshop/stringers](https://github.com/komako-workshop/stringers) — MIT, Copyright (c) 2026 stringers.io  
- **This derivative:** orchestration, Chinese routing, install checklist, and templates — not an official Stringers product  
- Styles, FLOW screenshots, 520k market data, and MCP remain with Stringers; keep source links and respect trial limits / ToS  

Details: [ATTRIBUTION.md](ATTRIBUTION.md)

---

## Related

- Public SkillPay shelf: https://skillpay.alipay.com/public/minnan-zimeiti  
- Optional content handoff (Chinese creator ops): local `self-media-studio-stack` skill when the app is a media/content product
