# Exercise 1: Create a Spring Web Project & Load Country from XML Configuration

## Overview

This exercise covers two foundational Spring activities:

- **Part A**: Create a Spring Boot Maven project (`spring-learn`) with SLF4J logging
- **Part B**: Load a `Country` bean from a Spring XML configuration file (`country.xml`) and display it using `ClassPathXmlApplicationContext`

---

## Project Structure

```
spring-learn/
├── pom.xml
└── src/
    └── main/
        ├── java/
        │   └── com/
        │       └── cognizant/
        │           └── springlearn/
        │               ├── SpringLearnApplication.java
        │               └── model/
        │                   └── Country.java
        └── resources/
            ├── application.properties
            └── country.xml
```

---

## Part A: Create Spring Web Project

### Step 1: Spring Initializr Setup

Go to **https://start.spring.io** and configure:

| Setting      | Value                         |
|--------------|-------------------------------|
| Project      | Maven Project                 |
| Language     | Java                          |
| Spring Boot  | 2.7.x                         |
| Group        | `com.cognizant`               |
| Artifact     | `spring-learn`                |
| Packaging    | Jar                           |
| Java         | 11                            |
| Dependencies | Spring Web, Spring Boot DevTools |

### Step 2: pom.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
             https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>2.7.5</version>
        <relativePath/>
    </parent>

    <groupId>com.cognizant</groupId>
    <artifactId>spring-learn</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <name>spring-learn</name>
    <description>Spring REST Hands-On Project</description>

    <properties>
        <java.version>11</java.version>
    </properties>

    <dependencies>

        <!-- Spring Web (includes Spring MVC, embedded Tomcat) -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>

        <!-- Spring Boot DevTools (hot reload during development) -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-devtools</artifactId>
            <scope>runtime</scope>
            <optional>true</optional>
        </dependency>

        <!-- Spring Context (for ClassPathXmlApplicationContext) -->
        <!-- Already included transitively by spring-boot-starter-web -->

        <!-- Spring Boot Test -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>

    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

---

## Part B: Load Country from Spring Configuration XML

### Step 3: Country.java (Model / Bean)

This class serves as both the **Spring bean** (configured in XML) and the **model** class. Notice that every constructor call and getter/setter invocation is logged at DEBUG level — this demonstrates Spring's bean lifecycle.

```java
package com.cognizant.springlearn.model;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

/**
 * Country model class.
 *
 * This class is configured as a Spring bean in country.xml.
 * Spring will:
 *   1. Call the no-arg constructor
 *   2. Call setCode() with "IN"
 *   3. Call setName() with "India"
 *
 * SLF4J logger is used to trace the Spring bean lifecycle.
 */
public class Country {

    private static final Logger LOGGER = LoggerFactory.getLogger(Country.class);

    private String code;
    private String name;

    /**
     * No-argument constructor.
     * Spring always needs a no-arg constructor to instantiate the bean.
     * Logged to show when Spring creates the object.
     */
    public Country() {
        LOGGER.debug("Inside Country Constructor");
    }

    // -------------------------
    // Getter and Setter Methods
    // -------------------------

    public String getCode() {
        LOGGER.debug("Inside getCode, code={}", code);
        return code;
    }

    public void setCode(String code) {
        LOGGER.debug("Inside setCode, code={}", code);
        this.code = code;
    }

    public String getName() {
        LOGGER.debug("Inside getName, name={}", name);
        return name;
    }

    public void setName(String name) {
        LOGGER.debug("Inside setName, name={}", name);
        this.name = name;
    }

    /**
     * String representation of Country for logging.
     */
    @Override
    public String toString() {
        return "Country{code='" + code + "', name='" + name + "'}";
    }
}
```

> **Why log in getters/setters?**
> This is a teaching pattern to demonstrate exactly when Spring calls these methods during bean initialization. In production code, you would not log inside getters/setters.

---

### Step 4: country.xml (Spring XML Configuration)

Place this file in `src/main/resources/` so it is available on the classpath.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="
           http://www.springframework.org/schema/beans
           http://www.springframework.org/schema/beans/spring-beans.xsd">

    <!--
        Define a Spring bean for Country.

        id       = The name used to look up this bean from the ApplicationContext
        class    = Fully qualified class name of the bean

        Spring will:
          1. Instantiate Country using the no-arg constructor
          2. Set 'code' property by calling setCode("IN")
          3. Set 'name' property by calling setName("India")

        This is called "Setter Injection" — the most common form of
        dependency injection using XML configuration.
    -->
    <bean id="country" class="com.cognizant.springlearn.model.Country">
        <property name="code" value="IN"/>
        <property name="name" value="India"/>
    </bean>

</beans>
```

### How XML Bean Definition Maps to Java

```
XML:  <bean id="country" class="com.cognizant.springlearn.model.Country">
Java: Country country = new Country();   // Spring calls no-arg constructor

XML:  <property name="code" value="IN"/>
Java: country.setCode("IN");             // Spring calls the setter

XML:  <property name="name" value="India"/>
Java: country.setName("India");          // Spring calls the setter
```

---

### Step 5: SpringLearnApplication.java

```java
package com.cognizant.springlearn;

import com.cognizant.springlearn.model.Country;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.support.ClassPathXmlApplicationContext;

/**
 * Main Spring Boot application class for spring-learn.
 *
 * Part A: Demonstrates SLF4J logging setup in a Spring Boot project.
 * Part B: Demonstrates loading a bean from XML configuration using
 *         ClassPathXmlApplicationContext.
 *
 * @SpringBootApplication: Enables auto-configuration, component scanning,
 *                         and marks this as the main configuration class.
 */
@SpringBootApplication
public class SpringLearnApplication {

