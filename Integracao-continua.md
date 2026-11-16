# Integração contínua (CI)

CI é a prática de integrar o código de todo mundo na main com frequência, idealmente várias vezes por dia, com validação automática a cada integração. Não é o nome da ferramenta de pipeline: é a prática.

Esta página cobre o conceito, o fluxo trunk-based que o time adota e a implementação concreta do pipeline neste repositório.

---

## 1. O conceito

A ideia central é **manter o branch principal sempre funcional** e encurtar ao máximo o tempo entre escrever um código com defeito e descobrir esse defeito.

### Ciclo básico

1. O desenvolvedor envia um commit ou abre um Pull Request
2. O servidor de CI detecta o evento e inicia o pipeline
3. Um ambiente limpo é provisionado, o código é clonado e as dependências instaladas
4. As verificações rodam
5. O resultado aparece no Pull Request. Se algo falhar, o merge é bloqueado

### Por que usar

- **Detecção precoce de erros** — o defeito é encontrado em minutos, não semanas depois
- **Menos conflitos de merge** — integrações pequenas e frequentes evitam divergências grandes entre branches
- **Fim do "na minha máquina funciona"** — o build roda sempre em ambiente limpo e padronizado

### CI, Delivery e Deployment

- **Continuous Integration** — integrar e verificar o código automaticamente a cada alteração
- **Continuous Delivery** — manter o código sempre pronto para publicação, com deploy acionado manualmente
- **Continuous Deployment** — todo commit aprovado no pipeline vai para produção automaticamente

Este projeto implementa **apenas CI**. O pipeline verifica o código, mas não publica nada em nenhum ambiente. Ver [[Entrega contínua e deploy|Entrega-continua-e-deploy]] para o que está previsto.

### O problema que a prática resolve

Integração é trabalho, e esse trabalho não desaparece: ele é feito agora, em pequenas doses, ou depois, tudo de uma vez. A diferença é que o custo do "depois" cresce de forma desproporcional ao tempo de espera, e chega imprevisível — sempre no pior momento.

Integrar todo dia não é disciplina pela disciplina. É trocar um risco grande, raro e difícil de estimar por um custo pequeno, frequente e previsível.

### As peças se sustentam mutuamente

- Integrar todo dia só é seguro se o build for confiável
- O build só é executado a cada commit se for rápido
- O build rápido só tem valor se o vermelho for tratado na hora
- Tratar o vermelho na hora só é viável se cada commit for pequeno

Quando uma dessas peças falha, as outras degradam em sequência. Build lento leva a integrar menos; integrar menos leva a commits grandes; commits grandes tornam a quebra mais difícil de diagnosticar; e a essa altura o time já voltou ao modelo anterior sem ter decidido nada.

---

## 2. Trunk-based

### Por que saímos de feature branch

- **Merge tardio e doloroso** — quanto mais tempo uma branch vive isolada, mais ela diverge da main
- **Conflitos semânticos escondidos** — o Git resolve conflito de texto, mas duas branches podem alterar comportamentos que colidem sem gerar conflito algum
- **Feedback tardio** — o problema de integração só aparecia no fim da feature, quando já era caro corrigir
- **PRs gigantes** — branch longa gera PR grande, difícil de revisar de verdade
- **Falsa sensação de isolamento** — trabalhar isolado não protege ninguém, só adia o encontro com o resto do código
- **Custo imprevisível** — o esforço de integração não aparece na estimativa e chega concentrado no fim

O problema não era a branch, era o tempo que ela vivia. Branch de duas horas não causa nenhum desses problemas; branch de duas semanas causa todos. A pergunta é sempre quanto tempo o código fica fora da main, não se existe branch.

Vale reconhecer o que se perde: a branch dava liberdade para experimentar sem afetar ninguém, e servia de portão natural. Sob trunk-based, a liberdade vira commit local e branch curta ocasional; o portão vira build auto-testável e revisão rápida. Se esses substitutos não existirem, a mudança é perda líquida.

### Regras da main

A regra que resume as outras: **a main está sempre liberável**. Em qualquer momento, o commit mais recente pode ir para produção sem checagem adicional. Sem essa garantia, não há deploy contínuo, o hotfix precisa de branch própria e cada liberação volta a exigir verificação manual.

1. A main nunca fica com o build quebrado. Se quebrar, é prioridade zero
2. Todo commit passa por revisão — ver [[Processos da equipe|Processos-da-equipe]]
3. Funcionalidade incompleta não fica visível ao usuário final: use feature toggle
4. Ninguém faz `push --force` na main
5. Reverter commit problemático é opção válida e rápida, melhor que deixar a main instável tentando corrigir ao vivo
6. O histórico da main é público e permanente: nada de reescrever o que já foi empurrado

A main não é branch de trabalho pessoal, nem depósito de código que "depois eu arrumo". Cada commit ali é assumido pelo time inteiro.

As regras só funcionam se o time confiar nelas de fato. Quando alguém contorna a revisão porque a mudança era pequena, a main deixa de ser confiável para todo mundo. O custo não é o bug daquela vez: é que, a partir dali, ninguém mais sabe se o verde significa revisado, e a próxima pessoa a ter pressa terá um precedente.

