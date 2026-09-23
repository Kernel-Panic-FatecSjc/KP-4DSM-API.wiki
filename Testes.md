# Testes — SIGVIA

## 1. Objetivo

A estratégia de testes do SIGVIA tem como objetivo verificar se o sistema funciona conforme o comportamento esperado e se as principais regras e integrações continuam funcionando após alterações no código.

A estratégia utiliza principalmente **Testes Unitários, Testes de Integração e Testes E2E**, seguindo a Pirâmide de Testes. A maior quantidade de testes deve estar nos níveis mais rápidos e específicos, enquanto os testes de integração e E2E validam o funcionamento conjunto do sistema.

---

## 2. O que é uma unidade?

Uma **unidade** é uma parte isolada do código que pode ser testada individualmente.

No SIGVIA, uma unidade pode ser:

* Um método;
* Uma função;
* Uma classe;
* Uma regra de negócio;
* Uma função de conversão de dados;
* Uma validação.

Por exemplo, a função responsável por calcular o nível de risco pode ser testada sem precisar executar o banco de dados ou outro serviço.

---

## 3. Teste Unitário

O teste unitário verifica uma unidade de código de forma **isolada**.

As dependências externas, como banco de dados, APIs e outros serviços, devem ser substituídas por **mocks ou stubs** quando necessário.

O teste deve ser:

* Rápido;
* Determinístico;
* Isolado;
* Fácil de identificar quando falha.

### O que testar

No SIGVIA, devem ser testados principalmente:

* Cálculo do índice de risco;
* Classificação do risco: baixo, moderado, alto e crítico;
* Validação de latitude e longitude;
* Parsing e transformação de GeoJSON;
* Cálculo de distância e área;
* Conversão das leituras dos sensores;
* Regras de disparo de alertas;
* Regra de não duplicação de alertas.

Esses exemplos estão definidos na estratégia original do projeto.

### Exemplo simples

```text
Dado:
Declividade = 38°
Chuva acumulada = 180 mm

Quando:
O sistema calcula o risco

Então:
O resultado deve ser CRÍTICO
```

O teste não precisa acessar banco ou API. Ele deve verificar somente se a regra de cálculo produz o resultado esperado.

---

## 4. Teste de Integração

O teste de integração verifica se **dois ou mais componentes funcionam corretamente juntos**.

Diferentemente do teste unitário, aqui algumas dependências reais podem ser utilizadas, como banco de dados ou comunicação entre serviços.

### O que testar

No SIGVIA:

* Aplicação com MongoDB;
* Consultas geoespaciais;
* Comunicação entre `risco-service` e `clima-service`;
* Comunicação com APIs externas simuladas;
* Fluxo do `alerta-service`;
* Comunicação do Raspberry Pi com os serviços;
* Formato e contrato dos dados enviados entre componentes.

Por exemplo:

```text
Sensor
   ↓
geo-data-service
   ↓
risco-service
   ↓
alerta-service
```

O teste de integração verifica se esses componentes conseguem trocar informações corretamente.

### Regra importante

Mesmo quando for necessário testar uma API externa, **não devemos depender da API real** durante os testes automatizados.

A API pode ser simulada utilizando ferramentas como **MSW**, permitindo testar situações normais, erros e timeout sem depender da disponibilidade do serviço externo.

---

## 5. Teste E2E

O teste E2E (**End-to-End**) verifica o funcionamento de um fluxo completo do sistema.

Ele deve representar uma utilização real da aplicação.

Exemplo no SIGVIA:

```text
Dados climáticos recebidos
        ↓
Cálculo do risco
        ↓
Classificação do risco
        ↓
Geração do alerta
        ↓
Notificação
        ↓
Exibição no dashboard
```

O objetivo é verificar se o fluxo completo funciona corretamente, e não apenas uma função isolada.

Por ser mais lento e mais sujeito a problemas de ambiente, o E2E deve ser utilizado em uma quantidade menor que os testes unitários e de integração.

