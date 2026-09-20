# Padrão de commit

Mensagem de commit é documentação: explica o porquê para quem ler o histórico depois, inclusive você mesmo daqui a seis meses.

## Formato

```
tipo(escopo): resumo curto

Corpo opcional explicando o porquê da mudança, não o que
o diff já mostra.
```

Um espaço depois dos dois-pontos, sempre.

## Tipos

| Tipo | Quando usar |
|---|---|
| `feat` | funcionalidade nova |
| `fix` | correção de bug |
| `docs` | documentação, README, wiki |
| `style` | ajuste visual ou de formatação, sem mudança de comportamento |
| `chore` | manutenção, dependências, configuração |
| `refactor` | mudança de estrutura sem alterar comportamento |
| `test` | apenas testes |

Os cinco primeiros já aparecem no histórico do projeto. `refactor` e `test` estão previstos e ainda não foram usados.

## Escopo: o elo com o requisito

O escopo é o que liga o commit ao item que o originou. Existem três formas, e a escolha depende da natureza do trabalho:

| Escopo | Quando usar | Exemplo real |
|---|---|---|
| `USxx-yy` | tarefa de uma User Story do backlog. `xx` é o número da história, `yy` o da tarefa dentro dela | `feat(US01-02): implementar login JWT em cookie e CRUD de usuários` |
| `#N` | tarefa de item técnico, onde `N` é o número da issue no GitHub | `feat(#39): Trigger de disparo automático de alertas` |
| `not-US` | trabalho sem vínculo com história nem issue | `fix(not-US): Remove pasta de teste que causava conflito na merge` |
| *(sem escopo)* | `docs` e `chore` que não pertencem a nenhum item rastreável | `docs: Atualização do README` |

A distinção entre `USxx-yy` e `#N` é a natureza do item: o primeiro entrega valor descrito numa história do backlog, o segundo resolve algo técnico que existe como issue mas não como história — pipeline, modelagem, configuração de infraestrutura.

Preferir `#N` a `not-US` sempre que possível. `not-US` não deixa rastro nenhum: quem lê o histórico depois não tem para onde ir. Se o trabalho merece um commit, normalmente merece uma issue.

## O resumo

O estilo predominante no projeto é a **frase nominal que descreve a entrega**, começando com maiúscula:

```
feat(US06-01): Criação da tela de cadastro e gerenciamento de alertas
feat(US02-04): Busca e listagem de estações
feat(#35): Listagem de alertas
style(#14): Estilização da página de login
```

O que importa é que o resumo diga o que passou a existir. Evite mensagens que não dizem nada: "ajustes", "correções", "wip", "revisão do PR". Elas custam o mesmo para escrever e não servem a ninguém depois.

Não há limite de caracteres definido. Vale saber que as ferramentas que listam histórico mostram só a primeira linha e cortam o que não couber, então resumo curto continua sendo melhor — mas isso é orientação, não regra verificada.

## O corpo

Commit pequeno e evidente pode ter só a primeira linha, e é assim que a maior parte do histórico do projeto está hoje.

O corpo importa quando a decisão não é óbvia, quando algo foi descartado no caminho, ou quando a mudança tem efeito além do arquivo alterado:

```
fix(#39): Corrigir operador do trigger de avaliação de alertas

O CASE não tratava MAIOR_OU_IGUAL, então alerta configurado com
esse operador nunca disparava. A correção veio em migration nova
porque a original já está aplicada nos bancos do time.
```

Repare que o corpo não descreve o diff. Ele responde ao que não se enxerga no código: por que a mudança foi feita e o que se considerou.

## Por que a referência importa

É o elo mais básico da [[Rastreabilidade de requisitos|Rastreabilidade-de-requisitos]]. Sem ele, reconstruir depois por que um commit existe fica caro. Ver [[Da história ao commit|Rastreabilidade-Da-historia-ao-commit]].

Sob trunk-based, isso pesa mais do que pesava antes. Uma história vira dez ou vinte commits espalhados pela main ao longo de dias, sem branch nomeada e sem merge commit que os agrupe. A referência na mensagem é o que mantém o conjunto rastreável. Ver [[Requisito entregue em vários commits|Rastreabilidade-Requisito-entregue-em-varios-commits]].

## Regra prática

Um commit deve caber em uma frase porque faz uma coisa só. Se a mensagem precisa de "e também", provavelmente são dois. Ver [[Commits pequenos e frequentes|Dev-Commits-pequenos-e-frequentes]].

## Pontos padronizados a partir do histórico

O histórico traz variações que esta página resolve. Ficam registradas para que a escolha não pareça arbitrária:

- **`not-US`, não `Not-US`.** As duas grafias aparecem igualmente no histórico. Fica a minúscula, por coerência com o tipo, que também é minúsculo.
- **Espaço obrigatório depois dos dois-pontos.** Há pelo menos um commit sem ele.
- **Frase nominal, não imperativo.** A versão anterior desta página pedia imperativo, o que nunca foi a prática do time. Prevaleceu o uso real.

## Verificação

O padrão é verificado automaticamente no pipeline. O workflow `.github/workflows/padrao-commit-pr.yaml` roda a cada Pull Request e valida duas coisas com a mesma regra:

- o **título do PR**;
- a **mensagem de cada commit** que o PR traz, excluindo os commits de merge, cuja mensagem é gerada pelo GitHub.

O check aparece no PR como **Padrão de commit e PR**. Quando falha, o log mostra qual mensagem está fora do padrão e o formato esperado.

O que é verificado: o tipo, a forma do escopo, o espaço depois dos dois-pontos e a existência de um resumo. Comprimento não é verificado.

Para corrigir um commit já enviado: `git commit --amend` no último, `git rebase -i` nos anteriores, seguido de push forçado na sua branch. Corrigir o título do PR dispara a verificação de novo sozinho.

Convenção sem verificação decai com o tempo, e a referência ao requisito é justamente o campo que mais se perde. Ver [[Referência ao ticket no commit e no PR|Rastreabilidade-Referencia-ao-ticket-no-commit-e-no-PR]].

---

[[Voltar: Processos|Dev-Processos]] | [[Inicio|Home]]
