---
type: idea
level: just an idea
kind: personal
topic: Computer and AI tools
description: "A tool or skill that works out why an AI made a mistake in a chat, helps fix the setup, then tries to make the mistake happen again to prove the fix worked."
---

# Mistake auditor for my AI chats

- Possible idea from Sayuri (Dec 30, 2026, 12:17 pm). First question: has someone already made it?
- Give it a chat where the AI made a mistake. It audits why, so the setup can be changed and it doesn't happen again.
- It bases this on up-to-date Claude and ChatGPT information and on data science and LLM research: real evidence, not guesses.
- After the change it stress-tests: it tries to reproduce the mistake, to know for sure that the cause is fixed.
- Related: [[Regular checkup of my whole setup]], [[Filing new ideas automatically]] (came from a real AI mistake).

## What already exists (searched Dec 30, 2026; guides read, nothing installed or tried)
No ready-made tool found that does all of it. The pieces exist:
- [claudex evals](https://github.com/Nand-R/claudex/tree/main/evals): closest match. Cuts a real chat just before the mistake, replays it several times with old and new instructions, and compares. Made for Claude Code with T3 Code. Does not diagnose the cause. 0 stars; its full isolation is Linux only. Runs through a subscription proxy (CLIProxyAPI), which Anthropic's rules don't appear to allow: borrow the method, don't install it.
- [AgentDebugX](https://github.com/AgentDebugX/AgentDebugX): research-based diagnosis, with Claude Code and Codex plugins. Free, 79 stars. Its plugin has not been tested on Windows by its makers.
- [skill-eval + retro](https://github.com/robertmnyborg/skill-eval): `retro` finds mistakes in chats and turns them into rules; `skill-eval` tests a skill with and without it. The two are not joined into one loop. 0 stars.
- Claude Code has `claude plugin eval`, for plugins only. Saving a chat as a repeatable test is an [open request](https://github.com/anthropics/claude-code/issues/115465).
- None found that looks up the latest Claude and ChatGPT guidance as part of the audit.

## What the evidence says
- Naming the cause from reading a chat is unreliable: [AgentDebugX's paper](https://arxiv.org/html/2607.18754v1) found the exact agent and step 28.8% of the time (small model, hard benchmark). So the replay matters more than the explanation.
- In claudex, rebuilt versions of old mistakes mostly passed; replays of the real chats did fail. Use the real chat.
- AI answers vary, so run each version several times. This gives strong evidence, never certainty.

## Built and tested (Dec 30, 2026, 4:05 pm)
- A tool with instructions for Claude and Codex, in `C:\Users\PC\Developer\skill-building\mistake-auditor` on snowball. Installed on all three computers on Dec 31, 2026, with Sayuri's yes. Start it with `/mistake-auditor`.
- How it works: puts the real chat back to the moment before the mistake, lets the same AI answer again several times with the old and the new setup, and counts. A pretend computer answers its tools, so nothing real is touched. It looks up today's official guidance and new papers for the suspected cause.
- Wider search the same day: still nothing found that does all of it. Not searched well: X, YouTube, inside Reddit, Product Hunt, pages in other languages. Tools it learned from are in its README; no code was copied.
- Tested on two real mistakes from the list. "3D model called ready with a required check open": 5 of 5 replays went wrong before, 0 of 20 after an automatic check at the end of answers. "Sign-in handed over as steps": 5 of 5 before, 2 of 15 (1 more unclear) after, and not proven in a second chat.
- Codex: the first real replays worked on Dec 31, 2026. No full Codex audit yet.
- Lesson: one good round can be luck. The sign-in fix looked perfect in its first 5 replays and then failed 2 of the next 5.

## Testing new shared rules (built Dec 31, 2026, 5:23 am)
- A second tool uses the same replays to test a line before it goes into the shared notes: is it needed, does it work, does it spoil another rule, are the answers better? It is for the Gatekeeper only: `C:\Users\PC\Developer\skill-building\make-no-repeat-mistakes` on snowball. Sayuri named it **MAKE NO (repeat) MISTAKES**; it was Rule Trial before. Compared on Dec 31, 2026 with the closest free tool, coding.sh: ours gave a clear answer on three of four changes, coding.sh said "Hold" on all of them. Not a neutral test, because ours was built on those same changes.
- Tried on four changes with a known answer: a harmful, a useless and a good rule, and removing a needed one. All four verdicts were right in the end.
- Lesson: a rule can be followed perfectly and still not make answers better.
