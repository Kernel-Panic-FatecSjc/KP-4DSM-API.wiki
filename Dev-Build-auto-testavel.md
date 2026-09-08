# Build auto-testável

Um build auto-testável roda sozinho, sem intervenção manual, e retorna um veredito claro: passou ou falhou. Se validar exige alguém clicando em telas, não é auto-testável e não escala.

## Requisitos

- Todo commit dispara o build automaticamente no [[Pipeline CI/CD|Dev-Pipeline-CI-CD]]
- O build inclui os testes definidos na [[Estratégia de testes automatizados|Dev-Estrategia-de-testes-automatizados]]
- O resultado é binário e visível para o time inteiro. Não existe "passou, mas com umas falhas que a gente ignora"
- Qualquer pessoa consegue rodar o mesmo build na própria máquina, com um comando
- O build é determinístico: mesma entrada, mesmo resultado, independentemente de horário, ordem de execução ou de quem executou

## Testes flaky

Teste que falha de forma intermitente, sem mudança real no código, é bug de prioridade alta, não inconveniente. O dano não é a falha em si, é o que ela ensina: depois de algumas vezes, o time passa a reexecutar o build por reflexo, e uma falha verdadeira vira mais uma que "deve ser aquele teste chato de novo".

Quando um teste flaky aparece, as opções são consertar ou remover, com prazo. Deixá-lo marcado como conhecido e continuar convivendo é a pior das três, porque mantém o ruído e ainda dá a impressão de que o problema foi tratado.

## Confiança é o que se está construindo

O objetivo não é ter testes, é poder acreditar no verde. Um build que passa e mesmo assim exige verificação manual antes do deploy não cumpriu sua função; um build que falha e ninguém investiga também não.

O critério prático: quando o build está verde, alguém tem coragem de liberar para produção sem checar mais nada? Se a resposta for não, vale descobrir o que está faltando — cobertura de algum caminho crítico, ambiente diferente demais, ou testes que verificam execução em vez de comportamento.

## Por que isso é a base de tudo

Sem build auto-testável não existe [[Integração contínua|Dev-Integracao-continua]] de verdade. Não há como saber se um commit quebrou algo sem alguém validar manualmente, e isso inviabiliza integrar todos os dias.

Também é pré-requisito do [[Trunk-based|Dev-Trunk-based]]: com todo mundo commitando na main, o build é a única barreira entre um erro e o trabalho de todos os outros.

---

[[Voltar: Integração contínua|Dev-Integracao-continua]] | [[Inicio|Home]]