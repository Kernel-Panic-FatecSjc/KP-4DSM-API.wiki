# Release branch: se e quando usar

Em trunk-based, o padrão é fazer deploy direto a partir da trunk, sem branch de release. Existem, porém, cenários legítimos em que uma branch criada no momento do corte faz sentido.

## Quando considerar

- O produto mantém mais de uma versão em produção ao mesmo tempo, como biblioteca distribuída ou aplicativo cujos usuários não atualizam na hora
- É preciso corrigir uma versão já em produção sem levar junto o que avançou na trunk depois dela
- Existe exigência regulatória ou contratual de versão congelada e auditável

## Quando não é necessária

Se o produto é um serviço com uma única versão em produção, provavelmente não é preciso. O que a release branch resolveria — separar o que vai ao ar do que ainda não deve ir — é resolvido por [[Feature toggles|Dev-Feature-toggles]] sem criar linha paralela de código.

## Como usar sem reintroduzir os problemas de feature branch

- A branch é curta e existe apenas para estabilizar ou corrigir aquela versão. Não recebe desenvolvimento novo
- Correção feita nela volta para a trunk imediatamente
- Ela nasce da trunk no momento do corte, e não é uma linha antiga que a trunk vai alcançar depois

## Corrija na trunk primeiro

A ordem importa: corrija na trunk e leve a correção para a release branch, não o contrário.

Fazendo ao contrário, é fácil esquecer de trazer de volta, e o bug reaparece na versão seguinte — quando alguém já o tinha dado como resolvido. Quando a correção nasce na trunk, o pior caso é uma versão publicada continuar com o problema, o que é visível; o caso inverso é silencioso.

## Toda release branch tem fim

Defina desde o corte por quanto tempo aquela versão será mantida. Sem prazo, elas acumulam, e cada uma passa a exigir correção própria de segurança e de bug.

Manter três versões vivas significa aplicar cada correção crítica três vezes, testar três vezes e publicar três vezes. É trabalho real, e precisa ser considerado ao decidir quantas versões suportar.

## O que não fazer

Não use release branch como substituto de [[Feature toggles|Dev-Feature-toggles]] para segurar funcionalidade incompleta. Isso reintroduz exatamente os problemas descritos em [[Por que saímos de feature branch|Dev-Por-que-saimos-de-feature-branch]].

Também não use como janela de estabilização: cortar a branch e passar duas semanas caçando bug nela é o modelo antigo com outro nome. Se a trunk não está estável o bastante para virar release, o problema é a trunk. Ver [[Regras da main|Dev-Regras-da-main]].

---

[[Voltar: Trunk-based|Dev-Trunk-based]] | [[Inicio|Home]]