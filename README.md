# Desafio 4 — Arca de Noé

## Visão geral

Este desafio consiste em evoluir a API de inscrições em vagas para rodar com **PostgreSQL**, **Docker** e **Docker Compose**.

Nos desafios anteriores, você trabalhou com:

* fundamentos de API
* persistência com SQLite
* modelagem relacional
* primary keys
* foreign keys
* relacionamentos 1-1, 1-N e N-N
* consultas com JOIN

Agora, o foco passa a ser ambiente de execução.

Em projetos reais, a aplicação geralmente depende de outros serviços para funcionar. O banco de dados é um exemplo comum. Em vez de depender da instalação manual do PostgreSQL na máquina de cada pessoa, o projeto deve declarar como a aplicação e o banco serão executados.

Neste desafio, tanto a **API** quanto o **PostgreSQL** devem rodar em containers.

A API deve ter um **Dockerfile**.

A API e o banco devem ser orquestrados com **Docker Compose**.

O nome **Arca de Noé** faz referência à embarcação da narrativa bíblica construída para preservar vida em um ambiente isolado e protegido. Neste desafio, a ideia é parecida: empacotar a API e o banco de dados em containers, criando um ambiente reproduzível, isolado e fácil de executar com Docker Compose.

## Contexto: por que Docker?

Quando uma aplicação depende do ambiente local de cada pessoa, vários problemas podem aparecer:

* versões diferentes do Node.js
* PostgreSQL instalado de formas diferentes
* portas ocupadas
* variáveis de ambiente ausentes
* dependências configuradas de maneira inconsistente
* dificuldade para outra pessoa rodar o projeto

O Docker ajuda a reduzir esse tipo de problema.

Com Docker, a aplicação passa a ter uma imagem própria, com instruções claras de como instalar dependências, gerar build e executar o projeto.

O arquivo responsável por isso é o **Dockerfile**.

## Contexto: por que Docker Compose?

Uma API geralmente não roda sozinha. Ela costuma depender de banco de dados, cache, filas ou outros serviços.

O Docker Compose permite declarar esses serviços em um único arquivo.

Neste desafio, o `docker-compose.yml` deve ser usado para subir pelo menos:

* a API
* o PostgreSQL

O Compose gerencia os serviços, redes e volumes definidos no arquivo YAML. Ele também permite que os containers se comuniquem pelo nome do serviço dentro da rede criada para a aplicação. Por isso, dentro do container da API, o banco deve ser acessado pelo nome do serviço do PostgreSQL, e não por `localhost`. 

**Exemplo:**  
DATABASE_URL=postgresql://user:password@database:5432/app_db

Nesse exemplo, `database` seria o nome do serviço do PostgreSQL no `docker-compose.yml`.

## Stack obrigatória

A implementação deve utilizar:

* Node.js
* Express
* TypeScript
* PostgreSQL
* Docker
* Docker Compose

## Objetivo

Construir uma API REST com PostgreSQL, Dockerfile e Docker Compose.

O foco principal deste desafio é criar um ambiente local reproduzível.

Ao final, outra pessoa deve conseguir clonar o repositório, seguir o README e subir a API com o banco usando Docker Compose.

## Implementação obrigatória

A aplicação deve expor rotas para:

* cadastrar empresas
* cadastrar vagas
* cadastrar candidatos
* cadastrar perfil de candidato
* inscrever candidatos em vagas
* listar vagas
* listar candidatos
* listar inscrições

Rotas mínimas esperadas:

* `POST /companies`

* `GET /companies`

* `POST /jobs`

* `GET /jobs`

* `GET /jobs/:id`

* `POST /candidates`

* `GET /candidates`

* `GET /candidates/:id`

* `POST /candidates/:id/profile`

* `GET /candidates/:id/profile`

* `POST /applications`

* `GET /applications`

* `GET /jobs/:id/applications`

* `GET /candidates/:id/applications`

Você pode adicionar outras rotas se achar necessário.

## Estrutura obrigatória

A aplicação deve trabalhar com, no mínimo, as seguintes entidades:

### Company

Representa uma empresa que divulga vagas.

Campos mínimos:

* `id`
* `name`
* `description`

O campo `id` deve ser a chave primária da tabela.

### Job

Representa uma vaga divulgada por uma empresa.

Campos mínimos:

* `id`
* `companyId`
* `title`
* `location`
* `isOpen`

O campo `id` deve ser a chave primária da tabela.

O campo `companyId` deve ser uma chave estrangeira referenciando `companies.id`.

### Candidate

Representa uma pessoa candidata.

Campos mínimos:

* `id`
* `name`
* `email`

O campo `id` deve ser a chave primária da tabela.

### CandidateProfile

Representa o perfil complementar de um candidato.

Campos mínimos:

* `id`
* `candidateId`
* `bio`
* `linkedin`
* `portfolio`

O campo `id` deve ser a chave primária da tabela.

O campo `candidateId` deve ser uma chave estrangeira referenciando `candidates.id`.

O campo `candidateId` também deve ter restrição de unicidade para garantir que cada candidato tenha, no máximo, um perfil.

