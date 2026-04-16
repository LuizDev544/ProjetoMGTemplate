# Projeto API de Museus
=====================================

## Descrição
O Projeto API de Museus é uma aplicação Spring Boot desenvolvida para gerenciar dados de museus. Ele fornece uma API RESTful para criar, ler, atualizar e excluir dados de museus, com recursos como configuração de CORS para lidar com requisições de diferentes origens.

## Funcionalidades
* Gerenciar requisições HTTP relacionadas a dados de museus
* Realizar operações CRUD em dados de museus
* Validar dados de entrada e tratar erros
* Configurar definições de CORS para a aplicação
* Interagir com o banco de dados usando Spring Data JPA

## Tecnologias Utilizadas
* Spring Boot
* Spring Web
* Spring Data JPA
* Bibliotecas Jackson para serialização e desserialização de JSON

## Instalação
Para instalar e executar o projeto, siga estas etapas:

1.  Clone o repositório: `git clone https://github.com/seu-repo/museum-api.git`
2.  Navegue até o diretório do projeto: `cd museum-api`
3.  Compile o projeto: `mvn clean install` (assumindo que você está usando Maven)
4.  Execute a aplicação: `java -jar target/museum-api-0.0.1-SNAPSHOT.jar`

## Uso
Para usar a API, envie requisições HTTP para os endpoints correspondentes:

* **GET /museus**: Recuperar uma lista de todos os museus
* **GET /museus/{id}**: Recuperar um museu pelo ID
* **POST /museus**: Criar um novo museu
* **PUT /museus/{id}**: Atualizar um museu existente
* **DELETE /museus/{id}**: Excluir um museu

Substitua `{id}` pelo ID real do museu que você deseja recuperar, atualizar ou excluir.

Nota: Certifique-se de configurar as definições de CORS no arquivo `CorsConfig.java` para permitir requisições da sua aplicação client-side.
