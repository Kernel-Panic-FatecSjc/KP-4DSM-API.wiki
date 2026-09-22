# Documentação e onboarding

Onde cada tipo de documentação vive, como ela se mantém viva, como uma história é escrita e o que uma pessoa nova precisa para começar.

## Onde cada coisa é documentada

| O quê | Onde | Quem mantém |
|---|---|---|
| Arquitetura, decisões, convenções, processos | Esta wiki | Todo o time |
| Requisitos, mapeamento e matriz de rastreabilidade | Pasta `docs/` do repositório | PO e quem implementa |
| ADRs | <!-- DEFINIR: repositório (`docs/adr`) ou wiki --> | Quem toma a decisão |
| Como rodar e configurar o projeto | `README.md` de cada subprojeto | Quem muda o setup |
| Contrato de API | Gerado a partir do código | Automático |
| Comportamento esperado | Testes automatizados | Quem implementa |

A regra que organiza a tabela: **documentação fica o mais perto possível do que ela descreve.** O que muda junto com o código mora no repositório e é revisado no mesmo PR; o que atravessa o código — decisão, processo, contexto de negócio — mora na wiki.

### Documentação desatualizada é pior que ausente

Porque engana quem confia. A defesa não é disciplina, é escolher bem o que registrar:

- **Documente o que muda devagar.** Página que descreve o sistema em detalhe fino desatualiza sozinha em semanas; página que explica limites, responsabilidades e o porquê das escolhas continua válida por anos
- **Não duplique o que o código já expressa.** O que o código não conta é a intenção
- **Prefira o que é gerado ao que é desenhado.** Diagrama derivado da configuração real não mente
- **Atualizar faz parte da entrega**, no mesmo PR — está na Definition of Done, não é tarefa para depois

Quando uma página tiver um `<!-- DEFINIR: ... -->`, é uma decisão que o time ainda não tomou. Preencher é trabalho normal, não melhoria futura.

## Escrita de história de usuário

Uma história descreve valor do ponto de vista de quem usa, não uma lista de tarefas técnicas. É o contrato de entendimento entre PO, time de desenvolvimento e QA.

A história é um lembrete de conversa, não um documento que substitui a conversa. Se estiver tão detalhada que ninguém precisa perguntar nada, virou especificação; se estiver tão vaga que ninguém sabe por onde começar, não serve nem de lembrete.

### Estrutura padrão

**Título:** frase curta que resume a entrega. Descreva o resultado, não a implementação — "Permitir exportação de relatório em CSV", não "Criar endpoint de exportação".

```
Como [persona ou tipo de usuário]
Quero [ação ou funcionalidade]
Para [benefício ou motivo]
```

O **"para"** é a parte mais importante e a mais esquecida. Sem o motivo é fácil implementar a ação errada, e é justamente o motivo que permite ao time propor uma solução melhor quando a ação pedida não é a ideal.

O **"como"** também merece atenção. "Como usuário" não diz nada: quase toda funcionalidade tem um usuário. Nomeie o papel concreto.

```
Título: Permitir exportação de relatório em CSV

Como analista financeiro
Quero exportar o relatório mensal em CSV
Para conciliar os valores na planilha que uso no fechamento
```

Repare que o "para" revela o que o título não dizia: o arquivo vai ser aberto em planilha, o que traz consequências para separador decimal, codificação e formato de data. Sem o motivo, essas decisões cairiam na mão de quem implementa, sem contexto para acertá-las.

Os critérios de aceite vêm no formato Dado/Quando/Então — ver [[QA|QA]].

### INVEST

**I**ndependente, **N**egociável, **V**aliosa, **E**stimável, **S**mall, **T**estável.

É heurística, não regra. Independência total raramente existe, e uma história que falha em um dos critérios não é automaticamente inválida. Serve para localizar onde ela está frágil e decidir se vale corrigir.

### Quem escreve

Escrever é atribuição do PO, mas não é trabalho solitário. O time de desenvolvimento contribui com viabilidade e alternativas de fatiamento; o QA, com casos de borda que ninguém considerou. História escrita sozinha na véspera do refinamento é a origem da maior parte dos problemas.

<!-- DEFINIR: quais campos do board são obrigatórios? Ex.: épico, requisito de origem, responsável pelo aceite, estimativa -->

## Onboarding

O objetivo das primeiras semanas é ter contexto suficiente para contribuir com autonomia, sem precisar interromper o time a cada passo.

