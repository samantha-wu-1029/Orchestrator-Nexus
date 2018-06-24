# Orchestrator-Nexus

A framework for coordinating autonomous agents, managing complex workflow pipelines, and monitoring operational performance and costs across distributed systems.

## 🌟 Description

Orchestrator-Nexus is a comprehensive framework designed to manage the lifecycle of autonomous agents and their associated tasks. It provides the necessary infrastructure to define, execute, and monitor multi-step workflows (pipelines), handle inter-agent communication via an event bus, and track critical operational metrics, including resource utilization and cost management.

The system is built around modular components that enable flexible coordination of intelligent agents, providing a centralized point for task execution, state persistence, and behavioral health monitoring.

## ✨ Features

*   **Autonomous Agent Coordination:** Facilitates the orchestration of multiple autonomous agents, allowing them to work together to achieve complex goals.
*   **Workflow Pipeline Management:** Defines and manages end-to-end workflow pipelines, ensuring sequential or parallel execution of tasks.
*   **Event-Driven Communication:** Utilizes an internal event bus (`buddy_event_bus`) for robust, asynchronous communication between agents and components.
*   **Operational Monitoring:** Provides real-time monitoring capabilities for operational performance, throughput benchmarks, and cost tracking.
*   **Cost and Performance Tracking:** Dedicated modules for monitoring operational costs and tracking behavioral health metrics of the agents.
*   **Tool and Skill Integration:** Supports the integration of external tools and skill validations, allowing agents to perform complex actions and research.
*   **State Persistence:** Manages the persistent storage of agent states and operational data via token persistence.

## 🏗️ Architecture Overview

Orchestrator-Nexus is structured into core modules that handle specific aspects of coordination and monitoring:

*   **Orchestration Core (`orbit_engine.py`, `coordinator.py`):** The central logic responsible for executing workflow pipelines and coordinating agent activities.
*   **Agent Management (`agent_runner.py`, `langserve_agent.py`):** Handles the execution and interaction logic for individual agents.
*   **Communication Layer (`event_bus.py`, `buddy_event_bus.py`):** Manages asynchronous messaging and event distribution among system components.
*   **Monitoring and Costing (`cost_monitor.py`, `behavioral_health_monitor.py`, `throughput_benchmark.py`):** Tracks performance, health, and financial metrics of the executed workflows.
*   **Persistence Layer (`token_persistence.py`):** Manages the state and persistent storage of agent and pipeline data.
*   **Utility and Adapters (`mcp_tool_adapter.py`, `lm_head_helpers.py`):** Provides utility functions for interacting with external tools and LLM operations.

## 🚀 Setup and Installation

### Prerequisites

*   Python 3.x

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/samantha-wu-1029/Orchestrator-Nexus.git
    cd Orchestrator-Nexus
    ```

2.  **Install dependencies:**
    Ensure you have a `requirements.txt` file (or equivalent) for system dependencies. Install required packages:
    ```bash
    pip install -r requirements.txt
    ```

3.  **Configuration:**
    Configure the system using the provided configuration files. The system relies on configuration loaded via `config_loader.py`.

    *Example Configuration File:* `config.py`

### Running the System

The framework can be initialized and executed via the main coordination module, allowing the orchestrator to manage the defined pipelines and agent execution:

```bash
python src/coordinator.py
```

For detailed testing and validation, utilize the included test suite:

```bash
pytest tests/
```