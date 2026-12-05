# Astra-Buddy-AI-Powered-HR-Legal-Operations-Assistant
# Astra Buddy — AI-Powered HR & Legal Operations Assistant

An AI-powered virtual assistant designed to support HR and legal operations through intelligent document retrieval, conversational AI, workflow automation, and security guardrails.

Built using **Langflow, Google Gemini, DataStax Astra DB, and Composio**, Astra Buddy combines Retrieval-Augmented Generation (RAG) with AI Agent capabilities to help employees and HR administrators access organizational knowledge and streamline administrative tasks.

> **Project Context:** Academic / prototype project using PT Astra Digital Nusantara as a fictional organizational case study. This is not an official product or system developed by Astra.

---

## Overview

Astra Buddy is designed to serve as an intelligent assistant for employee onboarding, internal policy consultation, HR documentation, and administrative operations.

Instead of relying solely on general-purpose LLM responses, the system retrieves relevant information from an internal knowledge base before generating answers.

It also integrates external tools to support administrative workflows, including meeting documentation, email drafting, and calendar scheduling.

## Key Features

- **Retrieval-Augmented Generation (RAG)**  
  Retrieves relevant information from internal SOP, HR policies, legal documentation, and employee FAQs using semantic vector search.

- **AI Agent & Tool Integration**  
  Uses an AI Agent to interact with external tools for administrative tasks and information retrieval.

- **Role-Based Access Routing**  
  Implements separate response paths for general employees and HR/Admin users through an access-code-based routing mechanism.

- **Security Guardrails**  
  Includes validation mechanisms for jailbreak attempts, prompt injection, offensive content, malicious code, and potential credential exposure.

- **Google Workspace Automation**  
  Integrates Gmail, Google Docs, and Google Calendar through Composio.

- **External Information Retrieval**  
  Uses DuckDuckGo Search to retrieve external information when needed.

- **Human-in-the-Loop (HITL)**  
  Provides an approval/rejection interaction for certain Google Workspace-related workflows.

## System Architecture

The system consists of two main workflows:

### 1. Document Ingestion Pipeline

Internal knowledge documents are processed and stored in a vector database for semantic retrieval.

1. Read internal knowledge documents.
2. Split documents into smaller text chunks.
3. Generate vector embeddings using Google Gemini.
4. Store embeddings in DataStax Astra DB.

**Configuration:**
- Embedding Model: `gemini-embedding-001`
- Vector Dimensions: `3072`
- Chunk Size: `1000`
- Chunk Overlap: `200`
- Vector Search: Similarity Search
- Top-K Retrieval: `4`

### 2. Conversational Runtime Pipeline

When a user submits a question:

1. Chat Input receives the user's message.
2. HR Router checks for the designated access code.
3. Astra DB retrieves relevant knowledge.
4. Retrieved context is combined with conversation history.
5. Guardrails validate the input.
6. Google Gemini processes the request through the Astra Buddy Agent.
7. The Agent can invoke connected tools when necessary.
8. Google Workspace-related responses are routed through the Human Input component.
9. The final response is returned to the user.

## Technology Stack

| Technology | Purpose |
|---|---|
| Langflow | Visual AI workflow orchestration |
| Google Gemini | LLM and embedding generation |
| DataStax Astra DB | Vector database |
| RAG | Knowledge retrieval and grounded responses |
| Composio | External tool integrations |
| DuckDuckGo Search | External information retrieval |
| Model Context Protocol (MCP) | Integration between IBM Bob and Langflow |
| IBM Bob | Conversational interface / MCP Client |
| Python REPL | Python-based tool execution |

## Knowledge Base

The system uses five internal knowledge documents:

| Document | Description |
|---|---|
| SOP Onboarding & Daily Operations | Employee onboarding procedures and daily operational guidelines |
| Contract Policies & Worker Legal Protection | Employment contract policies and legal protection information |
| Tools, Systems & Official Forms | Internal tools, system guidelines, and official form references |
| Data Confidentiality & Access Guardrails | Data classification, confidentiality, and access control guidelines |
| Employee FAQ | Frequently asked questions for new and existing employees |

## Security & Access Control

Astra Buddy implements multiple security layers:

- Input validation through Guardrails.
- Access routing for general employees and HR/Admin.
- Restrictions on confidential employee information.
- Protection against prompt injection and jailbreak attempts.
- Credential and sensitive-information handling guidelines.
- Limited external tool permissions.
- Human approval/rejection interaction for selected workflows.

**HR/Admin Routing:** The current flow uses the case-sensitive access code `HR123` to activate the HR/Admin response path.

Note: This is a prototype access-routing mechanism, not a production-grade identity authentication system.

## External Integrations

The AI Agent is configured with the following tools:

| Integration | Supported Actions |
|---|---|
| Gmail | Create drafts, list drafts, and send emails |
| Google Docs | Create documents |
| Google Calendar | Create calendar events |
| DuckDuckGo | Search and retrieve external information |
| Calculator | Evaluate mathematical expressions |
| Python REPL | Execute Python code |

