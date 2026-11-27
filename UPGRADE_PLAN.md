# Java 21 Upgrade Plan for Simple Pharmacy Application

## Executive Summary

This document outlines the required changes to upgrade the Simple Pharmacy Struts 2 application from Java 8 to Java 21. The application currently uses Struts 2.5.30, WebSphere Application Server dependencies, and a mix of javax/jakarta namespaces.

---

## 1. Build and Plugin Changes

### 1.1 Maven Compiler Configuration

**Current State:**
```xml
<maven.compiler.target>25</maven.compiler.target>
<maven.compiler.source>25</maven.compiler.source>
```

**Issues:**
- The current pom.xml shows Java 25 (incorrect/future version)
- Parent pom has Java 8 profile as default but module pom overrides to 25

**Required Changes:**
```xml
<properties>
    <maven.compiler.source>21</maven.compiler.source>
    <maven.compiler.target>21</maven.compiler.target>
    <maven.compiler.release>21</maven.compiler.release>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
</properties>
```

### 1.2 Maven Compiler Plugin

**Current Version:** 3.16.0 ✅ (Compatible with Java 21)

**Configuration Update Required:**
```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-compiler-plugin</artifactId>
    <version>3.16.0</version>
    <configuration>
        <release>21</release>
        <compilerArgs>
            <arg>-parameters</arg>
        </compilerArgs>
    </configuration>
</plugin>
```

### 1.3 Maven Surefire Plugin

**Current Version:** 3.5.6 ✅ (Compatible with Java 21)

**Current Configuration Issues:**
- Uses `--add-opens` flags for Java 9+ module system
- These are necessary for Mockito/ByteBuddy with Java 21

**Recommended Configuration:**
```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-surefire-plugin</artifactId>
    <version>3.5.6</version>
    <configuration>
        <argLine>
            --add-opens java.base/java.lang=ALL-UNNAMED
            --add-opens java.base/java.lang.reflect=ALL-UNNAMED
            --add-opens java.base/java.util=ALL-UNNAMED
            --add-opens java.base/java.text=ALL-UNNAMED
            --add-opens java.base/java.net=ALL-UNNAMED
            --add-opens java.base/sun.net.www.protocol.http=ALL-UNNAMED
            -Dnet.bytebuddy.experimental=true
        </argLine>
    </configuration>
</plugin>
```

### 1.4 Other Plugins

| Plugin | Current Version | Java 21 Compatible | Action Required |
|--------|----------------|-------------------|-----------------|
| maven-war-plugin | 3.5.1 | ✅ Yes | None |
| jacoco-maven-plugin | 0.8.16 | ✅ Yes | None |
| spotbugs-maven-plugin | 4.9.8.5 | ✅ Yes | None |
| dependency-check-maven | 8.2.1 | ✅ Yes | None |

---

## 2. javax → jakarta Namespace Migration

### 2.1 Current Dependency Analysis

**Mixed Namespace Issue Detected:**

| Dependency | Current Namespace | Status |
|------------|------------------|--------|
| jakarta.servlet-api (6.0.0) | jakarta.servlet | ✅ Correct |
| jakarta.servlet.jsp-api (3.1.1) | jakarta.servlet.jsp | ✅ Correct |
| jstl (1.2) | javax.servlet | ❌ **INCOMPATIBLE** |

### 2.2 Required Dependency Changes

**CRITICAL: Replace javax.servlet JSTL with Jakarta version**

**Remove:**
```xml
<dependency>
    <groupId>javax.servlet</groupId>
    <artifactId>jstl</artifactId>
    <version>1.2</version>
</dependency>
```

**Add:**
```xml
<dependency>
    <groupId>jakarta.servlet.jsp.jstl</groupId>
    <artifactId>jakarta.servlet.jsp.jstl-api</artifactId>
    <version>3.0.0</version>
</dependency>
<dependency>
    <groupId>org.glassfish.web</groupId>
    <artifactId>jakarta.servlet.jsp.jstl</artifactId>
    <version>3.0.1</version>
</dependency>
```

### 2.3 Source Code Impact

**Files Using Servlet API:**
- `DashboardAction.java` - Uses `jakarta.servlet.http.*` ✅ Already migrated
- All Action classes extend Struts ActionSupport (no direct servlet imports)

**JSP Files Impact:**
- All JSP files in `/WEB-INF/content/` will need taglib URI updates
- Change from: `http://java.sun.com/jsp/jstl/core`
- Change to: `jakarta.tags.core`

**Example JSP Update:**
```jsp
<!-- OLD -->
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %>

<!-- NEW -->
<%@ taglib prefix="c" uri="jakarta.tags.core" %>
```

