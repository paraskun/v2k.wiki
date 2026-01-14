## Operational Context & Problem Statement

### The VEPP-2000 Operational Environment

The target environment is the VEPP-2000 collider complex. The computing infrastructure consists of
on-premise Linux-powered machines responsible for data acquisition and monitoring.

The current operational model relies on "desktop self-service" practices. In this model, individual
services are often manually started or managed by disparate scripts. This approach presents
significant risks:

1. Unreliability: The lack of a centralized management layer leads to a fragile system where service
   status is opaque.
2. High Barrier to Entry: The primary operators are non-technical staff (physicists) who lack the
   specific IT background to debug or manage complex service interdependencies.
3. Lack of Standardization: Without a unified definition system, every service may have a unique,
   unmanaged configuration method.

### The Constraints

The solution is bounded by strict resource and organizational constraints:

- Infrastructure: Single-machine deployment capability with scaling to a cluster; no managed cloud
  environments.
- Maintenance: The system must be maintainable by a small team (1-2 engineers).
- Hardware: Standard HDD storage implies limited IOPS budgets compared to enterprise SSD arrays.

## Analysis of Existing Solutions (Why "Build" vs "Buy"?)

Standard industrial orchestration and monitoring systems were analyzed against the project
constraints. The analysis concludes that existing solutions are either "too heavy" or "too
primitive".

| Solution Class          | Examples              | Analysis vs. VEPP-2000 Constraints                                                                                                                                                                                   |
| ----------------------- | --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Container Orchestration | Kubernetes, Nomad     | Rejected. Classified as "heavy" technology. Requires a dedicated DevOps team to maintain the control plane, violating the "small infrastructure team" constraint. High resource overhead for a single-machine setup. |
| Batch Workflow Managers | Apache Airflow, Luigi | Rejected. Designed for batch processing, not real-time event streaming. Does not satisfy the low-latency requirement (< 1 second).                                                                                   |
| Systemd / Supervisor    | Systemd, Supervisord  | Rejected. Provides process control but lacks a Unified Configuration UI for non-technical users. Lacks integrated visualization and distributed trigger capabilities.                                                |
| Big Data Frameworks     | Apache Spark, Flink   | Rejected (as Managers). While useful as Service Providers inside the system, they are too complex to serve as the overarching management layer for heterogeneous scripts and Docker containers.                      |

Conclusion: A custom, lightweight "Internal Operations Platform" is required to provide
orchestration capabilities without the operational overhead of Kubernetes.

## Requirements Specification

Based on the analysis, the following requirements are formulated.

### Functional Requirements

- Unified Service Definition: The system must provide a single abstraction layer for defining
  services, regardless of their underlying technology (Docker, Flink, Script, etc.).
- Configuration Management: The system must allow operators to modify service configurations safely
  via a Web UI.
- Code Generation Aspect: The system must translate high-level UI configurations into executable
  service parameters automatically.
- Service Triggering: Operators must be able to start, stop, and restart services via the Control
  Panel.
- Monitoring & Visualization: The system must embed visualization feedback directly into the
  operator interface to reflect service activity.

### Non-Functional Requirements (Quality Attributes)

- Performance (Throughput): The system must support a minimal event throughput of 20,000 events per
  second.
- Latency: The delay for event processing must be under 1 second to meet physical experiment needs.
- Reliability (fault tolerance):
- No Cascade Failure: An outage of the Management Subsystem must not crash the running services
  (Decoupled Control/Data Plane).
- Usability: The interface must be usable by staff with no technical background.
