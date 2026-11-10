<div align="center">

# 🇮🇳 VyapaarPilot AI

### Autonomous AI Copilot for Retail Intelligence & Business Decision-Making

**From Inventory Management to Intelligent Business Decisions.**

An AI-powered retail intelligence platform that helps small businesses make smarter inventory, supplier, sales, and procurement decisions through autonomous AI workflows and intelligent tool orchestration.

<br/>

<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white"/>
<img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=next.js&logoColor=white"/>
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white"/>
<img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge"/>
<img src="https://img.shields.io/badge/MCP-Model_Context_Protocol-blueviolet?style=for-the-badge"/>

<br/><br/>

<a href="https://github.com/devendrababu9666/Vyaparpiolet-ai">
<img src="https://img.shields.io/github/stars/devendrababu9666/Vyaparpiolet-ai?style=social"/>
</a>

<a href="https://github.com/devendrababu9666/Vyaparpiolet-ai/network/members">
<img src="https://img.shields.io/github/forks/devendrababu9666/Vyaparpiolet-ai?style=social"/>
</a>

</div>

---

## 🚀 Overview

**VyapaarPilot AI** is an AI-powered retail intelligence and decision-support platform designed to help small and medium-sized businesses manage their daily operations and make data-driven business decisions.

Traditional inventory management systems primarily focus on recording transactions, tracking stock, and generating reports. However, business owners still need to manually interpret this information to decide:

- Which products need immediate replenishment?
- Which suppliers offer the best purchasing opportunities?
- How much inventory should be reordered?
- How can procurement decisions stay within budget?
- Which products are experiencing inventory risks?

VyapaarPilot AI addresses these challenges by combining **Generative AI, LangGraph workflow orchestration, Model Context Protocol (MCP), and backend business intelligence**.

Instead of simply displaying business information, the platform introduces an intelligent decision-support layer that processes operational data, evaluates business conditions, and generates actionable recommendations.

### 🎯 Core Vision

Transform conventional retail management into an intelligent, AI-assisted decision-making ecosystem.

---

## ✨ Key Features

### 1. 📊 Intelligent Business Dashboard

Provides a centralized view of important retail operations.

- Inventory overview.
- Sales performance.
- Product availability.
- Supplier information.
- Procurement activities.
- Business operational insights.

### 2. 📦 Smart Inventory Intelligence

Monitors inventory conditions and identifies potential stock-related risks.

- Inventory level monitoring.
- Low-stock identification.
- Inventory risk detection.
- Product availability analysis.
- Replenishment recommendations.

### 3. 🤖 Autonomous AI Decision Intelligence

Uses LangGraph-powered workflows to coordinate multiple stages of business analysis.

The AI workflow evaluates:

- Inventory risks.
- Supplier performance.
- Replenishment requirements.
- Procurement constraints.
- Available purchasing budgets.

The objective is to move beyond static business reports toward structured, actionable recommendations.

### 4. 🔗 MCP-Based Tool Integration

Implements the Model Context Protocol (MCP) to expose business capabilities as structured tools that AI workflows can use.

The project includes four MCP tools:

| MCP Tool | Responsibility |
|---|---|
| Inventory Lookup | Retrieve product inventory information |
| Low-Stock Detection | Identify products requiring replenishment |
| Sales Summary | Retrieve and summarize sales information |
| Supplier Offers | Retrieve available supplier offers |

MCP provides a standardized interface between AI workflows and backend business operations.

### 5. 🔄 LangGraph Workflow Orchestration

Uses LangGraph to coordinate a six-node AI workflow.

The workflow is designed to handle different stages of retail decision-making, including:

- Inventory risk analysis.
- Supplier evaluation.
- Replenishment planning.
- Budget optimization.
- Decision coordination.
- Recommendation generation.

The graph-based architecture supports structured state management and controlled execution across workflow nodes.

### 6. 🏭 Intelligent Supplier Evaluation

Helps evaluate supplier offers using business-relevant information.

- Supplier offer comparison.
- Product availability.
- Supplier pricing.
- Procurement suitability.
- Supplier selection support.

### 7. 💰 Budget-Aware Procurement Optimization

Helps businesses make purchasing decisions while considering budget constraints.

The system evaluates procurement requirements and supports recommendations that balance inventory needs with available purchasing budgets.

### 8. 🔐 Secure Authentication

