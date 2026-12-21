# How to use

## If your AI works in a folder (Codex, Claude Code, Cursor, Gemini CLI)

1. Put `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `HANDOFF.md` and a `handoffs/` folder at the root of your project.
2. Done. These agents load their instruction file when they open the folder and follow the rules.

## If your AI is a chat (ChatGPT, Claude.ai, Gemini web)

Chat AIs don't read files on their own, so you use two prompts.

### Prompt for the agent that is stopping

```
Let's stop here. Write the handoff for this task using the template below.
Be objective: only what the next agent needs to continue without asking me anything.
Do not write passwords, tokens or personal data. Say where things are, not what they are.

[paste HANDOFF.md here]
```

Save the result as a `.md` file (or a doc) named with the date and the task.

### Prompt for the agent that continues

```
You are continuing a task another AI started. Read the whole handoff below before doing anything.
Rules:
- First check "Handed to". If it isn't you, stop and ask me.
- Do not redo anything under "Done".
- Do not change anything under "Fixed rules" without asking me.
- Start with the first item under "To do".
- Move each finished item from "To do" to "Done". Keep the section names as they are.
- When you stop, give me the updated handoff with section 7 (Return) filled in, and paste the real output of each check under "Proof".

[paste the handoff here]
```

## Tips

- **One handoff per task.** Task too big? Split it in two.
- **Write for someone who wasn't there.** The next agent never saw the conversation.
- **The definition of done matters most.** Without it, every agent stops at a different place.
- **Reread before handing over.** If you couldn't continue from that file alone, neither can the agent.
