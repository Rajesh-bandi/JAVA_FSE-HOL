# Creating Microservices for Account and Loan

## Scenario
Build two independent Spring Boot microservices — **Account Service** and **Loan Service** — that communicate via REST. This demonstrates the microservices architecture pattern where each service is independently deployable and focused on a single business capability.

---

## Microservices vs Monolithic Architecture

| Aspect | Monolithic | Microservices |
|---|---|---|
| **Deployment** | Single WAR/JAR | Independent JARs per service |
| **Scalability** | Scale entire app | Scale individual services |
| **Technology** | Single stack | Each service can use different stack |
| **Failure** | One bug can crash all | Failure isolated to one service |
| **Database** | Shared database | Each service has its own DB |

---

## Project Structure

```
microservices-demo/
├── account-service/          ← Manages bank accounts
│   ├── pom.xml
│   └── src/main/java/com/bank/account/
│       ├── AccountServiceApplication.java
│       ├── model/Account.java
│       ├── repository/AccountRepository.java
│       ├── service/AccountService.java
│       └── controller/AccountController.java
│
└── loan-service/             ← Manages loans
    ├── pom.xml
    └── src/main/java/com/bank/loan/
        ├── LoanServiceApplication.java
        ├── model/Loan.java
        ├── repository/LoanRepository.java
        ├── service/LoanService.java
        └── controller/LoanController.java
```

---

## Account Service (Port: 8081)

### pom.xml
```xml
<project>
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.bank</groupId>
    <artifactId>account-service</artifactId>
    <version>1.0.0</version>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.1.0</version>
    </parent>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>
        <dependency>
            <groupId>com.h2database</groupId>
            <artifactId>h2</artifactId>
            <scope>runtime</scope>
        </dependency>
    </dependencies>
</project>
```

### application.properties (account-service)
```properties
server.port=8081
spring.application.name=account-service
spring.datasource.url=jdbc:h2:mem:accountdb
spring.datasource.driverClassName=org.h2.Driver
spring.h2.console.enabled=true
spring.jpa.hibernate.ddl-auto=create-drop
```

### Account.java
```java
package com.bank.account.model;

import jakarta.persistence.*;

@Entity
@Table(name = "accounts")
public class Account {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long accountId;

    private String accountNumber;
    private String accountType;   // SAVINGS, CHECKING
    private Double balance;
    private String customerId;

    // Constructors
    public Account() {}

    public Account(String accountNumber, String accountType, Double balance, String customerId) {
        this.accountNumber = accountNumber;
        this.accountType   = accountType;
        this.balance       = balance;
        this.customerId    = customerId;
    }

    // Getters and Setters
    public Long   getAccountId()     { return accountId;     }
    public String getAccountNumber() { return accountNumber; }
    public String getAccountType()   { return accountType;   }
    public Double getBalance()       { return balance;       }
    public String getCustomerId()    { return customerId;    }

    public void setAccountId(Long id)            { this.accountId = id;           }
    public void setAccountNumber(String num)     { this.accountNumber = num;      }
    public void setAccountType(String type)      { this.accountType = type;       }
    public void setBalance(Double balance)       { this.balance = balance;        }
    public void setCustomerId(String customerId) { this.customerId = customerId;  }

    @Override
    public String toString() {
        return "Account{id=" + accountId + ", number='" + accountNumber +
               "', type='" + accountType + "', balance=" + balance + "}";
    }
}
```

### AccountRepository.java
```java
package com.bank.account.repository;

import com.bank.account.model.Account;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

import java.util.List;

@Repository
public interface AccountRepository extends JpaRepository<Account, Long> {
    List<Account> findByCustomerId(String customerId);
    Account findByAccountNumber(String accountNumber);
}
```

