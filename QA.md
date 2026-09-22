# QA

Qualidade não é etapa no fim do fluxo, é propriedade de como o time trabalha. Esta página reúne o papel do QA, os critérios de entrada e saída de uma história, a homologação e o tratamento de bugs.

## O papel

Responsável pela estratégia de qualidade do time. O papel não é achar bugs no fim, é fazer com que qualidade faça parte do processo desde o começo.

- Ajudar a definir critérios de aceite testáveis, junto com o PO e o time de desenvolvimento
- Levantar caso de borda no refinamento, quando ainda é barato tratá-lo
- Definir e manter a estratégia de [[Testes|Testes]] automatizados
- Garantir que a Definition of Done inclua critérios reais de qualidade
- Participar da homologação antes de releases mais sensíveis
- Investigar causa raiz junto com o time
- Cobrir o que a automação não cobre: exploração, usabilidade, comportamento inesperado

### Qualidade é responsabilidade de todos

Em um fluxo trunk-based, o QA não é um portão único no fim do pipeline. A maior parte da qualidade vem dos próprios devs, com testes automatizados rodando a cada commit. O papel do QA é desenhar essa rede de proteção, não ser o único ponto de checagem manual.

Isso não dilui a responsabilidade, redistribui. "Qualidade é de todos" só funciona quando alguém responde pela estratégia; sem isso, vira ninguém responder por ela.

### O que muda sob trunk-based

O trabalho se desloca para antes. Não existe mais uma janela em que a funcionalidade está completa numa branch e aguarda validação: o código entra na main aos poucos, muitas vezes atrás de feature toggle, e a funcionalidade só existe inteira quando a toggle é ligada. Na prática:

- Validar comportamento com a toggle ligada em ambiente controlado, antes de ligá-la em produção
- Contribuir com teste automatizado, em vez de manter uma suíte manual paralela que só roda no fim
- Tratar teste manual como investigação, não como repetição de roteiro — o que é repetível vira automação
- Acompanhar o que entra na main diariamente, em vez de receber um pacote pronto no fim do ciclo

## Critérios de aceite

Definem, de forma objetiva, quando uma história está funcionalmente pronta. São o contrato entre PO, time de desenvolvimento e QA sobre o comportamento esperado.

```
Dado [contexto ou estado inicial]
Quando [ação realizada]
Então [resultado esperado]
```

Uma história costuma ter mais de um critério, cobrindo o caminho principal e os casos de borda relevantes. Se a lista passar de seis ou sete, provavelmente a história precisa ser fatiada.

**Boas práticas:**

- Escreva em termos de comportamento observável, não de implementação interna
- Cada critério precisa ser verificável por um teste, manual ou automatizado
- Evite o que depende de interpretação: em vez de "deve ser rápido", escreva "deve responder em até 2s"
- Um critério por comportamento — se aparecer um "e também" no Então, provavelmente são dois

```
Dado que o carrinho tem itens que somam R$ 150,00
Quando o cliente aplica o cupom PRIMEIRACOMPRA
Então o total exibido passa a ser R$ 135,00

Dado que o carrinho tem itens que somam R$ 40,00
Quando o cliente aplica o cupom PRIMEIRACOMPRA
Então o cupom é recusado com a mensagem de valor mínimo de R$ 50,00
```

O segundo critério é tão importante quanto o primeiro. Caso de borda que não foi escrito vira decisão tomada por quem implementa, às pressas, sem consultar ninguém.

Numere os critérios dentro da história — `CA-01`, `CA-02`. O número é o que permite o teste automatizado apontar para o critério que verifica, e o relatório de testes virar evidência de cobertura de requisito sem trabalho manual. Ver [[Rastreabilidade de requisitos|Rastreabilidade-de-requisitos]].

Nenhum critério de aceite deveria ficar sem teste correspondente.

## Definition of Ready

Checklist que uma história precisa cumprir antes de entrar no ciclo. Existe para evitar que o time comece a trabalhar em algo mal definido.

- [ ] Escrita no formato Como / Quero / Para, com contexto suficiente
- [ ] Tem critérios de aceite escritos e testáveis
- [ ] Foi estimada pelo time
- [ ] Cabe em um ciclo — se não couber, foi fatiada
- [ ] Dependências conhecidas estão mapeadas e, de preferência, resolvidas
- [ ] Anexos necessários estão presentes (mockup, print, link)
- [ ] Está vinculada ao requisito de origem
- [ ] Está claro quem valida a entrega

Uma história que entra no ciclo sem estar Ready quase sempre gera retrabalho: o time começa, descobre ambiguidade no meio, para para perguntar, e a estimativa original perde o sentido.

**Ready não é certeza.** A lista reduz ambiguidade, não elimina descoberta. Se o time passar a exigir que tudo esteja resolvido antes de começar, a DoR vira análise antecipada disfarçada e o refinamento cresce sem limite. O sinal de alerta é história ficando semanas na fila esperando ficar Ready.

<!-- DEFINIR: a verificação acontece no fim do refinamento, no início do planning, ou o autor marca por conta própria? -->

## Definition of Done

Checklist que define quando uma história está de fato pronta. Não "código escrito", mas entregue com qualidade e em produção, ou pronta para ir a qualquer momento.

