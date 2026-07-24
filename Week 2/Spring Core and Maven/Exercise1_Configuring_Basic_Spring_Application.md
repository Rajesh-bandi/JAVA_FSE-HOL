# Exercise 1: Configuring a Basic Spring Application

## Overview

In this exercise, you configure a **Spring Core** application for a **Library Management System** using **XML-based bean configuration**. You will define beans for `BookService` and `BookRepository` in `applicationContext.xml` and wire them using Spring's `ApplicationContext`.

---

## 1. Maven Project Structure

```
LibraryManagement/
├── pom.xml
└── src/
    ├── main/
    │   ├── java/
    │   │   └── com/library/
    │   │       ├── main/
    │   │       │   └── LibraryManagementApplication.java
    │   │       ├── service/
    │   │       │   └── BookService.java
    │   │       └── repository/
    │   │           └── BookRepository.java
    │   └── resources/
    │       └── applicationContext.xml
    └── test/
        └── java/
```

---

## 2. `pom.xml` — Spring Core Dependencies

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
             http://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>
    <groupId>com.library</groupId>
    <artifactId>LibraryManagement</artifactId>
    <version>1.0.0</version>
    <packaging>jar</packaging>

    <properties>
        <maven.compiler.source>1.8</maven.compiler.source>
        <maven.compiler.target>1.8</maven.compiler.target>
        <spring.version>5.3.20</spring.version>
    </properties>

    <dependencies>

        <!-- Spring Core: fundamental IoC container infrastructure -->
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-core</artifactId>
            <version>${spring.version}</version>
        </dependency>

        <!-- Spring Context: ApplicationContext, bean lifecycle, classpath scanning -->
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-context</artifactId>
            <version>${spring.version}</version>
        </dependency>

        <!-- Spring Beans: bean factory, XML bean definitions -->
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-beans</artifactId>
            <version>${spring.version}</version>
        </dependency>

    </dependencies>
</project>
```

---

## 3. `applicationContext.xml` — Spring Bean Definitions

Place this file at `src/main/resources/applicationContext.xml`.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="
           http://www.springframework.org/schema/beans
           http://www.springframework.org/schema/beans/spring-beans.xsd">

    <!--
        Bean Definition for BookRepository.
        id       = the name used to retrieve this bean from the context.
        class    = fully-qualified class name of the implementation.
        scope    = "singleton" (default) means Spring creates ONE instance
                   and returns the same object on every getBean() call.
    -->
    <bean id="bookRepository" class="com.library.repository.BookRepository" scope="singleton">
    </bean>

    <!--
        Bean Definition for BookService.
        BookService depends on BookRepository (wired in Exercise 2).
        For now, it is defined as a standalone bean.
    -->
    <bean id="bookService" class="com.library.service.BookService" scope="singleton">
    </bean>

</beans>
```

> **Key XML Elements:**
> - `<beans>` — the root element; declares the Spring XML namespace.
> - `<bean id="..." class="...">` — instructs Spring to create and manage an instance of the given class.
> - `scope="singleton"` — default scope; only one shared instance per Spring container.

---

## 4. `BookRepository.java` — Data Access Layer

```java
package com.library.repository;

import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

/**
 * BookRepository is responsible for data access operations on books.
 * In a real application this would interact with a database via JPA/JDBC.
 * Here we simulate with an in-memory Map.
 *
 * Spring manages this class as a bean (defined in applicationContext.xml).
 */
public class BookRepository {

    // In-memory storage: bookId -> title
    private final Map<Integer, String> bookStore = new HashMap<>();

    /**
     * Called automatically by Spring after the bean is instantiated.
     * (We simulate @PostConstruct behaviour with a constructor.)
     */
    public BookRepository() {
        // Pre-load some sample data
        bookStore.put(1, "Clean Code - Robert C. Martin");
        bookStore.put(2, "Effective Java - Joshua Bloch");
        bookStore.put(3, "Design Patterns - Gang of Four");
        System.out.println("[BookRepository] Bean instantiated. Loaded " +
                           bookStore.size() + " books into in-memory store.");
    }

    /**
     * Finds a book by its ID.
     *
     * @param bookId the unique identifier of the book
     * @return the book title, or a not-found message
     */
    public String findBookById(int bookId) {
        return bookStore.getOrDefault(bookId, "Book not found for ID: " + bookId);
    }

    /**
     * Returns all books currently in the repository.
     *
     * @return list of all book titles
     */
    public List<String> findAllBooks() {
        return new ArrayList<>(bookStore.values());
    }

    /**
     * Adds a new book to the repository.
     *
     * @param bookId unique ID for the new book
     * @param title  title of the book
     */
    public void addBook(int bookId, String title) {
        bookStore.put(bookId, title);
        System.out.println("[BookRepository] Added book: [" + bookId + "] " + title);
    }

    /**
     * Removes a book by ID.
     *
     * @param bookId the ID of the book to remove
     * @return true if removed, false if not found
     */
    public boolean removeBook(int bookId) {
        String removed = bookStore.remove(bookId);
        if (removed != null) {
            System.out.println("[BookRepository] Removed book: [" + bookId + "] " + removed);
            return true;
        }
        System.out.println("[BookRepository] Remove failed: no book found with ID " + bookId);
        return false;
    }

    /**
     * Returns the total number of books stored.
     */
    public int getBookCount() {
        return bookStore.size();
    }
}
```

