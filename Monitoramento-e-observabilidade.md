# Monitoramento e observabilidade

No **KP-4DSM-API**, monitoramento e observabilidade acompanham a cadeia do dado meteorológico, desde a estação até o portal. O objetivo é identificar se a telemetria foi recebida, validada, persistida e disponibilizada, além de permitir investigar falhas e acompanhar o funcionamento dos alertas.

A estratégia está relacionada às **US01 a US11** e às **IT01 a IT04**. A documentação distingue o que já existe no sistema, o que compõe o MVP de observabilidade e o que fica como evolução.

## 1. Escopo

O fluxo observado é:

**Estação / Datalogger -> Comunicação -> API de ingestão -> Validação / Processamento -> PostgreSQL -> API / Portal -> Usuário**

A observabilidade deve permitir separar falhas de estação, comunicação, ingestão, validação, persistência, consulta e regras de negócio.

| Etapa | Componente | Evidência principal |
|---|---|---|
| 1 | Estação / ESP32 | identificação, estado e telemetria disponível |
| 2 | Comunicação | atraso, timeout e retry, quando disponíveis |
| 3 | API de ingestão | status HTTP, logs e registro da entrada |
| 4 | Validação / processamento | rejeições, erros e transformação do dado |
| 5 | PostgreSQL | persistência de `LeituraBruta` e `Medida` |
| 6 | API / Portal | latência, erros e consultas |
| 7 | Usuário | acessos e ações administrativas |

## 2. Estado atual, MVP e evolução

### 2.1 Elementos já existentes

O sistema já possui pontos importantes para rastreabilidade:

- `POST /ingestao/telemetria` para recebimento de telemetria;
- validação de `x-chave-estacao` quando a proteção da ingestão está configurada;
- `LeituraBruta`, que preserva a entrada recebida e os horários do dispositivo e do servidor;
- `Medida`, utilizada nas consultas das leituras;
- `Alerta` e `Alarme` para as regras e ocorrências meteorológicas;
- `LogAuditoria` para ações administrativas e de segurança;
- dashboard para consulta de medidas por estação/período e acompanhamento de alarmes.

### 2.2 MVP de observabilidade

Priorizar:

- health checks e disponibilidade das rotas críticas;
- métricas HTTP de tráfego, latência e erros;
- métricas da ingestão;
- idade da última leitura por estação e atraso de ingestão;
- logs estruturados com identificadores de correlação;
- métricas básicas de PostgreSQL e containers;
- dashboard técnico.

### 2.3 Evolução

Tracing distribuído, centralização avançada de logs e telemetria detalhada do ESP32 ficam como evolução, conforme o ambiente e os recursos reais do hardware.

## 3. Relação com requisitos e backlog

| Backlog | Necessidade observável | Evidências |
|---|---|---|
| US01 | autenticação e controle de acesso | `401/403`, eventos de acesso e auditoria |
| US02 | estações e sensores rastreáveis | identificadores, última leitura e status disponível |
| US03 | coleta e transmissão | volume, atraso e períodos sem atualização |
| US04 | ingestão, validação e persistência | `LeituraBruta`, `Medida`, rejeições e latência |
| US05 | dashboard | latência, erros e consultas |
| US06 | alertas | `Alerta`, `Alarme`, severidade e estado |
| US07 | auditoria e procedência | `LogAuditoria`, usuário, ação e data/hora |
| US08 | APIs e dados abertos | disponibilidade, latência e erros das rotas |
| US09-US11 | relatórios e análise | tempo de processamento e disponibilidade dos dados |
| IT01 | Docker + PostgreSQL | saúde, reinícios, conexões e recursos |
| IT02 | CI | build, testes, lint e verificações de saúde |
| IT03-IT04 | documentação | versionamento e registro da instrumentação |

## 4. Metrics, Logs e Traces

- **Metrics:** valores numéricos para acompanhar tendência, dashboard e alertas.
- **Logs:** eventos com contexto suficiente para investigar uma ocorrência.
- **Traces:** rastreamento de uma operação entre componentes, priorizando fluxos críticos.

No projeto, uma métrica pode mostrar aumento de erros na ingestão; o log ajuda a identificar o motivo; o trace pode indicar em qual etapa da operação ocorreu a demora.

## 5. O que monitorar

### API e ingestão

- disponibilidade das rotas críticas;
- volume de requisições;
- latência p95/p99 das operações relevantes;
- respostas `4xx` e `5xx` por rota;
- exceções não tratadas;
- mensagens recebidas, aceitas e rejeitadas;
- atraso entre o timestamp da medição e o recebimento;
- estações sem atualização recente.

Na ingestão, quando a proteção está configurada, a chave de `x-chave-estacao` é validada e o `vid` identifica a estação. `401` representa falha de autenticação da ingestão; `404`, estação não encontrada; `202`, requisição aceita.