Regra que depende de disciplina decai; regra configurada no repositório não. Vale automatizar pelo menos o bloqueio de force push e o impedimento de merge com pipeline vermelho — mas cuidado ao adicionar proteção além disso: cada exigência nova vira espera, e espera vira lote.

### Integrar na main todo dia

Regra prática: nenhum trabalho fica isolado do resto do código por mais de um dia. Um dia é o teto, não a meta — sempre que um trecho funcionar e o build passar, ele pode ir. O critério não é "a história está pronta", é "isto não quebra nada e faz sentido sozinho".

Integrar é nos dois sentidos. Empurrar o próprio código é metade; a outra é puxar o dos outros com frequência. Quem só empurra no fim do dia e nunca atualiza a cópia local continua acumulando divergência, só que sem perceber.

**As desculpas mais comuns:**

- *"Ainda não está pronto"* — use toggle. Pronto para integrar não é o mesmo que pronto para o usuário
- *"Está feio, vou limpar antes"* — limpe na main, em outro commit
- *"Vai quebrar o build de alguém"* — se quebra, não está pronto para integrar de qualquer forma
- *"É só mais um dia"* — costuma ser o primeiro de três

Nenhuma delas é má-fé. Todas são o mesmo reflexo, herdado do fluxo de branch, de só mostrar o trabalho quando ele estiver apresentável.

### Commits pequenos e frequentes

Um bom commit faz uma coisa só, descrita em uma frase; mantém o build passando; é revisável em poucos minutos; e segue o padrão de mensagem do time.

**Pequeno é sobre coerência, não sobre linhas.** Renomear um método usado em quarenta arquivos é um commit grande e perfeitamente pequeno no sentido que importa. O teste é a mensagem: se ela precisa de "e também", provavelmente são dois commits; se fica vaga — "ajustes", "correções" — é porque há várias mudanças empilhadas.

**Separe mudança mecânica de mudança de comportamento.** Renomeação, movimentação de arquivo e reformatação em massa vão em commit próprio. Misturar produz um diff em que a mudança relevante fica escondida entre centenas de linhas irrelevantes.

Commit pequeno que fica na máquina por três dias não ajuda ninguém. Um hábito prático é perguntar, ao fim de cada trecho que funciona, se dá para empurrar agora. Quando a resposta for não porque quebraria alguma coisa, geralmente falta uma toggle ou uma abstração, não mais tempo de trabalho local.

### Build quebrado é prioridade zero

Enquanto a main está vermelha, ninguém consegue integrar com confiança: o problema de uma pessoa vira o problema do time inteiro.

- Build quebrado interrompe qualquer outro trabalho até ser corrigido ou revertido
- Quem quebrou tem a responsabilidade primária de corrigir, e qualquer pessoa pode e deve ajudar
- Se a correção não for óbvia em poucos minutos, reverta e investigue com calma
- Não se empilham novos commits sobre uma main quebrada, ainda que "não relacionados" — isso mistura causas e atrasa o diagnóstico
- Quem quebrou e precisou sair não deixa a main vermelha esperando: avise alguém, ou reverta antes

**Reverter não é punição.** Revert é operação de rotina. O código não se perde, volta em seguida corrigido, e a main fica utilizável enquanto isso. Um time que trata revert como constrangimento acaba com pessoas tentando consertar às pressas sob pressão, o que costuma produzir a segunda quebra.

Sinais de que a regra virou letra morta: notificações vermelhas antigas que ninguém abriu; alguém perguntando "a main está quebrada?" antes de começar; um teste que "sempre falha" e todo mundo sabe qual é; revert evitado porque dá trabalho explicar.

### Build de dez minutos

Dez minutos é meta prática, não número mágico: é mais ou menos o tempo que alguém consegue esperar sem perder o contexto. Quando o build demora mais, as pessoas passam a integrar com menos frequência para evitar a espera, e isso corrói a integração contínua pela raiz.

Como manter o build rápido:

- Testes unitários, que são a maioria, rodam em paralelo e não dependem de rede ou banco real
- Suítes lentas rodam separadas — ver [[Testes|Testes]]
- Etapas independentes rodam em paralelo entre si, não em série
- Dependências e artefatos são cacheados entre execuções
- O que falha rápido roda primeiro: lint e typecheck antes da suíte longa

**O tempo que conta é do commit ao veredito**, não o tempo de execução da suíte. Fila por falta de runner, provisionamento de ambiente e etapas sequenciais entram na conta. É comum um time otimizar os testes e o tempo percebido não mudar, porque o gargalo era a fila.

Tempo de build cresce sozinho, um teste de cada vez, e ninguém percebe o dia em que passou do limite. Acompanhar a tendência é mais eficaz do que reagir quando já está insuportável.

### Conflitos semânticos: o que o merge não pega

Merge sem conflito de texto não significa que o código continua correto. Duas mudanças podem alterar arquivos diferentes, sem nenhum conflito textual, e ainda assim quebrar o comportamento quando combinadas:

- Uma pessoa renomeia um campo; outra adiciona código novo usando o nome antigo, em arquivo diferente
- Uma pessoa muda o comportamento de uma função; outra escreve uma chamada que dependia do comportamento anterior
- Duas validações corretas isoladamente violam juntas uma regra de negócio
- Uma pessoa altera o valor padrão de uma configuração; outra assume o padrão antigo

