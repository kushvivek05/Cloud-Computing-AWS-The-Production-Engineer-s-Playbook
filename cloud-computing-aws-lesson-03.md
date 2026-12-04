# Cloud Computing & AWS – The Production Engineer's Playbook

> **CHAPTER 01 · CLOUD COMPUTING FUNDAMENTALS**
>
> # Lesson 03: Virtual Machines, Containers & Docker Fundamentals

In the previous lessons, we covered cloud computing and virtualization. Now we'll understand how developers package applications, isolate their environments, and run them consistently across development, testing, and production servers.

This lesson is particularly important for backend engineers working with PHP, Node.js, MySQL, Redis, and AWS.

![Docker containers, virtual machines, and cloud infrastructure overview](images/docker-containers-vm-overview.png)

## 1. What is a Virtual Machine?

A Virtual Machine (VM) is a software-based computer that behaves like a physical computer.

It has its own:
- Virtual CPU.
- Virtual RAM.
- Virtual storage.
- Virtual network interface.
- Guest operating system.
- Applications and dependencies.

A hypervisor manages the VM and provides access to physical hardware resources.

### Example

Suppose your physical machine runs macOS, but your application requires Ubuntu Linux.

You can create an Ubuntu VM using VirtualBox or VMware.

Inside that VM, you can install:

```bash
sudo apt update
sudo apt install nginx
sudo apt install php
sudo apt install mysql-server
```

You now have an isolated Linux environment running on your Mac.

### VM architecture

```text
Physical Hardware
       |
       v
    Hypervisor
       |
  +----+---------+
  |              |
 VM 1           VM 2
  |              |
Ubuntu         Ubuntu
  |              |
 PHP            Node.js
  |              |
 Nginx          Express
```

Each VM has its own guest operating system.

## 2. What is Containerization?

Containerization is an operating-system-level virtualization technique that allows applications to run inside isolated environments called containers.

A container packages an application along with its required dependencies and configuration.

For example, a PHP application may require:

- PHP 8.3.
- Nginx.
- Composer dependencies.
- PHP extensions.
- Environment configuration.

Instead of manually installing everything on every server, you can package the application environment into a container image.

The container can then run consistently across compatible environments.

![Containerization architecture with multiple isolated containers sharing a host operating system kernel](images/containerization-architecture.png)

### Why do we need containers?

Imagine your PHP application works perfectly on your Mac but fails on your production Ubuntu server.

Possible reasons:

- Different PHP versions.
- Missing PHP extensions.
- Different system libraries.
- Different environment variables.
- Different application dependencies.

This is commonly described as the:

**"It works on my machine" problem.**

Containers help solve this by packaging the application environment into a reproducible image.

### Real-world example

Your application requires:

```text
PHP:       8.3
Nginx:     1.26
MySQL:     8.0
Redis:     7.x
Node.js:   22
```

You can define these dependencies through container images and configuration files.

The same application environment can then be used in:

- Local development.
- Testing.
- Staging.
- Production.

Note that reproducibility also requires controlling image versions, configuration, dependencies, and external services.

## 3. What is Docker?

**Docker** is a platform that helps developers build, package, distribute, and run applications using containers.

Docker simplifies container management.

Instead of manually configuring application environments on every machine, you can create a Docker image and run containers from that image.

### Docker solves several problems

1. Application environment consistency.
2. Dependency management.
3. Application isolation.
4. Faster application deployment.
5. Easier development environment setup.
6. Better portability across compatible infrastructure.

### Example without Docker

A developer joins your team.

You ask them to install:

- PHP.
- Composer.
- MySQL.
- Redis.
- Node.js.
- Nginx.
- Required PHP extensions.

Then they need to configure all these dependencies correctly.

This can take considerable time.

### Example with Docker

You provide a Docker Compose configuration.

The developer executes:

```bash
docker compose up -d
```

Docker creates and starts the configured services.

The developer gets a consistent application environment without manually installing every application dependency on their host operating system.

## 4. Docker Architecture

Docker follows a client-server architecture.

The main components are:

1. Docker Client.
2. Docker Daemon.
3. Docker Images.
4. Docker Containers.
5. Docker Registry.

![Docker client daemon images containers and registry architecture](images/docker-architecture.png)

### 4.1 Docker Client

Docker Client is the command-line interface through which developers interact with Docker.

For example:

```bash
docker run nginx
docker build -t my-app .
docker ps
docker stop container-name
```

