
# BaoziStore - API REST

API REST desenvolvida com Java e Spring Boot para gerenciamento de uma loja virtual.

## Sobre o projeto

O BaoziStore é um projeto acadêmico que tem como objetivo desenvolver uma API REST capaz de gerenciar clientes, produtos e pedidos, utilizando operações HTTP para manipulação dos dados.

## Tecnologias utilizadas

- Java
- Spring Boot
- Spring Data JPA
- Hibernate
- Maven
- Banco de dados H2
- Postman
- Git e GitHub

## Estrutura do projeto

```text
src/
├── main/
│   ├── java/com/baozistore/
│   │   ├── controller/
│   │   ├── model/
│   │   ├── repository/
│   │   └── BaoziStoreApplication.java
│   └── resources/
│       └── application.properties
└── test/
    └── java/com/baozistore/
```

## Funcionalidades

- Cadastro e consulta de clientes.
- Cadastro e consulta de produtos.
- Criação e gerenciamento de pedidos.
- Relacionamento entre clientes, produtos e pedidos.
- Operações de criação, consulta, atualização e exclusão através de endpoints REST.

## Como executar o projeto

1. Clone o repositório:

   `git clone https://github.com/Conta983/baozi-store.git`

2. Entre na pasta do projeto:

   `cd baozi-store`

3. Execute a aplicação utilizando o Maven Wrapper:

   No Windows:

   `.\mvnw.cmd spring-boot:run`

## Banco de dados

O projeto utiliza o banco de dados H2 em modo arquivo.

O console do H2 pode ser acessado em:

`http://localhost:8080/h2-console`

## Testes

Os endpoints da API foram testados utilizando o Postman.

## Autor

Leonardo Franchini Namora 5223384
