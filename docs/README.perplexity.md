# Superpowers on Perplexity

Perplexity is a web-based conversational AI assistant. Unlike coding agents
(Claude Code, Gemini CLI, Codex CLI), Perplexity does not have access to your
local filesystem or shell — so Superpowers skills cannot run natively.

This guide explains how to use the **brainstorming** skill manually with
Perplexity.

## What you get

The `brainstorming` skill adapted for Perplexity gives you the same
structured design process:

- One clarifying question at a time
- 2-3 approach proposals with trade-offs and a recommendation
- Design presented in sections for incremental approval
- Complete Markdown design doc you can save to your project

What you don't get (without a local coding agent):

- Automatic project file exploration
- Auto-saving design docs to disk
- Transition to writing-plans / implementation
- Visual Companion browser mockups

## Installation

There is nothing to install. Perplexity runs in your browser.

1. Open [Perplexity](https://www.perplexity.ai) and start a new conversation.
2. Copy the prompt from [`.perplexity-plugin/prompt.md`](../.perplexity-plugin/prompt.md).
3. Paste it as your first message.
4. Describe what you want to build and follow the guided conversation.

## Saving your design doc

At the end of the brainstorming session, Perplexity will output a complete
Markdown design document. Copy it and save it to:

```
docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md
```

Then commit it to your project:

```bash
git add docs/superpowers/specs/
git commit -m "docs: add design spec for <topic>"
```

## Next steps

Once you have an approved design doc, continue with a coding agent
(Claude Code, Gemini CLI, etc.) and use the `writing-plans` skill to
create an implementation plan from the spec.
