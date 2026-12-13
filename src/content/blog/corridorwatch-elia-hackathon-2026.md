---
title: "CorridorWatch: 1st Place at the Elia Group AI Hackathon 2026"
description: "We won the Elia Group AI Hackathon in Brussels with CorridorWatch, an open-source early-warning system for the high-voltage grid. It reads public news and social posts in four languages, verifies every claim, and ranks threats by what the grid would actually lose. The AI proposes; versioned rules decide."
date: 2026-12-13
tags: ["agentic-ai", "hackathon", "osint", "grid-security", "responsible-ai", "pypsa", "rust", "elia-group"]
draft: false
cover: "/blog/corridorwatch-elia-hackathon-2026/cover.webp"
---

*Silent when nothing matters. Speaks with evidence when it does.*

**TL;DR:** We won **1st place** at the **Elia Group AI Hackathon 2026** (Brussels, 9–11 December) with
**CorridorWatch**. It turns thousands of public headlines into one cited, grid-ranked case that a security analyst
can act on. Language models do the reading and arguing. Deterministic, versioned rules make every decision.

<figure>
<video controls muted loop playsinline preload="metadata" poster="/blog/corridorwatch-elia-hackathon-2026/demo-poster.webp" aria-label="48-second CorridorWatch demo: news items filtered, an injection post quarantined, a synthetic Zeebrugge case ranked, simulated on the grid, and reported"><source src="/blog/corridorwatch-elia-hackathon-2026/demo.mp4" type="video/mp4"></video>
<figcaption>The 48-second pitch demo (silent). The Zeebrugge case shown is <strong>SYNTHETIC</strong>; the pipeline, rules, grid model and agents are the real system.</figcaption>
</figure>

## The win and the challenge

Elia Group runs the high-voltage grid in Belgium (Elia) and in north-east Germany (50Hertz). At their AI Hackathon
in Brussels, we picked the **Security Risk Intelligence / Crisis Response** challenge: build an OSINT early-warning
system for the grid.

The format was tight. Build during the event, then a **3-minute pitch and 3 minutes of Q&A**, a pre-recorded demo,
and one `.pptx`. The jury scored seven criteria: relevance, **actionability** (the weighted one for this
challenge), reliability, innovation, usability, security & privacy, and scalability & maintainability.

We were a team of two. My teammate took track B (frontend and UX), I took track A (backend and data). I started
preparing on 6 December. Then, on day 1, I interviewed **a security analyst at Elia Group** about their actual working
day, and that conversation reshaped the whole product.

## The problem: an outside-in view of the grid

Physical and hybrid threats to a grid rarely arrive as a neat alert. Activist direct action, sabotage, hybrid
attacks by state actors, campaigns against new grid projects, damage to subsea cables: they first show up in
public news and public social posts, in four languages, mixed with thousands of irrelevant headlines.

The precedents are real and public: arson on a high-voltage pylon in **Grünheide** that cut power to a major
factory (March 2024), drones reported over the **Doel** nuclear site (November 2025), and damage to the
**Finland–Estonia** subsea power cable (December 2024).

An analyst cannot read all of it. A keyword alert tool drowns them in noise. What they need is the one item that
matters, with proof, ranked by consequence.

## What CorridorWatch does: the analyst's day

CorridorWatch reads public news and public social channels in **Dutch, French, German and English**, drops the
noise, checks every claim against its source, and ranks what is left by **what losing the asset would do to the
grid**, using an N-1 simulation on a PyPSA model of the European grid.

Here is one real test run, end to end:

![Funnel: 3,136 items read, 2,606 filtered out, 4 quarantined as manipulation attempts, 16 claims verified, 10 stories, 1 critical alert](/blog/corridorwatch-elia-hackathon-2026/g-funnel.webp)

The navigation follows the analyst's day, step by step, exactly as the interview described it. Click through:

