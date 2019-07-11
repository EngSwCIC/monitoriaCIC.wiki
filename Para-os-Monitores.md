### Descrição

Esta página tem por finalidade auxiliar os monitores na correção do software.

### Branch de entrega

O código para correção estará na branch [master] desse repositório.

### Dica pra rodar o RSpec

Os arquivos spec nos deram uma certa dor de cabeça durante o desenvolvimento. Deixando claro que já chegou em nossas mãos assim, existe um bug (codenome: lucifer) que se manifesta após a execução do RSpec que causa interferências nos outros testes. O membro Pedro Henrique, o descobridor do bug, após quebrar a cabeça durante um tempo, descobriu que ao rodar o comando [rails db:drop db:create db:schema:load] era possível eliminar o bug (até a próxima execução do RSpec). Hoje (dia 11/07/2019) o Pedro Torres tomou a iniciativa de corrigir alguns bugs legados, e descobriu que ao rodar [rails db:test:prepare] antes de executar os testes do RSpec, impede a manifestação do lucifer.

Por tanto antes de rodar os testes RSpec, por favor, rodar primeiro o comando:

[rails db:test:prepare]

em casos de emergencia, usar o comando

[rails db:drop db:create db:schema:load]

Obrigado pela atenção, e que a força esteja com você.