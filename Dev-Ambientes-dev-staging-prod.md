# Ambientes (dev / staging / prod)

| Ambiente | Propósito | Quem usa |
|---|---|---|
| Dev/local | Desenvolvimento e teste individual. Ver [[Setup do ambiente local\|Onboarding-Setup-do-ambiente-local]] | Cada dev na própria máquina |
| Staging/homologação | Validação próxima de produção antes de mudanças de maior risco | Time e QA. Ver [[Homologação\|Dev-Homologacao]] |
| Produção | Ambiente real, usado por usuários de verdade | Todo mundo depende de ele estar saudável |

## Como um commit chega a cada ambiente

Todo commit que passa no [[Pipeline CI/CD|Dev-Pipeline-CI-CD]] é candidato a produção. Não existe promoção manual demorada entre ambientes no fluxo comum: staging é usado pontualmente, não como etapa obrigatória de todo commit.

Isso só funciona porque o que ainda não deve ficar visível é controlado por [[feature toggle|Dev-Trunk-based-Feature-toggles]], e não pela ausência do código em produção. Deploy e liberação são coisas separadas.

## Regra prática

Nenhum ambiente de staging deve divergir tanto de produção a ponto de passar nele não significar nada. Se staging usa dados, configuração ou infraestrutura muito diferentes, ele deixa de ser sinal confiável.

Divergências comuns que corroem a confiança: volume de dados muito menor, integrações externas apontando para simuladores, credenciais e permissões diferentes, versões de dependência desatualizadas. Quando alguém disser "no staging funcionou", vale saber quais dessas diferenças estavam em jogo.

## Staging não é fila de espera

O risco do staging é virar o lugar onde o lote volta a se formar. Se todo commit espera acumular ali antes de ir para produção, a integração diária resolveu metade do problema e criou uma represa depois dela.

Use staging para o que ele resolve: validar mudança de maior risco, testar migração de dados, verificar comportamento que depende de infraestrutura. Para o fluxo comum, o caminho é direto.

## Configuração e dados

<!-- DEFINIR: como a configuração difere entre ambientes, e quem tem acesso a quê -->

Dado de produção não é copiado para outros ambientes sem tratamento. Ver [[Segurança e gestão de segredos|Dev-Seguranca-e-gestao-de-segredos]].

---

[[Voltar: Processos|Dev-Processos]] | [[Inicio|Home]]