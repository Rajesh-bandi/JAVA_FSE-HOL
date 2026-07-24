# Exercise 2: Implementing Dependency Injection

## Overview

This exercise extends the Library Management application built in Exercise 1. You will wire the `BookRepository` bean **into** the `BookService` bean using **Spring Setter Injection** configured via XML. This eliminates the manual `setBookRepository()` call from `main()` and lets Spring handle the entire object graph.

---

## 1. What is Dependency Injection (DI)?

**Dependency Injection** is a design pattern where an object's dependencies are provided externally rather than the object creating them itself.

```
Without DI (tight coupling):                 With DI (loose coupling):
----------------------------------------     ----------------------------------------
public class BookService {                   public class BookService {
    private BookRepository repo =                private BookRepository repo;
        new BookRepository();  // BAD           // Spring injects this at runtime
}                                            }
```

Spring supports three types of DI:

| Type | How it works | XML element |
|---|---|---|
| **Setter Injection** | Spring calls a `setXxx()` method | `<property name="..." ref="...">` |
| **Constructor Injection** | Spring calls the constructor with args | `<constructor-arg ref="...">` |
| **Field Injection** | Spring injects directly into field | `@Autowired` (annotation-based) |

---

## 2. Updated `applicationContext.xml` — Setter Injection

Modify `src/main/resources/applicationContext.xml` to inject `bookRepository` into `bookService` using a `<property>` element.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="
           http://www.springframework.org/schema/beans
           http://www.springframework.org/schema/beans/spring-beans.xsd">

    <!--
        Bean 1: BookRepository
        No dependencies — Spring creates this first.
    -->
    <bean id="bookRepository" class="com.library.repository.BookRepository" scope="singleton">
    </bean>

    <!--
        Bean 2: BookService
        Depends on BookRepository — Spring automatically creates BookRepository
        first, then calls bookService.setBookRepository(bookRepository).

        <property name="bookRepository" ...>
          - "name" must match the setter method: setBookRepository -> name="bookRepository"
          - "ref" references the id of another bean in this context
    -->
    <bean id="bookService" class="com.library.service.BookService" scope="singleton">
        <property name="bookRepository" ref="bookRepository" />
    </bean>

</beans>
```

### How Spring resolves `<property name="bookRepository" ref="bookRepository">`

```
Step 1: Spring instantiates BookRepository bean (id="bookRepository")
Step 2: Spring instantiates BookService bean (id="bookService")
Step 3: Spring sees <property name="bookRepository" ref="bookRepository">
Step 4: Spring calls bookService.setBookRepository(bookRepositoryInstance)
         ^--- "name" maps to setter: name = "bookRepository"
                                     setter = setBookRepository()
                                     (follows JavaBean convention: set + CapitalizedName)
```

---

## 3. Updated `BookService.java` — With Proper Setter

The `BookService` class must expose a **JavaBean-compliant setter** method so Spring can call it. The setter name must exactly match the `name` attribute in `<property>`.

```java
package com.library.service;

import com.library.repository.BookRepository;
import java.util.List;

/**
 * BookService provides business logic for library management operations.
 *
 * Dependency Injection: Spring injects BookRepository via setBookRepository().
 * This is configured in applicationContext.xml using <property name="bookRepository">.
 */
public class BookService {

    /**
     * The dependency that Spring will inject.
     * By declaring it as an interface/class field without 'new', we rely entirely on Spring.
     */
    private BookRepository bookRepository;

    public BookService() {
        System.out.println("[BookService] Bean instantiated by Spring IoC container.");
    }

    /**
     * SETTER INJECTION METHOD
     * Spring calls this method automatically when processing:
     *   <property name="bookRepository" ref="bookRepository" />
     *
     * Naming convention: set + "bookRepository" (capitalized) = setBookRepository
     *
     * @param bookRepository the BookRepository instance managed by Spring
     */
    public void setBookRepository(BookRepository bookRepository) {
        this.bookRepository = bookRepository;
        System.out.println("[BookService] BookRepository injected by Spring: "
                           + bookRepository.getClass().getSimpleName());
    }

    /**
     * Returns the injected repository — useful for testing and verification.
     */
    public BookRepository getBookRepository() {
        return bookRepository;
    }

    /**
     * Retrieves a book by ID from the repository.
     *
     * @param bookId must be a positive integer
     * @return the title of the book
     */
    public String getBook(int bookId) {
        if (bookId <= 0) {
            throw new IllegalArgumentException(
                "Book ID must be a positive integer. Received: " + bookId);
        }
        System.out.println("[BookService] getBook() called for ID: " + bookId);
        return bookRepository.findBookById(bookId);
    }

