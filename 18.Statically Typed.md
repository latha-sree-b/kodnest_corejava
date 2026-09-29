# Statically Typed Language

## 1. What is a Statically Typed Language?

A **statically typed language** is a programming language where the **data type of a variable is checked at compile time**.

In simple words:

> **The type of a variable is known and checked before the program runs.**

Java is a **statically typed language**.

---

# 2. Example in Java

```java
int age = 22;
String name = "Latha";
double salary = 25000.50;
```

Here Java knows the type of each variable:

| Variable | Data Type | Value      |
| -------- | --------- | ---------- |
| `age`    | `int`     | `22`       |
| `name`   | `String`  | `"Latha"`  |
| `salary` | `double`  | `25000.50` |

---

# 3. Why is Java Statically Typed?

In Java, we normally specify the data type when declaring a variable.

```java
int number = 10;
```

Here:

```text
int
 ↓
Data type

number
 ↓
Variable

10
 ↓
Value
```

Java knows that `number` can store an integer value.

---

# 4. Compile-Time Type Checking

Consider:

```java
int age = "Hello";
```

This is incorrect because `"Hello"` is a `String`, not an `int`.

Java detects the error during compilation.

```text
int age = "Hello";
          ↑
      Type mismatch
```

The program will not compile successfully.

---

# 5. Correct Example

```java
int age = 22;
String name = "Latha";
```

Both declarations are valid because the values match their declared types.

---

# 6. Example of Type Safety

```java
int number = 10;

number = 20;
```

This is valid because `20` is an integer.

But:

```java
int number = 10;

number = "Java";
```

This is invalid.

Why?

```text
number → int

"Java" → String
```

The types do not match.

---

# 7. When is the Type Checked?

In a statically typed language, type checking happens mainly at **compile time**.

### Java Program Flow

```text
Java Source Code
       ↓
     javac
       ↓
Compilation
       ↓
Type Checking
       ↓
Bytecode
       ↓
JVM
       ↓
Program Execution
```

---

# 8. Static Typing Example

```java
public class Main {

    public static void main(String[] args) {

        int number = 100;
        String name = "Java";

        System.out.println(number);
        System.out.println(name);
    }
}
```

### Output

```text
100
Java
```

The compiler knows:

```text
number → int
name   → String
```

---

# 9. Advantages of Static Typing

## 9.1 Early Error Detection

Many type-related errors are detected during compilation.

Example:

```java
int age = "Twenty";
```

The compiler reports an error before the program runs.

---

## 9.2 Better Code Reliability

Because types are checked, many incorrect operations can be detected early.

Example:

```java
int a = 10;
int b = 20;

int result = a + b;
```

The compiler knows that `a` and `b` are integers.

---

## 9.3 Better IDE Support

Static type information helps IDEs provide:

* Code completion
* Error highlighting
* Refactoring
* Type information
* Navigation

For example:

```java
String name = "Latha";
```

An IDE knows that `name` is a `String` and can suggest methods available for `String`.

---

## 9.4 Easier to Understand Large Programs

Explicit types make it easier to understand what kind of data a variable contains.

```java
int age;
double salary;
String name;
boolean isActive;
```

The type is clearly visible.

---

# 10. Disadvantages of Static Typing

### 1. More Code

You generally need to specify types.

```java
int age = 22;
```

instead of relying entirely on automatic type inference.

### 2. Less Flexible Than Some Dynamically Typed Languages

Changing a variable's type is generally not allowed.

```java
int number = 10;

number = "Hello";   // Error
```

---

# 11. Static Typing vs Dynamic Typing

| Feature              | Static Typing        | Dynamic Typing               |
| -------------------- | -------------------- | ---------------------------- |
| Type checking        | Mainly compile time  | Mainly runtime               |
| Type known           | Before execution     | During execution             |
| Type errors          | Often detected early | Often detected while running |
| Example              | Java                 | JavaScript, Python           |
| Variable type        | Generally fixed      | Can change at runtime        |
| IDE type information | Usually strong       | Can depend on analysis       |

> Note: Modern dynamically typed languages can also perform some static analysis, and JavaScript/TypeScript are different: JavaScript is dynamically typed, while TypeScript adds static typing.

---

# 12. Java vs JavaScript

### Java

```java
int age = 22;
age = "Hello";  // Error
```

Java is **statically typed**.

### JavaScript

```javascript
let value = 22;
value = "Hello";
```

JavaScript allows the variable to hold a different type at runtime, so JavaScript is **dynamically typed**.

---

# 13. Type Inference in Java

Java also supports type inference with `var`.

```java
var age = 22;
```

Java determines:

```text
age → int
```

Another example:

```java
var name = "Latha";
```

Java determines:

```text
name → String
```

### Important

Using `var` does **not** make Java dynamically typed.

The type is still determined at compile time.

For example:

```java
var age = 22;

age = "Hello";   // Compilation error
```

---

# 14. Primitive Data Types in Java

Java has these primitive data types:

| Data Type | Example             |
| --------- | ------------------- |
| `byte`    | `byte x = 10;`      |
| `short`   | `short x = 100;`    |
| `int`     | `int x = 1000;`     |
| `long`    | `long x = 10000L;`  |
| `float`   | `float x = 10.5f;`  |
| `double`  | `double x = 10.5;`  |
| `char`    | `char x = 'A';`     |
| `boolean` | `boolean x = true;` |

---

# 15. Example Program

```java
public class Main {

    public static void main(String[] args) {

        int age = 22;
        double marks = 85.5;
        char grade = 'A';
        boolean passed = true;
        String name = "Latha";

        System.out.println("Name: " + name);
        System.out.println("Age: " + age);
        System.out.println("Marks: " + marks);
        System.out.println("Grade: " + grade);
        System.out.println("Passed: " + passed);
    }
}
```

### Output

```text
Name: Latha
Age: 22
Marks: 85.5
Grade: A
Passed: true
```

---

# 16. Simple Real-Life Example

Think of a labeled box.

```text
┌─────────────────┐
│       int       │
│                 │
│       100       │
└─────────────────┘
```

The box is intended for integer values.

Trying to put:

```text
"Hello"
```

into that `int` variable causes a type error.

---

# 17. Key Points

* Java is **statically typed**.
* Type checking happens mainly at **compile time**.
* Variables have declared or inferred types.
* Type mismatches are detected before successful execution.
* Java's `var` still uses compile-time type inference.
* Static typing helps catch many errors early.
* Static typing is different from dynamic typing.

---

# 18. Interview Questions

### Q1. What is a statically typed language?

A statically typed language checks variable types mainly at compile time.

---

### Q2. Is Java statically typed?

Yes. Java is a statically typed programming language.

---

### Q3. When does Java perform type checking?

Java performs type checking mainly during compilation.

---

### Q4. What happens here?

```java
int x = "Hello";
```

It causes a **compile-time type error** because a `String` cannot be assigned to an `int`.

---

### Q5. Does `var` make Java dynamically typed?

No.

```java
var x = 10;
```

The compiler infers `x` as an `int`.

---

### Q6. Give an example of a dynamically typed language.

JavaScript and Python are examples of dynamically typed languages.

---

# 19. Quick Revision

```text
Statically Typed
       ↓
Type checked mainly at compile time
       ↓
Java
       ↓
int age = 22;
       ↓
age → int
```

### One-Line Definition

> **A statically typed language is a language in which variable types are determined and checked at compile time.**
