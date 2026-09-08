# Checklist de rastreabilidade na DoD

A forma mais eficaz de manter a cadeia íntegra é verificar cada elo no mesmo momento em que a história é dada como pronta — como parte da [[Definition of Done|Agil-Definition-of-Done]], não como auditoria separada depois.

## Itens a adicionar na DoD

- [ ] Todos os commits relacionados referenciam o ID da história, conforme [[Padrão de commit|Dev-Padrao-de-commit]]
- [ ] O PR está linkado à história/requisito de origem
- [ ] Existe teste automatizado cobrindo os [[Critérios de aceite|Agil-Criterios-de-aceite]]
- [ ] Se há [[Feature toggle|Dev-Feature-toggles]] envolvida, ela está vinculada ao requisito (veja [[Feature toggle vinculada ao requisito|Rastreabilidade-Feature-toggle-vinculada-ao-requisito]])
- [ ] Se a mudança gerou ADR, ele está registrado (veja [[Decisões de arquitetura (ADRs)|Dev-Decisoes-de-arquitetura-ADRs]])

## Por que isso é mais barato aqui do que depois

Verificar no momento custa segundos, porque tudo ainda está fresco na memória de quem implementou. Reconstruir depois, numa auditoria ou investigação, custa muito mais.

---

[[Voltar: Verificação e auditoria|Rastreabilidade-Verificacao-e-auditoria]] | [[Inicio|Home]]
