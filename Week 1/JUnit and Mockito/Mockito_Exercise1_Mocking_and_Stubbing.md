# Exercise 1: Mocking and Stubbing with Mockito

## Scenario
Learn how to use Mockito to create mock objects and stub their behaviors, allowing you to test units in isolation without relying on real implementations of their dependencies.

## Maven Dependency Setup

Add Mockito to your `pom.xml`:
```xml
<dependency>
    <groupId>org.mockito</groupId>
    <artifactId>mockito-core</artifactId>
    <version>5.5.0</version>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.mockito</groupId>
    <artifactId>mockito-junit-jupiter</artifactId>
    <version>5.5.0</version>
    <scope>test</scope>
</dependency>
```

---

## Application Code

**UserRepository.java** (Interface – to be mocked)
```java
package com.mockito.demo;

public interface UserRepository {
    User findById(int id);
    boolean save(User user);
    void delete(int id);
}
```

**User.java**
```java
package com.mockito.demo;

public class User {
    private int    id;
    private String name;
    private String email;

    public User(int id, String name, String email) {
        this.id    = id;
        this.name  = name;
        this.email = email;
    }

    public int    getId()    { return id;    }
    public String getName()  { return name;  }
    public String getEmail() { return email; }

    @Override
    public String toString() {
        return "User{id=" + id + ", name='" + name + "', email='" + email + "'}";
    }
}
```

**UserService.java** (Class Under Test – depends on UserRepository)
```java
package com.mockito.demo;

public class UserService {

    private final UserRepository userRepository;

    // Constructor Injection
    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }

    public User getUserById(int id) {
        User user = userRepository.findById(id);
        if (user == null) {
            throw new RuntimeException("User not found with ID: " + id);
        }
        return user;
    }

    public String registerUser(User user) {
        if (user == null) return "Invalid user";
        boolean saved = userRepository.save(user);
        return saved ? "User registered successfully: " + user.getName()
                     : "Registration failed for: " + user.getName();
    }

    public void removeUser(int id) {
        userRepository.delete(id);
        System.out.println("User with ID " + id + " removed.");
    }
}
```

---

## Mockito Test: Mocking and Stubbing

