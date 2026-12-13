---
title: "CorridorWatch"
summary: "1st place, Elia Group AI Hackathon 2026. Open-source early warning for the high-voltage grid: reads public news and social posts in four languages, verifies every claim, and ranks threats by MW the grid would lose (N-1 on PyPSA). The AI proposes, versioned rules decide."
stack: ["Multi-Agent (Rust)", "PyPSA", "FastAPI", "Claude", "NVIDIA Nemotron", "React", "deck.gl"]
featured: true
badge: "1st place · Elia Group AI Hackathon 2026"
image: "/projects/corridorwatch.webp"
cover: "/blog/corridorwatch-elia-hackathon-2026/cover.webp"
order: 0
---

Winner of the **Elia Group AI Hackathon 2026** (Brussels, 9–11 December), Security Risk Intelligence /
Crisis Response challenge.

<figure>
<video controls muted loop playsinline preload="metadata" poster="/blog/corridorwatch-elia-hackathon-2026/demo-poster.webp" aria-label="48-second CorridorWatch demo"><source src="/blog/corridorwatch-elia-hackathon-2026/demo.mp4" type="video/mp4"></video>
<figcaption>48-second demo. The Zeebrugge case is SYNTHETIC; pipeline, rules, grid model and agents are real.</figcaption>
</figure>

- **Listen → Rank → Project → Drill → Report:** the app follows a real Elia security analyst's day, learned in an
  interview on day 1.
- **Grid-impact ranking:** N-1 power-flow simulation on PyPSA-Eur (synthetic Zeebrugge arson case: 168 MW lost).
- **Agent crew in Rust** (Reader, Matcher, Advocate, Skeptic, Writer, Jury) on multi-vendor open models; the final
  label always comes from ~95 versioned, deterministic rules.
- **Trust by construction:** verbatim-quote grounding, two-source confirmation, prompt-injection quarantine,
  hash-chained audit log, public sources only.
- One real test run: 3,136 items read → 1 critical alert. 449 + 63 tests, 21 ADRs, 10 versioned iterations.

Full write-up with an interactive walkthrough: [CorridorWatch: 1st Place at the Elia Group AI Hackathon 2026](/blog/corridorwatch-elia-hackathon-2026).
