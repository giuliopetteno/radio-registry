# Medical Devices Management System (Radio Registry)

Java backend microservice for managing medical imaging devices (CT scanners, X-ray systems, MRI, etc.) within healthcare organizations.

The system allows healthcare providers to register and manage medical devices, associate them with organizations, and organize them within specific departments.

It integrates with **Apache Kafka** to publish domain events for every relevant change, which are consumed by the [`radio-analytics`](https://github.com/giuliopetteno/radio-analytics) microservice to build and maintain a dedicated analytics read-model.

Application traces, metrics, and logs are exported via **OpenTelemetry** (OTLP) for consumption by the observability stack deployed in [`radio-infra`](https://github.com/giuliopetteno/radio-infra).

> **🚧 Work in Progress**
>
> This project is currently under active development and serves as a demonstration of modern Java backend development practices.
> New features, improvements, and additional integrations will be added over time.

## Live Demo

API Documentation (Swagger UI) is available at:
[`radio-registry.giuliopetteno.dev`](https://giuliopetteno.s.gy/radio-registry) *(short link for click tracking)*

> **Note:** Most endpoints require authentication and role-based authorization (**Operator, Technician, Admin**).
> 
> See the `/auth` endpoints in Swagger UI to register or log in. `/auth/login` returns a short-lived access token and a longer-lived refresh token. 
> 
> Use the `/auth/refresh` endpoint to obtain a new access token once it expires, and `/auth/logout` to revoke the refresh token.
> 
> New accounts register with **Operator** access by default, allowing read-only exploration of devices, device types, organizations, and departments.
> 
> **Technician** and **Admin** roles (full CRUD, user/role management, application health/info/metrics endpoints for operational monitoring) are assigned via a dedicated Admin-only endpoint and are not available for public self-registration.

## Features

- Medical devices lifecycle management across organizations and departments, with validated status transitions and relational data persistence
- RESTful APIs with layered architecture
- DTO validation and exception handling
- Optimistic and pessimistic concurrency control on mutable entities
- Authentication and role-based authorization (Operator, Technician, Admin)
- Event-driven architecture with reliable event publishing
- Full audit trail of entity changes, including automatic versioning history
- Containerization
- Automated CI/CD pipeline
- Cloud deployment
- Full telemetry emission, designed for consumption by an external observability stack
- API documentation

## Architecture

```mermaid
flowchart LR
  Client([Client])

  subgraph registry["radio-registry"]
    Security["Spring Security · JWT"]
    Actuator[Spring Boot Actuator]
    API[REST Controllers]
    Service[Service Layer]

    subgraph tx["Transaction"]
      JPA["Hibernate / JPA"]
      Outbox[Outbox Event]
    end

    subgraph auditing["Auditing"]
      Envers[Hibernate Envers]
      Auditable["@Auditable · AOP"]
    end

    Publisher["Kafka Publisher<br/>(scheduler)"]
  end

  DB[(PostgreSQL)]
  Kafka[Apache Kafka]
  Alloy[Alloy]

  Client --> Security
  Security --> API
  API --> Service
  Security --> Actuator

  Publisher -. failure · dead letter .-> DB
  Publisher -- reads --> DB
  Publisher --> Kafka

  Outbox --> DB

  Service --> JPA
  Service --> Outbox
  Service -.-> Auditable
  JPA -.-> Envers
  JPA --> DB

  auditing -.-> DB

  registry -. OTLP .-> Alloy

  style registry fill:#fff,stroke:#d0d7de
  style tx fill:#fff,stroke:#d0d7de
  style auditing fill:#fff,stroke:#d0d7de

  classDef app fill:#f6f8fa,stroke:#d0d7de,color:#24292f
  classDef persistence fill:#336791,stroke:#336791,color:#fff
  classDef event fill:#79c0ff,stroke:#79c0ff,color:#0d1117
  classDef grafana fill:#f9a825,stroke:#f9a825,color:#0d1117
  classDef publisher fill:#6ec77a,stroke:#6ec77a,color:#0d1117

  class Security,Actuator,API,Service,JPA,Outbox,Publisher,Auditable,Envers,Client app
  class DB persistence
  class Kafka event
  class Publisher publisher
  class Alloy grafana
```

## Technology Stack

- Java 26
- Spring Boot 4
- Spring Security with JWT (refresh token rotation with reuse detection and cascading revocation for session security)
- Hibernate / JPA with lazy association fetching, batch fetching, and specific response DTOs to address the N+1 query problem and unnecessary entity graph loading
- PostgreSQL
- Apache Kafka with Outbox Pattern for event-driven communication, with retry, failure classification, and dead-letter handling
- Audit logging via custom AOP aspects (action-level) and Hibernate Envers (entity-level versioning)
- Environment-based configuration for default and production profiles
- Spring Boot Actuator for health, info and metrics endpoints, enabling production monitoring
- Test suite: 
  - Unit tests (JUnit 5 and Mockito)
  - Slice tests (@WebMvcTest and @DataJpaTest)
  - Integration tests (@SpringBootTest and Testcontainers)
- Containerization with Docker and Docker Compose
- Automated CI/CD with GitHub Actions
- Amazon Web Services (AWS) deployment:
  - EC2 (Docker Compose orchestration, IAM-only access via SSM)
  - ECR for container image registry
  - RDS (PostgreSQL, private subnet, EC2-scoped security group, SSM tunnel for local dev)
  - GitHub Actions → OIDC → ECR → SSM Run Command deploy
  - Secrets management via AWS Systems Manager Parameter Store
- OpenTelemetry (OTLP) integration for distributed tracing, metrics, and structured logging
- Gradle build system with Kotlin DSL
- Swagger / OpenAPI for interactive API documentation and endpoint testing
- Lombok for boilerplate code reduction
