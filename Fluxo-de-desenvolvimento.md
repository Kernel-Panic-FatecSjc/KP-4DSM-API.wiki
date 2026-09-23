# Fluxo de desenvolvimento

O processo da equipe de ponta a ponta: o que acontece com uma demanda desde o momento em que ela chega, ainda bruta, até o sistema estar entregue com a funcionalidade dentro.

Cada caixa do diagrama tem uma entrada nesta página, com de onde ela vem, para onde vai e o que se espera dela. As regras que valem em cada momento — como revisar, como nomear um commit, quando usar toggle — estão nas páginas linkadas em cada etapa.

```mermaid
flowchart TB
    subgraph fase1["1 · Entrada e avaliação da demanda"]
        demanda{{"Demanda bruta"}} --> analise["Análise de requisitos"]
        analise --> refino["Refino das propostas"]
        refino --> comite["Comitê de avaliação"]
    end

    subgraph fase2["2 · Preparação do backlog"]
        prioriza["Priorização de requisitos"]
        dor["Montagem do DOR"]
        selecao["Seleção de requisitos<br/>(montagem do backlog)"]
        estimativa["Estimativa de esforço"]
        dod["DOD"]
        mvp["Definição do MVP"]
        sprint["Sprint Backlog"]
        tarefas["Criação de tarefas"]
    end

    subgraph fase3["3 · Execução"]
        trabalho["Trabalho na tarefa"]
        main["Constantes entregas<br/>na branch main"]
        naotecnicas["Realização de<br/>tasks não técnicas"]
        unitarios["Realização de<br/>testes unitários"]
        pipelines["Configuração de pipelines<br/>e testes de integração"]
        revisao["Revisão por outro desenvolvedor,<br/>seguindo os critérios de aceitação,<br/>políticas de testes etc."]
        prHomolog["PR para branch<br/>de homologação"]
    end

    subgraph fase4["4 · Verificação e entrega"]
        staging["Testes e verificação<br/>em staging"]
        prRelease["PR para a release"]
        liveservice["Live Service"]
        release["Branch release"]
        health["Health Check"]
        entregue["Sistema entregue com as<br/>funcionalidades atuais"]
    end

    comite --> analise
    comite --> prioriza
    comite --> dor
    dor --> selecao
    prioriza --> selecao
    selecao --> estimativa
    estimativa --> dod
    dod --> mvp
    dod --> sprint
    sprint --> tarefas
    mvp --> tarefas
    tarefas --> trabalho
    trabalho --> main
    trabalho --> naotecnicas
    trabalho --> staging
    main --> unitarios
    naotecnicas --> pipelines
    unitarios --> revisao
    revisao --> main
    revisao --> prHomolog
    prHomolog --> staging
    staging --> main
    staging --> prRelease
    prRelease --> liveservice
    liveservice --> release
    release --> health
    release --> entregue
    health --> staging
```

## Como ler o diagrama

Cada caixa é uma atividade, não um portão com assinatura. O que o desenho garante é a **ordem lógica** — não se estima o que não foi selecionado, não se revisa o que não foi escrito — e não que cada caixa seja uma entrega formal para a seguinte. As fases se sobrepõem: enquanto uma história está em execução, outra demanda está sendo avaliada pelo comitê.

O hexágono inicial é o único ponto de entrada desenhado. Bug em produção e dívida técnica não entram por ali; ver [[hotfix|QA]] e [[gestão de dívida técnica|Processos-da-equipe]].

**Os quatro retornos.** O que diferencia este fluxo de uma esteira são as setas que voltam. Elas não são exceção nem sinal de erro: são o mecanismo de correção do processo.

| Retorno | Quando acontece | O que significa |
|---|---|---|
| Comitê → Análise de requisitos | A proposta não convence, ou falta informação para decidir | A demanda volta para ser reanalisada, não é descartada |
| Revisão → Entregas na main | O revisor pede ajuste | A correção vira novo commit na main, não uma branch parada |
| Staging → Entregas na main | A verificação em staging encontra problema | A correção segue o mesmo caminho de qualquer mudança |
| Health Check → Staging | O check pós-release acusa comportamento fora do esperado | Investiga-se em staging antes de mexer na release |

