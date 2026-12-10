# 📋 CRUD de Tarefas — NestJS

![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Sequelize](https://img.shields.io/badge/Sequelize-52B0E7?style=for-the-badge&logo=sequelize&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)

## 📖 Sobre o projeto

API REST para gerenciamento de tarefas e usuários, desenvolvida com NestJS e TypeScript. O projeto utiliza PostgreSQL para persistência de dados, Sequelize como ORM e Docker Compose para orquestrar a aplicação, o banco de dados e o pgAdmin.

O objetivo é aplicar conhecimentos de desenvolvimento back-end, arquitetura modular, bancos de dados relacionais, validação de dados e conteinerização de aplicações.

## 🚀 Funcionalidades

- CRUD completo de tarefas e usuários.
- Associação de tarefas a usuários (relacionamento 1:N).
- Listagem de tarefas concluídas, pendentes e sem descrição.
- Paginação e filtragem por status de conclusão.
- Validação de requisições com DTOs e `class-validator`.
- Tratamento de recursos não encontrados.
- Controle de alterações no banco por migrations executadas automaticamente na inicialização.
- Ambiente de desenvolvimento conteinerizado com Docker Compose.
- Persistência de dados com volumes Docker.
- Interface de administração do PostgreSQL com pgAdmin.

## 🛠️ Tecnologias

| Tecnologia | Finalidade |
|---|---|
| NestJS | Framework back-end e arquitetura modular |
| Node.js 22 | Ambiente de execução |
| TypeScript | Tipagem estática |
| PostgreSQL 17 | Banco de dados relacional |
| Sequelize / Sequelize CLI | ORM e gerenciamento de migrations |
| Class Validator / Class Transformer | Validação e transformação de dados |
| Docker / Docker Compose | Conteinerização e orquestração |
| pgAdmin 4 | Administração visual do banco de dados |

## 📂 Estrutura do projeto

```text
crud-tarefas/
├── config/
│   └── config.js
├── migrations/
├── src/
│   ├── tasks/
│   │   ├── dto/
│   │   ├── models/
│   │   ├── tasks.controller.ts
│   │   ├── tasks.service.ts
│   │   └── tasks.module.ts
│   ├── users/
│   │   ├── dto/
│   │   ├── models/
│   │   ├── users.controller.ts
│   │   ├── users.service.ts
│   │   └── users.module.ts
│   ├── app.module.ts
│   └── main.ts
├── .env.example
├── .dockerignore
├── .gitignore
├── .sequelizerc
├── docker-compose.yml
├── Dockerfile
├── package.json
└── README.md
```

A aplicação separa responsabilidades entre **Controllers** (requisições HTTP), **Services** (lógica da aplicação), **Models** (persistência), **DTOs** (contratos e validações) e **Modules** (organização e injeção de dependências).

## 🏗️ Arquitetura Docker

```mermaid
flowchart LR
    C[Cliente HTTP] -->|localhost:8080| A[NestJS :3000]
    A -->|Sequelize| B[(PostgreSQL :5432)]
    U[Navegador] -->|localhost:5050| P[pgAdmin :80]
    P --> B
    B --- V[(dados_postgres)]
    P --- W[(dados_pgadmin)]
```

Os serviços comunicam-se pela rede bridge `rede_app`. O PostgreSQL possui um healthcheck com `pg_isready`, e o NestJS e o pgAdmin aguardam o banco ficar saudável antes de iniciar. O volume `dependencias` armazena `node_modules`, e o código é montado em `/app` para desenvolvimento com atualização automática.

| Serviço | Endereço no host | Porta interna |
|---|---|---|
| NestJS | http://127.0.0.1:8080 | 3000 |
| PostgreSQL | 127.0.0.1:5433 | 5432 |
| pgAdmin | http://127.0.0.1:5050 | 80 |

## ⚙️ Como executar

### 1. Pré-requisitos

- Git
- Docker Engine ou Docker Desktop
- Docker Compose

### 2. Obter o projeto

```bash
git clone https://github.com/virissimo-djedjo/crud-tarefas-tasks-.git crud-tarefas
cd crud-tarefas
```

### 3. Configurar as variáveis de ambiente

O repositório disponibiliza o arquivo `.env.example`, com todas as variáveis necessárias e instruções de configuração, sem as credenciais reais.

```bash
cp .env.example .env
```

No PowerShell, utilize `Copy-Item .env.example .env`.

Edite o `.env` seguindo as instruções do arquivo de exemplo. Dentro da rede Docker, mantenha `DB_HOST=postgres`, `DB_PORT=5432` e `PORT=3000`, conforme a configuração do Compose.

Não publique o `.env`: ele contém credenciais e está incluído no `.gitignore`. O `.env.example` deve permanecer versionado no GitHub.

### 4. Construir e iniciar os containers

```bash
docker compose up -d --build
```

O Docker Compose inicializa o PostgreSQL e aguarda o healthcheck. Na sequência, o container NestJS executa as migrations pendentes e inicia a API. O pgAdmin também é iniciado após o banco ficar saudável.

Não é necessário instalar Node.js ou PostgreSQL localmente nem criar tabelas manualmente.

### 5. Verificar a inicialização

```bash
docker compose ps
docker compose logs -f nestjs
```

Para consultar o estado das migrations (após a inicialização):

```bash
docker compose exec nestjs npx sequelize-cli db:migrate:status
```

As migrations são aplicadas na seguinte ordem:

| Migration | Responsabilidade |
|---|---|
| `20261015000000-create-tasks.js` | Criar a tabela de tarefas |
| `20261016014518-add-description-to-tasks.js` | Adicionar a descrição |
| `20261018034616-create-users.js` | Criar a tabela de usuários |
| `20261019133359-add-user-id-to-task.js` | Associar tarefas a usuários |

O Sequelize registra as migrations executadas na tabela `SequelizeMeta`, evitando reaplicar alterações já registradas.

### 6. Acessar a API

URL base: `http://localhost:8080`

```bash
curl http://localhost:8080/tasks
```

### 7. Configurar o pgAdmin

Acesse http://localhost:5050 e faça login com `PGADMIN_EMAIL` e `PGADMIN_PASSWORD`. Registre um novo servidor com os seguintes dados:

| Campo | Valor |
|---|---|
| Name | CRUD Tarefas |
| Host name/address | postgres |
| Port | 5432 |
| Maintenance database | crud_tarefas (ou DB_NAME) |
| Username | Valor de DB_USER |
| Password | Valor de DB_PASSWORD |

### 8. Parar a aplicação

```bash
docker compose down
```

Os volumes permanecem preservados após esse comando.

## 📡 Endpoints da API

### Tarefas

| Método | Endpoint | Descrição |
|---|---|---|
| GET | `/tasks` | Listar tarefas com paginação |
| GET | `/tasks/:id` | Buscar tarefa por ID |
| POST | `/tasks` | Criar tarefa |
| PATCH | `/tasks/:id` | Atualizar tarefa |
| DELETE | `/tasks/:id` | Excluir tarefa |
| GET | `/tasks/concluidas` | Listar tarefas concluídas |
| GET | `/tasks/pendentes` | Listar tarefas pendentes |
| GET | `/tasks/sem-descricao` | Listar tarefas sem descrição |

Parâmetros opcionais de `GET /tasks`: `page` (padrão 1), `limit` (padrão 5) e `completed` (`true` ou `false`).

```http
GET /tasks?page=1&limit=5&completed=false
```

### Usuários

| Método | Endpoint | Descrição |
|---|---|---|
| GET | `/users` | Listar usuários e suas tarefas |
| GET | `/users/:id` | Buscar usuário por ID |
| POST | `/users` | Cadastrar usuário |
| PATCH | `/users/:id` | Atualizar usuário |
| DELETE | `/users/:id` | Excluir usuário |

## 🧪 Exemplos de requisições

### Criar usuário — POST /users

```json
{
  "name": "Maria Silva",
  "email": "maria@example.com"
}
```

### Criar tarefa — POST /tasks

```json
{
  "title": "Estudar Docker",
  "description": "Praticar Docker Compose",
  "completed": false,
  "userId": 1
}
```

Utilize o ID retornado ao cadastrar o usuário. Apenas `title` é obrigatório na criação de tarefas.

### Concluir tarefa — PATCH /tasks/1

```json
{
  "completed": true
}
```

### Desvincular uma tarefa — PATCH /tasks/1

```json
{
  "userId": null
}
```

Envie os corpos JSON com o cabeçalho `Content-Type: application/json`.

## 🗄️ Modelo de dados

```mermaid
erDiagram
    USERS o|--o{ TASKS : possui
    USERS {
        int id PK
        string name
        string email UK
    }
    TASKS {
        int id PK
        string title
        boolean completed
        string description
        int userId FK
    }
```

Um usuário pode possuir várias tarefas. Uma tarefa pode estar associada a um usuário ou permanecer sem responsável. Ao excluir um usuário, as tarefas são preservadas e a chave estrangeira recebe `NULL` (`ON DELETE SET NULL`).

## 💻 Comandos úteis

| Comando | Descrição |
|---|---|
| `docker compose up -d --build` | Construir e iniciar serviços |
| `docker compose ps` | Consultar status dos containers |
| `docker compose logs -f nestjs` | Acompanhar logs da API |
| `docker compose exec nestjs npm run migrate:up` | Executar migrations pendentes |
| `docker compose exec nestjs npm run migrate:undo` | Reverter a última migration (pode alterar ou remover dados) |
| `docker compose exec nestjs npm run build` | Compilar a aplicação |
| `docker compose down` | Parar e remover containers e rede |

## 📚 Conhecimentos aplicados

- Desenvolvimento de APIs REST e operações CRUD.
- Injeção de dependências e arquitetura modular com NestJS.
- Relacionamentos entre entidades e integridade referencial.
- ORM, migrations, paginação e filtros.
- Redes, volumes, imagens, containers e healthchecks Docker.
- Configuração de ambientes por variáveis de ambiente.

## 🔮 Melhorias futuras

- Implementar autenticação e autorização.
- Documentar a API com Swagger/OpenAPI.
- Adicionar testes automatizados para os endpoints.
- Preparar uma configuração Docker específica para produção.

## 👨‍💻 Autor

**Virissimo Djedjo**

Projeto de estudo e prática de desenvolvimento back-end e conteinerização.
