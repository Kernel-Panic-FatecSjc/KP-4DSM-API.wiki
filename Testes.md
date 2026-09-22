# Testes

Testar não é etapa separada no fim. É parte de como o código é escrito, e é o que viabiliza o build auto-testável e o build de dez minutos descritos em [[Integração contínua|Integracao-continua]].

## Onde isso acontece no fluxo

O teste vai no mesmo commit da mudança, ou muito perto dele. Não existe momento posterior reservado para escrever teste: deixado para depois, ele compete com trabalho novo e perde. Isso está na Definition of Done justamente para não depender de disciplina individual — ver [[QA|QA]].

Antes de empurrar, a suíte roda localmente. Depois, roda no pipeline para valer.

Sob trunk-based, a suíte é o que substitui a branch como rede de proteção. Por isso a pergunta ao escrever não é "quanto isso cobre?", e sim "se alguém quebrar isto daqui a seis meses, algum teste falha?".

## Pirâmide de testes

```
        /\
       /  \      E2E (poucos, lentos, caros)
      /----\
     /      \    Integração (moderados)
    /--------\
   /          \  Unitários (muitos, rápidos, baratos)
  /------------\
```

**Unitários** são rápidos e baratos de escrever e manter, e por isso formam a maioria, cobrindo lógica de negócio isolada. **Integração** verifica que as peças conversam entre si: banco, filas, chamadas entre módulos. **Ponta a ponta** valida o fluxo completo do ponto de vista do usuário, mas é lento, caro de manter e mais frágil — fica reservado aos fluxos mais críticos.

### O critério real é custo e velocidade

A pirâmide não é sobre nomenclatura. O que importa é ter muitos testes rápidos e estáveis e poucos testes lentos e frágeis, independentemente de como cada categoria é chamada. Discussão sobre onde termina o unitário e começa o de integração rende pouco; as perguntas úteis são quanto tempo esse teste leva, com que frequência ele falha por motivo alheio à mudança, e quanto trabalho dá mantê-lo.

### Cada nível encontra uma coisa diferente

Não é hierarquia de qualidade, é divisão de trabalho. O unitário pega erro de lógica; o de integração pega erro de contrato entre as peças, que é onde mora o conflito semântico; o de ponta a ponta pega o fluxo que não fecha, mesmo com todas as partes corretas.

Cobertura alta só na base deixa passar o segundo tipo, que é justamente o mais comum em sistema com muitas partes.

### Sinal de pirâmide invertida

Quando a maior parte da cobertura vem de testes de ponta a ponta, o build de dez minutos fica inviável e a suíte fica frágil, quebrando por motivos não relacionados à mudança.

Isso costuma indicar que a lógica de negócio não está isolada o bastante para ser testada em unidade. Nesse caso o problema é de desenho, não da suíte: a solução é extrair a regra para onde ela possa ser exercitada sozinha, não escrever mais testes de fluxo completo.

Teste de ponta a ponta é indispensável para o caminho que, se quebrar, para o negócio: login, checkout, o fluxo principal do produto. Poucos, bem escolhidos, sempre verdes. Se um desses ficar intermitente, precisa ser consertado ou removido, nunca tolerado.

## O que faz um teste ser bom

A cobertura existe para dar confiança de integrar rápido, não para bater porcentagem. Cobertura de 100% com testes ruins vale menos que 70% com testes que realmente pegam regressão.

**Teste bom verifica comportamento.** Teste que executa o código sem afirmar nada sobre o resultado infla a métrica e não protege ninguém. Um critério prático: quebre o comportamento de propósito e veja se algum teste falha. Se nenhum falhar, a cobertura daquele trecho é decorativa.

**Teste acoplado à implementação atrapalha.** Teste que conhece detalhe interno — ordem de chamadas, estrutura privada, nome de método intermediário — quebra a cada refatoração, mesmo quando o comportamento não muda. O time aprende que mudar código dá trabalho de arrumar teste, e passa a evitar refatorar. Isso é especialmente caro sob trunk-based, em que a integração frequente depende de mudanças pequenas e seguras.

**Teste flaky é bug de prioridade alta**, não inconveniente. O dano não é a falha em si, é o que ela ensina: depois de algumas vezes, o time passa a reexecutar o build por reflexo, e uma falha verdadeira vira mais uma que "deve ser aquele teste chato de novo". As opções são consertar ou remover, com prazo. Conviver é a pior das três.

