# KanoonAI - AI-powered legal research

**KanoonAI** is a citation-grounded legal research and Retrieval-Augmented Generation (RAG) platform for Indian statutes and judgments. Every claim in a synthesized answer is tagged with `[S#]` and verified against the exact source paragraph before rendering, flagging any unverified citations rather than presenting them as fact.

---

## Key Features

- **Citation-Grounded Research:** Rewrites queries for retrieval, runs hybrid search (dense vector similarity + BM25 keyword search) over **19,144 passages** from **1,411 legal documents**, and synthesizes answers strictly from the retrieved passages.
- **Case Outcomes Analysis:** Finds the closest cases in a labelled corpus of Indian decisions, reports how each was decided, and explains what separates the outcome groups.
- **In-Memory Document Uploads:** Upload PDF, DOCX, or text files to chunk and embed them in memory for your session—allowing answers to cite your uploaded clauses alongside statutes without writing anything to disk.
- **Raw Hybrid Search:** Direct retrieval with no LLM in the loop (~20 ms), showing dense and keyword ranks for every hit.
- **Multi-Provider LLM Support (BYOK & Fallback):** Supports **Groq, Google Gemini, Cloudflare Workers AI, OpenAI, and Hugging Face** with automatic fallback. Retrieval runs locally on CPU via ONNX (`fastembed`), so search works even without an API key.

---

## Architecture & Tech Stack

- **Backend:** FastAPI + Uvicorn (`app/main.py`, `app/api/`)
- **Core RAG Engine:** `app/core/` (ONNX MiniLM embeddings, memory-mapped `vectors.npy`, read-only `chunks.sqlite`, sparse `bm25.npz`, and citation verification pipeline)
- **Frontend:** Zero-build static web interface (`app/web/`) with light/dark themes
- **Deployment:** Lightweight (~80 MB index, no PyTorch/CUDA), ready for Render (`render.yaml`) or Docker (`Dockerfile`)

---

## Quickstart (Local)

1. **Create a virtual environment and install dependencies:**
   ```bash
   python -m venv .venv
   # Windows:
   .\.venv\Scripts\python.exe -m pip install -r requirements.txt
   # macOS/Linux:
   source .venv/bin/activate && pip install -r requirements.txt
   ```

2. **Configure environment variables (optional):**
   Copy `.env.example` to `.env` and add any LLM provider keys you have (`GROQ_API_KEY`, `GEMINI_API_KEY`, `OPENAI_API_KEY`, `HF_TOKEN`, or `CLOUDFLARE_API_TOKEN` + `CLOUDFLARE_ACCOUNT_ID`).

3. **Run the server:**
   ```bash
   uvicorn app.main:app --host 127.0.0.1 --port 8000
   ```
   Open `http://127.0.0.1:8000` in your browser.

---

## Disclaimer

KanoonAI is a legal research tool, not legal advice. Always verify citations against official reports before relying on them.
