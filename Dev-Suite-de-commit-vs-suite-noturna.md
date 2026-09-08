# Suíte de commit vs. suíte noturna

Nem todo teste consegue rodar dentro do orçamento do [[Build de dez minutos|Dev-Build-de-dez-minutos]]. Separar as suítes por frequência resolve o conflito sem perder cobertura.

## Suíte de commit

Roda a cada push e faz parte do [[Pipeline CI/CD|Dev-Pipeline-CI-CD]] que bloqueia o merge. Cobre a base da [[Pirâmide de testes|Dev-Piramide-de-testes]]: unitários e integração mais rápida. Precisa terminar dentro da meta de dez minutos.

## Suíte noturna

Roda em horário agendado, ou por gatilho manual, sem bloquear ninguém. Cobre o que é lento: fluxo completo de ponta a ponta, desempenho e carga, compatibilidade mais ampla.

## O critério da separação

O que fica no commit é o que precisa impedir a integração de código quebrado. O que vai para a noturna é o que verifica propriedades mais amplas do sistema e cuja falha não exige parar a main na hora.

Velocidade é o fator prático, mas não é o critério em si. Teste rápido que verifica algo secundário pode sair da suíte de commit; teste um pouco mais lento que cobre o caminho crítico do produto deveria ficar.

## O que a separação custa

Cada teste movido para a noturna aumenta a janela em que um problema pode passar despercebido: até doze horas, mais o tempo até alguém olhar. E a falha chega quando várias mudanças já foram integradas, o que torna a identificação da causa mais cara.

Por isso a suíte noturna não é destino de teste incômodo. Antes de mover, vale tentar torná-lo mais rápido ou substituí-lo por verificação equivalente na base da pirâmide. Ver [[Build de dez minutos|Dev-Build-de-dez-minutos]].

## Quando a suíte noturna quebra

Diferente do build de commit, não trava todo mundo. Ver [[Build quebrado é prioridade zero|Dev-Build-quebrado-e-prioridade-zero]].

Ainda assim precisa ser investigada no mesmo dia, antes que se acumule e vire ruído que o time aprende a ignorar. Suíte noturna vermelha há semanas é pior que não ter suíte noturna: consome recurso, ocupa espaço no painel e não informa nada.

Vale definir quem olha o resultado pela manhã. Sem dono, ninguém olha — cada pessoa presume que outra já viu.

<!-- DEFINIR: quem verifica o resultado da suíte noturna, e em que momento do dia -->

## Como descobrir a causa

Como a falha cobre um conjunto de commits, o primeiro passo é reduzir o intervalo suspeito, e não ler o log inteiro em busca de inspiração. Se a suíte rodar em execuções intermediárias, ou puder ser disparada manualmente sobre commits específicos, a busca fica curta.

Depois de identificar, vale a pergunta de sempre: dava para essa falha ter aparecido na suíte de commit? Às vezes sim, com um teste mais barato no nível certo.

---

[[Voltar: Estratégia de testes automatizados|Dev-Estrategia-de-testes-automatizados]] | [[Inicio|Home]]