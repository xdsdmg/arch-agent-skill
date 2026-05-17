# Non-Functional Requirements Checklist

Reference for Phase 6 of the arch-agent dialogue. Use this to systematically assess non-functional requirements.

---

## 1. Scalability

### Guiding Questions
- What is the expected user growth over 1 year? 3 years?
- What are the peak vs. average request rates?
- Which components are likely bottlenecks?
- Can individual components scale independently?

### Common Patterns
- **Horizontal scaling**: Add more instances behind a load balancer
- **Vertical scaling**: Increase resources of existing instances
- **Caching**: Application-level (Redis/Memcached), CDN for static assets
- **Database**: Read replicas, sharding, connection pooling
- **Async processing**: Message queues to buffer traffic spikes

---

## 2. Security

### Guiding Questions
- What authentication method is required (OAuth2, JWT, SSO, API keys)?
- What authorization model (RBAC, ABAC, ACL)?
- What data needs encryption (at rest, in transit)?
- Are there compliance requirements (GDPR, HIPAA, PCI-DSS, SOC2)?
- What is the threat model (public-facing vs. internal)?

### Common Patterns
- **Authentication**: OAuth2/OIDC with JWT tokens, session-based auth
- **Authorization**: Role-based access control (RBAC), attribute-based (ABAC)
- **Data encryption**: TLS for transit, AES-256 for rest, field-level encryption for PII
- **Network**: WAF, DDoS protection, VPC isolation, security groups
- **Secrets**: Vault, cloud KMS, environment-based secrets management

---

## 3. Observability

### Guiding Questions
- What logging framework and log level strategy?
- What key metrics need monitoring?
- Is distributed tracing needed (multiple services)?
- What alerts are critical vs. informational?
- What is the incident response process?

### Common Patterns
- **Logging**: Structured JSON logging, centralized log aggregation (ELK, Loki)
- **Metrics**: RED metrics (Rate, Errors, Duration), USE metrics (Utilization, Saturation, Errors)
- **Tracing**: OpenTelemetry for distributed tracing, correlation IDs
- **Alerting**: Severity-based (P1-P4), escalation policies, on-call rotation
- **Dashboards**: Grafana, CloudWatch dashboards for system health overview

---

## 4. Reliability

### Guiding Questions
- What is the target uptime (99.9%, 99.99%)?
- What is the acceptable Recovery Time Objective (RTO)?
- What is the acceptable Recovery Point Objective (RPO)?
- Which components are single points of failure?
- What is the disaster recovery strategy?

### Common Patterns
- **Redundancy**: Multi-AZ deployment, active-active or active-passive
- **Circuit breakers**: Prevent cascading failures across services
- **Graceful degradation**: Serve cached/stale data when dependencies fail
- **Health checks**: Liveness and readiness probes
- **Backup**: Automated backups, point-in-time recovery, cross-region replication
- **Chaos engineering**: Simulate failures to test resilience

---

## 5. Performance

### Guiding Questions
- What is the target response time for key operations?
- What is the expected throughput (requests/second)?
- Are there batch processing or real-time requirements?
- What is the acceptable latency percentiles (p50, p95, p99)?
- What are the resource budget constraints?

### Common Patterns
- **Caching**: Multi-level (browser, CDN, application, database)
- **Connection pooling**: Database and HTTP connection reuse
- **Pagination**: Avoid loading full datasets
- **Async I/O**: Non-blocking operations for high concurrency
- **CDN**: Static assets and cacheable API responses
- **Compression**: gzip/brotli for HTTP responses

---

## 6. Maintainability

### Guiding Questions
- What CI/CD pipeline is needed?
- What code quality standards (linting, formatting, type checking)?
- What testing strategy (unit, integration, e2e)?
- How will configuration be managed across environments?
- What documentation is required?

### Common Patterns
- **CI/CD**: Automated build, test, deploy pipeline (GitHub Actions, GitLab CI)
- **Testing**: Unit tests (>80% coverage), integration tests, contract tests
- **Configuration**: Environment variables, config files, feature flags
- **Documentation**: API docs (OpenAPI/Swagger), runbooks, ADRs
- **Code quality**: Linters, formatters, static analysis, PR reviews

---

## Prioritization Matrix

Not all NFR categories are equally important for every system. Use this guide to prioritize:

| System Type | Priority 1 (Must Have) | Priority 2 (Should Have) | Priority 3 (Nice to Have) |
|-------------|----------------------|--------------------------|--------------------------|
| Public-facing Web App | Security, Performance, Scalability | Observability, Reliability | Maintainability |
| Internal Tool | Maintainability, Reliability | Security, Observability | Scalability, Performance |
| Data Pipeline | Reliability, Observability | Performance, Maintainability | Security, Scalability |
| Mobile Backend | Performance, Scalability, Security | Reliability, Observability | Maintainability |
| Microservices Platform | Observability, Reliability, Security | Scalability, Maintainability | Performance |
| IoT System | Reliability, Scalability, Security | Observability, Performance | Maintainability |
