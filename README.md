# Ray-Gen Framework

A custom AI agent orchestration framework for building agentic workflows from YAML configurations with Intel OpenVINO optimization.

## Overview

Ray-Gen enables developers to create complex AI agent workflows using simple YAML configurations. The framework provides:

- **Agent Definition**: Define AI agents with LLM providers, tools, memory, and guardrails
- **Workflow Orchestration**: Build complex workflows with dependencies and conditional logic
- **Performance Optimization**: 3-4x speedup using Intel OpenVINO on Phi-2 models
- **Multi-tier Memory**: PostgreSQL, Redis, and Qdrant for different storage needs
- **Comprehensive Observability**: OpenTelemetry tracing and Prometheus metrics
- **Production Ready**: Kafka message queues, Airflow DAGs, and REST APIs

## Quick Start

### Installation

```bash
pip install -r requirements.txt
pip install -e .
```

### Basic Usage

1. **Define an Agent** (`agents/researcher.yaml`):
```yaml
agent:
  name: researcher
  description: Research assistant agent
  version: "1.0"
  llm:
    provider: gemini
    model: gemini-pro
    temperature: 0.7
  tools: [web_search, pdf_parser]
  memory:
    type: semantic
    retention_hours: 168
```

2. **Create a Workflow** (`workflows/research_pipeline.yaml`):
```yaml
workflow:
  name: research_pipeline
  description: Multi-step research workflow
  tasks:
    - task_id: gather_info
      agent: researcher
      inputs:
        query: "{{workflow.input.topic}}"
    - task_id: synthesize
      agent: researcher
      depends_on: [gather_info]
      inputs:
        data: "{{gather_info.result}}"
```

3. **Execute via API**:
```python
import requests

response = requests.post("http://localhost:8000/workflows/execute", json={
    "workflow_name": "research_pipeline",
    "inputs": {"topic": "machine learning trends"}
})
```

## Architecture

```
User Input (YAML Config)
    ↓
Agent Registry (Load & Validate)
    ↓
Workflow Orchestrator (Airflow DAG)
    ↓
Message Queue (Kafka Tasks)
    ↓
Agent Execution Engine
    ↓
Memory Systems (PostgreSQL/Redis/Qdrant)
    ↓
REST API (FastAPI)
    ↓
Results & Monitoring
```

## Project Structure

```
ray_gen/
├── agents/          # Agent system components
├── workflows/       # Workflow orchestration
├── providers/       # LLM provider implementations
├── memory/          # Memory system components
├── tools/           # Tool registry and implementations
├── guardrails/      # Safety and validation systems
├── api/             # FastAPI REST interface
└── core/            # Core framework components
    ├── models.py    # Data models
    ├── interfaces.py # Abstract base classes
    ├── config.py    # Configuration management
    ├── logging.py   # Logging infrastructure
    ├── exceptions.py # Exception classes
    └── utils.py     # Utility functions
```

## Development

### Running Tests
```bash
pytest tests/ -v --cov=ray_gen
```

### Code Formatting
```bash
black ray_gen/
flake8 ray_gen/
mypy ray_gen/
```

## License

MIT License - see LICENSE file for details.