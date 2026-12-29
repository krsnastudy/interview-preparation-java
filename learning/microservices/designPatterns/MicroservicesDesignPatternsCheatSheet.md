# Microservices Design Patterns Cheat Sheet - Interview Handbook

| Field | Value |
|---|---|
| Topic | Microservices Design Patterns Cheat Sheet |
| Scope | Narrowed to the 15 most interview-relevant patterns in five groups: decomposition, integration, data consistency, resilience, observability and deployment |
| Level | Senior / Lead / Architect |
| Java and Spring versions | Java 11 (notes for 17 and 21); Spring Boot 2.7 with Spring Cloud 2021.0.x, and Boot 3.x with Spring Cloud 2022.0.x or later (verify the release train for your Boot version) |
| Prerequisites | REST and messaging basics, Spring Boot, relational transactions, Kafka basics |
| Related topics | Saga and Outbox deep dive, Resilience4j, Kafka delivery semantics, API gateway and service mesh, DDD |
| Last reviewed | 29-Dec-2026 |
| Tags | microservices, patterns, saga, outbox, cqrs, circuit-breaker, api-gateway, resilience |

Microservices split one system into independently deployable services, and every split creates a new problem (data consistency, failure handling, discovery, observability). Each pattern in this handbook is a named answer to one of those problems, along with the trade-off it costs.

---

## 1. What is it?

**Definition:** A microservices design pattern is a proven, reusable solution to a recurring problem in distributed service architectures.

**Why it exists:** A monolith gets consistency, discovery and failure handling "for free" from one process and one database. Once split, you must rebuild them explicitly.

**Problem it solves:** Which service owns which data, how services find and call each other, how a business transaction spans services, and how the system survives partial failure.

| Group | Patterns in this handbook |
|---|---|
| Decomposition | By business capability and subdomain (DDD), Strangler Fig, Anti-Corruption Layer |
| Integration | API Gateway, Backend for Frontend (BFF), Service Discovery, Externalised Configuration |
| Data consistency | Database per Service, Saga, Transactional Outbox, Idempotent Consumer, CQRS, Event Sourcing, API Composition |
| Resilience | Timeout, Retry with backoff and jitter, Circuit Breaker, Bulkhead, Rate Limiter, Fallback |
| Observability and deployment | Distributed tracing, log aggregation, metrics, health checks, Sidecar and service mesh, Canary and Blue-Green |

**Key Takeaway:** Patterns are answers to distributed-system problems. Know the problem first, then the pattern, then its cost.

---

## 2. Why do we need it?

| Aspect | Detail |
|---|---|
| Business problem | Teams must release independently, scale hot paths separately, and keep money and audit data correct |
| Technical problem | No shared ACID transaction, network calls fail or time out, and one slow service can take down others |
| Limits of the previous approach | A shared database couples teams and releases; distributed XA/2PC locks resources and blocks on failures; naive synchronous chains multiply failure probability |
| Advantages | Independent deployment, targeted scaling, fault isolation, technology freedom |
| Cost | Operational complexity, eventual consistency, harder debugging and testing |

Availability maths worth remembering: three services in series, each 99.9% available, give about 99.7% (0.999 x 0.999 x 0.999).

**Key Takeaway:** Microservices trade code complexity for operational and consistency complexity. Patterns are how you pay that bill safely.

---

## 3. Internal Working

How the key patterns work in a single funds-transfer request:

1. **API Gateway** authenticates the token, applies rate limits and routes to the Transfer service.
2. **Transfer service** writes the transfer row and an outbox row in one local transaction (Transactional Outbox).
3. **Relay** (poller or CDC) publishes the outbox event to Kafka. Delivery is at-least-once.
4. **Saga orchestrator** (or choreographed consumers) runs the steps: debit, screening, credit, notify.
5. Each step is **idempotent**; a failure triggers **compensating actions** in reverse order.
6. Remote calls are wrapped with **timeout, retry, circuit breaker and bulkhead**.
7. A **trace id** flows through every hop so one request can be reconstructed.

### Circuit breaker state machine

```
          failure rate >= threshold
 +--------+  or slow-call rate >= threshold   +--------+
 | CLOSED | --------------------------------> |  OPEN  |  calls fail fast (fallback)
 +---+----+                                   +---+----+
     ^                                            |
     | trial calls succeed                        | wait duration elapsed
     |                                            v
     |                                      +-----------+
     +------------------------------------- | HALF_OPEN |  allow a few trial calls
              trial calls fail -> back to OPEN +-----------+
```

### Saga with compensation

```
 Debit account --> Screening --> Credit beneficiary --> Notify --> DONE
      |               |               |
   fail/timeout    reject         fail
      |               |               |
      v               v               v
   (nothing to    Reverse debit   Reverse credit, reverse debit
    undo)         -> FAILED       -> FAILED
```

- A saga gives atomicity through compensation and durability through local commits. It does **not** give isolation, so intermediate states are visible and need countermeasures (semantic locks such as a `PENDING` status, commutative updates, re-reading before commit).
- The outbox turns "write to DB and publish an event" into one local transaction plus an asynchronous publish, which removes the dual-write failure.

**Key Takeaway:** Distributed consistency comes from local transactions plus reliable events plus idempotent, compensatable steps, not from distributed locks.

---

## 4. Architecture and Components (the pattern cheat sheet)

