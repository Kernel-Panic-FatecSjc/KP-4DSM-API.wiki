# Monitoramento e observabilidade

Capacidade de entender o que o sistema faz em produção sem precisar adivinhar. É o que permite diagnosticar rápido durante um incidente e o que sustenta o deploy frequente.

Neste projeto há uma pergunta específica por trás disso: **a telemetria chegou da estação até o portal?** A cadeia tem sete pontos onde pode quebrar, e o objetivo da instrumentação é conseguir dizer em qual deles quebrou.

```
Estação/ESP32 → comunicação → ingestão → validação → PostgreSQL → API/portal → usuário
```

Saúde de infraestrutura não garante dado correto. As duas coisas precisam ser observadas separadamente.

## Pilares

- **Logs** — eventos relevantes, estruturados em vez de texto livre difícil de filtrar, sem dado sensível exposto
- **Métricas** — indicadores técnicos como latência, taxa de erro e volume, acompanhados continuamente
- **Alertas** — disparados quando uma métrica sai do esperado, direcionados a quem pode agir

Uma métrica mostra que os erros de ingestão subiram; o log diz por quê; o trace diz em que etapa a operação travou.

## Log serve para a investigação futura

Quem escreve o log conhece o contexto; quem vai lê-lo, às três da manhã, não. Registre o que permitirá reconstruir a situação: identificador da requisição ou da entidade, valores que determinaram a decisão, e o que o sistema fez em seguida.

Mensagem sem contexto — "erro ao processar", "falha na validação" — informa que algo aconteceu e nada além disso. Se o log não responde "com o quê, e por quê", ele não vai servir no momento em que for preciso.

O identificador de correlação é o que mais rende: sem ele, reconstruir o caminho de uma requisição entre componentes vira trabalho manual de arqueologia. Aqui os campos que valem estar em todo log estruturado são `service_name`, `environment`, `version`, o `vid` da estação e um `request_id` ou `correlation_id`.

Erro capturado em silêncio, sem log e sem métrica, é um erro que não existe para efeito de diagnóstico.

### O que não registrar

Senha, token, dado pessoal completo e conteúdo de campo sensível ficam fora do log, inclusive em mensagem de erro e em stack trace. Vazamento por log é frequente, sobrevive em backup e em ferramenta de terceiros, e costuma ser descoberto tarde.

Neste projeto isso inclui explicitamente a `INGESTAO_CHAVE_API`. O `payload` da `LeituraBruta` já está persistido como telemetria original — não precisa ser copiado inteiro para log de erro.

Quando o valor for necessário para diagnóstico, registre uma forma parcial ou um identificador, nunca o dado inteiro. Ver [[Banco de dados|Banco-de-dados]].

O `LogAuditoria` cobre outro objetivo: ação administrativa e de segurança, respondendo **quem**, **quando**, **o quê** e **em qual entidade**.

## O que monitorar

### API e ingestão

Disponibilidade das rotas críticas, volume de requisições, latência p95/p99, respostas `4xx` e `5xx` por rota, exceções não tratadas — e, específico da ingestão: mensagens recebidas, aceitas e rejeitadas, atraso entre o timestamp da medição e o recebimento, e estações sem atualização recente.

Os códigos da rota de ingestão têm significados distintos e vale separá-los: `202` aceito, `401` chave inválida, `404` `vid` não cadastrado.

### Banco e containers

Disponibilidade e erros de conexão, latência de leitura e escrita, conexões ativas e ocupação do pool, consultas lentas, armazenamento, reinicializações de container, CPU e memória.

### Estações e sensores

Idade da última leitura por estação, frequência observada de envio, última leitura válida por parâmetro e falhas de aquisição. Telemetria de hardware — reset, watchdog, memória, RSSI, buffer, energia — só quando o firmware realmente fornecer.

### Qualidade do dado

Campo obrigatório ausente, payload inválido, timestamp inválido ou muito atrasado, unidade incompatível, valor fora do domínio e duplicidade. É o que distingue "a plataforma está de pé" de "o dado meteorológico está certo".

### Métricas prioritárias

| Métrica | O que responde |
|---|---|
| `api_availability` | a API está de pé |
| `http_request_duration_p95` | está degradando |
| `http_error_rate` | está falhando |
| `ingestion_messages_total` | as estações estão enviando |
| `ingestion_rejected_total` | o contrato ou a chave estão errados |
| `ingestion_delay` | o dado está chegando atrasado |
| `station_last_seen_age` | alguma estação silenciou |
| `invalid_data_rate` | o dado está chegando ruim |
| `alert_events_total` | o módulo de alertas está funcionando |
| `db_connections` | o banco está saturando |

## Alerta que não é acionável treina o time a ignorar

Alerta só vale se houver algo a fazer ao recebê-lo. Notificação informativa, disparada com frequência e sem ação associada, ensina o time a silenciar o canal, e o alerta importante desaparece junto.

Alerte sobre sintoma percebido pelo usuário — erro, lentidão, fila crescendo — antes de alertar sobre causa técnica. Uso alto de CPU sem impacto não é incidente.

### Quatro naturezas diferentes

