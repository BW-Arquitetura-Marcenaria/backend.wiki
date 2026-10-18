# Camada Service

## Responsabilidade

A camada Service concentra as regras de negócio e coordena as operações necessárias para atender às solicitações recebidas pelos Controllers.

Ela funciona como intermediária entre a camada de entrada da API e os componentes responsáveis pela persistência.

## Principais responsabilidades

- Implementar as regras de negócio.
- Validar condições necessárias para executar uma operação.
- Consultar e persistir informações por meio dos Repositories.
- Coordenar operações que envolvem diferentes componentes.
- Lançar exceções específicas quando uma regra não é atendida.
- Registrar informações relevantes para rastreabilidade e diagnóstico.

## Injeção de dependências

O projeto utiliza injeção de dependências do Spring para disponibilizar os componentes necessários aos serviços.

O uso de `@RequiredArgsConstructor`, do Lombok, permite gerar um construtor para os atributos `final`, reduzindo código repetitivo e favorecendo a injeção por construtor.

## Exceções de negócio

Em vez de concentrar a construção de respostas HTTP na camada de negócio, os Services podem lançar exceções específicas, como:

- `NotFoundException`: recurso não encontrado.
- `ConflictException`: conflito com o estado ou com uma restrição do sistema.
- `BusinessValidationException`: regra de negócio não atendida.
- `UnauthorizedException`: operação não autorizada, conforme as regras de acesso implementadas.

O tratamento global converte essas exceções em respostas HTTP padronizadas.

## Logs

O uso de `@Slf4j` permite registrar eventos relevantes durante a execução dos serviços.

Os logs podem auxiliar na identificação de falhas e no acompanhamento de operações importantes. Não devem incluir senhas, tokens ou outros dados sensíveis.

## Boas práticas

- Concentrar as regras de negócio nos Services.
- Manter os Controllers simples.
- Utilizar os Repositories para acesso aos dados.
- Evitar duplicação de validações e regras.
- Utilizar exceções específicas para situações conhecidas.
- Escrever testes para as principais regras de negócio.
- Manter os logs objetivos e úteis para diagnóstico.
