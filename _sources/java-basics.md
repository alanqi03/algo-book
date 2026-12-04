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

### Conditions, Methods, and Scope

Java uses braces around blocks and requires a boolean condition. Use `else if` for another condition, `&&` and `||` for short-circuit logic, and `condition ? a : b` to choose a value. In a loop, `break` exits and `continue` skips the rest of the current iteration.

```java
static String classify(int score) {
    if (score < 0 || score > 100) {
        return "invalid";
    } else if (score == 100) {
        return "perfect";
    }
    return score >= 60 ? "pass" : "retry";
}
```

Local variables are scoped to their block. Java passes arguments by value. For an object, the value is a copy of its reference, so a method can mutate the object but reassigning the parameter leaves the caller's variable pointing where it did before. A lambda can capture a local variable whose value is never reassigned.

### Common Operations

| Task | Java |
|---|---|
| Parse or format a number | `Integer.parseInt("42")`, `Double.parseDouble("2.5")`, `String.valueOf(42)` |
| Absolute value, minimum, maximum | `Math.abs(x)`, `Math.min(a, b)`, `Math.max(a, b)` |
| Quotient and remainder rounded toward negative infinity | `Math.floorDiv(a, b)` and `Math.floorMod(a, b)` |
| Count, sum, or find a maximum in an `int[]` | `a.length`, `Arrays.stream(a).sum()`, `Arrays.stream(a).max().orElse(0)` |
| Filter or transform a list | `list.stream().filter(x -> x > 0).map(x -> x * 2).toList()` |
| Check all or any | `list.stream().allMatch(x -> x > 0)` or `anyMatch(x -> x > 0)` |
| Sort or reverse | `Arrays.sort(a)` for arrays, `list.sort(...)` or `Collections.reverse(list)` for mutable lists |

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

Use `split(",")` to split on commas, `String.join(", ", names)` to join strings, `strip()` to trim whitespace, and `contains("java")` to search for literal text. `split()` takes a regex, so use `split("\\.")` for a literal dot. `charAt()` accesses a UTF-16 code unit. Use `codePoints()` when an algorithm needs Unicode code points.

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

| Structure | Common operations and costs |
|---|---|
| `ArrayList` | `get(i)` and `set(i, x)` are constant time. Appending is amortized constant time. Inserting or removing near the front shifts elements. |
| `HashSet` | `add(x)`, `contains(x)`, and `remove(x)` are normally constant time. `remove(x)` returns `false` if absent. |
| `HashMap` | `put(k, v)`, `get(k)`, and `remove(k)` are normally constant time. Iterate `entrySet()` for key-value pairs. Use `LinkedHashMap` for insertion order or `TreeMap` for sorted keys. |
| `ArrayDeque` | Queue and stack operations at the ends are amortized constant time. `pollFirst()` returns `null` on empty. `removeFirst()` and `pop()` throw. |
| `PriorityQueue` | `peek()` reads the minimum in constant time. `offer()` and `poll()` take logarithmic time. Use `new PriorityQueue<Integer>(Comparator.reverseOrder())` for a max heap. |

Use `counts.merge(key, 1, Integer::sum)` to count items, similar to Python's `Counter`. Use `computeIfAbsent()` to group values, similar to `defaultdict(list)`.

```java
Map<String, List<String>> teams = new HashMap<>();
teams.computeIfAbsent("red", key -> new ArrayList<>()).add("Ada");
teams.computeIfAbsent("red", key -> new ArrayList<>()).add("Ben");
System.out.println(teams.get("red")); // [Ada, Ben]
```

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

## Standard Libraries

### Regex

Compile a pattern with `Pattern.compile()`. A matcher tracks where you are in one input string. Use `find()` for the next match and `matches()` to check the whole input. Java string literals require two backslashes to pass one backslash to the regex engine.

```java
import java.util.regex.Pattern;

// Inside a method
var digits = Pattern.compile("\\d+");
var matcher = digits.matcher("Order 42 has 3 items");
while (matcher.find()) {
    System.out.println(matcher.group()); // 42, then 3
}
boolean allDigits = digits.matcher("42").matches(); // true
```

### File Reading

Use `Files.readString()` for a small file and a buffered reader for a large one. Try-with-resources closes the reader when the block ends. The file calls below can throw `IOException`.

```java
import java.nio.file.Files;
import java.nio.file.Path;

// Inside a method that declares throws IOException
Path path = Path.of("notes.txt");
String text = Files.readString(path);

try (var reader = Files.newBufferedReader(path)) {
    for (String line; (line = reader.readLine()) != null; ) {
        System.out.println(line);
    }
}
```

### Records and JSON

A `record` gives you a constructor, accessors, equality by fields, and a readable string form. It is a useful counterpart to a Python dataclass. Record components are final, but a component that refers to a mutable list can still expose that list.