Um fluxo sem retorno só funciona quando ninguém erra. Um fluxo com retorno em que ninguém volta é o mesmo fluxo, com a seta de enfeite. O que não deve acontecer é a etapa ser **pulada**: requisito que entra no backlog sem passar pela DoR, código que chega à release sem revisão, release que sobe sem health check.

---

## 1 · Entrada e avaliação da demanda

### Demanda bruta

**Vem de:** fora do fluxo · **Vai para:** Análise de requisitos

O pedido como ele chega: uma conversa com o cliente, um e-mail, uma reclamação, uma ideia em reunião. Ainda não é requisito, não tem critério de aceite e frequentemente descreve uma solução em vez do problema.

Registrar a demanda na forma em que ela chegou tem valor. Quando, meses depois, alguém perguntar por que determinada funcionalidade existe, o texto original responde melhor do que a história já traduzida. Ver [[Do requisito à história|Rastreabilidade-de-requisitos]].

O que se espera desta caixa é só isto: que a demanda entre por um lugar conhecido e não se perca em conversa paralela.

<!-- DEFINIR: por onde a demanda bruta entra (canal, formulário, item no board) e quem é responsável por recebê-la -->

### Análise de requisitos

**Vem de:** Demanda bruta, Comitê de avaliação · **Vai para:** Refino das propostas

A tradução do pedido em requisito: o que exatamente se quer, para quem, e qual problema isso resolve. É aqui que a solução proposta pelo solicitante é separada do problema que ele tem — frequentemente há um caminho mais simples para o mesmo resultado.

O que a análise produz: o problema descrito em termos de quem sente o efeito dele; o escopo do que está dentro e, principalmente, do que está fora; as dependências e os riscos visíveis a olho nu; e as perguntas que ainda não têm resposta.

Uma análise que não termina com pergunta nenhuma normalmente não foi feita a fundo.

### Refino das propostas

**Vem de:** Análise de requisitos · **Vai para:** Comitê de avaliação

A demanda analisada vira uma ou mais propostas de atendimento, com o que cada uma custa e o que cada uma entrega. É a etapa que dá ao comitê algo comparável para decidir.

Refinar aqui não é detalhar tecnicamente até o último caso de borda — isso ainda vai custar caro se a demanda for recusada. É chegar ao ponto em que a decisão possa ser tomada com informação suficiente. Ver [[Refinamento|Processos-da-equipe]] e [[Escrita de história de usuário|Documentacao-e-onboarding]].

Uma proposta boa deixa explícito o que ela **não** cobre. É o que evita a surpresa três sprints depois.

### Comitê de avaliação

**Vem de:** Refino das propostas · **Vai para:** Análise de requisitos, Priorização de requisitos, Montagem do DOR

O ponto de decisão do fluxo. O comitê olha a demanda refinada e escolhe um de três caminhos:

1. **Voltar para análise** — falta informação, o escopo não convence, o problema não está claro. A demanda não morre; volta para ser reanalisada
2. **Seguir para priorização** — a demanda é aceita e entra na disputa por posição no backlog
3. **Seguir para montagem do DOR** — a demanda é aceita e passa a ser preparada para entrar em desenvolvimento

Os caminhos 2 e 3 correm em paralelo e se reencontram na seleção de requisitos.

O comitê é também onde a recusa é dita em voz alta. Demanda que fica indefinidamente em análise, sem ser aceita nem recusada, consome atenção de todo mundo e não entrega nada.

<!-- DEFINIR: quem compõe o comitê de avaliação, com que frequência ele se reúne e como a decisão é registrada -->

---

## 2 · Preparação do backlog

### Priorização de requisitos

**Vem de:** Comitê de avaliação · **Vai para:** Seleção de requisitos

A ordem em que os requisitos aprovados serão atendidos. Priorizar é comparar: não existe prioridade absoluta, existe o que vem antes do quê. O critério combina valor entregue, risco de adiar, custo estimado e dependência entre itens.

Lista em que tudo é alta prioridade não é lista priorizada. O sinal de que a priorização está funcionando é que alguém consegue apontar o que ficou para depois e explicar por quê.

### Montagem do DOR

