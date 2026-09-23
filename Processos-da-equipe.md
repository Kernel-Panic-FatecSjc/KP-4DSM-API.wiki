# Processos da equipe

Como o time se organiza: papéis, cerimônias, o caminho que uma história percorre até produção, code review, padrão de commit e gestão de dívida técnica.

## Papéis e responsabilidades

Papel não é cargo, é responsabilidade dentro do fluxo de trabalho. Em times pequenos a mesma pessoa pode acumular mais de um papel, mas os limites abaixo continuam valendo.

- **PO** — dono do backlog e da priorização
- **Master** — facilitador do processo ágil, responsável por remover impedimentos
- **Dev Team** — quem projeta, implementa e revisa
- **QA** — estratégia e garantia de qualidade. Ver [[QA|QA]]
- **Stakeholders** — quem recebe e valida o valor entregue

| Decisão | Quem decide |
|---|---|
| O que entra no produto e em que ordem | PO |
| Como implementar | Dev Team |
| Quanto cabe no ciclo | Dev Team |
| Se a entrega atende ao que foi pedido | PO, com os stakeholders |
| Como o time trabalha | Time inteiro, facilitado pelo Master |
| Se o build está saudável o suficiente para seguir | Dev Team |

A tabela existe para resolver o conflito antes que ele aconteça. Quase todo atrito de processo é disputa sobre uma dessas linhas: alguém de fora definindo como implementar, ou o time decidindo sozinho o que priorizar.

Acumular papéis é comum e funciona, com uma exceção: PO e Master na mesma pessoa. Um empurra escopo, o outro protege o time de escopo empurrado, e quem faz os dois acaba negociando consigo mesmo.

<!-- DEFINIR: quem ocupa cada papel hoje -->

## Cerimônias

| Cerimônia | Frequência | Objetivo |
|---|---|---|
| Planning | Início do ciclo | Definir o que entra no ciclo |
| Daily | Diária | Sincronizar o time, expor impedimentos |
| Review / Demo | Fim do ciclo | Mostrar o que foi entregue, coletar feedback |
| Retrospectiva | Fim do ciclo | Melhorar o próprio processo |
| Refinamento | Semanal | Preparar histórias futuras para o Planning |

<!-- DEFINIR: duração de cada cerimônia e em que dia do ciclo cada uma acontece -->

O refinamento alimenta o planning: história que não passou por refinamento não deveria estar sendo estimada. O planning define o ciclo, a daily o mantém no rumo, a review mostra o resultado ao negócio e a retrospectiva ajusta o processo para o ciclo seguinte. Quando uma delas é pulada, o efeito aparece na próxima: sem refinamento, o planning vira sessão de análise; sem retrospectiva, o mesmo problema volta no ciclo seguinte.

**Regras que valem para todas:** reunião sem pauta clara é reunião cancelada, não improvisada; discussão que interessa a duas pessoas sai da cerimônia e vira conversa depois; quem não pode comparecer avisa antes e deixa o status por escrito; decisão tomada em cerimônia é registrada em algum lugar, senão ela não aconteceu.

### Refinamento

O PO traz itens do topo do backlog ainda não detalhados; o time discute a história, questiona premissas e identifica riscos técnicos; os critérios de aceite são escritos ou revisados junto com o QA; a história é quebrada se estiver grande demais. Ao final, ela atende à Definition of Ready.

**Quanto refinar:** o suficiente para o time saber por onde começar e conseguir estimar, e não mais que isso. Refinamento não é design técnico antecipado. Dois sinais opostos, ambos ruins: se a mesma história volta três vezes, provavelmente falta informação que ninguém do time tem, e o caminho é um spike; se o refinamento produz história com solução pronta, campo a campo, o time perdeu a chance de propor algo melhor durante a implementação.

Participa todo o time, não uma comissão. A parte valiosa é o entendimento compartilhado, e quem não estava na conversa vai implementar a partir do texto, que é sempre menos do que foi dito.

### Planning

O PO apresenta o backlog priorizado; o time revisa as histórias do topo, confirma que atendem à Definition of Ready, estima, define o que cabe no ciclo e enuncia em uma frase o objetivo do ciclo.

