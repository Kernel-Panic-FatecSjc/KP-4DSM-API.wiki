# Análise e design técnico

Antes de escrever código, vale gastar alguns minutos entendendo o impacto da mudança no sistema existente. Para histórias pequenas isso é mental; para as de impacto maior, vale registrar.

## Perguntas úteis antes de implementar

- A mudança toca algum ponto já mapeado em [[Decisões de arquitetura (ADRs)|Dev-Decisoes-de-arquitetura-ADRs]]?
- Há [[Modelo de dados|Dev-Modelo-de-dados]] ou [[Integrações externas|Dev-Integracoes-externas]] envolvidos que exijam cuidado extra?
- Existe algo semelhante já implementado no sistema, que deveria servir de padrão?
- Alguém mais está mexendo nessa área agora? Ver [[Daily|Agil-Daily]]
- Como esta mudança volta atrás, se der errado?

## Como isso chega na trunk

Sob trunk-based, o design técnico responde a uma pergunta a mais: qual a sequência de commits pequenos que leva do estado atual ao desejado, mantendo a main funcionando em cada passo.

As opções usuais:

- **Commit direto**, quando a mudança é pequena e não quebra nada em nenhum passo intermediário
- **[[Feature toggle|Dev-Trunk-based-Feature-toggles]]**, quando o comportamento novo precisa ficar desligado até estar completo
- **[[Branch by abstraction|Dev-Trunk-based-Branch-by-abstraction]]**, quando a substituição de um componente leva vários dias e as duas implementações precisam coexistir
- **[[Parallel change|Dev-Trunk-based-Parallel-change]]**, quando o que muda é um contrato consumido por outros: expandir, migrar consumidores, contrair

Escolher essa estratégia é parte do design, não detalhe de implementação. Decidir depois costuma resultar em código que fica dias fora da main esperando ficar apresentável.

## Quando registrar formalmente

Decisão técnica de impacto amplo — nova dependência, mudança de padrão, escolha entre abordagens concorrentes — merece um ADR. Ver [[Decisões de arquitetura (ADRs)|Dev-Decisoes-de-arquitetura-ADRs]]. Decisão local, contida em uma função ou módulo, não precisa desse formalismo.

## Análise não é fase

Esta etapa não é um portão com entregável próprio. Se a análise virar documento que precisa ser aprovado antes de começar, o fluxo volta a ser sequencial, e boa parte do que se descobriria escrevendo código fica para depois.

O sinal de excesso é gastar mais tempo desenhando a solução do que a implementação levaria. Quando a dúvida for grande demais para resolver no papel, um spike curto responde melhor que mais análise. Ver [[Como fatiar uma história grande|Agil-Como-fatiar-uma-historia-grande]].

---

[[Voltar: Etapas|Dev-Etapas]] | [[Inicio|Home]]