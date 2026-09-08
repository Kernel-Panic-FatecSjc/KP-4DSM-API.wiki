# Gestão de bugs e hotfix

## Bug comum

Entra no backlog como qualquer outra demanda e passa por [[Grooming de requisitos|Agil-Grooming-de-requisitos]] e [[Priorização do backlog|Agil-Priorizacao-do-backlog]] junto com o PO. Urgência é fator de prioridade, não motivo para pular o processo.

## O que conta como crítico

Vale combinar isso antes, com o time e com o PO, porque no meio do incidente todo bug parece crítico. Um critério possível considera o impacto — quantas pessoas afetadas, se há perda de dado ou de receita — e a existência de contorno viável.

<!-- DEFINIR: qual o critério de severidade adotado aqui, e quem decide -->

O que não é crítico entra na fila normal. Tratar tudo como urgente destrói o planejamento do ciclo e, no fim, faz o time reagir ao que grita mais alto.

## Hotfix

1. Confirme que é realmente crítico: impacto real em produção, sem contorno razoável
2. Se o comportamento estiver atrás de uma [[feature toggle|Dev-Feature-toggles]], desligá-la costuma ser mais rápido e mais seguro do que corrigir e reimplantar
3. Sem toggle, corrija com o menor commit possível, seguindo o [[Padrão de commit|Dev-Padrao-de-commit]], e passe por revisão. Pressa é justamente quando o erro acontece
4. Depois do fix em produção, escreva o teste que faltava para pegar esse caso. Ver [[Testes|Dev-Testes]]

## Sob trunk-based não existe branch de hotfix

A correção sai da main como qualquer outra mudança, passa pelo pipeline e vai para produção. Isso só funciona porque a main está sempre liberável: se ela não estiver, o problema é anterior ao incidente. Ver [[Regras da main|Dev-Regras-da-main]].

Corrigir a partir de um commit antigo, para "não levar junto o que está pendente", é o padrão do fluxo de branch e aqui costuma ser sinal de que a main não está saudável. Ver [[Deploy|Dev-Deploy]].

## Primeiro estancar, depois entender

Restaurar o serviço e descobrir a causa são objetivos diferentes, e tentar os dois ao mesmo tempo atrasa os dois. Desligue a toggle, reverta, aplique o contorno — o que for mais rápido — e investigue com o sistema já estável.

Antes de mexer, preserve o que vai sumir: log do período, estado do erro, exemplo de dado afetado. Depois do restart, essa informação já não existe.

## Depois do incidente

Todo hotfix relevante merece investigação de causa raiz, não apenas o conserto do sintoma. Isso alimenta a [[Retrospectiva|Agil-Retrospectiva]] e, quando aplicável, a [[Investigação de incidente|Rastreabilidade-Investigacao-de-incidente]].

Duas perguntas costumam render mais que a busca pelo culpado: por que a suíte não pegou isso, e por que o problema demorou a ser percebido. A primeira melhora os testes; a segunda, a [[Observabilidade e logs|Dev-Observabilidade-e-logs]].

## Comunicação durante o incidente

<!-- DEFINIR: quem avisa os stakeholders, por qual canal, e com que frequência de atualização -->

Alguém precisa estar encarregado de comunicar, e de preferência não é quem está corrigindo. Sem isso, ou ninguém é avisado, ou quem está resolvendo o problema passa o tempo respondendo perguntas.

---

[[Voltar: Processos|Dev-Processos]] | [[Inicio|Home]]