**Por que o compilador não salva:** em linguagem de tipagem estática, parte desses casos aparece na compilação. Isso cobre o erro de referência, não o de significado. Mudança de contrato semântico — a função passa a retornar lista vazia em vez de nulo, o campo passa a estar em centavos em vez de reais — compila perfeitamente e quebra em execução. A defesa é teste que exercita comportamento.

Conflito semântico só aparece quando o código roda: não está no diff, não está no review. Integrar todo dia reduz a janela em que duas mudanças incompatíveis convivem sem se encontrar.

O que reduz a incidência: avisar antes de mudar o que é compartilhado (contrato, interface, valor padrão); usar expand/contract quando o contrato muda; manter testes nos pontos de junção entre módulos; puxar da main com frequência, e não só na hora de empurrar.

---

## 3. Técnicas que viabilizam a integração diária

### Feature toggles

Uma chave que liga e desliga um comportamento em tempo de execução, sem novo deploy. É a principal ferramenta que permite integrar código incompleto na main sem expor nada quebrado ao usuário.

**Tipos:** *release toggle* esconde funcionalidade em desenvolvimento (vida curta); *ops toggle* liga e desliga algo por segurança operacional (pode viver mais); *experiment toggle* controla exposição parcial; *permission toggle* controla acesso por tipo de usuário. Os dois primeiros são temporários e devem sair; os dois últimos são parte do produto. Confundir os quatro é a origem da bagunça.

**Toda release toggle nasce com data de validade.** Registre quem é o responsável, qual a condição para removê-la e até quando. Sem isso, a remoção depende de alguém lembrar, e ninguém lembra — por isso está na Definition of Done.

**Toggle esquecida é cara.** Cada toggle ativa dobra os caminhos possíveis do código; duas toggles independentes na mesma área geram quatro combinações, e apenas algumas foram testadas de verdade. O custo não é a linha do `if`: é que ninguém mais consegue afirmar com segurança como o sistema se comporta.

**Como escrever código com toggle:** um ponto de decisão, o mais alto possível, em vez de `if` espalhado por várias camadas; caminho novo e antigo permanecem funcionais enquanto a toggle existir; o padrão é desligado; nome que diz o que ela controla, não o número do ticket.

**Remover** significa apagar o caminho antigo e o ponto de decisão, não fixar o valor como verdadeiro. O momento é quando ela está ligada para todo mundo e estável há tempo suficiente para que ninguém pense em desligá-la.

<!-- DEFINIR: onde as toggles são configuradas, e quem pode alterá-las em produção -->

### Branch by abstraction

Técnica para substituir um componente — biblioteca, implementação, serviço — sem branch isolada. A separação acontece por uma camada de abstração no código, não pelo Git.

1. Cria-se uma abstração na frente da implementação atual
2. O código existente passa a usar a implementação através dessa abstração. **Este passo já vai para a main com segurança**, porque o comportamento não muda
3. A nova implementação é desenvolvida atrás da mesma abstração, de forma incremental
4. Quando pronta, troca-se qual implementação a abstração usa, geralmente via toggle
5. Depois de validada, a implementação antiga e a abstração temporária são removidas

O passo 2 é o que torna a técnica possível: uma vez que todo o código passa pela abstração, a substituição vira mudança de um ponto só. O passo 5 é o que costuma não acontecer — sem ele, o sistema fica com duas implementações vivas e uma abstração que já não abstrai nada.

Não é obrigatório trocar tudo de uma vez: a abstração permite rotear parte do tráfego para a nova implementação enquanto o resto segue no caminho antigo.

### Keystone interface

Em uma mudança grande, dividida em vários commits pequenos, o keystone é a última peça que ativa o novo comportamento — como a pedra-chave de um arco.

A maior parte do trabalho entra inerte: código novo que existe mas ainda não é chamado por ninguém. O caso clássico é construir de trás para frente — modelo, lógica e persistência primeiro, e nada disso é alcançável porque a tela, a rota ou o item de menu ainda não existem. A peça final é a interface.

Isso permite revisar e integrar a maior parte do trabalho aos poucos, com risco baixo, e concentrar atenção extra no único commit que de fato muda o comportamento em produção. Também torna a reversão trivial.

**Keystone ou toggle?** O keystone é mais simples: não exige infraestrutura de configuração, nem registro, nem remoção posterior. A toggle é melhor quando é preciso ligar e desligar sem deploy, liberar para parte dos usuários, ou reverter em segundos durante um incidente. Nada impede combinar os dois.

O risco é o código inerte esquecido: se o keystone nunca é colocado, sobra código morto que ninguém executa e que passa a ser mantido, refatorado e lido sem propósito — e, ao contrário da toggle, sem nem um registro dizendo que aquilo está pendente.

### Parallel change (expand / contract)

Para mudança de contrato de dado. Ver [[Banco de dados|Banco-de-dados]].

### Quando ainda cabe uma branch curta

Trunk-based não significa proibir branch. Significa que branch de feature de vida longa não é o padrão. Casos aceitáveis: um commit único ainda sendo ajustado antes de abrir o PR; experimentação rápida que talvez nem vire commit; hotfix que precisa de isolamento momentâneo; mudança sem passo intermediário seguro.

