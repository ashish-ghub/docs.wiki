
## Interview Questions: Java Streams

### 1. Fundamentals

* **Question:** Explain the core concepts of Java Streams. What are the key differences between Streams and Collections? Why were Streams introduced in Java 8?

* **Potential Answer:** Java Streams represent a sequence of elements supporting sequential and parallel aggregate operations. Unlike Collections, which are data structures that store elements, Streams are about computations on data. Streams are lazy; operations are performed only when a terminal operation is invoked. They are designed to support functional-style operations on collections of data. Streams were introduced in Java 8 to provide a more concise and expressive way to process data, enabling functional programming paradigms and facilitating parallelism for improved performance.

### 2. Stream Operations

* **Question:** Describe the different types of operations available in Java Streams. Provide examples of intermediate and terminal operations, and explain the key distinction between them.

* **Potential Answer:** Stream operations are categorized into intermediate and terminal operations.
    * **Intermediate Operations:** These operations transform or filter the stream and return a new stream. They are lazy and are not executed until a terminal operation is invoked. Examples include `map()`, `filter()`, `sorted()`, `distinct()`, `limit()`, `skip()`.
    * **Terminal Operations:** These operations consume the stream and produce a result or a side-effect. After a terminal operation is performed, the stream can no longer be used. Examples include `forEach()`, `collect()`, `reduce()`, `count()`, `anyMatch()`, `allMatch()`, `noneMatch()`, `findFirst()`, `findAny()`.

    The key distinction is that intermediate operations are lazy and chainable, building a pipeline of operations, while terminal operations trigger the execution of this pipeline and produce a final result.

### 3. Common Stream Operations

* **Question:** Give examples of how you would use the following Stream operations with practical scenarios: `map()`, `filter()`, `reduce()`, `collect()`.

* **Potential Answer:**
    * **`map()`:** Transform each element in the stream.
      ```java
      List<String> names = Arrays.asList("Alice", "Bob", "Charlie");
      List<Integer> nameLengths = names.stream()
                                      .map(String::length) // Transform each name to its length
                                      .collect(Collectors.toList()); // Result: [5, 3, 7]
      ```
    * **`filter()`:** Select elements that satisfy a predicate.
      ```java
      List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6);
      List<Integer> evenNumbers = numbers.stream()
                                        .filter(n -> n % 2 == 0) // Keep only even numbers
                                        .collect(Collectors.toList()); // Result: [2, 4, 6]
      ```
    * **`reduce()`:** Combine elements of the stream into a single result.
      ```java
      List<Integer> numbers = Arrays.asList(1, 2, 3, 4);
      int sum = numbers.stream()
                       .reduce(0, (a, b) -> a + b); // Sum all numbers, starting with 0
      ```
    * **`collect()`:** Accumulate elements into a collection or summarize them.
      ```java
      List<Person> people = Arrays.asList(
          new Person("Alice", 30),
          new Person("Bob", 25),
          new Person("Charlie", 30)
      );
      Map<Integer, List<Person>> peopleByAge = people.stream()
                                                   .collect(Collectors.groupingBy(Person::getAge));
      ```

### 4. Parallel Streams

* **Question:** Explain how to create and use parallel streams in Java. What are the potential benefits and drawbacks of using parallel streams? When would you consider using them?

* **Potential Answer:** Parallel streams can be created by calling the `parallelStream()` method on a collection or by using the `parallel()` method on a sequential stream. They allow stream operations to be executed in parallel across multiple threads, potentially improving performance for computationally intensive tasks on large datasets.

    ```java
    List<Integer> numbers = // ... large list
    long count = numbers.parallelStream()
                        .filter(n -> n > 1000)
                        .count();
    ```

    **Benefits:**
    * **Improved Performance:** Can significantly reduce execution time for suitable tasks.
    * **Simplified Parallelism:** Abstracts away the complexities of managing threads.

    **Drawbacks:**
    * **Overhead:** Setting up and managing parallel execution has overhead, which might outweigh the benefits for small datasets or simple operations.
    * **Order:** The order of elements might not be preserved in some parallel operations (unless explicitly maintained).
    * **Shared Mutable State:** Can lead to race conditions and incorrect results if operations modify shared mutable state without proper synchronization.
    * **Fork/Join Framework Overhead:** Parallel streams use the Fork/Join framework, which has its own overhead.

    **Consider Using Parallel Streams When:**
    * You have a large dataset to process.
    * The operations performed on the stream are computationally intensive and independent.
    * You are aware of and can manage potential issues with shared mutable state and ordering if they are relevant.

