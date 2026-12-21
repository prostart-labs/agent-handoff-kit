# Handoff — Página de agendamento do salão

> Exemplo fictício, pra mostrar um handoff preenchido.

- **Data:** 2026-12-21
- **Quem escreveu:** IA 1 (parou porque o crédito acabou)
- **Pra quem vai:** IA 2
- **Dono da tarefa:** dona do salão

## 1. Objetivo
Página de uma tela onde a cliente escolhe o serviço e manda o pedido de horário pelo WhatsApp.

## 2. Contexto
O salão atende só com hora marcada, de terça a sábado. A maioria das clientes chega pelo Instagram, no celular. A dona quer menos mensagem perguntando preço.

## 3. O que já foi feito
- [x] Texto da página aprovado pela dona — `pagina/texto-aprovado.md`
- [x] Lista de serviços e preços — `pagina/servicos.md`
- [x] Estrutura da página em HTML, sem estilo — `pagina/index.html`

## 4. O que falta
1. Aplicar as cores e a fonte da marca no `index.html` — dono: IA 2
2. Fazer o botão abrir o WhatsApp com o serviço escolhido já escrito na mensagem — dono: IA 2
3. Testar no celular e mandar print pra dona — dono: IA 2
4. Publicar — dono: dona do salão

## 5. Regras que não mudam
- O texto de `texto-aprovado.md` vai igual, palavra por palavra.
- Preços só de `servicos.md`. Nada inventado.
- Nada vai ao ar sem OK da dona.

## 6. Critério de pronto
- Abre no celular sem rolagem lateral.
- Cada serviço, ao ser escolhido, abre o WhatsApp com a mensagem certa.
- A dona viu o print e respondeu "aprovado".

## 7. Retorno
- **Fiz:** itens 1 a 3 da seção 3.
- **Está em:** pasta `pagina/`.
- **Ficou pendente:** itens 1 a 4 da seção 4.
- **Precisa de decisão:** qual número de WhatsApp vai no botão, o pessoal ou o do salão.
