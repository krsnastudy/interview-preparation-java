# Hibernate N+1 Query - Interview Handbook

| Field | Value |
|---|---|
| Topic | Hibernate N+1 Query problem |
| Scope | - |
| Level | Senior / Lead / Architect |
| Java and Spring versions | Java 11 with Spring Boot 2.7 and Hibernate 5.6 (`javax.persistence`); notes for Java 17 and 21 with Spring Boot 3.x and Hibernate 6.x (`jakarta.persistence`) |
| Prerequisites | JPA entities and relationships, `@Transactional`, persistence context (first-level cache), basic SQL joins |
| Related topics | JPA fetch strategies, Open Session in View, JDBC batching, DTO projections, connection pooling (HikariCP), SQL indexing |
| Last reviewed | 29-Dec-2026 |
| Tags | hibernate, jpa, n+1, lazy-loading, join-fetch, entity-graph, batch-size, performance |

The N+1 problem turns one logical read into one query for the parents plus one extra query per parent for its associations. It is invisible with 10 rows in a test database and painful with 10,000 rows in production, which is why interviewers use it to separate people who use JPA from people who understand it.

---

## 1. What is it?

**Definition:** The N+1 select problem happens when an application runs 1 query to load N parent rows, and then N additional queries to load an association of each parent, instead of loading everything in a constant number of queries.

**Why it exists:** ORMs hide SQL behind object navigation. Writing `order.getItems()` looks like reading a field, but with lazy loading it can fire a SQL statement. Inside a loop it fires one per iteration.

**Problem it solves (by fixing it):** Query count that grows linearly with data size, which means latency, database load and connection-pool usage grow with it.

| Characteristic | Detail |
|---|---|
| Formula | Total queries = 1 + N for one association; 1 + N x k for k associations |
| Appears with | Lazy collections, lazy or eager `@ManyToOne` and `@OneToOne`, JPQL or Spring Data queries |
| Hidden by | Small test data, Open Session in View, entity serialization, Lombok `toString()` |
| Not a Hibernate bug | It is a fetch-plan mistake in the mapping or query |

**Key Takeaway:** N+1 is a data-access design problem: the fetch plan of a query must match what the code will actually use.

---

## 2. Why do we need it? (Why learn to fix it)

| Aspect | Detail |
|---|---|
| Business problem | A list screen or report that takes 300 ms in test takes 8 seconds in production, breaching the SLA |
| Technical problem | Each query is a network round trip; 200 queries at 1 to 2 ms each add 200 to 400 ms before any work. Connections stay busy, so the pool (HikariCP default 10) saturates under load |
| Limits of the previous approach | Making everything `EAGER` replaces lazy N+1 with eager N+1 and loads data you do not need. Raw JDBC avoids it but loses mapping convenience |
| Advantages of fixing it | Constant, predictable query count; lower DB CPU; higher throughput per connection |

**Key Takeaway:** The cost is not one slow query. It is hundreds of fast queries that multiply with data volume and concurrency.

---

## 3. Internal Working

### How the extra queries are triggered

1. `findAll()` runs `select ... from orders` and fills the **persistence context** with `Order` entities.
2. Lazy to-one associations are stored as **proxies** (subclasses generated at runtime) holding only the id.
3. Lazy collections are stored as **PersistentBag / PersistentSet** wrappers that are uninitialised.
4. The first call that needs the data (`proxy.getName()`, `collection.size()`, iteration) initialises it by issuing a SELECT, if a Session is open. Without a Session you get `LazyInitializationException`.
5. In a loop over N parents, this happens N times.

```
 orderRepository.findAll()                      select * from orders                    (1)
        |
        v   persistence context now holds:
     Order#1 { customer = Proxy(id=7), items = PersistentSet(uninitialised) }
     Order#2 { customer = Proxy(id=7), items = PersistentSet(uninitialised) }
     ...
        |
 for (Order o : orders)
        |-- o.getCustomer().getName()  -> proxy initialise ->  select * from customer where id=?     (+1 per DISTINCT customer)
        |-- o.getItems().size()        -> collection init   ->  select * from order_item where order_id=?  (+1 per order)
```

### Why EAGER does not help with queries

- `em.find()` honours the mapping and loads an eager association with a join.
- A JPQL, Criteria or Spring Data **query is executed as written**; it ignores the static fetch plan. Hibernate then loads each `EAGER` association with a **secondary select**, which is still N+1. This is the classic surprise: `@ManyToOne` and `@OneToOne` default to EAGER in JPA.

### How each fix changes the SQL

| Fix | SQL produced | Queries |
|---|---|---|
| `JOIN FETCH` / `@EntityGraph` | One query with joins | 1 |
| Batch fetching (`@BatchSize`, `default_batch_fetch_size`) | `where order_id in (?,?,...)` per batch, driven by the BatchFetchQueue that collects uninitialised collections in the persistence context | 1 + ceil(N / batch size) |
| `@Fetch(SUBSELECT)` | Re-runs the original query as a subquery for all children | 2 |
| DTO projection | One query selecting only needed columns, no entities | 1 |

**Key Takeaway:** Lazy loading itself is fine. The failure is touching lazy data one parent at a time, so fix the fetch plan, not the mapping defaults.

---

## 4. Architecture and Components

| Component | Responsibility | What breaks if it misbehaves |
|---|---|---|
| Persistence context (first-level cache) | Identity map per Session; returns the same instance for the same id | Loading many entities bloats memory; cached to-one entities reduce N+1 to distinct ids |
| Proxy (to-one lazy) | Placeholder that loads on first access | `final` classes or methods cannot be proxied; access after Session close throws `LazyInitializationException` |
| PersistentCollection (bag, set, list) | Lazy wrapper for collections | Two `List` (bag) collections in one fetch causes `MultipleBagFetchException` |
| FetchType | Static default: LAZY or EAGER | EAGER on collections forces loads on every query |
| FetchMode (JOIN, SELECT, SUBSELECT) | How Hibernate loads an association | Wrong mode creates extra queries or huge joins |
| Entity graph | Per-query fetch plan, declarative | Combined with pagination on collections it still pages in memory |
| BatchFetchQueue | Groups uninitialised entities and collections to load together | Disabled by default (`default_batch_fetch_size = -1`) |
| Open Session in View (OSIV) | Keeps the Session open through view rendering | Hides lazy loads in controllers and JSON serialisation; holds a connection longer |
| Statistics / SQL logging | Counts statements and fetches | Without them N+1 goes unnoticed |
| JDBC batcher | Groups inserts and updates | `IDENTITY` ids disable insert batching |

