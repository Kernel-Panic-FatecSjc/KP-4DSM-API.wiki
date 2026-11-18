# Roadmap DevOps

Plano para o pipeline e o processo de entrega do DATA PANIC, com o que já está pronto, o que é rascunho e o que depende de decisão. Referência: *Continuous Integration*, de Martin Fowler.

**Tese:** o pipeline e o processo são um **guardrail**. Eles levam o dev ao processo certo mesmo quando ele está com pressa ou perdido. Para cada regra a pergunta é: *se o dev estiver com pressa, ele consegue fazer errado?* Se consegue, falta uma trava. Se só a wiki impede, é um aviso, não um guardrail. Toda trava que falha diz qual é o próximo passo.

---

## Princípio de estágios

O PR é o **commit build**: veredito em cerca de 10 minutos, com erro que o dev corrige na hora (Fowler, "Keep the build fast"). A **suíte noturna** é o estágio secundário, com o que é lento. A **pré-release** é um clone da produção e só recebe um commit que passou na suíte noturna.

**Regra de ouro para decidir onde um teste mora:** *cabe em ~10 min e dá erro acionável para quem abriu o PR?* Sim → PR. Não → noturna.

## Fluxo alvo

```mermaid
flowchart TD
    PR[PR para a main] --> G["Checks guardrail<br/>Requisito vinculado · Estratégia de branch<br/>Revisão exigida · commitlint"]
    G --> CI1["CI estágio 1<br/>lint · typecheck · testes unitários"]
    CI1 --> CI2["CI estágio 2<br/>funcionais · migrations · OpenAPI"]
    CI2 --> CI3["CI estágio 3<br/>segurança"]
    CI3 --> CI4["CI estágio 4<br/>empacotar pacote-sha.tar.gz"]
    CI4 -.->|label do revisor| PV[Preview opcional]
    CI4 --> M[Merge na main]
    M -->|CI vermelho na main| MV["Issue main-vermelha<br/>corrigir ou reverter: prioridade zero"]
    M --> N["Suíte noturna<br/>ponta a ponta · carga · segurança completa · restauração"]
    N -->|vermelha| MV
    N -->|verde| C["Status suite-noturna no SHA<br/>tag candidato/AAAA-MM-DD"]
    C --> PRE["Pré-release: VM nossa, Windows Server 2025<br/>runner · mesmo pacote · migrate deploy · /saude<br/>rollback automático"]
    PRE --> PRR[PR automático pre-release → release]
    PRR --> AP{Gate manual<br/>aprovação + merge}
    AP --> PROD["Produção: servidor da prefeitura<br/>mesmo pacote e deploy.ps1 (runner ou TI)<br/>tag versao/AAAA-MM-DD"]
    PROD --> MON[Monitoramento]
    MON --> AO[Alerta operacional]
    AO --> INC[Incidente + runbook]
    HF[Hotfix] -->|CI obrigatório, pula só a pré-release| PROD
    HF -.->|PR de volta e issue pós-hotfix| M
```

---

## Fases

Legenda: **pronto** = em PR, validado; **rascunho** = escrito e desabilitado, não validado; **pendente** = não começou ou depende de decisão.

### Fase 0: docs alinhadas à realidade (pronto)

- Página [[Integração contínua|Integracao-continua]] reescrita para o pipeline real: jobs, Node 24 via `.nvmrc`, checks de processo, critério "PR rápido × noturna", ruleset com `CI ok`.
- [[Banco de dados|Banco-de-dados]]: Repository Pattern como meta com migração gradual (18 services injetam `PrismaService`); staging descrito como preview e pré-release como previsto; RPO/RTO como decisão pendente; números de capacidade sem requisito removidos; link do relatório de carga corrigido; tabela "como a CI cumpre a 3.3".
- [[Gestão de Processo|Gestão-de-Processo]] e Processos da equipe: CI e padrão de commit atuais.
- PR: `docs(SCRUM-127)`, com a cópia em `docs/`.