### Application

Representa a inscrição de um candidato em uma vaga.

Campos mínimos:

* `id`
* `candidateId`
* `jobId`
* `createdAt`

O campo `id` deve ser a chave primária da tabela.

O campo `candidateId` deve ser uma chave estrangeira referenciando `candidates.id`.

O campo `jobId` deve ser uma chave estrangeira referenciando `jobs.id`.

A combinação entre `candidateId` e `jobId` deve ser única para evitar inscrições duplicadas.

## Relacionamentos obrigatórios

A modelagem deve manter os três tipos de relacionamento trabalhados no desafio anterior:

### 1 para 1

Um candidato deve ter, no máximo, um perfil.

Exemplo:

* `candidates`
* `candidate_profiles`

A tabela `candidate_profiles` deve ter uma chave estrangeira para `candidates`.

O relacionamento 1-1 deve ser garantido com uma restrição de unicidade em `candidate_profiles.candidateId`.

### 1 para muitos

Uma empresa pode ter várias vagas.

Exemplo:

* `companies`
* `jobs`

A tabela `jobs` deve ter uma chave estrangeira para `companies`.

Cada vaga pertence a uma empresa.

### Muitos para muitos

Um candidato pode se inscrever em várias vagas.
Uma vaga pode receber inscrições de vários candidatos.

Exemplo:

* `candidates`
* `jobs`
* `applications`

A tabela `applications` deve funcionar como tabela intermediária entre candidatos e vagas.

Ela deve ter:

* uma chave estrangeira para `candidates`
* uma chave estrangeira para `jobs`
* uma restrição de unicidade para a combinação entre candidato e vaga

A inscrição deve referenciar o candidato, não o perfil do candidato.

O perfil é uma informação complementar do candidato. A inscrição representa a relação entre uma pessoa candidata e uma vaga.

## Banco de dados

Os dados devem ser persistidos em **PostgreSQL**.

O banco deve rodar em container usando Docker Compose.

O serviço do PostgreSQL pode usar a imagem oficial do Postgres.

O PostgreSQL deve ter volume configurado para persistência dos dados.

A aplicação deve se conectar ao banco usando variáveis de ambiente.

O repositório deve incluir um arquivo `.env.example` com as variáveis necessárias para executar o projeto.

A imagem oficial do Postgres usa variáveis de ambiente para configuração inicial, como usuário, senha e nome do banco. O `POSTGRES_PASSWORD` é uma variável importante nesse processo. ([Docker Hub][2])

Exemplo de variáveis esperadas:

* `PORT`
* `DATABASE_URL`

ou, se preferir variáveis separadas:

* `DB_HOST`
* `DB_PORT`
* `DB_USER`
* `DB_PASSWORD`
* `DB_NAME`

A escolha do formato fica livre, desde que esteja documentada.

## Dockerfile

O projeto deve incluir um `Dockerfile` para a API.

O Dockerfile é o arquivo que descreve como construir a imagem da aplicação. Ele contém instruções para montar o ambiente da API dentro de um container. A documentação oficial define Dockerfile como um arquivo de texto com instruções para construir uma imagem a partir do código-fonte. ([Docker Documentation][3])

O Dockerfile deve cobrir, no mínimo:

* imagem base do Node.js
* definição do diretório de trabalho
* cópia dos arquivos necessários
* instalação de dependências
* build da aplicação TypeScript
* comando para iniciar a API

A API deve conseguir rodar em container sem depender do Node instalado diretamente na máquina da pessoa avaliadora.

## Docker Compose

O projeto deve incluir um arquivo `docker-compose.yml`.

Esse arquivo deve subir, no mínimo:

* um serviço para a API
* um serviço para o PostgreSQL

O serviço da API deve usar o Dockerfile do projeto.

O serviço do PostgreSQL pode usar a imagem oficial do Postgres.

O Compose deve configurar:

* build da API
* imagem do PostgreSQL
* portas necessárias
* variáveis de ambiente
* volume para persistência do banco
* conexão entre API e banco

O projeto deve conseguir subir com um comando semelhante a:

docker compose up --build

ou:

docker compose up -d --build

A forma exata pode variar, mas precisa estar documentada no README da solução.

## ORM e acesso a dados

Neste desafio, é permitido usar ORM ou query builder.

Exemplos permitidos:

* Prisma
* Drizzle
* TypeORM
* Sequelize
* Knex

Também é permitido escrever SQL manualmente.

A escolha da ferramenta é livre, desde que a aplicação funcione corretamente e a estrutura do banco esteja clara.

Se usar ORM, documente os comandos necessários para criar tabelas, rodar migrations, gerar cliente ou aplicar schema.

Se usar SQL manual, documente como a estrutura do banco é criada.

## Consultas com JOIN

A API deve continuar retornando dados relacionados.

Use `JOIN` ou o recurso equivalente da ferramenta escolhida para consultar informações relacionadas.

Exemplos de uso esperado:

* buscar uma vaga junto com dados da empresa
* listar inscrições de uma vaga com dados dos candidatos
* listar inscrições de um candidato com dados das vagas

