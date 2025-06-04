# Synergy-AI: Autonomous Business Intelligence Orchestrator

[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg?style=flat-square&logo=python&logoColor=white)](https://www.python.org/downloads/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-009688.svg?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)
[![Architectural Pattern: Multi-Agent](https://img.shields.io/badge/Architecture-Multi--Agent-orange.svg?style=flat-square)](https://github.com/jamarius-fortson/Synergy-AI-Agent)

**Synergy-AI** is a production-grade, multi-agent orchestration engine designed to synthesize complex business conversations into high-fidelity actionable intelligence. By leveraging a sophisticated **Planner-Executor-Synthesizer** pattern, Synergy-AI autonomously routes unstructured transcripts to specialized agents for deep analysis, sales qualification (MEDDIC/BANT), and automated workflow generation.

---

## 🚀 Key Value Propositions

- **Autonomous Orchestration**: Zero-touch task routing based on natural language intent.
- **Deep Intelligence Synthesis**: Beyond simple transcription—extracts strategic outcomes, sentiment analysis, and ROI-driven automation opportunities.
- **Proprietary Frameworks**: Native support for **MEDDIC**, **BANT**, and **C-Suite Executive Summarization**.
- **Model Agnostic**: Unified client architecture supporting **Claude 3.5 Sonnet**, **GPT-4o**, and **DeepSeek-V3**.
- **Enterprise Ready**: Strict JSON schema outputs for seamless downstream integration with Salesforce, HubSpot, or internal data lakes.

---

## 🏗️ System Architecture

Synergy-AI operates on a hierarchical meta-intelligence layer that ensures cross-functional coherence across distributed agents.

```mermaid
graph TD
    A[Unstructured Input] --> B{Meta-Orchestrator}
    B -->|Intent Analysis| C[Planning Layer]
    C --> D[Parallel Execution]
    
    subgraph Execution_Layer [Agentic Cluster]
    D --> E[Intelligence Agent]
    D --> F[Sales Context Agent]
    D --> G[Workflow Automation Agent]
    end
    
    E --> H[Synthesis Layer]
    F --> H
    G --> H
    
    H --> I[Structured JSON Artifacts]
    H --> J[Executive Business Brief]

    style B fill:#2d3436,stroke:#00b894,color:#fff
    style C fill:#2d3436,stroke:#0984e3,color:#fff
    style H fill:#2d3436,stroke:#6c5ce7,color:#fff
```

---

## 🛠️ Tech Stack

- **Kernel**: Python 3.10+
- **API Framework**: FastAPI
- **LLM Connectivity**: LangChain-inspired LLM Client (Agnostic)
- **Data Validation**: Pydantic v2
- **Orchestration**: Custom Native Planner-Synthesizer Pattern

---

## 📦 Project Structure

```text
synergy-ai/
├── src/
│   ├── agents/          # Specialized agent implementations
│   ├── core/            # LLM clients, shared prompts & configs
│   ├── orchestrator/    # Central routing & synthesis logic
│   ├── api.py           # FastAPI entry point
│   └── main.py          # CLI entry point
├── data/
│   └── outputs/         # Generated JSON intelligence artifacts
├── logs/                # System and API audit logs
├── tests/               # Unit and integration test suites
├── public/              # Frontend assets / Web dashboard
└── requirements.txt     # Dependency manifest
```

---

## ⚡ Quick Start

### 1. Environment Setup

```bash
# Clone the repository
git clone https://github.com/jamarius-fortson/Synergy-AI-Agent.git
cd Synergy-AI

# Install dependencies
pip install -r requirements.txt

# Configure environment variables
cp .env.example .env  # Add your API keys
```

### 2. Execution via CLI

Run the orchestrator with any business request:

```bash
python src/main.py \
  --request "Perform deep sales analysis on this transcript and extract MEDDIC metrics" \
  --file ./path/to/transcript.txt \
  --provider anthropic
```

### 3. API Deployment

Spin up the REST interface for integration:

```bash
python src/api.py
```
*Endpoint available at `http://localhost:8005/api/process`*

---

## 📊 Sample Intelligence Output

Synergy-AI generates strict schema-compliant JSON:

```json
{
  "synthetic_health_score": 92,
  "meddic_metrics": {
    "economic_buyer": "Confirmed: Marcus Thorne (COO)",
    "decision_criteria": "TCO reduction, API parity, SOC2 compliance",
    "identify_pain": "Legacy system latency causing 12% churn"
  },
  "automation_candidates": [
    {
      "task": "Daily CRM synchronization",
      "roi_projection": "4.5 hrs/week saved per AE"
    }
  ]
}
```

---

## 🤝 Contributing

Contributions are welcome! Please see our [Technical Design Document](docs/design.md) for architectural guidelines.

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.

<p align="center">
  Built with obsession by <b>Synergy-AI Team</b>
</p>
