# Exemplos comentados: boa e ruim

## Exemplo ruim

> **Título:** Ajustar tela de login
>
> Arrumar o login que está com problema, o time de suporte reclamou.

O que falta: qual é o problema, para quem, com que consequência, e como saber que foi resolvido. Não há persona, nem motivo, nem critério testável. Não dá para estimar, e quem implementar vai decidir sozinho o que "arrumar" significa.

Repare que o problema não é o tamanho. A história é curta, e isso é bom. Ela é ruim porque a informação que falta não está em lugar nenhum, só na cabeça de quem escreveu.

## Exemplo bom

> **Título:** Exibir mensagem de erro específica ao falhar login por senha incorreta
>
> **Como** usuário cadastrado
> **Quero** ver uma mensagem clara quando erro minha senha
> **Para** entender o que fazer, em vez de só ver "erro genérico"
>
> **Critérios de aceite:**
> - **CA-01** — Dado um usuário cadastrado, quando ele digita e-mail correto e senha incorreta, então o sistema exibe "Senha incorreta. Tente novamente."
> - **CA-02** — Dado um usuário cadastrado, quando ele erra a senha 5 vezes seguidas, então o sistema bloqueia novas tentativas por 15 minutos e exibe aviso disso.
>
> **Anexo:** print do erro genérico atual e link do chamado de suporte original
>
> **Requisito de origem:** REQ-014

## O que muda

A versão boa tem escopo claro, motivo explícito e critérios testáveis o bastante para o QA escrever caso de teste sem precisar perguntar mais nada. O anexo mostra o estado atual, e o vínculo com o requisito permite rastrear depois por que a mudança foi feita. Ver [[Rastreabilidade de requisitos|Rastreabilidade-de-requisitos]].

## Nem tudo que é longo é bom

O exemplo bom não é melhor por ser maior. Uma história inchada de detalhe de implementação, com telas descritas campo a campo e decisões técnicas já tomadas, também é ruim: ela fecha o espaço de conversa que o formato existe para abrir.

O teste não é o tamanho, é a pergunta: alguém consegue implementar isso e saber sozinho se acertou? Se sim, está pronta. Detalhe além disso é peso morto.

## Um caso de fronteira

> **Título:** Bloquear conta após tentativas de login malsucedidas
>
> **Como** responsável pela segurança
> **Quero** bloquear a conta após várias tentativas erradas
> **Para** reduzir risco de ataque de força bruta

Essa não é ruim como a primeira: tem persona, motivo e escopo. Mas ainda não está pronta, porque "várias" não é número e não existe critério de aceite. É o tipo de história que passa despercebida no refinamento, já que parece bem escrita, e a ambiguidade só aparece na implementação, quando alguém escolhe um número por conta própria.

---

[[Voltar: Escrita de história de usuário|Agil-Escrita-de-historia-de-usuario]] | [[Inicio|Home]]