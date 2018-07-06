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
![burdown-chart](https://preview.ibb.co/cYjwwd/image.png)

O gráfico de _burndown_ mostra que ao final da _sprint_, foi necessário acelerar o processo de desenvolvimento para conseguirmos concluir tudo. Isso se deve a dois motivos: equipe reduzida e a carga de final de semestre.

Apesar disso, conseguimos manter uma velocidade relativamente constante durante o período da última _sprint_ e, diferentemente da _sprint_ \#2, conseguimos completar todos os pontos previstos.

## 3.2. Velocity Chart
![velocity-chart](https://preview.ibb.co/nGzt9y/image.png)

No gráfico de _velocity_, é possível verificar que a _sprint_ \#3 foi a que teve o maior número de pontos previstos.
As primeiras duas _sprints_ foram mais focadas em desenvolver a base do sistema, que continha ações básicas como:
- Estudo do framework Rails;
- Estudo do banco de dados;
- Estudo de gems necessárioas
- Cadastro e edição de alunos e professores;
- Cadastro, edição e remoção de dados bancários;
- Desenvolvimento do layout básico;
- Desenvolvimento dos primeiros testes.
O que gerou uma carga maior para a última _sprint_, onde foi desenvolvido a parte principal do sistema: a aplicação e aceitação/rejeição de candidatos à monitoria.

## 3.3. Release Chart
![release-chart](https://preview.ibb.co/bsNGwd/image.png)

O gráfico de _release_ mostra os pontos desenvolvidos até a entrega final do sistema. É possível observar que foi possível concluir o sistema com 1 dia de antecedência.

# 4. Commits Chart
![commits-chart](https://preview.ibb.co/fdLp1d/image.png)

Como citado anteriormente, o gráfico de _commits_ mostra aceleração que foi necessária para finalizar a entrega do sistema. Os dias que antecederam a entrega foram os dias de maior atividade no repositório.

# 5. Análise do Scrum Master
De maneira geral, o desenvolvimento do sistema não gerou muitas dificuldades. A equipe teve problemas com relação ao tempo - considerando que tinha metade do tamanho previsto, com apenas 2 membros -, além de problemas no entendimento do Banco de Dados fornecido (que não teve uma explicação, ou diagramas MER/MR para facilitar o uso). Ainda sobre o Banco de Dados, o mesmo possui vários problemas de redundância, além de chaves compostas - que ActiveRecord não aceita - e pequenas mudanças foram necessárias para possibilitar o avanço do desenvolvimento.

Após a apresentação em sala, no dia 02/04/2018, a equipe acelerou o processo de conclusão para que o layout fosse atualizado para a versão final, os bugs encontrados fossem resolvidos, a feature mais importante - a inscrição e aceitação/rejeição dos monitores - fosse implementada e o restante dos testes fosse desenvolvido.