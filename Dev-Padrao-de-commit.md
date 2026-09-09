# Padrão de commit

Mensagem de commit é documentação: explica o porquê para quem ler o histórico depois, inclusive você mesmo daqui a seis meses.

## Formato sugerido

```
tipo(ID-TASK): resumo curto no imperativo (até ~72 caracteres)

Corpo opcional explicando o porquê da mudança, não o que
o diff já mostra. Quebre linhas em ~72 caracteres.

```

## Tipos comuns

`feat` (funcionalidade nova), `fix` (correção de bug), `refactor` (mudança sem alterar comportamento), `test` (apenas testes), `docs` (documentação), `chore` (manutenção, dependências).

## Exemplos

```
fix(task231): recusar cupom quando o carrinho está abaixo do mínimo

O valor mínimo era verificado apenas na exibição, então o cupom
passava quando aplicado direto pela API. A verificação foi movida
para o serviço, que é o caminho comum das duas entradas.

Referência: REQ-014 / HIS-231
```

```
refactor(task244): extrair cálculo de desconto para serviço próprio

Sem mudança de comportamento. Prepara a substituição da regra
de desconto descrita no ADR-0009.

Referência: HIS-244
```

```
feat(task21): criar página de login
```

Repare que o corpo não descreve o diff. Ele responde ao que não se enxerga no código: por que a mudança foi feita e o que se considerou.

## Quando o corpo é dispensável

Commit pequeno e evidente pode ter só a primeira linha. Não force corpo em `chore(task19): atualizar dependência X para 2.3.1`.

O corpo importa quando a decisão não é óbvia, quando algo foi descartado no caminho, ou quando a mudança tem efeito além do arquivo alterado.

## Por que a referência importa

É o elo mais básico da [[Rastreabilidade de requisitos|Rastreabilidade-de-requisitos]]. Sem ele, reconstruir depois por que um commit existe fica caro. Ver [[Da história ao commit|Rastreabilidade-Da-historia-ao-commit]].

Sob trunk-based, isso pesa mais do que pesava antes. Uma história vira dez ou vinte commits espalhados pela main ao longo de dias, sem branch nomeada e sem merge commit que os agrupe. A referência na mensagem é o que mantém o conjunto rastreável. Ver [[Requisito entregue em vários commits|Rastreabilidade-Requisito-entregue-em-varios-commits]].

## Regra prática

Um commit deve caber em uma frase porque faz uma coisa só. Se a mensagem precisa de "e também", provavelmente são dois. Ver [[Commits pequenos e frequentes|Dev-Commits-pequenos-e-frequentes]].

Evite mensagens que não dizem nada: "ajustes", "correções", "wip", "revisão do PR". Elas custam o mesmo para escrever e não servem a ninguém depois.

## Verificação

<!-- DEFINIR: o padrão é verificado automaticamente (hook, validação no pipeline) ou é convenção? -->

Convenção sem verificação decai com o tempo, e a referência ao requisito é justamente o campo que mais se perde. Se a rastreabilidade importa, vale automatizar a checagem. Ver [[Referência ao ticket no commit e no PR|Rastreabilidade-Referencia-ao-ticket-no-commit-e-no-PR]].

---

[[Voltar: Processos|Dev-Processos]] | [[Inicio|Home]]