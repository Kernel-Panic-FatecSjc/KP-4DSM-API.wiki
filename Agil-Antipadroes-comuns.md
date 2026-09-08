# Antipadrões comuns

Estes são os erros que mais aparecem na escrita de história. Quando encontrar um deles no refinamento, aponte e devolva para ajuste em vez de tentar consertar durante a implementação.

- **História técnica disfarçada**: "Refatorar módulo X" sem valor perceptível ao usuário. Se for dívida técnica real, trate como tal em [[Gestão de dívida técnica|Dev-Gestao-de-divida-tecnica]] em vez de forçar um formato de usuário artificial.
- **História guarda-chuva**: tenta cobrir várias funcionalidades relacionadas de uma vez. Não cabe na sprint, não dá para estimar e só fica pronta no último dia. Ver [[Como fatiar uma história grande|Agil-Como-fatiar-uma-historia-grande]].
- **Critério de aceite vago**: "deve funcionar corretamente" não é testável. Todo critério precisa de um Dado/Quando/Então concreto. Ver [[Critérios de aceite|Agil-Criterios-de-aceite]].
- **Solução pré-definida no título**: "Criar endpoint POST /x" descreve a implementação, não o valor. Tira do Dev Team a chance de propor uma solução melhor e esconde o problema que se queria resolver.
- **"Para" ausente ou genérico**: sem o motivo real, ninguém consegue questionar se a ação pedida é mesmo a certa. "Para melhorar a experiência" não é motivo, é preenchimento.
- **Regra de negócio duplicada**: quando a mesma regra aparece reescrita, e levemente diferente, em histórias distintas, as versões divergem com o tempo e ninguém sabe qual vale. Documente uma vez e referencie.
- **Dependência escondida**: história que depende de outra sem dizer. Aparece no meio da sprint, quando já não dá para replanejar, e trava quem estava trabalhando nela.
- **Aceite sem responsável**: não está claro quem valida que a história ficou pronta. A entrega fica em limbo, ninguém aprova e o item volta na sprint seguinte.

---

[[Voltar: Escrita de história de usuário|Agil-Escrita-de-historia-de-usuario]] | [[Inicio|Home]]