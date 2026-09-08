# Pirâmide de testes

```
        /\
       /  \      E2E (poucos, lentos, caros)
      /----\
     /      \    Integração (moderados)
    /--------\
   /          \  Unitários (muitos, rápidos, baratos)
  /------------\
```

## Por que essa proporção

Testes unitários são rápidos e baratos de escrever e manter, e por isso formam a maioria, cobrindo lógica de negócio isolada.

Testes de integração verificam que as peças conversam entre si: banco, filas, chamadas entre módulos.

Testes de ponta a ponta validam o fluxo completo do ponto de vista do usuário, mas são lentos, caros de manter e mais frágeis. Ficam reservados aos fluxos mais críticos.

## O critério real é custo e velocidade

A pirâmide não é sobre nomenclatura. O que importa é ter muitos testes rápidos e estáveis e poucos testes lentos e frágeis, independentemente de como cada categoria é chamada.

Discussão sobre onde termina o unitário e começa o de integração rende pouco. As perguntas úteis são outras: quanto tempo esse teste leva, com que frequência ele falha por motivo alheio à mudança, e quanto trabalho dá mantê-lo.

## Sinal de pirâmide invertida

Quando a maior parte da cobertura vem de testes de ponta a ponta, o [[Build de dez minutos|Dev-Build-de-dez-minutos]] fica inviável e a suíte fica frágil, quebrando por motivos não relacionados à mudança.

Isso costuma indicar que a lógica de negócio não está isolada o bastante para ser testada em unidade. Nesse caso o problema é de desenho, e não da suíte: a solução é extrair a regra para onde ela possa ser exercitada sozinha, não escrever mais testes de fluxo completo.

## Cada nível encontra uma coisa diferente

Não é hierarquia de qualidade, é divisão de trabalho. O unitário pega erro de lógica; o de integração pega erro de contrato entre as peças, que é onde mora o conflito semântico; o de ponta a ponta pega o fluxo que não fecha, mesmo com todas as partes corretas.

Cobertura alta só na base deixa passar o segundo tipo, que é justamente o mais comum em sistema com muitas partes. Ver [[Conflitos semânticos: o que o merge não pega|Dev-Conflitos-semanticos-o-que-o-merge-nao-pega]].

## Onde cada nível roda

Os testes rápidos rodam a cada commit; os lentos, com menos frequência. Essa separação é o que mantém o feedback curto sem abrir mão da cobertura. Ver [[Suíte de commit vs. suíte noturna|Dev-Suite-de-commit-vs-suite-noturna]].

## Quando um teste de ponta a ponta é indispensável

Para o caminho que, se quebrar, para o negócio: login, checkout, o fluxo principal do produto. Poucos, bem escolhidos, sempre verdes.

Se um desses ficar intermitente, ele precisa ser consertado ou removido, nunca tolerado. Ver [[Build auto-testável|Dev-Build-auto-testavel]].

---

[[Voltar: Estratégia de testes automatizados|Dev-Estrategia-de-testes-automatizados]] | [[Inicio|Home]]