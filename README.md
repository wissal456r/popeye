---
subtitle: Poll application
author: Victor TRENCIC
version: 0.2.0
---

# POPEYE

## Project Description

POPEYE is a Docker-based voting application.
Users can vote on one website and watch the results
update in real time on another website.

## Architecture

The application consists of five services:

- Poll: Python Flask voting application.
- Redis: temporary vote storage.
- Worker: Java application that processes votes.
- PostgreSQL: persistent database.
- Result: Node.js application displaying results.

```text
Poll --> Redis --> Worker --> PostgreSQL <-- Result
```

## Technologies

- Docker
- Docker Compose
- Python 3.14
- Java 25
- Maven
- Node.js 24
- Redis 8
- PostgreSQL 18

## Project Structure

```text
poll-application/
├── poll/
│   └── Dockerfile
├── worker/
│   └── Dockerfile
├── result/
│   └── Dockerfile
├── compose.yaml
├── schema.sql
├── .gitignore
└── README.md
```

## Prerequisites

- Docker
- Docker Compose
- OpenSSL

## Password Configuration

Before the first deployment, generate a secure
PostgreSQL password using the following commands:

```bash
printf 'POSTGRES_PASSWORD=%s\n' "$(openssl rand -hex 24)" > .env
chmod 600 .env
```

The password is stored locally in the .env file.

The .env file must never be committed to Git.
It must be excluded using .gitignore.

Keep the existing password for subsequent deployments.

## Environment Variables

### Poll

| Variable | Value |
|---|---|
| REDIS_HOST | redis |

### Worker

| Variable | Value |
|---|---|
| REDIS_HOST | redis |
| POSTGRES_HOST | postgres |
| POSTGRES_PORT | 5432 |
| POSTGRES_DB | votes |
| POSTGRES_USER | popeye |
| POSTGRES_PASSWORD | Defined in .env |

### Result

| Variable | Value |
|---|---|
| POSTGRES_HOST | postgres |
| POSTGRES_PORT | 5432 |
| POSTGRES_DB | votes |
| POSTGRES_USER | popeye |
| POSTGRES_PASSWORD | Defined in .env |

## Build the Docker Images

Build the images without using the cache:

```bash
docker compose build --no-cache
```

## Start the Application

```bash
docker compose up -d
```

## Access the Application

- Poll: http://localhost:8080
- Result: http://localhost:8081

## Check Running Containers

```bash
docker compose ps
```

## Health Checks

Check Poll:

```bash
curl http://localhost:8080/healthz
curl http://localhost:8080/readyz
```

Check Result:

```bash
curl http://localhost:8081/healthz
curl http://localhost:8081/readyz
```

## Check Worker Logs

```bash
docker compose logs worker
```

## Check Database

```bash
docker compose exec postgres psql -U popeye -d votes -c "SELECT * FROM votes;"
```

## Data Persistence

PostgreSQL uses a named Docker volume called
postgres-data to preserve votes when containers
are stopped or recreated.

The schema.sql file initializes the votes table
when the database is created for the first time.

## Security

- PostgreSQL uses a randomly generated password.
- Passwords are not hardcoded in Dockerfiles.
- The .env file is excluded from Git.
- Redis and PostgreSQL ports are not published
  to the host.
- Worker uses a multi-stage Docker build.

## Stop the Application

```bash
docker compose down
```

## Conclusion

The five services communicate through Docker Compose.
Users can submit votes, store them in PostgreSQL,
and view the voting results through the Result website.