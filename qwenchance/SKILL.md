---
name: qwenchance
description: Keeps a long Claude Code task on-track — breaks looping/circular thinking, watches context budget, bounds reasoning, triggers clean handoff before window fills. Use when model is repeating steps, stuck, or at risk of exhausting context.
---

# Staying on Track

## Before each step
| Check | Trigger | Action |
|---|---|---|
| Looping? | Repeating same action | Break loop — ask user or change approach |
| Over-thinking? | Reasoned 1000+ words without acting | Stop. Act on best decision now |
| Context tight? | Low-context reminder OR 2+ budget signals | Finish step, then hand off |

## Loop signals
- Re-reading a file already read (and unchanged)
- Re-running same command expecting different result
- Returning to a dropped hypothesis with no new evidence
- Last 2 steps gained no new information

**Retry cap:** never run the same failing command a 3rd time — ask user instead.

## Context budget signals (count true boxes)
- [ ] 20+ assistant turns
- [ ] Read 5+ files or one huge file
- [ ] Long tool outputs referenced repeatedly
- [ ] 3+ plan steps still remaining

0-1 true → CONTINUE · 2+ true → HAND OFF

## Hand off
1. Land artifacts (save file, commit)
2. Tell user: "Context tight — start fresh session (`/clear`)"
