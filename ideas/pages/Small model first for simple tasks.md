---
type: idea
level: just an idea
kind: personal
topic: Computer and AI tools
description: "Every prompt goes to a smaller, cheaper AI model first. It does the simple tasks itself and passes complex ones to a bigger model."
---

# Small model first, big model for hard tasks

Sayuri's own words: [Dec 29, 2026](https://github.com/sayuriskool-blip/Sayuri-Second-Brain/blob/main/ideas/small-model-first/verbatim-prompts.md) (private)

- Seen in a video online: every prompt goes to a smaller, much cheaper model first. Simple tasks it does itself; complicated ones it passes to the bigger model.
- Sayuri wants to look into whether there is something like that they could use.

## What a first look found (AI, Dec 29, 2026)

- Ready-made add-on for Claude Code: [claude-model-router](https://github.com/shezis/claude-model-router). It picks Haiku, Sonnet or the chat's own model per request, never above the one picked. It sorts by keywords, not by asking a small model. It is new, not from Anthropic, and uses an early-access feature. Not installed or tested; unknown whether it works inside T3 Code.
- Switching models in the middle of a long chat makes the new model reread the chat at full price, which can cancel the saving. Handing small jobs to helper agents avoids this.
- Anthropic doesn't allow outside tools to send requests through a Claude subscription, so prefer an add-on that runs inside Claude Code over a proxy.
