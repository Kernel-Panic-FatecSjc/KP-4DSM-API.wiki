# Métricas de acompanhamento

Compare estas métricas com o [[Diagnóstico do fluxo atual|Dev-Diagnostico-do-fluxo-atual]] feito antes de começar, para saber se a migração está funcionando de fato.

## O que acompanhar

- Frequência de integração: quantas vezes por dia o código chega à main
- Tempo médio de vida de uma branch ou PR até o merge
- Frequência de conflito de merge doloroso, que deve cair
- Tempo do build, dentro da meta de [[Build de dez minutos|Dev-Build-de-dez-minutos]]
- Frequência de trunk quebrada e quanto tempo ela fica vermelha por vez. Ver [[Build quebrado é prioridade zero|Dev-Build-quebrado-e-prioridade-zero]]
- Quantidade de feature toggles ativas e há quanto tempo. Toggle antiga é sinal de alerta. Ver [[Feature toggles|Dev-Feature-toggles]]
- Tempo entre o código ficar pronto e chegar a produção

## A métrica que resume tudo

Se for para acompanhar apenas uma, acompanhe a frequência de integração. Ela é o objetivo direto da mudança, e quase todas as outras existem para explicar por que ela não está subindo.

Branch de vida longa, build lento e review demorado são causas; a frequência é o efeito que interessa.

## O que vai piorar no começo

Alguns números pioram antes de melhorar, e isso é esperado:

- A main quebra mais, porque há mais integrações e o time ainda está se ajustando
- O tempo de build pode subir, quando testes que faltavam começam a ser escritos
- A sensação de velocidade cai, porque o trabalho aparece mais cedo e mais fragmentado

Nenhum desses é motivo para reverter nas primeiras semanas. O sinal de problema real é a frequência de integração não subir depois de um ou dois meses: aí o obstáculo é outro, e vale voltar ao diagnóstico.

## Cuidado com a métrica virando meta

Frequência de integração é fácil de manipular: basta quebrar commits sem critério. Se ela virar cobrança, o número sobe e nada melhora.

O propósito é responder se a mudança está funcionando, não avaliar pessoas. Ver [[Métricas e indicadores|Agil-Metricas-e-indicadores]].

## Como usar

Leve essas métricas à [[Retrospectiva|Agil-Retrospectiva]] periodicamente durante a migração. Piora temporária no início é esperada; o que importa é a tendência ao longo de semanas, não um ponto fora da curva.

Quando os números estabilizarem em patamar saudável, a maior parte disto deixa de ser acompanhamento de migração e vira métrica de rotina. A lista pode encolher.

---

[[Voltar: Migração: de feature branch para trunk|Dev-Migracao-de-feature-branch-para-trunk]] | [[Inicio|Home]]