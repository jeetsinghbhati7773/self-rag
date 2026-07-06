# Self-RAG (Corrective RAG) Implementation using LangGraph

This repository contains a **Self-RAG** workflow built with **LangGraph** and **LangChain**. The system implements an adaptive querying flow that dynamically decides whether to query a local vector database, evaluate document relevance, perform direct model inference, or fall back to an external search engine (Tavily).

---

## 💡 Why Self-RAG?

Traditional RAG systems always retrieve documents before answering.

Self-RAG improves this process by:

- Deciding whether retrieval is necessary
- Validating retrieved documents
- Rewriting failed queries
- Performing web search when local knowledge is insufficient
- Reducing hallucinations through context-grounded generation

---
## ✨ Features

- Adaptive retrieval using LangGraph state transitions
- Intelligent decision-making for retrieval vs. direct generation
- FAISS-based semantic search over company documents
- Hugging Face embeddings for efficient vector representation
- Automatic query rewriting for failed retrievals
- Tavily-powered web search fallback
- Context-grounded response generation to reduce hallucinations
- LangSmith tracing for debugging, monitoring, and workflow visualization

---

## 🎯 Architecture & Workflow

The orchestration graph consists of the following states and transition steps:

```mermaid
graph TD
    Start([START]) --> Decide[decide_retrieval]
    Decide --> |Need Retrieval| Retrieve[retrieve]
    Decide --> |Direct Answer| Direct[generate_direct]
    Retrieve --> Relevance[is_relevant]
    Relevance --> |Relevant Docs Found| GenRAG[generate_from_context]
    Relevance --> |No Relevant Docs| Rewrite[rewrite_query]
    Rewrite --> WebSearch[web_search]
    WebSearch --> Relevance
    GenRAG --> End([END])
    Direct --> End
```

### Flow Explanation

1. **Retrieval Decision (`decide_retrieval`)**: The LLM evaluates the user query to decide if it requires specific factual information not present in the model's base knowledge.
2. **Local DB Retrieval (`retrieve`)**: If retrieval is requested, the system searches a local vector store containing company knowledge base documents.
3. **Relevance Grading (`is_relevant`)**: Evaluates the retrieved documents. 
   - **Success**: If relevant documents are found, it generates a response based exclusively on the context (`generate_from_context`).
   - **Fallback**: If no documents are relevant, it rewrites the query for a web search (`rewrite_query`) and invokes the Tavily Search API (`web_search`). The web results are cycled back to relevance grading.

---


## 🛠 Tech Stack

| Component | Technology |
|-----------|------------|
| Framework | LangGraph |
| LLM Framework | LangChain |
| Large Language Model | Groq (Llama-3.3-70B) |
| Embeddings | `sentence-transformers/all-MiniLM-L6-v2` |
| Vector Database | FAISS |
| Search Engine | Tavily |
| Observability | LangSmith |
| Notebook | Jupyter |

---

## 📊 LangSmith Observability

The project integrates **LangSmith** for end-to-end tracing and debugging of the LangGraph workflow.

LangSmith enables:

- Visualizing every node execution within the LangGraph pipeline.
- Inspecting prompts, model responses, and intermediate states.
- Measuring latency and token usage.
- Debugging retrieval failures and query routing decisions.
- Monitoring the complete execution flow for easier optimization and evaluation.

This significantly simplifies debugging and improves the reliability of the Self-RAG pipeline.

---

## 📂 Project Structure

- `self_rag_web.ipynb`: Jupyter notebook containing the LangGraph pipeline configuration and node execution steps.
- `documents/`: Folder containing reference company PDF documents used to initialize the vector database.
- `.env`: Environment variables file containing API keys for Groq, Hugging Face, Tavily, and LangSmith tracing.
- `.gitignore`: Standard ignore patterns to prevent virtual environments (`.venv`) and credentials (`.env`) from being committed.

---

## 🚀 How to Run

1. **Clone the repository**:
   ```bash
   git clone https://github.com/jeetsinghbhati7773/self-rag.git
   cd self-rag
   ```

2. **Set up the virtual environment**:
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. **Configure Environment Variables**:
   Create a `.env` file in the root directory:
   ```env
   HF_TOKEN="your_hugging_face_token"
   GROQ_API_KEY="your_groq_api_key"
   TAVILY_API_KEY="your_tavily_api_key"

   # Optional: LangSmith Tracing & Observability
   LANGCHAIN_TRACING_V2=true
   LANGCHAIN_ENDPOINT="https://api.smith.langchain.com"
   LANGCHAIN_API_KEY="your_langsmith_api_key"
   LANGCHAIN_PROJECT="self-rag"
   ```

4. **Run the Notebook**:
   Open and execute the cells in `self_rag_web.ipynb` to initialize the FAISS database and run queries through the LangGraph agent.
