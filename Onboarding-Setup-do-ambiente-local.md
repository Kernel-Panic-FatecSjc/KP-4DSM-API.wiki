# Setup do ambiente local

Passo a passo genérico para deixar o ambiente pronto. Substitua os comandos pelos específicos da stack do projeto.

## Passos

1. Clone o repositório principal.
2. Instale as dependências do projeto (gerenciador de pacotes da stack).
3. Copie o arquivo de variáveis de ambiente de exemplo (`.env.example` → `.env`) e preencha os valores locais.
4. Suba as dependências de infraestrutura local (banco de dados, filas, cache) via Docker Compose, se existir.
5. Rode as migrations/seeds do banco, se aplicável.
6. Rode a suíte de testes local para validar que o ambiente está íntegro — veja [[Estratégia de testes automatizados|Dev-Estrategia-de-testes-automatizados]].
7. Suba a aplicação localmente e confirme que ela responde.

## Se algo quebrar

Antes de perder tempo sozinho, confira se o problema já foi relatado por outra pessoa do time recentemente — ambientes locais costumam ter os mesmos dois ou três problemas recorrentes. Se não encontrar nada, documente o erro e peça ajuda; depois, considere atualizar esta página com a solução para a próxima pessoa.

---

[[Voltar: Onboarding|Onboarding]] | [[Inicio|Home]]
