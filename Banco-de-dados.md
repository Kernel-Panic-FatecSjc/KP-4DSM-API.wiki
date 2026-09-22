# Banco de dados

Esta política define como o time deve modelar, alterar, testar, promover e operar o banco de dados da aplicação. O objetivo é permitir evolução contínua sem quebrar versões da aplicação em execução, perder dados ou expor informações sensíveis.

O código da aplicação e o Prisma Schema são a fonte de verdade da estrutura detalhada do banco. Este documento registra o contexto, as regras e o processo que não ficam evidentes apenas no schema.

## Decisão de database

O PostgreSQL é o banco principal do sistema. A escolha atende ao uso predominante de dados relacionais, como usuários, estações, parâmetros, medidas e alertas, além de payloads JSON e informações de localização. O projeto utiliza a imagem `postgis/postgis` no Docker para suportar dados geográficos quando necessário.

O Prisma é utilizado para manter o schema e as migrations versionados junto ao código. O banco local é executado por Docker Compose. Particionamento, TimescaleDB, compressão ou outro mecanismo especializado somente devem ser adotados quando métricas de volume, desempenho ou armazenamento demonstrarem necessidade.

## Modelo de dados

O Prisma Schema é a fonte de verdade para tabelas, campos, relacionamentos, índices e restrições. A documentação não deve duplicar cada campo do schema.

O modelo documentado pelo time deve registrar:

- as entidades principais e seus relacionamentos, preferencialmente em um diagrama versionado em texto;
- o significado de cada entidade quando o nome não for suficiente;
- as convenções de nomenclatura;
- os dados pessoais ou sensíveis e o tratamento exigido;
- as regras de retenção, exclusão e integridade;
- decisões que não são óbvias, como campos duplicados por desempenho, compatibilidade histórica ou limitações de sistemas anteriores.

O vocabulário do domínio deve ser explícito. O mesmo termo pode ter significados diferentes para áreas diferentes, e registrar o significado adotado evita alterações incorretas. Decisões estruturais relevantes devem ser registradas em um ADR.

## Ambientes e configuração

Cada ambiente deve possuir banco, credenciais e configuração próprios:

- **Desenvolvimento:** banco local reproduzível pelo Docker Compose.
- **Homologação:** ambiente separado para validar migrations, dados representativos e comportamento da aplicação.
- **Produção:** banco controlado, com acesso restrito, backup verificado e aplicação de migrations por processo autorizado.

A conexão deve ser configurada por variáveis de ambiente. A aplicação utiliza `DATABASE_URL`; `SHADOW_DATABASE_URL` é usado pelas operações do Prisma que precisam de um banco de sombra. O arquivo `.env` não deve ser versionado, e credenciais locais não podem ser reutilizadas em ambientes compartilhados ou em produção.

O acesso deve seguir o princípio do menor privilégio. Usuários da aplicação, desenvolvimento, migrations e operação devem ter apenas as permissões necessárias para sua função.

Dados reais de produção não devem ser copiados diretamente para desenvolvimento ou homologação. Quando forem necessários para testes, devem ser anonimizados ou mascarados, especialmente dados pessoais, credenciais, tokens e informações que possam identificar pessoas ou instalações.

## Processo de mudança

Toda alteração estrutural deve ser versionada por uma nova migration e revisada junto com o código. Migrations já aplicadas são imutáveis: nunca se edita uma migration existente para corrigir o histórico; cria-se outra migration.

O fluxo do time é:

1. Definir a necessidade, o impacto, os consumidores afetados e o plano de recuperação.
2. Alterar o Prisma Schema ou o SQL necessário.
3. Subir o PostgreSQL local e gerar uma migration nomeada e descritiva com `npx prisma migrate dev --name <descricao>`.
4. Revisar o SQL gerado, incluindo foreign keys, índices, restrições, cascatas, locks e compatibilidade com dados existentes.
5. Executar a aplicação, testes unitários e testes funcionais com o banco atualizado.
6. Ensaiar migrações de dados relevantes com volume próximo do real e medir duração, bloqueios e consumo de recursos.
7. Versionar schema, migration, código compatível e documentação no mesmo fluxo de revisão.
8. Promover a mesma migration, sem edição manual, entre homologação e produção usando `npx prisma migrate deploy`.
9. Verificar logs, saúde da aplicação, consultas críticas e métricas após a aplicação.

Alterações manuais diretamente no banco não fazem parte do processo normal. Uma intervenção emergencial deve ser autorizada, registrada e posteriormente refletida em uma migration idempotente ou em um procedimento operacional versionado.

O pipeline de CI/CD deve bloquear a promoção quando a migration, os testes, a validação do schema ou as verificações de segurança falharem. A forma exata de autenticação e o responsável pela aprovação em produção ainda devem ser definidos na documentação de entrega contínua e deploy.

## Compatibilidade: expand, migrate, contract

Mudanças que possam afetar consumidores existentes devem seguir três etapas:

