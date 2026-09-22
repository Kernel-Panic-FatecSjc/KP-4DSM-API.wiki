# Integração Contínua (CI)

Documentação do pipeline de CI do projeto. Cobre o conceito, como ele foi implementado aqui e a justificativa das decisões tomadas.

---

## 1. O que é Integração Contínua

Integração Contínua (*Continuous Integration*) é a prática de integrar as alterações de código ao branch principal com frequência, sendo que cada integração dispara automaticamente um processo de verificação.

A ideia central é **manter o branch principal sempre funcional** e encurtar ao máximo o tempo entre escrever um código com defeito e descobrir esse defeito.

### Ciclo básico

1. O desenvolvedor envia um commit ou abre um Pull Request.
2. O servidor de CI detecta o evento e inicia o pipeline.
3. Um ambiente limpo é provisionado, o código é clonado e as dependências instaladas.
4. As verificações rodam.
5. O resultado aparece no Pull Request. Se algo falhar, o merge é bloqueado.

### Por que usar

- **Detecção precoce de erros** — o defeito é encontrado em minutos, não semanas depois.
- **Menos conflitos de merge** — integrações pequenas e frequentes evitam divergências grandes entre branches.
- **Fim do "na minha máquina funciona"** — o build roda sempre em ambiente limpo e padronizado.

### CI e CD

- **Continuous Integration** — integrar e verificar o código automaticamente a cada alteração.
- **Continuous Delivery** — manter o código sempre pronto para publicação, com deploy acionado manualmente.
- **Continuous Deployment** — todo commit aprovado no pipeline vai para produção automaticamente.

Este projeto implementa **apenas CI**. O pipeline verifica o código, mas não publica nada em nenhum ambiente. Deploy continua sendo um processo manual e fora do escopo deste workflow.

---

## 2. A CI neste projeto

### Estrutura do repositório

O repositório é um monorepo com dois subprojetos independentes, cada um com seu próprio `package.json` e `package-lock.json`:

```
.
├── .github/
│   └── workflows/
│       ├── ci.yaml
│       └── padrao-commit-pr.yaml
├── kernelpanic-backend/     # API em NestJS
└── frontend/
    └── frontend/            # Aplicação Next.js
```

O arquivo de workflow fica em `.github/workflows/` porque esse caminho é fixo: é onde o GitHub Actions procura as definições de pipeline. A busca não é recursiva e parte obrigatoriamente da raiz do repositório — por isso existe um único `.github/` para os dois subprojetos.

### Quando o pipeline roda

```yaml
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
```

A execução dispara em dois momentos: push direto para `main` e abertura ou atualização de Pull Request que aponte para `main`. O gatilho por PR é o mais importante dos dois — é ele que permite bloquear o merge de código quebrado antes que ele chegue ao branch principal.

### Os jobs

| Job | Nome exibido no PR | Função |
|---|---|---|
| `alteracoes` | Detectar alterações | Descobre quais partes do repositório o PR tocou e decide quais dos outros jobs rodam. |
| `backend` | Backend (NestJS) | Lint, verificação de tipos e build da API. |
| `frontend` | Frontend (Next.js) | Lint, verificação de tipos e build da aplicação. |
| `migrations` | Banco e Migrations | Aplica as migrations num Postgres real e verifica a consistência entre elas e o `schema.prisma`. |

O `alteracoes` roda primeiro e sozinho; os outros três dependem dele e rodam em paralelo, em runners separados e independentes. A falha de um não interfere no outro, e o Pull Request mostra os resultados lado a lado.

### Quais jobs rodam em cada PR

| O PR altera | Rodam |
|---|---|
| `frontend/**` | Frontend |
| `kernelpanic-backend/**` fora de `prisma/` | Backend |
| `kernelpanic-backend/prisma/**` ou `prisma7.config.ts` | Backend e Banco e Migrations |
| `.github/workflows/**` | todos — a mudança é nas próprias regras |
| só README, `docs/` ou outros arquivos da raiz | nenhum dos três |

Em push para a `main` o filtro não se aplica: tudo roda. A `main` é a referência de integração, e o status dela precisa cobrir o projeto inteiro, não só o que o último commit tocou.

### Etapas do job `backend`

