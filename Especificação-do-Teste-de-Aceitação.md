# Teste de Aceitação

## História do Usuário - Método Ágil


**BRUNA EDUARDA RIGUEIRA CAPISTRANO**

**CÁSSIO FERNANDO BRITO DE SOUZA**

**GABRIEL SOUTO DE JESUS AUGUSTO**


***

PROF. DIOGO SILVEIRA MENDONCA

TESTE DE SOFTWARE

***

## Estrutura
_BDD - Behavior Driven Development_

> **Dado** - (Given - Estado)

> **Quando** - (When - Entrada)

> **Então** - (Then - Resultado Esperado)


## Testes

1. [Fazer Login](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/Front-end/cypress/integration/fazer_login.feature)
2. [Criar Conta](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/Front-end/cypress/integration/criar_conta.feature)
3. [Visualizar Perfil](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/Front-end/cypress/integration/visualizar_perfil.feature)
4. [Editar Conta](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/Front-end/cypress/integration/editar_perfil.feature)
5. [Criar Atividade](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/Front-end/cypress/integration/criar_atividade.feature)
6. [Visualizar Ativide](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/Front-end/cypress/integration/visualizar_atividade.feature)
7. [Listar Disciplinas](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/Front-end/cypress/integration/listar_atividade.feature)
8. [Editar Atividade](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/Front-end/cypress/integration/editar_atividade.feature)
9. [Criar Disciplina](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/Front-end/cypress/integration/criar_disciplina.feature)
10. [Visualizar Disciplina](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/Front-end/cypress/integration/visualizar_disciplina.feature)
11. [Listar Disciplinas](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/Front-end/cypress/integration/listar_disciplinas.feature)
12. [Editar Disciplina](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/Front-end/cypress/integration/editar_disciplina.feature)

<!--
### 1. Logar
Dado que existe um usuário ativo no sistema

Quando entro com o login e senha dele

Então o sistema autentica o usuário e exibe a tela inicial do sistema


### 2. Criar Conta

Dado que um usuário tenha clicado em “Cadastre-se aqui” na tela inicial

Quando entro com Nome completo, Nome do usuário, Curso, Senha, Confirme sua senha e com os campos preenchidos corretamente clica em “salvar”

Então* o sistema cria a conta e redireciona o usuário para a tela “Home com opções de visualização” já logado em sua conta

### 3. Listar Disciplinas
Dado que um usuário tenha cadastro no sistema e esteja logado em sua conta

Quando clicar em “→Minhas disciplinas” na Home

Então o Task Board deverá exibir a tela com a listagem das disciplinas em que o usuário está inscrito

### 4. Listar Atividades
Dado que um usuário tenha cadastro no sistema e esteja logado em sua conta

Quando que um usuário tenha clicado em “→Minhas atividades” na tela “Home com opções de visualização”

Então o usuário será redirecionado para a tela “Atividades” onde ele poderá visualizar todas as atividades criadas

### 5. Criar Disciplinas
Dado que um usuário tenha clicado no ícone “+” em Minhas Disciplinas

Quando entra com o Nome da Disciplina, Período, Horário, Local, Professor, Material e o Status

Então o Task Board retorna para a página da Disciplina com ela criada, aparecendo na listagem

### 6. Criar Atividades
Dado que um usuário esteja na página de visualização de uma disciplina específica

Quando ele clica no ícone “+” ao lado de “Atividades” e preenche Nome da atividade, Data da entrega, Pontuação máxima, Status, Tipo, Descrição e Nota final

Então o Task Board retorna para a página da Disciplina para a qual a atividade foi criada, com ela aparecendo na listagem de atividades da disciplina

### 7. Editar Disciplinas
Dado que um usuário tenha clicado no botão de editar na tela da disciplina

Quando o usuário edita o Nome da disciplina, Período, Horário, Local, Professor, Material ou status da disciplina

Então o sistema salva as alterações feitas e as exibe

### 8.Editar Atividades
Dado que um usuário tenha clicado em uma atividade da lista de Minhas Atividades

Quando o usuário clicar no ícone de “edição” da atividade selecionada, ele edita o Nome da Atividade, Data de Entrega, Pontuação Máxima, Status, Tipo, Descrição e Nota Final preexistentes.

Então retorna para a página da atividade que acabou de ser editada

### 9. Remover Disciplinas
Dado que um usuário tenha clicado em uma disciplina da lista “Minhas disciplinas”

Quando o usuário clicar no ícone da “lixeira”

Então a disciplina será removida e ele será redirecionado para a página de visualização das Disciplinas

### 10. Remover Atividades
Dado que um usuário tenha clicado em uma atividade da lista Minhas Atividades

Quando o usuário clicar no ícone da “lixeira”

Então a atividade será removida e ele será redirecionado para a página da disciplina onde estava a atividade
-->