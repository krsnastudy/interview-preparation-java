# JVM Garbage Collectors (G1GC vs ZGC) - Interview Handbook

| Field | Value |
|---|---|
| Topic | JVM Garbage Collectors: G1GC vs ZGC |
| Scope | - |
| Level | Senior / Lead / Architect |
| Java and Spring versions | Java 11, 17, 21 (25 noted); Spring Boot 2.x on Java 11, Spring Boot 3.x needs Java 17+ |
| Prerequisites | JVM memory areas (heap, stack, metaspace), object lifecycle, reference types |
| Related topics | JVM memory tuning, containers and JVM sizing, Micrometer and Prometheus, Virtual Threads |
| Last reviewed | 29-Dec-2026 |
| Tags | jvm, gc, g1, zgc, latency, throughput, performance, tuning |

Garbage collection decides how your service trades throughput, latency and memory. A senior engineer is expected to read GC logs, pick a collector with evidence, and explain the trade-off in business terms (p99 SLA, cost per node).

---

## 1. What is it?

**Definition:** Garbage collection (GC) automatically reclaims heap memory used by objects that no live thread can reach.

**G1 (Garbage-First):** a region-based, generational collector. It splits the heap into equal regions, collects the regions with the most garbage first, and tries to meet a pause-time goal (`-XX:MaxGCPauseMillis`, default 200 ms). It has been the default since Java 9 (JEP 248).

**ZGC:** a concurrent, region-based, compacting collector aimed at very low pauses that do not grow with heap size. It was experimental in Java 11 (JEP 333), production in Java 15 (JEP 377), and gained a generational mode in Java 21 (JEP 439).

| Characteristic | G1 | ZGC |
|---|---|---|
| Goal | Balanced: predictable pauses with good throughput | Ultra-low pauses at any heap size |
| Pause time | Tens to hundreds of ms, depends on live set and goal | Typically well under 1 ms in recent JDKs (verify for your workload) |
| Heap range | Small to large (GBs to tens of GBs is the sweet spot) | From small heaps up to 16 TB |
| Compaction | Stop-the-world evacuation | Concurrent relocation |

**Key Takeaway:** G1 is the safe default. ZGC is the choice when pause time, not CPU or memory cost, is the constraint.

---

## 2. Why do we need it?

| Aspect | Detail |
|---|---|
| Business problem | A 2-second pause during a payment or sanctions-screening call breaches the SLA and loses trust or money |
| Technical problem | Older collectors (Serial, Parallel, CMS) either paused for seconds on large heaps (Parallel), fragmented the heap (CMS) or were removed (CMS removed in Java 14) |
| What G1 fixed | Pause goal that you can configure, no heap fragmentation, no old-gen full-heap pause in normal operation |
| What ZGC fixed | Pause time independent of heap size and live set; large heaps without long pauses |
| Cost | G1 uses write barriers and remembered sets. ZGC uses load barriers (and store barriers in the generational mode) and needs extra heap headroom and CPU for concurrent work |

**Key Takeaway:** GC choice is a trade between pause latency, throughput and memory footprint. No collector wins all three.

---

## 3. Internal Working

### Basics shared by both
1. Objects are allocated by pointer bump in a Thread-Local Allocation Buffer (TLAB), so allocation is cheap.
2. The generational hypothesis says most objects die young, so collecting young objects often is cheap.
3. Reachability starts from GC roots (thread stacks, static fields, JNI handles). Anything not reachable is garbage.
4. A pause happens at a safepoint, where all application threads stop.

### G1 cycle

```
Allocation into Eden regions
          |
          v
+-----------------------------+
| Young GC (stop-the-world)   |  copies live objects to Survivor / Old regions, parallel threads
+--------------+--------------+
               |
     heap occupancy > IHOP (default 45%, adaptive)?
               | yes
               v
+-----------------------------+
| Concurrent marking cycle    |  Initial Mark (with young GC) -> Root Region Scan ->
|                             |  Concurrent Mark (SATB) -> Remark (STW) -> Cleanup
+--------------+--------------+
               |
               v
+-----------------------------+
| Mixed GCs                   |  young regions + old regions with the most garbage
+--------------+--------------+
               |
   evacuation fails / no free regions?
               | yes
               v
        Full GC (stop-the-world fallback, parallel since Java 10)
```

- **Write barriers:** a pre-write barrier records old values for SATB (snapshot-at-the-beginning) marking, and a post-write barrier updates remembered sets so a region can be collected without scanning the whole heap.
- **Pause goal:** G1 sizes the young generation and picks how many old regions to include so that the pause stays near `MaxGCPauseMillis`. It is a goal, not a guarantee.
- **Humongous objects:** an object at or above 50% of a region size is allocated in dedicated contiguous regions, which can trigger early concurrent cycles and fragmentation.

### ZGC cycle (non-generational phases; the generational mode runs young and old cycles)

```
Pause Mark Start (STW, tiny)
        |
        v
Concurrent Mark  ---- application keeps running
        |
        v
Pause Mark End (STW, tiny)
        |
        v
Concurrent Process Non-Strong References
        |
        v
Concurrent Select Relocation Set  (choose pages with most garbage)
        |
        v
Pause Relocate Start (STW, tiny)
        |
        v
Concurrent Relocate  ---- objects move while the app runs; load barrier fixes stale pointers
```

- **Colored pointers and load barrier:** metadata bits in the reference tell the JVM whether the pointer is current. On every reference load from the heap, a load barrier checks the bits. If the pointer is stale, a slow path remaps or relocates the object and "self-heals" the reference. This lets objects move while threads run.
- **Pauses** only handle root scanning, so they do not grow with heap size or live set.
- **Generational ZGC (Java 21+):** separate young and old generations, so short-lived garbage is reclaimed cheaply. It adds store barriers and remembered sets. In Java 23 the generational mode became the default for ZGC, and the non-generational mode was removed in a later release (JEP 474 and JEP 490; verify exact JDK numbers).

**Key Takeaway:** G1 pauses to copy objects in parallel and bounds the pause by choosing what to collect. ZGC does almost all work concurrently using barriers, trading CPU and memory for tiny pauses.

---

## 4. Architecture and Components

