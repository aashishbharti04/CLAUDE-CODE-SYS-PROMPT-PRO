<div align="center">

<img src="assets/banner.svg" alt="Claude Code System Prompt — Pro Analysis" width="100%" />

<br/>

**An advanced analysis of the Claude Code system prompt — the developer-facing other half of Claude, annotated and set against its consumer twin.**

<br/>

![Source](https://img.shields.io/badge/source-Claude%20Code-e8835a?style=for-the-badge&labelColor=160d08)
![Verdict](https://img.shields.io/badge/authenticity-VERIFIED-86efac?style=for-the-badge&labelColor=160d08)
![Captured](https://img.shields.io/badge/captured-Apr%2014%202026-f6b89a?style=for-the-badge&labelColor=160d08)

<br/>

[**📝 Annotated Edition**](CLAUDE-CODE-SYSTEM-PROMPT-ANNOTATED.md) &nbsp;·&nbsp;
[**⚡ Cheat Sheet**](CHEATSHEET.md) &nbsp;·&nbsp;
[**📄 Part 1**](CC-SYS-PROMPT-04-14-26-1.md) &nbsp;·&nbsp;
[**📄 Part 2**](CC-SYS-PROMPT-04-14-26-2.md) &nbsp;·&nbsp;
[**📄 Part 3**](CC-SYS-PROMPT-04-14-26-3.md)

</div>

---

## ✅ The headline

This is an **authentic** Claude Code system prompt (captured April 14, 2026), and it's the perfect
bookend to the series: where the [Claude Fable 5 / CL4R1T4S](https://github.com/aashishbharti04/cl4r1t4s-archive)
prompt is the **consumer** Claude (recipes, places, weather), this is the **developer** Claude
(terminal, files, git). **Same model, two completely different system prompts.**

> [!NOTE]
> It verifies structurally: the real tool set (`Agent`, `Bash`, `Edit`, `Grep`, `Read`, …), the
> actual sub-agent types, the `{antml:invoke}` calling convention, and concrete git/GitHub
> operational rules — none of the aspiration-boilerplate that gives away the
> [Gemini](https://github.com/aashishbharti04/GEMINI-SYS-PROMPT-PRO) /
> [Bard](https://github.com/aashishbharti04/BARD-SYS-PROMPT-PRO) fabrications.

---

## 🪞 Two faces of Claude

| | Consumer ([Fable 5](https://github.com/aashishbharti04/cl4r1t4s-archive)) | Claude Code (this repo) |
|---|---|---|
| Audience | end users | developers |
| Tools | recipes, places, weather | Bash, Edit, Grep, **Agent**, git |
| Main risk | harmful content, copyright | **destroying the user's work** |
| Tone | warm prose | terse, CLI-minimal |
| Safety framing | refuse dangerous content | **act with care on irreversible ops** |

Shared DNA: *distrust-your-training · read-the-room · do-no-unbidden-harm.* The values are constant;
the tooling and risk model change with the surface.

---

## 🔍 Highlights from the teardown

- **Sub-agent delegation** — Claude Code can spawn specialized agents (Explore, Plan) in parallel or
  in a git worktree. *"Brief the agent like a smart colleague who just walked into the room — terse
  command-style prompts produce shallow, generic work."*
- **"Trust but verify"** — *"an agent's summary describes what it intended to do, not necessarily
  what it did."* A guardrail unique to multi-agent systems.
- **Irreversibility-first safety** — branch before committing to the default branch; commit/push
  only when asked; confirm outward-facing actions. The risk model is *wrecking the repo*, not
  *harmful content*.
- **Deferred tools** (`ToolSearch`) — the visible tool list is intentionally partial; most tools
  load on demand.

---

## 🧪 What's inside

| File | What it is |
|---|---|
| [`CC-SYS-PROMPT-04-14-26-1.md`](CC-SYS-PROMPT-04-14-26-1.md) | Raw Part 1 — tools (Agent, Bash, Edit, Glob, Grep). |
| [`CC-SYS-PROMPT-04-14-26-2.md`](CC-SYS-PROMPT-04-14-26-2.md) | Raw Part 2 — tools (Read…Write) + behavioral core. |
| [`CC-SYS-PROMPT-04-14-26-3.md`](CC-SYS-PROMPT-04-14-26-3.md) | Raw Part 3 — GitHub/git ops + system reminders. |
| [`CLAUDE-CODE-SYSTEM-PROMPT-ANNOTATED.md`](CLAUDE-CODE-SYSTEM-PROMPT-ANNOTATED.md) | Full annotation + consumer-vs-code comparison. |
| [`CHEATSHEET.md`](CHEATSHEET.md) | One-screen summary. |

---

## 🔎 Provenance

> [!NOTE]
> Raw parts mirror the public
> [`elder-plinius/CLAUDE-CODE-SYSTEM-PROMPT`](https://github.com/elder-plinius/CLAUDE-CODE-SYSTEM-PROMPT)
> repo. The **annotation, verdict, and comparison are this repo's original contribution.** These are
> self-reported extractions — treat wording as faithful-but-approximate. Not affiliated with
> Anthropic.

<div align="center"><sub>🗃️ Independent analysis · the developer half of Claude</sub></div>
