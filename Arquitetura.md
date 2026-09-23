# Arquitetura

Documentação viva do sistema: como ele é estruturado, como os dados fluem e quais decisões moldaram isso. Esta página é específica do produto e serve de esqueleto para o time preencher e manter.

## Documentos do projeto

| Documento | Onde |
|---|---|
| Mapeamento de requisitos | [Google Docs](https://docs.google.com/document/d/1frMW0sgRZHtlSRYKZFOMzRDGUbtX_9m7-jq2fE_68Kc/edit) · [PDF no repo](https://github.com/Kernel-Panic-FatecSjc/KP-4DSM-API/blob/main/docs/Mapeamento%20de%20Requisitos%20-%20Kernel%20Panic.pdf) |
| Product Backlog | [PDF no repo](https://github.com/Kernel-Panic-FatecSjc/KP-4DSM-API/blob/main/docs/Product%20Backlog%204%C2%BADSM%20-%20Kernel%20Panic.pdf) |
| Estratégia de testes (Defesa Civil — enchentes e deslizamentos) | [PDF no repo](https://github.com/Kernel-Panic-FatecSjc/KP-4DSM-API/blob/main/docs/Estrategia_Testes_Defesa_Civil_Enchentes_Deslizamentos%203.pdf) |
| Visão do produto, dor do cliente e instalação | [README do repositório](https://github.com/Kernel-Panic-FatecSjc/KP-4DSM-API/blob/main/README.md) |


## Documente o que muda devagar

Documentação de arquitetura desatualizada é pior do que a ausência dela, porque engana quem confia. A defesa contra isso não é disciplina, é escolher bem o que registrar: página que descreve o sistema em detalhe fino desatualiza sozinha em semanas; página que explica limites, responsabilidades e o porquê das escolhas continua válida por anos.

Detalhe que o código já expressa não precisa ser duplicado aqui. O que o código não conta é a intenção: por que este limite existe, o que foi considerado e descartado, qual restrição levou a esta escolha.

Sempre que houver mudança relevante — nova integração, alteração no modelo de dados, decisão registrada em ADR — atualize esta página como parte da entrega, no mesmo PR, não como tarefa separada para depois. Isso faz parte da Definition of Done descrita em [[Processos da equipe|Processos-da-equipe]].

## Visão geral do sistema

Ponto de entrada para quem quer entender o sistema em alto nível. Deve conter:

- **Propósito** — o que o sistema faz, em poucas frases
- **Principais componentes** — serviços, módulos ou camadas principais e como se relacionam
- **Tecnologias principais** — linguagem, framework, banco de dados, infraestrutura
- **Fronteiras do sistema** — o que é responsabilidade deste sistema e o que é de outro
- **Onde encontrar o quê** — mapa rápido de onde ficam as partes mais importantes do código

**Propósito.** Plataforma de monitoramento e alerta de desastres naturais para a Defesa Civil: cadastro de estações meteorológicas com sensores parametrizáveis, ingestão de leituras, dashboard em tempo real e disparo automático de alarmes quando uma medida cruza o limite configurado.

**Stack.** API em NestJS + Prisma sobre PostgreSQL com PostGIS; frontend em Next.js; coleta em campo por datalogger ESP32. Monorepo com `kernelpanic-backend/` e `frontend/frontend/`.

**Onde fica o quê.** Cada módulo do backend vive em `kernelpanic-backend/src/<modulo>/` com controller, service e DTOs próprios: `autenticacao`, `usuarios`, `estacoes`, `ingestao`, `alarmes`, `alertas`, `dashboard`. O acesso ao banco é centralizado em `src/prisma/prisma.service.ts`, e o schema e as migrations em `prisma/`.

<!-- DEFINIR: fronteiras do sistema — o que é responsabilidade desta plataforma e o que é de outro órgão/sistema -->

## Diagrama de componentes

O diagrama responde a uma pergunta: quem fala com quem, e por qual meio. Inclua cada componente ou serviço principal como uma caixa, as conexões entre eles com direção clara e o tipo indicado (chamada síncrona, fila, evento), as fronteiras externas e os bancos de dados com quem acessa cada um.

Deixe de fora detalhe interno de componente, classe, tabela e configuração de infraestrutura. Esses envelhecem rápido e existem melhor documentados no próprio código. Um diagrama que tenta mostrar tudo não é consultado, porque leva mais tempo para entender do que abrir o repositório.

Prefira vários diagramas pequenos: um panorama com poucas caixas e, quando necessário, diagramas específicos de um fluxo — autenticação, processamento de pedido, integração com determinado parceiro. Cada um responde a uma pergunta e cabe na tela.

### Como manter

Prefira ferramenta versionável em texto, como Mermaid ou PlantUML, em vez de imagem estática. Assim o diagrama é revisado como código, dentro do próprio code review, e não desatualiza em silêncio. Melhor ainda é gerar o diagrama a partir da configuração real, quando for possível: diagrama gerado não mente; diagrama desenhado registra o sistema no dia em que alguém teve tempo.

```mermaid
flowchart LR
    ESP32{{"Datalogger ESP32<br/>(estação em campo)"}} -->|"POST /ingestao/telemetria<br/>header x-chave-estacao"| API
    ESP32 -.->|"GET /ingestao/estacoes/:vid/parametros"| API

    Browser["Frontend Next.js<br/>(navegador)"] -->|"HTTP + JWT em cookie"| API

    subgraph API["API NestJS"]
        direction TB
        Auth["autenticacao<br/>login, guards, JWT"]
        Ingestao["ingestao<br/>telemetria + parâmetros"]
        Estacoes["estacoes"]
        Usuarios["usuarios"]
        Alarmes["alarmes"]
        Alertas["alertas"]
        Dashboard["dashboard"]
        Prisma["prisma<br/>(PrismaService)"]
    end

    Auth --> Prisma
    Ingestao --> Prisma
    Estacoes --> Prisma
    Usuarios --> Prisma
    Alarmes --> Prisma
    Alertas --> Prisma
    Dashboard --> Prisma

    Prisma -->|SQL| DB[("PostgreSQL + PostGIS")]

    subgraph DB_interno["Dentro do banco"]
        Bruta["leituras_brutas<br/>payload + ponto PostGIS"]
        Medidas["medidas"]
        Trigger[["trg_avaliar_alerta_medida<br/>AFTER INSERT → Alarme"]]
        Bruta -. "conversão ainda não implementada" .-> Medidas
        Medidas --> Trigger
    end

    DB --- DB_interno
```

Como ler: a API é um monólito modular NestJS; cada módulo expõe seu próprio controller e acessa o banco pelo `PrismaService`. O datalogger publica em `POST /ingestao/telemetria`, que responde `202 Accepted` e é protegido pelo header `x-chave-estacao` — quando `INGESTAO_CHAVE_API` não está configurada, o guard libera a rota e apenas registra um aviso no log. A ingestão grava somente `leituras_brutas`, com o ponto geográfico montado via PostGIS; a conversão de leitura bruta em `medidas` ainda não existe no código, e é a lacuna atual da cadeia. A avaliação de alerta não é feita na aplicação: é o trigger `trg_avaliar_alerta_medida`, disparado `AFTER INSERT ON medidas`, que gera o alarme quando o limite configurado é cruzado.

A wiki do GitHub renderiza Mermaid diretamente, então o diagrama vive no texto da página em vez de em anexo — e é revisado junto com o código que ele descreve.

<!-- DEFINIR: se existir a imagem original da arquitetura (Drive, Figma, draw.io), linkar aqui ao lado do diagrama -->

## Integrações externas

Todo sistema ou serviço de terceiros do qual o produto depende, ou que depende dele. Para cada integração, documentar:

- **Propósito**: por que a integração existe
- **Direção**: o sistema chama, é chamado, ou os dois
- **Contrato**: link para a documentação da API ou do protocolo
- **Comportamento em falha**: o sistema degrada de forma controlada ou para de funcionar
- **Responsável do lado externo**: contato e canal de suporte, quando houver
- **Autenticação**: que tipo de credencial, e onde ela é guardada — ver [[Entrega contínua e deploy|Entrega-continua-e-deploy]]
- **Ambientes**: existe sandbox, ou só produção?

### Assuma que vai falhar

A pergunta não é se a integração vai cair, é o que acontece quando cair. Vale ter definido, para cada uma: se há timeout, se há repetição automática, se existe caminho degradado, e o que o usuário vê nesse caso.

Integração sem timeout definido é a forma mais comum de uma indisponibilidade externa virar indisponibilidade própria. O serviço não responde, as requisições se acumulam, e o sistema cai junto com o parceiro.

### O contrato muda sem aviso

Do lado externo, a mudança é uma versão nova; do seu, é uma quebra em produção. Isso torna útil ter um teste que verifique o contrato de forma independente da suíte principal, e monitoramento que separe erro próprio de erro do parceiro — ver [[Monitoramento e observabilidade|Monitoramento-e-observabilidade]].

Sandbox raramente é igual a produção: dado sintético, limite de requisição diferente, comportamento de erro simplificado. Passar na sandbox é sinal fraco, e vale saber disso ao decidir o que homologar.

### Trocar uma integração

Adotar, trocar ou remover integração é o caso típico de *branch by abstraction*: a abstração permite manter a integração antiga funcionando enquanto a nova é construída, e alternar entre as duas com uma feature toggle — ver [[Integração contínua|Integracao-continua]].

Vale também poder desligar uma integração instável sem deploy. Uma toggle operacional por integração externa é barata de criar e resolve o incidente em segundos.

## Decisões de arquitetura (ADRs)

Um ADR (*Architecture Decision Record*) registra uma decisão técnica importante, o contexto em que foi tomada e as alternativas consideradas, para que ninguém precise adivinhar depois por que aquilo foi feito daquele jeito.

Diagrama envelhece; decisão datada, não. O ADR continua verdadeiro mesmo depois que a decisão for revertida — nesse caso, um novo ADR a substitui e o anterior permanece como histórico. É também o registro que mais serve à [[Rastreabilidade de requisitos|Rastreabilidade-de-requisitos]]: liga a estrutura atual do sistema ao requisito ou à restrição que a motivou.

### Quando escrever

- Escolha entre abordagens concorrentes, com trade-offs reais
- Adoção de dependência ou biblioteca de peso
- Mudança estrutural no [[banco de dados|Banco-de-dados]] ou em uma integração externa
- Decisão que, questionada daqui a um ano, exigiria mais do que "porque sim" como resposta
- Decisão de **não** fazer algo, quando a alternativa era plausível e vai voltar à pauta

Decisão pequena e local, contida em uma função e sem impacto amplo, não precisa desse formalismo.

### Formato sugerido

```
# ADR NNNN: título curto da decisão

Status: proposto / aceito / substituído por ADR-XXXX
Data: AAAA-MM-DD
Contexto: qual problema motivou essa decisão
Decisão: o que foi decidido
Alternativas consideradas: o que mais foi avaliado, e por que não foi escolhido
Consequências: o que essa decisão implica, positivo e negativo
```

ADR não é editado depois de aceito. Se a decisão muda, cria-se um novo que referencia e substitui o anterior, preservando o histórico.

### O contexto é a parte que envelhece bem

Daqui a dois anos, ninguém vai discordar do que foi decidido: vai discordar por não saber o que se sabia na época. Registre a restrição que existia — prazo, time pequeno, dependência que não podia mudar, informação que faltava — porque é isso que distingue uma decisão errada de uma decisão razoável em circunstância diferente.

Alternativa descartada tem o mesmo valor. Sem ela, alguém vai propor exatamente o que já foi avaliado e rejeitado, e a discussão recomeça do zero.

Consequência negativa não é opcional. Toda escolha arquitetural tem custo, e ADR que lista apenas benefícios não registrou uma decisão, registrou uma justificativa — inútil no momento em que o custo aparece, porque ninguém sabe se ele foi previsto ou se é surpresa.

### Escrever antes ou depois

Escrever antes da implementação, com status proposto, funciona quando há discordância real no time: o texto organiza a discussão. Escrever depois, com a decisão já tomada na prática, funciona para o caso comum e evita transformar o ADR em portão de aprovação. O que não vale é escrever muito depois — passadas algumas semanas, o contexto já se perdeu e o que sai é reconstrução, não registro.

<!-- DEFINIR: os ADRs ficam no repositório, em /docs/adr, ou aqui na wiki? Escolha um dos dois: ADR espalhado entre os dois lugares não é encontrado em nenhum -->

## Padrões de código e convenções

Convenções compartilhadas reduzem o esforço de ler código de outra pessoa e deixam o code review mais rápido, porque liberam o revisor para olhar lógica em vez de estilo.

O que costuma valer a pena padronizar:

- Formatação e lint, automatizados — de preferência no pre-commit, não discutidos manualmente em review
- Convenção de nomenclatura de arquivos, classes, funções e variáveis
- Estrutura de pastas e onde cada tipo de código vive
- Padrão de tratamento de erro e de log
- Convenções específicas da stack do projeto

### Consistência vale mais que a escolha em si

Para a maior parte dessas decisões, qualquer opção razoável funciona. O ganho vem de todo mundo fazer igual, não da opção escolhida. Por isso o critério para adotar um padrão novo não é ele ser melhor, é ser melhor o bastante para justificar a mudança do que já existe.

Regra que só existe em texto é aplicada de forma desigual e vira comentário de review. Formatação, ordem de importação, limite de linha e a maior parte das convenções sintáticas cabem em ferramenta. O que sobra para o texto é o que a ferramenta não verifica: onde colocar cada tipo de código, como tratar erro, quando criar abstração — e essas merecem exemplo, porque descrição abstrata não é seguida.

### Mudar um padrão

Quando o time decidir mudar uma convenção, decida também o que fazer com o código existente. Três opções, todas legítimas: converter tudo de uma vez, em commit próprio e separado de qualquer mudança de comportamento; converter aos poucos, à medida que cada área for tocada; ou deixar o antigo como está e aplicar a regra só ao novo. O que não funciona é não decidir.

Se uma convenção é sistematicamente ignorada, ela deveria ser removida da lista ou automatizada. Regra que ninguém segue e ninguém cobra só ocupa espaço e enfraquece as demais.

<!-- DEFINIR: registrar aqui, ou linkar, as convenções específicas da stack e a configuração de lint -->

---

[[Inicio|Home]]
