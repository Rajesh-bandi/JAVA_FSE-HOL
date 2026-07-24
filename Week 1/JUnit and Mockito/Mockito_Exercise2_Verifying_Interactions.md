# Exercise 2: Verifying Interactions with Mockito

## Scenario
After calling a method on the class under test, use Mockito's `verify()` to confirm that specific interactions occurred on the mock objects — checking which methods were called, how many times, and with what arguments.

---

## Application Code (reused from Exercise 1)

- `User.java`, `UserRepository.java`, `UserService.java` — same as Exercise 1.

Additionally:

**NotificationService.java** (Interface to mock)
```java
package com.mockito.verify;

public interface NotificationService {
    void sendEmail(String to, String subject, String body);
    void sendSms(String phone, String message);
}
```

**OrderService.java** (Class Under Test)
```java
package com.mockito.verify;

public class OrderService {

    private final UserRepository     userRepository;
    private final NotificationService notificationService;

    public OrderService(UserRepository userRepository,
                        NotificationService notificationService) {
        this.userRepository      = userRepository;
        this.notificationService = notificationService;
    }

    public String placeOrder(int userId, String item) {
        User user = userRepository.findById(userId);
        if (user == null) {
            return "Order failed: User not found";
        }

        // Simulate order placement
        String confirmationMsg = "Order placed for " + item;
        notificationService.sendEmail(
            user.getEmail(),
            "Order Confirmation",
            "Your order for '" + item + "' has been placed!"
        );

        return confirmationMsg;
    }

    public void cancelOrder(int userId, String orderId) {
        User user = userRepository.findById(userId);
        if (user != null) {
            notificationService.sendEmail(
                user.getEmail(),
                "Order Cancelled",
                "Your order " + orderId + " has been cancelled."
            );
            notificationService.sendSms(
                "9876543210",
                "Order " + orderId + " cancelled for " + user.getName()
            );
        }
    }
}
```

---

## Mockito Test: Verifying Interactions

