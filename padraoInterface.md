# Histórico de Versão

|    Data    |  Versão |        Descrição       |        Autores          |
|:----------:|:-------:|:----------------------:|:-----------------------:|
|  01/07/2019  | 1.0 | Iserção dos padrões no documento | Érico Maximiano Bandeira |
|  01/07/2019  | 1.0 | Iserção dos padrões no documento | Max Henrique Barbosa |
# Sumário

[1. Introdução](https://github.com/estudeplus/docs/wiki/padraoInterface#1-introdu%C3%A7%C3%A3o)<br />
- [1.1 Finalidade](https://github.com/estudeplus/docs/wiki/padraoInterface#11-finalidade)<br />
- [1.2 Referências](https://github.com/estudeplus/docs/wiki/padraoInterface#12-refer%C3%AAncias)

[2. Padrões]()<br />
- [2.1 Function component]()<br />
- [2.2 Render Prop]()<br />
- [2.3 Proxy Component]()<br />
- [2.4 Style Component]()<br />
- [2.5 Layout Component]()<br />
- [2.6 Event Switch]()<br />
- [2.7 Controlled input]()<br />

## 1. Introdução

### 1.1 Finalidade

<p align="justify">Este documento tem como finalidade evidenciar e explicar os padrões de projeto utilizados na confecção da interface do projeto Estude+.</p>

### 1.2 Referências
[Padrões de Projeto React](https://reactpatterns.com/)

## 2. Padrões

### 2.1 Function component
<p align="justify">É utilizado em toda a interface, no momento em que cada página é composta por um conjunto de componentes organizados na tela.</p>

### 2.2 Render Prop
<p align="justify">É usado em alguns arquivos gerados pelo próprio React, tem como intenção compartilhar código entre componentes React passando uma prop cujo valor é uma função.</p>

### 2.3 Proxy Component
<p align="justify">Geralmente está atrelado a botões, já que consiste em criar componentes que sejam capazes de redirecionar para outra área da aplicação. Por ser um componente pode ser reaproveitado.</p>

### 2.4 Style Component
<p align="justify">O conceito está atrelado a vincular um componente a um estilo próprio, onde seria definido suas características visuais</p>

### 2.5 Layout Component
<p align="justify">Da mesma forma que o Style Component, ele também padroniza componentes a ele vinculado, porém é visto a questão de layout atrelado a ele, como alinhamento, tamanho e posição</p>

### 2.6 Event Switch
<p align="justify">É utilizado por componentes que manipulam um evento, como executar ações, fazer proxy ou funções. A ideia principal é que não haja a necessidade de ficar repetindo essas ações sempre que há a necessidade de apontar um evento.</p>

### 2.6 Controlled Input
<p align="justify">Ocorre dentro dos formulários da interface, já que evidencia ao usuário o tipo de entrada que é esperada pela aplicação</p>