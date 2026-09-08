# Diagrama de componentes

Representação visual de como as partes do sistema se conectam. É o complemento visual da [[Visão geral do sistema|Dev-Visao-geral-do-sistema]].

## O que incluir

- Cada componente ou serviço principal, como uma caixa
- As conexões entre eles, com direção clara e o tipo indicado: chamada síncrona, fila, evento
- Fronteiras externas, onde o sistema conversa com [[Integrações externas|Dev-Integracoes-externas]]
- Bancos de dados e quem acessa cada um

## O que deixar de fora

Detalhe interno de componente, classe, tabela e configuração de infraestrutura. Esses envelhecem rápido e existem melhor documentados no próprio código.

Um diagrama que tenta mostrar tudo não é consultado, porque leva mais tempo para entender do que abrir o repositório. O critério é a pergunta que ele responde: quem fala com quem, e por qual meio.

## Prefira vários diagramas pequenos

Um único diagrama do sistema inteiro fica ilegível a partir de certo tamanho. Funciona melhor manter um panorama com poucas caixas e, quando necessário, diagramas específicos de um fluxo — autenticação, processamento de pedido, integração com determinado parceiro.

Cada um responde a uma pergunta e cabe na tela.

## Como manter

Prefira ferramenta versionável em texto, como Mermaid ou PlantUML, em vez de imagem estática. Assim o diagrama é revisado como código, dentro do próprio [[Code review|Dev-Code-review]], e não desatualiza em silêncio.

Quando a mudança de código altera a forma como os componentes se conectam, atualizar o diagrama faz parte da [[Definition of Done|Agil-Definition-of-Done]] daquela entrega.

Melhor ainda é gerar o diagrama a partir da configuração real, quando for possível. Diagrama gerado não mente; diagrama desenhado registra o sistema no dia em que alguém teve tempo.

## Exemplo em Mermaid

```mermaid
flowchart LR
    Cliente[App cliente] -->|HTTP| API[API]
    API -->|SQL| DB[(Banco principal)]
    API -->|publica| Fila[[Fila de eventos]]
    Fila --> Worker[Worker de processamento]
    Worker -->|HTTP| Parceiro{{Serviço externo}}
```

A wiki do GitHub renderiza Mermaid diretamente, então o diagrama pode viver no texto da página em vez de em anexo.

<!-- DEFINIR: substituir o exemplo acima pelo diagrama real do sistema -->

---

[[Voltar: arquitetura|Dev-arquitetura]] | [[Inicio|Home]]