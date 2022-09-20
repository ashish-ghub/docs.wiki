## Java 

* **https://github.com/learning-zone/java-interview-questions**

### What is Open JDK:

OpenJDK (Open Java Development Kit) is a [free and open-source] implementation of the Java Platform, Standard Edition (Java SE) of oracle. It is the result of an effort [Sun Microsystems]began in 2006. The implementation is licensed under the [GPL-2.0-only] with a . Were it not for the GPL linking exception, components that linked to the [Java class library] would be subject to the terms of the GPL license. OpenJDK is the official [reference implementation] of Java SE since version 7.

The OpenJDK project produces a number of components: most importantly the virtual machine (HotSpot), the Java Class Library and the Java compiler (javac).
The web-browser plugin and Web Start, which form part of Oracle Java, are not included in OpenJDK. Sun previously indicated that they would try to open-source these components, but neither Sun nor Oracle have done so.The only currently available free plugin and Web Start implementations as of 2016 are those provided by IcedTea.

https://en.wikipedia.org/wiki/OpenJDK


### diamond-problem
 - This is not present as java does not support multiple inheritance where 2 extended class has same function declaration this will lead to ambiguity.
 - Post Java 8 interface has default method which support interface function with default body(implementation) for all the implemented class.
 - Multiple Interfaces can be implemented by a single class, so if 2 default function with same declaration from at least 2 different interface will lead to issue so compiler does not allow and fails it at compilation.

https://www.tutorialspoint.com/what-is-diamond-problem-in-case-of-multiple-inheritance-in-java
https://dzone.com/articles/dealing-with-diamond-problem-in-java

## Java 8
**default and static methods**
- https://www.baeldung.com/java-static-default-methods

**Optional**
- https://www.callicoder.com/java-8-optional-tutorial/

**New Local Date Time api to overcome Existing  Date/ Time Apis**
- https://www.baeldung.com/java-8-date-time-intro


## Java basics:

1. **Polymorphism** is an object-oriented programming concept that refers to the ability of a variable, function, or object to take on multiple forms. In a programming language exhibiting polymorphism, class objects belonging to the same hierarchical tree (inherited from a common parent class) may have functions with the same name, but with different behaviors.


Example:
The classic example is of the Shape class and all the classes that are inherited from it, such as:

Rectangle

Triangle

Circle

Types of polymorphism:

1. Compile time polymorphism

Example: Method overloading

2. Runtime polymorphism

Example: Method overriding

**> Static polymorphism**

Java, like many other OOP languages, allows you to implement multiple methods within the same class that use the same name. But, Java uses a different set of parameters called [method overloading](https://docs.oracle.com/javase/tutorial/java/javaOO/methods.html) and represents a static form of polymorphism.

The parameter sets have to differ in at least one of the following three criteria:

They need to have a different number of parameters, one method accepting 2 and another one accepting 3 parameters
The types of the parameters need to be different, one method accepting a String and another one accepting a Long
They need to expect the parameters in a different order. For example, one method accepts a String and a Long and another one accepts a Long and a String. This kind of overloading is not recommended because it makes the API difficult to understand


**2 The use of Class.forName()**

 Is use to dynamically load a class (object) at runtime without having a direct reference to it anywhere in the code at compile-time. You are using the classloader the same way the language does to load class definitions as needed.

Why would you do this? 
Dependency injection is a popular use of this feature. A lot of frameworks can allow you to define a class that will contain a implementation that the framework will need. If these references are done in configuration files, this allows you to load a class on-the-fly without knowing what it will be in advance.


**3. Error handling use case:**

- When we aware we are going to allocation high memory so that time may be we can handle the exception to reduce memory allocation size 


public class OutOfMemoryErrorExample
 {

    public void createArray(int size) {
        try 
        {
            Integer[] myArray = new Integer[size];
        } 
        catch (OutOfMemoryError oome) {
            System.err.println("Array size too large");
            System.err.println("Max JVM memory: " + Runtime.getRuntime().maxMemory());
        }
    }

    public static void main(String[] args) {
        OutOfMemoryErrorExample oomee = new OutOfMemoryErrorExample();
        oomee.createArray(1000 * 1000 * 1000);
    }

}

**4. What is the difference between Checked and Unchecked Exceptions in Java?**

Checked Exceptions should be handled in the code using try-catch block or else the method should use the throws keyword to let the caller know about the checked exceptions that might be thrown from the method. Unchecked Exceptions are not required to be handled in the program or to mention them in the throws clause of the method.

Exception is the superclass of all checked exceptions whereas RuntimeException is the superclass of all unchecked exceptions. Note that RuntimeException is the child class of Exception.

Checked exceptions are error scenarios that require to be handled in the code, or else you will get compile time error. For example, if you use FileReader to read a file, it throws FileNotFoundException and we must catch it in the try-catch block or throw it again to the caller method. Unchecked exceptions are mostly caused by poor programming, for example, NullPointerException when invoking a method on an object reference without making sure that it’s not null. For example, I can write a method to remove all the vowels from the string. It’s the caller’s responsibility to make sure not to pass a null string. I might change the method to handle these scenarios but ideally, the caller should take care of this.

5. Basic notes
-  A java file can have one public class and and other non public external class(s) without access specifier (i.e. default access specifier)
-  A Java class can have public structure like interface, enum , class  
-  Abstract class does not need to implement interface method it can be done by class extending abstract class


package com.basic;

public class BasicClass
{

    public interface Task<T>
    {
       T execute();
    }
    public enum Gender
    {
       MALE, FEMALE;
    }
    public class Test1
    {
       public Test1()
       {
          System.out.println("public inner class");
       }
    }
}


class Test {
    
    Test()
      {
       System.out.println("public outer non public class");
      }
}

//end of java file BasicClass.java

------------------------

`package com.test;`

import com.basic.BasicClass;

import com.basic.BasicClass.Gender;

import com.basic.BasicClass.Task;

public class BasicTest implements Task<String>{

    public static void main(String[] args)
     {
       //inner public class can not be created without outer class
       BasicClass.Test1 t1 = new BasicClass().new Test1();
       System.out.println("print a gender value;" + Gender.MALE);

       // not allowed as differnet package
       // Test t = new Test();
     }

    @Override
    public String execute()
    {
       return null;
    }

}
