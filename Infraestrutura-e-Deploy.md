# Infraestrutura e Deploy

Onde o DATA PANIC roda, quanto custa por mês e como cada versão chega à produção. Complementa [[Entrega contínua e deploy|Entrega-continua-e-deploy]] (princípios) e o [[Roadmap DevOps|Roadmap-DevOps]] (fases). O passo a passo de instalação está em `docs/manual-instalacao-operacao.md`, seção 7.

> **Estado atual (SCRUM-29):** pipeline de CD completo no repositório, travado por `CD_HABILITADO` até o servidor existir. Falta a prefeitura preparar o servidor, preencher o `.env` de cada ambiente e os Environments do GitHub, e seguir o manual de instalação.

---

# Requisitos do ambiente

## Hospedagem: servidor local, sem nuvem

- O sistema roda em **servidor próprio da prefeitura** (on-premise), sem provedor de nuvem. Não há mensalidade de VM, banco gerenciado ou tráfego: o custo mensal recorrente é a **energia elétrica** (ver [Custo mensal](#custo-mensal-energia)).
- Todos os componentes ficam no servidor: front, API, ingestão, tratamento, PostgreSQL/PostGIS, broker MQTT e proxy HTTPS. Nenhum serviço terceiro é obrigatório.
- O monitoramento fica **fora** do servidor principal (equipamento separado), para que a queda do servidor não derrube o aviso junto ([[Monitoramento e observabilidade|Monitoramento-e-observabilidade]], "teste da tomada").

## Sistema operacional

Linux com systemd, versão LTS com pelo menos 5 anos de suporte: **Ubuntu Server 24.04 LTS** (recomendado) ou Debian 12. Os serviços rodam como units systemd geradas por `infra/servidor/preparar-servidor.sh`.

## Separação de ambientes

| Ambiente | Branch | Propósito | Onde roda |
|---|---|---|---|
| Local | branch da tarefa | desenvolvimento | máquina do dev (Docker Compose) |
| Preview | label `staging` no PR | revisor testa o PR integrado com a main | branch `staging`, sem deploy |
| **Pré-release** | `pre-release` | clone da produção: ensaia migrations e o pacote antes da produção | servidor (pasta, banco, portas e domínio próprios) |
| **Produção** | `release` | uso real | servidor |

Pré-release e produção recebem o **mesmo pacote** (`pacote-<sha>.tar.gz`); só muda a configuração (`$BASE/shared/.env` no servidor e o Environment do GitHub). Podem ficar no mesmo servidor físico ou em máquinas separadas. Recomendado: banco separado sempre; máquina separada se houver orçamento de energia para isso.

## Escalabilidade

- **Estações:** 30 estações enviando a cada **5 minutos**.
- **Usuários:** no máximo **100.000 usuários simultâneos**.

### Ingestão: folga grande

| | Valor |
|---|---|
| Mensagens por segundo (30 ÷ 300 s) | **0,1 msg/s** |
| Mensagens por dia (30 × 288) | 8.640 |
| Medidas por dia (6 parâmetros por estação, premissa) | 51.840 |
| Maior taxa sustentada medida (`docs/teste-de-carga-ingestao.md`) | 1.000 msg/s, p95 de 551 ms |
| Folga | **~10.000×** |

A ingestão não é gargalo nessa escala, nem com várias vezes mais estações.

### Usuários: o dimensionamento é decidido aqui

100 mil usuários simultâneos é o que define o servidor e o link de internet. Não há medição de carga de usuários ainda (P18/P19 em aberto). As contas abaixo são **estimativas** para dimensionar, e precisam ser confirmadas por teste de carga:

| Premissa (a medir) | Estimativa |
|---|---|
| Cada usuário atualiza a tela a cada 60 s | ~1.700 req/s na API |
| Cada usuário mantém o websocket de alarmes aberto | 100.000 conexões abertas (~1–2 GB de RAM só de conexões) |
| ~10 KB por usuário por minuto (atualização + alarmes) | ~17 MB/s ≈ **130 Mbit/s** contínuos de saída |
| Primeiro acesso ~1 MB (front) e 100 mil pessoas chegando em 10 min (ex.: alerta de chuva forte) | ~170 MB/s ≈ **1,3 Gbit/s** no pico |

Consequências para a arquitetura:

1. **O link de internet da prefeitura é o gargalo mais provável**, não a CPU. O pico de chegada pede ≥ 1 Gbit/s de saída, ou cache dos arquivos estáticos fora do servidor. Decisão pendente com a prefeitura.
2. **Cache de leitura pública:** o que todo visitante vê igual (alertas ativos, mapa) deve ser servido de cache curto (5–10 s), para que a carga do banco não cresça com o número de usuários.
3. **Mais de uma instância da API** atrás do Caddy quando o teste mostrar necessidade. O websocket de alarmes vai precisar de um adapter compartilhado (ex.: Postgres ou Redis) para funcionar com várias instâncias.
4. **Limites do SO:** `LimitNOFILE` alto nas units (100 mil sockets) e pool do banco (`DATABASE_POOL_MAX`) ajustado.

## Armazenamento de dados

| | Por ano (estimativa) |
|---|---|
| `medidas` (≈ 18,9 milhões de linhas, ~400 B com índices) | ~7,6 GB |
| `leituras_brutas` (≈ 3,2 milhões de linhas, ~600 B) | ~1,9 GB |
| **Total** | **~10 GB/ano** |

Um disco NVMe de 1 TB comporta décadas de dados nessa escala. Confirme o tamanho real depois do primeiro mês com `pg_total_relation_size`. Backups seguem a política de [[Banco de dados|Banco-de-dados]] (seção 6). Sem nuvem, a cópia fora do servidor precisa ir para outro equipamento ou prédio da prefeitura.

## Restrições de rede

- PostgreSQL e as portas internas (3000 a 3003) escutam só em `127.0.0.1`. O banco nunca é exposto.
- Para fora: **443/80** (Caddy, com certificado HTTPS automático ou o da prefeitura) e a porta **MQTT** das estações.
- Todo tráfego web passa por **HTTPS**. Front e API ficam na mesma origem (`/` e `/api`), sem CORS entre domínios.
- SSH só para os mantenedores e para o GitHub Actions. Se o servidor não puder ser alcançado pela internet, o deploy usa um runner auto-hospedado dentro da rede da prefeitura.

---

# Custo mensal (energia)

Sem nuvem, o custo recorrente é a energia dos equipamentos. Hardware, link de internet e mão de obra ficam fora desta conta: são investimento ou contrato já existente da prefeitura.

**Fórmula:** `kWh/mês = potência média (W) × 24 h × 30 dias ÷ 1000 = W × 0,72`; `custo = kWh/mês × tarifa`.

### Equipamentos (potência média, estimativa)

| Equipamento | Configuração sugerida | Média | Pico |
|---|---|---:|---:|
| Servidor de produção | 16 núcleos, 64 GB RAM, 2× NVMe 1 TB em RAID 1, 2 fontes | 200 W | 350 W |
| Servidor de pré-release | 8 núcleos, 32 GB RAM (ou VM no servidor de produção: 0 W extra) | 50 W | 80 W |
| Monitoramento | mini PC ou Raspberry Pi, separado do servidor | 10 W | 15 W |
| Rede (switch/roteador dedicado) | | 20 W | 20 W |
| **Subtotal** | | **280 W** | **465 W** |
| Nobreak (perdas de ~10%) | | ×1,1 | ×1,1 |
| Refrigeração da sala (PUE ~1,6 com ar dedicado; 1,0 se a sala já existe e é compartilhada) | | ×1,6 | ×1,6 |

### Resultado

| Cenário | Potência total | kWh/mês | Tarifa R$ 0,80 | R$ 1,00 | R$ 1,20 |
|---|---:|---:|---:|---:|---:|
| Sala já refrigerada (sem ar dedicado) | 308 W | 222 | R$ 177 | R$ 222 | R$ 266 |
| **Base: ar dedicado** | 493 W | 355 | R$ 284 | **R$ 355** | R$ 426 |
| Pico sustentado (100 mil usuários o mês todo) | 819 W | 589 | R$ 471 | R$ 589 | R$ 707 |

**Tarifa: a confirmar.** São José dos Campos é atendida pela EDP São Paulo, e a prefeitura se enquadra no subgrupo **B3 (poder público)**. O valor com tributos vem da fatura da prefeitura ou da tabela da Resolução Homologatória ANEEL nº 3.611/2026 (reajuste vigente desde 23/10/2026). Os valores R$ 0,80 a R$ 1,20/kWh da tabela são uma faixa de referência e **não** a tarifa oficial. Troque pela tarifa real e refaça a conta pela fórmula.

Ordem de grandeza: **R$ 200 a R$ 450 por mês** no uso normal. Para comparação, o requisito equivalente de outra equipe em nuvem teve teto de R$ 1.000/mês.

---

# Implementação da infraestrutura

```mermaid
flowchart LR
    U[Usuários<br/>navegador] -->|HTTPS 443| C
    E[Estações<br/>30, a cada 5 min] -->|MQTT| B
    subgraph S[Servidor da prefeitura]
        C[Caddy<br/>HTTPS + proxy]
        C -->|/| F[front<br/>Next.js :3000]
        C -->|/api| A[API<br/>NestJS :3001]
        C -->|/ingestao| I
        B[Mosquitto<br/>dynamic-security] --> I[ingestão :3002]
        I --> P[(PostgreSQL 16<br/>+ PostGIS)]
        P --> T[tratamento :3003]
        T --> P
        A --> P
        A -->|cadastra estações| B
    end
    M[Monitor<br/>equipamento separado] -.->|/saude| C
    GH[GitHub Actions] -->|SSH: pacote-sha| S
```

- **Processos:** quatro units systemd por ambiente (`<prefixo>-api`, `-ingestao`, `-tratamento`, `-front`), com reinício automático, rodando com um usuário sem privilégio. O usuário de deploy só pode reiniciar essas quatro units (sudoers gerado pelo script).
- **Versões:** `$BASE/releases/<sha>/` guarda as 5 últimas; `$BASE/current` aponta a que está no ar. Trocar de versão é trocar o link e reiniciar, o que deixa o rollback em segundos.
- **Configuração:** `$BASE/shared/.env` (`chmod 600`), criado a partir de `infra/servidor/env.servidor.example`. Nada de segredo no Git ou no pacote.
- **Proxy:** um site Caddy por ambiente (`/etc/caddy/<prefixo>.caddy`), com front em `/`, API e websocket em `/api` e ingestão HTTP em `/ingestao`.

---

# Pipeline de deploy

```mermaid
flowchart TD
    PR[PR aprovado] --> MAIN[main]
    MAIN --> N[Suíte noturna 02:00<br/>CI completo · pilha real · e2e · carga · restauração]
    N -->|vermelha| MV[Issue main-vermelha]
    N -->|verde: candidato/AAAA-MM-DD| PRE[Branch pre-release<br/>fast-forward até o SHA testado]
    PRE --> DPRE[Deploy na pré-release<br/>migrate · troca current · /saude]
    DPRE -->|falha| RB1[Rollback automático do código]
    DPRE -->|ok: status pre-release| PRR[PR automático pre-release → release]
    PRR --> GATE{Gate manual<br/>aprovação + merge commit}
    GATE -->|barrado| MAIN
    GATE -->|aprovado| DPROD[Deploy em produção<br/>mesmo pacote]
    DPROD -->|/saude falha| RB2[Rollback automático]
    DPROD -->|ok| TAG[Tag versao/AAAA-MM-DD<br/>GitHub Release com changelog]
    HF[Hotfix] -->|CI + aprovação aprovacao-hotfix| DPROD
```

### Etapas

1. **Candidato.** A suíte noturna testa o HEAD da main e, verde, grava o status `suite-noturna` e a tag `candidato/AAAA-MM-DD`. Merge feito de dia espera a noite. Nunca vai o HEAD não testado.
2. **Promoção** (`deploy-pre-release.yaml`, disparado pelo fim da suíte): confere o candidato (`verificar-candidato.yaml`) e avança a branch `pre-release` só com fast-forward.
3. **Deploy na pré-release** (`deploy-vm.yaml`): baixa o `pacote-<sha>` publicado pelo CI e confere o SHA-256. Por SSH (com `known_hosts` fixo), instala em `releases/<sha>`, roda `prisma migrate deploy` (o ensaio das migrations), troca o `current`, reinicia e confere a `/saude` interna e a pública. Falhou: volta o link para a versão anterior. Grava o status `pre-release` no commit.
4. **PR para a release:** aberto ou atualizado automaticamente, com os commits, as migrations e o checklist do aprovador.
5. **Gate manual:** a ruleset da `release` exige 1 aprovação, o status `pre-release` verde e merge commit. Barrado, a correção volta pelo fluxo normal (branch da tarefa → main).
6. **Produção** (`release.yaml`, no push da `release`): instala o SHA que veio da pre-release (segundo pai do merge, que tem pacote e passou na pré-release), com o mesmo health check e rollback automático.
7. **Pós-deploy:** tag `versao/AAAA-MM-DD` e GitHub Release com o changelog desde a versão anterior; cada deploy e rollback vira uma linha no `$BASE/deploys.log` do servidor (quando, versão, resultado, quem, run).

### Rollback e hotfix

- **Automático:** `/saude` falhou depois da troca, e o código volta para a versão anterior.
- **Manual** (`rollback.yaml`): ambiente, versão (vazio = a anterior) e motivo. Abre issue de incidente.
- O rollback volta o **código**, nunca o banco: migrations seguem expand/contract ([[Banco de dados|Banco-de-dados]], seção 4).
- **Hotfix** (`hotfix.yaml`): pula só a pré-release; CI obrigatório, registro no Confluence e aprovação no Environment `aprovacao-hotfix`.

### Configuração por ambiente (GitHub)

| Onde | Nome | Para quê |
|---|---|---|
| Environment (segredo) | `SERVIDOR_HOST`, `SERVIDOR_USUARIO`, `SERVIDOR_CHAVE_SSH`, `SERVIDOR_KNOWN_HOSTS` | acesso SSH de deploy |
| Environment (variável) | `URL_SAUDE` | smoke público (`https://<domínio>/api/saude`) |
| Environment (variável, opcional) | `SERVIDOR_PORTA`, `SERVIDOR_BASE`, `SERVIDOR_SERVICOS`, `SERVIDOR_SAUDE_LOCAL` | porta SSH, pasta, units e saúde interna |
| Repositório (variável) | `CD_HABILITADO=true` | liga o CD (antes disso, todo deploy falha explicando o que falta) |

O `preparar-servidor.sh` imprime os valores certos ao terminar.

---

# Decisões pendentes

| Decisão | Quem | Impacto |
|---|---|---|
| Tarifa B3 real (fatura) | prefeitura | refazer a tabela de custo |
| Link de internet de saída (≥ 1 Gbit/s?) ou cache externo dos estáticos | prefeitura + time | 100 mil usuários no pico |
| Pré-release em máquina separada ou VM no mesmo servidor | prefeitura | +R$ 30 a 60/mês de energia |
| Teste de carga de usuários (P18/P19) | cliente + time | confirmar ou refazer as estimativas |
| Servidor alcançável pelo GitHub ou runner auto-hospedado | prefeitura | como o deploy chega ao servidor |

---

[[Início|Home]]
