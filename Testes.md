# Sumário
- [Sumário](#sumário)
- [Sobre](#sobre)
- [Performance](#performance)
  - [Teste de performance com JMeter](#teste-de-performance-com-jmeter)
  - [Teste de performance com Lighthouse](#teste-de-performance-com-lighthouse)
- [Segurança](#segurança)
  - [Broken Authentication](#broken-authentication)
  - [Sensitive Data Exposure](#sensitive-data-exposure)
  - [Broken Access Control](#broken-access-control)
  - [Using Components with Known Vulnerabilities](#using-components-with-known-vulnerabilities)
    - [Relatório de dependências](#relatório-de-dependências)
  - [Issues de Segurança](#issues-de-segurança)
  - [Dados armazenados e passados](#dados-armazenados-e-passados)
- [Usabilidade](#usabilidade)
  - [Issues de Usabilidade](#issues-de-usabilidade)

# Sobre
Essa página busca relatar o resultado dos testes de performance, segurança e usabilidade da aplicação.

# Performance
Os testes de performance nessa aplicação foram realizados com a ferramenta [lighthouse](https://developers.google.com/web/tools/lighthouse) para verificar os indicadores de performance da aplicação, bem como foi utilizada a ferramenta JMeter para simular a utilização das principais funcionalidades da aplicação por 1001 usuários simultâneos.

## Teste de performance com JMeter

Para realização do teste de performance com a ferramente JMeter, foi projetado plano de teste com a seguinte configuração:
* Number of Threads(users): 1001;
* Ramp-up period (seconds): 1;
* Loop-count: 1;
* Usuários diferentes a cada iteração;
* Carga de arquivos .csv com mais de 1000 registros em cada collection;

[**Gráfico de resultados do teste de carga com 1001 usuários simultâneos**](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/docs/Testes/testes%20de%20performance/graf-result-1001.png)
![](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/docs/Testes/testes%20de%20performance/graf-result-1001.png)

* O número total de amostras enviadas ao servidor foi de 13013 (em preto).

* A média do número total de amostras enviadas ao servidor foi de 1970 (em azul).

* O desvio-padrão em tempo real de saída foi de 2826 (em vermelho). Idealmente, este número deveria ser zero, ou muito baixo.

* A taxa de throughput (número de requisições que o servidor processou por minuto) foi de cerca de 24,490 por minuto (em verde).

* A mediana (número que divide as amostras em duas metades iguais) foi de 1231 (em roxo).


[**Resultados do teste da utilização da aplicação por 1001 usuários simultâneos:**](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/docs/Testes/testes%20de%20performance/summaryreport-1001.png)

![](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/docs/Testes/testes%20de%20performance/summaryreport-1001.png)

As taxas de erro ficaram abaixo de 5%, considerando todas as funcionalidades testadas. Os resultados demonstram comportamento com performance adequada para a quantidade de acessos simulada. 

[**Grafo de Tempo de Resposta**](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/docs/Testes/testes%20de%20performance/responsetimegraph.png)

![](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/docs/Testes/testes%20de%20performance/responsetimegraph.png)

As ações de inserção de atividade e disciplina no banco de dados tiveram maior tempo de resposta em comparação com as demais, o que era esperado, tendo em vista que há mais campos envolvidos.

## Teste de performance com Lighthouse
Resultados dos indicadores de performance de acordo com a ferramenta lighthouse:

[**Página de Cadastro**](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/docs/Testes/testes%20de%20performance/cadastro1_perf.pdf)

|Critério          |Nota        |
|:------------:    |:-----------|
|Performance       |98          |


Foram identificadas algumas oportunidades de melhoria de performance, a saber:
|Oportunidades de melhoria de performance                            |
|:------------------------------------------------------------------:|
| Remover código JavaScript não utilizado                            |
| Remover módulos duplicados                                         |
| Evitar o envio de legado de Javascript para navegadores modernos   |



[**Página de Login**](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/docs/Testes/testes%20de%20performance/login_perf.pdf)

|Critério          |Nota        |
|:------------:    |:-----------|
|Performance       |98          |

Foram identificadas algumas oportunidades de melhoria de performance, a saber:
|Oportunidades de melhoria de performance                            | Estimativa de tempo economizado (em segundos)|
|:------------------------------------------------------------------:|:---------------------------------------------|
|Remover código JavaScript não utilizado                             |0.16                                          |
    

[**Página Inicial**](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/docs/Testes/testes%20de%20performance/home_perf.pdf)

|Critério          |Nota        |
|:------------:    |:-----------|
|Performance       |99          |



Foram identificadas algumas oportunidades de melhoria de performance, a saber:
|Oportunidades de melhoria de performance                            |
|:------------------------------------------------------------------:|
| Remover código JavaScript não utilizado                            |
| Remover módulos duplicados                                         |
| Evitar o envio de legado de Javascript para navegadores modernos   |

[**Página Criar Disciplina**](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/docs/Testes/testes%20de%20performance/adddisc_perf.pdf)

|Critério          |Nota        |
|:------------:    |:-----------|
|Performance       |99          |



Foram identificadas algumas oportunidades de melhoria de performance, a saber:
|Oportunidades de melhoria de performance                            | Estimativa de tempo economizado (em segundos)|
|:------------------------------------------------------------------:|:---------------------------------------------|
|Remover código JavaScript não utilizado                             |0.25                                          |
|Minificar JavaScript                                                |0.17                                          |    
                                                      

[**Página Listar Disciplinas**](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/docs/Testes/testes%20de%20performance/listdisc_perf.pdf)

|Critério          |Nota        |
|:------------:    |:-----------|
|Performance       |99          |


Foram identificadas algumas oportunidades de melhoria de performance, a saber:
|Oportunidades de melhoria de performance                            | Estimativa de tempo economizado (em segundos)|
|:------------------------------------------------------------------:|:---------------------------------------------|
|Remover código JavaScript não utilizado                             |0.16                                          |
|Minificar JavaScript                                                |0.16                                          |
                   
                                                      
     

[**Página Criar Atividade**](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/docs/Testes/testes%20de%20performance/addatv_perf.pdf)

|Critério          |Nota        |
|:------------:    |:-----------|
|Performance       |99          |

Foram identificadas algumas oportunidades de melhoria de performance, a saber:
|Oportunidades de melhoria de performance                            |
|:------------------------------------------------------------------:|
| Remover código JavaScript não utilizado                            |
| Remover módulos duplicados                                         |
| Evitar o envio de legado de Javascript para navegadores modernos   |
                                                
[**Página Listar Atividades**](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/blob/main/docs/Testes/testes%20de%20performance/listatv_perf.pdf)

|Critério          |Nota        |
|:------------:    |:-----------|
|Performance       |99          |


Foram identificadas algumas oportunidades de melhoria de performance, a saber:
|Oportunidades de melhoria de performance                            | Estimativa de tempo economizado (em segundos)|
|:------------------------------------------------------------------:|:---------------------------------------------|
|Remover código JavaScript não utilizado                             |0.2                                           |
|Minificar JavaScript                                                |0.16                                          |     
                                                      
     

# Segurança
Os testes de segurança dessa aplicação tem como base os documentos da [OWASP-10](https://owasp.org/www-project-top-ten/). Dos 10 riscos abordados na documentação, 4 são abordados e verificados (Broken Authentication, Sensitive data exposure
, Broken Access Control e Using componentes with known vulnerabilities).

## [Broken Authentication](https://owasp.org/www-project-top-ten/2017/A2_2017-Broken_Authentication)
As vulnerabilidades da tabela a seguir estão relacionadas a autenticação da aplicação.

|                            Vulnerabilidades                            | Encontrada na aplicação |                                                                                                           Detalhes                                                                                                           |                                                                                                          Solução                                                                                                         |
|:----------------------------------------------------------------------:|:-----------------------:|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
|                           Credential stuffing                          |           Sim           |                                                                                   Tipo de ataque de força bruta, ler ataque de força bruta.                                                                                  |                                                                                                Ler ataque de força bruta.                                                                                                |
|                          Ataque de força bruta                         |           Sim           |                                                  No estado atual da aplicação, o invasor pode realizar esse tipo de ataque sem que nenhum mecanismo o detenha ou atrapalhe.                                                  |                                                     Autenticação em múltiplos fatores, limitar o número de tentativas erradas, colocar delay entre tentativas erradas                                                    |
|                            Cadastros fracos                            |           Sim           |                                                No estado atual da aplicação, o usuário poderá realizar um cadastro com um login e/ou password fraco, catalogado ou conhecido.                                                | Implementar uma checagem de senhas fracas tendo no mínimo como base a [lista das 10000 piores senhas de acordo com a SecList](https://github.com/danielmiessler/SecLists/blob/master/Passwords/darkweb2017-top10000.txt) |
| Uso de dados puros, com criptografia fraca ou senhas com hashes fracos |           Sim           |                                                           No estado atual da aplicação, as senhas são transmitidas e armazenadas sem nenhuma criptografia ou hash.                                                           |                                                                      Utilizar algum tipo de criptografia ou hash para as senhas e os dados sensíveis                                                                     |
|             Falta ou falha na autenticação de dois fatores             |           Sim           |                                                                          No estado atual da aplicação, não há uma autenticação em múltiplos fatores.                                                                         |                                                                                     Implementar uma autenticação em múltiplos fatores                                                                                    |
|                    Exposição de ID da sessão em URL                    |           Não           | No estado atual da aplicação, as informações do usuário são utilizadas no login e armazenadas sem nenhum tipo de criptografia no [localStorage](https://developer.mozilla.org/pt-BR/docs/Web/API/Window/Window.localStorage) |                                                                               Utilizar sessões ao invés da informação do usuário para login                                                                              |
|           Não gerar uma nova sessão em um login bem sucedido           |           Sim           |                                                                              No estado atual da aplicação, as informações do usuário são fixas.                                                                              |                                                       Utilizar sessões ao invés da informação do usuário para login e gerar novos IDs para cada login bem sucedido                                                       |
|                         Não invalidar a sessão                         |           Sim           |                                                                                   No estado atual da aplicação, o login nunca é invalidado.                                                                                  |                                                                             Invalidar a sessão após o logout, timeout e tempo de inatividade.                                                                            |

## [Sensitive Data Exposure](https://owasp.org/www-project-top-ten/2017/A3_2017-Sensitive_Data_Exposure)
As vulnerabilidades da tabela a seguir estão relacionadas a exposição de dados sensíveis na aplicação.

|                                           Vulnerabilidade                                          | Encontrada na Aplicação |                                            Detalhes                                           |                                       Solução                                       |
|:--------------------------------------------------------------------------------------------------:|:-----------------------:|:---------------------------------------------------------------------------------------------:|:-----------------------------------------------------------------------------------:|
|                              Dados são transmitidos como texto simples                             |           Sim           | No estado atual da aplicação, todos os dados são guardados e transmitidos como texto simples. |    Classificar e criptografar dados sensíveis, armazenar senhas com funções hash.   |
|                 Utilização de algum tipo de criptografia fraca ou antiga utilizada                 |           Sim           |                 No estado atual da aplicação, não há criptografias utilizadas.                | Tenha certeza que algoritmos padrões fortes, protocolos e chaves estão atualizados. |
| Utilização de chaves padrões, fracas ou reutilizadas e falta de gerenciamento ou rotação de chaves |           Sim           |                      No estado atual da aplicação, não há criptografias.                      |                      Utilizar gerenciamento de chaves adequado.                     |

## [Broken Access Control](https://owasp.org/www-project-top-ten/2017/A5_2017-Broken_Access_Control)
As vulnerabilidades da tabela a seguir estão relacionadas ao controle de acesso da aplicação.

|                  Vulnerabilidade                 | Encontrada na Aplicação |                                                Detalhes                                               |                      Solução                     |
|:------------------------------------------------:|:-----------------------:|:-----------------------------------------------------------------------------------------------------:|:------------------------------------------------:|
| Ultrapassar controle de acesso modificando a URL |           Sim           |         No estado atual da aplicação, podemos alterar a URL e entrar em uma página sem login.         |  Utilizar controle de acesso em rotas privadas.  |
|      Permissão de mudança da chave primária      |           Sim           | No estado atual da aplicação, podemos alterar o usuário pelo localStorage e logar em uma outra conta. |               Utilizar ID de sessão              |
|              Elevação de privilégio              |           Não           |                    No estado atual da aplicação, há somente um nível de privilégio.                   |                  Sem problemas.                  |
|              Manipulação de metadata             |           Sim           |    No estado atual da aplicação, a metadata é guardada no localStorage no formato de texto simples.   |    Utilizar outra forma de metadata como JWT.    |
|            Configuração errada do CORS           |           Sim           |                     No estado atual da aplicação, o CORS está totalmente liberado.                    |       Configurar o CORS de maneira correta.      |
|      Navegar em rotas de privilégio elevado      |           Não           |                    No estado atual da aplicação, há somente um nível de privilégio.                   |                  Sem problemas.                  |
|       Acesso da API sem acesso de controle       |           Sim           |                  No estado atual da aplicação, não há controle de acesso no backend.                  | Controle de acesso precisa ser feito no backend. |

## [Using Components with Known Vulnerabilities](https://owasp.org/www-project-top-ten/2017/A9_2017-Using_Components_with_Known_Vulnerabilities)
As vulnerabilidades das tabelas a seguir estão relacionadas a utilização de terceiros com vulnerabilidades conhecidas.

|                                          Vulnerabilidade                                          | Encontrada na Aplicação |                                                          Detalhes                                                         |                        Solução                        |
|:-------------------------------------------------------------------------------------------------:|:-----------------------:|:-------------------------------------------------------------------------------------------------------------------------:|:-----------------------------------------------------:|
|                            Desconhecimento das dependências do projeto                            |           Não           |                        O package-lock e yarn-lock do projeto disponibiliza todas essas informações                        |                       Resolvido.                      |
|                  Dependências desatualizadas, não suportadas e/ou descontinuadas                  |           Sim           |                                          Informações detalhadas na tabela abaixo.                                         | Atualizar ou não utilizar dependências problemáticas. |
|                        Não escaneamento e monitoramento de vulnerabilidades                       |           Não           |                                       A equipe de testes está fazendo esse trabalho.                                      |                       Resolvido.                      |
|             Não manutenção e atualização em intervalos para resolver/verificar riscos             |           Não           |                                A aplicação ainda está em faze de desenvolvimento e testes.                                |                       Resolvido.                      |
| Desenvolvedores não verificam a compatibilidade de todos os componentes e bibliotecas modificadas |           Sim           | A equipe de desenvolvedores é pequena, isso impossibilita a checagem e monitoramento de todas as dependências do projeto. |               Aumentar a equipe de PSW.               |

### Relatório de dependências
Foram verificadas e escanedas um total de 2527 dependências no frontend e 261 dependências no backend, como a lista é muito longa, ela se encontra separada em dois arquivos. Eles podem ser acessados com esse [link](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/tree/main/docs/Testes/dependencias).

| Dependência | Ameaça |                     Local                    |                   Detalhes                   |       Solução      | Fonte                                         |
|:-----------:|--------|:--------------------------------------------:|:--------------------------------------------:|:------------------:|-----------------------------------------------|
|     ini     | Baixa  |       Frontend, dependência do cypress       | Invasor pode poluir o protótipo da aplicação |   Atualizar o ini  | [1589](https://www.npmjs.com/advisories/1589) |
|     ini     | Baixa  |    Frontend, dependência do react-scripts    | Invasor pode poluir o protótipo da aplicação |   Atualizar o ini  | [1589](https://www.npmjs.com/advisories/1589) |
|    lodash   | Baixa  | Frontend, dependência do check-code-coverage | Invasor pode poluir o protótipo da aplicação | Atualizar o lodash | [1523](https://www.npmjs.com/advisories/1523) |

## Issues de Segurança

1. [Issue - 143](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/issues/143)
2. [Issue - 144](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/issues/144)
3. [Issue - 145](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/issues/145)
4. [Issue - 146](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/issues/146)
5. [Issue - 147](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/issues/147)
6. [Issue - 148](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/issues/148)
7. [Issue - 149](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/issues/149)
8. [Issue - 150](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/issues/150)
9. [Issue - 151](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/issues/151)
10. [Issue - 152](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/issues/152)
11. [Issue - 153](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/issues/153)
12. [Issue - 154](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/issues/154)
13. [Issue - 155](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/issues/155)

## Dados armazenados e passados
Print dos dados dos usuários armazenados no banco de dados e armazenados no localStorage.

![dados](https://i.imgur.com/PNidNKW.png)

# Usabilidade

Os testes de usabilidade dessa aplicação tem como base [as 10 heurísticas de Nielsen](https://www.nngroup.com/articles/ten-usability-heuristics/).

## Issues de Usabilidade
Issues baseadas nas 10 heurísticas:

1. [Issue - 133](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/issues/133)
2. [Issue - 134](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/issues/134)
3. [Issue - 135](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/issues/135)
4. [Issue - 136](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/issues/136)
5. [Issue - 137](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/issues/137)
6. [Issue - 138](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/issues/138)
7. [Issue - 139](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/issues/139)
8. [Issue - 140](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/issues/140)
9. [Issue - 141](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/issues/141)
10. [Issue - 142](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-6/issues/142)