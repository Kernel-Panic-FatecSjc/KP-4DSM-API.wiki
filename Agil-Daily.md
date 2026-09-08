# Daily

Sincronização curta e diária do time. O objetivo é expor impedimentos e alinhar o que está em andamento. Não é status report para a gestão.

## Formato sugerido

Timebox de 15 minutos. Cada pessoa responde:

- O que eu terminei desde a última daily?
- O que eu vou fazer até a próxima?
- Tem algo me travando?

Um formato alternativo é percorrer o board da direita para a esquerda, item por item, em vez de pessoa por pessoa. Puxa a conversa para o que está mais perto de ficar pronto e evita que o time só descubra o gargalo quando ele já parou tudo.

## Regras práticas

- Discussão técnica profunda não acontece na daily. Quem precisar aprofundar marca conversa logo depois, com quem interessa
- Impedimento levantado na daily é responsabilidade do [[MASTER|Agil-MASTER]] acompanhar até resolver
- A daily não substitui comunicação assíncrona ao longo do dia. Ninguém segura um bloqueio das 10h da manhã até a reunião do dia seguinte
- Quem não puder participar deixa o status por escrito antes

## Sob trunk-based

A daily é o lugar de avisar sobre mudança que vai mexer em código compartilhado, renomear interface ou alterar contrato de módulo. Com todo mundo integrando na main todos os dias, esse aviso evita o conflito antes que ele exista, e é mais barato que resolvê-lo depois. Vale também mencionar [[feature toggle|Dev-Trunk-based-Feature-toggles]] que entrou ou que já pode sair, porque toggle esquecida é o passivo típico desse fluxo.

Se o build estiver quebrado, isso é o primeiro assunto da daily, antes de qualquer atualização individual. Ver [[Build quebrado é prioridade zero|Dev-Integracao-continua-Build-quebrado-e-prioridade-zero]].

---

[[Voltar: Cerimônias|Agil-Cerimonias]] | [[Inicio|Home]]