```java
record Item(int id, String name) {}
// Inside a method
Item item = new Item(42, "Notebook");
System.out.println(item.name()); // Notebook
```

Java's standard library has no general JSON parser. A library such as Jackson can convert JSON text to an `Item` and back.

```java
import com.fasterxml.jackson.databind.ObjectMapper;

// Inside a method that can access Item and declares throws IOException
var json = new ObjectMapper();
Item item = json.readValue("{\"id\":42,\"name\":\"Notebook\"}", Item.class);
String body = json.writeValueAsString(item);
```

### HTTP Requests, Sync and Async

The JDK offers `HttpClient`. Reuse a client across requests. `send()` waits for the response. `sendAsync()` returns a `CompletableFuture`, which lets you process the result when it arrives. Both return HTTP error statuses as responses, so inspect `statusCode()` yourself.

```java
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse.BodyHandlers;
import java.time.Duration;

// Inside a method that declares throws IOException, InterruptedException
var request = HttpRequest.newBuilder(URI.create("http://127.0.0.1:8080/items/42"))
    .timeout(Duration.ofSeconds(5))
    .GET()
    .build();

try (var client = HttpClient.newHttpClient()) {
    var response = client.send(request, BodyHandlers.ofString());
    System.out.println(response.statusCode() + " " + response.body());

    var pending = client.sendAsync(request, BodyHandlers.ofString())
        .thenAccept(result -> System.out.println(result.statusCode() + " " + result.body()));
    pending.join(); // Wait here before leaving this short example.
}
```

Set request headers with `header(name, value)`. For a JSON POST, use `.header("Content-Type", "application/json").POST(HttpRequest.BodyPublishers.ofString(body))` when building the request. Encode query parameter values before adding them to the URI, for example with `URLEncoder.encode(value, StandardCharsets.UTF_8)`. Distinguish an unsuccessful HTTP status, an I/O failure such as a timeout, and a body that fails JSON parsing.

## Third-Party Libraries

Use a Java 21 JDK and Maven. Maven reads `pom.xml` and downloads dependencies for the project, similar to how a Python project's dependency file lists the packages it needs. Put application classes in `src/main/java` and tests in `src/test/java`. This example includes Jackson through the Javalin bundle and keeps JUnit on the test classpath. [Javalin dependencies](https://javalin.io/documentation#getting-started) · [JUnit build support](https://docs.junit.org/5.13.4/user-guide/#running-tests-build)

```xml
<project>
    <modelVersion>4.0.0</modelVersion>
    <groupId>example</groupId>
    <artifactId>java-review</artifactId>
    <version>1.0.0</version>
    <properties>
        <maven.compiler.release>21</maven.compiler.release>
    </properties>
    <dependencies>
        <dependency>
            <groupId>io.javalin</groupId>
            <artifactId>javalin-bundle</artifactId>
            <version>7.3.0</version>
        </dependency>
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <version>5.13.4</version>
            <scope>test</scope>
        </dependency>
    </dependencies>
    <build>
        <plugins>
            <plugin>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.13.0</version>
            </plugin>
            <plugin>
                <artifactId>maven-surefire-plugin</artifactId>
                <version>3.5.3</version>
            </plugin>
        </plugins>
    </build>
</project>
```

### Build a REST API with Javalin

This small API returns a JSON item and demonstrates path parameters and status codes. Start `ItemsApi.main()` from your IDE, then try the HTTP client example above.

```java
import io.javalin.Javalin;

public class ItemsApi {
    public record Item(int id, String name) {}

    public static void main(String[] args) {
        Javalin.create(config -> {
            config.routes.get("/items/{id}", ctx -> {
                if (!ctx.pathParam("id").equals("42")) {
                    ctx.status(404);
                    return;
                }
                ctx.json(new Item(42, "Notebook"));
            });
        }).start("127.0.0.1", 8080);
    }
}
```

### Test with JUnit

Use `@Test` for one case, `@ParameterizedTest` for a table of inputs, and `@BeforeEach` for common setup. Run `mvn test` from the project directory.

```java
import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;

import org.junit.jupiter.api.Test;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;

class ParseTest {
    @ParameterizedTest
    @CsvSource({"42, 42", "-5, -5"})
    void parsesIntegers(String input, int expected) {
        assertEquals(expected, Integer.parseInt(input));
    }

    @Test
    void rejectsNonNumericInput() {
        assertThrows(NumberFormatException.class, () -> Integer.parseInt("abc"));
    }
}
```

Run a single method with `mvn '-Dtest=ParseTest#rejectsNonNumericInput' test`. For a fixture, use a `@BeforeEach` method to create a fresh object such as `new Account(100)` before each test. Use `@AfterEach` to release any resources that setup opened. Use `assertEquals(expected, actual, tolerance)` when comparing floating-point values with a tolerance.

[Java language basics](https://dev.java/learn/language-basics/) · [Java collections](https://dev.java/learn/api/collections-framework/)
