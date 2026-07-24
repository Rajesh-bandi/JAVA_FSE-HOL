# Exercise 1: Control Structures

## Scenario Overview
The bank needs PL/SQL blocks that use control structures (loops, conditions) to process customer and loan data.

## Schema Setup

Before running the exercises, ensure the following tables exist:

```sql
CREATE TABLE Customers (
    CustomerID   NUMBER PRIMARY KEY,
    Name         VARCHAR2(100),
    DOB          DATE,
    Balance      NUMBER,
    LastModified DATE,
    IsVIP        VARCHAR2(5) DEFAULT 'FALSE'
);

CREATE TABLE Accounts (
    AccountID    NUMBER PRIMARY KEY,
    CustomerID   NUMBER,
    AccountType  VARCHAR2(20),
    Balance      NUMBER,
    LastModified DATE,
    FOREIGN KEY (CustomerID) REFERENCES Customers(CustomerID)
);

CREATE TABLE Loans (
    LoanID       NUMBER PRIMARY KEY,
    CustomerID   NUMBER,
    LoanAmount   NUMBER,
    InterestRate NUMBER,
    StartDate    DATE,
    EndDate      DATE,
    FOREIGN KEY (CustomerID) REFERENCES Customers(CustomerID)
);

-- Sample Data
INSERT INTO Customers VALUES (1, 'John Doe',   TO_DATE('1955-05-15','YYYY-MM-DD'), 1000,  SYSDATE, 'FALSE');
INSERT INTO Customers VALUES (2, 'Jane Smith', TO_DATE('1990-07-20','YYYY-MM-DD'), 15000, SYSDATE, 'FALSE');
INSERT INTO Customers VALUES (3, 'Bob Brown',  TO_DATE('1950-03-10','YYYY-MM-DD'), 500,   SYSDATE, 'FALSE');
COMMIT;

INSERT INTO Loans VALUES (1, 1, 5000, 5.0,  SYSDATE, ADD_MONTHS(SYSDATE, 60));
INSERT INTO Loans VALUES (2, 3, 8000, 6.5,  SYSDATE, SYSDATE + 20);
INSERT INTO Loans VALUES (3, 2, 3000, 4.0,  SYSDATE, SYSDATE + 10);
COMMIT;
```

---

## Scenario 1: Apply Discount to Loan Interest for Customers Above 60

**Question:** Write a PL/SQL block that loops through all customers, checks their age, and if they are above 60, apply a 1% discount to their current loan interest rates.

```sql
DECLARE
    v_age    NUMBER;
    v_dob    DATE;
BEGIN
    -- Loop through all customers
    FOR cust_rec IN (SELECT CustomerID, Name, DOB FROM Customers) LOOP
        -- Calculate age
        v_dob := cust_rec.DOB;
        v_age := FLOOR(MONTHS_BETWEEN(SYSDATE, v_dob) / 12);

        -- If customer is above 60, apply 1% discount to their loans
        IF v_age > 60 THEN
            UPDATE Loans
            SET    InterestRate = InterestRate - 1
            WHERE  CustomerID   = cust_rec.CustomerID
            AND    InterestRate  > 1; -- Ensure rate doesn't go below 1%

            DBMS_OUTPUT.PUT_LINE(
                'Discount applied for: ' || cust_rec.Name ||
                ' (Age: ' || v_age || ')'
            );
        ELSE
            DBMS_OUTPUT.PUT_LINE(
                'No discount for: ' || cust_rec.Name ||
                ' (Age: ' || v_age || ')'
            );
        END IF;
    END LOOP;

    COMMIT;
    DBMS_OUTPUT.PUT_LINE('Interest rate update complete.');
EXCEPTION
    WHEN OTHERS THEN
        ROLLBACK;
        DBMS_OUTPUT.PUT_LINE('Error: ' || SQLERRM);
END;
/
```

**Expected Output:**
```
Discount applied for: John Doe (Age: 70)
No discount for: Jane Smith (Age: 35)
Discount applied for: Bob Brown (Age: 75)
Interest rate update complete.
```