---

## 5. Visual Flow

```
 BEFORE (N+1)                                AFTER (fetch plan matches usage)

 Controller                                  Controller
    |                                           |
    v                                           v
 Service.findAll()                           Service.list()
    |  1 query: orders                          |  1 query: orders JOIN customer
    v                                           |  (+ 1 query: items WHERE order_id IN (...))
 loop over 100 orders                           v
    |  +100 queries: customer                DTO list
    |  +100 queries: items                      |
    v                                           v
 201 round trips                             1 to 2 round trips
```

**Key Takeaway:** Decide per use case what data the caller needs and load exactly that, in a fixed number of queries.

---

## 6. Code Examples

### Basic (Java 11, Boot 2.7): the problem

```java
import java.math.BigDecimal;
import java.util.LinkedHashSet;
import java.util.Set;
import javax.persistence.*;                       // Boot 3 / Hibernate 6: jakarta.persistence.*

@Entity
@Table(name = "orders")
public class Order {
    @Id @GeneratedValue(strategy = GenerationType.SEQUENCE)
    private Long id;
    private String status;
    private BigDecimal total;

    // JPA default for @ManyToOne is EAGER, so we always declare LAZY explicitly
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "customer_id")
    private Customer customer;

    // @OneToMany is LAZY by default. A Set avoids MultipleBagFetchException when fetching two collections.
    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true)
    private Set<OrderItem> items = new LinkedHashSet<>();

    // getters omitted for brevity
}
```

```java
@Service
public class OrderQueryService {
    private final OrderRepository orderRepository;
    public OrderQueryService(OrderRepository orderRepository) { this.orderRepository = orderRepository; }

    @Transactional(readOnly = true)
    public List<OrderView> listOrdersBad() {
        List<Order> orders = orderRepository.findAll();            // 1 query
        return orders.stream()
            .map(o -> new OrderView(
                o.getId(),
                o.getCustomer().getName(),                          // +1 query per distinct customer (proxy init)
                o.getItems().size()))                               // +1 query per order (collection init)
            .collect(Collectors.toList());
    }
}
```

SQL log for 100 orders: 1 select on `orders`, up to 100 on `customer`, 100 on `order_item`.

### Intermediate: three fixes

```java
public interface OrderRepository extends JpaRepository<Order, Long> {

    // Fix 1: JOIN FETCH. One SQL with joins. DISTINCT removes duplicate roots in Hibernate 5
    // (Hibernate 6 de-duplicates root entities automatically).
    @Query("select distinct o from Order o join fetch o.customer left join fetch o.items where o.status = :status")
    List<Order> findWithCustomerAndItems(@Param("status") String status);

    // Fix 2: declarative entity graph. Same effect, keeps the derived query readable.
    @EntityGraph(attributePaths = {"customer", "items"})
    List<Order> findByStatus(String status);

    // For pages, fetch only the to-one association in the same query (safe for pagination).
    @Override
    @EntityGraph(attributePaths = "customer")
    Page<Order> findAll(Pageable pageable);
}
```

```java
// Fix 3: batch fetching on the collection. N+1 becomes 1 + ceil(N / 50), and it works with pagination.
@OneToMany(mappedBy = "order")
@org.hibernate.annotations.BatchSize(size = 50)
private Set<OrderItem> items = new LinkedHashSet<>();
```

### Production-grade: DTO projection, two-query pagination and a statement-count test

```java
// Read model for the list screen: only the columns we need, no entities, no lazy surprises
public final class OrderSummary {
    private final Long id;
    private final BigDecimal total;
    private final String customerName;
    public OrderSummary(Long id, BigDecimal total, String customerName) {   // used by the JPQL constructor expression
        this.id = id; this.total = total; this.customerName = customerName;
    }
    // getters omitted
}

public interface OrderRepository extends JpaRepository<Order, Long> {

    // One query, read-only, ideal for list endpoints
    @Query("select new com.bank.orders.OrderSummary(o.id, o.total, c.name) " +
           "from Order o join o.customer c where o.status = :status")
    List<OrderSummary> findSummaries(@Param("status") String status);

    // Two-query pagination, step 1: page of ids only. Pagination runs in SQL because no collection is fetched.
    @Query(value = "select o.id from Order o", countQuery = "select count(o) from Order o")
    Page<Long> findIds(Pageable pageable);

    // Step 2: load those orders with collections fetched in one go
    @Query("select distinct o from Order o join fetch o.customer left join fetch o.items where o.id in :ids")
    List<Order> findWithItemsByIdIn(@Param("ids") List<Long> ids);
}

@Service
public class OrderPageService {
    private final OrderRepository repo;
    public OrderPageService(OrderRepository repo) { this.repo = repo; }

    @Transactional(readOnly = true)
    public Page<OrderDto> page(Pageable pageable) {
        Page<Long> ids = repo.findIds(pageable);                              // query 1 (paged ids)
        Map<Long, Order> byId = repo.findWithItemsByIdIn(ids.getContent())    // query 2 (entities + children)
                .stream().collect(Collectors.toMap(Order::getId, Function.identity()));
        // The IN query does not keep the page order, so rebuild it from the id list
        List<OrderDto> content = ids.getContent().stream()
                .map(byId::get).map(OrderDto::from).collect(Collectors.toList());
        return new PageImpl<>(content, pageable, ids.getTotalElements());
    }
}
```

```java
// Guard against regressions: assert the number of SQL statements, not just the result
@DataJpaTest(properties = "spring.jpa.properties.hibernate.generate_statistics=true")
class OrderQueryCountTest {

    @Autowired private EntityManagerFactory emf;
    @Autowired private EntityManager em;
    @Autowired private OrderRepository repo;

    @Test
    void listing_uses_a_constant_number_of_statements() {
        seedOrders(50);                                   // helper that saves 50 orders with items
        em.flush();
        em.clear();                                       // empty the persistence context so data is really re-read

        Statistics stats = emf.unwrap(SessionFactory.class).getStatistics();
        stats.clear();

        repo.findWithCustomerAndItems("NEW").forEach(o -> o.getItems().size());

        // With JOIN FETCH this is 1. With N+1 it would be about 100. Keep the bound tight.
        assertThat(stats.getPrepareStatementCount()).isLessThanOrEqualTo(2);
    }
}
```

