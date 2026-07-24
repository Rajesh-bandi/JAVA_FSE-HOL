# Exercise 3: Stored Procedures

## Scenario Overview
The bank needs stored procedures for processing monthly interest, updating employee bonuses, and transferring funds between accounts.

## Schema Reference

```sql
-- Tables required (from Exercise 1 schema):
-- Customers (CustomerID, Name, DOB, Balance, LastModified, IsVIP)
-- Accounts  (AccountID, CustomerID, AccountType, Balance, LastModified)
-- Employees (EmployeeID, Name, Position, Salary, Department, HireDate)

-- Additional table for Employees (if not already created):
CREATE TABLE Employees (
    EmployeeID  NUMBER PRIMARY KEY,
    Name        VARCHAR2(100),
    Position    VARCHAR2(50),
    Salary      NUMBER,
    Department  VARCHAR2(50),
    HireDate    DATE
);

INSERT INTO Employees VALUES (1, 'Alice Johnson', 'Manager',   70000, 'HR', TO_DATE('2015-06-15','YYYY-MM-DD'));
INSERT INTO Employees VALUES (2, 'Bob Brown',     'Developer', 60000, 'IT', TO_DATE('2017-03-20','YYYY-MM-DD'));
INSERT INTO Accounts  VALUES (1, 1, 'Savings',  1000, SYSDATE);
INSERT INTO Accounts  VALUES (2, 2, 'Checking', 1500, SYSDATE);
COMMIT;
```

---

## Scenario 1: Process Monthly Interest for All Savings Accounts

**Question:** Write a stored procedure `ProcessMonthlyInterest` that calculates and updates the balance of all savings accounts by applying an interest rate of 1% to the current balance.

```sql
CREATE OR REPLACE PROCEDURE ProcessMonthlyInterest AS
    v_count      NUMBER := 0;
    v_total_int  NUMBER := 0;
BEGIN
    DBMS_OUTPUT.PUT_LINE('Processing monthly interest for all Savings accounts...');

    -- Update balance for all savings accounts
    FOR acc_rec IN (
        SELECT AccountID, Balance
        FROM   Accounts
        WHERE  AccountType = 'Savings'
    ) LOOP
        DECLARE
            v_interest NUMBER;
        BEGIN
            v_interest := acc_rec.Balance * 0.01;  -- 1% interest rate

            UPDATE Accounts
            SET    Balance       = Balance + v_interest,
                   LastModified  = SYSDATE
            WHERE  AccountID     = acc_rec.AccountID;

            v_count     := v_count + 1;
            v_total_int := v_total_int + v_interest;

            DBMS_OUTPUT.PUT_LINE(
                'Account ID: ' || acc_rec.AccountID ||
                ' | Interest Added: $' || ROUND(v_interest, 2) ||
                ' | New Balance: $' || ROUND(acc_rec.Balance + v_interest, 2)
            );
        END;
    END LOOP;

    COMMIT;
    DBMS_OUTPUT.PUT_LINE('---');
    DBMS_OUTPUT.PUT_LINE('Accounts Updated  : ' || v_count);
    DBMS_OUTPUT.PUT_LINE('Total Interest    : $' || ROUND(v_total_int, 2));
    DBMS_OUTPUT.PUT_LINE('Monthly interest processing completed successfully.');

EXCEPTION
    WHEN OTHERS THEN
        ROLLBACK;
        DBMS_OUTPUT.PUT_LINE('Error in ProcessMonthlyInterest: ' || SQLERRM);
        RAISE;
END ProcessMonthlyInterest;
/

-- Execute the procedure
BEGIN
    ProcessMonthlyInterest;
END;
/
```

**Expected Output:**
```
Processing monthly interest for all Savings accounts...
Account ID: 1 | Interest Added: $10.00 | New Balance: $1010.00
---
Accounts Updated  : 1
Total Interest    : $10.00
Monthly interest processing completed successfully.
```

---

## Scenario 2: Update Employee Bonus Based on Department

**Question:** Write a stored procedure `UpdateEmployeeBonus` that updates the salary of employees in a given department by adding a bonus percentage passed as a parameter.

