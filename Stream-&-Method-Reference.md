## Stream

A **stream** in Java is a sequence of elements that supports functional-style operations to process data. It is not a data structure but a pipeline for performing aggregate computations on data from sources like collections, arrays, or I/O channels. Streams allow developers to work with data declaratively, avoiding explicit loops and enhancing code readability and efficiency.

### How Streams Work
Streams operate in three phases:

1. **Source**: Data is collected from a source (e.g., a collection, array, or file) and converted into a stream.
2. **Intermediate Operations**: These operations (e.g., `filter`, `map`, `sorted`) transform the stream into another stream. They are lazy, meaning they do not execute until a terminal operation is invoked.
3. **Terminal Operations**: These operations (e.g., `findFirst`, `collect`, `count`) produce a result or side effect and mark the end of the stream pipeline. After this, the stream cannot be reused.

Streams can be sequential or parallel. Sequential streams process elements one at a time, while parallel streams split the workload across multiple threads for better performance.

In the given example:
```java
Book firstBook = foundBooks.stream()
    .filter(b -> b.getId().equals("B011"))
    .findFirst()
    .orElse(null);
```
The code filters books by ID and retrieves the first match using a terminal operation (`findFirst`). If no match exists, it returns `null`.

## Stream and Method reference

In this example, the code uses a **Java Stream** to transform a list of `Book` objects into a list of their IDs (`List`). Here's an explanation of how it works:

```java
List actualBookIds = foundBooks.stream()
    .map(Book::getId)
    .collect(Collectors.toList());
```

### Step-by-Step Explanation

1. **Source**:  
   The stream is created from the `foundBooks` collection (likely a `List`). This is the source of data for the stream.

   ```java
   foundBooks.stream()
   ```

2. **Intermediate Operation - `map`**:  
   The `map` operation is used to transform each `Book` object in the stream into its `id`. The method reference `Book::getId` is shorthand for calling the `getId()` method on each `Book`. This results in a new stream containing only the IDs (`Stream`).

   ```java
   .map(Book::getId)
   ```

3. **Terminal Operation - `collect`**:  
   The terminal operation `collect(Collectors.toList())` gathers all elements from the transformed stream (the book IDs) and collects them into a new `List`.

   ```java
   .collect(Collectors.toList());
   ```

**Result:**

The final result is a list of book IDs (`List`), where each ID corresponds to the result of calling `getId()` on the original `Book` objects.

### How Streams Work Here:
- **Declarative Style**: Instead of explicitly iterating over the books and extracting IDs, streams allow you to describe "what" you want to do.
- **Pipeline**: The operations (`map`, `collect`) are chained together to form a processing pipeline.
- **Efficiency**: Intermediate operations like `map` are lazy and only execute when the terminal operation (`collect`) is called. 

This approach improves code readability and reduces boilerplate compared to traditional loops.

## Method Reference

Method Reference in Java is a concise way to refer to methods or constructors without invoking them[[1](https://docs.oracle.com/javase/tutorial/java/javaOO/methodreferences.html)][[2](https://codingnomads.com/java-method-reference-examples)]. It's a shorthand notation for lambda expressions, using the `::` operator[[4](https://howtodoinjava.com/java8/lambda-method-references-example/)]. There are four types of method references:

1. Static method reference: `ClassName::staticMethod`
2. Instance method reference of a particular object: `instance::instanceMethod`
3. Instance method reference of an arbitrary object of a particular type: `ClassName::instanceMethod`
4. Constructor reference: `ClassName::new`

Method references improve code readability and reduce verbosity. They can be used anywhere a functional interface is expected, allowing developers to pass method behavior as arguments. 

This feature, introduced in Java 8, brings a touch of functional programming to Java, making code more expressive and easier to maintain.