| Pattern | Problem | Core mechanism | Trade-off | Java / Spring tool |
|---|---|---|---|---|
| Decompose by business capability / subdomain | Where to draw service boundaries | One service per bounded context (DDD) | Wrong cuts create chatty, coupled services | Domain modelling, Spring Modulith for a modular monolith |
| Strangler Fig | Migrate a monolith safely | Facade routes features to new services over time | Two systems run in parallel for a while | Spring Cloud Gateway, reverse proxy |
| Anti-Corruption Layer | Legacy model leaks into new services | Translation layer at the boundary | Extra mapping code | Adapters, MapStruct |
| API Gateway | Many clients, many services | Single entry: routing, auth, rate limit, aggregation | Can become a bottleneck or single point of failure | Spring Cloud Gateway |
| Backend for Frontend | One API does not fit web, mobile and partners | One gateway or API per client type | More services to maintain | Per-client Spring Boot BFF |
| Service Discovery | Instances change dynamically | Registry (client-side) or platform DNS (server-side) | Registry is critical infrastructure | Eureka plus Spring Cloud LoadBalancer, or Kubernetes Services |
| Externalised Configuration | Config differs per environment and changes at runtime | Central config and secrets | Config service availability and drift | Spring Cloud Config, ConfigMaps and Secrets |
| Database per Service | Shared DB couples teams and releases | Each service owns its data; others use API or events | No cross-service joins or ACID | Separate schema or DB per service |
| Saga | Business transaction across services | Local transactions plus compensations (choreography or orchestration) | Eventual consistency; complex failure paths | Orchestrator service, Kafka, Camunda or Temporal or Axon (verify fit) |
| Transactional Outbox | Dual-write between DB and broker | Event row saved in the same DB transaction; relay publishes | Extra table and relay; at-least-once duplicates | JPA table plus poller, or Debezium CDC |
| Idempotent Consumer | Duplicates from retries and at-least-once delivery | Store processed message id; ignore repeats | Extra storage and lookup | Unique constraint on message id |
| CQRS | Read and write needs differ | Separate write model and read model (projection) | Eventual consistency, more moving parts | Kafka projections, Axon |
| Event Sourcing | Need full history and audit | Store events, rebuild state by replay; snapshots | Complex queries, event versioning, erasure rules | Axon, custom event store |
| API Composition | Query across services | A composer calls services and joins in memory | Latency, partial failure | Gateway or BFF, reactive clients |
| Timeout / Retry / Circuit Breaker / Bulkhead / Rate Limiter / Fallback | Slow or failing dependencies | See Section 9 | Tuning effort; wrong values cause harm | Resilience4j via Spring Cloud CircuitBreaker |
| Distributed tracing, log aggregation, metrics, health | Cannot see across services | Trace id propagation, central logs, Prometheus, probes | Cost and cardinality | Micrometer Tracing and OpenTelemetry (Boot 3), Sleuth on Boot 2 |
| Sidecar / service mesh | Cross-cutting network concerns in every service | Proxy per pod handles mTLS, retries, telemetry | Operational complexity, small latency cost | Istio, Linkerd |
| Canary / Blue-Green | Risky releases | Gradual traffic shift or instant switch | Extra capacity, schema compatibility | Kubernetes, Argo Rollouts, Flagger |

---

## 5. Visual Flow

```
 Client
   |
   v
+--------------------+   JWT validation, rate limit, route, trace id
|    API Gateway     |
+---------+----------+
          |
          v
+--------------------+    local transaction: transfer row + outbox row
|  Transfer service  | ---------------------------------------------+
+---------+----------+                                              |
          | sync call (timeout, retry, circuit breaker, bulkhead)   v
          v                                                  +-------------+
+--------------------+                                       |  Database   |
| Screening service  |                                       +------+------+
+--------------------+                                              |
                                                          outbox relay / CDC
                                                                    |
                                                                    v
                                                             +-------------+
                                                             |    Kafka    |
                                                             +------+------+
                                              +---------------------+---------------------+
                                              v                     v                     v
                                       +-------------+       +-------------+       +--------------+
                                       | Ledger svc  |       | Notify svc  |       | Read-model   |
                                       | idempotent  |       | idempotent  |       | projection   |
                                       +-------------+       +-------------+       +--------------+
 Cross-cutting: Config server, service discovery, tracing, logs, metrics, health probes
```

**Key Takeaway:** Synchronous calls need resilience patterns; asynchronous events need outbox, idempotency and compensation.

---

## 6. Code Examples

### Basic (Spring Boot 2.7, Resilience4j): circuit breaker, retry and a fail-closed fallback

```java
import io.github.resilience4j.circuitbreaker.annotation.CircuitBreaker;
import io.github.resilience4j.retry.annotation.Retry;
import org.springframework.stereotype.Service;
import org.springframework.web.client.RestTemplate;

@Service
public class ScreeningClient {

    private final RestTemplate rest;

    public ScreeningClient(RestTemplate rest) {
        this.rest = rest;
    }

    // Retry is the outer aspect, circuit breaker the inner one (default Resilience4j aspect order)
    @CircuitBreaker(name = "screening", fallbackMethod = "screeningFallback")
    @Retry(name = "screening")
    public ScreeningResult screen(String customerId) {
        // Remote call; the RestTemplate must have connect and read timeouts configured
        return rest.getForObject("http://screening-service/api/screen/{id}",
                ScreeningResult.class, customerId);
    }

    // Fallback: same return type and parameters, plus the exception.
    // For compliance checks FAIL CLOSED: never auto-approve, send to manual review instead.
    private ScreeningResult screeningFallback(String customerId, Throwable t) {
        return ScreeningResult.pendingManualReview(customerId);
    }
}
```

```yaml
# application.yml (dependencies: resilience4j-spring-boot2, spring-boot-starter-aop; use resilience4j-spring-boot3 on Boot 3)
resilience4j:
  circuitbreaker:
    instances:
      screening:
        slidingWindowSize: 50                 # calls observed
        failureRateThreshold: 50              # % failures that open the circuit
        slowCallDurationThreshold: 2s         # slow calls count as failures
        slowCallRateThreshold: 60
        waitDurationInOpenState: 30s
        permittedNumberOfCallsInHalfOpenState: 5
  retry:
    instances:
      screening:
        maxAttempts: 3
        waitDuration: 200ms
        enableExponentialBackoff: true
        exponentialBackoffMultiplier: 2
        enableRandomizedWait: true            # jitter
```

### Intermediate (Java 11): transactional outbox with JPA

```java
import java.time.Instant;
import java.util.UUID;
import javax.persistence.*;               // Boot 3: jakarta.persistence.*

@Entity
@Table(name = "outbox_event")
public class OutboxEvent {
    @Id private String id = UUID.randomUUID().toString();
    private String aggregateId;           // used as Kafka key so one aggregate stays ordered
    private String eventType;
    @Column(columnDefinition = "CLOB") private String payload; // JSON; use TEXT/JSONB per database
    private Instant createdAt = Instant.now();
    private boolean published;

    protected OutboxEvent() { }
    public OutboxEvent(String aggregateId, String eventType, String payload) {
        this.aggregateId = aggregateId; this.eventType = eventType; this.payload = payload;
    }
    public String getId() { return id; }
    public String getAggregateId() { return aggregateId; }
    public String getEventType() { return eventType; }
    public String getPayload() { return payload; }
    public void markPublished() { this.published = true; }
}
```

```java
@Service
public class TransferService {
    private final TransferRepository transfers;
    private final OutboxRepository outbox;
    // constructor omitted

    @Transactional   // ONE local transaction: business row and outbox row commit together or not at all
    public Transfer initiate(TransferRequest req) {
        Transfer t = transfers.save(Transfer.pending(req));         // semantic lock: status = PENDING
        outbox.save(new OutboxEvent(t.getId(), "TransferInitiated", toJson(t)));
        return t;                                                   // no direct broker call here
    }
}

@Component
public class OutboxRelay {
    private final OutboxRepository outbox;
    private final KafkaTemplate<String, String> kafka;
    // constructor omitted

    @Scheduled(fixedDelay = 1000)
    @Transactional
    public void publishPending() throws Exception {
        // With several relay instances, lock rows (for example SELECT ... FOR UPDATE SKIP LOCKED,
        // verify support in your database) or use CDC (Debezium) to avoid duplicate publishing.
        for (OutboxEvent e : outbox.findTop100ByPublishedFalseOrderByCreatedAtAsc()) {
            kafka.send("transfer-events", e.getAggregateId(), e.getPayload())
                 .get(5, java.util.concurrent.TimeUnit.SECONDS);    // wait for broker ack
            e.markPublished();                                      // at-least-once: duplicates are possible
        }
    }
}
```

