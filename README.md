# agent-handoff-kit

**Stop copy-pasting conversations between AIs.** A plain-text handoff protocol that lets one AI agent pick up exactly where another one stopped: Codex, Claude, Gemini, Cursor, ChatGPT, or a human.

No install. No dependencies. Just Markdown files your agents already know how to read.

English · [Português](README.pt-BR.md)

---

## The problem

You run work across several AIs. One runs out of credits, hits its context limit, or simply isn't the best tool for the next step. So you copy the conversation into another AI, explain everything again, and watch it redo finished work or undo a decision you already made.

## The fix

Whoever stops a task writes a **handoff**. Whoever starts reads it before touching anything.

A handoff is a shift change between agents. It answers seven questions:

1. **Goal** — what must be done at the end, in one sentence
2. **Context** — only what the next agent needs to avoid mistakes
3. **Done** — what is finished, and where it lives
4. **To do** — what is left, in order, with an owner per item
5. **Fixed rules** — what cannot change without the owner's approval
6. **Definition of done** — how to know it is finished, and what to report
7. **Return** — what the next agent hands back

This is the same structure I use in my own operation, where several agents share work every day.

## What's inside

| File | Purpose |
|---|---|
| [`HANDOFF.md`](HANDOFF.md) | Blank template. Copy one per task. ([PT-BR](HANDOFF.pt-BR.md)) |
| [`AGENTS.md`](AGENTS.md) | Rules every agent follows. Codex, Cursor and others read it automatically. |
| [`CLAUDE.md`](CLAUDE.md) | Points Claude Code to the same rules. |
| [`GEMINI.md`](GEMINI.md) | Points Gemini CLI to the same rules. |
| [`docs/how-to.md`](docs/how-to.md) | Step by step, with copy-paste prompts for chat AIs. ([PT-BR](docs/como-usar.md)) |
| [`templates/`](templates/) | `BRIEF.md`, `REVIEW.md` and `DECISIONS.md` for the rest of the cycle. ([PT-BR](templates/pt-BR/)) |
| [`handoffs/`](handoffs/) | Where your task handoffs live. |
| [`examples/`](examples/) | A filled-in handoff and the real one used to test this kit. |

## The full cycle

Handoffs work best inside a simple loop:

```
BRIEF  ->  agent works  ->  HANDOFF  ->  next agent continues  ->  REVIEW  ->  owner approves
                         \_____________ DECISIONS log, read by everyone ____________/
```

- **Brief**: how you give a task to an agent the first time.
- **Handoff**: how one agent passes it to the next.
- **Review**: how a second agent checks the work before anything goes live.
- **Decisions**: one line per settled decision, so no agent reopens it.

## Quickstart

**If your AI works in a folder** (Codex, Claude Code, Cursor, Gemini CLI):

```bash
git clone https://github.com/prostart-labs/agent-handoff-kit.git
cp agent-handoff-kit/{AGENTS.md,CLAUDE.md,GEMINI.md,HANDOFF.md} your-project/
mkdir -p your-project/handoffs
```

That's it. Each agent loads its instruction file when it opens the folder and follows the same handoff rules.

**If your AI is a chat** (ChatGPT, Claude.ai, Gemini web): use the two prompts in [`docs/how-to.md`](docs/how-to.md), one for the agent that stops and one for the agent that continues.

## Golden rule

A good handoff is not dumping the task on someone else's desk.
It is context, an owner, and a definition of done, in one well-written file.

## Never put in a handoff

- Passwords, tokens, API keys or access codes. Write *where* the access is stored, never the access itself.
- Personal data about customers or clients.
- Card, bank or ID numbers.

## Tested

Before publishing, this kit was tested between two agents. One wrote [this handoff](examples/2026-12-21-handoff-portuguese-readme.md) and stopped. A fresh agent with no access to the first conversation read `AGENTS.md`, found the handoff on its own and finished the task in under a minute, without asking a single question.

The test also showed three gaps, now fixed: agents check who the handoff is for, move finished items to "Done", and paste real proof instead of "all OK".

## Want the whole operation?

This repo is the handoff layer. How I put agents to work across a real business, day to day, is what I teach at [annieramos.ai](https://annieramos.ai).

## Contributing

Ideas, translations and better examples are welcome. See [`CONTRIBUTING.md`](CONTRIBUTING.md).

## Em português

Cansou de copiar conversa de uma IA pra outra? Este kit faz uma IA continuar exatamente de onde a outra parou, com um arquivo de texto simples. Tudo traduzido em [README.pt-BR.md](README.pt-BR.md).

## License

[MIT](LICENSE). Use it, adapt it, share it.

---

Part of **ProStart Labs**, made by **Annie Ramos** · [@annieramos.ai](https://www.instagram.com/annieramos.ai) · [annieramos.ai](https://annieramos.ai)

If this saved you a copy-paste, a ⭐ helps other people find it.
