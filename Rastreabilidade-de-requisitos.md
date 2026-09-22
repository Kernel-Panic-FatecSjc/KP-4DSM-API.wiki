# Rastreabilidade de requisitos

Capacidade de responder, a qualquer momento: por que este código existe, qual requisito o originou, e o caminho completo entre a ideia e o que está rodando em produção. Sem isso, cada investigação vira arqueologia.

Rastreabilidade não é burocracia paralela ao trabalho — ela nasce de hábitos já descritos em [[Processos da equipe|Processos-da-equipe]], como o padrão de commit e a referência ao requisito no PR.

> **Neste projeto:** a documentação de requisitos, o mapeamento e a matriz ficam na pasta `docs/` do repositório, servindo como justificativa e tracking das User Stories.

## Por que rastrear

Três situações concretas pagam a conta:

**Auditoria e conformidade.** Quando um auditor, cliente ou regulador pergunta "quem autorizou essa mudança, e por quê", a resposta precisa ser rastreável, não reconstruída de memória. Rastreabilidade permite provar que toda mudança em produção tem origem em um requisito aprovado, mostrar quem revisou e aprovou cada mudança, e gerar evidência histórica sem depender da memória de quem participou.

**Análise de impacto de mudança.** Antes de mudar um requisito ou uma regra de negócio existente, é preciso saber tudo que depende dela. Quais histórias, commits e testes existem por causa deste requisito? Se eu mudar essa regra, quais partes do sistema são afetadas? Essa funcionalidade ainda é usada, ou é código órfão que sobrou de um requisito antigo?

**Investigação de incidente.** "O que mudou recentemente que pode ter causado isso" deixa de ser pergunta no chat do time e passa a ser consulta ao histórico. Ver [[Monitoramento e observabilidade|Monitoramento-e-observabilidade]].

O custo é pago de qualquer forma. A única escolha é pagar um pouco a cada commit, mantendo os elos, ou pagar tudo de uma vez, sob pressão, quando surge a necessidade.

## A cadeia de rastreabilidade

```
Requisito → História → Commit → PR → Teste → Release
```

A cadeia só é útil se todos os elos existirem: um elo quebrado interrompe a navegação em qualquer direção.

### Do requisito à história

Uma demanda bruta vira uma ou mais histórias de usuário. Toda história referencia o ID do requisito de origem; se um requisito é fatiado em várias histórias, todas mantêm a referência ao original; requisitos vindos de fora (chamado de suporte, pedido de stakeholder) mantêm link para a origem.

**É o elo mais fácil de perder.** É comum a conversa que originou o requisito ficar só no chat ou numa reunião, sem nunca virar texto rastreável. Se o requisito não foi escrito em lugar nenhum antes da história, esse elo já nasce quebrado.

### Da história ao commit

O elo mais mecânico e mais fácil de garantir: todo commit relacionado a uma história inclui o ID dela na mensagem, conforme o padrão de commit. Em trunk-based, uma história vira vários commits pequenos — todos referenciam a mesma história.

Se um commit não se relaciona a nenhuma história, isso é uma decisão consciente (`not-US`), não um esquecimento.

### Do commit ao PR

O PR agrupa um ou mais commits e registra quem revisou e aprovou a mudança — o elo que conecta código a responsabilidade humana. O PR referencia a mesma história dos commits que contém, e a aprovação do code review fica registrada: quem revisou, quando, o que foi discutido. Em review pós-merge o elo continua existindo, só que registrado depois da integração.

### Do PR ao teste

O elo que prova que a mudança foi validada, não só revisada visualmente. O pipeline roda a suíte em cada PR e o resultado fica anexado a ele; idealmente, o teste novo ou alterado mapeia diretamente para um critério de aceite da história de origem (`CA-01`, `CA-02` — ver [[QA|QA]]).

Sem esse elo, "passou no CI" fica sendo uma afirmação não verificável depois do fato.

### Do teste à release

Saber exatamente quando e como uma mudança testada chegou a ficar visível para o usuário.

**Particularidade em trunk-based:** como deploy e release são desacoplados — o código pode estar em produção atrás de uma toggle desligada antes de ser liberado — este elo precisa registrar duas datas diferentes: quando o código foi implantado e quando a toggle foi ligada para os usuários.

## Identificadores e nomenclatura

Os IDs são o que efetivamente amarra os elos entre si. Sem um padrão consistente, buscar "tudo relacionado a X" vira busca de texto livre, sujeita a erro.

### Neste projeto

O escopo da mensagem de commit é o identificador que sustenta a cadeia:

