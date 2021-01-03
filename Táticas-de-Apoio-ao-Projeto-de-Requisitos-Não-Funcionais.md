# Táticas de Apoio ao Projeto de Requisitos Não Funcionais

## Propostas para Performance:
- Otimizar o processamento removendo códigos repetidos
- Reduzir o tempo de espera em tarefas de consulta por meio de processamento assíncrono

## Propostas para Segurança:

**Third-Party Security Infrastructure**

* Aplicação da tática "Third-Party Security Infrastructure", de modo a permitir autenticação de usuários a partir de ferramentas de terceiros.

**Authenticate the Principals**

* Tática responsável por garantir que um mesmo id não esteja em mais de uma sessão simultaneamente, de modo a prevenir ataques de força bruta.

** Authorize Access **

* Tática responsável por garantir a implementação de login em todas as rotas.

## Propostas para Usabilidade:
- Separação da interface do usuário do processamento funcional. Essa característica já está sendo atendida pelo sistema, pois o mesmo foi planejado com uma arquitetura do tipo cliente-servidor, dividindo a aplicação entre a interface e o processamento.