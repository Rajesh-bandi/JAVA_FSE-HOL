# Exercise 2: Implementing the Factory Method Pattern

## Scenario
You are developing a document management system that needs to create different types of documents (e.g., Word, PDF, Excel). Use the Factory Method Pattern to achieve this.

## Steps

### 1. Create a New Java Project
Create a new Java project named `FactoryMethodPatternExample`.

### 2. Define Document Interface

**Document.java**
```java
package com.factory;

public interface Document {
    void open();
    void close();
    void save();
}
```

### 3. Create Concrete Document Classes

**WordDocument.java**
```java
package com.factory;

public class WordDocument implements Document {

    @Override
    public void open() {
        System.out.println("Opening Word Document...");
    }

    @Override
    public void close() {
        System.out.println("Closing Word Document...");
    }

    @Override
    public void save() {
        System.out.println("Saving Word Document as .docx");
    }
}
```

**PdfDocument.java**
```java
package com.factory;

public class PdfDocument implements Document {

    @Override
    public void open() {
        System.out.println("Opening PDF Document...");
    }

    @Override
    public void close() {
        System.out.println("Closing PDF Document...");
    }

    @Override
    public void save() {
        System.out.println("Saving PDF Document as .pdf");
    }
}
```

**ExcelDocument.java**
```java
package com.factory;

public class ExcelDocument implements Document {

    @Override
    public void open() {
        System.out.println("Opening Excel Document...");
    }

    @Override
    public void close() {
        System.out.println("Closing Excel Document...");
    }

    @Override
    public void save() {
        System.out.println("Saving Excel Document as .xlsx");
    }
}
```

### 4. Implement the Factory Method

**DocumentFactory.java** (Abstract Factory)
```java
package com.factory;

public abstract class DocumentFactory {

    // Factory Method - to be overridden by concrete factories
    public abstract Document createDocument();

    // Template method - uses the factory method
    public void processDocument() {
        Document doc = createDocument();
        doc.open();
        doc.save();
        doc.close();
    }
}
```

**WordDocumentFactory.java**
```java
package com.factory;

public class WordDocumentFactory extends DocumentFactory {

    @Override
    public Document createDocument() {
        return new WordDocument();
    }
}
```

**PdfDocumentFactory.java**
```java
package com.factory;

public class PdfDocumentFactory extends DocumentFactory {

    @Override
    public Document createDocument() {
        return new PdfDocument();
    }
}
```

**ExcelDocumentFactory.java**
```java
package com.factory;

public class ExcelDocumentFactory extends DocumentFactory {

    @Override
    public Document createDocument() {
        return new ExcelDocument();
    }
}
```

### 5. Test the Factory Method Implementation

**FactoryMethodTest.java**
```java
package com.factory;

public class FactoryMethodTest {

    public static void main(String[] args) {
        // Create and process a Word document
        System.out.println("=== Word Document ===");
        DocumentFactory wordFactory = new WordDocumentFactory();
        wordFactory.processDocument();

        System.out.println();

        // Create and process a PDF document
        System.out.println("=== PDF Document ===");
        DocumentFactory pdfFactory = new PdfDocumentFactory();
        pdfFactory.processDocument();

        System.out.println();

        // Create and process an Excel document
        System.out.println("=== Excel Document ===");
        DocumentFactory excelFactory = new ExcelDocumentFactory();
        excelFactory.processDocument();
    }
}
```

## Expected Output
```
=== Word Document ===
Opening Word Document...
Saving Word Document as .docx
Closing Word Document...

=== PDF Document ===
Opening PDF Document...
Saving PDF Document as .pdf
Closing PDF Document...

=== Excel Document ===
Opening Excel Document...
Saving Excel Document as .xlsx
Closing Excel Document...
```

## Explanation

| Component | Role |
|---|---|
| `Document` | **Product Interface** – defines the interface for all document types |
| `WordDocument`, `PdfDocument`, `ExcelDocument` | **Concrete Products** – specific implementations |
| `DocumentFactory` | **Abstract Creator** – declares the factory method |
| `WordDocumentFactory`, `PdfDocumentFactory`, `ExcelDocumentFactory` | **Concrete Creators** – override the factory method to return a specific product |

## Key Takeaways
- The Factory Method Pattern **delegates object creation to subclasses**, promoting loose coupling.
- Adding a new document type (e.g., `TextDocument`) requires only adding a new concrete class and factory — no changes to existing code (**Open/Closed Principle**).
- It is widely used in frameworks like Spring (`BeanFactory`), Java (`Calendar.getInstance()`).