### 5. Stream Pipelines and Laziness

* **Question:** Describe the concept of a stream pipeline in Java. Explain why streams are considered "lazy." How does this laziness contribute to efficiency?

* **Potential Answer:** A stream pipeline consists of a source, zero or more intermediate operations, and a terminal operation. The intermediate operations form a pipeline that is executed only when a terminal operation is invoked.

    Streams are considered "lazy" because intermediate operations are not executed immediately. Instead, they build up a description of the operations to be performed. The actual computation on the data elements occurs only when the terminal operation is reached, and it processes the elements through the defined pipeline in an efficient, on-demand manner.

    **Efficiency Benefits of Laziness:**
    * **Avoids Unnecessary Computations:** Elements are processed only as far as needed by the terminal operation. For example, with `findFirst()`, the stream stops processing after the first matching element is found.
    * **Supports Infinite Streams:** Lazy evaluation makes it possible to work with infinite streams (e.g., generated by `Stream.iterate()` or `Stream.generate()`) because elements are only computed when and if they are needed by a terminal operation with a finite limit (e.g., `limit()`).
    * **Improved Performance:** By combining multiple intermediate operations, the stream pipeline can often be optimized to perform the operations in a single pass over the data, reducing the number of iterations and intermediate data structures.




**Tok K frequent words:**

import java.util.*;
import java.util.stream.Collectors;

public class TopKFrequentWords {

    public static List<String> findTopKFrequent(List<List<String>> wordLists, int k) {
        return wordLists.stream()
                .flatMap(List::stream) // Flatten the list of lists into a single stream of words
                .collect(Collectors.groupingBy(
                        word -> word, // Group words by themselves
                        Collectors.counting() // Count the occurrences of each word
                ))
                .entrySet().stream() // Convert the map entries (word, count) to a stream
                .sorted(Map.Entry.<String, Long>comparingByValue().reversed()) // Sort by frequency in descending order
                .limit(k) // Take the top k entries
                .map(Map.Entry::getKey) // Extract the word (key) from each entry
                .collect(Collectors.toList()); // Collect the top k words into a list
    }

    public static void main(String[] args) {
        List<List<String>> words = Arrays.asList(
                Arrays.asList("i", "know"),
                Arrays.asList("java", "i"),
                Arrays.asList("know", "coding")
        );
        int k = 2;
        List<String> topK = findTopKFrequent(words, k);
        System.out.println(topK);
    }
}


## Interview Questions: Other Java 8 Features

### 1. Lambda Expressions

* **Question:** Explain the concept of Lambda expressions in Java 8. What are their key characteristics and benefits? Provide examples of using Lambda expressions in different contexts (e.g., with functional interfaces like `Runnable`, `Comparator`, and custom interfaces).

* **Potential Answer:** Lambda expressions provide a concise way to represent anonymous functions.
    * **Characteristics:**
        * Anonymous: They don't have an explicit name.
        * Parameter list, body, optional return type.
        * Can be passed as arguments to methods or returned from them.
        * Can access final or effectively final local variables from their enclosing scope (closure).
    * **Benefits:**
        * More concise and readable code, especially for single-method interfaces.
        * Enables functional programming paradigms in Java.
        * Facilitates the use of features like Streams.

    **Examples:**
    ```java
    // Runnable
    Runnable r = () -> System.out.println("Hello from lambda!");
    new Thread(r).start();

    // Comparator
    List<String> names = Arrays.asList("Charlie", "Alice", "Bob");
    names.sort((s1, s2) -> s1.compareTo(s2)); // Ascending order

    // Custom Functional Interface
    @FunctionalInterface
    interface StringOperation {
        String operate(String s);
    }
    StringOperation toUpperCase = s -> s.toUpperCase();
    System.out.println(toUpperCase.operate("java")); // Output: JAVA
    ```

### 2. Functional Interfaces

* **Question:** What are Functional Interfaces in Java 8? What are the rules for defining a Functional Interface? Explain the purpose of the `@FunctionalInterface` annotation and provide examples of common built-in functional interfaces in `java.util.function`.

