# Camada Mapper

## Responsabilidade

A camada Mapper é responsável por converter objetos entre diferentes representações utilizadas pela aplicação, especialmente entre Entities e DTOs.

Essa separação reduz a duplicação de código e mantém as conversões fora dos Controllers e das regras de negócio.

## Principais responsabilidades

- Converter DTOs de entrada em entidades.
- Converter entidades em DTOs de resposta.
- Mapear atributos equivalentes entre objetos.
- Tratar diferenças de estrutura entre os modelos.
- Facilitar a manutenção dos contratos de entrada e saída.

## MapStruct

O projeto utiliza MapStruct para apoiar o mapeamento de objetos, conforme as implementações existentes.

O MapStruct gera código de conversão durante a compilação, reduzindo a necessidade de conversões manuais repetitivas.

## Fluxo de conversão

Em uma operação de criação, por exemplo:

1. O Controller recebe um DTO de entrada.
2. O Service aplica as regras de negócio.
3. O Mapper converte os dados para a representação necessária.
4. O Repository persiste a entidade.
5. O Mapper converte o resultado para um DTO de resposta.
6. O Controller retorna a resposta ao cliente.

A ordem exata pode variar conforme a operação implementada.

## Relacionamentos e objetos aninhados

Quando uma entidade possui relacionamentos, o Mapper deve considerar quais informações podem ser retornadas e como os objetos relacionados serão representados.

É importante evitar ciclos de conversão, exposição indevida de entidades e acessos inesperados a relacionamentos lazy.

## Boas práticas

- Centralizar as conversões na camada Mapper.
- Evitar duplicar mapeamentos em vários Services.
- Configurar explicitamente os campos que exigem tratamento especial.
- Manter os mapeamentos alinhados às alterações dos DTOs e Entities.
- Testar conversões que envolvam relacionamentos ou regras específicas.
