# TG1 - Cenário de Negócio, Concepção do Sistema e Modelo de Caso de Uso

## 1. Cenário de Negócio / Concepção

### 1.1 Problema ou oportunidade percebida

Problemas urbanos como buracos nas ruas, iluminação pública com defeito, acúmulo de lixo, vazamentos, árvores caídas e problemas em calçadas podem permanecer por longos períodos sem que os órgãos responsáveis tenham informações suficientes para identificar e solucionar essas situações.

Muitas pessoas também encontram dificuldades para realizar uma denúncia, acompanhar o andamento da solicitação e saber se o problema foi encaminhado ao setor responsável.

Diante desse cenário, existe uma oportunidade de desenvolver um sistema que facilite a comunicação entre os cidadãos e os órgãos responsáveis pela manutenção urbana.

### 1.2 Razão ou justificativa para a demanda

A criação do sistema tem como objetivo facilitar o registro e o acompanhamento de problemas urbanos, permitindo que o cidadão informe a situação encontrada de maneira rápida e organizada.

O sistema também poderá auxiliar os órgãos públicos a receber, organizar, classificar e acompanhar as solicitações da população, contribuindo para uma gestão mais eficiente dos problemas identificados.

### 1.3 Descrição do produto de software

Será desenvolvido um **Sistema de Denúncias de Problemas Urbanos**, disponibilizado por meio de uma aplicação web.

O sistema permitirá que cidadãos realizem cadastro, registrem problemas encontrados na cidade, informem a localização, adicionem uma descrição e, quando necessário, anexem uma fotografia.

Após o registro, o cidadão poderá acompanhar o status da solicitação.

Os funcionários responsáveis poderão visualizar as denúncias, analisar as informações fornecidas, alterar o status e encaminhar a ocorrência para o setor responsável pela resolução do problema.

### 1.4 Clientes, usuários e demais envolvidos

**Cliente:**

* Prefeitura ou órgão público responsável pela administração urbana.

**Usuários principais:**

* Cidadãos que registram problemas urbanos.
* Funcionários responsáveis pela análise e encaminhamento das denúncias.

**Demais envolvidos ou impactados:**

* Setores municipais responsáveis pela manutenção urbana.
* Equipes responsáveis pela execução dos serviços.
* Gestores públicos.
* Comunidade local.

### 1.5 Principais critérios de qualidade

O sistema deverá apresentar os seguintes critérios de qualidade:

* **Usabilidade:** interface simples e fácil de utilizar.
* **Desempenho:** as operações principais devem apresentar respostas rápidas.
* **Segurança:** os dados dos usuários e das denúncias devem ser protegidos.
* **Disponibilidade:** o sistema deve estar disponível para utilização sempre que possível.
* **Confiabilidade:** as informações registradas devem ser armazenadas corretamente.
* **Manutenibilidade:** o sistema deve permitir futuras correções e melhorias.
* **Acessibilidade:** a interface deve considerar diferentes perfis de usuários.

## 2. Modelo de Caso de Uso

### 2.1 Atores do sistema

#### Cidadão

É o usuário que utiliza o sistema para registrar problemas urbanos e acompanhar suas solicitações.

#### Funcionário

É o responsável por analisar as denúncias recebidas, encaminhar as ocorrências e atualizar o andamento das solicitações.

#### Administrador

É responsável pelo gerenciamento dos usuários, categorias de problemas e configurações gerais do sistema.

---

### 2.2 Casos de uso por ator

#### Cidadão

* **Cadastrar-se:** criar uma conta para utilizar o sistema.
* **Realizar login:** acessar sua conta.
* **Registrar denúncia:** informar um problema urbano encontrado.
* **Anexar fotografia:** adicionar uma imagem relacionada à denúncia.
* **Consultar denúncia:** visualizar informações de uma denúncia registrada.
* **Acompanhar status:** verificar o andamento da solicitação.
* **Editar dados pessoais:** atualizar suas informações cadastrais.

#### Funcionário

* **Realizar login:** acessar a área administrativa.
* **Consultar denúncias:** visualizar denúncias registradas pelos cidadãos.
* **Analisar denúncia:** verificar as informações apresentadas.
* **Alterar status:** atualizar o andamento de uma denúncia.
* **Encaminhar denúncia:** direcionar a solicitação para o setor responsável.
* **Consultar histórico:** verificar as alterações realizadas em uma denúncia.

#### Administrador

* **Realizar login:** acessar a área administrativa.
* **Gerenciar usuários:** cadastrar, editar, bloquear ou remover usuários.
* **Gerenciar categorias:** cadastrar e alterar categorias de problemas urbanos.
* **Consultar denúncias:** visualizar as solicitações registradas.
* **Gerenciar funcionários:** controlar os usuários com acesso administrativo.

## 3. Descrição resumida dos casos de uso

**Cadastrar-se:** Permite que um cidadão crie uma conta no sistema.

**Realizar login:** Permite que o usuário acesse o sistema de acordo com seu perfil.

**Registrar denúncia:** Permite registrar um problema urbano informando descrição, categoria e localização.

**Anexar fotografia:** Permite adicionar uma imagem relacionada à denúncia.

**Consultar denúncia:** Permite visualizar os dados de uma denúncia cadastrada.

**Acompanhar status:** Permite verificar o andamento de uma denúncia registrada.

**Editar dados pessoais:** Permite atualizar as informações do cadastro do usuário.

**Consultar denúncias:** Permite ao funcionário visualizar as denúncias registradas pelos cidadãos.

