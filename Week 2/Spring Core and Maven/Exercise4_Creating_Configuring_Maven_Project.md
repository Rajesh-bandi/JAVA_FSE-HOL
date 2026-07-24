# Exercise 4: Creating and Configuring a Maven Project

## Overview

This exercise guides you through setting up a complete **Maven project** for the Library Management application with Spring Context, Spring AOP, and Spring WebMVC dependencies, along with proper Maven Compiler Plugin configuration for **Java 1.8**.

---

## 1. Complete `pom.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="
             http://maven.apache.org/POM/4.0.0
             http://maven.apache.org/xsd/maven-4.0.0.xsd">

    <!-- ============================================================ -->
    <!--  Project Coordinates                                         -->
    <!--  These three elements uniquely identify your project in      -->
    <!--  the Maven ecosystem (GroupId:ArtifactId:Version = GAV).    -->
    <!-- ============================================================ -->
    <modelVersion>4.0.0</modelVersion>

    <!-- GroupId: typically your reverse domain name -->
    <groupId>com.library</groupId>

    <!-- ArtifactId: the project/module name, no spaces -->
    <artifactId>LibraryManagement</artifactId>

    <!-- Version: use SNAPSHOT during development, remove for releases -->
    <version>1.0.0-SNAPSHOT</version>

    <!-- Packaging type: jar (default), war, pom -->
    <packaging>jar</packaging>

    <!-- Human-readable project info (optional but recommended) -->
    <name>Library Management System</name>
    <description>Spring-based library management application</description>

    <!-- ============================================================ -->
    <!--  Properties: centralize versions to avoid repetition         -->
    <!--  Reference with ${property.name} syntax below               -->
    <!-- ============================================================ -->
    <properties>
        <!-- Java version for compilation -->
        <maven.compiler.source>1.8</maven.compiler.source>
        <maven.compiler.target>1.8</maven.compiler.target>

        <!-- Encoding: prevents "platform encoding" warnings -->
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <project.reporting.outputEncoding>UTF-8</project.reporting.outputEncoding>

        <!-- Spring version: update in ONE place to upgrade all Spring jars -->
        <spring.version>5.3.20</spring.version>
    </properties>

    <!-- ============================================================ -->
    <!--  Dependencies                                                -->
    <!-- ============================================================ -->
    <dependencies>

        <!-- -------------------------------------------------------- -->
        <!-- 1. Spring Context                                        -->
        <!--    Provides: ApplicationContext, bean lifecycle,         -->
        <!--    classpath scanning, event publishing, i18n            -->
        <!--    Transitively includes: spring-core, spring-beans,     -->
        <!--    spring-expression, spring-aop                        -->
        <!-- -------------------------------------------------------- -->
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-context</artifactId>
            <version>${spring.version}</version>
        </dependency>

        <!-- -------------------------------------------------------- -->
        <!-- 2. Spring AOP                                            -->
        <!--    Provides: Aspect-Oriented Programming support         -->
        <!--    Use cases: logging, transaction management,           -->
        <!--    security cross-cutting concerns                       -->
        <!--    Requires AspectJ for full @Aspect annotation support  -->
        <!-- -------------------------------------------------------- -->
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-aop</artifactId>
            <version>${spring.version}</version>
        </dependency>

        <!-- AspectJ Weaver: needed for @Aspect annotations with Spring AOP -->
        <dependency>
            <groupId>org.aspectj</groupId>
            <artifactId>aspectjweaver</artifactId>
            <version>1.9.9.1</version>
        </dependency>

        <!-- -------------------------------------------------------- -->
        <!-- 3. Spring WebMVC                                         -->
        <!--    Provides: DispatcherServlet, @Controller,             -->
        <!--    @RequestMapping, ModelAndView, REST support           -->
        <!--    Required for building Spring MVC web applications     -->
        <!-- -------------------------------------------------------- -->
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-webmvc</artifactId>
            <version>${spring.version}</version>
        </dependency>

        <!-- -------------------------------------------------------- -->
        <!-- 4. Servlet API (provided by app server, not bundled)     -->
        <!--    scope="provided": available at compile-time but       -->
        <!--    NOT included in the final JAR/WAR                    -->
        <!-- -------------------------------------------------------- -->
        <dependency>
            <groupId>javax.servlet</groupId>
            <artifactId>javax.servlet-api</artifactId>
            <version>4.0.1</version>
            <scope>provided</scope>
        </dependency>

        <!-- -------------------------------------------------------- -->
        <!-- 5. JUnit 5 for unit testing                              -->
        <!--    scope="test": only on classpath during test phase     -->
        <!-- -------------------------------------------------------- -->
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter-engine</artifactId>
            <version>5.9.1</version>
            <scope>test</scope>
        </dependency>

        <!-- Spring Test: for integration testing with ApplicationContext -->
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-test</artifactId>
            <version>${spring.version}</version>
            <scope>test</scope>
        </dependency>

    </dependencies>

    <!-- ============================================================ -->
    <!--  Build Plugins                                               -->
    <!-- ============================================================ -->
    <build>
        <plugins>

            <!-- ---------------------------------------------------- -->
            <!-- Maven Compiler Plugin                                  -->
            <!-- Configures the Java compiler version used during      -->
            <!-- the compile and test-compile phases.                  -->
            <!-- Without this, Maven defaults to Java 1.5 compatibility-->
            <!-- ---------------------------------------------------- -->
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.10.1</version>
                <configuration>
                    <!-- Source: Java version of your .java source files -->
                    <source>1.8</source>
                    <!-- Target: bytecode version of compiled .class files -->
                    <target>1.8</target>
                    <!-- Encoding for source files -->
                    <encoding>UTF-8</encoding>
                    <!-- Show all compiler warnings -->
                    <showWarnings>true</showWarnings>
                    <showDeprecation>true</showDeprecation>
                </configuration>
            </plugin>

            <!-- ---------------------------------------------------- -->
            <!-- Maven Surefire Plugin                                  -->
            <!-- Runs unit tests during the 'test' phase               -->
            <!-- Configured here to support JUnit 5                    -->
            <!-- ---------------------------------------------------- -->
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-surefire-plugin</artifactId>
                <version>2.22.2</version>
            </plugin>

            <!-- ---------------------------------------------------- -->
            <!-- Maven JAR Plugin                                       -->
            <!-- Configures the output JAR during the 'package' phase  -->
            <!-- ---------------------------------------------------- -->
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-jar-plugin</artifactId>
                <version>3.3.0</version>
                <configuration>
                    <archive>
                        <manifest>
                            <!-- Specifies the main class for executable JARs -->
                            <mainClass>com.library.main.LibraryManagementApplication</mainClass>
                        </manifest>
                    </archive>
                </configuration>
            </plugin>

        </plugins>
    </build>

