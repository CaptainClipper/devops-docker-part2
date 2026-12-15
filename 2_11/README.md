# Containerized Development Environment (Exercise 2.11)

## Overview
To avoid installing specific versions of Node.js, PostgreSQL, and Redis directly on the host machine (and to eliminate "works on my machine" issues across environments), I containerized the development stack using Docker Compose (`docker-compose.yaml`).

## What was configured
1. **Application Service (`app`)**:
   - Uses `node:20-alpine` as the runtime environment.
   - Mounts the local project directory (`./:/usr/src/app`) as a bind mount so any code changes made in the host editor trigger automatic hot-reloading inside the container.
   - Uses a named volume (`node_modules:/usr/src/app/node_modules`) to isolate container-built dependencies from the host filesystem.
2. **Database Service (`db`)**:
   - Runs `postgres:18-alpine` with pre-configured development credentials and a named volume (`pgdata`) to persist database state between container restarts.
3. **Cache Service (`redis`)**:
   - Runs `redis:alpine` accessible internally via Docker's DNS (`redis:6379`) without exposing unnecessary ports to the host.

## Usage
Start the entire development stack with a single command:
```bash
docker compose up
