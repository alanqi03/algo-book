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
    private static final Runnable STOP = () -> {};
    private final BlockingQueue<Runnable> pending;

    TaskQueue(int capacity) {
        pending = new ArrayBlockingQueue<>(capacity);
    }

    boolean submit(Runnable task) throws InterruptedException {
        return pending.offer(task, 100, TimeUnit.MILLISECONDS);
    }

    void finishWorker() throws InterruptedException {
        pending.put(STOP);
    }

    void runWorker() {
        try {
            while (!Thread.currentThread().isInterrupted()) {
                Runnable task = pending.take();
                if (task == STOP) {
                    return;
                }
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

    public static void main(String[] args) throws InterruptedException {
        TaskQueue queue = new TaskQueue(100);
        Thread worker = new Thread(queue::runWorker, "worker");
        Thread producer = new Thread(() -> {
            try {
                boolean queued = queue.submit(() ->
                    System.out.println("Processed by " + Thread.currentThread().getName()));
                System.out.println("Accepted: " + queued);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }, "producer");

        worker.start();
        producer.start();
        producer.join();
        queue.finishWorker(); // All submitted tasks are ahead of this message.
        worker.join();
    }
}
```

The producer submits a job and the worker runs it. The main thread waits for the producer to finish before sending the worker a stop message. If `submit()` returns `false`, the caller can reject the request, or drop and record the event for a workload where some loss is acceptable. To estimate a burst buffer, multiply the excess arrival rate by the burst duration. If 150 tasks arrive per second and workers finish 100 per second, a two-second burst adds about 100 tasks to the backlog.

For shutdown, stop accepting new tasks first. Interrupt idle workers to wake them from `take()`. To drain the queue before stopping, send one explicit shutdown message per worker after the last task, or use an `ExecutorService` with graceful shutdown. A running task must cooperate with interrupts for interruption to stop it promptly.

## Process Requests in the Background

Do the work needed for the response on the request thread. Submit the rest to a worker. In this example, the caller has already saved the new account and uses the return value to decide what to report about the email. Save this example as `WelcomeEmails.java` next to `TaskQueue.java`.

```java
import java.util.function.Consumer;

class WelcomeEmails {
    private final TaskQueue tasks;
    private final Consumer<String> sendEmail;

    WelcomeEmails(TaskQueue tasks, Consumer<String> sendEmail) {
        this.tasks = tasks;
        this.sendEmail = sendEmail;
    }

    boolean schedule(String recipient) throws InterruptedException {
        return tasks.submit(() -> sendEmail.accept(recipient));
    }

    public static void main(String[] args) throws InterruptedException {
        TaskQueue queue = new TaskQueue(100);
        WelcomeEmails emails = new WelcomeEmails(queue, recipient ->
            System.out.println(Thread.currentThread().getName() + " sends email to " + recipient));
        Thread worker = new Thread(queue::runWorker, "email-worker");
        Thread request = new Thread(() -> {
            try {
                boolean accepted = emails.schedule("ada@example.com");
                System.out.println("Request response, email queued: " + accepted);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }, "signup-request");

        worker.start();
        request.start();
        request.join();
        queue.finishWorker();
        worker.join();
    }
}
```

The request can return after the queue accepts the job. A worker calls `sendEmail` later. If submission fails, the account already exists and the caller needs a separate policy for the email. If creating the account must also reliably schedule an email, save an outbox entry in the same database transaction and let a background worker deliver it.

## Handle Bursty Traffic

For a purchase API, a timed offer gives a short burst room to pass while bounding the time spent waiting to enqueue. This example returns HTTP status codes for the request handler to send. A `202` means accepted for processing. Save it as `TicketRequests.java` next to `TaskQueue.java`.

```java
import java.util.concurrent.CountDownLatch;

class TicketRequests {
    private final TaskQueue tasks;

    TicketRequests(TaskQueue tasks) {
        this.tasks = tasks;
    }

    int acceptPurchase(Runnable purchase) throws InterruptedException {
        return tasks.submit(purchase) ? 202 : 503;
    }

    public static void main(String[] args) throws InterruptedException {
        TaskQueue queue = new TaskQueue(1);
        TicketRequests tickets = new TicketRequests(queue);
        CountDownLatch workerBusy = new CountDownLatch(1);
        CountDownLatch releaseWorker = new CountDownLatch(1);

        Thread worker = new Thread(queue::runWorker, "purchase-worker");
        Thread request = new Thread(() -> {
            try {
                System.out.println(tickets.acceptPurchase(
                    () -> System.out.println("Processed queued purchase"))); // 202
                System.out.println(tickets.acceptPurchase(
                    () -> System.out.println("Processed extra purchase"))); // 503
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }, "purchase-request");

        queue.submit(() -> {
            workerBusy.countDown();
            try {
                releaseWorker.await(); // Simulate a purchase still in progress.
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });
        worker.start();
        try {
            workerBusy.await();
            request.start();
            request.join();
        } finally {
            releaseWorker.countDown();
            queue.finishWorker();
            worker.join();
        }
    }
}
```

The latches let the example control timing without relying on a sleep. One purchase holds the worker busy, the first new request fills the only queue slot, and the next request times out. Once the request thread finishes, the main thread releases the worker so it can drain the queue.

If arrivals stay above worker throughput, any finite queue eventually fills. A larger buffer absorbs a longer burst and raises the maximum waiting time. Size it for the amount of work and delay the application can tolerate. For optional analytics events, immediate `offer()` with a dropped-event counter can be a better fit.

## Actor Model

An actor owns its state and has a **mailbox**. Other actors send it messages, and it processes them one at a time. For example, a chat room actor can own its member list and process join, leave, and message events in sequence. Different rooms can make progress concurrently.

Start one worker on `run()` per room in this example. The room's member set belongs to that worker, and messages carry immutable values. Return `false` when the bounded mailbox is full so the sender can decide whether to retry or reject the message.

```java
import java.util.HashSet;
import java.util.Set;
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.BlockingQueue;

class ChatRoom {
    enum Action { JOIN, LEAVE, STOP }
    record Message(Action action, String member) {}

    private final BlockingQueue<Message> mailbox = new ArrayBlockingQueue<>(64);

    boolean send(Message message) {
        return mailbox.offer(message);
    }

    void finish() throws InterruptedException {
        mailbox.put(new Message(Action.STOP, ""));
    }

    void run() {
        Set<String> members = new HashSet<>();
        try {
            while (!Thread.currentThread().isInterrupted()) {
                Message message = mailbox.take();
                if (message.action() == Action.STOP) {
                    return;
                }
                switch (message.action()) {
                    case JOIN -> members.add(message.member());
                    case LEAVE -> members.remove(message.member());
                }
                System.out.println("Room size: " + members.size());
            }
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }

    public static void main(String[] args) throws InterruptedException {
        ChatRoom room = new ChatRoom();
        Thread actor = new Thread(room::run, "chat-room");
        Thread ada = new Thread(() -> room.send(new Message(Action.JOIN, "Ada")));
        Thread ben = new Thread(() -> room.send(new Message(Action.JOIN, "Ben")));

        actor.start();
        ada.start();
        ben.start();
        ada.join();
        ben.join();
        room.finish();
        actor.join(); // Prints room sizes 1 and 2 before stopping.
    }
}
```

The two sender threads only touch the mailbox. The actor thread owns the member set and drains both join messages before reaching the stop message. A framework can schedule many actors across a smaller worker pool and can support remote actors, which introduces delivery and failure questions. For debugging, record message IDs and the handling order. Messages sent concurrently by different senders may arrive in either order.

Use a worker queue when tasks can run independently, and consider actors when messages should update the same entity's state one at a time.

[BlockingQueue API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/BlockingQueue.html) · [ExecutorService API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ExecutorService.html)
