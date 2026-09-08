# Vínculo automático board ↔ repositório

A maioria dos boards de gestão (Jira, Azure Boards, GitHub Projects) tem integração nativa com o repositório: ao detectar o ID do item em um commit ou PR, o board exibe automaticamente o link de volta.

## O que configurar

- Integração ativada entre o board e o repositório
- Convenção de ID única e reconhecível pela integração, conforme [[Padrão de ID de história|Rastreabilidade-Padrao-de-ID-de-historia]]
- Transições automáticas de status quando fizer sentido (ex.: PR mergeado move o item para "em homologação")

## Cuidado

Automação de status não substitui julgamento humano — um PR mergeado não significa necessariamente que a história está pronta segundo a [[Definition of Done|Agil-Definition-of-Done]]. Configure a automação para agilizar o vínculo, não para tomar decisões de processo no lugar do time.

---

[[Voltar: Ferramentas e automação|Rastreabilidade-Ferramentas-e-automacao]] | [[Inicio|Home]]