### Production-grade (Java 11): idempotent consumer plus saga orchestration with compensation

```java
@Component
public class LedgerEventConsumer {
    private final ProcessedMessageRepository processed;   // table with UNIQUE(message_id)
    private final LedgerService ledger;
    // constructor omitted

    @KafkaListener(topics = "transfer-events", groupId = "ledger")
    @Transactional
    public void onMessage(ConsumerRecord<String, String> rec) {
        String messageId = new String(rec.headers().lastHeader("messageId").value());
        try {
            processed.saveAndFlush(new ProcessedMessage(messageId));   // unique key violation = duplicate
        } catch (DataIntegrityViolationException duplicate) {
            return;                                                    // already handled: ignore safely
        }
        ledger.apply(rec.value());                                     // business effect, same transaction
    }
}
```

```java
public class TransferSaga {
    private final LedgerClient ledger;
    private final ScreeningClient screening;
    private final SagaRepository sagaRepo;               // persists saga state so a crash can resume
    // constructor omitted

    public void execute(Transfer t) {
        Deque<Runnable> compensations = new ArrayDeque<>();   // undo actions in reverse order
        try {
            ledger.debit(t.getId(), t.getFrom(), t.getAmount());
            compensations.push(() -> ledger.reverseDebit(t.getId()));
            sagaRepo.step(t.getId(), "DEBITED");              // persist progress after every step

            if (!screening.screen(t.getCustomerId()).isApproved()) {
                throw new BusinessRejectException("Screening rejected");
            }
            ledger.credit(t.getId(), t.getTo(), t.getAmount());
            compensations.push(() -> ledger.reverseCredit(t.getId()));
            sagaRepo.step(t.getId(), "COMPLETED");
        } catch (Exception e) {
            // Compensations must themselves be idempotent and retried until they succeed
            while (!compensations.isEmpty()) {
                compensations.pop().run();
            }
            sagaRepo.step(t.getId(), "FAILED");
        }
    }
}
```

In production use a durable workflow engine (or persisted saga state with timeouts) rather than relying on in-memory stacks.

