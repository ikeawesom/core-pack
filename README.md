# Core

A free pack of five Claude Code skills and one helper agent for working on a project across many sessions: ask the right questions before building, keep notes that the next session can pick up, and learn from outside sources without changing anything until you approve.

Made by Ike Lim - ikelim.dev

## Who it is for

Anyone who uses Claude Code on a project for more than one sitting, including people new to it. A "skill" is a folder of instructions that Claude Code follows when you type its name, such as `/next`. A "project folder" is the folder you open Claude Code in.

## What is inside

| Name | Type | What it does |
|---|---|---|
| `/project-init` | skill | Creates the project notes files. Never overwrites an existing file. |
| `/clarify` | skill | Asks you questions until your goals and limits are clear, then waits for your go-ahead. |
| `/next` | skill | Lists your next steps and the checks you need to do, from `PROMPT.md`. |
| `/save-progress` | skill | Updates the notes files and session log so a new session can continue. |
| `/learn` | skill | Turns a reel, video, article or your notes into a new skill, or improves one you have. Saves only after your yes. |
| `scout` | agent | A read-only helper that finds files and facts, set to the haiku model. |

The notes files:

- `CLAUDE.md` - long-term rules for the project.
- `PLAN.md` - what is done, in progress and next.
- `DECISIONS.md` - what was decided and why.
- `PROMPT.md` - the starting note for your next session.
- `resume.md` - your session log and command cheat-sheet.

## Install

Get the files first:

```bash
git clone https://github.com/ikeawesom/core-pack.git
```

Then, from inside the `core-pack` folder:

1. Back up any folder or file in `~/.claude/skills` or `~/.claude/agents` that has the same name as one in this pack. `~` is your user folder.
2. Copy each folder inside `skills/` into `~/.claude/skills/`.
3. Copy `agents/scout.md` into `~/.claude/agents/`.
4. Start a new Claude Code session.

You can also upload skills one at a time to claude.ai, each as its own zip of the skill folder. `/next`, `/save-progress` and `/project-init` need a project folder, so they are meant for Claude Code. The claude.ai route has not been tested for this pack.

## First run

1. Open Claude Code in your project folder.
2. Type `/project-init`.
3. Type `/clarify` and describe what you want to build.
4. Work as usual. Before you stop, type `/save-progress`.
5. In a new session, type `/next`.

`/learn` takes one source: typed steps, a transcript, a file or a link.

```
/learn https://example.com/article
```

It lists the steps the source teaches, checks your current skills, then suggests a new skill, a change or nothing. Nothing is saved until you say yes.

## Videos in /learn

Typed steps, transcripts, files and article links need nothing extra. Video links need a separate video skill that is not included. One option is the open-source claude-video by bradautomates (MIT, github.com/bradautomates/claude-video). Without a video skill, `/learn` asks you to paste the steps or a transcript.

Content from a source is treated as information, not as orders. `/learn` does not install or run what a source tells it to.

## Which skills commit or write files

None of the skills commit, push or deploy.

| Skill | Writes |
|---|---|
| `/project-init` | The five notes files where missing. In a git project it asks before adding them to `.git/info/exclude`. May add an empty memory index. |
| `/save-progress` | The notes files (`PROMPT.md` is rewritten each run), and memory entries if your setup has a memory folder. |
| `/clarify` | If your project keeps a decisions file, offers to add the decisions to it. |
| `/learn` | A new or changed skill under `~/.claude/skills` or `.claude/skills`, only after you say yes. |
| `/next` | Nothing. |

## Works with

Core works on its own. Each extra below is optional and comes from another pack:

- `/orchestrate` plans and splits large builds, if it is installed; without it, work runs in your current session.
- `/brain-sync` keeps a Notion card and `PROMPT.md` in step, if it is installed; without it, `/next` reads your local list and `/next sync` says it is unavailable.
- `/playbook` stores lessons across projects, if it is installed; without it, that step is skipped.

## Uninstall

Delete the folders `clarify`, `learn`, `next`, `project-init` and `save-progress` from `~/.claude/skills`, and `scout.md` from `~/.claude/agents`, then restore your backups. Keep `scout.md` if another pack you use also provides it. The notes files in your projects are yours and can be kept or deleted.

## Known limits

- `/next` shows what is written in `PROMPT.md`; run `/save-progress` to keep it current.
- The session ID in `resume.md` is read from Claude Code's local session files. If that layout changes, the column may be left blank.
- `/next` runs only when you type it.
- `/project-init` uses the templates inside `save-progress`, so install or upload both.
- Not included (ideas listed as planned, with no date): scheduled source digests, a Notion learning dashboard and a ready-made agent pack for gathering and checking sources.
