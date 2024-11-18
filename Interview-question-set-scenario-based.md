
# Java OOP Scenario-Based Questions and Answers

This document provides practical, scenario-based questions and answers to test understanding of Object-Oriented Programming (OOP) concepts in Java.

---

## Scenario 1: Encapsulation in Action

**Question**  
You are designing a banking system. Create a class `BankAccount` that ensures the account balance can only be modified through deposit and withdrawal operations. Ensure that negative balances are not allowed.

**Solution**  
```java
public class BankAccount {
    private String accountNumber;
    private double balance;

    public BankAccount(String accountNumber, double initialBalance) {
        this.accountNumber = accountNumber;
        if (initialBalance < 0) {
            throw new IllegalArgumentException("Initial balance cannot be negative.");
        }
        this.balance = initialBalance;
    }

    public String getAccountNumber() {
        return accountNumber;
    }

    public double getBalance() {
        return balance;
    }

    public void deposit(double amount) {
        if (amount <= 0) {
            throw new IllegalArgumentException("Deposit amount must be positive.");
        }
        balance += amount;
    }

    public void withdraw(double amount) {
        if (amount > balance) {
            throw new IllegalArgumentException("Insufficient funds.");
        }
        balance -= amount;
    }
}

class Main {
    public static void main(String[] args) {
        BankAccount account = new BankAccount("123456", 1000);
        account.deposit(500);
        account.withdraw(300);
        System.out.println("Balance: " + account.getBalance()); // Output: Balance: 1200
    }
}
```

**Key OOP Concept**: **Encapsulation**  
Encapsulation ensures that the `balance` field is private and can only be modified through controlled methods (`deposit` and `withdraw`).

---

## Scenario 2: Inheritance with Override

**Question**  
You are building a system for vehicles. Create a `Vehicle` class with a method `move()` and a subclass `Car` that overrides the `move()` method with specific behavior.

**Solution**  
```java
class Vehicle {
    public void move() {
        System.out.println("The vehicle is moving.");
    }
}

class Car extends Vehicle {
    @Override
    public void move() {
        System.out.println("The car is driving on the road.");
    }
}

class Main {
    public static void main(String[] args) {
        Vehicle vehicle = new Vehicle();
        vehicle.move(); // Output: The vehicle is moving.

        Vehicle car = new Car();
        car.move(); // Output: The car is driving on the road.
    }
}
```

**Key OOP Concept**: **Inheritance and Method Overriding**  
The `Car` class inherits the `Vehicle` class and overrides the `move()` method to provide specific behavior.

---

## Scenario 3: Polymorphism

**Question**  
Implement a method `calculateArea()` in a base class `Shape` and extend it in `Circle` and `Rectangle` classes to calculate their respective areas.

**Solution**  
```java
abstract class Shape {
    public abstract double calculateArea();
}

class Circle extends Shape {
    private double radius;

    public Circle(double radius) {
        this.radius = radius;
    }

    @Override
    public double calculateArea() {
        return Math.PI * radius * radius;
    }
}

class Rectangle extends Shape {
    private double length, width;

    public Rectangle(double length, double width) {
        this.length = length;
        this.width = width;
    }

    @Override
    public double calculateArea() {
        return length * width;
    }
}

class Main {
    public static void main(String[] args) {
        Shape circle = new Circle(5);
        Shape rectangle = new Rectangle(4, 6);

        System.out.println("Circle Area: " + circle.calculateArea()); // Output: Circle Area: 78.53981633974483
        System.out.println("Rectangle Area: " + rectangle.calculateArea()); // Output: Rectangle Area: 24.0
    }
}
```

**Key OOP Concept**: **Polymorphism**  
The `Shape` class provides a common interface, and the `Circle` and `Rectangle` classes implement it differently.

---

## Scenario 4: Abstraction

**Question**  
Design an interface `PaymentProcessor` with a method `processPayment()` and create two implementations: `CreditCardPayment` and `PayPalPayment`.

