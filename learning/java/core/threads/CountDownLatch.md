# Interview Handbook: `CountDownLatch`

## What is `CountDownLatch`?

`CountDownLatch` is a Java concurrency utility that lets one or more threads **wait until a set of operations has completed**.

It starts with a count:

- Calling `countDown()` reduces the count by one.
- Calling `await()` blocks until the count reaches zero.
- Once it reaches zero, waiting threads are released.
- It cannot be reset or reused. Create a new latch for another cycle.

It is in `java.util.concurrent`.

---

## Real-life example: Start a report after all data is loaded

Imagine a report needs data from three independent sources. Each task loads one source and counts down when finished. The report thread waits until all three tasks complete.

```java
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.TimeUnit;

public class CountDownLatchExample {

    public static void main(String[] args) throws InterruptedException {
        int sourceCount = 3;

        CountDownLatch latch = new CountDownLatch(sourceCount);
        ExecutorService executor = Executors.newFixedThreadPool(sourceCount);

        for (int source = 1; source <= sourceCount; source++) {
            int sourceId = source;

            executor.submit(() -> {
                try {
                    loadData(sourceId);
                } finally {
                    // Always signal completion, even if loading fails.
                    latch.countDown();
                }
            });
        }

        System.out.println("Waiting for all data sources...");

        boolean completed = latch.await(5, TimeUnit.SECONDS);

        if (completed) {
            System.out.println("All sources finished. Generate the report.");
        } else {
            System.out.println("Timed out. Some sources are still running.");
        }

        executor.shutdown();
    }

    private static void loadData(int sourceId) {
        try {
            int delay = sourceId * 700;
            Thread.sleep(delay);
            System.out.println("Source " + sourceId + " loaded by "
                    + Thread.currentThread().getName());
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            System.out.println("Source " + sourceId + " was interrupted.");
        }
    }
}
```

The `finally` block is important: without it, an exception could prevent `countDown()` from running, leaving the waiting thread blocked until timeout—or forever if it uses `await()` without a timeout.

---

## How the example works

1. `new CountDownLatch(3)` sets the initial count to three.
2. Three worker tasks start through the executor.
3. Each task loads data and calls `countDown()` when it finishes.
4. The main thread calls `await()`.
5. After the third `countDown()`, the latch opens and the main thread continues.

The order in which the worker tasks finish is not guaranteed.

---

## `await()` options

Wait indefinitely:

```java
latch.await();
```

Wait for a limited time:

```java
boolean completed = latch.await(5, TimeUnit.SECONDS);
```

The timed form returns `true` if the count reached zero in time, or `false` if the wait timed out.

Both forms can throw `InterruptedException`. Handle it or declare it, and preserve interruption when catching it:

```java
try {
    latch.await();
} catch (InterruptedException e) {
    Thread.currentThread().interrupt();
    // Stop or clean up according to the application's needs.
}
```

---

## Common use cases

- Waiting for several startup tasks before accepting traffic.
- Waiting for parallel data loads before combining results.
- Coordinating tests that need several threads to reach a point before continuing.
- Waiting for a group of tasks to finish before proceeding.

---

## `CountDownLatch` vs `CyclicBarrier`

| `CountDownLatch` | `CyclicBarrier` |
|---|---|
| One or more threads wait for a count to reach zero. | A fixed group of threads waits for each other at a shared point. |
| The count moves down to zero. | Threads meet at the barrier, then it can be reused. |
| Cannot be reset. | Reusable after the barrier trips. |
| Useful when tasks signal completion to a coordinator. | Useful when peer threads must proceed in phases together. |

---

## Interview points

- `CountDownLatch` is a one-shot synchronization aid.
- The count is initialized once and decreases with `countDown()`.
- `await()` blocks until the count reaches zero or a timeout occurs.
- Multiple threads can call `await()` on the same latch.
- Put `countDown()` in `finally` when it represents task completion.
- It coordinates waiting; it does not itself execute tasks or manage a thread pool.
- Use `ExecutorService` to run tasks and the latch to coordinate them.

### Interview-ready answer

> “`CountDownLatch` lets threads wait for a number of events to complete. I initialize it with the number of tasks, have each task call `countDown()` when it finishes, and have the coordinating thread call `await()`. When the count reaches zero, the waiting thread continues. It’s useful for things like waiting for parallel data loads or application startup tasks. It’s one-shot, so for a reusable multi-phase coordination point I’d consider `CyclicBarrier` instead.”