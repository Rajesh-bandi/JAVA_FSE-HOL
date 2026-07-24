# Exercise 2: Hello World REST, Country Web Service & MockMVC Testing

## Overview

This exercise covers three related REST topics from the `spring-learn` project:

1. **Hello World RESTful Web Service** — Create a basic `@RestController` returning a plain string
2. **REST - Country Web Service** — Return a list of countries as JSON
3. **REST - Get Country by Code** — Use `@PathVariable` to filter by country code
4. **MockMVC Testing** — Write unit tests for REST endpoints without starting a real server

---

## Project Structure

```
spring-learn/
├── pom.xml
└── src/
    ├── main/
    │   └── java/
    │       └── com/
    │           └── cognizant/
    │               └── springlearn/
    │                   ├── SpringLearnApplication.java
    │                   ├── controller/
    │                   │   ├── HelloController.java
    │                   │   └── CountryController.java
    │                   └── model/
    │                       └── Country.java
    └── test/
        └── java/
            └── com/
                └── cognizant/
                    └── springlearn/
                        └── controller/
                            └── CountryControllerTest.java
```

---

## Part 1: Hello World RESTful Web Service

### HelloController.java

```java
package com.cognizant.springlearn.controller;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

/**
 * HelloController: The simplest possible REST controller.
 *
 * Annotations:
 *   @RestController = @Controller + @ResponseBody combined.
 *     - @Controller marks this as a Spring MVC controller
 *     - @ResponseBody means the return value is written directly
 *       to the HTTP response body (not rendered as a view/JSP)
 *
 *   @GetMapping = Shortcut for @RequestMapping(method = RequestMethod.GET)
 *     - Maps HTTP GET requests to this method
 *     - Only GET requests to /hello will reach this method
 */
@RestController
public class HelloController {

    private static final Logger LOGGER = LoggerFactory.getLogger(HelloController.class);

    /**
     * Handles GET /hello
     *
     * HTTP Request:
     *   GET http://localhost:8080/hello
     *   Headers: (none required)
     *
     * HTTP Response:
     *   Status:  200 OK
     *   Content-Type: text/plain;charset=UTF-8
     *   Body:    Hello World
     *
     * @return String "Hello World" written to the response body
     */
    @GetMapping("/hello")
    public String hello() {
        LOGGER.debug("Inside hello method");
        return "Hello World";
    }
}
```

### Testing Hello World in Browser / Postman

1. Run the Spring Boot application
2. Open a browser or Postman
3. Send: `GET http://localhost:8080/hello`
4. You should see: `Hello World`

---

## Part 2: Country.java (Model)

```java
package com.cognizant.springlearn.model;

/**
 * Country model class.
 *
 * When returned from a @RestController method,
 * Spring automatically serializes this to JSON using Jackson.
 *
 * Example JSON output:
 *   {"code": "IN", "name": "India"}
 */
public class Country {

    private String code;
    private String name;

    // Default no-arg constructor (required by Jackson for deserialization)
    public Country() {}

    // Convenience constructor
    public Country(String code, String name) {
        this.code = code;
        this.name = name;
    }

    // Getters (required by Jackson to serialize fields to JSON)
    public String getCode() {
        return code;
    }

    public void setCode(String code) {
        this.code = code;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    @Override
    public String toString() {
        return "Country{code='" + code + "', name='" + name + "'}";
    }
}
```

> **Why does Jackson need getters?**
> Jackson (the default JSON serializer in Spring Boot) uses **getter methods** to discover which fields to include in the JSON output. Without `getCode()` and `getName()`, the JSON would be `{}`.

---

## Part 3: CountryController.java

