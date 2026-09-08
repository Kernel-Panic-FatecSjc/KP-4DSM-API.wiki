# Diagnóstico do fluxo atual

Antes de mudar qualquer coisa, entenda onde o time está de fato, não onde ele acha que está.

## Perguntas para mapear o estado atual

- Quanto tempo, em média, uma branch vive antes de ser integrada?
- Quantos PRs estão abertos ao mesmo tempo, e há quanto tempo cada um espera?
- Existe suíte automatizada hoje? Ela roda em quanto tempo? Alguém confia nela?
- Com que frequência o time enfrenta conflito de merge doloroso?
- O time já usa alguma forma de [[Feature toggles|Dev-Feature-toggles]]?
- Quanto tempo passa entre o código ficar pronto e chegar a produção?
- Colocar em produção exige quantos passos manuais?
- Reverter uma mudança em produção leva quanto tempo?

## Meça, não estime

A percepção do time sobre esses números costuma ser otimista, e não por desonestidade: a memória guarda o caso típico e esquece o que ficou parado.

Boa parte disso sai do próprio repositório. Idade dos branches ativos, tempo entre abertura e merge dos últimos PRs, intervalo entre deploys — tudo já está registrado, basta olhar. Uma tarde de levantamento dá um retrato mais útil do que uma reunião de estimativas.

## Registre o ponto de partida

Anote os números antes de mudar qualquer coisa. Sem isso, daqui a três meses não haverá como saber se a migração melhorou algo, e a discussão vira troca de impressões.

Os mesmos indicadores continuam sendo acompanhados durante a transição. Ver [[Métricas de acompanhamento|Dev-Metricas-de-acompanhamento]].

## Por que isso importa

O plano de migração depende das respostas. Um time sem teste automatizado precisa investir em [[Estratégia de testes automatizados|Dev-Estrategia-de-testes-automatizados]] antes de conseguir confiar em integração direta na trunk, e pular essa etapa é a forma mais comum de a migração falhar.

O diagnóstico também mostra o que já está pronto. É comum descobrir que metade dos pré-requisitos existe e que o obstáculo real é outro — deploy manual, suíte lenta, ou revisão que demora dias. Ver [[Pré-requisitos técnicos|Dev-Pre-requisitos-tecnicos]].

## O que costuma aparecer

Duas descobertas frequentes, e nenhuma delas é sobre Git:

A primeira é que o gargalo não está na integração, e sim no que vem depois: código integrado que espera janela de deploy ou homologação manual. Nesse caso, mudar a estratégia de branch resolve pouco. Ver [[Ambientes (dev / staging / prod)|Dev-Ambientes-dev-staging-prod]].

A segunda é que a suíte existe mas ninguém confia nela, seja por testes intermitentes, seja por cobrir pouco do que importa. Confiança no build é pré-requisito não negociável, porque é ela que substitui a branch como rede de proteção.

## Também é sobre pessoas

Além dos números, vale saber o que o time teme. Resistência a trunk-based costuma vir de experiência ruim concreta: alguém já viu main quebrada por dias, ou trabalho perdido em revert.

Esses receios não se resolvem com argumento, e sim com pré-requisito atendido. Mas precisam estar na mesa, porque é deles que vem a reversão silenciosa lá na frente. Ver [[Retrospectiva|Agil-Retrospectiva]].

---

[[Voltar: Migração: de feature branch para trunk|Dev-Migracao-de-feature-branch-para-trunk]] | [[Inicio|Home]]