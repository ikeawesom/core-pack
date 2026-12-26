---
name: save-progress
description: Update the project handover files (PLAN.md, CLAUDE.md, DECISIONS.md, PROMPT.md), session log and memory. Use when the user types /save-progress, asks to save progress, or another skill says to invoke it.
---

# /save-progress skill

Update project handover files and cross-session memory - each fact written to exactly one place.

## When to use

Run `/save-progress` when:
- You've completed a significant block of work and want to persist it for future sessions
- You've discovered a fact, convention, or decision that should survive this session
- You're about to end a session and want a clean handoff

## The four files

Four project-root files, each with exactly one job. Boundaries are the point - blurring them is the main failure mode.

| File | Job | Write mode |
|---|---|---|
| `PLAN.md` | Implementation progress only: current phase, done/in-progress/next, blockers | Mutates in place (move items between sections as status changes) |
| `CLAUDE.md` | Long-term conventions only: architecture rules, coding/naming conventions, folder layout, testing strategy, orchestration rules | Additive edit in place - existing content is stable, don't restructure without cause |
| `DECISIONS.md` | Decision log: what was chosen, why, alternatives considered, impact | Append-only, ever. Corrections are new dated entries, never edits to old ones |
| `PROMPT.md` | Bootstrap prompt for the next fresh session | Fully regenerated every run, except a `notion-sync` block (written only by `/brain-sync`, if it is installed; with no block, keep a plain "Do first" list) |

**Anti-patterns to avoid:**
- Dumping a decision-with-alternatives into CLAUDE.md instead of DECISIONS.md - CLAUDE.md states the rule that resulted, not the reasoning trail
- Dumping progress notes ("tried X, didn't work, now trying Y") into DECISIONS.md - that's PLAN.md's job, or nothing at all if it's not durable
- Writing a session summary into PROMPT.md - PROMPT.md is a restart trigger, not a report; it points at PLAN.md/CLAUDE.md rather than repeating them
- Recording a stable cross-project fact (user preference, external system reference) in any of the four files - that belongs in memory, not project root

## Memory system

