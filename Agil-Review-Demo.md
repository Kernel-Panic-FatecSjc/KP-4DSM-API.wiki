# Review / Demo

Momento em que o time mostra o que foi entregue no ciclo para os [[Stakeholders|Agil-Stakeholders]] e coleta feedback real, com o sistema funcionando, não com slides.

## O que acontece

1. O Dev Team demonstra cada história concluída, de preferência em ambiente real e não em localhost
2. Os stakeholders dão feedback direto
3. O PO decide, junto ao time, se cada item entregue atende ao que foi combinado
4. O que não ficou pronto volta para o backlog. Não existe item quase pronto contando como entregue

## Não é aprovação de escopo

A review coleta feedback, ela não é o lugar de negociar o que entra no próximo ciclo. Pedido que surge durante a demonstração é anotado e vai para o backlog, onde disputa prioridade como qualquer outro. Ver [[Priorização do backlog|Agil-Priorizacao-do-backlog]].

Sem essa fronteira, a reunião vira planning informal com plateia, e a ordem do backlog passa a ser definida por quem esteve presente naquele dia.

## Demonstrar o que funciona, não o que impressiona

Mostrar o caminho feliz ensaiado desperdiça a única oportunidade de ter usuário e software na mesma sala. Vale mais deixar o stakeholder usar, ou pelo menos demonstrar os casos de borda que geraram dúvida durante o ciclo.

Se algo deu errado no ciclo, dizer também. Review que só mostra sucesso perde credibilidade no primeiro problema que aparece depois em produção.

## Sob trunk-based

Boa parte do que se demonstra já está em produção quando a review acontece, porque o código foi integrado e liberado ao longo do ciclo. Isso não esvazia a reunião: ela deixa de ser o portão de entrega e passa a ser o momento de conversa sobre o que foi entregue.

Funcionalidade ainda atrás de [[feature toggle|Dev-Trunk-based-Feature-toggles]] pode ser demonstrada com a toggle ligada em ambiente controlado. Deixe claro para os stakeholders o que já está no ar e o que ainda está desligado, senão a expectativa sobre disponibilidade sai errada da reunião.

## Por que importa

É o principal ponto de validação de que o time está construindo a coisa certa, e não apenas construindo certo. Alimenta diretamente o próximo [[Grooming de requisitos|Agil-Grooming-de-requisitos]].

---

[[Voltar: Cerimônias|Agil-Cerimonias]] | [[Inicio|Home]]