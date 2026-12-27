# project-starter

A skill for Claude Code that sets up a way of working in a new project. You type `/project-starter:start-project`, answer eight short questions, look at the plan, and get a small set of files that keep Claude on track from one session to the next.

It is for projects that outlive one conversation: where notes go out of date, a rule gets forgotten, or a new session starts from nothing.

## Install

```
claude plugin install project-starter --marketplace MattJCoady/project-starter
```

In the desktop app: **+** next to the message box, **Plugins**, **Add marketplace**, then `MattJCoady/project-starter`.

## What you get

It picks the smallest size that fits, and it writes nothing before you say yes.

| Size | When | What it sets up |
|---|---|---|
| **Small** | a week or two, or a hobby on weekends | a short `CLAUDE.md`, a log, and permission settings for your limits |
| **Long** | longer, one session after another | also a status page, two skills (check a result, hand over to a fresh session) and two lean agents |
| **Team** | several sessions at the same time | also a manager session that plans and checks, and written briefs for the others |

Already have a setup? `/project-starter:start-project review` looks for notes that are no longer true, rules that are only words, and things you can throw away.

## The ideas behind it

They come from running one project with many sessions side by side, and from what went wrong there.

- **One fact, one place.** Two pages that say the same thing will disagree one day, and somebody will follow the wrong one.
- **A sentence is only a reminder.** Your limits go into the permission settings where that is possible, and you are told which ones are locked, which are asked each time, and which are only written down.
- **Know the prize first.** Much effort goes into things that could never have brought much. Ask before, not after.
- **Decide beforehand what counts as success.** Afterwards everything looks like one.
- **Check before you believe.** One key number, repeated another way, finds more than a long discussion.
- **Write down what did not work.** Otherwise the next session tries it again.
- **Hand over early.** Very long conversations cost more and forget details. A fresh session with good notes does better.
- **Fewer questions, bundled.** You are asked about what only you can decide.
- **Take rules away, too.** A rule nobody needs hides the ones that matter.

## Good to know

- While it runs, Claude may read files without asking you each time, so that it can open its own templates. Files that your settings deny stay closed. For files in `.claude`, Claude Code may ask you once each.
- It adds to what exists and does not overwrite your `CLAUDE.md` or settings.
- It keeps nothing about you anywhere else: it is text files, no program.
- **No setting here is a wall.** A locked file is closed to Claude's own tools, but a program that Claude runs can still read it. What must never be seen does not belong in the project folder.
- The Team size costs time and usage every day. Most projects do not need it.

## Licence

[MIT](LICENSE)
