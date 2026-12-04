# Concurrency with Java

Concurrent programs let multiple tasks make progress during the same period. Tasks can take turns on one processor or run in parallel on several. The interview question is often about what must happen when those tasks share data, hand off work, or compete for limited resources.

| Problem type | Question to ask | Starting point |
|---|---|---|
| Correctness | What rule must hold when threads read or update shared state? | Protect the entire operation with a lock or an atomic update. |
| Coordination | How does one thread hand work to another, and what happens when work backs up? | Use a bounded blocking queue. |
| Scarcity | What do we have a limited amount of, and how do we return it? | Use a semaphore for permits or a pool for reusable objects. |

Start with the Java syntax review, then use the toolbox to match each problem to a primitive. A real system can have all three problems. In a database connection pool, for example, the number of connections is scarce, waiting callers need coordination, and each connection must be lent to only one caller at a time.

The examples in Correctness, Coordination, and Scarcity include a `main()` method that creates threads and calls the helpers. Save a snippet under its class name. For example, save `TicketBooking.java`, run `javac TicketBooking.java`, then run `java TicketBooking`. For the two Coordination examples that use `TaskQueue`, compile `TaskQueue.java` alongside `WelcomeEmails.java` or `TicketRequests.java`.
