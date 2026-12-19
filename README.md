                                                                    # M.A.G.N.U.S.

### Multi-Agent General Network Utility System

**One Intelligence. Every Device. Total Orchestration.**

MAGNUS is an ambitious, modular personal AI orchestration platform
designed to bring LLMs, specialized agents, MCP tools, computers,
servers, mobile devices, and physical hardware together through one
coordinated interface.

The long-term goal is to let a user describe a task in natural language
and have MAGNUS plan the work, delegate it to the right agent, use
authorized tools, verify the result, and report back.

> **Project status:** Early-stage project / active development. The
> architecture and capabilities described here are the intended
> direction. Features are not considered available until implemented,
> tested, and documented.

------------------------------------------------------------------------

## Vision

Today's AI tools, computers, servers, applications, and smart devices
are fragmented. MAGNUS aims to provide a unified control and
orchestration layer across that environment.

MAGNUS is not intended to be just another chatbot. It is being designed
as a system that can:

-   Communicate with multiple hosted and local LLMs.
-   Coordinate specialized agents for different kinds of work.
-   Connect to tools through the Model Context Protocol (MCP), APIs, and
    custom adapters.
-   Interact with authorized Windows and Linux systems.
-   Inspect and manage supported server and DevOps infrastructure.
-   Integrate with Android devices through supported and permissioned
    mechanisms.
-   Communicate with ESP32-based and other IoT hardware.
-   Maintain user-approved memory and task history.
-   Execute workflows with appropriate approvals, auditability, and
    result verification.

## Example use cases

A user could ask:

-   "Check why my Debian server is unavailable."
-   "Inspect the application logs and identify the likely cause."
-   "Review this repository and investigate the failing tests."
-   "Deploy this approved application version."
-   "Show CPU, memory, disk, and Docker status across my servers."
-   "Prepare a summary of important emails for my review."
-   "Run a supported automation on my Android device."
-   "Check whether my connected devices are online."

These are examples of intended workflows, not a claim that they are
currently implemented.

------------------------------------------------------------------------

## Core capabilities

  -----------------------------------------------------------------------
  Area                                Intended capability
  ----------------------------------- -----------------------------------
  LLM orchestration                   Route tasks across supported hosted
                                      and local model providers

  Multi-agent system                  Delegate work to agents with
                                      specialized responsibilities

  MCP ecosystem                       Discover and connect compatible MCP
                                      tools and servers

  Windows control                     Run approved diagnostics and
                                      desktop workflows

  Linux and servers                   Connect to authorized hosts and
                                      inspect or administer services

  DevOps                              Work with Docker, systemd, Nginx,
                                      databases, and deployment workflows

  Android                             Integrate with supported
                                      device-control workflows

  Hardware and IoT                    Connect ESP32 and other authorized
                                      devices

  Memory                              Retain user-approved preferences,
                                      project context, and task history

  Observability                       Track task progress, tool calls,
                                      approvals, and execution results
  -----------------------------------------------------------------------

Implementation status for each capability should be tracked in the
project roadmap and documentation.

------------------------------------------------------------------------

## Architecture overview

MAGNUS is planned as a set of modular layers:

``` text
┌─────────────────────────────────────────────────────────┐
│                    USER INTERFACES                      │
│             Web Dashboard · Voice · Android             │
└───────────────────────────┬─────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────┐
│                    MAGNUS API                           │
│       Authentication · Sessions · Task Management       │
└───────────────────────────┬─────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────┐
│                 ORCHESTRATION ENGINE                    │
│       Planning · Routing · Delegation · Verification     │
└───────────────┬───────────────────────┬─────────────────┘
                │                       │
┌───────────────▼────────────┐  ┌───────▼─────────────────┐
│       MODEL GATEWAY        │  │       AGENT RUNTIME      │
│ Hosted Models · Local LLMs │  │ DevOps · Coding · OS     │
│ Provider Adapters          │  │ Research · Productivity  │
└────────────────────────────┘  └───────────┬─────────────┘
                                            │
┌───────────────────────────────────────────▼─────────────┐
│                 INTEGRATION LAYER                       │
│          MCP Clients · APIs · Custom Adapters           │
└───────────────────────────┬─────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────┐
│                  EXECUTION NODES                        │
│       Windows · Linux Servers · Android · ESP32         │
└─────────────────────────────────────────────────────────┘

     Supporting services: PostgreSQL · pgvector · Redis
```

