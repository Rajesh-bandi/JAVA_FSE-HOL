# Exercise 1: Setting Up JUnit

## Scenario
Set up a JUnit 5 testing environment in a Java Maven project and write your first basic unit test.

## Steps

### 1. Maven Project Setup

**pom.xml** – Add JUnit 5 dependencies:
```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         http://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>
    <groupId>com.junit.demo</groupId>
    <artifactId>junit-basic-testing</artifactId>
    <version>1.0-SNAPSHOT</version>

    <properties>
        <maven.compiler.source>17</maven.compiler.source>
        <maven.compiler.target>17</maven.compiler.target>
        <junit.jupiter.version>5.10.0</junit.jupiter.version>
    </properties>

    <dependencies>
        <!-- JUnit 5 Jupiter API (for writing tests) -->
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter-api</artifactId>
            <version>${junit.jupiter.version}</version>
            <scope>test</scope>
        </dependency>

        <!-- JUnit 5 Jupiter Engine (for running tests) -->
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter-engine</artifactId>
            <version>${junit.jupiter.version}</version>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-surefire-plugin</artifactId>
                <version>3.1.2</version>
            </plugin>
        </plugins>
    </build>
</project>
```

---

### 2. Create the Class Under Test

**Calculator.java** (in `src/main/java/com/junit/demo/`)
```java
package com.junit.demo;

public class Calculator {

    public int add(int a, int b) {
        return a + b;
    }

    public int subtract(int a, int b) {
        return a - b;
    }

    public int multiply(int a, int b) {
        return a * b;
    }

    public double divide(int a, int b) {
        if (b == 0) {
            throw new ArithmeticException("Cannot divide by zero!");
        }
        return (double) a / b;
    }
}
```

---

### 3. Write the First JUnit 5 Test

**CalculatorTest.java** (in `src/test/java/com/junit/demo/`)
```java
package com.junit.demo;

import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.DisplayName;
import static org.junit.jupiter.api.Assertions.*;

@DisplayName("Calculator Unit Tests")
class CalculatorTest {

    // Create an instance of the class under test
    Calculator calculator = new Calculator();

    @Test
    @DisplayName("Test addition of two positive numbers")
    void testAdd() {
        // Act
        int result = calculator.add(3, 5);

        // Assert
        assertEquals(8, result, "3 + 5 should equal 8");
    }

    @Test
    @DisplayName("Test subtraction")
    void testSubtract() {
        int result = calculator.subtract(10, 4);
        assertEquals(6, result);
    }

    @Test
    @DisplayName("Test multiplication")
    void testMultiply() {
        int result = calculator.multiply(4, 5);
        assertEquals(20, result);
    }

    @Test
    @DisplayName("Test division")
    void testDivide() {
        double result = calculator.divide(10, 2);
        assertEquals(5.0, result, 0.001);
    }

    @Test
    @DisplayName("Test division by zero throws exception")
    void testDivideByZeroThrowsException() {
        // Assert that the right exception is thrown
        ArithmeticException exception = assertThrows(
            ArithmeticException.class,
            () -> calculator.divide(10, 0)
        );
        assertEquals("Cannot divide by zero!", exception.getMessage());
    }
}
```

---

### 4. Project Directory Structure

```
junit-basic-testing/
├── pom.xml
├── src/
│   ├── main/
│   │   └── java/
│   │       └── com/junit/demo/
│   │           └── Calculator.java
│   └── test/
│       └── java/
│           └── com/junit/demo/
│               └── CalculatorTest.java
```

---

### 5. Running the Tests

```bash
# Run all tests using Maven
mvn test

# Run a specific test class
mvn -Dtest=CalculatorTest test
```

**Expected Output:**
```
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
[INFO] Running com.junit.demo.CalculatorTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0
[INFO] -------------------------------------------------------
[INFO] BUILD SUCCESS
```

---

## JUnit 5 Key Annotations Reference

| Annotation | Purpose |
|---|---|
| `@Test` | Marks a method as a test method |
| `@DisplayName("...")` | Provides a human-readable name for the test |
| `@BeforeEach` | Runs before each test method |
| `@AfterEach` | Runs after each test method |
| `@BeforeAll` | Runs once before all test methods in the class |
| `@AfterAll` | Runs once after all test methods in the class |
| `@Disabled` | Disables a test method or class |
| `@ParameterizedTest` | Enables parameterized test cases |

## JUnit 5 Common Assertions

| Assertion | Purpose |
|---|---|
| `assertEquals(expected, actual)` | Checks equality |
| `assertNotEquals(expected, actual)` | Checks inequality |
| `assertTrue(condition)` | Checks condition is true |
| `assertFalse(condition)` | Checks condition is false |
| `assertNull(object)` | Checks object is null |
| `assertNotNull(object)` | Checks object is not null |
| `assertThrows(type, executable)` | Checks exception is thrown |
| `assertAll(executables...)` | Groups multiple assertions |

## Key Takeaways
- JUnit 5 is the modern test framework for Java, organized into Jupiter (API), Platform, and Vintage.
- Use `@Test` to mark test methods and `assertEquals` / `assertThrows` to verify results.
- Maven Surefire Plugin automatically discovers and runs JUnit 5 tests during `mvn test`.
