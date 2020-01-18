# Bem vindo ao wiki do Anhanguera eventos!(em desenvolvimento)
=========================================================


* 1. [Introdução](#1-introdução)
    * 1.1 [Finalidade](#11-finalidade)
    * 1.2 [Escopo](#12-escopo)
    * 1.3 [Visão Geral](#13-visão-geral)
* 2. [Visão Lógica](#2-visão-lógica)
    * 2.1 [Visão Geral](#21-visão-geral)
* 3. [Visão de Processos](#3-visão-de-implantação)

* 8. [Qualidade](#11-qualidade)


------------------------------------

## 1. Introdução


### 1.1 Finalidade

Este documento apresenta uma visão geral abrangente do projeto, projeto esse pertencente as disciplinas de Engenharia de Software e Programação III do IV período do curso de Ciência da Computação, da Universidade Estadual do Piauí. Sua intenção é transmitir as decisões significativas que foram tomadas e efetuadas ao decorrer do tempo de trabalho.


### 1.2 Escopo

Este documento se aplica ao sistema de gerenciamento de eventos [Anhanguera Eventos](http://anhangueraeventos.herokuapp.com/login)


### 1.3 Visão Geral

Foi utilizado uma das metodologias ágeis no processo de desenvolvimento de software, mas precisamente o Scrum. No Scrum, os projetos são divididos em ciclos, chamados de Sprints, nossas sprints ficaram determinadas no tempo de um semana cada, a cada semana(sprint) apresentávamos um pedaço do sistema a ser desenvolvido, no total foram treze sprints.
A arquitetura escolhida que melhor solucionou nossos problemas e necessidades, foi a MVC(ModelView Controller), que separa a aplicação em 3 camadas. A camada de interação do usuário(view), a camada de manipulação dos dados(model) e a camada de controle(controller). 




## 2. Visão Lógica

### 2.1 Visão Geral

A visão geral do Anhanguera Eventos é composta por 3 pacotes:
- View: Este não esta preocupado em como a informação foi obtida ou onde ela foi obtida, apenas exibe a informação ao usuário.
- Controller: Este determina o fluxo de apresentação servindo como uma camada intermediária, ou seja, o intercessor entre o View e o Model.
- Model: Este é responsável por tudo oque a aplicação ira fazer. Modelando os dados e o comportamento do sistema, bem como preocupa com o armazenamento, manipulação e geração de dados, sendo um encapsulador de dados e de comportamento independente da apresentação (view).

Camadas: 

[View](https://github.com/FranciscoRibeiroSilva/anhanguera-eventos/tree/master/views)

[Controller](https://github.com/FranciscoRibeiroSilva/anhanguera-eventos/tree/master/src/controllers)

[Model](https://github.com/FranciscoRibeiroSilva/anhanguera-eventos/tree/master/src/models)


# (daqui para baixo está a fazer...)
## 3. Visão de implantação

O sistema é construído na linguagem java ,com o foco voltado para dispositivos android.
A linguagem java utiliza de máquinas virtuais para executar o sistema nas mais diversas plataformas (mobile, tablets, entre outros).
As máquinas virtuais interpretam o código e executam as instruções nele contidas diretamente nos sistemas, como no diagrama abaixo:

![](https://raw.githubusercontent.com/gabrielaimeeg/DroidMetronome/204fde3fa07d78a0988f570cb436db2603119bca/Projeto/anexos/DroidMetronome_Diagrama%20de%20Implanta%C3%A7%C3%A3o.jpg)

## 8. Visão de Implementação

### 8.1 Visão Geral

Seguindo o padrão arquitetural MVC ,o sistema pode ser dividido em 3 camadas : Model, view, controller.
Nessas camadas são separados as classes do código com base em sua influência no sistema.
As classes da camada view são responsáveis apenas pelo front-end do sistema.
As classes da camada model são as classes atômicas e as classes compostas essenciais para construção do sistema.
As classes da camada controller são responsáveis pela construção do back-end do sistema.

### 8.2 Camadas

### 8.2.1 View

A camada view é responsável pela interação do usuário com o sistema ,nessa camada são realizados etapas como construção de interface de usuário e interação para as configuração das funcionalidades.
A classe que compõe essa camada é a MainActivity.

### 8.2.2 Model

A camada model é responsável pelo armazenamento das classes mais atômicas do projeto ,nessa camada são realizados ações como a execução básica dos sons e a execução complexa dos sons.
As classes que compõem essa camada são, AudioPlayer e Compasso.

### 8.2.3 Controller

A camada controller é responsável pela execução de algoritmos complexos como interpretação dos dados da interface para o sistema e o controle do ciclo de vida da aplicação.
As classes que compõem essa camada são, FrontConversor e Executer.

### 8.2.4 Diagrama de componentes

![](https://raw.githubusercontent.com/gabrielaimeeg/DroidMetronome/master/Projeto/anexos/DroidMetronome_Diagrama%20De%20Componentes.jpg)

## 9. Tamanho e Desempenho

O sistema DroidMetronome possui tamanho em disco de 216 Kb e é desenvolvido para a plataforma móvel android, entretanto o sistema deve ser construído visando o desempenho do aparelho em que será instalado.
A criação de um sistema com muitas classes e arquivos avulsos devem ser ponderados de forma a não afetar (ou afetar o mínimo possível) o desempenho do sistema e do firmware durante a execução.

## 10. Qualidade

Sabendo que qualidade e seus atributos é a base para as estratégias e decisões de design da arquitetura. O padrão de arquitetura MVC foi a solução mais satisfatória para atender a qualidade esperada do sistema. Sistema este que devera ser desenvolvido na linguagem android, visando uma interface que seja interativa e fácil de se usar.