```yaml
# application.yml: diagnostics and safety nets (dev and test; keep statistics off in production unless sampled)
spring:
  jpa:
    open-in-view: false                    # do not hide lazy loads in the web layer
    properties:
      hibernate:
        default_batch_fetch_size: 50       # safety net: any missed N+1 becomes 1 + ceil(N/50)
        generate_statistics: true
        jdbc:
          batch_size: 50                   # group inserts and updates
        order_inserts: true
        order_updates: true
        query:
          fail_on_pagination_over_collection_fetch: true   # fail fast instead of paging in memory (verify for your version)
logging:
  level:
    org.hibernate.SQL: DEBUG               # statements; never log bind values with PII in production
```

---

## 7. Real Production Example

Illustrative banking scenario (not a statement about any specific project).

**Context:** A credit-risk "exposure by facility" screen lists 500 facilities with counterparty name, collateral count and latest rating. Each facility maps to `Counterparty` (`@ManyToOne`), `Collateral` (`@OneToMany`) and `Rating` (`@OneToMany`).

**Symptom:** The page takes [my number] seconds; the database shows the same three statements executing about 1,500 times per page load; the connection pool shows pending threads during the morning peak.

```
 Before:  1 (facilities) + 500 (counterparty) + 500 (collateral) + 500 (rating) = 1,501 statements

 After:   1 DTO query for the list (facility join counterparty, with aggregated counts)
          + 1 detail query only when a row is opened (fetch join, single facility)
          Result: 1 statement for the list, 1 to 2 for the detail.
```

**Design decisions**
- The list is a read model, so use a DTO projection with aggregates (`count`, latest rating via subquery) instead of entities.
- The detail view uses an entity graph for one facility.
- Pagination uses the ids-then-entities pattern.
- Foreign-key columns (`facility_id` on collateral and rating) are indexed, otherwise the IN and join queries scan tables (DB2 does not create FK indexes automatically; verify for your database).
- A query-count test protects the endpoint.

**Outcome to aim for:** statements per request drop from 1,501 to 1 to 2, p95 from [my number] to [my number] ms, pool pending threads to zero.

---

## 8. Design Decisions and Alternatives

| Option | Pros | Cons | Choose when | Avoid when |
|---|---|---|---|---|
| DTO projection | Fewest columns, fastest, no lazy surprises, safe serialisation | Mapping code; not for updates | Read-only lists, reports, APIs | You need to modify entities |
| `JOIN FETCH` / entity graph | Single query, full entities | Cartesian product with several collections; in-memory paging with collections | One collection, no pagination, detail screens | Pagination over collections; two or more large collections |
| Batch fetching (`@BatchSize`, global size) | Works with pagination, no query rewrite | Still 1 + ceil(N/B) queries; `IN` list size limits | Safety net, paged lists | You need exactly one query |
| `@Fetch(SUBSELECT)` | Two queries for all children | Re-runs the original query; heavy if it is expensive or paged | Moderate result sets, full load of children | Paged or very expensive parent queries |
| Ids-then-entities (two queries) | Correct pagination with fetched collections | More code | Paged lists needing children | Simple cases |
| Second-level / query cache | Avoids repeat DB hits | Staleness, invalidation, memory | Rarely changing reference data | Frequently changing transactional data |
| Native SQL or jOOQ | Full control | Loses mapping, portability | Complex reports | Standard CRUD |

**What would make me reverse the decision:** a DTO query growing into a large hand-maintained SQL that duplicates domain rules (then reconsider entities and a read model), or batch size causing very large IN lists on the database.

**Key Takeaway:** There is no single fix. Choose by access pattern: list, detail, paged, or report.

---

## 9. Failure Modes and Resilience

| What fails | How I detect it | Blast radius | Mitigation | Rollback |
|---|---|---|---|---|
| Latency grows linearly with data | p95 rises with result size; statement count per request high | One endpoint, then the pool | Fix fetch plan, add DTO query | Revert query change |
| Connection pool exhaustion | `hikaricp_connections_pending` above 0, timeouts | Whole service | Fix N+1, set pool limits, shorten transactions | Scale out temporarily, limit endpoint |
| Fetch join with pagination (in memory) | Hibernate warning (HHH000104 in Hibernate 5) and high heap use | Memory spikes, OOM on large tables | Ids-then-entities, batch size, fail-fast setting | Remove collection fetch |
| `MultipleBagFetchException` | Startup or query error | Feature unusable | Use `Set`, `@OrderColumn`, or separate queries | Revert mapping change |
| Cartesian explosion (two collections joined) | Row count = product of child counts; slow query, big result | DB and app memory | Fetch collections in separate queries | Revert to batch fetching |
| `LazyInitializationException` after turning OSIV off | Errors at serialisation or view layer | Endpoints returning entities | Return DTOs, fetch required data in the service | Re-enable OSIV only as a short-term bridge |
| Unbounded list endpoint amplifies N+1 | One request fires thousands of queries | DB CPU, other tenants | Mandatory pagination, max page size, rate limits | Throttle |
| Global batch size creating huge IN lists | Slow plans, DB parameter limits | Specific queries | Moderate size (about 16 to 50), measure | Lower the value |

**Key Takeaway:** Most N+1 incidents end as connection-pool exhaustion, so pool metrics are the early warning.

---

## 10. Security and Compliance

- **Entity exposure:** returning entities from controllers can serialise lazy associations and leak fields (PII, internal flags) or trigger loads. Return DTOs.
- **Over-fetching:** loading full entities for a list reads columns the caller should not see. Projections follow least privilege.
- **Denial of service:** unbounded lists plus N+1 let a single request generate thousands of queries. Enforce pagination and maximum page sizes.
- **Logging:** SQL logs with bind parameters can contain account numbers and personal data. Do not enable bind logging in production; mask where needed.
- **Dynamic queries:** building `JOIN FETCH` or `ORDER BY` from user input invites JPQL injection. Use parameters and allow-listed sort fields.
- **Audit:** keep the evidence of which queries ran for sensitive reads when regulation requires it, without logging the values.
- **Connections:** OSIV keeps a connection for the whole request, which makes slow clients a resource-exhaustion vector.