When you execute these commands, the Docker CLI communicates with the Docker Engine API.

### 4.2 Docker Daemon

The Docker daemon (`dockerd`) is a background service responsible for managing Docker resources.

It manages:

- Images.
- Containers.
- Networks.
- Volumes.

It receives requests through the Docker Engine API and performs the required operations.

### 4.3 Docker Images

A Docker image is a read-only template used to create containers.

It contains the application environment, dependencies, filesystem layers, and configuration required to start a container.

Example:

```bash
docker pull nginx:latest
```

This downloads the Nginx image from a container registry.

### 4.4 Docker Containers

A container is a runnable instance of an image.

For example:

```bash
docker run -d -p 8080:80 nginx
```

This creates and starts a container from the Nginx image.

You can access Nginx through:

```text
http://localhost:8080
```

### 4.5 Docker Registry

A Docker Registry stores and distributes container images.

Examples:

- Docker Hub.
- Amazon Elastic Container Registry (ECR).
- GitHub Container Registry.

## 5. Docker Image vs Docker Container

This is one of the most important Docker concepts.

Think of a Docker image as a blueprint and a Docker container as an instance created from that blueprint.

![Docker image blueprint compared with running container instances](images/docker-image-vs-container.png)

| Docker Image | Docker Container |
|---|---|
| Template | Running or stopped instance |
| Read-only image layers | Image layers plus writable container layer |
| Used to create containers | Created from an image |
| Can create multiple containers | Represents one container instance |
| Stored in a registry or locally | Managed by Docker Engine |

### Example

Pull an Nginx image:

```bash
docker pull nginx
```

Create two containers from the same image:

```bash
docker run -d --name nginx-1 -p 8081:80 nginx
docker run -d --name nginx-2 -p 8082:80 nginx
```

Now you have two independent containers created from the same image.

Both can run different configurations and have different writable container layers.

**Important:** If you delete a container, its writable container-layer changes are removed. Persistent data should be stored in volumes or other external storage.

## 6. What is a Dockerfile?

A Dockerfile is a text file containing instructions for building a Docker image.

It defines:

- Base image.
- Working directory.
- Dependencies.
- Application files.
- Environment configuration.
- Default startup command.

### Practical example: PHP application

Suppose you have a PHP application and want to run it using PHP-FPM.

Create a file named `Dockerfile`.

```dockerfile
# Select the base image
FROM php:8.3-fpm

# Set working directory
WORKDIR /var/www/html

# Install system dependencies
RUN apt-get update && apt-get install -y \
    git \
    unzip \
    libzip-dev \
    && docker-php-ext-install pdo pdo_mysql zip

# Copy Composer from the official Composer image
COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

# Copy application files
COPY . .

# Install PHP dependencies
RUN composer install --no-dev --optimize-autoloader

# Expose PHP-FPM port inside the container
EXPOSE 9000

# Start PHP-FPM
CMD ["php-fpm"]
```

### Explanation of Dockerfile instructions

| Instruction | Purpose |
|---|---|
| FROM | Defines the base image |
| WORKDIR | Sets the working directory |
| RUN | Executes commands while building the image |
| COPY | Copies files into the image |
| ADD | Copies files and supports additional extraction/URL features |
| ENV | Sets environment variables |
| EXPOSE | Documents the container's listening port |
| CMD | Defines the default command |
| ENTRYPOINT | Defines the main executable |

**Important distinction:**

- `RUN` executes during image building.
- `CMD` executes when a container starts, unless overridden.
- `ENTRYPOINT` defines the container's primary executable.
- `EXPOSE` does not publish a port to the host by itself.

### Build your image

```bash
docker build -t my-php-app:1.0 .
```

### Run your container

```bash
docker run -d \
  --name php-app \
  -p 9000:9000 \
  my-php-app:1.0
```

You now have a PHP-FPM container.

For a complete web application, you would normally also configure an Nginx container to communicate with PHP-FPM.

## 7. Docker Image Layers

Docker images are built using multiple filesystem layers.

Each Dockerfile instruction that changes the filesystem can create an image layer.

![Docker image layers showing base image dependencies and application code](images/docker-image-layers.png)

For example:

```dockerfile
FROM php:8.3-fpm

RUN apt-get update && apt-get install -y \
    libzip-dev

RUN docker-php-ext-install zip

COPY . /var/www/html
```

Conceptually:

```text
Application Code Layer
         |
PHP Extension Layer
         |
System Dependency Layer
         |
Base PHP Image Layer
```

