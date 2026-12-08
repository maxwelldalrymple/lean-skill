# lean: a token-saving skill for Claude Code

Short answers, a smaller setup on every call, and compaction at the right moment.

## Why
Measured on a real session: replies made up **under 1%** of the tokens. The cost is the setup that gets resent on every call: tool lists, server instructions and memory. Short replies help, but cutting that setup helps far more.

## What it does
| Area | Rule |
|---|---|
| Replies | **3 bullet lines max.** That's a ceiling: one word, or no reply at all, is fine. Leads with the answer, no filler. |
| Work | Reads only what's needed, groups commands into fewer calls, no unasked subagents. |
| Connectors | All claude.ai connectors are **off by default**. When a task needs one, it's turned on, then turned off again when the task is done. |
| Local MCP servers | Parked in `~/.claude/mcp-servers-parked.json`. One is restored when a task needs it (it loads in the next session), then parked again. |
| Compaction | At the first safe point (task finished, nothing running, decisions saved) it shows a **Compact now** button that fills `/compact keep: …` into the message box. |

## Install
```bash
git clone https://github.com/maxwelldalrymple/lean-skill ~/.claude/skills/lean
```
Use it with `/lean`. To make it apply to every session, add this to `~/.claude/CLAUDE.md`:
```md
## Lean by default - HARD RULE
- Every session follows the lean skill (~/.claude/skills/lean/SKILL.md).
```

## Limits
- Claude can't run `/compact` itself. The button needs one click plus Enter.
- The connector switch applies to your whole account, not one chat.
- App plugins synced from claude.ai can only be switched off in the app's plugin settings.
- The skill never changes the model.
