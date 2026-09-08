# Burndown

Gráfico que mostra o trabalho restante, em pontos ou em itens, ao longo dos dias do ciclo atual, comparado com a linha ideal de progresso.

## Como ler

- **Linha real acima da ideal**: o time está atrasado em relação ao planejado. Vale investigar impedimentos na próxima [[Daily|Agil-Daily]].
- **Linha real abaixo da ideal**: o time está adiantado, ou o ciclo foi subestimado.
- **Linha reta no início e queda no final**: as histórias só fecham perto do fim do ciclo. Costuma indicar histórias mal fatiadas. Ver [[Como fatiar uma história grande|Agil-Como-fatiar-uma-historia-grande]].
- **Degrau para cima no meio do ciclo**: entrou escopo depois do planejamento. Registre o que entrou e por quê, senão o gráfico vira desculpa em vez de informação.
- **Linha travada por vários dias**: alguém está preso em um item. É problema para resolver hoje, não para descobrir na retrospectiva.

## Cuidado

Burndown mostra volume de trabalho restante, não qualidade do que já foi feito. Uma linha perfeita não significa que não houve retrabalho depois. Combine com a taxa de retrabalho e discuta anomalias na [[Retrospectiva|Agil-Retrospectiva]], não durante o ciclo.

O gráfico serve ao time, não à gerência. No momento em que vira instrumento de cobrança individual, o time aprende a fazer a linha bonita: fatiar história para inflar contagem, marcar item como pronto antes da hora, evitar puxar trabalho no fim do ciclo. A métrica continua saudável e para de dizer qualquer coisa sobre a realidade.

Sob trunk-based, o burndown tende a ficar mais suave, porque o trabalho é integrado aos poucos em vez de fechar em bloco no merge da branch. Se depois da migração o gráfico continuar com o degrau no final, é sinal de que a integração ainda está sendo represada em algum ponto do fluxo. Ver [[Trunk-based|Dev-Trunk-based]].

---

[[Voltar: Métricas e indicadores|Agil-Metricas-e-indicadores]] | [[Inicio|Home]]