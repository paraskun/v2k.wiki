# Context (Authoritative)

> Purpose of this file: this document is the single source of truth. It defines what the system is,
> why it exists, what constraints apply, and which decisions are already made.
>
> Usage rule: anyone must treat this file as authoritative. If something is not stated here, it is
> **unknown**, not assumed.

---

## 1. Project Overview

### 1.1 Summary

An internal system for definition, configuration, trigger and monitor heterogeneous services
developed for VEPP-2000 collider in an on-premise environment.

### 1.2 Primary Goals

- To provide a unified way of service definition, configuration, trigger and monitor.
- To create simple yet robust processing infrastructure.
- To provide environment for service development.
- To develop internal practices for development and documentation.

### 1.3 Non‑Goals

- To invent computation system.
- To invent orchestration system.

---

## 2. Stakeholders & Audience

### 2.1 Primary Users

The system is operated by VEPP-2000 collider operator. There is no technical background assumed.
There is, indeed, a requirement of knowledge of controlled services: their inputs and outputs.

### 2.2 Secondary Users

- Maintainer. The system is intended to be maintained by small infrastructure team of 1-2 engineers
  with the knowledge of build system, underlying subsystems and their interconnections.
- Service Developer. The service developer is expected to understand build system, domain and
  specific service provider interface and capabilities.

### 2.3 Documentation Purpose & Audience

The documentation is designed to facilitate rapid onboarding and to serve the distinct needs of its
primary audiences: **Operators**, **Maintainers**, and **Service Developers**. To achieve this, it
is organized into two main categories:

- **Platform Documentation (Wiki):** Centralized knowledge base covering the platform's
  architecture, operational guides, and development practices. Found in the `/v2k.wiki/` directory.
- **Service-Specific Documentation (Service Docs):** Decentralized documentation, co-located with
  each service, detailing its functionality, configuration, and APIs.

Each document specifies its target audience to ensure content is accessible to the right user. The
following table summarizes the documentation structure:

| Documentation       | Primary Audience          | Content Focus                                        | Location         |
| ------------------- | ------------------------- | ---------------------------------------------------- | ---------------- |
| **Platform Wiki**   | Maintainers, Service Devs | Architecture, Engineering Handbook, Core Concepts    | `v2k.wiki/`      |
| **Operator Manual** | Operators                 | User Guides, Operational Procedures, Monitoring      | `v2k.wiki/`      |
| **Service Docs**    | Service Devs, Operators   | API Reference, Configuration, Implementation Details | `<service-dir>/` |

---

## 3. Operating Constraints (Hard Requirements)

These constraints are fundamental and must be strictly adhered to throughout the project lifecycle.

### 3.1. Technical Constraints

- **Deployment Environment:** The system is restricted to on-premise deployment. Managed cloud
  environments are prohibited, with the sole exception of version control systems.
- **Scalability:** While designed to run on a cluster, the system cannot assume the availability of
  a high-power compute cluster.
- **Software Licensing:** All components must use software available under a public license.
- **Resource Unavailability:** The system must be designed to accommodate the unavailability of
  specific public resources.

### 3.2. Organizational Constraints

- **Maintenance:** The system architecture must allow for maintenance by a small team of one to two
  engineers.
- **User Profile:** The target operators are non-technical staff. The system should facilitate a
  gradual transition from existing self-service workflows, which are considered unreliable.

### 3.3. Performance & Reliability

- **Throughput:** The system must support a minimum overall event throughput of 20,000 events per
  second.
- **Data Retention:** Hot storage must retain data for a minimum of one week.
- **Latency:** Service-level latency requirements are defined individually, but a general
  operational requirement is an event processing delay of under one second.
- **Fault Tolerance:** An outage of the management subsystem must not cause a cascading failure of
  operational services.

---

## 4. System Scope & Boundaries

### 4.1 What the System Owns

- Service definition, configuration and deployment artifacts

### 4.2 What the System Depends On

This subsystems are controlled by the system but do not belongs to it.

- Storage provider
- Service providers
- Communication environment (event streaming platform)
- Visualization platform

### 4.3 Explicit Out‑of‑Scope Areas

- Long-term data storage
- Data ingestion from external systems

---

## 5. Architecture Overview (Stable, High‑Level)

The system is composed of a compute infrastructure and a set of operational interfaces. Together,
these elements provide a cohesive environment to define, configure, execute, and monitor internal
services. The architecture is designed to be flexible, supporting different execution environments
and operational scenarios.

### 5.1. System Diagram

```mermaid
graph TD
    subgraph Management
        A[Management Platform]
    end

    subgraph Core
        B[Service Manager]
        D[Storage Provider]
        C[Event Streaming Platform]
    end

    subgraph Execution Environment
        E[Service Provider 1: Flink]
        F[Service Provider 2: Docker]
        G[Service Provider 3: Scripts]
    end

    A -- Manages --> B
    B -- Redirect to --> E
    B -- Redirect to --> F
    B -- Redirect to --> G
    B -- Uses --> D
    E -- Communicates via --> C
    F -- Communicates via --> C
    G -- Communicates via --> C
```

### 5.2. Logical Components

The system is logically divided into the following key components:

- **Execution Environment**: This component provides the necessary programming interfaces and
  resources for services to run. It hosts the execution of the services themselves.

- **Event Streaming Platform**: This platform acts as the central communication bus for the entire
  system. It enables seamless data exchange between services, as well as between services and
  external systems, ensuring a decoupled and scalable architecture.

- **Service Manager**: This is the control plane of the system. It is responsible to act on the
  service state, which includes storing their configurations and abstracting the underlying
  execution environments through a common interface. It communicates with different **Service
  Providers** to carry out its tasks.

- **Management Platform**: This component provides a user-friendly graphical interface (UI) for
  operators. It allows them to configure services, trigger their execution, and monitor their status
  in real-time, simplifying the overall management of the system.

### 5.3. Service Providers

A **Service Provider** represents a specific execution environment where a service can run. The
Service Manager interacts with these providers to start, stop, and monitor services. This approach
allows the system to support a variety of technologies and execution models. Examples of supported
service providers include:

- **Apache Flink**: For stateful stream processing.
- **Docker**: For containerized service execution.
- **Plain Scripts**: For simple, lightweight services.

### 5.4. Operational Modes

The compute infrastructure is designed to operate in two distinct modes, providing flexibility for
both real-time processing and historical data analysis:

- **Real-Time Mode**: In this mode, services process new, incoming data as it is generated, enabling
  immediate response and analysis.

- **Experiment Replay Mode**: This mode allows services to process data from the hot storage. This
  is useful for testing, debugging, and re-running experiments on historical data.

A unified development environment ensures that services can be switched between these modes through
simple configuration changes, without requiring any code modifications.

---

## 6. Open Questions

- Management Platform

---

## 7. Key Design Decisions (Summary)

> This section summarizes decisions.

| ID   | Decision                                  | Status   |
| ---- | ----------------------------------------- | -------- |
| D-01 | Storage provider -> Linux Filesystem      | Accepted |
| D-02 | Communication environment -> Apache Kafka | Accepted |
| D-03 | Build system -> Gradle                    | Accepted |
| D-04 | Source structure -> Monorepo              | Accepted |

---

## 8. Risks & Trade‑offs

### 8.1 Known Technical Risks

### 8.2 Accepted Trade‑offs

Decisions where drawbacks are explicitly accepted.

---

## 9. Documentation Map

Authoritative location for deeper details: wiki.

---
