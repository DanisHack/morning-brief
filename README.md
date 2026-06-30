# morning-brief

A Claude Code skill that assembles a daily brief from your Google Calendar and Gmail. One run, one brief, read-only.

It reads your calendar and recent mail, then outputs a short brief in a chief-of-staff voice: what needs a decision, what's slipping, what's on the schedule, and any loose ends.

## What you need

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) (CLI or IDE extension)
- Google Calendar connected as an MCP connector in Claude settings
- Gmail connected as an MCP connector in Claude settings (optional — the skill degrades gracefully without it)

## Install

1. Clone this repo (or download `SKILL.md`):

```bash
git clone https://github.com/DanisHack/morning-brief.git
```

2. Add the skill to your Claude Code project. From your project root:

```bash
mkdir -p .claude/skills
cp morning-brief/SKILL.md .claude/skills/morning-brief.md
```

Or, if you want it available globally (all projects), place it in your home directory:

```bash
mkdir -p ~/.claude/skills
cp morning-brief/SKILL.md ~/.claude/skills/morning-brief.md
```

3. Connect Google Calendar and Gmail in Claude settings:
   - Open Claude Code settings
   - Go to MCP connectors
   - Connect **Google Calendar** (required)
   - Connect **Gmail** (recommended, but optional)

## Run

In Claude Code, say any of:

```
morning brief
brief me
what's my day
daily brief
```

The skill fetches today's events and recent mail, then prints a brief. It reads only — never modifies your calendar or mail.

### If a connector is missing

- **No Google Calendar**: The skill prints a one-line instruction to connect it, then stops. Calendar is required.
- **No Gmail**: The skill runs with calendar only and notes at the end that mail was not read.

## What the brief looks like

The brief leads with what needs your attention, not a greeting. It reads like a chief of staff who knows your time is limited.

<!-- PLACEHOLDER: Replace the example below with a real brief from your own calendar/inbox.
     Run the skill once, copy the output, and paste it here. -->

```
One decision pending. Four meetings. Two threads need replies.

DECISIONS NEEDED

- Vendor selection for auth provider — Jamie's proposal expires Friday.
  Reply to the thread or raise it in the 10:00 architecture review.

SLIPPING

- SOW sent to Acme legal last Wednesday. No reply in 4 days. Follow up.

TODAY'S SCHEDULE

09:00-09:30 — Standup — eng team
10:00-11:00 — Architecture review — you + Jamie + Priya
13:00-13:30 — 1:1 with Priya
16:00-16:30 — Investor check-in — you + Board partner

LOOSE ENDS

- Thread from CFO re: Q3 forecast assumptions — 2 days old, unread.
- Support escalation from enterprise prospect — forwarded to you yesterday.

FYI

- AWS billing alert arrived. Monthly spend within budget. No action needed.
```

The brief ends when the information ends. No sign-off, no summary.

## Customize

The brief format and voice are defined in `SKILL.md`. You can edit:

- **Section order**: Move sections around in the Structure block.
- **Section names**: Rename them to match how you think about your day.
- **Additional sections**: Add new ones (e.g., BLOCKED, WAITING ON OTHERS).
- **Opening line style**: Change the examples in the "Opening line" section.

The voice rules (no emoji, no hype, direct) are there to keep the brief scannable. Change them if you want, but the brief works best when it's plain.

Look for the `PLACEHOLDER` comment in `SKILL.md` — that's where your custom format goes.
