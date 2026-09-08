# Review pós-merge

Para mudanças de risco muito baixo, o commit é integrado direto na trunk e revisado logo em seguida, em vez de esperar aprovação antes de integrar. Prioriza a velocidade de integração sobre o portão prévio.

## Quando é aceitável

- Correção trivial e óbvia: erro de digitação, ajuste de log, atualização menor de dependência
- O autor tem contexto alto naquela área e a confiança do time
- Reverter, se algo estiver errado, é rápido e barato

## Quando não usar

Mudança que afete comportamento visível ao usuário, dado sensível, segurança — ver [[Segurança e gestão de segredos|Dev-Seguranca-e-gestao-de-segredos]] — ou contrato entre times. Esses casos passam por [[PR de vida curta (horas, não dias)|Dev-PR-de-vida-curta-horas-nao-dias]] antes de integrar.

Também não se aplica a quem está chegando ao time ou àquela parte do código. Confiança na área é pré-requisito, não formalidade.

## Responsabilidade do autor

Quem usa review pós-merge assume o compromisso de reverter o próprio commit rapidamente, se o revisor apontar problema depois. Não é menos revisão, é revisão reordenada.

O build continua sendo condição, não exceção: o commit vai para a main verde. Ver [[Build auto-testável|Dev-Build-auto-testavel]].

## A revisão precisa realmente acontecer

Este é o ponto em que a prática falha. Uma vez integrado, o commit funciona, e a revisão perde urgência — o "logo depois" vira nunca.

Combine como isso é garantido: alguém marcado no momento do commit, revisão dos commits do dia em horário fixo, ou o que funcionar para o time. Sem mecanismo, isto deixa de ser review pós-merge e passa a ser ausência de review, com outro nome.

<!-- DEFINIR: como o time garante que os commits pós-merge são revisados, e em que prazo -->

## Quando o revisor aponta problema

Corrigir em novo commit costuma ser melhor que reverter, desde que a correção seja pequena e imediata. Reverter faz sentido quando o problema é estrutural ou quando a correção não sai na hora.

Nos dois casos, resolver vem antes de começar coisa nova. Comentário pós-merge que fica esperando é pior que PR parado, porque o código já está em produção.

## Não deve virar o padrão

O modelo comum do time continua sendo revisão antes de integrar. O pós-merge é atalho para casos específicos, e o sinal de desvio é simples: se a maioria dos commits está indo por aqui, a régua do "risco muito baixo" foi afrouxando.

Se o motivo for demora crônica na revisão, o problema é outro, e a solução é [[Pair / mob programming|Dev-Pair-mob-programming]] ou reduzir o tamanho das mudanças — não dispensar o review. Ver [[Code review sem PR longo|Dev-Code-review-sem-PR-longo]].

---

[[Voltar: Code review sem PR longo|Dev-Code-review-sem-PR-longo]] | [[Inicio|Home]]