**Solution**  
```java
interface PaymentProcessor {
    void processPayment(double amount);
}

class CreditCardPayment implements PaymentProcessor {
    @Override
    public void processPayment(double amount) {
        System.out.println("Processing credit card payment of $" + amount);
    }
}

class PayPalPayment implements PaymentProcessor {
    @Override
    public void processPayment(double amount) {
        System.out.println("Processing PayPal payment of $" + amount);
    }
}

class Main {
    public static void main(String[] args) {
        PaymentProcessor creditCard = new CreditCardPayment();
        PaymentProcessor payPal = new PayPalPayment();

        creditCard.processPayment(100);
        payPal.processPayment(200);
    }
}
```

**Key OOP Concept**: **Abstraction**  
The interface `PaymentProcessor` hides implementation details and allows different payment methods to implement their own behavior.

---

## Scenario 5: Dependency Injection

**Question**  
Create a `ShoppingCart` class that depends on a `DiscountStrategy` interface. Implement two strategies: `PercentageDiscount` and `FixedDiscount`.

**Solution**  
```java
interface DiscountStrategy {
    double applyDiscount(double amount);
}

class PercentageDiscount implements DiscountStrategy {
    private double percentage;

    public PercentageDiscount(double percentage) {
        this.percentage = percentage;
    }

    @Override
    public double applyDiscount(double amount) {
        return amount - (amount * (percentage / 100));
    }
}

class FixedDiscount implements DiscountStrategy {
    private double discount;

    public FixedDiscount(double discount) {
        this.discount = discount;
    }

    @Override
    public double applyDiscount(double amount) {
        return amount - discount;
    }
}

class ShoppingCart {
    private DiscountStrategy discountStrategy;

    public ShoppingCart(DiscountStrategy discountStrategy) {
        this.discountStrategy = discountStrategy;
    }

    public double checkout(double totalAmount) {
        return discountStrategy.applyDiscount(totalAmount);
    }
}

class Main {
    public static void main(String[] args) {
        ShoppingCart cart1 = new ShoppingCart(new PercentageDiscount(10));
        System.out.println("Total after discount: " + cart1.checkout(100)); // Output: 90.0

        ShoppingCart cart2 = new ShoppingCart(new FixedDiscount(15));
        System.out.println("Total after discount: " + cart2.checkout(100)); // Output: 85.0
    }
}
```

**Key OOP Concept**: **Dependency Injection**  
The `ShoppingCart` class depends on the `DiscountStrategy` interface, and different strategies can be injected at runtime.

---

## Scenario 6: Real-Time Use of Composition

**Question**  
Design a `Library` class that uses composition to manage books (`Book` class) and staff (`Staff` class).

**Solution**  
```java
import java.util.ArrayList;
import java.util.List;

class Book {
    private String title;
    private String author;

    public Book(String title, String author) {
        this.title = title;
        this.author = author;
    }

    @Override
    public String toString() {
        return "Book{" + "title='" + title + "', author='" + author + "'}";
    }
}

class Staff {
    private String name;

    public Staff(String name) {
        this.name = name;
    }

    @Override
    public String toString() {
        return "Staff{" + "name='" + name + "'}";
    }
}

class Library {
    private List<Book> books = new ArrayList<>();
    private List<Staff> staff = new ArrayList<>();

    public void addBook(Book book) {
        books.add(book);
    }

    public void addStaff(Staff staffMember) {
        staff.add(staffMember);
    }

    public void showInventory() {
        System.out.println("Books in Library: " + books);
        System.out.println("Staff in Library: " + staff);
    }
}

class Main {
    public static void main(String[] args) {
        Library library = new Library();
        library.addBook(new Book("1984", "George Orwell"));
        library.addBook(new Book("The Hobbit", "J.R.R. Tolkien"));
        library.addStaff(new Staff("Alice"));
        library.addStaff(new Staff("Bob"));

        library.showInventory();
    }
}
```

