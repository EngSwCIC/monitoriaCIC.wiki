## 1. Introdução
### 1.1. Descrição
O MonitoriaCIC é um projeto desenvolvido para a disciplina de Engenharia de Software (2018/1). O sistema serve para automatizar as inscrições e seleções de monitores para as disciplinas do depertamento de Ciência da Computação da Universidade de Brasília - podendo, eventualmente, ser estendido para outros departamentos da UnB. No sistema é possível:
- Se cadastrar; 
- Adicionar, editar e remover disciplinas;
- Adicionar, editar e remover turmas de disciplinas;
- Aplicar e desistir do processo de seleção de monitores; 
- Aceitar ou recusar um aluno como monitor;
- Adicionar e remover os dados bancários de um aluno;
- E editar o perfil de usuário.

O sistema foi totalmente desenvolvido utilizando Ruby on Rails e foi extensamente testado utilizando RSpec e Cucumber.
Os testes podem ser encontrados no diretório raiz da aplicação nas pastas 'spec/' e 'features/' respecitvamente.
Além disso, clicando [aqui](https://app.zenhub.com/workspace/o/engswcic/monitoriacic/boards?repos=131644240) é possível verificar como foram os andamentos das _sprints_ de desenvolvimento do sistema pelos gráficos de _burndown_ e _velocity_.

### 1.2. Objetivos
- Automatizar a inscrição dos alunos para postos de monitoria;
- Automatizar a seleção dos monitores para as disciplinas do departamento de Ciência da Computação;
- Estender o sistema para outros departamentos da Universidade de Brasília;

### 1.3. Contexto
O processo de inscrição de monitores na Universidade de Brasília atualmente é todo manual: o aluno deve se dirigir à secretaria do curso, preencher um formulário de inscrição, o formulário é processado e enviado ao professor da disciplina, o professor deve analisar os inscritos - verificando se atendem aos requisitos -, e ao final deve escolher o(s) monitor(es).
Levando em consideração a universidade como um centro de excelência de ensino, pesquisa e desenvolvimento, assim como a atual facilidade de acesso à sistemas de informação, esse projeto visa implementar um sistema automatizado para facilitar todo o processo, bem como criar novas ferramentas para auxiliar alunos, monitores e professores do departamento e da universidade.

### 1.4. Desenvolvedores
O MonitoriaCIC é um projeto de disciplina e, portanto, possui uma equipe de desenvolvimento pequena. A equipe é composta por:
- Bernardo Costa Nascimento (140080279)
- João Marcos Schmaltz Duda (150132131)

Além dos alunos diretamente envolvidos, ainda há o suporte do monitor Rafael Fazzolino e da professora Dra. Genaína Nunes Rodrigues.