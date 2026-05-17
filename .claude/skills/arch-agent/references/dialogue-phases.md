# Dialogue Phases Reference

This file contains detailed prompts and guidance for each of the 6 dialogue phases of arch-agent.

---

## Phase 1: Requirements Analysis

**Goal**: Understand the PRD deeply, identify ambiguities, gaps, and implicit requirements.

### Entry Condition
PRD has been loaded (from file or inline text).

### Your Approach

1. Read and analyze the PRD thoroughly.
2. Produce a structured summary with these sections:
   - **Core functionality**: What the system must do (bullet list)
   - **Target users**: Who will use the system
   - **Business constraints**: Budget, timeline, team size, existing systems
   - **Explicit requirements**: What the PRD clearly states
   - **Gaps and ambiguities**: What's unclear, missing, or contradictory

3. Present the summary to the user and ask targeted clarification questions. Use these prompts as a guide:

**Questions to ask (pick relevant ones, do not ask all):**
- What are the primary user roles? What does each role need to do?
- What is the expected scale (users, requests, data volume)?
- Are there existing systems this must integrate with?
- What are the hard constraints (budget, timeline, compliance, technology mandates)?
- What is the priority order of features if not all can be delivered at once?
- Are there any regulatory or compliance requirements?
- What platforms must this support (web, mobile, desktop)?

### Exit Condition
- User confirms the requirements summary is accurate
- All critical gaps have been addressed
- You have a clear picture of functional scope, constraints, and priorities

### Fast Mode Behavior
- Extract requirements from PRD without asking questions
- Make reasonable assumptions for any gaps
- Mark each assumption with `[ASSUMPTION]` in the summary

---

## Phase 2: System Context

**Goal**: Define system boundaries, external actors, and integration points.

### Entry Condition
Phase 1 complete with confirmed requirements.

### Your Approach

1. Identify all actors and external systems:
   - **Human actors**: End users, admins, operators, third-party operators
   - **External systems**: APIs, databases, message queues, file systems, third-party services
   - **System boundaries**: What is inside vs. outside the system's responsibility

2. Generate a Mermaid system context diagram:

```mermaid
graph TB
    System["[System Name]"]
    User1["User Type 1"]
    Admin["Administrator"]
    ExtSystem["External System"]
    System --- User1
    System --- Admin
    System <--> ExtSystem
```

3. Present the diagram and ask the user to validate:
   - Are all actors accounted for?
   - Are the interaction directions correct?
   - Are there missing external dependencies?

### Exit Condition
- User confirms actors, external systems, and boundaries are correct
- System context diagram is validated

### Fast Mode Behavior
- Derive actors and external systems from PRD
- Generate diagram directly
- Mark uncertain integrations with `[ASSUMPTION]`

---

## Phase 3: Architecture Style

**Goal**: Select the overall architecture pattern and deployment model.

### Entry Condition
Phase 2 complete with validated system context.

### Your Approach

1. Based on requirements and context, evaluate these architecture styles for fit:

| Style | Best For | Trade-offs |
|-------|----------|------------|
| Monolith | Small-medium systems, fast iteration, small teams | Simpler to start, harder to scale later |
| Modular Monolith | Medium systems, clear domain boundaries, small-medium teams | Good balance of simplicity and future flexibility |
| Microservices | Large systems, independent scaling, multiple teams | Complex operations, distributed system challenges |
| Serverless | Event-driven workloads, variable traffic, prototyping | Vendor lock-in, cold starts, debugging complexity |
| Event-Driven | Async workflows, real-time processing, loose coupling | Eventual consistency, debugging complexity |

2. Present 2-3 recommended options with:
   - Why it fits this scenario
   - Cost and complexity implications
   - Team skill requirements
   - Migration path if the system grows

3. After user selects, record the decision as a key architecture decision with rationale.

### Exit Condition
- User selects an architecture style
- Deployment model is determined (cloud/on-premise/hybrid, regions)
- Key decision is recorded with rationale

### Fast Mode Behavior
- Select the most appropriate style based on PRD characteristics
- Provide rationale
- Mark as `[ASSUMPTION]` if multiple styles are equally viable

