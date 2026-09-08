# Dev Team

Time multidisciplinar responsável por transformar história de usuário em software funcionando em produção, do design técnico ao deploy.

## Responsabilidades

- Estimar e planejar o próprio trabalho junto ao PO. Ver [[Estimativa e pontuação|Agil-Estimativa-e-pontuacao]]
- Decidir *como* implementar cada história
- Seguir os [[Processos de desenvolvimento|Processos-de-desenvolvimento]] do time: trunk-based, CI, code review, testes
- Manter a qualidade técnica e a saúde do código no longo prazo, inclusive a [[Gestão de dívida técnica|Dev-Gestao-de-divida-tecnica]]
- Participar ativamente das [[Cerimônias|Agil-Cerimonias]], não só como ouvinte
- Questionar história mal definida antes de começar, em vez de adivinhar durante a implementação

## Autonomia esperada

O Dev Team não espera aprovação técnica de fora para decidir implementação. Decisões maiores de arquitetura são registradas como [[Decisões de arquitetura (ADRs)|Dev-Decisoes-de-arquitetura-ADRs]] para ficarem visíveis e revisáveis pelo time inteiro.

A contrapartida da autonomia é a transparência. Decidir sozinho é esperado; decidir em silêncio, não. Mudança que afeta código compartilhado, contrato de módulo ou o trabalho de outra pessoa é avisada antes, e a [[Daily|Agil-Daily]] costuma ser o lugar certo.

## Responsabilidade coletiva

O time responde pela entrega como time. Não existe "minha parte está pronta" enquanto a história não está pronta, e não existe código de dono único: qualquer pessoa pode mexer em qualquer parte, e todas respondem pelo que está na main.

Isso é pré-requisito do [[Trunk-based|Dev-Trunk-based]], não uma preferência cultural. Com integração diária, código com dono exclusivo vira gargalo já na primeira semana. Ver também [[Build quebrado é prioridade zero|Dev-Integracao-continua-Build-quebrado-e-prioridade-zero]]: quem está livre conserta, independentemente de quem quebrou.

---

[[Voltar: Papéis e responsabilidades|Agil-Papeis-e-responsabilidades]] | [[Inicio|Home]]