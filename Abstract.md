## Context and Relevance

The VEPP-2000 collider complex operates a heterogeneous set of software services responsible for
data acquisition, control, and monitoring. Currently, the operational environment is characterized
by a bias towards desktop self-service practices, which are often unreliable and lack centralized
management.

The primary operators of these services are physicists and collider staff with no assumed technical
background in software engineering or DevOps. Furthermore, the infrastructure is strictly
on-premise, with limited hardware resources and a minimal maintenance team (1-2 engineers).

**The Problem**: Existing industrial orchestration solutions (e.g., Kubernetes, Apache Spark) are
classified as "heavy" technologies. They introduce operational complexity and resource overhead
that exceed the constraints of the VEPP-2000 infrastructure team. A lightweight, domain-specific
solution is required to bridge the gap between high-performance requirements and low-maintenance
resources.

## Project Goal

The objective of this work is to design and implement an Internal Operations Platform. This system
provides a unified interface for the definition, development, configuration, triggering, and
monitoring of services.

Key design goals include:

- **Simplicity**: Creating robust infrastructure that does not require specialized DevOps training
  to operate.
- **Performance**: Supporting a minimum throughput of 20,000 events per second with a latency under
  1 second.
- **Stability**: Ensuring that management subsystem outages do not cascade into service crashes.

## Scientific Novelty & Approach

Unlike standard orchestration systems that tightly couple scheduling with execution, this platform
introduces a strictly decoupled abstraction layer.

1. **Control Plane Separation**: The management subsystem holds no state regarding the execution
   environment. It acts solely as a configuration authority and trigger mechanism.
2. **Provider Abstraction**: The system implements a "Service Provider" interface that allows it to
   manage heterogeneous execution environments (e.g., Docker containers, raw scripts, Flink jobs)
   uniformly, without inventing a new computation engine.

This approach allows the system to run on commodity Linux hardware while maintaining the ability to
scale into a cluster if needed.

## Practical Significance

The platform is designed for immediate deployment in the VEPP-2000 production environment.

- **For Operators**: It provides a Web UI allowing non-technical staff to safely configure and
  monitor experiments without direct CLI access.
- **For Developers**: It standardizes the development environment, providing clear contracts for
  service I/O and configuration.
- **Performance**: The system handles the real-time constraints of physical experiments
  (events processed in <1s).

## Scope & Boundaries

This project focuses on the management and operational layer.

- **In Scope**: Configuration storage, service triggering, state monitoring, and the
  visualization interface.
- **Out of Scope**: Database engine design, long-term cold storage, and deep orchestration
  logic (scheduling algorithms).
