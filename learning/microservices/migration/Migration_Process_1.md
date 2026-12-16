## High-level migration process

In an interview, frame this as a **business and domain migration**, with Spring Boot as the implementation framework. A common approach is the **Strangler Fig pattern**: route requests through a façade, move one capability at a time, and keep the monolith running during the transition. [Microsoft’s architecture guidance](https://learn.microsoft.com/azure/architecture/patterns/strangler-fig) describes this gradual routing approach; AWS summarizes the stages as transform, coexist, and eliminate. [AWS Prescriptive Guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/modernization-decomposing-monoliths/strangler-fig.html)

1. **Set the goal.** Identify the reason for migrating: release bottlenecks, scaling needs, reliability, or clearer team ownership. Define how you’ll measure success.
2. **Map the monolith.** Trace business workflows, module dependencies, database tables, integrations, transactions, and operational requirements.
3. **Choose a service boundary.** Select a cohesive business capability with manageable dependencies. Domain boundaries and data ownership should guide the split.
4. **Define the contract.** Specify REST, gRPC, or event-based APIs; authentication, authorization, versioning, error handling, idempotency, and timeouts.
5. **Plan data ownership.** Decide how to migrate and validate the capability’s data. Include a transition plan for any shared database dependencies and cross-service consistency.
6. **Build the Spring Boot service.** Add externalized configuration, security, health checks, metrics, structured logs, tracing, and resilience controls.
7. **Route traffic gradually.** Use a gateway or façade so the monolith continues handling unmigrated functionality while selected requests go to the new service.
8. **Test behavior and failure paths.** Cover contract compatibility, integration, data consistency, performance, security, timeouts, retries, and rollback.
9. **Release and observe.** Use a canary or gradual rollout. Compare business results, error rates, latency, and resource saturation with the baseline.
10. **Retire the old implementation.** Once the new service is stable and callers no longer depend on the old path, remove the legacy code and repeat for the next capability.

**Senior-level point:** Make each service independently deployable and give it clear responsibility for its domain data. Plan carefully for data ownership and synchronization while the old and new systems coexist. [Microsoft’s migration guidance](https://learn.microsoft.com/en-us/azure/architecture/guide/technology-choices/microservices-assessment) highlights these as important decomposition concerns.

## Simple example: extract notifications

Suppose the monolith sends an email after an order is placed. You could:

1. Identify the order-created event and the current email behavior.
2. Define an event contract such as `OrderPlaced`.
3. Build a Spring Boot notification service that consumes the event and owns notification templates and delivery preferences.
4. Route a small portion of notification traffic to the new service while monitoring delivery success and latency.
5. Keep a rollback path to the monolith during rollout.
6. Remove the old email implementation after the new service is proven stable.

This is a useful first extraction when notification delivery has a clear boundary and can run independently of the order transaction.

## Interview-ready answer

> “I’d start by understanding the business goal and mapping the monolith’s workflows, dependencies, and data ownership. Then I’d choose a cohesive capability with a clear boundary and define its API or event contract. I’d build it as an independently deployable Spring Boot service, with its own operational configuration, health checks, security, metrics, and tracing. I’d use a Strangler Fig approach so the monolith and new service coexist while a façade routes traffic gradually. I’d validate data and behavior, release with a canary, and keep rollback available. Once the new service is stable and legacy dependencies are removed, I’d decommission that old functionality and move to the next capability.”

Here’s the Strangler Fig workflow using **order notifications** as the capability being migrated:

```mermaid
flowchart LR
    Client[Client / Monolith workflow] --> Facade[Gateway / routing facade]

    Facade --> Router{Route by capability}
    Router -->|Not migrated| Monolith[Monolith]
    Router -->|Notifications migrated| Service[Spring Boot Notification Service]

    Monolith --> LegacyDB[(Monolith database)]
    Service --> ServiceDB[(Notification data)]

    Service --> Monitor[Monitor errors, latency, delivery]
    Monitor --> Decision{Stable at current traffic?}

    Decision -->|No| Rollback[Route notifications back to monolith]
    Rollback --> Monolith

    Decision -->|Yes| Increase[Increase traffic to new service]
    Increase --> Facade

    Increase --> Complete{All notification traffic migrated?}
    Complete -->|No| Monitor
    Complete -->|Yes| Retire[Remove old notification code]
```

**How to read it:**

1. At first, the façade sends all requests to the monolith.
2. When the notification service is ready, the façade sends notification requests to it. Other functionality still goes to the monolith.
3. You monitor the new route and increase its traffic gradually. If problems appear, route notifications back to the monolith.
4. Once the new service handles all notification traffic reliably, remove the old notification code.

The key idea is that the monolith and service run side by side during migration, while the façade controls which one handles each capability.

```text
Client
  |
  v
Routing Facade
  |----------------------|
  v                      v
Monolith            Spring Boot Service
(other features)    (migrated feature)
                         |
                         v
                      Monitor
                         |
             Increase traffic gradually
                         |
             Roll back if problems occur
                         |
           When stable, remove old code
```

The facade sends **unmigrated features** to the monolith and the **migrated feature** to the Spring Boot service.