### 2.4 WebSphere Compatibility

**Current Dependency:**
```xml
<dependency>
    <groupId>com.ibm.websphere.appserver</groupId>
    <artifactId>was_public</artifactId>
    <version>9.0.0</version>
    <scope>provided</scope>
</dependency>
```

**Issue:** WebSphere 9.0.0 uses Java EE 8 (javax namespace)

**Required Action:**
- Upgrade to **WebSphere Liberty 24.0.0.3+** or **WebSphere Traditional 9.0.5.18+** for Jakarta EE 10 support
- Or use **Open Liberty 24.0.0.3+** for full Jakarta EE 10 compatibility
- Update dependency to match target runtime

---

## 3. Struts 2.5.30 Compatibility Issues

### 3.1 Struts 2 and Java 21

**Current Version:** 2.5.30

**Compatibility Status:** ⚠️ **PARTIAL COMPATIBILITY**

### 3.2 Known Issues

1. **OGNL Expression Language**
   - Struts 2.5.30 uses OGNL 3.2.x
   - May have issues with Java 21's stricter reflection rules
   - **Recommendation:** Upgrade to Struts 2.5.33 (latest stable)

2. **Javassist Dependency**
   - Current override: 3.29.2-GA ✅ Good
   - This version supports Java 21

3. **ASM Dependency**
   - Struts 2.5.30 uses ASM 9.x
   - ASM 9.5+ required for full Java 21 support
   - **Action:** Verify transitive dependency versions

### 3.3 Recommended Struts Upgrade

```xml
<properties>
    <struts2.version>2.5.33</struts2.version>
</properties>

<dependencyManagement>
    <dependencies>
        <!-- Ensure latest Javassist -->
        <dependency>
            <groupId>org.javassist</groupId>
            <artifactId>javassist</artifactId>
            <version>3.30.2-GA</version>
        </dependency>
        <!-- Ensure ASM 9.6+ for Java 21 -->
        <dependency>
            <groupId>org.ow2.asm</groupId>
            <artifactId>asm</artifactId>
            <version>9.7</version>
        </dependency>
    </dependencies>
</dependencyManagement>
```

### 3.4 Struts Configuration Review

**File:** `src/main/resources/struts.xml`

**Current Configuration:**
- Uses Struts 2.5 DTD ✅
- Development mode enabled (should be disabled in production)
- Convention plugin in use

**No changes required** for Java 21, but consider:
- Disable `struts.devMode` in production
- Review security settings for production deployment

---

## 4. Deprecated and Removed JDK APIs

### 4.1 Code Analysis Results

#### 4.1.1 URLEncoder Usage (MedicineAction.java)

**Location:** `MedicineAction.java:51-56`

```java
try {
    medicineId = URLEncoder.encode(medicineId, "UTF-8");
} catch (UnsupportedEncodingException e) {
    throw new RuntimeException("UTF-8 encoding not supported", e);
}
```

**Status:** ✅ **COMPATIBLE**
- `URLEncoder.encode(String, String)` is NOT deprecated in Java 21
- However, Java 10+ introduced `URLEncoder.encode(String, Charset)`

**Recommended Modernization:**
```java
import java.nio.charset.StandardCharsets;

// Modern approach (no exception handling needed)
medicineId = URLEncoder.encode(medicineId, StandardCharsets.UTF_8);
```

#### 4.1.2 Undefined Class Reference

**Location:** `DashboardAction.java:73`

```java
IO.println("Logout successfull");
```

**Issue:** ❌ **COMPILATION ERROR**
- Class `IO` is not imported and doesn't exist in standard Java
- This will fail compilation

**Required Fix:**
```java
// Replace with standard logging
System.out.println("Logout successful");
// Or better, use proper logging framework
logger.info("Logout successful");
```

#### 4.1.3 Unused Import

**Location:** `DashboardAction.java:10`

```java
import org.apache.commons.lang3.ObjectUtils.Null;
```

**Issue:** ⚠️ **UNUSED IMPORT**
- Not used anywhere in the code
- Should be removed

#### 4.1.4 Date and Calendar Usage

**Locations:** Multiple files use `java.util.Date` and `java.util.Calendar`

**Status:** ⚠️ **LEGACY API (Not Deprecated)**
- `Date` and `Calendar` are not deprecated but considered legacy
- Java 8+ recommends `java.time` API

