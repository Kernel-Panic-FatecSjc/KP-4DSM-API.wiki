# Política de Banco de Dados — DATA PANIC

> Cópia da página **Banco de dados** da wiki, que é a versão de referência. Ao mudar uma, mude a outra no mesmo dia.

![Diagrama do modelo de dados do projeto](https://github.com/Kernel-Panic-FatecSjc/KP-4DSM-API/blob/main/docs/images/Modelo-de-dados.jpg)

## Objetivo

A estrutura do banco de dados evolui junto com a aplicação. Para garantir que essa evolução ocorra de forma segura, rastreável e compatível com os bancos de Desenvolvimento, Testes, Pré-release e Produção (seção 5.1), adotamos a abordagem de **Banco de Dados como Código (Database as Code)**, gerenciado por meio do Prisma e sujeito às mesmas regras de qualidade, Definition of Ready (DoR), Definition of Done (DoD) e Code Review aplicadas às demais tarefas técnicas.

O `schema.prisma` e as migrations versionadas no repositório são as principais fontes de referência para a estrutura e o histórico de alterações do banco. Objetos específicos do PostgreSQL, como triggers e funções, também devem ser mantidos sob versionamento e revisão.

Este documento estabelece as regras de negócio, os padrões técnicos, os controles de segurança e os procedimentos necessários para garantir a integridade, a disponibilidade e a rastreabilidade dos dados.

## 1. Banco de Dados e Ferramental

### 1.1. Tecnologia adotada

* **Banco de dados:** PostgreSQL com a extensão PostGIS. O PostgreSQL foi escolhido por ser um sistema de gerenciamento de banco de dados relacional de código aberto e gratuito, sem custos de licenciamento, oferecendo confiabilidade, segurança, integridade dos dados e suporte a consultas complexas. Sua ampla adoção e documentação facilitam o desenvolvimento, a manutenção e a evolução do sistema.
* **Extensão geográfica:** PostGIS, utilizada para armazenar, manipular e consultar dados geográficos, como coordenadas e posições geoespaciais. A extensão oferece recursos específicos para operações espaciais, permitindo maior precisão e eficiência no processamento das leituras geográficas do sistema.
* **ORM e migrations:** Prisma, utilizado para definir o schema, padronizar o acesso aos dados e gerenciar as migrations. Essa abordagem facilita o versionamento das alterações estruturais e mantém a evolução do banco organizada e rastreável.
* **SQL personalizado:** utilizado quando necessário para implementar recursos específicos do PostgreSQL e do PostGIS que não são representados integralmente pelo Prisma, incluindo triggers, funções, índices espaciais e consultas especializadas.
* **Ambiente local:** banco disponibilizado via Docker Compose, garantindo uma configuração padronizada e reproduzível entre os ambientes de desenvolvimento.
* **Versionamento:** schema, migrations, scripts auxiliares e demais objetos SQL devem ser versionados no repositório do projeto, permitindo rastrear alterações, revisar modificações e reconstruir a estrutura do banco de forma consistente.

### 1.2. Padronização dos ambientes

As versões do PostgreSQL, PostGIS, Prisma e das dependências relevantes devem ser fixadas e documentadas para reduzir incompatibilidades entre os bancos de Desenvolvimento, Testes, Pré-release e Produção (5.1).

O versionamento do banco possui duas partes distintas, que devem ser controladas no repositório:

1. **Versão do mecanismo e ferramentas:** fixar a imagem PostgreSQL/PostGIS usada em desenvolvimento e CI (tag explícita, nunca `latest`), registrar a versão do Prisma nas dependências e manter os arquivos de lock. Uma atualização de PostgreSQL, PostGIS ou Prisma exige uma tarefa técnica, avaliação de compatibilidade, teste de migrations e revisão antes de ser adotada nos ambientes compartilhados.
2. **Versão do schema:** o `prisma/schema.prisma` representa o estado desejado atual; cada mudança estrutural é uma nova migration em `prisma/migrations/`, com nome descritivo e timestamp gerado pelo Prisma. Migrations aplicadas em ambiente compartilhado são imutáveis. Correções e mudanças posteriores entram em novas migrations, preservando o histórico necessário para recriar o banco desde o estado inicial.

O número da versão do mecanismo não substitui o histórico de migrations: devem ser registrados e verificáveis tanto a versão do PostgreSQL/PostGIS em execução quanto as migrations aplicadas em cada ambiente. Não se deve atualizar a imagem de banco de um ambiente sem primeiro validar a compatibilidade da aplicação, das extensões e do conjunto completo de migrations.

A pipeline de CI deve utilizar uma configuração compatível com a versão do banco prevista para o ambiente de destino, executando os testes necessários para verificar a integridade do schema, das migrations e das funcionalidades dependentes de recursos geográficos.

Atualizações dessas dependências devem ser tratadas como mudanças técnicas, com testes e revisão antes da implantação.

**Versões adotadas:** desenvolvimento e testes usam a imagem `postgis/postgis:16-3.4` (PostgreSQL 16, PostGIS 3.4), com tag fixa, e a versão do Prisma é travada no `package-lock.json`. Na pré-release e na produção, o banco roda no servidor dedicado (1.6), sem Docker; a versão instalada de PostgreSQL e PostGIS é registrada por ambiente, e o deploy imprime as versões de PostgreSQL, PostGIS e Prisma antes do `migrate deploy`.

### 1.3. Manutenção e integridade do banco

As regras de manutenção estão nas seções específicas: migrations (3), segurança e permissões (5), backup e restauração (6), monitoramento e desempenho (7). Duas regras valem para todo o modelo:

* **Integridade dos dados:** restrições, chaves estrangeiras e validações são usadas para evitar inconsistências e preservar os relacionamentos entre as entidades (ver também 2.3).
* **Índices:** índices convencionais e espaciais (PostGIS) são definidos conforme os padrões de consulta; sua criação segue a janela da 3.8 e a medição da 7.1.

### 1.4. Papéis e Limites de Atuação

A integridade do banco de dados depende do controle estrito de quem possui autorização para alterar sua estrutura:

* **Durante o Desenvolvimento e Manutenção Evolutiva:** Apenas os desenvolvedores autorizados da equipe **Kernel Panic** têm permissão para criar, alterar ou excluir estruturas do banco de dados (tabelas, colunas, triggers, índices). Toda mudança obrigatoriamente passa pela esteira de CI/CD.
* **Acesso dos desenvolvedores aos ambientes compartilhados:** desenvolvedores não recebem credenciais dos bancos de pré-release e produção nem acesso aos dumps e backups (seções 5.1 e 6.1). Migrations, dumps e restaurações nesses ambientes são executados pela pipeline, com identidades próprias.
* **Pós-Entrega (Equipe de Infraestrutura/Cliente):** A equipe de infraestrutura ou do cliente **não deve** realizar alterações estruturais, rodar SQLs manuais (DDL) ou aplicar migrations por conta própria. O acesso concedido a eles é estritamente operacional: receber e tratar os alertas de monitoramento (7.3), acompanhar as rotinas automáticas de backup (6.1), executar o procedimento de restauração em incidente (6.4) e reiniciar serviços. O versionamento e a evolução do banco pós-entrega continuam seguindo o fluxo de código da Kernel Panic.

### 1.5. Arquitetura e Desacoplamento do Banco de Dados

O banco de dados é um detalhe de infraestrutura e não deve ditar a implementação das regras de negócio. O projeto não "promete" um banco PostgreSQL para as regras de negócio centrais.

* **Repository Pattern (Portas e Adaptadores): meta com migração gradual.** A regra de negócio deve depender de uma interface (ex.: `IAlertasRepository`), e a implementação com Prisma fica na camada de infraestrutura. Isso permite testar a regra sem banco real e trocar a tecnologia depois.
* **Regra de transição:** código novo não aumenta o acoplamento ao `PrismaService` sem justificativa no PR, e a migração dos services existentes para repositórios é feita por tarefa, um módulo por vez.

### 1.6. Infraestrutura do banco: servidor externo dedicado

Na pré-release e na produção, o banco roda em uma **máquina própria e externa, online e independente do estado das VPS** da aplicação.

* **Independência:** reiniciar, recriar, trocar ou perder uma VPS não derruba nem apaga o banco. O deploy da aplicação reinicia os serviços da aplicação, nunca o PostgreSQL.
* **Um servidor por ambiente:** pré-release e produção têm instâncias separadas, com credenciais próprias (5.1). Teste de carga e teste de restauração nunca rodam no servidor de produção (7.1).
* **Rede:** a porta do PostgreSQL não fica exposta à internet. O firewall aceita conexões só das VPS do próprio ambiente que usam o banco (backend e serviços), e a `DATABASE_URL` exige TLS (`sslmode=require`). A pipeline chega ao banco pela VPS do backend, na mesma sessão SSH em que o `deploy-vm.sh` já roda o `migrate deploy`.
* **Backups fora do servidor:** dumps e backups vão para um **armazenamento externo de backups** (6.1), fora do servidor do banco e das VPS.
* **Ponto único de falha:** sem banco, a aplicação não roda: a API responde 503 no `/saude`, a ingestão para de gravar e os alarmes deixam de ser gerados (2.2). Por isso o monitoramento com notificação (7.3) é obrigatório nesses ambientes.
* **Latência:** como banco e aplicação ficam em máquinas diferentes, a latência entre a VPS e o banco deve ser registrada nos testes de carga (7.1).

## 2. Modelo de Dados e Regras de Negócio

O schema define a estrutura dos dados, mas as regras de negócio e o significado das entidades devem permanecer documentados.

### 2.1. Vocabulário do domínio

O time deve preservar a distinção entre os seguintes conceitos:

* **LeituraBruta:** informação original enviada pelo dispositivo, preservada para rastreabilidade.
* **Medida:** dado processado e reconhecido pelo sistema como válido.
* **Alerta:** regra ou configuração que determina uma condição a ser monitorada.
* **Alarme:** ocorrência gerada quando uma condição configurada é identificada.

Alterações nessas entidades devem considerar os impactos sobre a ingestão, o processamento, a auditoria e os consumidores dos dados.

### 2.2. Regras de negócio executadas no banco

A avaliação de alertas ocorre por meio da trigger PostgreSQL `trg_avaliar_alertas_lote`, e não exclusivamente na camada NestJS.

Consequentemente:

* Mudanças nessa regra exigem revisão do SQL envolvido.
* Os testes de integração devem validar o comportamento da trigger.
* A revisão deve considerar a consistência dos dados, os efeitos colaterais e o desempenho.
* Alterações na estrutura das tabelas relacionadas devem preservar a compatibilidade com a trigger.
* A ausência, falha ou comportamento incorreto da trigger deve ser detectado pelos testes automatizados pertinentes.

Objetos SQL críticos devem ter sua criação, alteração e remoção registradas em migrations versionadas.

### 2.3. Normalização e Formatação de Dados

O fato de utilizarmos o Prisma não isenta o modelo de seguir as regras formais de design de banco de dados relacional.

* **Regra Formativa (3FN - Terceira Forma Normal):** O modelo deve ser construído, no mínimo, visando a 3ª Forma Normal. Todo atributo não-chave deve depender única e exclusivamente da chave primária da tabela.
* **O Porquê:** Essa normalização é exigida para eliminar a redundância de dados (ex: repetir o nome do órgão ou estação em cada leitura) e prevenir anomalias de inserção, atualização e exclusão, garantindo a integridade referencial que a aplicação de alta carga exige. Redundâncias intencionais para fins de histórico (snapshots) devem ser estritamente documentadas.

### 2.4. Carga Inicial de Dados (Database Seeding)

O modelo de dados vazio (apenas as tabelas) não é suficiente para validar a aplicação ou disponibilizá-la para a equipe de infraestrutura. A aplicação exige uma massa de dados mínima para iniciar, realizar testes operacionais e homologar fluxos.

* **Seed de Bootstrap:** A aplicação deve possuir um script automatizado (`db:seed`) que injete a carga mínima obrigatória para o sistema funcionar (usuários administradores, configurações padrão, domínios e parâmetros essenciais).
* **Seed de Testes (Mock):** Deve existir uma carga de dados robusta gerada automaticamente para popular ambientes de desenvolvimento, validação das telas e, principalmente, para viabilizar os testes de carga e testes funcionais automatizados (E2E) no CI/CD.

## 3. Processo de Mudança de Schema

Toda alteração estrutural deve ser registrada como uma Tarefa Técnica, vinculada a uma User Story e ao respectivo requisito no Jira.

O processo segue as etapas abaixo.

### 3.1. Branch e rastreabilidade

1. Criar uma branch a partir da `main`, seguindo a nomenclatura `tipo/SCRUM-{ID}-descricao-curta` (ver [estratégia de branches](estrategiabranch.md)).
2. Vincular a branch e o Pull Request ao requisito e à tarefa técnica no Jira.
3. Descrever no PR o objetivo da mudança, os impactos esperados e os riscos identificados (bloco "Banco de dados" do template de PR).

### 3.2. Alteração do schema e geração da migration

O desenvolvedor deve:

1. Alterar o `schema.prisma` conforme a necessidade da tarefa.
2. Gerar a migration utilizando o ambiente local de desenvolvimento:
`npx prisma migrate dev --name <descricao>`
3. Inspecionar o SQL produzido pelo Prisma.
4. Executar e validar a migration no ambiente local.
5. Incluir os testes e scripts SQL necessários.

Cada mudança de schema deve criar uma migration nova e autocontida. Não se deve renomear, apagar, reordenar ou editar uma migration já compartilhada; o CI deve detectar alterações em migrations existentes. Em revisão, deve ser possível identificar a partir do diff qual migration será aplicada e qual estado do schema ela produz. Para reconstruir um banco vazio, usar `npx prisma migrate deploy`; para conferir se o schema declarado e o histórico versionado divergem, executar a validação de diff configurada no CI.

Quando recursos específicos do PostgreSQL não puderem ser representados diretamente pelo Prisma, será permitido complementar ou ajustar o SQL da migration.

Toda alteração manual deve ser intencional, documentada, testada e revisada. Não é permitido modificar silenciosamente migrations já aplicadas em ambientes compartilhados. Nesses casos, a correção deve ser realizada por meio de uma nova migration.

Após o merge e a aplicação em ambientes compartilhados, as migrations tornam-se imutáveis.

### 3.3. Pipeline de CI

A abertura ou atualização do Pull Request deve acionar a pipeline de Integração Contínua.

A pipeline deve cumprir os itens obrigatórios da tabela abaixo e bloquear o merge caso uma verificação obrigatória falhe.

A validação de uma migration não se limita à execução bem-sucedida do SQL: os testes também devem confirmar o comportamento esperado da aplicação e a integridade dos dados.

**Itens obrigatórios da CI** (jobs `migrations` e `testes`, ver [Integração contínua](https://github.com/Kernel-Panic-FatecSjc/KP-4DSM-API/wiki/Integracao-continua)):

| Item | Verificação exigida |
|---|---|
| 1. Validar schema | `prisma validate` |
| 2. Banco efêmero compatível | service `postgis/postgis:16-3.4`, a mesma imagem do compose |
| 3. Migrations desde o início | `prisma migrate deploy` em banco vazio |
| 4. Objetos SQL personalizados | o `migrate deploy` executa o SQL; os testes funcionais exercitam as triggers |
| 5. Testes de integração | `npm run test:functional` contra o banco real (em série) |
| 6. Trigger `trg_avaliar_alertas_lote` | specs que gravam medidas e conferem os alarmes (`fluxo-telemetria`, `alarmes`, `relatorio-incidentes`) e uma spec dedicada às regras da trigger |
| 7. Operações geoespaciais | testes das consultas espaciais, como o filtro por raio com PostGIS em `relatorio-incidentes.spec.ts` |
| 8. Divergência de schema | `prisma migrate diff --exit-code` |
| 9. Resultados no Code Review | checks no PR; o `CI ok` lista o job que falhou e o tempo de cada um |
| Imutabilidade de migration mergeada | `git diff --diff-filter=MDR` em `prisma/migrations` (só PR) |
| Seed | `npm run db:seed` |
| Restauração (6.2) | teste noturno com dados de seed e teste com o dump de release |
| Registro de mudança com 2 assinaturas (7.2) | `Double check de banco` exige o link do registro no PR; documento e assinaturas manuais, conferidos no review |

O bloqueio do merge exige que os checks `CI ok` e `Double check de banco` estejam marcados como obrigatórios na ruleset da `main` ([estratégia de branches](estrategiabranch.md)).

### 3.4. Code Review

O revisor deve verificar:

* A correção funcional e estrutural da mudança.
* O SQL gerado e eventuais complementos manuais.
* A possibilidade de locks prolongados e indisponibilidade.
* O impacto sobre índices, constraints e integridade referencial.
* Os riscos de perda ou transformação incorreta de dados.
* O impacto em tabelas grandes e em operações com alto volume.
* A compatibilidade com a aplicação em execução.
* A presença e o comportamento dos objetos SQL necessários.
* A adequação dos testes e dos procedimentos de recuperação.

Mudanças potencialmente destrutivas ou de alto impacto devem ter seus riscos explicitamente registrados no PR e receber aprovação técnica antes de serem implantadas.

PR que altera `prisma/migrations/**` precisa, além da aprovação do PR no GitHub, das **2 assinaturas** no registro de mudança do Confluence, de desenvolvedores que não são o autor (7.2). O revisor do PR pode ser um dos dois.

### 3.5. Pré-release (homologação) e preview de staging

**Preview de staging:** o revisor coloca o label `staging` no PR, e o código integrado com a `main` vai para a branch `staging` (`publicar-staging.yaml`), sem deploy e sem banco próprio. O preview não bloqueia o merge.

**Pré-release:** clone da produção, com banco e credenciais independentes (5.1), que só recebe um commit aprovado na suíte noturna. É o ensaio das migrations: `prisma migrate deploy` roda primeiro na pré-release e só depois na produção, com o mesmo pacote.

A validação na pré-release deve incluir:

* Dump do estado do banco antes das migrations, enviado ao armazenamento de backups (6.1).
* Aplicação das migrations.
* Teste de restauração e de carga sobre esse dump, em banco isolado (6.2 e 7.1).
* Testes integrados da funcionalidade.
* Verificação das regras de negócio afetadas.
* Validação das operações SQL críticas.
* Avaliação de erros e regressões.

A suíte noturna complementa essa validação toda noite: migrations do zero, seed e ponta a ponta com banco real.

### 3.6. Merge e release

Após o cumprimento da Definition of Done e o aceite exigido:

1. A branch é mergeada na `main`.
2. A branch de trabalho é removida conforme o fluxo do repositório.
3. A migration é mantida no histórico versionado.
4. A release parte de um candidato: um SHA da `main` que passou na suíte noturna e recebeu a tag `candidato/AAAA-MM-DD` (`verificar-candidato.yaml`). Ela só vai para a produção depois de o candidato passar na pré-release (`release.yaml` exige o status `pre-release` no commit) e de alguém aprovar no Environment `producao`. A release leva **tag de versão e changelog** ([estratégia de branches](estrategiabranch.md)).
5. O pipeline de Produção gera o dump do banco de produção e o envia ao armazenamento de backups (6.1). Sem dump concluído, o deploy para antes das migrations.
6. O pipeline de Produção executa as migrations pendentes utilizando:
`npx prisma migrate deploy`

A execução deve ocorrer de forma controlada, com proteção contra execuções concorrentes de migrations no mesmo ambiente. O `deploy-vm.yaml` garante isso com `concurrency: deploy-<ambiente>`, sem cancelar o deploy em andamento.

Esse mesmo `migrate deploy` roda antes na pré-release (ensaio), com o mesmo pacote.

**Hotfix:** a [estratégia de branches](estrategiabranch.md) exige PR, CI e review também no hotfix. O atalho de urgência (`hotfix.yaml`) pula **só** a pré-release. O CI completo, o registro no Confluence e a aprovação no Environment `producao` continuam obrigatórios. O PR de volta para a `main` é aberto depois do deploy. Por isso, num hotfix que altera migrations:

* não há ensaio nem teste sobre o dump de release (6.2), e o dump de produção (6.1) é a única rede de segurança;
* as 2 assinaturas do registro (7.2) precisam estar completas **antes** de rodar o workflow, porque o check do PR só roda depois que a produção já mudou. O `hotfix.yaml` exige o link e só emite um aviso quando há migration: quem dispara o workflow confere as 2 assinaturas no registro antes.

**O rollback do código não desfaz o banco:** por isso mudanças incompatíveis seguem expand/contract (seção 4), para que a versão anterior da aplicação continue funcionando com o schema novo.

As credenciais utilizadas para a implantação devem ter apenas as permissões necessárias para a operação.

### 3.7. Validação pós-deploy

Após a implantação em Produção, devem ser verificados:

* [ ] O estado da aplicação e dos serviços dependentes.
* [ ] Os Health Checks: `GET /saude` confere a conexão com o banco e responde 503, indicando o componente com falha, quando ele não responde. O deploy já roda esse smoke.
* [ ] Os logs de erro da aplicação e do banco.
* [ ] O comportamento das funcionalidades afetadas.
* [ ] A integridade dos dados envolvidos.
* [ ] Métricas de latência, erros e consumo de recursos, quando disponíveis.
* [ ] O registro de mudança no Confluence recebeu o que de fato rodou no ambiente (7.2).
* [ ] As verificações e alertas da 7.3 estão ativos e verdes.

Se houver falha, o time deve seguir o procedimento de recuperação definido para a mudança (6.4), sem presumir que o rollback da aplicação desfará as alterações já aplicadas ao banco. O rollback automático do `deploy-vm.sh` volta só o código.

### 3.8. Janelas de Modificação de Banco na Sprint (Cronograma)

Alterações no banco de dados apresentam alto risco de quebra de integração. Portanto, as mudanças estruturais devem respeitar o ciclo da Sprint, que tem 3 semanas (15 dias úteis):

* **Início da Sprint: Big Migration (semana 1, dias úteis 1 a 5):** As mudanças estruturais da sprint, definidas na Sprint Planning, são acumuladas numa única migration, a Big Migration da sprint. A modelagem de novas tabelas, alteração profunda de relacionamentos, remoção de colunas e criação de índices (como o GiST do PostGIS) devem ser definidas e executadas exclusivamente nesta semana. Após essa fase, o core estrutural do banco é congelado para a Sprint atual.
* **Meio da Sprint: Pequenas Migrations (semana 2, dias úteis 6 a 10):** Apenas pequenas alterações corretivas ou não-destrutivas (ex: adição de um campo não obrigatório, ajustes em views/triggers específicas isoladas).
* **Fim da Sprint: Code Freeze de DB (semana 3, dias úteis 11 a 15):** É **terminantemente proibido** realizar ou aprovar PRs com alterações no `schema.prisma` ou migrations estruturais. Esse período é exclusivo para estabilização, testes E2E e validação de carga.

**Exceções explícitas** (a janela é um acordo do time: a CI não trava PR por data):

* **Hotfix de produção:** segue o fluxo de hotfix, com o registro de aprovação no Confluence (7.2).
* **Fase Contract planejada:** a remoção de um expand/contract já combinada na Sprint Planning.

Fora disso, PR de schema no fim da Sprint precisa da justificativa no PR e da assinatura de 2 desenvolvedores, a mesma regra de mudança crítica (7.2).

## 4. Evolução Segura do Schema: Expand/Contract

Mudanças incompatíveis devem ser realizadas de forma progressiva, evitando alterações destrutivas em uma única implantação.

O padrão Expand/Contract é dividido em três fases.

### 4.1. Expand

O novo formato é criado ao lado do antigo.

A aplicação deve ser adaptada para suportar a transição sem interromper o funcionamento das versões em execução.

Quando necessário, a aplicação poderá escrever nos formatos antigo e novo durante o período de transição.

Antes de prosseguir, deve ser verificado que a nova estrutura é compatível com os consumidores existentes.

### 4.2. Migrate

Os dados são migrados para o novo formato, por meio de scripts ou migrations apropriadas.

A aplicação passa a ler o novo formato somente após a validação da migração e da compatibilidade necessária.

A tarefa deve incluir verificações de consistência, contagem de registros ou outras evidências adequadas ao tipo de dado.

Em operações de grande volume, deve ser avaliado o uso de processamento em lotes para reduzir locks, transações longas e impacto sobre a aplicação.

### 4.3. Contract

A estrutura antiga é removida somente após comprovação de que deixou de ser utilizada.

Antes da remoção, devem ser verificados:

* A compatibilidade de todas as versões da aplicação em execução.
* A ausência de dependências em jobs, relatórios, integrações e consumidores externos.
* A conclusão e a validação da migração de dados.
* A disponibilidade de um procedimento de recuperação adequado ao risco.

A fase Contract deve possuir uma tarefa técnica própria no Sprint Backlog, identificada como dívida técnica ou manutenção planejada.

A remoção deve ocorrer em uma release posterior à implantação da fase Expand. O intervalo mínimo deve considerar o ciclo de release, os consumidores ativos e as evidências de que o formato antigo não é mais utilizado. A passagem de uma única release, isoladamente, não constitui evidência suficiente.

## 5. Segurança, Ambientes e Dados Sensíveis

### 5.1. Isolamento dos ambientes

O projeto tem quatro bancos, com dados, credenciais e configurações independentes. **O banco do Docker de desenvolvimento não é o de produção**, e nenhum banco aponta para outro:

| Banco | Para quê | Onde roda | Dados | Quem acessa |
|---|---|---|---|---|
| **Desenvolvimento** | implementar e testar localmente; **um por desenvolvedor** | Docker Compose da máquina do dev (`kernelpanic-backend/docker-compose.yml`) | seed (2.4) | o próprio desenvolvedor |
| **Testes** | instâncias criadas e descartadas pela pipeline: CI, suíte noturna, carga e restauração (6.2 e 7.1) | runner da pipeline, imagem `postgis/postgis:16-3.4` | seed, dados sintéticos e dump de release anonimizado (5.2) | pipeline; o desenvolvedor vê só os resultados |
| **Pré-release** | simular a produção do cliente: mesmas versões, configuração e processo de deploy; ensaio das migrations (3.5) | servidor dedicado próprio (1.6) | dados de homologação | aplicação, pipeline, administração |
| **Produção** | banco do cliente, para onde aponta o deploy da pipeline | servidor dedicado próprio (1.6) | dados reais | aplicação, pipeline, administração e infraestrutura do cliente (1.4) |

O preview de staging (3.5) não tem banco próprio.

**Banco de desenvolvimento igual entre os desenvolvedores.** Cada dev tem o seu banco, mas todos devem ter a mesma estrutura:

* **Versão:** a mesma imagem do compose (`postgis/postgis:16-3.4`), sem troca local de versão (1.2).
* **Schema:** só pelas migrations do repositório. Ao atualizar a branch, o dev roda `npx prisma migrate dev`. Nenhuma alteração manual de estrutura que não vire migration (3.2).
* **Carga:** a mesma, com `npm run db:seed`.
* **Divergência:** se o banco local divergir (migration local abandonada, alteração manual), o dev recria com `npx prisma migrate reset` seguido de `npm run db:seed`.
* **Testes funcionais locais:** usam um banco separado no mesmo container, com sufixo `_test` (`DATABASE_URL_TESTE` no `.env.example`).
* **Credenciais:** as do compose e do `.env.example` valem só para desenvolvimento. A `DATABASE_URL` local nunca aponta para pré-release ou produção.

As credenciais devem ser armazenadas em mecanismos apropriados de gestão de segredos (Environments do GitHub e `.env` do servidor, fora do pacote), nunca em arquivos versionados ou diretamente no código.

O princípio do menor privilégio deve ser aplicado a todos os acessos. Na pré-release e na produção, devem existir identidades distintas para:

* **Aplicação:** leitura e escrita de dados (DML), sem DDL.
* **Migrations:** DDL, usada só pela pipeline no `migrate deploy`.
* **Backup:** leitura no banco para o `pg_dump` e, no armazenamento de backups, só gravação na área do ambiente.
* **Restauração:** só leitura no armazenamento de backups, usada pela pipeline (6.2) e pelo procedimento de incidente (6.4).
* **Administração e manutenção:** restrita a quem opera a infraestrutura.

Desenvolvedores não recebem nenhuma dessas credenciais (1.4). O acesso administrativo e o acesso aos dumps devem ser restritos e auditáveis (com registro de acesso no armazenamento de backups).

### 5.2. Proteção de dados pessoais e sensíveis

Dados reais de Produção não devem ser copiados diretamente para ambientes locais ou de desenvolvimento.

Quando for necessário reproduzir um problema, os dados devem ser anonimizados ou mascarados antes de sua disponibilização.

O processo de anonimização deve impedir a exposição indevida de informações pessoais, incluindo identificadores indiretos que possam permitir a reidentificação.

O compartilhamento de dados deve respeitar as políticas internas de segurança e os requisitos legais aplicáveis, incluindo a LGPD.

Os dumps de release (6.1) contêm dados reais e por isso: ficam só no armazenamento de backups, com acesso restrito à pipeline; são restaurados apenas no banco isolado de carga; passam por um script de anonimização versionado no repositório antes dos testes, sempre que tiverem dados pessoais (por exemplo, usuários e operadores); e geram para a equipe apenas relatórios com tempos, contagens e métricas, nunca registros.

### 5.3. Controle de acesso e auditoria

As permissões de acesso devem ser revisadas periodicamente e revogadas quando deixarem de ser necessárias.

As operações críticas, alterações estruturais e atividades administrativas devem possuir rastreabilidade compatível com o risco.

As credenciais e os logs não devem expor senhas, tokens ou outros segredos.

## 6. Backups, Restauração e Recuperação

A continuidade do serviço depende da existência de backups confiáveis e de procedimentos de recuperação testados.

### 6.1. Política de backup

O ambiente de Produção deve possuir backups automatizados e monitorados.

A estratégia deve definir:

* Frequência de execução.
* Período de retenção.
* Proteção e criptografia dos arquivos.
* Local de armazenamento separado do ambiente principal.
* Monitoramento das falhas de backup.
* Procedimento de restauração.
* Requisitos de recuperação pontual, quando aplicáveis.

A frequência, a retenção e o mecanismo de backup devem ser definidos considerando o volume de dados e as necessidades do negócio.

**Dump de release (obrigatório).** Em todo deploy na pré-release e na produção, a pipeline gera um `pg_dump` em formato custom (`-Fc`) do estado do banco **imediatamente antes** do `prisma migrate deploy`:

* É executado a partir da VPS do ambiente, na mesma sessão do deploy (1.6), com a identidade de backup (5.1).
* Nome: `<ambiente>/<AAAA-MM-DD>-<sha>-pre-migrate.dump`, com o SHA-256 gravado ao lado.
* Vai para o armazenamento de backups e é apagado da VPS depois do envio.
* Sem dump concluído e enviado, o deploy para antes das migrations e notifica (7.3).
* É o ponto de recuperação padrão quando uma migration falha (6.4) e a carga usada nos testes de restauração e de carga da release (6.2 e 7.1).
* Desenvolvedores não têm acesso ao arquivo (1.4 e 5.2).

**Backup periódico de produção.** Além do dump de release, a produção tem backup automático periódico, com frequência e retenção definidas pelo RPO (6.3).

**Armazenamento de backups.**

* Armazenamento externo, fora do servidor do banco e das VPS, sem acesso público, com criptografia e versionamento dos arquivos.
* Áreas separadas por ambiente (`pre-release/`, `producao/`).
* Retenção aplicada por regra automática, nunca por exclusão manual.
* Acesso só pelas identidades de backup (grava) e restauração (lê) (5.1). Ninguém da equipe de desenvolvimento lê, grava ou apaga arquivos.

**Monitoramento.** Falha no dump de release interrompe o deploy e notifica. A idade do último backup periódico é verificada regularmente; backup atrasado é alerta (7.3).

### 6.2. Testes de restauração

Um backup só será considerado confiável quando houver evidência de que pode ser restaurado.

Os testes devem ocorrer periodicamente em um ambiente isolado e verificar:

* A conclusão da restauração.
* A integridade dos dados.
* A presença da extensão PostGIS e dos objetos necessários.
* A existência e o funcionamento das estruturas críticas.
* A consistência da aplicação após a recuperação.
* O tempo necessário para concluir o procedimento.

Os resultados devem ser registrados para auditoria e melhoria contínua.

**Restauração do dump de release.** A cada release candidate, a pipeline restaura o dump da pré-release (6.1) num banco efêmero da própria pipeline, como a suíte noturna já faz, e nunca num servidor compartilhado. Nesse banco, ela:

1. Anonimiza os dados pessoais (5.2).
2. Confere a extensão PostGIS, as triggers, as constraints e a contagem de linhas por tabela.
3. Aplica as migrations novas da release sobre esse estado, testando a migration com volume e formato reais.
4. Roda o teste de carga (7.1).
5. Publica no run o relatório com o tempo de restauração, os resultados e as métricas. Esse tempo é a referência para o RTO (6.3).

**Teste noturno de restauração.** Além do teste com o dump de release, a suíte noturna (`pilha-e2e.sh`, etapa `restauracao`) testa a restauração toda noite com dados de seed e sintéticos, nunca dados reais (5.2): `pg_dump` do banco semeado, `pg_restore` num banco efêmero e comparação de extensão PostGIS, triggers, constraints e contagem de linhas por tabela, com o tempo medido no resumo do run. Esse tempo é referência para o volume do seed, não o RTO de produção.

### 6.3. RPO e RTO

O projeto deve definir, com participação das áreas responsáveis pelo negócio:

* **RPO (Recovery Point Objective):** perda máxima de dados aceitável, expressa como intervalo de tempo.
* **RTO (Recovery Time Objective):** tempo máximo desejado para restabelecer o serviço.

A estratégia de backup, replicação e recuperação deve ser compatível com esses objetivos.

Os backups são executados pela pipeline (dump de release) e por rotina automática no servidor (backup periódico), e guardados no armazenamento de backups (6.1).

Os valores de RPO, RTO e a frequência e retenção do backup periódico são definidos com o cliente e registrados nesta seção; nenhum valor é assumido sem essa definição. Os insumos são o tempo de restauração medido na 6.2 e o tempo que o datalogger aguenta guardar leituras sem o banco (7.3).

### 6.4. Falha em migrations e recuperação de Produção

Em caso de falha durante uma migration:

1. Interromper a progressão do deploy conforme o procedimento operacional; a falha notifica o canal do time (7.3).
2. Registrar os logs e identificar o estado real do banco.
3. Consultar o estado das migrations no Prisma e verificar quais operações foram efetivamente executadas.
4. Avaliar se a migration pode ser corrigida de forma segura ou se exige intervenção especializada.
5. Preservar os dados e evitar alterações manuais sem plano de recuperação.
6. Aplicar a correção aprovada e validar a integridade do banco.
7. Executar os testes de saúde e confirmar o funcionamento da aplicação.

A tabela de histórico de migrations do Prisma deve ser consultada durante o diagnóstico, mas não deve ser modificada manualmente sem procedimento técnico validado.

Quando a restauração de backup for necessária, o ponto de recuperação padrão é o dump de release gerado antes dessa migration (6.1). Devem ser considerados o tempo de recuperação, a possível perda de dados posteriores ao backup e a compatibilidade da versão da aplicação com o banco restaurado.

Não deve ser executado um rollback destrutivo automático como resposta genérica a qualquer falha.

## 7. Monitoramento e Operação

O banco é monitorado de acordo com sua criticidade. As verificações com alerta e o fluxo de notificação estão na 7.3. Além delas, acompanham-se consultas lentas, consumo de CPU e memória e o crescimento de tabelas e índices, para orientar otimizações. Os limites de alerta seguem a capacidade do ambiente e os requisitos da aplicação, e incidentes geram o relatório da 7.2.

### 7.1. Testes de carga e desempenho do banco

Mudanças que possam alterar o volume de escrita ou leitura, o uso de índices, triggers, consultas, locks ou o tempo de processamento devem considerar testes de carga antes da aprovação. Os testes devem usar um banco isolado identificado para carga (por exemplo, `kernelpanic_carga`), nunca Desenvolvimento compartilhado, Staging ou Produção.

O teste deve descrever e registrar:

* A versão do PostgreSQL/PostGIS, configuração relevante, recursos da máquina, se aplicação, gerador e banco compartilham o mesmo host e, quando o banco estiver em servidor dedicado (1.6), a latência de rede entre a aplicação e o banco.
* A origem dos dados: seed, dados sintéticos ou dump de release anonimizado (6.2).
* O volume e o formato dos dados, a taxa oferecida, a duração, o aquecimento e a ferramenta ou script utilizado.
* Latência p50/p95/p99, taxa efetiva, erros, filas/atrasos e conferência de perda ou duplicidade de dados.
* O resultado antes/depois quando a mudança pretende melhorar desempenho, além de limitações que impeçam extrapolar a medição para Produção.

**Alvos de capacidade:** os alvos de número de usuários e de requisições por segundo são definidos com o cliente. Até essa definição, vale o critério do plano de QA para a cadeia de ingestão: **p95 ponta a ponta abaixo de 2 segundos, sem perda de pacotes**. O procedimento, os scripts, os resultados e as limitações estão em [Teste de carga da ingestão](teste-de-carga-ingestao.md); esse relatório deve ser atualizado quando uma nova medição substituir ou complementar a linha de base. Medições locais não garantem capacidade em produção. A suíte noturna roda uma carga leve toda noite, com os limites em variáveis do repositório, para detectar regressão; a medição oficial de capacidade é feita na pré-release.

Em alterações específicas de banco, como criação de índice ou modificação de consulta, também devem ser comparados planos e tempos de consultas representativas e custo de escrita, usando volume de dados que represente o cenário avaliado. A decisão de adotar ou não a mudança e os riscos operacionais devem constar na tarefa ou no Pull Request.

### 7.2. Rastreabilidade, Aprovações e Relatórios de Incidente

Para garantir governança total sobre o que é executado no banco, cada mudança estrutural ou incidente de performance exige uma trilha de auditoria formal:

* **Aprovação de Mudanças Críticas (Double Check):** toda alteração em `kernelpanic-backend/prisma/migrations/**`, seja estrutural (Big Migration ou pequena migration) ou em regra de negócio que roda no banco (como a `trg_avaliar_alertas_lote`), inclusive em hotfix, exige um **registro de mudança no Confluence, escrito à mão**, lido e assinado por **2 desenvolvedores que não são o autor**. A pipeline enxerga a mudança: o check `Double check de banco` detecta as migrations no PR e exige o link do registro. O documento e as assinaturas são feitos pela equipe.
  1. **Quem escreve:** o autor do PR cria a página no espaço do projeto, abaixo de "Registros de mudança de banco", antes de pedir review. O título segue o padrão `Mudança de banco · SCRUM-{ID} · PR #{número}`.
  2. **O que a página traz:**
     * **Identificação:** PR, branch, `SCRUM-{ID}` e Requisito.
     * **Quem fez:** autor do PR e de cada commit.
     * **O que mudou:** arquivos alterados em `prisma/` e, em poucas linhas, o efeito da mudança no schema e nas regras do banco.
     * **Código exato:** o conteúdo de cada `migration.sql`, num bloco de código SQL, junto com o SHA do commit de onde foi copiado.
     * **Riscos e recuperação:** o que foi marcado no bloco "Banco de dados" do PR e o procedimento de recuperação, quando a mudança for crítica (9.3).
  3. **Assinatura:** cada um dos 2 desenvolvedores lê a página e preenche a própria linha da tabela "Assinaturas", com nome, data e o SHA que revisou. Ninguém preenche a linha de outra pessoa; o revisor do PR confere no histórico de versões da página quem editou cada linha.
  4. **Mudança depois da assinatura:** se um push novo altera o SQL, o autor atualiza o código e o SHA na página, e as assinaturas são refeitas.
  5. **Link no PR:** o link da página vai no bloco "Banco de dados" do template de PR. Sem ele, o `Double check de banco` falha.
  6. **Pós-deploy:** quem acompanha cada deploy (pré-release e produção) acrescenta à mesma página uma linha com:
     * ambiente, data e SHA;
     * migrations aplicadas, conforme o log do `migrate deploy` e a `_prisma_migrations`;
     * nome do dump gerado antes da migration (6.1).

     Isso registra "o script exato que rodou" em cada ambiente.
  7. **Hotfix:** o `hotfix.yaml` exige o link do registro como entrada. Hotfix sem alteração de banco precisa de 1 assinatura; com alteração de banco, de 2 (3.6).

* **Post-mortem de Incidentes:** Em caso de falhas em migrations, quedas de desempenho abaixo dos alvos de carga (7.1), locks ou regressões, é obrigatória a geração de um "Relatório de Incidente de Banco". O documento deve rastrear a origem do problema, mapear a alteração causadora, detalhar a correção aplicada e ser armazenado na base de conhecimento do projeto. Queda do banco detectada pelo monitoramento (7.3) também gera esse relatório, com o tempo até a detecção e o tempo até a recuperação.

### 7.3. Verificações regulares e notificação de falhas

O banco é uma dependência obrigatória: se ele cai, a aplicação não roda (1.6). Por isso, queda do banco é tratada como **incidente de severidade Crítica**: ela interrompe o disparo de alertas de emergência e a gravação de dados, falhas que o plano de QA (seção 6) classifica como Críticas. O banco precisa de verificações automáticas regulares e de um fluxo de notificação com responsável definido.

**Onde roda o monitor.** O monitor fica **fora das VPS e fora do servidor do banco**; senão, a queda da máquina derruba também quem deveria avisar. Ele combina dois modos:

* **Checagem externa:** o monitor chama o `/saude` público de cada ambiente.
* **Heartbeat:** um agendamento no próprio servidor do banco roda as checagens internas e envia um sinal ao monitor a cada execução bem-sucedida. Se o sinal para de chegar, o monitor alerta, o que cobre também o servidor inteiro fora do ar. A porta do banco continua fechada para fora (1.6).

O agendamento do GitHub Actions não serve como monitor principal, porque não garante intervalo curto nem pontualidade.

**Verificações** (valores iniciais, revisados na Retrospectiva):

| Verificação | Como | Frequência | Severidade |
|---|---|---|---|
| API e banco respondendo | `GET /saude` (503 = banco fora) | 1 min | Crítica |
| Servidor de banco vivo | heartbeat do agendamento local (`pg_isready` e `SELECT 1`) | 1 min | Crítica |
| Conexões | `pg_stat_activity` acima de 80% do `max_connections` | 5 min | Alta |
| Disco do servidor | uso acima de 80% (Alta) ou 90% (Crítica) | 5 min | Alta / Crítica |
| Locks prolongados | espera por lock acima de 1 min em `pg_stat_activity` | 5 min | Alta |
| Objetos críticos | `trg_avaliar_alertas_lote` presente e habilitada (`pg_trigger`), extensão PostGIS instalada | diária | Crítica |
| Migrations | `prisma migrate status` sem pendência nem falha | após cada deploy e diária | Alta |
| Backup periódico | idade do último backup no armazenamento dentro da frequência definida (6.1) | a cada janela de backup | Alta |
| Dump de release | falha no passo do deploy (6.1) | a cada deploy | Crítica |

**Fluxo de notificação:**

1. **Confirmação:** um alerta só é disparado após 2 falhas seguidas, para evitar falso positivo.
2. **Notificação:** o alerta vai para o canal do time e para o responsável de plantão definido pelo time. A mensagem informa ambiente, verificação, horário, último sucesso e link para este procedimento.
3. **Reconhecimento:** um alerta Crítico deve ser reconhecido em até 15 minutos; um Alto, até o fim do dia útil.
4. **Escalonamento:** sem reconhecimento no prazo, o alerta vai para o restante do time. Em produção pós-entrega, vai também para a infraestrutura do cliente (1.4).
5. **Ação:** verificar o servidor, o serviço do PostgreSQL, o disco e os logs, e reiniciar o serviço se for o caso (1.4). Se houver dado comprometido ou migration envolvida, seguir a 6.4.
6. **Normalização:** o monitor avisa quando a verificação volta ao normal.
7. **Registro:** todo alerta Crítico gera o Relatório de Incidente de Banco (7.2).

Falhas da pipeline em deploy, migration ou dump também notificam o mesmo canal, no mesmo modelo do `main-vermelha.yaml`, que abre uma issue quando o CI ou a suíte noturna falham na `main`. O `hotfix.yaml` já abre a issue `incidente` de pós-hotfix, que serve de base para o Relatório de Incidente (7.2).

**Enquanto o banco está fora.** A API responde 503 e não grava. Para não perder leituras, a ingestão depende do buffer local e da retentativa do datalogger (plano de QA, 3.2). Assim, o tempo que o datalogger consegue guardar leituras é o limite prático de queda sem perda de dados e deve entrar na definição do RTO (6.3).

## 8. Definition of Ready (DoR) para Tarefas de Banco de Dados

Antes de iniciar uma tarefa que altere o banco de dados, devem estar definidos:

* O requisito e a tarefa técnica estão vinculados no Jira.
* O objetivo e o resultado esperado da mudança estão descritos.
* As entidades, tabelas e regras de negócio afetadas foram identificadas.
* Os impactos sobre triggers, funções, índices, constraints e PostGIS foram avaliados, quando aplicáveis.
* Os riscos de compatibilidade, locks e alterações de dados foram considerados.
* A necessidade de Expand/Contract foi avaliada.
* Os critérios de teste e aceite estão definidos.
* A necessidade de teste de carga ou medição de consulta foi avaliada; quando aplicável, cenário, critério e ambiente isolado estão definidos.
* A estratégia de recuperação está identificada para mudanças de alto risco.
* Foi avaliado se a mudança precisa ser validada sobre o dump de release (volume e formato reais, 6.2).
* Foi avaliado se a mudança cria objeto crítico que precisa entrar nas verificações da 7.3 (por exemplo, nova trigger).

## 9. Definition of Done (DoD) para Tarefas de Banco de Dados

Para que uma tarefa seja aprovada no Code Review e possa ser mergeada, devem ser atendidos os critérios aplicáveis abaixo.

### 9.1. Rastreabilidade e revisão

* [ ] A branch (`tipo/SCRUM-{ID}-descricao-curta`) e o Pull Request (`tipo(SCRUM-{ID}): descrição`) seguem a [estratégia de branches](estrategiabranch.md) e estão vinculados ao Jira.
* [ ] O registro de mudança no Confluence tem as 2 assinaturas de desenvolvedores que não são o autor, e o link está no PR (7.2).
* [ ] O `schema.prisma` e as migrations foram versionados.
* [ ] O SQL gerado pelo Prisma foi revisado.
* [ ] Alterações manuais em SQL estão justificadas, documentadas e testadas.
* [ ] Os riscos de locks, perda de dados, índices e integridade foram avaliados.
* [ ] A versão PostgreSQL/PostGIS e do Prisma usada na validação está identificada.
* [ ] Quando a mudança puder afetar desempenho, a evidência de teste de carga ou medição representativa foi registrada, incluindo limites da medição.

### 9.2. Testes e compatibilidade

* [ ] A validação do Prisma foi concluída com sucesso.
* [ ] As migrations foram aplicadas em banco efêmero compatível com o ambiente de destino.
* [ ] Os testes de integração da pipeline estão passando.
* [ ] Os testes das regras de negócio e das triggers afetadas estão passando.
* [ ] As operações PostGIS afetadas foram testadas.
* [ ] A compatibilidade entre a aplicação e o schema foi verificada.
* [ ] O merge está bloqueado caso alguma verificação obrigatória falhe.

### 9.3. Segurança e recuperação

* [ ] Nenhum segredo foi incluído no código ou no repositório.
* [ ] Nenhum dump, credencial de pré-release/produção ou dado real foi exposto a desenvolvedores (5.1 e 5.2).
* [ ] O tratamento dos dados respeita a política de segurança.
* [ ] Mudanças críticas possuem procedimento de recuperação adequado.
* [ ] Mudanças que exigem Expand/Contract possuem as tarefas correspondentes.
* [ ] A fase Contract possui evidências de que o formato antigo deixou de ser utilizado.

### 9.4. Implantação e operação

* [ ] O plano de implantação e as verificações pós-deploy estão definidos para mudanças relevantes.
* [ ] Na implantação, o dump pré-migration foi gerado e enviado ao armazenamento de backups antes do `migrate deploy` (6.1).
* [ ] Os procedimentos de monitoramento e validação foram considerados, e objetos críticos novos entraram nas verificações da 7.3.
* [ ] A documentação operacional foi atualizada quando necessário.


## Apêndice A. Comandos do banco

Comandos usados nas regras desta política, para qualquer pessoa que precise trabalhar com o banco. Os comandos de desenvolvimento rodam em `kernelpanic-backend/`. Na pré-release e na produção, migrations e dumps são executados só pela pipeline (1.4), e os comandos de manutenção usam a identidade de administração (5.1). Os valores entre `< >` são os de cada ambiente.

### A.1. Criar e rodar o banco local

```bash
cd kernelpanic-backend
cp .env.example .env                 # credenciais só de desenvolvimento (5.1)
docker compose up -d postgres        # PostgreSQL 16 + PostGIS 3.4 (imagem postgis/postgis:16-3.4)
npm ci
npx prisma migrate dev               # aplica as migrations do repositório e gera o Prisma Client
npm run db:seed                      # carga mínima (2.4)
npm run start:dev                    # API em modo desenvolvimento
```

Parar e remover:

```bash
docker compose stop postgres         # para o container e mantém os dados
docker compose down                  # remove o container e mantém o volume com os dados
docker compose down -v               # remove também o volume: apaga o banco local
```

### A.2. Recriar o banco local

Quando o banco local divergir do repositório (5.1):

```bash
npx prisma migrate reset             # apaga o banco local e reaplica todas as migrations
npm run db:seed
```

### A.3. Criar uma migration

```bash
# 1. altere prisma/schema.prisma
npx prisma migrate dev --name <descricao>                 # gera e aplica a migration (3.2)

# migration com SQL manual (trigger, função, índice espacial):
npx prisma migrate dev --create-only --name <descricao>   # gera sem aplicar
# 2. acrescente o SQL em prisma/migrations/<timestamp>_<descricao>/migration.sql
npx prisma migrate dev                                    # aplica

# 3. valide antes do PR (as mesmas verificações da CI, 3.3)
npx prisma validate
npx prisma migrate status
npx prisma migrate diff \
  --from-migrations ./prisma/migrations \
  --to-schema ./prisma/schema.prisma \
  --exit-code                                             # usa o banco shadow configurado no Prisma
```

### A.4. Testes

```bash
npm run test                         # unitários, sem banco
npm run test:functional              # funcionais, no banco <nome>_test (recriado a cada execução)
```

### A.5. Aplicar migrations num banco vazio ou compartilhado

```bash
npx prisma migrate deploy            # aplica só as migrations pendentes, sem gerar nada
```

Na pré-release e na produção, este comando é executado pela pipeline de deploy, depois do dump (3.6 e 6.1).

### A.6. Saúde e serviços

```bash
curl -fsS https://<api>/saude                                # 503 = banco fora
pg_isready -h <servidor-banco> -p 5432                       # o servidor aceita conexões?
docker compose ps                                            # local: o container está de pé?
docker compose logs --tail 100 postgres                      # local: logs do banco

systemctl status datapanic-api datapanic-ingestao datapanic-tratamento   # VPS
journalctl -u datapanic-api --since "30 min ago"
systemctl status <servico-postgresql>                        # servidor do banco
journalctl -u <servico-postgresql> --since "30 min ago"
df -h <diretorio-de-dados-do-postgresql>
```

### A.7. Diagnóstico e manutenção (SQL)

Consultas de leitura, em qualquer ambiente, com `psql`:

```sql
-- Versões em uso (1.2)
SELECT current_setting('server_version') AS postgresql, postgis_lib_version() AS postgis;

-- Conexões em relação ao limite (7.3)
SELECT count(*) AS conexoes, current_setting('max_connections') AS limite FROM pg_stat_activity;

-- Sessões esperando lock (7.3)
SELECT pid, now() - query_start AS duracao, state, left(query, 80) AS consulta
FROM pg_stat_activity WHERE wait_event_type = 'Lock' ORDER BY duracao DESC;

-- Objetos críticos: trigger habilitada (tgenabled = 'O') e PostGIS instalado (2.2)
SELECT tgname, tgenabled FROM pg_trigger WHERE tgname = 'trg_avaliar_alertas_lote';
SELECT extversion FROM pg_extension WHERE extname = 'postgis';

-- Últimas migrations aplicadas (6.4: consultar, nunca alterar esta tabela)
SELECT migration_name, finished_at, rolled_back_at
FROM _prisma_migrations ORDER BY started_at DESC LIMIT 10;

-- Tamanho do banco e das maiores tabelas (7)
SELECT pg_size_pretty(pg_database_size(current_database()));
SELECT relname AS tabela, pg_size_pretty(pg_total_relation_size(relid)) AS tamanho
FROM pg_statio_user_tables ORDER BY pg_total_relation_size(relid) DESC LIMIT 10;

-- Última limpeza e análise automática por tabela
SELECT relname, last_autovacuum, last_autoanalyze, n_dead_tup
FROM pg_stat_user_tables ORDER BY n_dead_tup DESC LIMIT 10;

-- Índices nunca usados (candidatos a revisão, 1.3)
SELECT relname AS tabela, indexrelname AS indice, idx_scan
FROM pg_stat_user_indexes WHERE idx_scan = 0 ORDER BY relname;
```

Manutenção que altera estatísticas, sem mudar estrutura nem dados (na pré-release e na produção, só com a identidade de administração):

```sql
VACUUM (ANALYZE) <tabela>;           -- recupera espaço e atualiza estatísticas de uma tabela
ANALYZE <tabela>;                    -- só atualiza estatísticas
```

### A.8. Reinício de serviços

Reiniciar a aplicação não altera o banco. Antes de reiniciar o PostgreSQL, confira os logs e o espaço em disco (A.6).

```bash
docker compose restart postgres                                          # local
sudo systemctl restart datapanic-api datapanic-ingestao datapanic-tratamento   # VPS
sudo systemctl restart <servico-postgresql>                              # servidor do banco
```

Depois de qualquer reinício, confirme o `/saude` (A.6).

### A.9. Backup e restauração

```bash
# backup do banco local
docker compose exec -T postgres pg_dump -U kernelpanic -Fc -d kernelpanic > backup.dump

# backup de um servidor (formato custom, o mesmo do dump de release, 6.1)
pg_dump -h <servidor-banco> -U <usuario-backup> -Fc -d <banco> -f <arquivo>.dump
sha256sum <arquivo>.dump > <arquivo>.dump.sha256

# conferir a integridade antes de restaurar
sha256sum -c <arquivo>.dump.sha256

# restaurar sempre num banco novo, nunca sobre o banco em uso (6.4)
createdb -h <servidor-banco> -U <admin> <banco>_restaurado
pg_restore -h <servidor-banco> -U <admin> --exit-on-error --no-owner \
  -d <banco>_restaurado <arquivo>.dump
```

Depois de restaurar, rode no banco restaurado as consultas de objetos críticos e de migrations da A.7. Em incidente, a troca do banco em uso pelo restaurado é decidida com a Kernel Panic, e o tempo total vai para o Relatório de Incidente (7.2).

### A.10. O que não se executa na pré-release e na produção

* `prisma migrate dev`, `migrate reset` ou `migrate resolve`, e `migrate deploy` fora da pipeline (1.4).
* DDL manual (`CREATE`, `ALTER`, `DROP`) ou qualquer alteração na tabela `_prisma_migrations` (6.4).
* `pg_restore --clean` ou qualquer restauração sobre o banco em uso (A.9).
* Exclusão manual de backups: a retenção é aplicada por regra automática (6.1).
* `docker compose down -v` ou qualquer comando de desenvolvimento que apague dados.