Implements authentication and session security mechanisms.

- JWT-based authentication.
- HTTP-only cookies.
- CSRF protection.
- Separate SQLite database management.

---

## 🧠 AI Engineering Architecture

One of the main engineering components of VyapaarPilot AI is its combination of LangGraph orchestration and MCP-based business tool integration.

### High-Level System Architecture

```mermaid
flowchart TD

    A[Business Owner / User]

    A --> B[Next.js Frontend]

    B --> C[FastAPI Backend]

    C --> D[Business API Layer]

    D --> E[Business Logic Services]

    E --> F[(SQLite Databases)]

    E --> G[AI Decision Intelligence]

    G --> H[LangGraph Workflow]

    H --> I[Inventory Risk Analysis]

    H --> J[Supplier Evaluation]

    H --> K[Replenishment Planning]

    H --> L[Budget Optimization]

    I --> M[Decision Coordination]
    J --> M
    K --> M
    L --> M

    N[MCP Server / Business Tools] --> O[Inventory Lookup]
    N --> P[Low Stock Detection]
    N --> Q[Sales Summary]
    N --> R[Supplier Offers]

    H <--> N

    M --> S[Business Recommendations]

    S --> B
```

### Architecture Components

| Layer | Technology | Responsibility |
|---|---|---|
| Presentation | Next.js, React, TypeScript | User interface |
| Backend | Python, FastAPI | API and business logic |
| Workflow Orchestration | LangGraph | AI workflow coordination |
| Tool Integration | MCP | Structured business tool access |
| Data Persistence | SQLite | Business data management |
| Authentication | JWT, HTTP-only Cookies, CSRF | Secure access management |

---

## 🔄 LangGraph: Six-Node Decision Workflow

The project implements a six-node LangGraph workflow to coordinate inventory and procurement intelligence.

The workflow follows a structured decision-making approach.

```mermaid
flowchart TD

    A([Start]) --> B[Retrieve Business Context]

    B --> C[Inventory Risk Analysis]

    C --> D[Supplier Evaluation]

    D --> E[Replenishment Planning]

    E --> F[Budget Optimization]

    F --> G[Generate Business Recommendations]

    G --> H([End])
```

### Workflow Responsibilities

| Workflow Stage | Description |
|---|---|
| Business Context | Retrieves relevant operational information |
| Inventory Risk Analysis | Identifies stock-related risks |
| Supplier Evaluation | Evaluates supplier offers |
| Replenishment Planning | Determines inventory replenishment requirements |
| Budget Optimization | Evaluates purchasing decisions against budget constraints |
| Recommendations | Produces structured business recommendations |

The graph-based design separates responsibilities into manageable stages instead of implementing the entire decision-making process in a single LLM interaction.

---

## 🔌 Model Context Protocol (MCP)

MCP acts as the integration layer between AI workflows and backend business capabilities.

Rather than allowing AI components to directly access database operations, business functionality is exposed through structured tools.

### Implemented MCP Tools

```mermaid
flowchart TD

    A[LangGraph AI Workflow]

    A <--> B[MCP Integration Layer]

    B --> C[Inventory Lookup]
    B --> D[Low Stock Detection]
    B --> E[Sales Summary]
    B --> F[Supplier Offers]

    C --> G[(Business Database)]
    D --> G
    E --> G
    F --> G
```

### Why MCP?

- Standardizes communication between AI applications and business tools.
- Separates AI reasoning from business operations.
- Improves modularity and maintainability.
- Makes business capabilities reusable.
- Provides a foundation for extending the platform with additional tools.

---

## 🛠️ Technology Stack

### Backend Engineering

| Technology | Purpose |
|---|---|
| Python | Core application development |
| FastAPI | REST API development |
| SQLite | Relational data persistence |
| Pydantic | Data validation |
| JWT | Authentication |

### Generative AI & Agentic AI

| Technology | Purpose |
|---|---|
| LangGraph | Stateful AI workflow orchestration |
| MCP | AI-to-tool communication |
| LLM Integration | Intelligent business decision support |
| Prompt Engineering | Structured AI interactions |
| Tool Calling | Accessing business capabilities |

### Frontend Engineering

| Technology | Purpose |
|---|---|
| Next.js | Frontend framework |
| React | Component-based UI |
| TypeScript | Type-safe development |

### Security

- JWT authentication.
- HTTP-only cookies.
- CSRF protection.
- Database separation.

