<img width="1476" height="457" alt="diagrama111111" src="https://github.com/user-attachments/assets/254711ce-7550-4f7e-b3b0-d703dc6a6da2" />

# Diagrama de Componentes – Sistema de Denúncias de Problemas Urbanos

## 1. Visão geral

O diagrama de componentes apresenta uma visão de alto nível do Sistema de Denúncias de Problemas Urbanos, mostrando os principais módulos que fazem parte do sistema e como eles se comunicam.

A divisão em componentes permite organizar as funcionalidades de acordo com suas responsabilidades, considerando os três perfis de usuários definidos no projeto: Cidadão, Funcionário e Administrador.

O sistema possui componentes responsáveis pela autenticação, registro e gerenciamento de denúncias, gerenciamento de fotografias, administração de usuários e funcionários, gerenciamento de categorias e armazenamento das informações.

## 2. Componentes do sistema

**Interface do Cidadão:** permite realizar cadastro e login, registrar denúncias, anexar fotografias, consultar ocorrências e acompanhar seus status.

**Interface do Funcionário:** permite consultar as denúncias recebidas, analisar ocorrências, alterar status, encaminhar denúncias e consultar o histórico.

**Interface do Administrador:** permite gerenciar usuários, funcionários e categorias do sistema.

**Gerenciador de Autenticação:** verifica os dados de acesso e identifica o perfil do usuário para permitir o acesso às funcionalidades correspondentes.

**Gerenciador de Denúncias:** concentra as operações relacionadas ao registro, consulta, análise e atualização das denúncias, incluindo o controle do histórico.

**Gerenciador de Fotografias:** organiza o envio e a recuperação das fotografias anexadas às denúncias.

**Gerenciador de Usuários e Funcionários:** realiza as operações de gerenciamento dos usuários e funcionários cadastrados.

**Gerenciador de Categorias:** disponibiliza as categorias utilizadas na classificação dos problemas urbanos e permite seu gerenciamento pelo administrador.

**Banco de Dados (SGBD):** armazena as informações dos usuários, denúncias, categorias, status, histórico e dados relacionados aos anexos.

**Armazenamento de Fotografias:** mantém os arquivos de imagem enviados pelos cidadãos, permitindo sua recuperação quando necessário.

## 3. Conexões entre os componentes

As conexões representam a comunicação necessária entre os módulos para que as funcionalidades do sistema sejam executadas.

- **Interfaces e Gerenciador de Autenticação:** as três interfaces se conectam ao gerenciador de autenticação para verificar os dados de acesso e identificar o perfil do usuário.
- **Interface do Cidadão e Gerenciador de Denúncias:** essa conexão permite registrar novas denúncias, consultar ocorrências e acompanhar seus status.
- **Interface do Funcionário e Gerenciador de Denúncias:** permite consultar, analisar, atualizar e encaminhar as denúncias recebidas.
- **Interface do Administrador e Gerenciador de Usuários e Funcionários:** permite realizar o gerenciamento dos usuários e funcionários cadastrados.
- **Interface do Administrador e Gerenciador de Categorias:** permite cadastrar, consultar e atualizar as categorias dos problemas urbanos.
- **Gerenciador de Denúncias e Gerenciador de Categorias:** essa conexão permite consultar as categorias disponíveis durante o registro e a análise das denúncias.
- **Gerenciador de Denúncias e Gerenciador de Fotografias:** permite associar as imagens enviadas pelos cidadãos às respectivas denúncias.
- **Gerenciador de Fotografias e Armazenamento de Fotografias:** permite armazenar e recuperar os arquivos de imagem anexados.
- **Gerenciador de Autenticação e Banco de Dados:** permite consultar os dados dos usuários e seus respectivos perfis.
- **Gerenciador de Denúncias e Banco de Dados:** permite armazenar as denúncias e as informações relacionadas ao histórico e às alterações de status.
- **Gerenciador de Usuários e Funcionários e Banco de Dados:** permite armazenar e consultar os dados dos usuários e funcionários.
- **Gerenciador de Categorias e Banco de Dados:** permite armazenar e consultar as categorias cadastradas.
- **Gerenciador de Fotografias e Banco de Dados:** permite armazenar os dados e as referências dos arquivos anexados.

## 4. Justificativa da divisão dos componentes

A divisão dos componentes foi realizada considerando as principais funcionalidades e responsabilidades identificadas nos TGs anteriores.

As interfaces foram separadas de acordo com os perfis de usuários, pois cada um possui permissões e atividades diferentes. O gerenciamento de denúncias foi separado das funcionalidades administrativas para organizar as operações relacionadas às ocorrências.

O gerenciador de autenticação foi definido como um componente independente para centralizar a verificação dos usuários e o controle de acesso. Os componentes de fotografias e armazenamento foram separados para organizar o tratamento dos arquivos enviados pelos cidadãos.

O banco de dados é utilizado pelos módulos que precisam armazenar ou consultar informações do sistema. Dessa forma, cada componente possui uma responsabilidade específica e se comunica com os demais quando necessário.

Essa organização apresenta uma visão geral da arquitetura proposta para o Sistema de Denúncias de Problemas Urbanos e facilita a compreensão de como seus principais módulos trabalham em conjunto.