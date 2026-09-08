# Keystone interface

Em uma mudança grande, dividida em vários commits pequenos, o keystone é a última peça que ativa o novo comportamento — como a pedra-chave de um arco, que só torna a estrutura funcional quando é colocada.

## Como usar

Ao dividir uma mudança grande, como uma nova integração externa, a maior parte do trabalho pode entrar inerte: código novo que existe mas ainda não é chamado por ninguém, ou que está atrás de uma [[feature toggle|Dev-Feature-toggles]] desligada.

O commit keystone é o que liga esse trabalho ao restante do sistema. Costuma ser o que ativa a toggle, ou o que troca a chamada antiga pela nova.

## Padrão comum: a interface por último

O caso clássico é construir uma funcionalidade de trás para frente. O modelo, a lógica e a persistência entram primeiro, e nada disso é alcançável pelo usuário porque a tela, a rota ou o item de menu ainda não existem.

A peça final é a interface — o botão, o endpoint, o link. Enquanto ela não está lá, todo o resto pode ser integrado e revisado sem risco, porque não há caminho até ele.

## Por que isso ajuda

Permite revisar e integrar a maior parte do trabalho aos poucos, com risco baixo, e concentrar atenção extra de revisão no único commit que de fato muda o comportamento em produção. Ver [[Code review|Dev-Code-review]].

Também torna a reversão trivial: desfazer o keystone devolve o sistema ao estado anterior sem tocar em nada do que já foi integrado.

## Quando preferir isto a uma toggle

O keystone é mais simples: não exige infraestrutura de configuração, nem registro, nem remoção posterior. Funciona bem quando o único ponto de entrada é um só e o "ligar" pode ser um commit.

A toggle é melhor quando é preciso ligar e desligar sem deploy, liberar para parte dos usuários, ou reverter em segundos durante um incidente. Ver [[Feature toggles|Dev-Feature-toggles]].

Nada impede combinar os dois: a interface entra por último e ainda assim consulta uma toggle.

## O risco: código inerte esquecido

Se o keystone nunca é colocado, o que sobra é código morto que ninguém executa e que passa a ser mantido, refatorado e lido sem propósito. Ao contrário da toggle, aqui não há nem um registro dizendo que aquilo está pendente.

Combine desde o início até quando o keystone entra. Se a mudança for cancelada, o caminho é remover o que foi integrado, não deixá-lo dormindo. Ver [[Gestão de dívida técnica|Dev-Gestao-de-divida-tecnica]].

---

[[Voltar: Trunk-based|Dev-Trunk-based]] | [[Inicio|Home]]