**UserServiceMockingTest.java**
```java
package com.mockito.demo;

import org.junit.jupiter.api.*;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.*;
import org.mockito.junit.jupiter.MockitoExtension;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
@DisplayName("UserService Tests – Mocking and Stubbing with Mockito")
class UserServiceMockingTest {

    // ─── Create a Mock of UserRepository ──────────────────────────────────────
    @Mock
    private UserRepository userRepository;

    // ─── Inject the mock into UserService ─────────────────────────────────────
    @InjectMocks
    private UserService userService;

    private User sampleUser;

    @BeforeEach
    void setUp() {
        sampleUser = new User(1, "Alice Johnson", "alice@example.com");
    }

    // ─── TEST 1: Stubbing a return value ──────────────────────────────────────
    @Test
    @DisplayName("getUserById: returns user when found")
    void testGetUserById_Found() {
        // ARRANGE – Stub: when findById(1) is called, return sampleUser
        when(userRepository.findById(1)).thenReturn(sampleUser);

        // ACT
        User result = userService.getUserById(1);

        // ASSERT
        assertNotNull(result);
        assertEquals("Alice Johnson", result.getName());
        assertEquals("alice@example.com", result.getEmail());
    }

    // ─── TEST 2: Stubbing a null return (to test exception path) ─────────────
    @Test
    @DisplayName("getUserById: throws exception when user not found")
    void testGetUserById_NotFound() {
        // ARRANGE – Stub: when findById(99) is called, return null
        when(userRepository.findById(99)).thenReturn(null);

        // ACT & ASSERT
        RuntimeException ex = assertThrows(
            RuntimeException.class,
            () -> userService.getUserById(99)
        );
        assertEquals("User not found with ID: 99", ex.getMessage());
    }

    // ─── TEST 3: Stubbing a boolean return ────────────────────────────────────
    @Test
    @DisplayName("registerUser: returns success message when save succeeds")
    void testRegisterUser_Success() {
        // ARRANGE – Stub: when save(sampleUser) is called, return true
        when(userRepository.save(sampleUser)).thenReturn(true);

        // ACT
        String message = userService.registerUser(sampleUser);

        // ASSERT
        assertEquals("User registered successfully: Alice Johnson", message);
    }

    @Test
    @DisplayName("registerUser: returns failure message when save fails")
    void testRegisterUser_Failure() {
        // ARRANGE – Stub: when save(sampleUser) is called, return false
        when(userRepository.save(sampleUser)).thenReturn(false);

        // ACT
        String message = userService.registerUser(sampleUser);

        // ASSERT
        assertEquals("Registration failed for: Alice Johnson", message);
    }

    // ─── TEST 4: Stubbing a void method to throw exception ────────────────────
    @Test
    @DisplayName("removeUser: throws exception during delete")
    void testRemoveUser_ThrowsException() {
        // ARRANGE – Stub: when delete(1) is called, throw RuntimeException
        doThrow(new RuntimeException("DB connection failed"))
            .when(userRepository).delete(1);

        // ACT & ASSERT
        RuntimeException ex = assertThrows(
            RuntimeException.class,
            () -> userService.removeUser(1)
        );
        assertEquals("DB connection failed", ex.getMessage());
    }

    // ─── TEST 5: Argument Matchers ────────────────────────────────────────────
    @Test
    @DisplayName("getUserById: using anyInt() argument matcher")
    void testGetUserById_WithAnyMatcher() {
        // ARRANGE – Stub using anyInt() matcher: returns sampleUser for any ID
        when(userRepository.findById(anyInt())).thenReturn(sampleUser);

        // ACT
        User result1 = userService.getUserById(5);
        User result2 = userService.getUserById(100);

        // ASSERT
        assertEquals("Alice Johnson", result1.getName());
        assertEquals("Alice Johnson", result2.getName());
    }

    // ─── TEST 6: Consecutive Return Values ────────────────────────────────────
    @Test
    @DisplayName("findById: returns different values on consecutive calls")
    void testConsecutiveReturns() {
        User user2 = new User(2, "Bob Smith", "bob@example.com");

        // ARRANGE – First call returns sampleUser, second returns user2, third returns null
        when(userRepository.findById(1))
            .thenReturn(sampleUser)
            .thenReturn(user2)
            .thenReturn(null);

        // ACT & ASSERT
        assertEquals("Alice Johnson", userRepository.findById(1).getName());  // 1st call
        assertEquals("Bob Smith",     userRepository.findById(1).getName());  // 2nd call
        assertNull(userRepository.findById(1));                                // 3rd call
    }
}
```

---

## Key Mockito Concepts Used

| Concept | Syntax | Description |
|---|---|---|
| **Mock Creation** | `@Mock` | Creates a mock object |
| **Inject Mocks** | `@InjectMocks` | Injects mocks into the class under test |
| **Stubbing return** | `when(mock.method()).thenReturn(value)` | Defines what a mock method returns |
| **Stubbing void** | `doThrow(ex).when(mock).method()` | Makes a void method throw an exception |
| **Argument Matchers** | `anyInt()`, `anyString()`, `eq(val)` | Flexible argument matching |
| **Consecutive Returns** | `.thenReturn(v1).thenReturn(v2)` | Different values on successive calls |
| **Real Calls** | `thenCallRealMethod()` | Calls the actual method implementation |

## Key Takeaways
- Mocking isolates the unit under test from its **dependencies** (e.g., database, network, external services).
- Stubbing defines the **expected behavior** of mock methods without executing real logic.
- Use `@ExtendWith(MockitoExtension.class)` with JUnit 5 to enable Mockito annotations.
- Use `when(...).thenReturn(...)` for stubbing return values and `doThrow(...).when(...)` for void methods.