1. **Expand:** adicionar o novo formato ao lado do antigo, sem remover o contrato atual.
2. **Migrate:** atualizar consumidores gradualmente e, quando necessário, manter escrita dupla para que os formatos antigo e novo permaneçam corretos.
3. **Contract:** remover o formato antigo somente depois de confirmar que nenhum consumidor depende dele.

Por exemplo, para renomear `nome` para `nome_completo`, primeiro adiciona-se `nome_completo` mantendo `nome`; depois as escritas alimentam ambos e as leituras migram gradualmente; por fim, `nome` é removido em uma nova migration.

Essa estratégia é obrigatória em um fluxo trunk-based porque versões diferentes podem estar executando ao mesmo tempo. A alteração do banco precisa ser compatível com a versão anterior e com a nova versão da aplicação. O *contract* deve possuir responsável, prazo e item de acompanhamento; caso contrário, o contrato antigo tende a permanecer indefinidamente.

Antes do *contract*, buscas no código atendem consumidores internos. Para consumidores externos, acessos dinâmicos ou integrações pouco frequentes, é necessário instrumentar o uso do formato antigo e observar o sistema por tempo suficiente para cobrir esses casos. Contratos públicos exigem comunicação e prazo de migração compatível com os consumidores.

## Migrações de dados

Uma migration que transforma dados é uma mudança potencialmente irreversível. Reverter o código não restaura o estado anterior, portanto o plano de recuperação deve existir antes da execução.

Antes de executar uma migração de dados relevante, o responsável deve:

- ensaiar a operação com volume realista;
- medir duração, uso de recursos e bloqueios de leitura ou escrita;
- preferir etapas incrementais e operações aditivas a sobrescritas destrutivas;
- definir o critério de sucesso, abortamento e recuperação;
- garantir backup válido e testar o procedimento de restauração;
- planejar a compatibilidade da aplicação durante toda a operação;
- comunicar janela, risco e responsável pela decisão de continuidade.

Quando possível, alterações longas devem ser desacopladas da migration estrutural e executadas em lotes controlados, com retomada segura e observabilidade.

## Dados sensíveis, retenção e exclusão

Para cada dado pessoal ou sensível, deve estar definido quem pode acessá-lo, o que não pode aparecer em logs, como o dado será mascarado em testes, por quanto tempo será mantido e quando será eliminado.

Logs, métricas, dumps, backups e ambientes de teste devem receber o mesmo cuidado que o banco principal. Segredos, senhas, tokens e dados pessoais não devem ser registrados em texto aberto.

A retenção deve considerar finalidade, volume, crescimento, custo e necessidade de histórico. Para medidas meteorológicas, o time deve avaliar histórico operacional, arquivamento e eventual particionamento com base em métricas reais. Exclusões que afetem histórico ou auditoria devem respeitar foreign keys, cascatas e requisitos de rastreabilidade.

## Backup, recuperação e operação

O volume Docker fornece persistência local, mas não é backup. A estratégia de backup deve definir frequência, retenção, armazenamento, controle de acesso, responsável e procedimento de restauração.

Um backup só é considerado confiável depois de uma restauração testada. Testes periódicos devem verificar se os dados podem ser recuperados dentro do objetivo de recuperação definido pelo time.

O banco deve ser acompanhado quanto a crescimento, espaço disponível, desempenho de consultas, locks, falhas de conexão, erros de migration e integridade. Qualquer mudança relevante na operação deve atualizar esta política e, quando aplicável, o ADR correspondente.

## Responsabilidades no fluxo

- **Autor da mudança:** descreve impacto, cria e testa a migration, prepara o plano de recuperação e atualiza a documentação.
- **Revisor:** verifica SQL, compatibilidade entre versões, índices, restrições, segurança e cobertura dos testes.
- **Responsável pela aplicação:** confirma que a versão publicada suporta o estado expandido do banco e que o *contract* não remove consumidores ativos.
- **Responsável pela operação:** valida backup, janela, permissões, observabilidade e execução controlada nos ambientes compartilhados.
- **Time:** acompanha métricas pós-migration e registra incidentes, decisões e dívida técnica.

## Checklist de aprovação

- [ ] A necessidade e o impacto foram definidos.
- [ ] O Prisma Schema foi atualizado quando necessário.
- [ ] Foi criada uma nova migration.
- [ ] Nenhuma migration aplicada foi modificada.
- [ ] O SQL gerado foi revisado.
- [ ] Foreign keys, índices, restrições e cascatas foram avaliados.
- [ ] A compatibilidade com versões anteriores foi validada.
- [ ] A migration foi testada localmente e em homologação.
- [ ] O impacto em dados existentes, duração e locks foi avaliado.
- [ ] Há plano de recuperação e backup restaurável.
- [ ] Dados sensíveis, logs e credenciais foram tratados corretamente.
- [ ] O responsável e o prazo do *contract* foram registrados, quando aplicável.
- [ ] A documentação e os ADRs necessários foram atualizados.
- [ ] O comportamento pós-deploy será acompanhado por métricas e logs.

---

[[Inicio|Home]]
