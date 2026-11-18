# Entrega contínua e deploy (CD)

Como o código verificado pela [[Integração contínua|Integracao-continua]] chega — ou vai chegar — a produção: pipeline, ambientes, separação entre deploy e release, segurança e gestão de segredos.

> **Estado atual (SCRUM-29):** CI no PR, suíte noturna e CD completo: o candidato da noturna vai sozinho para a branch e o ambiente `pre-release`, que abre o PR `pre-release → release`; o merge aprovado desse PR leva o mesmo pacote para a produção. A pré-release é uma VM nossa com Windows Server 2025, igual ao servidor da prefeitura; o deploy roda pelo runner do GitHub dentro do servidor. Tudo travado por `CD_HABILITADO` até a VM existir. Servidor, custo e passo a passo do pipeline: [[Infraestrutura e Deploy|Infraestrutura-e-Deploy]]. Fases: [[Roadmap DevOps|Roadmap-DevOps]].

## Pipeline

O pipeline é a ferramenta; a integração contínua é a prática. Ter um não garante o outro.

### Estágios típicos

1. **Build** — compila e prepara o projeto
2. **Testes rápidos** — a base da pirâmide, dentro do orçamento do build de dez minutos
3. **Análise estática** — lint e checagem de padrões
4. **Checagem de segurança** — segredo vazado, dependência vulnerável
5. **Deploy** — se tudo passou, o commit já é candidato a produção

### Princípios

- Pipeline vermelho bloqueia merge, sem exceção manual "só desta vez"
- Cada estágio falha rápido: o mais barato e rápido roda primeiro
- O pipeline é código versionado, revisado como qualquer outro
- Mudança no pipeline recebe o mesmo cuidado do code review. Pipeline mal configurado produz falso verde
- O mesmo pipeline roda para todos os commits. Caminho alternativo para casos urgentes é o começo da erosão

### A falha precisa dizer o que fazer

Pipeline que falha com log de mil linhas e nenhuma indicação da causa transfere para cada pessoa o trabalho de investigar do zero. O resultado é o reflexo de reexecutar antes de ler. Vale investir em saída legível: qual estágio falhou, qual teste, qual foi a diferença esperada.

### Falso verde é pior que vermelho

Vermelho errado incomoda e é corrigido. Verde errado passa despercebido e destrói a confiança em silêncio.

Casos comuns: etapa que falha mas não interrompe o pipeline, teste que não roda porque o filtro mudou, suíte que passa vazia porque nenhum arquivo foi encontrado. Vale verificar de tempos em tempos se o pipeline realmente falha quando deveria — quebrar algo de propósito e conferir é o teste mais barato.

### O pipeline também é mantido

Ele acumula etapa que ninguém sabe mais por que existe, cache mal configurado, dependência antiga. Como não é código de produto, costuma ficar sem dono. Se o tempo de execução vem subindo ou as falhas intermitentes aumentam, isso é trabalho a ser priorizado como qualquer outro.

O pipeline tem acesso a segredo de produção e permissão de deploy, o que o torna alvo. Duas precauções básicas: segredo não fica no arquivo de configuração, e commit vindo de fora não roda com as mesmas credenciais que commit interno.

## Deploy e release são coisas diferentes

**Deploy** é colocar o código em produção; **release** é o momento em que o comportamento novo fica visível para o usuário, geralmente controlado por feature toggle.

Essa separação é o que torna possível integrar todo dia sem expor trabalho pela metade. Sem ela, o deploy volta a esperar a funcionalidade ficar completa, e o lote se reconstitui.

- Todo commit que passa no pipeline é candidato a deploy. Não existe dia de deploy
- Deploy frequente e pequeno reduz o risco de cada mudança
- O que ainda depender de janela ou aprovação manual é exceção documentada, não regra

### Deploy pequeno torna o diagnóstico barato

Quando quinze mudanças vão juntas e algo quebra, descobrir qual foi custa horas. Quando vai uma, a resposta é imediata. Deploy raro parece mais seguro e é o oposto: concentra risco e apaga o rastro.

### O deploy precisa ser tedioso

Se colocar em produção exige atenção, sequência manual de passos ou a pessoa certa disponível, ele não vai acontecer várias vezes por dia. Automação aqui não é conforto, é pré-requisito: o que dá trabalho é feito com menos frequência, e menos frequência significa lote maior.

O mesmo vale para a volta. Se reverter for complicado, o time hesita na hora em que precisa ser rápido.

### Se algo dá errado

O primeiro recurso é desligar a feature toggle relacionada, não reverter o deploy inteiro. Reversão de código fica para quando o problema não está isolado atrás de uma toggle. Ver [[QA|QA]] para o fluxo de hotfix.

Decidir isso com o incidente em andamento é caro. Vale ter combinado antes quem pode desligar uma toggle em produção e quem aciona um rollback, para que a dúvida não consuma os primeiros minutos.

<!-- DEFINIR: quem tem permissão para desligar toggle e para reverter em produção -->

### Depois do deploy

O deploy não termina quando o pipeline fica verde. Vale acompanhar erro e métrica por alguns minutos, principalmente em mudança de maior risco, porque parte dos problemas só aparece com tráfego real. Ver [[Monitoramento e observabilidade|Monitoramento-e-observabilidade]].

Mudança que altera dado ou contrato externo merece atenção maior: são as que não se resolvem com um revert simples.

## Ambientes

