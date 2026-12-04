# Correctness

Start by stating the **invariant**, the rule that must stay true. For seat booking, each seat has at most one owner. For a connection pool, only one borrower can hold a connection at a time.

- **Check-then-act.** Two threads both see a free seat before either books it. They can both report success unless the check and update happen together.
- **Read-modify-write.** Two threads both read a counter at `5`, then each writes `6`. One increment is lost.

| Step | Thread A | Thread B |
|---|---|---|
| 1 | Checks seat 12A and sees it is free | |
| 2 | | Checks seat 12A and sees it is free |
| 3 | Assigns the seat to Ada | |
| 4 | | Assigns the same seat to Ben |

Both callers can report success even if the map ends up with only Ben. To check a solution in an interview, walk through that interleaving again and identify the first point where the second thread must wait or where its update must fail.

## Coarse-Grained Locking

Start with one lock around the entire operation when the critical section is short. Every method that accesses the protected map uses the same lock.

```java
import java.util.HashMap;
import java.util.Map;

class TicketBooking {
    private final Object lock = new Object();
    private final Map<String, String> owners = new HashMap<>();

    boolean book(String seat, String visitor) {
        synchronized (lock) {
            if (owners.containsKey(seat)) {
                return false;
            }
            owners.put(seat, visitor);
            return true;
        }
    }

    String ownerOf(String seat) {
        synchronized (lock) {
            return owners.get(seat);
        }
    }

    public static void main(String[] args) throws InterruptedException {
        TicketBooking booking = new TicketBooking();
        Thread ada = new Thread(() -> System.out.println("Ada: " + booking.book("12A", "Ada")));
        Thread ben = new Thread(() -> System.out.println("Ben: " + booking.book("12A", "Ben")));

        ada.start();
        ben.start();
        ada.join();
        ben.join();
        System.out.println("Owner: " + booking.ownerOf("12A"));
    }
}
```

Both threads share the same booking object and compete for 12A. Exactly one booking succeeds. The two `join()` calls let the main thread print the final owner after both attempts finish.

One lock also serializes bookings for different seats. If the invariant is only about a single key, `ConcurrentHashMap.putIfAbsent(seat, visitor)` can combine the check and insert atomically. A sequence of separate operations on a concurrent map still needs coordination if it must act as one operation.

## Read-Write and Fine-Grained Locks

A read-write lock allows multiple readers at once and gives writers exclusive access. A shared cache with frequent reads and occasional updates is a candidate. Lock before reading or writing and unlock in `finally`.

```java
import java.util.HashMap;
import java.util.Map;
import java.util.concurrent.locks.ReentrantReadWriteLock;

class Cache {
    private final ReentrantReadWriteLock lock = new ReentrantReadWriteLock();
    private final Map<String, String> values = new HashMap<>();

    String get(String key) {
        lock.readLock().lock();
        try {
            return values.get(key);
        } finally {
            lock.readLock().unlock();
        }
    }

    void put(String key, String value) {
        lock.writeLock().lock();
        try {
            values.put(key, value);
        } finally {
            lock.writeLock().unlock();
        }
    }

    public static void main(String[] args) throws InterruptedException {
        Cache cache = new Cache();
        cache.put("status", "draft");

        Thread reader1 = new Thread(() -> System.out.println("Reader 1: " + cache.get("status")));
        Thread reader2 = new Thread(() -> System.out.println("Reader 2: " + cache.get("status")));
        Thread writer = new Thread(() -> cache.put("status", "ready"));

        reader1.start();
        reader2.start();
        writer.start();
        reader1.join();
        reader2.join();
        writer.join();
        System.out.println("Final status: " + cache.get("status")); // ready
    }
}
```

The readers may see either value depending on when the writer gets the lock. After the writer finishes, the final read sees `ready`.

Fine-grained locking protects independent parts of state with separate locks, such as one lock per seat. The lookup for a seat's lock must be thread-safe, and the backing store must support concurrent access to different seats. If a swap needs two seat locks, every thread should acquire them in the same order to avoid deadlock. If there can be arbitrarily many seats, fixed lock stripes bound the number of locks at the cost of some unrelated seats sharing one.

```java
import java.util.concurrent.ConcurrentHashMap;

class BookingBySeat {
    private final ConcurrentHashMap<String, Object> seatLocks = new ConcurrentHashMap<>();
    private final ConcurrentHashMap<String, String> owners = new ConcurrentHashMap<>();

    boolean book(String seat, String visitor) {
        Object lock = seatLocks.computeIfAbsent(seat, key -> new Object());
        synchronized (lock) {
            if (owners.containsKey(seat)) {
                return false;
            }
            owners.put(seat, visitor);
            return true;
        }
    }

    public static void main(String[] args) throws InterruptedException {
        BookingBySeat booking = new BookingBySeat();
        Thread ada = new Thread(() -> System.out.println("Ada: " + booking.book("12A", "Ada")));
        Thread ben = new Thread(() -> System.out.println("Ben: " + booking.book("12B", "Ben")));
        Thread chi = new Thread(() -> System.out.println("Chi: " + booking.book("12A", "Chi")));

        ada.start();
        ben.start();
        chi.start();
        ada.join();
        ben.join();
        chi.join();
    }
}
```

Ada booking 12A and Ben booking 12B can proceed together. Two callers booking 12A synchronize on the same object. This example assumes a fixed set of seats. Deleting a lock while a thread still holds or waits on it could let the next caller obtain a different lock for the same seat.

## Atomics and Thread Confinement

Use methods like `incrementAndGet()` for single-value updates. For a custom update, **compare-and-set (CAS)** writes the new value only if the old value still matches what you read. Retry if another thread changed it.

```java
import java.util.concurrent.atomic.AtomicInteger;

class PeakTracker {
    private final AtomicInteger peak = new AtomicInteger();

    void record(int current) {
        int observed = peak.get();
        while (current > observed) {
            if (peak.compareAndSet(observed, current)) {
                return;
            }
            observed = peak.get();
        }
    }

    public static void main(String[] args) throws InterruptedException {
        PeakTracker tracker = new PeakTracker();
        Thread worker1 = new Thread(() -> tracker.record(6));
        Thread worker2 = new Thread(() -> tracker.record(9));

        worker1.start();
        worker2.start();
        worker1.join();
        worker2.join();
        System.out.println(tracker.peak.get()); // 9
    }
}
```

**Thread confinement** gives each piece of mutable state one owner. For example, route all requests for a given seat to the same worker and let that worker update its own map. Partitioning works well when most operations touch one partition. A transfer across partitions still needs coordination.

## Choose a Strategy

- **Start with a single lock** when a check and update share an invariant. Keep unrelated I/O outside the critical section whenever the invariant allows it.
- **Try a read-write lock or narrower locks** when profiling shows lock contention and the workload has independent reads or updates.
- **Use an atomic operation** for a single shared value. A CAS loop can retry under contention, so keep its calculation short and free of side effects.
- **Use confinement** when the problem naturally splits by user, seat, order book, or another stable key. The actor example in [Coordination](java-concurrency-coordination.md) shows how to give state one owner.

[ConcurrentHashMap API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html) · [Java concurrency package](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/package-summary.html)
