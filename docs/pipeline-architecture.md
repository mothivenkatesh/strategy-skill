---
title: Strategy Agent Pipeline
type: concept
tags: [agents, strategy, market-research, skills, pipeline]
created: 2026-04-16
updated: 2026-04-16
status: stable
sources: []
---

# Strategy Agent Pipeline

An agentic market research pipeline built as a Claude Code skill (`/strategy`) that takes any business topic as input, scrapes 9 real sources, and generates a complete strategy document with inline citations and an evidence panel.

## Pipeline Architecture (7 steps)

```
[1] INTAKE    → clarify topic, keywords, target subreddits/repos
[2] SCRAPE    → 9 sources via WebSearch + WebFetch + gh CLI
[3] EXTRACT   → Claude reads raw items, extracts structured signals
[4] CLUSTER   → group signals into themes by semantic similarity
[5] SYNTHESIZE → write full strategy using Playing to Win framework with [N] citations
[6] SCORE     → Layer A (objective verification) + Layer B (expert panel simulation)
[7] GENERATE  → assemble self-contained HTML report with evidence panel + interactive drawer
```

## 9 Source Adapters

| Source | Method | Signal Type |
|--------|--------|-------------|
| Reddit | WebSearch `site:reddit.com` → WebFetch | Practitioner pain, sentiment, workarounds |
| GitHub Issues | `gh search issues` CLI | Technical failures, framework bugs, feature gaps |
| Stack Overflow | WebSearch `site:stackoverflow.com` | Integration problems, documentation gaps |
| Clutch | WebSearch `site:clutch.co` | Service buyer expectations, review signals |
| Job postings (Indeed) | WebSearch `site:indeed.com` | Hiring demand, skill gaps, market investment |
| HF Forum | WebSearch `site:discuss.huggingface.co` | ML/AI community needs |
| YouTube | WebSearch `site:youtube.com` | Content trends, practitioner education gaps |
| OpenAI Forum | WebSearch `site:community.openai.com` | Production reliability, model limitations |
| Custom URLs | WebFetch direct | Competitor pages, reports, user-provided |

## Strategy Framework: Playing to Win

Section 0: One-Paragraph Conjecture
Section 1: WHERE TO PLAY (customer, problem, geography, value chain, scope)
Section 2: HOW TO WIN (value prop, capabilities, pricing, differentiation)
Section 3: WHAT MUST BE TRUE (market/capability/competitive assumptions + tripwires)
Section 4: THE FLYWHEEL (reinforcing loop + break conditions)
Section 5: STRATEGIC CHOICES LOG

## Dual-Layer Scoring

**Layer A — Objective Verification (8 metrics):**
cross_source_validation, source_coverage, recency, counter_signal_ratio, specificity, citation_verifiability, citation_chain, signal_saturation

**Layer B — Expert Panel Simulation (7 dimensions):**
where_to_play, how_to_win, what_must_be_true, coherence, flywheel, falsifiability, competitor_test

## Output Format

Self-contained HTML file matching the strategy.html reference format:
- Dashboard with 4 stat cards + 2 score panels (gauge + bar charts)
- Strategy tab with inline `[N]` citations → clickable drawer with evidence
- Evidence tab with themed articles, quotes, source links, backlinks
- Tab switching + citation drawer JavaScript
- All CSS inlined — single portable file

## File Locations

- Skill: `~/.claude/skills/strategy/SKILL.md`
- Framework template: `~/.claude/skills/strategy/framework.md`
- Scoring rubrics: `~/.claude/skills/strategy/scoring.md`
- HTML template: `~/strategy-agent/report_template.html`
- Output: `~/strategy-agent/output/{topic}-strategy.html`
- State: `~/strategy-agent/state/{topic}/` (raw.json, signals.json, themes.json, strategy.md, scores.json)

## Scheduled Routine

`strategy-weekly-refresh` — Wednesdays 10:43 AM — re-scrapes and regenerates all tracked topics.

## Origin

Reverse-engineered from `strategy.html` — a strategy document auto-generated for the "ai_agents" topic using `generate_strategy.py` with Claude Opus 4.6. The HTML structure, CSS, JS (tab switching, citation drawer, backlinks), scoring layers, and evidence panel format were all extracted from this reference file.

## Links

- Part of: [AI Agent Stack](ai-agent-stack.md)
- Related: [Claude Code Skills Library](claude-code-skills.md)
- Person: [Mothi Venkatesh](../entities/mothi-venkatesh.md)
