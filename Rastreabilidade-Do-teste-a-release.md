# Do teste à release

O último elo: saber exatamente quando e como uma mudança testada chegou a ficar visível para o usuário.

## Particularidade em trunk-based

Como [[Deploy|Dev-Deploy]] e release são desacoplados (o código pode estar em produção, atrás de uma [[Feature toggle|Dev-Feature-toggles]] desligada, antes de ser liberado), esse elo precisa registrar duas datas diferentes: quando o código foi implantado e quando a toggle foi ligada para os usuários. Veja [[Feature toggle vinculada ao requisito|Rastreabilidade-Feature-toggle-vinculada-ao-requisito]].

## Por que importa

Sem esse elo, "quando isso foi ao ar" vira uma pergunta surpreendentemente difícil de responder — essencial para [[Changelog e release notes rastreáveis|Rastreabilidade-Changelog-e-release-notes-rastreaveis]] e para reconstruir a linha do tempo numa [[Investigação de incidente|Rastreabilidade-Investigacao-de-incidente]].

---

[[Voltar: Cadeia de rastreabilidade|Rastreabilidade-Cadeia-de-rastreabilidade]] | [[Inicio|Home]]
