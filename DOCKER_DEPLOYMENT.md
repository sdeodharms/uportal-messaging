# Docker Deployment Guide for uportal-messaging

## Prerequisites
- Docker installed (version 20.10 or later)
- Docker Compose installed (version 2.0 or later)
- At least 2GB of available memory

## Building the Docker Image

### Option 1: Using Docker Build
```bash
# Build the image
docker build -t uportal-messaging:latest .

# Build using the optimized Alpine-based Dockerfile
docker build -t uportal-messaging:alpine -f Dockerfile.optimized .
```

### Option 2: Using Docker Compose
```bash
# Build and start the service
docker-compose up --build

# Build without starting
docker-compose build
```

## Running the Container

### Option 1: Using Docker Run
```bash
# Run the container
docker run -d \
  --name uportal-messaging \
  -p 8080:8080 \
  uportal-messaging:latest

# Run with custom environment variables
docker run -d \
  --name uportal-messaging \
  -p 8080:8080 \
  -e SPRING_PROFILES_ACTIVE=production \
  -e JAVA_OPTS="-Xmx512m" \
  uportal-messaging:latest
```

### Option 2: Using Docker Compose
```bash
# Start the service
docker-compose up -d

# View logs
docker-compose logs -f

# Stop the service
docker-compose down
```

## Testing the Application

### Check Container Status
```bash
# Check if container is running
docker ps

# View container logs
docker logs uportal-messaging
```

### Test Application Endpoints
```bash
# Test if application is responding
curl http://localhost:8080

# Test health endpoint (if Spring Boot Actuator is configured)
curl http://localhost:8080/actuator/health

# Test messages endpoint
curl http://localhost:8080/messages
```

## Managing the Container

### View Logs
```bash
# Follow logs
docker logs -f uportal-messaging

# View last 100 lines
docker logs --tail 100 uportal-messaging
```

### Access Container Shell
```bash
docker exec -it uportal-messaging sh
```

### Stop and Remove Container
```bash
# Stop the container
docker stop uportal-messaging

# Remove the container
docker rm uportal-messaging

# Remove the image
docker rmi uportal-messaging:latest
```

## Environment Variables

The following environment variables can be configured:

| Variable | Default | Description |
|----------|---------|-------------|
| `SPRING_PROFILES_ACTIVE` | - | Spring profile to activate |
| `JAVA_OPTS` | See Dockerfile | JVM options |
| `SERVER_PORT` | 8080 | Application port |

## Volume Mounts

You can mount external configuration files:

```bash
docker run -d \
  --name uportal-messaging \
  -p 8080:8080 \
  -v $(pwd)/messages.json:/app/config/messages.json \
  uportal-messaging:latest
```

## Troubleshooting

### Container won't start
- Check logs: `docker logs uportal-messaging`
- Verify port 8080 is not in use: `netstat -an | findstr 8080` (Windows)
- Check available memory: `docker stats`

### Application not responding
- Verify container is running: `docker ps`
- Check application logs for errors
- Ensure health check is passing: `docker inspect uportal-messaging`

### Build fails
- Ensure you have internet connectivity (Maven downloads dependencies)
- Check Docker has enough disk space
- Verify pom.xml is valid

## Image Size Information

- **Standard Dockerfile**: ~400-450 MB (Debian-based JRE)
- **Optimized Dockerfile**: ~250-300 MB (Alpine-based JRE)

## Security Considerations

- Application runs as non-root user (spring)
- No unnecessary tools in runtime image
- Health checks configured
- Container restart policy configured

## Next Steps

1. Enable Spring Boot Actuator for better health checks
2. Configure external logging (ELK stack, CloudWatch, etc.)
3. Set up monitoring (Prometheus, Grafana)
4. Configure secrets management for sensitive data
5. Set up CI/CD pipeline for automated builds
6. Push image to container registry (Docker Hub, ECR, ACR, etc.)