### PostgreSQL e containers

- disponibilidade e erros de conexão;
- latência de leitura/escrita;
- conexões ativas e ocupação do pool;
- consultas lentas e bloqueios, quando instrumentados;
- armazenamento;
- saúde e reinicializações dos containers;
- CPU e memória do ambiente.

### Estações, datalogger e sensores

- `last_seen`;
- frequência observada de envio;
- última leitura válida por parâmetro;
- falhas de aquisição;
- firmware/software, quando disponibilizado;
- reset, watchdog, memória, RSSI, buffer e energia **somente quando fornecidos pelo hardware/firmware utilizado**.

### Qualidade do dado

Monitorar, conforme o contrato real do projeto:

- campos obrigatórios ausentes;
- payload inválido;
- timestamp inválido ou atraso excessivo;
- unidade incompatível;
- valores fora do domínio permitido;
- duplicidades ou dados fora de ordem, quando detectáveis.

A saúde da infraestrutura não garante que o dado meteorológico esteja correto.

## 6. Four Golden Signals

| Sinal | Aplicação no projeto |
|---|---|
| **Latency** | resposta da API, ingestão e consultas |
| **Traffic** | requisições e telemetrias recebidas |
| **Errors** | `4xx`, `5xx`, exceções e rejeições |
| **Saturation** | conexões, CPU, memória, storage e backlog disponível |

Para Defesa Civil, esses sinais devem ser complementados por **estações atualizadas, qualidade das medições e funcionamento dos alertas meteorológicos**.

## 7. Métricas prioritárias do MVP

| Métrica | Definição | Uso |
|---|---|---|
| `api_availability` | verificações bem-sucedidas | disponibilidade |
| `http_request_duration_p95` | p95 do tempo de resposta | degradação |
| `http_error_rate` | proporção de `4xx/5xx` | falhas |
| `ingestion_messages_total` | mensagens recebidas | tráfego de estações |
| `ingestion_rejected_total` | mensagens rejeitadas | problemas de contrato/acesso |
| `ingestion_delay` | recebimento menos timestamp da medição | atraso |
| `station_last_seen_age` | idade da última leitura recebida | silêncio de estação |
| `sensor_last_update_age` | idade da última leitura válida | falha de atualização |
| `alert_events_total` | eventos de alertas/alarmes | funcionamento do módulo |
| `invalid_data_rate` | proporção de dados inválidos | qualidade |
| `db_connections` | conexões e ocupação do pool | saturação |
| `container_restarts_total` | reinicializações | instabilidade |

## 8. Logs, auditoria e rastreabilidade

Logs devem ser estruturados e conter, quando aplicável, `service_name`, `environment`, `version`, `station_id`/`vid`, `request_id` ou `correlation_id` e `trace_id`.

O `LogAuditoria` deve registrar ações administrativas e de segurança, permitindo responder **quem**, **quando**, **o quê** e **em qual entidade** foi alterado.

Não registrar senhas, tokens, `INGESTAO_CHAVE_API` ou outros segredos. O `payload` de `LeituraBruta` deve continuar sendo tratado como dado persistido da telemetria original, e não copiado integralmente para logs de erro sem necessidade.

## 9. Tracing

O tracing deve começar pelas operações que atravessam mais de um componente:

**ingestão -> validação -> processamento -> PostgreSQL**

Também pode ser aplicado às consultas críticas do dashboard e às APIs públicas relevantes. Logs e traces devem ser correlacionáveis por `trace_id` e/ou `request_id` quando disponíveis.

O ESP32 deve manter a telemetria leve; a instrumentação detalhada fica prioritariamente no backend.

## 10. Alertas

Os alertas precisam ser separados por finalidade:

| Tipo | Representa | Exemplo |
|---|---|---|
| **Domínio** | regra meteorológica do produto | condição que dispara um `Alerta` |
| **Operacional** | problema na coleta | estação sem atualização |
| **Infraestrutura** | problema de execução | API indisponível ou banco sem conexão |
| **Segurança** | evento de acesso/privilégio | aumento anormal de falhas de autenticação |

No sistema, `Alerta` é uma **regra de negócio**. A ocorrência é registrada em `Alarme`, que possui estado e severidade próprios. Um alerta técnico de API ou estação não deve ser tratado como `Alarme` meteorológico.

### Severidade operacional

| Severidade | Uso |
|---|---|
| **Informativo** | evento sem intervenção imediata |
| **Warning** | condição anormal que exige acompanhamento |
| **Critical** | falha de função essencial ou impacto relevante |

Um alerta só deve gerar notificação quando existir uma ação associada.

## 11. Thresholds e SLI/SLO/SLA

Thresholds não devem ser definidos por valores arbitrários. A sequência adotada é:

