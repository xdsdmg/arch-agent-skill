# TaskFlow 架构设计文档

**版本:** 1.0
**日期:** 2026-05-18
**状态:** Draft
**PRD 参考:** TaskFlow 产品需求文档 v2.0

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

TaskFlow 是一个面向中小团队的在线任务管理 SaaS 平台。团队需要一个轻量但功能完整的协作工具来管理项目进度、分配任务、跟踪交付物。现有市场方案要么过于复杂（Jira），要么功能不足（Trello）。TaskFlow 定位于二者之间，提供结构化项目管理与直观操作体验的平衡。

### 1.2 核心目标

- 提供项目-任务两级管理，支持看板和列表两种视图
- 支持团队实时协作，任务变更即时同步
- 提供基础报表和项目进度可视化
- 支持 Web 端，首期不需要移动端

### 1.3 关键约束

| 约束类型 | 描述 |
|---------|------|
| 团队规模 | 后端 2 人，前端 2 人 |
| 时间线 | MVP 3 个月内上线 |
| 预算 | 使用云服务免费额度 + 低成本方案 |
| 用户规模 | 首期支持 50 个团队，每团队最多 50 人 |

---

## 2. 需求总结

### 2.1 功能性需求

| 编号 | 需求 | 优先级 | 说明 |
|------|------|--------|------|
| FR-001 | 用户注册与登录 | P0 | 邮箱注册，支持第三方 OAuth（GitHub） |
| FR-002 | 团队管理 | P0 | 创建团队、邀请成员、角色管理 |
| FR-003 | 项目管理 | P0 | 创建项目、项目设置、归档 |
| FR-004 | 任务管理 | P0 | 创建任务、分配、状态流转、优先级、截止日期 |
| FR-005 | 看板视图 | P0 | 拖拽排序、自定义列 |
| FR-006 | 列表视图 | P1 | 筛选、排序、分组 |
| FR-007 | 实时协作 | P1 | 任务变更实时推送给团队成员 |
| FR-008 | 评论与附件 | P1 | 任务评论、文件上传 |
| FR-009 | 项目报表 | P2 | 燃尽图、成员工作量统计 |
| FR-010 | 通知系统 | P2 | 站内通知、邮件通知 |

### 2.2 非功能性需求

| 编号 | 需求 | 目标值 |
|------|------|--------|
| NFR-001 | 页面响应时间 | p95 < 500ms |
| NFR-002 | 可用性 | 99.9% |
| NFR-003 | 并发用户 | 支持 1000 同时在线 |
| NFR-004 | 数据安全 | HTTPS + 数据库加密 |

### 2.3 假设与依赖

- 首期仅支持 Web 端，移动端适配不在范围内
- 文件存储使用云对象存储服务
- 实时通信基于 WebSocket

---

## 3. 架构概览

### 3.1 架构风格与理由

**选型:** 模块化单体（Modular Monolith）

**理由:** 团队规模小（4人），3个月 MVP 时间线紧张。模块化单体提供清晰的模块边界，便于未来拆分为微服务，同时避免了微服务的运维复杂度。使用单一部署单元降低 DevOps 成本。

### 3.2 架构图

```mermaid
graph TB
    subgraph "TaskFlow"
        API["API 网关层<br/>Nginx"]
        Web["Web 服务<br/>Node.js + Express"]
        WS["WebSocket 服务<br/>Socket.IO"]
        Worker["后台任务<br/>Bull Queue"]
    end

    User["用户<br/>浏览器"] -->|HTTPS| API
    User -->|WSS| WS
    API --> Web
    Web --> DB[("PostgreSQL<br/>主数据库")]
    Web --> Cache[("Redis<br/>缓存 & 队列")]
    Web --> Storage["对象存储<br/>S3/MinIO"]
    WS --> Cache
    Worker --> Cache
    Worker --> DB
```

### 3.3 关键架构决策

| 决策编号 | 决策 | 选项 | 选定方案 | 理由 |
|---------|------|------|---------|------|
| AD-001 | 架构风格 | 微服务 / 模块化单体 / Serverless | 模块化单体 | 团队小，时间紧，单部署单元 |
| AD-002 | 后端语言 | Go / Node.js / Python | Node.js | 团队熟悉，前后端统一技术栈 |
| AD-003 | 数据库 | PostgreSQL / MySQL / MongoDB | PostgreSQL | 结构化数据，关系查询，成熟稳定 |
| AD-004 | 实时通信 | WebSocket / SSE / 轮询 | WebSocket (Socket.IO) | 双向通信，自动降级 |

