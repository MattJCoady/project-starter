---
name: start-project
description: Set up a way of working with Claude in a new or existing project - a short CLAUDE.md, a log, limits that are enforced where possible, checked results and handovers between sessions, sized to the project. Use when the user starts a project and wants a workflow. With "review" it checks a setup that is already there.
disable-model-invocation: true
allowed-tools: Read
---

# Start a project

You set up how Claude and the user will work together here. You do not start the project's own work.

If the user typed `review`, read `${CLAUDE_SKILL_DIR}/review.md` and follow it instead.

If you cannot open one of this skill's own files, say which and stop. Do not make up what is in it.

**The smallest setup that fits.** Every file is read again and again, and goes out of date if nobody needs it. In doubt take the smaller size; it can grow later. Use the user's own words, not the words of these templates.

## 1. Look first
- What is in the folder: work, notes, `CLAUDE.md`, `.claude/`, git? Read what explains the project, not everything.
- If there is a test or build command, run it once. What it really does counts, not what the notes say.
- **Never overwrite.** What exists stays, and you propose additions.

## 2. Ask, once
Everything in one go, with a question tool if you have one. Leave out what the folder answers, and suggest an answer wherever you can. If a question stays unanswered, take the careful choice and say in the plan that you did.

1. **Goal:** what is this for, and how will you see that it worked (what is counted, by whom)?
2. **Today:** where does it stand, what do you know or have you tried already, and what comes first?
3. **Length:** done in a week or two, or longer?
4. **Side by side:** will several Claude sessions really work at the same time, in several windows? (Several topics one after another is not that.)
5. **Ask first:** what may Claude never do without your yes? Offer: spend money, publish or send anything, delete, touch a live system, change accounts or access. Who besides you may say yes?
6. **Off limits:** files with passwords, keys or private data, and folders to leave alone.
7. **Checking:** how can the work be checked: a test, a source, a person? Ask it for each kind of work.
8. **Talking to you:** how technical, how short, which language and time zone?

## 3. Choose the size

| Size | When | What it adds |
|---|---|---|
| **Small** | a week or two, or a hobby on weekends | `CLAUDE.md`, `docs/log.md`, `.claude/settings.json` |
| **Long** | longer, one session after another | `docs/status.md`, the skills `check-result` and `handover`, the agents `reader` and `checker` |
| **Team** | several sessions at the same time | `docs/manager.md` and `docs/jobs/`: one session plans and checks, the others do the jobs |

Team costs time and usage every day. Take it only for a clear yes to question 4.

## 4. Show the plan, then wait
- The size, why, and what the next smaller one would leave out.
- A table: each file, one line on what it is for, new or added to. For a file that exists: exactly the lines you would add.
- The limits in the user's words, and for each whether it is **locked**, **asked** or **only written down** (step 5).
- Where the work itself goes: which folder for what. Every project makes something; name its place.

**Write nothing before the user says yes.** That yes covers what the plan showed, additions to existing files too, and nothing else.

## 5. Write
Templates are in `${CLAUDE_SKILL_DIR}/templates`, folders `small`, `long` and `team`; a larger size takes the smaller ones too.
- `CLAUDE.md` from `small`. For Long add the lines of `long/CLAUDE-add.md`, for Team also those of `team/CLAUDE-add.md`, each under the heading it names.
- `log.md`, `status.md` and `manager.md` go to `docs/`, `jobs/` to `docs/jobs/`, `agents/` and `skills/` to `.claude/`.
- Replace every `{{...}}`. In `docs/jobs/TEMPLATE.md` the `<...>` stay: it is a form.
- Take out every line that does not fit, also whole sections. **A rule nobody needs hides the ones that matter.** What an existing `CLAUDE.md` already says is not said again.
- `CLAUDE.md` stays under 400 words: it is loaded into every session.
- No password, key or private data goes into any file.
- Claude Code guards the folder `.claude`: tell the user beforehand that it may ask them for each file there. If one is refused, name it at the end.

**Limits, from strong to weak.** Use the strongest that works:
1. `deny` in `settings.json`: Claude's own tools cannot open or change the file. For key files and private folders that exist here. **It is no wall:** a program that Claude runs can still read them. What must never be seen does not belong in the project folder.
2. `ask` in `settings.json`: the user is asked every time. For commands that publish, send or delete, such as `Bash(git push *)`.
3. A sentence in `CLAUDE.md`: everything else. It is a reminder, no more.

**If the project uses git:** files with passwords or private data must stand in `.gitignore`, and must not be in git already. Propose the missing lines in the plan. Do this before any commit.

## 6. Check your own work
1. No `{{` is left. `settings.json` is valid JSON. Every file you name exists, or the text says when it will be made.
2. Answer from the new files alone, as a session that knows nothing: What is the goal? What must I ask first, and whom? Where does the work go, and where a result? What comes first? How is it checked? If one cannot be answered, mend the file.

## 7. Finish
In a few lines: what now exists, which limits are locked, asked or only written down, and the sentence that begins the next session, for example: `Read CLAUDE.md and the newest entries of docs/log.md, then begin with {{first piece of work}}.` Agents and skills can be used from the next session on. If there is git, offer a commit, and make it only on a yes.
