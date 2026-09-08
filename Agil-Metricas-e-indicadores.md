# Métricas e indicadores

Métricas de processo existem para o time enxergar o próprio funcionamento, não para virar meta de performance individual. Usadas fora desse espírito, elas incentivam manipulação do número em vez de melhoria real.

## Indicadores comuns

- [[Burndown|Agil-Burndown]]: progresso do ciclo atual
- Taxa de retrabalho: histórias reabertas depois de terem sido dadas como prontas
- Frequência de integração: com que regularidade o código chega à main. Ver [[Integrar na main todo dia|Dev-Integracao-continua-Integrar-na-main-todo-dia]]
- Tempo de build: quanto o pipeline demora do commit ao verde. Ver [[Build de dez minutos|Dev-Integracao-continua-Build-de-dez-minutos]]
- Tempo de build quebrado: quanto tempo a main fica vermelha por vez

Os três últimos importam mais agora do que importavam sob feature branch. São eles que mostram se a integração contínua está de fato acontecendo, e não apenas se o processo foi anunciado. Ver [[Migração: de feature branch para trunk|Dev-Migracao-de-feature-branch-para-trunk]].

## Como usar

Métricas servem principalmente para a [[Retrospectiva|Agil-Retrospectiva]]. "Nosso lead time subiu, por quê?" é uma pergunta útil; "fulano entregou menos pontos este mês" não é. Prefira olhar a tendência ao longo de vários ciclos, em vez de reagir a um ciclo fora da curva.

Métrica não explica nada sozinha, ela indica onde perguntar. O número aponta o lugar; a conversa descobre a causa.

## Métrica que vira meta

Quando um indicador passa a ser cobrado, o time aprende a produzir o número em vez do resultado. Cobrar velocity produz inflação de pontos; cobrar cobertura de testes produz teste que executa código sem verificar nada; cobrar tempo de review produz aprovação sem leitura.

Nenhum desses casos envolve má-fé. É o comportamento previsível de quem é medido, e o único jeito de evitá-lo é não transformar a métrica em meta.

## Quantas acompanhar

Poucas. Uma lista grande de indicadores é abandonada em duas semanas ou vira relatório que ninguém lê. Escolha os que respondem a uma dúvida atual do time e descarte o resto — o conjunto certo muda com o tempo, e isso é esperado.

<!-- DEFINIR: quais indicadores o time acompanha hoje, e onde eles ficam visíveis? -->

---

[[Voltar: Metodologia ágil|Metodologia-agil]] | [[Inicio|Home]]