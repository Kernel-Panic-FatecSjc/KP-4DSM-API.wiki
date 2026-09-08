# Pré-requisitos técnicos

Trunk-based sem esses pilares vira instabilidade, não velocidade.

## O que precisa existir antes de migrar

- **[[Build auto-testável|Dev-Build-auto-testavel]]** funcionando de ponta a ponta, com [[Pipeline CI/CD|Dev-Pipeline-CI-CD]] disparando a cada commit
- **Cobertura mínima viável** nas áreas mais críticas. Não precisa ser total, mas precisa dar confiança real
- **Build rápido**, dentro da meta de [[Build de dez minutos|Dev-Build-de-dez-minutos]]. Build lento faz o time integrar menos, que é o oposto do objetivo
- **Mecanismo de [[Feature toggles|Dev-Feature-toggles]]** disponível. Sem ele, não há como integrar trabalho incompleto com segurança
- **Deploy automatizado e reversão rápida**. Ver [[Deploy|Dev-Deploy]]
- **Ambientes definidos** conforme [[Ambientes (dev / staging / prod)|Dev-Ambientes-dev-staging-prod]]
- **Observabilidade suficiente** para perceber um problema em produção em minutos. Ver [[Observabilidade e logs|Dev-Observabilidade-e-logs]]
- **Acordo do time** sobre as [[Regras da main|Dev-Regras-da-main]]. Migração técnica sem acordo vira caos

## O pré-requisito de fato inegociável

É a confiança no build. Todos os outros admitem versão parcial no começo; este, não.

A branch longa funcionava como rede de proteção: o código ficava fora do caminho de todo mundo até estar pronto. Ao removê-la, o build passa a ocupar esse lugar. Se ele não for confiável, a migração troca uma proteção que existia por nenhuma.

O teste é comportamental, não numérico: com o build verde, alguém libera para produção sem checar mais nada? Se não, falta cobertura, ou a suíte tem falha intermitente. Ver [[Build auto-testável|Dev-Build-auto-testavel]].

## Se algum pré-requisito não existe

Não espere ter tudo pronto para começar. Construa o que falta como parte da própria migração, priorizado como qualquer outro trabalho técnico. Ver [[Gestão de dívida técnica|Dev-Gestao-de-divida-tecnica]].

A exceção é a confiança no build. Sem ela, adiar o resto é mais barato do que integrar diariamente sem rede.

## Como priorizar o que falta

Comece pelo que já dói hoje. Suíte lenta, deploy manual e observabilidade fraca atrapalham o time mesmo no fluxo atual, e melhorá-los entrega valor mesmo que a migração pare no meio.

Isso também facilita a conversa sobre prioridade: o item não é "preparar para trunk-based", é resolver um problema que o time já sente. Ver [[Priorização do backlog|Agil-Priorizacao-do-backlog]].

## Não é só ferramenta

Duas condições não aparecem em lista de infraestrutura e decidem o resultado: propriedade coletiva do código, sem área com dono exclusivo — ver [[Dev Team|Agil-Dev-Team]] — e capacidade de revisar em horas, seja por PR curto ou por pair. Ver [[Code review sem PR longo|Dev-Code-review-sem-PR-longo]].

Sem a primeira, a integração diária esbarra em espera por aprovação do dono. Sem a segunda, o código fica fora da main pelo mesmo tempo de antes, agora sem branch.

---

[[Voltar: Migração: de feature branch para trunk|Dev-Migracao-de-feature-branch-para-trunk]] | [[Inicio|Home]]