**Capacidade não é o total de pontos do time.** É o que sobra depois de descontar tudo que não é história: suporte, reunião, plantão, onboarding, imprevisto. Planejar com o número cheio garante que o ciclo termine com item pela metade. Se o time tem histórico, use a média das últimas entregas — ela já contém os imprevistos, porque eles acontecem todo ciclo.

**O PO decide a ordem, o time decide o volume.** Compromisso que o time não assumiu não é compromisso, é previsão feita por outra pessoa.

Se o planning está levando horas para discutir o que uma história significa, o problema não é o planning: é que o refinamento não fez o trabalho antes.

### Daily

Timebox de 15 minutos. Cada pessoa responde o que terminou, o que vai fazer e o que está travando. Um formato alternativo é percorrer o board da direita para a esquerda, item por item: puxa a conversa para o que está mais perto de ficar pronto e evita que o time só descubra o gargalo quando ele já parou tudo.

- Discussão técnica profunda não acontece na daily — quem precisar aprofundar marca conversa logo depois
- Impedimento levantado na daily é responsabilidade do Master acompanhar até resolver
- A daily não substitui comunicação assíncrona. Ninguém segura um bloqueio das 10h até a reunião do dia seguinte

**Sob trunk-based**, a daily é o lugar de avisar sobre mudança que vai mexer em código compartilhado, renomear interface ou alterar contrato de módulo. Com todo mundo integrando na main todos os dias, esse aviso evita o conflito antes que ele exista. Vale também mencionar feature toggle que entrou ou que já pode sair. Se o build estiver quebrado, isso é o primeiro assunto, antes de qualquer atualização individual.

### Review / Demo

O time demonstra cada história concluída, de preferência em ambiente real e não em localhost; os stakeholders dão feedback direto; o PO decide se cada item atende ao combinado. O que não ficou pronto volta para o backlog — não existe item quase pronto contando como entregue.

**Não é aprovação de escopo.** Pedido que surge durante a demonstração é anotado e vai para o backlog, onde disputa prioridade como qualquer outro. Sem essa fronteira, a reunião vira planning informal com plateia.

**Demonstrar o que funciona, não o que impressiona.** Mostrar o caminho feliz ensaiado desperdiça a única oportunidade de ter usuário e software na mesma sala. Se algo deu errado no ciclo, dizer também.

Sob trunk-based, boa parte do que se demonstra já está em produção quando a review acontece. Isso não esvazia a reunião: ela deixa de ser o portão de entrega e passa a ser a conversa sobre o que foi entregue. Deixe claro o que já está no ar e o que ainda está atrás de toggle desligada.

### Retrospectiva

O que funcionou e deve continuar, o que não funcionou e deve parar, o que vale tentar. Varie o formato de tempos em tempos: as mesmas três perguntas, ciclo após ciclo, produzem as mesmas três respostas.

- Foco em processo e colaboração, não em apontar pessoas
- Termina com no máximo duas ou três ações concretas, com dono e prazo. Retrospectiva sem ação vira desabafo recorrente
- As ações entram no backlog do time, senão competem com o trabalho "de verdade" e nunca acontecem
- **Revisar as ações da retrospectiva anterior antes de levantar novas** — é o item que mais se pula e o que mais sustenta a cerimônia

**Segurança para falar** depende menos de dinâmica e mais do que acontece depois: quando um problema apontado é tratado, o time volta a apontar; quando vira constrangimento ou some sem resposta, o time aprende a não trazer.

Parte dos problemas está fora do alcance do time — dependência de outra área, decisão organizacional. Vale registrar e encaminhar pelo Master em vez de forçar uma ação interna que não resolve.

## O caminho de uma história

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

**Etapa não é fase.** O diagrama mostra ordem lógica, não um portão por caixa. Na prática as etapas se sobrepõem: o teste é escrito junto com a implementação, o review acontece em par enquanto o código é escrito, e o deploy é consequência do build verde. Uma história pequena percorre tudo isso em um dia, várias vezes. Se cada etapa virar entrega formal para a seguinte, o fluxo volta a ser sequencial e o lote cresce em cada fronteira.

**Os quatro retornos.** O que diferencia este fluxo de uma esteira são as setas que voltam. Elas não são exceção nem sinal de erro: são o mecanismo de correção do processo.

