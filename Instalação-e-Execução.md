# Instalação e Execução

## Pré-requisitos

Antes de executar o backend, verifique se o ambiente possui:

- JDK compatível com a versão Java configurada no projeto.
- Maven, caso não seja utilizado o Maven Wrapper.
- MySQL instalado e em execução.
- Git para obter o código-fonte.
- Docker, caso a execução utilize contêineres.

## Obtenção do projeto

Clone o repositório:

```bash
git clone https://github.com/BW-Arquitetura-Marcenaria/backend.git
cd backend
```

Acesse a branch de desenvolvimento, caso necessário:

```bash
git checkout develop
```

## Configuração do banco de dados

Configure a conexão com o MySQL nas propriedades da aplicação, utilizando os nomes de variáveis ou propriedades definidos no projeto.

As informações normalmente necessárias são:

- Endereço do servidor.
- Porta do MySQL.
- Nome do banco de dados.
- Usuário.
- Senha.

Não versione credenciais reais. Utilize variáveis de ambiente ou arquivos locais excluídos do controle de versão.

## Instalação das dependências

Com Maven instalado:

```bash
mvn clean install
```

Caso o projeto disponibilize o Maven Wrapper, utilize `./mvnw` no Linux/macOS ou `mvnw.cmd` no Windows.

## Execução

Para iniciar a aplicação com Maven:

```bash
mvn spring-boot:run
```

A porta e o perfil de execução dependem da configuração do projeto.

## Migrações do banco

O projeto utiliza Flyway para gerenciar migrações do banco de dados. Verifique os arquivos de migração existentes e as configurações de conexão antes de iniciar a aplicação.

## Testes

Execute os testes automatizados com:

```bash
mvn test
```

## Observações

Os comandos e as configurações devem ser conferidos com o `pom.xml`, os arquivos de configuração e os recursos Docker presentes no repositório.