If your setup has a memory folder for this project (Claude Code's own is `~/.claude/projects/<project-slug>/memory/`), use it as follows. If it has none, skip memory.
- `user_*.md` / `feedback_*.md` / `project_*.md` / `reference_*.md`, each with YAML frontmatter: `name` (kebab-case), `description` (one line), `metadata.type` matching the prefix
- Body for feedback/project types: the rule or fact, then a `**Why:**` line, then a `**How to apply:**` line - under ~20 lines total
- `MEMORY.md` in the same directory is a plain index, no frontmatter: one line per file, `- [Title](file.md) - one-line hook`, entries under 150 chars, file under 200 lines
- Only write memory for something genuinely stable and cross-session-relevant (a user preference, a recurring correction, an external system pointer) - never a chronological log and never implementation progress

## Smart-update rule

Before writing anything, evaluate each candidate silently against its own test:

- **PLAN.md** - did progress actually change this session (task finished, started, or blocked)?
- **CLAUDE.md** - was a genuinely new long-term convention or constraint discovered?
- **DECISIONS.md** - was a decision made between real alternatives?
- **memory** - was something stable and cross-session-relevant learned (not this file's job to hold)?
- **Playbook** (only for `/playbook`, if it is installed; otherwise skip silently) - was a lesson learned that would change how a *different* project is built, run or marketed? Project-only facts fail this test.
- **PROMPT.md** - always rewritten, no test.

Skip every file that fails its test. Never write for the sake of writing, never pad a file with restated old content, never duplicate a fact across two of the four files or into memory.

## Execution model

Run this skill inline, in the current session. It needs no custom agents. If your setup has a cheaper helper agent, you may delegate the file work to it (optional): pass it what changed this session, what was decided, any durable lesson and the current session ID, and have it report one line per file. Steps 7b and 8 stay in the main session.

## Procedure

1. **Decide first, read second.** Evaluate the smart-update tests above from what you already
   know about the session. Only read a file you have actually decided to edit.
2. **Read narrowly.**
   - `PLAN.md` - read whole (it is small and mutates in place).
   - `CLAUDE.md` - `grep -n` for the section you are touching, then `sed -n` that region. Never
     read it whole to append one convention.
   - `DECISIONS.md` - **never read whole.** It is append-only and routinely 50KB+. Use
     `tail -n 40` only to check the last entry's date and format, then append. Reading it
     entirely costs ~15k tokens to add ten lines.
   - memory - read `MEMORY.md` (the index) first; open an individual memory file only if you
     are editing that specific one.
3. **Apply templates only where a file is missing** - instantiate from `templates/` and fill
   `{{placeholders}}`. Otherwise edit in place.
4. **Write with targeted edits, batched.** Append to `DECISIONS.md`; in-place edits to `PLAN.md`
   and `CLAUDE.md`; memory files as needed. One batch of parallel calls, not sequential.
5. **Log the session in `resume.md`** (skip if the file doesn't exist). Session ID = basename of
   the newest top-level `*.jsonl` in `~/.claude/projects/<project-slug>/` (by mtime - the live
   session is always being written; if you cannot find it, use `-` for the ID and resume command). `grep` the SESSIONS table for that ID: if found, update
   that row's Title only; otherwise append `| <next int> | <YYYY-MM-DD> | <current phase from
   PLAN.md, or -> | <3-6 word lowercase title> | \`claude --resume <id>\` |` to the end of the
   SESSIONS table. If that table uses another column layout (older projects), match its columns
   instead - never reshape the table. No SESSIONS table → skip. Never renumber or edit other rows. A delegated helper must use the parent
   session's ID (newest top-level file), never its own.
6. **Regenerate `PROMPT.md` last** - it is the only full rewrite, and it depends on the
   just-updated state of the other three. If an existing `PROMPT.md` is clearly the user's own writing rather than a handover file, ask before replacing it. Copy any `<!-- notion-sync:start -->` ... `<!-- notion-sync:end -->`
   block across unchanged, and put no "Do first" list or other next-steps list outside it.
   With no block, write a plain numbered "Do first" list under a `## Do first` heading.
7. **Report** one line per file: updated (3-8 word reason) or skipped (nothing changed).
7b. **Playbook capture (optional).** For each lesson that passed the Playbook test, run `/playbook capture`, if it is installed; otherwise skip silently. When it ran, add a report line: Playbook - N captured.
8. **Notion card sync (optional).** After step 6, run `/brain-sync`, if it is installed and the project's `CLAUDE.md` has a `# Second brain (Notion)` block; otherwise skip silently. Follow its procedure rather than repeating it here. When it ran, add a report line for the card and the `PROMPT.md` sync block.

## Token-optimization rules

- **Never read `DECISIONS.md` whole.** `tail` it and append. This is the biggest single saving
  in the skill.
- Never read any file over ~50KB whole - `grep -n` to locate, `sed -n 'A,Bp'` to read the region.
- Read only files you have already decided to edit; skipping a file means not reading it either.
- Write all updates in one parallel batch.
- Each fact lives in exactly one place across `PLAN.md` / `CLAUDE.md` / `DECISIONS.md` / memory -
  no duplication, ever.
- Keep `CLAUDE.md` a rules file, not a history. If a rule needs a paragraph of reasoning, the
  reasoning belongs in `DECISIONS.md` and `CLAUDE.md` keeps one imperative line plus a pointer.
  `CLAUDE.md` is loaded into every request of every session and every subagent - it is the most
  expensive text in the project.
- Memory files stay under ~20 lines.

## Templates

`templates/` next to this file holds project-agnostic skeletons (`PLAN.template.md`, `CLAUDE.template.md`, `DECISIONS.template.md`, `PROMPT.template.md`, plus `RESUME.template.md`, which `/project-init` copies verbatim) with `{{placeholder}}` tokens. Use a template only when the target file doesn't exist yet in the project - otherwise edit the existing file in place, since these files are meant to accumulate real project content over time, not get reset to the template shape.
