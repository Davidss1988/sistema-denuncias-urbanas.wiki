# TG6 – Descrição da Arquitetura do Sistema

## 1. Arquitetura do Sistema

Para representar a arquitetura do Sistema de Denúncias de Problemas Urbanos, foi escolhida a arquitetura em camadas.

Essa arquitetura organiza o sistema em partes separadas, cada uma com suas próprias responsabilidades. A divisão facilita a organização das funcionalidades, a manutenção e a compreensão de como os módulos trabalham em conjunto.

O sistema foi organizado em quatro camadas: Apresentação, Aplicação, Negócio e Persistência.

## 2. Diagrama de Pacotes

O diagrama de pacotes apresenta a organização das principais classes e componentes do sistema, separados de acordo com suas responsabilidades.


<img width="1960" height="948" alt="tg6" src="https://github.com/user-attachments/assets/3fdc7519-c6cb-47bd-bb6e-c4c5df71dbcf" />


## 3. Descrição das Camadas

### 3.1 Apresentação

A camada de apresentação é responsável pela interação entre os usuários e o sistema. Ela contém as interfaces utilizadas pelos três perfis definidos no projeto:

- **Tela do Cidadão:** permite realizar cadastro, login, registrar denúncias, anexar fotografias e acompanhar as ocorrências.
- **Tela do Funcionário:** permite consultar, analisar e atualizar as denúncias recebidas.
- **Tela do Administrador:** permite gerenciar usuários, funcionários e categorias.

Essa camada envia as solicitações dos usuários para os controladores da camada de aplicação.

### 3.2 Aplicação

A camada de aplicação é responsável por receber as solicitações das telas e coordenar a execução das funcionalidades do sistema.

Ela possui os seguintes controladores:

- **Controlador de Autenticação:** coordena a verificação dos dados de acesso e a identificação do perfil do usuário.
- **Controlador de Denúncia:** coordena o registro, a consulta, a análise e a atualização das denúncias.
- **Controlador de Usuário:** coordena as operações relacionadas ao gerenciamento de usuários e funcionários.
- **Controlador de Categoria:** coordena as operações de consulta e gerenciamento das categorias.

Essa camada utiliza as classes de negócio para executar as operações solicitadas.

### 3.3 Negócio

A camada de negócio reúne as principais classes e informações relacionadas ao funcionamento do sistema.

Ela é formada pelas seguintes classes:

- **Usuário:** representa os dados comuns dos usuários do sistema.
- **Cidadão:** representa o usuário responsável por registrar e acompanhar denúncias.
- **Funcionário:** representa o usuário responsável por analisar e atualizar as denúncias.
- **Administrador:** representa o usuário responsável pelo gerenciamento do sistema.
- **Denúncia:** representa o problema urbano registrado pelo cidadão.
- **Categoria:** identifica o tipo de problema urbano informado.
- **Localização:** representa o endereço ou local onde o problema foi identificado.
- **Foto:** representa as fotografias anexadas às denúncias.
- **Histórico:** mantém o registro das alterações realizadas nas denúncias.

Essa camada concentra as informações e os relacionamentos principais do domínio do sistema.

### 3.4 Persistência

A camada de persistência é responsável pelo armazenamento e pela consulta das informações do sistema.

Ela possui os seguintes componentes:

- **DAO Usuário:** realiza operações de armazenamento e consulta dos dados dos usuários e funcionários.
- **DAO Denúncia:** realiza operações de armazenamento e consulta das denúncias.
- **DAO Categoria:** realiza operações relacionadas às categorias cadastradas.
- **DAO Fotografia:** realiza operações relacionadas aos dados das fotografias anexadas.
- **SGBD:** representa o sistema gerenciador de banco de dados utilizado para armazenar as informações.

Os componentes DAO fazem a comunicação com o banco de dados para permitir que as informações sejam armazenadas e recuperadas.

## 4. Relacionamento entre as Camadas

As camadas se comunicam para permitir o funcionamento das funcionalidades do sistema.

- **Apresentação e Aplicação:** as telas enviam as solicitações dos usuários para os controladores responsáveis por cada operação.
- **Aplicação e Negócio:** os controladores utilizam as classes de negócio para executar as operações relacionadas a usuários, denúncias e categorias.
- **Negócio e Persistência:** as classes de negócio se relacionam com os componentes DAO responsáveis pelo armazenamento e pela consulta das informações.
- **Persistência e SGBD:** os componentes DAO se comunicam com o banco de dados para armazenar e recuperar as informações.

## 5. Justificativa da Arquitetura Escolhida

A arquitetura em camadas foi escolhida porque permite separar as responsabilidades do sistema, facilitando sua organização e manutenção.

A camada de apresentação concentra as interfaces utilizadas pelos usuários, enquanto a camada de aplicação coordena as operações solicitadas. A camada de negócio reúne as classes e os relacionamentos relacionados aos problemas urbanos. Já a camada de persistência fica responsável pelo armazenamento e pela consulta das informações.

Essa separação evita concentrar todas as funcionalidades em uma única parte do sistema e facilita futuras alterações, como a inclusão de novas funcionalidades ou a modificação das telas.

Dessa forma, a arquitetura em camadas atende à organização proposta para o Sistema de Denúncias de Problemas Urbanos.