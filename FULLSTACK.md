# Full-stack App Deployment Tutorial

## Docker

To use `Docker` in your machine, you need to install a docker engine, for example, [Docker Desktop](https://www.docker.com/products/docker-desktop/).

### Docker vs. Virtual Machine

![Docker vs. VM](images/docker_vs_vm.png)

### Docker Architecture

![Docker Arch](images/docker_arch.png)

### Docker compose

We can use `docker compose [options]` command to manage containers specified by a `docker-compose.yml` or `compose.yml` file in the same folder.

```
# Start containers (together with networks and volumes) in detached mode.
docker compose up -d 

# Start containers (forced recreate all containers)
docker compose up -d --force-recreate

# Stop/remove containers with their networks
docker compose down

# Stop/Remove containers with their networks and volumes. (Careful, you will lose all data in the database.)
docker compose down -v 

# Restart containers.
docker compose restart

# View logs of containers.
docker compose logs -f 

# Run "bash" inside the pf-db container.
docker compose exec pf-db bash 

```

### Useful docker commands

```
# Inspect containers, networks and volumes
docker ps
docker network ls
docker volume ls

# build docker image
docker build -t <docker-image>:<tag> .

# Sign in to DockerHub
docker login

# Cleaning
docker image prune -a
docker builder prune
docker volume prune
docker network prune

```

## Database

Git Repo - https://github.com/fullstack-69/pf-db

- Edits `.env` file
- Starts a `PostgreSQL` container with `docker compose up -d`
- (Optional) Creates `drizzle` ORM client:
  - Installs dependencies - `pnpm install`
  - Creates ORM client - `pnpm db:generate`
- (Optional) Sync (drizzle) database schema with `PostgreSQL` - `pnpm db:push`

## Backend 

Git Repo - https://github.com/fullstack-69/pf-backend 

- Edits `.env` file
- Run a development server
  - `pnpm install`
  - `pnpm run dev`
- Containerization and test
  - Edits `.env.test` file
  - `docker compose --env-file ./.env.test up -d --force-recreate --build`
  - Test some API endpoints

![Backend compose](images/backend-compose.png)
![Backend network](images/backend-network.png)

- Push docker image to DockerHub
  - `docker tag preflight-backend [DOCKERHUB_ACCOUNT]/todo-backend:latest`
  - `docker login` (optional)
  - `docker push [DOCKERHUB_ACCOUNT]/todo-backend`

## Frontend

Git Repo - https://github.com/fullstack-69/pf-frontend

- Edits `.env` file
- Run a development server
  - `pnpm install`
  - `pnpm run dev`

![Frontend norproxy](images/frontend-no-reverseproxy.png)
![Frontend rproxy](images/frontend-reverseproxy.png)

- Containerization and test
  - Edits `.env.test` file
  - `docker compose --env-file ./.env.test up -d --force-recreate --build`

![Frontend container](images/frontend-containerize.png)
![Frontend network](images/frontend-network.png)

- Push docker image to DockerHub
  - `docker tag preflight-frontend [DOCKERHUB_ACCOUNT]/todo-frontend:latest`
  - `docker login` (optional)
  - `docker push [DOCKERHUB_ACCOUNT]/todo-frontend`
