# Camada Repository

## Responsabilidade

A camada Repository é responsável pelo acesso aos dados persistidos no banco de dados.

No projeto, o Spring Data JPA facilita a implementação das operações de consulta, criação, atualização e remoção de registros, reduzindo a necessidade de código SQL repetitivo.

## Principais responsabilidades

- Consultar registros persistidos.
- Salvar novas entidades.
- Atualizar dados existentes.
- Remover registros quando permitido.
- Disponibilizar consultas específicas para as necessidades do sistema.
- Abstrair os detalhes de persistência utilizados pelos Services.

## Spring Data JPA

Os Repositories podem utilizar interfaces do Spring Data JPA, como `JpaRepository`, quando compatíveis com a implementação existente.

Essa abordagem disponibiliza operações padrão de persistência e permite criar consultas específicas quando necessário.

## Fluxo de persistência

1. O Service solicita uma operação ao Repository.
2. O Repository executa a operação de persistência.
3. O resultado é retornado ao Service.
4. O Service aplica as regras necessárias e devolve o resultado ao Controller.

## Boas práticas

- Evitar implementar regras de negócio nos Repositories.
- Manter consultas específicas próximas à camada de persistência.
- Evitar consultas desnecessárias ou excessivamente custosas.
- Considerar o carregamento lazy das associações JPA.
- Utilizar transações de forma adequada.
- Avaliar o desempenho das consultas quando houver relacionamentos entre entidades.

## Banco de dados

O projeto utiliza MySQL para persistência e Flyway para gerenciamento das migrações do esquema, conforme a configuração da aplicação.

As estruturas e os relacionamentos persistidos devem permanecer alinhados às entidades JPA e às migrações versionadas.
