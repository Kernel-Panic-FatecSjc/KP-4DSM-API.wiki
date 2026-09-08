# Requisito órfão e código órfão

Dois lados do mesmo problema: elos quebrados na [[Cadeia de rastreabilidade|Rastreabilidade-Cadeia-de-rastreabilidade]].

## Requisito órfão

Um requisito registrado que nunca gerou história, ou cuja história nunca gerou commit. Geralmente significa: trabalho esquecido no backlog, ou trabalho feito informalmente sem passar pelo [[Fluxo agil|Agil-Fluxo-agil]].

## Código órfão

Código em produção sem nenhum requisito/história rastreável por trás. Costuma vir de duas origens: mudança feita fora do processo normal (via [[Review pós-merge|Dev-Review-pos-merge]] sem registro, ou hotfix sem retroagir a referência), ou funcionalidade cujo requisito original já não é mais relevante, mas o código nunca foi removido.

## O que fazer ao encontrar um

- Requisito órfão: descartar formalmente se não é mais relevante, ou retomar no fluxo normal se ainda é
- Código órfão: investigar se ainda está em uso (veja [[Observabilidade e logs|Dev-Observabilidade-e-logs]]); se não estiver, remover é melhor que manter — código sem dono nem propósito registrado é [[Gestão de dívida técnica|Dev-Gestao-de-divida-tecnica]] silenciosa

---

[[Voltar: Verificação e auditoria|Rastreabilidade-Verificacao-e-auditoria]] | [[Inicio|Home]]