    /**
     * Retrieves all books from the repository.
     *
     * @return list of all book titles
     */
    public List<String> getAllBooks() {
        System.out.println("[BookService] getAllBooks() called.");
        return bookRepository.findAllBooks();
    }

    /**
     * Adds a new book after validating inputs.
     *
     * @param bookId unique book ID
     * @param title  title of the book
     */
    public void addNewBook(int bookId, String title) {
        if (title == null || title.trim().isEmpty()) {
            throw new IllegalArgumentException("Book title cannot be null or empty.");
        }
        if (bookId <= 0) {
            throw new IllegalArgumentException("Book ID must be positive.");
        }
        System.out.println("[BookService] addNewBook() - ID: " + bookId + ", Title: " + title);
        bookRepository.addBook(bookId, title);
    }

    /**
     * Removes a book by ID.
     *
     * @param bookId the ID of the book to remove
     * @return true if successfully removed
     */
    public boolean removeBook(int bookId) {
        System.out.println("[BookService] removeBook() called for ID: " + bookId);
        return bookRepository.removeBook(bookId);
    }

    /**
     * Returns the total book count.
     */
    public int getTotalBookCount() {
        return bookRepository.getBookCount();
    }
}
```

---

## 4. `BookRepository.java` — (Unchanged from Exercise 1)

```java
package com.library.repository;

import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

/**
 * BookRepository handles all data access for books.
 * Spring manages this as a singleton bean.
 */
public class BookRepository {

    private final Map<Integer, String> bookStore = new HashMap<>();

    public BookRepository() {
        bookStore.put(1, "Clean Code - Robert C. Martin");
        bookStore.put(2, "Effective Java - Joshua Bloch");
        bookStore.put(3, "Design Patterns - Gang of Four");
        System.out.println("[BookRepository] Instantiated with " +
                           bookStore.size() + " pre-loaded books.");
    }

    public String findBookById(int bookId) {
        return bookStore.getOrDefault(bookId, "Book not found for ID: " + bookId);
    }

    public List<String> findAllBooks() {
        return new ArrayList<>(bookStore.values());
    }

    public void addBook(int bookId, String title) {
        bookStore.put(bookId, title);
        System.out.println("[BookRepository] Book added: [" + bookId + "] " + title);
    }

    public boolean removeBook(int bookId) {
        String removed = bookStore.remove(bookId);
        if (removed != null) {
            System.out.println("[BookRepository] Book removed: [" + bookId + "] " + removed);
            return true;
        }
        System.out.println("[BookRepository] Remove failed: no book with ID " + bookId);
        return false;
    }

    public int getBookCount() {
        return bookStore.size();
    }
}
```

---

## 5. Updated `LibraryManagementApplication.java` — DI in Action

```java
package com.library.main;

import com.library.service.BookService;
import org.springframework.context.ApplicationContext;
import org.springframework.context.support.ClassPathXmlApplicationContext;

import java.util.List;

/**
 * Main application demonstrating Dependency Injection via Spring XML configuration.
 *
 * KEY DIFFERENCE from Exercise 1:
 *   Exercise 1: bookService.setBookRepository(bookRepository)  -- done MANUALLY in main()
 *   Exercise 2: Spring does this automatically from applicationContext.xml -- NO manual wiring
 */
public class LibraryManagementApplication {

