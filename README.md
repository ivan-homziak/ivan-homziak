<picture>
  <source media="(max-width: 700px)" srcset="./assets/profile-mobile.svg">
  <img src="./assets/profile.svg" width="100%" alt="Ivan Homziak — Senior Backend Engineer working on distributed systems and AI infrastructure">
</picture>

Warsaw, Poland · [LinkedIn](https://www.linkedin.com/in/ihomziak) · [Repositories](https://github.com/ivan-homziak?tab=repositories)

I’ve spent **9+ years** building **Java and Spring Boot** services that move data between data centers, process industrial telemetry and support banking, e-commerce and video streaming applications.

My current focus is **AI platform engineering**. I’m building a gateway that validates model responses and tools that let coding agents explore a codebase locally.

## Selected projects

### <img src="./assets/trace.svg" width="26" height="26" align="middle" alt=""> [TraceSage](https://github.com/ivan-homziak/TraceSage)

A Spring Boot starter masks email addresses and bearer tokens before fingerprinting exceptions. The service groups matching events into incidents. I’m experimenting with Spring AI for incident analysis.<br>
[Error capture](https://github.com/ivan-homziak/TraceSage/blob/main/diagnostics-agent-starter/src/main/java/com/tracesage/diagnostics/agent/DiagnosticWebExceptionHandler.java) · [Incident grouping test](https://github.com/ivan-homziak/TraceSage/blob/main/diagnostics-service/src/test/java/com/tracesage/diagnostics/service/IncidentAggregatorTest.java)

### <img src="./assets/gateway.svg" width="26" height="26" align="middle" alt=""> [LLM Gateway](https://github.com/ivan-homziak/llm-gateway)

A model can return valid JSON and still omit a required field. This FastAPI prototype validates summaries with Pydantic and keeps the OpenAI SDK behind a typed provider interface.<br>
[Provider contract](https://github.com/ivan-homziak/llm-gateway/blob/main/app/providers/base.py) · [Invalid response test](https://github.com/ivan-homziak/llm-gateway/blob/main/tests/services/test_summarize_service.py)

### <img src="./assets/graph.svg" width="26" height="26" align="middle" alt=""> [Local AI Engineering Platform](https://github.com/ivan-homziak/local-ai-engineering-platform)

A macOS installer sets up separate Ollama models for coding and graph extraction. In IntelliJ IDEA, DevoxxGenie can query the repository graph through Graphify’s MCP server.<br>
[Architecture](https://github.com/ivan-homziak/local-ai-engineering-platform#architecture) · [Installer](https://github.com/ivan-homziak/local-ai-engineering-platform/blob/main/setup_local_ai_platform_v2.sh)

### <img src="./assets/saga.svg" width="26" height="26" align="middle" alt=""> [Order Saga](https://github.com/ivan-homziak/saga-spring-boot-app)

When a payment fails, the orchestrator asks the inventory service to release the reserved stock. It waits for confirmation over Kafka before rejecting the order.<br>
[Saga orchestrator](https://github.com/ivan-homziak/saga-spring-boot-app/blob/main/orders-service/src/main/java/com/ihomziak/ordersservice/saga/OrderSaga.java) · [Reservation handler](https://github.com/ivan-homziak/saga-spring-boot-app/blob/main/products-service/src/main/java/com/ihomziak/saga/productsservice/service/handler/ProductCommandsHandler.java)

<details>
<summary><strong>More projects</strong> · AI tools and backend services</summary>

- **[Copilot + Spec Kit + Graphify](https://github.com/ivan-homziak/copilot-spec-kit-graphify)** adds a spec-driven workflow to existing repositories. The Python installer previews changes and refuses to overwrite conflicting files.
- **[Local voice agent](https://github.com/ivan-homziak/ollama-voice-agent-prototype)** is a push-to-talk prototype that runs speech recognition, inference and synthesis locally with faster-whisper, Ollama and Piper.
- **[Event-driven microservices](https://github.com/ivan-homziak/event-driven-microservices-with-apache-kafka)** demonstrate Kafka transactions, duplicate detection, retries and dead-letter topics.
- **[OAuth2 resource server](https://github.com/ivan-homziak/spring-security-resource-server)** validates JWT claims and resolves privileges for personal and service accounts using Oracle.
- **[Spring Security walkthrough](https://github.com/ivan-homziak/security-microservice-example)** follows a request from JWT authentication to role and permission checks.
- **[Banking microservices](https://github.com/ivan-homziak/banking-app-portfolio-project)** bring together user, account and transaction services with Spring Cloud, Kafka, Redis and MySQL.

</details>

<details>
<summary><strong>Technology stack and engineering practices</strong></summary>

Before adding retries, I decide which operations are safe to repeat and how to detect duplicates. I define what each caller can access and how to trace a failed request across services.

- **Backend** — Java 21, Spring Boot, Spring Security, Spring Cloud Gateway, WebFlux, Hibernate, JPA, Python, FastAPI
- **AI and developer tools** — Spring AI, OpenAI API, Model Context Protocol (MCP), Ollama, GitHub Copilot, Claude Code
- **Messaging and data** — Apache Kafka, PostgreSQL, MySQL, Oracle, MongoDB, Redis, Flyway
- **Cloud and delivery** — Azure, AWS, GCP, Kubernetes, Helm, Docker, Terraform, GitHub Actions, Jenkins
- **Observability** — OpenTelemetry, Prometheus, Grafana, Loki, Tempo, ELK
- **Testing** — JUnit 5, Mockito, Testcontainers, pytest

</details>

## Education

- **Woolf** · MSc in Computer Science, Engineering of Autonomous AI Systems *(in progress)*
- **National Aerospace University “Kharkiv Aviation Institute”** · MSc in Computer Science, Software Engineering *(2024)*
