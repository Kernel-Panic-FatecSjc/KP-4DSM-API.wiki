# Pull request: abertura e aprovação

A mecânica de PR neste time. Para a escolha entre PR, pair e review pós-merge, ver [[Code review sem PR longo|Dev-Code-review-sem-PR-longo]]; para o que se observa ao revisar, ver [[Code review|Dev-Code-review]].

## Abrindo um PR

- Título curto e descritivo, no mesmo espírito do [[Padrão de commit|Dev-Padrao-de-commit]]
- Descrição que explica o porquê, em vez de repetir o diff
- Link para a história ou requisito relacionado. Ver [[Do commit ao PR|Rastreabilidade-Do-commit-ao-PR]]
- Tamanho que permita revisão em poucos minutos. Ver [[PR de vida curta (horas, não dias)|Dev-PR-de-vida-curta-horas-nao-dias]]
- Pipeline passando antes de pedir revisão. Ver [[Pipeline CI/CD|Dev-Pipeline-CI-CD]]
- Aviso ao time de que o PR está aberto. Revisão rápida depende de alguém saber que ela é necessária

Se houver algo que o revisor precise saber e que não esteja evidente no código — uma decisão descartada, um trecho que merece atenção especial, um efeito fora do arquivo alterado —, diga na descrição. Isso poupa a primeira rodada de perguntas.

## Aprovando um PR

- Ao menos uma aprovação de outra pessoa antes do merge, salvo os casos cobertos por [[Review pós-merge|Dev-Review-pos-merge]]
- Aprovação significa "eu revisei e confio nisto", não "não olhei e não tenho objeção"
- Comentário bloqueante é resolvido antes do merge; sugestão não bloqueante pode virar item separado
- Ao comentar, deixe claro o que bloqueia e o que é preferência

## Quem faz o merge

<!-- DEFINIR: o merge é feito por quem abriu, logo após a aprovação, ou por quem aprova? -->

Vale ter isso combinado. Sem definição, o PR aprovado fica esperando alguém tomar a iniciativa, e a espera que o modelo tenta eliminar reaparece no último passo.

## Depois do merge

O PR é integrado direto na trunk, sem acumular outros commits em cima antes do merge. Se algo passar batido na revisão, a correção segue o fluxo de [[Gestão de bugs e hotfix|Dev-Gestao-de-bugs-e-hotfix]].

Feche a branch depois do merge. Branch remota abandonada acumula e confunde quem vier procurar o estado atual do trabalho.

## O PR não é o portão

Sob trunk-based, o PR é meio de revisão, não etapa obrigatória de qualidade. O que garante que a main está saudável é o [[Build auto-testável|Dev-Build-auto-testavel]], que roda igual para todo commit.

Se o PR começar a acumular exigências — mais aprovadores, checklist, aprovação de área específica — o efeito é fila, e o lote volta a crescer. Cada exigência nova precisa justificar o atraso que introduz.

---

[[Voltar: Processos|Dev-Processos]] | [[Inicio|Home]]