| Retorno | Quando acontece | O que significa |
|---|---|---|
| Comitê → Análise de requisitos | A proposta não convence, ou falta informação para decidir | A demanda volta para ser reanalisada, não é descartada |
| Revisão → Entregas na main | O revisor pede ajuste | A correção vira novo commit na main, não uma branch parada |
| Staging → Entregas na main | A verificação em staging encontra problema | A correção segue o mesmo caminho de qualquer mudança |
| Health Check → Staging | O check pós-release acusa comportamento fora do esperado | Investiga-se em staging antes de mexer na release |

Um fluxo sem retorno só funciona quando ninguém erra. Um fluxo com retorno em que ninguém volta é o mesmo fluxo, com a seta de enfeite. O que não deve acontecer é a etapa ser **pulada**: requisito que entra no backlog sem passar pela DoR, código que chega à release sem revisão, release que sobe sem health check.

O hexágono inicial é o único ponto de entrada desenhado. Bug em produção não entra por ali — ver [[hotfix|QA]].

### Entrada e avaliação da demanda

**Demanda bruta** é o pedido como ele chega: uma conversa, um e-mail, uma reclamação, uma ideia em reunião. Ainda não é requisito, não tem critério de aceite e frequentemente descreve uma solução em vez do problema. Registrar a demanda na forma original tem valor: quando, meses depois, alguém perguntar por que determinada funcionalidade existe, o texto original responde melhor do que a história já traduzida.

<!-- DEFINIR: por onde a demanda bruta entra (canal, formulário, item no board) e quem é responsável por recebê-la -->

**Análise de requisitos** traduz o pedido em requisito: o que exatamente se quer, para quem, e qual problema isso resolve. É aqui que a solução proposta pelo solicitante é separada do problema que ele tem — frequentemente há um caminho mais simples para o mesmo resultado. A análise produz o problema descrito em termos de quem sente o efeito dele, o escopo do que está dentro e principalmente do que está fora, as dependências e riscos visíveis, e as perguntas ainda sem resposta. Análise que não termina com pergunta nenhuma normalmente não foi feita a fundo.

**Refino das propostas** transforma a demanda analisada em uma ou mais propostas de atendimento, com o que cada uma custa e o que cada uma entrega — é o que dá ao comitê algo comparável para decidir. Refinar aqui não é detalhar tecnicamente até o último caso de borda, porque isso ainda vai custar caro se a demanda for recusada; é chegar ao ponto em que a decisão possa ser tomada com informação suficiente. Proposta boa deixa explícito o que ela **não** cobre, que é o que evita a surpresa três sprints depois.

**Comitê de avaliação** é o ponto de decisão do fluxo, com três caminhos: voltar para análise, quando falta informação ou o escopo não convence; seguir para priorização; ou seguir para montagem do DOR. Os dois últimos acontecem em paralelo e se reencontram na seleção de requisitos. O comitê é também onde a recusa é dita em voz alta — demanda que fica indefinidamente em análise, sem ser aceita nem recusada, consome atenção de todo mundo e não entrega nada.

<!-- DEFINIR: quem compõe o comitê de avaliação, com que frequência ele se reúne e como a decisão é registrada -->

### Preparação do backlog

**Priorização e DOR correm em paralelo.** A priorização define a ordem em que os requisitos aprovados serão atendidos; priorizar é comparar, e lista em que tudo é alta prioridade não é lista priorizada. A montagem do DOR prepara o requisito para poder entrar em desenvolvimento: descrição clara, critérios de aceite escritos, dependências resolvidas. Ver [[Definition of Ready|QA]].

São dois eixos diferentes, e confundi-los é o que mais atrasa sprint: prioridade alta com DOR incompleto faz o item entrar porque é urgente, e a equipe descobre no meio do caminho o que ninguém definiu.

**Seleção de requisitos** é onde os dois eixos se encontram: o backlog é formado pelo que está pronto **e** bem posicionado na ordem. Backlog com itens não prontos no topo obriga a equipe a garimpar, e garimpar é trabalho invisível que ninguém contabiliza.