| # | Etapa | Comando | O que detecta |
|---|---|---|---|
| 1 | Checkout | `actions/checkout@v4` | — |
| 2 | Configuração do Node | `actions/setup-node@v4`, versão 20, cache de npm | — |
| 3 | Instalar dependências | `npm ci` | lockfile dessincronizado do `package.json` |
| 4 | Gerar Prisma Client | `npm run prisma:generate` | schema inválido |
| 5 | Lint | `npm run lint` → `oxlint src/ test/` | padrões de código, promessa não aguardada |
| 6 | Typecheck | `npm run typecheck` → `tsc --noEmit` | incompatibilidade de tipos, import quebrado |
| 7 | Build | `npm run build` → `nest build` | falha de compilação e de emissão |

### Etapas do job `frontend`

| # | Etapa | Comando | O que detecta |
|---|---|---|---|
| 1 | Checkout | `actions/checkout@v4` | — |
| 2 | Configuração do Node | `actions/setup-node@v4`, versão 20, cache de npm | — |
| 3 | Instalar dependências | `npm ci` | lockfile dessincronizado |
| 4 | Lint | `npm run lint` → `eslint` | regras do `eslint-config-next`, incluindo as de React Hooks |
| 5 | Typecheck | `npm run typecheck` → `next typegen && tsc --noEmit` | incompatibilidade de tipos, rota ou prop inválida |
| 6 | Build | `npm run build` → `next build` | falha de compilação e de geração das rotas |

O `eslint` distingue erro de aviso: erro derruba o job, aviso apenas aparece no log. Os avisos existentes hoje são de navegação interna feita com `window.location.href` em vez de `useRouter().push()`.

### Etapas do job `migrations`

Este job sobe um banco de dados de verdade como *service container* e o descarta ao final:

```yaml
services:
  postgres:
    image: postgis/postgis:16-3.4
```

| # | Etapa | Comando | O que detecta |
|---|---|---|---|
| 1 | Checkout | `actions/checkout@v4` com `fetch-depth: 0` | — |
| 2 | Migrations existentes não podem ser alteradas | `git diff --diff-filter=MDR` sobre `prisma/migrations` | migration já mergeada que foi editada, apagada ou renomeada |
| 3 | Configuração do Node e `npm ci` | — | — |
| 4 | Validar schema | `prisma validate` | erro de sintaxe ou relação inválida no `schema.prisma` |
| 5 | Criar shadow database | `CREATE DATABASE kernelpanic_shadow` | — |
| 6 | Aplicar migrations em banco vazio | `prisma migrate deploy` | SQL inválido, extensão indisponível, ordem de migrations quebrada |
| 7 | Diferença entre `schema.prisma` e migrations | `prisma migrate diff --exit-code` | schema e migrations dessincronizados |
| 8 | Seed | `npm run db:seed` | seed quebrado por mudança de schema |

A etapa 2 só roda em Pull Request. Em push direto para a `main` ela é pulada, porque nesse ponto o merge já aconteceu e a verificação não teria o que impedir.

### O workflow de padrão de commit e PR

Fica num arquivo separado, `padrao-commit-pr.yaml`, e contribui com um quarto check ao Pull Request: **Padrão de commit e PR**.

Ele valida com a mesma regra o título do PR e a mensagem de cada commit que o PR traz, pulando os commits de merge. A regra está em [[Padrão de commit|Dev-Padrao-de-commit]]: tipo válido, escopo numa das formas aceitas (`USxx-yy`, `#N`, `not-US`, ou ausente para `docs` e `chore`), espaço depois dos dois-pontos e resumo não vazio. Comprimento não é verificado.

É o gate que sustenta a [[Rastreabilidade de requisitos|Rastreabilidade-de-requisitos]] na prática: sem ele, o escopo que liga o commit à User Story é convenção, e convenção não verificada decai.

---

## 3. Decisões de projeto

### Por que lint e typecheck, se o build já compila

O build em TypeScript já é uma verificação forte — `next build` e `nest build` falham diante de erro de tipo. Mas as três etapas respondem perguntas diferentes e falham em momentos diferentes:

- **Lint** pega o que compila e está errado mesmo assim: efeito do React que dispara render em cascata, promessa não aguardada, navegação fora do padrão do framework. Nada disso quebra a compilação.
- **Typecheck** roda `tsc --noEmit`, sem gerar artefato. É mais rápido que o build e a mensagem de erro chega sem ruído de empacotamento.
- **Build** é a única etapa que confirma que o artefato final é produzido.

A ordem também importa: lint e typecheck são mais baratos, então rodam antes. Quando um deles falha, o build nem chega a ser tentado.

