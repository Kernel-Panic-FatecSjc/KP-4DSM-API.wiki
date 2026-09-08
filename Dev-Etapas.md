# Etapas

O caminho técnico que uma história percorre depois de sair do [[Fluxo agil|Agil-Fluxo-agil]] e entrar em desenvolvimento.

```
Ciclo Agil (planejamento do dia a dia técnico)
  → Análise e design técnico
  → Implementação
  → Code review
  → Testes
  → Homologação
  → Deploy
```

Em um modelo [[Trunk-based|Dev-Trunk-based]], essas etapas acontecem em ciclos curtos e frequentes por história, e não em uma esteira sequencial que processa várias histórias de uma vez.

## Etapa não é fase

O diagrama mostra ordem lógica, não um portão por caixa. Na prática as etapas se sobrepõem: o teste é escrito junto com a implementação, o review acontece em par enquanto o código é escrito, e o deploy é consequência do build verde.

Uma história pequena percorre tudo isso em um dia, várias vezes. Se cada etapa virar entrega formal para a seguinte, o fluxo volta a ser sequencial e o lote cresce em cada fronteira.

## Etapas e processos

Esta seção descreve **quando** cada coisa acontece. As regras que valem em cada momento — como nomear um commit, como revisar, quando usar toggle — estão em [[Processos|Dev-Processos]].

Code review e testes aparecem nos dois lugares por isso: aqui como posição no fluxo, lá como prática.

## Nesta seção

- [[Ciclo Agil|Dev-Ciclo-Agil]]
- [[Análise e design técnico|Dev-Analise-e-design-tecnico]]
- [[Implementação|Dev-Implementacao]]
- [[Code review|Dev-Code-review]]
- [[Testes|Dev-Testes]]
- [[Homologação|Dev-Homologacao]]
- [[Deploy|Dev-Deploy]]

---

[[Voltar: Processos de desenvolvimento|Processos-de-desenvolvimento]] | [[Inicio|Home]]