### Fase 1: CI vira portão (pronto, PR #116)

- `testes` e `migrations` religados. O motivo do `if: false` (enum `ESTACAO_NAO_CADASTRADA`) já estava resolvido.
- Testes unitários e funcionais do backend e do frontend rodam no PR. Os jobs mais longos levaram cerca de 2,5 min no runner, bem abaixo da meta.
- Causas reais das falhas, corrigidas: funcionais rodando em paralelo num banco só (`--runInBand`), contagens da tabela de auditoria inteira, teste desatualizado em relação à UC11-R5, e testes unitários que dependiam do `.env` local.
- Node 24 em todos os jobs, lido do `.nvmrc`.
- **Unitários a cada push em qualquer branch** (`testes-unitarios.yaml`), antes do PR: só a aplicação que a branch alterou. Roda no GitHub, então não dá para pular com `--no-verify`, como daria com um hook local.
- Mensagens com o próximo passo: `CI ok`, Requisito vinculado, Revisão exigida e imutabilidade de migration.

### Fase 2: main vermelha, visibilidade e métricas (pronto, PR #116)

- `main-vermelha.yaml`: issue automática (label `main-vermelha`) quando o CI ou a suíte noturna falha na main; fecha sozinha no verde.
- Tempo de cada job no resumo do run (`CI ok`).
- Badges do CI e da suíte noturna no README.
- `.github/scripts/metricas-ci.sh` (sugestão): duração, taxa de falha e idade dos PRs.

### Fase 3b: suíte noturna e portão do candidato (pronto, PR #116)

- `suite-noturna.yaml`: 02:00 de Brasília (`0 5 * * *` UTC) e manual, sempre na main, e não roda se o HEAD já passou. Reaproveita o `ci.yaml` via `workflow_call`.
- Conteúdo: CI sem filtro; segurança completa (informativa); pilha real com Postgres/PostGIS, Mosquitto, API, ingestão, tratamento e front; Playwright sem API falsa; simulador MQTT; carga leve com limites em variáveis; restauração testada.
- Verde: status `suite-noturna` no SHA e tag `candidato/AAAA-MM-DD`. Vermelha: issue.
- `verificar-candidato.yaml`: falha se o SHA não tem o status verde. O deploy usa o SHA testado, não o HEAD.

### Fase 3: mais etapas no pipeline (parcial: PR #116)