**Key Takeaway:** Fixing N+1 with DTOs also improves security, because the API exposes only the fields it intends to.

---

## 11. Observability, Performance and Capacity

| Signal | Source | Alert idea |
|---|---|---|
| Statements per request | Datasource proxy or p6spy in non-prod; APM span counts in prod | A request with more than about 50 statements |
| Hibernate statistics | `generate_statistics=true`, `entityFetchCount`, `collectionFetchCount`, `queryExecutionCount` (Micrometer `hibernate_*` metrics when enabled; verify names) | Fetch counts growing with page size |
| Repeated identical SQL | APM trace, DB statement statistics (for example `pg_stat_statements` or the database monitor) | Same statement with very high call count |
| Pool pressure | `hikaricp_connections_active`, `_pending`, `_acquire` | Pending above 0 for 1 minute |
| Latency | Endpoint p95 and p99 against SLO | SLO burn rate |

**Back-of-envelope**
- Statements = 1 + N x k. For N = 100 and k = 2: 201 statements. At 1.5 ms per round trip (network plus parse plus fetch) that is about 300 ms of pure waiting.
- Connection hold time = statements x time per statement. A pool of 10 connections with 300 ms hold time serves at most about 33 requests per second. After the fix (about 15 ms hold time) the same pool serves about 660 requests per second. These are illustrative; measure your own.
- With batch size B: statements = 1 + ceil(N / B). For N = 120 and B = 50 that is 4.
- First bottleneck: connection pool, then database CPU, then network.

**Memory and CPU:** entities cost more than DTOs (snapshots for dirty checking). For read-only work use `@Transactional(readOnly = true)` and projections. For big loops clear the persistence context in chunks.

---

## 12. Version Evolution

| Area | Java 11 / Boot 2.x / Hibernate 5.x | Java 17 and 21 / Boot 3.x / Hibernate 6.x |
|---|---|---|
| Namespace | `javax.persistence` | `jakarta.persistence` |
| `DISTINCT` with `JOIN FETCH` | Needed to de-duplicate roots (also sent to SQL) | Root entities de-duplicated automatically; `DISTINCT` rarely needed |
| Pagination warning | HHH000104 "applying in memory" | Different message code; same risk. Use the fail-fast setting |
| Query engine | Legacy HQL parser | New semantic query model with better SQL generation |
| Default fetch types | `@ManyToOne` and `@OneToOne` EAGER, collections LAZY | Unchanged (JPA spec), so you still set LAZY explicitly |
| Records as DTOs | Not available | Records work well as DTOs (Java 16+, with constructor expressions or Spring Data projections; verify your versions) |
| Virtual threads (Java 21) | - | Many concurrent requests reach the pool faster, so N+1 exhausts connections sooner. Pool size becomes the limit |
| Spring Data | `getOne` | `getReferenceById` |

**Migration from Java 11 / Boot 2.x to 17 / Boot 3.x:** upgrade to the latest 2.7.x, move to `jakarta`, compare statement counts before and after on the key endpoints (Hibernate 6 can change generated SQL), and re-run the query-count tests.

---

## 13. Testing Strategy

| Level | What and how |
|---|---|
| Unit | Mapping and DTO mapping logic without a database |
| Slice (`@DataJpaTest`) | Repositories with statement-count assertions using Hibernate Statistics or a datasource proxy |
| Integration (Testcontainers) | Real database engine: H2 differs in SQL, locking and `IN` list behaviour |
| Contract | API responses are DTOs with stable fields |
| Load | Production-like volume: N+1 is invisible at 10 rows and obvious at 10,000 |
| Architecture | ArchUnit rule: controllers must not return or accept entities |

**What not to mock:** the database in fetch-plan tests. The thing under test is the SQL that Hibernate generates.

---

## 14. Migration and Modernisation

1. **Measure:** capture statements per request for the top 20 endpoints (APM or proxy).
2. **Make mappings explicit:** set `fetch = LAZY` on all `@ManyToOne` and `@OneToOne` (inverse `@OneToOne` cannot be lazy without bytecode enhancement or a shared primary key, so plan for that); remove `EAGER` on collections.
3. **Add the safety net:** `default_batch_fetch_size` of 16 to 50.
4. **Fix hot paths:** DTO projections for lists, entity graphs for details, ids-then-entities for paged lists.
5. **Turn OSIV off:** do it module by module and return DTOs from services.
6. **Guardrails:** query-count tests, ArchUnit rules, PR checklist.
7. **Rollback:** each step is configuration or a single repository change, so revert per endpoint.

---

## 15. Common Mistakes

| Wrong approach | Problem and production impact | Correct approach |
|---|---|---|
| Changing everything to `EAGER` | Loads unused data on every query; still N+1 for JPQL | Keep LAZY, fetch per use case |
| `JOIN FETCH` a collection with `Pageable` | Hibernate pages in memory, risking OOM | Ids-then-entities or batch fetching |
| Fetching two `List` collections together | `MultipleBagFetchException`; or Cartesian product when switched to `Set` | Separate queries per collection |
| Returning entities from REST controllers | Lazy loads in serialisation, data leaks | Return DTOs |
| Leaving OSIV on | N+1 hidden in controllers; connection held per request | `open-in-view=false` and fetch in the service |
| Lombok `@Data` / `@ToString` on entities | `toString()` or `hashCode()` initialises associations | Exclude associations; use id-based `equals` and `hashCode` |
| Testing with 5 rows | N+1 passes tests, fails in production | Query-count assertions and realistic volumes |
| Looking at average latency only | Hides the tail | Track p95 and p99 and statements per request |
| Relying on second-level cache as the fix | Stale data, cold-cache spikes | Fix the fetch plan first |

---

## 16. Best Practices

- **Coding standards:** every association declared `LAZY`; collections as `Set` unless order matters; services return DTOs; no entities in controllers.
- **Performance:** one fetch plan per use case; DTO projections for lists; `readOnly = true` for queries; index foreign keys.
- **Thread safety:** entities and persistence contexts are not thread-safe; never share them across threads or cache entity instances in singletons.
- **Scalability:** mandatory pagination with a maximum page size; right-size the connection pool; keep transactions short.
- **Logging:** SQL logging in dev, statement counts in tests, no bind values in production.
- **Monitoring:** statements per request, pool pending threads, top SQL by call count.
- **Safety nets:** `default_batch_fetch_size`, fail-fast pagination setting, `open-in-view=false`.

