# Documentação To Be

## Estilo de Arquitetura proposto

​	O projeto do grupo em questão continuará utilizando um estilo arquitetural baseado em **Camadas**, como o estilo **Client-Servidor**. Entretanto, propomos uma organização do projeto baseada no "_duck pattern_". O _duck pattern_ é um padrão que prioriza a organização do projeto baseado nas suas funcionalidades. Essa modificação foi proposta pois, com esse padrão, a manutenibilidade do software é melhorada, facilitando o trabalho dos desenvolvedores em modificações futuras.

​	O projeto continuará sendo dividido em duas camadas principais, que são:

- [Back-end](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/tree/main/Back-end)
- [Front-end](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/tree/main/Front-end)
	
### Back-end(sem alteração)

​	Dentro do Back-end, a aplicação está organizada em um padrão MVC, porém sem a View, que seria o Front-end. Existe a pasta [models](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/tree/main/Back-end/src/models), em que cada entidade se encontra em um arquivo. A pasta [controllers](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/tree/main/Back-end/src/controllers) contém cada controller em um arquivo.

​	A arquitetura do Back-end continua dessa forma:

![Arquitetura To Be Back-end](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/docs/Aps/diagrama_backend%20(1).png)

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

![Arquitetura To Be Front-end](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/docs/Aps/diagrama_front_end_to_be.png)

Para entender melhor a função de cada um desses módulos observe a tabela de responsabilidades abaixo: 

|        Módulo       |   Responsabilidade  |
| ------------------- | ------------------- |
|  Models             |                     |
|  Routes             | Realiza a gestão das rotas disponibilizadas pela aplicação. Interage com a camada de Controllers com o objetivo de realiar as transações necessárias.                     |
|  Controllers        |                     |
|  Pages              |                     |
|  Home              |  Componente responsável pela renderização da página inicial da aplicação                  |
|  Perfil             | Componente responsável pela edição, visualização e criação de perfis                   |
|  Atividades              | Componente responsável pela criação, edição e visualização de atividades                    |
|  Disciplinas             | Componente responsável pela criação, edição e visualização de disciplinas                    |
|  Login              | Componente responsável pela efetivação do login do usuário                    |
|  Components         |                     |
|  Render             |                     |
|  Database           | Responsável por armazenar as informações da aplicação e usuários.                    |
|  Testes Unitários   | Tem o objetivo de realizar os testes da aplicação, de modo a garantir seu funcionamento.                    |