### Why are layers useful?

**1. Reusability**

Multiple images can reuse common base layers.

**2. Storage efficiency**

Docker can share identical image layers locally.

**3. Build caching**

Docker can reuse unchanged build layers to speed up subsequent builds.

**4. Distribution efficiency**

Only missing image layers generally need to be downloaded when pulling an image.

### Production best practice

Place frequently changing application files toward the end of your Dockerfile and stable dependencies earlier.

For example:

```dockerfile
FROM php:8.3-fpm

WORKDIR /var/www/html

COPY composer.json composer.lock ./

RUN composer install \
    --no-dev \
    --no-interaction \
    --optimize-autoloader

COPY . .
```

This allows Docker to reuse the Composer dependency layer when only application source files change.

## 8. Docker Volumes – Persistent Data Storage

By default, data written inside a container's writable layer is tied to that container's lifecycle.

If you remove the container, that data is removed too.

This is a problem when running databases or applications that need persistent files.

Docker Volumes solve this problem.

![Docker named volume retaining database data when a container is recreated](images/docker-volumes-persistence.png)

### Example: MySQL container

```bash
docker volume create mysql_data
```

Run MySQL with the volume:

```bash
docker run -d \
  --name mysql-db \
  -e MYSQL_ROOT_PASSWORD=secret \
  -e MYSQL_DATABASE=app_db \
  -v mysql_data:/var/lib/mysql \
  mysql:8.0
```

Here:

- `mysql_data` is the Docker volume.
- `/var/lib/mysql` is the MySQL data directory inside the container.
- MySQL database files are persisted in the volume.

If the container is removed and recreated using the same volume, its database files can remain available.

### Docker storage options

| Storage type | Description | Typical use |
|---|---|---|
| Container layer | Writable layer belonging to a container | Temporary changes |
| Named volume | Managed by Docker | Persistent database data |
| Bind mount | Maps a host path into a container | Development source code |
| tmpfs | Temporary memory-backed storage | Sensitive or temporary runtime data |

**Production recommendation:** Do not rely on a container's writable layer for persistent application data. Use appropriately backed-up persistent storage.

## 9. Docker Networking

Docker containers need networking to communicate with:

- Other containers.
- The host machine.
- External services.
- The internet.

Docker provides different networking drivers.

![Docker bridge network showing multiple containers communicating through a user-defined network](images/docker-networking.png)

### 9.1 Bridge Network

The default networking driver for containers on a standalone Docker Engine.

Create a network:

```bash
docker network create app-network
```

Run MySQL:

```bash
docker run -d \
  --name mysql-db \
  --network app-network \
  -e MYSQL_ROOT_PASSWORD=secret \
  mysql:8.0
```

Run PHP:

```bash
docker run -d \
  --name php-app \
  --network app-network \
  my-php-app:1.0
```

Containers attached to the same user-defined bridge network can communicate using container names.

For example, the PHP application can connect to:

```text
Host: mysql-db
Port: 3306
```

### 9.2 Host Networking

The container shares the host's network namespace.

```bash
docker run --network host nginx
```

Port publishing options such as `-p` are not applicable in the normal way when using host networking.

### 9.3 None Networking

Disables normal container networking.

```bash
docker run --network none nginx
```

Useful for workloads that do not require network access.

### Important networking terms

| Term | Meaning |
|---|---|
| Container IP | Internal IP assigned to a container |
| Port Mapping | Exposes a container port through a host port |
| Bridge Network | Connects containers on a Docker host |
| Host Network | Uses the host network namespace |
| Network Alias | Additional name for a container on a network |

**Production best practice:** Use dedicated user-defined networks and expose only the ports that need to be accessible.

## 10. Docker Compose – Managing Multiple Containers

Real-world applications rarely consist of a single container.

Consider your PHP application:

- Nginx.
- PHP-FPM.
- MySQL.
- Redis.

Running each service separately with long `docker run` commands becomes difficult to maintain.

Docker Compose allows you to define and manage multi-container applications using a YAML configuration file.

![Docker Compose PHP Nginx MySQL and Redis multi-container architecture](images/docker-compose-architecture.png)

### Example: PHP + Nginx + MySQL + Redis

Project structure:

```text
my-application/
│
├── docker/
│   ├── nginx/
│   │   └── default.conf
│   │
│   └── php/
│       └── Dockerfile
│
├── src/
│
└── compose.yaml
```

