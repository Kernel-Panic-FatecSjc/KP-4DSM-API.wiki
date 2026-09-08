# Code review sem PR longo

Revisão de código continua obrigatória sob trunk-based. O que muda é o prazo: ela precisa acontecer rápido, senão vira o gargalo que empurra o time de volta para as branches longas.

## Nesta seção

- [[Pair / mob programming|Dev-Code-review-Pair-mob-programming]]
- [[PR de vida curta (horas, não dias)|Dev-Code-review-PR-de-vida-curta-horas-nao-dias]]
- [[Review pós-merge|Dev-Code-review-Review-pos-merge]]

## Princípio geral

Escolha a técnica pelo risco da mudança. Pair ou mob para trabalho de alta incerteza técnica; PR curto para o caso comum; review pós-merge apenas para mudança de risco muito baixo, em que esperar aprovação prévia custa mais do que vale.

## Por que o tempo de espera é o problema central

Sob feature branch, o PR parado um dia custa pouco: quem abriu já está em outra branch. Sob trunk-based, esse mesmo dia significa código fora da main, divergindo do que os outros estão integrando. O custo da espera não é a demora em si, é o lote que volta a crescer enquanto ela dura.

Por isso a meta é revisar em horas. Se o time não consegue sustentar isso, o caminho é reduzir o tamanho das mudanças ou adotar pair, não alongar o prazo aceitável.

## O que o review procura

- Se a solução resolve o problema descrito na história
- Se alguém que não escreveu vai entender o código daqui a seis meses
- Se há caso não tratado, especialmente erro e caso de borda
- Se os testes verificam comportamento, e não apenas execução
- Se a mudança é compatível com o que já existe. Ver [[Padrões de código e convenções|Dev-Padroes-de-codigo-e-convencoes]]

Formatação, estilo e convenção sintática não são assunto de review humano. Isso é trabalho de linter, e review que gasta atenção nisso deixa passar o que importa.

## Como revisar

Comentário aponta o problema, não a pessoa. Se a sugestão for preferência e não defeito, diga que é preferência: quem escreveu decide.

Discussão que passar de duas idas e voltas sai do comentário e vira conversa de cinco minutos. Texto é péssimo canal para desacordo técnico e ótimo para registrar o que foi decidido depois.

Aprovar sem ter lido é pior do que não revisar, porque cria a impressão de que houve verificação.

## Review não substitui os outros mecanismos

Revisão humana pega intenção, clareza e caso esquecido. Não pega regressão de forma confiável — isso é papel do [[Build auto-testável|Dev-Integracao-continua-Build-auto-testavel]]. Um review que serve de última barreira antes de produção é sinal de que a suíte de testes não está cumprindo o papel dela.

---

[[Voltar: Processos|Dev-Processos]] | [[Inicio|Home]]