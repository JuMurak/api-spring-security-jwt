# API Spring Security com JWT

Este projeto foi desenvolvido como parte da aula sobre uso de framework de segurança em aplicações Spring Boot. A proposta do trabalho é criar uma API REST simples utilizando Spring Security para autenticação e autorização de usuários.

O projeto utiliza autenticação com JWT, permitindo que o usuário realize login e receba um token de acesso. Esse token deve ser enviado nas próximas requisições para acessar os endpoints protegidos da aplicação.

## Tecnologias utilizadas

- Java
- Spring Boot
- Spring Security
- JWT
- Maven
- Banco de dados H2
- API REST

## Objetivo do projeto

O objetivo principal do projeto é demonstrar como funciona a segurança em uma API REST utilizando Spring Security. A aplicação permite cadastrar usuários, realizar login e controlar o acesso aos endpoints de acordo com o tipo de usuário.

Foram utilizados dois tipos de perfil:

- `ROLE_CUSTOMER`
- `ROLE_ADMINISTRATOR`

Cada perfil possui permissões diferentes dentro da aplicação.

## Funcionalidades implementadas

O projeto possui as seguintes funcionalidades:

- Cadastro de usuário
- Login de usuário
- Geração de token JWT
- Validação do token nas requisições
- Proteção de rotas com Spring Security
- Controle de acesso por tipo de usuário
- Endpoint para consultar os dados do usuário autenticado

## Como executar o projeto

Para executar o projeto, é necessário ter o Java e o Maven instalados na máquina.

Depois de abrir a pasta do projeto no VS Code ou em outra IDE, basta executar o comando:

```bash
mvn spring-boot:run