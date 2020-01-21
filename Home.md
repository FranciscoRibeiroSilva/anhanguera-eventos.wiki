# Bem vindo ao wiki do Anhanguera eventos!
=========================================================


* 1. [Introdução](#1-introdução)
    * 1.1 [Finalidade](#11-finalidade)
    * 1.2 [Escopo](#12-escopo)
    * 1.3 [Visão Geral](#13-visão-geral)
* 2. [Visão Lógica](#2-visão-lógica)
   
* 3. [Visão de Implantação](#3-visão-de-implantação)
    * 3.1 [Bibliotecas usadas](#31-bibliotecas-usadas)
 
* 4. [Visão de Implementação](#4-visão-de-implementação)

* 5. [Casos de teste](#5-casos-de-teste)

* 6. [Scrum](#6-scrum)
   * 6.1 [Product Backlog](#61-product-backlog)
   * 6.2 [Sprint Backlog](#62-sprint-backlog)


* 7. [Tamanho e desempenho](#7-tamanho-e-desempenho)

* 8. [Qualidade](#8-qualidade)

* 9. [Pendências](#9-pendências)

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

### O Anhanguera Eventos é composta por 3 pacotes:
- View: Este não esta preocupado em como a informação foi obtida ou onde ela foi obtida, apenas exibe a informação ao usuário.
- Controller: Este determina o fluxo de apresentação servindo como uma camada intermediária, ou seja, o intercessor entre o View e o Model.
- Model: Este é responsável por tudo oque a aplicação ira fazer. Modelando os dados e o comportamento do sistema, bem como preocupa com o armazenamento, manipulação e geração de dados, sendo um encapsulador de dados e de comportamento independente da apresentação (view).

Camadas: 

[View](https://github.com/FranciscoRibeiroSilva/anhanguera-eventos/tree/master/views)

[Controller](https://github.com/FranciscoRibeiroSilva/anhanguera-eventos/tree/master/src/controllers)

[Model](https://github.com/FranciscoRibeiroSilva/anhanguera-eventos/tree/master/src/models)



## 3. Visão de implantação

O sistema foi construído na linguagem JavaScript, com a linguagem de marcação de texto HTML, junto ao Handlebars, que processa os templates das páginas dinamicamente.
O banco de dados escolhido foi o PostgreSQL, NodeJS para inicialização de servidor localmente(localhost:8081), e o Heroku para fazer a hospedagem online do nosso sistema.

### 3.1 Bibliotecas usadas;

* Bcryptjs; versão: 2.4.3

* Body-parser; versão: 1.19.0

* Connect-flash; versão:0.1.1
 
* cookie-parser; versão:1.4.4
    
* debug; versão:2.6.9
    
* express; versão:4.16.1
    
* express-handlebars; versão:3.1.0
    
* express-session; versão:1.17.0
    
* http-errors; versão:1.6.3
    
* morgan; versão:1.9.1
    
* mysql2; versão:2.0.2
    
* passport; versão:0.4.1
    
* passport-local; versão:1.0.0
    
* pg; versão:7.15.0
    
* pg-hstore; versão:2.3.3
    
* pug; versão:2.0.0-beta11
    
* sequelize; versão:5.21.3

## 4. Visão de Implementação

Seguindo o padrão arquitetural MVC ,o sistema pode ser dividido em 3 camadas : Model, view, controller.
Nessas camadas são separados as classes do código com base em sua influência no sistema.
As classes da camada view são responsáveis apenas pelo front-end do sistema.
As classes da camada model são as classes atômicas e as classes compostas essenciais para construção do sistema.
As classes da camada controller são responsáveis pela construção do back-end do sistema.

## 5. Casos de teste
* [documento com os casos](https://github.com/FranciscoRibeiroSilva/anhanguera-eventos/blob/master/docs/Casos%20de%20teste/Casos%20de%20teste.pdf)

## 6. Scrum
### 6.1 Product Backlog
[Todos os 3 product backlog](https://github.com/FranciscoRibeiroSilva/anhanguera-eventos/wiki/Product-Backlog)
### 6.2 Sprint Backlog
[Todas as 13 sprints backlog](https://github.com/FranciscoRibeiroSilva/anhanguera-eventos/wiki/Sprints)

## 7. Tamanho e Desempenho

O sistema Anhanguera Eventos possui tamanho em disco de 10.231.808 bytes, sem o "node_modules" e é desenvolvido para criar, gerenciar e participar de eventos. 

A criação de um sistema com muitas classes e arquivos avulsos devem ser ponderados de forma a não afetar (ou afetar o mínimo possível) o desempenho do sistema em execução.

## 8. Qualidade

Sabendo que qualidade e seus atributos é a base para as estratégias e decisões de design. O padrão de arquitetura MVC foi a solução mais satisfatória para atender a qualidade esperada do sistema. Sistema este que foi desenvolvido para browsers, visando uma interface que seja interativa e fácil de se usar.


## 9. Pendências

### Pendências do projeto
Itens Programados do qual não conseguimos realiza-los

* Emita um certificado para cada atividade
* Defina limite de atividades por participante
* Gerencie o choque de horário dos participantes
* Determine valores de acordo com a data
* Notifique os participantes por e-mail
* Visualize os pagamentos em tempo real
* Gere relatórios personalizados em Excel/PDF
* Código de autenticidade para evitar fraudes
* Os participantes podem baixá os certificados sozinhos após o evento
* Crie certificados para comissão, palestrantes e prêmios


