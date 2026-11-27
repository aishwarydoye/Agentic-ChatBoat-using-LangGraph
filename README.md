# Agentic Chatbot with LangGraph

An interactive, tool-using agentic AI chatbot built with **LangGraph**, **LangChain**, and **Streamlit**. It supports persistent multi-thread conversations, PDF Retrieval-Augmented Generation (RAG), web search, real-time stock and weather lookups, mathematical calculations, and **Human-in-the-Loop (HITL)** approval.

---

## Features

- **LangGraph Agentic Workflow**: Cyclic `StateGraph` (`chat_node` ↔ `tools`) with conditional tool routing (`tools_condition`) powered by `ChatGroq` (`openai/gpt-oss-20b`).
- **Persistent Conversation Threads**: Saves and restores full conversation history across sessions using LangGraph's `SqliteSaver` (`chatbot.db`), with a sidebar to start new chats or switch between existing threads.
- **PDF RAG (Retrieval-Augmented Generation)**: Upload PDF files directly from the chat input bar. Documents are chunked (`RecursiveCharacterTextSplitter`), embedded with `GoogleGenerativeAIEmbeddings` (`gemini-embedding-001`), and indexed locally in **FAISS** (`faiss_db/`).
- **Human-in-the-Loop (HITL) Approval**: Demonstrates LangGraph's `interrupt()` and `Command(resume=...)` workflow using a dummy stock purchase tool (`purchase_stock`). Execution pauses to display **Approve Purchase** / **Reject Purchase** buttons in the UI and recovers pending approvals across page refreshes or thread switches.
- **Real-Time Streaming & Tool Status**: Streams assistant tokens with `st.write_stream` and shows live tool execution progress via `st.status`.

---

## Available Tools

| Tool | Description |
| :--- | :--- |
| `rag_tool` | Retrieves top-4 relevant chunks from the uploaded PDF stored in `faiss_db`. |
| `search_tool` | Performs advanced web searches via **Tavily** (`max_results=5`). |
| `calculator` | Evaluates mathematical expressions safely (`math`, `abs`, `round`, `min`, `max`, `sum`). |
| `get_stock_price` | Fetches latest stock quotes from **Alpha Vantage** (`GLOBAL_QUOTE`). |
| `get_current_weather` | Retrieves current weather metrics (condition, temperature, humidity, wind, visibility) via **OpenWeather**. |
| `purchase_stock` | **Dummy tool for learning HITL** — does not execute real stock trades; simulates a purchase order solely to demonstrate LangGraph `interrupt()` and human approval. |

---

## Project Structure

```text
.
├── app.py                  # Streamlit UI, streaming, PDF upload, threads, and HITL controls
├── backend.py              # LangGraph StateGraph, SQLite checkpointer, RAG, and tools
├── requirements.txt        # Python dependencies
├── LICENSE                 # Apache License 2.0
└── README.md
```

---

## Prerequisites

- **Python 3.11+**
- API keys for the services used by the LLM, embeddings, and tools:
  - **Groq API Key** (`GROQ_API_KEY`) — LLM inference (`ChatGroq`)
  - **Google API Key** (`GOOGLE_API_KEY`) — Embeddings (`GoogleGenerativeAIEmbeddings`)
  - **Tavily API Key** (`TAVILY_API_KEY`) — Web search (`TavilySearch`)
  - **Alpha Vantage API Key** (`STOCK_API_KEY`) — Stock prices (`get_stock_price`)
  - **OpenWeather API Key** (`OPENWEATHER_API_KEY`) — Weather data (`get_current_weather`)
  - *(Optional)* **LangSmith** (`LANGSMITH_TRACING`, `LANGSMITH_ENDPOINT`, `LANGSMITH_API_KEY`, `LANGSMITH_PROJECT`) — Tracing and observability

---

## Getting Started

1. **Clone the repository:**
   ```bash
   git clone <your-repo-url>
   cd Agentic-ChatBoat-using-LangGraph
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python -m venv .venv
   # Windows
   .venv\Scripts\activate
   # macOS / Linux
   source .venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables:**
   Create a `.env` file in the project root:
   ```env
   GROQ_API_KEY=your_groq_api_key
   GOOGLE_API_KEY=your_google_api_key
   TAVILY_API_KEY=your_tavily_api_key
   STOCK_API_KEY=your_alphavantage_api_key
   OPENWEATHER_API_KEY=your_openweather_api_key

   # Optional LangSmith tracing
   LANGSMITH_TRACING=true
   LANGSMITH_ENDPOINT=https://api.smith.langchain.com
   LANGSMITH_API_KEY=your_langsmith_api_key
   LANGSMITH_PROJECT=your_project_name
   ```

5. **Start the Streamlit app:**
   ```bash
   streamlit run app.py
   ```
   Open `http://localhost:8501` in your browser.

---

## License

This project is licensed under the **Apache License 2.0**. See [LICENSE](LICENSE) for details.
