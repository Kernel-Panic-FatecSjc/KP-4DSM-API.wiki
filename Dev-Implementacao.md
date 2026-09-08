# Implementação

Trabalhamos em [[Trunk-based|Dev-Trunk-based]]: o código é integrado à branch principal em commits pequenos e frequentes, e não acumulado em uma branch longa até a feature terminar.

## Práticas esperadas

- [[Commits pequenos e frequentes|Dev-Commits-pequenos-e-frequentes]], cada um seguindo o [[Padrão de commit|Dev-Padrao-de-commit]]
- [[Integrar na main todo dia|Dev-Integrar-na-main-todo-dia]]. Não guardar trabalho isolado por mais de um dia
- Funcionalidade incompleta protegida por [[Feature toggles|Dev-Feature-toggles]], não por branch separada
- Mudança de contrato de dados usando [[Parallel change (expand / contract)|Dev-Parallel-change-expand-contract]], para não quebrar nada no meio do caminho
- Todo commit mantendo o [[Build auto-testável|Dev-Build-auto-testavel]] passando
- Teste escrito junto com o código, no mesmo commit ou muito perto dele

## O ritmo do dia

Puxar a main pela manhã e várias vezes ao longo do dia é o que evita descobrir a divergência só no fim. Integrar cedo, mesmo um trecho pequeno que funcione, vale mais do que esperar a mudança ficar apresentável.

Antes de empurrar, rode a suíte localmente. Ver [[Testes que rodam no pre-commit|Dev-Testes-que-rodam-no-pre-commit]]. E depois de empurrar, acompanhe o build: empurrar e sair sem verificar é como a main passa a noite vermelha. Ver [[Build quebrado é prioridade zero|Dev-Build-quebrado-e-prioridade-zero]].

## Quando travar

Impedimento não espera a próxima [[Daily|Agil-Daily]]. Se a dúvida é de escopo, pergunte ao PO; se é técnica, chame alguém do time. Meio dia parado adivinhando custa mais do que qualquer interrupção.

Se a implementação revelar que a história estava mal entendida, isso volta para conversa antes de virar código. Continuar e ajustar depois é retrabalho garantido.

## Por que isso importa

Commits pequenos e integração frequente reduzem o custo de um merge dar errado e tornam o [[Code review|Dev-Code-review]] mais rápido e mais preciso. Revisar cinquenta linhas com contexto claro é bem diferente de revisar duas mil de uma vez.

Também reduz o que se perde quando algo dá errado. Trabalho de duas horas fora da main é um contratempo; de três dias, é uma negociação.

## O que não fazer

- Guardar o commit até o código ficar bonito. Ele fica bonito na main também
- Aproveitar a mudança para refatorar o arredor. Isso é outro commit. Ver [[Gestão de dívida técnica|Dev-Gestao-de-divida-tecnica]]
- Criar branch longa "só desta vez, porque este caso é diferente". É assim que se volta ao modelo anterior
- Desabilitar teste que atrapalha em vez de entender por que ele falha

---

[[Voltar: Etapas|Dev-Etapas]] | [[Inicio|Home]]