**Estimativa de esforço** dimensiona os itens selecionados para que o escopo caiba na capacidade real — ver a seção de [[Planning|Processos-da-equipe]] acima. A estimativa vale mais pela conversa que provoca do que pelo número que produz: divergência grande entre duas pessoas quase sempre significa que elas entenderam o requisito de forma diferente, e isso precisa ser resolvido antes do código. Item que a equipe não consegue estimar não está pronto; ele volta ao refinamento ou é fatiado.

**DOD.** Com o escopo estimado, define-se o que significa "pronto" para aqueles itens. No diagrama o DOD aparece antes do sprint porque é aqui que ele é **acordado**; a conferência acontece no fim, quando a tarefa é encerrada. Definir depois de pronto é definir para caber no que já foi feito. Ver [[Definition of Done|QA]].

**Definição do MVP e sprint backlog** caminham juntas: o MVP é o recorte mínimo que já entrega valor e pode ser colocado na frente de alguém; o sprint backlog é o que a equipe se compromete a entregar no ciclo. O MVP delimita o que entra no recorte, o sprint backlog delimita o que cabe no tempo, e as duas restrições juntas formam o escopo real.

**Criação de tarefas** transforma o requisito em trabalho executável: tarefas com responsável, tamanho de um dia ou menos, e referência ao requisito de origem — é essa referência que sustenta a [[cadeia de rastreabilidade|Rastreabilidade-de-requisitos]]. Tarefa que ninguém consegue começar sem antes perguntar alguma coisa ainda não é tarefa, é anotação.

### Análise e design técnico

Antes de escrever código, vale gastar alguns minutos entendendo o impacto da mudança no sistema existente. Para histórias pequenas isso é mental; para as de impacto maior, vale registrar.

Perguntas úteis: a mudança toca algum ponto já mapeado em ADR? Há modelo de dados ou integração externa envolvidos? Existe algo semelhante já implementado que deveria servir de padrão? Alguém mais está mexendo nessa área agora? Como esta mudança volta atrás, se der errado?

Sob trunk-based há uma pergunta a mais: **qual a sequência de commits pequenos que leva do estado atual ao desejado, mantendo a main funcionando em cada passo.** As opções usuais — commit direto, feature toggle, branch by abstraction, parallel change — estão em [[Integração contínua|Integracao-continua]]. Escolher essa estratégia é parte do design, não detalhe de implementação: decidir depois costuma resultar em código que fica dias fora da main esperando ficar apresentável.

**Análise não é fase.** Se virar documento que precisa ser aprovado antes de começar, o fluxo volta a ser sequencial. O sinal de excesso é gastar mais tempo desenhando a solução do que a implementação levaria; quando a dúvida for grande demais para resolver no papel, um spike curto responde melhor que mais análise.

### Implementação

- Commits pequenos e frequentes, cada um seguindo o padrão de commit
- Integrar na main todo dia. Não guardar trabalho isolado por mais de um dia
- Funcionalidade incompleta protegida por feature toggle, não por branch separada
- Todo commit mantendo o build passando
- Teste escrito junto com o código, no mesmo commit ou muito perto dele

**O ritmo do dia:** puxar a main pela manhã e várias vezes ao longo do dia é o que evita descobrir a divergência só no fim. Antes de empurrar, rode a suíte localmente; depois de empurrar, acompanhe o build — empurrar e sair sem verificar é como a main passa a noite vermelha.

**Quando travar**, impedimento não espera a próxima daily. Se a dúvida é de escopo, pergunte ao PO; se é técnica, chame alguém do time. Meio dia parado adivinhando custa mais do que qualquer interrupção. Se a implementação revelar que a história estava mal entendida, isso volta para conversa antes de virar código.

**O que não fazer:** guardar o commit até o código ficar bonito (ele fica bonito na main também); aproveitar a mudança para refatorar o arredor (isso é outro commit); criar branch longa "só desta vez"; desabilitar teste que atrapalha em vez de entender por que ele falha.

### Entrega na main, testes e revisão

Do **trabalho na tarefa** saem três tipos de resultado, e o diagrama os separa de propósito: as entregas na `main`, as **tasks não técnicas** e a verificação em staging.

Tasks não técnicas — documentação, alinhamento com quem pediu, ajuste de processo, configuração — são trabalho visível, com tempo reservado, não algo que se faz nas sobras do dia. É delas que sai a **configuração de pipelines e testes de integração**: a esteira que roda em cima de todo commit é construída por alguém, e esse alguém não está entregando funcionalidade naquele dia. Essa caixa não tem seta de saída no diagrama porque não alimenta uma etapa seguinte, alimenta todas. Ver [[Pipeline|Entrega-continua-e-deploy]].

