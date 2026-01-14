# Project Context (Authoritative)

> **Purpose of this file**: this document is the single source of truth. It defines _what the system
> is_, _why it exists_, _what constraints apply_, and _which decisions are already made_.
>
> **Usage rule**: anyone must treat this file as authoritative. If something is not stated here, it
> is **unknown**, not assumed.

---

## 1. Project Overview

### 1.1 Summary

An internal system for definition, development, configuration, trigger and monitor heterogeneous
services developed for VEPP-2000 collider in an on-premise environment.

### 1.2 Primary Goals

- To provide a unified way of service definition, configuration, trigger and monitor
- To create simple yet robust infrastructure
- To provide environment for service development

### 1.3 Non‑Goals

- To invent computation system
- To invent orchestration system

---

## 2. Stakeholders & Audience

### 2.1 Primary Users

The system is operated by VEPP-2000 collider operator. There is no technical background assumed.
There is, indeed, a requirement of knowledge of controlled services and their interfaces.

### 2.2 Secondary Users

- **Maintainer**. The system is intended to be maintained by small infrastructure team of 1-2
  engineers with the knowledge of underlying subsystems and their interconnections.
- **Service Developer**. The service developer is expected to understand domain and target provider
  interfaces and capabilities.

### 2.3 Documentation Audience

**Wiki Pages** as well as **Service Docs** has target audience specification for each section.

---

## 3. Operating Constraints (Hard Requirements)

These constraints must be assumed **always true**.

### 3.1 Technical Constraints

- The system is deployed in on-premise only mode: no managed cloud environments available except
  VCS.
- There is no "heavy" technologies available. Mostly, it is technologies with high operational load
  (e.g. Kubernetes, Apache Spark). Definition of "heavy" may evolve with time.
- The system is assumed to run on single machine and be able to scale in the cluster environment.
- The system is intended to run on Linux powered machines with minimum of 1 TB hard drive available.

### 3.2 Organizational Constraints

- Organization is operationally mature with the bias towards desktop self-service practices which is
  considered as unreliable. Technical training is not practiced. Soft transition required.
- Staff consists almost solely of non-technical employees.

### 3.3 Performance & Reliability Constraints

- Minimal expected overall event throughput is 20K events per second.
- Given expected load and average event size, minimal expected disk usage is 1 TB.
- Each service (and physical experiment respectively) defines its own latency requirements. Current
  operations require events delay to be under 1 second.
- Management subsystem outage must not cause cascade service crash.

---

## 4. System Scope & Boundaries

### 4.1 What the System Owns

- Abstraction layer for configuration storage, layout and update

In order to avoid building orchestration system, service management subsystem does not hold any
state and does not directly interact with execution environment. The sole role is to communicate
with the limited number of service providers and request information about current service status as
needed. Service deployment should be implemented as trigger to service provider, no more.

The management system is exposing a single API. Service configuration, trigger and monitor are
performed by operator using Web UI.

### 4.2 What the System Depends On

- Service providers
- Event streaming platform
- Visualization platform

### 4.3 Explicit Out‑of‑Scope Areas

- Database design and management
- Long-term data storage
- Data ingestion from external systems

---

## 5. Architecture Overview (Stable, High‑Level)

The system consists of real-time compute infrastructure and operational interfaces required to
configure, execute and monitor internal services.

The system supports multiple service providers. Service provider is a specific execution environment
with interfaces to run and monitor services, for example it can be Flink, Docker or even plain
scripts. Service Manager supports limited set of providers.

### 5.1 Logical Components

- Processing infrastructure. Provides programming interface and hosts service execution.
- Event streaming platform. Establishes communication between services and external systems.
- Controller. Controls configuration storage and service state.
- Management environment. Provides UI for service configuration, deployment and monitoring.

### 5.2 Data Flow Summary

Service definitions are registered within controller. Configuration and state enters controller
through management environment and triggers processing infrastructure update. Service I/O goes
through event streaming platform.

Visualization performed directly from event streaming platform. While visualization platform can be
accessed directly, particular visualizations for specific services are embedded in management
platform in order to feed operator with hot information about current service activity.

---

## 7. Interfaces & Integration Contracts

### Interface: Service Manager Control Panel

- Participants
  - Operator <-> Configuration
  - Operator <-> Service State
- Purpose: allows non-tech users to operate the system.

### Interface: Service Manager Interface

- Participants
  - Control Panel <-> Service Manager
- Purpose: establishes communication between operator UI and service manager.

### Interface: Configuration Storage Interface

- Participants
  - Service Manager <-> Configuration Storage
  - Service <-> Configuration Storage
- Purpose: grants service manager and services access to configuration storage system.

### Interface: Service Provider Programming Interface

- Participants
  - Service <-> Service Provider
- Purpose: provides capabilities to implement domain-specific algorithms.

### Interface: Service Provider Deployment Interface

- Participants
  - Service Manager <-> Service Provider
- Purpose: defines contract to deploy and monitor services.

### Interface: Event Streaming Platform

- Participants
  - Service <-> Service
  - External System <-> Service
- Purpose: bidirectional service communication and external system integration.

## 8. Key Design Decisions (Summary)

> This section summarizes decisions.

| ID   | Decision                                      | Status     |
| ---- | --------------------------------------------- | ---------- |
| D‑01 | Single API entry point for service management | Validation |
| D‑02 | Web-based UI for non-technical operators      | Validation |
| D‑03 | Decoupled management and execution            | Validation |

---

## 9. Open Questions & Known Gaps

Questions not yet decided. These must **not** be silently resolved or assumed.

1. ...
2. ...

---

## 10. Risks & Trade‑offs

### 10.1 Known Technical Risks

- ...
- ...

### 10.2 Accepted Trade‑offs

Decisions where drawbacks are explicitly accepted.

---

## 11. Documentation Map

Authoritative location for deeper details: wiki.

---

## 12. Update Rules

- This file **must be updated** when:

  - A design decision is accepted
  - A constraint changes
  - A component boundary changes

- This file **must not** contain:

  - Low‑level implementation details
  - Temporary experiments
