# Testes

Testar não é etapa separada no fim. É parte de como o código é escrito, e o que viabiliza o [[Build auto-testável|Dev-Build-auto-testavel]] e o [[Build de dez minutos|Dev-Build-de-dez-minutos]].

## Onde isso acontece no fluxo

O teste vai no mesmo commit da mudança, ou muito perto dele. Não existe momento posterior reservado para escrever teste: deixado para depois, ele compete com trabalho novo e perde.

Antes de empurrar, a suíte roda localmente. Ver [[Testes que rodam no pre-commit|Dev-Testes-que-rodam-no-pre-commit]]. Depois, roda no pipeline para valer. Ver [[Pipeline CI/CD|Dev-Pipeline-CI-CD]].

## Camadas

Ver a definição completa em [[Estratégia de testes automatizados|Dev-Estrategia-de-testes-automatizados]], e a [[Pirâmide de testes|Dev-Piramide-de-testes]] para a proporção esperada entre unitários, integração e ponta a ponta.

## Regra prática

Nenhum critério de aceite deveria ficar sem teste correspondente. Ver [[Critérios de aceite|Agil-Criterios-de-aceite]].

Quando um bug chega a produção, o primeiro passo depois de estancar é perguntar por que o teste não pegou, e escrever o que faltava. Ver [[Gestão de bugs e hotfix|Dev-Gestao-de-bugs-e-hotfix]].

## O que o teste protege

Não é só a mudança atual. A suíte é o que permite a próxima pessoa alterar aquele código sem medo — e, sob trunk-based, é o que substitui a branch como rede de proteção.

Por isso a pergunta ao escrever não é "quanto isso cobre?", e sim "se alguém quebrar isto daqui a seis meses, algum teste falha?".

## Teste manual continua existindo

Automação cobre o que se sabe verificar. Exploração cobre o que ninguém pensou em perguntar, e é onde aparecem problemas de fluxo e de clareza. Ver [[QA|Agil-QA]].

O que não deve sobreviver é o roteiro manual repetido a cada release. Isso é candidato à automação. Ver [[Homologação|Dev-Homologacao]].

---

[[Voltar: Etapas|Dev-Etapas]] | [[Inicio|Home]]