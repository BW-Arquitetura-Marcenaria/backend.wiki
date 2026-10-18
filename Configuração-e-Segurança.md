# Configuração e Segurança

## Objetivo

Esta página reúne orientações para configurar e executar a aplicação de forma consistente, protegendo credenciais e mantendo os ambientes de desenvolvimento organizados.

## Configuração por ambiente

As propriedades da aplicação devem ser organizadas de acordo com os ambientes utilizados, como desenvolvimento e testes, quando esses perfis estiverem configurados.

Verifique os arquivos `application.properties`, `application.yml` ou equivalentes existentes no projeto antes de definir novos padrões.

## Credenciais e variáveis de ambiente

Informações sensíveis, como senhas do banco de dados e tokens, não devem ser incluídas diretamente no código-fonte ou em commits.

Recomenda-se utilizar variáveis de ambiente ou mecanismos de configuração apropriados ao ambiente de execução.

## Validação de dados

Os dados recebidos pela API devem ser validados antes de serem utilizados.

A aplicação combina validações de entrada com regras de negócio e tratamento global de exceções para responder adequadamente a dados inválidos.

## Segurança das respostas

- Não expor credenciais ou informações sensíveis em mensagens de erro.
- Evitar retornar entidades completas quando um DTO específico for suficiente.
- Verificar as regras de autorização aplicáveis a cada operação.
- Manter dependências e configurações atualizadas.
- Não presumir que autenticação ou autorização estão configuradas sem verificar o código.

## Banco de dados e migrações

O MySQL é utilizado para persistência, e o Flyway gerencia as migrações do esquema conforme a configuração do projeto.

As alterações estruturais devem ser versionadas e revisadas para manter os ambientes consistentes.

## Docker

Quando houver configuração Docker no repositório, ela deve ser utilizada conforme os arquivos disponibilizados pelo projeto.

As credenciais e os parâmetros específicos de cada ambiente devem ser configurados de forma segura.