---

## 17. When to Use and When NOT to Use (each fix)

**Use `JOIN FETCH` or entity graphs when:**
- Loading one aggregate (detail view) with one collection.
- The query is not paginated.

**Use DTO projections when:**
- List screens, search results, reports, exports.

**Use batch fetching when:**
- You need pagination and cannot rewrite every query, or as a global safety net.

**Do NOT:**
- Fetch several collections in one query (rows multiply).
- Combine collection fetch with pagination.
- Use `EAGER` to "make the error go away".
- Add a cache before measuring the statement count.

---

## 18. Comparison Table

| Feature | JOIN FETCH / Entity graph | Batch fetch | Subselect | DTO projection |
|---|---|---|---|---|
| Advantages | One query, full entities | Works with paging, minimal code | Two queries total | Fewest columns, fastest |
| Disadvantages | Row multiplication, in-memory paging with collections | Several queries remain | Expensive original query is repeated | No entity state, extra classes |
| Performance | Excellent for small child sets | Good, predictable | Good for non-paged sets | Best for reads |
| Best use case | Detail view | Paged lists, safety net | Moderate full loads | Lists, reports |

**Real-life analogy:** a waiter who goes to the kitchen once per dish is N+1. Taking the whole table's order and fetching it in one trip is JOIN FETCH. A waiter who collects 50 dishes at a time is batch fetching. Printing only the menu the guest asked for is a DTO projection.

---

## 19. My Project Story (STAR)

Replace the placeholders with your real facts before an interview.

- **Situation:** In [project, for example a credit-risk or exposure reporting service on Spring Boot, JPA and DB2], the [endpoint] slowed down to [my number] seconds as data grew; the database showed [my number] statements per request.
- **Decision and why:** I found N+1 using [SQL logs, Hibernate statistics, APM]. I chose [DTO projection / fetch join / batch size / ids-then-entities] because [access pattern, pagination, collection count].
- **Result:** Statements per request fell from [my number] to [my number]; p95 from [my number] ms to [my number] ms; pool pending threads disappeared.
- **What I would do differently:** [add query-count tests earlier, turn off Open Session in View from day one, review fetch plans in code review].

**3-line spoken version:** "An endpoint became slow as data grew. SQL logs showed hundreds of repeated lazy-load queries, so I replaced them with [fix]. Statements dropped from [x] to [y], p95 from [a] to [b] ms, and I added a statement-count test so it cannot regress."

---

## 20. Leadership Angle

- **Mentoring:** teach one habit, "count the SQL". Show a junior the log of the loop they wrote and let them find the problem.
- **Code review checks:** association fetch types explicit; no entity in controller signatures; loops that touch associations; `JOIN FETCH` with `Pageable`; Lombok on entities; new list endpoints with pagination and max size.
- **Team standard:** `open-in-view=false`, global batch fetch size, a base test class with statement-count helpers, an ArchUnit rule against exposing entities, and a short "data access checklist" in the PR template.
- **Governance:** a dashboard of statements per request per service, reviewed in the engineering sync.

---

## 21. Myths and Wrong Answers

| Common wrong statement | Correction |
|---|---|
| "Lazy loading causes N+1, so use EAGER" | Lazy is not the cause. Touching lazy data one parent at a time is. EAGER with queries still gives N+1 |
| "`findAll()` is one query" | It is one query for the parents; associations may add more |
| "`@ManyToOne` is lazy by default" | It is EAGER by default in JPA |
| "N+1 only affects collections" | To-one associations (including EAGER ones) cause it too |
| "JOIN FETCH is always the best fix" | It breaks with pagination and multiple collections |
| "The second-level cache fixes N+1" | It may hide it but adds staleness; fix the fetch plan |
| "Open Session in View is harmless" | It hides lazy loading and holds connections longer |
| "It only matters at scale" | It is cheap to prevent early and expensive to find late |
| "N+1 is always N+1 queries" | For to-one associations the persistence context caches by id, so it is 1 plus the number of distinct associated entities |

---

## 22. Numbers to Remember

| Item | Value |
|---|---|
| Queries with one lazy association | 1 + N |
| Queries with k associations | 1 + N x k |
| Queries with batch size B | 1 + ceil(N / B) |
| Subselect fetch | 2 queries |
| JPA default fetch | `@ManyToOne` and `@OneToOne` EAGER; `@OneToMany` and `@ManyToMany` LAZY |
| `hibernate.default_batch_fetch_size` default | -1 (disabled) |
| Common batch size range | About 16 to 50 (measure) |
| Spring Boot `spring.jpa.open-in-view` default | `true` (with a startup warning) |
| HikariCP default pool size | 10 |
| `MultipleBagFetchException` trigger | Two or more `List` (bag) collections fetched together |
| Insert batching | Needs `hibernate.jdbc.batch_size`; `IDENTITY` ids disable it |

---

## 23. Answer Ladder

**Question: "What is the N+1 problem and how do you fix it?"**

| Level | Answer |
|---|---|
| Junior | "It runs too many queries. Use JOIN FETCH." |
| Mid | "One query for parents and one per parent for lazy associations. Fix with JOIN FETCH, entity graphs or batch size." |
| Senior | "It is a fetch-plan mismatch. I detect it with SQL logs, Hibernate statistics and statement-count tests, then choose per use case: DTO projection for lists, fetch join or graph for single aggregates, ids-then-entities or batch fetching for pagination. I set associations LAZY, turn Open Session in View off, add a global batch size as a safety net, and guard endpoints with query-count tests." |

---

## 24. Speak It

**30-second answer (about 90 words):**
"N+1 happens when I load N parent rows with one query and then Hibernate runs one more query for each parent to load a lazy association, so 100 orders become 201 queries. It is a fetch-plan problem, not a Hibernate bug. I detect it with SQL logging and Hibernate statistics, and I fix it by loading what the use case needs: DTO projections for lists, JOIN FETCH or entity graphs for a single aggregate, and batch fetching or an ids-then-entities query when I need pagination. I also turn off Open Session in View and add statement-count tests."

**60-second answer (about 170 words):**
"The N+1 problem is one query for the parents plus N queries for associations that are touched one at a time. It happens with lazy collections in loops, and also with EAGER mappings, because JPQL and Spring Data queries ignore the static fetch plan and Hibernate loads each eager association with a secondary select.