| Component | Collector | Responsibility | What breaks if it misbehaves |
|---|---|---|---|
| Region | G1, ZGC | Fixed-size unit of heap (G1: 1 to 32 MB; ZGC pages: small 2 MB, medium 32 MB, large per object) | Wrong sizing causes humongous allocations (G1) or large-page waste (ZGC) |
| Remembered set and card table | G1 | Tracks cross-region references so one region can be collected alone | Large remembered sets raise pause time and memory |
| Collection set (CSet) | G1 | Regions chosen for evacuation in a pause | Too large a CSet exceeds the pause goal |
| Concurrent refinement threads | G1 | Process dirty cards in the background | If they fall behind, application threads do the work and slow down |
| SATB marking | G1 | Consistent snapshot of liveness while the app mutates objects | Marking too late leads to evacuation failure and Full GC |
| IHOP controller | G1 | Decides when to start concurrent marking (adaptive since Java 9) | Starting late causes Full GC; early wastes CPU |
| Colored pointer | ZGC | Metadata bits inside the reference | Not compatible with compressed oops, so memory per object is larger |
| Load barrier | ZGC | Code run on reference loads to heal stale pointers | Adds some throughput cost on read-heavy code |
| Forwarding table | ZGC | Maps old to new object address during relocation | Memory overhead during relocation |
| Allocation stall | ZGC | Application thread waits when the heap runs out before GC frees memory | Latency spikes; fix with more heap or fewer allocations |
| Soft max heap | ZGC | `-XX:SoftMaxHeapSize` target below the hard max | Lets GC be more aggressive without capping the maximum |

---

## 5. Visual Flow

```
 +-------------------+      +--------------------+      +--------------------+
 | Request thread    | ---> | Allocate in TLAB   | ---> | Eden / young space |
 +-------------------+      +--------------------+      +---------+----------+
                                                                  |
                                       young space full           v
                                                        +--------------------+
                                                        | Young collection   |
                                                        +---------+----------+
                                                                  |
                        +-----------------+-----------------------+
                        |                                         |
                        v                                         v
            +-----------------------+                 +------------------------+
            | G1: STW parallel copy |                 | ZGC: concurrent        |
            | pause = f(live set,   |                 | relocation, tiny pause |
            | goal)                 |                 | = f(roots)             |
            +-----------+-----------+                 +-----------+------------+
                        |                                         |
                        +--------------------+--------------------+
                                             v
                                +--------------------------+
                                | Survivors promoted to old|
                                | Old garbage found by     |
                                | concurrent marking       |
                                +--------------------------+
```

**Key Takeaway:** Both collectors reclaim young objects first. The difference is whether copying happens inside a pause (G1) or beside the application (ZGC).

---

## 6. Code Examples

### Basic (Java 8+): which collector is active?

```java
import java.lang.management.GarbageCollectorMXBean;
import java.lang.management.ManagementFactory;

public class WhichGc {
    public static void main(String[] args) {
        // Each active collector exposes an MXBean; the names reveal the algorithm
        // (G1: "G1 Young Generation" / "G1 Old Generation"; ZGC bean names differ by JDK version)
        for (GarbageCollectorMXBean gc : ManagementFactory.getGarbageCollectorMXBeans()) {
            System.out.printf("%s -> collections=%d, totalTimeMs=%d%n",
                    gc.getName(), gc.getCollectionCount(), gc.getCollectionTime());
        }
    }
}
```

Run with: `java -XX:+UseG1GC WhichGc` and `java -XX:+UseZGC WhichGc` (Java 17+) and compare the names.

### Intermediate (Java 11+): see the pauses your threads feel

```java
import java.util.ArrayList;
import java.util.List;

public class AllocationChurn {
    // volatile sink stops the JIT from removing the "unused" allocation
    private static volatile Object sink;

    public static void main(String[] args) {
        List<byte[]> retained = new ArrayList<>();   // long-lived data: gets promoted to old generation
        long worstStallNs = 0;

        for (int i = 0; i < 5_000_000; i++) {
            long t0 = System.nanoTime();
            sink = new byte[1024];                   // short-lived garbage: dies young
            if (i % 50 == 0) {
                retained.add(new byte[1024]);        // small fraction survives
            }
            long dt = System.nanoTime() - t0;        // a large dt means this thread was stopped (GC or safepoint)
            if (dt > worstStallNs) {
                worstStallNs = dt;
            }
        }
        System.out.printf("retained ~%d MB, worst stall seen by the app thread = %.2f ms%n",
                retained.size() / 1024, worstStallNs / 1_000_000.0);
    }
}
```

```bash
# Compare both collectors on the same 512 MB heap and read the GC logs
java -Xmx512m -XX:+UseG1GC -Xlog:gc:stdout AllocationChurn
java -Xmx512m -XX:+UseZGC  -Xlog:gc:stdout AllocationChurn   # Java 17+; add -XX:+ZGenerational on Java 21
```

This is a rough indicator only. Use a realistic load test for decisions.

### Production-grade (Java 11, Spring Boot 2.x): log slow GCs and expose metrics

```java
import com.sun.management.GarbageCollectionNotificationInfo;
import java.lang.management.GarbageCollectorMXBean;
import java.lang.management.ManagementFactory;
import javax.annotation.PostConstruct;               // Spring Boot 3: jakarta.annotation.PostConstruct
import javax.management.Notification;
import javax.management.NotificationEmitter;
import javax.management.openmbean.CompositeData;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Component;

@Component
public class GcEventLogger {

    private static final Logger log = LoggerFactory.getLogger(GcEventLogger.class);
    private static final long WARN_MS = 200;         // keep in line with MaxGCPauseMillis and your SLO

    @PostConstruct
    public void register() {
        for (GarbageCollectorMXBean bean : ManagementFactory.getGarbageCollectorMXBeans()) {
            // Not every bean is a notification emitter, so check first (Java 11 style cast)
            if (bean instanceof NotificationEmitter) {
                ((NotificationEmitter) bean).addNotificationListener(this::onGc, null, null);
            }
        }
    }

    private void onGc(Notification n, Object handback) {
        if (!GarbageCollectionNotificationInfo.GARBAGE_COLLECTION_NOTIFICATION.equals(n.getType())) {
            return;
        }
        GarbageCollectionNotificationInfo info =
                GarbageCollectionNotificationInfo.from((CompositeData) n.getUserData());
        long ms = info.getGcInfo().getDuration();    // meaning differs per bean for concurrent collectors (verify)
        if (ms >= WARN_MS) {
            // Structured fields make this searchable in your log platform
            log.warn("slow_gc name={} action={} cause={} durationMs={}",
                    info.getGcName(), info.getGcAction(), info.getGcCause(), ms);
        } else {
            log.debug("gc name={} cause={} durationMs={}", info.getGcName(), info.getGcCause(), ms);
        }
    }
}
```

