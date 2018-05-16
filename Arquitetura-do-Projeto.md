## 1. Introdução
Este documento tem por objetivo, apresentar uma visão geral da arquitetura que será utilizada no desenvolvimento do projeto MonitoriaCIC, permitindo um maior entendimento de suas funcionalidades e facilitando a contribuição de desenvolvedores no futuro. Em caso de duvidas a respeito das ferramentas utilizadas, aconselha-se acessar a documentação das mesmas - que será disponibilizada ao final deste documento.

## 2. Representação da Arquitetura*
![Arquitetura do Projeto](https://preview.ibb.co/dObVmJ/arquitetura_MCIC.jpg)

### 2.1. Rails
Rails é um _framework_ de aplicações web que inclui tudo o que é necessário para criar uma aplicação web com suporte a banco de dados seguindo o padrão de projeto _Model-View-Controller_.
Enquanto _framework_, Rails possui alguns pilares fundamentais que o tornam uma excelente ferramenta de desenvolvimento para aplicações web. Os mais importantes são descritos a seguir:

1. Otimização - Rails não existiria sem Ruby - uma vez que é a linguagem responsável pela sua composição - e, sendo assim, segue os princípios da linguagem. Ruby foi uma linguagem desenvolvida para que o programador tivesse a maior facilidade possível na hora de desenvolver - e entender - código para uma aplicação. A linguagem foi pensada no paradigma de orientação a objetos, presa pela simplicidade de sintaxe, não repetição, suporte a meta-programação, entre outros.

2. Convenção sobre Configuração - Como dito anteriormente, Ruby é uma linguagem pensada para facilitar a vida do programador, e Rails segue essa mesma ideia. Em Rails é mais importante saber a convenção a ser utilizada, não importando tanto o entendimento de como a tarefa será realizada. Esse pensamento facilita muito o aprendizado de novos usuários do _framework_, uma vez que em outros _frameworks_ que não utilizam essa ideia, há um grande esforço inicial para se entender por onde começar.

3. Omakase - É um pilar semelhante ao 'Convenção sobre Configuração', porém em um nível mais alto. Enquanto _CsC_ se preocupa em como utilizar, da melhor maneira possível, _frameworks_ individuais, _omakase_ se preocupa com quais _frameworks_ e como eles se encaixam. Para alcançar os melhores resultados, Rails decidiu diminuir o privilégio de escolha do programador, para obter um ainda maior: apenas os melhores _frameworks_. Isso acontece por ter várias pessoas utilizando os mesmos _frameworks_ - o que gera um compartilhamento de experiências, favorecendo o ensino e aprendizado -, pessoas estão aperfeiçoando os mesmos _frameworks_.

#### 2.1.1. MVC
Para usar o Rails, é necessário entender o _design pattern_ MVC (Model-View-Controller).

1. A camada _Model_ representa o modelo de domínio e encapsula a lógica de negócio que é específica da aplicação. Em Rails, classes de _Model_ suportadas por banco de dados são derivadas do _ActiveRecord::Base_. O _Active Record_ permite você representar os dados das linhas do banco de dados como objetos e melhora-los com métodos da camada de negócio.

2. A camada _Controller_ é responsável por tratar as requisições HTTP que chegam e prover uma resposta adequada. Normalmente isso significa retornar HTML, mas os controladores do Rails também pode gerar XML, JSON, PDFs, _mobile-specific views_, e mais. Controladores carregam e manipulam modelos, e renderizam _view templates_ para gerar a resposta HTTP apropriada.

3. A camada _View_ é composta de "_templates_" que são responsáveis por prover a representação adequada dos recursos da aplicação. _Templates_ podem vir em vários formatos, mas a maioria são HTML com código Ruby embutido (arquivos HAML). São tipicamente renderizados para gerar uma resposta do controlador, ou para gerar o corpo de um email.

#### 2.2.2. Devise
É uma solução para autenticação em aplicações Rails. É compatível com o Rack, segue o modelo MVC, permite o _login_ de vários usuários simultaneamente e é baseado em um conceito de modularidade. É uma forma simples de desenvolver um sistema de _login_/_logout_ e até mesmo auxiliar no sistema de registro - já que um dos módulos da _gem_ é voltado para o registro de novos 'recursos' e o envio de email para a confirmação das contas.

### 2.2. MySQL
É um servidor de banco de dados relacional, com opção _open source_, bastante conhecido. É _multi-threaded_, _multi-user_ e utiliza SQL (_Structured Query Language_). Foi desenvolvido para uso tanto em sistemas críticos quanto para sistemas de uso em massa. Será utilizado no MonitoriaCIC para desenvolvimento e produção do sistema.

The MySQL™ software delivers a very fast, multi-threaded, multi-user, and robust SQL (Structured Query Language) database server. MySQL Server is intended for mission-critical, heavy-load production systems as well as for embedding into mass-deployed software. Oracle is a registered trademark of Oracle Corporation and/or its affiliates. MySQL is a trademark of Oracle Corporation and/or its affiliates, and shall not be used by Customer without Oracle's express written authorization. Other names may be trademarks of their respective owners. 

### 2.4. Puma
É uma pequena biblioteca que provê um servidor HTTP 1.1 rápido e concorrente para aplicações web em Ruby. Foi desenvolvido para trabalhar em conjunto apenas com o Rack, realizando a comunicação entre o cliente e a aplicação.

### 2.4. Rack
O Rack é outro componente que completa a comunicação entre o cliente e a aplicação. Ele provê uma interface mínima, modular e adaptável para o desenvolvimento de aplicações web em Ruby. Envolvendo as requisições respostas HTTP da maneira mais simples possível, unificando e refinando a API para servidores web, _frameworks_ web, e softwares no meio em uma única chamada de método.

### 2.5. Bootstrap
É um conjunto de ferramentas _open source_ para o desenvolvimento com HTML, CSS e JS. Auxilia na criação rápida de protótipos, ou para criação de aplicações com sistemas de _grid_ responsivos, componentes pré montados, e poderosos plugins construídos em jQuery.

## 3. Requisitos e Restrições Arquiteturais
**Linguagem**    |    Ruby  2.4.1

**Framework**    |    Rails 2.5.2

**Plataforma**   |    Web - Navegadores como Chrome, Firefox e Safari

**Segurança**    |    O sistema terá informações pessoais dos alunos e professores registrados no sistema que só poderão ser vistas pelos usuários e administradores do sistema. Ou somente pelos usuários.

## 4. Referências
### 4.1. [Rails](http://guides.rubyonrails.org/)

### 4.2. [Devise](https://github.com/plataformatec/devise/wiki)

### 4.3. [MySQL](https://www.mysql.com/)

### 4.4. [Puma](http://puma.io/)

### 4.5. [Rack](https://rack.github.io/)

### 4.6. [Bootstrap](https://getbootstrap.com/docs/4.1/getting-started/introduction/)

*Com avanço do desenvolvimento do projeto, a arquitetura pode ter adição de novas _gems_