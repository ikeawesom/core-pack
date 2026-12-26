---
name: next
description: Lists the immediate next steps and the QA to do, from PROMPT.md. Use only when the user runs next by name (such as /next or $next) or asks for their next steps; never start it on your own.
---
List the immediate next steps and the QA the user needs to do. If the user adds `sync`, see the `sync` section below.

## Default (no `sync`): PROMPT.md only

Budget: about 5k tokens. Runs in the current session, with no helper agents.

1. Read `PROMPT.md` in the project root. No `PROMPT.md`: say so, suggest `/save-progress` to create it, and stop. Take the current list from the first of these that exists:
   - The block between `<!-- notion-sync:start -->` and `<!-- notion-sync:end -->` (Notion state copied in by `/brain-sync`, if it is installed; most projects have no block, which is normal and needs no mention).
   - Otherwise the "Do first" list.
   - Otherwise the "Your task" section.
2. If the folder is a git repo, run `git status -sb` and `git log --oneline -3`. Nothing else.
3. **Output.** "Next steps" (questions for the user, in PROMPT order) and a "QA for you" table. End with the one question that decides the next move. Only when there is a sync block: state its date in one line, and if it is over 3 days old suggest `/next sync`.

Do not call or load any Notion tool, and do not open PLAN.md, DECISIONS.md, HANDOVER.md or the plan files PROMPT.md points at. They are read when the user picks a step.

## `/next sync`: full Notion check (read-only on Notion)

Only when the user adds `sync`. It works with `/brain-sync`, if it is installed; otherwise say so in one line and run the default. Also run the default, with one line saying why, if the project's `CLAUDE.md` names no card page ID or there are no Notion tools.

1. Do default steps 1-2.
2. Fetch the card by its page ID, then run the queries in the "Saved queries" section of that skill. No workspace search, no schema fetch, no other pages.
3. **Compare** the card, tasks and Inbox with PROMPT.md: a step open in one and done or missing in the other, duplicates, differing due dates, links or owners, a status that conflicts.
4. **Clarify.** If there are discrepancies, run `/clarify` before the final list: ask which side is right (one question per conflict, max 4 at a time; use your question tool if you have one, AskUserQuestion in Claude Code, otherwise a numbered list). Never guess, and never fix either side here. Once the user answers, any write goes through that same skill, never through this one.
5. **Output** as in the default, plus a short "Resolved discrepancies" list with what to update where.