```yaml
# application.yml - Micrometer already binds JVM GC metrics in Spring Boot; just expose them
management:
  endpoints:
    web:
      exposure:
        include: health,prometheus,metrics
```

```dockerfile
# Dockerfile (Java 21): container-aware sizing plus GC logging and a heap dump on OOM
FROM eclipse-temurin:21-jre
COPY app.jar /app/app.jar
# Percentages leave headroom for metaspace, thread stacks and direct buffers.
# Initial = max avoids heap resizing.
ENV JAVA_OPTS="-XX:InitialRAMPercentage=70 -XX:MaxRAMPercentage=70 \
 -XX:+UseZGC -XX:+ZGenerational \
 -Xlog:gc*:file=/var/log/gc.log:time,uptime,level,tags:filecount=5,filesize=20m \
 -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/dumps"
ENTRYPOINT ["sh","-c","exec java $JAVA_OPTS -jar /app/app.jar"]
```

For G1 replace the two ZGC flags with `-XX:+UseG1GC -XX:MaxGCPauseMillis=200`.

---

## 7. Real Production Example

An illustrative design for a banking platform (not a statement about any specific project): one platform, two workloads, two collectors.

| Workload | Need | Choice | Why |
|---|---|---|---|
| Nightly credit-risk stress-test batch | Maximum throughput, large heap, nobody waits on a single pause | G1 (or Parallel for pure batch), tuned region size | Large exposure arrays can become humongous objects, so raise `-XX:G1HeapRegionSize` or load data in chunks |
| Real-time sanctions / AML screening API | p99 under `[my number]` ms during market hours | ZGC (Java 21 generational) | Pauses stay tiny even with a large in-memory watch-list cache |
| Payment orchestration (moderate heap, steady load) | Predictable behaviour, low operations cost | G1 with default settings | Good enough; fewer moving parts |

```
 Client --> API Gateway --> Screening service (ZGC, 12 GB heap, in-memory watch-list cache)
                    |
                    +--> Payment service (G1, 4 GB heap)

 Batch scheduler --> Stress-test job (G1, 32 GB heap, runs 01:00-04:00)

 All services: Micrometer -> Prometheus -> Grafana + alert on GC time share and max pause
```

**Outcome to aim for:** switch the screening service from G1 to ZGC behind a canary at 5% traffic, compare p99 and CPU for a week, then promote. The rollback is a JVM flag change.

---

## 8. Design Decisions and Alternatives

| Option | Pros | Cons | Choose when | Avoid when |
|---|---|---|---|---|
| G1 (default) | Mature, balanced, compressed oops, tunable pause goal | Pauses grow with live set; Full GC fallback; humongous object issues | Most services, 2 GB to ~30 GB heaps | Strict sub-10 ms p99 on large heaps |
| ZGC (generational, Java 21+) | Tiny pauses regardless of heap; handles huge heaps; little tuning | More CPU and memory, no compressed oops, needs headroom | Latency-critical APIs, large caches | Tiny containers, CPU-bound batch where throughput rules |
| Parallel | Highest throughput for batch | Long stop-the-world pauses | Offline batch jobs | Anything interactive |
| Shenandoah | Low pause, concurrent compaction | Not in every JDK vendor build | Alternative to ZGC where available (verify vendor) | Where ZGC is available and preferred |
| Serial | Smallest footprint | Single-threaded pauses | Tiny containers, CLI tools | Servers |
| Epsilon (no-op) | Zero GC overhead | Never frees memory | Short-lived tests and benchmarks | Production |

**What would make me reverse the decision:** ZGC showing allocation stalls or CPU cost that exceeds the latency benefit, or the SLA relaxing so that G1's cheaper footprint wins.

**Key Takeaway:** Decide with a load test and GC logs on your own workload, not with a benchmark from the internet.

---

## 9. Failure Modes and Resilience

| What fails | How I detect it | Blast radius | Mitigation | Rollback |
|---|---|---|---|---|
| G1 evacuation failure, then Full GC ("to-space exhausted") | GC log shows `Pause Full`; latency spike of seconds | All requests on that instance | Lower IHOP, raise `G1ReservePercent`, add heap, reduce allocation | Revert flags, redeploy previous config |
| Humongous allocation storm (G1) | Many "Humongous" entries; frequent concurrent cycles | Instance-level latency | Increase region size, chunk large arrays, reuse buffers | Revert region size |
| ZGC allocation stall | `Allocation Stall` in GC log; p99 jumps | Instance-level | More heap, higher `ConcGCThreads`, cut allocation rate | Switch back to G1 via flag |
| Memory leak (old gen grows after each GC) | Rising `jvm_gc_live_data_size_bytes`, eventual OOM | Gradual, then all instances | Heap dump, find GC root, fix leak | Roll back the release that introduced it |
| Container OOMKilled although heap is fine | Exit code 137; heap low but RSS high | Pod restarts | Lower `MaxRAMPercentage`, cap direct memory and threads | Restore previous limits |
| `System.gc()` calls (libraries, RMI) | GC cause "System.gc()" in logs | Periodic full pauses | `-XX:+DisableExplicitGC` or `-XX:+ExplicitGCInvokesConcurrent` | Remove flag if a library needs it |
| CPU throttling in Kubernetes | Concurrent GC threads starved, pauses grow | Latency across the pod | Raise CPU limit, avoid tiny limits with ZGC | Restore limits |

**Key Takeaway:** Most GC incidents are caused by allocation rate, live-set growth or container sizing, not by the collector itself.

---

## 10. Security and Compliance

- **Heap dumps contain secrets:** passwords, tokens, PAN and PII sit in plain text in a `.hprof`. Store dumps on an encrypted volume with restricted access and short retention. Never attach them to tickets.
- **GC logs:** safe to share (no object contents), but they reveal capacity and load patterns, so treat them as internal.
- **JMX and diagnostic ports:** do not expose remote JMX without authentication and TLS. Prefer `jcmd` inside the pod and Actuator behind the gateway.
- **Sensitive data in memory:** a GC does not wipe freed memory. For secrets use `char[]` and clear it after use (String is immutable and pooled).
- **Audit and compliance:** keep GC and incident evidence for post-incident reviews. Document JVM flags as part of the change record.
- **Denial of service:** unbounded request bodies or caches can drive allocation until OOM, so enforce size limits and bounded caches.

