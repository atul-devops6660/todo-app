# Todo App - Multi-Container Docker Compose Project

A simple but production-style multi-container application built with **Docker** and **Docker Compose**.

## Architecture

```
Client → Nginx (Port 80) → Backend (Node.js) → MongoDB
```

| Service   | Technology     | Port  | Purpose                  |
|-----------|----------------|-------|--------------------------|
| nginx     | Nginx Alpine   | 80    | Reverse Proxy            |
| backend   | Node.js + Express | 3000 | REST API                 |
| mongo     | MongoDB 7      | 27017 | Database                 |

## Project Structure

```
todo-docker-compose/
├── backend/
│   ├── Dockerfile
│   ├── package.json
│   ├── server.js
│   └── .dockerignore
├── nginx/
│   └── nginx.conf
├── docker-compose.yml
└── README.md
```

## Prerequisites

- Docker Engine
- Docker Compose (v2 recommended)

## How to Run

```bash
# Clone or navigate to the project folder
cd todo-docker-compose

# Build and start all services in detached mode
docker compose up --build -d

# Check running containers
docker compose ps

# View logs
docker compose logs -f

# View logs of specific service
docker compose logs -f backend
```

## Test the Application

### Health Check
```bash
curl http://localhost/health
```

### Get all Todos
```bash
curl http://localhost/api/todos
```

### Create a Todo
```bash
curl -X POST http://localhost/api/todos \
  -H "Content-Type: application/json" \
  -d '{"title": "Learn Docker Compose"}'
```

### Update a Todo
```bash
curl -X PUT http://localhost/api/todos/<TODO_ID> \
  -H "Content-Type: application/json" \
  -d '{"completed": true}'
```

### Delete a Todo
```bash
curl -X DELETE http://localhost/api/todos/<TODO_ID>
```

## Useful Commands

```bash
# Stop all services
docker compose down

# Stop and remove volumes (clean database)
docker compose down -v

# Rebuild a specific service
docker compose up --build -d backend

# Enter a running container
docker exec -it todo-backend sh
docker exec -it todo-mongo mongosh
```

## Features Included

- Multi-container setup with Docker Compose
- Named volumes for data persistence
- Custom bridge network
- Health checks for services
- Restart policies
- Nginx as reverse proxy
- Environment variables
- Clean separation of concerns

## Next Steps / Stretch Goals

- [ ] Add a simple frontend (HTML + JS or React)
- [ ] Use multi-stage Dockerfile
- [ ] Add MongoDB authentication
- [ ] Add Prometheus + Grafana monitoring
- [ ] Push images to Docker Hub
- [ ] Integrate with CI/CD (GitHub Actions)

---

**Created for DevOps Fresher Portfolio Project**
