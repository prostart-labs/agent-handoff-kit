# Como usar

## Se a sua IA trabalha numa pasta (Codex, Claude Code, Cursor, Gemini CLI)

1. Coloque `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `HANDOFF.pt-BR.md` e a pasta `handoffs/` na raiz do projeto.
2. Pronto. Essas IAs leem o próprio arquivo de instruções sozinhas quando abrem a pasta e passam a seguir as regras.

## Se a sua IA é de chat (ChatGPT, Claude, Gemini no navegador)

Ela não lê arquivo sozinha. Então você usa dois prompts.

### Prompt pra IA que vai parar

```
Vamos encerrar por aqui. Escreva o handoff desta tarefa usando o modelo abaixo.
Seja objetivo: só o que a próxima IA precisa pra continuar sem me perguntar nada.
Não escreva senha, token ou dado pessoal. Diga onde está, não o que é.

[cole aqui o HANDOFF.pt-BR.md]
```

Salve o resultado num arquivo `.md` (ou num documento) com a data e o nome da tarefa.

### Prompt pra IA que vai continuar

```
Você vai continuar uma tarefa que outra IA começou. Leia o handoff abaixo inteiro antes de qualquer coisa.
Regras:
- Primeiro confira "Pra quem vai". Se não for você, pare e me pergunte.
- Não refaça o que está em "O que já foi feito".
- Não mude nada de "Regras que não mudam" sem me perguntar.
- Comece pelo primeiro item de "O que falta".
- Passe cada item pronto de "O que falta" pra "O que já foi feito". Não mude o nome das seções.
- Quando parar, me devolva o handoff atualizado, com a seção 7 (Retorno) preenchida, e cole em "Prova" a saída de verdade de cada conferência.

[cole aqui o handoff]
```

## Dicas

- **Um handoff por tarefa.** Tarefa grande demais? Quebre em duas.
- **Escreva pra quem não estava lá.** A próxima IA não viu a conversa.
- **Critério de pronto é o que mais faz diferença.** Sem ele, cada IA para num ponto diferente.
- **Releia antes de passar.** Se você não conseguiria continuar só com aquele arquivo, a IA também não.
