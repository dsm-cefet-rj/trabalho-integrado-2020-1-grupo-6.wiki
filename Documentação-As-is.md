# Documentação As is

## Estilo de Arquitetura

​	O projeto do grupo em questão utiliza uma estilo arquitetural baseado em **Camadas**, mais precisamente o estilo **Client-Servidor**. 

​	Nesse estilo arquitetural, existem 2 camadas principais:

- [Back-end](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/tree/main/Back-end)
- [Front-end](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/tree/main/Front-end)

​	A comunicação entre essas duas camadas é feita por chamadas HTTP através da internet. Essas chamadas, ou comunicações, são [iniciadas pelo cliente](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/Front-end/src/pages/Cadastro/index.js#L24). Não existe comunicação entre os clientes.

### Back-end

​	Dento do Back-end, a aplicação está organizada em um padrão MVC, porém sem a View, que seria o Front-end. Existe a pasta [models](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/tree/main/Back-end/src/models), em que cada entidade se encontra em um arquivo. A pasta [controllers](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/tree/main/Back-end/src/controllers) contém cada controller em um arquivo.

​	A arquitetura do Back-end fica dessa forma:

![Arquitetura As Is Back-end](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/docs/Aps/diagrama_backend%20(1).png)

Para entender melhor a função de cada um desse módulos, observe a tabela de responsabilidades abaixo:

|       Módulo        |   Responsabilidade  |
| ------------------- | ------------------- |
|       [Routes](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/Back-end/src/routes/index.js)      |                     |
|       [usuariosController](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/Back-end/src/controllers/usuariosController.js)        |                     |
|       [disciplinasController](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/Back-end/src/controllers/disciplinasController.js)        |                     |
|       [atividadesController](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/Back-end/src/controllers/atividadesController.js)        |                     |
|       [Usuarios](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/Back-end/src/models/Usuarios.js)        |                     |       [Perfil](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/Back-end/src/models/Perfil.js)
|       [Disciplinas](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/Back-end/src/models/Disciplinas.js)
|       [Atividades](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/Back-end/src/models/Atividades.js)

### Front-end

![Arquitetura As Is Front-end](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/docs/Aps/front_end_diagrama_pacotes.png)

Para entender melhor a função de cada um desses módulos observe a tabela de responsabilidades abaixo: 

|        Módulo       |   Responsabilidade  |
| ------------------- | ------------------- |
|  Models             |                     |
|  Routes             | Realiza a gestão das rotas disponibilizadas pela aplicação. Interage com a camada de Controllers com o objetivo de realiar as transações necessárias.                   |
|  Controllers        |                     |
|  Pages              | Módulo responsável por armazenar as páginas que serão renderizadas na aplicação. Elas se conectam ao backend para buscar as informações necessárias para criar suas páginas de forma dinâmica.|
|  Components         |                     |
|  Render             |                     |
|  Database           | Responsável por armazenar as informações da aplicação e usuários.                    |
|  Testes Unitários   | Tem o objetivo de realizar os testes da aplicação, de modo a garantir seu funcionamento.                    |