
***

# Política de Documentação do Projeto

## 1. Objetivo

Estabelecer como a equipe identifica, classifica, produz, revisa,
publica e mantém a documentação do projeto, garantindo que as
informações necessárias ao cliente e ao desenvolvimento do sistema sejam
acessíveis, consistentes e atualizadas.

A documentação deve atender a dois propósitos distintos:

-   **Documentação entregável:** materiais destinados ao cliente ou
    definidos como parte das entregas acordadas com ele.
-   **Documentação interna:** materiais utilizados pela equipe para
    desenvolver, testar, revisar, operar e manter o sistema.

A lista definitiva de documentos entregáveis deverá ser confirmada com o
cliente e registrada no contrato ou em outro artefato formal de acordo.

## 2. Tipos de documentação

### 2.1. Documentação entregável

Documentos que atendem a necessidades do cliente e às entregas
formalmente acordadas. A obrigatoriedade de cada documento deve ser
confirmada com o cliente.

  | Documento | Finalidade | Responsabilidade sugerida |
|---|---|---|
| Manual de instalação | Orientar a instalação, configuração e disponibilização do sistema. | Equipe de desenvolvimento |
| Diagrama arquitetural | Representar a arquitetura do sistema, seus componentes, suas responsabilidades e as integrações existentes. | Equipe de desenvolvimento |
| Estratégia de disparos em massa | Descrever a estratégia definida para realizar disparos em massa, incluindo funcionamento, regras e aspectos técnicos envolvidos. | Equipe de desenvolvimento |
| Modelo de dados | Representar a estrutura dos dados, entidades, atributos, relacionamentos e demais informações relevantes do banco de dados. | Equipe de desenvolvimento |
| Teste de carga | Registrar os resultados dos testes realizados para avaliar a capacidade do sistema. | Equipe de desenvolvimento |
| Contrato de manutenção | Formalizar as condições, responsabilidades, serviços e condições relacionadas à manutenção do sistema. | PO, com validação do cliente

> **Observação:** a documentação de rotas da API pode ser entregável ou
> interna, dependendo do que for acordado com o cliente. A classificação
> deve ser registrada no inventário de documentos.

### 2.2. Documentação interna

Documentos voltados à organização do trabalho e à manutenção do sistema.

  | Documento ou conjunto | Conteúdo esperado | Responsabilidade sugerida |
|---|---|---|
| Requisitos e planejamento do produto | Épicos, histórias de usuário, backlog, regras de negócio e critérios de aceitação. | PO, com participação da equipe |
| Documentação DevOps | Processos, fluxos de trabalho, integração e entrega, convenções e evidências dos processos definidos. | Equipe / responsável por DevOps |
| Documentação técnica da API | Contratos, endpoints, autenticação, validações, exemplos de requisição e resposta e códigos de erro. | Equipe de desenvolvimento |
| Documentação de desenvolvimento da equipe | Metodologias, padrões de código, convenções de branches e commits, revisão, testes e fluxos de contribuição. | Equipe |
| Documentação de arquitetura e dados | Componentes, integrações, decisões técnicas, entidades e relacionamentos do banco de dados. | Equipe de desenvolvimento |
| Registros de decisões técnicas | Contexto, alternativas consideradas, decisão tomada e justificativa. | Equipe de Desenvolvimento |

## 3. Processo de documentação

### 3.1. Descoberta da necessidade

A equipe identifica a necessidade de criar ou atualizar um documento
considerando:

1.  O que foi acordado formalmente com o cliente.
2.  As necessidades do cliente e dos usuários do sistema.
3.  As necessidades da equipe para desenvolver, testar, revisar e manter
    o sistema.
4.  As informações necessárias para instalação, operação, suporte e
    evolução do sistema.
5.  Os requisitos funcionais e não funcionais aplicáveis.
6.  As evidências necessárias para demonstrar que os processos definidos
    estão sendo seguidos.

A necessidade identificada deve ser registrada no inventário, mesmo que
a produção do documento seja priorizada para uma sprint futura.