- **Segurança:** `npm audit --audit-level=high` e gitleaks rodam na suíte noturna, informativos. Na primeira execução local houve 12 achados high/critical no backend, 4 no front e 3 possíveis segredos no histórico (um JWT num `cookie.txt` antigo e dois exemplos no README do backend). **Viram bloqueantes quando os achados high/critical forem zerados**, e então também entram no PR.
- **Empacotar (pronto, PR #116):** o job `Empacotar` gera `pacote-<sha>.tar.gz` (builds, lockfiles, `prisma/`, `VERSAO`) e o SHA-256 como artefato, só em push na main e na suíte noturna. É o pacote que a pré-release e a produção instalam; foi testado instalando numa pasta limpa com `npm ci --omit=dev`. **Limite:** o Next.js grava `NEXT_PUBLIC_API_URL` no bundle. Se a pré-release e a produção tiverem URLs de API diferentes, o pacote do front difere entre elas (decisão pendente abaixo).
- **Lint contra `PrismaService` em service novo**, com lista de exceções para os 18 atuais. *Pendente* até a decisão sobre o Repository Pattern.

### Fase 3c: banco, da política para a trava (parcial: PR #116)

| Regra da política | Trava | Situação |
|---|---|---|
| 3.3: validate, migrations do zero, diff, seed, imutabilidade | job `migrations` | pronto (#116) |
| 3.3: trigger `trg_avaliar_alertas_lote` e PostGIS | testes funcionais | parcial: falta spec dedicada (tarefa) |
| 6.2: restauração testada | suíte noturna (`restauracao`) | pronto (#116), com dados de seed |
| 7.2: double check de mudança crítica | check `Double check de banco`: exige o link do Confluence no corpo do PR que altera `prisma/migrations/**`; bloco "Banco de dados" no template | pronto (#116); o check não lê as assinaturas, quem confere é o revisor |
| 1.2: versões por ambiente | mesma imagem no compose e no CI; no servidor, o `deploy.ps1` imprime as versões do Node e do Prisma | CI pronto; servidor no SCRUM-29 (falta imprimir PostgreSQL e PostGIS) |
| 3.8: janela de sprint | acordo do time, sem automação por data | documentado, com exceções |

### Fase 4: pré-release e CD (pronto no repositório, SCRUM-29; falta a VM)

- **Windows Server 2025** nos dois ambientes (a prefeitura não usa Linux). A **pré-release é uma VM nossa**, igual à produção, para ensaiar cada versão antes da prefeitura.
- **Promoção automática** (`deploy-pre-release.yaml`): o fim da suíte noturna verde dispara a promoção. Ela confere o candidato, avança a branch `pre-release` (só fast-forward), instala na VM e abre ou atualiza o PR `pre-release → release`.
- **Deploy pelo runner do GitHub no servidor** (rótulo `datapanic-<ambiente>`): só conexões de saída, sem SSH nem porta aberta. `deploy-vm.yaml` confere o pedido no GitHub e manda o runner rodar o `infra/servidor/deploy.ps1`, que vai dentro do pacote: SHA-256, junction `current`, migrate com o Prisma do lockfile, restart, `/saude`, rollback automático, `-Rollback` manual e `deploys.log`.
- **Servidor:** `infra/servidor/preparar-servidor.ps1` (serviços do Windows via WinSW conferido por SHA-256, permissões mínimas para o runner, Caddy, firewall) e o `.env` de exemplo. Manual de instalação, seção 7.
- **URL da API decidida:** `/api` relativa na mesma origem, com o Caddy como proxy; o mesmo pacote serve os dois ambientes. O websocket de alarmes usa o prefixo no `path`.
- **Validado:** `testar-instalacao-windows.yaml` ensaia num `windows-2025` do GitHub a preparação, deploy A, deploy B, deploy C quebrado (volta sozinho para B), rollback manual para A, Caddy roteando `/api` e o `deploys.log`. O ensaio pegou um bug real: o PowerShell 5.1 lia os `.ps1` sem BOM como ANSI. **Falta:** o ensaio com o pacote real, PostgreSQL e o runner na VM.

### Fase 5: release e hotfix (pronto no repositório, SCRUM-29)

- `release.yaml`: dispara no merge do PR `pre-release → release`. O **gate manual é o PR**: a ruleset exige aprovação, o status `pre-release` e merge commit. Publica a tag `versao/AAAA-MM-DD` com o changelog e anexa o pacote, o `.sha256` e o `deploy.ps1`. Produção **automática** com runner na prefeitura (`PRODUCAO_AUTOMATICA`), ou **manual** pela TI com esses anexos.
- `rollback.yaml`: rollback manual por ambiente pelo runner, que abre issue de incidente. No modo manual: `C:\datapanic\bin\deploy.ps1 -Rollback`.
- `hotfix.yaml`: gate humano no Environment `aprovacao-hotfix` (o hotfix não tem o PR de release).
- **Regra única de assinaturas:** hotfix: 1 dev assina; mudança crítica de banco: 2 devs (double check, política de banco 7.2).

### Fase 6: monitoramento e incidentes (docs; implementação depende da VM)

Ver [[Monitoramento e observabilidade|Monitoramento-e-observabilidade]]. "**Alerta operacional**" é o nome do aviso para os mantenedores, para não confundir com alerta e alarme do domínio.

| Variável | Decisão (limite) | Ação |
|---|---|---|
| Estação sem publicar | pendente | alerta operacional por e-mail aos mantenedores |
| Atraso ingestão → medida | pendente (P18/P19) | alerta operacional; abrir incidente se persistir |
| Taxa de `leituras_erro` | pendente | alerta operacional |
| Tempo do alarme (medida → alarme) | pendente | alerta operacional |
| `/saude` da API, ingestão ou tratamento | fora do ar por N verificações | alerta operacional + runbook de reinício |
| Broker fora | fora do ar por N verificações | alerta operacional + runbook do broker |

O monitoramento não pode morar no servidor principal: se ele cai, o aviso cai junto. **Critério de aceite: o "teste da tomada".** Desligar um serviço e medir três tempos: até detectar, até alguém saber e até agir.

---

## Dependências

```mermaid
flowchart LR
    F1[Fase 1<br/>CI portão] --> F2[Fase 2<br/>main vermelha]
    F1 --> F3b[Fase 3b<br/>suíte noturna]
    F2 --> F3b
    F3b --> F4[Fase 4<br/>pré-release]
    F3[Fase 3<br/>empacotar] --> F4
    VM[(VM)] --> F4
    F4 --> F5[Fase 5<br/>release/hotfix]
    VM --> F6[Fase 6<br/>monitoramento]
```

## Decisões pendentes

Nenhum destes valores é inventado aqui. Até a decisão, eles ficam como variável ou placeholder.

| Decisão | Quem decide | Onde entra |
|---|---|---|
| Versão do Node (proposta: 24, já no `.nvmrc`) | time | `.nvmrc` |
| Limites de carga e latência (P18/P19; hoje: p95 ≤ 2 s do plano de QA, com proposta de 10 s) | cliente + time | variáveis `CARGA_*` do repositório |
| Quando a segurança vira bloqueante (proposta: quando zerar high/critical) | time | `suite-noturna.yaml` e `ci.yaml` |
| ~~URL da API no front empacotado~~ decidido: `/api` na mesma origem, Caddy como proxy (SCRUM-29) | time | `ci.yaml`, `infra/servidor/Caddyfile.modelo` |
| ~~Destino da VM~~ decidido: servidor local da prefeitura, sem nuvem ([[Infraestrutura e Deploy|Infraestrutura-e-Deploy]]) | cliente/infra | Fase 4 |
| Pré-release em máquina separada ou VM no mesmo servidor; link de internet para 100 mil usuários | prefeitura | [[Infraestrutura e Deploy|Infraestrutura-e-Deploy]] |
| Repository Pattern: regra ou meta gradual | time | política de banco 1.5, lint da Fase 3 |
| RPO/RTO, frequência e retenção de backup, quem executa o backup | cliente | política de banco 6 |
| Quem aprova a produção | time + PO | ruleset da `release` (aprovação do PR) e Environment `aprovacao-hotfix` |

## Ações manuais (admin do repositório)

1. **Ruleset da main:** exigir `CI ok`, `Estratégia de branch`, `Requisito vinculado`, `revisao/aprovada` e `Double check de banco` (#116). Os jobs novos entram pelo `needs` do `CI ok`, então não é preciso listá-los.
2. **Variáveis** (Settings → Secrets and variables → Actions → Variables), opcionais: `CARGA_TAXAS`, `CARGA_ESTACOES`, `CARGA_DURACAO_S`, `CARGA_LIMITE_P95_MS`.
3. **Tags:** se houver ruleset de tags, permitir que o `github-actions` crie `candidato/*`.
4. **CD** (manual de instalação, seção 7.4). **Feito em 2026-11-17:** Environments `pre-release`, `producao` e `aprovacao-hotfix` (revisores), rulesets da `pre-release` e da `release`, aprovação obrigatória de workflow de fork. **Falta:** liberar "Allow GitHub Actions to create and approve pull requests" na organização e no repositório; registrar o runner na VM; preencher `URL_SAUDE`; por último `CD_HABILITADO=true`.
5. **Destinatários dos alertas operacionais** (Fase 6).
6. **Jira:** cada tarefa precisa do link "Relates" para um Requisito, ou o check Requisito vinculado falha.

---

[[Início|Home]]
