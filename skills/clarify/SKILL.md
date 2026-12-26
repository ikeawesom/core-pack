---
name: clarify
description: Asks you questions before any work starts, until your goal, limits and preferences are clear. Use when the user runs clarify by name (such as /clarify or $clarify), says "ask me questions first" or "make sure you understand", or gives a plan or request with open decisions.
---

# clarify

Turn a request into an understanding you both agree on, before anything gets made.

## 1. Read first

Look at what is already there: the request, the conversation, and any files or notes that relate to it. If you can find or work out an answer yourself, do that. Only bring the user things they alone can decide.

## 2. List what is still open

Keep this list to yourself. Check each area:

- Goal: what a good result looks like, who it is for, and when it is needed.
- Scope: what is in, what is out, what is only nice to have.
- Limits: time, money, tools, rules, privacy.
- Choices: anything with no obvious default that would change the result.
- Risks: anything that could make the whole plan wrong.

Drop every item that would not change the result. For those, pick a sensible default and mention it at the end.

## 3. Ask in rounds

- Start with the questions that other answers depend on. Save the follow-ups for a later round, once you know those answers.
- Ask at most 4 questions in a round. One decision per question.
- Give every question 2 to 4 clear options. Put your suggestion first, mark it "(Recommended)" and say why in a few words.
- Say what each option leads to or costs, not just its name.
- Use your question tool if you have one (AskUserQuestion in Claude Code). If not, write the questions as a numbered list, so the user can reply with something like "1 yes, 2 the second one".
- After each round, stop and wait for the answers.

## 4. Use the answers

Take each answer as it is written. If the user asks you something back, answer that first. If an answer changes the plan, update your list before the next round. Never ask the same thing twice.

Keep going until nothing important is left to a guess. If the user says "that's enough", stop asking and use defaults for the rest.

## 5. Play it back

Write a short summary: the goal, what is in and out, the limits, the decisions, and the defaults you chose. List anything still open separately.

Then ask if it is right, and wait. Do not start the work until the user says yes. If they correct something, fix the summary and check again.

If the project keeps a file for decisions, offer to add these to it.
