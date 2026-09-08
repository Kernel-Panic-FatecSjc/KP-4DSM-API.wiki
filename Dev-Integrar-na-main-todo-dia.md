# Integrar na main todo dia

Regra prática: nenhum trabalho fica isolado do resto do código por mais de um dia. É isso que diferencia CI de ter uma ferramenta de CI. Ver [[O que é CI de verdade (e o que não é)|Dev-O-que-e-CI-de-verdade-e-o-que-nao-e]].

## Integrar é nos dois sentidos

Empurrar o próprio código é metade. A outra é puxar o dos outros com frequência: quem só empurra no fim do dia e nunca atualiza a cópia local continua acumulando divergência, só que sem perceber.

Puxar de manhã e algumas vezes ao longo do dia é o hábito que sustenta o resto.

## Como viabilizar na prática

- Fatiar o trabalho em [[Commits pequenos e frequentes|Dev-Commits-pequenos-e-frequentes]] que façam sentido sozinhos
- Trabalho incompleto vai para a trunk atrás de [[Feature toggles|Dev-Feature-toggles]], em vez de ficar represado
- Mudança de contrato de dado usa [[Parallel change (expand / contract)|Dev-Parallel-change-expand-contract]], que permite integração incremental
- Substituição demorada de componente usa [[Branch by abstraction|Dev-Branch-by-abstraction]]
- Tarefa que não cabe em commits diários provavelmente está grande demais. Reveja o fatiamento em [[Como fatiar uma história grande|Agil-Como-fatiar-uma-historia-grande]]

## Um dia é o teto, não a meta

A regra existe para dar um limite claro, não para autorizar a espera de um dia inteiro. Sempre que um trecho funcionar e o build passar, ele pode ir. Várias integrações por dia é o alvo.

O critério não é "a história está pronta", é "isto não quebra nada e faz sentido sozinho".

## O que isso evita

Divergência acumulada. Cada dia sem integrar é mais um dia de distância entre o seu código e o de todo mundo, e essa distância cresce mais rápido do que parece: não é só o que você escreveu, é a combinação com o que os outros escreveram no mesmo período.

Boa parte dessa divergência não aparece no diff. Ver [[Conflitos semânticos: o que o merge não pega|Dev-Conflitos-semanticos-o-que-o-merge-nao-pega]].

## As desculpas mais comuns

- **"Ainda não está pronto"**: use toggle. Pronto para integrar não é o mesmo que pronto para o usuário
- **"Está feio, vou limpar antes"**: limpe na main, em outro commit
- **"Vai quebrar o build de alguém"**: se quebra, não está pronto para integrar de qualquer forma
- **"É só mais um dia"**: costuma ser o primeiro de três

Nenhuma delas é má-fé. Todas são o mesmo reflexo, herdado do fluxo de branch, de só mostrar o trabalho quando ele estiver apresentável.

## Quando realmente não dá

Existe caso em que a mudança não tem passo intermediário seguro, e aí uma branch curta é aceitável. Ver [[Quando ainda cabe uma branch curta|Dev-Quando-ainda-cabe-uma-branch-curta]].

O que faz diferença é isso ser exceção reconhecida, com prazo, e não o padrão silencioso de sempre.

---

[[Voltar: Integração contínua|Dev-Integracao-continua]] | [[Inicio|Home]]