### Por que gerar o Prisma Client antes de lint e typecheck

O Prisma Client é gerado em `kernelpanic-backend/src/generated/prisma`, caminho que está no `.gitignore`. Num checkout limpo ele simplesmente não existe.

Sem a etapa de geração, o `tsc` acusa erro em todo model — `Module '../../generated/prisma/client' has no exported member 'Alarme'` e equivalentes — porque está procurando um arquivo que ainda não foi criado. O `npm run build` já faz a geração por conta própria através do script `prebuild`, mas o typecheck roda antes do build, então a etapa explícita é necessária.

### Por que `next typegen` antes do `tsc` no frontend

O `tsconfig.json` do frontend inclui `next-env.d.ts` e `.next/types/**`, e os dois são arquivos gerados que não vão para o repositório. Rodar `tsc --noEmit` direto num checkout limpo falha por falta deles.

`next typegen` é o comando do Next que produz essas definições sem executar um build completo. É por isso que o script do frontend é `next typegen && tsc --noEmit` em vez de só `tsc --noEmit`.

### Por que um job separado só para o banco

Backend e frontend verificam código. O job `migrations` verifica uma coisa de natureza diferente: se o histórico de alterações do banco é aplicável e coerente. Ele precisa de um Postgres rodando, o que nenhum dos outros dois precisa, e leva mais tempo.

Mantê-lo separado significa que a falha aparece nomeada no Pull Request — quem vê "Banco e Migrations" em vermelho já sabe onde procurar, sem abrir log.

### Por que a imagem `postgis/postgis` e não `postgres`

A migration `20260916141725_adicionar_leituras_brutas_postgis` executa `CREATE EXTENSION IF NOT EXISTS "postgis"`, e a imagem oficial do Postgres não traz essa extensão disponível para instalação. Com `postgres:16-alpine` a migration falha nessa linha.

> **Atenção:** o `docker-compose.yml` do backend ainda usa `postgres:16-alpine`. Quem subir o ambiente local por ele não consegue aplicar as migrations. Trocar a imagem por `postgis/postgis:16-3.4` resolve.

### O que é o shadow database

É um banco **vazio e descartável** que o Prisma usa para descobrir qual estado a pasta de migrations realmente produz.

A pergunta que ele responde é: "qual é o banco que esses arquivos geram?". O Prisma não consegue responder isso lendo o SQL — o conteúdo é arbitrário, e neste projeto inclui extensão, função PL/pgSQL e trigger. A única forma confiável é executar. O shadow database é onde essa execução acontece:

1. o shadow database é esvaziado;
2. as migrations são aplicadas nele, na ordem;
3. o Prisma faz introspecção do resultado — esse é o estado que as migrations produzem;
4. compara com o `schema.prisma`;
5. esvazia o shadow database de novo.

Ele precisa estar vazio justamente para que a única coisa dentro dele venha dos arquivos de migration. Se fosse uma cópia do banco de desenvolvimento, carregaria junto qualquer alteração feita à mão — exatamente o que se quer detectar.

Isso não é específico de CI: todo `prisma migrate dev` usa um shadow database. Quando ele não está configurado, o Prisma cria um banco temporário sozinho e apaga ao final. A configuração explícita é obrigatória para o comando `migrate diff --from-migrations`, e fica em `prisma7.config.ts`:

```ts
datasource: {
  url: process.env["DATABASE_URL"],
  shadowDatabaseUrl: process.env["SHADOW_DATABASE_URL"],
},
```

**Nunca aponte `shadowDatabaseUrl` para um banco com dado real.** O Prisma apaga o conteúdo dele a cada uso, sem perguntar.

### O que a verificação de diferença entre `schema.prisma` e migrations detecta

O `schema.prisma` é a fonte de verdade declarativa; a pasta `migrations/` é o histórico imperativo de SQL. Nada no Prisma garante que os dois batem.

O caso comum: alguém adiciona um campo ao `schema.prisma`, roda `prisma generate`, e tudo funciona na máquina dele — porque o banco local já tinha a coluna. Nenhuma migration foi criada. O PR passa em lint, typecheck e build, porque o Prisma Client é gerado a partir do schema e não do banco. O problema só aparece quando outra pessoa aplica as migrations num banco zerado e a coluna não existe.

