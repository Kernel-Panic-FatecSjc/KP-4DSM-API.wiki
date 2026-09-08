# Build de dez minutos

Dez minutos é meta prática, não número mágico: é mais ou menos o tempo que alguém consegue esperar sem perder o contexto do que estava fazendo. Quando o build demora mais que isso, as pessoas passam a integrar com menos frequência para evitar a espera, e isso corrói a [[Integração contínua|Dev-Integracao-continua]] pela raiz.

## Como manter o build rápido

- Testes unitários, que são a maioria, rodam em paralelo e não dependem de rede ou banco real. Ver [[Pirâmide de testes|Dev-Estrategia-de-testes-automatizados-Piramide-de-testes]]
- Suítes mais lentas, de integração ampla ou ponta a ponta, rodam separadas. Ver [[Suíte de commit vs. suíte noturna|Dev-Estrategia-de-testes-automatizados-Suite-de-commit-vs-suite-noturna]]
- Etapas independentes rodam em paralelo entre si, não em série
- Dependências e artefatos de build são cacheados entre execuções
- O que falha rápido roda primeiro: compilação e lint antes da suíte longa

## O tempo que conta é do commit ao veredito

Não é o tempo de execução da suíte, é quanto se espera entre empurrar o commit e saber o resultado. Fila por falta de runner, provisionamento de ambiente e etapas sequenciais entram na conta.

É comum um time otimizar os testes e o tempo percebido não mudar, porque o gargalo era a espera na fila. Meça o intervalo inteiro antes de decidir onde mexer.

## Se o build já passou de dez minutos

Trate como problema real do time, não como estado normal. O gargalo costuma ser um conjunto pequeno de testes lentos: identifique-os e mova para a suíte noturna o que não precisa de resposta imediata, sem perder cobertura do que precisa.

Cuidado com a saída fácil. Empurrar teste para a suíte noturna reduz o tempo do build e também reduz o que o build garante. Se o caminho crítico sair da suíte de commit, o verde passa a significar menos, e a decisão precisa ser consciente. Ver [[Build auto-testável|Dev-Integracao-continua-Build-auto-testavel]].

## Isso é trabalho, não conserto pontual

Tempo de build cresce sozinho, um teste de cada vez, e ninguém percebe o dia em que passou do limite. Acompanhar a tendência ao longo dos ciclos é mais eficaz do que reagir quando já está insuportável. Ver [[Métricas e indicadores|Agil-Metricas-e-indicadores]].

Quando a otimização exigir mais do que alguns ajustes, ela vira item do backlog com estimativa, como qualquer outro trabalho. Ver [[Gestão de dívida técnica|Dev-Gestao-de-divida-tecnica]].

---

[[Voltar: Integração contínua|Dev-Integracao-continua]] | [[Inicio|Home]]