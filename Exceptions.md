# Tratamento de Exceções

## Objetivo

O tratamento de exceções centraliza a resposta a erros da API, reduz a duplicação de código e proporciona maior consistência para os clientes que consomem o backend.

O projeto utiliza exceções específicas e um componente global para transformar falhas conhecidas em respostas HTTP padronizadas.

## Componentes principais

- `ApiErrorResponse`: estrutura utilizada para representar uma resposta de erro.
- `GlobalErrorHandlerAdvice`: componente responsável pelo tratamento global das exceções.
- `NotFoundException`: representa situações em que um recurso não foi encontrado.
- `ConflictException`: representa conflitos identificados pela aplicação.
- `BusinessValidationException`: representa violações de regras de negócio.
- `UnauthorizedException`: representa situações de acesso não autorizado, conforme a implementação.
- Tratamento de Bean Validation: lida com erros de validação dos dados de entrada.

## Funcionamento

1. Uma operação identifica uma condição de erro.
2. O Service ou o mecanismo de validação lança a exceção apropriada.
3. O `GlobalErrorHandlerAdvice` identifica a exceção.
4. O handler constrói uma resposta padronizada.
5. A API devolve o status HTTP e os detalhes de erro correspondentes.

## Estrutura da resposta

A estrutura de `ApiErrorResponse` deve ser consultada no código para identificar seus campos reais.

Uma resposta de erro pode conter informações como mensagem, status HTTP e detalhes de validação, desde que esses campos estejam previstos na implementação.

## Boas práticas

- Utilizar exceções específicas para situações conhecidas.
- Evitar capturar exceções sem tratá-las adequadamente.
- Não retornar stack traces ou informações internas sensíveis ao cliente.
- Manter os status HTTP coerentes com a natureza do erro.
- Evitar duplicar o tratamento global dentro dos Controllers.
- Registrar informações técnicas nos logs quando necessário, sem expor dados sensíveis.
- Criar testes para os principais cenários de erro.
