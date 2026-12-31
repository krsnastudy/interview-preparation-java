# CyclicBarrier - Interview Handbook

| Field | Value |
|---|---|
| Topic | `java.util.concurrent.CyclicBarrier` |
| Scope | - |
| Level | Senior / Lead / Architect |
| Java and Spring versions | Java 11 (API unchanged in 17 and 21; verify against the JDK Javadoc). Spring Boot 2.7 / 3.x only appears in the testing example |
| Prerequisites | Threads, `ExecutorService`, `ReentrantLock` and `Condition`, `volatile` and happens-before, `InterruptedException` handling |
| Related topics | `CountDownLatch`, `Phaser`, `Semaphore`, `Exchanger`, `CompletableFuture`, fork/join, Spring Batch partitioning |
| Last reviewed | [date] |
| Tags | java, concurrency, synchronizer, barrier, cyclicbarrier, countdownlatch, phaser, multithreading |

A `CyclicBarrier` makes a fixed group of threads wait for each other at a common point, then releases them together, and it can be reused for the next round. Interviewers use it to check whether you know the difference between "wait for events" (`CountDownLatch`) and "wait for each other" (`CyclicBarrier`), and what happens when one party fails.

---

## 1. What is it?

**Definition:** A synchronization aid in `java.util.concurrent` (since Java 5) that lets a fixed number of threads (the *parties*) call `await()` and block until all parties have arrived. Then all are released, an optional *barrier action* runs once per round, and the barrier resets for reuse ("cyclic").

**Why it exists:** Some parallel algorithms work in phases. Every worker must finish phase 1 before any worker starts phase 2 (simulations, iterative computation, partitioned batch work). Hand-written `wait/notify` code for this is easy to get wrong.

**Problem it solves:** Safe, reusable, all-must-arrive coordination, with timeouts and a well-defined failure model.

| Characteristic | Detail |
|---|---|
| Party count | Fixed at construction (`parties > 0`); cannot be changed later |
| Reusable | Yes, automatically after each trip |
| Barrier action | Optional `Runnable`, run by the last thread to arrive, before anyone is released |
| `await()` result | Arrival index: `parties - 1` for the first thread to arrive, `0` for the last |
| Failure model | All-or-none: if one party is interrupted, times out, or the action throws, the barrier breaks for everyone |
| Scope | One JVM only |

**Real-life analogy:** A group trek with checkpoints. Nobody leaves checkpoint 1 until all hikers are there. The guide (barrier action) counts heads and hands out the map for the next stage. The same checkpoint rule applies at every stage. If one hiker gives up or gets lost, the guide cancels the trek for everybody (broken barrier).

**Key Takeaway:** `CountDownLatch` is "wait until N things happen". `CyclicBarrier` is "N threads wait for each other, again and again".

---

## 2. Why do we need it? (Why learn it)

| Aspect | Detail |
|---|---|
| Business problem | Phased parallel jobs, for example partition risk numbers (phase 1), aggregate them (phase 2), then run stress scenarios on the aggregate (phase 3) |
| Technical problem | Without a barrier, workers race ahead and read incomplete data from other partitions |
| Limits of the previous approach | `join()` waits for thread death, so threads cannot be reused for the next phase. `wait/notify` is error-prone (lost wake-ups, spurious wake-ups). `CountDownLatch` is single-use |
| Advantages | Correct memory visibility between phases, built-in reuse, timeouts, broken-state propagation, a hook for the aggregation step |
| Honest caveat | In everyday Spring Boot services it is rarely needed. Interviews ask about it far more often than production code uses it |

**Key Takeaway:** Learn it for the concepts it tests (phases, visibility, failure propagation), and reach for higher-level tools in production.

---

## 3. Internal Working

### How a trip happens (simplified from the JDK source; verify against your JDK)

State inside the barrier: one `ReentrantLock`, one `Condition` called `trip`, the final field `parties`, a counter `count` (starts at `parties`), the optional `barrierCommand`, and a `Generation` object holding a `broken` flag.

1. A thread calls `await()`. It takes the lock.
2. If the current generation is broken, it throws `BrokenBarrierException`. If the thread is interrupted, it breaks the barrier and throws `InterruptedException`.
3. It decrements `count`. The result is its arrival index.
4. **Index 0 (last arrival):** it runs the barrier action (in its own thread), then calls `nextGeneration()`, which signals all waiters on `trip`, resets `count = parties` and creates a new `Generation`. It returns 0.
5. **Index above 0:** it waits on `trip` (`await` or timed `awaitNanos`) until the generation changes, the barrier breaks, it is interrupted, or the timeout expires.
6. On timeout, interrupt, or an exception from the barrier action, `breakBarrier()` sets `broken = true`, resets the count and signals everyone. Every other waiter then throws `BrokenBarrierException`.

```
 Round 1                                   Round 2 (same barrier object)
 T1 await() -> index 2 -> parks            T1 await() -> index 2 -> parks
 T2 await() -> index 1 -> parks            ...
 T3 await() -> index 0 (last)
      |-- runs barrierAction (in T3)
      |-- nextGeneration(): signalAll, count = 3
      v
 T1, T2, T3 all continue
```

### Memory visibility (the part interviewers like)

The Javadoc's memory-consistency guarantee: actions in a thread before `await()` happen-before the barrier action, and the barrier action happens-before actions after `await()` returns in the other threads. So plain (non-volatile) fields written before the barrier are visible after it.

### Reset and generations

`reset()` breaks the current generation (waiters get `BrokenBarrierException`) and starts a new one. If nobody is waiting, it only starts a new generation. That detail matters for failure handling (see Section 9).

**Key Takeaway:** It is a counter plus a lock and condition. The last arriver does the work and wakes everyone. Any abnormal exit poisons the current generation for all.

---

## 4. Architecture and Components