- [ ] Todos os critérios de aceite atendidos
- [ ] Código integrado à main, sem branch pendente
- [ ] Código revisado
- [ ] Testes automatizados cobrindo o comportamento
- [ ] Pipeline de CI passando na main
- [ ] Se houve feature toggle, ela está registrada com responsável e prazo
- [ ] Rastreabilidade registrada: história vinculada ao requisito, commits referenciando a história
- [ ] Validada por quem foi definido como responsável pelo aceite
- [ ] Sem degradação perceptível em erros ou métricas após o deploy
- [ ] Documentação relevante atualizada: wiki, ADR, changelog

### O que "pronto" significa sob trunk-based

A definição muda em relação ao fluxo de feature branch. Antes, "pronto" costumava significar PR aberto e aguardando merge. Agora significa integrado na main, com o build verde e o comportamento acessível, mesmo que ainda desligado por toggle.

Código que está na main atrás de uma toggle desligada pode contar como pronto, desde que o comportamento tenha sido validado com a toggle ligada em algum ambiente. Se ninguém nunca viu a funcionalidade funcionando, ela não está pronta, está apenas integrada.

A DoR é o portão de entrada no ciclo; a DoD é o portão de saída. Uma história pode estar Ready e ainda assim não passar no Done, se algo foi descoberto durante a implementação.

**A lista não é decorativa.** Item que o time sistematicamente ignora deve sair da lista ou voltar a ser cumprido. Uma DoD que todo mundo marca no olho é pior que não ter DoD, porque cria a impressão de controle onde não há.

## Homologação

Validação em ambiente próximo de produção, antes do deploy final. Ver [[Entrega contínua e deploy|Entrega-continua-e-deploy]] para a definição de cada ambiente.

Em fluxo trunk-based com feature toggles, boa parte das mudanças já pode ser validada em produção, atrás de toggle desligada para o público geral. A homologação manual dedicada fica reservada às mudanças de maior risco: alteração em fluxo de pagamento, migração de dado sensível, integração externa nova.

### Não é etapa obrigatória

Esta é a mudança mais importante em relação ao fluxo anterior. Homologação como portão fixo, pelo qual tudo passa, recria o lote que a integração diária desmontou: o código chega à main todo dia e fica esperando a janela de validação.

A pergunta certa não é "já homologou?", e sim "esta mudança justifica homologação?". Quando a resposta for não — e vai ser na maioria das vezes — o caminho é direto.

### O que validar

- Comportamento de ponta a ponta, com dados tão realistas quanto possível
- Que a feature toggle correspondente liga e desliga sem efeito colateral
- Que a mudança não quebrou nada fora do escopo da história

A homologação não substitui teste automatizado. Se ela estiver repetindo o mesmo roteiro a cada release, esse roteiro deveria ser automatizado: repetição manual encontra pouco e consome exatamente o tempo que faria falta na verificação do que é novo.

Migração de dado é caso à parte, porque é a única mudança que não se resolve com revert ou desligando toggle. Ver [[Banco de dados|Banco-de-dados]].

<!-- DEFINIR: quem decide que uma mudança precisa de homologação, e quem assina a validação -->

## Gestão de bugs e hotfix

**Bug comum** entra no backlog como qualquer outra demanda e é priorizado junto com o PO. Urgência é fator de prioridade, não motivo para pular o processo.

**O que conta como crítico** vale combinar antes, com o time e com o PO, porque no meio do incidente todo bug parece crítico. Um critério possível considera o impacto — quantas pessoas afetadas, se há perda de dado ou de receita — e a existência de contorno viável. Tratar tudo como urgente destrói o planejamento do ciclo e faz o time reagir ao que grita mais alto.

<!-- DEFINIR: qual o critério de severidade adotado aqui, e quem decide -->

### Hotfix

1. Confirme que é realmente crítico: impacto real em produção, sem contorno razoável
2. Se o comportamento estiver atrás de uma feature toggle, desligá-la costuma ser mais rápido e mais seguro do que corrigir e reimplantar
3. Sem toggle, corrija com o menor commit possível e passe por revisão. Pressa é justamente quando o erro acontece
4. Depois do fix em produção, escreva o teste que faltava para pegar esse caso

**Primeiro estancar, depois entender.** Restaurar o serviço e descobrir a causa são objetivos diferentes, e tentar os dois ao mesmo tempo atrasa os dois. Desligue a toggle, reverta, aplique o contorno — o que for mais rápido — e investigue com o sistema já estável.

**Sob trunk-based não existe branch de hotfix.** A correção sai da main como qualquer outra mudança, passa pelo pipeline e vai para produção. Isso só funciona porque a main está sempre liberável: se ela não estiver, o problema é anterior ao incidente. Corrigir a partir de um commit antigo, para "não levar junto o que está pendente", é o padrão do fluxo de branch e aqui costuma ser sinal de que a main não está saudável.

### Depois do incidente

Todo hotfix relevante merece investigação de causa raiz, não apenas o conserto do sintoma. Duas perguntas costumam render mais que a busca pelo culpado: por que a suíte não pegou isso, e por que o problema demorou a ser percebido. A primeira melhora os [[Testes|Testes]]; a segunda, o [[Monitoramento|Monitoramento-e-observabilidade]].

<!-- DEFINIR: quem avisa os stakeholders durante o incidente, por qual canal, e com que frequência -->

Alguém precisa estar encarregado de comunicar, e de preferência não é quem está corrigindo. Sem isso, ou ninguém é avisado, ou quem está resolvendo o problema passa o tempo respondendo perguntas.

---

[[Inicio|Home]]
