## Architectural Principles and Constraints

### Guiding Architectural Principles

The architecture is guided by several core principles derived from system requirements:

- **Segregated Control and Data Planes:** The management subsystem (Control Plane) is fully
  decoupled from the data processing subsystem (Data Plane). This ensures that management operations
  cannot impact high-performance data processing, and failures in one plane do not cascade to the
  other.
- **Abstracted Execution Environment:** The platform does not mandate a specific runtime. Instead,
  it uses a "Service Provider" interface to abstract the details of how services are launched and
  managed, allowing for heterogeneous services (e.g., Docker containers, Flink jobs) to coexist.
- **Unified, High-Throughput Communication:** A central event streaming platform serves as the
  backbone for all inter-service communication. This decouples services from each other and provides
  a unified, high-performance protocol for telemetry and event flow.
- **Centralized Operational Control:** A single, web-based operational panel provides a unified
  interface for managing and monitoring all services, ensuring consistent and straightforward
  operator control.
- **Resilience by Design:** Services are architected to survive management plane outages. They
  operate independently once launched and can be "readopted" by the controller after a restart,
  ensuring continuous operation of critical processes.

## System Context (C4 Context View)

### System Context Overview

### System Context Diagram

## Logical Architecture (C4 Container View)

The system is divided into four logical components.

```mermaid
C4Container
title Container diagram for internal operations platform.

Person(operator, "Operator")

System_Ext(kafka, "Event Streaming Platform")
System_Ext(grafana, "Visualization Platform")
```

### The Management Environment (UI & API)

- Role: The entry point for VEPP-2000 Operators.
- Responsibilities:
  - Visualizing service status via the Service Manager Control Panel.
  - Validating configuration inputs before they reach the backend.
  - Decision D-02: Web-based UI chosen over CLI to accommodate non-technical staff.

### The Controller (The Brain)

- Role: The authoritative source of truth for all service configurations.
- Responsibilities:
  - Configuration Storage: Manages the "layout" and update rules.
  - State Management: It holds no execution state itself but queries providers for status (Stateless
    Design).
  - Single Entry Point: Implements Decision D-01, ensuring all changes pass through one API.

#### The "Service Provider" Abstraction Pattern

A key innovation of this platform (supporting "heterogeneous services") is the Service Provider
Pattern.

Instead of hardcoding a specific runtime (like the Java Virtual Machine for generic orchestrators),
the system defines a generic Service Provider Interface (SPI).

- Concept: A "Provider" is a plugin that knows how to Talk to a specific technology.
- Mechanism:
  1. The Controller sends a generic Launch(Configuration) command.
  2. The Docker Provider translates this into docker run ....
  3. The Script Provider translates this into bash -c ....

Benefit: This allows the platform to evolve. If VEPP-2000 moves to a new computation model later,
only a new Provider is needed, not a whole new platform.

### Processing Infrastructure (The Engine)

- Role: Hosts the execution of services.
- Responsibilities:
  - Service Hosting: Runs the actual algorithms.
  - Provider Abstraction: It interacts with the Controller via the Service Provider Deployment
    Interface. This allows the system to run Docker containers or simple scripts interchangeably.

### Event Streaming Platform (The Nervous System)

- Role: Facilitates communication between services and external systems.
- Responsibilities:
  - Decoupling: Services write to the stream, not to each other.
  - Throughput: Handles the 20K events/sec load.
  - Visualization Feed: Directly feeds the visualization platform, bypassing the slow Controller.

## Interaction and Data Flow

### Control Flow

### Data Flow

### Failure Isolation

The data flow is bifurcated to optimize for latency:

1.  Cold Path (Configuration): Operator → UI → Controller → Service Provider.

- Characteristics: Low frequency, high consistency, high reliability.

2.  Hot Path (Telemetry & Events): Service → Event Streaming → Visualization.

- Characteristics: High frequency (20K/sec), low latency (<1s).
- Note: The Controller is completely bypassed in the hot path to prevent bottlenecks.

## Operational Modes

### Real-Time Mode

### Experiment Replay Mode

### Mode Switching

## Deployment View

### Deployment Assumptions

### Logical Deployment Units

## Scalability, Performance, and Reliability

### Scalability Model

### Performance Consideration

### Fault Tolerance

## Architectural Decisions and Rationale

### Accepted Decisions

### Architectural Trade-offs

### Architectural Risks
