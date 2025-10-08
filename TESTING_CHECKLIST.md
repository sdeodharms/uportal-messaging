# Java 21 Upgrade Testing & Validation Checklist

## Pre-Build Setup

### Environment Setup
- [ ] Java 21 JDK installed
  ```bash
  java -version
  # Expected: openjdk version "21.0.x" or similar
  ```

- [ ] Maven 3.9+ installed
  ```bash
  mvn -version
  # Expected: Apache Maven 3.9.x or higher
  ```

- [ ] Set JAVA_HOME environment variable
  ```powershell
  # PowerShell
  $env:JAVA_HOME="c:\Users\sdeodhar\.jdk\jdk-21.0.8"
  $env:Path="$env:JAVA_HOME\bin;$env:Path"
  ```

### Code Review
- [x] pom.xml updated to Spring Boot 3.4.0
- [x] Java version set to 21
- [x] All CVE-vulnerable dependencies updated
- [x] javax.* imports changed to jakarta.*
- [x] SpringBootServletInitializer import updated
- [x] Integration tests updated to JUnit 5
- [x] Maven plugins updated

---

## Build Validation

### Phase 1: Dependency Resolution
```bash
cd "c:\Users\sdeodhar\OneDrive - Microsoft\Learning\AppmodGH\uportal-messaging"
mvn dependency:tree
```

**Validation Points:**
- [ ] No dependency conflicts
- [ ] All dependencies resolve successfully
- [ ] No version conflicts with Spring Boot 3.4.0
- [ ] Jakarta EE dependencies included (not javax)

### Phase 2: Compilation
```bash
mvn clean compile
```

**Expected Results:**
- [ ] No compilation errors
- [ ] No "package javax.servlet does not exist" errors
- [ ] No "package javax.validation does not exist" errors
- [ ] All source files compile successfully

**Common Issues & Solutions:**
| Issue | Solution |
|-------|----------|
| javax.servlet not found | Ensure jakarta.servlet is in classpath |
| Validation API not found | Spring Boot 3.x includes jakarta.validation |
| SpringBootServletInitializer not found | Check import path is jakarta.* based |

### Phase 3: Test Compilation
```bash
mvn test-compile
```

**Expected Results:**
- [ ] All test files compile
- [ ] JUnit 5 classes found
- [ ] Mockito dependencies resolved
- [ ] Hamcrest matchers available

### Phase 4: Unit Testing
```bash
mvn test
```

**Test Files to Monitor:**
1. `IsMemberOfHeaderParserTest`
2. `MessagesControllerUnitTest`
3. `MessagesFromTextFileTest`
4. `ActionButtonTest`
5. `MessageArrayTest`
6. `MessageFilterTest`
7. `UserTest`
8. `ExpiredMessagePredicateTest`
9. `GoneLiveMessagePredicateTest`
10. `MessageIdPredicateTest`
11. `MessagesServiceTest`
12. `IsoDateTimeStringAfterPredicateTest`
13. `IsoDateTimeStringBeforePredicateTest`
14. `ExpiredMessageExceptionTest`
15. `PrematureMessageExceptionTest`
16. `ValidDateTest`

**Expected Results:**
- [ ] All tests pass
- [ ] No test failures
- [ ] No test errors
- [ ] Test coverage report generated

**Metrics to Track:**
- Total tests: ___
- Passed: ___
- Failed: ___
- Skipped: ___
- Success rate: ___%

### Phase 5: Integration Testing
```bash
mvn verify
```

**Integration Tests:**
1. `MessagesControllerIT`
2. `MessagesControllerTest`

**Expected Results:**
- [ ] Application context loads successfully
- [ ] Embedded Tomcat starts
- [ ] REST endpoints accessible
- [ ] JSON responses correct
- [ ] All integration tests pass

**Ports & URLs:**
- Random port assigned: ___
- Base URL: http://localhost:[port]
- Test endpoints working

### Phase 6: WAR Packaging
```bash
mvn clean package
```

**Expected Results:**
- [ ] WAR file created: `target/uportal-messaging-0.1.0-SNAPSHOT.war`
- [ ] WAR file size reasonable (check against baseline)
- [ ] WAR file contains all necessary classes
- [ ] META-INF/MANIFEST.MF correct

