## Architectural Philosophy: The Decoupled Model

To satisfy the constraint that a management outage must not cause a cascade service crash, the
system adopts a strict Segregated Control and Data Plane architecture.

- The Control Plane (Management): Responsible for configuration, state storage, and issuing
  triggers. It is "out-of-band," meaning it does not sit in the data processing path.
- The Data Plane (Execution): Responsible for the actual processing of 20K+ events/sec. It operates
  independently of the Control Plane once initialized.

This architectural separation fortifies system resilience, ensuring that significant computational
loads or network congestion in the Data Plane do not degrade the Management UI's responsiveness,
while conversely guaranteeing that a UI failure will not interrupt physics experiments.

## System Decomposition (C4 Container View)

The system is divided into four logical components.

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

## The "Service Provider" Abstraction Pattern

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

## Data Flow Architecture

The data flow is bifurcated to optimize for latency:

1.  Cold Path (Configuration): Operator → UI → Controller → Service Provider.

- Characteristics: Low frequency, high consistency, high reliability.

2.  Hot Path (Telemetry & Events): Service → Event Streaming → Visualization.

- Characteristics: High frequency (20K/sec), low latency (<1s).
- Note: The Controller is completely bypassed in the hot path to prevent bottlenecks.

## Reliability Strategy: The "Hot-Detach"

To satisfy the requirement that management outages must not stop services:

- Design: The Service Provider launches processes such that they are detached from the Controller's
  process tree.
- Outcome: If the Controller crashes or is restarted for updates, the PID (Process ID) of the
  running physical experiment service remains active. Upon restart, the Controller "readopts" the
  running services by querying the Service Provider for current state.
