# Segurança e gestão de segredos

## Segredos (senhas, chaves de API, tokens)

- Nunca commitados em texto plano, nem no histórico antigo
- Vivem em gestor de segredos dedicado, nunca em `.env` versionado. Versione apenas `.env.example`, sem valores reais
- Acesso a segredo de produção é restrito e auditável, e não circula por chat
- O [[Pipeline CI/CD|Dev-Pipeline-CI-CD]] verifica automaticamente vazamento a cada commit
- Segredo de produção não é usado em ambiente de desenvolvimento ou de teste. Ver [[Ambientes (dev / staging / prod)|Dev-Ambientes-dev-staging-prod]]
- Cada segredo tem um dono e um plano de rotação, mesmo que nada tenha vazado

## Se um segredo vazar

Revogar e rotacionar imediatamente importa mais do que limpar o histórico do Git. Segredo exposto é segredo comprometido, mesmo depois de apagado, porque cópias podem já existir.

A ordem prática: revogar, rotacionar, verificar se houve uso indevido no período e só então limpar o histórico. Trate como incidente, com investigação de causa, semelhante a um [[hotfix|Dev-Gestao-de-bugs-e-hotfix]] crítico.

Vazamento precisa ser reportado sem constrangimento. Se a reação do time punir quem avisa, o próximo vazamento demora mais a aparecer, e é o tempo de exposição que determina o dano.

## No código

- Entrada externa, de usuário ou de terceiro, é tratada como não confiável e validada
- Dependência é mantida atualizada. Vulnerabilidade conhecida não fica parada no backlog como baixa prioridade por tempo indefinido
- Revisão de segurança básica faz parte do [[Code review|Dev-Code-review]] normal, e não de etapa separada e opcional
- Dado sensível não vai para log, inclusive em mensagem de erro. Ver [[Observabilidade e logs|Dev-Observabilidade-e-logs]]

## Segurança sob integração contínua

Integrar e liberar várias vezes ao dia significa que uma falha chega a produção mais rápido. A contrapartida é que a correção também chega mais rápido, e é justamente isso que torna a automação indispensável: verificação que depende de alguém lembrar não acompanha o ritmo.

Por isso a checagem de segredo e de dependência vulnerável fica no pipeline, e não em revisão periódica. Ver [[Pipeline CI/CD|Dev-Pipeline-CI-CD]].

Toggle também é ferramenta de contenção: desligar o caminho afetado costuma ser mais rápido que corrigir e liberar sob pressão. Ver [[Feature toggles|Dev-Feature-toggles]].

## Acesso e permissão

<!-- DEFINIR: quem tem acesso a produção, ao gestor de segredos e ao pipeline; e com que frequência isso é revisado -->

Vale revisar periodicamente. Acesso concedido para uma necessidade pontual costuma permanecer depois que a necessidade acabou, e ninguém percebe até que faça falta ter percebido.

## Dependências

Atualizar em lote grande, de tempos em tempos, é mais arriscado e mais trabalhoso do que atualizar aos poucos e com frequência — e é o mesmo argumento do lote pequeno que vale para o resto do fluxo. Ver [[Gestão de dívida técnica|Dev-Gestao-de-divida-tecnica]].

---

[[Voltar: Processos|Dev-Processos]] | [[Inicio|Home]]