---

## 📁 Project Architecture

The application follows a modular full-stack architecture.

```text
Vyaparpiolet-ai/
│
├── backend/
│   │
│   └── app/
│       │
│       ├── api/
│       │   └── routes/
│       │
│       ├── database/
│       │
│       ├── models/
│       │
│       ├── schemas/
│       │
│       ├── services/
│       │
│       ├── workflows/
│       │
│       ├── mcp/
│       │
│       └── repositories/
│
├── frontend/
│   │
│   ├── src/
│   │
│   ├── components/
│   │
│   ├── app/
│   │
│   └── package.json
│
├── README.md
└── .gitignore
```

*This is a conceptual representation of the application architecture. Refer to the repository for the exact directory and file names.*

---

## 📊 Demo Dataset

The project currently uses a sample business dataset to demonstrate retail intelligence workflows.

| Entity | Records |
|---|---:|
| Products | 6 |
| Suppliers | 3 |
| Supplier Offers | 12 |
| Sales Records | 42 |

These records provide sample operational data for demonstrating inventory analysis, supplier evaluation, sales summaries, and procurement recommendations.

---

## ⚙️ Getting Started

### Prerequisites

Install the following tools:

- Python 3.10+
- Node.js 18+
- npm
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/devendrababu9666/Vyaparpiolet-ai.git

cd Vyaparpiolet-ai
```

### 2. Backend Configuration

Navigate to the backend directory:

```bash
cd backend
```

Create and activate a virtual environment:

**Windows**

```bash
python -m venv venv

venv\Scripts\activate
```

**Linux / macOS**

```bash
python -m venv venv

source venv/bin/activate
```

Install the backend dependencies using the project's dependency file:

```bash
pip install -r requirements.txt
```

Configure the environment variables required by the backend.

Start the FastAPI application using its configured entry point.

### 3. Frontend Configuration

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

### 4. Access the Application

Once the backend and frontend are running, access the application through the configured frontend development URL.

FastAPI documentation is generally available through:

```text
http://localhost:8000/docs
```

---

## 🔐 Security Considerations

Security is an important component of business management applications.

VyapaarPilot AI incorporates:

- JWT-based authentication.
- HTTP-only cookie-based session handling.
- CSRF protection.
- Separated database management.
- Controlled backend API access.

For production deployment, additional considerations include secure secret management, HTTPS enforcement, database backups, access controls, and audit logging.

---

## 🚀 Future Enhancements

Potential improvements to extend the platform:

- [ ] Advanced RAG-based business knowledge retrieval.
- [ ] Multi-agent AI architecture.
- [ ] Conversational business intelligence assistant.
- [ ] Predictive demand forecasting.
- [ ] Dynamic inventory optimization.
- [ ] Advanced supplier performance analytics.
- [ ] Automated purchase order generation.
- [ ] Real-time inventory notifications.
- [ ] Human-in-the-loop approval workflows.
- [ ] LLM evaluation and observability.
- [ ] Responsible AI and decision transparency.
- [ ] Cloud deployment and scalable database infrastructure.

---

## 🌟 What Makes VyapaarPilot AI Different?

| Traditional Inventory Systems | VyapaarPilot AI |
|---|---|
| Manual inventory monitoring | AI-assisted inventory risk analysis |
| Basic supplier records | Intelligent supplier evaluation |
| Manual replenishment decisions | Workflow-driven replenishment planning |
| Static business reports | Decision-oriented business intelligence |
| Limited integration | MCP-based business tool integration |
| Independent business operations | LangGraph-orchestrated decision workflows |
| Manual budget planning | Budget-aware procurement optimization |

---

## 👨‍💻 Author

<div align="center">

### Devendra Babu Pesarlanka

**AI/ML Engineer | Generative AI | Agentic AI | Backend Development**

Passionate about building intelligent applications using Generative AI, Large Language Models, AI agents, workflow orchestration, and modern backend technologies.

<br/>

<a href="https://github.com/devendrababu9666">
<img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/>
</a>

<a href="https://www.linkedin.com/in/pesarlanka-devendrababu/">
<img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
</a>

</div>

---

<div align="center">

### Built with ❤️ for Smarter Retail Businesses.

**VyapaarPilot AI — Turning Business Data into Intelligent Decisions.**

⭐ If you find this project interesting, consider starring the repository!

</div>