Create `compose.yaml`:

```yaml
services:

  app:
    build:
      context: .
      dockerfile: docker/php/Dockerfile
    container_name: php_app
    working_dir: /var/www/html
    volumes:
      - ./src:/var/www/html
    depends_on:
      - mysql
      - redis
    networks:
      - app-network

  nginx:
    image: nginx:stable
    container_name: nginx_server
    ports:
      - "8080:80"
    volumes:
      - ./src:/var/www/html
      - ./docker/nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - app
    networks:
      - app-network

  mysql:
    image: mysql:8.0
    container_name: mysql_db
    environment:
      MYSQL_ROOT_PASSWORD: example
      MYSQL_DATABASE: application_db
    volumes:
      - mysql_data:/var/lib/mysql
    networks:
      - app-network

  redis:
    image: redis:7
    container_name: redis_cache
    networks:
      - app-network

volumes:
  mysql_data:

networks:
  app-network:
    driver: bridge
```

### Start the application

```bash
docker compose up -d
```

### View running services

```bash
docker compose ps
```

### View logs

```bash
docker compose logs -f
```

### Stop services

```bash
docker compose down
```

### Stop services and remove volumes

```bash
docker compose down -v
```

**Destructive operation:** The last command removes the named volumes declared in the Compose project, including the MySQL data volume. Do not use it casually in an environment containing important data.

**Important production notes:**

- Do not commit real database passwords to Git.
- Use Secrets Manager or another secure secret-management solution.
- Use health checks for service readiness.
- `depends_on` alone does not guarantee that a database is ready to accept connections.
- Pin image versions rather than blindly using `latest`.
- Back up database volumes and test restoration.

## 11. Docker Image Registry

A registry is a centralized location where Docker images are stored and distributed.

Think of it as a repository for application images.

![Docker image registry workflow from developer build to registry and production server](images/docker-registry-workflow.png)

### Common registries

| Registry | Purpose |
|---|---|
| Docker Hub | Public and private container images |
| Amazon ECR | AWS-managed container image registry |
| GitHub Container Registry | Container images associated with GitHub |
| Private Registry | Organization-managed image storage |

### Image lifecycle

```text
Developer Machine
       |
       v
  Dockerfile
       |
       v
  Docker Build
       |
       v
  Docker Image
       |
       v
  Push to Registry
       |
       v
  Production Server
       |
       v
  Pull Image
       |
       v
  Run Container
```

### Example: Push an image to Docker Hub

```bash
# Login
docker login

# Build application image
docker build -t my-php-app:1.0 .

# Tag image
docker tag my-php-app:1.0 username/my-php-app:1.0

# Push image
docker push username/my-php-app:1.0
```

On another machine:

```bash
docker pull username/my-php-app:1.0

docker run -d username/my-php-app:1.0
```

This allows your team to distribute the same application image across multiple environments.

## 12. Docker in AWS – Amazon ECR and ECS

AWS provides managed services to store and run containerized applications.

Two important services are:

- Amazon ECR.
- Amazon ECS.

### 12.1 Amazon ECR – Elastic Container Registry

![Amazon Elastic Container Registry ECR storing container images](images/aws-ecr.png)

ECR is a managed container image registry.

It allows you to store, manage, and distribute Docker and OCI-compatible container images.

Example workflow:

1. Build a Docker image locally.
2. Authenticate with ECR.
3. Tag the image with the ECR repository URI.
4. Push the image to ECR.
5. Allow your deployment service to pull the image.

### 12.2 Amazon ECS – Elastic Container Service

![Amazon ECS cluster task definition service and containers architecture](images/aws-ecs-architecture.png)

ECS is a container orchestration service.

It helps deploy, manage, and scale containerized applications.

Important ECS concepts:

| Term | Meaning |
|---|---|
| Cluster | Logical grouping of infrastructure used to run workloads |
| Task Definition | Blueprint describing containers and their configuration |
| Task | Running instance of a task definition |
| Service | Maintains desired number of running tasks |
| Container Instance | EC2 instance registered to an ECS cluster when using EC2 capacity |

ECS supports two main compute options:

- **EC2 launch type/capacity:** You manage the EC2 infrastructure used for containers.
- **Fargate:** AWS manages the underlying compute infrastructure for your tasks.

**Example:** You deploy your PHP application as an ECS service with three running tasks, and ECS helps maintain the desired number of tasks.

### Production deployment workflow

