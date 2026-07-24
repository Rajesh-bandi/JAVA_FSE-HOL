# Exercise 4: Arrange-Act-Assert (AAA) Pattern, Test Fixtures, Setup and Teardown Methods in JUnit

## Overview

This exercise covers three foundational JUnit testing concepts:
1. **AAA Pattern** – Structuring tests using Arrange, Act, Assert
2. **Test Fixtures** – Shared state/resources used by multiple test methods
3. **Setup and Teardown Methods** – `@BeforeEach`, `@AfterEach`, `@BeforeAll`, `@AfterAll`

---

## 1. The Arrange-Act-Assert (AAA) Pattern

The **AAA pattern** is a widely-adopted convention for writing clean, readable unit tests.

| Phase | Purpose | Keyword |
|---|---|---|
| **Arrange** | Set up the test data and preconditions | "Given..." |
| **Act** | Execute the code under test | "When..." |
| **Assert** | Verify the expected outcome | "Then..." |

### Example: Bank Account with AAA Pattern

**BankAccount.java**
```java
package com.junit.aaa;

public class BankAccount {

    private String owner;
    private double balance;

    public BankAccount(String owner, double initialBalance) {
        if (initialBalance < 0) {
            throw new IllegalArgumentException("Initial balance cannot be negative");
        }
        this.owner   = owner;
        this.balance = initialBalance;
    }

    public void deposit(double amount) {
        if (amount <= 0) throw new IllegalArgumentException("Deposit amount must be positive");
        balance += amount;
    }

    public void withdraw(double amount) {
        if (amount <= 0)          throw new IllegalArgumentException("Withdrawal amount must be positive");
        if (amount > balance)     throw new IllegalStateException("Insufficient balance");
        balance -= amount;
    }

    public double getBalance()  { return balance; }
    public String getOwner()    { return owner;   }

    @Override
    public String toString() {
        return "BankAccount{owner='" + owner + "', balance=" + balance + "}";
    }
}
```

**BankAccountAAATest.java**
```java
package com.junit.aaa;

import org.junit.jupiter.api.*;
import static org.junit.jupiter.api.Assertions.*;

@DisplayName("BankAccount Tests – Demonstrating AAA Pattern")
class BankAccountAAATest {

    @Test
    @DisplayName("Deposit increases balance correctly")
    void testDeposit() {
        // ─── ARRANGE ────────────────────────────────────────────
        BankAccount account = new BankAccount("Alice", 1000.0);
        double depositAmount = 500.0;

        // ─── ACT ────────────────────────────────────────────────
        account.deposit(depositAmount);

        // ─── ASSERT ─────────────────────────────────────────────
        assertEquals(1500.0, account.getBalance(), 0.001,
            "Balance should be 1500 after depositing 500 into account with 1000");
    }

    @Test
    @DisplayName("Withdrawal decreases balance correctly")
    void testWithdraw() {
        // ARRANGE
        BankAccount account = new BankAccount("Bob", 2000.0);

        // ACT
        account.withdraw(300.0);

        // ASSERT
        assertEquals(1700.0, account.getBalance(), 0.001);
    }

    @Test
    @DisplayName("Withdrawal with insufficient funds throws IllegalStateException")
    void testWithdrawInsufficientFunds() {
        // ARRANGE
        BankAccount account = new BankAccount("Carol", 100.0);

        // ACT & ASSERT
        IllegalStateException ex = assertThrows(
            IllegalStateException.class,
            () -> account.withdraw(500.0)
        );
        assertEquals("Insufficient balance", ex.getMessage());
    }

    @Test
    @DisplayName("Negative initial balance throws IllegalArgumentException")
    void testNegativeInitialBalance() {
        // ARRANGE + ACT + ASSERT (combined for exception cases)
        assertThrows(
            IllegalArgumentException.class,
            () -> new BankAccount("Dave", -100.0),
            "Creating an account with negative balance should throw"
        );
    }
}
```

---

## 2. Test Fixtures

A **test fixture** is the fixed state (data, objects, environment) that tests run against. Fixtures ensure test consistency and avoid code duplication.

### Types of Fixtures in JUnit 5

| Lifecycle Annotation | When It Runs | Use Case |
|---|---|---|
| `@BeforeAll` | Once, before all tests in the class | Expensive one-time setup (DB connection, server start) |
| `@BeforeEach` | Before each test method | Fresh object creation (prevents test interdependence) |
| `@AfterEach` | After each test method | Cleanup after each test (reset state, close resources) |
| `@AfterAll` | Once, after all tests in the class | Final teardown (close DB connection, stop server) |

---

## 3. Setup and Teardown Methods

