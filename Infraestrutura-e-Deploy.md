# Infraestrutura e Deploy

Onde o DATA PANIC roda, quanto custa por mês e como cada versão chega à produção. Complementa [[Entrega contínua e deploy|Entrega-continua-e-deploy]] (princípios) e o [[Roadmap DevOps|Roadmap-DevOps]] (fases). O passo a passo de instalação está em `docs/manual-instalacao-operacao.md`, seção 7.

> **Estado atual (SCRUM-29):** pipeline de CD completo no repositório, travado por `CD_HABILITADO`. O instalador foi ensaiado de ponta a ponta num Windows Server 2025 do GitHub (`testar-instalacao-windows.yaml`): serviços, Caddy, deploy, rollback automático e manual. Falta criar a VM de pré-release e registrar o runner; na produção, a prefeitura preenche o `.env` e segue o manual de instalação.

---

# Requisitos do ambiente

## Hospedagem: servidor local, sem nuvem

- A **produção** roda em **servidor próprio da prefeitura** (on-premise), sem provedor de nuvem.
- A **pré-release** roda numa **VM nossa**, com o mesmo sistema operacional e a mesma instalação da produção. Ela existe para ensaiar cada versão antes da prefeitura: se o pacote não instala, não migra ou não fica saudável ali, ele não chega na release. Não há mensalidade de VM, banco gerenciado ou tráfego: o custo mensal recorrente é a **energia elétrica** (ver [Custo mensal](#custo-mensal-energia)).
- Todos os componentes ficam no servidor: front, API, ingestão, tratamento, PostgreSQL/PostGIS, broker MQTT e proxy HTTPS. Nenhum serviço terceiro é obrigatório.
- O monitoramento fica **fora** do servidor principal (equipamento separado), para que a queda do servidor não derrube o aviso junto ([[Monitoramento e observabilidade|Monitoramento-e-observabilidade]], "teste da tomada").

## Sistema operacional

**Windows Server 2025** nos dois ambientes: a prefeitura não usa Linux, e a pré-release precisa ser igual à produção. Suporte da Microsoft até 2029 (padrão) e 2034 (estendido). Os quatro processos (API, ingestão, tratamento e front) e o Caddy rodam como **serviços do Windows** (WinSW), instalados por `infra/servidor/preparar-servidor.ps1`. Os testes do CI e da suíte noturna continuam em Linux; o que é específico do Windows (instalação, serviços, rollback) é coberto pelo ensaio em `windows-2025` e pela própria pré-release.

## Máquina de referência (cenário)

> **Cenário hipotético**, montado para dimensionar e calcular o custo. Confirmar com a TI da prefeitura.

Prefeituras de porte médio costumam ter **um servidor físico de entrada** na sala de TI, com Hyper-V, que hospeda vários sistemas em VMs. O DATA PANIC ganha **uma VM** nesse servidor.

**Servidor físico (host, já existe na prefeitura)**

| Item | Configuração |
|---|---|
| Modelo | servidor torre de entrada (classe Dell PowerEdge T150 / HPE ProLiant ML30) |
| Processador | Intel Xeon E-2314, 4 núcleos / 4 threads, 2,8 GHz |
| Memória | 16 GB DDR4 ECC |
| Disco | 2× SSD SATA de 480 GB em RAID 1 |
| Fonte | 1× 300 W |
| Sistema | Windows Server 2025 Standard com Hyper-V (a licença Standard cobre 2 VMs) |
| Proteção | nobreak de 1,5 kVA, compartilhado com o rack |

**VM do DATA PANIC**

| Item | Configuração |
|---|---|
| vCPU | **4** |
| RAM | **6 GB** (fixa, sem memória dinâmica: o PostgreSQL não lida bem com memória que encolhe) |
| Disco | **120 GB** (VHDX no RAID 1) |
| Rede | 1 placa virtual, IP fixo na rede interna; 443/80 e MQTT publicados pelo firewall da prefeitura |
| Link de internet | 200 Mbit/s compartilhado com a prefeitura |
| Sistema | Windows Server 2025 Standard |

A VM de pré-release (nossa) usa **a mesma configuração**: 4 vCPU, 6 GB, 120 GB. Um problema de memória ou de disco aparece no ensaio antes de aparecer na prefeitura.

**Como os 6 GB se dividem (estimativa)**

| Processo | RAM |
|---|---:|
| Windows Server 2025 (sem interface gráfica extra, Defender ativo) | 2,0 GB |
| PostgreSQL 16 + PostGIS (`shared_buffers` 1 GB + conexões) | 1,5 GB |
| API (NestJS) | 0,5 GB |
| Front (Next.js) | 0,4 GB |
| Ingestão + tratamento | 0,3 GB |
| Caddy + Mosquitto + runner do GitHub | 0,2 GB |
| **Total** | **4,9 GB** |
| **Folga** | **~1,1 GB** |

**O que essa máquina aguenta**

- **Estações: sobra.** 30 pacotes a cada 5 minutos usam menos de 1% da CPU. O teste de carga validou 1.000 mensagens/s em hardware de desenvolvimento.
- **Dados: sobra.** Com ~10 GB por ano, os 120 GB duram anos (ver [Armazenamento](#armazenamento-de-dados)).
- **Usuários: não chega a 100 mil.** Nessa VM, a estimativa é de **alguns milhares de usuários simultâneos** (a medir no teste de carga P18/P19). Os limites aparecem nesta ordem:
  1. o link de 200 Mbit/s, já perto de 15 a 20 mil usuários ativos;
  2. a RAM, com o websocket de alarmes aberto por usuário;
  3. a CPU, com uma só instância da API.

  Para chegar a 100 mil simultâneos são necessários três ajustes:
  1. **aumentar a VM** para 8 vCPU e 16 a 32 GB (no Hyper-V é só mudar a configuração e reiniciar; o host precisa ganhar memória);
  2. **cache dos estáticos e da leitura pública** fora do link da prefeitura (ver [Usuários](#usuários-o-dimensionamento-é-decidido-aqui));
  3. **link de ≥ 1 Gbit/s**.

  Os dois últimos já constam nas [decisões pendentes](#decisões-pendentes).

## Separação de ambientes

| Ambiente | Branch | Propósito | Onde roda |
|---|---|---|---|
| Local | branch da tarefa | desenvolvimento | máquina do dev (Docker Compose) |
| Preview | label `staging` no PR | revisor testa o PR integrado com a main | branch `staging`, sem deploy |
| **Pré-release** | `pre-release` | clone da produção: ensaia migrations e o pacote antes da produção | VM nossa, Windows Server 2025 |
| **Produção** | `release` | uso real | servidor da prefeitura, Windows Server 2025 |

Pré-release e produção recebem o **mesmo pacote** (`pacote-<sha>.tar.gz`) e o mesmo instalador (`deploy.ps1`, dentro do pacote); só muda a configuração (`C:\datapanic\shared\.env` no servidor e o Environment do GitHub).

## Escalabilidade

- **Estações:** 30 estações enviando a cada **5 minutos**.
- **Usuários:** no máximo **100.000 usuários simultâneos**.

### O que as estações fazem a cada 5 minutos

Cada estação meteorológica mede o ambiente (temperatura, umidade, chuva etc.) e, **a cada 5 minutos**, publica **um pacote** com as leituras daquele momento no broker MQTT, no tópico `estacoes/{vid}/telemetria` (formato em `docs/mqtt-topico-payload.md`):

```json
{ "unixtime": 1792869809, "leituras": { "temperatura": 24.3, "umidade": 61.2, "chuvaMm": 0.4 } }
```

O caminho de cada pacote dentro do servidor:

1. **Broker (Mosquitto):** confere o usuário e a senha da estação e se ela publica só no próprio tópico.
2. **Ingestão:** confere o formato e grava o pacote como chegou em `leituras_brutas`.
3. **Tratamento:** separa as leituras, confere as faixas físicas de cada sensor e grava uma linha em `medidas` por leitura válida (as inválidas vão para `leituras_erro`).
4. **Trigger de alertas:** se uma medida passa do limiar de um alerta ativo, cria o **alarme**, e a API avisa os usuários conectados pelo websocket.

"5 minutos" é o **intervalo de envio** (requisito RNF20.2): é a resolução dos dados. Uma chuva forte aparece no sistema em no máximo 5 minutos, mais alguns segundos de processamento. Por isso a ingestão quase não pesa: são 30 pacotes a cada 300 s, um a cada 10 s em média.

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
4. **Limites do SO:** no Windows, conferir as portas dinâmicas e o limite de conexões TCP para 100 mil sockets abertos (a medir no teste de carga), e ajustar o pool do banco (`DATABASE_POOL_MAX`).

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
- **Nenhuma porta aberta para o deploy.** Quem instala é o runner do GitHub dentro do servidor, que só faz conexões de saída (HTTPS). Acesso administrativo (RDP) só pela rede interna ou VPN da prefeitura.

---

# Custo mensal (energia)

Sem nuvem, o custo recorrente é a energia dos equipamentos. Hardware, link de internet e mão de obra ficam fora desta conta: são investimento ou contrato já existente da prefeitura.

**Fórmula:** `kWh/mês = potência média (W) × 24 h × 30 dias ÷ 1000 = W × 0,72`; `custo = kWh/mês × tarifa`.

### Equipamentos (potência média, estimativa)

| Equipamento | Configuração sugerida | Média | Pico |
|---|---|---:|---:|
| Servidor (host inteiro, ver [Máquina de referência](#máquina-de-referência-cenário)) | Xeon E-2314, 16 GB, 2× SSD em RAID 1, fonte de 300 W | 70 W | 130 W |
| Monitoramento | mini PC ou Raspberry Pi, separado do servidor | 10 W | 15 W |
| Rede (switch/roteador dedicado) | | 20 W | 20 W |
| **Subtotal** | | **100 W** | **165 W** |
| Nobreak (perdas de ~10%) | | ×1,1 | ×1,1 |
| Refrigeração da sala (PUE ~1,6 com ar dedicado; 1,0 se a sala já existe e é compartilhada) | | ×1,6 | ×1,6 |

### Resultado

| Cenário | Potência total | kWh/mês | Tarifa R$ 0,80 | R$ 1,00 | R$ 1,20 |
|---|---:|---:|---:|---:|---:|
| Sala já refrigerada (sem ar dedicado) | 110 W | 79 | R$ 63 | R$ 79 | R$ 95 |
| **Base: ar dedicado** | 176 W | 127 | R$ 102 | **R$ 127** | R$ 152 |
| Pico sustentado (CPU no máximo o mês todo) | 290 W | 209 | R$ 167 | R$ 209 | R$ 251 |

**Tarifa: a confirmar.** São José dos Campos é atendida pela EDP São Paulo, e a prefeitura se enquadra no subgrupo **B3 (poder público)**. O valor com tributos vem da fatura da prefeitura ou da tabela da Resolução Homologatória ANEEL nº 3.611/2026 (reajuste vigente desde 23/10/2026). Os valores R$ 0,80 a R$ 1,20/kWh da tabela são uma faixa de referência e **não** a tarifa oficial. Troque pela tarifa real e refaça a conta pela fórmula.

Ordem de grandeza: **R$ 80 a R$ 150 por mês** no uso normal. A conta cobre o host inteiro: se ele também roda outros sistemas da prefeitura, a parte do DATA PANIC é menor. Com a máquina maior que os 100 mil usuários pedem (8 vCPU, 32 GB e um host mais forte), a ordem de grandeza sobe para R$ 250 a R$ 400 por mês. A VM de pré-release é nossa e não entra nesta conta, e a licença do Windows Server já é da prefeitura (não é custo mensal). Para comparação, o requisito equivalente de outra equipe em nuvem teve teto de R$ 1.000/mês.

---

# Implementação da infraestrutura

```mermaid
flowchart LR
    U[Usuários<br/>navegador] -->|HTTPS 443| C
    E[Estações<br/>30, a cada 5 min] -->|MQTT| B
    subgraph S[Servidor Windows Server 2025: VM de pré-release ou servidor da prefeitura]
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
    R[runner do GitHub<br/>serviço do Windows] -->|deploy.ps1| F
    M[Monitor<br/>equipamento separado] -.->|/saude| C
    R -.->|HTTPS de saída: busca o trabalho e o pacote| GH[GitHub Actions]
```

- **Processos:** quatro serviços do Windows (`datapanic-api`, `-ingestao`, `-tratamento`, `-front`) pelo WinSW, na conta LocalService, com reinício automático e início no boot. A conta do runner só pode reiniciar esses quatro serviços.
- **Versões:** `C:\datapanic\releases\<sha>\` guarda as 5 últimas; `C:\datapanic\current` é uma junction para a que está no ar. Trocar de versão é trocar a junction e reiniciar, o que deixa o rollback em segundos.
- **Configuração:** `C:\datapanic\shared\.env`, legível só por administradores e pelo runner, criado a partir de `infra/servidor/env.servidor.example`. Nada de segredo no Git ou no pacote.
- **Proxy:** Caddy como serviço, um site por ambiente (`C:\caddy\sites\<prefixo>.caddy`), com front em `/`, API e websocket em `/api` e ingestão HTTP em `/ingestao`.
- **Deploy:** o runner do GitHub, registrado no servidor com o rótulo `datapanic-<ambiente>`, roda o `deploy.ps1` localmente. Como o repositório é público, workflows de PR de fork exigem aprovação, e nunca se aprova um que mexa em `.github/workflows`.

---

# Pré-release

A pré-release é o **ensaio geral da produção**. Toda versão que a suíte noturna aprova é instalada primeiro nela, do mesmo jeito que será instalada na prefeitura. Se algo der errado ali, a versão não chega na `release`.

## O que ela garante

| Pergunta | Como a pré-release responde |
|---|---|
| O pacote instala no Windows Server 2025? | roda o mesmo `deploy.ps1` da produção, com o pacote real (`pacote-<sha>`) |
| As migrations rodam num banco que já tem dados? | `prisma migrate deploy` em cima do banco da versão anterior |
| Os quatro serviços sobem e ficam saudáveis? | `/saude` interna (API, ingestão, tratamento) e pública (pelo Caddy) |
| Dá para voltar se quebrar? | se a `/saude` falhar, volta sozinho para a versão anterior |
| Alguém consegue testar antes de aprovar? | o aprovador do PR para a `release` abre a pré-release e confere login, dashboard e alerta |

Só com tudo isso verde o commit recebe o status **`pre-release`**, e só então o PR `pre-release → release` é aberto. A ruleset da `release` exige esse status para o merge.

## Onde roda

Numa **VM nossa**, com Windows Server 2025, preparada igual ao servidor da prefeitura: mesmo `preparar-servidor.ps1`, mesmos serviços, Caddy, PostgreSQL/PostGIS e Mosquitto. A diferença está só na configuração (`C:\datapanic\shared\.env` e o Environment `pre-release` do GitHub), com dados de teste no lugar dos dados reais.

O deploy chega na VM pelo **runner do GitHub** instalado nela (rótulo `datapanic-pre-release`). O runner só faz conexões de saída, então a VM não precisa de porta aberta para o deploy.

## Como montar a VM (uma vez)

1. Criar a VM com Windows Server 2025 (decisão pendente: onde vai rodar).
2. Instalar Node, PostgreSQL 16 + PostGIS 3.4, Mosquitto e Caddy (manual de instalação, seções 7.1 e 7.2).
3. Rodar `infra\servidor\preparar-servidor.ps1 -Ambiente pre-release` duas vezes: a primeira cria o `.env`, a segunda (depois de preencher o `.env`) instala os serviços e o Caddy.
4. Registrar o runner com `--labels datapanic-pre-release --runasservice` (seção 7.3).
5. No GitHub: variável `URL_SAUDE` no Environment `pre-release` e `CD_HABILITADO=true` no repositório.

A partir daí, toda suíte noturna verde promove e instala sozinha.

## Situação hoje

| | |
|---|---|
| Workflows de promoção, deploy, PR automático e release | prontos (SCRUM-29) |
| Instalador (`preparar-servidor.ps1`, `deploy.ps1`) | ensaiado no Windows Server 2025 do GitHub, com pacotes de teste |
| Branch `pre-release`, ruleset e Environment | criados |
| **VM** | **ainda não existe** |
| `CD_HABILITADO` | desligado: sem a VM, a promoção automática fica parada |

### Enquanto a VM não existe: pré-release efêmera (proposta)

> **Ainda não implementada.** Proposta para simular o CD inteiro antes de a VM existir.

O deploy da pré-release rodaria num **Windows Server 2025 do próprio GitHub** (`windows-2025`, gratuito em repositório público), ligado pela variável `PRE_RELEASE_EFEMERA=true`. A cada promoção, a máquina instala PostgreSQL + PostGIS e Mosquitto, roda o `preparar-servidor.ps1` e o `deploy.ps1` com o **pacote real**, aplica as migrations, sobe os serviços e confere a `/saude` pelo Caddy. Verde, grava o status `pre-release`, e o fluxo segue até a release.

| | Pré-release efêmera | VM |
|---|---|---|
| Prova que o pacote real instala, migra e sobe no Windows Server 2025 | sim | sim |
| Libera ou bloqueia o PR para a release | sim | sim |
| Alguém consegue abrir e testar o sistema | **não**: a máquina some no fim do job | sim |
| Migrations sobre os dados da versão anterior e rollback entre versões | **não**: cada deploy começa do zero | sim |
| Custo | zero | VM (crédito em nuvem ou máquina ligada) |

Quando a VM existir, basta registrar o runner e trocar a variável para `PRE_RELEASE_EFEMERA=false`. O resto do fluxo não muda.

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
3. **Deploy na pré-release** (`deploy-vm.yaml`): o runner da VM baixa o `pacote-<sha>` publicado pelo CI e roda o `deploy.ps1` que vem nele. O script confere o SHA-256, instala em `releases\<sha>`, roda `prisma migrate deploy` (o ensaio das migrations), troca o `current`, reinicia os serviços e confere a `/saude` interna e a pública. Falhou: volta para a versão anterior. Grava o status `pre-release` no commit.
4. **PR para a release:** aberto ou atualizado automaticamente, com os commits, as migrations e o checklist do aprovador.
5. **Gate manual:** a ruleset da `release` exige 1 aprovação, o status `pre-release` verde e merge commit. Barrado, a correção volta pelo fluxo normal (branch da tarefa → main).
6. **Produção** (`release.yaml`, no push da `release`), com o SHA que veio da pre-release (segundo pai do merge, que tem pacote e passou na pré-release). Dois modos:
   - **automático** (`PRODUCAO_AUTOMATICA=true`, runner no servidor da prefeitura): instala igual à pré-release;
   - **manual** (padrão): o GitHub Release da versão traz o pacote, o `.sha256` e o `deploy.ps1`, e a TI instala com um comando (manual de instalação, seção 7.6). É o mesmo script ensaiado na pré-release.
7. **Pós-deploy:** tag `versao/AAAA-MM-DD` e GitHub Release com o changelog desde a versão anterior; cada deploy e rollback vira uma linha no `C:\datapanic\deploys.log` do servidor (quando, versão, resultado, quem, run).

### Rollback e hotfix

- **Automático:** `/saude` falhou depois da troca, e o código volta para a versão anterior.
- **Manual:** `rollback.yaml` (ambiente, versão, motivo; abre issue de incidente) ou, no servidor, `C:\datapanic\bin\deploy.ps1 -Rollback`.
- O rollback volta o **código**, nunca o banco: migrations seguem expand/contract ([[Banco de dados|Banco-de-dados]], seção 4).
- **Hotfix** (`hotfix.yaml`): pula só a pré-release; CI obrigatório, registro no Confluence e aprovação no Environment `aprovacao-hotfix`.

### Configuração por ambiente (GitHub)

| Onde | Nome | Para quê |
|---|---|---|
| Runner no servidor | rótulo `datapanic-pre-release` / `datapanic-producao` | é por ele que o deploy encontra o servidor certo |
| Environment (variável) | `URL_SAUDE` | smoke público (`https://<domínio>/api/saude`) |
| Environment (variável, opcional) | `SERVIDOR_BASE`, `SERVIDOR_SERVICOS`, `SERVIDOR_SAUDE_LOCAL` | pasta, serviços e saúde interna |
| Repositório (variável) | `CD_HABILITADO=true` | liga o CD (antes disso, todo deploy falha explicando o que falta) |
| Repositório (variável) | `PRODUCAO_AUTOMATICA=true` | só se a prefeitura registrar um runner na produção |

Não há segredo de acesso ao servidor: o runner já está dentro dele.

O `preparar-servidor.ps1` imprime os valores certos ao terminar.

---

# Decisões pendentes

| Decisão | Quem | Impacto |
|---|---|---|
| Tarifa B3 real (fatura) | prefeitura | refazer a tabela de custo |
| Link de internet de saída (≥ 1 Gbit/s?) ou cache externo dos estáticos | prefeitura + time | 100 mil usuários no pico |
| Onde a VM de pré-release vai rodar | time | ensaio real do pipeline |
| Runner no servidor da prefeitura (produção automática) ou instalação manual pela TI | prefeitura | `PRODUCAO_AUTOMATICA` |
| Teste de carga de usuários (P18/P19) | cliente + time | confirmar ou refazer as estimativas |

---

[[Início|Home]]
