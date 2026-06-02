# Superpowers Brainstorming Skill — Perplexity Installation

Perplexity is a conversational AI assistant — it does not have access to a local
filesystem or shell. Because of this, the full Superpowers skill system cannot
run natively inside Perplexity the way it does in Claude Code or Gemini CLI.

This directory provides a **manual prompt-based adaptation** of the
`brainstorming` skill so you can still benefit from the Superpowers methodology
when using Perplexity.

## How to use

1. Open a new Perplexity conversation.
2. Copy the contents of `prompt.md` in this folder.
3. Paste it as your **first message** to Perplexity.
4. Continue the conversation — Perplexity will follow the brainstorming
   checklist, ask questions one at a time, propose 2-3 approaches, and
   present a design for your approval.
5. At the end, copy the generated design doc and save it manually to
   `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md` in your project.

## Limitations compared to native agents

| Feature | Native agents (Claude Code, Gemini CLI) | Perplexity (manual) |
|---|---|---|
| Reads your project files | ✅ | ❌ — paste relevant code snippets manually |
| Saves design doc to disk | ✅ | ❌ — copy-paste manually |
| Invokes writing-plans skill | ✅ | ❌ — follow up in a new conversation |
| Visual Companion (browser) | ✅ | ❌ — not supported |
| One-question-at-a-time flow | ✅ | ✅ |
| 2-3 approach proposals | ✅ | ✅ |
| Design doc content | ✅ | ✅ |

## Updating

This prompt is maintained alongside the main `skills/brainstorming/SKILL.md`.
When that file changes, `prompt.md` here should be updated to match.
