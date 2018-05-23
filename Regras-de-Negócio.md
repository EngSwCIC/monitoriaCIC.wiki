# 1. Introdução
Aqui serão definidas as regras para utilização do sistemas, além da definição dos cenários para testes no sistema - utilizando o Cucumber/Capybara e RSpec.

# 2. Registro no sistema
## 2.1. Alunos
É possível realizar registro de alunos no sistema logo na página inicial da aplicação. Para realizar o cadastro, o usuário deve preencher o formulário com os campos: nome, matrícula, email, CPF, RG, senha e confirmação de senha. É de responsabilidade do usuário a veracidade dos dados.

No entanto, o usuário deve seguir um conjunto básico de regras no ato de registro. Quais sejam:
- Nome: o campo é **obrigatório**. Caso o usuário deixe o campo em branco, o cadastro não será realizado;
- Matrícula: o campo é **obrigatório**. Caso o usuário deixe o campo em branco, o cadastro não será realizado. Na versão atual do desenvolvimento do sistema, não há checagem para garantir que a matrícula tenha a quantidade de dígitos correto - 9 dígitos -, nem a garantia de que haja apenas números. Essa funcionalidades serão implementadas em _sprints_ futuras.
- Email: o campo é **obrigatório**. Caso o usuário deixe o campo em branco, ou tente preencher com um formato inválido, não será possível realizar o registro.
- CPF: o campo é **obrigatório**. Caso o usuário deixe o campo em branco, não será possível realizar o cadastro. Na versão atual do desenvolvimento do sistema, não há checagem para garantir que o CPF inserido é válido. Essa funcionalidade será implementada em _sprints_ futuras.
- RG: o campo é **obrigatório**. Caso o usuário deixe o campo em branco, não será possível realizar o registro.
- Senha e Confirmar Senha: ambos os campos são **obrigatórios**. Caso o usuário deixe um dos campos em branco, ou os campos contenham senhas diferentes, o cadastro não será realizado. Ainda não há checagem para garantir tamanhos mínimo e máximo, e tipos de caracteres válidos. Essas funcionalidades serão desenvolvidas em _sprints_ futuras.

# 3. Iniciar e finalizar sessão no sistema
Dado que o usuário possua uma conta registrada no banco do sistema, é possível entrar com sua conta para que o usuário possa acessar partes que requerem autentificação. é necessário apenas o email usado no registro e a senha cadastrada. Não será possível realizar a autentificação caso a senha esteja vazia ou incorreta, ou o email esteja vazio, incorreto ou em um formato inválido.

Após a autentificação do usuário, ele poderá acessar à mais páginas, editar seu perfil, e quando desejar, poderá realizar o precesso de saída do sistema ao eslecionar a opção Logout no menu.