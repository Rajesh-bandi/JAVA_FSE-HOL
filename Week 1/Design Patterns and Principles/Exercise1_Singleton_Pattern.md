# Exercise 1: Implementing the Singleton Pattern

## Scenario
You need to ensure that a logging utility class in your application has only one instance throughout the application lifecycle to ensure consistent logging.

## Steps

### 1. Create a New Java Project
Create a new Java project named `SingletonPatternExample`.

### 2. Define a Singleton Class

**Logger.java**
```java
package com.singleton;

public class Logger {

    // Private static instance of itself
    private static Logger instance;

    // Private constructor to prevent instantiation
    private Logger() {
        System.out.println("Logger instance created.");
    }

    // Public static method to get the single instance
    public static Logger getInstance() {
        if (instance == null) {
            synchronized (Logger.class) {
                if (instance == null) {
                    instance = new Logger();
                }
            }
        }
        return instance;
    }

    // Log method
    public void log(String message) {
        System.out.println("[LOG] " + message);
    }
}
```

> **Note:** This implementation uses the **double-checked locking** approach to ensure thread safety.

### 3. Test the Singleton Implementation

**LoggerTest.java**
```java
package com.singleton;

public class LoggerTest {

    public static void main(String[] args) {
        // Get first instance
        Logger logger1 = Logger.getInstance();
        logger1.log("Application started.");

        // Get second instance
        Logger logger2 = Logger.getInstance();
        logger2.log("User logged in.");

        // Verify both references point to the same instance
        System.out.println("Are both instances the same? " + (logger1 == logger2));
        // Output: Are both instances the same? true
    }
}
```

## Expected Output
```
Logger instance created.
[LOG] Application started.
[LOG] User logged in.
Are both instances the same? true
```

## Explanation

| Concept | Description |
|---|---|
| **Private Constructor** | Prevents external instantiation using `new Logger()` |
| **Static Instance** | Holds the single instance of the class |
| **Double-Checked Locking** | Ensures thread safety without synchronizing every `getInstance()` call |
| **Lazy Initialization** | Instance is created only when first requested |

## Key Takeaways
- The Singleton pattern ensures a class has **only one instance** and provides a **global access point** to it.
- It is commonly used for: Logger, Configuration Manager, Database Connection Pool, Thread Pool.
- Always use **synchronized** or **double-checked locking** in multi-threaded environments.
