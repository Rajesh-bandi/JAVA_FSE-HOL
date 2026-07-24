# Exercise 1: Logging Error Messages and Warning Levels using SLF4J

## Overview

This exercise demonstrates how to integrate **SLF4J** (Simple Logging Facade for Java) with **Logback** as the underlying logging implementation. You will learn to log `ERROR` and `WARN` level messages in a Java application.

---

## 1. Maven Dependencies (`pom.xml`)

Add the following dependencies to your `pom.xml`. SLF4J is the API facade; Logback is the concrete implementation.

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
             http://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>
    <groupId>com.logging.demo</groupId>
    <artifactId>slf4j-logging-demo</artifactId>
    <version>1.0.0</version>
    <packaging>jar</packaging>

    <properties>
        <maven.compiler.source>1.8</maven.compiler.source>
        <maven.compiler.target>1.8</maven.compiler.target>
    </properties>

    <dependencies>

        <!-- SLF4J API - the logging facade/abstraction layer -->
        <dependency>
            <groupId>org.slf4j</groupId>
            <artifactId>slf4j-api</artifactId>
            <version>1.7.30</version>
        </dependency>

        <!-- Logback Classic - the concrete SLF4J implementation -->
        <dependency>
            <groupId>ch.qos.logback</groupId>
            <artifactId>logback-classic</artifactId>
            <version>1.2.3</version>
        </dependency>

        <!-- Logback Core - required by logback-classic -->
        <dependency>
            <groupId>ch.qos.logback</groupId>
            <artifactId>logback-core</artifactId>
            <version>1.2.3</version>
        </dependency>

    </dependencies>
</project>
```

> **Why SLF4J + Logback?**
> SLF4J decouples your code from any specific logging framework. If you later switch from Logback to Log4j2, you only change a dependency — your Java code stays unchanged.

---

## 2. `LoggingExample.java` — Basic Logger Setup

```java
package com.logging.demo;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

/**
 * Basic demonstration of SLF4J logging with ERROR and WARN levels.
 */
public class LoggingExample {

    // Best practice: declare logger as private static final
    // Pass the class itself so log output shows the correct class name
    private static final Logger logger = LoggerFactory.getLogger(LoggingExample.class);

    public static void main(String[] args) {

        System.out.println("=== SLF4J Logging Demo Starting ===");

        // --- WARN level: something unexpected but recoverable ---
        logger.warn("Application started with default configuration. " +
                    "Consider providing a custom config file.");

        // --- ERROR level: a serious problem has occurred ---
        logger.error("Failed to connect to the primary database. " +
                     "Falling back to secondary.");

        // --- WARN with parameterized message (efficient - no String concat if disabled) ---
        String username = "john_doe";
        int attempts = 3;
        logger.warn("User '{}' has failed to login {} times. Account may be locked.",
                    username, attempts);

        // --- ERROR with exception details ---
        try {
            processPayment(-500.00);
        } catch (IllegalArgumentException ex) {
            logger.error("Payment processing failed for amount: {}. Reason: {}",
                         -500.00, ex.getMessage(), ex);
        }

        // --- WARN for deprecated usage ---
        logger.warn("Method processLegacyPayment() is deprecated. " +
                    "Use processPayment() instead.");

        System.out.println("=== SLF4J Logging Demo Complete ===");
    }

    /**
     * Simulates a payment processing method that validates input.
     */
    private static void processPayment(double amount) {
        if (amount <= 0) {
            throw new IllegalArgumentException(
                "Payment amount must be positive, but got: " + amount);
        }
        logger.warn("Processing large payment of ${} - requires manager approval.", amount);
    }
}
```

---

## 3. Logback Configuration (`logback.xml`)

Place this file in `src/main/resources/logback.xml`. Logback auto-detects it on the classpath.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>

    <!-- Console Appender: outputs logs to System.out -->
    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <!--
                Pattern breakdown:
                %d{yyyy-MM-dd HH:mm:ss}  - timestamp
                %-5level                 - log level (left-padded to 5 chars)
                %logger{36}              - logger name (class), max 36 chars
                %msg                     - the log message
                %n                       - newline
                %ex                      - exception stack trace (if present)
            -->
            <pattern>%d{yyyy-MM-dd HH:mm:ss} %-5level [%thread] %logger{36} - %msg%n%ex</pattern>
        </encoder>
    </appender>

    <!-- File Appender: saves logs to a file for audit/troubleshooting -->
    <appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>logs/application.log</file>
        <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
            <!-- Roll over daily, keep 30 days of history -->
            <fileNamePattern>logs/application.%d{yyyy-MM-dd}.log</fileNamePattern>
            <maxHistory>30</maxHistory>
        </rollingPolicy>
        <encoder>
            <pattern>%d{yyyy-MM-dd HH:mm:ss} %-5level %logger{36} - %msg%n%ex</pattern>
        </encoder>
    </appender>

    <!-- Root logger: captures all loggers at WARN and above -->
    <root level="WARN">
        <appender-ref ref="CONSOLE" />
        <appender-ref ref="FILE" />
    </root>

    <!-- Package-specific logger: show DEBUG and above for our own code -->
    <logger name="com.logging.demo" level="DEBUG" additivity="false">
        <appender-ref ref="CONSOLE" />
    </logger>

</configuration>
```

