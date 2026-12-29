# Transactional Outbox Pattern

The **Transactional Outbox** pattern reliably publishes an event when a microservice changes data in its database.

It solves the **dual-write problem**: a service needs to update its database and publish a message, but those are two separate systems. If one succeeds and the other fails, they get out of sync. [Transactional Outbox pattern](https://microservices.io/patterns/data/transactional-outbox.html)

## The problem it solves

Imagine an Order Service that creates an order and tells an Inventory Service about it.

```text
Order Service
  1. Save order in database
  2. Publish OrderCreated to broker
```

There are two failure windows:

| Failure | Result |
|---|---|
| Database commit succeeds, broker publish fails | Order exists, but Inventory never hears about it. |
| Broker publish succeeds, database commit fails | Inventory hears about an order that doesn’t exist. |

Trying to publish directly inside a database transaction doesn’t make the broker and database one atomic transaction unless you use distributed transaction coordination, which brings its own complexity.

## How the outbox pattern works

The service writes the business change and an event record to an **outbox table in the same database transaction**:

```text
One database transaction:
  - Insert order
  - Insert OrderCreated event into outbox
  - Commit
```

A separate **relay** reads committed outbox events and publishes them to the message broker.

```text
Client
  |
  v
Order Service
  |
  | One database transaction
  +------> orders table
  +------> outbox table
               |
               v
        Relay / CDC connector
               |
               v
         Message broker
               |
               v
       Inventory Service
```

Because the order and outbox event use the same local transaction, either **both commit or neither commits**. The relay can publish the event later, even if the broker was temporarily unavailable when the order request was handled. [Debezium Outbox Event Router](https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html)

## Simple Spring/JPA example

Assume `OrderRepository` and `OutboxRepository` use the **same database and transaction manager**.

```java
@Service
public class OrderService {

    private final OrderRepository orderRepository;
    private final OutboxRepository outboxRepository;
    private final ObjectMapper objectMapper;

    public OrderService(
            OrderRepository orderRepository,
            OutboxRepository outboxRepository,
            ObjectMapper objectMapper) {
        this.orderRepository = orderRepository;
        this.outboxRepository = outboxRepository;
        this.objectMapper = objectMapper;
    }

    @Transactional
    public Order createOrder(CreateOrderRequest request) {
        // Save the business change inside the database transaction.
        Order order = orderRepository.save(
                new Order(request.customerId(), request.productId()));

        try {
            // Create a stable event ID so consumers can detect duplicate delivery.
            String eventId = UUID.randomUUID().toString();

            // Serialize the event while still in the transaction.
            String payload = objectMapper.writeValueAsString(
                    new OrderCreated(eventId, order.getId(), order.getCustomerId()));

            // Persist the event in the same database transaction as the order.
            outboxRepository.save(
                    OutboxEvent.pending(
                            eventId,
                            "Order",
                            order.getId().toString(),
                            "OrderCreated",
                            payload));

            return order;
        } catch (JsonProcessingException exception) {
            // Throwing rolls back both the order insert and the outbox insert.
            throw new IllegalStateException("Could not create order event", exception);
        }
    }
}
```

The service method **does not publish to the broker**. Its job is to save the order and outbox record atomically. If creating the outbox event fails, the transaction rolls back the order too.

A typical outbox table has fields like:

| Field | Purpose |
|---|---|
| `event_id` | Stable unique ID for deduplication |
| `aggregate_type` | For example, `Order` |
| `aggregate_id` | ID of the order or other domain entity |
| `event_type` | For example, `OrderCreated` |
| `payload` | Event data |
| `created_at` | Event creation time |
| `published_at` or `status` | Relay progress tracking |

## How the relay publishes events

There are two common approaches:

### 1. Polling publisher

A background worker queries unpublished outbox rows, publishes each to the broker, then marks it published.

```text
Find pending event -> publish -> mark as sent
```

This is straightforward, but the worker needs careful handling for concurrent instances, retries, and table cleanup.

### 2. Change Data Capture (CDC)

A CDC tool such as Debezium reads committed database changes from the database transaction log and routes outbox rows to broker topics. This avoids repeatedly polling the table, but adds connector and CDC operational requirements. Debezium’s Outbox Event Router can route outbox records based on their event metadata. [Debezium documentation](https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html)

## Important: duplicates are possible

Suppose the relay publishes an event successfully, then crashes before recording that it was sent. After restart, it may publish the same event again.

So the outbox pattern provides **reliable publication**, but does **not by itself guarantee exactly-once delivery**. Consumers should be idempotent.

A common consumer approach is to store processed event IDs:

```text
Consumer transaction:
  1. Insert event_id into processed_events table
  2. Apply the business change
  3. Commit
  4. Acknowledge the broker message
```

Give `processed_events.event_id` a unique constraint. If the same event is delivered again, the consumer detects the existing ID and avoids applying the business effect twice. The deduplication record and business change should themselves commit together. [AWS guidance on outbox and duplicate messages](https://docs.aws.amazon.com/pdfs/prescriptive-guidance/latest/cloud-design-patterns/cloud-design-patterns.pdf#page=98)

## Ordering considerations

If order matters for events about the same entity, such as `OrderCreated` followed by `OrderCancelled`:

- Include an aggregate ID and, if needed, an aggregate version or sequence number.
- Use the aggregate ID as the broker message key so related events route consistently where the broker supports keyed partitions.
- Ensure relay workers and consumers don’t process events for the same aggregate out of order.

A timestamp alone may not provide reliable ordering in concurrent systems.

## Advantages and trade-offs

**Advantages**

- Prevents a database update from committing without a corresponding event record.
- Avoids requiring the service to coordinate a database transaction with a broker transaction.
- Allows asynchronous retries when the broker is unavailable.

**Trade-offs**

- Adds an outbox table and a relay/CDC component.
- Requires duplicate-safe consumers.
- Requires monitoring for publish lag, stuck events, relay failures, and outbox growth.
- Requires cleanup or archival of published rows.

## When to use it

Use it when a service must **save a database change and reliably notify another service** through a broker—for example, publishing `OrderCreated` after an order is persisted.

It’s usually unnecessary when no external event needs to be published, or when the operation is entirely local to one database transaction.

## Interview answer

> “The Transactional Outbox pattern solves the dual-write problem. The service saves its business change and an event record to an outbox table in the same local database transaction. A separate polling worker or CDC tool publishes committed events to the broker. This prevents the database and event record from diverging, but duplicate publication is still possible, so consumers need idempotency, usually based on a stable event ID.”

---
