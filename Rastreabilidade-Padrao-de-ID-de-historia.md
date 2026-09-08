# Padrão de ID de história

## Formato sugerido

```
HIST-NNNN (ou o ID nativo gerado pelo board, ex.: PROJ-1234)
```

Se o board de gestão (Jira, Azure Boards etc.) já gera um ID único automaticamente, use esse ID diretamente em vez de criar um sistema paralelo — dois sistemas de numeração para a mesma coisa é fonte garantida de inconsistência.

## Onde o ID aparece

- No commit, seguindo o [[Padrão de commit|Dev-Padrao-de-commit]]
- No PR, conforme [[Pull request: abertura e aprovação|Dev-Pull-request-abertura-e-aprovacao]]
- Linkado ao requisito de origem, veja [[Do requisito à história|Rastreabilidade-Do-requisito-a-historia]]

## Histórias derivadas de uma história maior

Quando uma história é fatiada (veja [[Como fatiar uma história grande|Agil-Como-fatiar-uma-historia-grande]]), cada fatia recebe seu próprio ID, mas todas mantêm referência à história/épico original, preservando o [[Vínculo com o item no board|Rastreabilidade-Vinculo-com-o-item-no-board]].

---

[[Voltar: Identificadores e nomenclatura|Rastreabilidade-Identificadores-e-nomenclatura]] | [[Inicio|Home]]
