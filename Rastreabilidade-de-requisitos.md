# Processo de Rastreabilidade no Desenvolvimento

Esta página na wiki descreve o fluxo de desenvolvimento da equipe Kernel-Panic, processo que garante rastreabilidade no desenvolvimento de software. Aqui serão trabalhadas boas práticas, padrões esperados do time, e de que forma funciona nossa rastreabilidade.

## 1 - Definição dos requisitos

Está fase engloba as 3 etapas que a nossa equipe utiliza na elucidação de requisitos.

As três etapas podem ser feitas por qualquer um do time e representa como nosso time lida com a demanda bruta.

### 1 - Análise de requisitos

Aqui é onde se transforma a demanda bruta, vontade do cliente, ou mesmo um requisito técnico em um requisito apropriadamente documentado e registrado, contendo origem, a descrição e se ele é funcional, não funcional ou não funcional. (Isso não tem valor direto ao cliente, mas ajuda nossa equipe a rastrear os requisitos que agregam valor diretamente ao cliente, ou requisitos que são dependências técnicas, requisitos de qualidade e afins)

### 2 - Grooming de requisitos

Nessa etapa se pega os requisitos e os compara com o todo, verifica se os requisitos documentados fazem sentido, existe erro de interpretação, se o requisito está claro a ambas a partes.

### 3 - Aprovação pelo time

Nessa etapa a equipe trabalha para validar os requisitos documentados e propostos, verificam se fazem sentidos com a proposta do projeto, demanda do cliente, se estão documentados de acordo com o padrão proposto ou se estão vagos, caso não sejam aprovados voltam para fase de análise, caso aprovados eles serão etiquetados com códigos numéricos de 01 - N, e Possuem RF, RNF, RT. Respectivamente, Requisito Funcional, Requisito Nao Funcional, e Requisito Técnico.

Neste padrão: RF1, RNF11, RT101

Para fins de organização os requisitos devem ser armazenados no Taiga, para vinculação de seus devidos épicos, user storys e itens associados. Para fins de documentação os requisitos devem ser armazenados em um arquivo "requitos.md" na pasta docs do projeto.

### Boas Práticas

Cada tarefa deve ter seu requisito vinculado, nossa pipeline fara a conferência automática se o requisito existe e registrará os commits e só serão permitidos commits com um requisito vinculado.