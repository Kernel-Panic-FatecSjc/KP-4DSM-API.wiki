# Commits pequenos e frequentes

Um commit pequeno é mais fácil de revisar, mais fácil de reverter e reduz a chance de conflito com o trabalho de outra pessoa.

## Características de um bom commit

- Faz uma coisa só, descrita em uma frase
- Mantém o [[Build auto-testável|Dev-Build-auto-testavel]] passando. Nunca deixa a trunk em estado quebrado
- É pequeno o bastante para ser revisado em poucos minutos
- Segue o [[Padrão de commit|Dev-Padrao-de-commit]] na mensagem

## Pequeno é sobre coerência, não sobre linhas

Não existe número certo de linhas. Renomear um método usado em quarenta arquivos é um commit grande e perfeitamente pequeno no sentido que importa: faz uma coisa só e se explica em uma frase.

O teste é a mensagem. Se ela precisa de "e também", provavelmente são dois commits. Se ela fica vaga — "ajustes", "correções" — é porque não há uma unidade de mudança ali, e sim várias empilhadas.

## Separe mudança mecânica de mudança de comportamento

Renomeação, movimentação de arquivo e reformatação em massa vão em commit próprio, separado da alteração de lógica. Misturar as duas coisas produz um diff em que a mudança relevante fica escondida entre centenas de linhas irrelevantes, e o review perde a capacidade de encontrá-la.

## Como fatiar o trabalho em commits pequenos

Nem toda história vira um commit só. Estratégias comuns:

- Separar a mudança de estrutura de dado da mudança de comportamento. Ver [[Parallel change (expand / contract)|Dev-Parallel-change-expand-contract]]
- Separar a criação de uma abstração do ponto que passa a usá-la. Ver [[Branch by abstraction|Dev-Branch-by-abstraction]]
- Esconder comportamento incompleto atrás de [[Feature toggles|Dev-Feature-toggles]]
- Commitar primeiro o teste que falha e depois a implementação que o faz passar, quando isso deixar a intenção mais clara

## Frequente é o que sustenta o resto

Commit pequeno que fica na máquina por três dias não ajuda ninguém. O benefício aparece quando ele chega à main: até lá, o risco de conflito continua crescendo do mesmo jeito. Ver [[Integrar na main todo dia|Dev-Integrar-na-main-todo-dia]].

Um hábito prático é perguntar, ao fim de cada trecho que funciona, se dá para empurrar agora. Quando a resposta for não porque quebraria alguma coisa, geralmente falta uma toggle ou uma abstração, não mais tempo de trabalho local.

---

[[Voltar: Trunk-based|Dev-Trunk-based]] | [[Inicio|Home]]