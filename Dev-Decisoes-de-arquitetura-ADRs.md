# Decisões de arquitetura (ADRs)

Um ADR (Architecture Decision Record) registra uma decisão técnica importante, o contexto em que foi tomada e as alternativas consideradas, para que ninguém precise adivinhar depois por que aquilo foi feito daquele jeito.

## Quando escrever um ADR

- Escolha entre abordagens concorrentes, com trade-offs reais
- Adoção de dependência ou biblioteca de peso
- Mudança estrutural em [[Modelo de dados|Dev-Modelo-de-dados]] ou [[Integrações externas|Dev-Integracoes-externas]]
- Decisão que, questionada daqui a um ano, exigiria mais do que "porque sim" como resposta
- Decisão de não fazer algo, quando a alternativa era plausível e vai voltar à pauta

Decisão pequena e local, contida em uma função e sem impacto amplo, não precisa desse formalismo. Ver [[Análise e design técnico|Dev-Analise-e-design-tecnico]].

## Formato sugerido

```
# ADR NNNN: título curto da decisão

Status: proposto / aceito / substituído por ADR-XXXX
Data: AAAA-MM-DD
Contexto: qual problema motivou essa decisão
Decisão: o que foi decidido
Alternativas consideradas: o que mais foi avaliado, e por que não foi escolhido
Consequências: o que essa decisão implica, positivo e negativo
```

ADR não é editado depois de aceito. Se a decisão muda, cria-se um novo que referencia e substitui o anterior, preservando o histórico.

## O contexto é a parte que envelhece bem

Daqui a dois anos, ninguém vai discordar do que foi decidido: vai discordar por não saber o que se sabia na época. Registre a restrição que existia — prazo, time pequeno, dependência que não podia mudar, informação que faltava — porque é isso que distingue uma decisão errada de uma decisão razoável em circunstância diferente.

Alternativa descartada tem o mesmo valor. Sem ela, alguém vai propor exatamente o que já foi avaliado e rejeitado, e a discussão recomeça do zero.

## Consequências negativas não são opcionais

Toda escolha arquitetural tem custo. ADR que lista apenas benefícios não registrou uma decisão, registrou uma justificativa, e é inútil no momento em que o custo aparece — porque ninguém sabe se ele foi previsto ou se é surpresa.

Escrever o lado ruim também facilita a substituição depois: quando o custo previsto se tornar insuportável, o novo ADR já tem de onde partir.

## Escrever antes ou depois

Escrever antes da implementação, com status proposto, funciona quando há discordância real no time: o texto organiza a discussão. Escrever depois, com a decisão já tomada na prática, funciona para o caso comum e evita transformar o ADR em portão de aprovação.

O que não vale é escrever muito depois. Passadas algumas semanas, o contexto já se perdeu e o que sai é reconstrução, não registro.

## Onde ficam

<!-- DEFINIR: os ADRs ficam no repositório, em /docs/adr, ou aqui na wiki? -->

Manter no repositório tem a vantagem de versionar junto com o código e passar pelo mesmo review. Manter na wiki tem a vantagem da busca. Escolha um dos dois: ADR espalhado entre os dois lugares não é encontrado em nenhum.

---

[[Voltar: arquitetura|Dev-arquitetura]] | [[Inicio|Home]]