# Docker: Comprehensive Guide

## 1. Overview

Docker is a containerization platform that packages applications with all dependencies into standardized units (containers). Created by Solomon Hykes in 2013, it revolutionized deployment and DevOps.

**Key Facts:**
- Container-based (not virtual machines)
- Write Once, Run Anywhere (WORA)
- Industry standard for microservices
- ~20M developers using Docker

---

## 2. Core Concepts

### 2.1 Images vs. Containers
```bash
# Image: Template (like a blueprint)
# Container: Running instance of image (like a house built from blueprint)

# Build image
docker build -t myapp:1.0 .

# Run container from image
docker run -d -p 8080:8080 --name myapp-container myapp:1.0

# View images
docker images

# View running containers
docker ps

# View all containers
docker ps -a
```

### 2.2 Dockerfile
```dockerfile
# Base image
FROM python:3.9-slim

# Set working directory
WORKDIR /app

# Copy files
COPY requirements.txt .

# Install dependencies
RUN pip install -r requirements.txt

# Copy application code
COPY . .

# Expose port
EXPOSE 8000

# Health check
HEALTHCHECK --interval=30s --timeout=10s CMD curl -f http://localhost:8000/ || exit 1

# Entry point
ENTRYPOINT ["python", "app.py"]
```

### 2.3 Docker Compose
```yaml
version: '3.8'

services:
  web:
    build: .
    ports:
      - "8000:8000"
    environment:
      - DEBUG=True
      - DATABASE_URL=postgres://db:5432/mydb
    depends_on:
      - db
    volumes:
      - .:/app

  db:
    image: postgres:13
    environment:
      - POSTGRES_PASSWORD=secret
      - POSTGRES_DB=mydb
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

volumes:
  postgres_data:
```

### 2.4 Docker Networking
```bash
# Create custom network
docker network create mynetwork

# Run container on network
docker run --network mynetwork --name web myapp
docker run --network mynetwork --name db postgres

# Containers can ping each other by name
# Inside 'web' container: ping db

# Network types:
# - bridge: Default, isolated network
# - host: Share host network
# - overlay: For Docker Swarm
```

### 2.5 Volumes & Storage
```bash
# Named volume
docker volume create mydata
docker run -v mydata:/data myapp

# Bind mount (host directory)
docker run -v /host/path:/container/path myapp

# Volume inspection
docker volume inspect mydata

# Anonymous volume (auto-created)
docker run -v /data myapp
```

### 2.6 Environment Variables
```dockerfile
# In Dockerfile
ENV NODE_ENV=production
ENV PORT=3000

# Or in docker-compose
environment:
  - NODE_ENV=production
  - PORT=3000

# Or with .env file
env_file:
  - .env
```

---

## 3. Practical Examples

### Example 1: Node.js Application
```dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci --only=production

COPY . .

EXPOSE 3000

CMD ["node", "server.js"]
```

```bash
# Build
docker build -t my-nodejs-app:1.0 .

# Run
docker run -d -p 3000:3000 \
  -e NODE_ENV=production \
  --name nodejs-app \
  my-nodejs-app:1.0

# View logs
docker logs nodejs-app

# Execute command in container
docker exec nodejs-app npm list
```

### Example 2: Multi-stage Build
```dockerfile
# Build stage
FROM node:18 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Production stage (smaller image)
FROM node:18-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/package*.json ./
RUN npm ci --only=production
EXPOSE 3000
CMD ["node", "dist/index.js"]
```

### Example 3: Full Stack Application
```yaml
version: '3.8'

services:
  frontend:
    build: ./frontend
    ports:
      - "3000:3000"
    depends_on:
      - backend

  backend:
    build: ./backend
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql://user:password@db:5432/appdb
    depends_on:
      - db
    restart: unless-stopped

  db:
    image: postgres:14
    environment:
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=password
      - POSTGRES_DB=appdb
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U user"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  postgres_data:
```

---

## 4. Common Commands Cheatsheet

```bash
# Image commands
docker build -t image-name:tag .
docker images
docker rmi image-name:tag

# Container commands
docker run -d -p 8080:8080 --name container-name image-name
docker ps / docker ps -a
docker start/stop/restart container-name
docker rm container-name
docker logs container-name
docker exec -it container-name bash

# Docker Compose
docker-compose up -d
docker-compose down
docker-compose logs -f
docker-compose ps

# Networking
docker network ls
docker network inspect network-name

# Volumes
docker volume ls
docker volume inspect volume-name

# Cleaning up
docker system prune
docker system prune -a  # Also remove unused images
```

