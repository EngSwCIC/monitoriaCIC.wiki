# 1. Resumo da Sprint
- Issues Técnicas
  - Hotfix: Disciplinas apenas para Admins;
- User stories
  - Eu, enquanto aluno, consigo editar as informações do meu perfil;
  - Eu, enquanto professor, consigo editar as informações do meu perfil;
  - Eu, enquanto admin, consigo acessar a página de disciplinas;
  - Eu, enquanto admin, consigo cadastrar novas disciplinas;
  - Eu, enquanto admin, consigo apagar disciplinas;
  - Eu, enquanto admin, consigo editar disciplinas;
  - Eu, enquanto aluno e professor, consigo acessar a página de monitoria;
  - Eu, enquanto aluno, consigo me inscrever para monitoria em uma turma;
  - Eu, enquanto professor, consigo aceitar ou recusar um aluno como monitor;
  - Eu, enquanto aluno, consigo cadastrar meus dados bancários;
  - Eu, enquanto admin, consigo apagar alunos;
  - Eu, enquanto professor, consigo acessar a página de turmas;
  - Eu, enquanto professor, consigo adicionar turmas para uma disciplina;
  - Eu, enquanto professor, consigo editar turmas que cadastrei para uma disciplina;
  - Eu, enquanto professor, consigo apagar turmas que cadastrei para uma disciplina;

# 2. Retrospectiva
## 2.1. Pontos Positivos
- Foi possível concluir todas as _issues_ propostas para a _sprint_ - mesmo que após a data de apresentação em sala;
- Corrigir todos os problemas encontrados e layout do site;
- Realizar todos os testes, unitários e de integração, do sistema.

## 2.2. Pontos Negativos
- Ao final da _sprint_ foi necessário trabalhar com muita pressa devido ao tempo. Apesar de conseguir concluir todas as _issues_ o tempo foi bastante curto para uma equipe com apenas dois membros.

## 2.3. Sugestões de melhorias
- Como a _sprint_ foi a última, não há sugestões de melhorias.

# 3. Gráficos
## 3.1. Burndown Chart
N/A

## 3.2. Velocity Chart
N/A

## 3.3. Release Chart
N/A

# 4. Commits Chart
N/A

# 5. Análise do Scrum Master
De maneira geral, o desenvolvimento do sistema não gerou muitas dificuldades. A equipe teve problemas com relação ao tempo - considerando que tinha metade do tamanho previsto, com apenas 2 membros -, além de problemas no entendimento do Banco de Dados fornecido (que não teve uma explicação, ou diagramas MER/MR para facilitar o uso). Ainda sobre o Banco de Dados, o mesmo possui vários problemas de redundância, além de chaves compostas - que ActiveRecord não aceita - e pequenas mudanças foram necessárias para possibilitar o avanço do desenvolvimento.

Após a apresentação em sala, no dia 02/04/2018, a equipe acelerou o processo de conclusão para que o layout fosse atualizado para a versão final, os bugs encontrados fossem resolvidos, a feature mais importante - a inscrição e aceitação/rejeição dos monitores - fosse implementada e o restante dos testes fosse desenvolvido.