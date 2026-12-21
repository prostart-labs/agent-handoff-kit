# Handoff rules for AI agents

These rules apply to any AI agent working in this folder: Codex, Claude, Gemini, Cursor or any other.
Write handoffs in the language the owner uses. The Portuguese template is `HANDOFF.pt-BR.md`.

## When you start a task

1. Look in `handoffs/` for a file about this task. If it exists, read all of it before changing anything.
2. Check "Handed to". If it names another agent or person, not you or your role, stop and ask the owner before doing anything.
3. Do not redo anything under "Done". Check that it is there and move on.
4. Respect "Fixed rules". If you think one should change, ask the owner first.
5. Start with the first item under "To do".
6. If there is no handoff, create one from `HANDOFF.md` before you start.

## While you work

- Update the handoff when a decision is made or an item is finished.
- When you finish an item under "To do", move it to "Done" with where it lives. Keep the section names and numbers exactly as they are.
- Record where each thing lives: link, folder or file name.

## When you stop or finish

This includes running out of credits, hitting the context limit, or handing over to another agent. In every case:

1. Update the task's handoff in `handoffs/`.
2. Fill in section 7, Return: what you did, where it is, what is pending, and what needs the owner's decision.
3. Under "Proof", paste the actual output of every check that "Definition of done" asks for. A summary like "all OK" is not proof.
4. Leave "To do" in order, with the next step clearly at the top.

## Never

- Write a password, token, API key or access code in a handoff. Write only where the access is stored.
- Copy personal data about customers or clients into a handoff.
- Publish, send or delete anything the handoff says needs the owner's approval.
- Mark a task as done without meeting its "Definition of done".

## File names

`handoffs/YYYY-MM-DD-short-task-name.md`

Example: `handoffs/2026-12-21-booking-page.md`
