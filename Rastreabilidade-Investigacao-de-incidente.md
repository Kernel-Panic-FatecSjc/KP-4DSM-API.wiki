# Investigação de incidente

Quando algo quebra em produção, a primeira pergunta é "o que mudou recentemente que pode ter causado isso" — rastreabilidade transforma essa pergunta de "vamos perguntar no chat do time" para "vamos consultar o histórico".

## O que ajuda numa investigação

- [[Observabilidade e logs|Dev-Observabilidade-e-logs]] apontando o momento exato do problema
- Histórico de commits/deploys recentes na área afetada, cada um referenciando sua história de origem (veja [[Da história ao commit|Rastreabilidade-Da-historia-ao-commit]])
- Saber qual [[Feature toggle|Dev-Feature-toggles]] foi ligada ou desligada recentemente
- O ADR relacionado, se a área envolvida teve uma decisão de arquitetura registrada (veja [[Decisões de arquitetura (ADRs)|Dev-Decisoes-de-arquitetura-ADRs]])

## Depois do incidente

A investigação alimenta de volta a cadeia: o incidente pode gerar um novo requisito (corrigir a causa raiz), que segue o fluxo normal a partir do [[Grooming de requisitos|Agil-Grooming-de-requisitos]]. Veja também [[Gestão de bugs e hotfix|Dev-Gestao-de-bugs-e-hotfix]] para o processo de correção imediata.

---

[[Voltar: Por que rastrear|Rastreabilidade-Por-que-rastrear]] | [[Inicio|Home]]
