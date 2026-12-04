# Coordination

Coordination is about timing and handoffs. In a producer-consumer design, producers submit work and consumers process it. Consumers should sleep while there is no work. When producers get ahead, the handoff needs **backpressure**, a way to slow or reject new work before the backlog grows without bound.

## Bounded Blocking Queues

`BlockingQueue.take()` waits for work. A bounded queue also gives producers a choice when it fills.

| Producer call | What happens when the queue is full |
|---|---|
| `put(task)` | Wait for room. |
| `offer(task, timeout, unit)` | Wait up to the timeout, then return `false`. |
| `offer(task)` | Return `false` immediately. |

For example, a signup handler can enqueue a welcome email to send in the background. A ticket service can use the same pattern to absorb a short burst and reject work once its queue is full. A successful submission means the task was accepted into the queue. An in-memory queue loses pending work if the process stops, so use durable storage when accepted work must survive a restart.

```java
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.BlockingQueue;
import java.util.concurrent.TimeUnit;

class TaskQueue {
    private final BlockingQueue<Runnable> pending = new ArrayBlockingQueue<>(100);

    boolean submit(Runnable task) throws InterruptedException {
        return pending.offer(task, 100, TimeUnit.MILLISECONDS);
    }

    void runWorker() {
        try {
            while (!Thread.currentThread().isInterrupted()) {
                Runnable task = pending.take();
                try {
                    task.run();
                } catch (RuntimeException e) {
                    System.err.println("Task failed: " + e);
                }
            }
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }
}
```

The caller starts and owns the workers, for example with `new Thread(queue::runWorker)`. If `submit()` returns `false`, the caller can reject the request, or drop and record the event for a workload where some loss is acceptable. To estimate a burst buffer, multiply the excess arrival rate by the burst duration. If 150 tasks arrive per second and workers finish 100 per second, a two-second burst adds about 100 tasks to the backlog.

For shutdown, stop accepting new tasks first. Interrupt idle workers to wake them from `take()`. To drain the queue before stopping, send one explicit shutdown message per worker after the last task, or use an `ExecutorService` with graceful shutdown. A running task must cooperate with interrupts for interruption to stop it promptly.

## Actor Model

An actor owns its state and has a **mailbox**. Other actors send it messages, and it processes them one at a time. For example, a chat room actor can own its member list and process join, leave, and message events in sequence. Different rooms can make progress concurrently.

A bounded queue and a single consumer per mailbox illustrate the idea. Choose a policy for a full mailbox, avoid sharing mutable message contents, and decide what ordering the application needs. Messages sent concurrently by different senders may reach a mailbox in either order. Use a worker queue when tasks can run independently, and consider actors when a series of messages needs to update the same entity's state.

[BlockingQueue API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/BlockingQueue.html) · [ExecutorService API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ExecutorService.html)