* **Potential Answer:** A Functional Interface is an interface that contains exactly one abstract method. It can have default and static methods.
    * **Rules:** Must have only one abstract method. Can have any number of default or static methods.
    * **`@FunctionalInterface`:** This annotation is optional but recommended. It informs the compiler to enforce the single abstract method rule. If you try to add another abstract method, the compiler will generate an error. It also serves as documentation.
    * **Common Built-in Functional Interfaces:**
        * `Consumer<T>`: Represents an operation that accepts a single input argument and returns no result (`void accept(T t)`).
        * `Supplier<T>`: Represents a supplier of results (`T get()`).
        * `Function<T, R>`: Represents a function that accepts one argument and produces a result (`R apply(T t)`).
        * `Predicate<T>`: Represents a predicate (boolean-valued function) of one argument (`boolean test(T t)`).
        * `UnaryOperator<T>`: Represents an operation on a single operand that produces a result of the same type (`T apply(T t)`).
        * `BinaryOperator<T>`: Represents an operation upon two operands of the same type, producing a result of the same type (`T apply(T t1, T t2)`).

### 3. Method References

* **Question:** Explain Method References in Java 8. What are the different types of method references, and when would you use each type? Provide examples.

* **Potential Answer:** Method references provide a shorthand syntax for Lambda expressions that simply call an existing method. They make code more readable by referring to methods by their names.
    * **Types of Method References:**
        * **Static method reference:** `ContainingClass::staticMethodName`
          ```java
          List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);
          numbers.forEach(System.out::println); // Refers to static method System.out.println(Object x)
          ```
        * **Instance method reference of a particular object:** `containingObject::instanceMethodName`
          ```java
          String str = "java";
          Supplier<String> toUpperCase = str::toUpperCase; // Refers to instance method str.toUpperCase()
          System.out.println(toUpperCase.get()); // Output: JAVA
          ```
        * **Instance method reference of an arbitrary object of a particular type:** `ContainingType::methodName`
          ```java
          List<String> names = Arrays.asList("Charlie", "Alice", "Bob");
          names.sort(String::compareTo); // Refers to instance method s1.compareTo(s2)
          ```
        * **Constructor reference:** `ClassName::new`
          ```java
          Supplier<List<String>> listSupplier = ArrayList::new; // Refers to the constructor of ArrayList
          List<String> newList = listSupplier.get();
          ```

    Use method references when a Lambda expression simply delegates to an existing method. They improve code clarity when the intent is obvious.

### 4. Default and Static Methods in Interfaces

* **Question:** What are Default and Static methods introduced in Java 8 interfaces? Explain their purpose and provide use cases for each. How do you handle potential conflicts when an implementing class inherits default methods from multiple interfaces?

* **Potential Answer:**
    * **Default Methods:** Allow interfaces to provide a default implementation for a method. This enables adding new methods to interfaces without breaking existing implementations.
        * **Purpose:** To evolve interfaces without forcing implementing classes to immediately provide implementations for new methods. Provides a way to add functionality to interfaces.
        * **Use Cases:** Adding new utility methods to existing interfaces (e.g., `forEach` in `Iterable`), providing common implementations that implementing classes can choose to override or inherit.
    * **Static Methods:** Allow interfaces to declare static methods, similar to classes.
        * **Purpose:** To define utility methods that are specific to the interface itself. Helps in grouping related helper methods within the interface.
        * **Use Cases:** Providing helper constants or utility functions related to the interface's purpose (e.g., `Comparator.comparing()`).

    * **Handling Conflicts:** When a class implements multiple interfaces with default methods having the same signature, the implementing class must either:
        * **Override the conflicting default method:** Provide its own implementation.
        * **Explicitly choose a default method to inherit using the `super` keyword** within the overriding method: `InterfaceName.super.defaultMethodName()`.

### 5. Optional Class

* **Question:** Explain the purpose of the `Optional` class in Java 8. How does it help in handling `null` values and avoiding `NullPointerException`s? Provide examples of its common methods (`of()`, `ofNullable()`, `isPresent()`, `orElse()`, `orElseGet()`, `orElseThrow()`, `ifPresent()`, `map()`, `flatMap()`).

