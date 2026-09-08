# Definition of Done

Checklist que define quando uma história está de fato pronta. Não "código escrito", mas entregue com qualidade e em produção, ou pronta para ir a qualquer momento.

## Critérios (WIP)

- [ ] Todos os [[Critérios de aceite|Agil-Criterios-de-aceite]] atendidos
- [ ] Código integrado à trunk, sem branch pendente. Ver [[Trunk-based|Dev-Trunk-based]]
- [ ] Código revisado. Ver [[Code review|Dev-Code-review]]
- [ ] Testes automatizados cobrindo o comportamento, conforme [[Estratégia de testes automatizados|Dev-Estrategia-de-testes-automatizados]]
- [ ] Pipeline de CI passando na main. Ver [[Pipeline CI/CD|Dev-Pipeline-CI-CD]]
- [ ] Se houve feature toggle, ela está registrada com responsável e prazo. Ver [[Feature toggles|Dev-Trunk-based-Feature-toggles]]
- [ ] Rastreabilidade registrada: história vinculada ao requisito, commits referenciando a história. Ver [[Rastreabilidade de requisitos|Rastreabilidade-de-requisitos]]
- [ ] Validada por quem foi definido como responsável pelo aceite
- [ ] Sem degradação perceptível em erros ou métricas após o deploy. Ver [[Observabilidade e logs|Dev-Observabilidade-e-logs]]
- [ ] Documentação relevante atualizada: wiki, ADR, changelog
- [ ] Demonstrável na [[Review / Demo|Agil-Review-Demo]]

## O que "pronto" significa sob trunk-based

A definição muda em relação ao fluxo de feature branch. Antes, "pronto" costumava significar PR aberto e aguardando merge. Agora significa integrado na main, com o build verde e o comportamento acessível, mesmo que ainda desligado por toggle.

Código que está na main atrás de uma toggle desligada pode contar como pronto, desde que o comportamento tenha sido validado com a toggle ligada em algum ambiente. Se ninguém nunca viu a funcionalidade funcionando, ela não está pronta, está apenas integrada.

## Diferença para Definition of Ready

A [[Definition of Ready|Agil-Definition-of-Ready]] é o portão de entrada no ciclo; a Definition of Done é o portão de saída. Uma história pode estar Ready e ainda assim não passar no Done, se algo foi descoberto durante a implementação. Nesse caso ela volta para refinamento antes de ser considerada concluída.

## A lista não é decorativa

Item que o time sistematicamente ignora deve sair da lista ou voltar a ser cumprido. Uma DoD que todo mundo marca no olho é pior que não ter DoD, porque cria a impressão de controle onde não há. Revise a lista na [[Retrospectiva|Agil-Retrospectiva]] quando notar que isso está acontecendo.

---

[[Voltar: Fluxo agil|Agil-Fluxo-agil]] | [[Inicio|Home]]