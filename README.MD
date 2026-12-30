# Distributed Chat Application

> **Status:** Early-stage Java microservices prototype. Service discovery and an entry-service scaffold are implemented; messaging and authentication are planned.

An exploration of how independent services can register with a discovery server and locate one another without hard-coding service addresses.

## Architecture

```mermaid
flowchart LR
    Entry[API gateway scaffold :8000] -->|Registers with / fetches registry| Eureka[Netflix Eureka :8761]
    Eureka -. future service registration .- Chat[Planned chat service]
    Eureka -. future service registration .- Auth[Planned authentication service]
```

| Module | Purpose |
| --- | --- |
| [`discovery-server`](discovery-server) | Eureka server and registry on port 8761 |
| [`api-gateway`](api-gateway) | Spring Boot web application on port 8000, configured as a Eureka client; routing is not implemented |

**Stack:** Java 21 · Spring Boot 3.4.5 · Spring Cloud 2024.0.1 · Netflix Eureka · Maven

## Run locally

Prerequisites: Java 21 and an internet connection for the Maven wrapper's dependency downloads.

In separate terminals from the repository root:

```bash
cd discovery-server
./mvnw spring-boot:run
```

```bash
cd api-gateway
./mvnw spring-boot:run
```

Visit the [Eureka dashboard](http://localhost:8761) to inspect registered instances. The entry service is configured at `http://localhost:8000`.

## Test

Each module has its own Maven wrapper and Spring context test:

```bash
(cd discovery-server && ./mvnw test)
(cd api-gateway && ./mvnw test)
```

These tests are starter context tests, not end-to-end messaging tests. This documentation was checked against the source and configuration, not a running deployment.

## Roadmap

- [x] Configure discovery server and Eureka client
- [ ] Implement gateway routing and authentication
- [ ] Add chat and user services
- [ ] Add message persistence, real-time delivery and integration tests
- [ ] Define encryption, notification and deployment requirements

The goal is to evolve this scaffold into a distributed chat system incrementally, validating each service boundary before adding complexity.
