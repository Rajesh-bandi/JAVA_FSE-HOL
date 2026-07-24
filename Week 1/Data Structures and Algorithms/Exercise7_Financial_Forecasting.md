# Exercise 7: Financial Forecasting

## Scenario
You are developing a financial forecasting tool that predicts future values based on past data.

## Steps

### 1. Understand Recursive Algorithms

**Recursion** is a technique where a function calls itself to solve a smaller version of the same problem. It consists of:
- **Base Case:** Condition that stops the recursion (prevents infinite loop).
- **Recursive Case:** The function calls itself with a simpler/smaller input.

**Example:** Fibonacci, Factorial, Tree traversal, and Financial forecasting with compounding growth.

---

### 2. Setup – Define the Problem

We predict **future value (FV)** using past data with compound growth rate.

**Formula:**
```
FV = PV × (1 + r)^n
```
Where:
- `PV` = Present/Initial value
- `r`  = Growth rate (e.g., 0.05 for 5%)
- `n`  = Number of periods (years)

---

### 3. Implementation

#### Recursive Approach

**FinancialForecasting.java**
```java
package com.financial;

public class FinancialForecasting {

    /**
     * Recursively calculates the future value of an investment.
     *
     * @param presentValue  The initial/current value
     * @param growthRate    Annual growth rate (e.g., 0.05 for 5%)
     * @param periods       Number of years to forecast
     * @return              Future value after 'periods' years
     *
     * Time Complexity:  O(n) — one call per period
     * Space Complexity: O(n) — call stack depth equals number of periods
     */
    public static double calculateFutureValue(double presentValue, double growthRate, int periods) {
        // Base Case: No more periods to calculate
        if (periods == 0) {
            return presentValue;
        }

        // Recursive Case: Apply growth for the current period and recurse
        double valueAfterOnePeriod = presentValue * (1 + growthRate);
        return calculateFutureValue(valueAfterOnePeriod, growthRate, periods - 1);
    }

    /**
     * Optimized iterative version (avoids stack overflow for large n).
     * Time Complexity:  O(n)
     * Space Complexity: O(1)
     */
    public static double calculateFutureValueIterative(double presentValue, double growthRate, int periods) {
        double futureValue = presentValue;
        for (int i = 0; i < periods; i++) {
            futureValue *= (1 + growthRate);
        }
        return futureValue;
    }

    /**
     * Using Math.pow for direct calculation.
     * Time Complexity:  O(1) — constant time using built-in power function
     */
    public static double calculateFutureValueDirect(double presentValue, double growthRate, int periods) {
        return presentValue * Math.pow(1 + growthRate, periods);
    }
}
```

---

### 4. Test the Financial Forecasting Implementation

**ForecastingTest.java**
```java
package com.financial;

public class ForecastingTest {

    public static void main(String[] args) {
        double initialInvestment = 10000.0;  // $10,000
        double annualGrowthRate  = 0.08;     // 8% per year
        int    years             = 5;

        System.out.println("=== Financial Forecasting Tool ===");
        System.out.printf("Initial Investment : $%.2f%n", initialInvestment);
        System.out.printf("Annual Growth Rate : %.0f%%%n", annualGrowthRate * 100);
        System.out.printf("Forecast Period    : %d years%n%n", years);

        // Recursive approach
        double futureValueRecursive = FinancialForecasting.calculateFutureValue(
            initialInvestment, annualGrowthRate, years
        );
        System.out.printf("Future Value (Recursive)  : $%.2f%n", futureValueRecursive);

        // Iterative approach
        double futureValueIterative = FinancialForecasting.calculateFutureValueIterative(
            initialInvestment, annualGrowthRate, years
        );
        System.out.printf("Future Value (Iterative)  : $%.2f%n", futureValueIterative);

        // Direct formula
        double futureValueDirect = FinancialForecasting.calculateFutureValueDirect(
            initialInvestment, annualGrowthRate, years
        );
        System.out.printf("Future Value (Direct)     : $%.2f%n", futureValueDirect);

        // Forecast year-by-year breakdown
        System.out.println("\n=== Year-by-Year Forecast ===");
        double value = initialInvestment;
        for (int year = 1; year <= years; year++) {
            value = FinancialForecasting.calculateFutureValue(initialInvestment, annualGrowthRate, year);
            System.out.printf("Year %d: $%.2f%n", year, value);
        }
    }
}
```

## Expected Output
```
=== Financial Forecasting Tool ===
Initial Investment : $10000.00
Annual Growth Rate : 8%
Forecast Period    : 5 years

Future Value (Recursive)  : $14693.28
Future Value (Iterative)  : $14693.28
Future Value (Direct)     : $14693.28

=== Year-by-Year Forecast ===
Year 1: $10800.00
Year 2: $11664.00
Year 3: $12597.12
Year 4: $13604.89
Year 5: $14693.28
```

---

## Analysis

### Time Complexity of Recursive Approach

| Aspect | Recursive | Iterative | Direct |
|---|---|---|---|
| **Time Complexity** | O(n) | O(n) | O(1) |
| **Space Complexity** | O(n) — call stack | O(1) | O(1) |
| **Risk** | Stack Overflow for large n | None | None |

### Optimization Strategies

1. **Memoization / Dynamic Programming:** Cache intermediate results to avoid recomputation when called multiple times with overlapping subproblems.

```java
import java.util.HashMap;
import java.util.Map;

public class MemoizedForecasting {
    private static Map<Integer, Double> cache = new HashMap<>();

    public static double calculateFutureValue(double presentValue, double growthRate, int periods) {
        if (periods == 0) return presentValue;

        if (cache.containsKey(periods)) {
            return cache.get(periods);
        }

        double result = calculateFutureValue(presentValue, growthRate, periods - 1) * (1 + growthRate);
        cache.put(periods, result);
        return result;
    }
}
```

2. **Switch to Iterative:** For large `n` (e.g., > 10,000 periods), use the iterative version to avoid `StackOverflowError`.

3. **Use Math.pow:** For a single calculation, `Math.pow` is O(log n) internally (exponentiation by squaring) — most efficient for one-shot computation.

## Key Takeaways
- Recursion elegantly models compounding growth problems but has O(n) call stack depth.
- Always define a clear **base case** to terminate recursion.
- For production financial systems, use the **iterative** or **direct formula** approach to avoid stack overflow and improve performance.
