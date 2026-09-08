# Revisão periódica da matriz

Mesmo com o [[Checklist de rastreabilidade na DoD|Rastreabilidade-Checklist-de-rastreabilidade-na-DoD]] em uso, vale revisar a [[Matriz de rastreabilidade|Rastreabilidade-Matriz-de-rastreabilidade]] como um todo periodicamente — problemas sistêmicos só aparecem olhando o conjunto.

## O que verificar na revisão

- Requisitos sem história, história sem commit, commit sem teste — veja [[Requisito órfão e código órfão|Rastreabilidade-Requisito-orfao-e-codigo-orfao]]
- [[Feature toggles|Dev-Feature-toggles]] antigas ainda ativas sem justificativa clara
- Requisitos concluídos há muito tempo sem release associada — sinal de trabalho pronto mas nunca liberado

## Frequência sugerida

Trimestral costuma ser suficiente para times sem exigência formal de auditoria; mensal ou por release, para times sob [[Auditoria e conformidade|Rastreabilidade-Auditoria-e-conformidade]] mais rígida. Se a [[Geração de relatório de cobertura de requisito|Rastreabilidade-Geracao-de-relatorio-de-cobertura-de-requisito]] está automatizada, essa revisão fica muito mais rápida — é questão de rodar o relatório e olhar as exceções.

---

[[Voltar: Verificação e auditoria|Rastreabilidade-Verificacao-e-auditoria]] | [[Inicio|Home]]