---

## Scenario 2: Promote Customers to VIP Status

**Question:** Write a PL/SQL block that iterates through all customers and sets a flag `IsVIP` to `TRUE` for those with a balance over $10,000.

```sql
DECLARE
    v_count NUMBER := 0;
BEGIN
    -- Loop through all customers
    FOR cust_rec IN (SELECT CustomerID, Name, Balance FROM Customers) LOOP

        IF cust_rec.Balance > 10000 THEN
            -- Set VIP flag
            UPDATE Customers
            SET    IsVIP = 'TRUE'
            WHERE  CustomerID = cust_rec.CustomerID;

            v_count := v_count + 1;
            DBMS_OUTPUT.PUT_LINE(
                cust_rec.Name || ' promoted to VIP. Balance: $' || cust_rec.Balance
            );
        ELSE
            DBMS_OUTPUT.PUT_LINE(
                cust_rec.Name || ' is NOT VIP. Balance: $' || cust_rec.Balance
            );
        END IF;

    END LOOP;

    COMMIT;
    DBMS_OUTPUT.PUT_LINE('Total VIP customers updated: ' || v_count);
EXCEPTION
    WHEN OTHERS THEN
        ROLLBACK;
        DBMS_OUTPUT.PUT_LINE('Error: ' || SQLERRM);
END;
/
```

**Expected Output:**
```
John Doe is NOT VIP. Balance: $1000
Jane Smith promoted to VIP. Balance: $15000
Bob Brown is NOT VIP. Balance: $500
Total VIP customers updated: 1
```

---

## Scenario 3: Send Reminders for Loans Due Within 30 Days

**Question:** Write a PL/SQL block that fetches all loans due in the next 30 days and prints a reminder message for each customer.

```sql
DECLARE
    v_customer_name VARCHAR2(100);
    v_days_left     NUMBER;
BEGIN
    DBMS_OUTPUT.PUT_LINE('=== Loan Due Date Reminders ===');

    -- Loop through loans due in the next 30 days
    FOR loan_rec IN (
        SELECT l.LoanID, l.CustomerID, l.EndDate, l.LoanAmount,
               c.Name AS CustomerName
        FROM   Loans l
        JOIN   Customers c ON l.CustomerID = c.CustomerID
        WHERE  l.EndDate BETWEEN SYSDATE AND SYSDATE + 30
        ORDER BY l.EndDate
    ) LOOP
        v_days_left := FLOOR(loan_rec.EndDate - SYSDATE);

        DBMS_OUTPUT.PUT_LINE(
            'REMINDER >> Customer: ' || loan_rec.CustomerName ||
            ' | Loan ID: ' || loan_rec.LoanID ||
            ' | Amount: $' || loan_rec.LoanAmount ||
            ' | Due in: ' || v_days_left || ' day(s)'
        );
    END LOOP;

    DBMS_OUTPUT.PUT_LINE('Reminder process completed.');
EXCEPTION
    WHEN NO_DATA_FOUND THEN
        DBMS_OUTPUT.PUT_LINE('No loans due within the next 30 days.');
    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('Error: ' || SQLERRM);
END;
/
```

**Expected Output (based on sample data):**
```
=== Loan Due Date Reminders ===
REMINDER >> Customer: Bob Brown  | Loan ID: 2 | Amount: $8000 | Due in: 20 day(s)
REMINDER >> Customer: Jane Smith | Loan ID: 3 | Amount: $3000 | Due in: 10 day(s)
Reminder process completed.
```

---

## Key Concepts Used

| Concept | Usage |
|---|---|
| `FOR ... IN ... LOOP` | Iterating through all rows in a table |
| `IF / ELSIF / ELSE` | Conditional logic for age and balance checks |
| `MONTHS_BETWEEN` | Calculating customer age |
| `SYSDATE` | Getting the current date |
| `DBMS_OUTPUT.PUT_LINE` | Printing output messages |
| `COMMIT` / `ROLLBACK` | Transaction control |
| `EXCEPTION` block | Error handling |