**Vem de:** Comitê de avaliação · **Vai para:** Seleção de requisitos

O requisito é preparado para poder entrar em desenvolvimento: descrição clara, critérios de aceite escritos, dependências resolvidas, dúvidas respondidas. Ver [[Definition of Ready|QA]] e [[Critérios de aceite|QA]].

O DOR é o contrato de entrada: enquanto o item não o cumpre, ele não é candidato ao sprint, por mais prioritário que seja. Prioridade alta com DOR incompleto é a combinação que mais atrasa sprint — o item entra porque é urgente e a equipe descobre no meio do caminho o que ninguém definiu.

### Seleção de requisitos (montagem do backlog)

**Vem de:** Priorização de requisitos, Montagem do DOR · **Vai para:** Estimativa de esforço

Priorização e DOR se encontram aqui. O backlog é formado pelos requisitos que estão prontos **e** bem posicionados na ordem — são dois eixos diferentes, e confundi-los é o erro mais comum desta fase.

Um backlog com itens não prontos no topo obriga a equipe a garimpar, e garimpar é trabalho invisível que ninguém contabiliza.

### Estimativa de esforço

**Vem de:** Seleção de requisitos · **Vai para:** DOD

O tamanho relativo de cada item selecionado, para que o escopo do sprint caiba na capacidade real da equipe. Ver [[Planning|Processos-da-equipe]].

A estimativa vale mais pela conversa que provoca do que pelo número que produz. Divergência grande entre as estimativas de duas pessoas quase sempre significa que elas entenderam o requisito de forma diferente — e isso precisa ser resolvido antes do código, não depois.

Item que a equipe não consegue estimar não está pronto: ele volta ao refinamento ou é fatiado.

### DOD

**Vem de:** Estimativa de esforço · **Vai para:** Definição do MVP, Sprint Backlog

Com o escopo estimado, define-se o que significa "pronto" para aqueles itens: testes escritos, revisão feita, documentação atualizada, critérios de aceite verificados. Ver [[Definition of Done|QA]].

Nesta posição do fluxo o DOD é **acordado**. A conferência acontece no fim, quando a tarefa é encerrada. Definir depois de pronto é definir para caber no que já foi feito.

### Definição do MVP

**Vem de:** DOD · **Vai para:** Criação de tarefas

O recorte mínimo que já entrega valor e pode ser colocado na frente de alguém. Serve para evitar que uma funcionalidade só exista quando estiver completa.

### Sprint Backlog

**Vem de:** DOD · **Vai para:** Criação de tarefas

O conjunto de itens que a equipe se compromete a entregar no ciclo, definido no [[Planning|Processos-da-equipe]].

O MVP delimita o que entra no recorte; o sprint backlog delimita o que cabe no tempo. As duas restrições juntas formam o escopo real do ciclo. Encher o sprint até a capacidade máxima teórica garante ciclo terminando com item pela metade: imprevisto não é exceção, é a média.

### Criação de tarefas

**Vem de:** Definição do MVP, Sprint Backlog · **Vai para:** Trabalho na tarefa

O requisito vira trabalho executável: tarefas com responsável, tamanho de um dia ou menos, e referência ao requisito de origem. Ver [[Da história ao commit|Rastreabilidade-de-requisitos]].

A referência ao item de origem em cada tarefa é o que sustenta a cadeia de rastreabilidade; sem ela, descobrir por que uma linha de código existe vira arqueologia. Tarefa que ninguém consegue começar sem antes perguntar alguma coisa ainda não é tarefa — é anotação.

---

## 3 · Execução

### Trabalho na tarefa

**Vem de:** Criação de tarefas · **Vai para:** Entregas na main, Tasks não técnicas, Verificação em staging

O desenvolvedor pega uma tarefa do sprint backlog e trabalha nela. Do trabalho saem três tipos de resultado, e o diagrama os separa de propósito: o código, o que não é código, e o que já pode ser olhado em ambiente.

Antes de escrever código vale entender o impacto da mudança no sistema existente — ver [[Análise e design técnico|Processos-da-equipe]]. Impedimento não espera a próxima daily: meio dia parado adivinhando custa mais do que qualquer interrupção.

### Constantes entregas na branch main

