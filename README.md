# RemedyAI 🚀
### AI Incident Management & Troubleshooting Copilot

**RemedyAI** is a full-stack AI-powered incident troubleshooting assistant built using **Retrieval-Augmented Generation (RAG)** and **LangGraph**.

It enables engineers to describe technical incidents through a React-based web interface. The backend retrieves relevant historical incident runbooks, generates root-cause analysis and step-by-step remediation instructions, validates responses against retrieved evidence, and provides source references.

---

## 🏗️ Architecture & How It Works

RemedyAI uses a decoupled **FastAPI backend** and **React + Vite frontend**, orchestrated through a stateful LangGraph workflow.

### 1. Document Ingestion
- Loads structured historical incident runbooks from `Backend/data/incidents/`.
- Uses LangChain's `DirectoryLoader` to load incident documents.
- Splits documents into overlapping chunks using `chunk_size=500` and `chunk_overlap=100`.

### 2. Vector Retrieval
- Generates embeddings using Google's `gemini-embedding-001` model.
- Stores document embeddings in a persistent ChromaDB collection named `incident_knowledge`.
- Retrieves relevant chunks using similarity search with `k=3` and `score_threshold=0.45`.

### 3. LangGraph Workflow

The workflow is implemented in `Backend/app/workflow/graph.py` and consists of three main nodes:

1. **Retrieve:** Fetches relevant historical incident information from ChromaDB.
2. **Generate:** Uses Google's `gemini-3.5-flash-lite` model to generate troubleshooting recommendations based on the retrieved context, with grounding prompts and retry/backoff handling.
3. **Validate:** Evaluates whether the generated response is supported by retrieved evidence using a YES/NO validation mechanism.

If the generated response is unsupported, a conditional edge triggers another retrieval and generation attempt, up to the configured retry limit.

### 4. FastAPI Backend
- Built using FastAPI, Uvicorn, and Pydantic.
- `GET /health` – Checks backend availability.
- `POST /api/troubleshoot` – Accepts incident queries and returns troubleshooting results.
- CORS enabled for frontend-backend communication.

### 5. React Frontend
- Built using React and Vite.
- Live API health status indicator.
- One-click sample incident queries.
- Markdown-formatted AI responses.
- Evidence verification badges and retry information.
- Source document references.
- Copy-to-clipboard functionality.
- Recent investigation history.

---

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React, Vite, JavaScript, HTML5, CSS3 |
| Backend | Python, FastAPI, Uvicorn, Pydantic |
| LLM Framework | LangChain |
| Workflow Orchestration | LangGraph |
| AI Models | Google Gemini 3.5 Flash Lite, Gemini Embedding 001 |
| Vector Database | ChromaDB |
| API Communication | REST API |

---

## 📁 Project Structure

```text
RemedyAI/
│
├── Backend/
│   ├── app/
│   │   ├── ingestion/       # Document loading and chunking
│   │   ├── rag/             # Prompts and Gemini LLM chain
│   │   ├── retrival/        # Embeddings, ChromaDB and retriever
│   │   └── workflow/        # LangGraph state, nodes and graph
│   │
│   ├── chroma_db/           # Persistent vector database
│   ├── data/
│   │   └── incidents/       # Historical incident runbooks
│   ├── main.py              # FastAPI application
│   └── requirements.txt     # Python dependencies
│
├── Frontend/
│   ├── src/
│   │   ├── App.jsx          # Main React application
│   │   ├── App.css          # Application styling
│   │   ├── index.css        # Global styles
│   │   └── main.jsx         # React entry point
│   │
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
│
├── .gitignore
└── README.md
```

---

## ⚙️ Getting Started

Follow these instructions to run RemedyAI locally.

### Prerequisites

- Python 3.10+
- Node.js and npm
- Google Gemini API key

### 1. Clone the Repository

```bash
git clone https://github.com/vaishnaviprakash12/RemedyAI.git

cd RemedyAI
```

### 2. Set Up the Backend

Navigate to the backend directory:

```bash
cd Backend
```

Create a Python virtual environment:

```bash
python -m venv venv
```

Activate the environment.

**Windows (Git Bash):**

```bash
source venv/Scripts/activate
```

**Windows (PowerShell):**

```powershell
.\venv\Scripts\Activate.ps1
```

**macOS / Linux:**

```bash
source venv/bin/activate
```

Install the dependencies:

```bash
python -m pip install -r requirements.txt
```

### 3. Configure Environment Variables

Create a `.env` file inside the `Backend/` directory:

```env
GOOGLE_API_KEY=your_gemini_api_key_here
```

Replace the placeholder with your actual Gemini API key.

### 4. Start the FastAPI Server

From the `Backend/` directory:

```bash
python -m uvicorn main:app --reload
```

Backend URLs:

- API: `http://127.0.0.1:8000`
- Health Check: `http://127.0.0.1:8000/health`
- Swagger API Documentation: `http://127.0.0.1:8000/docs`

### 5. Set Up the Frontend

Open a second terminal from the repository root:

```bash
cd Frontend
```

Install dependencies:

```bash
npm install
```

Create a `.env` file inside `Frontend/`:

```env
VITE_API_URL=http://127.0.0.1:8000
```

Start the Vite development server:

```bash
npm run dev
```

Open the application at:

`http://localhost:5173`

Once the API status indicator displays **API Online**, select a sample incident or describe your own technical issue and click **Analyze Incident**.

---

## 🧪 Sample Incidents

RemedyAI currently includes five sample incident scenarios:

| Incident | Description |
|---|---|
| INC-001 | Oracle Database Connection Failure – ORA-12541: TNS:no listener |
| INC-002 | Linux Server Disk Space Full – No space left on device |
| INC-003 | Application Returning HTTP 500 Error – Java / Apache Tomcat |
| INC-004 | DNS Resolution Failure – Temporary failure in name resolution |
| INC-005 | Java Application Out Of Memory Error – Java heap space |

---

## 🔮 Future Enhancements

- Expand the historical incident knowledge base.
- Improve retrieval relevance for complex technical queries.
- Enhance evidence validation and response accuracy.
- Introduce persistent investigation history.
- Support additional incident categories.

---

## 🔐 Security

- Store API keys in environment variables.
- Never commit `.env` files or sensitive credentials.
- Keep API keys out of frontend code.
- Exclude virtual environments and generated cache files from Git.

---

## 👩‍💻 Author

**Vaishnavi Prakash**

- GitHub: [vaishnaviprakash12](https://github.com/vaishnaviprakash12)
- LinkedIn: [Vaishnavi Prakash](https://www.linkedin.com/in/vaishnavi-prakash-b5547921a/)

---

<p align="center">
  <b>RemedyAI</b><br/>
  Turning incident knowledge into actionable troubleshooting guidance.
</p>
