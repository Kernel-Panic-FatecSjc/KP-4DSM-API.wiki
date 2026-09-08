# Regras de negócio vs. critério de aceite

Os dois são confundidos com frequência, mas respondem perguntas diferentes.

| | Regra de negócio | Critério de aceite |
|---|---|---|
| Pergunta que responde | Como o negócio funciona, em geral | Como saber se **esta história** está pronta |
| Escopo | Vale para o sistema todo, em várias histórias | Vale só para a história em questão |
| Onde vive | Documentação de domínio; ADR quando afeta arquitetura | Dentro da própria história |
| Tempo de vida | Dura enquanto o negócio funcionar assim | Termina quando a história é entregue |
| Exemplo | "Todo pedido acima de X precisa de aprovação extra" | "Dado um pedido de valor X, quando o usuário confirma, então o sistema exibe a tela de aprovação extra" |

## Por que separar importa

Regra de negócio que vaza para dentro de cada critério de aceite fica inconsistente com o tempo, porque cada história registra a regra com uma redação um pouco diferente. Quando o negócio muda o valor de X, ninguém sabe quantos lugares precisam ser atualizados, nem qual versão é a correta.

Prefira referenciar a regra por link ou ID, e use o critério de aceite apenas para descrever o comportamento específico daquela história.

## Como aplicar na prática

O critério de aceite pode citar a regra sem reescrevê-la:

Dado um pedido que se enquadra na RN-07 (aprovação por valor)
Quando o usuário confirma o pedido
Então o sistema exibe a tela de aprovação extra


Assim o comportamento fica testável, a regra continua tendo uma fonte única, e a mudança de valor não exige revisitar histórias antigas.

## Teste rápido

Pergunte: isso continua verdadeiro depois que a história for entregue?

Se sim, é regra de negócio, e o lugar dela é na documentação de domínio. Se é uma afirmação sobre o que esta entrega específica precisa fazer, é critério de aceite.

## Rastreabilidade

Regra de negócio com identificador próprio é o que permite responder "onde este comportamento está implementado?" sem varrer o código. A cadeia vai da regra às histórias que a implementam, e delas aos testes que a verificam. Ver [[Rastreabilidade de requisitos|Rastreabilidade-de-requisitos]].

<!-- DEFINIR: onde as regras de negócio ficam documentadas, e qual o padrão de ID? -->

---

[[Voltar: Escrita de história de usuário|Agil-Escrita-de-historia-de-usuario]] | [[Inicio|Home]]