**Key Takeaway:** The main GC-related risk is data exposure through heap dumps and diagnostic endpoints.

---

## 11. Observability, Performance and Capacity

| Signal | Metric (Micrometer to Prometheus) | Alert idea |
|---|---|---|
| Pause time | `jvm_gc_pause_seconds_max`, `_sum`, `_count` | Max pause above your SLO budget for 5 minutes |
| GC time share | `sum(rate(jvm_gc_pause_seconds_sum[5m]))` | Above 5% of wall time (tune for your service) |
| Live set after GC | `jvm_gc_live_data_size_bytes` vs `jvm_gc_max_data_size_bytes` | Ratio above 0.7 and rising |
| Allocation and promotion | `jvm_gc_memory_allocated_bytes_total`, `jvm_gc_memory_promoted_bytes_total` | Sudden rise in promotion rate |
| Heap and non-heap | `jvm_memory_used_bytes{area=...}` | Metaspace growing without bound |
| Container memory | `container_memory_working_set_bytes` | Close to the limit |

**Performance considerations**

| Area | G1 | ZGC |
|---|---|---|
| CPU | Barriers plus parallel pauses | Barriers plus concurrent threads that compete with the app |
| Memory | Remembered sets and a reserve; compressed oops up to about 32 GB | No compressed oops, so objects are larger; needs headroom |
| Time complexity | Pause roughly proportional to live data copied | Pause roughly proportional to root set size |
| Network and caching | Long pauses cause timeouts and retry storms | Tiny pauses avoid timeouts, but allocation stalls can still hurt |
| Thread usage | `ParallelGCThreads` for pauses, `ConcGCThreads` for marking | `ConcGCThreads` for all concurrent phases |

**Back-of-envelope (rules of thumb, verify with a load test):**
- Allocation rate = requests per second x bytes allocated per request. Example: 5,000 RPS x 50 KB = about 250 MB/s.
- With a 1 GB young generation, a young collection happens roughly every 4 seconds. A smaller young generation means more frequent but shorter pauses.
- Size heap so live set after GC is about 30 to 50% of the heap for G1. ZGC needs more headroom (often 2 to 3 times live set) so it can finish a cycle before the heap fills.
- The first bottleneck is usually allocation rate, then live-set growth, then CPU for concurrent GC threads.

---

## 12. Version Evolution

| Java | G1 / ZGC state | Notes for migration |
|---|---|---|
| 8 | Parallel GC is default; G1 available | Old flags like `-XX:+PrintGCDetails` are the logging style |
| 11 (LTS) | G1 default (since 9); ZGC experimental (JEP 333); Epsilon added | Unified logging `-Xlog:gc*`; legacy `-XX:+PrintGC*` flags are removed or warn (verify per flag); CMS deprecated |
| 14 to 15 | CMS removed (14); ZGC production-ready (15, JEP 377); Shenandoah production in OpenJDK builds | Any `-XX:+UseConcMarkSweepGC` is ignored with a warning |
| 17 (LTS) | G1 default; ZGC production (non-generational); concurrent stack processing makes ZGC pauses sub-millisecond | Spring Boot 3 requires Java 17+ |
| 21 (LTS) | Generational ZGC (JEP 439): `-XX:+UseZGC -XX:+ZGenerational` | Best ZGC for most services; virtual threads available |
| 23 to 25 | Generational mode becomes the default for ZGC; the non-generational mode is removed later (verify exact JDK numbers) | On Java 25 (LTS) `-XX:+UseZGC` means generational ZGC |

**Migrating 11 to 17 or 21:** keep G1 on the first upgrade, replace removed flags and logging options, compare GC logs and p99 before and after, then trial ZGC on a canary.

---

## 13. Testing Strategy

- **Load test with production flags:** same heap, same container CPU and memory limits, same JVM version. GC behaviour on a laptop with 16 cores does not predict a 2-CPU pod.
- **Soak test (12 to 24 hours):** reveals leaks and slow old-gen growth that short tests miss.
- **Realistic data shapes:** production-size caches and request payloads. Tiny test data hides humongous allocations and promotion.
- **Gate in CI or pre-prod:** parse GC logs and fail if max pause or GC time share exceeds thresholds.
- **Chaos checks:** reduce memory limit, inject a burst of traffic, call `System.gc()` and observe recovery.
- **What not to mock:** the JVM and the container. Microbenchmarks (JMH) are poor tools for judging GC, so use end-to-end tests.

---

## 14. Migration and Modernisation

1. **Baseline:** collect GC logs and p50/p95/p99 for two weeks on the current JVM.
2. **Upgrade the JDK first, keep the collector:** Java 11 to 17 or 21 with G1. Fix flags and logging.
3. **Canary the new collector:** route 5% of traffic (or one instance) to ZGC. Compare p99, CPU, memory and error rate.
4. **Roll out gradually** by service tier: latency-critical first, batch last (batch often stays on G1 or Parallel).
5. **Rollback:** a flag change plus restart. Keep the old flags in version control.
6. **Risks:** higher memory per pod, CPU contention in small containers, and third-party agents that assume a certain collector.

---

## 15. Common Mistakes

| Wrong approach | Problem and production impact | Correct approach |
|---|---|---|
| Copying a long list of JVM flags from a blog | Flags conflict with defaults or are obsolete; unpredictable behaviour | Start from defaults, change one flag at a time with evidence |
| `-Xmx` equal to the container memory limit | Off-heap memory pushes the process over the limit, so Kubernetes kills it (exit 137) | Use `MaxRAMPercentage` of about 70 to 75 and leave headroom |
| Setting `MaxGCPauseMillis` very low (for example 10) on G1 | G1 shrinks the young generation, so collections become frequent and throughput drops | Set a realistic goal or move to ZGC |
| Calling `System.gc()` "to be safe" | Forces full or concurrent cycles and hurts latency | Remove it; use `DisableExplicitGC` if a library calls it |
| Switching to ZGC on a tiny heap or 1 CPU pod | Concurrent threads starve the app; allocation stalls | Give ZGC enough CPU and headroom, or stay on G1 |
| Unbounded caches and static maps | Live set grows until OOM; GC time rises first | Bounded caches with eviction (for example Caffeine) |
| Allocating huge arrays per request | Humongous allocations on G1 | Stream, chunk, or reuse buffers |
| Judging GC by average pause | Hides the tail that users feel | Track max and percentiles |