### Spring Cloud Gateway route with a circuit breaker

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: accounts
          uri: lb://account-service              # resolved through service discovery
          predicates:
            - Path=/api/accounts/**
          filters:
            - StripPrefix=1
            - name: CircuitBreaker
              args:
                name: accountsCb
                fallbackUri: forward:/fallback/accounts
```

---

## 7. Real Production Example

Illustrative banking design (not a statement about any specific project).

| Scenario | Patterns used | Key decisions |
|---|---|---|
| Payment or funds transfer | Gateway, Saga (orchestrated), Outbox, Idempotent Consumer, idempotency key on the API | Ledger is the source of truth; every step idempotent; reconciliation job compares ledger and downstream systems daily |
| AML or sanctions screening call | Timeout, Retry (limited), Circuit Breaker, Bulkhead, Fallback | Fallback **fails closed**: route to manual review, never auto-approve |
| Credit-risk dashboards (exposure by counterparty) | CQRS with Kafka projections, API Composition for ad-hoc views | Write model stays normalised; read model is denormalised and eventually consistent, with a visible "as of" timestamp |
| Legacy core banking integration | Strangler Fig, Anti-Corruption Layer | Route one capability at a time; translate legacy codes at the boundary; run old and new in parallel with reconciliation |

```
 Mobile app --> Gateway --> Payment API --(local tx: payment + outbox)--> DB
                                              |
                                  relay/CDC --> Kafka --> Saga orchestrator
                                                           |-> Ledger (debit/credit, idempotent)
                                                           |-> Screening (breaker, fail-closed fallback)
                                                           |-> Notification
                                 Audit trail: every state change stored with trace id
```

---

## 8. Design Decisions and Alternatives

| Option | Pros | Cons | Choose when | Avoid when |
|---|---|---|---|---|
| Saga, orchestration | Central, visible flow; easier to reason about and monitor | Orchestrator is an extra component and can become a god service | Many steps, complex branching, audit needs | Two simple services |
| Saga, choreography | No central coordinator; loose coupling | Hard to trace; cyclic dependencies grow | Few steps, simple flows | Long flows or strict visibility needs |
| 2PC / XA | Strong atomic commit | Blocking, locks held, poor availability, limited broker support | Same-database or tightly controlled systems | Across independent services |
| Outbox plus relay | Reliable, no dual write | Extra table; at-least-once | Any DB-plus-event flow | Fire-and-forget telemetry |
| Direct publish after commit | Simple | Event lost if crash between commit and publish | Non-critical events only | Money, orders, state changes |
| Synchronous REST between services | Simple, immediate answer | Temporal coupling; failure chains | Queries and short validations | Long chains of 4+ hops |
| Async events | Decoupled, resilient to downtime | Eventual consistency; harder debugging | Workflows, notifications, integration | Needs an immediate consistent answer |
| API gateway only | Simple edge control | Not for east-west traffic policy | Edge concerns | Needs mTLS and retries between all services |
| Service mesh | Uniform mTLS, retries, telemetry | Operational cost, learning curve | Many services, platform team available | Small systems |

**What would make me reverse the decision:** an orchestrator that keeps absorbing business logic (move rules back into services), or a mesh whose cost exceeds the problem it solves.

**Key Takeaway:** Choose the simplest pattern that removes the specific failure you actually face.

---

## 9. Failure Modes and Resilience

| What fails | How I detect it | Blast radius | Mitigation | Rollback |
|---|---|---|---|---|
| Slow dependency exhausts threads | Thread pool saturation, rising latency, timeouts | Caller and its callers (cascade) | Timeouts, bulkhead, circuit breaker, load shedding | Feature flag off, roll back release |
| Retry storm | Request rate to a dependency multiplies (3 layers x 3 attempts = 27x) | Healthy downstream overloaded | Retry at one layer, backoff plus jitter, retry budget | Reduce retries via config |
| Dual-write failure (event lost) | Reconciliation mismatch, missing downstream records | Data inconsistency | Transactional outbox, reconciliation | Replay from outbox or ledger |
| Duplicate message processed twice | Duplicate postings, unique violations | Financial errors | Idempotent consumer, idempotency keys | Reverse by compensating entry |
| Stuck saga (step never completes) | Saga state table: items in non-terminal state beyond timeout | One business flow | Step timeouts, retry, dead-letter queue, manual resolution tool | Compensate or force-complete |
| Poison message blocks a partition | Consumer lag grows, same offset retried | One partition of events | Retry topic, dead-letter queue, skip with alert | Replay after fix |
| Gateway or config server outage | Edge errors, services cannot start | All clients or new instances | Redundant instances, cached config, health checks | Fail over, restore last good config |
| Partial deployment with breaking API | Contract test failure, errors after canary | Callers of that service | Backward-compatible changes, canary, contract tests | Shift traffic back |

**Key Takeaway:** Assume every remote call can be slow, fail, or be delivered twice, and design each step to survive that.

---

## 10. Security and Compliance

- **Edge:** gateway validates JWT or OAuth2 tokens, applies rate limits and WAF rules; services still validate tokens or use service identity (zero trust).
- **Service to service:** mTLS (often via a mesh) and least-privilege service accounts.
- **Secrets:** vault or Kubernetes Secrets, never in config repos; rotate regularly.
- **Data:** encrypt in transit and at rest; PII minimisation in events and logs; do not put full card or account data in Kafka payloads.
- **Audit trail:** immutable record of who did what and when, with trace id; event sourcing or an append-only ledger helps in regulated flows.
- **Idempotency and reconciliation:** required for money movement so retries never double-post and mismatches are detected.
- **Threats:** replayed messages, forged events, injection through unvalidated payloads, excessive data exposure by composition endpoints.
- **Compliance:** retention and right-to-erasure conflicts with immutable events (use crypto-shredding or store PII outside the event).

**Key Takeaway:** Trust nothing on the network, and make every financial action traceable and replay-safe.

---

## 11. Observability, Performance and Capacity

| Signal | What to track | Example alert |
|---|---|---|
| Golden signals per service | Latency, traffic, errors, saturation | Error rate above SLO burn threshold |
| Circuit breaker | `resilience4j_circuitbreaker_state`, failure rate, not-permitted calls (verify metric names) | Breaker open for more than 5 minutes |
| Outbox | Count and age of unpublished rows | Oldest unpublished event older than 60 s |
| Kafka consumers | Consumer lag, rebalance rate, DLQ size | Lag growing for 10 minutes |
| Saga | Count of sagas in non-terminal state, age | Any saga older than its timeout |
| Tracing | Trace id in every log line and header; sampling | Missing trace ids on a hop |
| Idempotency | Duplicate-ignored counter | Sudden spike indicates upstream retries |

**Performance and capacity notes**
- Each synchronous hop adds latency and failure probability; keep call chains short (prefer 2 to 3 hops).
- Little's Law: concurrency = request rate x latency. At 500 RPS and 200 ms latency you hold about 100 concurrent requests, so size pools accordingly and size bulkheads below your dependency's capacity.
- Gateway and mesh proxies add small per-hop latency; measure it.
- Outbox polling interval is a latency-versus-load trade-off; CDC lowers latency and database polling load.
- Kafka ordering is per partition: key by aggregate id to keep one entity ordered.
- First bottleneck is usually the database or a slow downstream, not the gateway.

---

## 12. Version Evolution

| Area | Older | Current | Interview point |
|---|---|---|---|
| Circuit breaker | Netflix Hystrix (removed from Spring Cloud 2020.0) | Resilience4j via Spring Cloud CircuitBreaker | Hystrix is end of life |
| Client load balancing | Ribbon | Spring Cloud LoadBalancer | Ribbon removed |
| Gateway | Zuul 1 | Spring Cloud Gateway | Non-blocking, built on Reactor |
| Tracing | Spring Cloud Sleuth (Boot 2) | Micrometer Tracing with OpenTelemetry or Brave (Boot 3) | Sleuth ends with Boot 2.x |
| HTTP clients | RestTemplate, Feign | RestClient and HTTP interface clients (Spring 6.1, Boot 3.2+), WebClient; OpenFeign is in maintenance mode (verify) | Prefer supported clients for new code |
| Namespace | `javax.*` | `jakarta.*` (Boot 3) | Migration touches JPA, validation, servlet imports |
| Java 17 | - | Records for events and DTOs, sealed types for message hierarchies | Boot 3 needs Java 17 or later |
| Java 21 | - | Virtual threads (Boot 3.2+ setting) simplify blocking I/O at scale | Still cap concurrency to protect dependencies |
| Platform | VM-based deployments | Kubernetes-native discovery, config and probes | Often replaces Eureka and Config Server |

Migrating from Java 11 and Boot 2.x to 17 and Boot 3.x: upgrade to the latest 2.7.x first, replace deprecated Spring Cloud components, then perform the `javax` to `jakarta` change with automated tooling and run contract tests before and after.

---

## 13. Testing Strategy

| Level | What and how |
|---|---|
| Unit | Business rules and saga step logic with mocks of clients |
| Slice | `@WebMvcTest`, `@DataJpaTest` |
| Integration | Testcontainers for database and Kafka; test the outbox relay and idempotent consumer with duplicate messages |
| Contract | Consumer-driven contracts (Pact or Spring Cloud Contract) so provider changes cannot silently break callers |
| Resilience | WireMock or Toxiproxy to inject latency and errors; verify breaker opens and fallback is used |
| Saga failure paths | Force failure at each step and assert compensations and final states |
| Load and soak | Realistic traffic, with downstream slowness injected |
| End-to-end | A few critical journeys only (slow and brittle) |

**What not to mock:** the database and broker behaviour in outbox and idempotency tests, because the unique constraints and transaction boundaries are the thing being tested.

---

## 14. Migration and Modernisation

1. **Modular monolith first:** enforce module boundaries inside one deployable (for example with Spring Modulith or package rules) before splitting.
2. **Strangler Fig:** put a facade (gateway) in front; route one capability at a time to a new service; retire the old code when traffic is zero.
3. **Anti-Corruption Layer:** translate between the legacy model and the new domain model.
4. **Data migration:** avoid long dual writes; use change data capture to replicate, then cut over per capability; reconcile.
5. **Parallel run:** in banking, run old and new side by side and compare results before switching.
6. **Risks and rollback:** keep the route switch (gateway rule or flag) as the rollback; keep schemas backward compatible during the transition.

---

## 15. Common Mistakes

| Wrong approach | Problem and production impact | Correct approach |
|---|---|---|
| Services share one database | Hidden coupling; one schema change breaks others | Database per service; share via API or events |
| Distributed monolith (tight synchronous chains) | One failure cascades; releases still coordinated | Async events, fewer hops, clear boundaries |
| Publish to Kafka inside the transaction method | Crash after DB commit loses the event (or event sent but rollback) | Transactional outbox |
| Retry without idempotency | Double debit on non-idempotent POST | Idempotency key plus safe retry |
| Retries at every layer | Retry storm multiplies load | Retry at one layer with backoff, jitter and budget |
| No timeouts (client defaults are infinite in many libraries) | Threads pile up, outage | Explicit connect and read timeouts, deadline propagation |
| Fallback that approves by default | Compliance and fraud exposure | Fail closed or queue for manual review |
| Saga without persisted state or timeouts | Lost or stuck business flows after a crash | Durable saga state, timeouts, DLQ and ops tooling |
| Splitting too early or too fine-grained | Chatty calls, high ops cost | Start from a modular monolith; split on clear need |
| Liveness probe checks dependencies | A dependency blip restarts every pod | Keep liveness shallow; use readiness for dependencies |

---

## 16. Best Practices

- **Boundaries:** derive services from business capabilities and bounded contexts, not from technical layers.
- **APIs and events:** version them, keep backward compatibility, validate with contract tests.
- **Idempotency everywhere:** idempotency keys on commands, idempotent consumers, idempotent compensations.
- **Resilience defaults:** timeouts on every call, one retry layer, circuit breakers on remote dependencies, bulkheads for critical paths.
- **Data:** each service owns its data; use events for propagation; reconcile regularly.
- **Observability:** trace id in logs and headers, golden-signal dashboards, SLO-based alerts, DLQ monitoring.
- **Thread safety and scalability:** stateless services, externalised session state, horizontal scaling, bounded queues and pools.
- **Delivery:** CI/CD per service, canary releases, feature flags, automated rollback.
- **Governance:** a pattern catalogue and templates for new services (logging, health, security, resilience defaults).

---

## 17. When to Use and When NOT to Use

**Use microservices patterns when:**
- Several teams must deploy independently and parts of the system scale very differently.
- Fault isolation matters (a screening outage must not stop balance enquiries).
- The domain has clear, stable bounded contexts.

**Use a specific pattern when:**
- Saga and outbox: a business transaction spans services and an event must never be lost.
- CQRS: read and write shapes or loads differ greatly.
- Event sourcing: audit and time travel are core requirements (ledger-style domains).
- Gateway and BFF: many client types need different edge behaviour.

**Do NOT use microservices (or avoid heavy patterns) when:**
- The team is small, the domain is unclear, or a modular monolith meets the needs.
- You lack CI/CD, monitoring and on-call maturity.
- Simple CRUD with a single database is enough (CQRS and event sourcing would be overengineering).

---

## 18. Comparison Table

| Comparison | Option A | Option B | Rule of thumb |
|---|---|---|---|
| Saga style | Choreography: events only, no coordinator | Orchestration: coordinator commands steps | Few steps: choreography. Many steps or audit: orchestration |
| Consistency | 2PC: atomic, blocking | Saga: eventual, compensating | Prefer saga across services |
| Edge vs internal | API gateway: north-south traffic | Service mesh: east-west traffic | They complement each other |
| Discovery | Client-side (registry) | Server-side (platform DNS) | On Kubernetes use platform discovery |
| Communication | Synchronous REST or gRPC | Asynchronous messaging | Queries sync, workflows async |
| CQRS vs Event Sourcing | Separate read and write models | Store events as the source of truth | Independent; either can be used alone |
| Retry vs breaker | Retry handles transient faults | Breaker stops calling a failing service | Use both: retry inside, breaker outside |

**Real-life analogy:** a restaurant kitchen. The pass (gateway) takes orders to stations, each station owns its ingredients (database per service), tickets travel on a rail and must not be lost (outbox), a station that is overwhelmed stops accepting tickets and the waiter offers an alternative (circuit breaker and fallback), and a cancelled order triggers undoing earlier steps (saga compensation).

---

## 19. My Project Story (STAR)

Replace the placeholders with your real facts before an interview.

- **Situation:** In [project, for example credit risk or screening platform] we split [monolith or capability] into services and hit [problem: inconsistent data, cascading failures, duplicate events].
- **Decision and why:** I introduced [patterns: outbox, saga, circuit breaker, idempotent consumers] because [evidence from incidents or load tests].
- **Result:** [my number]% fewer incidents or duplicates, p99 from [my number] ms to [my number] ms, release frequency from [my number] to [my number].
- **What I would do differently:** [for example start with a modular monolith, add contract tests earlier, build saga monitoring from day one].

**3-line spoken version:** "We had [problem] after splitting the system. I introduced [patterns] so that [benefit]. Result: [metric], and next time I would [improvement]."

---

## 20. Leadership Angle

- **Mentoring:** teach juniors to ask three questions of every remote call: what if it is slow, what if it fails, what if it is delivered twice.
- **Code review checks:** timeouts present, retries only on idempotent calls, no event publishing inside business transactions, idempotent consumers, no shared tables, trace id propagated, fallback behaviour reviewed with the business.
- **Team standards:** a service template with logging, tracing, health probes and Resilience4j defaults; an Architecture Decision Record for every new pattern; a pattern catalogue page in the team wiki.
- **Governance:** limit the number of cross-service synchronous hops; require contract tests for public APIs and events; define ownership and on-call per service.

---

## 21. Myths and Wrong Answers

| Common wrong statement | Correction |
|---|---|
| "Microservices are always better than a monolith" | They solve organisational and scaling problems at the price of complexity; a modular monolith is often better first |
| "A saga is a distributed ACID transaction" | A saga gives atomicity by compensation, but no isolation; intermediate states are visible |
| "We can use `@Transactional` across services" | A local transaction covers one database only |
| "Database per service means a separate database server" | It means separate ownership and access; schema-level separation can satisfy it |
| "Kafka gives exactly-once end to end" | Exactly-once applies inside Kafka transactions; external side effects still need idempotency |
| "Circuit breaker and retry are the same" | Retry repeats a call; the breaker stops calls to a failing dependency |
| "API gateway replaces a service mesh" | Gateway handles edge traffic; mesh handles service-to-service traffic |
| "CQRS requires event sourcing" | They are independent patterns |
| "2PC is fine if we use XA" | It blocks, couples availability and is poorly supported across brokers and services |

---

## 22. Numbers to Remember

| Item | Value |
|---|---|
| Serial availability | 0.999 x 0.999 x 0.999 is about 0.997 |
| Retry amplification | 3 layers x 3 attempts = 27x load |
| Little's Law | Concurrency = rate x latency |
| Resilience4j circuit breaker defaults | Window 100 calls, minimum 100 calls, failure rate 50%, open wait 60 s, 10 half-open calls (verify for your version) |
| Resilience4j retry defaults | 3 attempts, 500 ms wait (verify) |
| Resilience4j bulkhead default | 25 concurrent calls (verify) |
| Resilience4j aspect order | Retry, then CircuitBreaker, RateLimiter, TimeLimiter, Bulkhead (outermost to innermost) |
| HTTP statuses | 429 too many requests, 503 unavailable, 504 gateway timeout, 409 conflict |
| Saga size | Typically 3 to 7 steps; more suggests the boundary is wrong |
| Kafka ordering | Guaranteed only within a partition |

---

## 23. Answer Ladder

**Question: "How do you handle a transaction that spans several microservices?"**

| Level | Answer |
|---|---|
| Junior | "Use `@Transactional` on the controller." (wrong) |
| Mid | "Use the saga pattern with compensating transactions." |
| Senior | "First try to keep the invariant inside one service. Where it must span services I use an orchestrated saga with persisted state, an outbox so events are never lost, idempotent steps and compensations, semantic locks for intermediate states, timeouts and a dead-letter path, plus reconciliation. I avoid 2PC because it blocks and couples availability." |

---

## 24. Speak It

**30-second answer (question: "Which microservices patterns do you consider essential?"):**
"I group them by problem. For boundaries: decompose by business capability, and use strangler fig to migrate. For edge and discovery: API gateway, BFF, and platform service discovery. For data: database per service, then saga with a transactional outbox and idempotent consumers, and CQRS only where reads and writes really differ. For resilience: timeouts, one layer of retries with backoff and jitter, circuit breakers and bulkheads, with fallbacks that fail closed in compliance flows. And for operations: tracing with a correlation id, centralised logs and metrics, and canary releases."

**60-second answer:**
"The thing I stress is that every pattern answers a specific failure. Once services own their own data, I lose ACID across them, so I use sagas for business transactions and an outbox so an event is published if, and only if, the local transaction commits. Delivery is at-least-once, so every consumer is idempotent. For synchronous calls I set timeouts everywhere, retry in one layer only, and wrap remote dependencies in circuit breakers and bulkheads so a slow screening service cannot exhaust threads. In banking the fallback has to fail closed: send the case to manual review, never auto-approve. I keep call chains short, use contract tests so providers cannot silently break consumers, and propagate a trace id so I can follow one payment across services. In [project] I [project hook]. I also start from a modular monolith and split only when there is a clear need."

**TL;DR**

| Topic | Summary |
|---|---|
| Purpose | Reusable solutions to distributed-system problems |
| Internal working | Local transactions plus reliable events, idempotent steps, compensation, resilience wrappers on remote calls |
| Best for | Independent teams, scaling hot paths, fault isolation |
| Avoid | Small teams, unclear domains, simple CRUD, no operational maturity |
| Advantages | Independent deploys, targeted scaling, resilience |
| Disadvantages | Eventual consistency, operational and testing complexity |
| Performance | Extra network hops; protect with timeouts, bulkheads, caching and async flows |
| Interview keyword | Saga, outbox, idempotency, circuit breaker, bulkhead, CQRS, strangler fig, fail closed |

---

## 25. Related Topics and Resources

**Related topics:** Saga and Outbox deep dive, Resilience4j in production, Kafka delivery semantics and idempotent consumers, API gateway vs service mesh, Domain-Driven Design and bounded contexts, Kubernetes deployment strategies.

**Official documentation and catalogues**
- Chris Richardson's pattern catalogue: microservices.io/patterns/index.html (see also the Saga and Transactional Outbox pages)
- Resilience4j documentation: resilience4j.readme.io
- Spring Cloud project page: spring.io/projects/spring-cloud
- Debezium documentation: debezium.io/documentation
- Martin Fowler, "Microservices": martinfowler.com/articles/microservices.html

**Books**
- *Microservices Patterns* (Chris Richardson)
- *Building Microservices* (Sam Newman)
- *Release It!* (Michael Nygard)
- *Designing Data-Intensive Applications* (Martin Kleppmann)

**Videos (search phrases)**
- "Chris Richardson saga pattern talk"
- Channel "Java Brains": search "Java Brains Spring Cloud microservices"
- Search "ByteByteGo microservices design patterns" and "Defog Tech microservices"

Verify every link before relying on it.

---
---

# PART 2 - Microservices Design Patterns Cheat Sheet Q&A Bank

## A. Interview Questions

**Q1. How do you decide service boundaries?**
Expected: By business capability and bounded context (DDD). A good boundary has high cohesion, minimal chatty calls, a single owning team, and data that changes together. Signs of a wrong cut: shared tables, frequent coordinated releases, long synchronous call chains.
Follow-up: *What if the domain is unclear?* Start with a modular monolith and split once boundaries stabilise.

**Q2. What is the database-per-service pattern and how do you query across services?**
Expected: Each service owns its data and exposes it through APIs or events. Cross-service queries use API composition, or a read model built from events (CQRS).
Follow-up: *Can two services share a database server?* Yes, if schemas and access are strictly separate; ownership is the rule.

**Q3. Explain the saga pattern and the two styles.**
Expected: A sequence of local transactions with compensating actions on failure. Choreography uses events with no coordinator; orchestration uses a coordinator that commands each step.
Follow-up: *Which would you choose for payments?* Orchestration, for visibility, timeouts and audit.

**Q4. What problem does the transactional outbox solve?**
Expected: The dual-write problem: the DB commit and the message publish cannot be atomic. The event is stored in the same local transaction and published later by a relay or CDC.
Follow-up: *What new problem does it introduce?* At-least-once delivery, so consumers must be idempotent.

**Q5. How do you make a consumer idempotent?**
Expected: Store processed message ids with a unique constraint in the same transaction as the business effect; or use naturally idempotent operations (upserts, conditional updates, versioning).
Follow-up: *How long do you keep ids?* At least as long as duplicates can arrive (retention of the broker plus retry windows).

**Q6. When would you use CQRS?**
Expected: When read and write models or loads differ strongly (for example risk dashboards over high-write trade data). Not for simple CRUD.
Follow-up: *Cost?* Eventual consistency, projections to maintain, more infrastructure.

**Q7. Event sourcing: benefits and risks?**
Expected: Full audit and replay, natural fit for ledgers. Risks: event schema evolution, query complexity (needs projections), snapshots, and erasure of personal data.
Follow-up: *How do you handle GDPR erasure?* Keep PII outside events or use crypto-shredding.

**Q8. API gateway vs BFF vs service mesh?**
Expected: Gateway is a single edge entry for routing, auth and rate limiting. BFF is a gateway tailored per client type. A mesh manages east-west traffic (mTLS, retries, telemetry) with sidecars.
Follow-up: *Single point of failure?* Run multiple instances behind a load balancer and keep the gateway thin.

**Q9. Explain the circuit breaker.**
Expected: Closed, Open, Half-Open states. It opens when failure or slow-call rates cross a threshold, fails fast with a fallback, then allows trial calls to test recovery.
Follow-up: *Why count slow calls?* Many outages are slowness rather than errors.

**Q10. Retry safely: what rules do you follow?**
Expected: Only idempotent operations (or with idempotency keys); exponential backoff with jitter; few attempts; retry at one layer; respect a retry budget; do not retry 4xx.
Follow-up: *What is a retry storm?* Layered retries multiplying load on a struggling dependency.

**Q11. What is a bulkhead?**
Expected: Isolating resources (thread pools or semaphores) per dependency so one slow dependency cannot exhaust shared capacity.
Follow-up: *How do you size it?* From the dependency's capacity and Little's Law, below its limit.

**Q12. How do you design timeouts across a call chain?**
Expected: Set connect and read timeouts on every call; the upstream timeout must exceed the sum of downstream timeouts and retries; propagate a deadline so each hop gets the remaining budget.
Follow-up: *What if you set none?* Many clients wait indefinitely and threads pile up.

**Q13. How do you handle API versioning and backward compatibility?**
Expected: Additive changes, tolerant readers, explicit versions (path, header or media type) only for breaking changes, deprecation windows, consumer-driven contract tests.
Follow-up: *And event schemas?* Use a schema registry and compatibility rules.

**Q14. How do you trace one request across services?**
Expected: Propagate a trace id (W3C traceparent) in HTTP and Kafka headers, add it to the logging context, export spans with OpenTelemetry or Micrometer Tracing, and sample sensibly.
Follow-up: *Sleuth or Micrometer Tracing?* Sleuth for Boot 2.x, Micrometer Tracing for Boot 3.x.

**Q15. How do you achieve zero-downtime database changes?**
Expected: Expand and contract: add new columns or tables compatibly, deploy code that works with both, backfill, switch reads, then remove the old structure later.
Follow-up: *Why not change and deploy together?* Rolling deployments run old and new code at once.

**Q16. What is the strangler fig pattern?**
Expected: Gradually replace a legacy system by routing capabilities through a facade to new services, with an anti-corruption layer, until the old system can be retired.
Follow-up: *How do you keep data consistent?* CDC or controlled dual writes plus reconciliation and parallel runs.

**Q17. Why avoid 2PC across microservices?**
Expected: Locks are held while waiting for the coordinator, availability drops, brokers and many services do not support XA, and it couples services.
Follow-up: *Is XA ever acceptable?* Within a controlled environment such as one database and one broker that supports it, but not as a general pattern.

**Q18. How do you prevent the "distributed monolith"?**
Expected: Independent data ownership, async communication for workflows, backward-compatible contracts, no shared libraries with business logic, independent deployability tested.
Follow-up: *Telltale sign?* Services that must be released together.

## B. Scenario-Based Questions

**S1. Payments sometimes post twice after a timeout. Troubleshoot.**
- Clarify: where does the retry occur (client, gateway, service), is there an idempotency key, is the Kafka consumer at-least-once.
- Approach: trace duplicates by trace id; check retry configuration; check consumer dedupe; check outbox publishing duplicates.
- Fix: idempotency key on the API with stored result, idempotent consumer, retry only safe calls.
- Risk: fixing by removing retries hides transient failures; reconcile existing duplicates with compensating entries.

**S2. The screening service is down. What should happen to payments?**
- Approach: circuit breaker opens; fallback queues the payment for manual review (fail closed); alert the on-call; payments below policy thresholds may follow a documented business rule.
- Trade-offs: customer delay versus compliance risk.
- Risks: queue growth, SLAs, audit evidence of the decision.

**S3. A saga is stuck at "DEBITED" for hours.**
- Approach: check saga state table and timeouts; look for failed credit step or lost event; check DLQ and consumer lag; trace id.
- Fix: retry the step if idempotent, otherwise run compensation; add timeouts and an operations tool.
- Prevention: step timeouts, alerts on age of non-terminal sagas.

**S4. Latency doubled after adding two more services to a call chain.**
- Approach: trace to find the slowest hops; remove synchronous hops (cache, events, composition at the BFF); parallelise independent calls; tighten timeouts.
- Trade-offs: caching staleness, more async complexity.

**S5. Design the read side of a risk dashboard fed by many services.**
- Approach: CQRS read model built from Kafka events, denormalised per query, with an "as of" timestamp; API composition only for rare queries.
- Risks: projection lag, rebuild strategy, schema evolution.

**S6. How would you migrate a monolithic loan system to services with no downtime?**
- Approach: modular monolith, strangler facade, ACL, migrate one capability at a time, CDC for data, parallel run and reconciliation, canary traffic, rollback via routing.
- Risks: dual-write drift, shared data, long coexistence.

**S7. A Kafka consumer keeps failing on one message and the lag grows.**
- Approach: identify the poison message; retry with backoff in a retry topic; send to a dead-letter queue with metadata; alert; fix and replay.
- Trade-off: ordering guarantees versus unblocking the partition.

## C. Code Puzzles

**Puzzle 1: where is the bug?**
```java
@Transactional
public void createOrder(Order o) {
    orderRepo.save(o);
    kafka.send("orders", o.getId(), toJson(o));   // publish inside the transaction
}
```
Answer: A dual write. If the transaction rolls back after the send, a consumer sees an event for an order that does not exist; if the app crashes after commit but before the send completes, the event is lost. Use the transactional outbox.

**Puzzle 2: does the retry run?**
```java
@Service
public class PaymentService {
    public void pay() { callBank(); }               // internal call

    @Retry(name = "bank")
    public void callBank() { /* remote call */ }
}
```
Answer: No retries when `callBank()` is invoked from `pay()` inside the same class, because the Spring AOP proxy is bypassed (self-invocation). Move it to another bean or inject the proxy.

**Puzzle 3: what can go wrong?**
```java
@Retry(name = "payments")                         // maxAttempts = 3
public PaymentResult charge(PaymentRequest r) {   // POST without an idempotency key
    return rest.postForObject("http://payments/charge", r, PaymentResult.class);
}
```
Answer: If the first call succeeds on the server but the response times out, the retry charges the customer again. Send an idempotency key and make the server deduplicate.

**Puzzle 4: will this start?**
```java
@CircuitBreaker(name = "x", fallbackMethod = "fallback")
public String load(String id) { ... }

