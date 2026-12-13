---
title: "SpareKey"
summary: "Multi-agent case manager for short-stay flats, built in 30 hours at Big Berlin Hack 2026 (Arbio track). A guest reports broken heating by chat, voice or photo; eight Gemini agents on Google ADK triage, investigate over MCP tools and plan, while deterministic guardrails decide what actually happens. Agents propose, code decides."
stack: ["Google ADK", "Gemini", "MCP (FastMCP)", "FastAPI", "Neo4j", "Event sourcing", "Arize Phoenix", "Gradium voice"]
featured: true
badge: "Big Berlin Hack 2026 · built in 2 days"
image: "/projects/sparekey.webp"
cover: "/blog/sparekey-big-berlin-hack-2026/cover.webp"
order: 0.5
---

Built at **Big Berlin Hack 2026** (Berlin, 28–29 November) for the **Arbio** track *"From guest problem to
fixed"*, with a team of five. I designed and wrote the **case brain** (the agentic core) and led the integration.

- **Agents propose, code decides:** 8 agent roles (vision, triage, investigator, planner, writer, reviewer, …) fill
  typed schemas; code checks every plan against the playbook (9 case types), budget and evidence before anything
  is booked.
- **MCP tools:** 14 tools on 2 FastMCP servers for reservations, units, past cases, knowledge and web search.
- **Safety:** reply claim review, leak filter, run budgets, and a prompt-injection photo as a golden test.
- **Measured:** 12/12 golden scenarios on the fast and balanced profiles; status turns on a voice call cut from
  24–30 s to ~2 s; classifier latency bug fixed (8 s → 0.2 s).
- **Resilient:** every agent has a deterministic fallback; 125 tests pass with zero API keys.

*Hackathon prototype on Arbio's invented demo data. It is not deployed and not running today.*

Full write-up: [SpareKey: what we built in 30 hours at Big Berlin Hack 2026](/blog/sparekey-big-berlin-hack-2026).