---

## 5. `BookService.java` — Business Logic Layer

```java
package com.library.service;

import com.library.repository.BookRepository;
import java.util.List;

/**
 * BookService provides business logic for library management operations.
 * It acts as a facade over BookRepository and enforces business rules.
 *
 * Spring manages this class as a bean (defined in applicationContext.xml).
 * Dependency on BookRepository is wired via setter injection (Exercise 2).
 */
public class BookService {

    // Dependency: will be injected by Spring (see Exercise 2)
    private BookRepository bookRepository;

    public BookService() {
        System.out.println("[BookService] Bean instantiated by Spring IoC container.");
    }

    /**
     * Setter for BookRepository — used by Spring for dependency injection.
     * (Wired in applicationContext.xml in Exercise 2.)
     *
     * @param bookRepository the repository instance managed by Spring
     */
    public void setBookRepository(BookRepository bookRepository) {
        this.bookRepository = bookRepository;
        System.out.println("[BookService] BookRepository has been injected.");
    }

    /**
     * Retrieves a book by its ID, applying a business rule check.
     *
     * @param bookId the ID of the book to retrieve
     * @return the book title
     */
    public String getBook(int bookId) {
        if (bookId <= 0) {
            throw new IllegalArgumentException(
                "Book ID must be a positive integer. Received: " + bookId);
        }
        System.out.println("[BookService] Fetching book with ID: " + bookId);
        return bookRepository.findBookById(bookId);
    }

    /**
     * Lists all available books in the library.
     *
     * @return list of book titles
     */
    public List<String> getAllBooks() {
        System.out.println("[BookService] Retrieving all books from repository.");
        List<String> books = bookRepository.findAllBooks();
        System.out.println("[BookService] Total books found: " + books.size());
        return books;
    }

    /**
     * Adds a new book after validating the input.
     *
     * @param bookId unique book ID
     * @param title  book title
     */
    public void addNewBook(int bookId, String title) {
        if (title == null || title.trim().isEmpty()) {
            throw new IllegalArgumentException("Book title cannot be null or empty.");
        }
        if (bookId <= 0) {
            throw new IllegalArgumentException("Book ID must be positive.");
        }
        System.out.println("[BookService] Adding new book: [" + bookId + "] " + title);
        bookRepository.addBook(bookId, title);
    }

    /**
     * Returns the total number of books managed by the library.
     */
    public int getTotalBookCount() {
        return bookRepository.getBookCount();
    }
}
```

---

## 6. `LibraryManagementApplication.java` — Main Class

