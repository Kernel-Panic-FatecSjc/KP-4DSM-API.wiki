# Auditoria e conformidade

Quando um auditor, cliente ou regulador pergunta "quem autorizou essa mudança, e por quê", a resposta precisa ser rastreável — não reconstruída de memória.

## O que a rastreabilidade viabiliza aqui

- Provar que toda mudança em produção tem origem em um requisito aprovado, não em decisão informal não documentada
- Mostrar quem revisou e aprovou cada mudança, via [[Do commit ao PR|Rastreabilidade-Do-commit-ao-PR]]
- Demonstrar que mudanças em dado sensível seguiram o processo de [[Segurança e gestão de segredos|Dev-Seguranca-e-gestao-de-segredos]]
- Gerar evidência histórica sem depender de memória de quem participou

## Prática recomendada

Trate a referência ao requisito/história em cada commit (veja [[Padrão de commit|Dev-Padrao-de-commit]]) como não-negociável nas áreas com exigência de conformidade — é o elo mais barato de manter e o mais caro de reconstruir depois.

---

[[Voltar: Por que rastrear|Rastreabilidade-Por-que-rastrear]] | [[Inicio|Home]]
