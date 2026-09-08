# Modelo de dados

Estrutura das principais entidades do sistema e como elas se relacionam. Não precisa documentar cada tabela e cada campo em detalhe: o código e o schema já são a fonte de verdade para isso. O valor aqui é o panorama.

## O que incluir

- Entidades principais e o relacionamento entre elas. Um diagrama entidade-relacionamento simplificado ajuda
- O que cada entidade representa no negócio, quando o nome não for óbvio
- Quais dados são sensíveis e exigem cuidado extra. Ver [[Segurança e gestão de segredos|Dev-Seguranca-e-gestao-de-segredos]]
- Convenções de nomenclatura e padrões adotados no schema
- Regras de retenção e o que acontece na exclusão, quando houver

## O que o schema não conta

O schema mostra a forma, não o significado. Duas coisas valem estar escritas porque não se descobrem lendo a estrutura:

Primeiro, o vocabulário: o mesmo termo costuma significar coisas diferentes para áreas diferentes, e a entidade no banco reflete uma dessas leituras. Registrar qual evita a confusão que só aparece semanas depois.

Segundo, as decisões que parecem estranhas: campo duplicado por desempenho, relacionamento que existe por razão histórica, exceção herdada de um sistema anterior. Sem contexto, alguém vai "corrigir" isso e quebrar algo. Ver [[Decisões de arquitetura (ADRs)|Dev-Decisoes-de-arquitetura-ADRs]].

## Mudança de modelo de dado

Toda mudança de schema em produção segue [[Parallel change (expand / contract)|Dev-Parallel-change-expand-contract]], para não quebrar quem depende do formato atual. Mudança estrutural relevante merece ADR.

Sob trunk-based, isso deixa de ser recomendação e vira necessidade prática: a alteração do banco e a alteração do código chegam em commits diferentes, e o sistema precisa funcionar entre os dois. Migração e código na mesma entrega, tudo de uma vez, é o padrão do fluxo anterior.

## Migração é a mudança sem volta

Desligar toggle desfaz comportamento; reverter commit desfaz código. Migração que transformou dado não desfaz nada — o estado anterior já não existe.

Por isso a preparação é diferente: ensaiar com volume realista, saber quanto tempo leva, ter o caminho de volta definido antes de executar, e preferir migração que adiciona a migração que sobrescreve. Ver [[Homologação|Dev-Homologacao]].

## Diagrama

<!-- DEFINIR: inserir o diagrama entidade-relacionamento das entidades principais -->

Prefira formato versionável em texto, pelo mesmo motivo do [[Diagrama de componentes|Dev-Diagrama-de-componentes]]: diagrama que não é revisado junto com o código desatualiza em silêncio.

---

[[Voltar: arquitetura|Dev-arquitetura]] | [[Inicio|Home]]