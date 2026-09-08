# Quando ainda cabe uma branch curta

Trunk-based não significa proibir branch. Significa que branch de feature de vida longa não é o padrão. Uma branch de poucas horas, quase nunca mais de um dia, continua tendo uso legítimo.

## Casos aceitáveis

- Um commit único ainda sendo ajustado antes de abrir o PR
- Experimentação rápida que talvez nem vire commit
- Hotfix que precisa de isolamento momentâneo antes de revisão urgente. Ver [[Gestão de bugs e hotfix|Dev-Gestao-de-bugs-e-hotfix]]
- Mudança sem passo intermediário seguro, em que nenhum estado parcial pode ir para a main

## O que caracteriza uso incorreto

Se a branch:

- Vive mais de um dia
- Acumula mais de um commit logicamente distinto
- Está esperando outra coisa terminar antes de poder integrar

Então ela deixou de ser curta e virou feature branch disfarçada, com todos os problemas descritos em [[Por que saímos de feature branch|Dev-Por-que-saimos-de-feature-branch]].

## Antes de criar, verifique se há alternativa

Boa parte dos casos que parecem exigir branch tem saída dentro da main:

- Comportamento incompleto, mas integrável: [[Feature toggles|Dev-Feature-toggles]]
- Substituição demorada de componente: [[Branch by abstraction|Dev-Branch-by-abstraction]]
- Mudança de contrato: [[Parallel change (expand / contract)|Dev-Parallel-change-expand-contract]]
- Código pronto que não deve ficar acessível ainda: [[Keystone interface|Dev-Keystone-interface]]

A branch é a última opção, não a primeira. Se ela for o reflexo automático, o modelo antigo continua em vigor com outro nome.

## Se a branch for necessária, mantenha-a próxima

Puxe a main para dentro dela pelo menos uma vez por dia. Branch curta que não acompanha a main acumula a mesma divergência de uma branch longa, só que em menos tempo.

Vale também combinar um prazo ao criá-la. Prazo declarado é o que permite perceber quando ele venceu.

## Exceção precisa ser visível

O risco não é a branch pontual, é o acúmulo silencioso de exceções. Uma por semana, sempre justificada, e em dois meses o time voltou ao fluxo anterior sem ter decidido nada.

Se as exceções estiverem se repetindo, o assunto é da [[Retrospectiva|Agil-Retrospectiva]]. Costuma haver uma causa comum: fatiamento difícil em determinada área, ausência de toggle, ou um pré-requisito técnico que ficou pelo caminho. Ver [[Pré-requisitos técnicos|Dev-Pre-requisitos-tecnicos]].

---

[[Voltar: Trunk-based|Dev-Trunk-based]] | [[Inicio|Home]]