---

## 4. `BankService.java` — Real-World Logging Example

```java
package com.logging.demo;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

/**
 * Simulates a Bank Service demonstrating real-world use of WARN and ERROR logging
 * in business-critical operations.
 */
public class BankService {

    private static final Logger logger = LoggerFactory.getLogger(BankService.class);

    // Simulated account store (in production this would be a DB call)
    private double accountBalance = 1000.00;

    /**
     * Transfers funds between accounts.
     * Demonstrates: ERROR for invalid input, WARN for business rule violations.
     *
     * @param accountId  destination account ID
     * @param amount     amount to transfer
     */
    public void transferFunds(String accountId, double amount) {

        // ERROR: null/empty input is a programming error - should never happen
        if (accountId == null || accountId.isEmpty()) {
            logger.error("Transfer rejected: accountId is null or empty. " +
                         "This indicates a programming error in the calling code.");
            throw new IllegalArgumentException("Account ID cannot be null or empty.");
        }

        // ERROR: negative amounts are invalid
        if (amount <= 0) {
            logger.error("Transfer rejected: invalid amount [{}] for account [{}]. " +
                         "Amount must be positive.", amount, accountId);
            throw new IllegalArgumentException("Transfer amount must be positive.");
        }

        // WARN: insufficient funds - a valid business scenario, not a crash
        if (amount > accountBalance) {
            logger.warn("Insufficient funds: requested [{}], available [{}] for account [{}]. " +
                        "Transfer aborted.", amount, accountBalance, accountId);
            return; // graceful handling
        }

        // WARN: large transaction triggers compliance alert
        if (amount > 10000.00) {
            logger.warn("Large transaction detected: [{}] for account [{}]. " +
                        "Flagged for compliance review.", amount, accountId);
        }

        // Process the transfer
        accountBalance -= amount;
        logger.info("Transfer of [{}] to account [{}] successful. " +
                    "Remaining balance: [{}]", amount, accountId, accountBalance);
    }

    /**
     * Processes a loan application.
     * Demonstrates: ERROR for system failure, WARN for credit risk.
     *
     * @param customerId customer ID
     * @param creditScore credit score of applicant
     */
    public void processLoanApplication(String customerId, int creditScore) {

        logger.info("Processing loan application for customer: {}", customerId);

        // WARN: poor credit score - application is processed but flagged
        if (creditScore < 600) {
            logger.warn("Customer [{}] has a low credit score [{}]. " +
                        "Loan application is high-risk and requires manual review.",
                        customerId, creditScore);
        }

        // ERROR: invalid credit score range
        if (creditScore < 0 || creditScore > 850) {
            logger.error("Invalid credit score [{}] for customer [{}]. " +
                         "Score must be between 0 and 850. Rejecting application.",
                         creditScore, customerId);
            throw new IllegalArgumentException("Credit score out of valid range: " + creditScore);
        }

        // Simulate external credit bureau failure
        try {
            checkExternalCreditBureau(customerId);
        } catch (RuntimeException ex) {
            logger.error("External credit bureau check failed for customer [{}]. " +
                         "Service may be unavailable. Exception: {}", customerId, ex.getMessage(), ex);
            // In production: route to manual review queue
        }
    }

    private void checkExternalCreditBureau(String customerId) {
        // Simulate an external service timeout
        throw new RuntimeException("Connection timeout to CreditBureau API after 30s.");
    }

    public static void main(String[] args) {
        BankService bankService = new BankService();

        System.out.println("\n--- Test 1: Normal Transfer ---");
        bankService.transferFunds("ACC-001", 200.00);

        System.out.println("\n--- Test 2: Insufficient Funds ---");
        bankService.transferFunds("ACC-002", 5000.00);

        System.out.println("\n--- Test 3: Invalid Amount ---");
        try {
            bankService.transferFunds("ACC-003", -100.00);
        } catch (IllegalArgumentException e) {
            System.out.println("Caught expected exception: " + e.getMessage());
        }

        System.out.println("\n--- Test 4: Loan with Low Credit Score ---");
        bankService.processLoanApplication("CUST-101", 520);

        System.out.println("\n--- Test 5: Invalid Credit Score ---");
        try {
            bankService.processLoanApplication("CUST-102", -5);
        } catch (IllegalArgumentException e) {
            System.out.println("Caught expected exception: " + e.getMessage());
        }
    }
}
```

