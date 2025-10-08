# Java 21 Upgrade - Quick Reference Guide

## 🚀 Quick Start

### Prerequisites
- ✅ JDK 21 installed: `c:\Users\sdeodhar\.jdk\jdk-21.0.8`
- ✅ Maven 3.9.11 installed: `c:\Users\sdeodhar\.maven\maven-3.9.11`

### Build Commands
```powershell
# Set environment
$env:JAVA_HOME="c:\Users\sdeodhar\.jdk\jdk-21.0.8"
$env:Path="$env:JAVA_HOME\bin;$env:Path"

# Navigate to project
cd "c:\Users\sdeodhar\OneDrive - Microsoft\Learning\AppmodGH\uportal-messaging"

# Quick build
mvn clean package

# Run tests
mvn test

# Full build with integration tests
mvn clean verify
```

---

## 📋 What Changed?

### Version Updates
| Component | Before | After |
|-----------|--------|-------|
| Java | 8 | **21** |
| Spring Boot | 1.5.9 | **3.4.0** |
| commons-io | 2.6 | **2.18.0** |
| org.json | 20171018 | **20240303** |
| commons-lang3 | 3.7 | **3.18.0** |

### Security Fixes
- 🔴 **CRITICAL**: Spring4Shell (CVE-2022-22965) - **FIXED**
- 🟠 **HIGH**: 3 vulnerabilities - **FIXED**
- 🟡 **MEDIUM**: 2 vulnerabilities - **FIXED**

---

## 🔧 Key Code Changes

### 1. Namespace Migration: javax → jakarta
```java
// OLD ❌
import javax.servlet.http.HttpServletRequest;
import javax.validation.constraints.NotNull;

// NEW ✅
import jakarta.servlet.http.HttpServletRequest;
import jakarta.validation.constraints.NotNull;
```

### 2. Spring Boot Servlet Initializer
```java
// OLD ❌
import org.springframework.boot.web.support.SpringBootServletInitializer;

// NEW ✅
import org.springframework.boot.web.servlet.support.SpringBootServletInitializer;
```

### 3. JUnit 5 Integration Tests
```java
// OLD ❌
import org.junit.Test;
import org.junit.Before;
import org.junit.runner.RunWith;
import org.springframework.test.context.junit4.SpringRunner;
@RunWith(SpringRunner.class)

// NEW ✅
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.BeforeEach;
// No @RunWith needed in JUnit 5
```

### 4. LocalServerPort Import
```java
// OLD ❌
import org.springframework.boot.context.embedded.LocalServerPort;

// NEW ✅
import org.springframework.boot.test.web.server.LocalServerPort;
```

---

## 🔍 Common Issues & Solutions

### Issue 1: "package javax.servlet does not exist"
**Solution:** Ensure you've changed all imports to `jakarta.*`
```bash
# Search for remaining javax imports
grep -r "import javax\.servlet" src/
grep -r "import javax\.validation" src/
```

### Issue 2: Tests won't compile
**Solution:** Check JUnit imports
- JUnit 4: `org.junit.Test` → JUnit 5: `org.junit.jupiter.api.Test`
- Spring Boot 3.x includes JUnit Vintage for backward compatibility

### Issue 3: Application won't start
**Solution:** Check for:
1. Correct Spring Boot parent version (3.4.0)
2. Java 21 in JAVA_HOME
3. No conflicting dependencies

### Issue 4: WAR file won't deploy
**Solution:** Ensure servlet container supports Servlet 6.0 (Jakarta EE 10+)
- Tomcat 10.1+
- Jetty 11+
- Undertow 2.3+

---

## 🧪 Testing Quick Commands

### Run Specific Test
```bash
mvn test -Dtest=MessagesControllerUnitTest
```

### Run Integration Tests Only
```bash
mvn failsafe:integration-test
```

### Generate Coverage Report
```bash
mvn clean verify jacoco:report
# View: target/site/jacoco/index.html
```

### Skip Tests (for fast build)
```bash
mvn clean package -DskipTests
```

---

## 📊 Build Verification

### Check Java Version
```bash
java -version
# Expected: openjdk version "21.0.x"
```

### Check Maven Version
```bash
mvn -version
# Expected: Apache Maven 3.9.x
```

### Verify Dependencies
```bash
mvn dependency:tree | findstr /I "jakarta"
# Should see jakarta.* dependencies
```

### Check for CVEs
```bash
mvn dependency-check:check
# Or use external tools
```

---

## 🐛 Debugging

### Enable Debug Logging
Add to `application.properties`:
```properties
logging.level.root=DEBUG
logging.level.edu.wisc.my.messages=DEBUG
```

### Run with Debug Mode
```bash
mvn spring-boot:run -Dspring-boot.run.jvmArguments="-Xdebug -Xrunjdwp:transport=dt_socket,server=y,suspend=y,address=5005"
```

### Check Classpath Issues
```bash
mvn dependency:build-classpath
```

---

## 📦 Deployment

### Build for Production
```bash
mvn clean package -Pprod -DskipTests=false
```

### Extract WAR Contents (for inspection)
```bash
jar -xvf target/uportal-messaging-0.1.0-SNAPSHOT.war
```