**Recommended Modernization:**
```java
// OLD (PrescriptionAction.java)
Date prescDate = new Date();
Calendar cal = Calendar.getInstance();
cal.setTime(prescDate);
cal.add(Calendar.DAY_OF_MONTH, 30);
Date expiryDate = cal.getTime();

// NEW (Java 21 best practice)
LocalDate prescDate = LocalDate.now();
LocalDate expiryDate = prescDate.plusDays(30);
```

**Impact:** Model classes would need to change from `Date` to `LocalDate` or `Instant`

#### 4.1.5 Serialization

**All model classes use:**
```java
@Serial
private static final long serialVersionUID = 1L;
```

**Status:** ✅ **COMPATIBLE**
- `@Serial` annotation introduced in Java 14
- Fully supported in Java 21
- No changes needed

### 4.2 Removed APIs Check

**APIs Removed in Java 11-21:**

| Removed API | Used in Code? | Impact |
|-------------|---------------|--------|
| `sun.misc.BASE64Encoder` | ❌ No | None |
| `java.security.acl` package | ❌ No | None |
| `javax.activation` | ❌ No | None |
| `java.xml.ws` (JAX-WS) | ❌ No | None |
| `java.xml.bind` (JAXB) | ❌ No | None |
| `java.corba` | ❌ No | None |
| `Thread.stop()`, `Thread.destroy()` | ❌ No | None |
| `finalize()` method | ❌ No | None |
| Security Manager | ❌ No | None |

**Result:** ✅ No removed APIs detected in current codebase

### 4.3 New Java 21 Features to Consider

**Optional Enhancements:**

1. **Pattern Matching for switch** (Java 21)
2. **Record Patterns** (Java 21)
3. **Virtual Threads** (Java 21) - Could improve servlet performance
4. **Sequenced Collections** (Java 21)
5. **String Templates** (Preview in Java 21)

---

## 5. Test Framework Impacts

### 5.1 Current Test Dependencies

| Dependency | Version | Java 21 Compatible |
|------------|---------|-------------------|
| junit-jupiter | 5.9.3 | ⚠️ Upgrade to 5.10.1+ |
| mockito-core | 5.17.0 | ✅ Yes |
| mockito-junit-jupiter | 5.17.0 | ✅ Yes |
| assertj-core | 3.24.2 | ⚠️ Upgrade to 3.25.1+ |

### 5.2 Required Test Dependency Updates

```xml
<!-- JUnit 5 - Upgrade for Java 21 -->
<dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter</artifactId>
    <version>5.10.3</version>
    <scope>test</scope>
</dependency>

<!-- Mockito - Current version OK, but latest recommended -->
<dependency>
    <groupId>org.mockito</groupId>
    <artifactId>mockito-core</artifactId>
    <version>5.14.2</version>
    <scope>test</scope>
</dependency>

<dependency>
    <groupId>org.mockito</groupId>
    <artifactId>mockito-junit-jupiter</artifactId>
    <version>5.14.2</version>
    <scope>test</scope>
</dependency>

<!-- AssertJ - Upgrade for Java 21 -->
<dependency>
    <groupId>org.assertj</groupId>
    <artifactId>assertj-core</artifactId>
    <version>3.26.3</version>
    <scope>test</scope>
</dependency>
```

### 5.3 Test Code Analysis

**Files Reviewed:**
- `MedicineTest.java` - ✅ No issues
- `MedicineRepositoryTest.java` - ✅ No issues

**Findings:**
- Tests use modern JUnit 5 annotations (`@Test`, `@BeforeEach`)
- AssertJ fluent assertions used correctly
- No deprecated test APIs detected

**One Issue Found:**
```java
// MedicineRepositoryTest.java:71
assertThat(results.getFirst().getName()).containsIgnoringCase(searchQuery);
```

**Note:** `List.getFirst()` is a Java 21 feature (Sequenced Collections)
- This code already uses Java 21 features!
- Confirms the codebase is partially Java 21 ready

### 5.4 Test Execution Configuration

**Current Surefire argLine is correct for Java 21:**
```xml
<argLine>
    --add-opens java.base/java.lang=ALL-UNNAMED
    --add-opens java.base/java.lang.reflect=ALL-UNNAMED
    --add-opens java.base/jdk.internal.misc=ALL-UNNAMED
    --add-opens java.base/jdk.internal.reflect=ALL-UNNAMED
    -Dnet.bytebuddy.experimental=true
</argLine>
```

**Additional opens may be needed:**
```xml
<argLine>
    --add-opens java.base/java.lang=ALL-UNNAMED
    --add-opens java.base/java.lang.reflect=ALL-UNNAMED
    --add-opens java.base/java.util=ALL-UNNAMED
    --add-opens java.base/java.text=ALL-UNNAMED
    --add-opens java.base/java.net=ALL-UNNAMED
    -Dnet.bytebuddy.experimental=true
</argLine>
```