```sql
CREATE OR REPLACE PROCEDURE UpdateEmployeeBonus(
    p_department    IN VARCHAR2,
    p_bonus_percent IN NUMBER
) AS
    v_count         NUMBER := 0;
    v_bonus_amount  NUMBER;
BEGIN
    -- Validate input
    IF p_bonus_percent <= 0 THEN
        RAISE_APPLICATION_ERROR(-20001, 'Bonus percentage must be greater than 0.');
    END IF;

    DBMS_OUTPUT.PUT_LINE(
        'Applying ' || p_bonus_percent || '% bonus to department: ' || p_department
    );

    FOR emp_rec IN (
        SELECT EmployeeID, Name, Salary
        FROM   Employees
        WHERE  Department = p_department
    ) LOOP
        v_bonus_amount := emp_rec.Salary * (p_bonus_percent / 100);

        UPDATE Employees
        SET    Salary = Salary + v_bonus_amount
        WHERE  EmployeeID = emp_rec.EmployeeID;

        v_count := v_count + 1;
        DBMS_OUTPUT.PUT_LINE(
            emp_rec.Name ||
            ' | Old Salary: $' || emp_rec.Salary ||
            ' | Bonus: $' || ROUND(v_bonus_amount, 2) ||
            ' | New Salary: $' || ROUND(emp_rec.Salary + v_bonus_amount, 2)
        );
    END LOOP;

    IF v_count = 0 THEN
        DBMS_OUTPUT.PUT_LINE('No employees found in department: ' || p_department);
    ELSE
        COMMIT;
        DBMS_OUTPUT.PUT_LINE('Bonus updated for ' || v_count || ' employee(s).');
    END IF;

EXCEPTION
    WHEN OTHERS THEN
        ROLLBACK;
        DBMS_OUTPUT.PUT_LINE('Error in UpdateEmployeeBonus: ' || SQLERRM);
        RAISE;
END UpdateEmployeeBonus;
/

-- Execute: Apply 10% bonus to IT department
BEGIN
    UpdateEmployeeBonus('IT', 10);
END;
/
```

**Expected Output:**
```
Applying 10% bonus to department: IT
Bob Brown | Old Salary: $60000 | Bonus: $6000.00 | New Salary: $66000.00
Bonus updated for 1 employee(s).
```

---

## Scenario 3: Transfer Funds Between Accounts

**Question:** Write a stored procedure `TransferFunds` that transfers a specified amount from one account to another, checking that the source account has sufficient balance before making the transfer.

```sql
CREATE OR REPLACE PROCEDURE TransferFunds(
    p_from_account_id IN NUMBER,
    p_to_account_id   IN NUMBER,
    p_amount          IN NUMBER
) AS
    v_from_balance  NUMBER;
    v_to_balance    NUMBER;
BEGIN
    -- Validate amount
    IF p_amount <= 0 THEN
        RAISE_APPLICATION_ERROR(-20002, 'Transfer amount must be greater than 0.');
    END IF;

    -- Get balances with locking to prevent concurrent modifications
    SELECT Balance INTO v_from_balance
    FROM   Accounts
    WHERE  AccountID = p_from_account_id
    FOR UPDATE;

    SELECT Balance INTO v_to_balance
    FROM   Accounts
    WHERE  AccountID = p_to_account_id
    FOR UPDATE;

    -- Check sufficient balance
    IF v_from_balance < p_amount THEN
        RAISE_APPLICATION_ERROR(
            -20003,
            'Insufficient funds. Available: $' || v_from_balance ||
            ', Required: $' || p_amount
        );
    END IF;

    -- Perform the transfer
    UPDATE Accounts
    SET    Balance      = Balance - p_amount,
           LastModified = SYSDATE
    WHERE  AccountID    = p_from_account_id;

    UPDATE Accounts
    SET    Balance      = Balance + p_amount,
           LastModified = SYSDATE
    WHERE  AccountID    = p_to_account_id;

    COMMIT;

    DBMS_OUTPUT.PUT_LINE('Transfer Successful!');
    DBMS_OUTPUT.PUT_LINE(
        'From Account ' || p_from_account_id ||
        ': $' || v_from_balance || ' -> $' || (v_from_balance - p_amount)
    );
    DBMS_OUTPUT.PUT_LINE(
        'To Account   ' || p_to_account_id   ||
        ': $' || v_to_balance   || ' -> $' || (v_to_balance   + p_amount)
    );

EXCEPTION
    WHEN NO_DATA_FOUND THEN
        ROLLBACK;
        DBMS_OUTPUT.PUT_LINE('Error: One or both account IDs not found.');
    WHEN OTHERS THEN
        ROLLBACK;
        DBMS_OUTPUT.PUT_LINE('Transfer Failed: ' || SQLERRM);
        RAISE;
END TransferFunds;
/

-- Execute: Transfer $200 from Account 2 to Account 1
BEGIN
    TransferFunds(2, 1, 200);
END;
/

-- Test insufficient funds scenario
BEGIN
    TransferFunds(1, 2, 99999);
END;
/
```

**Expected Output (Successful Transfer):**
```
Transfer Successful!
From Account 2: $1500 -> $1300
To Account   1: $1000 -> $1200
```

**Expected Output (Insufficient Funds):**
```
Transfer Failed: ORA-20003: Insufficient funds. Available: $1000, Required: $99999
```

---

## Key Concepts Used

| Concept | Usage |
|---|---|
| `CREATE OR REPLACE PROCEDURE` | Defines a reusable stored procedure |
| `IN` Parameters | Accepts input values from caller |
| `FOR UPDATE` | Row-level locking for concurrent safety |
| `RAISE_APPLICATION_ERROR` | Custom error codes and messages |
| `COMMIT` / `ROLLBACK` | Transaction control within the procedure |
| `EXCEPTION` block | Graceful error handling |
| `%TYPE` / `NO_DATA_FOUND` | Oracle exception handling constants |
