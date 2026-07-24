# Exercise 2: E-commerce Platform Search Function

## Scenario
You are working on the search functionality of an e-commerce platform. The search needs to be optimized for fast performance.

## Steps

### 1. Understand Asymptotic Notation

**Big O Notation** describes the upper bound of an algorithm's time complexity in terms of input size `n`.

| Notation | Name | Example |
|---|---|---|
| O(1) | Constant | Array index access |
| O(log n) | Logarithmic | Binary Search |
| O(n) | Linear | Linear Search |
| O(n log n) | Linearithmic | Merge Sort |
| O(n²) | Quadratic | Bubble Sort |

**Search Operation Cases:**
- **Best Case:** Element found at the first position → O(1)
- **Average Case:** Element found somewhere in the middle → O(n/2) ≈ O(n) for linear; O(log n) for binary
- **Worst Case:** Element not found or at last position → O(n) for linear; O(log n) for binary

---

### 2. Setup – Define the Product Class

**Product.java**
```java
package com.ecommerce.search;

public class Product {
    private int productId;
    private String productName;
    private String category;

    public Product(int productId, String productName, String category) {
        this.productId = productId;
        this.productName = productName;
        this.category = category;
    }

    public int getProductId()       { return productId; }
    public String getProductName()  { return productName; }
    public String getCategory()     { return category; }

    @Override
    public String toString() {
        return "Product{id=" + productId + ", name='" + productName + "', category='" + category + "'}";
    }
}
```

---

### 3. Implementation

#### Linear Search Algorithm

```java
package com.ecommerce.search;

public class LinearSearch {

    /**
     * Searches for a product by name using Linear Search.
     * Time Complexity: O(n)
     * Space Complexity: O(1)
     */
    public static Product searchByName(Product[] products, String targetName) {
        for (Product product : products) {
            if (product.getProductName().equalsIgnoreCase(targetName)) {
                return product;
            }
        }
        return null; // Not found
    }
}
```

#### Binary Search Algorithm

> **Pre-condition:** The array must be **sorted** by productId (or the search key).

```java
package com.ecommerce.search;

public class BinarySearch {

    /**
     * Searches for a product by productId using Binary Search.
     * Time Complexity: O(log n)
     * Space Complexity: O(1)
     * Pre-condition: products array must be sorted by productId.
     */
    public static Product searchById(Product[] products, int targetId) {
        int low = 0;
        int high = products.length - 1;

        while (low <= high) {
            int mid = low + (high - low) / 2;

            if (products[mid].getProductId() == targetId) {
                return products[mid];
            } else if (products[mid].getProductId() < targetId) {
                low = mid + 1;
            } else {
                high = mid - 1;
            }
        }
        return null; // Not found
    }
}
```

---

### 4. Test the Search Implementation

**SearchTest.java**
```java
package com.ecommerce.search;

public class SearchTest {

    public static void main(String[] args) {
        // Array of products (sorted by productId for binary search)
        Product[] products = {
            new Product(1, "Laptop",      "Electronics"),
            new Product(2, "Headphones",  "Electronics"),
            new Product(3, "Book",        "Education"),
            new Product(4, "Keyboard",    "Electronics"),
            new Product(5, "Notebook",    "Stationery"),
            new Product(6, "Pen",         "Stationery"),
            new Product(7, "Monitor",     "Electronics"),
        };

        // --- Linear Search ---
        System.out.println("=== Linear Search ===");
        Product found1 = LinearSearch.searchByName(products, "Keyboard");
        System.out.println("Search for 'Keyboard': " + (found1 != null ? found1 : "Not Found"));

        Product found2 = LinearSearch.searchByName(products, "Tablet");
        System.out.println("Search for 'Tablet':   " + (found2 != null ? found2 : "Not Found"));

        // --- Binary Search ---
        System.out.println("\n=== Binary Search ===");
        Product found3 = BinarySearch.searchById(products, 5);
        System.out.println("Search for ID 5:  " + (found3 != null ? found3 : "Not Found"));

        Product found4 = BinarySearch.searchById(products, 10);
        System.out.println("Search for ID 10: " + (found4 != null ? found4 : "Not Found"));
    }
}
```

## Expected Output
```
=== Linear Search ===
Search for 'Keyboard': Product{id=4, name='Keyboard', category='Electronics'}
Search for 'Tablet':   Not Found

=== Binary Search ===
Search for ID 5:  Product{id=5, name='Notebook', category='Stationery'}
Search for ID 10: Not Found
```

---

## Analysis: Time Complexity Comparison

| Algorithm | Best Case | Average Case | Worst Case | Pre-Condition |
|---|---|---|---|---|
| **Linear Search** | O(1) | O(n) | O(n) | None – works on unsorted data |
| **Binary Search** | O(1) | O(log n) | O(log n) | Data must be **sorted** |

## Which Algorithm is More Suitable?

| Scenario | Recommended Algorithm |
|---|---|
| Small dataset (< 100 items) | Linear Search – simpler, no sorting needed |
| Large dataset, sorted by ID | Binary Search – dramatically faster |
| Frequently changing data | Linear Search – avoids re-sorting cost |
| Read-heavy, rarely updated catalog | Binary Search – better average performance |

**Conclusion:** For an e-commerce platform with thousands of products in a **sorted catalog**, **Binary Search** is preferred due to its O(log n) complexity vs O(n) for Linear Search. For dynamic searches by name on unsorted data, linear search or hash-based lookups (HashMap) are better alternatives.
