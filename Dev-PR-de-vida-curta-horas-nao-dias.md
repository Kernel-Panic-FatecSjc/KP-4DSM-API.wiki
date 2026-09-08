# PR de vida curta (horas, não dias)

O modelo padrão de revisão do time: PR pequeno, aberto e fechado no mesmo dia. Isso só é viável porque os commits já são pequenos. Ver [[Commits pequenos e frequentes|Dev-Commits-pequenos-e-frequentes]].

## Como manter curto

- Um PR corresponde a um commit lógico, não a uma feature inteira
- Avise o time ao abrir. Revisão rápida depende de resposta rápida
- Revisar o PR de outra pessoa vem antes de começar algo novo seu
- PR demorando para ser revisado é sinal de time sobrecarregado, não de que a revisão pode esperar

## Revisar é interrupção barata

Deixar um PR esperando para não interromper o próprio trabalho parece eficiente e não é: enquanto ele espera, o código está fora da main divergindo do resto, e quem abriu ou fica parado ou começa outra coisa em cima do que ainda não foi aceito.

Quinze minutos de revisão custam menos ao time do que um dia de espera. A regra prática é revisar na próxima pausa natural, não no fim do dia.

## Quando o PR chega grande

Devolver pedindo divisão custa caro depois de pronto, e por isso quase nunca acontece — o que faz o PR grande ser aprovado sem leitura de verdade.

A solução é anterior: combinar o fatiamento antes de escrever. Ver [[Análise e design técnico|Dev-Analise-e-design-tecnico]]. Se já chegou grande, revisar em par, junto com quem escreveu, costuma render mais que comentário assíncrono.

## O que fazer quando surge um problema maior na revisão

Se o revisor identificar algo que exija discussão longa, não trave o PR nela. Extraia a dúvida para conversa separada ou para uma sessão de pair, e deixe o PR original seguir; ou feche-o e reabra menor.

Vale distinguir o que bloqueia do que é melhoria. Bloqueia o que está errado, inseguro ou quebra contrato. O resto pode virar item separado, e aprovar com ressalva registrada é preferível a segurar código correto por preferência.

## Aprovação não é carimbo

PR curto reduz o esforço de revisar, e é justamente por isso que aprovar sem ler fica fácil. Aprovação sem leitura é pior do que revisão nenhuma, porque cria a impressão de que houve verificação.

Se o volume de PRs tornar isso inevitável, o problema é de capacidade do time, e o caminho é pair ou [[Review pós-merge|Dev-Review-pos-merge]] para o que é de baixo risco.

## Quando o PR nem é necessário

Para mudança de risco muito baixo, o PR pode custar mais do que entrega. Ver [[Review pós-merge|Dev-Review-pos-merge]] e [[Pair / mob programming|Dev-Pair-mob-programming]], que dispensam a espera por natureza.

---

[[Voltar: Code review sem PR longo|Dev-Code-review-sem-PR-longo]] | [[Inicio|Home]]