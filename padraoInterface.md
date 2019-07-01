# Histórico de Versão

|    Data    |  Versão |        Descrição       |        Autores          |
|:----------:|:-------:|:----------------------:|:-----------------------:|
|  01/07/2019  | 1.0 | Iserção dos padrões no documento | Érico Maximiano Bandeira |
|  01/07/2019  | 1.0 | Iserção dos padrões no documento | Max Henrique Barbosa |
# Sumário

[1. Introdução](https://github.com/estudeplus/docs/wiki/padraoInterface#1-introdu%C3%A7%C3%A3o)<br />
- [1.1 Finalidade](https://github.com/estudeplus/docs/wiki/padraoInterface#11-finalidade)<br />
- [1.2 Referências](https://github.com/estudeplus/docs/wiki/padraoInterface#12-refer%C3%AAncias)

[2. Padrões](https://github.com/estudeplus/docs/wiki/padraoInterface#2-padr%C3%B5es)<br />
- [2.1 Function component](https://github.com/estudeplus/docs/wiki/padraoInterface#21-function-component)<br />
- [2.2 Render Prop](https://github.com/estudeplus/docs/wiki/padraoInterface#22-render-prop)<br />
- [2.3 Proxy Component](https://github.com/estudeplus/docs/wiki/padraoInterface#23-proxy-component)<br />
- [2.4 Style Component](https://github.com/estudeplus/docs/wiki/padraoInterface#24-style-component)<br />
- [2.5 Layout Component](https://github.com/estudeplus/docs/wiki/padraoInterface#25-layout-component)<br />
- [2.6 Event Switch](https://github.com/estudeplus/docs/wiki/padraoInterface#26-event-switch)<br />
- [2.7 Controlled input](https://github.com/estudeplus/docs/wiki/padraoInterface#26-controlled-input)<br />

## 1. Introdução

### 1.1 Finalidade

<p align="justify">Este documento tem como finalidade evidenciar e explicar os padrões de projeto utilizados na confecção da interface do projeto Estude+.</p>

### 1.2 Referências
[Padrões de Projeto React](https://reactpatterns.com/)

## 2. Padrões

### 2.1 Function component
<p align="justify">Componentes de função são pequenos módulos que são criados com a intenção de facilitar o reaproveitamento de recursos em outras telas feitas nos projetos em React. É utilizado em toda a interface, no momento em que cada página é composta por um conjunto de componentes organizados na tela.</p>

```js 
class Navbar extends Component {
    render() {
      return (
      <div class="navbar-fixed">
         <nav>
            <div class="nav-wrapper nav">
            <a href="/" class="brand-logo">
                <img width="255" height="60" src={require('../../img/logo01pequena.png')} alt="logo"></img>
            </a>
            <a href="#" data-target="mobile-demo" class="sidenav-trigger"><i class="material-icons">menu</i></a>
            <ul class="right hide-on-med-and-down">
                <li><a href="/precadastro">Pré-cadastro</a></li>
                <li><a href="/login">Login</a></li>
            </ul>
            </div>
        </nav>
      </div>
    )
  }
}

```

### 2.2 Render Prop
<p align="justify">É responsável por estabelecer uma condição apra que a página seja renderizada. É usado em alguns arquivos gerados pelo próprio React, tem como intenção compartilhar código entre componentes React passando uma prop cujo valor é uma função.</p>

```js 
<Route path="/perfil" exact strict render={
            ()=>{
            return (
            <div>
              <Navbarperfil/>
              <Perfil/>
            </div>
            )
            }
          }/>

```

### 2.3 Proxy Component
<p align="justify">Componentes que tem rotas de alteração definidas assim que ocorre uma interação, como um click em cima do mesmo por exemplo, afim de ser redirecionado a outra parte da aplicação. Geralmente está atrelado a botões, já que consiste em criar componentes que sejam capazes de redirecionar para outra área da aplicação. Por ser um componente pode ser reaproveitado.</p>

```js
<a href="#" data-target="mobile-demo" class="sidenav-trigger"><i class="material-icons">menu</i></a>
            <ul class="right hide-on-med-and-down">
                <li><a href="/precadastro">Pré-cadastro</a></li>
                <li><a href="/login">Login</a></li>
```

### 2.4 Style Component
<p align="justify">O conceito está atrelado a vincular um componente a um estilo próprio, onde seria definido suas características visuais</p>

```js
.box1{
    
    background: rgb(172, 166, 166);
    box-shadow: 0px 4px 4px rgba(0.50, 0.50, 0.50, 0.50);
}
```

### 2.5 Layout Component
<p align="justify">Da mesma forma que o Style Component, ele também padroniza componentes a ele vinculado, porém é visto a questão de layout atrelado a ele, como alinhamento, tamanho e posição</p>

```js
body {
  margin: 0;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", "Roboto", "Oxygen",
    "Ubuntu", "Cantarell", "Fira Sans", "Droid Sans", "Helvetica Neue",
    sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}
```

### 2.6 Event Switch
<p align="justify">É utilizado por componentes que manipulam um evento, como executar ações, fazer proxy ou funções. A ideia principal é que não haja a necessidade de ficar repetindo essas ações sempre que há a necessidade de apontar um evento.</p>

 ```js
     handlechangeMatricula = event => {
      this.setState({
        matricula: event.target.value
      })
    }
```

### 2.6 Controlled Input
<p align="justify">São especificações que limitam o tipo de entrada recebida por algum input dentro da aplicação. Ocorre dentro dos formulários da interface, já que evidencia ao usuário o tipo de entrada que é esperada pela aplicação</p>

```js
<div class="input-field col s12">
                <input id="icon_prefix" type="text" class="validate"
                onChange={this.handlechangeEmail}
                value={this.state.email}
                onKeyDown={this.handleKeyDown}
                required/>
                <label for="icon_prefix"></label>
                <label class="active" for="first_name2">e-mail</label>
              </div>
```