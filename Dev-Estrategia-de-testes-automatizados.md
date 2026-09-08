# Estratégia de testes automatizados

Testes automatizados são o que torna possível ter um [[Build auto-testável|Dev-Build-auto-testavel]] e, por consequência, [[Integração contínua|Dev-Integracao-continua]] de verdade.

## Nesta seção

- [[Pirâmide de testes|Dev-Piramide-de-testes]]
- [[Testes que rodam no pre-commit|Dev-Testes-que-rodam-no-pre-commit]]
- [[Suíte de commit vs. suíte noturna|Dev-Suite-de-commit-vs-suite-noturna]]

## Princípio geral

Cada critério de aceite deveria ter um teste correspondente. Ver [[Critérios de aceite|Agil-Criterios-de-aceite]].

A cobertura existe para dar confiança de integrar rápido, não para bater porcentagem. Cobertura de 100% com testes ruins vale menos que 70% com testes que realmente pegam regressão.

## Teste bom verifica comportamento

Teste que executa o código sem afirmar nada sobre o resultado infla a métrica e não protege ninguém. O que importa é o que o teste garante quando passa, e o que ele denuncia quando falha.

Um critério prático: quebre o comportamento de propósito e veja se algum teste falha. Se nenhum falhar, a cobertura daquele trecho é decorativa.

## Teste acoplado à implementação atrapalha

Teste que conhece detalhe interno — ordem de chamadas, estrutura privada, nome de método intermediário — quebra a cada refatoração, mesmo quando o comportamento não muda. O time aprende que mudar código dá trabalho de arrumar teste, e passa a evitar refatorar.

Isso é especialmente caro sob trunk-based, em que a integração frequente depende de mudanças pequenas e seguras. Suíte frágil transforma cada mudança em negociação com os testes.

## Escrever junto, não depois

O teste faz parte da entrega e vai no mesmo commit, ou muito perto dele. Deixado para o fim, ele não é escrito: vira item de dívida que compete com trabalho novo, e perde.

Isso está na [[Definition of Done|Agil-Definition-of-Done]] justamente para não depender de disciplina individual.

## Quando um bug escapa

Bug que chegou a produção passou por uma lacuna na suíte. O reflexo útil é escrever primeiro o teste que reproduz a falha, ver esse teste falhar e só então corrigir.

Além de garantir que a correção funciona, isso impede a volta do mesmo problema e melhora a suíte no ponto em que ela comprovadamente estava fraca. Ver [[Gestão de bugs e hotfix|Dev-Gestao-de-bugs-e-hotfix]].

## O que não automatizar

Nem tudo compensa. Fluxo que muda toda semana, verificação visual de layout e exploração de usabilidade costumam custar mais em manutenção do que entregam em proteção. Ver [[QA|Agil-QA]].

O critério é o mesmo de sempre: quanto custa manter esse teste, comparado ao prejuízo de o problema passar despercebido.

---

[[Voltar: Processos|Dev-Processos]] | [[Inicio|Home]]