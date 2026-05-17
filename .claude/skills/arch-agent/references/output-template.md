# Output Template Reference

This file defines the structure of the final architecture design document. The template is provided in both Chinese and English. Select the version matching the user's language.

---

## Chinese Template (中文模板)

```markdown
# {系统名称} 架构设计文档

**版本:** 1.0
**日期:** {YYYY-MM-DD}
**状态:** Draft
**PRD 参考:** {PRD 来源}

---

## 目录

1. 概述
2. 需求总结
3. 架构概览
4. 系统模块设计
5. 数据设计
6. 接口设计
7. 非功能性设计
8. 技术栈
9. 部署方案
10. 风险与待决事项

---

## 1. 概述

### 1.1 项目背景
{2-3 句话描述项目背景和业务动机}

### 1.2 核心目标
- {目标 1}
- {目标 2}
- {目标 3}

### 1.3 关键约束
| 约束类型 | 描述 |
|---------|------|
| {类型} | {描述} |

---

## 2. 需求总结

### 2.1 功能性需求
| 编号 | 需求 | 优先级 | 说明 |
|------|------|--------|------|
| FR-001 | {需求名称} | {P0/P1/P2} | {简要说明} |

### 2.2 非功能性需求
| 编号 | 需求 | 目标值 |
|------|------|--------|
| NFR-001 | {需求名称} | {量化目标} |

### 2.3 假设与依赖
- {假设 1}
- {依赖 1}

---

## 3. 架构概览

### 3.1 架构风格与理由
**选型:** {架构风格名称，如：模块化单体 / 微服务 / Serverless}

**理由:**
{为什么选择这种架构风格，2-3 句话}

### 3.2 架构图

```mermaid
graph TB
    subgraph "{系统名称}"
        {模块/服务节点}
    end
    {外部依赖节点}
    {连接关系}
```

### 3.3 关键架构决策
| 决策编号 | 决策 | 选项 | 选定方案 | 理由 |
|---------|------|------|---------|------|
| AD-001 | {决策描述} | {备选项} | {选定} | {理由} |

---

## 4. 系统模块设计

### 4.1 模块划分

#### {模块 A 名称}
- **职责:** {一句话描述}
- **关键技术:** {技术栈}
- **关键功能:**
  - {功能 1}
  - {功能 2}

#### {模块 B 名称}
- **职责:** {一句话描述}
- **关键技术:** {技术栈}
- **关键功能:**
  - {功能 1}
  - {功能 2}

### 4.2 模块交互图

```mermaid
graph LR
    ModuleA["{模块 A}"] -->|{协议/方式}| ModuleB["{模块 B}"]
    ModuleA -->|{协议/方式}| ModuleC["{模块 C}"]
