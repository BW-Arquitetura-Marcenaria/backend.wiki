# Camada DTO

## Responsabilidade

DTO significa Data Transfer Object. Os DTOs são utilizados para transportar dados entre as requisições HTTP, a aplicação e as respostas enviadas aos clientes.

Eles permitem definir quais informações podem ser recebidas ou retornadas pela API sem expor diretamente a estrutura interna das entidades.

## Tipos de DTO

No projeto, os DTOs seguem uma separação por finalidade. No recurso de referências, por exemplo, foram utilizados os seguintes padrões:

- `ReferenciaPostRequestDTO`: representa os dados recebidos na criação de uma referência.
- `ReferenciaPutRequestDTO`: representa os dados recebidos na atualização de uma referência.
- `ReferenciaGetResponseDTO`: representa os dados disponibilizados na resposta de consulta.

Esses nomes ilustram o padrão utilizado nesse recurso; outros recursos podem adotar DTOs específicos.

## DTOs de entrada

Os DTOs de entrada definem os dados aceitos pela API.

Podem utilizar Bean Validation para estabelecer requisitos como campos obrigatórios, limites de tamanho e restrições de valores, conforme as regras aplicáveis.

## DTOs de saída

Os DTOs de resposta definem as informações disponibilizadas ao cliente.

Podem incluir dados relacionados ou estruturas aninhadas quando isso fizer parte do contrato da API, sem exigir a exposição completa das entidades JPA.

## Validação

As validações dos dados de entrada devem ser declaradas de forma clara e aplicadas pelo fluxo da aplicação.

É importante distinguir:

- Validação estrutural: verifica se os dados recebidos atendem aos requisitos definidos.
- Validação de negócio: verifica se a operação é permitida pelas regras do sistema.

As regras de negócio permanecem sob responsabilidade da camada Service.

## Boas práticas

- Criar DTOs adequados à finalidade de cada operação.
- Evitar expor informações internas desnecessárias.
- Manter os contratos de entrada e saída consistentes.
- Evitar reutilizar um único DTO para operações com necessidades diferentes.
- Atualizar os DTOs e seus testes quando o contrato da API mudar.