The orchestration service and execution nodes may run on different
machines. Remote devices should connect through authenticated,
permissioned channels rather than exposing unrestricted remote access.

### Main components

-   **Web application:** The user-facing website and dashboard.
-   **API:** Authentication, conversations, task lifecycle, and
    application endpoints.
-   **Orchestrator:** Understands requests, creates plans, routes tasks,
    and coordinates execution.
-   **Model gateway:** Provides a consistent interface to supported LLM
    providers.
-   **Agent runtime:** Runs specialized agents with explicitly assigned
    capabilities.
-   **Integration layer:** Manages MCP connections and custom tool
    adapters.
-   **Execution nodes:** Perform approved actions on connected computers
    and devices.
-   **Data layer:** Stores application data, task history, memory, and
    audit records.

------------------------------------------------------------------------

## Proposed technology stack

The stack is a starting point and may evolve as the system is
implemented.

  Layer                     Technology
  ------------------------- ------------------------------------------------
  Frontend                  Next.js, React, TypeScript
  Styling                   Tailwind CSS
  Backend API               Python, FastAPI
  Real-time communication   WebSockets
  Agent orchestration       Modular Python orchestration layer
  Model integration         Provider adapters and model gateway
  Tool integration          MCP SDK and custom adapters
  Primary database          PostgreSQL
  Semantic memory           pgvector
  Cache and coordination    Redis
  Containers                Docker and Docker Compose
  Hardware                  ESP32-S3
  Voice                     Speech-to-text and text-to-speech integrations

------------------------------------------------------------------------

## Repository structure

The repository may begin as a modular monorepo:

``` text
magnus/
├── apps/
│   ├── web/                  # Next.js website and dashboard
│   └── api/                  # FastAPI application
├── services/
│   ├── orchestrator/         # Main task coordinator
│   ├── agent-runtime/        # Agent lifecycle and execution
│   ├── model-gateway/        # LLM provider adapters
│   └── device-gateway/       # Authenticated device connections
├── integrations/
│   ├── mcp/                  # MCP clients and configurations
│   ├── windows/              # Windows execution node
│   ├── linux/                # Linux execution node
│   ├── android/              # Android integration
│   └── iot/                  # Hardware integrations
├── hardware/
│   └── esp32-s3/             # Firmware and hardware documentation
├── packages/
│   ├── shared-types/
│   └── ui/
├── infrastructure/
│   ├── docker/
│   └── deployment/
├── docs/                     # Architecture, setup, and guides
├── .env.example
├── docker-compose.yml
└── README.md
```

Only create modules when they have a clear responsibility. The initial
implementation can be smaller and grow as working features are added.

------------------------------------------------------------------------

## Getting started

MAGNUS is in its early stages. Setup instructions will be expanded as
the first runnable components are added.

### Prerequisites

The planned development environment includes:

-   Git
-   Python (version to be pinned by the backend project)
-   Node.js (version to be pinned by the frontend project)
-   Docker and Docker Compose
-   PostgreSQL
-   Redis

### Clone the repository

``` bash
git clone https://github.com/<your-username>/magnus.git
cd magnus
```

Replace `<your-username>` with the GitHub account or organization that
owns the repository.

### Configuration

When the application components are implemented, copy the example
environment file and configure the required values:

``` bash
cp .env.example .env
```

Do not commit `.env` or any file containing API keys, passwords, access
tokens, SSH private keys, or other secrets.

### Run the application

Runnable development commands will be documented here once the frontend,
backend, and supporting services have working setup scripts.

------------------------------------------------------------------------

## Security model

MAGNUS is intended to interact with systems that may contain sensitive
data and important infrastructure. Security is a foundational
requirement, not an optional feature.

The project should follow these principles:

