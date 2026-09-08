# Referência ao ticket no commit e no PR

O elo mais barato de automatizar: verificar que todo commit/PR referencia um ID válido, em vez de confiar que cada pessoa vai lembrar de fazer isso manualmente.

## Como automatizar

- Hook de commit (local ou no [[Pipeline CI/CD|Dev-Pipeline-CI-CD]]) que rejeita mensagens sem um ID no formato esperado, veja [[Padrão de commit|Dev-Padrao-de-commit]]
- Template de PR com campo obrigatório para o ID da história
- Validação automática de que o ID referenciado existe de fato no board, não é só um número qualquer digitado

## Por que vale o esforço de configurar isso

Uma vez automatizado, esse elo da [[Cadeia de rastreabilidade|Rastreabilidade-Cadeia-de-rastreabilidade]] deixa de depender de lembrança individual — passa a ser garantido estruturalmente, do mesmo jeito que o [[Build auto-testável|Dev-Build-auto-testavel]] garante qualidade sem depender de alguém lembrar de rodar teste manualmente.

---

[[Voltar: Ferramentas e automação|Rastreabilidade-Ferramentas-e-automacao]] | [[Inicio|Home]]