Uso incorreto é a branch que vive mais de um dia, acumula mais de um commit logicamente distinto, ou está esperando outra coisa terminar antes de poder integrar. Aí ela virou feature branch disfarçada.

Antes de criar, verifique se há alternativa dentro da main: toggle para comportamento incompleto, branch by abstraction para substituição demorada, expand/contract para mudança de contrato, keystone para código pronto que não deve ficar acessível ainda. A branch é a última opção, não a primeira.

Se for necessária, puxe a main para dentro dela pelo menos uma vez por dia, e combine um prazo ao criá-la.

**Exceção precisa ser visível.** O risco não é a branch pontual, é o acúmulo silencioso de exceções. Uma por semana, sempre justificada, e em dois meses o time voltou ao fluxo anterior sem ter decidido nada.

---

## 4. A CI neste projeto

> Estado depois do merge do PR #116 (SCRUM-127). O plano completo, com o que ainda é roadmap, está em [[Roadmap DevOps|Roadmap-DevOps]].

### Estrutura do repositório

Monorepo com dois subprojetos independentes, cada um com seu próprio `package.json` e `package-lock.json`:

```
.
├── .nvmrc                       # versão do Node de todos os jobs (24)
├── .github/
│   ├── pull_request_template.md
│   ├── scripts/
│   │   ├── detectar-alteracoes.sh   # qual arquivo liga qual job
│   │   ├── pilha-e2e.sh             # pilha real da suíte noturna
│   │   └── metricas-ci.sh           # métricas do CI (sugestão)
│   └── workflows/
│       ├── ci.yaml                  # o pipeline (PR, push na main e suíte noturna)
│       ├── testes-unitarios.yaml    # unitários a cada push em qualquer branch
│       ├── suite-noturna.yaml       # estágio secundário
│       ├── verificar-candidato.yaml # portão da pré-release
│       ├── main-vermelha.yaml       # issue quando a main quebra
│       ├── estrategia-branch.yaml   # check "Estratégia de branch"
│       ├── rastreabilidade-requisito.yaml # check "Requisito vinculado"
│       ├── revisao-exigida.yaml     # status "revisao/aprovada"
│       ├── requisitos-no-commit.yaml
│       ├── concluir-tarefa.yaml
│       └── publicar-staging.yaml    # preview por label (não é ambiente)
├── kernelpanic-backend/         # API NestJS + serviços de ingestão e tratamento
└── frontend/frontend/           # Next.js
```

O arquivo de workflow fica em `.github/workflows/` porque esse caminho é fixo: é onde o GitHub Actions procura as definições de pipeline.

### Estágios: o que roda no PR e o que roda à noite

O pipeline é dividido em estágios (Fowler, *deployment pipeline*). O PR é o **commit build**: precisa dar o veredito em cerca de 10 minutos, com um erro que o dev corrige na hora. O que é lento ou precisa da pilha inteira vai para a **suíte noturna**, que roda sobre a main.

**Critério para decidir onde um teste mora:** *cabe em ~10 min e, quando falha, dá um erro acionável para quem abriu o PR?* Se sim, PR. Se não, noturna. Todo job novo no PR passa por essa pergunta, e o `CI ok` publica no resumo do run a duração de cada job para acompanhar a tendência.

