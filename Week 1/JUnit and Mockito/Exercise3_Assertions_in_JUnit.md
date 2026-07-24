# Exercise 3: Assertions in JUnit

## Scenario
Learn and practice the full range of JUnit 5 assertion methods to validate expected versus actual behavior in unit tests.

## Overview of JUnit 5 Assertions

JUnit 5 provides a rich set of static assertion methods in the `org.junit.jupiter.api.Assertions` class. These methods are used to verify that code behaves as expected.

---

## Setup

**StringUtils.java** (Class Under Test)
```java
package com.junit.assertions;

import java.util.List;

public class StringUtils {

    public String reverse(String input) {
        if (input == null) return null;
        return new StringBuilder(input).reverse().toString();
    }

    public boolean isPalindrome(String input) {
        if (input == null) return false;
        String cleaned = input.toLowerCase().replaceAll("[^a-z0-9]", "");
        return cleaned.equals(new StringBuilder(cleaned).reverse().toString());
    }

    public int countVowels(String input) {
        if (input == null) throw new IllegalArgumentException("Input cannot be null");
        return (int) input.toLowerCase().chars()
                          .filter(c -> "aeiou".indexOf(c) >= 0)
                          .count();
    }

    public List<String> splitByDelimiter(String input, String delimiter) {
        if (input == null || input.isEmpty()) return List.of();
        return List.of(input.split(delimiter));
    }
}
```

---

## JUnit 5 Assertions Test Class

**StringUtilsAssertionsTest.java**
```java
package com.junit.assertions;

import org.junit.jupiter.api.*;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.ValueSource;

import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

@DisplayName("JUnit 5 Assertions Demo - StringUtils")
class StringUtilsAssertionsTest {

    StringUtils utils;

    @BeforeEach
    void setUp() {
        utils = new StringUtils();
    }

    // -------------------------------------------------------
    // 1. assertEquals / assertNotEquals
    // -------------------------------------------------------

    @Test
    @DisplayName("assertEquals: reverse of 'hello' is 'olleh'")
    void testEquals() {
        String result = utils.reverse("hello");
        assertEquals("olleh", result, "Reversed string should be 'olleh'");
    }

    @Test
    @DisplayName("assertNotEquals: reverse of 'abc' is not 'abc'")
    void testNotEquals() {
        String result = utils.reverse("abc");
        assertNotEquals("abc", result, "Reversed string should NOT be the same as input");
    }

    // -------------------------------------------------------
    // 2. assertTrue / assertFalse
    // -------------------------------------------------------

    @Test
    @DisplayName("assertTrue: 'racecar' is a palindrome")
    void testTrueCondition() {
        assertTrue(utils.isPalindrome("racecar"), "'racecar' must be a palindrome");
    }

    @Test
    @DisplayName("assertFalse: 'hello' is not a palindrome")
    void testFalseCondition() {
        assertFalse(utils.isPalindrome("hello"), "'hello' must NOT be a palindrome");
    }

    // -------------------------------------------------------
    // 3. assertNull / assertNotNull
    // -------------------------------------------------------

    @Test
    @DisplayName("assertNull: reverse of null returns null")
    void testNullResult() {
        String result = utils.reverse(null);
        assertNull(result, "Reversing null should return null");
    }

    @Test
    @DisplayName("assertNotNull: result object should not be null")
    void testNotNull() {
        StringUtils obj = new StringUtils();
        assertNotNull(obj, "StringUtils object must not be null");
    }

    // -------------------------------------------------------
    // 4. assertThrows
    // -------------------------------------------------------

    @Test
    @DisplayName("assertThrows: countVowels with null input throws IllegalArgumentException")
    void testExceptionThrown() {
        IllegalArgumentException ex = assertThrows(
            IllegalArgumentException.class,
            () -> utils.countVowels(null),
            "Should throw IllegalArgumentException for null input"
        );
        assertEquals("Input cannot be null", ex.getMessage());
    }

    @Test
    @DisplayName("assertDoesNotThrow: valid input does not throw")
    void testNoExceptionThrown() {
        assertDoesNotThrow(() -> utils.countVowels("hello"));
    }

    // -------------------------------------------------------
    // 5. assertAll – Group multiple assertions
    // -------------------------------------------------------

    @Test
    @DisplayName("assertAll: validate multiple properties at once")
    void testAssertAll() {
        String input = "Hello World";
        String reversed = utils.reverse(input);
        int vowelCount = utils.countVowels(input);

        assertAll("StringUtils operations on 'Hello World'",
            () -> assertEquals("dlroW olleH", reversed, "Reversed value mismatch"),
            () -> assertEquals(3, vowelCount, "Vowel count should be 3"),
            () -> assertFalse(utils.isPalindrome(input), "'Hello World' is not a palindrome")
        );
    }

    // -------------------------------------------------------
    // 6. assertIterableEquals
    // -------------------------------------------------------

    @Test
    @DisplayName("assertIterableEquals: split result matches expected list")
    void testIterableEquals() {
        List<String> result   = utils.splitByDelimiter("a,b,c,d", ",");
        List<String> expected = List.of("a", "b", "c", "d");
        assertIterableEquals(expected, result, "Split results must match expected list");
    }

    // -------------------------------------------------------
    // 7. assertArrayEquals
    // -------------------------------------------------------

    @Test
    @DisplayName("assertArrayEquals: split result as array matches expected")
    void testArrayEquals() {
        String[] result   = utils.splitByDelimiter("x-y-z", "-").toArray(new String[0]);
        String[] expected = {"x", "y", "z"};
        assertArrayEquals(expected, result, "Array elements must match exactly");
    }

    // -------------------------------------------------------
    // 8. Parameterized Tests
    // -------------------------------------------------------

    @ParameterizedTest
    @ValueSource(strings = {"racecar", "level", "madam", "A man a plan a canal Panama"})
    @DisplayName("assertTrue: known palindromes are detected correctly")
    void testPalindromes(String input) {
        assertTrue(utils.isPalindrome(input), input + " should be identified as a palindrome");
    }
}
```

---

## Expected Test Results

```
[INFO] Running com.junit.assertions.StringUtilsAssertionsTest
[INFO] Tests run: 12, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
```

---

## Assertions Reference Table

| Assertion Method | Description |
|---|---|
| `assertEquals(exp, act)` | Checks that expected equals actual |
| `assertNotEquals(exp, act)` | Checks that expected does NOT equal actual |
| `assertTrue(condition)` | Checks condition is `true` |
| `assertFalse(condition)` | Checks condition is `false` |
| `assertNull(obj)` | Checks object is `null` |
| `assertNotNull(obj)` | Checks object is NOT `null` |
| `assertThrows(type, executable)` | Checks a specific exception is thrown |
| `assertDoesNotThrow(executable)` | Checks no exception is thrown |
| `assertAll(executables...)` | Groups multiple assertions; all run even if one fails |
| `assertIterableEquals(exp, act)` | Checks iterables have the same elements in order |
| `assertArrayEquals(exp, act)` | Checks arrays are equal element-by-element |
| `assertSame(exp, act)` | Checks that both references point to the same object |
| `assertTimeout(duration, exec)` | Checks execution completes within a time limit |

## Key Takeaways
- Use `assertAll()` when you want all assertions to run even if some fail — better for diagnostics.
- Use `assertThrows()` to test exception-handling code paths.
- Use `@ParameterizedTest` with `@ValueSource` to run the same test with multiple inputs.
- Provide descriptive messages in assertions to make failure reports easier to understand.
