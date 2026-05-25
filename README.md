# Simple Bank

Simple Bank is a production-style backend project written in Go. It models a small banking service where users can register, log in, create accounts, list their accounts, and transfer money between accounts safely.

The project is useful for learning and demonstrating backend engineering because it includes real backend concerns: PostgreSQL schema design, database migrations, SQL code generation, transaction safety, authentication, REST APIs, gRPC APIs, background jobs, Redis queues, email verification, Docker, CI, and Kubernetes deployment manifests.

## What The Project Does

The application exposes APIs for a simple banking domain:

- User registration and login
- Password hashing with bcrypt
- Access and refresh token based authentication
- Session storage and refresh-token validation
- Account creation and account listing
- Money transfers between accounts
- Transactional balance updates
- Ledger entries for account balance changes
- Email verification using background workers
- REST and gRPC access to selected APIs
- Swagger documentation served by the backend

The most important business feature is the money transfer flow. A transfer creates a transfer record, writes debit and credit entries, and updates both account balances inside a single PostgreSQL transaction. If any step fails, the transaction is rolled back.

## Why This Is A Good Backend Resume Project

Yes, this is useful for a Go/backend resume, especially if you can explain the design decisions clearly.

It shows more than basic CRUD. It demonstrates:

- Go backend service structure
- REST API development with Gin
- gRPC service development with Protocol Buffers
- PostgreSQL schema design
- SQLC generated type-safe database code
- Database migrations
- ACID transactions for money movement
- Deadlock prevention by ordering account updates
- Authentication and authorization
- JWT and PASETO token implementations
- Refresh-token session management
- Background processing with Redis and Asynq
- Email verification workflow
- Unit testing with mocks
- Docker and Docker Compose
- CI with GitHub Actions
- AWS EKS deployment configuration
- Graceful shutdown for HTTP, gRPC, and worker processes

For backend interviews, the strongest talking points are database transactions, token/session security, SQLC, gRPC gateway, background jobs, testing, and deployment.

## Suggested Resume Bullet Points

- Built a Go banking backend with REST and gRPC APIs for user authentication, account management, and money transfers.
- Implemented PostgreSQL transactions for atomic transfers, including ledger entries and balance updates with deadlock-safe ordering.
- Used SQLC and database migrations to maintain type-safe database access and versioned schema changes.
- Added secure authentication with bcrypt password hashing, PASETO/JWT tokens, refresh-token sessions, and role-based authorization.
- Integrated Redis and Asynq for asynchronous email verification tasks.
- Containerized the service with Docker and configured CI/CD workflows for testing and AWS EKS deployment.

## Tech Stack

### Backend

- Go
- Gin for REST APIs
- gRPC and Protocol Buffers
- gRPC Gateway for HTTP-to-gRPC routing
- Zerolog for structured logging
- Viper for configuration

### Database And Storage

- PostgreSQL
- SQLC for generated query code
- golang-migrate for schema migrations
- pgx PostgreSQL driver

### Authentication And Security

- bcrypt password hashing
- PASETO tokens
- JWT tokens
- Access and refresh token flow
- Session records in PostgreSQL
- Role-based authorization

### Background Processing

- Redis
- Asynq worker queue
- Gmail SMTP email sender

### DevOps

- Docker
- Docker Compose
- GitHub Actions
- AWS ECR
- AWS EKS
- Kubernetes manifests

### Frontend

- Vue 3
- TypeScript
- Vite
- PrimeVue
- Axios

The frontend is small compared to the backend. This repository is primarily valuable as a Go backend project.

## Project Structure

```text
.
├── api/                  # Gin REST handlers, middleware, validators, tests
├── db/
│   ├── migration/        # PostgreSQL migration files
│   ├── query/            # SQL queries used by SQLC
│   ├── sqlc/             # Generated DB code and transaction logic
│   └── mock/             # Mock database store for tests
├── gapi/                 # gRPC handlers, interceptors, authorization
├── proto/                # Protocol Buffer API definitions
├── pb/                   # Generated protobuf and gateway code
├── token/                # JWT and PASETO token implementations
├── worker/               # Redis/Asynq task distributor and processor
├── mail/                 # Email sender implementation
├── util/                 # Config, password, random data, currency helpers
├── val/                  # gRPC validation helpers
├── doc/                  # DB schema, Swagger UI, generated API docs
├── eks/                  # Kubernetes and AWS EKS deployment manifests
├── frontend/             # Vue frontend
├── main.go               # Application entry point
├── Makefile              # Common development commands
├── Dockerfile            # Backend container image
└── docker-compose.yaml   # Local Postgres, Redis, and API setup
```

## Main Backend Features

### User And Auth Flow

Users can register with username, password, full name, and email. Passwords are hashed before storage. Login creates access and refresh tokens, stores a session, and returns token expiration metadata.

Refresh tokens are checked against the stored session before a new access token is issued. The server validates blocked sessions, token mismatches, username mismatches, and expiration.

### Account Flow

Authenticated users can create bank accounts in supported currencies. Account listing is scoped to the authenticated user, so users only see their own accounts.

### Transfer Flow

Transfers are executed in a database transaction:

