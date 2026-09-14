# Integração Contínua (CI)

Documentação do pipeline de CI do projeto. Cobre o conceito, como ele foi implementado aqui e a justificativa de cada decisão.

---

## 1. O que é Integração Contínua

Integração Contínua (*Continuous Integration*) é a prática de integrar as alterações de código ao branch principal com frequência, sendo que cada integração dispara automaticamente um processo de verificação: build, testes e análise estática.

A ideia central é **manter o branch principal sempre funcional** e encurtar ao máximo o tempo entre escrever um código com defeito e descobrir esse defeito.

### Ciclo básico

1. O desenvolvedor envia um commit ou abre um Pull Request.
2. O servidor de CI detecta o evento e inicia o pipeline.
3. Um ambiente limpo é provisionado, o código é clonado e as dependências instaladas.
4. As verificações rodam: lint, checagem de tipos, testes e build.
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
│       └── ci.yml
├── kernelpanic-backend/     # API em NestJS
└── frontend/
    └── frontend/            # Aplicação Next.js
```

O arquivo de workflow fica em `.github/workflows/ci.yml` porque esse caminho é fixo: é onde o GitHub Actions procura as definições de pipeline. A busca não é recursiva e parte obrigatoriamente da raiz do repositório — por isso existe um único `.github/` para os dois subprojetos.

### Quando o pipeline roda

```yaml
on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]
```

A execução dispara em dois momentos: push direto para `main` ou `develop`, e abertura ou atualização de Pull Request que aponte para esses branches. O gatilho por PR é o mais importante dos dois — é ele que permite bloquear o merge de código quebrado antes que ele chegue ao branch principal.

### Os quatro jobs

| Job | Função |
|---|---|
| `changes` | Detecta quais subprojetos foram alterados no commit. |
| `backend` | Verifica a API NestJS. Roda apenas se o backend mudou. |
| `frontend` | Verifica a aplicação Next.js. Roda apenas se o frontend mudou. |
| `ci` | Agrega o resultado dos demais. É o único check obrigatório. |

`backend` e `frontend` rodam em paralelo, em runners separados e independentes.

### Etapas de verificação

Ambos os subprojetos passam pela mesma sequência, nesta ordem:

1. **`npm ci`** — instalação determinística das dependências.
2. **Lint** — análise estática de estilo e de padrões de código.
3. **`tsc --noEmit`** — checagem de tipos em todo o projeto.
4. **Testes** — unitários em ambos; o backend roda também os testes e2e.
5. **Build** — compilação de produção.

A ordem é deliberada: as etapas mais rápidas e baratas vêm primeiro. Um erro de lint falha em segundos, enquanto o build leva minutos. Não faz sentido gastar tempo compilando código que já falharia numa verificação trivial.

---

## 3. Decisões de projeto

### Por que filtrar por caminho em vez de rodar tudo sempre

Num monorepo, uma alteração no CSS do frontend não tem como quebrar a API. Rodar o pipeline inteiro em todo commit desperdiça minutos de runner e, pior, acostuma a equipe a esperar.

O job `changes` usa a action `dorny/paths-filter` para inspecionar os arquivos alterados e expor duas saídas booleanas:

```yaml
outputs:
  backend: ${{ steps.filter.outputs.backend }}
  frontend: ${{ steps.filter.outputs.frontend }}
