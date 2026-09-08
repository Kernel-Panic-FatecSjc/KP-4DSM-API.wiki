# Análise de impacto de mudança

Antes de mudar um requisito ou uma regra de negócio existente, é preciso saber tudo que depende dela — sem isso, a mudança vira um tiro no escuro.

## O que a rastreabilidade permite responder

- Quais histórias, commits e testes existem por causa deste requisito específico?
- Se eu mudar essa regra, quais partes do sistema (e quais times) são afetados?
- Essa funcionalidade ainda é usada, ou é código órfão que sobrou de um requisito antigo? Veja [[Requisito órfão e código órfão|Rastreabilidade-Requisito-orfao-e-codigo-orfao]]

## Como isso acontece na prática

Depende da cadeia estar íntegra: requisito → história → commit → PR → teste (veja [[Cadeia de rastreabilidade|Rastreabilidade-Cadeia-de-rastreabilidade]]). Com essa cadeia navegável, dá para partir de um requisito e encontrar todo o código relacionado — ou partir de um trecho de código e entender por que ele existe.

---

[[Voltar: Por que rastrear|Rastreabilidade-Por-que-rastrear]] | [[Inicio|Home]]
