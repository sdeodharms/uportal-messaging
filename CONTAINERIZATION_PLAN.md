# Containerization Plan for uportal-messaging

## Project Analysis

### Application Details
- **Type**: Spring Boot 3.4.0 Web Application
- **Java Version**: 21
- **Build Tool**: Maven
- **Packaging**: WAR (can run as standalone JAR with embedded Tomcat)
- **Main Class**: `edu.Application`
- **Artifact**: `uportal-messaging-0.1.0-SNAPSHOT.war`

### Key Dependencies
- Spring Boot Starter Web
- Spring Boot Starter Data REST
- Spring Boot DevTools
- Spring Boot Validation
- Commons IO 2.18.0
- JSON 20240303
- Apache Commons Lang3 3.18.0

### Application Configuration
- **Port**: Not specified in application.properties (defaults to 8080)
- **Message Source**: `classpath:messages.json`

## Containerization Strategy

### 1. Multi-Stage Docker Build
We'll use a multi-stage build to:
- Build the application in one stage
- Create a minimal runtime image in the final stage
- Reduce final image size
- Improve security by excluding build tools from runtime

### 2. Base Images
- **Build Stage**: `maven:3.9-eclipse-temurin-21` (includes Maven and JDK 21)
- **Runtime Stage**: `eclipse-temurin:21-jre` (minimal JRE for running the app)

### 3. Build Process
1. Copy Maven configuration files (pom.xml)
2. Download dependencies (cached layer)
3. Copy source code
4. Build the WAR file
5. Extract and prepare the runtime artifact

### 4. Runtime Configuration
- Expose port 8080
- Run as non-root user for security
- Configure health checks
- Set appropriate JVM options

## Implementation Plan

### Step 1: Create Dockerfile
Create a multi-stage Dockerfile with:
- Build stage for Maven compilation
- Runtime stage with JRE only
- Non-root user configuration
- Health check endpoint

### Step 2: Create .dockerignore
Exclude unnecessary files:
- target/ directory
- .git/ directory
- IDE files
- Local Maven repository
- Log files

### Step 3: Create docker-compose.yml (Optional)
For local development and testing:
- Define service configuration
- Mount volumes for development
- Configure networking
- Set environment variables

### Step 4: Build and Test
1. Build the Docker image
2. Run the container
3. Test application endpoints
4. Verify health checks

## Security Considerations
- Use official base images
- Run as non-root user
- Minimize attack surface
- Keep base images updated
- Scan for vulnerabilities

## Optimization Recommendations
1. **Layer Caching**: Separate dependency download from source code build
2. **Image Size**: Use JRE instead of full JDK for runtime
3. **Build Time**: Utilize Maven dependency caching
4. **Security**: Run as non-root user with UID/GID 1001

## Expected Outcomes
- Dockerfile that builds successfully
- Container image size: ~300-400 MB (optimized)
- Container startup time: ~10-15 seconds
- Application accessible on port 8080
- Health check endpoint available at /actuator/health (if enabled)

## Next Steps
1. ✅ Create Dockerfile
2. ✅ Create .dockerignore
3. ✅ Create docker-compose.yml (optional)
4. ✅ Build Docker image
5. ✅ Test container
6. 📝 Document deployment instructions