```text
GitHub Repository
       |
       v
 CI/CD Pipeline
       |
       v
 Docker Build
       |
       v
 Amazon ECR
       |
       v
 Amazon ECS
       |
       v
 PHP Application Containers
       |
       v
 Application Load Balancer
```

This is a common pattern for deploying containerized backend applications on AWS.

## 13. Production Scenario – Deploying a PHP Application

Imagine you are responsible for deploying a PHP-based debt collection application.

Your application has:

- PHP backend.
- Nginx web server.
- MySQL database.
- Redis cache.
- Background workers.

### Without containers

You manually install all dependencies on the production server.

This creates challenges:

- Deployment differences.
- Dependency conflicts.
- Difficult rollbacks.
- Environment inconsistencies.
- Complicated server setup.

### With Docker

You package your application into container images and define the services through Docker Compose or an orchestration platform.

![Production PHP application with Nginx PHP-FPM MySQL Redis and worker containers](images/production-php-docker-architecture.png)

Possible architecture:

| Component | Responsibility |
|---|---|
| Nginx | Handles HTTP requests |
| PHP-FPM | Executes PHP application code |
| MySQL | Stores application data |
| Redis | Cache and queue storage |
| Worker | Processes background jobs |

### What happens when you deploy a new version?

1. Developer pushes code to Git.
2. CI/CD pipeline runs tests.
3. Docker builds a new application image.
4. Image is pushed to ECR.
5. ECS deploys the new image.
6. Health checks verify application availability.
7. Old tasks are replaced according to deployment configuration.

### Rollback scenario

Suppose version `v2.0` introduces a critical production bug.

You can deploy the previous known-good image, such as `v1.9`, provided its dependencies and configuration remain compatible.

This makes image-based deployments useful for controlled releases and rollbacks.

**Important:** Database schema migrations may not be reversible simply by rolling back the application image. Plan backward-compatible migrations.

## 14. Essential Docker Commands – Quick Reference

These commands are important for everyday development and production troubleshooting.

### Image commands

```bash
# List local images
docker images

# Download an image
docker pull nginx

# Build an image
docker build -t my-app:1.0 .

# Remove an image
docker rmi my-app:1.0

# Inspect image details
docker inspect nginx
```

### Container commands

```bash
# List running containers
docker ps

# List all containers
docker ps -a

# Start a container
docker start container_name

# Stop a container
docker stop container_name

# Restart a container
docker restart container_name

# Remove a stopped container
docker rm container_name

# View container logs
docker logs container_name

# Follow logs
docker logs -f container_name

# Execute command inside a running container
docker exec -it container_name bash
```

Some minimal images do not contain Bash; use `sh` instead.

### Resource monitoring

```bash
# Live container resource usage
docker stats

# Detailed container information
docker inspect container_name

# Display Docker disk usage
docker system df

# Display Docker version
docker version

# Display Docker engine information
docker info
```

### Cleanup commands

```bash
# Remove unused containers
docker container prune

# Remove unused images
docker image prune

# Remove unused networks
docker network prune

# Remove unused volumes
docker volume prune
```

Be careful with cleanup commands on production servers. Confirm which resources are unused and whether any persistent data is required before removing volumes.

## 15. Common Docker Production Mistakes

| Mistake | Better practice |
|---|---|
| Using `latest` everywhere | Pin image versions or digests |
| Storing database data in container layer | Use persistent volumes or managed databases |
| Hardcoding passwords | Use secure secret management |
| Running everything as root | Use non-root users where practical |
| Ignoring container logs | Centralize and monitor logs |
| Exposing every port | Expose only required ports |
| Building huge images | Use minimal, multi-stage builds |
| Ignoring health checks | Configure meaningful health checks |
| No resource limits | Configure appropriate CPU and memory controls |
| No backup strategy | Back up persistent data and test restores |

### What is a multi-stage Docker build?

A multi-stage build uses multiple `FROM` instructions to separate build-time dependencies from the final runtime image.

For example, Composer dependencies can be prepared in a build stage and copied into a smaller PHP runtime stage.

Benefits:

- Smaller final images.
- Reduced unnecessary build tools.
- Better separation of build and runtime environments.

## 16. Important Terminology – Quick Revision