<div class="demo-steps">
<input type="radio" name="cw-demo" id="cw-s1" checked><input type="radio" name="cw-demo" id="cw-s2"><input type="radio" name="cw-demo" id="cw-s3"><input type="radio" name="cw-demo" id="cw-s4"><input type="radio" name="cw-demo" id="cw-s5"><input type="radio" name="cw-demo" id="cw-s6">
<div class="demo-tabs" role="tablist" aria-label="The analyst's day">
<label for="cw-s1"><b>1</b> Listen</label><label for="cw-s2"><b>2</b> Rank</label><label for="cw-s3"><b>3</b> Project</label><label for="cw-s4"><b>4</b> Drill</label><label for="cw-s5"><b>5</b> Report</label><label for="cw-s6"><b>+</b> Pylo</label>
</div>
<div class="demo-panel s1">
<img src="/blog/corridorwatch-elia-hackathon-2026/02-the-wire-listen.webp" alt="News stream grouped by threat lane, each item with a step trail" loading="lazy">
<p class="demo-kicker">The Wire</p>
<p>77 news feeds plus public social channels in one stream, in three threat lanes. Every item shows the five steps it walked (<strong>Pull → Filter → Sanitize → Verify → Summarize</strong>) and why it stopped. A vigil or a bike race near a substation stops at the filter, with the reason written down.</p>
</div>
<div class="demo-panel s2">
<img src="/blog/corridorwatch-elia-hackathon-2026/05-leaderboard.webp" alt="Ranked list of cases with score breakdown and a Simulate button" loading="lazy">
<p class="demo-kicker">Leaderboard</p>
<p>Cases on <em>our</em> grid, ranked by social hostility, grid criticality (N-1), momentum and dated calls to action. The score breakdown is always visible, so the analyst can see why a case sits where it sits.</p>
</div>
<div class="demo-panel s3">
<img src="/blog/corridorwatch-elia-hackathon-2026/06-live-map.webp" alt="Map of the European high-voltage grid with case markers" loading="lazy">
<p class="demo-kicker">Live map</p>
<p>The case projected onto the real grid in 2D and 3D: Belgian, German and European lines lifted by voltage, N-1 load columns, outages, and the alert radius around each case.</p>
</div>
<div class="demo-panel s4">
<img src="/blog/corridorwatch-elia-hackathon-2026/08-grid-simulation-cascade.webp" alt="Map around Zeebrugge with the affected lines and a simulation panel" loading="lazy">
<p class="demo-kicker">Drills</p>
<p>One click runs a power-flow simulation: cascade, N-1 stability, emergency state and MW lost. On the synthetic arson case near the Zeebrugge substation, the grid model loses <strong>168 MW</strong>. Runs can be compared side by side.</p>
</div>
<div class="demo-panel s5">
<img src="/blog/corridorwatch-elia-hackathon-2026/11-report.webp" alt="Report draft with checklist, contacts and TLP label" loading="lazy">
<p class="demo-kicker">Reports</p>
<p>Bottom line first, a cited timeline, and what to check next. The analyst validates the draft and sends it with their own mail, Teams or calendar. The system never acts on its own.</p>
</div>
<div class="demo-panel s6">
<img src="/blog/corridorwatch-elia-hackathon-2026/13-pylo-assistant.webp" alt="Assistant panel with suggested questions" loading="lazy">
<p class="demo-kicker">Home + Pylo</p>
<p>A widget desktop (risk map, incidents, grid pulse, feed funnel, agenda, sticky notes) and Pylo, a quiet assistant that answers from the live picture and cites the stories it used.</p>
</div>
</div>

![CorridorWatch home screen with a grid risk map of Belgium and Germany, an incidents card, headlines and a feed funnel](/blog/corridorwatch-elia-hackathon-2026/01-home-desktop.webp)

It works on the phone too:

<div class="phone-strip">
<img src="/blog/corridorwatch-elia-hackathon-2026/m-01-home-phone.webp" alt="Phone screen: Home" loading="lazy"><img src="/blog/corridorwatch-elia-hackathon-2026/m-02-leaderboard-phone.webp" alt="Phone screen: Leaderboard" loading="lazy"><img src="/blog/corridorwatch-elia-hackathon-2026/m-03-signals-phone.webp" alt="Phone screen: Signals" loading="lazy"><img src="/blog/corridorwatch-elia-hackathon-2026/m-04-live-map-phone.webp" alt="Phone screen: Live map" loading="lazy"><img src="/blog/corridorwatch-elia-hackathon-2026/m-05-wire-phone.webp" alt="Phone screen: The Wire" loading="lazy">
</div>

