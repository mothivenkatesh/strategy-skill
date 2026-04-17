---
title: Playing to Win Strategy Framework
type: concept
tags: [strategy, framework, business]
created: 2026-04-16
updated: 2026-04-16
status: stable
sources: []
---

# Playing to Win Strategy Framework

Strategy framework used as the backbone of the [Strategy Agent Pipeline](strategy-agent-pipeline.md). Originally from A.G. Lafley and Roger Martin. Adapted for evidence-backed, citation-heavy strategy documents.

## 5-Section Structure

### Section 1: WHERE TO PLAY
- **Customer Segment** — ICP table (company size, industry, stage/trigger, buyer role, geography) + anti-personas
- **Problem Space** — core problem, customer quotes, current workarounds, cost of inaction
- **Geography & Delivery Model** — locations, engagement model, timezone strategy
- **Value Chain Position** — advisory / implementation / managed services / enablement
- **Scope Boundary** — what we do, what we refuse, and why

### Section 2: HOW TO WIN
- **Value Proposition** — measurable delta vs alternatives
- **Capability System** — capabilities table with reinforcement links
- **Pricing & Business Model** — model type, unit economics
- **Competitive Differentiation** — competitor table with strengths vs edges

### Section 3: WHAT MUST BE TRUE
- **Market Assumptions** — falsifiable statements with tripwires + review dates
- **Capability Assumptions** — same format
- **Competitive Assumptions** — same format

### Section 4: THE FLYWHEEL
- Node-to-node causal chain with explicit mechanisms
- Break conditions (what kills the loop)

### Section 5: STRATEGIC CHOICES LOG
- Decision | Chose | Rejected | Rationale (with citations)

### Section 0: ONE-PARAGRAPH CONJECTURE
- Written last; dense summary of the entire strategy with 5-8 citations

## Citation Convention

Every factual claim cites `[N]` → theme in evidence panel. Themes traced back to source quotes with URLs. This creates a full audit trail: claim → citation → theme → signal → source URL.

## Application

Used by `/strategy` skill to generate strategy documents for any market/topic. Tested on:
- AI agents consulting (reference `strategy.html`)
- PG Affiliate Program for Cashfree Payments (first live test)

## Links

- Used by: [Strategy Agent Pipeline](strategy-agent-pipeline.md)
- Person: [Mothi Venkatesh](../entities/mothi-venkatesh.md)
