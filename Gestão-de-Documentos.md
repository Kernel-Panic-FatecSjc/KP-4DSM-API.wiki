# DOCUMENTAÇÃO TÉCNICA

## Gestão de Documentação

**Projeto SIGVIA — Sistema Integrado de Geomonitoramento e Alerta**  
**Documentação de DevOps**  
**Projeto Acadêmico — Curso de Desenvolvimento de Software Multiplataforma (DSM)**  
**Autor:** Paula Emy Tamay  
**Setembro de 2026**

---

## Sumário

1. [Objetivo](#1-objetivo)
2. [Importância da documentação no DevOps](#2-importância-da-documentação-no-devops)
   - [2.1. Facilita comunicação](#21-facilita-comunicação)
   - [2.2. Apoia colaboração](#22-apoia-colaboração)
   - [2.3. Reduz risco de erros](#23-reduz-risco-de-erros)
   - [2.4. Facilita onboarding](#24-facilita-onboarding)
   - [2.5. Contribui na melhora contínua](#25-contribui-na-melhora-contínua)
3. [Responsabilidades da Gestão de Documentos](#3-responsabilidades-da-gestão-de-documentos)
4. [Estrutura e organização da documentação](#4-estrutura-e-organização-da-documentação)
5. [Fluxo de criação e atualização](#5-fluxo-de-criação-e-atualização)
6. [Padrões de documentação](#6-padrões-de-documentação)
7. [Controle e versionamento](#7-controle-e-versionamento)
8. [Matriz de Documentos](#8-matriz-de-documentos)
9. [Critérios para manutenção](#9-critérios-para-manutenção)
10. [Atuação durante as sprints](#10-atuação-durante-as-sprints)
11. [Resultados esperados](#11-resultados-esperados)
12. [Considerações finais](#12-considerações-finais)
13. [Referências](#13-referências)

---

## 1. Objetivo

Este documento tem como objetivo estabelecer as diretrizes para a Gestão de Documentos do grupo Kernel Panic, definindo como as informações técnicas, operacionais e processos desenvolvidos durante o projeto devem ser organizadas, estruturadas, atualizadas e disponibilizadas.

A Gestão de Documentos tem como finalidade garantir que o conhecimento adquirido durante as sprints esteja acessível a todos a fim de evitar falhas de comunicação entre todos os membros da equipe, além de diminuir o risco de erros. Dessa forma, a documentação é uma parte vital do desenvolvimento de DevOps, ajudando a construir uma base sólida para entrega de um software de alta qualidade.

## 2. Importância da documentação no DevOps

### 2.1. Facilita comunicação

No ambiente de DevOps, os integrantes trabalham de maneira mais integrada. A documentação auxilia a estabelecer um entendimento comum entre os membros da equipe, permitindo que todos estejam na mesma página sobre as ferramentas, processos e práticas. Na API, por exemplo, é essa documentação que garante que toda a equipe compartilhe o mesmo entendimento sobre como a API, o frontend e os dataloggers em campo se comunicam entre si.

### 2.2. Apoia colaboração

A documentação fornece um registro de decisões, processos e práticas acessível a todos. Isso é especialmente útil em equipes com diferentes níveis de entendimento técnico.

### 2.3. Reduz risco de erros

Em um projeto, onde todos seus aspectos são documentados, as chances de erros devido a mal-entendidos ou falta de informações é bastante reduzida, especialmente em ambientes automatizados, já que a documentação ajuda na identificação de falhas ou erros na configuração.

### 2.4. Facilita onboarding

Uma documentação abrangente facilita bastante no caso de novos membros na equipe. Ela ajuda a acelerar o processo de integração, fornecendo um guia claro sobre sistema, ferramentas e práticas.

### 2.5. Contribui na melhora contínua

A documentação não é algo estático, ela deve evoluir junto com o projeto. Isso permite que a equipe reflita sobre práticas atuais e identifique melhorias.

## 3. Responsabilidades da Gestão de Documentos

- Organizar e estruturar a documentação técnica e operacional do projeto.
- Definir o local apropriado para armazenamento de cada tipo de documentação.
- Documentar procedimentos necessários para configuração, desenvolvimento, testes e execução do sistema.
- Registrar decisões e informações relevantes para a continuidade do projeto.
- Facilitar a localização das informações pelos integrantes da equipe.
- Identificar informações ausentes, duplicadas ou desatualizadas.
- Revisar a documentação após mudanças relevantes no sistema ou nos processos.
- Promover a padronização da linguagem, estrutura e organização dos documentos.

## 4. Estrutura e organização da documentação

### 4.1. Visão geral do sistema

Apresenta o propósito do sistema, seus principais componentes, tecnologias e funcionamento geral. No caso da API, esse documento descreve o sistema como uma plataforma de monitoramento e alerta de desastres naturais para a Defesa Civil, voltada ao acompanhamento de enchentes e deslizamentos a partir de estações meteorológicas equipadas com sensores (dataloggers ESP32).

### 4.2. Arquitetura

Registra a organização dos componentes da aplicação, integrações, serviços e decisões arquitetônicas relevantes. Na API, essa documentação registra as tecnologias usadas no projeto.

### 4.3. Banco de dados

Documenta entidades, relacionamentos, estrutura de dados e alterações relevantes no modelo de persistência.

### 4.4. Documentação de desenvolvimento da equipe

#### 4.4.1. Metodologias

Documenta as metodologias e práticas utilizadas pela equipe durante o desenvolvimento do projeto, incluindo princípios, cerimônias, papéis e formas de organização do trabalho.

#### 4.4.2. Padrões de desenvolvimento

Define os padrões e convenções adotados pela equipe para desenvolvimento, organização e manutenção do código, contribuindo para a padronização e qualidade do projeto.

#### 4.4.3. Organização do Github

Descreve a estrutura utilizada no GitHub para organização do projeto, incluindo repositórios, branches, commits, pull requests, issues, Wiki e demais recursos utilizados pela equipe.

#### 4.4.4. Processos

Registra os procedimentos adotados pela equipe durante o desenvolvimento, desde o planejamento das atividades até a implementação, revisão e entrega das funcionalidades.

#### 4.4.5. Fluxos

Apresenta os fluxos de trabalho utilizados pela equipe, incluindo o fluxo de desenvolvimento, revisão de código, integração das alterações e conclusão das atividades.

### 4.5. Documentação de requisitos

#### 4.5.1. Backlogs

Lista com breves descrições das funcionalidades desejadas para o produto, com os requisitos priorizados de acordo com o valor de entrega ao cliente.

#### 4.5.2. Épicos

Agrupam funcionalidades e requisitos relacionados a um objetivo maior do produto, permitindo organizar e dividir o desenvolvimento em conjuntos de funcionalidades.

#### 4.5.3. User Stories

Descrevem as funcionalidades do sistema a partir da perspectiva do usuário, apresentando quem necessita da funcionalidade, o que precisa e para que finalidade.

#### 4.5.4. Requisitos

Documentam as necessidades e funcionalidades que o sistema deve atender, incluindo requisitos funcionais e não funcionais.

#### 4.5.5. Regras de negócio

Registram as condições, restrições e critérios que determinam o comportamento do sistema de acordo com as necessidades e regras definidas para o negócio.

### 4.6. Documentação da API

#### 4.6.1. Endpoints

Lista os endpoints disponibilizados pela API, apresentando suas respectivas rotas, finalidades, parâmetros e serviços responsáveis pelo atendimento das requisições.

#### 4.6.2. Métodos HTTP

Documenta os métodos HTTP utilizados pela API, como GET, POST, PUT e DELETE, relacionando-os às operações realizadas no sistema.

#### 4.6.3. Requisições

Descreve a estrutura das requisições realizadas à API, incluindo parâmetros, cabeçalhos, corpo da requisição e formatos de dados utilizados.

#### 4.6.4. Respostas

Documenta os formatos e conteúdos das respostas retornadas pela API, incluindo dados, mensagens e códigos de status HTTP.

#### 4.6.5. Autenticação

Descreve os mecanismos utilizados para autenticação e autorização dos usuários e serviços, incluindo credenciais, tokens e níveis de acesso.

### 4.7. Documentação do usuário final

#### 4.7.1. Manual do usuário

Apresenta orientações para utilização do sistema, descrevendo suas principais funcionalidades e procedimentos de uso de forma acessível ao usuário final.

#### 4.7.2. Manual de Instalação

Apresenta os requisitos e procedimentos necessários para instalação, configuração e execução do sistema.

### 4.8. Documentação DevOps

#### 4.8.1. Integração Contínua

Descreve os processos e ferramentas utilizados para integração e validação das alterações do código.

#### 4.8.2. Entrega e Deploy

Registra os procedimentos, ambientes e etapas necessários para disponibilização da aplicação.

#### 4.8.3. Testes

Centraliza informações sobre estratégias, tipos de testes e procedimentos utilizados para validar o sistema.

#### 4.8.4. Monitoramento e Observabilidade

Documenta mecanismos de acompanhamento da aplicação e informações relevantes para identificação de problemas.

#### 4.8.5. QA

Documenta os procedimentos de garantia da qualidade, incluindo critérios, verificações e práticas utilizadas para assegurar a qualidade das entregas.

#### 4.8.6. CI/CD

Descreve os processos automatizados de integração, validação, construção e disponibilização das aplicações por meio de pipelines de CI/CD.

#### 4.8.7. Processos da equipe

Registra padrões e procedimentos adotados durante o desenvolvimento, como fluxo de trabalho e organização das atividades.

#### 4.8.8. Rastreabilidade de Requisitos

Relaciona requisitos, histórias, alterações e entregas, permitindo acompanhar a evolução do projeto.

#### 4.8.9. Documentação e Onboarding

Reúne informações necessárias para que novos integrantes compreendam o projeto e configurem o ambiente de desenvolvimento.

## 5. Fluxo de criação e atualização

A documentação deve acompanhar a evolução do projeto. Sempre que uma alteração modificar o funcionamento, a arquitetura, os procedimentos ou qualquer informação relevante, a documentação correspondente deve ser revisada.

- Identificação da necessidade de criar ou atualizar uma documentação.
- Localização da página ou documento correspondente.
- Registro das informações de maneira objetiva, clara e estruturada.
- Revisão do conteúdo para verificar consistência e ausência de informações obsoletas.
- Publicação da alteração no local definido pela equipe.
- Verificação dos links e referências relacionados.
- Revisão periódica para garantir que o conteúdo permaneça compatível com o estado atual do projeto.

## 6. Padrões de documentação

- Utilizar títulos e subtítulos para organizar o conteúdo.
- Priorizar linguagem objetiva, técnica e de fácil compreensão.
- Utilizar listas para procedimentos e responsabilidades.
- Utilizar tabelas quando houver necessidade de organizar informações comparativas.
- Adicionar exemplos de comandos quando forem necessários para reprodução de procedimentos.
- Utilizar diagramas para representar arquiteturas, fluxos ou relações complexas.
- Manter links entre páginas relacionadas.
- Evitar duplicação de conteúdo sempre que uma referência para outra página for suficiente.
- Atualizar a documentação quando houver mudanças relevantes no sistema.

## 7. Controle e versionamento

Quando uma alteração de código, configuração ou processo gerar impacto sobre a documentação, a atualização deve ser realizada de forma correspondente, evitando divergências entre o sistema implementado e o conteúdo documentado. O versionamento do código da API é feito em Git com controle no GitHub, seguindo um padrão de commit estruturado no formato `"tipo(escopo): resumo"`, em que o tipo indica a natureza da mudança (feat, fix, docs, chore, entre outros) e o escopo vincula o commit a um item rastreável, como uma User Story do backlog ou uma issue técnica do GitHub.

Exemplos aplicados no projeto incluem:

- `feat(US06-01): Criação da tela de cadastro e gerenciamento de alertas`
- `fix(#39): "Corrigir operador do trigger de avaliação de alertas"`

Esse vínculo entre commit e requisito é o que sustenta a rastreabilidade descrita na seção de Rastreabilidade de Requisitos, e reforça que sempre que uma alteração de código impactar a arquitetura, o modelo de dados ou um processo já documentado, a atualização correspondente deve ser feita preferencialmente no mesmo Pull Request da mudança.

## 8. Matriz de Documentos

| Documento | Local | Responsável | Quando Atualizar |
|---|---|---|---|
| Visão Geral do Sistema | Repositório GitHub | PO/DevOps | Quando houver alterações relevantes no sistema, funcionalidades ou objetivo do projeto |
| Arquitetura | GitHub Wiki/Repositório GitHub | DevOps | Quando houver alteração na arquitetura, serviços, integrações ou tecnologias utilizadas |
| Banco de Dados | Google Docs | DevOps | Quando houver alterações nas entidades, relacionamentos, estrutura ou modelo de persistência |
| Testes | GitHub Wiki | DevOps/QA | Quando houver alteração na estratégia, ferramentas, casos ou procedimentos de teste |
| Documentação de desenvolvimento da equipe | Google Docs/Repositório GitHub | DevOps | Quando houver mudanças em padrões, metodologias, ferramentas, branches, commits, PRs ou fluxos |
| Documentação de Requisitos | Google Docs | PO | Quando houver criação, alteração ou remoção de requisitos, épicos, User Stories ou regras de negócio |
| Documentação da API | Google Docs/Repositório GitHub | DevOps | Quando houver criação ou alteração de endpoints, métodos HTTP, parâmetros, requisições, respostas ou autenticação |
| Documentação do Usuário Final | Repositório GitHub | DevOps | Quando houver alteração nas funcionalidades ou procedimentos utilizados pelo usuário |
| CI/CD | GitHub Wiki | DevOps | Quando houver alteração nos pipelines, processos de integração, build, validação ou deploy |
| Rastreabilidade de Requisitos | GitHub Wiki/Repositório GitHub | PO/DevOps | Quando houver alteração em requisitos, User Stories, implementações ou entregas |

## 9. Critérios para manutenção

- A documentação deve refletir o estado atual do projeto.
- Páginas relacionadas devem possuir referências ou links quando necessário.
- Procedimentos devem ser descritos de forma que possam ser reproduzidos.
- Alterações significativas devem ser acompanhadas de atualização documental.
- A estrutura da Wiki deve permanecer organizada e navegável.

## 10. Atuação durante as sprints

A gestão de documentos acompanha o desenvolvimento da sprint, observando caso haja a necessidade de alterações na documentação do projeto. Seu papel envolve a identificação do que precisa ser documentado, onde vai ser documentado e, revisar o conteúdo existente. Esse acompanhamento se integra às cerimônias do time: no Planning, verifica se novas funcionalidades exigem documentação adicional; nas Dailies, identifica menções a mudanças que impactem documentos existentes; na Review/Demo, valida se o que foi entregue está refletido na documentação; e na Retrospectiva, revisa se alguma lacuna de documentação foi apontada pela equipe.

Essa etapa ajuda para que a documentação evolua ao lado do projeto, evitando inconsistências e que seja elaborada apenas ao final do produto.

## 11. Resultados esperados

- Centralização das principais informações técnicas e operacionais do projeto.
- Maior facilidade para localizar informações.
- Redução da dependência de conhecimento individual.
- Facilidade de onboarding de atuais e novos integrantes.
- Maior rastreabilidade das decisões e alterações.
- Documentação alinhada à evolução do sistema.
- Padronização dos procedimentos e informações compartilhadas pela equipe.

## 12. Considerações finais

A gestão de documentos se consolidou como parte essencial do processo de DevOps da API, ao transformar o conhecimento gerado pela equipe Kernel Panic durante as sprints em uma base organizada, acessível e reutilizável. A definição de papéis, estrutura documental, fluxos de criação e atualização, e a Matriz de Documentos apresentada neste trabalho asseguram que a documentação técnica e operacional acompanhe a evolução do sistema de forma consistente.

Dessa forma, a organização documental proposta busca não apenas reduzir riscos e otimizar o onboarding de integrantes, mas também garantir a rastreabilidade de decisões estratégicas e estruturais ao longo de todo o ciclo de vida do projeto — consolidando a documentação como um ativo tão importante quanto o próprio código para a qualidade e continuidade do software.

## 13. Referências

- DAMASCENO, Rafael Magnani. *A Importância da Documentação em Projetos DevOps*. Disponível em: <https://pt.linkedin.com/pulse/import%C3%A2ncia-da-documenta%C3%A7%C3%A3o-em-projetos-devops-magnani-damasceno-45k8c>. Acesso em: 23 set. 2026.
- *Docs-as-code: manage documentation with a developer workflow*. Disponível em: <https://www.doctave.com/docs-as-code?utm_source=chatgpt.com>. Acesso em: 23 set. 2026.
- BIGELOW, Stephen J. *Disperse documentation in DevOps processes, top to bottom*. Disponível em: <https://www.techtarget.com/it-infrastructure/tip/Disperse-documentation-in-DevOps-processes-top-to-bottom?utm_source=chatgpt.com>. Acesso em: 23 set. 2026.
- Repositório: Kernel Panic — KP-4DSM-API.
- Wiki: <https://github.com/Kernel-Panic-FatecSjc/KP-4DSM-API/wiki>
