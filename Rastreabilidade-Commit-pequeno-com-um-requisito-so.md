# Commit pequeno com um requisito só

Assim como um commit deve fazer uma coisa só (veja [[Commits pequenos e frequentes|Dev-Commits-pequenos-e-frequentes]]), ele deveria, na maioria dos casos, se relacionar a um único requisito/história.

## Por que isso ajuda a rastreabilidade

Um commit que mistura duas histórias diferentes quebra a granularidade da [[Cadeia de rastreabilidade|Rastreabilidade-Cadeia-de-rastreabilidade]] — fica impossível saber, só olhando o commit, qual mudança pertence a qual requisito. Isso prejudica diretamente uma [[Análise de impacto de mudança|Rastreabilidade-Analise-de-impacto-de-mudanca]] futura.

## Exceção aceitável

Ajuste puramente incidental descoberto no meio do trabalho (ex.: corrigir um typo em um comentário próximo) pode ir no mesmo commit sem quebrar essa regra — o critério é: a mudança extra é trivial o suficiente para não precisar de rastreabilidade própria.

---

[[Voltar: Rastreabilidade sob trunk-based|Rastreabilidade-Rastreabilidade-sob-trunk-based]] | [[Inicio|Home]]
