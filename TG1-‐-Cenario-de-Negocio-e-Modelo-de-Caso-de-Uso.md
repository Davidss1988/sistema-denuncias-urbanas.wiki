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

