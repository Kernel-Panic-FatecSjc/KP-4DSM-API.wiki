# Migração: de feature branch para trunk

Migrar um time inteiro de feature branch para [[Trunk-based|Dev-Trunk-based]] é mudança de hábito, não de configuração do Git. Vale planejar em etapas, em vez de decretar de um dia para o outro.

## Nesta seção

- [[Diagnóstico do fluxo atual|Dev-Diagnostico-do-fluxo-atual]]
- [[Pré-requisitos técnicos|Dev-Pre-requisitos-tecnicos]]
- [[Plano de transição por etapas|Dev-Plano-de-transicao-por-etapas]]
- [[Métricas de acompanhamento|Dev-Metricas-de-acompanhamento]]

## O que estamos mudando, e por quê

O objetivo não é abandonar branches, é reduzir o tempo entre escrever código e integrá-lo ao trabalho de todos. Branch longa é o mecanismo que produz esse atraso, e por isso ela sai; mas a mudança que interessa é de lote grande para lote pequeno.

Isso importa na hora de decidir casos duvidosos: a pergunta é sempre se a alternativa mantém o lote pequeno, não se ela usa ou não uma branch. Ver [[Por que saímos de feature branch|Dev-Por-que-saimos-de-feature-branch]].

## A ordem importa

Adotar trunk-based antes de ter build confiável e deploy automatizado não acelera nada: apenas remove a rede de proteção que a branch oferecia. A sequência que funciona é pré-requisito técnico, depois mudança de hábito, e não o contrário.

Se for preciso escolher por onde começar, comece pelo que já dói hoje. Melhorar a suíte e o pipeline traz benefício mesmo que a migração pare no meio.

## Não é decisão de uma pessoa

O time inteiro precisa entender o motivo, não apenas receber a instrução. Quem não concorda tende a manter o fluxo antigo de forma silenciosa — uma branch aqui, um PR de três dias ali — e o resultado é um híbrido que tem as desvantagens dos dois modelos.

Vale começar pelas objeções. Elas costumam ser específicas e legítimas, e boa parte delas se resolve com pré-requisito atendido em vez de argumento.

## Reversão silenciosa

O risco maior não é o time decidir voltar atrás, é voltar sem decidir. Isso acontece por acúmulo de exceções: uma mudança grande demais, uma semana corrida, um caso que "era diferente".

Por isso os primeiros ciclos precisam de acompanhamento explícito na [[Retrospectiva|Agil-Retrospectiva]] e das [[Métricas de acompanhamento|Dev-Metricas-de-acompanhamento]]. Se a decisão for realmente reverter, que seja uma decisão.

## Quanto tempo leva

Semanas a meses, dependendo de quanto dos pré-requisitos já existe. Times com boa suíte e deploy automatizado migram rápido; a maior parte do tempo, na prática, é gasta construindo o que faltava.

Nos primeiros ciclos é normal a sensação de que ficou pior. Ver [[Métricas de acompanhamento|Dev-Metricas-de-acompanhamento]] para o que esperar.

---

[[Voltar: Processos|Dev-Processos]] | [[Inicio|Home]]