| Estágio | Quando | O que roda | Tempo medido |
|---|---|---|---|
| Unitários na branch | todo push em qualquer branch (fora `main` e `staging`), antes mesmo do PR | testes unitários da aplicação que a branch alterou desde a main (`testes-unitarios.yaml`) | ~25 s backend, ~75 s front |
| Checks de processo | todo PR | Estratégia de branch, Requisito vinculado, Revisão exigida (e o commitlint local, no `commit-msg`) | segundos |
| CI (commit build) | todo PR e push na main | lint, typecheck, build, OpenAPI/Spectral, testes unitários e funcionais (back e front), migrations do zero + diff + seed | maior job ~2,5 min (#116) |
| Suíte noturna | 02:00 de Brasília, na main | CI inteiro sem filtro, segurança completa, pilha real (ponta a ponta, simulador MQTT, carga leve, restauração do banco) | ~70 s a pilha, localmente |
| Pré-release e produção | roadmap | mesmo pacote, só muda a configuração | — |

### Quando o pipeline roda

```yaml
on:
  push:
    branches: [main]
    paths-ignore: ['docs/**', '*.md', '.github/*.md']
  pull_request:
    branches: [main]
  workflow_call:   # a suíte noturna chama o mesmo pipeline
```

O gatilho por PR é o mais importante: é ele que bloqueia o merge de código quebrado.

### Os jobs

| Job | Nome exibido no PR | Função |
|---|---|---|
| `alteracoes` | Detectar alterações | Decide quais dos outros jobs rodam, a partir dos arquivos alterados. |
| `backend` | Backend (NestJS) | Lint, typecheck, build da API e dos serviços, contrato OpenAPI gerado e validado com Spectral. |
| `testes` | Testes (NestJS) | Testes unitários e funcionais (Postgres/PostGIS real, em série). |
| `migrations` | Banco e Migrations | Imutabilidade das migrations, `prisma validate`, migrations em banco vazio, `migrate diff --exit-code`, seed. |
| `frontend` | Frontend (Next.js) | Lint, typecheck e build. |
| `frontend-testes` | Testes (Next.js) | Vitest e Playwright (com a API interceptada no navegador). |
| `pacote` | Empacotar | Só em push na main e na suíte noturna: `pacote-<sha>.tar.gz` + SHA-256 como artefato, o mesmo que a pré-release e a produção instalam. |
| `ci-ok` | CI ok | O único check exigido na main. Falha se algum job falhou ou foi cancelado, diz qual e como reproduzir, e publica o tempo de cada job. |

O `alteracoes` roda primeiro; os outros rodam em paralelo, em runners separados. Um job novo entra no portão só por estar no `needs` do `ci-ok`, sem mexer na ruleset.

| O PR altera | Rodam |
|---|---|
| `frontend/frontend/**` (código, testes, configs de build) | Frontend e Testes (Next.js) |
| `kernelpanic-backend/src`, `servicos`, `test` | Backend e Testes (NestJS) |
| `kernelpanic-backend/prisma/**`, `package.json`, lockfile | Backend, Testes e Banco e Migrations |
| `ci.yaml`, `detectar-alteracoes.sh` ou `.nvmrc` | todos: a mudança é nas próprias regras |
| só README, `docs/` ou outros arquivos fora das aplicações | nenhum |

A regra completa e comentada está em `.github/scripts/detectar-alteracoes.sh`, que dá para testar localmente: `git diff --name-only main | bash .github/scripts/detectar-alteracoes.sh`.

**Job pulado conta como aprovado.** Isso é intencional, por causa do filtro, mas tem um custo: um job desligado de propósito (`if: false`) também passaria despercebido. Por isso nenhum job do CI pode ser desligado sem uma issue aberta e um prazo para religar. Foi o que aconteceu até o #116: `testes` e `migrations` ficaram com `if: false` por um motivo que já não existia.

### Versão do Node

Todos os jobs leem a versão do `.nvmrc` da raiz (`node-version-file: .nvmrc`): **Node 24**. É uma fonte só para o CI e para quem usa `nvm`/`fnm` localmente. Os testes do backend precisam de Node ≥ 24.9 (`@nestjs/common@12` é ESM-only e o Jest só delega para o `require(esm)` nativo a partir dessa versão).

### Etapas do job `backend`

| # | Etapa | Comando | O que detecta |
|---|---|---|---|
| 1 | Instalar dependências | `npm ci` | lockfile dessincronizado do `package.json` |
| 2 | Gerar Prisma Client | `npm run prisma:generate` | schema inválido |
| 3 | Lint | `npm run lint` → `oxlint src/ servicos/ test/` | padrões de código, promessa não aguardada |
| 4 | Typecheck | `npm run typecheck` → `tsc --noEmit` | incompatibilidade de tipos, import quebrado |
| 5 | Build | `npm run build` → `nest build` | falha de compilação |
| 6 | Build dos serviços | `npm run build:servicos` | ingestão e tratamento (vão para VPS próprias) |
| 7 | Contrato OpenAPI | `openapi:gerar` + `openapi:validar` (Spectral, falha em aviso) | rota sem documentação, especificação inválida; o contrato fica como artefato |

### Etapas do job `testes`

Sobe `postgis/postgis:16-3.4` (a mesma imagem do `docker-compose.yml`) como *service container*.

| # | Etapa | Comando | O que detecta |
|---|---|---|---|
| 1 | Testes unitários | `npm run test` (~10 s) | regressão de lógica, com o Prisma mockado |
| 2 | Testes funcionais | `npm run test:functional` (~60 s) | regressão de comportamento da API contra o banco real |

Os funcionais recriam o banco `kernelpanic_test` no `globalSetup` e rodam **em série** (`--runInBand`): as specs dividem esse banco e, em paralelo, uma contava os registros da outra. Os padrões de teste (`JWT_SECRET`, limites, MQTT desligado) vêm de `test/bootstrap.ts` nas duas suítes, então nada depende do `.env` de quem roda.

### Etapas do job `frontend-testes`

| # | Etapa | Comando | O que detecta |
|---|---|---|---|
| 1 | Testes unitários | `npm run test` (Vitest, jsdom) | funções, hooks e componentes |
| 2 | Testes funcionais | `npm run test:functional` (Playwright) | telas no build de produção, com a API interceptada |

Os funcionais do front **não são ponta a ponta**: a API é falsa. O ponta a ponta com a pilha real está na suíte noturna (`npm run test:e2e`).

### Etapas do job `migrations`

| # | Etapa | Comando | O que detecta |
|---|---|---|---|
| 1 | Migrations existentes não podem ser alteradas (só PR) | `git diff --diff-filter=MDR` sobre `prisma/migrations` | migration já mergeada editada, apagada ou renomeada |
| 2 | Validar schema | `prisma validate` | erro no `schema.prisma` |
| 3 | Aplicar migrations em banco vazio | `prisma migrate deploy` | SQL inválido, extensão indisponível, ordem quebrada |
| 4 | Diferença entre schema e migrations | `prisma migrate diff --exit-code` | schema e migrations dessincronizados |
| 5 | Seed | `npm run db:seed` | seed quebrado por mudança de schema |

### Checks de processo (guardrails)

Ficam fora do `ci.yaml` porque reagem a eventos que o pipeline não quer (edição de título, review). Cada um, quando falha, diz o próximo passo.

| Check | Workflow | O que garante |
|---|---|---|
| Estratégia de branch | `estrategia-branch.yaml` | destino `main`, branch `tipo/SCRUM-{ID}-descricao`, título e commits `tipo(SCRUM-{ID}): descrição`, mesmo ID na branch e no título |
| Requisito vinculado | `rastreabilidade-requisito.yaml` | toda tarefa da branch e dos commits ligada a um Requisito no Jira; publica o mapa no PR e em cada commit |
| `revisao/aprovada` | `revisao-exigida.yaml` | 1 aprovação de quem não é o autor, no commit atual; PR `docs` só de documentação dispensa |
| Double check de banco | `double-check-banco.yaml` | PR que altera `prisma/migrations/**` tem o link do registro de aprovação no Confluence (política de banco 7.2) |
| commitlint (local) | `.husky/commit-msg` + `.commitlintrc.cjs` | a mensagem no padrão antes do commit existir |

Depois do merge: `concluir-tarefa.yaml` move a tarefa para Concluído no Jira e `requisitos-no-commit.yaml` copia o mapa de Requisitos para o commit da main.

### Main vermelha

`main-vermelha.yaml` observa o `CI` e a `Suíte noturna` na main. Na falha, abre uma issue com o label `main-vermelha` (link do run, commit, autor e a regra "corrigir ou reverter, prioridade zero"). Falha nova enquanto ela está aberta vira comentário. A issue fecha sozinha quando o workflow volta a ficar verde. O README mostra o badge do CI e da suíte noturna.

### Suíte noturna e candidato

`suite-noturna.yaml` roda às 02:00 de Brasília (`0 5 * * *` em UTC) e manualmente, sempre na main, e não roda se o HEAD já passou. Ela chama o `ci.yaml` inteiro (sem filtro), roda a segurança completa (informativa por enquanto) e a pilha real (`.github/scripts/pilha-e2e.sh`, que também roda localmente). Se ficar verde, grava o status `suite-noturna` no SHA testado e a tag `candidato/AAAA-MM-DD`. Só um SHA com esse status passa no `verificar-candidato.yaml`, o portão da pré-release.

---

## 5. Decisões de projeto

### Por que lint e typecheck, se o build já compila

O build em TypeScript já é uma verificação forte — `next build` e `nest build` falham diante de erro de tipo. Mas as três etapas respondem perguntas diferentes:

- **Lint** pega o que compila e está errado mesmo assim: efeito do React que dispara render em cascata, promessa não aguardada, navegação fora do padrão do framework
- **Typecheck** roda `tsc --noEmit`, sem gerar artefato. É mais rápido que o build e a mensagem de erro chega sem ruído de empacotamento
- **Build** é a única etapa que confirma que o artefato final é produzido

A ordem também importa: lint e typecheck são mais baratos, então rodam antes. Quando um deles falha, o build nem chega a ser tentado.

### Por que gerar o Prisma Client antes de lint e typecheck

O Prisma Client é gerado em `kernelpanic-backend/src/generated/prisma`, caminho que está no `.gitignore`. Num checkout limpo ele simplesmente não existe.

Sem a etapa de geração, o `tsc` acusa erro em todo model — `Module '../../generated/prisma/client' has no exported member 'Alarme'` e equivalentes. O `npm run build` já faz a geração por conta própria através do script `prebuild`, mas o typecheck roda antes do build, então a etapa explícita é necessária.

### Por que `next typegen` antes do `tsc` no frontend

O `tsconfig.json` do frontend inclui `next-env.d.ts` e `.next/types/**`, e os dois são arquivos gerados que não vão para o repositório. Rodar `tsc --noEmit` direto num checkout limpo falha por falta deles. `next typegen` produz essas definições sem executar um build completo.

### Por que um job separado só para o banco

Backend e frontend verificam código. O job `migrations` verifica uma coisa de natureza diferente: se o histórico de alterações do banco é aplicável e coerente. Ele precisa de um Postgres rodando e leva mais tempo.

Mantê-lo separado significa que a falha aparece nomeada no Pull Request — quem vê "Banco e Migrations" em vermelho já sabe onde procurar, sem abrir log.

### Por que uma versão do Node só, num arquivo só

Até o #116 o job de testes rodava em Node 24 e o resto, por um tempo, em Node 20. A divergência fazia sentido enquanto só os testes executavam código ESM-only, mas virou fonte de erro ("passa no build, quebra no teste"). Hoje todos os jobs leem o `.nvmrc` (24). Mudar de versão é mudar uma linha, e a mudança liga todos os jobs do CI.

### Por que a imagem `postgis/postgis` e não `postgres`

A migration `20260916141725_adicionar_leituras_brutas_postgis` executa `CREATE EXTENSION IF NOT EXISTS "postgis"`, e a imagem oficial do Postgres não traz essa extensão disponível para instalação. Com `postgres:16-alpine` a migration falha nessa linha.

O `docker-compose.yml` do backend usa a mesma imagem (`postgis/postgis:16-3.4`), com tag fixa, nunca `latest`. CI, suíte noturna e ambiente local sobem o mesmo PostgreSQL 16 com PostGIS 3.4. Mudar a versão é mudar o compose e o `ci.yaml` no mesmo PR.

### O que é o shadow database

É um banco **vazio e descartável** que o Prisma usa para descobrir qual estado a pasta de migrations realmente produz.

A pergunta que ele responde é: "qual é o banco que esses arquivos geram?". O Prisma não consegue responder isso lendo o SQL — o conteúdo é arbitrário, e neste projeto inclui extensão, função PL/pgSQL e trigger. A única forma confiável é executar:

1. o shadow database é esvaziado
2. as migrations são aplicadas nele, na ordem
3. o Prisma faz introspecção do resultado — esse é o estado que as migrations produzem
4. compara com o `schema.prisma`
5. esvazia o shadow database de novo

Ele precisa estar vazio justamente para que a única coisa dentro dele venha dos arquivos de migration. Se fosse uma cópia do banco de desenvolvimento, carregaria junto qualquer alteração feita à mão — exatamente o que se quer detectar.

A configuração explícita é obrigatória para o comando `migrate diff --from-migrations`, e fica em `prisma7.config.ts`:

```ts
datasource: {
  url: process.env["DATABASE_URL"],
  shadowDatabaseUrl: process.env["SHADOW_DATABASE_URL"],
},
```

**Nunca aponte `shadowDatabaseUrl` para um banco com dado real.** O Prisma apaga o conteúdo dele a cada uso, sem perguntar.

### O que a verificação de diferença entre `schema.prisma` e migrations detecta

O `schema.prisma` é a fonte de verdade declarativa; a pasta `migrations/` é o histórico imperativo de SQL. Nada no Prisma garante que os dois batem.

O caso comum: alguém adiciona um campo ao `schema.prisma`, roda `prisma generate`, e tudo funciona na máquina dele — porque o banco local já tinha a coluna. Nenhuma migration foi criada. O PR passa em lint, typecheck e build, porque o Prisma Client é gerado a partir do schema e não do banco. O problema só aparece quando outra pessoa aplica as migrations num banco zerado.

`prisma migrate diff --exit-code` compara os dois lados e sai com código 2 quando há diferença. Vale nos dois sentidos. A verificação é cega para o que o Prisma não modela — trigger e função PL/pgSQL não aparecem no `schema.prisma`; quem cobre essa parte é a etapa anterior, que executa o SQL de verdade.

### Por que migration já aplicada não pode ser editada

Ao aplicar uma migration, o Prisma grava uma linha na tabela `_prisma_migrations` com o nome da pasta e o **checksum** do arquivo. Em execuções seguintes ele compara, e aborta se forem diferentes:

```
Error: The migration `20260917151030_adicionar_trigger_avaliacao_alerta`
was modified after it was applied.
```

O motivo é que a alteração nunca chega a quem já aplicou aquela migration — o Prisma a considera concluída e não a executa de novo. O banco de quem já rodou continua com o SQL antigo, e um banco criado do zero recebe o SQL novo. Mesmo commit, dois comportamentos diferentes.

Migrations são **append-only**, como commit que já foi enviado: a correção é uma migration nova.

- Se o problema está em algo modelado no schema (coluna, índice, relação, enum): edite o `schema.prisma` e rode `prisma migrate dev --name <descricao>`
- Se está em SQL que o Prisma não modela (trigger, função, extensão): rode `prisma migrate dev --create-only --name <descricao>` e escreva o SQL na migration vazia. Para funções, `CREATE OR REPLACE` faz a versão nova substituir a anterior

A etapa 2 do job usa `--diff-filter=MDR`: pega arquivo modificado, apagado e renomeado. Migration nova entra no diff como `A` (*added*) e passa normalmente.

### Por que os checks de processo ficam em workflows separados

Porque eles precisam de gatilhos que o pipeline não quer. Verificar o título do PR exige reagir ao evento `edited`, e a revisão exige `pull_request_review`. Se esses eventos estivessem no `ci.yaml`, toda edição de descrição ou review reexecutaria build, testes e o job de banco inteiro.

### Por que o título do PR entra por variável de ambiente

```yaml
env:
  TITULO_PR: ${{ github.event.pull_request.title }}
```

E não interpolado direto dentro do `run:`. A diferença importa: `${{ }}` é substituído como texto antes do shell interpretar a linha, então um título de PR contendo comando shell seria executado pelo runner. Como o título é escrito por quem abre o PR, inclusive alguém de fora do time, é entrada não confiável. Pela variável de ambiente o conteúdo chega como dado, nunca como código.

### Por que `npm ci` e não `npm install`

`npm install` pode atualizar o `package-lock.json` e resolver versões diferentes das que estão travadas, o que destrói o determinismo. `npm ci` instala exatamente o que está no lockfile, falha se ele estiver dessincronizado do `package.json`, e apaga `node_modules` antes de começar.

### Por que jobs separados em vez de um só

1. **Paralelismo** — os jobs rodam ao mesmo tempo, reduzindo o tempo total
2. **Diagnóstico** — o Pull Request mostra qual deles falhou sem precisar abrir o log
3. **Isolamento** — cada job roda em uma máquina limpa, então uma instalação não contamina a outra

### Por que cache de dependências

Cada execução começa numa máquina limpa. O parâmetro `cache: 'npm'` do `setup-node` guarda o diretório de cache do npm entre execuções, com chave derivada do lockfile — então o cache é invalidado automaticamente quando uma dependência muda.

O `cache-dependency-path` precisa apontar para o lockfile de cada subprojeto. Sem isso, a action procuraria um lockfile na raiz do repositório e não encontraria nada.

### Por que `fetch-depth: 0` só onde compara histórico

Por padrão o `actions/checkout` baixa apenas o commit mais recente, o que basta para compilar e testar. O `alteracoes` (que compara o PR com a base) e o `migrations` (que verifica migrations alteradas) precisam do histórico; os outros ficam com o checkout raso, que é mais rápido.

### Por que o filtro de caminho usa um job detector

A forma direta de filtrar seria declarar `paths:` no gatilho do workflow. Ela tem um defeito que trava o repositório: quando o filtro não casa, o workflow **não roda**, e um check obrigatório que nunca roda nunca reporta resultado. O PR fica esperando indefinidamente por um check que não vai chegar.

Por isso o filtro não fica no gatilho. O workflow dispara sempre, e o job `alteracoes` calcula quais partes mudaram e expõe o resultado como saídas:

```yaml
outputs:
  backend: ${{ steps.filtro.outputs.backend }}
```

Cada job então se condiciona a essa saída:

```yaml
needs: alteracoes
if: needs.alteracoes.outputs.backend == 'true'
```

A diferença é que aqui o job é **pulado**, não ausente — e job pulado é reportado como bem-sucedido para efeito de branch protection. O PR continua mergeável.

Uma regra tem prioridade sobre as outras: alteração no `ci.yaml`, no `detectar-alteracoes.sh` ou no `.nvmrc` liga todos os jobs. Quando o que está mudando são as próprias regras de verificação, não faz sentido confiar nelas para decidir o que verificar.

---

## 6. Operação

### Configurar os checks obrigatórios

Na ruleset da `main` (Settings → Rules → Rulesets), em **Require status checks to pass**, ficam:

- `CI ok`: representa todos os jobs do `ci.yaml` (um job novo entra pelo `needs`, sem mexer aqui)
- `Estratégia de branch`
- `Requisito vinculado`
- `revisao/aprovada`

Os jobs do CI podem aparecer como *Skipped* quando o PR não toca a parte correspondente. Isso conta como sucesso no `CI ok`.

Sem isso, o pipeline apenas informa o resultado, mas não impede o merge de código quebrado.

### Quando o pipeline quebra

Build quebrado no branch principal é prioridade máxima, e o `main-vermelha.yaml` abre uma issue com o label `main-vermelha`. Para diagnosticar: o `CI ok` diz qual job falhou; abra o job, leia o primeiro `::error::` e reproduza localmente com o mesmo comando da etapa.

### Erros comuns

| Sintoma | Causa provável |
|---|---|
| `Dependencies lock file is not found` | Caminho errado em `cache-dependency-path`. |
| `npm ci can only install with an existing package-lock.json` | O lockfile não foi commitado. |
| `Missing script: build` | O `package.json` do subprojeto não tem o script. |
| `has no exported member` apontando para `generated/prisma` | O Prisma Client não foi gerado antes do typecheck. |
| `Cannot find name 'PageProps'` ou `Cannot find name 'LayoutProps'` | O `next typegen` não rodou antes do `tsc`. |
| `extension "postgis" is not available` | O banco não tem PostGIS — imagem errada no service container ou no compose local. |
| `You must set datasource.shadowDatabaseUrl` | `SHADOW_DATABASE_URL` ausente no ambiente. |
| `was modified after it was applied` | Uma migration já aplicada foi editada. Crie uma migration nova. |
| `Migrations já existentes na main foram alteradas` | Mesma causa acima, detectada antes de chegar ao banco. |
| `Título do PR fora do padrão` ou `Commit fora do padrão` | Mensagem fora do formato `tipo(SCRUM-{ID}): descrição`. |
| `Configuration key "JWT_SECRET" does not exist` só no CI | Teste lendo o `.env` local; os padrões de teste ficam em `test/bootstrap.ts`. |
| Teste funcional que falha só às vezes, com contagem diferente | Spec contando a tabela inteira; conte só o que a própria spec gravou. |
| Build falha só na CI, passa localmente | Dependência instalada localmente mas ausente do `package.json`, ou arquivo não commitado. |

### Evolução prevista

O que falta (formatação com `prettier --check`, `.gitattributes`, segurança bloqueante, empacotamento, pré-release, release, hotfix e monitoramento) está em [[Roadmap DevOps|Roadmap-DevOps]], com as dependências e o que é decisão pendente.

---

## Como saber se a CI está funcionando

Não é pela existência do pipeline. Os sinais são comportamentais: com que frequência o código chega à main, quanto tempo ela passa vermelha, se alguém hesita antes de empurrar. Ver [[Monitoramento e observabilidade|Monitoramento-e-observabilidade]].

A referência conceitual desta página é o artigo *Continuous Integration*, de Martin Fowler, e a taxonomia de branches vem de *Patterns for Managing Source Code Branches*, do mesmo autor.

---

[[Inicio|Home]]
