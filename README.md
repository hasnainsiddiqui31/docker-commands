# 🐳 Docker Commands Cheat Sheet

---

## 📦 Docker Image Commands

### List Images
```bash
docker images
```

### Pull Image from Docker Hub
```bash
docker pull nginx
```

### Remove Image
```bash
docker image rm nginx
```

### Force Remove Image
```bash
docker image rm -f nginx
```

### Remove Unused Images
```bash
docker image prune
```

### Remove All Unused Images
```bash
docker image prune -a
```

### Inspect Image
```bash
docker image inspect nginx
```

### Save Image to File
```bash
docker image save -o nginx.tar nginx
```

### Load Image from File
```bash
docker image load -i nginx.tar
```

---

## ▶️ Docker Container Commands

### Run Container
```bash
docker run nginx
```

### Run in Detached Mode
```bash
docker run -d nginx
```

### Run with Port Mapping
```bash
docker run -d -p 80:80 nginx
```

### List Running Containers
```bash
docker ps
```

### List All Containers
```bash
docker ps -a
```

### Stop Container
```bash
docker stop <container_id>
```

### Start Container
```bash
docker start <container_id>
```

### Restart Container
```bash
docker restart <container_id>
```

### Remove Container
```bash
docker rm <container_id>
```

### Force Remove Container
```bash
docker rm -f <container_id>
```

---

## 🔐 Access & Debugging

### Access Running Container
```bash
docker exec -it <container_id> bash
```

### View Container Logs
```bash
docker logs <container_id>
```

### Live Resource Usage
```bash
docker stats
```

### Inspect Container
```bash
docker inspect <container_id>
```

---

## 🏷️ Tag & Registry Commands

### Tag Image
```bash
docker tag myapp username/myapp:v1
```

### Login to Docker Hub
```bash
docker login
```

### Push Image
```bash
docker push username/myapp:v1
```

---

## 🌐 Docker Network Commands

### List Networks
```bash
docker network ls
```

### Create Network
```bash
docker network create my-network
```

### Run Container in Network
```bash
docker run -d --network my-network nginx
```

---

## 💾 Docker Volume Commands

### List Volumes
```bash
docker volume ls
```

### Create Volume
```bash
docker volume create my-volume
```

### Run Container with Volume
```bash
docker run -d -v my-volume:/data nginx
```

---

## 🧹 Cleanup Commands

### Remove Stopped Containers
```bash
docker container prune
```

### Remove Everything Unused
```bash
docker system prune
```

---