| Component | Responsibility | What breaks if it misbehaves |
|---|---|---|
| `parties` | Number of threads required to trip | Fewer live threads than parties means a permanent hang |
| `await()` / `await(timeout, unit)` | Arrive and block; return the arrival index | Untimed await hangs forever if a party never arrives |
| Barrier action (`Runnable`) | Once-per-round merge or aggregation, run by the last thread | A slow or throwing action delays or breaks every round |
| `Generation` (internal) | Tracks the current round and its `broken` flag | Stale threads can never rejoin a broken generation |
| `BrokenBarrierException` | Tells a waiter that another party failed | Ignoring it leaves workers running with inconsistent state |
| `reset()` | Break the current round and start fresh | Calling it from outside while workers are mid-round causes failures |
| Thread pool | Supplies the party threads | Pool size smaller than `parties` deadlocks |
| `getNumberWaiting()`, `isBroken()`, `getParties()` | Monitoring | Racy snapshots; use for metrics, not control flow |

---

## 5. Visual Flow

```
 time ------------------------------------------------------------->

 T1  |==== work ====|..wait..|        |== work ==|......wait......|
 T2  |====== work ======|.wait|       |===== work =====|..wait....|
 T3  |== work ==|....wait.....|       |======= work =======|(last)|
                              ^                                    ^
                      barrier trips                         barrier trips
                      (action runs in the                   (action runs in
                       last arriver)                         the last arriver)
```

**What the picture shows:** The slowest thread decides the phase duration. Everyone else idles. Barriers trade parallel efficiency for correctness.

---

## 6. Code Examples

### Basic (Java 11): three workers, two phases

```java
import java.util.concurrent.BrokenBarrierException;
import java.util.concurrent.CyclicBarrier;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.TimeUnit;

public class CyclicBarrierDemo {

    public static void main(String[] args) throws InterruptedException {
        final int parties = 3;
        CyclicBarrier barrier = new CyclicBarrier(parties,
                () -> System.out.println("--- phase finished (action ran in "
                        + Thread.currentThread().getName() + ") ---"));

        ExecutorService pool = Executors.newFixedThreadPool(parties);   // pool size >= parties, always
        for (int i = 0; i < parties; i++) {
            final int id = i;
            pool.submit(() -> {
                try {
                    for (int phase = 1; phase <= 2; phase++) {
                        System.out.println("worker " + id + " working on phase " + phase);
                        barrier.await();                                  // blocks until all 3 arrive
                    }
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();                   // restore interrupt flag
                } catch (BrokenBarrierException e) {
                    System.out.println("worker " + id + ": barrier broken, abandoning");
                }
                return null;
            });
        }
        pool.shutdown();
        pool.awaitTermination(10, TimeUnit.SECONDS);
    }
}
```

Output order within a phase varies, but "phase finished" always appears after all three "working" lines of that phase and before any worker starts the next phase.

### Intermediate: what each exception means

```java
import java.util.concurrent.BrokenBarrierException;
import java.util.concurrent.CyclicBarrier;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.TimeoutException;

public final class SafeAwait {

    /** Returns true if the round completed, false if this worker should stop. */
    static boolean arrive(CyclicBarrier barrier) {
        try {
            int index = barrier.await(2, TimeUnit.SECONDS);
            // index == 0 -> I was the LAST to arrive; index == parties - 1 -> I was the FIRST
            return true;
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();       // I was interrupted: barrier is now broken for everyone
            return false;
        } catch (TimeoutException e) {
            return false;                             // I timed out: barrier is now broken for everyone
        } catch (BrokenBarrierException e) {
            return false;                             // someone else failed, or reset() was called
        }
    }
}
```

| Exception | Who sees it | Cause |
|---|---|---|
| `InterruptedException` | The interrupted thread only | Interrupted while waiting (barrier breaks for others) |
| `TimeoutException` | The thread whose timeout expired | Timed `await` expired (barrier breaks for others) |
| `BrokenBarrierException` | All other waiting threads, and any later arrivals | Another party was interrupted or timed out, `reset()` was called, or the barrier action threw |
| Barrier action exception | The last thread (propagates as-is) | The barrier breaks for all others |

### Production-grade: partitioned risk job with timeouts and a test

```java
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.CyclicBarrier;
import java.util.concurrent.ExecutionException;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;
import java.util.concurrent.TimeUnit;
import java.util.function.IntToDoubleFunction;

/** Each partition computes a partial exposure; the barrier action sums them; every worker then reads the total. */
public final class PartitionedRiskJob {

    private final int partitions;
    private final long timeoutMillis;
    private final double[] partial;
    private final CyclicBarrier barrier;
    private double total;      // written by the barrier action, read after await(): safe by happens-before

    public PartitionedRiskJob(int partitions, long timeoutMillis) {
        this.partitions = partitions;
        this.timeoutMillis = timeoutMillis;
        this.partial = new double[partitions];
        this.barrier = new CyclicBarrier(partitions, this::aggregate);
    }

    private void aggregate() {                     // keep this short: it delays every worker
        double sum = 0;
        for (double p : partial) {
            sum += p;
        }
        total = sum;
    }

    public double run(IntToDoubleFunction compute) throws InterruptedException, ExecutionException {
        if (barrier.isBroken()) {
            barrier.reset();                       // recover from a previously failed run (no one is waiting now)
        }
        ExecutorService pool = Executors.newFixedThreadPool(partitions);   // one thread per party
        try {
            List<Future<Double>> futures = new ArrayList<>();
            for (int i = 0; i < partitions; i++) {
                final int idx = i;
                futures.add(pool.submit(() -> {
                    partial[idx] = compute.applyAsDouble(idx);
                    barrier.await(timeoutMillis, TimeUnit.MILLISECONDS);   // always timed
                    return total;
                }));
            }
            double result = 0;
            for (Future<Double> f : futures) {
                result = f.get();                  // rethrows a failure as ExecutionException
            }
            return result;
        } finally {
            pool.shutdownNow();
        }
    }
}
```

