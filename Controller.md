# Camada Controller

## Responsabilidade

A camada Controller é responsável por expor os endpoints REST da aplicação e intermediar a comunicação entre os clientes e a camada de serviços.

Ela recebe as requisições HTTP, interpreta os parâmetros, valida os dados de entrada e encaminha as operações para os Services correspondentes.

## Principais responsabilidades

- Disponibilizar os endpoints da API.
- Receber corpos de requisição, parâmetros e identificadores.
- Aplicar validações de entrada com Bean Validation quando necessário.
- Encaminhar as operações para a camada Service.
- Retornar respostas HTTP adequadas.
- Utilizar DTOs para entrada e saída de dados.

## Fluxo de uma requisição

1. O cliente envia uma requisição HTTP.
2. O Controller recebe os dados da requisição.
3. Os dados de entrada são validados.
4. O Service executa a operação solicitada.
5. O Controller retorna o resultado com o status HTTP correspondente.
6. Caso ocorra uma exceção, o tratamento global é responsável por produzir a resposta de erro padronizada.

## Boas práticas

- Evitar regras de negócio diretamente nos Controllers.
- Não acessar o banco de dados diretamente nessa camada.
- Utilizar DTOs para evitar a exposição direta das entidades.
- Retornar códigos HTTP coerentes com o resultado da operação.
- Delegar as regras de negócio aos Services.
- Manter os métodos objetivos e focados na comunicação HTTP.

## Operações HTTP

Os Controllers podem disponibilizar operações como:

- `GET`: consulta de dados.
- `POST`: criação de recursos.
- `PUT`: atualização de recursos.
- `DELETE`: remoção de recursos.

A disponibilidade de cada operação depende dos endpoints implementados.

## Tratamento de erros

Os Controllers trabalham em conjunto com o `GlobalErrorHandlerAdvice`, responsável pelo tratamento centralizado das exceções da aplicação.

Isso evita a repetição de lógica de tratamento de erros em cada endpoint.