---

## 6. Migration Checklist

### Phase 1: Preparation (Low Risk)
- [ ] Update Maven compiler plugin configuration to Java 21
- [ ] Update test dependencies (JUnit, AssertJ)
- [ ] Run dependency analysis: `mvn dependency:tree`
- [ ] Document current test coverage baseline

### Phase 2: Dependency Updates (Medium Risk)
- [ ] Replace javax.servlet JSTL with Jakarta JSTL
- [ ] Update Struts 2 to version 2.5.33
- [ ] Update Javassist to 3.30.2-GA
- [ ] Add ASM 9.7 dependency management
- [ ] Verify WebSphere/Liberty version compatibility

### Phase 3: Code Changes (Medium Risk)
- [ ] Fix `IO.println()` compilation error in DashboardAction
- [ ] Remove unused import in DashboardAction
- [ ] Modernize URLEncoder usage (optional)
- [ ] Update JSP taglib URIs from javax to jakarta
- [ ] Consider migrating Date/Calendar to java.time API (optional)

### Phase 4: Testing (High Priority)
- [ ] Run full test suite with Java 21
- [ ] Test on target WebSphere/Liberty version
- [ ] Perform integration testing
- [ ] Load testing with Java 21 runtime
- [ ] Security scanning with updated dependencies

### Phase 5: Deployment (Production)
- [ ] Update CI/CD pipeline to Java 21
- [ ] Update Dockerfile/container images
- [ ] Update deployment documentation
- [ ] Plan rollback strategy
- [ ] Monitor performance metrics post-upgrade

---

## 7. Risk Assessment

### High Risk Items
1. **javax → jakarta namespace migration** - Requires JSP file updates
2. **WebSphere version compatibility** - May require infrastructure upgrade
3. **Struts 2 OGNL behavior changes** - Potential runtime issues

### Medium Risk Items
1. **Test framework updates** - May expose hidden test issues
2. **Compilation error in DashboardAction** - Requires immediate fix
3. **Third-party library compatibility** - Need thorough testing

### Low Risk Items
1. **Maven plugin updates** - Well-tested, stable versions
2. **URLEncoder modernization** - Optional, backward compatible
3. **Date/Calendar API** - Optional modernization

---

## 8. Estimated Effort

| Phase | Effort | Duration |
|-------|--------|----------|
| Preparation & Analysis | 4 hours | 0.5 days |
| Dependency Updates | 8 hours | 1 day |
| Code Changes | 16 hours | 2 days |
| Testing & Validation | 24 hours | 3 days |
| Documentation | 8 hours | 1 day |
| **Total** | **60 hours** | **7.5 days** |

---

## 9. Recommendations

### Immediate Actions
1. **Fix compilation error** in `DashboardAction.java` (IO.println)
2. **Update pom.xml** to correct Java version (currently shows 25)
3. **Verify WebSphere target version** supports Jakarta EE 10

### Short-term Actions
1. **Upgrade Struts 2** to 2.5.33 for better Java 21 support
2. **Migrate JSTL** from javax to jakarta namespace
3. **Update test dependencies** to latest stable versions

### Long-term Considerations
1. **Modernize Date/Time API** to java.time package
2. **Consider Virtual Threads** for improved concurrency (Java 21 feature)
3. **Evaluate migration to Struts 6** (full Jakarta EE support) or Spring Boot
4. **Implement proper logging framework** instead of System.out/IO.println

---

## 10. Success Criteria

✅ Application compiles successfully with Java 21
✅ All unit tests pass with Java 21 runtime
✅ Application deploys successfully to target WebSphere/Liberty
✅ No runtime errors related to deprecated/removed APIs
✅ Performance metrics meet or exceed Java 8 baseline
✅ Security scan shows no new vulnerabilities

---

## Appendix A: Reference Links

- [Java 21 Release Notes](https://www.oracle.com/java/technologies/javase/21-relnotes.html)
- [Struts 2.5.33 Release Notes](https://struts.apache.org/announce-2023#a20231208)
- [Jakarta EE 10 Migration Guide](https://jakarta.ee/specifications/platform/10/)
- [WebSphere Liberty Jakarta EE 10 Support](https://www.ibm.com/docs/en/was-liberty/nd?topic=overview-jakarta-ee-10)

---

**Document Version:** 1.0  
**Last Updated:** 2026-11-26  
**Prepared By:** Bob Shell - Java Modernization Analysis
