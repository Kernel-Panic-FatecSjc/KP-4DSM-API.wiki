# Vínculo com o item no board

O board de gestão (onde a história vive durante o [[Fluxo agil|Agil-Fluxo-agil]]) é a fonte de verdade sobre status e prioridade. O código precisa apontar de volta para lá, não duplicar essa informação.

## Como manter o vínculo

- O ID do item do board aparece no commit e no PR, nunca só no board isoladamente
- O board, por sua vez, referencia o PR/commit relacionado — vínculo em mão dupla
- Quando o board é migrado ou reestruturado, os IDs antigos precisam continuar rastreáveis, mesmo que só como redirecionamento/registro histórico

## Ferramentas

Muitas integrações entre board e repositório fazem esse vínculo automaticamente ao detectar o ID na mensagem de commit ou no PR — veja [[Vínculo automático board ↔ repositório|Rastreabilidade-Vinculo-automatico-board-repositorio]].

---

[[Voltar: Identificadores e nomenclatura|Rastreabilidade-Identificadores-e-nomenclatura]] | [[Inicio|Home]]
