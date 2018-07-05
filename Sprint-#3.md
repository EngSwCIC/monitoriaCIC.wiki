# Sprint \#3: Planejamento
## 1. Resumo da Sprint
- Número da _sprint_: 3
- Data de Início: 14 de junho de 2018;
- Data de conclusão: 06 de julho de 2018;
- Pontos planejados: 29pts.

## 2. Papéis
- Scrum Master: @JomaSnow;
- Product Owner: @bernas1104;
- Dev Team: @JomaSnow e @bernas1104;

## 3. Duplas de Pareamento
Para última _sprint_ irá ocorrer o pareamento - usando o software Discord - para alinhar a produção de código, assim como a equipe poder se ajudar para a última entrega que, do ponto de vista de features, será a maior de todas as _sprints_ realizadas.

## 4. Planejamento da Sprint
Para última _sprint_ do semestre devemos concluir o sistema do MonitoriaCiC. O sistema, atualmente (20/06/2018), conta com registro de alunos e professores e login dos usuários. Os próximos passos são o desenvolvimento dos sistemas:
- Cadastro de disciplinas pelos professores;
- Aplicação para monitoria por parte dos alunos;
- Sistema de definição do(s) monitor(es) escolhido(s) para cada disciplina;
- Cadastro dos dados bancários dos usuários;
- Função de exclusão dos alunos formados no semestre;
- Acompanhamento do processo de escolha dos monitores;

Para última entrega também será necessário o desenvolvimento de todos os testes para todas as features introduzidas desde a _sprint_ 1. Serão realizados testes de integração e unitários utilizando o Cucumber e RSpec respectivamente.

## 5. Mudanças
Nos últimos dias de _sprint_ foi verificado um entendimento errado do banco de dados. Para corrigir, foi necessário adicionar um _hotfix_ à branch _develop_. Além disso, foram desenvolvidos CRUDs para Disciplinas e Turmas que não estavam previstos inicialmente, aumento o total de pontos da _sprint_ para 29 pontos.

Ao final da _sprint_ foram encontrados _bugs_ na atualização do status da inscrição de monitoria. Também foram encontrados problemas em alguns dos testes unitários - quando executado em conjunto com todo o restante - devido a conflitos entre as _fixtures_ e _factories_ utilizadas. Adicionalmente foi corrigido todo o layout do site para uma versão final.

## 6. Backlog
- Feature: Editar perfil de aluno;
- Feature: Editar perfil de professor;
- Feature: Página disciplinas;
- Feature: Registrar disciplinas;
- Feature: Apagar disciplinas;
- Feature: Editar disciplinas;
- Feature: Página monitoria;
- Feature: Voluntariar monitor;
- Feature: Escolha monitor;
- Feature: Cadastro dos dados bancários;
- Feature: Apagar alunos formados;
- Epic: CRUD Turma;
- Hotfix: Refatorar permissões de Disciplina;
- Hotfix: Atualização do status de monitoria;
- Hotfix: Testes unitários: conflitos entre fixtures/factories;
- Hotfix: Layout do site.

## 7. Testes de Integração e Unitários
Como dito no tópico 4., para última entrega todas as features descritas no repositório precisam estar devidamente testadas. Tal como na _sprint_ 3, as _branches_ de teste irão seguir o formato "tests/<nome\_da\_feature>" e serão desenvolvidas pelo responsável da feature.
A verificação dos responsáveis pode ser feita [aqui](https://github.com/EngSwCIC/monitoriaCIC/issues) ou [aqui](https://app.zenhub.com/workspace/o/engswcic/monitoriacic/boards?repos=131644240).