```java
package com.library.main;

import com.library.repository.BookRepository;
import com.library.service.BookService;
import org.springframework.context.ApplicationContext;
import org.springframework.context.support.ClassPathXmlApplicationContext;

import java.util.List;

/**
 * Entry point for the Library Management Application.
 *
 * Demonstrates:
 *  1. Loading Spring ApplicationContext from classpath XML
 *  2. Retrieving managed beans using getBean()
 *  3. Calling business methods on Spring-managed objects
 */
public class LibraryManagementApplication {

    public static void main(String[] args) {

        System.out.println("========================================");
        System.out.println("  Library Management System Starting");
        System.out.println("========================================\n");

        // Step 1: Load the Spring ApplicationContext from applicationContext.xml
        // ClassPathXmlApplicationContext searches for the file on the classpath
        // (i.e., in src/main/resources when using Maven)
        ApplicationContext context =
            new ClassPathXmlApplicationContext("applicationContext.xml");

        System.out.println("\n--- Spring Context Loaded Successfully ---\n");

        // Step 2: Retrieve the BookRepository bean from the container
        // Spring has already instantiated it when the context was loaded
        BookRepository bookRepository = context.getBean("bookRepository", BookRepository.class);

        // Step 3: Retrieve the BookService bean
        BookService bookService = context.getBean("bookService", BookService.class);

        // ---- NOTE: Without DI (Exercise 2), BookService has no BookRepository injected.
        // ---- We manually set it here to demonstrate the service works correctly.
        // ---- In Exercise 2, this wiring is done automatically by Spring XML config.
        bookService.setBookRepository(bookRepository);

        System.out.println("\n--- Testing BookRepository directly ---");
        System.out.println("Book 1: " + bookRepository.findBookById(1));
        System.out.println("Book 2: " + bookRepository.findBookById(2));
        System.out.println("Book 99 (not found): " + bookRepository.findBookById(99));

        System.out.println("\n--- Testing BookService business methods ---");
        List<String> allBooks = bookService.getAllBooks();
        System.out.println("All books in library:");
        allBooks.forEach(book -> System.out.println("  - " + book));

        System.out.println("\n--- Adding a new book ---");
        bookService.addNewBook(4, "Spring in Action - Craig Walls");

        System.out.println("\nTotal books after addition: " + bookService.getTotalBookCount());

        System.out.println("\n--- Testing invalid input ---");
        try {
            bookService.getBook(-1);
        } catch (IllegalArgumentException e) {
            System.out.println("Caught expected error: " + e.getMessage());
        }

        // Step 4: Close the context to release resources
        ((ClassPathXmlApplicationContext) context).close();

        System.out.println("\n========================================");
        System.out.println("  Library Management System Stopped");
        System.out.println("========================================");
    }
}
```

---

## 7. Expected Console Output

```
========================================
  Library Management System Starting
========================================

[BookRepository] Bean instantiated. Loaded 3 books into in-memory store.
[BookService] Bean instantiated by Spring IoC container.

--- Spring Context Loaded Successfully ---

[BookService] BookRepository has been injected.

--- Testing BookRepository directly ---
Book 1: Clean Code - Robert C. Martin
Book 2: Effective Java - Joshua Bloch
Book 99 (not found): Book not found for ID: 99

--- Testing BookService business methods ---
[BookService] Retrieving all books from repository.
[BookService] Total books found: 3
All books in library:
  - Clean Code - Robert C. Martin
  - Effective Java - Joshua Bloch
  - Design Patterns - Gang of Four

--- Adding a new book ---
[BookService] Adding new book: [4] Spring in Action - Craig Walls
[BookRepository] Added book: [4] Spring in Action - Craig Walls

Total books after addition: 4

--- Testing invalid input ---
Caught expected error: Book ID must be a positive integer. Received: -1
```

---

## 8. Core Concepts Explained

### `ApplicationContext` vs `BeanFactory`

| Feature | `BeanFactory` | `ApplicationContext` |
|---|---|---|
| Bean instantiation | Lazy (on first request) | Eager (at startup) |
| Event publishing | Not supported | Supported |
| Internationalization | Not supported | Supported |
| Annotation support | Limited | Full |
| **Recommended for** | Memory-constrained apps | All standard applications |

### `ClassPathXmlApplicationContext`

```
ClassPathXmlApplicationContext("applicationContext.xml")
                  |
                  v
    Searches the CLASSPATH for "applicationContext.xml"
    (Maven puts src/main/resources on the classpath automatically)
                  |
                  v
    Parses XML, creates and manages all <bean> definitions
```

### Spring Bean Scopes

| Scope | Description | Use Case |
|---|---|---|
| `singleton` | One instance per Spring container (default) | Stateless services, repositories |
| `prototype` | New instance on every `getBean()` call | Stateful objects, command objects |
| `request` | One instance per HTTP request | Web layer beans |
| `session` | One instance per HTTP session | User session data |

---

## 9. Key Takeaways

| Concept | Detail |
|---|---|
| **IoC Container** | Spring creates and manages the lifecycle of your beans — you don't use `new` |
| **`getBean()`** | Retrieves a bean by its `id` from the context; the second arg enforces type safety |
| **XML config** | `applicationContext.xml` is the traditional way to configure beans (before annotations) |
| **Singleton scope** | Spring re-uses the same object — beans should be stateless or thread-safe |
| **`context.close()`** | Always close the context to trigger `@PreDestroy` callbacks and release resources |
