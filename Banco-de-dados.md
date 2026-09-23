# Banco de dados

Estrutura das principais entidades do sistema, como elas se relacionam e como o schema evolui sem quebrar produção. Não é preciso documentar cada tabela e cada campo em detalhe: o código e o `schema.prisma` já são a fonte de verdade para isso. O valor aqui é o panorama, o contexto e o processo.

## A escolha do banco

PostgreSQL, na imagem `postgis/postgis`, com Prisma mantendo schema e migrations versionados junto do código. O banco local sobe por Docker Compose.

A extensão PostGIS não é enfeite: a ingestão grava a posição da leitura como ponto geográfico, e a migration `20260916141725_adicionar_leituras_brutas_postgis` executa `CREATE EXTENSION`. Com a imagem oficial do Postgres, ela falha — ver [[Integração contínua|Integracao-continua]].

Particionamento, TimescaleDB ou compressão só devem entrar quando métricas de volume, desempenho ou armazenamento mostrarem necessidade. Adotar antes disso é pagar complexidade por um problema que ainda não existe.

## Modelo de dados

O que vale registrar:

- Entidades principais e o relacionamento entre elas — um diagrama entidade-relacionamento simplificado ajuda
- O que cada entidade representa no negócio, quando o nome não for óbvio
- Quais dados são sensíveis e exigem cuidado extra
- Convenções de nomenclatura e padrões adotados no schema
- Regras de retenção e o que acontece na exclusão

Hoje o schema tem `Usuario`, `Estacao`, `TipoParametro`, `Parametro`, `Medida`, `Alerta`, `Alarme`, `LeituraBruta` e `LogAuditoria`.

<!-- DEFINIR: inserir o diagrama entidade-relacionamento das entidades principais -->

Prefira formato versionável em texto, pelo mesmo motivo do diagrama de componentes em [[Arquitetura|Arquitetura]]: diagrama que não é revisado junto com o código desatualiza em silêncio.

### O que o schema não conta

O schema mostra a forma, não o significado. Duas coisas valem estar escritas porque não se descobrem lendo a estrutura.

Primeiro, o vocabulário: o mesmo termo costuma significar coisas diferentes para áreas diferentes, e a entidade no banco reflete uma dessas leituras. O caso mais importante aqui é a distinção entre `LeituraBruta` e `Medida` — a primeira é **o que o dispositivo enviou**, a segunda é **o que o sistema reconheceu como leitura válida**. Elas não são a mesma coisa, e confundi-las apaga a procedência do dado.

Vale o mesmo para `Alerta` e `Alarme`: `Alerta` é a **regra** configurada; `Alarme` é a **ocorrência** que a regra gerou.

Segundo, as decisões que parecem estranhas: campo duplicado por desempenho, relacionamento que existe por razão histórica, exceção herdada de um sistema anterior. Sem contexto, alguém vai "corrigir" isso e quebrar algo. Mudança estrutural relevante merece um ADR — ver [[Arquitetura|Arquitetura]].

### Regra de negócio que vive no banco

A avaliação de alerta não está na aplicação: é o trigger `trg_avaliar_alerta_medida`, `AFTER INSERT ON medidas`, que gera o alarme quando o limite configurado é cruzado.

Isso tem uma consequência que precisa estar escrita, porque não se descobre lendo o código da API: quem procurar a lógica de alarme no NestJS não vai encontrar. E, como nada no código escreve em `medidas` hoje, o trigger ainda não dispara na prática.

<!-- DEFINIR: onde a conversão de LeituraBruta para Medida vai acontecer — na ingestão, em job separado, ou no próprio banco -->

## Ambientes e configuração

Cada ambiente tem banco, credenciais e configuração próprios: **desenvolvimento** reproduzível por Docker Compose, **homologação** para validar migrations com dados representativos, e **produção** com acesso restrito, backup verificado e migrations aplicadas por processo autorizado.

A conexão vem de variável de ambiente: `DATABASE_URL` para a aplicação e `SHADOW_DATABASE_URL` para as operações do Prisma que precisam do banco de sombra. O `.env` não é versionado — só o `.env.example`, sem valores reais.

Acesso segue o menor privilégio: aplicação, desenvolvimento, migrations e operação não precisam das mesmas permissões.

**Dado de produção não é copiado cru para outro ambiente.** Quando for necessário para teste, vai anonimizado ou mascarado. Ambiente de desenvolvimento com cópia bruta de produção é o vazamento mais comum e o mais fácil de evitar.

## Processo de mudança

Toda alteração estrutural é versionada por uma migration nova e revisada junto com o código:

1. Definir a necessidade, o impacto, os consumidores afetados e o plano de volta
2. Alterar o `schema.prisma` ou escrever o SQL necessário
3. Gerar a migration com `npx prisma migrate dev --name <descricao>`
4. **Revisar o SQL gerado** — foreign keys, índices, restrições, cascatas, locks e compatibilidade com o dado que já existe
5. Rodar aplicação e testes com o banco atualizado
6. Ensaiar migração de dado relevante com volume próximo do real
7. Versionar schema, migration, código compatível e documentação no mesmo PR
8. Promover a **mesma** migration, sem edição manual, com `npx prisma migrate deploy`
9. Verificar logs, saúde e consultas críticas depois de aplicar

### Migration aplicada é imutável

O Prisma grava o checksum de cada migration na tabela `_prisma_migrations` e aborta se o arquivo mudar depois de aplicado. O motivo é que a alteração nunca chega a quem já aplicou: o banco de quem rodou antes fica com o SQL antigo, e um banco criado do zero recebe o novo. Mesmo commit, dois comportamentos.

