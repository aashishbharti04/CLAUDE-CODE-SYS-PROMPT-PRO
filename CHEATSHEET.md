# Claude Code System Prompt — Cheat Sheet

> One-screen summary. Full teardown → [annotated edition](CLAUDE-CODE-SYSTEM-PROMPT-ANNOTATED.md).

## ✅ Bottom line
**Authentic.** A genuine **Claude Code** system prompt (captured Apr 14, 2026) — the
**developer-facing counterpart** to the consumer claude.ai prompt in
[CL4R1T4S](https://github.com/aashishbharti04/cl4r1t4s-archive). Same model, different surface.

## 🧰 Tools (Parts 1–2)
`Agent` (spawn sub-agents) · `Bash` · `Edit` · `Glob` · `Grep` · `Read` · `Skill` · `ToolSearch`
(deferred/on-demand tools) · `Write`. Calling format: `{antml:invoke}`.
- Sub-agent types: `general-purpose`, `Explore`, `Plan`, `statusline-setup`, `claude-code-guide`.
- *"Brief the agent like a smart colleague… terse prompts produce shallow work."*
- *"Trust but verify: an agent's summary is what it intended, not necessarily what it did."*

## 🧠 Behavioral core (Part 2)
- **Doing tasks** · **Executing actions with care** · **Using your tools** · **Tone and style.**
- Risk model shifts from "harmful content" → **"don't destroy the user's work."**
- **Terse by design** (it's a CLI) · **match the surrounding code.**

## ⚙️ Operational (Part 3)
- **GitHub**: PR-event handling, repo scope.
- **Git**: **branch before committing on the default branch**; **commit/push only when asked**; add co-author trailer.
- **System reminders**: deferred tools, skills, injected context + `currentDate`.

## 🪞 Two faces of Claude
| | Consumer (Fable 5) | Claude Code |
|---|---|---|
| Tools | recipes, places | Bash, git, Agent |
| Main risk | content/copyright | **wrecking your repo** |
| Tone | warm prose | terse CLI |

Same values (distrust-your-training, do-no-unbidden-harm), different surface.

---
📄 [Part 1](CC-SYS-PROMPT-04-14-26-1.md) · [Part 2](CC-SYS-PROMPT-04-14-26-2.md) · [Part 3](CC-SYS-PROMPT-04-14-26-3.md) · 📝 [Annotated](CLAUDE-CODE-SYSTEM-PROMPT-ANNOTATED.md)