---

## 4. 系统模块设计

### 4.1 模块划分

#### 认证模块 (Auth)
- **职责:** 用户注册、登录、会话管理、OAuth 集成
- **关键技术:** JWT, bcrypt, Passport.js
- **关键功能:**
  - 邮箱注册与登录
  - GitHub OAuth 登录
  - Token 刷新与失效

#### 团队模块 (Team)
- **职责:** 团队生命周期管理、成员角色与权限
- **关键技术:** ACL 权限模型
- **关键功能:**
  - 创建/解散团队
  - 邀请成员（邮件邀请链接）
  - 角色管理（Owner, Admin, Member）

#### 项目模块 (Project)
- **职责:** 项目创建、配置、看板列定义、归档
- **关键技术:** -
- **关键功能:**
  - 创建项目（关联团队）
  - 自定义看板列（待办、进行中、测试、完成）
  - 项目归档与恢复

#### 任务模块 (Task)
- **职责:** 任务 CRUD、状态流转、分配、评论、附件
- **关键技术:** Socket.IO（实时推送）
- **关键功能:**
  - 任务创建（标题、描述、优先级、截止日期）
  - 拖拽排序更新状态
  - 任务分配与评论
  - 文件附件上传

#### 通知模块 (Notification)
- **职责:** 站内通知、邮件通知分发
- **关键技术:** Bull Queue, Nodemailer
- **关键功能:**
  - 任务分配通知
  - 评论 @提及 通知
  - 截止日期提醒

#### 报表模块 (Report)
- **职责:** 项目进度统计、燃尽图数据
- **关键技术:** SQL 聚合查询
- **关键功能:**
  - 项目燃尽图
  - 成员工作量统计
  - 任务完成趋势

### 4.2 模块交互图

```mermaid
graph LR
    Auth["认证模块"] --> Team["团队模块"]
    Team --> Project["项目模块"]
    Project --> Task["任务模块"]
    Task --> Notification["通知模块"]
    Task --> Report["报表模块"]
    Auth --> Notification
```

### 4.3 通信协议与数据流

| 调用方 | 被调方 | 协议 | 数据格式 | 同步/异步 |
|--------|--------|------|---------|----------|
| 前端 | API 服务 | HTTPS | JSON | 同步 |
| 前端 | WebSocket | WSS | JSON | 异步（双向） |
| API 服务 | PostgreSQL | TCP | SQL | 同步 |
| 任务模块 | 通知模块 | 进程内事件 | JSON | 异步 |
| 通知模块 | 邮件服务 | SMTP | - | 异步 |

---

## 5. 数据设计

### 5.1 数据模型

```mermaid
erDiagram
    User ||--o{ TeamMember : "belongs to"
    Team ||--o{ TeamMember : "has"
    Team ||--o{ Project : "has"
    Project ||--o{ BoardColumn : "has"
    Project ||--o{ Task : "contains"
    Task ||--o{ Comment : "has"
    Task ||--o{ Attachment : "has"
    User ||--o{ Task : "assigned to"
    User ||--o{ Comment : "writes"
    User ||--o{ Notification : "receives"

    User {
        uuid id PK
        string email UK
        string password_hash
        string display_name
        string avatar_url
        datetime created_at
        datetime updated_at
    }

    Team {
        uuid id PK
        string name
        string slug UK
        uuid owner_id FK
        datetime created_at
    }

    TeamMember {
        uuid id PK
        uuid team_id FK
        uuid user_id FK
        string role
        datetime joined_at
    }

    Project {
        uuid id PK
        uuid team_id FK
        string name
        text description
        string status
        datetime created_at
    }

    BoardColumn {
        uuid id PK
        uuid project_id FK
        string name
        int position
    }

    Task {
        uuid id PK
        uuid project_id FK
        uuid column_id FK
        uuid assignee_id FK
        string title
        text description
        int priority
        int position
        date due_date
        string status
        datetime created_at
        datetime updated_at
    }

    Comment {
        uuid id PK
        uuid task_id FK
        uuid author_id FK
        text content
        datetime created_at
    }

    Attachment {
        uuid id PK
        uuid task_id FK
        string file_name
        string file_url
        int file_size
        datetime uploaded_at
    }

    Notification {
        uuid id PK
        uuid user_id FK
        string type
        string title
        json payload
        boolean read
        datetime created_at
    }
```