```java
import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.junit.jupiter.api.Assertions.assertTimeoutPreemptively;

import java.time.Duration;
import java.util.concurrent.ExecutionException;
import org.junit.jupiter.api.Test;

class PartitionedRiskJobTest {

    @Test
    void sums_all_partitions() throws Exception {
        PartitionedRiskJob job = new PartitionedRiskJob(4, 5_000);
        double result = job.run(i -> i + 1);               // 1 + 2 + 3 + 4
        assertEquals(10.0, result, 0.0001);
    }

    @Test
    void a_dead_party_fails_fast_instead_of_hanging() {
        PartitionedRiskJob job = new PartitionedRiskJob(4, 500);
        assertTimeoutPreemptively(Duration.ofSeconds(5), () ->
                assertThrows(ExecutionException.class, () ->
                        job.run(i -> {
                            if (i == 2) {
                                throw new IllegalStateException("partition 2 failed");
                            }
                            return 1;
                        })));
    }
}
```

The second test shows the key lesson: the failed partition never reaches the barrier, so the other three only find out when their timed `await` expires. That is why every production `await` must have a timeout.

---

## 7. Real Production Example

Illustrative banking scenario (not a statement about any specific project).

**Context:** A nightly credit-exposure job splits [my number] facilities into 8 partitions. Phase 1: each worker computes exposure for its partition. Phase 2: after all partitions finish, the totals are merged into a portfolio figure. Phase 3: each worker then applies stress scenarios against the merged figure.

**Where `CyclicBarrier` fits:** One barrier with 8 parties. The barrier action merges the partials (short, in-memory). The same barrier is reused between phase 2 and phase 3.

**Design decisions**
- Timed `await` with a timeout longer than the slowest normal partition (for example p99 partition time x 2; [my number] seconds).
- A failed partition fails the whole job and the job is rerun idempotently, because the all-or-none model matches "a portfolio total with a missing partition is wrong".
- Thread pool sized exactly to the party count.
- Metrics: partition duration per worker (to spot stragglers) and barrier wait time.