**Vem de:** Trabalho na tarefa, Revisão, Verificação em staging · **Vai para:** Testes unitários

O coração do fluxo. Trabalhamos em trunk-based: o código é integrado à branch principal em commits pequenos e frequentes, e não acumulado em uma branch longa até a funcionalidade terminar.

Três setas apontam de volta para esta caixa. Isso é intencional: **toda** correção entra pelo mesmo caminho de qualquer mudança. Não existe atalho que contorne a `main`.

Ver [[Trunk-based|Integracao-continua]], [[Regras da main|Integracao-continua]], [[Integrar na main todo dia|Integracao-continua]] e [[Padrão de commit|Processos-da-equipe]].

### Realização de tasks não técnicas

**Vem de:** Trabalho na tarefa · **Vai para:** Configuração de pipelines e testes de integração

Nem todo trabalho de uma tarefa é código. Documentação, alinhamento com quem pediu, ajuste de processo e configuração entram aqui — e são trabalho visível, com tempo reservado, não algo que se faz nas sobras do dia.

Ver [[Documentação e onboarding|Documentacao-e-onboarding]].

### Configuração de pipelines e testes de integração

**Vem de:** Tasks não técnicas · **Vai para:** — (alimenta todas as etapas)

A infraestrutura que executa o resto do fluxo: build automatizado, suíte de testes, ambientes, promoção entre branches. Ver [[Pipeline|Entrega-continua-e-deploy]] e [[Ambientes|Entrega-continua-e-deploy]].

Esta caixa não tem seta de saída, e faz sentido: ela não alimenta uma etapa seguinte, alimenta **todas**. Cada commit na `main`, cada verificação em staging e cada release dependem do que foi configurado aqui.

Testes de integração são o degrau do meio da [[pirâmide|Testes]]: verificam que as partes conversam entre si, o que o teste unitário não cobre e o teste de ponta a ponta cobre caro demais.

### Realização de testes unitários

**Vem de:** Entregas na main · **Vai para:** Revisão por outro desenvolvedor

Escritos junto com o código, no mesmo commit ou muito perto dele. São eles que tornam o build auto-testável e, por consequência, tornam possível integrar todo dia sem medo.

Entregar na `main` sem teste transfere a verificação para a revisão e para o staging, que são mais lentos e encontram menos. Ver [[Testes|Testes]] e [[Testes que rodam no pre-commit|Testes]].

### Revisão por outro desenvolvedor

**Vem de:** Testes unitários · **Vai para:** Entregas na main, PR para branch de homologação

Outro desenvolvedor lê o que foi entregue à luz dos critérios de aceite, das políticas de teste e das convenções do projeto. Verifica se o código atende ao critério de aceite do requisito de origem, se há teste cobrindo o comportamento novo no nível certo da pirâmide, se as convenções foram seguidas e se a mudança não abre risco de segurança.

Da revisão saem dois caminhos, e os dois estão no diagrama: **ajuste**, que volta como novo commit na `main`, ou **seguir**, abrindo o PR para a branch de homologação.

**Por que o ajuste volta para a main, e não para uma branch.** É a diferença entre este fluxo e o modelo de feature branch. O ajuste não reabre um ramo separado: vira um commit novo, pequeno, que segue o mesmo caminho do anterior. Assim a `main` continua sendo o único lugar onde o estado atual do sistema existe por inteiro.

Ver [[Code review|Processos-da-equipe]] e [[PR de vida curta|Processos-da-equipe]].

### PR para branch de homologação

**Vem de:** Revisão por outro desenvolvedor · **Vai para:** Testes e verificação em staging

O pedido de promoção do que já está na `main` para o ambiente onde será verificado. O PR referencia o item do board; é o elo entre o código e o requisito que o originou. Ver [[Do commit ao PR|Rastreabilidade-de-requisitos]].

---

## 4 · Verificação e entrega

### Testes e verificação em staging

**Vem de:** PR de homologação, Trabalho na tarefa, Health Check · **Vai para:** Entregas na main, PR para a release

Validação em ambiente próximo de produção. Três setas chegam nesta caixa, o que a torna o ponto de convergência da verificação no fluxo.

