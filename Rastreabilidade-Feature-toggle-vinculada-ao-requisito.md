# Feature toggle vinculada ao requisito

Toda [[Feature toggle|Dev-Feature-toggles]] deveria ser rastreável até o requisito que a originou — sem isso, ninguém sabe depois por que ela existe ou se ainda é necessária.

## O que registrar por toggle

- Nome da toggle e o ID do requisito/história que ela esconde
- Data de criação e, se aplicável, data planejada de remoção
- Status atual (desligada, parcialmente ligada, 100% ligada)

## Por que isso evita um problema comum

Sem esse vínculo, toggles esquecidas viram [[Gestão de dívida técnica|Dev-Gestao-de-divida-tecnica]] invisível — ninguém lembra por que existem, e por segurança ninguém remove. Vincular a toggle ao requisito também completa o elo [[Do teste à release|Rastreabilidade-Do-teste-a-release]], permitindo saber exatamente quando o comportamento ficou visível para o usuário.

---

[[Voltar: Rastreabilidade sob trunk-based|Rastreabilidade-Rastreabilidade-sob-trunk-based]] | [[Inicio|Home]]
