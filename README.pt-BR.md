# agent-handoff-kit

**Pare de copiar conversa de uma IA pra outra.** Um protocolo de passagem de plantão em texto simples, pra uma IA continuar exatamente de onde a outra parou: Codex, Claude, Gemini, Cursor, ChatGPT ou uma pessoa.

Sem instalar nada. Sem dependência. Só arquivos Markdown que as suas IAs já sabem ler.

[English](README.md) · Português

---

## O problema

Você toca o trabalho com várias IAs. Uma fica sem crédito, bate no limite de contexto ou simplesmente não é a melhor pro próximo passo. Aí você copia a conversa pra outra IA, explica tudo de novo e vê ela refazer o que já estava pronto ou desfazer uma decisão que você já tinha tomado.

## A solução

Quem para uma tarefa escreve um **handoff**. Quem começa lê o handoff antes de mexer em qualquer coisa.

Handoff é passagem de plantão entre IAs. Ele responde sete perguntas:

1. **Objetivo** — o que precisa estar pronto no final, em uma frase
2. **Contexto** — só o que a próxima IA precisa pra não errar
3. **O que já foi feito** — o que está pronto, e onde está
4. **O que falta** — o que ainda falta, na ordem, com um dono por item
5. **Regras que não mudam** — o que não muda sem o dono aprovar
6. **Critério de pronto** — como saber que terminou, e o que reportar
7. **Retorno** — o que a próxima IA devolve

É a mesma estrutura que eu uso na minha própria operação, onde várias IAs dividem o trabalho todo dia.

## O que tem aqui

| Arquivo | Pra que serve |
|---|---|
| [`HANDOFF.pt-BR.md`](HANDOFF.pt-BR.md) | O modelo em branco. Copie um por tarefa. ([EN](HANDOFF.md)) |
| [`AGENTS.md`](AGENTS.md) | As regras que toda IA segue. Codex, Cursor e outras leem este arquivo sozinhas. |
| [`CLAUDE.md`](CLAUDE.md) | Aponta o Claude Code pras mesmas regras. |
| [`GEMINI.md`](GEMINI.md) | Aponta o Gemini CLI pras mesmas regras. |
| [`docs/como-usar.md`](docs/como-usar.md) | Passo a passo, com prompts prontos pra IA de chat. ([EN](docs/how-to.md)) |
| [`templates/pt-BR/`](templates/pt-BR/) | `BRIEF.md`, `REVIEW.md` e `DECISIONS.md` pro resto do ciclo. ([EN](templates/)) |
| [`handoffs/`](handoffs/) | Onde ficam os handoffs das suas tarefas. |
| [`examples/`](examples/) | Um handoff preenchido e o handoff de verdade usado pra testar este kit. ([exemplo em PT](examples/2026-12-21-pagina-de-agendamento.pt-BR.md)) |

## O ciclo completo

O handoff funciona melhor dentro de um ciclo simples:

```
BRIEFING  ->  IA trabalha  ->  HANDOFF  ->  próxima IA continua  ->  REVISÃO  ->  dono aprova
                            \____________ registro de DECISÕES, lido por todos ___________/
```

- **Briefing**: como você passa uma tarefa pra uma IA pela primeira vez.
- **Handoff**: como uma IA passa a tarefa pra próxima.
- **Revisão**: como uma segunda IA confere o trabalho antes de ir ao ar.
- **Decisões**: uma linha por decisão tomada, pra nenhuma IA reabrir o assunto.

## Começando

**Se a sua IA trabalha numa pasta** (Codex, Claude Code, Cursor, Gemini CLI):

```bash
git clone https://github.com/prostart-labs/agent-handoff-kit.git
cp agent-handoff-kit/{AGENTS.md,CLAUDE.md,GEMINI.md,HANDOFF.pt-BR.md} seu-projeto/
mkdir -p seu-projeto/handoffs
```

Pronto. Cada IA carrega o próprio arquivo de instruções quando abre a pasta e segue as mesmas regras de handoff.

**Se a sua IA é de chat** (ChatGPT, Claude.ai, Gemini no navegador): use os dois prompts de [`docs/como-usar.md`](docs/como-usar.md), um pra IA que vai parar e outro pra IA que vai continuar.

## Regra de ouro

Handoff bom não é largar a tarefa na casa dos outros.
É contexto, dono e critério de pronto, num arquivo bem escrito e orientado.

## O que nunca vai num handoff

- Senha, token, chave de API ou código de acesso. Escreva *onde* o acesso está guardado, nunca o acesso em si.
- Dados pessoais de clientes.
- Número de cartão, conta ou documento.

## Testado

Antes de publicar, este kit foi testado entre duas IAs. Uma escreveu [este handoff](examples/2026-12-21-handoff-portuguese-readme.md) e parou. Uma IA nova, sem acesso à primeira conversa, leu o `AGENTS.md`, achou o handoff sozinha e terminou a tarefa em menos de um minuto, sem fazer nenhuma pergunta.

O teste também mostrou três falhas, já corrigidas: a IA confere pra quem é o handoff, passa o que ficou pronto pra "O que já foi feito" e cola a prova de verdade em vez de "tudo OK".

## Quer ver a operação inteira?

Este repositório é a camada de passagem entre IAs. Como eu coloco as IAs pra trabalhar num negócio de verdade, no dia a dia, é o que eu ensino em [annieramos.ai](https://annieramos.ai).

## Contribuindo

Ideias, traduções e exemplos melhores são bem-vindos. Veja [`CONTRIBUTING.md`](CONTRIBUTING.md).

## Licença

[MIT](LICENSE). Use, adapte e compartilhe.

---

Parte do **ProStart Labs**, feito por **Annie Ramos** · [@annieramos.ai](https://www.instagram.com/annieramos.ai) · [annieramos.ai](https://annieramos.ai)

Se isso te poupou um copia e cola, deixa uma ⭐ pra outras pessoas acharem.
