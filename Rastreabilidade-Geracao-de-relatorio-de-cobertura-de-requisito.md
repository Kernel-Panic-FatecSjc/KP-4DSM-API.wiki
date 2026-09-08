# Geração de relatório de cobertura de requisito

Relatório que mostra, para cada requisito, se ele tem história, commit, PR e teste associados — essencialmente a [[Matriz de rastreabilidade|Rastreabilidade-Matriz-de-rastreabilidade]] gerada automaticamente em vez de mantida manualmente.

## Como gerar

Se os IDs estão consistentes em todo o fluxo (veja [[Identificadores e nomenclatura|Rastreabilidade-Identificadores-e-nomenclatura]]), um script simples pode cruzar: lista de requisitos do board, commits/PRs que os referenciam, e resultado de teste do [[Pipeline CI/CD|Dev-Pipeline-CI-CD]] associado. O resultado aponta requisitos sem cobertura completa — sem história, sem commit, ou sem teste correspondente.

## Quando rodar

Periodicamente (ex.: antes de cada release) ou sob demanda para auditoria. Não precisa ser tempo real — o valor está em detectar elos quebrados antes que virem problema, não em monitorar continuamente.

---

[[Voltar: Ferramentas e automação|Rastreabilidade-Ferramentas-e-automacao]] | [[Inicio|Home]]