---

## 6. Pirâmide de Testes

A estratégia do SIGVIA utiliza aproximadamente:

| Tipo       | Proporção | Objetivo                              |
| ---------- | --------: | ------------------------------------- |
| Unitário   |       70% | Validar regras e funções isoladas     |
| Integração |       20% | Validar comunicação entre componentes |
| E2E        |       10% | Validar fluxos completos              |

A ideia é manter a maior parte dos testes rápidos e específicos, utilizando testes de integração e E2E para validar as partes que dependem da interação entre componentes.

---

## 7. Como escrever um teste

Os testes devem seguir o padrão **AAA — Arrange, Act, Assert**.

### Arrange — Preparar

Definir os dados necessários para o teste.

### Act — Executar

Executar a função ou operação que está sendo testada.

### Assert — Verificar

Verificar se o resultado obtido é o resultado esperado.

Exemplo:

```text
Arrange:
Definir declividade de 38° e chuva de 180 mm.

Act:
Executar o cálculo de risco.

Assert:
Verificar se o resultado é CRÍTICO.
```

Esse padrão deve ser utilizado para deixar os testes organizados e fáceis de entender.

---

# 8. Critérios de Teste

Todo teste deve possuir um comportamento esperado que possa ser verificado.

Um critério de teste deve responder:

**O que está sendo testado?**

**Qual condição está sendo utilizada?**

**Qual resultado esperamos?**

Exemplo:

```text
CA-01

Dado que a declividade e a chuva estejam em níveis elevados

Quando o sistema calcular o índice de risco

Então o nível de risco deve ser classificado como CRÍTICO
```

Outro exemplo:

```text
CA-02

Dado que uma área já possua um alerta recente

Quando uma nova ocorrência equivalente for processada

Então o sistema não deve gerar um alerta duplicado
```

Os critérios precisam ser objetivos e verificáveis. Cada critério deve possuir um teste correspondente. A própria documentação de QA do projeto também estabelece que critérios de aceite devem ser testáveis e numerados para permitir rastreabilidade.

---

## 9. Casos normais e casos de borda

Não devemos testar somente o funcionamento esperado.

Também devem ser considerados casos de borda, como:

* Coordenada inválida;
* Valor de chuva igual a zero;
* Valor muito alto de chuva;
* Declividade no limite do intervalo;
* Dados GeoJSON incompletos;
* API indisponível;
* Timeout;
* Sensor enviando dados inválidos;
* Tentativa de gerar alerta duplicado;
* Dados ausentes.

Os casos de borda são importantes porque representam situações em que o sistema pode apresentar comportamento diferente do esperado.

---

## 10. Testes com dados geográficos

Como o SIGVIA trabalha com dados geoespaciais, os testes precisam verificar também:

* Latitude e longitude;
* Sistema de coordenadas;
* GeoJSON;
* Pontos dentro ou fora de áreas;
* Interseção entre geometrias;
* Distância e área;
* Consultas espaciais.

Para esses testes podem ser utilizados **dados sintéticos** ou pequenos conjuntos de dados públicos.

Os valores utilizados nos testes devem ser controlados para que o resultado esperado seja conhecido.

Também deve ser considerada uma pequena tolerância em cálculos de ponto flutuante quando necessário.

---

## 11. Critérios para considerar um teste correto

Um teste deve:

* Ter um objetivo claro;
* Possuir dados de entrada definidos;
* Possuir resultado esperado;
* Ser reproduzível;
* Não depender de dados reais desnecessários;
* Não depender de serviços externos reais;
* Verificar apenas o comportamento que está sendo testado;
* Cobrir também situações de erro quando forem relevantes.

### Para testes unitários

O teste deve conseguir executar a unidade isoladamente.

### Para testes de integração

O teste deve verificar a comunicação real entre os componentes envolvidos.

### Para testes E2E

