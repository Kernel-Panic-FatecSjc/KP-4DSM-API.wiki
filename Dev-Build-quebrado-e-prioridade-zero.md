# Build quebrado é prioridade zero

Enquanto a trunk está vermelha, ninguém consegue integrar com confiança: o problema de uma pessoa vira o problema do time inteiro.

## Regra prática

- Build quebrado na trunk interrompe qualquer outro trabalho até ser corrigido ou revertido
- Quem quebrou tem a responsabilidade primária de corrigir, e qualquer pessoa do time pode e deve ajudar
- Se a correção não for óbvia em poucos minutos, reverta o commit e investigue com calma. Trunk vermelha por muito tempo é pior que um revert
- Não se empilham novos commits sobre uma trunk quebrada, ainda que "não relacionados". Isso mistura causas e atrasa o diagnóstico
- Quem quebrou e precisou sair não deixa a main vermelha esperando. Avise alguém, ou reverta antes

## Reverter não é punição

Revert é operação de rotina, não admissão de fracasso. O código não se perde, volta em seguida corrigido, e a main fica utilizável enquanto isso.

Um time que trata revert como constrangimento acaba com pessoas tentando consertar às pressas sob pressão, o que costuma produzir a segunda quebra. A regra prática: se em cinco ou dez minutos não estiver claro o que houve, reverta.

## Sinais de que a regra virou letra morta

- O canal do build tem notificações vermelhas antigas que ninguém abriu
- Alguém pergunta "a main está quebrada?" antes de começar a trabalhar
- Existe um teste que "sempre falha" e todo mundo sabe qual é
- O revert é evitado porque dá trabalho explicar

Qualquer um desses indica que o time já se acostumou com o vermelho. Nesse ponto o problema não é o build, é a confiança nele. Ver [[Build auto-testável|Dev-Integracao-continua-Build-auto-testavel]].

## Por que isso não é exagero

Trunk quebrada bloqueia deploys — ver [[Deploy|Dev-Deploy]] — e corrói a confiança do time no próprio pipeline. Quando build quebrado vira algo normal e demorado de corrigir, o sinal verde deixa de significar alguma coisa, e todo o resto da integração contínua vem abaixo junto.

Sob [[Trunk-based|Dev-Trunk-based]] o custo é maior do que sob feature branch. Não existe o refúgio de continuar trabalhando na própria branch enquanto a main está quebrada: todo mundo integra ali, então todo mundo para.

## Prevenção

Rodar a suíte localmente antes de empurrar resolve a maior parte dos casos. Ver [[Testes que rodam no pre-commit|Dev-Estrategia-de-testes-automatizados-Testes-que-rodam-no-pre-commit]].

Se a mesma área quebra com frequência, o assunto é da [[Retrospectiva|Agil-Retrospectiva]], não de mais uma correção pontual.

---

[[Voltar: Integração contínua|Dev-Integracao-continua]] | [[Inicio|Home]]