# Docker Compose Tutorial

# From Single Container to Multi-Container Orchestration

---

## 1. Introduction

So far, we successfully built:

- Flask Microservices
- Docker Images
- Docker Containers

We created:

- auth-service
- product-service
- order-service

and manually started containers one by one using:

```bash
docker run
```

Now the next challenge is:

**How do we manage multiple containers together?**

This is where **Docker Compose** comes into picture.

---

## 2. What is Docker Compose?

### Definition

Docker Compose is a tool used to **define and run multiple Docker containers together**.

Instead of running containers manually one by one:

```bash
docker run ...
docker run ...
docker run ...
```

we define all services in a single YAML file:

```
docker-compose.yml
```

and start everything using:

```bash
docker compose up
```

---

## 3. Why Docker Compose?

Imagine a real application. It may contain:

| Component   | Container         |
| ----------- | ----------------- |
| Frontend    | React/Nginx       |
| Backend API | Flask/Spring Boot |
| Database    | MySQL/PostgreSQL  |
| Cache       | Redis             |
| Messaging   | RabbitMQ          |

Running everything manually becomes difficult. Docker Compose simplifies this.

---

## 4. Core Purpose of Docker Compose

Docker Compose helps us:

- run multiple containers together
- manage networking
- manage ports
- define dependencies
- simplify local development
- create reproducible environments

---

## 5. Real-World Analogy

### Without Docker Compose

Starting auth-service, product-service, and order-service manually is like:

```
Starting fan, AC, TV, and lights individually every time.
```

### With Docker Compose

One command:

```bash
docker compose up
```

starts everything together. Like **one master switch**.

---

## 6. Docker Compose Architecture

### Traditional Manual Flow

```
docker run auth-service
docker run product-service
docker run order-service
```

### Docker Compose Flow

```
docker-compose.yml
       ↓
docker compose up
       ↓
All containers start together
```

---

## 7. Important Concepts

| Component          | Meaning                         |
| ------------------ | ------------------------------- |
| docker-compose.yml | Multi-container definition file |
| service            | Individual container definition |
| build              | Dockerfile location             |
| ports              | Port mapping                    |
| container_name     | Runtime container name          |

---

## 8. When to Use Docker Compose?

Docker Compose is BEST for:

- local development
- developer environments
- testing environments
- learning microservices
- multi-container applications
- local orchestration

---

## 9. When NOT to Use Docker Compose?

Docker Compose is NOT ideal for:

- enterprise production clusters
- large-scale orchestration
- auto-scaling
- self-healing environments
- high-availability deployments

For these, **Kubernetes** is preferred.

---

## 10. Docker Compose vs Kubernetes

| Feature            | Docker Compose     | Kubernetes   |
| ------------------ | ------------------ | ------------ |
| Scope              | Local machine      | Production clusters |
| Complexity         | Simple             | Advanced     |
| Scaling            | Limited            | Powerful     |
| Self-healing       | No                 | Yes          |
| Load balancing     | Basic              | Advanced     |
| Enterprise-ready   | Limited            | YES          |
| Learning difficulty| Easy               | Higher       |

---

## 11. Simple Learning Progression

```
Application
   ↓
Docker
   ↓
Docker Compose
   ↓
Kubernetes
   ↓
Cloud Deployment
```

---

## 12. Our Current Microservice Architecture

| Service         | Port |
| --------------- | ---- |
| auth-service    | 5001 |
| product-service | 5002 |
| order-service   | 5003 |

Initially, we manually started containers using `docker run`. Now we want **orchestration**.

---

## 13. Why We Used Docker Compose Here

Because managing multiple services manually becomes difficult. We wanted:

- one YAML file
- one startup command
- centralized management
- simplified orchestration

So we created `docker-compose.yml`.

---

## 14. Our docker-compose.yml File

```yaml
services:

  auth-service:
    build: ./auth-service
    container_name: auth-container
    ports:
      - "5001:5001"

  product-service:
    build: ./product-service
    container_name: product-container
    ports:
      - "5002:5002"

  order-service:
    build: ./order-service
    container_name: order-container
    ports:
      - "5003:5003"
```

---

## 15. Understanding This YAML

### auth-service

```yaml
auth-service:
```

Logical service name.

### build

```yaml
build: ./auth-service
```

Docker Compose looks for a `Dockerfile` inside `./auth-service`.

### container_name

```yaml
container_name: auth-container
```

Defines the runtime container name.

### ports

```yaml
ports:
  - "5001:5001"
```

Maps: `Laptop Port → Container Port`

---

## 16. Running Docker Compose

### Start All Services

```bash
docker compose up -d
```

### What Happens Internally?

Docker Compose:

- builds images
- creates containers
- configures networking
- starts all services

automatically.

---

## 17. Verify Running Containers

```bash
docker ps
```

Expected:

- auth-container
- product-container
- order-container

---

## 18. Testing Services

### Auth Service

```
http://localhost:5001/login
```

### Product Service

```
http://localhost:5002/products
```

### Order Service

```
http://localhost:5003/orders
```

---

## 19. Important DevOps Understanding

Docker Compose is **Local Container Orchestration**. It teaches:

- service management
- networking
- orchestration mindset
- YAML configuration

These concepts directly help in learning Kubernetes later.

---

## 20. Conceptual Transition

| Tool           | Purpose                                  |
| -------------- | ---------------------------------------- |
| Docker         | Run one container                        |
| Docker Compose | Run multiple containers together         |
| Kubernetes     | Manage containers at enterprise scale    |

---

## 21. Real Industry Workflow

```
Developer Laptop
       ↓
Docker Compose
       ↓
Local Testing
       ↓
GitHub Push
       ↓
CI/CD Pipeline
       ↓
Kubernetes
       ↓
Production Cloud
```

This is extremely common in modern DevOps environments.

---

## 22. Final Understanding

Today we transformed **Independent Microservices** into a **Multi-Container Local Platform** using **Docker Compose**.

This is a foundational step toward:

- Kubernetes
- EKS
- CI/CD
- Cloud-native engineering
- Platform engineering

and represents a major milestone in modern DevOps learning.
