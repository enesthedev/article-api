<p align="center">
  <img src=".github/assets/logo.svg" alt="Article API logo" width="160">
</p>

<h1 align="center">article-api</h1>

<p align="center">
  A small article API in TypeScript, built with domain-driven layers and served over HTTP and GraphQL.
</p>

<p align="center">
  <a href="#features">Features</a> ·
  <a href="#tech-stack">Tech stack</a> ·
  <a href="#getting-started">Getting started</a> ·
  <a href="#api">API</a> ·
  <a href="#project-structure">Project structure</a>
</p>

article-api stores articles (title, content, active flag) in PostgreSQL. New articles are created through a REST endpoint, and the article list is read through GraphQL. Both run on one Express server.

## Features

- **Create articles over HTTP.** `POST /article` validates the request body and saves the article.
- **List articles over GraphQL.** An Apollo Server endpoint at `/graphql` exposes an `articles` query.
- **Request validation.** Title and content are required strings, and the title is at most 255 characters. Invalid requests get a `422` response with the list of errors.
- **Layered design.** Domain, application, infrastructure and transport code live in separate folders, wired together with InversifyJS dependency injection.

## Tech stack

| Area | Used |
|---|---|
| Language | TypeScript, run with `tsx` |
| HTTP | Express, `inversify-express-utils`, `express-validator` |
| GraphQL | Apollo Server 4, Nexus (code-first schema) |
| Database | PostgreSQL through Prisma |
| Dependency injection | InversifyJS |
| Code style | ESLint (Airbnb TypeScript config), Prettier |

## Getting started

You need Node.js and a PostgreSQL database.

1. Install dependencies:

   ```bash
   npm install
   ```

2. Copy `.env.example` to `.env` and set the database connection string:

   ```bash
   DATABASE_URL="<connection-string>"
   ```

3. Apply the migrations and generate the Prisma client. The Prisma schema is not in the default location, so pass its path:

   ```bash
   npx prisma migrate deploy --schema src/infrastructure/database/prisma/schema.prisma
   npx prisma generate --schema src/infrastructure/database/prisma/schema.prisma
   ```

4. Start the server on `http://localhost:3000`:

   ```bash
   npm start        # run once
   npm run watch    # restart on file changes
   ```

There is no test suite yet: `npm test` only prints an error.

## API

### `POST /article`

Creates an article and returns it as JSON.

```bash
curl -X POST http://localhost:3000/article \
  -H "Content-Type: application/json" \
  -d '{"title": "Hello", "content": "First article"}'
```

Titles are unique in the database.

### `POST /graphql`

```graphql
query {
  articles {
    id
    title
    content
    active
  }
}
```

The generated schema is in `src/transportation/graphql/schema.graphql`.

## Project structure

```text
src/
├── domain/            Article entity, repository and service interfaces
├── application/       HTTP controller, validation rules, service implementation
├── infrastructure/    Prisma client, schema, migrations, repository implementation
├── transportation/    Express server, validation middleware, GraphQL schema and Apollo setup
├── container.ts       InversifyJS bindings
└── index.ts           Starts the HTTP and GraphQL server
```

Imports use the path aliases from `tsconfig.json`: `@project/*`, `@domain/*`, `@application/*`, `@infrastructure/*` and `@transportation/*`.
