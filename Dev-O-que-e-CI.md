# Integração Contínua (CI)

## O que é

Integração Contínua (*Continuous Integration*) é a prática de integrar as alterações de código ao branch principal com frequência, sendo que cada integração dispara automaticamente um processo de verificação: build, testes e análise estática.

A ideia central é **manter o branch principal sempre funcional** e encurtar ao máximo o tempo entre escrever um código com defeito e descobrir esse defeito.

## Como funciona

1. O desenvolvedor envia um commit ou abre um Pull Request.
2. O servidor de CI detecta o evento e inicia o pipeline.
3. Um ambiente limpo é provisionado, o código é clonado e as dependências instaladas.
4. As verificações rodam: lint, testes e build.
5. O resultado aparece no Pull Request. Se algo falhar, o merge é bloqueado.

## Por que usar

- **Detecção precoce de erros** — o defeito é encontrado em minutos, não semanas depois.
- **Menos conflitos de merge** — integrações pequenas e frequentes evitam divergências grandes entre branches.
- **Fim do "na minha máquina funciona"** — o build roda sempre em ambiente limpo e padronizado.

## CI e CD

- **Continuous Integration** — integrar e verificar o código automaticamente a cada alteração.
- **Continuous Delivery** — manter o código sempre pronto para publicação, com deploy acionado manualmente.
- **Continuous Deployment** — todo commit aprovado no pipeline vai para produção automaticamente.

A CI é pré-requisito das outras duas: sem verificação automatizada confiável, entregar continuamente só acelera a propagação de defeitos.