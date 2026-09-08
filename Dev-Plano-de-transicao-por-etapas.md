# Plano de transição por etapas

Migração funciona melhor incremental do que como decreto de um dia para o outro.

## Antes de começar

Confirme que os [[Pré-requisitos técnicos|Dev-Pre-requisitos-tecnicos]] estão razoavelmente atendidos, principalmente suíte confiável e deploy automatizado. Sem isso, as etapas abaixo removem a proteção da branch sem colocar nada no lugar.

## Etapas sugeridas

1. **Reduzir o tempo de vida das branches**: antes de eliminar a branch de feature, limite o prazo máximo aceito, por exemplo dois ou três dias
2. **Praticar feature toggle em caso simples**: escolha uma funcionalidade pequena para exercitar o padrão. Ver [[Feature toggles|Dev-Feature-toggles]]
3. **Encurtar o PR**: adotar [[PR de vida curta (horas, não dias)|Dev-PR-de-vida-curta-horas-nao-dias]] como meta do time
4. **Eliminar a branch no caso comum**: integrar direto na trunk, reservando [[Quando ainda cabe uma branch curta|Dev-Quando-ainda-cabe-uma-branch-curta]] para exceções
5. **Consolidar o hábito**: revisitar as [[Regras da main|Dev-Regras-da-main]] e ajustar o que não estiver funcionando

## Por que essa ordem

Cada etapa exercita a habilidade que a próxima exige. Reduzir o tempo de vida da branch força o fatiamento; fatiar bem torna a toggle necessária; com toggle e fatia pequena, o PR curto vira consequência; e nesse ponto a branch já não está fazendo trabalho nenhum.

Tentar a etapa 4 primeiro é o erro comum. Sem as habilidades anteriores, o time integra pela metade na main e conclui que trunk-based não funciona.

## Como saber que dá para avançar

Avance quando a etapa atual estiver acontecendo sem esforço consciente, e não quando o prazo do plano vencer.

Sinais práticos: na etapa 1, quase nenhuma branch passa do limite; na 2, alguém propõe usar toggle sem que seja preciso lembrar; na 3, PR de mais de um dia virou exceção comentada.

Se uma etapa não avança depois de algumas semanas, o obstáculo costuma ser um pré-requisito que falta, não falta de disciplina. Ver [[Diagnóstico do fluxo atual|Dev-Diagnostico-do-fluxo-atual]].

## O que não muda de uma vez

Alguns hábitos sobrevivem à mudança das regras e precisam de atenção específica:

- Segurar commit até o código ficar apresentável
- Abrir branch para "não atrapalhar ninguém"
- Tratar homologação como portão obrigatório. Ver [[Homologação|Dev-Homologacao]]
- Manter branch separada para correção urgente. Ver [[Gestão de bugs e hotfix|Dev-Gestao-de-bugs-e-hotfix]]

Nenhum deles aparece como decisão; aparecem como exceção pontual, uma de cada vez.

## Cuidado

Não pule etapas por pressão de prazo. Migrar rápido demais, sem consolidar o hábito anterior, é a forma mais comum de o time voltar ao modelo antigo em silêncio.

Vale acompanhar isso nas primeiras retrospectivas, com número em vez de impressão. Ver [[Métricas de acompanhamento|Dev-Metricas-de-acompanhamento]] e [[Retrospectiva|Agil-Retrospectiva]].

---

[[Voltar: Migração: de feature branch para trunk|Dev-Migracao-de-feature-branch-para-trunk]] | [[Inicio|Home]]