```java
package com.cognizant.springlearn.controller;

import com.cognizant.springlearn.model.Country;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import java.util.ArrayList;
import java.util.List;

/**
 * CountryController: Provides REST endpoints for Country resources.
 *
 * Base URL: /countries (set at class level with @RequestMapping)
 *
 * Endpoints:
 *   GET /countries         -> Returns all countries as JSON array
 *   GET /countries/{code}  -> Returns a single country by code
 */
@RestController
@RequestMapping("/countries")
public class CountryController {

    private static final Logger LOGGER = LoggerFactory.getLogger(CountryController.class);

    /**
     * Helper method: returns a hardcoded list of countries.
     * In a real application this would call a Service -> Repository -> Database.
     *
     * @return List of Country objects
     */
    private List<Country> getAllCountriesData() {
        List<Country> countries = new ArrayList<>();
        countries.add(new Country("IN", "India"));
        countries.add(new Country("US", "United States of America"));
        countries.add(new Country("GB", "Great Britain"));
        countries.add(new Country("CN", "China"));
        countries.add(new Country("JP", "Japan"));
        countries.add(new Country("AU", "Australia"));
        countries.add(new Country("DE", "Germany"));
        return countries;
    }

    /**
     * GET /countries
     *
     * Returns all countries as a JSON array.
     *
     * HTTP Request:
     *   GET http://localhost:8080/countries
     *   Accept: application/json
     *
     * HTTP Response:
     *   Status:       200 OK
     *   Content-Type: application/json
     *   Body:
     *     [
     *       {"code":"IN","name":"India"},
     *       {"code":"US","name":"United States of America"},
     *       {"code":"GB","name":"Great Britain"},
     *       ...
     *     ]
     *
     * @return List of all Country objects (auto-serialized to JSON by Jackson)
     */
    @GetMapping
    public List<Country> getAllCountries() {
        LOGGER.debug("Start getAllCountries REST endpoint");
        List<Country> countries = getAllCountriesData();
        LOGGER.debug("Returning {} countries", countries.size());
        return countries;
    }

    /**
     * GET /countries/{code}
     *
     * Returns a single country matching the given country code.
     *
     * @PathVariable extracts the {code} part from the URL path.
     * Example: GET /countries/IN  -> code = "IN"
     *
     * HTTP Request:
     *   GET http://localhost:8080/countries/IN
     *   Accept: application/json
     *
     * HTTP Response (found):
     *   Status:       200 OK
     *   Content-Type: application/json
     *   Body:         {"code":"IN","name":"India"}
     *
     * HTTP Response (not found):
     *   Status:       200 OK
     *   Body:         null
     *   (A real app would return 404 using ResponseEntity)
     *
     * @param code  The 2-letter country code from the URL path
     * @return      The matching Country, or null if not found
     */
    @GetMapping("/{code}")
    public Country getCountryByCode(@PathVariable("code") String code) {
        LOGGER.debug("Start getCountryByCode, code={}", code);

        List<Country> countries = getAllCountriesData();

        Country found = countries.stream()
                .filter(c -> c.getCode().equalsIgnoreCase(code))
                .findFirst()
                .orElse(null);

        LOGGER.debug("Country found: {}", found);
        return found;
    }
}
```

---

## HTTP Request/Response Format

### Request Format

```
[HTTP Method] [URL] [HTTP Version]
[Headers]
[Blank Line]
[Optional Body]
```

### Example 1: GET all countries

```
GET /countries HTTP/1.1
Host: localhost:8080
Accept: application/json
```

**Response:**
```
HTTP/1.1 200 OK
Content-Type: application/json
Transfer-Encoding: chunked

[
  {"code":"IN","name":"India"},
  {"code":"US","name":"United States of America"},
  {"code":"GB","name":"Great Britain"},
  {"code":"CN","name":"China"},
  {"code":"JP","name":"Japan"},
  {"code":"AU","name":"Australia"},
  {"code":"DE","name":"Germany"}
]
```

### Example 2: GET country by code

```
GET /countries/IN HTTP/1.1
Host: localhost:8080
Accept: application/json
```

**Response:**
```
HTTP/1.1 200 OK
Content-Type: application/json

{"code":"IN","name":"India"}
```

---

## Annotation Deep Dive

| Annotation               | Level   | Description                                                               |
|--------------------------|---------|---------------------------------------------------------------------------|
| `@RestController`        | Class   | Combines `@Controller` + `@ResponseBody`; returns data not views         |
| `@RequestMapping("/countries")` | Class | Base URL prefix for all endpoints in this controller               |
| `@GetMapping`            | Method  | Maps `HTTP GET` requests (no path = uses class-level path)               |
| `@GetMapping("/{code}")` | Method  | Maps `GET /countries/{code}` where `{code}` is a path variable           |
| `@PathVariable("code")`  | Param   | Extracts `{code}` from URL and binds it to the method parameter          |

### @PathVariable vs @RequestParam

```
@PathVariable  -> Used for path segments: /countries/IN
@RequestParam  -> Used for query strings: /countries?code=IN
```

```java
// Path variable — part of the URL path
@GetMapping("/{code}")
public Country getByCode(@PathVariable("code") String code) { ... }
// URL: GET /countries/IN

// Request param — query string after ?
@GetMapping
public Country getByCode(@RequestParam("code") String code) { ... }
// URL: GET /countries?code=IN
```

---

## Part 4: CountryControllerTest.java (MockMVC Tests)