**OrderServiceVerifyTest.java**
```java
package com.mockito.verify;

import org.junit.jupiter.api.*;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.*;
import org.mockito.junit.jupiter.MockitoExtension;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
@DisplayName("OrderService Tests – Verifying Interactions with Mockito")
class OrderServiceVerifyTest {

    @Mock
    private UserRepository      userRepository;

    @Mock
    private NotificationService notificationService;

    @InjectMocks
    private OrderService orderService;

    private User sampleUser;

    @BeforeEach
    void setUp() {
        sampleUser = new User(1, "Alice Johnson", "alice@example.com");
    }

    // ─── TEST 1: verify() – basic interaction verification ───────────────────
    @Test
    @DisplayName("placeOrder: verify that sendEmail was called once")
    void testPlaceOrder_VerifySendEmailCalled() {
        // ARRANGE
        when(userRepository.findById(1)).thenReturn(sampleUser);

        // ACT
        String result = orderService.placeOrder(1, "Laptop");

        // ASSERT – verify the result
        assertEquals("Order placed for Laptop", result);

        // VERIFY – confirm sendEmail was called exactly once with specific args
        verify(notificationService, times(1)).sendEmail(
            "alice@example.com",
            "Order Confirmation",
            "Your order for 'Laptop' has been placed!"
        );
    }

    // ─── TEST 2: verify() with times() ────────────────────────────────────────
    @Test
    @DisplayName("cancelOrder: verify email and SMS both called exactly once")
    void testCancelOrder_VerifyBothNotificationsCalled() {
        // ARRANGE
        when(userRepository.findById(1)).thenReturn(sampleUser);

        // ACT
        orderService.cancelOrder(1, "ORD-101");

        // VERIFY – email sent once
        verify(notificationService, times(1)).sendEmail(
            "alice@example.com",
            "Order Cancelled",
            "Your order ORD-101 has been cancelled."
        );

        // VERIFY – SMS sent once
        verify(notificationService, times(1)).sendSms(
            "9876543210",
            "Order ORD-101 cancelled for Alice Johnson"
        );
    }

    // ─── TEST 3: verifyNoInteractions() ───────────────────────────────────────
    @Test
    @DisplayName("placeOrder: when user not found, notifications are NOT sent")
    void testPlaceOrder_UserNotFound_NoNotifications() {
        // ARRANGE – user not found
        when(userRepository.findById(99)).thenReturn(null);

        // ACT
        String result = orderService.placeOrder(99, "Phone");

        // ASSERT
        assertEquals("Order failed: User not found", result);

        // VERIFY – no notifications should have been sent
        verifyNoInteractions(notificationService);
    }

    // ─── TEST 4: verify never() ───────────────────────────────────────────────
    @Test
    @DisplayName("placeOrder: verify sendSms was NEVER called")
    void testPlaceOrder_SmsNeverCalled() {
        // ARRANGE
        when(userRepository.findById(1)).thenReturn(sampleUser);

        // ACT
        orderService.placeOrder(1, "Tablet");

        // VERIFY – SMS should never be called for placeOrder
        verify(notificationService, never()).sendSms(anyString(), anyString());
    }

    // ─── TEST 5: verify with Argument Captors ─────────────────────────────────
    @Test
    @DisplayName("placeOrder: capture and inspect email arguments using ArgumentCaptor")
    void testPlaceOrder_ArgumentCaptor() {
        // ARRANGE
        when(userRepository.findById(1)).thenReturn(sampleUser);

        // ACT
        orderService.placeOrder(1, "Monitor");

        // VERIFY – capture the arguments passed to sendEmail
        ArgumentCaptor<String> toCaptor      = ArgumentCaptor.forClass(String.class);
        ArgumentCaptor<String> subjectCaptor = ArgumentCaptor.forClass(String.class);
        ArgumentCaptor<String> bodyCaptor    = ArgumentCaptor.forClass(String.class);

        verify(notificationService).sendEmail(
            toCaptor.capture(),
            subjectCaptor.capture(),
            bodyCaptor.capture()
        );

        // Inspect captured values
        assertEquals("alice@example.com",                              toCaptor.getValue());
        assertEquals("Order Confirmation",                             subjectCaptor.getValue());
        assertTrue(bodyCaptor.getValue().contains("Monitor"),
            "Email body should contain the ordered item 'Monitor'");
    }

    // ─── TEST 6: verify interaction count with atLeast / atMost ──────────────
    @Test
    @DisplayName("findById: called at least once during cancelOrder")
    void testCancelOrder_FindByIdCalledAtLeastOnce() {
        // ARRANGE
        when(userRepository.findById(1)).thenReturn(sampleUser);

        // ACT
        orderService.cancelOrder(1, "ORD-202");

        // VERIFY – findById called at least once
        verify(userRepository, atLeastOnce()).findById(1);

        // VERIFY – findById called at most 2 times
        verify(userRepository, atMost(2)).findById(1);
    }

    // ─── TEST 7: verifyNoMoreInteractions() ───────────────────────────────────
    @Test
    @DisplayName("placeOrder: no unexpected interactions after order placed")
    void testPlaceOrder_NoMoreInteractions() {
        // ARRANGE
        when(userRepository.findById(1)).thenReturn(sampleUser);

        // ACT
        orderService.placeOrder(1, "Keyboard");

        // VERIFY expected interactions
        verify(userRepository).findById(1);
        verify(notificationService).sendEmail(
            eq("alice@example.com"),
            eq("Order Confirmation"),
            anyString()
        );

        // VERIFY no additional unexpected interactions occurred
        verifyNoMoreInteractions(userRepository, notificationService);
    }
}
```

---

## Mockito Verification Methods Reference

| Method | Description |
|---|---|
| `verify(mock).method(args)` | Verifies method was called exactly once |
| `verify(mock, times(n)).method(args)` | Verifies method was called exactly n times |
| `verify(mock, never()).method(args)` | Verifies method was NEVER called |
| `verify(mock, atLeastOnce()).method(args)` | Verifies called at least once |
| `verify(mock, atLeast(n)).method(args)` | Verifies called at least n times |
| `verify(mock, atMost(n)).method(args)` | Verifies called at most n times |
| `verifyNoInteractions(mock)` | Verifies zero interactions with a mock |
| `verifyNoMoreInteractions(mock)` | Verifies no unexpected interactions |
| `ArgumentCaptor.capture()` | Captures method arguments for inspection |

## Argument Matchers in Verify

| Matcher | Usage |
|---|---|
| `anyString()` | Matches any String argument |
| `anyInt()` | Matches any int argument |
| `eq("value")` | Matches exact value |
| `contains("text")` | Matches string containing text |
| `any(Class.class)` | Matches any object of given type |

## Key Takeaways
- `verify()` confirms **interactions happened** — essential for testing void methods.
- Use `ArgumentCaptor` when you need to **inspect the actual arguments** passed to a mock.
- `verifyNoInteractions()` ensures a mock was **completely unused** in a test scenario.
- `verifyNoMoreInteractions()` catches **unexpected extra calls** that weren't planned.
- Always verify only what's **relevant to the test** — over-specifying makes tests fragile.
