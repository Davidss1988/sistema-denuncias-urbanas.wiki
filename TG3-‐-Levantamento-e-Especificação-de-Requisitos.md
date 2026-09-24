# TG3 - Levantamento e Especificação de Requisitos

## Histórico de Revisões

| Versão | Data | Descrição | Autor |
|---|---|---|---|
| 1.0 | 20/09/2026 | Primeira versão da especificação de requisitos. | David Rodrigues de Oliveira |

---

## 1. Levantamento de Requisitos

O levantamento de requisitos foi realizado utilizando os artefatos desenvolvidos nos TGs anteriores.

Foram considerados o cenário de negócio, os atores e casos de uso definidos no TG1, além do modelo de domínio e da prototipação das telas desenvolvidos no TG2.

A partir desses artefatos, foram identificados os principais requisitos do Sistema de Denúncias de Problemas Urbanos.

### 1.1 Requisitos relacionados ao Cidadão

- Realizar cadastro no sistema.
- Realizar login.
- Registrar uma denúncia.
- Anexar fotografia à denúncia.
- Consultar suas denúncias.
- Acompanhar o status das denúncias.
- Consultar e alterar seus dados pessoais.

### 1.2 Requisitos relacionados ao Funcionário

- Realizar login.
- Consultar denúncias recebidas.
- Analisar denúncias.
- Alterar o status das denúncias.
- Encaminhar denúncias para os setores responsáveis.
- Consultar o histórico das denúncias.

### 1.3 Requisitos relacionados ao Administrador

- Realizar login.
- Gerenciar usuários.
- Gerenciar funcionários.
- Gerenciar categorias.

---

# 2. Especificação de Requisitos

Esta seção apresenta a especificação dos requisitos do Sistema de Denúncias de Problemas Urbanos.

A especificação foi organizada utilizando como base o template de Requisitos Suplementares, conforme solicitado para o TG3.

## 2.1 Funcional

Os requisitos funcionais descrevem as funcionalidades que o sistema deve disponibilizar aos seus usuários.

### Cadastrar-se

- Cidadão informa seus dados para cadastro.
- Sistema verifica as informações fornecidas.
- Sistema realiza o cadastro do cidadão.
- Sistema informa que o cadastro foi realizado.

### Realizar Login

- Usuário informa seu e-mail e senha.
- Sistema verifica os dados informados.
- Sistema identifica o perfil do usuário.
- Sistema permite o acesso à área correspondente ao perfil.

### Registrar Denúncia

- Cidadão informa os dados do problema urbano.
- Sistema registra as informações da denúncia.
- Cidadão envia a denúncia.
- Sistema confirma o registro da denúncia.

### Anexar Fotografia

- Cidadão seleciona uma fotografia.
- Sistema associa a fotografia à denúncia.
- Cidadão continua o registro da denúncia.

### Consultar Denúncia

- Cidadão solicita a consulta de suas denúncias.
- Sistema apresenta as denúncias registradas.
- Cidadão seleciona uma denúncia.
- Sistema apresenta os dados da denúncia.

### Acompanhar Status

- Cidadão consulta uma denúncia registrada.
- Sistema apresenta o status atual da denúncia.
- Cidadão acompanha a situação da denúncia.

### Editar Dados Pessoais

- Cidadão acessa seus dados pessoais.
- Sistema apresenta os dados cadastrados.
- Cidadão altera as informações desejadas.
- Sistema salva as alterações.

### Consultar Denúncias

- Funcionário acessa as denúncias recebidas.
- Sistema apresenta a lista de denúncias.
- Funcionário seleciona uma denúncia.
- Sistema apresenta os dados da denúncia.

### Analisar Denúncia

- Funcionário seleciona uma denúncia.
- Sistema apresenta as informações da ocorrência.
- Funcionário analisa a denúncia.
- Sistema registra as informações da análise.

### Alterar Status

- Funcionário seleciona uma denúncia.
- Sistema apresenta o status atual.
- Funcionário informa o novo status.
- Sistema atualiza o status da denúncia.

### Encaminhar Denúncia

- Funcionário seleciona uma denúncia.
- Sistema apresenta as informações da ocorrência.
- Funcionário informa o setor responsável.
- Sistema registra o encaminhamento da denúncia.

### Consultar Histórico

- Funcionário seleciona uma denúncia.
- Sistema apresenta o histórico da denúncia.
- Funcionário consulta as alterações realizadas.

