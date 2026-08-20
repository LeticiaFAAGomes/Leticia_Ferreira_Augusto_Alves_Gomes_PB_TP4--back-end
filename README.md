# 🏀 JSports

### Projeto de Back-end — Gerenciamento de Usuários

[![Java](https://img.shields.io/badge/Java-24-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5.4-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)](https://maven.apache.org/)

---

## 🎯 Sobre o Projeto

O **JSports** é uma aplicação desenvolvida em **Java com Spring Boot**, voltada ao gerenciamento de usuários de uma plataforma relacionada ao segmento esportivo.

O projeto foi desenvolvido como parte das atividades acadêmicas do **Projeto de Bloco de Back-end**, aplicando conceitos de desenvolvimento de aplicações com Spring Boot, organização em camadas, DTOs, serviços e modelos de domínio.

A aplicação possui funcionalidades para **cadastro e autenticação de usuários**, permitindo a diferenciação entre tipos de usuários.

---

## 🚀 Funcionalidades

### 👤 Usuários

- Cadastro de usuários;
- Autenticação de usuários;
- Login através de e-mail e senha;
- Identificação do tipo de usuário;
- Gerenciamento de dados de endereço;
- Persistência dos dados dos usuários.

### 🔐 Autenticação

O projeto possui recursos para:

- Realização de login;
- Validação das credenciais;
- Registro das autenticações realizadas;
- Utilização do arquivo `autenticacoes_jsports.csv` para armazenamento das autenticações.

---

## 🏗️ Arquitetura

O projeto utiliza uma organização em camadas, separando as responsabilidades da aplicação.

```text
┌─────────────────────────────────────┐
│             View / Console          │
│             MenuInicial             │
└──────────────────┬──────────────────┘
                   │
┌──────────────────▼──────────────────┐
│             Controller              │
│          UsuarioController          │
└──────────────────┬──────────────────┘
                   │
┌──────────────────▼──────────────────┐
│               Service               │
│           UsuarioService            │
└──────────────────┬──────────────────┘
                   │
┌──────────────────▼──────────────────┐
│                Model                │
│     Usuario • Endereco • Model      │
└─────────────────────────────────────┘
```
## Camadas
- Controller: responsável pelos endpoints e entrada das requisições.
- DTO: responsável pelo transporte e organização dos dados.
- Service: concentra as regras e operações relacionadas aos usuários.
- Model: representa as entidades e objetos do domínio.
- Enum: define os tipos de usuários.
- Utils: contém funcionalidades auxiliares, como login, entrada de dados e leitura de CSV.
- View: disponibiliza a interface de interação através do console.

## 🛠️ Tecnologias
### Tecnologia	Utilização
- Java 24	Linguagem principal
- Spring Boot 3.5.4	Framework da aplicação
- Spring Web	Desenvolvimento da API
- Spring Data JPA	Persistência de dados
- Maven	Gerenciamento do projeto
- CSV	Registro das autenticações

## 📂 Estrutura do Projeto

```
JSports/
│
├── .mvn/
│
├── src/
│   ├── main/
│   │   ├── java/br/edu/infnet/leticia/JSports/
│   │   │
│   │   ├── controller/
│   │   │   └── UsuarioController.java
│   │   │
│   │   ├── dto/
│   │   │   ├── EnderecoDTO.java
│   │   │   └── UsuarioDTO.java
│   │   │
│   │   ├── enums/
│   │   │   └── TipoUsuario.java
│   │   │
│   │   ├── files/
│   │   │   └── autenticacoes_jsports.csv
│   │   │
│   │   ├── model/
│   │   │   ├── Endereco.java
│   │   │   ├── Model.java
│   │   │   └── Usuario.java
│   │   │
│   │   ├── service/
│   │   │   └── UsuarioService.java
│   │   │
│   │   ├── utils/
│   │   │   ├── CsvUtils.java
│   │   │   ├── InputUtils.java
│   │   │   └── LoginUtils.java
│   │   │
│   │   ├── view/
│   │   │   └── MenuInicial.java
│   │   │
│   │   └── JSportsApplication.java
│   │
│   ├── resources/
│   │   └── application.properties
│   │
│   └── test/
│       └── java/br/edu/infnet/leticia/JSports/
│           └── JSportsApplicationTests.java
│
├── .gitattributes
├── .gitignore
├── mvnw
├── mvnw.cmd
└── pom.xml
```

## ▶️ Como Executar
### Pré-requisitos
JDK 24
Maven ou Maven Wrapper
Git
IDE de sua preferência, como IntelliJ IDEA

1. Clonar o repositório
git clone https://github.com/LeticiaFAAGomes/Leticia_Ferreira_Augusto_Alves_Gomes_PB_TP5--back-end.git
2. Entrar no diretório
cd Leticia_Ferreira_Augusto_Alves_Gomes_PB_TP5--back-end
3. Executar o projeto

## 👩‍💻 Autora

Letícia Gomes

Projeto desenvolvido para as atividades acadêmicas do Projeto de Bloco de Back-end — Infnet.
