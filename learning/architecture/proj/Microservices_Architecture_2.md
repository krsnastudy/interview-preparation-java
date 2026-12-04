Use this as a clear 2-minute interview explanation:

> Our application follows a layered, microservices-based architecture.
>
> The UI is built with **Ext JS**, which provides the browser-based screens, forms, grids, and dashboards. The frontend communicates with the backend through secure **REST APIs** over HTTPS.
>
> The backend is developed using **Spring Boot**. Each business capability is implemented as an independent microservice—for example, customer management, transaction processing, risk calculation, or reporting. This separation allows services to be developed, deployed, and scaled independently.
>
> Each microservice exposes REST endpoints through controller layers. The request then flows through the service layer, where business rules are implemented, and the repository/data-access layer, which interacts with **IBM DB2**. We use proper validation, exception handling, logging, security, and transaction management across the services.
>
> The services persist and retrieve application data from DB2. Where required, we use database transactions to ensure data consistency and handle failures safely.
>
> For deployment, each Spring Boot microservice is packaged as a **Docker image**. Docker gives us a consistent runtime environment from development through production.
>
> These images are deployed to the cloud using **Kubernetes**. Kubernetes manages container orchestration, including service discovery, load balancing, scaling, health checks, rolling deployments, and automatic restart of failed containers. This makes the platform more reliable and scalable.
>
> Overall, the architecture provides clear separation of concerns: Ext JS for presentation, Spring Boot microservices for business capabilities, DB2 for persistence, Docker for packaging, and Kubernetes for cloud deployment and operations.

A simple request flow to remember:

```text
Ext JS Frontend
       ↓ REST / HTTPS
Spring Boot API / Microservice
       ↓
Service Layer → Repository Layer
       ↓
DB2 Database

Each microservice → Docker Image → Kubernetes → Cloud
```

If they ask about your personal contribution, adapt this:

> I worked mainly on designing and developing Spring Boot REST APIs, implementing business logic and DB2 integration, handling exception management and logging, creating Docker images, and supporting deployment and troubleshooting in the Kubernetes environment.

Avoid claiming technologies you did not use. For example, mention API Gateway, Kafka, Redis, OAuth2/JWT, CI/CD, or cloud services only if you can explain your actual implementation and role.