`prisma migrate diff --exit-code` compara os dois lados e sai com código 2 quando há diferença. Vale nos dois sentidos: pega tanto schema editado sem migration quanto migration escrita à mão sem o campo declarado no schema.

A verificação é cega para o que o Prisma não modela — trigger e função PL/pgSQL não aparecem no `schema.prisma` e nunca contam como diferença. Quem cobre essa parte é a etapa anterior, que executa o SQL de verdade.

### Por que migration já aplicada não pode ser editada

Ao aplicar uma migration, o Prisma grava uma linha na tabela `_prisma_migrations` do próprio banco, com o nome da pasta e o **checksum** do arquivo. Em execuções seguintes ele compara o checksum do arquivo em disco com o gravado, e aborta se forem diferentes:

```
Error: The migration `20260917151030_adicionar_trigger_avaliacao_alerta`
was modified after it was applied.
```

O motivo é que a alteração nunca chega a quem já aplicou aquela migration — o Prisma considera a migration concluída e não a executa de novo. O banco de quem já rodou continua com o SQL antigo, e um banco criado do zero recebe o SQL novo. Mesmo commit, dois comportamentos diferentes.

Migrations são **append-only**, como commit que já foi enviado: a correção é uma migration nova.

- Se o problema está em algo modelado no schema (coluna, índice, relação, enum): edite o `schema.prisma` e rode `prisma migrate dev --name <descricao>`. O Prisma gera a migration nova sozinho.
- Se está em SQL que o Prisma não modela (trigger, função, extensão): rode `prisma migrate dev --create-only --name <descricao>` e escreva o SQL na migration vazia. Para funções, `CREATE OR REPLACE` faz a versão nova substituir a anterior.

A etapa 2 do job usa `--diff-filter=MDR`: pega arquivo **m**odificado, a**p**agado (D) e **r**enomeado. Migration nova entra no diff como `A` (*added*) e passa normalmente.

### Por que o padrão de commit fica num workflow separado

Porque ele precisa de um gatilho que os outros não querem. Verificar o título do PR exige reagir ao evento `edited` — sem isso, corrigir um título reprovado não dispara nova verificação e o check fica vermelho para sempre.

Se esse tipo fosse adicionado ao `ci.yaml`, toda edição de título ou de descrição do PR reexecutaria build, typecheck e o job de banco inteiro. Em arquivo separado, cada workflow tem o gatilho que lhe serve.

### Por que o título do PR entra por variável de ambiente

No workflow de padrão, o título chega ao script assim:

```yaml
env:
  TITULO_PR: ${{ github.event.pull_request.title }}
```

e não interpolado direto dentro do `run:`. A diferença importa: `${{ }}` é substituído como texto antes do shell interpretar a linha, então um título de PR contendo comando shell seria executado pelo runner. Como o título é escrito por quem abre o PR, inclusive alguém de fora do time, é entrada não confiável. Pela variável de ambiente o conteúdo chega como dado, nunca como código.

### Por que `npm ci` e não `npm install`

`npm install` pode atualizar o `package-lock.json` e resolver versões diferentes das que estão travadas. Isso destrói o determinismo: o mesmo commit passaria a produzir builds distintos conforme o dia da execução.

`npm ci` instala exatamente o que está no lockfile, falha se o lockfile estiver dessincronizado do `package.json`, e apaga `node_modules` antes de começar. É o comando desenhado para ambientes automatizados.

### Por que jobs separados em vez de um só

Poderiam ser todas as etapas dentro de um único job, mas a separação traz três vantagens sem custo:

1. **Paralelismo** — os três rodam ao mesmo tempo, reduzindo o tempo total.
2. **Diagnóstico** — o Pull Request mostra qual deles falhou sem precisar abrir o log.
3. **Isolamento** — cada job roda em uma máquina limpa, então uma instalação não contamina a outra.

O `working-directory` em `defaults.run` evita repetir o caminho em cada etapa.

### Por que cache de dependências

Cada execução começa numa máquina limpa, o que significa baixar todas as dependências do zero. O parâmetro `cache: 'npm'` do `setup-node` guarda o diretório de cache do npm entre execuções, com chave derivada do lockfile.

Como a chave depende do lockfile, o cache é invalidado automaticamente quando uma dependência muda. Ganha-se tempo sem comprometer o determinismo.

O `cache-dependency-path` precisa apontar para o lockfile de cada subprojeto. Sem isso, a action procuraria um lockfile na raiz do repositório e não encontraria nada.