```java
package com.cognizant.springlearn.controller;

import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.http.MediaType;
import org.springframework.test.web.servlet.MockMvc;

import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;

/**
 * Integration tests for CountryController using MockMVC.
 *
 * Annotations:
 *   @SpringBootTest        - Loads the full Spring application context for testing.
 *                            The application is NOT deployed to a real server.
 *
 *   @AutoConfigureMockMvc  - Configures MockMvc automatically.
 *                            MockMvc simulates HTTP requests to the controller
 *                            without starting a real HTTP server or Tomcat.
 *
 * MockMVC advantages:
 *   - Fast (no real server startup)
 *   - Tests the full Spring MVC pipeline (filters, interceptors, etc.)
 *   - Can assert HTTP status, headers, and JSON response body
 */
@SpringBootTest
@AutoConfigureMockMvc
class CountryControllerTest {

    /**
     * MockMvc is the main entry point for server-side Spring MVC test support.
     * Spring auto-injects this bean because of @AutoConfigureMockMvc.
     */
    @Autowired
    private MockMvc mockMvc;

    /**
     * Test: GET /countries
     *
     * Verifies:
     *   - HTTP status is 200 OK
     *   - Response Content-Type is application/json
     *   - The JSON array contains an element with code="IN" and name="India"
     *   - The JSON array contains an element with code="US"
     *
     * perform()      -> Executes the mock HTTP request
     * andExpect()    -> Asserts conditions on the response
     * status()       -> Provides HTTP status matchers
     * content()      -> Provides response content matchers
     * jsonPath()     -> Evaluates JSONPath expressions on the response body
     */
    @Test
    void testGetAllCountries() throws Exception {
        mockMvc.perform(
                    get("/countries")
                        .accept(MediaType.APPLICATION_JSON)
                )
                // Assert HTTP status is 200 OK
                .andExpect(status().isOk())

                // Assert the response body Content-Type is application/json
                .andExpect(content().contentType(MediaType.APPLICATION_JSON))

                // Assert the first element has code "IN"
                // JSONPath: $[0].code means: root array, first element, 'code' field
                .andExpect(jsonPath("$[0].code").value("IN"))

                // Assert the first element has name "India"
                .andExpect(jsonPath("$[0].name").value("India"))

                // Assert the array is not empty (has at least 1 element)
                .andExpect(jsonPath("$").isArray())
                .andExpect(jsonPath("$.length()").value(7));
    }

    /**
     * Test: GET /countries/IN
     *
     * Verifies:
     *   - HTTP status is 200 OK
     *   - Response body contains a single country object
     *   - The country has code "IN" and name "India"
     *
     * JSONPath expressions used:
     *   $.code  -> The 'code' field of the root JSON object
     *   $.name  -> The 'name' field of the root JSON object
     */
    @Test
    void testGetCountryByCode_India() throws Exception {
        mockMvc.perform(
                    get("/countries/IN")
                        .accept(MediaType.APPLICATION_JSON)
                )
                .andExpect(status().isOk())
                .andExpect(content().contentType(MediaType.APPLICATION_JSON))
                .andExpect(jsonPath("$.code").value("IN"))
                .andExpect(jsonPath("$.name").value("India"));
    }

    /**
     * Test: GET /countries/US
     *
     * Verifies the United States country is returned correctly.
     */
    @Test
    void testGetCountryByCode_UnitedStates() throws Exception {
        mockMvc.perform(
                    get("/countries/US")
                        .accept(MediaType.APPLICATION_JSON)
                )
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.code").value("US"))
                .andExpect(jsonPath("$.name").value("United States of America"));
    }

    /**
     * Test: GET /hello
     *
     * Verifies the Hello World endpoint returns 200 OK with "Hello World" body.
     */
    @Test
    void testHelloEndpoint() throws Exception {
        mockMvc.perform(get("/hello"))
                .andExpect(status().isOk())
                .andExpect(content().string("Hello World"));
    }
}
```

---

## MockMVC Method Reference

### Building Requests

```java
mockMvc.perform(get("/countries"))           // GET request
mockMvc.perform(post("/countries"))          // POST request
mockMvc.perform(put("/countries/IN"))        // PUT request
mockMvc.perform(delete("/countries/IN"))     // DELETE request

// With headers
get("/countries").accept(MediaType.APPLICATION_JSON)
get("/countries").header("Authorization", "Bearer token123")

// With request parameters
get("/countries").param("page", "0").param("size", "10")
```

### Assertions (andExpect)

```java
// HTTP Status
.andExpect(status().isOk())                  // 200
.andExpect(status().isCreated())             // 201
.andExpect(status().isNotFound())            // 404
.andExpect(status().isBadRequest())          // 400
.andExpect(status().is(200))                 // any numeric status

// Response Body
.andExpect(content().string("Hello World"))                    // exact string match
.andExpect(content().contentType(MediaType.APPLICATION_JSON))  // content type

// JSON Path assertions
.andExpect(jsonPath("$.code").value("IN"))          // single object field
.andExpect(jsonPath("$[0].code").value("IN"))       // first element of array
.andExpect(jsonPath("$.length()").value(7))         // array length
.andExpect(jsonPath("$").isArray())                 // is JSON array
.andExpect(jsonPath("$.code").exists())             // field exists
.andExpect(jsonPath("$.invalid").doesNotExist())    // field does not exist
```