### AccountService.java
```java
package com.bank.account.service;

import com.bank.account.model.Account;
import com.bank.account.repository.AccountRepository;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;

@Service
public class AccountService {

    private static final Logger LOGGER = LoggerFactory.getLogger(AccountService.class);

    @Autowired
    private AccountRepository accountRepository;

    @Transactional(readOnly = true)
    public List<Account> getAllAccounts() {
        LOGGER.info("Fetching all accounts");
        return accountRepository.findAll();
    }

    @Transactional(readOnly = true)
    public Account getAccountById(Long id) {
        LOGGER.info("Fetching account by id: {}", id);
        return accountRepository.findById(id)
            .orElseThrow(() -> new RuntimeException("Account not found: " + id));
    }

    @Transactional(readOnly = true)
    public List<Account> getAccountsByCustomerId(String customerId) {
        LOGGER.info("Fetching accounts for customer: {}", customerId);
        return accountRepository.findByCustomerId(customerId);
    }

    @Transactional
    public Account createAccount(Account account) {
        LOGGER.info("Creating new account: {}", account.getAccountNumber());
        return accountRepository.save(account);
    }
}
```

### AccountController.java
```java
package com.bank.account.controller;

import com.bank.account.model.Account;
import com.bank.account.service.AccountService;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/accounts")
public class AccountController {

    private static final Logger LOGGER = LoggerFactory.getLogger(AccountController.class);

    @Autowired
    private AccountService accountService;

    @GetMapping
    public ResponseEntity<List<Account>> getAllAccounts() {
        LOGGER.info("GET /accounts");
        return ResponseEntity.ok(accountService.getAllAccounts());
    }

    @GetMapping("/{id}")
    public ResponseEntity<Account> getAccountById(@PathVariable Long id) {
        LOGGER.info("GET /accounts/{}", id);
        return ResponseEntity.ok(accountService.getAccountById(id));
    }

    @GetMapping("/customer/{customerId}")
    public ResponseEntity<List<Account>> getByCustomerId(@PathVariable String customerId) {
        return ResponseEntity.ok(accountService.getAccountsByCustomerId(customerId));
    }

    @PostMapping
    public ResponseEntity<Account> createAccount(@RequestBody Account account) {
        return ResponseEntity.ok(accountService.createAccount(account));
    }
}
```

### AccountServiceApplication.java
```java
package com.bank.account;

import com.bank.account.model.Account;
import com.bank.account.repository.AccountRepository;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.boot.CommandLineRunner;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;

@SpringBootApplication
public class AccountServiceApplication {

    private static final Logger LOGGER = LoggerFactory.getLogger(AccountServiceApplication.class);

    public static void main(String[] args) {
        SpringApplication.run(AccountServiceApplication.class, args);
        LOGGER.info("Account Service started on port 8081");
    }

    // Seed sample data on startup
    @Bean
    CommandLineRunner initData(AccountRepository repo) {
        return args -> {
            repo.save(new Account("ACC001", "SAVINGS",  5000.00, "CUST001"));
            repo.save(new Account("ACC002", "CHECKING", 1500.00, "CUST001"));
            repo.save(new Account("ACC003", "SAVINGS",  8000.00, "CUST002"));
            LOGGER.info("Sample account data initialized");
        };
    }
}
```

---

## Loan Service (Port: 8082)

### application.properties (loan-service)
```properties
server.port=8082
spring.application.name=loan-service
spring.datasource.url=jdbc:h2:mem:loandb
spring.datasource.driverClassName=org.h2.Driver
spring.h2.console.enabled=true
spring.jpa.hibernate.ddl-auto=create-drop
```

