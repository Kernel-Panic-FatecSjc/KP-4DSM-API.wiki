# Por que saímos de feature branch

## Os problemas que o modelo trazia

- **Merge tardio e doloroso**: quanto mais tempo uma branch vive isolada, mais ela diverge da main, e maior o conflito quando enfim é integrada
- **Conflitos semânticos escondidos**: o Git resolve conflito de texto, mas duas branches podem alterar comportamentos que colidem sem gerar conflito algum. Ver [[Conflitos semânticos: o que o merge não pega|Dev-Conflitos-semanticos-o-que-o-merge-nao-pega]]
- **Feedback tardio**: o problema de integração só aparecia no fim da feature, quando já era caro corrigir
- **PRs gigantes**: branch longa gera PR grande, difícil de revisar de verdade. Ver [[PR de vida curta (horas, não dias)|Dev-PR-de-vida-curta-horas-nao-dias]]
- **Falsa sensação de isolamento**: trabalhar isolado não protege ninguém, só adia o encontro com o resto do código
- **Custo imprevisível**: o esforço de integração não aparece na estimativa e chega concentrado no fim, que é quando o prazo já está apertado

## O que o modelo tinha de bom

Vale reconhecer o que se perde, porque é isso que a nova prática precisa substituir.

A branch dava liberdade para experimentar sem afetar ninguém, e servia de portão natural: nada entrava na main sem passar por revisão e por um pipeline verde.

Sob trunk-based, a liberdade de experimentar vira commit local e branch curta ocasional; o portão vira [[Build auto-testável|Dev-Build-auto-testavel]] e revisão rápida. Se esses substitutos não existirem, a mudança é perda líquida — por isso a ordem dos [[Pré-requisitos técnicos|Dev-Pre-requisitos-tecnicos]] importa.

## O problema não era a branch

Era o tempo que ela vivia. Branch de duas horas não causa nenhum dos problemas acima; branch de duas semanas causa todos.

Isso explica por que [[Quando ainda cabe uma branch curta|Dev-Quando-ainda-cabe-uma-branch-curta]] não é contradição, e dá o critério para casos duvidosos: a pergunta é sempre quanto tempo o código fica fora da main, não se existe branch.

## O que fizemos no lugar

Adotamos [[Trunk-based|Dev-Trunk-based]]: commits pequenos, integrados direto na trunk, com [[Feature toggles|Dev-Feature-toggles]] para esconder o trabalho incompleto. Quem estiver migrando um fluxo antigo, ver [[Migração: de feature branch para trunk|Dev-Migracao-de-feature-branch-para-trunk]].

---

[[Voltar: Integração contínua|Dev-Integracao-continua]] | [[Inicio|Home]]