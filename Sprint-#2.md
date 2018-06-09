# Sprint \#2 : Planejamento

## 1. Resumo da Sprint
- Número da Sprint: 2
- Data de início: 24 de maio de 2018
- Data de conclusão: 06 de junho de 2018
- Pontos planejados: 31pts

## 2. Papéis
- Scrum Master: @bernas1104
- Product Owner: @JomaSnow
- Dev Team: @bernas1104 e @JomaSnow

## 3. Duplas de pareamento
- Como a equipe tem tamanho muito reduzido, o pair-programming não deve ser implementado.

## 4. Planejamento da Sprint
A partir do dia seguinte à conclusão da primeira _sprint_, foi dado o inicio ao planejamento da segunda _sprint_. Verificamos a presença de um bug no ato de registrar alunos que precisava ser corrigido e foram pensadas uma série de novas _issues_ para a _sprint_. Entre elas podemos citar: registro de professores, login com diferentes níveis de acesso, validação dos dados do registro (para alunos e professores), criação da página do perfil de usuário (com possibilidade de atualização dos dados), página de FAQ, entre outros...

Os papéis para a segunda _sprint_ foram invertidos, de forma que os membros possam ter contato com os diferentes papéis do método _Scrum_. Um maior cuidado na escolha das _issues_ foi necessário pois a quantidade de membros foi reduzida de quatro para apenas dois membros.

## 5. Mudanças
Durante o andamento da _sprint_ percebemos que havia a necessidade da adição de mais uma _issue_ para o _backlog_. A _issue_ era a criação de um _dashboard_ para os usuários acessarem as funcionalidades do sistema após a efetivação do _login_.
Foi adicionado um tópico extra no planejamento para segunda avaliação da disciplina.

## 6. Backlog
- Eu, enquanto usuário, consigo acessar o meu perfil;
- Eu, enquanto usuário, consigo editar o meu perfil;
- Eu, enquanto usuário, consigo acessar a página de FAQ;
- Eu, enquanto administrador, consigo cadastrar professores no sistema;
- Eu, enquanto usuário (aluno, professor ou administrador), consigo realizar login no sistema;
- Eu, enquanto usuário e logado no sistema, tenho acesso ao Dashboard;

Além das features descritas acima, há as seguintes tarefas tarefas técnicas:
- Bugfix: Corrigir o _redirect\_to_ do registro de alunos;
- Estudo: Implementar diferentes níveis de acesso (aluno, professor e administrador);
- Enhancement: Validar os dados do registro
  - Validar nome;
  - Validar email;
  - Validar matrícula;
  - Validar CPF;
  - Validar RG;
  - Validar Senha e Confirmação de Senha.

## 7. BDD's e TDD's
Na segunda _sprint_ a avaliação individual dos membros do grupo será baseada, em parte, na criação de testes para uma determinada feature. Os testes devem ser baseados nos modelos _Behaviour Driven Development_ e _Test Driven Development_.
As _branches_ criadas para tal avaliação irão seguir o padrão "tests/<feature>". Abaixo serão informadas as _branches_ criadas e seus responsáveis:

- Branch: tests/registroAluno | Responsável: Bernardo Costa Nascimento (@bernas1104);
- Branch: tests/ ...          | Responsável: João Marcos Schmaltz Duda (@JomaSwow);