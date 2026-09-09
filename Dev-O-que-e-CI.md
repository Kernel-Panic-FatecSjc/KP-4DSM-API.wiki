# O que é CI

## Definição de CI do projeto

Para ser CI de fato, o pipeline precisa ter:

- **Gatilho** — dispara automaticamente a cada push ou pull request, nas branches e pastas relevantes.
- **Ambiente de execução** — uma máquina com as ferramentas certas instaladas (Node, Python, compilador etc.).
- **Dependências reprodutíveis** — um lockfile garantindo que o CI instala exatamente as mesmas versões usadas localmente.
- **Build** — compilar/gerar o artefato final.
- **Testes automatizados** — validar que o código funciona, não só que compila.
- **Lint / análise estática** — pegar erros de estilo e problemas óbvios antes dos testes.
- **Critério de falha** — travar o merge se qualquer etapa falhar (via proteção de branch).
- **Feedback visível** — o status aparecendo direto no pull request.

---

[[Voltar: Integração contínua|Dev-Integracao-continua]] | [[Inicio|Home]]