1. Create a transfer record.
2. Create a negative entry for the source account.
3. Create a positive entry for the destination account.
4. Update both balances.
5. Commit everything together.

If anything fails, none of the changes are committed.

### gRPC And REST

The project contains both Gin REST handlers and gRPC handlers. The main server uses gRPC Gateway so selected gRPC endpoints are also available over HTTP.

Swagger documentation is generated from protobuf annotations and served under:

```text
/swagger/
```

### Background Worker

When a user is created through the gRPC flow, the app can enqueue an email verification task. Redis stores the queue, and Asynq workers process the email task asynchronously.

## API Overview

### Gin REST Endpoints

```text
POST /users
POST /users/login
POST /tokens/renew_access
POST /accounts
GET  /accounts/:id
GET  /accounts?page_id=1&page_size=5
POST /transfers
```

Protected endpoints require an access token.

### gRPC Gateway Endpoints

```text
POST  /v1/create_user
PATCH /v1/update_user
POST  /v1/login_user
GET   /v1/verify_email
```

## Local Setup

### Prerequisites

Install:

- Go
- Docker Desktop
- golang-migrate
- sqlc
- protoc, if regenerating protobuf files
- mockgen, if regenerating mocks

Optional:

- dbdocs
- dbml-cli
- Evans gRPC client

## Run With Docker Compose

The fastest way to start the backend dependencies and API is:

```bash
docker compose up --build
```

This starts:

- PostgreSQL on port `5432`
- Redis
- API server on port `8080`
- gRPC server on port `9090`

The backend automatically runs database migrations on startup.

## Run Manually

Create the Docker network:

```bash
make network
```

Start PostgreSQL:

```bash
make postgres
```

Create the database:

```bash
make createdb
```

Run migrations:

```bash
make migrateup
```

Start Redis:

```bash
make redis
```

Run the backend:

```bash
make server
```

The HTTP server uses:

```text
http://localhost:8080
```

The gRPC server uses:

```text
localhost:9090
```

## Configuration

Configuration is loaded from `app.env` and environment variables.

Important values:

```text
DB_SOURCE=postgresql://root:secret@localhost:5432/simple_bank?sslmode=disable
MIGRATION_URL=file://db/migration
HTTP_SERVER_ADDRESS=0.0.0.0:8080
GRPC_SERVER_ADDRESS=0.0.0.0:9090
REDIS_ADDRESS=0.0.0.0:6379
TOKEN_SYMMETRIC_KEY=12345678901234567890123456789012
ACCESS_TOKEN_DURATION=1m
REFRESH_TOKEN_DURATION=24h
```

Do not use the sample secrets in production. Replace token keys, database credentials, and email credentials before deploying.

## Database

The schema includes:

- `users`
- `accounts`
- `entries`
- `transfers`
- `sessions`
- `verify_emails`

Migrations live in:

```text
db/migration
```

SQLC queries live in:

```text
db/query
```

Generated database code lives in:

```text
db/sqlc
```

Regenerate SQLC code:

```bash
make sqlc
```

Run all migrations:

```bash
make migrateup
```

Rollback all migrations:

```bash
make migratedown
```

## Testing

Run backend tests:

```bash
make test
```

The test suite covers database operations, transactions, REST handlers, gRPC handlers, token creation, password hashing, middleware, and worker-related logic.

Mocks are generated with GoMock:

```bash
make mock
```

## Generate Protobuf Code

After editing files in `proto/`, regenerate protobuf, gRPC gateway, Swagger, and statik assets:

```bash
make proto
```

## Frontend

The frontend is inside `frontend/`.

Install dependencies:

```bash
cd frontend
npm install
```

Run the frontend:

```bash
npm run dev
```

Build the frontend:

```bash
npm run build
```

## Deployment

The repository includes production deployment examples:

- Dockerfile for building a small backend image
- GitHub Actions test workflow
- GitHub Actions deploy workflow
- AWS ECR image push
- AWS Secrets Manager integration
- AWS EKS Kubernetes manifests
- HTTP and gRPC ingress manifests
- cert-manager issuer manifest

Kubernetes files are located in:

```text
eks/
```

## What To Improve Before Showing It Publicly

This is already a strong backend learning project, but to make it more personal and resume-ready, consider adding:

- Your own project name or branding
- A short demo video or screenshots
- Postman or Bruno API collection
- Better sample API requests in the README
- Seed data for local development
- More business rules, such as insufficient balance validation
- Observability improvements, such as metrics and tracing
- A cleaned production configuration without sample credentials
- A short architecture diagram

## Interview Talking Points

Good topics to prepare:

- Why money transfer must use a database transaction
- How the project avoids transfer deadlocks
- Why SQLC was chosen instead of an ORM
- Difference between access tokens and refresh tokens
- How sessions improve refresh-token security
- JWT vs PASETO tradeoffs
- Why email sending is moved to a background worker
- How gRPC Gateway exposes gRPC services over HTTP
- How migrations keep schema changes versioned
- How Docker Compose helps local development
- How GitHub Actions validates changes with PostgreSQL in CI

## Credit

This project is based on the Simple Bank backend from the Tech School Backend Master Class. This README has been rewritten to describe the repository as a backend portfolio project and to make the project easier to understand for learning, interviews, and resume preparation.