### On real news, during the event

On 9–10 December a substation fault left **Bernau**, near Berlin, without power for hours. CorridorWatch raised a
**WARNING**, checked Elia Open Data by itself (no 220/380 kV outage published nearby), and **did not escalate to
critical** once police ruled out sabotage. Quiet by default, on real data. That is the behaviour we designed for.

## Architecture and tech stack

```
public sources ─► ingestion ─► guardrails ─► cases & verification ─► risk ─► UI / alerts (allowlist)
 (news, social,    (pull,       (sanitize,    (claims, evidence       (urgency,
  open data)        dedup)       injection,    ladder, agent crew)     N-1 ranking)
                                 envelope)          │                      ▲
                                             agents (Rust)          gridsim (PyPSA N-1)
                       every step ──────────► hash-chained audit log
```

![Architecture: intake pipeline, agent crew, gridsim service and audit log](/blog/corridorwatch-elia-hackathon-2026/g-architecture.webp)

The backend is a **modular monolith with DDD bounded contexts**, with side services behind versioned API contracts:
gridsim (grid physics), the Rust agent runtime, a knowledge graph, and socialfetch. Seven services in Docker Compose.

| Layer | Tech |
|---|---|
| Backend | Python 3.12, FastAPI, Pydantic v2, httpx, feedparser, h3; pytest, ruff |
| Grid physics | PyPSA (PyPSA-Eur public grid), HiGHS solver, pandapower, networkx |
| Agents | Rust, OpenWorker SDK, axum, tokio, reqwest |
| Models | Claude Sonnet / Haiku / Opus 5.5 (text), NVIDIA Nemotron Super / Super-VL via Nebius Token Factory (vision), deterministic replay fallback; routing with fallback chains and budget caps |
| Memory | Knowledge-graph service, Chroma vector memory |
| Frontend | React 19, TypeScript (strict), Vite, MapLibre GL 5, deck.gl 9, three.js / 3d-force-graph, React Flow |
| Ops | Docker Compose (7 services), nginx, Makefile, uv |

**Intake** covers GDELT, 77 RSS feeds, Elia Open Data, public Telegram previews plus an inbound tip-line bot,
Mastodon and Bluesky. It is multimodal: images and video keyframes from public posts are read by NVIDIA
Nemotron Super-VL, and translations always keep the original text next to them.

The **agent crew** (Reader, Matcher, Advocate, Skeptic, Writer and Jury) argues every story, on open models from
different vendors hosted on Nebius Token Factory, so no single model decides.

![Cards for each agent with its model route, skills and guards](/blog/corridorwatch-elia-hackathon-2026/14-agent-crew.webp)

And the engineering numbers, as of v0.10.0 on 11 December:

- **449 backend tests** plus 63 more across the gridsim, socialfetch and knowledge-graph services, all green,
  including a golden replay test of the whole pipeline.
- **21 architecture decision records**.
- **10 versioned iterations** (v0.1.0 → v0.10.0), each reviewed, tested and documented with an iteration report.

## Approaches I'm proud of: trust by design

![The six trust principles of CorridorWatch](/blog/corridorwatch-elia-hackathon-2026/g-trust.webp)

**1. The AI proposes, versioned rules decide.** Models extract, translate, argue and draft. Credibility, urgency,
case status, alerts and scores come from about **95 deterministic, versioned rules**. Every decision is explainable
and replayable. Even the grid-relevance gate works this way: the LLM proposes *direct / indirect / none* with a
verbatim quote, and a rule makes the call. Unrelated marches and vigils are dismissed with a reason, audited and
reversible.

**2. Rank by grid impact, not by article count.** Off-the-shelf OSINT tools count mentions. We ask *what does the
grid lose if this asset trips?*, and answer it with N-1 physics.