---

## 16. Best Practices

- **Measure first:** enable GC logging in every environment (`-Xlog:gc*` with file rotation).
- **Size deliberately:** same initial and max heap, percentage-based sizing in containers, headroom for off-heap.
- **Reduce allocation:** it is the cheapest GC tuning (avoid boxing in hot paths, reuse buffers, avoid large temporary lists).
- **Thread safety:** do not hold large shared mutable structures; prefer immutable snapshots that GC can drop.
- **Scalability:** scale out to smaller heaps instead of one huge heap when ZGC is not an option.
- **Logging and monitoring:** dashboards for pause, GC time share, live set and promotion; alerts on trends.
- **Heap dumps on OOM** to an encrypted volume, with retention limits.
- **Review JVM flags** in code review like application code, and document why each exists.

---

## 17. When to Use and When NOT to Use

**Use G1 when:**
- Heap is 2 to ~30 GB and a p99 of tens of ms is acceptable.
- You want the safe default with low operational risk (most Spring Boot services).
- Containers are small or CPU is limited.

**Use ZGC when:**
- p99 or max latency must stay in single-digit milliseconds.
- Heap is large (tens of GB to TB), for example in-memory caches or reference-data stores.
- You are on Java 21+ (generational ZGC) and have CPU and memory headroom.

**Do NOT use ZGC when:**
- The pod is tiny (1 CPU, under 2 GB) or heavily CPU-throttled.
- The workload is offline batch where throughput matters and pauses do not.

**Do NOT tune G1 aggressively when** you have not read the GC logs. Most problems are allocation or leak problems.

---

## 18. Comparison Table

| Feature | G1 | ZGC (gen, Java 21+) | Parallel | Shenandoah |
|---|---|---|---|---|
| Advantages | Balanced, mature, default | Tiny pauses, huge heaps | Best throughput | Low pause, concurrent compaction |
| Disadvantages | Pauses scale with live set; tuning for humongous | More CPU and memory; no compressed oops | Long pauses | Vendor build availability |
| Performance | Good throughput, moderate pauses | Slightly lower throughput, lowest pauses | Highest throughput | Close to ZGC |
| Best use case | General services | Latency-critical, large heaps | Offline batch | Low-latency where available |

**Real-life analogy:** G1 is a road crew that closes one section of road at a time for a short, planned repair (a pause with a time budget). ZGC repaves while traffic keeps flowing on a moving detour: drivers barely notice, but the road needs extra width (memory) and more workers (CPU).

---

## 19. My Project Story (STAR)

Replace the placeholders with your real facts before an interview.

- **Situation:** [service name] on Java 11 with G1 showed [symptom, for example p99 spikes of [my number] ms] during [peak window].
- **Decision and why:** I read the GC logs and found [cause, for example humongous allocations or evacuation failures]. I chose [action: fix allocation, tune G1, or trial ZGC on Java 21] because [evidence].
- **Result:** p99 improved from [my number] to [my number] ms, with CPU change of [my number].
- **What I would do differently:** [for example add GC alerts earlier, add a soak test to the pipeline].

**3-line spoken version:** "Our [service] had latency spikes in peak hours. GC logs showed [cause], so I [action]. p99 dropped from [x] to [y] and we added GC alerts so we would catch it earlier."

---

## 20. Leadership Angle

- **Mentoring a junior:** teach them to read one GC log line (cause, before-after sizes, duration) and to ask "what is the allocation rate?" before touching flags.
- **Code review checks:** unbounded collections, large per-request allocations, `System.gc()`, `finalize()`, ThreadLocal use in pools, caches without eviction.
- **Team standard:** GC logging on everywhere, dashboards and alerts from a shared template, JVM options in version control, and a rule that every flag change needs a before-and-after comparison.
- **Governance:** keep a short "JVM runbook" with collector choice per service tier.

---

## 21. Myths and Wrong Answers

| Common wrong statement | Correction |
|---|---|
| "ZGC is always better than G1" | ZGC trades CPU and memory for low pauses. For many services G1 is cheaper and good enough |
| "ZGC has no pauses" | It has pauses, typically tiny and not tied to heap size |
| "Garbage collection means no memory leaks" | Leaks are objects still referenced (static maps, caches, listeners, ThreadLocals) |
| "`System.gc()` frees memory immediately" | It is only a request, and it often hurts latency |
| "`MaxGCPauseMillis` guarantees the pause" | It is a goal; G1 can exceed it |
| "More heap always means better performance" | More heap can mean longer pauses with some collectors and wasted cost |
| "G1 has no Full GC" | G1 falls back to a stop-the-world Full GC on evacuation failure |
| "The JVM uses G1 on every machine" | On a small machine (fewer than 2 CPUs or about 1.8 GB memory) the JVM picks Serial by default |

---

## 22. Numbers to Remember

| Item | Value |
|---|---|
| G1 default since | Java 9 (JEP 248) |
| G1 region size | 1 to 32 MB, power of two, about 2048 regions target |
| Humongous object | 50% or more of a region |
| `MaxGCPauseMillis` default | 200 ms (goal) |
| IHOP default | 45% (adaptive since Java 9) |
| `G1ReservePercent` default | 10% |
| G1 young size range | 5% to 60% of heap |
| ZGC status | Experimental Java 11, production Java 15, generational Java 21 |
| ZGC heap range | 8 MB to 16 TB |
| ZGC page sizes | small 2 MB, medium 32 MB, large (per object) |
| Compressed oops limit | Around 32 GB heap (G1 only; not with ZGC) |
| `MaxRAMPercentage` default | 25% |
| Server-class machine for G1 default | 2+ CPUs and about 1.8 GB memory, else Serial |
| CMS removed | Java 14 |

---

## 23. Answer Ladder

**Question: "G1 or ZGC, which would you choose?"**

| Level | Answer |
|---|---|
| Junior | "ZGC is newer and faster, G1 is the default." |
| Mid | "G1 balances pauses and throughput. ZGC gives very low pauses for big heaps." |
| Senior | "I start with G1 and measure. If p99 pauses break the SLO and logs show the pauses are from GC, I canary ZGC on Java 21, compare p99, CPU and memory, and keep the rollback as a flag. For batch I would stay on G1 or Parallel." |

