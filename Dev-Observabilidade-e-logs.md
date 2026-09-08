# Observabilidade e logs

Capacidade de entender o que o sistema faz em produção sem precisar adivinhar. É o que permite diagnosticar rápido, principalmente durante um incidente. Ver [[Gestão de bugs e hotfix|Dev-Gestao-de-bugs-e-hotfix]].

## Pilares básicos

- **Logs**: eventos relevantes, estruturados em vez de texto livre difícil de filtrar, sem dado sensível exposto. Ver [[Segurança e gestão de segredos|Dev-Seguranca-e-gestao-de-segredos]]
- **Métricas**: indicadores técnicos como latência, taxa de erro e volume, acompanhados continuamente
- **Alertas**: disparados quando uma métrica sai do esperado, direcionados a quem pode agir

## Boas práticas

- Toda [[feature toggle|Dev-Feature-toggles]] relevante deveria ser observável: saber quem está exposto a qual comportamento
- Erro capturado em silêncio, sem log e sem métrica, é um erro que não existe para efeito de diagnóstico
- Logs e métricas do momento do incidente são evidência direta. Mantenha retenção suficiente, o que também alimenta a [[Investigação de incidente|Rastreabilidade-Investigacao-de-incidente]]

## Log serve para a investigação futura

Quem escreve o log conhece o contexto; quem vai lê-lo, às três da manhã, não. Registre o que permitirá reconstruir a situação: identificador da requisição ou da entidade, valores que determinaram a decisão, e o que o sistema fez em seguida.

Mensagem sem contexto — "erro ao processar", "falha na validação" — informa que algo aconteceu e nada além disso. Se o log não responde "com o quê, e por quê", ele não vai servir no momento em que for preciso.

O identificador de correlação é o que mais rende: sem ele, reconstruir o caminho de uma requisição entre componentes vira trabalho manual de arqueologia.

## Alerta que não é acionável treina o time a ignorar

Alerta só vale se houver algo a fazer ao recebê-lo. Notificação informativa, disparada com frequência e sem ação associada, ensina o time a silenciar o canal, e o alerta importante desaparece junto.

Alerte sobre sintoma percebido pelo usuário — erro, lentidão, fila crescendo — antes de alertar sobre causa técnica. Uso alto de CPU sem impacto não é incidente.

<!-- DEFINIR: quem recebe alerta fora do horário comercial, e por qual canal -->

## Observabilidade sustenta o deploy frequente

Integrar e liberar várias vezes ao dia só é seguro se o efeito de cada mudança for visível rapidamente. É a observabilidade que substitui a janela de validação manual que existia antes. Ver [[Deploy|Dev-Deploy]].

Na prática: acompanhar erro e latência nos minutos seguintes a um deploy, e saber comparar com o comportamento anterior. Sem essa referência, não há como distinguir problema novo de ruído normal.

## O que não registrar

Senha, token, dado pessoal completo e conteúdo de campo sensível ficam fora do log, inclusive em mensagem de erro e em stack trace. Vazamento por log é frequente, sobrevive em backup e em ferramenta de terceiros, e costuma ser descoberto tarde.

Quando o valor for necessário para diagnóstico, registre uma forma parcial ou um identificador, nunca o dado inteiro.

---

[[Voltar: arquitetura|Dev-arquitetura]] | [[Inicio|Home]]