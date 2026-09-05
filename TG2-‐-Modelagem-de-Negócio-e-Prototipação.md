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
- Um **Administrador** pode gerenciar os **Funcionários** do sistema.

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

O protótipo apresenta as principais interações dos usuários com o sistema, considerando os perfis de cidadão, funcionário e administrador.


### 4.1 Tela 01 – Início

**Principais elementos:** apresentação do sistema e opções de entrada e cadastro.

**Objetivo:** permitir que o usuário acesse o sistema ou realize seu cadastro.


<img width="565" height="744" alt="tela11" src="https://github.com/user-attachments/assets/6b54f3a0-ea8f-484d-8d36-1079b8a19544" />


### 4.2 Tela 02 – Login

**Principais elementos:** campos de e-mail e senha e opções de acesso de acordo com o perfil do usuário.

**Objetivo:** permitir o acesso ao sistema para os diferentes usuários.

<img width="643" height="769" alt="tela2" src="https://github.com/user-attachments/assets/97611ea8-5092-4e2b-a91e-58a629205a65" />


### 4.3 Tela 03 – Cadastro

**Principais elementos:** campos para preenchimento dos dados necessários para o cadastro.

**Objetivo:** permitir que o cidadão realize seu cadastro no sistema.


<img width="671" height="802" alt="tela9" src="https://github.com/user-attachments/assets/b5a979da-9a28-4c14-996d-7b81d7453ff4" />


### 4.4 Tela 04 – Página Principal do Cidadão

**Principais elementos:** opções para registrar uma denúncia, consultar denúncias, acessar os dados pessoais e sair.

**Objetivo:** apresentar as principais funcionalidades disponíveis para o cidadão.

<img width="779" height="762" alt="tela3" src="https://github.com/user-attachments/assets/a2720411-9743-44d9-a336-e3ca3958b661" />


### 4.5 Tela 05 – Nova Denúncia

**Principais elementos:** categoria, descrição, localização, opção para adicionar fotografia e botão para enviar a denúncia.

**Objetivo:** permitir que o cidadão registre um problema urbano e envie a denúncia.

<img width="572" height="767" alt="tela4" src="https://github.com/user-attachments/assets/f62ec502-b6ac-4999-a46b-fd187fbf6a8a" />

### 4.6 Tela 06 – Denúncia Enviada

**Principais elementos:** mensagem de confirmação do envio e opções de navegação.

**Objetivo:** informar ao cidadão que a denúncia foi registrada com sucesso.


<img width="636" height="800" alt="tela5" src="https://github.com/user-attachments/assets/d87a0d03-d0a0-4e50-911f-1366e0050d83" />


### 4.7 Tela 07 – Minhas Denúncias

**Principais elementos:** lista de denúncias registradas pelo cidadão, seus status e opção para visualizar os detalhes.

**Objetivo:** permitir que o cidadão consulte e acompanhe suas denúncias.


<img width="551" height="789" alt="tela6" src="https://github.com/user-attachments/assets/7ec42edb-7783-4e51-8baa-dcfa5ae6028e" />


### 4.8 Tela 08 – Detalhes da Denúncia

**Principais elementos:** categoria, descrição, localização, status, data e fotografia.

**Objetivo:** apresentar os detalhes de uma denúncia registrada pelo cidadão.


<img width="551" height="789" alt="tela6" src="https://github.com/user-attachments/assets/89138c81-1267-4d78-b7cd-90b5630b2111" />

### Tela 11 – Meus Dados

**Principais elementos:** dados pessoais do cidadão e opção para salvar alterações.

**Objetivo:** permitir que o cidadão consulte e altere seus dados pessoais.


<img width="521" height="813" alt="tela8" src="https://github.com/user-attachments/assets/f68b3aba-4bc0-4927-bea2-e6874aa43f56" />


### Tela 12 – Painel do Funcionário

**Principais elementos:** opções para analisar denúncias, consultar denúncias pendentes e concluídas, responder denúncias e sair.

**Objetivo:** apresentar as principais funcionalidades disponíveis para o funcionário.


<img width="593" height="831" alt="telafuncionario1" src="https://github.com/user-attachments/assets/cc8114b8-b4a4-487d-922d-8b479fc3c505" />

### Tela 13 – Denúncias

**Principais elementos:** lista de denúncias recebidas, categoria, status e opção para analisar cada denúncia.

**Objetivo:** permitir que o funcionário consulte as denúncias recebidas e selecione uma para análise.


<img width="664" height="793" alt="telafuncionario2" src="https://github.com/user-attachments/assets/188cc87b-e963-459d-b8da-22b6d22f2ea3" />


### Tela 14 – Analisar Denúncia

**Principais elementos:** informações da denúncia, status, encaminhamento, histórico e resposta.

**Objetivo:** permitir que o funcionário analise a denúncia, atualize seu status, encaminhe a ocorrência e consulte seu histórico.


<img width="522" height="794" alt="telafuncionario3" src="https://github.com/user-attachments/assets/5ff2c757-ad06-4f66-836a-82f50e2c77c9" />

### Tela 15 – Painel do Administrador

**Principais elementos:** opções para gerenciar usuários, funcionários e categorias.

**Objetivo:** permitir que o administrador acesse as funções de gerenciamento do sistema.


<img width="625" height="757" alt="telaadministrador2" src="https://github.com/user-attachments/assets/8772f2b2-15f0-4345-89fc-4231a94cb396" />


## 5. Link do Protótipo

O protótipo interativo foi desenvolvido no Figma e pode ser acessado pelo link abaixo:

https://www.figma.com/proto/akA6PGndIdjZLjGrkSheX0/Sem-t%C3%ADtulo?node-id=1-2&t=nIRZba4SEXbZtL2j-1&scaling=scale-down&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=1%3A2&show-proto-sidebar=1

https://www.figma.com/design/akA6PGndIdjZLjGrkSheX0/Sem-t%C3%ADtulo?node-id=0-1&t=mJBoBPt9mfdPcLOu-1