**Analisar denúncia:** Permite verificar as informações apresentadas em uma denúncia.

**Alterar status:** Permite atualizar o estado de uma denúncia durante seu atendimento.

**Encaminhar denúncia:** Permite direcionar a denúncia para o setor responsável pela solução do problema.

**Consultar histórico:** Permite consultar as alterações realizadas em uma denúncia.

**Gerenciar usuários:** Permite ao administrador cadastrar, editar, bloquear ou remover usuários.

**Gerenciar categorias:** Permite ao administrador cadastrar e alterar as categorias de problemas urbanos.

**Gerenciar funcionários:** Permite ao administrador gerenciar os funcionários que possuem acesso ao sistema.

## 4. Caso de Uso Crítico – Registrar Denúncia

### 4.1 Identificação

**Nome:** Registrar denúncia

**Ator principal:** Cidadão

**Objetivo:** Permitir que o cidadão registre um problema urbano no sistema para que a ocorrência possa ser analisada e encaminhada ao setor responsável.

**Pré-condições:**

* O cidadão deve possuir uma conta cadastrada.
* O cidadão deve estar autenticado no sistema.

**Pós-condições:**

* A denúncia é registrada no sistema.
* A denúncia recebe um identificador único.
* A denúncia fica disponível para análise dos funcionários.

### 4.2 Fluxo principal

1. O cidadão acessa o sistema.
2. O cidadão realiza login.
3. O cidadão seleciona a opção **"Registrar denúncia"**.
4. O sistema apresenta o formulário de registro.
5. O cidadão seleciona a categoria do problema.
6. O cidadão informa a descrição do problema.
7. O cidadão informa a localização do problema.
8. O cidadão pode anexar uma fotografia.
9. O cidadão confirma o envio da denúncia.
10. O sistema valida as informações fornecidas.
11. O sistema registra a denúncia.
12. O sistema gera um número de identificação para a denúncia.
13. O sistema informa ao cidadão que a denúncia foi registrada com sucesso.

### 4.3 Fluxos alternativos

**A1 – Dados obrigatórios não preenchidos**

1. O cidadão tenta enviar a denúncia.
2. O sistema identifica que existem informações obrigatórias não preenchidas.
3. O sistema informa quais campos precisam ser preenchidos.
4. O cidadão corrige as informações.
5. O fluxo retorna para a confirmação da denúncia.

**A2 – Falha no envio**

1. O cidadão confirma o envio.
2. O sistema identifica uma falha no processamento.
3. O sistema informa que não foi possível registrar a denúncia.
4. O cidadão pode tentar realizar o envio novamente.

**A3 – Fotografia não anexada**

1. O cidadão não adiciona uma fotografia.
2. O sistema permite o prosseguimento do cadastro.
3. A denúncia é registrada normalmente.

### 4.4 Regras de negócio

* O cidadão deve estar autenticado para registrar uma denúncia.
* A categoria do problema deve ser informada.
* A descrição do problema deve ser preenchida.
* A localização do problema deve ser informada.
* Cada denúncia deve possuir um identificador único.
* Uma denúncia registrada inicialmente deverá possuir o status **"Aberta"**.


## 5. Diagrama de Caso de Uso UML

O diagrama abaixo apresenta os principais atores e casos de uso do Sistema de Denúncias de Problemas Urbanos.

<img width="537" height="1130" alt="diagrama-caso-de-uso" src="https://github.com/user-attachments/assets/a4000d85-3435-4a0f-b880-772af394dc75" />


@startuml

left to right direction

actor "Cidadão" as C

actor "Funcionário" as F

actor "Administrador" as A


rectangle "Sistema de Denúncias de Problemas Urbanos" {


  usecase "Cadastrar-se" as UC1

  usecase "Realizar login" as UC2

  usecase "Registrar denúncia" as UC3

  usecase "Anexar fotografia" as UC4

  usecase "Consultar denúncia" as UC5

  usecase "Acompanhar status" as UC6

  usecase "Editar dados pessoais" as UC7

  usecase "Consultar denúncias" as UC8

  usecase "Analisar denúncia" as UC9

  usecase "Alterar status" as UC10

  usecase "Encaminhar denúncia" as UC11

  usecase "Consultar histórico" as UC12

  usecase "Gerenciar usuários" as UC13

  usecase "Gerenciar categorias" as UC14

  usecase "Gerenciar funcionários" as UC15

}

C --> UC1

C --> UC2

C --> UC3

C --> UC5

C --> UC6

C --> UC7

UC3 .> UC4 : <<include>>

F --> UC2

F --> UC8

F --> UC9

F --> UC10

F --> UC11

F --> UC12

A --> UC2

A --> UC13

A --> UC14

A --> UC15


A --> UC8

@enduml

## 6. Resumo do sistema

O **Sistema de Denúncias de Problemas Urbanos** tem como finalidade aproximar os cidadãos dos órgãos responsáveis pela manutenção da cidade.

Por meio do sistema, o cidadão poderá registrar problemas urbanos, informar sua localização, adicionar uma descrição e, quando necessário, anexar uma fotografia. Também poderá acompanhar o andamento de suas solicitações.

Os funcionários poderão analisar as denúncias recebidas, atualizar seus status e encaminhá-las para os setores responsáveis pela solução dos problemas.

O administrador será responsável pelo gerenciamento dos usuários, categorias e funcionários do sistema.

O caso de uso **Registrar denúncia** foi definido como o principal caso de uso do sistema, pois representa uma das funcionalidades centrais do produto e inicia o processo de atendimento de um problema urbano.
