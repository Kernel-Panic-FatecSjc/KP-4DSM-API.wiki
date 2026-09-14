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
    branches: [main]
  pull_request:
    branches: [main]
```

A execução dispara em dois momentos: push direto para `main` e abertura ou atualização de Pull Request que aponte para `main`. O gatilho por PR é o mais importante dos dois — é ele que permite bloquear o merge de código quebrado antes que ele chegue ao branch principal.

### Os dois jobs

| Job | Função |
|---|---|
| `backend` | Compila a API NestJS. |
| `frontend` | Compila a aplicação Next.js. |

Rodam em paralelo, em runners separados e independentes. A falha de um não interfere no outro, e o Pull Request mostra os dois resultados lado a lado.

### Etapas de verificação

Ambos os subprojetos passam pela mesma sequência:

1. **Checkout** — o código é clonado no runner.
2. **Configuração do Node** — versão 20, com cache de dependências ativado.
3. **`npm ci`** — instalação determinística das dependências.
4. **`npm run build`** — compilação de produção. É a verificação propriamente dita.

---

## 3. Decisões de projeto

### Por que apenas build, sem lint e sem testes

O pipeline começa deliberadamente pequeno. Uma CI que verifica pouco mas roda sempre é mais útil do que uma CI elaborada que ninguém configurou direito ou que a equipe aprendeu a ignorar.

E o build não é uma verificação fraca em TypeScript. O `next build` falha diante de erro de tipo, e o build do Nest é o compilador `tsc` executando de fato. Isso significa que o pipeline atual já detecta:

- import quebrado ou módulo inexistente
- incompatibilidade de tipos
- erro de sintaxe
- dependência faltando no `package.json`

Que é a maior parte do que quebra na prática. Lint e testes entram depois, quando houver regras de estilo acordadas pela equipe e uma suíte de testes escrita — adicionar as etapas antes disso só deixaria o pipeline mais lento sem verificar nada a mais.

### Por que `npm ci` e não `npm install`

`npm install` pode atualizar o `package-lock.json` e resolver versões diferentes das que estão travadas. Isso destrói o determinismo: o mesmo commit passaria a produzir builds distintos conforme o dia da execução.

`npm ci` instala exatamente o que está no lockfile, falha se o lockfile estiver dessincronizado do `package.json`, e apaga `node_modules` antes de começar. É o comando desenhado para ambientes automatizados.

### Por que dois jobs separados em vez de um só

Poderiam ser quatro etapas dentro de um único job, mas a separação traz três vantagens sem custo:

1. **Paralelismo** — os dois builds rodam ao mesmo tempo, reduzindo o tempo total.
2. **Diagnóstico** — o Pull Request mostra qual dos dois falhou sem precisar abrir o log.
3. **Isolamento** — cada job roda em uma máquina limpa, então uma instalação não contamina a outra.

O `working-directory` em `defaults.run` evita repetir o caminho em cada etapa.

### Por que cache de dependências

Cada execução começa numa máquina limpa, o que significa baixar todas as dependências do zero. O parâmetro `cache: 'npm'` do `setup-node` guarda o diretório de cache do npm entre execuções, com chave derivada do lockfile.

Como a chave depende do lockfile, o cache é invalidado automaticamente quando uma dependência muda. Ganha-se tempo sem comprometer o determinismo.

O `cache-dependency-path` precisa apontar para o lockfile de cada subprojeto. Sem isso, a action procuraria um lockfile na raiz do repositório e não encontraria nada.

### Por que não há filtro de caminho

Todo commit dispara os dois jobs, mesmo quando altera apenas um dos subprojetos. É um desperdício pequeno e consciente.

A alternativa seria condicionar cada job aos arquivos alterados, mas isso cria um problema com a branch protection: um check que não roda nunca reporta resultado, e o Pull Request fica travado esperando indefinidamente. Contornar exige um job agregador adicional. Com dois jobs curtos, a complexidade não se paga.

---

## 4. Operação

### Configurar os checks obrigatórios

Em Settings → Branches → regra do `main`, marque **Require status checks to pass before merging** e selecione os checks `Backend (NestJS)` e `Frontend (Next.js)`.

Sem isso, o pipeline apenas informa o resultado, mas não impede o merge de código quebrado.

### Quando o pipeline quebra

Build quebrado no branch principal é prioridade máxima. Corrigir vem antes de qualquer nova funcionalidade, porque enquanto o `main` estiver vermelho, ninguém consegue validar nada em cima dele.

Para diagnosticar: aba **Actions** → execução com falha → job em vermelho → expandir a etapa que falhou para ver o log completo.

### Erros comuns na configuração inicial

| Sintoma | Causa provável |
|---|---|
| `Dependencies lock file is not found` | Caminho errado em `cache-dependency-path`. |
| `npm ci can only install with an existing package-lock.json` | O lockfile não foi commitado. |
| `Missing script: build` | O `package.json` do subprojeto não tem o script `build`. |
| Build falha só na CI, passa localmente | Dependência instalada localmente mas ausente do `package.json`, ou arquivo não commitado. |

### Evolução prevista

Na ordem em que fazem sentido:

1. **Testes automatizados**, quando houver suíte escrita.
2. **Lint** com Prettier e ESLint, quando as regras de estilo estiverem acordadas.
3. **Filtro de caminho** com job agregador, se o tempo de execução incomodar.
4. **Build do firmware ESP32**, caso o componente passe a ser versionado neste repositório.
5. **Pipeline de CD**, publicando os builds já verificados por este workflow.
