# Changelog e release notes rastreáveis

Um changelog gerado a partir de commits/PRs com [[Padrão de commit|Dev-Padrao-de-commit]] consistente pode ser (parcialmente) automatizado — cada entrada do changelog aponta de volta para o requisito ou história que a originou.

## Como estruturar

- Cada entrada de release note referencia o ID da história/requisito, não só descreve o que mudou em texto livre
- Gerado automaticamente a partir dos commits/PRs integrados desde a última release, filtrando por tipo (ex.: só `feat` e `fix` aparecem nas notas visíveis ao usuário)
- Mudanças atrás de [[Feature toggle|Dev-Feature-toggles]] ainda desligada não entram nas release notes até serem efetivamente liberadas — veja [[Do teste à release|Rastreabilidade-Do-teste-a-release]]

## Por que importa

Além de comunicar ao usuário o que mudou, um changelog rastreável é a forma mais rápida de reconstruir "o que foi ao ar entre a data X e a data Y" — útil tanto para [[Auditoria e conformidade|Rastreabilidade-Auditoria-e-conformidade]] quanto para uma [[Investigação de incidente|Rastreabilidade-Investigacao-de-incidente]].

---

[[Voltar: Ferramentas e automação|Rastreabilidade-Ferramentas-e-automacao]] | [[Inicio|Home]]