O que se verifica: comportamento de ponta a ponta com dados tão realistas quanto possível; que a feature toggle correspondente liga e desliga sem efeito colateral; que a mudança não quebrou nada fora do escopo; e que os critérios de aceite foram atendidos de fato, não apenas no teste automatizado.

Encontrou problema, a seta volta para as entregas na `main`: a correção passa por teste e por revisão e chega a staging de novo.

Staging não substitui teste automatizado. Cobre o que é caro ou arriscado demais para verificar só em produção. Roteiro manual que se repete a cada release deveria estar automatizado. Ver [[Ambientes|Entrega-continua-e-deploy]] e [[Homologação|QA]].

> **Atrito conhecido.** [[QA|QA]] trata homologação dedicada como reservada a mudanças de maior risco, justamente para não recriar o lote que a integração diária desmonta. No diagrama, todo código passa pelo PR de homologação. Vale decidir qual das duas leituras vale.

<!-- DEFINIR: a branch de homologação é obrigatória para toda mudança, ou apenas para as de maior risco? E quem assina a verificação em staging? -->

### PR para a release

**Vem de:** Testes e verificação em staging · **Vai para:** Live Service

O pedido de promoção do que passou em staging para a linha de entrega. É o último ponto em que uma mudança ainda pode ser barrada antes de virar versão.

Ver [[Release branch: se e quando usar|Entrega-continua-e-deploy]].

### Live Service

**Vem de:** PR para a release · **Vai para:** Branch release

A etapa em que a versão é preparada. Alguma coisa acontece aqui — versionamento, changelog, aprovação de negócio sobre o que entra, conferência final do DOD dos itens incluídos, preparação de migração de dados quando houver — e essa coisa ainda não está descrita.

Enquanto o conteúdo da etapa não for escrito, ela é o ponto do fluxo em que a entrega pode travar sem que ninguém saiba explicar por quê. Nome sem procedimento continua sendo etapa que cada um executa do seu jeito.

<!-- DEFINIR: o que o Live Service faz entre o PR para a release e a branch release, quem executa e quem aprova -->

### Branch release

**Vem de:** Live Service · **Vai para:** Health Check, Sistema entregue

A linha a partir da qual a versão é publicada. Dela saem duas coisas ao mesmo tempo: o sistema entregue e o health check que verifica se a entrega se comportou como esperado.

Em trunk-based, a branch de release é um corte da `main`, não um lugar onde se desenvolve. Correção que precisa entrar nela vai primeiro para a `main` e é trazida de lá — o contrário deixa a `main` sem a correção e cria a próxima versão com o mesmo bug já resolvido. Ver [[Deploy e release são coisas diferentes|Entrega-continua-e-deploy]] e [[hotfix|QA]].

### Health Check

**Vem de:** Branch release · **Vai para:** Testes e verificação em staging

A verificação de que o sistema publicado está de pé e se comportando. Não é o mesmo que "o deploy terminou sem erro": deploy bem-sucedido com sistema respondendo errado é o caso que esta caixa existe para pegar.

O que costuma ser observado: disponibilidade dos endpoints principais, taxa de erro, latência, filas e integrações externas. Ver [[Monitoramento e observabilidade|Monitoramento-e-observabilidade]].

Se o health check acusar problema, o diagrama manda de volta para staging — investiga-se em ambiente controlado antes de mexer no que está no ar. Quando o impacto em produção não permite esperar, o caminho é desligar a feature toggle correspondente e só então investigar.

<!-- DEFINIR: quais indicadores compõem o health check, por quanto tempo ele é acompanhado após a release e quem recebe o alerta -->

### Sistema entregue com as funcionalidades atuais

**Vem de:** Branch release · **Vai para:** — (fim do fluxo)

A versão no ar, com o que foi acordado no escopo do ciclo. É também o insumo da [[Review / Demo|Processos-da-equipe]] e da conversa sobre o próximo ciclo.

Entregue não é o mesmo que encerrado. Os itens só se fecham quando o [[DOD|QA]] foi conferido e a [[rastreabilidade|Rastreabilidade-de-requisitos]] reflete o que entrou na versão.

---

[[Processos da equipe|Processos-da-equipe]] | [[Início|Home]]