**Key OOP Concept**: **Composition**  
The `Library` class is composed of `Book` and `Staff` objects to manage its internal state.

---



# **Java Collection Scenario-Based Questions and Answers**


---

## **Top K Frequent Words Using Java Streams**

Given a list of lists of strings `words` and an integer `k`, return the `k` most frequent words. 
The answer should be sorted by frequency from highest to lowest. If two words have the same frequency, 
then the word with the lexicographically smaller order should appear first.

---

## **Example Input**

```text
Input: words = [["i", "love"], ["leetcode", "i"], ["love", "coding"]], k = 2
```

## **Expected Output**

```text
Output: ["i", "love"]
```

## **Explanation**

- `"i"` and `"love"` are the two most frequent words.
- `"i"` appears 2 times.
- `"love"` appears 2 times.
- `"leetcode"` and `"coding"` appear only once.
- Since `"i"` and `"love"` have the same frequency, the lexicographical order is used.

---

## **Solution**

```java
import java.util.*;
import java.util.stream.Collectors;

public class TopKFrequentWordsStream {

    public static List<String> topKFrequent(List<List<String>> wordsList, int k) {
        // Flatten the list of lists into a single list
        List<String> words = wordsList.stream()
                                      .flatMap(List::stream)
                                      .collect(Collectors.toList());

        // Step 1: Count the frequency of each word using Streams
        Map<String, Long> wordCount = words.stream()
                                           .collect(Collectors.groupingBy(word -> word, Collectors.counting()));

        // Step 2: Sort words by frequency and lexicographical order
        return wordCount.entrySet()
                        .stream()
                        .sorted((entry1, entry2) -> {
                            int freqCompare = Long.compare(entry2.getValue(), entry1.getValue()); // Sort by frequency
                            if (freqCompare == 0) {
                                return entry1.getKey().compareTo(entry2.getKey()); // Lexicographical order
                            }
                            return freqCompare;
                        })
                        .map(Map.Entry::getKey)
                        .limit(k) // Take top k elements
                        .collect(Collectors.toList());
    }

    public static void main(String[] args) {
        List<List<String>> words = Arrays.asList(
            Arrays.asList("i", "love"),
            Arrays.asList("leetcode", "i"),
            Arrays.asList("love", "coding")
        );
        int k = 2;

        List<String> result = topKFrequent(words, k);
        System.out.println(result); // Output: [i, love]
    }
}
```

---

## **Explanation**

1. **Flattening the List**:
   - The list of lists is flattened into a single list using `flatMap`.
   - Example: `[["i", "love"], ["leetcode", "i"], ["love", "coding"]]` becomes `["i", "love", "leetcode", "i", "love", "coding"]`.

2. **Word Count**:
   - A frequency map is created using `Collectors.groupingBy` and `Collectors.counting()`.

3. **Sorting**:
   - Words are sorted first by frequency (in descending order).
   - If frequencies are the same, words are sorted lexicographically (alphabetical order).

4. **Result Extraction**:
   - The top `k` words are selected using `limit(k)` and returned.

---

## **Example Walkthrough**

### Input:

```text
words = [["i", "love"], ["leetcode", "i"], ["love", "coding"]], k = 2
```

### Steps:

1. **Flattened List**:
   ```text
   ["i", "love", "leetcode", "i", "love", "coding"]
   ```

2. **Word Count**:
   ```text
   {"i": 2, "love": 2, "leetcode": 1, "coding": 1}
   ```

3. **Sorted Words**:
   ```text
   ["i", "love", "coding", "leetcode"]
   ```

4. **Top K**:
   ```text
   ["i", "love"]
   ```

---

## **Complexity**

- **Time Complexity**:
  - \( O(n \log n) \), where \( n \) is the total number of words after flattening the list.

- **Space Complexity**:
  - \( O(n) \) for the frequency map and sorted list.

---
