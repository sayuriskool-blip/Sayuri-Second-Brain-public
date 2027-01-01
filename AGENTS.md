# Instructions for AI agents

This repo is Sayuri's second brain. The repo is private and text-only, but **most of it is copied to a public repo by itself**, [Sayuri-Second-Brain-public](https://github.com/sayuriskool-blip/Sayuri-Second-Brain-public). Every AI agent that works here can read all of it, so add very personal things only when Sayuri asks.

## What becomes public
- Copied: `README.md`, `AGENTS.md`, `CLAUDE.md`, `.claude/skills/`, `ideas/`, `to-do/`, `shipped/`, `learning/`, `winter-break-2026/`, `video-creation/`, `ai-setup/` and most of `computers/`.
- Not copied: files with "verbatim" in the name (the copy only links to them), `inbox.md`, `sayuri-context-for-agent/` and any new folder.
- To hide an idea, put `private: true` in the details at the top of its page, in the same commit that adds it. That also hides its folder and its place in the lists. What was public once can still be found on GitHub.
- No email addresses, phone numbers or other people's private details in copied files: an address or number stops the whole copy.

## Reading
Start from `README.md`. Open only the folder the task needs; each has its own `README.md`, with any rules for that folder.

## Saving
- `git pull` before you write. Commit and push as soon as you're done: Obsidian does this by itself too, but only while it is open. If git refuses, something else is probably saving: wait a moment, pull and try again. Never force.
- Uncommitted changes you didn't make are probably Sayuri's: never discard them.
- If a merge conflict is open, solve it first. Keep the text from both sides, and ask Sayuri if you can't tell which is right.

## Ideas and to-dos
- Anything to build or do gets its own page in `ideas/pages/`. Search first, for example the `description:` lines in that folder; if it is there already, add to that page. Something to learn goes in `learning/to-learn.md`.
- Copy the format of an existing page. The file name is the title, without `\ / : * ? " < > |` (Windows can't sync those). The details at the top are `type: idea`, `level`, `kind` (business, open source or personal), `topic` (if one fits; you may make a new one), `number` (business only: the highest plus one) and `description` (one to three plain sentences, inside double quotes). When needed: `order`, `note` (a deadline: "By Dec 31, 2026") and `completed` (2026-12-26 3:24 am).
- Levels, lowest first: just an idea; look into it; decided, for later; next; doing now; completed. Also: stupid. New ideas start at "just an idea" unless Sayuri says otherwise. Only Sayuri changes a level.
- The to-do list (`to-do/README.md`) is every page at "next" or "doing now". `order` is the place within that level.
- A business or open source idea also gets a folder, like `ideas/38-ai-debate-visualizer/`, linked from the page. Its `verbatim-prompts.md` holds Sayuri's own words, in date order. Never reword them or mix in AI text; AI notes go in `claude-notes.md` next to it. A personal idea or to-do needs only its page, with the details Sayuri gave as short points.
- If a page gets a `Plan it ↗` link, its prompt asks to search for existing tools before suggesting anything be built.
- When Sayuri says an idea is completed, the chat that did the work sets the level and the `completed` date and adds a short record to the page: what was built, the biggest lesson, links to all related chats, and finished work (repo, screenshot, video) if there is any. Pack in information and make it sound impressive. True facts only, nothing private. If it is a tool Sayuri has publicly open sourced, also add its repository link to `shipped/README.md`.
- Never edit by hand what a script makes: `ai-setup/`, and the lists in `ideas/README.md`, `to-do/README.md` and `learning/learned.md` (Completed). Change the page instead. On snowball, then run `python C:\Users\PC\Developer\memory\scripts\check-second-brain.py --sync` and fix what it reports. On another computer, just change the page; the lists catch up later.
- Before editing `ideas/Ideas.base` (Sayuri's list and board in Obsidian), read `.claude/skills/obsidian-bases/SKILL.md`.
- What Sayuri likes or dislikes about kinds of work goes in the private repo `temp-priv`, with only a title here. Read `sayuri-context-for-agent/README.md` first.

## Dates
A new date gets a time, in Sayuri's local time: "Dec 26, 2026, 3:24 am" (always three letters for the month). Take it from the message or the clock of one of Sayuri's computers, not from a cloud computer. If you can't tell the time, write only the date; never guess. Deadlines get a time only if one is known. Leave older dates as they are.

## Never store here
Passwords, API keys, tokens, ID numbers or account numbers. Everything in this repo may be sent to whichever AI reads it.

## Code
No code in this repo. An idea that becomes real code gets its own repo; link to it from the idea's page.