private String fallback(Long id, Throwable t) { return "default"; }
```
Answer: The fallback is not matched because the parameter type differs (`Long` instead of `String`). Resilience4j requires the same return type and parameters (plus an optional exception parameter), so the fallback will not be invoked as intended and an error is raised.

## D. Design Round Prompt

**Design a funds-transfer service for a retail bank: 2,000 transfers per second peak, no lost or duplicate transfers, screening for compliance, full audit trail.**

- **Requirements:** correctness over speed, p99 acknowledgement under 300 ms, completion within seconds, 99.95% availability, regulatory audit.
- **Scale numbers:** 2,000 TPS peak means about 170 million per day at the extreme; use `[my number]` for real expectations. Partition Kafka topics by account or transfer id (for example 24 to 48 partitions) so order per transfer is kept.
- **Components:** API gateway (auth, rate limit, idempotency key check), Transfer service (local transaction with outbox), orchestrator for the saga (debit, screen, credit, notify), Ledger service (source of truth), Screening service behind breaker and bulkhead, Notification service, read model for balances and history, reconciliation job, audit store.
- **Bottlenecks:** ledger database writes (shard by account), screening latency (cache clean results briefly with care, bulkhead), Kafka consumer lag.
- **Failure handling:** idempotency keys, outbox, idempotent consumers, saga timeouts and DLQ, circuit breaker with fail-closed fallback, compensations as ledger reversals, daily reconciliation, runbooks.
- **Trade-offs:** orchestration visibility versus an extra component; eventual consistency of read models; cost of Kafka and operational maturity.

## E. Behavioural and Leadership Questions

1. **A production incident caused by a cascading failure.** Situation: [service, symptom]. Task: restore service and prevent a repeat. Action: [mitigation, then timeouts, breaker, bulkhead]. Result: [my number] fewer incidents.
2. **Disagreement on splitting a monolith.** Situation: [team wanted many services]. Action: proposed a modular monolith and a measurable trigger for extraction. Result: [outcome].
3. **Introducing a pattern across teams.** Action: wrote an ADR, a template service and a workshop. Result: adoption in [my number] services.
4. **Saying no to a risky design.** Situation: [shared database request]. Action: showed coupling risks and offered an events-based alternative. Result: [outcome].
5. **Mentoring an engineer on resilience.** Action: pair-reviewed timeouts and retries with a failure-injection test. Result: [outcome].

## F. Debugging Tips

| Symptom | Where to look |
|---|---|
| Duplicate records or postings | Idempotency key handling, consumer dedupe table, outbox relay duplicates, retry configuration |
| Missing downstream data | Outbox table (unpublished rows), relay logs, Kafka topic and consumer group offsets, DLQ |
| Stuck business flow | Saga state table by age, step timeouts, last event per trace id |
| Sudden fast failures | Circuit breaker state and metrics, actuator endpoint for breakers (verify exposure), fallback logs |
| High latency | Distributed trace to find the slow span, thread pool and connection pool metrics, GC and CPU |
| Consumer lag | Lag per partition, poison message, rebalances, slow downstream |
| One instance misbehaving | Readiness status, logs by instance, resource limits, recent deployment |

Tools: Prometheus and Grafana, Jaeger or Tempo or Zipkin, ELK or equivalent log platform, Kafka UI or command-line tools, Resilience4j metrics, `kubectl describe` and `kubectl logs`, WireMock or Toxiproxy for reproduction.

**Order:** confirm impact, check what changed, follow one trace id, find the failing hop, apply the safest mitigation (rollback, flag, breaker, scale), then root cause and prevention.

## G. Rapid-Fire Flash Cards

1. Pattern for the DB-plus-broker dual write? Transactional outbox.
2. Saga: what replaces rollback? Compensating transactions.
3. Does a saga give isolation? No.
4. Choreography vs orchestration? Events only vs central coordinator.
5. Why idempotent consumers? Delivery is at-least-once.
6. CQRS in one line? Separate models for reads and writes.
7. Event sourcing in one line? Store events, derive state by replay.
8. Circuit breaker states? Closed, Open, Half-Open.
9. Bulkhead purpose? Isolate resources per dependency.
10. Retry rule of thumb? Idempotent calls, backoff plus jitter, one layer.
11. What protects against an infinite wait? Timeouts and deadlines.
12. Gateway vs mesh? Edge traffic vs service-to-service traffic.
13. Strangler fig? Gradually route functionality to new services behind a facade.
14. Anti-corruption layer? Translation between legacy and new models.
15. Hystrix replacement? Resilience4j.
16. Ribbon replacement? Spring Cloud LoadBalancer.
17. Sleuth replacement on Boot 3? Micrometer Tracing.
18. Kafka ordering guarantee? Per partition only.
19. Fallback for compliance checks? Fail closed (manual review).
20. Serial availability of three 99.9% services? About 99.7%.

## H. Self-Test

1. Why is publishing to Kafka inside a `@Transactional` method unsafe, and what is the fix?
2. A saga has completed the debit but the credit step failed. What must happen and what must be true of that action?
3. Three layers each retry 3 times against one dependency. What is the worst-case load multiplier, and how do you prevent it?
4. Give two differences between an API gateway and a service mesh.
5. When is CQRS a bad idea?

## I. One-Page Cheat Sheet

**30-second answer:** Group patterns by problem. Boundaries: business capability and strangler fig. Edge: gateway and BFF. Data: database per service, saga with transactional outbox and idempotent consumers, CQRS where needed. Resilience: timeouts, one retry layer with backoff and jitter, circuit breaker, bulkhead, fail-closed fallbacks. Operations: tracing, central logs, metrics, canary releases.

**Five keywords:** saga, outbox, idempotency, circuit breaker, bulkhead.

**Three numbers:** 27x retry amplification (3 layers x 3 attempts); 99.7% availability for three 99.9% services in series; Resilience4j breaker defaults near 50% failure rate and 60 s open wait (verify).

**Three traps:**
1. Publishing events inside the business transaction.
2. Retrying non-idempotent calls.
3. A fallback that approves by default.

**Two follow-ups:**
- *How do you handle distributed transactions?* Keep invariants inside one service where possible; otherwise orchestrated saga with outbox, idempotent steps, compensations, timeouts and reconciliation.
- *Gateway or mesh?* Gateway for edge concerns, mesh for east-west mTLS, retries and telemetry; they complement each other.

### Self-Test Answers

1. The DB commit and the broker publish are two separate systems, so a crash or rollback can leave an event without data or data without an event. Fix: write an outbox row in the same transaction and publish it asynchronously (relay or CDC), with idempotent consumers.
2. Run compensation: reverse the debit (and any other completed steps in reverse order). The compensating action must be idempotent and retried until it succeeds, and the saga state must be persisted so it survives a crash.
3. Up to 27 calls reach the dependency for each original request (3 x 3 x 3). Retry at one layer only, use exponential backoff with jitter, a retry budget, and a circuit breaker.
4. Any two: gateway handles north-south (client to system) traffic while a mesh handles east-west (service to service); the gateway is a shared entry service while a mesh uses per-pod sidecars; gateways focus on routing, auth and aggregation while a mesh focuses on mTLS, retries and telemetry.
5. For simple CRUD domains, when reads and writes share the same shape and load, when the team cannot operate the extra infrastructure, or when strong immediate consistency is required for reads.