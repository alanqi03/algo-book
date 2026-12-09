# Java Concurrency Toolbox

Use the simplest tool that protects the rule you care about.

A `Runnable` describes work a thread can do. `start()` schedules a new thread to run it, and `join()` waits for that thread to finish. Calling `run()` directly executes the work on the current thread.

```java
class StartWorker {
    static void runExample() throws InterruptedException {
        Thread worker = new Thread(() -> System.out.println("Processing an order"));
        worker.start();
        worker.join();
    }
}
```

| Tool | What it does | Reach for it when |
|---|---|---|
| `AtomicInteger`, `AtomicBoolean` | Update one value atomically | Increment a counter or flip a flag conditionally. |
| `synchronized`, `ReentrantLock` | Give one thread exclusive access | Several steps must happen together. |
| `ReentrantReadWriteLock` | Share read access and give writes exclusive access | Reads dominate and measurements show readers are contending for a lock. |
| `Semaphore` | Count available permits | Limit simultaneous work or the total units in use. |
| `BlockingQueue` | Wait for items or free space | Hand work to another thread or lend reusable objects. |
| `Condition`, `wait()` / `notifyAll()` | Wait until a rule about shared state holds | The waiting rule needs more than a queue or permit count. |
| `ExecutorService`, `Future` | Run tasks and track their results | Manage background work and worker shutdown. |
| `FutureTask` | Wrap work and expose its eventual result | Hand a task to a thread as a `Runnable` and still get a result back. |
| `CompletableFuture` | Connect steps that run as results become available | Transform a result, start the next async step, or combine independent results. |

## AtomicInteger and AtomicBoolean

Think of two cashiers taking the next ticket number. If both read 41 and both write 42, they hand out the same number. An atomic increment reads and updates the counter as one operation. An atomic flag can also let exactly one thread claim an action.

```java
import java.util.concurrent.atomic.AtomicBoolean;
import java.util.concurrent.atomic.AtomicInteger;

class TicketNumbers {
    private final AtomicInteger next = new AtomicInteger(1);
    private final AtomicBoolean closed = new AtomicBoolean(false);

    int takeNumber() {
        return next.getAndIncrement(); // Returns the old value, then increments.
    }

    boolean closeOnce() {
        return closed.compareAndSet(false, true); // Exactly one caller gets true.
    }
}
```

`incrementAndGet()` returns the new value. `compareAndSet(expected, update)` writes only if the current value matches the expected value. Each call protects one value. If taking a number must also check whether the desk is closed as part of the same operation, protect that combined operation with one lock.

## Mutex with synchronized

A mutex is like a key to a room. A thread can enter a synchronized block only when it holds the monitor for that object. Keep the entire check and update inside the block, and use the same monitor for every access to the shared value.

```java
class Inventory {
    private final Object lock = new Object();
    private int remaining = 2;

    boolean reserveOne() {
        synchronized (lock) {
            if (remaining == 0) {
                return false;
            }
            remaining--;
            return true;
        }
    }
}
```

Java releases the monitor when execution leaves the block, even if it throws. An instance `synchronized` method locks `this`. A `static synchronized` method locks the class object. Use a private monitor when you want to keep control over who can acquire it.

## ReentrantLock

Use an explicit lock when you need features such as a timed attempt or interruptible acquisition. *Reentrant* means the thread that already owns the lock can acquire it again. It must release it once for each successful acquisition.

```java
import java.util.concurrent.TimeUnit;
import java.util.concurrent.locks.ReentrantLock;

class Meter {
    private final ReentrantLock lock = new ReentrantLock();
    private int total;

    boolean tryRecord(int amount) throws InterruptedException {
        if (!lock.tryLock(50, TimeUnit.MILLISECONDS)) {
            return false;
        }
        try {
            total += amount;
            return true;
        } finally {
            lock.unlock();
        }
    }
}
```

## ReentrantReadWriteLock

Imagine a shared notice board. Many people can read it at once, but a writer needs exclusive access until the board is updated. Try this for a measured read-heavy bottleneck where concurrent readers can save enough time to justify the extra lock bookkeeping.

```java
import java.util.concurrent.locks.ReentrantReadWriteLock;

class NoticeBoard {
    private final ReentrantReadWriteLock lock = new ReentrantReadWriteLock();
    private String notice = "";

    String read() {
        lock.readLock().lock();
        try {
            return notice;
        } finally {
            lock.readLock().unlock();
        }
    }

    void replace(String nextNotice) {
        lock.writeLock().lock();
        try {
            notice = nextNotice;
        } finally {
            lock.writeLock().unlock();
        }
    }
}
```

Treat updates as writes from the start. Trying to acquire the write lock while still holding a read lock can leave you waiting on your own read lock.

## Semaphore

A semaphore is a bucket of permits. If there are two permits, two operations can run at once. A third waits until one comes back. Put `acquire()` before the `try` so an interrupted acquisition cannot accidentally release a permit it never got.

```java
import java.util.concurrent.Semaphore;

class UploadSlots {
    private final Semaphore slots = new Semaphore(2);

    void upload(Runnable action) throws InterruptedException {
        slots.acquire();
        try {
            action.run();
        } finally {
            slots.release();
        }
    }
}
```

## BlockingQueue

A blocking queue is a handoff line. If it is empty, the consumer waits for an item. If a bounded queue is full, a producer using `put()` waits for a free spot. This slows producers down when workers cannot keep up.

```java
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.BlockingQueue;

class WorkHandoff {
    private final BlockingQueue<Runnable> jobs = new ArrayBlockingQueue<>(10);

    void send(Runnable job) throws InterruptedException {
        jobs.put(job);
    }

    void processNext() throws InterruptedException {
        Runnable job = jobs.take();
        job.run();
    }
}
```