Pelo menos uma rota que retorna dados relacionados deve demonstrar consulta combinando informações de tabelas diferentes.

## Regras de negócio obrigatórias

Para aprovação no desafio:

* não permitir vaga sem empresa válida
* não permitir perfil para candidato inexistente
* não permitir mais de um perfil por candidato
* não permitir inscrição de candidato inexistente
* não permitir inscrição em vaga inexistente
* não permitir inscrição duplicada do mesmo candidato na mesma vaga
* não permitir inscrição em vaga fechada
* validar os dados recebidos nas rotas
* retornar HTTP status codes coerentes para cada situação

## Requisitos obrigatórios

Para aprovação no desafio:

* Utilizar Node.js + Express + TypeScript
* Utilizar PostgreSQL
* Incluir `Dockerfile` para a API
* Incluir `docker-compose.yml`
* Subir API e PostgreSQL com Docker Compose
* A API deve se conectar ao PostgreSQL dentro da rede do Compose
* Incluir `.env.example` no repositório
* Persistir os dados no PostgreSQL
* Configurar volume para persistência dos dados do PostgreSQL
* Definir primary keys nas tabelas
* Definir foreign keys reais nos relacionamentos
* Usar constraints de unicidade onde necessário
* Implementar os relacionamentos 1-1, 1-N e N-N
* Implementar as rotas mínimas do desafio
* Retornar dados relacionados em pelo menos uma rota da API
* Validar os dados recebidos
* Retornar HTTP status codes coerentes
* Documentar como configurar as variáveis de ambiente
* Documentar como subir a aplicação com Docker Compose
* Documentar como criar a estrutura do banco
* O projeto deve compilar (`npm run build`)
* O projeto deve passar na verificação de tipos (`npm run type-check`)

## Documentação esperada

O README da solução deve explicar como inicializar o projeto do zero.

A documentação deve incluir:

* quais variáveis de ambiente são necessárias
* como subir a API e o PostgreSQL com Docker Compose
* como criar as tabelas ou rodar migrations
* como verificar se a API conectou corretamente ao banco
* quais rotas estão disponíveis para testar
* quais comandos devem ser usados antes de enviar a solução

Se o projeto usar ORM, inclua os comandos necessários para preparar o banco.

Se o projeto usar SQL manual, explique como a estrutura do banco é criada.

A pessoa avaliadora deve conseguir rodar o projeto seguindo apenas o README.

## Melhorias opcionais

Os itens abaixo não são obrigatórios, mas aumentam a qualidade da solução:

* script de seed
* migrations organizadas
* paginação
* filtro de vagas abertas
* busca por título da vaga
* busca por empresa
* status da inscrição
* rota para cancelar inscrição
* middleware de erro
* validação com Zod
* documentação dos endpoints
* coleção do Insomnia ou Postman
* configuração para desenvolvimento local com hot reload no container
* uso de `.dockerignore`
* Dockerfile com build em múltiplos estágios

## Restrições

Neste desafio, não utilizar:

* SQLite como banco principal
* banco instalado diretamente na máquina sem Docker
* API rodando apenas no host local
* autenticação
* NestJS
* serviços externos obrigatórios para rodar o projeto

## Como desenvolver e entregar

### 1. Faça um fork do repositório

Clique em **Fork** no topo desta página para criar uma cópia do repositório na sua conta do GitHub.

Depois clone o seu fork:

`git clone https://github.com/seu-usuario/nome-do-repo.git`
`cd nome-do-repo`

### 2. Configure o projeto

Crie seu arquivo `.env` com base no `.env.example`.

Confira no README da solução quais variáveis precisam ser preenchidas.

### 3. Suba a aplicação com Docker Compose

Suba a API e o PostgreSQL com Docker Compose.

Exemplo:

`docker compose up --build`

ou:

`docker compose up -d --build`

Verifique se os containers estão rodando:

`docker compose ps`

Se o projeto usar migrations, rode o comando necessário para criar as tabelas.

Se o projeto usar SQL manual, siga as instruções documentadas na solução para criar a estrutura do banco.

### 4. Desenvolva a API

Implemente a API seguindo os requisitos do desafio.

A aplicação deve permitir:

* cadastrar empresas
* cadastrar vagas
* cadastrar candidatos
* cadastrar perfis
* inscrever candidatos em vagas
* consultar dados relacionados

Antes de enviar, verifique os tipos:

npm run type-check

E confirme que o projeto compila:

npm run build

Se esses comandos precisarem ser executados dentro do container, documente isso claramente.

### 5. Envie sua solução

Abra um Pull Request do seu fork para este repositório.

No PR, descreva brevemente o que foi implementado.

Inclua também informações relevantes sobre:

* como o Dockerfile foi configurado
* como o Docker Compose foi configurado
* como a API se conecta ao PostgreSQL
* qual ferramenta de acesso a dados foi usada
* como criar tabelas ou rodar migrations
* como inicializar o projeto do zero
* quais melhorias opcionais foram adicionadas

Após o envio, sua solução será revisada. Feedback poderá ser fornecido antes da aprovação.
