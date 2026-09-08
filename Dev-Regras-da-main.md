# Regras da main

A trunk é compartilhada por todo mundo, e as regras existem para que ela fique sempre em estado confiável.

## A regra que resume as outras

A main está sempre liberável. Em qualquer momento, o commit mais recente pode ir para produção sem checagem adicional.

Isso é o que sustenta o resto do modelo. Sem essa garantia, não há deploy contínuo, o hotfix precisa de branch própria e cada liberação volta a exigir verificação manual.

## Regras

1. A main nunca fica com o [[Build auto-testável|Dev-Build-auto-testavel]] quebrado. Se quebrar, vira [[Build quebrado é prioridade zero|Dev-Build-quebrado-e-prioridade-zero]]
2. Todo commit passa por revisão, seja por [[Pull request: abertura e aprovação|Dev-Pull-request-abertura-e-aprovacao]], por [[Pair / mob programming|Dev-Pair-mob-programming]] ou por [[Review pós-merge|Dev-Review-pos-merge]] nos casos previstos
3. Funcionalidade incompleta não fica visível ao usuário final. Use [[Feature toggles|Dev-Feature-toggles]]
4. Ninguém faz `push --force` na main
5. Reverter commit problemático é opção válida e rápida, melhor que deixar a main instável tentando corrigir ao vivo
6. O histórico da main é público e permanente: nada de reescrever o que já foi empurrado

## O que a main não é

Não é branch de trabalho pessoal, nem depósito de código que "depois eu arrumo". Cada commit ali é assumido pelo time inteiro. Ver [[Dev Team|Agil-Dev-Team]].

Também não é lugar de commit de conveniência com mensagem vazia. O histórico é a documentação de como o sistema chegou ao estado atual. Ver [[Padrão de commit|Dev-Padrao-de-commit]].

## Consequência prática

As regras só funcionam se o time confiar nelas de fato. Quando alguém contorna a revisão porque a mudança era pequena, a trunk deixa de ser confiável para todo mundo, não apenas para quem pulou a etapa.

O custo não é o bug daquela vez. É que, a partir dali, ninguém mais sabe se o verde significa revisado, e a próxima pessoa a ter pressa terá um precedente.

## Proteção automática

<!-- DEFINIR: quais regras estão configuradas como proteção de branch no repositório -->

Regra que depende de disciplina decai; regra configurada no repositório não. Vale automatizar pelo menos o bloqueio de force push e o impedimento de merge com pipeline vermelho.

Cuidado ao adicionar proteção além disso. Cada exigência nova vira espera, e espera vira lote. Ver [[Pipeline CI/CD|Dev-Pipeline-CI-CD]].

---

[[Voltar: Trunk-based|Dev-Trunk-based]] | [[Inicio|Home]]