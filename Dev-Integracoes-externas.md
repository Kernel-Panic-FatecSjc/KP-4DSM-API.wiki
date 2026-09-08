# Integrações externas

Todo sistema ou serviço de terceiros do qual o produto depende, ou que depende dele.

## Para cada integração, documentar

- **Propósito**: por que a integração existe
- **Direção**: o sistema chama, é chamado, ou os dois
- **Contrato**: link para a documentação da API ou do protocolo
- **Comportamento em falha**: o sistema degrada de forma controlada ou para de funcionar
- **Responsável do lado externo**: contato e canal de suporte, quando houver
- **Autenticação**: que tipo de credencial, e onde ela é guardada. Ver [[Segurança e gestão de segredos|Dev-Seguranca-e-gestao-de-segredos]]
- **Ambientes**: existe sandbox, ou só produção? Ver [[Ambientes (dev / staging / prod)|Dev-Ambientes-dev-staging-prod]]

## Assuma que vai falhar

A pergunta não é se a integração vai cair, é o que acontece quando cair. Vale ter definido, para cada uma: se há timeout, se há repetição automática, se existe caminho degradado, e o que o usuário vê nesse caso.

Integração sem timeout definido é a forma mais comum de uma indisponibilidade externa virar indisponibilidade própria. O serviço não responde, as requisições se acumulam, e o sistema cai junto com o parceiro.

## O contrato muda sem aviso

Do lado externo, a mudança é uma versão nova; do seu, é uma quebra em produção. Isso torna útil ter um teste que verifique o contrato de forma independente da suíte principal, e monitoramento que separe erro próprio de erro do parceiro.

Quando a integração for crítica, vale acompanhar o canal de mudanças do fornecedor. É a única forma de saber antes.

## Sandbox raramente é igual a produção

Ambiente de teste de terceiro costuma ter dado sintético, limite de requisição diferente e comportamento de erro simplificado. Passar na sandbox é sinal fraco, e vale saber disso ao decidir o que homologar. Ver [[Homologação|Dev-Homologacao]].

## Por que documentar isso importa

Integração externa é um dos pontos mais comuns de falha silenciosa e de mudança de contrato inesperada. Ter isso mapeado acelera o diagnóstico durante um incidente e alimenta a [[Investigação de incidente|Rastreabilidade-Investigacao-de-incidente]].

Mudança que afeta uma integração existente merece um [[ADR|Dev-Decisoes-de-arquitetura-ADRs]], principalmente quando envolve trocar de fornecedor ou de protocolo.

## Sob trunk-based

Adotar, trocar ou remover integração é o caso típico de [[Branch by abstraction|Dev-Branch-by-abstraction]]: a abstração permite manter a integração antiga funcionando enquanto a nova é construída, e alternar entre as duas com uma [[feature toggle|Dev-Feature-toggles]].

Vale também poder desligar uma integração instável sem deploy. Uma ops toggle por integração externa é barata de criar e resolve o incidente em segundos.

---

[[Voltar: arquitetura|Dev-arquitetura]] | [[Inicio|Home]]