# BW Arquitetura e Marcenaria — Backend

## Visão geral

Este repositório contém o backend da plataforma BW Arquitetura e Marcenaria, responsável por disponibilizar as funcionalidades do sistema por meio de uma API REST.

A aplicação utiliza Java e Spring Boot, com persistência de dados em MySQL e organização em camadas para separar as responsabilidades do sistema.

## Objetivos da arquitetura

- Separar as responsabilidades de cada componente.
- Centralizar as regras de negócio na camada de serviços.
- Padronizar as respostas da API e o tratamento de erros.
- Facilitar a manutenção, os testes e a evolução do sistema.
- Garantir consistência na comunicação entre as camadas.

## Documentação por camada

- [[Instalação e Execução](https://github.com/BW-Arquitetura-Marcenaria/backend/wiki/Configura%C3%A7%C3%A3o-e-Seguran%C3%A7a)
- [[Controllers](https://chatgpt.com/c/Controller)](Controller)
- [[Services](https://chatgpt.com/c/Service)](Service)
- [[Repositories](https://chatgpt.com/c/Repository)](Repository)
- [[Entities](https://chatgpt.com/c/Entity)](Entity)
- [[DTOs](https://chatgpt.com/c/DTO)](DTO)
- [[Mappers](https://chatgpt.com/c/Mapper)](Mapper)
- [[Tratamento de Exceções](https://chatgpt.com/c/Exceptions)](Exceptions)
- [[Configuração e Segurança](https://chatgpt.com/c/Configura%C3%A7%C3%A3o-e-Seguran%C3%A7a)](Configuração-e-Segurança)

## Tecnologias

- Java
- Spring Boot
- Spring Data JPA
- Hibernate
- MySQL
- Maven
- Flyway
- Lombok
- MapStruct
- Docker
- Bean Validation
- OpenPDF
- Apache POI

## Padrão de arquitetura

O backend utiliza uma arquitetura em camadas. Em um fluxo comum, o Controller recebe a requisição, o Service executa as regras de negócio, o Repository realiza operações de persistência e os DTOs definem os dados expostos pela API.

Os Mappers auxiliam na conversão dos objetos, enquanto o tratamento global de exceções padroniza os erros retornados ao cliente.

**Observação:** a lista de tecnologias deve ser ajustada conforme as dependências efetivamente utilizadas no projeto.