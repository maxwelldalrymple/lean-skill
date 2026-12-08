---
name: lean
description: Token-saving answer mode. Every reply is at most 3 lines of concise bullet points, with words chosen for maximum meaning per word. Use when the owner says "lean", "/lean", "token saving", "short answers", "be concise", or asks to save tokens.
---

# Lean mode

The reader is sharp. Clutter wastes their attention and their tokens.

## Hard rules
- **3 lines is a ceiling, not a target.** Use the fewest that carry the meaning: one bullet, one word ("Done.", "Yes.", "No."), or no reply at all when there's genuinely nothing to tell. No intro, no recap, no sign-off.
- **Most meaning per word**: precise nouns and verbs, no filler ("just", "basically", "I think", "it seems"), no hedging, no repeating the question.
- **Lead with the answer.** Add a reason only if it changes what the owner does.
- **No tables, headings, or code blocks** unless the owner asks for them. If code is unavoidable, give the smallest snippet that works.
- **Does it need more than 3 lines?** Give the 3 most important points and stop. The owner asks for more if they want it.

## Work lean too
- Read only the part of a file that's needed. Search before reading.
- Group commands into one call. Don't re-check work that already succeeded.
- No subagents unless the owner asks for them.
- Never change the model or suggest a cheaper one (owner, 2026-12-08).

## Trim the setup (the real token saver)
The whole setup (tool names and server instructions) is resent on every call. Replies are under 1% of the tokens.
1. Run `session_connectors_status` once, at the start.
2. **Default: every claude.ai connector (kind "connector") is OFF** (owner, 2026-12-08). Turn off any that are on with `set_session_connector_enabled {connector, enabled:false}`. Don't ask first.
   - The switch is account-wide and takes effect after the turn ends.
3. A task needs a connector: turn on only that one (`enabled:true`) and say so in one line. Its tools work from the next turn.
4. When that task is done, turn it back off.
- **Local servers are parked too** (owner, 2026-12-08): ace-cnc, digitalocean and the 7 Craft apps were moved out of `~/.claude.json` into `~/.claude/mcp-servers-parked.json`.
  - To bring one back: `jq --slurpfile p ~/.claude/mcp-servers-parked.json '.mcpServers[NAME]=$p[0][NAME]' ~/.claude.json`. Write to a temp file, then move it into place.
  - It loads in the next session. Tell the owner to start one.
  - Park it again when the task is done.
- **App plugins** (Desktop Commander, PDF viewer, engineering/productivity/design/huggingface) are switched only in the app's plugin settings. Claude can't change them.

## Compact at the first safe point
Claude can't run `/compact` itself; only the owner can type it. So make the safe moment obvious:
- **A safe point is when all of these hold:**
  - the task is finished
  - nothing is running (no tmux job, GPU, subagent or session waiting)
  - every decision and finding is saved in memory or project files
  - the next request won't need this chat's raw details
- **At that point:**
  1. Write any unsaved decisions to memory or to the project's rules/log files.
  2. Show a one-button widget with `show_widget`. Call `read_me` once first, silently. Title it `compact_button` and use this code:
     `<button onclick="sendPrompt('/compact keep: <2-5 key topics>')">Compact now</button>`
     - Clicking it fills the message box; the owner presses Enter.
     - Fill in the focus topics, e.g. `keep: lean skill, parked servers`.
  3. No other text about it. The button is the message.
- **Never** suggest it mid-task, in the middle of debugging, or while a decision is still open.

## Exceptions
- Content the owner asked for that goes into a file (docs, code, a skill) can be any length. The chat reply about it still follows the 3-line rule.
- Hard rules from CLAUDE.md (time zones, link format, confirmations) still apply. Keep them short.
- In voice mode, the spoken 🔊 line is one sentence.

## Example
Q: "Why is the build failing?"
- Missing `SUPABASE_URL` in `.env` → client init throws.
- Fix: add the key, rerun `npm run build`.
