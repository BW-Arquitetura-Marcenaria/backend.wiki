# Camada Entity

## Responsabilidade

As Entities representam os objetos de domínio que são persistidos no banco de dados.

Elas são mapeadas para tabelas e relacionamentos por meio das anotações JPA e Hibernate, conforme o modelo de dados da aplicação.

## Principais responsabilidades

- Representar os dados persistidos.
- Definir atributos e tipos de dados.
- Mapear tabelas e colunas.
- Declarar relacionamentos entre entidades.
- Definir identificadores e restrições de persistência.
- Participar das operações executadas pelos Repositories.

## Mapeamento JPA

As entidades podem utilizar anotações como:

- `@Entity`: identifica uma entidade persistente.
- `@Id`: define o identificador.
- `@Column`: configura o mapeamento de uma coluna.
- `@ManyToOne` e `@OneToMany`: representam relacionamentos, quando aplicáveis.
- `@Convert`: permite utilizar conversores personalizados para determinados atributos.

As anotações efetivamente utilizadas devem ser verificadas em cada entidade.

## Conversores personalizados

O projeto utiliza conversores JPA para representar determinados valores do domínio no banco de dados, incluindo categorias e unidades de referência.

Esses conversores ajudam a manter a representação persistida consistente com os tipos utilizados pela aplicação.

## Lombok

O Lombok pode ser utilizado para reduzir código repetitivo, como construtores e métodos auxiliares.

As anotações devem ser padronizadas conforme as convenções adotadas pelo projeto, evitando combinações desnecessárias ou geração inadequada de métodos.

## Relacionamentos e carregamento

É importante avaliar o carregamento de relacionamentos para evitar consultas excessivas e problemas ao acessar dados fora do contexto de persistência.

Quando necessário, os dados relacionados devem ser preparados na camada de serviço e convertidos em DTOs antes de serem retornados pela API.

## Boas práticas

- Manter o mapeamento alinhado às migrações do banco.
- Evitar expor Entities diretamente nas respostas HTTP.
- Definir relacionamentos de forma consciente.
- Utilizar tipos adequados para os atributos.
- Evitar lógica de apresentação dentro das entidades.
