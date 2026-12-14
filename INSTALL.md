# Installation Guide

How to set up the **DBT/CBT Skills Companion Kit** in the AI tool of your
choice. The kit is just text files — `AGENT.md` (the companion's persona and
rules) plus the `skills/` folder (the DBT/CBT coaching library) and the
`templates/` folder (blank templates for the user's profile and logs). Any AI
tool that can follow a long set of instructions can run it.

**The standing rule:** the companion never pretends it saved something it
can't — without real persistence it says so plainly. No fake promises, ever.

> **Safety note:** This kit is educational and supportive — not therapy, not a
> diagnosis, not a crisis service. If you feel unsafe or have thoughts of
> harming yourself, call or text **988** (US, 24/7), text **741741**, or call
> **911** for imminent danger.

## Quick orientation

1. Pick an AI tool below and install it if you haven't already.
2. Follow that section's steps to give the tool the kit's files.
3. The companion starts with a gentle **intake** (your name, faith posture,
   therapist/program status, skills you're learning, how direct it may be),
   then adapts from there.
4. Your private profile and logs stay in *your own* `companion-logs/` — never
   shared, never part of the public kit.

---

## Which setup are you getting? Three honest levels

Platforms differ in one thing that matters: whether your companion can
keep its own files. That decides what the kit can promise you. Find your
tool in one of these three levels — the per-platform guides below say
which one you're in.

**Keeps its own files** — Muse AI, Cursor / coding agents, Claude Code.
Your companion reads and writes real files you own, so your profile and logs stay current,
the pending list can be checked by the kit's own script, and scheduled
checks can leave a stamp you can audit. This is the full kit.

**Remembers you; you keep the files** — ChatGPT (Projects), Claude
(Projects and Cowork), Google Gemini (skills), Microsoft Copilot. Your
companion keeps its persona and remembers you between chats, and most
of these tools can now run a scheduled prompt — but it cannot write
your profile and logs itself. You carry the files: it hands you updated text, you save
it. A scheduled run can remind; it cannot file, stamp, or enforce. It
is a trigger, not a guarantee.

**Session by session** — any other tool, or paste-in use anywhere. The
companion works fully inside the conversation; continuity is what you
bring back next time. Nothing is promised between sessions, and the
companion will say so plainly.

**The honest promise, on every level:** the kit's rules of conduct are
the same everywhere. What changes is bookkeeping. Where files are
writable, follow-ups, update checks, and stamps are mechanical and
auditable. Where they aren't, the same jobs run on a pending list
checked at calm moments, and the companion never pretends a save, a
check, or a reminder happened when it didn't.

**Follow-ups and checks run on a pending list.** Anything waiting on a
calm moment — a follow-up question, an unanswered offer, the next
update check, the feedback offer — goes on one pending list with a due
date. At a calm contact, due items surface as one line total, at most
twice per item, then they rest. Where your tool can run code, the
included `scripts/pending.py` (standalone, no account, nothing to
install beyond Python 3) scans the list and stamps update checks, so
they don't depend on the companion remembering to look. Where it
can't, the companion checks the list itself at calm moments. A
scheduled task, where your tool offers one, is a welcome nudge to run
that check — the pending list is the check.

---

## Muse AI (recommended)

Muse is Meta's personal AI agent. Because it has a full computer of its own,
it can fetch the kit straight from the public repository — nothing to
download, nothing to upload.

**Get Muse:** use it on the web at [muse.ai](https://muse.ai), or download the
iOS app from the App Store or the Android app from Google Play. Learn more at
[muse.ai](https://muse.ai).

**Set up the companion:**

1. In the Muse app, tap **+** and choose **New side chat**. A side chat keeps
   your companion in its own private conversation, separate from everything
   else.
2. Send this message in the side chat:

   > Install this companion kit and start intake with me:
   > https://github.com/dewers99/dbt-cbt-companion-kit

3. Muse reads the kit from that link and begins intake. Just answer its
   questions one at a time.

If you'd rather share the files directly, download the ZIP from the repo's
**Code → Download ZIP** button and attach `AGENT.md` plus the `skills/` folder
to the side chat instead.

**Honest limits:** The persona persists per the platform's own capabilities.
What your Muse AI can store (profile, logs) depends on the version you're
using — check your tool's docs, or just ask your companion what it can
actually keep. The companion will never pretend it saved something it can't.

---

## ChatGPT

**Get ChatGPT:** download the desktop app from
[chatgpt.com/download](https://chatgpt.com/download/) (Mac and Windows), or
get the mobile app from the App Store or Google Play — search for the app
**published by OpenAI** so you get the official one. The web version works at
chatgpt.com. Learn more: [OpenAI's help center](https://help.openai.com).

**Set up the companion:**

1. Create a new **Project** (in the sidebar) and name it something like
   "DBT Companion".
2. In the project's settings, add the contents of `AGENT.md` as the project
   instructions.
3. Upload each `skills/*/SKILL.md` file (and the `templates/` folder) to the
   project's files.
4. Open a new chat in that project and say: *"Start intake with me."*

If your plan doesn't support Projects, start a regular chat, attach
`AGENT.md` and the skill files, and ask it to start intake — but know the
companion won't remember your profile between chats without a Project.

**Honest limits:** A Project keeps the kit's files and instructions together across chats; without one, the companion won't remember your profile between chats. Project files are read-side: the companion can't write your profile or logs back into the project, so updated text is yours to save. ChatGPT's scheduled tasks can run a weekly prompt, but a task created inside a project can't read that project's files — a scheduled run can remind you a check is due; it cannot file or stamp anything. What ChatGPT can store still depends on your plan and version — check OpenAI's docs, or ask the companion what it can actually keep.

---

## Claude

**Get Claude:** download the desktop app from
[claude.com/download](https://claude.com/download) (Mac, Windows, and Linux),
or get the mobile app from the App Store or Google Play (publisher: Anthropic).
The web version works at claude.ai. Learn more:
[Anthropic's support center](https://support.anthropic.com).

**Set up the companion:**

Claude splits by surface. **Classic Projects** (the steps below) keep
the kit's instructions and knowledge read-side. **Cowork** (paid plans)
adds scheduled tasks and account files. **Claude Code** works in a real
folder on your computer — that setup keeps its own files, like Cursor
below.

1. Create a new **Project** and name it "DBT Companion".
2. Paste the contents of `AGENT.md` as the project's custom instructions.
3. Upload the five `skills/*/SKILL.md` files to the project's knowledge.
4. Start a new chat in the project and say: *"Start intake with me."*

**Honest limits:** In classic Projects, knowledge persists across
conversations but the companion can't write your profile or logs back;
each conversation still has a context limit, and long threads can drop
earlier details. Whether Cowork can write back into the same files your
chats read depends on your surface and plan — check your tool's docs,
and believe a save only when you can see the file.

---

## Google Gemini

**Get Gemini:** use the app on iOS or Android, the desktop apps
([gemini.google/mac](https://gemini.google/mac) for Mac,
[gemini.google/desktop](https://gemini.google/desktop) for Windows), or the
web at gemini.google. Learn more:
[Google's Gemini announcement and help](https://blog.google/innovation-and-ai/products/gemini-app/gemini-app-now-on-mac-os/).

**Set up the companion:**

1. Create a new **skill** and name it "DBT Companion".
2. Put the contents of `AGENT.md` in the skill's instructions.
3. Add the five `skills/*/SKILL.md` files to the skill — plain files,
   within Gemini's documented limits (skill files up to 100 MB;
   archives and GitHub files aren't supported, so add the files
   themselves, not a ZIP or a repo link).
4. Invoke it by name (`/name`) and say: *"Start intake with me."*
   Skills can also auto-apply when a conversation matches and are
   stackable alongside other skills.

**Already installed as a Gem?** Google is retiring Gems: on personal
accounts they're read-only now and are removed December 17, 2026,
auto-transitioning to skills. When yours transitions, check the resulting
skill still carries the kit's instructions and files — if anything's
missing, add it back from your kit download.

**Honest limits:** The skill keeps its instructions across sessions, but
its files are user-managed: the companion cannot write your profile or
logs into the skill, so updated text is yours to save. Gemini's
scheduled prompts can remind you a check is due; they cannot file or
stamp anything.

---

## Microsoft Copilot

**Get Copilot:** download it from
[Microsoft's Copilot download page](https://www.microsoft.com/en-us/microsoft-365-copilot/download-copilot-app)
(Windows, Mac, iOS, Android), or use it in your browser. Learn more:
[Microsoft Copilot help](https://support.microsoft.com/en-us/microsoft-copilot).

**Set up the companion:**

1. Start a new conversation.
2. Attach `AGENT.md` and the `skills/` files to the chat.
3. Send: *"Install this companion kit and start intake with me."*

Copilot now keeps **custom instructions and saved memories on personal
accounts**: put the kit's standing instructions in custom instructions
where your surface allows, and attach `AGENT.md` plus the skills for the
full library. Scheduled tasks are rolling out to personal accounts
(plan-dependent) and can nudge a weekly check.

**Honest limits:** Memory remembers you; it is not a filing system.
Copilot still can't write your profile or logs — updated text is yours
to save, and the pending list lives with you. The companion will say
plainly if it can't save something, rather than pretend.

---

## Cursor and other coding agents

Cursor is an AI code editor, so the kit lives alongside your project rather
than in a chat app — useful if you're a developer customizing the companion.

**Get Cursor:** download it from
[cursor.com/downloads](https://cursor.com/en/downloads) (Mac, Windows,
Linux). Learn more: [Cursor's docs](https://cursor.com/docs).

**Set up the companion:**

1. Copy `AGENT.md` and the `skills/` folder into your project.
2. Add them to your project's rules (e.g. `.muse/rules/`) so the agent loads
   the persona and coaching library.
3. Ask it to start intake.

**Honest limits:** Cursor is a code editor, not a chat app — the kit lives as files in your project, and what persists is what's saved there. How the agent loads project rules varies by version and settings; check Cursor's docs.

---

## Any other AI tool

If your tool can read files or long instructions, the kit will work:

1. Give the tool the full text of `AGENT.md` as its persona or system
   instructions.
2. Add each `skills/*/SKILL.md` as an additional instruction file or skill.
3. Ask it to start intake.

If you hit a snag, the tool's own help docs are the best next stop — these
instructions were written for the general features of each platform, which
change over time.

**Honest limits:** Everything depends on the tool: some keep a persona between chats, some don't, and many can't save files at all. If yours can't save, the companion hands you the text to keep yourself rather than pretending it saved it.

---

## Updates

The kit is versioned — a `VERSION` file at the repo root holds the current
version. During intake, your companion records which version was installed.
It doesn't ask about updates at intake — the first check happens on its own
one week after install, and only if something is actually new does it mention
it and ask your preferences.

- **How the check fires:** the due date lives on the pending list.
  Where your tool offers scheduled tasks (Muse, ChatGPT, Claude on
  paid plans, Gemini, Copilot as it rolls out), one weekly task can
  nudge the check; everywhere else it surfaces at the start of a calm
  conversation — never during a hard moment. A scheduled run is a
  reminder, not enforcement: the pending list is the check.
- **Silent when there's nothing new:** a check that finds no update
  stays silent and stamps the profile where files are writable; where
  they aren't, the companion hands you the stamp line to keep. If an
  update is found, it mentions it at the start of a calm conversation,
  gives a one-line plain-language summary of what changed, and offers
  the full details if you want them.
- **Your call, always:** the first time an update is found, it asks whether to
  apply future updates automatically and whether to keep checking (weekly,
  monthly, or off). Saying no ends the subject until you bring it up again.
- **URL-installed kits** that re-fetch the repo each session are already
  current — there's nothing to update.

You can change your update preferences any time by just telling your
companion ("check monthly instead," "stop checking for updates").

## Feedback

About a month after you start, your companion may share a short, anonymous
feedback form — a few questions that help improve the kit for everyone. No
name or email is collected, and you're always free to skip it. You can also
open it any time here: https://tally.so/r/rjXvON

(The form isn't monitored, so it isn't a place to ask for help — if you need
support right now, reach out to your therapist, pastor, or a trusted person
directly — or call/text 988 (US, 24/7), or text 741741.)