### Gerenciar Usuários

- Administrador acessa o gerenciamento de usuários.
- Sistema apresenta os usuários cadastrados.
- Administrador realiza a operação desejada.
- Sistema atualiza as informações dos usuários.

### Gerenciar Funcionários

- Administrador acessa o gerenciamento de funcionários.
- Sistema apresenta os funcionários cadastrados.
- Administrador realiza a operação desejada.
- Sistema atualiza as informações dos funcionários.

### Gerenciar Categorias

- Administrador acessa o gerenciamento de categorias.
- Sistema apresenta as categorias cadastradas.
- Administrador realiza a operação desejada.
- Sistema atualiza as informações das categorias.

---

# 3. Requisitos Não Funcionais

## 3.1 Segurança

- Toda utilização das funcionalidades do sistema requer autenticação do usuário.
- O acesso às funcionalidades deve respeitar o perfil do usuário.
- O cidadão deve acessar somente suas próprias denúncias e seus dados pessoais.
- O funcionário deve acessar as denúncias necessárias para realizar suas atividades.
- O administrador deve possuir acesso às funções de gerenciamento do sistema.
- As informações de acesso dos usuários devem ser protegidas.

## 3.2 Usabilidade

### Fatores Humanos

- As telas devem apresentar as informações de forma clara e organizada.
- Os campos e botões devem possuir identificação adequada.
- As principais funcionalidades devem estar disponíveis de forma simples para cada perfil de usuário.
- O sistema deve apresentar mensagens de confirmação após operações importantes, como o registro de uma denúncia.
- O usuário deve conseguir identificar facilmente o status de uma denúncia.

## 3.3 Confiabilidade

### Facilidade de Recuperação

- Em caso de falha durante o registro de uma denúncia, o sistema deve informar ao usuário que a operação não foi concluída.
- O sistema deve evitar o registro de uma denúncia quando os dados necessários não forem informados corretamente.
- As alterações realizadas em uma denúncia devem ser registradas no histórico.

## 3.4 Desempenho

- O sistema deve apresentar as telas e informações solicitadas pelo usuário em tempo adequado.
- O registro e a consulta de denúncias devem ser realizados sem atrasos que prejudiquem a utilização do sistema.
- A navegação entre as principais telas deve ocorrer de forma adequada para proporcionar uma utilização fluida.

---

## 5. Regras de Negócio

| **ID** | **Regra** | **Mutabilidade** | **Fonte** |
|---|---|---|---|
| **RN01** | Uma denúncia deve ser registrada por um cidadão cadastrado no sistema. | Baixa. Regra relacionada ao funcionamento básico do sistema. | Requisito do sistema. |
| **RN02** | Toda denúncia deve possuir uma categoria para identificar o tipo de problema urbano informado. | Média. As categorias podem ser alteradas pelo administrador. | Requisito do sistema. |
| **RN03** | Toda denúncia deve possuir uma localização para identificar o local do problema informado. | Baixa. A localização é necessária para o registro da ocorrência. | Requisito do sistema. |
| **RN04** | Uma denúncia pode possuir fotografias para auxiliar na identificação do problema urbano. | Média. O uso de fotografias pode ser alterado conforme as necessidades do sistema. | Requisito do sistema. |
| **RN05** | Uma denúncia deve possuir um status para permitir o acompanhamento de sua situação. | Média. Os status podem ser atualizados durante o atendimento da denúncia. | Requisito do sistema. |
| **RN06** | As alterações realizadas em uma denúncia devem ser registradas no histórico. | Baixa. O histórico é necessário para manter o registro das alterações. | Requisito do sistema. |
| **RN07** | O funcionário é responsável por analisar e atualizar as denúncias recebidas. | Média. As responsabilidades podem ser alteradas conforme a organização dos setores responsáveis. | Regra do negócio. |
| **RN08** | O funcionário pode encaminhar uma denúncia para o setor responsável pelo atendimento. | Média. O encaminhamento depende da organização dos setores responsáveis. | Regra do negócio. |
| **RN09** | O cidadão pode consultar e acompanhar somente suas próprias denúncias. | Baixa. Regra relacionada à segurança e privacidade das informações. | Regra do sistema. |
| **RN10** | O administrador é responsável pelo gerenciamento de usuários, funcionários e categorias. | Média. As responsabilidades podem ser alteradas conforme a organização do sistema. | Regra do negócio. |