| Forma | Significa |
|---|---|
| `USxx-yy` | tarefa `yy` da User Story `xx` do backlog |
| `#N` | issue técnica número `N` no GitHub |
| `not-US` | trabalho sem vínculo com história nem issue |

A regra completa e os exemplos estão em [[Processos da equipe|Processos-da-equipe]]. Preferir `#N` a `not-US` sempre que possível: `not-US` não deixa rastro nenhum.

### Princípios gerais

- **Numeração sem reaproveitamento.** Um ID nunca é reutilizado para outro requisito, mesmo que o original tenha sido cancelado. Isso evita ambiguidade ao consultar histórico antigo
- **Requisito cancelado ou substituído não se apaga** — marca-se o status e, se aplicável, referencia-se o novo requisito que o substitui
- **Se o board já gera um ID único**, use esse ID diretamente em vez de criar um sistema paralelo. Dois sistemas de numeração para a mesma coisa é fonte garantida de inconsistência
- **Vínculo em mão dupla.** O ID do item do board aparece no commit e no PR; o board, por sua vez, referencia o PR relacionado

<!-- DEFINIR: onde os requisitos (não as User Stories) são registrados e com que numeração -->

## Matriz de rastreabilidade

Uma visão tabular que conecta requisito, história, commit/PR e teste em uma única referência consultável.

| Requisito | História(s) | Commit(s)/PR | Teste(s) | Status | Release |
|---|---|---|---|---|---|
| ID do requisito | ID(s) das histórias derivadas | Referência ao commit/PR | Teste(s) que cobrem o critério de aceite | Aberto / em andamento / concluído | Quando foi liberado ao usuário |

Exemplo de linha preenchida:

| Requisito | História(s) | Commit(s)/PR | Teste(s) | Status | Release |
|---|---|---|---|---|---|
| REQ-0042 — Exportação de relatório em CSV | US42-01 | `feat(US42-01): Exportação de relatório em CSV` — PR #245 | `test_exporta_relatorio_csv` | Concluído | 2026-03-10, atrás da toggle `export-csv` |

**Princípios:**

- Uma linha por requisito, não por commit — commits múltiplos de uma mesma história ficam agrupados na mesma célula
- Preencher com referências (IDs, links), não com descrições longas. A matriz aponta para a fonte de verdade, não a substitui
- Se um requisito gerou mudança em produção sem passar por todas as colunas, há um elo quebrado, e vale investigar

### Quando vale montar uma matriz formal

Nem todo time precisa de uma matriz dedicada. Se a cadeia está bem amarrada por IDs consistentes, ela pode ser consultada sob demanda. Uma matriz explícita vale a pena principalmente sob exigência de auditoria formal, ou quando o volume de requisitos torna a consulta manual inviável.

### Quem mantém e quando atualiza

Matriz que só é atualizada "quando alguém lembra" perde valor rapidamente — vira uma foto desatualizada que engana mais do que ajuda.

- A coluna de requisito/história é responsabilidade do PO, no momento em que a demanda é registrada
- Commit/PR/teste é responsabilidade de quem implementa, como parte da própria Definition of Done, não uma tarefa administrativa separada
- Release é atualizada no momento do deploy ou da ativação da toggle correspondente

Idealmente, sempre que um elo é criado — não em lote no fim do ciclo.

## Ferramentas e automação

Rastreabilidade que depende só de disciplina manual degrada com o tempo. Automação transforma a maior parte dela em consequência natural do fluxo de trabalho.

### Referência ao ticket no commit e no PR

O elo mais barato de automatizar. **Neste projeto já está automatizado:** o workflow `padrao-commit-pr.yaml` valida o título do PR e a mensagem de cada commit, e bloqueia o merge quando o escopo não está numa das formas aceitas. Ver [[Integração contínua|Integracao-continua]].

O que ainda daria para acrescentar: template de PR com campo obrigatório para o ID da história, e validação de que o ID referenciado existe de fato no board, em vez de ser só um número qualquer digitado.

Uma vez automatizado, esse elo deixa de depender de lembrança individual — passa a ser garantido estruturalmente, do mesmo jeito que o build auto-testável garante qualidade sem depender de alguém rodar teste manualmente.

### Vínculo automático board ↔ repositório

A maioria dos boards (Jira, Azure Boards, GitHub Projects) tem integração nativa com o repositório: ao detectar o ID do item em um commit ou PR, o board exibe automaticamente o link de volta. Vale configurar a integração, manter a convenção de ID reconhecível e, quando fizer sentido, transições automáticas de status.

**Cuidado:** automação de status não substitui julgamento humano. Um PR mergeado não significa necessariamente que a história está pronta segundo a Definition of Done.

