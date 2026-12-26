---
name: project-init
description: Set up a new or partly set up project folder with a rules file (CLAUDE.md, AGENTS.md or GEMINI.md), PLAN.md, DECISIONS.md, PROMPT.md and resume.md, without overwriting anything. Use when the user runs project-init by name (such as /project-init or $project-init) or asks to set up or initialise a project.
---

# /project-init skill

Bootstrap a brand-new (or partially-scaffolded) repo with the four-file handover structure plus the user's `resume.md` session log, safely and idempotently.

## Rules file

"Rules file" below means the one the running tool reads: `CLAUDE.md` in Claude Code, `AGENTS.md` in Codex and Cursor, `GEMINI.md` in Gemini CLI, and `AGENTS.md` in any other or unknown tool. If the project already has that file, use it. If it has another tool's rules file instead, don't copy it: create this tool's file as a short pointer to the existing one (one line such as "Read `AGENTS.md` for this project's rules"; in Claude Code the line `@AGENTS.md` loads it), and treat the existing file as the rules file. Never overwrite a file.

## Relationship to /save-progress

`/project-init` runs once at repo birth to lay down the rules file, `PLAN.md`, `DECISIONS.md`, `PROMPT.md` from the shared templates. `/save-progress` runs repeatedly afterward to keep those same files current. Same files, same templates, different lifecycle moment.

## Design principles

- Never overwrite an existing file.
- Skip silently when there's nothing to do.
- Prefer inference over asking the user questions - only ask if genuinely blocked (e.g. an ambiguous monorepo with multiple unrelated languages and no clear primary).
- One fact lives in exactly one file - no duplication between README, the rules file and memory.
- Keep every generated file concise.

## Step 1 - inspect the repository

Read-only reconnaissance, no writes yet:
- Check for existing `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, `PLAN.md`, `DECISIONS.md`, `PROMPT.md`, `resume.md` at the project root. Any that already exist are skipped later - never overwritten.
- Detect language(s) and package manager from manifest files: `package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `requirements.txt`, `Gemfile`, etc.
- Detect framework from dependencies listed in those manifests.
- Note existing top-level repo layout (directory names only).

Find the manifest and config files by name, then read them.

## Step 2 - create project documentation

For each of the rules file, `PLAN.md`, `DECISIONS.md`, `PROMPT.md` that doesn't already exist (for the rules file, see "Rules file" above: another tool's file means a pointer, not the template), instantiate it from the shared template at `../save-progress/templates/<name>.template.md` (the rules file uses `../save-progress/templates/RULES.template.md`), filling `{{placeholders}}` with values inferred in step 1. Where nothing can be confidently inferred, use a short, clearly-marked placeholder like "not yet established" - never invent specifics.

Two files need care:
- `PROMPT.md`: give the "Do first" list at least one concrete item, since `/next` reads it. If nothing is known yet, use "Describe what this project should do".
- `DECISIONS.md`: keep only the heading and the "Append-only" line unless a real decision was made in this conversation. Never write an empty or invented entry.

If a file already exists, leave it untouched and report it as skipped. Do not merge content into an existing file in this step - that's `/save-progress`'s job later.

Then, if `resume.md` doesn't exist, copy `../save-progress/templates/RESUME.template.md` to `resume.md` verbatim (no placeholders - it is the user's own notes file: session log, command cheat-sheet, feature briefs). `/save-progress` maintains its SESSIONS table from then on.

## Step 2b - keep Claude docs out of git (ask first)

If the repo is a git repo (`.git/` exists) and `.git/info/exclude` does not already list the rules file, `PLAN.md`, `DECISIONS.md`, `PROMPT.md` and `resume.md`, ask (use your question tool if you have one, AskUserQuestion in Claude Code; if not, a numbered list) whether these notes should stay out of git on this machine or be committed with the project. Only if they should stay out: append the missing lines to `.git/info/exclude`, never touching `.gitignore`. A file git already tracks stays tracked. Skip silently if not a git repo.

## Step 3 - project memory (Claude Code only)

In any other tool, skip this step. In Claude Code, if your setup has a memory folder for this project and it has no `MEMORY.md` index, add one containing only a `# Memory index` header - no entries. Do not guess or construct the folder path; if you do not already know it, skip this step.

Write no memory entries at init time. A fresh repo's language, framework and structure can all be re-read from the repo, so they belong in the rules file. Only record something the user stated directly in this conversation that is genuinely not re-derivable from the repo - rare.

## Step 4 - detect existing AI tooling and docs

Look for `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, `README.md`, `CONTRIBUTING.md`, `.cursorrules`/`.cursor/rules/`, `.windsurfrules`, `.github/copilot-instructions.md`. If found, pull relevant facts (project purpose, architecture notes, contribution rules) into the matching sections of the new rules file (when it is not just a pointer) instead of re-deriving from scratch. For long source files, reference rather than copy (e.g. "see README.md for full setup") instead of pasting content verbatim. Never create a second copy of information that already lives in one of these files.

## Step 5 - generate repository-specific guidance

From manifest files and CI config (`.github/workflows/*.yml`, `Makefile`, `package.json` scripts, `pyproject.toml` tool sections), infer test/build/lint/format/deploy commands and record them tersely in the rules file's "Repository constraints" and "Testing expectations" sections. Only record what was actually found - leave the placeholder text in place for anything not discovered. Don't guess.

## Step 6 - optional extras

Mention each of these in one line at most, and only for a skill that is actually available:
- Link a Notion card with `/brain-setup link`, if it is installed; otherwise say nothing.
- For substantial work, suggest `/orchestrate`, if it is installed; otherwise the session proceeds normally.

## End-of-run report

One line per file:
- Created - `<file>`: `<3-8 word reason for inferred content>`
- Skipped (already exists) - `<file>`
- Skipped (nothing inferred) - `<file>`

Plus one line for `.git/info/exclude` (entries added / already present / user chose to commit / not a git repo), and one line for the memory index (created / already present / skipped).