Os **testes unitários** são escritos junto com o código, no mesmo commit ou muito perto dele. São eles que tornam o build auto-testável e, por consequência, tornam possível integrar todo dia sem medo. Entregar na `main` sem teste transfere a verificação para a revisão e para o staging, que são mais lentos e encontram menos. Ver [[Testes|Testes]].

A **revisão por outro desenvolvedor** lê o que foi entregue à luz dos critérios de aceite, das políticas de teste e das convenções do projeto. Dela saem dois caminhos, e os dois estão no diagrama: ajuste, que volta como novo commit na `main`, ou seguir, abrindo o **PR para a branch de homologação**. O detalhe de como revisar está em [[Code review|Processos-da-equipe]], logo abaixo.

**Por que a revisão volta para a main, e não para uma branch.** É a diferença entre este fluxo e o modelo de feature branch. O ajuste pedido na revisão não reabre um ramo separado: vira um commit novo, pequeno, que segue o mesmo caminho do anterior. Assim a `main` continua sendo o único lugar onde o estado atual do sistema existe por inteiro, e ninguém precisa perguntar qual branch tem a versão boa. Ver [[Trunk-based|Integracao-continua]].

### Verificação e entrega

**Testes e verificação em staging.** Três setas chegam nesta caixa — do PR de homologação, do trabalho na tarefa e do health check — o que a torna o ponto de convergência da verificação. Verifica-se o comportamento de ponta a ponta com dados realistas, que a feature toggle correspondente liga e desliga sem efeito colateral, que a mudança não quebrou nada fora do escopo, e que os critérios de aceite foram atendidos de fato e não apenas no teste automatizado. Encontrou problema, a seta volta para as entregas na `main`.

Staging não substitui teste automatizado: cobre o que é caro ou arriscado demais para verificar só em produção, não o que já deveria estar coberto pela pirâmide. Roteiro manual que se repete a cada release deveria estar automatizado. Ver [[Ambientes|Entrega-continua-e-deploy]] e [[Homologação|QA]].

Note que [[QA|QA]] trata homologação dedicada como reservada a mudanças de maior risco, justamente para não recriar o lote que a integração diária desmonta, enquanto no diagrama todo código passa pelo PR de homologação. Vale decidir qual das duas leituras vale.

<!-- DEFINIR: a branch de homologação é obrigatória para toda mudança, ou apenas para as de maior risco? E quem assina a verificação em staging? -->

**PR para a release** é o pedido de promoção do que passou em staging para a linha de entrega, e o último ponto em que uma mudança ainda pode ser barrada antes de virar versão. Ver [[Release branch|Entrega-continua-e-deploy]].

**Live Service** é a etapa entre aprovar esse PR e ter a branch de release — onde a versão é preparada. Alguma coisa acontece ali: versionamento, changelog, aprovação de negócio sobre o que entra, conferência final do DOD dos itens incluídos, preparação de migração de dados quando houver. Enquanto isso não estiver escrito, é o ponto do fluxo em que a entrega pode travar sem que ninguém saiba explicar por quê. Nome sem procedimento continua sendo etapa que cada um executa do seu jeito.

<!-- DEFINIR: o que o Live Service faz entre o PR para a release e a branch release, quem executa e quem aprova -->

**Branch release** é a linha a partir da qual a versão é publicada, e dela saem duas coisas ao mesmo tempo: o sistema entregue e o health check. Em trunk-based, a branch de release é um corte da `main`, não um lugar onde se desenvolve — correção que precisa entrar nela vai primeiro para a `main` e é trazida de lá; o contrário deixa a `main` sem a correção e cria a próxima versão com o mesmo bug já resolvido.

**Health check** verifica que o sistema publicado está de pé e se comportando. Não é o mesmo que "o deploy terminou sem erro": deploy bem-sucedido com sistema respondendo errado é o caso que esta caixa existe para pegar. Ver [[Monitoramento e observabilidade|Monitoramento-e-observabilidade]]. Se o check acusar problema, o diagrama manda de volta para staging — investiga-se em ambiente controlado antes de mexer no que está no ar; quando o impacto em produção não permite esperar, o caminho é desligar a feature toggle correspondente e só então investigar.

