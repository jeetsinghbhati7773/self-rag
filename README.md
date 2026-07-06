# Self-RAG (Corrective RAG) Implementation using LangGraph

This repository contains a **Corrective Retrieval-Augmented Generation (CRAG) / Self-RAG** workflow built with **LangGraph** and **LangChain**. The system implements an adaptive querying flow that dynamically decides whether to query a local vector database, evaluate document relevance, perform direct model inference, or fall back to an external search engine (Tavily).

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

## 🛠️ Technological Stack

- **Orchestration**: [LangGraph](https://langchain-ai.github.io/langgraph/) & [LangChain](https://www.langchain.com/)
- **LLM**: `llama-3.3-70b-versatile` via [Groq](https://groq.com/)
- **Embeddings**: `sentence-transformers/all-MiniLM-L6-v2` via Hugging Face Endpoint
- **Vector Database**: [FAISS](https://github.com/facebookresearch/faiss)
- **Web Search**: [Tavily Search API](https://tavily.com/)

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