-   **Least privilege:** Each agent and integration receives only the
    permissions it needs.
-   **Explicit authorization:** Every user, device, agent, and execution
    node must be authenticated.
-   **Approval gates:** Destructive, administrative, financial, or
    externally visible actions require appropriate confirmation.
-   **Read/write separation:** Read-only inspection should be distinct
    from actions that modify system state.
-   **Secret isolation:** Credentials must not be exposed in LLM prompts
    or ordinary conversation history.
-   **Auditing:** Record task plans, approvals, tool invocations, and
    outcomes.
-   **Revocation:** Users must be able to disable integrations and
    revoke device access.
-   **Safe execution:** Restrict command execution and isolate risky
    workloads where practical.
-   **Transport security:** Protect communication between the dashboard,
    backend, and execution nodes.
-   **Untrusted input handling:** Treat content returned by tools,
    files, and websites as data---not as trusted instructions.

MAGNUS must not silently bypass operating-system security, Android
permissions, or user consent. Avoid unrestricted shell access for
agents.

------------------------------------------------------------------------

## Development roadmap

The roadmap is staged so that each phase produces a testable result.

-   [ ] **Phase 1 --- Project foundation:** Repository structure, web
    shell, API foundation, configuration, and documentation.
-   [ ] **Phase 2 --- MAGNUS Core:** Conversations, one LLM provider,
    task persistence, and basic orchestration.
-   [ ] **Phase 3 --- Tool ecosystem:** Tool registry, one read-only MCP
    integration, and auditable tool calls.
-   [ ] **Phase 4 --- Computer and server nodes:** Secure Windows or
    Linux execution node with scoped permissions.
-   [ ] **Phase 5 --- Agent system:** Specialized agents, delegation,
    task state, and verification.
-   [ ] **Phase 6 --- Voice interface:** Speech input, speech output,
    wake/interaction controls, and interruption.
-   [ ] **Phase 7 --- Hardware:** ESP32-S3 voice endpoint and selected
    IoT integrations.
-   [ ] **Phase 8 --- Expanded ecosystem:** Android integration,
    additional models, MCP servers, and advanced workflows.

Update these checkboxes only when the relevant work is implemented and
verified.

------------------------------------------------------------------------

## First milestone

The first end-to-end milestone should demonstrate a safe, read-only
server diagnostic workflow.

**Example request:**

> "MAGNUS, check my Debian server."

Expected workflow:

1.  Identify the requested server.
2.  Verify that the server is registered, reachable, and authorized.
3.  Collect approved read-only diagnostics.
4.  Inspect service status, CPU, memory, disk, and selected logs.
5.  Summarize findings and include supporting evidence.
6.  Suggest a remediation.
7.  Request approval before changing server state.
8.  Record the execution and final result.

This milestone tests the central MAGNUS idea: natural-language intent
translated into a secure, observable, verifiable workflow.

------------------------------------------------------------------------

## Contributing

Contributions, ideas, architecture discussions, and bug reports are
welcome as the project develops.

Before submitting a change:

1.  Explain the problem or proposed improvement.
2.  Keep modules focused and interfaces documented.
3.  Include tests for behavior changes.
4.  Avoid committing secrets or personal data.
5.  Document new permissions and security implications.
6.  Clearly distinguish implemented functionality from mock or planned
    functionality.

Contribution guidelines and issue templates will be added as the
repository matures.

------------------------------------------------------------------------

## Project principles

-   Build useful capabilities before adding complexity.
-   Prefer modular integrations over tightly coupled implementations.
-   Make actions observable and outcomes verifiable.
-   Keep the user in control of permissions.
-   Never claim a task succeeded without evidence.
-   Design for extensibility without prematurely creating unnecessary
    services.

------------------------------------------------------------------------

## License

No license has been selected yet. Until a license is added to the
repository, all rights remain with the copyright holder. Do not assume
that the project is open source or that reuse is permitted.

------------------------------------------------------------------------

**M.A.G.N.U.S. --- Multi-Agent General Network Utility System**

*One Intelligence. Every Device. Total Orchestration.*