| Ambiente | Propósito | Quem usa |
|---|---|---|
| Local | Desenvolvimento e teste individual | Cada dev na própria máquina |
| Preview (`staging`) | Revisor testa o PR integrado com a main, sem deploy | Revisor |
| Pré-release | VM nossa, clone da produção (Windows Server 2025): recebe só candidato da suíte noturna e ensaia instalação e migrations | Time, PO e quem aprova a release |
| Produção | Ambiente real, atualizado pelo merge aprovado do PR `pre-release → release` | Todo mundo depende de ele estar saudável |

Todo commit que passa no pipeline é candidato, mas a produção tem um **gate manual deliberado**: publicar durante um evento climático ativo é risco operacional real. Por isso a promoção até a pré-release é automática e o último passo depende de aprovação humana (exceção documentada, como pede a seção "Deploy e release são coisas diferentes").

A configuração difere só no `.env` do servidor e no Environment do GitHub; o pacote é o mesmo ([[Infraestrutura e Deploy|Infraestrutura-e-Deploy]]).

**Nenhum staging deve divergir tanto de produção a ponto de passar nele não significar nada.** Divergências comuns que corroem a confiança: volume de dados muito menor, integrações externas apontando para simuladores, credenciais e permissões diferentes, versões de dependência desatualizadas. Quando alguém disser "no staging funcionou", vale saber quais dessas diferenças estavam em jogo.

**Staging não é fila de espera.** O risco é ele virar o lugar onde o lote volta a se formar. Use staging para o que ele resolve: validar mudança de maior risco, testar migração de dados, verificar comportamento que depende de infraestrutura. Para o fluxo comum, o caminho é direto.

<!-- DEFINIR: quem tem acesso a quê (Environments, servidor, .env) -->

Dado de produção não é copiado para outros ambientes sem tratamento.

## Release branch: se e quando usar

Em trunk-based, o padrão é fazer deploy direto a partir da main, sem branch de release. Considere uma quando: o produto mantém mais de uma versão em produção ao mesmo tempo; é preciso corrigir uma versão já publicada sem levar junto o que avançou na main depois dela; ou existe exigência regulatória de versão congelada e auditável.

Se o produto é um serviço com uma única versão em produção, provavelmente não é preciso — o que a release branch resolveria é resolvido por feature toggle, sem criar linha paralela de código.

Para usar sem reintroduzir os problemas de feature branch:

- A branch é curta e existe apenas para estabilizar ou corrigir aquela versão. Não recebe desenvolvimento novo
- **Corrija na main primeiro** e leve a correção para a release branch, não o contrário. Fazendo ao contrário, é fácil esquecer de trazer de volta, e o bug reaparece na versão seguinte
- Ela nasce da main no momento do corte, e não é uma linha antiga que a main vai alcançar depois
- Defina desde o corte por quanto tempo aquela versão será mantida. Manter três versões vivas significa aplicar cada correção crítica três vezes

Não use release branch como substituto de toggle para segurar funcionalidade incompleta, nem como janela de estabilização. Cortar a branch e passar duas semanas caçando bug nela é o modelo antigo com outro nome: se a main não está estável o bastante para virar release, o problema é a main.

## Segurança e gestão de segredos

### Segredos (senhas, chaves de API, tokens)

- Nunca commitados em texto plano, nem no histórico antigo
- Vivem em gestor de segredos dedicado, nunca em `.env` versionado. Versione apenas `.env.example`, sem valores reais
- Acesso a segredo de produção é restrito e auditável, e não circula por chat
- O pipeline verifica automaticamente vazamento a cada commit
- Segredo de produção não é usado em ambiente de desenvolvimento ou de teste
- Cada segredo tem um dono e um plano de rotação, mesmo que nada tenha vazado

### Se um segredo vazar

Revogar e rotacionar imediatamente importa mais do que limpar o histórico do Git. Segredo exposto é segredo comprometido, mesmo depois de apagado, porque cópias podem já existir.

A ordem prática: revogar, rotacionar, verificar se houve uso indevido no período e só então limpar o histórico. Trate como incidente, com investigação de causa.

Vazamento precisa ser reportado sem constrangimento. Se a reação do time punir quem avisa, o próximo vazamento demora mais a aparecer, e é o tempo de exposição que determina o dano.

### No código

- Entrada externa, de usuário ou de terceiro, é tratada como não confiável e validada
- Dependência é mantida atualizada. Vulnerabilidade conhecida não fica parada no backlog por tempo indefinido
- Revisão de segurança básica faz parte do code review normal, não de etapa separada e opcional
- Dado sensível não vai para log, inclusive em mensagem de erro

### Segurança sob integração contínua

Integrar e liberar várias vezes ao dia significa que uma falha chega a produção mais rápido. A contrapartida é que a correção também chega mais rápido, e é justamente isso que torna a automação indispensável: verificação que depende de alguém lembrar não acompanha o ritmo. Por isso a checagem de segredo e de dependência vulnerável fica no pipeline, e não em revisão periódica.

Toggle também é ferramenta de contenção: desligar o caminho afetado costuma ser mais rápido que corrigir e liberar sob pressão.

Atualizar dependências em lote grande, de tempos em tempos, é mais arriscado e mais trabalhoso do que atualizar aos poucos e com frequência — é o mesmo argumento do lote pequeno que vale para o resto do fluxo.

<!-- DEFINIR: quem tem acesso a produção, ao gestor de segredos e ao pipeline; e com que frequência isso é revisado -->

Vale revisar periodicamente. Acesso concedido para uma necessidade pontual costuma permanecer depois que a necessidade acabou, e ninguém percebe até que faça falta ter percebido.

---

[[Inicio|Home]]