```

Os demais jobs consomem essas saídas em suas condições `if`. O próprio `ci.yml` está incluído nos dois filtros: qualquer mudança no workflow revalida tudo, já que a alteração pode afetar ambos.

O filtro do frontend é `frontend/**` e não `frontend/frontend/**`. A diferença importa: se houver configuração, Dockerfile ou qualquer outro arquivo no nível acima, uma alteração ali também dispara a verificação. Errar para o lado de rodar demais é mais seguro do que deixar um commit passar sem checagem.

### Por que um job `ci` agregador

Esta é a decisão menos óbvia do workflow, e existe por causa de uma incompatibilidade entre filtro de caminho e branch protection.

Quando um check é marcado como obrigatório, o GitHub espera que ele reporte um resultado. Um job que não roda por causa de um `if` falso nunca reporta nada — e o Pull Request fica travado indefinidamente esperando um check que jamais virá. Ou seja: marcar `backend` e `frontend` como obrigatórios significaria que todo PR precisaria alterar os dois subprojetos para poder ser mergeado.

A solução é um job que sempre roda e consolida o resultado dos outros:

```yaml
ci:
  if: always()
  needs: [backend, frontend]
```

O `if: always()` garante a execução mesmo quando os jobs anteriores falharam ou foram pulados. Dentro dele, a verificação falha apenas se algum job teve resultado `failure` ou `cancelled` — o estado `skipped` é tratado como sucesso, que é exatamente o comportamento desejado para um subprojeto não alterado.

**Configure apenas o check `CI` como obrigatório** em Settings → Branches.

### Por que `npm ci` e não `npm install`

`npm install` pode atualizar o `package-lock.json` e resolver versões diferentes das que estão travadas. Isso destrói o determinismo: o mesmo commit passaria a produzir builds distintos conforme o dia da execução.

`npm ci` instala exatamente o que está no lockfile, falha se o lockfile estiver dessincronizado do `package.json`, e apaga `node_modules` antes de começar. É o comando desenhado para ambientes automatizados.

### Por que checar tipos separadamente do build

Tanto o Next.js quanto o Nest compilam TypeScript no build, mas nenhum dos dois checa o projeto inteiro por padrão — o Next.js, por exemplo, só processa os arquivos que fazem parte do grafo de dependências da aplicação. Testes, scripts e código morto escapam.

`tsc --noEmit` percorre tudo o que o `tsconfig.json` inclui, sem gerar saída. É rápido e fecha essa lacuna.

### Por que `--max-warnings=0` no lint

Warning que não quebra nada acumula. Depois de algumas dezenas, ninguém mais lê a saída do linter e a ferramenta perde a utilidade. Tratar warning como erro força a decisão no momento em que ela é barata: ou corrige, ou desativa a regra explicitamente.

### Por que um container de Postgres no backend

Os testes e2e do Nest exercitam a aplicação de ponta a ponta, incluindo a camada de persistência. Fazer mock do banco nessa etapa anularia o propósito do teste.

O GitHub Actions sobe o banco como *service container*, um Postgres efêmero acessível em `localhost:5432` durante o job e destruído ao final:

```yaml
services:
  postgres:
    image: postgres:16-alpine
    options: >-
      --health-cmd pg_isready
```

O `health-cmd` é essencial. Sem ele, os testes começariam antes de o banco aceitar conexões, produzindo falhas intermitentes — o pior tipo de falha de CI, porque mina a confiança no pipeline.

Os testes e2e rodam com `--runInBand`, ou seja, em série. Suítes que compartilham o mesmo banco corrompem o estado umas das outras quando executadas em paralelo.

### Por que cache

Cada execução começa numa máquina limpa, o que significa baixar todas as dependências do zero. O cache existe para tornar isso suportável, em duas camadas:

1. **Dependências npm** — via `cache: 'npm'` no `setup-node`, com chave derivada do lockfile.
2. **Build do Next.js** — o diretório `.next/cache` guarda o resultado da compilação incremental. A chave combina o hash do lockfile com o hash dos arquivos-fonte, e o `restore-keys` permite reaproveitar parcialmente o cache anterior quando o código mudou mas as dependências não.

Isso reduz o tempo total sem comprometer o determinismo: o que é cacheado são artefatos intermediários reproduzíveis, nunca as dependências resolvidas.

### Por que cancelar execuções anteriores

```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
```

Ao enviar três commits seguidos para o mesmo PR, apenas o último interessa. Sem essa configuração, os três pipelines competiriam pelos runners disponíveis, atrasando o feedback do único resultado relevante.

### Por que guardar o artefato do build

O `dist/` do backend é publicado como artefato com retenção de sete dias. Serve para inspecionar o que o pipeline efetivamente produziu quando há divergência entre o comportamento local e o do CI, e prepara o terreno para um futuro job de deploy, que poderá consumir esse artefato em vez de recompilar.

### Por que variáveis de ambiente em `vars` e não no arquivo

`NEXT_PUBLIC_API_URL` é necessária em tempo de build, mas não deve ser fixada no YAML — o valor muda entre ambientes e versionar configuração junto do código torna o pipeline rígido.

Fica em Settings → Secrets and variables → Actions, aba **Variables**. A aba Variables, e não Secrets, porque tudo com prefixo `NEXT_PUBLIC_` é embutido no bundle e servido ao navegador. Guardar como secret criaria uma falsa sensação de sigilo.

---

## 4. Operação

### Quando o pipeline quebra

Build quebrado no branch principal é prioridade máxima. Corrigir vem antes de qualquer nova funcionalidade, porque enquanto o `main` estiver vermelho, ninguém consegue validar nada em cima dele.

Para diagnosticar: aba **Actions** → execução com falha → job em vermelho → expandir a etapa que falhou para ver o log completo.

### Quando ajustar o workflow

Alterações no `ci.yml` disparam a revalidação dos dois subprojetos, por construção dos filtros. Vale testar em um branch antes de mergear — erro de sintaxe no YAML só aparece quando o GitHub tenta executar o arquivo.

### Evolução prevista

- Job de firmware, caso o componente ESP32 passe a ter build automatizado.
- Relatório de cobertura de testes publicado no PR.
- Pipeline de CD consumindo os artefatos já gerados por este workflow.