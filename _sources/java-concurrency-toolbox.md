# Java Concurrency Toolbox

Use the simplest tool that protects the rule you care about.

| Tool | What it does | Reach for it when |
|---|---|---|
| `AtomicInteger`, `AtomicBoolean` | Update one value atomically | Increment a counter or flip a flag conditionally. |
| `synchronized`, `ReentrantLock` | Give one thread exclusive access | Several steps must happen together. |
| `ReentrantReadWriteLock` | Share read access and give writes exclusive access | Reads dominate and measurements show readers are contending for a lock. |
| `Semaphore` | Count available permits | Limit simultaneous work or the total units in use. |
| `BlockingQueue` | Wait for items or free space | Hand work to another thread or lend reusable objects. |
| `Condition`, `wait()` / `notifyAll()` | Wait until a rule about shared state holds | The waiting rule needs more than a queue or permit count. |
| `ExecutorService`, `Future` | Run tasks and track their results | Manage background work and worker shutdown. |

## Atomics and Locks

An atomic counter can do a read, increment, and write as one operation. A lock can protect a whole series of changes. With `synchronized`, use the same monitor for every access to the state you protect. An instance synchronized method locks `this`. A static synchronized method locks the class object.

```java
import java.util.concurrent.atomic.AtomicInteger;
import java.util.concurrent.locks.ReentrantLock;

class Counters {
    private final AtomicInteger requests = new AtomicInteger();
    private final ReentrantLock lock = new ReentrantLock();
    private int successes;
    private int failures;

    int nextRequestNumber() {
        return requests.incrementAndGet();
    }

    void recordResult(boolean succeeded) {
        lock.lock();
        try {
            if (succeeded) {
                successes++;
            } else {
                failures++;
            }
        } finally {
            lock.unlock();
        }
    }

    int[] resultsSnapshot() {
        lock.lock();
        try {
            return new int[] {successes, failures};
        } finally {
            lock.unlock();
        }
    }
}
```

`volatile` makes reads and writes of a field visible across threads. An increment such as `count++` still has separate read and write steps. Use an atomic increment or lock for that operation.

## Wait for a Condition

Check the condition while holding its lock. Waiting releases the lock so another thread can change the state. Once awakened, the thread reacquires the lock and checks the condition again. Use `while` because a wakeup can happen before the condition holds or after another thread has changed the state again.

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

With a `ReentrantLock`, use `lock.newCondition()`, `await()`, and `signalAll()` for the same pattern. Blocking operations may throw `InterruptedException`. Let it propagate when possible. If a worker catches it to exit its loop, restore the interrupt with `Thread.currentThread().interrupt()` before returning.

[Java concurrency package](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/package-summary.html) · [Condition API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/locks/Condition.html)
