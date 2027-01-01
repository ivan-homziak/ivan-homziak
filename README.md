# Ivan Homziak

**Senior Backend Engineer (Java, Spring Boot) moving into AI Platform Engineering.**

I have 9+ years of experience building Java and Spring Boot services for banking, data transfer between data centers, industrial telemetry, e-commerce and video streaming. I now bring the same production habits to AI infrastructure: LLM gateways, repository-aware coding agents, MCP integrations, spec-driven development and local inference.

Warsaw, Poland · [LinkedIn](https://www.linkedin.com/in/ihomziak)

## AI platform and agent tooling

- **[local-ai-engineering-platform](https://github.com/ivan-homziak/local-ai-engineering-platform)**: idempotent macOS installer that connects IntelliJ IDEA and DevoxxGenie Agent Mode to local Ollama models and a Graphify knowledge graph served over MCP. *Bash, Ollama, MCP*
- **[copilot-spec-kit-graphify](https://github.com/ivan-homziak/copilot-spec-kit-graphify)**: stack-neutral bootstrap for spec-driven development in an existing repository. It layers Copilot prompts, Jira Markdown stories and Graphify on top of a pinned GitHub Spec Kit release, and previews every change before writing. *Python*
- **[TraceSage](https://github.com/ivan-homziak/TraceSage)**: Spring Boot starter that captures, redacts and fingerprints application errors, plus a central service that groups them into incidents and analyzes them with Spring AI. *Java 21, Spring Boot 3, Spring AI*
- **[ollama-voice-agent-prototype](https://github.com/ivan-homziak/ollama-voice-agent-prototype)**: fully local voice assistant prototype: browser microphone, faster-whisper speech-to-text, Ollama, Piper text-to-speech. No cloud APIs. *Python, Docker Compose*
- **[llm-gateway](https://github.com/ivan-homziak/llm-gateway)**: FastAPI gateway in front of LLM providers, starting with OpenAI: router, service and provider layers, typed Pydantic contracts, configurable timeouts and retries. Early stage. *Python, FastAPI*

## Backend and distributed systems

- **[saga-spring-boot-app](https://github.com/ivan-homziak/saga-spring-boot-app)**: orchestration-based saga for an order flow, with compensating transactions, idempotent consumers and Kafka publishing synchronized with JPA transactions. *Spring Boot, Kafka, JPA*
- **[event-driven-microservices-with-apache-kafka](https://github.com/ivan-homziak/event-driven-microservices-with-apache-kafka)**: reliable event processing across microservices: idempotent consumers, Kafka transactions, and retries with dead-letter topics. *Spring Boot 3, Kafka*
- **[spring-security-resource-server](https://github.com/ivan-homziak/spring-security-resource-server)**: OAuth2 resource server with a strict JWT claims contract, roles and privileges resolved from Oracle, and support for personal and service accounts. *Spring Boot 3, Spring Security, Oracle, Flyway*
- **[security-microservice-example](https://github.com/ivan-homziak/security-microservice-example)**: stateless JWT authentication with role-based and fine-grained permissions, plus written walkthroughs of how Spring Security works. *Java 21, Spring Security 6, MySQL, Flyway*
- **[banking-app-portfolio-project](https://github.com/ivan-homziak/banking-app-portfolio-project)**: banking microservices system: user (JWT, OAuth2, 2FA), account and transaction (Kafka, Redis) services behind a config server, API gateway and service discovery. *Java 17, Spring Boot 3, Spring Cloud, MySQL, Docker Compose*

## How I work

- **Design for failure.** Idempotency, retries, consistency boundaries and dead-letter handling go into the first design.
- **Security as system design.** Explicit JWT contracts, role and privilege models, secure defaults.
- **Observable by default.** Metrics, logs, traces and alerts in place before an incident; root-cause analysis after one.

## Stack

- **Backend:** Java 21, Spring Boot, Spring Security, Spring Cloud Gateway, WebFlux, Hibernate/JPA, Python, FastAPI
- **AI and LLM:** Spring AI, OpenAI API, Model Context Protocol (MCP), Ollama, LLM gateways, GitHub Copilot, Claude Code
- **Messaging and data:** Apache Kafka, PostgreSQL, MySQL, Oracle, MongoDB, Redis, Flyway
- **Cloud and delivery:** Azure, AWS, GCP, Kubernetes, Helm, Docker, Terraform, GitHub Actions, Jenkins
- **Observability:** OpenTelemetry, Prometheus, Grafana, Loki, Tempo, ELK
- **Testing:** JUnit 5, Mockito, Testcontainers, pytest

## Education

- MSc in Computer Science (in progress), Woolf. Specialization: Engineering of Autonomous AI Systems
- MSc in Computer Science, Software Engineering, National Aerospace University "Kharkiv Aviation Institute", 2024

## Contact

[LinkedIn](https://www.linkedin.com/in/ihomziak). Open to conversations about backend architecture, distributed systems, security and production AI platforms.