## Condition Variables

When work must wait for a rule such as “startup has completed,” check the rule under a lock. Waiting temporarily gives up that lock so another thread can change the state. After waking and reacquiring the lock, check the rule again in a `while` loop. A wakeup may happen even though the rule is still false.

```java
class ReadySignal {
    private final Object lock = new Object();
    private boolean ready;

    void awaitReady() throws InterruptedException {
        synchronized (lock) {
            while (!ready) {
                lock.wait();
            }
        }
    }

    void markReady() {
        synchronized (lock) {
            ready = true;
            lock.notifyAll();
        }
    }
}
```

The explicit version uses a `Condition` tied to a `ReentrantLock`. You can give different rules different conditions, such as `notEmpty` and `notFull`.

```java
import java.util.concurrent.locks.Condition;
import java.util.concurrent.locks.ReentrantLock;

class StartGate {
    private final ReentrantLock lock = new ReentrantLock();
    private final Condition opened = lock.newCondition();
    private boolean open;

    void awaitOpen() throws InterruptedException {
        lock.lockInterruptibly();
        try {
            while (!open) {
                opened.await();
            }
        } finally {
            lock.unlock();
        }
    }

    void open() {
        lock.lock();
        try {
            open = true;
            opened.signalAll();
        } finally {
            lock.unlock();
        }
    }
}
```

Blocking operations may throw `InterruptedException`. Propagate it when possible. If a worker catches it to exit, restore the interrupt with `Thread.currentThread().interrupt()` before returning.

## volatile

Use `volatile` for a flag one thread writes and others read. The reader sees updates to the flag without taking a lock. It works here because setting a flag is one write. An expression like `count++` still has separate read and write steps.

```java
class StopFlag {
    private volatile boolean stopped;

    void requestStop() {
        stopped = true;
    }

    boolean shouldStop() {
        return stopped;
    }
}
```

Check the flag between work items. If a worker is blocked in `take()`, changing the flag alone will leave it waiting. Interrupt the worker or send a shutdown message.

## ExecutorService and Future

An executor owns the workers. You submit a task and keep a `Future` as a handle to its result. `get()` waits for the result and reports task exceptions through `ExecutionException`. The try-with-resources block below closes the executor on Java 21 and waits for submitted work to finish.

```java
import java.util.concurrent.ExecutionException;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;

class BackgroundCalculation {
    static int calculate() throws InterruptedException, ExecutionException {
        try (ExecutorService workers = Executors.newFixedThreadPool(2)) {
            Future<Integer> result = workers.submit(() -> 6 * 7);
            return result.get();
        }
    }
}
```

`newFixedThreadPool()` limits the number of workers and uses an unbounded work queue. For overload protection, use a bounded queue and a rejection policy.

## FutureTask

A `FutureTask<V>` is both the work to run and the handle you use to get its result. Think of it as a job with a claim ticket attached. The worker runs the job, and the caller can use the same object to collect the result later.

Creating the task just wraps the work. Start a thread with it or pass it to an executor with `execute(task)`. Calling `task.run()` directly runs it on the current thread.

```java
import java.util.concurrent.ExecutionException;
import java.util.concurrent.FutureTask;

class FutureTaskExample {
    public static void main(String[] args)
            throws InterruptedException, ExecutionException {
        FutureTask<Integer> countItems = new FutureTask<>(() -> 6 * 7);
        Thread worker = new Thread(countItems, "inventory-worker");
        worker.start();

        System.out.println("Checking inventory...");
        System.out.println("Total items: " + countItems.get()); // 42
    }
}
```

`get()` waits if the result is still pending and throws `ExecutionException` if the work failed. A completed task is finished for good in normal use, so create a new one for another run. Use `FutureTask` when you need to hand work to a `Thread` or `Executor.execute()` yourself. If you already use `ExecutorService.submit()`, its returned `Future` is usually enough. [FutureTask API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/FutureTask.html)

## CompletableFuture

A `CompletableFuture<V>` also represents a result that may arrive later. You can tell it what to do when the result arrives. Instead of waiting after each step, connect the steps first and wait at the end only if the caller needs the final answer right away.

- **`supplyAsync()`** starts work that returns a value.
- **`thenApply()`** transforms the value, like turning a number into a display string.
- **`thenCompose()`** starts a second async operation that depends on the first result and gives you one future for the final result.
- **`thenCombine()`** uses the results of two futures when both are ready.
- **`exceptionally()`** supplies a fallback if an earlier step fails.

Here, fetching the price and shipping fee are independent jobs. Start both before waiting for either.

```java
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

class CompletableFutureExample {
    public static void main(String[] args) {
        try (ExecutorService workers = Executors.newFixedThreadPool(2)) {
            var price = CompletableFuture.supplyAsync(() -> 25, workers);
            var shipping = CompletableFuture.supplyAsync(() -> 5, workers);

            var summary = price.thenCombine(shipping, Integer::sum)
                .thenApply(total -> "Order total: $" + total);

            System.out.println(summary.join()); // Order total: $30
        }
    }
}
```

The example passes an executor explicitly. `supplyAsync()` normally uses the common pool when you omit it. A step such as `thenApply()` may run on the thread that completes the previous step. Use `thenApplyAsync(fn, workers)` to schedule it through a chosen executor. `join()` waits and wraps a failed computation in an unchecked `CompletionException`. [CompletableFuture API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CompletableFuture.html)

[Java concurrency package](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/package-summary.html) · [Condition API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/locks/Condition.html)
