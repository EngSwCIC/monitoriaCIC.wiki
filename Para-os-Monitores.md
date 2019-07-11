### Descrição

Esta página tem por finalidade auxiliar os monitores na correção do software.

### Branch de entrega

O código para correção estará na branch [master] desse repositório.

### Dica pra rodar o RSpec

Os arquivos spec nos deram uma certa dor de cabeça durante o desenvolvimento. Deixando claro que já chegou em nossas mãos assim, existe um bug (codenome: lucifer) que se manifesta após a execução do RSpec que causa interferências nos outros testes. O membro Pedro Henrique, o descobridor do bug, após quebrar a cabeça durante um tempo, descobriu que ao rodar o comando [rails db:drop db:create db:schema:load] era possível eliminar o bug (até a próxima execução do RSpec). Hoje (dia 11/07/2019) o Pedro Torres tomou a iniciativa de corrigir alguns bugs legados, e descobriu que ao rodar [rails db:test:prepare] após executar os testes do RSpec, também impede a manifestação do lucifer.

Portanto depois de rodar os testes RSpec, por favor, rodar o comando:

 - [rails db:test:prepare]

em casos de emergencia, usar o comando

 - [rails db:drop db:create db:schema:load]

### Mais informações sobre o bug

O bug em questão está relacionado com o método create() do FactoryBot. Esse, ao contrário do método build() da mesma classe, cria informação no banco de dados da aplicação que persiste mesmo após os testes. Isso afeta os resultados de testes posteriores, e por isso um reset no BD após os testes também resolve o problema.

Obrigado pela atenção, e que a força esteja com você.