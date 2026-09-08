# Gestão de dívida técnica

Dívida técnica é toda decisão que trocou qualidade e robustez por velocidade, de forma consciente ou não, e que cobra juros — mais esforço no futuro — se não for paga.

## Fontes comuns

- [[Feature toggles|Dev-Feature-toggles]] esquecidas depois que a funcionalidade estabilizou
- Atalho tomado sob pressão de prazo, sem o teste ou a refatoração correspondente
- Código antigo que já não segue os [[Padrões de código e convenções|Dev-Padroes-de-codigo-e-convencoes]] atuais
- Dependência desatualizada ou biblioteca sem manutenção
- [[Branch by abstraction|Dev-Branch-by-abstraction]] parada no meio, com duas implementações vivas
- Teste intermitente que o time aprendeu a ignorar
- Build lento, que empurra o time a integrar com menos frequência

## Nem tudo que incomoda é dívida

Código que ninguém gosta mas que funciona, não é tocado e não atrapalha ninguém não cobra juros. Reescrevê-lo é preferência, não pagamento de dívida.

O que caracteriza dívida é o custo recorrente: a área em que toda mudança demora mais, quebra mais ou exige alguém específico. Se não houver esse custo, é gosto, e gosto disputa prioridade em desvantagem — corretamente.

## Como gerenciar

- Dívida relevante entra no backlog como item visível, com o contexto de por que existe. Dívida invisível nunca é paga
- O PO prioriza junto com o resto do backlog. Ver [[Priorização do backlog|Agil-Priorizacao-do-backlog]]. Dívida técnica não é trabalho paralelo isolado do fluxo normal
- Refatoração pequena acontece continuamente, dentro do trabalho do dia a dia, sem virar item formal

## Como justificar a prioridade

O PO não tem como comparar "refatorar o módulo de pagamento" com uma funcionalidade nova. Cabe ao time traduzir o item em consequência: o que fica mais lento, o que quebra com frequência, qual risco isso representa.

Item de dívida escrito em termos técnicos perde a disputa por prioridade sempre, e não por má vontade do PO. Falta a informação que permitiria decidir.

## Pagar junto com o trabalho da área

O momento mais barato de melhorar um trecho é quando alguém já está mexendo nele: o contexto está carregado e o risco é menor.

Isso funciona para melhoria contida no escopo da mudança. Refatoração grande embutida em história de funcionalidade é outra coisa — infla o review, mistura o que é entrega com o que é limpeza, e dificulta reverter. Nesse caso, item separado.

## Regra prática

Dívida técnica nem sempre é ruim: às vezes é a decisão certa para entregar valor rápido. O problema é a dívida não registrada, que ninguém decide pagar porque ninguém sabe que existe.

Quando o atalho for consciente, registre no momento em que ele é tomado. Depois de pronto, ninguém volta para documentar o que deixou de fazer.

## Sinal de que a dívida está vencendo

O indicador mais confiável não é uma lista, é a percepção de que mudanças pequenas passaram a custar caro. Quando estimativas sobem sem que o escopo tenha mudado, geralmente é o sistema cobrando.

Isso é assunto de [[Retrospectiva|Agil-Retrospectiva]], e vale olhar junto com o tempo de build e a frequência de integração. Ver [[Métricas e indicadores|Agil-Metricas-e-indicadores]].

---

[[Voltar: Processos|Dev-Processos]] | [[Inicio|Home]]