---

## 24. Speak It

**30-second answer (about 90 words):**
"G1 is the default collector since Java 9. It splits the heap into regions, collects the regions with the most garbage first, and aims for a pause goal, 200 milliseconds by default. ZGC does almost all its work concurrently using load barriers, so pauses stay tiny, typically under a millisecond, whatever the heap size. The cost is more CPU and memory. I start with G1, read the GC logs, and move latency-critical services to generational ZGC on Java 21 if the data shows pauses hurting the SLA."

**60-second answer (about 170 words):**
"G1 and ZGC solve the same problem with different trade-offs. G1 is region-based and generational. Young collections and mixed collections copy live objects inside a stop-the-world pause, and G1 chooses which regions to collect so the pause stays near the goal. It is mature, supports compressed oops, and is the right default for most Spring Boot services. Its weak spots are humongous objects and evacuation failure, which fall back to a Full GC.

ZGC uses colored pointers and load barriers so it can relocate objects while the application runs. Pauses only cover root scanning, so they stay tiny and do not grow with heap size. Since Java 21 the generational mode makes it efficient for most workloads. The cost is extra CPU, more memory, and the need for headroom, otherwise you get allocation stalls.

In my work with [service] I [project hook]. I choose with a canary and load test, not with opinion, and I keep the rollback as a JVM flag."

**TL;DR**

| Topic | Summary |
|---|---|
| Purpose | Reclaim unreachable objects with controlled pauses |
| Internal working | G1: regions, SATB marking, STW evacuation. ZGC: colored pointers, load barrier, concurrent relocation |
| Best for | G1: general services. ZGC: low-latency and large heaps |
| Avoid | ZGC on tiny or CPU-starved pods; aggressive G1 tuning without logs |
| Advantages | G1: balanced and mature. ZGC: tiny pauses at any size |
| Disadvantages | G1: pauses scale with live set. ZGC: CPU, memory, headroom |
| Performance | G1 higher throughput; ZGC lower latency |
| Interview keyword | Pause goal, humongous, SATB, colored pointers, load barrier, allocation stall |

---

## 25. Related Topics and Resources

**Related topics:** JVM memory model and tuning, Kubernetes JVM sizing, Micrometer and Prometheus alerting, Virtual Threads and allocation, Java memory leaks and heap dump analysis.

**Official documentation**
- Oracle Java SE GC Tuning Guide (docs.oracle.com, Java 21 "Garbage Collector Tuning")
- JEP 248 (G1 default), JEP 377 (ZGC production), JEP 439 (Generational ZGC): openjdk.org/jeps/248, /377, /439
- OpenJDK ZGC wiki: wiki.openjdk.org/display/zgc/Main

**Books and articles**
- *Optimizing Java* (Evans, Gough, Newland)
- *Java Performance* (Scott Oaks)
- Aleksey Shipilev, "JVM Anatomy Quarks" (search that title)

**Videos (search phrases)**
- YouTube channel "Inside Java": search "Generational ZGC Inside Java"
- Search "Per Liden ZGC talk" and "Monica Beckwith G1 garbage collector talk"

**Tools**
- GCeasy (gceasy.io) and GCViewer for log analysis; JDK Flight Recorder and `jcmd`

Verify every link before relying on it.

---
---

# PART 2 - JVM Garbage Collectors (G1GC vs ZGC) Q&A Bank

## A. Interview Questions

**Q1. What does a garbage collector do and how does it decide an object is garbage?**
Expected: It finds objects not reachable from GC roots (thread stacks, statics, JNI handles) and reclaims their memory. Reachability, not reference counting, is used, so cycles are collected.
Follow-up: *Can a cyclic structure leak?* Only if something reachable still points into it; the cycle itself does not prevent collection.

**Q2. Why generational collection?**
Expected: Most objects die young (generational hypothesis). Collecting only the young generation is cheap and frequent, while the old generation is collected rarely.
Follow-up: *What goes wrong if the young generation is too small?* Premature promotion and frequent young collections.

**Q3. How does G1 work in one minute?**
Expected: Region-based heap; young and mixed collections evacuate live objects in parallel during a pause; a concurrent SATB marking cycle finds garbage in old regions; pause goal drives how many regions are collected.
Follow-up: *What is IHOP?* The heap occupancy threshold at which concurrent marking starts (adaptive, 45% default).

**Q4. What is a humongous object and why does it matter?**
Expected: An allocation of 50% or more of a G1 region. It gets contiguous regions, is expensive to allocate and can trigger early concurrent cycles and fragmentation.
Follow-up: *How do you fix it?* Raise region size, chunk or stream the data, reuse buffers.

**Q5. What is a "to-space exhausted" or evacuation failure?**
Expected: G1 ran out of free regions to copy survivors into during a collection. It then falls back to a slow Full GC.
Follow-up: *Mitigation?* Start marking earlier (lower IHOP), raise reserve, add heap, cut allocation rate.

**Q6. How does ZGC achieve tiny pauses?**
Expected: Colored pointers plus load barriers let it mark and relocate concurrently. Pauses only scan roots, so they do not scale with heap or live set.
Follow-up: *What is the price?* Barrier overhead, more CPU for concurrent threads, more memory, no compressed oops.

**Q7. What is a load barrier?**
Expected: Code the JVM inserts on loading a reference from the heap. It checks the pointer color; if stale, it remaps or relocates and updates the reference (self-healing).
Follow-up: *Difference from G1 barriers?* G1 uses write barriers (SATB and remembered sets).

**Q8. What is generational ZGC and why was it added?**
Expected: Java 21 (JEP 439) splits ZGC into young and old generations so short-lived objects are collected cheaply, reducing CPU and headroom needs.
Follow-up: *How do you enable it on 21?* `-XX:+UseZGC -XX:+ZGenerational`.

**Q9. What is an allocation stall?**
Expected: Application threads wait for memory because allocation outpaced concurrent collection. It shows as latency spikes in ZGC.
Follow-up: *Fix?* More heap, more concurrent threads, less allocation.

**Q10. How do you pick a collector?**
Expected: Define the SLO, measure with GC logs under realistic load, start with G1, move to ZGC if pauses break the SLO and resources allow, use Parallel for pure batch.
Follow-up: *What do you compare?* p99 and max latency, throughput, CPU, memory per pod.