Selected Google Workspace-related workflows include a Human Input component for approval or rejection.

## Example Use Cases

1. **Employee Onboarding** — Answer questions about onboarding procedures, workplace policies, and employee guidelines.
2. **HR Policy Consultation** — Retrieve relevant information from internal HR and legal documents.
3. **Document Assistance** — Provide references to official forms and internal documentation.
4. **Meeting Documentation** — Generate meeting summaries and action items using Google Docs.
5. **Administrative Automation** — Assist with email and calendar-related tasks.
6. **Security-Aware Responses** — Detect suspicious inputs and restrict access to sensitive information.

## Getting Started

### Prerequisites

- Python 3.10–3.13
- Langflow 1.12.x (tested with 1.12.4)
- `uv` / `uvx` for the MCP proxy setup
- Google AI Studio API Key
- DataStax Astra DB account
- Composio account
- Google Workspace account for OAuth integrations
- IBM Bob with MCP support

### Installation

Install Langflow:

```bash
uv pip install langflow
```

Start the Langflow server:

```bash
uv run langflow run --port 7860
```

Open:

```text
http://localhost:7860
```

### Configuration

Configure the following environment variables through Langflow Global Variables or a local `.env` file:

```env
LANGFLOW_PORT=7860

ASTRA_DB_APPLICATION_TOKEN=your_astra_token
ASTRA_DB_API_ENDPOINT=your_astra_endpoint
COLLECTION_NAME=onboarding_legal_3072

GEMINI_API_KEY=your_gemini_api_key
COMPOSIO_API_KEY=your_composio_api_key
```

Never commit actual API keys, credentials, or OAuth tokens to the repository.

### Import the Flow

1. Open Langflow.
2. Select **Import Flow**.
3. Import the exported Astra Buddy flow JSON from the `langflow/` directory.
4. Configure the required API credentials.
5. Authorize Gmail, Google Docs, and Google Calendar integrations.
6. Run the document ingestion pipeline to populate Astra DB.
7. Test the conversational flow through Langflow Playground.

### MCP Integration

The flow can be exposed as an MCP tool through Langflow's MCP Server interface.

The integration allows IBM Bob to discover and invoke the Astra Buddy flow as an external tool.

Use the MCP configuration generated directly from your Langflow project because endpoint formats and authentication requirements may vary by version.

For detailed instructions, refer to the technical documentation in the `docs/` directory.

## Testing Scenarios

The project documentation includes several testing scenarios:

| Scenario | Expected Behavior |
|---|---|
| SOP Retrieval | Retrieve relevant onboarding information using RAG |
| HR/Admin Access | Activate the HR/Admin response path using `HR123` |
| Sensitive Data Request | Trigger security guardrails and generate a refusal |
| Google Workspace Automation | Invoke the appropriate administrative tools |
| Human Approval | Display an approval/rejection interaction |
| External Search | Retrieve relevant information through DuckDuckGo |

## Known Limitations

The current prototype has several technical limitations documented during development:

- HR/Admin access relies on a predefined access code rather than authenticated user identity.
- The Human-in-the-Loop component currently operates after Agent execution, meaning it does not guarantee approval before an external action is executed.
- The HITL routing condition may require regex refinement to reliably detect relevant Google Workspace actions.
- Individual salary and personal-data restrictions need stronger enforcement, including within HR/Admin mode.
- MCP client support for Human Input interactions may vary.
- OAuth credentials and external integrations require separate configuration.

These limitations should be addressed before considering production deployment.

## Repository Structure

```text
astra-buddy/
│
├── README.md
├── langflow/
│   └── AI_Work_fix__new_.json
│
├── knowledge-base/
│   ├── 01_SOP_Onboarding_dan_Operasional_Harian.md
│   ├── 02_Kebijakan_Kontrak_dan_Perlindungan_Hukum_Pekerja.md
│   ├── 03_Panduan_Tools_Sistem_dan_Daftar_Form_Resmi.md
│   ├── 04_Matriks_Kerahasiaan_Data_dan_Guardrails_Akses.md
│   └── 05_FAQ_Lengkap_Karyawan_Baru_dan_Lama.md
│
├── docs/
│   └── Astra_Buddy_Panduan_Teknis.md
│
└── .gitignore
```

## Project Information

**Project Name:** Astra Buddy  
**Category:** Artificial Intelligence / AI Agent / RAG  
**Orchestration:** Langflow  
**LLM:** Google Gemini  
**Vector Database:** DataStax Astra DB  
**Integration:** Composio & MCP  
**Language:** Indonesian

---

*Developed as an AI-powered HR and Legal Operations Assistant prototype, exploring the integration of conversational AI, enterprise knowledge retrieval, workflow automation, and security-aware agent design.*
