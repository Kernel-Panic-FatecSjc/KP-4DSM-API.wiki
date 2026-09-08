# Homologação

Validação em ambiente próximo de produção, antes do deploy final. Ver [[Ambientes (dev / staging / prod)|Dev-Ambientes-dev-staging-prod]] para a definição de cada ambiente.

## Quando é necessária

Em fluxo trunk-based com feature toggles, boa parte das mudanças já pode ser validada em produção, atrás de toggle desligada para o público geral. A homologação manual dedicada fica reservada às mudanças de maior risco: alteração em fluxo de pagamento, migração de dado sensível, integração externa nova.

## Não é etapa obrigatória

Esta é a mudança mais importante em relação ao fluxo anterior. Homologação como portão fixo, pelo qual tudo passa, recria o lote que a integração diária desmontou: o código chega à main todo dia e fica esperando a janela de validação.

A pergunta certa não é "já homologou?", e sim "esta mudança justifica homologação?". Quando a resposta for não — e vai ser na maioria das vezes — o caminho é direto. Ver [[Deploy|Dev-Deploy]].

## O que validar

- Comportamento de ponta a ponta, com dados tão realistas quanto possível
- Que a [[feature toggle|Dev-Feature-toggles]] correspondente liga e desliga sem efeito colateral
- Que a mudança não quebrou nada fora do escopo da história

A homologação não substitui teste automatizado. Ela cobre o que é caro ou arriscado demais para verificar apenas em produção, não o que já deveria estar coberto por [[Testes|Dev-Testes]].

Se a homologação estiver repetindo o mesmo roteiro a cada release, esse roteiro deveria ser automatizado. Repetição manual encontra pouco e consome exatamente o tempo que faria falta na verificação do que é novo.

## Quem decide e quem valida

<!-- DEFINIR: quem decide que uma mudança precisa de homologação, e quem assina a validação -->

Decidir isso caso a caso exige que alguém tenha a atribuição. Sem dono, o padrão vira homologar tudo, por precaução, e a etapa volta a ser portão.

## Migração de dado é caso à parte

Mudança que altera dado existente merece atenção especial, porque é a única que não se resolve com revert ou com desligar toggle. O dado já foi transformado.

Vale ensaiar a migração com volume e formato realistas, verificar quanto tempo ela leva e ter definido o caminho de volta antes de executar em produção. Ver [[Modelo de dados|Dev-Modelo-de-dados]] e [[Parallel change (expand / contract)|Dev-Parallel-change-expand-contract]].

---

[[Voltar: Etapas|Dev-Etapas]] | [[Inicio|Home]]