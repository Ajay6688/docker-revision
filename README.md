# Docker Guide for Running a React Application (WSL)

This document explains:

* What problem Docker solves
* Docker core concepts
* How Docker works
* How to run a React application in Docker using WSL
* Docker Compose basics

---

# 1. What Problem Docker Solves

Before Docker, developers often faced the **"Works on my machine"** problem.

Example:

Developer Machine:

* Node 18
* npm 9
* Linux

Production Machine:

* Node 16
* npm 7
* Windows

Result:
Application breaks due to environment differences.

## Traditional Deployment Problems

Deploying an app usually required:

1. Install OS
2. Install runtime (Node, Java, Python)
3. Install dependencies
4. Configure environment variables
5. Configure ports
6. Run the application

Issues:

* Environment mismatch
* Dependency conflicts
* Hard to replicate setups

## Docker Solution

Docker packages everything required to run an application:

Application + Dependencies + Runtime + System Libraries

This package is called a **Docker Image**.

Anyone can run it with:

docker run image-name

Result:
Application behaves the same on every system.

---

# 2. Virtual Machines vs Docker

## Virtual Machines

Architecture:

Hardware
Host OS
Hypervisor
VM OS
Application

VMs include a full operating system, which makes them heavy and slow.

## Docker Containers

Architecture:

Hardware
Host OS
Docker Engine
Containers
Applications

Containers share the host OS kernel.

Benefits:

* Lightweight
* Fast startup
* Portable
* Consistent environments

---

# 3. Core Docker Concepts

## Image

A **read-only template** used to create containers.

Examples:

node:18
nginx
mysql

Images are usually stored in Docker registries.

---

## Container

A **running instance of an image**.

Example:

docker run my-react-app

Container = running application.

---

## Dockerfile

A script that defines how to build a Docker image.

Example:

FROM node:18

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 3000

CMD ["npm", "start"]

---

## Docker Registry

A place where images are stored.

Examples:

* Docker Hub
* AWS ECR
* Google Artifact Registry

Pull images:

docker pull node
docker pull mysql

---

# 4. Docker Architecture

Docker consists of three major components.

## Docker Client

Command line tool used by developers.

Examples:

docker build
docker run
docker ps

---

## Docker Daemon

Background service responsible for:

* Building images
* Running containers
* Managing networks and volumes

---

## Docker Registry

Stores Docker images.

Example:
Docker Hub.

---

# 5. Running a React Application in Docker

## Step 1 — Install Docker

Download and install Docker Desktop.

https://www.docker.com/products/docker-desktop/

Enable **WSL integration** during installation.

Verify installation:

docker --version

---

## Step 2 — Open WSL and Navigate to Project

Example project structure:

react-app
├── package.json
├── src
├── public

Navigate to project folder:

cd react-app

---

## Step 3 — Create Dockerfile

Create a file named:

Dockerfile

Add:

FROM node:18

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 3000

CMD ["npm", "start"]

---

## Step 4 — Create .dockerignore

Create a file:

.dockerignore

Add:

node_modules
build
.git
.gitignore

This prevents unnecessary files from being copied into the image.

---

## Step 5 — Build Docker Image

docker build -t react-docker-app .

Explanation:

-t = tag name
react-docker-app = image name
. = current directory

---

## Step 6 — Run Container

docker run -p 3000:3000 react-docker-app

Explanation:

-p 3000:3000

HostPort : ContainerPort

Open browser:

http://localhost:3000

---

# 6. Development with Hot Reload

Instead of rebuilding the image after every change, mount the project directory.

docker run -p 3000:3000 -v ${PWD}:/app react-docker-app

Now code changes reflect instantly.

---

# 7. Production Dockerfile (Multi-Stage Build)

Example production setup.

Stage 1: Build React application

FROM node:18 AS build

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

RUN npm run build

Stage 2: Serve using Nginx

FROM nginx:alpine

COPY --from=build /app/build /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]

Build:

docker build -t react-prod .

Run:

docker run -p 80:80 react-prod

---

# 8. Useful Docker Commands

List running containers:

docker ps

List images:

docker images

Stop container:

docker stop container_id

Remove container:

docker rm container_id

Remove image:

docker rmi image_id

---

# 9. Docker Compose

Docker Compose allows running **multiple containers together**.

Example services:

* React
* Backend API
* Database

Example docker-compose.yml:

version: "3"

services:

frontend:
build: .
ports:
- "3000:3000"

backend:
image: springboot-app
ports:
- "8080:8080"

db:
image: postgres
environment:
POSTGRES_PASSWORD: password

Run:

docker compose up

---

# 10. Docker Compose File Naming

Default names:

docker-compose.yml
docker-compose.yaml
compose.yml
compose.yaml

Run automatically with:

docker compose up

---

# 11. Custom Compose File Names

You can use custom names.

Example:

react-compose.yml
dev-compose.yml
production.yml

Run with:

docker compose -f react-compose.yml up

---

# 12. Multiple Compose Files

You can have multiple compose files in one directory.

Example:

project
├── docker-compose.yml
├── docker-compose.dev.yml
├── docker-compose.prod.yml

Run development setup:

docker compose -f docker-compose.yml -f docker-compose.dev.yml up

The second file overrides the first.

---

# 13. Typical Real-World Setup

project
├── Dockerfile
├── docker-compose.yml
├── docker-compose.dev.yml
├── docker-compose.prod.yml

Usage:

Development:

docker compose -f docker-compose.yml -f docker-compose.dev.yml up

Production:

docker compose -f docker-compose.yml -f docker-compose.prod.yml up

---

# 14. Typical Container Architecture

Frontend Container (React)

Backend Container (Spring Boot)

Database Container (PostgreSQL)

Cache (Redis)

Streaming (Kafka)

These are often orchestrated using:

Docker Compose or Kubernetes.

---

# Summary

Docker helps solve environment inconsistency by packaging applications with all required dependencies.

Key Components:

Dockerfile → Defines how to build an image
Image → Blueprint of an application
Container → Running instance of the image
Docker Compose → Run multiple services together

Docker enables consistent development, testing, and production environments.
