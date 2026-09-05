# TG2 - Modelagem de Negócio e Prototipação

## 1. Modelo de Domínio

### 1.1 Introdução

O modelo de domínio representa os principais conceitos envolvidos no Sistema de Denúncias de Problemas Urbanos e os relacionamentos existentes entre esses conceitos.

A modelagem foi elaborada a partir dos requisitos identificados no TG1, principalmente dos atores e casos de uso definidos anteriormente. O objetivo é representar os elementos essenciais do negócio, sem detalhar aspectos relacionados à implementação do software.

### 1.2 Classes de domínio

Foram identificadas as seguintes classes principais:

**Usuário:** representa as pessoas que possuem acesso ao sistema. Possui informações cadastrais e um perfil de acesso.

**Cidadão:** representa o usuário responsável por registrar e acompanhar denúncias de problemas urbanos.

**Funcionário:** representa o usuário responsável por analisar, atualizar e encaminhar as denúncias para os setores responsáveis.

**Administrador:** representa o usuário responsável pelo gerenciamento dos usuários, funcionários e categorias do sistema.

**Denúncia:** representa o problema urbano registrado pelo cidadão. Contém informações como descrição, data, localização, categoria e status.

**Categoria:** representa o tipo de problema urbano informado na denúncia, como buraco na via, iluminação pública, acúmulo de lixo, vazamento ou problema em calçada.

**Localização:** representa o local onde o problema urbano foi identificado.

**Foto:** representa uma imagem que pode ser anexada à denúncia para auxiliar na identificação do problema.

**Histórico:** representa o registro das alterações realizadas durante o acompanhamento de uma denúncia.

### 1.3 Principais relacionamentos

* Um **Cidadão** pode registrar várias **Denúncias**.
* Uma **Denúncia** pertence a uma **Categoria**.
* Uma **Denúncia** possui uma **Localização**.
* Uma **Denúncia** pode possuir uma ou mais **Fotos**.
* Uma **Denúncia** possui um **Histórico** de alterações.
* Um **Funcionário** pode analisar várias **Denúncias**.
* Um **Funcionário** pode atualizar o status de uma **Denúncia**.
* Um **Administrador** pode gerenciar os usuários do sistema.
* Um **Administrador** pode gerenciar as categorias utilizadas pelas denúncias.

## 2. Descrição de como a modelagem foi realizada

A modelagem de domínio foi realizada com base no cenário do sistema e nos casos de uso definidos no TG1.

Inicialmente, foram identificados os principais elementos envolvidos no sistema, como **Usuário, Cidadão, Funcionário, Administrador, Denúncia, Categoria, Localização, Foto e Histórico**.

A classe **Denúncia** foi considerada a principal classe do domínio, pois representa o problema urbano registrado pelo cidadão.

Os relacionamentos foram definidos a partir das funções do sistema. Por exemplo, o cidadão registra uma denúncia, a denúncia possui uma categoria e uma localização, e o funcionário pode analisar e atualizar seu status.

## 3. Diagrama de Domínio

O diagrama de domínio apresenta as principais classes do Sistema de Denúncias de Problemas Urbanos, seus atributos e os relacionamentos entre elas.


<img width="1595" height="840" alt="printtt123" src="https://github.com/user-attachments/assets/e8d47683-0ee0-4f2d-8d8b-ccf5bb5b310c" />





## 4. Prototipação

A prototipação foi desenvolvida no Figma com o objetivo de representar as principais telas e a navegabilidade do Sistema de Denúncias de Problemas Urbanos.

O protótipo apresenta as principais interações do cidadão com o sistema, desde o acesso até o registro e acompanhamento de uma denúncia.