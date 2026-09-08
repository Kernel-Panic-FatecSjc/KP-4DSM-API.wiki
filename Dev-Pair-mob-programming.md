# Pair / mob programming

Duas pessoas (pair) ou mais (mob) escrevendo código juntas, em tempo real. A revisão acontece durante a escrita, e não depois, o que permite integrar direto na trunk sem esperar aprovação assíncrona.

## Quando vale a pena

- Problema com alta incerteza técnica, em que discutir junto evita retrabalho
- Onboarding de alguém novo no time ou em uma parte desconhecida do código. Ver [[Primeira tarefa: passo a passo|Onboarding-Primeira-tarefa-passo-a-passo]]
- Mudança de alto risco, em que o custo de um erro supera o de ocupar duas pessoas
- Área que só uma pessoa conhece, para que deixe de ser só uma
- Trabalho que travou: uma segunda pessoa costuma custar menos que mais uma hora sozinho

## Como funciona na prática

Uma pessoa escreve, a outra acompanha pensando um passo à frente: o caso não tratado, o nome melhor, o teste que falta. Os papéis se alternam com frequência — quem só assiste desliga em pouco tempo.

Sessões precisam de pausa. Duas ou três horas rendem; um dia inteiro cansa mais do que produz, e a atenção é justamente o que a técnica exige.

No mob, alguém precisa manter o ritmo, senão a sessão vira discussão de arquitetura com plateia.

## Isto substitui o review?

Sim, para o que foi escrito em conjunto: duas pessoas já olharam o código enquanto ele nascia, e exigir um terceiro revisor depois é redundância. Ver [[Code review sem PR longo|Dev-Code-review-sem-PR-longo]].

Vale combinar isso explicitamente com o time. Sem acordo, o commit fica esperando aprovação de alguém que não participou, e o benefício de integrar rápido se perde.

## Cuidados

Não é o modelo padrão para todo o trabalho. Pair o tempo todo reduz a capacidade paralela do time e cansa; use de forma direcionada, e não como substituto geral do [[Code review|Dev-Code-review]].

Também não é sessão de vigilância. Se uma pessoa dita e a outra digita, não há revisão acontecendo — há duas pessoas ocupadas produzindo o trabalho de uma.

Diferença grande de experiência exige atenção: sem cuidado, vira aula em que a pessoa mais júnior observa em silêncio. Deixar quem tem menos prática no teclado a maior parte do tempo costuma resolver.

---

[[Voltar: Code review sem PR longo|Dev-Code-review-sem-PR-longo]] | [[Inicio|Home]]