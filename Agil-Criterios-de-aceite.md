# Critérios de aceite

Definem, de forma objetiva, quando uma história está funcionalmente pronta. São o contrato entre PO, Dev Team e QA sobre o comportamento esperado.

## Formato

```
Dado [contexto ou estado inicial]
Quando [ação realizada]
Então [resultado esperado]
```

Uma história costuma ter mais de um critério, cobrindo o caminho principal e os casos de borda relevantes. Se a lista passar de seis ou sete, provavelmente a história precisa ser fatiada. Ver [[Como fatiar uma história grande|Agil-Como-fatiar-uma-historia-grande]].

## Boas práticas

- Escreva em termos de comportamento observável, não de implementação interna
- Cada critério precisa ser verificável por um teste, manual ou automatizado
- Evite o que depende de interpretação: em vez de "deve ser rápido", escreva "deve responder em até 2s"
- Um critério por comportamento. Se aparecer um "e também" no Então, provavelmente são dois
- Critérios não substituem regra de negócio geral. Ver [[Regras de negócio vs. critério de aceite|Agil-Regras-de-negocio-vs-criterio-de-aceite]]

## Exemplo

```
Dado que o carrinho tem itens que somam R$ 150,00
Quando o cliente aplica o cupom PRIMEIRACOMPRA
Então o total exibido passa a ser R$ 135,00

Dado que o carrinho tem itens que somam R$ 40,00
Quando o cliente aplica o cupom PRIMEIRACOMPRA
Então o cupom é recusado com a mensagem de valor mínimo de R$ 50,00
```

O segundo critério é tão importante quanto o primeiro. Caso de borda que não foi escrito vira decisão tomada por quem implementa, às pressas, sem consultar ninguém.

## Identificação e rastreabilidade

Numere os critérios dentro da história, por exemplo `CA-01`, `CA-02`. O número é o que permite o teste automatizado apontar para o critério que verifica e o relatório de testes virar evidência de cobertura de requisito sem trabalho manual. Ver [[Rastreabilidade de requisitos|Rastreabilidade-de-requisitos]].

Critérios bem escritos são a base para a [[Estratégia de testes automatizados|Dev-Estrategia-de-testes-automatizados]] e para a [[Definition of Done|Agil-Definition-of-Done]].

---

[[Voltar: Fluxo agil|Agil-Fluxo-agil]] | [[Inicio|Home]]