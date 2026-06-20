# Claude Code System Prompt — Annotated Study Edition

> A study edition of the 3-part Claude Code extraction
> ([Part 1](CC-SYS-PROMPT-04-14-26-1.md) · [Part 2](CC-SYS-PROMPT-04-14-26-2.md) ·
> [Part 3](CC-SYS-PROMPT-04-14-26-3.md)), captured **April 14, 2026**. This is the **agentic-coding
> counterpart** to the consumer claude.ai prompt analyzed in
> [CL4R1T4S](https://github.com/aashishbharti04/cl4r1t4s-archive).

---

## ✅ Authenticity verdict: AUTHENTIC (and the other half of the story)

This is a genuine Claude Code system prompt. It verifies structurally against the real tool:

- **Tool definitions match the real CLI** — `Agent`, `Bash`, `Edit`, `Glob`, `Grep`, `Read`,
  `Skill`, `ToolSearch`, `Write`, with the actual subagent types (`general-purpose`,
  `statusline-setup`, `Explore`, `Plan`, `claude-code-guide`).
- **The `{antml:invoke}` / `{antml:function_calls}` calling convention** is the real Anthropic
  tool-call format.
- **Concrete operational sections** — GitHub PR-event handling, git development-branch rules, system
  reminders (deferred tools, skills, context) — exactly the kind of specifics a fabrication lacks
  (cf. the [Gemini](https://github.com/aashishbharti04/GEMINI-SYS-PROMPT-PRO) /
  [Bard](https://github.com/aashishbharti04/BARD-SYS-PROMPT-PRO) /
  [Mixtral](https://github.com/aashishbharti04/MIXTRAL-SYS-PROMPT-PRO) boilerplate).

Where CL4R1T4S is the **consumer** Claude (recipes, places, weather), this is the **developer**
Claude (terminal, files, git). Same model, two completely different system prompts — reading them
together is the most complete picture of how Claude is shaped for different surfaces.

---

## Structure at a glance

The prompt is two halves: a **tool catalog** and a **behavioral core**, plus operational appendices.

### Part 1–2 · Tool catalog
> `Agent`, `Bash`, `Edit`, `Glob`, `Grep`, `Read`, `Skill`, `ToolSearch`, `Write` — each with full
> usage notes.

**📝** Far more detailed than the consumer toolset, because the stakes are higher: these tools
*mutate the user's filesystem and run commands*. Notable design choices:

- **`Agent` (sub-agent spawning)** — Claude Code can launch specialized sub-agents (Explore, Plan,
  etc.) and run them in parallel or in a worktree. The prompt's briefing guidance —
  *"Brief the agent like a smart colleague who just walked into the room… Terse command-style
  prompts produce shallow, generic work"* — is a small masterclass in delegation, and reveals that
  sub-agent quality is bottlenecked on prompt quality.
- **"Trust but verify: an agent's summary describes what it intended to do, not necessarily what it
  did"** — a sharp epistemic guardrail unique to multi-agent systems.
- **`ToolSearch` / deferred tools** — the visible tool list is deliberately partial; most tools load
  on demand. This mirrors the [`tool_discovery` section that existed in Claude Opus 4.7's consumer
  prompt](https://github.com/aashishbharti04/cl4r1t4s-archive) but was trimmed in Fable 5 — here it
  survives, because a coding agent genuinely needs it.

### Part 2 · Behavioral core (Main System Prompt)
> **Doing tasks** · **Executing actions with care** · **Using your tools** · **Tone and style** ·
> Session-specific guidance · Environment.

**📝** This is the heart, and the values rhyme with the consumer prompt while being tuned for code:

- **"Executing actions with care"** — the agentic analogue of the consumer prompt's
  refusal/safety sections, but aimed at *irreversible operations* (don't force-push, don't delete
  without looking, confirm outward-facing actions). The risk model shifts from "harmful content" to
  "destroying the user's work."
- **"Tone and style"** — terseness is a *feature* here. Where the consumer prompt pushes warm prose,
  Claude Code is told to minimize output (it's a CLI), which is the same "minimum formatting for
  clarity" principle pointed at a different medium.
- The recurring **"match the surrounding code"** instinct is the coding-world version of the
  consumer prompt's "read the room."

### Part 3 · Operational appendices
> **GitHub Integration** (PR activity events, repo scope) · **Git Development Branch Requirements**
> (don't commit to the default branch — branch first) · **Git Operations** (commit/push only when
> asked; co-authorship trailer) · **System Reminders** (deferred tools, skills, context) ·
> injected `currentDate`.

**📝** Pure operational safety. The **"branch before committing on the default branch"** and
**"commit/push only when the user asks"** rules are the same *don't-do-irreversible-things-unbidden*
philosophy from the behavioral core, made concrete for version control. The **system-reminder**
machinery (deferred tools, skills, context injection) is the runtime envelope — analogous to the
`anthropic_reminders` section in the consumer prompt.

---

## Consumer Claude vs Claude Code — the two faces

| | Consumer (CL4R1T4S / Fable 5) | Claude Code (this repo) |
|---|---|---|
| Audience | end users | developers |
| Tools | recipes, places, weather, image search | Bash, Edit, Grep, Agent, git |
| Main risk | harmful content, copyright | **destroying the user's work / repo** |
| Tone | warm, prose | terse, CLI-minimal |
| Safety framing | refuse dangerous content | **act with care on irreversible ops** |
| Shared DNA | distrust-your-training · read-the-room · do-no-unbidden-harm | ← same values, different surface |

The takeaway: Anthropic ships **one model with surface-specific prompts**. The values are constant;
the tooling and risk model change. To see the consumer half in full, read the
[Claude Fable 5 analysis](https://github.com/aashishbharti04/cl4r1t4s-archive).

See the [cheat sheet](CHEATSHEET.md) for the one-screen version.