<!-- DEFINIR: quais indicadores compõem o health check e por quanto tempo ele é acompanhado após a release -->

**Sistema entregue** não é o mesmo que encerrado. Os itens só se fecham quando o DOD foi conferido e a rastreabilidade reflete o que entrou na versão.

## Code review

Toda mudança passa por revisão de outra pessoa antes de ser considerada pronta, inclusive em fluxo trunk-based. O que muda é a forma.

### O que o revisor observa

- O código faz o que a história pede, nem mais nem menos
- Legibilidade e nomes claros. O revisor deveria entender sem precisar perguntar o óbvio
- Cobertura de teste condizente com o risco da mudança
- Nada que viole os padrões de código — ver [[Arquitetura|Arquitetura]]
- Segurança básica: segredo não commitado, entrada não confiável validada
- Referência ao item de origem na mensagem de commit

Separe o que bloqueia — correção, segurança, quebra de contrato — do que é sugestão de estilo. Aprovar com ressalva menor é melhor do que travar uma mudança pequena por preferência pessoal. Quando a observação for preferência, diga que é preferência: quem escreveu decide.

Mudança que não cabe em uma sessão de leitura atenta não vai ser revisada de verdade, vai ser aprovada. Nesse caso o problema aconteceu antes: a mudança deveria ter chegado em pedaços. Devolver pedindo divisão custa caro depois de pronto, então vale combinar a fatia antes de começar.

### PR de vida curta (horas, não dias)

O modelo padrão de revisão do time: PR pequeno, aberto e fechado no mesmo dia. Só é viável porque os commits já são pequenos.

- Um PR corresponde a um commit lógico, não a uma feature inteira
- Avise o time ao abrir. Revisão rápida depende de resposta rápida
- Revisar o PR de outra pessoa vem antes de começar algo novo seu
- PR demorando para ser revisado é sinal de time sobrecarregado, não de que a revisão pode esperar

**Revisar é interrupção barata.** Deixar um PR esperando para não interromper o próprio trabalho parece eficiente e não é: enquanto ele espera, o código está fora da main divergindo do resto. Quinze minutos de revisão custam menos ao time do que um dia de espera.

**Aprovação não é carimbo.** PR curto reduz o esforço de revisar, e é justamente por isso que aprovar sem ler fica fácil. Aprovação sem leitura é pior do que revisão nenhuma, porque cria a impressão de que houve verificação.

**Abrindo um PR:** título curto e descritivo, no mesmo espírito do padrão de commit; descrição que explica o porquê em vez de repetir o diff; link para a história ou requisito; pipeline passando antes de pedir revisão. Se houver algo que o revisor precise saber e que não esteja evidente no código — uma decisão descartada, um trecho que merece atenção, um efeito fora do arquivo alterado — diga na descrição.

**Aprovando:** ao menos uma aprovação de outra pessoa antes do merge. Aprovação significa "eu revisei e confio nisto", não "não olhei e não tenho objeção". Comentário bloqueante é resolvido antes do merge; sugestão não bloqueante pode virar item separado.

Feche a branch depois do merge. Branch remota abandonada acumula e confunde quem vier procurar o estado atual do trabalho.

<!-- DEFINIR: o merge é feito por quem abriu, logo após a aprovação, ou por quem aprova? -->

**O PR não é o portão.** Sob trunk-based, o PR é meio de revisão, não etapa obrigatória de qualidade. O que garante que a main está saudável é o build auto-testável. Se o PR começar a acumular exigências — mais aprovadores, checklist, aprovação de área específica — o efeito é fila, e o lote volta a crescer.

### Pair / mob programming

Duas pessoas (pair) ou mais (mob) escrevendo código juntas, em tempo real. A revisão acontece durante a escrita, o que permite integrar direto na main sem esperar aprovação assíncrona.

Vale a pena em: problema com alta incerteza técnica; onboarding de alguém novo no time ou em uma parte desconhecida do código; mudança de alto risco; área que só uma pessoa conhece; trabalho que travou.