Migrations são append-only, como commit já enviado: a correção é uma migration nova. O pipeline verifica isso e bloqueia o merge — ver [[Integração contínua|Integracao-continua]].

Alteração manual direta no banco não faz parte do processo. Intervenção emergencial precisa ser autorizada, registrada e depois refletida numa migration.

## Mudança de contrato: expand / contract

Toda mudança de contrato de dado em produção segue *parallel change*, em três etapas:

1. **Expand** — adiciona o novo formato ao lado do antigo, sem remover nada. Os dois convivem.
2. **Migrate** — atualiza os consumidores, um a um. Cada mudança é um commit pequeno e seguro.
3. **Contract** — depois que nada mais depende do formato antigo, remove-o.

Exemplo, renomear `nome` para `nome_completo`: adicionar `nome_completo` mantendo `nome`; fazer a escrita alimentar os dois campos e migrar as leituras uma a uma; remover `nome` quando nada mais o usar.

O detalhe que costuma passar batido é a escrita dupla durante a fase 2. Enquanto houver consumidores nos dois formatos, os dois precisam estar corretos — senão quem ainda lê o campo antigo passa a ver dado desatualizado.

### Por que isso é obrigatório sob trunk-based

Sem a técnica, mudar um contrato exigiria alterar todos os consumidores no mesmo commit — exatamente o tipo de mudança grande e arriscada que a [[Integração contínua|Integracao-continua]] evita.

É também o que torna possível separar a migração do banco da alteração do código: entre um commit e outro existe necessariamente um intervalo em que os dois formatos precisam funcionar, porque versões diferentes da aplicação podem estar rodando ao mesmo tempo.

### O contract é a etapa que não acontece

Expand e migrate resolvem o problema imediato; a partir daí o sistema funciona, e a pressão para terminar desaparece. O resultado é um contrato duplicado permanente, com dois caminhos para a mesma informação e nenhuma indicação de qual é o correto.

Trate o contract como parte da mesma entrega: com responsável, prazo e item registrado na dívida técnica — ver [[Processos da equipe|Processos-da-equipe]].

### Como saber que dá para contrair

Antes de remover, é preciso ter certeza de que ninguém mais usa o formato antigo. Busca no código resolve para consumidores internos; para os externos, ou para acesso dinâmico, não basta.

O caminho é instrumentar: registrar cada uso do campo antigo e observar por tempo suficiente para cobrir os casos raros — fechamento de mês, integração que roda semanalmente, cliente que atualiza devagar. Ver [[Monitoramento e observabilidade|Monitoramento-e-observabilidade]].

Se o contrato é público, o cronograma deixa de ser só do time, e o contract pode levar meses. O que não muda é a necessidade de ter uma data e alguém responsável por ela.

## Migração é a mudança sem volta

Desligar toggle desfaz comportamento; reverter commit desfaz código. Migração que transformou dado não desfaz nada — o estado anterior já não existe.

Por isso a preparação é diferente:

- Ensaiar com volume realista, em ambiente próximo do de produção
- Saber quanto tempo leva, e se a operação bloqueia leitura ou escrita
- Ter o caminho de volta definido **antes** de executar
- Preferir migração que adiciona a migração que sobrescreve
- Definir o critério de sucesso, de abortar e de recuperar
- Garantir backup verificado

Quando possível, desacople a transformação longa da migration estrutural e execute em lotes controlados, com retomada segura.

### Backup só é backup depois de restaurado

O volume do Docker dá persistência local, não backup. A estratégia precisa definir frequência, retenção, onde fica, quem acessa, quem responde por ela e qual o procedimento de restauração.

E precisa ser testada: backup que nunca foi restaurado é uma suposição, não uma garantia.

<!-- DEFINIR: frequência, retenção e responsável pelo backup; e quando a restauração é testada -->

## Dados sensíveis e retenção

Marque no modelo o que é dado pessoal ou sensível e registre o tratamento esperado: quem pode ler, o que não pode sair em log, o que precisa ser mascarado em ambiente de teste e qual a regra de retenção.

O mesmo cuidado vale para o que sai do banco — logs, métricas, dumps, backups e ambientes de teste. Ver [[Monitoramento e observabilidade|Monitoramento-e-observabilidade]].

A retenção precisa considerar finalidade, volume, crescimento e necessidade de histórico. Para medida meteorológica isso é decisão de produto, não só técnica: histórico operacional, arquivamento e eventual particionamento devem ser decididos com base em volume real. Exclusão que afete histórico ou auditoria precisa respeitar foreign keys, cascatas e os requisitos de [[Rastreabilidade de requisitos|Rastreabilidade-de-requisitos]].

## Antes de aprovar uma mudança de banco

- [ ] Necessidade, impacto e consumidores afetados estão definidos
- [ ] Existe migration nova, e nenhuma migration já aplicada foi editada
- [ ] O SQL gerado foi revisado (FKs, índices, restrições, cascatas, locks)
- [ ] A compatibilidade com a versão anterior da aplicação foi validada
- [ ] O impacto em dado existente, a duração e os locks foram avaliados
- [ ] Há plano de recuperação e backup restaurável
- [ ] Dados sensíveis, logs e credenciais foram tratados
- [ ] O responsável e o prazo do *contract* estão registrados, quando aplicável
- [ ] Documentação e ADR atualizados
- [ ] O comportamento pós-deploy será acompanhado

---

[[Inicio|Home]]
