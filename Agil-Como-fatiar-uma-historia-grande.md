# Como fatiar uma história grande

Se uma história não cabe em um ciclo, o erro comum é cortá-la por camada técnica: "backend" primeiro, "frontend" depois. Isso quebra a regra de ser **valiosa**, porque nenhuma das fatias entrega algo usável sozinha. Continua sendo uma história só, agora com o dobro de cerimônia.

## Estratégias de corte

- **Por variação de regra de negócio**: o caminho principal primeiro, os casos especiais depois
- **Por operação**: criar, depois editar, depois excluir, em vez de tudo de uma vez
- **Por fluxo alternativo**: caminho feliz primeiro, tratamento de erro e exceção depois
- **Por segmento de dado**: um tipo de entrada ou formato primeiro, os demais depois
- **Por plataforma**: web primeiro, mobile depois, quando fizer sentido para o produto
- **Por profundidade**: uma versão simples que funciona ponta a ponta, refinada nas fatias seguintes
- **Por esforço de investigação**: quando ninguém sabe estimar, separe uma fatia de spike com prazo fixo e um resultado escrito, e só então fatie o resto

## Teste rápido

Cada fatia precisa, sozinha, ser demonstrável na [[Review / Demo|Agil-Review-Demo]] e passar pela [[Definition of Done|Agil-Definition-of-Done]]. Se uma fatia só faz sentido junto com outra, elas não foram cortadas: foram divididas em tarefas técnicas disfarçadas de histórias.

## Fatiar não é entregar pela metade

Uma fatia menor faz menos coisa, mas faz direito. "Só o caminho feliz" significa que o caminho feliz está testado, tratado e pronto para produção, não que os erros vão estourar na cara do usuário até a próxima fatia chegar.

Se uma fatia não puder ir para produção sozinha, esconda o que ainda não está pronto atrás de uma [[feature toggle|Dev-Trunk-based-Feature-toggles]] em vez de segurar o código integrado. Sob trunk-based, o tamanho da fatia é o que determina o tamanho do lote que vai para a main. Ver [[Trunk-based|Dev-Trunk-based]].

---

[[Voltar: Escrita de história de usuário|Agil-Escrita-de-historia-de-usuario]] | [[Inicio|Home]]