# Java 21 Migration Plan for uportal-messaging

## Executive Summary
This document outlines the comprehensive migration plan to upgrade the uportal-messaging project from Java 8 with Spring Boot 1.5.9 to Java 21 with Spring Boot 3.4.0.

---

## Current State Analysis

### Current Configuration
- **Java Version**: 1.8
- **Spring Boot Version**: 1.5.9.RELEASE
- **Build Tool**: Maven
- **Packaging**: WAR (Web Application Archive)

### Current Dependencies
```xml
- spring-boot-starter-web: 1.5.9.RELEASE
- spring-boot-starter-data-rest: 1.5.9.RELEASE
- spring-boot-starter-tomcat: 1.5.9.RELEASE (provided)
- spring-boot-devtools: 1.5.9.RELEASE
- commons-io: 2.6
- org.json: 20171018
- commons-lang3: 3.7
```

---

## Security Vulnerabilities (CVEs) Identified

### CRITICAL Severity
1. **CVE-2022-22965** (Spring4Shell) - Spring Boot 1.5.9
   - Remote Code Execution vulnerability
   - Requires upgrade to Spring Boot 2.5.12+ or 2.6.6+

### HIGH Severity
2. **CVE-2024-47554** - Apache Commons IO 2.6
   - CPU resource exhaustion in XmlStreamReader
   - Requires upgrade to Commons IO 2.14.0+

3. **CVE-2022-45688** - org.json 20171018
   - Stack overflow DoS vulnerability
   - Requires upgrade to org.json 20230227+

4. **CVE-2023-5072** - org.json 20171018
   - Memory exhaustion DoS vulnerability
   - Requires upgrade to org.json 20230227+

### MEDIUM Severity
5. **CVE-2021-29425** - Apache Commons IO 2.6
   - Path traversal vulnerability
   - Requires upgrade to Commons IO 2.7+

6. **CVE-2025-48924** - Apache Commons Lang3 3.7
   - Uncontrolled recursion on long inputs
   - Requires upgrade to Commons Lang3 3.18.0+

---

## Deprecated APIs and Breaking Changes

### 1. Spring Boot 1.x → 3.x Breaking Changes
- **SpringBootServletInitializer** package change:
  - Old: `org.springframework.boot.web.support.SpringBootServletInitializer`
  - New: `org.springframework.boot.web.servlet.support.SpringBootServletInitializer`

### 2. javax.* → jakarta.* Namespace Migration
Spring Boot 3.x requires Jakarta EE 9+, which means:
- `javax.servlet.*` → `jakarta.servlet.*`
- `javax.persistence.*` → `jakarta.persistence.*`
- All Java EE APIs renamed to Jakarta EE