    public static void main(String[] args) {

        System.out.println("==============================================");
        System.out.println("  Library Management - Dependency Injection");
        System.out.println("==============================================\n");

        // Spring loads applicationContext.xml, creates all beans,
        // and automatically injects bookRepository into bookService
        ApplicationContext context =
            new ClassPathXmlApplicationContext("applicationContext.xml");

        System.out.println("\n--- Context loaded. Spring has completed all DI. ---\n");

        // Retrieve only BookService — BookRepository is already injected into it by Spring
        // No need to retrieve BookRepository separately or call any setter manually
        BookService bookService = context.getBean("bookService", BookService.class);

        // Verify injection occurred (should not be null)
        if (bookService.getBookRepository() != null) {
            System.out.println("DI Verification: BookRepository is successfully injected into BookService!");
            System.out.println("Injected type: " +
                               bookService.getBookRepository().getClass().getName());
        }

        System.out.println("\n--- Test 1: Get all books ---");
        List<String> books = bookService.getAllBooks();
        books.forEach(b -> System.out.println("  => " + b));

        System.out.println("\n--- Test 2: Get book by ID ---");
        System.out.println("Book ID 1: " + bookService.getBook(1));
        System.out.println("Book ID 3: " + bookService.getBook(3));

        System.out.println("\n--- Test 3: Add a new book ---");
        bookService.addNewBook(4, "Spring in Action - Craig Walls");
        bookService.addNewBook(5, "Java Concurrency in Practice - Brian Goetz");
        System.out.println("Total books now: " + bookService.getTotalBookCount());

        System.out.println("\n--- Test 4: Remove a book ---");
        bookService.removeBook(2);
        System.out.println("Total books after removal: " + bookService.getTotalBookCount());

        System.out.println("\n--- Test 5: Business rule validation ---");
        try {
            bookService.addNewBook(6, "   ");   // blank title
        } catch (IllegalArgumentException e) {
            System.out.println("Caught validation error: " + e.getMessage());
        }

        // Close the context gracefully
        ((ClassPathXmlApplicationContext) context).close();

        System.out.println("\n==============================================");
        System.out.println("  Application Stopped");
        System.out.println("==============================================");
    }
}
```

---

## 6. Expected Console Output

```
==============================================
  Library Management - Dependency Injection
==============================================

[BookRepository] Instantiated with 3 pre-loaded books.
[BookService] Bean instantiated by Spring IoC container.
[BookService] BookRepository injected by Spring: BookRepository

--- Context loaded. Spring has completed all DI. ---

DI Verification: BookRepository is successfully injected into BookService!
Injected type: com.library.repository.BookRepository

--- Test 1: Get all books ---
[BookService] getAllBooks() called.
  => Clean Code - Robert C. Martin
  => Effective Java - Joshua Bloch
  => Design Patterns - Gang of Four

--- Test 2: Get book by ID ---
[BookService] getBook() called for ID: 1
Book ID 1: Clean Code - Robert C. Martin
[BookService] getBook() called for ID: 3
Book ID 3: Design Patterns - Gang of Four

--- Test 3: Add a new book ---
[BookService] addNewBook() - ID: 4, Title: Spring in Action - Craig Walls
[BookRepository] Book added: [4] Spring in Action - Craig Walls
[BookService] addNewBook() - ID: 5, Title: Java Concurrency in Practice - Brian Goetz
[BookRepository] Book added: [5] Java Concurrency in Practice - Brian Goetz
Total books now: 5

--- Test 4: Remove a book ---
[BookService] removeBook() called for ID: 2
[BookRepository] Book removed: [2] Effective Java - Joshua Bloch
Total books after removal: 4

--- Test 5: Business rule validation ---
Caught validation error: Book title cannot be null or empty.
```

---

## 7. Setter vs Constructor Injection — Comparison

### Setter Injection (Used in this Exercise)

```xml
<bean id="bookService" class="com.library.service.BookService">
    <property name="bookRepository" ref="bookRepository" />
</bean>
```

```java
public void setBookRepository(BookRepository repo) {
    this.bookRepository = repo;
}
```

### Constructor Injection (Alternative)

```xml
<bean id="bookService" class="com.library.service.BookService">
    <constructor-arg ref="bookRepository" />
</bean>
```

```java
public BookService(BookRepository bookRepository) {
    this.bookRepository = bookRepository;
}
```

| Criterion | Setter Injection | Constructor Injection |
|---|---|---|
| **Dependency required?** | Optional dependencies | Mandatory dependencies |
| **Immutability** | Field can be re-set | Field can be `final` |
| **Circular dependencies** | Resolved by Spring | May cause error |
| **Readability** | Clear setter names | All deps in constructor |
| **Spring recommendation** | Optional/re-configurable deps | Mandatory/immutable deps |

---

## 8. Key Takeaways

| Concept | Detail |
|---|---|
| **Setter Injection** | Spring calls `setXxx()` after bean creation; `name` in `<property>` maps to the setter |
| **`ref` attribute** | References another bean by its `id`; Spring resolves the dependency automatically |
| **Loose coupling** | `BookService` depends on `BookRepository` but never calls `new BookRepository()` |
| **IoC principle** | Control of object creation and wiring is **inverted** — Spring handles it, not your code |
| **Bean instantiation order** | Spring respects dependencies — `BookRepository` is created before `BookService` |
| **Testability** | With DI, you can inject a mock `BookRepository` in unit tests without changing `BookService` |