### Checklist

- [ ] Entender qual problema o produto resolve, quem são os usuários e como o time está organizado
- [ ] Liberar os acessos
- [ ] Montar o ambiente local
- [ ] Ler a [[Arquitetura|Arquitetura]] e os [[Processos da equipe|Processos-da-equipe]]
- [ ] Pegar a primeira tarefa

**Sugestão de primeira semana:** não tente entender o sistema inteiro de uma vez. Escolha uma funcionalidade pequena e já existente e siga o rastro completo — como ela nasceu como requisito, como virou commit e PR, e como chegou em produção. Isso dá uma amostra de todo o fluxo.

### Acessos

- [ ] Repositório de código (leitura e escrita)
- [ ] Board de gestão do time
- [ ] Pipeline de CI/CD (GitHub Actions)
- [ ] Ambiente de staging/homologação
- [ ] Ferramenta de comunicação do time
- [ ] Gestor de segredos
- [ ] Wiki e documentação
- [ ] VPN, se aplicável

Quem não tiver algum desses acessos após o primeiro dia deve avisar — não espere "descobrir" que falta algo no meio de uma tarefa.

### Setup do ambiente local

1. Clone o repositório
2. Instale as dependências de cada subprojeto (`npm ci` em `kernelpanic-backend/` e em `frontend/frontend/`)
3. Copie `.env.example` para `.env` e preencha os valores locais
4. Suba as dependências de infraestrutura via Docker Compose

   > **Atenção:** o `docker-compose.yml` do backend usa `postgres:16-alpine`, que não traz a extensão PostGIS. As migrations falham nessa imagem. Use `postgis/postgis:16-3.4`, a mesma da CI. Ver [[Integração contínua|Integracao-continua]]
5. Aplique as migrations e rode o seed
6. Rode lint, typecheck e build localmente para validar que o ambiente está íntegro
7. Suba a aplicação e confirme que ela responde

**Se algo quebrar**, confira antes se o problema já foi relatado recentemente — ambientes locais costumam ter os mesmos dois ou três problemas. Depois de resolver, atualize esta página com a solução para a próxima pessoa.

<!-- DEFINIR: comandos exatos de cada subprojeto e variáveis de ambiente necessárias -->

### Primeira tarefa

A primeira tarefa tem um objetivo diferente das demais: não é entregar valor rápido, é validar que você consegue percorrer o fluxo completo sozinho. Prefira algo pequeno, de baixo risco e bem definido.

1. Pegue a tarefa no board e mova para "em andamento"
2. Leia a história e os critérios de aceite. Se algo não estiver claro, pergunte — não assuma
3. Faça um commit pequeno seguindo o padrão de commit
4. Abra o PR e acompanhe o pipeline
5. Passe pelo code review e ajuste o que for pedido
6. Acompanhe o deploy e confirme que o comportamento esperado aconteceu

Ao final você deve saber, sem ajuda: rodar o ambiente local, criar um commit no padrão, abrir um PR e acompanhar o pipeline de CI.

### Quem é quem

<!-- DEFINIR: nomes, papéis e a quem procurar para cada assunto -->

## Glossário

| Termo | Significado |
|---|---|
| CI | Integração Contínua — ver [[Integração contínua\|Integracao-continua]] |
| CD | Entrega / Deploy Contínuo — ver [[Entrega contínua e deploy\|Entrega-continua-e-deploy]] |
| PO | Product Owner |
| PR | Pull Request |
| DoR | Definition of Ready |
| DoD | Definition of Done |
| ADR | Architecture Decision Record |
| CA | Critério de aceite, numerado dentro da história (`CA-01`) |
| US | User Story, base do escopo do commit (`USxx-yy`) |
| Trunk / main | Branch principal única, base do fluxo trunk-based |
| Feature toggle | Chave que liga e desliga uma funcionalidade em runtime, sem deploy |
| Keystone | Último commit de uma mudança, o que ativa o comportamento novo |
| Expand / contract | Mudança de contrato em etapas, sem quebrar consumidores |
| Shadow database | Banco vazio e descartável usado pelo Prisma para validar migrations |
| Backlog | Lista priorizada de itens de trabalho pendentes |

Encontrou uma sigla usada no time que não está aqui? Adicione uma linha — este glossário só é útil se for mantido atualizado.

---

[[Inicio|Home]]
