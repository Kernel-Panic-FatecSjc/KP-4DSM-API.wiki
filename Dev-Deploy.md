# Deploy

Em um modelo trunk-based, deploy e release são coisas diferentes. **Deploy** é colocar o código em produção; **release** é o momento em que o comportamento novo fica visível para o usuário, geralmente controlado por [[Feature toggles|Dev-Feature-toggles]].

Essa separação é o que torna possível integrar todo dia sem expor trabalho pela metade. Sem ela, o deploy volta a esperar a funcionalidade ficar completa, e o lote se reconstitui.

## Como funciona aqui

- Todo commit que passa no [[Pipeline CI/CD|Dev-Pipeline-CI-CD]] é candidato a deploy. Não existe dia de deploy
- Deploy frequente e pequeno reduz o risco de cada mudança
- O que ainda depender de janela ou aprovação manual é exceção documentada, não regra

## Deploy pequeno é o que torna o diagnóstico barato

Quando quinze mudanças vão juntas e algo quebra, descobrir qual foi custa horas. Quando vai uma, a resposta é imediata.

Esse é o argumento central contra acumular: o risco de cada deploy individual é menor, e o custo de investigar quando dá errado cai junto. Deploy raro parece mais seguro e é o oposto — concentra risco e apaga o rastro.

## O deploy precisa ser tedioso

Se colocar em produção exige atenção, sequência manual de passos ou a pessoa certa disponível, ele não vai acontecer várias vezes por dia. Automação aqui não é conforto, é pré-requisito: o que dá trabalho é feito com menos frequência, e menos frequência significa lote maior.

O mesmo vale para a volta. Se reverter for complicado, o time hesita na hora em que precisa ser rápido.

## Se algo dá errado

O primeiro recurso é desligar a [[feature toggle|Dev-Feature-toggles]] relacionada, não reverter o deploy inteiro. Reversão de código fica para quando o problema não está isolado atrás de uma toggle. Ver [[Build quebrado é prioridade zero|Dev-Build-quebrado-e-prioridade-zero]] e [[Gestão de bugs e hotfix|Dev-Gestao-de-bugs-e-hotfix]].

Decidir isso com o incidente em andamento é caro. Vale ter combinado antes quem pode desligar uma toggle em produção e quem aciona um rollback, para que a dúvida não consuma os primeiros minutos.

<!-- DEFINIR: quem tem permissão para desligar toggle e para reverter em produção -->

## Depois do deploy

O deploy não termina quando o pipeline fica verde. Vale acompanhar erro e métrica por alguns minutos, principalmente em mudança de maior risco, porque parte dos problemas só aparece com tráfego real. Ver [[Observabilidade e logs|Dev-Observabilidade-e-logs]].

Mudança que altera dado ou contrato externo merece atenção maior: são as que não se resolvem com um revert simples.

---

[[Voltar: Etapas|Dev-Etapas]] | [[Inicio|Home]]