| Tipo | Representa | Exemplo |
|---|---|---|
| **Domínio** | regra meteorológica do produto | condição que dispara um `Alerta` |
| **Operacional** | problema na coleta | estação sem atualização |
| **Infraestrutura** | problema de execução | API fora do ar, banco sem conexão |
| **Segurança** | evento de acesso | alta de falhas de autenticação |

A confusão a evitar é tratar alerta técnico como alarme meteorológico. No sistema, `Alerta` é regra de negócio e `Alarme` é a ocorrência dela — API fora do ar não é `Alarme`.

<!-- DEFINIR: quem recebe alerta fora do horário comercial, e por qual canal -->

### Threshold não sai de um palpite

O caminho é: comportamento esperado → requisito → baseline medido → variabilidade → tolerância → threshold → validação.

Para `station_last_seen_age`, por exemplo, o limite depende da frequência de transmissão, da comunicação, do buffer e de quanto atraso é aceitável no contexto da Defesa Civil. Um número copiado de outro cenário não vale: **os 99,9% de um caso de Agritech não são o SLO desta aplicação.**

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

## Dois dashboards, dois propósitos

O **dashboard do produto** mostra medidas, filtros, estatísticas e alarmes: acompanha o fenômeno monitorado. O **dashboard técnico** mostra disponibilidade, erros, latência, ingestão recebida e rejeitada, estações silenciosas e saúde do banco: acompanha a plataforma que produz essa informação.

Confundir os dois é como ler o termômetro para saber se o termômetro está funcionando.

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

## Por onde começar

A ordem importa mais que a ferramenta. Primeiro health check, métricas HTTP e log estruturado; depois ingestão (mensagens, rejeições, atraso, `last_seen`); depois banco e containers; e só então tracing, telemetria de dispositivo e SLOs.

**Prometheus + Grafana** cobrem o começo. OpenTelemetry, Loki e Jaeger entram quando houver necessidade e ambiente para sustentá-los — adotar os cinco de uma vez costuma produzir instrumentação que ninguém olha.

O tracing deve começar pela operação que atravessa mais componentes: ingestão → validação → persistência.

<!-- DEFINIR: frequência esperada das estações e atraso aceitável; contrato de dados e regras de validação; SLIs e SLOs; responsáveis e canais de alerta; retenção de métricas, logs e auditoria -->

## Alerta operacional: variável → decisão → ação (Roadmap DevOps, Fase 6)

> Plano: a implementação depende da VM. Os limites ficam em aberto até a decisão; nenhum número aqui é inventado.

**Alerta operacional** é o aviso para os mantenedores de que a plataforma tem um problema. O nome é diferente de propósito: *alerta* e *alarme* são conceitos do domínio (regra sobre medidas e o disparo dela) e não podem se confundir com o aviso de operação.

| Variável observada | Decisão (limite) | Ação |
|---|---|---|
| Estação sem publicar há X minutos | pendente (depende da frequência esperada das estações) | alerta operacional por e-mail aos mantenedores |
| Atraso ingestão → medida (p95) | pendente (P18/P19; plano de QA: 2 s) | alerta operacional; incidente se persistir |
| Taxa de `leituras_erro` sobre as leituras brutas | pendente | alerta operacional; investigar a estação ou a regra |
| Tempo medida → alarme | pendente | alerta operacional |
| `/saude` da API, da ingestão ou do tratamento | N verificações seguidas sem resposta (N pendente) | alerta operacional + runbook de reinício |
| Broker MQTT fora | N verificações seguidas sem conexão | alerta operacional + runbook do broker |
| Suíte noturna vermelha | já implementado: issue `main-vermelha` | corrigir ou reverter antes da próxima noite |

**Regras:**

- **O monitoramento não mora no servidor principal.** Se a VM cai, o monitor que estava nela cai junto e ninguém fica sabendo. Ele roda fora: outro host ou um serviço externo de verificação.
- **Todo alerta operacional tem dono e runbook.** O runbook diz o primeiro comando a rodar, onde ficam os logs e quando escalar. Um alerta sem ação definida é ruído (ver "Alerta que não é acionável", acima).
- **Incidente vira registro**: linha do tempo, causa, por que os testes não pegaram e a ação preventiva. O `hotfix.yaml` (#116, rascunho) já abre essa issue com o label `incidente`.
- **Destinatários** dos e-mails: cadastrados pelo admin (pendente).

**Critério de aceite: o "teste da tomada".** Com tudo no ar, derrubar de propósito um componente (o tratamento, o broker, a VM inteira) e medir três tempos:

1. **Até detectar:** do desligamento até o monitor perceber.
2. **Até alguém saber:** do monitor perceber até um mantenedor receber o aviso.
3. **Até agir:** do aviso até o serviço voltar, seguindo o runbook.

Se algum dos três não for medido, o monitoramento ainda não foi testado.

## O teste final

A observabilidade está funcionando quando dá para responder, sem abrir o banco na mão: a API está no ar? A estação está enviando? A telemetria chegou, foi aceita e foi persistida? O dado é válido? O portal consegue consultá-lo? Um alarme foi gerado? E, quando algo falhou — **em qual etapa**?

O objetivo não é coletar o máximo de telemetria possível, é manter evidência suficiente para detectar, localizar e investigar.

---

[[Inicio|Home]]