**3. Quiet by default.** No alert unless it matters. Alerts go only to an analyst allowlist. A failing source shows
"unavailable", never "no incident".

**4. Trust by construction.** Every claim carries a source URL, a timestamp, a verbatim quote and a credibility
label; a quote not found in the source is rejected, and confirmation needs two independent sources. Incoming text
goes through sanitize → injection check → nonce envelope, and quarantined text never reaches a model. Every step
lands in a **hash-chained audit log**.

**5. Privacy and legality first.** Public sources only, no logins or paywalls, no profiling of individuals (events,
places and assets only), personal handles redacted at ingestion, and live social channels disabled until a legal
sign-off. We explicitly **rejected** automated multi-account social media collection, and wrote it down in an ADR.

**6. Demo-proof.** The whole system runs **without any LLM key** on a deterministic replay path: cheap,
offline-capable, and immune to conference Wi-Fi.

## Challenges, and how we got past them

**Pivoting on day 1.** After the analyst interview, we dropped a lot of what I had prepared (a scenario studio, a flow
editor, several pages) and rebuilt the app around their real day. It hurt. It was the right call, and the navigation
you see above is the direct result.

**Noise versus signal.** Thousands of items a day, and most "grid" or "protest" stories are irrelevant. A triage
pre-filter plus the LLM-proposes, rule-decides relevance gate took it from 3,136 items to one critical alert.

**Multi-vendor agents.** OpenWorker has no Python SDK, so the agent runtime is in Rust. One open model emitted
malformed tool calls; a small streaming proxy that normalises responses fixed it.

**Public data limits.** The public OpenStreetMap Overpass API was overloaded, so we moved the grid model to PyPSA-Eur
open data. And there is no public telecom-to-grid dependency data at all.

**Performance.** Audit-log `fsync` ate about 90% of each pipeline cycle until we moved SQLite to WAL mode. A heatmap
layer was too slow on the 3D map, so it became a GPU glow layer.

**Multimodal edges.** The vision model rejects video as a data URL, so we send ffmpeg keyframes. No hosted model
accepted audio yet.

**Three minutes.** Compressing three days of work into a story that hits seven jury criteria, with an offline demo
and one `.pptx`, was its own engineering problem.

## What I learnt

- **Talk to the real user before writing more code.** One interview beat days of assumptions.
- **In high-stakes domains, put LLMs inside guardrails.** Let them propose; let auditable rules decide.
- **"Quiet when nothing matters" is a feature.** Actionability beats volume.
- **Design for the demo failing.** The deterministic replay path removed network and API-key risk.
- **Legal and privacy constraints are design inputs, not blockers.** Saying no is part of the work.
- **Small, versioned, tested iterations** let you move fast without breaking the demo.
- **Pair-programming with an AI agent multiplies output**, but only with clear rules, reviews and tests around it.
  I built with Claude Code as a coding partner; the decisions, the domain research and the pitch were ours.

## What comes next

Our ask to the jury was a **6-week pilot** under real conditions, measuring time-to-awareness, false alerts per
week and analyst hours saved. Today we have a golden replay on synthetic data only, so a measured error rate on real
data is the first thing a pilot has to produce. Beyond that:

- a "next action" on every leaderboard card, and a scheduled 07:00 daily brief;
- a better single-column phone layout;
- live social channels once each has a legal sign-off, and audio intake when an audio-capable model is available;
- connectors to the SIEM and GIS tools the security team already uses;
- more regions and TSOs, with the analyst's own report template as the dossier format.

## Thank you

To the Elia Group organisers for a challenge rooted in a real operational problem, and to the security analyst who
gave us an hour of their day: that conversation is the reason the product makes sense. To the mentors and the jury
for sharp questions, and to the other teams for three intense, generous days in Brussels. And to my teammate: two
people, two tracks, one product.

## Notes

- Every demo case shown here (Zeebrugge, Avelgem, Lubmin…) is **SYNTHETIC** and labelled as such in the app.
- CorridorWatch is a hackathon project. It is not deployed at, or endorsed by, Elia Group; the pilot is a proposal.
- The code repository is private for now.
