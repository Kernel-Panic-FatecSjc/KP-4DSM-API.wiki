# Integração contínua

CI é a prática de integrar o código de todo mundo na trunk com frequência, idealmente várias vezes por dia, com validação automática a cada integração. Não é o nome da ferramenta de pipeline: é a prática.

## Nesta seção

- [[O que é CI de verdade (e o que não é)|Dev-O-que-e-CI-de-verdade-e-o-que-nao-e]]
- [[Por que saímos de feature branch|Dev-Por-que-saimos-de-feature-branch]]
- [[Integrar na main todo dia|Dev-Integrar-na-main-todo-dia]]
- [[Build auto-testável|Dev-Build-auto-testavel]]
- [[Build de dez minutos|Dev-Build-de-dez-minutos]]
- [[Build quebrado é prioridade zero|Dev-Build-quebrado-e-prioridade-zero]]
- [[Conflitos semânticos: o que o merge não pega|Dev-Conflitos-semanticos-o-que-o-merge-nao-pega]]

Ver também [[Trunk-based|Dev-Trunk-based]]: CI de verdade praticamente exige trunk-based, e vice-versa.

## O problema que a prática resolve

Integração é trabalho, e esse trabalho não desaparece: ele é feito agora, em pequenas doses, ou depois, tudo de uma vez. A diferença é que o custo do "depois" cresce de forma desproporcional ao tempo de espera, e chega imprevisível — sempre no pior momento.

Integrar todo dia não é disciplina pela disciplina. É trocar um risco grande, raro e difícil de estimar por um custo pequeno, frequente e previsível.

## As peças se sustentam mutuamente

Nenhuma das práticas desta seção funciona isolada:

- Integrar todo dia só é seguro se o build for confiável
- O build só é executado a cada commit se for rápido
- O build rápido só tem valor se o vermelho for tratado na hora
- Tratar o vermelho na hora só é viável se cada commit for pequeno

Quando uma dessas peças falha, as outras degradam em sequência. Build lento leva a integrar menos; integrar menos leva a commits grandes; commits grandes tornam a quebra mais difícil de diagnosticar; e a essa altura o time já voltou ao modelo anterior sem ter decidido nada.

## Como saber se está funcionando

Não é pela existência do pipeline. Os sinais são comportamentais: com que frequência o código chega à main, quanto tempo ela passa vermelha, se alguém hesita antes de empurrar.

Ver [[Métricas e indicadores|Agil-Metricas-e-indicadores]] e, se o time ainda está em transição, [[Migração: de feature branch para trunk|Dev-Migracao-de-feature-branch-para-trunk]].

## Base

A referência desta seção é o artigo *Continuous Integration*, de Martin Fowler, e a taxonomia de branches vem de *Patterns for Managing Source Code Branches*, do mesmo autor.

---

[[Voltar: Processos|Dev-Processos]] | [[Inicio|Home]]