**comportamento esperado -> requisito/SLO -> baseline -> variabilidade -> tolerância -> threshold -> validação**

Para `station_last_seen_age`, por exemplo, o limite depende da frequência de transmissão, da comunicação, do buffer/retentativa e do atraso aceitável no cenário de Defesa Civil.

- **SLI:** indicador medido, como sucesso da ingestão ou disponibilidade de uma jornada crítica.
- **SLO:** objetivo definido para esse indicador.
- **SLA:** acordo formal de serviço; não representa um compromisso comercial do projeto acadêmico.

O valor de **99,9% citado no cenário Agritech não deve ser assumido automaticamente como SLO da Defesa Civil**.

## 12. Dashboard técnico e dashboard do produto

O **dashboard do produto** apresenta medidas, filtros, estatísticas e alarmes para análise meteorológica. O **dashboard técnico** acompanha a saúde da cadeia de dados.

O dashboard técnico deve priorizar:

- disponibilidade, erros e latência;
- ingestão recebida/rejeitada e atraso;
- estações sem atualização;
- saúde do PostgreSQL e containers;
- falhas de autenticação e auditoria;
- estado técnico relacionado aos alertas.

Os dois dashboards não devem ser confundidos: um acompanha o **fenômeno monitorado**; o outro acompanha a **saúde da plataforma que produz essa informação**.

## 13. Segurança e qualidade do dado

A observabilidade deve seguir a US01 e o princípio de minimização. Ações administrativas relevantes devem ser auditáveis, e o acesso a logs/auditoria deve seguir os perfis do sistema.

A procedência do dado deve permitir relacionar, quando aplicável, **estação -> parâmetro -> momento da medição -> recebimento -> validação**. A separação entre `LeituraBruta` e `Medida` ajuda a distinguir **o que o dispositivo enviou** do que **o sistema reconheceu como leitura**.

## 14. CI/CD e stack proposta

A observabilidade participa do ciclo de entrega:

| Momento | Verificação |
|---|---|
| Código | instrumentação das operações críticas |
| CI | build, testes, lint e health checks |
| Deploy | saúde dos serviços e métricas essenciais |
| Pós-deploy | erros, latência, ingestão e reinícios |
| Incidente | métricas, logs, traces e histórico de alterações |

### Stack proposta

| Ferramenta | Prioridade | Responsabilidade |
|---|---|---|
| **Prometheus** | MVP | métricas |
| **Grafana** | MVP | dashboards e alertas técnicos |
| **OpenTelemetry** | Evolução | instrumentação e tracing |
| **Loki** | Evolução | centralização de logs |
| **Jaeger** | Evolução | investigação de traces |
| **Node Exporter / cAdvisor** | Conforme ambiente | métricas de host/containers |

A primeira implementação deve priorizar **Prometheus + Grafana**. As demais ferramentas entram conforme necessidade e capacidade do ambiente.

## 15. Arquitetura e implementação incremental

**Fluxo funcional:**

`Estação/ESP32 -> Comunicação -> API -> Validação/Processamento -> PostgreSQL -> API/Portal -> Usuário`

**Observabilidade:**

`Fontes -> Metrics / Logs / Traces -> Coletores/Exporters -> Backends -> Dashboard técnico / Alertas`

Plano de implementação:

| Fase | Entrega principal |
|---|---|
| **1. Fundação** | health check, métricas HTTP, logs e dashboard inicial |
| **2. Ingestão** | mensagens, rejeições, atraso e `last_seen` |
| **3. Persistência** | PostgreSQL, conexões e containers |
| **4. Tracing** | OpenTelemetry nas rotas críticas |
| **5. IoT** | telemetria do dispositivo, quando disponível |
| **6. Alertas/SLO** | thresholds validados, SLIs/SLOs e procedimentos de resposta |
| **7. Evolução** | auditoria, dashboards por público e DORA |

## 16. Decisões pendentes

Antes de transformar hipóteses em valores definitivos, a equipe deve validar:

1. frequência esperada das estações e atraso aceitável;
2. tecnologia de comunicação do protótipo;
3. contrato de dados e regras de validação;
4. SLIs, SLOs e thresholds;
5. responsáveis e canais dos alertas;
6. retenção de métricas, logs, traces e auditoria;
7. ambiente de execução e nível de telemetria suportado pelo ESP32.

## 17. Resultado esperado

A observabilidade deverá permitir responder, de forma objetiva:

**A API está disponível? A estação está enviando? A telemetria chegou? Foi aceita e persistida? O dado está válido? O portal consegue consultá-lo? Um alerta meteorológico foi gerado? Onde ocorreu uma eventual falha?**

O objetivo não é coletar o maior volume possível de telemetria, mas manter evidências suficientes para **detectar, localizar e investigar problemas** na cadeia meteorológica da solução.

---

[[Inicio|Home]]
