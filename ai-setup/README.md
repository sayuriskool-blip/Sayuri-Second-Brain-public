# AI setup

The rules and skills Sayuri's AI agents use. Tap a line to open it.

These are copies made by a script. Don't edit them here: changes go through the Gatekeeper chat, in the private `ai-setup` project. Notes about how each computer is reached are left out on purpose.

## Shared rules

<details>
<summary><b>Shared rules</b></summary>
<p>How every agent should reply, what to do with ideas and brain dumps, and which computers there are. Every agent reads these in every chat, on every computer.</p>
<p><a href="shared.md">Read the full text</a></p>
</details>

## Skills

A skill is a set of instructions an agent opens only when a task needs it.

<details>
<summary><b>ketchup</b></summary>
<p>From pstack. Type /ketchup to be caught up on a chat: what changed since your last message, and what waits for you.</p>
<p><a href="skills/ketchup.md">Read the full text</a></p>
</details>

<details>
<summary><b>match-computers</b></summary>
<p>Checks that all three computers have the same AI setup, says what is different and whether it matters, and fixes it only after a yes. Used when asked if the computers match, or after installing something on all of them.</p>
<p><a href="skills/match-computers.md">Read the full text</a></p>
</details>

<details>
<summary><b>mistake-auditor</b></summary>
<p>Type /mistake-auditor when an AI got something wrong in a chat. It replays that moment several times to find the cause and test a fix. Asks first, because the replays use up plan limits.</p>
<p><a href="skills/mistake-auditor.md">Read the full text</a></p>
</details>

<details>
<summary><b>move-chat</b></summary>
<p>Moves a T3 Code chat into another project. Used when Sayuri says things like "this is for random" or "this chat is a one-off".</p>
<p><a href="skills/move-chat.md">Read the full text</a></p>
</details>

<details>
<summary><b>reframe</b></summary>
<p>From pstack. Type /reframe to learn the expert words for what you are building, and get your description rewritten with them.</p>
<p><a href="skills/reframe.md">Read the full text</a></p>
</details>

<details>
<summary><b>sharpen</b></summary>
<p>From pstack. Type /sharpen with a task to get a deeper version of it, not a bigger one.</p>
<p><a href="skills/sharpen.md">Read the full text</a></p>
</details>

<details>
<summary><b>unslop</b></summary>
<p>From pstack. Type /unslop to take out wording that sounds like AI.</p>
<p><a href="skills/unslop.md">Read the full text</a></p>
</details>

<details>
<summary><b>bob</b></summary>
<p>Made by someone else. Makes 3D models and pictures of them from a short script, for example for 3D printing.</p>
</details>