---

## 5. Pros & Cons

### ✅ Pros
| Benefit | Details |
|---------|---------|
| **Consistency** | Same environment dev/staging/prod |
| **Isolation** | Dependencies isolated per container |
| **Scalability** | Easy to scale horizontally |
| **Microservices** | Perfect for microservices architecture |
| **CI/CD** | Integrates seamlessly with pipelines |
| **Lightweight** | Minimal overhead vs. VMs |
| **Portability** | Run anywhere (cloud, on-prem, laptop) |

### ❌ Cons
| Limitation | Details |
|-----------|---------|
| **Security** | Containers share host kernel |
| **Performance** | Slight overhead vs. bare metal |
| **Complexity** | Managing many containers is hard |
| **Storage** | Not ideal for large data volumes |
| **GUI Apps** | Difficult to run GUI applications |
| **Learning Curve** | Takes time to master |
| **Logging** | Centralized logging needed |

---

## 6. Alternatives & Comparisons

| Tool | Type | Use Case | Complexity |
|------|------|----------|-----------|
| **Docker** | Container | General purpose, microservices | Medium |
| **Kubernetes** | Orchestration | Production, large scale | High |
| **Podman** | Container | Docker alternative | Medium |
| **LXC** | Container | System containers | Medium |
| **VirtualBox** | VM | Development, full isolation | Low |
| **Vagrant** | VM Management | Dev environment | Medium |

### When to use Docker:
✅ Microservices architecture
✅ Need consistent environments
✅ CI/CD pipelines
✅ Team collaboration

### When NOT to use Docker:
❌ GUI-heavy applications
❌ Real-time systems (latency critical)
❌ Single monolithic application
❌ Learning basic development

---

## 7. Best Practices

```dockerfile
# ✅ GOOD
FROM python:3.9-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["python", "app.py"]

# ❌ BAD
FROM ubuntu:20.04  # Too large base
RUN apt-get update && apt-get install python3 pip  # No cleanup
COPY . /  # Copies to root
RUN pip install  # No requirements file
CMD python3 app.py  # Not executable form
```

---

## 8. Common Interview Questions

### Q1: What's the difference between Docker image and container?
**Answer:** Image is a template (immutable blueprint), container is a running instance of that image.

### Q2: Explain layers in Docker
**Answer:** Each instruction in Dockerfile creates a layer. Layers are cached, enabling efficient rebuilds and storage.

### Q3: What's the purpose of .dockerignore?
**Answer:** It's like .gitignore - excludes files from being copied into the image (reduces size).

### Q4: How do you keep container lightweight?
**Answer:** Use small base images (alpine), remove dependencies after use, use multi-stage builds.

### Q5: What's Docker Compose used for?
**Answer:** Defines multi-container applications, manages orchestration, networking, and volumes.

### Q6: Explain volume vs. bind mount
**Answer:**
- **Volume**: Docker-managed storage (portable, safer)
- **Bind mount**: Host filesystem (direct control, less portable)

### Q7: How do you debug a container?
**Answer:** `docker logs`, `docker exec -it container bash`, `docker inspect`, `docker stats`

### Q8: What's the difference between CMD and ENTRYPOINT?
**Answer:**
- **CMD**: Default command (can be overridden)
- **ENTRYPOINT**: Fixed command (hard to override)

### Q9: How do you optimize Docker builds?
**Answer:** Cache layers, use alpine images, multi-stage builds, order instructions by frequency of change.

### Q10: Explain Docker networking
**Answer:** Containers on same network can communicate by name. Types: bridge (default), host, overlay.

---

## 9. Quick Reference Checklist

- [ ] Understand images vs. containers
- [ ] Write production-ready Dockerfile
- [ ] Use Docker Compose for multi-container apps
- [ ] Manage volumes and storage
- [ ] Configure networking
- [ ] Use environment variables
- [ ] Implement health checks
- [ ] Optimize image size
- [ ] Security best practices
- [ ] CI/CD integration

---

## 10. Resources

- Docker Documentation: https://docs.docker.com/
- Docker Hub: https://hub.docker.com/
- Play with Docker: https://labs.play-with-docker.com/
- Best Practices: https://docs.docker.com/develop/dev-best-practices/

---

**Interview Readiness: 9/10** (Essential for DevOps, Backend)
**Difficulty: Medium** (Easy basics, hard optimization)
**Most Asked In:** DevOps, Backend Engineering, Infrastructure roles