---

## 5. Expected Console Output

```
2026-07-24 15:00:01 WARN  [main] com.logging.demo.LoggingExample - Application started with default configuration. Consider providing a custom config file.
2026-07-24 15:00:01 ERROR [main] com.logging.demo.LoggingExample - Failed to connect to the primary database. Falling back to secondary.
2026-07-24 15:00:01 WARN  [main] com.logging.demo.LoggingExample - User 'john_doe' has failed to login 3 times. Account may be locked.
2026-07-24 15:00:01 ERROR [main] com.logging.demo.LoggingExample - Payment processing failed for amount: -500.0. Reason: Payment amount must be positive, but got: -500.0
java.lang.IllegalArgumentException: Payment amount must be positive, but got: -500.0
    at com.logging.demo.LoggingExample.processPayment(LoggingExample.java:47)
    at com.logging.demo.LoggingExample.main(LoggingExample.java:32)

--- Test 2: Insufficient Funds ---
2026-07-24 15:00:01 WARN  [main] com.logging.demo.BankService - Insufficient funds: requested [5000.0], available [800.0] for account [ACC-002]. Transfer aborted.

--- Test 3: Invalid Amount ---
2026-07-24 15:00:01 ERROR [main] com.logging.demo.BankService - Transfer rejected: invalid amount [-100.0] for account [ACC-003]. Amount must be positive.

--- Test 4: Loan with Low Credit Score ---
2026-07-24 15:00:01 WARN  [main] com.logging.demo.BankService - Customer [CUST-101] has a low credit score [520]. Loan application is high-risk.
2026-07-24 15:00:01 ERROR [main] com.logging.demo.BankService - External credit bureau check failed for customer [CUST-101]. Service may be unavailable.
```

---

## 6. SLF4J Log Levels Reference

| Level   | Numeric Value | When to Use                                                   | Example Scenario                           |
|---------|---------------|---------------------------------------------------------------|--------------------------------------------|
| `TRACE` | 600           | Very detailed diagnostic info; only in development debugging  | Entering/exiting every method              |
| `DEBUG` | 500           | Diagnostic info helpful during development                    | Variable values, loop iterations           |
| `INFO`  | 400           | Normal application events and milestones                      | Server started, user logged in             |
| `WARN`  | 300           | Something unexpected but recoverable; may need attention      | Retry attempt, deprecated API used         |
| `ERROR` | 200           | Serious problem; operation failed, needs investigation        | DB connection failed, NullPointerException |

> **Rule of thumb:** Production systems typically run at `WARN` or `INFO` level. Switch to `DEBUG` or `TRACE` only when diagnosing issues.

---

## 7. Project Directory Structure

```
slf4j-logging-demo/
├── pom.xml
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/logging/demo/
│   │   │       ├── LoggingExample.java
│   │   │       └── BankService.java
│   │   └── resources/
│   │       └── logback.xml
│   └── test/
│       └── java/
└── logs/
    └── application.log   (auto-created at runtime)
```

---

## 8. Key Takeaways

| Concept | Detail |
|---|---|
| **Logger declaration** | Always `private static final Logger logger = LoggerFactory.getLogger(ClassName.class)` |
| **Parameterized logging** | Use `{}` placeholders — avoids `String.format()` cost when log level is disabled |
| **Exception logging** | Pass the `Throwable` as the **last** argument to get a full stack trace |
| **SLF4J vs Logback** | SLF4J is the API; Logback is the implementation — they are separate JARs |
| **logback.xml location** | Must be in `src/main/resources` so it ends up on the classpath |
| **Log level hierarchy** | `ERROR > WARN > INFO > DEBUG > TRACE` — a level shows itself and all higher levels |
| **Rolling file appender** | Use for production to prevent unbounded log file growth |