## Testes que rodam no pre-commit

Um subconjunto pequeno e muito rápido de verificações que roda localmente antes de o commit ser criado. Feedback quase instantâneo, antes de chegar ao pipeline.

**Cabe aqui:** lint e formatação automática; testes unitários rápidos relacionados ao arquivo alterado; checagem de segredo commitado por acidente.

**Não cabe aqui:** qualquer coisa que demore mais que alguns segundos. Pre-commit lento faz as pessoas pularem o hook com `--no-verify`, o que anula o propósito — e quem pula uma vez tende a pular sempre.

Prefira corrigir a bloquear: formatação e ordenação de importação podem ser aplicadas automaticamente, em vez de recusar o commit. Reserve o bloqueio para o que exige decisão humana — teste falhando, segredo detectado.

O hook não substitui o pipeline. Ele roda na máquina de quem commita, com a configuração e o estado daquela máquina; existe para encurtar o ciclo de feedback, não para garantir nada. A verificação que vale é a do pipeline, que roda igual para todos, sobre o código integrado.

Antes de empurrar para a main, vale rodar a suíte de commit localmente — é o que evita a maior parte das quebras. Isso não precisa ser hook: hook de push que demora minutos incomoda tanto quanto pre-commit lento, e o hábito funciona melhor que a obrigação neste caso.

<!-- DEFINIR: como os hooks são instalados e mantidos sincronizados entre as máquinas do time -->

## Suíte de commit vs. suíte noturna

Nem todo teste consegue rodar dentro do orçamento do build de dez minutos. Separar as suítes por frequência resolve o conflito sem perder cobertura.

**Suíte de commit** roda a cada push e bloqueia o merge. Cobre a base da pirâmide: unitários e integração mais rápida. Precisa terminar dentro da meta de dez minutos.

**Suíte noturna** roda em horário agendado, ou por gatilho manual, sem bloquear ninguém. Cobre o que é lento: fluxo completo de ponta a ponta, desempenho e carga, compatibilidade mais ampla.

### O critério da separação

O que fica no commit é o que precisa impedir a integração de código quebrado. O que vai para a noturna é o que verifica propriedades mais amplas do sistema e cuja falha não exige parar a main na hora.

Velocidade é o fator prático, mas não é o critério em si. Teste rápido que verifica algo secundário pode sair da suíte de commit; teste um pouco mais lento que cobre o caminho crítico do produto deveria ficar.

Cada teste movido para a noturna aumenta a janela em que um problema pode passar despercebido: até doze horas, mais o tempo até alguém olhar. E a falha chega quando várias mudanças já foram integradas, o que torna a identificação da causa mais cara. Por isso a suíte noturna não é destino de teste incômodo — antes de mover, vale tentar torná-lo mais rápido ou substituí-lo por verificação equivalente na base da pirâmide.

### Quando a suíte noturna quebra

Não trava todo mundo, mas precisa ser investigada no mesmo dia, antes que se acumule e vire ruído que o time aprende a ignorar. Suíte noturna vermelha há semanas é pior que não ter suíte noturna: consome recurso, ocupa espaço no painel e não informa nada.

Como a falha cobre um conjunto de commits, o primeiro passo é reduzir o intervalo suspeito, não ler o log inteiro em busca de inspiração. Depois de identificar, vale a pergunta de sempre: dava para essa falha ter aparecido na suíte de commit?

<!-- DEFINIR: quem verifica o resultado da suíte noturna, e em que momento do dia -->

## Quando um bug escapa

Bug que chegou a produção passou por uma lacuna na suíte. O reflexo útil é escrever primeiro o teste que reproduz a falha, ver esse teste falhar e só então corrigir. Além de garantir que a correção funciona, isso impede a volta do mesmo problema e melhora a suíte no ponto em que ela comprovadamente estava fraca.

## O que não automatizar

Nem tudo compensa. Fluxo que muda toda semana, verificação visual de layout e exploração de usabilidade costumam custar mais em manutenção do que entregam em proteção. O critério é o mesmo de sempre: quanto custa manter esse teste, comparado ao prejuízo de o problema passar despercebido.

Teste manual continua existindo. Automação cobre o que se sabe verificar; exploração cobre o que ninguém pensou em perguntar, e é onde aparecem problemas de fluxo e de clareza — ver [[QA|QA]]. O que não deve sobreviver é o roteiro manual repetido a cada release: isso é candidato à automação.

---

[[Inicio|Home]]
