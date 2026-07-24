# 🐳 The Ultimate Docker Command Guide — From Basics to Power User

A **complete Docker command reference**, starting with **basic commands** for managing containers and images, and progressing to **Dockerfiles and advanced workflows**.  
Includes **comments for each command**, a **clickable index**, and **examples with arguments**.

---

## 📜 Table of Contents
1. [📦 Managing Containers](#-1-managing-containers)
2. [🖼️ Working with Images](#-2-working-with-images)
3. [📝 Dockerfile and Building Images](#-3-dockerfile-and-building-images)
4. [⚡ Part 2 — Advanced Workflows and Power Moves](#-part-2--advanced-workflows-and-power-moves)

---

## 📦 1. Managing Containers

### `docker run` — **Create and Run a New Container**

```bash
docker run hello-world         # Run a test image to check if Docker is installed correctly
docker run -it ubuntu bash     # Run an interactive Ubuntu shell
docker run -d nginx            # Run a container in detached (background) mode
````

### `docker ps` — **List Running Containers**

```bash
docker ps                      # List currently running containers
docker ps -a                   # List all containers, including stopped ones
```

### `docker stop` / `docker start` — **Stop and Start Containers**

```bash
docker stop <container_id>     # Stop a running container
docker start <container_id>    # Start a stopped container
```

### `docker exec` — **Execute a Command in a Running Container**

```bash
docker exec -it <container_id> bash   # Open an interactive bash shell inside a running container
```

### `docker rm` — **Remove Containers**

```bash
docker rm <container_id>       # Remove a stopped container
docker rm -f <container_id>    # Force-remove a running container (use with caution)
```

### `docker logs` — **View Container Logs**

```bash
docker logs <container_id>     # Show logs of a container
docker logs -f <container_id>  # Follow the log output in real time
```

---

## 🖼️ 2. Working with Images

### `docker images` — **List Local Images**

```bash
docker images                  # List all Docker images stored locally
```

### `docker pull` — **Download an Image from Docker Hub**

```bash
docker pull python:3.11-slim   # Download the Python 3.11 slim image
```

### `docker rmi` — **Remove Images**

```bash
docker rmi <image_id>          # Remove an image by ID or name
docker rmi -f <image_id>       # Force-remove an image
```

---

## 📝 3. Dockerfile and Building Images

A **Dockerfile** is a text document containing all commands needed to build a Docker image.

### Example Dockerfile

```dockerfile
# syntax=docker/dockerfile:1
FROM python:3.11-slim

WORKDIR /app
COPY requirements.txt /app/
RUN pip install --no-cache-dir -r requirements.txt
COPY src/. .

CMD ["python3", "main.py"]
```

### Build and Run the Image

```bash
sudo docker build -t image_name .        # Build image with tag 'image_name'
sudo docker run -it --rm image_name      # Run and remove container after exit
```

---

## ⚡ Part 2 — Advanced Workflows and Power Moves

### 🔗 1. Port Mapping

```bash
docker run -p 8080:80 nginx             # Map host port 8080 to container port 80
```

### 💾 2. Volume Mounting

```bash
docker run -v ./my-app:/app my-image    # Mount local folder 'my-app' to '/app' in container
```

> 💡 Great for live development — no need to rebuild after code changes.

### 🧹 3. System Pruning

```bash
docker system prune                     # Remove stopped containers and dangling images
docker image prune -a                   # Remove all unused images
```
-----

✍ **Author:** Gabiel Rocha de Souza
📅 **Last update:** 2026
🔗 **License:** Free to use and distribute