```

### 4.3 通信协议与数据流
| 调用方 | 被调方 | 协议 | 数据格式 | 同步/异步 |
|--------|--------|------|---------|----------|
| {模块} | {模块} | {HTTP/gRPC/MQ} | {JSON/Protobuf} | {同步/异步} |

---

## 5. 数据设计

### 5.1 数据模型

```mermaid
erDiagram
    {实体 A} ||--o{ {实体 B} : "{关系}"
    {实体 A} {
        {字段类型} {字段名} {PK/FK/UK}
    }
    {实体 B} {
        {字段类型} {字段名} {PK/FK}
    }
```

### 5.2 存储选型
| 数据类型 | 存储技术 | 选型理由 |
|---------|---------|---------|
| {类型} | {技术，如 PostgreSQL} | {理由} |

### 5.3 数据生命周期
{数据创建、读取、更新、归档、删除策略}

---

## 6. 接口设计

### 6.1 对外接口（API）

#### {接口分组名称}
| 方法 | 路径 | 说明 | 认证 |
|------|------|------|------|
| POST | /api/v1/{resource} | {说明} | Required |
| GET | /api/v1/{resource}/{id} | {说明} | Required |

### 6.2 内部接口
| 调用方 | 接口 | 协议 | 说明 |
|--------|------|------|------|
| {模块} | {接口地址} | {协议} | {说明} |

### 6.3 认证与授权
{认证方式、授权模型、令牌策略}

---

## 7. 非功能性设计

### 7.1 可扩展性
{水平/垂直扩展策略、缓存方案}

### 7.2 安全性
{认证、授权、数据加密、合规要求}

### 7.3 可观测性
{日志、指标、链路追踪、告警方案}

### 7.4 容错与恢复
{故障检测、降级策略、灾备方案、RTO/RPO}

### 7.5 性能目标
| 指标 | 目标值 | 测量方式 |
|------|--------|---------|
| {指标} | {目标} | {方式} |

---

## 8. 技术栈

| 层次 | 技术 | 版本 | 用途 | 选型理由 |
|------|------|------|------|---------|
| {层次} | {技术} | {版本} | {用途} | {理由} |

---

## 9. 部署方案

### 9.1 部署架构图

```mermaid
graph TB
    subgraph "Production"
        {生产环境组件}
    end
    subgraph "Staging"
        {预发布环境组件}
    end
```

### 9.2 环境规划
| 环境 | 用途 | 规模 |
|------|------|------|
| Development | 开发调试 | {规格} |
| Staging | 集成测试 | {规格} |
| Production | 线上服务 | {规格} |

---

## 10. 风险与待决事项

### 10.1 风险登记
| 编号 | 风险 | 影响 | 可能性 | 缓解措施 |
|------|------|------|--------|---------|
| R-001 | {风险描述} | {高/中/低} | {高/中/低} | {措施} |

### 10.2 待决事项
| 编号 | 事项 | 负责人 | 截止日期 |
|------|------|--------|---------|
| TBD-001 | {待决事项} | {负责人} | {日期} |
```

---

## English Template

```markdown
# {System Name} Architecture Design Document

**Version:** 1.0
**Date:** {YYYY-MM-DD}
**Status:** Draft
**PRD Reference:** {Source document}

---

## Table of Contents

1. Overview
2. Requirements Summary
3. Architecture Overview
4. Module Design
5. Data Design
6. Interface Design
7. Non-Functional Design
8. Technology Stack
9. Deployment
10. Risks & Open Items

---

## 1. Overview

### 1.1 Background
{2-3 sentences describing the project background and business motivation}

### 1.2 Core Objectives
- {Objective 1}
- {Objective 2}
- {Objective 3}

### 1.3 Key Constraints
| Type | Description |
|------|-------------|
| {Type} | {Description} |

---

## 2. Requirements Summary

### 2.1 Functional Requirements
| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| FR-001 | {Name} | {P0/P1/P2} | {Description} |

### 2.2 Non-Functional Requirements
| ID | Requirement | Target |
|----|-------------|--------|
| NFR-001 | {Name} | {Quantifiable target} |

### 2.3 Assumptions & Dependencies
- {Assumption 1}
- {Dependency 1}

---

## 3. Architecture Overview

### 3.1 Architecture Style & Rationale
**Selection:** {Architecture style, e.g., Modular Monolith / Microservices / Serverless}

**Rationale:**
{Why this style was chosen, 2-3 sentences}

### 3.2 Architecture Diagram

```mermaid
graph TB
    subgraph "{System Name}"
        {Module/service nodes}
    end
    {External dependency nodes}
    {Connections}
```

### 3.3 Key Architecture Decisions
| ID | Decision | Alternatives | Selected | Rationale |
|----|----------|-------------|----------|-----------|
| AD-001 | {Description} | {Options} | {Choice} | {Why} |

---

## 4. Module Design

### 4.1 Module Breakdown

#### {Module A}
- **Responsibility:** {One-sentence description}
- **Tech:** {Technology stack}
- **Key Features:**
  - {Feature 1}
  - {Feature 2}

#### {Module B}
- **Responsibility:** {One-sentence description}
- **Tech:** {Technology stack}
- **Key Features:**
  - {Feature 1}
  - {Feature 2}

### 4.2 Module Interaction Diagram

```mermaid
graph LR
    ModuleA["{Module A}"] -->|{Protocol}| ModuleB["{Module B}"]
    ModuleA -->|{Protocol}| ModuleC["{Module C}"]
```

### 4.3 Communication & Data Flow
| Caller | Callee | Protocol | Format | Sync/Async |
|--------|--------|----------|--------|------------|
| {Module} | {Module} | {HTTP/gRPC/MQ} | {JSON/Protobuf} | {Sync/Async} |

---

## 5. Data Design

### 5.1 Data Model

```mermaid
erDiagram
    {Entity A} ||--o{ {Entity B} : "{Relationship}"
    {Entity A} {
        {Type} {Field} {PK/FK/UK}
    }
    {Entity B} {
        {Type} {Field} {PK/FK}
    }
```

### 5.2 Storage Selection
| Data Type | Technology | Rationale |
|-----------|------------|-----------|
| {Type} | {e.g., PostgreSQL} | {Why} |

### 5.3 Data Lifecycle
{Data creation, read, update, archival, and deletion strategy}

---

## 6. Interface Design

### 6.1 External APIs

#### {API Group}
| Method | Path | Description | Auth |
|--------|------|-------------|------|
| POST | /api/v1/{resource} | {Description} | Required |
| GET | /api/v1/{resource}/{id} | {Description} | Required |

### 6.2 Internal APIs
| Caller | Endpoint | Protocol | Description |
|--------|----------|----------|-------------|
| {Module} | {URL} | {Protocol} | {Description} |

### 6.3 Authentication & Authorization
{Auth method, authorization model, token strategy}

---

## 7. Non-Functional Design

### 7.1 Scalability
{Horizontal/vertical scaling strategy, caching}

### 7.2 Security
{Authentication, authorization, encryption, compliance}

### 7.3 Observability
{Logging, metrics, tracing, alerting}

### 7.4 Reliability & Recovery
{Fault detection, degradation, DR, RTO/RPO}

### 7.5 Performance Targets
| Metric | Target | Measurement |
|--------|--------|-------------|
| {Metric} | {Target} | {Method} |

---

## 8. Technology Stack

| Layer | Technology | Version | Purpose | Rationale |
|-------|------------|---------|---------|-----------|
| {Layer} | {Tech} | {Version} | {Purpose} | {Why} |

---

## 9. Deployment

### 9.1 Deployment Architecture Diagram

```mermaid
graph TB
    subgraph "Production"
        {Production components}
    end
    subgraph "Staging"
        {Staging components}
    end
```

### 9.2 Environment Plan
| Environment | Purpose | Scale |
|-------------|---------|-------|
| Development | Dev & debug | {Spec} |
| Staging | Integration testing | {Spec} |
| Production | Live service | {Spec} |

---

## 10. Risks & Open Items

### 10.1 Risk Register
| ID | Risk | Impact | Likelihood | Mitigation |
|----|------|--------|------------|------------|
| R-001 | {Description} | {H/M/L} | {H/M/L} | {Action} |

### 10.2 Open Items
| ID | Item | Owner | Due Date |
|----|------|-------|----------|
| TBD-001 | {Item} | {Owner} | {Date} |
```

---

## Output Depth Guidelines

Adjust based on system complexity:

**Small systems** (1 service, <5 endpoints):
- Merge sections 4, 5, 6 into a single "System Design" section
- Skip deployment architecture diagram
- Keep risk register to 3-5 items

**Medium systems** (2-5 services):
- Use full template
- 1 diagram per section is sufficient

**Large systems** (6+ services, multi-team):
- Expand each module into its own subsection
- Add sequence diagrams for critical flows
- Include separate security and disaster recovery sections
- Add glossary section at the end