I treat it as a design issue. I keep every association LAZY, then decide the fetch plan per use case. For list screens I use DTO projections. For a detail view I use a fetch join or an entity graph. For paginated lists with collections I avoid fetch join, because Hibernate would page in memory, so I use an ids-first query followed by a fetch query, or batch fetching with a global batch size as a safety net. Fetching two collections together causes MultipleBagFetchException or a Cartesian product, so I split them.

To prevent regressions I set open-in-view to false, return DTOs, and assert statement counts in tests. In [project] I [project hook]."

**TL;DR**

| Topic | Summary |
|---|---|
| Purpose | Load associated data in a constant number of queries |
| Internal working | Proxies and persistent collections initialise on first access; each access in a loop issues a SQL query |
| Best for | Fixes per use case: DTO (lists), fetch join or graph (detail), batch or two-query (paged) |
| Avoid | EAGER everywhere, fetch join with pagination, several collections in one query, entities in controllers |
| Advantages | Constant query count, lower latency and DB load |
| Disadvantages | Extra mapping code, tuning, tests |
| Performance | Query count falls from 1 + N x k to 1 to 2 (or 1 + ceil(N/B)) |
| Interview keyword | Fetch plan, JOIN FETCH, EntityGraph, BatchSize, DTO projection, OSIV, MultipleBagFetchException |

---

## 25. Related Topics and Resources

**Related topics:** JPA fetch strategies and mapping defaults, Open Session in View, HikariCP tuning, JDBC batching and sequences, SQL indexing and execution plans, DTO and MapStruct mapping, optimistic and pessimistic locking.

**Official documentation**
- Hibernate ORM documentation: hibernate.org/orm/documentation (fetching chapter in the User Guide)
- Spring Data JPA reference: docs.spring.io/spring-data/jpa/reference
- Spring Boot reference, "Data Access" and JPA properties: docs.spring.io/spring-boot

**Books and articles**
- *High-Performance Java Persistence* (Vlad Mihalcea)
- *Java Persistence with Hibernate* (Bauer, King, Gregory)
- Search: "Vlad Mihalcea N+1 query problem" and "Thorben Janssen Hibernate N+1 select"

**Tools**
- Search: "datasource-proxy GitHub" and "p6spy GitHub" for SQL counting and logging
- Search: "hypersistence-utils SQLStatementCountValidator"

**Videos (search phrases)**
- "Vlad Mihalcea Hibernate performance talk"
- Channels "Java Brains" and "Amigoscode": search "Hibernate lazy vs eager N+1"

Verify every link before relying on it.

---
---

# PART 2 - Hibernate N+1 Query Q&A Bank

## A. Interview Questions

**Q1. What is the N+1 problem?**
Expected: One query loads N parents, then N more queries load an association for each parent. Total 1 + N (or 1 + N x k). It is caused by touching lazy (or secondarily-loaded eager) data one entity at a time.
Follow-up: *Why is it not noticed in development?* Tests use few rows, and local databases hide round-trip cost.

**Q2. Which JPA associations are EAGER by default?**
Expected: `@ManyToOne` and `@OneToOne` are EAGER; `@OneToMany` and `@ManyToMany` are LAZY.
Follow-up: *Why is that a trap?* A JPQL query ignores the eager mapping and loads each eager association with a separate select, producing N+1.

**Q3. Why does `em.find()` not show N+1 for EAGER but JPQL does?**
Expected: `find` uses the entity loader with the mapped fetch plan (joins). JPQL executes the query as written, then loads EAGER associations by secondary selects.
Follow-up: *What do you do about it?* Make associations LAZY and add the fetch in the query.

**Q4. Does making associations LAZY solve it?**
Expected: No. Lazy is a prerequisite because it lets you choose the fetch plan per query. The problem returns whenever code touches lazy data in a loop.
Follow-up: *What solves it?* Fetch joins, entity graphs, batch fetching or DTO projections.

**Q5. JOIN FETCH vs EntityGraph?**
Expected: Both load associations in the same query. JOIN FETCH is in the JPQL text; an entity graph is declarative and reusable (`@EntityGraph` on repository methods). Both have the same pagination and multiple-collection pitfalls.
Follow-up: *Which would you choose in Spring Data?* `@EntityGraph` for derived queries, JOIN FETCH when I need control of the query.

**Q6. Why is JOIN FETCH with pagination dangerous?**
Expected: A collection join multiplies rows per parent, so SQL `LIMIT` would cut parents incorrectly. Hibernate therefore loads all rows and applies paging in memory (HHH000104 in Hibernate 5), risking OOM.
Follow-up: *Alternatives?* Ids-then-entities (two queries) or batch fetching.

**Q7. What is `MultipleBagFetchException`?**
Expected: Hibernate cannot fetch two `List` collections (bags) in one query because it cannot tell duplicates apart. Fix by using `Set`, adding `@OrderColumn`, or fetching collections in separate queries.
Follow-up: *Why not just change to Set?* It removes the exception but you still get a Cartesian product, so separate queries are better.

**Q8. What is the Cartesian product problem?**
Expected: Joining two collections returns rows = children1 x children2 per parent (for example 20 items x 10 payments = 200 rows per order), wasting bandwidth and memory.
Follow-up: *Detection?* Row count and SQL result size far larger than expected.

**Q9. How does batch fetching work?**
Expected: With `@BatchSize` or `default_batch_fetch_size`, when one lazy association is initialised Hibernate also loads others that are uninitialised in the persistence context, using `where id in (...)` up to the batch size. Queries become 1 + ceil(N/B).
Follow-up: *Limits?* Still several queries; large IN lists can hurt some databases.

**Q10. When would you use `FetchMode.SUBSELECT`?**
Expected: To load all children of the parents from the original query in a second query that embeds the original query as a subquery. Good for moderate sets without pagination.
Follow-up: *Risk?* An expensive original query runs twice.

**Q11. How do you detect N+1 in tests and production?**
Expected: Tests: Hibernate Statistics (`getPrepareStatementCount`), datasource proxy, query-count assertions. Production: APM spans showing repeated identical SQL, database top-SQL by calls, metrics for statements per request and pool pending threads.
Follow-up: *Which is best for prevention?* Failing tests in CI on statement count.

