# Documentação As is

## Estilo de Arquitetura

​	O projeto do grupo em questão utiliza uma estilo arquitetural baseado em **Camadas**, mais precisamente o estilo **Client-Servidor**. 

​	Nesse estilo arquitetural, existem 2 camadas principais:

- [Back-end](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/tree/main/Back-end)
- [Front-end](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/tree/main/Front-end)

​	A comunicação entre essas duas camadas é feita por chamadas HTTP através da internet. Essas chamadas, ou comunicações, são [iniciadas pelo cliente](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/Front-end/src/pages/Cadastro/index.js#L24). Não existe comunicação entre os clientes.

### Back-end

​	Dentro do Back-end, a aplicação está organizada em um padrão MVC, porém sem a View, que seria o Front-end. Existe a pasta [models](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/tree/main/Back-end/src/models), em que cada entidade se encontra em um arquivo. A pasta [controllers](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/tree/main/Back-end/src/controllers) contém cada controller em um arquivo.

​	A arquitetura do Back-end fica dessa forma:

![Arquitetura As Is Back-end](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/46525bf8026b18f7bd5d0af29c52fbccc73d36c1/docs/Aps/Diagrama%20As%20Is-Back-end%20(1).png)

Para entender melhor a função de cada um desse módulos, observe a tabela de responsabilidades abaixo:

|       Módulo        |   Responsabilidade  |
| ------------------- | ------------------- |
|       [Server](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/Back-end/src/server.js)| Ponto de partida do Back-end. É nesse arquivo que é feita a conexão com o MongoDB. Esse arquivo inicia o App Express e inclui o arquivo de rotas.|
|       [Routes](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/Back-end/src/routes/index.js)      | Esse módulo faz a gestão das possíveis rotas disponibilizadas pela aplicação, interagindo com a camada de Controllers para realizar as transações necessárias.                  |
|       [usuariosController](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/Back-end/src/controllers/usuariosController.js)        |  Módulo que interage com a camada de Models da aplicação,especificamente com o módulo [Usuario](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/Back-end/src/models/Usuarios.js), com o objetivo de realizar transações no banco de dados.                   |
|       [disciplinasController](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/Back-end/src/controllers/disciplinasController.js)        |  Módulo que interage com a camada de Models da aplicação,especificamente com o módulo [Disciplinas](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/Back-end/src/models/Disciplinas.js), com o objetivo de realizar transações no banco de dados.                   |
|       [atividadesController](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/Back-end/src/controllers/atividadesController.js)        |   Módulo que interage com a camada de Models da aplicação,especificamente com o módulo [Atividades](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/Back-end/src/models/Atividades.js), com o objetivo de realizar transações no banco de dados.                  |
|       [Usuarios](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/Back-end/src/models/Usuarios.js)        |  Representa a entidade "Usuarios" no banco de dados.                   |       [Perfil](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/Back-end/src/models/Perfil.js)
|       [Disciplinas](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/Back-end/src/models/Disciplinas.js) | Representa a entidade "Disciplinas" no banco de dados.
|       [Atividades](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/Back-end/src/models/Atividades.js) | Representa a entidade "Atividades" no banco de dados.

### Front-end

![Arquitetura As Is Front-end](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/b8294e51ce5748074e566feaabacabbaaff48975/docs/Aps/Diagrama%20As%20Is-Front-end%20(1).png)

Para entender melhor a função de cada um desses módulos observe a tabela de responsabilidades abaixo: 

|        Componente   |   Responsabilidade  |
| ------------------- | ------------------- |
|  [Index](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/Front-end/src/index.js)              | Ponto de partida para uma aplicação em React. Arquivo que será referenciado pelo HTML. |
|  [App](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/Front-end/src/App.js)                | Este componente encapsula toda a aplicação em React. O componente de rotas fica dentro do App. |
|  [Routes](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/Front-end/src/routes.js)             | Realiza a gestão das rotas disponibilizadas pela aplicação. Mapeia cada url a um componente para ser usado no [App](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/Front-end/src/App.js) |
|  [Pages](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/tree/main/Front-end/src/pages)              | Módulo responsável por armazenar as páginas que serão renderizadas na aplicação. |
|  [Store](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/tree/main/Front-end/src/store)              | Módulo que encapsula o Redux na aplicação. |
|  [Index (Store)](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/Front-end/src/store/index.js)      | Cria uma store do redux utilizando os reducers. |
|  [Reducer](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/Front-end/src/store/reducer.js)            | Contém o reducer da aplicação além de conter o estado global inicial da aplicação. |
|  [Atividades](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/tree/main/Front-end/src/pages/Atividades)  |  Componente de visualizar uma lista das atividades que o usuário criou.|
|  [Cadastro](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/tree/main/Front-end/src/pages/Cadastro)| Componente que é o usuário utiliza para realizar o cadastro na aplicação. |
| [CriarAtividade](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/tree/main/Front-end/src/pages/CriarAtividade) | Componente utilizado para criar uma atividade de certa disciplina|
| [CriarDisciplina](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/tree/main/Front-end/src/pages/CriarDisciplina) | Componente utilizado para criar uma disciplina.|
| [Disciplinas](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/tree/main/Front-end/src/pages/Disciplinas) | Componente utilizado para visualizar uma lista das disciplinas criadas pelo usuário. |
| [EditarAtividade](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/tree/main/Front-end/src/pages/EditarAtividade) | Componente utilizado para editar as informações de uma atividade. |
| [EditarDisciplina](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/tree/main/Front-end/src/pages/EditarDisciplina) | Componente utilizado para editar as informações de uma disciplina. |
| [EditarPerfil](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/tree/main/Front-end/src/pages/EditarPerfil) | Componente utilizado para editar as informações do perfil do usuário. |
| [Home](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/tree/main/Front-end/src/pages/Home) | Componente utilizado como página  inicial da aplicação. |
| [Login](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/tree/main/Front-end/src/pages/Login) | Componente utilizado como página  inicial da aplicação. |
| [Perfil](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/tree/main/Front-end/src/pages/Perfil) | Componente utilizado para o usuário visualizar as informações do perfil. |
| [VerAtividade](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/tree/main/Front-end/src/pages/VerAtividade) | Componente utilizado para o usuário ver as informações de uma atividade |
| [VerDisciplina](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/tree/main/Front-end/src/pages/VerDisciplina) | Componente utilizado para o usuário ver as informações de uma disciplina e as atividades relacionadas a essa disciplina|
|  [Cypress](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/tree/main/Front-end/cypress)   | Módulo de testes |

### Diagrama completo

A arquitetura completa da aplicação pode ser observada no diagrama abaixo. A comunicação entre o Front-end e Back-end acontece através de chamadas HTTP. As chamadas HTTP são iniciadas de dentro dos próprios componentes que ficam dentro de [Pages](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/tree/main/Front-end/src/pages).

![Arquitetura as is completa](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/46525bf8026b18f7bd5d0af29c52fbccc73d36c1/docs/Aps/Diagrama%20As%20Is-as%20is%20Completo.png)

### Diagrama de Comunicação

O diagrama de comunicação tem como objetivo mostrar como os objetos interagem para executar o comportamento de um caso de uso específico. Os casos de uso escolhidos nos diagramas abaixo são "Adicionar Usuario" e "Adicionar disciplina".

![Diagrama de comunicação 1](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/docs/Aps/AS_IS-Diagrama_comunica%C3%A7%C3%A3o-criar_usuario.png)
![Diagrama de comunicação 2](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/docs/Aps/AS-IS-Diagrama_comunicação-criar_disciplina.png)