</project>
```

---

## 2. Maven Standard Directory Layout

Maven enforces a **convention-over-configuration** project layout. Every Maven project follows this exact structure:

```
LibraryManagement/                    <-- Project root (where pom.xml lives)
├── pom.xml                           <-- Project Object Model: config & dependencies
│
└── src/
    ├── main/                         <-- PRODUCTION source code & resources
    │   ├── java/                     <-- Java source files (.java)
    │   │   └── com/
    │   │       └── library/
    │   │           ├── main/
    │   │           │   └── LibraryManagementApplication.java
    │   │           ├── service/
    │   │           │   └── BookService.java
    │   │           └── repository/
    │   │               └── BookRepository.java
    │   │
    │   └── resources/                <-- Non-Java resources (config, XML, properties)
    │       ├── applicationContext.xml
    │       └── logback.xml
    │
    └── test/                         <-- TEST source code & resources
        ├── java/                     <-- Test class files (.java)
        │   └── com/
        │       └── library/
        │           └── service/
        │               └── BookServiceTest.java
        └── resources/                <-- Test-specific configs (e.g., test DB)
            └── applicationContext-test.xml
```

| Directory | Purpose |
|---|---|
| `src/main/java` | All production Java source files |
| `src/main/resources` | XML configs, properties files, logback.xml — included in classpath |
| `src/test/java` | JUnit test classes — NOT included in production JAR |
| `src/test/resources` | Test-only configs (e.g., in-memory H2 database setup) |
| `target/` | Maven's output directory — compiled classes, JARs (auto-generated, not committed) |

---

## 3. Dependency Explanations

### `spring-context`
The **core dependency** for any Spring application. It provides:
- `ApplicationContext` — the Spring IoC container
- Bean lifecycle callbacks (`@PostConstruct`, `@PreDestroy`)
- `@Component`, `@Service`, `@Repository` stereotype annotations
- Classpath scanning and auto-wiring
- Resource loading (`ClassPathResource`, `FileSystemResource`)

> Transitively pulls in: `spring-core`, `spring-beans`, `spring-expression`, `spring-aop`.

### `spring-aop`
Enables **Aspect-Oriented Programming** in Spring:
- `@Aspect`, `@Before`, `@After`, `@Around`, `@AfterReturning`, `@AfterThrowing`
- Used by Spring internally for `@Transactional`, `@Cacheable`, `@Async`
- Works via **proxy-based** AOP (no bytecode modification needed)

### `spring-webmvc`
Provides the **Spring MVC web framework**:
- `DispatcherServlet` — the front controller
- `@Controller`, `@RestController`, `@RequestMapping`
- View resolution, model-view separation
- `@ResponseBody` / `ResponseEntity` for REST APIs
- `@PathVariable`, `@RequestParam`, `@RequestBody`

### AspectJ Weaver
Required when using `@Aspect` annotation-based AOP. Without it, Spring falls back to limited AOP support.

### Servlet API (`provided` scope)
The `javax.servlet-api` JAR is already bundled with your application server (Tomcat, Jetty, WildFly). `scope=provided` tells Maven:
- Include it during compilation (so code compiles)
- Do NOT include it in the WAR (to avoid conflicts at runtime)

---

## 4. Maven Dependency Scopes

| Scope | Compile | Test | Runtime JAR | Description |
|---|---|---|---|---|
| `compile` | YES | YES | YES | Default; available everywhere |
| `test` | NO | YES | NO | Only for unit/integration tests |
| `provided` | YES | YES | NO | Provided by the container/JDK at runtime |
| `runtime` | NO | YES | YES | Not needed to compile, only at runtime |
| `system` | YES | YES | NO | Like provided but requires explicit local path |

---

## 5. Maven Build Lifecycle — Key Commands

Maven has three built-in lifecycles. The **default** lifecycle is the most important:

```
validate --> compile --> test --> package --> verify --> install --> deploy
```

### Common Commands

```bash
# Compile all source code (src/main/java)
mvn compile

