# Core

A free pack of four AI skills for working on a project across many sessions: ask the right questions before building, and keep notes that the next session can pick up. It also has one optional helper for Claude Code.

## Example

1. Open your AI tool in your project folder.
2. Run `/project-init` to create the notes files.
3. Run `/clarify` and describe what you want to build.
4. Work as usual. Before you stop, run `/save-progress`.
5. In a new session, run `/next`.

The `/name` form is for Claude Code. See "Use" for other tools.

## What it does

Core is for anyone who uses an AI coding tool on a project for more than one sitting, including people new to it. A "skill" is a folder of instructions that your AI follows when you call its name. A "project folder" is the folder you open the tool in.

| Name | Type | What it does | What it writes |
|---|---|---|---|
| `project-init` | skill | Creates the project notes files. Never overwrites an existing file. | The five notes files where missing. In a git project it asks before adding them to `.git/info/exclude`. In Claude Code it may add an empty memory index. |
| `clarify` | skill | Asks you questions until your goals and limits are clear, then waits for your go-ahead. | If your project keeps a decisions file, offers to add the decisions to it. |
| `next` | skill | Lists your next steps and the checks you need to do, from `PROMPT.md`. | Nothing. |
| `save-progress` | skill | Updates the notes files and session log so a new session can continue. | The notes files (`PROMPT.md` is rewritten each run). In Claude Code, also memory entries if your setup has a memory folder. |
| `scout` | optional helper, Claude Code only | A read-only agent that finds files and facts, set to the haiku model. | Nothing. |

None of the skills commit, push or deploy.

The notes files:

- Your rules file - long-term rules for the project. It is the file your tool reads: `CLAUDE.md` in Claude Code, `AGENTS.md` in Codex and Cursor, `GEMINI.md` in Gemini CLI, and `AGENTS.md` in other tools. If the project already has another tool's rules file, yours is created as a short pointer to it.
- `PLAN.md` - what is done, in progress and next.
- `DECISIONS.md` - what was decided and why.
- `PROMPT.md` - the starting note for your next session.
- `resume.md` - your session log and command cheat-sheet.

learn is its own free skill at https://github.com/ikeawesom/learn-skill.

## Install

### Option 1: ask your AI

```text
Install the Core skills for me: clarify, next, project-init and save-progress.

1. Get https://github.com/ikeawesom/core-pack.git and show me what each folder in skills/ contains.
2. Pick the skills folder for the tool you are: Claude Code uses ~/.claude/skills/. Codex, Cursor, Antigravity and Gemini CLI use ~/.agents/skills/. If you are something else, stop and ask me.
3. If that folder already has a skill with one of those names, stop and tell me. Don't overwrite it.
4. Wait for my OK, then copy each whole folder, including save-progress/templates, into that folder.
5. Check that it worked, and tell me how to run them and if I need to restart.
```

### Option 2: by hand

| Tool | Skills folder |
|---|---|
| Claude Code | `~/.claude/skills/` |
| Codex, Cursor, Antigravity CLI, Gemini CLI | `~/.agents/skills/` |

`~` is your user folder. Both blocks download the pack into the current folder and skip any skill whose name you already have.

macOS or Linux:

```bash
SKILLS="$HOME/.claude/skills"  # Codex, Cursor, Antigravity, Gemini CLI: "$HOME/.agents/skills"
git clone https://github.com/ikeawesom/core-pack.git
mkdir -p "$SKILLS"
for s in clarify next project-init save-progress; do
  if [ -e "$SKILLS/$s" ]; then
    echo "Skipped $s: $SKILLS/$s already exists"
  else
    cp -R "core-pack/skills/$s" "$SKILLS/$s" && echo "Installed $s"
  fi
done
```

Windows PowerShell:

```powershell
$Skills = "$HOME\.claude\skills"  # Codex, Cursor, Antigravity, Gemini CLI: "$HOME\.agents\skills"
git clone https://github.com/ikeawesom/core-pack.git
New-Item -ItemType Directory -Force $Skills | Out-Null
foreach ($s in "clarify", "next", "project-init", "save-progress") {
  if (Test-Path "$Skills\$s") {
    Write-Host "Skipped ${s}: $Skills\$s already exists"
  } else {
    Copy-Item -Recurse "core-pack\skills\$s" "$Skills\$s"
    Write-Host "Installed $s"
  }
}
```

`project-init` uses the templates inside this pack's `save-progress`. If `save-progress` was skipped because you have your own, move yours somewhere safe and run the block again.

Optional, Claude Code only: copy `core-pack/agents/scout.md` into `~/.claude/agents/`. If you already have a `scout.md` there, keep yours.

Then start a new session.

### Option 3: any chatbot

In a chat window (ChatGPT, Gemini, Claude.ai), open `skills/clarify/SKILL.md`, copy everything below the second `---` and paste it. `clarify` works this way, except that it cannot add decisions to your project's files. `next`, `save-progress` and `project-init` read and write files in a project folder, so they do not work in a chat window.

## Use

| Tool | How to run a skill |
|---|---|
| Claude Code | `/name` |
| Codex | `$name`, or pick it from `/skills` |
| Cursor | type `/`, then pick it |
| Antigravity CLI | `/name` |
| Gemini CLI | ask for it by name |

`next` shows what is in `PROMPT.md`.

## Update

Get the newest files, move your old copies of the four folders out of the skills folder, then install again.

## Uninstall

Delete the folders `clarify`, `next`, `project-init` and `save-progress` from your skills folder. In Claude Code, also delete `scout.md` from `~/.claude/agents` if you added it, unless another pack you use also provides it. The notes files in your projects are yours and can be kept or deleted.

## Works with

| Tool | Status |
|---|---|
| Claude Code | Tested - see CHANGELOG |
| Codex | Should work - follows its published skills format, not tested yet |
| Cursor | Should work - follows its published skills format, not tested yet |
| Antigravity CLI | Should work - follows its published skills format, not tested yet |
| Gemini CLI | Should work - follows its published skills format, not tested yet |
| Any chatbot | Partly - only `clarify`; the other skills need files |

Core works on its own. Each extra below is optional, comes from another pack and is made for Claude Code:

- `/orchestrate` plans and splits large builds, if it is installed; without it, work runs in your current session.
- `/brain-sync` keeps a Notion card and `PROMPT.md` in step, if it is installed; without it, `next` reads your local list and `next sync` says it is unavailable.
- `/playbook` stores lessons across projects, if it is installed; without it, that step is skipped.

## Limits

- `next` shows what is written in `PROMPT.md`; run `save-progress` to keep it current.
- The session ID and resume command in `resume.md` are filled in only in Claude Code, from its local session files. Elsewhere, or if that layout changes, they show `-`.
- Memory entries are written only in Claude Code.
- `project-init` uses the templates inside `save-progress`, so install both.

## Licence

See `LICENSE`.

## Credit

In `clarify`, asking in rounds and suggesting an answer to each question are ideas from [grill-me](https://github.com/mattpocock/skills/tree/main/skills/productivity/grill-me) by Matt Pocock (MIT licence), written here in our own words.

## Made by

Made by Ike Lim - ikelim.dev