**Q12. What is Open Session in View and why is it risky?**
Expected: A web filter or interceptor that keeps the EntityManager open until the response is rendered, so lazy loading works in controllers and serialisers. Risks: hides N+1, holds a connection for the whole request, blurs transaction boundaries. Spring Boot enables it by default.
Follow-up: *What do you do instead?* Set `spring.jpa.open-in-view=false` and load needed data in the service layer, returning DTOs.

**Q13. DTO projection vs entity fetching?**
Expected: Projections select only needed columns and avoid managed-entity overhead and lazy issues; ideal for reads. Entities are for modifying state.
Follow-up: *Interface or class projections?* Interface projections are quick; constructor expressions and records are explicit and type-safe.

**Q14. Does the second-level cache fix N+1?**
Expected: It can reduce database hits for entity lookups by id but does not change the query pattern; it adds staleness and invalidation cost, and queries are not cached unless the query cache is enabled.
Follow-up: *When is it appropriate?* Rarely changing reference data.

**Q15. Can N+1 occur on writes?**
Expected: Yes: one insert or update statement per row. Fix with JDBC batching (`hibernate.jdbc.batch_size`, ordered inserts) and a sequence-based id generator because `IDENTITY` disables insert batching.
Follow-up: *Other write amplification?* Cascade merges and orphan removal loading collections first.

**Q16. Why can Lombok cause lazy loading?**
Expected: Generated `toString()`, `equals()` and `hashCode()` that include associations initialise them (and can recurse in bidirectional mappings).
Follow-up: *Fix?* Exclude associations; implement id-based equality.

**Q17. What causes `LazyInitializationException` and what is the wrong fix?**
Expected: Accessing an uninitialised proxy or collection after the Session is closed. Wrong fix: switch to EAGER or enable OSIV everywhere. Right fix: fetch what is needed inside the transaction and return DTOs.
Follow-up: *`Hibernate.initialize()`?* Works but is a manual per-association trigger, usually better replaced by a fetch plan.

**Q18. How do you prevent N+1 across a team?**
Expected: LAZY by default, `open-in-view=false`, global batch size, DTO-only controllers (ArchUnit), statement-count tests, PR checklist, dashboards on statements per request.
Follow-up: *How do you keep it from regressing?* Tests that fail on count and alerting on query counts in APM.

## B. Scenario-Based Questions

**S1. An endpoint was fast at launch and now takes 6 seconds. What do you check?**
- Clarify: data growth, recent code changes, statements per request.
- Approach: SQL log or APM trace to see repeated identical selects; check the loop in the service or serialiser; count statements.
- Fix: choose the fetch plan by use case; add a statement-count test.
- Risk: fixing the symptom with a cache.

**S2. After adding a second `List` collection, the app fails with `MultipleBagFetchException`.**
- Approach: change collections to `Set` or fetch them separately; prefer separate queries to avoid a Cartesian product.
- Trade-offs: more queries versus huge result sets.

**S3. Turning off Open Session in View caused `LazyInitializationException` in 30 places.**
- Approach: list the endpoints; for each decide DTO projection or fetch plan in the service; migrate module by module; keep a temporary allow-list while migrating.
- Risk: re-enabling OSIV globally and losing the benefit.

**S4. A paged endpoint with `join fetch` logs an in-memory pagination warning and the heap spikes.**
- Approach: switch to ids-then-entities or batch fetching; enable the fail-fast setting; add a maximum page size.

**S5. The database shows 5,000 identical `select ... from collateral where facility_id=?` per minute.**
- Approach: trace to the caller; confirm loop access; fix with batch fetch or a fetch plan; check an index exists on `facility_id`.
- Prevention: top-SQL-by-calls alert.

**S6. A report needs four levels of hierarchy (portfolio, facility, collateral, valuation) for 100,000 rows.**
- Approach: do not use entities; stream with a DTO or native query, or batch by parent ids; consider a read model or materialised view; chunk and clear the persistence context.
- Trade-offs: freshness versus speed.

**S7. A fix with `default_batch_fetch_size=1000` made some queries slower.**
- Approach: very large IN lists produce poor plans; lower to 16 to 50 and measure; use targeted fetch plans for the hot paths.

## C. Code Puzzles

**Puzzle 1: count the queries**
```java
List<Order> orders = orderRepository.findAll();      // 100 orders, 10 distinct customers
for (Order o : orders) {
    o.getCustomer().getName();                         // @ManyToOne(fetch = LAZY)
    o.getItems().size();                               // @OneToMany, default LAZY
}
```
Answer: 1 + 10 + 100 = 111 queries. The customer proxies are initialised once per distinct customer because the persistence context caches entities by id, and the items collection is loaded once per order.

**Puzzle 2: batch size arithmetic**
With `@BatchSize(size = 50)` on `items` and 120 orders, how many queries to load all items after the first collection is touched?
Answer: About 3 for the items (120 / 50 rounded up), so about 4 in total including the order query. Hibernate may split the last batch differently depending on the batch style (verify).

**Puzzle 3: will this start?**
```java
@OneToMany(fetch = FetchType.EAGER) private List<Item> items;
@OneToMany(fetch = FetchType.EAGER) private List<Payment> payments;
```
Answer: Loading fails with `MultipleBagFetchException` because two bags are fetched eagerly together. Use `Set`, `@OrderColumn`, or LAZY with separate fetches.

**Puzzle 4: what is wrong?**
```java
@Query("select o from Order o join fetch o.items")
Page<Order> findAllWithItems(Pageable pageable);
```
Answer: Pagination over a collection fetch is applied in memory (warning HHH000104 in Hibernate 5), loading every order and item. Use ids-first then fetch, or batch fetching.

## D. Design Round Prompt

**Design the data access for an Orders list API: 20 million orders, page size 50, each row shows customer name, total and item count; p95 under 200 ms; also an order detail endpoint with items and payments.**

- **Requirements:** fast list and detail, correct pagination, safe under concurrency, no entity leakage.
- **Scale numbers:** 20M rows; list 500 requests per second peak; use `[my number]` for real figures. Index `(status, created_at desc, id)` style for the list filter and sort; index FK columns.
- **Components:** list endpoint using a DTO projection (with `count` of items via subquery or a stored `item_count` column), keyset pagination for deep pages; detail endpoint with a fetch join for items and a separate query for payments; global batch size 25 as a safety net; `open-in-view=false`.
- **Bottlenecks:** deep `OFFSET` pagination, count queries on large tables, hot customers; use keyset pagination and an approximate count if acceptable.
- **Failure handling:** statement-count tests, slow query alerts, maximum page size, pool metrics, circuit breaker for dependent calls.
- **Trade-offs:** denormalised `item_count` versus computing it; DTO duplication versus entity simplicity.