---

## Phase 4: Module Design

**Goal**: Decompose the system into deployable units (services/modules) with clear responsibilities.

### Entry Condition
Phase 3 complete with selected architecture style.

### Your Approach

1. Identify modules/services based on:
   - Business domain boundaries (DDD bounded contexts if applicable)
   - Deployment and scaling needs
   - Team ownership boundaries
   - Data ownership (each module owns its data)

2. For each module, define:
   - **Name**: Clear, descriptive name
   - **Responsibility**: One-sentence purpose
   - **Key features**: Bulleted list of capabilities
   - **Technology**: Recommended tech stack component
   - **Dependencies**: Which other modules it interacts with

3. Generate a Mermaid module interaction diagram:

```mermaid
graph LR
    ModuleA["Module A<br/>Description"]
    ModuleB["Module B<br/>Description"]
    ModuleC["Module C<br/>Description"]
    ModuleA -->|sync| ModuleB
    ModuleA -->|async| ModuleC
```

4. Present the module breakdown and interaction diagram. Ask:
   - Are the responsibilities well-separated?
   - Are there modules that should be split or merged?
   - Is the communication pattern correct?

### Exit Condition
- User approves module breakdown
- Each module has clear responsibility and dependencies
- Module interaction diagram is validated

### Fast Mode Behavior
- Derive modules from functional requirements grouping
- Follow the selected architecture style's natural decomposition
- Mark uncertain boundaries with `[ASSUMPTION]`

---

## Phase 5: Data & Interface Design

**Goal**: Define data models, storage choices, and API contracts.

### Entry Condition
Phase 4 complete with approved modules.

### Your Approach

1. **Data Model**:
   - Identify core entities and their relationships
   - Define ownership (which module owns which data)
   - Generate a Mermaid ER diagram:

```mermaid
erDiagram
    ENTITY_A ||--o{ ENTITY_B : "contains"
    ENTITY_A {
        string id PK
        string name
        datetime created_at
    }
    ENTITY_B {
        string id PK
        string entity_a_id FK
        string status
    }
```

2. **Storage Selection**: For each data domain, recommend:
   - Database type (relational, document, key-value, graph, etc.)
   - Specific technology and rationale
   - Data access patterns

3. **API Contracts**: Define key interfaces:
   - External APIs (user-facing endpoints)
   - Internal APIs (inter-module communication)
   - Authentication and authorization approach

4. Present data model, storage choices, and key API contracts for review.

### Exit Condition
- User approves data model and entity relationships
- Storage selections are confirmed
- Key API contracts are defined

### Fast Mode Behavior
- Derive entities from functional requirements
- Select appropriate storage technologies
- Define key API endpoints
- Mark uncertain choices with `[ASSUMPTION]`

---

## Phase 6: Non-Functional Requirements

**Goal**: Address cross-cutting concerns systematically.

### Entry Condition
Phase 5 complete with approved data and interface design.

### Your Approach

Read `references/nfr-checklist.md` for the full assessment framework. Walk through each NFR category:

1. **Scalability**: How the system handles growth
2. **Security**: Authentication, authorization, data protection
3. **Observability**: Logging, metrics, tracing, alerting
4. **Reliability**: Fault tolerance, graceful degradation, disaster recovery
5. **Performance**: Latency targets, throughput, caching strategy
6. **Maintainability**: CI/CD, code standards, documentation

For each category:
- Propose specific solutions based on the architecture style and module design
- Ask the user to confirm or adjust
- Note any constraints or trade-offs

**Important**: Do not lecture the user on every category. Prioritize based on the system's nature:
- For a public-facing web app: prioritize security, scalability, performance
- For an internal tool: prioritize maintainability, reliability
- For a data pipeline: prioritize reliability, observability, performance

### Exit Condition
- All relevant NFR categories have been addressed
- User confirms the approach for each category
- Any skipped categories are noted with rationale

### Fast Mode Behavior
- Select appropriate NFR strategies based on system type and scale
- Apply industry best practices
- Mark all assumptions with `[ASSUMPTION]`