**Q11. G1 or ZGC for a 2 GB, 1-CPU container?**
Expected: G1 (or even Serial if 1 CPU); ZGC's concurrent threads would compete with the app.
Follow-up: *Which does the JVM choose by default there?* Serial, because it is not a "server-class machine".

**Q12. How do you size the heap in Kubernetes?**
Expected: Use `MaxRAMPercentage` (about 70 to 75), set initial equal to max, leave room for metaspace, thread stacks and direct buffers.
Follow-up: *Why not `-Xmx` equals the limit?* Off-heap memory pushes the process past the cgroup limit, so it is OOMKilled.

**Q13. How do you find a memory leak?**
Expected: Watch live-set after GC trend, take a heap dump, analyze the dominator tree (Eclipse MAT), find the GC root path.
Follow-up: *Common causes?* Static collections, unbounded caches, ThreadLocals in pools, listeners.

**Q14. What does `-XX:+DisableExplicitGC` do and when to use it?**
Expected: Ignores `System.gc()`. Use when libraries (for example RMI) trigger periodic full collections.
Follow-up: *Alternative?* `-XX:+ExplicitGCInvokesConcurrent`.

**Q15. How do you read a GC log line?**
Expected: Example: `Pause Young (Normal) (G1 Evacuation Pause) 1024M->312M(2048M) 15.2ms`: type, cause, heap before and after (capacity), duration.
Follow-up: *Which lines are red flags?* `Pause Full`, `To-space exhausted`, long Remark or Cleanup pauses, ZGC `Allocation Stall`.

**Q16. Soft, weak and phantom references: relation to GC?**
Expected: Soft are cleared under memory pressure (caches), weak at the next GC (canonical maps), phantom for post-mortem cleanup (Cleaner). Finalizers are deprecated for removal.
Follow-up: *Why avoid finalize()?* Unpredictable, slows GC, can resurrect objects.

**Q17. What changed from Java 8 to 21 in GC?**
Expected: Default moved from Parallel to G1 (9), CMS removed (14), ZGC and Shenandoah production (15), generational ZGC (21), unified logging (9).
Follow-up: *Migration risk?* Removed or renamed flags and logging options.

**Q18. How do virtual threads affect GC?**
Expected: They are heap objects with stack chunks; many virtual threads can increase allocation and live set, so monitor heap and GC.
Follow-up: *Impact on collector choice?* Not a reason to change by itself; measure.

## B. Scenario-Based Questions

**S1. p99 spikes every few minutes on a G1 service. What do you do?**
- Clarify: spike duration, time correlation, recent change, heap and CPU limits.
- Approach: read GC log; check pause types and causes, humongous entries, Full GC; correlate with allocation rate and deployments.
- Trade-offs: tune G1 (IHOP, region size) vs reduce allocation vs move to ZGC.
- Risks: changing flags blindly; fix the cause and verify on a canary.

**S2. Pods restart with exit code 137, heap graphs look fine.**
- Clarify: limit vs `MaxRAMPercentage`, thread count, direct buffers.
- Approach: check native memory (`-XX:NativeMemoryTracking=summary`), thread stacks, metaspace, direct memory.
- Fix: lower heap percentage, cap direct memory and threads, raise limit.
- Risk: raising only the limit hides growth.

**S3. How would you optimise a batch that loads 20 million records and runs GC for 30% of its time?**
- Approach: confirm with GC logs; use Parallel or G1 with a large fixed heap; stream and chunk data; avoid humongous arrays; use primitive collections.
- Trade-offs: bigger heap reduces GC frequency but increases pause length; batch does not care about pauses.
- Risk: data skew creating large objects.

**S4. After moving to ZGC, p99 improved but CPU rose 20%. Keep it?**
- Clarify: cost per node vs SLA benefit.
- Approach: compare cost of extra capacity with the SLA breach cost; check allocation rate and try generational ZGC or reduce allocation.
- Decision: keep if the SLA requires it; otherwise G1.

**S5. Heap usage grows slowly and old gen never shrinks. Troubleshoot.**
- Approach: confirm live set trend; heap dumps at two points; compare histograms; find retained paths; fix; add a bounded cache or eviction.
- Short-term: scheduled restart documented as debt with an owner.

**S6. Design JVM settings and monitoring for a latency-critical payments API on Kubernetes.**
- See Section D below.

**S7. A library calls `System.gc()` every hour and causes a spike.**
- Identify with GC cause logging; add `-XX:+DisableExplicitGC` or `ExplicitGCInvokesConcurrent`; for RMI set `sun.rmi.dgc.server.gcInterval`; verify nothing depends on explicit GC (direct buffer cleanup).

## C. Code Puzzles

**Puzzle 1: eligibility**
```java
Object a = new Object();   // O1
Object b = a;
a = null;
// Is O1 eligible for GC here?
```
Answer: No. `b` still references O1. It becomes eligible only after `b = null` (or `b` goes out of scope and is not live).

**Puzzle 2: weak reference**
```java
Object o = new Object();
java.lang.ref.WeakReference<Object> w = new java.lang.ref.WeakReference<>(o);
o = null;
System.gc();
System.out.println(w.get());
```
Answer: Most likely prints `null`, but it is not guaranteed because `System.gc()` is only a request and the JIT may keep `o` alive in compiled frames. Never rely on it for correctness.

**Puzzle 3: humongous array**
With `-XX:G1HeapRegionSize=4m`, is `new byte[2 * 1024 * 1024]` humongous?
Answer: Yes. The array is slightly more than 2 MB including the header, which is at least 50% of a 4 MB region.

**Puzzle 4: ThreadLocal in a pool**
```java
static final ThreadLocal<byte[]> BUF = ThreadLocal.withInitial(() -> new byte[10_000_000]);
// used inside tasks running on a fixed pool of 200 threads, never removed
```
Answer: Up to 200 x 10 MB = about 2 GB stays live for as long as the threads live (also risk of classloader leaks). Fix: use `BUF.remove()` in `finally`, or avoid per-thread large buffers.

## D. Design Round Prompt

**Design the JVM configuration and monitoring for a payments API: p99 under 50 ms, 10,000 RPS, Kubernetes, Java 21.**

