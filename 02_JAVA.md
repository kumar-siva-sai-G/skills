# Java: Comprehensive Guide

## 1. Overview
Java is a high-level, object-oriented programming language emphasizing platform independence through the Java Virtual Machine (JVM).

**Key Characteristics:**
- "Write Once, Run Anywhere" (WORA)
- Statically typed
- Strong OOP principles
- Massive ecosystem
- Used by: Amazon, Netflix, Google, Facebook

## 2. Core Concepts

### 2.1 Classes & Objects
\\\java
public class Person {
    private String name;
    private int age;
    
    // Constructor
    public Person(String name, int age) {
        this.name = name;
        this.age = age;
    }
    
    // Methods
    public void introduce() {
        System.out.println("I am " + name);
    }
    
    // Getter
    public String getName() {
        return name;
    }
}

// Usage
Person person = new Person("Alice", 25);
person.introduce();
\\\

### 2.2 Inheritance
\\\java
public class Student extends Person {
    private String studentId;
    
    public Student(String name, int age, String studentId) {
        super(name, age);
        this.studentId = studentId;
    }
    
    @Override
    public void introduce() {
        System.out.println("I am " + getName() + ", student ID: " + studentId);
    }
}
\\\

### 2.3 Interfaces & Abstract Classes
\\\java
// Interface
public interface Animal {
    void makeSound();
}

// Abstract class
public abstract class Vehicle {
    abstract void start();
    
    public void stop() {
        System.out.println("Stopping");
    }
}

// Implementation
public class Dog implements Animal {
    @Override
    public void makeSound() {
        System.out.println("Woof!");
    }
}
\\\

### 2.4 Collections
\\\java
// List - ordered, allows duplicates
List<String> list = new ArrayList<>();
list.add("Apple");
list.add("Banana");

// Set - unique values only
Set<String> set = new HashSet<>();

// Map - key-value pairs
Map<String, Integer> map = new HashMap<>();
map.put("Alice", 25);
map.put("Bob", 30);

// Stream API
list.stream()
    .filter(s -> s.startsWith("A"))
    .map(String::toUpperCase)
    .forEach(System.out::println);
\\\

### 2.5 Exception Handling
\\\java
try {
    int result = 10 / 0;
} catch (ArithmeticException e) {
    System.out.println("Error: " + e.getMessage());
} finally {
    System.out.println("Cleanup");
}
\\\

## 3. Pros & Cons

### ✅ Pros
| Feature | Benefit |
|---------|---------|
| **Platform Independent** | JVM handles differences |
| **Strong OOP** | Pure OOP design |
| **Ecosystem** | Millions of libraries |
| **Performance** | JIT compilation makes it fast |
| **Security** | Built-in security features |
| **Concurrency** | Good threading support |
| **Enterprise** | Industry standard for enterprise |

### ❌ Cons
| Limitation | Impact |
|-----------|--------|
| **Verbose** | More code than Python |
| **Startup Time** | Slower than C++ |
| **Memory** | Higher memory footprint |
| **Learning Curve** | Steeper than Python |

## 4. Common Interview Questions

### Q1: What's the difference between abstract class and interface?
**Answer:**
- Abstract class: Can have state (variables), constructors, private methods
- Interface: Only method contracts, cannot have state (before Java 8)

### Q2: Explain the equals() and hashCode() contract
**Answer:** If two objects are equal, they must have same hashCode. Critical for collections.

### Q3: What's the difference between checked and unchecked exceptions?
**Answer:**
- Checked: Must be caught or declared (IOException)
- Unchecked: Runtime exceptions (NullPointerException)

## 5. Resources
- Oracle Java Documentation: https://docs.oracle.com/javase/
- Effective Java by Joshua Bloch
- Java Design Patterns

## Interview Readiness: 8/10
## Most Asked In: Enterprise Backend, Android Development