O teste deve representar um fluxo completo do sistema.

---

## 12. Cobertura de testes

A cobertura indica quanto do código está sendo executado pelos testes.

As metas definidas para o SIGVIA são:

| Área                         |  Meta |
| ---------------------------- | ----: |
| Regras de negócio (`domain`) | ≥ 85% |
| Código geoespacial           | ≥ 80% |
| Cliente/Repository           | ≥ 60% |
| Controller                   | ≥ 60% |

A camada de regras de negócio possui a maior exigência porque concentra comportamentos importantes do sistema.

Uma alteração em uma regra crítica deve vir acompanhada de um teste automatizado correspondente.

---

## 13. Ferramentas

### TypeScript / React

* **Vitest** — execução dos testes;
* **Testing Library** — testes de componentes React;
* **MSW** — simulação de APIs;
* **Testcontainers** — execução de dependências reais em containers;
* **Supertest** — testes de APIs HTTP.

### Raspberry Pi / C

* **Unity** — testes unitários;
* **CMock** — criação de mocks;
* **Ceedling** — execução e organização dos testes.

Essas são as ferramentas previstas na estratégia do SIGVIA.

---

# 14. Organização dos arquivos de teste

Os testes devem seguir uma nomenclatura clara.

### Teste unitário

```text
risco.test.ts
```

### Teste de integração

```text
risco.integration.test.ts
```

A separação permite identificar rapidamente qual tipo de teste está sendo executado.

---

# 15. Quando criar um teste?

Sempre que uma alteração modificar um comportamento que precisa ser protegido.

Exemplos:

```text
Nova regra de cálculo
        ↓
Criar/alterar teste unitário
```

```text
Nova integração entre serviços
        ↓
Criar teste de integração
```

```text
Alteração em fluxo completo
        ↓
Avaliar necessidade de teste E2E
```

Quando um bug é corrigido, deve ser criado um teste de regressão para garantir que o mesmo problema não volte a acontecer. Essa prática também está prevista na documentação de QA do projeto.

---

# 16. Testes no CI

Os testes devem ser executados automaticamente no pipeline de integração contínua.

A ideia é que uma alteração no código seja validada antes de ser considerada concluída.

O fluxo esperado é:

```text
Alteração no código
       ↓
Testes Unitários
       ↓
Testes de Integração
       ↓
Verificação de cobertura
       ↓
Testes adicionais quando necessários
       ↓
CI aprovado
```

Se uma regra crítica for alterada sem o teste correspondente, a alteração não deve ser considerada completa.

---

# 17. Relação entre Testes e QA

O QA não substitui os testes automatizados.

No projeto, QA está relacionado principalmente à definição dos critérios que precisam ser testados, identificação de casos de borda, validação de comportamentos e investigação de problemas que a automação não cobre.

A documentação específica de QA contém as regras de **Critérios de Aceite, Definition of Ready, Definition of Done, homologação e gestão de bugs**.

**Documentação de QA:**

[QA — Kernel-Panic-FatecSjc/KP-4DSM-API Wiki](https://github.com/Kernel-Panic-FatecSjc/KP-4DSM-API/wiki/QA?utm_source=chatgpt.com)

---

# 18. Resumo para a equipe

De forma simples:

> **Teste Unitário:** verifica uma parte isolada do código.

> **Teste de Integração:** verifica se diferentes partes do sistema funcionam juntas.

> **Teste E2E:** verifica um fluxo completo do sistema.

> **AAA:** prepara os dados, executa a ação e verifica o resultado.

> **Critério de teste:** define exatamente o comportamento que deve ser validado.

> **Caso de borda:** verifica situações fora do caminho normal.

> **Cobertura:** mostra quanto do código está sendo exercitado pelos testes.

> **Teste de regressão:** garante que um problema corrigido não volte a acontecer.

A regra principal é: **todo comportamento importante deve possuir um teste que demonstre que ele funciona conforme o esperado.**