**WAR Contents to Verify:**
```bash
# Extract and check WAR contents
jar -tf target/uportal-messaging-0.1.0-SNAPSHOT.war | head -20
```

- [ ] WEB-INF/classes/ contains compiled classes
- [ ] WEB-INF/lib/ contains dependencies
- [ ] META-INF/ contains metadata
- [ ] No javax.* JARs present (should be jakarta.*)

---

## Code Quality Checks

### Static Analysis
```bash
# Check for remaining javax.* imports (should be none)
mvn dependency:tree | findstr /I "javax.servlet"
mvn dependency:tree | findstr /I "javax.validation"
```

**Expected Results:**
- [ ] No javax.servlet dependencies
- [ ] No javax.validation dependencies
- [ ] Only jakarta.* dependencies present

### Code Coverage
```bash
mvn clean verify jacoco:report
```

**Expected Results:**
- [ ] Coverage report generated: `target/site/jacoco/index.html`
- [ ] Coverage metrics comparable to baseline
- [ ] No significant coverage drops

**Coverage Metrics:**
- Line Coverage: ___%
- Branch Coverage: ___%
- Class Coverage: ___%

### Dependency Security Scan
```bash
mvn dependency:tree -Dverbose
```

**Verify:**
- [ ] commons-io version >= 2.14.0
- [ ] org.json version >= 20230227
- [ ] commons-lang3 version >= 3.18.0
- [ ] Spring Boot version = 3.4.0

---

## Runtime Validation

### Standalone Execution
```bash
# Run as Spring Boot application
cd target
java -jar uportal-messaging-0.1.0-SNAPSHOT.war
```

**Expected Results:**
- [ ] Application starts successfully
- [ ] No startup errors
- [ ] Spring Boot banner displays
- [ ] Tomcat starts on port 8080
- [ ] Application ready message appears

**Startup Logs to Check:**
- [ ] "Started Application in X seconds"
- [ ] No ERROR messages
- [ ] No WARN messages about deprecated APIs
- [ ] Correct Java version logged: "Java 21"

### Endpoint Testing

#### Health Check
```bash
curl http://localhost:8080/actuator/health
```
**Expected:** `{"status":"UP"}`

#### Messages Endpoint
```bash
curl http://localhost:8080/messages
```
**Expected:** JSON array of messages

#### Individual Message
```bash
curl http://localhost:8080/messages/{id}
```
**Expected:** JSON object for specific message

### Performance Testing

#### Startup Time
- Baseline (Java 8): ___ seconds
- Current (Java 21): ___ seconds
- Change: ___% (should be similar or better)

#### Response Time
```bash
# Measure endpoint response time
Measure-Command { curl http://localhost:8080/messages }
```
- Average response time: ___ ms
- Should be comparable to baseline

#### Memory Usage
```bash
# Check JVM memory usage
jps -v | findstr uportal
```
- Initial heap: ___ MB
- Max heap: ___ MB
- Should be similar to baseline

---

## Regression Testing

### Functional Tests

#### Test Case 1: Get All Messages
```bash
curl -X GET http://localhost:8080/messages \
  -H "Accept: application/json"
```
- [ ] Returns HTTP 200
- [ ] Returns valid JSON array
- [ ] Contains expected message fields

#### Test Case 2: Get Message by ID
```bash
curl -X GET http://localhost:8080/messages/1 \
  -H "Accept: application/json"
```
- [ ] Returns HTTP 200 for valid ID
- [ ] Returns HTTP 404 for invalid ID
- [ ] Message format correct

#### Test Case 3: Filter Messages by User
```bash
curl -X GET http://localhost:8080/messages \
  -H "isMemberOf: group1,group2" \
  -H "Accept: application/json"
```
- [ ] Returns HTTP 200
- [ ] Filters messages correctly
- [ ] Respects audience rules

#### Test Case 4: Date Filtering
```bash
curl -X GET http://localhost:8080/messages
```
- [ ] Only returns active messages
- [ ] Excludes expired messages
- [ ] Excludes premature messages

### Error Handling

#### Test Case 5: Invalid Message ID
```bash
curl -X GET http://localhost:8080/messages/invalid
```
- [ ] Returns HTTP 404
- [ ] Returns appropriate error message

