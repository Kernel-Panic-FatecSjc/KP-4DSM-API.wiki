# Ciclo Agil

Como o trabalho técnico se encaixa dentro do ciclo definido pela [[Metodologia ágil|Metodologia-agil]]. Quando esta página começa, a história já está Ready — ver [[Definition of Ready|Agil-Definition-of-Ready]] — e o time já se comprometeu com ela no [[Planning|Agil-Planning]]. Daqui em diante é trabalho técnico.

## Dois ritmos diferentes

O ciclo de planejamento e o fluxo técnico não têm a mesma cadência, e isso é intencional.

O ciclo dá o ritmo de planejamento e conversa com o negócio: o que entra, o que foi entregue, o que ajustar. Dura semanas.

O fluxo técnico dentro de uma história é curto: análise rápida, implementação em commits pequenos, integração na trunk várias vezes ao dia. Dura horas.

Confundir os dois produz o erro clássico de segurar código para "entregar no fim da sprint". Sob [[Trunk-based|Dev-Trunk-based]], não há motivo para esperar: o commit vai para a main quando está pronto e passando, e o ciclo continua servindo apenas de moldura de planejamento.

## O percurso de uma história

1. [[Análise e design técnico|Dev-Analise-e-design-tecnico]]: entender o impacto e escolher a estratégia de integração
2. [[Implementação|Dev-Implementacao]]: commits pequenos, cada um deixando a main funcionando
3. [[Code review|Dev-Code-review]]: em par, ou em PR de vida curta
4. [[Testes|Dev-Testes]]: automatizados junto com o código, não depois
5. [[Homologação|Dev-Homologacao]]: quando o risco justificar
6. [[Deploy|Dev-Deploy]]: consequência do build verde, não evento à parte

A lista é sequência lógica, não fases estanques. Numa história pequena, os cinco primeiros passos acontecem no mesmo dia, e a análise pode levar dois minutos.

## Sinais de que o ciclo técnico está longo demais

- Código em andamento que não chega à main no mesmo dia
- História que só sai do "em progresso" no último dia do ciclo
- Deploy concentrado no fim, em vez de distribuído ao longo das semanas

Qualquer um dos três indica que o lote voltou a crescer, mesmo com a main compartilhada. Ver [[Integrar na main todo dia|Dev-Integracao-continua-Integrar-na-main-todo-dia]] e [[Burndown|Agil-Burndown]].

## Se o time ainda está migrando

Ver [[Migração: de feature branch para trunk|Dev-Migracao-de-feature-branch-para-trunk]]. Nos primeiros ciclos é normal que o fluxo técnico ainda siga o formato antigo, com a entrega concentrada no fim, e a mudança acontece aos poucos.

---

[[Voltar: Etapas|Dev-Etapas]] | [[Inicio|Home]]