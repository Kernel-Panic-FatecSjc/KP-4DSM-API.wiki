# Feature toggles

Uma chave que liga e desliga um comportamento em tempo de execução, sem precisar de novo deploy. É a principal ferramenta que permite integrar código incompleto na trunk sem expor nada quebrado ao usuário. Ver [[Commits pequenos e frequentes|Dev-Commits-pequenos-e-frequentes]].

## Tipos comuns

- **Release toggle**: esconde funcionalidade em desenvolvimento até estar pronta. Vida curta, dias ou semanas
- **Ops toggle**: liga e desliga algo por segurança operacional, como uma integração instável. Pode viver mais tempo
- **Experiment toggle**: controla exposição parcial para teste A/B
- **Permission toggle**: controla acesso por tipo de usuário ou plano

Os dois primeiros são temporários e devem sair. Os dois últimos são parte do produto e ficam enquanto fizerem sentido. Confundir os quatro é a origem da bagunça: uma release toggle tratada como permanente nunca é removida.

## Toda toggle nasce com data de validade

Ao criar uma release toggle, registre três coisas: quem é o responsável, qual a condição para removê-la e até quando. Sem isso, a remoção depende de alguém lembrar, e ninguém lembra.

Isso está na [[Definition of Done|Agil-Definition-of-Done]] justamente para não virar item de boa vontade.

## Por que toggle esquecida é cara

Cada toggle ativa dobra os caminhos possíveis do código. Duas toggles independentes na mesma área geram quatro combinações, e apenas algumas foram testadas de verdade.

O custo não é a linha do `if`. É que ninguém mais consegue afirmar com segurança como o sistema se comporta, porque isso depende de um estado de configuração que vive fora do código. Trate a limpeza como parte da [[Gestão de dívida técnica|Dev-Gestao-de-divida-tecnica]].

## Como escrever código com toggle

- Um ponto de decisão, o mais alto possível, em vez de `if` espalhado por várias camadas
- O caminho novo e o antigo permanecem funcionais enquanto a toggle existir. Código morto atrás de toggle desligada apodrece
- O padrão é desligado. Toggle que nasce ligada não protege ninguém
- Nome que diz o que ela controla, não o número do ticket

## Remoção é parte da entrega

Remover uma toggle significa apagar o caminho antigo e o ponto de decisão, não apenas fixar o valor como verdadeiro. Toggle "removida" que virou constante continua sendo bifurcação no código.

O momento de remover é quando ela está ligada para todo mundo e estável há tempo suficiente para que ninguém pense em desligá-la. A partir daí, ela deixou de ser rede de proteção e virou peso.

## Toggle não substitui teste

O código atrás da toggle precisa estar testado com ela ligada, senão a validação só acontece no dia em que for liberada. Ver [[Estratégia de testes automatizados|Dev-Estrategia-de-testes-automatizados]].

Vale também garantir que o caminho antigo continua testado enquanto existir, já que ele ainda é o que está em produção.

## Operação

<!-- DEFINIR: onde as toggles são configuradas, e quem pode alterá-las em produção -->

Mudança de toggle em produção é mudança de comportamento em produção. Vale registrar quem alterou e quando, pelo mesmo motivo que se registra um deploy. Ver [[Deploy|Dev-Deploy]].

---

[[Voltar: Trunk-based|Dev-Trunk-based]] | [[Inicio|Home]]