### 3. Spring Framework 6.x Changes
- Minimum Java version: 17 (we're targeting 21)
- Removed deprecated classes and methods
- Enhanced observability and metrics support

### 4. Application-Specific Deprecated Code
- `Message.isValidToday()` method marked as @Deprecated (line 286)
  - Should be reviewed for removal or replacement

---

## Migration Strategy

### Phase 1: Dependency Upgrades (Security Fixes)
**Priority**: CRITICAL - Address security vulnerabilities first

#### Step 1.1: Update to Spring Boot 3.4.0
```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.4.0</version>
</parent>
```

**Rationale**: 
- Fixes CVE-2022-22965 (Spring4Shell)
- Provides Java 21 support
- Modern dependency management

#### Step 1.2: Update Apache Commons IO
```xml
<dependency>
    <groupId>commons-io</groupId>
    <artifactId>commons-io</artifactId>
    <version>2.18.0</version>
</dependency>
```

**Rationale**: Fixes CVE-2021-29425 and CVE-2024-47554

#### Step 1.3: Update org.json
```xml
<dependency>
    <groupId>org.json</groupId>
    <artifactId>json</artifactId>
    <version>20240303</version>
</dependency>
```

**Rationale**: Fixes CVE-2022-45688 and CVE-2023-5072

#### Step 1.4: Update Apache Commons Lang3
```xml
<dependency>
    <groupId>org.apache.commons</groupId>
    <artifactId>commons-lang3</artifactId>
    <version>3.18.0</version>
</dependency>
```

**Rationale**: Fixes CVE-2025-48924

### Phase 2: Java Version Update
**Priority**: HIGH - Required for Spring Boot 3.x

#### Step 2.1: Update Java Version in POM
```xml
<properties>
    <java.version>21</java.version>
</properties>
```

#### Step 2.2: Update Maven Compiler Plugin
```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-compiler-plugin</artifactId>
    <version>3.13.0</version>
    <configuration>
        <release>21</release>
    </configuration>
</plugin>
```

### Phase 3: Code Migration
**Priority**: HIGH - Required for compilation

#### Step 3.1: Update Application.java
**File**: `src/main/java/edu/Application.java`

**Changes Required**:
```java
// OLD (Spring Boot 1.x)
import org.springframework.boot.web.support.SpringBootServletInitializer;

// NEW (Spring Boot 3.x)
import org.springframework.boot.web.servlet.support.SpringBootServletInitializer;
```

#### Step 3.2: Update Servlet API References
- Replace all `javax.servlet.*` imports with `jakarta.servlet.*`
- Update web.xml if present (though Spring Boot typically doesn't use it)

#### Step 3.3: Review and Update Test Dependencies
- Spring Boot Starter Test has changed structure
- May need to explicitly add JUnit 5 dependencies
- Update test imports from JUnit 4 to JUnit 5 if necessary

### Phase 4: Build Configuration Updates
**Priority**: MEDIUM - Improve build quality

#### Step 4.1: Update Maven Plugins
```xml
<!-- Maven Failsafe Plugin for Integration Tests -->
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-failsafe-plugin</artifactId>
    <version>3.5.2</version>
</plugin>

<!-- Maven War Plugin -->
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-war-plugin</artifactId>
    <version>3.4.0</version>
</plugin>

<!-- Maven Release Plugin -->
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-release-plugin</artifactId>
    <version>3.1.1</version>
</plugin>
```

#### Step 4.2: Remove Obsolete Plugins
- **Cobertura Plugin**: Deprecated, replace with JaCoCo
- **Coveralls Plugin**: May need update for modern CI/CD

**Recommended Replacement**:
```xml
<plugin>
    <groupId>org.jacoco</groupId>
    <artifactId>jacoco-maven-plugin</artifactId>
    <version>0.8.12</version>
    <executions>
        <execution>
            <goals>
                <goal>prepare-agent</goal>
            </goals>
        </execution>
        <execution>
            <id>report</id>
            <phase>test</phase>
            <goals>
                <goal>report</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```

### Phase 5: Testing Strategy
**Priority**: CRITICAL - Ensure no regression

#### Test Categories
1. **Unit Tests**: All existing unit tests must pass
2. **Integration Tests**: All IT tests must pass
3. **Manual Testing**: Key user journeys
4. **Performance Testing**: Ensure no degradation

#### Test Execution Plan
```bash
# Run unit tests only
mvn test

# Run all tests including integration tests
mvn verify

# Generate test coverage report
mvn clean verify jacoco:report
```

---

## Risk Assessment

### High Risk Items
1. **Breaking Changes in Spring Boot 3.x**
   - Risk: Controllers, services may not work as expected
   - Mitigation: Comprehensive testing, gradual rollout

2. **Jakarta EE Namespace Changes**
   - Risk: Runtime errors if any javax.* references remain
   - Mitigation: Thorough code search and replace, IDE assistance

3. **Test Framework Changes**
   - Risk: Tests may fail or not run at all
   - Mitigation: Update test dependencies first, validate locally

### Medium Risk Items
1. **Third-party Library Compatibility**
   - Risk: Some libraries may not support Spring Boot 3.x
   - Mitigation: Review all dependencies, find alternatives if needed

2. **Build Plugin Updates**
   - Risk: Build process may fail
   - Mitigation: Test build in isolated environment first

### Low Risk Items
1. **Java 21 Language Features**
   - Risk: Minimal, backward compatible
   - Mitigation: No action needed unless adopting new features

---

## Implementation Timeline

### Week 1: Preparation and Analysis
- [ ] Set up development environment with JDK 21
- [ ] Create feature branch for migration
- [ ] Review all dependencies for compatibility
- [ ] Document current test baseline

### Week 2: Dependency and Build Updates
- [ ] Update pom.xml with new dependencies
- [ ] Update Maven plugins
- [ ] Resolve initial compilation errors
- [ ] Fix deprecated API usage

### Week 3: Code Migration and Testing
- [ ] Update all javax.* to jakarta.* references
- [ ] Update Application.java
- [ ] Run and fix unit tests
- [ ] Run and fix integration tests

### Week 4: Validation and Documentation
- [ ] Perform full regression testing
- [ ] Performance testing and benchmarking
- [ ] Update project documentation
- [ ] Create rollback plan

---

## Rollback Plan

If critical issues are discovered:

1. **Immediate Rollback**
   - Revert to previous Git commit
   - Redeploy last stable version
   - Document issues encountered

2. **Investigation Period**
   - Analyze root cause of failures
   - Update migration plan
   - Re-test in isolated environment

3. **Second Attempt**
   - Apply fixes incrementally
   - More frequent testing checkpoints
   - Staged rollout approach

---

## Success Criteria

### Mandatory
- ✅ All security vulnerabilities (CVEs) resolved
- ✅ All unit tests passing
- ✅ All integration tests passing
- ✅ Application builds successfully with Java 21
- ✅ Application deploys and runs successfully
- ✅ No new compiler warnings introduced

### Recommended
- ✅ Test coverage maintained or improved
- ✅ Build time comparable or better
- ✅ Application performance maintained or improved
- ✅ Documentation updated
- ✅ Team trained on new features

---

## Dependencies After Migration

### Core Dependencies (Spring Boot 3.4.0)
```xml
<dependencies>
    <!-- Spring Boot Starters -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-rest</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-tomcat</artifactId>
        <scope>provided</scope>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-devtools</artifactId>
        <optional>true</optional>
    </dependency>
    
    <!-- Updated Utility Libraries -->
    <dependency>
        <groupId>commons-io</groupId>
        <artifactId>commons-io</artifactId>
        <version>2.18.0</version>
    </dependency>
    <dependency>
        <groupId>org.json</groupId>
        <artifactId>json</artifactId>
        <version>20240303</version>
    </dependency>
    <dependency>
        <groupId>org.apache.commons</groupId>
        <artifactId>commons-lang3</artifactId>
        <version>3.18.0</version>
    </dependency>
    
    <!-- Testing -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-test</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>
```

---

## Post-Migration Recommendations

### Immediate
1. **Monitor Application Logs**: Watch for any unexpected errors or warnings
2. **Performance Monitoring**: Compare metrics before and after migration
3. **User Feedback**: Collect feedback from users on any issues

### Short-term (1-3 months)
1. **Adopt Java 21 Features**: Consider using modern Java features
   - Virtual Threads (Project Loom)
   - Pattern Matching
   - Records for data classes
   - Sealed classes

2. **Spring Boot 3 Features**: Leverage new capabilities
   - Native compilation with GraalVM (optional)
   - Improved observability with Micrometer
   - Enhanced security features

### Long-term
1. **Continuous Updates**: Keep dependencies up-to-date
2. **Security Scanning**: Integrate automated CVE scanning in CI/CD
3. **Performance Optimization**: Profile and optimize using Java 21 tools

---

## Appendix

### Useful Commands

```bash
# Check Java version
java -version

# Build project
mvn clean package

# Run tests
mvn test

# Run with specific Java version
export JAVA_HOME=/path/to/jdk-21
mvn clean package

# Check for dependency updates
mvn versions:display-dependency-updates

# Check for plugin updates
mvn versions:display-plugin-updates
```

### Reference Documentation
- [Spring Boot 3.0 Migration Guide](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.0-Migration-Guide)
- [Spring Boot 3.4 Release Notes](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.4-Release-Notes)
- [Jakarta EE 9 Migration Guide](https://eclipse-ee4j.github.io/jakartaee-tutorial/)
- [Java 21 Features](https://openjdk.org/projects/jdk/21/)

---

**Document Version**: 1.0  
**Last Updated**: October 8, 2025  
**Author**: GitHub Copilot  
**Status**: READY FOR IMPLEMENTATION