### 5.2 存储选型

| 数据类型 | 存储技术 | 选型理由 |
|---------|---------|---------|
| 业务数据 | PostgreSQL 15 | 结构化数据，关系查询丰富，JSON 支持灵活字段 |
| 会话/缓存 | Redis 7 | Token 黑名单、实时在线状态、任务排序缓存 |
| 消息队列 | Redis (Bull) | 基于Redis的轻量队列，满足MVP需求 |
| 文件存储 | S3 兼容存储 | 标准化接口，开发环境可用 MinIO |

### 5.3 数据生命周期

- **活跃数据**: 最近 6 个月的任务和项目数据，常驻 PostgreSQL
- **归档数据**: 超过 6 个月且项目已归档的数据，保留但标记为只读
- **文件附件**: 上传后存入对象存储，项目归档后保留 1 年
- **通知记录**: 保留 90 天，之后定期清理

---

## 6. 接口设计

### 6.1 对外接口（API）

#### 认证 API
| 方法 | 路径 | 说明 | 认证 |
|------|------|------|------|
| POST | /api/v1/auth/register | 邮箱注册 | 无 |
| POST | /api/v1/auth/login | 邮箱登录 | 无 |
| POST | /api/v1/auth/oauth/github | GitHub OAuth | 无 |
| POST | /api/v1/auth/refresh | 刷新 Token | Refresh Token |
| POST | /api/v1/auth/logout | 登出 | Required |

#### 团队 API
| 方法 | 路径 | 说明 | 认证 |
|------|------|------|------|
| POST | /api/v1/teams | 创建团队 | Required |
| GET | /api/v1/teams | 我的团队列表 | Required |
| GET | /api/v1/teams/:id | 团队详情 | Required |
| POST | /api/v1/teams/:id/invite | 邀请成员 | Required (Admin) |
| PATCH | /api/v1/teams/:id/members/:uid | 更新成员角色 | Required (Admin) |

#### 任务 API
| 方法 | 路径 | 说明 | 认证 |
|------|------|------|------|
| POST | /api/v1/projects/:pid/tasks | 创建任务 | Required |
| GET | /api/v1/projects/:pid/tasks | 任务列表（分页） | Required |
| PATCH | /api/v1/tasks/:id | 更新任务 | Required |
| PATCH | /api/v1/tasks/:id/move | 移动任务（看板拖拽） | Required |
| POST | /api/v1/tasks/:id/comments | 添加评论 | Required |

### 6.2 内部接口

| 调用方 | 接口 | 协议 | 说明 |
|--------|------|------|------|
| 任务模块 | 事件: task.updated | 进程内事件 | 任务变更通知（触发 WebSocket 推送） |
| 任务模块 | 事件: task.assigned | 进程内事件 | 任务分配通知（触发通知模块） |
| 通知模块 | SMTP 邮件发送 | SMTP | 邮件通知 |
| WebSocket | Redis Pub/Sub | TCP | 多实例间消息同步 |

### 6.3 认证与授权

- **认证方式**: JWT (Access Token 15min + Refresh Token 7d)
- **授权模型**: RBAC — Owner / Admin / Member 三级角色
- **Token 存储**: Access Token 内存，Refresh Token HttpOnly Cookie

---

## 7. 非功能性设计

### 7.1 可扩展性

- 单实例部署，通过增加进程数（PM2 cluster mode）实现垂直扩展
- 无状态 API 设计，支持未来水平扩展
- Redis 缓存热点查询（项目列表、任务看板）

### 7.2 安全性

- HTTPS 强制（TLS 1.2+）
- JWT 短期 Token + Refresh Token 轮换
- bcrypt 密码哈希（cost factor 12）
- SQL 参数化查询防止注入
- 文件上传类型和大小限制（10MB，图片/PDF/文档）
- CORS 白名单策略

### 7.3 可观测性

