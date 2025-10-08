# Quick Start: Containerizing uportal-messaging

## ⚡ Fast Track (Copy & Paste)

### Step 1: Install Docker (if needed)
Visit: https://www.docker.com/products/docker-desktop

### Step 2: Build the Image
```powershell
cd "c:\Users\sdeodhar\OneDrive - Microsoft\Learning\AppmodGH\uportal-messaging"
docker build -t uportal-messaging:latest .
```

### Step 3: Run the Container
```powershell
docker run -d --name uportal-messaging -p 8080:8080 uportal-messaging:latest
```

### Step 4: Test It
```powershell
# Wait 30-60 seconds for startup, then:
curl http://localhost:8080/messages
```

### Step 5: View Logs
```powershell
docker logs -f uportal-messaging
```

## 🛑 Stop & Clean Up
```powershell
docker stop uportal-messaging
docker rm uportal-messaging
```

## 🎯 Alternative: Using Docker Compose
```powershell
# One command to build and run:
docker-compose up --build -d

# View logs:
docker-compose logs -f

# Stop:
docker-compose down
```

## 📊 Expected Results

### Successful Build Output:
```
[INFO] Building uportal-messaging 0.1.0-SNAPSHOT
[INFO] BUILD SUCCESS
Successfully built <image-id>
Successfully tagged uportal-messaging:latest
```

### Successful Run Output:
```
Started Application in X.XXX seconds
```

### Working Application:
- URL: http://localhost:8080
- Messages API: http://localhost:8080/messages
- Health: http://localhost:8080/actuator/health (if configured)

## 🆘 Quick Troubleshooting

### Docker not found?
```powershell
# Check if Docker is installed:
docker --version

# If not, install Docker Desktop and restart
```

### Port 8080 already in use?
```powershell
# Use a different port:
docker run -d --name uportal-messaging -p 8081:8080 uportal-messaging:latest
```

### Build failing?
```powershell
# Check if you have internet access
# Check if you're in the right directory:
pwd
# Should show: C:\Users\sdeodhar\OneDrive - Microsoft\Learning\AppmodGH\uportal-messaging
```

### Container not starting?
```powershell
# Check logs for errors:
docker logs uportal-messaging

# Check if container is running:
docker ps -a
```

## 📝 What Was Created?

1. ✅ **Dockerfile** - Main containerization recipe
2. ✅ **Dockerfile.optimized** - Smaller Alpine-based variant
3. ✅ **.dockerignore** - Excludes unnecessary files
4. ✅ **docker-compose.yml** - Easy orchestration
5. ✅ **Documentation** - Comprehensive guides

## 🎓 Learning Resources

- Dockerfile reference: https://docs.docker.com/engine/reference/builder/
- Docker Compose: https://docs.docker.com/compose/
- Spring Boot with Docker: https://spring.io/guides/gs/spring-boot-docker/

---

**Ready to containerize!** Start with Step 2 above once Docker is installed. 🚀