Uma pessoa escreve, a outra acompanha pensando um passo à frente: o caso não tratado, o nome melhor, o teste que falta. Os papéis se alternam com frequência — quem só assiste desliga em pouco tempo. Sessões precisam de pausa: duas ou três horas rendem, um dia inteiro cansa mais do que produz.

**Substitui o review** para o que foi escrito em conjunto, e isso precisa estar combinado explicitamente com o time. Sem acordo, o commit fica esperando aprovação de alguém que não participou.

Não é o modelo padrão para todo o trabalho, e não é sessão de vigilância: se uma pessoa dita e a outra digita, há duas pessoas ocupadas produzindo o trabalho de uma. Diferença grande de experiência exige atenção — deixar quem tem menos prática no teclado a maior parte do tempo costuma resolver.

### Review pós-merge

Para mudanças de risco muito baixo, o commit é integrado direto na main e revisado logo em seguida: correção trivial e óbvia, autor com contexto alto na área e confiança do time, reversão rápida e barata.

**Não usar** para mudança que afete comportamento visível ao usuário, dado sensível, segurança ou contrato entre times. Também não se aplica a quem está chegando ao time ou àquela parte do código.

Quem usa assume o compromisso de reverter o próprio commit rapidamente se o revisor apontar problema depois. Não é menos revisão, é revisão reordenada.

**A revisão precisa realmente acontecer** — este é o ponto em que a prática falha. Uma vez integrado, o commit funciona, e a revisão perde urgência: o "logo depois" vira nunca.

<!-- DEFINIR: como o time garante que os commits pós-merge são revisados, e em que prazo -->

Se a maioria dos commits está indo por aqui, a régua do "risco muito baixo" foi afrouxando. Se o motivo for demora crônica na revisão, a solução é pair ou reduzir o tamanho das mudanças — não dispensar o review.

## Padrão de commit

Mensagem de commit é documentação: explica o porquê para quem ler o histórico depois, inclusive você mesmo daqui a seis meses.

```
tipo(escopo): resumo curto

Corpo opcional explicando o porquê da mudança, não o que
o diff já mostra.
```

Um espaço depois dos dois-pontos, sempre.

### Tipos

| Tipo | Quando usar |
|---|---|
| `feat` | funcionalidade nova |
| `fix` | correção de bug |
| `docs` | documentação, README, wiki |
| `style` | ajuste visual ou de formatação, sem mudança de comportamento |
| `chore` | manutenção, dependências, configuração |
| `refactor` | mudança de estrutura sem alterar comportamento |
| `test` | apenas testes |

Os cinco primeiros já aparecem no histórico do projeto. `refactor` e `test` estão previstos e ainda não foram usados.

### Escopo: o elo com o requisito

| Escopo | Quando usar | Exemplo real |
|---|---|---|
| `USxx-yy` | tarefa de uma User Story do backlog. `xx` é o número da história, `yy` o da tarefa dentro dela | `feat(US01-02): implementar login JWT em cookie e CRUD de usuários` |
| `#N` | tarefa de item técnico, onde `N` é o número da issue no GitHub | `feat(#39): Trigger de disparo automático de alertas` |
| `not-US` | trabalho sem vínculo com história nem issue | `fix(not-US): Remove pasta de teste que causava conflito na merge` |
| *(sem escopo)* | `docs` e `chore` que não pertencem a nenhum item rastreável | `docs: Atualização do README` |

A distinção entre `USxx-yy` e `#N` é a natureza do item: o primeiro entrega valor descrito numa história do backlog, o segundo resolve algo técnico que existe como issue mas não como história — pipeline, modelagem, configuração de infraestrutura.

Preferir `#N` a `not-US` sempre que possível. `not-US` não deixa rastro nenhum: quem lê o histórico depois não tem para onde ir. Se o trabalho merece um commit, normalmente merece uma issue.

### O resumo

O estilo predominante no projeto é a **frase nominal que descreve a entrega**, começando com maiúscula:

```
feat(US06-01): Criação da tela de cadastro e gerenciamento de alertas
feat(US02-04): Busca e listagem de estações
feat(#35): Listagem de alertas
style(#14): Estilização da página de login
```

