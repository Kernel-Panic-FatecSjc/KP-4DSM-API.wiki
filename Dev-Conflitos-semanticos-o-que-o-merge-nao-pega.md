# Conflitos semânticos: o que o merge não pega

Merge sem conflito de texto não significa que o código continua correto. Duas mudanças podem alterar arquivos diferentes, sem nenhum conflito textual, e ainda assim quebrar o comportamento do sistema quando combinadas.

## Exemplos comuns

- Uma pessoa renomeia um campo; outra adiciona código novo usando o nome antigo, em arquivo diferente
- Uma pessoa muda o comportamento de uma função; outra escreve uma chamada que dependia do comportamento anterior
- Duas mudanças corretas isoladamente violam juntas uma regra de negócio, como duas validações que deveriam ser mutuamente exclusivas
- Uma pessoa aperta uma validação de entrada; outra adiciona um fluxo que passa dados que a validação nova rejeita
- Uma pessoa altera o valor padrão de uma configuração; outra escreve código assumindo o padrão antigo

## Por que o compilador não salva

Em linguagem de tipagem estática, parte desses casos aparece na compilação: o nome do campo renomeado não existe mais e o build falha. Isso cobre o erro de referência, não o de significado.

Mudança de contrato semântico — a função passa a retornar lista vazia em vez de nulo, o campo passa a estar em centavos em vez de reais, a validação passa a ser obrigatória — compila perfeitamente e quebra em execução. É por isso que a defesa é teste que exercita comportamento, não verificação estática.

## Por que isso reforça a integração frequente

Quanto mais tempo passa entre integrações, mais mudanças se acumulam sem terem sido testadas juntas. E conflito semântico só aparece quando o código roda: não está no diff, não está no review.

Integrar todo dia reduz a janela em que duas mudanças incompatíveis convivem sem se encontrar. Ver [[Integrar na main todo dia|Dev-Integrar-na-main-todo-dia]] e [[Build auto-testável|Dev-Build-auto-testavel]], que precisa ter cobertura real, não apenas compilação.

## O que reduz a incidência

- Avisar antes de mudar o que é compartilhado: contrato, interface, valor padrão. A [[Daily|Agil-Daily]] costuma ser o lugar
- Usar [[Parallel change (expand / contract)|Dev-Parallel-change-expand-contract]] quando o contrato muda, em vez de trocar de uma vez
- Manter testes que verificam comportamento nos pontos de junção entre módulos, que é onde esses conflitos se manifestam
- Puxar da main com frequência, e não só na hora de empurrar

## Quando acontecer

O primeiro passo é o mesmo de qualquer main vermelha: reverter ou corrigir rápido. Ver [[Build quebrado é prioridade zero|Dev-Build-quebrado-e-prioridade-zero]].

Depois vale a pergunta de segunda ordem: por que a suíte não pegou isso antes? Conflito semântico que chega a produção quase sempre indica um ponto de junção sem teste, e o teste que faltava é mais barato de escrever no momento em que se descobre qual é.

---

[[Voltar: Integração contínua|Dev-Integracao-continua]] | [[Inicio|Home]]