<html><body>
<!--StartFragment--><h3><span>3.2. Geração de documentação pelas atividades do projeto</span></h3><p><span>A produção da documentação deve estar integrada ao fluxo de desenvolvimento do sistema. Cada atividade técnica ou de gestão que gere informações relevantes deve possuir uma responsabilidade documental associada.</span></p><p><span>O responsável pela execução da atividade também será responsável por criar ou atualizar a documentação correspondente, garantindo que as informações sejam registradas durante o desenvolvimento, e não somente ao final do projeto.</span></p><p><span>A documentação deve ser produzida ou atualizada nos seguintes momentos:</span></p><ol start="1"><li><p><strong><span>Planejamento:</span></strong><span> quando uma necessidade, requisito ou funcionalidade for identificada, o responsável pelo planejamento deverá registrar as informações correspondentes.</span></p></li><li><p><strong><span>Definição técnica:</span></strong><span> quando forem estabelecidas decisões sobre arquitetura, banco de dados, integrações ou tecnologias, os responsáveis técnicos deverão registrar as definições e suas justificativas.</span></p></li><li><p><strong><span>Desenvolvimento:</span></strong><span> durante a implementação de funcionalidades ou alterações técnicas, os responsáveis deverão atualizar os documentos afetados.</span></p></li><li><p><strong><span>Testes e validação:</span></strong><span> durante a verificação do sistema, o responsável por QA deverá registrar os procedimentos, resultados e evidências dos testes realizados.</span></p></li><li><p><strong><span>Integração e implantação:</span></strong><span> quando forem definidos ou modificados processos de integração, configuração e implantação, o responsável por DevOps deverá atualizar os procedimentos correspondentes.</span></p></li><li><p><strong><span>Entrega:</span></strong><span> antes da disponibilização de uma versão ou entrega ao cliente, os documentos aplicáveis deverão ser revisados para garantir que representem corretamente o sistema entregue.</span></p></li><li><p><strong><span>Manutenção:</span></strong><span> quando forem identificados erros, alterações ou necessidades de evolução, o responsável pela área afetada deverá atualizar a documentação correspondente.</span></p></li></ol><p><span>A documentação deve acompanhar a atividade que a originou. Portanto, uma atividade não deve ser considerada completamente concluída quando houver documentação obrigatória pendente.</span></p><h4><span>3.2.1. Responsabilidades documentais</span></h4><p><span>Cada área do projeto deve manter os documentos relacionados às suas atividades:</span></p>

### 3.3. Documentação como critério de conclusão

A atualização da documentação é parte dos critérios de conclusão das atividades do projeto (Definition of Done).

Antes de considerar uma atividade concluída, deve-se verificar:

- Se a atividade gerou necessidade de criação ou atualização de algum documento.
- Se o responsável pela atividade realizou a atualização necessária.
- Se as informações documentadas correspondem ao que foi efetivamente implementado.
- Se os documentos afetados foram identificados no inventário.
- Se a documentação passou pela revisão exigida para sua classificação.

Quando uma atividade não gerar necessidade de documentação, isso não significa que um documento deva ser criado artificialmente. A necessidade deve ser avaliada conforme o impacto da alteração no sistema e nos processos.

A conclusão de uma atividade com documentação obrigatória pendente deve ser impedida até que a pendência seja resolvida ou formalmente justificada e registrada.

### 3.4. Definição de responsabilidade e público-alvo

Cada documento deve ter, no mínimo:

-   **Responsável:** pessoa ou função encarregada de criar e manter o
    conteúdo.
-   **Público-alvo:** cliente, usuário final, equipe de desenvolvimento,
    QA, DevOps ou outro grupo pertinente.
-   **Revisor:** pessoa responsável por verificar o conteúdo, quando a
    revisão for exigida.
-   **Local oficial:** local em que a versão válida será mantida.

O responsável pela documentação não precisa ser necessariamente o único
autor, mas deve garantir que o conteúdo permaneça correto e atualizado.

### 3.5. Criação e atualização

Ao criar ou alterar um documento, a equipe deve:

1.  Utilizar os padrões descritos nesta política.
2.  Referenciar os requisitos, histórias de usuário, decisões ou
    alterações relacionadas, quando aplicável.
3.  Registrar o status no inventário.
4.  Incluir exemplos, comandos, diagramas ou imagens quando ajudarem a
    compreender ou reproduzir um procedimento.
5.  Solicitar revisão conforme a classificação e o risco do documento.

Os status permitidos no inventário são:

-   **Planejado:** necessidade registrada, mas o documento ainda não foi
    iniciado.
-   **Em desenvolvimento:** conteúdo em elaboração.
-   **Em revisão:** aguardando verificação.
-   **Aprovado:** revisado e considerado adequado para uso.
-   **Desatualizado:** não representa mais corretamente o sistema ou o
    processo vigente.
-   **Arquivado:** mantido apenas para consulta histórica, sem ser a
    referência atual.

A documentação entregável deve ser revisada antes de sua aprovação e
publicação. A revisão de documentos internos deve ser realizada conforme
o risco, a complexidade e a necessidade da equipe; documentos críticos
também devem passar por revisão.

### 3.6. Revisão, aprovação e publicação

Antes da publicação, verificar se:

-   O documento atende à finalidade e ao público-alvo definidos.
-   O conteúdo está correto, claro e suficientemente completo.
-   Os critérios de aceitação foram atendidos.
-   Os links e referências funcionam.
-   Os exemplos e comandos foram conferidos, quando aplicável.
-   As informações estão consistentes com a versão atual do sistema.
-   O responsável, o status e o registro de versão ou alteração estão
    identificados.

Após a revisão, o documento deve ser aprovado pelo responsável definido
e publicado no local oficial correspondente. Rascunhos podem ser
elaborados no Google Docs, mas a versão oficial deve ficar no local
definido no inventário.

### 3.7. Manutenção e melhoria contínua

A documentação deve ser reavaliada quando houver mudanças que afetem seu
conteúdo, por exemplo:

