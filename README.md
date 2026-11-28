# ResponAI API

NestJS backend for the ResponAI messaging app. It serves REST and Socket.IO on port **3001**, stores chat data in Postgres through TypeORM, and stores message embeddings in a second Postgres database with [pgvector](https://github.com/pgvector/pgvector).

The frontend is [ai-chat-next](https://github.com/Genie-Technologies/ai-chat-next). In local development it calls this API at `http://localhost:3001`.

## Prerequisites

- Node.js **18** (the Dockerfile uses `node:18.17.0`)
- npm
- Docker, for the two local Postgres containers

## Run locally

Start the databases, add a `.env` file, then start the API in watch mode.

### 1. Start Postgres

From this repo:

```bash
docker compose up -d
```

`docker-compose.yml` starts two databases. Both use user `postgres` and password `postgres`.

| Service | Image | Host port | Database |
| --- | --- | --- | --- |
| `postgres` | `postgres` | `5433` | `postgres` |
| `vectordb` | `ankane/pgvector` | `5434` | `chatvectordb` |

On first start, `vectordb` runs `vectordbinit.sql`, which enables the `vector` extension and creates the embeddings `messages` table.

Connect from the host with the published ports (`5433` and `5434`). Port `5432` is only the port inside each container.

### 2. Create `.env`

`.env` is gitignored. The API loads it from the repo root and exits on startup if any required variable is missing.

```bash
MODE=DEV
PORT=3001

POSTGRES_HOST=localhost
POSTGRES_PORT=5433
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres
POSTGRES_DATABASE=postgres

VECTOR_POSTGRES_HOST=localhost
VECTOR_POSTGRES_PORT=5434
VECTOR_POSTGRES_USER=postgres
VECTOR_POSTGRES_PASSWORD=postgres
VECTOR_POSTGRES_DATABASE=chatvectordb

OPENAI_API_KEY=
AUTH0_ISSUER_URL=
AUTH0_AUDIENCE=
```

`MODE=DEV` is required for these local databases. In that mode TypeORM syncs the main database schema from the entities and connects without SSL. Any other value, including an unset `MODE`, turns SSL on and schema sync off.

| Variable | Used for |
| --- | --- |
| `POSTGRES_*` | Users, threads, participants, and messages |
| `VECTOR_POSTGRES_*` | Embedding search (`name: vectordbConnection`) |
| `OPENAI_API_KEY` | `/ai/chat` and the embedding endpoints |
| `AUTH0_ISSUER_URL` | JWT issuer. Include the trailing slash Auth0 puts on issuer strings, for example `https://YOUR_TENANT.auth0.com/` |
| `AUTH0_AUDIENCE` | Auth0 API identifier. Use the same value as `AUTH0_AUDIENCE` in the frontend |
| `PORT` | Listen port. Defaults to `3001` when unset |

### 3. Start the API

```bash
npm install
npm run dev
```

`npm run dev` is `nest start --watch`. The process listens on [http://localhost:3001](http://localhost:3001).

```bash
curl http://localhost:3001
```

A running API responds with `Hello World!`.

Optional sample users, threads, and messages:

```bash
npm run seed
```

## Run the frontend against this API

Clone [ai-chat-next](https://github.com/Genie-Technologies/ai-chat-next) next to this repo, then from that directory:

```bash
cp .env.example .env.local
npm install
npm run dev
```

The app is at [http://localhost:3000](http://localhost:3000). Its `next.config.js` sets `NEXT_PUBLIC_API_URL` to `http://localhost:3001` outside production, and to `https://aichatapi.lebroncode.com` in production. CORS on this API is open, so the Next app can call it directly.

`.env.example` in the frontend only lists OpenAI settings. Add the Auth0 and Firebase values the app reads before using login or image upload:

```bash
OPENAI_API_KEY=
OPENAI_API_ORG=
AI_PROMPT=
AI_TEMP=0.7
AI_MAX_TOKENS=100

AUTH0_SECRET=
AUTH0_BASE_URL=http://localhost:3000
AUTH0_ISSUER_BASE_URL=https://YOUR_TENANT.auth0.com
AUTH0_CLIENT_ID=
AUTH0_CLIENT_SECRET=
AUTH0_AUDIENCE=

FIREBASE_API_KEY=
FIREBASE_AUTH_DOMAIN=
FIREBASE_PROJECT_ID=
FIREBASE_STORAGE_BUCKET=
FIREBASE_MESSAGING_SENDER_ID=
FIREBASE_APP_ID=
FIREBASE_MEASUREMENT_ID=
```

In the Auth0 application, allow `http://localhost:3000` as a callback, logout URL, and web origin. The callback URL is `http://localhost:3000/api/auth/callback`.

Chat, threads, users, and the `/ws-chat` socket go to this API. The frontend also has its own Next.js route at `pages/api/chat.ts`, which calls OpenAI from the Next server.

## Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Watch mode. Use this locally |
| `npm run start` | Start once, no watch |
| `npm run start:debug` | Watch mode with the Node inspector |
| `npm run build` | Compile to `dist/` |
| `npm run start:prod` | Run `node dist/main` |
| `npm run seed` | Insert sample users, threads, and messages |
| `npm run test` | Unit tests |
| `npm run test:e2e` | End-to-end tests |
| `npm run test:cov` | Unit tests with coverage |
| `npm run migration:generate` | Generate a TypeORM migration from the built data source |
| `npm run migration:run` | Run migrations |
| `npm run migration:revert` | Revert the last migration |

## Deployment

The image is built from the repo `Dockerfile` (`node:18.17.0-alpine`) and exposes port **3001**. `deploy/docker-compose.yaml` runs that image as `chat-ai-backend` on an external Docker network named `caddy`, and Caddy terminates HTTPS for `aichatapi.lebroncode.com`.

The GitHub Action in `.github/workflows/main_responai-api.yml` builds on Node 18 and deploys to the Azure App Service `responai-api` on pushes to `main`.

Set `MODE` to a value other than `DEV` in deployed environments so the API uses SSL and does not sync the schema on boot. Supply the same environment variables as local development, with hosted Postgres endpoints. The vector database needs the `vector` extension.

## Authors

- [Shagun Mistry](https://twitter.com/mistry_shagun)
- [Alex LeBron](https://twitter.com/lebron_tech)
- [Sarim Khan](https://twitter.com/sarim_khan5)
