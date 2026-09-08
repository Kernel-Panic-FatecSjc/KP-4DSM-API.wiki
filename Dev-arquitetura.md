# Arquitetura

Documentação viva do sistema: como ele é estruturado, como os dados fluem e quais decisões moldaram isso. As páginas desta seção são específicas do produto e servem de esqueleto para o time preencher e manter.

## Nesta seção

- [[Visão geral do sistema|Dev-Visao-geral-do-sistema]]
- [[Diagrama de componentes|Dev-Diagrama-de-componentes]]
- [[Modelo de dados|Dev-Modelo-de-dados]]
- [[Integrações externas|Dev-Integracoes-externas]]
- [[Decisões de arquitetura (ADRs)|Dev-Decisoes-de-arquitetura-ADRs]]
- [[Padrões de código e convenções|Dev-Padroes-de-codigo-e-convencoes]]
- [[Observabilidade e logs|Dev-Observabilidade-e-logs]]

## Regra prática

Documentação de arquitetura desatualizada é pior do que a ausência dela, porque engana quem confia. Sempre que houver mudança relevante — nova integração, alteração no modelo de dados, decisão registrada em ADR — atualize a página como parte da entrega, não depois. Ver [[Definition of Done|Agil-Definition-of-Done]].

## Documente o que muda devagar

A defesa contra desatualização não é disciplina, é escolher bem o que registrar. Página que descreve o sistema em detalhe fino desatualiza sozinha em semanas; página que explica limites, responsabilidades e o porquê das escolhas continua válida por anos.

Detalhe que o código já expressa não precisa ser duplicado aqui. O que o código não conta é a intenção: por que este limite existe, o que foi considerado e descartado, qual restrição levou a esta escolha.

## O ADR é o registro mais durável

Diagrama envelhece; decisão datada, não. Um ADR descreve o contexto do momento e continua verdadeiro mesmo depois que a decisão for revertida — nesse caso, um novo ADR a substitui e o anterior permanece como histórico.

É também o que mais serve à [[Rastreabilidade de requisitos|Rastreabilidade-de-requisitos]]: liga a estrutura atual do sistema ao requisito ou à restrição que a motivou.

## Diagrama gerado é melhor que diagrama desenhado

Quando o diagrama puder ser derivado do código ou da configuração, prefira gerar. Diagrama desenhado à mão registra o sistema no dia em que alguém teve tempo, e a divergência aparece justamente quando alguém precisa dele.

Se for desenhar, use formato que viva no repositório e possa ser revisado junto com o código.

<!-- DEFINIR: qual ferramenta de diagrama o time usa, e onde os arquivos ficam -->

---

[[Voltar: Processos de desenvolvimento|Processos-de-desenvolvimento]] | [[Inicio|Home]]