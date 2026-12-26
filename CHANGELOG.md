# Changelog

## 1.0.0

- First release: `clarify`, `next`, `save-progress`, `project-init` and the `scout` agent (an optional Claude Code extra).
- Written to work across AI tools: the rules file is `CLAUDE.md`, `AGENTS.md` or `GEMINI.md` to suit the tool; memory and session IDs are Claude Code extras.
- Tested 2026-12-26 in Claude Code 2.1 (Sonnet, Windows, clean project setup): project-init (new folder, existing rules file, and told to act as Codex), save-progress with an existing PROMPT.md, next (read-only) and clarify (asked first, built nothing). Other tools: not tested yet.
