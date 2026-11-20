# Testes Unitários — DATA PANIC

## Objetivo

Os testes unitários fazem parte do processo de desenvolvimento do DATA PANIC e têm como objetivo validar os comportamentos implementados no backend antes da integração das alterações.

O processo busca garantir que as alterações sejam verificadas de forma sistemática, que os cenários relevantes sejam cobertos e que problemas relacionados à implementação sejam identificados antes do merge na `main`.

Os testes unitários não constituem um fluxo separado do processo de desenvolvimento. Eles são realizados durante a execução das tarefas e integrados às etapas de validação e integração contínua.

## Unidade de teste

No DATA PANIC, a **unidade de teste é o método**.

Essa definição foi adotada porque uma mesma classe do backend pode possuir diferentes métodos e comportamentos. Ao utilizar o método como unidade, cada comportamento pode ser validado de forma específica e isolada.

A organização dos testes acompanha essa definição: os cenários relacionados a um método ficam agrupados e cada teste representa um cenário específico desse comportamento.

## Definição dos cenários

Os cenários de teste são definidos a partir:

- dos critérios de aceitação da tarefa;
- do comportamento esperado do método;
- das regras de negócio envolvidas;
- dos riscos identificados;
- dos limites que podem alterar o resultado;
- das situações de erro que precisam ser tratadas.

Quando aplicável, são considerados cenários como:

- sucesso;
- erro;
- escopo de licitação;
- períodos e limites;
- paginação;
- quantidade máxima de registros;
- outras condições que alterem o comportamento ou resultado do método.

Cada cenário deve representar uma situação específica. Quando um teste envolve comportamentos diferentes, os cenários são separados para facilitar a identificação de falhas.

## Processo

Os testes unitários acompanham a execução das tarefas em diferentes etapas do processo da equipe.

### 1. Planning

Durante a Planning, a tarefa e seus critérios de aceitação são analisados para identificar os comportamentos que precisam ser validados.

Nessa etapa são definidos os cenários relevantes, considerando o comportamento dos métodos afetados, regras de negócio, erros e limites que possam alterar o resultado.

Também são identificadas dependências externas que precisarão ser isoladas durante os testes.

O resultado dessa etapa é a definição do que precisa ser validado durante o desenvolvimento.

### 2. Desenvolvimento

O desenvolvedor implementa a funcionalidade de acordo com os critérios de aceitação e cria ou atualiza os testes unitários correspondentes.

Os testes são organizados por método e os diferentes comportamentos são separados em cenários específicos.

Quando o método possui dependências externas, como acesso ao banco de dados, essas dependências são isoladas utilizando mocks quando necessário.

Os testes acompanham a implementação da tarefa, não sendo tratados como uma atividade separada após o desenvolvimento.

### 3. Validação local

Antes de realizar o commit e abrir o Pull Request, o desenvolvedor executa a suíte de testes localmente.

No backend, a suíte pode ser executada com:

```bash
cd kernelpanic-backend
npm test
```

Os resultados são analisados pelo desenvolvedor.

Quando ocorre uma falha, sua causa é investigada. Se a falha estiver relacionada à alteração realizada, a implementação ou o teste é corrigido e a suíte é executada novamente.

Após a validação local, a alteração pode ser enviada para o repositório e o Pull Request pode ser aberto.

### 4. Pull Request e Integração Contínua

A abertura do Pull Request dispara a pipeline de CI.

A pipeline realiza as validações automatizadas definidas pelo projeto, incluindo:

- lint;
- typecheck;
- build;
- contrato OpenAPI;
- testes unitários;
- testes funcionais;
- migrations do zero.

Os testes unitários, portanto, fazem parte da validação automatizada da alteração antes da integração.

Caso uma validação falhe, a tarefa retorna para a implementação para análise e correção. Após a correção, as validações são executadas novamente.

Com a CI aprovada, o Pull Request segue para revisão e, atendidos os critérios de aprovação e Definition of Done, pode ser integrado à `main`.

## 5. Evolução dos testes

Os testes acompanham a evolução do sistema.

Quando o comportamento de um método é alterado, os testes relacionados devem ser revisados e atualizados para representar o novo comportamento esperado.

Quando um novo comportamento é introduzido, novos cenários devem ser adicionados quando necessário.

Dessa forma, os testes permanecem alinhados ao comportamento atual do sistema.

## Isolamento de dependências

O objetivo do teste unitário é validar o comportamento do método analisado.

Por isso, dependências externas são isoladas quando necessário. No backend, isso inclui dependências como acesso ao banco de dados por meio do Prisma.

Os mocks permitem controlar o comportamento dessas dependências e testar diferentes cenários sem depender diretamente de recursos externos.

## Organização dos testes

Os testes unitários seguem duas regras principais:

1. **A unidade de teste é o método.**
2. **Cada teste representa um cenário específico.**

Durante a revisão dos testes do backend, esses princípios foram utilizados para reorganizar as suítes, mantendo um `describe` correspondente ao método e separando cenários que anteriormente estavam agrupados.

Também foram substituídas verificações genéricas por asserções que validam valores e comportamentos específicos.

## Relação com o processo geral

Os testes unitários não adicionam uma nova etapa ao processo geral da equipe.

Eles são incorporados principalmente às etapas de **Execução**, **Validação e Integração** e **Evolução**:

```text
Execução
 ├── Planning da tarefa
 ├── Desenvolvimento + testes
 └── Validação local
          ↓
Validação e Integração
 ├── Pull Request
 ├── CI
 ├── Code Review
 └── Merge
          ↓
Evolução
 └── Revisão e atualização dos testes
```

Dessa forma, o processo mantém os testes próximos da implementação e garante que as alterações sejam validadas localmente e também pelo pipeline automatizado antes da integração.