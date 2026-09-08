# Pipeline CI/CD

A automação que transforma o princípio de [[Integração contínua|Dev-Integracao-continua]] em algo que roda sozinho a cada commit.

Vale a distinção: o pipeline é a ferramenta, a integração contínua é a prática. Ter um não garante o outro. Ver [[O que é CI de verdade (e o que não é)|Dev-O-que-e-CI-de-verdade-e-o-que-nao-e]].

## Estágios típicos

1. **Build**: compila e prepara o projeto
2. **Testes rápidos**: a base da [[Pirâmide de testes|Dev-Piramide-de-testes]], que compõe o [[Build de dez minutos|Dev-Build-de-dez-minutos]]
3. **Análise estática**: lint e checagem de padrões. Ver [[Padrões de código e convenções|Dev-Padroes-de-codigo-e-convencoes]]
4. **Checagem de segurança**: segredo vazado, dependência vulnerável. Ver [[Segurança e gestão de segredos|Dev-Seguranca-e-gestao-de-segredos]]
5. **Deploy**: se tudo passou, o commit já é candidato a produção. Ver [[Deploy|Dev-Deploy]]

## Princípios

- Pipeline vermelho bloqueia merge, sem exceção manual "só desta vez"
- Cada estágio falha rápido: o mais barato e rápido roda primeiro
- O pipeline é código versionado, revisado como qualquer outro
- Mudança no pipeline recebe o mesmo cuidado do [[Code review|Dev-Code-review]]. Pipeline mal configurado produz falso verde
- O mesmo pipeline roda para todos os commits. Caminho alternativo para casos urgentes é o começo da erosão

## A falha precisa dizer o que fazer

Pipeline que falha com log de mil linhas e nenhuma indicação da causa transfere para cada pessoa o trabalho de investigar do zero. O resultado é o reflexo de reexecutar antes de ler.

Vale investir em saída legível: qual estágio falhou, qual teste, qual foi a diferença esperada. É o tipo de melhoria que se paga em poucas semanas.

## Falso verde é pior que vermelho

Vermelho errado incomoda e é corrigido. Verde errado passa despercebido e destrói a confiança em silêncio.

Casos comuns: etapa que falha mas não interrompe o pipeline, teste que não roda porque o filtro mudou, suíte que passa vazia porque nenhum arquivo foi encontrado. Vale verificar de tempos em tempos se o pipeline realmente falha quando deveria — quebrar algo de propósito e conferir é o teste mais barato.

## O pipeline também é mantido

Ele acumula etapa que ninguém sabe mais por que existe, cache mal configurado, dependência antiga. Como não é código de produto, costuma ficar sem dono.

Se o tempo de execução vem subindo ou as falhas intermitentes aumentam, isso é trabalho a ser priorizado como qualquer outro. Ver [[Gestão de dívida técnica|Dev-Gestao-de-divida-tecnica]].

## Segurança do próprio pipeline

O pipeline tem acesso a segredo de produção e permissão de deploy, o que o torna alvo. Duas precauções básicas: segredo não fica no arquivo de configuração, e commit vindo de fora não roda com as mesmas credenciais que commit interno.

Ver [[Segurança e gestão de segredos|Dev-Seguranca-e-gestao-de-segredos]].

<!-- DEFINIR: qual ferramenta de pipeline é usada, e quem tem permissão de alterá-la -->

---

[[Voltar: Processos|Dev-Processos]] | [[Inicio|Home]]