* **Potential Answer:** The `Optional` class is a container object that may or may not contain a non-null value. It is designed to address the problem of `NullPointerException`s by explicitly representing the possibility of a value being absent.
    * **Purpose:** To make the possibility of a null value explicit, forcing developers to consider the case where a value might not be present, thus reducing `NullPointerException`s. Improves code readability and robustness.

    * **Common Methods:**
        * `Optional.of(value)`: Returns an `Optional` with the specified non-null value. Throws `NullPointerException` if `value` is null.
        * `Optional.ofNullable(value)`: Returns an `Optional` describing the specified value, if non-null, otherwise returns an empty `Optional`.
        * `isPresent()`: Returns `true` if a value is present, otherwise `false`.
        * `orElse(other)`: Returns the value if present, otherwise returns `other`.
        * `orElseGet(supplier)`: Returns the value if present, otherwise returns the result of invoking `supplier`.
        * `orElseThrow(exceptionSupplier)`: Returns the value if present, otherwise throws an exception produced by `exceptionSupplier`.
        * `ifPresent(consumer)`: Performs the given `consumer` with the value if present.
        * `map(mapper)`: If a value is present, applies the `mapper` function to it and returns an `Optional` containing the result. Otherwise, returns an empty `Optional`.
        * `flatMap(mapper)`: Similar to `map`, but the `mapper` function returns an `Optional`. `flatMap` flattens the result, avoiding nested `Optional`s.

    `Optional` encourages a more explicit and safer way of handling potentially missing values, leading to more robust and less error-prone code.


---------------------------------------------------------------------------

Java 8 introduced several important functional interfaces in the java.util.function package that serve as the building blocks for functional programming and lambda expressions. Here are the main functional interfaces provided by Java 8:

**Consumer:**

Interface: Consumer<T>
Represents an operation that accepts a single input argument and returns no result.
Contains the method.
**void accept(T t)**


**Predicate:**

Interface: **Predicate<T>**
Represents a boolean-valued function that takes an argument of type T and returns a boolean.
Contains the method **boolean test(T t)** 


**Function:**

Interface: **Function<T, R>**
Represents a function that takes an argument of type T and returns a result of type R.
Contains the **R apply(T t)** method.

**Supplier:**

Interface: **Supplier<T>**

Represents a supplier of results (values) of type T.

Contains the method  **T get()** 

**UnaryOperator:**

Interface: **UnaryOperator<T>**
Represents an operation on a single operand that produces a result of the same type as the operand.
Extends Function<T, T>.


**BinaryOperator:**

Interface: BinaryOperator<T>
Represents an operation upon two operands of the same type, producing a result of the same type as the operands.
**Extends BiFunction<T, T, T>**


**BiConsumer:**

Interface: BiConsumer<T, U>
Represents an operation that accepts two input arguments and returns no result.
Contains the **void accept(T t, U u)** method.


**BiPredicate:**

Interface: BiPredicate<T, U>
Represents a boolean-valued function that takes two arguments of types T and U and returns a boolean.
Contains the method **boolean test(T t, U u)** 


**BiFunction:**

Interface: BiFunction<T, U, R>
Represents a function that takes two arguments of types T and U and returns a result of type R.
Contains the R apply(T t, U u) method.
These functional interfaces provide a way to work with lambda expressions and streams more effectively and expressively. They are the foundation of Java's functional programming capabilities introduced in Java 8.


Java Optional:

https://www.oracle.com/technical-resources/articles/java/java8-optional.html 

Issue with null check to get some value:
```
String version = "UNKNOWN";
if(computer != null){
   Soundcard soundcard = computer.getSoundcard();
   if(soundcard != null){
      USB usb = soundcard.getUSB();
        if(usb != null){
          version = usb.getVersion();
    }
 }
```
How to fix it :
=================
```
 public class Computer {
   private Optional<Soundcard> soundcard;   
   public Optional<Soundcard> getSoundcard() { ... }
   ...
 }

public class Soundcard {
  private Optional<USB> usb;
  public Optional<USB> getUSB() { ... }
}

public class USB{
  public String getVersion(){ ... }
}
```

**Better code with this:**

```
String name = computer.flatMap(Computer::getSoundcard)
                          .flatMap(Soundcard::getUSB)
                          .map(USB::getVersion)
                          .orElse("UNKNOWN");
```