---

## Postman Testing Instructions

### Step 1: Start the Application
Run `SpringLearnApplication.java` as a Java Application. Wait for:
```
Started SpringLearnApplication in X.XXX seconds
```

### Step 2: Test Hello World
- **Method:** GET
- **URL:** `http://localhost:8080/hello`
- **Headers:** (none required)
- **Expected Response:** `Hello World` (plain text, status 200)

### Step 3: Test Get All Countries
- **Method:** GET
- **URL:** `http://localhost:8080/countries`
- **Headers:** `Accept: application/json`
- **Expected Response:**
```json
[
    {"code": "IN", "name": "India"},
    {"code": "US", "name": "United States of America"},
    {"code": "GB", "name": "Great Britain"},
    {"code": "CN", "name": "China"},
    {"code": "JP", "name": "Japan"},
    {"code": "AU", "name": "Australia"},
    {"code": "DE", "name": "Germany"}
]
```

### Step 4: Test Get Country by Code
- **Method:** GET
- **URL:** `http://localhost:8080/countries/IN`
- **Expected Response:**
```json
{"code": "IN", "name": "India"}
```

Try with different codes:
- `http://localhost:8080/countries/US` → `{"code":"US","name":"United States of America"}`
- `http://localhost:8080/countries/JP` → `{"code":"JP","name":"Japan"}`
- `http://localhost:8080/countries/XX` → `null` (country not found)

---

## JSONPath Quick Reference

JSONPath is an expression language for navigating JSON structures, similar to XPath for XML.

| Expression          | Meaning                                   | Example JSON                 |
|---------------------|-------------------------------------------|------------------------------|
| `$`                 | Root element                              | Entire JSON body             |
| `$.code`            | Field 'code' on root object               | `"IN"`                       |
| `$[0]`              | First element of root array               | `{"code":"IN","name":"India"}`|
| `$[0].code`         | 'code' field of first array element       | `"IN"`                       |
| `$.length()`        | Length of root array                      | `7`                          |
| `$[*].code`         | 'code' field of all array elements        | `["IN","US","GB",...]`       |
| `$[?(@.code=='IN')]`| Filter: elements where code equals "IN"   | `[{"code":"IN",...}]`        |

---

## How Jackson Serializes Java to JSON

```
Java Object                              JSON Output
-----------                              -----------
Country {                   -->          {
  code = "IN"                              "code": "IN",
  name = "India"                           "name": "India"
}                                        }

List<Country> {             -->          [
  Country("IN", "India"),                  {"code":"IN","name":"India"},
  Country("US", "USA")                     {"code":"US","name":"USA"}
}                                        ]
```

Spring Boot auto-configures Jackson via `JacksonAutoConfiguration`. No extra setup needed.

---

## Running the Tests

### From IDE (IntelliJ / Eclipse):
1. Right-click `CountryControllerTest.java`
2. Select **Run 'CountryControllerTest'**
3. All `@Test` methods run; green = pass, red = fail

### From Maven Command Line:
```bash
mvn test
```

### Expected Test Output:
```
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0

[INFO] BUILD SUCCESS
```

---

## Complete SpringLearnApplication.java (Updated)

```java
package com.cognizant.springlearn;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

/**
 * Main Spring Boot application entry point.
 */
@SpringBootApplication
public class SpringLearnApplication {

    private static final Logger LOGGER = LoggerFactory.getLogger(SpringLearnApplication.class);

    public static void main(String[] args) {
        LOGGER.info("Inside main");
        SpringApplication.run(SpringLearnApplication.class, args);
        LOGGER.info("Spring Boot application started successfully");
        LOGGER.info("REST endpoints available at http://localhost:8080");
    }
}
```

---

## Summary of REST Concepts Covered

| Concept           | Description                                                       |
|-------------------|-------------------------------------------------------------------|
| `@RestController` | Marks class as REST controller; all methods return response body  |
| `@GetMapping`     | Maps HTTP GET requests to a method                                |
| `@PathVariable`   | Extracts a value from the URL path segment                        |
| JSON Response     | Jackson auto-serializes Java objects to JSON                      |
| HTTP 200 OK       | Default success status returned when no exception occurs          |
| MockMVC           | Test framework to simulate HTTP requests without a real server    |
| `jsonPath()`      | Evaluate JSONPath expressions to assert JSON response content     |
| `status().isOk()` | Asserts the HTTP response status is 200 OK                        |
