# Estrutura padrão

## Título da história

Frase curta, no imperativo, que resume a entrega. Por exemplo: "Permitir exportação de relatório em CSV". Descreva o resultado, não a implementação: "Criar endpoint de exportação" fala do meio e esconde o fim.

## Corpo

```
Como [persona ou tipo de usuário]
Quero [ação ou funcionalidade]
Para [benefício ou motivo]
```

O "para" é a parte mais importante e a mais esquecida. Sem o motivo é fácil implementar a ação errada, e é justamente o motivo que permite ao Dev Team propor uma solução melhor quando a ação pedida não é a ideal.

O "como" também merece atenção. "Como usuário" não diz nada: quase toda funcionalidade tem um usuário. Nomeie o papel concreto, porque a necessidade do administrador financeiro raramente é a mesma do cliente final.

## Exemplo preenchido

```
Título: Permitir exportação de relatório em CSV

Como analista financeiro
Quero exportar o relatório mensal em CSV
Para conciliar os valores na planilha que uso no fechamento
```

Repare que o "para" revela o que o título não dizia: o arquivo vai ser aberto em planilha, o que traz consequências para separador decimal, codificação e formato de data. Sem o motivo, essas decisões cairiam na mão de quem implementa, sem contexto para acertá-las.

## Critérios de aceite

Escritos no formato Dado/Quando/Então:

```
Dado [contexto ou estado inicial]
Quando [ação realizada]
Então [resultado esperado]
```

Ver [[Critérios de aceite|Agil-Criterios-de-aceite]] para mais detalhes, e [[Regras de negócio vs. critério de aceite|Agil-Regras-de-negocio-vs-criterio-de-aceite]] para não confundir os dois.

## Campos obrigatórios no card

<!-- DEFINIR: quais campos do board são obrigatórios? Ex.: épico, requisito de origem, responsável pelo aceite, estimativa -->

---

[[Voltar: Escrita de história de usuário|Agil-Escrita-de-historia-de-usuario]] | [[Inicio|Home]]