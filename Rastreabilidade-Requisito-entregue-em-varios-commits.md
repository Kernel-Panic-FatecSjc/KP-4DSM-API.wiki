# Requisito entregue em vários commits

Em trunk-based, é normal (e desejável) que uma história grande seja implementada em vários [[Commits pequenos e frequentes|Dev-Commits-pequenos-e-frequentes]] ao longo de dias, em vez de um commit único no fim.

## Como manter a rastreabilidade nesse cenário

- Todos os commits referenciam o mesmo ID de história (veja [[Commit pequeno com um requisito só|Rastreabilidade-Commit-pequeno-com-um-requisito-so]])
- A [[Matriz de rastreabilidade|Rastreabilidade-Matriz-de-rastreabilidade]] agrupa todos eles sob a mesma linha do requisito
- O commit "final" que efetivamente liga tudo — o [[Keystone interface|Dev-Keystone-interface]] — é identificável como tal, para saber quando a história realmente ficou completa

## Diferença para "requisito órfão"

Vários commits para um requisito é normal; commits sem nenhum requisito associado é o problema — veja [[Requisito órfão e código órfão|Rastreabilidade-Requisito-orfao-e-codigo-orfao]].

---

[[Voltar: Rastreabilidade sob trunk-based|Rastreabilidade-Rastreabilidade-sob-trunk-based]] | [[Inicio|Home]]