#### Test Case 6: Forbidden Message
```bash
curl -X GET http://localhost:8080/messages/forbidden
```
- [ ] Returns HTTP 403 (if applicable)
- [ ] Error message appropriate

---

## Documentation Review

### Code Documentation
- [ ] README.md updated with Java 21 requirement
- [ ] Build instructions updated
- [ ] Deployment guide updated
- [ ] Developer setup guide updated

### Migration Documentation
- [x] MIGRATION_PLAN.md created
- [x] UPGRADE_SUMMARY.md created
- [x] TESTING_CHECKLIST.md created (this file)

### Changelog
- [ ] CHANGELOG.md updated with:
  - Java version upgrade
  - Spring Boot version upgrade
  - Security fixes (CVEs)
  - Breaking changes

---

## Deployment Validation

### Pre-Deployment Checklist
- [ ] All tests passing
- [ ] WAR file packaged successfully
- [ ] Documentation updated
- [ ] Rollback plan prepared
- [ ] Deployment window scheduled

### Deployment Steps
1. [ ] Backup current production deployment
2. [ ] Stop existing application
3. [ ] Deploy new WAR file
4. [ ] Start application
5. [ ] Monitor startup logs
6. [ ] Verify endpoints responding
7. [ ] Check application logs for errors
8. [ ] Perform smoke tests

### Post-Deployment Validation
- [ ] Application accessible
- [ ] All endpoints responding
- [ ] No errors in logs
- [ ] Performance acceptable
- [ ] User acceptance testing passed

---

## Rollback Procedures

### When to Rollback
- Critical functionality broken
- Severe performance degradation
- Security vulnerability introduced
- Data corruption detected

### Rollback Steps
1. [ ] Stop current application
2. [ ] Deploy previous WAR file backup
3. [ ] Start previous version
4. [ ] Verify application working
5. [ ] Document rollback reason
6. [ ] Plan remediation

### Rollback Verification
- [ ] Previous version running
- [ ] All functionality restored
- [ ] No data loss
- [ ] Users notified

---

## Issues Tracking

### Known Issues
| Issue | Severity | Status | Resolution |
|-------|----------|--------|------------|
| Example | Low | Open | In progress |

### Issues Found During Testing
| #  | Description | Severity | Found In | Status | Notes |
|----|-------------|----------|----------|--------|-------|
| 1  |             |          |          |        |       |
| 2  |             |          |          |        |       |
| 3  |             |          |          |        |       |

---

## Sign-Off

### Development Team
- [ ] All code changes reviewed
- [ ] All tests passing locally
- [ ] Code committed to version control
- [ ] Documentation complete

**Developer:** _______________ **Date:** ___________

### QA Team
- [ ] Test plan executed
- [ ] All test cases passed
- [ ] Performance acceptable
- [ ] Ready for deployment

**QA Lead:** _______________ **Date:** ___________

### DevOps Team
- [ ] Deployment scripts updated
- [ ] Infrastructure ready
- [ ] Monitoring configured
- [ ] Ready to deploy

**DevOps Lead:** _______________ **Date:** ___________

---

## Success Criteria Summary

### Must Have (Mandatory)
- ✅ All CVE vulnerabilities fixed
- ⏳ Application builds successfully
- ⏳ All tests pass (unit + integration)
- ⏳ Application deploys and runs
- ⏳ Core functionality working

### Should Have (Recommended)
- ⏳ Performance maintained or improved
- ⏳ Test coverage maintained
- ⏳ No new compiler warnings
- ⏳ Documentation updated
- ⏳ Deployment automated

### Nice to Have (Optional)
- ⏳ Code quality metrics improved
- ⏳ Build time reduced
- ⏳ Java 21 features adopted
- ⏳ Technical debt reduced

---

## Notes & Observations

### Build Notes
```
[Add notes about build process here]
```

### Test Notes
```
[Add notes about test execution here]
```

### Deployment Notes
```
[Add notes about deployment here]
```

### Performance Notes
```
[Add notes about performance observations here]
```

---

**Checklist Version:** 1.0  
**Created:** October 8, 2025  
**Last Updated:** October 8, 2025  
**Status:** 🔄 In Progress
