# Banco de dados

Estrutura das principais entidades do sistema, como elas se relacionam e como o schema evolui sem quebrar produção. Não é preciso documentar cada tabela e cada campo em detalhe: o código e o schema já são a fonte de verdade para isso. O valor aqui é o panorama e o contexto.

## Modelo de dados

O que vale registrar:

- Entidades principais e o relacionamento entre elas — um diagrama entidade-relacionamento simplificado ajuda
- O que cada entidade representa no negócio, quando o nome não for óbvio
- Quais dados são sensíveis e exigem cuidado extra — ver [[Entrega contínua e deploy|Entrega-continua-e-deploy]]
- Convenções de nomenclatura e padrões adotados no schema
- Regras de retenção e o que acontece na exclusão, quando houver

<!-- DEFINIR: inserir o diagrama entidade-relacionamento das entidades principais -->

Prefira formato versionável em texto, pelo mesmo motivo do diagrama de componentes em [[Arquitetura|Arquitetura]]: diagrama que não é revisado junto com o código desatualiza em silêncio.

### O que o schema não conta

O schema mostra a forma, não o significado. Duas coisas valem estar escritas porque não se descobrem lendo a estrutura.

Primeiro, o vocabulário: o mesmo termo costuma significar coisas diferentes para áreas diferentes, e a entidade no banco reflete uma dessas leituras. Registrar qual evita a confusão que só aparece semanas depois.

Segundo, as decisões que parecem estranhas: campo duplicado por desempenho, relacionamento que existe por razão histórica, exceção herdada de um sistema anterior. Sem contexto, alguém vai "corrigir" isso e quebrar algo. Mudança estrutural relevante merece um ADR — ver [[Arquitetura|Arquitetura]].

## Mudança de schema: expand / contract

Toda mudança de contrato de dado em produção segue *parallel change*, em três etapas:

1. **Expand** — adiciona o novo formato ao lado do antigo, sem remover nada. Os dois convivem.
2. **Migrate** — atualiza os consumidores, um a um, para o novo formato. Cada mudança é um commit pequeno e seguro.
3. **Contract** — depois que nada mais depende do formato antigo, remove-o.

Exemplo, renomear `nome` para `nome_completo`: adicionar `nome_completo` mantendo `nome`; fazer a escrita alimentar os dois campos e migrar as leituras uma a uma; remover `nome` quando nada mais o usar.

O detalhe que costuma passar batido é a escrita dupla durante a fase 2. Enquanto houver consumidores nos dois formatos, os dois precisam estar corretos — senão quem ainda lê o campo antigo passa a ver dado desatualizado.

### Por que isso é obrigatório sob trunk-based

Sem a técnica, mudar um contrato exigiria alterar todos os consumidores no mesmo commit — exatamente o tipo de mudança grande e arriscada que a [[Integração contínua|Integracao-continua]] evita.

É também o que torna possível separar a migração do banco da alteração do código: entre um commit e outro existe necessariamente um intervalo em que os dois formatos precisam funcionar. Migração e código na mesma entrega, tudo de uma vez, é o padrão do fluxo anterior.

### O contract é a etapa que não acontece

Expand e migrate resolvem o problema imediato; a partir daí o sistema funciona, e a pressão para terminar desaparece. O resultado é um contrato duplicado permanente, com dois caminhos para a mesma informação e nenhuma indicação de qual é o correto.

Trate o contract como parte da mesma entrega: com responsável, prazo e item registrado na dívida técnica — ver [[Processos da equipe|Processos-da-equipe]].

### Como saber que dá para contrair

Antes de remover, é preciso ter certeza de que ninguém mais usa o formato antigo. Busca no código resolve para consumidores internos; para os externos, ou para acesso dinâmico, não basta.

O caminho é instrumentar: registrar cada uso do campo antigo e observar por tempo suficiente para cobrir os casos raros — fechamento de mês, integração que roda semanalmente, cliente que atualiza devagar. Ver [[Monitoramento e observabilidade|Monitoramento-e-observabilidade]].

Se o contrato é público, o cronograma deixa de ser só do time: a fase de convivência dura o que for necessário para os consumidores migrarem, e isso precisa ser comunicado com antecedência. Nesses casos o contract pode levar meses. O que não muda é a necessidade de ter uma data e alguém responsável por ela.

## Migração é a mudança sem volta

Desligar toggle desfaz comportamento; reverter commit desfaz código. Migração que transformou dado não desfaz nada — o estado anterior já não existe.

Por isso a preparação é diferente:

- Ensaiar com volume realista, em ambiente próximo do de produção
- Saber quanto tempo leva, e se a operação bloqueia leitura ou escrita
- Ter o caminho de volta definido **antes** de executar
- Preferir migração que adiciona a migração que sobrescreve
- Garantir backup verificado — backup que nunca foi restaurado não é backup

<!-- DEFINIR: como as migrações são versionadas e aplicadas (ferramenta, ordem, quem executa em produção) -->

## Dados sensíveis

Marque no modelo o que é dado pessoal ou sensível e registre o tratamento esperado: quem pode ler, o que não pode sair em log, o que precisa ser mascarado em ambiente de teste e qual a regra de retenção.

Ambiente de desenvolvimento e homologação com cópia crua de produção é o vazamento mais comum e o mais fácil de evitar. Ver [[Entrega contínua e deploy|Entrega-continua-e-deploy]] e [[Monitoramento e observabilidade|Monitoramento-e-observabilidade]].

---

[[Inicio|Home]]
