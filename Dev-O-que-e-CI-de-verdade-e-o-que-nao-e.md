# O que é CI de verdade (e o que não é)

## CI de verdade é

- Todo mundo integrando na mesma branch principal, ao menos uma vez por dia. Ver [[Integrar na main todo dia|Dev-Integrar-na-main-todo-dia]]
- Cada integração disparando automaticamente um [[Build auto-testável|Dev-Build-auto-testavel]]
- Build verde a maior parte do tempo, e vermelho tratado como [[Build quebrado é prioridade zero|Dev-Build-quebrado-e-prioridade-zero]]
- Feedback rápido. Ver [[Build de dez minutos|Dev-Build-de-dez-minutos]]

## O que não é CI, mesmo com ferramenta de CI

- **Ter um pipeline configurado** não é CI se as branches passam dias sem integrar na main. É automação de build isolado
- **Rodar testes só no PR** não basta quando o PR fica aberto por dias. O problema não é a ferramenta, é o atraso da integração
- **Branch por feature com merge no fim** contraria o princípio, mesmo com pipeline verde o tempo todo, porque adia exatamente o momento em que os conflitos aparecem, inclusive os semânticos
- **Main protegida por aprovação obrigatória que demora** transforma a política em fila. A intenção é qualidade, o efeito é lote maior

## O teste de uma pergunta

Se cada pessoa do time integra pelo menos uma vez por dia, é CI. Se não, não é — independentemente de quantas ferramentas estejam configuradas.

Vale medir em vez de estimar. A percepção do time costuma ser mais otimista que o histórico do repositório. Ver [[Métricas e indicadores|Agil-Metricas-e-indicadores]].

## De onde vem a confusão

O nome da prática virou nome de categoria de produto. "Servidor de CI", "pipeline de CI", "CI/CD" descrevem ferramentas, e é natural concluir que instalar a ferramenta é adotar a prática.

Mas a ferramenta executa o build; ela não faz ninguém integrar mais cedo. A prática é um hábito de trabalho, e a automação existe para viabilizá-lo, não para substituí-lo.

## Por que a distinção importa

O valor de CI está em detectar problema de integração cedo, quando ele é barato. Pipeline bem montado sem integração frequente apenas empurra esse custo para depois, quando sai mais caro.

Também importa para o diagnóstico: um time que acredita já praticar CI vai procurar a causa dos problemas em outro lugar. Ver [[Diagnóstico do fluxo atual|Dev-Diagnostico-do-fluxo-atual]].

---

[[Voltar: Integração contínua|Dev-Integracao-continua]] | [[Inicio|Home]]