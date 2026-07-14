# This is a Insurance Policy Co-Pilot Assistant

This project has 2 major directtories -
1. app
2. frontend

app - It has all the backend python classes and functionality implementation
frontend - It has streamlit implementation

## 1. Initialize Your Virtual Environment
```bash
python3 -m venv venv

# macOS/Linux
source venv/bin/activate

# Windows (PowerShell)
venv\Scripts\Activate.ps1
```

## 2. Install Project Dependencies
```bash
pip install -r requirements.txt
```


## 3. Ingest documents into the vector store

This loads the knowledge base, chunks it, embeds it with OpenAI, and
upserts it into a persistent Chroma collection. **Run this once before
starting the API** (and again any time the knowledge base changes):

```bash
python -m app.rag.ingest
```

## 4. Run the backend API

```bash
uvicorn app.main:app --reload
```

- `GET /health` — checks vector store + Redis connectivity
- `POST /chat` — `{"message": "...", "session_id": "..."}` → agent response
- `POST /reset` — `{"session_id": "..."}` → clears that session's memory

API docs: http://localhost:8000/docs

## 5. Run the Streamlit frontend

In a second terminal (with the venv activated):

```bash
streamlit run frontend/streamlit.py
```

Open http://localhost:8501 and chat with the bot. It talks to the API at
`FASTAPI_URL` (defaults to `http://localhost:8000`).

## 6. Run the evaluation harness

Measures retrieval quality, answer quality (Ragas), and end-to-end quality
(LLM-judge) against a fixed QA dataset grounded in the sample knowledge
base. Requires the vector store to already be ingested (step 5).

```bash
python -m eval.run_eval
```

Results are written as structured JSON to `eval/results/eval_<timestamp>.json`.


## Project structure

```
app/
  main.py            FastAPI app: /chat, /reset, /health
  chain.py            Tool-calling agent (create_agent), memory + cache wiring
  tools.py             classify_intent (deterministic) + knowledge_retrieval (RAG)
  model.py             Pydantic request/response/domain models
  prompts.py            System prompt + few-shot examples
  memory.py             Redis-backed session chat history
  cache.py               Redis-backed response cache
  llm.py                  Shared ChatOpenAI instance
  logging_utils.py        Structured JSON logging
  rag/                     RAG pipeline: loaders, chunking, embeddings,
                           vector store, hybrid retrieval, multi-query
                           transform, cross-encoder reranking
data/
  knowledge_base/     Synthetic source documents (PDF/DOCX/HTML/CSV)
  generate_sample_docs.py   One-off generator for the above
eval/
  dataset.py            Hand-written QA pairs grounded in the knowledge base
  metrics.py              Ragas + LLM-judge scoring
  run_eval.py               CLI entrypoint, writes JSON results
frontend/
  streamlit.py         Chat UI
```
