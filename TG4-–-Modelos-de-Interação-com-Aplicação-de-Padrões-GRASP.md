# TG4 – Modelos de Interação com Aplicação de Padrões GRASP

## 1. Caso de Uso Principal: Registrar Denúncia

O caso de uso escolhido para este trabalho é **Registrar Denúncia**, uma das principais funcionalidades do Sistema de Denúncias de Problemas Urbanos.

O cidadão informa os dados de um problema urbano, incluindo descrição, categoria e localização. Também pode anexar fotografias para auxiliar na identificação da ocorrência. O sistema valida as informações, registra a denúncia, mantém o histórico do registro e apresenta uma confirmação ao cidadão.

O objetivo deste modelo é representar a interação entre os objetos envolvidos nesse processo e definir suas responsabilidades utilizando padrões GRASP.

## 2. Diagrama de Sequência de Projeto

O diagrama de sequência representa as mensagens trocadas entre o cidadão, a tela de registro, o controlador e os objetos de domínio durante a execução do caso de uso Registrar Denúncia.

O fluxo contempla o preenchimento dos dados, a validação das informações, a consulta da categoria, a validação da localização, a criação da denúncia, o anexo opcional de fotografias, o registro do histórico e o armazenamento da ocorrência.

**Diagrama de sequência:**


<img width="1920" height="917" alt="Captura de tela 2026-10-24 093007" src="https://github.com/user-attachments/assets/64bee500-dd07-4b1b-9e22-a303159d352a" />


<img width="1884" height="620" alt="Captura de tela 2026-10-24 093235" src="https://github.com/user-attachments/assets/ff32dddc-2aab-4a4c-b9c7-b1cc568cbec1" />

## 3. Aplicação dos Padrões GRASP

### 3.1 Controller (Controlador)

O padrão Controller foi aplicado por meio da classe `ControladorDenuncia`, responsável por receber a solicitação da interface e coordenar as operações necessárias para registrar uma denúncia.

O controlador organiza a validação dos dados, a interação com os objetos envolvidos e o encaminhamento da denúncia para armazenamento.

**Motivo da utilização:** separar a coordenação do caso de uso da interface, evitando que a tela concentre toda a lógica do sistema.

### 3.2 Creator (Criador)

O padrão Creator foi aplicado na distribuição da responsabilidade de criação dos objetos. A classe `Cidadao` participa da criação de uma `Denuncia`, pois o cidadão registra ocorrências e mantém uma relação com suas denúncias. A classe `Denuncia` mantém as fotografias e o histórico relacionados à ocorrência.

**Motivo da utilização:** atribuir a criação dos objetos a classes que possuem relações adequadas com eles, mantendo a organização do modelo.

### 3.3 Information Expert (Especialista na Informação)

O padrão Information Expert determina que uma responsabilidade seja atribuída à classe que possui as informações necessárias para executá-la.

No sistema, `Denuncia` mantém os dados da ocorrência, como descrição, categoria, localização e status. A classe `Foto` representa as imagens anexadas, enquanto `Historico` mantém os registros dos acontecimentos relacionados à denúncia.

**Motivo da utilização:** manter as responsabilidades próximas das informações correspondentes, facilitando a compreensão e a manutenção do sistema.

### 3.4 Low Coupling (Baixo Acoplamento)

O padrão Low Coupling busca reduzir dependências desnecessárias entre as classes. No diagrama, a tela encaminha a solicitação ao controlador, que coordena as interações com os objetos de domínio e o repositório.

**Motivo da utilização:** facilitar alterações futuras, reduzindo o impacto de mudanças em uma classe sobre as demais.

### 3.5 High Cohesion (Alta Coesão)

O padrão High Cohesion busca manter cada classe concentrada em responsabilidades relacionadas.

No projeto, a tela recebe dados e apresenta mensagens; o controlador coordena o caso de uso; `Denuncia` representa a ocorrência; `Foto` representa as imagens anexadas; `Historico` registra os acontecimentos; e `RepositorioDenuncia` representa a responsabilidade de armazenamento.

**Motivo da utilização:** evitar a concentração de responsabilidades diferentes em uma única classe e facilitar a manutenção do sistema.

## 4. Justificativa da Aplicação dos Padrões GRASP

Os padrões GRASP foram utilizados para distribuir adequadamente as responsabilidades entre os objetos participantes do registro de uma denúncia.

O padrão Controller define um objeto responsável por coordenar o caso de uso. Creator orienta a criação dos objetos de acordo com suas relações, enquanto Information Expert atribui responsabilidades às classes que possuem as informações necessárias.

Low Coupling e High Cohesion complementam essa organização, reduzindo dependências desnecessárias e mantendo cada classe concentrada em suas funções.

A aplicação desses padrões contribui para um modelo de projeto organizado, facilita a compreensão das interações entre os objetos e favorece a manutenção e a evolução do Sistema de Denúncias de Problemas Urbanos.