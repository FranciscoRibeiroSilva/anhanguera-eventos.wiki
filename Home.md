# Welcome to the EventManager wiki!
=========================================================


* 1. [Introdução](#1-introdução)
    * 1.1 [Finalidade](#11-finalidade)
    * 1.2 [Escopo](#12-escopo)
    * 1.3 [Definições, Acrônimos e Abreviações](#13-definições-acrônimos-e-abreviações)
    * 1.4 [Referências](#14-referências)
    * 1.5 [Visão Geral](#15-visão-geral)
* 2. [Representação da Arquitetura](#2-representação-da-arquitetura)
* 3. [Metas e Restrições de Arquitetura](#3-metas-e-restrições-de-arquitetura)
* 4. [Visão de Casos de Uso](#4-visão-de-casos-de-uso)
    * 4.1 [Realizações de Casos de Uso](#41-realizações-de-casos-de-uso)
* 5. [Visão Lógica](#5-visão-lógica)
    * 5.1 [Visão Geral](#51-visão-geral)
    * 5.2 [Pacotes de Design Significativos do Ponto de Vista da Arquitetura](#52-pacotes-de-design-significativos-do-ponto-de-vista-da-arquitetura)
* 6. [Visão de Processos](#6-visão-de-processos)
* 7. [Visão de Implantação](#7-visão-de-implantação)
* 8. [Visão de Implementação](#8-visão-de-implementação)
    * 8.1 [Visão Geral](#81-visão-geral)
    * 8.2 [Camadas](#82-camadas)
    * 8.2.1 [View](#821-view)
    * 8.2.2 [Model](#822-model) 
    * 8.2.3 [Controller](#823-controller)
* 9. [Tamanho e Desempenho](#10-tamanho-e-desempenho)
* 10. [Qualidade](#11-qualidade)

Documento de Arquitetura de Software
------------------------------------

## 1. Introdução

Uma vez terminada a elicitação de requisitos de um sistema, obtém-se a necessidade de se ter uma solução de como deve ser estruturado o software de modo que venha atender as restrições e funcionalidades que o software necessita. E esta solução se defini em partes neste documento de arquitetura de software.

### 1.1 Finalidade

Este documento apresenta uma visão geral abrangente da arquitetura do sistema e utiliza uma série de visões arquiteturais diferentes para ilustrar os diversos aspectos do sistema. Sua intenção é capturar e transmitir as decisões significativas do ponto de vista da arquitetura que foram tomadas em relação ao sistema.

### 1.2 Escopo

Este Documento de Arquitetura de Software se aplica ao aplicativo DroidMetronome.

### 1.3 Definições, Acrônimos e Abreviações

Elicitação: Técnica de obtenção de dados junto aos usuários detentores das informações.

### 1.4 Referências

Documento de Especificação de Objetivos e Requisitos (EOR) : https://github.com/gabrielaimeeg/DroidMetronome/wiki/Documento%20de%20Especifica%C3%A7%C3%A3o%20de%20Objetivos%20e%20Requisitos%20(EOR)

### 1.5 Visão Geral

Apos a definição da finalidade e escopo deste documento, abaixo vamos estar descrevendo a arquitetura escolhida que melhor soluciona os problemas e necessidade encontrados neste projeto. Assim vamos estar apresentando em 5 visões sendo elas casos de uso, lógica, processo, implantação e implementação.

## 2. Representação da Arquitetura

Este documento apresenta a arquitetura como uma série de visões: visão de casos de uso, visão lógica, visão de processos, visão de implantação e visão de implementação. Essas visões são apresentadas como modelos e utilizam a Linguagem Unificada de Modelagem (UML).

## 3. Metas e Restrições de Arquitetura

Existem algumas restrições de requisito e de sistema principais que têm uma relação significativa com a arquitetura. São elas:

| Referencia | Descrição |
|------------|-----------|
|RSEG1|Ao se conectar com as redes sociais e for ser feita alguma publicação, sempre pedir permissão.|
|RUS3|Os sons das batidas, vibrações e luzes LED podem ocorrer individuais ou simultaneamente.|
|RIHC1|Não é aceito nenhum nenhuma que contenha caracteres especiais, não possui suporte para entradas via teclado. As entradas que precisam ser fornecidas serão inseridas através de parâmetros pré-definidos.|
|RIEX1|O software do sistema deve ser integrado com as redes sociais e publicar (com a devida autorização do usuário) nelas a utilização do sistema pelo usuário.|
|RDES1|O sistema não pode travar/encerrar o processo com frequência.|
|RSEG1|Ao se conectar com as redes sociais e for ser feita alguma publicação, sempre pedir permissão.|
|RSEG2|Pedir permissão apenas para postar no mural de sua conta social.|
|RSEG3|Não invadir dados de aplicações que estão integradas ao metrônomo.|
|RSEG4|Não acessar as redes sociais sem a devida autorização.|
|RSEG5|Não compartilhar dados com as redes integradas.|

## 4. Visão de Casos de Uso
![Diagrama_de_Caso_de_Uso](https://raw.githubusercontent.com/gabrielaimeeg/DroidMetronome/master/Projeto/anexos/DroidMetronome_Diagrama%20de%20caso%20de%20uso.png)

| Cor | Descrição |
|-----|-----------|
|Amarela|função primária do sistema de inicialização
|Cinza|primeira iteração do SCRUM
|Azul|segunda iteração do SCRUM
|Vermelha|primeira iteração do PMBOK
|Verde|segunda iteração do PMBOK

### 4.1 Realizações de Casos de Uso

|Caso de uso | Descrição |
|------------|-----------|
|CSU1|Neste caso de uso, o usuário inicializa o sistema DroidMetronome.
|CSU2| Neste caso de uso, inicia-se as batidas do metrônomo com as configurações selecionadas pelo usuário.
|CSU3| Neste caso de uso, o usuário define a divisão quantitativa de pulsos e repousos em uma composição musical.
|CSU4| Este caso de uso ocorre quando o usuário precisa modificar a velocidade dos batimentos do metrônomo, sendo estes medidos em BPM (batidas por minuto).
|CSU5| Neste caso de uso, o usuário terá a possibilidade de selecionar alguns sons pré-definidos. Estes sons estarão já no “.apk”, de forma que o usuário possa selecionar o que mais lhe agradar. 
|CSU6| Neste caso de uso, o usuário terá a possibilidade de definir um tempo para a duração das batidas.
|CSU7| Neste caso de uso, o usuário poderá definir uma figura rítmica, sendo esta uma parte fundamental para o funcionamento de um metrônomo, sendo este o responsável por definir a duração do compasso.
|CSU8| Neste caso de uso, o usuário poderá abrir as configurações mais avançadas do sistema. Estas configurações são visualizar informações, definir os modos vibratórios, LED, auto-lock e integrar com as redes sociais.
|CSU9| Neste caso de uso, o usuário poderá obter algumas informações a respeito do sistema “DroidMetronome”. 

## 5. Visão Lógica

Descreve as classes mais importantes, sua organização em pacotes e subsistemas de serviço, e a organização desses subsistemas em camadas.

### 5.1 Visão Geral

A visão geral do DroidMetronome é composta por 3 pacotes:
- View: Este não esta preocupado em como a informação foi obtida ou onde ela foi obtida, apenas exibe a informação ao usuário.
- Controller: Este determina o fluxo de apresentação servindo como uma camada intermediária, ou seja, o intercessor entre o View e o Model.
- Model: Este é responsável por tudo oque a aplicação ira fazer. Modelando os dados e o comportamento do sistema, bem como preocupa com o armazenamento, manipulação e geração de dados, sendo um encapsulador de dados e de comportamento independente da apresentação (view).

![Camadas_MVC](https://raw.githubusercontent.com/gabrielaimeeg/DroidMetronome/master/Projeto/anexos/DroidMetronome_Representa%C3%A7%C3%A3o%20da%20Arquitetura%20-%20MVC.png)

### 5.2 Pacotes de Design Significativos do Ponto de Vista da Arquitetura

![Diagrama_de_Classes_DroidMetronome](https://raw.githubusercontent.com/gabrielaimeeg/DroidMetronome/master/Projeto/anexos/DroidMetronome_Diagrama%20de%20classes.png)

Pacote - View

|Classe | Descrição | Atributos Principais |
|-------|-----------|----------------------|
|MainActivity|Interface onde o usuário realiza a entrada de dados|executer, inExecution, npBPM, npQntBatidas
|ActionBarActivity|Interface da plataforma android|
|ConfiguracoesActivity||field

Pacote - Control

|Classe | Descrição | Atributos Principais |
|-------|-----------|----------------------|
|Executer| Responsavel para o preparamento e execução do compasso|compasso
|Thread|Interface de thread|
|FrontConversor|Responsavel pela conversão dos dados da interface frontEnd para BackEnd|som, frequenciaBPM, quantidadeBatidas, figuraRitimica, tempoMinutos

Pacote - Model

|Classe | Descrição | Atributos Principais |
|-------|-----------|----------------------|
|Compasso|Thread que assume o papel de armazenamento dos atributos e execuções dos sons|som,frequenciaBPM,stopNow,iguraRitimica,tempoMinutos
|AudioPlayer|Executor do som quando chamado pela classe compasso|somAlto, somBaixo, sound, batidasMaximo, batidasAtual, idSom

## 6. Visão de Processos

O sistema é gerenciado por meio de processos, esses processos podem ser divididos com base na sua capacidade de influência para o sistema como um todo, podendo ser classificados em dois tipos : 
* Processos leves: São processos de baixa importância dentro do sistema, tais como threads de baixa prioridade criadas para processamento paralelo.
* Processos pesados: São processos de alto impacto dentro do sistema como um todo, em que o má gerenciamento pode comprometer outras áreas do sistema ,tais como threads criadas para a interação com o usuário. 

## 7. Visão de Implantação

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