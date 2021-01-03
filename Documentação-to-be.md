# Documentação To Be

## Estilo de Arquitetura proposto

​	O projeto do grupo em questão continuará utilizando um estilo arquitetural baseado em **Camadas**, como o estilo **Client-Servidor**. Entretanto, propomos uma organização do projeto baseada no "_duck pattern_". O _duck pattern_ é um padrão que prioriza a organização do projeto baseado nas suas funcionalidades. Essa modificação foi proposta pois, com esse padrão, a manutenibilidade do software é melhorada, facilitando o trabalho dos desenvolvedores em modificações futuras.

​	O projeto continuará sendo dividido em duas camadas principais, que são:

- [Back-end](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/tree/main/Back-end)
- [Front-end](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/tree/main/Front-end)
	
### Back-end(sem alteração)

​	Dentro do Back-end, a aplicação está organizada em um padrão MVC, porém sem a View, que seria o Front-end. Existe a pasta [models](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/tree/main/Back-end/src/models), em que cada entidade se encontra em um arquivo. A pasta [controllers](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/tree/main/Back-end/src/controllers) contém cada controller em um arquivo.

​	A arquitetura do Back-end continua dessa forma:

![Arquitetura To Be Back-end](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/46525bf8026b18f7bd5d0af29c52fbccc73d36c1/docs/Aps/Diagrama%20As%20Is-Back-end%20(1).png)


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

Uma mudança que sugerimos é que, os arquivos dos componentes, por exemplo o componente de [Atividades](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/0e76b3bbefda5a5f033e38d08b93c1eb4d449d80/Front-end/src/pages/Atividades/index.js), que não tenha o nome de index.js, e sim um nome que represente o que o componente faz.

![Arquitetura To Be Front-end](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/docs/Aps/diagrama_front_end_to_be.png)

Para entender melhor a função de cada um desses módulos observe a tabela de responsabilidades abaixo: 

|     Componente      |   Responsabilidade  |
| ------------------- | ------------------- |
| [Index](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/Front-end/src/index.js)              | Ponto de partida para uma aplicação em React. Arquivo que será referenciado pelo HTML.                            |
| [App](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/Front-end/src/App.js)                | Este componente encapsula toda a aplicação em React. O componente de rotas fica dentro do App.                    |
| [Routes](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/Front-end/src/routes.js)             | Realiza a gestão das rotas disponibilizadas pela aplicação. Mapeia cada url a um componente para ser usado no App |
| [Store](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/tree/main/Front-end/src/store)              | Módulo que encapsula o Redux na aplicação.                                                                        |
| [Index (Store)](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/Front-end/src/store/index.js)       | Cria uma store do redux utilizando os reducers.                                                                   |
| [Reducer](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/Front-end/src/store/reducer.js)            | Contém o reducer da aplicação além de conter o estado global inicial da aplicação.                                |
| Home               | Componente responsável pela renderização da página inicial da aplicação                                          |
| Perfil             | Componente responsável pela edição, visualização e criação de perfis                                              |
| Atividades         | Componente responsável pela criação, edição e visualização de atividades                                          |
| Disciplinas        | Componente responsável pela criação, edição e visualização de disciplinas                                         |
| Login              | Componente responsável pela efetivação do login do usuário                                                        |
| [Cypress](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/tree/main/Front-end/cypress)           | Componente que contém os testes da aplicação, de modo a garantir seu funcionamento.                               |

### Diagrama completo

O diagrama da arquitetura To be completa pode ser visualizado abaixo:

![Arquitetura To be completa](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/46525bf8026b18f7bd5d0af29c52fbccc73d36c1/docs/Aps/Diagrama%20As%20Is-To%20be%20Completo%20(4).png)

### Diagrama de Comunicação

O diagrama de comunicação tem como objetivo mostrar como os objetos interagem para executar o comportamento de um caso de uso específico. Os casos de uso escolhidos nos diagramas abaixo foram "adicionar usuario" e "Adicionar disciplina". A alteração executada nos Diagramas foi feita para adequar o back-end e o uso do Duck pattern.

![Diagrama de comunicação 1](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/docs/Aps/Diagrama_comunicação-criar_usuario.png)
![Diagrama de comunicação 2](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/docs/Aps/Diagrama_comunicação-criar_disciplina.png)