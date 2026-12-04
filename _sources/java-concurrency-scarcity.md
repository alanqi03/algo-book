# Scarcity

Scarcity means several tasks are competing for a limited resource. Decide what the capacity measures and what callers should do when it runs out. An API might allow five requests in flight, a memory budget might cap the total bytes in use, and a pool might contain ten reusable database connections.

## Limit Simultaneous Operations

Use a semaphore with one permit per operation. Acquire the permit before work starts and release it in `finally` after the work finishes.

```java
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
}
```

If a caller needs a deadline, use `tryAcquire(timeout, unit)` and handle `false`. Release only after a successful acquisition. This limits simultaneous requests. A requests-per-second limit also needs to account for time.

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
}
```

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
}
```

Supply a nonempty list of distinct, non-null resources. Borrowers should finish using the object before returning from the callback. The example assumes resources can be reused after each call. A database pool also needs to reset session state, validate or replace stale connections, and close resources at shutdown. Eager creation shifts setup work to startup. Lazy creation keeps startup lighter and requires careful coordination to enforce the capacity. A fair queue can serve waiting threads in order, with a possible throughput cost.

## Keep Resources Busy

- **Batching** spreads setup costs over several items, such as writing 100 rows with one connection checkout. Waiting to fill a batch can add latency.
- **Work stealing** lets an idle worker take tasks from another worker's queue. Java's `ForkJoinPool` uses this for eligible tasks.
- **Adaptive sizing** adjusts a pool within configured bounds as demand changes. Keep the maximum consistent with the capacity of the underlying service.

[Semaphore API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/Semaphore.html) · [ArrayBlockingQueue API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ArrayBlockingQueue.html) · [ForkJoinPool API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ForkJoinPool.html)
