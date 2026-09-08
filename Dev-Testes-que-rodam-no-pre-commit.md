# Testes que rodam no pre-commit

Um subconjunto pequeno e muito rápido de verificações que roda localmente antes de o commit ser criado. Feedback quase instantâneo, antes de chegar ao [[Pipeline CI/CD|Dev-Pipeline-CI-CD]].

## O que cabe aqui

- Lint e formatação automática
- Testes unitários rápidos, relacionados ao arquivo alterado
- Checagem de segredo commitado por acidente. Ver [[Segurança e gestão de segredos|Dev-Seguranca-e-gestao-de-segredos]]

## O que não cabe aqui

Qualquer coisa que demore mais que alguns segundos. Testes de integração, de ponta a ponta ou a suíte completa ficam para o pipeline. Ver [[Suíte de commit vs. suíte noturna|Dev-Suite-de-commit-vs-suite-noturna]].

Pre-commit lento faz as pessoas pularem o hook com `--no-verify`, o que anula o propósito. E quem pula uma vez tende a pular sempre.

## Prefira corrigir a bloquear

Formatação e ordenação de importação podem ser aplicadas automaticamente, em vez de recusar o commit e pedir que a pessoa arrume. Bloqueio para o que a ferramenta sabe consertar sozinha é atrito sem ganho.

Reserve o bloqueio para o que exige decisão humana: teste falhando, segredo detectado.

## Não substitui o pipeline

O hook roda na máquina de quem commita, com a configuração e o estado daquela máquina. Ele existe para encurtar o ciclo de feedback, não para garantir nada.

A verificação que vale é a do pipeline, que roda igual para todos, sobre o código integrado. Ver [[Build auto-testável|Dev-Build-auto-testavel]].

## Rodar a suíte antes de empurrar

O hook cobre segundos de verificação. Antes de empurrar para a main, vale rodar a suíte de commit localmente: é o que evita a maior parte das quebras. Ver [[Build quebrado é prioridade zero|Dev-Build-quebrado-e-prioridade-zero]].

Isso não precisa ser hook. Hook de push que demora minutos incomoda tanto quanto pre-commit lento, e o hábito funciona melhor que a obrigação neste caso.

## Configuração compartilhada

<!-- DEFINIR: como os hooks são instalados e mantidos sincronizados entre as máquinas do time -->

Hook que cada pessoa configura por conta própria fica diferente entre máquinas, e o time perde a garantia mínima. Vale versionar a configuração no repositório e ter a instalação como parte do [[Setup do ambiente local|Onboarding-Setup-do-ambiente-local]].

---

[[Voltar: Estratégia de testes automatizados|Dev-Estrategia-de-testes-automatizados]] | [[Inicio|Home]]