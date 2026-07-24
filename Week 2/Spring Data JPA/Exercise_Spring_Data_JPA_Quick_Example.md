# Exercise: Spring Data JPA – Quick Example

## Overview

This exercise demonstrates setting up a **Spring Boot** project (`orm-learn`) that uses **Spring Data JPA** with a **MySQL** database. You will create a `Country` entity, a JPA repository, a service layer, and verify everything works by logging results in the main application class.

---

## Project Structure

```
orm-learn/
├── pom.xml
└── src/
    └── main/
        ├── java/
        │   └── com/
        │       └── cognizant/
        │           └── ormlearn/
        │               ├── OrmLearnApplication.java
        │               ├── model/
        │               │   └── Country.java
        │               ├── repository/
        │               │   └── CountryRepository.java
        │               └── service/
        │                   └── CountryService.java
        └── resources/
            └── application.properties
```

---

## Step 1: Create the Spring Boot Project

Use **Spring Initializr** (https://start.spring.io) with the following settings:

| Setting      | Value                    |
|--------------|--------------------------|
| Group        | `com.cognizant`          |
| Artifact     | `orm-learn`              |
| Name         | `orm-learn`              |
| Packaging    | `Jar`                    |
| Java Version | `11` (or 17)             |
| Dependencies | Spring Data JPA, MySQL Driver, Spring Web, Lombok |

---

## Step 2: pom.xml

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
    <artifactId>orm-learn</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <name>orm-learn</name>
    <description>Spring Data JPA Quick Example</description>

    <properties>
        <java.version>11</java.version>
    </properties>

    <dependencies>
        <!-- Spring Data JPA -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>

        <!-- Spring Web -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>

        <!-- MySQL Driver -->
        <dependency>
            <groupId>mysql</groupId>
            <artifactId>mysql-connector-java</artifactId>
            <scope>runtime</scope>
        </dependency>

        <!-- Lombok -->
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <optional>true</optional>
        </dependency>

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
                <configuration>
                    <excludes>
                        <exclude>
                            <groupId>org.projectlombok</groupId>
                            <artifactId>lombok</artifactId>
                        </exclude>
                    </excludes>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>
```

---

## Step 3: MySQL Setup

Open MySQL Workbench (or any MySQL client) and execute:

```sql
-- Create the schema
CREATE SCHEMA ormlearn;

-- Use the schema
USE ormlearn;

-- Create the country table
CREATE TABLE country (
    co_code VARCHAR(2)  PRIMARY KEY,
    co_name VARCHAR(50) NOT NULL
);

-- Insert sample data
INSERT INTO country (co_code, co_name) VALUES ('IN', 'India');
INSERT INTO country (co_code, co_name) VALUES ('US', 'United States of America');
INSERT INTO country (co_code, co_name) VALUES ('GB', 'Great Britain');
INSERT INTO country (co_code, co_name) VALUES ('CN', 'China');
INSERT INTO country (co_code, co_name) VALUES ('JP', 'Japan');

-- Verify
SELECT * FROM country;
```

> **Important:** The column names use a prefix convention (`co_code`, `co_name`). These must match exactly what is specified in the `@Column` annotations in the entity class.

---

## Step 4: application.properties

```properties
# -----------------------------------------------
# DataSource Configuration (MySQL)
# -----------------------------------------------
spring.datasource.url=jdbc:mysql://localhost:3306/ormlearn
spring.datasource.username=root
spring.datasource.password=root
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

# -----------------------------------------------
# JPA / Hibernate Configuration
# -----------------------------------------------
# Show SQL statements in console
spring.jpa.show-sql=true

# Hibernate dialect for MySQL 8
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQL8Dialect

# Do NOT auto-create tables (table already exists)
spring.jpa.hibernate.ddl-auto=none

# Format SQL for readability
spring.jpa.properties.hibernate.format_sql=true

# -----------------------------------------------
# Logging Configuration
# -----------------------------------------------
logging.level.com.cognizant.ormlearn=DEBUG
logging.level.org.hibernate.SQL=DEBUG
logging.level.org.hibernate.type.descriptor.sql.BasicBinder=TRACE
```

> **Note:** `spring.jpa.hibernate.ddl-auto=none` means Hibernate will NOT try to create or modify tables.
> The table was already created manually via SQL. Use `validate` if you want Hibernate to verify the schema matches the entity.

---

## Step 5: Country.java (Entity)

```java
package com.cognizant.ormlearn.model;

import lombok.Getter;
import lombok.Setter;
import lombok.ToString;

import javax.persistence.Column;
import javax.persistence.Entity;
import javax.persistence.Id;
import javax.persistence.Table;

/**
 * JPA Entity mapped to the 'country' table in the 'ormlearn' schema.
 *
 * Annotations explained:
 *   @Entity  - Marks this class as a JPA entity (managed by Hibernate)
 *   @Table   - Specifies the exact table name in the database
 *   @Id      - Marks the primary key field
 *   @Column  - Maps the Java field to the database column by name
 */
@Entity
@Table(name = "country")
@Getter
@Setter
@ToString
public class Country {

    /**
     * Primary key: maps to column 'co_code' (VARCHAR 2)
     */
    @Id
    @Column(name = "co_code")
    private String code;

    /**
     * Maps to column 'co_name' (VARCHAR 50)
     */
    @Column(name = "co_name")
    private String name;
}
```

### Annotation Reference Table

| Annotation          | Purpose                                                          |
|---------------------|------------------------------------------------------------------|
| `@Entity`           | Tells JPA this class represents a database table                |
| `@Table(name=...)`  | Explicit table name mapping (avoids naming convention issues)   |
| `@Id`               | Designates the primary key column                               |
| `@Column(name=...)` | Maps Java field to the actual DB column name                    |
| `@Getter`/`@Setter` | Lombok: auto-generates getters and setters                      |
| `@ToString`         | Lombok: auto-generates `toString()` for logging                 |

---

## Step 6: CountryRepository.java

```java
package com.cognizant.ormlearn.repository;

import com.cognizant.ormlearn.model.Country;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

/**
 * Spring Data JPA Repository for the Country entity.
 *
 * By extending JpaRepository<Country, String>:
 *   - Country = the Entity type
 *   - String  = the type of the primary key (co_code is a String)
 *
 * Spring Data JPA automatically provides implementations for:
 *   - findAll()
 *   - findById(String code)
 *   - save(Country country)
 *   - deleteById(String code)
 *   - count()
 *   ... and many more — NO boilerplate code needed!
 */
@Repository
public interface CountryRepository extends JpaRepository<Country, String> {
    // No additional methods needed for this exercise.
    // JpaRepository already provides findAll(), findById(), save(), delete(), etc.
}
```

> **Tip:** You do **not** need to write any SQL or implement any methods. Spring Data JPA generates the implementation at runtime using Java proxies. The `@Repository` annotation is optional when extending `JpaRepository`, but good practice for clarity.

---

## Step 7: CountryService.java

```java
package com.cognizant.ormlearn.service;

import com.cognizant.ormlearn.model.Country;
import com.cognizant.ormlearn.repository.CountryRepository;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;

/**
 * Service layer for Country operations.
 *
 * @Service      - Marks this as a Spring service component (business logic layer)
 * @Transactional - Manages database transactions automatically
 */
@Service
public class CountryService {

    private static final Logger LOGGER = LoggerFactory.getLogger(CountryService.class);

    @Autowired
    private CountryRepository countryRepository;

    /**
     * Retrieves all countries from the database.
     *
     * @Transactional ensures:
     *   - A transaction is started before the method executes
     *   - The transaction is committed after successful execution
     *   - The transaction is rolled back if an exception occurs
     *
     * @return List of all Country objects
     */
    @Transactional
    public List<Country> getAllCountries() {
        LOGGER.debug("Start getAllCountries");
        List<Country> countries = countryRepository.findAll();
        LOGGER.debug("End getAllCountries, count={}", countries.size());
        return countries;
    }
}
```

### Service Layer Responsibilities

| Responsibility    | Description                                           |
|-------------------|-------------------------------------------------------|
| Business logic    | Validate, transform, or orchestrate data operations   |
| Transaction control | `@Transactional` ensures atomicity                  |
| Logging           | Debug-level logs at start/end of each method          |
| Decoupling        | Controller talks to Service, not directly to Repo     |

---

## Step 8: OrmLearnApplication.java

```java
package com.cognizant.ormlearn;

import com.cognizant.ormlearn.model.Country;
import com.cognizant.ormlearn.service.CountryService;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.ApplicationContext;

import java.util.List;

/**
 * Main entry point for the orm-learn Spring Boot application.
 *
 * @SpringBootApplication is a convenience annotation combining:
 *   - @Configuration        : Marks this as a configuration class
 *   - @EnableAutoConfiguration : Enables Spring Boot auto-configuration
 *   - @ComponentScan        : Scans for Spring components in this package
 */
@SpringBootApplication
public class OrmLearnApplication {

    private static final Logger LOGGER = LoggerFactory.getLogger(OrmLearnApplication.class);

    // Static reference to the CountryService bean
    private static CountryService countryService;

    public static void main(String[] args) {
        // Start the Spring Boot application and get the ApplicationContext
        ApplicationContext context = SpringApplication.run(OrmLearnApplication.class, args);

        // Retrieve the CountryService bean from the context
        countryService = context.getBean(CountryService.class);

        LOGGER.info("=== ORM Learn Application Started ===");

        // Test: fetch all countries and log them
        testGetAllCountries();
    }

    /**
     * Test method: fetches all countries from the database and logs each one.
     */
    private static void testGetAllCountries() {
        LOGGER.debug("Inside testGetAllCountries");

        List<Country> countries = countryService.getAllCountries();

        LOGGER.debug("Countries list:");
        for (Country country : countries) {
            LOGGER.debug("{}", country);
        }
    }
}
```

---

## How It All Fits Together

```
OrmLearnApplication (main)
        |
        |  calls testGetAllCountries()
        v
  CountryService.getAllCountries()       <-- @Service, @Transactional
        |
        |  calls countryRepository.findAll()
        v
  CountryRepository (JpaRepository)     <-- Spring Data JPA (auto-implemented)
        |
        |  generates SQL: SELECT * FROM country
        v
  MySQL Database (ormlearn schema)
        |
        |  returns rows as ResultSet
        v
  Hibernate maps rows --> Country objects
        |
        v
  List<Country> returned to main()
        |
        v
  LOGGER.debug logs each Country
```

---

## Expected Log Output

When you run the application, you should see output similar to:

```
  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/
 :: Spring Boot ::               (v2.7.5)

INFO  c.c.ormlearn.OrmLearnApplication - Starting OrmLearnApplication
INFO  c.c.ormlearn.OrmLearnApplication - Started OrmLearnApplication in 3.245 seconds
INFO  c.c.ormlearn.OrmLearnApplication - === ORM Learn Application Started ===
DEBUG c.c.ormlearn.OrmLearnApplication - Inside testGetAllCountries
DEBUG c.c.ormlearn.service.CountryService - Start getAllCountries
DEBUG org.hibernate.SQL -
    select
        country0_.co_code as co_code1_0_,
        country0_.co_name as co_name2_0_
    from
        country country0_
DEBUG c.c.ormlearn.service.CountryService - End getAllCountries, count=5
DEBUG c.c.ormlearn.OrmLearnApplication - Countries list:
DEBUG c.c.ormlearn.OrmLearnApplication - Country(code=CN, name=China)
DEBUG c.c.ormlearn.OrmLearnApplication - Country(code=GB, name=Great Britain)
DEBUG c.c.ormlearn.OrmLearnApplication - Country(code=IN, name=India)
DEBUG c.c.ormlearn.OrmLearnApplication - Country(code=JP, name=Japan)
DEBUG c.c.ormlearn.OrmLearnApplication - Country(code=US, name=United States of America)
```

> **Note:** Results are returned in **alphabetical order by primary key** (`co_code`) by default with `findAll()`.
> MySQL does not guarantee ordering unless `ORDER BY` is specified.

---

## Common Errors and Fixes

| Error | Cause | Fix |
|-------|-------|-----|
| `Access denied for user 'root'@'localhost'` | Wrong MySQL credentials | Check `spring.datasource.username` and password |
| `Unknown database 'ormlearn'` | Schema not created | Run `CREATE SCHEMA ormlearn;` in MySQL |
| `Table 'ormlearn.country' doesn't exist` | Table not created | Run the `CREATE TABLE country(...)` SQL |
| `No serializer found for class Country` | Missing getters | Ensure Lombok is configured and `@Getter` is present |
| `Could not load Hibernate JPA provider` | Missing JPA dependency | Add `spring-boot-starter-data-jpa` to pom.xml |

---

## Key Concepts Summary

| Concept            | Description                                                    |
|--------------------|----------------------------------------------------------------|
| **JPA Entity**     | Java class mapped to a database table via annotations          |
| **JpaRepository**  | Interface providing CRUD + paging/sorting operations auto      |
| **@Transactional** | Wraps method in a DB transaction; auto commit/rollback         |
| **@Service**       | Spring stereotype for business logic layer                     |
| **@Autowired**     | Spring dependency injection — injects the repository bean      |
| **SLF4J Logger**   | Standard logging facade; backed by Logback in Spring Boot      |