| Term | Meaning |
|---|---|
| Docker | Containerization platform |
| Container | Isolated application execution environment |
| Image | Read-only template used to create containers |
| Dockerfile | Instructions for building an image |
| Docker Engine | Platform that builds and runs containers |
| Docker Daemon | Background service managing Docker resources |
| Docker CLI | Command-line interface |
| Registry | Stores and distributes container images |
| Docker Hub | Public/private container registry |
| Volume | Persistent storage managed by Docker |
| Bind Mount | Maps a host directory or file into a container |
| Docker Network | Enables container communication |
| Docker Compose | Defines and manages multi-container applications |
| ECR | AWS container image registry |
| ECS | AWS container orchestration service |
| Fargate | Serverless compute engine for containers |
| Task Definition | ECS workload configuration blueprint |
| Task | Running instance of an ECS task definition |

## 17. Common Interview Questions

**Q1. What is Docker?**

Docker is a platform used to build, package, distribute, and run applications inside containers.

**Q2. What is the difference between a Docker image and a container?**

An image is a read-only template, whereas a container is a runnable instance of that image.

**Q3. What is a Dockerfile?**

A Dockerfile contains instructions used to build a Docker image.

**Q4. What is Docker Compose?**

Docker Compose is a tool for defining and managing multi-container applications using a YAML configuration file.

**Q5. Why do we need Docker volumes?**

Volumes provide persistent storage that can survive container removal and recreation.

**Q6. What is the difference between COPY and ADD?**

COPY copies files and directories into an image. ADD supports additional features, including automatic extraction of local tar archives and certain URL sources. Prefer COPY unless ADD's additional functionality is needed.

**Q7. What is the difference between CMD and ENTRYPOINT?**

CMD provides default command or arguments, while ENTRYPOINT defines the primary executable for the container.

**Q8. What is Docker networking?**

Docker networking allows containers to communicate with other containers, the host, and external networks.

**Q9. What is Amazon ECR?**

Amazon ECR is AWS's managed container registry for storing and distributing container images.

**Q10. What is Amazon ECS?**

Amazon ECS is AWS's container orchestration service for deploying and managing containerized applications.

**Q11. Can containers run different operating systems?**

Containers can use different user-space distributions, but Linux containers on a given Linux host share its Linux kernel. They do not each run a separate guest kernel like traditional VMs.

**Q12. What happens when you remove a container?**

Its writable container layer is removed, but independently managed named volumes generally remain unless explicitly removed.

## 18. Practical Exercises

Don't just read these concepts. Implement them.

### Beginner exercises

- [ ] Install Docker Desktop on your Mac.
- [ ] Pull the Nginx image.
- [ ] Run an Nginx container on port 8080.
- [ ] Inspect the container using `docker inspect`.
- [ ] View logs using `docker logs`.
- [ ] Stop and restart the container.
- [ ] Create a named Docker volume.
- [ ] Run MySQL using the named volume.

### Intermediate exercises

1. Create a Dockerfile for a PHP application.
2. Create an Nginx container.
3. Connect Nginx to PHP-FPM.
4. Create a MySQL container with persistent storage.
5. Add Redis to the architecture.
6. Connect all containers through a custom bridge network.
7. Configure everything using Docker Compose.

### Production-level exercises

1. Build a PHP application image using a multi-stage Dockerfile.
2. Push the image to a container registry.
3. Deploy the image to AWS ECS.
4. Configure an Application Load Balancer.
5. Implement container health checks.
6. Deploy a new version and perform a rollback.
7. Configure logging and monitoring.

## 19. Lesson 03 – Completion Summary

**Lesson content prepared**

You have covered:

- Virtual machines and their architecture.
- Containerization fundamentals.
- Docker architecture.
- Docker Client and Daemon.
- Images and Containers.
- Dockerfile and image building.
- Docker image layers and caching.
- Docker volumes and persistent storage.
- Docker networking.
- Docker Compose.
- Container registries.
- AWS ECR and ECS.
- Fargate.
- Production deployment and rollback.
- Docker commands and troubleshooting.
- Production best practices.

### Handbook progression

| Lesson | Topic | Status |
|---|---|---|
| 01 | Introduction to Cloud Computing | Completed |
| 02 | Virtualization | Completed |
| 03 | Virtual Machines, Containers & Docker | Completed |
| 04 | Cloud Computing Architecture & Networking Fundamentals | Upcoming |

**Next lesson: Cloud Computing Architecture & Networking Fundamentals**

We'll explore IP addresses, public and private IPs, DNS, ports, protocols, TCP/IP, HTTP/HTTPS, firewalls, routing, subnets, and how these networking concepts connect to AWS VPC.