-   Alterações em requisitos, regras de negócio ou critérios de
    aceitação.
-   Inclusão, remoção ou mudança de funcionalidades, rotas ou contratos
    da API.
-   Alterações na arquitetura, no banco de dados, nas integrações ou na
    configuração.
-   Mudanças nos procedimentos de instalação, implantação, testes ou
    operação.
-   Alterações nos padrões, ferramentas ou fluxos de trabalho da equipe.
-   Identificação de erros, lacunas ou dificuldades recorrentes durante
    o uso do documento.

Quando uma mudança tornar um documento incorreto, o status deve ser
aprovado para **Desatualizado** até que ele seja corrigido ou
substituído. A atualização deve ocorrer, preferencialmente, junto da
mudança que a motivou, evitando que o código e a documentação fiquem
divergentes.

## 4. Padrões de documentação

Todo documento deve seguir os padrões aplicáveis abaixo:

1.  **Identificação:** título claro, finalidade, responsável,
    público-alvo, status e data da última atualização.
2.  **Organização:** títulos e subtítulos que facilitem a leitura e a
    localização das informações.
3.  **Linguagem:** texto objetivo, consistente e adequado ao
    público-alvo; explicar siglas e termos específicos quando
    necessário.
4.  **Rastreabilidade:** indicar requisitos, histórias de usuário,
    decisões, tarefas ou alterações relacionadas, quando aplicável.
5.  **Reprodutibilidade:** incluir comandos, parâmetros, exemplos de
    entrada e saída e pré-requisitos quando forem necessários para
    executar um procedimento.
6.  **Representação visual:** utilizar diagramas para arquiteturas,
    fluxos ou relações complexas quando isso facilitar a compreensão.
7.  **Referências:** manter links para documentos relacionados e evitar
    duplicar conteúdo que já esteja documentado em uma fonte oficial.
8.  **Critérios de aceitação:** definir condições objetivas para
    verificar se o documento está completo e adequado.
9.  **Histórico:** registrar alterações relevantes, incluindo versão ou
    data, descrição da mudança e responsável.
10. **Atualização:** revisar o conteúdo quando mudanças relevantes no
    sistema ou no processo afetarem sua validade.

### 4.1. Critérios gerais de aceitação

Salvo critérios específicos definidos para cada documento, considerar
que ele está pronto quando:

-   Seu objetivo e público-alvo estão claros.
-   As informações essenciais para sua finalidade estão presentes.
-   O conteúdo foi conferido pelo responsável e, quando exigido, por um
    revisor.
-   As referências e os exemplos foram verificados.
-   O documento está no local oficial e consta no inventário.
-   Não há divergências conhecidas em relação à versão vigente do
    sistema.

## 5. Organização e armazenamento

O inventário deve apontar para a fonte oficial de cada documento. A
equipe pode utilizar os seguintes locais, conforme o tipo de conteúdo:

  | Local | Uso recomendado |
|---|---|
| GitHub Wiki | Documentação técnica e interna, como arquitetura, processos, padrões e orientações para a equipe. |
| Repositório GitHub | Arquivos vinculados ao código, como README.md, guias de contribuição e instruções de execução. |
| Google Docs | Elaboração colaborativa de rascunhos e documentos em revisão. Se for a fonte oficial, isso deve constar no inventário. |
| Ferramenta de documentação da API | Especificação navegável dos endpoints, quando houver uma ferramenta adotada pela equipe. |

A equipe deve evitar manter cópias divergentes de um mesmo documento em
vários locais. Quando houver uma versão oficial e outras cópias de
consulta, deve ficar claro qual delas é a referência válida.

## 6. Inventário de documentos

O inventário é o registro central para acompanhar a existência, a
responsabilidade, a localização e a situação de cada documento. Ele está localizado na aba de Documentos do Jira.

### 6.1. Campos do inventário

  | Campo | Descrição |
|---|---|
| Título | Nome único e descritivo do documento. |
| Objetivo | Necessidade que o documento atende. |
| Origem | Contrato, requisito, história de usuário, decisão técnica ou necessidade de manutenção. |
| Status | Situação atual do documento. |
| Responsável | Pessoa ou função que mantém o conteúdo. |
| Público-alvo | Pessoas que utilizarão o documento. |
| Revisor | Pessoa responsável pela revisão, quando aplicável. |
| Local oficial | Link ou caminho da versão válida. |
| Gatilhos de atualização | Mudanças que exigem revisar o conteúdo. |
| Critérios de aceitação | Condições verificáveis para considerar o documento adequado. |
| Última atualização | Data da alteração mais recente. |
| Versão ou histórico | Identificação da versão ou referência ao histórico de alterações. |

## 7. Revisão desta política

Esta política deve ser revisada quando houver mudanças relevantes no
processo de desenvolvimento, nas ferramentas adotadas, nas necessidades
do cliente ou nos critérios de avaliação do projeto.

As alterações nesta política devem ser registradas e comunicadas à
equipe. A versão vigente deve permanecer no local oficial definido pelo
grupo.
