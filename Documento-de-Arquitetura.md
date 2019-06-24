## Histórico de Versão

|Versão|Descrição|Responsáveis|
|------|---------|-----------|
|0.1|Criação e formatação do documento|Victor Gomide|
|0.1|Metas e Restrições de Arquitetura|Diego Resende|
|0.2|Visão de Casos de Uso|Max Henrique e Érico Bandeira|
|0.1|Visão Lógica|Matheus Batista e Emanoel Belchior|
|0.1|Visão de Implantação|Matheus Batista|

## Sumário
1. [Introdução](https://github.com/estudeplus/docs/wiki/Documento-de-Arquitetura#introdu%C3%A7%C3%A3o)
    * [Finalidade](https://github.com/estudeplus/docs/wiki/Documento-de-Arquitetura#finalidade)
    * [Escopo](https://github.com/estudeplus/docs/wiki/Documento-de-Arquitetura#escopo)
    * [Definições, Acrônimos e Abreviações](https://github.com/estudeplus/docs/wiki/Documento-de-Arquitetura#defini%C3%A7%C3%B5es-acr%C3%B4nimos-e-abrevia%C3%A7%C3%B5es)
    * [Referências](https://github.com/estudeplus/docs/wiki/Documento-de-Arquitetura#refer%C3%AAncias)
    * [Visão Geral](https://github.com/estudeplus/docs/wiki/Documento-de-Arquitetura#vis%C3%A3o-geral)
2. [Representação da Arquitetura](https://github.com/estudeplus/docs/wiki/Documento-de-Arquitetura#representa%C3%A7%C3%A3o-da-arquitetura)
3. [Metas e Restrições da Arquitetura](https://github.com/estudeplus/docs/wiki/Documento-de-Arquitetura#metas-e-restri%C3%A7%C3%B5es-da-arquitetura)
    * [Metas](https://github.com/estudeplus/docs/wiki/Documento-de-Arquitetura#metas)
    * [Restrições](https://github.com/estudeplus/docs/wiki/Documento-de-Arquitetura#restri%C3%A7%C3%B5es)
4. [Visão de Casos de Uso](https://github.com/estudeplus/docs/wiki/Documento-de-Arquitetura#vis%C3%A3o-de-casos-de-uso)
    * [Casos de Uso Significativos para a Arquitetura](https://github.com/estudeplus/docs/wiki/Documento-de-Arquitetura#casos-de-uso-significativos-para-a-arquitetura)
5. [Visão Lógica](https://github.com/estudeplus/docs/wiki/Documento-de-Arquitetura#vis%C3%A3o-l%C3%B3gica)
6. [Visão de Implementação](https://github.com/estudeplus/docs/wiki/Documento-de-Arquitetura#vis%C3%A3o-de-implementa%C3%A7%C3%A3o)
7. [Visão de Dados](https://github.com/estudeplus/docs/wiki/Documento-de-Arquitetura#vis%C3%A3o-de-dados)

## Introdução
### Finalidade

### Escopo

### Definições, Acrônimos e Abreviações

### Referências

### Visão Geral

## Representação da Arquitetura

## Metas e Restrições da Arquitetura
### Metas
A meta arquitetural do projeto tem como o objetivo o desacoplamentos do sistema em principais microsserviços. Facilitando o desenvolvimento do sistema na construção de serviços de forma independente e que possam ser feitas ao mesmo tempo. Há a facilidade do uso de diferentes tecnologias que melhor se adeque em cada serviço.

### Restrições
O sistema será desenvolvido para ser suportado pelos principais navegadores, como Chrome, Opera e Firefox.
Para o desenvolvimento será utilizadas algumas tecnologias:
* Python: Plataforma de desenvolvimento base utilizada em alguns microsserviços.
* JavaScript: Plataforma de desenvolvimento base utilizada em alguns microsserviços.
* Django: framework para o desenvolvimento de aplicações webs.
* Django Rest: Biblioteca usada no Django para implementação de API’s Rest.
* ReactJS: Biblioteca usada com o JavaScript para a criação de interfaces de usuários.
* Materialize: Framework css baseado nas características do  Material Design. 

## Visão de Casos de Uso
Uma descrição da visão de casos de uso da arquitetura de software. A Visão de Caso de Uso é uma introdução importante para a seleção do conjunto de cenários e/ou casos de uso que são o foco de uma ou mais iteração. Ela descreve o conjunto de cenários e/ou os casos de uso que representam alguma funcionalidade central e significativa a aplicação descrita. Também descreve o conjunto de cenários e/ou casos de uso que possuem cobertura arquitetural substancial (que exercita vários elementos de arquitetura) ou que enfatizam ou ilustram um determinado ponto complicado da arquitetura.

Os casos de uso do Estude+ são:
* Pré Cadastrar
* Se Cadastrar
* Gerenciar Perfil
* Efetuar Login
* Ver Lista de Turmas das Disciplinas
* Se Inscrever em uma Turma
* Gerar Notificações sobre Monitorias
* Criar Evento Monitoria
* Editar Evento Monitoria
* Cancelar Evento Monitoria

Esses casos de uso são iniciados pelos agentes estudante e monitor. Além disso, ocorre a interação com agentes externos: Sistema.

### Casos de Uso Significativos para a Arquitetura
![](images/casos_uso_geral2.jpg)

#### Pré Cadastrar
Esse caso de uso serve para que o sistema avalie se a matrícula informada pelo usuário do sistema é de um estudante ou não.

#### Cadastrar Usuário
Esse caso de uso serve para que o usuário se cadastre como estudante da aplicação. Caso seja monitor, este em algum momento (ao sair da lista de monitores), receberá um email para alterar suas permissões na aplicação.

#### Gerenciar Perfil
Caso de uso onde o usuário da aplicação, independente de ser monitor ou estudante, pode alterar dados sobre o seu perfil, como avatar, nome, email e senha.

#### Efetuar Login
Através das credenciais utilizadas para se cadastrar o usuário, independente de ser monitor ou estudante, pode entrar na aplicação.

#### Ver Lista de Turmas das Disciplinas
Esse caso de uso serve para que o usuário, estudante, possa ver as turmas das disciplinas que estão disponíveis no sistema.

#### Se Inscrever em Turma
Caso de uso atribuída ao estudante, que poderá se inscrever na turma que gostaria de receber notificações sobre monitorias.

#### Gerar Notificações sobre Monitorias
O sistema vai gerar ao estudante notificações a respeito de criação, edição ou cancelamento de monitorias cujo as quais ele se inscreveu.

#### Criar Evento Monitoria
Caso de uso em que o usuário monitor poderá criar um evento para a realização de sua monitoria, especificando horário, data, local e assunto.

#### Editar Evento Monitoria
Caso de uso em que o usuário monitor que criou determinado evento de monitoria possa alterar informações sobre este evento.

#### Cancelar Evento Monitoria
Caso de uso em que o usuário monitor deseja cancelar alguma monitoria na qual ele a tenha criado.

## Visão Lógica
### Visão geral
![](images/pacotesv5-5.png)
- Camada de apresentação
  - A interface foi construida seguindo o padrão orientado a componentes utilizado na tecnologia React. Os componentes são:
    - Cadastro
    - Home
    - Navbar-Perfil
    - Navbar
    - Perfil
    - Pré-cadastro
- API Gateway
  - Gerencimento de autenticação
  - Proxy HTTP
  - Gerenciamento de Logs
![](images/class_api_gateway-v3-5.png)

- Camada Negocial
  - Gerencimento de perfil 
  - Gerencimento de email
  - Gerencimento de evento de monitoria
  - Gerencimento de notificações
  - Gerencimento de disciplinas
  - Validação de monitor
  - Transformação de dados
  
![Diagrama de classe da extração de dados](https://i.imgur.com/obin2au.png)
- Camada de dados do processo de monitoria
  - Um arquivo em formato CSV que consiste nos dados do processo de monitoria coletado durante a inscrição dos monitores 

## Visão de Implantação
![](images/deployment-v1-5.png)

## Visão de Implementação
O software está implantado e sendo executado através de containers que estão alocados em um só servidor. O computador do usuário é qualquer dispositivo capaz de executar um navegador da Web.

Diagrama de implementação
![](https://i.imgur.com/SUNIxup.png)

## Visão de Dados