**Honest alternative:** If the phases are fixed (compute, then merge), `ExecutorService.invokeAll` or `CompletableFuture.allOf(...).thenApply(...)` is simpler, needs no thread-count coupling, and is easier to test. If the job spans several JVMs or nodes, `CyclicBarrier` does not apply; use Spring Batch partitioning or a coordinator (verify the product's current features).

**Outcome to aim for:** Wall-clock time close to the slowest partition rather than the sum of all, with a clear failure instead of a hang.

---

## 8. Design Decisions and Alternatives

| Option | Pros | Cons | Choose when | Avoid when |
|---|---|---|---|---|
| `CyclicBarrier` | Reusable, barrier action, timeouts, all-or-none failure | Fixed parties, needs a thread per party, one JVM | Fixed group of long-lived workers in repeating phases | Dynamic number of workers, or one-shot waits |
| `CountDownLatch` | Simple, one-shot, "wait for N events" | Not reusable; the waiter and the counters are different roles | Start gate or "all done" signal | Repeating phases |
| `Phaser` | Dynamic registration and deregistration, many phases, `onAdvance`, tiering | More complex API | Parties join or leave, or many phases | A simple fixed group (barrier is clearer) |
| `invokeAll` / `CompletableFuture.allOf` | No thread coupling, composable, clean errors | Not for threads that must continue in lock step | Fork, join, then continue | Workers that need shared per-phase state in place |
| `Semaphore` | Limits concurrency | Not a rendezvous | Rate or resource limiting | Phase synchronisation |
| `Exchanger` | Two threads swap data | Only two parties | Pipelines of two stages | More than two threads |
| Spring Batch partitioning or messaging | Works across JVMs, restartable | Heavier | Distributed jobs | Small in-process parallelism |

**What would make me reverse the decision:** if party count must change at runtime, or phases become independent, drop the barrier (`Phaser` or futures).

**Key Takeaway:** Choose by shape: one-shot gate (latch), repeated lock-step (barrier), changing membership (phaser), simple fork-join (futures).

---

## 9. Failure Modes and Resilience

| What fails | How I detect it | Blast radius | Mitigation | Rollback |
|---|---|---|---|---|
| A party never arrives (exception before `await`, early return, crash) | Threads parked in `CyclicBarrier.await` in a thread dump; job hangs | Whole job; pool threads stuck | Timed `await`; wrap work in try/catch/finally; fail the job on timeout | Cancel and rerun the job |
| Pool smaller than parties | Hang at first round; `getNumberWaiting() < parties` forever | Whole job | Dedicated pool sized to `parties`; assert at startup | Fix pool size |
| One party interrupted or times out | `BrokenBarrierException` in all others | The round is lost for all | Treat as a job failure; log which party triggered it; rebuild or `reset()` before reuse | Rerun the round |
| Barrier action throws | Exception in the last arriver, `BrokenBarrierException` in the rest | The round | Keep the action tiny and safe; catch and record errors | Rerun |
| Slow barrier action | Idle threads, longer phases | Throughput | Do only the merge; do heavy work after the barrier | Move work out |
| `reset()` race | Called when workers are not yet waiting, so they are not broken and still wait for a party that left | A hang until timeout | Do not call `reset()` as a failure signal. Use timeouts, or interrupt workers | Timeout recovers |
| Straggler partition (data skew) | One worker's phase time far above the others | Utilisation | Rebalance partitions; smaller work units | Repartition |
| Reusing a broken barrier | `BrokenBarrierException` immediately on `await` | Every later round | `reset()` while no one is waiting, or create a new barrier per run | New instance |
| Thread pool shutdown during a round | `InterruptedException` | The round | Orderly shutdown: finish the round, then stop | Rerun |

**Key Takeaway:** The failure mode that causes outages is a missing party plus an untimed `await`. Always use the timed version and size the pool to the parties.

---

## 10. Security and Compliance

- **Resource exhaustion:** if parties depend on external input (a request or a message that may never arrive), threads can block indefinitely. Do not make request threads wait at a barrier for outside actors. Use timeouts and bounded pools.
- **Context propagation:** the barrier action runs in whichever thread arrived last. Thread-bound context (Spring `SecurityContext`, MDC, transaction) belongs to the *thread*, not the job, so do not rely on it inside the action or after the barrier unless you propagate it explicitly.
- **Data confidentiality:** per-partition buffers hold sensitive figures (positions, customer data). Clear them after the job and avoid logging values from inside workers.
- **Audit:** log job id, partition id and phase on arrival and on failure (no values) so a broken round can be explained afterwards.
- **Isolation:** do not share one barrier instance across tenants or unrelated jobs; a failure in one would break the other.

**Key Takeaway:** The risks are availability (hangs) and context leakage across threads, not cryptographic ones.

---

## 11. Observability, Performance and Capacity

| Signal | Source | Alert idea |
|---|---|---|
| Parties waiting | `getNumberWaiting()` as a gauge, per barrier | Stays below `parties` beyond the expected phase time |
| Broken state | `isBroken()` gauge or a counter incremented in `catch (BrokenBarrierException)` | Any increment |
| Phase duration and per-party time | Timers around work and around `await` | Straggler ratio (max / median) above [my number] |
| Wait time at the barrier | Timer around `await` | A large share of the phase spent waiting |
| Thread dump | `jstack` / `jcmd Thread.print` showing threads in `CyclicBarrier.await` / `dowait` | Hung job investigation |

**Back-of-envelope (illustrative)**
- Phase time = slowest party + barrier action. With 8 partitions, 7 taking 10 s and 1 taking 30 s: phase = 30 s. CPU utilisation = (7 x 10 + 30) / (8 x 30) = 100 / 240, about 42 percent.
- Barrier overhead per trip: one lock acquisition per party plus one `signalAll`; microseconds (measure), negligible against seconds-long phases, but visible for very fine-grained loops (millions of tiny phases). Use coarser work units.
- Cores: more parties than cores does not speed up CPU-bound work, and all parties must be running simultaneously. Size the pool to the parties and the parties to cores [my number].

---

## 12. Version Evolution

| Area | Java 5 to 8 | Java 11 | Java 17 and 21 |
|---|---|---|---|
| `CyclicBarrier` API | Introduced in 5; unchanged since (verify in the JDK Javadoc) | Same | Same |
| Alternatives added | `Phaser` in 7, `CompletableFuture` in 8 | Same | Structured concurrency is preview or incubating in recent JDKs (verify status) |
| Virtual threads | - | - | Java 21 (final). `CyclicBarrier` is built on `ReentrantLock` and `Condition`, which are virtual-thread friendly (verify on your JDK). A pool-size-equals-parties rule still applies if you use a bounded executor |
| Thread pools | Fixed pools | Same | `Executors.newVirtualThreadPerTaskExecutor()` removes the "pool smaller than parties" risk |

**Migration note (Java 11 to 17 or 21):** no code change is required. If you move workers to virtual threads, re-test timeouts and make sure that no code inside a worker blocks in `synchronized` for long (pinning behaviour; verify for your JDK version).

---

## 13. Testing Strategy

| Level | What and how |
|---|---|
| Unit | Result correctness with N parties (as in the test above); barrier action invoked exactly once per round (`AtomicInteger`) |
| Failure tests | One party throws before `await`; one party is interrupted; barrier action throws. Assert that all others get an exception and nothing hangs |
| Timeouts | Always wrap in `assertTimeoutPreemptively` or `@Timeout`. A hung barrier test must fail, not block CI |
| Reuse | Run several rounds and assert the barrier action count equals the round count |
| Stress | Loop the test thousands of times (and use `jcstress` where visibility matters) to flush out races |
| Integration | With Spring: the pool is a managed bean; test shutdown behaviour |

**What not to do:** use `Thread.sleep` to "wait for the barrier" in tests. Use latches or futures to observe results, and keep timeouts short and explicit.

---

## 14. Migration and Modernisation

1. **Find the usage:** search for `CyclicBarrier`, `wait()`, `notifyAll()` and manual counters that implement a rendezvous.
2. **Replace hand-written rendezvous** with `CyclicBarrier` (fixed parties) or `Phaser` (dynamic parties).
3. **Add timeouts** everywhere and handle all three exceptions.
4. **Decide per job:** if phases are really fork-join, migrate to `CompletableFuture` or `invokeAll`.
5. **Java 21:** consider virtual threads for party threads when parties exceed cores and the work blocks on I/O.
6. **Rollback:** each change is local to the job class; keep the old implementation behind a flag until results match.

---

## 15. Common Mistakes

| Wrong approach | Problem and production impact | Correct approach |
|---|---|---|
| Pool size smaller than `parties` | Deadlock: waiting threads occupy all pool threads, so the missing parties can never start | Pool size at least `parties`, preferably dedicated |
| Untimed `await()` | One dead worker hangs the job forever | `await(timeout, unit)` and fail the job on timeout |
| Swallowing `InterruptedException` | Shutdown does not work | Restore the flag with `Thread.currentThread().interrupt()` and exit |
| Ignoring `BrokenBarrierException` | Workers continue with partial data | Treat it as job failure and stop |
| Heavy work in the barrier action | It runs in one thread while the others wait | Keep it to a merge; do the rest after the barrier |
| Using `reset()` to signal failure | Does not break threads that have not arrived yet | Use timeouts or interrupt the workers |
| Using it as a one-shot latch | More complexity than needed | `CountDownLatch` or `CompletableFuture.allOf` |
| Expecting a fixed wake-up order | Release order is not specified | Never depend on order; use the arrival index only for "who is last" logic |
| Sharing a barrier across unrelated jobs | One failure breaks all | One barrier per job run |
| Party count not equal to worker count | Hang (too many) or early trip (too few) | Derive both from one constant |

---

## 16. Best Practices

- **Coding standards:** one constant for party count and pool size; timed `await`; handle all three exceptions; keep the barrier action tiny.
- **Performance:** coarse-grained phases; balanced partitions; measure the straggler ratio.
- **Thread safety:** data written before `await()` is visible after it (happens-before), but data touched *between* barriers by several threads still needs its own safety. Give each worker its own slot (as in `partial[idx]`).
- **Scalability:** the pattern stays inside one JVM. For more scale, partition across processes instead.
- **Logging:** log arrival index, phase and partition id; log which party caused a break.
- **Monitoring:** `getNumberWaiting()`, `isBroken()`, per-party phase timers.
- **Lifecycle:** create the barrier per run (cheap) unless you have a clear reason to reuse it, and shut down the pool in `finally`.

---

## 17. When to Use and When NOT to Use

**Use `CyclicBarrier` when:**
- A fixed group of long-lived threads must stay in lock step across repeated phases (simulations, iterative algorithms, phased batch work).
- You need a single merge step between phases (barrier action).
- You want timeouts and all-or-none failure semantics.

**Do NOT use it when:**
- You only need a one-time "wait until done" (use `CountDownLatch` or futures).
- The number of workers changes (use `Phaser`).
- The work is a simple fork then join (use `invokeAll` or `CompletableFuture.allOf`).
- Parties live in different JVMs (use a distributed coordinator or batch framework).
- You cannot guarantee that every party will reach the barrier (a dead party hangs the group until the timeout).

---

## 18. Comparison Table

| Feature | CyclicBarrier | CountDownLatch | Phaser | CompletableFuture.allOf |
|---|---|---|---|---|
| Advantages | Reusable, barrier action, timeouts | Simple, flexible roles | Dynamic parties, many phases | No thread coupling, composable |
| Disadvantages | Fixed parties, needs a thread per party | One-shot | More complex | Not a lock-step primitive |
| Reusable | Yes | No | Yes | No |
| Who waits | The parties wait for each other | Waiters wait for counters; counters do not wait | Parties wait for each other | The caller waits |
| Party count | Fixed | Fixed (initial count) | Dynamic | Number of futures |
| Failure model | Break for all | None built in | Termination | Exceptional completion |
| Best use case | Phased parallel loops | Start or finish gate | Variable-membership phases | Fork-join with results |

**Real-life analogy:** A latch is a starting gate at a race: it opens once, runners just wait. A barrier is a group hike checkpoint: everyone waits for everyone, every stage. A phaser is the same hike where people can join or leave along the way.

---

## 19. My Project Story (STAR)

Replace the placeholders with your real facts before an interview. If you have not used it, tell a related concurrency story honestly and explain how you would apply it.

- **Situation:** In [project, for example a nightly credit-risk or reconciliation batch on Spring Boot], [job] processed [my number] records in [my number] minutes, and later phases read data that earlier phases were still producing.
- **Decision and why:** I split the data into [my number] partitions, used [CyclicBarrier / CompletableFuture / Spring Batch partitions] because [fixed phases, repeated rounds, merge step between them], and added timeouts.
- **Result:** Runtime fell from [my number] to [my number] minutes; a failed partition now fails the job in [my number] seconds instead of hanging.
- **What I would do differently:** [add straggler metrics earlier; rebalance partitions; use futures when the phases were not really lock-step].

**3-line spoken version:** "Our batch had phases that depended on every partition finishing. I coordinated workers with a barrier whose action merged partial results, added timeouts so a dead partition could not hang the job, and cut runtime from [x] to [y]."

---

## 20. Leadership Angle

- **Mentoring:** show a deadlock live: three parties, a pool of two threads. Let the junior read the thread dump and find threads parked in `CyclicBarrier.await`.
- **Code review checks:** timed `await`; pool size equals parties; all three exceptions handled; the barrier action is short; no `reset()` as an error signal; one barrier per job.
- **Team standard:** a small wrapper (like `SafeAwait`) so every barrier use has the same timeout and logging; a base test class with `@Timeout` on concurrency tests.
- **Decision framing:** before approving a barrier, ask "would `invokeAll` or `CompletableFuture` do?". Simpler tools are easier to operate at 3 a.m.

---

## 21. Myths and Wrong Answers

| Common wrong statement | Correction |
|---|---|
| "CyclicBarrier and CountDownLatch are the same" | Latch: one-shot, waiters wait for counters. Barrier: reusable, parties wait for each other |
| "The barrier action runs in a separate thread" | It runs in the last thread to arrive |
| "If one thread fails, the others continue" | The barrier breaks and the others get `BrokenBarrierException` (if they were interrupted themselves, `InterruptedException`) |
| "I can add parties later" | The party count is fixed. Use `Phaser` for dynamic membership |
| "`await()` returns nothing useful" | It returns the arrival index (0 means last) |
| "`reset()` safely cancels a stuck run" | It only breaks threads currently waiting. Threads that arrive later wait for a new full round |
| "A fixed pool of any size works" | A pool smaller than the party count deadlocks |
| "Release order is first-come, first-served" | Release order is unspecified |
| "It works across servers" | It is in-JVM only |

---

## 22. Numbers to Remember

| Item | Value |
|---|---|
| Constructor arguments | `parties` (must be above 0) and an optional barrier action |
| `await()` return value | First arrival: `parties - 1`. Last arrival: `0` |
| Barrier action runs | Once per trip, in the last arriving thread, before release |
| Threads needed | At least `parties` running at the same time |
| After a trip | `count` resets to `parties` automatically |
| Default `await` timeout | None (waits forever) |
| Exceptions from `await` | `InterruptedException`, `BrokenBarrierException`, `TimeoutException` (timed version only) |
| Introduced in | Java 5 (`java.util.concurrent`) |
| Underlying locks | One `ReentrantLock` and one `Condition` |

---

## 23. Answer Ladder

**Question: "What is a CyclicBarrier and how is it different from CountDownLatch?"**

| Level | Answer |
|---|---|
| Junior | "It makes threads wait for each other. A latch is one-time and a barrier can be reused." |
| Mid | "N threads call `await()` and block until all have arrived, then they continue. There is an optional barrier action. A `CountDownLatch` is one-shot: some threads count down and others wait. A barrier is reusable and the parties wait for each other." |
| Senior | "It is a reusable rendezvous built on a `ReentrantLock` and a `Condition`. The last arriver runs the barrier action and starts a new generation. The failure model is all-or-none: an interrupt, a timeout or an exception in the action breaks the barrier for everyone. I always use timed `await`, size the pool to the party count so it cannot deadlock, and treat `BrokenBarrierException` as a failed round. For dynamic membership I would use `Phaser`, and for plain fork-join I would prefer `CompletableFuture`." |

---

## 24. Speak It

**30-second answer (about 90 words):**
"A CyclicBarrier lets a fixed number of threads wait for each other at a common point. Each thread calls `await()`, and when the last one arrives they are all released and an optional barrier action runs, in that last thread. Then the barrier resets, so it can be reused for the next phase. That is the difference from CountDownLatch, which is one-shot. If any thread is interrupted, times out or the action fails, the barrier breaks and every waiting thread gets BrokenBarrierException, so I always use timeouts."

**60-second answer (about 170 words):**
"CyclicBarrier is a synchronizer for lock-step parallel phases. I create it with the number of parties and an optional barrier action. Each worker does its phase and calls `await()`. When the last worker arrives, it runs the barrier action, which is a good place to merge partial results, then everyone is released and the count resets for the next round. `await()` returns the arrival index, with zero meaning last. There is a memory guarantee: everything written before `await` is visible after it, so plain per-worker arrays are safe.

The failure model is all-or-none. If one thread is interrupted, times out, or the action throws, the barrier breaks and the others get BrokenBarrierException. The classic production risk is a worker that dies before reaching the barrier, so I use timed `await`, and the classic bug is a thread pool smaller than the number of parties, which deadlocks.

Compared with alternatives: CountDownLatch is one-shot, Phaser supports changing membership, and for a simple fork-join I would use CompletableFuture. In [project] I [project hook]."

**TL;DR**

| Topic | Summary |
|---|---|
| Purpose | Fixed group of threads wait for each other, round after round |
| Internal working | `ReentrantLock` + `Condition`; counter; last arriver runs the action and starts a new generation |
| Best for | Phased, lock-step parallel computation with a merge step |
| Avoid | One-shot waits, dynamic membership, cross-JVM coordination, pool smaller than parties |
| Advantages | Reusable, barrier action, timeouts, visibility guarantee |
| Disadvantages | Fixed parties, needs a thread per party, a dead party hangs the group without a timeout |
| Performance | Phase time equals the slowest party plus the action; idle time is the cost |
| Interview keyword | Rendezvous, parties, barrier action, generation, BrokenBarrierException, arrival index |

---

## 25. Related Topics and Resources

**Related topics:** `CountDownLatch`, `Phaser`, `Semaphore`, `Exchanger`, `ExecutorService` and `ThreadPoolExecutor`, `CompletableFuture`, `ReentrantLock` and `Condition`, Java Memory Model (happens-before), fork/join framework, virtual threads, Spring Batch partitioning.

**Official documentation**
- Java SE API Javadoc for `java.util.concurrent.CyclicBarrier` (docs.oracle.com, pick your JDK version)
- `java.util.concurrent` package summary (memory consistency properties)
- Java Language Specification, chapter on the memory model (JLS 17.4)

**Books and articles**
- *Java Concurrency in Practice* (Goetz et al.), chapter on synchronizers (latches and barriers)
- *Effective Java* (Joshua Bloch), concurrency items (prefer executors and higher-level utilities to wait/notify)
- Search: "Baeldung CyclicBarrier" and "Baeldung CountDownLatch vs CyclicBarrier"
- Search: "Jenkov CyclicBarrier tutorial"

**Videos (search phrases)**
- "Java concurrency synchronizers CountDownLatch CyclicBarrier Phaser"
- Channels "Java Brains" and "Amigoscode": search "CyclicBarrier Java"

**Practice**
- Re-implement a barrier with `ReentrantLock` and `Condition` yourself, then compare with the JDK source in your IDE.

Verify every link before relying on it.

---
---

# PART 2 - CyclicBarrier Q&A Bank

## A. Interview Questions

**Q1. What is a CyclicBarrier?**
Expected: A synchronizer where a fixed number of threads wait for each other at a barrier point. When all have called `await()`, they are released together and the barrier resets for reuse.
Follow-up: *Why "cyclic"?* It can be reused after the waiting threads are released.

**Q2. CyclicBarrier vs CountDownLatch?**
Expected: Latch: one-shot, a count goes down to zero, waiters are released, roles differ (counters do not wait). Barrier: reusable, all parties wait for each other.
Follow-up: *Can a latch be reset?* No; create a new one or use a barrier or phaser.

**Q3. What is the barrier action and where does it run?**
Expected: A `Runnable` passed to the constructor. It runs once per trip, in the last thread to arrive, before the others are released.
Follow-up: *What if it throws?* The exception propagates in that thread and the barrier breaks for the others.

**Q4. What does `await()` return?**
Expected: The arrival index: `parties - 1` for the first thread, `0` for the last.
Follow-up: *How would you use it?* To let exactly one thread (index 0) do a post-phase step, though the barrier action usually serves that purpose better.

**Q5. What is a broken barrier?**
Expected: After an interrupt, a timeout, `reset()` or a failing action, the current generation is marked broken. All waiting threads receive `BrokenBarrierException` and later `await` calls fail until the barrier is reset.
Follow-up: *How do you recover?* Call `reset()` when no one is waiting, or create a new barrier.

**Q6. What happens if a party dies before reaching the barrier?**
Expected: The others wait forever with untimed `await`. With a timed `await`, the first timeout breaks the barrier and the others get `BrokenBarrierException`.
Follow-up: *Can the barrier detect a dead thread by itself?* No.

**Q7. What happens with a pool of 2 threads and a barrier of 3 parties?**
Expected: Deadlock: the two running tasks wait for a third that cannot start because the pool is full.
Follow-up: *Fix?* Pool size at least equal to the parties, or use virtual threads (Java 21).

**Q8. What visibility guarantee does it give?**
Expected: Actions before `await` in each thread happen-before the barrier action, which happens-before actions after `await` returns in the other threads.
Follow-up: *So do I need volatile for per-phase results?* Not for data handed over across the barrier, but data accessed concurrently within a phase still needs proper synchronisation.

**Q9. Can the number of parties change?**
Expected: No, it is fixed at construction. `Phaser` supports dynamic registration.
Follow-up: *Workaround?* Create a new barrier per round or use `Phaser`.

**Q10. How is it implemented internally?**
Expected: A `ReentrantLock` and a `Condition` (`trip`), a count, a `Generation` object with a `broken` flag. The last arriver runs the action, then `nextGeneration()` signals all and resets the count.
Follow-up: *Why a generation object?* So that threads released from an old round cannot be confused with the new round.

**Q11. What does `reset()` do and when is it dangerous?**
Expected: Breaks the current generation (waiters get `BrokenBarrierException`) and starts a new one. If called while some parties are mid-work and not waiting, those parties are not broken; they arrive later and wait for a new full round.
Follow-up: *Use it for failure signalling?* No; use timeouts or interrupts.

**Q12. How do you handle `InterruptedException` at a barrier?**
Expected: The interrupted thread leaves, the barrier breaks, and it must restore the interrupt flag (`Thread.currentThread().interrupt()`) and stop working.
Follow-up: *What do the other threads see?* `BrokenBarrierException`.

**Q13. When would you choose Phaser over CyclicBarrier?**
Expected: When parties register and deregister dynamically, when there are many phases with termination logic (`onAdvance`), or when you want tiering for large party counts.
Follow-up: *Cost?* A more complex API.

**Q14. When would you avoid a barrier entirely?**
Expected: For simple fork-join (`invokeAll`, `CompletableFuture.allOf`), for one-shot waiting (latch), and for cross-JVM coordination.
Follow-up: *Why prefer futures?* No thread-count coupling and clearer error handling.

**Q15. Is the barrier action thread-safe by itself?**
Expected: It runs while all other parties are blocked at the barrier, so it has a consistent view of what they wrote before `await`. It runs in one thread, so no extra locking is needed for data only touched at the barrier.
Follow-up: *Any danger?* A long or failing action stalls or breaks all.

**Q16. Does a barrier work with virtual threads?**
Expected: It uses `ReentrantLock`/`Condition`, so blocking is virtual-thread friendly (verify on your JDK). Pool-size deadlocks mostly disappear if you use a thread-per-task virtual executor.
Follow-up: *What still matters?* Timeouts and failure handling.

**Q17. How would you monitor barrier health?**
Expected: Gauges for `getNumberWaiting()` and `isBroken()`, counters for `BrokenBarrierException`, timers for per-party phase time and barrier wait time, thread dumps for stuck workers.
Follow-up: *Which metric reveals data skew?* Max to median phase time per party.

**Q18. Give a real use case.**
Expected: A partitioned batch (risk, reconciliation, simulation) with phases: compute per partition, merge in the barrier action, continue with the next phase using the merged result.
Follow-up: *Would you use it in a REST request path?* Generally no; it ties up threads waiting on each other.

## B. Scenario-Based Questions

**S1. The nightly job hangs and never finishes. Thread dump shows threads in `CyclicBarrier.await`.**
- Clarify: parties count, pool size, whether `await` has a timeout.
- Approach: count waiting threads versus parties; find the missing party (failed task, exception before `await`, pool starvation); fix with a timeout and try/finally.
- Risk: using `reset()` as a quick fix, which hides the root cause.

**S2. A teammate wants 10 workers on a pool of 4 threads with a 10-party barrier.**
- Approach: explain the deadlock. Offer: pool of 10, fewer parties with chunked work, or switch to futures with a merge step.
- Trade-off: more threads versus simpler code.

**S3. One partition has 5x more data, so the whole phase takes 5x longer.**
- Approach: measure the straggler ratio; repartition by size; use smaller work units with a work queue instead of fixed partitions per thread.
- Note: this is a design smell for barrier use: lock-step is only as fast as the slowest party.

**S4. The barrier action takes 20 seconds and everybody waits.**
- Approach: move heavy work out; the action should only merge. Do the heavy step after the barrier on a dedicated thread or as a separate phase.

**S5. Requirement: workers may join or leave between phases.**
- Approach: switch to `Phaser` (`register`, `arriveAndDeregister`).

**S6. The job must run on 3 servers.**
- Approach: `CyclicBarrier` is JVM-local. Use partitioned batch with a coordinator (Spring Batch remote partitioning, a message queue, or a DB-based coordinator; verify the options) and make steps idempotent.

## C. Code Puzzles

**Puzzle 1: what is the output order?**
```java
CyclicBarrier b = new CyclicBarrier(3, () -> System.out.println("ACTION"));
// three threads each run: System.out.println("before"); b.await(); System.out.println("after");
```
Answer: three "before" lines in any order, then exactly one "ACTION", then three "after" lines in any order. "ACTION" appears after all "before" and before every "after".

**Puzzle 2: what do these return?**
```java
// three threads arrive in order T1, T2, T3
int i1 = barrier.await();  // T1
int i2 = barrier.await();  // T2
int i3 = barrier.await();  // T3
```
Answer: T1 gets 2, T2 gets 1, T3 gets 0 (for 3 parties).

**Puzzle 3: will it finish?**
```java
CyclicBarrier b = new CyclicBarrier(3);
ExecutorService pool = Executors.newFixedThreadPool(2);
for (int i = 0; i < 3; i++) {
    pool.submit(() -> { b.await(); return null; });
}
```
Answer: No. Two tasks occupy both threads and wait; the third never starts. Deadlock.

**Puzzle 4: what do the others see?**
Four parties; thread A is interrupted while waiting; B, C and D are waiting.
Answer: A gets `InterruptedException`; B, C and D get `BrokenBarrierException`; `isBroken()` is true.

**Puzzle 5: spot the bug**
```java
CyclicBarrier b = new CyclicBarrier(4);
Runnable w = () -> {
    doWork();           // may throw
    try { b.await(); } catch (Exception e) { }
};
```
Answer: If `doWork()` throws, that party never arrives and the other three wait forever (untimed). Also, the catch swallows `InterruptedException` without restoring the flag. Use try/finally logic, a timed `await`, and treat a failure as job failure.

## D. Design Round Prompt

**Design the in-process parallel execution of an end-of-day risk run: 16 partitions, three phases (compute exposure, merge and compute portfolio limits, apply stress scenarios), must finish within [my number] minutes, and a failed partition must fail the run cleanly.**

- **Requirements:** correctness of phase ordering, bounded runtime, clear failure, restartable.
- **Scale numbers:** 16 partitions, [my number] records; use cores [my number]; the pool equals 16 or fewer partitions with chunked work.
- **Components:** a partition planner (balanced by size); a dedicated executor (size = parties); one `CyclicBarrier` per run with a merge action; a timed `await` for each phase; a result store; a job status table.
- **Bottlenecks:** the straggler partition; the barrier action; database reads at start (connection pool sizing).
- **Failure handling:** timeouts mark the run failed; the run is idempotent (a rerun overwrites the same snapshot keyed by run id); metrics and alerts on broken barriers.
- **Trade-offs:** barrier (simple lock-step, thread coupling) versus futures with explicit stages (less coupling, easier to test) versus Spring Batch (restartable, distributed, heavier). Be explicit that the barrier only works inside one JVM.

## E. Behavioural and Leadership Questions

1. **Tell me about a concurrency bug you debugged.** Situation: [hang or race]. Action: [thread dump, found threads parked in a synchronizer or a missing party]. Result: [fix, timeout, test, metric].
2. **A time you simplified a complex design.** Situation: [hand-written wait/notify]. Action: replaced it with [barrier or futures]. Result: [fewer bugs, clearer code].
3. **How do you review concurrent code?** Action: checklist (timeouts, interrupt handling, pool sizing, visibility, shutdown). Result: [issues caught].
4. **Explaining concurrency to a junior.** Action: used the hiking checkpoint analogy and a deadlock demo. Result: [outcome].
5. **A decision to not use a clever primitive.** Situation: [pressure to use a barrier or a custom lock]. Action: chose futures for clarity. Result: [outcome].

## F. Debugging Tips

| Symptom | Check |
|---|---|
| Job hangs at the start of the first phase | Pool size versus parties; `getNumberWaiting()`; thread dump |
| Job hangs mid-run | A party died before `await` (look for swallowed exceptions in worker code); no timeout configured |
| Many `BrokenBarrierException` at once | Find the first failure: look for `InterruptedException` or `TimeoutException` or the action's exception |
| Barrier broken on every later run | The same instance was reused after a break; call `reset()` (no one waiting) or create a new barrier per run |
| Phase time too long | Straggler partition; per-party timers; barrier action duration |
| Sporadic wrong totals | Data written outside the happens-before edge (for example, written after `await` by one worker while another reads) |
| Tests hang CI | Missing `@Timeout` or `assertTimeoutPreemptively` |

**Techniques:** `jstack <pid>` or `jcmd <pid> Thread.print` (look for `CyclicBarrier.dowait`); log arrival index; add timers; reproduce with a tiny harness (3 parties, 1 failing); run the test in a loop (for example 10,000 times).

## G. Rapid-Fire Flash Cards

1. Package? `java.util.concurrent`.
2. Since which Java version? 5.
3. Constructor arguments? `parties`, optional barrier action `Runnable`.
4. Can parties change? No.
5. Reusable? Yes.
6. Who runs the barrier action? The last thread to arrive.
7. `await()` return value? Arrival index (first: `parties - 1`; last: `0`).
8. Exception when another party fails? `BrokenBarrierException`.
9. Exception on timeout? `TimeoutException` (timed `await` only).
10. Does an interrupt affect others? Yes, it breaks the barrier for all.
11. Method to check for failure? `isBroken()`.
12. Method for waiting count? `getNumberWaiting()`.
13. Method to start a fresh round after failure? `reset()` (when no one is waiting).
14. Internals? `ReentrantLock` and `Condition`.
15. Latch or barrier for one-shot? `CountDownLatch`.
16. Barrier or phaser for dynamic parties? `Phaser`.
17. Pool smaller than parties? Deadlock.
18. Works across JVMs? No.
19. Default timeout of `await()`? None.
20. Release order? Unspecified.

## H. Self-Test

1. Five threads use a barrier of five parties; four have arrived and the fifth throws an exception before reaching `await()`. What do the four see, and when?
2. A barrier of 4 parties runs on `newFixedThreadPool(3)`. What happens and how do you fix it?
3. Why is the barrier action a good place to merge partial results, and what is the main risk?
4. Difference between `CountDownLatch` and `CyclicBarrier` in one sentence?
5. A worker catches `InterruptedException` at the barrier and continues looping. What is wrong?

## I. One-Page Cheat Sheet

**30-second answer:** A CyclicBarrier makes a fixed number of threads wait for each other, releases them together, runs an optional action once per round in the last arriver, and resets for reuse. Any interrupt, timeout or failing action breaks it for everyone. Always use timed `await`, size the pool to the parties, and prefer futures or `Phaser` when the shape does not fit.

**Five keywords:** parties, `await`, barrier action, generation, `BrokenBarrierException`.

**Three numbers:** first arrival index = `parties - 1`; last = `0`; pool size at least `parties`.

**Three traps:**
1. Pool smaller than the party count deadlocks.
2. Untimed `await` hangs forever if a party dies.
3. `reset()` does not break threads that have not arrived yet.

**Two follow-ups:**
- *Latch versus barrier?* One-shot "wait for events" versus reusable "wait for each other".
- *Dynamic membership?* Use `Phaser`.

### Self-Test Answers

1. They do not see anything until their wait ends. With untimed `await` they wait forever. With a timed `await`, the first thread whose timeout expires gets `TimeoutException`, the barrier breaks, and the others get `BrokenBarrierException`. The barrier cannot detect the failed fifth thread by itself.
2. Three tasks occupy the three pool threads and wait; the fourth never starts, so the barrier never trips: deadlock. Fix: pool size at least 4 (ideally dedicated), or use a virtual-thread-per-task executor, or redesign without a barrier. Add a timed `await` so such a mistake fails fast.
3. When it runs, every other party is blocked at the barrier and has finished writing its results, so the merge sees a consistent state without extra locking (happens-before guarantee). The risk: it runs in one thread while everyone waits, so a slow action delays all parties and an exception breaks the barrier.
4. A latch is a one-shot gate that threads wait on until a count reaches zero, while a barrier is a reusable meeting point where the same group of threads wait for each other.
5. Catching the exception clears the interrupt status, and the barrier is already broken, so the thread will get `BrokenBarrierException` on the next round and the interrupt (a shutdown request) is lost. Restore the flag with `Thread.currentThread().interrupt()` and exit the loop.