### Deploy to Tomcat 10+
1. Copy WAR to Tomcat webapps directory
2. Tomcat will auto-extract and deploy
3. Check logs: `catalina.out`

---

## 📚 Documentation Links

### Spring Boot 3.x
- [Migration Guide](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.0-Migration-Guide)
- [Release Notes](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.4-Release-Notes)

### Jakarta EE
- [Jakarta EE 10 Docs](https://jakarta.ee/specifications/platform/10/)
- [Migration Guide](https://eclipse-ee4j.github.io/jakartaee-tutorial/)

### Java 21
- [JDK 21 Features](https://openjdk.org/projects/jdk/21/)
- [Migration Guide](https://docs.oracle.com/en/java/javase/21/migrate/getting-started.html)

---

## 🔄 Rollback Instructions

### Quick Rollback via Git
```bash
# View commit history
git log --oneline

# Revert to previous version
git revert HEAD

# Or hard reset (use with caution!)
git reset --hard <commit-hash>
```

### Manual Rollback
1. Stop application
2. Deploy previous WAR backup
3. Restart application
4. Verify functionality

---

## ✅ Success Indicators

### Build Success
```
[INFO] BUILD SUCCESS
[INFO] Total time: XX.XXX s
[INFO] Finished at: YYYY-MM-DD HH:MM:SS
```

### Test Success
```
[INFO] Tests run: XX, Failures: 0, Errors: 0, Skipped: 0
```

### Application Start Success
```
Started Application in X.XXX seconds (JVM running for X.XXX)
```

---

## 🆘 Getting Help

### Check Logs
```bash
# Maven build logs
mvn clean install > build.log 2>&1

# Application logs
tail -f logs/spring.log

# Tomcat logs
tail -f $CATALINA_HOME/logs/catalina.out
```

### Common Log Locations
- Maven: Console output or `build.log`
- Spring Boot: `logs/spring.log` (if configured)
- Tomcat: `$CATALINA_HOME/logs/`

### Useful Commands
```bash
# Find Java processes
jps -v

# Check port usage
netstat -ano | findstr :8080

# Kill process on port 8080 (if needed)
# Get PID first, then: taskkill /PID <pid> /F
```

---

## 📝 Files Modified

### Configuration Files
- ✅ `pom.xml` - Updated dependencies and plugins
- ✅ `src/main/java/edu/Application.java` - Updated imports

### Source Files
- ✅ `src/main/java/edu/wisc/my/messages/controller/MessagesController.java`
- ✅ `src/main/java/edu/wisc/my/messages/model/Message.java`

### Test Files
- ✅ `src/test/java/edu/wisc/my/messages/controller/MessagesControllerIT.java`
- ✅ `src/test/java/edu/wisc/my/messages/controller/MessagesControllerTest.java`
- ✅ `src/test/java/edu/wisc/my/messages/controller/MessagesControllerUnitTest.java`

### New Documentation
- ✅ `MIGRATION_PLAN.md` - Detailed migration strategy
- ✅ `UPGRADE_SUMMARY.md` - Summary of changes
- ✅ `TESTING_CHECKLIST.md` - Testing procedures
- ✅ `QUICK_REFERENCE.md` - This file

---

## 🎯 Next Steps

### Immediate
1. ⏳ Build the project: `mvn clean verify`
2. ⏳ Run all tests: `mvn test`
3. ⏳ Fix any issues found
4. ⏳ Deploy to test environment

### Short-term
1. ⏳ Update CI/CD pipelines
2. ⏳ Update deployment documentation
3. ⏳ Train team on changes
4. ⏳ Plan production deployment

### Long-term
1. ⏳ Adopt Java 21 features (Virtual Threads, Pattern Matching)
2. ⏳ Leverage Spring Boot 3.x features
3. ⏳ Consider GraalVM native compilation
4. ⏳ Continuous dependency updates

---

## 💡 Pro Tips

### Tip 1: Use Maven Wrapper
```bash
# Download Maven Wrapper (if not present)
mvn wrapper:wrapper -Dmaven=3.9.11

# Use wrapper for consistent Maven version
./mvnw clean package
```

### Tip 2: Speed Up Builds
```bash
# Build in parallel
mvn -T 4 clean package

# Skip tests for quick builds
mvn clean package -DskipTests

# Offline mode (if all dependencies cached)
mvn -o package
```

### Tip 3: IDE Configuration
- IntelliJ IDEA: File → Project Structure → Project SDK → 21
- Eclipse: Window → Preferences → Java → Installed JREs → Add JDK 21
- VS Code: Set `java.configuration.runtimes` in settings.json

### Tip 4: Keep Dependencies Updated
```bash
# Check for updates
mvn versions:display-dependency-updates

# Check for plugin updates
mvn versions:display-plugin-updates
```

---

## 📞 Support

### Project Resources
- Repository: https://github.com/UW-Madison-DoIT/uportal-messaging
- Issues: https://github.com/UW-Madison-DoIT/uportal-messaging/issues

### Documentation
- Migration Plan: `MIGRATION_PLAN.md`
- Upgrade Summary: `UPGRADE_SUMMARY.md`
- Testing Checklist: `TESTING_CHECKLIST.md`

---

**Last Updated:** October 8, 2025  
**Version:** 1.0  
**Status:** ✅ Ready for Testing
