# Basic Java Syntax

## Variables, Numbers, and Control Flow

Java variables have types. Use `int` for ordinary integers, `long` for larger integers, `double` for floating-point values, and `boolean` for conditions. A `final` variable cannot be reassigned. If it refers to a list, the list itself can still change.

Save this example as `Main.java`, then run `javac Main.java` and `java Main`.

```java
public class Main {
    static long sumEven(int[] numbers) {
        long sum = 0;
        for (int number : numbers) {
            if (number % 2 == 0) {
                sum += number;
            }
        }
        return sum;
    }

    public static void main(String[] args) {
        int[] numbers = {2, 3, 4};
        System.out.println(sumEven(numbers)); // 6
    }
}
```

- Use `for (int i = 0; i < numbers.length; i++)` when you need an index and `while (condition)` when the number of iterations is unknown.
- `static` methods belong to the class. A method that returns no value uses `void`.
- `5 / 2` gives `2`. Use `(double) 5 / 2` for `2.5`. Promote operands before arithmetic that could overflow, as in `(long) width * height`.

## Strings

Strings are immutable. Compare their contents with `.equals()`. Use `==` to check whether two references point to the same object. Use `StringBuilder` for repeated appends.

```java
String word = "java";
System.out.println(word.length());        // 4
System.out.println(word.charAt(0));       // j
System.out.println(word.substring(1, 3)); // av (end index is excluded)
System.out.println(word.equals("java"));  // true

StringBuilder builder = new StringBuilder();
builder.append("order ").append(42);
String label = builder.toString();        // "order 42"
```

## Arrays and Collections

Arrays have fixed length. Collections such as `ArrayList` grow as needed. Java generics take reference types, so write `List<Integer>` for a list of integers.

```java
import java.util.*;

// Inside a method
List<Integer> list = new ArrayList<>();
list.add(7);
int first = list.get(0);

Set<String> seen = new HashSet<>();
boolean added = seen.add("Ada");

Map<String, Integer> counts = new HashMap<>();
counts.merge("Ada", 1, Integer::sum);
int count = counts.getOrDefault("Ben", 0);

Deque<Integer> queue = new ArrayDeque<>();
queue.addLast(7);
int next = queue.removeFirst(); // FIFO

Deque<Integer> stack = new ArrayDeque<>();
stack.push(7);
int top = stack.pop();          // LIFO

PriorityQueue<Integer> heap = new PriorityQueue<>();
heap.add(7);
heap.add(2);
int smallest = heap.remove();  // 2
```

Use `array.length`, `string.length()`, and `collection.size()`. Use `Arrays.sort(array)` for arrays and `list.sort(Comparator.naturalOrder())` for a mutable list. Ordinary collections like `HashMap` need protection when threads share and mutate them.

## Classes, Interfaces, and Exceptions

A class groups state and behavior. A constructor initializes fields. `this` refers to the current instance, and `private` keeps fields inside the class.

```java
class Account {
    private int balance;

    Account(int openingBalance) {
        this.balance = openingBalance;
    }

    void withdraw(int amount) {
        if (amount <= 0 || amount > balance) {
            throw new IllegalArgumentException("Invalid withdrawal");
        }
        balance -= amount;
    }

    int balance() {
        return balance;
    }
}
```

An interface describes behavior. For example, `Runnable` requires a `run()` method, so a lambda like `() -> System.out.println("work")` can stand in for a `Runnable` object. Use `try` and `catch` to handle exceptions. A `finally` block runs as control leaves the `try`, making it useful for releasing locks or permits. Checked exceptions such as `InterruptedException` must be caught or declared with `throws`.

[Java language basics](https://dev.java/learn/language-basics/) · [Java collections](https://dev.java/learn/api/collections-framework/)