    /**
     * SLF4J Logger setup.
     *
     * LoggerFactory.getLogger(Class) creates a logger named after the class.
     * In the logs, this will appear as the class's fully qualified name.
     *
     * SLF4J is a facade — Spring Boot's default implementation is Logback.
     */
    private static final Logger LOGGER = LoggerFactory.getLogger(SpringLearnApplication.class);

    public static void main(String[] args) {
        // Part A: Log that main has started
        LOGGER.info("Inside main");

        // Start the Spring Boot application
        SpringApplication.run(SpringLearnApplication.class, args);

        // Part B: Load the country bean from XML and display it
        displayCountry();
    }

    /**
     * Part B: Load the Country bean from country.xml using
     * ClassPathXmlApplicationContext and log it.
     *
     * ClassPathXmlApplicationContext:
     *   - Loads the Spring application context from an XML file on the classpath
     *   - Reads src/main/resources/country.xml
     *   - Instantiates and wires all beans defined in the XML
     *   - Provides getBean() to retrieve beans by id or type
     */
    private static void displayCountry() {
        LOGGER.debug("Inside displayCountry");

        // Step 1: Create the ApplicationContext from XML
        // country.xml is in src/main/resources/ — available on classpath root
        ClassPathXmlApplicationContext context =
                new ClassPathXmlApplicationContext("country.xml");

        // Step 2: Retrieve the 'country' bean by its id (defined in XML)
        // cast to Country type
        Country country = (Country) context.getBean("country");

        // Step 3: Log the country details
        LOGGER.debug("Country loaded from XML: {}", country);

        // Step 4: Close the context to release resources
        context.close();
    }
}
```

---

### Step 6: application.properties

```properties
# Application name
spring.application.name=spring-learn

# Server port (default is 8080)
server.port=8080

# Logging levels
# Set DEBUG for our package to see all debug logs
logging.level.com.cognizant.springlearn=DEBUG

# Set to WARN for Spring internals to reduce noise
logging.level.org.springframework=WARN
```

---

## How ClassPathXmlApplicationContext Works

```
main() calls displayCountry()
        |
        v
new ClassPathXmlApplicationContext("country.xml")
        |
        |  Spring reads country.xml from classpath
        v
Spring finds: <bean id="country" class="com.cognizant.springlearn.model.Country">
        |
        |  Spring calls: new Country()          --> logs "Inside Country Constructor"
        |  Spring calls: country.setCode("IN")  --> logs "Inside setCode, code=IN"
        |  Spring calls: country.setName("India")--> logs "Inside setName, name=India"
        v
context.getBean("country")
        |
        |  Returns the fully initialized Country object
        v
LOGGER.debug("Country loaded from XML: {}", country)
        |
        |  Calls country.toString() automatically
        v
Logs: Country{code='IN', name='India'}
        |
        v
context.close()  --> Releases all resources
```

---

## Expected Log Output

```
INFO  c.c.springlearn.SpringLearnApplication - Inside main

  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/
 :: Spring Boot ::               (v2.7.5)

INFO  c.c.springlearn.SpringLearnApplication - Started SpringLearnApplication in 1.823 seconds

DEBUG c.c.springlearn.SpringLearnApplication - Inside displayCountry
DEBUG c.c.springlearn.model.Country          - Inside Country Constructor
DEBUG c.c.springlearn.model.Country          - Inside setCode, code=IN
DEBUG c.c.springlearn.model.Country          - Inside setName, name=India
DEBUG c.c.springlearn.SpringLearnApplication - Country loaded from XML: Country{code='IN', name='India'}
```

---

## Key Concepts Explained

### SLF4J Logging

| Logger Method     | Use For                                         |
|-------------------|-------------------------------------------------|
| `LOGGER.trace()`  | Very fine-grained details (rarely used)        |
| `LOGGER.debug()`  | Developer-level debugging info                 |
| `LOGGER.info()`   | Application milestones (start, stop, major events) |
| `LOGGER.warn()`   | Potential issues that don't stop execution     |
| `LOGGER.error()`  | Errors that need attention                     |

### ClassPathXmlApplicationContext vs Other Context Types

| Context Type                      | Loads Config From                               |
|-----------------------------------|-------------------------------------------------|
| `ClassPathXmlApplicationContext`  | XML file on the classpath (src/main/resources/) |
| `FileSystemXmlApplicationContext` | XML file from the file system path              |
| `AnnotationConfigApplicationContext` | Java `@Configuration` classes               |
| `SpringApplication.run()`         | Auto-configured Spring Boot context             |

### Spring XML vs Annotation Configuration

| Feature              | XML Configuration                  | Annotation Configuration           |
|----------------------|------------------------------------|------------------------------------|
| Bean definition      | `<bean>` tags                      | `@Component`, `@Service`, `@Bean`  |
| Dependency injection | `<property>` tags                  | `@Autowired`, `@Inject`            |
| Flexibility          | External — no recompile needed     | Internal — in source code          |
| Readability          | Verbose but explicit               | Concise                            |
| Modern usage         | Legacy projects                    | Preferred in Spring Boot           |

---

## Common Issues and Solutions

| Problem | Cause | Solution |
|---------|-------|---------|
| `FileNotFoundException: country.xml` | File not in resources folder | Place `country.xml` in `src/main/resources/` |
| `NoSuchBeanDefinitionException: country` | Bean id mismatch | Check `id="country"` in XML matches `getBean("country")` |
| No DEBUG logs visible | Logging level not set | Add `logging.level.com.cognizant.springlearn=DEBUG` to properties |
| `ClassNotFoundException: Country` | Wrong package in `class` attribute | Verify fully qualified class name in `<bean class=...>` |