### Por que `fetch-depth: 0` só no job de migrations

Por padrão o `actions/checkout` baixa apenas o commit mais recente, o que é suficiente para compilar. A verificação de migrations alteradas precisa comparar o PR com o commit base, e para isso o histórico precisa estar disponível.

Os outros dois jobs continuam com o checkout raso, que é mais rápido.

### Por que o filtro de caminho usa um job detector

A forma direta de filtrar seria declarar `paths:` no gatilho do workflow. Ela tem um defeito que trava o repositório: quando o filtro não casa, o workflow **não roda**, e um check obrigatório que nunca roda nunca reporta resultado. O Pull Request fica esperando indefinidamente por um check que não vai chegar, e não há como mergear.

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

O cálculo é feito com `git diff` contra o commit base do PR, sem action de terceiros. O custo é um job a mais, de poucos segundos, que roda sempre.

Uma regra tem prioridade sobre as outras: alteração em `.github/workflows/**` liga os três jobs. Quando o que está mudando são as próprias regras de verificação, não faz sentido confiar nelas para decidir o que verificar.

---

## 4. Operação

### Configurar os checks obrigatórios

Em Settings → Branches → regra do `main`, marque **Require status checks to pass before merging** e selecione os três checks:

- `Detectar alterações`
- `Backend (NestJS)`
- `Frontend (Next.js)`
- `Banco e Migrations`
- `Padrão de commit e PR`

Os três do meio podem aparecer como *Skipped* quando o PR não toca a parte correspondente. Isso conta como sucesso e não impede o merge — é o mecanismo descrito em "Por que o filtro de caminho usa um job detector".

Sem isso, o pipeline apenas informa o resultado, mas não impede o merge de código quebrado.

### Quando o pipeline quebra

Build quebrado no branch principal é prioridade máxima. Corrigir vem antes de qualquer nova funcionalidade, porque enquanto o `main` estiver vermelho, ninguém consegue validar nada em cima dele.

Para diagnosticar: aba **Actions** → execução com falha → job em vermelho → expandir a etapa que falhou para ver o log completo.

### Erros comuns

| Sintoma | Causa provável |
|---|---|
| `Dependencies lock file is not found` | Caminho errado em `cache-dependency-path`. |
| `npm ci can only install with an existing package-lock.json` | O lockfile não foi commitado. |
| `Missing script: build` | O `package.json` do subprojeto não tem o script. |
| `has no exported member` apontando para `generated/prisma` | O Prisma Client não foi gerado antes do typecheck. |
| `Cannot find name 'PageProps'` ou `Cannot find name 'LayoutProps'` | O `next typegen` não rodou antes do `tsc`: os tipos de rota do Next são gerados e não versionados. |
| `extension "postgis" is not available` | O banco não tem PostGIS — imagem errada no service container ou no compose local. |
| `You must set datasource.shadowDatabaseUrl` | `SHADOW_DATABASE_URL` ausente no ambiente. |
| `was modified after it was applied` | Uma migration já aplicada foi editada. Crie uma migration nova. |
| `Migrations já existentes na main foram alteradas` | Mesma causa acima, detectada antes de chegar ao banco. |
| `Título do PR fora do padrão` ou `Commit fora do padrão` | Mensagem fora do formato `tipo(escopo): resumo`. O log mostra o formato esperado. |
| Build falha só na CI, passa localmente | Dependência instalada localmente mas ausente do `package.json`, ou arquivo não commitado. |

### Evolução prevista

Na ordem em que fazem sentido:

1. **Testes automatizados**, quando houver suíte escrita. O job pode reaproveitar o service container do `migrations` para os testes de integração.
2. **Verificação de formatação** com `prettier --check`. Depende de um commit dedicado que formate a base — hoje 33 arquivos do backend divergem do `.prettierrc`, e o gate nasceria vermelho. O melhor momento é logo após um merge geral, porque o diff conflita com toda branch aberta.
3. **Normalização de fim de linha** com `.gitattributes` (`* text=auto eol=lf`). Sem ela, quem usa Windows recebe o working tree com CRLF e qualquer comparação byte a byte acusa 100% dos arquivos.
4. **Verificação de segurança**: `dependency-review-action` para dependência com vulnerabilidade conhecida e varredura de segredo commitado.
5. **Build do firmware ESP32**, caso o componente passe a ser versionado neste repositório.
6. **Pipeline de CD**, publicando os builds já verificados por este workflow.