# Run all unit tests (src/test/java)
mvn test

# Delete the target/ directory (removes all compiled output)
mvn clean

# Clean + compile + test + create JAR in target/
mvn clean package

# Install the JAR into your local Maven repository (~/.m2/repository)
mvn install

# Download all dependencies without building
mvn dependency:resolve

# Show the full dependency tree (useful for diagnosing version conflicts)
mvn dependency:tree

# Skip tests during packaging (use sparingly)
mvn clean package -DskipTests

# Show effective pom.xml after inheritance/interpolation
mvn help:effective-pom
```

### What `mvn clean package` produces

```
target/
├── classes/                          <-- Compiled production classes
│   └── com/library/.../*.class
├── test-classes/                     <-- Compiled test classes
│   └── com/library/.../*Test.class
├── surefire-reports/                 <-- Test results (XML + TXT)
│   └── TEST-com.library.*.xml
└── LibraryManagement-1.0.0-SNAPSHOT.jar  <-- The packaged JAR
```

---

## 6. Maven Compiler Plugin — Deep Dive

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-compiler-plugin</artifactId>
    <version>3.10.1</version>
    <configuration>
        <source>1.8</source>   <!-- Allows Java 8 syntax (lambdas, streams, etc.) -->
        <target>1.8</target>   <!-- Generates .class files compatible with JDK 8 JVM -->
    </configuration>
</plugin>
```

| Configuration | Effect |
|---|---|
| `<source>1.8</source>` | Compiler accepts Java 8 language features (lambdas, `Optional`, etc.) |
| `<target>1.8</target>` | Bytecode targets JVM 1.8 — will not run on JVM older than 1.8 |
| Mismatch (e.g., source=11, target=8) | Maven will warn or error — keep them in sync |

**Alternative using `<properties>` (equivalent, cleaner):**
```xml
<properties>
    <maven.compiler.source>1.8</maven.compiler.source>
    <maven.compiler.target>1.8</maven.compiler.target>
</properties>
```

---

## 7. Sample `BookServiceTest.java` — Using Spring Test

```java
package com.library.service;

import com.library.repository.BookRepository;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

/**
 * Unit tests for BookService.
 * Uses plain JUnit 5 without loading the Spring context
 * for fast, isolated unit testing.
 */
class BookServiceTest {

    private BookService bookService;
    private BookRepository bookRepository;

    @BeforeEach
    void setUp() {
        // Create real instances — no Spring context needed for unit tests
        bookRepository = new BookRepository();
        bookService = new BookService();
        bookService.setBookRepository(bookRepository);  // manual DI in tests
    }

    @Test
    void testGetBook_validId_returnsTitle() {
        String result = bookService.getBook(1);
        assertNotNull(result, "Book should not be null");
        assertTrue(result.contains("Clean Code"), "Book 1 should be 'Clean Code'");
    }

    @Test
    void testGetBook_invalidId_throwsException() {
        assertThrows(IllegalArgumentException.class, () -> bookService.getBook(-1),
            "Negative ID should throw IllegalArgumentException");
    }

    @Test
    void testAddNewBook_valid_increasesCount() {
        int initialCount = bookService.getTotalBookCount();
        bookService.addNewBook(99, "Test Driven Development - Kent Beck");
        assertEquals(initialCount + 1, bookService.getTotalBookCount(),
            "Book count should increase by 1 after adding");
    }

    @Test
    void testAddNewBook_blankTitle_throwsException() {
        assertThrows(IllegalArgumentException.class,
            () -> bookService.addNewBook(10, "  "),
            "Blank title should throw IllegalArgumentException");
    }
}
```

---

## 8. Key Takeaways

| Concept | Detail |
|---|---|
| **GAV coordinates** | Every Maven artifact is uniquely identified by `groupId:artifactId:version` |
| **`<properties>`** | Centralizing versions prevents version mismatches across related dependencies |
| **Transitive deps** | `spring-context` automatically pulls in `spring-core`, `spring-beans`, etc. |
| **`scope=provided`** | Compile-time dependency NOT bundled in the artifact (e.g., Servlet API, Lombok) |
| **Standard layout** | Maven's convention eliminates the need to configure source/resource directories |
| **Compiler plugin** | Always explicitly set `<source>` and `<target>` to avoid defaulting to Java 5 |
| **`mvn clean package`** | The most common command — compiles, tests, and packages your application |
| **`target/` directory** | Auto-generated; add to `.gitignore` — never commit compiled output |
