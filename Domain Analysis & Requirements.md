## Operational Context & Problem Statement

### The VEPP-2000 Operational Environment

The target environment is the VEPP-2000 collider's on-premise computing infrastructure, which is
used for data acquisition, processing and monitoring. The current operational model is defined by
"desktop self-service" practices, where services are managed manually through disparate scripts and
custom user interfaces.

This model is considered unreliable and presents several significant risks that hinder operational
efficiency and scalability:

1.  **High Operational Fragility**: The absence of a centralized management layer results in an
    opaque and fragile system. It is difficult to determine service status, leading to unpredictable
    behavior.
2.  **High Barrier to Entry & Development Overhead**:
    - **For Operators**: The system is difficult for non-technical staff (physicists) to operate and
      troubleshoot due to complex, non-standard procedures.
    - **For Developers**: The lack of a unified framework forces developers to repeatedly implement
      boilerplate for configuration, communication, and visualization for each new service.
3.  **Tight Coupling and Lack of Standardization**: Services are developed with unique and
    inconsistent configuration methods and data formats. This tight coupling between services
    creates a high risk of cascade failures when a single service is updated.
4.  **Tethered Execution and Visualization**: The compute logic and its corresponding user interface
    are often bundled together. This forces operators to run the entire compute environment on their
    local desktops simply to visualize results, creating an unnecessary dependency and resource
    burden.

### The Constraints

The solution is bounded by the following strict technical and organizational constraints:

#### Technical Constraints

- **Deployment Environment:** The system is restricted to on-premise deployment. Managed cloud
  environments are prohibited, with the sole exception of version control systems.
- **Scalability:** While designed to run on a cluster, the system cannot assume the availability of
  a high-power compute cluster.
- **Software Licensing:** All components must use software available under a public license.
- **Resource Unavailability:** The system must be designed to accommodate the unavailability of
  specific public resources.

#### Organizational Constraints

- **Maintenance:** The system architecture must allow for maintenance by a small team of one to two
  engineers.
- **User Profile:** The target operators are non-technical staff. The system must be designed for
  usability and facilitate a gradual transition from existing workflows.

## Analysis of Existing Solutions (Why "Build" vs "Buy"?)

Standard industrial orchestration and monitoring systems were analyzed against the project
constraints. The analysis concludes that existing solutions are either "too heavy" or "too
primitive".

| Solution Class          | Examples              | Analysis vs. VEPP-2000 Constraints                                                                                                                                         |
| ----------------------- | --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Container Orchestration | Kubernetes, Nomad     | Rejected. Requires a dedicated DevOps team to maintain the control plane, violating the "small infrastructure team" constraint. High resource overhead.                    |
| Batch Workflow Managers | Apache Airflow, Luigi | Rejected. Designed for batch processing, not real-time event streaming. Introduces operational complexities for small team.                                                |
| Systemd / Supervisor    | Systemd, Supervisord  | Rejected. Provides process control but lacks a Unified Configuration UI for non-technical users. Lacks integrated visualization and distributed trigger capabilities.      |
| Big Data Frameworks     | Apache Spark, Flink   | Rejected (as Managers). While useful as Service Providers inside the system, they are too complex to serve as the overarching management layer for heterogeneous services. |

Conclusion: A custom, lightweight "Internal Operations Platform" is required to provide
orchestration capabilities without the operational overhead.

## Requirements Specification

Based on the analysis, the following requirements are formulated.

### Functional Requirements

- Unified Service Definition: The system must provide a single abstraction layer for defining
  services, regardless of their underlying technology (Docker, Flink, Script, etc.).
- Configuration Management: The system must allow operators to modify service configurations safely
  via a Web UI. At the same time, configurations must be easily accessible from outside Web UI.
- Consistent Configuration and Data Formats: services must share single communication platform and
  follow shared serialization formats.
- Service Triggering: Operators must be able to start, stop, and restart services via the Web UI.
- Monitoring & Visualization: The system must embed visualization feedback directly into the
  operator interface to reflect service activity.

### Non-Functional Requirements (Quality Attributes)

- Performance (Throughput): The system must support a minimal event throughput of 20,000 events per
  second.
- Latency: The system must be able to operate with the delay for event processing under 1 second to
  meet physical experiment needs.
- Reliability (fault tolerance):
  - No Cascade Failure: An outage of the Management Subsystem must not crash the running services
    (Decoupled Control/Data Plane).
  - Usability: The interface must be usable by staff with no technical background.
