# Padrões de código e convenções

Convenções compartilhadas reduzem o esforço de ler código de outra pessoa e deixam o [[Code review|Dev-Code-review]] mais rápido, porque liberam o revisor para olhar lógica em vez de estilo.

## O que costuma valer a pena padronizar

- Formatação e lint, automatizados. De preferência aplicados nos [[Testes que rodam no pre-commit|Dev-Testes-que-rodam-no-pre-commit]], não discutidos manualmente em review
- Convenção de nomenclatura de arquivos, classes, funções e variáveis
- Estrutura de pastas e onde cada tipo de código vive
- Padrão de tratamento de erro e de log. Ver [[Observabilidade e logs|Dev-Observabilidade-e-logs]]
- Convenções específicas da stack do projeto

## Consistência vale mais que a escolha em si

Para a maior parte dessas decisões, qualquer opção razoável funciona. O ganho vem de todo mundo fazer igual, não da opção escolhida.

Por isso o critério para adotar um padrão novo não é ele ser melhor, é ser melhor o bastante para justificar a mudança do que já existe. Código que segue a convenção antiga de forma consistente é preferível a um sistema com metade em cada estilo.

## Automatize o que puder ser automatizado

Regra que só existe em texto é aplicada de forma desigual e vira comentário de review. Formatação, ordem de importação, limite de linha e a maior parte das convenções sintáticas cabem em ferramenta.

O que sobra para o texto é o que a ferramenta não verifica: onde colocar cada tipo de código, como tratar erro, quando criar abstração. Essas merecem exemplo, porque descrição abstrata não é seguida.

## Mudar um padrão

Quando o time decidir mudar uma convenção, decida também o que fazer com o código existente. Três opções, todas legítimas: converter tudo de uma vez, em commit próprio e separado de qualquer mudança de comportamento; converter aos poucos, à medida que cada área for tocada; ou deixar o antigo como está e aplicar a regra só ao novo.

O que não funciona é não decidir. Ver [[Gestão de dívida técnica|Dev-Gestao-de-divida-tecnica]].

## Como manter isso vivo

Quando houver desacordo real, resolve-se uma vez, registra-se aqui, e o time segue. Reabrir a discussão a cada PR é desperdício, e é o sinal de que a decisão não foi registrada.

Se uma convenção é sistematicamente ignorada, ela deveria ser removida da lista ou automatizada. Regra que ninguém segue e ninguém cobra só ocupa espaço e enfraquece as demais.

## Convenções do projeto

<!-- DEFINIR: registrar aqui, ou linkar, as convenções específicas da stack e a configuração de lint -->

---

[[Voltar: arquitetura|Dev-arquitetura]] | [[Inicio|Home]]