### Loan.java
```java
package com.bank.loan.model;

import jakarta.persistence.*;

@Entity
@Table(name = "loans")
public class Loan {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long loanId;

    private String loanType;      // HOME, PERSONAL, AUTO
    private Double loanAmount;
    private Double interestRate;
    private Integer termMonths;
    private String status;        // ACTIVE, CLOSED, PENDING
    private String customerId;

    // Constructors
    public Loan() {}

    public Loan(String loanType, Double loanAmount, Double interestRate,
                Integer termMonths, String status, String customerId) {
        this.loanType     = loanType;
        this.loanAmount   = loanAmount;
        this.interestRate = interestRate;
        this.termMonths   = termMonths;
        this.status       = status;
        this.customerId   = customerId;
    }

    // Getters and Setters
    public Long   getLoanId()       { return loanId;       }
    public String getLoanType()     { return loanType;     }
    public Double getLoanAmount()   { return loanAmount;   }
    public Double getInterestRate() { return interestRate; }
    public Integer getTermMonths()  { return termMonths;   }
    public String getStatus()       { return status;       }
    public String getCustomerId()   { return customerId;   }

    public void setLoanId(Long id)             { this.loanId = id;           }
    public void setLoanType(String type)       { this.loanType = type;       }
    public void setLoanAmount(Double amount)   { this.loanAmount = amount;   }
    public void setInterestRate(Double rate)   { this.interestRate = rate;   }
    public void setTermMonths(Integer months)  { this.termMonths = months;   }
    public void setStatus(String status)       { this.status = status;       }
    public void setCustomerId(String id)       { this.customerId = id;       }
}
```

### LoanController.java
```java
package com.bank.loan.controller;

import com.bank.loan.model.Loan;
import com.bank.loan.service.LoanService;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/loans")
public class LoanController {

    @Autowired
    private LoanService loanService;

    @GetMapping
    public ResponseEntity<List<Loan>> getAllLoans() {
        return ResponseEntity.ok(loanService.getAllLoans());
    }

    @GetMapping("/{id}")
    public ResponseEntity<Loan> getLoanById(@PathVariable Long id) {
        return ResponseEntity.ok(loanService.getLoanById(id));
    }

    @GetMapping("/customer/{customerId}")
    public ResponseEntity<List<Loan>> getLoansByCustomer(@PathVariable String customerId) {
        return ResponseEntity.ok(loanService.getLoansByCustomerId(customerId));
    }

    @PostMapping
    public ResponseEntity<Loan> createLoan(@RequestBody Loan loan) {
        return ResponseEntity.ok(loanService.createLoan(loan));
    }
}
```

---

## Testing the Microservices

Start both services independently:
```bash
# Terminal 1: Start Account Service
cd account-service
mvn spring-boot:run
# Runs on: http://localhost:8081

# Terminal 2: Start Loan Service
cd loan-service
mvn spring-boot:run
# Runs on: http://localhost:8082
```

Test with curl:
```bash
# Account Service
curl http://localhost:8081/accounts
curl http://localhost:8081/accounts/1
curl http://localhost:8081/accounts/customer/CUST001

# Loan Service
curl http://localhost:8082/loans
curl http://localhost:8082/loans/customer/CUST001

# Create a new account
curl -X POST http://localhost:8081/accounts \
     -H "Content-Type: application/json" \
     -d '{"accountNumber":"ACC004","accountType":"SAVINGS","balance":3000.0,"customerId":"CUST003"}'
```

---

## Key Concepts

| Concept | Description |
|---|---|
| **Independent Deployment** | Each service runs on its own port and can be deployed separately |
| **Own Database** | Each service has its own H2 in-memory database (DB per service pattern) |
| **REST Communication** | Services communicate via HTTP REST APIs |
| **@SpringBootApplication** | Enables auto-configuration, component scan, and Spring Boot features |
| **CommandLineRunner** | Seeds test data when the application starts |
| **@RequestMapping** | Maps HTTP requests to controller methods |

## Architecture Diagram
```
┌─────────────────────────────────┐
│          Client / API Gateway   │
└──────────────┬──────────────────┘
               │
       ┌───────┴────────┐
       ▼                ▼
┌──────────────┐  ┌──────────────┐
│ Account Svc  │  │   Loan Svc   │
│  Port: 8081  │  │  Port: 8082  │
│   H2 DB      │  │   H2 DB      │
└──────────────┘  └──────────────┘
```