O que importa é que o resumo diga o que passou a existir. Evite mensagens que não dizem nada: "ajustes", "correções", "wip", "revisão do PR". Elas custam o mesmo para escrever e não servem a ninguém depois.

Não há limite de caracteres definido. Vale saber que as ferramentas que listam histórico mostram só a primeira linha e cortam o que não couber.

### O corpo

Commit pequeno e evidente pode ter só a primeira linha. O corpo importa quando a decisão não é óbvia, quando algo foi descartado no caminho, ou quando a mudança tem efeito além do arquivo alterado:

```
fix(#39): Corrigir operador do trigger de avaliação de alertas

O CASE não tratava MAIOR_OU_IGUAL, então alerta configurado com
esse operador nunca disparava. A correção veio em migration nova
porque a original já está aplicada nos bancos do time.
```

O corpo não descreve o diff. Ele responde ao que não se enxerga no código: por que a mudança foi feita e o que se considerou.

### Pontos padronizados a partir do histórico

- **`not-US`, não `Not-US`.** As duas grafias aparecem igualmente no histórico. Fica a minúscula, por coerência com o tipo
- **Espaço obrigatório depois dos dois-pontos**
- **Frase nominal, não imperativo.** A versão anterior desta regra pedia imperativo, o que nunca foi a prática do time. Prevaleceu o uso real

### Verificação

O padrão é verificado automaticamente no pipeline. O workflow `.github/workflows/padrao-commit-pr.yaml` roda a cada Pull Request e valida o **título do PR** e a **mensagem de cada commit** que o PR traz, excluindo os commits de merge. O check aparece como **Padrão de commit e PR**.

O que é verificado: o tipo, a forma do escopo, o espaço depois dos dois-pontos e a existência de um resumo. Comprimento não é verificado.

Para corrigir um commit já enviado: `git commit --amend` no último, `git rebase -i` nos anteriores, seguido de push forçado na sua branch. Corrigir o título do PR dispara a verificação de novo sozinho.

Convenção sem verificação decai com o tempo, e a referência ao requisito é justamente o campo que mais se perde. Ver [[Rastreabilidade de requisitos|Rastreabilidade-de-requisitos]].

## Gestão de dívida técnica

Dívida técnica é toda decisão que trocou qualidade e robustez por velocidade, de forma consciente ou não, e que cobra juros — mais esforço no futuro — se não for paga.

**Fontes comuns:** feature toggles esquecidas; atalho tomado sob pressão de prazo, sem o teste correspondente; código antigo que já não segue os padrões atuais; dependência desatualizada; branch by abstraction parada no meio, com duas implementações vivas; teste intermitente que o time aprendeu a ignorar; build lento, que empurra o time a integrar com menos frequência.

**Nem tudo que incomoda é dívida.** Código que ninguém gosta mas que funciona, não é tocado e não atrapalha ninguém não cobra juros. O que caracteriza dívida é o custo recorrente: a área em que toda mudança demora mais, quebra mais ou exige alguém específico.

**Como gerenciar:** dívida relevante entra no backlog como item visível, com o contexto de por que existe — dívida invisível nunca é paga. O PO prioriza junto com o resto do backlog. Refatoração pequena acontece continuamente, dentro do trabalho do dia a dia, sem virar item formal.

**Como justificar a prioridade:** o PO não tem como comparar "refatorar o módulo de pagamento" com uma funcionalidade nova. Cabe ao time traduzir o item em consequência: o que fica mais lento, o que quebra com frequência, qual risco isso representa. Item de dívida escrito em termos técnicos perde a disputa por prioridade sempre, e não por má vontade do PO.

**Pagar junto com o trabalho da área** é o mais barato: o contexto está carregado e o risco é menor. Isso vale para melhoria contida no escopo da mudança — refatoração grande embutida em história de funcionalidade infla o review, mistura entrega com limpeza e dificulta reverter.

Quando o atalho for consciente, registre no momento em que ele é tomado. Depois de pronto, ninguém volta para documentar o que deixou de fazer.

**Sinal de que a dívida está vencendo:** a percepção de que mudanças pequenas passaram a custar caro. Quando estimativas sobem sem que o escopo tenha mudado, geralmente é o sistema cobrando. Ver [[Monitoramento e observabilidade|Monitoramento-e-observabilidade]].

---

[[Inicio|Home]]