### Relatório de cobertura de requisito

Mostra, para cada requisito, se ele tem história, commit, PR e teste associados — a matriz gerada automaticamente em vez de mantida à mão. Com IDs consistentes, um script simples cruza a lista de requisitos do board, os commits que os referenciam e o resultado de teste do pipeline, apontando os requisitos sem cobertura completa.

Não precisa ser tempo real: rodar antes de cada release, ou sob demanda para auditoria, já entrega o valor.

### Changelog e release notes rastreáveis

Um changelog gerado a partir de commits com padrão consistente pode ser parcialmente automatizado, com cada entrada apontando de volta para a história que a originou.

- Cada entrada referencia o ID, não só descreve o que mudou em texto livre
- Gerado a partir dos commits integrados desde a última release, filtrando por tipo — só `feat` e `fix` aparecem nas notas visíveis ao usuário
- Mudança atrás de toggle ainda desligada não entra nas release notes até ser efetivamente liberada

Além de comunicar ao usuário, um changelog rastreável é a forma mais rápida de reconstruir "o que foi ao ar entre a data X e a data Y".

## Rastreabilidade sob trunk-based

Em vez de "um requisito, uma branch, um merge", há vários commits pequenos integrados direto na main, às vezes atrás de toggle. Isso exige atenção extra para não perder o fio.

**Commit pequeno com um requisito só.** Um commit que mistura duas histórias diferentes quebra a granularidade da cadeia: fica impossível saber, só olhando o commit, qual mudança pertence a qual requisito. Exceção aceitável é o ajuste incidental trivial — um typo em comentário próximo — que não precisa de rastreabilidade própria.

**Requisito entregue em vários commits** é normal e desejável. Todos referenciam o mesmo ID; a matriz os agrupa sob a mesma linha; e o commit final que liga tudo — o keystone — é identificável como tal, para saber quando a história realmente ficou completa.

**Feature toggle vinculada ao requisito.** Toda toggle deveria ser rastreável até o requisito que a originou. Registre o nome da toggle e o ID da história que ela esconde, a data de criação e a data planejada de remoção, e o status atual. Sem esse vínculo, toggles esquecidas viram dívida técnica invisível: ninguém lembra por que existem, e por segurança ninguém remove.

## Verificação e auditoria

Rastreabilidade que não é verificada periodicamente degrada sem ninguém perceber — elos quebram silenciosamente até que alguém precise deles numa emergência e descubra que não estão lá.

### Checklist na Definition of Done

A forma mais eficaz de manter a cadeia íntegra é verificar cada elo no mesmo momento em que a história é dada como pronta:

- [ ] Todos os commits relacionados referenciam o ID da história
- [ ] O PR está linkado à história/requisito de origem
- [ ] Existe teste automatizado cobrindo os critérios de aceite
- [ ] Se há feature toggle envolvida, ela está vinculada ao requisito
- [ ] Se a mudança gerou ADR, ele está registrado

Verificar no momento custa segundos, porque tudo ainda está fresco na memória de quem implementou. Reconstruir depois, numa auditoria ou investigação, custa muito mais.

### Requisito órfão e código órfão

Dois lados do mesmo problema: elos quebrados.

**Requisito órfão** é um requisito registrado que nunca gerou história, ou cuja história nunca gerou commit. Geralmente significa trabalho esquecido no backlog, ou trabalho feito informalmente fora do fluxo.

**Código órfão** é código em produção sem nenhum requisito rastreável por trás. Costuma vir de mudança feita fora do processo normal — review pós-merge sem registro, hotfix sem retroagir a referência — ou de funcionalidade cujo requisito original já não é relevante, mas o código nunca foi removido.

Ao encontrar um: requisito órfão se descarta formalmente, se não é mais relevante, ou se retoma no fluxo normal. Código órfão se investiga (ainda está em uso?) e, se não estiver, remover é melhor que manter.

### Revisão periódica

Mesmo com o checklist na DoD, vale revisar o conjunto periodicamente — problemas sistêmicos só aparecem olhando o todo:

- Requisitos sem história, história sem commit, commit sem teste
- Feature toggles antigas ainda ativas sem justificativa clara
- Requisitos concluídos há muito tempo sem release associada — sinal de trabalho pronto mas nunca liberado

Trimestral costuma ser suficiente para times sem exigência formal de auditoria; mensal ou por release, sob conformidade mais rígida. Com o relatório de cobertura automatizado, a revisão é questão de rodar o relatório e olhar as exceções.

---

[[Inicio|Home]]
