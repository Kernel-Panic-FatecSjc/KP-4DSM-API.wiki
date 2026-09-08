# Code review

Toda mudança passa por revisão de outra pessoa antes de ser considerada pronta, inclusive em fluxo trunk-based. O que muda é a forma: ver [[Code review sem PR longo|Dev-Code-review-sem-PR-longo]] para as técnicas que mantêm isso rápido.

Esta página descreve onde o review entra no ciclo e o que se observa nele. A escolha entre pair, PR curto e review pós-merge está na outra.

## O que o revisor observa

- O código faz o que a história pede, nem mais nem menos
- Legibilidade e nomes claros. O revisor deveria entender sem precisar perguntar o óbvio
- Cobertura de teste condizente com o risco da mudança
- Nada que viole o que está em [[Padrões de código e convenções|Dev-Padroes-de-codigo-e-convencoes]]
- Segurança básica: segredo não commitado, entrada não confiável validada. Ver [[Segurança e gestão de segredos|Dev-Seguranca-e-gestao-de-segredos]]
- Referência ao item de origem na mensagem de commit. Ver [[Padrão de commit|Dev-Padrao-de-commit]]

## Como revisar bem

Separe o que bloqueia — correção, segurança, quebra de contrato — do que é sugestão de estilo. Aprovar com ressalva menor é melhor do que travar uma mudança pequena por preferência pessoal, e é isso que sustenta o [[PR de vida curta (horas, não dias)|Dev-PR-de-vida-curta-horas-nao-dias]].

Quando a observação for preferência, diga que é preferência. Quem escreveu decide.

## Quando o review chega grande demais

Mudança que não cabe em uma sessão de leitura atenta não vai ser revisada de verdade, vai ser aprovada. Nesse caso, o problema aconteceu antes: a mudança deveria ter chegado em pedaços.

Devolver pedindo divisão custa caro depois de pronto, então vale combinar a fatia antes de começar. Ver [[Análise e design técnico|Dev-Analise-e-design-tecnico]].

---

[[Voltar: Etapas|Dev-Etapas]] | [[Inicio|Home]]