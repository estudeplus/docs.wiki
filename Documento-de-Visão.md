# Histórico de Versão

|    Data    |  Versão |        Descrição       |        Autores          |
|:----------:|:-------:|:----------------------:|:-----------------------:|
|  14/04/2019  | 1.0 | Abertura do documento | Diego Resende|
# Sumário

[1. Introdução](https://github.com/desenho-2019-1/estudeplus/wiki/_new#1-introdu%C3%A7%C3%A3o)<br />
[2. Posicionamento](https://github.com/desenho-2019-1/estudeplus/wiki/_new#2-posicionamento)<br />
[3. Descrição dos Envolvidos e dos Usuários](https://github.com/desenho-2019-1/estudeplus/wiki/_new#3-descri%C3%A7%C3%A3o-dos-envolvidos-e-dos-usu%C3%A1rios)<br />
[4. Visão Geral do Produto](https://github.com/desenho-2019-1/estudeplus/wiki/_new#4-vis%C3%A3o-geral-do-produto)<br />
[5. Recursos do Produto](https://github.com/desenho-2019-1/estudeplus/wiki/_new#5-recursos-do-produto)<br /><br />


## 1. Introdução

### 1.1 Finalidade

<p align="justify">Este documento tem como finalidade explanar uma ampla e estruturada visão das principais características e objetivos do projeto Estude+.</p>

### 1.2 Escopo

<p align="justify">O projeto busca melhorar a eficiência do atual processo de comunicação entre Monitores e alunos dentro do contexto da Universidade de Brasília, por meio de um software que viabiliza um maior e melhor controle e organização entre essa comunicação.</p>
<p align="justify">O software terá como objetivo cadastrar e organizar os monitores existentes de cada disciplina da Universidade de Brasília assim como os alunos interessados em saber informações sobre monitorias assim como manter contato com os monitores.</p>
<p align="justify">O sistema utilizará informações disponibilizadas pela equipe responsável em fazer a seleção e divulgação dos nomes dos monitores da UnB.</p>

### 1.3 Referências
[Template do Documento de Visão](http://www.funpar.ufpr.br:8080/rup/webtmpl/templates/req/rup_vision.htm)

### 1.4 Visão Geral

O presente documento terá uma explicação objetiva e clara sobre as principais características do projeto, assim como sua viabilidade e motivações. Trará aspectos relacionados a funcionalidades do software e também dos perfis dos usuários e do contexto em que o software vai estar inserido.

O documento irá inicialmente contextualizar o problema, seguido dos envolvidos do problema e finalizando com as principais funcionalidades.

## 2. Posicionamento
### 2.1 Oportunidade de Negócios

A Universidade de Brasília possui inúmeras disciplinas e cada disciplina pode possuir vários monitores. Todo o processo de divulgação dos monitores das disciplinas é feito de forma manual e demorada, onde acaba atrapalhando em muitos casos a comunicação desses monitores com os alunos das disciplinas.

Para resolver esse problema, vai ser desenvolvido um software que tem o objetivo de fazer o cadastro de alunos da UnB, onde o software irá conseguir identificar os monitores e lhe dar permissões a mais no sistema para a criação de eventos chamados de monitoria, onde alunos comuns poderão visualizar as informações desses eventos e participar, agilizando assim todo o processo de comunicação. 

### 2.2 Instrução do Problema
<table>
  <tr><th> O problema de         </th><td>ineficiência na divulgação dos monitores e comunicação entre os alunos 
                                          das disciplinas</td></tr>
  <tr><th> afeta                 </th><td>alunos comuns e monitores da Unb</td></tr>
  <tr><th> cujo impacto é        </th><td>comprometimento na qualidade das monitorias</td></tr>
  <tr><th> uma boa solução seria </th><td>Uma aplicação para gerenciamento de monitorias da UnB</td></tr>
</table>

### 2.3 Sentença de Posição do Produto
<table>
  <tr><th> para                  </th><td>Alunos comuns e monitores da Universidade de Brasília.</td></tr>
  <tr><th> que                   </th><td>buscam uma otimização na criação e gerenciamento das monitorias</td></tr>
  <tr><th> o [projeto]           </th><td>é uma aplicação web e mobile.</td></tr>
  <tr><th> que                   </th><td>facilita a comunicação entre monitor e aluno comum</td></tr>
  <tr><th> diferente do          </th><td>processo manual e boca a boca feito entre os alunos</td></tr>
  <tr><th> nosso produto         </th><td>vai disponibilizar e gerenciar as informações sobre monitorias e 
                                          estreitar a comunicação entre monitor e aluno comum</td></tr>
</table>

## 3. Descrição dos Envolvidos e dos Usuários
### 3.1 Resumo dos Envolvidos

|    Nome    |  Descrição |    Responsabilidade    |
|:----------:|:----------:|:----------------------:|
|Equipe de desenvolvimento|Estudantes da Universidade de Brasília da disciplina Desenho e Arquitetura de Software|Desenvolver e implementar o software|
|Equipe de avaliação e suporte|Professora responsável pela disciplina e seus monitores|Gerir a equipe de desenvolvimento apontando|
|Cliente|Alunos da Universidade de Brasília|Disponibilização de problemas a serem resolvidas com a aplicação|

### 3.2 Resumo dos Usuários
|          Nome          |       Descrição       |    Responsabilidade    |
|:----------------------:|:---------------------:|:----------------------:|
| Monitor | Aluno selecionado para ser monitor | Criar comunicação entre os alunos da disciplina e divulgação das informações sobre as monitorias |
| Aluno | Aluno da UnB | Buscar informações sobre as monitorias de cada disciplina |

### 3.3 Ambiente do Usuário

O usuário poderá utilizar a aplicação web através de um computador ou na versão mobile com um celular, onde ambos precisam estar conectados com a internet. 

### 3.4 Perfis dos Envolvidos

#### 3.4.1 Equipe de Desenvolvimento
<table>
  <tr><th> Representantes        </th><td>Bruno Rodrigues<br />
                                          Diego Resende<br /> 
                                          Érico Bandeira<br /> 
                                          Emanoel Belchior<br />
                                          João Victor Lustosa<br />
                                          João Vitor de Moura<br />
                                          Matheus Batista<br />
                                          Max Henrique Barbosa<br />
                                          Victor Gomide
                                       </td></tr>
  <tr><th> Descrição             </th><td>Desenvolvedores</td></tr>
  <tr><th> Tipo                  </th><td>Estudantes da Universidade de Brasília da disciplina de Arquitetura e 
                                          Desenho de software</td></tr>
  <tr><th> Responsabilidades     </th><td>Desenvolver, testar e implementar o projeto</td></tr>
  <tr><th> Critérios de Sucesso  </th><td>Entrega de um software de qualidade dentro do prazo, que atenda as 
                                          necessidades do cliente</td></tr>
  <tr><th> Envolvimento          </th><td>Alto</td></tr>
</table>

#### 3.4.2 Equipe de Avaliação e Suporte
<table>
  <tr><th> Representantes        </th><td>Milene Serrano<br />
                                          Monitores da disciplina
                                          </td></tr>
  <tr><th> Descrição             </th><td>Equipe de avaliação e direcionamento das equipes de gestão e de 
                                          desenvolvimento do projeto</td></tr>
  <tr><th> Tipo                  </th><td>Professora e monitores da disciplina de Arquitetura e Desenho de 
                                          software</td></tr>
  <tr><th> Responsabilidades     </th><td>Orientar e avaliar todo o andamento do projeto</td></tr>
  <tr><th> Critérios de Sucesso  </th><td>Entrega de um produto de qualidade ao cliente</td></tr>
  <tr><th> Envolvimento          </th><td>Alto</td></tr>
  <tr><th> Comentários/Problemas </th><td>Possível falha de comunicação entre o time e a equipe de 
                                          avaliadores</td></tr>
</table>

#### 3.4.3 Cliente
<table>
  <tr><th> Representantes        </th><td>Alunos da Universidade de Brasília</td></tr>
  <tr><th> Descrição             </th><td>Alunos comuns e monitores da Universidade de Brasília</td></tr>
  <tr><th> Tipo                  </th><td>Alunos matriculados na Universidade de Brasília, podendo ser monitores 
                                          e alunos comuns</td></tr>
  <tr><th> Responsabilidades     </th><td>Uso do software para criação e busca de informações de eventos 
                                          monitorias</td></tr>
  <tr><th> Critérios de Sucesso  </th><td>Criação e retorno de resultados de informações sobre eventos 
                                          monitorias</td></tr>
  <tr><th> Envolvimento          </th><td>Alto</td></tr>
</table>

### 3.5 Perfis dos Usuários
#### 3.5.1 Monitor
<table>
  <tr><th> Representantes        </th><td>Alunos da UnB</td></tr>
  <tr><th> Descrição             </th><td>Gerenciamento e divulgação das informações das monitorias</td></tr>
  <tr><th> Tipo                  </th><td>Aluno que já cursou a disciplina</td></tr>
  <tr><th> Responsabilidades     </th><td>Manter contato com alunos da disciplina</td></tr>
  <tr><th> Critérios de Sucesso  </th><td>Comunicação efetiva com os alunos</td></tr>
  <tr><th> Envolvimento          </th><td>Alto</td></tr>
</table>

#### 3.5.2 Aluno
<table>
  <tr><th> Representantes        </th><td>Alunos da UnB</td></tr>
  <tr><th> Descrição             </th><td>Usar ferramenta de monitorias</td></tr>
  <tr><th> Tipo                  </th><td>Alunos matriculados nas disciplinas</td></tr>
  <tr><th> Responsabilidades     </th><td>Buscar e receber informações sobre as monitorias</td></tr>
  <tr><th> Critérios de Sucesso  </th><td>Conseguir se comunicar com o monitor e receber todas as informações 
                                          das monitorias</td></tr>
  <tr><th> Envolvimento          </th><td>Alto</td></tr>
</table>

### 3.6 Principais Necessidades dos Usuários ou dos Envolvidos
|      Necessidade      |   Prioridade    |  Preocupações  |  Solução Atual  |  Solução Proposta  |
|:---------------------:|:---------------:|:--------------:|:---------------:|:------------------:|
|Facilitar a comunicação de monitores e alunos e ajudar a divulgação das monitorias|Eficiência, produtividade, comunicação facilitada e monitorias divulgadas|Realizar o estreitamento da comunicação entre monitor e aluno|As monitorias são divulgadas em sala de aula, sem um gerenciador de monitorias|Software para gerenciar as monitorias e seus respectivos monitores e alunos das disciplinas|

## 4. Visão Geral do Produto
### 4.1 Perspectiva do Produto
O produto oferece uma nova forma de um aluno buscar informações sobre determinadas monitorias, assim como informações sobre monitores e qualquer coisa que possa ser compartilhada dentro da disciplina. 

### 4.2 Resumo dos Recursos
|      Benefício para o Cliente      |   Recurso de Suporte    |
|:----------------------------------:|:-----------------------:|
|facilitação na busca por informações das monitorias de cada disciplinas, assim como de seus monitores.|O software realiza o cadastro de alunos da UnB, identificando os monitores. Poderá ser criado eventos de monitorias onde os alunos poderão seguir e acompanhar as atualizações informadas pelos monitores.|

### 4.3 Licenciamento e Instalação
O software é distribuído sob a licença MIT, que concede permissão gratuita para qualquer pessoa que obtenha o software, sendo possível modificar, copiar, publicar. Para mais informações acesse: [licença MIT](https://mit-license.org/). 

## 5. Recursos do Produto
### 5.1 Manter monitor e aluno da disciplina
O sistema irá realizar o cadastro dos alunos da UnB.

### 5.2 Criar evento monitoria
O monitor poderá criar eventos monitorias dentro do sistema.

### 5.3 Editar monitoria
O monitor poderá editar informações de monitoria que faz parte.

### 5.4 Excluir monitoria
O monitor poderá excluir monitorias que faz parte.

### 5.5 Visualizar turmas
O usuário poderá visualizar as turmas existentes.

### 5.5 visualizar monitorias
O usuário poderá visualizar as monitorias já criadas.

### 5.6 Criar disciplinas e turmas
O sistema irá criar as disciplinas e suas respectivas turmas.

### 5.7 Acompanhar monitoria
O aluno pode acompanhar as monitorias já criadas pelo monitor.

### 5.8 Enviar notificações
O sistema irá enviar notificações aos usuários cadastrados.