**BankAccountLifecycleTest.java**
```java
package com.junit.aaa;

import org.junit.jupiter.api.*;
import static org.junit.jupiter.api.Assertions.*;

@DisplayName("BankAccount Tests – Lifecycle Annotations")
@TestMethodOrder(MethodOrderer.OrderAnnotation.class)
class BankAccountLifecycleTest {

    // Shared test fixture – declared as instance variable
    private BankAccount account;

    // ─── @BeforeAll – Runs once before all tests ─────────────────────────────
    @BeforeAll
    static void globalSetup() {
        System.out.println("=== @BeforeAll: Setting up test class (once) ===");
        // Example: Initialize DB connection, start test server, etc.
    }

    // ─── @BeforeEach – Runs before EACH test ──────────────────────────────────
    @BeforeEach
    void setUp() {
        System.out.println("@BeforeEach: Creating fresh BankAccount instance...");
        // Create a fresh account for every test to ensure test isolation
        account = new BankAccount("Test User", 1000.0);
    }

    // ─── @AfterEach – Runs after EACH test ────────────────────────────────────
    @AfterEach
    void tearDown() {
        System.out.println("@AfterEach: Test completed. Account balance: " + account.getBalance());
        // Example: Close file handles, reset mocks, clean temp data
        account = null;
    }

    // ─── @AfterAll – Runs once after all tests ────────────────────────────────
    @AfterAll
    static void globalTeardown() {
        System.out.println("=== @AfterAll: Tearing down test class (once) ===");
        // Example: Close DB connection, stop test server
    }

    // ─── TEST METHODS ─────────────────────────────────────────────────────────

    @Test
    @Order(1)
    @DisplayName("Initial balance is correctly set")
    void testInitialBalance() {
        // ARRANGE: account is created in @BeforeEach
        // ACT: (none needed, checking initial state)
        // ASSERT
        assertEquals(1000.0, account.getBalance());
    }

    @Test
    @Order(2)
    @DisplayName("Deposit adds to balance")
    void testDeposit() {
        // ARRANGE: account has $1000 (from @BeforeEach)
        // ACT
        account.deposit(250.0);
        // ASSERT
        assertEquals(1250.0, account.getBalance());
    }

    @Test
    @Order(3)
    @DisplayName("Multiple deposits accumulate correctly")
    void testMultipleDeposits() {
        // ARRANGE: account has $1000 (from @BeforeEach – FRESH account!)
        // ACT
        account.deposit(100.0);
        account.deposit(200.0);
        account.deposit(300.0);
        // ASSERT
        assertEquals(1600.0, account.getBalance());
    }

    @Test
    @Order(4)
    @DisplayName("Withdrawal reduces balance")
    void testWithdraw() {
        // ARRANGE: account has $1000
        // ACT
        account.withdraw(400.0);
        // ASSERT
        assertEquals(600.0, account.getBalance());
    }

    @Test
    @Order(5)
    @DisplayName("Owner name is correctly stored")
    void testOwnerName() {
        assertEquals("Test User", account.getOwner());
    }
}
```

---

## Expected Console Output

```
=== @BeforeAll: Setting up test class (once) ===

@BeforeEach: Creating fresh BankAccount instance...
@AfterEach: Test completed. Account balance: 1000.0

@BeforeEach: Creating fresh BankAccount instance...
@AfterEach: Test completed. Account balance: 1250.0

@BeforeEach: Creating fresh BankAccount instance...
@AfterEach: Test completed. Account balance: 1600.0

@BeforeEach: Creating fresh BankAccount instance...
@AfterEach: Test completed. Account balance: 600.0

@BeforeEach: Creating fresh BankAccount instance...
@AfterEach: Test completed. Account balance: 1000.0

=== @AfterAll: Tearing down test class (once) ===

Tests run: 5, Failures: 0, Errors: 0, Skipped: 0
```

---

## Why Test Isolation Matters

Each test creates a **fresh `BankAccount` instance** via `@BeforeEach`. This means:

✅ Tests are **independent** — passing/failing one test doesn't affect others.
✅ Tests are **repeatable** — running in any order produces the same results.
✅ Tests are **predictable** — no shared mutable state between tests.

> If you used a single shared `account` instance without `@BeforeEach`, test results would **depend on execution order** — a fragile anti-pattern.

---

## Summary of Concepts

| Concept | Description |
|---|---|
| **AAA Pattern** | Structure tests as Arrange → Act → Assert |
| **Test Fixture** | Shared test state (objects, data, connections) |
| `@BeforeAll` | One-time class-level setup (must be `static`) |
| `@BeforeEach` | Per-test setup – creates fresh objects |
| `@AfterEach` | Per-test cleanup – resets state |
| `@AfterAll` | One-time class-level teardown (must be `static`) |
| `@TestMethodOrder` | Controls test execution order |
| `@Order(n)` | Specifies test method execution order |
