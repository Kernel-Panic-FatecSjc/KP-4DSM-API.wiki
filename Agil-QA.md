# QA

Responsável pela estratégia de qualidade do time. O papel não é achar bugs no fim, é fazer com que qualidade faça parte do processo desde o começo.

## Responsabilidades

- Ajudar a definir critérios de aceite testáveis, junto com o PO e o Dev Team
- Levantar caso de borda no refinamento, quando ainda é barato tratá-lo
- Definir e manter a [[Estratégia de testes automatizados|Dev-Estrategia-de-testes-automatizados]]
- Garantir que a [[Definition of Done|Agil-Definition-of-Done]] inclua critérios reais de qualidade
- Participar da [[Homologação|Dev-Homologacao]] antes de releases mais sensíveis
- Investigar causa raiz junto com o time. Ver [[Gestão de bugs e hotfix|Dev-Gestao-de-bugs-e-hotfix]]
- Cobrir o que a automação não cobre: exploração, usabilidade, comportamento inesperado

## Qualidade é responsabilidade de todos

Em um fluxo trunk-based, o QA não é um portão único no fim do pipeline. A maior parte da qualidade vem dos próprios devs, com testes automatizados rodando a cada commit. O papel do QA é desenhar essa rede de proteção, não ser o único ponto de checagem manual.

Isso não dilui a responsabilidade, redistribui. "Qualidade é de todos" só funciona quando alguém responde pela estratégia; sem isso, vira ninguém responder por ela.

## O que muda sob trunk-based

O trabalho se desloca para antes. Não existe mais uma janela em que a funcionalidade está completa numa branch e aguarda validação: o código entra na main aos poucos, muitas vezes atrás de [[feature toggle|Dev-Trunk-based-Feature-toggles]], e a funcionalidade só existe inteira quando a toggle é ligada.

Consequências práticas:

- Validar comportamento com a toggle ligada em ambiente controlado, antes de ligá-la em produção
- Contribuir com teste automatizado, em vez de manter uma suíte manual paralela que só roda no fim
- Tratar teste manual como investigação, não como repetição de roteiro. O que é repetível vira automação
- Acompanhar o que entra na main diariamente, em vez de receber um pacote pronto no fim do ciclo

## Teste manual não desaparece

Automação cobre o que se sabe verificar. Exploração cobre o que ninguém pensou em perguntar, e é aí que aparecem os problemas de fluxo, de clareza e de combinação improvável. As duas coisas convivem; o que não deve sobreviver é o roteiro manual repetido a cada release, que consome tempo e encontra pouco.

---

[[Voltar: Papéis e responsabilidades|Agil-Papeis-e-responsabilidades]] | [[Inicio|Home]]