- **Requirements:** p99 < 50 ms, 99.95% availability, 10,000 RPS peak, stateless service with small in-memory caches.
- **Scale numbers:** assume 20 KB allocated per request gives 200 MB/s; 6 pods give about 33 MB/s each, which is easy for either collector.
- **Components:** pods with 4 CPUs and 8 GB, `MaxRAMPercentage=70`, initial equals max, generational ZGC on a canary and G1 on the rest, GC logs to files with rotation, Micrometer to Prometheus, alerts on max pause, GC time share and live-set ratio.
- **Bottlenecks:** allocation rate, CPU headroom for concurrent GC, downstream calls, not the collector alone.
- **Failure handling:** readiness probes, graceful shutdown, circuit breakers so a GC stall does not trigger retry storms, OOM heap dump to encrypted volume.
- **Trade-offs:** ZGC cost vs G1 simplicity; start with G1, escalate with data.

## E. Behavioural and Leadership Questions

1. **A production latency incident caused by GC.** Situation: [service, symptom]. Task: restore service and find the cause. Action: rolled back or changed flag, read GC logs, found [cause]. Result: p99 from [my number] to [my number]; added alerts.
2. **A disagreement about changing JVM flags.** Situation: [teammate wanted a flag list]. Action: proposed an experiment with before-and-after metrics. Result: [outcome].
3. **Mentoring someone on performance.** Action: taught GC log reading and a checklist. Result: [my number] fewer escalations.
4. **Saying no to a risky change.** Situation: [request to use ZGC everywhere]. Action: asked for data, canary first. Result: [outcome].
5. **Reducing cost.** Action: right-sized heaps and pods after GC analysis. Result: [my number]% lower node cost.

## F. Debugging Tips

| Need | Command or tool |
|---|---|
| Which GC is running | `jcmd <pid> VM.flags`, `jcmd <pid> GC.heap_info` |
| Live GC statistics | `jstat -gcutil <pid> 1000` |
| GC logging (Java 9+) | `-Xlog:gc*:file=gc.log:time,uptime,level,tags:filecount=5,filesize=20m` |
| Heap dump | `jcmd <pid> GC.heap_dump /dumps/heap.hprof` (also `-XX:+HeapDumpOnOutOfMemoryError`) |
| Class histogram | `jcmd <pid> GC.class_histogram` (note: forces a full GC with `live`) |
| Profile allocation and GC | JFR: `jcmd <pid> JFR.start settings=profile duration=120s filename=rec.jfr` |
| Analyse logs | GCeasy, GCViewer |
| Analyse dumps | Eclipse MAT (dominator tree, leak suspects) |
| Native memory | `-XX:NativeMemoryTracking=summary` then `jcmd <pid> VM.native_memory summary` |

**Red-flag log lines**
- G1: `Pause Full (...)`, `To-space exhausted` or `Evacuation Failure`, repeated `Humongous` allocation causes, very long `Pause Remark`.
- ZGC: `Allocation Stall`, cycles back-to-back with no free headroom.
- Any collector: GC cause `System.gc()`, `Metadata GC Threshold`, heap after GC rising every cycle.

**Troubleshooting order:** confirm impact, check what changed, read GC logs, check allocation rate and live set, check container limits and CPU throttling, then decide on code fix, flag change or collector change.

## G. Rapid-Fire Flash Cards

1. Default GC in Java 8? Parallel.
2. Default GC since Java 9? G1.
3. G1 stands for? Garbage-First.
4. G1 pause goal flag? `-XX:MaxGCPauseMillis` (default 200).
5. G1 humongous threshold? 50% of region size.
6. What starts G1 concurrent marking? Heap occupancy reaching IHOP (45% default, adaptive).
7. G1 marking technique? SATB (snapshot-at-the-beginning).
8. What does G1 fall back to on evacuation failure? Full GC.
9. ZGC production since? Java 15.
10. Generational ZGC since? Java 21 (JEP 439).
11. ZGC pause depends on? Root set size, not heap size.
12. ZGC key mechanisms? Colored pointers and load barriers.
13. ZGC maximum heap? 16 TB.
14. Does ZGC use compressed oops? No.
15. What is an allocation stall? App thread waiting because allocation outran concurrent GC.
16. CMS removed in? Java 14.
17. Flag to enable unified GC logging? `-Xlog:gc*`.
18. Safe container heap setting? `-XX:MaxRAMPercentage=70` to 75.
19. Which GC does a small 1-CPU container get by default? Serial.
20. Does `System.gc()` guarantee collection? No, it is a request.

## H. Self-Test

1. Name three reasons G1 may fall back to a Full GC and one mitigation for each.
2. Why do ZGC pause times not grow with heap size?
3. A pod has an 8 GB limit and `-Xmx8g`. What will likely happen and why?
4. With 8 MB G1 regions, what is the smallest allocation that is humongous?
5. You must choose between G1 and ZGC for a service. List four measurements you would compare.

## I. One-Page Cheat Sheet

**30-second answer:** G1 is the default region-based collector: parallel stop-the-world evacuation within a pause goal (200 ms default), concurrent marking. ZGC is concurrent with colored pointers and load barriers: tiny pauses at any heap size, at the cost of CPU and memory. Start with G1, measure, move latency-critical services to generational ZGC on Java 21.

**Five keywords:** pause goal, humongous, SATB, load barrier, allocation stall.

**Three numbers:** G1 pause goal 200 ms; humongous at 50% of region; ZGC supports up to 16 TB.

**Three traps:**
1. `-Xmx` equal to the container limit causes OOMKilled.
2. `System.gc()` is not a cleanup button.
3. ZGC on a tiny, throttled pod can be worse than G1.

**Two follow-ups:**
- *How do you choose a collector?* Define the SLO, test under production-like load, compare p99, CPU and memory, canary, keep the flag rollback.
- *What does a load barrier do?* Checks and heals the reference pointer on every heap read so objects can move concurrently.

### Self-Test Answers

1. (a) Evacuation failure from late marking: lower IHOP or raise `G1ReservePercent`. (b) Humongous allocation exhausting contiguous regions: larger regions or chunk data. (c) Allocation rate or live set too high for the heap: add heap or reduce allocation.
2. Pauses only cover root scanning; marking and relocation are concurrent, so the work done in a pause depends on the number of roots, not on live set or heap size.
3. The process will probably be OOMKilled (exit 137) because heap plus metaspace, thread stacks and direct buffers exceed 8 GB. Use `MaxRAMPercentage` of about 70 and leave headroom.
4. 4 MB or more (50% of the 8 MB region size).
5. p99 and max latency, throughput, CPU utilisation, memory per pod (also GC time share and error rate).