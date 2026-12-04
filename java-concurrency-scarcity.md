# Scarcity

Scarcity means several tasks are competing for a limited resource. Decide what the capacity measures and what callers should do when it runs out. An API might allow five requests in flight, a memory budget might cap the total bytes in use, and a pool might contain ten reusable database connections.

## Limit Simultaneous Operations

Use a semaphore with one permit per operation. Acquire the permit before work starts and release it in `finally` after the work finishes.

```java
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.Semaphore;

class RequestLimiter {
    private final Semaphore permits = new Semaphore(5);

    void run(Runnable request) throws InterruptedException {
        permits.acquire();
        try {
            request.run();
        } finally {
            permits.release();
        }
    }

    public static void main(String[] args) throws InterruptedException {
        RequestLimiter limiter = new RequestLimiter();
        List<Thread> callers = new ArrayList<>();

        for (int id = 1; id <= 6; id++) {
            Thread caller = new Thread(() -> {
                try {
                    limiter.run(() -> System.out.println(
                        Thread.currentThread().getName() + " holds a permit"));
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                }
            }, "request-" + id);
            callers.add(caller);
            caller.start();
        }
        for (Thread caller : callers) {
            caller.join();
        }
    }
}
```

All six thread bodies call the same limiter. If five callers already hold permits when another reaches `acquire()`, that caller waits. The example's work is short, so some callers may finish before others start.

If a caller needs a deadline, use `tryAcquire(timeout, unit)` and handle `false`. Release only after a successful acquisition. This limits simultaneous requests. A requests-per-second limit also needs to account for time.

The permit should cover the complete use of the resource. For a download, hold the permit until the download finishes. With an asynchronous HTTP call, releasing the permit immediately after submitting the request would limit submissions instead of in-flight requests. This pattern also applies to concurrent image resizes, transcodes, or calls to a downstream service.

## Limit Total Consumption

Give each permit a unit, such as one MiB of memory. An operation that needs more memory acquires more permits in one call. Reject requests bigger than the entire capacity so they cannot wait indefinitely. For a memory limit, reserve capacity before allocating the buffer.

```java
import java.util.concurrent.Semaphore;

class BufferBudget {
    private static final int MIB = 1024 * 1024;
    private static final int CAPACITY_MIB = 100;
    private final Semaphore available = new Semaphore(CAPACITY_MIB);

    void run(long bytes, Runnable work) throws InterruptedException {
        if (bytes <= 0 || bytes > (long) CAPACITY_MIB * MIB) {
            throw new IllegalArgumentException("Buffer size exceeds the budget");
        }
        int units = (int) ((bytes + MIB - 1) / MIB);
        available.acquire(units);
        try {
            work.run(); // Allocate, use, and release the buffer here.
        } finally {
            available.release(units);
        }
    }

    private static Thread bufferWorker(BufferBudget budget, int sizeMiB) {
        return new Thread(() -> {
            int bytes = sizeMiB * MIB;
            try {
                budget.run(bytes, () -> {
                    byte[] buffer = new byte[bytes];
                    buffer[0] = 42;
                    System.out.println("Using " + buffer.length / MIB + " MiB");
                });
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }, "buffer-" + sizeMiB);
    }

    public static void main(String[] args) throws InterruptedException {
        BufferBudget budget = new BufferBudget();
        Thread worker1 = bufferWorker(budget, 60);
        Thread worker2 = bufferWorker(budget, 50);

        worker1.start();
        worker2.start();
        worker1.join();
        worker2.join();
    }
}
```

The threads need 110 MiB combined, so their callbacks cannot overlap under the 100 MiB budget. They reserve before allocating and finish using their buffers before the permits are returned. Actual heap reclamation is up to the garbage collector.

If three operations each need 30 MiB, they can run together under a 100 MiB budget. A 20 MiB operation waits until enough permits return. Round each request up to a whole unit so the limit stays conservative. Requests can acquire a different number of permits, so decide whether queue fairness matters if large requests keep waiting behind smaller work. Fairness can also leave capacity idle while the first request waits for enough units.

## Pool Reusable Objects

Use a bounded blocking queue when callers need the actual objects. Preload it with one entry per resource. Borrow with a timed `poll()` and return the same object once, even if the operation fails.

```java
import java.util.List;
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.BlockingQueue;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.TimeoutException;
import java.util.function.Function;

class ResourcePool<T> {
    private final BlockingQueue<T> idle;

    ResourcePool(List<T> resources) {
        idle = new ArrayBlockingQueue<>(resources.size());
        idle.addAll(resources);
    }

    <R> R withResource(Function<T, R> work)
            throws InterruptedException, TimeoutException {
        T resource = idle.poll(100, TimeUnit.MILLISECONDS);
        if (resource == null) {
            throw new TimeoutException("No resource became available");
        }
        try {
            return work.apply(resource);
        } finally {
            idle.add(resource);
        }
    }

    private static Thread borrower(ResourcePool<StringBuilder> pool, String name) {
        return new Thread(() -> {
            try {
                String text = pool.withResource(builder -> {
                    try {
                        return builder.append("Hello, ").append(name).toString();
                    } finally {
                        builder.setLength(0); // Reset before returning to the pool.
                    }
                });
                System.out.println(text);
            } catch (TimeoutException e) {
                System.out.println(name + " timed out waiting for the resource");
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }, name);
    }

    public static void main(String[] args) throws InterruptedException {
        ResourcePool<StringBuilder> pool = new ResourcePool<>(List.of(new StringBuilder()));
        Thread ada = borrower(pool, "Ada");
        Thread ben = borrower(pool, "Ben");

        ada.start();
        ben.start();
        ada.join();
        ben.join();
    }
}
```

The threads share a pool with one mutable builder. One uses it at a time, and each successful borrower gets its own resulting string. The builder stands in for an expensive object such as a database connection.

Supply a nonempty list of distinct, non-null resources. Borrowers should finish using the object before returning from the callback. This example assumes resources can be reused after each call. A database pool also needs to reset session state and close resources at shutdown.

- **At startup**, eager creation makes the pool immediately ready after initialization. Lazy creation keeps startup lighter, adds work on early requests, and needs coordination so concurrent borrowers cannot create too many objects.
- **When all resources are busy**, use a timeout on paths that have a response deadline. Choose how to report exhaustion.
- **When a resource is invalid**, discard it and replace it without exceeding pool capacity. For example, a database connection can go stale while idle.
- **When specific objects matter**, pool the actual objects. Four GPU contexts or ten database connections are resources to lend out. A semaphore on its own only tracks how many are available.
- **When fairness matters**, construct an `ArrayBlockingQueue` with its fairness flag set to `true`. This orders access for waiting threads and can reduce throughput.

## Keep Resources Busy

- **Batching** spreads setup costs over several items, such as writing 100 rows with one connection checkout. Waiting to fill a batch can add latency.
- **Work stealing** lets an idle worker take tasks from another worker's queue. Java's `ForkJoinPool` uses this for eligible tasks.
- **Adaptive sizing** adjusts a pool within configured bounds as demand changes. Keep the maximum consistent with the capacity of the underlying service.

[Semaphore API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/Semaphore.html) · [ArrayBlockingQueue API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ArrayBlockingQueue.html) · [ForkJoinPool API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ForkJoinPool.html)
