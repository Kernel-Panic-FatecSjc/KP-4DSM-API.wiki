# Da história ao commit

O elo mais mecânico e mais fácil de garantir: todo commit relacionado a uma história inclui o ID dela na mensagem, conforme o [[Padrão de commit|Dev-Padrao-de-commit]].

## Como manter o elo

- ID da história (veja [[Padrão de ID de história|Rastreabilidade-Padrao-de-ID-de-historia]]) presente em cada commit relacionado
- Em trunk-based, uma história vira vários [[Commits pequenos e frequentes|Dev-Commits-pequenos-e-frequentes]] — todos referenciam a mesma história
- Se um commit não se relaciona a nenhuma história (ex.: ajuste puramente técnico incidental), isso é uma decisão consciente, não um esquecimento

## Automatizando

Esse elo é o mais fácil de automatizar/validar — veja [[Referência ao ticket no commit e no PR|Rastreabilidade-Referencia-ao-ticket-no-commit-e-no-PR]] para como o time faz isso sem depender de disciplina manual.

---

[[Voltar: Cadeia de rastreabilidade|Rastreabilidade-Cadeia-de-rastreabilidade]] | [[Inicio|Home]]
