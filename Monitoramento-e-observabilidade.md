# Monitoramento e observabilidade

Capacidade de entender o que o sistema faz em produção sem precisar adivinhar. É o que permite diagnosticar rápido durante um incidente e o que sustenta o deploy frequente.

## Pilares

- **Logs** — eventos relevantes, estruturados em vez de texto livre difícil de filtrar, sem dado sensível exposto
- **Métricas** — indicadores técnicos como latência, taxa de erro e volume, acompanhados continuamente
- **Alertas** — disparados quando uma métrica sai do esperado, direcionados a quem pode agir

## Log serve para a investigação futura

Quem escreve o log conhece o contexto; quem vai lê-lo, às três da manhã, não. Registre o que permitirá reconstruir a situação: identificador da requisição ou da entidade, valores que determinaram a decisão, e o que o sistema fez em seguida.

Mensagem sem contexto — "erro ao processar", "falha na validação" — informa que algo aconteceu e nada além disso. Se o log não responde "com o quê, e por quê", ele não vai servir no momento em que for preciso.

O identificador de correlação é o que mais rende: sem ele, reconstruir o caminho de uma requisição entre componentes vira trabalho manual de arqueologia.

Erro capturado em silêncio, sem log e sem métrica, é um erro que não existe para efeito de diagnóstico.

### O que não registrar

Senha, token, dado pessoal completo e conteúdo de campo sensível ficam fora do log, inclusive em mensagem de erro e em stack trace. Vazamento por log é frequente, sobrevive em backup e em ferramenta de terceiros, e costuma ser descoberto tarde.

Quando o valor for necessário para diagnóstico, registre uma forma parcial ou um identificador, nunca o dado inteiro. Ver [[Banco de dados|Banco-de-dados]].

## Alerta que não é acionável treina o time a ignorar

Alerta só vale se houver algo a fazer ao recebê-lo. Notificação informativa, disparada com frequência e sem ação associada, ensina o time a silenciar o canal, e o alerta importante desaparece junto.

Alerte sobre sintoma percebido pelo usuário — erro, lentidão, fila crescendo — antes de alertar sobre causa técnica. Uso alto de CPU sem impacto não é incidente.

<!-- DEFINIR: quem recebe alerta fora do horário comercial, e por qual canal -->

## Observabilidade sustenta o deploy frequente

Integrar e liberar várias vezes ao dia só é seguro se o efeito de cada mudança for visível rapidamente. É a observabilidade que substitui a janela de validação manual que existia antes.

Na prática: acompanhar erro e latência nos minutos seguintes a um deploy, e saber comparar com o comportamento anterior. Sem essa referência, não há como distinguir problema novo de ruído normal. Ver [[Entrega contínua e deploy|Entrega-continua-e-deploy]].

Toda feature toggle relevante deveria ser observável: saber quem está exposto a qual comportamento.

## Investigação de incidente

Quando algo quebra em produção, a primeira pergunta é "o que mudou recentemente que pode ter causado isso". Rastreabilidade transforma essa pergunta de "vamos perguntar no chat do time" para "vamos consultar o histórico".

O que ajuda numa investigação:

- Logs e métricas apontando o momento exato do problema — mantenha retenção suficiente, porque essa é a evidência direta
- Histórico de commits e deploys recentes na área afetada, cada um referenciando sua história de origem
- Saber qual feature toggle foi ligada ou desligada recentemente
- O ADR relacionado, se a área envolvida teve uma decisão de arquitetura registrada

Ver [[Rastreabilidade de requisitos|Rastreabilidade-de-requisitos]] e [[Arquitetura|Arquitetura]].

Antes de mexer, preserve o que vai sumir: log do período, estado do erro, exemplo de dado afetado. Depois do restart, essa informação já não existe.

A investigação alimenta de volta a cadeia: o incidente pode gerar um novo requisito — corrigir a causa raiz — que segue o fluxo normal. Ver [[QA|QA]].

## Métricas de processo

Métricas de processo existem para o time enxergar o próprio funcionamento, não para virar meta de performance individual. Usadas fora desse espírito, elas incentivam manipulação do número em vez de melhoria real.

O que costuma valer acompanhar:

- **Frequência de integração** — quantas vezes por dia o código chega à main
- **Tempo de vida de um PR** até o merge
- **Tempo do build**, dentro da meta de dez minutos
- **Frequência de main quebrada** e quanto tempo ela fica vermelha por vez
- **Tempo entre o código ficar pronto e chegar a produção**
- **Quantidade de feature toggles ativas** e há quanto tempo — toggle antiga é sinal de alerta
- **Taxa de retrabalho** — histórias reabertas depois de dadas como prontas

Se for para acompanhar apenas uma, acompanhe a frequência de integração. Ela é o objetivo direto do fluxo trunk-based, e quase todas as outras existem para explicar por que ela não está subindo: branch de vida longa, build lento e review demorado são causas; a frequência é o efeito que interessa.

### Métrica que vira meta

Quando um indicador passa a ser cobrado, o time aprende a produzir o número em vez do resultado. Cobrar velocity produz inflação de pontos; cobrar cobertura de testes produz teste que executa código sem verificar nada; cobrar tempo de review produz aprovação sem leitura. Frequência de integração é fácil de manipular: basta quebrar commits sem critério.

Nenhum desses casos envolve má-fé. É o comportamento previsível de quem é medido, e o único jeito de evitá-lo é não transformar a métrica em meta.

Métrica não explica nada sozinha, ela indica onde perguntar. O número aponta o lugar; a conversa descobre a causa. Prefira olhar a tendência ao longo de vários ciclos, em vez de reagir a um ciclo fora da curva.

Acompanhe poucas. Uma lista grande de indicadores é abandonada em duas semanas ou vira relatório que ninguém lê.

<!-- DEFINIR: quais indicadores o time acompanha hoje, e onde eles ficam visíveis -->

---

[[Inicio|Home]]
