# Do PR ao teste

O elo que prova que a mudança foi validada, não só revisada visualmente.

## O que garante esse elo

- O [[Pipeline CI/CD|Dev-Pipeline-CI-CD]] roda a [[Estratégia de testes automatizados|Dev-Estrategia-de-testes-automatizados]] em cada PR, e o resultado fica anexado a ele
- Idealmente, o teste novo/alterado no PR mapeia diretamente para um [[Critérios de aceite|Agil-Criterios-de-aceite]] da história de origem
- O histórico de execução do pipeline permanece acessível, não só o resultado do momento

## Por que importa

Sem esse elo, "passou no CI" fica sendo uma afirmação não verificável depois do fato — em uma [[Investigação de incidente|Rastreabilidade-Investigacao-de-incidente]], é importante conseguir confirmar que tipo de teste realmente cobriu (ou não) o comportamento que falhou.

---

[[Voltar: Cadeia de rastreabilidade|Rastreabilidade-Cadeia-de-rastreabilidade]] | [[Inicio|Home]]
