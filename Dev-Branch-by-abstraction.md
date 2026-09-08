# Branch by abstraction

Técnica para substituir um componente — uma biblioteca, uma implementação, um serviço — sem precisar de uma branch isolada. A separação acontece por uma camada de abstração no código, não pelo Git.

## Como funciona

1. Cria-se uma abstração na frente da implementação atual
2. O código existente passa a usar a implementação através dessa abstração. Este passo já vai para a trunk com segurança, porque o comportamento não muda
3. A nova implementação é desenvolvida atrás da mesma abstração, de forma incremental, sem afetar produção
4. Quando a nova está pronta, troca-se qual implementação a abstração usa, geralmente via [[Feature toggles|Dev-Trunk-based-Feature-toggles]]
5. Depois de validada, a implementação antiga e a abstração temporária são removidas

## Por que os passos importam nessa ordem

O segundo passo é o que torna a técnica possível: uma vez que todo o código passa pela abstração, a substituição vira mudança de um ponto só. Fazer esse passo primeiro, sozinho, mantém a main funcionando o tempo todo e é revisável de forma independente.

O passo 5 é o que costuma não acontecer. Sem ele, o sistema fica com duas implementações vivas e uma abstração que já não abstrai nada. Deixe a remoção combinada desde o início, com responsável, e trate-a como parte da mudança — não como melhoria futura.

## Quando usar

Trocas grandes, como biblioteca de terceiros, camada de persistência ou integração externa, em que reescrever tudo de uma vez seria arriscado demais para um único commit.

Complementa o [[Parallel change (expand / contract)|Dev-Trunk-based-Parallel-change-expand-contract]], que resolve o mesmo tipo de problema quando o que muda é o contrato ou o formato do dado, e não a implementação por trás dele.

## Quando não usar

A abstração tem custo: indireção a mais, e às vezes uma interface moldada pela implementação antiga. Para trocas pequenas, ou quando os dois lados são muito diferentes para caber na mesma interface, costuma valer mais a substituição direta em um commit.

Se a abstração só existe para viabilizar a migração, isso é esperado e ela sai no fim. O que não se sustenta é mantê-la "porque pode ser útil um dia".

## Migração parcial

Não é obrigatório trocar tudo de uma vez. A abstração permite rotear parte do tráfego, ou um subconjunto de casos, para a nova implementação enquanto o resto segue no caminho antigo. É a forma mais barata de validar a substituição com dado real antes de assumir o risco inteiro.

---

[[Voltar: Trunk-based|Dev-Trunk-based]] | [[Inicio|Home]]