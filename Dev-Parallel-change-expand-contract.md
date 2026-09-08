# Parallel change (expand / contract)

Técnica para mudar um contrato — formato de dado, assinatura de função, schema de banco — em etapas seguras, sem quebrar quem ainda depende do formato antigo.

## As três etapas

1. **Expand**: adiciona o novo formato ao lado do antigo, sem remover nada. Os dois convivem.
2. **Migrate**: atualiza os consumidores, um a um, para o novo formato. Cada mudança é um commit pequeno e seguro.
3. **Contract**: depois que nada mais depende do formato antigo, remove-o.

## Por que isso importa em trunk-based

Sem a técnica, mudar um contrato exigiria alterar todos os consumidores no mesmo commit. É exatamente o tipo de mudança grande e arriscada que [[Commits pequenos e frequentes|Dev-Commits-pequenos-e-frequentes]] evita.

Também é o que torna possível separar a migração do banco da alteração do código: entre um commit e outro existe necessariamente um intervalo em que os dois formatos precisam funcionar. Ver [[Modelo de dados|Dev-Modelo-de-dados]].

## Exemplo

Renomear um campo `nome` para `nome_completo`:

1. Adicionar `nome_completo`, mantendo `nome` (expand)
2. Fazer a escrita alimentar os dois campos, e migrar as leituras uma a uma (migrate)
3. Remover `nome` quando nada mais o usar (contract)

O detalhe que costuma passar batido é a escrita dupla durante a fase 2. Enquanto houver consumidores nos dois formatos, os dois precisam estar corretos — senão quem ainda lê o campo antigo passa a ver dado desatualizado.

## O contract é a etapa que não acontece

Expand e migrate resolvem o problema imediato; a partir daí o sistema funciona, e a pressão para terminar desaparece. O resultado é um contrato duplicado permanente, com dois caminhos para a mesma informação e nenhuma indicação de qual é o correto.

Trate o contract como parte da mesma entrega: com responsável, prazo e item registrado. Ver [[Gestão de dívida técnica|Dev-Gestao-de-divida-tecnica]].

## Como saber que dá para contrair

Antes de remover, é preciso ter certeza de que ninguém mais usa o formato antigo. Busca no código resolve para consumidores internos; para os externos, ou para acesso dinâmico, não basta.

O caminho é instrumentar: registrar cada uso do campo antigo e observar por tempo suficiente para cobrir os casos raros — fechamento de mês, integração que roda semanalmente, cliente que atualiza devagar. Ver [[Observabilidade e logs|Dev-Observabilidade-e-logs]].

## Quando o consumidor é externo

Se o contrato é público, o cronograma deixa de ser só do time. A fase de convivência dura o que for necessário para os consumidores migrarem, e isso precisa ser comunicado com antecedência. Ver [[Integrações externas|Dev-Integracoes-externas]].

Nesses casos, o contract pode levar meses. O que não muda é a necessidade de ter uma data e alguém responsável por ela.

---

[[Voltar: Trunk-based|Dev-Trunk-based]] | [[Inicio|Home]]