- 结构化 JSON 日志（Winston）
- 关键指标：API 响应时间、错误率、WebSocket 连接数
- 健康检查端点：GET /health
- 错误追踪：全局错误中间件 + 错误码体系

### 7.4 容错与恢复

- PostgreSQL 自动每日备份，保留 7 天
- Redis 持久化（RDB + AOF）
- 文件存储跨区域复制
- 优雅关闭（SIGTERM 处理，排空进行中的请求）

### 7.5 性能目标

| 指标 | 目标值 | 测量方式 |
|------|--------|---------|
| API 响应时间 p95 | < 500ms | APM 中间件 |
| API 响应时间 p99 | < 1000ms | APM 中间件 |
| WebSocket 消息延迟 | < 200ms | 客户端时间戳对比 |
| 首页加载时间 | < 2s | Lighthouse |
| 数据库查询 p95 | < 100ms | 慢查询日志 |

---

## 8. 技术栈

| 层次 | 技术 | 版本 | 用途 | 选型理由 |
|------|------|------|------|---------|
| 运行时 | Node.js | 20 LTS | 后端运行时 | 团队熟悉，前后端统一 |
| 框架 | Express | 4.x | HTTP 框架 | 轻量灵活，生态丰富 |
| 数据库 | PostgreSQL | 15 | 主数据存储 | 关系型，功能强大，免费 |
| 缓存 | Redis | 7 | 缓存/队列/会话 | 多用途，性能优异 |
| 实时通信 | Socket.IO | 4.x | WebSocket | 自动降级，房间机制 |
| 任务队列 | Bull | 4.x | 后台任务 | Redis 原生，轻量可靠 |
| 前端 | React | 18 | UI 框架 | 团队熟悉，组件生态 |
| 状态管理 | Zustand | 4.x | 客户端状态 | 轻量，简单 |
| UI 组件 | Ant Design | 5.x | 组件库 | 企业级组件齐全 |
| 反向代理 | Nginx | 1.24 | API 网关 | 成熟稳定，性能好 |
| 容器化 | Docker | 24 | 部署 | 环境一致性 |

---

## 9. 部署方案

### 9.1 部署架构图

```mermaid
graph TB
    subgraph "Production (单节点)"
        Nginx["Nginx<br/>:80/:443"]
        App1["Node.js App<br/>:3000"]
        App2["Node.js App<br/>:3001"]
        WS1["Socket.IO<br/>:4000"]
    end

    subgraph "Data Layer"
        PG[("PostgreSQL<br/>:5432")]
        Redis[("Redis<br/>:6379")]
        S3["对象存储<br/>S3/MinIO"]
    end

    User["用户"] --> Nginx
    Nginx --> App1
    Nginx --> App2
    Nginx --> WS1
    App1 --> PG
    App1 --> Redis
    App1 --> S3
    App2 --> PG
    App2 --> Redis
    WS1 --> Redis
```

### 9.2 环境规划

| 环境 | 用途 | 规格说明 |
|------|------|---------|
| Development | 本地开发 | Docker Compose（全部服务） |
| Staging | 集成测试 | 1x 2C4G 云服务器，与生产相同配置 |
| Production | 线上服务 | 1x 4C8G 云服务器，按需扩展 |

---

## 10. 风险与待决事项

### 10.1 风险登记

| 编号 | 风险 | 影响 | 可能性 | 缓解措施 |
|------|------|------|--------|---------|
| R-001 | 实时协作性能瓶颈 | 高 | 中 | 限制 WebSocket 广播范围（仅项目房间），增加节流机制 |
| R-002 | 单点数据库故障 | 高 | 低 | 每日自动备份，准备故障切换脚本 |
| R-003 | MVP 功能范围蔓延 | 中 | 高 | 严格按优先级（P0/P1/P2）交付，P2 延后 |
| R-004 | 团队成员离职知识流失 | 中 | 低 | 代码评审，文档先行，模块责任交叉 |

### 10.2 待决事项

| 编号 | 事项 | 负责人 | 截止日期 |
|------|------|--------|---------|
| TBD-001 | 确定云服务商（AWS vs 阿里云） | Tech Lead | 2026-06-01 |
| TBD-002 | 域名与 SSL 证书采购 | Tech Lead | 2026-06-01 |
| TBD-003 | 是否需要移动端 H5 适配 | PM | 2026-06-15 |
