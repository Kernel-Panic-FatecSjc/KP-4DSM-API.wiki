# Política de Banco de Dados - DATA PANIC

A estrutura do banco de dados evolui junto com a aplicação. Para garantir que essa evolução respeite nosso fluxo de trabalho (sem quebrar a pipeline de CI, o ambiente de Staging ou a Produção), adotamos o banco de dados como código, gerido via Prisma, e sujeito às mesmas regras de qualidade (DoR, DoD e Code Review) de qualquer tarefa técnica.

Não documentamos cada tabela ou coluna nesta Wiki: o `schema.prisma` e as *migrations* são a fonte da verdade. O valor deste documento é o contexto, as regras de negócio e o processo de mudança.

## 1. A Escolha do Banco e Ferramental

* **Banco:** PostgreSQL com a extensão PostGIS (oficial). Necessário pois a ingestão de leituras brutas exige o registro de posições geográficas precisas.
* **ORM e Migrations:** Prisma. O schema e as migrations vivem no repositório do código e são versionados junto com ele.
* **Ambiente Local:** O banco sobe via Docker Compose para garantir que todo desenvolvedor tenha o mesmo ambiente desde o dia 1.

## 2. Modelo de Dados e Contexto de Negócio

O schema mostra o formato, mas não a intenção. Detalhes que o time e o Product Owner definiram na etapa de **Descoberta e Requisitos** precisam estar claros:

* **Vocabulário da Domínio:** Existe diferença entre `LeituraBruta` (o que o dispositivo envia) e `Medida` (o que o sistema reconhece como válido). Confundir os dois destrói a rastreabilidade do dado. O mesmo vale para `Alerta` (a regra configurada) e `Alarme` (a ocorrência gerada).
* **Regras de Negócio no Banco:** A avaliação de alertas não ocorre no NestJS, mas sim em uma *trigger* (`trg_avaliar_alerta_medida`) no PostgreSQL. Desenvolvedores atuando em tarefas técnicas precisam saber disso, pois alterações nessa regra exigem validação de SQL e não apenas de TypeScript.

## 3. Processo de Mudança de Schema (Integrado ao Fluxo de 7 Etapas)

Toda alteração estrutural no banco de dados é uma **Tarefa Técnica**, filha de uma *User Story* e vinculada a um Requisito no Jira. O fluxo ocorre da seguinte forma:

1. **Branch (Execução):** A branch nasce a partir da `main` com a nomenclatura padronizada (`SCRUM-{ID}`).
2. **Geração da Migration:** O desenvolvedor altera o `schema.prisma` e gera o SQL com `npx prisma migrate dev --name <descricao>`.
3. **Pull Request e CI:** A abertura do PR com a nomenclatura `SCRUM-{ID}` dispara a Pipeline de CI. A pipeline sobe um banco efêmero, aplica as migrations e roda os testes de integração.
4. **Code Review:** O revisor tem o dever de ler o arquivo SQL gerado pelo Prisma. Ele deve checar se há *locks* perigosos, perda de dados, ausência de índices e verificar se as convenções foram seguidas.
5. **Staging e Validação:** Após aprovado no Code Review, a branch sofre deploy no ambiente de Homologação (Staging). A migration roda automaticamente lá. O sistema é testado de forma integrada para o **Aceite do PO**.
6. **Merge na Main:** Estando a *Definition of Done (DoD)* satisfeita (testes passando, PO aprovando), a branch é mergeada e deletada. A migration torna-se imutável.
7. **Release em Produção:** O deploy em produção (via tag de release a partir da `main`) aplica o comando `npx prisma migrate deploy`. Se o *Health Check* falhar, há rollback de aplicação (lembrando que rollback de banco exige intervenção estruturada, conforme tópico de *Expand/Contract*).

## 4. Evolução Segura: O Padrão Expand / Contract

Como adotamos Integração Contínua e fluxos ágeis, **nunca fazemos mudanças destrutivas de uma só vez** (ex: renomear uma coluna em uso). Toda mudança de contrato que afeta a produção segue 3 fases, divididas em tarefas separadas no Backlog:

* **1. Expand:** Cria-se o formato novo ao lado do antigo. A aplicação é ajustada (via PR) para escrever em ambos, mas continua lendo do antigo.
* **2. Migrate:** Uma nova tarefa técnica altera o código para ler apenas do novo formato e um script ou migration de dados atualiza os registros antigos.
* **3. Contract:** Quando nenhum sistema ou consulta depende do formato antigo, ele é removido em um novo PR. Essa etapa **deve** ser criada como um ticket no Sprint Backlog (Dívida Técnica) para não ser esquecida.

## 5. Ambientes, Dados Sensíveis e Backups

Seguindo as políticas de segurança e a etapa de Operação do fluxo:

* **Isolamento Total:** Cada ambiente (Desenvolvimento, Staging, Produção) tem banco, credenciais e `.env` independentes. A permissão de acesso respeita o princípio do menor privilégio.
* **Tratamento de Dados Pessoais/Sensíveis:** Dados reais de produção jamais descem para o ambiente local do desenvolvedor de forma bruta. Quando for necessário reproduzir um bug (etapa de *Feedback*), os dados devem ser anonimizados ou mascarados previamente.
* **Backups:** A etapa de *Health Check* e Operação pressupõe que há backups automatizados de Produção. Um backup só é confiável se for testado periodicamente.

## 6. Definition of Done (DoD) de Banco de Dados

Para uma tarefa técnica que envolve alterações de banco de dados ser aprovada no Code Review e mergeada, ela deve cumprir:

* [ ] A rastreabilidade está correta (Branch e PR com `SCRUM-{ID}` e linkados no Jira).
* [ ] A nova migration gerada pelo Prisma não foi alterada manualmente após rodar no ambiente de dev.
* [ ] Mudanças de dados críticos ou contratos seguiram o fluxo *Expand/Contract* (se for a fase Contract, garantir que o Expand já está em produção há pelo menos uma release).
* [ ] Testes de integração da pipeline de CI (que usam o banco) estão passando em verde.