## E. Behavioural and Leadership Questions

1. **Tell me about a performance problem you diagnosed in the data layer.** Situation: [endpoint, symptom]. Action: [SQL log, statistics, trace] found [cause]. Result: [my number] fewer statements, p95 from [my number] to [my number] ms.
2. **A teammate wanted EAGER everywhere to stop exceptions.** Action: showed the statement count and data volume with a test, proposed DTOs and fetch plans. Result: [outcome].
3. **How did you introduce guardrails?** Action: ArchUnit rule, query-count test base class, PR checklist. Result: [my number] regressions caught in CI.
4. **A time you pushed back on a quick fix.** Situation: [pressure to add a cache]. Action: measured and fixed the root cause. Result: [outcome].
5. **Mentoring on JPA.** Action: pair session reading generated SQL. Result: [outcome].

## F. Debugging Tips

| Symptom | Check |
|---|---|
| Same SQL repeated with different ids | SQL log or p6spy; find the loop or serialiser that touches the association |
| High latency growing with page size | Statements per request; Hibernate statistics (`entityFetchCount`, `collectionFetchCount`) |
| Heap spike on a paged endpoint | Pagination warning (HHH000104 in Hibernate 5) in logs; check for collection fetch with `Pageable` |
| `LazyInitializationException` | Where the Session closes; return DTOs or fetch in the service |
| `MultipleBagFetchException` | Two `List` collections fetched together; switch to `Set` or separate queries |
| Slow IN or join queries after the fix | Execution plan (`EXPLAIN`); missing index on the foreign key column |
| Pool exhaustion | `hikaricp_connections_pending`; long transactions; OSIV on |

**Techniques:** enable `org.hibernate.SQL=DEBUG` in dev; use Hibernate Statistics in tests; use a datasource proxy for counting; compare APM traces before and after; check the database's top statements by call count; run `EXPLAIN` on the new query.

## G. Rapid-Fire Flash Cards

1. N+1 formula? 1 + N (times k associations).
2. Default fetch of `@ManyToOne`? EAGER.
3. Default fetch of `@OneToMany`? LAZY.
4. Does JPQL honour EAGER mapping as a join? No, it uses secondary selects.
5. Fix for a single aggregate? JOIN FETCH or entity graph.
6. Fix for paged lists with collections? Ids-then-entities or batch fetching.
7. Fix for read-only lists? DTO projection.
8. Global batch size property? `hibernate.default_batch_fetch_size`.
9. Batch queries for N parents? 1 + ceil(N / batch size).
10. Two List fetches in one query? `MultipleBagFetchException`.
11. Pagination plus collection fetch? Paged in memory.
12. OSIV property? `spring.jpa.open-in-view` (default true).
13. Annotation for fetch size? `@BatchSize`.
14. Annotation for subselect? `@Fetch(FetchMode.SUBSELECT)`.
15. How to count statements in a test? Hibernate Statistics `getPrepareStatementCount()` or a datasource proxy.
16. Which id strategy disables insert batching? `IDENTITY`.
17. Why return DTOs? No lazy loading surprises and no data leaks.
18. Lombok danger on entities? `toString`, `equals`, `hashCode` triggering loads.
19. Does `DISTINCT` matter in Hibernate 6 fetch joins? Roots are de-duplicated automatically.
20. First metric to watch in production? Statements per request and pool pending threads.

## H. Self-Test

1. An endpoint loads 200 orders and reads the customer name (50 distinct customers, LAZY) and the item count (LAZY collection) for each. How many queries run, and what is the cheapest fix for this list?
2. Why does `@ManyToOne` (default EAGER) still cause N+1 with a JPQL query?
3. What goes wrong with `select o from Order o join fetch o.items` and a `Pageable`?
4. Name three guardrails you would add so N+1 does not return.
5. Why can enabling `default_batch_fetch_size=1000` be a bad idea?

## I. One-Page Cheat Sheet

**30-second answer:** N+1 is 1 query for parents plus 1 per parent for associations. Fix by fetch plan per use case: DTO projection for lists, JOIN FETCH or entity graph for one aggregate, ids-then-entities or batch fetching for pagination. Keep associations LAZY, set `open-in-view=false`, return DTOs, assert statement counts in tests.

**Five keywords:** fetch plan, JOIN FETCH, EntityGraph, BatchSize, DTO projection.

**Three numbers:** 1 + N (or 1 + N x k); 1 + ceil(N / batch size); default `@ManyToOne` is EAGER.

**Three traps:**
1. `join fetch` with `Pageable` pages in memory.
2. EAGER does not prevent N+1 for queries.
3. Two `List` collections fetched together fail or multiply rows.

**Two follow-ups:**
- *How do you find N+1?* SQL logging and Hibernate Statistics in tests, APM repeated-SQL spans and top-SQL-by-calls in production.
- *How do you page with a collection?* Query ids with the page first, then load those entities with fetch joins, or use batch fetching.

### Self-Test Answers

1. 1 (orders) + 50 (customers, one per distinct customer thanks to the persistence context) + 200 (items per order) = 251 queries. Cheapest fix for a list: a DTO projection that joins the customer and uses a subquery or stored count for items (1 query); alternatively an entity graph for the customer plus batch fetching for the items.
2. JPQL runs exactly as written and ignores the static fetch plan, so Hibernate loads each EAGER `@ManyToOne` with a separate select per distinct associated entity. Make it LAZY and join fetch it where needed.
3. Collection joins multiply rows per parent, so Hibernate cannot apply SQL `LIMIT` correctly and pages in memory after loading everything (warning HHH000104 in Hibernate 5), risking OOM and slow responses. Use ids-then-entities or batch fetching.
4. Any three: all associations LAZY, `open-in-view=false`, DTO-only controllers enforced by ArchUnit, statement-count tests in CI, global `default_batch_fetch_size`, fail-fast pagination setting, PR checklist, dashboards for statements per request.
5. Very large IN lists can produce poor execution plans, hit database parameter limits and use lots of memory; a moderate size (about 16 to 50) is safer. Always measure.

---
